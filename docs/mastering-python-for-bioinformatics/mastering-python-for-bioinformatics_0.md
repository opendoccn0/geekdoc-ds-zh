
![](img/cover.png)

# 精通生物信息学 Python 编程

作者：Ken Youens-Clark

版权所有 © 2021 Charles Kenneth Youens-Clark。保留所有权利。

印刷于美国。

由 O'Reilly Media, Inc.出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广。大多数图书也提供在线版本（[`oreilly.com`](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或`corporate@oreilly.com`。

*   组稿编辑：Michelle Smith
*   开发编辑：Corbin Collins
*   制作编辑：Caitlin Ghegan
*   文字编辑：Sonia Saruba
*   校对：Rachel Head
*   索引编制：Sue Klefstad
*   内页设计：David Futato
*   封面设计：Karen Montgomery
*   插图：Kate Dullea
*   2021 年 5 月：第一版

# 第一版修订历史

*   2021-05-04：首次发布

发布详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098100889`](http://oreilly.com/catalog/errata.csp?isbn=9781098100889)。

O'Reilly 标志是 O'Reilly Media, Inc.的注册商标。*精通生物信息学 Python 编程*、封面图片及相关商业外观是 O'Reilly Media, Inc.的商标。

本书所表达的观点均为作者个人观点，不代表出版商的观点。虽然出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的任何损害。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权的约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-10088-9

[LSI]

# 前言

编程是一种力量倍增器。我们可以编写计算机程序，将自己从繁琐的手工任务中解放出来，并加速研究进程。使用*任何*语言编程都可能提高你的生产力，但每种语言都有不同的学习曲线，以及能改善或阻碍编码过程的工具。

商界有句格言，你有三个选择：

1.  快
2.  好
3.  便宜

三者只能选其二。

就编程语言而言，Python 恰好处于一个甜蜜点：它*快*，因为它相当容易学习，并且能快速编写出一个可工作的原型——它几乎总是我编写任何程序时首先使用的语言。我发现 Python 很*便宜*，因为我的程序通常能在普通硬件（如我的笔记本电脑或小型 AWS 实例）上运行良好。然而，我认为使用 Python 编写*好*的程序并不一定容易，因为这门语言本身相当宽松。例如，它允许在操作中混合字符和数字，这会导致程序崩溃。

本书是为有志于成为生物信息学程序员的读者编写的，他们希望了解 Python 的最佳实践和工具，例如：

*   自 Python 3.6 起，你可以添加类型提示来表明，例如，一个变量应该是*类型*（如数字或列表），并且可以使用`mypy`工具来确保类型使用正确。
*   像`pytest`这样的测试框架可以用好的和坏的数据来测试你的代码，以确保它以某种可预测的方式做出反应。
*   像`pylint`和`flake8`这样的工具可以发现潜在的错误和风格问题，这些问题会使你的程序更难理解。
*   `argparse`模块可以记录和验证程序的参数。
*   Python 生态系统允许你利用数百个现有模块（如 Biopython）来缩短程序并使其更可靠。

单独使用这些工具实践会改善你的程序，但将它们全部结合起来会以复利的方式改进你的代码。本书本身并非生物信息学教科书。重点在于 Python 提供的特性，使其适合编写*可复现*的科学程序。也就是说，我将向你展示如何设计和测试程序，使其在给定相同输入时始终产生相同的输出。生物信息学领域充斥着编写糟糕、缺乏文档的程序，我的目标是扭转这一趋势，一次一个程序。

程序可复现性的标准包括：

**参数**

所有程序参数都可以设置为运行时参数。这意味着没有硬编码的值，否则需要更改源代码才能改变程序的行为。

**文档**

程序应该响应`--help`参数，打印出参数和用法。

**测试**

你应该能够运行一个测试套件，证明代码符合某些规范。

你可能期望这在逻辑上会导致程序可能是正确的，但唉，正如 Edsger Dijkstra 的名言：“程序测试可以用来显示错误的存在，但永远不能用来证明它们的不存在！”

大多数生物信息学家要么是学习了编程的科学家，要么是学习了生物学的程序员（或者像我这样必须两者都学的人）。无论你是如何进入生物信息学领域的，我都想向你展示实用的编程技巧，帮助你快速编写正确的程序。我将从如何编写记录和验证其参数的程序开始。然后，我将展示如何编写和运行测试，以确保程序执行其声称的功能。

例如，第一章向你展示如何从 DNA 字符串中报告四核苷酸频率。听起来很简单，对吧？这是一个简单的想法，但我将花大约 40 页来展示如何构建、记录和测试这个程序。我将花大量时间讲解如何编写和测试程序的几个不同版本，以便探索 Python 数据结构、语法、模块和工具的许多方面。

# 谁应该阅读本书？

如果你关心编程的技艺，并且想学习如何编写能生成文档、验证参数、优雅地处理失败并可靠工作的程序，那么你应该阅读本书。测试是理解代码和验证其正确性的关键技能。我将向你展示如何使用我编写的测试，以及如何为你的程序编写测试。

为了充分利用本书，你应该已经对 Python 有了扎实的理解。我将基于我在《Tiny Python Projects》（Manning, 2020）中教授的技能，该书展示了如何使用 Python 数据结构，如字符串、列表、元组、字典、集合和命名元组。你不需要成为 Python 专家，但我肯定会推动你理解我在那本书中介绍的一些高级概念，如类型、正则表达式以及高阶函数的思想，以及测试和如何使用`pylint`、`flake8`、`yapf`和`pytest`等工具来检查风格、语法和正确性。一个显著的区别是，我将在本书的所有代码中一致使用类型注解，并使用`mypy`工具来确保类型的正确使用。

# 编程风格：为何我避免 OOP 和异常

我倾向于避免面向对象编程（OOP）。如果你不知道 OOP 是什么意思，没关系。Python 本身是一门面向对象的语言，从字符串到集合的几乎每个元素在技术上都是具有内部状态和方法的对象。你会遇到足够多的对象来感受 OOP 的含义，但我展示的程序将主要避免使用对象来表示概念。



话虽如此，第 1 章展示了如何使用`class`来表示复杂的数据结构。`class`允许我定义带有类型注解的数据结构，这样我就能验证自己是否正确使用了数据类型。了解一点面向对象编程（OOP）确实有帮助。例如，类定义了对象的属性，并且类可以从父类继承属性，但这本质上描述了我在 Python 中使用 OOP 的方式和原因的局限。如果你现在还不完全理解，别担心。一旦你看到实际代码，就会明白的。

我没有使用面向对象代码，而是演示了几乎完全由*函数*组成的程序。这些函数也是*纯函数*，因为它们只作用于给定的值。也就是说，纯函数从不依赖于某些隐藏的、可变的状态（如全局变量），并且对于相同的参数，它们总是返回相同的值。此外，每个函数都会有一个相关的测试，我可以运行它来验证函数是否按预期行为。在我看来，这比使用 OOP 编写的解决方案能产生更短、更透明、更容易测试的程序。你可能不同意，当然也欢迎使用你喜欢的任何编程风格来编写解决方案，只要它们能通过测试。Python 的[函数式编程 HOWTO 文档](https://docs.python.org/3/howto/functional.html)很好地论证了为什么 Python 适合函数式编程（FP）。

最后，本书中的程序也避免了使用异常，我认为这对于你编写的个人使用的短程序来说是合适的。管理异常以避免它们中断程序流程增加了另一层复杂性，我觉得这会削弱人们理解程序的能力。我通常对 Python 中编写返回错误的函数的方式不满意。许多人会抛出异常，然后让`try`/`catch`块来处理错误。如果我觉得有必要使用异常，我通常会选择*不*捕获它，而是让程序崩溃。在这方面，我遵循了 Erlang 语言创造者 Joe Armstrong 的一个理念，他说：“Erlang 的*方式*是编写快乐路径，而不是编写充满错误纠正代码的曲折小道。”

如果你选择编写并公开发布程序和模块，你需要学习更多关于异常和错误处理的知识，但这超出了本书的范围。

# 结构

本书分为两个主要部分。第一部分解决了在[Rosalind.info 网站](http://rosalind.info/about)上找到的 14 个编程挑战中的 14 个。第二部分展示了更复杂的程序，演示了我认为在生物信息学中重要的其他模式或概念。本书的每一章都描述了一个编码挑战供你编写，并提供了一个测试套件，让你确定何时编写了一个可工作的程序。

尽管[“Python 之禅”](https://oreil.ly/20PSy)说“应该有一种——最好只有一种——显而易见的方法来做这件事”，但我相信通过尝试许多不同的方法来解决问题，你可以学到很多东西。Perl 是我进入生物信息学的门户，Perl 社区的“不止一种方法”（TMTOWTDI）精神仍然与我产生共鸣。我通常遵循主题与变奏的方法来处理每一章，展示许多解决方案以探索 Python 语法和数据结构的不同方面。

# 测试驱动开发

> 比起测试的行为，设计测试的行为是已知的最佳错误预防措施之一。创建有用测试所需的思考可以在错误被编码之前发现并消除它们——事实上，测试设计思考可以在软件创建的每个阶段发现并消除错误，从概念到规范，再到设计、编码等等。

> 

> Boris Beizer，《软件测试技术》（Thompson Computer Press）

我所有实验的基础将是测试套件，我会不断运行它们以确保程序继续正确工作。每当我有机会，我都会尝试教授*测试驱动开发*（TDD），这个概念在 Kent Beck（Addison-Wesley，2002）所著的同名书中有所解释。TDD 提倡在编写代码*之前*为代码编写测试。典型的循环包括以下步骤：

1.  添加一个测试。

2.  运行所有测试，看看新测试是否失败。

3.  编写代码。

4.  运行测试。

5.  重构代码。

6.  重复。

在本书的[GitHub 仓库](https://oreil.ly/yrTZZ)中，你会找到你将编写的每个程序的测试。我将解释如何运行和编写测试，我希望在学习完这些材料后，你会相信使用 TDD 的常识和基本合理性。我希望先思考测试会开始改变你理解和探索编码的方式。

# 使用命令行和安装 Python

我在生物信息学方面的经验一直以 Unix 命令行为中心。我日常工作的大部分时间都在某种 Linux 服务器上，使用 shell 脚本、Perl 和 Python 将现有的命令行程序拼接在一起。虽然我可能在笔记本电脑上编写和调试程序或管道，但我通常会将我的工具部署到高性能计算（HPC）集群上，调度器会异步运行我的程序，通常在深夜或周末，并且不需要我的任何监督或干预。此外，我构建数据库、网站和管理服务器的所有工作都是完全从命令行完成的，因此我强烈认为你需要掌握这个环境才能在生物信息学领域取得成功。

我使用 Macintosh 编写和测试了本书的所有材料，macOS 有你可以用于命令行的终端应用程序。我还使用各种 Linux 发行版测试了所有程序，GitHub 仓库包含了如何使用 Docker 运行 Linux 虚拟机的说明。此外，我在 Windows 10 上使用 Ubuntu 发行版的 Windows 子系统 Linux（WSL）版本 1 测试了所有程序。我*强烈*推荐 Windows 用户使用 WSL 以获得真正的 Unix 命令行，但 Windows shell 如`cmd.exe`、PowerShell 和 Git Bash 有时对于某些程序也能很好地工作。

我鼓励你探索集成开发环境（IDE），如 VS Code、PyCharm 或 Spyder，以帮助你编写、运行和测试程序。这些工具集成了文本编辑器、帮助文档和终端。虽然我使用终端中的`vim`编辑器编写了所有程序、测试甚至本书，但大多数人可能更喜欢使用至少更现代的文本编辑器，如 Sublime、TextMate 或 Notepad++。

我使用 Python 版本 3.8.6 和 3.9.1 编写和测试了所有示例。一些示例使用了 Python 3.6 版本中不存在的语法，所以我建议你不要使用那个版本。Python 2.x 版本不再支持，不应使用。我倾向于从[Python 下载页面](https://www.python.org/downloads)获取最新的 Python 3 版本，但我也成功使用了[Anaconda Python 发行版](https://www.anaconda.com)。你可能有一个包管理器，如 Ubuntu 上的`apt`或 Mac 上的`brew`，可以安装最新版本，或者你可能选择从源代码构建。无论你的平台和安装方法是什么，我建议你尝试使用最新版本，因为语言在不断变化，而且大多数变化都是向好的方向发展。




请注意，我选择将程序呈现为命令行程序而非 Jupyter Notebooks，原因有几个。我喜欢用 Notebooks 进行数据探索，但 Notebooks 的源代码是以 JavaScript 对象表示法（JSON）存储的，而非面向行的文本。这使得使用像 `diff` 这样的工具来查找两个 Notebooks 之间的差异变得非常困难。此外，Notebooks 无法参数化，这意味着我无法从程序外部传入参数来改变其行为，而必须修改源代码本身。这使得程序缺乏灵活性，且无法进行自动化测试。虽然我鼓励你探索 Notebooks，尤其是作为运行 Python 的一种交互方式，但我将专注于如何编写命令行程序。

# 获取代码和测试

所有代码和测试均可从本书的 GitHub 仓库获取。你可以使用 `Git` 程序（你可能需要安装）通过以下命令将代码复制到你的计算机。这将在你的计算机上创建一个名为 `biofx_python` 的新目录，其中包含仓库的内容：

```
$ git clone https://github.com/kyclark/biofx_python
```

如果你喜欢使用 IDE，可能可以通过该界面克隆仓库，如图 P-1 所示。许多 IDE 可以帮助你管理项目和编写代码，但它们的工作方式各不相同。为了保持简单，我将展示如何使用命令行来完成大多数任务。

![mpfb 0001](img/mpfb_0001.png)

###### 图 P-1. PyCharm 工具可以直接为你克隆 GitHub 仓库

一些工具，如 PyCharm，可能会自动尝试在项目目录内创建一个*虚拟环境*。这是一种将 Python 版本和模块与你计算机上其他项目隔离的方法。是否使用虚拟环境是个人偏好问题，并非强制要求。

你可能更喜欢在自己的账户中复制代码，以便跟踪你的更改并与他人分享你的解决方案。这被称为*分叉*，因为你从我的代码中分叉出来，并将你的程序添加到仓库中。

要分叉我的 GitHub 仓库，请执行以下操作：

1.  在 GitHub.com 上创建一个账户。

2.  前往 [`github.com/kyclark/biofx_python`](https://github.com/kyclark/biofx_python)。

3.  点击右上角的 Fork 按钮（见图 P-2），在你的账户中创建仓库的副本。

![mpfb 0002](img/mpfb_0002.png)

###### 图 P-2. 我的 GitHub 仓库上的 Fork 按钮将在你的账户中创建代码副本

现在你已经在你的仓库中拥有了我所有代码的副本，你可以使用 `Git` 将该代码复制到你的计算机。请务必将 `YOUR_GITHUB_ID` 替换为你实际的 GitHub ID：

```
$ git clone https://github.com/YOUR_GITHUB_ID/biofx_python
```

在我更新仓库后，你可能已经制作了副本。如果你希望能够获取这些更新，你需要配置 `Git` 将我的仓库设置为*上游*源。为此，在你将仓库克隆到计算机后，进入你的 `biofx_python` 目录：

```
$ cd biofx_python
```

然后执行此命令：

```
$ git remote add upstream https://github.com/kyclark/biofx_python.git
```

每当你想从我的仓库更新你的仓库时，可以执行此命令：

```
$ git pull upstream main
```

# 安装模块

你需要安装几个 Python 模块和工具。我在仓库的顶层包含了一个 `requirements.txt` 文件。该文件列出了运行本书中程序所需的所有模块。一些 IDE 可能会检测到此文件并为你提供安装选项，或者你可以使用以下命令：

```
$ python3 -m pip install -r requirements.txt
```

或使用 `pip3` 工具：

```
$ pip3 install -r requirements.txt
```

有时 `pylint` 可能会对程序中的某些变量名提出抱怨，而 `mypy` 在你导入没有类型注解的模块时会引发一些问题。为了消除这些错误，你可以在主目录中创建初始化文件，这些程序将使用这些文件来自定义其行为。在源代码仓库的根目录中，有名为 `pylintrc` 和 `mypy.ini` 的文件，你应该将它们复制到你的主目录，如下所示：

```
$ cp pylintrc ~/.pylintrc
$ cp mypy.ini ~/.mypy.ini
```

或者，你可以使用以下命令生成一个新的 `pylintrc`：

```
$ cd ~
$ pylint --generate-rcfile > .pylintrc
```

请随意自定义这些文件以适应你的喜好。

# 安装 new.py 程序

我编写了一个名为 `new.py` 的 Python 程序，用于创建 Python 程序。我知道这很元。我为自己编写了这个程序，然后把它给了我的学生，因为我认为从空白屏幕开始编写程序相当困难。`new.py` 程序将创建一个新的、结构良好的 Python 程序，该程序使用 `argparse` 模块来解释命令行参数。它应该在前面的部分中与模块依赖项一起安装了。如果没有，你可以使用 `pip` 模块来安装它，如下所示：

```
$ python3 -m pip install new-py
```

你现在应该能够执行 `new.py` 并看到类似这样的内容：

```
$ new.py
usage: new.py [-h] [-n NAME] [-e EMAIL] [-p PURPOSE] [-t] [-f] [--version]
              program
new.py: error: the following arguments are required: program
```

每个练习都会建议你使用 `new.py` 来开始编写你的新程序。例如，在第 1 章中，你将在 `01_dna` 目录中创建一个名为 `dna.py` 的程序，如下所示：

```
$ cd 01_dna/
$ new.py dna.py
Done, see new script "dna.py".
```

如果你然后执行 `./dna.py --help`，你会看到它生成了关于如何使用该程序的帮助文档。你应该在编辑器中打开 `dna.py` 程序，修改参数，并添加你的代码以满足程序和测试的要求。

请注意，使用 `new.py` 从来不是强制要求。我提供它只是作为入门的辅助工具。这是我开始自己每个程序的方式，但是，虽然我觉得它有用，你可能更喜欢走不同的路线。只要你的程序通过了测试套件，欢迎你以任何你喜欢的方式编写它们。

# 我为什么写这本书？

Richard Hamming 在贝尔实验室担任数学家和研究员数十年。他以主动接触不认识的人并询问他们的研究而闻名。然后他会问他们，他们认为自己领域中最大、最紧迫的未解决问题是什么。如果他们对这两个问题的答案不同，他会问：“那你为什么不研究那个呢？”

我认为生物信息学最紧迫的问题之一是，许多软件编写得很差，缺乏适当的文档和测试（如果有的话）。我想向你展示，使用类型、测试、代码检查工具和格式化工具*并不那么*困难，因为随着时间的推移，添加新功能和发布更多更好的软件会变得更容易。你将有信心确切地知道你的程序何时是正确的，至少对于某些衡量标准而言是正确的。

为此，我将展示软件开发的最佳实践。虽然我使用 Python 作为媒介，但这些原则适用于从 C 到 R 到 JavaScript 的任何语言。你从本书中学到的最重要的东西是开发、测试、文档化、发布和支持软件的技艺，这样我们就能共同推进科学研究计算。




我在生物信息学领域的职业生涯，源于漫游探索与幸运的巧合。大学时我主修英国文学与音乐，随后开始接触数据库、HTML，并最终在 1990 年代中期的工作中自学了编程。到 2001 年，我已成为一名熟练的 Perl 程序员，并成功在冷泉港实验室（CSHL）获得了为林肯·斯坦博士担任网页开发者的职位——他是多部 Perl 模块与书籍的作者。他与我的上司多琳·韦尔博士耐心地向我传授足够的生物学知识，以理解他们需要编写的程序。我花了 13 年时间参与一个名为`Gramene.org`的比较植物基因组学数据库项目，在持续探索编程语言与计算机科学的同时，也积累了相当多的科学知识。

林肯热衷于分享一切，从数据、代码到教育。他在 CSHL 发起了“生物学编程”课程，这是一门为期两周的强化速成课，教授 Unix 命令行、Perl 编程和生物信息学技能。该课程至今仍在开设，尽管现在使用 Python 教学，而我曾多次担任助教。帮助他人学习一项能推进其研究的技能，始终让我感到无比充实。

正是在 CSHL 任职期间，我结识了邦妮·赫维茨，她后来前往亚利桑那大学（UA）攻读博士学位。当她在 UA 建立自己的实验室时，我成为了她的首位雇员。邦妮与我共事多年，教学逐渐成为我工作中最喜爱的部分之一。与林肯的课程类似，我们向希望拓展计算方法的科学家们传授基础编程技能。

我为这些课程编写的部分材料，成为了我的第一本书《*Tiny Python Projects*》的基础。在书中，我尝试教授 Python 语言语法的核心要素，以及如何使用测试来确保程序的正确性与可复现性——这些对科学编程至关重要。本书在此基础上，聚焦于那些能帮助你编写生物学程序的 Python 元素。

# 本书使用的约定

本书采用以下排版约定：

*斜体*

用于表示新术语、URL、电子邮件地址、文件名和文件扩展名，以及密码子和 DNA 碱基。

`等宽字体`

用于程序清单，以及在段落中引用程序元素（如变量或函数名、数据库、数据类型、环境变量、语句和关键字）。

**`等宽粗体`**

表示用户应原样输入的命令或其他文本。

*`等宽斜体`*

表示应替换为用户提供的值或由上下文决定的值的文本。

此元素表示提示或建议。

此元素表示一般说明。

此元素表示警告或注意事项。

# 使用代码示例

补充材料（代码示例、练习等）可从 [*https://github.com/kyclark/biofx_python*](https://github.com/kyclark/biofx_python) 下载。

如果您对代码示例有技术问题或遇到问题，请发送电子邮件至 *bookquestions@oreilly.com*。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制代码的大部分，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码片段的程序不需要许可。销售或分发 O'Reilly 书籍中的示例则需要许可。通过引用本书并引用示例代码来回答问题不需要许可。将本书中大量示例代码纳入产品文档则需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和 ISBN。例如：“*Mastering Python for Bioinformatics* by Ken Youens-Clark (O’Reilly). Copyright 2021 Charles Kenneth Youens-Clark, 978-1-098-10088-9。”

如果您认为对代码示例的使用超出了合理使用范围或上述许可范围，请随时通过 *permissions@oreilly.com* 联系我们。

# O'Reilly 在线学习

40 多年来，[*O'Reilly Media*](http://oreilly.com) 一直提供技术和商业培训、知识和见解，帮助企业取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O'Reilly 的在线学习平台为您提供按需访问的直播培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频资源。欲了解更多信息，请访问 [*http://oreilly.com*](http://oreilly.com)。

# 如何联系我们

请将有关本书的意见和问题寄给出版商：

*   O’Reilly Media, Inc.

*   1005 Gravenstein Highway North

*   Sebastopol, CA 95472

*   800-998-9938（美国或加拿大）

*   707-829-0515（国际或本地）

*   707-829-0104（传真）

我们为本书设有网页，列出了勘误、示例和任何其他信息。您可以通过 [*https://oreil.ly/mastering-bioinformatics-python*](https://oreil.ly/mastering-bioinformatics-python) 访问此页面。

发送电子邮件至 *bookquestions@oreilly.com* 可对本书发表评论或提出技术问题。

有关我们书籍和课程的新闻和信息，请访问 [*http://oreilly.com*](http://oreilly.com)。

在 Facebook 上找到我们：[*http://facebook.com/oreilly*](http://facebook.com/oreilly)

在 Twitter 上关注我们：[*http://twitter.com/oreillymedia*](http://twitter.com/oreillymedia)

在 YouTube 上观看我们：[*http://www.youtube.com/oreillymedia*](http://www.youtube.com/oreillymedia)

# 致谢

我要感谢许多审阅本书的人，包括我的编辑科宾·科林斯；整个制作团队，尤其是我的制作编辑凯特琳·格根；我的技术审稿人阿尔·谢勒、布拉德·富尔顿、比尔·卢巴诺维奇、兰加拉詹·贾纳尼和约书亚·奥维斯；以及许多其他提供宝贵反馈的人，包括马克·亨德森、马克·巴纽尔斯·托雷罗和斯科特·凯恩博士。

在我的职业生涯中，我极其幸运地遇到了许多优秀的老板、主管和同事，他们帮助我成长并推动我变得更好。埃里克·索森是第一个看到我有学习编程潜力的人，他帮助我学习了各种语言和数据库，以及关于销售和支持的重要经验。史蒂夫·雷普奇是我在 boston.com 的老板，他对 Perl 和 Unix 有更深入的理解，并教会我如何成为一个诚实而有思想的团队领导者。冷泉港实验室的林肯·斯坦博士冒险雇佣了一个对生物学一无所知的人在他的实验室工作，并推动我创造了我未曾想象自己能编写的程序。多琳·韦尔博士耐心地教我生物学，并推动我承担领导角色和发表论文。邦妮·赫维茨博士在我多年学习高性能计算、更多编程语言、指导、教学和写作的过程中给予了我支持。在每一个职位上，我也有许多同事，他们在编程方面和为人处世方面都教会了我很多，我感谢所有在这一路上帮助过我的人。

在我的个人生活中，没有我的家人，我将一事无成，他们给予了我爱与支持。我的父母在我一生中给予了巨大的支持，没有他们，我肯定不会成为现在的我。洛里·金德勒和我结婚 25 年了，我无法想象没有她的生活。我们一起养育了三个孩子，他们是我无尽的快乐与挑战的源泉。




^(1) 以罗莎琳德·富兰克林命名，她本应因其在发现 DNA 结构方面的贡献而获得诺贝尔奖。

# 第一部分：Rosalind.info 挑战

本部分的章节将探讨 Python 的语法和工具要素，这些要素将帮助你编写结构良好、文档齐全、经过测试且可复现的程序。我将向你展示如何解决来自 [Rosalind.info](http://rosalind.info) 的 14 个挑战。这些问题简短而集中，并允许多种不同的解决方案，这将帮助你探索 Python。我还将教你如何一步一步地编写程序，使用测试来指导你，并让你知道何时完成。我鼓励你阅读每个问题的 Rosalind 页面，因为我没有足够的空间来复述那里的所有背景和信息。

# 第一章：四核苷酸频率：计数

计算 DNA 中的碱基或许是生物信息学的“Hello, World!”。[Rosalind DNA 挑战](https://oreil.ly/maR31)描述了一个程序，该程序将接受一个 DNA 序列，并打印出其中*A*、*C*、*G*和*T*的数量。在 Python 中计数的方法多得惊人，我将探索这门语言所提供的各种方法。我还将演示如何编写一个结构良好、文档齐全的程序，该程序能够验证其参数，以及如何编写和运行测试以确保程序正确工作。

在本章中，你将学习：

*   如何使用 `new.py` 启动一个新程序

*   如何使用 `argparse` 定义和验证命令行参数

*   如何使用 `pytest` 运行测试套件

*   如何迭代字符串的字符

*   在集合中计数元素的方法

*   如何使用 `if`/`elif` 语句创建决策树

*   如何格式化字符串

# 开始

在开始之前，请确保你已经阅读了前言中的“获取代码和测试”。一旦你有了代码仓库的本地副本，请进入 *01_dna* 目录：

```
$ cd 01_dna
```

在这里，你会找到几个 `solution*.py` 程序，以及测试和输入数据，你可以用它们来查看程序是否正确工作。为了了解你的程序应该如何工作，首先将第一个解决方案复制到一个名为 `dna.py` 的程序中：

```
$ cp solution1_iter.py dna.py
```

现在，不带参数或使用 `-h` 或 `--help` 标志运行该程序。它将打印使用文档（注意 *usage* 是输出的第一个词）：

```
$ ./dna.py
usage: dna.py [-h] DNA
dna.py: error: the following arguments are required: DNA
```

如果你得到类似“permission denied”的错误，你可能需要运行 `chmod +x dna.py` 来通过添加可执行位来更改程序的模式。

这是可复现性的首要要素之一。*程序应该提供关于其工作方式的文档。* 虽然通常会有像 *README* 文件甚至论文这样的东西来描述一个程序，但程序本身必须提供关于其参数和输出的文档。我将向你展示如何使用 `argparse` 模块来定义和验证参数，以及生成文档，这意味着程序生成的使用说明不可能出错。与 *README* 文件、变更日志等可能很快与程序开发不同步的情况相比，我希望你能认识到这种文档非常有效。

从使用行中你可以看到，程序期望像 `DNA` 这样的东西作为参数，所以让我们给它一个序列。如 Rosalind 页面上所述，程序按顺序打印每个碱基 *A*、*C*、*G* 和 *T* 的计数，每个计数之间用单个空格分隔：

```
$ ./dna.py ACCGGGTTTT
1 2 3 4
```

当你去 Rosalind.info 网站解决一个挑战时，你程序的输入将作为下载的文件提供；因此，我将编写程序，使其也能读取文件的内容。我可以使用 `cat`（*concatenate*的缩写）命令来打印 *tests/inputs* 目录中一个文件的内容：

```
$ cat tests/inputs/input2.txt
AGCTTTTCATTCTGACTGCAACGGGCAATATGTCTCTGTGTGGATTAAAAAAAGAGTGTCTGATAGCAGC
```

这与网站示例中显示的序列相同。因此，我知道程序的输出应该是这样的：

```
$ ./dna.py tests/inputs/input2.txt
20 12 17 21
```

在整本书中，我将使用 `pytest` 工具来运行测试，以确保程序按预期工作。当我运行 `pytest` 命令时，它将递归搜索当前目录以查找测试和看起来像测试的函数。请注意，如果你在 Windows 上，你可能需要运行 `python3 -m pytest` 或 `pytest.exe`。现在运行它，你应该会看到类似以下的内容，表明程序通过了 *tests/dna_test.py* 文件中找到的所有四个测试：

```
$ pytest
=========================== test session starts ===========================
...
collected 4 items

tests/dna_test.py ....                                              [100%]

============================ 4 passed in 0.41s ============================
```

测试软件的一个关键要素是，你*用已知的输入运行你的程序，并验证它是否产生了正确的输出*。虽然这似乎是一个显而易见的想法，但我曾不得不反对那些只是运行程序但从不验证其行为是否正确的“测试”方案。

## 使用 new.py 创建程序

如果你复制了其中一个解决方案，如上一节所示，那么请删除该程序，以便从头开始：

```
$ rm dna.py
```

在查看我的解决方案之前，我希望你尝试解决这个问题。如果你认为你拥有所需的所有信息，请随时跳到前面，编写你自己的 `dna.py` 版本，使用 `pytest` 运行提供的测试。如果你想一步一步地跟我学习如何编写程序和运行测试，请继续阅读。

本书中的每个程序都将接受一些命令行参数并创建一些输出，比如命令行上的文本或新文件。我将始终使用前言中描述的 `new.py` 程序来开始，但这并不是必需的。你可以按照你喜欢的任何方式编写程序，从任何你想要的起点开始，但你的程序应该具有相同的功能，例如生成使用说明和正确验证参数。

在 *01_dna* 目录中创建你的 `dna.py` 程序，因为该目录包含程序的测试文件。以下是我将如何开始 `dna.py` 程序。`--purpose` 参数将用于程序的文档中：

```
$ new.py --purpose 'Tetranucleotide frequency' dna.py
Done, see new script "dna.py."
```

如果你运行新的 `dna.py` 程序，你会看到它定义了许多命令行程序常见的不同类型参数：

```
$ ./dna.py --help
usage: dna.py [-h] [-a str] [-i int] [-f FILE] [-o] str

Tetranucleotide frequency 

positional arguments:
  str                   A positional argument 

optional arguments:
  -h, --help            show this help message and exit 
  -a str, --arg str     A named string argument (default: ) 
  -i int, --int int     A named integer argument (default: 0) 
  -f FILE, --file FILE  A readable file (default: None) 
  -o, --on              A boolean flag (default: False) 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO1-1)

`new.py` 中的 `--purpose` 在这里用于描述程序。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO1-2)

该程序接受一个位置字符串参数。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO1-3)




`-h` 和 `--help` 标志由 `argparse` 自动添加，并将触发使用说明。

![4](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO1-4)

这是一个命名选项，具有用于字符串值的短名称（`-a`）和长名称（`--arg`）。

![5](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO1-5)

这是一个命名选项，具有用于整数值的短名称（`-i`）和长名称（`--int`）。

![6](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO1-6)

这是一个命名选项，具有用于文件参数的短名称（`-f`）和长名称（`--file`）。

![7](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO1-7)

这是一个布尔标志，当 `-o` 或 `--on` 存在时为 `True`，当它们不存在时为 `False`。

此程序只需要 `str` 位置参数，你可以为 `metavar` 值使用 `DNA`，以向用户指示参数的含义。删除所有其他参数。请注意，你从不定义 `-h` 和 `--help` 标志，因为 `argparse` 在内部使用它们来响应使用请求。看看你是否能修改你的程序，直到它产生以下使用说明（如果你还不能产生使用说明，别担心，我将在下一节中展示）：

```
$ ./dna.py -h
usage: dna.py [-h] DNA

Tetranucleotide frequency

positional arguments:
  DNA         Input DNA sequence

optional arguments:
  -h, --help  show this help message and exit
```

如果你能设法让它工作，我想指出这个程序将只接受一个位置参数。如果你尝试用任何其他数量的参数运行它，程序将立即停止并打印错误消息：

```
$ ./dna.py AACC GGTT
usage: dna.py [-h] DNA
dna.py: error: unrecognized arguments: GGTT
```

同样，该程序将拒绝任何未知的标志或选项。只需很少的代码行，你就构建了一个记录在案的程序，该程序验证程序的参数。这是迈向可重复性的非常基本且重要的一步。

## 使用 argparse

`new.py` 创建的程序使用 `argparse` 模块来定义程序的参数、验证参数是否正确，并为用户创建使用文档。`argparse` 模块是一个*标准* Python 模块，这意味着它总是存在的。其他模块也可以做这些事情，你可以自由使用任何你喜欢的方法来处理程序的这一方面。只要确保你的程序能通过测试。

我为 *Tiny Python Projects* 编写了一个 `new.py` 版本，你可以在[该书的 GitHub 仓库的 *bin* 目录](https://oreil.ly/7romb)中找到。那个版本比我希望你使用的版本要简单一些。我将首先展示一个使用这个早期版本的 `new.py` 创建的 `dna.py` 版本：

```
#!/usr/bin/env python3 
""" Tetranucleotide frequency """ 

import argparse 

# --------------------------------------------------
def get_args(): 
    """ Get command-line arguments """ 

    parser = argparse.ArgumentParser( 
        description='Tetranucleotide frequency',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('dna', metavar='DNA', help='Input DNA sequence') 

    return parser.parse_args() 

# --------------------------------------------------
def main(): 
    """ Make a jazz noise here """

    args = get_args() 
    print(args.dna)   

# --------------------------------------------------
if __name__ == '__main__': 
    main()
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-1)

通俗的 *shebang*（`#!`）告诉操作系统使用 `env` 命令（*环境*）来查找 `python3` 以执行程序的其余部分。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-2)

这是整个程序或模块的 *docstring*（文档字符串）。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-3)

我导入 `argparse` 模块来处理命令行参数。

![4](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-4)

我总是定义一个 `get_args()` 函数来处理 `argparse` 代码。

![5](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-5)

这是一个函数的文档字符串。

![6](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-6)

`parser` 对象用于定义程序的参数。

![7](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-7)

我定义了一个 `dna` 参数，它将是位置参数，因为名称 `dna` *不*以破折号开头。`metavar` 是参数的简短描述，将出现在简短用法中。不需要其他参数。

![8](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-8)

该函数返回解析参数的结果。帮助标志或参数的任何问题都会导致 `argparse` 打印使用语句/错误消息并退出程序。

![9](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-9)

本书中的所有程序都将始终从 `main()` 函数开始。

![10](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-10)

`main()` 中的第一步将始终是调用 `get_args()`。如果此调用成功，则参数必须是有效的。

![11](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-11)

`DNA` 值在 `args.dna` 属性中可用，因为这是参数的名称。

![12](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO2-12)

这是 Python 程序中的一个常见惯用法，用于检测程序何时被执行（而不是被导入），并执行 `main()` 函数。

shebang 行在程序作为程序被调用时（如 `./dna.py`）由 Unix shell 使用。它在 Windows 上不起作用，在 Windows 上你需要运行 `python.exe dna.py` 来执行程序。

虽然这段代码完全足够，但从 `get_args()` 返回的值是一个 `argparse.Namespace` 对象，该对象在程序运行时*动态生成*。也就是说，我使用像 `parser.add_argument()` 这样的代码在*运行时*修改此对象的结构，因此 Python 无法在*编译时*确切知道解析后的参数中将有哪些属性或它们的类型是什么。虽然对你来说可能很明显，只能有一个必需的字符串参数，但代码中没有足够的信息让 Python 辨别这一点。

*编译*程序是将其转换为计算机可以执行的机器代码。一些语言，如 C，必须在运行前单独编译。Python 程序通常在一步中编译和运行，但仍然有一个编译阶段。一些错误可以在编译时捕获，而另一些错误直到运行时才会出现。例如，语法错误会阻止编译。编译时错误比运行时错误更可取。



为了理解为何这可能是个问题，我将修改`main()`函数以引入一个类型错误。也就是说，我将故意误用`args.dna`值的*类型*。除非另有说明，`argparse`从命令行返回的所有参数值都是字符串。如果我尝试将字符串`args.dna`除以整数值 2，Python 将引发异常并在运行时崩溃程序：

```
def main():
    args = get_args()
    print(args.dna / 2) 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO3-1)

将字符串除以整数将产生异常。

如果我运行程序，它会如预期般崩溃：

```
$ ./dna.py ACGT
Traceback (most recent call last):
  File "./dna.py", line 30, in <module>
    main()
  File "./dna.py", line 25, in main
    print(args.dna / 2)
TypeError: unsupported operand type(s) for /: 'str' and 'int'
```

我们聪明的大脑知道这是一个不可避免的错误，但 Python 无法看到问题所在。我需要的是一个*静态*的参数定义，该定义在程序运行时不能被修改。请继续阅读，了解类型注解和其他工具如何检测这类错误。

## 查找代码中错误的工具

这里的目标是编写正确、可复现的 Python 程序。是否有办法发现并避免像在数值运算中误用字符串这样的问题？`python3`解释器没有发现任何阻止我运行代码的问题。也就是说，程序在语法上是正确的，因此上一节中的代码会产生*运行时错误*，因为错误仅在我执行程序时发生。多年前我在一个团队工作时，我们开玩笑说：“如果它能编译，就发布它！”在 Python 中编码时，这显然是一种短视的做法。

我可以使用像 linter 和类型检查器这样的工具来发现代码中的某些问题。*Linters*是检查程序风格以及除语法错误之外的多种错误的工具。[`pylint`工具](https://www.pylint.org)是一个流行的 Python linter，我几乎每天都在使用。它能发现这个问题吗？显然不能，因为它给出了最大的赞许：

```
$ pylint dna.py

-------------------------------------------------------------------
Your code has been rated at 10.00/10 (previous run: 9.78/10, +0.22)
```

[`flake8`](https://oreil.ly/b3Qtj)工具是另一个我经常与`pylint`结合使用的 linter，因为它会报告不同类型的错误。当我运行`flake8 dna.py`时，我没有得到任何输出，这意味着它没有发现需要报告的错误。

[`mypy`](http://mypy-lang.org)工具是 Python 的静态*类型检查器*，这意味着它旨在发现误用的类型，例如试图将字符串除以数字。`pylint`和`flake8`都不是为捕获类型错误而设计的，因此我不能合理地惊讶它们错过了这个 bug。那么`mypy`有什么说法呢？

```
$ mypy dna.py
Success: no issues found in 1 source file
```

嗯，这有点令人失望；然而，你必须理解`mypy`未能报告问题*是因为没有类型信息*。也就是说，`mypy`没有信息表明将`args.dna`除以 2 是错误的。我很快会修复这个问题。

## 介绍命名元组

为了避免动态生成对象带来的问题，本书中的所有程序都将使用命名元组数据结构来静态定义来自`get_args()`的参数。*元组*本质上是不可变的列表，它们通常用于表示 Python 中的记录型数据结构。这里面有很多内容需要解析，所以让我们先回到列表。

首先，*列表*是项目的有序序列。项目可以是异构的；理论上，这意味着所有项目可以是不同的类型，但实际上，混合类型通常是个坏主意。我将使用`python3` REPL 来演示列表的一些方面。我建议你使用`help(list)`来阅读文档。

使用空方括号（`[]`）创建一个空列表来保存一些序列：

```
>>> seqs = []
```

`list()`函数也会创建一个新的空列表：

```
>>> seqs = list()
```

通过使用`type()`函数返回变量的类型来验证这是一个列表：

```
>>> type(seqs)
<class 'list'>
```

列表有方法可以将值添加到列表末尾，比如`list.append()`添加一个值：

```
>>> seqs.append('ACT')
>>> seqs
['ACT']
```

以及`list.extend()`添加多个值：

```
>>> seqs.extend(['GCA', 'TTT'])
>>> seqs
['ACT', 'GCA', 'TTT']
```

如果你在 REPL 中单独输入变量，它将被求值并字符串化为文本表示：

```
>>> seqs
['ACT', 'GCA', 'TTT']
```

这基本上与`print()`变量时发生的事情相同：

```
>>> print(seqs)
['ACT', 'GCA', 'TTT']
```

你可以使用索引*就地*修改任何值。记住 Python 中所有索引都是从 0 开始的，所以 0 是第一个元素。将第一个序列更改为`TCA`：

```
>>> seqs[0] = 'TCA'
```

验证它已被更改：

```
>>> seqs
['TCA', 'GCA', 'TTT']
```

与列表类似，元组是可能异构对象的有序序列。当你在一系列项目之间放置逗号时，你就是在创建一个元组：

```
>>> seqs = 'TCA', 'GCA', 'TTT'
>>> type(seqs)
<class 'tuple'>
```

通常会在元组值周围放置括号以使其更明确：

```
>>> seqs = ('TCA', 'GCA', 'TTT')
>>> type(seqs)
<class 'tuple'>
```

与列表不同，元组一旦创建就不能更改。如果你阅读`help(tuple)`，你会看到元组是一个*内置的不可变序列*，所以我不能添加值：

```
>>> seqs.append('GGT')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'tuple' object has no attribute 'append'
```

或修改现有值：

```
>>> seqs[0] = 'TCA'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

在 Python 中使用元组来表示记录是很常见的。例如，我可能表示一个具有唯一 ID 和碱基字符串的`Sequence`：

```
>>> seq = ('CAM_0231669729', 'GTGTTTATTCAATGCTAG')
```

虽然可以像使用列表一样使用索引从元组中获取值，但这很笨拙且容易出错。*命名元组*允许我为字段分配名称，这使得它们更符合人体工程学。要使用命名元组，我可以从`collections`模块导入`namedtuple()`函数：

```
>>> from collections import namedtuple
```

如图 1-2 所示，我使用`namedtuple()`函数创建一个具有`id`和`seq`字段的`Sequence`概念：

```
>>> Sequence = namedtuple('Sequence', ['id', 'seq'])
```

![mpfb 0102](img/mpfb_0102.png)

###### 图 1-2。`namedtuple()`函数生成一种创建`Sequence`类对象的方式，这些对象具有`id`和`seq`字段

这里的`Sequence`到底是什么？

```
>>> type(Sequence)
<class 'type'>
```

我刚刚创建了一个新类型。你可能会将`Sequence()`函数称为*工厂*，因为它是一个用于生成`Sequence`类新对象的函数。这些工厂函数和类名通常使用 TitleCase 命名约定以示区别。

就像我可以使用`list()`函数创建新列表一样，我可以使用`Sequence()`函数创建新的`Sequence`对象。我可以按*位置*传递`id`和`seq`值以匹配它们在类中定义的顺序：

```
>>> seq1 = Sequence('CAM_0231669729', 'GTGTTTATTCAATGCTAG')
>>> type(seq1)
<class '__main__.Sequence'>
```

或者我可以使用字段名称，并按我喜欢的任何顺序将它们作为键/值对传递：

```
>>> seq2 = Sequence(seq='GTGTTTATTCAATGCTAG', id='CAM_0231669729')
>>> seq2
Sequence(id='CAM_0231669729', seq='GTGTTTATTCAATGCTAG')
```

虽然可以使用索引来访问 ID 和序列：



## 为命名元组添加类型

…命名元组的全部意义在于使用字段名：

```
>>> 'ID = ' + seq1.id
'ID = CAM_0231669729'
>>> 'seq = ' + seq1.seq
'seq = GTGTTTATTCAATGCTAG'
```

记录的值保持不可变：

```
>>> seq1.id = 'XXX'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: can't set attribute
```

我经常希望保证一个值不会在代码中被意外更改。Python 没有办法声明一个变量是 *constant* 或不可变的。元组默认是不可变的，我认为使用一个不能被修改的数据结构来表示程序的参数是有意义的。输入是神圣的，应该（几乎）永远不会被修改。

## 为命名元组添加类型

`namedtuple()` 虽然很好，但我可以通过从 `typing` 模块导入 `NamedTuple` 类作为 `Sequence` 的基类来使其变得更好。此外，我可以使用这种语法为字段分配 *types*。注意在 REPL 中需要使用空行来表示代码块已完成：

```
>>> from typing import NamedTuple
>>> class Sequence(NamedTuple):
...     id: str
...     seq: str
...
```

你看到的 `...` 是行延续符。REPL 显示到目前为止输入的内容不是一个完整的表达式。你需要输入一个空行来让 REPL 知道你已经完成了代码块。

与 `namedtuple()` 方法一样，`Sequence` 是一个新类型：

```
>>> type(Sequence)
<class 'type'>
```

实例化一个新的 `Sequence` 对象的代码是相同的：

```
>>> seq3 = Sequence('CAM_0231669729', 'GTGTTTATTCAATGCTAG')
>>> type(seq3)
<class '__main__.Sequence'>
```

我仍然可以通过名称访问字段：

```
>>> seq3.id, seq3.seq
('CAM_0231669729', 'GTGTTTATTCAATGCTAG')
```

由于我定义了两个字段都是 `str` 类型，你可能认为这 *not* 会工作：

```
>>> seq4 = Sequence(id='CAM_0231669729', seq=3.14)
```

我很抱歉地告诉你，Python 本身会忽略类型信息。你可以看到我期望是 `str` 的 `seq` 字段实际上是一个 `float`：

```
>>> seq4
Sequence(id='CAM_0231669729', seq=3.14)
>>> type(seq4.seq)
<class 'float'>
```

那么这如何帮助我们呢？它在 REPL 中对我没有帮助，但在源代码中添加类型将允许像 `mypy` 这样的类型检查工具发现此类错误。

## 使用 NamedTuple 表示参数

我希望表示程序参数的数据结构包含类型信息。与 `Sequence` 类一样，我可以定义一个从 `NamedTuple` 类型派生的类，在其中我可以 *statically define the data structure with types*。我喜欢将这个类称为 `Args`，但你可以随便叫它什么。我知道这看起来可能像是用大锤敲最后一下钉子，但相信我，这种细节将来会得到回报。

最新的 `new.py` 使用了 `typing` 模块中的 `NamedTuple` 类。以下是我建议你定义和表示参数的方式：

```
#!/usr/bin/env python3
"""Tetranucleotide frequency"""

import argparse
from typing import NamedTuple 

class Args(NamedTuple): 
    """ Command-line arguments """
    dna: str 

# --------------------------------------------------
def get_args() -> Args: 
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Tetranucleotide frequency',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('dna', metavar='DNA', help='Input DNA sequence')

    args = parser.parse_args() 

    return Args(args.dna) 

# --------------------------------------------------
def main() -> None: 
    """ Make a jazz noise here """

    args = get_args()
    print(args.dna / 2) 

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO4-1)

从 `typing` 模块导入 `NamedTuple` 类。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO4-2)

定义一个基于 `NamedTuple` 类的参数 `class`。参见以下说明。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO4-3)

该类有一个名为 `dna` 的字段，其类型为 `str`。

![4](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO4-4)

`get_args()` 函数上的类型注解显示它返回一个 `Args` 类型的对象。

![5](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO4-5)

像以前一样解析参数。

![6](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO4-6)

返回一个新的 `Args` 对象，其中包含来自 `args.dna` 的单个值。

![7](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO4-7)

`main()` 函数没有 `return` 语句，所以它返回默认的 `None` 值。

![8](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO4-8)

这是来自早期程序的类型错误。

如果你在这个程序上运行 `pylint`，你可能会遇到错误 “Inheriting *NamedTuple*, which is not a class. (inherit-non-class)” 和 “Too few public methods (0/2) (too-few-public-methods).” 你可以通过将 “inherit-non-class” 和 “too-few-public-methods” 添加到你的 *pylintrc* 文件的 “disable” 部分来禁用这些警告，或者使用 GitHub 仓库根目录中包含的 *pylintrc* 文件。

如果你运行这个程序，你会看到它仍然创建了相同的未捕获异常。`flake8` 和 `pylint` 都会继续报告程序看起来没问题，但看看 `mypy` 现在告诉我什么：

```
$ mypy dna.py
dna.py:32: error: Unsupported operand types for / ("str" and "int")
Found 1 error in 1 file (checked 1 source file)
```

错误消息显示第 32 行的操作数有问题，这些操作数是除法 (`/`) 运算符的参数。我混合了字符串和整数值。如果没有类型注解，`mypy` 将无法发现这个错误。如果没有 `mypy` 的这个警告，我将不得不运行我的程序来找到它，确保执行包含错误的代码分支。在这种情况下，它相当明显和微不足道，但在一个有数百或数千行代码 (LOC)、许多函数和逻辑分支（如 `if`/`else`）的更大程序中，我可能不会偶然发现这个错误。我依赖类型和像 `mypy`（以及 `pylint` 和 `flake8` 等）这样的程序来纠正这类错误，而不是仅仅依赖测试，或者更糟的是，等待用户报告错误。

## 从命令行或文件读取输入

当你试图在 Rosalind.info 网站上证明你的程序有效时，你将下载一个包含程序输入的数据文件。通常，这些数据将比问题中描述的示例数据大得多。例如，这个问题的示例 DNA 字符串长 70 个碱基，但我为一次尝试下载的那个长 910 个碱基。

让我们使程序既能从命令行读取输入，也能从文本文件读取输入，这样你就不必从下载的文件中复制和粘贴内容。这是我使用的一个常见模式，我更喜欢在 `get_args()` 函数中处理这个选项，因为这涉及到处理命令行参数。

首先，更正程序，使其在不除法的情况下打印 `args.dna` 值：

```
def main() -> None:
    args = get_args()
    print(args.dna) 
```




![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO5-1)

移除除法类型错误。

检查它是否有效：

```
$ ./dna.py ACGT
ACGT
```

对于接下来的部分，你需要引入 `os` 模块来与你的操作系统交互。在顶部的其他 `import` 语句中添加 `import os`，然后在你的 `get_args()` 函数中添加这两行：

```
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Tetranucleotide frequency',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('dna', metavar='DNA', help='Input DNA sequence')

    args = parser.parse_args()

    if os.path.isfile(args.dna):  
        args.dna = open(args.dna).read().rstrip()   

    return Args(args.dna)
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO6-1)

检查 `dna` 值是否是一个文件。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO6-2)

调用 `open()` 打开一个文件句柄，然后链式调用 `fh.read()` 方法返回一个字符串，再链式调用 `str.rstrip()` 方法移除尾随空白。

`fh.read()` 函数会将*整个*文件读入一个变量。在这种情况下，输入文件很小，所以这应该没问题，但在生物信息学中处理千兆字节大小的文件是很常见的。对大文件使用 `read()` 可能会使你的程序甚至整个计算机崩溃。稍后我将向你展示如何逐行读取文件以避免这种情况。

现在用一个字符串值运行你的程序以确保它有效：

```
$ ./dna.py ACGT
ACGT
```

然后使用一个文本文件作为参数：

```
$ ./dna.py tests/inputs/input2.txt
AGCTTTTCATTCTGACTGCAACGGGCAATATGTCTCTGTGTGGATTAAAAAAAGAGTGTCTGATAGCAGC
```

现在你有了一个可以从两个来源读取输入的灵活程序。运行 `mypy dna.py` 以确保没有问题。

## 测试你的程序

你从 Rosalind 的描述中知道，给定输入 `ACGT`，程序应该打印 `1 1 1 1`，因为这是 *A*s、*C*s、*G*s 和 *T*s 的数量。在 *01_dna/tests* 目录中，有一个名为 *dna_test.py* 的文件，其中包含 `dna.py` 程序的测试。我为你编写了这些测试，这样你就可以看到使用一种方法来告诉你程序何时正确是什么样子。这些测试非常基础——给定一个输入字符串，程序应该打印四个核苷酸的正确计数。当程序报告正确的数字时，它就工作了。

在 *01_dna* 目录内，我希望你运行 `pytest`（或 `python3 -m pytest` 或在 Windows 上运行 `pytest.exe`）。该程序将递归搜索所有名称以 *test_* 开头或以 *_test.py* 结尾的文件。然后它将运行这些文件中所有名称以 *test_* 开头的函数。

当你运行 `pytest` 时，你会看到很多输出，其中大部分是失败的测试。要理解为什么这些测试失败，让我们看看 *tests/dna_test.py* 模块：

```
""" Tests for dna.py """ 

import os 
import platform 
from subprocess import getstatusoutput 

PRG = './dna.py' 
RUN = f'python {PRG}' if platform.system() == 'Windows' else PRG 
TEST1 = ('./tests/inputs/input1.txt', '1 2 3 4') 
TEST2 = ('./tests/inputs/input2.txt', '20 12 17 21')
TEST3 = ('./tests/inputs/input3.txt', '196 231 237 246')
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO7-1)

这是模块的文档字符串。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO7-2)

标准的 `os` 模块将与操作系统交互。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO7-3)

`platform` 模块用于确定这是否在 Windows 上运行。

![4](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO7-4)

从 `subprocess` 模块中，我导入一个函数来运行 `dna.py` 程序并捕获输出和状态。

![5](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO7-5)

以下几行是程序的全局变量。我倾向于避免使用全局变量，除非在我的测试中。在这里，我想定义一些我将在函数中使用的值。我喜欢使用大写名称来突出全局可见性。

![6](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO7-6)

`RUN` 变量决定了如何运行 `dna.py` 程序。在 Windows 上，必须使用 `python` 命令来运行 Python 程序，但在 Unix 平台上，`dna.py` 程序可以直接执行。

![7](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO7-7)

`TEST*` 变量是元组，定义了一个包含 DNA 字符串的文件和程序对该字符串的预期输出。

`pytest` 模块将按照测试文件中定义的顺序运行测试函数。我经常组织我的测试，使它们从最简单的情况进展到更复杂的情况，因此在失败后继续通常没有意义。例如，第一个测试总是测试程序是否存在。如果它不存在，那么运行更多测试就没有意义了。我建议你使用 `-x` 标志运行 `pytest`，以便在第一个失败的测试处停止，并使用 `-v` 标志进行详细输出。

让我们看看第一个测试。该函数名为 `test_exists()`，这样 `pytest` 就能找到它。在函数体中，我使用一个或多个 `assert` 语句来检查某个条件是否为*真*。^(1) 这里我断言程序 `dna.py` 存在。这就是为什么你的程序必须存在于这个目录中——否则测试将找不到它：

```
def test_exists(): 
    """ Program exists """

    assert os.path.exists(PRG) 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO8-1)

函数名必须以 `test_` 开头才能被 `pytest` 找到。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO8-2)

`os.path.exists()` 函数在给定参数是文件时返回 `True`。如果返回 `False`，则断言失败，此测试将失败。

我编写的下一个测试总是检查程序是否会为 `-h` 和 `--help` 标志生成使用说明。`subprocess.getstatusoutput()` 函数将使用短帮助和长帮助标志运行 `dna.py` 程序。在每种情况下，我都希望看到程序打印以单词 *usage:* 开头的文本。这不是一个完美的测试。它不检查文档是否准确，只检查它看起来是否可能是使用说明。我不觉得每个测试都需要完全详尽。以下是测试：

```
def test_usage() -> None:
    """ Prints usage """

    for arg in ['-h', '--help']: 
        rv, out = getstatusoutput(f'{RUN} {arg}') 
        assert rv == 0 
        assert out.lower().startswith('usage:') 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO9-1)

遍历短帮助和长帮助标志。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO9-2)

使用参数运行程序并捕获返回值和输出。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO9-3)




验证程序报告的成功退出值为 0。

![4](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO9-4)

断言程序的小写输出以文本 `usage:` 开头。

命令行程序通常通过返回非零值向操作系统指示错误。如果程序运行成功，它应该返回 `0`。有时这个非零值可能对应某个内部错误代码，但通常它只表示出了问题。我编写的程序同样会始终力求在成功运行时报告 `0`，在出现错误时报告某个非零值。

接下来，我想确保程序在没有参数时会终止：

```python
def test_dies_no_args() -> None:
    """ Dies with no arguments """

    rv, out = getstatusoutput(RUN) 
    assert rv != 0 
    assert out.lower().startswith('usage:') 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO10-1)

捕获在没有参数的情况下运行程序的返回值和输出。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO10-2)

验证返回值是一个非零的失败代码。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO10-3)

检查输出是否看起来像一个用法说明。

在测试的这个阶段，我知道我有一个名称正确的程序，可以运行以生成文档。这意味着程序至少在语法上是正确的，这是一个不错的测试起点。如果你的程序有拼写错误，那么你将被迫先纠正这些错误才能达到这一步。

## 运行程序以测试输出

现在我需要看看程序是否做了它应该做的事情。测试程序的方法有很多，我喜欢使用两种我称之为*由内而外*和*由外而内*的基本方法。由内而外的方法从测试程序内部的单个函数开始。这通常被称为*单元*测试，因为函数可能被视为计算的基本单元，我将在解决方案部分讨论这个。我将从由外而内的方法开始。这意味着我将像用户运行程序一样从命令行运行它。这是一种整体性的方法，用于检查代码的各个部分是否能协同工作以产生正确的输出，因此有时也被称为*集成*测试。

第一个这样的测试将 DNA 字符串作为命令行参数传递，并检查程序是否产生正确格式化的正确计数：

```python
def test_arg():
    """ Uses command-line arg """

    for file, expected in [TEST1, TEST2, TEST3]: 
        dna = open(file).read() 
        retval, out = getstatusoutput(f'{RUN} {dna}') 
        assert retval == 0 
        assert out == expected 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO11-1)

将元组解包为包含 DNA 字符串的 `file` 和使用此输入运行程序时的 `expected` 值。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO11-2)

打开文件并从内容中读取 `dna`。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO11-3)

使用函数 `subprocess.getstatusoutput()` 运行给定的 DNA 字符串，该函数同时提供程序的返回值和文本输出（也称为 `STDOUT`，发音为 *standard out*）。

![4](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO11-4)

断言返回值为 `0`，表示成功（或 0 个错误）。

![5](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO11-5)

断言程序的输出是预期的数字字符串。

下一个测试几乎相同，但这次我将文件名作为参数传递给程序，以验证它是否正确地从文件中读取 DNA：

```python
def test_file():
    """ Uses file arg """

    for file, expected in [TEST1, TEST2, TEST3]:
        retval, out = getstatusoutput(f'{RUN} {file}') 
        assert retval == 0
        assert out == expected
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO12-1)

与第一个测试的唯一区别是我传递的是文件名而不是文件内容。

既然你已经查看了测试，请回去再次运行测试。这次，使用 `pytest -xv`，其中 `-v` 标志用于详细输出。由于 `-x` 和 `-v` 都是短标志，你可以将它们组合为 `-xv` 或 `-vx`。仔细阅读输出，并注意它试图告诉你程序正在打印 DNA 序列，但测试期望的是一串数字：

```
$ pytest -xv
============================= test session starts ==============================
...

tests/dna_test.py::test_exists PASSED                                    [ 25%]
tests/dna_test.py::test_usage PASSED                                     [ 50%]
tests/dna_test.py::test_arg FAILED                                       [ 75%]

=================================== FAILURES ===================================
___________________________________ test_arg ___________________________________

    def test_arg():
        """ Uses command-line arg """

        for file, expected in [TEST1, TEST2, TEST3]:
            dna = open(file).read()
            retval, out = getstatusoutput(f'{RUN} {dna}')
            assert retval == 0
>           assert out == expected  
E           AssertionError: assert 'ACCGGGTTTT' == '1 2 3 4'  
E             - 1 2 3 4
E             + ACCGGGTTTT

tests/dna_test.py:36: AssertionError
=========================== short test summary info ============================
FAILED tests/dna_test.py::test_arg - AssertionError: assert 'ACCGGGTTTT' == '...
!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!!!
========================= 1 failed, 2 passed in 0.35s ==========================
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO13-1)

此行开头的 `>` 表示这是错误的来源。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO13-2)

程序的输出是字符串 `ACCGGGTTTT`，但预期值是 `1 2 3 4`。由于它们不相等，因此引发了 `AssertionError` 异常。

让我们修复它。如果你认为你知道如何完成程序，请直接跳到你的解决方案。首先，也许尝试运行你的程序以验证它是否报告了正确数量的 *A*：

```
$ ./dna.py A
1 0 0 0
```

然后是 *C*：

```
$ ./dna.py C
0 1 0 0
```

以此类推，处理 *G* 和 *T*。然后运行 `pytest` 看看它是否通过了所有测试。

在你有了一个可运行的版本后，考虑尝试尽可能多地找到不同的方法来获得相同的答案。这被称为*重构*程序。你需要从一个正确运行的东西开始，然后尝试改进它。改进可以通过多种方式来衡量。也许你找到一种方法用更少的代码表达相同的想法，或者你找到一个运行更快的解决方案。无论你使用什么指标，都要持续运行 `pytest` 以确保程序是正确的。

# 解决方案 1：迭代并计算字符串中的字符



如果你不知从何入手，我将与你一起完成第一个解决方案。目标是遍历 DNA 字符串中的所有碱基。因此，我首先需要在 REPL 中通过赋值创建一个名为`dna`的变量：

```python
>>> dna = 'ACGT'
```

请注意，任何用引号（单引号或双引号）括起来的值都是一个字符串。在 Python 中，即使单个字符也被视为字符串。我经常使用`type()`函数来验证变量的类型，这里我看到`dna`属于`str`（字符串）类：

```python
>>> type(dna)
<class 'str'>
```

在 REPL 中输入`help(str)`可以查看所有可用的字符串操作方法。这种数据类型在基因组学中尤为重要，因为字符串构成了大量数据。

用 Python 的术语来说，我想要*迭代*字符串的字符，在本例中即 DNA 的核苷酸。一个`for`循环就能实现这一点。Python 将字符串视为有序的字符序列，`for`循环会从头到尾访问每个字符：

```python
>>> for base in dna: 
...     print(base)  
...
A
C
G
T
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO14-1)

`dna`字符串中的每个字符都将被复制到`base`变量中。你可以将其命名为`char`，或代表*字符*的`c`，或任何你喜欢的名字。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO14-2)

每次调用`print()`都会以换行符结束，因此你会看到每个碱基单独占一行。

稍后你会看到，`for`循环可以用于列表、字典、集合以及文件中的行——基本上任何可迭代的数据结构。

## 统计核苷酸

现在我知道如何遍历序列中的每个碱基了，我需要统计每个碱基的数量，而不是打印它。这意味着我需要一些变量来跟踪四种核苷酸各自的数量。一种方法是创建四个变量来保存整数计数，每个碱基一个。我将通过将初始值设置为`0`来*初始化*四个计数变量：

```python
>>> count_a = 0
>>> count_c = 0
>>> count_g = 0
>>> count_t = 0
```

我可以使用之前展示的元组解包语法在一行中完成：

```python
>>> count_a, count_c, count_g, count_t = 0, 0, 0, 0
```

我需要查看每个碱基，并确定要*递增*哪个变量，使其值增加 1。例如，如果当前的`base`是*C*，那么我应该递增`count_c`变量。我可以这样写：

```python
for base in dna:
    if base == 'C': 
        count_c = count_c + 1 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO15-1)

`==`运算符用于比较两个值是否相等。这里我想知道当前的`base`是否等于字符串`C`。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO15-2)

将`count_c`设置为比当前值大 1。

`==`运算符用于比较两个值是否相等。它可以比较两个字符串或两个数字。我之前展示过，如果混合使用字符串和数字进行除法运算（使用`/`）会引发异常。如果使用这个运算符时混合类型，例如`'3' == 3`，会发生什么？在不先比较类型的情况下，使用这个运算符安全吗？

如图 1-3 所示，递增变量的一种更简短的方法是使用`+=`运算符，将表达式右侧（通常记为 RHS）的值加到左侧（或 LHS）的值上：

![mpfb 0103](img/mpfb_0103.png)

###### 图 1-3. `+=`运算符会将右侧的值加到左侧的变量上

由于我需要检查四种核苷酸，我需要一种方法来组合另外三个`if`表达式。Python 中的语法是使用`elif`表示*否则如果*，使用`else`表示任何最终或默认情况。以下是我可以在程序或 REPL 中输入的一段代码，实现一个简单的决策树：

```python
dna = 'ACCGGGTTTT'
count_a, count_c, count_g, count_t = 0, 0, 0, 0
for base in dna:
    if base == 'A':
        count_a += 1
    elif base == 'C':
        count_c += 1
    elif base == 'G':
        count_g += 1
    elif base == 'T':
        count_t += 1
```

我应该得到排序后每个碱基的计数分别为 1、2、3 和 4：

```python
>>> count_a, count_c, count_g, count_t
(1, 2, 3, 4)
```

现在我需要向用户报告结果：

```python
>>> print(count_a, count_c, count_g, count_t)
1 2 3 4
```

这正是程序预期的输出。请注意，`print()`可以接受多个值进行打印，并在每个值之间插入一个空格。如果你在 REPL 中阅读`help(print)`，你会发现可以使用`sep`参数来更改此行为：

```python
>>> print(count_a, count_c, count_g, count_t, sep='::')
1::2::3::4
```

`print()`函数还会在输出末尾添加一个换行符，同样可以使用`end`选项进行更改：

```python
>>> print(count_a, count_c, count_g, count_t, end='\n-30-\n')
1 2 3 4
-30-
```

## 编写并验证解决方案

使用前面的代码，你应该能够创建一个通过所有测试的程序。在编写时，我建议你定期运行`pylint`、`flake8`和`mypy`来检查源代码中潜在的错误。我甚至更进一步，建议你为这些工具安装`pytest`扩展，以便你可以常规性地进行此类测试：

```bash
$ python3 -m pip install pytest-pylint pytest-flake8 pytest-mypy
```

或者，我在 GitHub 仓库的根目录中放置了一个*requirements.txt*文件，列出了我在本书中将使用的各种依赖项。你可以使用以下命令安装所有这些模块：

```bash
$ python3 -m pip install -r requirements.txt
```

有了这些扩展，你可以运行以下命令，不仅运行*tests/dna_test.py*文件中定义的测试，还使用这些工具进行代码检查和类型检查：

```bash
$ pytest -xv --pylint --flake8 --mypy tests/dna_test.py
========================== test session starts ===========================
...
collected 7 items

tests/dna_test.py::FLAKE8 SKIPPED                                  [ 12%]
tests/dna_test.py::mypy PASSED                                     [ 25%]
tests/dna_test.py::test_exists PASSED                              [ 37%]
tests/dna_test.py::test_usage PASSED                               [ 50%]
tests/dna_test.py::test_dies_no_args PASSED                        [ 62%]
tests/dna_test.py::test_arg PASSED                                 [ 75%]
tests/dna_test.py::test_file PASSED                                [ 87%]
::mypy PASSED                                                      [100%]
================================== mypy ==================================

Success: no issues found in 1 source file
====================== 7 passed, 1 skipped in 0.58s ======================
```

当缓存版本显示自上次测试以来没有任何更改时，某些测试会被跳过。使用`---cache-clear`选项运行`pytest`可以强制运行测试。此外，如果你的代码格式或缩进不正确，你可能会发现代码检查测试失败。你可以使用`yapf`或`black`自动格式化代码。大多数 IDE 和编辑器都提供自动格式化选项。

这需要输入很多内容，因此我在目录中为你创建了一个*Makefile*形式的快捷方式：

```bash
$ cat Makefile
.PHONY: test

test:
	python3 -m pytest -xv --flake8 --pylint --pylint-rcfile=../pylintrc \
    --mypy dna.py tests/dna_test.py

all:
	../bin/all_test.py dna.py
```



你可以通过阅读附录 A 来了解更多关于这些文件的信息。目前，只需理解一点：如果你的系统上安装了`make`，你可以使用命令`make test`来运行`Makefile`中`test`目标里的命令。如果你没有安装`make`或者不想使用它，那也没关系，但我建议你探索一下如何使用`Makefile`来记录和自动化流程。

编写一个能通过测试的`dna.py`版本有很多方法，我希望在你阅读解决方案之前，能鼓励你继续探索。最重要的是，我想让你习惯于修改程序然后运行测试来查看其是否有效。这就是*测试驱动开发*的循环，我首先创建一些度量标准来判断程序何时正确运行。在这个例子中，这个标准就是由`pytest`运行的`dna_test.py`程序。

测试确保我不会偏离目标，同时也让我知道何时满足了程序的要求。它们是规格说明（也称为*规范*）的具体化身，变成了一个我可以执行的程序。否则，我怎么知道一个程序何时工作正常或完成了呢？或者，正如 Louis Srygley 所说，“没有需求或设计，编程就是在空文本文件中添加错误的艺术。”

测试对于创建可重现的程序至关重要。除非你能绝对且自动地证明你的程序在运行良好和不良数据时的正确性和可预测性，否则你就不是在编写好的软件。

# 其他解决方案

我在本章前面编写的程序是 GitHub 仓库中的`solution1_iter.py`版本，因此我不会费心回顾那个版本。我想向你展示几个从更简单到更复杂思想的替代解决方案。请不要认为这意味着它们从更差到更好。所有版本都通过了测试，因此它们都是同样有效的。重点是探索 Python 为解决常见问题所提供的功能。请注意，我将省略它们都共有的代码，例如`get_args()`函数。

## 解决方案 2：创建一个 count() 函数并添加单元测试

我想展示的第一个变体将把`main()`函数中所有进行计数的代码移动到一个`count()`函数中。你可以在程序中的任何位置定义这个函数，但我通常喜欢先放`get_args()`，然后是`main()`，接着是其他函数，但*在*调用`main()`的最后几行代码*之前*。

对于以下函数，你还需要导入`typing.Tuple`值：

```python
def count(dna: str) -> Tuple[int, int, int, int]: 
    """ Count bases in DNA """

    count_a, count_c, count_g, count_t = 0, 0, 0, 0 
    for base in dna:
        if base == 'A':
            count_a += 1
        elif base == 'C':
            count_c += 1
        elif base == 'G':
            count_g += 1
        elif base == 'T':
            count_t += 1

    return (count_a, count_c, count_g, count_t) 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO16-1)

类型表明该函数接受一个字符串并返回一个包含四个整数值的元组。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO16-2)

这是来自`main()`函数中执行计数的代码。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO16-3)

返回四个计数的元组。

将这段代码移入函数有很多原因。首先，这是一个*计算单元*——给定一个 DNA 字符串，返回四核苷酸频率——因此将其封装起来是有意义的。这将使`main()`更短、更可读，并允许我为该函数编写单元测试。由于该函数名为`count()`，我喜欢将单元测试命名为`test_count()`。出于方便考虑，我将这个函数放在了`dna.py`程序中`count()`函数的后面，而不是放在`dna_test.py`程序中。对于简短的程序，我倾向于将函数和单元测试一起放在源代码中，但随着项目规模增大，我会将单元测试隔离到单独的模块中。以下是测试函数：

```python
def test_count() -> None: 
    """ Test count """

    assert count('') == (0, 0, 0, 0) 
    assert count('123XYZ') == (0, 0, 0, 0)
    assert count('A') == (1, 0, 0, 0) 
    assert count('C') == (0, 1, 0, 0)
    assert count('G') == (0, 0, 1, 0)
    assert count('T') == (0, 0, 0, 1)
    assert count('ACCGGGTTTT') == (1, 2, 3, 4)
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO17-1)

函数名必须以`test_`开头才能被`pytest`发现。这里的类型表明测试不接受任何参数，并且由于它没有`return`语句，因此返回默认的`None`值。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO17-2)

我喜欢用预期值和意外值来测试函数，以确保它们返回合理的结果。空字符串应该返回全零。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO17-3)

其余的测试确保每个碱基都报告在正确的位置。

为了验证我的函数是否有效，我可以对`dna.py`程序使用`pytest`：

```bash
$ pytest -xv dna.py
=========================== test session starts ===========================
...

dna.py::test_count PASSED                                           [100%]

============================ 1 passed in 0.01s ============================
```

第一个测试传递空字符串，并期望所有计数都为零。老实说，这是一个判断。你可能决定你的程序应该向用户抱怨没有输入。也就是说，可以使用空字符串作为输入运行程序，这个版本将报告以下内容：

```bash
$ ./dna.py ""
0 0 0 0
```

同样，如果我传递一个空文件，我会得到相同的答案。使用`touch`命令创建一个空文件：

```bash
$ touch empty
$ ./dna.py empty
0 0 0 0
```

在 Unix 系统上，`/dev/null`是一个特殊的文件句柄，它不返回任何内容：

```bash
$ ./dna.py /dev/null
0 0 0 0
```

你可能觉得没有输入是一个错误，并这样报告它。测试的重点在于它迫使我思考这个问题。例如，如果给`count()`函数一个空字符串，它应该返回零还是引发异常？程序是否应该在空输入时崩溃并以非零状态退出？这些都是你必须为你的程序做出的决定。

现在我在`dna.py`代码中有了一个单元测试，我可以对该文件运行`pytest`来查看它是否通过：

```bash
$ pytest -v dna.py
============================ test session starts =============================
...
collected 1 item

dna.py::test_count PASSED                                              [100%]

============================= 1 passed in 0.01s ==============================
```

当我编写代码时，我喜欢编写只做一件有限事情的函数，并使用尽可能少的参数。然后我喜欢编写一个名称类似`test_`加上函数名的测试，通常就在源代码中该函数的后面。如果我发现有很多这类单元测试，我可能会决定将它们移动到一个单独的文件中，并让`pytest`执行该文件。

要使用这个新函数，请按如下方式修改`main()`：

```python
def main() -> None:
    args = get_args()
    count_a, count_c, count_g, count_t = count(args.dna) 
    print('{} {} {} {}'.format(count_a, count_c, count_g, count_t)) 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO18-1)



将 `count()` 返回的四个值解包到单独的变量中。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO18-2)

使用 `str.format()` 创建输出字符串。

让我们暂时关注一下 Python 的 `str.format()`。如 图 1-4 所示，字符串 `'{} {} {} {}'` 是我想要生成的输出的模板，我正在*直接在字符串字面量上调用* `str.format()` 函数。这是 Python 中的一个常见惯用法，你也会在 `str.join()` 函数中看到。重要的是要记住，在 Python 中，即使是一个字面字符串（一个在源代码中用引号实际存在的字符串）也是一个*对象*，你可以对其调用*方法*。

![mpfb 0104](img/mpfb_0104.png)

###### 图 1-4. `str.format()` 函数使用包含花括号的模板来定义占位符，这些占位符将用参数的值填充

字符串模板中的每个 `{}` 都是作为函数参数提供的某个值的占位符。使用此函数时，你需要确保占位符的数量与参数的数量相同。参数按照提供的顺序插入。我稍后会详细讨论 `str.format()` 函数。

我并非必须解包 `count()` 函数返回的元组。如果我在前面添加一个星号（`*`）来“展开”它，我可以将整个元组作为参数传递给 `str.format()` 函数。这告诉 Python 将元组扩展为其值：

```
def main() -> None:
    args = get_args()
    counts = count(args.dna) 
    print('{} {} {} {}'.format(*counts)) 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO19-1)

`counts` 变量是一个包含整数碱基计数的 4 元组。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO19-2)

`*counts` 语法会将元组扩展为格式字符串所需的四个值；否则，元组将被解释为单个值。

由于我只使用 `counts` 变量一次，我可以跳过赋值，将其缩减为一行：

```
def main() -> None:
    args = get_args()
    print('{} {} {} {}'.format(*count(args.dna))) 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO20-1)

将 `count()` 的返回值直接传递给 `str.format()` 方法。

第一种解决方案可以说更容易阅读和理解，并且像 `flake8` 这样的工具能够发现 `{}` 占位符的数量与变量数量不匹配的情况。简单、详细、清晰的代码通常比紧凑、巧妙的代码更好。不过，了解元组解包和变量展开是很有好处的，因为我将在后面的程序中使用这些想法。

## 解决方案 3：使用 `str.count()`

前面的 `count()` 函数结果相当冗长。我可以使用 `str.count()` 方法用一行代码编写该函数。此函数将计算一个字符串在另一个字符串中出现的次数。让我在 REPL 中向你展示：

```
>>> seq = 'ACCGGGTTTT'
>>> seq.count('A')
1
>>> seq.count('C')
2
```

如果未找到字符串，它将报告 `0`，这使得即使输入序列缺少一个或多个碱基，也可以安全地计算所有四种核苷酸：

```
>>> 'AAA'.count('T')
0
```

以下是使用此想法的 `count()` 函数的新版本：

```
def count(dna: str) -> Tuple[int, int, int, int]: 
    """ Count bases in DNA """

    return (dna.count('A'), dna.count('C'), dna.count('G'), dna.count('T')) 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO21-1)

函数签名与之前相同。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO21-2)

为四种碱基中的每一种调用 `dna.count()` 方法。

这段代码简洁得多，我可以使用相同的单元测试来验证其正确性。这是一个关键点：*函数应该像黑匣子一样工作*。也就是说，我不知道也不关心盒子里发生了什么。某些东西进去，一个答案出来，我只真正关心答案是否正确。只要对外的契约——参数和返回值——保持不变，我就可以自由地改变盒子内部发生的事情。

这是在 `main()` 函数中使用 Python 的 f-string 语法创建输出字符串的另一种方式：

```
def main() -> None:
    args = get_args()
    count_a, count_c, count_g, count_t = count(args.dna) 
    print(f'{count_a} {count_c} {count_g} {count_t}') 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO22-1)

将元组解包到四个计数变量中。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO22-2)

使用 f-string 执行变量插值。

它被称为 *f-string*，因为 `f` 在引号之前。我使用助记符 *format* 来提醒我这是用于格式化字符串的。Python 还有一个 *raw* 字符串，前面带有 `r`，我稍后会讨论。Python 中的所有字符串——普通字符串、f-字符串或 r-字符串——都可以用单引号或双引号括起来。这没有区别。

使用 f-string，`{}` 占位符可以执行*变量插值*，这是一个价值 50 美分的词，意思是将变量转换为其内容。这些花括号甚至可以执行代码。例如，`len()` 函数将返回字符串的长度，可以在花括号内运行：

```
>>> seq = 'ACGT'
>>> f'The sequence "{seq}" has {len(seq)} bases.'
'The sequence "ACGT" has 4 bases.'
```

我通常发现 f-string 比使用 `str.format()` 的等效代码更容易阅读。你选择哪种主要是一个风格决定。我建议选择使你的代码更具可读性的那种。

## 解决方案 4：使用字典计算所有字符

到目前为止，我已经讨论了 Python 的字符串、列表和元组。下一个解决方案介绍了*字典*，它们是键/值存储。我想展示一个 `count()` 函数的版本，它在内部使用字典，这样我就可以触及一些需要理解的重要点：

```
def count(dna: str) -> Tuple[int, int, int, int]: 
    """ Count bases in DNA """

    counts = {} 
    for base in dna: 
        if base not in counts: 
            counts[base] = 0 
        counts[base] += 1 

    return (counts.get('A', 0), 
            counts.get('C', 0),
            counts.get('G', 0),
            counts.get('T', 0))
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO23-1)

在内部我将使用一个字典，但函数签名没有任何变化。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO23-2)

初始化一个空字典来保存 `counts`。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO23-3)

使用 `for` 循环遍历序列。

![4](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO23-4)

检查该碱基是否尚未存在于字典中。

![5](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO23-5)

将此碱基的值初始化为 `0`。

![6](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO23-6)

将此碱基的计数加 1。

![7](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO23-7)



使用 `dict.get()` 方法来获取每个碱基的计数，或使用默认值 `0`。

同样，这个函数的契约——类型签名——没有改变。它仍然是一个字符串输入，一个包含四个整数的元组输出。在函数内部，我将使用一个字典，并用空花括号初始化它：

```
>>> counts = {}
```

我也可以使用 `dict()` 函数。两种方式没有优劣之分：

```
>>> counts = dict()
```

我可以使用 `type()` 函数来检查这是一个字典：

```
>>> type(counts)
<class 'dict'>
```

`isinstance()` 函数是检查变量类型的另一种方式：

```
>>> isinstance(counts, dict)
True
```

我的目标是创建一个字典，其中每个碱基作为*键*，它出现的次数作为*值*。例如，给定序列 `ACCGGGTTT`，我希望 `counts` 看起来像这样：

```
>>> counts
{'A': 1, 'C': 2, 'G': 3, 'T': 4}
```

我可以使用方括号和键名来访问任何值，如下所示：

```
>>> counts['G']
3
```

如果我尝试访问一个不存在的字典键，Python 会引发 `KeyError` 异常：

```
>>> counts['N']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'N'
```

我可以使用 `in` 关键字来查看一个键是否存在于字典中：

```
>>> 'N' in counts
False
>>> 'T' in counts
True
```

当我遍历序列中的每个碱基时，我需要检查该碱基是否存在于 `counts` 字典中。如果不存在，我需要将其初始化为 `0`。然后我就可以安全地使用 `+=` 赋值来将碱基的计数增加 1：

```
>>> seq = 'ACCGGGTTTT'
>>> counts = {}
>>> for base in seq:
...     if not base in counts:
...         counts[base] = 0
...     counts[base] += 1
...
>>> counts
{'A': 1, 'C': 2, 'G': 3, 'T': 4}
```

最后，我想返回一个包含每个碱基计数的四元组。你可能认为这样做是可行的：

```
>>> counts['A'], counts['C'], counts['G'], counts['T']
(1, 2, 3, 4)
```

但请想一想，如果序列中缺少其中一个碱基会发生什么。这能通过我写的单元测试吗？绝对不能。它会在使用空字符串的第一个测试上失败，因为它会生成一个 `KeyError` 异常。向字典请求值的安全方式是使用 `dict.get()` 方法。如果键不存在，则返回 `None`：

```
>>> counts.get('T')
4
>>> counts.get('N')
```

`dict.get()` 方法接受一个可选的第二个参数，即当键不存在时返回的默认值，因此这是返回碱基计数四元组的最安全方式：

```
>>> counts.get('A', 0), counts.get('C', 0), counts.get('G', 0),
    counts.get('T', 0)
(1, 2, 3, 4)
```

无论你在 `count()` 函数中写什么，确保它能通过 `test_count()` 单元测试。

## 解决方案 5：仅计算所需的碱基

前面的解决方案会计算输入序列中的每个字符，但如果我只想计算四种核苷酸呢？在这个解决方案中，我将初始化一个字典，将所需的碱基作为键，值设为 `0`。我还需要引入 `typing.Dict` 来运行这段代码：

```
def count(dna: str) -> Dict[str, int]: 
    """ Count bases in DNA """

    counts = {'A': 0, 'C': 0, 'G': 0, 'T': 0} 
    for base in dna: 
        if base in counts: 
            counts[base] += 1 

    return counts 
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO24-1)

签名现在表明我将返回一个字典，其键是字符串，值是整数。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO24-2)

用四个碱基作为键，值为 `0` 来初始化 `counts` 字典。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO24-3)

遍历碱基。

![4](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO24-4)

检查该碱基是否作为键存在于 `counts` 字典中。

![5](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO24-5)

如果是，则将该碱基的 `counts` 增加 1。

![6](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO24-6)

返回 `counts` 字典。

由于 `count()` 函数现在返回的是字典而不是元组，`test_count()` 函数需要更改：

```
def test_count() -> None:
    """ Test count """

    assert count('') == {'A': 0, 'C': 0, 'G': 0, 'T': 0} 
    assert count('123XYZ') == {'A': 0, 'C': 0, 'G': 0, 'T': 0} 
    assert count('A') == {'A': 1, 'C': 0, 'G': 0, 'T': 0}
    assert count('C') == {'A': 0, 'C': 1, 'G': 0, 'T': 0}
    assert count('G') == {'A': 0, 'C': 0, 'G': 1, 'T': 0}
    assert count('T') == {'A': 0, 'C': 0, 'G': 0, 'T': 1}
    assert count('ACCGGGTTTT') == {'A': 1, 'C': 2, 'G': 3, 'T': 4}
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO25-1)

返回的字典将始终包含键 `A`、`C`、`G` 和 `T`。即使是空字符串，这些键也会存在并设置为 `0`。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO25-2)

所有其他测试的输入相同，但现在我检查答案是否以字典形式返回。

编写这些测试时，请注意字典中键的顺序并不重要。以下代码中的两个字典内容相同，尽管定义方式不同：

```
>>> counts1 = {'A': 1, 'C': 2, 'G': 3, 'T': 4}
>>> counts2 = {'T': 4, 'G': 3, 'C': 2, 'A': 1}
>>> counts1 == counts2
True
```

我要指出的是，`test_count()` 函数测试函数以确保其正确性，同时也作为文档。阅读这些测试有助于我了解函数可能的输入和预期输出的结构。

以下是我需要如何更改 `main()` 函数以使用返回的字典：

```
def main() -> None:
    args = get_args()
    counts = count(args.dna) 
    print('{} {} {} {}'.format(counts['A'], counts['C'], counts['G'], 
                               counts['T']))
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO26-1)

`counts` 现在是一个字典。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO26-2)

使用 `str.format()` 方法，利用字典中的值来创建输出。

## 解决方案 6：使用 `collections.defaultdict()`

通过使用 `collections` 模块中的 `defaultdict()` 函数，我可以摆脱之前所有初始化字典和检查键等操作：

```
>>> from collections import defaultdict
```

当我使用 `defaultdict()` 函数创建一个新字典时，我告诉它值的默认类型。我不再需要在使用键之前检查它是否存在，因为 `defaultdict` 类型会自动创建我引用的任何键，并使用默认类型的代表值。对于计算核苷酸的情况，我想使用 `int` 类型：

```
>>> counts = defaultdict(int)
```

默认的 `int` 值将是 `0`。任何对不存在的键的引用都会导致它被创建，值为 `0`：

```
>>> counts['A']
0
```

这意味着我可以一步完成实例化和增加任何碱基的计数：

```
>>> counts['C'] += 1
>>> counts
defaultdict(<class 'int'>, {'A': 0, 'C': 1})
```

以下是我如何使用这个想法重写 `count()` 函数：



```
def count(dna: str) -> Dict[str, int]:
    """ 统计 DNA 中的碱基 """

    counts: Dict[str, int] = defaultdict(int) 

    for base in dna:
        counts[base] += 1 

    return counts
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO27-1)

`counts` 将是一个具有整数值的 `defaultdict`。这里的类型注解是 `mypy` 所要求的，以便它能确信返回值是正确的。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO27-2)

我可以安全地为这个碱基递增 `counts`。

`test_count()` 函数看起来很不一样。我一眼就能看出答案与之前的版本非常不同：

```
def test_count() -> None:
    """ 测试 count 函数 """

    assert count('') == {} 
    assert count('123XYZ') == {'1': 1, '2': 1, '3': 1, 'X': 1, 'Y': 1, 'Z': 1} 
    assert count('A') == {'A': 1} 
    assert count('C') == {'C': 1}
    assert count('G') == {'G': 1}
    assert count('T') == {'T': 1}
    assert count('ACCGGGTTTT') == {'A': 1, 'C': 2, 'G': 3, 'T': 4}
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO28-1)

给定一个空字符串，将返回一个空字典。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO28-2)

请注意，字符串中的每个字符都是字典中的一个键。

![3](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO28-3)

只有 `A` 存在，计数为 1。

鉴于返回的字典可能不包含所有碱基，`main()` 中的代码需要使用 `count.get()` 方法来检索每个碱基的频率：

```
def main() -> None:
    args = get_args()
    counts = count(args.dna) 
    print(counts.get('A', 0), counts.get('C', 0), counts.get('G', 0), 
          counts.get('T', 0))
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO29-1)

`counts` 将是一个可能不包含所有核苷酸的字典。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO29-2)

最安全的方法是使用 `dict.get()` 方法并设置默认值为 `0`。

## 解决方案 7：使用 collections.Counter()

> 完美不是加到无可再加，而是减到无可再减。

> 

> 安托万·德·圣-埃克苏佩里

我实际上并不太喜欢最后三个解决方案，但我需要逐步讲解如何手动使用字典以及使用 `defaultdict()`，以便你能体会到使用 `collections.Counter()` 的简洁性：

```
>>> from collections import Counter
>>> Counter('ACCGGGTTT')
Counter({'G': 3, 'T': 3, 'C': 2, 'A': 1})
```

最好的代码是你从未编写的代码，而 `Counter()` 是一个预包装的函数，它将返回一个字典，其中包含你传递给它的可迭代对象中项目的频率。你可能也会听到这被称为 *bag* 或 *multiset*。这里的可迭代对象是一个由字符组成的字符串，因此我得到的字典与最后两个解决方案相同，但 *没有编写任何代码*。

它如此简单，以至于你几乎可以省略 `count()` 和 `test_count()` 函数，直接将其集成到你的 `main()` 中：

```
def main() -> None:
    args = get_args()
    counts = Counter(args.dna) 
    print(counts.get('A', 0), counts.get('C', 0), counts.get('G', 0), 
          counts.get('T', 0))
```

![1](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO30-1)

`counts` 将是一个包含 `args.dna` 中字符频率的字典。

![2](img/#ch01.html_co_tetranucleotide_frequency___span_class__keep_together__counting_things__span__CO30-2)

使用 `dict.get()` 仍然是最安全的，因为我不能确定所有碱基都存在。

我可以说这段代码属于一个 `count()` 函数并保留测试，但 `Counter()` 函数已经过测试并具有明确定义的接口。我认为直接使用这个函数更有意义。

# 进一步探索

这里的解决方案只处理以大写字母提供的 DNA 序列。看到这些序列以小写字母提供并不罕见。例如，在植物基因组学中，通常使用小写字母来表示重复 DNA 区域。通过以下步骤修改你的程序以处理大小写混合的输入：

1.  添加一个新的输入文件，其中包含混合大小写。

2.  在 *tests/dna_test.py* 中添加一个测试，使用这个新文件并指定不区分大小写的预期计数。

3.  运行新测试并确保你的程序失败。

4.  修改程序，使其通过新测试和所有先前的测试。

使用字典计算所有可用字符的解决方案似乎更灵活。也就是说，一些测试只考虑碱基 *A*、*C*、*G* 和 *T*，但如果输入序列使用 [IUPAC codes](https://oreil.ly/qGfsO) 来表示测序中可能的歧义，那么程序将不得不完全重写。一个硬编码为只查看四种核苷酸的程序对于使用不同字母表的蛋白质序列也将是无用的。考虑编写一个程序版本，该版本将输出两列，第一列是找到的每个字符，第二列是该字符的频率。允许用户按任一列升序或降序排序。

# 复习

这真是一个庞大的章节。接下来的章节会短一些，因为我将在此基础上构建许多我涵盖的基础概念：

*   你可以使用 `new.py` 程序来创建一个 Python 程序的基本结构，该程序使用 `argparse` 接受和验证命令行参数。

*   `pytest` 模块将运行所有以 `test_` 开头的函数，并报告通过测试的结果。

*   单元测试用于函数，集成测试检查程序是否作为一个整体工作。

*   像 `pylint`、`flake8` 和 `mypy` 这样的程序可以发现代码中的各种错误。你也可以让 `pytest` 自动运行测试，以查看你的代码是否通过这些检查。

*   复杂的命令可以存储为 *Makefile* 中的一个目标，并使用 `make` 命令执行。

*   你可以使用一系列 `if`/`else` 语句创建一个决策树。

*   有许多方法可以计算字符串中的所有字符。使用 `collections.Counter()` 函数可能是创建字母频率字典的最简单方法。

*   你可以用类型注解变量和函数，并使用 `mypy` 来确保类型被正确使用。

*   Python REPL 是一个交互式工具，用于执行代码示例和阅读文档。

*   Python 社区通常遵循 PEP8 等风格指南。像 `yapf` 和 `black` 这样的工具可以根据这些建议自动格式化代码，而像 `pylint` 和 `flake8` 这样的工具会报告与指南的偏差。

*   Python 字符串、列表、元组和字典是非常强大的数据结构，每个都有有用的方法和丰富的文档。

*   你可以创建一个自定义的、不可变的、有类型的 `class`，它派生自命名元组。

你可能想知道七个解决方案中哪个是最好的。与生活中的许多事情一样，这取决于情况。有些程序编写起来更短，更容易理解，但在处理大型数据集时可能表现不佳。在 第 2 章 中，我将向你展示如何 *基准测试* 程序，让它们在多次运行中使用大型输入相互竞争，以确定哪个性能最佳。



^(1) 布尔类型是 `True` 或 `False`，但许多其他数据类型是*真值*或相反的*假值*。空字符串 `str` (`""`) 是假值，因此任何非空字符串都是真值。数字 `0` 是假值，因此任何非零值都是真值。空的 `list`、`set` 或 `dict` 是假值，因此任何非空的这些类型都是真值。

# 第 2 章 将 DNA 转录为 mRNA：字符串的修改、文件的读写

为了表达维持生命所必需的蛋白质，DNA 的某些区域必须被转录成一种称为*信使 RNA*（mRNA）的 RNA 形式。虽然 DNA 和 RNA 之间有许多迷人的生化差异，但就我们的目的而言，唯一的区别是 DNA 序列中代表碱基胸腺嘧啶的所有字符*T*都需要被替换为尿嘧啶的字母*U*。正如[Rosalind RNA 页面](https://oreil.ly/9Dddm)上所描述的，我将向你展示如何编写的程序将接受像`ACGT`这样的 DNA 字符串，并打印出转录后的 mRNA `ACGU`。我可以使用 Python 的`str.replace()`函数在一行内完成此操作：

```
>>> 'GATGGAACTTGACTACGTAAATT'.replace('T', 'U')
'GAUGGAACUUGACUACGUAAAUU'
```

你已经在第 1 章中看到了如何编写一个程序，从命令行或文件接受 DNA 序列并打印结果，所以如果你再做一遍，你不会学到太多东西。我将通过处理生物信息学中一个非常常见的模式，使这个程序更有趣。也就是说，我将展示如何处理一个或多个输入文件，并将结果放入输出目录。例如，测序运行的结果通常以文件目录的形式返回，这些文件需要进行质量检查和过滤，清理后的序列会进入某个新目录供你分析。这里的输入文件包含 DNA 序列，每行一个，我将把 mRNA 序列写入输出目录中同名的文件。

在本章中，你将学习：

*   如何编写一个程序来要求一个或多个文件输入

*   如何创建目录

*   如何读写文件

*   如何修改字符串

#### 入门

先尝试运行其中一个解决方案，看看你的程序应该如何工作，这可能会有所帮助。首先切换到*02_rna*目录，并将第一个解决方案复制为程序`rna.py`：

```
$ cd 02_rna
$ cp solution1_str_replace.py rna.py
```

使用`-h`标志请求程序的用法：

```
$ ./rna.py -h
usage: rna.py [-h] [-o DIR] FILE [FILE ...] 

Transcribe DNA into RNA

positional arguments: 
  FILE                  Input DNA file

optional arguments:
  -h, --help            show this help message and exit
  -o DIR, --out_dir DIR
                        Output directory (default: out) 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO1-1)

方括号（`[]`）包围的参数是可选的。`[FILE ...]`语法意味着此参数可以重复。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO1-2)

输入`FILE`参数将是位置参数。

![3](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO1-3)

可选的输出目录默认值为`out`。

该程序的目标是处理一个或多个文件，每个文件包含 DNA 序列。以下是第一个测试输入文件：

```
$ cat tests/inputs/input1.txt
GATGGAACTTGACTACGTAAATT
```

使用此输入文件运行`rna.py`程序，并注意输出：

```
$ ./rna.py tests/inputs/input1.txt
Done, wrote 1 sequence in 1 file to directory "out".
```

现在应该有一个*out*目录，其中包含一个名为*input1.txt*的文件：

```
$ ls out/
input1.txt
```

该文件的内容应与输入 DNA 序列匹配，但所有*T*都已更改为*U*：

```
$ cat out/input1.txt
GAUGGAACUUGACUACGUAAAUU
```

你应该使用多个输入运行程序，并验证在输出目录中得到多个文件。这里我将使用所有测试输入文件，输出目录名为*rna*。注意摘要文本如何正确使用*sequence(s)*和*file(s)*的单复数形式：

```
$ ./rna.py --out_dir rna tests/inputs/*
Done, wrote 5 sequences in 3 files to directory "rna".
```

我可以使用`wc`（字数统计）程序的`-l`选项来计算输出文件中的*行数*，并验证有五个序列被写入*rna*目录中的三个文件：

```
$ wc -l rna/*
       1 rna/input1.txt
       2 rna/input2.txt
       2 rna/input3.txt
       5 total
```

### 定义程序的参数

从前面的用法可以看出，你的程序应接受以下参数：

*   一个或多个位置参数，这些参数必须是可读的文本文件，每个文件包含要转录的 DNA 字符串。

*   一个可选的`-o`或`--out_dir`参数，用于指定将 RNA 序列写入的输出目录。默认值应为`out`。

你可以自由地编写和构建你的程序（只要它们通过测试），但我总是使用`new.py`和我在第一章中展示的结构来开始一个程序。`--force`标志表示应覆盖现有的`rna.py`：

```
$ new.py --force -p "Transcribe DNA to RNA" rna.py
Done, see new script "rna.py".
```

### 定义可选参数

修改`get_args()`函数以接受上一节描述的参数。首先，定义`out_dir`参数。我建议你将`new.py`生成的`-a|--arg`选项更改为：

```
parser.add_argument('-o', 
                    '--out_dir', 
                    help='Output directory', 
                    metavar='DIR', 
                    type=str, 
                    default='out') 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-1)

这是短标志名称。短标志以单个破折号开头，后跟单个字符。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-2)

这是长标志名称。长标志以两个破折号开头，后跟比短标志更易记忆的字符串。这也将是`argparse`用于访问该值的名称。

![3](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-3)

这将被纳入用法语句中以描述该参数。

![4](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-4)

`metavar`是用法中显示的简短描述。

![5](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-5)

所有参数的默认类型都是`str`（字符串），所以这在技术上是多余的，但记录下来仍然是个好主意。

![6](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-6)

默认值将是字符串`out`。如果在定义选项时未指定`default`属性，则默认值将为`None`。

### 定义一个或多个必需的位置参数

对于`FILE`值，我可以将默认的`-f|--file`参数修改为如下所示：

```
parser.add_argument('file', 
                    help='Input DNA file(s)', 
                    metavar='FILE', 
                    nargs='+', 
                    type=argparse.FileType('rt')) 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-1)

移除`-f`短标志和`--file`前的两个破折号，使其成为一个名为`file`的*位置*参数。可选参数以破折号开头，而位置参数则不以破折号开头。



![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-2)

`help` 字符串表明该参数应是一个或多个包含 DNA 序列的文件。

![3](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-3)

此字符串在简短用法说明中打印，以表明该参数是一个文件。

![4](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-4)

这表示参数的数量。`+` 表示需要一个或多个值。

![5](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-5)

这是 `argparse` 将强制执行的实际类型。我要求任何值都必须是可读的文本（`rt`）文件。

## 使用 `nargs` 定义参数数量

我使用 `nargs` 来描述程序的*参数数量*。除了使用整数值来精确描述允许多少个值之外，我还可以使用 表 2-1 中所示的三个符号。

表 2-1. `nargs` 的可能值

| 符号 | 含义 |
| --- | --- |
| `?` | 零个或一个 |
| `*` | 零个或多个 |
| `+` | 一个或多个 |

当您将 `+` 与 `nargs` 一起使用时，`argparse` 将以列表形式提供参数。即使只有一个参数，您也会得到一个包含一个元素的列表。您永远不会得到一个空列表，因为至少需要一个参数。

## 使用 `argparse.FileType()` 验证文件参数

`argparse.FileType()` 函数功能非常强大，使用它可以为您节省大量验证文件输入的时间。当您使用此类型定义参数时，如果任何参数不是文件，`argparse` 将打印错误消息并停止程序执行。例如，我假设您的 *02_dna* 目录中没有名为 *blargh* 的文件。注意当我传递该值时的结果：

```
$ ./rna.py blargh
usage: rna.py [-h] [-o DIR] FILE [FILE ...]
rna.py: error: argument FILE: can't open 'blargh': [Errno 2]
No such file or directory: 'blargh'
```

这里不太明显，但程序从未离开 `get_args()` 函数，因为 `argparse` 执行了以下操作：

1.  检测到 *blargh* 不是有效文件
2.  打印了简短的用法说明
3.  打印了有用的错误消息
4.  以非零值退出了程序

这就是一个编写良好的程序应有的工作方式：尽早检测并拒绝错误参数，并将问题通知用户。所有这些发生时，我除了为我想要的参数类型写一个好的描述之外，什么也没写。再次强调，最好的代码是你从未写过的代码（或者正如埃隆·马斯克所说，“最好的零件是没有零件，最好的流程是没有流程。”）

因为我使用的是文件*类型*，所以列表的元素将不是表示文件名的字符串，而是打开的文件句柄。*文件句柄*是一种读写文件内容的机制。我在上一章中使用过文件句柄，当时 DNA 参数是一个文件名。

在这种情况下，您在源代码中定义这些参数的顺序并不重要。您可以在位置参数之前或之后定义选项。顺序只有在您有多个位置参数时才重要——第一个参数将用于第一个位置参数，第二个参数用于第二个位置参数，依此类推。

## 定义 `Args` 类

最后，我需要一种方法来定义表示参数的 `Args` 类：

```
from typing import NamedTuple, List, TextIO 

class Args(NamedTuple):
    """ Command-line arguments """
    files: List[TextIO] 
    out_dir: str 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO4-1)

我需要从 `typing` 模块导入两个新内容，`List` 用于描述列表，`TextIO` 用于打开的文件句柄。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO4-2)

`files` 属性将是一个打开的文件句柄列表。

![3](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO4-3)

`out_dir` 属性将是一个字符串。

我可以使用这个类来创建 `get_args()` 的返回值。以下语法使用位置表示法，其中 `file` 是第一个字段，`out_dir` 是第二个。当有一两个字段时，我倾向于使用位置表示法：

```
return Args(args.file, args.out_dir)
```

显式使用字段名称更安全，可以说也更易读，并且当我有更多字段时，它将变得至关重要：

```
return Args(files=args.file, out_dir=args.out_dir)
```

现在我有了定义、记录和验证输入的所有代码。接下来，我将展示程序的其余部分应该如何工作。

## 使用伪代码概述程序

我将在 `main()` 函数中使用代码和伪代码的混合来勾勒程序逻辑的基础，大致描述如何处理输入和输出文件。每当您在编写新程序时遇到困难时，这种方法可以帮助您看到*需要做什么*。然后您可以弄清楚*如何*去做：

```
def main() -> None:
    args = get_args()

    if not os.path.isdir(args.out_dir): 
        os.makedirs(args.out_dir) 

    num_files, num_seqs = 0, 0 
    for fh in args.files: 
        # 在输出目录中打开一个输出文件
        # 对于输入文件中的每一行/序列：
            # 将转录后的序列写入输出文件
            # 更新已处理的序列数量
        # 更新已处理的文件数量

    print('Done.') 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO5-1)

`os.path.isdir()` 函数将报告输出目录是否存在。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO5-2)

`os.makedirs()` 函数将创建一个目录路径。

![3](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO5-3)

初始化用于写入的文件和序列数量的变量，以便在程序退出时提供反馈。

![4](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO5-4)

使用 `for` 循环遍历 `args.files` 中的文件句柄列表。迭代器变量 `fh` 有助于提醒我其类型。

![5](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO5-5)

这是描述您需要对每个文件句柄执行的步骤的伪代码。

![6](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO5-6)

打印摘要，让用户知道发生了什么。

`os.makedirs()` 函数将创建一个目录及其所有父目录，而 `os.mkdir()` 函数在父目录不存在时会失败。我在代码中只使用第一个函数。

如果您认为您知道如何完成程序，请继续。确保运行 `pytest`（或 `make test`）以确保您的代码正确。如果您需要更多关于如何读写文件的指导，请继续关注我。我将在以下部分中处理伪代码。

## 遍历输入文件

请记住，`args.files` 是一个 `List[TextIO]`，这意味着它是一个文件句柄列表。我可以使用 `for` 循环来访问此类列表中的任何可迭代对象的每个元素：

```
for fh in args.files:
```



我想在这里强调一下，我选择了一个名为`fh`的迭代器变量，因为每个值都是一个文件句柄。我有时看到人们在`for`循环中总是使用像`i`或`x`这样的迭代器变量名，但这些并不是具有描述性的变量名。^(1)我承认，在迭代数字时，使用像`n`（代表*数字*）或`i`（代表*整数*）这样的变量名非常普遍，例如：

```
for i in range(10):
```

我有时也会使用`x`和`xs`（发音为*exes*）来表示某个通用值的*一个*和*多个*：

```
for x in xs:
```

除此之外，使用能准确描述其所代表事物的变量名非常重要。

## 创建输出文件名

根据伪代码，第一个目标是打开一个输出文件。为此，我需要一个将输出目录名称与输入文件的*基本名称*组合起来的文件名。也就是说，如果输入文件是*dna/input1.txt*，输出目录是*rna*，那么输出文件路径应该是*rna/input1.txt*。

`os`模块用于与操作系统（如 Windows、macOS 或 Linux）交互，而`os.path`模块有许多我可以使用的便捷函数，例如`os.path.dirname()`函数用于从文件路径获取目录名称，`os.path.basename()`用于获取文件名（参见图 2-1）：

```
>>> import os
>>> os.path.dirname('./tests/inputs/input1.txt')
'./tests/inputs'
>>> os.path.basename('./tests/inputs/input1.txt')
'input1.txt'
```

![mpfb 0201](img/mpfb_0201.png)

###### 图 2-1。`os.path`模块包含像`dirname()`和`basename()`这样的有用函数，用于从文件路径中提取部分

新的序列将被写入`args.out_dir`中的一个输出文件。我建议你使用`os.path.join()`函数和输入文件的基本名称来创建输出文件名，如图 2-2 所示。这将确保输出文件名在 Unix 和 Windows 上都能正常工作，因为它们分别使用不同的路径分隔符——斜杠（`/`）和反斜杠（`\`）。你可能还想研究一下`pathlib`模块以获得类似的功能。

![mpfb 0202](img/mpfb_0202.png)

###### 图 2-2。`os.path.join()`将通过组合输出目录和输入文件的基本名称来创建输出路径

你可以从文件句柄的`fh.name`属性获取文件的路径：

```
for fh in args.files:
    out_file = os.path.join(args.out_dir, os.path.basename(fh.name))
    print(fh.name, '->', out_file)
```

运行你的程序以验证它看起来像这样：

```
$ ./rna.py tests/inputs/*
tests/inputs/input1.txt -> out/input1.txt
tests/inputs/input2.txt -> out/input2.txt
tests/inputs/input3.txt -> out/input3.txt
```

我正在朝着程序应该实现的功能迈出小步。只写一两行代码然后运行程序看看是否正确，这一点非常重要。我经常看到学生试图在尝试运行之前写很多行代码——甚至是整个程序。这从来没有好结果。

## 打开输出文件

使用这个输出文件名，你需要`open()`文件句柄。我在第一章中使用这个函数从输入文件读取 DNA。默认情况下，`open()`只允许我读取文件，但我需要写入文件。我可以通过传递一个可选的第二个参数来表明我想打开文件进行写入：字符串`w`代表*写入*。

当你以`w`模式打开一个现有文件时，文件将被*覆盖*，这意味着其先前的内容将立即且永久地丢失。如果需要，你可以使用`os.path.isfile()`函数来检查你是否正在打开一个现有文件。

如表 2-2 所示，你也可以使用值`r`代表*读取*（默认值）和`a`代表*追加*，这允许你打开文件以在现有文件末尾写入更多内容。

表 2-2。文件写入模式

| 模式 | 含义 |
| --- | --- |
| `w` | 写入 |
| `r` | 读取 |
| `a` | 追加 |

表 2-3 显示你也可以使用模式`t`和`b`分别读取和写入文本或原始字节。

表 2-3。文件内容模式

| 模式 | 含义 |
| --- | --- |
| `t` | 文本 |
| `b` | 字节 |

你可以组合这些，例如使用`rb`来*读取字节*，使用`wt`来*写入文本*，这就是我在这里想要的：

```
for fh in args.files:
    out_file = os.path.join(args.out_dir, os.path.basename(fh.name))
    out_fh = open(out_file, 'wt') 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO6-1)

注意我将变量命名为`out_fh`，以提醒我这是输出文件句柄。

## 写入输出序列

再次查看伪代码，我有两层迭代——一层用于每个输入文件句柄，然后一层用于文件句柄中的每一行 DNA。要从打开的文件句柄读取每一行，我可以使用另一个`for`循环：

```
for fh in args.files:
    for dna in fh:
```

*input2.txt*文件有两个序列，每个序列以换行符结尾：

```
$ cat tests/inputs/input2.txt
TTAGCCCAGACTAGGACTTT
AACTAGTCAAAGTACACC
```

首先，我将向你展示如何将每个序列打印到控制台，然后我将演示如何使用`print()`将内容写入文件句柄。第 1 章提到`print()`函数会自动附加一个换行符（Unix 平台上是`\n`，Windows 上是`\r\n`），除非我告诉它不要。为了避免以下代码产生两个换行符，一个来自序列，一个来自`print()`，我可以使用`str.rstrip()`函数从序列中删除换行符，如下所示：

```
>>> fh = open('./tests/inputs/input2.txt')
>>> for dna in fh:
...     print(dna.rstrip()) 
...
TTAGCCCAGACTAGGACTTT
AACTAGTCAAAGTACACC
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO7-1)

使用`dna.rstrip()`删除尾随的换行符。

或者使用`print()`的`end`选项：

```
>>> fh = open('./tests/inputs/input2.txt')
>>> for dna in fh:
...     print(dna, end='') 
...
TTAGCCCAGACTAGGACTTT
AACTAGTCAAAGTACACC
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO8-1)

使用空字符串代替换行符。

目标是将每个 DNA 序列转录为 RNA，并将结果写入`out_fh`。在本章的介绍中，我建议你可以使用`str.replace()`函数。如果你在 REPL 中阅读`help(str.replace)`，你会看到它将“返回一个副本，其中所有出现的子字符串 old 都被 new 替换”：

```
>>> dna = 'ACTG'
>>> dna.replace('T', 'U')
'ACUG'
```

还有其他方法可以将*T*更改为*U*，我将在后面探讨。首先，我想指出 Python 中的字符串是不可变的，这意味着它们不能被原地更改。也就是说，我可以检查字母*T*是否在 DNA 字符串中，然后使用`str.index()`函数找到位置并尝试用字母*U*覆盖它，但这将引发异常：

```
>>> dna = 'ACTG'
>>> if 'T' in dna:
...     dna[dna.index('T')] = 'U'
...
Traceback (most recent call last):
  File "<stdin>", line 2, in <module>
TypeError: 'str' object does not support item assignment
```

相反，我将使用`str.replace()`来创建一个新字符串：

```
>>> dna.replace('T', 'U')
'ACUG'
>>> dna
'ACTG'
```

我需要将这个新字符串写入`out_fh`输出文件句柄。我有两个选择。首先，我可以使用`print()`函数的`file`选项来描述*在哪里*打印字符串。在 REPL 中查阅`help(print)`文档：



```
print(...)
    print(value, ..., sep=' ', end='\n', file=sys.stdout, flush=False)

    将值打印到流中，默认为 sys.stdout。
    可选关键字参数：
    file:  类文件对象（流）；默认为当前的 sys.stdout。
    sep:   插入值之间的字符串，默认为空格。
    end:   追加在最后一个值之后的字符串，默认为换行符。
    flush: 是否强制刷新流。
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO9-1)

这是我需要用来将字符串打印到已打开文件句柄的选项。

我需要将 `out_fh` 文件句柄用作 `file` 参数。我想指出，默认的 `file` 值是 `sys.stdout`。在命令行中，`STDOUT`（发音为 *standard out*）是程序输出出现的标准位置，通常是控制台。

另一个选项是使用文件句柄本身的 `out_fh.write()` 方法，但请注意，此函数*不会*添加换行符。何时添加换行符由你决定。在读取这些以换行符结尾的序列时，不需要添加换行符。

## 打印状态报告

我几乎总是喜欢在程序运行结束后打印一些内容，这样我至少知道它们运行到了最后。可能是一些简单的内容，比如“完成！”。不过，在这里，我想知道处理了多少个文件中的多少个序列。我还想知道在哪里可以找到输出，如果我忘记了默认输出目录的名称，这尤其有帮助。

测试期望你使用正确的语法^(2)来描述数字——例如，*1 个序列*和*1 个文件*：

```
$ ./rna.py tests/inputs/input1.txt
Done, wrote 1 sequence in 1 file to directory "out".
```

或者 *3 个序列*和*2 个文件*：

```
$ ./rna.py --out_dir rna tests/inputs/input[12].txt 
Done, wrote 3 sequences in 2 files to directory "rna".
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO10-1)

语法 `input[12].txt` 是一种表示 1 或 2 都可以出现的方式，因此 *input1.txt* 和 *input2.txt* 都会匹配。

## 使用测试套件

你可以运行 `pytest -xv` 来运行 `tests/rna_test.py`。一个通过的测试套件如下所示：

```
$ pytest -xv
======================= test session starts ========================
...

tests/rna_test.py::test_exists PASSED                        [ 14%] 
tests/rna_test.py::test_usage PASSED                         [ 28%] 
tests/rna_test.py::test_no_args PASSED                       [ 42%] 
tests/rna_test.py::test_bad_file PASSED                      [ 57%] 
tests/rna_test.py::test_good_input1 PASSED                   [ 71%] 
tests/rna_test.py::test_good_input2 PASSED                   [ 85%]
tests/rna_test.py::test_good_multiple_inputs PASSED          [100%]

======================== 7 passed in 0.37s =========================
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO11-1)

`rna.py` 程序存在。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO11-2)

程序在被请求时会打印使用说明。

![3](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO11-3)

程序在未提供参数时会以错误退出。

![4](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO11-4)

程序在收到错误的文件参数时会打印错误消息。

![5](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO11-5)

接下来的所有测试都验证了程序在收到良好输入时能正常工作。

一般来说，我首先会编写尝试破坏程序的测试，然后再给它良好的输入。例如，我希望程序在没有文件或文件不存在时失败。就像最好的侦探能像罪犯一样思考一样，我试图想象所有破坏我程序的方法，并测试它们在这些情况下是否按预期运行。

前三个测试与第 1 章中的完全相同。对于第四个测试，我传递一个不存在的文件，并期望得到一个非零的退出值以及使用说明和错误消息。请注意，错误消息特别提到了有问题的值，这里是错误的文件名。你应该努力创建反馈，让用户确切地知道问题是什么以及如何修复它：

```
def test_bad_file():
    """ Die on missing input """

    bad = random_filename() 
    retval, out = getstatusoutput(f'{RUN} {bad}') 
    assert retval != 0 
    assert re.match('usage:', out, re.IGNORECASE) 
    assert re.search(f"No such file or directory: '{bad}'", out) 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO12-1)

这是我编写的一个用于生成随机字符字符串的函数。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO12-2)

使用这个不存在的文件运行程序。

![3](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO12-3)

确保退出值不是 `0`。

![4](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO12-4)

使用正则表达式（*regex*）在输出中查找使用说明。

![5](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO12-5)

使用另一个正则表达式查找描述错误输入文件名的错误消息。

我还没有介绍正则表达式，但它们将成为我以后编写的解决方案的核心。要了解它们为什么有用，请查看程序在使用错误文件输入运行时的输出：

```
$ ./rna.py dKej82
usage: rna.py [-h] [-o DIR] FILE [FILE ...]
rna.py: error: argument FILE: can't open 'dKej82':
[Errno 2] No such file or directory: 'dKej82'
```

使用 `re.match()` 函数，我正在寻找从 `out` 文本开头开始的文本模式。使用 `re.search()` 函数，我正在寻找出现在 `out` 文本中某处的另一个模式。我稍后会更多地讨论正则表达式。现在，指出它们非常有用就足够了。

我将展示最后一个测试，验证程序在提供良好输入时能正确运行。编写这样的测试有很多方法，所以不要认为这是唯一的方法：

```
def test_good_input1():
    """ Runs on good input """

    out_dir = 'out' 
    try: 
        if os.path.isdir(out_dir): 
            shutil.rmtree(out_dir) 

        retval, out = getstatusoutput(f'{RUN} {INPUT1}') 
        assert retval == 0
        assert out == 'Done, wrote 1 sequence in 1 file to directory "out".'
        assert os.path.isdir(out_dir) 
        out_file = os.path.join(out_dir, 'input1.txt')
        assert os.path.isfile(out_file) 
        assert open(out_file).read().rstrip() == 'GAUGGAACUUGACUACGUAAAUU' 

    finally: 
        if os.path.isdir(out_dir): 
            shutil.rmtree(out_dir)
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-1)

这是默认的输出目录名称。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-2)

`try`/`finally` 块有助于确保在测试失败时进行清理。

![3](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-3)

检查输出目录是否是上次运行遗留下来的。

![4](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-4)



使用 `shutil.rmtree()` 函数来删除目录及其内容。

![5](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-5)

使用一个已知正确的输入文件运行程序。

![6](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-6)

确保预期的输出目录已创建。

![7](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-7)

确保预期的输出文件已创建。

![8](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-8)

确保输出文件的内容是正确的。

![9](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-9)

即使 `try` 块中的某些操作失败，这个 `finally` 块也会被执行。

![10](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-10)

清理测试环境。

我想强调检查程序预期执行的每个方面是多么重要。在这里，程序应该处理一些输入文件，创建一个输出目录，然后将处理后的数据放入输出目录的文件中。我使用已知的输入来测试这些要求中的每一个，以验证是否创建了预期的输出。

还有一些其他测试我不会在这里介绍，因为它们与我已经展示的类似，但我鼓励你阅读整个 `tests/rna_test.py` 程序。第一个输入文件有一个序列。第二个输入文件有两个序列，我用它来测试两个序列是否被写入输出文件。第三个输入文件有两个非常长的序列。通过单独和组合使用这些输入，我试图测试我能想到的程序的每一个方面。

虽然你可以使用 `pytest` 运行 `tests/rna_test.py` 中的测试，但我也敦促你使用 `pylint`、`flake8` 和 `mypy` 来检查你的程序。`make test` 快捷方式可以为你做到这一点，因为它会执行 `pytest` 并附带运行这些工具的额外参数。你的目标应该是一个完全干净的测试套件。

你可能会发现 `pylint` 会抱怨像 `fh` 这样的变量名太短，或者不是 *snake_case*（小写单词用下划线连接）。我在 GitHub 仓库的顶层包含了一个 `pylintrc` 配置文件。将此文件复制到你主目录下的 `.pylintrc` 文件中，以消除这些错误。

你现在应该有足够的信息和测试来帮助你完成这个程序。如果你在查看我的解决方案之前尝试自己编写可运行的程序，你将从本书中获得最大的收益。一旦你有了一个可运行的版本，尝试寻找其他解决方法。如果你了解正则表达式，那是一个很好的解决方案。如果你不了解，我将演示一个使用它们的版本。

# 解决方案

以下两个解决方案仅在如何将 *T* 替换为 *U* 上有所不同。第一个使用 `str.replace()` 方法，第二个引入了正则表达式并使用 Python 的 `re.sub()` 函数。

## 解决方案 1：使用 str.replace()

这是一个使用我在本章引言中讨论的 `str.replace()` 方法的完整解决方案：

```python
#!/usr/bin/env python3
""" 将 DNA 转录为 RNA """

import argparse
import os
from typing import NamedTuple, List, TextIO

class Args(NamedTuple):
    """ 命令行参数 """
    files: List[TextIO]
    out_dir: str

# --------------------------------------------------
def get_args() -> Args:
    """ 获取命令行参数 """

    parser = argparse.ArgumentParser(
        description='将 DNA 转录为 RNA',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        help='输入 DNA 文件',
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        nargs='+')

    parser.add_argument('-o',
                        '--out_dir',
                        help='输出目录',
                        metavar='DIR',
                        type=str,
                        default='out')

    args = parser.parse_args()

    return Args(args.file, args.out_dir)

# --------------------------------------------------
def main() -> None:
    """ 在这里制造爵士噪音 """

    args = get_args()

    if not os.path.isdir(args.out_dir):
        os.makedirs(args.out_dir)

    num_files, num_seqs = 0, 0 
    for fh in args.files: 
        num_files += 1 
        out_file = os.path.join(args.out_dir, os.path.basename(fh.name))
        out_fh = open(out_file, 'wt') 

        for dna in fh: 
            num_seqs += 1 
            out_fh.write(dna.replace('T', 'U')) 

        out_fh.close() 

    print(f'完成，已将 {num_seqs} 个序列写入 {num_files} 个文件，'
          f'目录为 "{args.out_dir}"。') 

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO14-1)

初始化文件和序列的计数器。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO14-2)

迭代文件句柄。

![3](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO14-3)

增加文件计数器。

![4](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO14-4)

为这个输入文件打开输出文件。

![5](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO14-5)

迭代输入文件中的序列。

![6](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO14-6)

增加序列计数器。

![7](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO14-7)

将转录后的序列写入输出文件。

![8](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO14-8)

关闭输出文件句柄。

![9](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO14-9)

打印状态。注意，我依赖于 Python 对相邻字符串的隐式连接来创建一个输出字符串。

## 解决方案 2：使用 re.sub()

我之前建议你可能探索如何使用正则表达式来解决这个问题。正则表达式是一种描述文本模式的语言。它们已经存在了几十年，远在 Python 发明之前。尽管它们起初可能看起来有些令人生畏，但正则表达式非常值得学习。^(3)

要在 Python 中使用正则表达式，我必须导入 `re` 模块：

```python
>>> import re
```

之前，我使用 `re.search()` 函数在另一个字符串中查找文本模式。对于这个程序，我正在寻找的模式是字母 *T*，我可以将其写为字面字符串：

```python
>>> re.search('T', 'ACGT') 
<re.Match object; span=(3, 4), match='T'> 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-1)

在字符串 `ACGT` 中搜索模式 `T`。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-2)

因为找到了 `T`，所以返回值是一个 `Re.Match` 对象，显示了找到的模式的位置。失败的搜索将返回 `None`。



`span=(3, 4)` 报告了模式 `T` 被找到的起始和停止索引。我可以使用这些位置通过切片来提取子字符串：

```
>>> 'ACGT'[3:4]
'T'
```

但我不想仅仅找到 *T*，而是想将字符串 `T` 替换为 `U`。如 图 2-3 所示，`re.sub()`（*substitute* 的缩写）函数可以完成这项工作。

![mpfb 0203](img/mpfb_0203.png)

###### 图 2-3。`re.sub()` 函数将返回一个新字符串，其中所有模式实例都已被新字符串替换

结果是一个新字符串，其中所有的 *T* 都被替换成了 *U*：

```
>>> re.sub('T', 'U', 'ACGT') 
'ACGU' 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO16-1)

将字符串 `ACGT` 中的每个 `T` 替换为 `U`。

![2](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO16-2)

结果是一个经过替换的新字符串。

要使用这个版本，我可以修改内部的 `for` 循环，如所示。请注意，我选择使用 `str.strip()` 方法来移除输入 DNA 字符串末尾的换行符，因为 `print()` 会添加一个换行符：

```
for dna in fh:
    num_seqs += 1
    print(re.sub('T', 'U', dna.rstrip()), file=out_fh) 
```

![1](img/#ch02.html_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO17-1)

从 `dna` 中移除换行符，将所有 `T` 替换为 `U`，并将结果字符串打印到输出文件句柄。

# 性能基准测试

你可能很好奇哪个解决方案更快。比较程序的相对运行时间被称为 *性能基准测试*，我将向你展示一种使用一些基本 `bash` 命令来比较这两个解决方案的简单方法。我将使用 *./tests/inputs/input3.txt* 文件，因为它是最大的测试文件。我可以在 `bash` 中编写一个与 Python 语法几乎相同的 `for` 循环。请注意，我在此命令中使用换行符以使其更具可读性，`bash` 用 `>` 表示续行。你可以用分号（`;`）替代，将其写在一行：

```
$ for py in ./solution*
> do echo $py && time $py ./tests/inputs/input3.txt
> done
./solution1_str_replace.py
Done, wrote 2 sequences in 1 file to directory "out".

real	0m1.539s
user	0m0.046s
sys	    0m0.036s
./solution2_re_sub.py
Done, wrote 2 sequences in 1 file to directory "out".

real	0m0.179s
user	0m0.035s
sys	0m0.013s
```

看起来使用正则表达式的第二个解决方案更快，但我没有足够的数据来确定。我需要一个更实质性的输入文件。在 *02_rna* 目录中，你会找到一个我编写的名为 `genseq.py` 的程序，它将在一个名为 *seq.txt* 的文件中生成 1,000 个长度为 1,000,000 个碱基的序列。当然，你可以修改参数：

```
$ ./genseq.py --help
usage: genseq.py [-h] [-l int] [-n int] [-o FILE]

Generate long sequence

optional arguments:
  -h, --help            show this help message and exit
  -l int, --len int     Sequence length (default: 1000000)
  -n int, --num int     Number of sequences (default: 100)
  -o FILE, --outfile FILE
                        Output file (default: seq.txt)
```

使用默认参数生成的文件 *seq.txt* 大约 95 MB。以下是程序处理更真实输入文件的表现：

```
$ for py in ./solution*; do echo $py && time $py seq.txt; done
./solution1_str_replace.py
Done, wrote 100 sequences in 1 file to directory "out".

real	0m0.456s
user	0m0.372s
sys	0m0.064s
./solution2_re_sub.py
Done, wrote 100 sequences in 1 file to directory "out".

real	0m3.100s
user	0m2.700s
sys	0m0.385s
```

现在看起来第一个解决方案更快。值得一提的是，我想出了其他几个解决方案，它们的表现都比这两个差得多。我以为我正在创建越来越聪明的解决方案，最终会带来最佳性能。当我自认为最好的程序比这两个慢了几个数量级时，我的自尊心受到了严重打击。当你有假设时，你应该像俗话说的那样，“信任，但要核实。”

# 进一步探索

修改你的程序，将序列的长度而不是转录的 RNA 打印到输出文件。让最终状态报告最大、最小和平均序列长度。

# 复习

本章要点：

*   `argparse.FileType` 选项将验证文件参数。

*   `argparse` 的 `nargs` 选项允许你定义参数的有效参数数量。

*   `os.path.isdir()` 函数可以检测目录是否存在。

*   `os.makedirs()` 函数将创建目录结构。

*   `open()` 函数默认只允许读取文件。必须使用 `w` 选项才能写入文件句柄，而 `a` 选项用于向现有文件追加值。

*   文件句柄可以用 `t` 选项（*文本*，默认）或 `b` 选项（*字节*）打开，例如读取图像文件时。

*   字符串是不可变的，有许多方法可以将字符串更改为新字符串，包括 `str.replace()` 和 `re.sub()`。

^(1) 正如 Phil Karlton 所说，“计算机科学中只有两件难事：缓存失效和命名。”

^(2) 抱歉，但我无法停止作为一个英语专业的人。

^(3) Jeffrey Friedl 所著的 [*Mastering Regular Expressions*](https://oreil.ly/R7O1r)（O'Reilly, 2006）是我发现的最好的书籍之一。

# 第 3 章。DNA 的反向互补：字符串操作

[Rosalind REVC 挑战](https://oreil.ly/ot4z6)解释说，DNA 的碱基形成 *A-T* 和 *G-C* 配对。此外，DNA 具有方向性，通常从 5' 端（*五撇端*）向 3' 端（*三撇端*）读取。如 图 3-1 所示，DNA 字符串 *AAAACCCGGT* 的互补链是 *TTTTGGGCCA*。然后我反转这个字符串（从 3' 端读取）得到 *ACCGGGTTTT* 作为反向互补链。

![mpfb 0301](img/mpfb_0301.png)

###### 图 3-1。DNA 的反向互补是从相反方向读取的互补链

尽管你可以找到许多现有工具来生成 DNA 的反向互补——我将剧透一下，最终解决方案将使用 Biopython 库中的一个函数——但编写我们自己的算法的意义在于探索 Python。在本章中，你将学习：

*   如何使用字典作为查找表来实现决策树

*   如何动态生成列表或字符串

*   如何使用 `reversed()` 函数，这是一个迭代器的例子

*   Python 如何类似地处理字符串和列表

*   如何使用列表推导式生成列表

*   如何使用 `str.maketrans()` 和 `str.translate()` 来转换字符串

*   如何使用 Biopython 的 `Bio.Seq` 模块

*   真正的宝藏是沿途结交的朋友

#### 入门

此程序的代码和测试位于 *03_revc* 目录中。要了解程序将如何工作，请切换到该目录并将第一个解决方案复制到名为 `revc.py` 的程序中：

```
$ cd 03_revc
$ cp solution1_for_loop.py revc.py
```

使用 `--help` 运行程序以阅读用法：

```
$ ./revc.py --help
usage: revc.py [-h] DNA

Print the reverse complement of DNA

positional arguments:
  DNA         Input sequence or file

optional arguments:
  -h, --help  show this help message and exit
```

程序需要 `DNA` 并将打印反向互补链，所以我给它一个字符串：

```
$ ./revc.py AAAACCCGGT
ACCGGGTTTT
```

如帮助所示，程序也将接受文件作为输入。第一个测试输入包含相同的字符串：

```
$ cat tests/inputs/input1.txt
AAAACCCGGT
```

因此输出应该相同：

```
$ ./revc.py tests/inputs/input1.txt
ACCGGGTTTT
```



我想让程序的规格稍微严格一些，这样测试就能同时通过大小写混合的情况。输出应尊重输入的大小写：

```
$ ./revc.py aaaaCCCGGT
ACCGGGtttt
```

运行 `pytest`（或 `make test`）来查看程序应该通过哪些测试。当你对程序应该做什么有了把握后，重新开始：

```
$ new.py -f -p 'Print the reverse complement of DNA' revc.py
Done, see new script "revc.py".
```

编辑 `get_args()` 函数，直到程序能打印出前面的用法说明。然后修改你的程序，使其能够回显来自命令行或输入文件的内容：

```
$ ./revc.py AAAACCCGGT
AAAACCCGGT
$ ./revc.py tests/inputs/input1.txt
AAAACCCGGT
```

如果你运行测试套件，你应该会发现你的程序通过了前三个测试：

```
$ pytest -xv
============================= test session starts ==============================
...

tests/revc_test.py::test_exists PASSED                                   [ 14%]
tests/revc_test.py::test_usage PASSED                                    [ 28%]
tests/revc_test.py::test_no_args PASSED                                  [ 42%]
tests/revc_test.py::test_uppercase FAILED                                [ 57%]

=================================== FAILURES ===================================
________________________________ test_uppercase ________________________________

    def test_uppercase():
        """ Runs on uppercase input """

        rv, out = getstatusoutput(f'{RUN} AAAACCCGGT')
        assert rv == 0
>       assert out == 'ACCGGGTTTT'
E       AssertionError: assert 'AAAACCCGGT' == 'ACCGGGTTTT'
E         - ACCGGGTTTT
E         + AAAACCCGGT

tests/revc_test.py:47: AssertionError
=========================== short test summary info ============================
FAILED tests/revc_test.py::test_uppercase - AssertionError: assert 'AAAACCCGG...
!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!!!
========================= 1 failed, 3 passed in 0.33s ==========================
```

程序接收了输入字符串 `AAAACCCGGT`，而测试期望它打印 `ACCGGGTTTT`。由于程序只是回显了输入，所以这个测试失败了。如果你认为你知道如何编写程序来满足这些测试，那就动手吧。如果不知道，我将向你展示如何创建 DNA 的反向互补序列，从一个简单的方法开始，逐步过渡到更优雅的解决方案。

## 遍历反转的字符串

在创建 DNA 的反向互补序列时，无论是先反转序列再取互补，还是先取互补再反转，结果都是一样的。所以，我将从如何反转一个字符串开始。在第 2 章中，我展示了如何使用字符串切片来获取字符串的一部分。如果省略起始位置，它将从开头开始：

```
>>> dna = 'AAAACCCGGT'
>>> dna[:2]
'AA'
```

如果省略结束位置，它将一直取到末尾：

```
>>> dna[-2:]
'GT'
```

如果同时省略起始和结束位置，它将返回整个字符串的副本：

```
>>> dna[:]
'AAAACCCGGT'
```

它还接受一个可选的第三个参数来表示步长。我可以对起始和结束位置不使用参数，并使用步长 `-1` 来反转字符串：

```
>>> dna[::-1]
'TGGCCCAAAA'
```

Python 还有一个内置的 `reversed()` 函数，所以我来试试：

```
>>> reversed(dna)
<reversed object at 0x7ffc4c9013a0>
```

出乎意料！你可能期望看到字符串 `TGGCCCAAAA`。然而，如果你在 REPL 中阅读 `help(reversed)`，你会看到这个函数将“返回一个给定序列值的反向迭代器”。

什么是*迭代器*？Python 的[函数式编程指南](https://oreil.ly/dIzn3)将迭代器描述为“表示数据流的对象”。我之前提到过，*可迭代对象*是 Python 可以逐个访问的一些项目集合；例如，字符串的字符或列表中的元素。迭代器是一种会生成值直到耗尽的东西。就像我可以从字符串的第一个字符（或列表的第一个元素或文件的第一行）开始读取直到字符串（或列表或文件）的末尾一样，迭代器可以从它产生的第一个值开始迭代，直到完成。

在这种情况下，`reversed()` 函数返回一个承诺，即在你似乎需要它们时立即产生反转后的值。这是一个*惰性*函数的例子，因为它等到被迫时才执行任何工作。从 `reversed()` 中获取值的一种方法是使用一个会消耗这些值的函数。例如，如果唯一的目标是反转字符串，那么我可以使用 `str.join()` 函数。我总觉得这个函数的语法是反的，但你通常会在一个字符串字面量上调用 `str.join()` 方法，该字面量是用于连接序列的元素：

```
>>> ''.join(reversed(dna)) 
'TGGCCCAAAA'
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO1-1)

使用空字符串连接 DNA 字符串的反转字符。

另一种方法使用 `list()` 函数来强制 `reversed()` 产生值：

```
>>> list(reversed(dna))
['T', 'G', 'G', 'C', 'C', 'C', 'A', 'A', 'A', 'A']
```

等等，发生了什么？`dna` 变量是一个字符串，但我得到了一个列表——这不仅仅是因为我使用了 `list()` 函数。`reversed()` 的文档显示该函数接受一个*序列*，这意味着任何返回一个接一个事物的数据结构或函数。在列表或迭代器上下文中，Python 将字符串视为字符列表：

```
>>> list(dna)
['A', 'A', 'A', 'A', 'C', 'C', 'C', 'G', 'G', 'T']
```

构建反转 DNA 序列的一种更长的方法是使用 `for` 循环遍历反转的碱基，并将它们附加到一个字符串。首先，我将声明一个 `rev` 变量，并使用 `+=` 运算符按反转顺序附加每个碱基：

```
>>> rev = '' 
>>> for base in reversed(dna): 
...     rev += base 
...
>>> rev
'TGGCCCAAAA'
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO2-1)

用空字符串初始化 `rev` 变量。

![2](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO2-2)

遍历 DNA 的反转碱基。

![3](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO2-3)

将当前碱基附加到 `rev` 变量。

但因为我仍然需要对碱基取互补，所以我还没有完成。

## 创建决策树

总共有八种互补关系：*A* 到 *T* 和 *G* 到 *C*，包括大小写，以及反过来的情况。我还需要处理字符*不是* *A*、*C*、*G* 或 *T* 的情况。我可以使用 `if`/`elif` 语句来创建一个决策树。我将把变量改为 `revc`，因为它现在是反向互补序列，并且我将为每个碱基找出正确的互补碱基：

```
revc = '' 
for base in reversed(dna): 
    if base == 'A': 
        revc += 'T' 
    elif base == 'T':
        revc += 'A'
    elif base == 'G':
        revc += 'C'
    elif base == 'C':
        revc += 'G'
    elif base == 'a':
        revc += 't'
    elif base == 't':
        revc += 'a'
    elif base == 'g':
        revc += 'c'
    elif base == 'c':
        revc += 'g'
    else: 
        revc += base
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO3-1)

初始化一个变量来保存反向互补字符串。

![2](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO3-2)

遍历 DNA 字符串中的反转碱基。




![3](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO3-3)

测试每个大写和小写碱基。

![4](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO3-4)

将互补碱基追加到变量中。

![5](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO3-5)

如果碱基不匹配以上任何测试，则直接使用该碱基。

如果你检查 `revc` 变量，它看起来是正确的：

```
>>> revc
'ACCGGGTTTT'
```

你应该能够将这些想法整合到一个程序中，以通过测试套件。要了解你的程序具体需要满足什么要求，请查看 `tests/revc_test.py` 文件。在通过 `test_uppercase()` 函数后，看看 `test_lowercase()` 的期望是什么：

```
def test_lowercase():
    """ Runs on lowercase input """

    rv, out = getstatusoutput(f'{RUN} aaaaCCCGGT') 
    assert rv == 0 
    assert out == 'ACCGGGtttt' 
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO4-1)

使用小写和大写 DNA 字符串运行程序。

![2](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO4-2)

退出值应为 `0`。

![3](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO4-3)

程序的输出应为指定的字符串。

接下来的测试将传递文件名而不是字符串作为输入：

```
def test_input1():
    """ Runs on file input """

    file, expected = TEST1 
    rv, out = getstatusoutput(f'{RUN} {file}') 
    assert rv == 0 
    assert out == open(expected).read().rstrip() 
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO5-1)

`TEST1` 元组是一个输入文件和一个期望输出文件。

![2](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO5-2)

使用文件名运行程序。

![3](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO5-3)

确保退出值为 `0`。

![4](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO5-4)

打开并读取期望文件，并将其与输出进行比较。

阅读和理解测试代码与学习如何编写解决方案同样重要。当你编写程序时，你可能会发现可以从这些测试中复制许多想法，从而节省时间。

## 重构

虽然上一节中的算法会产生正确的答案，但它不是一个优雅的解决方案。不过，它是一个能通过测试的起点。现在你可能对挑战有了更好的理解，是时候重构程序了。我提供的一些解决方案短至一两行代码。以下是一些你可以考虑的想法：

*   使用字典作为查找表，而不是 `if`/`elif` 链。

*   将 `for` 循环重写为列表推导式。

*   使用 `str.translate()` 方法来互补碱基。

*   创建一个 `Bio.Seq` 对象，并找到能为你完成此操作的方法。

不必急于提前阅读。花时间尝试其他解决方案。我还没有介绍所有这些想法，所以我鼓励你研究任何未知内容，看看是否能自己弄清楚。

我记得音乐学校的一位老师与我分享过这段话：

> 于是，一位教师说，请给我们讲讲教学。
>
> 他说：
>
> 除了那在你知识的黎明中半睡半醒的东西，没有人能向你揭示什么。
>
> 在圣殿的阴影中行走于其追随者之间的教师，给予的不是他的智慧，而是他的信念和慈爱。
>
> 如果他确实明智，他不会邀请你进入他智慧的殿堂，而是引导你走向你自己心灵的门槛。
>
> 纪伯伦

# 解决方案

所有解决方案共享相同的 `get_args()` 函数，如下所示：

```
class Args(NamedTuple): 
    """ Command-line arguments """
    dna: str

# --------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Print the reverse complement of DNA',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('dna', metavar='DNA', help='Input sequence or file')

    args = parser.parse_args()

    if os.path.isfile(args.dna): 
        args.dna = open(args.dna).read().rstrip()

    return Args(args.dna) 
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO6-1)

程序的唯一参数是一个 DNA 字符串。

![2](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO6-2)

处理读取文件输入的情况。

![3](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO6-3)

返回一个符合函数签名的 `Args` 对象。

## 解决方案 1：使用 for 循环和决策树

这是我使用 `if`/`else` 决策树的第一个解决方案：

```
def main() -> None:
    args = get_args()
    revc = '' 

    for base in reversed(args.dna): 
        if base == 'A': 
            revc += 'T'
        elif base == 'T':
            revc += 'A'
        elif base == 'G':
            revc += 'C'
        elif base == 'C':
            revc += 'G'
        elif base == 'a':
            revc += 't'
        elif base == 't':
            revc += 'a'
        elif base == 'g':
            revc += 'c'
        elif base == 'c':
            revc += 'g'
        else:
            revc += base

    print(revc) 
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO7-1)

初始化一个变量来保存反向互补序列。

![2](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO7-2)

遍历 DNA 参数的反向碱基。

![3](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO7-3)

创建一个 `if`/`elif` 决策树来确定每个碱基的互补碱基。

![4](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO7-4)

打印结果。

## 解决方案 2：使用字典查找

我提到过 `if`/`else` 链是你应该尝试替换的东西。那是 18 行代码（LOC），使用字典查找可以更轻松地表示：

```
>>> trans = {
...     'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
...     'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
... }
```

如果我使用 `for` 循环遍历 DNA 字符串，我可以使用 `dict.get()` 方法安全地请求 DNA 字符串中的每个碱基来创建互补序列（参见 图 3-1）。注意，我将使用 `base` 作为 `dict.get()` 的可选第二个参数。如果碱基在查找表中不存在，那么我将默认使用该碱基本身，就像第一个解决方案中的 `else` 情况一样：

```
>>> for base in 'AAAACCCGGT':
...     print(base, trans.get(base, base))
...
A T
A T
A T
A T
C G
C G
C G
G C
G C
T A
```

我可以创建一个 `complement` 变量来保存我生成的新字符串：

```
>>> complement = ''
>>> for base in 'AAAACCCGGT':
...     complement += trans.get(base, base)
...
>>> complement
'TTTTGGGCCA'
```




你之前已经看到，对字符串使用 `reversed()` 函数会返回一个按逆序排列的字符列表：

```
>>> list(reversed(complement))
['A', 'C', 'C', 'G', 'G', 'G', 'T', 'T', 'T', 'T']
```

我可以使用 `str.join()` 函数从列表创建一个新字符串：

```
>>> ''.join(reversed(complement))
'ACCGGGTTTT'
```

当我将所有这些想法整合在一起时，`main()` 函数变得显著更短。它也更容易扩展，因为向决策树添加新分支只需要向字典添加一个新的键/值对：

```
def main() -> None:
    args = get_args()
    trans = { 
        'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
        'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
    }

    complement = '' 
    for base in args.dna: 
        complement += trans.get(base, base) 

    print(''.join(reversed(complement))) 
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO8-1)

这是一个展示如何将一个碱基翻译为其互补碱基的字典。

![2](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO8-2)

初始化一个变量来存放 DNA 互补链。

![3](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO8-3)

遍历 DNA 字符串中的每个碱基。

![4](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO8-4)

将碱基的翻译结果或碱基本身追加到互补链中。

![5](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO8-5)

反转互补链，并用空字符串连接结果。

Python 字符串和列表在某种程度上是可互换的。我可以将 `complement` 变量改为列表，而程序中的其他部分无需更改：

```
def main() -> None:
    args = get_args()
    trans = {
        'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
        'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
    }

    complement = [] 
    for base in args.dna:
        complement += trans.get(base, base)

    print(''.join(reversed(complement)))
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO9-1)

将互补链初始化为空列表而不是字符串。

我在这里强调一下，`+=` 运算符对字符串和列表都有效，用于在末尾追加新值。还有一个 `list.append()` 方法可以实现相同的功能：

```
for base in args.dna:
    complement.append(trans.get(base, base))
```

`reversed()` 函数对列表和字符串同样有效。对我来说有点值得注意的是，为 `complement` 使用两种不同的类型，代码的改动却如此之少。

## 解决方案 3：使用列表推导式

我建议你使用列表推导式，但没有告诉你那是什么。如果你以前从未用过，它本质上是一种在用于创建新列表的方括号（`[]`）内编写 `for` 循环的方法（参见图 3-2）。当 `for` 循环的目标是构建一个新字符串或列表时，使用列表推导式更有意义。

![mpfb 0302](img/mpfb_0302.png)

###### 图 3-2. 列表推导式使用 `for` 循环生成一个新列表

这将初始化 `complement` 并遍历 DNA 字符串的三行代码缩短为一行：

```
def main() -> None:
    args = get_args()
    trans = {
        'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
        'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
    }

    complement = [trans.get(base, base) for base in args.dna] 
    print(''.join(reversed(complement)))
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO10-1)

用列表推导式替换 `for` 循环。

由于 `complement` 变量只使用了一次，我甚至可以通过直接使用列表推导式来进一步缩短代码：

```
print(''.join(reversed([trans.get(base, base) for base in args.dna])))
```

这是可以接受的，因为该行比 PEP8 建议的最大 79 个字符要短，但它不如较长版本易读。你应该使用你认为最直接易懂的版本。

## 解决方案 4：使用 `str.translate()`

在第 2 章中，我使用了 `str.replace()` 方法在将 DNA 转录为 RNA 时将所有 *T* 替换为 *U*。我能在这里使用它吗？让我们试试。我将从初始化 DNA 字符串并将 *A* 替换为 *T* 开始。记住字符串是*不可变的*，这意味着我不能原地更改字符串，而必须用新值覆盖字符串：

```
>>> dna = 'AAAACCCGGT'
>>> dna = dna.replace('A', 'T')
```

现在让我们看看 DNA 字符串：

```
>>> dna
'TTTTCCCGGT'
```

你能看出哪里开始出错了吗？我现在将 *T* 互补为 *A*，看看你是否能发现问题：

```
>>> dna = dna.replace('T', 'A')
>>> dna
'AAAACCCGGA'
```

如图 3-3 所示，第一步中变成 *T* 的所有 *A* 又被改回了 *A*。哦，那条路通向疯狂。

![mpfb 0303](img/mpfb_0303.png)

###### 图 3-3. 迭代使用 `str.replace()` 会导致值的双重替换和错误答案

幸运的是，Python 有 `str.translate()` 函数正是用于此目的。如果你阅读 `help(str.translate)`，你会发现该函数需要一个表“该表必须是 Unicode 序数到 Unicode 序数、字符串或 `None` 的映射。” `trans` 字典表可以胜任，但首先，它必须传递给 `str.maketrans()` 函数，以将互补表转换为使用键的*序数*值的形式：

```
>>> trans = {
...     'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
...     'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
... }
>>> str.maketrans(trans)
{65: 'T', 67: 'G', 71: 'C', 84: 'A', 97: 't', 99: 'g', 103: 'c', 116: 'a'}
```

你可以看到字符串键 `A` 被转换成了整数值 `65`，这与 `ord()` 函数返回的值相同：

```
>>> ord('A')
65
```

这个值代表字符 *A* 在 ASCII（美国信息交换标准代码，发音为 *as-key*）表中的序数位置。也就是说，*A* 是表中的第 65 个字符。`chr()` 函数将逆转此过程，提供序数值所代表的字符：

```
>>> chr(65)
'A'
```

`str.translate()` 函数要求互补表的键使用序数值，这正是我从 `str.maketrans()` 得到的：

```
>>> 'AAAACCCGGT'.translate(str.maketrans(trans))
'TTTTGGGCCA'
```

最后，我需要反转互补链。这是一个整合了所有这些想法的解决方案：

```
def main() -> None:
    args = get_args()

    trans = str.maketrans({ 
        'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
        'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
    })
    print(''.join(reversed(args.dna.translate(trans)))) 
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO11-1)

创建 `str.translate()` 函数所需的翻译表。

![2](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO11-2)

使用 `trans` 表对 DNA 进行互补。反转并连接以形成新字符串。

但是，等等——还有更多！还有另一种更短的写法。根据 `help(str.translate)` 文档：



> 如果只有一个参数，它必须是一个字典，将 Unicode 序号（整数）或字符映射到 Unicode 序号、字符串或`None`。字符键随后会被转换为序号。*如果有两个参数，它们必须是长度相等的字符串，并且在生成的字典中，`x`中的每个字符将被映射到`y`中相同位置的字符。*

因此，我可以移除`trans`字典，并将整个解决方案编写如下：

```python
def main() -> None:
    args = get_args()
    trans = str.maketrans('ACGTacgt', 'TGCAtgca') 
    print(''.join(reversed(args.seq.translate(trans)))) 
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO12-1)

使用两个长度相等的字符串创建转换表。

![2](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO12-2)

创建反向互补序列。

如果你想毁掉某人的一天——而且极有可能，那个人就是未来的你——你甚至可以将此压缩成单行代码。

## 解决方案 5：使用 Bio.Seq

我在本章开头就告诉过你，最终的解决方案将涉及一个现有函数。^(1) 许多从事生物信息学工作的 Python 程序员为名为[Biopython](https://biopython.org)的模块集做出了贡献。他们编写并测试了许多极其有用的算法，当你可以使用别人的代码时，自己编写代码通常没有意义。

请确保你已通过运行以下命令安装了`biopython`：

```
$ python3 -m pip install biopython
```

我可以使用`import Bio`导入整个模块，但只导入我需要的代码更有意义。这里我只需要`Seq`类：

```
>>> from Bio import Seq
```

现在我可以使用`Seq.reverse_complement()`函数：

```
>>> Seq.reverse_complement('AAAACCCGGT')
'ACCGGGTTTT'
```

这个最终解决方案是我推荐的版本，因为它最短，并且使用了现有的、经过充分测试的、有文档的模块，这些模块在 Python 生物信息学中几乎无处不在：

```python
def main() -> None:
    args = get_args()
    print(Seq.reverse_complement(args.dna)) 
```

![1](img/#ch03.html_co_reverse_complement_of_dna___span_class__keep_together__string_manipulation__span__CO13-1)

使用`Bio.Seq.reverse_complement()`函数。

当你对此解决方案运行`mypy`时（你*确实*在每个程序上都运行`mypy`，对吧？），你可能会得到以下错误：

```
=================================== FAILURES ===================================
___________________________________ revc.py ____________________________________
6: error: Skipping analyzing 'Bio': found module but no type hints or library
    stubs
6: note: See https://mypy.readthedocs.io/en/latest/running_mypy.html#missing
    -imports
===================================== mypy =====================================
Found 1 error in 1 file (checked 2 source files)
mypy.ini: No [mypy] section in config file

=========================== short test summary info ============================
FAILED revc.py::mypy
!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!!!
========================= 1 failed, 1 skipped in 0.20s =========================
```

要消除此错误，你可以告诉`mypy`忽略缺少类型注释的导入文件。在[本书 GitHub 仓库的根目录](https://oreil.ly/RpMgV)中，你会找到一个名为*mypy.ini*的文件，内容如下：

```
$ cat mypy.ini
[mypy]
ignore_missing_imports = True
```

将*mypy.ini*文件添加到任何工作目录，可以让你修改`mypy`*在同一目录中运行时*使用的默认值。如果你想使其成为全局更改，以便`mypy`无论在哪个目录中都使用此设置，请将相同内容放入*$HOME/.mypy.ini*。

# 复习

手动创建 DNA 的反向互补序列可以说是成为程序员的必经之路。以下是我展示的内容：

*   你可以使用一系列`if`/`else`语句或使用字典作为查找表来编写决策树。

*   字符串和列表非常相似。两者都可以使用`for`循环进行迭代，并且`+=`运算符可用于向两者追加内容。

*   列表推导式使用`for`循环迭代序列并生成新列表。

*   `reversed()`函数是一个惰性函数，它将返回序列元素的反向迭代器。

*   你可以在 REPL 中使用`list()`函数强制惰性函数、迭代器和生成器生成它们的值。

*   `str.maketrans()`和`str.translate()`函数可以执行字符串替换并生成新字符串。

*   `ord()`函数返回字符的序数值，反之，`chr()`函数返回给定序数值的字符。

*   Biopython 是专门用于生物信息学的模块和函数集合。创建 DNA 反向互补序列的首选方法是使用`Bio.Seq.reverse_complement()`函数。

^(1) 这有点像我的高中微积分老师花了一周时间教我们如何手动求导，然后向我们展示如何通过拉下指数等方式在 20 秒内完成。

# 第 4 章。创建斐波那契数列：编写、测试和基准测试算法

编写斐波那契数列的实现是成为程序员的英雄之旅的又一步。[Rosalind 斐波那契描述](https://oreil.ly/7vkRw)指出，该数列的起源是对兔子繁殖的数学模拟，它依赖于一些重要（且不切实际）的假设：

*   第一个月从一对新生兔子开始。

*   兔子在一个月后可以繁殖。

*   每个月，每只达到繁殖年龄的兔子都会与另一只达到繁殖年龄的兔子交配。

*   两只兔子交配后恰好一个月，它们会产下一窝大小相同的幼崽。

*   兔子是不朽的，并且永远不会停止交配。

该数列总是以数字 0 和 1 开始。后续数字可以通过将列表中前两个数字相加*无限*生成，如图 4-1 所示。

![mpfb 0401](img/mpfb_0401.png)

###### 图 4-1。斐波那契数列的前八个数字——在初始的 0 和 1 之后，后续数字是通过将前两个数字相加创建的

如果你在网上搜索解决方案，你会发现几十种不同的生成数列的方法。我想专注于三种相当不同的方法。第一个解决方案使用*命令式*方法，其中算法严格定义每一步。下一个解决方案使用*生成器*函数，最后一个将专注于*递归*解决方案。递归虽然有趣，但当我尝试生成更多数列时，速度会急剧下降，但事实证明，性能问题可以通过缓存来解决。

你将学习：

*   如何手动验证参数并抛出错误

*   如何使用列表作为栈

*   如何编写生成器函数

*   如何编写递归函数

*   为什么递归函数可能很慢以及如何通过记忆化来解决这个问题

*   如何使用函数装饰器

#### 入门

本章的代码和测试位于*04_fib*目录中。首先将第一个解决方案复制到`fib.py`：

```
$ cd 04_fib/
$ cp solution1_list.py fib.py
```

请求使用说明以查看参数是如何定义的。你可以使用`n`和`k`，但我选择使用名称`generations`和`litter`：



# 命令行参数处理与验证

## 程序帮助信息与参数说明

```
$ ./fib.py -h
usage: fib.py [-h] generations litter

Calculate Fibonacci

positional arguments:
  generations  Number of generations
  litter       Size of litter per generation

optional arguments:
  -h, --help   show this help message and exit
```

这将是第一个接受非字符串参数的程序。Rosalind 挑战要求该程序应接受两个正整数值：

*   `n` ≤ 40，表示代数

*   `k` ≤ 5，表示每对亲本产生的后代数量

## 参数类型验证

尝试传入非整数值，观察程序如何失败：

```
$ ./fib.py foo
usage: fib.py [-h] generations litter
fib.py: error: argument generations: invalid int value: 'foo'
```

你可能看不出来，但除了打印简短的用法说明和有用的错误信息外，程序还生成了一个非零的退出值。在 Unix 命令行中，退出值 `0` 表示成功。我将其理解为“零错误”。在 `bash` shell 中，我可以检查 `$?` 变量来查看最近一个进程的退出状态。例如，命令 `echo Hello` 应该以值 `0` 退出，事实也确实如此：

```
$ echo Hello
Hello
$ echo $?
0
```

再次尝试之前失败的命令，然后检查 `$?`：

```
$ ./fib.py foo
usage: fib.py [-h] generations litter
fib.py: error: argument generations: invalid int value: 'foo'
$ echo $?
2
```

退出状态为 `2` 并不如其值非零这一事实重要。这是一个行为良好的程序，因为它拒绝无效参数，打印有用的错误信息，并以非零状态退出。如果这个程序是数据处理流水线的一部分（例如 *Makefile*，在附录 A 中讨论），非零退出值将导致整个流程停止，这是件好事。那些默默接受无效值、悄无声息地失败或根本不失败的程序，可能导致无法重现的结果。程序正确验证参数并在无法继续时令人信服地失败，这一点至关重要。

程序甚至对其接受的数字类型也非常严格。值必须是整数。它也会拒绝任何浮点值：

```
$ ./fib.py 5 3.2
usage: fib.py [-h] generations litter
fib.py: error: argument litter: invalid int value: '3.2'
```

从技术上讲，程序的所有命令行参数都是作为字符串接收的。即使命令行上的 `5` 看起来像*数字* 5，它实际上是*字符* “5”。在这种情况下，我依赖 `argparse` 尝试将值从字符串转换为整数。当转换失败时，`argparse` 会生成这些有用的错误信息。

## 参数范围验证

此外，程序会拒绝 `generations` 和 `litter` 参数中不在允许范围内的值。请注意，错误信息包含了参数名称和有问题的值，以便向用户提供足够的反馈，从而可以修正它：

```
$ ./fib.py -3 2
usage: fib.py [-h] generations litter
fib.py: error: generations "-3" must be between 1 and 40 
$ ./fib.py 5 10
usage: fib.py [-h] generations litter
fib.py: error: litter "10" must be between 1 and 5 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO1-1)

`generations` 参数 `-3` 不在规定的值范围内。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO1-2)

`litter` 参数 `10` 过高。

## 实现代码

查看解决方案的第一部分，了解如何实现此功能：

```
import argparse
from typing import NamedTuple

class Args(NamedTuple):
    """ Command-line arguments """
    generations: int 
    litter: int 

def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Calculate Fibonacci',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('gen', 
                        metavar='generations',
                        type=int, 
                        help='Number of generations')

    parser.add_argument('litter', 
                        metavar='litter',
                        type=int,
                        help='Size of litter per generation')

    args = parser.parse_args() 

    if not 1 <= args.gen <= 40: 
        parser.error(f'generations "{args.gen}" must be between 1 and 40') 

    if not 1 <= args.litter <= 5: 
        parser.error(f'litter "{args.litter}" must be between 1 and 5') 

    return Args(generations=args.gen, litter=args.litter) 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-1)

`generations` 字段必须是 `int` 类型。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-2)

`litter` 字段也必须是 `int` 类型。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-3)

`gen` 位置参数首先定义，因此它将接收第一个位置值。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-4)

`type=int` 指示了值所需的类别。请注意，`int` 指示的是类别本身，而不是类别的名称。

![5](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-5)

`litter` 位置参数第二个定义，因此它将接收第二个位置值。

![6](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-6)

尝试解析参数。任何失败都将导致错误信息和程序以非零值退出。

![7](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-7)

`args.gen` 的值现在是一个实际的 `int` 值，因此可以对其进行数值比较。检查它是否在可接受的范围内。

![8](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-8)

使用 `parser.error()` 函数生成错误并退出程序。

![9](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-9)

同样检查 `args.litter` 参数的值。

![10](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-10)

生成包含用户修复问题所需信息的错误。

![11](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO2-11)

如果程序执行到此点，则参数是可接受范围内的有效整数值，因此返回 `Args`。

我可以在 `main()` 函数中检查 `generations` 和 `litter` 值是否在正确的范围内，但我更喜欢在 `get_args()` 函数内尽可能多地进行参数验证，这样我就可以使用 `parser.error()` 函数生成有用的消息，并以非零值退出程序。

## 创建新脚本

删除 `fib.py` 程序，使用 `new.py` 或你偏好的创建程序的方法重新开始：

```
$ new.py -fp 'Calculate Fibonacci' fib.py
Done, see new script "fib.py".
```

你可以用前面的代码替换 `get_args()` 定义，然后像这样修改你的 `main()` 函数：

```
def main() -> None:
    args = get_args()
    print(f'generations = {args.generations}')
    print(f'litter = {args.litter}')
```

使用无效输入运行你的程序，并验证你看到前面所示的那种错误信息。使用可接受的值运行你的程序，并验证你看到这种输出：



```
$ ./fib.py 1 2
generations = 1
litter = 2
```

运行`pytest`查看你的程序通过和失败的测试。你应该通过前四个测试，但第五个会失败：

```
$ pytest -xv
========================== test session starts ==========================
...
tests/fib_test.py::test_exists PASSED                             [ 14%]
tests/fib_test.py::test_usage PASSED                              [ 28%]
tests/fib_test.py::test_bad_generations PASSED                    [ 42%]
tests/fib_test.py::test_bad_litter PASSED                         [ 57%]
tests/fib_test.py::test_1 FAILED                                  [ 71%] 

=============================== FAILURES ================================
________________________________ test_1 _________________________________

    def test_1():
        """runs on good input"""

        rv, out = getstatusoutput(f'{RUN} 5 3') 
        assert rv == 0
>       assert out == '19' 
E       AssertionError: assert 'generations = 5\nlitter = 3' == '19' 
E         - 19    
E         + generations = 5 
E         + litter = 3

tests/fib_test.py:60: AssertionError
======================== short test summary info ========================
FAILED tests/fib_test.py::test_1 - AssertionError: assert 'generations...
!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!
====================== 1 failed, 4 passed in 0.38s ======================
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO3-1)

第一个失败的测试。由于`-x`标志，测试在此处停止。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO3-2)

程序使用`5`作为代数，`3`作为每窝数量运行。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO3-3)

输出应该是`19`。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO3-4)

这显示了正在比较的两个字符串不相等。

![5](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO3-5)

期望值是`19`。

![6](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO3-6)

这是接收到的输出。

`pytest`的输出正努力指出具体出了什么问题。它显示了程序是如何运行的，以及期望值与实际产出的对比。程序应该打印 19，这是使用每窝数量为 3 时斐波那契数列的第五个数字。如果你想自己完成程序，请直接开始。你应该使用`pytest`来验证你是否通过了所有测试。同时，运行`make test`来使用`pylint`、`flake8`和`mypy`检查你的程序。如果你需要一些指导，我将介绍我之前描述的第一种方法。

## 命令式方法

图 4-2 描绘了斐波那契数列的增长。较小的兔子表示必须成熟为较大的、可繁殖的兔子的非繁殖对。

![mpfb 0402](img/mpfb_0402.png)

###### 图 4-2\. 斐波那契数列增长的可视化，使用每窝数量为 1 的交配兔子对

你可以看到，要生成前两个之后的任何数字，我需要知道前两个数字。我可以使用这个公式来描述斐波那契数列（*F*）中任何位置*n*的值：

*F*[*n*] = *F*[*n* − 1] + *F*[*n* − 2]

Python 中哪种数据结构可以让我按顺序保存一系列数字并按位置引用它们？一个列表。我将从*F*[1] = 0 和*F*[2] = 1 开始：

```
>>> fib = [0, 1]
```

*F*[3]的值是*F*[2] + *F*[1] = 1 + 0 = 1。生成下一个数字时，我总是引用序列的*最后两个*元素。使用负索引表示从列表*末尾*的位置将是最容易的。列表中的最后一个值总是在位置`-1`：

```
>>> fib[-1]
1
```

倒数第二个值在`-2`：

```
>>> fib[-2]
0
```

我需要将这个值乘以每窝数量来计算该代产生的后代数量。首先，我将考虑每窝数量为 1：

```
>>> litter = 1
>>> fib[-2] * litter
0
```

我想将这两个数字相加，并将结果附加到列表中：

```
>>> fib.append((fib[-2] * litter) + fib[-1])
>>> fib
[0, 1, 1]
```

如果我再次这样做，我可以看到正确的序列正在形成：

```
>>> fib.append((fib[-2] * litter) + fib[-1])
>>> fib
[0, 1, 1, 2]
```

我需要重复这个动作`generations`次。（从技术上讲，它将是`generations`-1 次，因为 Python 使用 0 基索引。）我可以使用 Python 的`range()`函数生成从`0`到但不包括结束值的数字列表。我调用这个函数仅仅是为了迭代特定次数的副作用，因此不需要`range()`函数产生的值。通常使用下划线（`_`）变量来表示忽略某个值的意图：

```
>>> fib = [0, 1]
>>> litter = 1
>>> generations = 5
>>> for _ in range(generations - 1):
...     fib.append((fib[-2] * litter) + fib[-1])
...
>>> fib
[0, 1, 1, 2, 3, 5]
```

这应该足以让你创建一个通过测试的解决方案。在下一节中，我将介绍另外两个突出 Python 一些非常有趣部分的解决方案。

# 解决方案

所有以下解决方案都使用之前显示的相同`get_args()`。

## 解决方案 1：使用列表作为栈的命令式解决方案

这是我编写命令式解决方案的方式。我使用列表作为一种*栈*来跟踪过去的值。我不需要所有值，只需要最后两个，但不断增长列表并引用最后两个值相当容易：

```
def main() -> None:
    args = get_args()

    fib = [0, 1] 
    for _ in range(args.generations - 1): 
        fib.append((fib[-2] * args.litter) + fib[-1]) 

    print(fib[-1]) 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO4-1)

从`0`和`1`开始。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO4-2)

使用`range()`函数创建正确数量的循环。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO4-3)

将下一个值附加到序列。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO4-4)

打印序列的最后一个数字。

我在`for`循环中使用了`_`变量名，表示我不打算使用该变量。下划线是一个有效的 Python 标识符，使用它来表示*一次性*值也是一种惯例。例如，代码检查工具可能会看到我给一个变量赋了值但从未使用过，这通常表示可能的错误。下划线变量表明我不打算使用该值。在这种情况下，我纯粹使用`range()`函数来创建所需数量的循环的副作用。

这被认为是一个*命令式*解决方案，因为代码直接编码了算法的每条指令。当你阅读递归解决方案时，你会看到算法可以以更声明性的方式编写，这也带来了我必须处理的意外后果。



对此稍作修改，可以将这段代码放入一个我称之为`fib()`的函数中。请注意，在 Python 中可以在一个函数内部声明另一个函数，就像这里我将在`main()`内部创建`fib()`。我这样做是为了能够引用`args.litter`参数，从而创建一个*闭包*，因为该函数捕获了`litter`大小的运行时值：

```python
def main() -> None:
    args = get_args()

    def fib(n: int) -> int: 
        nums = [0, 1] 
        for _ in range(n - 1): 
            nums.append((nums[-2] * args.litter) + nums[-1]) 
        return nums[-1] 

    print(fib(args.generations)) 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-1)

创建一个名为`fib()`的函数，它接受一个整数参数`n`并返回一个整数。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-2)

这与之前的代码相同。注意这个列表被命名为`nums`，以避免与函数名冲突。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-3)

使用`range()`函数来迭代代数。使用`_`来忽略值。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-4)

该函数引用了`args.litter`参数，因此创建了一个闭包。

![5](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-5)

使用`return`将最终值返回给调用者。

![6](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-6)

使用`args.generations`参数调用`fib()`函数。

在前面的例子中，`fib()`函数的作用域仅限于`main()`函数。*作用域*指的是程序中特定函数名或变量可见或合法的部分。

我不必使用闭包。以下是我如何用标准函数表达相同想法的方式：

```python
def main() -> None:
    args = get_args()

    print(fib(args.generations, args.litter)) 

def fib(n: int, litter: int) -> int: 
    nums = [0, 1]
    for _ in range(n - 1):
        nums.append((nums[-2] * litter) + nums[-1])

    return nums[-1]
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO6-1)

`fib()`函数必须用两个参数调用。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO6-2)

该函数需要代数和`litter`大小两个参数。函数体本质上是相同的。

在前面的代码中，你看到我必须向`fib()`传递两个参数，而闭包只需要一个参数，因为`litter`被捕获了。绑定值并减少参数数量是创建闭包的一个有效理由。编写闭包的另一个原因是限制函数的作用域。`fib()`的闭包定义仅在`main()`函数内部有效，但前面的版本在整个程序中都是可见的。将一个函数隐藏在另一个函数内部会使其更难测试。在这种情况下，`fib()`函数几乎是整个程序，因此测试已经写在*tests/fib_test.py*中了。

## 解决方案 2：创建生成器函数

在前面的解决方案中，我生成了斐波那契数列直到请求的值，然后停止；然而，这个数列是无限的。我能创建一个函数来生成数列的*所有*数字吗？技术上可以，但它永远不会结束，毕竟是无限的。

Python 有一种方法可以暂停一个生成可能无限序列的函数。我可以使用`yield`从函数中返回一个值，暂时离开函数，然后在请求下一个值时恢复到相同状态。这种函数称为*生成器*，以下是我如何使用它来生成数列：

```python
def fib(k: int) -> Generator[int, None, None]: 
    x, y = 0, 1 
    yield x 

    while True: 
        yield y 
        x, y = y * k, x + y 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO7-1)

类型签名表明函数接受参数`k`（`litter`大小），它必须是一个`int`。它返回一个特殊类型的函数`Generator`，该函数生成`int`值，并且没有 send 或 return 类型。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO7-2)

我只需要跟踪最后两代，我将它们初始化为`0`和`1`。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO7-3)

生成`0`。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO7-4)

创建一个无限循环。

![5](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO7-5)

生成上一代的值。

![6](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO7-6)

将`x`（两代前）设置为当前代乘以`litter`大小。将`y`（一代前）设置为当前两代的和。

生成器的行为类似于迭代器，根据代码的请求产生值，直到耗尽。由于这个生成器只会生成 yield 值，因此 send 和 return 类型是`None`。否则，这段代码执行的操作与程序的第一个版本完全相同，只是在一个花哨的生成器函数内部。参见图 4-3 以了解该函数如何为两个不同的`litter`大小工作。

![mpfb 0403](img/mpfb_0403.png)

###### 图 4-3. 描述了`fib()`生成器的状态如何随时间变化（`n`=5），针对两个不同的`litter`大小（`k`=1 和`k`=3）

`Generator`的类型签名看起来有点复杂，因为它定义了 yield、send 和 return 的类型。我在这里不需要深入探讨，但我建议你阅读[`typing`模块的文档](https://oreil.ly/Oir3d)。

以下是使用方法：

```python
def main() -> None:
    args = get_args()
    gen = fib(args.litter) 
    seq = [next(gen) for _ in range(args.generations + 1)] 
    print(seq[-1]) 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO8-1)

`fib()`函数接受`litter`大小作为参数并返回一个生成器。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO8-2)

使用`next()`函数从生成器中检索下一个值。使用列表推导式来执行正确次数的操作，以生成直到请求值的数列。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO8-3)

打印数列中的最后一个数字。

`range()`函数有所不同，因为第一个版本已经包含了`0`和`1`。在这里，我必须额外调用两次生成器来产生这些值。

虽然我更喜欢列表推导式，但我并不需要整个列表。我只关心最终值，所以我可以这样写：

```python
def main() -> None:
    args = get_args()
    gen = fib(args.litter)
    answer = 0 
    for _ in range(args.generations + 1): 
        answer = next(gen) 
    print(answer) 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO9-1)

将答案初始化为`0`。




![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO9-2)

创建正确数量的循环。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO9-3)

获取当前世代的值。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO9-4)

打印答案。

事实上，重复调用一个函数来生成列表是相当常见的，因此有一个函数可以为我们做这件事。`itertools.islice()` 函数会“创建一个迭代器，从可迭代对象中返回选定的元素”。以下是我如何使用它：

```python
def main() -> None:
    args = get_args()
    seq = list(islice(fib(args.litter), args.generations + 1)) 
    print(seq[-1]) 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO10-1)

`islice()` 的第一个参数是要调用的函数，第二个参数是调用它的次数。该函数是惰性的，因此我使用 `list()` 来强制获取值。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO10-2)

打印最后一个值。

由于我只使用 `seq` 变量一次，我可以省略该赋值。如果基准测试证明以下版本是性能最佳的，我可能会愿意写一个单行代码：

```python
def main() -> None:
    args = get_args()
    print(list(islice(fib(args.litter), args.generations + 1))[-1])
```

聪明的代码很有趣，但可能变得难以阅读。^(1) 谨此提醒。

生成器很酷，但比生成列表更复杂。它们是生成非常大或潜在无限值序列的合适方式，因为它们是惰性的，只在你的代码需要时才计算下一个值。

## 解决方案 3：使用递归和记忆化

虽然有更多有趣的方法来编写算法以生成无限数字序列，但我将再展示一种使用*递归*的方法，即函数调用自身：

```python
def main() -> None:
    args = get_args()

    def fib(n: int) -> int: 
        return 1 if n in (1, 2) \ 
            else fib(n - 2) * args.litter + fib(n - 1) 

    print(fib(args.generations)) 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO11-1)

定义一个名为 `fib()` 的函数，它接受所需世代的编号作为 `int` 并返回一个 `int`。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO11-2)

如果世代是 `1` 或 `2`，则返回 `1`。这是至关重要的基本情况，不会进行递归调用。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO11-3)

对于所有其他情况，调用 `fib()` 函数两次，一次用于前两代，另一次用于前一代。像之前一样考虑窝仔大小。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO11-4)

打印给定世代的 `fib()` 函数结果。

这是我将 `fib()` 函数定义为 `main()` 函数*内部*闭包的另一个实例，以便在 `fib()` 函数内部使用 `args.litter` 值。这是为了围绕 `args.litter` 进行闭包，有效地将该值绑定到函数。如果我在 `main()` 函数外部定义该函数，我就必须在递归调用中传递 `args.litter` 参数。

这是一个非常优雅的解决方案，在几乎每个计算机科学入门课程中都会教授。研究它很有趣，但结果却非常慢，因为我最终调用了函数太多次。也就是说，`fib(5)` 需要调用 `fib(4)` 和 `fib(3)` 来将这些值相加。反过来，`fib(4)` 需要调用 `fib(3)` 和 `fib(2)`，依此类推。图 4-4 显示 `fib(5)` 导致 14 次函数调用以产生 5 个不同的值。例如，`fib(2)` 被计算了三次，但我们只需要计算一次。

![mpfb 0404](img/mpfb_0404.png)

###### 图 4-4。`fib(5)` 的调用栈导致对函数的多次递归调用，其数量随着输入值的增加而近似呈指数增长

为了说明问题，我将采样该程序在最大 `n` 为 40 时完成所需的时间。同样，我将使用 `bash` 中的 `for` 循环向你展示我通常如何在命令行上对这样的程序进行基准测试：

```bash
$ for n in 10 20 30 40;
> do echo "==> $n <==" && time ./solution3_recursion.py $n 1
> done
==> 10 <==
55

real	0m0.045s
user	0m0.032s
sys	0m0.011s
==> 20 <==
6765

real	0m0.041s
user	0m0.031s
sys	0m0.009s
==> 30 <==
832040

real	0m0.292s
user	0m0.281s
sys	0m0.009s
==> 40 <==
102334155

real	0m31.629s
user	0m31.505s
sys	0m0.043s
```

从 `n`=`30` 时的 0.29 秒跳到 `n`=`40` 时的 31 秒是巨大的。想象一下达到 50 及以上。我需要找到一种方法来加速这个过程，或者放弃对递归的所有希望。解决方案是缓存先前计算的结果。这被称为*记忆化*，有许多方法可以实现这一点。以下是一种方法。注意你需要导入 `typing.Callable`：

```python
def memoize(f: Callable) -> Callable: 
    """ Memoize a function """

    cache = {} 

    def memo(x): 
        if x not in cache: 
            cache[x] = f(x) 
        return cache[x] 

    return memo 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO12-1)

定义一个函数，它接受一个函数（*可调用*的东西）并返回一个函数。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO12-2)

使用字典存储缓存值。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO12-3)

将 `memo()` 定义为围绕缓存的闭包。该函数在调用时将接受某个参数 `x`。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO12-4)

查看参数值是否在缓存中。

![5](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO12-5)

如果不在，则使用参数调用函数，并将该参数值的缓存设置为结果。

![6](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO12-6)

返回参数的缓存值。

![7](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO12-7)

返回新函数。

请注意，`memoize()` 函数返回一个新函数。在 Python 中，函数被认为是*一等对象*，这意味着它们可以像其他类型的变量一样使用——你可以将它们作为参数传递并覆盖它们的定义。`memoize()` 函数是*高阶函数*（HOF）的一个例子，因为它接受其他函数作为参数。我将在整本书中使用其他 HOF，如 `filter()` 和 `map()`。

要使用 `memoize()` 函数，我将定义 `fib()`，然后用记忆化版本*重新定义它*。如果你运行这个，无论 `n` 有多高，你都会看到几乎瞬间完成的结果：

```python
def main() -> None:
    args = get_args()

    def fib(n: int) -> int:
        return 1 if n in (1, 2) else fib(n - 2) * args.litter + fib(n - 1)

    fib = memoize(fib) 

    print(fib(args.generations))
```




![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO13-1)

用记忆化函数覆盖现有的 `fib()` 定义。

实现这一点的一个首选方法是使用*装饰器*，它是一个修改另一个函数的函数：

```python
def main() -> None:
    args = get_args()

    @memoize 
    def fib(n: int) -> int:
        return 1 if n in (1, 2) else fib(n - 2) * args.litter + fib(n - 1)

    print(fib(args.generations))
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO14-1)

用 `memoize()` 函数装饰 `fib()` 函数。

编写记忆化函数虽然有趣，但事实再次证明，这是一个如此常见的需求，以至于别人已经为我们解决了。我可以移除 `memoize()` 函数，转而导入 `functools.lru_cache`（最近最少使用缓存）函数：

```python
from functools import lru_cache
```

用 `lru_cache()` 函数装饰 `fib()` 函数，以最少的干扰获得记忆化功能：

```python
def main() -> None:
    args = get_args()

    @lru_cache() 
    def fib(n: int) -> int:
        return 1 if n in (1, 2) else fib(n - 2) * args.litter + fib(n - 1)

    print(fib(args.generations))
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO15-1)

通过用 `lru_cache()` 函数装饰来记忆化 `fib()` 函数。请注意，Python 3.6 需要括号，但 3.8 及更高版本则不需要。

# 基准测试解决方案

哪个解决方案最快？我已经向你展示了如何在 `bash` 中使用 `for` 循环和 `time` 命令来比较命令的运行时间：

```bash
$ for py in ./solution1_list.py ./solution2_generator_islice.py \
./solution3_recursion_lru_cache.py; do echo $py && time $py 40 5; done
./solution1_list.py
148277527396903091

real	0m0.070s
user	0m0.043s
sys	0m0.016s
./solution2_generator_islice.py
148277527396903091

real	0m0.049s
user	0m0.033s
sys	0m0.013s
./solution3_recursion_lru_cache.py
148277527396903091

real	0m0.041s
user	0m0.030s
sys	0m0.010s
```

看起来使用 LRU 缓存的递归解决方案是最快的，但我的数据量非常少——每个程序只运行了一次。而且，我必须肉眼观察这些数据并找出哪个最快。

有一个更好的方法。我安装了一个名为 [`hyperfine`](https://oreil.ly/shqOS) 的工具，它可以多次运行每个命令并比较结果：

```bash
$ hyperfine -L prg ./solution1_list.py,./solution2_generator_islice.py,\
./solution3_recursion_lru_cache.py '{prg} 40 5' --prepare 'rm -rf __pycache__'
Benchmark #1: ./solution1_list.py 40 5
  Time (mean ± σ):      38.1 ms ±   1.1 ms    [User: 28.3 ms, System: 8.2 ms]
  Range (min … max):    36.6 ms …  42.8 ms    60 runs

Benchmark #2: ./solution2_generator_islice.py 40 5
  Time (mean ± σ):      38.0 ms ±   0.6 ms    [User: 28.2 ms, System: 8.1 ms]
  Range (min … max):    36.7 ms …  39.2 ms    66 runs

Benchmark #3: ./solution3_recursion_lru_cache.py 40 5
  Time (mean ± σ):      37.9 ms ±   0.6 ms    [User: 28.1 ms, System: 8.1 ms]
  Range (min … max):    36.6 ms …  39.4 ms    65 runs

Summary
  './solution3_recursion_lru_cache.py 40 5' ran
    1.00 ± 0.02 times faster than './solution2_generator_islice.py 40 5'
    1.01 ± 0.03 times faster than './solution1_list.py 40 5'
```

看起来 `hyperfine` 运行了每个命令 60-66 次，对结果取平均值，并发现 `solution3_recursion_lru_cache.py` 程序可能稍微快一点。你可能还会发现另一个有用的基准测试工具是 [`bench`](https://oreil.ly/FKnmd)，但你可以在互联网上搜索其他可能更符合你口味的基准测试工具。无论你使用什么工具，基准测试与测试对于挑战你对代码的假设都至关重要。

我使用了 `--prepare` 选项来告诉 `hyperfine` 在运行命令之前删除 *pycache* 目录。这是 Python 创建的一个目录，用于缓存程序的*字节码*。如果程序的源代码自上次运行以来没有更改，那么 Python 可以跳过编译，直接使用 *pycache* 目录中存在的字节码版本。我需要删除这个目录，因为 `hyperfine` 在运行命令时检测到了统计异常值，这可能是由于缓存效应造成的。

# 测试好的、坏的和丑陋的

对于每个挑战，我希望你花一部分时间通读测试。学习如何设计和编写测试与我向你展示的其他任何事情一样重要。正如我之前提到的，我的第一个测试检查预期的程序是否存在，并在需要时生成使用说明。之后，我通常会提供无效输入以确保程序失败。我想重点介绍针对错误的 `n` 和 `k` 参数的测试。它们本质上是相同的，所以我只展示第一个，因为它演示了如何随机选择一个无效的整数值——一个可能是负数或过大的值：

```python
def test_bad_n():
    """ Dies when n is bad """

    n = random.choice(list(range(-10, 0)) + list(range(41, 50))) 
    k = random.randint(1, 5) 
    rv, out = getstatusoutput(f'{RUN} {n} {k}') 
    assert rv != 0 
    assert out.lower().startswith('usage:') 
    assert re.search(f'n "{n}" must be between 1 and 40', out) 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-1)

连接两个无效数字范围的列表，并随机选择一个值。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-2)

在 `1` 到 `5` 的范围内选择一个随机整数（包含两个边界）。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-3)

使用参数运行程序并捕获输出。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-4)

确保程序报告了失败（非零退出值）。

![5](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-5)

检查输出是否以使用说明开头。

![6](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-6)

查找描述 `n` 参数问题的错误消息。

我经常喜欢在测试中使用随机选择的无效值。这部分源于为学生编写测试，这样他们就不会编写在单个错误输入上就失败的程序，但我也发现它有助于我不会意外地为特定的输入值编写代码。我还没有介绍 `random` 模块，但它提供了一种进行伪随机选择的方法。首先，你需要导入该模块：

```python
>>> import random
```

例如，你可以使用 `random.randint()` 从给定范围中选择一个整数：

```python
>>> random.randint(1, 5)
2
>>> random.randint(1, 5)
5
```

或者使用 `random.choice()` 函数从某个序列中随机选择一个值。在这里，我想构造一个由负数范围和正数范围组成的非连续范围：

```python
>>> random.choice(list(range(-10, 0)) + list(range(41, 50)))
46
>>> random.choice(list(range(-10, 0)) + list(range(41, 50)))
-1
```

接下来的测试都向程序提供了良好的输入。例如：

```python
def test_2():
    """ Runs on good input """

    rv, out = getstatusoutput(f'{RUN} 30 4') 
    assert rv == 0 
    assert out == '436390025825' 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO17-1)

这些是我在尝试解决 Rosalind 挑战时得到的值。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO17-2)



程序不应在此输入上失败。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO17-3)

这是 Rosalind 认可的正确答案。

测试，如同文档，是写给未来自己的一封情书。尽管测试可能显得枯燥，但当你尝试添加一个新功能却不小心破坏了之前正常工作的部分时，你会感激那些失败的测试。勤勉地编写和运行测试可以防止你部署有问题的程序。

# 在所有解决方案上运行测试套件

你已经看到，在每一章中，我都会编写多个解决方案来探索解决问题的各种方法。我完全依赖我的测试来确保我的程序是正确的。你可能很好奇我是如何自动化测试每一个解决方案的过程的。查看 `Makefile` 并找到 `all` 目标：

```
$ cat Makefile
.PHONY: test

test:
	python3 -m pytest -xv --flake8 --pylint --mypy fib.py tests/fib_test.py

all:
    ../bin/all_test.py fib.py
```

`all_test.py` 程序会在运行测试套件之前，用每个解决方案覆盖 `fib.py` 程序。这可能会覆盖你的解决方案。在运行 `make all` 之前，请务必将你的版本提交到 Git 或至少制作一个副本，否则你可能会丢失你的工作。

以下是被 `all` 目标运行的 `all_test.py` 程序。我将把它分成两部分，首先是从开头到 `get_args()` 的第一部分。现在大部分内容你应该已经熟悉了：

```
#!/usr/bin/env python3
""" Run the test suite on all solution*.py """

import argparse
import os
import re
import shutil
import sys
from subprocess import getstatusoutput
from functools import partial
from typing import NamedTuple

class Args(NamedTuple):
    """ Command-line arguments """
    program: str 
    quiet: bool 

# --------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Run the test suite on all solution*.py',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('program', metavar='prg', help='Program to test') 

    parser.add_argument('-q', '--quiet', action='store_true', help='Be quiet') 

    args = parser.parse_args()

    return Args(args.program, args.quiet)
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO18-1)

要测试的程序名称，在本例中是 `fib.py`。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO18-2)

一个 `True` 或 `False` 的布尔值，用于控制输出的多少。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO18-3)

默认类型是 `str`。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO18-4)

`action='store_true'` 使其成为一个布尔标志。如果提供了该标志，值将为 `True`，否则为 `False`。

`main()` 函数是进行测试的地方：

```
def main() -> None:
    args = get_args()
    cwd = os.getcwd() 
    solutions = list( 
        filter(partial(re.match, r'solution.*\.py'), os.listdir(cwd))) 

    for solution in sorted(solutions): 
        print(f'==> {solution} <==')
        shutil.copyfile(solution, os.path.join(cwd, args.program)) 
        subprocess.run(['chmod', '+x', args.program], check=True) 
        rv, out = getstatusoutput('make test') 
        if rv != 0: 
            sys.exit(out) 

        if not args.quiet: 
            print(out)

    print('Done.') 
```

![1](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-1)

获取当前工作目录，如果你在运行命令时位于 `04_fib` 目录中，那么这就是该目录。

![2](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-2)

在当前目录中查找所有 `solution*.py` 文件。

![3](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-3)

`filter()` 和 `partial()` 都是高阶函数（HOFs）；我接下来会解释它们。

![4](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-4)

文件名将是随机顺序的，因此需要遍历排序后的文件。

![5](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-5)

将 `solution*.py` 文件复制到测试文件名。

![6](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-6)

使程序可执行。

![7](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-7)

运行 `make test` 命令，并捕获返回值和输出。

![8](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-8)

检查返回值是否不为 `0`。

![9](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-9)

在打印测试输出并返回非零值的同时退出此程序。

![10](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-10)

除非程序应该保持安静，否则打印测试输出。

![11](img/#ch04.html_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-11)

让用户知道程序正常完成。

在前面的代码中，我使用了 `sys.exit()` 来立即停止程序，打印错误消息，并返回一个非零的退出值。如果你查阅文档，你会发现你可以用无参数、一个整数值或一个对象（如字符串）来调用 `sys.exit()`，我使用的是后者：

```
exit(status=None, /)
    Exit the interpreter by raising SystemExit(status).

    If the status is omitted or None, it defaults to zero (i.e., success).
    If the status is an integer, it will be used as the system exit status.
    If it is another kind of object, it will be printed and the system
    exit status will be one (i.e., failure).
```

前面的程序还使用了 `filter()` 或 `partial()` 函数，我还没有介绍过。这两个都是高阶函数（HOFs）。我将解释我如何以及为什么使用它们。首先，`os.listdir()` 函数将返回目录的全部内容，包括文件和目录：

```
>>> import os
>>> files = os.listdir()
```

这里有很多内容，所以我将从 `pprint` 模块导入 `pprint()` 函数来*漂亮地打印*它：

```
>>> from pprint import pprint
>>> pprint(files)
['solution3_recursion_memoize_decorator.py',
 'solution2_generator_for_loop.py',
 '.pytest_cache',
 'Makefile',
 'solution2_generator_islice.py',
 'tests',
 '__pycache__',
 'fib.py',
 'README.md',
 'solution3_recursion_memoize.py',
 'bench.html',
 'solution2_generator.py',
 '.mypy_cache',
 '.gitignore',
 'solution1_list.py',
 'solution3_recursion_lru_cache.py',
 'solution3_recursion.py']
```



我想筛选出那些以`solution`开头、以`.py`结尾的文件名。在命令行中，我会使用像`solution*.py`这样的*文件通配符*来匹配这个模式，其中`*`表示*零个或多个任意字符*，而`.`是一个字面点。这个模式的正则表达式版本是稍微复杂一些的`solution.*\.py`，其中`.`（点）是一个正则表达式元字符，表示*任意字符*，而`*`（星号）表示*零个或多个*（参见图 4-5）。为了表示一个字面点，我需要用反斜杠（`\.`）对其进行转义。请注意，使用原始字符串（*raw* string）来包含这个模式是谨慎的做法。

![mpfb 0405](img/mpfb_0405.png)

###### 图 4-5. 用于查找匹配文件通配符`solution*.py`的文件的正则表达式

当匹配成功时，会返回一个`re.Match`对象：

```
>>> import re
>>> re.match(r'solution.*\.py', 'solution1.py')
<re.Match object; span=(0, 12), match='solution1.py'>
```

当匹配失败时，会返回`None`值。我必须在这里使用`type()`，因为`None`值不会在 REPL 中显示：

```
>>> type(re.match(r'solution.*\.py', 'fib.py'))
<class 'NoneType'>
```

我想将这个匹配应用到`os.listdir()`返回的所有文件上。我可以使用`filter()`和`lambda`关键字来创建一个*匿名*函数。`files`中的每个文件名都作为匹配中使用的`name`参数传递。`filter()`函数只会返回从给定函数返回真值的元素，因此那些匹配失败时返回`None`的文件名会被排除：

```
>>> pprint(list(filter(lambda name: re.match(r'solution.*\.py', name), files)))
['solution3_recursion_memoize_decorator.py',
 'solution2_generator_for_loop.py',
 'solution2_generator_islice.py',
 'solution3_recursion_memoize.py',
 'solution2_generator.py',
 'solution1_list.py',
 'solution3_recursion_lru_cache.py',
 'solution3_recursion.py']
```

你会看到`re.match()`函数接受两个参数——一个模式和一个要匹配的字符串。`partial()`函数允许我*部分应用*该函数，结果是一个新函数。例如，`operator.add()`函数期望两个值并返回它们的和：

```
>>> import operator
>>> operator.add(1, 2)
3
```

我可以创建一个将`1`加到任何值的函数，像这样：

```
>>> from functools import partial
>>> succ = partial(op.add, 1)
```

`succ()`函数需要一个参数，并将返回后继值：

```
>>> succ(3)
4
>>> succ(succ(3))
5
```

同样，我可以创建一个函数`f()`，它部分应用`re.match()`函数，固定其第一个参数为一个正则表达式模式：

```
>>> f = partial(re.match, r'solution.*\.py')
```

`f()`函数正在等待一个字符串来应用匹配：

```
>>> type(f('solution1.py'))
<class 're.Match'>
>>> type(f('fib.py'))
<class 'NoneType'>
```

如果你不带参数调用它，你会得到一个异常：

```
>>> f()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: match() missing 1 required positional argument: 'string'
```

我可以将`lambda`替换为部分应用的函数作为`filter()`的第一个参数：

```
>>> pprint(list(filter(f, files)))
['solution3_recursion_memoize_decorator.py',
 'solution2_generator_for_loop.py',
 'solution2_generator_islice.py',
 'solution3_recursion_memoize.py',
 'solution2_generator.py',
 'solution1_list.py',
 'solution3_recursion_lru_cache.py',
 'solution3_recursion.py']
```

我的编程风格很大程度上依赖于纯粹的函数式编程思想。我发现这种风格就像玩乐高积木——小而定义良好且经过测试的函数可以组合成运行良好的更大程序。

# 进一步探索

编程有许多不同的风格，如过程式、函数式、面向对象等等。即使在像 Python 这样的面向对象语言中，我也可以使用非常不同的方法来编写代码。第一个解决方案可以被认为是一种*动态规划*方法，因为你试图通过先解决较小的问题来解决更大的问题。如果你觉得递归函数有趣，汉诺塔问题是另一个经典的练习。像 Haskell 这样的纯函数式语言大多避免使用`for`循环等结构，而严重依赖递归和高阶函数。口语和编程语言都塑造了我们的思维方式，我鼓励你尝试用你知道的其他语言来解决这个问题，看看你可能会写出怎样不同的解决方案。

# 复习

本章要点：

*   在`get_args()`函数内部，你可以对参数执行手动验证，并使用`parser.error()`函数手动生成`argparse`错误。

*   你可以通过推入和弹出元素将列表用作栈。

*   在函数中使用`yield`会将其转换为生成器。当函数产出一个值时，该值被返回，并且函数的状态被保留，直到请求下一个值。生成器可用于创建潜在的无限值流。

*   递归函数调用自身，递归可能导致严重的性能问题。一个解决方案是使用记忆化来缓存值并避免重新计算。

*   高阶函数是将其他函数作为参数的函数。

*   Python 的函数装饰器将高阶函数应用于其他函数。

*   基准测试是确定最佳性能算法的重要技术。`hyperfine`和`bench`工具允许你在多次迭代中比较命令的运行时间。

*   `random`模块提供了许多用于伪随机选择值的函数。

^(1) 正如传奇人物大卫·圣·哈宾斯和奈杰尔·塔夫内尔所观察到的，“愚蠢和聪明之间只有如此细微的界限。”

# 第 5 章. 计算 GC 含量：解析 FASTA 和分析序列

在第 1 章中，你统计了 DNA 字符串中的所有碱基。在这个练习中，你需要统计序列中的*G*和*C*的数量，并除以序列的长度，以确定 GC 含量，如[Rosalind GC 页面](https://oreil.ly/gv8V7)所述。GC 含量在多个方面具有信息性。在分子生物学中，较高的 GC 含量水平表示相对较高的熔解温度，并且编码蛋白质的 DNA 序列往往出现在富含 GC 的区域。解决这个问题的方法有很多，它们都始于使用 Biopython 解析 FASTA 文件，这是生物信息学中的一个关键文件格式。我将向你展示如何使用`Bio.SeqIO`模块来遍历文件中的序列，以识别具有最高 GC 含量的序列。

你将学到：

*   如何使用`Bio.SeqIO`解析 FASTA 格式

*   如何读取`STDIN`（发音为*standard in*）

*   使用列表推导式、`filter()`和`map()`表达`for`循环概念的几种方式

*   如何解决解析大文件时的运行时挑战，例如内存分配

*   关于`sorted()`函数的更多信息

*   如何在格式字符串中包含格式化指令

*   如何使用`sum()`函数对数字列表求和

*   如何使用正则表达式统计字符串中模式的出现次数

# 开始

这个程序的所有代码和测试都在*05_gc*目录中。虽然我想将这个程序命名为`gc.py`，但事实证明这与一个非常重要的 Python 模块[`gc.py`](https://oreil.ly/7eNBw)冲突，该模块用于垃圾收集，例如释放内存。因此，我将使用`cgc.py`来表示*计算 GC*。



如果我将我的程序命名为 `gc.py`，我的代码会*遮蔽*内置的 `gc` 模块，使其无法使用。同样，我可以创建名为 `len` 或 `dict` 的变量和函数，这会遮蔽那些内置函数。这会导致许多问题，因此最好避免使用这些名称。像 `pylint` 和 `flake8` 这样的程序可以发现这类问题。

首先，复制第一个解决方案并查看其用法：

```
$ cp solution1_list.py cgc.py
$ ./cgc.py -h
usage: cgc.py [-h] [FILE] 

Compute GC content

positional arguments:
  FILE        Input sequence file (default: <_io.TextIOWrapper 
              name='<stdin>' mode='r' encoding='utf-8'>)

optional arguments:
  -h, --help  show this help message and exit
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO1-1)

注意，位置参数 `[FILE]` 用方括号括起来，表示它是可选的。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO1-2)

这是一个相当难看的消息，它试图解释默认输入是 `STDIN`。

正如第 2 章所述，该程序期望一个文件作为输入，并会拒绝无效或不可读的文件。为了说明第二点，使用 `touch` 创建一个空文件，然后使用 `chmod`（更改模式）将权限设置为 `000`（关闭所有读/写/执行位）：

```
$ touch cant-touch-this
$ chmod 000 cant-touch-this
```

请注意，错误消息明确告诉我缺少读取文件的权限：

```
$ ./cgc.py cant-touch-this
usage: cgc.py [-h] [FILE]
cgc.py: error: argument FILE: can't open 'cant-touch-this': [Errno 13]
Permission denied: 'cant-touch-this'
```

现在使用有效输入运行程序，并观察程序打印出具有最高 GC 百分比的记录 ID：

```
$ ./cgc.py tests/inputs/1.fa
Rosalind_0808 60.919540
```

该程序也可以从 `STDIN` 读取。仅仅因为我觉得这很有趣，我将向你展示如何在 `bash` shell 中使用管道操作符 (`|`) 将一个程序的 `STDOUT` 路由到另一个程序的 `STDIN`。例如，`cat` 程序会将文件内容打印到 `STDOUT`：

```
$ cat tests/inputs/1.fa
>Rosalind_6404
CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGCCTTCCC
TCCCACTAATAATTCTGAGG
>Rosalind_5959
CCATCGGTAGCGCATCCTTAGTCCAATTAAGTCCCTATCCAGGCGCTCCGCCGAAGGTCT
ATATCCATTTGTCAGCAGACACGC
>Rosalind_0808
CCACCCTCGTGGTATGGCTAGGCATTCAGGAACCGGAGAACGCTTCAGACCAGCCCGGAC
TGGGAACCTGCGGGCAGTAGGTGGAAT
```

使用管道，我可以将其输入到我的程序中：

```
$ cat tests/inputs/1.fa | ./cgc.py
Rosalind_0808 60.919540
```

我也可以使用 `<` 操作符从文件重定向输入：

```
$ ./cgc.py < tests/inputs/1.fa
Rosalind_0808 60.919540
```

要开始，请删除此程序并重新开始：

```
$ new.py -fp 'Compute GC content' cgc.py
Done, see new script "cgc.py".
```

以下展示了如何修改程序的第一部分以接受一个有效的、可读文件作为单个位置参数：

```
import argparse
import sys
from typing import NamedTuple, TextIO, List, Tuple
from Bio import SeqIO

class Args(NamedTuple):
    """ Command-line arguments """
    file: TextIO 

def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Compute GC content',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        metavar='FILE',
                        type=argparse.FileType('rt'), 
                        nargs='?',
                        default=sys.stdin,
                        help='Input sequence file')

    args = parser.parse_args()

    return Args(args.file)
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO2-1)

`Args` 类的唯一属性是一个文件句柄。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO2-2)

创建一个位置文件参数，如果提供，必须是一个可读的文本文件。

将位置参数设为可选是罕见的，但在这种情况下，我想要么处理单个文件输入，要么从 `STDIN` 读取。为此，我使用 `nargs='?'` 来表示该参数应接受零个或一个参数（参见“打开输出文件”中的表 2-2），并设置 `default=sys.stdin`。在第 2 章中，我提到 `sys.stdout` 是一个始终打开用于写入的文件句柄。类似地，`sys.stdin` 是一个始终打开的文件句柄，你可以从中读取 `STDIN`。这就是让你的程序能够从文件或 `STDIN` 读取所需的所有代码，我认为这相当简洁整洁。

修改你的 `main()` 以打印文件名：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

验证它是否有效：

```
$ ./cgc.py tests/inputs/1.fa
tests/inputs/1.fa
```

运行 `pytest` 查看你的进展。你应该通过前三个测试，第四个测试失败：

```
$ pytest -xv
============================ test session starts ============================
....

tests/cgc_test.py::test_exists PASSED                                 [ 20%]
tests/cgc_test.py::test_usage PASSED                                  [ 40%]
tests/cgc_test.py::test_bad_input PASSED                              [ 60%]
tests/cgc_test.py::test_good_input1 FAILED                            [ 80%]

================================= FAILURES ==================================
_____________________________ test_good_input1 ______________________________

    def test_good_input1():
        """ Works on good input """

        rv, out = getstatusoutput(f'{RUN} {SAMPLE1}') 
        assert rv == 0
>       assert out == 'Rosalind_0808 60.919540' 
E       AssertionError: assert './tests/inputs/1.fa' == 'Rosalind_0808 60.919540'
E         - Rosalind_0808 60.919540 
E         + ./tests/inputs/1.fa 

tests/cgc_test.py:48: AssertionError
========================== short test summary info ==========================
FAILED tests/cgc_test.py::test_good_input1 - AssertionError: assert './tes...
!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!
======================== 1 failed, 3 passed in 0.34s ========================
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO3-1)

测试正在使用第一个输入文件运行程序。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO3-2)

输出预期是给定的字符串。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO3-3)

这是预期的字符串。

![4](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO3-4)

这是打印出的字符串。

到目前为止，你已经创建了一个语法正确、结构良好且文档齐全的程序，它验证文件输入，所有这些都只需做相对较少的工作。接下来，你需要弄清楚如何找到具有最高 GC 含量的序列。

## 使用 Biopython 解析 FASTA

来自传入文件或 `STDIN` 的数据应该是 FASTA 格式的序列数据，这是表示生物序列的常用方式。让我们查看第一个文件以了解其格式：




# 解析 FASTA 文件并分析序列

```
$ cat tests/inputs/1.fa
>Rosalind_6404 
CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGCCTTCCC 
TCCCACTAATAATTCTGAGG
>Rosalind_5959
CCATCGGTAGCGCATCCTTAGTCCAATTAAGTCCCTATCCAGGCGCTCCGCCGAAGGTCT
ATATCCATTTGTCAGCAGACACGC
>Rosalind_0808
CCACCCTCGTGGTATGGCTAGGCATTCAGGAACCGGAGAACGCTTCAGACCAGCCCGGAC
TGGGAACCTGCGGGCAGTAGGTGGAAT
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO4-1)

FASTA 记录以行首的 `>` 开头。序列 ID 是其后直到第一个空格的所有文本。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO4-2)

序列可以是任意长度，可以跨越多行，也可以放在单行上。

FASTA 文件的头部信息可能会变得非常复杂。我建议你从美国国家生物技术信息中心（NCBI）下载真实的序列，或者查看 `17_synth/tests/inputs` 目录中的文件以获取更多示例。

虽然手动解析这个文件会很有趣（对于某些人来说），但我将直接使用 Biopython 的 `Bio.SeqIO` 模块：

```
>>> from Bio import SeqIO
>>> recs = SeqIO.parse('tests/inputs/1.fa', 'fasta') 
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO5-1)

第一个参数是输入文件的名称。由于此函数可以解析多种不同的记录格式，第二个参数是数据的格式。

我可以像往常一样使用 `type()` 来检查 `recs` 的类型：

```
>>> type(recs)
<class 'Bio.SeqIO.FastaIO.FastaIterator'>
```

我已经展示过几次迭代器了，甚至在第 4 章中创建了一个。在那个练习中，我使用了 `next()` 函数从斐波那契数列生成器中检索下一个值。我将在这里做同样的事情来检索第一条记录并检查其类型：

```
>>> rec = next(recs)
>>> type(rec)
<class 'Bio.SeqRecord.SeqRecord'>
```

要了解更多关于序列记录的信息，我强烈建议你阅读 [`SeqRecord` 文档](https://biopython.org/wiki/SeqRecord)，除了 REPL 中的文档（你可以使用 `help(rec)` 查看）。FASTA 记录中的数据必须被*解析*，这意味着从其语法和结构中辨别数据的含义。如果你在 REPL 中查看 `rec`，你会看到类似字典的东西。此输出与 `repr(seq)` 的输出相同，后者用于“返回对象的规范字符串表示”：

```
SeqRecord(
  seq=Seq('CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGC...AGG'), 
  id='Rosalind_6404', 
  name='Rosalind_6404', 
  description='Rosalind_6404',
  dbxrefs=[])
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO6-1)

序列的多行被连接成一个由 `Seq` 对象表示的单一序列。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO6-2)

FASTA 记录的 `ID` 是头部中从 `>` *之后*开始直到第一个空格的所有字符。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO6-3)

`SeqRecord` 对象旨在处理包含更多字段的数据，例如 `name`、`description` 和数据库交叉引用（`dbxrefs`）。由于这些字段在 FASTA 记录中不存在，因此 `name` 和 `description` 字段被复制为 ID，而 `dbxrefs` 的值是空列表。

如果你打印序列，这些信息将被*字符串化*，因此更容易阅读。此输出与 `str(rec)` 的输出相同，后者旨在提供对象的有用字符串表示：

```
>>> print(rec)
ID: Rosalind_6404
Name: Rosalind_6404
Description: Rosalind_6404
Number of features: 0
Seq('CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGC...AGG')
```

对于这个程序来说，最显著的特征是记录的序列。你可能期望这是一个 `str`，但它实际上是另一个对象：

```
>>> type(rec.seq)
<class 'Bio.Seq.Seq'>
```

使用 `help(rec.seq)` 查看 `Seq` 对象提供了哪些属性和方法。我只想要 DNA 序列本身，这可以通过使用 `str()` 函数将序列强制转换为字符串来获得：

```
>>> str(rec.seq)
'CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGCCTT...AGG'
```

请注意，这与我在第 3 章最后一个解决方案中用于创建反向互补序列的类相同。我可以在这里这样使用它：

```
>>> rec.seq.reverse_complement()
Seq('CCTCAGAATTATTAGTGGGAGGGAAGGCCGGAAGCCTCAGAGAAACGGTTCTGG...AGG')
```

`Seq` 对象还有许多其他有用的方法，我鼓励你探索文档，因为这些可以为你节省大量时间。^(1) 此时，你可能觉得你有足够的信息来完成挑战。你需要遍历所有序列，确定碱基中*G*或*C*的百分比，并返回具有最大值的记录的 ID 和 GC 含量。我建议你自己编写一个解决方案。如果需要更多帮助，我将展示一种方法，然后在解决方案中介绍几种变体。

## 使用 for 循环遍历序列

到目前为止，我已经展示了 `SeqIO.parse()` 接受文件名作为第一个参数，但 `args.file` 参数将是一个打开的文件句柄。幸运的是，该函数也接受这个：

```
>>> from Bio import SeqIO
>>> recs = SeqIO.parse(open('./tests/inputs/1.fa'), 'fasta')
```

我可以使用 `for` 循环遍历每条记录，打印 ID 和每个序列的前 10 个碱基：

```
>>> for rec in recs:
...     print(rec.id, rec.seq[:10])
...
Rosalind_6404 CCTGCGGAAG
Rosalind_5959 CCATCGGTAG
Rosalind_0808 CCACCCTCGT
```

花点时间再次运行这些行，注意不会打印任何内容：

```
>>> for rec in recs:
...     print(rec.id, rec.seq[:10])
...
```

之前我展示了 `recs` 是一个 `Bio.SeqIO.FastaIO.FastaIterator`，并且像所有迭代器一样，它将产生值直到耗尽。如果你想再次遍历记录，你需要使用 `SeqIO.parse()` 函数重新创建 `recs` 对象。

目前，假设序列是这个：

```
>>> seq = 'CCACCCTCGTGGTATGGCT'
```

我需要找出该字符串中出现了多少个 *C* 和 *G*。我可以使用另一个 `for` 循环遍历序列的每个碱基，并在碱基是 *G* 或 *C* 时增加计数器：

```
gc = 0 
for base in seq: 
    if base in ('G', 'C'): 
        gc += 1 
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO7-1)

初始化一个变量用于计数 *G/C* 碱基。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO7-2)

遍历序列中的每个碱基（字符）。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO7-3)

检查碱基是否在包含 `G` 或 `C` 的元组中。

![4](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO7-4)

增加 GC 计数器。

要找到 GC 含量的百分比，将 GC 计数除以序列的长度：

```
>>> gc
12
>>> len(seq)
19
>>> gc / len(seq)
0.631578947368421
```




程序的输出应为具有最高`GC`计数的序列 ID、一个空格，以及截断到六位有效数字的 GC 含量。格式化数字最简单的方法是深入了解`str.format()`。`help`文档内容不多，因此我建议你阅读[PEP 3101](https://oreil.ly/OIpEq)关于高级字符串格式化的部分。

在第 1 章中，我展示了如何使用`{}`作为占位符，通过`str.format()`或 f-string 来插值变量。我可以在花括号内的冒号（`:`）后添加格式化指令。其语法类似于类 C 语言中`printf()`函数的用法，因此`{:0.6f}`表示一个保留六位小数的浮点数：

```
>>> '{:0.6f}'.format(gc * 100 / len(seq))
'63.157895'
```

或者，直接在 f-string 中执行代码：

```
>>> f'{gc * 100 / len(seq):0.06f}'
'63.157895'
```

要找出具有最大`GC`计数的序列，你有几个选择，我将在解决方案中演示这两种方法：

*   创建一个包含所有 ID 及其 GC 含量的列表（元组列表很适合）。按 GC 含量排序列表并取最大值。

*   跟踪最大值的 ID 和 GC 含量。当发现新的最大值时覆盖它。

我认为这些信息足以让你完成解决方案。你能做到的。恐惧是心灵的杀手。坚持下去，直到通过*所有*测试，包括代码检查和类型检查。你的测试输出应类似于这样：

```
$ make test
python3 -m pytest -xv --disable-pytest-warnings --flake8 --pylint
--pylint-rcfile=../pylintrc --mypy cgc.py tests/cgc_test.py
=========================== test session starts ===========================
...
collected 10 items

cgc.py::FLAKE8 SKIPPED                                              [  9%]
cgc.py::mypy PASSED                                                 [ 18%]
tests/cgc_test.py::FLAKE8 SKIPPED                                   [ 27%]
tests/cgc_test.py::mypy PASSED                                      [ 36%]
tests/cgc_test.py::test_exists PASSED                               [ 45%]
tests/cgc_test.py::test_usage PASSED                                [ 54%]
tests/cgc_test.py::test_bad_input PASSED                            [ 63%]
tests/cgc_test.py::test_good_input1 PASSED                          [ 72%]
tests/cgc_test.py::test_good_input2 PASSED                          [ 81%]
tests/cgc_test.py::test_stdin PASSED                                [ 90%]
::mypy PASSED                                                       [100%]
================================== mypy ===================================

Success: no issues found in 2 source files
====================== 9 passed, 2 skipped in 1.67s =======================
```

# 解决方案

和之前一样，所有解决方案共享相同的`get_args()`，因此只展示不同的部分。

## 解决方案 1：使用列表

让我们看看我的第一个解决方案。我总是尝试从最明显、最简单的方法开始，你会发现这通常是最冗长的。一旦你理解了逻辑，我希望你能掌握更强大、更简洁的方式来表达相同的想法。对于这个第一个解决方案，请确保也从`typing`模块导入`List`和`Tuple`：

```
def main() -> None:
    args = get_args()
    seqs: List[Tuple[float, str]] = [] 

    for rec in SeqIO.parse(args.file, 'fasta'): 
        gc = 0 
        for base in rec.seq.upper(): 
            if base in ('C', 'G'): 
                gc += 1 
        pct = (gc * 100) / len(rec.seq) 
        seqs.append((pct, rec.id)) 

    high = max(seqs) 
    print(f'{high[1]} {high[0]:0.6f}') 
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-1)

初始化一个空列表，用于存储以元组形式表示的 GC 含量和序列 ID。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-2)

遍历输入文件中的每条记录。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-3)

初始化一个 GC 计数器。

![4](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-4)

遍历每个序列，将其转换为大写以防止可能的混合大小写输入。

![5](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-5)

检查碱基是否为*C*或*G*。

![6](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-6)

增加 GC 计数器。

![7](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-7)

计算 GC 含量。

![8](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-8)

添加一个包含 GC 含量和序列 ID 的新元组。

![9](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-9)

获取最大值。

![10](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO8-10)

打印最大值的序列 ID 和 GC 含量。

`seqs`变量上的类型注解`List[Tuple[float, str]]`不仅提供了一种使用`mypy`等工具进行程序化代码检查的方法，还增加了一层文档说明。这段代码的读者不必跳到前面去查看将添加到列表中的数据类型，因为它已经通过类型明确描述了。

在这个解决方案中，我决定创建一个包含所有 ID 和 GC 百分比的列表，主要是为了向你展示如何创建元组列表。然后我想指出 Python 排序的几个神奇特性。让我们从`sorted()`函数开始，它对字符串的操作正如你所想：

```
>>> sorted(['McClintock', 'Curie', 'Doudna', 'Charpentier'])
['Charpentier', 'Curie', 'Doudna', 'McClintock']
```

当所有值都是数字时，它们将按数值排序，所以这对我很有利：

```
>>> sorted([2, 10, 1])
[1, 2, 10]
```

请注意，相同的值*作为字符串*将按字典顺序排序：

```
>>> sorted(['2', '10', '1'])
['1', '10', '2']
```

现在考虑一个元组列表，其中第一个元素是`float`，第二个元素是`str`。`sorted()`将如何处理？它会首先按第一个元素*数值*排序所有数据，然后按第二个元素*字典顺序*排序：

```
>>> sorted([(0.2, 'foo'), (.01, 'baz'), (.01, 'bar')])
[(0.01, 'bar'), (0.01, 'baz'), (0.2, 'foo')]
```

将`seqs`构建为`List[Tuple[float, str]]`利用了`sorted()`的这种内置行为，使我能够快速按 GC 含量对序列排序并选择最高值：

```
>>> high = sorted(seqs)[-1]
```

这与找到最高值相同，而`max()`函数可以更轻松地完成：

```
>>> high = max(seqs)
```

`high`是一个元组，其中第一个位置是序列 ID，第零个位置是需要格式化的 GC 含量：

```
print(f'{high[1]} {high[0]:0.6f}')
```

## 解决方案 2：类型注解和单元测试

隐藏在`for`循环内部的是一个计算 GC 含量的核心代码，需要将其提取到一个带有测试的函数中。遵循测试驱动开发（TDD）的理念，我将首先定义一个`find_gc()`函数：

```
def find_gc(seq: str) -> float: 
    """ 计算 GC 含量 """

    return 0\. 
```




![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO9-1)

该函数接受一个 `str` 并返回一个 `float`。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO9-2)

目前，我返回 `0`。注意末尾的 `.` 告诉 Python 这是一个 `float`。这是 `0.0` 的简写。

接下来，我将定义一个用作单元测试的函数。由于我使用 `pytest`，该函数的名称必须以 `test_` 开头。因为我正在测试 `find_gc()` 函数，所以我会将函数命名为 `test_find_gc`。我将使用一系列 `assert` 语句来测试函数对于给定输入是否返回预期结果。请注意这个测试函数如何同时充当正式测试和额外的文档，因为读者可以看到输入和输出：

```
def test_find_gc():
    """ Test find_gc """

    assert find_gc('') == 0\. 
    assert find_gc('C') == 100\. 
    assert find_gc('G') == 100\. 
    assert find_gc('CGCCG') == 100\. 
    assert find_gc('ATTAA') == 0.
    assert find_gc('ACGT') == 50.
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO10-1)

如果一个函数接受 `str`，我总是从用空字符串测试开始，以确保它返回有用的结果。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO10-2)

单个 `C` 应该是 100% GC。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO10-3)

单个 `G` 也一样。

![4](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO10-4)

其他各种测试，以不同百分比混合碱基。

几乎不可能详尽检查函数的每一个可能输入，因此我经常依赖抽查。请注意，[`hypothesis` 模块](https://hypothesis.readthedocs.io/en/latest)可以生成随机值进行测试。可以推测，`find_gc()` 函数足够简单，这些测试就足够了。我编写函数的目标是让它们尽可能简单，但不能过于简单。正如 Tony Hoare 所说：“编写代码有两种方式：编写简单到显然没有错误的代码，或者编写复杂到没有明显错误的代码。”

`find_gc()` 和 `test_find_gc()` 函数位于 `cgc.py` 程序中，而不是在 *tests/cgc_test.py* 模块中。要执行单元测试，我运行 `pytest` 对源代码进行测试，*期望测试失败*：

```
$ pytest -v cgc.py
============================ test session starts ============================
...

cgc.py::test_find_gc FAILED                                           [100%] 

================================= FAILURES ==================================
__________________________________ test_gc __________________________________

    def test_find_gc():
        """ Test find_gc """

        assert find_gc('') == 0\. 
>       assert find_gc('C') == 100\. 
E       assert 0 == 100.0
E         +0
E         -100.0

cgc.py:74: AssertionError
========================== short test summary info ==========================
FAILED cgc.py::test_gc - assert 0 == 100.0
============================= 1 failed in 0.32s =============================
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO11-1)

单元测试如预期般失败。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO11-2)

第一个测试通过，因为它期望的是 `0`。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO11-3)

这个测试失败，因为它应该返回 `100`。

现在我建立了一个基准，可以在此基础上继续。我知道我的代码未能满足使用测试正式定义的一些期望。为了解决这个问题，我将所有相关代码从 `main()` 移入该函数：

```
def find_gc(seq: str) -> float:
    """ Calculate GC content """

    if not seq: 
        return 0 

    gc = 0 
    for base in seq.upper():
        if base in ('C', 'G'):
            gc += 1

    return (gc * 100) / len(seq)
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO12-1)

这可以防止在序列为空字符串时尝试除以 0。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO12-2)

如果没有序列，GC 含量为 0。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO12-3)

这与之前的代码相同。

然后我再次运行 `pytest` 以检查函数是否正常工作：

```
$ pytest -v cgc.py
============================ test session starts ============================
...

cgc.py::test_gc PASSED                                                [100%]

============================= 1 passed in 0.30s =============================
```

这就是 TDD：

*   定义要测试的函数。

*   编写测试。

*   确保函数测试失败。

*   使函数正常工作。

*   确保函数通过测试（并且你之前的所有测试仍然通过）。

如果我以后遇到触发代码错误的序列，我会修复代码并将其作为更多测试添加。我不应该担心像 `find_gc()` 函数接收 `None` 或整数列表这样的奇怪情况，*因为我使用了类型注解*。测试很有用。类型注解很有用。结合测试和类型可以产生更容易验证和理解的代码。

我想为此解决方案添加另一个补充：一个自定义类型，用于记录保存 GC 含量和序列 ID 的元组。我将其称为 `MySeq`，只是为了避免与 `Bio.Seq` 类混淆。我在 `Args` 定义下方添加此内容：

```
class MySeq(NamedTuple):
    """ Sequence """
    gc: float 
    name: str 
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO13-1)

GC 含量是一个百分比。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO13-2)

我更愿意使用字段名 `id`，但这与 Python 内置的 `id()` *身份*函数冲突。

以下是将其纳入代码的方式：

```
def main() -> None:
    args = get_args()
    seqs: List[MySeq] = [] 

    for rec in SeqIO.parse(args.file, 'fasta'):
        seqs.append(MySeq(find_gc(rec.seq), rec.id)) 

    high = sorted(seqs)[-1] 
    print(f'{high.name} {high.gc:0.6f}') 
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO14-1)

使用 `MySeq` 作为类型注解。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO14-2)

使用 `find_gc()` 函数的返回值和记录 ID 创建 `MySeq`。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO14-3)

这仍然有效，因为 `MySeq` 是一个元组。

![4](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO14-4)

使用字段访问而不是元组的索引位置。




这个版本的程序可以说更易于阅读。你可以并且应该根据需要创建任意多的自定义类型，以便更好地记录和测试你的代码。

## 解决方案 3：使用一个持续更新的最大值变量

之前的解决方案效果不错，但它有点冗长，并且不必要地跟踪了*所有*序列，而我只关心最大值。考虑到测试输入很小，这永远不会成为问题，但生物信息学总是关于扩展规模。试图存储所有序列的解决方案最终会崩溃。想象一下处理 100 万条序列，或者 10 亿条，或者 1000 亿条。最终，我会耗尽内存。

这是一个可以扩展到任意数量序列的解决方案，因为它只分配一个元组来记住最高值：

```python
def main():
    args = get_args()
    high = MySeq(0., '') 

    for rec in SeqIO.parse(args.file, 'fasta'):
        pct = find_gc(rec.seq) 
        if pct > high.gc: 
            high = MySeq(pct, rec.id) 

    print(f'{high.name} {high.gc:0.6f}') 
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO15-1)

初始化一个变量来记住最高值。类型注解是多余的，因为 `mypy` 会期望这个变量永远保持这种类型。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO15-2)

计算 GC 含量。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO15-3)

查看 GC 百分比是否大于最高值。

![4](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO15-4)

如果是，则使用此 GC 百分比和序列 ID 覆盖最高值。

![5](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO15-5)

打印最高值。

对于这个解决方案，我还采用了略有不同的方法来计算 `GC` 含量：

```python
def find_gc(seq: str) -> float:
    """ Calculate GC content """

    return (seq.upper().count('C') + 
            seq.upper().count('G')) * 100 / len(seq) if seq else 0 
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO16-1)

使用 `str.count()` 方法查找序列中的 `C` 和 `G`。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO16-2)

由于序列状态有两种条件——空字符串或非空字符串——我更喜欢使用 `if` 表达式编写单个 `return`。

我将对上一个解决方案和这个解决方案进行基准测试。首先，我需要生成一个包含大量序列的输入文件，比如 1 万条。在 *05_gc* 目录中，你会找到一个 `genseq.py` 文件，类似于我在 *02_rna* 目录中使用的那个。这个文件生成一个 FASTA 文件：

```
$ ./genseq.py -h
usage: genseq.py [-h] [-l int] [-n int] [-s sigma] [-o FILE]

Generate long sequence

optional arguments:
  -h, --help            show this help message and exit
  -l int, --len int     Average sequence length (default: 500)
  -n int, --num int     Number of sequences (default: 1000)
  -s sigma, --sigma sigma
                        Sigma/STD (default: 0.1)
  -o FILE, --outfile FILE
                        Output file (default: seqs.fa)
```

以下是我将如何生成输入文件：

```
$ ./genseq.py -n 10000 -o 10K.fa
Wrote 10,000 sequences of avg length 500 to "10K.fa".
```

我可以使用 `hyperfine` 来比较这两个实现：

```
$ hyperfine -L prg ./solution2_unit_test.py,./solution3_max_var.py '{prg} 10K.fa'
Benchmark #1: ./solution2_unit_test.py 10K.fa
  Time (mean ± σ):      1.546 s ±  0.035 s    [User: 2.117 s, System: 0.147 s]
  Range (min … max):    1.511 s …  1.625 s    10 runs

Benchmark #2: ./solution3_max_var.py 10K.fa
  Time (mean ± σ):     368.7 ms ±   3.0 ms    [User: 957.7 ms, System: 137.1 ms]
  Range (min … max):   364.9 ms … 374.7 ms    10 runs

Summary
  './solution3_max_var.py 10K.fa' ran
    4.19 ± 0.10 times faster than './solution2_unit_test.py 10K.fa'
```

看起来第三个解决方案在处理 1 万条序列时比第二个快大约四倍。你可以尝试生成更多、更长的序列来进行自己的基准测试。我建议你创建一个至少包含一百万条序列的文件，并将你的第一个解决方案与此版本进行比较。

## 解决方案 4：使用带守卫的列表推导式

图 5-1 展示了另一种查找序列中所有 *C* 和 *G* 的方法，即使用列表推导式和第一个解决方案中的 `if` 比较，这被称为*守卫*。

![mpfb 0501](img/mpfb_0501.png)

###### 图 5-1。带守卫的列表推导式将只选择那些对 `if` 表达式返回真值的元素

列表推导式只生成通过守卫的元素，该守卫检查 `base` 是否在字符串 `'CG'` 中：

```python
>>> gc = [base for base in 'CCACCCTCGTGGTATGGCT' if base in 'CG']
>>> gc
['C', 'C', 'C', 'C', 'C', 'C', 'G', 'G', 'G', 'G', 'G', 'C']
```

由于结果是一个新列表，我可以使用 `len()` 函数来查找存在多少个 `C` 和 `G`：

```python
>>> len(gc)
12
```

我可以将这个想法融入到 `find_gc()` 函数中：

```python
def find_gc(seq: str) -> float:
    """ Calculate GC content """

    if not seq:
        return 0

    gc = len([base for base in seq.upper() if base in 'CG']) 
    return (gc * 100) / len(seq)
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO17-1)

另一种计算 *C* 和 *G* 的方法是使用带守卫的列表推导式来选择它们。

## 解决方案 5：使用 filter() 函数

带守卫的列表推导式的思想可以用高阶函数 `filter()` 来表达。本章前面我使用了 `map()` 函数将 `int()` 函数应用于列表的所有元素，以生成一个新的整数列表。`filter()` 函数的工作方式类似，接受一个函数作为第一个参数，一个可迭代对象作为第二个参数。然而，它的不同之处在于，只有当函数应用于元素时返回真值的元素才会被返回。由于这是一个惰性函数，我需要在 REPL 中用 `list()` 进行强制转换：

```python
>>> list(filter(lambda base: base in 'CG', 'CCACCCTCGTGGTATGGCT'))
['C', 'C', 'C', 'C', 'C', 'C', 'G', 'G', 'G', 'G', 'G', 'C']
```

所以，这是表达上一个解决方案中相同思想的另一种方式：

```python
def find_gc(seq: str) -> float:
    """ Calculate GC content """

    if not seq:
        return 0

    gc = len(list(filter(lambda base: base in 'CG', seq.upper()))) 
    return (gc * 100) / len(seq)
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO18-1)

使用 `filter()` 只选择匹配 *C* 或 *G* 的碱基。

## 解决方案 6：使用 map() 函数并对布尔值求和

`map()` 函数是我的最爱之一，所以我想展示另一种使用它的方法。我可以使用 `map()` 将每个碱基转换为：如果是 *C* 或 *G* 则为 `1`，否则为 `0`：

```python
>>> seq = 'CCACCCTCGTGGTATGGCT'
>>> list(map(lambda base: 1 if base in 'CG' else 0, seq))
[1, 1, 0, 1, 1, 1, 0, 1, 1, 0, 1, 1, 0, 0, 0, 1, 1, 1, 0]
```

然后计算 *C* 和 *G* 的数量就变成了对这个列表求和的问题，我可以使用 `sum()` 函数来完成：

```python
>>> sum(map(lambda base: 1 if base in 'CG' else 0, seq))
12
```

我可以缩短我的 `map()` 以返回比较的结果（这是一个 `bool`，但也是一个 `int`），然后对结果求和：



```
>>> sum(map(lambda base: base in 'CG', seq))
12
```

以下是我如何融入这个想法：

```
def find_gc(seq: str) -> float:
    """ 计算 GC 含量 """

    if not seq:
        return 0

    gc = sum(map(lambda base: base in 'CG', seq.upper())) 
    return (gc * 100) / len(seq)
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO19-1)

根据序列与碱基 *C* 或 *G* 的比较，将其转换为布尔值，然后对 `True` 值求和以获得计数。

## 解决方案 7：使用正则表达式查找模式

到目前为止，我已经向你展示了多种手动迭代字符串中字符序列以挑选出匹配 `C` 或 `G` 的字符的方法。这就是模式匹配，而这正是正则表达式所做的。你需要付出的代价是学习另一种领域特定语言（DSL），但这非常值得，因为正则表达式在 Python 之外被广泛使用。首先导入 `re` 模块：

```
>>> import re
```

你应该阅读 `help(re)`，因为这是一个非常有用的模块。我想使用 `re.findall()` 函数来查找字符串中模式的所有出现。我可以通过使用方括号括起任何我想包含的字符来为正则表达式引擎创建一个*字符类*模式。类 `[GC]` 表示*匹配 G 或 C*：

```
>>> re.findall('[GC]', 'CCACCCTCGTGGTATGGCT')
['C', 'C', 'C', 'C', 'C', 'C', 'G', 'G', 'G', 'G', 'G', 'C']
```

像之前一样，我可以使用 `len()` 函数来找出有多少个 `C` 和 `G`。以下代码展示了我如何将其融入我的函数。请注意，我使用 `if` 表达式在序列为空字符串时返回 `0`，这样我就可以避免在 `len(seq)` 为 `0` 时进行除法运算：

```
def find_gc(seq: str) -> float:
    """ 计算 GC 含量 """

    return len(re.findall('[GC]', seq.upper()) * 100) / len(seq) if seq else 0
```

请注意，重要的是要更改从 `main()` 调用此函数的方式，通过使用 `str()` 显式地将 `rec.seq` 值（这是一个 `Seq` 对象）强制转换为字符串：

```
def main() -> None:
    args = get_args()
    high = MySeq(0., '')

    for rec in SeqIO.parse(args.file, 'fasta'):
        pct = find_gc(str(rec.seq)) 
        if pct > high.gc:
            high = MySeq(pct, rec.id)

    print(f'{high.name} {high.gc:0.6f}')
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO20-1)

将序列强制转换为字符串值，否则 `Seq` 对象将被传递。

## 解决方案 8：一个更复杂的 find_gc() 函数

在这个最终解决方案中，我将几乎所有的代码从 `main()` 移动到 `find_gc()` 函数中。我希望该函数接受一个 `SeqRecord` 对象而不是序列字符串，并且我希望它返回 `MySeq` 元组。

首先，我将更改测试：

```
def test_find_gc() -> None:
    """ 测试 find_gc """

    assert find_gc(SeqRecord(Seq(''), id='123')) == (0.0, '123')
    assert find_gc(SeqRecord(Seq('C'), id='ABC')) == (100.0, 'ABC')
    assert find_gc(SeqRecord(Seq('G'), id='XYZ')) == (100.0, 'XYZ')
    assert find_gc(SeqRecord(Seq('ACTG'), id='ABC')) == (50.0, 'ABC')
    assert find_gc(SeqRecord(Seq('GGCC'), id='XYZ')) == (100.0, 'XYZ')
```

这些本质上与之前的测试相同，但我现在传递的是 `SeqRecord` 对象。为了在 REPL 中使其工作，你需要导入几个类：

```
>>> from Bio.Seq import Seq
>>> from Bio.SeqRecord import SeqRecord
>>> seq = SeqRecord(Seq('ACTG'), id='ABC')
```

如果你查看该对象，它看起来与我从输入文件中读取的数据非常相似，因为我只关心 `seq` 字段：

```
SeqRecord(seq=Seq('ACTG'),
  id='ABC',
  name='<unknown name>',
  description='<unknown description>',
  dbxrefs=[])
```

如果你运行 `pytest`，你的 `test_find_gc()` 函数应该会失败，因为你还没有更改你的 `find_gc()` 函数。以下是我编写它的方式：

```
def find_gc(rec: SeqRecord) -> MySeq: 
    """ 返回序列的 GC 含量、记录 ID """

    pct = 0\. 
    if seq := str(rec.seq): 
        gc = len(re.findall('[GC]', seq.upper())) 
        pct = (gc * 100) / len(seq)

    return MySeq(pct, rec.id) 
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO21-1)

该函数接受一个 `SeqRecord` 并返回一个 `MySeq`。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO21-2)

将其初始化为浮点数 `0.`。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO21-3)

这种语法自 Python 3.8 起是新的，它允许使用*海象*运算符 (`:=`) 在一行中进行变量赋值（第一部分）和测试（第二部分）。

![4](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO21-4)

这与之前的代码相同。

![5](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO21-5)

返回一个 `MySeq` 对象。

海象运算符 `:=` 是在 [PEP 572](https://www.python.org/dev/peps/pep-0572) 中提出的，该提案指出 `=` 运算符仅允许在语句形式中命名表达式的结果，“使其在列表推导式和其他表达式上下文中不可用。”这个新运算符结合了两个动作：将表达式的值*赋值*给一个变量，然后*评估*该变量。在前面的代码中，`seq` 被赋值为字符串化序列的值。如果该值评估为真值，例如非空字符串，那么接下来的代码块将被执行。

这彻底改变了 `main()` 函数。`for` 循环可以包含一个 `map()` 函数，将每个 `SeqRecord` 转换为 `MySeq`：

```
def main() -> None:
    args = get_args()
    high = MySeq(0., '') 
    for seq in map(find_gc, SeqIO.parse(args.file, 'fasta')): 
        if seq.gc > high.gc: 
            high = seq 

    print(f'{high.name} {high.gc:0.6f}') 
```

![1](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO22-1)

初始化 `high` 变量。

![2](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO22-2)

使用 `map()` 将每个 `SeqRecord` 转换为 `MySeq`。

![3](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO22-3)

将当前序列的 GC 含量与当前最高值进行比较。

![4](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO22-4)

覆盖该值。

![5](img/#ch05.html_co_computing_gc_content__parsing_fasta__span_class__keep_together__and_analyzing_sequences__span__CO22-5)

打印结果。

扩展 `find_gc()` 函数的目的是隐藏程序的更多内部细节，以便我可以编写一个更具表达力的程序。你可能不同意，但我认为这是程序最易读的版本。

# 基准测试

那么哪个是赢家呢？有一个 `bench.sh` 程序，它将使用 *seqs.fa* 文件对所有 `solution*.py` 运行 `hyperfine`。以下是结果：



```
总结
`./solution3_max_var.py seqs.fa` 的运行速度
比 `./solution8_list_comp_map.py seqs.fa` 快 `2.15 ± 0.03` 倍
比 `./solution7_re.py seqs.fa` 快 `3.88 ± 0.05` 倍
比 `./solution2_unit_test.py seqs.fa` 快 `5.38 ± 0.11` 倍
比 `./solution4_list_comp.py seqs.fa` 快 `5.45 ± 0.18` 倍
比 `./solution1_list.py seqs.fa` 快 `5.46 ± 0.14` 倍
比 `./solution6_map.py seqs.fa` 快 `6.22 ± 0.08` 倍
比 `./solution5_filter.py seqs.fa` 快 `6.29 ± 0.14` 倍
```

# 进一步探索

尝试编写一个 FASTA 解析器。创建一个名为 `faparser` 的新目录：

```
$ mkdir faparser
```

进入该目录，并使用 `-t|--write_test` 选项运行 `new.py`：

```
$ cd faparser/
$ new.py -t faparser.py
Done, see new script "faparser.py".
```

你现在应该有一个包含 `tests` 目录和一个初始测试文件的结构：

```
$ tree
.
├── Makefile
├── faparser.py
└── tests
    └── faparser_test.py

1 directory, 3 files
```

你可以运行 `make test` 或 `pytest` 来验证一切是否至少能运行。将 `05_gc` 中的 `tests/inputs` 目录复制到新的 `tests` 目录中，这样你就有一些测试输入文件了。现在考虑一下你希望你的新程序如何工作。我猜想它会接受一个（或多个）可读的文本文件作为输入，因此你可以相应地定义参数。然后你的程序将如何处理这些数据？例如，你希望它打印每个序列的 ID 和长度吗？现在编写测试和代码来手动解析输入的 FASTA 文件并打印输出。挑战一下自己。

# 复习

本章要点：

*   你可以从打开的文件句柄 `sys.stdin` 读取 `STDIN`。

*   `Bio.SeqIO.parse()` 函数会将 FASTA 格式的序列文件解析为记录，从而可以访问记录的 ID 和序列。

*   你可以使用多种构造来遍历可迭代对象的所有元素，包括 `for` 循环、列表推导式以及 `filter()` 和 `map()` 函数。

*   带有条件判断的列表推导式只会生成条件判断为真值的元素。这也可以使用 `filter()` 函数来表达。

*   避免编写试图存储输入文件中所有数据的算法，因为你可能会超出机器的可用内存。

*   `sorted()` 函数将按字典顺序和数值顺序分别对同质的字符串列表和数字列表进行排序。它也可以使用元组的每个位置按顺序对同质的元组列表进行排序。

*   字符串的格式化模板可以包含类似 `printf()` 的指令来控制输出值的呈现方式。

*   `sum()` 函数将对数字列表求和。

*   Python 中的布尔值实际上是整数。

*   正则表达式可以查找文本模式。

^(1) 俗话说：“数周的编码可以为你节省数小时的规划。”

# 第 6 章. 寻找汉明距离：计算点突变

汉明距离，以序言中提到的同一位理查德·汉明命名，是指将一个字符串转换为另一个字符串所需的编辑次数。它是衡量序列相似性的一个指标。我为此编写了其他几个指标，从第 1 章的四核苷酸频率开始，并在第 5 章继续讨论 GC 含量。虽然后者在实际中具有信息量，因为编码区域往往富含 GC，但四核苷酸频率的实用性相当有限。例如，序列 `AAACCCGGGTTT` 和 `CGACGATATGTC` 差异巨大，却产生相同的碱基频率：

```
$ ./dna.py AAACCCGGGTTT
3 3 3 3
$ ./dna.py CGACGATATGTC
3 3 3 3
```

单独来看，四核苷酸频率使这些序列看起来相同，但很明显它们会产生完全不同的蛋白质序列，因此在功能上并不相似。图 6-1 描绘了这两个序列的比对，表明 12 个碱基中只有 3 个是相同的，这意味着它们只有 25% 的相似性。

![mpfb 0601](img/mpfb_0601.png)

###### 图 6-1. 两个序列的比对，垂直线表示匹配的碱基

另一种表达方式是说，需要改变 12 个碱基中的 9 个才能将一个序列转换为另一个。这就是汉明距离，它在生物信息学中大致等同于单核苷酸多态性（SNPs，发音为 *snips*）或单核苷酸变异（SNVs，发音为 *snivs*）。此算法仅考虑一个碱基变为另一个值的变化，远不能像序列比对那样识别插入和缺失。例如，图 6-2 显示序列 `AAACCCGGGTTT` 和 `AACCCGGGTTTA` 在比对时（左侧）有 92% 的相似性，因为它们只相差一个碱基。然而，汉明距离（右侧）显示只有 8 个碱基是相同的，这意味着它们只有 66% 的相似性。

![mpfb 0602](img/mpfb_0602.png)

###### 图 6-2. 这些序列的比对显示它们几乎相同，而汉明距离发现它们只有 66% 的相似性

这个程序总是严格从字符串的开头进行比较，这限制了其在现实世界生物信息学中的实际应用。尽管如此，事实证明这个简单的算法是衡量序列相似性的一个有用指标，并且编写其实现在 Python 中提供了许多有趣的解决方案。

在本章中，你将学习：

*   如何使用 `abs()` 和 `min()` 函数

*   如何组合来自两个可能长度不等的列表的元素

*   如何使用 `lambda` 或现有函数编写 `map()`

*   如何使用 `operator` 模块中的函数

*   如何使用 `itertools.starmap()` 函数

# 开始

你应该在代码库的 `06_hamm` 目录中工作。我建议你先感受一下解决方案的工作方式，因此将其中一个复制到 `hamm.py` 程序并请求帮助：

```
$ cp solution1_abs_iterate.py hamm.py
$ ./hamm.py -h
usage: hamm.py [-h] str str

Hamming distance

positional arguments:
  str         Sequence 1
  str         Sequence 2

optional arguments:
  -h, --help  show this help message and exit
```

该程序需要两个位置参数，即要比较的两个序列，程序应打印汉明距离。例如，我需要进行七次编辑才能将其中一个序列转换为另一个：

```
$ ./hamm.py GAGCCTACTAACGGGAT CATCGTAATGACGGCCT
7
```

运行测试（使用 `pytest` 或 `make test`）以查看通过的测试套件。一旦你理解了预期内容，就删除此文件并从头开始：

```
$ new.py -fp 'Hamming distance' hamm.py
Done, see new script "hamm.py".
```

定义参数，使程序需要两个位置参数，即两个序列：

```python
import argparse
from typing import NamedTuple

class Args(NamedTuple): 
    """ Command-line arguments """
    seq1: str
    seq2: str

# --------------------------------------------------
def get_args():
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Hamming distance',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('seq1', metavar='str', help='Sequence 1') 

    parser.add_argument('seq2', metavar='str', help='Sequence 2')

    args = parser.parse_args()

    return Args(args.seq1, args.seq2) 
```

![1](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO1-1)

程序参数将有两个字符串值，用于两个序列。

![2](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO1-2)

两个序列是必需的位置字符串值。



![3](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO1-3)

使用两个序列实例化`Args`对象。

定义位置参数的顺序必须与命令行上提供参数的顺序相匹配。也就是说，第一个位置参数将保存第一个位置参数，第二个位置参数将匹配第二个位置参数，依此类推。定义可选参数的顺序无关紧要，并且可选参数可以在位置参数之前或之后定义。

将`main()`函数更改为打印两个序列：

```python
def main():
    args = get_args()
    print(args.seq1, args.seq2)
```

至此，你应该有一个程序，它打印用法，验证用户提供了两个序列，并打印这些序列：

```
$ ./hamm.py GAGCCTACTAACGGGAT CATCGTAATGACGGCCT
GAGCCTACTAACGGGAT CATCGTAATGACGGCCT
```

如果你运行`pytest -xvv`（两个`v`会增加输出的详细程度），你应该发现程序通过了前三个测试。它应该在`test_input1`上失败，并显示类似以下的消息：

```
=================================== FAILURES ===================================
_________________________________ test_input1 __________________________________

    def test_input1() -> None:
        """ Test with input1 """

>       run(INPUT1)

tests/hamm_test.py:47:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _


第一种解决方案让我感到些许不安，因为计算汉明距离的代码应该放在一个带有测试的函数中。我将首先在`main()`函数之后创建一个名为`hamming()`的函数。按照风格习惯，我喜欢将`get_args()`放在最前面，这样打开程序时就能立即看到它。我的`main()`函数总是排在第二位，所有其他函数和测试则放在其后。

我将首先设想函数的输入和输出：

```python
def hamming(seq1: str, seq2: str) -> int: 
    """ Calculate Hamming distance """

    return 0 
```

![1](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO4-1)

该函数将接受两个字符串作为位置参数，并返回一个整数。

![2](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO4-2)

开始时，该函数将始终返回`0`。

我想强调一点：该函数不是*打印*答案，而是*将其作为结果返回*。如果你编写这个函数来`print()`距离，你将无法编写单元测试。你将不得不完全依赖集成测试来检查程序是否打印了正确答案。我尽可能鼓励你编写纯函数，这些函数仅作用于参数且没有副作用。打印是一种副作用，虽然程序最终确实需要打印答案，但这个函数的唯一职责是在给定两个字符串时返回一个整数。

我已经展示了一些我可以编码的测试用例。请随意添加你设计的其他测试：

```python
def test_hamming() -> None:
    """ Test hamming """

    assert hamming('', '') == 0 
    assert hamming('AC', 'ACGT') == 2 
    assert hamming('GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT') == 7 
```

![1](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO5-1)

我始终认为，对于字符串输入，传入空字符串是一个好习惯。

![2](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO5-2)

差异仅由长度引起。

![3](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO5-3)

这是文档中的示例。

我意识到这可能看起来有点极端，因为这个函数本质上就是整个程序。我知道我几乎是在复制集成测试，但我用它来指出编写程序的最佳实践。`hamming()`函数是一个很好的代码单元，它应该放在一个带有测试的函数中。在一个大得多的程序中，这将是数十到数百个其他函数中的一个，每个函数都应该被*封装*、*记录*和*测试*。

遵循测试驱动原则，对程序运行`pytest`以确保测试失败：

```
$ pytest -v hamm.py
========================== test session starts ==========================
...

hamm.py::test_hamming FAILED                                      [100%]

=============================== FAILURES ================================
_____________________________ test_hamming ______________________________

    def test_hamming() -> None:
        """ Test hamming """

        assert hamming('', '') == 0
>       assert hamming('AC', 'ACGT') == 2
E       assert 0 == 2
E         +0
E         -2

hamm.py:69: AssertionError
======================== short test summary info ========================
FAILED hamm.py::test_hamming - assert 0 == 2
=========================== 1 failed in 0.13s ===========================
```

现在从`main()`复制代码来修复该函数：

```python
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    l1, l2 = len(seq1), len(seq2)
    distance = abs(l1 - l2)

    for i in range(min(l1, l2)):
        if seq1[i] != seq2[i]:
            distance += 1

    return distance
```

验证你的函数是否正确：

```
$ pytest -v hamm.py
========================== test session starts ==========================
...

hamm.py::test_hamming PASSED                                      [100%]

=========================== 1 passed in 0.02s ===========================
```

你可以像这样将其整合到你的`main()`函数中：

```python
def main():
    args = get_args()
    print(hamming(args.seq1, args.seq2)) 
```

![1](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO6-1)

打印函数对两个给定序列的返回值。

这将程序的复杂性隐藏在一个命名的、有文档记录的、经过测试的单元中，缩短了程序的主体部分并提高了可读性。

## 解决方案 3：使用 `zip()` 函数

以下解决方案使用`zip()`函数来组合两个序列的元素。结果是一个元组列表，包含每个位置的字符（参见图 6-3）。注意`zip()`是另一个惰性函数，因此我将使用`list()`在 REPL 中强制求值：

```python
>>> list(zip('ABC', '123'))
[('A', '1'), ('B', '2'), ('C', '3')]
```

![mpfb 0603](img/mpfb_0603.png)

###### 图 6-3. 元组由共同位置的字符组成

如果我使用*AC*和*ACGT*序列，你会注意到`zip()`会在较短的序列处停止，如图 6-4 所示：

```python
>>> list(zip('AC', 'ACGT'))
[('A', 'A'), ('C', 'C')]
```

![mpfb 0604](img/mpfb_0604.png)

###### 图 6-4. `zip()`函数将在最短的序列处停止

我可以使用`for`循环来遍历每一对。到目前为止，在我的`for`循环中，我使用单个变量来表示列表中的每个元素，如下所示：

```python
>>> for tup in zip('AC', 'ACGT'):
...     print(tup)
...
('A', 'A')
('C', 'C')
```

在第 1 章中，我展示了如何将元组中的值*解包*到单独的变量中。Python 的`for`循环允许我将每个元组解包为两个字符，如下所示：

```python
>>> for char1, char2 in zip('AC', 'ACGT'):
...     print(char1, char2)
...
A A
C C
```

`zip()`函数省去了第一种实现中的几行代码：

```python
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    distance = abs(len(seq1) - len(seq2)) 

    for char1, char2 in zip(seq1, seq2): 
        if char1 != char2: 
            distance += 1 

    return distance
```

![1](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO7-1)

从长度的绝对差值开始。

![2](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO7-2)

使用`zip()`将两个字符串的字符配对。

![3](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO7-3)

检查两个字符是否不相等。

![4](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO7-4)

增加距离。

## 解决方案 4：使用 `zip_longest()` 函数

下一个解决方案从`itertools`模块导入`zip_longest()`函数。顾名思义，它将按照最长列表的长度对列表进行打包。图 6-5 显示，当较短的序列耗尽时，该函数将插入`None`值：

```python
>>> from itertools import zip_longest
>>> list(zip_longest('AC', 'ACGT'))
[('A', 'A'), ('C', 'C'), (None, 'G'), (None, 'T')]
```

![mpfb 0605](img/mpfb_0605.png)

###### 图 6-5. `zip_longest()`函数将在最长的序列处停止



我不再需要从减去序列长度开始了。相反，我将初始化一个 `distance` 变量为 `0`，然后使用 `zip_longest()` 来创建要比较的碱基元组：

```python
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    distance = 0 
    for char1, char2 in zip_longest(seq1, seq2): 
        if char1 != char2: 
            distance += 1 

    return distance
```

![1](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO8-1)

将 `distance` 初始化为 `0`。

![2](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO8-2)

拉链到最长的序列。

![3](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO8-3)

比较字符。

![4](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO8-4)

递增计数器。

## 解决方案 5：使用列表推导式

到目前为止的所有解决方案都使用了 `for` 循环。我希望你开始预料到，接下来我将向你展示如何将其转换为列表推导式。当目标是创建一个新列表或将一个值列表归约为某个答案时，使用列表推导式通常更简洁且更可取。

第一个版本将使用一个 `if` 表达式，如果两个字符相同则返回 `1`，如果不同则返回 `0`：

```python
>>> seq1, seq2, = 'GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT'
>>> [1 if c1 != c2 else 0 for c1, c2 in zip_longest(seq1, seq2)]
[1, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 0, 0, 1, 1, 0]
```

那么，汉明距离就是这些值的总和：

```python
>>> sum([1 if c1 != c2 else 0 for c1, c2 in zip_longest(seq1, seq2)])
7
```

表达这个想法的另一种方式是只产生 `1`，通过使用一个*守卫*子句，这是列表推导式末尾的一个条件语句，它决定是否允许特定元素：

```python
>>> ones = [1 for c1, c2 in zip_longest(seq1, seq2) if c1 != c2] 
>>> ones
[1, 1, 1, 1, 1, 1, 1]
>>> sum(ones)
7
```

![1](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO9-1)

`if` 语句是守卫，如果两个字符不相等，它将产生值 `1`。

你也可以使用我在第 5 章中展示的布尔/整数强制转换，其中每个 `True` 值将被视为 `1`，`False` 为 `0`：

```python
>>> bools = [c1 != c2 for c1, c2 in zip_longest(seq1, seq2)]
>>> bools
[True, False, True, False, True, False, False, True, False, True, False,
False, False, False, True, True, False]
>>> sum(bools)
7
```

这些想法中的任何一个都将函数简化为通过测试的单行代码：

```python
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    return sum([c1 != c2 for c1, c2 in zip_longest(seq1, seq2)])
```

## 解决方案 6：使用 `filter()` 函数

第 4 章和第 5 章表明，带有守卫的列表推导式也可以使用 `filter()` 函数来表达。语法有点难看，因为 Python 不允许将 `zip_longest()` 中的元组解包到单独的变量中。也就是说，我想编写一个 `lambda`，将 `char1` 和 `char2` 解包到单独的变量中，但这不可能：

```python
>>> list(filter(lambda char1, char2: char1 != char2, zip_longest(seq1, seq2)))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: <lambda>() missing 1 required positional argument: 'char2'
```

相反，我通常会将 `lambda` 变量称为 `tup` 或 `t`，以提醒我这是一个元组。我将使用位置元组表示法来比较第零个位置的元素与第一个位置的元素。`filter()` 只会产生那些元素不同的元组：

```python
>>> seq1, seq2 = 'AC', 'ACGT'
>>> list(filter(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
[(None, 'G'), (None, 'T')]
```

那么汉明距离就是这个列表的长度。注意 `len()` 函数不会提示 `filter()` 产生值：

```python
>>> len(filter(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: object of type 'filter' has no len()
```

这是代码必须使用 `list()` 来强制惰性的 `filter()` 函数生成结果的情况之一。以下是我如何整合这些想法：

```python
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    distance = filter(lambda t: t[0] != t[1], zip_longest(seq1, seq2)) 
    return len(list((distance))) 
```

![1](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO10-1)

使用 `filter()` 查找不同字符的元组对。

![2](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO10-2)

返回结果列表的长度。

## 解决方案 7：使用 `map()` 函数与 `zip_longest()`

这个解决方案使用 `map()` 而不是 `filter()`，只是为了向你展示相同的无法解包元组的问题也适用。我想使用 `map()` 来生成一个布尔值列表，指示字符对是否匹配：

```python
>>> seq1, seq2 = 'AC', 'ACGT'
>>> list(map(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
[False, False, True, True]
```

这个 `lambda` 与用作*谓词*来确定哪些元素被允许通过的 `filter()` 中的 `lambda` 是相同的。这里的代码将元素*转换*为将 `lambda` 函数应用于参数的结果，如图 6-6 所示。请记住，`map()` 总是返回与它消耗的相同数量的元素，但 `filter()` 可能返回更少或根本没有。

![mpfb 0606](img/mpfb_0606.png)

###### 图 6-6。`map()` 函数将每个元组转换为一个布尔值，表示两个元素的不等性

我可以对这些布尔值求和以获得不匹配对的数量：

```python
>>> seq1, seq2, = 'GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT'
>>> sum(map(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
7
```

以下是使用这个想法的函数：

```python
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    return sum(map(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
```

尽管这些函数已经从 10 行或更多行代码简化为单行代码，但将其作为一个具有描述性名称和测试的函数仍然有意义。最终，你将开始创建可重用的代码模块，以便在你的项目之间共享。

## 解决方案 8：使用 `starmap()` 和 `operator.ne()` 函数

我承认我展示最后几个解决方案只是为了引出这最后一个解决方案。让我首先展示如何将 `lambda` 赋值给一个变量：

```python
>>> not_same = lambda t: t[0] != t[1]
```

这不是推荐的语法，`pylint` 肯定会因为这个而使你的代码失败，并建议使用 `def` 代替：

```python
def not_same(t):
    return t[0] != t[1]
```

两者都将创建一个名为 `not_same()` 的函数，该函数接受一个元组并返回两个元素是否相同：

```python
>>> not_same(('A', 'A'))
False
>>> not_same(('A', 'T'))
True
```

然而，如果我编写函数来接受两个位置参数，我之前看到的相同错误就会出现：

```python
>>> not_same = lambda a, b: a != b
>>> list(map(not_same, zip_longest(seq1, seq2)))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: <lambda>() missing 1 required positional argument: 'b'
```



我需要的是一个能够展开传入元组的 `map()` 版本（正如我在第 1 章中首次展示的那样），通过在元组前添加 `*`（*星号*、*星标*或*展开符*）将其展开为其元素，这正是函数 `itertools.starmap()` 所做的（参见图 6-7）：

```
>>> from itertools import zip_longest, starmap
>>> seq1, seq2 = 'AC', 'ACGT'
>>> list(starmap(not_same, zip_longest(seq1, seq2)))
[False, False, True, True]
```

![mpfb 0607](img/mpfb_0607.png)

###### 图 6-7. `starmap()` 函数对传入的元组应用展开操作，将其转换为 `lambda` 期望的两个值

但是等等，还有更多！我甚至不需要编写自己的 `not_same()` 函数，因为我已经有 `operator.ne()`（不等于），我通常使用 `!=` 运算符来编写它：

```
>>> import operator
>>> operator.ne('A', 'A')
False
>>> operator.ne('A', 'T')
True
```

*运算符*是一个特殊的二元函数（接受两个参数），其中函数名通常是像 `+` 这样的符号，位于参数之间。对于 `+`，Python 必须决定这是否意味着 `operator.add()`：

```
>>> 1 + 2
3
>>> operator.add(1, 2)
3
```

还是 `operator.concat()`：

```
>>> 'AC' + 'GT'
'ACGT'
>>> operator.concat('AC', 'GT')
'ACGT'
```

关键在于，我已经有一个现成的函数，它接受两个参数并返回它们是否相等，我可以使用 `starmap()` 来正确地将元组展开为所需的参数：

```
>>> seq1, seq2 = 'AC', 'ACGT'
>>> list(starmap(operator.ne, zip_longest(seq1, seq2)))
[False, False, True, True]
```

和之前一样，汉明距离是不匹配对的总和：

```
>>> seq1, seq2, = 'GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT'
>>> sum(starmap(operator.ne, zip_longest(seq1, seq2)))
7
```

实际运行效果如下：

```
def hamming(seq1: str, seq2: str) -> int:
    """ 计算汉明距离 """

    return sum(starmap(operator.ne, zip_longest(seq1, seq2))) 
```

![1](img/#ch06.html_co_finding_the_hamming_distance___span_class__keep_together__counting_point_mutations__span__CO11-1)

将序列配对，将元组转换为布尔比较，然后求和。

这个最终解决方案完全依赖于组合四个我未曾编写的函数。我相信最好的代码是你没有编写的代码（或者测试或文档）。虽然我更喜欢这种纯粹的函数式解决方案，但你可能觉得这段代码过于巧妙。你应该使用一年后你仍然能够理解的版本。

# 进一步探索

*   在不查看源代码的情况下，编写一个 `zip_longest()` 的版本。务必从测试开始，然后编写满足测试的函数。

*   扩展你的程序以处理两个以上的输入序列。让你的程序打印每对序列之间的汉明距离。这意味着程序将打印 *n* 选 *k* 个数字，即 *n*! / *k*!(*n* – *k*)!。对于三个序列，你的程序将打印 3! / (2!(3 – 2)!) = 6 / 2 = 3 个距离对。

*   尝试编写一个序列比对算法，该算法将显示，例如，序列 *AAACCCGGGTTT* 和 *AACCCGGGTTTA* 之间只有一个差异。

# 复习

为了找到汉明距离，这确实是一个相当深入的探索，但它突出了关于 Python 函数的许多有趣之处：

*   内置的 `zip()` 函数将两个或多个列表组合成一个元组列表，将相同位置的元素分组。它会在最短的序列处停止，因此如果你想处理到最长的序列，请使用 `itertools.zip_longest()` 函数。

*   `map()` 和 `filter()` 都将一个函数应用于某个可迭代的值。`map()` 函数将返回一个由函数转换后的新序列，而 `filter()` 只返回那些在应用函数时返回真值的元素。

*   传递给 `map()` 和 `filter()` 的函数可以是 `lambda` 创建的匿名函数，也可以是现有的函数。

*   `operator` 模块包含许多函数，如 `ne()`（不等于），可以与 `map()` 和 `filter()` 一起使用。

*   `functools.starmap()` 函数的工作方式与 `map()` 类似，但会将函数的传入值展开为一个值列表。

# 第 7 章. 将 mRNA 翻译成蛋白质：更多函数式编程

根据分子生物学的中心法则，*DNA 制造 mRNA，mRNA 制造蛋白质*。在第 2 章中，我展示了如何将 DNA 转录为 mRNA，所以现在是时候将 mRNA 翻译成蛋白质序列了。正如[Rosalind PROT 页面](https://oreil.ly/OgBcW)上所描述的，我现在需要编写一个程序，接受一个 mRNA 字符串并产生一个氨基酸序列。我将展示几种使用列表、`for`循环、列表推导式、字典和高阶函数的解决方案，但我承认最后会使用一个 Biopython 函数。尽管如此，这仍然会非常有趣。

我将主要关注如何编写、测试和组合小函数来创建解决方案。你将学到：

*   如何使用字符串切片从序列中提取密码子/k-mer

*   如何使用字典作为查找表

*   如何将 `for` 循环转换为列表推导式和 `map()` 表达式

*   如何使用 `takewhile()` 和 `partial()` 函数

*   如何使用 `Bio.Seq` 模块将 mRNA 翻译成蛋白质

# 开始

你需要在 *07_prot* 目录中进行此练习。我建议你首先将第一个解决方案复制到 `prot.py` 并查看用法：

```
$ cp solution1_for.py prot.py
$ ./prot.py -h
usage: prot.py [-h] RNA

Translate RNA to proteins

positional arguments:
  RNA         RNA sequence

optional arguments:
  -h, --help  show this help message and exit
```

该程序需要一个 RNA 序列作为单个位置参数。从这里开始，我将使用术语 *RNA*，但请知道我指的是 *mRNA*。以下是使用 Rosalind 页面上的示例字符串的结果：

```
$ ./prot.py AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA
MAMAPRTEINSTRING
```

运行 `make test` 以确保程序正常工作。当你对程序的工作原理有了相当的了解后，从头开始：

```
$ new.py -fp 'Translate RNA to proteins' prot.py
Done, see new script "prot.py".
```

以下是我定义参数的方式：

```
class Args(NamedTuple):
    """ 命令行参数 """
    rna: str 

def get_args() -> Args:
    """获取命令行参数"""

    parser = argparse.ArgumentParser(
        description='Translate RNA to proteins',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('rna', type=str, metavar='RNA', help='RNA sequence') 

    args = parser.parse_args()

    return Args(args.rna)
```

![1](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO1-1)

唯一的参数是一个 mRNA 字符串。

![2](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO1-2)

将 `rna` 定义为位置字符串。

修改你的参数，直到程序产生正确的用法，然后修改你的 `main()` 以打印传入的 RNA 字符串：

```
def main() -> None:
    args = get_args()
    print(args.rna)
```

验证它是否有效：

```
$ ./prot.py AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA
AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA
```

运行 `pytest` 或 `make test` 来看看你的表现如何。你的程序应该通过前两个测试，但第三个测试会失败，其中输出应该是蛋白质翻译。如果你认为你能解决这个问题，请继续你的解决方案。遇到困难是完全正常的。不着急，如果需要的话可以花几天时间。一定要在专注的编码时间之外，安排午睡和散步（发散思考时间）。如果你需要一些帮助，请继续阅读。

## K-mer 和密码子



到目前为止，你已经看到了许多遍历字符串字符的示例，例如 DNA 的碱基。在这里，我需要将 RNA 的碱基每三个一组进行分组，以读取每个*密码子*——一个由三个核苷酸组成的序列，对应一个氨基酸。共有 64 个密码子，如表 7-1 所示。

表 7-1. RNA 密码子表描述了 RNA 的 3-聚体/密码子如何编码 22 种氨基酸

| AAA K | AAC N | AAG K | AAU N | ACA T |
| ACC T | ACG T | ACU T | AGA R | AGC S |
| AGG R | AGU S | AUA I | AUC I | AUG M |
| AUU I | CAA Q | CAC H | CAG Q | CAU H |
| CCA P | CCC P | CCG P | CCU P | CGA R |
| CGC R | CGG R | CGU R | CUA L | CUC L |
| CUG L | CUU L | GAA E | GAC D | GAG E |
| GAU D | GCA A | GCC A | GCG A | GCU A |
| GGA G | GGC G | GGG G | GGU G | GUA V |
| GUC V | GUG V | GUU V | UAC Y | UAU Y |
| UCA S | UCC S | UCG S | UCU S | UGC C |
| UGG W | UGU C | UUA L | UUC F | UUG L |
| UUU F | UAA Stop | UAG Stop | UGA Stop | |

给定某个 RNA 字符串：

```python
>>> rna = 'AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA'
```

我想读取前三个碱基，*AUG*。如图 7-1 所示，我可以使用字符串切片手动抓取索引 0 到 3 的字符（记住上界不包含在内）：

```python
>>> rna[0:3]
'AUG'
```

![mpfb 0701](img/mpfb_0701.png)

###### 图 7-1. 使用字符串切片从 RNA 中提取密码子

下一个密码子可以通过将起始和结束位置各加 3 来找到：

```python
>>> rna[3:6]
'GCC'
```

你看出规律了吗？对于第一个数字，我需要从 0 开始并加 3。对于第二个数字，我需要在第一个数字上加 3（参见图 7-2）。

![mpfb 0702](img/mpfb_0702.png)

###### 图 7-2. 每个切片都是密码子起始位置的函数，可以使用`range()`函数找到

我可以使用`range()`函数处理第一部分，它可以接受一个、两个或三个参数。如果只给一个参数，它将生成从 0 到但不包括给定值的所有数字。注意这是一个惰性函数，我将用`list()`来强制求值：

```python
>>> list(range(10))
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

给定两个参数，`range()`将假设第一个是起始值，第二个是结束值：

```python
>>> list(range(5, 10))
[5, 6, 7, 8, 9]
```

第三个参数将被解释为步长。在第 3 章中，我使用了没有起始和结束位置、步长为`-1`的`range()`来反转字符串。在这种情况下，我想从 0 计数到 RNA 的长度，步长为 3。这些是密码子的起始位置：

```python
>>> list(range(0, len(rna), 3))
[0, 3, 6, 9, 12, 15, 18, 21, 24, 27, 30, 33, 36, 39, 42, 45, 48]
```

我可以使用列表推导式生成起始和结束值作为元组。结束位置比起始位置大 3。我只展示前五个：

```python
>>> [(n, n + 3) for n in range(0, len(rna), 3)][:5]
[(0, 3), (3, 6), (6, 9), (9, 12), (12, 15)]
```

我可以使用这些值来获取 RNA 的切片：

```python
>>> [rna[n:n + 3] for n in range(0, len(rna), 3)][:5]
['AUG', 'GCC', 'AUG', 'GCG', 'CCC']
```

密码子是 RNA 的子序列，它们类似于*k-聚体*。*k*是大小，这里是 3，而*mer*是*部分*，就像单词*聚合物*一样。通常用它们的大小来指代 k-聚体，所以在这里我可能称这些为*3-聚体*。k-聚体之间重叠一个字符，因此窗口向右移动一个碱基。图 7-3 显示了在输入 RNA 的前九个碱基中找到的前七个 3-聚体。

![mpfb 0703](img/mpfb_0703.png)

###### 图 7-3. RNA 序列前九个碱基中的所有 3-聚体

任何序列*s*中 k-聚体的数量*n*是：

*n* = *len*(*s*) − *k* + 1

这个 RNA 序列的长度是 51，所以它包含 49 个 3-聚体：

```python
>>> len(rna) - k + 1
49
```

除非考虑多框翻译（我将在第 14 章中展示），否则密码子不重叠，因此移动 3 个位置（参见图 7-4），留下 17 个密码子：

```python
>>> len([rna[n:n + 3] for n in range(0, len(rna), 3)])
17
```

![mpfb 0704](img/mpfb_0704.png)

###### 图 7-4. 密码子是非重叠的 3-聚体

## 翻译密码子

既然你知道了如何从 RNA 中提取密码子，让我们考虑如何将密码子翻译成蛋白质。Rosalind 页面提供了以下翻译表：

```
UUU F      CUU L      AUU I      GUU V
UUC F      CUC L      AUC I      GUC V
UUA L      CUA L      AUA I      GUA V
UUG L      CUG L      AUG M      GUG V
UCU S      CCU P      ACU T      GCU A
UCC S      CCC P      ACC T      GCC A
UCA S      CCA P      ACA T      GCA A
UCG S      CCG P      ACG T      GCG A
UAU Y      CAU H      AAU N      GAU D
UAC Y      CAC H      AAC N      GAC D
UAA Stop   CAA Q      AAA K      GAA E
UAG Stop   CAG Q      AAG K      GAG E
UGU C      CGU R      AGU S      GGU G
UGC C      CGC R      AGC S      GGC G
UGA Stop   CGA R      AGA R      GGA G
UGG W      CGG R      AGG R      GGG G
```

字典将是一种自然的数据结构，用于查找像`AUG`这样的字符串，以发现它被翻译成蛋白质`M`，这恰好是表示蛋白质序列开始的密码子。我将把这个数据整合到你的程序中留给你自己完成。就我而言，我在字典中将`Stop`改为了`*`，用于表示蛋白质序列结束的终止密码子。我将我的字典命名为`codon_to_aa`，我可以这样使用它：

```python
>>> rna = 'AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA'
>>> aa = []
>>> for codon in [rna[n:n + 3] for n in range(0, len(rna), 3)]:
...     aa.append(codon_to_aa[codon])
...
>>> aa
['M', 'A', 'M', 'A', 'P', 'R', 'T', 'E', 'I', 'N', 'S', 'T', 'R', 'I',
 'N', 'G', '*']
```

`*`密码子表示翻译结束的位置，通常会显示出来，以便你知道找到了终止密码子并且蛋白质是完整的。为了通过 Rosalind 测试，输出中不应包含终止密码子。请注意，终止密码子可能出现在 RNA 字符串结束之前。这些提示应该足够让你创建一个通过测试的解决方案。请务必运行`pytest`和`make test`，以确保你的程序在逻辑和风格上都是正确的。

# 解决方案

在本节中，我将展示五种将 RNA 翻译成蛋白质的变体，从完全手动的解决方案（我用字典编码 RNA 密码子表）到使用 Biopython 中函数的单行代码。所有解决方案都使用与之前相同的`get_args()`。

## 解决方案 1：使用 for 循环

这是我的第一个解决方案的全部内容，它使用`for`循环遍历密码子，通过字典进行翻译：



# 方案二：添加单元测试

第一个方案运行良好，对于这样一个简短的程序来说，其组织结构也相当不错。问题在于，简短的程序通常会演变成冗长的程序。函数变得越来越长是很常见的，因此我想展示如何将 `main()` 中的代码拆分成几个带有测试的小函数。一般来说，我倾向于将函数控制在最多 50 行以内。至于函数可以有多短，我并不反对只有一行代码的情况。

我的第一直觉是提取查找密码子的代码，并将其制成一个带有单元测试的函数。我可以先定义一个函数占位符，其类型签名有助于我思考函数接受什么参数以及将返回什么结果：

```python
def codons(seq: str) -> List[str]: 
    """ Extract codons from a sequence """

    return [] 
```

![1](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO3-1)

该函数将接受一个字符串，并返回一个字符串列表。

![2](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO3-2)

目前，只需返回一个空列表。

接下来，我定义一个 `test_codons()` 函数来设想它可能如何工作。每当函数参数是字符串时，我都会尝试传入空字符串。（每当函数参数是整数时，我都会尝试传入 `0`。）然后我尝试其他可能的值，并设想函数应该做什么。如你所见，我在这里做出了一些判断，返回了短于三个碱基的字符串。我只期望函数将字符串分解为*至少*三个碱基的子字符串。在这里，没有理由让完美成为足够好的敌人：

```python
def test_codons() -> None:
    """ Test codons """

    assert codons('') == []
    assert codons('A') == ['A']
    assert codons('ABC') == ['ABC']
    assert codons('ABCDE') == ['ABC', 'DE']
    assert codons('ABCDEF') == ['ABC', 'DEF']
```

现在来编写满足这些测试的函数。如果我将相关代码从 `main()` 移动到 `codons()` 函数中，我会得到这个：

```python
def codons(seq: str) -> List[str]:
    """ Extract codons from a sequence """

    k = 3
    ret = []
    for codon in [seq[i:i + k] for i in range(0, len(seq), k)]:
        ret.append(codon)

    return ret
```

如果我尝试在这个程序上运行 `pytest`，会看到它通过了。太棒了！由于 `for` 循环被用来构建返回列表，从风格上讲，使用列表推导式会更好：

```python
def codons(seq: str) -> List[str]:
    """ Extract codons from a sequence """

    k = 3
    return [seq[i:i + k] for i in range(0, len(seq), k)]
```

这是一个不错的小函数，有文档和测试，它将使其余代码更具可读性：

```python
def main() -> None:
    args = get_args()
    rna = args.rna.upper()
    codon_to_aa = {
        'AAA': 'K', 'AAC': 'N', 'AAG': 'K', 'AAU': 'N', 'ACA': 'T',
        'ACC': 'T', 'ACG': 'T', 'ACU': 'T', 'AGA': 'R', 'AGC': 'S',
        'AGG': 'R', 'AGU': 'S', 'AUA': 'I', 'AUC': 'I', 'AUG': 'M',
        'AUU': 'I', 'CAA': 'Q', 'CAC': 'H', 'CAG': 'Q', 'CAU': 'H',
        'CCA': 'P', 'CCC': 'P', 'CCG': 'P', 'CCU': 'P', 'CGA': 'R',
        'CGC': 'R', 'CGG': 'R', 'CGU': 'R', 'CUA': 'L', 'CUC': 'L',
        'CUG': 'L', 'CUU': 'L', 'GAA': 'E', 'GAC': 'D', 'GAG': 'E',
        'GAU': 'D', 'GCA': 'A', 'GCC': 'A', 'GCG': 'A', 'GCU': 'A',
        'GGA': 'G', 'GGC': 'G', 'GGG': 'G', 'GGU': 'G', 'GUA': 'V',
        'GUC': 'V', 'GUG': 'V', 'GUU': 'V', 'UAC': 'Y', 'UAU': 'Y',
        'UCA': 'S', 'UCC': 'S', 'UCG': 'S', 'UCU': 'S', 'UGC': 'C',
        'UGG': 'W', 'UGU': 'C', 'UUA': 'L', 'UUC': 'F', 'UUG': 'L',
        'UUU': 'F', 'UAA': '*', 'UAG': '*', 'UGA': '*',
    }

    protein = ''
    for codon in codons(rna): 
        aa = codon_to_aa.get(codon, '-')
        if aa == '*':
            break
        protein += aa

    print(protein)
```

![1](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO4-1)

查找密码子的复杂性被隐藏在一个函数中。

此外，这个函数（及其测试）现在将更容易集成到另一个程序中。最简单的情况是复制和粘贴这些行，但更好的解决方案是共享该函数。让我用 REPL 来演示。如果你的 `prot.py` 程序中有 `codons()` 函数，那么导入该函数：

```python
>>> from prot import codons
```

现在你可以执行 `codons()` 函数：

```python
>>> codons('AAACCCGGGTTT')
['AAA', 'CCC', 'GGG', 'TTT']
```

或者你可以导入整个 `prot` 模块并像这样调用函数：

```python
>>> import prot
>>> prot.codons('AAACCCGGGTTT')
['AAA', 'CCC', 'GGG', 'TTT']
```




## Python 程序与模块

Python *程序* 也是可重用的 *模块*。有时你执行一个源代码文件，它就变成了一个程序，但在 Python 中，程序和模块之间并没有太大的区别。这就是所有程序末尾这行代码的含义：

```python
if __name__ == '__main__': 
    main() 
```

![1](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO5-1)

当一个 Python 程序作为程序被执行时，`__name__` 的值是 `__main__`。

![2](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO5-2)

调用 `main()` 函数来启动程序。

当一个 Python 模块被另一段代码 *导入* 时，`__name__` 就是该模块的名称；例如，在 `prot.py` 的情况下就是 `prot`。如果你只是在程序末尾调用 `main()` 而没有检查 `__name__`，那么每当你的模块被导入时，它都会被执行，这并不好。

随着你编写越来越多的 Python 代码，你可能会发现自己在反复解决一些相同的问题。通过编写可在项目间共享的函数来共享通用解决方案，而不是复制粘贴代码片段，这样会好得多。Python 使得将可重用函数放入模块并导入到其他程序中变得相当容易。

## 解决方案 3：另一个函数和列表推导式

`codons()` 函数整洁且有用，使 `main()` 函数更易于理解；然而，`main()` 中剩下的所有代码都与翻译蛋白质有关。我想将其隐藏在一个 `translate()` 函数中，以下是我想要使用的测试：

```python
def test_translate() -> None:
    """ Test translate """

    assert translate('') == '' 
    assert translate('AUG') == 'M' 
    assert translate('AUGCCGUAAUCU') == 'MP' 
    assert translate('AUGGCCAUGGCGCCCAGAACUGAGAU' 
                     'CAAUAGUACCCGUAUUAACGGGUGA') == 'MAMAPRTEINSTRING' 
```

![1](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO6-1)

我通常用空字符串测试字符串参数。

![2](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO6-2)

测试单个氨基酸。

![3](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO6-3)

测试在序列末尾之前使用终止密码子。

![4](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO6-4)

注意相邻的字符串字面量会被连接成一个字符串。这是在源代码中换行的一种有用方式。

![5](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO6-5)

使用 Rosalind 中的示例进行测试。

我将 `main()` 中的所有代码移入此函数，将 `for` 循环更改为列表推导式，并使用列表切片在终止密码子处截断蛋白质：

```python
def translate(rna: str) -> str:
    """ Translate codon sequence """

    codon_to_aa = {
        'AAA': 'K', 'AAC': 'N', 'AAG': 'K', 'AAU': 'N', 'ACA': 'T',
        'ACC': 'T', 'ACG': 'T', 'ACU': 'T', 'AGA': 'R', 'AGC': 'S',
        'AGG': 'R', 'AGU': 'S', 'AUA': 'I', 'AUC': 'I', 'AUG': 'M',
        'AUU': 'I', 'CAA': 'Q', 'CAC': 'H', 'CAG': 'Q', 'CAU': 'H',
        'CCA': 'P', 'CCC': 'P', 'CCG': 'P', 'CCU': 'P', 'CGA': 'R',
        'CGC': 'R', 'CGG': 'R', 'CGU': 'R', 'CUA': 'L', 'CUC': 'L',
        'CUG': 'L', 'CUU': 'L', 'GAA': 'E', 'GAC': 'D', 'GAG': 'E',
        'GAU': 'D', 'GCA': 'A', 'GCC': 'A', 'GCG': 'A', 'GCU': 'A',
        'GGA': 'G', 'GGC': 'G', 'GGG': 'G', 'GGU': 'G', 'GUA': 'V',
        'GUC': 'V', 'GUG': 'V', 'GUU': 'V', 'UAC': 'Y', 'UAU': 'Y',
        'UCA': 'S', 'UCC': 'S', 'UCG': 'S', 'UCU': 'S', 'UGC': 'C',
        'UGG': 'W', 'UGU': 'C', 'UUA': 'L', 'UUC': 'F', 'UUG': 'L',
        'UUU': 'F', 'UAA': '*', 'UAG': '*', 'UGA': '*',
    }

    aa = [codon_to_aa.get(codon, '-') for codon in codons(rna)] 
    if '*' in aa: 
        aa = aa[:aa.index('*')] 

    return ''.join(aa) 
```

![1](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO7-1)

使用列表推导式将密码子列表转换为氨基酸列表。

![2](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO7-2)

检查终止密码子 (`*`) 是否存在于氨基酸列表中。

![3](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO7-3)

使用列表切片覆盖氨基酸，直到终止密码子的索引。

![4](img/#ch07.html_co_translating_mrna_into_protein___span_class__keep_together__more_functional_programming__span__CO7-4)

在空字符串上连接氨基酸并返回新的蛋白质序列。

要理解这一点，请考虑以下 RNA 序列：

```python
>>> rna = 'AUGCCGUAAUCU'
```

我可以使用 `codons()` 函数来获取密码子：

```python
>>> from solution3_list_comp_slice import codons, translate
>>> codons(rna)
['AUG', 'CCG', 'UAA', 'UCU']
```

并使用列表推导式将它们转换为氨基酸：

```python
>>> codon_to_aa = {
...     'AAA': 'K', 'AAC': 'N', 'AAG': 'K', 'AAU': 'N', 'ACA': 'T',
...     'ACC': 'T', 'ACG': 'T', 'ACU': 'T', 'AGA': 'R', 'AGC': 'S',
...     'AGG': 'R', 'AGU': 'S', 'AUA': 'I', 'AUC': 'I', 'AUG': 'M',
...     'AUU': 'I', 'CAA': 'Q', 'CAC': 'H', 'CAG': 'Q', 'CAU': 'H',
...     'CCA': 'P', 'CCC': 'P', 'CCG': 'P', 'CCU': 'P', 'CGA': 'R',
...     'CGC': 'R', 'CGG': 'R', 'CGU': 'R', 'CUA': 'L', 'CUC': 'L',
...     'CUG': 'L', 'CUU': 'L', 'GAA': 'E', 'GAC': 'D', 'GAG': 'E',
...     'GAU': 'D', 'GCA': 'A', 'GCC': 'A', 'GCG': 'A', 'GCU': 'A',
...     'GGA': 'G', 'GGC': 'G', 'GGG': 'G', 'GGU': 'G', 'GUA': 'V',
...     'GUC': 'V', 'GUG': 'V', 'GUU': 'V', 'UAC': 'Y', 'UAU': 'Y',
...     'UCA': 'S', 'UCC': 'S', 'UCG': 'S', 'UCU': 'S', 'UGC': 'C',
...     'UGG': 'W', 'UGU': 'C', 'UUA': 'L', 'UUC': 'F', 'UUG': 'L',
...     'UUU': 'F', 'UAA': '*', 'UAG': '*', 'UGA': '*',
... }
>>> aa = [codon_to_aa.get(c, '-') for c in codons(rna)]
>>> aa
['M', 'P', '*', 'S']
```

我可以看到终止密码子存在：

```python
>>> '*' in aa
True
```

因此序列需要在索引 2 处截断：

```python
>>> aa.index('*')
2
```

我可以使用列表切片来选择到终止密码子的位置。如果未提供起始位置，则 Python 假定索引为 0：

```python
>>> aa = aa[:aa.index('*')]
>>> aa
['M', 'P']
```

最后，这个列表需要在空字符串上连接：

```python
>>> ''.join(aa)
'MP'
```

`main()` 函数包含了新函数，使得程序非常易读：

```python
def main() -> None:
    args = get_args()
    print(translate(args.rna.upper()))
```

这是单元测试几乎复制了验证程序将 RNA 翻译成蛋白质的集成测试的另一个实例。后者仍然很重要，因为它确保程序正常工作、生成文档、处理参数等等。尽管这个解决方案可能看起来过度设计，但我希望你专注于如何将程序分解成更小的 *函数*，以便你可以理解、测试、组合和共享。

## 解决方案 4：使用 `map()`、`partial()` 和 `takewhile()` 函数的函数式编程

对于下一个解决方案，我想展示如何使用三个高阶函数 `map()`、`partial()` 和 `takewhile()` 来重写一些逻辑。图 7-5 展示了如何将列表推导式重写为 `map()`。

![mpfb 0705](img/mpfb_0705.png)

###### 图 7-5\. 列表推导式可以重写为 `map()`




我可以使用 `map()` 来获取氨基酸序列。你可能觉得这比列表推导式更易读，也可能不这么认为；关键在于理解它们在功能上是等价的，都是将一个列表转换为新列表：

```
>>> aa = list(map(lambda codon: codon_to_aa.get(codon, '-'), codons(rna)))
>>> aa
['M', 'P', '*', 'S']
```

查找终止密码子并切片列表的代码可以使用 `itertools.takewhile()` 函数重写：

```
>>> from itertools import takewhile
```

顾名思义，该函数会在谓词条件满足时从序列中*取*元素。一旦谓词条件不满足，函数就停止生成值。这里的条件是残基不是 `*`（终止密码子）：

```
>>> list(takewhile(lambda residue: residue != '*', aa))
['M', 'P']
```

如果你喜欢使用这类高阶函数，可以更进一步，使用我在第 4 章中展示的 `functools.partial()` 函数。这里我想对 `operator.ne()`（不等于）函数进行部分应用：

```
>>> from functools import partial
>>> import operator
>>> not_stop = partial(operator.ne, '*')
```

`not_stop()` 函数还需要一个字符串参数才能返回值：

```
>>> not_stop('F')
True
>>> not_stop('*')
False
```

当我组合这些函数时，它们读起来几乎像一句英文句子：

```
>>> list(takewhile(not_stop, aa))
['M', 'P']
```

以下是我如何用纯函数式思想编写 `translate()` 函数：

```
def translate(rna: str) -> str:
    """ Translate codon sequence """

    codon_to_aa = {
        'AAA': 'K', 'AAC': 'N', 'AAG': 'K', 'AAU': 'N', 'ACA': 'T',
        'ACC': 'T', 'ACG': 'T', 'ACU': 'T', 'AGA': 'R', 'AGC': 'S',
        'AGG': 'R', 'AGU': 'S', 'AUA': 'I', 'AUC': 'I', 'AUG': 'M',
        'AUU': 'I', 'CAA': 'Q', 'CAC': 'H', 'CAG': 'Q', 'CAU': 'H',
        'CCA': 'P', 'CCC': 'P', 'CCG': 'P', 'CCU': 'P', 'CGA': 'R',
        'CGC': 'R', 'CGG': 'R', 'CGU': 'R', 'CUA': 'L', 'CUC': 'L',
        'CUG': 'L', 'CUU': 'L', 'GAA': 'E', 'GAC': 'D', 'GAG': 'E',
        'GAU': 'D', 'GCA': 'A', 'GCC': 'A', 'GCG': 'A', 'GCU': 'A',
        'GGA': 'G', 'GGC': 'G', 'GGG': 'G', 'GGU': 'G', 'GUA': 'V',
        'GUC': 'V', 'GUG': 'V', 'GUU': 'V', 'UAC': 'Y', 'UAU': 'Y',
        'UCA': 'S', 'UCC': 'S', 'UCG': 'S', 'UCU': 'S', 'UGC': 'C',
        'UGG': 'W', 'UGU': 'C', 'UUA': 'L', 'UUC': 'F', 'UUG': 'L',
        'UUU': 'F', 'UAA': '*', 'UAG': '*', 'UGA': '*',
    }

    aa = map(lambda codon: codon_to_aa.get(codon, '-'), codons(rna))
    return ''.join(takewhile(partial(operator.ne, '*'), aa))
```

## 解决方案 5：使用 `Bio.Seq.translate()`

如前所述，最后一个解决方案使用了 Biopython。在第 3 章中，我使用了 `Bio.Seq.reverse_complement()` 函数，这里我可以使用 `Bio.Seq.translate()`。首先，导入 `Bio.Seq` 类：

```
>>> from Bio import Seq
```

然后调用 `translate()` 函数。注意终止密码子由 `*` 表示：

```
>>> rna = 'AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA'
>>> Seq.translate(rna)
'MAMAPRTEINSTRING*'
```

默认情况下，该函数不会在终止密码子处停止翻译：

```
>>> Seq.translate('AUGCCGUAAUCU')
'MP*S'
```

如果你在 REPL 中阅读 `help(Seq.translate)`，会发现 `to_stop` 选项可以将其更改为 Rosalind 挑战所期望的版本：

```
>>> Seq.translate('AUGCCGUAAUCU', to_stop=True)
'MP'
```

以下是我如何将所有内容整合在一起：

```
def main() -> None:
    args = get_args()
    print(Seq.translate(args.rna, to_stop=True))
```

这是我推荐的解决方案，因为它依赖于广泛使用的 Biopython 模块。虽然探索如何手动编写解决方案既有趣又有启发性，但使用由专业开发团队编写和测试的现有代码是更好的实践。

# 基准测试

哪个解决方案最快？我可以使用在第 4 章中介绍的 `hyperfine` 基准测试程序来比较程序的运行时间。由于这是一个非常短的程序，我决定每个程序至少运行 1,000 次，如仓库中的 `bench.sh` 程序所述。

尽管第二个解决方案运行最快，可能比 Biopython 版本快 1.5 倍，但我仍然推荐使用后者，因为这是一个经过充分文档化和测试的模块，在社区中广泛使用。

# 进一步探索

添加一个 `--frame-shift` 参数，默认值为 `0`，允许值为 `0-2`（包含）。使用移码从 RNA 的替代位置开始读取。

# 回顾

本章的重点实际上是关于如何编写、测试和组合函数来解决手头的问题。我编写了函数来查找序列中的密码子并翻译 RNA。然后我展示了如何使用高阶函数来组合其他函数，最后，我使用了 Biopython 中的现成函数。

*   K-mer 是序列中所有长度为 *k* 的子序列。

*   密码子是在特定框架中不重叠的 3-mer。

*   字典作为查找表很有用，例如用于将密码子翻译为氨基酸。

*   `for` 循环、列表推导式和 `map()` 都是将一个序列转换为另一个序列的方法。

*   `takewhile()` 函数类似于 `filter()` 函数，都基于谓词或值的测试从序列中接受值。

*   `partial()` 函数允许对函数的参数进行部分应用。

*   `Bio.Seq.translate()` 函数将 RNA 序列翻译为蛋白质序列。

# 第 8 章. 在 DNA 中查找基序：探索序列相似性

在[Rosalind SUBS 挑战](https://oreil.ly/hoUhB)中，我将搜索一个序列在另一个序列中的任何出现。共享的子序列可能代表保守元素，如标记、基因或调控序列。两个生物体之间的保守序列可能暗示某些遗传或趋同性状。我将探索如何使用 Python 中的 `str`（字符串）类编写解决方案，并将字符串与列表进行比较。然后我将探索如何使用高阶函数来表达这些想法，并继续我在第 7 章中开始的关于 k-mer 的讨论。最后，我将展示正则表达式如何查找模式，并指出重叠匹配的问题。

在本章中，我将演示：

*   如何使用 `str.find()`、`str.index()` 和字符串切片

*   如何使用集合创建元素的唯一集合

*   如何组合高阶函数

*   如何使用 k-mer 查找子序列

*   如何使用正则表达式查找可能重叠的序列

# 开始

本章的代码和测试位于 *08_subs*。我建议你首先将第一个解决方案复制到程序 `subs.py` 并请求帮助：

```
$ cd 08_subs/
$ cp solution1_str_find.py subs.py
$ ./subs.py -h
usage: subs.py [-h] seq subseq

Find subsequences

positional arguments:
  seq         Sequence
  subseq      subsequence

optional arguments:
  -h, --help  show this help message and exit
```

程序应报告子序列在序列中可以找到的起始位置。如图 8-1 所示，子序列 *ATAT* 可以在序列 *GATATATGCATATACTT* 的位置 2、4 和 10 找到：

```
$ ./subs.py GATATATGCATATACTT ATAT
2 4 10
```

![mpfb 0801](img/mpfb_0801.png)

###### 图 8-1. 子序列 *ATAT* 可以在位置 2、4 和 10 找到

运行测试以了解预期内容，然后从头开始编写你的程序：

```
$ new.py -fp 'Find subsequences' subs.py
Done, see new script "subs.py".
```

以下是我如何定义程序的参数：



```
class Args(NamedTuple): 
    """ 命令行参数 """
    seq: str
    subseq: str

def get_args() -> Args: 
    """ 获取命令行参数 """

    parser = argparse.ArgumentParser(
        description='查找子序列',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('seq', metavar='seq', help='序列')

    parser.add_argument('subseq', metavar='subseq', help='子序列')

    args = parser.parse_args()

    return Args(args.seq, args.subseq) 
```

![1](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO1-1)

`Args`类将有两个字符串字段：`seq`和`subseq`。

![2](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO1-2)

该函数返回一个`Args`对象。

![3](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO1-3)

使用`Args`打包并返回参数。

让你的`main()`函数打印序列和子序列：

```
def main() -> None:
    args = get_args()
    print(f'sequence = {args.seq}')
    print(f'subsequence = {args.subseq}')
```

使用预期输入运行程序，并验证它是否正确打印了参数：

```
$ ./subs.py GATATATGCATATACTT ATAT
sequence = GATATATGCATATACTT
subsequence = ATAT
```

现在你有了一个应该能通过前两个测试的程序。如果你认为可以自己完成，请继续；否则，我将向你展示一种在另一个字符串中查找位置的方法。

## 查找子序列

为了演示如何查找子序列，我将首先在 REPL 中定义以下序列和子序列：

```
>>> seq = 'GATATATGCATATACTT'
>>> subseq = 'ATAT'
```

我可以使用`in`来确定一个序列是否是另一个序列的子集。这也适用于列表、集合或字典的键：

```
>>> subseq in seq
True
```

这是个好信息，但它没有告诉我字符串可以在*哪里*找到。幸运的是，有`str.find()`函数，它指出`subseq`可以从索引 1（即第二个字符）开始找到：

```
>>> seq.find(subseq)
1
```

我从 Rosalind 的描述中知道答案应该是 2、4 和 10。我刚刚找到了 2，那么如何找到下一个呢？我不能再次调用同一个函数，因为我会得到相同的答案。我需要进一步查看序列。也许`help(str.find)`会有些用处？

```
>>> help(str.find)
find(...)
    S.find(sub[, start[, end]]) -> int

    Return the lowest index in S where substring sub is found,
    such that sub is contained within S[start:end].  Optional
    arguments start and end are interpreted as in slice notation.

    Return -1 on failure.
```

看来我可以指定一个*start*位置。我将使用比第一个子序列被找到的位置大 1 的位置，即 1，所以从 2 开始：

```
>>> seq.find(subseq, 2)
3
```

很好。这是下一个答案——嗯，4 是下一个答案，但你明白我的意思。我将再次尝试，这次从 4 开始：

```
>>> seq.find(subseq, 4)
9
```

这是我期望的最后一个值。如果我尝试使用起始位置 10 会怎样？如文档所示，这将返回`-1`，表示子序列无法找到：

```
>>> seq.find(subseq, 10)
-1
```

你能想出一种方法来遍历序列，记住子序列最后被找到的位置，直到它无法被找到吗？

另一种选择是使用`str.index()`，但仅当子序列存在时：

```
>>> if subseq in seq:
...     seq.index(subseq)
...
1
```

要找到下一个出现，你可以使用最后已知的位置对序列进行切片。你必须将这个位置添加到起始位置，但你本质上是在做同样的操作，即进一步查看序列以查找子序列是否存在以及在哪里：

```
>>> if subseq in seq[2:]:
...     seq.index(subseq[2:])
...
1
```

如果你阅读**`help(str.index)`**，你会看到，与`str.find()`类似，该函数接受第二个可选的起始位置索引：

```
>>> if subseq in seq[2:]:
...     seq.index(subseq, 2)
...
3
```

第三种方法是使用 k-mers。如果子序列存在，那么根据定义它是一个 k-mer，其中*k*是子序列的长度。使用你在第 7 章中的代码从序列中提取所有 k-mers 及其位置，并记下与子序列匹配的 k-mers 的位置。

最后，由于我正在寻找文本模式，我可以使用正则表达式。在第 5 章中，我使用了`re.findall()`函数来查找 DNA 中所有的*G*s 和*C*s。我可以类似地使用此方法来查找序列中所有的子序列：

```
>>> import re
>>> re.findall(subseq, seq)
['ATAT', 'ATAT']
```

这似乎有几个问题。一个是我只返回了两个子序列，而我知道有三个。另一个问题是这没有提供关于匹配在*哪里*被找到的信息。别担心，`re.finditer()`函数解决了第二个问题：

```
>>> list(re.finditer(subseq, seq))
[<re.Match object; span=(1, 5), match='ATAT'>,
 <re.Match object; span=(9, 13), match='ATAT'>]
```

现在很明显它找到了第一个和最后一个子序列。为什么它没有找到第二个实例？事实证明正则表达式不能很好地处理重叠模式，但对搜索模式的一些修改可以解决这个问题。我将把它留给你和一些互联网搜索，看看你是否能想出一个解决方案。

我提出了四种不同的方法来解决这个问题。看看你是否能用每种方法编写解决方案。重点是探索 Python 的各个角落，存储可能在未来编写的某个程序中具有决定性作用的美味小技巧和窍门。花几个小时或几天时间来解决这个问题是可以的。坚持下去，直到你有通过`pytest`和`make test`的解决方案。

# 解决方案

所有解决方案都共享之前显示的`get_args()`。

## 解决方案 1：使用 str.find()方法

这是我使用`str.find()`方法的第一个解决方案：

```
def main() -> None:
    args = get_args()
    last = 0 
    found = [] 
    while True: 
        pos = args.seq.find(args.subseq, last) 
        if pos == -1: 
            break
        found.append(pos + 1) 
        last = pos + 1 

    print(*found) 
```

![1](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO2-1)

将`last`位置初始化为`0`，即序列的起始位置。

![2](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO2-2)

初始化一个列表来保存找到子序列的所有位置。

![3](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO2-3)

使用`while`创建一个无限循环。

![4](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO2-4)

使用`str.find()`通过最后已知的位置查找子序列。

![5](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO2-5)

如果返回`-1`，则子序列未找到，因此退出循环。

![6](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO2-6)

将比索引大 1 的值附加到已找到位置的列表中。

![7](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO2-7)

用比找到的索引大 1 的值更新最后已知的位置。




![8](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO2-8)

使用 `*` 打印找到的位置，将列表展开为元素。该函数将使用空格分隔多个值。

此解决方案启用了跟踪子序列*最后*一次被找到的位置。我将其初始化为 `0`：

```
>>> last = 0
```

我将其与 `str.find()` 一起使用，从最后已知的位置开始查找子序列：

```
>>> seq = 'GATATATGCATATACTT'
>>> subseq = 'ATAT'
>>> pos = seq.find(subseq, last)
>>> pos
1
```

只要 `seq.find()` 返回的值不是 `-1`，我就将最后位置更新为加一，以便从下一个字符开始搜索：

```
>>> last = pos + 1
>>> pos = seq.find(subseq, last)
>>> pos
3
```

再次调用该函数找到最后一个实例：

```
>>> last = pos + 1
>>> pos = seq.find(subseq, last)
>>> pos
9
```

最后，`seq.find()` 返回 `-1`，表示该模式已无法找到：

```
>>> last = pos + 1
>>> pos = seq.find(subseq, last)
>>> pos
-1
```

对于有 C 编程语言背景的人来说，这个解决方案会立即被理解。这是一种非常*命令式*的方法，包含大量用于更新算法状态的详细逻辑。*状态*是指程序中的数据随时间变化的方式。例如，正确更新和使用最后已知的位置是使此方法工作的关键。后续的方法使用更少的显式编码。

## 解决方案 2：使用 `str.index()` 方法

下一个解决方案是使用最后已知位置对序列进行切片的变体：

```
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq 
    found = []
    last = 0
    while subseq in seq[last:]: 
        last = seq.index(subseq, last) + 1 
        found.append(last) 

    print(' '.join(map(str, found))) 
```

![1](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO3-1)

解包序列和子序列。

![2](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO3-2)

询问子序列是否出现在从最后找到的位置开始的序列切片中。只要此条件为真，`while` 循环就会执行。

![3](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO3-3)

使用 `str.index()` 获取子序列的起始位置。`last` 变量通过将子序列索引加 1 来更新，以创建下一个起始位置。

![4](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO3-4)

将此位置附加到已找到位置的列表中。

![5](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO3-5)

使用 `map()` 将所有找到的整数位置强制转换为字符串，然后用空格连接它们进行打印。

在这里，我再次依赖于跟踪子序列最后被找到的位置。我从位置 0 开始，即字符串的开头：

```
>>> last = 0
>>> if subseq in seq[last:]:
...     last = seq.index(subseq, last) + 1
...
>>> last
2
```

第一个解决方案中的 `while True` 循环是启动无限循环的常用方式。在这里，`while` 循环仅在子序列在序列切片中被找到时执行，这意味着我不必手动决定何时 `break` 出循环：

```
>>> last = 0
>>> found = []
>>> while subseq in seq[last:]:
...     last = seq.index(subseq, last) + 1
...     found.append(last)
...
>>> found
[2, 4, 10]
```

在这种情况下，找到的位置是整数值的列表。在第一个解决方案中，我使用了 `*found` 来展开列表，并依赖 `print()` 将值强制转换为字符串并用空格连接它们。如果我尝试使用 `str.join()` 从 `found` 创建一个新字符串，我会遇到问题。`str.join()` 函数将多个*字符串*连接成一个字符串，因此当您给它非字符串值时会引发异常：

```
>>> ' '.join(found)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: sequence item 0: expected str instance, int found
```

我可以使用列表推导式，使用 `str()` 函数将每个数字 `n` 转换为字符串：

```
>>> ' '.join([str(n) for n in found])
'2 4 10'
```

这也可以使用 `map()` 来编写：

```
>>> ' '.join(map(lambda n: str(n), found))
'2 4 10'
```

我可以完全省略 `lambda`，因为 `str()` 函数期望一个参数，而 `map()` 会自然地将 `found` 中的每个值作为参数提供给 `str()`。这是我将整数列表转换为字符串列表的首选方式：

```
>>> ' '.join(map(str, found))
'2 4 10'
```

## 解决方案 3：纯函数式方法

下一个解决方案结合了许多前面的想法，使用纯函数式方法。首先，考虑前两个解决方案中用于将非负值附加到 `found` 列表的 `while` 循环。这听起来像是列表推导式可以做的事情吗？要迭代的值范围包括从 0 到序列末尾减去子序列长度的所有位置 `n`：

```
>>> r = range(len(seq) - len(subseq))
>>> [n for n in r]
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
```

列表推导式可以将这些值与 `str.find()` 一起使用，从每个位置 `n` 开始在序列中搜索子序列。从位置 0 和 1 开始，子序列可以在索引 1 处找到。从位置 2 和 3 开始，子序列可以在索引 3 处找到。这一直持续到 `-1` 表示子序列在那些位置 `n` 不存在：

```
>>> [seq.find(subseq, n) for n in r]
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9, -1, -1, -1]
```

我只想要非负值，所以我使用 `filter()` 来移除它们：

```
>>> list(filter(lambda n: n >= 0, [seq.find(subseq, n) for n in r]))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

这也可以通过反转 `lambda` 中的比较来编写：

```
>>> list(filter(lambda n: 0 <= n, [seq.find(subseq, n) for n in r]))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

我向您展示这个是因为我想将 `partial()` 与 `operator.le()`（小于或等于）函数一起使用，因为我不喜欢 `lambda` 表达式：

```
>>> from functools import partial
>>> import operator
>>> ok = partial(operator.le, 0)
>>> list(filter(ok, [seq.find(subseq, n) for n in r]))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

我想将列表推导式更改为 `map()`：

```
>>> list(filter(ok, map(lambda n: seq.find(subseq, n), r)))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

但同样，我想通过使用 `partial()` 来摆脱 `lambda`：

```
>>> find = partial(seq.find, subseq)
>>> list(filter(ok, map(find, r)))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

我可以使用 `set()` 来获取一个唯一的列表：

```
>>> set(filter(ok, map(find, r)))
{1, 3, 9}
```

这些几乎是正确的值，但它们是*索引*位置，从零开始。我需要将值加一，所以我可以创建一个加 1 的函数，并使用 `map()` 应用它：

```
>>> add1 = partial(operator.add, 1)
>>> list(map(add1, set(filter(ok, map(find, r)))))
[2, 4, 10]
```

在这些有限的示例中，结果是正确排序的；然而，永远不能依赖集合中值的顺序。我必须使用 `sorted()` 函数来确保它们按数字正确排序：

```
>>> sorted(map(add1, set(filter(ok, map(find, r)))))
[2, 4, 10]
```

最后，我需要打印这些值，它们仍然是一个整数列表：

```
>>> print(sorted(map(add1, set(filter(ok, map(find, r))))))
[2, 4, 10]
```

这几乎正确。与第一个解决方案一样，我需要展开结果，以便 `print()` 能够看到各个元素：




```
>>> print(*sorted(map(add1, set(filter(ok, map(find, r))))))
2 4 10
```

这有很多右括号。这段代码开始看起来有点像 Lisp。如果你将所有这些想法结合起来，最终会得到与命令式解决方案相同的答案，但现在只通过组合函数来实现：

```python
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq 
    r = list(range(len(seq) - len(subseq))) 
    ok = partial(operator.le, 0) 
    find = partial(seq.find, subseq) 
    add1 = partial(operator.add, 1) 
    print(*sorted(map(add1, set(filter(ok, map(find, r)))))) 
```

![1](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO4-1)

解包序列和子序列。

![2](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO4-2)

生成一个数字范围，其长度等于序列长度减去子序列长度。

![3](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO4-3)

创建一个部分 `ok()` 函数，当给定数字大于或等于 `0` 时返回 `True`。

![4](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO4-4)

创建一个部分 `find()` 函数，当提供起始参数时，将在序列中查找子序列。

![5](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO4-5)

创建一个部分 `add1()` 函数，该函数将返回比参数大一的值。

![6](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO4-6)

将范围中的所有数字应用于 `find()` 函数，过滤掉负值，使用 `set()` 函数使结果唯一，将值加一，并在打印前对数字进行排序。

这个解决方案只使用*纯*函数，对于有 Haskell 编程语言背景的人来说应该相当容易理解。如果它对你来说像是一团混乱，我建议你在 REPL 中花些时间研究每个部分，直到你理解所有这些函数如何完美地结合在一起。

## 解决方案 4：使用 K-mers

我提到过你可以尝试使用 k-mers 来找到答案，我在第 7 章中展示过。如果子序列存在于序列中，那么它必须是一个 k-mer，其中 *k* 等于子序列的长度：

```python
>>> seq = 'GATATATGCATATACTT'
>>> subseq = 'ATAT'
>>> k = len(subseq)
>>> k
4
```

以下是序列中所有的 4-mers：

```python
>>> kmers = [seq[i:i + k] for i in range(len(seq) - k + 1)]
>>> kmers
['GATA', 'ATAT', 'TATA', 'ATAT', 'TATG', 'ATGC', 'TGCA', 'GCAT', 'CATA',
 'ATAT', 'TATA', 'ATAC', 'TACT', 'ACTT']
```

以下是与我正在寻找的子序列相同的 4-mers：

```python
>>> list(filter(lambda s: s == subseq, kmers))
['ATAT', 'ATAT', 'ATAT']
```

我需要知道位置以及 k-mers。`enumerate()` 函数将返回序列中所有元素的索引和值。以下是前四个：

```python
>>> kmers = list(enumerate([seq[i:i + k] for i in range(len(seq) - k + 1)]))
>>> kmers[:4]
[(0, 'GATA'), (1, 'ATAT'), (2, 'TATA'), (3, 'ATAT')]
```

我可以将其与 `filter()` 一起使用，但现在 `lambda` 接收的是索引和值的元组，因此我需要查看第二个字段（位于索引 1）：

```python
>>> list(filter(lambda t: t[1] == subseq, kmers))
[(1, 'ATAT'), (3, 'ATAT'), (9, 'ATAT')]
```

我真正关心的是获取匹配 k-mers 的索引。我可以使用带有 `if` 表达式的 `map()` 重写这个，当匹配时返回索引位置，否则返回 `None`：

```python
>>> list(map(lambda t: t[0] if t[1] == subseq else None, kmers))
[None, 1, None, 3, None, None, None, None, None, 9, None, None, None, None]
```

我感到沮丧的是，标准的 `map()` 函数只能向 `lambda` 传递一个值。我需要某种方式来展开元组，比如 `*t`，将其转换为两个值。幸运的是，我研究了 `itertools` 模块文档并找到了 `starmap()` 函数，之所以这样命名是因为它会在 `lambda` 参数上添加一个*星号*来展开它。这允许我将像 `(0, 'GATA')` 这样的元组值解包为索引值为 `0` 的变量 `i` 和值为 `'GATA'` 的变量 `kmer`。有了这些，我可以将 `kmer` 与子序列进行比较，并且还可以将索引（`i`）加 1：

```python
>>> from itertools import starmap
>>> list(starmap(lambda i, kmer: i + 1 if kmer == subseq else None, kmers))
[None, 2, None, 4, None, None, None, None, None, 10, None, None, None, None]
```

这可能看起来是一个奇怪的选择，直到我向你展示 `filter()`，如果为 `lambda` 传递 `None`，它将使用每个值的真实性，因此 `None` 值将被排除。因为这行代码变得相当长，我将为 `map()` 编写函数 `f()` 并放在单独的行上：

```python
>>> f = lambda i, kmer: i + 1 if kmer == subseq else None
>>> list(filter(None, starmap(f, kmers)))
[2, 4, 10]
```

我可以使用命令式技术表达 k-mer 解决方案：

```python
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq
    k = len(subseq) 
    kmers = [seq[i:i + k] for i in range(len(seq) - k + 1)] 
    found = [i + 1 for i, kmer in enumerate(kmers) if kmer == subseq] 
    print(*found) 
```

![1](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO5-1)

查找 k-mers 时，`k` 是子序列的长度。

![2](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO5-2)

使用列表推导式从序列中生成所有 k-mers。

![3](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO5-3)

遍历所有 k-mers 的索引和值，其中 k-mer 等于子序列。返回比索引位置大一的值。

![4](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO5-4)

打印找到的位置。

我也可以使用纯函数式技术表达这些想法。注意 `mypy` 坚持要求 `found` 变量的类型注解：

```python
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq
    k = len(subseq)
    kmers = enumerate(seq[i:i + k] for i in range(len(seq) - k + 1)) 
    found: Iterator[int] = filter( 
        None, starmap(lambda i, kmer: i + 1 if kmer == subseq else None, kmers))
    print(*found) 
```

![1](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO6-1)

生成 k-mers 的枚举列表。

![2](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO6-2)

选择那些等于子序列的 k-mers 的位置。

![3](img/#ch08.html_co_find_a_motif_in_dna___span_class__keep_together__exploring_sequence_similarity__span__CO6-3)

打印结果。

我发现命令式版本更容易阅读，但建议你使用你觉得最直观的任何一种。无论你偏好哪种解决方案，有趣的一点是 k-mers 在许多情况下可能非常有用，例如用于部分序列比较。

## 解决方案 5：使用正则表达式查找重叠模式



到目前为止，我一直在编写相当复杂的解决方案来查找字符串中的字符模式。这正是正则表达式的领域，因此手动编写解决方案有点愚蠢。我在本章前面已经展示过，`re.finditer()` 函数不会查找重叠的匹配项，因此当我知道有三个匹配时，它只返回两个结果：

```
>>> import re
>>> list(re.finditer(subseq, seq))
[<re.Match object; span=(1, 5), match='ATAT'>,
 <re.Match object; span=(9, 13), match='ATAT'>]
```

我将向你展示这个解决方案其实相当简单，但我想强调的是，直到我搜索了互联网，我才知道这个解决方案。找到答案的关键在于知道使用什么搜索词——类似 *regex overlapping patterns* 这样的词会返回几个有用的结果。这个题外话的要点是，没有人知道所有的答案，你将不断地寻找你甚至不知道存在的问题的解决方案。重要的不是你知道什么，而是你能学到什么。

问题在于正则表达式引擎在匹配时会*消耗*字符串。也就是说，一旦引擎匹配了第一个 *ATAT*，它就会从匹配的末尾重新开始搜索。解决方案是使用语法 `?=(<`*`pattern`*`>)` 将搜索模式包装在*前向断言*中，这样引擎就不会消耗匹配的字符串。请注意，这是一个*正向*前向断言；还有*负向*前向断言以及正向和负向的后向断言。

因此，如果子序列是 *ATAT*，那么我希望模式是 `?=(ATAT)`。现在的问题是，正则表达式引擎不会*保存*匹配——我只是告诉它查找这个模式，但没有告诉它对找到的文本做任何事情。我需要进一步将断言包装在括号中以创建一个*捕获组*：

```
>>> list(re.finditer('(?=(ATAT))', 'GATATATGCATATACTT'))
[<re.Match object; span=(1, 1), match=''>,
 <re.Match object; span=(3, 3), match=''>,
 <re.Match object; span=(9, 9), match=''>]
```

我可以对这个迭代器使用列表推导式，在每个 `re.Match` 对象上调用 `match.start()` 函数，并加 1 来修正位置：

```
>>> [match.start() + 1 for match in re.finditer(f'(?=({subseq}))', seq)]
[2, 4, 10]
```

以下是我建议的解决此问题的最佳方案：

```
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq
    print(*[m.start() + 1 for m in re.finditer(f'(?=({subseq}))', seq)])
```

# 基准测试

对我来说，看看哪个解决方案运行得最快总是很有趣的。我将再次使用 `hyperfine` 来运行每个版本 1,000 次：

```
$ hyperfine -m 1000 -L prg ./solution1_str_find.py,./solution2_str_index.py,\
./solution3_functional.py,./solution4_kmers_functional.py,\
./solution4_kmers_imperative.py,./solution5_re.py \
'{prg} GATATATGCATATACTT ATAT' --prepare 'rm -rf __pycache__'
...
Summary
  './solution2_str_index.py GATATATGCATATACTT ATAT' ran
    1.01 ± 0.11 times faster than
        './solution4_kmers_imperative.py GATATATGCATATACTT ATAT'
    1.02 ± 0.14 times faster than
        './solution5_re.py GATATATGCATATACTT ATAT'
    1.02 ± 0.14 times faster than
        './solution3_functional.py GATATATGCATATACTT ATAT'
    1.03 ± 0.13 times faster than
        './solution4_kmers_functional.py GATATATGCATATACTT ATAT'
    1.09 ± 0.18 times faster than
        './solution1_str_find.py GATATATGCATATACTT ATAT'
```

在我看来，这些差异并不显著，不足以让我仅仅基于性能来做出选择。我的偏好是使用正则表达式，因为它们是专门设计用来查找文本模式的。

# 进一步探索

扩展程序以查找子序列*模式*。例如，你可以搜索简单的序列重复（也称为 *SSRs* 或微卫星），如 `GA(26)`，这意味着“*GA* 重复 26 次”。或者像 `(GA)15GT(GA)2` 这样的重复，意思是“*GA* 重复 15 次，后跟 *GT*，再后跟 *GA* 重复 2 次”。此外，考虑如何查找使用 第 1 章 中提到的 IUPAC 代码表示的子序列。例如，*R* 代表 *A* 或 *G*，因此 *ARC* 可以匹配序列 *AAC* 和 *AGC*。

# 复习

本章要点：

*   `str.find()` 和 `str.index()` 方法可以确定子序列是否存在于给定字符串中。

*   集合可用于创建元素的唯一集合。

*   根据定义，k-mers 是子序列，并且提取和比较相对较快。

*   正则表达式可以通过使用前向断言结合捕获组来查找重叠序列。

# 第 9 章. 重叠图：使用共享 K-mers 进行序列组装

*图*是一种用于表示对象之间成对关系的结构。如 [Rosalind GRPH 挑战](https://oreil.ly/kDu52) 中所述，本练习的目标是找到可以使用一个序列的末尾与另一个序列的开头的重叠进行连接的序列对。这在实际应用中可以将短的 DNA 读段连接成更长的连续序列（*contigs*）甚至整个基因组。首先，我只关心连接两个序列，但程序的第二个版本将使用图结构，可以连接任意数量的序列以近似完整的组装。在此实现中，用于连接序列的重叠区域要求是精确匹配。现实世界的组装器必须允许重叠序列的大小和组成存在差异。

你将学习：

*   如何使用 k-mers 创建重叠图

*   如何将运行时消息记录到文件

*   如何使用 `collections.defaultdict()`

*   如何使用集合交集查找集合之间的公共元素

*   如何使用 `itertools.product()` 创建列表的笛卡尔积

*   如何使用 `iteration_utilities.starfilter()` 函数

*   如何使用 Graphviz 建模和可视化图结构

# 开始

本练习的代码和测试位于 *09_grph* 目录中。首先，将其中一个解决方案复制到程序 `grph.py` 并请求使用帮助：

```
$ cd 09_grph/
$ cp solution1.py grph.py
$ ./grph.py -h
usage: grph.py [-h] [-k size] [-d] FILE

Overlap Graphs

positional arguments:
  FILE                  FASTA file 

optional arguments:
  -h, --help            show this help message and exit
  -k size, --overlap size
                        Size of overlap (default: 3) 
  -d, --debug           Debug (default: False) 
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO1-1)

位置参数是必需的 FASTA 格式序列文件。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO1-2)

`-k` 选项控制重叠字符串的长度，默认为 `3`。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO1-3)

这是一个*标志*或布尔参数。当参数存在时，其值为 `True`，否则为 `False`。

Rosalind 页面上显示的示例输入也是第一个示例输入文件的内容：

```
$ cat tests/inputs/1.fa
>Rosalind_0498
AAATAAA
>Rosalind_2391
AAATTTT
>Rosalind_2323
TTTTCCC
>Rosalind_0442
AAATCCC
>Rosalind_5013
GGGTGGG
```

Rosalind 问题总是假设重叠窗口为三个碱基。我认为没有理由将此参数硬编码，因此我的版本包含一个 `k` 参数来表示重叠窗口的大小。例如，当 `k` 为默认值 `3` 时，可以连接三对序列：

```
$ ./grph.py tests/inputs/1.fa
Rosalind_2391 Rosalind_2323
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```




图 9-1 展示了这些序列如何通过三个共同的碱基重叠。

![mpfb 0901](img/mpfb_0901.png)

###### 图 9-1. 三对序列在连接 3-mer 时形成重叠图

如图 9-2 所示，当重叠窗口增加到四个碱基时，这些序列对中只有一对可以连接：

```
$ ./grph.py -k 4 tests/inputs/1.fa
Rosalind_2391 Rosalind_2323
```

![mpfb 0902](img/mpfb_0902.png)

###### 图 9-2. 在连接 4-mer 时，只有一对序列形成重叠图

最后，`--debug` 选项是一个*标志*，它是一个布尔参数，当参数存在时值为 `True`，否则为 `False`。当存在时，此选项指示程序将运行时日志消息打印到当前工作目录中名为 *.log* 的文件。这不是 Rosalind 挑战的要求，但我认为了解如何记录消息很重要。要查看其实际效果，请使用该选项运行程序：

```
$ ./grph.py tests/inputs/1.fa --debug
Rosalind_2391 Rosalind_2323
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

`--debug` 标志可以放在位置参数之前或之后，`argparse` 将正确解释其含义。其他参数解析器要求所有选项和标志都放在位置参数之前。*Vive la différence.*

现在应该有一个 *.log* 文件，包含以下内容，其含义稍后会变得更加清晰：

```
$ cat .log
DEBUG:root:STARTS
defaultdict(<class 'list'>,
            {'AAA': ['Rosalind_0498', 'Rosalind_2391', 'Rosalind_0442'],
             'GGG': ['Rosalind_5013'],
             'TTT': ['Rosalind_2323']})
DEBUG:root:ENDS
defaultdict(<class 'list'>,
            {'AAA': ['Rosalind_0498'],
             'CCC': ['Rosalind_2323', 'Rosalind_0442'],
             'GGG': ['Rosalind_5013'],
             'TTT': ['Rosalind_2391']})
```

一旦你理解了你的程序应该如何工作，就从一个新的 `grph.py` 程序开始：

```
$ new.py -fp 'Overlap Graphs' grph.py
Done, see new script "grph.py".
```

以下是我定义和验证参数的方式：

```
from typing import List, NamedTuple, TextIO

class Args(NamedTuple): 
    """ Command-line arguments """
    file: TextIO
    k: int
    debug: bool

# --------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Overlap Graphs',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', 
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        help='FASTA file')

    parser.add_argument('-k', 
                        '--overlap',
                        help='Size of overlap',
                        metavar='size',
                        type=int,
                        default=3)

    parser.add_argument('-d', '--debug', help='Debug', action='store_true') 

    args = parser.parse_args()

    if args.overlap < 1: 
        parser.error(f'-k "{args.overlap}" must be > 0') 

    return Args(args.file, args.overlap, args.debug) 
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO2-1)

`Args` 类包含三个字段：一个 `file`，它是一个文件句柄；一个 `k`，它应该是一个正整数；以及 `debug`，它是一个布尔值。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO2-2)

使用 `argparse.FileType` 确保这是一个可读的文本文件。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO2-3)

定义一个默认值为 `3` 的整数参数。

![4](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO2-4)

定义一个布尔标志，当存在时将存储 `True` 值。

![5](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO2-5)

检查 `k`（重叠）值是否为负数。

![6](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO2-6)

使用 `parser.error()` 终止程序并生成有用的错误消息。

![7](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO2-7)

返回已验证的参数。

我想强调一下，这些行中发生了多少事情以确保程序的参数正确。参数值应在程序启动后*尽快*进行验证。我遇到过太多程序，例如，从不验证文件参数，然后在程序深处尝试打开一个不存在的文件，最终抛出一个普通人无法调试的晦涩异常。如果你想要*可重现*的程序，首要任务是记录和验证所有参数。

将你的 `main()` 修改为以下内容：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

使用第一个测试输入文件运行你的程序，并验证你看到以下内容：

```
$ ./grph.py tests/inputs/1.fa
tests/inputs/1.fa
```

尝试使用无效的 `k` 值和文件输入运行你的程序，然后运行 `pytest` 以验证你的程序是否通过了前四个测试。失败的测试期望三对可以连接的序列 ID，但程序打印了输入文件的名称。在我讨论如何创建重叠图之前，我想介绍*日志记录*，因为这对于调试程序非常有用。

## 使用 STDOUT、STDERR 和日志记录管理运行时消息

我已经展示了如何将字符串和数据结构打印到控制台。你刚刚通过打印输入文件名来验证程序是否正常工作。在编写和调试程序时打印此类消息，可能被戏称为*日志驱动开发*。这是一种简单有效的调试程序方法，已有数十年历史。^(1)

默认情况下，`print()` 会将消息发送到 `STDOUT`（*标准输出*），Python 使用 `sys.stdout` 表示。我可以使用 `print()` 函数的 `file` 选项，通过指定 `sys.stderr` 将其更改为 `STDERR`（*标准错误*）。考虑以下 Python 程序：

```
$ cat log.py
#!/usr/bin/env python3

import sys

print('This is STDOUT.') 
print('This is also STDOUT.', file=sys.stdout) 
print('This is STDERR.', file=sys.stderr) 
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO3-1)

默认的 `file` 值是 `STDOUT`。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO3-2)

我可以使用 `file` 选项指定标准输出。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO3-3)

这将把消息打印到标准错误。

当我运行它时，似乎所有输出都打印到了标准输出：

```
$ ./log.py
This is STDOUT.
This is also STDOUT.
This is STDERR.
```

在 `bash` shell 中，我可以使用文件重定向 `>` 分隔和捕获这两个流。标准输出可以使用文件句柄 1 捕获，标准错误使用 2。如果你运行以下命令，你应该在控制台上看不到任何输出：

```
$ ./log.py 1>out 2>err
```

现在应该有两个新文件，一个名为 *out*，包含打印到标准输出的两行：

```
$ cat out
This is STDOUT.
This is also STDOUT.
```

另一个名为 *err*，包含打印到标准错误的一行：




```
$ cat err
This is STDERR.
```

仅仅知道如何打印和捕获这两个文件句柄，可能就足以满足你的调试需求。然而，有时你可能需要比两个更多的打印级别，并且你可能希望从代码中控制这些消息的写入位置，而不是通过 shell 重定向。这时就需要引入 *日志记录*，一种控制运行时消息是否打印、何时打印、如何打印以及打印到何处的方法。Python 的 `logging` 模块可以处理所有这些，所以首先导入这个模块：

```python
import logging
```

对于这个程序，如果存在 `--debug` 标志，我将把调试消息打印到一个名为 `.log` 的文件（在当前工作目录中）。将你的 `main()` 修改为：

```python
def main() -> None:
    args = get_args()

    logging.basicConfig( 
        filename='.log', 
        filemode='w', 
        level=logging.DEBUG if args.debug else logging.CRITICAL) 

    logging.debug('input file = "%s"', args.file.name) 
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO4-1)

这将 *全局* 影响所有后续对 `logging` 模块函数的调用。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO4-2)

所有输出都将写入当前工作目录中的 `.log` 文件。我选择以点开头的文件名，这样它通常会被隐藏。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO4-3)

输出文件将以 `w`（*写入*）选项打开，这意味着每次运行时它都会被 *覆盖*。使用 `a` 模式进行 *追加*，但请注意，文件会随着每次运行而增长，除非你手动删除，否则它永远不会被截断或移除。

![4](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO4-4)

这设置了最低日志级别（参见 表 9-1）。任何低于设定级别的消息都将被忽略。

![5](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO4-5)

当日志级别设置为 `DEBUG` 或更高时，使用 `logging.debug()` 函数将消息打印到日志文件。

在前面的例子中，我使用了较旧的 `printf()` 风格格式化来调用 `logging.debug()`。占位符用符号表示，例如 `%s` 表示字符串，要替换的值作为参数传递。你也可以使用 `str.format()` 和 f-string 来格式化日志消息，但 `pylint` 可能会建议你使用 `printf()` 风格。

日志记录的一个关键概念是日志级别的概念。如 表 9-1 所示，*critical* 级别是最高的，而 *debug* 级别是最低的（*notset* 级别有其特殊性）。要了解更多，我建议你在 REPL 中阅读 `help(logging)` 或 [该模块的在线文档](https://oreil.ly/bWgOp)。对于这个程序，我将只使用最低（debug）设置。当存在 `--debug` 标志时，日志级别设置为 `logging.DEBUG`，所有传递给 `logging.debug()` 的消息都会打印在日志文件中。当标志不存在时，日志级别设置为 `logging.CRITICAL`，只有通过 `logging.critical()` 记录的消息才会通过。你可能认为我应该使用 `logging.NOTSET` 值，但请注意它低于 `logging.DEBUG`，因此所有调试消息都会通过。

表 9-1. Python `logging` 模块中可用的日志级别

| 级别 | 数值 |
| --- | --- |
| CRITICAL | 50 |
| ERROR | 40 |
| WARNING | 30 |
| INFO | 20 |
| DEBUG | 10 |
| NOTSET | 0 |

要查看实际效果，按如下方式运行你的程序：

```
$ ./grph.py --debug tests/inputs/1.fa
```

程序似乎什么也没做，但现在应该有一个 `.log` 文件，内容如下：

```
$ cat .log
DEBUG:root:input file = "tests/inputs/1.fa"
```

再次运行程序，不带 `--debug` 标志，并注意 `.log` 文件是空的，因为它在打开时被覆盖了，但从未记录任何内容。如果你使用典型的基于打印的调试技术，那么你必须找到并移除（或注释掉）程序中的所有 `print()` 语句来关闭调试。相反，如果你使用 `logging.debug()`，那么你可以在调试级别记录日志的同时调试程序，然后部署你的程序时只记录关键消息。此外，你可以根据环境将日志消息写入不同的位置，所有这些都 *以编程方式* 在你的代码内部发生，而不是依赖 shell 重定向将日志消息放到正确的位置。

没有测试来确保你的程序创建日志文件。这只是为了向你展示如何使用日志记录。请注意，对 `logging.critical()` 和 `logging.debug()` 等函数的调用受 `logging` 模块的 *全局* 作用域控制。我通常不喜欢程序受全局设置控制，但这是我将做出的一个例外，主要是因为我别无选择。我鼓励你在代码中大量使用 `logging.debug()` 调用，以查看你可以生成什么样的输出。思考一下，当你在笔记本电脑上编写程序与将其部署到远程计算集群无人值守运行时，你如何使用日志记录。

## 寻找重叠

接下来的任务是读取输入 FASTA 文件。我首先在 第 5 章 中展示了如何操作。我将再次使用 `Bio.SeqIO` 模块来完成此操作，添加以下导入：

```python
from Bio import SeqIO
```

我可以将 `main()` 修改为以下内容（省略任何日志调用）：

```python
def main() -> None:
    args = get_args()

    for rec in SeqIO.parse(args.file, 'fasta'):
        print(rec.id, rec.seq)
```

然后在第一个输入文件上运行此程序以确保程序正常工作：

```
$ ./grph.py tests/inputs/1.fa
Rosalind_0498 AAATAAA
Rosalind_2391 AAATTTT
Rosalind_2323 TTTTCCC
Rosalind_0442 AAATCCC
Rosalind_5013 GGGTGGG
```

在每个练习中，我试图展示如何逻辑地、一步一步地编写程序。我希望你学会对程序进行非常小的更改，心中有一个最终目标，然后运行程序查看输出。你应该经常运行测试以查看需要修复的内容，并根据需要添加自己的测试。此外，考虑在程序运行良好时频繁提交，这样如果你最终破坏了它，可以回退。采取小步骤并经常运行程序是学习编码的关键要素。

现在思考一下如何从每个序列中获取第一个和最后一个 *k* 个碱基。你能使用我首先在 第 7 章 中展示的提取 k-mer 的代码吗？例如，尝试让你的程序打印以下内容：

```
$ ./grph.py tests/inputs/1.fa
Rosalind_0498 AAATAAA first AAA last AAA
Rosalind_2391 AAATTTT first AAA last TTT
Rosalind_2323 TTTTCCC first TTT last CCC
Rosalind_0442 AAATCCC first AAA last CCC
Rosalind_5013 GGGTGGG first GGG last GGG
```

思考哪些 *first* 字符串与哪些 *end* 字符串匹配。例如，序列 0498 以 *AAA* 结尾，序列 0442 以 *AAA* 开头。这些是可以连接成重叠图的序列。

将 `k` 的值更改为 `4`：

```
$ ./grph.py tests/inputs/1.fa -k 4
Rosalind_0498 AAATAAA first AAAT last TAAA
Rosalind_2391 AAATTTT first AAAT last TTTT
Rosalind_2323 TTTTCCC first TTTT last TCCC
Rosalind_0442 AAATCCC first AAAT last TCCC
Rosalind_5013 GGGTGGG first GGGT last TGGG
```

现在你可以看到，只有两个序列，2391 和 2323，可以通过它们的重叠序列 *TTTT* 连接。将 `k` 从 `1` 变化到 `10` 并检查首尾区域。你有足够的信息来编写解决方案吗？如果没有，让我们继续思考。

## 按重叠对序列进行分组



`for` 循环会逐个读取序列。在读取任意一个序列以查找起始和结束的重叠区域时，我必然没有足够的信息来判断哪些其他序列可以连接起来。我需要创建某种数据结构来保存*所有*序列的重叠区域。只有这样，我才能回头找出哪些序列可以连接。这触及了序列组装器的一个关键要素——大多数组装器需要海量内存来收集所有输入序列（可能有数百万到数十亿条）所需的全部信息。

我选择使用两个字典，一个用于*起始*区域，一个用于*结束*区域。我决定键是长度为 *k* 的序列，比如当 `k` 为 `3` 时，键可以是 *AAA*，而值则是共享该区域的序列 ID 列表。我可以使用值为 `k` 的字符串切片来提取这些前导和尾随序列：

```
>>> k = 3
>>> seq = 'AAATTTT'
>>> seq[:k] 
'AAA'
>>> seq[-k:] 
'TTT'
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO5-1)

前 `k` 个碱基的切片。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO5-2)

最后 `k` 个碱基的切片，使用负索引从序列末尾开始。

这些是 k-mer，我在上一章中使用过。它们不断出现，因此编写一个 `find_kmers()` 函数来从序列中提取 k-mer 是合理的。我将从定义函数签名开始：

```
def find_kmers(seq: str, k: int) -> List[str]: 
    """ Find k-mers in string """

    return [] 
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO6-1)

该函数将接受一个字符串（序列）和一个整数值 `k`，并返回一个字符串列表。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO6-2)

目前，返回空列表。

现在我编写一个测试来设想如何使用这个函数：

```
def test_find_kmers() -> None:
    """Test find_kmers"""

    assert find_kmers('', 1) == [] 
    assert find_kmers('ACTG', 1) == ['A', 'C', 'T', 'G'] 
    assert find_kmers('ACTG', 2) == ['AC', 'CT', 'TG']
    assert find_kmers('ACTG', 3) == ['ACT', 'CTG']
    assert find_kmers('ACTG', 4) == ['ACTG']
    assert find_kmers('ACTG', 5) == [] 
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO7-1)

传入空字符串作为序列，以确保函数返回空列表。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO7-2)

使用一个短序列检查所有 `k` 值。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO7-3)

对于长度为 4 的字符串，不存在 5-mer。

在继续阅读之前，请尝试编写你的版本。以下是我编写的函数：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """Find k-mers in string"""

    n = len(seq) - k + 1 
    return [] if n < 1 else [seq[i:i + k] for i in range(n)] 
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO8-1)

找出字符串 `seq` 中长度为 *k* 的子串数量 `n`。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO8-2)

如果 `n` 是负数，则返回空列表；否则，使用列表推导式返回 k-mer。

现在我有了一个便捷的方法来获取序列的前导和尾随 k-mer：

```
>>> from grph import find_kmers
>>> kmers = find_kmers('AAATTTT', 3)
>>> kmers
['AAA', 'AAT', 'ATT', 'TTT', 'TTT']
>>> kmers[0] 
'AAA'
>>> kmers[-1] 
'TTT'
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO9-1)

第一个元素是前导 k-mer。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO9-2)

最后一个元素是尾随 k-mer。

第一个和最后一个 k-mer 为我提供了字典键所需的重叠序列。我希望字典的值是共享这些 k-mer 的序列 ID 列表。我在第 1 章中介绍的 `collections.defaultdict()` 函数非常适合此用途，因为它允许我轻松地用空列表实例化每个字典条目。我需要导入它以及用于日志记录的 `pprint.pformat()` 函数，因此我添加以下内容：

```
from collections import defaultdict
from pprint import pformat
```

以下是我如何使用这些想法：

```
def main() -> None:
    args = get_args()

    logging.basicConfig(
        filename='.log',
        filemode='w',
        level=logging.DEBUG if args.debug else logging.CRITICAL)

    start, end = defaultdict(list), defaultdict(list) 
    for rec in SeqIO.parse(args.file, 'fasta'): 
        if kmers := find_kmers(str(rec.seq), args.k): 
            start[kmers[0]].append(rec.id) 
            end[kmers[-1]].append(rec.id) 

    logging.debug(f'STARTS\n{pformat(start)}') 
    logging.debug(f'ENDS\n{pformat(end)}')
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO10-1)

创建用于起始和结束区域的字典，其默认值将是列表。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO10-2)

遍历 FASTA 记录。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO10-3)

将 `Seq` 对象强制转换为字符串并查找 k-mer。`:=` 语法将返回值赋给 `kmers`，然后 `if` 评估 `kmers` 是否为真。如果函数没有返回 k-mer，则不会执行后续代码块。

![4](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO10-4)

使用第一个 k-mer 作为 `start` 字典的键，并将此序列 ID 追加到列表中。

![5](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO10-5)

对 `end` 字典使用最后一个 k-mer 执行相同操作。

![6](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO10-6)

使用 `pprint.pformat()` 函数格式化字典以用于日志记录。

我在前面的章节中使用过 `pprint.pprint()` 函数，以比默认 `print()` 函数更美观的格式打印复杂数据结构。我不能在这里使用 `pprint()`，因为它会打印到 `STDOUT`（或 `STDERR`）。相反，我需要为 `logging.debug()` 函数格式化数据结构以进行日志记录。

现在使用第一个输入和 `--debug` 标志再次运行程序，然后检查日志文件：

```
$ ./grph.py tests/inputs/1.fa -d
$ cat .log
DEBUG:root:STARTS 
defaultdict(<class 'list'>,
            {'AAA': ['Rosalind_0498', 'Rosalind_2391', 'Rosalind_0442'], 
             'GGG': ['Rosalind_5013'],
             'TTT': ['Rosalind_2323']})
DEBUG:root:ENDS 
defaultdict(<class 'list'>,
            {'AAA': ['Rosalind_0498'], 
             'CCC': ['Rosalind_2323', 'Rosalind_0442'],
             'GGG': ['Rosalind_5013'],
             'TTT': ['Rosalind_2391']})
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO11-1)

一个包含各种起始序列及其 ID 的字典。




![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO11-2)

有三条序列以 `AAA` 开头：0498、2391 和 0442。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO11-3)

一个包含各种结尾序列及其 ID 的字典。

![4](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO11-4)

只有一条序列以 `AAA` 结尾，即 0498。

对于此输入文件，正确的配对以及重叠的 3-mers 如下：

*   Rosalind_0498, Rosalind_2391: `AAA`

*   Rosalind_0498, Rosalind_0442: `AAA`

*   Rosalind_2391, Rosalind_2323: `TTT`

例如，当你将结尾为 `AAA` 的序列（0498）与以此序列开头的序列（0498、2391、0442）组合时，你会得到以下配对：

*   Rosalind_0498, Rosalind_0498

*   Rosalind_0498, Rosalind_2391

*   Rosalind_0498, Rosalind_0442

由于我不能将一条序列与其自身连接，因此第一对被取消资格。找到下一个共同的 *结尾* 和 *开头* 序列，然后迭代所有序列对。我将这个练习留给你完成：找到所有共同的起始和结束键，然后组合所有序列 ID 以打印出可以连接的配对。配对的顺序可以是任意的，仍然可以通过测试。我只想祝你好运。我们都指望着你。

# 解决方案

我有两个变体要分享给你。第一个解决了 Rosalind 问题，展示了如何组合任意两条序列。第二个扩展了图，以创建所有序列的完整组装。

## 解决方案 1：使用集合交集查找重叠

在下面的解决方案中，我介绍了如何使用集合交集来查找起始和结束字典之间共享的 k-mers：

```python
def main() -> None:
    args = get_args()

    logging.basicConfig(
        filename='.log',
        filemode='w',
        level=logging.DEBUG if args.debug else logging.CRITICAL)

    start, end = defaultdict(list), defaultdict(list)
    for rec in SeqIO.parse(args.file, 'fasta'):
        if kmers := find_kmers(str(rec.seq), args.k):
            start[kmers[0]].append(rec.id)
            end[kmers[-1]].append(rec.id)

    logging.debug('STARTS\n{}'.format(pformat(start)))
    logging.debug('ENDS\n{}'.format(pformat(end)))

    for kmer in set(start).intersection(set(end)): 
        for pair in starfilter(op.ne, product(end[kmer], start[kmer])): 
            print(*pair) 
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO12-1)

查找 `start` 和 `end` 字典之间的共同键。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO12-2)

迭代结尾和开头序列中彼此不相等的配对。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO12-3)

打印序列对。

最后三行我尝试了几次才写出来，所以让我解释一下我是如何得到的。给定这些字典：

```python
>>> from pprint import pprint
>>> from Bio import SeqIO
>>> from collections import defaultdict
>>> from grph import find_kmers
>>> k = 3
>>> start, end = defaultdict(list), defaultdict(list)
>>> for rec in SeqIO.parse('tests/inputs/1.fa', 'fasta'):
...     if kmers := find_kmers(str(rec.seq), k):
...         start[kmers[0]].append(rec.id)
...         end[kmers[-1]].append(rec.id)
...
>>> pprint(start)
{'AAA': ['Rosalind_0498', 'Rosalind_2391', 'Rosalind_0442'],
 'GGG': ['Rosalind_5013'],
 'TTT': ['Rosalind_2323']}
>>> pprint(end)
{'AAA': ['Rosalind_0498'],
 'CCC': ['Rosalind_2323', 'Rosalind_0442'],
 'GGG': ['Rosalind_5013'],
```

我最初的想法是这样的：

```python
>>> for kmer in end: 
...     if kmer in start: 
...         for seq_id in end[kmer]: 
...             for other in start[kmer]: 
...                 if seq_id != other: 
...                     print(seq_id, other) 
...
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
Rosalind_2391 Rosalind_2323
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO13-1)

迭代 `end` 字典的 k-mers（即 *键*）。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO13-2)

查看此 k-mer 是否在 `start` 字典中。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO13-3)

迭代此 k-mer 的每个结尾序列 ID。

![4](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO13-4)

迭代此 k-mer 的每个开头序列 ID。

![5](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO13-5)

确保序列不相同。

![6](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO13-6)

打印序列 ID。

虽然这工作得很好，但我放了一段时间后又回来看它，问自己到底想做什么。前两行试图找到两个字典之间的共同键。集合交集是实现这一点的更简单方法。如果我对字典使用 `set()` 函数，它会使用字典的键创建一个集合：

```python
>>> set(start)
{'TTT', 'GGG', 'AAA'}
>>> set(end)
{'TTT', 'CCC', 'AAA', 'GGG'}
```

然后我可以调用 `set.intersection()` 函数来查找共同的键：

```python
>>> set(start).intersection(set(end))
{'TTT', 'GGG', 'AAA'}
```

在前面的代码中，接下来的几行查找结尾和开头序列 ID 的所有组合。使用 `itertools.product()` 函数可以更轻松地完成此操作，该函数将创建任意数量列表的笛卡尔积。例如，考虑在 k-mer `AAA` 上重叠的序列：

```python
>>> from itertools import product
>>> kmer = 'AAA'
>>> pairs = list(product(end[kmer], start[kmer]))
>>> pprint(pairs)
[('Rosalind_0498', 'Rosalind_0498'),
 ('Rosalind_0498', 'Rosalind_2391'),
 ('Rosalind_0498', 'Rosalind_0442')]
```

我想排除任何两个值相同的配对。我可以为此编写一个 `filter()`：

```python
>>> list(filter(lambda p: p[0] != p[1], pairs)) 
[('Rosalind_0498', 'Rosalind_2391'), ('Rosalind_0498', 'Rosalind_0442')]
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO14-1)

`lambda` 接收配对 `p` 并检查第零个和第一个元素是否不相等。

这工作得足够好，但我对代码不满意。我真的很讨厌在 `filter()` 的 `lambda` 中无法解包元组值。我立刻开始思考我在第 6 章和第 8 章中使用的 `itertools.starmap()` 函数如何能做到这一点，所以我搜索了互联网上的 *Python starfilter*，并找到了函数 [`iteration_utilities.starfilter()`](https://oreil.ly/c6KKV)。我安装了这个模块并导入了该函数：

```python
>>> from iteration_utilities import starfilter
>>> list(starfilter(lambda a, b: a != b, pairs))
[('Rosalind_0498', 'Rosalind_2391'), ('Rosalind_0498', 'Rosalind_0442')]
```

这是一个改进，但我可以通过使用 `operator.ne()`（不等于）函数使其更简洁，这将消除 `lambda`：

```python
>>> import operator as op
>>> list(starfilter(op.ne, pairs))
[('Rosalind_0498', 'Rosalind_2391'), ('Rosalind_0498', 'Rosalind_0442')]
```




最后，我将每一对序列展开，以便让 `print()` 函数看到的是单个字符串，而不是列表容器：

```
>>> for pair in starfilter(op.ne, pairs):
...     print(*pair)
...
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

我本可以进一步简化代码，但担心这样会变得过于晦涩：

```
>>> print('\n'.join(map(' '.join, starfilter(op.ne, pairs))))
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

最终，`main()` 函数中包含了相当多的代码。在一个更大的程序中，我可能会将其移至一个带有单元测试的函数中。但在本例中，集成测试已覆盖所有功能，因此这样做就显得画蛇添足了。

## 解决方案 2：使用图来查找所有路径

下一个解决方案通过使用图来连接所有重叠序列，近似实现了序列的完整组装。虽然这并非原始挑战的一部分，但思考这个问题仍然很有趣，而且实现起来出奇地简单，甚至易于可视化。由于挑战名称是 *GRPH*，因此研究如何在 Python 代码中表示图是很有意义的。

我可以手动对齐所有序列，如 图 9-3 所示。这揭示了一个图结构，其中序列 `Rosalind_0498` 可以连接到 `Rosalind_2391` 或 `Rosalind_0442`，并且从 `Rosalind_0498` 到 `Rosalind_2391` 再到 `Rosalind_2323` 形成了一条链。

![mpfb 0903](img/mpfb_0903.png)

###### 图 9-3. 第一个输入文件中的所有序列都可以使用 3-mer 进行连接

为了编码这个结构，我使用 [Graphviz 工具](https://graphviz.org) 来表示和可视化图结构。请注意，你需要在你的机器上安装 Graphviz 才能使其工作。例如，在 macOS 上，你可以使用 Homebrew 包管理器（`brew install graphviz`），而在 Ubuntu Linux 上，你可以使用 `apt install graphviz`。

Graphviz 的输出将是一个 [Dot 语言格式](https://graphviz.org/doc/info/lang.html) 的文本文件，可以通过 Graphviz 的 `dot` 工具转换为图形化的图。仓库中的第二个解决方案提供了控制输出文件名和是否打开图像的选项：

```
$ ./solution2_graph.py -h
usage: solution2_graph.py [-h] [-k size] [-o FILE] [-v] [-d] FILE

Overlap Graphs

positional arguments:
  FILE                  FASTA file

optional arguments:
  -h, --help            show this help message and exit
  -k size, --overlap size
                        Size of overlap (default: 3)
  -o FILE, --outfile FILE
                        Output filename (default: graph.txt) 
  -v, --view            View outfile (default: False) 
  -d, --debug           Debug (default: False)
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO15-1)

默认输出文件名是 `graph.txt`。还会自动生成一个 `.pdf` 文件，它是图的可视化呈现。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO15-2)

此选项控制程序完成后是否自动打开 PDF。

如果你在第一个测试输入上运行此程序，你将看到与之前相同的输出，因此它将通过测试套件：

```
$ ./solution2_graph.py tests/inputs/1.fa -o 1.txt
Rosalind_2391 Rosalind_2323
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

现在应该还有一个名为 `1.txt` 的新输出文件，其中包含用 Dot 语言编码的图结构：

```
$ cat 1.txt
digraph {
	Rosalind_0498
	Rosalind_2391
	Rosalind_0498 -> Rosalind_2391
	Rosalind_0498
	Rosalind_0442
	Rosalind_0498 -> Rosalind_0442
	Rosalind_2391
	Rosalind_2323
	Rosalind_2391 -> Rosalind_2323
}
```

你可以使用 `dot` 程序将其转换为可视化图形。以下是将图保存为 PNG 文件的命令：

```
$ dot -O -Tpng 1.txt
```

图 9-4 展示了连接第一个 FASTA 文件中所有序列的图的可视化结果，重现了 图 9-3 中的手动对齐。

![mpfb 0904](img/mpfb_0904.png)

###### 图 9-4. `dot` 程序的输出，显示了第一个输入文件中序列在 3-mer 上连接后的组装结果

如果你使用 `-v|--view` 标志运行程序，此图像应会自动显示。在图术语中，每个序列是一个 *节点*，两个序列之间的关系是一条 *边*。

图可能有方向性，也可能没有。图 9-4 包含箭头，暗示存在从一个节点流向另一个节点的关系；因此，这是一个 *有向图*。以下代码展示了我如何创建和可视化这个图。请注意，我导入了 `graphviz.Digraph` 来创建有向图，并且此代码省略了实际解决方案中包含的日志记录代码：

```
def main() -> None:
    args = get_args()
    start, end = defaultdict(list), defaultdict(list)
    for rec in SeqIO.parse(args.file, 'fasta'):
        if kmers := find_kmers(str(rec.seq), args.k):
            start[kmers[0]].append(rec.id)
            end[kmers[-1]].append(rec.id)

    dot = Digraph() 
    for kmer in set(start).intersection(set(end)): 
        for s1, s2 in starfilter(op.ne, product(end[kmer], start[kmer])): 
            print(s1, s2) 
            dot.node(s1) 
            dot.node(s2)
            dot.edge(s1, s2) 

    args.outfile.close() 
    dot.render(args.outfile.name, view=args.view) 
```

![1](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO16-1)

创建一个有向图。

![2](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO16-2)

遍历共享的 k-mer。

![3](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO16-3)

找到共享 k-mer 的序列对，并将两个序列 ID 解包到 `s1` 和 `s2` 中。

![4](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO16-4)

打印测试的输出。

![5](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO16-5)

为每个序列添加节点。

![6](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO16-6)

添加连接节点的边。

![7](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO16-7)

关闭输出文件句柄，以便图可以写入文件名。

![8](img/#ch09.html_co_overlap_graphs__sequence_assembly__span_class__keep_together__using_shared_k_mers__span__CO16-8)

将图结构写入输出文件名。根据 `args.view` 选项，使用 `view` 选项打开图像。

这几行代码对程序的输出产生了巨大的影响。例如，图 9-5 显示该程序基本上可以创建第二个输入文件中 100 个序列的完整组装。

![mpfb 0905](img/mpfb_0905.png)

###### 图 9-5. 第二个测试输入文件的图

这张图片（尽管为了适应页面而缩小了尺寸）充分说明了数据的复杂性和完整性；例如，右上角的序列对——`Rosalind_1144` 和 `Rosalind_2208`——无法与任何其他序列连接。我建议你尝试将 `k` 增加到 `4`，并检查生成的图，看看结果会有多么显著的不同。



图是真正强大的数据结构。正如本章引言所述，图编码了成对关系。看到图 9-5 中 100 条序列的组装仅用如此少的代码行数就能呈现，令人惊叹。虽然可以滥用 Python 列表和字典来表示图，但 Graphviz 工具使这一过程变得简单得多。

我在本练习中使用了有向图，但这并非必需。它也可以是无向图，但我喜欢箭头。需要指出的是，你可能会遇到*有向无环图*（DAG）这一术语，它表示没有环的有向图，即节点不会回连到自身。在线性基因组的情况下，环可能表示组装错误，但对于环状基因组（如细菌）则可能是必需的。如果你对这些概念感兴趣，应该研究一下德布鲁因图，它通常由重叠的 k-mer 构建。

# 进一步探索

添加一个汉明距离选项，允许重叠序列具有指定的编辑距离。也就是说，距离为 1 将允许具有单个碱基差异的序列重叠。

# 复习

本章要点：

*   为了找到重叠区域，我使用 k-mer 来查找每条序列的前*k*个和后*k*个碱基。

*   `logging`模块使得轻松开启和关闭将运行时消息记录到文件的功能。

*   我使用`defaultdict(list)`创建了一个字典，该字典会自动为任何不存在的键生成一个空列表作为默认值。

*   集合交集可以找到集合之间的公共元素，例如两个字典共享的键。

*   `itertools.product()`函数找到了所有可能的序列对。

*   `iteration_utilities.starfilter()`函数会将参数展开传递给`filter()`的`lambda`，就像`itertools.starmap()`函数对`map()`所做的那样。

*   Graphviz 工具可以高效地表示和可视化复杂的图结构。

*   图可以使用 Dot 语言进行文本表示，`dot`程序可以生成各种格式的图可视化。

*   重叠图可用于创建两个或多个序列的完整组装。

^(1) 想象一下在没有控制台的情况下调试程序。20 世纪 50 年代，克劳德·香访问了艾伦·图灵在英国的实验室。在他们交谈时，一个喇叭开始定期鸣响。图灵说这表明他的代码陷入了循环。在没有控制台的情况下，这就是他监控程序进度的方式。

# 第 10 章. 寻找最长共享子序列：查找 K-mer、编写函数与使用二分查找

如[Rosalind LCSM 挑战](https://oreil.ly/SONgC)所述，本练习的目标是在给定的 FASTA 文件中找到所有序列共享的最长子串。在第 8 章中，我是在某些序列中搜索给定的基序。在这个挑战中，我*先验地*不知道是否存在任何共享基序——更不用说其大小或组成——所以我将只寻找存在于每条序列中的任何长度的序列。这是一个具有挑战性的练习，汇集了我在前面章节中展示的许多思想。我将使用这些解决方案来探讨算法设计、函数、测试和代码组织。

你将学到：

*   如何使用 k-mer 查找共享子序列

*   如何使用`itertools.chain()`连接列表的列表

*   如何以及为何使用二分查找

*   一种最大化函数的方法

*   如何在`min()`和`max()`中使用`key`选项

# 开始

本挑战的所有代码和测试都在*10_lcsm*目录中。首先将第一个解决方案复制到`lcsm.py`程序并请求帮助：

```
$ cp solution1_kmers_imperative.py lcsm.py
$ ./lcsm.py -h
usage: lcsm.py [-h] FILE

Longest Common Substring

positional arguments:
  FILE        Input FASTA

optional arguments:
  -h, --help  show this help message and exit
```

唯一必需的参数是一个 FASTA 格式的 DNA 序列文件。与其他接受文件的程序一样，该程序会拒绝无效或不可读的输入。以下是我将使用的第一组输入。这些序列中最长的公共子序列是*CA*、*TA*和*AC*，最后一个在输出中以粗体显示：

```
$ cat tests/inputs/1.fa
>Rosalind_1
GATTACA
>Rosalind_2
TAGACCA
>Rosalind_3
ATACA
```

这些答案中的任何一个都是可接受的。使用第一个测试输入运行程序，看看它随机选择一个可接受的 2-mer：

```
$ ./lcsm.py tests/inputs/1.fa
CA
```

第二个测试输入要大得多，你会注意到程序找到答案所需的时间显著增加。在我的笔记本电脑上，它需要近 40 秒。在解决方案中，我将向你展示一种使用二分查找显著减少运行时间的方法：

```
$ time ./lcsm.py tests/inputs/2.fa
GCCTTTTGATTTTAACGTTTATCGGGTGTAGTAAGATTGCGCGCTAATTCCAATAAACGTATGGAGGACATTCCCCGT

real	0m39.244s
user	0m33.708s
sys	0m6.202s
```

虽然这不是挑战的要求，但我包含了一个不包含任何共享子序列的输入文件，程序应为其创建一个合适的响应：

```
$ ./lcsm.py tests/inputs/none.fa
No common subsequence.
```

从头开始创建`lcsm.py`程序：

```
$ new.py -fp 'Longest Common Substring' lcsm.py
Done, see new script "lcsm.py".
```

像这样定义参数：

```
class Args(NamedTuple): 
    """ Command-line arguments """
    file: TextIO

def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Longest Common Substring',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', 
                        help='Input FASTA',
                        metavar='FILE',
                        type=argparse.FileType('rt'))

    args = parser.parse_args()

    return Args(args.file) 
```

![1](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO1-1)

该程序的唯一输入是一个 FASTA 格式的文件。

![2](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO1-2)

定义一个`file`参数。

![3](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO1-3)

返回包含已打开文件句柄的`Args`对象。

然后更新`main()`函数以打印传入的文件名：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

验证你看到正确的用法，并且程序正确打印文件名：

```
$ ./lcsm.py tests/inputs/1.fa
tests/inputs/1.fa
```

此时，你的程序应该通过前三个测试。如果你认为你知道如何完成程序，那就去做吧。如果你想得到正确的提示，请继续阅读。

## 在 FASTA 文件中查找最短序列

现在阅读 FASTA 文件应该很熟悉了。我将像以前一样使用`Bio.SeqIO.parse()`。我对这个问题的第一个想法是在最大化`k`的同时查找共享的 k-mer。最长的子序列不可能比文件中最短的序列更长，所以我决定从`k`等于该长度开始。查找最短序列需要我首先扫描*所有*记录。回顾一下如何做到这一点，`Bio.SeqIO.parse()`函数返回一个迭代器，让我访问每个 FASTA 记录：

```
>>> from Bio import SeqIO
>>> fh = open('./tests/inputs/1.fa')
>>> recs = SeqIO.parse(fh, 'fasta')
>>> type(recs)
<class 'Bio.SeqIO.FastaIO.FastaIterator'>
```

我可以使用我在第 4 章中首次展示的`next()`函数来强制迭代器产生下一个值，其类型为`SeqRecord`：



```
>>> rec = next(recs)
>>> type(rec)
<class 'Bio.SeqRecord.SeqRecord'>
```

除了序列本身，FASTA 记录还包含元数据，例如序列 ID、名称等：

```
>>> rec
SeqRecord(seq=Seq('GATTACA'),
          id='Rosalind_1',
          name='Rosalind_1',
          description='Rosalind_1',
          dbxrefs=[])
```

读取的信息被包装在一个`Seq`对象中，该对象有许多有趣且有用的方法，你可以在 REPL 中使用`help(rec.seq)`来探索。我只对原始序列感兴趣，因此可以使用`str()`函数将其强制转换为字符串：

```
>>> str(rec.seq)
'GATTACA'
```

我需要将所有序列放入一个列表中，以便找到最短序列的长度。由于我将多次使用这些序列，我可以使用列表推导式将整个文件读入列表：

```
>>> fh = open('./tests/inputs/1.fa') 
>>> seqs = [str(rec.seq) for rec in SeqIO.parse(fh, 'fasta')] 
>>> seqs
['GATTACA', 'TAGACCA', 'ATACA']
```

![1](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO2-1)

重新打开文件句柄，否则现有的文件句柄将从第二次读取开始。

![2](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO2-2)

创建一个列表，将每条记录的序列强制转换为字符串。

序列文件可能包含数百万条读取记录，将它们存储在列表中很容易超出可用内存并导致机器崩溃。（问我怎么知道的。）问题在于，下一步我需要所有序列来找到它们共有的子序列。我有几个*Makefile*目标，它们将使用*10_lcsm*目录中的`genseq.py`程序来生成带有共同基序的大型 FASTA 输入，供你测试。该程序对于 Rosalind 提供的数据集运行良好。

同样的想法也可以使用`map()`函数来表达：

```
>>> fh = open('./tests/inputs/1.fa')
>>> seqs = list(map(lambda rec: str(rec.seq), SeqIO.parse(fh, 'fasta')))
>>> seqs
['GATTACA', 'TAGACCA', 'ATACA']
```

要找到最短序列的长度，我需要找到所有序列的长度，这可以使用列表推导式来完成：

```
>>> [len(seq) for seq in seqs]
[7, 7, 5]
```

我更喜欢使用`map()`来编写更简洁的版本：

```
>>> list(map(len, seqs))
[7, 7, 5]
```

Python 有内置的`min()`和`max()`函数，它们将返回列表中的最小值或最大值：

```
>>> min(map(len, seqs))
5
>>> max(map(len, seqs))
7
```

因此，最短序列的长度等于长度的最小值：

```
>>> shortest = min(map(len, seqs))
>>> shortest
5
```

## 从序列中提取 K-mers

最长的共享子序列不可能比最短序列更长，并且必须被所有读取记录共享。因此，我的下一步是找到所有序列中的所有 k-mers，从`k`等于最短序列的长度（`5`）开始。在第 9 章中，我编写了一个`find_kmers()`函数和测试，所以我将把那段代码复制到这个程序中。记得为此导入`typing.List`：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """ Find k-mers in string """

    n = len(seq) - k + 1
    return [] if n < 1 else [seq[i:i + k] for i in range(n)]

def test_find_kmers() -> None:
    """ Test find_kmers """

    assert find_kmers('', 1) == []
    assert find_kmers('ACTG', 1) == ['A', 'C', 'T', 'G']
    assert find_kmers('ACTG', 2) == ['AC', 'CT', 'TG']
    assert find_kmers('ACTG', 3) == ['ACT', 'CTG']
    assert find_kmers('ACTG', 4) == ['ACTG']
    assert find_kmers('ACTG', 5) == []
```

一种合乎逻辑的方法是从`k`的最大可能值开始，然后递减计数，直到找到一个被所有序列共享的 k-mer 时停止。到目前为止，我只使用了`range()`函数来向上计数。我能反转起始值和停止值来向下计数吗？显然不能。如果起始值大于停止值，那么`range()`将产生一个空列表：

```
>>> list(range(shortest, 0))
[]
```

在第 7 章中读取密码子时，我提到`range()`函数最多接受三个参数，最后一个是*步长*，我曾在那里使用它一次跳过三个碱基。这里我需要使用步长`-1`来向下计数。记住，停止值不包含在内：

```
>>> list(range(shortest, 0, -1))
[5, 4, 3, 2, 1]
```

另一种倒数的方法是向上计数然后反转结果：

```
>>> list(reversed(range(1, shortest + 1)))
[5, 4, 3, 2, 1]
```

无论哪种方式，我都想迭代递减的`k`值，直到找到一个被所有序列共享的 k-mer。一个序列可能包含多个相同 k-mer 的副本，因此使用`set()`函数使结果唯一很重要：

```
>>> from lcsm import find_kmers
>>> from pprint import pprint
>>> for k in range(shortest, 0, -1):
...     print(f'==> {k} <==')
...     pprint([set(find_kmers(s, k)) for s in seqs])
...
==> 5 <==
[{'TTACA', 'GATTA', 'ATTAC'}, {'TAGAC', 'AGACC', 'GACCA'}, {'ATACA'}]
==> 4 <==
[{'ATTA', 'TTAC', 'TACA', 'GATT'},
 {'GACC', 'AGAC', 'TAGA', 'ACCA'},
 {'TACA', 'ATAC'}]
==> 3 <==
[{'ACA', 'TAC', 'GAT', 'ATT', 'TTA'},
 {'AGA', 'TAG', 'CCA', 'ACC', 'GAC'},
 {'ACA', 'ATA', 'TAC'}]
==> 2 <==
[{'AC', 'AT', 'CA', 'TA', 'TT', 'GA'},
 {'AC', 'CA', 'CC', 'TA', 'AG', 'GA'},
 {'AC', 'AT', 'CA', 'TA'}]
==> 1 <==
[{'G', 'C', 'T', 'A'}, {'G', 'C', 'T', 'A'}, {'C', 'T', 'A'}]
```

你能看出如何利用这个想法来计算每个`k`值的所有 k-mers 吗？寻找频率与序列数量匹配的 k-mers。如果你找到多个，打印其中任何一个。

# 解决方案

这个程序的两个变体使用相同的基本逻辑来寻找最长的共享子序列。第一个版本在输入规模增大时扩展性很差，因为它使用逐步的、线性的方式来迭代每个可能的`k`长度序列。第二个版本引入了二分查找来为`k`找到一个好的起始值，然后启动爬山搜索来发现`k`的最大值。

## 解决方案 1：计算 K-mers 的频率

在上一节中，我已经找到了序列中所有`k`值的 k-mers，从最短序列开始递减到`1`。这里我将从`k`等于`5`开始，这是第一个 FASTA 文件中最短序列的长度：

```
>>> fh = open('./tests/inputs/1.fa')
>>> seqs = [str(rec.seq) for rec in SeqIO.parse(fh, 'fasta')]
>>> shortest = min(map(len, seqs))
>>> kmers = [set(find_kmers(seq, shortest)) for seq in seqs]
>>> kmers
[{'TTACA', 'GATTA', 'ATTAC'}, {'TAGAC', 'AGACC', 'GACCA'}, {'ATACA'}]
```

我需要一种方法来计算每个 k-mer 在所有序列中出现的次数。一种方法是使用`collections.Counter()`，我第一次在第 1 章中展示过：

```
>>> from collections import Counter
>>> counts = Counter()
```

我可以迭代来自序列的每组 k-mers，并使用`Counter.update()`方法将它们添加进去：

```
>>> for group in kmers:
...     counts.update(group)
...
>>> pprint(counts)
Counter({'TTACA': 1,
         'GATTA': 1,
         'ATTAC': 1,
         'TAGAC': 1,
         'AGACC': 1,
         'GACCA': 1,
         'ATACA': 1})
```

或者我可以使用`itertools.chain()`将多个 k-mers 列表连接成一个列表：

```
>>> from itertools import chain
>>> list(chain.from_iterable(kmers))
['TTACA', 'GATTA', 'ATTAC', 'TAGAC', 'AGACC', 'GACCA', 'ATACA']
```

将其用作`Counter()`的输入会产生相同的集合，表明每个 5-mer 都是唯一的，各出现一次：

```
>>> counts = Counter(chain.from_iterable(kmers))
>>> pprint(counts)
Counter({'TTACA': 1,
         'GATTA': 1,
         'ATTAC': 1,
         'TAGAC': 1,
         'AGACC': 1,
         'GACCA': 1,
         'ATACA': 1})
```



`Counter()` 底层是一个常规字典，这意味着我可以使用所有字典方法。我想使用 `dict.items()` 方法遍历键值对，以找出 k-mer 计数等于序列数量的位置：

```python
>>> n = len(seqs)
>>> candidates = []
>>> for kmer, count in counts.items():
...     if count == n:
...         candidates.append(kmer)
...
>>> candidates
[]
```

当 `k` 为 `5` 时，没有候选序列，因此我需要尝试一个更小的值。既然我知道正确答案是 `2`，我将使用 `k=2` 重新运行此代码以生成这个字典：

```python
>>> k = 2
>>> kmers = [set(find_kmers(seq, k)) for seq in seqs]
>>> counts = Counter(chain.from_iterable(kmers))
>>> pprint(counts)
Counter({'CA': 3,
         'AC': 3,
         'TA': 3,
         'GA': 2,
         'AT': 2,
         'TT': 1,
         'AG': 1,
         'CC': 1})
```

由此，我发现三个候选 2-mer 的频率为 3，等于序列数量：

```python
>>> candidates = []
>>> for kmer, count in counts.items():
...     if count == n:
...         candidates.append(kmer)
...
>>> candidates
['CA', 'AC', 'TA']
```

选择哪个候选者并不重要，所以我将使用 `random.choice()` 函数，它从选项列表中返回一个值：

```python
>>> import random
>>> random.choice(candidates)
'AC'
```

我喜欢这个方向，所以我想把它封装成一个函数以便测试：

```python
def common_kmers(seqs: List[str], k: int) -> List[str]:
    """ Find k-mers common to all sequences """

    kmers = [set(find_kmers(seq, k)) for seq in seqs]
    counts = Counter(chain.from_iterable(kmers))
    n = len(seqs) 
    return [kmer for kmer, freq in counts.items() if freq == n] 
```

![1](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO3-1)

找出序列的数量。

![2](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO3-2)

返回频率等于序列数量的 k-mer。

这使得 `main()` 函数相当易读：

```python
import random
import sys

def main() -> None:
    args = get_args()
    seqs = [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')] 
    shortest = min(map(len, seqs)) 

    for k in range(shortest, 0, -1): 
        if kmers := common_kmers(seqs, k): 
            print(random.choice(kmers)) 
            sys.exit(0) 

    print('No common subsequence.') 
```

![1](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO4-1)

将所有序列读入一个列表。

![2](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO4-2)

找出最短序列的长度。

![3](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO4-3)

从最短序列开始倒数。

![4](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO4-4)

使用此 `k` 值找出所有公共 k-mer。

![5](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO4-5)

如果找到任何 k-mer，则打印一个随机选择。

![6](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO4-6)

使用退出值 `0`（无错误）退出程序。

![7](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO4-7)

如果执行到此处，通知用户没有共享序列。

在前面的代码中，我再次使用了我在第 5 章中介绍的海象运算符 (`:=`)，首先将调用 `common_kmers()` 的结果赋值给变量 `kmers`，然后评估 `kmers` 的真值。Python 只有在 `kmers` 为真时才会进入下一个代码块，这意味着对于此 `k` 值找到了公共 k-mer。在此语言特性添加之前，我不得不将赋值和评估写在两行，如下所示：

```python
kmers = common_kmers(seqs, k)
if kmers:
    print(random.choice(kmers))
```

## 解决方案 2：使用二分查找加速

正如本章开头部分所述，此解决方案随着输入规模的增长而增长得慢得多。跟踪程序进度的一种方法是在 `for` 循环的开头放置一个 `print(k)` 语句。使用第二个输入文件运行此程序，您将看到它从 1,000 开始倒数，直到达到 78 才找到正确的 `k` 值。

每次减 1 倒数耗时太长。如果你的朋友让你猜一个 1 到 1,000 之间的数字，你不会从 1,000 开始，每次朋友说“太高了”就猜小 1 的数字。猜 500 要快得多（对你们的友谊也更好）。如果你的朋友选了 453，他们会说“太高了”，那么明智的做法是选择 250。他们会回答“太低了”，然后你会继续在上次猜测的高低值之间取中点，直到找到正确答案。这就是*二分查找*，它是从已排序的值列表中快速找到目标值位置的好方法。

为了更好地理解这一点，我在 *10_lcsm* 目录中包含了一个名为 `binsearch.py` 的程序：

```
$ ./binsearch.py -h
usage: binsearch.py [-h] -n int -m int

Binary Search

optional arguments:
  -h, --help         show this help message and exit
  -n int, --num int  The number to guess (default: None)
  -m int, --max int  The maximum range (default: None)
```

以下是程序的相关部分。如果您愿意，可以阅读参数定义的源代码。`binary_search()` 函数是递归的，类似于第 4 章中斐波那契数列问题的一个解决方案。请注意，搜索值必须排序，二分查找才能工作，而 `range()` 函数提供了这一点：

```python
def main() -> None:
    args = get_args()
    nums = list(range(args.maximum + 1))
    pos = binary_search(args.num, nums, 0, args.maximum)
    print(f'Found {args.num}!' if pos > 0 else f'{args.num} not present.')

def binary_search(x: int, xs: List[int], low: int, high: int) -> int:
    print(f'{low:4} {high:4}', file=sys.stderr)

    if high >= low: 
        mid = (high + low) // 2 

        if xs[mid] == x: 
            return mid

        if xs[mid] > x: 
            return binary_search(x, xs, low, mid - 1) 

        return binary_search(x, xs, mid + 1, high) 

    return -1 
```

![1](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO5-1)

退出递归的基准情况是当此条件为假时。

![2](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO5-2)

中点是 `high` 和 `low` 的中间值，使用整数除法。

![3](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO5-3)

如果元素在中间，则返回中点。

![4](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO5-4)

检查中点的值是否大于所需值。

![5](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO5-5)

搜索较小的值。




![6](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO5-6)

搜索更高的值。

![7](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO5-7)

未找到该值。

`binary_search()` 函数中的名称 `x` 和 `xs` 分别代表单数和复数。在我的脑海中，我将它们读作 *ex* 和 *exes*。这种表示法在纯函数式编程中很常见，因为我并不试图描述 `x` 是什么类型的值。它可能是一个字符串、一个数字或任何东西。重要的一点是，`xs` 是由相同类型的可比较值组成的某种集合。

我包含了一些 `print()` 语句，这样在使用之前的数字运行时，你可以看到 `low` 和 `high` 如何在 10 步内最终收敛到目标数字：

```
$ ./binsearch.py -n 453 -m 1000
   0 1000
   0  499
 250  499
 375  499
 438  499
 438  467
 453  467
 453  459
 453  455
 453  453
Found 453!
```

只需八次迭代就能确定该数字不存在：

```
$ ./binsearch.py -n 453 -m 100
   0  100
  51  100
  76  100
  89  100
  95  100
  98  100
 100  100
 101  100
453 not present.
```

二分查找可以告诉我一个值是否出现在值列表中，但这并不完全是我的问题。虽然我相当确定在大多数数据集中至少会有一个 2-mer 或 1-mer 是共有的，但我包含了一个没有任何共有 k-mer 的文件：

```
$ cat tests/inputs/none.fa
>Rosalind_1
GGGGGGG
>Rosalind_2
AAAAAAAA
>Rosalind_3
CCCC
>Rosalind_4
TTTTTTTT
```

如果存在一个可接受的 `k` 值，那么我需要找到 *最大* 值。我决定使用二分查找来为爬山搜索找到一个起点，以找到最大值。首先我将展示 `main()` 函数，然后分解其他函数：

```python
def main() -> None:
    args = get_args()
    seqs = [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')] 
    shortest = min(map(len, seqs)) 
    common = partial(common_kmers, seqs) 
    start = binary_search(common, 1, shortest) 

    if start >= 0: 
        candidates = [] 
        for k in range(start, shortest + 1): 
            if kmers := common(k): 
                candidates.append(random.choice(kmers)) 
            else:
                break 

        print(max(candidates, key=len)) 
    else:
        print('No common subsequence.') 
```

![1](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-1)

获取序列字符串列表。

![2](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-2)

找到最短序列的长度。

![3](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-3)

使用 `seqs` 输入部分应用 `common_kmers()` 函数。

![4](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-4)

使用二分查找为给定函数找到一个起点，其中 `k` 的最低值为 `1`，最大值为最短序列的长度。

![5](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-5)

检查二分查找是否找到了有用的结果。

![6](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-6)

初始化候选值列表。

![7](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-7)

使用二分查找的结果开始爬山搜索。

![8](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-8)

检查是否存在共有的 k-mer。

![9](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-9)

如果存在，则随机将一个添加到候选列表中。

![10](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-10)

如果没有共有的 k-mer，则跳出循环。

![11](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-11)

选择长度最长的候选序列。

![12](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO6-12)

告知用户没有答案。

虽然前面的代码中有很多需要解释的地方，但我想强调对 `max()` 的调用。我之前展示过这个函数会返回列表中的最大值。通常你可能会认为这适用于数字列表：

```python
>>> max([4, 2, 8, 1])
8
```

在前面的代码中，我想找到列表中最长的字符串。我可以使用 `map()` 函数将 `len()` 函数应用于每个元素来找到它们的长度：

```python
>>> seqs = ['A', 'CC', 'GGGG', 'TTT']
>>> list(map(len, seqs))
[1, 2, 4, 3]
```

这表明第三个序列 *GGGG* 是最长的。`max()` 函数接受一个可选的 `key` 参数，这是一个在比较之前应用于每个元素的函数。如果我使用 `len()` 函数，那么 `max()` 就能正确识别出最长的序列：

```python
>>> max(seqs, key=len)
'GGGG'
```

让我们看看我是如何修改 `binary_search()` 函数以适应我的需求的：

```python
def binary_search(f: Callable, low: int, high: int) -> int: 
    """ Binary search """

    hi, lo = f(high), f(low) 
    mid = (high + low) // 2 

    if hi and lo: 
        return high

    if lo and not hi: 
        return binary_search(f, low, mid)

    if hi and not lo: 
        return binary_search(f, mid, high)

    return -1 
```

![1](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO7-1)

该函数接受另一个函数 `f()` 以及 `low` 和 `high` 值作为参数。在这个例子中，函数 `f()` 将返回共有的 k-mer，但该函数可以执行你喜欢的任何计算。

![2](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO7-2)

使用 `k` 的最高值和最低值调用函数 `f()`。

![3](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO7-3)

找到 `k` 的中点值。

![4](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO7-4)

如果函数 `f()` 对高 `k` 值和低 `k` 值都找到了共有的 k-mer，则返回较高的 k 值。

![5](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO7-5)

如果高 `k` 值没有找到 k-mer，但低 `k` 值找到了，则递归调用该函数，在较低的 `k` 值范围内搜索。

![6](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO7-6)

如果低 `k` 值没有找到 k-mer，但高 `k` 值找到了，则递归调用该函数，在较高的 `k` 值范围内搜索。

![7](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO7-7)

返回 `-1` 以表示使用 `f()` 的 `high` 和 `low` 参数未找到 k-mer。

以下是我为此编写的测试：




```
def test_binary_search() -> None:
    """ 测试 binary_search """

    seqs1 = ['GATTACA', 'TAGACCA', 'ATACA'] 
    f1 = partial(common_kmers, seqs1) 
    assert binary_search(f1, 1, 5) == 2 

    seqs2 = ['GATTACTA', 'TAGACTCA', 'ATACTA'] 
    f2 = partial(common_kmers, seqs2)
    assert binary_search(f2, 1, 6) == 3 
```

![1](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO8-1)

这些是我一直在使用的序列，它们有三个共享的 2-mer。

![2](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO8-2)

定义一个函数来查找第一组序列中的 k-mer。

![3](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO8-3)

搜索找到了 `k` 为 `2`，这是正确答案。

![4](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO8-4)

与之前相同的序列，但现在有一个共享的 3-mer。

![5](img/#ch10.html_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_functions__and_using_binary_search_CO8-5)

搜索找到了 `k` 为 `3`。

与之前的二分查找不同，我的版本（不一定）会返回精确答案，只是一个不错的起点。如果对于任何大小的 `k` 都没有共享序列，那么我会通知用户：

```
$ ./solution2_binary_search.py tests/inputs/none.fa
No common subsequence.
```

如果存在共享子序列，这个版本运行速度明显更快——可能快达 28 倍：

```
$ hyperfine -L prg ./solution1_kmers_functional.py,./solution2_binary_search.py\
  '{prg} tests/inputs/2.fa'
Benchmark #1: ./solution1_kmers_functional.py tests/inputs/2.fa
  Time (mean ± σ):     40.686 s ±  0.443 s    [User: 35.208 s, System: 6.042 s]
  Range (min … max):   40.165 s … 41.349 s    10 runs

Benchmark #2: ./solution2_binary_search.py tests/inputs/2.fa
  Time (mean ± σ):      1.441 s ±  0.037 s    [User: 1.903 s, System: 0.255 s]
  Range (min … max):    1.378 s …  1.492 s    10 runs

Summary
  './solution2_binary_search.py tests/inputs/2.fa' ran
   28.24 ± 0.79 times faster than './solution1_kmers_functional.py
   tests/inputs/2.fa'
```

当我从最大 `k` 值开始搜索并向下迭代时，我是在对所有可能的值进行线性搜索。这意味着搜索时间与值的数量 *n* 成正比（线性增长）。相比之下，二分查找的增长率是 log *n*。通常使用 *大 O* 表示法来讨论算法的运行时间增长，所以你可能会看到二分查找被描述为 O(log *n*)，而线性搜索是 O(*n*)——这要糟糕得多。

# 进一步探索

就像第 9 章中的建议一样，添加一个汉明距离选项，以便在决定共享 k-mer 时允许指定数量的差异。

# 复习

本章要点：

*   K-mer 可用于寻找序列的保守区域。

*   列表的列表可以使用 `itertools.chain()` 组合成单个列表。

*   二分查找可用于已排序的值，以比线性搜索列表更快地找到值。

*   爬山法是最大化函数输入的一种方式。

*   `min()` 和 `max()` 的 `key` 选项是一个函数，在比较值之前应用于这些值。

# 第 11 章. 查找蛋白质基序：获取数据和使用正则表达式

我们已经花了很多时间寻找序列基序。正如[罗莎琳德 MPRT 挑战](https://oreil.ly/EAp3i)中所描述的，蛋白质中共享或保守的序列意味着共享的功能。在这个练习中，我需要识别包含 N-糖基化基序的蛋白质序列。程序的输入是一个蛋白质 ID 列表，将用于从 [UniProt 网站](https://www.uniprot.org)下载序列。在演示如何手动和程序化下载数据之后，我将展示如何使用正则表达式和编写手动解决方案来查找基序。

你将学到：

*   如何从互联网程序化地获取数据

*   如何编写正则表达式来查找 N-糖基化基序

*   如何手动查找 N-糖基化基序

# 开始

此程序的所有代码和测试都位于 `11_mprt` 目录中。首先，将第一个解决方案复制到程序 `mprt.py`：

```
$ cd 11_mprt
$ cp solution1_regex.py mprt.py
```

查看用法：

```
$ ./mprt.py -h
usage: mprt.py [-h] [-d DIR] FILE

Find locations of N-glycosylation motif

positional arguments:
  FILE                  Input text file of UniProt IDs 

optional arguments:
  -h, --help            show this help message and exit
  -d DIR, --download_dir DIR 
                        Directory for downloads (default: fasta)
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO1-1)

必需的位置参数是一个蛋白质 ID 文件。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO1-2)

可选的下载目录名称默认为 `fasta`。

输入文件将列出蛋白质 ID，每行一个。罗莎琳德示例中提供的蛋白质 ID 构成了第一个测试输入文件：

```
$ cat tests/inputs/1.txt
A2Z669
B5ZC00
P07204_TRBM_HUMAN
P20840_SAG1_YEAST
```

使用此文件作为参数运行程序。程序的输出列出了每个包含 N-糖基化基序的蛋白质 ID 以及可以找到它的位置：

```
$ ./mprt.py tests/inputs/1.txt
B5ZC00
85 118 142 306 395
P07204_TRBM_HUMAN
47 115 116 382 409
P20840_SAG1_YEAST
79 109 135 248 306 348 364 402 485 501 614
```

运行上述命令后，你应该会看到默认的 `fasta` 目录已被创建。在其中，你应该能找到四个 FASTA 文件。所有后续使用这些蛋白质 ID 的运行都会更快，因为将使用缓存的数据，除非你删除下载目录，例如运行 `make clean`。

使用命令 `head -2` 查看每个文件的前两行。一些 FASTA 记录的标题相当长，所以我在这里将它们断开，这样它们就不会换行，但实际的标题必须在单行上：

```
$ head -2 fasta/*
==> fasta/A2Z669.fasta <==
>sp|A2Z669|CSPLT_ORYSI CASP-like protein 5A2 OS=Oryza sativa subsp.
 indica OX=39946 GN=OsI_33147 PE=3 SV=1
MRASRPVVHPVEAPPPAALAVAAAAVAVEAGVGAGGGAAAHGGENAQPRGVRMKDPPGAP

==> fasta/B5ZC00.fasta <==
>sp|B5ZC00|SYG_UREU1 Glycine--tRNA ligase OS=Ureaplasma urealyticum
 serovar 10 (strain ATCC 33699 / Western) OX=565575 GN=glyQS PE=3 SV=1
MKNKFKTQEELVNHLKTVGFVFANSEIYNGLANAWDYGPLGVLLKNNLKNLWWKEFVTKQ

==> fasta/P07204_TRBM_HUMAN.fasta <==
>sp|P07204|TRBM_HUMAN Thrombomodulin OS=Homo sapiens OX=9606 GN=THBD PE=1 SV=2
MLGVLVLGALALAGLGFPAPAEPQPGGSQCVEHDCFALYPGPATFLNASQICDGLRGHLM

==> fasta/P20840_SAG1_YEAST.fasta <==
>sp|P20840|SAG1_YEAST Alpha-agglutinin OS=Saccharomyces cerevisiae
 (strain ATCC 204508 / S288c) OX=559292 GN=SAG1 PE=1 SV=2
MFTFLKIILWLFSLALASAININDITFSNLEITPLTANKQPDQGWTATFDFSIADASSIR
```

运行 `make test` 查看你的程序应该通过哪些测试。当你准备好时，从头开始编写程序：

```
$ new.py -fp 'Find locations of N-glycosylation motif' mprt.py
Done, see new script "mprt.py".
```

你应该定义一个位置文件参数和一个可选的下载目录作为程序的参数：



```
class Args(NamedTuple):
    """ 命令行参数 """
    file: TextIO 
    download_dir: str 

def get_args() -> Args:
    """获取命令行参数"""

    parser = argparse.ArgumentParser(
        description='查找 N-糖基化基序的位置',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        help='UniProt ID 的输入文本文件',
                        metavar='FILE',
                        type=argparse.FileType('rt')) 

    parser.add_argument('-d',
                        '--download_dir',
                        help='下载目录',
                        metavar='DIR',
                        type=str,
                        default='fasta') 

    args = parser.parse_args()

    return Args(args.file, args.download_dir)
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO2-1)

`file` 将是一个文件句柄。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO2-2)

`download_dir` 将是一个字符串。

![3](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO2-3)

确保 `file` 参数是一个可读的文本文件。

![4](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO2-4)

`download_dir` 是一个可选的字符串，具有合理的默认值。

确保你的程序能够创建用法说明，然后从文件中打印蛋白质 ID。每个 ID 以换行符结尾，因此我将使用 `str.rstrip()`（*右去除*）方法去除右侧的任何空白：

```python
def main() -> None:
    args = get_args()
    for prot_id in map(str.rstrip, args.file):
        print(prot_id)
```

运行程序并确保你看到蛋白质 ID：

```
$ ./mprt.py tests/inputs/1.txt
A2Z669
B5ZC00
P07204_TRBM_HUMAN
P20840_SAG1_YEAST
```

如果你运行 `pytest`，你应该通过前三个测试，但第四个会失败。

## 在命令行上下载序列文件

接下来的任务是获取蛋白质序列。每个蛋白质的 UniProt 信息可以通过将蛋白质 ID 替换到 URL *http://www.uniprot.org/uniprot/{uniprot_id}* 中找到。我将修改程序以打印此字符串：

```python
def main() -> None:
    args = get_args()
    for prot_id in map(str.rstrip, args.file):
        print(f'http://www.uniprot.org/uniprot/{prot_id}')
```

你现在应该看到以下输出：

```
$ ./mprt.py tests/inputs/1.txt
http://www.uniprot.org/uniprot/A2Z669
http://www.uniprot.org/uniprot/B5ZC00
http://www.uniprot.org/uniprot/P07204_TRBM_HUMAN
http://www.uniprot.org/uniprot/P20840_SAG1_YEAST
```

将第一个 URL 粘贴到你的网页浏览器中并检查该页面。有大量数据，全部以人类可读的格式呈现。向下滚动到序列，你应该会看到 203 个氨基酸。解析此页面以提取序列会很糟糕。幸运的是，我可以在 URL 后附加 `.fasta` 并获取序列的 FASTA 文件。

在我向你展示如何使用 Python 下载序列之前，我认为你应该知道如何使用命令行工具来完成此操作。从命令行，你可以使用 `curl`（你可能需要安装）来下载序列。默认情况下，这会将文件内容打印到 `STDOUT`：

```
$ curl https://www.uniprot.org/uniprot/A2Z669.fasta
>sp|A2Z669|CSPLT_ORYSI CASP-like protein 5A2 OS=Oryza sativa subsp.
 indica OX=39946 GN=OsI_33147 PE=3 SV=1
MRASRPVVHPVEAPPPAALAVAAAAVAVEAGVGAGGGAAAHGGENAQPRGVRMKDPPGAP
GTPGGLGLRLVQAFFAAAALAVMASTDDFPSVSAFCYLVAAAILQCLWSLSLAVVDIYAL
LVKRSLRNPQAVCIFTIGDGITGTLTLGAACASAGITVLIGNDLNICANNHCASFETATA
MAFISWFALAPSCVLNFWSMASR
```

你可以将其重定向到文件：

```
$ curl https://www.uniprot.org/uniprot/A2Z669.fasta > A2Z669.fasta
```

或者使用 `-o|--output` 选项来命名输出文件：

```
$ curl -o A2Z669.fasta https://www.uniprot.org/uniprot/A2Z669.fasta
```

你也可以使用 `wget`（*web get*，可能也需要安装）来下载序列文件，如下所示：

```
$ wget https://www.uniprot.org/uniprot/A2Z669.fasta
```

无论你使用哪种工具，你现在应该有一个名为 `A2Z669.fasta` 的文件，其中包含序列数据：

```
$ cat A2Z669.fasta
>sp|A2Z669|CSPLT_ORYSI CASP-like protein 5A2 OS=Oryza sativa subsp.
 indica OX=39946 GN=OsI_33147 PE=3 SV=1
MRASRPVVHPVEAPPPAALAVAAAAVAVEAGVGAGGGAAAHGGENAQPRGVRMKDPPGAP
GTPGGLGLRLVQAFFAAAALAVMASTDDFPSVSAFCYLVAAAILQCLWSLSLAVVDIYAL
LVKRSLRNPQAVCIFTIGDGITGTLTLGAACASAGITVLIGNDLNICANNHCASFETATA
MAFISWFALAPSCVLNFWSMASR
```

我知道这是一本关于 Python 的书，但学习如何编写基本的 `bash` 程序是值得的。就像有些故事可以用俳句讲述，而另一些则是长篇小说，有些任务很容易用几个 shell 命令表达，而另一些则需要更复杂的语言中的数千行代码。有时我可以写 10 行 `bash` 来完成我需要的工作。当我写到大约 30 行 `bash` 时，我通常会转向 Python 或 Rust。

以下是我如何使用 `bash` 脚本来自动化下载蛋白质：

```bash
#!/usr/bin/env bash 

if [[ $# -ne 1 ]]; then 
    printf "usage: %s FILE\n" $(basename "$0") 
    exit 1 
fi

OUT_DIR="fasta" 
[[ ! -d "$OUT_DIR" ]] && mkdir -p "$OUT_DIR" 

while read -r PROT_ID; do 
    echo "$PROT_ID"   
    URL="https://www.uniprot.org/uniprot/${PROT_ID}" 
    OUT_FILE="$OUT_DIR/${PROT_ID}.fasta" 
    wget -q -o "$OUT_FILE" "$URL" 
done < $1 

echo "Done, see output in \"$OUT_DIR\"." 
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-1)

shebang (`#!`) 应该使用 `env`（环境）来查找 `bash`。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-2)

检查参数数量 (`$#`) 是否为 `1`。

![3](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-3)

使用程序 basename (`$0`) 打印用法说明。

![4](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-4)

以非零值退出。

![5](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-5)

定义输出目录为 `fasta`。注意在 `bash` 中，变量赋值时 `=` 两边可以没有空格。

![6](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-6)

如果输出目录不存在，则创建它。

![7](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-7)

将文件中的每一行读入 `PROT_ID` 变量。

![8](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-8)

打印当前的蛋白质 ID，以便用户知道正在发生什么。

![9](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-9)

通过在双引号内使用变量插值来构造 URL。

![10](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-10)

通过组合输出目录和蛋白质 ID 来构造输出文件名。

![11](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-11)

使用 `-q`（安静）标志调用 `wget`，将 URL 获取到输出文件中。

![12](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-12)

这从第一个位置参数 (`$1`) 读取每一行，即输入文件名。

![13](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-13)

让用户知道程序已完成以及在哪里可以找到输出。



我可以这样运行它：

```
$ ./fetch_fasta.sh tests/inputs/1.txt
A2Z669
B5ZC00
P07204_TRBM_HUMAN
P20840_SAG1_YEAST
Done, see output in "fasta".
```

现在应该有一个名为 `fasta` 的目录，其中包含四个 FASTA 文件。编写 `mprt.py` 程序的一种方法是先使用类似这样的方式获取所有输入文件，然后将 FASTA 文件作为参数提供。这是生物信息学中非常常见的模式，编写这样的 shell 脚本是记录你如何为分析获取数据的绝佳方式。请务必将此类程序始终提交到你的源代码仓库，并考虑添加一个名为 `fasta` 的 `Makefile` 目标，该名称左对齐，后跟冒号，下一行的命令缩进一个制表符：

```
fasta:
	./fetch_fasta.sh tests/inputs/1.txt
```

现在你应该能够运行 `make fasta` 来自动化获取数据的过程。通过编写程序来接受输入文件作为参数，而不是硬编码它，我可以使用这个程序和多个 `Makefile` 目标来自动化下载许多不同数据集的过程。可复现性是关键。

## 使用 Python 下载序列文件

我现在将把 `bash` 工具转换为 Python。从前面的程序可以看出，获取每个序列文件涉及几个步骤。我不希望这部分成为 `main()` 的一部分，因为它会使程序变得混乱，所以我将为此编写一个函数：

```
def fetch_fasta(fh: TextIO, fasta_dir: str) -> List[str]: 
    """ Fetch the FASTA files into the download directory """

    return [] 
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO4-1)

该函数将接受一个用于蛋白质 ID 的文件句柄和一个下载目录名，并将返回已下载或已存在的文件列表。请务必将 `typing.List` 添加到你的导入中。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO4-2)

目前，返回一个空列表。

我想这样调用它：

```
def main() -> None:
    args = get_args()
    files = fetch_fasta(args.file, args.download_dir)
    print('\n'.join(files))
```

运行你的程序，确保它编译通过且不打印任何内容。现在添加以下 Python 代码来获取序列。你需要导入 `os`、`sys` 和 [`requests`](https://oreil.ly/nYSUM)，一个用于发出网络请求的库：

```
def fetch_fasta(fh: TextIO, fasta_dir: str) -> List[str]:
    """ Fetch the FASTA files into the download directory """

    if not os.path.isdir(fasta_dir): 
        os.makedirs(fasta_dir) 

    files = [] 
    for prot_id in map(str.rstrip, fh): 
        fasta = os.path.join(fasta_dir, prot_id + '.fasta') 
        if not os.path.isfile(fasta): 
            url = f'http://www.uniprot.org/uniprot/{prot_id}.fasta' 
            response = requests.get(url) 
            if response.status_code == 200: 
                print(response.text, file=open(fasta, 'wt')) 
            else:
                print(f'Error fetching "{url}": "{response.status_code}"',
                      file=sys.stderr) 
                continue 

        files.append(fasta) 

    return files 
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-1)

如果输出目录不存在，则创建它。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-2)

创建目录及任何所需的父目录。

![3](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-3)

初始化返回的文件名列表。

![4](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-4)

从文件中读取每个蛋白质 ID。

![5](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-5)

通过组合输出目录和蛋白质 ID 来构造输出文件名。

![6](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-6)

检查文件是否已存在。

![7](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-7)

构造 FASTA 文件的 URL。

![8](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-8)

对该文件发出 *GET* 请求。

![9](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-9)

响应代码 200 表示成功。

![10](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-10)

将响应的文本写入输出文件。

![11](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-11)

向 `STDERR` 打印一条警告，说明无法获取该文件。

![12](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-12)

跳到下一次迭代。

![13](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-13)

将文件追加到返回列表。

![14](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-14)

返回现在存在于本地的文件。

`os.makedirs()` 是一个如果失败会抛出异常的函数示例。这可能是由于用户没有足够的权限创建目录，或者由于磁盘错误。我捕获并处理这样的错误有什么意义？如果我的程序无法修复问题，我觉得最好让它大声崩溃，产生一个错误代码和一个显示出了什么问题的堆栈跟踪。人类必须先解决根本问题，程序才能工作。捕获并错误处理异常比让程序崩溃要糟糕得多。

这个逻辑几乎完全反映了 `bash` 程序的逻辑。如果你再次运行你的程序，应该有一个包含四个文件的 `fasta` 目录，并且程序应该打印已下载文件的名称：

```
$ ./mprt.py tests/inputs/1.txt
fasta/A2Z669.fasta
fasta/B5ZC00.fasta
fasta/P07204_TRBM_HUMAN.fasta
fasta/P20840_SAG1_YEAST.fasta
```

## 编写正则表达式以查找基序

Rosalind 页面指出：

> 为了允许其不同形式的存在，蛋白质基序用以下简写表示：`[XY]` 表示 *X 或 Y*，`{X}` 表示 *除 X 外的任何氨基酸*。例如，N-糖基化基序写作 `N{P}[ST]{P}`。

[Prosite 网站](https://oreil.ly/aFwWe) 是一个蛋白质结构域、家族和功能位点的数据库。[N-糖基化基序的详细信息](https://oreil.ly/VrQLl) 显示了 *共识模式* `N-{P}-[ST]-{P}` 的类似约定。这两种模式都非常接近于 图 11-1 中所示的正则表达式。

![mpfb 1101](img/mpfb_1101.png)

###### 图 11-1. N-糖基化蛋白质基序的正则表达式

在这个正则表达式中，`N` 表示字面字符 *N*。`[ST]` 是一个字符类，表示字符 *S* 或 *T*。它与我在 第 5 章 中编写的用于查找 *G* 或 *C* 的正则表达式 `[GC]` 相同。`[^P]` 是一个 *取反* 字符类，这意味着它将匹配任何 *不是 P* 的字符。



有些人（好吧，主要是我）喜欢用有限状态机（FSM）的表示法来描述正则表达式，比如图 11-2 中所示的那个。想象一下模式从左侧进入。它首先需要找到字母 *N* 才能进入下一步。接下来可以是任何不是字母 *P* 的字符。之后，图中有两条通过字母 *S* 或 *T* 的交替路径，之后必须再次跟随一个非 *P* 字符。如果模式到达双圆圈，则匹配成功。

![mpfb 1102](img/mpfb_1102.png)

###### 图 11-2. 用于识别 N-糖基化基序的 FSM 图形描述

在第 8 章中，我指出了使用正则表达式查找重叠文本时的一个问题。在第一个测试文件中没有这种情况，但我用来解决这个问题的另一个数据集确实有两个重叠的基序。让我在 REPL 中演示一下：

```
>>> import re
>>> regex = re.compile('N[^P][ST][^P]')
```

我在这里使用 `re.compile()` 函数来强制正则表达式引擎解析模式并创建必要的内部代码以进行匹配。这类似于像 C 这样的编译语言使用人类可编辑和阅读的源代码，然后转换为计算机可以直接执行的机器代码。当你使用 `re.compile()` 时，这个转换只发生一次，而像 `re.search()` 这样的函数则必须在每次调用时重新编译正则表达式。

以下是蛋白质序列 *P07204_TRBM_HUMAN* 的相关部分，该模式在第一个和第二个位置都开始（参见图 11-3）。`re.findall()` 函数显示只找到了从第一个位置开始的模式：

```
>>> seq = 'NNTSYS'
>>> regex.findall(seq)
['NNTS']
```

![mpfb 1103](img/mpfb_1103.png)

###### 图 11-3. 此序列包含两个重叠的基序副本

与第 8 章一样，解决方案是使用 `?=(<`*`pattern`*`>)` 将正则表达式包装在先行断言中，而先行断言本身需要用捕获括号包装：

```
>>> regex = re.compile('(?=(N[^P][ST][^P]))')
>>> regex.findall(seq)
['NNTS', 'NTSY']
```

我需要知道匹配的位置，这可以从 `re.finditer()` 获得。这将返回一个 `re.Match` 对象列表，每个对象都有一个 `match.start()` 函数，该函数将返回匹配起始位置的零偏移索引。我需要加 1 以使用从 1 开始的计数来报告位置：

```
>>> [match.start() + 1 for match in regex.finditer(seq)]
[1, 2]
```

这应该足以让你解决剩下的问题。继续编程直到通过所有测试。务必从 Rosalind 网站下载一个数据集，并验证你的解决方案是否也能通过该数据集的测试。看看你是否还能编写一个不使用正则表达式的版本。回去研究 FSM 模型，思考如何在 Python 代码中实现这些想法。

# 解决方案

我将提供两种解决此问题的变体。两者都使用之前显示的相同 `get_args()` 和 `fetch_fasta()` 函数。第一种使用正则表达式查找基序，第二种则想象在一个正则表达式不存在的可怕、荒凉的知识荒原中如何解决这个问题。

## 解决方案 1：使用正则表达式

以下是我使用正则表达式的最终解决方案。请务必为此导入 `re` 和 `Bio.SeqIO`：

```
def main():
    args = get_args()
    files = fetch_fasta(args.file, args.download_dir) 
    regex = re.compile('(?=(N[^P][ST][^P]))') 

    for file in files: 
        prot_id, _ = os.path.splitext(os.path.basename(file)) 
        recs = SeqIO.parse(file, 'fasta') 
        if rec := next(recs): 
            if matches := list(regex.finditer(str(rec.seq))): 
                print(prot_id) 
                print(*[match.start() + 1 for match in matches]) 
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO6-1)

获取给定文件中蛋白质 ID 的序列文件。将文件放入指定的下载目录。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO6-2)

编译用于 N-糖基化基序的正则表达式。

![3](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO6-3)

遍历文件。

![4](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO6-4)

从文件的基本名称（去掉文件扩展名）获取蛋白质 ID。

![5](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO6-5)

创建一个惰性迭代器以从文件中获取 FASTA 序列。

![6](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO6-6)

尝试从迭代器中检索第一条序列记录。

![7](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO6-7)

将序列强制转换为 `str`，然后尝试查找基序的所有匹配项。

![8](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO6-8)

打印蛋白质 ID。

![9](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO6-9)

打印所有匹配项，更正为从 1 开始的计数。

在此解决方案中，我使用了 `os.path.basename()` 和 `os.path.splitext()` 函数。我经常使用这些函数，因此我想确保你完全理解它们的作用。我首先在第 2 章中介绍了 `os.path.basename()`。此函数将从可能包含目录的路径中返回文件名：

```
>>> import os
>>> basename = os.path.basename('fasta/B5ZC00.fasta')
>>> basename
'B5ZC00.fasta'
```

`os.path.splitext()` 函数会将文件名分解为文件扩展名之前的部分和扩展名：

```
>>> os.path.splitext(basename)
('B5ZC00', '.fasta')
```

文件扩展名可以提供有关文件的有用元数据。例如，你的操作系统可能知道使用 Microsoft Excel 打开以 *.xls* 或 *.xlsx* 结尾的文件。FASTA 扩展名有许多约定，包括 *.fasta*、*.fa*、*.fna*（用于核苷酸）和 *.faa*（用于氨基酸）。你可以为 FASTA 文件添加任何你喜欢的扩展名，或者根本不添加，但请记住 FASTA 文件始终是纯文本，不需要特殊应用程序来查看它。此外，仅仅因为文件具有类似 FASTA 的扩展名并不一定意味着它是一个 FASTA 文件。*买者自负*。

在前面的代码中，我不需要扩展名，因此我将其分配给变量 `_`（下划线），这是一种约定，表示我不打算使用该值。我也可以使用列表切片从函数中获取第一个元素：

```
>>> os.path.splitext(basename)[0]
'B5ZC00'
```

## 解决方案 2：编写手动解决方案

如果我要为生产用途编写这样的程序，我会使用正则表达式来查找基序。不过，在这种情况下，我想挑战自己，找到一个手动解决方案。像往常一样，我想编写一个函数来封装这个想法，所以我先将其框架化：

```
def find_motif(text: str) -> List[int]: 
    """ Find a pattern in some text """

    return [] 
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO7-1)

该函数将接受一些文本并返回一个整数列表，其中包含基序在文本中被找到的位置。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO7-2)

目前，返回空列表。

拥有函数的最大原因是编写一个测试，其中我编码了预期匹配和失败的示例：



```
def test_find_motif() -> None:
    """ 测试 find_pattern """

    assert find_motif('') == [] 
    assert find_motif('NPTX') == [] 
    assert find_motif('NXTP') == [] 
    assert find_motif('NXSX') == [0] 
    assert find_motif('ANXTX') == [1] 
    assert find_motif('NNTSYS') == [0, 1] 
    assert find_motif('XNNTSYS') == [1, 2] 
    assert find_motif('XNNTSYSXNNTSYS') == [1, 2, 8, 9] 
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO8-1)

确保函数在接收到空字符串时不会做出像抛出异常这样的傻事。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO8-2)

这应该失败，因为它的第二个位置有一个 `P`。

![3](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO8-3)

这应该失败，因为它的第四个位置有一个 `P`。

![4](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO8-4)

这应该在字符串的开头找到该基序。

![5](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO8-5)

这应该在字符串的非开头位置找到该基序。

![6](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO8-6)

这应该在字符串的开头找到重叠的基序。

![7](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO8-7)

这应该在字符串的非开头位置找到重叠的基序。

![8](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO8-8)

这是一个稍微复杂一点的模式，包含四个基序副本。

我可以将这些函数添加到我的 `mprt.py` 程序中，并在该源代码上运行 `pytest` 以确保测试*确实*如预期那样失败。现在我需要编写能通过这些测试的 `find_motif()` 代码。我决定再次使用 k-mer，所以我将引入第 9 章和第 10 章中的 `find_kmers()` 函数（当然，也会测试它，但这里省略）：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """ 在字符串中查找 k-mer """

    n = len(seq) - k + 1
    return [] if n < 1 else [seq[i:i + k] for i in range(n)]
```

由于基序长度为四个字符，我可以使用此函数在序列中查找所有 4-mer：

```
>>> from solution2_manual import find_kmers
>>> seq = 'NNTSYS'
>>> find_kmers(seq, 4)
['NNTS', 'NTSY', 'TSYS']
```

我还需要它们的位置。我在第 8 章介绍的 `enumerate()` 函数将提供序列中项目的索引和值：

```
>>> list(enumerate(find_kmers(seq, 4)))
[(0, 'NNTS'), (1, 'NTSY'), (2, 'TSYS')]
```

我可以在迭代时像这样解包每个位置和 k-mer：

```
>>> for i, kmer in enumerate(find_kmers(seq, 4)):
...     print(i, kmer)
...
0 NNTS
1 NTSY
2 TSYS
```

取第一个 k-mer `NNTS`。测试此模式的一种方法是手动检查每个索引：

```
>>> kmer = 'NNTS'
>>> kmer[0] == 'N' and kmer[1] != 'P' and kmer[2] in 'ST' and kmer[3] != 'P'
True
```

我知道前两个 k-mer 应该匹配，这得到了证实：

```
>>> for i, kmer in enumerate(find_kmers(seq, 4)):
...   kmer[0] == 'N' and kmer[1] != 'P' and kmer[2] in 'ST' and kmer[3] != 'P'
...
True
True
False
```

虽然有效，但这很繁琐。我想将这段代码隐藏在一个函数中：

```
def is_match(seq: str) -> bool:
    """ 查找 N-糖基化位点 """

    return len(seq) == 4 and (seq[0] == 'N' and seq[1] != 'P'
                              and seq[2] in 'ST' and seq[3] != 'P')
```

这是我为该函数编写的一个测试：

```
def test_is_match() -> None:
    """ 测试 is_match """

    assert not is_match('') 
    assert is_match('NASA') 
    assert is_match('NATA')
    assert not is_match('NATAN') 
    assert not is_match('NPTA') 
    assert not is_match('NASP') 
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO9-1)

如果一个函数接受字符串参数，我总是会用空字符串进行测试。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO9-2)

接下来的两个序列应该匹配。

![3](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO9-3)

这个序列太长了，应该被拒绝。

![4](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO9-4)

这个序列的第二个位置有一个 `P`，应该被拒绝。

![5](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO9-5)

这个序列的第四个位置有一个 `P`，应该被拒绝。

这使得代码更具可读性：

```
>>> for i, kmer in enumerate(find_kmers(seq, 4)):
...     print(i, kmer, is_match(kmer))
...
0 NNTS True
1 NTSY True
2 TSYS False
```

我只想要匹配的 k-mer。我可以使用我在第 5 章和第 6 章展示的带守卫的 `if` 表达式来编写：

```
>>> kmers = list(enumerate(find_kmers(seq, 4)))
>>> [i for i, kmer in kmers if is_match(kmer)]
[0, 1]
```

或者使用我在第 9 章展示的 `starfilter()` 函数：

```
>>> from iteration_utilities import starfilter
>>> list(starfilter(lambda i, s: is_match(s), kmers))
[(0, 'NNTS'), (1, 'NTSY')]
```

我只想要每个元组的第一个元素，所以我可以使用 `map()` 来选择它们：

```
>>> matches = starfilter(lambda i, s: is_match(s), kmers)
>>> list(map(lambda t: t[0], matches))
[0, 1]
```

值得一提的是，Haskell 广泛使用元组，并在 prelude 中包含两个方便的函数：`fst()` 用于获取 2-元组的第一个元素，`snd()` 用于获取第二个。请务必为此代码导入 `typing.Tuple`：

```
def fst(t: Tuple[Any, Any]) -> Any:
    return t[0]

def snd(t: Tuple[Any, Any]) -> Any:
    return t[1]
```

有了这些函数，我可以像这样消除 `starfilter()`：

```
>>> list(map(fst, filter(lambda t: is_match(snd(t)), kmers)))
[0, 1]
```

但请注意，如果我尝试使用我展示过几次的 `filter()`/`starmap()` 技术，会有一个非常微妙的 bug：

```
>>> from itertools import starmap
>>> list(filter(None, starmap(lambda i, s: i if is_match(s) else None, kmers)))
[1]
```

它只返回第二个匹配项。为什么？这是由于将 `None` 用作 `filter()` 的谓词。根据 `help(filter)`，“如果 [该] 函数是 `None`，则返回为真的项目。”在第 1 章，我介绍了真值和假值的概念。布尔值 `True` 和 `False` 分别由整数值 `1` 和 `0` 表示；因此，实际的数字零（无论是 `int` 还是 `float`）在技术上是 `False`，这意味着任何非零数字都不是 `False`，或者可以说是真值。Python 会在布尔上下文中评估许多数据类型，以决定它们是真值还是假值。

在这种情况下，将 `None` 用作 `filter()` 的谓词会导致它移除数字 `0`：

```
>>> list(filter(None, [1, 0, 2]))
[1, 2]
```

我从 Perl 和 JavaScript 转到 Python，这两种语言在不同上下文中也会默默地强制转换值，所以我对这种行为并不感到惊讶。如果你来自像 Java、C 或 Haskell 这样类型更严格的语言，这可能会非常令人困扰。我经常觉得，如果你确切地知道自己在做什么，Python 是一门非常强大的语言。这是一个很高的标准，因此在编写 Python 时，大量使用类型和测试极其重要。



最终，我觉得列表推导式是最易读的。以下是我编写函数来手动识别蛋白质基序的方法：

```python
def find_motif(text: str) -> List[int]:
    """ Find a pattern in some text """

    kmers = list(enumerate(find_kmers(text, 4))) 
    return [i for i, kmer in kmers if is_match(kmer)] 
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO10-1)

从文本中获取 4-mer 的位置和值。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO10-2)

选择那些与基序匹配的 k-mer 的位置。

使用这个函数几乎与我使用正则表达式的方式相同，这正是将复杂性隐藏在函数背后的意义所在：

```python
def main() -> None:
    args = get_args()
    files = fetch_fasta(args.file, args.download_dir)

    for file in files:
        prot_id, _ = os.path.splitext(os.path.basename(file))
        recs = SeqIO.parse(file, 'fasta')
        if rec := next(recs):
            if matches := find_motif(str(rec.seq)): 
                pos = map(lambda p: p + 1, matches) 
                print('\n'.join([prot_id, ' '.join(map(str, pos))])) 
```

![1](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO11-1)

尝试查找任何与基序匹配的内容。

![2](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO11-2)

匹配结果是一个基于 0 的索引列表，因此每个索引加 1。

![3](img/#ch11.html_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO11-3)

将整数值转换为字符串，并用空格连接它们以进行打印。

虽然这可以工作，并且编写过程很有趣（效果可能因人而异），但我不想使用或维护这段代码。我希望它能让你感受到正则表达式为我们做了多少工作。正则表达式让我能够描述*我想要什么*，而不是*如何得到它*。

# 进一步探索

[真核生物线性基序数据库示例](http://elm.eu.org/elms)提供了用于查找定义蛋白质功能位点的基序的正则表达式。编写一个程序，在给定的 FASTA 文件集中搜索任何模式的任何出现。

# 回顾

本章要点：

*   你可以使用像`curl`和`wget`这样的命令行工具从互联网获取数据。有时为此类任务编写 shell 脚本是合理的，有时使用像 Python 这样的语言来编码会更好。

*   正则表达式可以找到 N-糖基化基序，但有必要将其包装在前瞻断言和捕获括号中以找到重叠的匹配项。

*   可以手动找到 N-糖基化基序，但这并不容易。

*   当你需要将文件名与扩展名分开时，`os.path.splitext()`函数很有用。

*   文件扩展名是约定，可能不可靠。

# 第 12 章。从蛋白质推断 mRNA：列表的乘积与归约

如[the Rosalind mRNA challenge](https://oreil.ly/ZYelo)中所述，本程序的目标是找到可能产生给定蛋白质序列的 mRNA 字符串的数量。你会看到这个数字可能变得非常大，因此最终答案将是除以给定值后的余数。我希望能通过尝试生成可能被特定模式匹配的所有字符串，来展示我如何能够反转正则表达式的作用。我还将展示如何创建数字和列表的乘积，以及如何将任何值列表*归约*为单个值，并在此过程中讨论一些可能导致问题的内存问题。

你将学习：

*   如何使用`functools.reduce()`函数创建一个用于乘法的数学`product()`函数

*   如何使用 Python 的取模（`%`）运算符

*   关于缓冲区溢出问题

*   什么是幺半群

*   如何通过交换键和值来反转字典

# 开始

你应该在仓库的*12_mrna*目录中工作。首先将第一个解决方案复制到程序`mrna.py`：

```bash
$ cd 12_mrna/
$ cp solution1_dict.py mrna.py
```

像往常一样，首先检查用法：

```bash
$ ./mrna.py -h
usage: mrna.py [-h] [-m int] protein

Inferring mRNA from Protein

positional arguments:
  protein               Input protein or file 

optional arguments:
  -h, --help            show this help message and exit
  -m int, --modulo int  Modulo value (default: 1000000) 
```

![1](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO1-1)

必需的位置参数是蛋白质序列或包含蛋白质序列的文件。

![2](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO1-2)

`--modulo`选项默认为 1,000,000。

使用 Rosalind 示例*MA*运行程序，并验证它打印`12`，这是可能编码此蛋白质序列的 mRNA 序列数量对 1,000,000 取模的结果：

```bash
$ ./mrna.py MA
12
```

程序还将读取包含序列的输入文件。第一个输入文件有一个长度为 998 个残基的序列，结果应该是`448832`：

```bash
$ ./mrna.py tests/inputs/1.txt
448832
```

使用其他输入运行程序，并使用`make test`执行测试。当你确信你理解了程序应该如何工作时，重新开始：

```bash
$ new.py -fp 'Infer mRNA from Protein' mrna.py
Done, see new script "mrna.py".
```

按照用法中描述的方式定义参数。蛋白质可以是字符串或文件名，但我选择将参数建模为字符串。如果用户提供文件，我将读取内容并将其传递给程序，正如我在第 3 章中首次展示的那样：

```python
class Args(NamedTuple):
    """ Command-line arguments """
    protein: str 
    modulo: int 

def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Infer mRNA from Protein',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('protein', 
                        metavar='protein',
                        type=str,
                        help='Input protein or file')

    parser.add_argument('-m', 
                        '--modulo',
                        metavar='int',
                        type=int,
                        default=1000000,
                        help='Modulo value')

    args = parser.parse_args()

    if os.path.isfile(args.protein): 
        args.protein = open(args.protein).read().rstrip()

    return Args(args.protein, args.modulo)
```

![1](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO2-1)

必需的`protein`参数应该是一个字符串，可以是文件名。

![2](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO2-2)

`modulo`选项是一个整数，默认为`1000000`。

![3](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO2-5)

如果`protein`参数指定了一个现有文件，则从该文件读取蛋白质序列。

更改你的`main()`以打印蛋白质序列：

```python
def main() -> None:
    args = get_args()
    print(args.protein)
```

验证你的程序从命令行和文件中都打印了蛋白质：

```bash
$ ./mrna.py MA
MA
$ ./mrna.py tests/inputs/1.txt | wc -c 
  998
```

![1](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO3-1)

`wc`的`-c`选项表示我只想统计输入中*字符*的数量。



你的程序应该通过前两个测试，但第三个测试会失败。

## 创建列表的乘积

当输入为 *MA* 时，程序应打印响应 `12`，这是可能产生该蛋白质序列的 mRNA 字符串的数量，如 图 12-1 所示。使用与 第 7 章 相同的 RNA 编码表，我看到氨基酸甲硫氨酸 (*M*) 由 mRNA 密码子序列 *AUG* 编码，^(1) 丙氨酸 (*A*) 有四种可能的密码子 (*GCA*, *GCC*, *GCG*, *GCU*)，而终止密码子有三种 (*UAA*, *UAG*, *UGA*)。这三组的乘积是 1 × 4 × 3 = 12。

![mpfb 1201](img/mpfb_1201.png)

###### 图 12-1. 编码蛋白质序列 MA 的所有密码子的笛卡尔积产生 12 个 mRNA 序列

在 第 9 章 中，我介绍了 `itertools.product()` 函数，它将从值列表中生成笛卡尔积。我可以在 REPL 中这样生成 12 个密码子的所有可能组合：

```
>>> from itertools import product
>>> from pprint import pprint
>>> combos = product(*codons)
```

如果你尝试打印 `combos` 以查看内容，你会发现它不是一个值列表，而是一个 *product 对象*。也就是说，这是另一个惰性对象，它会等到你需要值时才产生它们：

```
>>> pprint(combos)
<itertools.product object at 0x7fbdd822dac0>
```

我可以使用 `list()` 函数来强制获取值：

```
>>> pprint(list(combos))
[('AUG', 'GCA', 'UAA'),
 ('AUG', 'GCA', 'UAG'),
 ('AUG', 'GCA', 'UGA'),
 ('AUG', 'GCC', 'UAA'),
 ('AUG', 'GCC', 'UAG'),
 ('AUG', 'GCC', 'UGA'),
 ('AUG', 'GCG', 'UAA'),
 ('AUG', 'GCG', 'UAG'),
 ('AUG', 'GCG', 'UGA'),
 ('AUG', 'GCU', 'UAA'),
 ('AUG', 'GCU', 'UAG'),
 ('AUG', 'GCU', 'UGA')]
```

我想向你展示一个潜伏的小 bug。再次尝试打印 combos：

```
>>> pprint(list(combos))
[]
```

这个 product 对象，就像生成器一样，只会产生一次值，然后就会耗尽。所有后续调用都将产生一个空列表。要保存结果，我需要将强制转换后的列表保存到一个变量中：

```
>>> combos = list(product(*codons))
```

这个乘积的长度是 `12`，意味着有 12 种方式将这些氨基酸组合起来产生序列 *MA*：

```
>>> len(combos)
12
```

## 使用模乘法避免溢出

随着输入蛋白质序列长度的增长，可能的组合数量将变得极其庞大。例如，第二个测试使用了一个包含 998 个残基的蛋白质，导致大约 8.98 × 10²⁹ 个假定的 mRNA 序列。Rosalind 挑战指出：

> 由于内存考虑，大多数语言内置的数据格式对整数的大小都有上限：在某些版本的 Python 中，`int` 变量可能要求不大于 2³¹−1，即 2,147,483,647。因此，为了处理 Rosalind 中的非常大的数字，我们需要设计一个系统，允许我们操作大数字而无需实际存储大数字。

非常大的数字存在超出整数大小内存限制的风险，尤其是在较旧的 32 位系统上。为避免这种情况，最终答案应该是组合数 *对* 1,000,000 取模的结果。模运算返回一个数除以另一个数的余数。例如，5 模 2 = 1，因为 5 除以 2 商 2 余 1。Python 有 `%` 运算符来计算模：

```
>>> 5 % 2
1
```

998 个残基蛋白质的答案是 448,832，这是 8.98 × 10²⁹ 除以 1,000,000 后的余数：

```
$ ./mrna.py tests/inputs/1.txt
448832
```

在 第 5 章 中，我介绍了用于数学运算的 NumPy 模块。正如你可能预料的那样，有一个 `numpy.prod()` 函数可以计算数字列表的乘积。不幸的是，当我尝试计算像 1,000 的阶乘这样大的数时，它可能会静默失败并返回 `0`：

```
>>> import numpy as np
>>> np.prod(range(1, 1001))
0
```

这里的问题在于 NumPy 是用 C 实现的，它比 Python 更快，而 C 代码试图存储一个比整数可用内存更大的数字。不幸的结果是 `0`。通常称这种错误为 *缓冲区溢出*，这里的缓冲区是一个整数变量，但它也可能是字符串、浮点数、列表或任何其他容器。一般来说，Python 程序员不必像其他语言的程序员那样担心内存分配，但在这里我必须意识到底层库的限制。由于 `int` 的最大大小可能因机器而异，`numpy.prod()` 是一个不可靠的解决方案，应该避免使用。

自 Python 3.8 起，存在一个 `math.prod()` 函数，可以计算非常大的乘积，例如 1,000 的阶乘。这是因为所有计算都在 Python 内部进行，而 Python 中的整数实际上是 *无界的*，这意味着它们仅受你机器上可用内存的限制。尝试在你的计算机上运行这个：

```
>>> import math
>>> math.prod(range(1, 1001))
```

然而，请注意，当我应用模运算时，结果是 `0`：

```
>>> math.prod(range(1, 1001)) % 1000000
0
```

我再次遇到了静默失败的溢出，这次是由于 Python 在除法运算中使用了 `float`，这是一种有界类型。对于提供的测试，如果你使用 `math.prod()` 并对结果取模，应该不会遇到问题。在解决方案中，我将展示一种使用模运算计算任意大小数字集合乘积的方法，以避免整数溢出。这应该足以让你解决问题。继续努力，直到你的程序通过所有测试。

# 解决方案

我提供了三个解决方案，它们主要区别在于用于表示 RNA 翻译信息的字典结构以及如何计算数字列表的数学乘积。

## 解决方案 1：使用字典作为 RNA 密码子表

对于我的第一个解决方案，我使用了 第 7 章 中的 RNA 密码子表来查找每个残基的密码子数量：

```
>>> c2aa = {
...     'AAA': 'K', 'AAC': 'N', 'AAG': 'K', 'AAU': 'N', 'ACA': 'T',
...     'ACC': 'T', 'ACG': 'T', 'ACU': 'T', 'AGA': 'R', 'AGC': 'S',
...     'AGG': 'R', 'AGU': 'S', 'AUA': 'I', 'AUC': 'I', 'AUG': 'M',
...     'AUU': 'I', 'CAA': 'Q', 'CAC': 'H', 'CAG': 'Q', 'CAU': 'H',
...     'CCA': 'P', 'CCC': 'P', 'CCG': 'P', 'CCU': 'P', 'CGA': 'R',
...     'CGC': 'R', 'CGG': 'R', 'CGU': 'R', 'CUA': 'L', 'CUC': 'L',
...     'CUG': 'L', 'CUU': 'L', 'GAA': 'E', 'GAC': 'D', 'GAG': 'E',
...     'GAU': 'D', 'GCA': 'A', 'GCC': 'A', 'GCG': 'A', 'GCU': 'A',
...     'GGA': 'G', 'GGC': 'G', 'GGG': 'G', 'GGU': 'G', 'GUA': 'V',
...     'GUC': 'V', 'GUG': 'V', 'GUU': 'V', 'UAC': 'Y', 'UAU': 'Y',
...     'UCA': 'S', 'UCC': 'S', 'UCG': 'S', 'UCU': 'S', 'UGC': 'C',
...     'UGG': 'W', 'UGU': 'C', 'UUA': 'L', 'UUC': 'F', 'UUG': 'L',
...     'UUU': 'F', 'UAA': '*', 'UAG': '*', 'UGA': '*',
... }
```

我想遍历蛋白质序列 *MA* 中的每个氨基酸加上终止密码子，以找到所有编码密码子。请注意，来自 Rosalind 的序列不以终止密码子结尾，所以我必须附加 `*`。我可以使用带有守卫的列表推导式来表达这一点：

```
>>> protein = 'MA'
>>> for aa in protein + '*':
...     print(aa, [c for c, res in c2aa.items() if res == aa])
...
M ['AUG']
A ['GCA', 'GCC', 'GCG', 'GCU']
* ['UAA', 'UAG', 'UGA']
```

我不需要编码给定残基的实际密码子列表，只需要数量，我可以使用 `len()` 函数找到：

```
>>> possible = [
...     len([c for c, res in c2aa.items() if res == aa])
...     for aa in protein + '*'
... ]
>>>
>>> possible
[1, 4, 3]
```



答案在于将这些值相乘。在上一节中，我建议你可以使用 `math.prod()` 函数：

```
>>> import math
>>> math.prod(possible)
12
```

虽然这能完美运行，但我想借此机会谈谈将一系列值*归约*为单个值的概念。在第 5 章中，我介绍了 `sum()` 函数，它会将数字 1、4 和 3 相加得到结果 8：

```
>>> sum(possible)
8
```

它是成对进行的，先将 1 + 4 得到 5，然后将 5 + 3 得到 8。如果我将 `+` 运算符改为 `*`，那么我得到的是乘积，结果是 12，如图 12-2 所示。

![mpfb 1202](img/mpfb_1202.png)

###### 图 12-2\. 使用加法和乘法归约数字列表

这就是归约一系列值背后的思想，而这正是 `functools.reduce()` 函数帮助我们做的事情。这是另一个高阶函数，就像我在本书中使用的 `filter()`、`map()` 等函数一样，但有一个重要的区别：`lambda` 函数将接收*两个*参数，而不是一个。文档展示了如何编写 `sum()`：

```
reduce(...)
    reduce(function, sequence[, initial]) -> value

    Apply a function of two arguments cumulatively to the items of a sequence,
    from left to right, so as to reduce the sequence to a single value.
    For example, reduce(lambda x, y: x+y, [1, 2, 3, 4, 5]) calculates
    ((((1+2)+3)+4)+5).  If initial is present, it is placed before the items
    of the sequence in the calculation, and serves as a default when the
    sequence is empty.
```

以下是我如何使用它来编写自己的 `sum()` 版本：

```
>>> from functools import reduce
>>> reduce(lambda x, y: x + y, possible)
8
```

要创建乘积，我可以将加法改为乘法：

```
>>> reduce(lambda x, y: x * y, possible)
12
```

我可以使用 `functools.reduce()` 来编写自己的 `product()` 函数：

```
def product(xs: List[int]) -> int: 
    """ Return the product """

    return reduce(lambda x, y: x * y, xs, 1) 
```

![1](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO4-1)

返回整数列表的乘积。

![2](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO4-2)

使用 `functools.reduce()` 函数逐步乘以这些值。使用 `1` 作为初始结果，以确保空列表返回 `1`。

我为什么要这样做？一方面是出于求知欲，另一方面我也想展示如何利用这一点来编写一个不依赖于 Python 无界整数的函数，而当前版本正是如此。为了在归约的任何步骤中避免溢出，我需要将取模操作整合到函数本身中，而不是应用于最终结果。鉴于我不是数学高手，我不知道如何编写这样的函数。我在网上搜索并找到了一些代码，将其修改为如下形式：

```
def mulmod(a: int, b: int, mod: int) -> int: 
    """ Multiplication with modulo """

    def maybemod(x): 
        ret = (x % mod) if mod > 1 and x > mod else x
        return ret or x 

    res = 0 
    a = maybemod(a) 
    while b > 0: 
        if b % 2 == 1: 
            res = maybemod(res + a) 

        a = maybemod(a * 2) 
        b //= 2 

    return res
```

![1](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-1)

`mulmod()` 函数接受两个整数 `a` 和 `b`，以及一个整数模值 `mod` 进行乘法运算。

![2](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-2)

这是一个围绕 `mod` 值的闭包，可能返回一个模 `mod` 的值。

![3](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-3)

如果结果是 `0`，则返回原始值；否则，返回计算后的值。

![4](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-4)

初始化结果。

![5](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-5)

可能减小 `a` 的大小。

![6](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-6)

当 `b` 大于 `0` 时循环。

![7](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-7)

检查 `b` 是否为奇数。

![8](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-8)

将 `a` 加到结果上，并可能对结果取模。

![9](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-9)

将 `a` 翻倍，并可能对值取模。

![10](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO5-10)

使用地板除法将 `b` 减半，最终得到 `0` 并终止循环。

以下是我编写的测试：

```
def test_mulmod() -> None:
    """ Text mulmod """

    assert mulmod(2, 4, 3) == 2
    assert mulmod(9223372036854775807, 9223372036854775807, 1000000) == 501249
```

我选择这些大数字是因为它们是我机器上的 `sys.maxsize`：

```
>>> import sys
>>> sys.maxsize
9223372036854775807
```

请注意，这与我从 `math.prod()` 得到的答案相同，但我的版本不依赖于 Python 的动态整数大小，并且（在很大程度上）不受我机器可用内存的限制：

```
>>> import math
>>> math.prod([9223372036854775807, 9223372036854775807]) % 1000000
501249
```

为了整合这一点，我编写了一个 `modprod()` 函数并添加了如下测试：

```
def modprod(xs: List[int], modulo: int) -> int:
    """ Return the product modulo a value """

    return reduce(lambda x, y: mulmod(x, y, modulo), xs, 1)

def test_modprod() -> None:
    """ Test modprod """

    assert modprod([], 3) == 1
    assert modprod([1, 4, 3], 1000000) == 12
    n = 9223372036854775807
    assert modprod([n, n], 1000000) == 501249
```

请注意，它可以处理前面 1,000 的阶乘的例子。这个答案仍然太大无法打印，但关键在于答案不是 `0`：

```
>>> modprod(range(1, 1001), 1000000)
```

最终答案是这些数字的乘积对给定参数取模的结果。以下是我如何将所有内容整合在一起：



```
def main() -> None:
    args = get_args()
    codon_to_aa = { 
        'AAA': 'K', 'AAC': 'N', 'AAG': 'K', 'AAU': 'N', 'ACA': 'T',
        'ACC': 'T', 'ACG': 'T', 'ACU': 'T', 'AGA': 'R', 'AGC': 'S',
        'AGG': 'R', 'AGU': 'S', 'AUA': 'I', 'AUC': 'I', 'AUG': 'M',
        'AUU': 'I', 'CAA': 'Q', 'CAC': 'H', 'CAG': 'Q', 'CAU': 'H',
        'CCA': 'P', 'CCC': 'P', 'CCG': 'P', 'CCU': 'P', 'CGA': 'R',
        'CGC': 'R', 'CGG': 'R', 'CGU': 'R', 'CUA': 'L', 'CUC': 'L',
        'CUG': 'L', 'CUU': 'L', 'GAA': 'E', 'GAC': 'D', 'GAG': 'E',
        'GAU': 'D', 'GCA': 'A', 'GCC': 'A', 'GCG': 'A', 'GCU': 'A',
        'GGA': 'G', 'GGC': 'G', 'GGG': 'G', 'GGU': 'G', 'GUA': 'V',
        'GUC': 'V', 'GUG': 'V', 'GUU': 'V', 'UAC': 'Y', 'UAU': 'Y',
        'UCA': 'S', 'UCC': 'S', 'UCG': 'S', 'UCU': 'S', 'UGC': 'C',
        'UGG': 'W', 'UGU': 'C', 'UUA': 'L', 'UUC': 'F', 'UUG': 'L',
        'UUU': 'F', 'UAA': '*', 'UAG': '*', 'UGA': '*',
    }

    possible = [ 
        len([c for c, res in codon_to_aa.items() if res == aa])
        for aa in args.protein + '*'
    ]
    print(modprod(possible, args.modulo)) 
```

![1](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO6-1)

一个将 RNA 密码子编码为氨基酸的字典。

![2](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO6-2)

遍历蛋白质的残基加上终止密码子，然后找出与给定氨基酸匹配的密码子数量。

![3](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO6-3)

打印可能性的乘积对给定值取模的结果。

## 解决方案 2：反转键值对

对于下一个解决方案，我决定反转 RNA 密码子字典的键和值，这样唯一的氨基酸就构成了键，而值则是密码子的列表。了解如何像这样翻转字典很方便，但它只在值是唯一的情况下才有效。例如，我可以创建一个查找表，从像 `A` 或 `T` 这样的 DNA 碱基映射到它们的名称：

```
>>> base_to_name = dict(A='adenine', G='guanine', C='cytosine', T='thymine')
>>> base_to_name['A']
'adenine'
```

为了反转它，以便我能从名称映射到碱基，我可以使用 `dict.items()` 来获取键/值对：

```
>>> list(base_to_name.items())
[('A', 'adenine'), ('G', 'guanine'), ('C', 'cytosine'), ('T', 'thymine')]
```

然后我通过 `reversed()` 对它们进行 `map()` 操作来翻转它们，最后将结果传递给 `dict()` 函数来创建一个字典：

```
>>> dict(map(reversed, base_to_name.items()))
{'adenine': 'A', 'guanine': 'G', 'cytosine': 'C', 'thymine': 'T'}
```

然而，如果我在第一个解决方案的 RNA 密码子表上尝试这个，我会得到这个：

```
>>> pprint(dict(map(reversed, c2aa.items())))
{'*': 'UGA',
 'A': 'GCU',
 'C': 'UGU',
 'D': 'GAU',
 'E': 'GAG',
 'F': 'UUU',
 'G': 'GGU',
 'H': 'CAU',
 'I': 'AUU',
 'K': 'AAG',
 'L': 'UUG',
 'M': 'AUG',
 'N': 'AAU',
 'P': 'CCU',
 'Q': 'CAG',
 'R': 'CGU',
 'S': 'UCU',
 'T': 'ACU',
 'V': 'GUU',
 'W': 'UGG',
 'Y': 'UAU'}
```

你可以看到我丢失了大部分密码子。只有 `M` 和 `W` 只有一个密码子。其他的都怎么了？在创建字典时，Python 会用最新的值覆盖键的任何现有值。例如，在原始表中，`UUG` 是为 `L` 指定的最后一个值，所以那是保留下来的值。只需记住这个反转字典键/值的技巧，并确保值是唯一。值得一提的是，如果我需要这样做，我会使用 `collections.defaultdict()` 函数：

```
>>> from collections import defaultdict
>>> aa2codon = defaultdict(list)
>>> for k, v in c2aa.items():
...     aa2codon[v].append(k)
...
>>> pprint(aa2codon)
defaultdict(<class 'list'>,
            {'*': ['UAA', 'UAG', 'UGA'],
             'A': ['GCA', 'GCC', 'GCG', 'GCU'],
             'C': ['UGC', 'UGU'],
             'D': ['GAC', 'GAU'],
             'E': ['GAA', 'GAG'],
             'F': ['UUC', 'UUU'],
             'G': ['GGA', 'GGC', 'GGG', 'GGU'],
             'H': ['CAC', 'CAU'],
             'I': ['AUA', 'AUC', 'AUU'],
             'K': ['AAA', 'AAG'],
             'L': ['CUA', 'CUC', 'CUG', 'CUU', 'UUA', 'UUG'],
             'M': ['AUG'],
             'N': ['AAC', 'AAU'],
             'P': ['CCA', 'CCC', 'CCG', 'CCU'],
             'Q': ['CAA', 'CAG'],
             'R': ['AGA', 'AGG', 'CGA', 'CGC', 'CGG', 'CGU'],
             'S': ['AGC', 'AGU', 'UCA', 'UCC', 'UCG', 'UCU'],
             'T': ['ACA', 'ACC', 'ACG', 'ACU'],
             'V': ['GUA', 'GUC', 'GUG', 'GUU'],
             'W': ['UGG'],
             'Y': ['UAC', 'UAU']})
```

这是我在以下解决方案中使用的数据结构。我还展示了如何使用 `math.prod()` 函数，而不是自己编写：

```
def main():
    args = get_args()
    aa_to_codon = { 
        'A': ['GCA', 'GCC', 'GCG', 'GCU'],
        'C': ['UGC', 'UGU'],
        'D': ['GAC', 'GAU'],
        'E': ['GAA', 'GAG'],
        'F': ['UUC', 'UUU']
        'G': ['GGA', 'GGC', 'GGG', 'GGU'],
        'H': ['CAC', 'CAU'],
        'I': ['AUA', 'AUC', 'AUU'],
        'K': ['AAA', 'AAG'],
        'L': ['CUA', 'CUC', 'CUG', 'CUU', 'UUA', 'UUG'],
        'M': ['AUG'],
        'N': ['AAC', 'AAU'],
        'P': ['CCA', 'CCC', 'CCG', 'CCU'],
        'Q': ['CAA', 'CAG'],
        'R': ['AGA', 'AGG', 'CGA', 'CGC', 'CGG', 'CGU'],
        'S': ['AGC', 'AGU', 'UCA', 'UCC', 'UCG', 'UCU'],
        'T': ['ACA', 'ACC', 'ACG', 'ACU'],
        'V': ['GUA', 'GUC', 'GUG', 'GUU'],
        'W': ['UGG'],
        'Y': ['UAC', 'UAU'],
        '*': ['UAA', 'UAG', 'UGA'],
    }

    possible = [len(aa_to_codon[aa]) for aa in args.protein + '*'] 
    print(math.prod(possible) % args.modulo) 
```

![1](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO7-1)

使用残基作为键，密码子作为值来表示字典。

![2](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO7-2)

找出蛋白质序列加上终止密码子中每个氨基酸对应的密码子数量。

![3](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO7-3)

使用 `math.prod()` 计算乘积，然后应用取模运算符。

这个版本短得多，并且假设机器有足够的内存来计算乘积。（Python 会处理表示天文数字所需的内存。）对于 Rosalind 提供给我的所有数据集，这都是正确的，但你可能有一天会遇到需要使用像 `mulmod()` 这样的函数的情况。

## 解决方案 3：编码最小信息

之前的解决方案编码的信息比找到解决方案所需的要多。由于我只需要编码给定氨基酸的密码子的*数量*，而不是实际的列表，我可以改为创建这个查找表：

```
>>> codons = {
...     'A': 4, 'C': 2, 'D': 2, 'E': 2, 'F': 2, 'G': 4, 'H': 2, 'I': 3,
...     'K': 2, 'L': 6, 'M': 1, 'N': 2, 'P': 4, 'Q': 2, 'R': 6, 'S': 6,
...     'T': 4, 'V': 4, 'W': 1, 'Y': 2, '*': 3,
... }
```

列表推导式将返回乘积所需的数字。我将在这里使用 `1` 作为 `dict.get()` 的默认参数，以防我找到一个不在我的字典中的残基：

```
>>> [codons.get(aa, 1) for aa in 'MA*']
[1, 4, 3]
```

从而得到以下代码：



```
def main():
    args = get_args()
    codons = { 
        'A': 4, 'C': 2, 'D': 2, 'E': 2, 'F': 2, 'G': 4, 'H': 2, 'I': 3,
        'K': 2, 'L': 6, 'M': 1, 'N': 2, 'P': 4, 'Q': 2, 'R': 6, 'S': 6,
        'T': 4, 'V': 4, 'W': 1, 'Y': 2, '*': 3,
    }
    nums = [codons.get(aa, 1) for aa in args.protein + '*'] 
    print(math.prod(nums) % args.modulo) 
```

![1](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO8-1)

编码每种氨基酸的密码子数量。

![2](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO8-2)

找出每种氨基酸加上终止密码子的密码子数量。

![3](img/#ch12.html_co_inferring_mrna_from_protein___span_class__keep_together__products_and_reductions_of_lists__span__CO8-3)

打印组合数的乘积对给定值取模的结果。

# 进一步探索

从某种意义上说，我通过创建匹配的所有可能字符串，反转了正则表达式匹配的概念。也就是说，能够产生蛋白质 *MA* 的 12 种模式如下所示：

```
$ ./show_patterns.py MA
    1: AUGGCAUAA
    2: AUGGCAUAG
    3: AUGGCAUGA
    4: AUGGCCUAA
    5: AUGGCCUAG
    6: AUGGCCUGA
    7: AUGGCGUAA
    8: AUGGCGUAG
    9: AUGGCGUGA
   10: AUGGCUUAA
   11: AUGGCUUAG
   12: AUGGCUUGA
```

本质上，我可以尝试利用这些信息创建一个统一的正则表达式。这可能不容易，甚至不可能实现，但这个想法或许能帮助我找到蛋白质的基因组来源。例如，前两个序列的区别在于它们的最后一个碱基。*A* 和 *G* 之间的交替可以用字符类 `[AG]` 来表示：

```
 AUGGCAUAA
+ AUGGCAUAG
  ---------
  AUGGCAUA[AG]
```

你能编写一个工具，将多个正则表达式模式合并成一个吗？

# 复习

本章要点：

*   `itertools.product()` 函数将创建一系列可迭代对象的笛卡尔积。

*   `functools.reduce()` 是一个高阶函数，提供了一种将可迭代对象中连续的元素对进行组合的方法。

*   Python 的 `%`（取模）运算符将返回除法后的余数。

*   同质的数字和字符串列表可以通过加法、乘法和连接等幺半群操作归约为单个值。

*   具有唯一值的字典可以通过交换键和值来反转。

*   Python 中整数值的大小仅受可用内存的限制。

^(1) 虽然还有其他可能的起始密码子，但这是 Rosalind 问题中唯一考虑的密码子。

# 第 13 章. 限制性酶切位点：使用、测试和共享代码

DNA 中的*回文*序列是指从 5'到 3'的碱基对序列在两条链上是相同的。例如，图 13-1 显示了 DNA 序列 *GCATGC* 的反向互补序列就是其自身。

![mpfb 1301](img/mpfb_1301.png)

###### 图 13-1. 反向回文序列等于其反向互补序列

我可以在代码中验证这一点：

```
>>> from Bio import Seq
>>> seq = 'GCATGC'
>>> Seq.reverse_complement(seq) == seq
True
```

正如 [Rosalind REVP 挑战](https://oreil.ly/w3Tdm) 中所述，限制性内切酶能够识别并切割特定的 DNA 回文序列，这些序列被称为限制性酶切位点。它们的长度通常在 4 到 12 个核苷酸之间。本练习的目标是找到 DNA 序列中每一个假定的限制性酶切位点的位置。解决这个问题的代码可能极其复杂，但清晰地理解一些函数式编程技术有助于创建一个简短而优雅的解决方案。我将探讨 `map()`、`zip()` 和 `enumerate()`，以及许多经过测试的小函数。

你将学到：

*   如何找到反向回文序列

*   如何创建模块来共享通用函数

*   关于 `PYTHONPATH` 环境变量

# 开始

本练习的代码和测试位于 *13_revp* 目录中。首先，将一个解决方案复制为程序 `revp.py`：

```
$ cd 13_revp
$ cp solution1_zip_enumerate.py revp.py
```

查看用法：

```
$ ./revp.py -h
usage: revp.py [-h] FILE

Locating Restriction Sites

positional arguments:
  FILE        Input FASTA file 

optional arguments:
  -h, --help  show this help message and exit
```

![1](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO1-1)

唯一必需的参数是一个 FASTA 格式的 DNA 序列文件。

查看第一个测试输入文件。其内容与 Rosalind 页面上的示例相同：

```
$ cat tests/inputs/1.fa
>Rosalind_24
TCAATGCATGCGGGTCTATATGCAT
```

使用此输入运行程序，并验证你是否看到了字符串中每个长度在 4 到 12 之间的反向回文序列的位置（使用从 1 开始的计数）和长度，如图 13-2 所示。请注意，结果的顺序无关紧要：

```
$ ./revp.py tests/inputs/1.fa
5 4
7 4
17 4
18 4
21 4
4 6
6 6
20 6
```

![mpfb 1302](img/mpfb_1302.png)

###### 图 13-2. 在序列 *TCAATGCATGCGGGTCTATATGCAT* 中找到的八个反向回文序列的位置。

运行测试以验证程序是否通过，然后重新开始：

```
$ new.py -fp 'Locating Restriction Sites' revp.py
Done, see new script "revp.py".
```

以下是定义程序参数的一种方法：

```
class Args(NamedTuple):
    """ Command-line arguments """
    file: TextIO 

def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Locating Restriction Sites',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', 
                        help='Input FASTA file',
                        metavar='FILE',
                        type=argparse.FileType('rt'))

    args = parser.parse_args()

    return Args(args.file)
```

![1](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO2-1)

唯一的参数是一个文件。

![2](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO2-2)

定义一个必须是可读文本文件的参数。

让 `main()` 函数现在打印输入文件名：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

手动验证程序是否会产生正确的用法，是否拒绝无效文件，并打印有效输入的名称：

```
$ ./revp.py tests/inputs/1.fa
tests/inputs/1.fa
```

运行 `make test`，你应该会发现通过了一些测试。现在你准备好编写程序的骨架了。

## 使用 K-mer 查找所有子序列

第一步是从 FASTA 输入文件中读取序列。我可以使用 `SeqIO.parse()` 创建一个惰性迭代器，然后使用 `next()` 获取第一个序列：

```
>>> from Bio import SeqIO
>>> recs = SeqIO.parse(open('tests/inputs/1.fa'), 'fasta')
>>> rec = next(recs)
>>> seq = str(rec.seq)
>>> seq
'TCAATGCATGCGGGTCTATATGCAT'
```

如果文件为空（例如 *tests/inputs/empty.fa*），则前面的代码使用起来不安全。如果你尝试以同样的方式打开此文件并调用 `next()`，Python 将引发 `StopIteration` 异常。在你的代码中，我建议你使用 `for` 循环来检测迭代器的耗尽并优雅地退出。
```



```
>>> empty = SeqIO.parse(open('tests/inputs/empty.fa'), 'fasta')
>>> next(empty)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/Library/Frameworks/Python.framework/Versions/3.9/lib/python3.9/
  site-packages/Bio/SeqIO/Interfaces.py", line 73, in __next__
    return next(self.records)
StopIteration
```

我需要找出所有长度在 4 到 12 个碱基之间的序列。这听起来像是 k-mer 的又一个用武之地，因此我将从第 9 章引入`find_kmers()`函数：

```
>>> def find_kmers(seq, k):
...     n = len(seq) - k + 1
...     return [] if n < 1 else [seq[i:i + k] for i in range(n)]
...
```

我可以使用`range()`来生成 4 到 12 之间的所有数字，记住结束位置不包含在内，所以我必须到 13。由于每个`k`值对应许多 k-mer，我将打印`k`的值以及找到的 k-mer 数量：

```
>>> for k in range(4, 13):
...     print(k, len(find_kmers(seq, k)))
...
4 22
5 21
6 20
7 19
8 18
9 17
10 16
11 15
12 14
```

## 查找所有反向互补序列

我在第 3 章中展示了多种查找反向互补序列的方法，结论是`Bio.Seq.reverse_complement()`可能是最简单的方法。首先找出所有 12-mer：

```
>>> kmers = find_kmers(seq, 12)
>>> kmers
['TCAATGCATGCG', 'CAATGCATGCGG', 'AATGCATGCGGG', 'ATGCATGCGGGT',
 'TGCATGCGGGTC', 'GCATGCGGGTCT', 'CATGCGGGTCTA', 'ATGCGGGTCTAT',
 'TGCGGGTCTATA', 'GCGGGTCTATAT', 'CGGGTCTATATG', 'GGGTCTATATGC',
 'GGTCTATATGCA', 'GTCTATATGCAT']
```

要创建反向互补序列的列表，你可以使用列表推导式：

```
>>> from Bio import Seq
>>> revc = [Seq.reverse_complement(kmer) for kmer in kmers]
```

或者使用`map()`：

```
>>> revc = list(map(Seq.reverse_complement, kmers))
```

无论哪种方式，你应该得到 12 个反向互补序列：

```
>>> revc
['CGCATGCATTGA', 'CCGCATGCATTG', 'CCCGCATGCATT', 'ACCCGCATGCAT',
 'GACCCGCATGCA', 'AGACCCGCATGC', 'TAGACCCGCATG', 'ATAGACCCGCAT',
 'TATAGACCCGCA', 'ATATAGACCCGC', 'CATATAGACCCG', 'GCATATAGACCC',
 'TGCATATAGACC', 'ATGCATATAGAC']
```

## 整合所有内容

你应该已经具备完成这个挑战所需的一切。首先，将所有 k-mer 与其反向互补序列配对，找出那些相同的，并打印它们的位置。你可以用`for`循环遍历它们，或者考虑使用我们在第 6 章首次介绍的`zip()`函数来创建配对。这是一个有趣的挑战，我相信在阅读我的版本之前，你就能想出一个可行的解决方案。

# 解决方案

我将展示三种查找限制性酶切位点的变体，它们越来越依赖函数来隐藏程序的复杂性。

## 解决方案 1：使用 zip()和 enumerate()函数

在我的第一个解决方案中，我首先使用`zip()`将 k-mer 和反向互补序列配对。假设`k=4`：

```
>>> seq = 'TCAATGCATGCGGGTCTATATGCAT'
>>> kmers = find_kmers(seq, 4)
>>> revc = list(map(Seq.reverse_complement, kmers))
>>> pairs = list(zip(kmers, revc))
```

我还需要知道这些配对的位置，这可以通过`enumerate()`获得。如果我检查这些配对，会发现其中一些（4, 6, 16, 17, 和 20）是相同的：

```
>>> pprint(list(enumerate(pairs)))
[(0, ("TCAA", "TTGA")),
 (1, ("CAAT", "ATTG")),
 (2, ("AATG", "CATT")),
 (3, ("ATGC", "GCAT")),
 (4, ("TGCA", "TGCA")),
 (5, ("GCAT", "ATGC")),
 (6, ("CATG", "CATG")),
 (7, ("ATGC", "GCAT")),
 (8, ("TGCG", "CGCA")),
 (9, ("GCGG", "CCGC")),
 (10, ("CGGG", "CCCG")),
 (11, ("GGGT", "ACCC")),
 (12, ("GGTC", "GACC")),
 (13, ("GTCT", "AGAC")),
 (14, ("TCTA", "TAGA")),
 (15, ("CTAT", "ATAG")),
 (16, ("TATA", "TATA")),
 (17, ("ATAT", "ATAT")),
 (18, ("TATG", "CATA")),
 (19, ("ATGC", "GCAT")),
 (20, ("TGCA", "TGCA")),
 (21, ("GCAT", "ATGC"))]
```

我可以使用带条件的列表推导式来找出所有配对相同的位置。注意我将索引值加 1 以获得基于 1 的位置：

```
>>> [pos + 1 for pos, pair in enumerate(pairs) if pair[0] == pair[1]]
[5, 7, 17, 18, 21]
```

在第 11 章中，我介绍了用于获取 2 元组第一个或第二个元素的函数`fst()`和`snd()`。我想在这里使用它们，这样我就不必对元组使用索引。我还会继续使用前面章节中的`find_kmers()`函数。看来是时候将这些函数放入一个单独的模块中，这样我就可以根据需要导入它们，而不是复制它们。

如果你检查`common.py`模块，你会看到这些函数及其测试。我可以运行`pytest`来确保它们全部通过：

```
$ pytest -v common.py
============================= test session starts ==============================
...

common.py::test_fst PASSED                                               [ 33%]
common.py::test_snd PASSED                                               [ 66%]
common.py::test_find_kmers PASSED                                        [100%]

============================== 3 passed in 0.01s ===============================
```

因为`common.py`在当前目录中，我可以从中导入任何我喜欢的函数：

```
>>> from common import fst, snd
>>> [pos + 1 for pos, pair in enumerate(pairs) if fst(pair) == snd(pair)]
[5, 7, 17, 18, 21]
```

以下是我如何在第一个解决方案中整合这些想法：

```
def main() -> None:
    args = get_args()
    for rec in SeqIO.parse(args.file, 'fasta'): 
        for k in range(4, 13): 
            kmers = find_kmers(str(rec.seq), k) 
            revc = list(map(Seq.reverse_complement, kmers)) 

            for pos, pair in enumerate(zip(kmers, revc)): 
                if fst(pair) == snd(pair): 
                    print(pos + 1, k) 
```

![1](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO3-1)

遍历 FASTA 文件中的记录。

![2](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO3-2)

遍历`k`的所有值。

![3](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO3-3)

找出这个`k`值对应的 k-mer。

![4](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO3-4)

找出 k-mer 的反向互补序列。

![5](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO3-5)

遍历 k-mer/反向互补序列对的位置和配对。

![6](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO3-6)

检查配对的第一个元素是否与第二个元素相同。

![7](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO3-7)

打印位置加 1（以纠正基于 0 的索引）和序列大小`k`。

## 解决方案 2：使用 operator.eq()函数

虽然我喜欢`fst()`和`snd()`函数，并想强调如何共享模块和函数，但我重复了`operator.eq()`函数的功能。我最初在第 6 章中介绍了这个模块，用于使用`operator.ne()`（不等于）函数，我也在其他地方使用过`operator.le()`（小于或等于）和`operator.add()`函数。

我可以像这样重写前面解决方案的一部分：

```
for pos, pair in enumerate(zip(kmers, revc)):
    if operator.eq(*pair): 
        print(pos + 1, k)
```

![1](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO4-1)



使用 `==` 运算符的函数式版本来比较这对元素。注意需要展开这对元素，将元组扩展为其两个值。

我更喜欢使用带守卫的列表推导式来精简这段代码：

```python
def main() -> None:
    args = get_args()
    for rec in SeqIO.parse(args.file, 'fasta'):
        for k in range(4, 13):
            kmers = find_kmers(str(rec.seq), k)
            revc = map(Seq.reverse_complement, kmers)
            pairs = enumerate(zip(kmers, revc))

            for pos in [pos + 1 for pos, pair in pairs if operator.eq(*pair)]: 
                print(pos, k)
```

![1](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO5-1)

使用守卫进行相等性比较，并在列表推导式内修正位置。

## 解决方案 3：编写 `revp()` 函数

在最终解决方案中，我理应编写一个 `revp()` 函数并创建测试。这将使程序更具可读性，也更容易将此函数移至类似 `common.py` 的模块中，以便在其他项目中共享。

像往常一样，我构思了函数的签名：

```python
def revp(seq: str, k: int) -> List[int]: 
    """ Return positions of reverse palindromes """

    return [] 
```

![1](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO6-1)

我想传入一个序列和一个 `k` 值，以获取给定大小的反向回文序列位置列表。

![2](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO6-2)

目前，返回空列表。

这是我编写的测试。请注意，我决定函数应将索引修正为从 1 开始计数：

```python
def test_revp() -> None:
    """ Test revp """

    assert revp('CGCATGCATTGA', 4) == [3, 5]
    assert revp('CGCATGCATTGA', 5) == []
    assert revp('CGCATGCATTGA', 6) == [2, 4]
    assert revp('CGCATGCATTGA', 7) == []
    assert revp('CCCGCATGCATT', 4) == [5, 7]
    assert revp('CCCGCATGCATT', 5) == []
    assert revp('CCCGCATGCATT', 6) == [4, 6]
```

如果我将这些添加到我的 `revp.py` 程序中并运行 `pytest revp.py`，我会看到测试如预期般失败。现在我可以填充代码了：

```python
def revp(seq: str, k: int) -> List[int]:
    """ Return positions of reverse palindromes """

    kmers = find_kmers(seq, k)
    revc = map(Seq.reverse_complement, kmers)
    pairs = enumerate(zip(kmers, revc))
    return [pos + 1 for pos, pair in pairs if operator.eq(*pair)]
```

如果我再次运行 `pytest`，应该会看到测试通过。`main()` 函数现在更具可读性：

```python
def main() -> None:
    args = get_args()
    for rec in SeqIO.parse(args.file, 'fasta'):
        for k in range(4, 13): 
            for pos in revp(str(rec.seq), k): 
                print(pos, k) 
```

![1](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO7-1)

遍历每个 `k` 值。

![2](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO7-2)

遍历在序列中找到的每个大小为 `k` 的反向回文序列。

![3](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO7-3)

打印反向回文序列的位置和大小。

请注意，可以在列表推导式中使用多个迭代器。我可以将两个 `for` 循环合并为一个，如下所示：

```python
for k, pos in [(k, pos) for k in range(4, 13) for pos in revp(seq, k)]: 
    print(pos, k)
```

![1](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO8-1)

首先迭代 `k` 值，然后使用这些值迭代 `revp()` 的值，将两者作为元组返回。

我可能不会使用这种结构。它让我想起了我的老同事乔，他开玩笑说：“如果写起来很难，读起来也应该很难！”

# 测试程序

我想花点时间看看 `tests/revp_test.py` 中的集成测试。前两个测试总是相同的，检查预期程序的存在以及程序在请求时是否会产生一些使用说明。对于像这个程序一样接受文件作为输入的程序，我包含了一个测试，以确保程序拒绝无效文件。我通常也会挑战其他输入，例如在期望整数时传递字符串，以确保参数被拒绝。

在检查了程序的所有参数都经过验证后，我开始传递良好的输入值，以查看程序是否按预期工作。这要求我使用有效的、已知的输入，并验证程序是否产生正确的、预期的输出。在这种情况下，我使用 `tests/inputs` 目录中的文件对输入和输出进行编码。例如，输入文件 `1.fa` 的预期输出可以在 `1.fa.out` 中找到：

```
$ ls tests/inputs/
1.fa          2.fa          empty.fa
1.fa.out      2.fa.out      empty.fa.out
```

以下是第一个输入：

```
$ cat tests/inputs/1.fa
>Rosalind_24
TCAATGCATGCGGGTCTATATGCAT
```

预期输出是：

```
$ cat tests/inputs/1.fa.out
5 4
7 4
17 4
18 4
21 4
4 6
6 6
20 6
```

第二个输入文件比第一个大得多。这在 Rosalind 问题中很常见，因此尝试将输入和输出值作为字面字符串包含在测试程序中会显得很笨拙。第二个文件的预期输出有 70 行。最后一个测试是针对空文件的，预期输出是空字符串。虽然这看起来可能很明显，但重点是检查程序在空输入文件上是否不会抛出异常。

在 `tests/revp_test.py` 中，我编写了一个 `run()` 辅助函数，它接受输入文件的名称，读取预期的输出文件名，并使用输入运行程序以检查输出：

```python
def run(file: str) -> None: 
    """ Run the test """

    expected_file = file + '.out' 
    assert os.path.isfile(expected_file) 

    rv, out = getstatusoutput(f'{PRG} {file}') 
    assert rv == 0 

    expected = set(open(expected_file).read().splitlines()) 
    assert set(out.splitlines()) == expected 
```

![1](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO9-1)

该函数接受输入文件的名称。

![2](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO9-2)

输出文件是输入文件名加上 `.out`。

![3](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO9-3)

确保输出文件存在。

![4](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO9-4)

使用输入文件运行程序，并捕获返回值和输出。

![5](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO9-5)

确保程序报告运行成功。

![6](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO9-6)

读取预期的输出文件，按行分割内容并创建结果字符串的集合。

![7](img/#ch13.html_co_location_restriction_sites___span_class__keep_together__using__testing__and_sharing_code__span__CO9-7)

按行分割程序的输出，并创建一个集合与预期结果进行比较。集合允许我忽略行的顺序。



这简化了测试过程。请注意，`INPUT*` 和 `EMPTY` 变量在模块顶部声明：

```
def test_ok1() -> None:
    run(INPUT1)

def test_ok2() -> None:
    run(INPUT2)

def test_mepty() -> None:
    run(EMPTY)
```

我建议你花些时间阅读每个程序的 `_test.py` 文件。我希望你能将测试整合到你的开发工作流中，而且我相信你能从我的测试中找到大量可复制的代码，这将为你节省时间。

# 进一步探索

程序中硬编码了站点长度的最小值（4）和最大值（12）。请添加命令行参数，使用这些默认值将它们作为整数选项传递。修改代码以使用给定的值，并添加测试以确保在这些值的不同范围内能找到正确的站点。

编写一个可以识别英语回文的程序，例如 "A man, a plan, a canal—Panama!"。首先创建一个新的代码仓库。在你的测试中使用几个有趣的回文。务必提供非回文的短语，并验证你的算法也能拒绝它们。将你的代码发布到互联网上，享受编写开源软件带来的名声、荣耀和收益。

# 复习

本章要点：

*   你可以通过将函数放入模块并按需导入来重用它们。

*   `PYTHONPATH` 环境变量指定了 Python 在查找代码模块时应搜索的目录。

# 第 14 章. 寻找开放阅读框

[ORF 挑战](https://oreil.ly/DPWXc)是我在本书中将要解决的最后一个 Rosalind 问题。目标是在一段 DNA 序列中找到所有可能的开放阅读框（ORF）。ORF 是起始密码子和终止密码子之间的核苷酸区域。解决方案将考虑正向和反向互补序列，以及移码。尽管已有像 TransDecoder 这样的工具来寻找编码区，但编写一个定制解决方案能综合运用前几章的许多技能，包括读取 FASTA 文件、创建序列的反向互补、使用字符串切片、查找 k-mer、使用多个 `for` 循环/迭代、翻译 DNA 以及使用正则表达式。

你将学到：

*   如何将序列截断为长度能被密码子大小整除的片段

*   如何使用 `str.find()` 和 `str.partition()` 函数

*   如何使用代码格式、注释和 Python 的隐式字符串连接来记录正则表达式

# 开始

此挑战的代码、测试和解决方案位于 `14_orf` 目录中。首先将第一个解决方案复制为程序 `orf.py`：

```
$ cd 14_orf/
$ cp solution1_iterate_set.py orf.py
```

如果你请求使用帮助，你会看到程序接受一个 FASTA 格式序列文件作为位置参数：

```
$ ./orf.py -h
usage: orf.py [-h] FILE

Open Reading Frames

positional arguments:
  FILE        Input FASTA file

optional arguments:
  -h, --help  show this help message and exit
```

第一个测试输入文件的内容与 Rosalind 页面上的示例相同。请注意，我在这里将序列文件换行了，但在输入文件中它是一行：

```
$ cat tests/inputs/1.fa
>Rosalind_99
AGCCATGTAGCTAACTCAGGTTACATGGGGATGACCCCGCGACTTGGATTAGAGTCTCTTTTGGAATAAG\
CCTGAATGATCCGAGTAGCATCTCAG
```

使用此输入文件运行程序并注意输出。ORF 的顺序无关紧要：

```
$ ./orf.py tests/inputs/1.fa
M
MGMTPRLGLESLLE
MLLGSFRLIPKETLIQVAGSSPCNLS
MTPRLGLESLLE
```

运行测试套件以确保程序通过测试。当你对程序的预期工作方式满意后，重新开始：

```
$ new.py -fp 'Open Reading Frames' orf.py
Done, see new script "orf.py".
```

此时，你可能不需要帮助来定义单个位置文件参数，但这里是你可使用的代码：

```
class Args(NamedTuple):
    """ Command-line arguments """
    file: TextIO

def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Open Reading Frames',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', 
                        help='Input FASTA file',
                        metavar='FILE',
                        type=argparse.FileType('rt'))

    args = parser.parse_args()

    return Args(args.file)
```

![1](img/#ch14.html_co_finding_open_reading_frames_CO1-1)

定义一个必须是可读文本文件的位置参数。

修改 `main()` 以打印传入的文件名：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

验证程序打印用法说明，拒绝无效文件，并为有效参数打印文件名：

```
$ ./orf.py tests/inputs/1.fa
tests/inputs/1.fa
```

此时，你的程序应该通过前三个测试。接下来，我将讨论如何让程序找到 ORF。

## 翻译每个阅读框内的蛋白质

编写一些伪代码来勾勒需要发生的事情可能会有所帮助：

```
def main() -> None:
    args = get_args()

    # Iterate through each DNA sequence in the file:
        # Transcribe the sequence from DNA to mRNA
        # Iterate using the forward and reverse complement of the mRNA:
            # Iterate through 0, 1, 2 for frames in this sequence:
                # Translate the mRNA frame into a protein sequence
                # Try to find the ORFs in this protein sequence
```

你可以使用 `for` 循环通过 `Bio.SeqIO` 遍历输入序列：

```
def main() -> None:
    args = get_args()

    for rec in SeqIO.parse(args.file, 'fasta'):
        print(str(rec.seq))
```

运行程序以验证其是否有效：

```
$ ./orf.py tests/inputs/1.fa
AGCCATGTAGCTAACTCAGGTTACATGGGGATGACCCCGCGACTTGGATTAGAGTCTCTTTTGGA\
ATAAGCCTGAATGATCCGAGTAGCATCTCAG
```

我需要将其转录为 mRNA，这需要将所有 `T` 替换为 `U`。我让你使用第 2 章中的任何你喜欢的解决方案，只要你的程序现在能打印这个：

```
$ ./orf.py tests/inputs/1.fa
AGCCAUGUAGCUAACUCAGGUUACAUGGGGAUGACCCCGCGACUUGGAUUAGAGUCUCUUUUGGA\
AUAAGCCUGAAUGAUCCGAGUAGCAUCUCAG
```

接下来，参考第 3 章，让你的程序打印该序列的正向和反向互补序列：

```
$ ./orf.py tests/inputs/1.fa
AGCCAUGUAGCUAACUCAGGUUACAUGGGGAUGACCCCGCGACUUGGAUUAGAGUCUCUUUUGGA\
AUAAGCCUGAAUGAUCCGAGUAGCAUCUCAG
CUGAGAUGCUACUCGGAUCAUUCAGGCUUAUUCCAAAAGAGACUCUAAUCCAAGUCGCGGGGUCA\
UCCCCAUGUAACCUGAGUUAGCUACAUGGCU
```

参考第 7 章将正向和反向互补序列翻译成蛋白质：

```
$ ./orf.py tests/inputs/1.fa
SHVANSGYMGMTPRLGLESLLE*A*MIRVASQ
LRCYSDHSGLFQKRL*SKSRGHPHVT*VSYMA
```

现在，不是从每个 mRNA 序列的开头开始读取，而是通过从第零个、第一个和第二个字符开始读取来实现移码，你可以使用字符串切片来完成。如果你使用 Biopython 来翻译 mRNA 切片，你可能会遇到警告：

> *部分密码子，序列长度不是三的倍数。请在翻译前显式截断序列或添加尾随 N。这在未来可能成为一个错误。*

为了解决这个问题，我创建了一个函数，将序列截断为能被某个值整除的最近长度：

```
def truncate(seq: str, k: int) -> str:
    """ Truncate a sequence to even division by k """

    return ''
```

图 14-1 展示了遍历字符串 `0123456789` 并将每个结果截断为长度能被 3 整除的结果。

![mpfb 1401](img/mpfb_1401.png)

###### 图 14-1. 将各种移码截断为长度能被密码子大小 3 整除的片段

以下是一个你可以使用的测试：



# 在蛋白质序列中寻找开放阅读框

既然程序能够从 mRNA 的每个移码中找出所有蛋白质序列，现在是时候在蛋白质中寻找开放阅读框了。你的代码需要考虑从每个起始密码子到第一个后续终止密码子之间的所有区间。密码子 `AUG` 是最常见的起始密码子，它编码氨基酸甲硫氨酸（`M`）。有三个可能的终止密码子，用星号（`*`）表示。例如，图 14-2 显示氨基酸序列 `MAMAPR*` 包含两个起始密码子和一个终止密码子，因此有两个可能的蛋白质 `MAMAPR` 和 `MAPR`。虽然工具通常只报告较长的序列，但 Rosalind 挑战要求所有可能的序列。

![mpfb 1402](img/mpfb_1402.png)

###### 图 14-2. 蛋白质序列 `MAMAPR*` 有两个重叠的开放阅读框

我决定编写一个名为 `find_orfs()` 的函数，它将接受一个氨基酸字符串并返回一个 ORF 列表：

```python
def find_orfs(aa: str) -> List[str]: 
    """ Find ORFs in AA sequence """

    return [] 
```

![1](img/#ch14.html_co_finding_open_reading_frames_CO2-1)

该函数接受一个氨基酸字符串，并返回一个可能的蛋白质字符串列表。

![2](img/#ch14.html_co_finding_open_reading_frames_CO2-2)

目前，返回空列表。

以下是该函数的测试。如果你能实现通过此测试的 `find_orfs()`，那么你应该能够通过集成测试：

```python
def test_find_orfs() -> None:
    """ Test find_orfs """

    assert find_orfs('') == [] 
    assert find_orfs('M') == [] 
    assert find_orfs('*') == [] 
    assert find_orfs('M*') == ['M'] 
    assert find_orfs('MAMAPR*') == ['MAMAPR', 'MAPR'] 
    assert find_orfs('MAMAPR*M') == ['MAMAPR', 'MAPR'] 
    assert find_orfs('MAMAPR*MP*') == ['MAMAPR', 'MAPR', 'MP'] 
```

![1](img/#ch14.html_co_finding_open_reading_frames_CO3-1)

空字符串应产生无 ORF。

![2](img/#ch14.html_co_finding_open_reading_frames_CO3-2)

单个起始密码子后没有终止密码子应产生无 ORF。

![3](img/#ch14.html_co_finding_open_reading_frames_CO3-3)

单个终止密码子前没有起始密码子应产生无 ORF。

![4](img/#ch14.html_co_finding_open_reading_frames_CO3-4)

即使终止密码子前没有中间碱基，函数也应返回起始密码子。

![5](img/#ch14.html_co_finding_open_reading_frames_CO3-5)

此序列包含两个 ORF。

![6](img/#ch14.html_co_finding_open_reading_frames_CO3-6)

此序列也仅包含两个 ORF。

![7](img/#ch14.html_co_finding_open_reading_frames_CO3-7)

此序列在两个独立部分中包含三个假定的 ORF。

一旦你能找到每个 mRNA 序列中的所有 ORF，你应该将它们收集到一个不同的列表中。我建议你为此使用 `set()`。虽然我的解决方案按排序顺序打印 ORF，但这并不是测试的要求。该解决方案将汇集你已经学到的许多技能。编写越来越长的程序的技巧在于组合你理解并测试过的小片段。坚持你的程序，直到通过所有测试。

# 解决方案

我将介绍三种使用两个字符串函数和正则表达式寻找 ORF 的解决方案。

## 解决方案 1：使用 `str.index()` 函数

首先，这是我如何编写 `truncate()` 函数的，该函数将在我尝试翻译各种移码 mRNA 序列时安抚 `Bio.Seq.translate()` 函数：

```python
def truncate(seq: str, k: int) -> str:
    """ Truncate a sequence to even division by k """

    length = len(seq) 
    end = length - (length % k) 
    return seq[:end] 
```

![1](img/#ch14.html_co_finding_open_reading_frames_CO4-1)

找到序列的长度。

![2](img/#ch14.html_co_finding_open_reading_frames_CO4-2)

所需子序列的末尾是长度减去长度模 `k`。

![3](img/#ch14.html_co_finding_open_reading_frames_CO4-3)

返回子序列。

接下来，这是一种编写 `find_orfs()` 的方法，它使用 `str.index()` 函数查找每个起始 `M` 密码子后跟 `*` 终止密码子：

```python
def find_orfs(aa: str) -> List[str]:
    orfs = [] 
    while 'M' in aa: 
        start = aa.index('M') 
        if '*' in aa[start + 1:]: 
            stop = aa.index('*', start + 1) 
            orfs.append(''.join(aa[start:stop])) 
            aa = aa[start + 1:] 
        else:
            break 

    return orfs
```

![1](img/#ch14.html_co_finding_open_reading_frames_CO5-1)

初始化一个列表来保存 ORF。

![2](img/#ch14.html_co_finding_open_reading_frames_CO5-2)

创建一个循环，在存在起始密码子时进行迭代。

![3](img/#ch14.html_co_finding_open_reading_frames_CO5-3)

使用 `str.index()` 查找起始密码子的位置。

![4](img/#ch14.html_co_finding_open_reading_frames_CO5-4)

查看终止密码子是否在起始密码子位置之后存在。

![5](img/#ch14.html_co_finding_open_reading_frames_CO5-5)

获取起始密码子之后终止密码子的索引。

![6](img/#ch14.html_co_finding_open_reading_frames_CO5-6)

使用字符串切片来获取蛋白质。

![7](img/#ch14.html_co_finding_open_reading_frames_CO5-7)

将氨基酸字符串设置为起始密码子位置之后的索引，以查找下一个起始密码子。

![8](img/#ch14.html_co_finding_open_reading_frames_CO5-8)

如果没有终止密码子，则离开 `while` 循环。

以下是我如何将这些想法融入程序中：

```python
def main() -> None:
    args = get_args()
    for rec in SeqIO.parse(args.file, 'fasta'): 
        rna = str(rec.seq).replace('T', 'U') 
        orfs = set() 

        for seq in [rna, Seq.reverse_complement(rna)]: 
            for i in range(3): 
                if prot := Seq.translate(truncate(seq[i:], 3), to_stop=False): 
                    for orf in find_orfs(prot): 
                        orfs.add(orf) 

        print('\n'.join(sorted(orfs))) 
```

![1](img/#ch14.html_co_finding_open_reading_frames_CO6-1)

遍历输入序列。

![2](img/#ch14.html_co_finding_open_reading_frames_CO6-2)

将 DNA 序列转录为 mRNA。

![3](img/#ch14.html_co_finding_open_reading_frames_CO6-3)

创建一个空集来保存所有 ORF。

![4](img/#ch14.html_co_finding_open_reading_frames_CO6-4)

遍历 mRNA 的正向和反向互补序列。

![5](img/#ch14.html_co_finding_open_reading_frames_CO6-5)

遍历移码。

![6](img/#ch14.html_co_finding_open_reading_frames_CO6-6)

尝试将截断的、移码的 mRNA 翻译成蛋白质序列。

![7](img/#ch14.html_co_finding_open_reading_frames_CO6-7)

遍历在蛋白质序列中找到的每个 ORF。

![8](img/#ch14.html_co_finding_open_reading_frames_CO6-8)

将 ORF 添加到集合中以维护唯一列表。

![9](img/#ch14.html_co_finding_open_reading_frames_CO6-9)

打印排序后的 ORF。



## 解决方案 2：使用 `str.partition()` 函数

这是编写 `find_orfs()` 函数的另一种方法，它使用了 `str.partition()`。该函数将字符串分割为子字符串之前的部分、子字符串本身以及之后的部分。例如，字符串 *MAMAPR*MP** 可以基于终止密码子（`*`）进行分割：

```
>>> 'MAMAPR*MP*'.partition('*')
('MAMAPR', '*', 'MP*')
```

如果蛋白质序列不包含终止密码子，该函数将在第一个位置返回整个序列，其他位置返回空字符串：

```
>>> 'M'.partition('*')
('M', '', '')
```

在这个版本中，我使用了两个无限循环。第一个循环尝试基于终止密码子分割给定的氨基酸序列。如果分割不成功，我就退出循环。图 14-3 显示了蛋白质序列 *MAMAPR*MP** 包含两个具有起始和终止密码子的片段。

![mpfb 1403](img/mpfb_1403.png)

###### 图 14-3. 蛋白质序列 MAMAPR*MP* 在两个片段中有三个 ORF

第二个循环检查第一个分割结果，以找到所有以 *M* 起始密码子开头的子序列。因此，在分割结果 *MAMAPR* 中，它找到了两个序列 *MAMAPR* 和 *MAPR*。然后，代码将氨基酸序列截断到最后一个分割结果 *MP**，重复此操作，直到找到所有 ORF：

```
def find_orfs(aa: str) -> List[str]:
    """ Find ORFs in AA sequence """

    orfs = [] 
    while True: 
        first, middle, rest = aa.partition('*') 
        if middle == '': 
            break

        last = 0 
        while True: 
            start = first.find('M', last) 
            if start == -1: 
                break
            orfs.append(first[start:]) 
            last = start + 1 
        aa = rest 

    return orfs 
```

![1](img/#ch14.html_co_finding_open_reading_frames_CO7-1)

初始化一个列表用于存放要返回的 ORF。

![2](img/#ch14.html_co_finding_open_reading_frames_CO7-2)

创建第一个无限循环。

![3](img/#ch14.html_co_finding_open_reading_frames_CO7-3)

基于终止密码子分割氨基酸序列。

![4](img/#ch14.html_co_finding_open_reading_frames_CO7-4)

如果终止密码子不存在，中间部分将为空，因此跳出外层循环。

![5](img/#ch14.html_co_finding_open_reading_frames_CO7-5)

设置一个变量来记住起始密码子的最后位置。

![6](img/#ch14.html_co_finding_open_reading_frames_CO7-6)

创建第二个无限循环。

![7](img/#ch14.html_co_finding_open_reading_frames_CO7-7)

使用 `str.find()` 方法定位起始密码子的索引。

![8](img/#ch14.html_co_finding_open_reading_frames_CO7-8)

值 -1 表示起始密码子不存在，因此退出内层循环。

![9](img/#ch14.html_co_finding_open_reading_frames_CO7-9)

将从起始索引开始的子字符串添加到 ORF 列表中。

![10](img/#ch14.html_co_finding_open_reading_frames_CO7-10)

将最后已知的位置移动到当前起始位置之后。

![11](img/#ch14.html_co_finding_open_reading_frames_CO7-11)

将蛋白质序列截断到初始分割的最后一部分。

![12](img/#ch14.html_co_finding_open_reading_frames_CO7-12)

将 ORF 返回给调用者。

## 解决方案 3：使用正则表达式

在最后这个解决方案中，我将再次指出，正则表达式可能是查找文本模式最合适的解决方案。这个模式总是以 *M* 开头，我可以使用 `re.findall()` 函数在这个蛋白质序列中找到四个 *M*：

```
>>> import re
>>> re.findall('M', 'MAMAPR*MP*M')
['M', 'M', 'M', 'M']
```

Rosalind 挑战不考虑非规范起始密码子，因此 ORF 总是以 *M* 开头并延伸到第一个终止密码子。在它们之间，可以有零个或多个非终止密码子，我可以使用一个排除终止密码子的否定字符类 `[^*]` 来表示，后跟一个 `*` 表示前面的模式可以出现*零次或多次*：

```
>>> re.findall('M[^*]*', 'MAMAPR*MP*M')
['MAMAPR', 'MP', 'M']
```

我需要将终止密码子 `*` 添加到这个模式中。因为字面星号是一个元字符，我必须使用反斜杠对其进行转义：

```
>>> re.findall('M[^*]*\*', 'MAMAPR*MP*M')
['MAMAPR*', 'MP*']
```

我也可以将星号放在字符类内部，这样它就没有元字符含义了：

```
>>> re.findall('M[^*]*[*]', 'MAMAPR*MP*M')
['MAMAPR*', 'MP*']
```

图 14-4 使用有限状态机图展示了这个模式。

![mpfb 1404](img/mpfb_1404.png)

###### 图 14-4. 用于查找开放阅读框的正则表达式的有限状态机图

我可以看到这个模式接近有效，但它只找到了三个 ORF 中的两个，因为第一个与第二个重叠了。就像在第 8 章和第 11 章中一样，我可以在模式中加入一个正向先行断言。此外，我将使用括号在 ORF 周围创建一个捕获组，直到终止密码子：

```
>>> re.findall('(?=(M[^*]*)[*])', 'MAMAPR*MP*M')
['MAMAPR', 'MAPR', 'MP']
```

这是使用该模式的 `find_orfs()` 函数的一个版本：

```
def find_orfs(aa: str) -> List[str]:
    """ Find ORFs in AA sequence """

    return re.findall('(?=(M[^*]*)[*])', aa)
```

虽然这通过了 `test_find_orfs()`，但这是一个复杂的正则表达式，我每次重新接触它时都必须重新学习。另一种编写方式是将正则表达式的每个功能部分放在单独的行上，后跟行尾注释，并依赖 Python 的隐式字符串连接（首次在 第 2 章 中展示）将它们连接成一个字符串。这是我查找 ORF 的首选方法：

```
def find_orfs(aa: str) -> List[str]:
    """ Find ORFs in AA sequence """

    pattern = ( 
        '(?='    # start positive look-ahead to handle overlaps
        '('      # start a capture group
        'M'      # a literal M
        '[^*]*'  # zero or more of anything not the asterisk
        ')'      # end the capture group
        '[*]'    # a literal asterisk
        ')')     # end the look-ahead group

    return re.findall(pattern, aa) 
```

![1](img/#ch14.html_co_finding_open_reading_frames_CO8-1)

括号将以下行分组，以便 Python 会自动将这些字符串连接成一个字符串。确保没有逗号，否则 Python 会创建一个元组。

![2](img/#ch14.html_co_finding_open_reading_frames_CO8-2)

在 `re.findall()` 函数中使用该模式。

这是一个更长的函数，但下次我看到它时会更容易理解。一个缺点是，我用来格式化代码的 `yapf` 会移除注释的垂直对齐，因此我必须手动格式化这一部分。不过，我认为为了拥有更具自文档性的代码，这是值得的。

# 进一步探索

扩展程序以处理多个输入文件，将所有唯一的 ORF 写入指定的输出文件。

# 复习

本章要点：

*   `Bio.Seq.translate()` 函数会在输入序列不能被三整除时打印警告，因此我编写了一个 `truncate()` 函数来修剪蛋白质。

*   `str.find()` 和 `str.partition()` 函数各自提供了在字符串中查找子序列的方法。

*   正则表达式仍然是我查找文本中模式的首选方法。

*   复杂的正则表达式可以写在多行并带有注释，这样 Python 会将它们隐式连接成一个字符串。

# 第二部分. 其他程序



在本部分的章节中，我将向你展示我编写的几个程序，这些程序捕捉了我在生物信息学中反复使用的模式。首先，我将展示如何编写一个程序，从序列文件中获取基本统计数据并格式化输出表格。接下来，我将演示如何使用标题信息上的模式匹配来选择序列，然后编写一个程序，利用从训练文件中学到的数据创建人工 DNA 序列。接着，我将展示一个探索随机性以对序列进行子采样的程序，最后，我将使用 Python 来解析带或不带标题信息的分隔文本文件。我希望你能从这些程序中找到模式，并在编写自己的程序时加以利用。

# 第 15 章. Seqmagique：创建和格式化报告

在生物信息学项目中，你经常会发现自己盯着一个充满序列文件的目录，这些文件可能是 FASTA 或 FASTQ 格式。你可能首先想了解文件中序列的分布情况，例如每个文件中有多少条序列，以及序列的平均长度、最小长度和最大长度。你需要知道是否有任何文件损坏——也许它们没有从测序中心完整传输过来——或者是否有任何样本的读段数少得多，这可能表明测序运行不佳，需要重新进行。在本章中，我将介绍一些使用哈希和[Seqmagick 工具](https://oreil.ly/VI9gr)检查序列文件的技术。然后，我将编写一个小工具来模拟 Seqmagick 的部分功能，以说明如何创建格式化的文本表格。该程序可作为任何需要处理给定文件集中所有记录并生成汇总统计表的程序的模板。

你将学到：

*   如何安装`seqmagick`工具

*   如何使用 MD5 哈希

*   如何在`argparse`中使用`choices`来约束参数

*   如何使用`numpy`模块

*   如何模拟文件句柄

*   如何使用`tabulate`和`rich`模块来格式化输出表格

## 使用 Seqmagick 分析序列文件

`seqmagick`是一个有用的命令行工具，用于处理序列文件。如果你遵循了前言中的设置说明，它应该已经与其他 Python 模块一起安装了。如果没有，你可以使用`pip`安装它：

```
$ python3 -m pip install seqmagick
```

如果你运行`seqmagick --help`，你会看到该工具提供了许多选项。我只想关注`info`子命令。我可以在*15_seqmagique*目录中的测试输入 FASTA 文件上运行它，如下所示：

```
$ cd 15_seqmagique
$ seqmagick info tests/inputs/*.fa
name                  alignment    min_len   max_len   avg_len  num_seqs
tests/inputs/1.fa     FALSE             50        50     50.00         1
tests/inputs/2.fa     FALSE             49        79     64.00         5
tests/inputs/empty.fa FALSE              0         0      0.00         0
```

在这个练习中，你将创建一个名为`seqmagique.py`的程序（这个名字应该用夸张的法国口音来读），它将模拟这个输出。该程序的目的是提供给定文件集中序列的基本概述，以便你可以发现，例如，一个截断或损坏的文件。

首先，将解决方案复制到`seqmagique.py`并请求使用说明：

```
$ cp solution1.py seqmagique.py
$ ./seqmagique.py -h
usage: seqmagique.py [-h] [-t table] FILE [FILE ...]

Mimic seqmagick

positional arguments:
  FILE                  Input FASTA file(s) 

optional arguments:
  -h, --help            show this help message and exit
  -t table, --tablefmt table 
                        Tabulate table style (default: plain)
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO1-1)

该程序接受一个或多个输入文件，这些文件应为 FASTA 格式。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO1-2)

此选项控制输出表格的格式。

在相同的文件上运行此程序，并注意输出几乎相同，只是我省略了`alignment`列：

```
$ ./seqmagique.py tests/inputs/*.fa
name                     min_len    max_len    avg_len    num_seqs
tests/inputs/1.fa             50         50      50.00           1
tests/inputs/2.fa             49         79      64.00           5
tests/inputs/empty.fa          0          0       0.00           0
```

`--tablefmt`选项控制输出表格的格式。这是你编写的第一个将值约束到给定列表的程序。要查看其实际效果，请使用一个虚假值，如`blargh`：

```
$ ./seqmagique.py -t blargh tests/inputs/1.fa
usage: seqmagique.py [-h] [-t table] FILE [FILE ...]
seqmagique.py: error: argument -t/--tablefmt: invalid choice: 'blargh'
(choose from 'plain', 'simple', 'grid', 'pipe', 'orgtbl', 'rst',
 'mediawiki', 'latex', 'latex_raw', 'latex_booktabs')
```

然后尝试不同的表格格式，例如`simple`：

```
$ ./seqmagique.py -t simple tests/inputs/*.fa
name                     min_len    max_len    avg_len    num_seqs
---------------------  ---------  ---------  ---------  ----------
tests/inputs/1.fa             50         50      50.00           1
tests/inputs/2.fa             49         79      64.00           5
tests/inputs/empty.fa          0          0       0.00           0
```

使用其他表格样式运行程序，然后尝试测试套件。接下来，我将讨论获取程序要分析的数据。

## 使用 MD5 哈希检查文件

大多数基因组学项目的第一步是将序列文件传输到你可以分析它们的某个位置，而防止数据损坏的第一道防线是确保文件被完整复制。文件的来源可能是测序中心或公共存储库，如[GenBank](https://oreil.ly/2eaMj)或[序列读段存档库 (SRA)](https://oreil.ly/kGNCv)。文件可能通过 U 盘到达，或者你可能从互联网下载它们。如果是后者，你可能会发现连接中断，导致某些文件被截断或损坏。如何发现这类错误呢？

检查文件是否完整的一种方法是将本地文件大小与服务器上的文件大小进行比较。例如，你可以使用`ls -l`命令查看文件的*长*列表，其中显示了以字节为单位的文件大小。对于大型序列文件，这将是一个非常大的数字，你必须手动比较源文件和目标文件的文件大小，这既繁琐又容易出错。

另一种技术涉及使用文件的*哈希*或*消息摘要*，这是由单向加密算法生成的文件内容签名，该算法为每个可能的输入创建唯一的输出。虽然有许多工具可以用来创建哈希，但我将专注于使用 MD5 算法的工具。该算法最初是在密码学和安全的背景下开发的，但研究人员后来发现了许多缺陷，现在它仅适用于诸如验证数据完整性等目的。

在 macOS 上，我可以使用`md5`从第一个测试输入文件的内容生成 128 位哈希值，如下所示：

```
$ md5 -r tests/inputs/1.fa
c383c386a44d83c37ae287f0aa5ae11d tests/inputs/1.fa
```

我也可以使用`openssl`：

```
$ openssl md5 tests/inputs/1.fa
MD5(tests/inputs/1.fa)= c383c386a44d83c37ae287f0aa5ae11d
```

在 Linux 上，我使用`md5sum`：

```
$ md5sum tests/inputs/1.fa
c383c386a44d83c37ae287f0aa5ae11d  tests/inputs/1.fa
```



如你所见，无论使用何种工具或平台，对于相同的输入文件，其哈希值都是相同的。即使我只改变输入文件中的一个比特，也会生成不同的哈希值。反之，如果我找到另一个文件，它生成了相同的哈希值，那么这两个文件的内容就是完全相同的。例如，`empty.fa` 文件是我为测试创建的一个零长度文件，它具有以下哈希值：

```
$ md5 -r tests/inputs/empty.fa
d41d8cd98f00b204e9800998ecf8427e tests/inputs/empty.fa
```

如果我使用 `touch foo` 命令创建另一个空文件，我会发现它具有相同的签名：

```
$ touch foo
$ md5 -r foo
d41d8cd98f00b204e9800998ecf8427e foo
```

数据提供者创建一个包含校验和的文件是很常见的，这样你就可以验证你的数据副本是否完整。我创建了一个 `tests/inputs/checksums.md5` 文件，方法如下：

```
$ cd tests/inputs
$ md5 -r *.fa > checksums.md5
```

其内容如下：

```
$ cat checksums.md5
c383c386a44d83c37ae287f0aa5ae11d 1.fa
863ebc53e28fdfe6689278e40992db9d 2.fa
d41d8cd98f00b204e9800998ecf8427e empty.fa
```

`md5sum` 工具有一个 `--check` 选项，我可以使用它来自动验证文件是否与给定文件中的校验和匹配。macOS 的 `md5` 工具没有这个选项，但你可以使用 `brew install md5sha1sum` 来安装一个功能等效的 `md5sum` 工具来完成此操作：

```
$ md5sum --check checksums.md5
1.fa: OK
2.fa: OK
empty.fa: OK
```

与手动检查文件大小相比，MD5 校验和提供了更完整、更简便的数据完整性验证方法。虽然文件摘要并非本练习的直接内容，但我认为在开始任何分析之前，了解如何验证你拥有完整且未损坏的数据是很重要的。

#### 入门

本练习应在 `15_seqmagique` 目录中进行。我将像往常一样启动程序：

```
$ new.py -fp 'Mimic seqmagick' seqmagique.py
Done, see new script "seqmagique.py".
```

首先，我需要让程序接受一个或多个文本文件作为位置参数。我还想创建一个选项来控制输出表格的格式。相关代码如下：

```
import argparse
from typing import NamedTuple, TextIO, List

class Args(NamedTuple):
    """ Command-line arguments """
    files: List[TextIO]
    tablefmt: str

def get_args() -> Args:
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Argparse Python script',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', 
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        nargs='+',
                        help='Input FASTA file(s)')

    parser.add_argument('-t',
                        '--tablefmt',
                        metavar='table',
                        type=str,
                        choices=[ 
                            'plain', 'simple', 'grid', 'pipe', 'orgtbl', 'rst',
                            'mediawiki', 'latex', 'latex_raw', 'latex_booktabs'
                        ],
                        default='plain',
                        help='Tabulate table style')

    args = parser.parse_args()

    return Args(args.file, args.tablefmt)
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO2-1)

定义一个位置参数，用于接收一个或多个可读的文本文件。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO2-2)

定义一个选项，使用 `choices` 将参数值限制在列表中的值，并确保定义一个合理的 `default` 值。

为 `--tablefmt` 使用 `choices` 确实为你在验证用户输入方面节省了大量工作。如“使用 Seqmagick 分析序列文件”所示，表格格式选项的错误值将触发有用的错误消息。

修改 `main()` 函数以打印输入文件名：

```
def main() -> None:
    args = get_args()
    for fh in args.files:
        print(fh.name)
```

并验证其是否有效：

```
$ ./seqmagique.py tests/inputs/*.fa
tests/inputs/1.fa
tests/inputs/2.fa
tests/inputs/empty.fa
```

目标是遍历每个文件并打印以下内容：

`name`

文件名

`min_len`

最短序列的长度

`max_len`

最长序列的长度

`avg_len`

所有序列的平均长度

`num_seqs`

序列的数量

如果你想为程序获取一些真实的输入文件，可以使用 NCBI 的 [`fastq-dump` 工具](https://oreil.ly/Vmb0w)从研究[“北太平洋亚热带环流中的浮游微生物群落”](https://oreil.ly/aAGUA)下载序列：

```
$ fastq-dump --split-3 SAMN00000013 
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO3-1)

`--split-3` 选项将确保双端读段被正确拆分为正向/反向/未配对读段。字符串 `SAMN00000013` 是该实验中[一个样本](https://oreil.ly/kBCQU)的登录号。

## 使用 `tabulate()` 格式化文本表格

程序的输出将是一个使用该模块中的 `tabulate()` 函数格式化的文本表格。请务必阅读文档：

```
>>> from tabulate import tabulate
>>> help(tabulate)
```

我需要定义表格的表头，并决定使用与 Seqmagick 相同的表头（减去 `alignment` 列）：

```
>>> hdr = ['name', 'min_len', 'max_len', 'avg_len', 'num_seqs']
```

第一个测试文件 `tests/inputs/1.fa` 只有一个长度为 50 个碱基的序列，因此其各列如下：

```
>>> f1 = ['tests/inputs/1.fa', 50, 50, 50.00, 1]
```

第二个测试文件 `tests/inputs/2.fa` 有五个序列，长度从 49 到 79 个碱基不等，平均长度为 64 个碱基：

```
>>> f2 = ['tests/inputs/2.fa', 49, 79, 64.00, 5]
```

`tabulate()` 函数期望表格数据以列表的列表形式按位置传递，并且我可以将 `headers` 指定为关键字参数：

```
>>> print(tabulate([f1, f2], headers=hdr))
name                 min_len    max_len    avg_len    num_seqs
-----------------  ---------  ---------  ---------  ----------
tests/inputs/1.fa         50         50         50           1
tests/inputs/2.fa         49         79         64           5
```

或者，我可以将表头作为数据的第一行放置，并指明这是表头所在的位置：

```
>>> print(tabulate([hdr, f1, f2], headers='firstrow'))
name                 min_len    max_len    avg_len    num_seqs
-----------------  ---------  ---------  ---------  ----------
tests/inputs/1.fa         50         50         50           1
tests/inputs/2.fa         49         79         64           5
```

请注意，`tabulate()` 函数的默认表格样式是 `simple`，但我需要的是 `plain` 格式以匹配 Seqmagick 的输出。我可以通过 `tablefmt` 选项进行设置：

```
>>> print(tabulate([f1, f2], headers=hdr, tablefmt='plain'))
name                 min_len    max_len    avg_len    num_seqs
tests/inputs/1.fa         50         50         50           1
tests/inputs/2.fa         49         79         64           5
```

另一点需要注意的是，`avg_len` 列中的值显示为整数，但应格式化为保留两位小数的浮点数。`floatfmt` 选项控制此格式，其语法类似于我之前展示的 f-string 数字格式化：

```
>>> print(tabulate([f1, f2], headers=hdr, tablefmt='plain', floatfmt='.2f'))
name                 min_len    max_len    avg_len    num_seqs
tests/inputs/1.fa         50         50      50.00           1
tests/inputs/2.fa         49         79      64.00           5
```



你的任务是处理每个文件中的所有序列，以找到统计数据并打印最终表格。这应该足以让你解决问题。在通过所有测试之前，不要提前阅读。

# 解决方案

我将展示两个解决方案，它们都显示文件统计数据，但在输出格式上有所不同。第一个解决方案使用 `tabulate()` 函数创建一个 ASCII 文本表格，第二个使用 `rich` 模块创建一个更花哨的表格，肯定能给你的实验室伙伴和首席研究员（PI）留下深刻印象。

## 解决方案 1：使用 `tabulate()` 进行格式化

对于我的解决方案，我首先决定编写一个 `process()` 函数来处理每个输入文件。每当我遇到需要处理某个项目列表的问题时，我更喜欢专注于如何处理其中一个项目。也就是说，与其试图找到所有文件的所有统计数据，我首先想弄清楚如何仅为一个文件找到这些信息。

我的函数需要返回文件名和四个指标：最小/最大/平均序列长度，以及序列数量。就像 `Args` 类一样，我喜欢为此创建一个基于 `NamedTuple` 的类型，这样我就有了一个静态类型的数据结构，`mypy` 可以进行验证：

```python
class FastaInfo(NamedTuple):
    """ FASTA file information """
    filename: str
    min_len: int
    max_len: int
    avg_len: float
    num_seqs: int
```

现在我可以定义一个返回此数据结构的函数。请注意，我使用 `numpy.mean()` 函数来获取平均长度。`numpy` 模块提供了许多强大的数学运算来处理数值数据，对于多维数组和线性代数函数特别有用。在导入依赖项时，通常使用别名 `np` 导入 `numpy` 模块：

```python
import numpy as np
from tabulate import tabulate
from Bio import SeqIO
```

你可以在 REPL 中运行 `help(np)` 来阅读文档。以下是我编写此函数的方式：

```python
def process(fh: TextIO) -> FastaInfo: 
    """ Process a file """

    if lengths := [len(rec.seq) for rec in SeqIO.parse(fh, 'fasta')]: 
        return FastaInfo(filename=fh.name, 
                         min_len=min(lengths), 
                         max_len=max(lengths), 
                         avg_len=round(float(np.mean(lengths)), 2), 
                         num_seqs=len(lengths)) 

    return FastaInfo(filename=fh.name, 
                     min_len=0,
                     max_len=0,
                     avg_len=0,
                     num_seqs=0)
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO4-1)

该函数接受一个文件句柄并返回一个 `FastaInfo` 对象。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO4-2)

使用列表推导式从文件句柄读取所有序列。使用 `len()` 函数返回每个序列的长度。

![3](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO4-3)

文件名可通过 `fh.name` 属性获取。

![4](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO4-4)

`min()` 函数将返回最小值。

![5](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO4-5)

`max()` 函数将返回最大值。

![6](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO4-6)

`np.mean()` 函数将从值列表中返回平均值。`round()` 函数用于将此浮点值四舍五入到两位有效数字。

![7](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO4-7)

序列数量是列表的长度。

![8](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO4-8)

如果没有序列，则所有值都返回零。

像往常一样，我想为此编写一个单元测试。虽然我编写的集成测试确实涵盖了程序的这一部分，但我想展示如何为读取文件的函数编写单元测试。我不会依赖实际文件，而是创建一个*模拟*或假文件句柄。

第一个测试文件如下所示：

```
$ cat tests/inputs/1.fa
>SEQ0
GGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT
```

我可以使用 `io.StringIO()` 函数创建一个行为类似于文件句柄的对象：

```python
>>> import io
>>> f1 = '>SEQ0\nGGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT\n' 
>>> fh = io.StringIO(f1) 
>>> for line in fh: 
...     print(line, end='') 
...
>SEQ0
GGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO5-1)

这是来自第一个输入文件的数据。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO5-2)

创建一个模拟文件句柄。

![3](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO5-3)

遍历模拟文件句柄的行。

![4](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO5-4)

打印该行，该行有一个换行符（`\n`），因此使用 `end=''` 以省略额外的换行符。

不过，有一个小问题，因为 `process()` 函数调用 `fh.name` 属性来获取输入文件名，这将引发异常：

```python
>>> fh.name
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: '_io.StringIO' object has no attribute 'name'
```

幸运的是，还有另一种方法可以使用 Python 的标准 `unittest` 模块创建模拟文件句柄。虽然我几乎在我编写的所有内容中都偏爱 `pytest` 模块，但 `unittest` 模块已经存在很长时间了，是编写和运行测试的另一个强大框架。在这种情况下，我需要导入 `unittest.mock.mock_open()` 函数。以下是我如何使用第一个测试文件中的数据创建模拟文件句柄。我使用 `read_data` 来定义 `fh.read()` 方法将返回的数据：

```python
>>> from unittest.mock import mock_open
>>> fh = mock_open(read_data=f1)()
>>> fh.read()
'>SEQ0\nGGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT\n'
```

在测试上下文中，我不关心文件名，只关心它返回一个字符串并且不抛出异常：

```python
>>> fh.name
<MagicMock name='open().name' id='140349116126880'>
```

虽然我经常将单元测试放在与它们测试的函数相同的模块中，但在这种情况下，我宁愿将其放入单独的 `unit.py` 模块中，以使主程序更短。我编写了测试来处理空文件、包含一个序列的文件和包含多个序列的文件（这也反映在三个输入测试文件中）。可以推测，如果函数适用于这三种情况，它应该适用于所有其他情况：

```python
from unittest.mock import mock_open 
from seqmagique import process 

def test_process() -> None:
    """ Test process """

    empty = process(mock_open(read_data='')()) 
    assert empty.min_len == 0
    assert empty.max_len == 0
    assert empty.avg_len == 0
    assert empty.num_seqs == 0

    one = process(mock_open(read_data='>SEQ0\nAAA')()) 
    assert one.min_len == 3
    assert one.max_len == 3
    assert one.avg_len == 3
    assert one.num_seqs == 1

    two = process(mock_open(read_data='>SEQ0\nAAA\n>SEQ1\nCCCC')()) 
    assert two.min_len == 3
    assert two.max_len == 4
    assert two.avg_len == 3.5
    assert two.num_seqs == 2
```




![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO6-1)

导入 `mock_open()` 函数。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO6-2)

导入我正在测试的 `process()` 函数。

![3](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO6-3)

一个模拟的空文件句柄，其所有值应为零。

![4](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO6-4)

一个包含三个碱基的单条序列。

![5](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO6-5)

一个包含两条序列（分别为三个和四个碱基）的文件句柄。

使用 `pytest` 运行测试：

```
$ pytest -xv unit.py
============================= test session starts ==============================
...

unit.py::test_process PASSED                                             [100%]

============================== 1 passed in 2.55s ===============================
```

以下是我如何在 `main()` 中使用我的 `process()` 函数：

```
def main() -> None:
    args = get_args()
    data = [process(fh) for fh in args.files] 
    hdr = ['name', 'min_len', 'max_len', 'avg_len', 'num_seqs'] 
    print(tabulate(data, tablefmt=args.tablefmt, headers=hdr, floatfmt='.2f')) 
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO7-1)

将所有输入文件处理成一个 `FastaInfo` 对象（元组）列表。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO7-2)

定义表格标题。

![3](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO7-3)

使用 `tabulate()` 函数打印格式化的输出表格。

要测试此程序，我使用以下输入运行它：

*   空文件

*   包含一条序列的文件

*   包含两条序列的文件

*   所有输入文件

首先，我使用默认表格样式运行所有这些。然后我需要验证所有 10 种表格样式是否都正确创建。将所有可能的测试输入与所有表格样式组合，会产生高度的*圈复杂度*——即参数可以组合的不同方式的数量。

为此，我首先需要手动验证我的程序是否正常工作。然后我需要为我打算测试的每种组合生成样本输出。我编写了以下 `bash` 脚本，为给定的输入文件和可能的表格样式组合创建一个 *out* 文件：

```
$ cat mk-outs.sh
#!/usr/bin/env bash

PRG="./seqmagique.py" 
DIR="./tests/inputs" 
INPUT1="${DIR}/1.fa" 
INPUT2="${DIR}/2.fa"
EMPTY="${DIR}/empty.fa"

$PRG $INPUT1 > "${INPUT1}.out" 
$PRG $INPUT2 > "${INPUT2}.out"
$PRG $EMPTY > "${EMPTY}.out"
$PRG $INPUT1 $INPUT2 $EMPTY > "$DIR/all.fa.out"

STYLES="plain simple grid pipe orgtbl rst mediawiki latex latex_raw
 latex_booktabs"

for FILE in $INPUT1 $INPUT2; do 
    for STYLE in $STYLES; do
        $PRG -t $STYLE $FILE > "$FILE.${STYLE}.out"
    done
done

echo Done.
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO8-1)

被测试的程序。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO8-2)

输入文件的目录。

![3](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO8-3)

输入文件。

![4](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO8-4)

使用三个输入文件和默认表格样式运行程序。

![5](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO8-5)

使用两个输入文件和所有表格样式运行程序。

*tests/seqmagique_test.py* 中的测试将使用给定文件运行程序，并将输出与 *tests/inputs* 目录中的一个 *out* 文件进行比较。在该模块的顶部，我这样定义输入和输出文件：

```
TEST1 = ('./tests/inputs/1.fa', './tests/inputs/1.fa.out')
```

我在模块中定义了一个 `run()` 函数，用于使用输入文件运行程序，并将实际输出与预期输出进行比较。这是一个基本模式，你可以复制它来测试任何程序的输出：

```
def run(input_file: str, expected_file: str) -> None:
    """ Runs on command-line input """

    expected = open(expected_file).read().rstrip() 
    rv, out = getstatusoutput(f'{RUN} {input_file}') 
    assert rv == 0 
    assert out == expected 
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO9-1)

从文件中读取预期输出。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO9-2)

使用默认表格样式和给定的输入文件运行程序。

![3](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO9-3)

检查返回值是否为 `0`。

![4](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO9-4)

检查输出是否为预期值。

我这样使用它：

```
def test_input1() -> None:
    """ Runs on command-line input """

    run(*TEST1) 
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO10-1)

使用星号解包元组，将两个值按位置传递给 `run()` 函数。

测试套件还检查表格样式：

```
def test_styles() -> None:
    """ Test table styles """

    styles = [ 
        'plain', 'simple', 'grid', 'pipe', 'orgtbl', 'rst', 'mediawiki',
        'latex', 'latex_raw', 'latex_booktabs'
    ]

    for file in [TEST1[0], TEST2[0]]: 
        for style in styles: 
            expected_file = file + '.' + style + '.out' 
            assert os.path.isfile(expected_file) 
            expected = open(expected_file).read().rstrip() 
            flag = '--tablefmt' if random.choice([0, 1]) else '-t' 
            rv, out = getstatusoutput(f'{RUN} {flag} {style} {file}') 
            assert rv == 0 
            assert out == expected
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO11-1)

定义所有可能样式的列表。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO11-2)

使用两个非空文件。

![3](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO11-3)

遍历每种样式。

![4](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO11-4)

输出文件是输入文件名加上样式和扩展名 *.out*。

![5](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO11-5)

检查文件是否存在。

![6](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO11-6)

从文件中读取预期值。

![7](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO11-7)

随机选择短标志或长标志进行测试。

![8](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO11-8)

使用标志选项、样式和文件运行程序。




![9](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO11-9)

确保程序运行无误并产生正确的输出。

如果我进行更改，导致程序不再产生与之前相同的输出，这些测试应该能捕获它。这是一个*回归*测试，我将程序当前的工作方式与之前的工作方式进行比较。也就是说，无法产生相同的输出将被视为回归。虽然我的测试套件并非完全详尽，但它涵盖了足够的组合，让我对程序的正确性充满信心。

## 解决方案 2：使用 rich 进行格式化

在第二个解决方案中，我想展示一种不同的创建输出表格的方法，使用 `rich` 模块来跟踪输入文件的处理并制作更精美的输出表格。图 15-1 展示了输出的样子。

![mpfb 1501](img/mpfb_1501.png)

###### 图 15-1\. 使用 `rich` 模块的进度指示器和输出表格更加精美

我仍然以相同的方式处理文件，因此唯一的区别在于创建输出。我首先需要导入所需的函数：

```
from rich.console import Console
from rich.progress import track
from rich.table import Table, Column
```

以下是我如何使用这些：

```
def main() -> None:
    args = get_args()

    table = Table('Name', 
                  Column(header='Min. Len', justify='right'),
                  Column(header='Max. Len', justify='right'),
                  Column(header='Avg. Len', justify='right'),
                  Column(header='Num. Seqs', justify='right'),
                  header_style="bold black")

    for fh in track(args.file): 
        file = process(fh) 
        table.add_row(file.filename, str(file.min_len), str(file.max_len), 
                      str(file.avg_len), str(file.num_seqs))

    console = Console() 
    console.print(table)
```

![1](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO12-1)

创建表格以保存数据。`Name` 列是一个标准的、左对齐的字符串字段。所有其他列都需要右对齐，并且需要一个自定义的 `Column` 对象。

![2](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO12-2)

使用 `track()` 函数遍历每个文件句柄，为用户创建一个进度条。

![3](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO12-3)

处理文件以获取统计数据。

![4](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO12-4)

将文件的统计数据添加到表格中。请注意，所有值都必须是字符串。

![5](img/#ch15.html_co_seqmagique__creating__span_class__keep_together__and_formatting_reports__span__CO12-5)

创建一个 `Console` 对象，并使用它来打印输出。

# 进一步探索

`seqmagick` 工具有许多其他有用的选项。请尽可能实现你自己的版本。

# 复习

本章的关键点：

*   `seqmagick` 工具提供了多种检查序列文件的方法。

*   有许多方法可以验证输入文件是否完整且未损坏，从检查文件大小到使用消息摘要（如 MD5 哈希）。

*   `argparse` 参数的 `choices` 选项将强制用户从给定列表中选择一个值。

*   `tabulate` 和 `rich` 模块可以创建数据的文本表格。

*   `numpy` 模块对于许多数学运算非常有用。

*   `io.StringIO()` 和 `unittest.mock.mock_open()` 函数提供了两种模拟文件句柄以进行测试的方法。

*   回归测试验证程序是否继续按之前的方式工作。

# 第 16 章\. FASTX grep：创建一个用于选择序列的实用程序

一位同事曾要求我找出 FASTQ 文件中所有描述或名称包含字符串 *LSU*（代表*大亚基* RNA）的 RNA 序列。虽然可以使用 `grep` 程序^(1) 来查找文件中匹配某种模式的所有行，从而解决 FASTQ 文件的这个问题，但用 Python 编写解决方案可以让你创建一个可以扩展以处理其他格式（如 FASTA）的程序，也可以根据其他标准（如长度或 GC 含量）选择记录。此外，你可以添加选项来更改输出序列格式，并为用户引入便利功能，例如根据文件扩展名猜测输入文件的格式。

在本章中，你将学习：

*   关于 FASTQ 文件的结构

*   如何执行不区分大小写的正则表达式匹配

*   关于代码中的 DWIM（Do What I Mean）和 DRY（Don’t Repeat Yourself）思想

*   如何使用 `and` 和 `or` 操作来减少布尔值和位

# 使用 grep 在文件中查找行

`grep` 程序可以查找文件中匹配给定模式的所有行。如果我在一个 FASTQ 文件中搜索 *LSU*，它会找到两个包含此模式的标题行：

```
$ grep LSU tests/inputs/lsu.fq
@ITSLSUmock2p.ITS_M01380:138:000000000-C9GKM:1:1101:14440:2042 2:N:0
@ITSLSUmock2p.ITS_M01384:138:000000000-C9GKM:1:1101:14440:2043 2:N:0
```

如果目标只是找出有多少序列包含此字符串，我可以将其通过管道传递给 `wc`（字数统计）以使用 `-l` 选项计算行数：

```
$ grep LSU tests/inputs/lsu.fq | wc -l
       2
```

由于我的目标是提取标题包含子字符串 *LSU* 的序列记录，我需要做更多的工作。只要输入文件是 FASTQ 格式，我仍然可以使用 `grep`，但这需要更好地理解该格式。

# FASTQ 记录的结构

FASTQ 序列格式是从测序仪接收序列数据的常用方式，因为它包含了每个碱基的碱基呼叫和质量分数。也就是说，测序仪通常报告一个碱基以及该碱基正确的确定性度量。一些测序技术在例如均聚物运行（如多聚 *A* 运行，其中测序仪可能无法计算正确数量）方面存在困难。随着读长增长，许多测序仪也会对碱基呼叫失去信心。质量分数是拒绝或截断低质量读段的重要手段。

根据测序仪的不同，一些碱基可能难以区分，这种模糊性可能会使用我在第 1 章中描述的 IUPAC 代码报告，例如 *R* 代表 *A* 或 *G*，或 *N* 代表任何碱基。

FASTQ 格式与 Rosalind 挑战中许多问题使用的 FASTA 格式有些相似。作为提醒，FASTA 记录以 `>` 符号开头，后跟一个标识序列并可能包含元数据的标题行。序列本身紧随其后，可能是一行（可能很长）的文本，也可能分布在多行上。相比之下，FASTQ 记录必须始终恰好是四行，如图 16-1 所示。

![mpfb 1601](img/mpfb_1601.png)

###### 图 16-1\. FASTQ 记录的元素——尽管在此显示中长行被换行，但实际记录恰好包含四行

让我们仔细看看此图的内容：

1.  第一行以 `@` 符号开头，包含标题信息。

2.  第二行包含序列，没有换行符。

3.  第三行以 `+` 符号开头。通常它只是这个符号，但有时标题信息可能会重复。

4.  第四行包含序列中每个碱基的质量分数，也没有换行符。

5.  序列 ID 是第一个空格之前的所有字符。

6.  ID 后面可能跟有其他元数据，这些元数据包含在描述中。




7. 序列中的每个碱基在质量行中都有一个对应的值，代表该碱基正确的置信度。

FASTQ 文件的头部结构与 FASTA 记录的头部类似，不同之处在于它以`@`符号开头，而不是`>`。序列标识符通常是`@`之后到第一个空格之前的所有字符。包含序列的第二行不能包含任何换行符，序列中的每个碱基在第四行都有一个对应的质量值。第四行的质量分数使用字符的 ASCII 值来编码碱基识别的确定性。这些分数使用 ASCII 表中首次在第 3 章引入的可打印字符来表示。

ASCII 表中的前 32 个值是不可打印的控制字符和空格。可打印字符从 33 开始，先是标点符号，然后是数字。第一个字母`A`直到 65 才出现，大写字母在小写字母之前。以下是仓库中包含的`asciitbl.py`程序的输出，显示了 ASCII 表中 128 个值的序数值：

```
$ ./asciitbl.py
  0 NA      26 NA      52 4       78 N      104 h
  1 NA      27 NA      53 5       79 O      105 i
  2 NA      28 NA      54 6       80 P      106 j
  3 NA      29 NA      55 7       81 Q      107 k
  4 NA      30 NA      56 8       82 R      108 l
  5 NA      31 NA      57 9       83 S      109 m
  6 NA      32 SPACE   58 :       84 T      110 n
  7 NA      33 !       59 ;       85 U      111 o
  8 NA      34 "       60 <       86 V      112 p
  9 NA      35 #       61 =       87 W      113 q
 10 NA      36 $       62 >       88 X      114 r
 11 NA      37 %       63 ?       89 Y      115 s
 12 NA      38 &       64 @       90 Z      116 t
 13 NA      39 '       65 A       91 [      117 u
 14 NA      40 (       66 B       92 \      118 v
 15 NA      41 )       67 C       93 ]      119 w
 16 NA      42 *       68 D       94 ^      120 x
 17 NA      43 +       69 E       95 _      121 y
 18 NA      44 ,       70 F       96 `      122 z
 19 NA      45 -       71 G       97 a      123 {
 20 NA      46 .       72 H       98 b      124 |
 21 NA      47 /       73 I       99 c      125 }
 22 NA      48 0       74 J      100 d      126 ~
 23 NA      49 1       75 K      101 e      127 DEL
 24 NA      50 2       76 L      102 f
 25 NA      51 3       77 M      103 g
```

查看图 16-1 中 FASTQ 记录的质量行，观察字符如何从开头的高值（如大写字母）变化到末尾的低值（如标点符号和数字）。注意第四行的`@`和`+`符号代表可能的质量值，因此它们不是表示记录开始或分隔行的元字符。因此，FASTQ 记录不能使用换行符来分隔序列（如 FASTA 记录中那样）或质量行：`@`和`+`符号可能会成为行首字符，从而无法找到记录的开始。再加上那条通常只包含单个`+`符号、有时还会不必要地重复所有头部信息的完全无用的第三行，你就能明白为什么生物学家永远不应该被允许定义文件格式了。

有多种编码标准使用不同的范围来表示质量分数。

由于 FASTQ 记录必须是四行长，我可以使用`grep`的`-A|--after-context`选项来指定每个匹配后的尾随上下文行数：

```
$ grep -A 4 LSU tests/inputs/lsu.fq | head -4
@ITSLSUmock2p.ITS_M01380:138:000000000-C9GKM:1:1101:14440:2042 2:N:0
CAAGTTACTTCCTCTAAATGACCAAGCCTAGTGTAGAACCATGTCGTCAGTGTCAGTCTGAGTGTAGATCT\
CGGTGGTCGCCGTATCATTAAAAAAAAAAATGTAATACTACTAGTAATTATTAATATTATAATTTTGTCTA\
TTAGCATCTTATTATAGATAGAAGATATTATTCATATTTCACTATCTTATACTGATATCAGCTTTATCAGA\
TCACACTCTAGTGAAGATTGTTCTTAACTGAAATTTCCTTCTTCATACAGACACATTAATCTTACCTA
+
EFGGGGGGGGGCGGGGGFCFFFGGGGGFGGGGGGGGGGGFGGGGGGGFGFFFCFGGFFGGGGGGGGGFGGG\
GFGGGDG<FD@4@CFFGGGGCFFAFEFEG+,9,,,,99,,,5,,49,4,8,4,444,4,4,,,,,,,,,,,\
,,,8,,,,63,,,,,,,,376,3,,,,,,,8,,,,,,,,,+++++++++++++3++25+++0+*+0+*0+*\
**))*0))1/+++**************.****.*******0*********/(,(/).)))1)).).).
```

只要感兴趣的子串只出现在头部（即记录的第一行），这种方法就有效。如果`grep`在记录的任何其他行中找到了匹配项，它将打印该行以及接下来的三行，产生无用的垃圾信息。考虑到我希望能够精确控制搜索记录的哪些部分，以及输入文件可能是 FASTQ、FASTA 或任何其他格式，很快就能明显看出`grep`无法满足我的需求。

# 入门指南

首先，我将展示我的解决方案如何工作，然后我将挑战你实现你自己的版本。本练习的所有代码和测试都在仓库的`16_fastx_grep`目录中。首先切换到此目录并将解决方案复制到`fastx_grep.py`：

```
$ cd 16_fastx_grep
$ cp solution.py fastx_grep.py
```

`grep`的用法显示它接受两个位置参数：一个模式和一个或多个文件：

```
$ grep -h
usage: grep [-abcDEFGHhIiJLlmnOoqRSsUVvwxZ] [-A num] [-B num] [-C[num]]
	[-e pattern] [-f file] [--binary-files=value] [--color=when]
	[--context[=num]] [--directories=action] [--label] [--line-buffered]
	[--null] [pattern] [file ...]
```

请求`fastx_grep.py`程序的帮助，可以看到它有一个类似的接口，需要一个模式和一个或多个输入文件。此外，该程序可以解析不同的输入文件格式，生成各种输出格式，将输出写入文件，并执行不区分大小写的匹配：

```
$ ./fastx_grep.py -h
usage: fastx_grep.py [-h] [-f str] [-O str] [-o FILE] [-i]
                     PATTERN FILE [FILE ...]

Grep through FASTX files

positional arguments:
  PATTERN               Search pattern 
  FILE                  Input file(s) 

optional arguments:
  -h, --help            show this help message and exit
  -f str, --format str  Input file format (default: ) 
  -O str, --outfmt str  Output file format (default: ) 
  -o FILE, --outfile FILE
                        Output file (default: <_io.TextIOWrapper 
                        name='<stdout>' mode='w' encoding='utf-8'>)
  -i, --insensitive     Case-insensitive search (default: False) 
```

![1](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO1-1)

正则表达式（模式）是第一个位置参数。

![2](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO1-2)

第二个必需的位置参数是一个或多个文件参数。

![3](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO1-3)

序列的输入文件格式，可以是`fasta`或`fastq`。默认是从文件扩展名猜测。

![4](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO1-4)

输出文件格式，可以是`fasta`、`fastq`或`fasta-2line`之一。默认是使用与输入文件相同的格式。

![5](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO1-5)

输出文件名；默认是`STDOUT`。

![6](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO1-6)

是否执行不区分大小写的匹配；默认是`False`。

这个程序的参数比第一部分中的许多程序更复杂。像往常一样，我喜欢使用`NamedTuple`来建模选项：




```
from typing import List, NamedTuple, TextIO

class Args(NamedTuple):
    """ 命令行参数 """
    pattern: str 
    files: List[TextIO] 
    input_format: str 
    output_format: str 
    outfile: TextIO 
    insensitive: bool 
```

![1](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO2-1)

要使用的正则表达式。

![2](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO2-2)

一个或多个输入文件。

![3](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO2-3)

输入文件的格式，例如 FASTA 或 FASTQ。

![4](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO2-4)

输出文件的格式。

![5](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO2-5)

输出文件的名称。

![6](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO2-6)

是否执行不区分大小写的搜索。

以下是我定义程序参数的方式：

```
def get_args() -> Args:
    """ 获取命令行参数 """

    parser = argparse.ArgumentParser(
        description='Grep through FASTX files',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('pattern', 
                        metavar='PATTERN',
                        type=str,
                        help='Search pattern')

    parser.add_argument('file',
                        metavar='FILE',
                        nargs='+',
                        type=argparse.FileType('rt'), 
                        help='Input file(s)')

    parser.add_argument('-f',
                        '--format',
                        help='Input file format',
                        metavar='str',
                        choices=['fasta', 'fastq'], 
                        default='')

    parser.add_argument('-O',
                        '--outfmt',
                        help='Output file format',
                        metavar='str',
                        choices=['fasta', 'fastq', 'fasta-2line'], 
                        default='')

    parser.add_argument('-o',
                        '--outfile',
                        help='Output file',
                        type=argparse.FileType('wt'), 
                        metavar='FILE',
                        default=sys.stdout)

    parser.add_argument('-i', 
                        '--insensitive',
                        help='Case-insensitive search',
                        action='store_true')

    args = parser.parse_args()

    return Args(pattern=args.pattern,
                files=args.file,
                input_format=args.format,
                output_format=args.outfmt,
                outfile=args.outfile,
                insensitive=args.insensitive)
```

![1](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO3-1)

模式将是一个字符串。

![2](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO3-2)

输入必须是可读的文本文件。

![3](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO3-3)

使用 `choices` 来约束输入值。默认值将从输入文件扩展名中猜测。

![4](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO3-4)

使用 `choices` 约束值；默认使用输入格式。`fasta-2line` 选项不会将长序列拆分到多行，因此每条记录只使用两行。

![5](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO3-5)

输出文件将是一个可写的文本文件。默认是 `STDOUT`。

![6](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO3-6)

一个标志，用于指示不区分大小写的搜索。默认是 `False`。

如果你运行以下命令在 `lsu.fq` 测试文件中搜索 `LSU`，你应该会看到八行输出，代表两条 FASTQ 记录：

```
$ ./fastx_grep.py LSU tests/inputs/lsu.fq | wc -l
       8
```

然而，如果你搜索小写的 `lsu`，你应该看不到任何输出：

```
$ ./fastx_grep.py lsu tests/inputs/lsu.fq | wc -l
       0
```

使用 `-i|--insensitive` 标志执行不区分大小写的搜索：

```
$ ./fastx_grep.py -i lsu tests/inputs/lsu.fq  | wc -l
       8
```

你可以使用 `-o|--outfile` 选项将结果写入文件，而不是 `STDOUT`：

```
$ ./fastx_grep.py -o out.fq -i lsu tests/inputs/lsu.fq
$ wc -l out.fq
       8 out.fq
```

如果你查看 `out.fq` 文件，你会看到它和原始输入一样是 FASTQ 格式。你可以使用 `-O|--outfmt` 选项将其更改为 FASTA 等格式，并查看输出文件以验证格式：

```
$ ./fastx_grep.py -O fasta -o out.fa -i lsu tests/inputs/lsu.fq
$ head -3 out.fa
>ITSLSUmock2p.ITS_M01380:138:000000000-C9GKM:1:1101:14440:2042 2:N:0
CAAGTTACTTCCTCTAAATGACCAAGCCTAGTGTAGAACCATGTCGTCAGTGTCAGTCTG
AGTGTAGATCTCGGTGGTCGCCGTATCATTAAAAAAAAAAATGTAATACTACTAGTAATT
```

尝试使用 `fasta-2line` 输出格式，看看长序列如何不会被拆分到多行。请注意，该程序也适用于 FASTA 输入，而无需我指定文件格式，因为它会从 `.fa` 文件扩展名中猜测：

```
$ ./fastx_grep.py -o out.fa -i lsu tests/inputs/lsu.fa
$ ../15_seqmagique/seqmagique.py out.fa
name      min_len    max_len    avg_len    num_seqs
out.fa        281        301     291.00           2
```

运行 `pytest -v` 查看程序的所有测试，包括猜测文件格式、处理空文件、在区分和不区分大小写的情况下搜索小写和大写输入、写入输出文件以及写入不同的输出格式。当你认为你理解了程序必须处理的所有选项时，重新开始：

```
$ new.py -fp 'Grep through FASTX files' fastx_grep.py
Done, see new script "fastx_grep.py".
```

## 猜测文件格式

如果你查看上一节创建的 `out.fa`，你会看到它是 FASTA 格式，与输入格式匹配，但我从未指定输入文件格式。程序会智能地检查输入文件的文件扩展名，并使用 表 16-1 中的假设来猜测格式。同样，如果未指定输出格式，则假定输入文件格式是所需的输出格式。这是软件开发中 *DWIM* 原则的一个例子：Do What I Mean（做我所想）。

表 16-1. FASTA/Q 文件的常见文件扩展名

| 扩展名 | 格式 |
| --- | --- |
| `.fasta` | FASTA |
| `.fa` | FASTA |
| `.fna` | FASTA（核苷酸） |
| `.faa` | FASTA（氨基酸） |
| `.fq` | FASTQ |
| `.fastq` | FASTQ |

你的程序同样需要猜测输入文件的格式。我创建了一个 `guess_format()` 函数，它接受一个文件名并返回一个字符串，要么是 `fasta` 要么是 `fastq`。以下是该函数的框架：

```
def guess_format(filename: str) -> str:
    """ 从扩展名猜测格式 """

    return ''
```

这是我编写的测试。在定义参数之后，我建议你从这个函数开始。在你的代码通过这个测试之前，不要继续：



# 解决方案

根据我的经验，这是一个实际且复杂的程序，它涵盖了我经常编写的许多模式。程序首先验证并处理一些输入文件。我是一个真正懒惰的程序员^(2)，总是希望尽可能少地向我的程序提供信息，因此我很乐意编写一些代码来为我猜测文件格式。

## 从文件扩展名猜测文件格式

我将从根据文件扩展名猜测文件格式的函数开始：

```python
def guess_format(filename: str) -> str:
    """ Guess format from extension """

    ext = re.sub('^[.]', '', os.path.splitext(filename)[1]) 

    return 'fasta' if re.match('f(ast|a|n)?a$', ext) else 'fastq' if re.match( 
        'f(ast)?q$', ext) else ''
```

![1](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO4-1)

使用 `os.path.splitext()` 函数获取文件扩展名并移除前导点。

![2](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO4-2)

如果扩展名匹配 表 16-1 中 FASTA 文件的模式之一，则返回字符串 `fasta`；如果匹配 FASTQ 模式，则返回 `fastq`；否则返回空字符串。

回想一下，`os.path.splitext()` 将返回文件名的根和扩展名，作为一个 2 元组：

```python
>>> import os
>>> os.path.splitext('/foo/bar.fna')
('/foo/bar', '.fna')
```

由于我只对第二部分感兴趣，我可以使用 `_` 将元组的第一个成员赋值给一个临时变量：

```python
>>> _, ext = os.path.splitext('/foo/bar.fna')
>>> ext
'.fna'
```

或者，我选择索引元组以仅选择扩展名：

```python
>>> ext = os.path.splitext('/foo/bar.fna')[1]
>>> ext
'.fna'
```

由于我不想要前导点，我可以使用字符串切片来移除它，但这对我来说看起来晦涩难懂且难以阅读：

```python
>>> ext = os.path.splitext('/foo/bar.fna')[1][1:]
>>> ext
'fna'
```

相反，我更愿意使用我在 第 2 章 中首次介绍的 `re.sub()` 函数。我正在寻找的模式是字符串开头的字面点。脱字符 `^` 表示字符串的开头，而 `.` 是一个元字符，表示任意一个字符。为了表明我想要一个字面点，我必须在其前面放置一个反斜杠，如 `^\.`，或者将其放在字符类中，如 `^[.]`：

```python
>>> import re
>>> ext = re.sub('^[.]', '', os.path.splitext('/foo/bar.fna')[1]) 
>>> ext
'fna'
```

![1](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO5-1)

使用 `re.sub()` 移除文件扩展名开头的字面点。

如 表 16-1 所示，FASTA 文件有四种常见扩展名，我可以使用一个紧凑的正则表达式来表示它们。回想一下，`re` 模块中有两个用于搜索的函数：

*   `re.match()` 从字符串的开头查找匹配项。

*   `re.search()` 在字符串内的任何位置查找匹配项。

在此示例中，我使用 `re.match()` 函数来确保模式（第一个参数）在扩展名（第二个参数）的开头被找到：

```python
>>> re.match('f(ast|a|n)?a$', ext)
<re.Match object; span=(0, 3), match='fna'>
```

要从 `re.search()` 获得相同的结果，我需要在开头使用脱字符将模式锚定到字符串的开头：

```python
>>> re.search('^f(ast|a|n)?a$', ext)
<re.Match object; span=(0, 3), match='fna'>
```

图 16-2 描述了正则表达式的每个部分。

![mpfb 1602](img/mpfb_1602.png)

###### 图 16-2. 匹配四种 FASTA 模式的正则表达式

将其绘制为有限状态机图可能有助于理解，如 图 16-3 所示。

![mpfb 1603](img/mpfb_1603.png)

###### 图 16-3. 匹配四种 FASTA 模式的有限状态机图

由于 FASTQ 文件只有两种模式，该模式相对简单：

```python
>>> re.search('^f(ast)?q$', 'fq')
<re.Match object; span=(0, 2), match='fq'>
>>> re.search('^f(ast)?q$', 'fastq')
<re.Match object; span=(0, 5), match='fastq'>
```

图 16-4 解释了这个正则表达式。

![mpfb 1604](img/mpfb_1604.png)

###### 图 16-4. 匹配两种 FASTQ 模式的正则表达式

图 16-5 以有限状态机的形式展示了相同的概念。

![mpfb 1605](img/mpfb_1605.png)

###### 图 16-5. 匹配两种 FASTQ 模式的有限状态机图

## 我喜欢计划成真的时刻

以下是我如何使用本章第一部分介绍的结构编写 `main()` 函数：

```python
def main() -> None:
    args = get_args()
    regex = re.compile(args.pattern, re.IGNORECASE if args.insensitive else 0) 

    for fh in args.files: 
        input_format = args.input_format or guess_format(fh.name) 

        if not input_format: 
            sys.exit(f'Please specify file format for "{fh.name}"')

        output_format = args.output_format or input_format 

        for rec in SeqIO.parse(fh, input_format): 
            if any(map(regex.search, [rec.id, rec.description])): 
                SeqIO.write(rec, args.outfile, output_format) 
```

![1](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO6-1)

编译一个正则表达式以查找给定的模式。

![2](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO6-2)

遍历输入文件。

![3](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO6-3)

使用输入格式或从文件名猜测。

![4](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO6-4)

如果没有输入文件格式，则退出并报错。




![5](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO6-5)

使用输出格式或输入格式。

![6](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO6-6)

遍历文件中的每个序列。

![7](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO6-7)

查看序列 ID 或描述是否与模式匹配。

![8](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO6-8)

如果匹配，则将序列写入输出文件。

有几点我想强调，首先是我使用 `sys.exit()` 在处理文件的中途停止程序，如果我无法确定输出文件格式。这不是我期望用户提供的值，而是我希望在程序运行时能够弄清楚的。如果我无法确定，那么我需要向用户返回错误消息，并向操作系统返回一个退出值以表示失败。我需要用户重新开始并纠正缺失的信息，然后我才能继续。

我还想指出我使用 `any()` 函数，它在 `all()` 函数中有一个对应物。这两个函数都将一个真值列表简化为一个布尔值。`all()` 函数在 *所有* 值都为真时返回 `True`，否则返回 `False`：

```
>>> all([True, True, True])
True
>>> all([True, False, True])
False
```

而 `any()` 函数在 *任何* 值为真时返回 `True`，否则返回 `False`：

```
>>> any([True, False, True])
True
>>> any([False, False, False])
False
```

我将其与编译后的正则表达式一起使用，以搜索记录的 ID 和描述字段。该正则表达式还使用 `re.IGNORECASE` 标志来启用不区分大小写的匹配。为了解释这一点，我想偏离主题，谈谈 Python 如何使用 `and` 和 `or` 组合布尔值，以及使用相应的位运算符 `&` 和 `|` 组合位。

## 组合正则表达式搜索标志

默认情况下，正则表达式是区分大小写的，但此程序需要处理区分大小写和不区分大小写的搜索。例如，如果我搜索小写 *lsu*，但记录头只有大写 *LSU*，我预计这会失败：

```
>>> import re
>>> type(re.search('lsu', 'This contains LSU'))
<class 'NoneType'>
```

一种忽略大小写的方法是强制搜索模式和字符串都大写或小写：

```
>>> re.search('lsu'.upper(), 'This contains LSU'.upper())
<re.Match object; span=(14, 17), match='LSU'>
```

另一种方法是向 `re.search()` 函数提供一个可选标志：

```
>>> re.search('lsu', 'This contains LSU', re.IGNORECASE)
<re.Match object; span=(14, 17), match='LSU'>
```

这可以缩写为 `re.I`：

```
>>> re.search('lsu', 'This contains LSU', re.I)
<re.Match object; span=(14, 17), match='LSU'>
```

在程序中，我在编译正则表达式时使用了这个：

```
regex = re.compile(args.pattern, re.IGNORECASE if args.insensitive else 0) 
```

![1](img/#ch16.html_co_fastx_grep__creating_a_utility_program__span_class__keep_together__to_select_sequences__span__CO7-1)

如果 `args.insensitive` 为 `True`，则在编译模式时使用 `re.IGNORECASE` 选项；否则使用 `0`，表示没有选项。

我首先在 第 11 章 中展示了如何编译正则表达式。其优点是 Python 只需解析模式一次，这通常会使代码运行更快。在这里，我需要决定是否使用可选标志更改为不区分大小写的匹配。我可以使用其他此类标志更改正则表达式匹配的许多方面，这些标志可以使用按位或 `|` 运算符组合。我认为最好从 `help(re)` 的文档开始：

```
Each function other than purge and escape can take an optional 'flags' argument
consisting of one or more of the following module constants, joined by "|".
A, L, and U are mutually exclusive.
    A  ASCII       For string patterns, make \w, \W, \b, \B, \d, \D
                   match the corresponding ASCII character categories
                   (rather than the whole Unicode categories, which is the
                   default).
                   For bytes patterns, this flag is the only available
                   behaviour and needn't be specified.
    I  IGNORECASE  Perform case-insensitive matching.
    L  LOCALE      Make \w, \W, \b, \B, dependent on the current locale.
    M  MULTILINE   "^" matches the beginning of lines (after a newline)
                   as well as the string.
                   "$" matches the end of lines (before a newline) as well
                   as the end of the string.
    S  DOTALL      "." matches any character at all, including the newline.
    X  VERBOSE     Ignore whitespace and comments for nicer looking RE's.
    U  UNICODE     For compatibility only. Ignored for string patterns (it
                   is the default), and forbidden for bytes patterns.
```

仔细观察，我可以发现 `re.IGNORECASE` 是一个 [`enum`](https://oreil.ly/J6Wsy) 或 *枚举* 的可能值：

```
>>> type(re.IGNORECASE)
<enum 'RegexFlag'>
```

根据 [文档](https://oreil.ly/nONMy)，这是“`enum.IntFlag` 的子类”，[描述如下](https://oreil.ly/l1dyG)：

> 用于创建枚举常量的基类，这些常量可以使用按位运算符组合而不会失去其 `IntFlag` 成员资格。`IntFlag` 成员也是 `int` 的子类。

这意味着 `re.IGNORECASE` 深层是一个 `int`，就像 `False` 实际上是 `0`，`True` 实际上是 `1` 一样。我通过添加 `0` 进行了一些侦探工作来找出标志的整数值：

```
>>> for flag in sorted([re.A, re.I, re.L, re.M, re.S, re.X, re.U]):
...     print(f'{flag:15} {flag + 0:5} {0 + flag:#011b}')
...
re.IGNORECASE       2 0b000000010
re.LOCALE           4 0b000000100
re.MULTILINE        8 0b000001000
re.DOTALL          16 0b000010000
re.UNICODE         32 0b000100000
re.VERBOSE         64 0b001000000
re.ASCII          256 0b100000000
```

注意每个值都是 2 的幂，因此每个标志都可以由单个唯一位表示。这使得可以使用文档中提到的 `|` 运算符组合标志。为了演示，我可以使用前缀 `0b` 来表示原始字节字符串。以下是数字 1 和 2 的二进制表示。请注意，每个数字只使用一个设置为 1 的位：

```
>>> one = 0b001
>>> two = 0b010
```

如果我使用 `|` 来 *或* 这些位，每个位都使用 表 16-2 中显示的真值表进行组合。

表 16-2\. *或* (`|`) 的真值表

| 第一个 | 第二个 | 结果 |

| --- | --- | --- |

| T | T | T |

| T | F | T |

| F | T | T |

| F | F | F |

如 图 16-6 所示，Python 将查看每个位，如果任一位为 1 则选择 1，仅当两位都为 0 时才选择 0，结果为 `0b011`，这是数字 3 的二进制表示，因为位置 1 和 2 的位都被设置：

```
>>> one | two
3
```

![mpfb 1606](img/mpfb_1606.png)

###### 图 16-6\. 当对每一列位进行或运算时，任何位置的 1 都会产生 1；如果所有位都是 0，则结果为 0

当使用 `&` 运算符时，Python 仅在两位都为 1 时才产生 1；否则返回 0，如 表 16-3 所示。

表 16-3\. 与 (`&`) 的真值表

| 第一个 | 第二个 | 结果 |

| --- | --- | --- |

| T | T | T |

| T | F | F |

| F | T | F |

| F | F | F |

因此，使用 `&` 组合 `one` 和 `two` 将得到值 `0b000`，这是 0 的二进制表示：

```
>>> one & two
0
```




我可以使用 `|` 运算符来连接多个正则表达式位标志。例如，`re.IGNORECASE` 的值为 2，用二进制表示为 `0b010`，而 `re.LOCALE` 的值为 4，用二进制表示为 `0b100`。按位或运算将它们组合为 `0b110`，即数字 6：

```
>>> 0b010 | 0b100
6
```

我可以验证这一点：

```
>>> (re.IGNORECASE | re.LOCALE) == 6
True
```

回到 `re.compile()` 函数，默认情况下是区分大小写的：

```
>>> regex = re.compile('lsu')
>>> type(regex.search('This contains LSU'))
<class 'NoneType'>
```

如果用户希望进行不区分大小写的搜索，那么我需要执行类似这样的操作：

```
>>> regex = re.compile('lsu', re.IGNORECASE)
>>> regex.search('This contains LSU')
<re.Match object; span=(14, 17), match='LSU'>
```

一种避免这种情况的方法是使用 `if` 语句：

```
regex = None
if args.insensitive:
    regex = re.compile(args.pattern, re.IGNORECASE)
else:
    regex = re.compile(args.pattern)
```

我不喜欢这个解决方案，因为它违反了 *DRY* 原则：不要重复自己。我可以编写一个 `if` 表达式来选择 `re.IGNORECASE` 标志或某个表示 *无标志* 的默认值，这个默认值实际上是数字 0：

```
regex = re.compile(args.pattern, re.IGNORECASE if args.insensitive else 0)
```

如果我想扩展这个程序以包含文档中的任何其他搜索标志，我可以使用 `|` 来组合它们。第 6 章和第 12 章讨论了将多个值 *归约* 为单个值的概念。例如，我可以使用加法将数字列表归约为它们的和，或者使用乘法来创建乘积，并使用 `str.join()` 函数将字符串列表归约为单个值。我同样可以使用按位 `|` 来归约所有正则表达式标志：

```
>>> (re.A | re.I | re.L | re.M | re.S | re.X | re.U) + 0
382
```

因为这些标志使用唯一的位，所以可以通过使用 `&` 运算符来确定给定的位是否被设置，从而找出用于生成特定值的确切标志。例如，之前我展示了如何使用 `|` 组合标志 `re.IGNORECASE` 和 `re.LOCALE`：

```
>>> flags = re.IGNORECASE | re.LOCALE
```

要查看给定的标志是否存在于 `flags` 变量中，我使用 `&`。当我对它进行 *与* 运算时，它会被返回，因为只有两个值中都存在的 1 位才会被返回：

```
>>> flags & re.IGNORECASE
re.IGNORECASE
```

如果我 *与* 一个不在组合值中的标志，结果是 0：

```
>>> (flags & re.VERBOSE) + 0
0
```

关于组合位的信息就这么多。所以，如果你不知道，现在你知道了。

## 归约布尔值

我想把这个话题拉回到我在这个程序中使用的 `any()` 函数。就像整数值的按位组合一样，我同样可以归约多个布尔值。也就是说，下面是与 表 16-2 相同的信息，使用 `or` 运算符组合布尔值：

```
>>> True or True
True
>>> True or False
True
>>> False or True
True
>>> False or False
False
```

这与对布尔值列表使用 `any()` 相同。如果 *任何* 一个值为真，那么整个表达式就是 `True`：

```
>>> any([True, True])
True
>>> any([True, False])
True
>>> any([False, True])
True
>>> any([False, False])
False
```

下面是与 表 16-3 相同的数据，使用 `and` 组合布尔值：

```
>>> True and True
True
>>> True and False
False
>>> False and True
False
>>> False and False
False
```

这与使用 `all()` 相同。只有当 *所有* 值都为真时，整个表达式才会是 `True`：

```
>>> all([True, True])
True
>>> all([True, False])
False
>>> all([False, True])
False
>>> all([False, False])
False
```

这是我使用这个想法的代码行：

```
if any(map(regex.search, [rec.id, rec.description])):
```

`map()` 函数将 `rec.id` 和 `rec.description` 的每个值传递给 `regex.search()` 函数，生成一个可以解释其真值的值列表。如果其中任何一个为真——意味着我在至少一个字段中找到了匹配项——那么 `any()` 将返回 `True`，并且该序列应该被写入输出文件。

# 进一步探索

有时序列头包含键/值元数据，如 “Organism=Oryza sativa”。添加一个选项来搜索这些值。确保你在 *tests/inputs* 目录中添加一个输入文件示例，并在 *tests/fastx_grep_test.py* 中添加相应的测试。

扩展程序以处理其他输入序列格式，如 GenBank、EMBL 和 SwissProt。同样，确保添加示例文件和测试以确保你的程序正常工作。

修改程序以选择具有某些最小长度和质量分数的序列。

# 复习

本章要点：

*   FASTQ 文件格式要求每条记录由四行表示：标题行、序列行、分隔符行和质量分数行。

*   正则表达式匹配可以接受标志，这些标志控制例如是否执行不区分大小写的匹配。默认情况下，正则表达式是区分大小写的。

*   要指示多个正则表达式标志，请使用 `|`（*或*）按位运算符组合标志的整数值。

*   布尔值可以使用 `and` 和 `or` 操作以及 `any()` 和 `all()` 函数进行归约。

*   DWIM（Do What I Mean，做我所想）美学意味着你尝试预测用户自然且智能地希望程序做什么。

*   DRY（Don’t Repeat Yourself，不要重复自己）原则意味着你永远不要在代码中重复相同的想法，而是将其隔离到一个位置或函数中。

^(1) 有人说这是 *global regular expression print*（全局正则表达式打印）的缩写。

^(2) 根据 Tom Christiansen 等人所著的 [*Programming Perl*](https://oreil.ly/XnvaC)（O’Reilly, 2012），程序员的三大美德是懒惰、急躁和傲慢。

# 第 17 章。DNA 合成器：使用马尔可夫链创建合成数据

马尔可夫链是一种用于表示给定数据集中发现的可能性序列的模型。它是一种机器学习（ML）算法，因为它从输入数据中发现或学习模式。在这个练习中，我将展示如何使用在一组 DNA 序列上训练的马尔可夫链来生成新的 DNA 序列。

在这个练习中，你将：

*   读取一些输入序列文件，以找到给定 *k* 的所有唯一 k-mer。

*   使用这些 k-mer 创建一个马尔可夫链，以生成一些长度介于最小值和最大值之间的新序列。

*   了解生成器。

*   使用随机种子来复制随机选择。

## 理解马尔可夫链

在 Claude Shannon 的 [“A Mathematical Theory of Communication”](https://oreil.ly/8Gka4)（1948）中，作者描述了一个 *马尔可夫过程*，它与我用来说明正则表达式的图和有限状态图惊人地相似。Shannon 将此过程描述为“系统有限数量的可能 *状态*”和“一组转移概率”，即一个状态会导致另一个状态。

对于马尔可夫过程的一个例子，Shannon 描述了一个通过从英文字母表的 26 个字母和一个空格中随机选择来生成文本字符串的系统。在“零阶近似”中，每个字符被选中的概率相等。这个过程生成的字符串中，像 *bz* 和 *qr* 这样的字母组合可能与 *st* 和 *qu* 出现得一样频繁。然而，对实际英语单词的检查会显示，后两者比前两者常见几个数量级：

```
$ for LETTERS in bz qr st qu
> do echo -n $LETTERS && grep $LETTERS /usr/share/dict/words | wc -l; done
bz       4
qr       1
st   21433
qu    3553
```



为了更精确地模拟字母之间可能的转换，香农引入了一种“一阶近似……通过独立选择连续字母但每个字母保持其在自然语言中的相同概率而获得。”对于这个模型，我需要在具有代表性的英语文本上训练选择过程。香农指出，字母 `e` 的概率为 0.12，反映了其在英语单词中的使用频率，而 `w` 的使用频率要低得多，其概率为 0.02，如 图 17-1 所示。

![mpfb 1701](img/mpfb_1701.png)

###### 图 17-1. 一个有限状态图，显示了从英语中任何字符移动到字母 "e" 或 "w" 的概率

香农接着描述了一种“二阶近似”，其中后续字母是“根据各种字母跟随第一个字母的频率来选择的。”这与我在第一部分中多次使用的 k-mer 相关。在语言学中，这些被称为 *N-gram*。例如，给定 2-mer `th`，可能创建哪些 3-mer？字母 `e` 或 `r` 的可能性相当大，而 `z` 则是不可能的，因为没有英语单词包含序列 `thz`。

我可以粗略估计找到这些模式的频率。使用 `wc -l` 统计系统字典的行数，我找到了大约 236K 个英语单词：

```
$ wc -l /usr/share/dict/words
  235886 /usr/share/dict/words
```

为了找到子串的频率，我需要考虑到某些单词可能包含该模式两次。例如，以下是几个包含多次出现模式 `the` 的单词：

```
$ grep -E '.*the.*the.*' /usr/share/dict/words | head -3
diathermotherapy
enthelminthes
hyperthermesthesia
```

我可以使用 `grep -io` 以不区分大小写的方式（`-i`）搜索字符串 `thr` 和 `the`，而 `-o` 标志告诉 `grep` *仅*返回匹配的字符串，这将显示每个单词中的所有匹配项。我发现 `thr` 出现了 1,270 次，而 `the` 出现了 3,593 次：

```
$ grep -io thr /usr/share/dict/words | wc -l
    1270
$ grep -io the /usr/share/dict/words | wc -l
    3593
```

将这些数字除以单词总数，得出 `thr` 的频率为 0.005，`the` 的频率为 0.015，如 图 17-2 所示。

![mpfb 1702](img/mpfb_1702.png)

###### 图 17-2. 一个有限状态图，显示了从 "th" 移动到 "r" 或 "e" 的概率

我可以应用这些想法，通过读取一些样本序列并记录在某个 k-mer（如 10 个碱基对（bp））水平上的碱基顺序，来生成新的 DNA 序列。需要注意的是，不同的训练文本会影响模型。例如，英语单词和拼写随着时间的推移而变化，因此在像 *Beowulf* 和 *Canterbury Tales* 这样的古老英语文本上进行训练，与在现代报纸文章上进行训练会产生不同的结果。这就是机器学习的*学习*部分。许多 ML 算法旨在从某些数据集中找到模式，并将其应用于另一个数据集。就本程序而言，生成的序列在组成上将与输入序列具有一定的相似性。使用人类基因组作为训练数据运行程序，与使用来自海洋热液喷口的病毒宏基因组运行程序，将产生不同的结果。

#### 入门

你应该在包含此程序输入和测试的 `17_synth` 目录中工作。首先，将解决方案复制为程序 `synth.py`：

```
$ cd 17_synth
$ cp solution.py synth.py
```

此程序有大量参数。运行帮助以查看它们：

```
$ ./synth.py -h
usage: synth.py [-h] [-o FILE] [-f format] [-n number] [-x max] [-m min]
                [-k kmer] [-s seed]
                FILE [FILE ...]

Create synthetic DNA using Markov chain

positional arguments:
  FILE                  Training file(s) 

optional arguments:
  -h, --help            show this help message and exit
  -o FILE, --outfile FILE
                        Output filename (default: out.fa) 
  -f format, --format format
                        Input file format (default: fasta) 
  -n number, --num number
                        Number of sequences to create (default: 100) 
  -x max, --max_len max
                        Maximum sequence length (default: 75) 
  -m min, --min_len min
                        Minimum sequence length (default: 50) 
  -k kmer, --kmer kmer  Size of kmers (default: 10) 
  -s seed, --seed seed  Random seed value (default: None) 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-1)

唯一必需的参数是一个或多个输入文件。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-2)

输出文件名将默认为 `out.fa`。

![3](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-3)

输入格式应为 `fasta` 或 `fastq`，并默认为前者。

![4](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-4)

默认生成的序列数量为 100。

![5](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-5)

默认的最大序列长度为 75 bp。

![6](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-6)

默认的最小序列长度为 50 bp。

![7](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-7)

默认的 k-mer 长度为 10 bp。

![8](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-8)

默认的随机种子是 `None` 值。

像往常一样，我创建了一个 `Args` 类来表示这些参数。我使用以下 `typing` 导入。注意 `Dict` 在程序后面会用到：

```
from typing import NamedTuple, List, TextIO, Dict, Optional

class Args(NamedTuple):
    """ Command-line arguments """
    files: List[TextIO] 
    outfile: TextIO 
    file_format: str 
    num: int 
    min_len: int 
    max_len: int 
    k: int 
    seed: Optional[int] 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-1)

输入 `files` 将是一个已打开的文件句柄列表。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-2)

`outfile` 将是一个已打开的文件句柄。

![3](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-3)

输入文件的 `file_format` 是一个字符串。

![4](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-4)

要生成的序列数量（`num`）是一个整数。

![5](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-5)

`min_len` 是一个整数。

![6](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-6)

`max_len` 是一个整数。

![7](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-7)

k-mer 长度的 `k` 是一个整数。

![8](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-8)

随机种子可以是值 `None` 或一个整数。

以下是我定义程序参数的方式：



```
def get_args() -> Args:
    """ 获取命令行参数 """

    parser = argparse.ArgumentParser(
        description='使用马尔可夫链创建合成 DNA',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        help='训练文件',
                        metavar='FILE',
                        nargs='+',
                        type=argparse.FileType('rt')) 

    parser.add_argument('-o',
                        '--outfile',
                        help='输出文件名',
                        metavar='FILE',
                        type=argparse.FileType('wt'), 
                        default='out.fa')

    parser.add_argument('-f',
                        '--format',
                        help='输入文件格式',
                        metavar='format',
                        type=str,
                        choices=['fasta', 'fastq'], 
                        default='fasta')

    parser.add_argument('-n',
                        '--num',
                        help='要创建的序列数量',
                        metavar='number',
                        type=int,
                        default=100) 

    parser.add_argument('-x',
                        '--max_len',
                        help='最大序列长度',
                        metavar='max',
                        type=int,
                        default=75) 

    parser.add_argument('-m',
                        '--min_len',
                        help='最小序列长度',
                        metavar='min',
                        type=int,
                        default=50) 

    parser.add_argument('-k',
                        '--kmer',
                        help='kmer 的大小',
                        metavar='kmer',
                        type=int,
                        default=10) 

    parser.add_argument('-s',
                        '--seed',
                        help='随机种子值',
                        metavar='seed',
                        type=int,
                        default=None) 

    args = parser.parse_args()

    return Args(files=args.file,
                outfile=args.outfile,
                file_format=args.format,
                num=args.num,
                min_len=args.min_len,
                max_len=args.max_len,
                k=args.kmer,
                seed=args.seed)
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-1)

`type` 参数将值限制为可读的文本文件，而 `nargs` 要求一个或多个值。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-2)

`type` 参数将值限制为可写的文本文件，默认文件名为 `out.fa`。

![3](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-3)

`choices` 参数将值限制为 `fasta` 或 `fastq`，默认值为 `fasta`。

![4](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-4)

`type` 参数将其限制为有效的整数值，默认值为 `100`。

![5](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-5)

`type` 参数将其限制为有效的整数值，默认值为 `75`。

![6](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-6)

`type` 参数将其限制为有效的整数值，默认值为 `50`。

![7](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-7)

`type` 参数将其限制为有效的整数值，默认值为 `10`。

![8](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-8)

`type` 参数将其限制为有效的整数值，默认值为 `None`。

`seed` 的 `type=int` 但默认值为 `None` 可能看起来有点奇怪，因为 `None` 不是整数。我的意思是，如果用户为种子提供了任何值，它必须是有效的整数；否则，值将是 `None`。这也反映在 `Args.seed` 的定义中，它是一个 `Optional[int]`，这意味着值可以是 `int` 或 `None`。请注意，这等同于 `typing.Union[int, None]`，即 `int` 类型和 `None` 值的联合。

## 理解随机种子

这个程序在生成序列时具有一定的随机性。我可以从香农的零阶实现开始，其中我独立随机选择每个碱基。我可以使用 `random.choice()` 函数来选择一个碱基：

```
>>> bases = list('ACGT')
>>> import random
>>> random.choice(bases)
'G'
```

如果我想生成一个 10-bp 的序列，我可以使用列表推导式和 `range()` 函数，像这样：

```
>>> [random.choice(bases) for _ in range(10)]
['G', 'T', 'A', 'A', 'C', 'T', 'C', 'T', 'C', 'T']
```

我可以进一步使用 `random.randint()` 函数在最小和最大长度之间选择一个随机序列长度：

```
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'T', 'C', 'A', 'C', 'C', 'A', 'G', 'C', 'A', 'G']
```

如果你在你的电脑上执行前面的代码，你不太可能看到与所示相同的输出。幸运的是，这些选择只是伪随机的，因为它们是由随机数生成器（RNG）确定性地产生的。真正随机、不可重现的选择将使测试这个程序变得不可能。

我可以使用一个*种子*或初始值来强制伪随机选择变得可预测。如果你阅读 `help(random.seed)`，你会看到“支持的种子类型是 `None`、`int`、`float`、`str`、`bytes` 和 `bytearray`。”例如，我可以使用一个整数作为种子：

```
>>> random.seed(1)
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['A', 'G', 'A', 'T', 'T', 'T', 'T', 'C', 'A', 'T', 'A', 'T']
```

我也可以使用一个字符串：

```
>>> random.seed('markov')
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'A', 'G', 'C', 'T', 'A', 'A', 'C', 'G', 'T', 'C', 'C', 'C', 'G', 'G']
```

如果你执行前面的代码，你应该会得到完全相同的输出。默认情况下，随机种子是 `None`，你会注意到这是程序的默认值。这与根本不设置种子相同，因此当程序以默认值运行时，它将以伪随机方式运行。在测试时，我可以提供一个将产生已知结果的值，以验证程序是否正常工作。

请注意，我强制用户必须提供一个整数值。虽然我发现使用整数很方便，但在编写自己的程序时，你可以使用字符串、数字或字节作为种子。只需记住，整数 `4` 和字符串 `'4'` 是两个不同的值，会产生不同的结果：

```
>>> random.seed(4) 
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'A', 'T', 'T', 'C', 'A', 'A', 'A', 'T', 'G', 'A', 'C', 'G']
>>> random.seed('4') 
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'A', 'T', 'C', 'G', 'G', 'A', 'G', 'A', 'C', 'C', 'A']
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO4-1)

使用整数值 `4` 作为种子。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO4-2)

使用字符串值 `'4'` 作为种子。

随机种子会影响从那时起对 `random` 函数的每次调用。这会对你的程序产生*全局*影响，因此应极其谨慎地对待。通常，我会在验证参数后立即在程序中设置随机种子：

```
def main() -> None:
    args = get_args()
    random.seed(args.seed)
```



如果种子是默认值`None`，这将不会影响`random`函数。如果用户提供了种子值，那么所有后续的`random`调用都会受到影响。

## 读取训练文件

我程序的第一步是读取训练文件。由于我使用`argparse`定义了这个参数，输入文件的验证过程已经处理好了，我知道我将得到一个`List[TextIO]`，即一个已打开的文件句柄列表。我将像前面章节一样，使用`Bio.SeqIO.parse()`来读取序列。

从训练文件中，我想生成一个字典，描述每个 k-mer 之后可能出现的加权碱基。我认为使用类型别名来定义几个新类型来描述这个会很有帮助。首先，我想要一个字典，将像*T*这样的碱基映射到一个 0 到 1 之间的浮点值，以描述选择该碱基的概率。我将其称为`WeightedChoice`：

```
WeightedChoice = Dict[str, float]
```

例如，在序列*ACGTACGC*中，3-mer *ACG*之后以相等的可能性跟随*T*或*C*。我这样表示：

```
>>> choices = {'T': 0.5, 'C': 0.5}
```

接下来，我想要一个类型，将 k-mer *ACG*映射到这些选择。我将其称为`Chain`，因为它代表了马尔可夫链：

```
Chain = Dict[str, WeightedChoice]
```

它看起来像这样：

```
>>> weighted = {'ACG': {'T': 0.5, 'C': 0.5}}
```

输入文件中每个序列的每个 k-mer 都将有一个加权选项字典，用于选择下一个碱基。以下是我如何使用它来定义一个读取训练文件的函数：

```
def read_training(fhs: List[TextIO], file_format: str, k: int) -> Chain: 
    """ 读取训练文件，返回链的字典 """

    pass 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO5-1)

该函数接受一个文件句柄列表、文件格式以及要读取的 k-mer 大小。它返回`Chain`类型。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO5-2)

目前使用`pass`不做任何操作，并返回`None`。

由于 k-mer 在此解决方案中占据重要地位，你可能想使用第一部分中的`find_kmers()`函数。提醒一下，对于具有此签名的函数：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """ 在字符串中查找 k-mer """
```

我将使用以下测试：

```
def test_find_kmers() -> None:
    """ 测试 find_kmers """

    assert find_kmers('ACTG', 2) == ['AC', 'CT', 'TG']
    assert find_kmers('ACTG', 3) == ['ACT', 'CTG']
    assert find_kmers('ACTG', 4) == ['ACTG']
```

我认为看看这个函数具体输入什么以及我期望它返回什么会很有帮助。在*tests/unit_test.py*文件中，你会找到这个程序的所有单元测试。以下是该函数的测试：

```
def test_read_training() -> None: 
    """ 测试 read_training """

    f1 = io.StringIO('>1\nACGTACGC\n') 
    assert read_training([f1], 'fasta', 4) == { 
        'ACG': { 'T': 0.5, 'C': 0.5 },
        'CGT': { 'A': 1.0 },
        'GTA': { 'C': 1.0 },
        'TAC': { 'G': 1.0 }
    }

    f2 = io.StringIO('@1\nACGTACGC\n+\n!!!!!!!!') 
    assert read_training([f2], 'fastq', 5) == {  
        'ACGT': { 'A': 1.0 },
        'CGTA': { 'C': 1.0 },
        'GTAC': { 'G': 1.0 },
        'TACG': { 'C': 1.0 }
    }
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO6-1)

该函数不接受任何参数，并返回`None`。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO6-2)

定义一个模拟文件句柄，其中包含一个 FASTA 格式的单个序列。

![3](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO6-3)

以 FASTA 格式读取数据，并返回 4-mer 的马尔可夫链。

![4](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO6-4)

定义一个模拟文件句柄，其中包含一个 FASTQ 格式的单个序列。

![5](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO6-5)

以 FASTQ 格式读取数据，并返回 5-mer 的马尔可夫链。

为了帮助你更好地理解 k-mer，我包含了一个名为`kmer_tiler.py`的程序，它将向你展示给定序列中重叠的 k-mer。前面函数中的第一个测试检查 3-mer *ACG*之后以相等概率跟随*T*或*C*，从而创建 4-mer *ACGT*和*ACGC*。查看`kmer_tiler.py`的输出，我可以看到这两种可能性：

```
$ ./kmer_tiler.py ACGTACGC -k 4
There are 5 4-mers in "ACGTACGC."
ACGTACGC
ACGT 
 CGTA
  GTAC
   TACG
    ACGC 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO7-1)

*ACG*后跟*T*。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO7-2)

*ACG*后跟*C*。

利用这些信息，我可以创建香农的二阶近似。例如，如果我随机选择 3-mer *ACG*来开始生成一个新序列，我可以以相等的概率添加*T*或*C*。根据这个训练数据，我永远无法附加*A*或*G*，因为这些模式从未出现过。

这是一个编写起来比较棘手的函数，所以让我给你一些提示。首先，你需要在所有文件的所有序列中找到所有的 k-mer。对于每个 k-mer，你需要找到长度为`k - 1`的序列的所有可能结尾。也就是说，如果`k`是`4`，你首先找到所有的 4-mer，然后记录前导 3-mer 如何用最后一个碱基完成。

我使用了`collections.Counter()`，最终得到了一个看起来像这样的中间数据结构：

```
{
    'ACG': Counter({'T': 1, 'C': 1}),
    'CGT': Counter({'A': 1}),
    'GTA': Counter({'C': 1}),
    'TAC': Counter({'G': 1})
}
```

由于输入文件都是 DNA 序列，每个 k-mer 最多可以有四种可能的选择。马尔可夫链的关键在于给这些值赋予权重，所以接下来，我需要将每个选项除以选项总数。对于*ACG*，有两个可能的值，每个出现一次，所以它们各获得 1/2 或 0.5 的权重。我从这个函数返回的数据结构如下所示：

```
{
    'ACG': {'T': 0.5, 'C': 0.5},
    'CGT': {'A': 1.0},
    'GTA': {'C': 1.0},
    'TAC': {'G': 1.0}
}
```

我建议你首先专注于编写一个能通过此测试的函数。

## 生成序列

接下来，我建议你专注于使用`Chain`来生成新序列。以下是你的函数的一个框架：

```
def gen_seq(chain: Chain, k: int, min_len: int, max_len: int) -> Optional[str]: 
    """ 生成一个序列 """

    return '' 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO8-1)

该函数接受`Chain`、k-mer 的大小以及最小和最大序列长度。它可能返回也可能不返回一个新的序列字符串，原因我稍后会解释。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO8-2)

目前，返回空字符串。

在编写函数框架时，我交替使用`pass`和返回某个虚拟值。这里我使用空字符串，因为函数返回`str`。重点只是创建一个 Python 可以解析并且我可以用于测试的函数。此时，我*预期*该函数会失败。

以下是我为此编写的测试：



```
def test_gen_seq() -> None: 
    """ 测试 gen_seq """

    chain = { 
        'ACG': { 'T': 0.5, 'C': 0.5 },
        'CGT': { 'A': 1.0 },
        'GTA': { 'C': 1.0 },
        'TAC': { 'G': 1.0 }
    }

    state = random.getstate() 
    random.seed(1) 
    assert gen_seq(chain, k=4, min_len=6, max_len=12) == 'CGTACGTACG' 
    random.seed(2) 
    assert gen_seq(chain, k=4, min_len=5, max_len=10) == 'ACGTA' 
    random.setstate(state) 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO9-1)

该函数不接受任何参数，并返回 `None`。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO9-2)

这是 `read_training()` 函数返回的数据结构。

![3](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO9-3)

保存 `random` 模块的当前全局状态。

![4](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO9-4)

将种子设置为已知值 `1`。

![5](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO9-5)

验证是否生成了正确的序列。

![6](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO9-6)

将种子设置为另一个已知值 `2`。

![7](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO9-7)

验证是否生成了正确的序列。

![8](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO9-8)

将 `random` 模块恢复到之前的任何状态。

如前所述，全局调用 `random.seed()` 会修改 `random` 模块的状态。我使用 `random.getstate()` 在修改前保存当前状态，然后在测试完成后恢复该状态。

这是一个编写起来比较棘手的函数，因此我会给你一些指导。你将首先随机选择要生成的序列长度，而 `random.randint()` 函数正好可以做到这一点。请注意，上下限都是包含在内的：

```
>>> min_len, max_len = 5, 10
>>> import random
>>> seq_len = random.randint(min_len, max_len)
>>> seq_len
9
```

接下来，你应该使用马尔可夫 `Chain` 结构中的一个键来初始化序列。注意需要将 `list(chain.keys())` 强制转换，以避免出现“`dict_keys` object is not subscriptable”错误：

```
>>> chain = {
...     'ACG': { 'T': 0.5, 'C': 0.5 },
...     'CGT': { 'A': 1.0 },
...     'GTA': { 'C': 1.0 },
...     'TAC': { 'G': 1.0 }
... }
>>> seq = random.choice(list(chain.keys()))
>>> seq
'ACG'
```

我决定设置一个循环，条件是序列长度小于所选的序列长度。在循环内部，我将继续添加碱基。为了选择每个新的碱基，我需要获取不断增长的序列的最后 `k - 1` 个碱基，这可以通过列表切片和负索引来完成。以下是循环的一次迭代：

```
>>> k = 4
>>> while len(seq) < seq_len:
...     prev = seq[-1 * (k - 1):]
...     print(prev)
...     break
...
ACG
```

如果这个先前的值存在于给定的链中，那么我可以使用 `random.choices()` 函数选择下一个碱基。如果你阅读 `help(random.choices)`，你会看到这个函数接受一个 `population`（从中选择）、`weights`（选择时考虑的权重）和一个 `k`（要返回的选择数量）。给定 k-mer 的链的键就是 population：

```
>>> opts = chain['ACG']
>>> pop = opts.keys()
>>> pop
dict_keys(['T', 'C'])
```

链的值就是权重：

```
>>> weights = opts.values()
>>> weights
dict_values([0.5, 0.5])
```

注意需要使用 `list()` 强制转换键和值，并且 `random.choices()` 即使你只要求一个也总是返回一个 `list`，因此你需要选择第一个值：

```
>>> from random import choices
>>> next = choices(population=list(pop), weights=list(weights), k=1)
>>> next
['T']
```

我可以将其附加到序列中：

```
>>> seq += next[0]
>>> seq
'ACGT'
```

循环会重复，直到序列达到正确的长度，或者我选择了一个在链中不存在的先前值。下次循环时，`prev` 3-mer 将是 *CGT*，因为这些是 `seq` 的最后三个碱基。碰巧 *CGT* 是链中的一个键，但你有时可能会发现无法继续序列，因为下一个 k-mer 在链中不存在。在这种情况下，你可以退出循环并从函数返回 `None`。这就是为什么 `gen_seq()` 函数签名返回 `Optional[str]`；我不希望我的函数返回太短的序列。我建议你在这个函数通过单元测试之前不要继续。

## 构建程序

一旦你可以读取训练文件并使用马尔可夫链算法生成新序列，你就准备好将新序列打印到输出文件了。以下是我的程序工作原理的概要：

```
def main() -> None:
    args = get_args()
    random.seed(args.seed)
    chains = read_training(...)
    seqs = calls to gen_seq(...)
    print each sequence to the output file
    print the final status
```

请注意，程序只会生成 FASTA 输出，并且每个序列的 ID 应从 1 开始编号。也就是说，你的输出文件应该看起来像这样：

```
>1
GGATTAGATA
>2
AGTCAACG
```

测试套件相当大，因为有很多选项需要检查。我建议你运行 `make test` 或阅读 *Makefile* 以查看更长的命令，确保你正确运行了所有单元测试和集成测试。

# 解决方案

对于这个程序，我只有一个解决方案，因为它已经足够复杂了。我将从读取训练文件的函数开始，这需要你从 `collections` 模块导入 `defaultdict()` 和 `Counter()`：

```
def read_training(fhs: List[TextIO], file_format: str, k: int) -> Chain:
    """ 读取训练文件，返回链的字典 """

    counts: Dict[str, Dict[str, int]] = defaultdict(Counter) 
    for fh in fhs: 
        for rec in SeqIO.parse(fh, file_format): 
            for kmer in find_kmers(str(rec.seq), k): 
                counts[kmer[:k - 1]][kmer[-1]] += 1 

    def weight(freqs: Dict[str, int]) -> Dict[str, float]: 
        total = sum(freqs.values()) 
        return {base: freq / total for base, freq in freqs.items()} 

    return {kmer: weight(freqs) for kmer, freqs in counts.items()} 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-1)

初始化一个字典来保存马尔可夫链。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-2)

遍历每个文件句柄。

![3](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-3)

遍历文件句柄中的每个序列。

![4](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-4)

遍历序列中的每个 k-mer。

![5](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-5)

使用 k-mer 的前缀作为马尔可夫链的键，并增加最后一个碱基的计数。

![6](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-6)

定义一个函数，将计数转换为加权值。

![7](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-7)

找出碱基的总数。

![8](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-8)

将每个碱基的频率除以总数。

![9](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-9)



使用字典推导式将原始计数转换为权重。

这使用了来自第一部分的`find_kmers()`函数，其代码如下：

```python
def find_kmers(seq: str, k: int) -> List[str]:
    """ Find k-mers in string """

    n = len(seq) - k + 1 
    return [] if n < 1 else [seq[i:i + k] for i in range(n)] 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO11-1)

k-mer 的数量等于序列长度减去`k`再加 1。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO11-2)

使用列表推导式从序列中选取所有 k-mer。

以下是我编写的`gen_seq()`函数，用于生成单个序列：

```python
def gen_seq(chain: Chain, k: int, min_len: int, max_len: int) -> Optional[str]:
    """ Generate a sequence """

    seq = random.choice(list(chain.keys())) 
    seq_len = random.randint(min_len, max_len) 

    while len(seq) < seq_len: 
        prev = seq[-1 * (k - 1):] 
        if choices := chain.get(prev): 
            seq += random.choices(population=list(choices.keys()), 
                                  weights=list(choices.values()),
                                  k=1)[0]
        else:
            break 

    return seq if len(seq) >= min_len else None 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-1)

将序列初始化为链键值中的一个随机选择。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-2)

为序列选择一个长度。

![3](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-3)

当序列长度小于所需长度时，执行循环。

![4](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-4)

选取最后的`k - 1`个碱基。

![5](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-5)

尝试获取此 k-mer 的选项列表。

![6](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-6)

使用加权选项随机选择下一个碱基。

![7](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-7)

如果在链中找不到此 k-mer，则退出循环。

![8](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-8)

如果新序列足够长则返回；否则返回`None`。

为了整合所有这些，以下是我的`main()`函数：

```python
def main() -> None:
    args = get_args()
    random.seed(args.seed) 
    if chain := read_training(args.files, args.file_format, args.k): 
        seqs = (gen_seq(chain, args.k, args.min_len, args.max_len) 
                for _ in count())

        for i, seq in enumerate(filter(None, seqs), start=1): 
            print(f'>{i}\n{seq}', file=args.outfile) 
            if i == args.num: 
                break

        print(f'Done, see output in "{args.outfile.name}".') 
    else:
        sys.exit(f'No {args.k}-mers in input sequences.') 
```

![1](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-1)

设置随机种子。

![2](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-2)

使用给定的格式和大小`k`读取训练文件。如果序列短于`k`，此操作可能会失败。

![3](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-3)

创建一个生成器来产生序列。

![4](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-4)

使用`filter()`和谓词`None`从`seqs`生成器中移除假值元素。使用`enumerate()`从 1 开始（而非 0）迭代索引位置和序列。

![5](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-5)

使用索引位置作为 ID，以 FASTA 格式打印序列。

![6](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-6)

如果已生成足够数量的序列，则跳出循环。

![7](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-7)

打印最终状态。

![8](img/#ch17.html_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-8)

告知用户为何无法生成序列。

我想花点时间解释一下前面代码中的生成器。我使用`range()`函数来生成所需数量的序列。我本可以使用列表推导式，如下所示：

```python
>>> from solution import gen_seq, read_training
>>> import io
>>> f1 = io.StringIO('>1\nACGTACGC\n')
>>> chain = read_training([f1], 'fasta', k=4)
>>> [gen_seq(chain, k=4, min_len=3, max_len=5) for _ in range(3)]
['CGTACG', 'CGTACG', 'TACGTA']
```

列表推导式会强制在进入下一行之前创建所有序列。如果我要创建数百万个序列，程序会在此处阻塞，并且很可能使用大量内存来存储所有序列。如果我将列表推导式的方括号`[]`替换为圆括号`()`，那么它就变成了一个惰性生成器：

```python
>>> seqs = (gen_seq(chain, k=4, min_len=3, max_len=5) for _ in range(3))
>>> type(seqs)
<class 'generator'>
```

我仍然可以像处理列表一样通过迭代值来使用它，但这些值只在需要时才被生成。这意味着创建生成器的代码行几乎会立即执行，然后进入`for`循环。此外，程序只使用生成下一个序列所需的内存。

使用`range()`和序列数量的一个小问题是，我知道`gen_seq()`函数有时可能会返回`None`，以表示随机选择导致沿着一条无法产生足够长序列的链进行。我需要生成器在没有上限的情况下运行，并且我会编写代码在生成足够数量的序列后停止请求。我可以使用`itertools.count()`创建一个无限序列，并使用`filter()`和谓词`None`来移除假值元素：

```python
>>> seqs = ['ACGT', None, 'CCCGT']
>>> list(filter(None, seqs))
['ACGT', 'CCCGT']
```

我可以运行最终程序，使用默认值创建一个输出文件：

```
$ ./synth.py tests/inputs/*
Done, see output in "out.fa".
```

然后我可以使用来自第 15 章的`seqmagique.py`来验证它是否生成了正确数量的序列，并且长度在预期范围内：

```
$ ../15_seqmagique/seqmagique.py out.fa
name      min_len    max_len    avg_len    num_seqs
out.fa         50         75      63.56         100
```

简直太棒了。

# 进一步探索

添加一个序列`--type`选项，以生成 DNA 或 RNA。

扩展程序以处理双端测序数据，其中正向和反向读段位于两个单独的文件中。

既然你已经理解了马尔可夫链，你可能有兴趣看看它们在生物信息学其他地方是如何使用的。例如，[HMMER](http://hmmer.org)工具使用隐马尔可夫模型在序列数据库中寻找同源序列并创建序列比对。

# 复习

本章要点：

*   随机种子用于复制伪随机选择。

*   马尔可夫链可用于编码图中一个节点移动到另一个节点或状态的概率。

*   通过将方括号替换为圆括号，可以将列表推导式转换为惰性生成器。

# 第 18 章. FASTX 采样器：随机子采样序列文件



基因组学和宏基因组学中的序列数据集可能变得异常庞大，需要耗费大量时间和计算资源进行分析。许多测序仪每个样本能产生数千万条读段，而许多实验涉及数十到数百个样本，每个样本又有多个技术重复，从而产生从 GB 到 TB 级别的数据。通过随机子采样序列来减小输入文件的大小，可以让你更快地探索数据。在本章中，我将展示如何使用 Python 的`random`模块从 FASTA/FASTQ 序列文件中选取部分读段。

你将学到：

*   非确定性采样

#### 入门

本练习的代码和测试位于`18_fastx_sampler`目录。首先，复制一个名为`sampler.py`的程序的解决方案：

```
$ cd 18_fastx_sampler/
$ cp solution.py sampler.py
```

用于测试此程序的 FASTA 输入文件将由你在第 17 章编写的`synth.py`程序生成。如果你尚未完成该程序的编写，请务必在执行`make fasta`之前将解决方案复制到该文件名，以创建三个 FASTA 文件，分别包含 1K、10K 和 100K 条读段，每条长度在 75 到 200 bp 之间，文件名分别为`n1k.fa`、`n10k.fa`和`n100k.fa`。使用`seqmagique.py`验证文件是否正确：

```
$ ../15_seqmagique/seqmagique.py tests/inputs/n1*
name                     min_len    max_len    avg_len    num_seqs
tests/inputs/n100k.fa         75        200     136.08      100000
tests/inputs/n10k.fa          75        200     136.13       10000
tests/inputs/n1k.fa           75        200     135.16        1000
```

运行`sampler.py`以从最小的文件中选取默认的 10%序列。如果你使用随机种子`1`，你应该得到 95 条读段：

```
$ ./sampler.py -s 1 tests/inputs/n1k.fa
Wrote 95 sequences from 1 file to directory "out"
```

结果可以在名为`out`的输出目录中找到一个名为`n1k.fa`的文件。验证的一种方法是使用`grep -c`计算它在每条记录开头找到符号`>`的次数：

```
$ grep -c '>' out/n1k.fa
95
```

请注意，如果你碰巧忘记了`>`周围的引号，会有一个棘手的错误等着你：

```
$ grep -c > out/n1k.fa
usage: grep [-abcDEFGHhIiJLlmnOoqRSsUVvwxZ] [-A num] [-B num] [-C[num]]
	[-e pattern] [-f file] [--binary-files=value] [--color=when]
	[--context[=num]] [--directories=action] [--label] [--line-buffered]
	[--null] [pattern] [file ...]
```

等等，刚才发生了什么？记住`>`是`bash`中用于将一个程序的`STDOUT`*重定向*到文件的运算符。在前面的命令中，我运行`grep`时参数不足，并将输出重定向到`out/n1k.fa`。你看到的输出是打印到`STDERR`的用法信息。没有内容打印到`STDOUT`，因此这个空输出覆盖了`out/n1k.fa`文件，现在它为空：

```
$ wc out/n1k.fa
       0       0       0 out/n1k.fa
```

我指出这一点是因为我曾因这个“宝贝”丢失过几个序列文件。数据已永久丢失，因此我必须重新运行前面的命令来重新生成文件。完成此操作后，我建议你改用`seqmagique.py`来验证内容：

```
$ ../15_seqmagique/seqmagique.py out/n1k.fa
name          min_len    max_len    avg_len    num_seqs
out/n1k.fa         75        200     128.42          95
```

## 审查程序参数

这是一个相当复杂的程序，有许多选项。运行`sampler.py`程序以请求帮助。请注意，唯一必需的参数是输入文件，因为所有选项都设置为合理的默认值：

```
$ ./sampler.py -h
usage: sampler.py [-h] [-f format] [-p reads] [-m max] [-s seed] [-o DIR]
                  FILE [FILE ...]

Probabilistically subset FASTA files

positional arguments:
  FILE                  Input FASTA/Q file(s) 

optional arguments:
  -h, --help            show this help message and exit
  -f format, --format format
                        Input file format (default: fasta) 
  -p reads, --percent reads
                        Percent of reads (default: 0.1) 
  -m max, --max max     Maximum number of reads (default: 0) 
  -s seed, --seed seed  Random seed value (default: None) 
  -o DIR, --outdir DIR  Output directory (default: out) 
```

![1](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO1-1)

需要一个或多个`FASTA`或`FASTQ`文件。

![2](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO1-2)

输入文件的默认序列格式是`FASTA`。

![3](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO1-3)

默认情况下，程序将选取 10%的读段。

![4](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO1-4)

此选项将在达到给定的最大值时停止采样。

![5](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO1-5)

此选项设置随机种子以重现选择。

![6](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO1-6)

输出文件的默认目录是`out`。

与之前的程序一样，程序将拒绝无效或不可读的输入文件，并且随机种子参数必须是整数值。`-p|--percent`选项应为 0 到 1（不包括）之间的浮点数，程序将拒绝超出此范围的任何值。我手动验证此参数并使用`parser.error()`，如第 4 章和第 9 章所示：

```
$ ./sampler.py -p 3 tests/inputs/n1k.fa
usage: sampler.py [-h] [-f format] [-p reads] [-m max] [-s seed] [-o DIR]
                  FILE [FILE ...]
sampler.py: error: --percent "3.0" must be between 0 and 1
```

`-f|--format`选项仅接受`fasta`或`fastq`值，并默认为前者。我使用`argparse`的`choices`选项，如第 15 章和第 16 章所示，以自动拒绝不需要的值。例如，程序将拒绝`fastb`值：

```
$ ./sampler.py -f fastb tests/inputs/n1k.fa
usage: sampler.py [-h] [-f format] [-p reads] [-m max] [-s seed] [-o DIR]
                  FILE [FILE ...]
sampler.py: error: argument -f/--format: invalid choice:
'fastb' (choose from 'fasta', 'fastq')
```

最后，`-m|--max`选项默认为`0`，意味着程序将采样大约`--percent`的读段，没有上限。实际上，你可能有包含数千万条读段的输入文件，但你只想从每个文件中最多获取 100K 条。使用此选项可在达到所需数量时停止采样。例如，我可以使用`-m 30`在 30 条读段时停止采样：

```
$ ./sampler.py -m 30 -s 1 tests/inputs/n1k.fa
  1: n1k.fa
Wrote 30 sequences from 1 file to directory "out"
```

当你认为你理解了程序应该如何工作时，从你的版本重新开始：

```
$ new.py -fp 'Probabilistically subset FASTA files' sampler.py
Done, see new script "sampler.py".
```

# 定义参数

程序的参数包含许多不同的数据类型，我用以下类表示：

```
class Args(NamedTuple):
    """ Command-line arguments """
    files: List[TextIO] 
    file_format: str 
    percent: float 
    max_reads: int 
    seed: Optional[int] 
    outdir: str 
```

![1](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO2-1)

文件是打开的文件句柄列表。

![2](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO2-2)

输入文件格式是字符串。

![3](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO2-3)

读段的百分比是浮点值。




![4](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO2-4)

`最大读取数是一个整数。`

![5](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO2-5)

`随机种子值是一个可选的整数。`

![6](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO2-6)

`输出目录名称是一个字符串。`

以下是我使用 `argparse` 定义参数的方式：

```python
def get_args() -> Args:
    parser = argparse.ArgumentParser(
        description='Probabilistically subset FASTA files',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        metavar='FILE',
                        type=argparse.FileType('r'), 
                        nargs='+',
                        help='Input FASTA/Q file(s)')

    parser.add_argument('-f',
                        '--format',
                        help='Input file format',
                        metavar='format',
                        type=str,
                        choices=['fasta', 'fastq'], 
                        default='fasta')

    parser.add_argument('-p',
                        '--percent',
                        help='Percent of reads',
                        metavar='reads',
                        type=float, 
                        default=.1)

    parser.add_argument('-m',
                        '--max',
                        help='Maximum number of reads',
                        metavar='max',
                        type=int,
                        default=0) 

    parser.add_argument('-s',
                        '--seed',
                        help='Random seed value',
                        metavar='seed',
                        type=int,
                        default=None) 

    parser.add_argument('-o',
                        '--outdir',
                        help='Output directory',
                        metavar='DIR',
                        type=str,
                        default='out') 

    args = parser.parse_args()

    if not 0 < args.percent < 1: 
        parser.error(f'--percent "{args.percent}" must be between 0 and 1')

    if not os.path.isdir(args.outdir): 
        os.makedirs(args.outdir)

    return Args(files=args.file, 
                file_format=args.format,
                percent=args.percent,
                max_reads=args.max,
                seed=args.seed,
                outdir=args.outdir)
```

![1](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO3-1)

将文件输入定义为一个或多个可读的文本文件。

![2](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO3-2)

使用 `choices` 来限制文件格式，并默认为 `fasta`。

![3](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO3-3)

百分比参数是一个浮点数，默认值为 10%。

![4](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO3-4)

最大读取数应为一个整数，默认值为 `0`。

![5](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO3-5)

随机种子值是可选的，但如果存在，应为一个有效的整数。

![6](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO3-6)

输出目录是一个字符串，默认值为 `out`。

![7](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO3-7)

验证百分比是否在 0 和 1 之间。

![8](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO3-8)

如果输出目录不存在，则创建它。

![9](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO3-9)

返回 `Args` 对象。

请注意，虽然该程序可以接受 FASTA 和 FASTQ 输入，但它应该只写入 FASTA 格式的输出文件。

## 非确定性采样

由于序列没有固有的顺序，人们可能会倾向于按用户指定的数量取前几个序列。例如，我可以使用 `head` 从每个文件中选择一些行。只要这个数字是四的倍数，这对 FASTQ 文件是有效的，但对于大多数其他序列格式（如多行 FASTA 或 Swiss-Prot），这种方法可能会创建无效的文件。

我已经展示了几个从文件中读取和选择序列的程序，所以我可以重新利用其中一个来选择记录，直到达到所需数量。当我的老板第一次要求我编写这个程序时，我正是这样做的。然而，输出是不可用的，因为我没有意识到输入是一个同事创建的合成数据集，用于模拟*宏基因组*，即由未知生物组成的环境样本。输入文件是通过连接来自已知基因组的各种读取创建的，例如，前 10K 读取来自一种细菌，接下来的 10K 来自另一种细菌，接下来的 10K 来自代表性古菌，接下来的 10K 来自病毒，依此类推。只取前 *N* 条记录未能包含输入的多样性。这不仅是一个编写起来很无聊的程序，更糟糕的是，它总是生成相同的输出，因此无法用于生成不同的子样本。这是一个*确定性*程序的例子，因为对于相同的输入，输出总是相同的。

由于我需要找到一种随机选择一定百分比读取的方法，我的第一个想法是计算读取数，以便计算出例如 10% 是多少。为此，我将所有序列存储在一个列表中，使用 `len()` 来计算有多少个，然后随机选择这个范围内的 10% 的数字。虽然这种方法可能适用于非常小的输入文件，但我希望你能看出这在任何有意义的方式上都无法扩展。遇到包含数千万读取的输入文件并不少见。将所有这些数据保存在类似 Python 列表的结构中可能很容易需要比机器上可用的更多内存。

最终，我确定了一个解决方案，即一次读取一个序列，并随机决定是选择还是拒绝它。也就是说，对于每个序列，我从 0 到 1 的*连续均匀分布*中随机选择一个数字，这意味着该范围内的所有值被选中的可能性相等。如果该数字小于或等于给定的百分比，我就选择该读取。这种方法一次只在内存中保存一个序列记录，因此至少可以线性扩展，即 *O(n)*。

为了演示选择过程，我将导入 `random` 模块，并使用 `random.random()` 函数选择一个 0 到 1 之间的数字：

```python
>>> import random
>>> random.random()
0.465289867914331
```

你不太可能得到和我一样的数字。我们必须就一个种子达成一致，以产生相同的值。使用整数 `1`，你应该会得到这个数字：

```python
>>> random.seed(1)
>>> random.random()
0.13436424411240122
```

`random.random()` 函数使用均匀分布。`random` 模块也可以从其他分布中采样，例如正态分布或高斯分布。请查阅 `help(random)` 以了解这些其他函数及其使用方法。




当我遍历每个文件中的序列时，我使用这个函数来选择一个数字。如果这个数字小于或等于选定的百分比，我就想将该序列写入输出文件。也就是说，`random.random()`函数应该大约有 10%的时间产生一个小于或等于`.10`的数字。这样，我使用了一种*非确定性*的采样方法，因为每次运行程序时（假设我没有设置随机种子），被选中的读段都会不同。这使我能够从同一个输入文件生成许多不同的子样本，这对于生成技术重复进行分析可能很有用。

## 构建程序

你可能会觉得这个程序的复杂性有些令人不知所措，所以我将提供一个你可能觉得有用的伪代码：

```
设置随机种子
遍历每个输入文件
    将输出文件名设置为输出目录加上输入文件的基本名称
    打开输出文件句柄
    初始化一个计数器，记录已获取的记录数

    遍历输入文件的每条记录
        选择一个 0 到 1 之间的随机数
        如果这个数字小于或等于百分比
            以 FASTA 格式将序列写入输出文件句柄
            增加获取记录的计数器

        如果存在最大记录数且已获取的数量等于该值
            退出循环

    关闭输出文件句柄

打印从多少个文件中获取了多少条序列以及输出位置
```

我建议你在单个文件上运行`solution.py`程序，然后在多个文件上运行，并尝试逆向工程输出。持续运行测试套件以确保你的程序在正确的轨道上。

我希望你能看到这个程序在结构上与许多处理一定数量输入文件并创建一些输出的先前程序有多么相似。例如，在第 2 章中，你处理 DNA 序列文件以在输出目录中生成 RNA 序列文件。在第 15 章中，你处理序列文件以生成统计摘要表。在第 16 章中，你处理序列文件以选择匹配模式的记录，并将选定的序列写入输出文件。第 2 章和第 16 章的程序与你在这里需要做的最相似，所以我建议你借鉴那些解决方案。

# 解决方案

我想分享两个版本的解决方案。第一个版本旨在解决所描述的确切问题。第二个解决方案超出了原始要求，因为我想向你展示如何克服在处理大型生物信息学数据集时可能遇到的两个常见问题，即打开过多的文件句柄和读取压缩文件。

## 解决方案 1：读取常规文件

如果你处理的是有限数量的未压缩输入文件，以下解决方案是合适的：

```python
def main() -> None:
    args = get_args()
    random.seed(args.seed) 

    total_num = 0 
    for i, fh in enumerate(args.files, start=1): 
        basename = os.path.basename(fh.name)
        out_file = os.path.join(args.outdir, basename)
        print(f'{i:3}: {basename}') 

        out_fh = open(out_file, 'wt') 
        num_taken = 0 

        for rec in SeqIO.parse(fh, args.file_format): 
            if random.random() <= args.percent: 
                num_taken += 1
                SeqIO.write(rec, out_fh, 'fasta')

            if args.max_reads and num_taken == args.max_reads: 
                break

        out_fh.close() 
        total_num += num_taken

    num_files = len(args.files) 
    print(f'Wrote {total_num:,} sequence{"" if total_num == 1 else "s"} '
          f'from {num_files:,} file{"" if num_files == 1 else "s"} '
          f'to directory "{args.outdir}"')
```

![1](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-1)

设置随机种子（如果存在）。默认的`None`值将与不设置种子相同。

![2](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-2)

初始化一个变量来记录选定的序列总数。

![3](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-3)

遍历每个输入文件句柄。

![4](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-4)

通过将输出目录与文件的基本名称连接来构造输出文件名。

![5](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-5)

打开输出文件句柄以写入文本。

![6](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-6)

初始化一个变量来记录从此文件中获取的序列数量。

![7](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-7)

遍历输入文件中的每个序列记录。

![8](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-8)

如果记录被随机选中，则增加计数器并将序列写入输出文件。

![9](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-9)

如果定义了最大限制且选定的记录数等于该值，则退出内部`for`循环。

![10](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-10)

关闭输出文件句柄并增加已获取的总记录数。

![11](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO4-11)

记录处理的文件数并通知用户最终状态。

## 解决方案 2：读取大量压缩文件

原始问题不涉及读取压缩文件，但你经常会发现数据以这种方式存储，以节省传输数据的带宽和存储数据的磁盘空间。Python 可以直接读取使用`zip`和`gzip`等工具压缩的文件，因此无需在处理前解压缩输入文件。

此外，如果你正在处理数百到数千个输入文件，你会发现使用`type=argparse.FileType()`会导致你的程序失败，因为你可能会超过操作系统允许的最大打开文件数。在这种情况下，你应该将`Args.files`声明为`List[str]`，并像这样创建参数：

```python
parser.add_argument('file',
                    metavar='FILE',
                    type=str, 
                    nargs='+',
                    help='Input FASTA/Q file(s)')
```

![1](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO5-1)

将参数类型设置为一个或多个字符串值。

这意味着你必须自己验证输入文件，你可以在`get_args()`函数中执行此操作，如下所示：

```python
if bad_files := [file for file in args.file if not os.path.isfile(file)]: 
    parser.error(f'Invalid file: {", ".join(bad_files)}') 
```

![1](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO6-1)

找出所有不是有效文件的参数。

![2](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO6-2)

使用`parser.error()`报告错误的输入。

`main()`处理需要稍作更改，因为现在`args.files`将是一个字符串列表。你需要自己使用`open()`打开文件句柄，这是处理压缩文件所需的关键更改。我将使用一个简单的启发式方法，检查文件扩展名是否为`.gz`来确定文件是否被压缩，并将使用`gzip.open()`函数来打开它：




```python
def main() -> None:
    args = get_args()
    random.seed(args.seed)

    total_num = 0
    for i, file in enumerate(args.files, start=1): 
        basename = os.path.basename(file)
        out_file = os.path.join(args.outdir, basename)
        print(f'{i:3}: {basename}')

        ext = os.path.splitext(basename)[1] 
        fh = gzip.open(file, 'rt') if ext == '.gz' else open(file, 'rt') 
        out_fh = open(out_file, 'wt')
        num_taken = 0

        for rec in SeqIO.parse(fh, args.file_format):
            if random.random() <= args.percent:
                num_taken += 1
                SeqIO.write(rec, out_fh, 'fasta')

            if args.max_reads and num_taken == args.max_reads:
                break

        out_fh.close()
        total_num += num_taken

    num_files = len(args.files)
    print(f'Wrote {total_num:,} sequence{"" if total_num == 1 else "s"} '
          f'from {num_files:,} file{"" if num_files == 1 else "s"} '
          f'to directory "{args.outdir}".')
```

![1](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO7-1)

`args.files` 现在是一个字符串列表，而不是文件句柄。

![2](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO7-2)

获取文件扩展名。

![3](img/#ch18.html_co_fastx_sampler__randomly_subsampling_sequence_files_CO7-3)

如果文件扩展名是 `.gz`，则使用 `gzip.open()` 打开文件；否则，使用普通的 `open()` 函数。

最后，有时 `nargs='+'` 也会失效。在一个项目中，我不得不下载超过 350,000 个 XML 文件。将所有这些文件作为参数传递会导致命令行本身出现“参数列表过长”错误。我的解决方法是接受目录名作为参数：

```python
parser.add_argument('-d',
                    '--dir',
                    metavar='DIR',
                    type=str,
                    nargs='+',
                    help='Input directories of FASTA/Q file(s)')
```

然后我使用 Python 递归搜索目录中的文件。对于这段代码，我添加了 `from pathlib import Path`，以便可以使用 `Path.rglob()` 函数：

```python
files = []
for dirname in args.dir:
    if os.path.isdir(dirname):
        files.extend(list(Path(dirname).rglob('*')))

if not files:
    parser.error('Found no files')

return Args(files=files,
            file_format=args.format,
            percent=args.percent,
            max_reads=args.max,
            seed=args.seed,
            outdir=args.outdir)
```

程序可以像以前一样继续运行，因为 Python 在列表中存储几十万个项目没有问题。

# 进一步探索

这个程序总是产生 FASTA 输出。添加一个 `--outfmt` 输出格式选项，以便你可以指定输出格式。考虑检测输入文件格式，并以与你在第 16 章中相同的方式编写输出格式。务必添加适当的测试来验证你的程序是否正常工作。

# 复习

*   FASTA 文件中的 `>` 记录标记也是 `bash` 中的重定向运算符，因此必须注意在命令行上引用此值。

*   确定性方法对于给定的输入总是产生相同的输出。非确定性方法对于相同的输入会产生不同的输出。

*   `random` 模块具有从各种分布（如均匀分布和正态分布）中选择数字的函数。

# 第 19 章. Blastomatic：解析分隔文本文件

分隔文本文件是编码列数据的标准方式。你可能熟悉像 Microsoft Excel 或 Google Sheets 这样的电子表格，其中每个工作表可能包含一个数据集，列在顶部，记录向下排列。你可以将这些数据导出到文本文件，其中数据列是*分隔的*，即由一个字符分隔。通常分隔符是逗号，文件扩展名为 *.csv*。这种格式称为 *CSV*，即*逗号分隔值*。当分隔符是制表符时，扩展名可能是 *.tab*、*.txt* 或 *.tsv*（*制表符分隔值*）。文件的第一行通常包含列名。值得注意的是，BLAST（基本局部比对搜索工具，生物信息学中最流行的序列比较工具之一）的表格输出并非如此。在本章中，我将向你展示如何解析此输出，并使用 `csv` 和 `pandas` 模块将 BLAST 结果与来自另一个分隔文本文件的元数据合并。

在本练习中，你将学习：

*   如何使用 `csvkit` 和 `csvchk` 查看分隔文本文件

*   如何使用 `csv` 和 `pandas` 模块解析分隔文本文件

# BLAST 简介

BLAST 程序是生物信息学中用于确定序列相似性的最普遍的工具之一。在第 6 章中，我展示了两个序列之间的汉明距离是相似性的一种度量，并将其与比对的概念进行了比较。汉明距离从开头比较两个序列，而使用 BLAST 的比对从两个序列开始重叠的地方开始，并允许插入、删除和错配，以找到尽可能长的相似区域。

我将向你展示美国国家生物技术信息中心（NCBI）的 BLAST 网页界面，但如果你在本地安装了 BLAST，也可以使用 `blastn`。我将把来自[全球海洋采样考察（GOS）](https://oreil.ly/POkOV)的 100 个序列与 NCBI 上的序列数据库进行比较。GOS 是最早的宏基因组研究之一，可以追溯到 21 世纪初，当时 Craig Venter 博士资助了一项为期两年的考察，收集和分析来自全球的海洋样本。这是一个*宏基因组*项目，因为遗传物质直接取自环境样本。使用 BLAST 的目的是将未知的 GOS 序列与 NCBI 上的已知序列进行比较，以确定其可能的分类学分类。

我使用了第 18 章中的 FASTX 采样器，从 *tests/inputs/gos.fa* 中随机选择了 100 个输入序列：

```
$ ../15_seqmagique/seqmagique.py tests/inputs/gos.fa
name                   min_len    max_len    avg_len    num_seqs
tests/inputs/gos.fa        216       1212    1051.48         100
```

我使用 [NCBI BLAST 工具](https://oreil.ly/gXErw)将这些序列与 *nr/nt*（非冗余核苷酸）数据库进行比较，使用 `blastn` 程序比较核苷酸。结果页面允许我选择 100 个序列中每个序列的详细结果。如图 19-1 所示，第一个序列有四个*命中*或与已知序列匹配。第一个也是最佳的命中在 99% 的长度上与 [*Candidatus Pelagibacter*](https://oreil.ly/qywN2)（一种属于 SAR11 分支的海洋细菌）的基因组部分有约 93% 的相同性。鉴于 GOS 查询序列来自海洋，这似乎是一个可能的匹配。

![mpfb 1901](img/mpfb_1901.png)

###### 图 19-1. 第一个 GOS 序列在 nr/nt 中有四个可能的匹配

图 19-2 显示了查询序列与 *Candidatus Pelagibacter* 基因组某个区域的相似程度。注意比对如何允许序列之间的单核苷酸变异（SNV）以及由删除或插入引起的间隙。如果你想挑战自己，可以尝试编写一个序列比对器。你可以在图 19-2 中看到一个示例。

![mpfb 1902](img/mpfb_1902.png)

###### 图 19-2. 最佳 BLAST 命中的比对

尽管探索每个单独的命中很有趣，但我想下载所有命中的表格。有一个“全部下载”菜单，提供 11 种下载格式。我选择了“命中表（csv）”格式，并将这些数据拆分到 *tests/inputs* 目录中的 *hits1.csv* 和 *hits2.csv*：

```
$ wc -l tests/inputs/hits*.csv
     500 tests/inputs/hits1.csv
     255 tests/inputs/hits2.csv
     755 total
```




如果你用文本编辑器打开这些文件，会看到它们包含逗号分隔的值。你也可以用 Excel 等电子表格程序打开文件，以列格式查看数据，但你可能会注意到这些列没有命名。如果你在远程机器（如集群节点）上操作，很可能无法使用 Excel 这样的图形程序来检查结果。此外，Excel 限制在大约 100 万行和 16,000 列以内。在现实世界的生物信息学中，很容易超过这两个数值，因此我将向你展示一些可用于查看分隔文本文件的命令行工具。

# 使用 csvkit 和 csvchk

首先，我想介绍 `csvkit` 模块，它是一套用于转换和处理 CSV 的命令行工具。该仓库的 `requirements.txt` 文件将其列为依赖项，因此它可能已经安装。如果没有，你可以使用以下命令安装：

```
$ python3 -m pip install csvkit
```

这将安装几个有用的实用程序，我建议你阅读[文档](https://oreil.ly/QDAn2)以了解它们。我想重点介绍 `csvlook`，它“在控制台中将 CSV 文件渲染为 Markdown 兼容的固定宽度表格”。运行 `csvlook --help` 查看用法，并注意有一个 `-H|--no-header-row` 选项可用于查看没有标题行的文件。以下命令将显示 hits 表的前三行。根据屏幕大小，这可能难以阅读：

```
$ csvlook -H --max-rows 3 tests/inputs/hits1.csv
```

[`csvchk` 程序](https://oreil.ly/T2QSo)可以将这样的宽记录转置为垂直方向的高记录，列名在左侧而不是顶部。这也应该随其他模块依赖项一起安装，但如果需要，你可以使用 `pip` 安装：

```
$ python3 -m pip install csvchk
```

如果你阅读用法，会看到这个工具也有一个 `-N|--noheaders` 选项。使用 `csvchk` 检查同一个 hits 文件中的第一条记录：

```
$ csvchk -N tests/inputs/hits1.csv
// ****** Record 1 ****** //
Field1  : CAM_READ_0234442157
Field2  : CP031125.1
Field3  : 92.941
Field4  : 340
Field5  : 21
Field6  : 3
Field7  : 3
Field8  : 340
Field9  : 801595
Field10 : 801257
Field11 : 6.81e-135
Field12 : 492
```

你可以从 NCBI BLAST 下载的输出文件与 BLAST 程序的命令行版本输出格式相匹配，例如用于比较核苷酸的 `blastn`、用于比较蛋白质的 `blastp` 等。`blastn` 的帮助文档包含一个 `-outfmt` 选项，用于使用 0 到 18 之间的数字指定输出格式。前面的输出文件格式是“表格”选项 6：

```
 *** Formatting options
 -outfmt <String>
   alignment view options:
     0 = Pairwise,
     1 = Query-anchored showing identities,
     2 = Query-anchored no identities,
     3 = Flat query-anchored showing identities,
     4 = Flat query-anchored no identities,
     5 = BLAST XML,
     6 = Tabular,
     7 = Tabular with comment lines,
     8 = Seqalign (Text ASN.1),
     9 = Seqalign (Binary ASN.1),
    10 = Comma-separated values,
    11 = BLAST archive (ASN.1),
    12 = Seqalign (JSON),
    13 = Multiple-file BLAST JSON,
    14 = Multiple-file BLAST XML2,
    15 = Single-file BLAST JSON,
    16 = Single-file BLAST XML2,
    17 = Sequence Alignment/Map (SAM),
    18 = Organism Report
```

你可能会好奇为什么表格输出文件不包含列标题。如果你通读所有格式选项，可能会注意到输出格式 7 是“带注释行的表格”，你可能会问自己：这是否是包含列名的选项？亲爱的读者，你会非常失望地发现它并不包含。^(1) 选项 7 与 NCBI BLAST 页面上的“Hits table(text)”选项相同。下载并打开该文件，你会看到它包含关于搜索的元数据，这些元数据是以 `#` 字符开头的行中的非结构化文本。因为许多语言（包括 Python）使用这个字符作为注释字符来表示应忽略的行，所以通常说元数据被*注释掉了*，许多分隔文本解析器会跳过这些行。

那么列名是什么呢？我必须解析 `blastn` 用法的数百行，才能找到“选项 6、7、10 和 17 可以进一步配置”以包含 53 个可选字段中的任何一个。如果未指定字段，则默认字段如下：

*   `qseqid`：查询序列登录号/ID

*   `saccver`：目标序列登录号/ID

*   `pident`：相同匹配的百分比

*   `length`：比对长度

*   `mismatch`：错配数

*   `gapopen`：空位开放数

*   `qstart`：比对在查询中的起始位置

*   `qend`：比对在查询中的结束位置

*   `sstart`：比对在目标中的起始位置

*   `send`：比对在目标中的结束位置

*   `evalue`：期望值

*   `bitscore`：比特分数

如果你再次查看 `csvchk` 的用法，会发现有一个选项可以为记录指定 `-f|--fieldnames`。以下是我如何查看 hits 文件中的第一条记录并指定列名：

```
$ csvchk -f 'qseqid,sseqid,pident,length,mismatch,gapopen,qstart,qend,\
  sstart,send,evalue,bitscore' tests/inputs/hits1.csv
// ****** Record 1 ****** //
qseqid   : CAM_READ_0234442157
sseqid   : CP031125.1
pident   : 92.941
length   : 340
mismatch : 21
gapopen  : 3
qstart   : 3
qend     : 340
sstart   : 801595
send     : 801257
evalue   : 6.81e-135
bitscore : 492
```

这是一个更有用的输出。如果你喜欢这个命令，可以在 `bash` 中创建一个名为 `blstchk` 的别名，如下所示：

```
alias blstchk='csvchk -f "qseqid,sseqid,pident,length,mismatch,gapopen,\
    qstart,qend,sstart,send,evalue,bitscore"'
```

大多数 shell 允许你在每次启动新 shell 时读取的文件中定义这样的别名。在 `bash` 中，你可以将此行添加到 `$HOME` 目录中的文件，如 `.bash_profile`、`.bashrc` 或 `.profile`。其他 shell 有类似的属性。别名是为常用命令创建全局快捷方式的便捷方法。如果你希望在特定项目或目录中创建命令快捷方式，可以考虑在 `Makefile` 中使用目标。

以下是我如何使用 `blstchk` 命令：

```
$ blstchk tests/inputs/hits1.csv
// ****** Record 1 ****** //
qseqid   : CAM_READ_0234442157
sseqid   : CP031125.1
pident   : 92.941
length   : 340
mismatch : 21
gapopen  : 3
qstart   : 3
qend     : 340
sstart   : 801595
send     : 801257
evalue   : 6.81e-135
bitscore : 492
```

本章程序的目标是将 BLAST 命中结果与文件 `tests/inputs/meta.csv` 中找到的 GOS 序列的深度和位置关联起来。我将使用 `csvchk` 的 `-g|--grep` 选项来查找前面的查询序列 `CAM_READ_0234442157`：

```
$ csvchk -g CAM_READ_0234442157 tests/inputs/meta.csv
// ****** Record 1 ****** //
seq_id     : CAM_READ_0234442157
sample_acc : CAM_SMPL_GS112
date       : 8/8/05
depth      : 4573
salinity   : 32.5
temp       : 26.6
lat_lon    : -8.50525,80.375583
```

BLAST 结果可以与元数据连接，其中前者的 `qseqid` 等于后者的 `seq_id`。有一个名为 `join` 的命令行工具可以做到这一点。输入必须都已排序，我将使用 `-t` 选项来表示逗号是字段分隔符。默认情况下，`join` 假设每个文件的第一列是公共值，这里确实如此。输出是两个文件字段的逗号分隔联合：



```
$ cd tests/inputs/
$ join -t , <(sort hits1.csv) <(sort meta.csv) | csvchk -s "," -N - 
// ****** Record 1 ****** //
Field1  : CAM_READ_0234442157
Field2  : CP046232.1
Field3  : 83.810
Field4  : 105
Field5  : 12
Field6  : 5
Field7  : 239
Field8  : 340
Field9  : 212245
Field10 : 212143
Field11 : 2.24e-15
Field12 : 95.3
Field13 : CAM_SMPL_GS112
Field14 : 8/8/05
Field15 : 4573
Field16 : 32.5
Field17 : 26.6
Field18 : -8.50525,80.375583
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO1-1)

`join` 的两个位置参数使用了 shell 重定向 `<` 来读取两个输入文件排序后的结果。`join` 的输出通过管道传递给 `csvchk`。

虽然了解如何使用 `join` 很好，但这个输出并不是特别有用，因为它没有列标题。（另外，重点是要学习如何在 Python 中完成这个任务。）你会如何为这些信息添加标题呢？你会在 `bash` 脚本或 *Makefile* 目标中拼凑一些 shell 命令，还是会编写一个 Python 程序？让我们继续前进，好吗？接下来，我将向你展示这个程序应该如何工作以及它将创建的输出。

#### 入门

本练习的所有代码和测试都可以在仓库的 *19_blastomatic* 目录中找到。切换到此目录，并将第二个解决方案复制为程序 `blastomatic.py`：

```
$ cd 19_blastomatic/
$ cp solution2_dict_writer.py blastomatic.py
```

该程序将接受 BLAST 比对结果和元数据文件，并生成一个输出文件，显示序列 ID、一致性百分比、深度以及样本的纬度和经度。可选地，输出可以根据一致性百分比进行过滤。向程序请求帮助以查看选项：

```
$ ./blastomatic.py -h
usage: blastomatic.py [-h] -b FILE -a FILE [-o FILE] [-d DELIM] [-p PCTID]

Annotate BLAST output

optional arguments:
  -h, --help            show this help message and exit
  -b FILE, --blasthits FILE
                        BLAST -outfmt 6 (default: None) 
  -a FILE, --annotations FILE
                        Annotations file (default: None) 
  -o FILE, --outfile FILE
                        Output file (default: out.csv) 
  -d DELIM, --delimiter DELIM
                        Output field delimiter (default: ) 
  -p PCTID, --pctid PCTID
                        Minimum percent identity (default: 0.0) 
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO2-1)

来自 BLAST 搜索的 `-outfmt 6` 格式的表格输出文件。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO2-2)

包含序列元数据的注释文件。

![3](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO2-3)

输出文件的名称，默认为 *out.csv*。

![4](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO2-4)

输出文件的分隔符，默认根据输出文件扩展名进行猜测。

![5](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO2-5)

最小一致性百分比，默认为 `0`。

如果我使用第一个 hits 文件运行程序，它将向输出文件 *out.csv* 写入 500 条序列：

```
$ ./blastomatic.py -b tests/inputs/hits1.csv -a tests/inputs/meta.csv
Exported 500 to "out.csv".
```

我可以使用 `csvlook` 的 `--max-rows` 选项来查看表格的前两行：

```
$ csvlook --max-rows 2 out.csv
| qseqid              | pident | depth | lat_lon            |
| ------------------- | ------ | ----- | ------------------ |
| CAM_READ_0234442157 | 92.941 | 4,573 | -8.50525,80.375583 |
| CAM_READ_0234442157 | 85.000 | 4,573 | -8.50525,80.375583 |
| ...                 |    ... |   ... | ...                |
```

或者我可以使用 `csvchk` 的 `-l|--limit` 选项做同样的事情：

```
$ csvchk --limit 2 out.csv
// ****** Record 1 ****** //
qseqid  : CAM_READ_0234442157
pident  : 92.941
depth   : 4573
lat_lon : -8.50525,80.375583
// ****** Record 2 ****** //
qseqid  : CAM_READ_0234442157
pident  : 85.000
depth   : 4573
lat_lon : -8.50525,80.375583
```

如果我只想导出一致性百分比大于或等于 90% 的 hits，我可以使用 `-p|--pctid` 选项，发现只找到了 190 条记录：

```
$ ./blastomatic.py -b tests/inputs/hits1.csv -a tests/inputs/meta.csv -p 90
Exported 190 to "out.csv".
```

我可以查看文件，看看它似乎选择了正确的数据：

```
$ csvlook --max-rows 4 out.csv
| qseqid                  | pident | depth | lat_lon              |
| ----------------------- | ------ | ----- | -------------------- |
| CAM_READ_0234442157     | 92.941 | 4,573 | -8.50525,80.375583   |
| JCVI_READ_1091145027519 | 97.368 |     2 | 44.137222,-63.644444 |
| JCVI_READ_1091145742680 | 98.714 |    64 | 44.690277,-63.637222 |
| JCVI_READ_1091145742680 | 91.869 |    64 | 44.690277,-63.637222 |
| ...                     |    ... |   ... | ...                  |
```

`blastomatic.py` 程序默认将输出写入逗号分隔的文件 *out.csv*。你可以使用 `-d|--delimiter` 选项指定不同的分隔符，并使用 `-o|--outfile` 选项指定不同的文件。请注意，如果未指定分隔符，将根据输出文件名的扩展名进行猜测。扩展名 *.csv* 将被视为逗号，否则将使用制表符。

运行 `make test` 查看完整的测试套件。当你认为你理解了程序应该如何工作时，重新开始：

```
$ new.py -fp 'Annotate BLAST output' blastomatic.py
Done, see new script "blastomatic.py".
```

# 定义参数

这是我用来定义参数的类：

```
class Args(NamedTuple):
    """ Command-line arguments """
    hits: TextIO 
    annotations: TextIO 
    outfile: TextIO 
    delimiter: str 
    pctid: float 
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO3-1)

BLAST hits 文件将是一个打开的文件句柄。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO3-2)

元数据文件将是一个打开的文件句柄。

![3](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO3-3)

输出文件将是一个打开的文件句柄。

![4](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO3-4)

输出文件分隔符将是一个字符串。

![5](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO3-5)

一致性百分比将是一个浮点数。

以下是我如何解析和验证参数：



# 解析带分隔符的文本文件

## 使用 `csv` 模块解析带分隔符的文本文件

Python 有一个 `csv` 模块，可以轻松处理带分隔符的文本文件，但我想先向你展示它具体做了什么，这样你就能体会到它节省了多少工作。首先，我将打开元数据文件并从第一行读取标题。我可以调用文件句柄的 `fh.readline()` 方法来读取一行文本。这行文本仍然包含换行符，所以我调用 `str.rstrip()` 来删除字符串右侧的任何空白。最后，我调用 `str.split(',')` 来在分隔逗号处拆分该行：

```
>>> fh = open('tests/inputs/meta.csv')
>>> headers = fh.readline().rstrip().split(',')
>>> headers
['seq_id', 'sample_acc', 'date', 'depth', 'salinity', 'temp', 'lat_lon']
```

到目前为止，一切顺利。我将尝试解析下一行数据：

```
>>> line = fh.readline()
>>> data = line.split(',')
>>> data
['JCVI_READ_1092301105055', 'JCVI_SMPL_1103283000037', '2/11/04', '1.6', '',
 '25.4', '"-0.5938889', '-91.06944"']
```

你能看出问题吗？我将 `lat_lon` 字段（其中包含一个逗号）拆分成了两个值，导致我得到了八个值，而只有七个字段：

```
>>> len(headers), len(data)
(7, 8)
```

使用 `str.split()` 将不起作用，因为它没有考虑分隔符是字段值一部分的情况。也就是说，当字段分隔符被引号括起来时，它就不是字段分隔符了。请注意，`lat_lon` 的值是正确引用的：

```
>>> line[50:]
'11/04,1.6,,25.4,"-0.5938889,-91.06944"\n\'
```

一种正确解析此行的方法是使用 `pyparsing` 模块：

```
>>> import pyparsing as pp
>>> data = pp.commaSeparatedList.parseString(line).asList()
>>> data
['JCVI_READ_1092301105055', 'JCVI_SMPL_1103283000037', '2/11/04', '1.6',
 '', '25.4', '"-0.5938889,-91.06944"']
```

这很接近，但 `lat_lon` 字段仍然带有引号。我可以使用正则表达式来删除它们：

```
>>> import re
>>> data = list(map(lambda s: re.sub(r'^"|"$', '', s), data)) 
>>> data
['JCVI_READ_1092301105055', 'JCVI_SMPL_1103283000037', '2/11/04', '1.6', '',
 '25.4', '-0.5938889,-91.06944']
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO5-1)

这个正则表达式将锚定在字符串开头或结尾的引号替换为空字符串。

现在我有了 `headers` 列表和给定记录的 `data` 列表，我可以通过将它们组合在一起来创建一个字典。我在第 6 章和第 13 章中使用过 `zip()` 函数将两个列表连接成一个元组列表。因为 `zip()` 是一个惰性函数，我必须在 REPL 中使用 `list()` 函数来强制求值：

```
>>> from pprint import pprint
>>> pprint(list(zip(headers, data)))
[('seq_id', 'JCVI_READ_1092301105055'),
 ('sample_acc', 'JCVI_SMPL_1103283000037'),
 ('date', '2/11/04'),
 ('depth', '1.6'),
 ('salinity', ''),
 ('temp', '25.4'),
 ('lat_lon', '-0.5938889,-91.06944')]
```

我可以将 `list()` 函数改为 `dict()` 来将其转换为字典：

```
>>> pprint(dict(zip(headers, data)))
{'date': '2/11/04',
 'depth': '1.6',
 'lat_lon': '-0.5938889,-91.06944',
 'salinity': '',
 'sample_acc': 'JCVI_SMPL_1103283000037',
 'seq_id': 'JCVI_READ_1092301105055',
 'temp': '25.4'}
```

我可以遍历文件的每一行，并通过将标题和数据组合在一起来创建记录字典。这可以正常工作，但所有这些工作已经在 `csv` 模块中为我完成了。以下是我如何使用 `csv.DictReader()` 将同一个文件解析为字典列表。默认情况下，它将使用逗号作为分隔符：



```
>>> import csv
>>> reader = csv.DictReader(open('tests/inputs/meta.csv'))
>>> for rec in reader:
...     pprint(rec)
...     break
...
{'date': '2/11/04',
 'depth': '1.6',
 'lat_lon': '-0.5938889,-91.06944',
 'salinity': '',
 'sample_acc': 'JCVI_SMPL_1103283000037',
 'seq_id': 'JCVI_READ_1092301105055',
 'temp': '25.4'}
```

这样就简单多了。下面我将展示如何利用这个方法，创建一个以序列 ID 为键的注释字典。为此，请确保添加 `from pprint import pprint`：

```python
def main():
    args = get_args()
    annots_reader = csv.DictReader(args.annotations, delimiter=',') 
    annots = {row['seq_id']: row for row in annots_reader} 
    pprint(annots)
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO6-1)

使用 `csv.DictReader()` 来解析注释文件句柄中的 CSV 数据。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO6-2)

使用字典推导式，以每条记录的 `seq_id` 字段为键创建一个字典。

使用输入文件运行此程序，看看你是否得到了一个看起来合理的数据结构。这里我将 `STDOUT` 重定向到一个名为 *out* 的文件，并使用 `head` 命令来检查它：

```bash
$ ./blastomatic.py -a tests/inputs/meta.csv -b tests/inputs/hits1.csv > out
$ head out
{'CAM_READ_0231669837': {'date': '8/4/05',
                         'depth': '7',
                         'lat_lon': '-12.092617,96.881733',
                         'salinity': '32.4',
                         'sample_acc': 'CAM_SMPL_GS108',
                         'seq_id': 'CAM_READ_0231669837',
                         'temp': '25.8'},
 'CAM_READ_0231670003': {'date': '8/4/05',
                         'depth': '7',
                         'lat_lon': '-12.092617,96.881733',
```

在继续读取 BLAST 命中结果之前，我想先打开输出文件句柄。输出文件的格式应该是另一个分隔符文本文件。默认情况下它是一个 CSV 文件，但用户可以选择其他格式，比如制表符分隔符。文件的第一行应该是表头，所以我将立即写入它们：

```python
def main():
    args = get_args()
    annots_reader = csv.DictReader(args.annotations, delimiter=',')
    annots = {row['seq_id']: row for row in annots_reader}

    headers = ['qseqid', 'pident', 'depth', 'lat_lon'] 
    args.outfile.write(args.delimiter.join(headers) + '\n') 
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO7-1)

这些是输出文件的列名。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO7-2)

`args.outfile` 是一个为写入文本而打开的文件句柄。将表头用 `args.delimiter` 字符串连接起来写入。务必添加换行符。

或者，你也可以使用带 `file` 参数的 `print()` 函数：

```python
print(args.delimiter.join(headers), file=args.outfile)
```

接下来，我将遍历 BLAST 命中结果。由于文件的第一行缺少列名，因此需要向 `csv.DictReader()` 提供 `fieldnames` 参数：

```python
def main():
    args = get_args()
    annots_reader = csv.DictReader(args.annotations, delimiter=',')
    annots = {row['seq_id']: row for row in annots_reader}

    headers = ['qseqid', 'pident', 'depth', 'lat_lon']
    args.outfile.write(args.delimiter.join(headers) + '\n')

    hits = csv.DictReader(args.hits, 
                          delimiter=',',
                          fieldnames=[
                              'qseqid', 'sseqid', 'pident', 'length',
                              'mismatch', 'gapopen', 'qstart', 'qend',
                              'sstart', 'send', 'evalue', 'bitscore'
                          ])

    for hit in hits: 
        if float(hit.get('pident', -1)) < args.pctid: 
            continue
        print(hit.get('qseqid')) 
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO8-1)

解析 BLAST CSV 文件。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO8-2)

遍历每个 BLAST 命中结果。

![3](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO8-3)

跳过那些百分比 ID 低于最小值的命中结果。使用 `float()` 函数将文本转换为浮点值。

![4](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO8-4)

打印查询序列 ID。

使用最小百分比 ID 为 90 的此版本程序运行，并验证你从第一个文件中得到 190 个命中结果：

```bash
$ ./blastomatic.py -a tests/inputs/meta.csv -b tests/inputs/hits1.csv -p 90 \
    | wc -l
     190
```

如果 BLAST 命中结果的 `qseqid` 值在元数据文件中作为 `seq_id` 被找到，那么就将序列 ID、BLAST 命中结果中的百分比 ID，以及元数据文件中的深度和经纬度值打印到输出文件。这应该足以让你开始编写这个程序了。请务必运行测试以验证你的程序是否正确。

## 使用 pandas 模块解析分隔符文本文件

pandas 模块提供了另一种读取分隔符文件的有效方法。这个模块与 NumPy 一起，是数据科学中使用的基础 Python 库之一。我将使用 `pd.read_csv()` 函数，如果你熟悉 R 编程语言，它与 R 中的 `read_csv()` 函数非常相似。请注意，该函数可以读取任何你使用 `sep` 字段分隔符指定的分隔符分隔的文本，但默认是逗号。

通常分隔符是单个字符，但也可以使用字符串来分割文本。如果你这样做，你可能会遇到警告“ParserWarning: Falling back to the *python* engine because the *c* engine does not support regex separators (separators > 1 char and different from *\s+* are interpreted as regex); you can avoid this warning by specifying engine=*python*。”

通常使用别名 `pd` 导入 pandas：

```python
>>> import pandas as pd
>>> meta = pd.read_csv('tests/inputs/meta.csv')
```

pandas 的很多思想都源于 R。一个 pandas 数据框是一个二维对象，它将元数据文件的所有列和行保存在一个对象中，就像 R 中的数据框一样。也就是说，前面例子中的 `reader` 是一个用于顺序检索每条记录的接口，而 pandas 数据框是文件中所有数据的完整表示。因此，数据框的大小将受限于你计算机上的内存量。正如我警告过不要使用 `fh.read()` 将整个文件读入内存一样，你必须谨慎选择哪些文件可以实际使用 pandas 读取。如果你必须处理千兆字节大小文件中的数百万行分隔符文本，我建议使用 `cvs.DictReader()` 一次处理一条记录。

如果你在 REPL 中评估 `meta` 对象，将显示表格的样本。你可以看到 pandas 使用了文件的第一行作为列标题。如省略号所示，由于屏幕宽度限制，一些列已被省略：

```python
>>> meta
                     seq_id  ...                lat_lon
0   JCVI_READ_1092301105055  ...   -0.5938889,-91.06944
1   JCVI_READ_1092351051817  ...   -0.5938889,-91.06944
2   JCVI_READ_1092301096881  ...   -0.5938889,-91.06944
3   JCVI_READ_1093017101914  ...   -0.5938889,-91.06944
4   JCVI_READ_1092342065252  ...     9.164444,-79.83611
..                      ...  ...                    ...
95  JCVI_READ_1091145742670  ...   44.690277,-63.637222
96  JCVI_READ_1091145742680  ...   44.690277,-63.637222
97  JCVI_READ_1091150268218  ...   44.690277,-63.637222
98  JCVI_READ_1095964929867  ...  -1.9738889,-95.014725
99  JCVI_READ_1095994150021  ...  -1.9738889,-95.014725

[100 rows x 7 columns]
```



要查找数据框中的行数和列数，请检查 `meta.shape` 属性。请注意，此处不需要加括号，因为它不是方法调用。此数据框有 100 行和 7 列：

```
>>> meta.shape
(100, 7)
```

我可以检查 `meta.columns` 属性来获取列名：

```
>>> meta.columns
Index(['seq_id', 'sample_acc', 'date', 'depth', 'salinity', 'temp', 'lat_lon'],
dtype='object')
```

数据框的一个优点是，你可以使用类似访问字典字段的语法来查询某一列的所有值。这里我将选择盐度值，并注意 pandas 已将值从文本转换为浮点数，缺失值用 `NaN`（非数字）表示：

```
>>> meta['salinity']
0      NaN
1      NaN
2      NaN
3      NaN
4      0.1
      ...
95    30.2
96    30.2
97    30.2
98     NaN
99     NaN
Name: salinity, Length: 100, dtype: float64
```

我可以使用与 R 中几乎相同的语法来查找盐度大于 50 的行。这将返回一个基于谓词 *盐度大于 50* 的布尔值数组：

```
>>> meta['salinity'] > 50
0     False
1     False
2     False
3     False
4     False
      ...
95    False
96    False
97    False
98    False
99    False
Name: salinity, Length: 100, dtype: bool
```

我可以将这些布尔值用作掩码，仅选择条件为 `True` 的行：

```
>>> meta[meta['salinity'] > 50]
                     seq_id  ...               lat_lon
23  JCVI_READ_1092351234516  ...  -1.2283334,-90.42917
24  JCVI_READ_1092402566200  ...  -1.2283334,-90.42917
25  JCVI_READ_1092402515846  ...  -1.2283334,-90.42917

[3 rows x 7 columns]
```

结果是一个新的数据框，因此我可以查看找到的盐度值：

```
>>> meta[meta['salinity'] > 50]['salinity']
23    63.4
24    63.4
25    63.4
Name: salinity, dtype: float64
```

如果你使用 pandas 读取 BLAST 命中文件，你需要像上一个示例中那样提供列名：

```
>>> cols = ['qseqid', 'sseqid', 'pident', 'length', 'mismatch', 'gapopen',
'qstart', 'qend', 'sstart', 'send', 'evalue', 'bitscore']
>>> hits = pd.read_csv('tests/inputs/hits1.csv', names=cols)
>>> hits
                      qseqid      sseqid  ...         evalue  bitscore
0        CAM_READ_0234442157  CP031125.1  ...  6.810000e-135     492.0
1        CAM_READ_0234442157  LT840186.1  ...   7.260000e-90     342.0
2        CAM_READ_0234442157  CP048747.1  ...   6.240000e-16      97.1
3        CAM_READ_0234442157  CP046232.1  ...   2.240000e-15      95.3
4    JCVI_READ_1095946186912  CP038852.1  ...   0.000000e+00    1158.0
..                       ...         ...  ...            ...       ...
495  JCVI_READ_1095403503430  EU805356.1  ...   0.000000e+00    1834.0
496  JCVI_READ_1095403503430  EU804987.1  ...   0.000000e+00    1834.0
497  JCVI_READ_1095403503430  EU804799.1  ...   0.000000e+00    1834.0
498  JCVI_READ_1095403503430  EU804695.1  ...   0.000000e+00    1834.0
499  JCVI_READ_1095403503430  EU804645.1  ...   0.000000e+00    1834.0

[500 rows x 12 columns]
```

此程序的一个要素是仅选择那些百分比 ID 大于或等于某个最小值的命中。pandas 会自动将 `pident` 列转换为浮点值。这里我将选择那些百分比 ID 大于或等于 `90` 的命中：

```
>>> wanted = hits[hits['pident'] >= 90]
>>> wanted
                      qseqid      sseqid  ...         evalue  bitscore
0        CAM_READ_0234442157  CP031125.1  ...  6.810000e-135     492.0
12   JCVI_READ_1091145027519  CP058306.1  ...   6.240000e-06      65.8
13   JCVI_READ_1091145742680  CP000084.1  ...   0.000000e+00    1925.0
14   JCVI_READ_1091145742680  CP038852.1  ...   0.000000e+00    1487.0
111  JCVI_READ_1091145742680  CP022043.2  ...   1.320000e-07      71.3
..                       ...         ...  ...            ...       ...
495  JCVI_READ_1095403503430  EU805356.1  ...   0.000000e+00    1834.0
496  JCVI_READ_1095403503430  EU804987.1  ...   0.000000e+00    1834.0
497  JCVI_READ_1095403503430  EU804799.1  ...   0.000000e+00    1834.0
498  JCVI_READ_1095403503430  EU804695.1  ...   0.000000e+00    1834.0
499  JCVI_READ_1095403503430  EU804645.1  ...   0.000000e+00    1834.0

[190 rows x 12 columns]
```

要遍历数据框中的行，请使用 `wanted.iterrows()` 方法。请注意，这类似于 `enumerate()` 函数，因为它返回一个包含行索引和行值的元组：

```
>>> for i, hit in wanted.iterrows():
...     print(hit)
...     break
...
qseqid      CAM_READ_0234442157
sseqid               CP031125.1
pident                   92.941
length                      340
mismatch                     21
gapopen                       3
qstart                        3
qend                        340
sstart                   801595
send                     801257
evalue                    0.000
bitscore                492.000
Name: 0, dtype: object
```

要打印数据框中记录的单个字段，你可以像处理字典一样处理记录，使用方括号进行字段访问，或者使用熟悉的 `dict.get()` 方法。与字典一样，第一种方法在字段名拼写错误时会引发异常，而第二种方法则会静默返回 `None`：

```
>>> for i, hit in wanted.iterrows():
...     print(hit['qseqid'], hit.get('pident'), hit.get('nope'))
...     break
...
CAM_READ_0234442157 92.941 None
```

与上一个示例一样，我建议你先读取元数据，然后遍历 BLAST 命中。你可以通过搜索 `seq_id` 字段从 `meta` 数据框中查找元数据。元数据文件中的序列 ID 是唯一的，因此你最多应该只找到一个：

```
>>> seqs = meta[meta['seq_id'] == 'CAM_READ_0234442157']
>>> seqs
                 seq_id      sample_acc  ...  temp             lat_lon
91  CAM_READ_0234442157  CAM_SMPL_GS112  ...  26.6  -8.50525,80.375583

[1 rows x 7 columns]
```

你可以遍历匹配项，或者使用 `iloc` 访问器获取第一条（第零条）记录：

```
>>> seqs.iloc[0]
seq_id        CAM_READ_0234442157
sample_acc         CAM_SMPL_GS112
date                       8/8/05
depth                      4573.0
salinity                     32.5
temp                         26.6
lat_lon        -8.50525,80.375583
Name: 91, dtype: object
```

如果你没有找到任何匹配项，你将得到一个空数据框：

```
>>> seqs = meta[meta['seq_id'] == 'X']
>>> seqs
Empty DataFrame
Columns: [seq_id, sample_acc, date, depth, salinity, temp, lat_lon]
Index: []
```

你可以检查 `seqs.empty` 属性来查看它是否为空：

```
>>> seqs.empty
True
```

或者检查 `seqs.shape` 的行值：

```
>>> seqs.shape[0]
0
```

数据框也可以使用 `to_csv()` 方法将其值写入文件。与 `read_csv()` 一样，你可以指定任何 `sep` 字段分隔符，默认是逗号。请注意，默认情况下 pandas 会将行索引作为输出文件的第一个字段。我通常使用 `index=False` 来省略此项。例如，我将使用一行代码将盐度大于 50 的元数据记录保存到 *salty.csv* 文件：

```
>>> meta[meta['salinity'] > 50].to_csv('salty.csv', index=False)
```

我可以使用 `csvchk` 或 `csvlook` 来验证数据是否已写入：

```
$ csvchk salty.csv
// ****** Record 1 ****** //
seq_id     : JCVI_READ_1092351234516
sample_acc : JCVI_SMPL_1103283000038
date       : 2/19/04
depth      : 0.2
salinity   : 63.4
temp       : 37.6
lat_lon    : -1.2283334,-90.42917
```



对 pandas 的全面回顾远超本书范围，但以上内容应足以让你找到解决方案。若想深入学习，我推荐 Wes McKinney 所著的 [*Python for Data Analysis*](https://oreil.ly/kAtUU)（O'Reilly, 2017）以及 Jake VanderPlas 所著的 [*Python Data Science Handbook*](https://oreil.ly/1V94U)（O'Reilly, 2016）。

# 解决方案

我提供了四种解决方案：两种使用 `csv` 模块，两种使用 pandas。所有方案都使用相同的 `guess_delimiter()` 函数，其代码如下：

```python
def guess_delimiter(filename: str) -> str:
    """ Guess the field separator from the file extension """

    ext = os.path.splitext(filename)[1] 
    return ',' if ext == '.csv' else '\t' 
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO9-1)

从 `os.path.splitext()` 获取文件扩展名。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO9-2)

如果文件扩展名是 *.csv*，则返回逗号，否则返回制表符。

## 解决方案 1：使用字典手动连接表格

此版本严格遵循本章前面的所有建议：

```python
def main():
    args = get_args()
    annots_reader = csv.DictReader(args.annotations, delimiter=',') 
    annots = {row['seq_id']: row for row in annots_reader} 

    headers = ['qseqid', 'pident', 'depth', 'lat_lon'] 
    args.outfile.write(args.delimiter.join(headers) + '\n') 

    hits = csv.DictReader(args.hits, 
                          delimiter=',',
                          fieldnames=[
                              'qseqid', 'sseqid', 'pident', 'length',
                              'mismatch', 'gapopen', 'qstart', 'qend',
                              'sstart', 'send', 'evalue', 'bitscore'
                          ])

    num_written = 0 
    for hit in hits: 
        if float(hit.get('pident', -1)) < args.pctid: 
            continue

        if seq_id := hit.get('qseqid'): 
            if seq := annots.get(seq_id): 
                num_written += 1 
                args.outfile.write(
                    args.delimiter.join( 
                        map(lambda s: f'"{s}"', [
                            seq_id,
                            hit.get('pident'),
                            seq.get('depth'),
                            seq.get('lat_lon')
                        ])) + '\n')

    args.outfile.close() 
    print(f'Exported {num_written:,} to "{args.outfile.name}".') 
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-1)

为注释文件创建解析器。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-2)

将所有注释读入一个以序列 ID 为键的字典。

![3](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-3)

定义输出文件的表头。

![4](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-4)

将表头写入输出文件。

![5](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-5)

为 BLAST 命中结果创建解析器。

![6](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-6)

初始化一个计数器，用于记录已写入的记录数。

![7](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-7)

遍历 BLAST 命中结果。

![8](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-8)

跳过百分比 ID 低于最小值的记录。

![9](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-9)

尝试获取 BLAST 查询序列 ID。

![10](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-10)

尝试在注释中查找此序列 ID。

![11](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-11)

如果找到，则增加计数器并写入输出值。

![12](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-12)

为所有字段加引号，以确保分隔符受到保护。

![13](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-13)

关闭输出文件。

![14](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO10-14)

向用户打印最终状态。`num_written` 格式中的逗号会为数字添加千位分隔符。

## 解决方案 2：使用 csv.DictWriter() 写入输出文件

下一个解决方案与第一个的不同之处仅在于我使用 `csv.DictWriter()` 来写入输出文件。我通常更喜欢使用这种方法，因为它会处理，例如，正确引用包含字段分隔符的字段：

```python
def main():
    args = get_args()
    annots_reader = csv.DictReader(args.annotations, delimiter=',')
    annots = {row['seq_id']: row for row in annots_reader}

    writer = csv.DictWriter( 
        args.outfile,
        fieldnames=['qseqid', 'pident', 'depth', 'lat_lon'],
        delimiter=args.delimiter)
    writer.writeheader() 

    hits = csv.DictReader(args.hits,
                          delimiter=',',
                          fieldnames=[
                              'qseqid', 'sseqid', 'pident', 'length',
                              'mismatch', 'gapopen', 'qstart', 'qend',
                              'sstart', 'send', 'evalue', 'bitscore'
                          ])

    num_written = 0
    for hit in hits:
        if float(hit.get('pident', -1)) < args.pctid:
            continue

        if seq_id := hit.get('qseqid'):
            if seq := annots.get(seq_id):
                num_written += 1
                writer.writerow({ 
                    'qseqid': seq_id,
                    'pident': hit.get('pident'),
                    'depth': seq.get('depth'),
                    'lat_lon': seq.get('lat_lon'),
                })

    print(f'Exported {num_written:,} to "{args.outfile.name}".') 
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO11-1)

创建一个写入器对象，用于创建分隔文本输出文件。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO11-2)

将表头行写入输出文件。

![3](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO11-3)

写入一行数据，传入一个字典，其键与为写入器定义的 `fieldnames` 相同。

![4](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO11-4)

格式化指令 `{:,}` 会使数字以千位分隔符的形式打印。

## 解决方案 3：使用 pandas 读写文件

pandas 版本在某些方面更简单，在其他方面则更复杂。我选择将所有输出记录存储在一个 Python 列表中，并从中实例化一个新的数据框来写入输出文件：

```python
def main():
    args = get_args()
    annots = pd.read_csv(args.annotations, sep=',') 
    hits = pd.read_csv(args.hits, 
                       sep=',',
                       names=[
                           'qseqid', 'sseqid', 'pident', 'length', 'mismatch',
                           'gapopen', 'qstart', 'qend', 'sstart', 'send',
                           'evalue', 'bitscore'
                       ])

    data = [] 
    for _, hit in hits[hits['pident'] >= args.pctid].iterrows(): 
        meta = annots[annots['seq_id'] == hit['qseqid']] 
        if not meta.empty: 
            for _, seq in meta.iterrows(): 
                data.append({ 
                    'qseqid': hit['qseqid'],
                    'pident': hit['pident'],
                    'depth': seq['depth'],
                    'lat_lon': seq['lat_lon'],
                })

    df = pd.DataFrame.from_records(data=data) 
    df.to_csv(args.outfile, index=False, sep=args.delimiter) 

    print(f'Exported {len(data):,} to "{args.outfile.name}".') 
```




![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-1)

将元数据文件读入数据框。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-2)

将 BLAST 比对结果读入数据框。

![3](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-3)

初始化一个列表用于存储输出数据。

![4](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-4)

选择所有百分比一致性大于或等于最小百分比的 BLAST 比对结果。

![5](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-5)

为给定的查询序列 ID 选择元数据。

![6](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-6)

验证元数据是否为空。

![7](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-7)

遍历元数据记录（尽管应该只有一条）。

![8](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-8)

将输出数据存储在一个新的字典中。

![9](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-9)

从输出数据创建一个新的数据框。

![10](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-10)

将数据框写入输出文件，省略数据框的索引值。

![11](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO12-11)

将状态信息打印到控制台。

## 解决方案 4：使用 pandas 连接文件

在最后一个解决方案中，我使用 `pandas` 来连接元数据和 BLAST 数据框，这与本章前面介绍的 `join` 程序非常相似：

```python
def main():
    args = get_args()
    annots = pd.read_csv(args.annotations, sep=',', index_col='seq_id') 
    hits = pd.read_csv(args.hits,
                       sep=',',
                       index_col='qseqid', 
                       names=[
                           'qseqid', 'sseqid', 'pident', 'length', 'mismatch',
                           'gapopen', 'qstart', 'qend', 'sstart', 'send',
                           'evalue', 'bitscore'
                       ])

    joined = hits[hits['pident'] >= args.pctid].join(annots, how='inner') 

    joined.to_csv(args.outfile, 
                  index=True,
                  index_label='qseqid',
                  columns=['pident', 'depth', 'lat_lon'],
                  sep=args.delimiter)

    print(f'Exported {joined.shape[0]:,} to "{args.outfile.name}".')
```

![1](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO13-1)

读取注释文件并将索引列设置为 `seq_id`。

![2](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO13-2)

读取 BLAST 比对结果并将索引列设置为 `qseqid`。

![3](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO13-3)

选择具有所需百分比一致性的 BLAST 比对结果，并使用索引列对注释执行内连接。

![4](img/#ch19.html_co_blastomatic__parsing_delimited_text_files_CO13-4)

使用指定的分隔符将 `joined` 数据框的所需列写入输出文件。包含索引并将其命名为 `qseqid`。

连接操作相当复杂，所以我花点时间解释一下。首先，每个数据框必须有一个唯一的索引，默认情况下是行索引：

```python
>>> import pandas as pd
>>> annots = pd.read_csv('tests/inputs/meta.csv')
>>> annots.index
RangeIndex(start=0, stop=100, step=1)
```

相反，我希望 `pandas` 使用 `seq_id` 列作为索引，我通过 `index_col` 参数来指定：

```python
>>> annots = pd.read_csv('tests/inputs/meta.csv', index_col='seq_id')
```

我也可以指定第零个字段：

```python
>>> annots = pd.read_csv('tests/inputs/meta.csv', index_col=0)
```

现在索引被设置为 `seq_id`：

```python
>>> annots.index[:10]
Index(['JCVI_READ_1092301105055', 'JCVI_READ_1092351051817',
       'JCVI_READ_1092301096881', 'JCVI_READ_1093017101914',
       'JCVI_READ_1092342065252', 'JCVI_READ_1092256406745',
       'JCVI_READ_1092258001174', 'JCVI_READ_1092959499253',
       'JCVI_READ_1092959656555', 'JCVI_READ_1092959499263'],
      dtype='object', name='seq_id')
```

类似地，我希望 BLAST 比对结果以查询序列 ID 为索引：

```python
>>> cols = ['qseqid', 'sseqid', 'pident', 'length', 'mismatch', 'gapopen',
 'qstart', 'qend', 'sstart', 'send', 'evalue', 'bitscore']
>>> hits = pd.read_csv('tests/inputs/hits1.csv', names=cols, index_col='qseqid')
>>> hits.index[:10]
Index(['CAM_READ_0234442157', 'CAM_READ_0234442157', 'CAM_READ_0234442157',
       'CAM_READ_0234442157', 'JCVI_READ_1095946186912',
       'JCVI_READ_1095946186912', 'JCVI_READ_1095946186912',
       'JCVI_READ_1095946186912', 'JCVI_READ_1095946186912',
       'JCVI_READ_1091145027519'],
      dtype='object', name='qseqid')
```

我可以选择 `pident` 大于或等于最小值的 BLAST 比对结果。例如，我找到 190 行值为 90 的记录：

```python
>>> wanted = hits[hits['pident'] >= 90]
>>> wanted.shape
(190, 11)
```

生成的数据框仍然以 `qseqid` 列为索引，因此我可以将其与注释进行连接，其中索引值（序列 ID）是共同的。默认情况下，`pandas` 将执行 *左* *连接*，选择第一个或 *左* 数据框的所有行，并为在右数据框中没有匹配的行用空值替代。*右连接* 与左连接相反，无论是否与左连接匹配，都选择 *右* 数据框的所有记录。由于我只想要有注释的比对结果，所以我使用 *内* *连接*。图 19-3 使用维恩图演示了这些连接。

![mpfb 1903](img/mpfb_1903.png)

###### 图 19-3. 左连接选择左表的所有记录，右连接选择右表的所有记录，而内连接只选择两个表中都存在的记录

连接操作创建了一个包含两个数据框列的新数据框，就像我在 "使用 csvkit 和 csvchk" 中展示的 `join` 工具一样：

```python
>>> joined = wanted.join(annots, how='inner')
>>> joined
                             sseqid   pident  ...  temp              lat_lon
CAM_READ_0234442157      CP031125.1   92.941  ...  26.6   -8.50525,80.375583
JCVI_READ_1091120852400  CP012541.1  100.000  ...  25.0     24.488333,-83.07
JCVI_READ_1091141680691  MN693562.1   90.852  ...  27.7  10.716389,-80.25445
JCVI_READ_1091141680691  MN693445.1   90.645  ...  27.7  10.716389,-80.25445
JCVI_READ_1091141680691  MN693445.1   91.935  ...  27.7  10.716389,-80.25445
...                             ...      ...  ...   ...                  ...
JCVI_READ_1095913058159  CP000437.1   94.737  ...   9.4  41.485832,-71.35111
JCVI_READ_1095913058159  AM286280.1   92.683  ...   9.4  41.485832,-71.35111
JCVI_READ_1095913058159  DQ682149.1   94.737  ...   9.4  41.485832,-71.35111
JCVI_READ_1095913058159  AM233362.1   94.737  ...   9.4  41.485832,-71.35111
JCVI_READ_1095913058159  AY871946.1   94.737  ...   9.4  41.485832,-71.35111

[190 rows x 17 columns]
```

另一种写法是使用 `pd.merge()` 函数，它默认执行内连接。我必须指定从左、右数据框中使用哪些列进行连接，在本例中是索引：

```python
>>> joined = pd.merge(wanted, annots, left_index=True, right_index=True)
```

我可以使用 `joined.to_csv()` 方法将数据框写入输出文件。请注意，共同的序列 ID 是索引，它没有列名。我希望索引包含在输出文件中，因此我使用 `index=True` 和 `index_name='qseqid'`，以便文件与预期输出匹配：

```python
>>> out_fh = open('out.csv', 'wt')
>>> joined.to_csv(out_fh, index=True, index_label='qseqid',
columns=['pident', 'depth', 'lat_lon'], sep=',')
```




# 进一步探索

添加按其他字段（如温度、盐度或 BLAST e 值）进行筛选的选项。

默认情况下，输出文件中包含两个文件的所有列，并添加一个选项以选择列的子集。

# 复习

本章要点：

*   Shell 别名可用于为常用命令创建快捷方式。

*   分隔文本文件并不总是包含列标题。BLAST 的表格输出格式就是这种情况。

*   `csv` 和 `pandas` 模块可以读写分隔文本文件。

*   可以使用 `join` 命令行工具或在 Python 中使用字典的公共键或 pandas 数据框的公共索引，通过公共列连接数据集。

*   如果你需要将所有数据加载到内存中（例如，需要对数据进行统计分析或想快速访问某一列的所有值），pandas 是读取分隔文件的好选择。如果需要解析非常大的分隔文件并且可以独立处理记录，那么使用 `csv` 模块可以获得更好的性能。

^(1) 你可能会对自己说：“天哪！他们都干了些什么？”

# 附录 A. 使用 make 记录命令和创建工作流

`make` 程序创建于 1976 年，旨在帮助从源代码文件构建可执行程序。虽然它最初是为辅助 C 语言编程而开发的，但其用途不限于该语言，甚至不限于编译代码的任务。根据手册，用户“可以用它来描述任何任务，其中某些文件必须在其他文件发生更改时自动更新”。`make` 程序已经远远超越了其作为构建工具的角色，演变成了一个工作流系统。

# Makefile 就是配方

当你运行 `make` 命令时，它会在当前工作目录中查找名为 `Makefile`（或 `makefile`）的文件。该文件包含描述离散操作的配方，这些操作组合起来创建某些输出。想想柠檬蛋白霜派的配方，它包含需要按特定顺序和组合完成的步骤。例如，我需要分别制作派皮、馅料和蛋白霜，然后将它们组合在一起并烘烤，之后才能享用美味。我可以用一种叫做*串图*的东西来可视化这个过程，如 图 A-1 所示。

![mpfb aa01](img/mpfb_aa01.png)

###### 图 A-1. 描述如何制作派的串图，改编自 Brendan Fong 和 David Spivak 的《应用范畴论入门（组合性的七个草图）》，剑桥大学出版社，2019

提前一天制作派皮并冷藏起来并不重要，馅料可能也是如此，但可以肯定的是，派皮需要先放入盘中，然后是馅料，最后是蛋白霜。实际的配方可能会引用其他地方关于派皮和蛋白霜的通用配方，只列出柠檬馅料的步骤和烘烤说明。

我可以编写一个 `Makefile` 来模拟这些想法。我将使用 shell 脚本假装将各种配料组合成一些输出文件，如 `crust.txt` 和 `filling.txt`。在 `app01_makefiles/pie` 目录中，我编写了一个 `combine.sh` 脚本，它期望一个文件名和一个要放入文件的“配料”列表：

```
$ cd app01_makefiles/pie/
$ ./combine.sh
usage: combine.sh FILE ingredients
```

我可以这样假装制作派皮：

```
$ ./combine.sh crust.txt flour butter water
```

现在有一个 `crust.txt` 文件，内容如下：

```
$ cat crust.txt
Will combine flour butter water
```

在 `Makefile` 中，配方创建输出文件是常见但非必需的。注意在这个例子中，`clean` 目标会删除文件：

```
all: crust.txt filling.txt meringue.txt 
	./combine.sh pie.txt crust.txt filling.txt meringue.txt 
	./cook.sh pie.txt 375 45

filling.txt:                            
	./combine.sh filling.txt lemon butter sugar

meringue.txt:                           
	./combine.sh meringue.txt eggwhites sugar

crust.txt:                              
	./combine.sh crust.txt flour butter water

clean:                                  
	rm -f crust.txt meringue.txt filling.txt pie.txt
```

![1](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO1-1)

这定义了一个名为 `all` 的目标。第一个目标将在未指定目标时运行。惯例是 `all` 目标将运行实现某个默认目标（如构建软件）所需的所有目标。这里我想从组件文件创建 `pie.txt` 文件并“烹饪”它。`all` 这个名字不如它被首先定义这一事实重要。目标名称后跟一个冒号，然后是运行此目标之前必须满足的任何依赖项。

![2](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO1-2)

`all` 目标有两个要运行的命令。每个命令都用制表符缩进。

![3](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO1-3)

这是 `filling.txt` 目标。此目标的目标是创建名为 `filling.txt` 的文件。使用输出文件名作为目标名称是常见但非必需的。此目标只有一个命令，即组合馅料的配料。

![4](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO1-4)

这是 `meringue.txt` 目标，它组合蛋白和糖。

![5](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO1-5)

这是 `crust.txt` 目标，它组合面粉、黄油和水。

![6](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO1-6)

通常会有一个 `clean` 目标来删除在正常构建过程中创建的任何文件。

如前面的示例所示，目标有一个名称，后跟一个冒号。任何依赖操作都可以在冒号后按你希望它们运行的顺序列出。目标的操作必须用制表符缩进，如图 A-2 所示，并且你可以定义任意数量的命令。

![mpfb aa02](img/mpfb_aa02.png)

###### 图 A-2. Makefile 目标以冒号结尾，可选地后跟依赖项；目标的所有操作必须用单个制表符缩进

# 运行特定目标

`Makefile` 中的每个操作都称为*目标*、*规则*或*配方*。除了第一个目标是默认目标外，目标的顺序并不重要。目标，就像 Python 程序中的函数一样，可以引用文件中先前或之后定义的其他目标。

要运行特定目标，我运行 `make target` 让 `make` 运行给定配方的命令：

```
$ make filling.txt
./combine.sh filling.txt lemon butter sugar
```

现在有一个名为 `filling.txt` 的文件：

```
$ cat filling.txt
Will combine lemon butter sugar
```

如果我尝试再次运行此目标，会被告知无事可做，因为文件已存在：

```
$ make filling.txt
make: 'filling.txt' is up to date.
```

`make` 存在的原因之一正是为了避免在底层源文件未更改时做额外工作来创建文件。在构建软件或运行管道的过程中，除非输入（如源代码）发生更改，否则可能不需要生成某些输出。要强制 `make` 运行 `filling.txt` 目标，我可以删除该文件或运行 `make clean` 来删除已创建的任何文件：

```
$ make clean
rm -f crust.txt meringue.txt filling.txt pie.txt
```

# 不指定目标运行



如果你不带任何参数运行 `make` 命令，它将自动运行第一个目标。这就是为什么通常将 `all` 目标（或类似的目标）放在第一位的主要原因。请注意不要将 `clean` 这样具有破坏性的目标放在第一位，以免意外运行它并删除重要数据。

以下是我运行 `make` 时，使用上述 *Makefile* 的输出：

```
$ make                                                  
./combine.sh crust.txt flour butter water               
./combine.sh filling.txt lemon butter sugar             
./combine.sh meringue.txt eggwhites sugar               
./combine.sh pie.txt crust.txt filling.txt meringue.txt 
./cook.sh pie.txt 375 45                                
Will cook "pie.txt" at 375 degrees for 45 minutes.
```

![1](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO2-1)

我运行了不带参数的 `make`。它会在当前工作目录中查找名为 *Makefile* 的文件中的第一个目标。

![2](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO2-2)

首先运行 *crust.txt* 的配方。由于我没有指定目标，`make` 会运行定义在最前面的 `all` 目标，而该目标将 *crust.txt* 列为第一个依赖项。

![3](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO2-3)

接下来，运行 *filling.txt* 目标。

![4](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO2-4)

然后是 *meringue.txt*。

![5](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO2-5)

接下来我组装 *pie.txt*。

![6](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO2-6)

然后我在 375 度下“烹饪”派 45 分钟。

如果我再次运行 `make`，会发现生成 *crust.txt*、*filling.txt* 和 *meringue.txt* 文件的中间步骤被跳过了，因为它们已经存在：

```
$ make
./combine.sh pie.txt crust.txt filling.txt meringue.txt
./cook.sh pie.txt 375 45
Will cook "pie.txt" at 375 degrees for 45 minutes.
```

如果我想强制重新创建它们，可以运行 `make clean && make`，其中 `&&` 是一个逻辑 *与* 运算符，只有在第一个命令成功后才会运行第二个命令：

```
$ make clean && make
rm -f crust.txt meringue.txt filling.txt pie.txt
./combine.sh crust.txt flour butter water
./combine.sh filling.txt lemon butter sugar
./combine.sh meringue.txt eggwhites sugar
./combine.sh pie.txt crust.txt filling.txt meringue.txt
./cook.sh pie.txt 375 45
Will cook "pie.txt" at 375 degrees for 45 minutes.
```

# Makefiles 创建 DAG

每个目标都可以指定其他目标作为必须先完成的先决条件或依赖项。这些操作创建了一个具有起点并通过目标路径最终生成某些输出文件的图结构。任何目标描述的路径都应是一个*有向*（从起点到终点）*无环*（没有循环或无限循环）*图*，即 DAG，如图 A-3 所示。

![mpfb aa03](img/mpfb_aa03.png)

###### 图 A-3. 目标可以组合在一起，描述一个用于产生某些结果的有向无环图

许多分析流程正是如此——一个从某些输入（如 FASTA 序列文件）经过一些转换（修剪、过滤、比较）到某些输出（如 BLAST 命中、基因预测或功能注释）的图。你会惊讶于 `make` 在记录你的工作甚至创建功能完备的分析流程方面能被滥用到何种程度。

# 使用 make 编译 C 程序

我相信，至少使用一次 `make` 来完成其预期目的，有助于理解它为何存在。我将花点时间用 C 语言编写并编译一个“Hello, World”示例。在 *app01_makefiles/c-hello* 目录中，你会找到一个简单的 C 程序，它将打印“Hello, World!”。以下是 *hello.c* 的源代码：

```
#include <stdio.h>            
int main() {                  
   printf("Hello, World!\n"); 
   return 0;                  
} 
```

![1](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO3-1)

与 `bash` 类似，`#` 字符在 C 语言中引入注释，但这是一个特殊的注释，允许使用外部代码模块。这里，我想使用 `printf`（打印格式）函数，因此我需要 `include` 标准 I/O（输入/输出）模块，称为 `stdio`。我只需要包含“头文件” `stdio.h`，即可访问该模块中的函数定义。这是一个标准模块，C 编译器会在各种位置查找任何包含的文件以找到它。有时你可能无法从源代码编译 C（或 C++ 程序），因为找不到某些头文件。例如，`gzip` 库常用于解压缩数据，但它并不总是以其他程序可以 `include` 的库形式安装。因此，你将不得不下载并安装 `libgz` 程序，并确保将头文件安装到正确的 `include` 目录中。请注意，像 `apt-get` 和 `yum` 这样的包管理器通常有 `-dev` 或 `-devel` 包，你需要安装它们才能获得这些头文件；也就是说，你需要同时安装 `libgz` 和 `libgz-dev` 或类似的东西。

![2](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO3-2)

这是 C 语言中函数声明的开始。函数名（`main`）前面是其返回类型（`int`）。函数的参数列在函数名后的括号内。在这种情况下没有参数，因此括号为空。左花括号（`{`）表示属于该函数的代码的开始。请注意，C 会自动执行 `main()` 函数，并且每个 C 程序都必须有一个 `main()` 函数作为程序的起点。

![3](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO3-3)

`printf()` 函数会将给定的字符串打印到命令行。该函数在 `stdio` 库中定义，这就是为什么我需要在上面 `#include` 头文件。

![4](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO3-4)

`return` 将退出函数并返回值 `0`。由于这是 `main()` 函数的返回值，这将是整个程序的退出值。值 `0` 表示程序正常运行——可以理解为“零错误”。任何非零值都表示失败。

![5](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO3-5)

右花括号（`}`）与第 2 行的左花括号配对，标记 `main()` 函数的结束。

要将其转换为可执行程序，你需要在机器上安装 C 编译器。例如，我可以使用 `gcc`，GNU C 编译器：

```
$ gcc hello.c
```

这将创建一个名为 *a.out* 的文件，这是一个可执行文件。在我的 Macintosh 上，`file` 命令会报告如下信息：

```
$ file a.out
a.out: Mach-O 64-bit executable arm64
```

我可以执行它：

```
$ ./a.out
Hello, World!
```

不过，我不喜欢 *a.out* 这个名字，所以我可以使用 `-o` 选项将输出文件命名为 *hello*：

```
$ gcc -o hello hello.c
```

运行生成的 *hello* 可执行文件。你应该看到相同的输出。

与其每次修改 *hello.c* 时都输入 `gcc -o hello hello.c`，我可以将其放入 *Makefile* 中：

```
hello:
	gcc -o hello hello.c
```

现在我可以运行 `make hello`，或者如果这是第一个目标，只需运行 `make`：

```
$ make
gcc -o hello hello.c
```

如果我再次运行 `make`，什么也不会发生，因为 *hello.c* 文件没有更改：

```
$ make
make: 'hello' is up to date.
```

如果我将 *hello.c* 代码修改为打印“Hola”而不是“Hello”，然后再次尝试运行 `make`，会发生什么？



# 使用 make 创建快捷命令

让我们看看如何利用 *Makefile* 为命令创建快捷方式。在 *app01_makefiles/hello* 目录中，你会找到以下 *Makefile*：

```
$ cat Makefile
.PHONY: hello            

hello:                   
	echo "Hello, World!" 
```

![1](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO4-1)

由于 `hello` 目标不会生成文件，我将其列为伪目标。

![2](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO4-2)

这就是 `hello` 目标。目标的名称应仅由字母和数字组成，前面不能有空格，后面跟着一个冒号（`:`）。

![3](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO4-3)

为 `hello` 目标运行的命令列在以制表符缩进的行上。

我可以通过 `make` 来执行它：

```
$ make
echo "Hello, World!"
Hello, World!
```

我经常使用 *Makefile* 来记住如何使用各种参数调用命令。也就是说，我可能会编写一个分析流程，然后记录如何使用所有参数在各种数据集上运行程序。这样，我就以一种可以通过运行目标立即重现的方式来记录我的工作。

# 定义变量

这是我编写的一个 *Makefile* 示例，用于记录我如何使用 Centrifuge 程序对短读段进行分类学分配：

```
INDEX_DIR = /data/centrifuge-indexes         

clean_paired:
    rm -rf $(HOME)/work/data/centrifuge/paired-out

paired: clean_paired                         
    ./run_centrifuge.py \                    
    -q $(HOME)/work/data/centrifuge/paired \ 
    -I $(INDEX_DIR) \                        
    -i 'p_compressed+h+v' \
    -x "9606, 32630" \
    -o $(HOME)/work/data/centrifuge/paired-out \
    -T "C/Fe Cycling"
```

![1](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO5-1)

这里我定义了变量 `INDEX_DIR` 并赋值。注意 `=` 两边必须有空格。我倾向于使用全大写字母作为变量名，但这只是我的个人偏好。

![2](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO5-2)

在运行此目标之前，先运行 `clean_paired` 目标。这确保了没有上次运行遗留的输出。

![3](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO5-3)

这个操作很长，所以我像在命令行中一样使用反斜杠（`\`）来表示命令延续到下一行。

![4](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO5-4)

要让 `make` *解引用* 或使用 `$HOME` 环境变量的值，请使用语法 `$(HOME)`。

![5](img/#app01.html_co_documenting_commands_and_creating_workflows_with_make_CO5-5)

`$(INDEX_DIR)` 指的是在顶部定义的变量。

# 编写工作流程

在 *app01_makefiles/yeast* 目录中有一个示例，展示了如何将工作流程编写为 `make` 目标。目标是下载酵母基因组，并将各种基因类型表征为“可疑的”、“未表征的”、“已验证的”等。这是通过一系列命令行工具（如 `wget`、`grep` 和 `awk`）与一个名为 *download.sh* 的自定义 shell 脚本相结合来完成的，所有这些都由 `make` 拼接并按顺序运行：

```
.PHONY: all fasta features test clean

FEATURES = http://downloads.yeastgenome.org/curation/$\
    chromosomal_feature/
    SGD_features.tab

all: fasta genome chr-count chr-size features gene-count verified-genes \
     uncharacterized-genes gene-types terminated-genes test

clean:
	find . \( -name \*gene\* -o -name chr-\* \) -exec rm {} \;
	rm -rf fasta SGD_features.tab

fasta:
	./download.sh

genome: fasta
	(cd fasta && cat *.fsa > genome.fa)

chr-count: genome
	grep -e '^>' "fasta/genome.fa" | grep 'chromosome' | wc -l > chr-count

chr-size: genome
	grep -ve '^>' "fasta/genome.fa" | wc -c > chr-size

features:
	wget -nc $(FEATURES)

gene-count: features
	cut -f 2 SGD_features.tab | grep ORF | wc -l > gene-count

verified-genes: features
	awk -F"\t" '$$3 == "Verified" {print}' SGD_features.tab | \
		wc -l > verified-genes

uncharacterized-genes: features
	awk -F"\t" '$$2 == "ORF" && $$3 == "Uncharacterized" {print $$2}' \
		SGD_features.tab | wc -l > uncharacterized-genes

gene-types: features
	awk -F"\t" '{print $$3}' SGD_features.tab | sort | uniq -c > gene-types

terminated-genes:
	grep -o '/G=[^ ]*' palinsreg.txt | cut -d = -f 2 | \
		sort -u > terminated-genes

test:
	pytest -xv ./test.py
```



我不会对所有命令都进行评论。主要想展示一下，我能把*Makefile*滥用到什么程度来创建一个工作流。我不仅记录了所有步骤，而且这些步骤只需`make`命令即可*运行*。如果不使用`make`，我就得写一个 shell 脚本来完成，或者更可能的是，改用像 Python 这样更强大的语言。无论用哪种语言编写的程序，最终可能都更长、bug 更多、更难理解。有时候，你只需要一个*Makefile*和一些 shell 命令。

# 其他工作流管理器

当你遇到`make`的局限性时，可能会选择转向工作流管理器。有很多选择。例如：

*   Snakemake 用 Python 扩展了`make`的基本概念。

*   通用工作流语言（CWL）在配置文件（YAML 格式）中定义工作流和参数，然后你使用像`cwltool`或`cwl-runner`（两者都用 Python 实现）这样的工具，通过另一个描述参数的配置文件来执行工作流。

*   工作流描述语言（WDL）采用类似的方法来描述工作流和参数，可以使用 Cromwell 引擎运行。

*   Pegasus 允许你使用 Python 代码来描述工作流，然后将其写入 XML 文件，该文件作为运行你代码的引擎的输入。

*   Nextflow 与之类似，你使用一种名为 Groovy（Java 的子集）的完整编程语言来编写工作流，该工作流可以由 Nextflow 引擎运行。

所有这些系统都遵循与`make`相同的基本思想，因此理解`make`的工作原理、如何编写工作流的各个部分以及它们如何交互，是你可能创建的任何更大分析工作流的基础。

# 延伸阅读

以下是一些你可以用来学习`make`的其他资源：

*   [GNU Make 手册](https://oreil.ly/D9daZ)

*   John Graham-Cumming 所著的《*The GNU Make Book*》（No Starch Press，2015）

*   Robert Mecklenburg 所著的《[*Managing Projects with GNU Make*](https://oreil.ly/D8Oyk)》（O’Reilly，2004）

# 附录 B. 理解`$PATH`并安装命令行程序

`PATH`是一个环境变量，它定义了为给定命令搜索的目录。也就是说，如果我输入`foo`，而我的`PATH`中没有任何 shell 可以作为`foo`执行的内置命令、shell 函数、命令别名或程序，我就会被告知找不到此命令：

```
$ foo
-bash: foo: command not found
```

在 Windows PowerShell 中，我可以使用`echo $env:Path`来检查`PATH`，而在 Unix 平台上，我使用命令`echo $PATH`。两个路径都打印为一个没有空格的长字符串，列出了所有目录名，在 Windows 上用分号分隔，在 Unix 上用冒号分隔。如果操作系统没有某种路径概念，它就必须在机器上的*每个目录*中搜索给定命令。这可能需要几分钟到几个小时，因此将搜索限制在少数几个目录是有意义的。

以下是我的 Macintosh 上的路径。注意，我必须在名称前加上美元符号（`$`）来告诉我的 shell（`bash`）这是一个变量，而不是字面字符串`PATH`。为了更易读，我将使用 Perl 将冒号替换为换行符。请注意，此命令仅在安装了 Perl 的 Unix 命令行上有效：

```
$ echo $PATH | perl -pe 's/:/\n/g' 
/Users/kyclark/.local/bin 
/Library/Frameworks/Python.framework/Versions/3.9/bin 
/usr/local/bin 
/usr/bin 
/bin
/usr/sbin
/sbin
```

![1](img/#app02.html_co_understanding__path_and_installing_command_line_programs_CO1-1)

Perl 替换（`s//`）命令将第一个模式（`:`）全局替换（`g`）为第二个（`\n`）。

![2](img/#app02.html_co_understanding__path_and_installing_command_line_programs_CO1-2)

这是我通常为安装自己的程序而创建的自定义目录。

![3](img/#app02.html_co_understanding__path_and_installing_command_line_programs_CO1-3)

这是 Python 安装自己的位置。

![4](img/#app02.html_co_understanding__path_and_installing_command_line_programs_CO1-4)

这是用户安装软件的标准目录。

![5](img/#app02.html_co_understanding__path_and_installing_command_line_programs_CO1-5)

其余的是用于查找程序的更标准目录。

目录将按定义的顺序进行搜索，因此顺序可能非常重要。例如，Python 路径列在系统路径之前，因此当我输入`python3`时，它将使用在我的本地 Python 目录中找到的版本，*而不是*系统上可能预装的版本。

请注意，我`PATH`中的所有目录名都以*bin*结尾。这是*binaries*（二进制文件）的缩写，源于许多程序以二进制形式存在。例如，C 程序的源代码是用一种伪英语语言编写的，然后被编译成机器可读的可执行文件。此文件的内容是操作系统可以执行的二进制编码指令。

相比之下，Python 程序通常以其源代码文件的形式安装，在运行时由 Python 执行。如果你想全局安装你的 Python 程序之一，我建议你将其复制到已列在`PATH`中的某个目录。例如，`/usr/local/bin`是用户*本地*安装软件的典型目录。它是一个如此常见的目录，通常存在于`PATH`中。如果你在个人机器（如笔记本电脑）上工作，并且拥有管理员权限，你应该能够将新文件写入此位置。

例如，如果我想能够运行第 1 章中的`dna.py`程序而无需提供源代码的完整路径，我可以将其复制到`PATH`中的某个位置：

```
$ cp 01_dna/dna.py /usr/local/bin
```

然而，你可能没有足够的权限来执行此操作。Unix 系统从一开始就被设计为*多租户*操作系统，这意味着它们支持许多不同的人同时使用该系统。防止用户写入和删除他们不应该访问的文件很重要，因此操作系统可能会阻止你将`dna.py`写入你不拥有的目录。例如，如果你在大学的共享高性能计算（HPC）系统上工作，你肯定不会有这样的权限。

当你无法安装到系统目录时，最简单的方法是在你的`HOME`目录中创建一个位置来存放此类文件。在我的笔记本电脑上，这是我的`HOME`目录：

```
$ echo $HOME
/Users/kyclark
```

在我的几乎所有系统上，我都会创建一个`$HOME/.local`目录来安装程序。大多数 shell 将波浪号（`~`）解释为`HOME`：

```
$ mkdir ~/.local
```

按照惯例，名称以点开头的文件和目录通常会被`ls`命令隐藏。你可以使用`ls -a`来列出目录的*所有*内容。你可能会注意到许多其他*点文件*，这些文件被各种程序用来持久化选项和程序状态。我喜欢称这个目录为`.local`，这样我就不会在目录列表中经常看到它。

在你的`HOME`中为软件安装创建一个目录在从源代码编译程序时特别有用，这是生物信息学中非常常见的操作。大多数此类安装首先使用`configure`程序来收集有关你系统的信息，例如你的 C 编译器的位置等。这个程序几乎总是有一个`--prefix`选项，我将其设置为这个目录：

```
$ ./configure --prefix=$HOME/.local
```

由此产生的安装会将编译后的二进制文件放入`$HOME/.local/bin`。它还可能将头文件、手册页和其他支持数据安装到`$HOME/.local`中的其他目录。



无论你决定将本地程序安装在何处，都需要确保你的`PATH`环境变量已更新，以便在搜索其他目录的同时也搜索该目录。我倾向于使用`bash` shell，我的`HOME`目录下的一个点文件是名为`.bashrc`（有时是`.bash_profile`甚至`.profile`）的文件。我可以添加这一行，将我的自定义目录置于`PATH`的首位：

```
export PATH=$HOME/.local/bin:$PATH
```

如果你使用的是不同的 shell，可能需要稍作调整。最近，macOS 开始使用`zsh`（Z shell）作为默认 shell，或者你的 HPC 系统可能使用其他 shell。它们都具有`PATH`的概念，并且都允许你以某种方式自定义它。在 Windows 上，你可以使用以下命令将目录追加到你的路径中：

```
> $env:Path += ";~/.local/bin"
```

以下是我如何创建目录并复制程序的方法：

```
$ mkdir -p ~/.local/bin
$ cp 01_dna/dna.py ~/.local/bin
```

现在，我应该能够在 Unix 机器上的任何位置执行`dna.py`：

```
$ dna.py
usage: dna.py [-h] DNA
dna.py: error: the following arguments are required: DNA
```

Windows shell（如`cmd.exe`和 PowerShell）不像 Unix shell 那样读取和执行 shebang，因此你需要在程序名之前包含`python.exe`或`python3.exe`命令：

```
> python.exe C:\Users\kyclark\.local\bin\dna.py
usage: dna.py [-h] DNA
dna.py: error: the following arguments are required: DNA
```

请确保`python.exe --version`显示你使用的是版本 3 而不是版本 2。你可能需要安装最新版本的 Python。我只展示了使用`python.exe`的 Windows 命令，假设这表示 Python 3，但根据你的系统，你可能需要使用`python3.exe`。

# 后记

> 我们使用的工具对我们的思维习惯有着深刻（且狡猾！）的影响，进而影响我们的思维能力。

> 

> Edsger Dijkstra

本书的灵感来源于 Rosalind 问题，我多年来一直在反复研究它们，最初是为了理解更多生物学知识，后来是为了学习新的编程语言。我最初尝试用 Perl 解决它们，之后又尝试了 JavaScript、Haskell、Python 和 Rust，取得了不同程度的成功。我也鼓励你使用任何你熟悉的其他语言来编写解决方案。

我试图向你展示 Python 中可以在你自己程序中重用的模式。最重要的是，我希望我已经证明了类型、测试以及各种格式化和代码检查工具可以极大地改善你编写的程序。

# 索引

### 符号

*   `.`（任意字符），在所有解决方案上运行测试套件

*   `&`（按位与），组合正则表达式搜索标志

*   `|`（按位或），组合正则表达式搜索标志

*   `#`（注释），使用 csvkit 和 csvchk，使用 make 编译 C 程序

*   `==`（相等比较），统计核苷酸，解决方案 4：使用字典统计所有字符

    *   `eq()`函数式版本，解决方案 2：使用 operator.eq()函数

*   `{}`（用于字符串格式化的花括号），解决方案 2：创建 count()函数并添加单元测试，使用 for 循环迭代序列

*   `-`（短横线）

    *   标志名称，定义可选参数

    *   参数，定义一个或多个必需的位置参数

*   `.<filename>`（点文件），使用 STDOUT、STDERR 和日志记录管理运行时消息，使用 STDOUT、STDERR 和日志记录管理运行时消息，理解$PATH 并安装命令行程序

*   `$?`（退出状态变量），入门

*   `+=`（增量赋值），统计核苷酸

*   `&&`（逻辑与），无目标运行

*   `?=(<pattern>)`（前向断言），解决方案 5：使用正则表达式查找重叠模式

*   `%`（取模），通过模乘法避免溢出

*   `__name__`，解决方案 2：添加单元测试

*   `$#`（参数数量），在命令行下载序列文件

*   `!=`（operator.ne），解决方案 8：使用 starmap()和 operator.ne()函数

*   `|`（管道），入门

*   `<`（重定向输入），入门

*   `>`（重定向输出），使用 STDOUT、STDERR 和日志记录管理运行时消息，入门

*   `()`（正则表达式捕获组），解决方案 5：使用正则表达式查找重叠模式，解决方案 3：使用正则表达式

*   `->`（返回值），使用 NamedTuple 表示参数

*   `#!`（shebang），使用 argparse，在命令行下载序列文件

*   `*`（解包元组），解决方案 2：创建 count()函数并添加单元测试，解决方案 8：使用 starmap()和 operator.ne()函数

*   `_`（临时变量），命令式方法，解决方案 1：使用列表作为栈的命令式解决方案

*   `:=`（变量赋值和测试），解决方案 8：更复杂的 find_gc()函数，解决方案 1：统计 K-mer 频率

*   `*`（零个或多个字符），在所有解决方案上运行测试套件

### A

*   bash shell 中的`alias`，使用 csvkit 和 csvchk

*   Python 中的`alias`

    *   NumPy 导入为`np`，解决方案 1：使用 tabulate()格式化

    *   pandas 导入为`pd`，使用 pandas 模块解析分隔文本文件

*   `all()`函数用于布尔值，我喜欢计划成真的时候，归约布尔值

*   氨基酸-密码子表，K-mer 和密码子，解决方案 1：使用字典作为 RNA 密码子表-解决方案 1：使用字典作为 RNA 密码子表

*   `and`，按位（`&`），组合正则表达式搜索标志

*   `and`，逻辑（`&&`），无目标运行

*   匿名函数，在所有解决方案上运行测试套件

*   `any()`函数用于布尔值，我喜欢计划成真的时候，归约布尔值

*   `argparse`

    *   关于，使用 argparse

    *   `FileType()`用于验证文件参数，使用 argparse.FileType()验证文件参数

    *   `-h`和`--help`标志，使用 new.py 创建程序

    *   使用，使用 argparse-使用 argparse

*   参数

    *   `$#`（参数数量），在命令行下载序列文件




### A

*   `blastomatic` 程序，定义参数
*   下载目录可选参数，入门
*   `get_args()` 由 `main()` 调用，使用 argparse
*   高阶函数将其他函数作为，解决方案 3：使用递归和记忆化
*   `make` 无参数，无目标运行
*   命名元组表示，使用 NamedTuple 表示参数-使用 NamedTuple 表示参数
*   `new.py` 用于新的 Python 程序，使用 new.py 创建程序
    *   `argparse`，使用 argparse-使用 argparse
*   需要一个或多个值，定义一个或多个必需的位置参数，使用 nargs 定义参数数量
*   可选，使用 new.py 创建程序，入门
    *   位置参数作为，入门
*   位置参数，使用 new.py 创建程序，入门
    *   作为可选，入门
*   序列文件子采样，回顾程序参数
    *   定义的参数，定义参数
*   测试无参数，测试你的程序
*   四核苷酸频率，使用 new.py 创建程序-使用 argparse
*   类型错误，使用 argparse
*   有效文件作为，入门
*   程序启动后不久进行验证，入门
*   数组，解决方案 1：使用列表
*   ASCII（美国信息交换标准代码）表，解决方案 4：使用 str.translate()，FASTQ 记录的结构
*   自动化
    *   用于下载蛋白质的 bash 脚本，在命令行上下载序列文件
    *   Makefiles，编写和验证解决方案
        *   （另请参阅 Makefiles）
*   `awk` 命令行工具，入门

### B

*   包数据结构，解决方案 7：使用 collections.Counter()
*   碱基频率（参见四核苷酸频率）
*   DNA 反向互补中的碱基对，DNA 的反向互补：字符串操作
*   bash shell
    *   关于使用 Unix 命令行，使用命令行和安装 Python
        *   （另请参阅 Unix 命令行）
    *   别名，使用 csvkit 和 csvchk
    *   对解决方案进行基准测试，基准测试
        *   斐波那契数列，对解决方案进行基准测试
    *   自动下载蛋白质，在命令行上下载序列文件
    *   退出状态变量，入门
    *   赋值时 `=` 周围没有空格，在命令行上下载序列文件
    *   `PATH` 环境变量，解决方案 1：使用 zip() 和 enumerate() 函数，理解 $PATH 和安装命令行程序-理解 $PATH 和安装命令行程序
    *   `STDOUT` 管道传输到 `STDIN`，入门
*   Beck, Kent，测试驱动开发
*   Beizer, Boris，测试驱动开发
*   `bench` 基准测试工具，对解决方案进行基准测试
*   对解决方案进行基准测试
    *   `bench` 工具，对解决方案进行基准测试
    *   斐波那契数列，对解决方案进行基准测试
    *   `hyperfine` 工具用于多次运行，对解决方案进行基准测试
        *   查找相似序列，基准测试
        *   GC 含量测定，基准测试
        *   删除 Python `__pycache__` 目录，对解决方案进行基准测试
    *   将 DNA 转录为 mRNA，基准测试
    *   将 mRNA 翻译为蛋白质，基准测试
*   最佳实践
    *   关于，前言，我为什么写这本书？
    *   定义的参数，使用 new.py 创建程序
    *   参数文档化和验证，入门
    *   程序提供的文档，入门-使用 new.py 创建程序，解决方案 3：使用正则表达式
    *   测试提供的文档，解决方案 5：仅计算所需的碱基，解决方案 1：使用列表，解决方案 2：类型注解和单元测试
    *   可重现的程序，前言
    *   测试驱动开发，测试驱动开发，编写和验证解决方案
    *   查找错误的工具，在代码中查找错误的工具
*   大 O 表示法，解决方案 2：使用二分查找加速
*   二分查找，解决方案 2：使用二分查找加速-解决方案 2：使用二分查找加速
    *   线性查找与，解决方案 2：使用二分查找加速
    *   已排序的值，解决方案 2：使用二分查找加速
*   Biopython 库
    *   `Bio.Seq`
        *   查找重叠，查找重叠
        *   `reverse_complement()`，解决方案 5：使用 Bio.Seq
        *   `translate()` 需要截断，解决方案 1：使用 str.index() 函数
        *   将 mRNA 翻译为蛋白质，解决方案 5：使用 Bio.Seq.translate()
    *   `Bio.SeqIO`
        *   部分密码子错误，在每个阅读框内翻译蛋白质
        *   解析的 FASTA，使用 Biopython 获取解析的 FASTA，查找重叠，在 FASTA 文件中查找最短序列，使用 K-mer 查找所有子序列
        *   遍历记录，使用 for 循环遍历序列，在 FASTA 文件中查找最短序列
        *   解析的 ML 训练文件，读取训练文件




*   开放阅读框，在每个框内翻译蛋白质
    *   部分密码子错误，在每个框内翻译蛋白质
    *   安装，解决方案 5：使用 Bio.Seq
*   标志的位操作，组合正则表达式搜索标志-组合正则表达式搜索标志
*   位运算符
    *   与 (`&`)，组合正则表达式搜索标志
    *   或 (`|`)，组合正则表达式搜索标志
*   black 工具自动格式化代码，编写和验证解决方案
*   BLAST（基本局部比对搜索工具）
    *   关于 BLAST，Blastomatic：解析分隔文本文件-BLAST 简介
    *   关于 BLAST/GOS 目标，使用 csvkit 和 csvchk
    *   关于分隔文本文件，Blastomatic：解析分隔文本文件
    *   `blastn`用于本地执行，BLAST 简介
        *   列出的默认字段，使用 csvkit 和 csvchk
    *   创建的`blastomatic`程序
        *   定义的参数，定义参数
        *   入门，入门
        *   输出格式，入门
        *   解决方案 1 字典连接表，解决方案 1：使用字典手动连接表
        *   解决方案 2 `csv.DictWriter`，解决方案 2：使用 csv.DictWriter()写入输出文件
        *   解决方案 3 `pandas`读写，解决方案 3：使用 pandas 读写文件
        *   解决方案 4 `pandas`连接文件，解决方案 4：使用 pandas 连接文件
        *   文本文件分隔符确定，解决方案
    *   数据分析书籍，使用 pandas 模块解析分隔文本文件
    *   `csv`（Python）解析分隔文本，使用 csv 模块解析分隔文本文件
        *   `csv.DictWriter`，解决方案 2：使用 csv.DictWriter()写入输出文件
    *   `csvchk`用于 CSV 文件，使用 csvkit 和 csvchk
        *   列名，使用 csvkit 和 csvchk
    *   `csvkit`模块用于 CSV 文件，使用 csvkit 和 csvchk
        *   `csvlook`，使用 csvkit 和 csvchk
    *   GOS（全球海洋采样考察）
        *   BLAST 命中与序列关联，使用 csvkit 和 csvchk
        *   URL，BLAST 简介
    *   输出格式，使用 csvkit 和 csvchk
        *   `#`注释掉元数据，使用 csvkit 和 csvchk
        *   `awk`和`cut`命令行工具，入门
        *   `blastomatic`程序，入门
        *   列名，使用 csvkit 和 csvchk，使用 pandas 模块解析分隔文本文件
        *   `csv.DictWriter`，解决方案 2：使用 csv.DictWriter()写入输出文件
    *   `pandas`模块解析分隔文本，使用 pandas 模块解析分隔文本文件-使用 pandas 模块解析分隔文本文件
        *   `blastomatic`输入和输出，解决方案 3：使用 pandas 读写文件
        *   数据框保存整个文件，使用 pandas 模块解析分隔文本文件
        *   连接元数据和 BLAST 数据框，解决方案 4：使用 pandas 连接文件
    *   Web 界面（NCBI），BLAST 简介
*   GitHub 上的书籍代码和测试，获取代码和测试
    *   补充书籍材料，使用代码示例
    *   技术问题或故障，使用代码示例
*   布尔值
    *   `all()`函数从列表中获取单个值，我喜欢计划成真，归约布尔值
    *   `any()`函数从列表中获取单个值，我喜欢计划成真，归约布尔值
    *   位与运算符 (`&`)，组合正则表达式搜索标志
    *   位或运算符 (`|`)，组合正则表达式搜索标志
    *   整数，解决方案 6：使用 map()函数并求和布尔值，解决方案 2：编写手动解决方案
    *   `map()`将 GC 碱基转换为布尔值，解决方案 6：使用 map()函数并求和布尔值
    *   `map()`将匹配对转换为布尔值，解决方案 7：使用 map()函数与 zip_longest()
*   缓冲区溢出错误，通过模乘法避免溢出
*   Python 的字节码缓存，基准测试解决方案

### C

*   通过 Makefile 编译的 C 程序，使用 make 编译 C 程序-使用 make 编译 C 程序
    *   GNU C 编译器，使用 make 编译 C 程序
*   缓存先前结果（记忆化），解决方案 3：使用递归和记忆化
    *   `lru_cache()`（最近最少使用缓存），解决方案 3：使用递归和记忆化
*   `Callable`用于记忆化，解决方案 3：使用递归和记忆化
*   Candidatus Pelagibacter 基因组，BLAST 简介
*   正则表达式中的捕获组，解决方案 5：使用正则表达式查找重叠模式，解决方案 3：使用正则表达式
*   `cat`打印到标准输出，入门
*   `chain()`函数连接列表，解决方案 1：计算 K-mer 频率
*   `chr()`函数，解决方案 4：使用 str.translate()
*   Christiansen, Tom，解决方案
*   类
    *   关于，编程风格：为何我避免面向对象编程和异常
    *   参数由类表示，定义 Args 类
    *   `help(classname)`获取文档，代码错误查找工具
    *   名称使用首字母大写，介绍命名元组
*   创建的闭包，解决方案 1：使用列表作为栈的命令式解决方案，解决方案 3：使用递归和记忆化
*   密码子




*   氨基酸–密码子表，K-mer 与密码子，方案 1：使用字典构建 RNA 密码子表-方案 1：使用字典构建 RNA 密码子表
*   通过字符串切片从 mRNA 中提取，K-mer 与密码子
*   由 RNA 碱基序列形成，K-mer 与密码子
*   非规范起始密码子，方案 3：使用正则表达式
*   开放阅读框
    *   概述，寻找开放阅读框
    *   在蛋白质序列中寻找，在蛋白质序列中寻找 ORF
    *   入门，入门
    *   使用`set()`收集 ORF，在蛋白质序列中寻找 ORF
    *   方案 1 `str.index()`，方案 1：使用 str.index()函数
    *   方案 2 `str.partition()`，方案 2：使用 str.partition()函数
    *   方案 3 正则表达式，方案 3：使用正则表达式
    *   在每个阅读框内翻译蛋白质，在每个阅读框内翻译蛋白质，在每个阅读框内翻译蛋白质
*   起始密码子，K-mer 与密码子，寻找开放阅读框，在蛋白质序列中寻找 ORF
*   终止密码子，K-mer 与密码子，K-mer 与密码子，翻译密码子，寻找开放阅读框，在蛋白质序列中寻找 ORF
*   翻译成蛋白质，翻译密码子

*   命令行（Unix）
    *   使用概述，使用命令行和安装 Python
    *   bash shell（参见 bash shell）
    *   用于 NCBI BLAST 的`blastn`，BLAST 简介
        *   默认列出的字段，使用 csvkit 和 csvchk
        *   输出格式，使用 csvkit 和 csvchk
    *   克隆书籍代码和测试仓库，获取代码和测试
    *   用于 CSV 文件的`csvchk`，使用 csvkit 和 csvchk
        *   列名，使用 csvkit 和 csvchk
    *   用于 CSV 文件的`csvkit`模块，使用 csvkit 和 csvchk
        *   `csvlook`，使用 csvkit 和 csvchk
    *   用于传输服务器数据的`curl`，在命令行上下载序列文件
    *   定界文件以及`awk`和`cut`，入门
    *   `/dev/null`文件句柄，方案 2：创建 count()函数并添加单元测试
    *   下载蛋白质序列文件，在命令行上下载序列文件-在命令行上下载序列文件
    *   用于匹配模式的文件通配符，在所有方案上运行测试套件
    *   文件大小比较，使用 MD5 哈希检查文件
    *   `grep`，使用 grep 在文件中查找行
    *   用于列出目录内容的`ls`命令，理解$PATH 并安装命令行程序
    *   用于哈希的`md5`命令，使用 MD5 哈希检查文件
    *   用于哈希的`openssl md5`，使用 MD5 哈希检查文件
    *   `PATH`环境变量，方案 1：使用 zip()和 enumerate()函数，理解$PATH 并安装命令行程序-理解$PATH 并安装命令行程序
    *   `STDOUT`，写入输出序列，入门，使用 STDOUT、STDERR 和日志管理运行时消息

*   通用工作流语言（CWL），其他工作流管理器

*   相等性比较（`==`），计算核苷酸，方案 4：使用字典计算所有字符
    *   `eq()`函数式版本，方案 2：使用 operator.eq()函数

*   编译的定义，使用 argparse
    *   通过 Makefile 编译的 C 程序，使用 make 编译 C 程序-使用 make 编译 C 程序
    *   GNU C 编译器，使用 make 编译 C 程序

*   DNA 字符串的互补链，DNA 的反向互补：字符串操作

*   将列表连接在一起，方案 1：计算 K-mer 的频率

*   Python 中的隐式连接，方案 1：使用 str.replace()，方案 3：使用正则表达式
    *   如果存在逗号则为元组，方案 3：使用正则表达式

*   缺少常量声明，介绍命名元组

*   重叠群作为连续序列，重叠图：使用共享 K-mer 进行序列组装

*   连续均匀分布，非确定性采样

*   创建的`count()`函数，方案 2：创建 count()函数并添加单元测试-方案 2：创建 count()函数并添加单元测试

*   字符串的`count()`方法，方案 3：使用 str.count()-方案 3：使用 str.count()

*   `Counter()`函数，方案 7：使用 collections.Counter()，方案 1：计算 K-mer 的频率

*   在字符串中计数事物
    *   GC 含量（参见 GC 含量测定）
    *   k-mer 频率，方案 1：计算 K-mer 的频率-方案 1：计算 K-mer 的频率
    *   四核苷酸（参见 四核苷酸频率）

*   CSV（逗号分隔值）文件
    *   概述，Blastomatic：解析定界文本文件
    *   关于 BLAST，Blastomatic：解析定界文本文件-BLAST 简介
    *   BLAST 命中表，BLAST 简介
    *   命令行`awk`和`cut`工具，入门
    *   `csv`模块（Python）解析，使用 csv 模块解析定界文本文件
        *   `csv.DictWriter`，方案 2：使用 csv.DictWriter()写入输出文件
    *   `csvchk`，使用 csvkit 和 csvchk
        *   列名，使用 csvkit 和 csvchk
    *   `csvkit`模块，使用 csvkit 和 csvchk





### C

*   `csvlook`，使用 csvkit 和 csvchk
*   `pandas` 模块解析，使用 pandas 模块解析分隔文本文件-使用 pandas 模块解析分隔文本文件
*   `curl` 传输服务器数据，在命令行下载序列文件
*   花括号 (`{}`) 用于字符串格式化，解决方案 2：创建 count() 函数并添加单元测试，使用 for 循环迭代序列
*   `cut` 命令行工具，入门

### D

*   短横线 (`-`)
    *   标志名称，定义可选参数
    *   参数，定义一个或多个必需的位置参数
*   数据分析书籍，使用 pandas 模块解析分隔文本文件
*   数据损坏（参见序列文件验证）
*   数据源
    *   GenBank URL，使用 MD5 哈希值检查文件
    *   Sequence Read Archive URL，使用 MD5 哈希值检查文件
*   调试
    *   `--debug` 选项标志，入门
    *   运行时消息的日志文件，入门，使用 STDOUT、STDERR 和日志记录管理运行时消息-使用 STDOUT、STDERR 和日志记录管理运行时消息
        *   文档，使用 STDOUT、STDERR 和日志记录管理运行时消息
        *   日志级别，使用 STDOUT、STDERR 和日志记录管理运行时消息
    *   `print()` 跟踪进度，解决方案 2：使用二分查找加速
    *   `STDERR`（标准错误），使用 STDOUT、STDERR 和日志记录管理运行时消息
*   决策树，计算核苷酸
    *   守卫，解决方案 4：使用带守卫的列表推导式
    *   DNA 的反向互补，创建决策树，解决方案 1：使用 for 循环和决策树
*   装饰器函数，解决方案 3：使用递归和记忆化
*   分隔文本文件
    *   关于，Blastomatic：解析分隔文本文件
    *   关于 BLAST，Blastomatic：解析分隔文本文件-BLAST 简介
    *   BLAST 命中表，BLAST 简介
    *   命令行 `awk` 和 `cut` 工具，入门
    *   `csv` 模块 (Python) 解析，使用 csv 模块解析分隔文本文件
        *   `csv.DictWriter`，解决方案 2：使用 csv.DictWriter() 写入输出文件
    *   `csvchk`，使用 csvkit 和 csvchk
        *   列名，使用 csvkit 和 csvchk
    *   `csvkit` 模块，使用 csvkit 和 csvchk
        *   `csvlook`，使用 csvkit 和 csvchk
    *   `pandas` 模块解析，使用 pandas 模块解析分隔文本文件-使用 pandas 模块解析分隔文本文件
*   确定性程序，非确定性采样
*   `/dev/null` 文件句柄，解决方案 2：创建 count() 函数并添加单元测试
*   字典
    *   密码子翻译成蛋白质，翻译密码子
    *   `Counter()` 返回，解决方案 7：使用 collections.Counter()
    *   计数字符，解决方案 4：使用字典统计所有字符-解决方案 4：使用字典统计所有字符
        *   `collections.defaultdict`，解决方案 6：使用 collections.defaultdict()
    *   `defaultdict` 用于值的默认类型，解决方案 6：使用 collections.defaultdict()
    *   翻转键和值，解决方案 2：扭转乾坤
        *   值必须唯一，解决方案 2：扭转乾坤，解决方案 2：扭转乾坤
    *   `get()` 方法，解决方案 4：使用字典统计所有字符
    *   `in` 运算符，查找子序列
    *   `items()` 方法，解决方案 2：扭转乾坤
    *   `KeyError`，解决方案 4：使用字典统计所有字符
    *   ML DNA 合成器，读取训练文件-读取训练文件
    *   DNA 的反向互补，解决方案 2：使用字典查找
*   Dijkstra, Edsger，前言，后记
*   有向无环图 (DAGs)，解决方案 2：使用图查找所有路径
    *   Makefile 创建，Makefile 创建 DAG
*   通过 `listdir()` 获取目录内容，在所有解决方案上运行测试套件
*   存放程序输出的目录，将 DNA 转录为 mRNA：修改字符串、读写文件-写入输出序列
*   DNA
    *   方向性，DNA 的反向互补：字符串操作
    *   查找基序（参见最长共享子序列；序列相似性）
    *   mRNA 转蛋白质（参见将 mRNA 翻译成蛋白质）
    *   开放阅读框（参见开放阅读框）
    *   回文序列，定位限制性酶切位点：使用、测试和共享代码
    *   限制性酶切位点（参见限制性酶切位点）
    *   反向互补（参见 DNA 的反向互补）
    *   序列组装（参见序列组装）
    *   通过马尔可夫链合成
        *   关于马尔可夫链，DNA 合成器：使用马尔可夫链创建合成数据-理解马尔可夫链
        *   生成序列，生成序列
        *   入门，入门
        *   马尔可夫过程，理解马尔可夫链
        *   随机种子解释，理解随机种子
        *   读取训练文件，读取训练文件
        *   解决方案，解决方案-解决方案
        *   构建程序结构，构建程序结构
        *   测试套件，构建程序结构
    *   四核苷酸频率（参见四核苷酸频率）
    *   转录为 mRNA（参见将 DNA 转录为 mRNA）
*   Docker 和 Linux 虚拟机，使用命令行和安装 Python
*   文档




### E

*   `elif` 决策树，统计核苷酸

*   `enumerate()` 函数，方案 4：使用 K-mer，方案 1：使用 zip() 和 enumerate() 函数

*   环境变量

    *   `PATH`，方案 1：使用 zip() 和 enumerate() 函数，理解 $PATH 并安装命令行程序-理解 $PATH 并安装命令行程序

    *   `PYTHONPATH`，方案 1：使用 zip() 和 enumerate() 函数

    *   shebang (`#!`)，使用 argparse，在命令行下载序列文件

*   `eq()` 函数，方案 2：使用 operator.eq() 函数

*   等号

    *   `==`（比较相等性），统计核苷酸，方案 4：使用字典统计所有字符

        *   `eq()` 函数式版本，方案 2：使用 operator.eq() 函数

    *   `+=`（递增），统计核苷酸

    *   `?=(<pattern>)`（前向断言），方案 5：使用正则表达式查找重叠模式

    *   `!=`（`operator.ne`），方案 8：使用 starmap() 和 operator.ne() 函数

    *   `:=`（变量赋值与测试），方案 8：一个更复杂的 find_gc() 函数，方案 1：统计 K-mer 频率

    *   bash shell 赋值中不能有空格，在命令行下载序列文件

    *   Makefile 赋值中有空格，定义变量

*   错误

    *   Biopython 部分密码子，在每个阅读框内翻译蛋白质

    *   缓冲区溢出，通过模乘法避免溢出

    *   命令未找到，理解 $PATH 并安装命令行程序

    *   描述性消息，入门

    *   Erlang 方式，编程风格：为何我避免面向对象编程和异常

    *   未捕获的异常，编程风格：为何我避免面向对象编程和异常，使用 Python 下载序列文件

    *   格式导致 linting 失败，编写并验证解决方案

    *   迭代空 FASTA 文件，使用 K-mer 查找所有子序列

    *   字典的 `KeyError`，方案 4：使用字典统计所有字符

    *   内存问题（参见内存问题）

    *   mypy

        *   `Bio.Seq.reverse_complement()`，方案 5：使用 Bio.Seq

        *   导入的文件缺少类型注解，安装模块，方案 5：使用 Bio.Seq

    *   pandas `read_csv` 的 `ParserWarning`，使用 pandas 模块解析分隔文本文件

    *   权限被拒绝，入门

    *   pylint

        *   继承了非类的 X，使用 NamedTuple 表示参数

        *   公共方法太少，使用 NamedTuple 表示参数

        *   变量名，安装模块

    *   运行时错误，查找代码中错误的工具

    *   `sorted()` 与混合类型，方案 1：使用列表

    *   字符串不可变，编写输出序列

    *   `sys.exit()` 用于停止程序，在所有解决方案上运行测试套件，我喜欢计划成真的时刻

    *   查找工具，查找代码中错误的工具

    *   元组不能更改，介绍命名元组

    *   类型错误，使用 argparse

        *   mypy 和类型命名元组，使用 NamedTuple 表示参数

        *   mypy 类型检查工具，查找代码中错误的工具

    *   变量从未使用，方案 1：使用列表作为栈的命令式解决方案

*   未捕获的异常，编程风格：为何我避免面向对象编程和异常，使用 Python 下载序列文件

    *   （另见错误）

*   书中的练习，安装 new.py 程序

*   执行后的退出状态

    *   `$?` 变量，入门

    *   bash shell 检查变量，入门

    *   C 语言的 Hello World，使用 make 编译 C 程序

    *   `sys.exit()` 用于错误，在所有解决方案上运行测试套件，我喜欢计划成真的时刻

    *   零表示成功，入门

### F

*   f-string 用于格式化输出，方案 3：使用 str.count()，使用 for 循环迭代序列

*   工厂函数，介绍命名元组



*   `False` (0)，解决方案 6：使用 `map()` 函数并对布尔值求和，解决方案 2：编写手动解决方案

*   FASTA 格式

    *   关于，使用 Biopython 解析 FASTA，FASTQ 记录的结构

    *   迭代空文件时出错，使用 K-mer 查找所有子序列

    *   与 FASTQ 比较，FASTQ 记录的结构

        *   （另请参阅创建的 FASTX 程序）

    *   文件扩展名，解决方案 1：使用正则表达式，猜测文件格式

    *   查找最长共享子序列，查找最长共享子序列：查找 K-mer、编写函数和使用二分搜索

    *   查找序列重叠，查找重叠

    *   查找最短序列，在 FASTA 文件中查找最短序列

    *   GC 含量测定，使用 Biopython 解析 FASTA

    *   使用 `Bio.SeqIO` 解析，使用 Biopython 解析 FASTA，查找重叠，在 FASTA 文件中查找最短序列

    *   序列文件检查

        *   关于，Seqmagique：创建和格式化报告

        *   分析序列文件，使用 Seqmagick 分析序列文件

        *   文件大小比较，使用 MD5 哈希检查文件

        *   用于检查文件的 MD5 哈希，使用 MD5 哈希检查文件-使用 MD5 哈希检查文件

        *   `Seqmagick info` 命令，使用 Seqmagick 分析序列文件

        *   Seqmagick 安装，使用 Seqmagick 分析序列文件

        *   Seqmagick 工具 URL，Seqmagique：创建和格式化报告

    *   序列记录，使用 Biopython 解析 FASTA

    *   用于蛋白质序列的 UniProt 站点，在命令行上下载序列文件

*   FASTQ 序列格式

    *   关于，FASTQ 记录的结构-FASTQ 记录的结构

    *   与 FASTA 比较，FASTQ 记录的结构

        *   （另请参阅创建的 FASTX 程序）

    *   文件扩展名，猜测文件格式

    *   使用 `grep` 分析，FASTQ 记录的结构

*   创建的 FASTX grep

    *   关于 FASTQ，FASTQ 记录的结构-FASTQ 记录的结构

    *   文件格式确定，猜测文件格式，根据文件扩展名猜测文件格式

    *   入门，入门

    *   采样器

        *   关于子采样序列文件，FASTX Sampler：随机子采样序列文件

        *   合成的 FASTA 输入文件，入门

            *   （另请参阅通过马尔可夫链合成 DNA）

        *   入门，入门

        *   非确定性采样，非确定性采样

        *   程序参数，查看程序参数

        *   定义的程序参数，定义参数

        *   解决方案 1 常规文件输入，解决方案 1：读取常规文件

        *   解决方案 2 压缩文件输入，解决方案 2：读取大量压缩文件

        *   构建程序结构，构建程序结构

    *   解决方案，解决方案-归约布尔值

        *   用于布尔值的 `all()` 函数，我喜欢计划成真的时刻，归约布尔值

        *   用于布尔值的 `any()` 函数，我喜欢计划成真的时刻，归约布尔值

        *   标志的位操作，组合正则表达式搜索标志-组合正则表达式搜索标志

        *   文件格式确定，根据文件扩展名猜测文件格式

        *   `main()`，我喜欢计划成真的时刻

*   斐波那契数列

    *   关于，创建斐波那契数列：编写、测试和基准测试算法

    *   关于命令式方法，创建斐波那契数列：编写、测试和基准测试算法，命令式方法，解决方案 1：使用列表作为栈的命令式解决方案

    *   创建的闭包，解决方案 1：使用列表作为栈的命令式解决方案，解决方案 3：使用递归和记忆化

    *   描述性错误消息，入门

    *   执行后的退出值，入门

    *   入门，入门

    *   用于斐波那契数列的列表，命令式方法

    *   列表负索引，命令式方法

    *   记忆化，解决方案 3：使用递归和记忆化

    *   参数范围检查，入门

    *   解决方案 1 列表作为栈，解决方案 1：使用列表作为栈的命令式解决方案-解决方案 2：创建生成器函数

    *   解决方案 2 生成器函数，解决方案 2：创建生成器函数-解决方案 2：创建生成器函数

    *   解决方案 3 使用递归，解决方案 3：使用递归和记忆化-解决方案 3：使用递归和记忆化

    *   解决方案基准测试，基准测试解决方案

    *   测试，测试好的、坏的和丑陋的

    *   自动化测试，在所有解决方案上运行测试套件-在所有解决方案上运行测试套件

*   文件扩展名，解决方案 1：使用正则表达式，猜测文件格式

    *   文本文件分隔符确定，解决方案

*   用于匹配模式的文件通配符，在所有解决方案上运行测试套件

*   文件输入

    *   `<`（重定向输入），入门

    *   压缩文件，解决方案 2：读取大量压缩文件




*   可选的位置参数，入门指南
*   `path` 模块，创建输出文件名，方案 1：使用正则表达式
*   将文件读入列表，在 FASTA 文件中查找最短序列
    *   内存问题，在 FASTA 文件中查找最短序列
*   序列文件子采样，方案 1：读取常规文件
    *   压缩文件输入，方案 2：读取大量压缩文件
*   四核苷酸频率，从命令行或文件读取输入
*   验证文件参数，使用 `argparse.FileType()` 验证文件参数，入门指南
*   通过重定向输出 (`>`) 进行文件输出，使用 STDOUT、STDERR 和日志管理运行时消息，入门指南
*   文件句柄
    *   捕获 STDOUT 和 STDERR，使用 STDOUT、STDERR 和日志管理运行时消息
    *   Unix 中的 `/dev/null`，方案 2：创建 `count()` 函数并添加单元测试
    *   存放输出文件的目录，打开输出文件
    *   模拟文件句柄，方案 1：使用 `tabulate()` 进行格式化
    *   `open()` 函数，从命令行或文件读取输入
    *   作为参数，使用 `argparse.FileType()` 验证文件参数
*   `FileType()` 用于验证文件参数，使用 `argparse.FileType()` 验证文件参数
*   `filter()` 函数
    *   文件名过滤，在所有解决方案上运行测试套件
    *   GC 含量测定，方案 5：使用 `filter()` 函数
    *   汉明距离测定，方案 6：使用 `filter()` 函数
*   `find()` 函数，查找子序列
    *   查找相似序列，方案 1：使用 `str.find()` 方法
    *   起始位置，查找子序列
*   查找相似序列（参见序列相似性）
*   有限状态机 (FSM)
    *   马尔可夫过程，理解马尔可夫链
    *   正则表达式，编写正则表达式以查找模体，方案 3：使用正则表达式
*   标志
    *   `--debug` 选项，入门指南
    *   单破折号与双破折号，定义可选参数
    *   短标志名与长标志名，定义可选参数
*   `flake8` 代码检查工具以捕获错误，查找代码错误的工具
    *   `pytest` 扩展，编写和验证解决方案
*   浮点返回值，方案 2：类型注解和单元测试
*   for 循环
    *   `_`（丢弃变量），方案 1：使用列表作为栈的命令式解决方案
    *   迭代输入文件，迭代输入文件，使用 K-mer 查找所有子序列
    *   迭代字符串，方案 1：迭代并计算字符串中的字符
    *   列表推导式，方案 3：使用列表推导式
*   将书籍代码和测试分叉到仓库，获取代码和测试
    *   上游源，获取代码和测试
*   字符串的 `format()` 函数，方案 2：创建 `count()` 函数并添加单元测试，使用 for 循环迭代序列
*   自动格式化代码，编写和验证解决方案
*   格式化表格
    *   `rich` 模块，方案 2：使用 `rich` 进行格式化
    *   `tabulate()`，方案 1：使用 `tabulate()` 进行格式化
*   开放阅读框中的移码，在每个阅读框内翻译蛋白质
*   富兰克林，罗莎琳德，结构
*   弗里德，杰弗里，方案 2：使用 `re.sub()`
*   `fst()` 获取第一个元组元素，方案 2：编写手动解决方案，方案 1：使用 `zip()` 和 `enumerate()` 函数
*   函数式编程 (FP)
    *   函数式编程 HOWTO
        *   迭代器，迭代反转的字符串
        *   Python 适合 FP，编程风格：为何我避免 OOP 和异常
    *   程序中函数的顺序，方案 2：创建 `count()` 函数并添加单元测试
    *   纯函数与 OOP，编程风格：为何我避免 OOP 和异常
*   函数
    *   关于，编程风格：为何我避免 OOP 和异常
    *   关于 OOP，编程风格：为何我避免 OOP 和异常
    *   匿名函数，在所有解决方案上运行测试套件
    *   创建闭包，方案 1：使用列表作为栈的命令式解决方案，方案 3：使用递归和记忆化
    *   创建 `count()`，方案 2：创建 `count()` 函数并添加单元测试-方案 2：创建 `count()` 函数并添加单元测试
    *   装饰器函数，方案 3：使用递归和记忆化
    *   工厂函数，介绍命名元组
        *   名称的 TitleCase，介绍命名元组
    *   用于斐波那契数列的生成器，方案 2：创建生成器函数-方案 2：创建生成器函数
        *   `yield` 暂停函数，方案 2：创建生成器函数
    *   `get_args()`，使用 `argparse`
        *   （另请参阅 `get_args()`）
    *   HOF（高阶函数），方案 3：使用递归和记忆化
    *   由内而外测试，运行程序以测试输出
    *   `lambda` 关键字，在所有解决方案上运行测试套件
    *   惰性函数，迭代反转的字符串，方案 2：创建生成器函数
    *   `main()`，使用 `argparse`，方案 2：添加单元测试
    *   名称导致内置函数被遮蔽，入门指南
    *   小写命名约定，计算核苷酸




### G

*   GC 含量测定

    *   概述，计算 GC 含量：解析 FASTA 并分析序列，寻找汉明距离：计算点突变

    *   输入的 FASTA 格式，使用 Biopython 解析 FASTA

        *   遍历记录，使用 for 循环遍历序列

        *   使用 `Bio.SeqIO` 解析，使用 Biopython 解析 FASTA

    *   输入

        *   文件输入，入门-入门

        *   标准输入，入门-入门

        *   标准输出管道传输到标准输入，入门

    *   格式化数字输出，使用 for 循环遍历序列，方案 2：类型注解和单元测试

    *   方案 1 使用列表，方案 1：使用列表-方案 1：使用列表

        *   `sorted()` 函数，方案 1：使用列表，方案 1：使用列表

    *   方案 2 类型注解和单元测试，方案 2：类型注解和单元测试-方案 2：类型注解和单元测试

    *   方案 3 运行最大值，方案 3：维护一个运行最大值变量

        *   可扩展，方案 3：维护一个运行最大值变量

    *   方案 4 带守卫的列表推导式，方案 4：使用带守卫的列表推导式

    *   方案 5 `filter()`，方案 5：使用 filter() 函数

    *   方案 6 `map()` 和布尔值求和，方案 6：使用 map() 函数并对布尔值求和

    *   方案 7 正则表达式，方案 7：使用正则表达式查找模式

    *   方案 8 `SeqRecord` 输入，方案 8：一个更复杂的 find_gc() 函数

    *   方案基准测试，基准测试

*   GenBank URL，使用 MD5 哈希值检查文件

*   斐波那契数列的生成器函数，方案 2：创建一个生成器函数-方案 2：创建一个生成器函数

    *   生成器作为迭代器，方案 2：创建一个生成器函数

        *   `itertools.islice()`，方案 2：创建一个生成器函数

    *   yield 暂停函数，方案 2：创建一个生成器函数

        *   yield 值，而非返回值，方案 2：创建一个生成器函数

*   字典的 `get()` 方法，方案 4：使用字典统计所有字符

*   `get_args()`

    *   `main()` 调用，使用 argparse

    *   可选参数，定义可选参数

    *   返回动态生成的对象，使用 argparse

    *   DNA 的反向互补，解决方案

*   纪伯伦，卡里尔，重构

*   Git

    *   克隆书籍代码和测试仓库，获取代码和测试

    *   复刻到自己的仓库，获取代码和测试

        *   上游源，获取代码和测试

*   GitHub

    *   克隆书籍代码和测试，获取代码和测试

    *   复刻书籍代码和测试，获取代码和测试

        *   上游源，获取代码和测试

    *   书籍补充材料，使用代码示例

*   全球海洋采样考察 (GOS)

    *   与序列关联的 BLAST 命中，使用 csvkit 和 csvchk

    *   URL，BLAST 简介

*   GNU C 编译器，使用 make 编译 C 程序

*   GNU Make 手册，延伸阅读

*   格雷厄姆-卡明，约翰，延伸阅读

*   Python 中的图，方案 2：使用图查找所有路径-方案 2：使用图查找所有路径

    *   从重叠 k-mer 构建 De Bruijn 图，方案 2：使用图查找所有路径

    *   有向无环图，方案 2：使用图查找所有路径

        *   Makefile 创建，Makefile 创建 DAG

    *   方向性，方案 2：使用图查找所有路径

    *   Graphviz 工具，方案 2：使用图查找所有路径

    *   序列重叠图（参见重叠图）

*   Graphviz 绘图工具，方案 2：使用图查找所有路径

    *   Dot 语言格式，方案 2：使用图查找所有路径

*   `grep`，使用 grep 在文件中查找行

    *   FASTQ 记录，FASTQ 记录的结构

*   守卫，方案 4：使用带守卫的列表推导式

### H

*   汉明距离测定

    *   概述，寻找汉明距离：计算点突变

    *   关于 BLAST 序列比较，BLAST 简介

    *   入门，入门

    *   遍历两个字符串的字符，遍历两个字符串的字符

    *   方案 1 遍历并计数，方案 1：遍历并计数




### I

*   `id()` 函数，方案 1：使用字典构建 RNA 密码子表

*   单位元，方案 1：使用字典构建 RNA 密码子表

*   IDE（集成开发环境）
    *   概述，使用命令行并安装 Python
    *   克隆本书代码和测试仓库，获取代码和测试
        *   安装模块，安装模块
    *   格式化代码，编写并验证解决方案

*   `if` 和 `elif` 决策树，统计核苷酸
    *   守卫条件，方案 4：使用带守卫条件的列表推导式
    *   DNA 的反向互补链，创建决策树

*   `import` 语句
    *   `argparse` 模块，使用 argparse
    *   从 `collections` 模块导入 `namedtuple`，介绍命名元组

*   `in` 运算符，查找子序列

*   递增 (`+=`)，统计核苷酸

*   字符串的 `index()` 方法，查找子序列
    *   查找开放阅读框，方案 1：使用 `str.index()` 函数
    *   查找相似序列，方案 2：使用 `str.index()` 方法
    *   起始位置，查找子序列

*   程序输入
    *   `<`（重定向输入），入门
    *   命令行或文件，入门，从命令行或文件读取输入
    *   `/dev/null` 文件句柄，方案 2：创建 `count()` 函数并添加单元测试
    *   模拟宏基因组，非确定性采样
    *   多个文件，入门
        *   迭代输入文件，迭代输入文件
        *   参数，定义程序参数
        *   验证文件参数，使用 `argparse.FileType()` 验证文件参数
    *   Rosalind.info 网站，入门，从命令行或文件读取输入
    *   `SeqRecord` 对象，方案 8：更复杂的 `find_gc()` 函数
    *   序列文件子采样，FASTX Sampler：随机子采样序列文件
        *   （另见序列文件子采样）
    *   STDIN，入门-入门

*   由内向外测试，运行程序以测试输出

*   安装
    *   本书代码和测试，获取代码和测试
        *   技术问题或故障，使用代码示例
    *   下载 Python，使用命令行并安装 Python
    *   模块和工具，安装模块
    *   用于创建新程序的 `new.py`，安装 `new.py` 程序，使用 `new.py` 创建程序
    *   `pylint` 和 `mypy` 初始化文件，安装模块，使用命名元组表示参数

*   整数 (`int`)
    *   布尔值作为整数，方案 6：使用 `map()` 函数并对布尔值求和，方案 2：编写手动解决方案
    *   限制，使用模乘法避免溢出
        *   模乘法，使用模乘法避免溢出
    *   用于类型转换的 `map()`，方案 1：使用列表
    *   用整数表示核苷酸，方案 6：使用 `collections.defaultdict()`
    *   `re.IGNORECASE` 作为整数，组合正则表达式搜索标志
    *   `sorted()` 函数，方案 1：使用列表，方案 1：使用列表

*   集成测试，运行程序以测试输出

*   用于模拟文件句柄的 `io.StringIO()`，方案 1：使用 `tabulate()` 进行格式化

*   `isinstance()` 函数，方案 4：使用字典统计所有字符

*   可迭代对象
    *   逐个访问集合元素，迭代反转字符串
    *   `Counter()` 作用于可迭代对象，方案 7：使用 `collections.Counter()`





### I

*   `for` 循环，解决方案 1：迭代并计算字符串中的字符，迭代输入文件
*   `itertools.islice()` 生成列表，解决方案 2：创建生成器函数

*   迭代器，迭代反转字符串
    *   `for` 循环检测耗尽，使用 K-mer 查找所有子序列
    *   `itertools.islice()` 生成列表，解决方案 2：创建生成器函数

*   `itertools.islice()` 生成列表，解决方案 2：创建生成器函数

*   IUPAC 编码，深入探讨，FASTQ 记录的结构

### J

*   字符串的 `join()` 函数，解决方案 2：创建 count() 函数并添加单元测试，创建输出文件名

*   JSON（JavaScript 对象表示法），使用命令行和安装 Python

*   Jupyter Notebooks，使用命令行和安装 Python

### K

*   K-mer
    *   概述，K-mer 与密码子
    *   计数频率，解决方案 1：计算 K-mer 的频率-解决方案 1：计算 K-mer 的频率
    *   通过字符串切片提取 3-mer，K-mer 与密码子
    *   提取序列中的所有 K-mer，从序列中提取 K-mer
    *   查找所有子序列，使用 K-mer 查找所有子序列
    *   查找相似序列，解决方案 4：使用 K-mer
    *   ML DNA 合成器
        *   加权碱基字典，读取训练文件-读取训练文件
        *   马尔可夫过程，理解马尔可夫链
    *   给定序列中的重叠 K-mer，读取训练文件
    *   序列组装
        *   概述，重叠图：使用共享 K-mer 进行序列组装，按重叠分组序列
        *   由重叠 K-mer 构建的德布鲁因图，解决方案 2：使用图查找所有路径
        *   调试选项，入门
        *   查找重叠，查找重叠
        *   入门，入门
        *   按重叠分组序列，按重叠分组序列-按重叠分组序列
        *   运行时消息日志文件，入门，使用 STDOUT、STDERR 和日志管理运行时消息，使用 STDOUT、STDERR 和日志管理运行时消息
        *   解决方案 1 集合交集，解决方案 1：使用集合交集查找重叠-解决方案 1：使用集合交集查找重叠
        *   解决方案 2 绘制所有路径，解决方案 2：使用图查找所有路径-解决方案 2：使用图查找所有路径
    *   子序列作为 K-mer，查找子序列

*   Karlton, Phil，迭代输入文件

*   字典的 `KeyError`，解决方案 4：使用字典计算所有字符

*   字典的键（参见字典）

### L

*   `lambda` 关键字，在所有解决方案上运行测试套件
    *   赋值给变量，解决方案 8：使用 starmap() 和 operator.ne() 函数
    *   汉明距离判定，解决方案 6：使用 filter() 函数，解决方案 7：使用 map() 函数与 zip_longest()，解决方案 8：使用 starmap() 和 operator.ne() 函数

*   惰性函数
    *   `filter()`，解决方案 5：使用 filter() 函数
    *   `islice()`，解决方案 2：创建生成器函数
    *   `reversed()`，迭代反转字符串
    *   `zip()`，解决方案 3：使用 zip() 函数

*   惰性对象积对象，创建列表的乘积

*   字符串的 `len()` 函数，解决方案 3：使用 str.count()

*   用于捕获代码错误的代码检查工具，查找代码错误的工具
    *   格式导致失败，编写和验证解决方案
    *   变量从未使用，解决方案 1：使用列表作为栈的命令式解决方案

*   带 Docker 的 Linux 虚拟机，使用命令行和安装 Python
    *   `md5sum` 用于哈希，使用 MD5 哈希检查文件

*   列表推导式
    *   概述，解决方案 3：使用列表推导式
    *   查找相似序列，解决方案 3：纯函数式方法
    *   守卫，解决方案 4：使用带守卫的列表推导式
    *   汉明距离判定，解决方案 5：使用列表推导式
    *   将文件读入列表，查找 FASTA 文件中的最短序列
    *   DNA 的反向互补，解决方案 3：使用列表推导式
    *   字符串值转整数，解决方案 1：使用列表
    *   将 mRNA 翻译为蛋白质，解决方案 3：另一个函数和列表推导式

*   用于目录内容的 `listdir()`，在所有解决方案上运行测试套件

*   列表
    *   数组与列表，解决方案 1：使用列表
    *   连接在一起，解决方案 1：计算 K-mer 的频率
    *   `enumerate()` 函数，解决方案 4：使用 K-mer
    *   斐波那契数列，命令式方法
        *   负索引，命令式方法
    *   `help(list)` 获取文档，介绍命名元组
    *   `in` 运算符，查找子序列
    *   `itertools.islice()` 生成列表，解决方案 2：创建生成器函数
    *   幺半群，解决方案 1：使用字典表示 RNA 密码子表
    *   列表的乘积，创建列表的乘积-通过模乘法避免溢出
    *   字符串切片提取密码子，K-mer 与密码子
    *   类型不应混合，解决方案 1：使用列表
    *   基于零的索引，介绍命名元组




### M

*   运行时消息的日志文件，入门指南，使用 STDOUT、STDERR 和日志记录管理运行时消息-使用 STDOUT、STDERR 和日志记录管理运行时消息
    *   文档，使用 STDOUT、STDERR 和日志记录管理运行时消息
    *   日志级别，使用 STDOUT、STDERR 和日志记录管理运行时消息
*   Makefile 中的逻辑与（`&&`），无目标运行
*   最长公共子序列
    *   关于，寻找最长公共子序列：寻找 K-mer、编写函数与使用二分查找
    *   入门指南，入门指南
    *   FASTA 文件中的最短序列，在 FASTA 文件中寻找最短序列
    *   解决方案 1：K-mer 频率，解决方案 1：统计 K-mer 频率-解决方案 1：统计 K-mer 频率
    *   解决方案 2：二分查找加速，解决方案 2：使用二分查找加速-解决方案 2：使用二分查找加速
*   正则表达式中的前瞻断言，解决方案 5：使用正则表达式查找重叠模式，解决方案 3：使用正则表达式
*   大小写转换功能，进阶学习
*   `lru_cache()`（最近最少使用缓存），解决方案 3：使用递归和记忆化
*   `ls` 命令列出目录内容，理解 $PATH 并安装命令行程序

### M

*   机器学习（ML）
    *   关于马尔可夫链，DNA 合成器：使用马尔可夫链创建合成数据-理解马尔可夫链
        *   马尔可夫过程，理解马尔可夫链
    *   生成序列，生成序列
    *   入门指南，入门指南
    *   随机种子详解，理解随机种子
    *   读取训练文件，读取训练文件
    *   解决方案，解决方案-解决方案
    *   构建程序结构，构建程序结构
    *   测试套件，构建程序结构
*   Macintosh 终端用于命令行，使用命令行并安装 Python
*   `main()` 函数，使用 argparse，解决方案 2：添加单元测试
*   Makefile
    *   关于 make 程序，使用 make 记录命令和创建工作流
    *   关于 Makefile，Makefile 是配方，使用 make 编译 C 程序
    *   clean Makefile 用于删除文件，使用 make 编译 C 程序
    *   编译 C 程序，使用 make 编译 C 程序-使用 make 编译 C 程序
    *   创建的有向无环图，Makefile 创建 DAG
    *   逻辑与（`&&`），无目标运行
    *   学习资源，延伸阅读
    *   命令快捷方式，使用 make 作为快捷方式
        *   测试快捷方式，编写并验证解决方案
        *   测试每个解决方案，在所有解决方案上运行测试套件-在所有解决方案上运行测试套件
    *   目标，Makefile 是配方
        *   clean 目标，运行特定目标，无目标运行
        *   未生成新文件，使用 make 编译 C 程序
        *   伪目标，使用 make 编译 C 程序
        *   运行特定目标，运行特定目标
        *   无目标运行，无目标运行
    *   变量，定义变量
    *   工作流，编写工作流
*   《使用 GNU Make 管理项目》（Mecklenburg），延伸阅读
*   `map()` 函数转换，解决方案 1：使用列表
    *   寻找最短序列，在 FASTA 文件中寻找最短序列
    *   翻转字典键值，解决方案 2：扭转乾坤
    *   将 GC 碱基转换为布尔值，解决方案 6：使用 map() 函数并对布尔值求和
    *   确定汉明距离，解决方案 7：结合使用 map() 函数与 zip_longest()
    *   将 mRNA 翻译为蛋白质，解决方案 4：使用 map()、partial() 和 takewhile() 函数进行函数式编程
*   马尔可夫链
    *   关于，DNA 合成器：使用马尔可夫链创建合成数据-理解马尔可夫链
        *   马尔可夫过程，理解马尔可夫链
    *   生成序列，生成序列
    *   入门指南，入门指南
    *   随机种子详解，理解随机种子
    *   读取训练文件，读取训练文件
    *   解决方案，解决方案-解决方案
    *   构建程序结构，构建程序结构
    *   测试套件，构建程序结构
*   《精通正则表达式》（Friedl），解决方案 2：使用 re.sub()
*   《通信的数学理论》（Shannon），理解马尔可夫链
*   `max()` 函数，在 FASTA 文件中寻找最短序列
    *   函数的可选参数（用于应用），解决方案 2：使用二分查找加速
*   McKinney, Wes，使用 pandas 模块解析分隔文本文件
*   MD5 哈希用于校验文件
    *   关于，使用 MD5 哈希校验文件-使用 MD5 哈希校验文件
    *   入门指南，入门指南
    *   解决方案 1：使用 `tabulate()` 格式化，解决方案 1：使用 tabulate() 格式化-解决方案 1：使用 tabulate() 格式化
        *   使用模拟文件句柄的单元测试，解决方案 1：使用 tabulate() 格式化
        *   单元测试放置位置，解决方案 1：使用 tabulate() 格式化




### M

*   方案 2 使用 rich 进行格式化，方案 2：使用 rich 进行格式化
*   使用 `tabulate()` 格式化表格，使用 tabulate() 格式化文本表格
*   Mecklenburg, Robert，延伸阅读
*   记忆化，方案 3：使用递归和记忆化
    *   装饰器函数，方案 3：使用递归和记忆化
    *   `lru_cache()`（最近最少使用缓存），方案 3：使用递归和记忆化
    *   `memoize()` 作为高阶函数，方案 3：使用递归和记忆化
*   内存问题
    *   极其巨大的数字，方案 2：反转节拍
    *   Excel 的限制，BLAST 简介
    *   输入文件分析，非确定性采样
    *   应避免使用 `numpy.prod()`，使用模乘法避免溢出
    *   pandas 数据框，使用 pandas 模块解析分隔文本文件
    *   蛋白质序列，使用模乘法避免溢出
    *   读取文件，在 FASTA 文件中查找最短序列
    *   序列文件子采样，FASTX Sampler：随机子采样序列文件
        *   （另见序列文件子采样）
*   模拟的宏基因组，非确定性采样
*   全球海洋采样考察（GOS）的宏基因组研究，BLAST 简介
*   `min()` 函数，在 FASTA 文件中查找最短序列
*   模乘法，使用模乘法避免溢出
*   取模（`%`），使用模乘法避免溢出
*   幺半群，方案 1：使用字典作为 RNA 密码子表
*   mRNA
    *   关于，将 DNA 转录为 mRNA：突变字符串、读写文件
    *   氨基酸-密码子表，K-mer 和密码子，方案 1：使用字典作为 RNA 密码子表-方案 1：使用字典作为 RNA 密码子表
    *   密码子
        *   氨基酸-密码子表，K-mer 和密码子，方案 1：使用字典作为 RNA 密码子表-方案 1：使用字典作为 RNA 密码子表
        *   由 RNA 碱基序列形成，K-mer 和密码子
        *   从 mRNA 中提取的字符串切片，K-mer 和密码子
    *   从蛋白质推断 mRNA 字符串
        *   关于，从蛋白质推断 mRNA：列表的乘积与归约
        *   入门，入门
        *   内存问题，使用模乘法避免溢出
        *   模乘法，使用模乘法避免溢出
        *   密码子-氨基酸列表的乘积，创建列表的乘积-使用模乘法避免溢出
        *   方案 1 mRNA 密码子表，方案 1：使用字典作为 RNA 密码子表-方案 1：使用字典作为 RNA 密码子表
        *   方案 2 字典翻转，方案 2：反转节拍
        *   方案 3 查找表，方案 3：编码最小信息
    *   k-mer，K-mer 和密码子
    *   开放阅读框，在每个阅读框内翻译蛋白质
        *   阅读中的移码，在每个阅读框内翻译蛋白质
    *   从 DNA 转录（参见将 DNA 转录为 mRNA）
    *   翻译成蛋白质（参见将 mRNA 翻译成蛋白质）
*   `mulmod()` 函数，方案 2：反转节拍
*   多重集数据结构，方案 7：使用 collections.Counter()
*   Musk, Elon，使用 argparse.FileType() 验证文件参数
*   mypy
    *   关于，查找代码错误的工具
    *   导入的文件缺少类型注解，安装模块，方案 5：使用 Bio.Seq
    *   pytest 扩展，编写和验证解决方案
    *   为命名元组添加类型，为命名元组添加类型，使用 NamedTuple 表示参数

### N

*   命名元组数据结构，介绍命名元组-介绍命名元组
    *   关于，介绍命名元组
    *   用于表示参数，使用 NamedTuple 表示参数-使用 NamedTuple 表示参数
    *   导入 `namedtuple` 函数，介绍命名元组
    *   分配给元组字段的名称，介绍命名元组
    *   作为输出，方案 2：类型注解和单元测试
    *   元组不可更改，介绍命名元组，介绍命名元组
    *   为其添加类型，为命名元组添加类型
*   美国国家生物技术信息中心（NCBI）
    *   BLAST 网页界面，BLAST 简介
    *   Candidatus Pelagibacter 基因组，BLAST 简介
    *   nr/nt（非冗余核苷酸）数据库，BLAST 简介
*   用于新 Python 程序的 `new.py`
    *   关于流程，安装 new.py 程序，使用 new.py 创建程序
    *   argparse
        *   `-h` 和 `--help` 标志，使用 new.py 创建程序
        *   使用，使用 argparse-使用 argparse
    *   使用其创建程序，使用 new.py 创建程序-使用 new.py 创建程序
    *   `--force` 标志用于覆盖，定义程序的参数
    *   安装，安装 new.py 程序
    *   用于入门的简化版本，使用 argparse
*   末尾换行符
    *   `print()` 函数添加，方案 1：迭代并计算字符串中的字符，写入输出序列
    *   使用 `rstrip()` 移除，入门
    *   `write()` 方法不添加，写入输出序列
*   Nextflow，其他工作流管理器




### N

*   非确定性采样，非确定性采样
    *   连续均匀分布，非确定性采样
    *   `random.random()` 均匀分布，非确定性采样
*   `None` 值的 `NoneType` 类型，解决方案 4：使用字典统计所有字符
*   非冗余核苷酸 (`nr/nt`) 数据库，BLAST 简介
*   笔记本（Jupyter），使用命令行和安装 Python
*   `nr/nt`（非冗余核苷酸）数据库，BLAST 简介
*   核苷酸计数（参见 GC 含量测定；开放阅读框；四核苷酸频率）
*   `NumPy` 模块
    *   关于，解决方案 1：使用 `tabulate()` 进行格式化
    *   数组，解决方案 1：使用列表
    *   导入，解决方案 1：使用 `tabulate()` 进行格式化
    *   `mean()` 函数，解决方案 1：使用 `tabulate()` 进行格式化
    *   应避免使用 `prod()`，通过模乘法避免溢出
    *   数字列表的乘积，通过模乘法避免溢出
        *   缓冲区溢出，通过模乘法避免溢出

### O

*   OOP（面向对象编程），编程风格：为何我避免使用 OOP 和异常
*   开放阅读框（ORFs）
    *   关于，查找开放阅读框
    *   在蛋白质序列中查找，在蛋白质序列中查找 ORFs
    *   入门，入门
    *   使用 `set()` 收集 ORFs，在蛋白质序列中查找 ORFs
    *   解决方案 1 `str.index()`，解决方案 1：使用 `str.index()` 函数
    *   解决方案 2 `str.partition()`，解决方案 2：使用 `str.partition()` 函数
    *   解决方案 3 正则表达式，解决方案 3：使用正则表达式
    *   翻译每个阅读框内的蛋白质，翻译每个阅读框内的蛋白质
        *   阅读中的移码，翻译每个阅读框内的蛋白质
*   `open()` 函数
    *   小型输入文件，从命令行或文件读取输入
    *   文本或原始字节，打开输出文件
    *   写入、读取、追加，打开输出文件
        *   日志文件，使用 STDOUT、STDERR 和日志记录管理运行时消息
*   `operator.ne` (`!=`)，解决方案 8：使用 `starmap()` 和 `operator.ne()` 函数
*   运算符，解决方案 8：使用 `starmap()` 和 `operator.ne()` 函数
*   `or`，按位或 (`|`)，组合正则表达式搜索标志
*   `ord()` 函数，解决方案 4：使用 `str.translate()`
*   `os` 模块
    *   通过 `listdir()` 获取目录内容，在所有解决方案上运行测试套件
    *   `makedirs`，使用 Python 下载序列文件
    *   输出到目录中的文件，创建输出文件名
    *   `path.basename`，创建输出文件名，解决方案 1：使用正则表达式
    *   `path.dirname`，创建输出文件名
    *   `path.splitext`，解决方案 1：使用正则表达式
    *   从文件读取输入，从命令行或文件读取输入
*   程序输出
    *   `>` 重定向输出，使用 STDOUT、STDERR 和日志记录管理运行时消息，入门
    *   `csv.DictWriter`，解决方案 2：使用 `csv.DictWriter()` 写入输出文件
    *   存放输出的目录，将 DNA 转录为 mRNA：突变字符串、读写文件-写入输出序列
    *   格式化数字，使用 `for` 循环迭代序列，解决方案 2：类型注解和单元测试
    *   C 语言的 Hello World，使用 `make` 编译 C 程序
    *   NCBI BLAST，使用 `csvkit` 和 `csvchk`
    *   `pprint()` 函数（美观打印），在所有解决方案上运行测试套件
    *   `print`（参见 `print()` 函数）
    *   使用 `rich` 格式化表格，解决方案 2：使用 `rich` 进行格式化
    *   序列文件检查，Seqmagique：创建和格式化报告
        *   （另请参见 Seqmagick 工具）
    *   STDOUT，写入输出序列，入门，使用 STDOUT、STDERR 和日志记录管理运行时消息
    *   使用 `tabulate()` 格式化表格，使用 `tabulate()` 格式化文本表格，解决方案 1：使用 `tabulate()` 进行格式化-解决方案 1：使用 `tabulate()` 进行格式化
    *   测试输出，运行程序以测试输出-统计核苷酸
*   由外向内测试，运行程序以测试输出
*   重叠图
    *   关于，重叠图：使用共享 K-mer 进行序列组装
    *   关于图，重叠图：使用共享 K-mer 进行序列组装
        *   （另请参见 Python 中的图）
    *   关于序列组装器，按重叠对序列进行分组
    *   查找重叠，查找重叠
    *   入门，入门
        *   调试选项，入门
    *   按重叠对序列进行分组，按重叠对序列进行分组-按重叠对序列进行分组
    *   运行时消息的日志文件，入门，使用 STDOUT、STDERR 和日志记录管理运行时消息-使用 STDOUT、STDERR 和日志记录管理运行时消息
        *   文档，使用 STDOUT、STDERR 和日志记录管理运行时消息
        *   日志级别，使用 STDOUT、STDERR 和日志记录管理运行时消息
    *   解决方案 1 集合交集，解决方案 1：使用集合交集查找重叠-解决方案 1：使用集合交集查找重叠
    *   解决方案 2 使用图查找所有路径，解决方案 2：使用图查找所有路径-解决方案 2：使用图查找所有路径

### P

*   DNA 的回文序列，定位限制性酶切位点：使用、测试和共享代码




## pandas 模块解析分隔文本

- 使用 pandas 模块解析分隔文本文件
- 使用 pandas 模块解析分隔文本文件

### blastomatic 程序输入与输出

- 方案 3：使用 pandas 读写文件

### 存储整个文件的数据框

- 使用 pandas 模块解析分隔文本文件

### 导入

- 使用 pandas 模块解析分隔文本文件

### 连接元数据与数据框

- 方案 4：使用 pandas 连接文件

### 参数

### 输入文件，输出目录

- 定义程序参数

### 可选参数

- 定义可选参数

### 位置参数

- 定义一个或多个必需的位置参数

### 范围检查

- 入门

### 序列文件子采样

- 回顾程序参数

#### 已定义的参数

- 定义参数

## 用于正则表达式捕获组的圆括号

- 方案 5：使用正则表达式查找重叠模式
- 方案 3：使用正则表达式

## `partial()` 用于部分应用函数

- 在所有方案上运行测试套件

### 将 mRNA 翻译为蛋白质

- 方案 4：使用 `map()`、`partial()` 和 `takewhile()` 函数进行函数式编程

## `partition()` 将字符串分割成部分

- 方案 2：使用 `str.partition()` 函数

## `PATH` 环境变量

- 方案 1：使用 `zip()` 和 `enumerate()` 函数
- 理解 `$PATH` 并安装命令行程序
- 理解 `$PATH` 并安装命令行程序

## `path` 模块

- 创建输出文件名

## Pegasus

- 其他工作流管理器

## 权限被拒绝

- 入门

## `pip` 包安装器

### `csvchk`

- 使用 csvkit 和 csvchk

### `csvkit` 模块

- 使用 csvkit 和 csvchk

### `seqmagick`

- 使用 Seqmagick 分析序列文件

## 管道 (`|`) 将 STDOUT 重定向到 STDIN

- 入门

## 正向先行断言

- 方案 5：使用正则表达式查找重叠模式

## `pprint()` 函数（美观打印）

- 在所有方案上运行测试套件

## `print()` 函数

### 参数

- 使用 argparse

### `end` 选项

- 统计核苷酸
- 写入输出序列

### FASTA 序列记录

- 使用 Biopython 解析 FASTA

### 格式化输出

- 方案 2：创建 `count()` 函数并添加单元测试

#### f-string

- 方案 3：使用 `str.count()`
- 使用 `for` 循环迭代序列

### 以空格分隔的多个值

- 统计核苷酸

### 末尾换行符

- 方案 1：迭代并统计字符串中的字符
- 写入输出序列

#### 更改 `end` 选项

- 统计核苷酸
- 写入输出序列

### 默认输出到 STDOUT

- 使用 STDOUT、STDERR 和日志记录管理运行时消息

### 跟踪程序进度

- 方案 2：使用二分查找加速

### 变量

- 介绍命名元组
- 方案 1：迭代并统计字符串中的字符

## `prod()` 函数

### `math.prod()` 处理大数

- 使用模乘法避免溢出

### 应避免使用 `numpy.prod()`

- 使用模乘法避免溢出

## 乘积对象

- 创建列表的乘积

## `product()` 函数

- 方案 1：使用集合交集查找重叠
- 创建列表的乘积

## 程序员美德

- 方案

## Programming Perl (Christiansen et al.)

- 方案

## 蛋白质

### 氨基酸–密码子表

- K-mer 和密码子
- 方案 1：使用字典作为 RNA 密码子表
- 方案 1：使用字典作为 RNA 密码子表

### 密码子翻译为

- 翻译密码子

#### （另见将 mRNA 翻译为蛋白质）

### 查找具有基序的序列

#### 关于

- 查找蛋白质基序：获取数据并使用正则表达式

#### 命令行下载序列

- 在命令行下载序列文件
- 在命令行下载序列文件

#### 入门

- 入门

#### Prosite 数据库

- 编写正则表达式以查找基序

#### Python 下载序列

- 使用 Python 下载序列文件
- 使用 Python 下载序列文件

#### 用于查找基序的正则表达式

- 编写正则表达式以查找基序

#### 方案 1 正则表达式

- 方案 1：使用正则表达式
- 方案 1：使用正则表达式

#### 方案 2 手动查找

- 方案 2：编写手动解决方案
- 方案 2：编写手动解决方案

#### UniProt 站点

- 在命令行下载序列文件

### 从蛋白质推断的 mRNA 字符串

#### 关于

- 从蛋白质推断 mRNA：列表的乘积与归约

#### 入门

- 入门

#### 内存问题

- 使用模乘法避免溢出

#### 模乘法

- 使用模乘法避免溢出

#### 密码子–氨基酸列表的乘积

- 创建列表的乘积
- 使用模乘法避免溢出

#### 方案 1 mRNA 密码子表

- 方案 1：使用字典作为 RNA 密码子表
- 方案 1：使用字典作为 RNA 密码子表

#### 方案 2 字典翻转

- 方案 2：反转字典

#### 方案 3 查找表

- 方案 3：编码最小信息

### 开放阅读框（参见开放阅读框）





## 蛋白质信息的 Prosite 数据库
编写正则表达式以查找模体

## 用于蛋白质序列的 UniProt 站点
在命令行上下载序列文件

*   命令行下载，在命令行上下载序列文件-在命令行上下载序列文件
*   Python 下载，使用 Python 下载序列文件-使用 Python 下载序列文件

## 用于勾勒程序的伪代码
使用伪代码勾勒程序

## 纯函数
编程风格：我为何避免面向对象编程和异常

## 使用 PyCharm 克隆 GitHub 仓库
获取代码和测试

*   虚拟环境可选，获取代码和测试

## pylint
用于查找代码中错误的工具

*   变量名错误，安装模块
*   与 flake8 结合使用，用于查找代码中错误的工具
*   继承了 X，而 X 不是一个类，使用 NamedTuple 表示参数
*   pytest 扩展，编写和验证解决方案
*   公共方法过少，使用 NamedTuple 表示参数

## pytest 工具
*   关于，前言，入门，解决方案 1：使用 tabulate()进行格式化
*   `--cache-clear`选项以强制测试，编写和验证解决方案
*   pylint、flake8、mypy 的扩展，编写和验证解决方案
*   四核苷酸频率，入门，测试你的程序-测试你的程序，运行程序以测试输出
*   `-v`标志用于详细输出，测试你的程序，运行程序以测试输出
*   `-x`标志用于在第一个失败的测试处停止，测试你的程序，运行程序以测试输出

### Python
*   关于，前言
*   关于面向对象编程，编程风格：我为何避免面向对象编程和异常
*   别名，解决方案 1：使用 tabulate()进行格式化，使用 pandas 模块解析分隔文本文件
*   `argparse`一个标准模块，使用 argparse
*   最佳实践，前言，我为何写这本书？
    *   （另见最佳实践）
*   字节码缓存，基准测试解决方案
*   编译，使用 argparse
*   缺少常量声明，介绍命名元组
*   使用`new.py`创建程序，安装 new.py 程序，使用 new.py 创建程序
*   数据分析书籍，使用 pandas 模块解析分隔文本文件
*   下载 Python，使用命令行和安装 Python
    *   书籍代码和测试，获取代码和测试
    *   安装模块和工具，安装模块
    *   用于新程序的`new.py`，安装 new.py 程序，使用 new.py 创建程序
    *   pylint 和 mypy 初始化文件，安装模块
*   函数式编程在线指南，编程风格：我为何避免面向对象编程和异常
*   安装 Python 程序，理解$PATH 并安装命令行程序
*   整数限制，使用模乘法避免溢出
*   交互式解释器（REPL），用于查找代码中错误的工具
*   代码检查工具 pylint，用于查找代码中错误的工具
*   名称导致内置函数被遮蔽，入门
*   命名约定，介绍命名元组，计算核苷酸
*   程序执行与被导入，使用 argparse
    *   `__name__`，解决方案 2：添加单元测试
*   程序也是模块，解决方案 2：添加单元测试
    *   `__name__`，解决方案 2：添加单元测试
*   `PYTHONPATH`环境变量，解决方案 1：使用 zip()和 enumerate()函数
*   用于执行的 shebang（`#!`），使用 argparse
*   字符串连接，解决方案 1：使用 str.replace()，解决方案 3：使用正则表达式
    *   如果存在逗号则为元组，解决方案 3：使用正则表达式
*   使用元组表示记录，介绍命名元组
*   Python 版本，使用命令行和安装 Python，理解$PATH 并安装命令行程序
*   Python 之禅，结构
*   基于零的索引，介绍命名元组

## Python 数据科学手册（VanderPlas）
使用 pandas 模块解析分隔文本文件

## 利用 Python 进行数据分析（McKinney）
使用 pandas 模块解析分隔文本文件

## PYTHONPATH 环境变量
解决方案 1：使用 zip()和 enumerate()函数

### R

## 随机数生成器（RNG）
理解随机种子

## random()函数
*   `choice()`，理解随机种子
*   `getstate()`，生成序列
*   `random()`，非确定性采样
*   `seed()`，理解随机种子，生成序列，非确定性采样
*   `setstate()`，生成序列

## range()函数
*   倒计数，从序列中提取 K-mer
*   通过其进行迭代，命令式方法
*   与`random()`一起使用，理解随机种子

## re（参见正则表达式）

## 用于小文件的 read()函数
从命令行或文件读取输入

## 递归





*   二分查找，方案 2：使用二分查找加速-方案 2：使用二分查找加速
*   斐波那契数列，方案 3：使用递归和记忆化-方案 3：使用递归和记忆化
*   记忆化，方案 3：使用递归和记忆化
    *   装饰器函数，方案 3：使用递归和记忆化
    *   `lru_cache()`（最近最少使用缓存），方案 3：使用递归和记忆化
*   将值序列归约为单个值，方案 1：使用字典实现 RNA 密码子表
*   重构程序，运行程序以测试输出
    *   DNA 的反向互补，重构
*   正则表达式（regexes）
    *   概述，方案 2：使用 re.sub()
    *   跨行匹配，方案 3：使用正则表达式
    *   捕获组，方案 5：使用正则表达式查找重叠模式，方案 3：使用正则表达式
    *   字符类模式，方案 7：使用正则表达式查找模式
    *   `compile()` 函数，编写正则表达式以查找基序，组合正则表达式搜索标志
    *   文件通配符与正则表达式的复杂性，在所有方案上运行测试套件
    *   `findall()`，方案 7：使用正则表达式查找模式，查找子序列，方案 3：使用正则表达式
    *   `finditer()`，查找子序列，方案 5：使用正则表达式查找重叠模式，编写正则表达式以查找基序
    *   有限状态机，编写正则表达式以查找基序，方案 3：使用正则表达式
    *   GC 含量测定，方案 7：使用正则表达式查找模式
    *   `grep`，使用 grep 查找文件中的行
        *   FASTQ 记录，FASTQ 记录的结构
    *   `help(re)` 获取文档，方案 7：使用正则表达式查找模式
    *   `IGNORECASE` 标志，当计划顺利实施时
    *   前瞻断言，方案 5：使用正则表达式查找重叠模式，方案 3：使用正则表达式
    *   《精通正则表达式》一书，方案 2：使用 re.sub()
    *   混合大小写字符串，组合正则表达式搜索标志
    *   开放阅读框，方案 3：使用正则表达式
    *   查找到的重叠模式，方案 5：使用正则表达式查找重叠模式
    *   蛋白质基序，编写正则表达式以查找基序，方案 1：使用正则表达式-方案 1：使用正则表达式
    *   r-字符串（原始字符串），在所有方案上运行测试套件
    *   组合搜索标志，组合正则表达式搜索标志-组合正则表达式搜索标志
        *   枚举，组合正则表达式搜索标志
    *   `search()` 每次调用都重新编译，编写正则表达式以查找基序
    *   将 DNA 转录为 mRNA，方案 2：使用 re.sub()
*   REPL（读取-求值-打印-循环）
    *   概述，在代码中查找错误的工具
    *   遍历字符串，方案 1：遍历并计算字符串中的字符-计算核苷酸
    *   列表，介绍命名元组
    *   退出，在代码中查找错误的工具
    *   阅读文档，在代码中查找错误的工具
*   字符串的 `replace()` 函数，将 DNA 转录为 mRNA：突变字符串、读写文件，写入输出序列
*   可复现的程序
    *   关于最佳实践，前言，我为什么写这本书？
    *   定义参数，使用 new.py 创建程序
    *   参数文档化和验证，入门
    *   标准，前言
    *   程序提供的文档，入门-使用 new.py 创建程序，方案 3：使用正则表达式
    *   测试提供的文档，方案 5：仅计算所需的碱基，方案 1：使用列表，方案 2：类型注解和单元测试
    *   测试驱动开发，测试驱动开发，编写和验证解决方案
    *   查找错误的工具，在代码中查找错误的工具
*   Python 模块的 `requirements.txt`，安装模块
*   资源
    *   Biopython 库，方案 5：使用 Bio.Seq
    *   GitHub 上的书籍代码和测试，测试驱动开发
        *   克隆命令行，获取代码和测试
        *   补充书籍材料，使用代码示例
    *   FASTA 序列记录，使用 Biopython 解析 FASTA
    *   Python 中的函数式编程，编程风格：我为何避免面向对象和异常
    *   Graphviz 绘图工具，方案 2：使用图查找所有路径
        *   Dot 语言格式，方案 2：使用图查找所有路径
    *   `hyperfine` 基准测试工具，对解决方案进行基准测试
    *   Python 代码检查工具，在代码中查找错误的工具
    *   日志文件文档，使用 STDOUT、STDERR 和日志记录管理运行时消息
    *   make 信息，延伸阅读
    *   《精通正则表达式》（Friedl），方案 2：使用 re.sub()
    *   公共数据仓库 URL，使用 MD5 哈希检查文件





### Python

*   数据分析书籍，使用 pandas 模块解析分隔文本文件
*   下载页面，使用命令行和安装 Python
*   命名约定，统计核苷酸

### Rosalind 14 个编程挑战

*   Rosalind.info 挑战

### 字符串格式化在线指南

*   使用 for 循环迭代序列

### 测试驱动开发书籍

*   测试驱动开发

### UniProt 蛋白质序列网站

*   在命令行上下载序列文件

### 限制性酶切位点

*   关于，定位限制性酶切位点：使用、测试和共享代码
*   查找所有反向互补序列，查找所有反向互补序列
*   通过 k-mer 查找所有子序列，使用 K-mer 查找所有子序列
*   入门，入门
*   解决方案 1 `zip()` 和 `enumerate()`，解决方案 1：使用 zip() 和 enumerate() 函数
*   解决方案 2 `eq()`，解决方案 2：使用 operator.eq() 函数
*   解决方案 3 反向回文序列，解决方案 3：编写 revp() 函数
*   测试，测试程序

### 返回值 (`->`)

*   使用 NamedTuple 表示参数

### DNA 的反向互补序列

*   关于，DNA 的反向互补序列：字符串操作
*   决策树创建，创建决策树，解决方案 1：使用 for 循环和决策树
*   查找所有，查找所有反向互补序列
*   入门，入门
*   迭代反转字符串，迭代反转字符串
    *   迭代器，迭代反转字符串
*   DNA 的回文序列，定位限制性酶切位点：使用、测试和共享代码
*   重构，重构
*   解决方案 1 循环和决策树，解决方案 1：使用 for 循环和决策树
*   解决方案 2 字典查找，解决方案 2：使用字典查找
*   解决方案 3 列表推导式，解决方案 3：使用列表推导式
*   解决方案 4 `str.translate`，解决方案 4：使用 str.translate()
*   解决方案 5 使用 `Bio.Seq`，解决方案 5：使用 Bio.Seq
*   解决方案共享相同的 `get_args()`，解决方案
*   使用 `mypy` 测试，解决方案 5：使用 Bio.Seq

### `reversed()` 函数

*   迭代反转字符串
*   翻转字典键和值，解决方案 2：扭转局面
*   惰性函数，迭代反转字符串
*   返回反向迭代器，迭代反转字符串

### 使用 `rich` 格式化表格

*   解决方案 2：使用 rich 格式化

### Rosalind.info 挑战

*   关于罗莎琳德·富兰克林，结构
*   斐波那契数列描述，创建斐波那契数列：编写、测试和基准测试算法
*   程序输入，入门，从命令行或文件读取输入
*   非规范起始密码子，解决方案 3：使用正则表达式
*   14 个编程挑战的 URL，结构，Rosalind.info 挑战

### `rstrip()` 函数

*   从命令行或文件读取输入，写入输出序列

### 运行时错误

*   查找代码中错误的工具

### 算法运行时增长的大 O 表示法

*   解决方案 2：使用二分查找加速

## S

### 圣埃克苏佩里，安托万·德

*   解决方案 7：使用 collections.Counter()

### 采样，非确定性

*   非确定性采样

### 可扩展性

*   GC 含量测定，解决方案 3：保持运行最大值变量
*   输入文件分析，非确定性采样
    *   （另见内存问题）

### 函数作用域

*   解决方案 1：使用列表作为栈的命令式解决方案

### 搜索，线性与二分

*   解决方案 2：使用二分查找加速
*   二分查找，解决方案 2：使用二分查找加速-解决方案 2：使用二分查找加速

### `Seq` 对象

*   在 FASTA 文件中查找最短序列

### `Seqmagick` 工具

*   关于，Seqmagique：创建和格式化报告
*   分析序列文件，使用 Seqmagick 分析序列文件
*   FASTA 文件的 `info` 命令，使用 Seqmagick 分析序列文件
*   安装，使用 Seqmagick 分析序列文件
    *   URL，Seqmagique：创建和格式化报告

### 创建的 `Seqmagique` 程序

*   关于 md5 哈希，使用 MD5 哈希检查文件-使用 MD5 哈希检查文件
*   关于 `Seqmagick` 工具，Seqmagique：创建和格式化报告
    *   分析序列文件，使用 Seqmagick 分析序列文件
*   关于简单文件检查，使用 MD5 哈希检查文件
*   入门，入门
*   解决方案 1 使用 `tabulate()` 格式化，解决方案 1：使用 tabulate() 格式化-解决方案 1：使用 tabulate() 格式化
    *   使用模拟文件句柄进行单元测试，解决方案 1：使用 tabulate() 格式化
    *   单元测试放置位置，解决方案 1：使用 tabulate() 格式化
*   解决方案 2 使用 `rich` 格式化，解决方案 2：使用 rich 格式化
*   使用 `tabulate()` 格式化表格，使用 tabulate() 格式化文本表格

### 序列组装

*   关于，重叠图：使用共享 K-mer 进行序列组装，按重叠对序列进行分组
*   查找重叠，查找重叠
*   入门，入门
    *   调试选项，入门





*   按重叠分组序列，按重叠分组序列-按重叠分组序列

*   运行时消息的日志文件，入门，使用 STDOUT、STDERR 和日志记录管理运行时消息-使用 STDOUT、STDERR 和日志记录管理运行时消息

    *   文档，使用 STDOUT、STDERR 和日志记录管理运行时消息

    *   日志级别，使用 STDOUT、STDERR 和日志记录管理运行时消息

*   解决方案 1 集合交集，解决方案 1：使用集合交集查找重叠-解决方案 1：使用集合交集查找重叠

*   解决方案 2 图查找所有路径，解决方案 2：使用图查找所有路径-解决方案 2：使用图查找所有路径

*   序列文件比较

    *   关于 BLAST，Blastomatic：解析分隔文本文件-BLAST 简介

    *   关于 BLAST/GOS 目标，使用 csvkit 和 csvchk

    *   关于分隔文本文件，Blastomatic：解析分隔文本文件

    *   用于本地执行的 `blastn`，BLAST 简介

        *   列出的默认字段，使用 csvkit 和 csvchk

    *   创建的 `blastomatic` 程序

        *   定义的参数，定义参数

        *   入门，入门

        *   输出格式，入门

        *   解决方案 1 字典连接表，解决方案 1：使用字典手动连接表

        *   解决方案 2 `csv.DictWriter`，解决方案 2：使用 csv.DictWriter() 写入输出文件

        *   解决方案 3 pandas 读写，解决方案 3：使用 pandas 读写文件

        *   解决方案 4 pandas 连接文件，解决方案 4：使用 pandas 连接文件

        *   文本文件分隔符确定，解决方案

    *   数据分析书籍，使用 pandas 模块解析分隔文本文件

    *   `csv`（Python）解析分隔文本，使用 csv 模块解析分隔文本文件

        *   `csv.DictWriter`，解决方案 2：使用 csv.DictWriter() 写入输出文件

    *   用于 CSV 文件的 `csvchk`，使用 csvkit 和 csvchk

        *   列名，使用 csvkit 和 csvchk

    *   用于 CSV 文件的 `csvkit` 模块，使用 csvkit 和 csvchk

        *   `csvlook`，使用 csvkit 和 csvchk

    *   GOS（全球海洋采样考察）

        *   与序列关联的 BLAST 命中，使用 csvkit 和 csvchk

        *   URL，BLAST 简介

    *   输出格式，使用 csvkit 和 csvchk

        *   `#` 注释掉元数据，使用 csvkit 和 csvchk

        *   `awk` 和 `cut` 命令行工具，入门

        *   `blastomatic` 程序，入门

        *   列名，使用 csvkit 和 csvchk，使用 pandas 模块解析分隔文本文件

        *   `csv.DictWriter`，解决方案 2：使用 csv.DictWriter() 写入输出文件

    *   `pandas` 模块解析分隔文本，使用 pandas 模块解析分隔文本文件-使用 pandas 模块解析分隔文本文件

        *   `blastomatic` 输入和输出，解决方案 3：使用 pandas 读写文件

        *   包含整个文件的 dataframe，使用 pandas 模块解析分隔文本文件

        *   连接元数据和 BLAST dataframe，解决方案 4：使用 pandas 连接文件

    *   Web 界面（NCBI），BLAST 简介

*   序列文件子采样

    *   关于，FASTX Sampler：随机子采样序列文件

    *   合成的 FASTA 输入文件，入门

        *   （另请参阅合成 DNA）

    *   入门，入门

    *   非确定性采样，非确定性采样

    *   程序参数，查看程序参数

    *   解决方案 1 常规文件输入，解决方案 1：读取常规文件

    *   解决方案 2 压缩文件输入，解决方案 2：读取大量压缩文件

    *   构建程序，构建程序

*   序列文件验证

    *   关于，Seqmagique：创建和格式化报告

    *   文件大小比较，使用 MD5 哈希检查文件

    *   用于检查文件的 MD5 哈希，使用 MD5 哈希检查文件-使用 MD5 哈希检查文件

    *   `Seqmagick` 工具

        *   分析序列文件，使用 Seqmagick 分析序列文件

        *   FASTA 文件的 `info` 命令，使用 Seqmagick 分析序列文件

        *   安装，使用 Seqmagick 分析序列文件

        *   URL，Seqmagique：创建和格式化报告

*   序列读取存档（SRA）URL，使用 MD5 哈希检查文件

*   FASTA 的序列记录，使用 Biopython 解析 FASTA

*   序列相似性

    *   关于，在 DNA 中查找基序：探索序列相似性

    *   BLAST 与汉明距离，BLAST 简介

        *   （另请参阅 BLAST（基本局部比对搜索工具））

    *   查找子序列，查找子序列-查找子序列

    *   入门，入门

    *   解决方案 1 `str.find()`，解决方案 1：使用 str.find() 方法

    *   解决方案 2 `str.index()`，解决方案 2：使用 str.index() 方法

    *   解决方案 3 列表推导式，解决方案 3：纯函数式方法

    *   解决方案 4 k-mers，解决方案 4：使用 K-mers

    *   解决方案 5 正则表达式重叠模式，解决方案 5：使用正则表达式查找重叠模式

    *   解决方案基准测试，基准测试

*   用于收集的 `set()`，在蛋白质序列中查找 ORF

*   使用 `in` 运算符的集合，查找子序列





*   香农，克劳德，使用 STDOUT、STDERR 和日志管理运行时消息，理解马尔可夫链

*   shebang (`#!`)，使用 argparse，在命令行上下载序列文件

*   FASTA 文件中的最短序列，在 FASTA 文件中查找最短序列

*   单核苷酸多态性 (SNPs)，查找汉明距离：计算点突变

*   单核苷酸变异 (SNVs)，查找汉明距离：计算点突变

*   Snakemake，其他工作流管理器

*   `snd()` 获取第二个元组元素，解决方案 2：编写手动解决方案，解决方案 1：使用 zip() 和 enumerate() 函数

*   SNVs（单核苷酸变异），BLAST 简介

*   `sorted()` 函数，解决方案 1：使用列表，解决方案 1：使用列表

*   在测试中具体化的规范，编写和验证解决方案

*   展开元组 (`*`)，解决方案 2：创建 count() 函数并添加单元测试，解决方案 8：使用 starmap() 和 operator.ne() 函数

*   Srygley, Louis，编写和验证解决方案

*   St. Hubbins, David，解决方案 2：创建生成器函数

*   `starfilter()` 函数，解决方案 1：使用集合交集查找重叠

*   `starmap()` 函数，解决方案 8：使用 starmap() 和 operator.ne() 函数

*   起始密码子，K-mer 和密码子，查找开放阅读框，在蛋白质序列中查找 ORF

*   执行结束时打印的状态报告

    *   通过 bash 获取退出状态，入门

    *   共享子序列，解决方案 1：计算 K-mer 的频率，解决方案 2：使用二分查找加速

    *   将文件写入目录，打印状态报告

*   STDERR（标准错误），使用 STDOUT、STDERR 和日志管理运行时消息

*   STDIN（标准输入），入门

    *   如果文件参数为空则使用默认值，入门-入门

*   STDOUT（标准输出），写入输出序列

    *   `cat` 打印到，入门

    *   管道传输到 STDIN，入门

    *   `print()` 默认输出到，使用 STDOUT、STDERR 和日志管理运行时消息

*   终止密码子，K-mer 和密码子，K-mer 和密码子，翻译密码子，查找开放阅读框，在蛋白质序列中查找 ORF

*   `StringIO()` 用于模拟文件句柄，解决方案 1：使用 tabulate() 进行格式化

*   字符串 (`str`)

    *   参数，使用 new.py 创建程序

    *   Python 中的隐式连接，解决方案 1：使用 str.replace()，解决方案 3：使用正则表达式

        *   如果存在逗号则为元组，解决方案 3：使用正则表达式

    *   `count()` 方法，解决方案 3：使用 str.count()-解决方案 3：使用 str.count()

    *   计算字符串中的字符数，解决方案 1：迭代并计算字符串中的字符-计算核苷酸

    *   文档字符串，使用 argparse

    *   `find()` 函数，查找子序列

        *   查找相似序列，解决方案 1：使用 str.find() 方法

        *   起始位置，查找子序列

    *   格式化，使用 for 循环迭代序列

        *   f-string，解决方案 3：使用 str.count()，使用 for 循环迭代序列

        *   字符串格式化在线指南，使用 for 循环迭代序列

        *   `print()` 函数，解决方案 2：创建 count() 函数并添加单元测试

        *   移除尾随空格，从命令行或文件读取输入，写入输出序列

        *   模板，解决方案 2：创建 count() 函数并添加单元测试

    *   `help(str)` 获取文档，查找代码错误的工具，解决方案 1：迭代并计算字符串中的字符

    *   不可变，写入输出序列

    *   `in` 运算符，查找子序列

    *   `index()`，查找子序列

        *   查找开放阅读框，解决方案 1：使用 str.index() 函数

        *   查找相似序列，解决方案 2：使用 str.index() 方法

        *   起始位置，查找子序列

    *   迭代，解决方案 1：迭代并计算字符串中的字符-计算核苷酸

        *   迭代反转的字符串，迭代反转的字符串

        *   迭代器，迭代反转的字符串

    *   `join()` 函数，解决方案 2：创建 count() 函数并添加单元测试，创建输出文件名

    *   `len()` 函数，解决方案 3：使用 str.count()

    *   操作（参见 DNA 的反向互补）

    *   `map()` 用于类型转换，解决方案 1：使用列表

        *   （另请参见 `map()` 函数）

    *   变异（参见将 DNA 转录为 mRNA）

    *   `partition()` 将字符串分割成部分，解决方案 2：使用 str.partition() 函数

    *   `replace()` 函数，将 DNA 转录为 mRNA：变异字符串、读写文件，写入输出序列

    *   切片从 mRNA 中提取密码子，K-mer 和密码子

    *   `sorted()` 函数，解决方案 1：使用列表，解决方案 1：使用列表

    *   `translate()` 函数，解决方案 4：使用 str.translate()，解决方案 3：另一个函数和列表推导式，解决方案 1：使用 str.index() 函数





### T

*   `T`（胸腺嘧啶），将 DNA 转录为 mRNA：突变字符串、读写文件

*   表格格式化

    *   `rich` 模块，方案 2：使用 rich 进行格式化

    *   `tabulate()`，方案 1：使用 tabulate() 进行格式化

*   `takewhile()` 高阶函数，方案 4：使用 map()、partial() 和 takewhile() 函数进行函数式编程

*   测试驱动开发（Beck），测试驱动开发

*   测试驱动开发（TDD）

    *   概述，测试驱动开发，编写并验证解决方案，测试程序

    *   关于流程，方案 2：类型注解和单元测试

    *   自动化测试每个解决方案，在所有解决方案上运行测试套件-在所有解决方案上运行测试套件

    *   书籍测试 GitHub 仓库，测试驱动开发

    *   关注缺陷的存在而非缺失，前言

    *   设计测试以预防缺陷，测试驱动开发

    *   提供的文档，方案 5：仅计数所需的碱基，方案 1：使用列表，方案 2：类型注解和单元测试

    *   `hypothesis` 模块随机测试值，方案 2：类型注解和单元测试

    *   使用已知输入验证输出，入门

    *   用于测试的 `Makefile`，编写并验证解决方案

    *   `pytest` 工具，前言，入门

        *   四核苷酸频率，测试你的程序-测试你的程序，运行程序以测试输出

        *   `-v` 标志用于详细输出，测试你的程序，运行程序以测试输出

        *   `-x` 标志用于在第一个失败测试时停止，测试你的程序，运行程序以测试输出

    *   运行程序以测试输出，运行程序以测试输出

    *   规格说明的具体化，编写并验证解决方案

    *   为每个函数编写测试，方案 2：创建 count() 函数并添加单元测试

*   四核苷酸频率

    *   概述，四核苷酸频率：计数事物，寻找汉明距离：计数点突变

    *   `argparse`，使用 argparse-使用 argparse

    *   通过 `new.py` 创建程序，使用 new.py 创建程序-使用 new.py 创建程序

    *   程序提供的文档，入门-使用 new.py 创建程序

    *   入门，入门

    *   程序输入，入门，从命令行或文件读取输入

    *   命名元组，介绍命名元组-介绍命名元组

        *   添加类型，为命名元组添加类型

        *   用其表示参数，使用 NamedTuple 表示参数

    *   重构程序，运行程序以测试输出





*   `REPL` 交互式解释器，代码错误查找工具

*   解决方案 1 遍历字符串，解决方案 1：遍历并统计字符串中的字符-编写并验证解决方案

*   解决方案 2 创建计数函数，解决方案 2：创建一个 count() 函数并添加单元测试-解决方案 2：创建一个 count() 函数并添加单元测试

*   解决方案 3 使用 `str.count()`，解决方案 3：使用 str.count()-解决方案 3：使用 str.count()

*   解决方案 4 使用字典计数，解决方案 4：使用字典统计所有字符-解决方案 4：使用字典统计所有字符

*   解决方案 5 仅统计所需碱基，解决方案 5：仅统计所需的碱基

*   解决方案 6 使用 `collections.defaultdict`，解决方案 6：使用 collections.defaultdict()

*   解决方案 7 使用 `collections.Counter`，解决方案 7：使用 collections.Counter()

*   仅大写字母的解决方案，进阶内容

*   测试

    *   `pytest`，入门，测试你的程序-测试你的程序

    *   运行程序以测试输出，运行程序以测试输出

*   《GNU Make 书》（Graham-Cumming），延伸阅读

*   临时变量（`_`），命令式方法，解决方案 1：使用列表作为栈的命令式解决方案

*   胸腺嘧啶 (T)，将 DNA 转录为 mRNA：突变字符串、读写文件

*   用于名称的 TitleCase，介绍命名元组

*   将 DNA 转录为 mRNA

    *   关于，将 DNA 转录为 mRNA：突变字符串、读写文件

    *   参数

        *   用于表示的类，定义 Args 类

        *   数量，定义一个或多个必需的位置参数，使用 nargs 定义参数数量

    *   入门，入门

    *   从文件输入，入门，定义一个或多个必需的位置参数

        *   文件句柄，使用 argparse.FileType() 验证文件参数

        *   迭代输入文件，迭代输入文件

        *   验证文件参数，使用 argparse.FileType() 验证文件参数

    *   输出到目录，入门

        *   打开输出文件，打开输出文件

        *   创建的输出文件名，创建输出文件名

        *   `out_dir` 参数，定义可选参数

        *   写入输出序列，写入输出序列

    *   程序参数，定义程序的参数

    *   用伪代码概述程序，使用伪代码概述程序

    *   解决方案 1 使用 `str.replace`，解决方案 1：使用 str.replace()

    *   解决方案 2 使用 `re.sub`，解决方案 2：使用 re.sub()

    *   解决方案基准测试，基准测试

    *   结束时打印状态报告，打印状态报告

    *   使用 `str.replace()` 完成，将 DNA 转录为 mRNA：突变字符串、读写文件

    *   测试套件，使用测试套件

*   `TransDecoder` 用于查找编码区，查找开放阅读框

*   字符串的 `translate()` 函数，解决方案 4：使用 str.translate()

    *   移码的 mRNA 序列，解决方案 1：使用 str.index() 函数

    *   将 mRNA 翻译为蛋白质，解决方案 3：另一个函数和列表推导式

*   将 mRNA 翻译为蛋白质

    *   关于，将 mRNA 翻译为蛋白质：更多函数式编程

    *   密码子，K-mer 和密码子

        *   从中获取氨基酸，K-mer 和密码子，解决方案 1：使用 RNA 密码子表的字典-解决方案 1：使用 RNA 密码子表的字典

        *   通过字符串切片从 mRNA 中提取，K-mer 和密码子

        *   翻译成蛋白质，翻译密码子

    *   解决方案 1 for 循环，解决方案 1：使用 for 循环

    *   解决方案 2 添加单元测试，解决方案 2：添加单元测试

    *   解决方案 3 列表推导式，解决方案 3：另一个函数和列表推导式

    *   解决方案 4 高阶函数，解决方案 4：使用 map()、partial() 和 takewhile() 函数的函数式编程

    *   解决方案 5 `Bio.Seq`，解决方案 5：使用 Bio.Seq.translate()

    *   解决方案基准测试，基准测试

*   `True` (1)，解决方案 6：使用 map() 函数并对布尔值求和，解决方案 2：编写手动解决方案

*   元组

    *   关于，介绍命名元组-介绍命名元组

    *   不可更改，介绍命名元组，介绍命名元组

    *   `fst()` 获取第一个元素，解决方案 2：编写手动解决方案，解决方案 1：使用 zip() 和 enumerate() 函数

    *   命名元组，介绍命名元组

        *   用于表示的参数，使用 NamedTuple 表示参数-使用 NamedTuple 表示参数

        *   添加的类型，向命名元组添加类型

    *   用于表示的记录，介绍命名元组

    *   `snd()` 获取第二个元素，解决方案 2：编写手动解决方案，解决方案 1：使用 zip() 和 enumerate() 函数

    *   展开运算符 (`*`) 展开元组，解决方案 2：创建一个 count() 函数并添加单元测试

    *   `zip()` 函数组合，解决方案 3：使用 zip() 函数

*   图灵，艾伦，使用 STDOUT、STDERR 和日志管理运行时消息

*   变量上的类型注解，解决方案 1：使用列表，解决方案 2：类型注解和单元测试

*   类型错误，使用 argparse




### U

*   `U`（尿嘧啶），将 DNA 转录为 mRNA：突变字符串、读写文件

*   UniProt 蛋白质序列数据库

    *   命令行下载，在命令行下载序列文件-在命令行下载序列文件

    *   FASTA 文件，在命令行下载序列文件

    *   Python 下载，使用 Python 下载序列文件-使用 Python 下载序列文件

*   单元测试

    *   概述，运行程序以测试输出，方案 2：创建 count()函数并添加单元测试

    *   读取文件的函数，方案 1：使用 tabulate()进行格式化

        *   单元测试放置位置，方案 1：使用 tabulate()进行格式化

    *   GC 含量测定，方案 2：类型注解与单元测试-方案 2：类型注解与单元测试

    *   汉明距离测定，方案 2：创建单元测试

    *   四核苷酸频率，方案 2：创建 count()函数并添加单元测试-方案 2：创建 count()函数并添加单元测试

    *   将 mRNA 翻译为蛋白质，方案 2：添加单元测试

*   `unittest`模块用于模拟文件句柄，方案 1：使用 tabulate()进行格式化

*   Unix 命令行

    *   使用概述，使用命令行并安装 Python

    *   bash shell（参见 bash shell）

    *   `blastn`用于 NCBI BLAST，BLAST 简介

        *   默认列出的字段，使用 csvkit 和 csvchk

        *   输出格式，使用 csvkit 和 csvchk

    *   克隆书籍代码和测试仓库，获取代码和测试

    *   `csvchk`用于 CSV 文件，使用 csvkit 和 csvchk

        *   列名，使用 csvkit 和 csvchk

    *   `csvkit`模块用于 CSV 文件，使用 csvkit 和 csvchk

        *   `csvlook`，使用 csvkit 和 csvchk

    *   `curl`用于传输服务器数据，在命令行下载序列文件

    *   定界文件以及`awk`和`cut`，入门

    *   `/dev/null`文件句柄，方案 2：创建 count()函数并添加单元测试

    *   下载蛋白质序列文件，在命令行下载序列文件-在命令行下载序列文件

    *   文件通配符匹配模式，在所有方案上运行测试套件

    *   文件大小比较，使用 MD5 哈希检查文件

    *   `grep`，使用 grep 在文件中查找行

    *   `ls`命令列出目录内容，理解$PATH 并安装命令行程序

    *   `md5`命令用于哈希，使用 MD5 哈希检查文件

    *   `openssl md5`用于哈希，使用 MD5 哈希检查文件

    *   `PATH`环境变量，方案 1：使用 zip()和 enumerate()函数，理解$PATH 并安装命令行程序-理解$PATH 并安装命令行程序

    *   `STDOUT`，写入输出序列，入门，使用 STDOUT、STDERR 和日志管理运行时消息

*   大小写转换功能，进阶

*   尿嘧啶（`U`），将 DNA 转录为 mRNA：突变字符串、读写文件

### V

*   VanderPlas, Jake，使用 pandas 模块解析定界文本文件

*   变量

    *   `:=`（赋值与测试），方案 8：更复杂的 find_gc()函数，方案 1：计算 K-mer 的频率

    *   `_`（临时变量），命令式方法，方案 1：使用列表作为栈的命令式解决方案

    *   缺少常量声明，介绍命名元组

    *   `defaultdict`定义默认类型，方案 6：使用 collections.defaultdict()

    *   `isinstance()`函数，方案 4：使用字典统计所有字符

    *   lambda 赋值给变量，方案 8：使用 starmap()和 operator.ne()函数

    *   Makefile，定义变量

    *   命名约定小写，统计核苷酸

    *   打印，介绍命名元组，方案 1：迭代并统计字符串中的字符

    *   `read()`将整个文件读入变量，从命令行或文件读取输入

    *   字符串不可变，写入输出序列

        *   （另请参见字符串（str））

    *   变量上的类型注解，方案 1：使用列表，方案 2：类型注解与单元测试

    *   `type()`函数，介绍命名元组，方案 1：迭代并统计字符串中的字符，方案 4：使用字典统计所有字符

*   Venter, Craig，BLAST 简介

### W

*   海象运算符（`:=`），方案 8：更复杂的 find_gc()函数，方案 1：计算 K-mer 的频率

*   `wget`（网络获取）用于传输服务器数据，在命令行下载序列文件

*   Windows



### Y

*   `yapf` 用于自动格式化代码，编写并验证解决方案，解决方案 3：使用正则表达式

*   `yield` 暂停函数，解决方案 2：创建生成器函数

    *   `yield` 产生值，而非返回值，解决方案 2：创建生成器函数

*   Youngman, Henny，解决方案 1：使用列表

### Z

*   `zip()` 函数组合序列，解决方案 3：使用 zip() 函数，解决方案 1：使用 zip() 和 enumerate() 函数

*   `zip_longest()` 函数，解决方案 4：使用 zip_longest() 函数，解决方案 7：结合使用 map() 函数与 zip_longest()

# 关于作者

**Ken Youens-Clark** 从事编程工作已有约 25 年。他在北德克萨斯大学经历了从音乐开始、以英国文学结束的曲折本科教育后，在工作中通过各种各样的语言学习了编程。最终，他进入了一个生物信息学实验室，觉得这比他之前做过的任何事情都酷得多，于是坚持了下来。Ken 居住在亚利桑那州图森市，他于 2019 年在亚利桑那大学获得了生物系统工程硕士学位。不写代码的时候，他喜欢烹饪、演奏音乐、骑自行车，以及与妻子和三个非常有趣的孩子在一起。

# 版权页

*《精通生物信息学 Python》* 封面上的动物是莫哈维响尾蛇（*Crotalus scutulatus*），这是一种剧毒的蝮蛇，分布在美国西南部和墨西哥中部的沙漠地区。

这些体型粗壮的蛇可长到四英尺长，其尾部显著的响环是其易于识别的特征。莫哈维响尾蛇的腹部通常呈灰色、黄色或棕色，身体鳞片上有浅色边缘的深色菱形或斑块。

哺乳动物是它们最常见的猎物，但它们也吃鸟类、蜥蜴、青蛙和其他蛇类。人们常说莫哈维响尾蛇比其他种类更危险，主要是因为大多数种群产生的毒液被反复证明对实验室小鼠的致命性高于其他响尾蛇的毒液。然而，除非感到受到威胁，它们通常不会主动攻击人类。

O'Reilly 封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由 Karen Montgomery 绘制，基于*Dover's Animals*中的一幅黑白版画。封面字体为 Gilroy Semibold 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。
