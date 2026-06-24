# Python 可复现生物信息学（早期预览版）

































# 前言

编程是一种力量倍增器。我们可以编写计算机程序，将自己从繁琐的手工任务中解放出来，并加速研究进程。使用*任何*语言编程都可能提高你的生产力，但每种语言都有不同的学习曲线，以及能改善或阻碍编码过程的工具。

商界有句老话，说你有三个选择：

1. 快
2. 好
3. 便宜

三选二。

就编程语言而言，Python恰好处于一个最佳平衡点，因为它*快*——相当容易学习，并且能快速编写出一个可工作的原型——它几乎总是我编写任何程序时首先使用的语言。我发现Python很*便宜*，因为我的程序通常能在普通硬件（如我的笔记本电脑或小型AWS实例）上运行得足够好。然而，我认为使用Python编写*好*的程序并不一定容易，因为这门语言本身相当宽松。例如，它允许在操作中混合字符和数字，这会导致程序崩溃。

本书是为有志于成为生物信息学程序员的读者编写的，他们希望学习Python的最佳实践和工具，例如：

- 自Python 3.6起，你可以添加类型提示来表明，例如，一个变量应该是`type`（如数字或列表），并且可以使用`mypy`工具来确保类型使用正确。
- 像pytest这样的测试框架可以用好的和坏的数据来测试你的代码，确保它以可预测的方式做出反应。
- 像pylint和flake8这样的工具可以发现潜在的错误和风格问题，这些问题会使你的程序更难理解。
- argparse模块可以记录和验证程序的参数。
- Python生态系统允许你利用数百个现有模块（如Biopython）来缩短程序并使其更可靠。

使用这些实践将改善你的程序，但将它们全部结合起来将以复合的方式改进你的代码。本书本身并非生物信息学的教科书。重点在于Python提供的特性，使其适合编写*可复现*的科学程序。也就是说，我将向你展示如何设计和测试程序，使其在给定相同输入时始终产生相同的输出。生物信息学充斥着编写糟糕、缺乏文档的程序，我的目标是扭转这一趋势，一次一个程序。

程序可复现性的标准包括：

- *参数*：所有程序参数都可以设置为运行时参数。这意味着没有硬编码的值，否则需要更改源代码才能改变程序的行为。
- *文档*：程序应能响应`--help`参数，打印出参数和用法。
- *测试*：你应该能够运行一个测试套件，证明代码符合某些规范。

你可能期望这将逻辑上导向可能正确的程序，但是，唉：

> 程序测试可以用来显示错误的存在，但永远不能用来证明它们的不存在！
> ——艾兹格·迪科斯彻

生物信息学主要由学习了编程的科学家或学习了生物学的程序员（或像我这样两者都必须学习的人）组成。无论你是如何来到这里的，我想向你展示实用的编程技巧，这些技巧将帮助你编写可复现的程序。我将从如何编写记录和验证其参数的程序开始。然后，我将展示如何编写和运行测试，以确保程序确实做了它们声称要做的事情。

例如，第一章向你展示如何从一段DNA字符串中报告四核苷酸频率。听起来很简单，对吧？这是一个简单的想法，但我将花大约40页来展示如何构建、记录和测试这个程序。我将花大量时间讲解如何编写和测试该程序的7个不同版本，以便探索Python数据结构、语法、模块和工具的许多方面。

## 谁应该阅读这本书？

如果你关心编程的技艺，如果你想学习如何编写能生成自己的文档、验证其参数、优雅地失败并可靠地工作的程序，那么你应该阅读这本书。测试是理解你自己的代码和验证其正确性的关键技能。我将向你展示如何使用我编写的测试，以及如何为你自己的程序编写测试。

为了充分利用本书，你应该已经对Python有了扎实的理解。我将基于我在《Tiny Python Projects》（Manning, 2020）中教授的技能，该书展示了如何使用Python数据结构，如字符串、列表、元组、字典、集合和命名元组。你不需要成为Python专家，但我肯定会推动你理解一些高级概念，如类型、正则表达式和高阶函数的概念，所有这些我都在那本书中连同测试以及如何使用pylint、flake8、yapf和pytest等工具来检查风格、语法和正确性一起介绍过。一个显著的区别是，我将在本书的所有代码中一致使用类型注解，并使用mypy工具来确保类型的正确使用。

## 编程风格：为什么我避免OOP和异常

我倾向于避免面向对象编程（OOP）。如果你不知道OOP是什么意思，没关系。Python本身是一门面向对象的语言，从字符串到集合的几乎每个元素在技术上都是具有内部状态和方法的对象。你会遇到足够多的对象来感受OOP的含义，但我展示的程序将主要避免使用对象来表示程序中的概念。

话虽如此，第1章展示了如何使用类来表示复杂的数据结构。这个类允许我定义一个带有类型注解的数据结构，这样我就能验证我是否正确使用了数据类型。了解一点OOP确实有帮助。例如，类定义了对象的属性，并且类可以从父类继承属性，但这基本上描述了我在Python中使用OOP的方式和原因的局限性。如果你现在不完全理解，别担心。一旦你看到它，你就会明白。

我展示的程序几乎完全由*函数*组成，而不是面向对象的代码。这些函数也是*纯*的，因为它们只作用于给定的值。也就是说，纯函数从不依赖于某些隐藏的、可变的状态（如全局变量），并且它们在给定相同参数时总是返回相同的值。此外，每个函数都会有一个关联的测试，我可以运行它来验证其行为是否符合预期。在我看来，这比使用面向对象编程（OOP）编写的解决方案能产生更短、更透明且更易于测试的程序。你可能不同意，当然也欢迎你使用任何你喜欢的编程风格编写自己的解决方案，只要它们能通过测试即可。《函数式编程 HOWTO》文档很好地论证了为什么 Python 适合函数式编程（FP）。

最后，本书中的程序也避免了使用异常，我认为这对于你编写的个人使用的短程序来说是合适的。管理异常以避免它们中断程序流程会增加另一层复杂性，我觉得这会削弱人们理解程序的能力。我通常对 Python 中编写返回错误的函数的方式感到不满。许多人会抛出异常并让 `try/catch` 块来处理错误。如果我觉得有必要使用异常，我通常会选择*不*捕获它，而是让程序崩溃。在这方面，我遵循了 Erlang 语言创造者的一个理念，他说：

> Erlang 的“方式”是编写快乐路径，而不是编写充满错误纠正代码的曲折小径。
—Joe Armstrong，《让它崩溃》

如果你选择编写并发布程序和模块，你需要学习更多关于异常和错误处理的知识，这超出了本书的范围。

## 结构

本书分为两个主要部分，第一部分处理 [Rosalind.info](http://Rosalind.info)¹ 网站上的一些编程挑战。在第二部分，我将展示我自己的一些更复杂的程序，这些程序演示了我认为对生物信息学很重要的其他模式或概念。

在第一部分中，每一章描述一个编码挑战，并提供一个测试套件，让你确定何时编写了一个可工作的程序。Rosalind 挑战非常受欢迎，很可能一些读者已经尝试过它们。如果你还没有，我鼓励你尝试编写它们，使用我提供的测试，*在*阅读我的解决方案之前。如果你这样做，你会从材料中收获更多。

我也遵循主题与变奏的方法来解决 Rosalind 挑战。如果你已经编写了解决方案，我鼓励你尝试使用我将介绍的不同技术编写替代解决方案。虽然“Python 之禅”说“应该有一种——最好只有一种——显而易见的方法来做这件事”，但我相信通过尝试许多不同的方法来解决问题，你可以学到很多东西。我经常会展示多种解决方案，以探索 Python 语法和数据结构的不同方面。

## 测试驱动开发

> 比起测试的行为，设计测试的行为是已知的最佳错误预防措施之一。创建有用测试所需的思考可以在错误被编码之前发现并消除它们——事实上，测试设计思考可以在软件创建的每个阶段发现并消除错误，从概念到规范，再到设计、编码等等。
—Boris Beizer，《软件测试技术》（Thomson

我所有实验的基础将是测试套件，我会不断运行它们以确保程序继续正确工作。每当我有机会时，我都会尝试教授*测试驱动开发*（TDD），这个概念在 Kent Beck（Addison-Wesley，2002）所著的同名书中有所解释。TDD 主张在编写代码*之前*为代码编写测试。典型的周期包括以下步骤：

1. 添加一个测试
2. 运行所有测试，看看新测试是否失败
3. 编写代码
4. 运行测试
5. 重构代码
6. 重复

在 [GitHub 仓库](https://github.com)中，你会找到你将编写的每个程序的测试。我将解释如何运行和编写测试，我希望在材料结束时，你会相信使用 TDD 的常识和基本合理性。我希望先思考测试会开始改变你理解和探索编码的方式。

## 使用命令行和安装 Python

我在生物信息学方面的经验一直以 Unix 命令行为中心。我日常工作的大部分时间都在某种 Linux 服务器上，使用 shell、Perl 和 Python 将现有的命令行程序拼接在一起。虽然我可能会在笔记本电脑上编写和调试程序或管道，但我通常会将我的工具部署到高性能计算（HPC）集群上，调度器会异步运行我的程序，通常在深夜或周末，并且不需要我的任何监督或干预。此外，我构建数据库、网站和管理服务器的所有工作都是完全通过命令行完成的，因此我强烈认为你需要掌握这个环境才能在生物信息学领域取得成功。

我使用 Mac 编写和测试了所有材料，macOS 有你可以用于命令行的终端应用程序。我还使用各种 Linux 发行版测试了所有程序，GitHub 仓库包含了如何使用 Docker 运行 Linux 虚拟机的说明。此外，我在 Windows 10 上使用 Ubuntu 发行版的 Windows 子系统 for Linux 版本 1 测试了所有程序。我*强烈*推荐 Windows 用户使用 WSL，以便拥有真正的 Unix 命令行，但 Windows shell 如 `cmd.exe`、PowerShell 和 Git Bash 在进行一些修改后（如文中所述）也可以很好地工作。

虽然程序旨在*在*命令行上运行，但我鼓励你探索集成开发环境（IDE），如 VS Code、PyCharm 或 Spyder，以帮助你编写、运行和测试程序。这些工具集成了文本编辑器、帮助文档和终端。虽然我使用终端中的 `vim` 编辑器编写了所有程序、测试甚至这本书，但大多数人可能更喜欢使用至少更现代的文本编辑器，如 Sublime、TextMate、Notepad++ 或 VS Code。

我使用 Python 版本 3.8.6 和 3.9.1 编写和测试了所有示例。一些示例使用了 Python 3.6 版本中不存在的语法，所以我建议你不要使用该版本。Python 2.x 版本不再受支持，不应使用。我倾向于从 [Python 下载页面](https://www.python.org/downloads/)获取最新的 Python 3 版本，但我也成功使用了 [Anaconda Python 发行版](https://www.anaconda.com/)。你可能有一个包管理器，如 Ubuntu 上的 apt 或 Mac 上的 brew，可以安装最新版本，或者你可能选择从源代码构建。无论你的平台和安装方法如何，我建议你尝试使用最新版本，因为语言在不断变化，而且大多是向好的方向发展。

请注意，我选择将程序呈现为命令行程序而不是 Jupyter Notebooks，原因有几个。我真的很喜欢 Notebooks 用于数据探索，但 Notebooks 的源代码存储在 JSON（JavaScript 对象表示法）中，而不是面向行的文本。这使得使用像 `diff` 这样的工具来查找两个 Notebooks 之间的差异变得非常困难。Notebooks 无法参数化，这意味着我无法从程序外部传入参数来改变行为，而必须更改源代码本身。这使得程序不灵活且无法进行自动化测试。虽然我鼓励你探索 Notebooks，特别是作为运行 Python 的一种交互方式，但我将专注于如何编写行为良好、灵活、经过测试的命令行程序。

## 获取代码和测试

所有代码和测试都可以从本书的 GitHub 仓库获取。你可以使用程序 git（你可能需要安装）通过以下命令将代码复制到你的计算机。这将在你的计算机上创建一个名为 *biofx_python* 的新目录，其中包含仓库的内容：

```
$ git clone https://github.com/kyclark/biofx_python
```

如果你喜欢使用 IDE，可能有一个通过该界面克隆仓库的功能，如图 P-1 所示。因为有太多不同的 IDE 可以帮助你以多种方式管理项目和编写代码，它们的工作方式都不同。我将主要展示如何使用命令行来完成大多数任务：

## 从版本控制获取

- 仓库 URL
  - GitHub
    - kyclark
  - GitHub Enterprise
    - 无账户

版本控制：Git

URL：https://github.com/kyclark/biofx_python

目录：/Users/kyclark/work/pycharm/biofx_python

取消

克隆

图 P-1. PyCharm 工具可以直接为你克隆 GitHub 仓库。

> **注意**

某些工具（如 PyCharm）可能会自动尝试在项目目录内创建一个*虚拟环境*。这是一种将 Python 版本和模块与你计算机上其他项目隔离的方式。是否使用虚拟环境是个人偏好，并非强制要求。

你可能更喜欢将代码复制到自己的仓库中，以便跟踪你的更改并与他人分享你的解决方案。这被称为*分叉*，因为你从我的代码中分叉出来，并将你自己的程序添加到仓库中。

要进行分叉，请执行以下操作：

1. 在 GitHub.com 上创建一个账户。
2. 访问 [https://github.com/kyclark/biofx_python](https://github.com/kyclark/biofx_python)。
3. 点击右上角的 Fork 按钮（参见图 P-2），将仓库副本复制到你的账户中。

## kyclark/biofx_python

- 取消关注 1
- 星标 0
- 分叉 0

- 代码
- 问题
- 拉取请求
- 操作
- 项目
- 维基
- 安全

- main
- 转到文件
- 添加文件
- 代码

kyclark 初始提交 1 小时前 2

01_dna 初始提交 1 小时前

02_rna 初始提交 1 小时前

03_revc 初始提交 1 小时前

关于
《使用 Python 进行可重现生物信息学》（O'Reilly）的代码
自述文件
MIT 许可证

图 P-2. 我 GitHub 仓库上的 Fork 按钮会将代码副本复制到你的账户中。

现在你已经在自己的仓库中拥有了我所有代码的副本，你可以使用 Git 将该代码复制到你的计算机上。请务必将 YOUR_GITHUB_ID 替换为你的实际 GitHub ID：

```
$ git clone https://github.com/YOUR_GITHUB_ID/biofx_python
```

如果你在安装 Python 或命令行时遇到困难，我建议使用 Repl.it 网站，如图 P-3 所示。这是一个免费网站，提供预配置了各种环境和语言的虚拟机。你应该将我的仓库分叉到你自己的账户中，以便配置 Repl.it 与你自己的 GitHub 仓库交互。

![](img/ad36d6023e719f42771e26fc2ec1679b_16_0.png)

图 P-3. Repl.it 网站可以从浏览器中导入你的仓库并在虚拟机上运行它。

在我创建副本后，我可能会更新仓库。如果你希望能够获取这些更新，你需要配置 Git 将我的仓库设置为*上游*源。为此，在你将仓库克隆到计算机后，进入你的 *biofx_python* 目录：

```
$ cd biofx_python
```

然后执行此命令：

```
$ git remote add upstream https://github.com/kyclark/biofx_python.git
```

每当你想从我的仓库更新你的仓库时，你可以执行此命令：

```
$ git pull upstream main
```

## 安装模块

你需要安装几个 Python 模块和工具。我在仓库的顶层包含了一个 *requirements.txt* 文件。该文件列出了运行本书中程序所需的所有模块。某些 IDE 可能会检测到此文件并为你提供安装选项，或者你可以使用以下命令：

```
$ python3 -m pip install -r requirements.txt
```

或者，此命令应该有效：

```
$ pip3 install -r requirements.txt
```

例如，如果你想在 Repl.it 上编写练习，你需要运行此命令来设置你的环境，因为可能没有安装任何模块。

有时 pylint 可能会抱怨程序中的一些变量名，而 mypy 在我包含没有类型注解的模块时会引发一些问题。为了消除这些错误，你可以在主目录中创建初始化文件，这些程序将使用这些文件来自定义其行为。在源代码仓库的根目录中，有名为 *pylintrc* 和 *mypy.ini* 的文件，你应该将它们复制到你的主目录，如下所示：

```
$ cp pylintrc ~/.pylintrc
$ cp mypy.ini ~/.mypy.ini
```

或者，你可以使用以下命令生成一个新的 *pylintrc*：

```
$ cd ~
$ pylint --generate-rcfile > .pylintrc
```

请随意自定义这些文件以适应你自己的口味。

## 安装 new.py 程序

我编写了一个名为 new.py 的 Python 程序，用于创建 Python 程序。我知道这很元。我为自己编写了这个程序，然后把它给了我的学生，因为我认为从空白屏幕开始编写程序相当困难。new.py 程序将创建一个新的、结构良好的 Python 程序，该程序使用 argparse 模块来解释命令行参数。它应该在上一节安装模块依赖项时已经安装。如果没有，你可以使用 pip 模块，如下所示：

```
$ python3 -m pip install new-py
```

你现在应该能够执行 **new.py** 并看到类似这样的内容：

```
$ new.py
usage: new.py [-h] [-n NAME] [-e EMAIL] [-p PURPOSE] [-t] [-f] [--version]
              program
new.py: error: the following arguments are required: program
```

每个练习都会建议你使用 new.py 来开始编写你的新程序。例如，在第 1 章中，你将在 *01_dna* 目录中创建一个名为 dna.py 的程序，如下所示：

```
$ cd 01_dna/
$ new.py dna.py
Done, see new script "dna.py".
```

如果你然后执行 `./dna.py --help`，你将看到它生成了关于如何使用该程序的帮助文档。你应该在编辑器中打开 dna.py 程序，修改参数，并添加你自己的代码以满足程序和测试的要求。

请注意，使用 new.py 从来不是强制要求。我只提供此作为入门的帮助。事实上，这是我开始自己每个程序的方式，但是，虽然我发现它很有用，你可能更喜欢走不同的路线。只要你的程序通过测试套件，欢迎你以任何你喜欢的方式编写程序。

## 我为什么写这本书？

理查德·汉明在贝尔实验室担任数学家和研究员数十年。他以主动接触不认识的人并询问他们的研究而闻名。然后他会问他们，他们认为自己领域中最大、最紧迫且尚未解决的问题是什么。如果他们对这两个问题的答案不同，他会问：“那么，你为什么不研究那个呢？”

我认为生物信息学最紧迫的问题之一是，许多软件编写得很差，缺乏适当的文档和测试（如果有的话）。我想向你展示，使用我展示的技术（使用类型、测试、代码检查工具和格式化工具）编写程序*并不那么*困难，因为随着时间的推移，添加新功能并发布更多更好的软件会变得更容易。你将有信心确切地知道你的程序何时是正确的，至少在某种程度上是正确的。

为此，我将演示基本的软件开发最佳实践。虽然我使用 Python 作为媒介，但这些原则适用于从 C 到 R 到 JavaScript 的任何语言。你从这本书中学到的最重要的东西是开发、测试、文档化、发布和支持软件的技艺，这样我们就可以共同推进科学研究计算。

我在生物信息学领域的职业生涯是漫游和幸运意外的产物。我在大学学习英国文学和音乐，然后开始接触数据库、HTML，并最终在 1990 年代中期在工作中学习了编程。到 2001 年，我已经成为一名不错的 Perl 黑客，并设法在冷泉港实验室（CSHL）获得了林肯·斯坦博士（Dr. Lincoln Stein）的网络开发职位，他是多个 Perl 模块和书籍的作者。他和我的老板多琳·韦尔博士（Dr. Doreen Ware）耐心地向我传授了足够的生物学知识，以理解他们希望为名为 Gramene.org 的比较植物基因组学数据库编写的程序。我在那个项目上工作了 13 年，在继续学习更多编程和计算机科学知识的同时，也学到了相当多的科学知识。

林肯热衷于分享一切，从我们所有的数据和代码开始，一直到如何编程的知识。他在 CSHL 开设了 *Programming for Biology* 课程，这是一个为期两周的强化速成课程，教授基本的 Unix 命令行技能、如何用 Perl 编写简单程序以及这个发展中的生物信息学领域的基础知识。该课程仍在教授，尽管现在使用 Python，我也有机会担任助教。我一直觉得帮助别人学习一项他们将用于推进研究的技能是很有价值的。

正是在 CSHL 任职期间，我遇到了邦妮·赫维茨（Bonnie Hurwitz），她后来离开去亚利桑那大学（UA）攻读博士学位。当她在 UA 开始她的新实验室时，我是她的第一个雇员。邦妮和我一起工作了几年，教学成为了我工作中最喜欢的部分之一。就像林肯的课程一样，我们向希望在其研究中增加更多计算方法的科学家教授基本的编程技能。

我为这些课程编写的一些材料成为了我的第一本书 *Tiny Python Projects* 的基础，在这本书中，我试图教授 Python 语言语法的基本要素，以及如何使用测试来确保程序的正确性和可重现性——这些对于科学编程至关重要。这本书从那里开始，专注于Python中将帮助你编写生物学程序的元素。

## 致谢

我要感谢许多审阅过本书的人，包括我的编辑科宾·柯林斯，我的技术审阅员阿尔·谢勒、布拉德·富尔顿、比尔·卢巴诺维奇、兰加拉詹·贾纳尼博士和约书亚·奥维斯，以及许多其他提供了宝贵反馈的人，包括马克·亨德森、马克·巴纽尔斯·托雷罗和斯科特·凯恩博士。

在我的职业生涯中，我非常幸运地遇到了许多优秀的老板、主管和同事，他们帮助我成长并推动我变得更好。埃里克·索森是第一个看到我有潜力学习编程的人，并帮助我学习了各种语言和数据库，以及关于销售和支持的重要经验。史蒂夫·雷普奇是我在波士顿环球报的老板，他对Perl和Unix有更深入的理解，并教会我如何成为一个诚实而深思熟虑的团队领导者。冷泉港实验室的林肯·斯坦博士冒险雇佣了一个对生物学一无所知的人在他的实验室工作，并推动我创造了我未曾想象过的程序。多琳·韦尔博士耐心地教我生物学，并推动我承担领导角色并学习撰写论文。邦妮·赫维茨博士在我学习高性能计算、更多编程语言、指导、教学和写作的多年里支持我，这最终促成了我的第一本书。在每一个职位上，我也有很多同事，他们在编程和为人处世方面都教会了我很多，我感谢所有帮助我学习的人。

在我的个人生活中，没有我的家人，我将一事无成，他们一直爱着我、支持着我。我的父母在我一生中给予了巨大的支持，没有他们，我肯定不会成为现在的我。洛里·金德勒和我结婚已经25年了，我无法想象没有她的生活。我们一起养育了三个孩子，他们带来了无尽的快乐和挑战。

## 本书中使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

*等宽字体*

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**等宽粗体**

显示用户应按原样输入的命令或其他文本。

*等宽斜体*

显示应替换为用户提供的值或由上下文确定的值的文本。

> **提示**

此元素表示提示或建议。

> **注意**

此元素表示一般性说明。

> **警告**

此元素表示警告或注意事项。

## 使用代码示例

补充材料（代码示例、练习等）可从 [https://github.com/kyclark/biofx_python](https://github.com/kyclark/biofx_python) 下载。

如果您对使用代码示例有技术问题或遇到问题，请发送电子邮件至 [bookquestions@oreilly.com](mailto:bookquestions@oreilly.com)。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制大部分代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发O'Reilly书籍中的示例则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中的大量示例代码纳入产品文档则需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和ISBN。例如：“*Book Title* by Some Author (O’Reilly). Copyright 2012 Some Copyright Holder, 978-0-596-xxxx-x。”

如果您觉得您对代码示例的使用超出了合理使用或上述许可的范围，请随时通过 [permissions@oreilly.com](mailto:permissions@oreilly.com) 联系我们。

## O'Reilly在线学习

> **注意**

40多年来，*O'Reilly Media* 一直提供技术和商业培训、知识和见解，帮助企业取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O'Reilly的在线学习平台为您提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自O'Reilly和200多家其他出版商的大量文本和视频。欲了解更多信息，请访问 [http://oreilly.com](http://oreilly.com)。

## 如何联系我们

请将有关本书的意见和问题寄给出版商：

- O'Reilly Media, Inc.
- 1005 Gravenstein Highway North
- Sebastopol, CA 95472
- 800-998-9938（美国或加拿大）
- 707-829-0515（国际或本地）
- 707-829-0104（传真）

我们为本书设有一个网页，上面列出了勘误、示例和任何其他信息。

发送电子邮件至 [bookquestions@oreilly.com](mailto:bookquestions@oreilly.com) 以评论或提出有关本书的技术问题。

有关我们书籍和课程的新闻和信息，请访问 http://oreilly.com。

在Facebook上找到我们：http://facebook.com/oreilly

在Twitter上关注我们：http://twitter.com/oreillymedia

在YouTube上观看我们：http://www.youtube.com/oreillymedia

1 以罗莎琳德·富兰克林命名，她本应因其在发现DNA结构方面的贡献而获得诺贝尔奖。

## 关于作者

肯·尤恩斯-克拉克已经编程大约25年了。在北德克萨斯大学经历了从音乐开始到英国文学结束的曲折本科教育后，他在工作中学习了各种各样的编程语言。最终他进入了一个生物信息学实验室，觉得这比他以前做过的任何事情都酷得多，于是他坚持了下来。肯住在亚利桑那州图森市，他于2019年从亚利桑那大学获得了生物系统工程硕士学位。当他不编码时，他喜欢烹饪、演奏音乐、骑自行车以及与妻子和三个非常有趣的孩子在一起。

# 第一部分。Rosalind.info挑战

本部分的章节探讨了Python的语法和工具元素，这些元素将帮助你编写结构良好、文档齐全、经过测试且可重现的程序。我将解决来自 [Rosalind.info](http://Rosalind.info) 网站的前14个挑战。这些问题简短而集中，因此提供了许多不同的解决方案，将帮助我们探索Python。我还将教你如何一步一步地编写程序，使用测试来指导你，并让你知道何时完成。

# 第1章。四核苷酸频率：计数事物

计算DNA中的碱基可能是生物信息学的“Hello, World!”。[Rosalind DNA挑战](http://rosalind.info/problems/dna/) 描述了一个程序，该程序将接受一个DNA序列，并打印出其中A、C、G和T的数量。在Python中计数事物的方法出奇地多，我将探讨这门语言提供的功能。我还将演示如何编写一个结构良好、文档齐全的程序，该程序会验证其参数，以及如何编写和运行测试以确保程序正确工作。

在本章中，你将学习：

- 如何使用 `new.py` 启动一个新程序
- 如何使用 `argparse` 定义和验证命令行参数
- 如何使用 `pytest` 运行测试套件
- 如何迭代字符串的字符
- 计数集合中元素的方法
- 如何格式化字符串

## 开始之前

在开始之前，请确保你已阅读前言中的“获取代码和测试”。一旦你有了代码仓库的本地副本，请切换到 `01_dna` 目录：

```
$ cd 01_dna
```

这里你会找到几个*solution*.py程序，以及测试和输入数据，用于验证程序是否正确运行。为了了解你的程序应如何工作，首先将第一个解决方案复制为名为dna.py的程序：

```
$ cp solution1_iter.py dna.py
```

现在，运行程序时不带参数，或使用-h或--help标志。它将打印使用文档（注意*usage*是输出的第一个词）：

```
$ ./dna.py
usage: dna.py [-h] DNA
dna.py: error: the following arguments are required: DNA
```

> **注意**

如果遇到“permission denied”之类的错误，你可能需要运行`chmod +x dna.py`来更改程序模式，添加可执行位。

这是可复现性的首要要素之一。*程序应提供关于其工作方式的文档。*虽然通常会有README文件甚至论文来描述程序，但程序本身必须提供关于其参数和输出的文档。我将向你展示如何使用argparse模块来定义和验证参数，以及生成文档，这意味着程序生成的使用说明不可能出错。与README文件、变更日志等可能很快与程序开发脱节的情况相比，我希望你能认识到这种文档非常有效。

从使用说明行可以看出，程序期望像*DNA*这样的参数，因此让我们给它一个序列。如Rosalind页面所述，程序按顺序打印A、C、G和T每个碱基的计数，每个计数之间用单个空格分隔：

```
$ ./dna.py ACCGGGTTTT
1 2 3 4
```

当你在Rosalind.info网站上解决挑战时，程序的输入将作为下载文件提供；因此，我将编写程序，使其也能读取文件内容。我可以使用cat程序（用于*concatenate*）打印*tests/inputs*目录中某个文件的内容：

```
$ cat tests/inputs/input2.txt
AGCTTTTCATTCTGACTGCAACGGGCAATATGTCTCTGTGTGGATTAAAAAAAGAGTGTCTGATAGCAGC
```

这与网站示例中显示的序列相同。因此，我知道程序的输出应该是：

```
$ ./dna.py tests/inputs/input2.txt
20 12 17 21
```

在整本书中，我将使用pytest工具运行测试，以确保程序按预期工作。当我运行**pytest**命令时，它将递归搜索当前目录中的测试和看起来像测试的函数。注意，如果你在Windows上，可能需要运行**python3 -m pytest**或**pytest.exe**。现在运行它，你应该会看到类似以下的内容，表明程序通过了*tests/dna_test.py*文件中找到的所有四个测试：

```
$ pytest
============================= test session starts =============================
...
collected 4 items

tests/dna_test.py ....
[100%]
============================== 4 passed in 0.41s ==============================
```

> 提示

测试软件的一个关键要素是*使用已知输入运行程序，并验证其产生正确输出*。虽然这似乎是一个显而易见的想法，但我曾不得不反对那些只是运行程序但从不验证其行为是否正确的“测试”方案。

## 使用new.py创建程序

如果你复制了其中一个解决方案，如前一节所示，请删除该程序，以便从头开始：

```
$ rm dna.py
```

在查看我的解决方案之前，我希望你尝试解决这个问题。如果你认为已掌握所有必要信息，请随时跳过，使用pytest运行提供的测试，编写自己的dna.py版本。如果你想一步步跟随我学习如何编写结构良好的Python程序和测试，请继续阅读。

本书中的每个程序都将接受一些命令行参数，并生成一些输出，如命令行上的文本或新文件。我将始终使用前言中描述的new.py程序来创建一个基本的、结构良好的程序。*这不是强制要求*。你可以按照自己的方式编写程序，从任何起点开始，但你的程序应具有相同的功能，如生成使用说明和正确验证参数。

在*01_dna*目录中创建你的dna.py程序，因为该目录包含程序的测试文件。以下是我将如何开始dna.py程序。--purpose参数将用于程序的文档中：

```
$ new.py --purpose 'Tetranucleotide frequency' dna.py
Done, see new script "dna.py."
```

如果你运行新的dna.py程序，你会看到它定义了许多命令行程序常见的不同类型的参数：

```
$ ./dna.py --help
usage: dna.py [-h] [-a str] [-i int] [-f FILE] [-o] str

Tetranucleotide frequency ❶

positional arguments:
  str                     A positional argument ❷

optional arguments:
  -h, --help              show this help message and exit ❸
  -a str, --arg str       A named string argument (default: ) ❹
  -i int, --int int       A named integer argument (default: 0) ❺
  -f FILE, --file FILE    A readable file (default: None) ❻
  -o, --on                A boolean flag (default: False) ❼
```

- ❶ new.py中的--purpose用于描述程序。
- ❷ 程序接受一个位置字符串参数。
- ❸ -h和--help标志由argparse自动添加，将触发使用说明。
- ❹ 这是一个命名选项，具有短（-a）和长（--arg）名称，用于字符串值。
- ❺ 这是一个命名选项，具有短（-i）和长（--int）名称，用于整数值。
- ❻ 这是一个命名选项，具有短（-f）和长（--file）名称，用于文件参数。
- ❼ 这是一个布尔标志，当存在-o或--on时为True，当它们不存在时为False。

此程序只需要str位置参数，你可以使用DNA作为metavar值，向用户指示参数的含义。删除所有其他参数。注意，你永远不需要定义-h和--help标志，因为argparse内部使用它们来响应使用请求。看看你是否能修改程序，直到它产生以下使用说明。如果你暂时无法产生使用说明，别担心。我将在下一节中展示。

```
$ ./dna.py -h
usage: dna.py [-h] DNA

Tetranucleotide frequency

positional arguments:
  DNA         Input DNA sequence

optional arguments:
  -h, --help  show this help message and exit
```

如果你能成功做到这一点，我想指出这个程序将恰好接受一个位置参数。如果你尝试用0个或2个或更多参数运行它，你会看到程序会抱怨任何额外的参数：

```
$ ./dna.py AACC GGTT
usage: dna.py [-h] DNA
dna.py: error: unrecognized arguments: GGTT
```

同样，程序将拒绝任何未知的标志或选项。只需很少的代码行，你就构建了一个有文档的程序，验证程序的参数。这是迈向可复现性的非常基本且重要的一步。

## 使用argparse

new.py创建的程序使用argparse模块来定义程序的参数、验证参数是否正确，并为用户创建使用文档。argparse模块是标准Python模块，这意味着它始终存在。还有其他模块可以完成这些事情，你可以自由使用任何你喜欢的代码来处理程序的这一方面。只要确保你的程序能通过测试即可。

我为*Tiny Python Projects*编写了一个new.py版本，你可以在[该项目的GitHub仓库的bin目录中](https://github.com/...)找到它，它比我前言中描述的版本更简单，因为那个版本是为初学者编写的。让我们首先看看添加参数后dna.py程序的样子：

```python
#!/usr/bin/env python3 ❶
""" Tetranucleotide frequency """ ❷

import argparse ❸

# -------------------------------------------------
def get_args(): ❹
    """ Get command-line arguments """ ❺

    parser = argparse.ArgumentParser(❻
        description='Tetranucleotide frequency',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('dna', metavar='DNA', help='Input DNA sequence') ❼

    return parser.parse_args() ❽

# -------------------------------------------------
def main(): ❾
    """ Make a jazz noise here """

    args = get_args() ❿
```

print(args.dna) ①

# --------------------------------------------------
if __name__ == '__main__': ②
    main()
```

① 通俗的 *shebang* (#!) 告诉操作系统使用 env 命令（*环境*）来查找 python3 以执行程序的其余部分。

② 这是整个程序或模块的 *docstring*（文档字符串）。

③ 我导入 argparse 模块来处理命令行参数。

④ 我总是定义一个 `get_args()` 函数来处理 argparse 代码。

⑤ 这是函数的文档字符串。

⑥ parser 对象用于定义程序的参数。

⑦ 定义一个 `dna` 参数，它将是位置参数，因为名称 *dna* **不**以破折号开头。*metavar* 是参数的简短描述，将出现在简短用法中。不需要其他参数。

⑧ 函数返回解析参数的结果。帮助标志或参数的任何问题都会导致 argparse 打印用法说明/错误消息并退出程序。

⑨ 本书中的所有程序都将从 `main()` 函数开始。

⑩

`main()` 中的第一步总是调用 `get_args()`。如果此调用成功，则参数必须是有效的。

1.  *DNA* 值在 `args.dna` 属性中可用，因为这是参数的名称。
2.  这是 Python 程序中的一个常见惯用法，用于检测程序何时被执行（而不是被导入）并执行 `main()` 函数。

> **注意**

*shebang* 行在程序作为程序（如 `./dna.py`）被调用时由 Unix shell 使用。它在 Windows 上不起作用，你需要输入 `python.exe dna.py` 来运行程序。

虽然这段代码完全足够，但 `get_args()` 的 `return` 是一个 *动态生成* 的 `argparse.Namespace` 对象。也就是说，我使用像 `parser.add_argument()` 这样的代码在 *运行时* 修改此对象的结构，因此 Python 无法在 *编译时* 确定解析后的参数中将有哪些属性或它们的类型。虽然对你来说可能很明显，只能有一个必需的字符串参数，但代码中根本没有足够的信息让 Python 辨别这一点。

要了解为什么这可能是个问题，请修改 `main()` 函数以引入类型错误。也就是说，让我们故意误用 `args.dna` 值的 *类型*。除非另有说明，`argparse` 从命令行返回的所有参数值都是字符串。如果你尝试将字符串 `args.dna` 除以整数值 2，Python 将引发异常并使程序崩溃：

```
def main():
    args = get_args()
    print(args.dna / 2) ❶
```

❶ 将字符串值除以整数将产生异常。

如果你运行程序，它会按预期崩溃：

```
$ ./dna.py ACGT
Traceback (most recent call last):
  File "./dna.py", line 30, in <module>
    main()
  File "./dna.py", line 25, in main
    print(args.dna / 2)
TypeError: unsupported operand type(s) for /: 'str' and 'int'
```

我们强大的大脑知道这是一个不可避免的错误，但 Python 看不到问题。我需要的是一个 *静态* 的参数定义，在程序运行时无法修改。继续阅读，了解类型注解和其他工具如何检测这类错误。

## 用于查找代码中错误的工具

这里的目标是编写正确、可重现的 Python 程序，那么是否有办法发现和避免像在数值运算中误用 `str` 这样的问题？python3 解释器没有发现任何阻止我运行代码的问题。也就是说，程序在 *语法上* 是正确的，因此上一节中的代码产生了一个 *运行时错误*，因为错误仅在执行程序时发生。多年前我在一个团队工作时，我们开玩笑说：“如果它能编译，就发布它！”在 Python 中编码时，这显然是一种短视的方法。

我可以使用像 linters 和类型检查器这样的工具来发现代码中的某些问题。*Linters* 是检查程序风格和许多超出错误语法的错误的工具。`pylint` 工具是一个流行的 Python linter，我几乎每天都在使用。它能找到这个问题吗？显然不能，因为它给出了最大的赞：

```
$ pylint dna.py
--------------------------------------------------------------------------------
Your code has been rated at 10.00/10 (previous run: 9.78/10, +0.22)
```

`flake8` 工具是另一个我经常与 pylint 结合使用的 linter，因为它会报告不同类型的错误。当我运行 `flake8 dna.py` 时，我没有得到任何输出，这意味着它没有发现任何需要报告的错误。

`mypy` 工具是 Python 的静态 *类型检查器*，这意味着它旨在发现误用的类型，例如试图将字符串除以数字。pylint 和 flake8 都不是为捕获类型错误而设计的，所以我不能合理地惊讶它们错过了这个错误。

那么 mypy 怎么说呢？

```
$ mypy dna.py
Success: no issues found in 1 source file
```

嗯，这有点令人失望；然而，你需要理解 mypy 未能报告问题 *是因为没有类型信息*。也就是说，mypy 没有信息说将 `args.dna` 除以 2 是错误的。我会修复这个问题。

## 使用 Python 的交互式解释器

在下一节中，我想向你展示如何使用 Python 的交互式解释器 `python3` 来运行简短的代码片段。这种接口有时被称为 REPL，代表 *Read-Evaluate-Print-Loop*（读取-求值-打印-循环），我发音时让它有点押韵 *pebble*（鹅卵石）。每次你在 REPL 中输入代码时，Python 会立即读取并求值表达式，打印结果，然后循环回来等待更多输入。

使用 REPL 对你来说可能是新的，所以让我们花点时间介绍一下这个想法。虽然我将演示使用 `python3`，但你可能更喜欢使用 `idle3`、`ipython`、Jupyter Notebook 或 IDE（集成开发环境）如 VS Code 中的 Python 控制台，如图 1-1 所示。

![](img/ad36d6023e719f42771e26fc2ec1679b_39_0.png)

*图 1-1。你可以在 VS Code 中运行交互式 Python 解释器。*

无论你选择什么，我 *强烈* 鼓励你自己输入所有示例。你将从与 Python 解释器的交互中学到很多。要启动 REPL，输入 **python3**（或者在你的计算机上可能只是 **python**，如果它指向最新版本。这是在我的计算机上的样子：

```
$ python3
Python 3.9.1 (v3.9.1:1e5d33e9b9, Dec  7 2020, 12:10:52)
[Clang 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

标准的 `python3` REPL 使用 `>>>` 作为提示符。确保你不要输入 `>>>` 提示符，只输入后面的文本。例如，如果我这样演示两个数字相加：

```
>>> 3 + 5
8
```

你应该只输入 `3 + 5<Enter>`。如果你包含了前面的提示符，你会得到一个错误：

```
>>> >>> 3 + 5
  File "<stdin>", line 1
    >>> 3 + 5
      ^
SyntaxError: invalid syntax
```

我特别喜欢使用 REPL 来阅读文档。例如，输入 `help(str)` 来阅读 Python 的字符串类。在帮助文档中，你可以使用 F 键、Ctrl-F 或空格键向前移动，使用 B 键或 Ctrl-B 向后移动。按 `/` 键后跟一个字符串然后按 Enter 来搜索。要离开帮助，按 Q。要退出 REPL，输入 `exit()` 或 Ctrl-D。好的，这些足以开始了。

## 介绍命名元组

本书中的所有程序都将使用命名元组数据结构从 `get_args()` 返回参数。元组本质上是不可变的列表，它们通常用于表示 Python 中的记录类型数据结构。这有很多内容需要展开，所以让我们回到列表。

首先，*列表* 是项目的有序序列。项目可以是异构的；理论上，这意味着所有项目可以是不同的类型，但在实践中，混合类型通常是个坏主意。我将使用 `python3` REPL 来演示列表的一些方面。我建议你使用 `help(list)` 来阅读文档。

使用空方括号 (`[]`) 创建一个空列表来保存序列：

```
>>> seqs = []
```

`list()` 函数也会创建一个新的空列表：

```
>>> seqs = list()
```

通过使用 `type()` 函数返回变量的类型来验证这是一个列表：

```
>>> type(seqs)
<class 'list'>
```

列表有方法可以将值添加到列表末尾，比如 `list.append()` 添加一个值：

```
>>> seqs.append('ACT')
>>> seqs
['ACT']
```

以及 `list.extend()` 添加多个值：

```
>>> seqs.extend(['GCA', 'TTT'])
>>> seqs
['ACT', 'GCA', 'TTT']
```

如果你在 REPL 中单独输入变量，它将被字符串化为文本表示：

## 这里的 Sequence 到底是什么？

```
>>> type(Sequence)
<class 'type'>
```

我刚刚创建了一个新类型。你可能会把 `Sequence()` 函数称为工厂函数，因为它是一个用于生成 `Sequence` 类新对象的函数。这些工厂函数和类名通常采用首字母大写的命名约定，以示区别。

正如我可以使用 `list()` 函数创建一个新列表一样，我也可以使用 `Sequence()` 函数创建一个新的 `Sequence` 对象。我可以按位置传递 `id` 和 `seq` 值，以匹配它们在类中定义的顺序：

```
>>> seq1 = Sequence('CAM_0231669729', 'GTGTTTATTCAATGCTAG')
>>> type(seq1)
<class '__main__.Sequence'>
```

或者，我可以使用字段名称，并以任意顺序将它们作为键/值对传递：

```
>>> seq2 = Sequence(seq='GTGTTTATTCAATGCTAG', id='CAM_0231669729')
>>> seq2
Sequence(id='CAM_0231669729', seq='GTGTTTATTCAATGCTAG')
```

虽然可以使用索引来访问 ID 和序列：

```
>>> 'ID = ' + seq1[0]
'ID = CAM_0231669729'
>>> 'seq = ' + seq1[1]
'seq = GTGTTTATTCAATGCTAG'
```

但命名元组的全部意义在于使用字段名称：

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

我经常希望确保代码中的值不会被意外更改。Python 没有办法声明一个变量是 *常量* 或不可变的。元组默认是不可变的，我认为使用无法更改的数据结构来表示程序的参数是有道理的。输入是神圣不可侵犯的，应该（几乎）永远不被修改。

## 为命名元组添加类型

尽管 `namedtuple()` 很好，但我可以通过从 `typing` 模块导入 `NamedTuple` 类作为 `Sequence` 的基类来使其变得更好。此外，我可以使用这种语法为字段分配 *类型*。请注意，在 REPL 中需要使用空行来表示代码块已完成：

```
>>> from typing import NamedTuple
>>> class Sequence(NamedTuple):
...     id: str
...     seq: str
...
```

这是一种与 `namedtuple()` 不同的定义类的方式，`Sequence` 仍然是一个新类型：

```
>>> type(Sequence)
<class 'type'>
```

实例化新 `Sequence` 对象的代码是相同的：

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

由于我定义了两个字段都是 `str` 类型，你可能认为这 *不会* 工作：

```
>>> seq4 = Sequence(id='CAM_0231669729', seq=3.14)
```

很抱歉告诉你，Python 本身会忽略类型信息。你可以看到 `seq` 字段应该是 `str`，但实际上是 `float`：

```
>>> seq4
Sequence(id='CAM_0231669729', seq=3.14)
>>> type(seq4.seq)
<class 'float'>
```

那么这对我们有什么帮助呢？它在 REPL 中对我没有帮助，但在源代码中添加类型将允许像 `mypy` 这样的类型检查工具发现此类错误。

## 使用 NamedTuple 表示参数

我希望表示程序参数的数据结构包含类型信息。与 `Sequence` 类一样，我可以定义一个派生自 `NamedTuple` 类的类，在其中我可以 *静态地定义带有类型的数据结构*。我喜欢把这个类叫做 `Args`，但你可以随便叫它什么。我知道这看起来可能像是用大锤敲钉子，但是，相信我，这种细节在未来会得到回报。

以下是通过编辑最新的 `new.py` 文件产生的代码，该文件使用了 `typing` 模块中的 `NamedTuple` 类：

```
#!/usr/bin/env python3
"""Tetranucleotide frequency"""

import argparse
from typing import NamedTuple ❶

class Args(NamedTuple): ❷
    """ Command-line arguments """
    dna: str ❸

# -------------------------------------------------
def get_args() -> Args: ❹
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Tetranucleotide frequency',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('dna', metavar='DNA', help='Input DNA sequence')

    args = parser.parse_args() ❺

    return Args(args.dna) ❻

# -------------------------------------------------
def main() -> None: ❼
    """ Make a jazz noise here """
    args = get_args()
    print(args.dna / 2) ⑧

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

- 1. 从 `typing` 模块导入 `NamedTuple` 类。
- 2. 定义一个基于 `NamedTuple` 类的参数类。参见以下说明。
- 3. 该类有一个名为 `dna` 的字段，其类型为 `str`。
- 4. `get_args()` 函数上的类型注解表明它返回一个 `Args` 类型的对象。
- 5. 像以前一样解析参数。
- 6. 返回一个新的 `Args` 对象，其中包含来自 `args.dna` 的单个值。
- 7. `main()` 函数没有返回语句，因此它返回默认的 `None` 值。
- 8. 这是来自早期程序的类型错误。

> 注意
> 如果你对这个程序运行 `pylint`，你可能会遇到错误 “Inheriting NamedTuple, which is not a class. (inherit-non-class)” 和 “Too few public methods (0/2) (too-few-public-methods).” 你可以通过将 “inherit-non-class” 和 “too-few-public-methods” 添加到你的 `pylintrc` 文件的 “disable” 部分来禁用这些警告，或者使用 GitHub 仓库根目录中包含的 `pylintrc` 文件。

如果你运行这个程序，你会看到它仍然会产生相同的未捕获异常。flake8 和 pylint 都会继续报告程序看起来没问题，但看看 mypy 现在告诉我什么：

```
$ mypy dna.py
dna.py:32: error: Unsupported operand types for / ("str" and "int")
Found 1 error in 1 file (checked 1 source file)
```

错误信息显示，在 `dna.py` 的第 32 行，操作数（`/` 运算符¹ 的参数）存在问题。我混淆了字符串和整数值。

如果没有类型注解，mypy 将无法发现这个错误。如果没有 mypy 的这个警告，我将不得不运行我的程序，并确保执行包含错误的代码分支。在这种情况下，这相当明显且微不足道，但在一个包含数百或数千行代码（LOC）、具有许多函数和逻辑分支（如 `if/else`）的更大程序中，我可能不会偶然发现这个错误。我依赖类型和像 mypy（以及 pylint 和 flake8 等）这样的程序来纠正这类错误，而不是仅仅依赖测试，或者更糟的是，等待用户报告错误。

## 从命令行或文件读取输入

当你试图在 Rosalind.info 网站上证明你的程序有效时，你将下载一个包含程序输入的数据文件。通常，这些数据会比问题中描述的示例数据大得多。例如，这个问题的示例 DNA 字符串长度为 70 个碱基，但我为一次尝试下载的那个长度为 910 个碱基。

让我们使程序既能从命令行读取输入，也能从文本文件读取输入，这样你就不必从下载的文件中复制和粘贴内容。这是我常用的一种模式，我更喜欢在 `get_args()` 函数中处理这个选项，因为这涉及到处理命令行参数。

首先，修正程序，使其在没有除法的情况下打印 `args.dna` 的值：

```
def main() -> None:
    args = get_args()
    print(args.dna) ❶
```

❶ 移除除法类型错误。

检查它是否有效：

```
$ ./dna.py ACGT
ACGT
```

对于接下来的部分，你需要引入 `os` 模块来与你的操作系统交互。在顶部的其他导入语句中添加 `import os`，然后在你的 `get_args()` 函数中添加以下两行：

```
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Tetranucleotide frequency',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('dna', metavar='DNA', help='Input DNA sequence')

    args = parser.parse_args()

    if os.path.isfile(args.dna): ❶
        args.dna = open(args.dna).read().rstrip() ❷

    return Args(args.dna)
```

❶ 检查 `dna` 值是否是一个文件。
❷ 调用 `open()` 打开一个文件句柄，然后链接 `fh.read()` 方法返回一个字符串，再链接 `str.rstrip()` 方法移除尾随空白。

### 警告
`fh.read()` 函数会将*整个*文件读入一个变量。在这种情况下，输入文件很小，所以这应该没问题，但在生物信息学中，处理以 GB 为单位的文件非常常见。对大文件使用 `read()` 可能会使你的程序甚至整个计算机崩溃。稍后我将向你展示如何逐行读取文件以避免这种情况。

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

现在你有了一个灵活的程序，可以从两个来源读取输入。运行 `mypy dna.py` 以确保没有问题。

## 测试你的程序

你从 Rosalind 的描述中知道，给定输入 *ACGT*，程序应该打印 `1 1 1 1`，因为这分别是 A、C、G 和 T 的数量。在 *01_dna/tests* 目录中，有一个名为 *dna_test.py* 的文件，其中包含对 `dna.py` 程序的测试。我为你编写了这些测试，这样你就可以了解使用某种方法来确定你的程序何时正确是什么样子的。测试非常基础——给定一个输入字符串，程序应该打印出 4 种核苷酸的正确计数。当程序报告正确的数字时，它就工作了。

在 `01_dna` 目录中，我希望你运行 `pytest`（或在 Windows 上运行 `python3 -m pytest` 或 `pytest.exe`）。Pytest 将递归搜索所有名为 `test_*.py` 或 `*_test.py` 的文件。然后它会查看这些文件中是否有任何名称以 `test_` 开头的函数。当你运行 `pytest` 时，你会看到很多输出，其中大部分是失败的测试。为了理解为什么这些测试失败，让我们看看 `tests/dna_test.py` 模块：

```
""" Tests for dna.py """

import os
import platform
from subprocess import getstatusoutput, getoutput

PRG = './dna.py'
RUN = f'python {PRG}' if platform.system() == 'Windows' else PRG
TEST1 = ('./tests/inputs/input1.txt', '1 2 3 4')
TEST2 = ('./tests/inputs/input2.txt', '20 12 17 21')
TEST3 = ('./tests/inputs/input3.txt', '196 231 237 246')
```

1. 这是模块的文档字符串。
2. 标准的 `os` 模块将与操作系统交互。
3. `platform` 模块用于确定这是否在 Windows 上运行。
4. 从 `subprocess` 模块中，我导入了两个函数来运行 `dna.py` 程序并捕获子进程的输出和状态。
5. 以下几行是程序的全局变量。我倾向于避免使用全局变量，除了在我的测试中。在这里，我想定义一些我将在函数中使用的值。我喜欢使用大写名称来突出全局可见性。
6. `RUN` 变量决定了如何运行 `dna.py` 程序。在 Windows 上，必须使用 `python` 命令来运行 Python 程序，但在 Unix 平台上，`dna.py` 程序可以直接执行。
7. `TEST*` 变量是元组，定义了一个包含 DNA 字符串的文件以及程序对该字符串的预期输出。

`pytest` 模块将按照测试文件中定义的顺序运行 `test_` 函数。我经常组织我的测试，使它们从最简单的情况进展到更复杂的情况，因此在失败后继续通常没有意义。例如，第一个测试总是检查要测试的程序是否实际存在。如果它不存在，那么运行更多测试就没有意义了。我建议你使用 `-x` 标志运行 `pytest`，以指示 `pytest` 应在第一个失败的测试处停止，并使用 `-v` 标志以获得详细输出。

让我们看看第一个测试。函数名必须以 `test_` 开头，这样 `pytest` 才能找到它，所以这个函数叫做 `test_exists()`。在函数体中，我使用一个或多个 `assert` 语句来检查某个条件是否为真²。在这里，我断言程序 `dna.py` 存在。这就是为什么你的程序必须存在于这个目录中，否则测试将找不到它。

```
def test_exists(): ❶
    """ Program exists """

    assert os.path.exists(PRG) ❷
```

❶ 函数名必须以 `test_` 开头才能被 `pytest` 找到。
❷ `os.path.exists()` 函数在给定参数是一个文件时返回 `True`。如果它返回 `False`，则断言失败，因此此测试将失败。

我编写的下一个测试总是检查程序是否会为 `-h` 和 `--help` 标志产生使用说明。在这种情况下，我还检查它在无参数运行时是否也会这样做。`subprocess.getoutput()` 函数将使用三个参数运行 `dna.py`，从空字符串开始，然后是短帮助和长帮助标志。在每种情况下，我都希望看到程序打印出以单词 `usage` 开头的文本。这不是一个完美的测试。它不检查文档的内容，只检查输出看起来像是可能的使用说明。我不认为每个测试都需要完全详尽。

```
def test_usage():
    """ Prints usage with no args or for help """

    for arg in ['', '-h', '--help']: ❶
        out = getoutput(f'{RUN} {arg}') ❷
        assert out.lower().startswith('usage:') ❸
```

❶ 使用三个参数：空字符串以及帮助的短标志和长标志。
❷ 使用参数运行程序，并将输出捕获到 `out` 变量中。
❸ 断言程序的小写输出以文本 `usage:` 开头。

在测试的这一点上，我知道我有一个具有正确名称的程序，可以运行以产生文档。这意味着该程序至少在语法上是正确的，这是一个不错的起点。

## 运行程序以测试输出

现在我需要验证程序是否按预期工作。测试程序的方法有很多，我喜欢使用两种基本方法，可以称之为*由内向外*和*由外向内*。由内向外的方法从测试程序内部的单个函数开始。这通常被称为*单元*测试，因为函数可以被视为计算的基本单元，我将在解决方案部分介绍单元测试。我将从由外向内的方法开始。这意味着我将像用户一样从命令行运行程序。这是一种整体性方法，用于检查代码的各个部分能否协同工作以产生正确的输出，因此有时也称为*集成*测试。

第一个测试将DNA作为命令行参数传递，并检查程序是否产生格式正确的正确计数：

```python
def test_arg():
    """ Uses command-line arg """

    for file, expected in [TEST1, TEST2, TEST3]: ❶
        dna = open(file).read() ❷
        retval, out = getstatusoutput(f'{RUN} {dna}') ❸
        assert retval == 0 ❹
        assert out == expected ❺
```

- ❶ 将元组解包为包含DNA字符串的`file`名称和使用此输入运行程序时的预期值。
- ❷ 打开文件并从内容中读取DNA。
- ❸ 使用subprocess.getstatusoutput()函数运行给定的DNA字符串，该函数将返回程序的返回值和文本输出（也称为STDOUT，发音为*standard out*）。
- ❹ 断言返回值为0，表示成功（或0个错误）。
- ❺ 断言程序的输出是预期的数字字符串。

> **注意**
> 命令行程序通常通过返回非零值向操作系统指示错误。如果程序成功运行，它应该返回0。有时这个非零值可能与某个内部错误代码相关，但通常它只是表示出了问题。同样，我编写的程序将始终努力在成功运行时报告0，在出现错误时报告某个非零值。

下一个测试几乎相同，但这次我将文件名作为参数传递给程序，以验证它是否正确地从文件中读取DNA：

```python
def test_file():
    """ Uses file arg """

    for file, expected in [TEST1, TEST2, TEST3]:
        retval, out = getstatusoutput(f'{RUN} {file}') ❶
        assert retval == 0
        assert out == expected
```

- ❶ 与第一个测试的唯一区别是我传递的是文件名而不是文件内容。

现在你已经查看了测试，请返回并再次运行测试。这次，使用`pytest -xv`，其中`-v`标志用于详细输出。由于`-x`和`-v`都是短标志，你可以将它们组合为`-xv`或`-vx`。仔细阅读输出，并注意它试图告诉你程序正在打印DNA序列，但测试期望的是一串数字：

```
$ pytest -xv
============================= test session starts =============================
...

tests/dna_test.py::test_exists PASSED
[ 25%]
tests/dna_test.py::test_usage PASSED
[ 50%]
tests/dna_test.py::test_arg FAILED
[ 75%]

================================= FAILURES ==================================
_________________________________ test_arg ___________________________________

    def test_arg():
        """ Uses command-line arg """

        for file, expected in [TEST1, TEST2, TEST3]:
            dna = open(file).read()
            retval, out = getstatusoutput(f'{RUN} {dna}')
            assert retval == 0
>           assert out == expected ①
E           AssertionError: assert 'ACCGGGTTTT' == '1 2 3 4' ②
E             - 1 2 3 4
E             + ACCGGGTTTT

tests/dna_test.py:36: AssertionError
============================= short test summary info ============================
FAILED tests/dna_test.py::test_arg - AssertionError: assert 'ACCGGGTTTT' == '...
!!!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!!!!
```

```
============================= 1 failed, 2 passed in 0.35s ==============================
```

- ❶ 这行开头的`>`表示这是错误的来源。
- ❷ 程序的输出是字符串`ACCGGGTTTT`，但预期值是`1 2 3 4`。由于它们不相等，因此引发了`AssertionError`异常。

让我们修复它。如果你认为你知道如何完成程序，请直接跳到你自己的解决方案。首先，也许尝试运行你的程序，验证它是否报告了正确的A的数量：

```
$ ./dna.py A
1 0 0 0
```

然后是C：

```
$ ./dna.py C
0 1 0 0
```

以此类推，处理G和T。然后运行`pytest`，看看它是否通过所有测试。

在你有了一个可运行的版本后，考虑尝试尽可能多地找到不同的方法来获得相同的答案。这被称为*重构*程序。你需要从一个正确运行的东西开始，然后尝试改进它。改进可以通过多种方式来衡量。也许你找到一种方法，用更少的代码表达相同的想法，或者你找到一个运行更快的解决方案。无论你使用什么指标，都要持续运行`pytest`以确保程序正确。

## 解决方案1：迭代并计算字符串中的字符

如果你不知道从哪里开始，我将与你一起完成第一个解决方案。让我们考虑如何遍历DNA字符串中的所有碱基。用Python的术语来说，我想*迭代*字符串的字符。一个for循环可以做到这一点。我可以在REPL中通过赋值创建一个名为`dna`的变量：

```python
>>> dna = 'ACGT'
```

请注意，任何用引号括起来的值，无论是单引号还是双引号，都是字符串。即使在Python中，单个字符也被视为字符串。我经常使用`type()`函数来验证变量的类型，这里我看到`dna`属于`str`（字符串）类：

```python
>>> type(dna)
<class 'str'>
```

> **提示**
> 在REPL中阅读`help(str)`，看看你可以用字符串做的所有美妙事情。这种数据类型在基因组学中尤其重要，因为大部分数据都是字符串。

让我们看看我承诺给你的for循环。Python将字符串视为字符的有序序列，因此for循环将从头到尾访问每个字符：

```python
>>> for base in dna: ❶
...     print(base) ❷
...
A
C
G
T
```

- ❶ `dna`字符串中的每个字符都将被复制到`base`变量中。你可以将其称为`char`或`c`（代表*character*）或其他你喜欢的名称。
- ❷ 每次调用`print()`都会以换行符结束，因此你会看到每个碱基单独成行。

> **注意**
> 你看到的`...`是行继续符。REPL显示到目前为止输入的内容不是一个完整的表达式。你需要输入一个空行，让REPL知道你已经完成了代码块。

稍后你会看到for循环可以与列表、字典、集合和文件中的行一起使用——基本上任何可迭代的数据结构。这非常好。

## 计算核苷酸

现在你知道如何访问序列中的每个碱基，你需要计算每个碱基而不是打印它。这意味着你需要一些变量来跟踪四种核苷酸的数量。一种方法是创建四个变量来保存整数计数，每个碱基一个。我将通过将初始值设置为0来初始化四个计数变量：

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

## 变量命名约定

我本可以将变量命名为`countA`或`CountA`或`COUNTA`或`count_A`或任何其他方式，但我总是坚持使用[Python代码风格指南](https://www.python.org/dev/peps/pep-0008/)（也称为*PEP8*）中建议的命名约定，该指南指出函数和变量名“应该是小写的，单词之间用下划线分隔以提高可读性。”

无论哪种方式，我需要查看每个碱基并确定要*递增*哪个变量，使其增加1。例如，如果当前碱基是C，那么我应该递增`count_c`变量。我可以这样写：

```python
for base in dna:
    if base == 'C': ❶
        count_c = count_c + 1 ❷
```

- ❶ `==`运算符用于比较两个值是否相等。这里我想知道当前碱基是否等于字符串C。
- ❷ 将`count_c`设置为比当前值大1。

> **注意**
> `==`运算符用于比较两个值是否相等。它可以比较两个字符串或两个数字。我之前展示过，如果你混合字符串和数字，使用`/`进行除法会引发异常。如果你使用`==`比较混合类型，例如`'3' == 3`会发生什么？在不先比较类型的情况下，这是一个安全的运算符吗？

如图1-3所示，递增变量的一种更短的方法是使用`+=`运算符将右侧的值（通常是

## 编写并验证解决方案

使用前面的代码，你应该能够创建一个通过所有测试的程序。在编写过程中，我建议你定期运行 `pylint`、`flake8` 和 `mypy` 来检查源代码中可能存在的错误。我甚至更进一步，建议你为这些工具安装 `pytest` 扩展，以便你可以常规性地整合此类测试：

```
$ python3 -m pip install pytest-pylint pytest-flake8 pytest-mypy
```

或者，我在 GitHub 仓库的根目录下放置了一个 `requirements.txt` 文件，其中列出了我在各章节中将使用的各种依赖项。你可以使用以下命令安装所有这些模块：

```
$ python3 -m pip install -r requirements.txt
```

有了这些扩展，你可以运行以下命令，不仅运行 `tests/dna_test.py` 文件中定义的测试，还使用这些工具进行代码风格检查和类型检查：

```
$ pytest -xv --pylint --flake8 --mypy tests/dna_test.py
============================= test session starts =============================
...
tests/dna_test.py::.../dna_test.py::PYLINT SKIPPED
[ 12%]
tests/dna_test.py::FLAKE8 SKIPPED
[ 25%]
tests/dna_test.py::mypy PASSED
[ 37%]
tests/dna_test.py::test_exists PASSED
[ 50%]
tests/dna_test.py::test_usage PASSED
[ 62%]
tests/dna_test.py::test_arg PASSED
[ 75%]
tests/dna_test.py::test_file PASSED
[ 87%]
::mypy PASSED
[100%]
================================= mypy ==================================
Success: no issues found in 1 source file
============================= 6 passed, 2 skipped in 0.50s =============================
```

> **注意**
当缓存版本显示自上次测试以来没有任何更改时，某些测试会被跳过。使用 `---cache-clear` 选项运行 pytest 可以强制运行测试。此外，如果你的代码格式或缩进不正确，你可能会发现代码风格检查测试失败。你可以使用 yapf 或 black 自动格式化代码。大多数 IDE 和编辑器都会提供自动格式化选项。

这需要输入很多内容，所以我为你创建了一个快捷方式，即目录中的一个 *Makefile*：

```
$ cat Makefile
.PHONY: test
test:
    python3 -m pytest -xv --flake8 --pylint --pylint-rcfile=../pylintrc \
    --mypy dna.py tests/dna_test.py

all:
    ../bin/all_test.py dna.py
```

你可以阅读关于 Makefile 的附录以了解更多。目前，只需理解，如果你的系统上安装了 make，你可以使用命令 `make test` 来运行 *Makefile* 中 `test` 目标里的命令。如果你没有安装 make 或者不想使用它，那也没关系，但我建议你探索如何使用 Makefile 来记录和自动化流程。

编写通过测试的 `dna.py` 版本有很多方法，我鼓励你在阅读解决方案之前继续探索。最重要的是，我想让你习惯于修改程序然后运行测试以查看其是否有效的想法。这就是*测试驱动开发*的循环，我首先创建一些度量标准来判断程序何时正确运行。在这个例子中，这就是由 pytest 运行的 `dna_test.py` 程序。

测试确保我不会偏离目标，它们也让我知道何时满足了程序的要求。它们是规格说明（也称为 *specs*）的具体化身，是一个我可以执行的程序。否则，我如何知道一个程序何时工作或完成呢？

> *没有需求或设计，编程就是在空文本文件中添加错误的艺术。* - Louis Srygley

测试对于创建*可重现的程序*至关重要。除非你能绝对且自动地证明你的程序在使用良好和不良数据运行时的正确性和可预测性，否则你写的就不是好的软件。

## 解决方案

我在引言中编写的程序是 GitHub 仓库中的 *solution1_iter.py* 版本，因此我不再赘述该版本。我想向你展示几个从简单到复杂思想递进的替代解决方案。请不要认为这意味着它们从差到好。所有版本都通过了测试，因此它们都是同样有效的。重点是探索 Python 为解决常见问题提供了什么。请注意，我将省略它们都共有的代码，例如 `get_args()` 函数。

### 解决方案 2：创建一个 count 函数并添加单元测试

我想展示的第一个变体将把 `main()` 函数中所有进行计数的代码移动到一个 `count()` 函数中。你可以在程序中的任何位置定义这个函数，但我通常喜欢先放 `get_args()`，然后是 `main()`，接着是其他函数，但*在*调用 `main()` 的最后几行代码*之前*。

对于以下函数，你还需要导入 `typing.Tuple` 的值：

```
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

1. 类型注解清楚地表明该函数接受一个字符串并返回一个包含四个整数值的元组。
2. 这是从 `main()` 中提取出来的计数代码。
3. 我返回一个包含四个计数值的元组。

将这段代码移入函数有很多原因。首先，这实际上是一个计算单元——给定一个 DNA 字符串，返回四核苷酸频率——因此将其封装起来是有意义的。这将使 `main()` 更短、更可读，并且允许我为该函数编写单元测试。由于该函数名为 `count()`，我喜欢将单元测试命名为 `test_count()`。为了方便起见，我将这个函数放在了 `dna.py` 程序中 `count()` 函数的后面，而不是放在 `dna_test.py` 程序中。对于简短的程序，我倾向于将函数和单元测试一起放在源代码中，但随着项目规模的增长，我会将单元测试隔离到单独的模块中：

```
def test_count() -> None: ①
    """ Test count """

    assert count('') == (0, 0, 0, 0) ②
    assert count('123XYZ') == (0, 0, 0, 0)
    assert count('A') == (1, 0, 0, 0) ③
    assert count('C') == (0, 1, 0, 0)
    assert count('G') == (0, 0, 1, 0)
    assert count('T') == (0, 0, 0, 1)
    assert count('ACCGGGTTTT') == (1, 2, 3, 4)
```

① 函数名必须以 `test_` 开头才能被 pytest 发现。这里的类型注解表明测试不接受任何参数，并且由于它没有返回语句，因此返回默认的 `None` 值。

②

我喜欢用预期值和意外值来测试函数，以确保它们返回合理的结果。空字符串应该返回全零。

3. 其余的测试确保每个碱基都报告在正确的位置。

为了验证我的函数是否有效，我可以在 `dna.py` 程序上使用 pytest：

```
$ pytest -xv dna.py
============================= test session starts =============================
...

dna.py::test_count PASSED
[100%]

============================== 1 passed in 0.01s ===============================
```

第一个测试传递空字符串，期望得到零计数。老实说，这是一个判断问题。你可能决定你的程序应该向用户抱怨没有输入。也就是说，可以使用空字符串作为输入运行程序，这个版本将报告以下内容：

```
$ ./dna.py ""
0 0 0 0
```

同样，如果你传递一个空文件，你会得到相同的答案。`touch` 命令用于创建空文件：

```
$ touch empty
$ ./dna.py empty
0 0 0 0
```

在 Unix 系统上，`/dev/null` 是一个特殊的文件句柄，它不返回任何内容³：

```
$ ./dna.py /dev/null
0 0 0 0
```

你可能反而觉得没有输入是一个错误，并这样报告。测试的重要之处在于它迫使我思考这个问题。如果 `count()` 函数被赋予一个空字符串，它应该引发异常吗？我个人尽量避免异常，稍后我将探讨报告错误的各种选择。

现在我在 `dna.py` 代码中有了一个单元测试，我可以在该文件上运行 pytest 来查看它是否通过：

```
$ pytest -v dna.py
============================= test session starts =============================
...
dna.py::test_count PASSED [100%]
============================== 1 passed in 0.03s ==============================
```

当我编写代码时，我喜欢编写只做一件有限事情的函数，并使用尽可能少的参数。然后我喜欢编写一个 `test_` 加上函数名，通常在源代码中紧跟在函数之后。如果我发现我有很多这类单元测试，我可能会决定将它们移动到一个单独的文件中，并要求 pytest 执行该文件。

要使用这个新函数，像这样修改 `main()`：

```
def main() -> None:
    args = get_args()
    count_a, count_c, count_g, count_t = count(args.dna) ❶
    print('{} {} {} {}'.format(count_a, count_c, count_g, count_t)) ❷
```

1. 将从 `count()` 返回的四个值解包到单独的变量中。
2. 使用 `str.format()` 创建输出字符串。

让我们暂时关注一下 Python 的 `str.format()`。如图 1-4 所示，字符串 `'{}' '{}' '{}' '{}'` 是我想要生成的输出的模板，我正在*直接在字符串字面量上调用* `str.format()` 函数。这是 Python 中的一个常见惯用法，你也会在 `str.join()` 函数中看到。重要的是要记住，在 Python 中，即使是一个字面字符串（一个在源代码中用引号实际存在的字符串）也是一个*对象*，你可以在其上调用*方法*。

![](img/ad36d6023e719f42771e26fc2ec1679b_70_0.png)

字符串模板中的每个 `{}` 都是作为函数参数提供的某个值的占位符。使用此函数时，你需要确保占位符的数量与参数的数量相同。参数按照提供的顺序插入。我稍后会更多地讨论 `str.format()` 函数。

我不需要解包 `count()` 函数返回的元组。如果我通过在前面添加一个星号 (`*`) 来*展开*它，我可以将整个元组作为参数传递给 `str.format()` 函数。这告诉 Python 将元组扩展为其值：

```
def main() -> None:
    args = get_args()
    counts = count(args.dna) ❶
    print('{} {} {} {}'.format(*counts)) ❷
```

1. `counts` 变量是一个包含整数碱基计数的 4 元组。
2. `*counts` 语法会将元组扩展为格式字符串所需的四个值；否则，元组将被解释为单个值。

之前我只使用 `counts` 变量一次，所以我可以跳过赋值并将其缩减为一行：

```
def main() -> None:
    args = get_args()
    print('{} {} {} {}'.format(*count(args.dna))) ❶
```

1. 将 `count()` 的返回值直接传递给 `str.format()` 方法。

第一种解决方案可以说更容易阅读和理解，这比编写巧妙的代码更重要。不过，了解元组解包和变量展开是很好的，因为我将在后面的程序中使用这些想法。

## 解决方案 3：使用 str.count

之前的 `count()` 函数结果相当冗长。我可以使用 `str.count()` 方法用一行代码编写该函数。此函数将计算一个字符串在另一个字符串中出现的次数。让我在 REPL 中向你展示：

```
>>> seq = 'ACCGGGTTTT'
>>> seq.count('A')
1
>>> seq.count('C')
2
```

如果找不到字符串，它将报告 0，这使得即使输入序列缺少一个或多个碱基，也可以安全地计算所有 4 个核苷酸：

```
>>> 'AAA'.count('T')
0
```

以下是使用此想法的 `count()` 函数的新版本：

```
def count(dna: str) -> Tuple[int, int, int, int]:
    """ Count bases in DNA """

    return (dna.count('A'), dna.count('C'), dna.count('G'),
            dna.count('T'))
```

1. 签名与之前相同。
2. 对四种碱基中的每一种调用 `dna.count()` 方法。

这段代码更加简洁，我可以使用相同的单元测试来验证其正确性。这是一个关键点：*函数应该像黑匣子一样工作*。也就是说，我不知道也不关心盒子里发生了什么。某些东西进去，一个答案出来，我只真正关心答案是否正确。只要对外的契约——参数和返回值——保持不变，我就可以自由地改变盒子里发生的事情。

这是在 `main()` 函数中使用 Python 的 f-string 语法创建输出字符串的另一种方式：

```
def main() -> None:
    args = get_args()
    count_a, count_c, count_g, count_t = count(args.dna)
    print(f'{count_a} {count_c} {count_g} {count_t}')
```

1. 将元组解包为四个计数。
2. 使用 f-string 执行变量插值。

> 注意

它被称为 *f-string*，因为 `f` 在引号之前。我使用助记符 *format* 来提醒我这是为了格式化字符串。Python 还有一个 *raw* 字符串，前面是 `r`，我稍后会讨论。Python 中的所有字符串——裸字符串、f-字符串或 r-字符串——都可以用单引号或双引号括起来。这没有区别。

使用 f-string，`{}` 占位符可以执行*变量插值*，这是一个价值 50 美分的词，意思是将变量转换为其内容。这些花括号甚至可以执行代码。例如，`len()` 函数将返回字符串的长度，可以在括号内运行：

```
>>> seq = 'ACGT'
>>> f'The sequence "{seq}" has {len(seq)} bases.'
'The sequence "ACGT" has 4 bases.'
```

我通常发现 f-string 比使用 `str.format()` 的等效代码更容易阅读。你选择哪个主要是一个风格决定。我建议选择使你的代码更具可读性的那个。

## 解决方案 4：使用字典计算所有字符

到目前为止，我已经讨论了 Python 的字符串、列表和元组。下一个解决方案引入了字典，它们是键/值存储。我想展示一个 `count()` 函数的版本，它在内部使用字典，这样我就可以触及一些需要理解的重要点：

```
def count(dna: str) -> Tuple[int, int, int, int]: ❶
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

1. 在内部我将使用一个字典，但函数签名没有任何变化。
2. 初始化一个空字典来保存计数。
3. 使用 for 循环遍历序列。
4. 检查碱基是否尚未存在于字典中。
5. 将此碱基的值初始化为 0。
6. 将此碱基的计数增加 1。
7. 使用 `dict.get()` 方法获取每个碱基的计数或默认值 0。

同样，此函数的契约——类型签名——没有改变。它仍然是字符串输入和 4 元组整数输出。在函数内部，我将使用一个字典，我将使用空花括号初始化它：

```
>>> counts = {}
```

或者我可以使用 `dict()` 函数：

```
>>> counts = dict()
```

两者都不理想。我可以使用 `type()` 函数来检查这是一个字典：

```
>>> type(counts)
<class 'dict'>
```

`isinstance()` 函数是另一种检查变量类型的方法：

```
>>> isinstance(counts, dict)
True
```

我的目标是创建一个字典，其中每个碱基作为 *键*，其出现次数作为 *值*。例如，给定序列 ACCGGGTTT，我希望 counts 看起来像这样：

```
>>> counts
{'A': 1, 'C': 2, 'G': 3, 'T': 4}
```

我可以使用方括号和键名来访问任何值，如下所示：

```
>>> counts['G']
3
```

如果你尝试访问一个不存在的字典键，Python 会引发 KeyError 异常：

```
>>> counts['N']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'N'
```

使用 `in` 关键字来查看一个键是否存在于字典中：

```
>>> 'N' in counts
False
>>> 'T' in counts
True
```

由于我正在遍历序列中的每个碱基，我需要检查一个碱基是否存在于 counts 字典中。如果不存在，我需要将其初始化为 0。然后我可以安全地使用 `+=` 赋值来将碱基的计数增加 1：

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

最后，我想返回一个包含每个碱基计数的 4 元组。你可能认为这样会奏效：

```
>>> counts['A'], counts['C'], counts['G'], counts['T']
(1, 2, 3, 4)
```

问问自己，如果序列中缺少一个碱基会发生什么。这能通过我写的单元测试吗？绝对不能。它会在使用空字符串的第一个测试上失败，因为它会生成一个 KeyError 异常。

从字典中安全获取值的方法是使用 `dict.get()` 方法。如果键不存在，则返回 None：

```
>>> counts.get('T')
4
>>> counts.get('N')
```

## PYTHON 的 NONE 值

第二次调用看起来什么也没做，因为 REPL 没有显示 None。我将使用 `type()` 函数来检查返回值。NoneType 是 None 值的类型：

```
>>> type(counts.get('N'))
<class 'NoneType'>
```

虽然我可以使用 `==` 运算符来查看返回值是否为 None：

```
>>> counts.get('N') == None
True
```

PEP8 建议“与像 None 这样的单例进行比较时，应始终使用 `is` 或 `is not`，而不是相等运算符。”以下是检查值是否为 None 的规定方法：

```
>>> counts.get('N') is None
True
```

`dict.get()` 方法接受一个可选的第二个参数，该参数是当键不存在时返回的默认值，因此这是返回碱基计数 4 元组的最安全方式：

```
>>> counts.get('A', 0), counts.get('C', 0), counts.get('G', 0),
counts.get('T', 0)
(1, 2, 3, 4)
```

> **提示**
无论你在 `count()` 函数中写什么，请确保它能通过 `test_count()` 单元测试。

## 解决方案 5：仅计算所需的碱基

前面的解决方案会计算输入序列中的每个字符，但如果我只想计算 4 种核苷酸呢？在这个解决方案中，我将初始化一个字典，将所需碱基的值设为 0。我还需要引入 `typing.Dict` 来运行此代码：

```
def count(dna: str) -> Dict[str, int]:
    """ Count bases in DNA """

    counts = {'A': 0, 'C': 0, 'G': 0, 'T': 0}
    for base in dna:
        if base in counts:
            counts[base] += 1

    return counts
```

1.  签名现在表明我将返回一个字典，其键为字符串，值为整数。
2.  使用四个碱基作为键，值为 0 来初始化 counts 字典。
3.  遍历碱基。
4.  检查该碱基是否作为键存在于 counts 字典中。
5.  如果是，则将该碱基的计数增加 1。
6.  返回 counts 字典。

由于 `count()` 函数现在返回的是字典而不是元组，`test_count()` 需要更改：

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

1.  返回的字典将始终包含键 A、C、G 和 T。即使是空字符串，这些键也会存在并设置为 0。
2.  所有其他测试的输入相同，但现在我检查答案是否以字典形式返回。

编写这些测试时，请注意字典中键的顺序并不重要。以下代码中的两个字典内容相同，尽管它们的定义方式不同：

```
>>> counts1 = {'A': 1, 'C': 2, 'G': 3, 'T': 4}
>>> counts2 = {'T': 4, 'G': 3, 'C': 2, 'A': 1}
>>> counts1 == counts2
True
```

> 注意
我要指出，这里的 `test_count()` 函数不仅测试函数以确保其正确性，它还充当文档。阅读这些测试有助于我清晰地看到函数可能的输入和预期输出的结构。

以下是我需要如何更改 `main()` 函数以使用返回的字典：

```
def main() -> None:
    args = get_args()
    counts = count(args.dna)
    print('{} {} {} {}'.format(counts['A'], counts['C'], counts['G'],
          counts['T']))
```

1.  counts 现在是一个字典。
2.  使用 `str.format()` 方法，利用字典中的值创建输出。

## 解决方案 6：使用 collections.defaultdict

通过使用 `collections` 模块中的 `defaultdict()` 函数，我可以摆脱之前所有初始化字典和检查键等操作：

```
>>> from collections import defaultdict
```

当我使用 `defaultdict()` 函数创建一个新字典时，我告诉它值的默认类型。我不再需要在使用键之前检查它是否存在，因为 `defaultdict` 类型会自动使用默认类型的代表性值创建我引用的任何键。对于计算核苷酸的情况，我想使用 `int` 类型：

```
>>> counts = defaultdict(int)
```

默认的 `int` 值将是 0。任何对不存在键的引用都会导致它被创建，值为 0：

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
    """ Count bases in DNA """

    counts: Dict[str, int] = defaultdict(int)

    for base in dna:
        counts[base] += 1

    return counts
```

1.  counts 将是一个具有整数值的 defaultdict。这里的类型注解是 mypy 所要求的，以便它能确保返回值是正确的。
2.  我可以安全地增加该碱基的计数。

`test_count()` 函数看起来非常不同。我一眼就能看出答案与之前的版本非常不同：

```
def test_count() -> None:
    """ Test count """

    assert count('') == {}
    assert count('123XYZ') == {'1': 1, '2': 1, '3': 1, 'X': 1, 'Y': 1, 'Z': 1}
    assert count('A') == {'A': 1}
    assert count('C') == {'C': 1}
    assert count('G') == {'G': 1}
    assert count('T') == {'T': 1}
    assert count('ACCGGGTTTT') == {'A': 1, 'C': 2, 'G': 3, 'T': 4}
```

1.  给定一个空字符串，将返回一个空字典。
2.  注意字符串中的每个字符都是字典中的一个键。
3.  只有 "A" 存在，计数为 1。

鉴于返回的字典可能不包含所有碱基，`main()` 中的代码需要使用 `count.get()` 方法来检索每个碱基的频率：

```
def main() -> None:
    args = get_args()
    counts = count(args.dna)
    print(counts.get('A', 0), counts.get('C', 0), counts.get('G', 0),
          counts.get('T', 0))
```

1.  counts 将是一个可能不包含所有核苷酸的字典。
2.  使用 `dict.get()` 方法并设置默认值为 0 是最安全的。

## 解决方案 7：使用 collections.Counter

实际上我并不太喜欢最后三个解决方案，但我需要逐步讲解如何手动使用字典以及使用 `defaultdict()`，这样你才能体会到使用 `collections.Counter()` 的简洁性：

```
>>> from collections import Counter
>>> Counter('ACCGGGTTT')
Counter({'G': 3, 'T': 3, 'C': 2, 'A': 1})
```

最好的代码是你从未写过的代码，`Counter()` 是一个预包装的函数，它将返回一个字典，其中包含你传入的可迭代对象中项目的频率。你可能也会听到这被称为 *包* 或 *多重集*。这里的可迭代对象是一个由字符组成的字符串，因此我得到了与最后两个解决方案相同的字典，但 *没有编写任何代码*。

> 完美不是加到无可再加，而是减到无可再减。
—安东尼·德·圣-埃克苏佩里

它非常简单，你几乎可以省略 `count()` 和 `test_count()` 函数，直接将其集成到你的 `main()` 中：

```python
def main() -> None:
    args = get_args()
    counts = Counter(args.dna) ❶
    print(counts.get('A', 0), counts.get('C', 0), counts.get('G', 0),
          ❷ counts.get('T', 0))
```

❶ 计数结果将是一个字典，包含 `args.dna` 中各字符的频率。

❷ 使用 `dict.get()` 仍然是最安全的，因为我无法确定所有碱基都存在。

我可以说这段代码应该放在 `count()` 函数中并保留测试，但 `Counter()` 函数本身已经过测试，并且有明确的接口。我认为直接使用这个函数更合理。

## 进一步探索

上述解决方案仅处理以**大写文本**形式提供的 DNA。以小写字母形式提供 DNA 也并不少见。例如，在植物基因组学中，常用小写字母表示重复 DNA 区域。你该如何处理大小写混合的输入？

如果你选择为你的解决方案添加此功能，请执行以下操作：

- 添加一个混合大小写的新输入文件。
- 在 `tests/dna_test.py` 中添加一个测试，使用这个新文件并指定不区分大小写的预期计数。
- 运行新测试并确保你的程序失败。
- 修改程序，直到它能通过新测试以及所有之前的测试。

使用字典来计数所有可用字符的解决方案似乎更灵活。也就是说，有些测试只考虑 A、C、G 和 T 这四种碱基，但如果输入序列使用 IUPAC 编码来表示测序中可能的模糊性，那么程序就必须完全重写。一个硬编码只查找 4 种核苷酸的程序对于使用不同字母表的蛋白质序列也将毫无用处。考虑编写一个程序版本，对于找到的每个碱基，在第一列打印碱基，在第二列打印其频率。允许用户按任一列升序或降序排序。

## 回顾

这章内容相当丰富。接下来的章节会稍短一些，因为我将在此基础上构建许多已涵盖的基础概念。以下是我涵盖的内容：

- 你可以使用 `new.py` 程序来创建一个 Python 程序的基本结构，该程序使用 `argparse` 接受和验证命令行参数。
- `pytest` 模块将运行所有名称类似 `test_` 的函数，并报告通过测试的结果。
- 单元测试针对函数，集成测试检查程序是否作为一个整体正常工作。
- 像 `pylint`、`flake8` 和 `mypy` 这样的程序可以发现代码中的各种错误。你也可以让 `pytest` 自动运行测试，以查看你的代码是否通过这些检查。
- 复杂的命令可以存储为 *Makefile* 中的一个目标，并使用 `make` 命令执行。
- 有多种方法可以计算字符串中的所有字符。`collections.Counter()` 可能是创建字母频率字典的最简单方法。
- 你可以使用类型注解变量和函数，并使用 `mypy` 来确保类型使用正确。
- Python REPL 是一个交互式工具，用于执行代码示例和阅读文档。
- Python 社区通常遵循 PEP8 等风格指南。像 `yapf` 和 `black` 这样的工具可以根据这些建议自动格式化代码，而像 `pylint` 和 `flake8` 这样的工具会报告与指南的偏差。
- Python 字符串、列表、元组和字典是非常强大的数据结构，每个都有有用的方法和丰富的文档。
- 你可以创建一个自定义的、不可变的、带类型的类，该类派生自命名元组。

你可能想知道这七个解决方案中哪个是“最佳”的。正如生活中的许多事情一样，这取决于具体情况。有些程序编写起来更短、更容易理解，但在处理大型数据集时可能表现不佳。在第 2 章中，我将向你展示如何*基准测试*程序，让它们在多次运行中使用大型输入相互竞争，以确定哪个性能最佳。

1 这里的 `/` 运算符是一个*二元*函数（*bi* 意为 *二*，*nary* 意为 *数*），写作一个标点符号，位于其两个参数*之间*。我也可以 `import operator` 来使用 `operator.truediv()` 函数，但 `/` 语法看起来像我们从小在学校里写的数学，因此对大多数人来说通常更容易理解。

2 布尔类型是 `True` 或 `False`，但许多其他数据类型是*真值*或相反的*假值*。空字符串（`""`）是假值，因此任何非空字符串都是真值。数字 `0` 是假值，因此任何非零值都是真值。空列表、集合或字典是假值，因此任何非空的这些类型都是真值。

3 你也可以将不需要看到的输出重定向到 `/dev/null`，它将被丢弃。例如，在 bash 中，我可以执行 `some_command 2>/dev/null` 来忽略来自文件句柄 2 的所有错误，该句柄称为 STDERR，发音为 *standard error*。

# 第 2 章 将 DNA 转录为 mRNA：修改字符串，读写文件

为了表达维持生命所需的蛋白质，DNA 的某些区域必须被转录成一种称为*信使 RNA* (mRNA) 的 RNA 形式。虽然 DNA 和 RNA 之间有许多迷人的生化差异，但就我们的目的而言，唯一的区别是 DNA 序列中代表碱基*胸腺嘧啶*的所有字符 “T” 都需要更改为代表*尿嘧啶*的字母 “U”。正如 [Rosalind RNA 页面](http://rosalind.info/problems/rna/) 上所述，我将向你展示如何编写的程序将接受像 “ACGT” 这样的 DNA 字符串，并打印转录后的 RNA “ACGU”。我可以使用 Python 的 `str.replace()` 函数在一行内完成此操作：

```python
>>> 'GATGGAACTTGACTACGTAAATT'.replace('T', 'U')
'GAUGGAACUUGACUACGUAAAUU'
```

你在第 1 章已经看到了如何编写一个程序来从命令行或文件接受 DNA 并打印结果，所以如果你再做一遍，你不会学到太多。我将通过解决生物信息学中一个非常常见的模式使这个程序更有趣。也就是说，我将展示如何处理一个或多个输入文件，并将结果放入输出目录。例如，获得测序运行的结果作为需要进行质量检查和过滤的文件目录是很常见的，清理后的序列会进入某个新目录供你分析。这里的输入文件包含 DNA 序列，每行一个，我将把 RNA 序列写入输出目录中同名的文件。

在本章中，你将学习：

- 如何编写一个程序来要求一个或多个文件输入
- 如何创建目录
- 如何读写文件
- 如何修改字符串

## 开始

先尝试运行其中一个解决方案，看看你的程序应该如何工作，可能会有所帮助。首先切换到 `02_rna` 目录，并将第一个解决方案复制为程序 `rna.py`：

```bash
$ cd 02_rna
$ cp solution1_str_replace.py rna.py
```

使用 `-h` 标志请求程序的用法：

```bash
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

❶ 方括号 (`[]`) 括起来的参数是可选的。`[FILE ...]` 语法意味着此参数可以重复。

❷ 输入 `FILE` 参数将是位置参数。

❸ 输出目录是一个选项，默认值为 `out`。

该程序的目标是处理每个包含一个或多个 DNA 序列的文件。以下是第一个测试输入文件：

```bash
$ cat tests/inputs/input1.txt
GATGGAACTTGACTACGTAAATT
```

使用此输入文件运行 `rna.py` 并注意输出：

```bash
$ ./rna.py tests/inputs/input1.txt
Done, wrote 1 sequence in 1 file to directory "out".
```

现在应该有一个 *out* 目录，其中包含一个名为 *input1.txt* 的文件：

```bash
$ ls out/
input1.txt
```

该文件的内容应与输入 DNA 序列匹配，但所有 *T* 都已更改为 *U*：

```bash
$ cat out/input1.txt
GAUGGAACUUGACUACGUAAAUU
```

你应该使用多个输入运行程序，并验证在输出目录中得到多个文件。这里我将使用所有测试输入文件，输出目录名为 *rna*。注意摘要文本如何正确使用 *sequence(s)* 和 *file(s)* 的单复数形式：

```bash
$ ./rna.py --out_dir rna tests/inputs/*
Done, wrote 5 sequences in 3 files to directory "rna".
```

## 定义程序的参数

从前面的用法可以看出，你的程序应接受以下参数：

## 定义可选参数

修改 `get_args()` 函数以接受上一节描述的参数。首先，定义 `out_dir` 参数。我建议你将 `new.py` 生成的 `-a|--arg` 选项修改为如下形式：

```
parser.add_argument('-o',
                    '--out_dir',
                    help='Output directory',
                    metavar='DIR',
                    type=str,
                    default='out')
```

- 这是短标志名。短标志以单个破折号开头，后跟单个字符。
- 这是长标志名。长标志以两个破折号开头，后跟比短标志更易记的字符串。这也将是 `argparse` 用于访问该值的名称。
- 这将被纳入用法说明中以描述该参数。
- metavar 是在用法说明中显示的简短描述。
- 所有参数的默认类型都是 `str`（字符串），因此这在技术上是多余的，但将其记录下来仍然是个好主意。
- 默认值将是字符串 `out`。如果在定义参数时未指定默认属性，则默认值将为 None。

## 定义一个或多个必需的位置参数

对于 FILE 值，我可以将默认的 `-f|--file` 参数修改为如下形式：

```
parser.add_argument('file',
                    help='Input DNA file(s)',
                    metavar='FILE',
                    nargs='+',
                    type=argparse.FileType('rt'))
```

- 移除 `-f` 短标志和 `--file` 前的两个破折号，使其成为一个名为 `file` 的*位置*参数。可选参数以破折号开头，而位置参数则不以破折号开头。
- 帮助字符串表明该参数应为一个或多个包含 DNA 的文件。
- 此字符串在简短用法中打印，以指示该参数是一个文件。
- 这表示参数的数量。`+` 表示需要一个或多个值。
- 这是 `argparse` 将强制执行的实际类型。我要求任何值都必须是可读的文本（rt）文件。

## 使用 nargs 定义参数数量

我使用 `nargs` 来描述程序的*参数数量*。你可以为此使用三个可能的值，如表 2-1 所示。

表 2-1. `nargs` 的可能值

| 符号 | 含义 |
| :--- | :--- |
| ? | 零个或一个 |
| * | 零个或多个 |
| + | 一个或多个 |

当你在 `nargs` 中使用 `+` 时，`argparse` 将以列表形式提供参数。即使只有一个参数，你也会得到一个包含一个元素的列表。你永远不会得到一个空列表，因为至少需要一个参数。

## 使用 argparse.FileType 验证文件参数

`argparse.FileType()` 功能极其强大，使用它可以为你节省大量验证文件输入的时间。当你使用此类型定义参数时，如果任何参数不是文件，`argparse` 将打印错误消息并停止程序执行。例如，我假设你的 `02_dna` 目录中没有名为 *blargh* 的文件。注意当我传递该值时的结果：

```
$ ./rna.py blargh
usage: rna.py [-h] [-o DIR] FILE [FILE ...]
rna.py: error: argument FILE: can't open 'blargh': [Errno 2] \nNo such file or directory: 'blargh'
```

这里不太明显，但程序从未执行到 `get_args()` 函数之外，因为 argparse 执行了以下操作：

- 检测到 *blargh* 不是有效文件
- 打印了简短的用法说明
- 打印了有用的错误消息
- 以非零值退出了程序

这就是一个编写良好的程序应有的工作方式：尽早检测并拒绝错误参数，并将问题通知用户。在工作流程中，程序遇到致命错误时应大声失败并向操作系统发出非零退出值信号，这一点至关重要。所有这一切的发生，仅仅是因为我编写了一个关于我想要的参数类型的良好描述。再次强调，最好的代码是你从未编写的代码。

因为我使用了文件类型，列表的元素将不是表示文件名的字符串，而是打开的文件句柄。*文件句柄*是一种读写文件内容的机制。在上一章中，当 DNA 参数是文件名时，我使用了文件句柄。

> **注意**

在此情况下，你在源代码中定义这些参数的顺序并不重要。你可以在位置参数之前或之后定义选项。顺序仅在你有多个位置参数时才重要——第一个参数将用于第一个位置参数，第二个参数用于第二个位置参数，依此类推。

## 定义 Args 类

最后，我需要一种方法来定义 Args 类，该类将表示这些参数：

```
from typing import NamedTuple, List, TextIO

class Args(NamedTuple):
    """ Command-line arguments """
    file: List[TextIO]
    out_dir: str
```

- 我需要从 typing 模块导入两个新内容：List 用于描述列表，TextIO 用于表示打开的文件句柄。
- file 属性将是一个打开的文件句柄列表。
- out_dir 属性将是一个字符串。

我可以使用这个类来创建 `get_args()` 的返回值。以下语法使用位置表示法，其中 file 是第一个字段，out_dir 是第二个字段。当只有一两个字段时，我倾向于使用位置表示法：

```
return Args(args.file, args.out_dir)
```

显式使用字段名称更安全，可以说也更易读，并且当我有更多字段时，这将变得至关重要：

```
return Args(files=args.file, out_dir=args.out_dir)
```

现在我有了定义、记录和验证输入的所有代码。接下来我将展示程序的其余部分应如何工作。

## 使用伪代码概述程序

我将在 `main()` 函数中使用代码和伪代码的混合来勾勒程序逻辑的基础，大致描述如何处理输入和输出文件。每当你在编写新程序时遇到困难时，这种方法可以帮助你看到*需要做什么*。然后你可以弄清楚*如何去做*：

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

- `os.path.isdir()` 将报告输出目录是否存在。
- `os.makedirs()` 函数将创建一个目录路径。
- 初始化用于记录文件和序列数量的变量，以便在程序退出时提供反馈。
- 使用 for 循环遍历 `args.files` 中的文件句柄列表。迭代器变量 `fh` 有助于提醒我其类型。
- 描述你需要对每个文件句柄执行的步骤的伪代码。
- 打印摘要让用户知道发生了什么。

如果你认为你知道如何完成程序，请按自己的节奏继续。务必运行 pytest（或 make test）以确保你的代码正确。如果你需要更多关于如何读写文件的指导，请继续阅读。

## 遍历输入文件

我将处理上一节中的伪代码。请记住，args.files 是一个 `List[TextIO]`，这意味着它是一个文件句柄列表。我可以使用 for 循环来访问任何可迭代对象（如列表）中的每个元素：

```
for fh in args.files:
```

我想在这里强调，我选择了一个名为 `fh` 的迭代器变量，因为每个值都是一个文件句柄。我有时看到人们在 for 循环中总是使用像 `i` 或 `x` 这样的迭代器变量名，但这些不是描述性的变量名¹。

我承认在遍历数字时使用像 `n` 或 `i`（表示*整数*）这样的变量非常常见，如下所示：

```
for i in range(10):
```

我有时会使用 `x` 和 `xs`（读作 exes）来表示某个通用值的*一个*和*多个*：

```
for x in xs:
```

否则，使用准确描述它们所代表事物的变量名非常重要。

## 创建输出文件名

根据伪代码，第一个目标是打开一个输出文件。为此，我需要一个文件名，该文件名将输出目录的名称与输入文件的*基本名称*组合在一起。也就是说，如果输入文件是*dna/input1.txt*，输出目录是 *rna*，那么输出文件路径应为 *rna/input1.txt*。

`os` 模块用于与操作系统（如 Windows、macOS 或 Linux）交互，而 `os.path` 模块提供了许多便捷函数，例如 `os.path.dirname()` 用于从文件路径获取目录名称，`os.path.basename()` 用于获取文件名（参见图 2-1）：

```
>>> import os
>>> os.path.dirname('./tests/inputs/input1.txt')
'./tests/inputs'
>>> os.path.basename('./tests/inputs/input1.txt')
'input1.txt'
```

![](img/ad36d6023e719f42771e26fc2ec1679b_97_0.png)

新序列将被写入 `args.out_dir` 中的输出文件。我建议你使用 `os.path.join()` 函数，结合输入文件的基名来创建输出文件名，如图 2-2 所示。这将确保输出文件名在 Unix 和 Windows 系统上都能正常工作，因为它们分别使用不同的路径分隔符：斜杠（/）或反斜杠（\）。

![](img/ad36d6023e719f42771e26fc2ec1679b_98_0.png)

图 2-2。`os.path.join()` 将通过组合输出目录和输入文件的基名来创建输出路径。

你可以从文件句柄的 `fh.name` 属性获取文件路径：

```
for fh in args.files:
    out_file = os.path.join(args.out_dir, os.path.basename(fh.name))
    print(fh.name, '->', out_file)
```

运行你的程序以验证其输出是否如下所示：

```
$ ./rna.py tests/inputs/*
tests/inputs/input1.txt -> out/input1.txt
tests/inputs/input2.txt -> out/input2.txt
tests/inputs/input3.txt -> out/input3.txt
```

我正在朝着程序应有的功能迈出小步。每次只写一两行代码，然后运行程序检查其正确性，这一点非常重要。我经常看到学生试图在运行之前编写大量代码——甚至是整个程序。这从来都不是好办法。

## 打开输出文件

使用这个输出文件名，你需要用 `open()` 打开文件句柄。我在第一章中使用过这个函数从输入文件读取 DNA。默认情况下，`open()` 只允许我读取文件，但我需要写入文件。我可以通过传递一个可选的第二个参数字符串 `w`（代表 *write*，写入）来表明我想打开文件进行写入。

> **警告**

当你以 `w` 模式打开一个现有文件时，该文件将被 *覆盖*，这意味着所有数据将立即且永久丢失。如果需要，你可以使用 `os.path.isfile()` 函数来检查你是否正在打开一个现有文件。

如表 2-2 所示，你也可以使用值 `r` 表示 *read*（读取，默认值）和 `a` 表示 *append*（追加），这允许你在现有文件的末尾打开文件以写入更多内容。

表 2-2. 文件写入模式

| 模式 | 含义 |
|---|---|
| w | 写入 |
| r | 读取 |
| a | 追加 |

表 2-3 显示，你还可以使用模式 `t` 和 `b` 分别读取和写入文本或原始字节：

表 2-3. 文件内容模式

| 模式 | 含义 |
|---|---|
| t | 文本 |
| b | 字节 |

你可以将它们组合起来，例如 `rb` 表示 *读取字节*，`wt` 表示 *写入文本*，这正是我这里想要的：

```
for fh in args.files:
    out_file = os.path.join(args.out_dir, os.path.basename(fh.name))
    out_fh = open(out_file, 'wt') ❶
```

❶ 注意我将变量命名为 `out_fh`，以提醒自己这是输出文件句柄。

## 写入输出序列

再次查看伪代码，我有两层迭代——一层用于每个输入文件句柄，另一层用于文件句柄中的每一行 DNA。要从打开的文件句柄中读取每一行，我可以使用另一个 `for` 循环：

```
for fh in args.files:
    for dna in fh:
```

*input2.txt* 文件有两个序列，每个序列以换行符结尾：

```
$ cat tests/inputs/input2.txt
TTAGCCCAGACTAGGACTTT
AACTAGTCAAAGTACACC
```

首先，我将向你展示如何将每个序列打印到控制台，然后我将演示如何使用 `print()` 将内容写入文件句柄。第一章提到，`print()` 函数会自动追加一个换行符（Unix 平台上是 `\n`，Windows 上是 `\r\n`），除非我告诉它不要这样做。为了避免以下代码产生两个换行符（一个来自序列，一个来自 `print()`），我可以使用 `str.rstrip()` 函数从序列中移除换行符，如下所示：

```
>>> fh = open('./tests/inputs/input2.txt')
>>> for dna in fh:
...     print(dna.rstrip()) ❶
...
TTAGCCCAGACTAGGACTTT
AACTAGTCAAAGTACACC
```

❶ 使用 `dna.rstrip()` 移除尾随的换行符。

或者使用 `print()` 的 `end` 选项：

```
>>> fh = open('./tests/inputs/input2.txt')
>>> for dna in fh:
...     print(dna, end='') ❶
...
TTAGCCCAGACTAGGACTTT
AACTAGTCAAAGTACACC
```

+   1. 在末尾使用空字符串而不是换行符。

目标是将每个 DNA 序列转录为 RNA，并将结果写入 `out_fh`。在本章的介绍中，我建议你可以使用 `str.replace()` 函数。如果你在 REPL 中阅读 `help(str.replace)`，你会看到它将“返回一个副本，其中所有出现的子字符串 `old` 都被 `new` 替换”：

```
>>> dna = 'ACTG'
>>> dna.replace('T', 'U')
'ACUG'
```

还有其他方法可以将 T 改为 U，我将在另一面探讨。我想指出的是，Python 中的字符串是不可变的，这意味着它们不能被原地修改。也就是说，我可以检查字母 T 是否在 DNA 中，然后使用 `str.index()` 函数找到位置并尝试用字母 U 覆盖它。这将引发一个异常：

```
>>> dna = 'ACTG'
>>> if 'T' in dna:
...     dna[dna.index('T')] = 'U'
...
Traceback (most recent call last):
  File "<stdin>", line 2, in <module>
TypeError: 'str' object does not support item assignment
```

相反，我将使用 `str.replace()` 创建一个新字符串。请注意，这永远不会改变原始字符串，而只是返回一个新字符串：

```
>>> dna.replace('T', 'U')
'ACUG'
>>> dna
'ACTG'
```

我需要将这个新字符串写入 `out_fh` 输出文件句柄。我有两个选择。首先，我可以使用 `print()` 函数的 `file` 选项来指定 *在哪里* 打印字符串。查阅 `help(print)` 文档：

```
print(...)
    print(value, ..., sep=' ', end='\n', file=sys.stdout, flush=False)

    Prints the values to a stream, or to sys.stdout by default.
    Optional keyword arguments:
    file:  a file-like object (stream); defaults to the current
           sys.stdout. ❶
    sep:   string inserted between values, default a space.
    end:   string appended after the last value, default a newline.
    flush: whether to forcibly flush the stream.
```

❶ 这就是我需要用来将字符串打印到打开的文件句柄的选项。

我需要使用 `out_fh` 文件句柄作为 `file` 参数。我想指出，默认的 `file` 值是 `sys.stdout`。在命令行上，STDOUT（发音为 *standard out*，标准输出）是程序输出出现的标准位置，通常是控制台。

另一个选择是使用文件句柄本身的 `out_fh.write()` 方法，但请注意，此函数 *不会* 追加换行符。由你决定何时添加换行符。在读取这些以换行符结尾的序列的情况下，不需要添加换行符。

## 打印状态报告

我几乎总是喜欢在程序运行结束时打印一些内容，这样我至少知道它运行到了最后。可能是一些简单的东西，比如“完成！”。不过在这里，我想知道有多少个文件中的多少个序列被处理了。我还想知道在哪里可以找到输出，如果我忘记了默认输出目录的名称，这尤其有帮助。

测试期望你使用正确的语法² 来描述数字，例如，*1 sequence* 和 *1 file*：

```
$ ./rna.py tests/inputs/input1.txt
Done, wrote 1 sequence in 1 file to directory "out".
```

或者 3 个序列和 2 个文件：

```
$ ./rna.py --out_dir rna tests/inputs/input[12].txt
Done, wrote 3 sequences in 2 files to directory "rna".
```

## 使用测试套件

你可以运行 `pytest -xv` 来运行 `tests/rna_test.py`。一个通过的测试套件看起来像这样：

```
$ pytest -xv
============================= test session starts =============================
...

tests/rna_test.py::test_exists PASSED                       [ 14%] ①
tests/rna_test.py::test_usage PASSED                       [ 28%] ②
tests/rna_test.py::test_no_args PASSED                      [ 42%] ③
tests/rna_test.py::test_bad_file PASSED                     [ 57%] ④
tests/rna_test.py::test_good_input1 PASSED                  [ 71%] ⑤
tests/rna_test.py::test_good_input2 PASSED                  [ 85%]
tests/rna_test.py::test_good_multiple_inputs PASSED         [100%]

============================== 7 passed in 0.37s ===============================
```

+   ① rna.py 程序存在。
② 当被请求时，程序会打印使用说明。
③ 当没有给出参数时，程序会以错误退出。
④ 当给出错误的文件参数时，程序会打印错误消息。
⑤ 接下来的测试都验证了程序在给定良好输入时能正常工作。

通常来说，我编写的测试会先尝试破坏程序，然后再输入正确的数据。例如，我希望程序在没有文件或文件不存在时能够失败。就像最优秀的侦探能像罪犯一样思考，我会设想我的程序可能遇到的所有最糟糕的情况，并测试它们在这些情况下是否表现如预期。

前两个测试与第1章完全相同。第三个测试是 `test_no_args()` 函数：

```python
def test_no_args():
    """ Dies on no args """

    retval, out = getstatusoutput(RUN) ①
    assert retval != 0 ②
    assert out.lower().startswith('usage:') ③
```

+   ① 在不带参数的情况下运行程序，并捕获返回值和标准输出。
② 检查返回值是否不为零。
③ 确保输出看起来像一条用法说明。

为程序编写测试时，检查程序在出错时是否报告非零退出状态非常重要。这个程序至少需要一个输入文件，因此在不带参数的情况下运行应该会产生致命错误。

将其与 `test_usage()` 的返回值进行对比：

```python
def test_usage():
    """ Usage """

    for flag in ['-h', '--help']:
        retval, out = getstatusoutput(f'{RUN} {flag}') ①
        assert retval == 0 ②
        assert out.lower().startswith('usage:') ③
```

+   1. 使用帮助的短标志和长标志运行程序。
2. 确保这不会导致错误值。
3. 检查小写输出是否以 *usage:* 开头。

同样，当我传递一个不存在的文件时，我期望得到一个非零的退出值，以及用法说明和错误消息。请注意，错误消息特别提到了有问题的值，这里是错误的文件名。你应该努力创建反馈，让用户确切知道问题是什么以及如何解决：

```python
def test_bad_file():
    """ Die on missing input """

    bad = random_filename() ①
    retval, out = getstatusoutput(f'{RUN} {bad}') ②
    assert retval != 0 ③
    assert re.match('usage:', out, re.IGNORECASE) ④
    assert re.search(f"No such file or directory: '{bad}'", out) ⑤
```

+   1. 这是我编写的一个用于生成随机字符字符串的函数。
2. 使用这个不存在的文件运行程序。
3. 确保退出值不为0。
4. 使用正则表达式（*regex*）在输出中查找用法说明。
5. 使用另一个正则表达式查找描述错误输入文件名的错误消息。

我还没有介绍正则表达式，但它们将成为我后续编写解决方案的核心。要了解它们为何有用，请查看程序在输入错误文件时的输出：

```
$ ./rna.py dKej82
usage: rna.py [-h] [-o DIR] FILE [FILE ...]
rna.py: error: argument FILE: can't open 'dKej82': \n[Errno 2] No such file or directory: 'dKej82'
```

使用 `re.match()` 函数，我在 `out` 文本的开头查找一个文本模式。使用 `re.search()` 函数，我在 `out` 文本中的某处查找另一个模式。我稍后会详细讨论正则表达式。现在只需指出它们非常有用即可。

我将展示最后一个测试，用于验证程序在提供正确输入时能正确运行。编写此类测试的方法有很多，所以不要认为这是唯一正确的方式：

```python
def test_good_input1():
    """ Runs on good input """

    out_dir = 'out' ①
    try: ②
        if os.path.isdir(out_dir): ③
            shutil.rmtree(out_dir) ④

        retval, out = getstatusoutput(f'{RUN} {INPUT1}') ⑤
        assert retval == 0
        assert out == 'Done, wrote 1 sequence in 1 file to directory "out".'
        assert os.path.isdir(out_dir) ⑥
        out_file = os.path.join(out_dir, 'input1.txt')
        assert os.path.isfile(out_file) ⑦
        assert open(out_file).read().rstrip() == \n            'GAUGGAACUUGACUACGUAAAUU' ⑧

    finally: ⑨
        if os.path.isdir(out_dir): ⑩
            shutil.rmtree(out_dir)
```

① 这是默认的输出目录名称。

+   2. `try/finally` 块有助于确保在测试失败时进行清理。
3. 检查输出目录是否是上次运行遗留下来的。
4. 使用 `shutil.rmtree()` 函数删除该目录及其内容。
5. 使用已知的良好输入文件运行程序。
6. 确保创建了预期的输出目录。
7. 确保创建了预期的输出文件。
8. 确保输出文件的内容是正确的。
9. 即使 `try` 块中的某些操作失败，这个 `finally` 块也会运行。
10. 清理测试环境。

我想强调检查程序预期执行的每个方面是多么重要。在这里，程序应该处理一些输入文件，创建一个输出目录，然后将处理后的数据放入输出目录的文件中。我使用已知的输入来测试这些要求中的每一个，以验证是否创建了预期的输出。

还有几个测试我不会在这里介绍，因为它们与我已经展示的类似，但我鼓励你阅读整个 `tests/rna_test.py` 程序。第一个输入文件有一个序列。第二个输入文件有两个序列，我用它来测试两个序列是否被写入输出文件。第三个输入文件有两个非常长的序列。通过单独和组合使用这些输入，我试图测试我能想到的程序的每一个方面。

你可以使用 pytest 运行所有这些测试。我也敦促你使用 pylint、flake8 和 mypy 来检查你的程序。`make test` 快捷方式可以为你完成这项工作，因为它会执行 pytest 并附带运行这些工具的额外参数。你的目标应该是一个完全干净的测试套件。

> **注意**

你可能会发现 pylint 会抱怨像 `fh` 这样的变量名太短，或者不是 `snake_case`（小写单词用下划线连接）。我在 GitHub 仓库的顶层包含了一个 `.pylintrc` 配置文件。将此文件复制到你主目录下的 `.pylintrc` 文件中，以消除这些错误。

你应该有足够的信息和测试来帮助你完成这个程序。如果你在查看我的解决方案之前尝试自己编写可运行的程序，你将从本书中获得最大的收益。一旦你有了一个可运行的版本，尝试寻找其他解决方法。如果你了解正则表达式，那是一个很好的解决方案。如果你不了解，我将演示一个使用它们的版本。

## 解决方案

以下两个解决方案仅在如何将 T 替换为 U 上有所不同。第一个使用 `str.replace()` 方法，第二个引入了正则表达式并使用 Python 的 `re.sub()` 函数。

### 解决方案 1：使用 str.replace

这是一个使用我在本章引言中讨论的 `str.replace()` 方法的完整解决方案：

```python
#!/usr/bin/env python3
""" Transcribe DNA into RNA """

import argparse
import os
from typing import NamedTuple, List, TextIO

class Args(NamedTuple):
    """ Command-line arguments """
    file: List[TextIO]
    out_dir: str

# ----------------------------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Transcribe DNA into RNA',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        help='Input DNA file',
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        nargs='+')

    parser.add_argument('-o',
                        '--out_dir',
                        help='Output directory',
                        metavar='DIR',
                        type=str,
                        default='out')

    args = parser.parse_args()

    return Args(args.file, args.out_dir)

# ----------------------------------------------------------------------
def main() -> None:
    """ Make a jazz noise here """

    args = get_args()
```

如果 `args.out_dir` 不是目录：
    `os.makedirs(args.out_dir)`

`num_files`, `num_seqs = 0, 0`
`for fh in args.files:`
    `num_files += 1`
    `out_file = os.path.join(args.out_dir,`
                            `os.path.basename(fh.name))`
    `out_fh = open(out_file, 'wt')`

    `for dna in fh:`
        `num_seqs += 1`
        `out_fh.write(dna.replace('T', 'U'))`

    `out_fh.close()`

`print(f'Done, wrote {num_seqs} sequence{"" if num_seqs == 1 else "s"} '`
      `f'in {num_files} file{"" if num_files == 1 else "s"} '`
      `f'to directory "{args.out_dir}".')`

# ---------------------------------------------------------------
`if __name__ == '__main__':`
    `main()`

1.  初始化文件和序列的计数器。
2.  遍历文件句柄。
3.  递增文件计数器。
4.  为此输入文件打开输出文件。
5.  遍历输入文件中的序列。
6.  递增序列计数器。
7.  将转录后的序列写入输出文件。
8.  关闭输出文件句柄。
9.  打印状态。注意，我依赖 Python 对相邻字符串的隐式连接来创建一个输出字符串。

## 解决方案 2：使用 `re.sub`

我建议你探索如何使用正则表达式来解决这个问题。正则表达式是一种描述文本模式的语言。它们已经存在了几十年，远在 Python 发明之前。尽管它们起初可能看起来有些令人生畏，但正则表达式非常值得学习³。

要在 Python 中使用正则表达式，我必须导入 `re` 模块：

```
>>> import re
```

你之前看到我使用了 `re.search()` 函数在另一个字符串中查找文本模式。对于这个程序，我正在查找的模式是字母 T，我可以将其写为字面字符串：

```
>>> re.search('T', 'ACGT')
<re.Match object; span=(3, 4), match='T'>
```

1.  在字符串 "ACGT" 中搜索模式 "T"。
2.  因为找到了 T，所以返回值是一个匹配对象，显示了找到的模式的位置。失败的搜索将返回 `None`。

`span=(3, 4)` 报告了 T 的起始和停止索引。我可以使用这些位置通过切片来提取子字符串：

```
>>> 'ACGT'[3:4]
'T'
```

我不仅仅是想找到 *T*，我想将字符串 "T" 替换为 "U"。如图 2-3 所示，`re.sub()`（代表 *substitute*）函数将完成此操作。

![](img/ad36d6023e719f42771e26fc2ec1679b_113_0.png)

*图 2-3。`re.sub()` 函数将返回一个新字符串，其中所有模式实例都已替换为新字符串。*

结果是一个新字符串，其中所有的 *T* 都被替换为 *U*：

```
>>> re.sub('T', 'U', 'ACGT')
'ACGU'
```

1.  在字符串 "ACGT" 中将每个 "T" 替换为 "U"。
2.  结果是一个进行了替换的新字符串。

要使用这个版本，我可以如图所示修改内部的 `for` 循环。注意，我选择使用 `str.strip()` 方法来移除终止输入 DNA 字符串的换行符，因为 `print()` 会添加一个换行符：

```
for dna in fh:
    num_seqs += 1
    print(re.sub('T', 'U', dna.rstrip()), file=out_fh)
```

1.  从 `dna` 中移除换行符，将所有 *T* 替换为 *U*，并将结果字符串打印到输出文件句柄。

## 基准测试

你可能很好奇哪个解决方案更快。比较程序的相对运行时间称为 *基准测试*，我将向你展示一种使用一些基本 bash 命令来比较这两个解决方案的简单方法。我将使用 `./tests/inputs/input3.txt` 文件，因为它是最大的测试文件。我可以在 bash 中编写一个与 Python 几乎相同语法的 `for` 循环。注意，我在这个命令中使用换行符是为了使其更具可读性，bash 用 > 表示行继续。你可以用分号 (;) 代替，将此写在一行中：

```
$ for py in ./solution*
> do echo $py && time $py ./tests/inputs/input3.txt
> done
./solution1_str_replace.py
Done, wrote 2 sequences in 1 file to directory "out".

real    0m1.539s
user    0m0.046s
sys     0m0.036s
./solution2_re_sub.py
Done, wrote 2 sequences in 1 file to directory "out".

real    0m0.179s
user    0m0.035s
sys     0m0.013s
```

看起来使用正则表达式的第二个解决方案更快，但我真的没有足够的数据。我需要一个更实质性的输入文件。在 `02_rna` 目录中，你会找到一个我编写的名为 `genseq.py` 的程序，它将生成 1,000 个长度为 1,000,000 个碱基的序列，保存在名为 `seq.txt` 的文件中。当然，你可以修改参数：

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

使用默认参数生成的文件 *seq.txt* 大约 95 MB。
以下是程序在更真实的输入文件上的表现：

```
$ for py in ./solution*; do echo $py && time $py seq.txt; done
./solution1_str_replace.py
Done, wrote 100 sequences in 1 file to directory "out".

real    0m0.456s
user    0m0.372s
sys     0m0.064s
./solution2_re_sub.py
Done, wrote 100 sequences in 1 file to directory "out".

real    0m3.100s
user    0m2.700s
sys     0m0.385s
```

现在看起来第一个解决方案明显更快。值得一提的是，我想出了其他几个解决方案，它们的表现都比这两个解决方案差得多。我以为我正在创建越来越聪明的解决方案，最终会带来最佳性能。当我自认为最好的程序比这两个解决方案慢了几个数量级时，我的自尊心受到了严重打击。当你有假设时，你应该像俗话所说的那样，“信任，但要核实”。

## 进一步探索

修改你的程序，将序列的长度打印到输出文件，而不是转录的 RNA。让最终状态报告最大、最小和平均序列长度。

## 复习

- `argparse.FileType` 选项将验证文件参数。
- `argparse` 的 `nargs` 选项允许你定义参数的有效参数数量。
- `os.path.isdir()` 函数可以检测目录是否存在。
- `os.makedirs()` 函数将创建目录结构。
- `open()` 函数默认只允许读取文件。必须使用 `w` 选项才能写入文件句柄，而 `a` 选项用于向现有文件追加值。
- 文件句柄可以用 `t` 选项（*文本*，默认）或 `b` 选项（*字节*，例如读取图像文件）打开。
- 字符串是不可变的，有许多方法可以将字符串更改为新字符串，包括 `str.replace()` 和 `re.sub()`。

1 “计算机科学中只有两件难事：缓存失效和命名。” —— Phil Karlton

2 抱歉，但我无法停止以英语专业自居。

3 Jeffrey Friedl 所著的《精通正则表达式》（O'Reilly, 2006）是我发现的最好的书籍之一。

# 第 3 章。DNA 链的互补：字符串操作

Rosalind 反向互补挑战解释说，DNA 的碱基形成 A-T 和 G-C 配对。此外，DNA 具有方向性，通常从 5' 端（*五撇端*）向 3' 端（*三撇端*）读取。如图 3-1 所示，DNA 字符串 "AAAACCCGGT" 的互补链是 "TTTTGGGCCA"。然后我反转这个字符串（从 3' 端读取）得到 "ACCGGGTTTT" 作为反向互补链。

![](img/ad36d6023e719f42771e26fc2ec1679b_117_0.png)

虽然你可以找到许多现有工具来生成 DNA 的反向互补链——我剧透一下，最终解决方案将使用 Biopython 库中的一个函数——但编写我们自己的算法的意义在于探索 Python。在本章中，你将学习：

- 如何使用 if/elif 语句创建决策树
- 如何使用字典作为查找表
- 如何动态生成列表或字符串
- 如何使用 `reversed()` 函数，这是一个迭代器的例子
- Python 如何类似地处理字符串和列表
- 如何使用列表推导式生成列表
- 如何使用 `str.maketrans()` 和 `str.translate()` 转换字符串
- 如何使用 Biopython 的 `Bio.Seq` 模块
- 真正的宝藏是沿途结交的朋友

## 入门

此程序的代码和测试位于 `03_revc` 目录中。要了解程序将如何工作，请切换到该目录并将第一个解决方案复制到名为 `revc.py` 的程序中：

```
$ cd 03_revc
$ cp solution1_for_loop.py revc.py
```

使用 `--help` 运行程序以阅读用法：

```
$ ./revc.py --help
usage: revc.py [-h] DNA

Print the reverse complement of DNA
```

## 遍历反转字符串

反转DNA序列后再进行互补，或者先互补再反转，顺序并不重要，最终结果是一样的。我将从如何反转字符串开始讲解。Python恰好内置了`reversed()`函数，让我们来试试：

```
>>> dna = 'AAAACCCGGT'
>>> reversed(dna)
<reversed object at 0x7ffc4c9013a0>
```

出乎意料吧！你可能期待看到字符串"TGGCCCAAAA"。如果你在交互式解释器中查看`help(reversed)`，会发现这个函数的作用是“返回给定序列值的反向迭代器”。

什么是迭代器？《函数式编程指南》对迭代器有很好的入门介绍，将其描述为“表示数据流的对象”。我之前提到过，可迭代对象是Python可以遍历其所有元素的东西，比如字符串或列表。而迭代器则会持续生成值，直到耗尽为止。就像我可以从字符串的第一个字符（或列表的第一个元素、文件的第一行）开始读取，直到字符串（或列表、文件）的末尾，迭代器也可以从它产生的第一个值开始迭代，直到结束。

在这个例子中，`reversed()`函数返回的是一个承诺：一旦你确实需要这些值，它就会立即生成反转后的值。这是一个*惰性*函数的例子，因为它会等到被迫执行时才进行工作。强制`reversed()`生成值的一种方法是使用一个会消耗这些值的函数。例如，如果目标仅仅是反转字符串，我可以使用`str.join()`函数。我一直觉得这个函数的语法有点反直觉，但通常你会在一个字符串字面量上调用`str.join()`方法，这个字符串字面量就是用来连接序列中各元素的连接符。

这是另一种通过使用空字符串（''）将列表元素重新连接成新字符串来生成反转DNA的方法：

```
>>> ''.join(reversed(dna))
'TGGCCCAAAA'
```

❶ 使用空字符串连接DNA的反转字符。

在交互式解释器中，我可以使用`list()`函数来强制获取`reversed()`的惰性值：

```
>>> list(reversed(dna))
['T', 'G', 'G', 'C', 'C', 'C', 'A', 'A', 'A', 'A']
```

等等，发生了什么？`dna`变量是一个字符串，但我得到的是一个列表——这不仅仅是因为我使用了`list()`函数。`reversed()`的文档显示该函数接受一个*序列*，这基本上意味着任何数据结构或返回一个接一个元素的函数。在列表或迭代器的上下文中，Python将字符串视为字符列表：

```
>>> list(dna)
['A', 'A', 'A', 'A', 'C', 'C', 'C', 'G', 'G', 'T']
```

构建反转DNA的另一种更冗长的方法是使用for循环遍历反转的碱基，并将它们追加到一个字符串中。首先，我将声明一个`rev`变量，然后使用`+=`运算符按逆序追加每个碱基：

```
>>> rev = '' ❶
>>> for base in reversed(dna): ❷
...     rev += base ❸
...
>>> rev
'TGGCCCAAAA'
```

+   ❶ 使用空字符串初始化`rev`变量。
❷ 遍历DNA的反转碱基。
❸ 将当前碱基追加到`rev`变量。

由于我还需要对碱基进行互补，所以工作还没完成。

## 创建决策树

总共有八种互补情况：A与T互补，G与C互补，包括大小写，反之亦然。我还需要处理字符*不是*A、C、G或T的情况。我可以使用if/elif语句来创建一个决策树。我将把变量名改为`revc`，因为它现在是反向互补序列，并为每个碱基找出正确的互补碱基：

```
revc = '' ❶
for base in reversed(dna): ❷
    if base == 'A': ❸
        revc += 'T' ❹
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
    else: ❺
        revc += base
```

+   ❶ 初始化一个变量来存储反向互补字符串。
❷ 遍历DNA中的反转碱基。
❸ 测试每个大小写碱基。
❹ 将互补碱基追加到变量中。
❺ 如果碱基不匹配任何测试，则原样使用该碱基。

如果你检查`revc`变量，它看起来是正确的：

```
>>> revc
'ACCGGGTTTT'
```

你应该能够将这些想法整合到一个程序中，使其通过测试套件。要了解你的程序具体需要满足什么要求，请查看`tests/revc_test.py`文件。在通过`test_uppercase()`函数测试后，看看`test_lowercase()`的要求是什么：

```
def test_lowercase():
    """ Runs on lowercase input """
    rv, out = getstatusoutput(f'{RUN} aaaaCCCGGT') ❶
    assert rv == 0 ❷
    assert out == 'ACCGGGtttt' ❸
```

+   ❶ 使用小写和大写DNA运行程序。
❷ 退出值应为0。
❸ 程序的输出应为指定的字符串。

接下来的测试将文件作为输入：

```
def test_input1():
    """ Runs on file input """
    file, expected = TEST1 ❶
    rv, out = getstatusoutput(f'{RUN} {file}') ❷
    assert rv == 0 ❸
    assert out == open(expected).read().rstrip() ❹
```

+   ❶ TEST1元组包含一个输入文件和一个预期输出文件。
❷ 使用文件名运行程序。
❸ 确保退出值为0。
❹ 打开并读取预期文件，并将其与输出进行比较。

阅读和理解测试代码与学习如何编写解决方案同样重要。当你编写自己的程序时，你可能会发现可以从这些测试中借鉴许多想法，从而节省大量时间。

## 重构

虽然上一节中的算法能得出正确答案，但它并非优雅的解决方案。不过，它至少是一个能通过测试的起点。既然你可能对挑战有了更好的理解，现在是时候重构程序了。你会发现我提出的一些解决方案只有1-2行代码，因此我鼓励你探索其他选项：

-   使用字典作为查找表，替代`if/elif`链
-   将`for`循环重写为列表推导式
-   使用`str.translate()`方法来补全碱基
-   创建一个`Bio.Seq`对象，并找到能为你完成此操作的方法

真的不必急于阅读后续内容。花时间尝试其他解决方案吧。我还没有介绍所有这些想法，因此鼓励你研究任何未知内容，看看能否自己弄明白。

我记得音乐学校的一位老师曾与我分享过这段话：

> *一位教师说，请给我们讲讲教学。*

*他说道：*

*除了那些在你知识的黎明中已半睡半醒的东西，没有人能向你揭示任何东西。*

*在圣殿的阴影中行走于追随者之间的教师，给予的并非他的智慧，而是他的信念与慈爱。*

*倘若他确实智慧，他不会邀你进入他智慧的殿堂，而是引领你走向你自己心灵的门槛。*

—纪伯伦

## 解决方案

所有解决方案都共享相同的`get_args()`函数，如下所示：

```
class Args(NamedTuple):
    """ Command-line arguments """
    dna: str

# -------------------------------------------------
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

1.  程序的唯一参数是一个DNA字符串。
2.  处理读取文件输入的情况。
3.  返回一个符合函数签名的`Args`对象。

### 解决方案1：使用for循环和决策树

这是我使用if/else决策树的第一个解决方案：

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

1.  初始化一个变量来保存反向互补序列。
2.  遍历DNA参数的反向碱基。
3.  创建一个if/elif决策树来确定每个碱基的互补碱基。
4.  打印结果。

### 解决方案2：使用字典查找

我提到过if/else链是你应该尝试替换的东西。那是18行代码（LOC），使用字典查找可以更轻松地表示：

```
>>> trans = {
...     'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
...     'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
... }
```

如果我使用for循环遍历DNA字符串，我可以使用`dict.get()`方法安全地请求DNA字符串中的每个碱基来创建互补序列（参见图3-1）。注意，我将使用碱基作为`dict.get()`的可选第二个参数。如果碱基在查找表中不存在，那么我将默认使用碱基本身，就像第一个解决方案中的else情况一样：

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

我可以创建一个`complement`变量来保存我生成的新字符串：

```
>>> complement = ''
>>> for base in 'AAAACCCGGT':
...     complement += trans.get(base, base)
...
>>> complement
'TTTTGGGCCA'
```

你之前看到过，对字符串使用`reversed()`函数将返回字符串字符的反向列表：

```
>>> list(reversed(complement))
['A', 'C', 'C', 'G', 'G', 'G', 'T', 'T', 'T', 'T']
```

我可以使用`str.join()`函数从列表创建一个新字符串：

```
>>> ''.join(reversed(complement))
'ACCGGGTTTT'
```

当我将所有这些想法结合在一起时，`main()`函数变得显著缩短。它也变得更容易扩展，因为向决策树添加新分支只需要向字典添加新的键/值对：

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

1.  这是一个字典，显示如何将一个碱基翻译为其互补碱基。
2.  初始化一个变量来保存DNA互补序列。
3.  遍历DNA字符串中的每个碱基。
4.  将碱基的翻译结果或碱基本身追加到互补序列中。
5.  反转互补序列并用空字符串连接结果。

Python字符串和列表在某种程度上是可以互换的。看看我如何将`complement`变量更改为列表，而程序中的其他部分无需更改：

```
def main() -> None:
    args = get_args()
    trans = {
        'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
        'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
    }

    complement = [] ❶
    for base in args.dna:
        complement += trans.get(base, base)

    print(''.join(reversed(complement)))
```

❶ 将`complement`初始化为空列表而不是字符串。

我在此强调，`+=`运算符对字符串和列表都有效，用于在末尾追加新值。还有一个`list.append()`方法可以做同样的事情：

```
for base in args.dna:
    complement.append(trans.get(base, base))
```

`reversed()`函数对列表和字符串同样有效。对我来说有点值得注意的是，对互补序列使用两种不同的类型，代码的更改却如此之少。

### 解决方案3：使用列表推导式

我建议你使用列表推导式，却没有告诉你那是什么。如果你以前从未使用过，它本质上是在用于创建新列表的方括号（[]）内编写for循环的一种方式（参见图3-2）。当for循环的目标是构建新字符串或列表时，使用列表推导式更有意义。

![](img/ad36d6023e719f42771e26fc2ec1679b_132_0.png)

图3-2。列表推导式使用for循环生成新列表。

这将初始化互补序列和遍历DNA的三行缩短为一行：

```
def main() -> None:
    args = get_args()
    trans = {
        'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
        'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
    }

    complement = [trans.get(base, base) for base in args.dna] ❶
    print(''.join(reversed(complement)))
```

❶ 用列表推导式替换for循环。

由于`complement`变量只使用了一次，我甚至可以通过直接使用列表推导式来进一步缩短：

```
print(''.join(reversed([trans.get(base, base) for base in args.dna])))
```

这是可以接受的，因为该行比PEP8建议的最大79个字符要短，但它绝对不如较长版本易读。你应该使用你认为最直接易懂的版本。

### 解决方案4：使用str.translate

在第2章中，我使用了`str.replace()`方法在将DNA转录为RNA时将所有的T替换为U。我能在这里使用它吗？让我们试试。我将从初始化DNA字符串并将A替换为T开始。记住字符串是*不可变的*，这意味着我不能原地更改字符串，而必须用新值覆盖字符串：

```
>>> dna = 'AAAACCCGGT'
>>> dna = dna.replace('A', 'T')
```

现在让我们看看DNA：

```
>>> dna
'TTTTCCCGGT'
```

你能看出这开始出错的地方吗？我现在将T互补为A，看看你能否发现问题：

```
>>> dna = dna.replace('T', 'A')
>>> dna
'AAAACCCGGA'
```

如图3-3所示，第一步中所有变成T的A又被改回了A。显然，那条路通向疯狂。

![](img/ad36d6023e719f42771e26fc2ec1679b_133_0.png)

图3-3。迭代使用*str.replace()*会导致值的双重替换和错误答案。

幸运的是，Python有*str.translate()*函数正是为此目的而设。如果你阅读*help(str.translate)*，你会发现该函数需要一个表“该表必须是Unicode序数到Unicode序数、字符串或None的映射”。*trans*字典表将适用，但首先必须将其传递给*str.maketrans()*函数，以将互补表转换为使用键的*序数*值的形式：

### 解决方案5：使用Bio.Seq

我在一开始就告诉过你，最终的解决方案会用到一个现有的函数¹。许多在生物信息学领域工作的Python程序员，在Biopython这个名称下创建了一系列模块。他们编写并测试了许多极其有用的算法，当你能够使用别人的代码时，自己编写代码通常没有意义。

请确保你已通过运行以下命令安装了biopython：

```
$ python3 -m pip install biopython
```

我可以使用 `import Bio` 导入整个模块，但只导入我需要的代码更有意义。这里我只需要Seq类：

```
>>> from Bio import Seq
```

现在我可以使用 `Seq.reverse_complement()` 函数了：

```
>>> Seq.reverse_complement('AAAACCCGGT')
'ACCGGGTTTT'
```

这个最终解决方案是我推荐的版本，因为它最短，并且使用了现有的、经过充分测试和文档化的模块，这些模块在Python生物信息学中几乎无处不在：

```
def main() -> None:
    args = get_args()
    print(Seq.reverse_complement(args.dna)) ❶
```

❶ 使用 `Bio.Seq.reverse_complement()` 函数。

当你对这个解决方案运行mypy时（你*确实*在每个程序上都运行mypy，对吧？），你可能会得到以下错误：

```
================================ FAILURES ================================
________________________________ revc.py _________________________________
6: error: Skipping analyzing 'Bio': found module but no type hints or library stubs
6: note: See https://mypy.readthedocs.io/en/latest/running_mypy.html#missing-imports
================================= mypy ==================================
Found 1 error in 1 file (checked 2 source files)
mypy.ini: No [mypy] section in config file
============================= short test summary info =============================
FAILED revc.py::mypy
!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!!!!
======================== 1 failed, 1 skipped in 0.20s =========================
```

要消除这个错误，你可以告诉mypy忽略缺少类型注释的导入文件。在GitHub仓库的根目录中，你会找到一个名为mypy.ini的文件，内容如下：

```
$ cat mypy.ini
[mypy]
ignore_missing_imports = True
```

将mypy.ini文件添加到任何工作目录，可以让你修改mypy在同一目录中运行时使用的默认值。如果你想使其成为全局更改，让mypy无论在哪个目录都使用此设置，那么将相同的内容放入 $HOME/.mypy.ini。

## 回顾

手动创建DNA的反向互补序列可以说是成为程序员的必经之路。以下是我展示的内容：

- 你可以使用一系列if/else语句或使用字典作为查找表来编写决策树算法。
- 字符串和列表非常相似。两者都可以使用for循环进行迭代，并且可以使用+=运算符向两者追加内容。
- 列表推导式使用for循环遍历序列并生成一个新列表。
- reversed()函数是一个惰性函数，它将返回一个序列元素的逆序迭代器。
- 你必须在REPL中使用list()函数来强制惰性函数、迭代器和生成器生成它们的值。
- str.maketrans()和str.translate()函数可用于执行字符串替换并生成新字符串。
- ord()函数将返回字符的序数值，反之，chr()函数将返回给定序数值对应的字符。
- Biopython是专门用于生物信息学的模块和函数的集合。创建DNA反向互补序列的首选方法是使用Bio.Seq.reverse_complement()函数。

> 1 这有点像我的高中微积分老师花了一周时间教我们如何手动求导，然后向我们展示如何通过拉下指数等等，在20秒内完成。

# 第4章 创建斐波那契数列：编写、测试和基准测试算法

编写斐波那契数列的实现是成为程序员英雄之旅的又一步。[Rosalind的描述](https://rosalind.info/problems/fib/)指出，该数列的起源是对兔子繁殖的数学模拟，它依赖于一些重要（且不现实）的假设：

- 第一个月从一对新生兔子开始。
- 兔子在一个月后可以繁殖。
- 每个月，每只达到繁殖年龄的兔子都会与另一只达到繁殖年龄的兔子交配。
- 两只兔子交配后恰好一个月，它们会产下一窝数量相同的小兔。
- 兔子是永生的，并且永远不会停止交配。

该数列总是以数字0和1开始。后续数字可以通过将列表中紧邻的前两个值相加来*无限*生成，如图4-1所示。

![](img/ad36d6023e719f42771e26fc2ec1679b_139_0.png)

*图4-1. 斐波那契数列的前八个数字。在初始的0和1之后，后续数字是通过将前两个数字相加创建的。*

如果你在网上搜索解决方案，你会发现几十种不同的生成数列的方法。我想专注于三种相当不同的方法。第一个解决方案使用非常*命令式*的方法，算法严格定义每一步。下一个解决方案使用*生成器*函数，最后一个将专注于*递归*解决方案。递归虽然有趣，但随着我尝试生成更多的数列，它会呈指数级变慢，但事实证明性能问题可以通过缓存来解决。

你将学到：

- 如何手动验证参数并抛出错误。
- 如何使用列表作为栈。
- 如何编写生成器函数。
- 如何编写递归函数。
- 为什么递归函数可能很慢，以及如何通过记忆化来解决这个问题。
- 如何使用函数装饰器。

## 开始

本章的代码和测试位于 *04_fib* 目录中。首先将第一个解决方案复制到 *fib.py*：

```
$ cd 04_fib/
$ cp solution1_list.py fib.py
```

请求使用说明以查看参数是如何定义的。你可以使用 *n* 和 *k*，但我选择使用 *generations* 和 *litter* 这两个名称：

```
$ ./fib.py -h
usage: fib.py [-h] generations litter

Calculate Fibonacci
```

## 命令式方法

图 4-2 展示了斐波那契数列的增长。

位置参数：
  generations  代数
  litter       每代产仔数

可选参数：
  -h, --help   显示此帮助信息并退出

这将是第一个接受非字符串参数的程序。Rosalind 挑战表明，该程序应接受两个正整数值：

- $n \le 40$ 代表代数
- $k \le 5$ 代表配对产生的产仔数

尝试传递非整数值，观察程序如何失败：

```
$ ./fib.py foo
usage: fib.py [-h] generations litter
fib.py: error: argument generations: invalid int value: 'foo'
```

你可能看不出来，但除了打印简短的用法和有用的错误信息外，程序还生成了一个非零的退出值。在 Unix 命令行中，退出值为 0 表示成功。我将其理解为“零错误”。

在 bash shell 中，我可以检查 `$?` 变量来查看最近一个进程的退出状态。例如，命令 `echo Hello` 应该以值 0 退出，实际上确实如此：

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

退出状态 2 并不重要，重要的是该值不为零。这是一个行为良好的程序，因为它拒绝无效参数，打印有用的错误信息，并以非零状态退出。如果这个程序是数据处理链的一部分（例如 Makefile，参见附录），非零退出值将导致整个过程停止，这是一件好事。那些默默接受无效值、静默失败或根本不失败的程序，可能导致不可靠和不可重现的结果。程序正确验证参数并在无法继续时令人信服地失败，这一点至关重要。

程序甚至对它接受的数字类型也非常严格。值必须是整数。它也会拒绝任何浮点值：

```
$ ./fib.py 5 3.2
usage: fib.py [-h] generations litter
fib.py: error: argument litter: invalid int value: '3.2'
```

> 注意
程序的所有命令行参数在技术上都是作为字符串接收的。即使命令行上的“5”看起来像*数字* 5，它实际上是*字符*“5”。在这种情况下，我依赖 `argparse` 尝试将值从字符串转换为整数。当转换失败时，`argparse` 会生成这些有用的错误信息。

此外，程序会拒绝超出允许范围的代数和产仔数参数值。注意错误信息包含了参数名称和有问题的值，以便向用户提供足够的反馈，使其能够修正：

```
$ ./fib.py -3 2
usage: fib.py [-h] generations litter
fib.py: error: generations "-3" must be between 1 and 40 ①
$ ./fib.py 5 10
usage: fib.py [-h] generations litter
fib.py: error: litter "10" must be between 1 and 5 ②
```

① 代数参数值 -3 不在规定的值范围内。

② 产仔数参数值 10 过高。

查看解决方案的第一部分，了解如何实现此功能：

```python
#!/usr/bin/env python3
""" Calculate Fibonacci """

import argparse
from typing import NamedTuple

class Args(NamedTuple):
    """ Command-line arguments """
    generations: int ①
    litter: int ②

# -------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Calculate Fibonacci',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('gen', ③
                        metavar='generations',
                        type=int, ④
                        help='Number of generations')

    parser.add_argument('litter', ⑤
                        metavar='litter',
                        type=int,
                        help='Size of litter per generation')

    args = parser.parse_args() ⑥

    if not 1 <= args.gen <= 40: ⑦
        parser.error(f'generations "{args.gen}" must be between 1 and 40') ⑧

    if not 1 <= args.litter <= 5: ⑨
        parser.error(f'litter "{args.litter}" must be between 1 and 5') ⑩

    return Args(generations=args.gen, litter=args.litter) ⑪
```

1.  generations 字段必须是 int 类型。
2.  litter 字段也必须是 int 类型。
3.  gen 位置参数首先定义，因此它将接收第一个位置值。
4.  type=int 指示了值所需的类别。注意 int 是一个裸词，表示类别本身，而不是类别的名称。
5.  litter 位置参数第二个定义，因此它将接收第二个位置值。
6.  尝试解析参数。任何失败都将导致错误信息和程序以非零值退出。
7.  args.gen 值现在是一个实际的 int 值，因此我可以对其进行数值比较。检查它是否在可接受的范围内。
8.  使用 parser.error() 函数生成错误并退出程序。
9.  同样检查 args.litter 参数的值。
10. 生成包含用户修复问题所需信息的错误。
11. 如果程序执行到此点，则参数是有效范围内的整数值，因此使用命名字段返回 Args。

我可以在 main() 函数中检查代数和产仔数值是否在正确的范围内，但我更喜欢在 get_args() 函数内尽可能多地进行参数验证，以便我可以使用 parser.error() 函数生成有用的消息并以非零值退出程序。

删除 fib.py 程序，使用 new.py 或你偏好的创建程序方法重新开始：

```
$ new.py -fp 'Calculate Fibonacci' fib.py
Done, see new script "fib.py".
```

你可以用前面的代码替换 get_args()，然后像这样修改你的 main()：

```python
def main() -> None:
    args = get_args()
    print(f'generations = {args.generations}')
    print(f'litter = {args.litter}')
```

用无效输入运行你的程序，验证你看到所示类型的错误信息。用可接受的值尝试你的程序，验证你看到这种输出：

```
$ ./fib.py 1 2
generations = 1
litter = 2
```

运行 pytest 查看你的程序通过和失败的测试。你应该通过前四个测试，第五个失败：

```
$ pytest -xv
============================= test session starts =============================
...
tests/fib_test.py::test_exists PASSED                       [ 14%]
tests/fib_test.py::test_usage PASSED                        [ 28%]
tests/fib_test.py::test_bad_generations PASSED              [ 42%]
tests/fib_test.py::test_bad_litter PASSED                   [ 57%]
tests/fib_test.py::test_1 FAILED                            [ 71%]

============================== FAILURES ===============================
_______________________________ test_1 ________________________________

def test_1():
    """runs on good input"""

    rv, out = getstatusoutput(f'{RUN} 5 3')
    assert rv == 0
>   assert out == '19'
E   AssertionError: assert 'generations = 5\nlitter = 3' == '19'
E     - 19
E     + generations = 5
E     + litter = 3

tests/fib_test.py:60: AssertionError
========================= short test summary info ==========================
FAILED tests/fib_test.py::test_1 - AssertionError: assert 'generations...
!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!
======================== 1 failed, 4 passed in 0.38s ========================
```

1.  第一个失败的测试。由于 -x 标志，测试在此处停止。
2.  程序使用 5 作为代数，3 作为产仔数运行。
3.  输出应为 19。
4.  这显示了正在比较的两个字符串不相等。
5.  预期值是 19。
6.  这是接收到的输出。

pytest 的输出正努力指出具体出了什么问题。它显示了程序是如何运行的，以及预期与实际产生的结果。程序应该打印 19，这是使用产仔数 3 时斐波那契数列的第五个数字。如果你想自己完成程序，请直接开始。你应该使用 pytest 来验证你是否通过了所有测试。同时运行 `make test` 以使用 pylint、flake8 和 mypy 检查你的程序。如果你需要一些指导，我将介绍我描述的第一种方法。

## 解决方案

与之前的解决方案一样，以下所有方案都使用相同的 `get_args()` 函数，因此将省略其定义。

### 解决方案 1：使用列表作为栈的命令式解决方案

以下是我编写的命令式解决方案。我使用列表作为一种栈来跟踪过去的值。我不需要所有值，只需要最后两个，但不断扩展列表并引用最后两个值非常容易：

```python
def main() -> None:
    args = get_args()

    fib = [0, 1] ❶
    for _ in range(args.generations - 1): ❷
        fib.append((fib[-2] * args.litter) + fib[-1]) ❸

    print(fib[-1]) ❹
```

- ❶ 从 0 和 1 开始。
- ❷ 使用 `range()` 函数创建正确数量的循环。
- ❸ 将下一个值追加到序列中。
- ❹ 打印序列的最后一个数字。

> **注意**
>
> 我在 `for` 循环中使用了 `_` 变量名，表示我不打算使用该变量。下划线是有效的 Python 标识符，并且使用它来表示丢弃值是一种惯例。例如，代码检查工具可能会发现我给一个变量赋了值但从未使用过，这通常表示可能存在错误。下划线变量将被忽略，用于表示我打算忽略该值。在这种情况下，我使用 `range()` 函数纯粹是为了创建所需数量的循环这一副作用。

这被认为是一个*命令式*解决方案，因为代码直接编码了算法的每条指令。当你阅读递归解决方案时，你会看到算法可以用更声明式的方式编写，这也会带来一些我必须处理的意外后果。

一个轻微的变体是将此代码放入一个我称之为 `fib()` 的函数中。注意，在 Python 中可以在另一个函数内部声明函数，就像我将在 `main()` 内部创建 `fib()` 一样。我这样做是为了能够引用 `args.litter` 参数，创建一个*闭包*，因为该函数捕获了 litter 大小的运行时值：

```python
def main() -> None:
    args = get_args()

    def fib(n: int) -> int: ❶
        nums = [0, 1] ❷
        for i in range(n - 1):
            nums.append((nums[-2] * args.litter) + nums[-1]) ❸
        return nums[-1] ❹

    print(fib(args.generations)) ❺
```

- ❶ 创建一个名为 `fib()` 的函数，它接受一个整数参数 `n` 并返回一个整数。
- ❷ 这与之前的代码相同。注意这个列表名为 `nums`，以避免与函数名冲突。
- ❸ 该函数引用了 `args.litter` 参数，因此创建了一个闭包。
- ❹ 使用 `return` 将最终值返回给调用者。
- ❺ 使用 `args.generations` 参数调用 `fib()` 函数。

在前面的示例中，`fib()` 函数的作用域仅限于 `main()` 函数。作用域指的是程序中特定函数名或变量可见或合法的部分。

我不必使用闭包。以下是我如何用标准函数表达相同想法的方式：

```python
def main() -> None:
    args = get_args()

    print(fib(args.generations, args.litter)) ❶

def fib(n: int, litter: int) -> int: ❷
    nums = [0, 1]
    for i in range(n - 1):
        nums.append((nums[-2] * litter) + nums[-1])

    return nums[-1]
```

- ❶ `fib()` 函数必须用两个参数调用。
- ❷ 该函数需要代数和 litter 大小两个参数。函数体本质上是相同的。

在前面的代码中，你看到我必须向 `fib()` 传递两个参数，而闭包只需要一个参数，因为 litter 被捕获了。绑定值并减少参数数量是创建闭包的一个有效理由。

编写闭包的另一个原因是限制函数的作用域。`fib()` 的闭包定义仅在 `main()` 函数内部有效，但前面的版本在整个程序中都可见。将函数隐藏在另一个函数内部会使其更难测试。在这种情况下，`fib()` 函数几乎是整个程序，因此测试已经在 `tests/fib_test.py` 中编写好了。稍后，我将向你展示如何为函数编写和运行测试。

### 解决方案 2：创建生成器函数

在前面的解决方案中，我生成了斐波那契序列直到请求的值，然后停止；然而，序列是无限的。我能创建一个可以生成序列*所有*数字的函数吗？技术上可以，但它永远不会结束，因为它是无限的。

Python 有一种方法可以暂停生成可能无限序列的函数。我可以使用 `yield` 语句从函数返回一个值，暂时离开函数，只在请求下一个值时恢复到相同状态。这种函数称为*生成器*，以下是我如何使用它来生成序列：

```python
def fib(k: int) -> Generator[int, None, None]: ❶
    x, y = 0, 1 ❷
    yield x ❸

    while True: ❹
        yield y ❺
        x, y = y * k, x + y ❻
```

- ❶ 类型签名表明函数接受参数 `k`（litter 大小），它必须是 `int`。它返回一个特殊类型的函数，类型为 `Generator`，它产生 `int` 值，并且没有 `send` 或 `return` 类型。
- ❷ 我只需要跟踪最后两代，我将它们初始化为 0 和 1。
- ❸ 产生 0。
- ❹ 创建一个无限循环。
- ❺ 产生上一代的值。
- ❻ 将 `x`（两代前）设置为当前代乘以 litter 大小。将 `y`（一代前）设置为当前两代的总和。

生成器的行为类似于迭代器，根据代码的请求产生值，直到耗尽。`Generator` 的类型签名看起来有点复杂，因为它定义了 `yield`、`send` 和 `return` 的类型。我不需要在这里深入探讨，但我建议你阅读 `typing` 模块的文档。由于此生成器只会生成 `yield` 值，因此 `send` 和 `return` 类型是 `None`。否则，这段代码执行的操作与程序的第一个版本完全相同，只是在一个花哨的生成器函数内部。参见图 4-3 以了解该函数如何为两个不同的 litter 大小工作。

## k = 1

## k = 3

```
x = 0
y = 1
yield x
```

```
x = 0
y = 1
yield x
```

```
x = 0
y = 1
yield y

x = y * k = 1
y = x + y = 1
```

```
x = 0
y = 1
yield y

x = y * k = 3
y = x + y = 1
```

```
x = 1
y = 1
yield y

x = y * k = 1
y = x + y = 2
```

```
x = 3
y = 1
yield y

x = y * k = 3
y = x + y = 4
```

```
x = 1
y = 2
yield y

x = y * k = 2
y = x + y = 3
```

```
x = 3
y = 4
yield y

x = y * k = 12
y = x + y = 7
```

```
x = 2
y = 3
yield y

x = y * k = 3
y = x + y = 5
```

```
x = 12
y = 7
yield y

x = y * k = 21
y = x + y = 19
```

```
x = 3
y = 5
yield y

x = y * k = 5
y = x + y = 8
```

```
x = 21
y = 19
yield y

x = y * k = 57
y = x + y = 40
```

图 4-3. 展示了 `fib()` 生成器的状态如何随时间变化（n=5），分别对应两种产仔数（k=1 和 k=3）。

以下是使用方法：

```
def main() -> None:
    args = get_args()
    gen = fib(args.litter) ❶
    seq = [next(gen) for _ in range(args.generations + 1)] ❷
    print(seq[-1]) ❸
```

- ❶ `fib()` 函数接受产仔数作为参数，并返回一个生成器。
- ❷ 使用 `next()` 函数从生成器中检索下一个值。使用列表推导式来执行正确次数的调用，以生成序列直到请求的值。
- ❸ 打印序列中的最后一个数字。

> 注意
> 这里的 `range()` 有所不同，因为第一个版本已经包含了 0 和 1。这里我必须额外调用两次生成器来产生这些值。

虽然我更喜欢列表推导式，但我并不需要整个列表。我只关心最终值，所以我也可以这样写：

```
def main() -> None:
    args = get_args()
    gen = fib(args.litter)
    answer = 0 ❶
    for _ in range(args.generations + 1): ❷
        answer = next(gen) ❸
    print(answer) ❹
```

- ❶ 将答案初始化为 0。
- ❷ 创建正确次数的循环。
- ❸ 获取当前世代的值。
- ❹ 打印答案。

事实上，重复调用函数来生成列表是很常见的，因此有一个函数可以为我们做这件事。`itertools.islice()` 函数将“创建一个迭代器，从可迭代对象中返回选定的元素”。以下是我如何使用它：

```
def main() -> None:
    args = get_args()
    seq = list(islice(fib(args.litter), args.generations + 1))
    print(seq[-1])
```

- ❶ `islice()` 的第一个参数是要调用的函数，第二个参数是调用次数。该函数是惰性的，因此我使用 `list()` 来强制获取值。
- ❷ 打印最后一个值。

由于我只使用 `seq` 变量一次，我可以省略该赋值。如果基准测试证明以下版本是性能最佳的，我可能会愿意写一个单行代码：

```
def main() -> None:
    args = get_args()
    print(list(islice(fib(args.litter), args.generations + 1))[-1])
```

聪明的代码很有趣，但可能变得难以阅读。特此提醒。

> 聪明与愚蠢之间，界限如此微妙。
> ——大卫·圣·哈宾斯 和 奈杰尔·塔夫内尔

生成器很酷，但比生成列表更复杂。它们是生成非常大或潜在无限值序列的合适方式，因为它们是惰性的，只在你的代码实际需要时才计算下一个值。

## 解决方案 3：使用递归和记忆化

虽然编写算法来生成无限数字序列还有更多有趣的方法，但我将再展示一种使用递归的方法，即函数调用自身：

```
def main() -> None:
    args = get_args()

    def fib(n: int) -> int: ❶
        return 1 if n in (1, 2) \
            else fib(n - 2) * args.litter + fib(n - 1) ❸

    print(fib(args.generations)) ❹
```

- ❶ 定义一个名为 `fib()` 的函数，它接受所需世代编号作为 `int` 参数，并返回一个 `int`。
- ❷ 如果世代是 1 或 2，则返回 1。这是至关重要的基本情况，不会进行递归调用。
- ❸ 对于所有其他情况，调用 `fib()` 函数两次，一次用于前两代，另一次用于前一代。像之前一样考虑产仔数。
- ❹ 打印给定世代的 `fib()` 函数结果。

> **注意**
> 这是另一个我在 `main()` 函数*内部*定义 `fib()` 函数作为闭包的实例，以便在 `fib()` 函数内部使用 `args.litter` 值。原因是为了闭包 `args.litter`，有效地将该值绑定到函数。如果我在 `main()` 函数外部定义该函数，我就必须在递归调用中传递 `args.litter` 参数。

这是一个非常优雅的解决方案，在几乎每个计算机科学入门课程中都会教授。研究它很有趣，但结果却非常慢，因为我最终调用了函数太多次。也就是说，`fib(5)` 需要调用 `fib(4)` 和 `fib(3)` 来将这些值相加。反过来，`fib(4)` 需要调用 `fib(3)` 和 `fib(2)`，依此类推。图 4-4 显示 `fib(5)` 导致了 14 次函数调用，以产生五个不同的值。例如，`fib(2)` 被计算了三次，但我们只需要计算一次。

![](img/ad36d6023e719f42771e26fc2ec1679b_160_0.png)

图 4-4. *fib(5)* 的调用栈导致了多次递归调用，随着输入值的增加，调用次数大约呈指数级增长。

为了说明问题，我将采样一下该程序完成到最大 *n* = 40 所需的时间。我将再次使用 bash 中的 for 循环向你展示我通常如何在命令行上对此类程序进行基准测试：

```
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

从 *n* = 30 的 0.29 秒跳到 *n* = 40 的 31 秒是巨大的。想象一下达到 50 及以上。我需要找到一种方法来加速，或者放弃对递归的所有希望。解决方案是缓存先前计算的结果。这称为*记忆化*，有许多方法可以实现这一点。以下是一种方法。注意你需要导入 `typing.Callable`：

```
def memoize(f: Callable) -> Callable: ❶
    """ Memoize a function """

    cache = {} ❷

    def memo(x): ❸
        if x not in cache: ❹
            cache[x] = f(x) ❺
        return cache[x] ❻

    return memo ❼
```

- ❶ 定义一个函数，它接受一个函数（*可调用*的东西）并返回一个函数。
- ❷ 使用字典存储缓存值。
- ❸ 将 `memo()` 定义为围绕缓存的闭包。该函数在调用时将接受某个参数 x。
- ❹ 检查参数值是否在缓存中。
- ❺ 如果不在，则使用参数调用函数，并将该参数值的缓存设置为结果。
- ❻ 返回参数的缓存值。
- ❼ 返回新函数。

请注意，`memoize()` 函数返回一个新函数。在 Python 中，函数被视为*一等对象*，这意味着它们可以像其他类型的变量一样使用——你可以将它们作为参数传递并覆盖它们的定义。`memoize()` 函数是*高阶函数*（HOF）的一个例子，因为它接受其他函数作为参数。我将在整本书中使用其他 HOF，如 `filter()` 和 `map()`。

要使用 `memoize()` 函数，我将定义 `fib()`，然后用记忆化版本*重新定义它*。如果你运行这个，无论 *n* 有多高，你都会看到几乎即时的结果。

```
def main() -> None:
    args = get_args()

    def fib(n: int) -> int:
        return 1 if n in (1, 2) else fib(n - 2) * args.litter + fib(n - 1)

    fib = memoize(fib) ❶

    print(fib(args.generations))
```

- ❶ 用记忆化函数覆盖现有的 `fib()` 定义。

实现此目的的首选方法是使用*装饰器*，它是一个修改另一个函数的函数：

```
def main() -> None:
    args = get_args()

    @memoize ❶
    def fib(n: int) -> int:
        return 1 if n in (1, 2) else fib(n - 2) * args.litter + fib(n - 1)

    print(fib(args.generations))
```

- ❶ 用 `memoize()` 函数装饰 `fib()` 函数。

尽管编写记忆化函数很有趣，但事实再次证明，这是一个如此常见的实践，以至于其他人已经为我们解决了它。

可以移除 `memoize()` 函数，转而导入 `functools.lru_cache`（最近最少使用缓存）函数：

```python
from functools import lru_cache
```

使用 `lru_cache()` 函数装饰 `fib()` 函数，以最小干扰实现记忆化：

```python
def main() -> None:
    args = get_args()

    @lru_cache() ❶
    def fib(n: int) -> int:
        return 1 if n in (1, 2) else fib(n - 2) * args.litter + fib(n - 1)

    print(fib(args.generations))
```

❶ 通过 `lru_cache()` 函数装饰来记忆化 `fib()` 函数。注意 Python 3.6 需要括号，但 3.8 及更高版本则不需要。

## 基准测试解决方案

哪个方案最快？我已经向你展示了如何在 bash 中使用 `time` 命令配合 `for` 循环来比较命令的运行时间：

```bash
$ for py in ./solution1_list.py ./solution2_generator_islice.py ./solution3_recursion_lru_cache.py; do echo $py && time $py 40 5; done
./solution1_list.py
148277527396903091

real    0m0.070s
user    0m0.043s
sys     0m0.016s
./solution2_generator_islice.py
148277527396903091

real    0m0.049s
user    0m0.033s
sys     0m0.013s
./solution3_recursion_lru_cache.py
148277527396903091

real    0m0.041s
user    0m0.030s
sys     0m0.010s
```

看起来使用 LRU 缓存的递归解决方案是最快的，但我的数据量非常少——每个程序只运行了一次。而且，我必须肉眼观察这些数据来判断哪个最快。

有一个更好的方法。我安装了一个名为 `hyperfine` 的工具，它可以多次运行每个命令并比较结果：

```bash
$ hyperfine -L prg ./solution1_list.py,./solution2_generator_islice.py,./solution3_recursion_lru_cache.py '{prg} 40 5' --prepare 'rm -rf __pycache__'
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

看起来 `hyperfine` 对每个命令运行了 60-66 次，对结果取平均值，并发现 `solution3_recursion_lru_cache.py` 程序可能略快一些。另一个你可能觉得有用的基准测试工具是 `bench`，但你可以在互联网上搜索其他可能更符合你口味的基准测试工具。无论你使用什么工具，基准测试与测试一样，对于挑战你代码的假设至关重要。

> **注意**

我使用了 `--prepare` 选项来告诉 `hyperfine` 在运行命令前删除 `__pycache__` 目录。这是 Python 为缓存程序字节码而创建的目录。如果程序的源代码自上次运行以来没有更改，那么 Python 可以跳过编译并使用 `__pycache__` 目录中存在的字节码版本。我需要删除这个目录，因为 `hyperfine` 在运行命令时检测到了统计异常值，这可能是由于缓存效应造成的。

## 测试好的、坏的和丑陋的

对于每个挑战，我希望你花一部分时间通读测试。学习如何设计和编写测试与我展示的其他任何内容一样重要。正如我之前提到的，我的第一个测试检查预期的程序是否存在，并在需要时生成使用说明。之后，我通常会提供无效输入以确保程序失败。我想重点介绍针对坏的 *n* 和 *k* 参数的测试。它们本质上是相同的，所以我只展示第一个，因为它演示了如何随机选择一个无效的整数值——一个可能是负数或过大的值：

```python
def test_bad_n():
    """ Dies when n is bad """

    n = random.choice(list(range(-10, 0)) + list(range(41, 50))) ❶
    k = random.randint(1, 5) ❷
    rv, out = getstatusoutput(f'{RUN} {n} {k}') ❸
    assert rv != 0 ④
    assert out.lower().startswith('usage:') ⑤
    assert re.search(f'n "{n}" must be between 1 and 40', out) ⑥
```

+   1. 合并两个无效数字范围的列表并随机选择一个值。
2. 在 1 到 5 的范围内（包含两个边界）选择一个随机整数。
3. 使用参数运行程序并捕获输出。
4. 确保程序报告了失败（非零退出值）。
5. 检查输出是否以使用说明开头。
6. 查找描述 *n* 参数问题的错误消息。

我经常喜欢在测试中使用随机选择的无效值。这部分源于为学生编写测试，这样他们就不会编写在单个错误输入上就失败的程序，但我也发现它有助于我不为特定的输入值意外编码。我还没有介绍 `random` 模块，但它提供了一种进行伪随机选择的方法。首先，你需要导入该模块：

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

接下来的测试都向程序提供了有效的输入，例如：

```python
def test_2():
    """ Runs on good input """

    rv, out = getstatusoutput(f'{RUN} 30 4') ①
    assert rv == 0 ②
    assert out == '436390025825' ③
```

+   ① 这些是我在尝试解决 Rosalind 挑战时得到的值。
② 程序在此输入上不应失败。
③ 根据 Rosalind，这是正确答案。

测试，就像文档一样，是给你未来自己的一封情书。尽管测试可能看起来很乏味，但当你尝试添加一个功能却意外破坏了其他东西时，你会感激失败的测试。勤勉地编写和运行测试可以防止你部署有问题的程序。

## 在所有解决方案上运行测试套件

你已经看到在每一章中，我都会编写多个解决方案来探索解决问题的各种方法。我完全依赖我的测试来确保我的程序是正确的。你可能很好奇我是如何自动化测试每个解决方案的过程的。看看 *Makefile* 和 `all` 目标：

```bash
$ cat Makefile
.PHONY: test

test:
	python3 -m pytest -xv --flake8 --pylint --mypy fib.py tests/fib_test.py

all:
	../bin/all_test.py fib.py
```

> 警告

`all_test.py` 程序将在运行测试套件之前，用每个解决方案覆盖 `fib.py` 程序。这可能会覆盖你的解决方案。在运行 `make all` 之前，请务必将你的版本提交到 Git 或至少制作一个副本，否则你可能会丢失你的工作。

以下是 `all` 目标运行的 `all_test.py` 程序。我将把它分成两部分，从第一部分到 `get_args()`。现在大部分内容应该很熟悉了：

```python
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
    program: str ❶
    quiet: bool ❷

# -------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Run the test suite on all solution*.py',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('program', metavar='prg', help='Program to test') ❸

    parser.add_argument('-q', '--quiet', action='store_true', help='Be quiet') ❹

    args = parser.parse_args()

    return Args(args.program, args.quiet)
```

+   ❶ 要测试的程序名称，在本例中是 `fib.py`。
❷ 一个布尔值 True 或 False，用于创建更多或更少的输出
❸ 默认类型是 str
❹ `action='store_true'` 使其成为一个布尔标志。如果存在该标志，则值为 True，否则为 False。

`main()` 函数是进行测试的地方：

```python
def main() -> None:
    args = get_args()
    cwd = os.getcwd() ❶
    solutions = list(❷
        filter(partial(re.match, r'solution.*\.py'), os.listdir(cwd)))
```

for solution in sorted(solutions):
    print(f'===> {solution} <===')
    shutil.copyfile(solution, os.path.join(cwd, args.program))
    subprocess.run(['chmod', '+x', args.program], check=True)
    rv, out = getstatusoutput('make test')
    if rv != 0:
        sys.exit(out)

    if not args.quiet:
        print(out)

print('Done.')

1.  获取当前工作目录，如果你在运行命令时位于 *04_fib* 目录中，那么该目录就是当前工作目录。
2.  在当前目录中查找所有 *solution*.py* 文件。
3.  *filter()* 和 *partial()* 都是高阶函数（HOFs），我将在下文解释。
4.  文件名的顺序是随机的，因此需要遍历排序后的文件。
5.  将 *solution*.py* 文件复制到测试文件名。
6.  使程序可执行。
7.  运行 *make test* 命令，捕获返回值和输出。
8.  检查返回值是否不为零。
9.  在打印测试输出并返回非零值的同时退出此程序。
10. 除非程序被设置为静默模式，否则打印测试输出。

告知用户程序已正常完成。

我还没有介绍 `filter()` 或 `partial()`，但它们都是高阶函数。我将解释我如何以及为何使用它们。首先，`os.listdir()` 函数将返回目录的全部内容，包括文件和目录：

```
>>> import os
>>> files = os.listdir()
```

这里有很多内容，所以我将从 pprint 模块导入 `pprint()` 函数来*美化打印*这些内容：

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

我想过滤出以 *solution* 开头并以 *.py* 结尾的文件名。在命令行上，我会使用像 `solution*.py` 这样的*文件通配符*来匹配这个模式，其中 `*` 表示*零个或多个任意字符*，而 `.` 是一个字面点。这个模式的正则表达式版本是稍微复杂一些的 `solution.*\.py`，因为 `.`（点）是一个正则表达式元字符，表示*任意字符*，而 `*`（星号或星号）表示*零个或多个*（见图 4-5）。要表示一个字面点，我需要用反斜杠（\.）对其进行转义。注意，使用 r-string（*原始字符串*）来包含这个模式是谨慎的做法。

![](img/ad36d6023e719f42771e26fc2ec1679b_173_0.png)

当匹配成功时，会返回一个 re.Match 对象：

```
>>> import re
>>> re.match(r'solution.*\.py', 'solution1.py')
<re.Match object; span=(0, 12), match='solution1.py'>
```

当匹配失败时，会返回 None 值。我必须在这里使用 type()，因为 None 值在 REPL 中不会显示：

```
>>> type(re.match(r'solution.*\.py', 'fib.py'))
<class 'NoneType'>
```

我想将这个匹配应用于 os.listdir() 返回的所有文件。我可以使用 filter() 和 lambda 关键字来创建一个匿名函数。files 中的每个文件名都作为 name 参数传递给 match。filter() 只会返回从给定函数返回真值的元素，因此那些匹配失败时返回 None 的文件名会被排除：

```
>>> pprint(list(filter(lambda name: re.match(r'solution.*\.py', name),
files)))
['solution3_recursion_memoize_decorator.py',
 'solution2_generator_for_loop.py',
 'solution2_generator_islice.py',
 'solution3_recursion_memoize.py',
 'solution2_generator.py',
 'solution1_list.py',
 'solution3_recursion_lru_cache.py',
 'solution3_recursion.py']
```

你会看到 re.match() 函数接受两个参数——一个模式和一个要匹配的字符串。partial() 函数允许我部分应用该函数，结果是一个新函数。例如，operator.add() 函数期望两个值并返回它们的和：

```
>>> import operator
>>> operator.add(1, 2)
3
```

我可以创建一个将任何值加一的函数，如下所示：

```
>>> from functools import partial
>>> succ = partial(op.add, 1)
```

succ() 函数需要一个参数，并将返回后继值：

```
>>> succ(3)
4
>>> succ(succ(3))
5
```

同样，我可以创建一个函数 f()，它部分应用 re.match() 函数及其第一个参数（一个正则表达式模式）：

```
>>> f = partial(re.match, r'solution.*\.py')
```

f() 函数正在等待一个字符串来应用匹配：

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

我可以将 lambda 替换为部分应用的函数作为 filter() 的第一个参数：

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

## 深入探讨

编程有许多不同的风格，如过程式、函数式、面向对象等等。即使在像 Python 这样的面向对象语言中，我也可以使用非常不同的方法来编写代码。第一个解决方案可以被认为是一种*动态规划*方法，因为你试图通过首先解决较小的子问题来解决更大的问题。如果你对递归函数感兴趣，汉诺塔问题是另一个经典的练习。像 Haskell 这样的纯函数式语言大多避免使用 for 循环等构造，并严重依赖这类解决方案。口语和编程语言都塑造了我们的思维方式，我鼓励你尝试使用你所知道的其他语言来解决这个问题，看看你可能会写出怎样不同的解决方案。

## 复习

-   在 `get_args()` 函数内部，你可以对参数执行手动验证，并使用 `parser.error()` 函数手动生成 argparse 错误。
-   列表可以通过推入和弹出元素用作栈。
-   在函数中使用 yield 会将其转换为生成器。当函数 yield 一个值时，该值被返回，并且函数的状态被保留，直到请求下一个值。生成器可用于创建潜在的无限值流。
-   递归函数调用自身，递归可能导致严重的性能问题。一个解决方案是使用记忆化来缓存值并避免重新计算。
-   高阶函数是将其他函数作为参数的函数。
-   Python 的函数装饰器将高阶函数应用于其他函数。
-   基准测试是确定最佳性能算法的重要技术。hyperfine 和 bench 工具允许人们在多次迭代中比较命令的程序运行时间。
-   random 模块提供了许多用于伪随机选择值的函数。

# 第 5 章 计算 GC 含量：解析 FASTA 和分析序列

在第 1 章中，你计算了 DNA 字符串中的所有碱基。在这个练习中，你需要计算序列中的 G 和 C 的数量，并除以序列的长度以确定 GC 含量，如 Rosalind GC 页面上所述。GC 含量在几个方面具有信息性。在分子生物学中，较高的 GC 含量水平表示相对较高的熔解温度，并且编码蛋白质的 DNA 序列往往在富含 GC 的区域中被发现。解决这个问题的方法有很多，它们都始于使用 Biopython 解析 FASTA 文件，这是生物信息学中的一个关键文件格式。我将向你展示如何使用 Bio.SeqIO 模块来遍历文件中的序列，以识别具有最高 GC 含量的序列。

你将学习：

-   如何使用 Bio.SeqIO 解析 FASTA 格式
-   使用列表推导式、filter() 和 map() 表达 for 循环概念的几种方式
-   如何解决解析大文件时的运行时挑战，例如内存分配
-   关于 sorted() 函数的更多信息
-   如何在格式字符串中包含格式化指令
-   如何使用 sum() 函数对数字列表求和

## 入门

本程序的所有代码和测试都位于`05_gc`目录中。虽然我想将此程序命名为`gc.py`，但发现这与一个名为`gc.py`的重要Python模块冲突，该模块用于垃圾回收（如释放内存）。因此，我将使用`cgc.py`，其中*c*代表*计算*（calculate）。

首先复制第一个解决方案并查看用法：

```
$ cp solution1_list.py cgc.py
$ ./cgc.py -h
usage: cgc.py [-h] FILE

Compute GC content

positional arguments:
  FILE        Input sequence file

optional arguments:
  -h, --help  show this help message and exit
```

与第2章类似，此程序期望一个文件作为输入，并会拒绝无效或不可读的文件。为了说明第二点，使用`touch`创建一个空文件，然后使用`chmod`（更改模式）将权限设置为`000`（关闭所有读/写/执行位）：

```
$ touch cant-touch-this
$ chmod 000 cant-touch-this
```

请注意，错误消息明确告诉我缺少读取文件的权限：

```
$ ./cgc.py cant-touch-this
usage: cgc.py [-h] FILE
cgc.py: error: argument FILE: can't open 'cant-touch-this': \n[Errno 13] Permission denied: 'cant-touch-this'
```

现在使用有效输入运行程序，观察程序会打印出GC百分比最高的记录ID：

```
$ ./cgc.py tests/inputs/1.fa
Rosalind_0808 60.919540
```

要开始，请删除此程序并重新开始：

```
$ new.py -fp 'Compute GC content' cgc.py
Done, see new script "cgc.py".
```

以下展示了如何修改程序的第一部分，以接受一个有效的、可读的文件作为单个位置参数：

```
class Args(NamedTuple):
    """ Command-line arguments """
    file: TextIO ❶

# --------------------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Compute GC content',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', ❷
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        help='Input sequence file')

    args = parser.parse_args()

    return Args(args.file)
```

❶ Args类的唯一属性是一个文件句柄。

❷ 创建一个位置*文件*参数，该参数必须是一个可读的文本文件。

你的程序现在应该重现前面的用法。将你的`main()`修改为：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

验证它将打印输入文件的名称：

```
$ ./cgc.py tests/inputs/1.fa
tests/inputs/1.fa
```

最后，运行pytest查看你的进展。你应该通过前三个测试，第四个测试失败：

```
$ pytest -xv
============================= test session starts =============================
....
tests/cgc_test.py::test_exists PASSED [ 20%]
tests/cgc_test.py::test_usage PASSED [ 40%]
tests/cgc_test.py::test_bad_input PASSED [ 60%]
tests/cgc_test.py::test_good_input1 FAILED [ 80%]

================================= FAILURES ==================================
_____________________________ test_good_input1 _______________________________

def test_good_input1():
    """ Works on good input """

    rv, out = getstatusoutput(f'{RUN} {SAMPLE1}')
    assert rv == 0
    > assert out == 'Rosalind_0808 60.919540' ②
    E AssertionError: assert './tests/inputs/1.fa' == 'Rosalind_0808 60.919540'
    E - Rosalind_0808 60.919540 ③
    E + ./tests/inputs/1.fa ④

tests/cgc_test.py:48: AssertionError
========================= short test summary info =========================
FAILED tests/cgc_test.py::test_good_input1 - AssertionError: assert './tes...
!!!!!!!!!!!!!!!!!!!! stopping after 1 failure !!!!!!!!!!!!!!!!!!!!
========================= 1 failed, 3 passed in 0.34s =========================
```

+   1. 测试正在使用第一个输入文件运行程序。
    2. 输出预期为给定的字符串。
    3. 这是预期的字符串。
    4. 这是实际打印的字符串。

到目前为止，你已经创建了一个语法正确、结构良好且文档齐全的程序，它验证了文件输入，而这一切都只做了相对较少的工作。接下来你需要弄清楚如何找到GC含量最高的序列。

## 使用Biopython解析FASTA

你已经验证了此程序的输入将是一个文件。现在让我们讨论该文件的内容。它应该是FASTA格式的序列数据，这是一种表示生物序列的常用方式。让我们查看第一个文件以了解格式：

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

❶ FASTA记录以行首的`>`开始。序列ID是其后直到空格的所有文本。

❷ 序列可以是任意长度，可以跨越多行或放在单行上。

> 注意
> FASTA文件的头部可能会变得非常复杂。我建议你从NCBI查找真实序列，或查看`17_synth/tests/inputs`目录中的文件以获取更多示例。

虽然教你如何手动解析这个文件会很有趣（对于某些值的“有趣”），但我将直接使用Biopython的Bio.SeqIO模块：

```
>>> from Bio import SeqIO
>>> recs = SeqIO.parse('tests/inputs/1.fa', 'fasta')
```

❶ 第一个参数是输入文件的名称。由于此函数可以解析许多不同的记录格式，第二个参数是数据的格式。

`recs`的`type()`是什么？

```
>>> type(recs)
<class 'Bio.SeqIO.FastaIO.FastaIterator'>
```

我已经展示过几次迭代器了，甚至在第4章创建了一个。在那个练习中，我使用`next()`函数从斐波那契数列生成器中检索下一个值。我将检索第一条记录并检查其`type()`：

```
>>> rec = next(recs)
>>> type(rec)
<class 'Bio.SeqRecord.SeqRecord'>
```

要了解更多关于序列记录的信息，我强烈建议你阅读SeqRecord文档，以及在REPL中使用`help(rec)`查看文档。FASTA记录中的数据必须被解析，这意味着从其语法和结构中辨别数据的某些含义。如果你在REPL中求值`rec`，你会看到类似字典的内容。此输出与`repr(seq)`相同，用于“返回对象的规范字符串表示”：

```
SeqRecord(
    seq=Seq('CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGC...AGG'), ❶
    id='Rosalind_6404', ❷
    name='Rosalind_6404', ❸
    description='Rosalind_6404',
    dbxrefs=[])
```

+   ❶ 多行序列被连接成一个由Seq对象表示的单一序列。

❷ FASTA记录的ID是头部中从`>`之后开始直到第一个空格的所有字符。

❸ SeqRecord对象旨在处理具有更多字段的数据，例如*name*、*description*和数据库交叉引用（*dbxrefs*）。由于此FASTA记录中缺少这些字段，ID被复制用于name和description，而dbxrefs是空列表。

如果你`print()`序列，这些信息将被*字符串化*，因此更容易阅读。此输出与`str(rec)`相同，旨在提供对象的有用字符串表示：

```
>>> print(rec)
ID: Rosalind_6404
Name: Rosalind_6404
Description: Rosalind_6404
Number of features: 0
Seq('CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGC...AGG')
```

对于程序来说，最显著的特征是记录的序列。你可能期望这是一个`str`，但它实际上是另一个对象：

```
>>> type(rec.seq)
<class 'Bio.Seq.Seq'>
```

使用`help(rec.seq)`查看Seq对象提供了哪些属性和方法。我只想要DNA序列本身，可以通过使用`str()`函数将序列强制转换为字符串来获取：

```
>>> str(rec.seq)
'CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGCCTTCCCTCCCACTAATAATTCTGAGG'
```

请注意，这与我在第3章最后一个解决方案中用于创建反向互补序列的类相同。我可以在这里这样使用：

```
>>> rec.seq.reverse_complement()
Seq('CCTCAGAATTATTAGTGGGAGGGAAGGCCGGAAGCCTCAGAGAAACGGTTCTGG...AGG')
```

Seq 对象还有许多其他实用方法，我建议你查阅文档，因为这些方法能为你节省大量时间<sup>1</sup>。此时，你可能觉得已有足够信息来完成挑战。你需要遍历所有序列，计算其中G或C碱基所占百分比，并返回具有最大值的记录的ID和GC含量。我建议你尝试自己编写解决方案。如果需要更多帮助，我会展示一种方法，然后在解决方案中介绍几种变体。

## 使用 for 循环遍历序列

由于我使用 argparse 来验证文件输入参数，文件参数将是一个已打开的文件句柄。之前我展示了 SeqIO.parse() 的第一个参数是文件名，使用文件句柄同样有效。请记住，该函数还需要第二个参数来指定输入文件的格式：

```
>>> from Bio import SeqIO
>>> recs = SeqIO.parse(open('./tests/inputs/1.fa'), 'fasta')
```

我可以使用 for 循环遍历每条记录，打印其 ID 和序列的前10个碱基：

```
>>> for rec in recs:
...     print(rec.id, rec.seq[:10])
...
Rosalind_6404 CCTGCGGAAG
Rosalind_5959 CCATCGGTAG
Rosalind_0808 CCACCCTCGT
```

花点时间再次运行这些行，注意将不会打印任何内容：

```
>>> for rec in recs:
...     print(rec.id, rec.seq[:10])
...
```

之前我提到过，recs 是一个 Bio.SeqIO.FastaIO.FastaIterator，与所有迭代器一样，它会生成值直到耗尽。如果你想再次遍历记录，需要使用 SeqIO.parse() 函数重新创建 recs 对象。

目前，假设序列如下：

```
>>> seq = 'CCACCCTCGTGGTATGGCT'
```

我需要找出该字符串中有多少个C和G。我可以使用另一个 for 循环遍历序列的每个碱基，并在碱基为G或C时增加计数器。

```
gc = 0 ❶
for base in seq: ❷
    if base in ('G', 'C'): ❸
        gc += 1 ❹
```

+   ❶ 初始化一个变量用于计数G/C碱基。
❷ 遍历序列中的每个碱基（字符）。
❸ 检查碱基是否在包含G或C的元组中。
❹ 增加GC计数器。

要计算GC含量百分比，将GC计数除以序列长度：

```
>>> gc
12
>>> len(seq)
19
>>> gc / len(seq)
0.631578947368421
```

程序的输出应为具有最高GC含量的序列ID、一个空格，以及截断到六位有效数字的GC含量。格式化数字最简单的方法是了解更多关于 `str.format()` 的知识。帮助文档中相关内容不多，因此我建议你阅读 [PEP 3101](https://peps.python.org/pep-3101/) 关于高级字符串格式化的部分。

我已经展示了如何使用 `{}` 作为占位符，通过 `str.format()` 或 f-string 来插值变量。我可以在花括号内的冒号（`:`）后添加格式化指令。语法类似于类C语言中 `printf()` 函数的用法，因此 `{:0.6f}` 表示保留6位小数的浮点数：

```
>>> '{:0.6f}'.format(gc * 100 / len(seq))
'63.157895'
```

或者直接在 f-string 中执行代码：

```
>>> f'{gc * 100 / len(seq):0.06f}'
'63.157895'
```

要找出GC含量最高的序列，你有几个选择，我将在解决方案中演示：

+   - 创建一个包含所有ID和GC含量的列表（元组列表很合适）。按GC含量排序列表并取最大值。
- 跟踪最大值的ID和GC含量。当发现新的最大值时覆盖它。

我认为这些信息足以让你完成解决方案。你能做到的。恐惧是思维的杀手。坚持下去，直到通过*所有*测试，包括代码检查和类型检查。你的测试输出应类似于：

```
$ make test
python3 -m pytest -xv --disable-pytest-warnings --flake8 --pylint --mypy \n    cgc.py tests/cgc_test.py
============================= test session starts =============================
...

cgc.py::FLAKE8 SKIPPED
[ 10%]
cgc.py::mypy PASSED
[ 20%]
tests/cgc_test.py::FLAKE8 SKIPPED
[ 30%]
tests/cgc_test.py::mypy PASSED
[ 40%]
tests/cgc_test.py::test_exists PASSED
[ 50%]
tests/cgc_test.py::test_usage PASSED
[ 60%]
tests/cgc_test.py::test_bad_input PASSED
[ 70%]
tests/cgc_test.py::test_good_input1 PASSED
[ 80%]
tests/cgc_test.py::test_good_input2 PASSED
[ 90%]
::mypy PASSED
[100%]
================================= mypy ==================================
Success: no issues found in 2 source files
============================= 8 passed, 2 skipped in 1.60s =============================
```

## 解决方案

与之前一样，所有解决方案共享相同的 get_args()，因此只展示差异部分。

### 解决方案 1：使用列表

让我们看看我的第一个解决方案。我总是尝试从最明显、最简单的方法开始，你会发现这通常也是最冗长的。一旦你理解了逻辑，我希望你能掌握更强大、更简洁的方式来表达相同的想法。对于这个第一个解决方案，请确保也从 typing 模块导入 List 和 Tuple：

```
def main() -> None:
    args = get_args()
    seqs: List[Tuple[float, str]] = [] ❶

    for rec in SeqIO.parse(args.file, 'fasta'): ❷
        gc = ❸
        for base in rec.seq.upper(): ❹
            if base in ('C', 'G'): ❺
                gc += 1 ❻
        pct = (gc * 100) / len(rec.seq) ❼
        seqs.append((pct, rec.id)) ❽

    high = max(seqs) ❾
    print(f'{high[1]} {high[0]:0.6f}') ❿
```

+   ❶ 初始化一个空列表，用于存放以元组形式存储的GC含量和序列ID。
❷ 遍历输入文件中的每条记录。
❸ 初始化一个GC计数器。
❹ 遍历序列大写后的每个碱基，以防输入可能包含大小写混合。
❺ 检查碱基是否为C或G。
❻ 增加GC计数器。
❼ 计算GC含量。
❽ 添加一个新的元组，包含GC含量和序列ID。
❾ 取最大值。
❿ 打印最大值的序列ID和GC含量。

> **注意**

`seqs` 变量上的类型注解 `List[Tuple[float, str]]` 不仅提供了一种使用 `mypy` 等工具进行程序化代码检查的方式，还增加了一层文档说明。这段代码的读者不必跳到前面去查看将添加到列表中的数据类型，因为它已通过类型明确描述。

在这个解决方案中，我决定创建一个包含所有ID和GC百分比的列表，主要是为了向你展示如何创建元组列表。然后我想指出Python排序的几个神奇特性。让我们从 `sorted()` 函数开始，它对字符串的操作正如你所想：

```
>>> sorted(['McClintock', 'Curie', 'Doudna', 'Charpentier'])
['Charpentier', 'Curie', 'Doudna', 'McClintock']
```

当所有值都是数字时，它们将按数值排序，这对我来说很好：

```
>>> sorted([2, 10, 1])
[1, 2, 10]
```

注意，相同的值*作为字符串*将按字典顺序排序：

```
>>> sorted(['2', '10', '1'])
['1', '10', '2']
```

## PYTHON 列表应该是同质的

比较不同类型（如字符串和整数）会导致异常：

```
>>> sorted([2, '10', 1])
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: '<' not supported between instances of 'str' and 'int'
```

虽然在Python中混合列表中的类型是可接受的做法，但这很可能会导致问题。这让我想起Henny Youngman的一个笑话：一个人去看医生。他说：“医生，我这样做时会痛。”医生说：“那就别那样做。”

本质上，Python有点像这里的医生，是的，如果你尝试对混合类型的列表进行排序，会导致运行时异常，所以别那样做。为避免这种情况，请始终使用类型声明来描述你的数据：

```
seqs: List[Tuple[float, str]] = []
```

尝试添加这一行：

```
seqs.append('foo')
```

然后使用 mypy 检查程序，看看错误信息如何清晰地显示这违反了数据描述：

```
$ mypy solution1_list.py
solution1_list.py:38: error: Argument 1 to "append" of "list" has incompatible type "str"; expected "Tuple[float, str]"
Found 1 error in 1 file (checked 1 source file)
```

另一个选择是使用 numpy 模块创建一个*数组*，它类似于Python列表，但所有值都要求（并强制转换为）相同类型。numpy 中的数组速度更快（由于内存管理）并且比 Python 列表更安全。请注意，混合字符串和数字会导致一个字符串列表：

```
>>> import numpy as np
>>> nums = np.array([2, '10', 1])
>>> nums
array(['2', '10', '1'], dtype='<U21')
```

虽然这不正确——我希望它们是整数——但至少是安全的。我可以在列表推导式中使用 `int()` 函数将所有值强制转换为整数：

```
>>> [int(n) for n in [2, '10', 1]]
[2, 10, 1]
```

或者使用高阶函数 `map()` 来表达相同的事情，该函数接受像 `int()` 这样的函数作为第一个参数，并将其应用于序列中的所有元素，以返回一个由该函数转换后的新元素列表：

```
>>> list(map(int, [2, '10', 1]))
[2, 10, 1]
```

这使得排序变得很好：

```
>>> sorted(map(int, [2, '10', 1]))
[1, 2, 10]
```

现在考虑一个元组列表，其中第一个元素是浮点数，第二个元素是字符串。`sorted()` 将如何处理？首先按第一个元素*数值*排序所有数据，然后按第二个元素*字典序*排序：

```
>>> sorted([(0.2, 'foo'), (.01, 'baz'), (.01, 'bar')])
[(0.01, 'bar'), (0.01, 'baz'), (0.2, 'foo')]
```

将序列结构化为 `List[Tuple[float, str]]` 利用了 `sorted()` 的这种内置行为，允许我快速按 GC 含量对序列进行排序并选择最高值：

```
>>> high = sorted(seqs)[-1]
```

这与找到最高值相同，而 `max()` 函数可以更轻松地完成：

```
>>> high = max(seqs)
```

`high` 是一个元组，其中第 1 个位置是序列 ID，第 0 个位置是需要格式化的 GC 含量：

```
print(f'{high[1]} {high[0]:0.6f}')
```

## 解决方案 2：类型注解和单元测试

隐藏在 for 循环中的是一个计算 GC 的核心代码，需要将其提取到一个带有测试的函数中。遵循测试驱动开发（TDD）的理念，我将首先定义一个 `find_gc()` 函数：

```
def find_gc(seq: str) -> float:
    """ Calculate GC content """
    return 0.
```

- 1. 该函数接受一个字符串并返回一个浮点数。
- 2. 目前，返回 0。注意尾随的 `.` 告诉 Python 这是一个浮点数。这是 `0.0` 的简写。

接下来，我将定义一个用作单元测试的函数。由于我使用 pytest，此函数的名称必须以 `test_` 开头。由于我正在测试 `find_gc()` 函数，我喜欢将函数命名为 `test_find_gc`。我将使用一系列 `assert` 语句来测试函数是否为给定输入返回预期结果。请注意，此测试函数既作为正式测试，也作为额外的文档，因为读者可以清楚地看到输入和输出：

```
def test_find_gc():
    """ Test find_gc """

    assert find_gc('') == 0. ①
    assert find_gc('C') == 100. ②
    assert find_gc('G') == 100. ③
    assert find_gc('CGCCG') == 100. ④
    assert find_gc('ATTAA') == 0.
    assert find_gc('ACGT') == 50.
```

- ① 如果一个函数接受字符串，我总是从测试空字符串开始，以确保它返回有用的内容。
- ② 单个 C 应该是 100% GC。
- ③ 单个 G 也是如此。
- ④ 其他各种测试，以不同百分比混合碱基。

很少有可能详尽检查函数的每个可能输入，因此我经常依赖抽查。请注意，`hypothesis` 模块可以生成随机值进行测试。可以想象，`find_gc()` 函数足够简单，这些测试就足够了。我编写函数的目标是让它们尽可能简单，但不能更简单。

> 编写代码有两种方式：编写代码如此简单，以至于显然没有错误；或者编写代码如此复杂，以至于没有明显的错误。
—Tony Hoare

`find_gc()` 和 `test_find_gc()` 函数位于 `cgc.py` 程序中，而不是在 `tests/cgc_test.py` 模块中。要执行单元测试，我运行 `pytest` 对源代码进行测试，期望测试失败：

```
$ pytest -v cgc.py
============================= test session starts =============================
...
cgc.py::test_find_gc FAILED                                          [100%] ❶

================================= FAILURES ==================================
_________________________________ test_gc _________________________________

def test_find_gc():
    """ Test find_gc """

    assert find_gc('') == 0. ❷
>   assert find_gc('C') == 100. ❸
E   assert 0 == 100.0
E    +0
E    -100.0

cgc.py:74: AssertionError
=========================== short test summary info ============================
FAILED cgc.py::test_gc - assert 0 == 100.0
============================= 1 failed in 0.32s ==============================
```

- ❶ 单元测试如预期失败。
- ❷ 第一个测试通过，因为它期望 0。
- ❸ 此测试失败，因为它应该返回 100。

现在我建立了一个基线，可以在此基础上继续。我知道我的代码未能满足使用测试正式定义的一些期望。为了解决这个问题，我将所有相关代码从 `main()` 移动到函数中：

```
def find_gc(seq: str) -> float:
    """ Calculate GC content """

    if not seq: ❶
        return 0 ❷

    gc = 0 ❸
    for base in seq.upper():
        if base in ('C', 'G'):
            gc += 1

    return (gc * 100) / len(seq)
```

- ❶ 这可以防止在序列为空字符串时尝试除以 0。
- ❷ 如果没有序列，GC 含量为 0。
- ❸ 这与之前的代码相同。

再次运行 `pytest` 以检查函数是否正常工作：

```
$ pytest -v cgc.py
============================= test session starts =============================
...

cgc.py::test_gc PASSED
[100%]

============================== 1 passed in 0.30s ===============================
```

这就是测试驱动开发：

- 定义要测试的函数
- 编写测试
- 确保函数未通过测试
- 使函数正常工作
- 确保函数通过测试（并且所有先前的测试仍然通过）

如果以后遇到触发代码错误的序列，你可以修复代码并将其添加为更多测试。你不必担心奇怪的情况，比如 `find_gc()` 函数接收到 `None` 或整数列表*因为我使用了类型注解*。测试很有用。类型注解很有用。结合测试和类型可以产生更容易验证和理解的代码。

我想为此解决方案添加另一个补充，即添加一个自定义类型来记录保存 GC 含量和序列 ID 的元组。我将其称为 `MySeq`，以避免与 `Bio.Seq` 类混淆。在 `Args` 定义下方添加此内容：

```
class MySeq(NamedTuple):
    """ Sequence """
    gc: float ①
    name: str ②
```

- ① GC 含量是一个百分比。
- ② 我更喜欢使用字段名 `id`，但这与 Python 内置的 `id()` *身份*函数冲突。

以下是将其合并到代码中的方式：

```
def main() -> None:
    args = get_args()
    seqs: List[MySeq] = [] ①

    for rec in SeqIO.parse(args.file, 'fasta'):
        seqs.append(MySeq(find_gc(rec.seq), rec.id)) ②

    high = sorted(seqs)[-1] ③
    print(f'{high.name} {high.gc:0.6f}') ④
```

- 1. 使用 `MySeq` 作为类型注解。
- 2. 使用 `find_gc()` 函数的返回值和记录 ID 创建 `MySeq`。
- 3. 这仍然有效，因为 `MySeq` 是一个元组。
- 4. 使用字段访问而不是元组的索引位置。

这个版本的程序可以说更容易阅读。你可以并且应该创建任意多的自定义类型，以更好地记录和测试你的代码。

## 解决方案 3：保持一个运行中的最大值变量

之前的解决方案效果很好，但它有点冗长，并且不必要地跟踪*所有*序列，而我实际上只关心最大值。考虑到测试输入很小，这永远不会成为问题，但生物信息学总是关于扩展。试图存储所有序列的解决方案最终会崩溃。考虑处理 100 万个序列，或 10 亿个，或 1000 亿个。最终，我会耗尽内存。

这是一个可以扩展到任意数量序列的解决方案，因为它只分配一个元组来记住最高值：

```
def main():
    args = get_args()
    high = MySeq(0., '') ①

    for rec in SeqIO.parse(args.file, 'fasta'):
        pct = find_gc(rec.seq) ②
        if pct > high.gc: ③
            high = MySeq(pct, rec.id) ④
```

## 方案四：使用带守卫条件的列表推导式

图5-1展示了另一种查找序列中所有C和G的方法：使用列表推导式结合第一种方案中的复合if比较，这被称为*守卫条件*：

```
for base in rec.seq.upper():
    if base == 'C' or base == 'G':
```

```
[base for base in rec.seq.upper() if base == 'C' or base == 'G']
```

创建一个新列表

返回这个结果

执行此操作（for循环）

如果此条件为真（守卫条件）

图5-1. 带守卫条件的列表推导式将仅选择那些对if表达式返回真值的元素。

列表推导式仅生成通过守卫测试的元素，我可以通过检查碱基是否在字符串'CG'中来进一步简化：

```
>>> gc = [base for base in 'CCACCCTCGTGGTATGGCT' if base in 'CG']
>>> gc
['C', 'C', 'C', 'C', 'C', 'C', 'G', 'G', 'G', 'G', 'G', 'C']
```

由于结果是一个新列表，我可以使用`len()`函数来找出有多少个C和G：

```
>>> len(gc)
12
```

我将这个想法整合到`find_gc()`函数中：

```
def find_gc(seq: str) -> float:
    """ 计算GC含量 """

    if not seq:
        return 0

    gc = len([base for base in seq.upper() if base in 'CG']) ❶
    return (gc * 100) / len(seq)
```

❶ 另一种统计C和G数量的方法是使用带守卫条件的列表推导式来选择它们。

## 方案五：使用filter函数

带守卫条件的列表推导式的思想可以用高阶函数`filter()`来表达。本章前面我使用了`map()`函数将`int()`函数应用于列表的所有元素，以生成一个新的整数列表。`filter()`函数的工作方式类似，接受一个函数作为第一个参数，一个可迭代对象作为第二个参数。不过，它的不同之处在于，只有当函数应用于元素时返回真值的元素才会被返回。由于这是一个惰性函数，我需要在REPL中使用`list()`进行强制转换：

```
>>> list(filter(lambda base: base in 'CG', 'CCACCCTCGTGGTATGGCT'))
['C', 'C', 'C', 'C', 'C', 'C', 'G', 'G', 'G', 'G', 'G', 'C']
```

所以，这是表达上一个方案中相同思想的另一种方式：

```
def find_gc(seq: str) -> float:
    """ 计算GC含量 """

    if not seq:
        return 0

    gc = len(list(filter(lambda base: base in 'CG', seq.upper()))) ❶
    return (gc * 100) / len(seq)
```

❶ 使用`filter()`仅选择匹配C或G的碱基。

## 方案六：使用map函数并对布尔值求和

`map()`函数是我的最爱之一，所以我想展示另一种使用它的方法。我可以使用`map()`将每个碱基转换为1（如果是C或G）或0（否则）：

```
>>> seq = 'CCACCCTCGTGGTATGGCT'
>>> list(map(lambda base: 1 if base in 'CG' else 0, seq))
[1, 1, 0, 1, 1, 1, 0, 1, 1, 0, 1, 1, 0, 0, 0, 1, 1, 1, 0]
```

然后统计C和G的数量就变成了对这个列表求和的问题，我可以使用`sum()`函数来完成：

```
>>> sum(map(lambda base: 1 if base in 'CG' else 0, seq))
12
```

### 布尔值实际上是整数

Python可以使用布尔代数通过and/or组合True/False等值：

```
>>> True and False
False
>>> True or False
True
```

你认为如果使用+代替and会发生什么？

```
>>> True + True
2
>>> True + False
1
```

事实证明，布尔值在底层实际上是整数，其中True是1，False是0。

我可以简化我的`map()`，使其返回比较的结果（这是一个布尔值，但实际上是整数），然后对这个结果求和：

```
>>> sum(map(lambda base: base in 'CG', seq))
12
```

以下是我如何整合这个想法：

```
def find_gc(seq: str) -> float:
    """ 计算GC含量 """

    if not seq:
        return 0

    gc = sum(map(lambda base: base in 'CG', seq.upper()))
    return (gc * 100) / len(seq)
```

-   1. 根据碱基与C或G的比较，将序列转换为布尔值，然后对True（1）值求和以获得计数。

## 方案七：使用正则表达式查找模式

到目前为止，我已经向你展示了多种手动遍历字符串中字符序列以挑选出匹配C或G的字符的方法。这就是模式匹配，而这正是正则表达式要做的事情。你需要付出的代价是学习另一种领域特定语言（DSL），但这非常值得，因为正则表达式在Python之外也被广泛使用。首先导入`re`模块：

```
>>> import re
```

你应该阅读`help(re)`，因为这是一个非常有用的模块。我想使用`re.findall()`函数来查找字符串中模式的所有出现。我可以通过使用方括号括起任何我想包含的字符来为正则表达式引擎创建一个*字符类*模式。字符类`[GC]`表示*匹配G或C*：

```
>>> re.findall('[GC]', 'CCACCCTCGTGGTATGGCT')
['C', 'C', 'C', 'C', 'C', 'C', 'G', 'G', 'G', 'G', 'G', 'C']
```

像之前一样，我可以使用`len()`函数来找出有多少个C和G。以下代码展示了我如何将其整合到我的函数中。注意，我使用if表达式在序列为空字符串时返回0，以避免在`len(seq)`为0时进行除法运算：

```
def find_gc(seq: str) -> float:
    """ 计算GC含量 """
    return len(re.findall('[GC]', seq.upper())) * 100 / len(seq) if seq else 0
```

请注意，从 `main()` 函数调用此函数时，必须显式地将 `rec.seq` 值（一个 Seq 对象）通过 `str()` 强制转换为字符串，这一点很重要：

```
def main() -> None:
    args = get_args()
    high = MySeq(0., '')

    for rec in SeqIO.parse(args.file, 'fasta'):
        pct = find_gc(str(rec.seq)) ❶
        if pct > high.gc:
            high = MySeq(pct, rec.id)

    print(f'{high.name} {high.gc:0.6f}')
```

❶ 将序列强制转换为字符串值，否则传递的将是 Seq 对象。

## 解决方案 8：一个更复杂的 find_gc 函数

在这个最终解决方案中，我将把 `main()` 中几乎所有的代码都移入 `find_gc()` 函数。我希望该函数接受一个 SeqRecord 对象，而不是序列字符串，并且希望它返回 MySeq 元组：

首先，我将修改测试：

```
def test_find_gc() -> None:
    """ Test find_gc """

    assert find_gc(SeqRecord(Seq(''), id='123')) == (0.0, '123')
    assert find_gc(SeqRecord(Seq('C'), id='ABC')) == (100.0, 'ABC')
    assert find_gc(SeqRecord(Seq('G'), id='XYZ')) == (100.0, 'XYZ')
    assert find_gc(SeqRecord(Seq('ACTG'), id='ABC')) == (50.0, 'ABC')
    assert find_gc(SeqRecord(Seq('GGCC'), id='XYZ')) == (100.0, 'XYZ')
```

这些测试本质上与之前相同，但现在我传递的是 SeqRecord 对象。为了在 REPL 中使其工作，你需要导入几个类：

```
>>> from Bio.Seq import Seq
>>> from Bio.SeqRecord import SeqRecord
>>> seq = SeqRecord(Seq('ACTG'), id='ABC')
```

如果你查看这个对象，它看起来与我从输入文件中读取的数据非常相似，因为我只关心 *seq* 字段：

```
SeqRecord(seq=Seq('ACTG'),
    id='ABC',
    name='<unknown name>',
    description='<unknown description>',
    dbxrefs=[])
```

如果你运行 pytest，你的 `test_find_gc()` 函数应该会失败，因为你还没有修改你的 `find_gc()` 函数。以下是我的编写方式：

```
def find_gc(rec: SeqRecord) -> MySeq: ❶
    """ Return the GC content, record ID for a sequence """

    pct = 0. ❷
    if seq := str(rec.seq): ❸
        gc = len(re.findall('[GC]', seq.upper())) ❹
        pct = (gc * 100) / len(seq)

    return MySeq(pct, rec.id) ❺
```

+   ❶ 该函数接受一个 SeqRecord 并返回一个 MySeq。
❷ 将其初始化为浮点数 0。
❸ 此语法是 Python 3.8 新增的，允许在一行中使用 `:=` 赋值运算符进行变量赋值（第一步）和测试（第二步）。
❹ 这与之前的代码相同。
❺ 返回一个 MySeq 对象。

> 注意

*海象运算符* `:=` 是在 [PEP 572](https://peps.python.org/pep-0572/) 中提出的，该提案指出 `=` 运算符仅允许在语句形式中命名表达式的结果，“使其在列表推导式和其他表达式上下文中不可用。”这个新运算符结合了两个动作：将表达式的值*赋给*一个变量，然后*求值*该变量。在前面的代码中，`seq` 被赋值为字符串化序列的值。如果该值求值为真值（例如非空字符串），则将执行后续的代码块。

这彻底改变了 `main()` 函数。`for` 循环可以结合 `map()` 函数，将每个 `SeqRecord` 转换为 `MySeq`：

```
def main() -> None:
    args = get_args()
    high = MySeq(0., '') ❶
    for seq in map(find_gc, SeqIO.parse(args.file, 'fasta')): ❷
        if seq.gc > high.gc: ❸
            high = seq ❹

    print(f'{high.name} {high.gc:0.6f}') ❺
```

+   ❶ 初始化 high 变量。
❷ 使用 `map()` 将每个 `SeqRecord` 转换为 `MySeq`。
❸ 将当前序列的 GC 含量与当前最高值进行比较。
❹ 覆盖该值。
❺ 打印结果。

扩展 `find_gc()` 函数的目的是隐藏程序更多的内部细节，以便我可以编写更具表达力的程序。

你可能不同意，但我认为这是程序最易读的版本。

## 基准测试

那么，哪个是赢家呢？有一个 `bench.sh` 程序，它将使用 `seqs.fa` 文件对所有 *solution*.py* 运行 hyperfine。结果如下：

```
Summary
  './solution3_max_var.py seqs.fa' ran
    2.15 ± 0.03 times faster than './solution8_list_comp_map.py seqs.fa'
    3.88 ± 0.05 times faster than './solution7_re.py seqs.fa'
    5.38 ± 0.11 times faster than './solution2_unit_test.py seqs.fa'
    5.45 ± 0.18 times faster than './solution4_list_comp.py seqs.fa'
    5.46 ± 0.14 times faster than './solution1_list.py seqs.fa'
    6.22 ± 0.08 times faster than './solution6_map.py seqs.fa'
    6.29 ± 0.14 times faster than './solution5_filter.py seqs.fa'
```

## 进一步探索

尝试编写你自己的 FASTA 解析器。创建一个名为 *faparser* 的新目录：

```
$ mkdir faparser
```

进入该目录，并使用 `-t|--write_test` 选项运行 `new.py`：

```
$ cd faparser/
$ new.py -t faparser.py
Done, see new script "faparser.py".
```

你现在应该有一个包含 *tests* 目录和一个起始测试文件的结构：

```
$ tree
.
├── Makefile
├── faparser.py
└── tests
    └── faparser_test.py

1 directory, 3 files
```

你可以运行 `make test` 或 `pytest` 来验证一切至少可以运行。将 `05_gc` 中的 `tests/inputs` 目录复制到新的 `tests` 目录中，这样你就有一些测试输入文件了。现在考虑一下你希望你的新程序如何工作。我猜想它会接受一个（或多个）可读的文本文件作为输入，因此你可以相应地定义你的参数。然后你的程序将如何处理这些数据？例如，你希望它打印每个序列的 ID 和长度吗？现在编写测试和代码来手动解析输入的 FASTA 文件并打印输出。挑战一下自己。

## 复习

- `Bio.SeqIO.parse()` 函数将解析 FASTA 格式的序列文件为记录，使我们能够访问记录的 ID 和序列。
- 你可以使用多种构造来遍历可迭代对象的所有元素，包括 `for` 循环、列表推导式以及 `filter()` 和 `map()` 函数。
- 在生物信息学中，输入文件可能变得非常大，因此避免编写读取整个文件（如序列文件）的算法通常很重要。
- `sorted()` 函数将按字典顺序和数值顺序分别对同质的字符串列表和数字列表进行排序。它还可以使用元组的每个位置按顺序对同质的元组列表进行排序。
- 字符串的格式化模板可以包含类似 `printf()` 的指令，以控制输出值的呈现方式。
- `sum()` 函数将对数字列表求和。
- 正则表达式可以在字符串中查找文本模式。

> 1 “数周的编码可以为你节省数小时的规划。” —— 未知

# 第 6 章. 寻找汉明距离：计算点突变

汉明距离（以序言中提到的同一位理查德·汉明命名）是将一个字符串转换为另一个字符串所需的编辑次数。它是衡量序列相似性的一个指标。我为此编写了几个其他指标，从第 1 章计算所有碱基开始，到第 5 章计算 GC 含量。虽然 GC 含量在实际中具有信息量，因为编码区域往往富含 GC，但四核苷酸频率的实用性相当差。例如，序列 *AAACCCGGGTTT* 和 *CGACGATATGTC* 差异巨大，却产生相同的特征：

```
$ ./dna.py AAACCCGGGTTT
3 3 3 3
$ ./dna.py CGACGATATGTC
3 3 3 3
```

单独来看，四核苷酸频率使这些序列看起来相同，但很明显它们会产生完全不同的蛋白质序列，因此在功能上可能也不同。图 6-1 描绘了这两个序列的比对，表明 12 个碱基中只有 3 个是相同的，这意味着它们只有 25% 的相似性。

![](img/ad36d6023e719f42771e26fc2ec1679b_215_0.png)

图 6-1. 两个序列的比对，垂直线表示匹配的碱基。

相比之下，这些序列之间的汉明距离是 9，这意味着需要改变 9 个碱基才能将一个序列转换为另一个序列。在生物信息学中，汉明距离基本上等同于单核苷酸多态性（SNPs，发音为 *snips*）或单核苷酸变异（SNVs，发音为 *snivs*）。请注意，该算法远不及序列比对等可以识别插入和缺失的方法，因为它只考虑了一个碱基变为另一个值的变化。例如，图 6-2 显示，序列 *AAACCCGGGTTT* 和 *AACCCGGGTTTA* 在比对时（左侧）有 92% 的相似性，因为它们只相差一个碱基。然而，汉明距离（右侧）显示只有 4 个碱基是相同的，这意味着它们只有 33% 的相似性。

## 入门指南

你应该在仓库的 `06_hamm` 目录中工作。我建议你先了解解决方案的运作方式，因此将其中一个解决方案复制到 `hamm.py` 程序中并请求帮助：

```
$ cp solution1_abs_iterate.py hamm.py
$ ./hamm.py -h
usage: hamm.py [-h] FILE

Hamming distance

positional arguments:
  FILE        File input

optional arguments:
  -h, --help  show this help message and exit
```

该程序需要一个文件作为输入，因此你可以放心地假设它使用了 `argparse.FileType`。该文件的结构应类似于 [Rosalind 页面](https://rosalind.info/problems/hamm/) 上显示的输入，即两个序列由换行符分隔：

```
$ cat tests/inputs/1.txt
GAGCCTACTAACGGGAT
CATCGTAATGACGGCCT
```

使用此输入运行程序并验证答案是否为 7：

```
$ ./hamm.py tests/inputs/1.txt
7
```

运行测试（使用 `pytest` 或 `make test`）以查看通过的测试套件。一旦你理解了预期内容，请删除此文件并从头开始：

```
$ new.py -fp 'Hamming distance' hamm.py
Done, see new script "hamm.py".
```

定义参数，使程序需要一个位置文件参数：

```
import argparse
from typing import NamedTuple, TextIO

class Args(NamedTuple):
    """ Command-line arguments """
    file: TextIO

# -------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Hamming distance',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        help='Input file',
                        metavar='FILE',
                        type=argparse.FileType('rt'))

    args = parser.parse_args()

    return Args(args.file)
```

修改 `main()` 以打印输入文件的内容。请记住，`args.file` 是一个打开的文件句柄，因此我可以调用 `args.file.read()` 来读取全部内容。由于文件以换行符结尾，我将告诉 `print()` 省略其自身的换行符：

```
def main() -> None:
    args = get_args()
    print(args.file.read(), end='')
```

此时，你应该有一个程序，它可以打印用法、验证文件输入并打印文件内容：

```
$ ./hamm.py tests/inputs/1.txt
GAGCCTACTAACGGGAT
CATCGTAATGACGGCCT
```

如果你运行 pytest，你应该会发现程序通过了前三个测试。它应该在 test_input1 测试中失败，并显示如下消息：

```
============================= FAILURES =============================
____________________________ test_input1 _____________________________

def test_input1() -> None:
    """ Test with input1 """

>       run(INPUT1, '7')

tests/hamm_test.py:58:

file = './tests/inputs/1.txt', expected = '7'

def run(file: str, expected: str) -> None:
    """ Run with input """

    rv, out = getstatusoutput(f'{RUN} {file}') ❶
    assert rv == 0
>       assert out.rstrip() == expected ❷
E       AssertionError: assert 'GAGCCTACTAAC...GTAATGACGGCCT' == '7' ❸
E         - 7
E         + GAGCCTACTAACGGGAT
E         + CATCGTAATGACGGCCT
```

- ❶ 程序正在使用输入文件 ./tests/inputs/1.txt 运行。
- ❷ 这是测试中失败的那一行。
- ❸ 具体来说，程序打印了文件内容，但应该打印 7。

## 读取输入

首先，我想将两个序列分到两个变量中。这是一种方法：

```
def main():
    args = get_args()
    seq1, seq2 = args.file.read().splitlines()[:2]
    print(seq1, seq2)
```

读取内容，按换行符分割成列表，切片前两个元素，解包到两个变量中。

要理解这是如何工作的，请考虑读取第一个输入文件：

```
>>> fh = open('./tests/inputs/1.txt')
>>> contents = fh.read()
>>> contents
'GAGCCTACTAACGGGAT\nCATCGTAATGACGGCCT\n'
```

请注意，文件句柄在调用 fh.read() 后已耗尽：

```
>>> fh.read()
''
```

这就是为什么我将内容保存到变量中。要再次读取句柄，我可以使用 seek() 将流位置移回开头：

```
>>> fh.seek(0)
0
>>> fh.read()
'GAGCCTACTAACGGGAT\nCATCGTAATGACGGCCT\n'
```

str.splitlines() 函数会将内容按换行符分割成列表，我可以使用切片表示法来确保只获取列表中的前两个元素：

```
>>> contents.splitlines()[:2]
['GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT']
```

然后将这两个值解包到两个变量中：

```
>>> seq1, seq2 = contents.splitlines()[:2]
>>> seq1, seq2
('GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT')
```

许多问题潜伏着。例如，如果输入文件为空怎么办？在调用 str.splitlines() 之前一切正常，因为它将返回一个空列表：

```
>>> open('./tests/inputs/empty.txt').read().splitlines()
[]
```

Python 使用范围切片，对于不存在的切片范围将返回空列表：

```
>>> open('./tests/inputs/empty.txt').read().splitlines()[:2]
[]
```

但当我尝试将空列表分配给两个变量时，这会引发异常：

```
>>> seq1, seq2 = open('./tests/inputs/empty.txt').read().splitlines()[:2]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: not enough values to unpack (expected 2, got 0)
```

代码在第一个输入文件上运行良好：

```
$ ./hamm.py tests/inputs/1.txt
GAGCCTACTAACGGGAT CATCGTAATGACGGCCT
```

但未捕获的异常在空文件上露出了丑陋的头：

```
$ ./hamm.py tests/inputs/empty.txt
Traceback (most recent call last):
  File "./hamm.py", line 48, in <module>
    main()
  File "./hamm.py", line 37, in main
    seq1, seq2 = args.file.read().splitlines()[:2]
ValueError: not enough values to unpack (expected 2, got 0)
```

虽然你可能理解错误消息，但假设你已将此程序交给一位不懂 Python 的同事。他们会理解如何修复问题吗？从技术上讲，错误消息是明确的——它想要解包两个值但一个也没得到——但对于除了相当中级的 Python 程序员之外的任何人来说，这几乎是难以理解的。

> 注意

这里问题的根源在于我链接了多个操作，这些操作对数据有基本假设，而使用空文件时这些假设被违反了。Python 中没有任何东西强迫人们面对读取操作可能失败、splitlines 可能返回空、列表切片赋值可能失败的事实。所有这些复杂性都落在了程序员的肩上，这就是为什么我必须极其小心。尝试在 Haskell 或 Rust 中进行此类操作以作比较。虽然代码最初可能更难编写，但这些语言迫使你以编程方式处理所有可能的失败情况。

相反，我想确保输入文件恰好包含两行。我将通过将文件的行读入列表并检查列表是否恰好包含两个元素来实现这一点。我将使用 `sys.exit()` 函数生成更有用的错误消息，这意味着我需要添加 `import sys`：

```
def main():
    args = get_args()
```

lines = args.file.read().splitlines() ❶

if len(lines) != 2: ❷
    sys.exit(f'Input file "{args.file.name}" must have two lines')
❸

seq1, seq2 = lines ❹
print(seq1, seq2) ❺

+   ❶ 读取输入文件，并将内容按换行符分割成列表。

❷ 检查是否恰好有两行。

❸ 打印错误信息，并以非零值退出程序。

❹ 解包序列。

❺ 打印序列。

现在观察一下给定一个空文件时的差异。我应该尊重并体谅我的用户，提供*有用的*错误信息，帮助他们自己解决问题。

```
$ ./hamm.py tests/inputs/empty.txt
Input file "tests/inputs/empty.txt" must have two lines.
```

我将挑战你，现在使用费曼算法来创建一个汉明距离的实现：

+   1. 写下问题。
2. 深入思考。
3. 写下解决方案。

花几个小时或几天时间来解决这个问题是完全可以的。不必急于找到解决方案。思考一下，例如，你如何迭代两个字符串的位置并比较字符以找出不相等的那些。如果你想获得一些正确的方向指引，请继续阅读，我将介绍一些将构成第一个解决方案的想法。

## 迭代两个字符串的字符

此时，你已经安全地从文件中读取了两个序列作为输入。现在来找出它们的汉明距离。首先，考虑这两个序列：

```
>>> seq1, seq2 = 'AC', 'ACGT'
```

距离是2，因为你需要向第一个序列添加*GT*，或者从第二个序列中移除*GT*。我建议基准距离是它们长度的差值。请注意，Rosalind挑战假设两个字符串长度相等，但我想利用这个练习来考虑不同长度的字符串。

根据你进行减法的顺序，你可能会得到一个负数：

```
>>> len(seq1) - len(seq2)
-2
```

使用`abs()`函数来获取绝对值：

```
>>> distance = abs(len(seq1) - len(seq2))
>>> distance
2
```

现在我将考虑如何迭代它们共有的字符。我可以使用`min()`函数来找到较短序列的长度：

```
>>> min(len(seq1), len(seq2))
2
```

并将其与`range()`一起使用来获取共有字符的索引：

```
>>> for i in range(min(len(seq1), len(seq2))):
...     print(seq1[i], seq2[i])
...
A A
C C
```

当这两个字符*不*相等时，距离变量应该递增。我相信这应该有足够的信息让你构建一个通过测试套件的解决方案。一旦你有了一个可行的解决方案，探索其他编写算法的方法，并继续使用测试套件检查你的工作。除了通过pytest运行测试外，务必使用`make test`选项来验证你的代码是否也通过了各种代码检查和类型检查测试。

## 解决方案

本节将介绍八种不同的汉明距离计算方法，从需要多行代码的完全手动计算开始，到将多个函数组合在一行中的解决方案结束。

### 解决方案1：迭代并计数

第一个解决方案遵循引言中的建议：

```
def main():
    args = get_args()
    lines = args.file.read().splitlines()

    if len(lines) != 2:
        sys.exit(f'Input file "{args.file.name}" must have two lines.')

    seq1, seq2 = lines
    l1, l2 = len(seq1), len(seq2) ❶
    distance = abs(l1 - l2) ❷

    for i in range(min(l1, l2)): ❸
        if seq1[i] != seq2[i]: ❹
            distance += 1 ❺

    print(distance) ❻
```

+   ❶ 由于我将多次使用长度，因此将它们存储到变量中。
❷ 基准距离是两个长度的差值。
❸ 使用较短的长度来找到共有的索引。
❹ 检查每个位置的字母。
❺ 将距离增加1。
❻ 打印距离。

这个解决方案非常明确，列出了比较两个字符串所有字符所需的每一个单独步骤。接下来的解决方案将开始缩短许多步骤，因此请确保你完全理解我在这里展示的内容。

### 解决方案2：创建单元测试

第一个解决方案让我感到隐约不安，因为计算汉明距离的代码应该放在自己的函数中并进行测试。我将从想象我的函数的输入和输出开始：

```
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    return 0
```

+   1. 该函数将接受两个字符串作为位置参数，并返回一个整数。
2. 开始时，该函数将始终返回0。

> ### 注意
我想强调的是，该函数*不打印*答案，而是*将其作为结果返回*。如果你编写这个函数时用`print()`打印距离，你将无法编写单元测试。你将完全依赖于检查程序是否打印正确答案的集成测试。我尽可能鼓励你编写*纯*函数，这些函数*仅*作用于参数且没有副作用。打印是一种副作用，虽然程序最终确实需要打印答案，但该函数的工作*仅*是在给定两个字符串时返回一个整数。

我已经展示了一些我可以编码的测试用例：

```
def test_hamming() -> None:
    """ Test hamming """

    assert hamming('', '') == 0
    assert hamming('AC', 'ACGT') == 2
    assert hamming('GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT') == 7
```

+   1. 我始终认为对于字符串输入，发送空字符串是良好的实践。
2. 差异仅由长度引起。
3. 来自文档的示例。

我知道这可能看起来有点极端，因为这个函数本质上就是整个程序。我几乎是在复制集成测试，我知道，但我用它来指出编写程序的最佳实践。`hamming()`函数是一个很好的代码单元，它确实应该放在一个函数中并进行测试。在一个更大的程序中，这将是数十到数百个其他函数中的一个，每个函数都应该被封装、记录和测试。

遵循测试驱动原则，在程序上运行pytest以确保测试失败：

```
$ pytest -v hamm.py
============================= test session starts =============================
...

hamm.py::test_hamming FAILED
[100%]

================================= FAILURES ==================================
________________________________ test_hamming ________________________________

def test_hamming() -> None:
    """ Test hamming """

    assert hamming('', '') == 0
>   assert hamming('AC', 'ACGT') == 2
E   assert 0 == 2
E    +0
E    -2

hamm.py:69: AssertionError
============================= short test summary info =============================
FAILED hamm.py::test_hamming - assert 0 == 2
============================== 1 failed in 0.13s ===============================
```

现在从`main()`中复制代码来修复该函数：

```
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
============================= test session starts =============================
...
hamm.py::test_hamming PASSED
[100%]

============================== 1 passed in 0.02s ===============================
```

你可以像这样将其合并到你的`main()`函数中：

```
def main():
    args = get_args()
    lines = args.file.read().splitlines()

    if len(lines) != 2:
        sys.exit(f'Input file "{args.file.name}" must have two lines.')

    seq1, seq2 = lines ❶
    print(hamming(seq1, seq2)) ❷
```

+   ❶ 解包两个序列。
❷ 打印函数的返回值。

这将程序的复杂性隐藏在一个有名称、有文档、经过测试的单元中，缩短了程序的主体部分，并提高了可读性。TDD 万岁。

## 解决方案 3：使用 zip 函数

以下解决方案使用 `zip()` 函数来组合两个序列中的元素。结果是一个包含每个位置字符的元组列表（参见图 6-3）。请注意，`zip()` 是另一个惰性函数，因此我将使用 `list()` 在 REPL 中强制获取值：

```
>>> list(zip('ABC', '123'))
[('A', '1'), ('B', '2'), ('C', '3')]
```

![](img/ad36d6023e719f42771e26fc2ec1679b_230_0.png)

如果我使用 *AC* 和 *ACGT* 序列，你会注意到 `zip()` 会在较短的序列处停止，如图 6-4 所示：

```
>>> list(zip('AC', 'ACGT'))
[('A', 'A'), ('C', 'C')]
```

![](img/ad36d6023e719f42771e26fc2ec1679b_231_0.png)

我可以使用 for 循环来遍历每一对。到目前为止，在我的 for 循环中，我使用单个变量来表示列表中的每个元素，如下所示：

```
>>> for tup in zip('AC', 'ACGT'):
...     print(tup)
...
```

```
('A', 'A')
('C', 'C')
```

Python 允许我将这些元组值解包到单独的变量中：

```
>>> for char1, char2 in zip('AC', 'ACGT'):
...     print(char1, char2)
...
A A
C C
```

zip() 函数省去了第一个实现中的几行代码：

```
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    distance = abs(len(seq1) - len(seq2)) ❶

    for char1, char2 in zip(seq1, seq2): ❷
        if char1 != char2: ❸
            distance += 1 ❹

    return distance
```

- ❶ 从长度的绝对差值开始。
- ❷ 使用 zip() 将两个字符串的字符配对。
- ❸ 检查两个字符是否不相等。
- ❹ 增加距离。

## 解决方案 4：使用 zip_longest 函数

下一个解决方案从 itertools 模块导入 zip_longest() 函数。如图 6-5 所示，此版本的函数在序列耗尽时会插入一个 None 值：

```
>>> from itertools import zip_longest
>>> list(zip_longest('AC', 'ACGT'))
[('A', 'A'), ('C', 'C'), (None, 'G'), (None, 'T')]
```

![](img/ad36d6023e719f42771e26fc2ec1679b_233_0.png)

我不再需要从减去序列的长度开始。相反，我将初始化一个距离变量为 0，然后使用 zip() 创建要比较的碱基元组：

```
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    distance = 0 ❶
    for char1, char2 in zip_longest(seq1, seq2): ❷
        if char1 != char2: ❸
            distance += 1 ❹

    return distance
```

- ❶ 将距离初始化为 0。
- ❷ 按最长序列进行 Zip。
- ❸ 比较字符。
- ❹ 增加计数器。

## 解决方案 5：使用列表推导式

到目前为止的所有解决方案都使用了 for 循环。我希望你开始预期我接下来将向你展示如何将其转换为列表推导式。当目标是创建一个新列表或将值列表归约为某个答案时，使用列表推导式通常更短且更可取。

第一个版本将使用 if 表达式，如果两个字符相同则返回 1，如果不同则返回 0：

```
>>> seq1, seq2, = 'GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT'
>>> [1 if c1 != c2 else 0 for c1, c2 in zip_longest(seq1, seq2)]
[1, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 0, 0, 1, 1, 0]
```

那么，汉明距离就是这些值的总和：

```
>>> sum([1 if c1 != c2 else 0 for c1, c2 in zip_longest(seq1, seq2)])
7
```

表达这个想法的另一种方式是只使用守卫来产生 1：

```
>>> [1 for c1, c2 in zip_longest(seq1, seq2) if c1 != c2]
[1, 1, 1, 1, 1, 1, 1]
>>> sum([1 for c1, c2 in zip_longest(seq1, seq2) if c1 != c2])
7
```

或者使用我在第 5 章中展示的布尔/整数强制转换：

```
>>> sum([c1 != c2 for c1, c2 in zip_longest(seq1, seq2)])
7
```

这些想法中的任何一个都将函数缩减为通过测试的单行代码：

```
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """
    return sum([c1 != c2 for c1, c2 in zip_longest(seq1, seq2)])
```

## 解决方案 6：使用 filter 函数

每当你编写带有守卫的列表推导式时，你都可以使用 filter() 重写相同的想法。语法有点难看，因为 Python 不允许将 zip_longest() 中的元组解包到单独的变量中。也就是说，我*想*这样写：

```
>>> list(filter(lambda char1, char2: char1 != char2, zip_longest(seq1, seq2)))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: <lambda>() missing 1 required positional argument: 'char2'
```

由于这是不可能的，我通常会将 lambda 变量命名为 tup 或 t，以提醒我这是一个元组。我将使用位置元组表示法来比较第 0 个位置的元素和第 1 个位置的元素。filter() 将只产生那些元素不同的元组：

```
>>> seq1, seq2 = 'AC', 'ACGT'
>>> list(filter(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
[(None, 'G'), (None, 'T')]
```

那么汉明距离就是这个列表的长度。请注意，len() 函数不会提示 filter() 产生值：

```
>>> len(filter(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: object of type 'filter' has no len()
```

这是代码必须使用 list() 来强制获取值的情况之一。以下是我如何整合这些想法：

```
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    distance = filter(lambda t: t[0] != t[1], zip_longest(seq1, seq2))
    return len(list((distance)))
```

- 1. 使用 filter() 查找不同字符的元组对。
- 2. 返回结果列表的长度。

## 解决方案 7：使用 map 函数与 zip_longest

此解决方案使用 map() 而不是 filter()，只是为了向你展示无法解包元组的问题同样适用。我想使用 map() 来产生一个布尔值列表，指示字符对是否匹配：

```
>>> seq1, seq2 = 'AC', 'ACGT'
>>> list(map(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
[False, False, True, True]
```

这个 lambda 与用作确定允许哪些元素通过的谓词的 filter() 中的 lambda 相同。这里的代码将元素转换为将 lambda 函数应用于参数的结果。记住 map() 总是返回与它消耗的元素数量相同的元素，但 filter() 可能返回更少或根本没有元素，这可能会有所帮助。

我可以对这些布尔值求和() 以获得不匹配对的数量：

```
>>> seq1, seq2, = 'GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT'
>>> sum(map(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
7
```

以下是使用此想法的函数：

```
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    return sum(map(lambda t: t[0] != t[1], zip_longest(seq1, seq2)))
```

尽管这些函数已经从 10 行或更多行代码缩减为单行代码，但将其作为一个具有描述性名称和测试的函数仍然有意义。最终，你将开始创建可重用的代码模块，以便在你的项目之间共享。

## 解决方案 8：使用 starmap 和 operator.ne 函数

我承认我展示最后几个解决方案只是为了引出这最后一个解决方案。让我首先展示如何将 lambda 赋值给变量：

```
>>> not_same = lambda t: t[0] != t[1]
```

这不是推荐的语法，pylint 肯定会因此让你的代码失败，并建议使用 def 代替：

```
def not_same(t):
    return t[0] != t[1]
```

两者都将创建一个名为 not_same() 的函数，该函数接受一个元组并返回两个元素是否相同：

```
>>> not_same(('A', 'A'))
False
>>> not_same(('A', 'T'))
True
```

然而，如果我编写函数来接受两个位置参数，就会出现我之前看到的相同错误：

```
>>> not_same = lambda a, b: a != b
>>> list(map(not_same, zip_longest(seq1, seq2)))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: <lambda>() missing 1 required positional argument: 'b'
```

我需要的是一个 map() 的版本，它可以通过向元组添加 *（星号、星号或 splat）来展开传入的元组（正如我在第 1 章中首次展示的那样），将其扩展为其元素，这正是函数 itertools.starmap() 所做的：

```
>>> from itertools import zip_longest, starmap
>>> seq1, seq2 = 'AC', 'ACGT'
>>> list(starmap(not_same, zip_longest(seq1, seq2)))
[False, False, True, True]
```

但是，等等，还有更多！我甚至不需要编写自己的 not_same() 函数，因为我已经有 operator.ne()（不等于），我通常使用 != 运算符编写：

## 进一步探索

-   在不查看`zip_longest()`源代码的情况下，编写你自己的版本。务必从编写测试开始，然后编写满足测试的函数。
-   扩展你的程序以处理两个以上的输入序列。首先创建一个新的输入文件并添加一个序列。让你的程序打印每对序列之间的汉明距离。这意味着程序将打印*n*选*k*个数字，即*n*! / *k*!(*n* - *k*)!。对于三个序列，你的程序将打印3!/(2!(3-2)!) = 6/2 = 3个距离对。
-   尝试编写一个序列比对算法，该算法将显示，例如，序列*AAACCCGGGTTT*和*AACCCGGGTTTA*之间只有一个差异。

## 复习

为了找到汉明距离而深入探索这个兔子洞确实相当深入，但它突出了关于Python函数的许多有趣之处：

-   内置的`zip()`函数会将两个或多个列表组合成一个元组列表，将相同位置的元素分组。它会在最短的序列处停止，因此如果你想处理到最长的序列，请使用`itertools.zip_longest()`函数。
-   带有条件判断的列表推导式只会生成对条件判断返回真值的元素。这个条件判断谓词与`filter()`函数中的`lambda`具有相同的目的。
-   `map()`和`filter()`都将一个函数应用于某个可迭代的值。`map()`将返回一个由函数转换后的新序列，而`filter()`只会返回那些在应用函数时返回真值的元素。
-   传递给`map()`和`filter()`的函数可以是通过`lambda`创建的匿名函数，也可以是现有的函数。
-   `operator`模块包含许多函数，如`ne()`（不等于），可以与`map()`和`filter()`一起使用。
-   `functools.starmap()`函数的工作方式与`map()`类似，但它会将传入的函数值展开成一个值列表。

# 第7章 将RNA翻译成蛋白质：更多函数式编程

根据分子生物学的中心法则，*DNA制造RNA，RNA制造蛋白质*。你已经处理了将DNA转录为RNA，现在是时候将RNA翻译成蛋白质序列了。正如[the Rosalind page](https://rosalind.info/problems/prot/)上所描述的，我需要编写一个程序，接受一个RNA字符串并产生一个氨基酸序列。我将展示几种使用列表、for循环、列表推导式、字典和高阶函数的解决方案，但我承认最后会使用一个Biopython函数。尽管如此，这仍然会非常有趣。

我主要将专注于如何编写、测试和组合小函数来创建解决方案。你将学到：

-   如何使用字符串切片从序列中提取密码子/k-mer
-   如何使用字典作为查找表
-   如何将for循环转换为列表推导式和map()表达式
-   如何使用takewhile()和partial()函数
-   如何使用Bio.Seq模块将RNA翻译成蛋白质

## 开始

你需要在`07_prot`目录中进行此练习。我建议你首先将第一个解决方案复制到`prot.py`并查看用法：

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

该程序需要*RNA*作为单个位置参数。我将使用Roselind页面上的示例字符串：

```
$ ./prot.py AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA
MAMAPRTEINSTRING
```

我建议你运行`make test`以确保程序正常工作。当你对程序的工作原理有了相当的了解后，从头开始：

```
$ new.py -fp 'Translate RNA to proteins' prot.py
Done, see new script "prot.py".
```

修改你的参数，直到程序产生正确的用法，然后修改你的`main()`以打印传入的RNA字符串：

```python
def main() -> None:
    args = get_args()
    print(args.rna)
```

验证它是否有效：

```
$ ./prot.py AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA
AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA
```

运行pytest看看你的表现如何。像往常一样，前两个测试应该没问题，你应该会在第三个测试中失败，因为输出应该是蛋白质翻译。如果你认为你能解决这个问题，请继续你自己的解决方案。遇到困难是完全正常的。不着急，如果需要的话可以花几天时间。务必在专注编码时间之外，安排午睡和散步（发散思考时间）。如果你需要一些帮助，请继续阅读。

## K-mer和密码子

到目前为止，你已经看到了许多迭代字符串字符的例子，比如DNA的碱基。在这里，我需要将RNA的碱基分组为三个一组，以读取与表7-1所示翻译相匹配的密码子：

表7-1。RNA密码子表描述了RNA的3-mer如何编码22种氨基酸。

| AAA K | AAC N | AAG K | AAU N | ACA T |
|-------|-------|-------|-------|-------|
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

给定某个RNA字符串：

```python
>>> rna = 'AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA'
```

我想读取前3个碱基*AUG*。如图7-1所示，我可以使用字符串切片手动获取索引0到3的字符（记住上界不包含在内）：

```python
>>> rna[0:3]
'AUG'
```

下一个密码子可以通过将起始和停止位置加3来找到：

```python
>>> rna[3:6]
'GCC'
```

你能看出规律吗？对于第一个数字，我需要从0开始并加3。对于第二个数字，我需要将第一个数字加3（见图7-2）。

我可以使用range()函数处理第一部分，该函数可以接受1、2或3个参数。如果只给一个参数，它将生成从0到（但不包括）给定值的所有数字。注意这是一个惰性函数，我将用list()来强制求值：

## 翻译密码子

既然你已经知道如何从RNA中提取密码子，接下来我们考虑如何将密码子翻译成蛋白质。Rosalind页面提供了以下翻译表：

| 密码子 | 氨基酸 | 密码子 | 氨基酸 | 密码子 | 氨基酸 | 密码子 | 氨基酸 |
|---|---|---|---|---|---|---|---|
| UUU | F | CUU | L | AUU | I | GUU | V |
| UUC | F | CUC | L | AUC | I | GUC | V |
| UUA | L | CUA | L | AUA | I | GUA | V |
| UUG | L | CUG | L | AUG | M | GUG | V |
| UCU | S | CCU | P | ACU | T | GCU | A |
| UCC | S | CCC | P | ACC | T | GCC | A |
| UCA | S | CCA | P | ACA | T | GCA | A |
| UCG | S | CCG | P | ACG | T | GCG | A |
| UAU | Y | CAU | H | AAU | N | GAU | D |
| UAC | Y | CAC | H | AAC | N | GAC | D |
| UAA | Stop | CAA | Q | AAA | K | GAA | E |
| UAG | Stop | CAG | Q | AAG | K | GAG | E |
| UGU | C | CGU | R | AGU | S | GGU | G |
| UGC | C | CGC | R | AGC | S | GGC | G |
| UGA | Stop | CGA | R | AGA | R | GGA | G |
| UGG | W | CGG | R | AGG | R | GGG | G |

使用字典来查找像 *AUG* 这样的字符串，找到它翻译成蛋白质 *M*，是一种自然的数据结构。我将把这个数据整合到你的程序中留给你完成。值得一提的是，我在字典中将 *Stop* 改为 *，以表示终止密码子。我将我的字典命名为 codon_to_aa，我可以这样使用它：

```
>>> rna = 'AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA'
>>> aa = []
>>> for codon in [rna[n:n + 3] for n in range(0, len(rna), 3)]:
...     aa.append(codon_to_aa[codon])
...
>>> aa
['M', 'A', 'M', 'A', 'P', 'R', 'T', 'E', 'I', 'N', 'S', 'T', 'R', 'I', 'N', 'G', '*']
```

* 密码子表示翻译应该结束的位置，不应包含在输出中。你的算法应该考虑到终止密码子可能在RNA字符串结束之前出现，并应相应地停止。这应该足以给你足够的提示来创建一个通过测试的解决方案。请务必运行 pytest 和 make test，以确保你的程序在逻辑和风格上都是正确的。

## 解决方案

在本节中，我将展示五种将RNA翻译成蛋白质的变体，从完全手动的解决方案开始，我在其中用字典编码了RNA密码子表，然后过渡到使用Biopython中函数的单行代码。

### 解决方案1：使用for循环

这是我第一个解决方案的全部内容，它使用for循环遍历密码子，通过字典进行翻译：

```
#!/usr/bin/env python3
""" 将RNA翻译成蛋白质 """

import argparse
from typing import NamedTuple

class Args(NamedTuple):
    """ 命令行参数 """
    rna: str

# -------------------------------------------------
def get_args() -> Args:
    """获取命令行参数"""

    parser = argparse.ArgumentParser(
        description='将RNA翻译成蛋白质',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('rna', type=str, metavar='RNA', help='RNA序列')

    args = parser.parse_args()

    return Args(args.rna)

# -------------------------------------------------
def main() -> None:
    """在这里制造爵士乐噪音"""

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

    # 方法1：for循环
    k = 3
    protein = ''
    for codon in [rna[i:i + k] for i in range(0, len(rna), k)]:
        aa = codon_to_aa.get(codon, '-')
        if aa == '*':
            break
        protein += aa

    print(protein)

if __name__ == '__main__':
    main()
```

1.  复制传入的RNA，强制转换为大写。
2.  使用字典创建密码子/氨基酸查找表。
3.  确定用于查找k-mer的k值大小。
4.  将蛋白质序列初始化为空字符串。
5.  遍历RNA的密码子。
6.  查找该密码子对应的氨基酸。
7.  检查这是否是终止密码子。
8.  跳出for循环。
9.  将氨基酸附加到蛋白质序列。
10. 打印蛋白质序列。

### 解决方案2：添加单元测试

第一个解决方案工作得相当好，而且对于这样一个简短的程序来说，组织得也不错。问题在于，简短的程序通常会变成长程序。函数变得越来越长是很常见的，所以我想展示如何将main()中的代码分解成几个带有测试的小函数。一般来说，我喜欢看到一个函数最多不超过50行。至于函数可以有多短，我不反对只有一行代码。

我的第一个直觉是提取查找密码子的代码，并将其制成一个带有单元测试的函数。我可以先定义一个函数的占位符，其类型签名有助于我思考函数接受什么参数以及将返回什么结果：

```
def codons(seq: str, k: int) -> List[str]:
    """ 从序列中提取大小为k的密码子 """

    return []
```

1.  该函数将接受一个序列字符串和一个 *k* 整数值，并返回一个字符串列表。
2.  目前，只返回一个空列表。

接下来，我定义一个 test_codons() 函数来想象它可能如何工作。每当我有一个字符串作为函数参数时，我都会尝试传递空字符串。每当我有一个整数作为函数参数时，我都会尝试传递0。然后我尝试其他可能的值，并想象函数应该做什么：

```
def test_codons() -> None:
    """ 测试密码子 """

    assert codons('', 0) == []
```

assert codons('', 1) == []
assert codons('A', 1) == ['A']
assert codons('A', 2) == ['A']
assert codons('ABC', 3) == ['ABC']
assert codons('ABCDE', 3) == ['ABC', 'DE']
assert codons('ABCDEF', 3) == ['ABC', 'DEF']

现在来编写满足这些测试的函数。如果我将相关代码从 `main()` 移动到 `codons()` 函数中，会得到这个：

```python
def codons(seq: str, k: int) -> List[str]:
    """ Extract k-sized codons from a sequence """

    ret = []
    for codon in [seq[i:i + k] for i in range(0, len(seq), k)]:
        ret.append(codon)

    return ret
```

当我尝试对这个程序运行 `pytest` 时，得到了以下错误：

```
def codons(seq: str, k: int) -> List[str]:
    """ Extract k-sized codons from a sequence """

    ret = []
>   for codon in [seq[i:i + k] for i in range(0, len(seq), k)]:
E   ValueError: range() arg 3 must not be zero

solution2_unit.py:119: ValueError
```

1. 当 `k` 为 0 时，`range()` 函数会引发异常。
2. 在错误信息中，`arg 3` 指的是 `k`。

我的函数在第一个使用空字符串和 0 作为值的测试中失败了。问题在于，当 `k` 为 0 时，`range()` 函数会报错（`arg 3 must not be zero`）。虽然可以在函数签名中使用 `k: int` 来表明这个值应该是一个整数，但要说明它必须是一个*正整数*就不那么容易了。我该如何修复这个问题呢？我实际上可以在函数内部使用一个 `assert` 语句：

```python
def codons(seq: str, k: int) -> List[str]:
    """ Extract k-sized codons from a sequence """

    assert k > 0 ❶

    ret = []
    for codon in [seq[i:i + k] for i in range(0, len(seq), k)]:
        ret.append(codon)

    return ret
```

❶ 如果条件不满足，`assert` 语句将引发异常。

这种修复方法的问题在于，我现在在程序中引入了异常处理。如果你对此运行 `pytest`，你会看到它仍然无法通过测试。我需要更改测试以表明，当 *k* 为 0 时，函数*应该引发异常*。我还必须更改任何调用此函数的代码，以接受该函数可能引发异常的可能性。

在我看来，异常会带来不必要的复杂性。我可能会选择在程序深处发现阻止进一步执行的运行时条件时引发异常。我更倾向于*不捕获*异常，而是让程序崩溃。

你可能会想“好吧，我只要确保永远不传递非正值就行了”，但你不能依赖自己记住这一点。你本质上就像那个说“那就别那么做”的医生（第5章）。*相信自己不会犯错并不是一个解决方案*。将如何处理意外或无效参数的方法编码进去要明智得多。我认为这里最简单的解决方案是，如果 *k* 不是正数，则返回空列表：

```python
def codons(seq: str, k: int) -> List[str]:
    """ Extract k-sized codons from a sequence """

    if k < 1:
        return []

    ret = []
    for codon in [seq[i:i + k] for i in range(0, len(seq), k)]:
        ret.append(codon)

    return ret
```

由于 `for` 循环用于构建返回列表，从风格上讲，使用列表推导式会更好。我还可以使用 `if` 表达式来检查 `k` 的值，将代码压缩为一行：

```python
def codons(seq: str, k: int) -> List[str]:
    """ Extract k-sized codons from a sequence """

    return [] if k < 1 else [seq[i:i + k] for i in range(0, len(seq), k)]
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
    for codon in codons(rna, 3): ❶
        aa = codon_to_aa.get(codon, '-')
        if aa == '*':
            break
        protein += aa

    print(protein)
```

❶ 密码子查找的复杂性被隐藏在一个函数中。

此外，这个函数（及其测试）现在更容易集成到另一个程序中。最简单的情况是复制和粘贴这些行，但更好的解决方案是共享该函数。让我用 REPL 演示一下。如果你的 `prot.py` 程序中有 `codons()` 函数，那么导入该函数：

```python
>>> from prot import codons
```

现在你可以执行 `codons()` 函数：

```python
>>> codons('AAACCCGGGTTT', 3)
['AAA', 'CCC', 'GGG', 'TTT']
```

或者你可以导入整个 `prot` 模块并像这样调用函数：

```python
>>> import prot
>>> prot.codons('AAACCCGGGTTT', 3)
['AAA', 'CCC', 'GGG', 'TTT']
```

Python *程序* 也是可重用代码的*模块*。有时你执行一个源代码文件，它就变成了一个程序，但在 Python 中，程序和模块之间并没有太大的区别。这就是所有程序末尾这对语句的含义：

```python
if __name__ == '__main__':
    main()
```

1. 当一个 Python 程序作为程序被*执行*时，`__name__` 的值是 `"__main__"`。
2. 调用 `main()` 函数来启动程序。

> **注意**

当一个 Python 模块被另一段代码*导入*时，`__name__` 是模块的名称，例如，在 `prot.py` 的情况下是 `prot`。如果你只是在程序末尾调用 `main()` 而不检查 `__name__`，那么每当你的模块被导入时，它都会被执行，这并不好。

随着你编写越来越多的 Python 代码，你可能会发现自己在反复解决一些相同的问题。通过编写跨项目共享的函数来共享通用解决方案，而不是复制粘贴代码片段，会好得多。Python 使得将可重用函数放入模块并将其导入其他程序变得相当容易。

## 解决方案 3：另一个函数和列表推导式

`codons()` 函数整洁且有用，使 `main()` 函数更易于理解；然而，`main()` 中剩余的所有代码都与翻译蛋白质有关。我想将其隐藏在一个 `translate()` 函数中，以下是我想要使用的测试：

```python
def test_translate() -> None:
    """ Test translate """

    assert translate('') == '' ❶
    assert translate('AUG') == 'M' ❷
    assert translate('AUGCCGUAAUCU') == 'MP' ❸
    assert translate('AUGGCCAUGGCGCCCAGAACUGAGAU'
                     'CAAUAGUACCCGUAUUAACGGGUGA') ==
           'MAMAPRTEINSTRING' ❺
```

1. 我通常用空字符串测试字符串参数。
2. 测试单个氨基酸。
3. 测试在序列末尾之前使用终止密码子。
4. 注意相邻的字符串字面量被连接成一个字符串。这是在源代码中拆分长行的有用方法。
5. 使用 Rosalind 的示例进行测试。

我将 `main()` 中的所有代码移动到这里，将 `for` 循环更改为列表推导式，并使用列表切片在终止密码子处截断蛋白质：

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
```

## 解决方案 4：使用 map、partial 和 takewhile 函数的函数式编程

对于下一个解决方案，我想重点介绍如何使用三个高阶函数 `map()`、`partial()` 和 `takewhile()` 来重写部分逻辑。图 7-5 展示了如何将列表推导式重写为 `map()`。

我可以使用 map() 来获取氨基酸序列：

```
>>> aa = list(map(lambda codon: codon_to_aa.get(codon, '-'),
    codons(rna, 3)))
>>> aa
['M', 'P', '*', 'S']
```

查找终止密码子并切片列表的代码可以使用 `itertools.takewhile()` 函数重写：

```
>>> from itertools import takewhile
```

顾名思义，这个函数会在谓词条件满足时从序列中获取元素。一旦谓词条件失败，函数就停止接受值。这里的条件是残基不是 *（终止密码子）：

```
>>> list(takewhile(lambda residue: residue != '*', aa))
['M', 'P']
```

如果你喜欢使用这类高阶函数，可以更进一步，使用我在第 4 章展示的 `functools.partial()` 函数。同样，我想对 `operator.ne()`（不等于）函数进行部分应用：

```
>>> from functools import partial
>>> import operator
>>> not_stop = partial(operator.ne, '*')
```

记住，`not_stop()` 是一个函数，它需要再接收一个字符串值才能返回结果：

```
>>> not_stop('F')
True
>>> not_stop('*')
False
```

我可以这样使用它：

```
>>> list(takewhile(not_stop, aa))
['M', 'P']
```

以下是我使用这些思想编写 `translate()` 函数的方式：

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

    aa = map(lambda codon: codon_to_aa.get(codon, '-'), codons(rna, 3))
    return ''.join(takewhile(partial(operator.ne, '*'), aa))
```

## 解决方案 5：使用 Bio.Seq

如前所述，最后一个解决方案使用 Biopython。在第 3 章，我使用了 `Bio.Seq.reverse_complement()` 函数，这里我可以使用 `Bio.Seq.translate()`。首先，导入 `Bio.Seq` 类：

```
>>> from Bio import Seq
```

然后调用翻译函数：

```
>>> rna = 'AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA'
>>> Seq.translate(rna)
'MAMAPRTEINSTRING*'
```

与我的字典一样，终止密码子用 * 表示。请注意，该函数默认不会在终止密码子处停止翻译：

```
>>> Seq.translate('AUGCCGUA AUCU')
'MP*S'
```

如果你在 REPL 中阅读 `help(Seq.translate)`，你会发现 `to_stop` 选项可以解决这个问题：

```
>>> Seq.translate('AUGCCGUA AUCU', to_stop=True)
'MP'
```

以下是我将所有内容整合在一起的方式：

```
def main() -> None:
    args = get_args()
    print(Seq.translate(args.rna, to_stop=True))
```

这是我推荐的解决方案，同样因为它依赖于广泛使用的 Biopython 模块。虽然手动编写解决方案很有趣且富有启发性，但使用由专业开发团队编写和测试过的现有代码是更好的实践。

## 进一步探索

- 添加一个 `--frame-shift` 参数，默认值为 0，允许值为 0-2（包含）。使用移码从 RNA 的另一个位置开始读取。

## 复习

本章的重点实际上是关于如何单独编写、测试和组合*函数*来解决手头的问题。我编写了函数来在序列中查找密码子并翻译 RNA。然后我展示了如何使用高阶函数来组合各种函数，最后，我使用了一个现成的函数来编写整个程序的主体。

- K-mer 是序列中所有长度为 *k* 的子序列。
- 密码子是不重叠的 3-mer。
- 字典作为查找表很有用，例如将密码子翻译为氨基酸。
- for 循环、列表推导式和 `map()` 都是将一个序列转换为另一个序列的方法。
- `takewhile()` 函数类似于 `filter()` 函数，它基于谓词或值的测试从序列中接受值。
- `partial()` 函数允许对函数的参数进行部分应用。
- `Bio.Seq.translate()` 函数会将 RNA 序列翻译成蛋白质序列。

# 第 8 章。在 DNA 中查找基序：探索序列相似性

在 [这个 Rosalind 挑战](https://www.rosalind.info/problems/subs/) 中，我将搜索一个序列可能出现在另一个序列中的任何位置。共享的子序列可能代表保守元素，如标记、基因或调控序列。两个生物体之间的保守序列可能暗示一些遗传或趋同的特征。我将探索如何使用 Python 中的 `str`（字符串）类编写解决方案，并将字符串与列表进行比较。然后，我将探索如何使用高阶函数来表达这些思想，并继续我在第 7 章开始的关于 k-mer 的讨论。最后，我将展示正则表达式如何查找模式，并指出查找重叠匹配的问题。

在本章中，我将演示：

- 如何使用 `str.find()`、`str.index()` 和字符串切片
- 如何使用集合创建元素的唯一集合
- 如何组合高阶函数
- 如何使用 k-mer 查找子序列
- 如何使用正则表达式查找可能重叠的序列

## 开始

本章的代码和测试位于 `08_subs`。我建议你首先将第一个解决方案复制到程序 `subs.py` 中，并请求帮助：

## 查找子序列

程序应报告子序列在序列中出现的起始位置。如图 8-1 所示，子序列 *ATAT* 在序列 *GATATATGCATATACTT* 中的位置 2、4 和 10 处被找到：

```
$ ./subs.py GATATATGCATATACTT ATAT
2 4 10
```

运行测试以了解所有预期要求，然后从头开始编写你的程序：

```
$ new.py -fp 'Find subsequences' subs.py
Done, see new script "subs.py".
```

修改参数，使你的程序能打印正确的用法说明，然后修改你的 `main()` 函数以打印序列和子序列：

```python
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

现在你有了一个应该能通过前两个测试的程序。如果你认为可以自己完成，请继续；否则，我将展示一种在另一个字符串中查找字符串位置的方法。

## 查找子序列

我将从定义以下序列和子序列开始：

```python
>>> seq = 'GATATATGCATATACTT'
>>> subseq = 'ATAT'
```

我可以使用 `in` 来查找一个序列是否是另一个序列的子集。这也适用于列表、集合中的成员或字典中的键：

```python
>>> subseq in seq
True
```

这是个好信息，但它没有告诉我字符串可以在哪里找到。幸运的是，有 `str.find()` 函数，它指出 `subseq` 可以从索引 1（实际上是第 2 个字符）开始找到：

```python
>>> seq.find(subseq)
1
```

根据 Rosalind 的描述，我知道答案应该是 2、4 和 10。我刚刚找到了 2，那么如何找到下一个呢？我不能再次调用同一个函数，因为我会得到相同的答案。我需要更深入地查看序列。也许 `help(str.find)` 能派上用场？

```python
>>> help(str.find)
find(...)
    S.find(sub[, start[, end]]) -> int

    Return the lowest index in S where substring sub is found,
    such that sub is contained within S[start:end]. Optional
    arguments start and end are interpreted as in slice notation.

    Return -1 on failure.
```

看来我可以指定一个 *start* 位置。我将使用比第一个子序列被找到的位置（是 1，所以从 2 开始）大 1 的位置：

```python
>>> seq.find(subseq, 2)
3
```

太好了。这是下一个答案——嗯，4 是下一个答案，但你明白我的意思。我将再次尝试，这次从 4 开始：

```python
>>> seq.find(subseq, 4)
9
```

这是我预期的最后一个值。如果我尝试使用起始位置 10 会怎样？如文档所示，这将返回 -1 以表示子序列无法找到：

```python
>>> seq.find(subseq, 10)
-1
```

你能想到一种方法来遍历序列，记住子序列最后被找到的位置，直到它无法被找到吗？

另一种选择是使用 `str.index()`，但仅当子序列存在时：

```python
>>> if subseq in seq:
...     seq.index(subseq)
...
1
```

要找到下一个出现的位置，你可以使用最后已知的位置对序列进行切片。你必须将这个位置加到起始位置，但你本质上是在做同样的操作：进一步深入序列以查找子序列是否存在以及在哪里：

```python
>>> if subseq in seq[2:]:
...     seq.index(subseq[2:])
...
1
```

如果你阅读 `help(str.index)`，你会看到，与 `str.find()` 类似，该函数接受第二个可选的 *start* 位置作为开始查找的索引：

```python
>>> if subseq in seq[2:]:
...     seq.index(subseq, 2)
...
3
```

另一种方法是使用 k-mer。如果子序列存在于序列中，那么根据定义，它是一个 k-mer，其中 *k* 是子序列的长度。尝试从序列中提取所有的 k-mer 并将它们与子序列进行比较。

最后，由于我正在寻找文本模式，我可以使用正则表达式。在第 5 章中，我展示了 `re.findall()` 函数来查找 DNA 中所有的 G 和 C。我可以类似地使用此方法来查找序列中的所有子序列：

```python
>>> import re
>>> re.findall(subseq, seq)
['ATAT', 'ATAT']
```

这似乎有几个问题。第一，它只返回了两个子序列，而我知道有三个。另一个问题是这没有提供关于匹配项 *在哪里* 被找到的信息。别担心，`re.finditer()` 函数解决了第二个问题：

```python
>>> list(re.finditer(subseq, seq))
[<re.Match object; span=(1, 5), match='ATAT'>,
 <re.Match object; span=(9, 13), match='ATAT'>]
```

现在很明显，它找到了第一个和最后一个子序列。为什么它没有找到第二个实例？事实证明，正则表达式不太擅长处理重叠模式，但对搜索模式进行一些修改可以解决这个问题。我将把它留给你和一些网络搜索，看看你是否能想出一个解决方案。

我提出了四种不同的方法来解决这个问题。看看你是否能用每种方法编写解决方案。重点是探索 Python 的各个角落，存储那些可能在未来编写的某个程序中起到决定性作用的有趣片段和技巧。花几个小时或几天时间来解决这个问题是值得的。坚持下去，直到你得到通过 `pytest` 和 `make test` 的解决方案。

## 解决方案

所有解决方案都将共享相同的开头，所以我将在此处展示：

```python
#!/usr/bin/env python3
""" Find subsequences """

import argparse
from typing import NamedTuple

class Args(NamedTuple):
    """ Command-line arguments """
    seq: str
    subseq: str

# --------------------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Find subsequences',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('seq', metavar='seq', help='Sequence')

    parser.add_argument('subseq', metavar='subseq', help='Subsequence')

    args = parser.parse_args()

    return Args(args.seq, args.subseq)
```

1. `Args` 将有两个字段用于 `seq` 和 `subseq`。
2. 该函数返回一个 `Args` 对象。
3. 使用 `Args` 打包并返回参数。

### 解决方案 1：使用 str.find 方法

这是我使用 `str.find()` 方法的第一个解决方案：

```python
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

1. 将 *last* 位置初始化为 0，即序列的起始位置。
2. 初始化一个列表来保存子序列被找到的所有位置。
3. 使用 `while` 创建一个无限循环。
4. 使用 `str.find()` 从最后已知的位置开始查找子序列。
5. 检查返回值是否为 -1，表示未找到子序列。
6. 跳出循环。
7. 将比索引大 1 的值附加到已找到位置的列表中。
8. 用比找到的索引大 1 的值更新最后已知的位置。
9. 使用 `*` 打印找到的位置，将列表展开为元素。该函数将使用空格分隔多个值。

这个解决方案的关键是跟踪子序列最后被找到的 *last* 位置。我将其初始化为 0：

```python
>>> last = 0
```

我将其与 `str.find()` 一起使用，从最后已知的位置开始查找子序列：

```python
>>> seq = 'GATATATGCATATACTT'
>>> subseq = 'ATAT'
>>> pos = seq.find(subseq, last)
>>> pos
1
```

当函数返回一个大于 0 的值时，我将最后位置更新为大 1，以便从下一个字符开始搜索：

```python
>>> last = pos + 1
>>> pos = seq.find(subseq, last)
>>> pos
3
```

再次调用该函数找到最后一个实例：

```python
>>> last = pos + 1
>>> pos = seq.find(subseq, last)
>>> pos
9
```

最后，该函数返回 -1，表示无法再找到该模式：

```python
>>> last = pos + 1
>>> pos = seq.find(subseq, last)
>>> pos
-1
```

对于有 C 编程语言背景的人来说，这个解决方案会立即被理解。这是一种非常 *命令式* 的方法，包含大量用于更新算法状态的详细逻辑。*状态* 是指我们程序中的数据如何随时间变化。例如，正确更新和使用最后已知的位置是关键。

## 解决方案二：使用 str.index 方法

下一个解决方案是前一种方法的变体，它使用最后已知的位置来切片序列：

```python
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq ❶
    found = []
    last = 0
    while subseq in seq[last:]: ❷
        last = seq.index(subseq, last) + 1 ❸
        found.append(last) ❹

    print(' '.join(map(str, found))) ❺
```

- ❶ 解包序列和子序列。
- ❷ 询问子序列是否出现在从最后找到的位置开始的序列切片中。只要此条件为真，while 循环就会执行。
- ❸ 使用 `str.index()` 获取子序列的起始位置。通过将子序列索引加 1 来更新 `last` 变量，以创建下一个起始位置。
- ❹ 将此位置追加到已找到位置的列表中。
- ❺ 使用 `map()` 将所有找到的整数位置强制转换为字符串，然后用空格连接它们进行打印。

这里，我再次依赖于跟踪子序列最后被找到的位置。我从 0 或字符串的开头开始：

```python
>>> last = 0
>>> if subseq in seq[last:]:
...     last = seq.index(subseq, last) + 1
...
>>> last
2
```

第一个解决方案中的 `while True` 循环是启动无限循环的常用方式。在这里，while 循环仅在子序列在序列切片中被找到时执行，这意味着算法不需要决定何时跳出循环：

```python
>>> last = 0
>>> found = []
>>> while subseq in seq[last:]:
...     last = seq.index(subseq, last) + 1
...     found.append(last)
...
>>> found
[2, 4, 10]
```

在这种情况下，找到的位置是一个整数值列表。在第一个解决方案中，我使用了 `*found` 来展开列表，并依赖 `print()` 将值强制转换为字符串并用空格连接它们。如果我尝试使用 `str.join()` 从 `found` 创建一个新字符串，我会遇到问题。`str.join()` 函数将许多字符串连接成一个字符串，因此当你给它非字符串值时会引发异常：

```python
>>> ' '.join(found)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: sequence item 0: expected str instance, int found
```

我可以使用列表推导式，使用 `str()` 函数将每个数字 `n` 转换为字符串：

```python
>>> ' '.join([str(n) for n in found])
'2 4 10'
```

这也可以使用 `map()` 来编写：

```python
>>> ' '.join(map(lambda n: str(n), found))
'2 4 10'
```

我可以完全省略 `lambda`，因为 `str()` 函数期望一个参数，而 `map()` 会自然地将 `found` 中的每个值作为参数提供给 `str()`。这是我将整数列表转换为字符串列表的首选方式：

```python
>>> ' '.join(map(str, found))
'2 4 10'
```

## 解决方案三：纯函数式方法

下一个解决方案结合了许多前面的想法，使用纯函数式方法。首先，考虑前两个解决方案中用于将非负值追加到 `found` 列表的 `while` 循环。这听起来像是列表推导式可以做的事情吗？要迭代的值范围包括从 0 到序列末尾减去子序列长度的所有位置：

```python
>>> r = range(len(seq) - len(subseq))
>>> list(r)
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
```

列表推导式可以将这些值与 `str.find()` 一起使用，从这些位置开始在序列中搜索子序列：

```python
>>> [seq.find(subseq, n) for n in r]
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9, -1, -1, -1]
```

我只想要非负值，而 `filter()` 可以移除这些值：

```python
>>> list(filter(lambda n: n >= 0, [seq.find(subseq, n) for n in r]))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

这也可以这样写：

```python
>>> list(filter(lambda n: 0 <= n, [seq.find(subseq, n) for n in r]))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

我向你展示这个是因为我想使用 `partial()` 和 `operator.le()`（小于或等于）函数，因为我并不真正喜欢 lambda 表达式：

```python
>>> from functools import partial
>>> import operator
>>> ok = partial(operator.le, 0)
>>> list(filter(ok, [seq.find(subseq, n) for n in r]))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

我想将列表推导式更改为 `map()`：

```python
>>> list(filter(ok, map(lambda n: seq.find(subseq, n), r)))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

但同样，我想通过使用 `partial()` 来摆脱 lambda：

```python
>>> find = partial(seq.find, subseq)
>>> list(filter(ok, map(find, r)))
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9]
```

我可以使用 `set()` 来获取一个唯一的列表：

```python
>>> set(filter(ok, map(find, r)))
{1, 3, 9}
```

这些几乎是正确的值，但它们是*索引*位置，从零开始。我需要将值加 1，所以我可以创建一个加 1 的函数，并使用 `map()` 应用它：

```python
>>> add1 = partial(operator.add, 1)
>>> list(map(add1, set(filter(ok, map(find, r)))))
[2, 4, 10]
```

在这些有限的示例中，结果是正确排序的；然而，永远不能依赖于集合中值的顺序。我必须使用 `sorted()` 函数来确保它们按数值正确排序：

```python
>>> sorted(map(add1, set(filter(ok, map(find, r)))))
[2, 4, 10]
```

最后，我需要 `print()` 这些仍然作为整数列表存在的值：

```python
>>> print(sorted(map(add1, set(filter(ok, map(find, r))))))
[2, 4, 10]
```

这几乎正确。与第一个解决方案一样，我需要展开结果以让 `print()` 看到各个元素：

```python
>>> print(*sorted(map(add1, set(filter(ok, map(find, r))))))
2 4 10
```

这有很多右括号。这段代码开始看起来有点像 Lisp。如果你结合所有这些想法，你会得到与命令式解决方案相同的答案，但现在仅通过组合函数：

```python
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq ❶
    r = list(range(len(seq) - len(subseq))) ❷
    ok = partial(operator.le, 0) ❸
    find = partial(seq.find, subseq) ❹
    add1 = partial(operator.add, 1) ❺
    print(*sorted(map(add1, set(filter(ok, map(find, r)))))) ❻
```

- ❶ 解包序列和子序列。
- ❷ 生成一个数字范围，直到序列长度减去子序列长度。
- ❸ 创建一个部分 `ok()` 函数，如果给定数字大于或等于 0，则返回 True。
- ❹ 创建一个部分 `find()` 函数，当提供起始参数时，将在序列中查找子序列。
- ❺ 创建一个部分 `add1()` 函数，该函数将返回比参数大 1 的值。
- ❻ 将范围中的所有数字应用于 `find()` 函数，过滤掉负值，使结果唯一，将值加 1，并在打印前对数字进行排序。

这个解决方案只使用*纯*函数，对于具有 Haskell 编程语言背景的人来说相当容易理解。如果它对你来说似乎是一团混乱，我鼓励你在 REPL 中花一些时间处理每个部分，直到你理解所有这些函数如何完美地结合在一起。

## 解决方案四：使用 k-mers

我提到你可以尝试使用 k-mers 来找到答案，我在第 7 章中展示过。如果子序列存在于序列中，那么它必须是一个 k-mer，其中 *k* 等于子序列的长度：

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
['GATA', 'ATAT', 'TATA', 'ATAT', 'TATG', 'ATGC', 'TGCA', 'GCAT',
'CATA',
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

我可以将其与 `filter()` 一起使用，但现在 lambda 接收的是索引和值的元组，因此我需要查看第二个字段（索引为 1）：

```python
>>> list(filter(lambda t: t[1] == subseq, kmers))
[(1, 'ATAT'), (3, 'ATAT'), (9, 'ATAT')]
```

我只关心获取匹配 k-mers 的索引。我可以使用带有 if 表达式的 `map()` 重写它，当匹配时返回索引位置，否则返回 None：

```python
>>> list(map(lambda t: t[0] if t[1] == subseq else None, kmers))
[None, 1, None, 3, None, None, None, None, None, 9, None, None, None, None]
```

我发现使用元组难以理解，因此我将导入 `starmap` 函数，以便将元组解包为有意义的变量名。我还可以将索引 (i) 加 1：

```
>>> from itertools import starmap
>>> list(starmap(lambda i, kmer: i + 1 if kmer == subseq else None, kmers))
[None, 2, None, 4, None, None, None, None, None, 10, None, None, None, None]
```

这看起来可能是个奇怪的选择，直到我向你展示：如果向 `filter()` 传递 `None` 作为 lambda 函数，它将使用每个值的真值，从而排除值为 `None` 的元素。由于这行代码变得相当长，我将 `map()` 中的函数 `f` 拆分到单独一行：

```
>>> f = lambda i, kmer: i + 1 if kmer == subseq else None
>>> list(filter(None, starmap(f, kmers)))
[2, 4, 10]
```

我也可以使用命令式技术来表达 k-mer 解决方案：

```
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq
    k = len(subseq) ❶
    kmers = [seq[i:i + k] for i in range(len(seq) - k + 1)] ❷
    found = [i + 1 for i, kmer in enumerate(kmers) if kmer == subseq]
❸
    print(*found) ❹
```

- ❶ 查找 k-mer 时，k 是子序列的长度。
- ❷ 使用列表推导式从序列中生成所有 k-mer。
- ❸ 遍历所有 k-mer 的索引和值，其中 k-mer 等于子序列。返回比索引位置大 1 的值。
- ❹ 打印找到的位置。

或者，我可以使用纯粹的函数式编程思想。注意，mypy 坚持要求为 `found` 变量添加类型注解：

```
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq
    k = len(subseq)
    kmers = enumerate(seq[i:i + k] for i in range(len(seq) - k + 1))
    found: Iterator[int] = filter(
        None, starmap(lambda i, kmer: i + 1 if kmer == subseq else None, kmers))
    print(*found)
```

1.  生成 k-mer 的枚举列表。
2.  选择那些等于子序列的 k-mer 的位置。
3.  打印结果。

无论你偏好哪种解决方案，有趣的一点是 k-mer 在许多情况下（例如部分序列比较）都极其有用。虽然像 BLAST 这样的比对工具在生物信息学中可能永远不会被取代，但 k-mer 比较已被证明速度更快且极其准确。

## 解决方案 5：使用正则表达式查找重叠模式

到目前为止，我一直在编写相当复杂的解决方案来查找字符串中的字符模式。这正是正则表达式的领域，因此编写手动解决方案实际上有点愚蠢。我在本章引言中展示过，`re.finditer()` 函数不会查找重叠匹配，因此当我知道有 3 个匹配时，它只返回 2 个命中：

```
>>> import re
>>> list(re.finditer(subseq, seq))
[<re.Match object; span=(1, 5), match='ATAT'>,
 <re.Match object; span=(9, 13), match='ATAT'>]
```

> ### 注意
>
> 我将向你展示解决方案相当简单，但我想强调，直到我为本章研究答案时，我才知道这个解决方案。此外，我是通过搜索互联网并阅读多个答案找到答案的。找到答案的关键在于知道使用什么搜索词——类似 *regex overlapping patterns* 这样的词会返回几个有用的结果。这个旁白的重点是，没有人知道所有答案，你将不断寻找你甚至不知道存在的问题的解决方案。重要的不是你知道什么，而是你能学到什么。

问题在于正则表达式引擎在匹配时会*消耗*字符串。一旦引擎匹配了第一个 *ATAT*，它就会从匹配的末尾开始搜索。解决方案是将搜索模式包装在*前向断言*中，这样引擎就不会消耗匹配的字符串。注意这是一个*正向*前向断言，还有*负向*前向断言以及正向和负向后向断言。

也就是说，如果子序列是 *ATAT*，那么我希望模式是 `(?=(ATAT))`。现在的问题是正则表达式引擎不会保存匹配——我只是告诉它查找这个模式，但没有告诉它对找到的文本做任何处理。我需要进一步将断言包装在括号中以创建*捕获组*：

```
>>> list(re.finditer('(?=(ATAT))', 'GATATATGCATACTT'))
[<re.Match object; span=(1, 1), match=''>,
 <re.Match object; span=(3, 3), match=''>,
 <re.Match object; span=(9, 9), match=''>]
```

我可以对这个迭代器使用列表推导式，对每个 `re.Match` 对象调用 `match.start()` 函数，并加 1 以修正位置：

```
>>> [match.start() + 1 for match in re.finditer(f'(?=({subseq}))', seq)]
[2, 4, 10]
```

以下是我建议的解决此问题的最佳最终方案：

```
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq
    print(*[m.start() + 1 for m in re.finditer(f'(?=({subseq}))', seq)])
```

## 进一步探索

扩展程序以在序列中查找子序列*模式*。例如，你可以搜索简单序列重复（也称为 SSRs 或 _微卫星），如 “GA(26)”，表示 “GA” 重复 26 次，或 “(GA)15GT(GA)2”，表示 “GA” 重复 15 次，后跟 GT，再后跟 “GA” 重复 2 次。

## 复习

- `str.find()` 和 `str.index()` 方法可以确定子序列是否存在于给定字符串中。
- 集合可用于创建元素的唯一集合。
- K-mer 根据定义是子序列，提取和比较相对较快。
- 正则表达式可以通过使用前向断言结合捕获组来查找重叠序列。

# 第 9 章 重叠图：使用共享 K-mer 进行序列组装

*图*是一种用于表示对象之间成对关系的结构。如 [Rosalind GRPH 挑战](https://rosalind.info/problems/grph/) 中所述，目标是找到可以使用一个序列的末尾与另一个序列的开头的某些重叠进行连接的序列对。这的实际应用是将短的 DNA 读段连接成更长的连续序列（*重叠群*）甚至整个基因组。首先，我只关心连接两个序列，但程序的第二个版本将使用图结构，可以连接任意数量的序列以近似完整的组装。在此实现中，用于连接序列的重叠区域要求是精确匹配。现实世界的组装器必须允许重叠序列的大小和组成存在差异。

你将学习：

- 如何使用 k-mer 创建重叠图
- 如何将运行时消息记录到文件
- 如何使用 `defaultdict()`
- 如何使用集合交集查找集合之间的公共元素
- 如何使用 `product()` 创建元素的所有组合
- 如何使用 `starfilter()` 函数
- 如何使用 Graphviz 建模和可视化图结构

## 开始

本练习的代码和测试位于 `09_grph` 目录中。首先，将其中一个解决方案复制到程序 `grph.py` 并请求使用帮助：

```
$ cd 09_grph/
$ cp solution1.py grph.py
$ ./grph.py -h
usage: grph.py [-h] [-k size] [-d] FILE

Overlap Graphs

positional arguments:
  FILE                  FASTA file ❶

optional arguments:
  -h, --help            show this help message and exit
  -k size, --overlap size
                        Size of overlap (default: 3) ❷
  -d, --debug           Debug (default: False) ❸
```

- ❶ 位置参数是一个必需的 FASTA 格式序列文件。
- ❷ *k* 选项控制重叠字符串的长度，默认为 3。
- ❸ 这是一个*标志*或布尔参数。存在时值为 True，否则为 False。

Rosalind 页面上显示的示例输入也是第一个示例输入文件的内容：

```
$ cat tests/inputs/1.fa
>Rosalind_0498
AAATAAA
>Rosalind_2391
AAATTTT
```

## Rosalind 重叠图

```
>Rosalind_2323
TTTTCCC
>Rosalind_0442
AAATCCC
>Rosalind_5013
GGGTGGG
```

Rosalind 问题总是假设重叠窗口为三个碱基。我认为没有理由将这个参数硬编码，因此我的版本包含一个 *k* 参数来表示重叠窗口的大小。例如，当 *k* 为默认值 3 时，可以连接三对序列：

```
$ ./grph.py tests/inputs/1.fa
Rosalind_2391 Rosalind_2323
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

图 9-1 展示了这些序列如何通过三个共同碱基重叠：

![](img/ad36d6023e719f42771e26fc2ec1679b_293_0.png)

如图 9-2 所示，当重叠窗口增加到四个碱基时，这些序列对中只有一对可以连接：

```
$ ./solution1.py -k 4 tests/inputs/1.fa
Rosalind_2391 Rosalind_2323
```

## Rosalind_2391

![](img/ad36d6023e719f42771e26fc2ec1679b_294_0.png)

## Rosalind_2323

图 9-2. 当基于 4-mer 进行连接时，只有一对序列形成重叠图。

最后，--debug 选项是一个 *标志*，一个布尔参数，当参数存在时其值为 True，否则为 False。当存在时，此选项指示程序将运行时日志消息打印到当前工作目录中名为 .log 的文件。这不是 Rosalind 挑战的要求，但我认为了解如何记录消息很重要。要查看其实际效果，请使用该选项运行程序：

```
$ ./grph.py --debug tests/inputs/1.fa
Rosalind_2391 Rosalind_2323
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

现在应该有一个 .log 文件，包含以下内容，其含义稍后会变得更加清晰：

```
$ cat .log
DEBUG:root:STARTS
defaultdict(<class 'list'>,
           {'AAA': ['Rosalind_0498', 'Rosalind_2391',
                    'Rosalind_0442'],
            'GGG': ['Rosalind_5013'],
            'TTT': ['Rosalind_2323']})
DEBUG:root:ENDS
defaultdict(<class 'list'>,
           {'AAA': ['Rosalind_0498'],
            'CCC': ['Rosalind_2323', 'Rosalind_0442'],
            'GGG': ['Rosalind_5013'],
            'TTT': ['Rosalind_2391']})
```

一旦你理解了程序应该如何工作，就从一个新的 grph.py 程序重新开始：

```
$ new.py -fp 'Overlap Graphs' grph.py
Done, see new script "grph.py".
```

以下是我定义和验证参数的方式：

```
from typing import List, NamedTuple, TextIO

class Args(NamedTuple): ❶
    """ Command-line arguments """
    file: TextIO
    k: int
    debug: bool

# -------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Overlap Graphs',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', ❷
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        help='FASTA file')

    parser.add_argument('-k', ③
                        '--overlap',
                        help='Size of overlap',
                        metavar='size',
                        type=int,
                        default=3)

    parser.add_argument('-d', '--debug', help='Debug',
                        action='store_true') ④

    args = parser.parse_args()

    if args.overlap < 1: ⑤
        parser.error(f'-k "{args.overlap}" must be > 0') ⑥

    return Args(args.file, args.overlap, args.debug) ⑦
```

+   ① Args 包含三个字段：一个 *file*，它是一个文件句柄；一个 *k*，它应该是一个正整数；以及一个 *debug* 标志，它是一个布尔值。

② 使用 argparge.FileType 确保这是一个可读的文本文件。

③ 定义一个默认值为 3 的整数参数。

④ 定义一个布尔标志，当存在时将存储 True 值。

⑤ 检查 *k*（重叠）值是否为负数。

⑥ 使用 parser.error() 终止程序并生成有用的错误消息。

⑦ 返回已验证的参数。

我想强调这些行中发生了多少事情，以确保程序的参数是正确的。这项工作应该在程序逻辑中*立即*发生。我遇到过太多程序，例如，从不验证文件参数，最终在程序深处尝试打开一个不存在的文件，结果抛出一个凡人无法调试的晦涩异常。如果你想要*可重现*的程序，首要任务是记录和验证所有参数。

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

尝试使用无效的 *k* 值和文件输入运行你的程序，然后运行 `pytest` 来验证你的程序是否通过了前四个测试。失败的测试期望 3 对可以连接的序列 ID，但程序打印了输入文件的名称。在我讨论如何创建重叠图之前，我想介绍 *logging*，因为它对调试程序很有用。

## 使用 STDOUT、STDERR 和 Logging 管理运行时消息

我已经展示了如何将字符串和数据结构打印到控制台。事实上，你刚刚通过打印输入文件名来验证程序是否正常工作。在编写和调试程序时打印此类消息可能被称为*日志驱动开发*。这是一种简单有效的调试程序方法，已有数十年历史¹。

默认情况下，`print()` 会将消息发送到 STDOUT（*标准输出*），Python 使用 `sys.stdout` 表示。我可以使用 `print()` 函数的 file 选项，通过指定 `sys.stderr` 将其更改为 STDERR（*标准错误*）。考虑以下 Python 程序：

```
$ cat log.py
#!/usr/bin/env python3

import sys

print('This is STDOUT.') ❶
print('This is also STDOUT.', file=sys.stdout) ❷
print('This is STDERR.', file=sys.stderr) ❸
```

+   ❶ 默认的 file 值是 STDOUT。
❷ 我可以使用 file 选项指定标准输出。
❸ 这将把消息打印到标准错误。

当我运行它时，似乎所有输出都打印到了标准输出：

```
$ ./log.py
This is STDOUT.
This is also STDOUT.
This is STDERR.
```

然而，在 bash shell 中，我可以使用文件重定向 `>` 来分离和捕获这两个流。标准输出可以使用文件句柄 1 捕获，标准错误使用 2。如果你运行以下命令，你应该在控制台上看不到任何输出：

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

仅仅知道如何打印到这两个文件句柄并捕获它们，可能就足以满足你的大部分调试需求；然而，有时你可能希望有超过两个级别的打印，并且你可能希望从代码中控制这些消息的写入位置，而不是使用 shell 重定向。

这就引入了 *logging*，一种控制是否、何时、如何以及在哪里打印运行时消息的方法。Python 的 logging 模块为我们处理了所有这些，所以我首先导入这个模块：

```
import logging
```

对于这个程序，如果 --debug 标志存在，我将调试消息打印到名为 .log 的文件（在当前工作目录中）。将你的 main() 修改为：

```
def main() -> None:
    args = get_args()

    logging.basicConfig(
        filename='.log',
        filemode='w',
        level=logging.DEBUG if args.debug else logging.CRITICAL)

    logging.debug('input file = "%s"', args.file.name)
```

❶ 这将*全局*影响所有后续对 logging 模块函数的调用。

+   2. 所有输出将写入当前工作目录中的文件 `.log`。我选择了一个以点开头的文件名，这样它通常会被隐藏。

+   3. 输出文件将以 `w`（*写入*）选项打开，这意味着每次运行时它都会被*覆盖*。使用 `a` 模式进行*追加*，但要注意文件会随着每次运行而增长，除非你手动删除，否则永远不会被截断或移除。

+   4. 这设置了最低日志级别（见表 9-1）。任何低于设定级别的消息都将被忽略。

+   5. 当日志级别设置为 *DEBUG* 时，使用 `logging.debug()` 函数将消息打印到日志文件。

> **注意**

在前面的示例中，我使用了较旧的 `printf()` 风格格式化来调用 `logging.debug()`。占位符用符号表示，例如 `%s` 表示字符串，要替换的值作为参数传递。你也可以使用 `str.format()` 和 f-strings 来格式化日志消息，但 `pylint` 可能会建议你使用 `printf()` 风格。

## 点文件

以点开头的文件和目录在使用 `ls` 时通常是隐藏的。你必须使用 `ls` 的 `-a` 选项才能看到*所有*文件。我将日志文件命名为 `.log`，这样通常就看不到它了。你可能还会注意到这个目录中有一个 `.gitignore` 文件。如果你查看这个文件的内容，它包含了一些文件名和模式，这些是我*不*希望 `git` 添加到我的仓库中的文件和目录。其中就包括了 `.log` 文件。任何时候，当你想确保像配置文件、密码、大型序列文件等数据不会被 `git add` 包含时，就把它们的名称（或能匹配它们的文件通配符）添加到这个文件中。

日志记录的一个关键概念是日志级别的概念。如表 9-1 所示，*critical* 级别是最高的，而 *debug* 级别是最低的。要了解更多，我建议你阅读模块文档，可以在 REPL 中使用 `help(logging)` 或者查看[模块的文档](https://docs.python.org/3/library/logging.html)。对于这个程序，我将只使用最低的 debug 设置。当存在 `--debug` 标志时，日志级别被设置为 `logging.DEBUG`，所有发送到 `logging.debug()` 的消息都会打印在日志文件中。当标志不存在时，日志级别被设置为 `logging.CRITICAL`，只有使用 `logging.critical()` 记录的消息才会通过。

表 9-1. Python logging 模块中可用的日志级别。

| 级别 | 数值 |
|---|---|
| CRITICAL | 50 |
| ERROR | 40 |
| WARNING | 30 |
| INFO | 20 |
| DEBUG | 10 |
| NOTSET | 0 |

要看到实际效果，请按如下方式运行你的程序。请注意，你也可以将 --debug 或 -d 标志放在位置参数*之后*，argparse 会正确理解其含义。其他参数解析器总是要求选项放在位置参数*之前*：

```
$ ./grph.py --debug tests/inputs/1.fa
```

程序似乎什么也没做，但现在应该有一个 `.log` 文件，内容如下：

```
$ cat .log
DEBUG:root:input file = "tests/inputs/1.fa"
```

再次运行程序，不带 debug 标志，并注意 `.log` 文件是空的，因为它在打开时被覆盖了，但从未记录任何内容。如果你使用典型的基于 print 的调试技术，那么你必须找到并移除（或注释掉）程序中所有的 print() 语句来关闭调试。

相反，如果你使用 `logging.debug()`，那么你可以在 *debug* 级别调试程序的同时进行日志记录，然后部署程序时只记录 *critical* 消息。此外，你可以根据环境将日志消息写入不同的位置，所有这些都在代码中*以编程方式*发生，而不是依赖 shell 重定向将日志消息放到正确的位置。

没有测试来确保你的程序创建日志文件。这只是为了向你展示如何使用日志记录。请注意，对 `logging.critical()` 和 `logging.debug()` 等函数的调用是由 `logging` 模块的*全局*作用域控制的。我通常不喜欢程序由全局设置控制，但这是我将做出的一个例外，主要是因为我别无选择。我鼓励你在代码中大量使用 `logging.debug()` 调用，以查看你可以生成什么样的输出。思考一下，当你在笔记本电脑上编写程序与将其部署到 HPC 上无人值守运行时，你如何使用日志记录。

## 寻找重叠

接下来的任务是读取输入的 FASTA 文件。我在第 5 章中首先展示了如何做到这一点。我将再次使用 `Bio.SeqIO` 模块来完成此操作，添加以下导入：

```
from Bio import SeqIO
```

我可以将 `main()` 修改如下（省略任何日志调用）：

```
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

> 注意
在每个练习中，我都会尝试展示如何逻辑地、一步一步地编写程序。我希望你学会对程序进行非常小的更改，心中有一个最终目标，然后运行程序查看输出。同时，运行测试以查看需要修复什么。采取小步骤并经常运行程序是学习编程的关键要素。

现在思考一下如何从每个序列中获取第一个和最后一个 *k* 个碱基。你能使用我在第 7 章中首次展示的提取 k-mer 的代码吗？例如，尝试让你的程序打印以下内容：

```
$ ./grph.py tests/inputs/1.fa
Rosalind_0498 AAATAAA first AAA last AAA
Rosalind_2391 AAATTTT first AAA last TTT
Rosalind_2323 TTTTCCC first TTT last CCC
Rosalind_0442 AAATCCC first AAA last CCC
Rosalind_5013 GGGTGGG first GGG last GGG
```

思考哪些 *first* 字符串与哪些 *end* 字符串匹配。例如，序列 0498 以 *AAA* 结尾，序列 0442 以 *AAA* 开头。这些是可以连接成重叠图的序列。

将 *k* 的值更改为 4：

```
$ ./grph.py tests/inputs/1.fa -k 4
Rosalind_0498 AAATAAA first AAAT last TAAA
Rosalind_2391 AAATTTT first AAAT last TTTT
Rosalind_2323 TTTTCCC first TTTT last TCCC
Rosalind_0442 AAATCCC first AAAT last TCCC
Rosalind_5013 GGGTGGG first GGGT last TGGG
```

现在你可以看到，只有两个序列，2391 和 2323，可以通过它们的重叠序列 *TTTT* 连接。将 *k* 从 1 变化到 10 并检查首尾区域。你有足够的信息来编写解决方案吗？如果没有，让我们继续思考这个问题。

## 按重叠对序列进行分组

for 循环单独读取序列。在读取任何一个序列以查找起始和结束重叠区域时，我必然没有足够的信息来说明哪些其他序列可以连接。我将不得不创建一些数据结构来保存*所有*序列的重叠区域。只有这样，我才能回头找出哪些可以连接。这触及了序列组装器的一个关键要素——大多数需要大量的内存来收集所有输入序列所需的信息，这些序列可能有数百万到数十亿个。

我选择使用两个字典，一个用于 *start* 区域，一个用于 *end* 区域。我决定键是 *k* 长度的序列，比如当 *k* 为 3 时的 *AAA*，值是共享此区域的序列 ID 列表。我可以使用值为 *k* 的字符串切片来提取这些前导和尾随序列：

```
>>> k = 3
>>> seq = 'AAATTTT'
>>> seq[:k] ❶
'AAA'
>>> seq[-k:] ❷
'TTT'
```

+   ❶ 前 *k* 个碱基的切片
❷ 使用负索引从序列末尾开始的最后 *k* 个碱基的切片。

这些是 k-mer，我在上一章中展示过。它们不断出现，因此编写一个 `find_kmers()` 函数来从序列中提取 k-mer 是有意义的。我将从定义函数签名开始：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """ Find k-mers in string """

    return []
```

+   1. 该函数将接受一个字符串（序列）和一个整数值 $k$，并返回一个字符串列表。
2. 目前，返回空列表。

现在我编写一个测试来想象我将如何使用这个函数：

```
def test_find_kmers():
    """Test find_kmers"""

    assert find_kmers('', 1) == []
    assert find_kmers('ACTG', 1) == ['A', 'C', 'T', 'G']
    assert find_kmers('ACTG', 2) == ['AC', 'CT', 'TG']
    assert find_kmers('ACTG', 3) == ['ACT', 'CTG']
    assert find_kmers('ACTG', 4) == ['ACTG']
    assert find_kmers('ACTG', 5) == []
```

+   1. 将空字符串作为序列传递，以确保函数返回空列表。
2. 使用短序列检查 $k$ 的所有值。
3. 对于长度为 4 的字符串，没有 5-mer。

在继续阅读之前，尝试编写你的版本。以下是我编写的函数：def find_kmers(seq: str, k: int) -> List[str]:
    """在字符串中查找k-mers"""

    n = len(seq) - k + 1 ❶
    return [] if n < 1 else [seq[i:i + k] for i in range(n)] ❷

-   ❶ 计算字符串 $seq$ 中长度为 $k$ 的子串数量 $n$。
-   ❷ 如果 $n$ 是负数，则返回空列表；否则，使用列表推导式返回k-mers。

现在我有了一个便捷的方法来获取序列的前导和尾随k-mers：

```
>>> from grph import find_kmers
>>> kmers = find_kmers('AAATTTT', 3)
>>> kmers
['AAA', 'AAT', 'ATT', 'TTT', 'TTT']
>>> kmers[0] ❶
'AAA'
>>> kmers[-1] ❷
'TTT'
```

-   ❶ 第一个元素是前导k-mer。
-   ❷ 最后一个元素是尾随k-mer。

这些k-mers为我提供了构建字典键所需的重叠序列。我希望字典的值是一个包含共享这些k-mers的序列ID的列表。我在第1章介绍的`collections.defaultdict()`是一个很好的数据结构。我需要导入它以及用于日志记录的`pprint.pformat()`函数，因此添加以下内容：

```
from collections import defaultdict
from pprint import pformat
```

以下是如何使用这些想法：

```
def main() -> None:
    args = get_args()

    logging.basicConfig(
        filename='.log',
        filemode='w',
        level=logging.DEBUG if args.debug else logging.CRITICAL)

    start, end = defaultdict(list), defaultdict(list) ❶
    for rec in SeqIO.parse(args.file, 'fasta'): ❷
        if kmers := find_kmers(str(rec.seq), args.k): ❸
            start[kmers[0]].append(rec.id) ❹
            end[kmers[-1]].append(rec.id) ❺

    logging.debug(f'STARTS\n{pformat(start)}') ❻
    logging.debug(f'ENDS\n{pformat(end)}')
```

-   ❶ 创建用于起始和结束区域的字典，其默认值将是列表。
-   ❷ 遍历FASTA记录。
-   ❸ 将Seq对象强制转换为字符串并查找k-mers。`:=`语法将返回值赋给`kmers`，然后`if`语句判断`kmers`是否为真值。如果函数没有返回k-mers，则不会执行后续代码块。
-   ❹ 使用第一个k-mer作为`start`字典的键，并将此序列ID追加到列表中。
-   ❺ 对`end`字典执行相同操作，使用最后一个k-mer。
-   ❻ 使用`pprint.pformat()`函数格式化字典以用于日志记录。

我在前面的章节中使用过`pprint.pprint()`函数，它比默认的`print()`函数能以更美观的格式打印复杂数据结构。我不能在这里使用`pprint()`，因为它会打印到STDOUT（或STDERR）。相反，我需要格式化数据结构以供`logging.debug()`函数记录。

现在，使用第一个输入文件和调试标志再次运行程序，然后检查日志文件：

```
$ ./grph.py tests/inputs/1.fa -d
$ cat .log
DEBUG:root:input file = "tests/inputs/1.fa"
DEBUG:root:STARTS ❶
defaultdict(<class 'list'>,
            {'AAA': ['Rosalind_0498', 'Rosalind_2391',
                     'Rosalind_0442'], ❷
             'GGG': ['Rosalind_5013'],
             'TTT': ['Rosalind_2323']})
DEBUG:root:ENDS ❸
defaultdict(<class 'list'>,
            {'AAA': ['Rosalind_0498'], ❹
             'CCC': ['Rosalind_2323', 'Rosalind_0442'],
             'GGG': ['Rosalind_5013'],
             'TTT': ['Rosalind_2391']})
```

-   ❶ 一个包含各种起始序列及其ID的字典。
-   ❷ 三个序列以AAA开头：0498、2391和0442。
-   ❸ 一个包含各种结束序列及其ID的字典。
-   ❹ 只有一个序列以AAA结尾，即0498。

对于此输入文件和重叠的3-mers，正确的配对如下：

-   - Rosalind_0498, Rosalind_2391: AAA
-   - Rosalind_0498, Rosalind_0442: AAA
-   - Rosalind_2391, Rosalind_2323: TTT

例如，当你将以*AAA*结尾的序列（0498）与以此序列开头的序列（0498、2391、0442）组合时，你会得到以下配对：

-   - Rosalind_0498, Rosalind_0498
-   - Rosalind_0498, Rosalind_2391
-   - Rosalind_0498, Rosalind_0442

由于我不能将一个序列与自身连接，因此第一对被排除。找到下一个共同的*结束*和*开始*序列，然后迭代所有序列对。我将这个练习留给你完成：找到所有共同的起始和结束键，然后组合所有序列ID以打印可以连接的配对。配对的顺序可以是任意的，仍然可以通过测试。我只想祝你好运。我们都指望着你。

## 解决方案

我有两个变体要与你分享。第一个解决了Rosalind问题，展示了如何组合任意两个序列。第二个扩展了图以创建所有序列的完整组装。

### 解决方案1：使用集合交集查找重叠

在以下解决方案中，我使用集合交集来查找`start`和`end`字典之间共享的k-mers：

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

    logging.debug('STARTS\n{}'.format(pformat(start)))
    logging.debug('ENDS\n{}'.format(pformat(end)))

    for kmer in set(start).intersection(set(end)): ❶
        for pair in starfilter(op.ne, product(end[kmer],
start[kmer])): ❷
            print(*pair) ❸
```

-   ❶ 查找`start`和`end`字典之间共同的键。
-   ❷ 遍历结束序列和开始序列中不相等的配对。
-   ❸ 打印序列对。

最后3行代码我尝试了几次才写出来。给定这些字典：

```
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
 'TTT': ['Rosalind_2391']}
```

我最初的想法是这样的：

```
>>> for kmer in end: ❶
...     if kmer in start: ❷
...         for seq_id in end[kmer]: ❸
...             for other in start[kmer]: ❹
...                 if seq_id != other: ❺
...                     print(seq_id, other) ❻
...
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
Rosalind_2391 Rosalind_2323
```

-   ❶ 从`end`字典中的每个k-mer开始。对字典进行`for`循环将迭代字典的键。
-   ❷ 检查此k-mer是否在`start`字典中。
-   ❸ 遍历此k-mer的每个结束序列ID。
-   ❹ 遍历此k-mer的每个开始序列ID。
-   ❺ 确保序列不相同。
-   ❻ 打印序列ID。

虽然这工作得很好，但我放置了一段时间后回过头来问自己，我到底想做什么？前两行试图找到两个字典之间共同的键。集合交集是实现这一点的更简单方法。如果我对字典使用`set()`函数，它会使用字典的键创建一个集合：

```
>>> set(start)
{'TTT', 'GGG', 'AAA'}
>>> set(end)
{'TTT', 'CCC', 'AAA', 'GGG'}
```

然后我可以调用`set.intersection()`函数来查找共同的键：

```
>>> set(start).intersection(set(end))
{'TTT', 'GGG', 'AAA'}
```

在前面的代码中，接下来的几行查找结束序列ID和开始序列ID的所有组合。使用`itertools.product()`函数可以更轻松地完成此操作。这里我将使用k-mer AAA：

```
>>> from itertools import product
>>> kmer = 'AAA'
>>> pairs = list(product(end[kmer], start[kmer]))
>>> pprint(pairs)
[('Rosalind_0498', 'Rosalind_0498'),
 ('Rosalind_0498', 'Rosalind_2391'),
 ('Rosalind_0498', 'Rosalind_0442')]
```

我想排除任何两个值相同的配对。我可以为此编写一个`filter()`：

```
>>> list(filter(lambda p: p[0] != p[1], pairs))
[('Rosalind_0498', 'Rosalind_2391'), ('Rosalind_0498',
'Rosalind_0442')]
```

> lambda接收配对p并检查第0个和第1个元素是否不相等。

这工作得足够好，但我对代码不满意。我真的很讨厌在lambda中无法解包元组值来进行filter()。我立刻开始思考我在第6章和第8章中使用的`itertools.starmap()`函数如何能做到这一点，于是我搜索了

## 解决方案二：使用图查找所有路径

接下来的解决方案通过图来连接所有重叠序列，近似实现了序列的完整组装。虽然这并非原始挑战的一部分，但思考这一过程仍然很有趣，而且实现起来出奇地简单，甚至易于可视化。由于挑战名称是 *GRPH*，因此研究如何在 Python 代码中表示图是很有意义的。

我可以手动对齐所有序列，如图 9-3 所示。这揭示了一个图结构，其中序列 Rosalind_0498 可以连接到 Rosalind_2391 或 Rosalind_0442，并且从 Rosalind_0498 到 Rosalind_2391 再到 Rosalind_2323 形成了一条链。

![](img/ad36d6023e719f42771e26fc2ec1679b_315_0.png)

为了编码这个结构，我使用 [Graphviz](https://graphviz.org/) 工具来表示和可视化图结构。请注意，你需要安装 graphviz 库才能使其工作。该程序的输出将是一个 [Dot 语言格式](https://graphviz.org/doc/info/lang.html) 的文本文件，可以通过 dot 程序转换为图形化的图。仓库中的第二个解决方案提供了控制输出文件名和是否打开图像的选项：

```
$ ./solution2_graph.py -h
usage: solution2_graph.py [-h] [-k size] [-o FILE] [-v] [-d] FILE

Overlap Graphs

positional arguments:
  FILE            FASTA file

optional arguments:
  -h, --help      show this help message and exit
  -k size, --overlap size
                  Size of overlap (default: 3)
  -o FILE, --outfile FILE
                  Output filename (default: graph.txt) ①
  -v, --view      View outfile (default: False) ②
  -d, --debug     Debug (default: False)
```

① 默认输出文件名是 *graph.txt*。同时也会自动生成一个 *.pdf* 文件，它是图的可视化呈现。

② 此选项控制程序完成后是否自动打开 PDF 文件。

如果你在第一个测试输入上运行此程序，你将看到与之前相同的输出，因此它将通过测试套件：

```
$ ./solution2_graph.py tests/inputs/1.fa -o 1.txt
Rosalind_2391 Rosalind_2323
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

现在应该还有一个名为 1.txt 的新输出文件，其中包含用 Dot 语言编码的图结构：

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

你可以使用 dot 程序将其转换为可视化图像。以下是将图保存为 PNG 文件的命令：

```
$ dot -O -Tpng 1.txt
```

图 9-4 显示了连接第一个 FASTA 文件中所有序列的图的可视化结果，重现了图 9-3 中的手动对齐。如果你使用 -v|--view 标志运行程序，此图像应会自动显示。在图术语中，每个序列是一个 *节点*，两个序列之间的关系是一条 *边*。

![](img/ad36d6023e719f42771e26fc2ec1679b_317_0.png)

*图 9-4. dot 程序的输出，显示了第一个输入文件中序列在 3-mer 上连接时的组装结果。*

图可能有方向性，也可能没有。图 9-4 包含箭头，暗示存在从一个节点流向另一个节点的关系；因此，这是一个 *有向图*。以下展示了我如何创建和可视化此图。请注意，我导入了 graphviz.Digraph 来创建有向图，并且此代码省略了实际解决方案中的日志记录代码：

```
def main() -> None:
    args = get_args()
    start, end = defaultdict(list), defaultdict(list)
    for rec in SeqIO.parse(args.file, 'fasta'):
        if kmers := find_kmers(str(rec.seq), args.k):
            start[kmers[0]].append(rec.id)
            end[kmers[-1]].append(rec.id)

    dot = Digraph() ❶
    for kmer in set(start).intersection(set(end)): ❷
        for s1, s2 in starfilter(op.ne, product(end[kmer],
start[kmer])): ❸
            print(s1, s2) ❹
            dot.node(s1) ❺
            dot.node(s2)
            dot.edge(s1, s2) ❻

    args.outfile.close() ❼
    dot.render(args.outfile.name, view=args.view) ❽
```

❶ 创建一个有向图。
❷ 遍历共享的 k-mer。
❸ 找到共享 k-mer 的序列对，将两个序列 ID 解包为 s1 和 s2。
❹ 打印测试输出。
❺ 为每个序列添加节点。
❻ 添加连接节点的边。
❼ 关闭输出文件句柄，以便图可以写入文件名。
❽ 将图结构写入输出文件名。根据 `args.view` 选项使用 `view` 选项打开图像。

这几行代码对程序的输出产生了巨大的影响。例如，图 9-5 显示该程序基本上可以创建第二个输入文件中 100 个序列的完整组装。

![](img/ad36d6023e719f42771e26fc2ec1679b_320_0.png)

*图 9-5. 第二个测试输入文件的图。*

这张图充分说明了数据的复杂性和完整性；例如，右上角的序列对——Rosalind_1144 和 Rosalind_2208——无法与任何其他序列连接。我建议你尝试将 *k* 增加到 4，并检查生成的图，看看结果会有多么显著的不同。

图是真正强大的数据结构。正如引言中所述，图编码了成对的关系。令人惊叹的是，仅用几行记录序列对的代码，就能在图 9-5 中看到 100 个序列的组装结果。虽然可以滥用 Python 列表和字典来表示图，但 Graphviz 工具使这变得简单得多。

我在这个练习中使用了有向图，但这并非必须。它也可以是无向图，但我喜欢箭头。我注意到你可能会遇到 *有向无环图* 这个术语，它表示没有环的有向图，即节点不会连接回自身。实际的序列组装会禁止环，但现实世界的数据可能会产生无法解决的路径。如果你对这些概念感兴趣，你应该研究一下德布鲁因图，它通常由重叠的 k-mer 构建。

## 进一步探索

添加一个汉明距离选项，允许重叠序列具有指定的编辑距离。也就是说，距离为 1 将允许具有单个碱基差异的序列重叠。

## 复习

- K-mer 可以快速找到每个序列的前 *k* 个和后 *k* 个碱基，以识别重叠区域。
- logging 模块使得轻松地将运行时消息记录到文件中，可以方便地开启或关闭。
- 我使用了 defaultdict(list) 来创建一个字典，它会自动为任何不存在的键生成一个空列表作为默认值。
- 集合交集可以找到集合之间的公共元素，例如两个字典之间共享的键。
- itertools.product() 函数找到了所有可能的序列对。
- iteration_utilities.starfilter() 函数会将参数展开传递给 filter() 的 lambda 函数，就像 itertools.starmap() 函数对 map() 所做的那样。
- Graphviz 工具可以高效地表示和可视化复杂的图结构。
- 图可以使用 Dot 语言进行文本表示，dot 程序可以生成各种格式的图可视化。
- 重叠图可用于创建两个或多个序列的完整组装。

> 1 想象一下在没有控制台的情况下调试程序。在 20 世纪 50 年代，克劳德·香农访问了艾伦·图灵在英国的实验室。在他们交谈时，一个喇叭开始定期鸣响。图灵说这表明他的代码陷入了循环。在没有显示器的情况下，这就是他监控程序进度的方式。

# 第10章 寻找最长共享子序列：查找K-mer、编写函数与使用二分搜索

正如Rosalind LCSM挑战中所述，本练习的目标是在一组序列中寻找最长的共享子串。与第8章类似，我正在寻找给定文件中所有序列共享的基序。然而，在之前的挑战中，我知道基序的身份。这一次，我*事先*不知道是否存在任何共享基序——更不用说其大小或组成——所以我将寻找存在于每个序列中的任何长度的序列。这是一个具有挑战性的练习，汇集了我在前面章节中展示的许多想法。我将使用这些解决方案来探讨算法设计、函数、测试和代码组织。

你将学习：

- 如何计算k-mer以寻找共享子序列
- 如何使用`itertools.chain()`连接列表的列表
- 如何使用二分搜索
- 关于*大O*运行时间
- 如何最大化一个函数
- 如何在`min()`和`max()`中使用key选项

## 入门

本挑战的所有代码和测试都在*10_lcsm*目录中。首先，将第一个解决方案复制到`lcsm.py`程序并请求帮助：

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

唯一必需的参数是一个FASTA格式的DNA序列文件。与其他接受文件的程序一样，该程序将拒绝无效或不可读的输入。以下是我将使用的第一组输入。这些序列中最长的公共子序列是*CA*、*TA*和*AC*，其中最后一个以粗体显示：

```
$ cat tests/inputs/1.fa
>Rosalind_1
GATTACA
>Rosalind_2
TAGACCA
>Rosalind_3
ATACA
```

这些答案中的任何一个都是可接受的。使用第一个测试输入运行程序，并注意它找到了一个可接受的2-mer：

```
$ ./lcsm.py tests/inputs/1.fa
CA
```

第二个测试输入要大得多，你会注意到程序找到答案所需的时间明显更长。在我的笔记本电脑上，它需要将近40秒。在解决方案中，我将向你展示一种使用二分搜索显著减少运行时间的方法：

```
$ time ./lcsm.py tests/inputs/2.fa
GCCTTTTGATTTTAACGTTTATCGGGTGTAGTAAGATTGCGCGCTAATTCCAATAAACGTATGGAGGACATTCCCCGT

real    0m39.244s
user    0m33.708s
sys     0m6.202s
```

虽然这不是挑战的要求，但我包含了一个不包含任何共享子序列的输入文件，程序应该为此创建一个合适的响应：

```
$ ./lcsm.py tests/inputs/none.fa
No common subsequence.
```

从头开始创建lcsm.py程序：

```
$ new.py -fp 'Longest Common Substring' lcsm.py
Done, see new script "lcsm.py".
```

像这样定义参数：

```
class Args(NamedTuple):
    file: TextIO

# -------------------------------------------------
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

1. 该程序的唯一输入是一个FASTA格式的文件。
2. 定义一个单独的*file*参数。
3. 返回包含打开的文件句柄的Args。

然后更新`main()`以打印传入的文件名：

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

## 在FASTA文件中寻找最短序列

现在阅读FASTA文件应该很熟悉了。我将像以前一样使用Bio.SeqIO.parse()。我对这个问题的第一个想法是在最大化*k*的同时寻找共享的k-mer。我决定从*k*等于最短序列的长度开始，因为最长的子序列不可能比它更长。寻找最短序列要求我首先扫描*所有*记录。为了回顾如何做到这一点，Bio.SeqIO.parse()函数返回一个迭代器，让我访问每个FASTA记录：

```
>>> from Bio import SeqIO
>>> fh = open('./tests/inputs/1.fa')
>>> recs = SeqIO.parse(fh, 'fasta')
>>> type(recs)
<class 'Bio.SeqIO.FastaIO.FastaIterator'>
```

我可以使用我在第4章首次展示的next()函数来强制迭代器产生下一个值，其类型是SeqRecord：

```
>>> rec = next(recs)
>>> type(rec)
<class 'Bio.SeqRecord.SeqRecord'>
```

除了读取本身，FASTA记录还包含元数据，如序列ID、名称等：

```
>>> rec
SeqRecord(seq=Seq('GATTACA'),
          id='Rosalind_1',
          name='Rosalind_1',
          description='Rosalind_1',
          dbxrefs=[])
```

读取信息包装在Seq对象中，该对象有许多有趣且有用的方法，你可以在REPL中使用help(rec.seq)进行探索。我只对原始序列感兴趣，所以我可以使用str()函数将其强制转换为字符串：

```
>>> str(rec.seq)
'GATTACA'
```

我需要将所有序列放在一个列表中，以便找到最短序列的长度。我可以使用列表推导式将整个文件读入列表，因为我将多次使用这些：

```
>>> fh = open('./tests/inputs/1.fa')
>>> seqs = [str(rec.seq) for rec in SeqIO.parse(fh, 'fasta')]
>>> seqs
['GATTACA', 'TAGACCA', 'ATACA']
```

重新打开文件句柄，否则现有的文件句柄将从第二次读取继续。创建一个列表，将每个记录的序列强制转换为字符串。

同样的想法可以使用map()函数来表达：

```
>>> fh = open('./tests/inputs/1.fa')
>>> seqs = list(map(lambda rec: str(rec.seq), SeqIO.parse(fh, 'fasta')))
>>> seqs
['GATTACA', 'TAGACCA', 'ATACA']
```

要找到最短序列的长度，我需要找到所有序列的长度，我可以使用列表推导式来做到这一点：

```
>>> [len(seq) for seq in seqs]
[7, 7, 5]
```

我更喜欢使用map()来编写更短的方式：

```
>>> list(map(len, seqs))
[7, 7, 5]
```

Python有内置的min()和max()函数，它们将返回列表中的最小值或最大值：

```
>>> min(map(len, seqs))
5
>>> max(map(len, seqs))
7
```

所以最短序列等于长度的最小值：

```
>>> shortest = min(map(len, seqs))
>>> shortest
5
```

## 从序列中提取k-mer

最长的共享子序列不可能比最短的序列更长，并且必须被所有读取共享。因此，我的下一步是在所有序列中找到所有的k-mer，从*k*等于最短序列的长度（5）开始。在第9章中，我编写了一个`find_kmers()`函数和测试，所以我将把这些代码复制到这个程序中。记得为此导入`typing.List`：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """ Find k-mers in string """

    n = len(seq) - k + 1
    return [] if n < 1 else [seq[i:i + k] for i in range(n)]
```

```
def test_find_kmers() -> None:
    """ Test find_kmers """

    assert find_kmers('', 1) == []
    assert find_kmers('ACTG', 1) == ['A', 'C', 'T', 'G']
    assert find_kmers('ACTG', 2) == ['AC', 'CT', 'TG']
    assert find_kmers('ACTG', 3) == ['ACT', 'CTG']
    assert find_kmers('ACTG', 4) == ['ACTG']
    assert find_kmers('ACTG', 5) == []
```

一种合乎逻辑的方法是从*k*的最大可能值开始并倒数。到目前为止，我只使用`range()`函数来向上计数。我能反转起始值和停止值让它倒数吗？显然不能。如果起始值大于停止值，那么`range()`将产生一个空列表：

```
>>> list(range(shortest, 0))
[]
```

在第7章阅读密码子时，我提到`range()`函数最多接受三个参数，其中最后一个是步长，我曾用它来每次跳过三个碱基。这里我需要使用步长为-1来倒数。请记住，停止值不包含在内：

```python
>>> list(range(shortest, 0, -1))
[5, 4, 3, 2, 1]
```

另一种倒数的方法是正向计数然后反转结果：

```python
>>> list(reversed(range(1, shortest + 1)))
[5, 4, 3, 2, 1]
```

无论哪种方式，我都想迭代递减的`k`值，直到找到一个被所有序列共享的k-mer。一个序列可能包含同一个k-mer的多个副本，因此使用`set()`函数使结果唯一很重要：

```python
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

你能看出如何利用这个想法来统计每个*k*值的所有k-mer吗？寻找出现频率与序列数量匹配的k-mer。如果找到多个，打印其中任意一个即可。

## 解决方案

这个程序的两个变体使用了与最长共享子序列相同的基本逻辑。第一个版本在输入规模增大时扩展性较差，因为它使用逐步的、线性的方式来迭代每个可能的序列*k*长度。第二个版本引入了二分查找来为*k*找到一个好的起始值，然后启动爬山搜索来发现*k*的最大值。

### 解决方案1：统计k-mer的频率

在引言部分，我找到了从最短序列开始，*k*值递减到1的所有序列中的k-mer。这里我将从*k*为5开始，这是第一个FASTA文件中最短序列的长度：

```python
>>> fh = open('./tests/inputs/1.fa')
>>> seqs = [str(rec.seq) for rec in SeqIO.parse(fh, 'fasta')]
>>> shortest = min(map(len, seqs))
>>> kmers = [set(find_kmers(seq, shortest)) for seq in seqs]
>>> kmers
[{'TTACA', 'GATTA', 'ATTAC'}, {'TAGAC', 'AGACC', 'GACCA'}, {'ATACA'}]
```

我需要一种方法来统计每个k-mer在所有序列中出现的次数。一种方法是使用我在第1章首次展示的`collections.Counter()`：

```python
>>> from collections import Counter
>>> counts = Counter()
```

我可以迭代每个序列的k-mer集合，并使用`Counter.update()`方法将它们添加进去：

```python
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

或者，我可以使用`itertools.chain()`将多个k-mer列表连接成一个列表：

```python
>>> from itertools import chain
>>> list(chain.from_iterable(kmers))
['TTACA', 'GATTA', 'ATTAC', 'TAGAC', 'AGACC', 'GACCA', 'ATACA']
```

将其作为`Counter()`的输入，会产生相同的集合，表明每个5-mer都是唯一的：

```python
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

`Counter()`底层是一个常规字典，这意味着我可以访问所有字典方法。我想使用`dict.items()`方法迭代键值对，以找到kmer计数等于序列数量的位置：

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

当*k*为5时，没有候选序列，所以我需要尝试一个更小的值。既然我知道正确答案是2，我将用*k*为2重新运行此代码，生成这个字典：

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

由此，我发现三个候选2-mer的频率为3，等于序列数量：

```python
>>> candidates = []
>>> for kmer, count in counts.items():
...     if count == n:
...         candidates.append(kmer)
...
>>> candidates
['CA', 'AC', 'TA']
```

选择哪个候选者并不重要，所以我将使用`random.choice()`函数，它从选项列表中返回一个值：

```python
>>> import random
>>> random.choice(candidates)
'AC'
```

我喜欢这个方向，所以我想把它封装成一个函数以便测试。这是函数的框架：

```python
def common_kmers(seqs: List[str], k: int) -> List[str]:
    """ Find k-mers common to all sequences """

    kmers = [set(find_kmers(seq, k)) for seq in seqs]
    counts = Counter(chain.from_iterable(kmers))
    n = len(seqs) ❶
    return [seq for seq, freq in counts.items() if freq == n] ❷
```

❶ 找到序列的数量。
❷ 返回频率等于序列数量的序列。

这使得`main()`函数相当易读：

```python
import random
import sys

def main() -> None:
    args = get_args()
    seqs = [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')] ❶
    shortest = min(map(len, seqs)) ❷

    for k in range(shortest, 0, -1): ❸
        if kmers := common_kmers(seqs, k): ❹
            print(random.choice(kmers)) ❺
            sys.exit(0) ❻

    print('No common subsequence.')
```

❶ 将所有序列读入列表。
❷ 找到最短序列的长度。
❸ 从最短序列开始倒数。
❹ 使用此k值查找所有公共k-mer。
❺ 如果找到任何k-mer，打印一个随机选择。
❻ 使用退出值0（无错误）退出程序。
❼ 如果执行到这里，告知用户没有共享序列。

> **注意**
>
> 该程序首先将所有序列读入内存。FASTA输入可能包含数千万条读段，这并不少见。我有几个Makefile目标，会使用`10_lcsm`目录中的`genseq.py`程序生成带有公共基序的大型FASTA输入供你测试。此程序将所有序列读入内存，对于这个解决方案来说工作得足够好，但通常最佳实践是将大文件视为要读取的数据流，而不是试图将它们全部加载到内存中。

### 解决方案2：使用二分查找加速

如引言所述，此解决方案随着输入规模的增大而增长得慢得多。跟踪程序进度的一种方法是在for循环开头放置一个`print(k)`语句。使用第二个输入文件运行此程序，你会看到它从1000开始倒数，直到78才达到正确的*k*值。

每次减1倒数太慢了。如果你的朋友让你猜一个1到1,000之间的数字，你不会从1,000开始，然后每次猜小1，而你的朋友一直说“太高了”。猜500要快得多（对你们的友谊也更好）。如果你的朋友选了453，他们会说“太高了”，那么你明智地选择250。他们回答“太低了”，于是你继续在上次的高值和低值之间取中间值，直到找到正确答案。这就是*二分查找*，它是从排序值列表中快速找到目标值位置的好方法。

为了更好地理解这一点，我在`10_lcsm`目录中包含了一个名为`binsearch.py`的程序：

```
$ ./binsearch.py -h
usage: binsearch.py [-h] -n int -m int

Binary Search

optional arguments:
  -h, --help            show this help message and exit
  -n int, --num int     The number to guess (default: None)
  -m int, --max int     The maximum range (default: None)
```

以下是程序的相关部分。如果你愿意，可以阅读参数定义的源代码。`binary_search()`函数是递归的，类似于第4章中斐波那契数列的一个版本。请注意，搜索值必须排序，二分查找才能工作，而`range()`函数提供了这一点：

```python
def main() -> None:
    args = get_args()
    nums = list(range(args.maximum + 1))
    pos = binary_search(args.num, nums, 0, args.maximum)
    print(f'Found {args.num}!' if pos > 0 else f'{args.num} not present.')
```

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

-   决定何时退出递归的基准情况。
-   中点是使用整数除法计算出的 high 和 low 之间的中间值。
-   如果元素在中间，则返回中点。
-   检查中点的值是否大于目标值。
-   搜索较小的值。
-   搜索较大的值。
-   未找到该值。

我包含了一些打印信息，这样在使用之前的数字运行时，你可以看到 low 和 high 如何在 10 步内最终收敛到目标数字：

```
$ ./binsearch.py -n 453 -m 1000
  0 1000
  0 499
250 499
375 499
438 499
438 467
453 467
453 459
453 455
453 453
Found 453!
```

只需八次迭代就能确定该数字不存在：

```
$ ./binsearch.py -n 453 -m 100
0 100
51 100
76 100
89 100
95 100
98 100
100 100
101 100
453 not present.
```

二分查找可以告诉我一个值是否出现在值列表中，但这并不完全是我的问题。虽然我相当确定在大多数数据集中至少会有一个 2-mer 或 1-mer 是共有的，但我包含了一个没有任何共有序列的文件：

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

如果存在一个可接受的 *k* 值，那么我需要找到 *最大* 值。我决定使用二分查找来为 *爬山* 搜索找到一个起点，以找到最大值。首先我将展示 `main()` 函数，然后我会分解其他函数：

```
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

-   获取序列列表作为字符串。
-   找到最短序列的长度。
-   使用 seqs 输入部分应用 `common_kmers()` 函数。
-   使用二分查找为给定函数找到一个起点，其中 k 的最低值为 1，最大值为最短序列长度。
-   检查二分查找是否找到了有用的结果。
-   初始化候选值列表。
-   使用二分查找的结果开始爬山。
-   检查使用此 k 值是否存在共有的 k-mers。
-   如果存在，随机选择一个并添加到候选列表中。
-   如果没有共有的 k-mers，则跳出循环。
-   选择长度最长的候选序列。
-   告知用户没有答案。

虽然前面的代码中有很多需要解释的地方，但我想强调对 `max()` 的调用。我之前展示过这个函数会返回列表中的最大值。通常你可能会认为这适用于数字列表：

```
>>> max([4, 2, 8, 1])
8
```

在前面的代码中，我想找到列表中最长的字符串。我可以使用 `map()` 函数将 `len()` 函数应用于每个元素来找到它们的长度：

```
>>> seqs = ['A', 'CC', 'GGGG', 'TTT']
>>> list(map(len, seqs))
[1, 2, 4, 3]
```

这表明第三个序列 `GGGG` 是最长的。`max()` 函数接受一个可选的 `key` 参数，这是一个在比较之前应用于每个元素的函数。如果我使用 `len()` 函数，那么 `max()` 就能正确识别出最长的序列：

```
>>> max(seqs, key=len)
'GGGG'
```

让我们看看我是如何修改 `binary_search()` 函数以适应我的需求的：

```
def binary_search(f: Callable, low: int, high: int) -> int:
    """ Binary search """
    hi, lo = f(high), f(low)
    mid = (high + low) // 2

    if hi and lo:
        return high

    if not hi and lo:
        return binary_search(f, low, mid)

    if hi and not lo:
        return binary_search(f, mid, high)

    return -1
```

-   该函数接受另一个函数 `f` 以及 `low` 和 `high` 值作为参数。
-   使用 k 的最高值和最低值调用该函数。
-   找到 k 的中点值。
-   如果 high 和 low 值都有结果，则返回最高的 k。
-   如果 high k 没有找到结果但 low k 找到了，则递归调用该函数，在 k 的较低值范围内搜索。
-   如果 low k 没有找到结果但 high k 找到了，则递归调用该函数，在 k 的较高值范围内搜索。
-   返回 -1 表示未找到该值。

这是我为此编写的测试：

```
def test_binary_search() -> None:
    """ Test binary_search """

    seqs1 = ['GATTACA', 'TAGACCA', 'ATACA']
    f1 = partial(common_kmers, seqs1)
    assert binary_search(f1, 1, 5) == 2

    seqs2 = ['GATTACTA', 'TAGACTCA', 'ATACTA']
    f2 = partial(common_kmers, seqs2)
    assert binary_search(f2, 1, 6) == 3
```

-   这些是我一直在使用的序列，它们有三个共有的 2-mers。
-   定义一个函数来查找第一组序列中的 k-mers。
-   搜索找到 $k$ 为 2，这是正确答案。
-   与之前相同的序列，但现在有一个共有的 3-mer。
-   搜索找到 $k$ 为 3。

与之前的二分查找不同，我的版本不会（必然）返回 *精确* 的答案，只是一个不错的起点。如果对于任何大小的 $k$ 都没有共有序列，那么我会告知用户：

```
$ ./solution2_binary_search.py tests/inputs/none.fa
No common subsequence.
```

如果存在共有序列，这个版本运行速度明显更快——可能快 28 倍。

```
$ hyprfine -L prg \n./solution1_kmers_functional.py,./solution2_binary_search.py \n'{prg} tests/inputs/2.fa'
Benchmark #1: ./solution1_kmers_functional.py tests/inputs/2.fa
  Time (mean ± σ):      40.686 s ±  0.443 s    [User: 35.208 s, System: 6.042 s]
  Range (min … max):    40.165 s … 41.349 s    10 runs

Benchmark #2: ./solution2_binary_search.py tests/inputs/2.fa
  Time (mean ± σ):       1.441 s ±  0.037 s    [User: 1.903 s, System: 0.255 s]
  Range (min ... max):     1.378 s ... 1.492 s     10 runs

Summary
  './solution2_binary_search.py tests/inputs/2.fa' ran
    28.24 ± 0.79 times faster than './solution1_kmers_functional.py
    tests/inputs/2.fa'
```

当我从最大 *k* 值开始搜索并向下迭代时，我是在对所有可能的值进行 *线性* 搜索。这意味着搜索时间与值的数量 *n* 成正比（线性增长）。相比之下，二分查找的增长率是 log *n*。通常使用 *大 O* 表示法来讨论算法的运行时间增长，所以你可能会看到二分查找被描述为 O(log *n*)，而线性搜索是 O(*n*)——后者要糟糕得多。

## 进一步探索

-   与第 9 章的建议一样，添加一个汉明距离选项，允许在决定共有的 k-mer 时存在指定数量的差异。

## 复习

-   K-mers 可用于寻找序列的保守区域。
-   列表的列表可以使用 `itertools.chain()` 组合成一个单一的列表。
-   二分查找可用于已排序的值，比线性搜索列表更快地找到一个值。
-   爬山法是最大化函数输入的一种方法。
-   `min()` 和 `max()` 的 `key` 选项是一个在比较值之前应用于这些值的函数。

# 第 11 章. 寻找蛋白质基序：获取数据和使用正则表达式

我们已经花了很多时间来寻找序列基序。正如 [Rosalind MPRT 挑战](https://rosalind.info/problems/mprt/) 中所描述的，蛋白质中共享或保守的序列意味着共享的功能。在这个练习中，我需要识别包含 N-糖基化基序的蛋白质序列。程序的输入是一个蛋白质 ID 列表，将用于从 [UniProt 网站](https://www.uniprot.org/) 下载序列。在演示了如何手动和程序化地下载数据之后，我将展示如何使用正则表达式和编写手动解决方案来查找该基序。

你将学到：

-   如何从互联网获取数据
-   如何编写正则表达式来查找 N-糖基化基序
-   如何手动查找 N-糖基化基序

## 开始

此程序的所有代码和测试都位于 `11_mprt` 目录中。首先，将第一个解决方案复制到程序 `mprt.py`：检查用法：

```
$ cd 11_mprt
$ cp solution1_regex.py mprt.py
```

## 在命令行下载序列文件

首要任务是获取蛋白质序列。每个蛋白质的UniProt信息可以通过将蛋白质ID代入URL（统一资源定位符）`http://www.uniprot.org/uniprot/{uniprot_id}`来查找。我将修改程序以打印此字符串：

```python
def main() -> None:
    args = get_args()
    for prot_id in map(str.rstrip, args.file):
        print(f'http://www.uniprot.org/uniprot/{prot_id}')
```

你现在应该会看到如下输出：

```
$ ./mprt.py tests/inputs/1.txt
http://www.uniprot.org/uniprot/A2Z669
http://www.uniprot.org/uniprot/B5ZC00
http://www.uniprot.org/uniprot/P07204_TRBM_HUMAN
http://www.uniprot.org/uniprot/P20840_SAG1_YEAST
```

将第一个URL粘贴到你的网页浏览器中并查看该页面。这里有大量数据，全部以人类可读的格式呈现。向下滚动到序列部分，你应该能看到203个氨基酸。如果必须解析这个页面来提取序列，那将非常糟糕。幸运的是，我可以在URL后附加`.fasta`来获取序列的FASTA文件。

在向你展示如何使用Python下载序列之前，我认为你应该知道如何使用命令行工具来完成此操作，因为你会发现这是一项非常有用的技能。从命令行，你可以使用`curl`命令（你可能需要安装它）来下载序列。默认情况下，这会将文件内容打印到标准输出：

```
$ curl https://www.uniprot.org/uniprot/A2Z669.fasta
>sp|A2Z669|CSPLT_ORYSI CASP-like protein 5A2 OS=Oryza sativa subsp. indica OX=39946 GN=OsI_33147 PE=3 SV=1
MRASRPVVHPVEAPPPAALAVAAAAVAVEAGVGAGGGAAAHGGENAQPRGVRMKDPPGAP
GTPGGLGLRLVQAFFAAAALAVMASTDDFPSVSAFCYLVAAAILQCLWSLAVVDIYAL
LVKRSLRNPQAVCIFTIGDGITGTLTLGAACASAGITVLIGNDLNICANNHCASFETATA
MAFISWFALAPSCVLNFWSMASR
```

你可以将其重定向到一个文件：

```
$ curl https://www.uniprot.org/uniprot/A2Z669.fasta > A2Z669.fasta
```

或者使用`-o|--output`选项来命名输出文件：

```
$ curl -o A2Z669.fasta https://www.uniprot.org/uniprot/A2Z669.fasta
```

你也可以使用`wget`（*web get*，可能也需要安装）命令来下载序列文件，如下所示。

```
$ wget https://www.uniprot.org/uniprot/A2Z669.fasta
```

无论你使用哪种工具，你现在应该有一个名为*A2Z669.fasta*的文件，其中包含序列数据：

```
$ cat A2Z669.fasta
>sp|A2Z669|CSPLT_ORYSI CASP-like protein 5A2 OS=Oryza sativa subsp. indica OX=39946 GN=OsI_33147 PE=3 SV=1
MRASRPVVHPVEAPPPAALAVAAAAVAVEAGVGAGGGAAAHGGENAQPRGVRMKDPPGAP
GTPGGLGLRLVQAFFAAAALAVMASTDDFPSVSAFCYLVAAAILQCLWSLSLAVVDIYAL
LVKRSLRNPOAVCIFTIGDGITGTLTLGAACASAGITVLIGNDLNICANNHCASFETATA
MAFISWFALAPSCVLNFWSMASR
```

你可以通过编写一个bash脚本来自动化此过程：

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

echo "Done, see output in "$OUT_DIR"."
```

-   shebang行（#!）应使用env（环境）来查找bash。
-   检查参数数量（$#）是否为1。
-   使用程序的基本名称（$0）打印用法说明。
-   以非零值退出。
-   定义输出目录为*fasta*。注意在bash中，变量赋值时等号两边可以没有空格。
-   如果输出目录不存在，则创建它。
-   将文件中的每一行读入PROT_ID变量。
-   打印当前的蛋白质ID，以便用户知道程序正在运行。
-   通过在双引号内使用变量插值来构造URL。
-   通过组合输出目录和蛋白质ID来构造输出文件名。
-   调用wget并使用`-q`（安静）标志将URL获取到输出文件中。
-   这会从第一个位置参数（$1）读取每一行，该参数是输入文件名。
-   让用户知道程序已完成以及在哪里可以找到输出。

我可以这样运行它：

```
$ ./fetch_fasta.sh tests/inputs/1.txt
A2Z669
B5ZC00
P07204_TRBM_HUMAN
P20840_SAG1_YEAST
Done, see output in "fasta".
```

现在应该有一个 *fasta* 目录，其中包含四个 FASTA 文件。编写 mprt.py 程序的一种方法是先使用类似这样的方式获取所有输入文件，然后将 FASTA 文件作为参数提供。这是生物信息学中非常常见的模式，编写这样的 shell 脚本是记录你如何获取分析数据的好方法。务必始终将此类程序提交到你的源代码仓库，并考虑添加一个名为 *fasta* 的 Makefile 目标，该目标左对齐，后跟冒号，下一行的命令缩进一个制表符：

```
fasta:
	./fetch_fasta.sh tests/inputs/1.txt
```

现在你应该能够通过 `make fasta` 来自动化获取数据的过程。通过编写程序接受输入文件作为参数，而不是硬编码，我可以使用这个程序和多个 Makefile 目标来自动化下载许多不同数据集的过程。可复用性万岁。

## 使用 Python 下载序列文件

我现在将把 bash 工具翻译成 Python。从前面的程序可以看出，获取每个序列文件涉及几个步骤。我不希望这成为 main() 的一部分，因为它会使程序变得混乱，所以我将为此编写一个函数：

```
def fetch_fasta(fh: TextIO, fasta_dir: str) -> List[str]:
    """ Fetch the FASTA files into the download directory """

    return []
```

1.  该函数将接受一个用于蛋白质 ID 的文件句柄和一个下载目录名，并将返回已下载文件的列表。确保在导入中添加 `typing.List`。
2.  目前返回一个空列表。

我想这样调用它：

```
def main() -> None:
    args = get_args()
    files = fetch_fasta(args.file, args.download_dir)
    print('\n'.join(files))
```

运行你的程序，确保它编译通过且不打印任何内容。现在添加以下 Python 代码来获取序列。你需要导入 `os`、`sys` 和 `requests`（一个用于发出网络请求的库）：

```
def fetch_fasta(fh: TextIO, fasta_dir: str) -> List[str]:
    """ Fetch the FASTA files into the download directory """

    if not os.path.isdir(fasta_dir): ①
        os.makedirs(fasta_dir)

    files = [] ②
    for prot_id in map(str.rstrip, fh): ③
        fasta = os.path.join(fasta_dir, prot_id + '.fasta') ④
        if not os.path.isfile(fasta): ⑤
            url = f'http://www.uniprot.org/uniprot/{prot_id}.fasta' ⑥
            response = requests.get(url) ⑦
            if response.status_code == 200: ⑧
                print(response.text, file=open(fasta, 'wt')) ⑨
            else:
                print(f'Error fetching "{url}": {response.status_code}"',
                      file=sys.stderr) ⑩
                continue ⑪

        files.append(fasta) ⑫

    return files ⑬
```

1.  如果输出目录不存在，则创建它。
2.  初始化返回的文件名列表。
3.  从文件中读取每个蛋白质 ID。
4.  通过组合输出目录和蛋白质 ID 来构造输出文件名。
5.  检查文件是否已存在。
6.  构造 FASTA 文件的 URL。
7.  对文件发出 *GET* 请求。
8.  响应代码 200 表示成功。
9.  将响应的文本写入输出文件。
10. 向 STDERR 打印一条警告，说明无法获取文件。
11. 跳过并继续下一次迭代。
12. 将文件追加到返回列表中。
13. 返回现在存在于本地的文件。

该逻辑几乎完全镜像了 bash 程序的逻辑。如果你再次运行程序，应该会有一个包含四个文件的 *fasta* 目录，并且程序应该打印出已下载文件的名称：

```
$ ./mprt.py tests/inputs/1.txt
fasta/A2Z669.fasta
fasta/B5ZC00.fasta
fasta/P07204_TRBM_HUMAN.fasta
fasta/P20840_SAG1_YEAST.fasta
```

## 编写正则表达式以查找基序

Rosalind 页面指出：

> 为了允许其不同形式的存在，蛋白质基序用简写表示如下：*[XY]* 表示 *X* 或 *Y*，*{X}* 表示除 *X* 以外的任何氨基酸。例如，*N*-糖基化基序写作 *N{P}[ST]{P}*。

[Prosite 网站](https://prosite.expasy.org/) 是一个蛋白质结构域、家族和功能位点的数据库。[N-糖基化基序的详细信息](https://prosite.expasy.org/PS00001) 显示了 *共识模式* *N-{P}-[ST]-{P}* 的类似约定。这两种模式都非常接近图 11-1 中所示的正则表达式。

![](img/ad36d6023e719f42771e26fc2ec1679b_356_0.png)

图 11-1. 用于 N-糖基化蛋白质基序的正则表达式。

在正则表达式中，N 表示字面字符 N。[ST] 是一个字符类，表示字符 S 或 T。它与我在第 5 章编写的用于查找 G 或 C 的正则表达式 [GC] 相同。

[^P] 是一个 *取反* 字符类，这意味着它将匹配任何 *不是 P* 的字符。

有些人（好吧，主要是我）喜欢使用有限状态机（FSM）的表示法来表示正则表达式，例如图 11-2 中所示的那个。想象模式从左侧进入。它首先需要找到字母 *N* 才能进入下一步。接下来可以是任何不是字母 *P* 的字符。之后，图中有两条通过字母 *S* 或 *T* 的替代路径，之后必须再次跟一个非 P 字符。如果模式到达双圆圈，则匹配成功。

![](img/ad36d6023e719f42771e26fc2ec1679b_357_0.png)

*图 11-2. 用于识别 N-糖基化基序的有限状态机（FSM）的图形描述。*

在第 8 章中，我指出了使用正则表达式查找重叠文本时的一个问题。在第一个测试文件中没有这种情况，但我用来解决问题的另一个数据集确实有两个重叠的基序。让我在 REPL 中演示一下：

```
>>> import re
>>> regex = re.compile('N[^P][ST][^P]')
```

> **注意**

我在这里使用 `re.compile()` 函数来强制正则表达式引擎解析模式并创建必要的内部代码以进行匹配。这类似于像 C 这样的编译语言使用人类可以编辑和阅读的源代码，然后转换为计算机可以直接执行的机器代码。进行此转换的时间在使用 `re.compile()` 时只发生一次，而像 `re.search()` 这样的函数必须在每次调用时重新编译正则表达式。

以下是蛋白质序列 *P07204_TRBM_HUMAN* 的相关部分，该序列在第一个和第二个位置都具有该模式（见图 11-3）。`re.findall()` 函数显示只找到了从第一个位置开始的模式：

```
>>> seq = 'NNTSYS'
>>> regex.findall(seq)
['NNTS']
```

![](img/ad36d6023e719f42771e26fc2ec1679b_358_0.png)

与第 8 章一样，解决方案是将正则表达式包装在先行断言中，而先行断言本身需要包装在捕获括号中：

```
>>> regex = re.compile('(?=(N[^P][ST][^P]))')
>>> regex.findall(seq)
['NNTS', 'NTSY']
```

我需要知道匹配的位置，这可以从 `re.finditer()` 获得。它将返回一个 `re.Match` 对象列表，每个对象都有一个 `match.start()` 函数，该函数将返回匹配起始位置的零偏移索引。我需要加一以使用基于 1 的计数来报告位置：

```
>>> [match.start() + 1 for match in regex.finditer(seq)]
[1, 2]
```

这应该足以让你解决剩下的问题。继续编写代码，直到通过所有测试。务必从 Rosalind 站点下载一个数据集，并验证解决方案在那里也能通过测试。看看你是否也能编写一个不使用正则表达式的版本。回去研究 FSM 模型，并思考如何在 Python 中表达这些想法。

## 解决方案

我将提供两种解决此问题的变体。第一种使用正则表达式查找基序，第二种设想如何在一个不存在正则表达式的可怕、荒凉的知识荒原中解决这个问题。

### 解决方案 1：使用正则表达式

以下是我使用正则表达式的最终解决方案。确保为此导入 `re` 和 `Bio.SeqIO`：

```
def main():
    args = get_args()
    files = fetch_fasta(args.file, args.download_dir) ❶
    regex = re.compile('(?=(N[^P][ST][^P]))') ❷

    for file in files: ❸
        prot_id, _ = os.path.splitext(os.path.basename(file)) ❹
        if recs := list(SeqIO.parse(file, 'fasta')): ❺
            if matches := list(regex.finditer(str(recs[0].seq))): ❻
```

print(prot_id) ⑦
print(*[match.start() + 1 for match in matches]) ⑧

1.  获取给定文件中蛋白质ID对应的序列文件。将文件放入指定的下载目录。
2.  编译用于匹配N-糖基化基序的正则表达式。
3.  遍历这些文件。
4.  从文件的基名中获取蛋白质ID，并分离出文件扩展名。
5.  尝试从FASTA文件中检索序列记录。应该只有一条记录。
6.  将第一条记录的序列从`Seq`对象强制转换为字符串，然后尝试查找该基序的所有匹配项。
7.  打印蛋白质ID。
8.  打印所有匹配项，并将索引调整为基于1的计数。

在这个解决方案中，我使用了`os.path.basename()`和`os.path.splitext()`函数。我经常使用它们，所以我想确保你完全理解它们的功能。我第一次介绍`os.path.basename()`是在第2章。这个函数会从一个可能包含目录的路径中返回仅文件名部分：

```python
>>> import os
>>> basename = os.path.basename('fasta/B5ZC00.fasta')
>>> basename
'B5ZC00.fasta'
```

`os.path.splitext()`函数会将文件名分解为扩展名之前的部分和扩展名本身：

```python
>>> os.path.splitext(basename)
('B5ZC00', '.fasta')
```

> **注意**
> 文件扩展名仅仅是人类的约定。它们对操作系统来说毫无意义。FASTA文件的扩展名有很多约定，包括*.fasta*、*.fa*、*.fna*（用于核酸）和*.faa*（用于氨基酸）。你可以给FASTA文件加上任何你喜欢的扩展名，或者不加任何扩展名。仅仅因为一个文件有类似FASTA的扩展名，并不一定意味着它*实际上*就是一个FASTA文件。*买者自负*。

在前面的代码中，我不需要扩展名，所以我将其赋值给变量`_`（下划线），这是一个表示我不打算使用该值的约定。我也可以使用列表切片来只获取函数返回的第一个元素：

```python
>>> os.path.splitext(basename)[0]
'B5ZC00'
```

## 解决方案2：编写手动解决方案

如果我要为生产环境编写这样的程序，我肯定会使用正则表达式来查找基序。不过，在这个场景下，我想挑战自己，找到一个手动解决方案。和往常一样，我想编写一个函数来封装这个想法，所以我先写出函数框架：

```python
def find_motif(text: str) -> List[int]: ❶
    """ 在文本中查找模式 """

    return [] ❷
```

❶ 该函数将接受一些文本，并返回一个整数列表，表示基序在文本中出现的位置。

❷ 目前，返回空列表。

拥有一个函数的最大好处是可以编写测试，将我期望匹配和失败的示例编码进去：

```python
def test_find_motif() -> None:
    """ 测试 find_pattern """

    assert find_motif('') == [] ❶
    assert find_motif('NPTX') == [] ❷
    assert find_motif('NXTP') == [] ❸
    assert find_motif('NXSX') == [0] ❹
    assert find_motif('ANXTX') == [1] ❺
    assert find_motif('NNTSYS') == [0, 1] ❻
    assert find_motif('XNNTSYS') == [1, 2] ❼
```

❶ 确保函数在给定空字符串时不会做一些愚蠢的事情，比如抛出异常。
❷ 这应该失败，因为第二个位置是P。
❸ 这应该失败，因为第四个位置是P。
❹ 这应该在字符串开头找到基序。
❺ 这应该在字符串非开头位置找到基序。
❻ 这应该在字符串开头找到重叠的基序。
❼ 这应该在字符串非开头位置找到重叠的基序。

我可以将这些函数添加到我的`mprt.py`程序中，并对该源代码运行`pytest`，以确保测试*如预期般失败*。现在我需要编写能通过这些测试的`find_motif()`代码。我决定再次使用k-mer，所以我将引入第9章和第10章中的`find_kmers()`函数（当然还有测试，但这里省略）：

```python
def find_kmers(seq: str, k: int) -> List[str]:
    """ 在字符串中查找k-mer """

    n = len(seq) - k + 1
    return [] if n < 1 else [seq[i:i + k] for i in range(n)]
```

由于基序长度为4个字符，我可以使用这个函数来查找序列中所有的4-mer：

```python
>>> from solution2_manual import find_kmers
>>> seq = 'NNTSYS'
>>> find_kmers(seq, 4)
['NNTS', 'NTSY', 'TSYS']
```

我还需要它们的位置。我在第8章介绍的`enumerate()`函数将提供序列中项目的索引和值：

```python
>>> list(enumerate(find_kmers(seq, 4)))
[(0, 'NNTS'), (1, 'NTSY'), (2, 'TSYS')]
```

我可以在迭代时像这样解包每个位置和k-mer：

```python
>>> for i, kmer in enumerate(find_kmers(seq, 4)):
...     print(i, kmer)
...
0 NNTS
1 NTSY
2 TSYS
```

取第一个k-mer，*NNTS*。测试这种模式的一种方法是手动检查每个索引：

```python
>>> kmer = 'NNTS'
>>> kmer[0] == 'N' and kmer[1] != 'P' and kmer[2] in 'ST' and kmer[3] != 'P'
True
```

我知道前两个k-mer应该匹配，这得到了证实：

```python
>>> for i, kmer in enumerate(find_kmers(seq, 4)):
...     kmer[0] == 'N' and kmer[1] != 'P' and kmer[2] in 'ST' and kmer[3] != 'P'
...
True
True
False
```

虽然有效，但这很繁琐。我至少想把这个代码隐藏在一个函数中：

```python
def is_match(s: str) -> bool:
    return s[0] == 'N' and s[1] != 'P' and s[2] in 'ST' and s[3] != 'P'
```

这使得代码更具可读性：

```python
>>> for i, kmer in enumerate(find_kmers(seq, 4)):
...     print(i, kmer, is_match(kmer))
...
0 NNTS True
1 NTSY True
2 TSYS False
```

我只想要匹配的k-mer。我可以使用我在第5章和第6章展示的带守卫的if表达式来编写这个：

```python
>>> kmers = list(enumerate(find_kmers(seq, 4)))
>>> [i for i, kmer in kmers if is_match(kmer)]
[0, 1]
```

或者使用我在第9章展示的`starfilter()`函数：

```python
>>> from iteration_utilities import starfilter
>>> list(starfilter(lambda i, s: is_match(s), kmers))
[(0, 'NNTS'), (1, 'NTSY')]
```

我只想要每个元组的第一个元素，所以我可以使用`map()`来选择它们：

```python
>>> matches = starfilter(lambda i, s: is_match(s), kmers)
>>> list(map(lambda t: t[0], matches))
[0, 1]
```

值得一提的是，Haskell大量使用元组，因此在prelude中包含了两个方便的函数：`fst()`用于获取2-元组的第一个元素，`snd()`用于获取第二个。请确保为此代码导入`typing.Tuple`：

```python
def fst(t: Tuple[Any, Any]) -> Any:
    return t[0]

def snd(t: Tuple[Any, Any]) -> Any:
    return t[1]
```

有了这些函数，我可以像这样消除`starfilter()`：

```python
>>> list(map(fst, filter(lambda t: is_match(snd(t)), kmers)))
[0, 1]
```

注意，如果我尝试使用我展示过几次的`filter()/starmap()`技术，会有一个非常微妙的bug：

```python
>>> from itertools import starmap
>>> list(filter(None, starmap(lambda i, s: i if is_match(s) else None,
kmers)))
[1]
```

它只返回第二个匹配项。为什么？这是由于使用`None`作为`filter()`的谓词。根据`help(filter)`，如果[该]函数为`None`，则返回为真的项目。在第1章中，我介绍了真值和假值的概念。布尔值`True`和`False`实际上分别由整数值1和0表示；因此，实际数字0（无论是int还是float）在技术上是False，这意味着任何非零数字都不是False，或者可以说是真值。Python会在布尔上下文中评估许多数据类型，以决定它们是真值还是假值。空字符串、列表和字典都是假值，因此这些类型的任何非空实例都是真值。

在这种情况下，使用`None`作为`filter()`的谓词会导致它移除数字0：

```python
>>> list(filter(None, [1, 0, 2]))
[1, 2]
```

> **注意**
> 我是从Perl和JavaScript转向Python的，这两种语言在不同上下文中也会默默地强制转换值，所以我对这种行为并不感到惊讶。如果你来自像C或Haskell这样类型更严格的语言，这可能会非常困扰。我经常觉得，如果你确切地知道自己在做什么，Python是一门非常强大的语言。这是一个很高的标准，因此在编写Python时，大量使用类型和测试极其重要。

最终，我觉得列表推导式是最容易阅读的。以下是我编写手动识别蛋白质基序函数的方式：

```python
def find_motif(text: str) -> List[int]:
    """ 在文本中查找模式 """

    def is_match(s: str) -> bool: ❶
        return s[0] == 'N' and s[1] != 'P' and s[2] in 'ST' and s[3] != 'P'

    kmers = list(enumerate(find_kmers(text, 4))) ❷
    return [i for i, kmer in kmers if is_match(kmer)] ❸
```

❶ 手动识别N-糖基化基序。

## 进一步探索

- 真核生物线性基序数据库示例提供了正则表达式，用于查找定义蛋白质功能位点的基序。

编写一个程序，在给定的FASTA文件集中搜索任何模式的任何出现。

## 复习

- 你可以使用像`curl`和`wget`这样的命令行工具从互联网获取数据。有时为此类任务编写shell脚本是合理的，有时则最好使用像Python这样的语言来编码。
- 正则表达式可以找到N-糖基化基序，但有必要将其包装在前瞻断言和捕获括号中以找到重叠的匹配项。
- 手动找到N-糖基化基序是可能的，但并不容易。
- 当你需要将文件名与扩展名分开时，`os.path.splitext()`很有用。
- 文件扩展名是约定，可能不可靠。

# 第12章 从蛋白质推断mRNA：列表的乘积与归约

如[Rosalind mRNA挑战](https://rosalind.info/problems/mrna/)中所述，本程序的目标是逆向工程所有可能产生给定蛋白质序列的mRNA字符串。我希望通过尝试生成可能被特定模式匹配的所有字符串，来展示我能够反转正则表达式的作用。我将展示如何创建数字和列表的乘积，以及如何将任何值列表*归约*为单个值。

你将学习：

- 如何使用`itertools.product()`创建值的组合
- 如何使用`functools.reduce()`函数创建用于乘法的`product()`函数
- 如何使用Python的`%`取模运算符
- 什么是幺半群
- 如何通过交换键和值来反转字典

## 开始

你应该在仓库的`12_mrna`目录中工作。首先将第一个解决方案复制到程序`mrna.py`：

```
$ cd 12_mrna/
$ cp solution1_dict.py mrna.py
```

像往常一样，首先检查用法：

```
$ ./mrna.py -h
usage: mrna.py [-h] [-m int] protein

Inferring mRNA from Protein

positional arguments:
  protein            Input protein or file ❶

optional arguments:
  -h, --help         show this help message and exit
  -m int, --modulo int  Modulo value (default: 1000000) ❷
```

❶ 必需的位置参数是蛋白质序列或包含蛋白质序列的文件。

❷ 取模选项默认为1,000,000。

使用Rosalind示例*MA*运行程序，并验证其产生数字12：

```
$ ./mrna.py MA
12
```

程序还将读取序列的输入文件。第一个输入文件有一个长度为998个残基的序列，结果应为448832：

```
$ ./mrna.py tests/inputs/1.txt
448832
```

使用你关心的任何其他输入运行程序，并执行测试。当你满意地理解了程序应该如何工作时，重新开始：

```
$ new.py -fp 'Infer mRNA from Protein' mrna.py
Done, see new script "mrna.py".
```

按照用法中描述的定义参数。*蛋白质*可以是字符串或文件名，但我选择将参数建模为字符串。如果用户提供文件，我将读取内容并将其传递给程序，正如我在第3章中首次演示的那样：

```
class Args(NamedTuple):
    """ Command-line arguments """
    protein: str ❶
    modulo: int ❷

def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Infer mRNA from Protein',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('protein', ❶
                        metavar='protein',
                        type=str,
                        help='Input protein or file')

    parser.add_argument('-m', ❷
                        '--modulo',
                        metavar='int',
                        type=int,
                        default=1000000,
                        help='Modulo value')

    args = parser.parse_args()

    if os.path.isfile(args.protein): ❸
        args.protein = open(args.protein).read().rstrip()

    return Args(args.protein, args.modulo)
```

❶ 必需的蛋白质参数应该是一个字符串，可以是文件名。

❷ 取模选项是一个整数，默认为1,000,000。

❸ 如果蛋白质参数命名了一个现有文件，则从文件中读取蛋白质序列。

更改你的`main()`以打印蛋白质序列：

```
def main() -> None:
    args = get_args()
    print(args.protein)
```

验证你的程序可以从命令行或文件打印蛋白质：

```
$ ./mrna.py MA
MA
$ ./mrna.py tests/inputs/1.txt | wc -c
998
```

你的程序应该通过前两个测试，但第三个测试会失败。

## 创建列表的乘积

当输入是*MA*时，你的程序应该打印响应12。这是什么意思？它是可能产生此蛋白质序列的mRNA字符串的数量，如图12.1所示。氨基酸*M*由一个mRNA密码子序列（*AUG*）编码，而*A*有四个可能的密码子（*GCA*、*GCC*、*GCG*、*GCU*），终止密码子有三个（*UAA*、*UAG*、*UGA*）。这三组的乘积是1 × 4 × 3 = 12。

| | | |
|---|---|---|
| M | AUG | AUG, GCA, UAA<br>AUG, GCA, UAG<br>AUG, GCA, UGA |
| A | GCA<br>GCC<br>GCG<br>GCU | AUG, GCC, UAA<br>AUG, GCC, UAG<br>AUG, GCC, UGA<br>AUG, GCG, UAA<br>AUG, GCG, UAG<br>AUG, GCG, UGA<br>AUG, GCU, UAA<br>AUG, GCU, UAG<br>AUG, GCU, UGA |
| Stop | UAA<br>UAG<br>UGA | AUG, GCU, UAA<br>AUG, GCU, UAG<br>AUG, GCU, UGA |

图12-1. 可能产生蛋白质序列MA的所有密码子的乘积。

我可以在REPL中使用itertools.product()函数创建密码子的笛卡尔积来生成此列表：

```
>>> from itertools import product
>>> from pprint import pprint
>>> codons = [['AUG'], ['GCA', 'GCC', 'GCG', 'GCU'], ['UAA', 'UAG', 'UGA']]
>>> combos = list(product(*codons))
>>> pprint(combos)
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

此乘积的长度为12：

```
>>> len(combos)
12
```

随着输入蛋白质序列长度的增长，可能的组合数量将变得极其庞大，因此问题期望答案是这个原始数字对1,000,000取模的结果。例如，第一个输入文件中998个氨基酸蛋白质的组合数约为8.98 × 10^29。取模运算返回一个数除以另一个数的余数。例如，5 mod 2 = 1，因为5 = (2 × 2) + 1。Python有`%`运算符来计算取模：

## 解决方案

我将介绍三种解决方案，它们的主要区别在于用于表示RNA翻译信息的字典结构。

### 解决方案1：使用字典表示RNA密码子表

在第一个解决方案中，我使用了第7章解决方案中的RNA密码子表，来找出编码每个氨基酸的密码子数量：

```python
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

我想遍历蛋白质序列*MA*加上终止密码子*中的每个氨基酸，以找出所有编码它们的密码子：

```python
>>> protein = 'MA'
>>> for aa in protein + '*':
...     print(aa, [c for c, res in c2aa.items() if res == aa])
...
M ['AUG']
A ['GCA', 'GCC', 'GCG', 'GCU']
* ['UAA', 'UAG', 'UGA']
```

前面代码中的列表推导式功能非常强大，它结合了使用`map()`和`filter()`的操作，而后者我认为可读性要差得多：

```python
>>> for aa in protein + '*':
...     codons = map(lambda t: t[0], filter(lambda t: t[1] == aa,
...                                        c2aa.items()))
...     print(aa, list(codons))
...
M ['AUG']
A ['GCA', 'GCC', 'GCG', 'GCU']
* ['UAA', 'UAG', 'UGA']
```

在引言中，我展示了密码子的实际组合，但对于给定的氨基酸，我只需要密码子的*数量*：

```python
>>> possible = [
...     len([c for c, res in codon_to_aa.items() if res == aa])
...     for aa in protein + '*'
... ]
>>> possible
[1, 4, 3]
```

答案是这些值的乘积。在第5章中，我展示了Python有一个内置的`sum()`函数，它会返回一个数字列表的和：

```python
>>> sum(possible)
8
```

这可能会让你认为也有一个`product()`函数。可惜，并没有；然而，这给了我们一个机会来讨论将一系列值*归约*为单个值。这实际上就是`sum()`函数对数字1、4和3所做的操作。首先我将1 + 4相加得到5，然后将5 + 3相加得到8。如果我将+改为*，那么我就得到了乘积，结果是12，如图12-2所示。

## 求和

## 求积

![](img/ad36d6023e719f42771e26fc2ec1679b_378_0.png)

![](img/ad36d6023e719f42771e26fc2ec1679b_378_1.png)

图12-2. 使用加法和乘法对数字列表进行归约。

这就是归约一个值列表背后的思想，而这正是`functools.reduce()`函数帮助我们完成的。这是另一个高阶函数，就像`filter()`和`map()`以及我一直在使用的其他函数一样，但有一个重要的区别：`lambda`函数将接收*两个*参数而不是一个。文档实际上展示了如何编写`sum()`：

```
reduce(...)
    reduce(function, sequence[, initial]) -> value

    Apply a function of two arguments cumulatively to the items of a
    sequence,
    from left to right, so as to reduce the sequence to a single
    value.
    For example, **reduce(lambda x, y: x+y, [1, 2, 3, 4, 5])**
    calculates
    ((((1+2)+3)+4)+5) .  If initial is present, it is placed before
    the items
    of the sequence in the calculation, and serves as a default when
    the
    sequence is empty.
```

以下是我如何使用它：

```python
>>> from functools import reduce
>>> reduce(lambda x, y: x + y, possible)
8
```

要创建乘积，我可以将加法改为乘法：

```python
>>> reduce(lambda x, y: x * y, possible)
12
```

## 幺半群

值得一提的是，一个同质的数字或字符串列表可以被视为一个*幺半群*，这是一种代数结构，具有一个结合性的二元运算和一个单位元。对于加法下的数字列表，二元运算是+，单位元是0。也就是说，单位元是任何在运算下组合都不会改变值的值。因为0 + *n* = *n*，所以0是加法的单位元，并且是`reduce()`函数的*initial*参数的合适值：

```python
>>> reduce(lambda x, y: x + y, [1, 2, 3, 4], 0)
10
```

它也是对空数字列表求和时的合适返回值：

```python
>>> reduce(lambda x, y: x + y, [], 0)
0
```

在乘法下，运算符是*，单位元是1，因为1 * *n* = *n*：

```python
>>> reduce(lambda x, y: x * y, [1, 2, 3, 4], 1)
24
```

空列表的乘积是1，所以这是`reduce()`的正确初始值：

```python
>>> reduce(lambda x, y: x * y, [], 1)
1
```

字符串列表在连接操作下也使用+，结果是一个新字符串：

```python
>>> reduce(lambda x, y: x + y, ['M', 'A'], '')
'MA'
```

字符串的单位元是空字符串：

```python
>>> reduce(lambda x, y: x + y, [], '')
''
```

这与将空列表传递给`str.join()`时返回的值相同：

```python
>>> ''.join([])
''
```

甚至列表本身也是幺半群。它们可以使用+运算符或`operator.concat()`进行组合，单位值是空列表：

```python
>>> reduce(operator.concat, [['A'], ['list', 'of'], ['values']], [])
['A', 'list', 'of', 'values']
```

请注意，这些单位值被用作`collections.defaultdict()`函数的默认值。也就是说，`defaultdict(int)`初始化为0，`defaultdict(str)`使用空字符串，而`defaultdict(list)`使用空列表。

像这样的幺半群可以通过逐步应用*结合性二元运算*来归约为单个值，因此得名`reduce()`函数。如果你对这类理论感兴趣，你可能会想进一步了解Haskell编程语言和*范畴论*领域。

请注意，Python有一个`id()`函数，它会“返回对象的标识”，这是Python中值的唯一数字表示，类似于内存地址，因此与幺半群的单位元完全不同。

我可以使用`reduce()`来编写我自己的`product()`函数：

```python
def product(xs: List[int]) -> int: ❶
    """ 返回乘积 """

    return reduce(lambda x, y: x * y, xs, 1) ❷
```

+   ❶ 返回整数列表的乘积。
❷ 使用`functools.reduce()`函数逐步相乘这些值。

这是我编写的测试：

```python
def test_product() -> None:
    """ 测试 product """

    assert product([]) == 1
    assert product([4]) == 4
    assert product([1, 2, 3, 4]) == 24
```

最终答案是这些数字的乘积对给定参数取模。以下是我如何将所有内容整合在一起：

```python
def main() -> None:
    args = get_args()
    codon_to_aa = { ❶
        'AAA': 'K', 'AAC': 'N', 'AAG': 'K', 'AAU': 'N', 'ACA': 'T',
        'ACC': 'T', 'ACG': 'T', 'ACU': 'T', 'AGA': 'R', 'AGC': 'S',
        'AGG': 'R', 'AGU': 'S', 'AUA': 'I', 'AUC': 'I', 'AUG': 'M',
        'AUU': 'I', 'CAA': 'Q', 'CAC': 'H', 'CAG': 'Q', 'CAU': 'H',
        'CCA': 'P', 'CCC': 'P', 'CCG': 'P', 'CCU': 'P', 'CGA': 'R',
        'CGC': 'R', 'CGG': 'R', 'CGU': 'R', 'CUA': 'L', 'CUC': 'L',
        'CUG': 'L', 'CUU': 'L', 'GAA': 'E', 'GAC': 'D', 'GAG': 'E',
        'GAU': 'D', 'GCA': 'A', 'GCC': 'A', 'GCG': 'A', 'GCU': 'A',
        'GGA': 'G', 'GGC': 'G', 'GGG': 'G', 'GGU': 'G', 'GUA': 'V',
```

## 解决方案二：反转键值

对于下一个解决方案，我决定反转RNA密码子字典的键和值，使得唯一的氨基酸成为键，而值则是密码子的列表。掌握如何像这样翻转字典很方便，但这仅在值唯一的情况下有效。例如，我可以创建一个查找表，将DNA碱基如 *A* 或 *T* 映射到它们的名称：

```
>>> base_to_name = dict(A='adenine', G='guanine', C='cytosine',
...                     T='thymine')
>>> base_to_name['A']
'adenine'
```

如果我想反转它，以便从名称映射到碱基，我可以使用 `dict.items()` 来获取键/值对：

```
>>> list(base_to_name.items())
[('A', 'adenine'), ('G', 'guanine'), ('C', 'cytosine'), ('T',
'thymine')]
```

然后通过 `reversed()` 映射这些对来翻转它们，最后将结果传递给 `dict()` 函数以创建一个字典：

```
>>> dict(map(reversed, base_to_name.items()))
{'adenine': 'A', 'guanine': 'G', 'cytosine': 'C', 'thymine': 'T'}
```

然而，如果我在第一个解决方案的RNA密码子表上尝试这个，我会得到这个：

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

你可以看到我丢失了大部分密码子。实际上只有 *M* 和 *W* 各有一个密码子。其他的都怎么了？在创建字典时，Python会用最新的值覆盖键的任何现有值。例如，在原始表中，*UUG* 是为 *L* 指定的最后一个值，所以留下的就是那个值。请记住这个反转字典键/值的技巧，并确保值是唯一的。

值得一提的是，如果我真的需要这样做，我会使用 `collections.defaultdict()`：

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

这是我在以下解决方案中使用的数据结构：

```
def main():
    args = get_args()
    aa_to_codon = {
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
        'Y': ['UAC', 'UAU'],
        '*': ['UAA', 'UAG', 'UGA'],
    }
    possible = [len(aa_to_codon[aa]) for aa in args.protein + '*']
    print(product(possible) % args.modulo)
```

1.  使用残基作为键，密码子作为值来表示字典。
2.  找出蛋白质序列中每个氨基酸加上终止密码子所对应的密码子数量。
3.  计算乘积 *对* 模值取模。

## 解决方案三：编码最小信息

之前的解决方案编码的信息比找到解决方案所需的要多。由于我只需要编码给定氨基酸的密码子*数量*，而不是实际的列表，我可以改为创建这个查找表：

```
>>> codons = {
...     'A': 4, 'C': 2, 'D': 2, 'E': 2, 'F': 2, 'G': 4, 'H': 2, 'I': 3,
...     'K': 2, 'L': 6, 'M': 1, 'N': 2, 'P': 4, 'Q': 2, 'R': 6, 'S': 6,
...     'T': 4, 'V': 4, 'W': 1, 'Y': 2, '*': 3,
... }
```

列表推导式将返回乘积所需的数字：

```
>>> [codons.get(aa) for aa in 'MA*']
[1, 4, 3]
```

这可以用 `map()` 更简洁地表示：

```
>>> list(map(codons.get, 'MA*'))
[1, 4, 3]
```

从而得到这段代码：

```
def main():
    args = get_args()
    codons = {
        'A': 4, 'C': 2, 'D': 2, 'E': 2, 'F': 2, 'G': 4, 'H': 2, 'I': 3,
        'K': 2, 'L': 6, 'M': 1, 'N': 2, 'P': 4, 'Q': 2, 'R': 6, 'S': 6,
        'T': 4, 'V': 4, 'W': 1, 'Y': 2, '*': 3,
    }
    print(product(map(codons.get, args.protein + '*')) % args.modulo)
```

1.  编码每个氨基酸的密码子数量。
2.  找出输入序列的密码子组合的乘积 *对* 模值取模。

## 进一步探索

从某种意义上说，我通过创建所有可能的匹配字符串，反转了正则表达式匹配的概念。也就是说，能够产生蛋白质 *MA* 的12种模式如下：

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

本质上，我可以尝试利用这些信息来创建一个统一的正则表达式。这可能不容易甚至不可能，但这个想法可能有助于我们为蛋白质找到基因组来源。例如，前两个序列的区别在于它们的最后一个碱基。A和G之间的交替可以用字符类 [AG] 表示：

```
AUGGCAUAA
+ AUGGCAUAG
----------
AUGGCAUA[AG]
```

你能编写一个工具，将许多正则表达式模式组合成一个吗？

## 回顾

- `itertools.product()` 将创建输入可迭代对象的笛卡尔积。
- `functools.reduce()` 是一个高阶函数，提供了一种从可迭代对象中逐步组合元素对的方法。
- Python的 `%` 取模运算符将返回除法后的余数。
- 同质的数字和字符串列表可以通过加法、乘法和连接等幺半群操作归约为单个值。
- 具有唯一值的字典可以通过翻转键和值来反转。

# 第13章 限制性酶切位点：使用、测试和共享代码

如 [Rosalind REVP 挑战](http://rosalind.info/problems/revp/) 所述，大多数限制性酶的目标是*反向回文*形式，这意味着它们是与其反向互补序列相等的序列。例如，DNA序列 `GCATGC` 的反向互补序列就是它本身：

```
>>> from Bio import Seq
>>> Seq.reverse_complement('GCATGC') == 'GCATGC'
True
```

通常，这些限制性酶的长度在4到12个核苷酸之间。本练习的目标是找到DNA序列中每个假定的限制性酶的位置。解决这个问题的代码可能非常复杂，但清晰地理解一些函数式编程技术有助于创建一个简短而优雅的解决方案。我将探讨 `map()`、`zip()` 和 `enumerate()`，以及许多经过测试的小函数。

你将学到：

- 如何找到反向回文
- 如何创建模块来共享通用函数
- 关于 `PYTHONPATH` 环境变量

## 开始

本练习的代码和测试位于`13_revp`目录中。首先，将解决方案复制为程序`revp.py`：

```
$ cd 13_revp
$ cp solution1_zip_enumerate.py revp.py
```

查看使用说明：

```
$ ./revp.py -h
usage: revp.py [-h] FILE

Locating Restriction Sites

positional arguments:
  FILE        Input FASTA file

optional arguments:
  -h, --help  show this help message and exit
```

唯一的参数是一个位置参数，即FASTA文件。

查看第一个测试输入文件。其内容与Rosalind页面上的示例完全相同：

```
$ cat tests/inputs/1.fa
>Rosalind_24
TCAATGCATGCGGGTCTATATGCAT
```

使用此输入运行程序，并验证你看到的输出与Rosalind页面上显示的预期输出一致：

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

运行测试以验证程序是否通过，然后重新开始：

```
$ new.py -fp 'Locating Restriction Sites' revp.py
Done, see new script "revp.py".
```

以下是定义程序参数的一种方法：

```
class Args(NamedTuple):
    file: TextIO ❶
```

```
# ---------------------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Locating Restriction Sites',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', ❷
                        help='Input FASTA file',
                        metavar='FILE',
                        type=argparse.FileType('rt'))

    args = parser.parse_args()

    return Args(args.file)
```

❶ 唯一的参数是一个文件句柄。

❷ 定义一个必须是可读文本文件的参数。

让`main()`函数现在打印输入文件名：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

手动验证程序将产生正确的用法，拒绝无效文件，并打印有效输入的名称：

```
$ ./revp.py tests/inputs/1.fa
tests/inputs/1.fa
```

运行pytest，你应该会发现通过了前两个测试。现在你已准备好编写程序的主体部分。

## 使用k-mer查找所有子序列

第一步是从FASTA输入文件中读取序列。我知道在这个练习中，文件中只会有一条记录，因此将整个文件读入内存是安全的。通常更明智的做法是将记录视为惰性流，依赖迭代器按需检索数据：

```
>>> from Bio import SeqIO
>>> fh = open('tests/inputs/1.fa')
>>> seqs = [str(rec.seq) for rec in SeqIO.parse(fh, 'fasta')]
>>> seqs
['TCAATGCATGCGGGTCTATATGCAT']
```

我需要找到所有长度在4到12个碱基之间的序列。这听起来像是k-mer的又一个用武之地，所以我将再次引入第9章中的`find_kmers()`函数：

```
>>> def find_kmers(seq, k):
...     n = len(seq) - k + 1
...     return [] if n < 1 else [seq[i:i + k] for i in range(n)]
...
```

我可以使用`range()`生成4到12之间的所有数字，记住结束位置不包含在内，所以我必须到13。由于每个k值都有许多k-mer，我将打印k的值以及找到的k-mer数量：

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

我在第3章中展示了许多查找反向互补序列的方法，结论是`Bio.Seq.reverse_complement()`可能是最简单的方法。首先找到所有12-mer：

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

无论哪种方式，你都应该得到12个反向互补序列：

```
>>> revc
['CGCATGCATTGA', 'CCGCATGCATTG', 'CCCGCATGCATT', 'ACCCGCATGCAT',
 'GACCCGCATGCA', 'AGACCCGCATGC', 'TAGACCCGCATG', 'ATAGACCCGCAT',
 'TATAGACCCGCA', 'ATATAGACCCGC', 'CATATAGACCCG', 'GCATATAGACCC',
 'TGCATATAGACC', 'ATGCATATAGAC']
```

## 整合所有内容

你应该已经具备完成此挑战所需的一切。首先，将所有k-mer与其反向互补序列配对，找出那些相同的，并打印它们的位置。你可以用for循环遍历它们，或者考虑使用我们在第6章首次看到的`zip()`函数来创建配对。这是一个有趣的挑战，我相信在阅读我的版本之前，你就能想出一个可行的解决方案。

## 解决方案

我将展示三种查找限制性酶切位点的变体，它们越来越依赖函数来隐藏程序的复杂性。

### 解决方案1：使用zip和enumerate函数

在我的第一个解决方案中，我首先使用`zip()`将k-mer和反向互补序列配对。假设k为4：

```
>>> seq = 'TCAATGCATGCGGGTCTATATGCAT'
>>> kmers = find_kmers(seq, 4)
>>> revc = list(map(Seq.reverse_complement, kmers))
>>> pairs = list(zip(kmers, revc))
```

我还需要知道配对的位置，这可以通过`enumerate()`获得。如果我检查这些配对，我看到其中一些（4, 6, 16, 17, 和 20）是相同的：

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

我可以使用带条件的列表推导式来找到所有配对相同的位置：

```
>>> [pos + 1 for pos, pair in enumerate(pairs) if pair[0] == pair[1]]
[5, 7, 17, 18, 21]
```

在第11章中，我介绍了`fst()`和`snd()`函数，用于从二元组中获取第一个或第二个元素。我想在这里使用它们，这样我就不必使用索引来访问元组。我还继续使用前几章中的`find_kmers()`函数。看来是时候将这些函数放入一个单独的模块中，以便我可以根据需要导入它们，而不是复制它们。

如果你检查`common.py`模块，你会看到这些函数及其测试。我可以运行pytest来确保它们全部通过：

```
$ pytest -v common.py
============================= test session starts =============================
...
common.py::test_fst PASSED [ 33%]
common.py::test_snd PASSED [ 66%]
common.py::test_find_kmers PASSED [100%]

============================== 3 passed in 0.01s ==============================
```

因为`common.py`在当前目录中，我可以从中导入任何我喜欢的函数：

```
>>> from common import fst, snd
>>> [pos + 1 for pos, pair in enumerate(pairs) if fst(pair) == snd(pair)]
[5, 7, 17, 18, 21]
```

## PYTHONPATH

你也可以将可重用代码的模块放入一个在所有项目中共享的目录中。你可以使用PYTHONPATH环境变量来指示Python应查找模块的其他目录的位置。根据PYPATH文档，它将：

> 增加模块文件的默认搜索路径。格式与shell的PATH相同：一个或多个由os.pathsep（例如Unix上的冒号或Windows上的分号）分隔的目录路径名。不存在的目录会被静默忽略。

在关于`$PATH`的附录中，我建议你将二进制文件和脚本安装到像`$HOME/.local/bin`这样的位置，并使用类似`$HOME/.bashrc`的东西将你的PATH设置为包含此目录。同样，我建议你定义一个位置来共享通用的Python函数和模块，并将你的PYTHONPATH设置为包含此位置。

以下是我如何在第一个解决方案中融入这些想法：

```
def main() -> None:
    args = get_args()
    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')]:
        seq = seqs[0]

        for k in range(4, 13):
            kmers = find_kmers(seq, k)
            revc = list(map(Seq.reverse_complement, kmers))

            for pos, pair in enumerate(zip(kmers, revc)):
                if fst(pair) == snd(pair):
                    print(pos + 1, k)

    else:
        sys.exit(f'"{args.file.name}" contains no sequences.')
```

## 方案二：使用 operator.eq 函数

虽然我喜欢 `fst()` 和 `snd()` 函数，并且想强调如何共享模块和函数，但我正在重复实现 `operator.eq()` 函数。我最初在第 6 章介绍了这个模块，用于使用 `operator.ne()`（不等于）函数，我也在其他地方使用了 `operator.le()`（小于或等于）和 `operator.add()` 函数。

我可以像这样重写前面方案的一部分：

```python
for pos, pair in enumerate(zip(kmers, revc)):
    if operator.eq(*pair): ❶
        print(pos + 1, k)
```

❶ 使用 `==` 运算符的函数式版本来比较这对元素。注意需要解包这对元素，将元组扩展为其两个值。

我更喜欢使用带守卫的列表推导式来压缩这段代码：

```python
def main() -> None:
    args = get_args()

    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file,
        'fasta')]:
        seq = seqs[0]

        for k in range(4, 13):
            kmers = find_kmers(seq, k)
            revc = map(Seq.reverse_complement, kmers)
            pairs = enumerate(zip(kmers, revc))

            for pos in [pos + 1 for pos, pair in pairs if
                operator.eq(*pair)]: ❶
                print(pos, k)

    else:
        sys.exit(f'"{args.file.name}" contains no sequences.')
```

❶ 使用守卫进行相等性比较，并在列表推导式内修正位置。

## 方案三：编写 revp 函数

在这个最终方案中，我应该编写一个 `revp()` 函数并创建一个测试。这将使程序更具可读性，也更容易将此函数移至类似 `common.py` 的模块中，以便在其他项目中共享。

像往常一样，我设想了函数的签名：

```python
def revp(seq: str, k: int) -> List[int]:
    """ Return positions of reverse palindromes """

    return []
```

❶ 我想传入一个序列和一个 $k$ 的大小，并获取找到给定大小的反向回文的位置列表。

❷ 目前返回空列表。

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

如果我将这些添加到我的 `revp.py` 程序中并运行 `pytest revp.py`，我会看到测试如预期般失败。现在我可以填充代码：

```python
def revp(seq: str, k: int) -> List[int]:
    """ Return positions of reverse palindromes """

    kmers = find_kmers(seq, k)
    revc = map(Seq.reverse_complement, kmers)
    pairs = enumerate(zip(kmers, revc))
    return [pos + 1 for pos, pair in pairs if operator.eq(*pair)]
```

如果我再次运行 pytest，我应该会得到一个通过的测试。`main()` 变得更具可读性：

```python
def main() -> None:
    args = get_args()

    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')]:
        seq = seqs[0]
        for k in range(4, 13): ❶
            for pos in revp(seq, k): ❷
                print(pos, k) ❸
    else:
        sys.exit(f'"{args.file.name}" contains no sequences.')
```

❶ 遍历每个 *k* 值。
❷ 遍历在序列中找到的每个大小为 *k* 的反向回文。
❸ 打印反向回文的位置和大小。

请注意，可以在列表推导式中使用多个迭代器。我可以像这样将两个 for 循环合并为一个：

```python
for k, pos in [(k, pos) for k in range(4, 13) for pos in revp(seq, k)]: ❶
    print(pos, k)
```

❶ 首先迭代 *k* 值，然后使用这些值迭代 `revp()` 值，将两者作为元组返回。

我可能不会使用这种结构。它让我想起了我的老同事乔，他开玩笑说：*如果写起来困难，读起来也应该困难！*

## 测试程序

我想花点时间看看 *tests/revp_test.py* 中的集成测试。前两个测试总是相同的，检查预期程序的存在以及程序在请求时是否会产生一些 *用法* 说明。对于像这个程序一样接受文件作为输入的程序，我包含了一个测试，确保程序拒绝无效文件。我通常还会挑战其他输入，比如在期望整数时传递字符串，以确保参数被拒绝。

在我检查了程序的所有参数都经过验证后，我开始传递良好的输入值，以查看程序是否按预期工作。这要求我使用有效的、已知的输入，并验证程序产生正确的、预期的输出。在这种情况下，我使用 *tests/inputs* 目录中的文件对输入和输出进行编码。例如，输入文件 *1.fa* 的预期输出可以在 *1.fa.out* 中找到：

```
$ ls tests/inputs/
1.fa       1.fa.out  2.fa       2.fa.out
```

以下是第一个输入：

```
$ cat tests/inputs/1.fa
>Rosalind_24
TCAATGCATGCGGGTCTATATGCAT
```

以及预期输出：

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

第二个输入文件比第一个大得多。这在 Rosalind 问题中很常见，因此尝试将输入和输出值作为字面字符串包含在测试程序中会很丑陋。第二个文件的预期输出有 70 行长。

在 *tests/revp_test.py* 中，我编写了一个 `run()` 辅助函数，它接受输入文件的名称，读取预期的输出文件名，并使用输入运行程序以检查输出：

```python
def run(file: str) -> None: ❶
    """ Run the test """

    expected_file = file + '.out' ❷
    assert os.path.isfile(expected_file) ❸

    rv, out = getstatusoutput(f'{PRG} {file}') ❹
    assert rv == 0 ❺

    expected = set(open(expected_file).read().splitlines()) ❻
    assert set(out.splitlines()) == expected ❼
```

❶ 函数接受输入文件的名称。
❷ 输出文件是输入文件的名称加上 *.out*。
❸ 确保输出文件存在。
❹ 使用输入文件运行程序，获取返回值和标准输出。
❺ 确保程序报告运行成功。
❻ 读取预期的输出文件，按行分割内容并创建结果字符串的集合。
❼ 按行分割程序的输出并创建一个集合与预期结果进行比较。集合允许我忽略行的顺序。

这简化了测试。请注意，`INPUT*` 变量在测试顶部声明：

```python
def test_ok1() -> None:
    run(INPUT1)

def test_ok2() -> None:
    run(INPUT2)
```

我鼓励你花些时间阅读每个程序的 `*_test.py` 文件。我希望你能将测试集成到你的开发工作流程中，我相信你可以从我的测试中找到大量可复制的代码，这将为你节省时间。

## 进一步探索

- 编写一个可以识别英语回文的程序，例如 “A man, a plan, a canal — Panama!”。首先创建一个新的代码仓库。在你的测试中使用几个有趣的回文。确保提供不是回文的短语，并验证你的算法也会拒绝它们。将你的代码发布到互联网上，享受编写开源软件带来的名声、荣耀和利润。

## 复习

- 你可以通过将函数放入模块中并根据需要导入它们来重用函数。
- `PYTHONPATH` 环境变量指定了 Python 在查找代码模块时应添加的目录。

# 第14章 寻找开放阅读框

这是我在本书中将要解决的最后一个Rosalind挑战。目标是在一段DNA序列中找到所有可能的开放阅读框（ORFs），同时考虑正向和反向互补链以及移码现象。我喜欢这个问题，因为它汇集了前面许多挑战的内容，包括读取FASTA文件、获取反向互补序列、使用字符串切片、查找k-mer、使用多重for循环/迭代、DNA翻译以及正则表达式。

你将学到：

-   如何将序列截断为长度能被密码子大小整除的片段
-   如何使用`str.find()`和`str.partition()`函数
-   如何使用代码格式、注释和Python的隐式字符串连接来记录正则表达式

## 入门

此挑战的代码、测试和解决方案位于`14_orf`目录中。首先，将第一个解决方案复制到程序`orf.py`：

```
$ cd 14_orf/
$ cp solution1_iterate_set.py orf.py
```

如果你请求使用帮助，你会看到该程序接受一个位置参数，即一个FASTA格式的序列文件：

```
$ ./orf.py -h
usage: orf.py [-h] FILE

Open Reading Frames

positional arguments:
  FILE        Input FASTA file

optional arguments:
  -h, --help  show this help message and exit
```

第一个测试输入文件的内容与Rosalind页面上的示例相同。注意，我在这里将序列文件换行显示了，但在输入文件中它是一行：

```
$ cat tests/inputs/1.fa
>Rosalind_99
AGCCATGTAGCTAACTCAGGTTACATGGGGATGACCCCGCGACTTGGATTAGAGTCTCTTTTGAATAAGCCTGAATGATCCGAGTAGCATCTCAG
```

使用此输入文件运行程序并注意输出。ORFs的顺序无关紧要：

```
$ ./orf.py tests/inputs/1.fa
M
MGMTPRLGLESLL
MLLGSFRLIPKETLIQVAGSSPCNLS
MTPRLGLESLL
```

运行测试套件以确保程序通过测试。当你对程序的预期工作方式满意后，重新开始：

```
$ new.py -fp 'Open Reading Frames' orf.py
Done, see new script "orf.py".
```

此时，你可能不需要帮助来定义单个位置文件参数，但这里是你可用的代码：

```
class Args(NamedTuple):
    file: TextIO
```

```
# --------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Open Reading Frames',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', ❶
                        help='Input FASTA file',
                        metavar='FILE',
                        type=argparse.FileType('rt'))

    args = parser.parse_args()

    return Args(args.file)
```

❶ 定义一个必须是可读文本文件的位置参数。

修改`main()`以打印传入的文件名：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

验证程序打印使用说明，拒绝无效文件，并为有效参数打印文件名：

```
$ ./orf.py tests/inputs/1.fa
tests/inputs/1.fa
```

此时，你的程序应该通过前三个测试。接下来，我将讨论如何让程序找到ORFs。

## 在每个移码中翻译蛋白质

编写一些伪代码来帮助勾勒需要发生的事情可能会有所帮助：

```
def main() -> None:
    args = get_args()

    # If there are DNA sequences in the file:
        # Transcribe the first sequence from DNA to RNA
        # Iterate using the forward and reverse complement of the RNA:
            # Iterate through 0, 1, 2 for frame shifts in this sequence:
                # Translate the frame-shifted RNA into a protein sequence
                # Try to find the ORFs in this protein sequence
    # Else
        # Let the user know the file has no sequences
```

我可以从第13章窃取代码，使用Bio.SeqIO读取序列：

```
def main() -> None:
    args = get_args()

    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')]:
        seq = seqs[0]
        print(seq)
    else:
        sys.exit(f'"{args.file.name}" contains no sequences.')
```

1.  使用列表推导式从文件中读取所有序列。如果没有返回任何序列，if语句将评估一个空列表，该列表为假值。
2.  文件中应该只有一个序列，所以获取第一个。
3.  sys.exit()函数会将消息打印到STDERR，然后以非零值退出程序以指示错误。

我可以运行程序来验证这是否有效：

```
$ ./orf.py tests/inputs/1.fa
AGCCATGTAGCTAACTCAGGTTACATGGGGATGACCCCGCGACTTGGATTAGAGTCTCTTTTGGAATAAGCCTGAATGATCCGAGTAGCATCTCAG
```

有一个*empty.fa*文件，我可以用来确保程序打印错误：

```
$ ./solution1_iterate_set.py tests/inputs/empty.fa
"tests/inputs/empty.fa" contains no sequences.
```

我需要将其转录为RNA，这需要将所有的T改为U。你可以使用第2章中的任何你喜欢的解决方案，只要你的程序现在能打印这个：

```
$ ./orf.py tests/inputs/1.fa
AGCCAUGUAGCUAACUCAGGUUACAUGGGGAUGACCCCGCGACUUGGAUUAGAGUCUCUUUUGGAAUAAGCCUGAAUGAUCCGAGUAGCAUCUCAG
```

接下来，参考第3章，让你的程序打印该序列的正向和反向互补序列：

```
$ ./orf.py tests/inputs/1.fa
AGCCAUGUAGCUAACUCAGGUUACAUGGGGAUGACCCCGCGACUUGGAUUAGAGUCUCUUUUGGAAUAAGCCUGAAUGAUCCGAGUAGCAUCUCAG
CUGAGAUGCUACUCGGAUCAUUCAGGCUUAUUCCAAAAGAGACUCUAAUCCAAGUCGCGGGGUCAUCCCCAUGUAACCUGAGUUAGCUACAUGGCU
```

要实现移码，你可以使用字符串切片从第0、1和2个字符开始读取这些序列。参考第7章找到将此RNA切片翻译成蛋白质序列的代码。如果你使用Biopython来翻译RNA切片，你可能会遇到警告*Partial codon, len(sequence) not a multiple of three. Explicitly trim the sequence or add trailing N before translation. This may become an error in the future.* 创建一个函数将序列截断为能被某个值整除的最近长度可能会有所帮助：

```
def truncate(seq: str, k: int) -> str:
    """ Truncate a sequence to even division by k """

    return ''
```

图14-1显示了对字符串*0123456789*进行移码并将每个结果截断为长度能被3整除的结果。

![](img/ad36d6023e719f42771e26fc2ec1679b_411_0.png)

这里是一个你可以使用的测试：

```
def test_truncate() -> None:
    """ Test truncate """

    seq = '0123456789'
    assert truncate(seq, 3) == '012345678'
    assert truncate(seq[1:], 3) == '123456789'
    assert truncate(seq[2:], 3) == '234567'
```

你的程序现在应该能够打印RNA正向和反向互补链的三个移码的蛋白质翻译，如下所示：

```
$ ./orf.py tests/inputs/1.fa
SHVANSGYMGMT PRLGLESLL E*A*MIRVASQ
AM*LTQVTWG*PRDLD*SLFWNKPE*SE*HL
PCS*LRLHGDDPATWIRVSFGISLNDPSSIS
LRCYSDHSGLFQKRL*SKSRGHPHVT*VSYMA
*DATRIIQAYSKRDSNPSRGVIPM*PELATW
EMLLGSFRLIPKETLIQVAGSSPCNLS*LHG
```

## 在蛋白质序列中寻找ORFs

现在程序可以找到RNA每个移码的所有蛋白质序列，是时候在蛋白质中寻找开放阅读框了。你的代码需要考虑从每个起始密码子*M*到第一个后续终止密码子的每个区间。例如，图14-2显示氨基酸序列*MAMAPR**包含两个起始密码子和一个终止密码子，因此有两个可能的蛋白质*MAMAPR*和*MAPR*。

![](img/ad36d6023e719f42771e26fc2ec1679b_412_0.png)

我决定编写一个名为`find_orfs()`的函数，它将接受一个氨基酸字符串并返回一个ORFs列表：

```
def find_orfs(aa: str) -> List[str]:
    """ Find ORFs in AA sequence """

    return []
```

1.  该函数接受一个氨基酸字符串，并返回一个可能的蛋白质字符串列表。
2.  目前，返回空列表。

这是该函数的一个测试。如果你能实现通过此测试的`find_orfs()`，那么你应该能够通过集成测试：

```
def test_find_orfs() -> None:
    """ Test find_orfs """

    assert find_orfs('') == [] ①
    assert find_orfs('M') == [] ②
    assert find_orfs('*') == [] ③
    assert find_orfs('M*') == ['M'] ④
    assert find_orfs('MAMAPR*') == ['MAMAPR', 'MAPR'] ⑤
    assert find_orfs('MAMAPR*M') == ['MAMAPR', 'MAPR'] ⑥
    assert find_orfs('MAMAPR*MP*') == ['MAMAPR', 'MAPR', 'MP'] ⑦
```

1.  空字符串应不产生ORFs。
2.  单个起始密码子没有终止密码子应不产生ORFs。
3.  单个终止密码子前面没有起始密码子应不产生ORFs。
4.  即使终止密码子之前没有中间碱基，函数也应返回起始密码子。
5.  此序列包含两个ORFs。
6.  此序列也只包含两个ORFs。

此序列包含两个独立部分中的三个开放阅读框。

一旦你能找到每个RNA序列中的所有ORF，就应该将它们收集到一个独立的列表中。我建议你为此使用`set()`。虽然我的解决方案按排序顺序打印ORF，但这并非测试的要求。

你的解决方案将综合运用你已经掌握的许多技能。编写较长程序的技巧在于组合你理解并测试过的小模块。请持续完善你的程序，直到通过所有测试。

## 解决方案

我将提供三种使用两个字符串函数和正则表达式来寻找ORF的解决方案。

### 解决方案1：使用str.index函数

首先，这是我编写的`truncate()`函数，它将在尝试翻译各种移码RNA序列时改进`Bio.Seq.translate()`函数：

```python
def truncate(seq: str, k: int) -> str:
    """ Truncate a sequence to even division by k """

    length = len(seq) ❶
    end = length - (length % k) ❷
    return seq[:end] ❸
```

+   ❶ 找到序列的长度。
❷ 所需子序列的终点是长度减去长度对k取模的结果。
❸ 返回子序列。

接下来，这是一种编写`find_orfs()`函数的方法，它使用`str.index()`函数来查找每个起始*M*密码子后跟一个*终止密码子：

```python
def find_orfs(aa: str) -> List[str]:
    orfs = [] ❶
    while 'M' in aa: ❷
        start = aa.index('M') ❸
        if '*' in aa[start + 1:]: ❹
            stop = aa.index('*', start + 1) ❺
            orfs.append(''.join(aa[start:stop])) ❻
            aa = aa[start + 1:] ❼
        else:
            break ❽

    return orfs
```

+   ❶ 初始化一个列表来存放ORF。
❷ 创建一个循环，在存在起始密码子时进行迭代。
❸ 使用`str.index()`查找起始密码子的位置。
❹ 检查在起始密码子位置之后是否存在终止密码子。
❺ 获取起始密码子之后终止密码子的索引。
❻ 使用字符串切片来获取蛋白质。
❼ 将氨基酸字符串设置为起始密码子位置之后的索引，以查找下一个起始密码子。
❽ 如果没有终止密码子，则退出`while`循环。

以下是我如何将这些想法整合到程序中：

```python
def main() -> None:
    args = get_args()
    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file,
        'fasta')]:
        rna = seqs[0].replace('T', 'U')
        orfs = set()

        for seq in [rna, Seq.reverse_complement(rna)]:
            for i in range(3):
                if prot := Seq.translate(truncate(seq[i:], 3),
                    to_stop=False):
                    for orf in find_orfs(prot):
                        orfs.add(orf)

        print('\n'.join(sorted(orfs)))
    else:
        sys.exit(f'"{args.file.name}" contains no sequences.')
```

+   1. 尝试从输入文件获取序列。
2. 假设为单个DNA序列并将其转录为RNA。
3. 创建一个空集合来存放所有ORF。
4. 遍历RNA的正向和反向互补序列。
5. 遍历移码。
6. 尝试将截断的、移码的RNA翻译成蛋白质序列。
7. 遍历在蛋白质序列中找到的每个ORF。
8. 将ORF添加到集合中以维护唯一列表。
9. 打印排序后的ORF。
10. 通知用户输入文件不包含序列。

### 解决方案2：使用str.partition函数

这是另一种编写`find_orfs()`函数的方法，使用`str.partition()`。此函数将字符串分割为子字符串之前的部分、子字符串本身以及之后的部分。例如，字符串*MAMAPR\*MP\**可以按终止密码子(*)进行分割：

```python
>>> 'MAMAPR*MP*'.partition('*')
('MAMAPR', '*', 'MP*')
```

如果蛋白质序列不包含终止密码子，函数将为第二个和第三个返回值返回空字符串：

```python
>>> 'M'.partition('*')
('M', '', '')
```

在这个版本中，我使用了两个无限循环。第一个循环尝试按终止密码子分割给定的氨基酸序列。如果分割不成功，我就跳出第一个循环。图14-3显示蛋白质序列*MAMAPR\*MP\**包含两个具有起始和终止密码子的部分：

![](img/ad36d6023e719f42771e26fc2ec1679b_418_0.png)

第二个循环检查第一个分割部分，以找到所有以*M*起始密码子开头的子序列。因此，在分割部分*MAMAPR*中，它找到了两个序列*MAMAPR*和*MAPR*。然后代码将氨基酸序列截断到最后一个分割部分*MP\**，重复此操作直到找到所有ORF：

```python
def find_orfs(aa: str) -> List[str]:
    """ Find ORFs in AA sequence """

    orfs = [] ❶
    while True: ❷
        first, middle, rest = aa.partition('*') ❸
        if middle == '': ❹
            break
        last = 0 ❺
        while True: ❻
            start = first.find('M', last) ❼
            if start == -1: ❽
                break
            orfs.append(first[start:]) ❾
            last = start + 1 ❿
        aa = rest ⓫

    return orfs ⓬
```

+   1. 初始化一个列表用于返回ORF。
2. 创建第一个无限循环。
3. 按终止密码子分割氨基酸序列。
4. 如果终止密码子不存在，中间部分将为空，因此跳出外层循环。
5. 设置一个临时变量来记住起始密码子的最后位置。
6. 创建第二个无限循环。
7. 使用`str.find()`方法定位起始密码子的索引。
8. 值-1表示起始密码子不存在，因此退出内层循环。
9. 将从起始索引到末尾的子字符串添加到ORF列表中。
10. 将最后已知位置移动到当前起始位置之后。
11. 将蛋白质序列截断到初始分割的最后一部分。

### 解决方案3：使用正则表达式

在最后这个解决方案中，我将再次指出，正则表达式可能是寻找文本模式最合适的解决方案。此模式总是以*M*开头，我可以使用`re.findall()`函数来查找此蛋白质序列中的四个M：

```python
>>> import re
>>> re.findall('M', 'MAMAPR*MP*M')
['M', 'M', 'M', 'M']
```

一个ORF以*M*开头并延伸到第一个终止密码子。在它们之间，可以有零个或多个非终止密码子，我可以使用排除终止密码子的否定字符类`[^*]`来表示，后跟一个`*`表示前面的模式可以出现*零次或多次*：

```python
>>> re.findall('M[^*]*', 'MAMAPR*MP*M')
['MAMAPR', 'MP', 'M']
```

我需要将终止密码子`*`添加到此模式中。字面星号是一个元字符，因此我可以使用反斜杠进行转义：

```python
>>> re.findall('M[^*]*\*', 'MAMAPR*MP*M')
['MAMAPR*', 'MP*']
```

或者将其放在字符类中，在那里它没有元字符含义：

```python
>>> re.findall('M[^*]*[*]', 'MAMAPR*MP*M')
['MAMAPR*', 'MP*']
```

我可以使用有限状态机图来表示此模式，如图14-4所示。

![](img/ad36d6023e719f42771e26fc2ec1679b_421_0.png)

图14-4. 用于寻找开放阅读框的正则表达式的有限状态机图。

我可以看到这个模式接近有效，但它只找到了三个ORF中的两个，因为第一个与第二个重叠。正如第8章和第11章那样，我可以在模式中包装一个正向先行断言。此外，我将使用括号在ORF周围创建一个捕获组，直到终止密码子：

```python
>>> re.findall('(?=(M[^*]*))[*])', 'MAMAPR*MP*M')
['MAMAPR', 'MAPR', 'MP']
```

以下是使用此模式的`find_orfs()`的一个版本：

```python
def find_orfs(aa: str) -> List[str]:
    """ Find ORFs in AA sequence """

    return re.findall('(?=(M[^*]*))[*])', aa)
```

虽然这通过了`test_find_orfs()`，但这是一个复杂的正则表达式，我每次回来都必须重新学习。另一种编写方式是将正则表达式的每个功能部分放在单独的行上，后跟行尾注释，并依赖Python的隐式字符串连接（首次在第2章中显示）将它们连接成一个字符串。这是我寻找ORF的首选方法：

```python
def find_orfs(aa: str) -> List[str]:
    """ Find ORFs in AA sequence """

    pattern = ( ❶
        '(?='    # start positive look-ahead to handle overlaps
        '('      # start a capture group
        'M'      # a literal M
        '[^*]*'  # zero or more of anything not the asterisk
        ')'      # end the capture group
        '[*]'    # a literal asterisk
        ')'))    # end the look-ahead group

    return re.findall(pattern, aa) ❷
```

+   ❶ 括号将以下行分组，以便Python自动将字符串连接成单个字符串。确保没有逗号，否则Python将创建一个元组。
❷ 使用该模式与re.findall()函数。

这是一个较长的函数，但下次我看到它时会更容易理解。一个缺点是我用来格式化代码的yapf程序会移除注释的垂直对齐，因此我必须手动格式化此部分。尽管如此，我认为拥有更多自文档化的代码是值得的。

## 进一步扩展

扩展程序以处理多个输入文件，将所有唯一的ORF写入指定的输出文件。

## 复习

- `Bio.Seq.translate()` 函数会在输入序列长度不能被3整除时打印警告，因此我编写了一个 `truncate()` 函数来修剪蛋白质序列。
- `str.find()` 和 `str.partition()` 函数各自提供了在字符串中查找子序列的方法。
- 正则表达式仍然是我首选的在文本中查找模式的方法。
- 复杂的正则表达式可以跨多行编写并添加注释，Python 会隐式地将它们连接成一个字符串。

# 第二部分. 其他程序

在本部分的章节中，我将向你展示我编写的几个程序，这些程序捕捉了我反复使用的模式。

# 第15章. Seqmagique：创建和格式化报告

在生物信息学项目中，你经常会发现自己盯着一个充满序列文件的目录，这些文件可能是 FASTA 或 FASTQ 格式。你可能首先想了解文件中序列的分布情况，例如每个文件中有多少条序列，以及序列的平均长度、最小长度和最大长度。你需要知道是否有任何文件损坏——也许它们没有从测序中心完整传输过来——或者是否有任何样本的读段数异常少，这可能表明测序运行不佳需要重做。在本章中，我想介绍使用哈希和 Seqmagick 工具检查序列文件的技术。然后我将编写一个小工具来模拟 Seqmagick 的部分功能，以说明如何创建格式化的文本表格。该程序可作为任何需要处理给定文件集中所有记录并生成汇总统计表的程序的模板。

你将学到：

- 如何安装 seqmagick 工具
- 如何使用 MD5 哈希
- 如何使用 numpy 模块
- 如何模拟文件句柄
- 如何使用 tabulate 和 rich 模块格式化输出表格

### 使用 Seqmagick 分析序列文件

Seqmagick 工具是一个有用的命令行实用程序，用于处理序列文件。通常你可以像这样使用 `pip` 安装此模块：

```
$ python3 -m pip install seqmagick
```

在撰写本书时，由于 Biopython 库的更改，安装可能有点棘手。我在仓库的 *README.md* 文件中包含了详细说明，介绍如何安装一个可用版本。假以时日，`pip` 可能会像安装其他模块一样安装它。

如果你运行 `seqmagick --help`，你会看到该工具提供了许多选项。我只想关注 `info` 子命令。我可以在 *15_seqmagique* 目录中的测试输入 FASTA 文件上运行它，如下所示：

```
$ cd 15_seqmagique
$ seqmagick info tests/inputs/*.fa
name                alignment   min_len max_len avg_len
num_seqs
tests/inputs/1.fa   FALSE       50      50      50.00
1
tests/inputs/2.fa   FALSE       49      79      64.00
5
tests/inputs/empty.fa FALSE     0       0       0.00
0
```

在这个练习中，你将创建一个名为 `seqmagique.py` 的程序来模拟此输出。该程序的目的是提供给定文件集中序列的基本概述，以便你可以发现例如截断或损坏的文件。排队运行一个持续整个周末的 HPC 作业，几天后回来却发现因为一个或多个输入文件不完整而必须重新运行整个分析，这真的非常糟糕。

将解决方案复制到 `seqmagique.py` 并请求使用说明：

```
$ cp solution1.py seqmagique.py
$ ./seqmagique.py -h
usage: seqmagique.py [-h] [-t table] FILE [FILE ...]
```

Argparse Python 脚本

位置参数：
FILE 输入 FASTA 文件 ❶

可选参数：
-h, --help 显示此帮助信息并退出
-t table, --tablefmt table ❷
Tabulate 表格样式（默认：plain）

❶ 程序接受一个或多个输入文件，这些文件应为 FASTA 格式。

❷ 此选项控制输出表格的格式。

在相同的文件上运行此程序，并注意输出几乎相同，只是我省略了 *alignment* 列：

```
$ ./seqmagique.py tests/inputs/*.fa
name min_len max_len avg_len num_seqs
tests/inputs/1.fa 50 50 50.00 1
tests/inputs/2.fa 49 79 64.00 5
tests/inputs/empty.fa 0 0 0.00 0
```

--tablefmt 选项控制输出表格的格式。这是你编写的第一个将值限制为给定列表的程序。要查看实际效果，请使用一个虚假值，如 *foo*：

```
$ ./seqmagique.py -t foo tests/inputs/1.fa
usage: seqmagique.py [-h] [-t table] FILE [FILE ...]
seqmagique.py: error: argument -t/--tablefmt: invalid choice: 'foo'
(choose from 'plain', 'simple', 'grid', 'pipe', 'orgtbl', 'rst',
'mediawiki', 'latex', 'latex_raw', 'latex_booktabs')
```

尝试不同的表格格式，例如 *simple*：

```
$ ./seqmagique.py -t simple tests/inputs/*.fa
name                     min_len  max_len  avg_len  num_seqs
-----------------------  -------  -------  -------  --------
tests/inputs/1.fa              50       50    50.00         1
tests/inputs/2.fa              49       79    64.00         5
tests/inputs/empty.fa           0        0     0.00         0
```

使用其他表格样式运行程序，然后尝试测试套件。接下来，我将讨论为我们的程序获取要分析的数据。

### 使用 MD5 哈希检查文件

大多数基因组学项目的第一步是将序列文件传输到你可以分析它们的某个位置，而防止数据损坏的第一道防线是确保文件被完整复制。文件的来源可能是测序中心或公共存储库，如 GenBank 或序列读段档案库（SRA）。文件可能通过拇指驱动器到达，或者你可能从互联网下载它们。如果是后者，你可能会发现连接中断，导致某些文件被截断或损坏。你如何发现这些类型的错误？

检查文件是否完整的一种方法是将本地文件大小与服务器上的文件大小进行比较。例如，你可以使用 `ls -l` 命令查看文件的 *长* 列表，其中显示了以字节为单位的文件大小。对于大型序列文件，这将是一个非常大的数字，你必须手动比较源文件和目标文件的文件大小，这既繁琐又容易出错。

另一种技术涉及使用文件的 *哈希* 或 *消息摘要*，这是由单向加密算法生成的文件内容签名，该算法为每个可能的输入创建唯一的输出。虽然有许多工具可用于创建哈希，但我将专注于使用 MD5 算法的工具。该算法最初是在密码学和安全的背景下开发的，但研究人员后来发现了许多缺陷，现在它仅适用于验证数据完整性等目的。

在 macOS 上，我可以使用 `md5` 程序从第一个测试输入文件的内容生成一个 128 位的哈希值，如下所示：

```
$ md5 -r tests/inputs/1.fa
c383c386a44d83c37ae287f0aa5ae11d tests/inputs/1.fa
```

我也可以使用 `openssl` 程序：

```
$ openssl md5 tests/inputs/1.fa
MD5(tests/inputs/1.fa)= c383c386a44d83c37ae287f0aa5ae11d
```

在 Linux 上，该程序名为 `md5sum`：

```
$ md5sum tests/inputs/1.fa
c383c386a44d83c37ae287f0aa5ae11d  tests/inputs/1.fa
```

如果我更改输入文件的哪怕一个比特，也会生成不同的哈希值。相反，如果我找到另一个生成相同哈希值的文件，那么这两个文件的内容是相同的。例如，`empty.fa` 文件是我为测试创建的零长度文件，它具有以下哈希值：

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

数据提供者通常会创建一个校验和文件，以便你可以验证数据副本是否完整。我创建了一个 *tests/inputs/checksums.md5* 文件，内容如下：

```
$ cd tests/inputs
$ md5 -r *.fa > checksums.md5
```

其内容为：

```
$ cat checksums.md5
c383c386a44d83c37ae287f0aa5ae11d 1.fa
863ebc53e28fdfe6689278e40992db9d 2.fa
d41d8cd98f00b204e9800998ecf8427e empty.fa
```

md5sum 工具有一个 `--check` 选项，我可以使用它来自动验证文件是否与给定文件中的校验和匹配。macOS 的 md5 工具没有此选项，但你可以使用 **brew install md5sha1sum** 来安装一个功能等效的 md5sum 工具：

```
$ md5sum --check checksums.md5
1.fa: OK
2.fa: OK
empty.fa: OK
```

与手动检查文件大小相比，MD5 校验和提供了更完整、更便捷的数据完整性验证方式。虽然文件摘要并非本练习的直接内容，但我认为在开始任何分析之前，了解如何验证数据的完整性和未损坏性非常重要。

## 入门

本练习应在 *15_seqmagique* 目录中进行。我将像往常一样启动程序：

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
    file: List[TextIO]
    tablefmt: str

def get_args() -> Args:
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Argparse Python script',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', ❶
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        nargs='+',
                        help='Input FASTA file(s)')

    parser.add_argument('-t',
                        '--tablefmt',
                        metavar='table',
                        type=str,
                        choices=[❷
                            'plain', 'simple', 'grid', 'pipe',
                            'orgtbl', 'rst',
                            'mediawiki', 'latex', 'latex_raw',
                            'latex_booktabs'
                        ],
                        default='plain',
                        help='Tabulate table style')

    args = parser.parse_args()

    return Args(args.file, args.tablefmt)
```

1.  定义一个位置参数，用于接收一个或多个可读的文本文件。
2.  定义一个选项，使用 `choices` 将参数值限制在列表中的值，并确保定义一个合理的默认值。

为 `--tablefmt` 使用 `choices` 确实可以省去验证用户输入的大量工作。正如本章引言所示，表格格式选项的错误值将触发有用的错误信息。

修改 `main()` 函数以打印输入文件名：

```
def main() -> None:
    args = get_args()
    for fh in args.file:
        print(fh.name)
```

验证其是否有效：

```
$ ./seqmagique.py tests/inputs/*.fa
tests/inputs/1.fa
tests/inputs/2.fa
tests/inputs/empty.fa
```

目标是遍历每个文件并打印以下信息：

-   name：文件名
-   min_len：最短序列的长度
-   max_len：最长序列的长度
-   avg_len：所有序列的平均长度
-   num_seqs：序列数量

如果你想为我们的程序获取一些真实的输入文件，可以使用 NCBI 的 fastq-dump 工具从研究“北太平洋亚热带环流中的浮游微生物群落”中下载一些 reads：

```
$ fastq-dump --split-3 SAMN00000013
```

`--split-3` 选项将确保双端 reads 被正确拆分为正向/反向/未配对 reads。字符串 SAMN00000013 是该实验中一个样本的登录号。

## 使用 tabulate 格式化文本表格

程序的输出将是一个使用该模块中 `tabulate()` 函数格式化的文本表格。请务必阅读文档：

```
>>> from tabulate import tabulate
>>> help(tabulate)
```

我需要定义表格的表头，并决定使用与 Seqmagick 相同的表头（减去 *alignment* 列）：

```
>>> hdr = ['name', 'min_len', 'max_len', 'avg_len', 'num_seqs']
```

第一个测试文件 *tests/data/1.fa* 只有一个长度为 50 个碱基的序列，因此其各列如下：

```
>>> f1 = ['tests/inputs/1.fa', 50, 50, 50.00, 1]
```

第二个测试文件 *tests/data/2.fa* 有五个序列，长度从 49 到 79 个碱基不等，平均长度为 64 个碱基：

```
>>> f2 = ['tests/inputs/2.fa', 49, 79, 64.00, 5]
```

`tabulate()` 函数期望表格数据以列表的列表形式按位置传递，我可以将表头指定为关键字参数：

```
>>> print(tabulate([f1, f2], headers=hdr))
name                min_len    max_len    avg_len    num_seqs
------------------  ---------  ---------  ---------  ---------
tests/inputs/1.fa          50         50         50          1
tests/inputs/2.fa          49         79         64          5
```

或者，我可以将表头作为数据的第一行，并指明这是表头所在的位置：

```
>>> print(tabulate([hdr, f1, f2], headers='firstrow'))
name                min_len    max_len    avg_len    num_seqs
------------------  ---------  ---------  ---------  ---------
tests/inputs/1.fa          50         50         50          1
tests/inputs/2.fa          49         79         64          5
```

请注意，`tabulate()` 函数的默认表格样式是 *simple*，但我需要 *plain* 格式来匹配 Seqmagick 的输出。使用 `tablefmt` 选项进行设置：

```
>>> print(tabulate([f1, f2], headers=hdr, tablefmt='plain'))
name                min_len    max_len    avg_len    num_seqs
tests/inputs/1.fa          50         50         50          1
tests/inputs/2.fa          49         79         64          5
```

另一点需要注意的是，*avg_len* 列的数据显示为整数值，但应格式化为保留两位小数的浮点数。`floatfmt` 选项控制此格式，其语法类似于我之前展示的 f-string 数字格式化：

```
>>> print(tabulate([f1, f2], headers=hdr, tablefmt='plain',
...                floatfmt='.2f'))
name                min_len    max_len    avg_len    num_seqs
tests/inputs/1.fa          50         50      50.00          1
tests/inputs/2.fa          49         79      64.00          5
```

你的任务是处理每个文件中的所有序列以找到统计数据并打印最终表格。这应该足以让你解决问题。在通过所有测试之前，请不要提前阅读后续内容。

## 解决方案

我将展示两个解决方案，它们都显示文件统计数据，但在输出格式上有所不同。第一个解决方案使用 `tabulate()` 函数创建 ASCII 文本表格，而第二个使用 `rich` 模块创建一个更花哨的表格，肯定能给你的实验室伙伴和 PI 留下深刻印象。

### 解决方案 1：使用 tabulate 格式化

对于我的解决方案，我首先决定编写一个 `process()` 函数来处理每个输入文件。每当我遇到需要处理某个项目列表的问题时，我更喜欢专注于如何处理其中一个项目。也就是说，与其试图找出所有文件的所有统计数据，我首先想弄清楚如何仅针对一个文件找到这些信息。

我的函数需要返回文件名和四个指标：最小/最大/平均序列长度以及序列数量。元组或字典都是不错的数据结构，但我真的更喜欢为此创建一个基于 `NamedTuple` 的类型，这样我就有了一个静态类型的容器，`mypy` 可以进行验证：

```
class FastaInfo(NamedTuple):
    """ FASTA file information """
    filename: str
    min_len: int
    max_len: int
    avg_len: float
    num_seqs: int
```

现在我可以定义一个返回此数据结构的函数。请注意，我使用了 `numpy.mean()` 函数来获取平均长度。numpy 模块提供了许多强大的数学运算来处理数值数据，尤其适用于多维数组和线性代数函数。通常使用别名 `np` 来导入 numpy 模块：

```python
import numpy as np
```

以下是我如何整合这一点：

```python
def process(fh: TextIO) -> FastaInfo: ❶
    """ 处理一个文件 """

    if lengths := [len(rec.seq) for rec in SeqIO.parse(fh, 'fasta')]: ❷
        return FastaInfo(filename=fh.name, ❸
                         min_len=min(lengths), ❹
                         max_len=max(lengths), ❺
                         avg_len=round(np.mean(lengths), 2), ❻
                         num_seqs=len(lengths)) ❼

    return FastaInfo(filename=fh.name, ❽
                     min_len=0,
                     max_len=0,
                     avg_len=0,
                     num_seqs=0)
```

❶ 该函数接受一个文件句柄并返回一个 FastaInfo 对象。

❷ 使用列表推导式从文件句柄读取所有序列。使用 `len()` 函数返回每个序列的长度。

❸ 文件名可通过 `fh.name` 属性获取。

❹ `min()` 函数将返回最小值。

❺ `max()` 函数将返回最大值。

❻ `np.mean()` 函数将返回一组值的平均值。`round()` 函数用于将此浮点值四舍五入到两位有效数字。

❼ 序列的数量就是列表的长度。

❽ 如果没有序列，则所有值都返回零。

一如既往，我想为此编写一个单元测试。由于该函数读取一个文件句柄，这就引出了如何编写此类测试的问题。我应该依赖 *tests/data* 目录中的文件，还是可以以某种方式模拟一个文件句柄？在测试术语中，通常将这些模拟对象和接口描述为 *mocks*。

第一个测试文件如下所示：

```
$ cat tests/inputs/1.fa
>SEQ0
GGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT
```

我可以使用 `io.StringIO()` 函数创建一个行为类似于文件句柄的对象：

```python
>>> f1 = '>SEQ0\nGGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT\n'
>>> fh = io.StringIO(f1)
>>> for line in fh:
...     print(line, end='')
...
>SEQ0
GGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT
```

❶ 这是来自第一个输入文件的数据。
❷ 创建一个模拟文件句柄。
❸ 遍历模拟文件句柄的 *行*。
❹ 打印该行，由于该行包含换行符，因此使用 `end` 参数以避免额外的换行。

不过，这里有一个小问题，因为 `process()` 函数调用 `fh.name` 属性来获取输入文件名，这将引发异常：

```python
>>> fh.name
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: '_io.StringIO' object has no attribute 'name'
```

幸运的是，还有另一种方法可以使用 Python 标准库的 `unittest` 模块创建模拟文件句柄。虽然我几乎在我编写的所有内容中都偏爱 `pytest` 模块，但 `unittest` 模块已经存在很长时间了，是编写和运行测试的另一个强大框架。在这种情况下，我只需要导入 `unittest.mock.mock_open()` 函数。以下是我如何使用第一个测试文件中的数据创建一个模拟文件句柄。我使用 `read_data` 来定义 `fh.read()` 方法将返回的数据：

```python
>>> from unittest.mock import mock_open
>>> fh = mock_open(read_data=f1)()
>>> fh.read()
'>SEQ0\nGGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT\n'
```

请注意，当请求文件句柄的名称时没有异常：

```python
>>> fh.name
<MagicMock name='open().name' id='140349116126880'>
```

虽然我通常将单元测试放在与它们测试的函数相同的模块中，但在这种情况下，我宁愿将其放入一个单独的 `unit.py` 模块中，以保持主程序更简短。我编写了测试来处理空文件、包含一个序列的文件和包含多个序列的文件（这也反映在三个输入测试文件中）。可以推测，如果该函数适用于这三种情况，它应该适用于所有其他情况：

```python
from unittest.mock import mock_open ❶
from seqmagique import process ❷

def test_process() -> None:
    """ 测试 process """

    empty = process(mock_open(read_data='')( ❸
    assert empty.min_len == 0
    assert empty.max_len == 0
    assert empty.avg_len == 0
    assert empty.num_seqs == 0

    one = process(mock_open(read_data='>SEQ0\nAAA')( ❹
    assert one.min_len == 3
    assert one.max_len == 3
    assert one.avg_len == 3
    assert one.num_seqs == 1

    two = process(mock_open(read_data='>SEQ0\nAAA\n>SEQ1\nCCCC')( ❺
    assert two.min_len == 3
    assert two.max_len == 4
    assert two.avg_len == 3.5
    assert two.num_seqs == 2
```

❶ 导入 `mock_open()` 函数。
❷ 导入我正在测试的 `process()` 函数。
❸ 一个模拟的空文件句柄，其所有值都应为零。
❹ 一个包含三个碱基的单序列。
❺ 一个包含两个序列（分别为三个和四个碱基）的文件句柄。

我可以使用 pytest 如下运行此测试：

```
$ pytest -xv unit.py
============================= test session starts =============================
...
unit.py::test_process PASSED
[100%]
============================== 1 passed in 2.55s ==============================
```

## 单元测试放置位置

请注意，前面的 `unit.py` 模块从 `seqmagique.py` 模块导入了 `process()` 函数，因此两个模块需要位于同一目录中。如果我将 `unit.py` 移动到 `tests` 目录，那么 pytest 将会中断。我鼓励你尝试以下操作并注意错误。你应该会收到类似 `ModuleNotFoundError: No module named 'seqmagique'` 的通知：

```
$ cp unit.py tests
$ pytest -xv tests/unit.py
```

如 pytest 文档中所述，我必须按如下方式调用 pytest，以将当前目录添加到 `sys.path`，以便可以找到 `seqmagique.py`：

```
$ python3 -m pytest -xv tests/unit.py
```

将 `unit.py` 放在与其测试的代码相同的目录中稍微方便一些，因为我可以运行更短的 pytest 命令，但将所有测试分组到 `tests` 目录中则更整洁。我通常更喜欢将此模块命名为 `tests/unit_test.py`，这样 pytest 就会自动发现它，而我会使用 make 目标来运行较长的调用。主要我只是想让你意识到组织代码和测试的不同方式以及这些方式可能带来的更大影响。

以下是我如何在 `main()` 中使用我的 `process()` 函数：

```python
def main() -> None:
    args = get_args()
    data = [process(fh) for fh in args.file] ❶
    hdr = ['name', 'min_len', 'max_len', 'avg_len', 'num_seqs'] ❷
    print(tabulate(data, tablefmt=args.tablefmt, headers=hdr,
                   floatfmt='.2f')) ❸
```

❶ 将所有输入文件处理成一个 FastaInfo 对象（元组）列表。
❷ 定义表格标题。
❸ 使用 `tabulate()` 函数打印格式化的输出表格。

要测试此程序，我使用以下输入运行程序：

- 空文件
- 包含一个序列的文件
- 包含两个序列的文件
- 所有输入文件

首先，我使用默认表格样式运行所有这些。然后我需要验证所有 10 种表格样式是否都正确创建。如果我将所有可能的测试输入与所有表格样式组合起来，这将具有很高的 *圈复杂度* —— 参数可以组合的不同方式的数量。

要测试这一点，我首先需要手动验证我的程序是否正常工作。然后我需要为我打算测试的每种组合生成示例输出。我编写了以下 bash 脚本，为给定的输入文件和可能的表格样式组合创建一个 *out* 文件：

```bash
$ cat mk-outs.sh
#!/usr/bin/env bash

PRG="./seqmagique.py" ①
DIR="./tests/inputs" ②
INPUT1="${DIR}/1.fa" ③
INPUT2="${DIR}/2.fa"
EMPTY="${DIR}/empty.fa"

$PRG $INPUT1 > "${INPUT1}.out" ④
$PRG $INPUT2 > "${INPUT2}.out"
$PRG $EMPTY > "${EMPTY}.out"
```

## 方案二：使用 rich 模块进行格式化

在第二个方案中，我想展示一种使用 rich 模块创建输出表格的不同方法，该模块可以跟踪输入文件的处理过程，并生成更美观的输出表格。图 15-1 展示了输出效果的不同之处：

```
$ ./seqmagique_rich.py tests/inputs/*.fa
Working... 100% 0:00:00
```

| 名称 | 最小长度 | 最大长度 | 平均长度 | 序列数 |
|---|---|---|---|---|
| tests/inputs/1.fa | 50 | 50 | 50.0 | 1 |
| tests/inputs/2.fa | 49 | 79 | 64.0 | 5 |
| tests/inputs/empty.fa | 0 | 0 | 0 | 0 |

图 15-1. 使用 rich 模块的进度指示器和输出表格更为美观。

我仍然以相同的方式处理文件，因此唯一的区别在于创建输出。我首先需要导入所需的函数：

```
from rich import box
from rich.console import Console
from rich.progress import track
from rich.table import Table, Column
```

以下是我如何使用这些函数：

```
def main() -> None:
    args = get_args()

    table = Table('Name', Column(header='Min. Len', justify='right'),
                  Column(header='Max. Len', justify='right'),
                  Column(header='Avg. Len', justify='right'),
                  Column(header='Num. Seqs', justify='right'))

    for file in track([process(fh) for fh in args.file]):
        table.add_row(file.filename, str(file.min_len),
                      str(file.max_len),
                      str(file.avg_len), str(file.num_seqs))
    Console().print(table)
```

1.  创建用于存储数据的表格。'Name' 列是一个标准的、左对齐的字符串字段。所有其他列都需要右对齐，因此需要自定义 `Column()` 对象。
2.  使用 `track` 函数遍历每个文件的数据，为用户创建一个进度条。
3.  将文件的统计数据添加到表格中。请注意，所有值都必须是字符串。
4.  将表格打印到控制台。

## 进一步探索

seqmagick 工具还有许多其他有用的选项。请尽可能多地实现你自己的版本。

## 复习

-   seqmagick 工具提供了许多用于检查序列文件的优秀选项。
-   有许多方法可以验证输入文件是否完整且未损坏，从检查文件大小到使用 MD5 哈希等消息摘要。
-   `tabulate` 和 `rich` 模块可以创建数据的文本表格。
-   `numpy` 模块对于许多数学运算非常有用。
-   `io.StringIO()` 和 `unittest.mock.mock_open()` 函数提供了两种在测试中模拟文件句柄的方法。
-   回归测试验证程序是否继续按之前的方式工作。

# 第 16 章. FASTX Grep：创建一个用于选择序列的实用程序

曾经有一位同事让我在一个 FASTQ 文件中查找所有描述或名称匹配 *LSU*（代表 *large subunit*，大亚基）RNA 的序列。虽然可以使用 grep 程序¹ 来解决 FASTQ 文件的这个问题，即查找文件中所有匹配某种模式的行，但用 Python 编写解决方案可以让我创建一个程序，该程序可以扩展以处理其他格式（如 FASTA），以及根据其他标准（如长度或 GC 含量）选择记录。此外，我可以添加选项来更改输出序列格式，并为用户提供便利，例如根据文件扩展名猜测输入文件的格式。

你将学习：

-   关于 FASTQ 文件的结构
-   如何执行不区分大小写的正则表达式匹配
-   关于代码中的 DWIM（Do What I Mean，做我所想）和 DRY（Don't Repeat Yourself，不要重复自己）思想
-   如何使用位运算来组合整数

## 使用 grep 在文件中查找行

grep 程序可以找到文件中所有匹配给定模式的行。如果我在一个 FASTQ 文件中搜索 *LSU*，它会找到两个包含此模式的标题行：

```
$ grep LSU tests/inputs/lsu.fq
@ITSLSUmock2p.ITS_M01380:138:000000000-C9GKM:1:1101:14440:2042 2:N:0
@ITSLSUmock2p.ITS_M01384:138:000000000-C9GKM:1:1101:14440:2043 2:N:0
```

如果目标只是找出有多少个序列包含此字符串，我可以将其通过管道传递给 `wc`（word count）来计算行数：

```
$ grep LSU tests/inputs/lsu.fq | wc -l
2
```

由于我的目标是提取标题中包含子字符串 *LSU* 的序列记录，我需要做更多的工作。只要输入文件是 FASTQ 格式，我仍然可以使用 grep，但这需要更好地理解该格式。

## FASTQ 记录的结构

FASTQ 序列格式是从测序仪接收序列数据的常用方式，因为它包含了每个碱基的序列和质量（*FASTQ* 中的 Q）分数。也就是说，测序仪通常会报告一个碱基以及该碱基正确性的确定性度量。例如，一些测序技术在处理均聚物运行（如包含许多 A 的 poly(A) 运行）时会遇到困难，测序仪可能无法计算出正确的数量。随着读长的增加，许多测序仪对碱基调用的信心也会下降。质量分数是拒绝或截断低质量读段的重要手段。

> **注意**
> 根据测序仪的不同，某些碱基可能难以区分，因此可能会使用我在第 1 章中描述的 IUPAC 代码来报告歧义性，例如 *R* 代表 *A* 或 *G*，或 *N* 代表任何碱基。

FASTQ格式与Rosalind挑战中众多问题所使用的FASTA序列格式有些相似。需要提醒的是，FASTA记录以`>`符号开头，后跟一行标题，用于标识序列并可能包含元数据。序列本身紧随其后，可以分成多行，也可以用一行（可能很长的）文本表示。

相比之下，FASTQ记录必须始终恰好是四行。以下是一个FASTQ记录的示例：

```
@Paramo13_ITS__M01380:138:000000000-C9GKM:1:1101:8813:1878 1:N:0
GGAAGGATCATTACAGAGAACATGCCCTTTGTGGTATATCTCCCACCCTTTGTTTACAATACTTTTTTTC
TT
TTCCTTCCCCTTCTTCTAGTCCTCTTGCCTTTTCCTCTTTTCCTGCCTAAGTTTCCCTAACACTGTTT
TTTATGCTGTCTCATTTCTATACAATAGTTACAAACTTTCTACAACGTATCTCTTGTTTCTTGCTTCTAT
GA
TGTTCTCAGCGACATGCGTTATGTAATGTGAATTTCAGAATTCATTGTATCATCCAATCTTT
+
GGG:@FGFGCFF<@FGGGGGG,C,66<C@F,,,,,<,<@,,6,9,69CC,<E@,
<,,6,,CC6,CC+66
6,,;:,,66:,:4?E,C,,,,,,,
<,,,,,:B,:::,,5,9,5,55:,44,,,,,,55,55,49,6?,9ACA+
4@>,C,3=,8,C,,,8,,6,3,,,33,,6@,,,,,445;3,,5,,,*3,7:;=A;,,54@:,,3,5,,,5
,,
++++5+5++**))8*0))/))++;++331+++3:+3++))1943+31++/7)9)))).//76
```

1.  标题行以`@`符号开头。
2.  序列不能有换行符。我使用`\`来表示长序列的行延续。
3.  第三行以`+`符号开头，有时会重复标题。
4.  第四行包含序列中每个碱基的质量分数，同样没有换行符。

FASTQ标题的结构与FASTA记录中的标题相同，区别在于它以`@`符号开头，而不是`>`。序列标识符通常是`@`之后到第一个空格之前的所有字符。

包含序列的第二行不能包含任何换行符，序列中的每个碱基在第四行都有一个对应的质量值。第四行的质量分数使用字符的ASCII值来编码碱基识别的确定性。这些分数使用ASCII表中首次在第3章介绍的可打印字符表示。

ASCII表中的前32个值是不可打印的控制字符和空格。可打印字符从33开始，先是标点符号，然后是数字。第一个字母`A`直到65才出现，大写字母在小写字母之前。以下是仓库中包含的`asciitbl.py`程序的输出，显示了ASCII表中128个值的序数值：

```
$ ./asciitbl.py
0 NA      26 NA      52 4      78 N      104 h
1 NA      27 NA      53 5      79 O      105 i
2 NA      28 NA      54 6      80 P      106 j
3 NA      29 NA      55 7      81 Q      107 k
4 NA      30 NA      56 8      82 R      108 l
5 NA      31 NA      57 9      83 S      109 m
6 NA      32 SPACE   58 :      84 T      110 n
7 NA      33 !       59 ;      85 U      111 o
8 NA      34 "       60 <      86 V      112 p
9 NA      35 #       61 =      87 W      113 q
10 NA     36 $       62 >      88 X      114 r
11 NA     37 %       63 ?      89 Y      115 s
12 NA     38 &       64 @      90 Z      116 t
13 NA     39 '       65 A      91 [      117 u
14 NA     40 (       66 B      92 \      118 v
15 NA     41 )       67 C      93 ]      119 w
16 NA     42 *       68 D      94 ^      120 x
17 NA     43 +       69 E      95 _      121 y
18 NA     44 ,       70 F      96 `      122 z
19 NA     45 -       71 G      97 a      123 {
20 NA     46 .       72 H      98 b      124 |
21 NA     47 /       73 I      99 c      125 }
22 NA     48 0       74 J      100 d     126 ~
23 NA     49 1       75 K      101 e     127 DEL
24 NA     50 2       76 L      102 f
25 NA     51 3       77 M      103 g
```

查看前面FASTQ记录中的质量行，观察字符如何从开头的高值（如大写字母）变化到末尾的低值（如标点符号和数字）。注意第四行中的`@`和`+`符号代表可能的质量值，因此它们不是表示记录开始或分隔行的元字符。因此，FASTQ记录不能像FASTA记录那样引入换行符来分隔序列和质量行，因为`@`和`+`可能成为行首字符，从而无法找到记录的起始位置。构建FASTQ的唯一合理方法是始终每条记录使用四行，无论行变得多长。再加上那条完全无用的第三行——通常只包含一个`+`符号，有时还会不必要地重复所有标题信息——你就会明白为什么永远不应该让生物学家定义文件格式。

因为FASTQ记录必须是四行，我可以使用`grep`的`-A|--after-context`选项来指定每个匹配项之后的上下文行数：

```
$ grep -A 4 LSU tests/inputs/lsu.fq | head -4
@ITSLSUmock2p.ITS_M01380:138:000000000-C9GKM:1:1101:14440:2042 2:N:0
CAAGTTACTTCCTCTAAATGACCAAGCCTAGTGTAGAACCATGTCGTCAGTGTCAGTCTGAGTGTAGATC
T
CGGTGGTCGCCGTATCATTAAAAAAAAAAATGTAATACTACTAGTAATTATTAATATTATAATTTTGTCT
A
TTAGCATCTTATTATAGATAGAAGATATTATTCATATTTCACTATCTTATACTGATATCAGCTTTATCAG
A
TCACACTCTAGTGAAGATTGTTCTTAACTGAAATTTCCTTCTTCATACAGACACATTAATCTTACCTA
+
EFGGGGGGGGGCGGGGGFCFFFGGGGGFGGGGGGGGGGGFGGGGGGGFGFFFCFGGFFGGGGGGGGGFGG
G
GFGGDG<FD@4@CFFGGGGCFFAFEFEFEG+,9,,,,99,,,5,,49,4,8,4,444,4,4,,,,,,,,,,
,
,,,8,,,,63,,,,,,,,376,3,,,,,,,,8,,,,,,,,,,+++++++++++++++++++3++25+++0*+0+*0+
*
**))0))1/+++*****************.****.********0**********/(,(/.)))))1)).).).
```

只要感兴趣的子串仅出现在标题（即记录的第一行）中，这种方法就有效。如果`grep`在记录的任何其他行中找到匹配项，它将打印该行以及随后的三行，产生无用的垃圾输出。考虑到我希望能够精确控制搜索记录的哪些部分，以及输入文件可能是FASTQ、FASTA或任何其他格式，很快就能明显看出`grep`无法满足我的需求。

## 入门

首先，我将展示我的解决方案是如何工作的，然后我将挑战你实现自己的版本。本练习的所有代码和测试都在仓库的*16_fastx_grep*目录中。首先切换到此目录并将解决方案复制到`fastx_grep.py`：

```
$ cd 16_fastq_grep
$ cp solution.py fastx_grep.py
```

`grep`程序需要两个位置参数：一个模式和一个或多个文件：

```
$ grep -h
usage: grep [-abcDEFGHhIiJLlmnOoqRSsUVvwxZ] [-A num] [-B num] [-C[num]]
	[-e pattern] [-f file] [--binary-files=value] [--color=when]
	[--context[=num]] [--directories=action] [--label] [--line-buffered]
	[--null] [pattern] [file ...]
```

请求`fastx_grep.py`程序的帮助，可以看到它具有类似的接口，因为它需要一个模式和一个或多个输入文件。此外，该程序可以解析不同的输入文件格式，生成各种输出格式，将输出写入文件，并执行不区分大小写的匹配：

```
$ ./fastx_grep.py -h
usage: fastx_grep.py [-h] [-f str] [-O str] [-o FILE] [-i] [-v]
                    PATTERN FILE [FILE ...]

Grep through FASTX files

positional arguments:
  PATTERN            Search pattern
  FILE               Input file(s)

optional arguments:
  -h, --help         show this help message and exit
  -f str, --format str
                     Input file format (default: )
  -O str, --outfmt str
                     Output file format (default: )
  -o FILE, --outfile FILE
                     Output file (default: <_io.TextIOWrapper
                     name='<stdout>' mode='w' encoding='utf-8'>)
  -i, --insensitive  Case-insensitive search (default: False)
  -v, --verbose      Be chatty (default: False)
```

这个程序的参数比第1部分的许多程序更复杂。像往常一样，我喜欢使用`NamedTuple`来建模选项：

```python
from typing import List, NamedTuple, TextIO

class Args(NamedTuple):
    """ Command-line arguments """
    pattern: str
    files: List[TextIO]
    input_format: str
    output_format: str
    outfile: TextIO
    insensitive: bool
    verbose: bool
```

## 1. 要使用的正则表达式
2. 一个或多个输入文件
3. 输入文件的格式（例如，FASTA、FASTQ）
4. 输出文件的格式
5. 输出文件的名称
6. 是否执行不区分大小写的搜索
7. 是否打印进度

以下是我定义程序参数的方式：

```python
def get_args() -> Args:
    """ Get command-line arguments """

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

    parser.add_argument('-v',
                        '--verbose',
                        help='Be chatty',
                        action='store_true')

    args = parser.parse_args()

    return Args(pattern=args.pattern,
                files=args.file,
                input_format=args.format,
                output_format=args.outfmt,
                outfile=args.outfile,
                verbose=args.verbose,
                insensitive=args.insensitive)
```

1.  模式将是一个字符串。
2.  输入必须是可读的文本文件。
3.  使用 `choices` 来约束输入值。默认值将从输入文件扩展名中猜测。
4.  使用 `choices` 约束值，默认使用输入格式。
5.  输出文件将是一个可写的文本文件。默认值是标准输出（STDOUT）。
6.  一个标志，用于指示不区分大小写的搜索。默认值为 False。
7.  一个标志，用于在结束时打印状态。默认值为 False。

如果你运行以下命令在 *lsu.fq* 测试文件中搜索 *LSU*，你应该会看到八行输出，代表两条 FASTQ 记录：

```
$ ./fastx_grep.py LSU tests/inputs/lsu.fq | wc -l
8
```

但是，如果你搜索小写的 *lsu*，你应该看不到任何输出：

```
$ ./fastx_grep.py lsu tests/inputs/lsu.fq | wc -l
0
```

使用 `-i|--insensitive` 标志执行不区分大小写的搜索：

```
$ ./fastx_grep.py -i lsu tests/inputs/lsu.fq | wc -l
8
```

你可以使用 `-o|--outfile` 选项将结果写入文件而不是标准输出，而 `-v|--verbose` 标志将提供摘要状态：

```
$ ./fastx_grep.py -o out.fq -i lsu -v tests/inputs/lsu.fq
1: tests/inputs/lsu.fq
Done, checked 4, wrote 2 to "out.fq".
```

如果你查看 *out.fq* 文件，你会看到它与原始输入一样是 FASTQ 格式。你可以使用 `-O|--outfmt` 选项将其更改为 FASTA 等格式：

```
$ ./fastx_grep.py -O fasta -o out.fa -i lsu -v tests/inputs/lsu.fq
1: tests/inputs/lsu.fq
Done, checked 4, wrote 2 to "out.fa".
```

我可以验证这是否有效：

```
$ head -3 out.fa
>ITSLSUmock2p.ITS_M01380:138:000000000-C9GKM:1:1101:14440:2042 2:N:0
CAAGTTACTTCCTCTAAATGACCAAGCCTAGTGTAGAACCATGTCGTCAGTGTCAGTCTG
AGTGTAGATCTCGGTGGTCGCCGTATCATTAAAAAAAAAATGTAATACTACTAGTAATT
```

请注意，该程序也适用于 FASTA 输入：

```
$ ./fastx_grep.py -o out.fa -i lsu -v tests/inputs/lsu.fa
1: tests/inputs/lsu.fa
Done, checked 2, wrote 2 to "out.fa".
```

运行 **pytest -v** 以查看程序的所有测试，包括猜测文件格式、处理空文件、搜索小写和大写输入（无论是否区分大小写）、写入输出文件、打印详细输出以及写入不同的输出格式。当你认为你理解了程序必须处理的所有选项时，重新开始：

```
$ new.py -fp 'Grep through FASTX files' fastx_grep.py
Done, see new script "fastx_grep.py".
```

## 猜测文件格式

如果你查看上一节中创建的 *out.fa*，你会看到它是 FASTA 格式，与输入格式匹配，但我从未指明输入文件格式。程序会智能地检查输入文件的文件扩展名，并使用表 16-1 中的假设来猜测格式。同样，如果未指定输出格式，则假定输入文件格式是所需的输出格式。这是软件开发中 *DWIM* 原则的一个例子：做我所想（Do What I Mean）。

### 表 16-1. FASTA/Q 文件的常见文件扩展名

| 扩展名 | 格式 |
|---|---|
| fasta | FASTA |
| fa | FASTA |
| fna | FASTA（核苷酸） |
| faa | FASTA（氨基酸） |
| fq | FASTQ |
| fastq | FASTQ |

你的程序同样需要猜测输入文件的格式。我创建了一个 `guess_format()` 函数，它接受一个文件名并返回一个字符串，该字符串为 `fasta` 或 `fastq`。以下是该函数的框架：

```python
def guess_format(filename: str) -> str:
    """ Guess format from extension """

    return ''
```

这是我编写的测试。在定义参数之后，我建议你从这个函数开始。在你的代码通过这个测试之前，不要继续：

```python
def test_guess_format() -> None:
    """ Test guess_format """

    assert guess_format('/foo/bar.fa') == 'fasta'
    assert guess_format('/foo/bar.fna') == 'fasta'
    assert guess_format('/foo/bar.faa') == 'fasta'
    assert guess_format('/foo/bar.fasta') == 'fasta'
    assert guess_format('/foo/bar.fq') == 'fastq'
    assert guess_format('/foo/bar.fastq') == 'fastq'
    assert guess_format('/foo/bar.fx') == ''
```

勾勒出程序应该如何工作可能会有所帮助。请注意，在我的解决方案中，我将所有可选消息打印到标准错误（STDERR）：

```python
def main():
    get the program arguments

    initialize counters for how many sequences I process and take
    for each input file:
        maybe print the file number and name
        guess the input format or complain that it can't be guessed
        figure out the output format from the args or use the input format

        for each record in the input file:
            increment the number of sequences seen
            if the sequence ID or description matches the pattern:
                increment the number of sequences taken
                write the sequence to the output file in the output format

        maybe print a final status of how many sequences were written where
```

例如，我可以在三个输入文件上运行该程序。它检查了六个序列，并将其中四个写入指定的输出文件：

```
$ ./fastx_grep.py -O fasta -o out.fa -i lsu -v tests/inputs/*.f[aq]
1: tests/inputs/empty.fa
2: tests/inputs/lsu.fa
3: tests/inputs/lsu.fq
Done, checked 6, wrote 4 to "out.fa".
```

这是一个复杂的程序，可能需要你相当长的时间才能完成。你的努力是有价值的，所以只需继续编写和运行测试，你也应该阅读测试以了解如何挑战你的程序。

## 解决方案

根据我的经验，这是一个现实复杂的程序，捕捉了我经常编写的许多模式。它从验证和处理一些输入文件开始。我是一个真正懒惰的程序员²，总是希望尽可能少地向我的程序提供信息，所以我很乐意编写一点代码来为我猜测文件格式。我有时想将输出写入文件，有时希望我的程序尽可能安静。为了处理每个选项，我将逻辑封装在一个函数或一行代码中，并使用测试来确保程序在有和没有选项的情况下都能工作。当一切就绪时，我最终得到了一个功能强大且灵活的工具。

## 从文件扩展名猜测文件格式

我将从根据文件扩展名猜测文件格式的函数开始：

```python
def guess_format(filename: str) -> str:
    """ Guess format from extension """

    ext = re.sub('^[.]', '', os.path.splitext(filename)[1]) ❶

    return 'fasta' if re.match('f(ast|a|n)?a$', ext) else 'fastq' if re.match(❷
        'f(ast)?q$', ext) else ''
```

❶ 使用 `os.path.splitext()` 函数获取文件扩展名并移除前导点。

❷ 如果扩展名匹配表 16-1 中 FASTA 文件的模式之一，则返回字符串 "fasta"；如果匹配 FASTQ 模式，则返回 "fastq"；否则返回空字符串。

回想一下，`os.path.splitext()` 将返回文件名的根和扩展名作为一个 2 元组：

```python
>>> import os
>>> os.path.splitext('/foo/bar.fna')
('/foo/bar', '.fna')
```

由于我只对第二部分感兴趣，我可以使用 `_` 将元组的第一个成员赋值给一个临时变量：

```
>>> _, ext = os.path.splitext('/foo/bar.fna')
>>> ext
'.fna'
```

或者，我选择通过索引元组来仅选择扩展名：

```
>>> ext = os.path.splitext('/foo/bar.fna')[1]
>>> ext
'.fna'
```

由于我不想要开头的点，我可以使用字符串切片来移除它，但这对我来说看起来非常晦涩难懂：

```
>>> ext = os.path.splitext('/foo/bar.fna')[1][1:]
>>> ext
'fna'
```

相反，我更愿意使用我在第2章首次介绍的 `re.sub()` 函数。我寻找的模式是字符串开头的一个字面点。脱字符 `^` 表示字符串的开头，而 `.` 是一个元字符，表示任意一个字符。为了表明我想要一个字面点，我必须在其前面放置一个反斜杠，如 `^\.`，或者将其放在字符类中，如 `^[.]`：

```
>>> import re
>>> ext = re.sub('^[.]', '', os.path.splitext('/foo/bar.fna')[1])
>>> ext
'fna'
```

如表16-1所示，FASTA文件有四种常见的扩展名，我可以使用一个紧凑的正则表达式来表示它们。回想一下，`re` 模块中有两个用于搜索的函数：

1.  `re.match()`：从字符串开头查找匹配项
2.  `re.search()`：在字符串中的任何位置查找匹配项

在这个例子中，我使用 `re.match()` 函数来确保模式在扩展名的开头被找到：

```
>>> re.match('f(ast|a|n)?a$', ext)
<re.Match object; span=(0, 3), match='fna'>
```

要从 `re.search()` 获得相同的结果，我需要在开头使用脱字符将模式锚定到字符串的开头：

```
>>> re.search('^f(ast|a|n)?a$', ext)
<re.Match object; span=(0, 3), match='fna'>
```

图16-1描述了这个正则表达式的每个部分：

![](img/ad36d6023e719f42771e26fc2ec1679b_465_0.png)

图16-1. 用于匹配四种FASTA模式的正则表达式。

将其绘制为如图16-2所示的有限状态机图可能会有所帮助。

![](img/ad36d6023e719f42771e26fc2ec1679b_466_0.png)

图16-2. 用于匹配四种FASTA模式的有限状态机图。

由于FASTQ文件只有两种模式，该模式相对简单一些：

```
>>> re.search('^f(ast)?q$', 'fq')
<re.Match object; span=(0, 2), match='fq'>
>>> re.search('^f(ast)?q$', 'fastq')
<re.Match object; span=(0, 5), match='fastq'>
```

图16-3解释了这个正则表达式。

![](img/ad36d6023e719f42771e26fc2ec1679b_467_0.png)

图16-3. 用于匹配两种FASTQ模式的正则表达式。

图16-4展示了以有限状态机形式表达的相同思想。

![](img/ad36d6023e719f42771e26fc2ec1679b_468_0.png)

图16-4. 用于匹配两种FASTQ模式的有限状态机图。

## 我喜欢计划顺利实现

以下是我如何使用本章第一部分介绍的结构来编写 `main()` 函数：

```python
def main() -> None:
    args = get_args()

    def progress(msg: str) -> None: ❶
        if args.verbose:
            print(msg, file=sys.stderr)

    def search(text: str) -> Optional[Match[str]]: ❷
        flag = re.IGNORECASE if args.insensitive else 0
        return re.search(args.pattern, text, flag)

    num_checked, num_took = 0, 0 ❸
    for i, fh in enumerate(args.files, start=1): ❹
        progress(f'{i:3}: {fh.name}') ❺
        input_format = args.input_format or guess_format(fh.name) ❻

        if not input_format: ❼
            sys.exit(f'Please specify file format for "{fh.name}"')

        output_format = args.output_format or input_format ❽

        for rec in SeqIO.parse(fh, input_format): ⑨
            num_checked += ⑩
            if any(map(search, [rec.id, rec.description])): ⑪
                num_took += ⑫
                SeqIO.write(rec, args.outfile, output_format)

        outfile = 'STDOUT' if args.outfile == sys.stdout else args.outfile.name ⑬
        progress(f'Done, checked {num_checked}, wrote {num_took} to "{outfile}".')
```

1.  定义一个函数来打印可选消息。
2.  定义一个函数来执行正则表达式匹配。
3.  初始化用于记录已检查和已选取序列数量的变量。
4.  遍历每个输入文件。
5.  可选地打印文件编号和名称。
6.  使用输入格式或根据文件名猜测格式。
7.  如果没有输入格式则停止。
8.  使用输出格式或使用输入格式。
9.  遍历文件中的每个序列。
10. 增加已检查序列的数量。
11. 在序列ID或描述中搜索该模式。
12. 增加已选取计数器，并将序列以正确的格式写入输出文件。
13. 创建并可选地打印最终状态。

`progress()` 和 `search()` 函数被编写为 `main()` 内部的闭包，以便引用 `args` 的值。对于 `progress()`，我只想在 `args.verbose` 为 True 时打印消息：

```python
def progress(msg: str) -> None: ❶
    if args.verbose: ❷
        print(msg, file=sys.stderr) ❸
```

❶ 该函数接受一个字符串并返回 None。
❷ 检查用户是否希望详细输出。
❸ 将给定消息打印到 STDERR。

对于 `search()` 函数，我需要确定搜索是否应该区分大小写：

```python
def search(text: str) -> Optional[Match[str]]: ❶
    flag = re.IGNORECASE if args.insensitive else 0 ❷
    return re.search(args.pattern, text, flag) ❸
```

❶ 该函数接受一个字符串并返回一个 re.Match 对象或 None。
❷ 确定可选的搜索标志。
❸ 使用正确的标志在给定文本上执行搜索。

我还想花点时间强调我使用 `any()` 函数来搜索记录的ID和描述字段，但首先我需要解释 *and* 和 *or* 位运算。

## 组合正则表达式搜索标志

在前面的代码中，我使用了标志 `re.IGNORECASE` 作为 `re.search()` 函数的可选第三个参数。正则表达式搜索标志需要一些解释。我认为最好从 `help(re)` 的文档开始：

除了 purge 和 escape 之外，每个函数都可以接受一个可选的 'flags' 参数，该参数由一个或多个以下模块常量组成，用 "|" 连接。
A、L 和 U 是互斥的。

A ASCII 对于字符串模式，使 \w、\W、\b、\B、\d、\D 匹配相应的 ASCII 字符类别（而不是默认的整个 Unicode 类别）。
对于字节模式，此标志是唯一可用的行为，无需指定。

I IGNORECASE 执行不区分大小写的匹配。

L LOCALE 使 \w、\W、\b、\B 依赖于当前区域设置。

M MULTILINE "^" 匹配行的开头（换行符之后）以及字符串的开头。
"$" 匹配行的结尾（换行符之前）以及字符串的结尾。

S DOTALL "." 匹配任何字符，包括换行符。

X VERBOSE 忽略空白和注释，使正则表达式更美观。

U UNICODE 仅用于兼容性。对于字符串模式被忽略（这是默认值），对于字节模式则被禁止。

该程序需要处理区分大小写和不区分大小写的搜索。也就是说，如果我搜索小写 *lsu*，但记录头只有大写 *LSU*，我预期这会失败：

```
>>> type(re.search('lsu', 'This contains LSU'))
<class 'NoneType'>
```

忽略大小写的一种方法是强制搜索模式和字符串都转换为大写或小写：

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

如果我仔细观察，可以发现 `re.IGNORECASE` 是一个枚举或可能值的枚举：

```
>>> type(re.IGNORECASE)
<enum 'RegexFlag'>
```

根据文档，这是“enum.IntFlag 的一个子类”，其描述如下：

> 用于创建枚举常量的基类，这些常量可以使用位运算符组合而不会失去其 IntFlag 成员资格。IntFlag 成员也是 int 的子类。

这意味着 `re.IGNORECASE` 本质上是一个 int，就像 False 实际上是 0，True 实际上是 1 一样。我可以通过一点侦探工作，通过加 0 来找出标志的整数值：

```
>>> for flag in sorted([re.A, re.I, re.L, re.M, re.S, re.X, re.U]):
...     print(f'{flag:15} {flag + 0:5} {0 + flag:#011b}')
...
re.IGNORECASE     2 0b000000010
```

## 表 16-2. 按位或运算真值表

| 第一个 | 第二个 | 结果 |
| :--- | :--- | :--- |
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | F |

如图 16-5 所示，Python 会逐位检查，如果任一位为 1 则结果为 1，仅当两位均为 0 时结果才为 0，最终得到 0b011，这是数字三的二进制表示，因为第 1 位和第 2 位都被置位：

```
>>> one | two
3
```

![](img/ad36d6023e719f42771e26fc2ec1679b_474_0.png)

图 16-5. 对每一列位进行或运算时，任何位置出现 1 都会产生 1。如果所有位均为 0，则结果为 0。

当使用 `&` 运算符时，Python 仅在两位均为 1 时才产生 1，否则为 0，如表 16-3 所示。

## 表 16-3. 按位与运算真值表

| 第一个 | 第二个 | 结果 |
| :--- | :--- | :--- |
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | F |

这将产生值 0b000，即零：

```
>>> one & two
0
```

我可以使用 `|` 运算符通过按位*或*来组合多个标志。例如，`re.IGNORECASE` 是 2，表示为 0b010，而 `re.LOCALE` 是 4，表示为 0b100。按位或将它们组合为 0b110，即数字 6：

```
>>> 0b010 | 0b100
6
```

我可以验证这是正确的：

```
>>> (re.IGNORECASE | re.LOCALE) == 6
True
```

让我将所有这些内容联系回我编写的 `search()` 函数。如果用户指示进行不区分大小写的搜索，那么我想执行类似这样的操作：

```
>>> re.search('lsu', 'This contains LSU', re.IGNORECASE)
<re.Match object; span=(14, 17), match='LSU'>
```

如果他们想要区分大小写，我不能指定一个 `None` 值。也就是说，以下代码会抛出一个严重的 `TypeError` 异常：

```
>>> re.search('lsu', 'This contains LSU', None)
```

避免这种情况的一种方法是使用 `if` 语句：

```
def search(text: str) -> Optional[Match[str]]:
    if args.insensitive:
        return re.search(args.pattern, text)

    return re.search(args.pattern, text, re.IGNORECASE)
```

我真的很不喜欢这个解决方案，因为它导致需要编写两次 `re.search()`，而我通常坚持“不要重复自己”的 DRY 原则。我必须在第三个位置放入一个整数值，那么问题是什么值表示没有标志？事实证明这个数字是 0。如果我想扩展这个程序以包含文档中的任何其他搜索标志，我可以使用 `|` 来组合每个标志的值或 0：

```
def search(text: str) -> Optional[Match[str]]:
    flag = re.IGNORECASE if args.insensitive else 0
    return re.search(args.pattern, text, flag)
```

我在第 6 章和第 12 章中讨论了将多个值归约为单个值的思想。例如，我可以使用加法将数字列表归约为它们的和，或使用乘法来创建乘积。字符串列表可以使用 `str.join()` 函数连接成单个值。按位操作可以同样地应用于归约，例如，所有的正则表达式标志：

```
>>> (re.A | re.I | re.L | re.M | re.S | re.X | re.U) + 0
```

382

因为这些标志使用唯一的位，所以可以确切地知道使用了哪些标志来生成特定的值。也就是说，我可以使用 `&` 运算符来确定给定的位是否开启。例如，之前我展示了如何使用 `|` 组合标志 `re.IGNORECASE` 和 `re.LOCALE`：

```
>>> flags = re.IGNORECASE | re.LOCALE
```

要查看给定的标志是否存在于 `flags` 变量中，当我对它进行*与*运算时它会被返回，因为只有两个值中都存在的 1 位才会被返回：

```
>>> flags & re.IGNORECASE
re.IGNORECASE
```

如果我*与*一个不在组合值中的标志，结果为 0：

```
>>> (flags & re.VERBOSE) + 0
0
```

## 归约布尔值

让我将这些内容联系回我在这个程序中使用的 `any()` 函数。与整数值的按位组合类似，我可以类似地归约多个布尔值。也就是说，以下是与表 16-2 相同的信息，使用 `or` 运算符组合布尔值：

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

这与对布尔值列表使用 `any()` 相同。如果*任何*一个值为真，则整个表达式为 `True`：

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

以下是与表 16-3 相同的数据，使用 `and` 组合布尔值：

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

这与使用 `all()` 相同。只有当*所有*值都为真时，整个表达式才为 `True`：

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
if any(map(search, [rec.id, rec.description])):
```

`map()` 函数将 `rec.id` 和 `rec.description` 的每个值传递给 `search()` 函数，生成一个可以解释其真值的值列表。如果其中任何一个为真，意味着我在至少一个字段中找到了匹配项，那么 `any()` 将返回 `True`，因此该序列应被写入输出文件。

## 进一步探索

- 有时序列头包含键/值元数据，如 “Organism=*Oryza sativa*”。添加一个选项来搜索这些值。确保你在 *tests/inputs* 目录中添加一个输入文件示例，并在 *tests/fastx_grep_test.py* 中添加相应的测试。
- 扩展程序以处理其他输入文件格式，如 GenBank、EMBL、SwissProt 等。同样，确保添加示例文件和测试以确保你的程序正常工作。
- 修改程序以选择具有某些最小长度和质量分数的序列。

## 复习

- FASTQ 文件格式要求每条记录由四行表示：标题、序列、分隔符和质量分数。
- 正则表达式匹配可以接受标志，这些标志控制，例如，是否执行不区分大小写的匹配。默认情况下，正则表达式是区分大小写的。
- 要指示多个正则表达式标志，请使用 `|`（或）按位运算符组合标志的整数值。
- 布尔值可以使用 `and` 和 `or` 操作以及 `any()` 和 `all()` 函数进行归约。
- DWIM（Do What I Mean，做我想做的）美学意味着你尝试预测用户自然且智能地希望程序做什么。
- DRY（Don't Repeat Yourself，不要重复自己）原则意味着你永远不要在代码中重复相同的想法，而是将其隔离到一个位置或函数中。

> 1 这可能是 *global regular expression print*（全局正则表达式打印）的缩写。
> 2 根据《Programming Perl》（O'Reilly, 2012），程序员的三大美德是懒惰、急躁和傲慢。

# 第 17 章。DNA 合成器：使用马尔可夫链创建合成数据

马尔可夫链是一种模型，用于表示在给定数据集中发现的可能性序列。它是一种机器学习（ML）算法，因为它从输入数据中发现或学习模式。在这个练习中，我将展示如何使用在一组 DNA 序列上训练的马尔可夫链来生成新的 DNA 序列。

在这个练习中，你将：

- 读取一些输入序列文件，以找到给定 $k$ 的所有唯一 k-mer。
- 使用这些 k-mer 创建一个马尔可夫链，以生成一些长度介于最小值和最大值之间的新序列。
- 了解生成器。
- 使用随机种子来复制随机选择。

## 理解马尔可夫链

在克劳德·香农的《通信的数学理论》（1948）中，作者描述了一个“马尔可夫过程”，它与我用来说明正则表达式的图和有限状态图惊人地相似。香农将此过程描述为“系统有限数量的可能*状态*”和“一组转移概率”，其中一个状态会导致另一个状态。

以马尔可夫过程为例，香农描述了一个通过随机选择英文字母表中的26个字母和空格来生成文本字符串的系统。在“零阶近似”中，每个字符被选中的概率相等。这个过程生成的字符串中，像“BZ”和“QR”这样的字母组合出现的频率可能与“ST”和“QU”一样高。然而，对实际英语单词的检查会显示，后两者的出现频率比前两者高出几个数量级：

```
$ for LETTERS in bz qr st qu
> do echo -n $LETTERS && grep $LETTERS /usr/share/dict/words | wc -l;
done
bz        4
qr        1
st    21433
qu     3553
```

为了更准确地模拟从一个字母到另一个字母的可能转换，香农引入了“一阶近似……通过独立选择连续字母，但每个字母具有其在自然语言中的相同概率来获得。”对于这个模型，我需要在具有代表性的英语文本上训练选择过程。香农指出，字母 *E* 的概率为0.12，反映了其在英语单词中的使用频率，而 *W* 的使用频率要低得多，其概率为0.02，如图17-1所示。

![](img/ad36d6023e719f42771e26fc2ec1679b_483_0.png)

图17-1. 一个有限状态图，显示了从英语中任何字符移动到字母“E”或“W”的概率。

香农接着描述了“二阶近似”，其中后续字母是“根据各种字母跟随第一个字母的频率来选择的。”这引入了我在第一部分中多次使用的k-mer。在语言学中，这些被称为N-gram。例如，给定2-mer “TH”，可能创建哪些3-mer？字母“E”或“R”的可能性相当大，而“Z”则不可能，因为没有英语单词包含序列“THZ”。

我可以粗略估计这些模式出现的频率。使用 `wc -l` 统计我的系统词典的行数，我找到了大约236K个英语单词：

```
$ wc -l /usr/share/dict/words
235886 /usr/share/dict/words
```

为了找到子字符串的频率，我需要考虑到某些单词可能包含该模式两次。例如，以下是几个包含多次出现模式“THE”的单词：

```
$ grep -E '.*the.*the.*' /usr/share/dict/words | head -3
diathermotherapy
enthelminthes
hyperthermesthesia
```

我可以使用 `grep -io` 以不区分大小写的方式（-i）搜索字符串“THR”和“THE”，而 -o 标志告诉grep只返回*匹配的字符串*，这将揭示每个单词中的所有匹配项。我发现“THR”出现了1270次，而“THE”出现了3593次：

```
$ grep -io thr /usr/share/dict/words | wc -l
1270
$ grep -io the /usr/share/dict/words | wc -l
3593
```

将这些数字除以单词总数，得出“THR”的频率为0.005，“THE”的频率为0.015，如图17-2所示。

![](img/ad36d6023e719f42771e26fc2ec1679b_485_0.png)

图17-2. 一个有限状态图，显示了从“TH”移动到“R”或“E”的概率。

我可以应用这些想法，通过读取一些样本序列并记录在某个k-mer（如10个碱基对）水平上的碱基顺序，来生成新的DNA序列。使用4种碱基A、C、T和G，可能的10-mer数量是4^10，即1,048,576。这是一个非常大的数字，但在真实样本中找到的实际10-mer数量可能要少得多。

待办事项：人类基因组中有多少个独特的10-mer？

需要注意的是，不同的训练文本会影响模型。例如，英语单词和拼写随着时间的推移而变化，因此在像《贝奥武夫》和《坎特伯雷故事集》这样的古老英语文本上进行训练，与在现代报纸文章上进行训练会产生不同的结果。这就是机器学习的*学习*部分。许多ML算法旨在从某些数据集中找到模式，并将其应用于另一组数据。对于这个程序，生成的序列在组成上将与输入序列具有一定的相似性。以人类基因组作为训练数据运行程序，与使用来自海洋热液喷口的病毒宏基因组将产生不同的结果。

## 入门

您应该在包含此程序输入和测试的 *17_synth* 目录中工作。首先，将解决方案复制到程序 synth.py：

```
$ cd 17_synth
$ cp solution.py synth.py
```

这个程序有大量的参数。运行帮助以查看它们：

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
  -k kmer, --kmer kmer
                        Size of kmers (default: 10)
  -s seed, --seed seed
                        Random seed value (default: None)
```

- 唯一必需的参数是一个或多个输入文件。
- 输出文件名将默认为 *out.fa*。
- 输入格式应为“fasta”或“fastq”，默认为前者。
- 默认生成的序列数量为100。
- 默认最大序列长度为75 bp。
- 默认最小序列长度为50 bp。
- 默认k-mer长度为10 bp。
- 默认随机种子为None值。

像往常一样，我创建一个Args类来表示这些参数。我使用以下类型导入。注意Dict在程序后面会用到：

```
from typing import NamedTuple, List, TextIO, Dict, Optional

class Args(NamedTuple):
    files: List[TextIO]
    outfile: TextIO
    file_format: str
    num: int
    min_len: int
    max_len: int
    k: int
    seed: Optional[int]
```

- 输入文件将是一个打开的文件句柄列表。
- outfile将是一个打开的文件句柄。
- 输入文件的file_format是像“fasta”或“fastq”这样的字符串。
- 要生成的序列数量num是一个整数。
- min_len是一个整数。
- max_len是一个整数。
- k-mer长度k是一个整数。
- 随机种子可以是None值或一个整数。

以下是我定义程序参数的方式：

```
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Create synthetic DNA using Markov chain',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        help='Training file(s)',
                        metavar='FILE',
                        nargs='+',
                        type=argparse.FileType('rt'))

    parser.add_argument('-o',
                        '--outfile',
                        help='Output filename',
                        metavar='FILE',
                        type=argparse.FileType('wt'),
                        default='out.fa')

    parser.add_argument('-f',
                        '--format',
                        help='Input file format',
                        metavar='format',
                        type=str,
                        choices=['fasta', 'fastq'],
                        default='fasta')

    parser.add_argument('-n',
                        '--num',
                        help='Number of sequences to create',
                        metavar='number',
                        type=int,
                        default=100)

    parser.add_argument('-x',
                        '--max_len',
                        help='Maximum sequence length',
                        metavar='max',
                        type=int,
                        default=75)

    parser.add_argument('-m',
                        '--min_len',
                        help='Minimum sequence length',
                        metavar='min',
                        type=int,
                        default=50)

    parser.add_argument('-k',
                        '--kmer',
                        help='Size of kmers',
                        metavar='kmer',
                        type=int,
                        default=10)

    parser.add_argument('-s',
                        '--seed',
                        help='Random seed value',
                        metavar='seed',
                        type=int,
                        default=None)
```

args = parser.parse_args()

return Args(file=args.file,
            outfile=args.outfile,
            file_format=args.format,
            num=args.num,
            min_len=args.min_len,
            max_len=args.max_len,
            k=args.kmer,
            seed=args.seed)

1.  `type` 参数将值限制为可读的文本文件，而 `nargs` 要求一个或多个值。
2.  `type` 参数将值限制为可写的文本文件，默认值为 *out.fa*。
3.  `choices` 参数将值限制为 "fasta" 或 "fastq"，默认值为 "fasta"。
4.  `type` 参数将其限制为有效的整数值，默认值为 100。
5.  `type` 参数将其限制为有效的整数值，默认值为 75。
6.  `type` 参数将其限制为有效的整数值，默认值为 50。
7.  `type` 参数将其限制为有效的整数值，默认值为 10。
8.  `type` 参数将其限制为有效的整数值，默认值为 None。

`seed` 的类型是 `int` 但默认值是 `None`，这看起来可能有点奇怪，因为 `None` 不是整数。我的意思是，如果用户为 `seed` 提供了任何值，它必须是一个有效的整数，否则该值将是 `None`。这在 `Args.seed` 的定义中也得到了体现，它被定义为 `Optional[int]`，这意味着该值可以是 `int` 或 `None`。请注意，这等同于 `typing.Union[int, None]`，即 `int` 类型和 `None` 值的联合。

## 理解随机种子

在生成序列时，这个程序存在一定的随机性。我可以从香农的零阶实现开始，即独立随机地选择每个碱基。我可以使用 `random.choice()` 函数来选择一个碱基：

```
>>> bases = list('ACGT')
>>> import random
>>> random.choice(bases)
'G'
```

如果我想生成一个 10 bp 的序列，我可以使用列表推导式和 `range()` 函数：

```
>>> [random.choice(bases) for _ in range(10)]
['G', 'T', 'A', 'A', 'C', 'T', 'C', 'T', 'C', 'T']
```

我还可以使用 `random.randint()` 函数在某个最小和最大长度之间选择一个随机序列长度：

```
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'T', 'C', 'A', 'C', 'C', 'A', 'G', 'C', 'A', 'G']
```

如果你在你的电脑上执行前面的代码，你看到与所示输出相同的可能性极低。幸运的是，这些选择只是伪随机的，因为它们是由随机数生成器（RNG）确定性地产生的。真正随机、不可重现的选择将使测试这个程序变得不可能。

我可以使用一个 *种子* 或初始值来强制后续的伪随机选择变得可预测。如果你阅读 `help(random.seed)`，你会看到“支持的种子类型是 None、int、float、str、bytes 和 bytearray。”例如，我可以使用一个整数作为种子：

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

如果你执行前面的代码，你应该会得到完全相同的输出。默认情况下，随机种子是 `None`，你会注意到这也是程序的默认值。这与根本不设置种子是一样的，所以当程序以默认值运行时，它将以伪随机方式运行。在测试时，我可以提供一个能产生已知结果的值，以验证程序是否正常工作。

请注意，我强制用户必须提供一个整数值。虽然我发现使用整数很方便，但在编写自己的程序时，你可以使用字符串、数字或字节作为种子。只需记住，数字 4 和字符串 '4' 是两个不同的值，因此会产生不同的结果：

```
>>> random.seed(4) ❶
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'A', 'T', 'T', 'C', 'A', 'A', 'A', 'T', 'G', 'A', 'C', 'G']
>>> random.seed('4') ❷
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'A', 'T', 'C', 'G', 'G', 'A', 'G', 'A', 'C', 'C', 'A']
```

❶ 使用整数值 4 作为种子

❷ 使用字符串值 '4' 作为种子

随机种子会影响从那时起对 `random` 函数的每次调用。这会对你的程序造成 *全局* 影响，因此应极其谨慎地对待。通常，我会在验证参数后立即在程序中设置随机种子：

```
def main() -> None:
    args = get_args()
    random.seed(args.seed)
```

如果种子是默认值 `None`，这将对 `random` 函数没有影响。如果用户提供了种子，那么所有后续的 `random` 调用都将受到影响。

## 读取训练文件

我程序的第一步是读取训练文件。由于我使用 `argparse` 定义了这个参数，输入文件的验证过程已经处理好了，我知道我将得到一个 `List[TextIO]`，这是一个已打开的文件句柄列表。我将像前面章节一样使用 `Bio.SeqIO.parse()` 来读取序列。

从训练文件中，我想生成一个字典，该字典描述了每个 k-mer 之后可能出现的加权碱基。我认为使用类型别名来定义几个新类型来描述这一点会很有帮助。首先，我想要一个将碱基（如 "A"）映射到 0 到 1 之间的浮点值的字典，以描述选择该碱基的概率。我将其称为 `WeightedChoice`：

```
WeightedChoice = Dict[str, float]
```

例如，在序列 "ACGTACGC" 中，3-mer "ACG" 之后可以等概率地跟随 "T" 或 "C"。我这样表示：

```
>>> choices = {'T': 0.5, 'C': 0.5}
```

接下来，我想要一个将 k-mer "ACG" 映射到选择的类型。我将其称为 Chain，因为它代表了马尔可夫链：

```
Chain = Dict[str, WeightedChoice]
```

它看起来像这样：

```
>>> weighted = {'ACG': {'T': 0.5, 'C': 0.5}}
```

输入文件中序列的每个 k-mer 都将有一个加权选项字典，用于选择下一个碱基。以下是我如何使用它来定义一个读取训练文件的函数：

```
def read_training(fhs: List[TextIO], file_format: str, k: int) -> Chain: ❶
    """ 读取训练文件，返回链的字典 """

    pass ❷
```

❶ 该函数接受一个文件句柄列表、文件格式以及要读取的 k-mer 大小。它返回 Chain 类型。

❷ 目前使用 pass 什么都不做，并返回 None。

由于 k-mer 在这个解决方案中非常突出，你可能想使用第 1 部分中的 `find_kmers()` 函数。提醒一下，对于具有此签名的函数：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """ 在字符串中查找 k-mer """
```

这是我将使用的测试：

```
def test_find_kmers() -> None:
    """ 测试 find_kmers """

    assert find_kmers('ACTG', 2) == ['AC', 'CT', 'TG']
    assert find_kmers('ACTG', 3) == ['ACT', 'CTG']
    assert find_kmers('ACTG', 4) == ['ACTG']
```

我认为看看这个函数具体接收什么以及我期望它返回什么会很有帮助。在 *tests/unit_test.py* 文件中，你会找到这个程序的所有单元测试。这是该函数的测试：

```
def test_read_training() -> None: ❶
    """ 测试 read_training """

    f1 = io.StringIO('>1\nACGTACGC\n') ❷
    assert read_training([f1], 'fasta', 4) == { ❸
        'ACG': { 'T': 0.5, 'C': 0.5 },
        'CGT': { 'A': 1.0 },
        'GTA': { 'C': 1.0 },
        'TAC': { 'G': 1.0 }
    }

    f2 = io.StringIO('@1\nACGTACGC\n+\n!!!!!!!!') ❹
    assert read_training([f2], 'fastq', 5) == {
        'ACGT': { 'A': 1.0 },
        'CGTA': { 'C': 1.0 },
        'GTAC': { 'G': 1.0 },
        'TACG': { 'C': 1.0 }
    }
```

❶ 该函数不接受任何参数并返回 None。

❷ 定义一个模拟文件句柄，其中包含 FASTA 格式的单个序列。

❸ 以 FASTA 格式读取数据，并返回 4-mer 的马尔可夫链。

❹ 定义一个模拟文件句柄，其中包含 FASTQ 格式的单个序列。

## 生成序列

接下来，我建议你专注于使用马尔可夫链来生成新的序列。以下是你的函数的一个初始框架：

```python
def gen_seq(chain: Chain, k: int, min_len: int, max_len: int) -> Optional[str]:
    """ Generate a sequence """

    return ''
```

1.  该函数接受马尔可夫链、k-mer 的大小以及序列的最小和最大长度。它可能会返回一个新的序列字符串，原因我稍后会解释。
2.  目前，只需返回空字符串。

> **注意**
>
> 在编写函数框架时，我通常用返回某个虚拟值来代替 `pass`。这里我使用空字符串，因为函数返回类型是 `str`。目的只是创建一个 Python 能解析的函数，以便我进行测试。此时，我*预期*这个函数会失败。

以下是我为此编写的测试：

```python
def test_gen_seq() -> None:
    """ Test gen_seq """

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

1.  该函数不接受任何参数，返回 None。
2.  这是 `read_training()` 函数返回的数据结构。
3.  保存 `random` 模块的当前全局状态。
4.  将状态设置为已知值 1。
5.  验证是否生成了正确的序列。
6.  将状态设置为另一个已知值 2。
7.  验证是否生成了正确的序列。
8.  将 `random` 模块恢复到之前的任何状态。

> **注意**
>
> 如前所述，全局调用 `random.seed()` 会修改 `random` 模块的状态。我使用 `random.getstate()` 在修改前保存当前状态，然后在测试完成后恢复该状态。

这是一个编写起来比较棘手的函数，所以我给你一些指导。你将首先随机选择要生成的序列长度。我建议使用 `random.randint()` 函数。注意上下界是包含在内的：

```python
>>> min_len, max_len = 5, 10
>>> import random
>>> seq_len = random.randint(min_len, max_len)
>>> seq_len
9
```

接下来，你应该使用马尔可夫链结构中的一个键来初始化序列。注意需要将 `list(chain.keys())` 强制转换为列表，以避免出现错误 "`dict_keys` object is not subscriptable"：

```python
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

我决定设置一个循环，条件是序列长度小于选定的序列长度：

```python
>>> while len(seq) < seq_len:
...     break
...
```

在循环内部，我将不断添加碱基。为了选择每个新的碱基，我需要获取不断增长的序列的最后 k-1 个碱基，这可以通过列表切片和负索引来实现：

```python
>>> while len(seq) < seq_len:
...     prev = seq[-1 * (k - 1):]
...     print(prev)
...     break
...
ACG
```

如果这个前一个值存在于给定的链中，那么我可以使用 `random.choices()` 函数选择下一个碱基。如果你阅读 `help(random.choices)`，你会看到这个函数接受一个待选择的总体、选择时考虑的权重以及一个 k 值（表示要返回的选择数量）。给定 k-mer 的链的键就是总体：

```python
>>> opts = chain['ACG']
>>> pop = opts.keys()
>>> pop
dict_keys(['T', 'C'])
```

链的值就是权重：

```python
>>> weights = opts.values()
>>> weights
dict_values([0.5, 0.5])
```

注意需要使用 `list()` 强制转换键和值，并且 `random.choices()` 即使只要求一个选择也总是返回一个列表，所以你需要选择第一个值：

```python
>>> from random import choices
>>> next = choices(population=list(pop), weights=list(weights), k=1)
>>> next
['T']
```

我可以将其附加到序列中：

```python
>>> seq += next[0]
>>> seq
'ACGT'
```

循环会重复，直到序列达到正确的长度，或者我选择了一个在链中不存在的前一个值。下次循环时，前一个 3-mer 将是 "CGT"，因为这些是 seq 的最后 3 个碱基。碰巧 "CGT" 是链中的一个键，但你有时可能会发现无法继续序列，因为下一个 k-mer 在链中不存在。在这种情况下，你可以退出循环并从函数返回 None，这就是 `gen_seq()` 函数签名返回 `Optional[str]` 的原因。我不希望我的函数返回太短的序列。我建议你在这个函数通过单元测试之前不要继续前进。

## 构建程序

一旦你能读取训练文件，然后使用马尔可夫链算法生成新的序列，你就准备好将新序列打印到输出文件了。以下是我的程序工作原理的一个大致轮廓：

```python
def main() -> None:
    args = get_args()
    random.seed(args.seed)
    chains = read_training(...)
    seqs = calls to gen_seq(...)
    print each sequence to the output file
    print the final status
```

注意程序只会生成 FASTA 输出，并且每个序列的 ID 应从 1 开始编号。也就是说，你的输出文件应该看起来像这样：

```
>1
GGATTAGATA
>2
AGTCAACG
```

测试套件相当大，因为有很多选项需要检查。我建议你运行 `make test` 或阅读 *Makefile* 来查看更长的命令，以确保你正确运行了所有的单元测试和集成测试。

## 解决方案

对于这个程序，我只有一个解决方案，因为它已经足够复杂了。我将从读取训练文件的函数开始：

```python
def read_training(fhs: List[TextIO], file_format: str, k: int) -> Chain:
    """ Read training files, return dict of chains """

    counts: Dict[str, Dict[str, int]] = defaultdict(Counter)
    for fh in fhs:
        for rec in SeqIO.parse(fh, file_format):
            for kmer in find_kmers(str(rec.seq), k):
                counts[kmer[:k - 1]][kmer[-1]] += 1
```

def weight(freqs: Dict[str, int]) -> Dict[str, float]:
    total = sum(freqs.values())
    return {base: freq / total for base, freq in freqs.items()}

return {kmer: weight(freqs) for kmer, freqs in counts.items()}

1. 初始化一个字典来存储马尔可夫链。
2. 遍历每个文件句柄。
3. 遍历文件句柄中的每个序列。
4. 遍历序列中的每个 k-mer。
5. 使用 k-mer 的前缀作为马尔可夫链的键，增加最后一个碱基的计数。
6. 定义一个函数，将计数转换为加权值。
7. 找出碱基的总数。
8. 将每个碱基的频率除以总数。
9. 使用字典推导式将原始计数转换为权重。

这里使用了第一部分中的 `find_kmers()` 函数，其代码如下：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """ Find k-mers in string """
    n = len(seq) - k + 1
    return [] if n < 1 else [seq[i:i + k] for i in range(n)]
```

1. k-mer 的数量等于序列长度减去 $k$ 再加 1。
2. 使用列表推导式从序列中选取所有 k-mer。

以下是我编写的 `gen_seq()` 函数，用于生成单个序列：

```
def gen_seq(chains: Chain, k: int, min_len: int, max_len: int) -> Optional[str]:
    """ Generate a sequence """

    seq = random.choice(list(chains.keys())) ❶
    seq_len = random.randint(min_len, max_len) ❷

    while len(seq) < seq_len: ❸
        prev = seq[-1 * (k - 1):] ❹
        if choices := chains.get(prev): ❺
            seq += random.choices(population=list(choices.keys()), ❻
                                  weights=list(choices.values()),
                                  k=1)[0]
        else:
            break ❼

    return seq if len(seq) >= min_len else None ❽
```

❶ 将序列初始化为从链的键中随机选择的一个。
❷ 为序列选择一个长度。
❸ 当序列长度小于所需长度时，执行循环。
❹ 选择最后的 k - 1 个碱基。
❺ 尝试获取此 k-mer 的选择列表。
❻ 使用加权选择随机选择下一个碱基。
7. 如果在链中找不到此 k-mer，则退出循环。
8. 如果新序列足够长则返回，否则返回 None。

为了整合所有这些，以下是我的 `main()` 函数：

```
def main() -> None:
    args = get_args()
    random.seed(args.seed) ❶
    if chain := read_training(args.files, args.file_format, args.k): ❷
        seqs = (gen_seq(chain, args.k, args.min_len, args.max_len) ❸
                for _ in count())

        for i, seq in enumerate(filter(None, seqs), start=1): ❹
            print(f'>{i}\n{seq}', file=args.outfile) ❺
            if i == args.num: ❻
                break

        print(f'Done, see output in "{args.outfile.name}".') ❼
    else:
        sys.exit(f'No {args.k}-mers in input sequences.') ❽
```

❶ 设置随机种子。
❷ 使用给定的格式和大小 $k$ 读取训练文件。如果序列短于 $k$，此操作可能会失败。
❸ 创建一个生成器来生成序列。
❹ 使用 `filter()` 和谓词 `None` 从 `seqs` 生成器中移除假值元素。使用 `enumerate()` 从 1 开始（而非 0）迭代索引位置和序列。
❺ 以 FASTA 格式打印序列，使用索引位置作为 ID。
❻ 如果已生成足够数量的序列，则跳出循环。
7. 打印最终状态。
8. 让用户知道为什么无法生成序列。

我想花点时间解释一下前面代码中的生成器。我使用 `range()` 函数来生成所需数量的序列。我本可以使用列表推导式，如下所示：

```
>>> from solution import gen_seq, read_training
>>> import io
>>> f1 = io.StringIO('>1\nACGTACGC\n')
>>> chain = read_training([f1], 'fasta', k=4)
>>> [gen_seq(chain, k=4, min_len=3, max_len=5) for _ in range(3)]
['CGTACG', 'CGTACG', 'TACGTA']
```

列表推导式会强制在进入下一行之前创建所有序列。如果我要创建数百万个序列，程序将在此处阻塞，并且可能会使用大量内存来存储所有序列。

如果我将列表推导式的方括号 `[]` 替换为圆括号 `()`，它就变成了一个惰性生成器：

```
>>> seqs = (gen_seq(chain, k=4, min_len=3, max_len=5) for _ in range(num))
>>> type(seqs)
<class 'generator'>
```

我仍然可以像列表一样通过迭代值来处理它，但这些值只在需要时才产生。这意味着创建生成器的行几乎立即执行，然后进入 for 循环。此外，程序只使用生成下一个序列所需的内存。

使用 `range()` 和序列数量的一个小问题是，我知道 `gen_seq()` 函数有时可能返回 `None`，以表示随机选择导致沿着一条无法产生足够长序列的链进行。我需要生成器在没有上限的情况下运行，并且我会编写代码在生成足够序列后停止请求。我可以使用 `itertools.count()` 创建一个无限序列，并使用 `filter()` 和谓词 `None` 来移除假值元素：

```
>>> seqs = ['ACGT', None, 'CCCGT']
>>> list(filter(None, seqs))
['ACGT', 'CCCGT']
```

我可以运行最终程序，使用默认值创建输出文件：

```
$ ./synth.py tests/inputs/*
Done, see output in "out.fa".
```

然后使用第 15 章的 `seqmagique.py` 来验证它是否在预期范围内生成了正确数量的序列：

```
$ ../15_seqmagique/seqmagique.py out.fa
name        min_len    max_len    avg_len    num_seqs
out.fa      50         75         63.56      100
```

简直太棒了。

## 进一步探索

- 添加一个 `--type` 序列选项，以生成 DNA 或 RNA。

既然你已经理解了马尔可夫链，你可能有兴趣看看它们在生物信息学的其他地方是如何使用的。例如，HMMER 工具使用隐马尔可夫模型在序列数据库中寻找同源物并创建序列比对。

## 复习

- 随机种子用于复制伪随机选择。
- 马尔可夫链可用于编码图中一个节点移动到另一个节点或状态的概率。
- 列表推导式可以通过将方括号替换为圆括号来变成惰性生成器。

1. 前言
    a. 谁应该阅读本书？
    b. 编程风格：我为何避免面向对象编程和异常
    c. 结构
    d. 测试驱动开发
    e. 使用命令行和安装 Python
    f. 获取代码和测试
    g. 安装模块
    h. 安装 new.py 程序
    i. 我为何写这本书？
    j. 致谢
    k. 本书中使用的约定
    l. 使用代码示例
    m. O'Reilly 在线学习
    n. 如何联系我们
2. I. Rosalind.info 挑战
3. 1. 四核苷酸频率：计数事物
    a. 入门
        i. 使用 new.py 创建程序
        ii. 使用 argparse
        iii. 查找代码中错误的工具
        iv. 介绍命名元组
        v. 为命名元组添加类型
        vi. 使用 NamedTuple 表示参数
        vii. 从命令行或文件读取输入
        viii. 测试你的程序
        ix. 运行程序以测试输出
    b. 解决方案 1：迭代并计算字符串中的字符
        i. 计算核苷酸
        ii. 编写并验证解决方案
    c. 解决方案
        i. 解决方案 2：创建 count 函数并添加单元测试
        ii. 解决方案 3：使用 str.count
        iii. 解决方案 4：使用字典计算所有字符
        iv. 解决方案 5：仅计算所需的碱基
        v. 解决方案 6：使用 collections.defaultdict
        vi. 解决方案 7：使用 collections.Counter
    d. 进一步探索
    e. 复习
4. 2. 将 DNA 转录为 mRNA：修改字符串、读写文件
    a. 入门
        i. 定义程序的参数
        ii. 定义可选参数
        iii. 定义一个或多个必需的位置参数
        iv. 使用 nargs 定义参数数量
        v. 使用 argparse.FileType 验证文件参数
        vi. 定义 Args 类
        vii. 使用伪代码概述程序
        viii. 迭代输入文件
        ix. 创建输出文件名
        x. 打开输出文件
        xi. 写入输出序列
        xii. 打印状态报告
        xiii. 使用测试套件
    b. 解决方案
        i. 解决方案 1：使用 str.replace
        ii. 解决方案 2：使用 re.sub
    c. 基准测试
    d. 进一步探索

## 5. 3. 补全DNA链：字符串操作

- a. 入门
    - i. 遍历反转字符串
    - ii. 创建决策树
    - iii. 重构
- b. 解决方案
    - i. 解决方案1：使用for循环和决策树
    - ii. 解决方案2：使用字典查找
    - iii. 解决方案3：使用列表推导式
    - iv. 解决方案4：使用str.translate
    - v. 解决方案5：使用Bio.Seq
- c. 复习

## 6. 4. 创建斐波那契数列：编写、测试和基准测试算法

- a. 入门
    - i. 命令式方法
- b. 解决方案
    - i. 解决方案1：使用列表作为栈的命令式解决方案
    - ii. 解决方案2：创建生成器函数
    - iii. 解决方案3：使用递归和记忆化
- c. 基准测试解决方案
- d. 测试好的、坏的和丑陋的
- e. 在所有解决方案上运行测试套件
- f. 进一步探索
- g. 复习

## 7. 5. 计算GC含量：解析FASTA和分析序列

- a. 入门
- b. 使用Biopython解析FASTA
- c. 使用for循环遍历序列
- d. 解决方案
    - i. 解决方案1：使用列表
    - ii. 解决方案2：类型注解和单元测试
    - iii. 解决方案3：维护一个运行中的最大值变量
    - iv. 解决方案4：使用带守卫的列表推导式
    - v. 解决方案5：使用filter函数
    - vi. 解决方案6：使用map函数并对布尔值求和
    - vii. 解决方案7：使用正则表达式查找模式
    - viii. 解决方案8：一个更复杂的find_gc函数
- e. 基准测试
- f. 进一步探索
- g. 复习

## 8. 6. 寻找汉明距离：计算点突变

- a. 入门
    - i. 读取输入
    - ii. 遍历两个字符串的字符
- b. 解决方案
    - i. 解决方案1：遍历并计数
    - ii. 解决方案2：创建单元测试
    - iii. 解决方案3：使用zip函数
    - iv. 解决方案4：使用zip_longest函数
    - v. 解决方案5：使用列表推导式
    - vi. 解决方案6：使用filter函数
    - vii. 解决方案7：使用map函数与zip_longest
    - viii. 解决方案8：使用starmap和operator.ne函数
- c. 进一步探索
- d. 复习

## 9. 7. 将RNA翻译成蛋白质：更多函数式编程

- a. 入门
    - i. K-mers和密码子
    - ii. 翻译密码子
- b. 解决方案
    - i. 解决方案1：使用for循环
    - ii. 解决方案2：添加单元测试
    - iii. 解决方案3：另一个函数和列表推导式
    - iv. 解决方案4：使用map、partial和takewhile函数的函数式编程
    - v. 解决方案5：使用Bio.Seq
- c. 进一步探索
- d. 复习

## 10. 8. 在DNA中寻找基序：探索序列相似性

- a. 入门
    - i. 寻找子序列
- b. 解决方案
    - i. 解决方案1：使用str.find方法
    - ii. 解决方案2：使用str.index方法
    - iii. 解决方案3：纯函数式方法
    - iv. 解决方案4：使用kmers
    - v. 解决方案5：使用正则表达式查找重叠模式
- c. 进一步探索
- d. 复习

## 11. 9. 重叠图：使用共享K-mers进行序列组装

- a. 入门
    - i. 使用STDOUT、STDERR和日志管理运行时消息
    - ii. 寻找重叠
    - iii. 按重叠对序列进行分组
- b. 解决方案
    - i. 解决方案1：使用集合交集寻找重叠
    - ii. 解决方案2：使用图寻找所有路径
- c. 进一步探索
- d. 复习

## 12. 10. 寻找最长的共享子序列：寻找K-mers、编写函数和使用二分查找

- a. 入门
    - i. 在FASTA文件中寻找最短序列
    - ii. 从序列中提取k-mers
- b. 解决方案
    - i. 解决方案1：计算k-mers的频率
    - ii. 解决方案2：使用二分查找加速
- c. 进一步探索
- d. 复习

## 13. 11. 寻找蛋白质基序：获取数据和使用正则表达式

- a. 入门
    - i. 在命令行下载序列文件
    - ii. 使用Python下载序列文件
    - iii. 编写正则表达式以查找基序
- b. 解决方案
    - i. 解决方案1：使用正则表达式
    - ii. 解决方案2：编写手动解决方案
- c. 进一步探索
- d. 复习

## 14. 12. 从蛋白质推断mRNA：列表的乘积和归约

- a. 入门
    - i. 创建列表的乘积
- b. 解决方案
    - i. 解决方案1：使用字典作为RNA密码子表
    - ii. 解决方案2：反转节拍
    - iii. 解决方案3：编码最小信息
- c. 进一步探索
- d. 复习

## 15. 13. 定位限制性酶切位点：使用、测试和共享代码

- a. 入门
    - i. 使用k-mers寻找所有子序列
    - ii. 寻找所有反向互补序列
    - iii. 将所有内容整合在一起
- b. 解决方案
    - i. 解决方案1：使用zip和enumerate函数
    - ii. 解决方案2：使用operator.eq函数
    - iii. 解决方案3：编写revp函数
    - iv. 测试程序
- c. 进一步探索
- d. 复习

## 16. 14. 寻找开放阅读框

- a. 入门
    - i. 在每个移码内翻译蛋白质
    - ii. 在蛋白质序列中寻找ORFs
- b. 解决方案
    - i. 解决方案1：使用str.index函数
    - ii. 解决方案2：使用str.partition函数
    - iii. 解决方案3：使用正则表达式
- c. 进一步探索
- d. 复习

## 17. II. 其他程序

## 18. 15. Seqmagique：创建和格式化报告

- a. 使用Seqmagick分析序列文件
- b. 使用MD5哈希检查文件
- c. 入门
    - i. 使用tabulate格式化文本表格
- d. 解决方案
    - i. 解决方案1：使用tabulate格式化
    - ii. 解决方案2：使用rich格式化
- e. 进一步探索
- f. 复习

## 19. 16. FASTX Grep：创建用于选择序列的实用程序

- a. 使用grep在文件中查找行
- b. FASTQ记录的结构
- c. 入门
- d. 猜测文件格式
- e. 解决方案
    - i. 根据文件扩展名猜测文件格式
    - ii. 我喜欢计划成真的时候
    - iii. 组合正则表达式搜索标志
    - iv. 归约布尔值
- f. 进一步探索
- g. 复习

## 20. 17. DNA合成器：使用马尔可夫链创建合成数据

- a. 理解马尔可夫链
- b. 入门
- c. 理解随机种子
- d. 读取训练文件
- e. 生成序列
- f. 构建程序结构
- g. 解决方案
- h. 进一步探索
- i. 复习