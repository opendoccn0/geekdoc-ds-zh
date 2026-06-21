 
 ![](img/cover.png)

![](img/cover.png)

# 使用 Python 实现可复现的生物信息学

作者：Ken Youens-Clark

版权所有 © 2021 Ken Youens-Clark。保留所有权利。

在美国印刷出版。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数图书还提供在线版本（[`oreilly.com`](http://oreilly.com)）。更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 corporate@oreilly.com。

*   编辑：Michelle Smith 和 Corbin Collins
*   生产编辑：[待填写]
*   文字编辑：[待填写]
*   校对：[待填写]
*   索引编制：[待填写]
*   内页设计：David Futato
*   封面设计：Karen Montgomery
*   插图：Rebecca Demarest
*   2022 年 2 月：第一版

## 第一版修订历史

*   2021-01-26：第一次早期发布

详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098100889`](http://oreilly.com/catalog/errata.csp?isbn=9781098100889)。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。《使用 Python 实现可复现的生物信息学》的封面图片及相关外观设计均为 O'Reilly Media, Inc. 的商标。

本作品中表达的观点属于作者，不代表出版商的观点。尽管出版商和作者已本着善意努力确保本作品中包含的信息和说明准确无误，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本作品而造成的损害责任。使用本作品中包含的信息和说明的风险由您自行承担。如果本作品包含或描述的任何代码示例或其他技术受开源许可证或他人的知识产权约束，您有责任确保您的使用符合此类许可证和/或权利。

978-1-098-10088-9

[待填写]

# 前言

编程是一种力量倍增器。我们可以编写计算机程序来摆脱繁琐的手动任务，并加速研究。用*任何*语言编程都可能提高您的生产力，但每种语言都有不同的学习曲线和工具，这些工具可能改善或阻碍编程过程。

商业界有一句古老的格言，说您有三个选择：

1.  快
2.  好
3.  便宜

任选其二。

就编程语言而言，Python 恰到好处，因为它*快*——它相当容易学习，而且能快速写出想法的工作原型——我几乎总是先用它来编写任何程序。我认为 Python*便宜*，因为我的程序通常能在普通硬件上良好运行，比如我的笔记本电脑或小型 AWS 实例。然而，我认为使用 Python 不一定能轻松做出*好*的程序，因为该语言本身相当宽松。例如，它允许在运算中混合字符和数字，这会导致程序崩溃。

本书是为有志于生物信息学的程序员编写的，他们希望学习 Python 的最佳实践和工具，例如：

*   自 Python 3.6 起，您可以添加类型提示来指示变量应为某种*类型*，如数字或列表，并且可以使用 `mypy` 工具来确保类型使用正确。
*   `pytest` 等测试框架可以用良好和不良数据来测试您的代码，确保它以某种可预测的方式响应。
*   `pylint` 和 `flake8` 等工具可以发现潜在错误和风格问题，这些问题会使您的程序难以理解。
*   `argparse` 模块可以为程序参数提供文档并进行验证。
*   Python 生态系统允许您利用数百个现有模块（如 Biopython）来缩短程序并提高其可靠性。

使用这些实践将改善您的程序，但将它们全部结合起来将以复合方式提升您的代码。本书不是一本纯粹的生物信息学教科书。重点是 Python 提供的哪些特性使其适合编写*可复现的*科学程序。也就是说，我将向您展示如何设计和测试程序，使其在相同输入下始终产生相同的输出。生物信息学充斥着编写拙劣、缺乏文档的程序，我的目标是一次一个程序地扭转这一趋势。

程序可复现性的标准包括：

*   *参数*：所有程序参数都可以设置为运行时参数。这意味着没有硬编码值，否则需要更改源代码才能改变程序行为。
*   *文档*：程序应响应 `--help` 参数，打印参数和用法信息。
*   *测试*：您应该能够运行测试套件，证明代码符合某些规范。

您可能期望这会在逻辑上导致程序可能是正确的，但是，唉：

> 程序测试可以用来证明缺陷的存在，但永远不能证明缺陷不存在！
>
> Edsger Dijkstra

生物信息学主要由学过编程的科学家或学过生物学的程序员组成（或者像我这样两者都得学的人）。无论您是如何来到这里的，我都想向您展示实用的编程技术，帮助您编写可复现的程序。我将从 pei 从如何编写能够记录和验证其参数的程序开始。然后我将展示如何编写和运行测试，以确保程序确实如其声称的那样工作。

例如，第一章向您展示如何报告 DNA 字符串中的四核苷酸频率。听起来很简单，对吧？这是一个微不足道的想法，但我会用大约 40 页来展示如何构建、记录和测试这个程序。我会花大量时间讲解如何编写和测试该程序的 7 个不同版本，以便探索 Python 数据结构、语法、模块和工具的许多方面。

## 谁应该阅读本书？

如果您关心编程技艺，如果您想学习如何编写能够自动生成文档、验证参数、优雅失败并可靠工作的程序，您应该阅读本书。测试是一项关键技能，既有助于理解您自己的代码，也有助于验证其正确性。我将向您展示如何使用我编写的测试，以及如何为您自己的程序编写测试。

要充分利用本书，您应该已经对 Python 有扎实的理解。我将在 *Tiny Python Projects*（Manning，2020）中教授的技能基础上进行构建，在那本书中我展示了如何使用 Python 数据结构，如字符串、列表、元组、字典、集合和命名元组。您不必是 Python 专家，但我肯定会推动您理解一些高级概念，如类型、正则表达式和高阶函数的思想，这些都在那本书中介绍过，还包括测试以及如何使用 `pylint`、`flake8`、`yapf` 和 `pytest` 等工具来检查风格、语法和正确性。一个显著的区别是，我将在本书中始终为所有代码使用类型注解，并使用 `mypy` 工具来确保类型的正确使用。

## 编程风格：为什么我避免使用 OOP 和异常

我倾向于避免使用面向对象编程（OOP）。如果您不知道 OOP 是什么意思，那没关系。Python 本身就是一种面向对象的语言，从字符串到集合，几乎每个元素在技术上都是具有内部状态和方法的对象。您会遇到足够的对象来感受 OOP 的含义，但我展示的程序将主要避免使用对象来表示程序中的概念。


 
话虽如此，第 1 章展示了如何使用`class`来表示复杂的数据结构。`class`使我能够在 Objective-C 中定义带有类型注解的数据结构，从而验证我是否正确使用了数据类型。稍微了解一点 OOP 确实有帮助。例如，类定义了对象的属性，类可以从父类继承属性，但这基本上描述了我在 Python 中使用 OOP 的方式和原因的极限。如果你现在还不能完全理解，别担心。等你看到实例就会明白了。

与面向对象的代码不同，我演示的程序几乎完全由`函数`组成。这些函数也是`纯`的，即它们只对给定的值进行操作。也就是说，纯函数从不依赖某些隐藏的、可变的状态（如全局变量），并且给定相同的参数，它们总是返回相同的值。此外，每个函数都会有一个相关的测试，我可以运行该测试来验证其行为是否可预测。在我看来，这比使用 OOP 编写的解决方案更短、更透明、更易于测试。你可能不同意，当然欢迎你使用自己喜欢的任何编程风格来编写自己的解决方案，只要它们能通过测试。[Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html)文档很好地说明了为什么 Python 适合函数式编程（`FP`）。

最后，本书中的程序也避免使用异常，我认为这对于为个人使用而编写的短程序来说是合适的。管理异常以使其不中断程序流程会增加另一层复杂性，我觉得这会削弱人们理解程序的能力。我通常对如何在 Python 中编写返回错误的函数感到不满。许多人会抛出异常，让`try`/`catch`块来处理错误。如果我觉得有必要使用异常，我往往会选择`不`捕获它，而是让程序崩溃。在这方面，我遵循了 Erlang 语言创造者的一个理念：

> Erlang 的"方式"是编写快乐路径，而不是写满曲折的、充满纠错代码的通道。
>
> Joe Armstrong, Let It Crash

如果你选择编写程序并公开发布模块，你需要学习更多关于异常和错误处理的知识，这超出了本书的范围。

### 结构

本书分为两个主要部分，第一部分解决[Rosalind.info](http://rosalind.info/about/)^(1)网站上的一些编程挑战。在第二部分中，我将展示一些我自己更复杂的程序，这些程序演示了我认为对生物信息学很重要的其他模式或概念。

在第一部分中，每一章描述一个编程挑战，并提供一个测试套件，供你确定何时编写了有效的程序。Rosalind 挑战非常受欢迎，可能有些读者已经解决过它们。如果你还没有，我鼓励你尝试编写它们，在我阅读我的解决方案`之前`使用我提供的测试。如果你这样做，你会从材料中获得更多收获。

我还对 Rosalind 解决方案采用了主题与变奏的方法。如果你已经编写了解决方案，我鼓励你尝试使用我将介绍的不同技术来编写替代解决方案。尽管["Python 之禅"](https://www.python.org/dev/peps/pep-0020/)说"应该有一种——最好只有一种——明显的方式来做这件事"，但我相信通过尝试许多不同的方法，你可以学到很多。我经常会展示多种解决方案，以探索 Python 语法和数据结构的不同方面。

### 测试驱动开发

> 不仅仅是测试行为，设计测试的行为是已知的最佳 bug 预防器之一。创建有用测试所必须进行的思考可以在编码之前发现和消除 bug——事实上，测试设计思考可以在软件创建的每个阶段发现和消除 bug，从构思到规范，到设计、编码以及其余部分。
>
> Boris Beizer, `Software Testing Techniques` (Thomson

我所有的实验都将以测试套件为基础，我会不断运行这些测试套件以确保程序继续正确工作。只要有机会，我就尝试教授`测试驱动开发`（`TDD`），这是 Kent Beck 撰写的同名书籍中解释的一个概念（Addison-Wesley, 2002）。TDD 主张在编写代码`之前`为代码编写测试。典型的周期包括以下步骤：

1. 添加测试
2. 运行所有测试，查看新测试是否失败
3. 编写代码
4. 运行测试
5. 重构代码
6. 重复

在[GitHub 仓库](https://github.com/kyclark/biofx_python)中，你会找到每个你要编写的程序的测试。我将解释如何运行和编写测试，我希望到材料结束时，你会相信使用 TDD 的常识和基本礼仪。我希望首先考虑测试会开始改变你理解和探索编码的方式。

### 使用命令行和安装 Python

我在生物信息学方面的经验始终围绕 Unix 命令线。我的日常工作大部分是在某种 Linux 服务器上，使用 shell、Perl 和 Python 将现有的命令行程序拼接在一起。虽然我可能会在笔记本电脑上编写和调试程序或流程，但我经常将工具部署到高性能计算（`HPC`）集群上，在那里调度器会异步运行我的程序，通常在深夜或周末，无需我监督或干预。此外，我构建数据库和网站以及管理服务器的所有工作都是完全通过命令行完成的，所以我强烈认为你需要掌握这个环境才能在生物信息学中取得成功。

我使用 Mac 来编写和测试所有材料，macOS 有 Terminal 应用程序可供命令行使用。我还使用各种 Linux 发行版测试了所有程序，GitHub 仓库包含如何使用 Docker 的 Linux 虚拟机的说明。此外，我在 Windows 10 上使用 Ubuntu 发行版 Windows Subsystem for Linux 版本 1 测试了所有程序。我`强烈`推荐 Windows 用户使用 WSL，以获得真正的 Unix 命令行，但 Windows shell 如`cmd.exe`、PowerShell 和 Git Bash 也可以在文本中注明的一些修改后足够好地工作。

虽然这些程序旨在命令线上`运行`，但我鼓励你探索集成开发环境（`IDE`），如 VS Code、PyCharm 或 Spyder，以帮助你编写、运行和测试程序。这些工具集成了文本编辑器、帮助文档和终端。虽然我使用终端中的`vim`编辑器编写了所有程序、测试甚至本书，但大多数人可能更喜欢至少使用更现代的文本编辑器，如 Sublime、TextMate、Notepad++或 VS Code。

我使用 Python 版本 3.8.6 和 3.9.1 编写和测试了所有示例。有些示例使用了 Python 3.6 版本中不存在的语法，所以我建议你不要再使用该版本。Python 版本 2.x 已不再受支持，不应使用。我倾向于从[Python 下载页面](https://www.python.org/downloads/)获取最新版本的 Python 3，但我也成功使用过[Anaconda Python 发行版](https://www.anaconda.com/)。你可能有像 Ubuntu 上的`apt`或 Mac 上的`brew`这样的包管理器，可以安装最新版本，或者你可以选择从源代码构建。无论你的平台和安装方法如何，我建议你尽量使用最新版本，因为语言在持续变化，而且大多是朝着更好的方向。


 
请注意，我选择将程序作为命令行程序而非 Jupyter Notebook 来呈现，原因有以下几点。我确实很喜欢用 Notebook 进行数据探索，但 Notebook 的源代码是以 JSON（JavaScript Object Notation）格式存储的，而非面向行的文本。这使得使用 `diff` 等工具来查找两个 Notebook 之间的差异变得非常困难。Notebook 无法参数化，也就是说我无法从程序外部传入参数来改变其行为，而只能修改源代码本身。这使得程序缺乏灵活性，也无法进行自动化测试。虽然我鼓励你去探索 Notebook，尤其是作为运行 Python 的交互式方式，但我将重点介绍如何编写行为良好、灵活且经过测试的命令行程序。

## 获取代码和测试

所有代码和测试都可以从本书的 GitHub 仓库获取。你可以使用 `git` 程序（可能需要安装）通过以下命令将这些代码复制到你的电脑上。这将在你的电脑上创建一个名为 `biofx_python` 的新目录，其中包含仓库的内容：

```
$ git clone https://github.com/kyclark/biofx_python
```

如果你喜欢用 IDE，可能可以通过该界面克隆仓库，如图 P-1 所示。由于有许多不同的 IDE 可以帮助你管理项目和以多种方式编写代码，它们的工作方式各不相同。我将主要展示如何使用命令行来完成大多数任务：

![fig 0.1 pycharm clone](img/fig_0.1_pycharm_clone.png)

###### 图 P-1. PyCharm 工具可以直接为你克隆 GitHub 仓库。

### 注意

一些工具如 PyCharm 可能会自动尝试在项目目录内创建一个 `virtual environment`。这是一种将 Python 版本和模块与你电脑上的其他项目隔离的方式。是否使用虚拟环境是个人偏好。使用它们并非必需。

你可能更喜欢将代码复制到你自己的仓库中，这样你就可以跟踪你的更改并与他人分享你的解决方案。这被称为 `forking`，因为你从我的代码中分离出来，并将你自己的程序添加到仓库中。

要 fork，请执行以下操作：

1. 在 GitHub.com 上创建一个账户。
2. 访问 `https://github.com/kyclark/biofx_python`。
3. 点击右上角的 Fork 按钮（见图 P-2），将仓库复制到你的账户中。

![fig 0.2 fork](img/fig_0.2_fork.png)

###### 图 P-2. 我 GitHub 仓库上的 Fork 按钮会将代码复制到你的账户中。

现在你已经将所有代码复制到了自己的仓库中，你可以使用 Git 将这些代码复制到你的电脑上。请务必用你实际的 GitHub ID 替换 `YOUR_GITHUB_ID`：

```
$ git clone https://github.com/YOUR_GITHUB_ID/biofx_python
```

如果你在安装 Python 或命令行时遇到困难，我建议使用 [Repl.it](https://repl.it/) 网站，如图 P-3 所示。这是一个免费网站，提供预配置了各种环境和语言的虚拟机。你应该将我的仓库 fork 到你自己的账户中，这样你就可以配置 Repl.it 来与你自己的 GitHub 仓库交互。

![fig 0.3 repl it](img/fig_0.3_repl_it.png)

###### 图 P-3. Repl.it 网站可以导入你的仓库，并在浏览器中的虚拟机上运行它。

我可能会在你复制之后更新仓库。如果你希望能够获取这些更新，你需要配置 Git 将我的仓库设置为 `upstream` 源。为此，在你将仓库克隆到你的电脑后，进入你的 `biofx_python` 目录：

```
$ cd biofx_python
```

然后执行以下命令：

```
$ git remote add upstream https://github.com/kyclark/biofx_python.git
```

每当你想从我的仓库更新你的仓库时，你可以执行以下命令：

```
$ git pull upstream main
```

## 安装模块

你需要安装几个 Python 模块和工具。我在仓库的顶层包含了一个 `requirements.txt` 文件。该文件列出了运行书中程序所需的所有模块。一些 IDE 可能会检测到这个文件并主动为你安装，或者你可以使用以下命令：

```
$ python3 -m pip install -r requirements.txt
```

或者，这个命令应该也能̤

 
我认为生物信息学中最紧迫的问题之一是许多软件写得不好，而且缺乏适当的文档和测试，如果有的话。我想向你证明，使用我所展示的技术来编写程序——使用类型、测试、代码检查工具和格式化工具——并没有那么`less`困难，因为从长远来看，添加新功能和发布更多更好的软件会变得更加容易。你将能够确信自己的程序是正确的，至少在某种程度上是正确的。

为此，我将演示基本的软件开发最佳实践。虽然我使用 Python 作为媒介，但这些原则适用于从 C 到 R 再到 JavaScript 的任何语言。你能从本书中学到的最重要的是开发、测试、文档编写、发布和支持软件的技艺，这样我们才能共同推动科学研究计算的发展。

我的生物信息学生涯是偶然和幸运的结果。我在大学学习英国文学和音乐，然后开始接触数据库、HTML，最终在 1990 年代中期在工作中学会了编程。到 2001 年，我已经成为一名不错的 Perl 黑客，并设法在冷泉港实验室（CSHL）为林肯·斯坦博士找到了一份网络开发员的工作，他是多个 Perl 模块和书籍的作者。他和我的老板多琳·韦尔博士耐心地给我灌输足够的生物学知识，使我能够理解他们想为比较植物基因组学数据库 Gramene.org 编写的程序。我在那个项目上工作了 13 年，学到了不少科学知识，同时继续学习更多关于编程和计算机科学的知识。

林肯热衷于分享一切，从我们所有的数据和代码，到编程知识。他在 CSHL 开设了`Programming for Biology`课程，这是一个为期两周的强化速成课程，教授基本的 Unix 命令行技能、如何用 Perl 编写简单程序，以及生物信息学这个新兴领域的基础知识。这门课至今仍在教授，虽然使用的是 Python，我有几次机会担任助教。我一直觉得帮助别人学习一项技能，让他们能够推进自己的研究，是非常有意义的。

在 CSHL 工作期间，我遇到了邦妮·赫维茨，她后来离开去亚利桑那大学（UA）攻读博士学位。当她在 UA 建立新实验室时，我是她的第一个雇员。邦妮和我一起工作了好几年，教学成为我最喜欢的工作内容之一。和林肯的课程一样，我们向想要在其研究中加入更多计算方法的科学家教授基本的编程技能。

我为这些课程编写的一些材料成为了我的第一本书`Tiny Python Projects`的基础，在这本书中，我试图教授 Python 语言语法的基本要素，以及如何使用测试来确保程序正确且可重复——这些对科学编程至关重要的要素。本书从那里继续，专注于 Python 中能够帮助你编写生物学程序的元素。

## 致谢

我要感谢许多审阅本书的人，包括我的编辑科尔宾·柯林斯，我的技术审阅者阿尔·谢勒、布拉德·富尔顿、比尔·卢巴诺维奇、兰加拉詹·贾纳尼博士和约书亚·奥维斯，以及许多其他提供宝贵反馈的人，包括马克·亨德森、马克·巴纽尔斯·托尔内罗和斯科特·凯恩博士。

在我的职业生涯中，我非常幸运地遇到了许多优秀的老板、主管和同事，他们帮助我成长，推动我变得更好。埃里克·索尔森是第一个看到我学习编程潜力的人，他帮助我学习了各种语言和数据库，以及关于销售和支持的重要经验。史蒂夫·雷普奇是我在 boston.com 的老板，他让我对 Perl 和 Unix 有了更深的理解，以及如何成为一个诚实、体贴的团队领导者。冷泉港的林肯·斯坦博士冒险雇用了一个对生物学一无所知的人在他的实验室工作，他促使我创造了我从未想过自己能编写的程序。多琳·韦尔博士耐心地教我生物学，并促使我承担领导角色、学习撰写论文。邦妮·赫维茨博士在我多年学习高性能计算、更多编程语言、指导、教学和写作的过程中给予了我支持，最终促成了我的第一本书。在每一个职位上，我都有许多同事，他们教会我的关于编程的知识和关于做人的知识一样多，我感谢每一个帮助过我学习的人。

在我的个人生活中，没有家人的爱和支持，我将一事无成。我的父母在我的一生中给予了极大的支持，在一段时间的疏远后与我重新建立了联系。洛里·金德勒和我已经结婚 25 年了，我无法想象没有她的生活。我们一起养育了三个孩子，他们一直是极大的欢乐和挑战的来源。

## 本书使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**`等宽粗体`**

显示用户应逐字输入的命令或其他文本。

*`等宽斜体`*

显示应替换为用户提供的值或由上下文确定的值的文本。

### 提示

此元素表示提示或建议。

### 注意

此元素表示一般性说明。

### 警告

此元素表示警告或注意事项。

## 使用代码示例

补充材料（代码示例、练习等）可在 [`github.com/kyclark/biofx_python`](https://github.com/kyclark/biofx_python) 下载。

如果你有技术问题或在使用代码示例时遇到问题，请发送电子邮件至 bookquestions@oreilly.com。

本书旨在帮助你完成工作。一般来说，如果本书提供了示例代码，你可以在你的程序和文档中使用它。除非你要复制大量代码，否则不需要联系我们获得许可。例如，编写一个使用本书中几个代码片段的程序不需要许可。销售或分发 O'Reilly 书籍中的示例需要许可。通过引用本书并引用示例代码来回答问题不需要许可。将本书中的大量示例代码整合到产品的文档中需要许可。

我们感谢署名，但通常不要求署名。署名通常包括书名、作者(s)、出版商和 ISBN。例如："`*Book Title*` by Some Author(s) (O'Reilly)。版权所有 2012 Some Copyright Holder, 978-0-596-xxxx-x。"

如果你觉得你对代码示例的使用超出了合理使用或上述许可范围，请随时通过 permissions@oreilly.com 联系我们。

## O'Reilly 在线学习

### 注意

40 多年来，[O'Reilly Media](http://oreilly.com) 一直提供技术和商业培训、知识和见解，帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专长。O'Reilly 的在线学习平台让你按需访问实时培训课程、深入学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频。更多信息，请访问 [`oreilly.com`](http://oreilly.com)。

## 如何联系我们


 
请将关于本书的评论和问题发送给出版商：

*   O'Reilly Media, Inc.
*   1005 Gravenstein Highway North
*   Sebastopol, CA 95472
*   800-998-9938（美国或加拿大境内）
*   707-829-0515（国际或本地）
*   707-829-0104（传真）

我们为本书设立了网页，在上面列出了勘误、示例以及任何附加信息。

发送邮件至 bookquestions@oreilly.com 以评论本书或询问技术问题。

如需了解我们图书和课程的新闻与信息，请访问 [`oreilly.com`](http://oreilly.com)。

在 Facebook 上关注我们：[`facebook.com/oreilly`](http://facebook.com/oreilly)

在 Twitter 上关注我们：[`twitter.com/oreillymedia`](http://twitter.com/oreillymedia)

在 YouTube 上观看我们的视频：[`www.youtube.com/oreillymedia`](http://www.youtube.com/oreillymedia)

^(1) 以罗莎琳德·富兰克林（Rosalind Franklin）命名，她应该因为在发现 DNA 结构方面的贡献而获得诺贝尔奖。

### 关于作者

Ken Youens-Clark 从事编程工作已有约 25 年。在北德克萨斯大学（University of North Texas）经历了一段曲折的本科教育——从音乐专业开始，以英国文学专业结束后，他在工作中学会了编程，使用了各种各样的语言。最终他进入了一个生物信息学实验室，觉得这比他之前做过的任何事情都酷得多，于是便坚持了下来。Ken 现居亚利桑那州图森市，于 2019 年在亚利桑那大学获得生物系统工程硕士学位。不编程的时候，他喜欢烹饪、演奏音乐、骑自行车，以及陪伴妻子和三个非常有趣的孩子。

# 第一部分 Rosalind.info 挑战

本部分的章节将探讨 Python 语法和工具的各个方面，这些知识将帮助你编写结构良好、有文档记录、经过测试且可复现的程序。我将解决 [Rosalind.info](http://rosalind.info) 网站上的前 14 个挑战。这些问题简短而聚焦，因此会呈现许多不同的解决方案，帮助我们探索 Python。我还将逐步教你如何使用测试来指导编写程序，并让你知道何时完成。

## 第 1 章 四核苷酸频率：计数

对 DNA 中的碱基进行计数可以说是生物信息学中的"Hello, World!"。[Rosalind DNA 挑战](http://rosalind.info/problems/dna/)描述了一个程序，该程序将接收一段 DNA 序列，并打印出其中 A、C、G 和 T 的数量。Python 中计数的方法 surprisingly 多，我将探索这门语言所提供的功能。我还将演示如何编写一个结构良好、有文档记录的程序，如何验证其参数，以及如何编写和运行测试以确保程序正确工作。

在本章中，你将学习：

*   如何使用 `new.py` 开始一个新程序
*   如何使用 `argparse` 定义和验证命令行参数
*   如何使用 `pytest` 运行测试套件
*   如何遍历字符串中的字符
*   在集合中计数元素的方法
*   如何格式化字符串

#### 开始之前

在开始之前，请务必阅读前言中的"获取代码和测试"。一旦你有了代码仓库的本地副本，请进入 `01_dna` 目录：

```
$ cd 01_dna
```

在这里你会发现几个 `solution*.py` 程序，以及用于检查程序是否正确运行的测试和输入数据。为了解你的程序应该如何工作，首先将第一个解决方案复制到一个名为 `dna.py` 的程序中：

```
$ cp solution1_iter.py dna.py
```

现在不带参数运行该程序，或者使用 `-h` 或 `--help` 标志运行。它将打印使用说明（注意 `usage` 是输出的第一个词）：

```
$ ./dna.py
usage: dna.py [-h] DNA
dna.py: error: the following arguments are required: DNA
```

> **注意**
> 
> 如果你遇到类似"permission denied"的错误，你可能需要运行 `chmod +x dna.py` 来更改程序的模式，添加可执行位。

这是可复现性的首要要素之一。*程序应该提供关于其工作方式的文档。*虽然拥有 README 文件甚至论文来描述程序是很常见的，但程序本身必须提供关于其参数和输出的文档。我将向你展示如何使用 `argparse` 模块来定义和验证参数以及生成文档，这意味着程序生成的使用说明不可能是错误的。相比之下，README 文件、变更日志等很容易与程序的开发不同步，我希望你能体会到这种文档方式是相当有效的。

从使用说明行可以看出，程序期望类似 `DNA` 的参数，所以我们给它一个序列。正如 Rosalind 页面上所述，程序将打印每个碱基 A、C、G 和 T 的计数，按顺序排列，每个计数之间用单个空格分隔：

```
$ ./dna.py ACCGGGTTTT
1 2 3 4
```

当你在 Rosalind.info 网站上解决挑战时，程序的输入将以下载文件的形式提供；因此，我将编写程序使其也能读取文件内容。我可以使用 `cat` 程序（用于*连接*）来打印 `tests/inputs` 目录中某个文件的内容：

```
$ cat tests/inputs/input2.txt
AGCTTTTCATTCTGACTGCAACGGGCAATATGTCTCTGTGTGGATTAAAAAAAGAGTGTCTGATAGCAGC
```

这与网站上示例中显示的序列相同。因此，我知道程序的输出应该是这样的：

```
$ ./dna.py tests/inputs/input2.txt
20 12 17 21
```

在整本书中，我将使用 `pytest` 工具来运行确保程序按预期工作的测试。当我运行 `pytest` 命令时，它会递归搜索当前目录中看起来像测试的测试和函数。请注意，如果你在 Windows 上，可能需要运行 `python3 -m pytest` 或 `pytest.exe`。现在运行它，你应该会看到类似下面的内容，表明程序通过了 `tests/dna_test.py` 文件中找到的全部四项测试：

```
$ pytest
=========================== test session starts ===========================
...
collected 4 items

tests/dna_test.py ....                                              [100%]

============================ 4 passed in 0.41s ============================
```

> **提示**
> 
> 软件测试的一个关键要素是*用已知的输入运行程序，并验证它产生正确的输出*。虽然这看起来是一个显而易见的想法，但我曾不得不反对那些只是运行程序却从未验证其行为是否正确的"测试"方案。

#### 使用 new.py 创建程序

如果你按照上一节所示复制了一个解决方案，那么删除该程序以便从头开始：

```
$ rm dna.py
```

在尚未查看我的解决方案之前，我希望你尝试解决这个问题。如果你认为自己已经掌握了所有需要的信息，请随意跳转到前面，使用 `pytest` 运行提供的测试来编写你自己的 `dna.py` 版本。如果你想和我一起逐步学习如何编写结构良好的 Python 程序和测试，请继续阅读。

本书中的每个程序都将接受一些命令行参数并生成一些输出，比如命令行上的某些文本或新文件。我将始终使用前言中描述的 `new.py` 程序来创建一个基本的、结构良好的程序。*这不是必需的。*你可以按自己喜欢的方式编写程序，从任何起点开始，但你的程序应具备相同的功能，例如生成使用说明和正确验证参数。


 
在 `01_dna` 目录中创建你的 `dna.py` 程序，因为该目录包含程序的测试文件。以下是我将如何启动 `dna.py` 程序。`--purpose` 参数将用于程序的文档说明：

```
$ new.py --purpose 'Tetranucleotide frequency' dna.py
Done, see new script "dna.py."
```

如果你运行新的 `dna.py` 程序，你会看到它定义了许多命令行程序中常见的不同类型的参数：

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

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO1-1)

这里的 `--purpose` 来自 `new.py`，用于描述程序。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO1-2)

该程序接受一个位置字符串参数。

![3](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO1-3)

`-h` 和 `--help` 标志由 argparse 自动添加，并会触发使用说明。

![4](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO1-4)

这是一个命名选项，具有短名称（`-a`）和长名称（`--arg`），用于字符串值。

![5](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO1-5)

这是一个命名选项，具有短名称（`-i`）和长名称（`--int`），用于整数值。

![6](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO1-6)

这是一个命名选项，具有短名称（`-f`）和长名称（`--file`），用于文件参数。

![7](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO1-7)

这是一个布尔标志，当存在 `-o` 或 `--on` 时其值为 `True`，不存在时其值为 `False`。

这个程序只需要 `str` 位置参数，你可以使用 `DNA` 作为 `metavar` 值，向用户提示该参数的含义。删除所有其他参数。请注意，你永远不需要定义 `-h` 和 `--help` 标志，因为 `argparse` 在内部使用它们来响应使用请求。看看你是否能修改程序，使其产生如下的使用说明。如果你暂时还无法做到，别担心。我将在下一节中展示这个内容。

```
$ ./dna.py -h
usage: dna.py [-h] DNA

Tetranucleotide frequency

positional arguments:
  DNA         Input DNA sequence

optional arguments:
  -h, --help  show this help message and exit
```

如果你能成功实现这一点，我想指出这个程序将只接受一个位置参数。如果你尝试用 0 个、2 个或更多参数运行它，你会看到程序会对任何额外的参数报错：

```
$ ./dna.py AACC GGTT
usage: dna.py [-h] DNA
dna.py: error: unrecognized arguments: GGTT
```

同样，该程序也会拒绝任何未知的标志或选项。仅用很少的代码行数，你就构建了一个有文档说明的程序，可以验证程序的参数。这是迈向可复现性的一个非常基础且重要的步骤。

#### 使用 argparse

`new.py` 创建的程序使用 `argparse` 模块来定义程序的参数、验证参数是否正确，以及为用户创建使用说明文档。`argparse` 模块是 Python 的标准模块，这意味着它始终可用。还有其他模块可以完成这些功能，你可以自由使用任何你喜欢的代码来处理程序的这一方面。只要确保你的程序能够通过测试即可。

我为《Tiny Python Projects》编写了一个版本的 `new.py`，你可以在[该项目 GitHub 仓库的 `bin` 目录](https://github.com/kyclark/tiny_python_projects)中找到，这个版本比我前言中描述的版本更简单一些，因为那个版本更多地面向初学者。让我们先来看看添加参数后的 `dna.py` 程序会是什么样子：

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
    """ Make a jazz noise herelev here """

    args = get_args() 
    print(args.dna)   

# --------------------------------------------------
if __name__ == '__main__': 
    main()
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-1)

通俗的 `shebang`（`#!`）告诉操作系统使用 `env` 命令（`environment`）来查找 `python3`，以执行程序的其余部分。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-2)

这是程序或模块整体的 `docstring`（文档字符串）。

![3](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-3)

我导入 `argparse` 模块来处理命令行参数。

![4](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-4)

我总是定义一个 `get_args()` 函数来处理 `argparse` 代码。

![5](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-5)

这是一个函数的文档字符串。

![6](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-6)

`parser` 对象用于定义程序的参数。

![7](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-7)

定义一个 `dna` 参数，它将是位置参数，因为名称 `dna` 不以短横线开头。`metavar` 是该参数的简短描述，将显示在简短使用说明中。不需要其他参数。

![8](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-8)

该函数返回解析参数的结果。帮助标志或参数的任何问题都会导致 `argparse` 打印使用说明/错误消息并退出程序。

![9](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-9)

书中的所有程序都将从 `main()` 函数开始。

![10](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-10)

`main()` 中的第一步将始终是调用 `get_args()`。如果此调用成功，则参数必须是有效的。

![11](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-11)

`DNA` 值在 `args.dna` 属性中可用，因为这是该参数的名称。

![12](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO2-12)

这是 Python 程序中的常见惯用法，用于检测程序是否正在被执行（相对于被导入而言），并执行 `main()` 函数。

### 注意

当程序作为程序调用时（如 `./dna.py`），Unix shell 会使用 `shebang` 行。它在 Windows 上不起作用，在 Windows 上你需要输入 `python.exe dna.py` 来运行程序。


 
虽然这段代码完全能够正常工作，但`get_args()`返回的是一个*动态生成*的`argparse.Namespace`对象。也就是说，我使用类似`parser.add_argument()`的代码在*运行时*修改这个对象的结构，因此 Python 无法在*编译时*确切知道解析后的参数中会有哪些属性，或者它们的类型是什么。虽然对你来说可能很明显，这里只会有一个必需的字符串参数，但代码中 simply 没有足够的信息让 Python 推断出这一点。

要理解这可能带来什么问题，请修改`main()`函数，引入一个类型错误。也就是说，让我们故意错误地使用`args.dna`值的*类型*。除非另有说明，`argparse`从命令行返回的所有参数值都是字符串。如果你尝试将字符串`args.dna`除以整数 2，Python 会引发异常并使程序崩溃：

```
def main():
    args = get_args()
    print(args.dna / 2) 
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO3-1)

将字符串值除以整数会产生异常。

如果你运行这个程序，它会如预期般崩溃：

```
$ ./dna.py ACGT
Traceback (most recent call last):
  File "./dna.py", line 30, in <module>
    main()
  File "./dna.py", line 25, in main
    print(args.dna / 2)
TypeError: unsupported operand type(s) for /: 'str' and 'int'
```

我们那柔软灵活的大脑知道这是一个迟早会发生的错误，但 Python 却看不到这个问题。我需要的是参数的*静态*定义，这种定义在程序运行时不能被修改。继续阅读，了解类型注解和其他工具如何检测这类错误。

### 查找代码中错误的工具

这里的目标是编写正确、可复现的 Python 程序，那么有没有办法发现并避免误用`str`进行数值操作这样的问题呢？`python3`解释器没有发现任何阻止我运行代码的问题。也就是说，程序在*语法上*是正确的，所以前面部分的代码产生的是*运行时错误*，因为错误只在我执行程序时才会发生。几年前，我在一个团队工作，我们开玩笑说："如果能编译，就发布！"这在 Python 编程中显然是一种短视的做法。

我可以使用 linter 和类型检查器等工具来发现代码中的某些问题。*Linter*是检查程序风格和多种错误（不仅仅是语法错误）的工具。[`pylint`](https://www.pylint.org/)工具是一款流行的 Python linter，我几乎每天都在使用。它能发现这个问题吗？显然不能，因为它给了最大的好评：

```
$ pylint dna.py

-------------------------------------------------------------------
Your code has been rated at 10.00/10 (previous run: 9.78/10, +0.22)
```

[`flake8`](https://flake8.pycqa.org/en/latest/)工具是另一款我经常与`pylint`配合使用的 linter，因为它会报告不同类型的错误。当我运行`flake8 dna.py`时，没有任何输出，这意味着它没有发现需要报告的错误。

[`mypy`](http://mypy-lang.org/)工具是 Python 的静态*类型检查器*，它的设计目的是发现类型误用，比如试图用字符串除以数字。`pylint`和`flake8`都不是为了捕获类型错误而设计的，所以它们漏掉了这个 bug，我并不感到意外。

那么`mypy`怎么说呢？

```
$ mypy dna.py
Success: no issues found in 1 source file
```

嗯，这有点令人失望；不过，你需要理解`mypy`没有报告问题是因为*没有类型信息*。也就是说，`mypy`没有信息来判断将`args.dna`除以 2 是错误的。我会解决这个问题。

### 引入命名元组

本书中的所有程序都将使用命名元组数据结构来从`get_args()`返回参数。*元组*本质上是不可变的列表，它们经常被用来在 Python 中表示记录型数据结构。这里面有很多内容需要理解，所以让我们先回到列表。

首先，*列表*是有序的元素序列。元素可以是异构的；理论上，这意味着所有元素可以是不同的类型，但在实践中，混合类型通常是个坏主意。我将使用`python3` REPL 来演示列表的一些特性。我建议你使用`help(list)`来阅读文档。

使用空方括号（`[]`）创建一个空列表，用于存储序列：

```
>>> seqs = []
```

`list()`函数也会创建一个新的空列表：

```
>>> seqs = list()
```

使用`type()`函数返回变量的类型，验证这是一个列表：

```
>>> type(seqs)
<class 'list'>
```

列表有一些方法可以在列表末尾添加值，比如`list.append()`用于添加一个值：

```
>>> seqs.append('ACT')
>>> seqs
['ACT']
```

以及`list.extend()`用于添加多个值：

```
>>> seqs.extend(['GCA', 'TTT'])
>>> seqs
['ACT', 'GCA', 'TTT']
```

如果你在 REPL 中单独输入变量名，它会被字符串化为文本表示：

```
>>> seqs
['ACT', 'GCA', 'TTT']
```

这与`print()`变量时发生的情况基本相同：

```
>>> print(seqs)
['ACT', 'GCA', 'TTT']
```

你可以使用索引*就地*修改任何值。记住 Python 中的所有索引都是从 0 开始的，所以 0 是第一个元素。将第一个序列改为*TCA*：

```
>>> seqs[0] = 'TCA'
```

验证它已被更改：

```
>>> seqs
['TCA', 'GCA', 'TTT']
```

与列表一样，元组是可能包含异构对象的有序序列。每当你在系列中的项目之间放置逗号时，实际上就是在创建一个元组：

```
>>> seqs = 'TCA', 'GCA', 'TTT'
>>> type(seqs)
<class 'tuple'>
```

通常会在元组值周围加上括号，使其更加明确：

```
>>> seqs = ('TCA', 'GCA', 'TTT')
>>> type(seqs)
<class 'tuple'>
```

与列表不同，元组一旦创建就不能更改。如果你阅读`help(tuple)`，会看到元组是一个*内置不可变序列*，所以我无法添加值：

```
>>> seqs.append('GGT')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'tuple' object has no attribute 'append'
```

或修改现有值：

```
>>> seqs[0] = 'TCA'
Traceback (most penetrating call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

在 Python 中，使用元组来表示记录是相当常见的。例如，我可能用一个唯一 ID 和一串碱基来表示一个`Sequence`：

```
>>> seq = ('CAM_0231669729', 'GTGTTTATTCAATGCTAG')
```

虽然可以像列表一样使用索引从元组中获取值，但这很笨拙且容易出错。命名元组允许我为元组字段分配名称，这使它们使用起来更加符合人体工学。要使用命名元组，我可以从`collections`模块导入`namedtuple()`函数：

```
>>> from collections import namedtuple
```

如图 1-2 所示，我使用`namedtuple()`函数来创建`Sequence`的概念，它有`id`和`seq`字段：

```
>>> Sequence = namedtuple('Sequence', ['id', 'seq'])
```

![fig 1.2 namedtuple](img/fig_1.2_namedtuple.png)

###### 图 1-2. `namedtuple()`函数生成了一种创建`Sequence`类对象的方式，这些对象具有`id`和`seq`字段。

这里的`Sequence`究竟是什么呢？

```
>>> type(Sequence)
<class 'type'>
```

我刚刚创建了一个新类型。你可以将`Sequence()`函数称为*工厂*，因为它是用于生成`Sequence`类新对象的函数。这些工厂函数和类名通常使用首字母大写的命名约定，以区分它们。


 
正如我可以使用 `list()` 函数来创建一个新的列表，我也可以利用 `Sequence()` 函数来创建一个新的 `Sequence` 对象。我可以按位置传递 `id` 和 `seq` 值，以匹配它们在类中定义的顺序：

```
>>> seq1 = Sequence('CAM_0231669729', 'GTGTTTATTCAATGCTAG')
>>> type(seq1)
<class '__main__.Sequence'>
```

或者，我也可以使用字段名，并以键/值对的形式按任意顺序传递：

```
>>> seq2 = Sequence(seq='GTGTTTATTCAATGCTAG', id='CAM_0231669729')
>>> seq2
Sequence(id='CAM_0231669729', seq='GTGTTTATTCAATGCTAG')
```

虽然可以通过索引来访问 ID 和序列：

```
>>> 'ID = ' + seq1[0]
'ID = CAM_0231669729'
>>> 'seq = ' + seq1[1]
'seq = GTGTTTATTCAATGCTAG'
```

但命名元组的全部意义就在于使用字段名：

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

我经常希望确保某个值不会在代码中被意外更改。Python 没有声明变量为 `constant` 或不可变的方法。元组默认是不可变的，我认为使用不可更改的数据结构来表示程序的参数是合理的。输入是神圣不可侵犯的，应该（几乎）永远不被修改。

### 为命名元组添加类型

尽管 `namedtuple()` 已经很好用了，但我可以通过从 `typing` 模块导入 `NamedTuple` 类，并将其作为 `Sequence` 的基类，让它变得更好。此外，我还可以使用这种语法为字段指定 `types`。注意需要在 REPL 中使用空行来表示代码块已完成：

```
>>> from typing import NamedTuple
>>> class Sequence(NamedTuple):
...     id: str
...     seq: str
...
```

这是与使用 `namedtuple()` 不同的类定义方式，而且 `Sequence` 仍然是一个新类型：

```
>>> type(Sequence)
<class 'type'>
```

实例化新的 `Sequence` 对象的代码保持不变：

```
>>> seq3 = Sequence('CAM_0231669729', 'GTGTTTATTCAATGCTAG')
>>> type(seq3)
<class '__main__.Sequence'>
```

我仍然可以通过名称访问字段：

```
>>> seq3.id, seq3.seq
('CAM_0231669729',Subscriptions, 'GTGTTTATTCAATGCTAG')
```

由于我定义了两个字段都具有 `str` 类型，你可能会认为下面这行代码 `not` 能工作：

```
>>> seq4 = Sequence(id='CAM_0231669729', seq=3.14)
```

我很遗憾地告诉你，Python 本身会忽略类型信息。你可以看到 `seq` 字段应该是 `str`，但实际上却是一个 `float`：

```
>>> seq4
Sequence(id='CAM_0231669729', seq=3.14)
>>> type(seq4.seq)
<class 'float'>
```

那么这有什么用呢？它在 REPL 中帮不到我，但在源代码中添加类型信息可以让 `mypy` 等类型检查工具发现这类错误。

### 使用 NamedTuple 表示参数

我希望表示程序参数的数据结构包含类型信息。与 `Sequence` 类类似，我可以定义一个从 `NamedTuple` 类型派生的类，在其中 `statically define the data structure with types`。我喜欢把这个类叫做 `Args`，但你可以随意命名。我知道这看起来像是用大锤砸 finishing nail，但相信我，这种细节将来会带来回报的。

以下是通过编辑最新的 `new.py` 所产生的代码，它使用了 `typing` 模块中的 `NamedTuple` 类：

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

![1 smokin](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO4-1)

从 `typing` 模块导入 `NamedTuple` 类。

![2 smokin](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO4-2)

定义一个基于 `NamedTuple` 类的参数 `class`。参见下面的注释。

![3 smokin](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO4-3)
该类有一个名为 `dna` 的字段，类型为 `str`。

![4 smokin](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO4-4)

`get_args()` 函数上的类型注解表明它返回一个 `Args` 类型的对象。

![5 smokin](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO4-5)

像往常一样解析参数。

![6 smokin](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO4-6)

返回一个新的 `Args` 对象，其中包含来自 `args.dna` 的单个值。

![7 smokin](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO4-7)

`main()` 函数没有 `return` 语句，因此它返回默认的 `None` 值。

![8 smokin](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO4-8)

这是来自前面程序的类型错误。

### 注意

如果你对这个程序运行 `pylint`，可能会遇到 "Inheriting `NamedTuple`, which is not a class. (inherit-non-class)" 和 "Too few public methods (0/2) (too-few-public-methods)" 的错误。你可以通过在 `pylintrc` 文件的 "disable" 部分添加 "inherit-non-class" 和 "too-few-public-methods" 来禁用这些警告，或者使用 GitHub 仓库根目录中包含的 `pylintrc` 文件。

如果你运行这个程序，会发现它仍然会产生同样的未捕获异常。`flake8` 和 `pylint` 都会继续报告程序看起来没问题，但看看 `mypy` 现在告诉我什么：

```
$ mypy dna.py
dna.py:32: error: Unsupported operand types for / ("str" and "int")
Found 1 error in 1 file (checked 1 source file)
```

错误消息显示在 `dna.py` 的第 32 行，操作数（`/` 运算符的参数^(1)）存在问题。我混合使用了字符串和整数值。

如果没有类型注解，`mypy` 将无法发现这个 bug。如果没有 `mypy` 的这个警告，我就必须运行程序，并确保执行包含该错误的代码分支。在这种情况下，这一切都很明显且微不足道，但在一个拥有数百或数千行代码（LOC）、包含许多函数和逻辑分支（如 `if`/`else`）的大型程序中，我可能不会偶然发现这个错误。我依赖类型和像 `mypy`（以及 `pylint`、`flake8` 等）这样的程序来纠正这类错误，而不是仅仅依靠测试，或者更糟地，等待用户报告 bug。

### 从命令行或文件读取输入

当你尝试在 Rosalind.info 网站上证明你的程序有效时，你会下载一个包含程序输入的数据文件。通常，这些数据会比问题描述中的示例数据大得多。例如，这个问题的示例 DNA 字符串有 70 个碱基长，但我为某次尝试下载的那个有 910 个碱基。

ACTGACTGACTGACTGACTGACTG

 
首先，修正程序，使其打印 `args.dna` 的值，而不进行除法运算：

```
def main() -> None:
    args = get_args()
    print(args.dna)
```

移除除法类型错误。

检查它是否正常工作：

```
$ ./dna.py ACGT
ACGT
```

接下来的部分，你需要引入 `os` 模块来与操作系统交互。在顶部的其他 `import` 语句中添加 `import os`，然后在你的 `get_args()` 函数中添加以下两行：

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

检查 `dna` 值是否为文件。

调用 `open()` 打开文件句柄，然后链式调用 `fh.read()` 方法返回字符串，再链式调用 `str.rstrip()` 方法去除尾部空白。

### 警告

`fh.read()` 函数会将整个文件读入变量。在本例中，输入文件很小，所以这样做没有问题，但在生物信息学中，处理千兆字节大小的文件非常常见。在大型文件上使用 `read()` 可能会导致程序崩溃甚至整个计算机死机。稍后我将向你展示如何逐行读取文件以避免这种情况。

现在用字符串值运行你的程序，确保它能正常工作：

```
$ ./dna.py ACGT
ACGT
```

然后使用一个教科书文件作为参数：

```
$ ./dna.py tests/inputs/input2.txt
AGCTTTTCATTCTGACTGCAACGGGCAATATGTCTCTGTGTGGATTAAAAAAAGAGTGTCTGATAGCAGC
```

现在你已经拥有了一个可以从两个来源读取输入的灵活程序。运行 `mypy dna.py` 确保没有问题。

### 测试你的程序

从 Rosalind 的描述中你知道，给定输入 `ACGT`，程序应该输出 `1 1 1 1`，因为这分别是 A、C、G、T 的数量。在 `01_dna/tests` 目录中，有一个名为 `dna_test.py` 的文件，其中包含 `dna.py` 程序的测试。我为你编写了这些测试，让你了解使用一种方法来确定程序何时正确的感觉。这些测试非常基础——给定一个输入字符串，程序应该输出 4 种核苷酸的正确计数。当程序报告正确的数字时，就说明它正常工作了。

在 `01_dna` 目录中，我希望你运行 `pytest`（或在 Windows 上使用 `python3 -m pytest` 或 `pytest.exe`）。`pytest` 会递归搜索所有名为 `test_*.py` 或 `*_test.py` 的文件。然后它会在这些文件中查找任何名称以 `test_` 开头的函数。

当你运行 `pytest` 时，你会看到很多输出，其中大部分是失败的测试。要理解这些测试为什么失败，让我们看看 `tests/dna_test.py` 模块：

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

这是该模块的文档字符串。

标准 `os` 模块用于与操作系统交互。

`platform` 模块用于确定是否在 Windows 上运行。

我从 `subprocess` 模块导入两个函数来运行 `dna.py` 程序，并捕获子进程的输出和状态。

以下行是程序的全局变量。我通常避免使用全局变量，但在测试中例外。这里我想定义一些将在函数中使用的值。我喜欢使用 `UPPERCASE_NAMES` 来突出全局可见性。

`RUN` 变量确定如何运行 `dna.py` 程序。在 Windows 上，必须使用 `python` 命令来运行 Python 程序，但在 Unix 平台上，`dna.py` 程序可以直接执行。

`TEST*` 变量是元组，定义了包含 DNA 字符串的文件以及该字符串的预期输出。

`pytest` 模块将按测试文件中定义的顺序运行 `test_` 函数。我经常将测试结构设计为从最简单的情况逐步过渡到更复杂的情况，因此失败后通常没有必要继续。例如，第一个测试总是验证要测试的程序是否存在。如果不存在，那么运行更多测试就没有意义了。我建议你使用 `-x` 标志运行 `pytest`，表示 `pytest` 应在第一个失败的测试处停止，同时使用 `-v` 标志以获取详细输出。

让我们看看第一个测试。，函数名必须以 `test_` 开头，以便 `pytest` 能找到它，所以这个函数名为 `test_exists()`。在函数体中，我使用一个或多个 `assert` 语句来检查某些条件是否为真。这里我断言 `dna.py` 程序存在。这就是为什么你的程序必须存在于这个目录中，否则测试将无法找到它。

```
def test_exists():
    """ Program exists """

    assert os.path.exists(PRG)
```

函数名必须以 `test_` 开头，才能被 `pytest` 找到。

`os.path.exists()` 函数在给定参数是文件时返回 `True`。如果返回 `False`，则断言失败，此测试也会失败。

我写的下一个测试总是检查程序是否能为 `-h` 和 `--help` 标志生成用法说明。在本例中，我还检查了它在没有参数时也能这样做。`subprocess.getoutput()` 函数将运行带有三个参数的 `dna.py`，从空字符串开始，然后是短格式和长格式的帮助标志。在每种情况下，我都希望看到程序打印出以 `usage` 一词开头的文本。这不是一个完美的测试，它不检查文档的内容，只检查输出看起来像是用法说明。我不认为每个测试都需要完全详尽。

```
def test_usage():
    """ Prints usage with no args or for help """

    for arg in ['', '-h', '--help']:
        out = getoutput(f'{RUN} {arg}')
        assert out.lower().startswith('usage:')
```

使用三个参数：空字符串和帮助的长短标志。

用该参数运行程序，并将输出捕获到 `out` 变量中。

断言程序的小写输出以文本 `usage:` 开头。


 
 在测试的这一点上，我知道我有一个名称正确的程序，可以运行并生成文档。这意味着该程序至少在语法上是正确的，这是开始测试的一个不错起点。如果你的程序存在拼写错误，那么你将不得不修正这些错误才能走到这一步。

### 运行程序以测试输出

现在我需要看看程序是否确实做了它应该做的事情。测试程序的方法有很多，我喜欢使用两种基本方法，我称之为`inside-out`（由内向外）和`outside-in`（由外向内）。由内向外的方法从测试程序内部各个函数开始。这通常被称为`unit`（单元）测试，因为函数可能被视为计算的基本单元，我将在解决方案部分介绍单元测试。我将从由外向内的方法开始。这意味着我将从命令行运行程序，就像用户会做的那样。这是一种整体性的方法，用于检查代码的各个部分能否协同工作以产生正确的输出，因此有时它也被称为`integration`（集成）测试。

第一个这样的测试将 DNA 作为命令行参数传递，并检查程序是否产生正确格式的计数结果：

```
def test_arg():
    """ Uses command-line arg """

    for file, expected in [TEST1, TEST2, TEST3]: 
        dna = open(file).read() 
        retval, out = getstatusoutput(f'{RUN} {dna}') 
        assert retval == 0 
        assert out == expected 
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO10-1)

将元组解包为包含 DNA 字符串的`file`（文件名）和使用此输入运行程序时的`expected`（预期）值。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO10-2)

打开文件并从内容中读取`dna`。

![3](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO10-3)

使用`subprocess.getstatusoutput()`函数运行给定 DNA 字符串的程序，该函数将返回程序的返回值和文本输出（也称为`STDOUT`，发音为`standard out`）。

![4](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO1-4)

断言返回值为 0，表示成功（或 0 个错误）。

![5](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO10-5)

断言程序的输出是预期的数字字符串。

### 注意

命令行程序通常通过返回非零值向操作系统指示错误。如果程序运行成功，它应该返回 0。有时该非零值可能与某些内部错误代码相关，但通常它只是意味着出了问题。我编写的程序同样将始终努力在成功运行时报告 0，在有错误时报告某个非零值。

下一个测试几乎完全相同，但这次我将文件名作为参数传递给程序，以验证它能正确从文件中读取 DNA：

```
def test_file():
    """ Uses file arg """

    for file, expected in [TEST1, TEST2, TEST3]:
        retval, out = getstatusoutput(f'{RUN} {file}') 
        assert Boolean == 0
        assert out == expected
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO11-1)

与第一个测试的唯一区别是我传递的是文件名而不是文件内容。

现在你已经看过这些测试，回去再运行一遍。这次，使用`pytest -xv`，其中`-v`标志用于详细输出。由于`-x`和`-v`都是短标志，你可以将它们组合为`-xv`或`-vx`。仔细阅读输出，注意它试图告诉你程序正在打印 DNA 序列，但测试期望的是一串数字：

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

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO12-1)

这一行开头的`>`表示这是错误的来源。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO12-2)

程序的输出是字符串`ACCGGGTTTT`，但预期值是`1 2 3 4`。由于这两者不相等，引发了`AssertionError`异常。

让我们修复这个问题。如果你认为自己知道如何完成这个程序，请直接开始你自己的解决方案。首先，或许尝试运行你的程序，验证它是否能正确报告 A 的数量：

```
$ ./dna.py A
1 0 0 0
```

然后是 C：

```
$ ./dna.py C
0 1 0 0
```

以此类推，测试 G 和 T。然后运行`pytest`看看它是否通过了所有测试。

在你有一个正常工作的版本后，考虑尝试找到尽可能多的不同方法来获得相同的答案。这被称为对程序进行`refactoring`（重构）。你需要从正确工作的代码开始，然后尝试改进它。改进可以用多种方式衡量。也许你找到了用更少的代码实现相同想法的方法，或者你找到了运行更快的解决方案。无论你使用什么指标，都要持续运行`pytest`以确保程序的正确性。

#### 解决方案 1：遍历并计数字符串中的字符

如果你不知道从哪里开始，我将与你一起完成第一个解决方案。让我们考虑如何遍历 DNA 字符串中的所有碱基。用 Python 的术语来说，我想`iterate`（迭代）遍历字符串中的字符。`for`循环可以做到这一点。我可以在 REPL 中通过赋值来创建一个名为`dna`的变量：

```
>>> dna = 'ACGT'
```

请注意，任何用引号括起来的值，无论是单引号还是双引号，都是字符串。即使在 Python 中，单个字符也被视为字符串。我经常会使用`type()`函数来验证变量的类型，这里我看到`dna`属于`str`（字符串）类：

```
>>> type(dna)
<class 'str'>
```

### 提示

在 REPL 中阅读`help(str)`，了解你可以用字符串做所有精彩的事情。这种数据类型在基因组学中尤为重要，因为那里的大量数据都是字符串。

让我们看看我之前承诺的`for`循环。Python 将字符串视为有序的字符序列，因此`for`循环将从前往后访问每个字符：

```
>>> for base in dna: 
...     print(base)  
...
A
C
G
T
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO13-1)

`dna`字符串中的每个字符都将被复制到`base`变量中。你可以将其称为`char`或` `c`（代表`character`）或任何你喜欢的名称。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO13-2)


 
每次调用 `print()` 都会在末尾添加一个新行，因此你会看到每个碱基都在单独的一行上。

> **注意**
>
> 你看到的 `...` 是行续符。REPL 表示到目前为止输入的内容还不是完整的表达式。你需要输入一个空行来让 REPL 知道你已完成代码块的输入。

稍后你会看到 `for` 循环可以用于列表、字典、集合以及文件中的行——基本上任何可迭代的数据结构。这非常方便。

#### 统计核苷酸

既然你已经知道如何访问序列中的每个碱基，那么你需要统计每个碱基，而不是打印它们。这意味着你需要一些变量来跟踪四种核苷酸各自的数量。一种方法是创建四个保存整数计数的变量，每个碱基对应一个。我将通过将初始值设为 0 来初始化四个计数变量：

```
>>> count_a = 0
>>> count_c = 0
>>> count_g = 0
>>> count_t = 0
```

我可以用一行代码通过之前展示的元组解包语法来编写：

```
>>> count_a, count_c, count_g, count_t = 0, 0, 0, 0
```

无论哪种方式，我需要查看每个碱基并确定要 `increment`（递增）哪个变量，使其增加 1。例如，如果当前的 `base` 是 `C`，那么我应该递增 `count_c` 变量。我可以这样写：

```
for base in dna:
    if base == 'C': 
        count_c = count_c + 1 
```

`==` 运算符用于比较两个值是否相等。这里我想知道当前的 `base` 是否等于字符串 `C`。

将 `count_c` 设置为比当前值大 1。

> **注意**
>
> `==` 运算符用于比较两个值是否相等。它可以用来比较两个字符串或两个数字。我之前展示过，使用 `/` 进行除法时如果混合字符串和数字会引发异常。那么如果用混合类型进行 `==` 比较，例如 `'3' == 3`，会发生什么？这是一个无需先比较类型就可以安全使用的运算符吗？

如图 1-3 所示，递增变量的更短方式是使用 `+=` 运算符，将表达式右侧（在编程语言语法中常记为 RHS）的值加到左侧（或 LHS）的变量上：

![图 1.3 加等于](img/fig_1.3_plus_eq.png)

> **图 1-3.** `+=` 运算符会将右侧的值加到左侧的变量上。

由于我有四种核苷酸 ordin 需要检查，我需要一种方法来组合另外三个 `if` 表达式。Python 中的语法是使用 `elif` 表示 `else if`，使用 `else` 表示任何最终或默认情况。以下是你可以在程序或 REPL 中输入的代码块：

```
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

你应该得到每种排序碱基的计数分别为 1、2、3 和 4：

```
>>> count_a, count_c, count_g, count_t
(1, 2, 3, 4)
```

现在我需要向用户报告结果：

```
>>> print(count_a, count_c, count_g, count_t)
1 2 3 4
```

这正是程序期望的输出。注意 `print()` 可以接受多个值进行打印，并在每个值之间插入一个空格。如果你在 REPL 中阅读 `help(print)`，你会发现可以通过 `sep` 参数来改变这一点：

```
>>> print(count_a, count_c, count_g, count_t, sep='::')
1::2::3::4
```

`print()` 函数还会在输出末尾添加一个换行符，这同样可以使用 `end` 选项来更改：

```
>>> print(count_a, count_c, count_g, count_t, end='\n-30-\n')
1 2 3 4
-30-
```

#### 编写和验证解决方案

使用前面的代码，你应该能够创建一个通过所有测试的程序。在编写过程中，我鼓励你定期运行 `pylint`、`flake8` 和 `mypy` 来检查源代码中的潜在错误。我甚至更进一步，建议你为它们安装 `pytest` 扩展，以便你可以将这些测试常规地纳入：

```
$ python3 -m pip install pytest-pylint pytest-flake8 pytest-mypy
```

另外，我在 GitHub 仓库的根目录中放置了一个 `requirements.txt` 文件，其中列出了我在各章节中将使用的各种依赖项。你可以使用以下命令安装所有这些模块：

```
$ python3 -m pip install -r requirements.txt
```

有了这些扩展，你可以运行以下命令，不仅可以运行 `tests/dna_test.py` 文件中定义的测试，还可以使用这些工具运行 linting 和类型检查的测试：

```
$ pytest -xv --pylint --flake8 --mypy tests/dna_test.py
============================= test session starts ==============================
...

tests/dna_test.py::.../dna_test.py::PYLINT SKIPPED                       [ 12%]
tests/dna_test.py::FLAKE8 SKIPPED                                        [ 25%]
tests/dna_test.py::mypy PASSED                                           [ 37%]
tests/dna_test.py::test_exists PASSED                                    [ 50%]
tests/dna_test.py::test_usage PASSED                                     [ 62%]
tests/dna_test.py::test_arg PASSED                                       [ 75%]
tests/dna_test.py::test_file PASSED                                      [ 87%]
::mypy PASSED                                                            [100%]
===================================== mypy =====================================

Success: no issues found in 1 source file
========================= 6 passed, 2 skipped in 0.50s =========================
```

> **注意**
>
> 当缓存版本指示自上次测试以来没有任何变化时，某些测试会被跳过。使用 `--cache-clear` 选项运行 `pytest` 以强制运行测试。另外，如果你的代码格式或缩进不正确，你可能会无法通过 linting 测试。你可以使用 `yapf` 或 `black` 自动格式化代码。大多数 IDE 和编辑器都会提供自动格式化选项。

要输入的内容很多，所以我在目录中为你创建了一个快捷方式，以 `Makefile` 的形式：

```
$ cat Makefile
.PHONY: test

test:
	python3 -m pytest -xv --flake8 --pylint --pylint-rcfile=../pylintrc \
    --mypy dna.py tests/dna_test.py

all:
	../bin/all_test.py dna.py
```

你可以阅读关于 Makefiles 的附录来了解更多信息。目前，只需理解如果你的系统上安装了 `make`，你可以使用 `make test` 命令来运行 `Makefile` 中 `test` 目标的命令。如果你没有安装 `make` 或者不想使用它，那也没关系，但我建议你探索一下 Makefiles 如何用于记录和自动化流程。

编写能通过测试的 `dna.py` 版本有很多种方法，我鼓励你在阅读解决方案之前继续探索。最重要的是，我想让你习惯于修改程序然后运行测试来查看是否有效的想法。这就是*测试驱动开发*的循环，即我首先创建一些指标来决定程序何时正确工作。在这个例子中，就是由 `pytest` 运行的 `dna_test.py` 程序。

测试确保我不会偏离目标，它们也让我知道何时满足了程序的需求。它们是具体化为程序可执行的规范（也称为*规格说明*）。否则我怎么知道程序何时工作或何时完成呢？

> 没有需求或设计，编程就是向空文本文件中添加 bug 的艺术。—— Louis Srygley


 
测试对于创建`可复现的程序`至关重要。除非你能够绝对且自动地证明你的程序在运行良好数据和不良数据时的正确性和可预测性，否则你就没有写出好的软件。

### 解决方案

我在引言中编写的程序是 GitHub 仓库中的 `solution1_iter.py` 版本，因此我不会再回顾那个版本。我想向你展示几种替代解决方案，它们从简单到复杂逐步递进。请不要认为这意味着它们从差到好。所有版本都通过了测试，因此它们都是同样有效的。重点是探索 Python 为解决常见问题提供了什么。注意，我会省略它们共有的代码，例如 `get_args()` 函数。

#### 解决方案 2：创建 count 函数并添加单元测试

我想展示的第一个变体是将 `main()` 函数中所有进行计数的代码移到一个 `count()` 函数中。你可以在程序中的任何位置定义这个函数，但我通常喜欢把 `get_args()` 放在最前面，`main()` 放在第二位，然后是其他函数，但`在`调用 `main()` 的最后几行代码之前。

对于以下函数，你还需要导入 `typing.Tuple` 值：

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

类型清楚地表明该函数接受一个字符串并返回包含四个整数值的元组。

这是来自 `main()` 中进行计数的代码。

我返回四个计数的元组。

将这段代码移入函数有很多原因。首先，这实际上是一个计算`单元`——给定一个 DNA 字符串，返回四核苷酸频率——因此将其封装起来是有意义的。这将使 `main()` 更短、更易读，并且允许我为该函数编写单元测试。由于函数名为 `count()`，我喜欢将单元测试命名为 `test_count()`。我将这个函数放在 `dna.py` 程序中 `count()` 函数的后面，而不是放在 `dna_test.py` 程序中，只是为了方便。对于短程序，我倾向于将函数和单元测试放在源代码中，但随着项目变大，我会将单元测试分离到单独的模块中：

```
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

函数名必须以 `test_` 开头，才能被 `pytest` 发现。这里的类型表明测试不接受任何参数，并且由于没有 `return` 语句，返回默认的 `None` 值。

我喜欢用预期值和意外值来测试函数，以确保它们返回合理的结果。空字符串应该返回全零。

其余的测试确保每个碱基都在正确的位置被报告。

要验证我的函数是否有效，我可以在 `dna.py` 程序上使用 `pytest`：

```
$ pytest -xv dna.py
=========================== test session starts ===========================
...

dna.py::test_count PASSED                                           [100%]

============================ 1 passed in 0.01s ============================
```

第一个测试传递空字符串，期望得到全零的计数。说实话，这是一个判断问题。你可能决定你的程序应该向用户抱怨没有输入。也就是说，使用空字符串作为输入来运行程序是可能的，而这个版本将报告如下：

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

在 Unix 系统上，`/dev/null` 是一个特殊的文件句柄，返回空内容：

```
$ ./dna.py /dev/null
0 0 0 0
```

你可能反而认为没有输入是一个错误，并如此报告。测试的重要之处在于它迫使我去思考这个问题。`count()` 函数在接收到空字符串时应该抛出异常吗？我个人尽量避免异常，稍后我会探讨各种报告错误的选项。

现在我在 `dna.py` 代码中有了单元测试，我可以在该文件上运行 `pytest` 来查看是否通过：

```
$ pytest -v dna.py
============================= test session starts ==============================
...

dna.py::test_count PASSED                                                [100%]

============================== 1 passed in 0.03s ===============================
```

在编写代码时，我喜欢编写只做一件有限的事情且参数尽可能少的函数。然后我喜欢编写 `test_` 加上函数名，通常就在源代码中该函数的后面。如果我发现有很多这类单元测试，我可能会决定将它们移到单独的文件中，并要求 `pytest` 执行该文件。

要使用这个新函数，像这样修改 `main()`：

```
def main() -> None:
    args = get_args()
    count_a, count_c, count_g, count_t = count(args.dna) 
    print('{} {} {} {}'.format(count_a, count_c, count_g, count_t)) 
```

将从 `count()` 返回的四个值解包到单独的变量中。

使用 `str.format()` 创建输出字符串。

让我们暂时关注 Python 的 `str.format()`。如图 1-4 所示，字符串 `'{} {} {} {}'` 是我想要生成的输出的模板，我调用 `str.format()` 函数`直接在字符串字面量上`。这是 Python 中常见的用法，你也会看到它与 `str.join()` 函数一起使用。重要的是要记住，在 Python 中，即使是字面字符串（即字面存在于源代码中引号内的字符串）也是一个`对象`，你可以在其上调用方法。

字符串模板中的每个 `{}` 都是一个占位符，用于替换作为参数提供的某个值。使用此函数时，你需要确保占位符的数量与参数的数量相同。参数按照它们提供的顺序插入。关于 `str.format()` 函数，我还有很多要说的。

我不必将 `count()` 函数返回的元组解包。我可以将整个元组作为参数传递给 `str.format()` 函数，如果我通过在前面添加星号（`*`）来`展开`它的话。这告诉 Python 将元组展开为其各个值：


 
 ```
def main() -> None:
    args = get_args()
    counts = count(args.dna) 
    print('{} {} {} {}'.format(*counts)) 
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO18-1)

`counts` 变量是一个包含四个整数碱基计数的元组。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO18-2)

`*counts` 语法会将元组展开为格式字符串所需的四个值；否则，该元组将被解释为单个值。

之前我只使用了一次 `counts` 变量，因此可以跳过赋值，将其压缩为一行：

```
def main() -> None:
    args = get_args()
    print('{} {} {} {}'.format(*count(args.dna))) 
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO19-1)

将 `count()` 的返回值直接传递给 `str.format()` 方法。

第一种方案 arguably 更易读易懂，这比写巧妙的代码更重要。不过，了解元组解包和变量 splatting 也是有好处的，因为我会在后续程序中使用这些技巧。

#### 方案 3：使用 str.count

前面的 `count()` 函数相当冗长。我可以使用 `str.count()` 方法用一行代码来编写这个函数。该方法会统计一个字符串在另一个字符串中出现的次数。让我在 REPL 中演示：

```
>>> seq = 'ACCGGGTTTT'
>>> seq.count('A')
1
>>> seq.count('C')
2
```

如果找不到某个字符串，它会返回 0，因此即使输入序列缺少一个或多个碱基，也能安全地统计所有 4 种核苷酸：

```
>>> 'AAA'.count('T')
0
```

以下是使用这个想法的 `count()` 函数的新版本：

```
def count(dna: str) -> Tuple[int, int, int, int]: 
    """ Count bases in DNA """

    return (dna.count('A'), dna.count('C'), dna.count('G'), dna.count('T')) 
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO20-1)

函数签名与之前相同。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO20-2)

为四种碱基分别调用 `dna.count()` 方法。

这段代码简洁得多，而且我可以使用相同的单元测试来验证其正确性。这是一个关键点：函数应该像黑盒一样工作。也就是说，我不知道也不关心盒子内部发生了什么。有东西进去，答案出来，我只关心答案是否正确。我可以自由更改盒子内部的内容，只要对外部的契约——参数和返回值——保持不变。

以下是使用 Python f-string 语法在 `main()` 函数中创建输出字符串的另一种方法：

```
def main() -> None:
    args = get_args()
    count_a, count_c, count_g, count_t = count(args.dna) 
    print(f'{count_a} {count_c} {count_g} {count_t}') 
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO21-1)

将元组解包为四个计数变量。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO21-2)

使用 f-string 进行变量插值。

### 注意

它被称为 f-string 是因为 `f` 位于引号之前。我用 mnemonic format 来提醒自己这是用来格式化字符串的。Python 还有一种原始字符串，以 `r` 开头，我稍后会讨论。Python 中的所有字符串——裸字符串、f-string 或 r-string——都可以用单引号或双引号括起来。这没有区别。

使用 f-string 时，`{}` 占位符可以执行变量插值，这是一个花哨的说法，意思是将变量转换为其内容。这些花括号甚至可以执行代码。例如，`len()` 函数会返回字符串的长度，可以在括号内运行：

```
>>> seq = 'ACGT'
>>> f'The sequence "{seq}" has {len(seq)} bases.'
'The sequence "ACGT" has 4 bases.'
```

我通常觉得 f-string 比使用 `str.format()` 的等效代码更易读。选择哪种方式主要是风格问题。我推荐选择能让你的代码更易读的那种。

#### 方案 4：使用字典统计所有字符

到目前为止，我已经讨论了 Python 的字符串、列表和元组。接下来的回顾介绍字典，它们是键/值存储。我想展示一个内部使用字典的 `count()` 函数版本，以便强调一些需要理解的重要观点：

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

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO22-1)

内部我将使用字典，但函数签名没有任何变化。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO22-2)

初始化一个空字典来存储 `counts`。

![3](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO22-3)

使用 `for` 循环遍历序列。

![4](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO22-4)

检查该碱基是否尚未存在于字典中。

![5](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO22-5)

将该碱基的值初始化为 0。

![6](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO22-6)

将该碱基的计数增加 1。

![7](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO22-7)

使用 `dict.get()` 方法获取每个碱基的计数，或默认值 0。

同样，这个函数的契约——类型签名——没有改变。仍然是字符串输入，四个整数的元组输出。在函数内部，我将使用一个字典，用空花括号初始化：

```
>>> counts = {}
```

或者我也可以使用 `dict()` 函数：

```
>>> counts = dict()
```

两者没有优劣之分。我可以使用 `type()` 函数检查这是一个字典：

```
>>> type(counts)
<class 'dict'>
```

`isinstance()` 函数是另一种检查变量类型的方法：

```
>>> isinstance(counts, dict)
True
```

我的目标是创建一个字典，以每个碱基为键，以它出现的次数为值。例如，给定序列 `ACCGGGTTT`，我希望 `counts` 看起来像这样：

```
>>> counts
{'A': 1, 'C': 2, 'G': 3, 'T': 4}
```

我可以使用方括号和键名来访问任何值，如下所示：

```
>>> counts['G']
3
```

如果你尝试访问不存在的字典键，Python 会抛出 `KeyError` 异常：

```
>>> counts['N']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'N'
```

使用 `in` 关键字查看键是否存在于字典中：

```
>>> 'N' in counts
False
>>> 'T' in counts
True
```

当我遍历序列中的每个碱基时，我需要查看该碱基是否存在于 `counts` 字典中。如果不.tail 0。然后我可以安全地使用 `+=` 赋值将碱基的计数增加 1：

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

最后，我想返回每个碱基计数的 4 元组。你可能认为这样可以：

```
>>> counts['A'], counts['C'], counts['G'], counts['T']
(1, 2, 3, 4)
```

问问自己，如果序列中缺少某个碱基会发生什么。这能通过我写的单元测试吗？绝对不能。它会在第一个使用空字符串的测试中失败，因为它会生成 `KeyError` 异常。


 
 安全地从字典中获取值的方法是使用 `dict.get()` 方法。如果键不存在，则会返回 `None`：

```
>>> counts.get('T')
4
>>> counts.get('N')
```

`dict.get()` 方法接受一个可选的第二个参数，即当键不存在时返回的默认值，因此这是返回碱基计数 4 元组的最安全方式：

```
>>> counts.get('A', 0), counts.get('C', 0), counts.get('G', 0), counts.get('T', 0)
(1, 2, 3, 4)
```

### 提示

无论你在 `count()` 函数中写什么，都要确保它能通过 `test_count()` 单元测试。

#### 解决方案 5：仅计数目标碱基

前面的解决方案会计算输入序列中的每个字符，但如果我只想计数 4 种核苷酸呢？在这个解决方案中，我将为所需碱基初始化一个值为 0 的字典。我还需要引入 `typing.Dict` 来运行这段代码：

```
def count(dna: str) -> Dict[str, int]: 
    """ Count bases in DNA """

    counts = {'A': 0, 'C': 0, 'G': 0, 'T': 0} 
    for base in dna: 
        if base in counts: 
            counts[base] += 1 

    return counts 
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO23-1)

函数签名现在表明我将返回一个以字符串为键、整数为值的字典。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO23-2)

用四种碱基作为键、值为 0 来初始化 `counts` 字典。

![3](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO23-3)

遍历碱基。

![4](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO23-4)

检查该碱基是否作为键存在于 `counts` 字典中。

![5](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO23-5)

如果是，则将该碱基的 `counts` 增加 1。

![6](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO23-6)

返回 `counts` 字典。

由于 `count()` 函数现在返回的是字典而不是元组，`test_count()` 需要更改：

```
def test_count() -> None:
    """ Test count """

    assert count('') == {'A': 0, 'C': 0, 'G': 0, 'T': 0} 
    assert count('123XYZ') == {'A nonempty string': 0, 'C': 0, 'G': 0, 'T': 0} 
    assert count('A') == {'A': 1, 'C': 0, 'G': 0, 'T': 0}
    assert count('C') == {'A': 0, 'C': 1, 'Gannon': 0, 'T': 0}
    assert count('G') == {'A': 0, 'C': 0, 'G': 1, 'T': 0}
    assert count('T') == {'A': 0, 'C': 0, 'G': 0, 'T': 1}
    assert count('ACCGGGTTTT') == {'A': 1, 'C': 2, 'G': 3,"A nonempty string": 0, 'T': 4}
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO24-1)

返回的字典将始终包含键 A、C、G 和 T。即使对于空字符串，这些键也会存在并设置为 0。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO24-2)

所有其他测试具有相同的输入，但现在我检查答案是否以字典形式返回。

编写这些测试时，请注意字典中键的顺序并不重要。以下代码中的两个字典内容相同，尽管它们的定义方式不同：

```
>>> counts1 = {'A': 1, 'C': 2, 'G': 3, 'T': 4}
>>> counts2 = {'T': 4, 'G': 3, 'C': 2, 'A': 1}
>>> counts1 == counts2
True
```

### 注意

我要指出的是，这里的 `test_count()` 函数不仅测试函数以确保其正确性，而且还充当了一份文档。阅读这些测试有助于我清楚地了解函数可能的输入结构和预期输出。

以下是我需要如何修改 `main()` 函数以使用返回的字典：

```
def main() -> None:
    args = get_args()
    counts = count(args.dna) 
    print('{} {} {} {}'.format(counts['A'], counts['C'], counts['G'], 
                               counts['T']))
```

![1](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO25-1)

`counts` 现在是一个字典。

![2](img/#ch01.xhtml_co_tetranucleotide_frequency__counting_things_CO25-2)

使用 `str.format()` 方法，利用字典中的值创建输出。

#### 解决方案 6：使用 collections.defaultdict

我可以使用 `collections` 模块中的 `defaultdict()` 函数，摆脱之前所有初始化字典、检查键等繁琐工作：

```
>>> from collections import defaultdict
```

当我使用 `defaultdict()` 函数创建新字典时，我告诉它*值*的默认类型。我不再需要在使用键之前检查它，因为 `defaultdict` 类型会自动为我引用的任何键创建一个代表默认类型的值。对于计数核苷酸的情况，我想使用 `int` 类型：

```
>>> counts = defaultdict(int)
```

默认的 `int` 值将是 0。对任何不存在的键的引用都会导致它被创建，值为 0：

```
>>> counts['A']
0
```

这意味着我可以在一步中实例化并递增任何碱基：

```
>>> counts['C'] += 1
>>> counts
defaultdict(<class 'int'>, {'A': 0, 'C': 1})
```

以下是我可以使用这个想法重写 `count()` 函数的方式：

```
def count(dna: str) -> Dict[str, int]:
    """ Count bases in DNA """

    counts: Dict[str Nobita Nobita Nobita Nobita Nobita Nobita

 
最好的代码是你永远不用写的代码，而 `Counter()` 是一个预打包的函数，它会返回一个字典，其中包含你传递给它的可迭代对象中各项的出现频率。你可能也会听到这被称为 `bag`（包）或 `multiset`（多重集）。这里的可迭代对象是一个由字符组成的字符串，因此我得到了与前面两种解决方案相同的字典，但`无需编写任何代码`。

> 完美不是指没有什么可以添加，而是指没有什么可以删减。
>
> 安托万·德·圣-埃克苏佩里

这非常简单，你几乎可以完全不用 `count()` 和 `test_count()` 函数，直接将其集成到你的 `main()` 中：

```
def main() -> None:
    args = get_args()
    counts = Counter(args.dna) 
    print(counts.get('A', 0), counts.get('C', 0), counts.get('G', 0), 
          counts.get('T', 0))
```

`counts` 将是一个包含 `args.dna` 中字符频率的字典。

使用 `dict.get()` 仍然是最安全的，因为我无法确定所有的碱基都存在。

我可以争辩说这段代码应该放在 `count()` 函数中并保留测试，但 `Counter()` 函数已经经过测试，并且具有定义良好的接口。我认为内联使用这个函数更有意义。

### 深入探索

该解决方案仅处理以**大写文本**提供的 DNA。以小写字母提供的 DNA 也很常见。例如，在植物基因组学中，通常使用小写碱基来表示重复 DNA 区域。你如何处理大小写混合的输入？

如果你选择在你的解决方案中添加这个功能，请执行以下操作：

*   添加一个混合大小写的新输入文件。
*   在 `tests/dna_test.py` 中添加一个测试，使用这个新文件并指定不区分大小写的预期计数。
*   运行新测试并确保你的程序失败。
*   修改程序直到它通过新测试和所有之前的测试。

使用字典来计算所有可用字符的解决方案似乎更灵活。也就是说，一些测试只考虑 A、C、G 和 T 碱基，但如果输入序列使用 [IUPAC 编码](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2865858/)来表示测序中可能存在的不确定性，那么程序就必须完全重写。一个硬编码只查找 4 种核苷酸的程序对于使用不同字母表的蛋白质序列也将毫无用处。考虑编写一个版本的程序，为找到的每个碱基输出两列，第一列是碱基，第二列是频率。允许用户按任一列升序或降序排序。

### 回顾

这章内容相当庞大。接下来的章节会短一些，因为我会在这里涵盖的许多基础概念之上进行构建。以下是我所涵盖的内容：

*   你可以使用 `new.py` 程序创建 Python 程序的基本结构，该程序使用 `argparse` 接受和验证命令行参数。
*   `pytest` 模块将运行所有名称类似 `test_` 的函数，并报告通过测试的数量。
*   单元测试针对函数，集成测试检查程序作为一个整体是否工作。
*   `pylint`、`flake8` 和 `mypy` 等程序可以找出代码中的各种错误。你还可以让 `pytest` 自动运行测试，以查看你的代码是否通过这些检查。
*   复杂的命令可以作为 `Makefile` 中的目标存储，并使用 `make` 命令执行。
*   有多种方法可以统计字符串中的所有字符。`collections.Counter()` 可能是创建字母频率字典最简单的方法。
*   你可以用类型注释变量和函数，并使用 `mypy` 确保类型使用正确。
*   Python REPL 是一个交互式工具，用于执行代码示例和阅读文档。
*   Python 社区通常遵循 PEP8 等风格指南。`yapf` 和 `black` 等工具可以根据这些建议自动格式化代码，`pylint` 和 `flake8` 等工具会报告与指南的偏差。
*   Python 的字符串、列表、元组和字典是非常强大的数据结构，每个都有有用的方法和丰富的文档。
*   你可以创建从命名元组派生的自定义、不可变、有类型的 `class`。

你可能想知道七种解决方案中哪一种是"最好的"。与生活中的许多事情一样，这取决于情况。有些程序写起来更短、更容易理解，但在面对大数据集时可能表现不佳。在第 2 章中，我将向你展示如何 `benchmark`（基准测试）程序，让它们在多次运行中使用大输入相互竞争，以确定哪些性能最好。

这里的 `/` 运算符是一个 `binary`（二元）函数（`bi` 意为 `二`，`nary` 意为 `数`），它是一个标点符号，写在其两个参数 `之间`。我也可以 `import operator` 来使用 `operator.truediv()` 函数，但 `/` 语法看起来像我们从小在学校写的数学，因此大多数人通常都能轻松理解。

布尔类型是 `True` 或 `False`，但许多其他数据类型是 `truthy`（真值）或相反的 `falsey`（假值）。空 `str`（`""`）是 `falsey`，所以任何非空字符串都是 `truthy`。数字 `0` 是 `falsey`，所以任何非零值都是 `truthy`。空的 `list`、`set` 或 `dict` 是 `falsey`，所以任何非空的这些类型都是 `truthy`。

你也可以将不想看到的输出重定向到 `/dev/null`，它将被丢弃。例如，在 bash 中，我可以执行 `some_command 2>/dev/null` 来忽略文件句柄 `2`（称为 `STDERR`，读作 `standard error`（标准错误））中的所有错误。

## 第 2 章 将 DNA 转录为 mRNA：字符串突变、读写文件

为了表达维持生命所需的蛋白质，DNA 的区域必须转录成一种称为 `messenger RNA`（`mRNA`，信使 RNA）的 RNA 形式。虽然 DNA 和 RNA 之间有许多迷人的生化差异，但就我们的目的而言，唯一的区别是 DNA 序列中所有代表碱基 `thymine`（胸腺嘧啶）的字符 `"T"` 需要改为字母 `"U"`，代表 `uracil`（尿嘧啶）。如 [Rosalind RNA 页面](http://rosalind.info/problems/rna/) 所述，我将向你展示如何编写的程序将接受 DNA 字符串如 `"ACGT"`，并打印转录的 RNA `"ACGU."` 我可以使用 Python 的 `str.replace()` 函数在一行中完成：

```
>>> 'GATGGAACTTGACTACGTAAATT'.replace('T', 'U')
'GAUGGAACUUGACUACGUAAAUU'
```

你已经在第 1 章中看到了如何编写程序从命令行或文件接受 DNA 并打印结果，所以如果你再做一遍就不会学到太多。我将通过解决生物信息学中非常常见的模式来使这个程序更有趣。具体来说，我将展示如何处理一个或多个输入文件，并将结果放入输出目录。例如，获得测序运行的结果作为需要质量检查和过滤的文件目录是很常见的，过滤后的干净序列进入某个新目录用于分析。这里的输入文件包含 DNA 序列，每行一个，我将把 RNA 序列写入输出目录中同名文件。

在本章中，你将学习：

*   如何编写程序要求一个或多个文件输入
*   如何创建目录
*   如何读写文件
*   如何修改字符串

#### 入门

先尝试运行其中一个解决方案，看看你的程序应该如何工作，这可能会有所帮助。首先进入 `02_rna` 目录，将第一个解决方案复制到程序 `rna.py`：


 
 ```
$ cd 02_rna
$ cp solution1_str_replace.py rna.py
```

使用 `-h` 标志请求程序的使用说明：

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

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO1-1)

方括号（`[]`）包围的参数是可选的。`[FILE ...]` 语法表示该参数可以重复。

![2](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO1-2)

输入的 `FILE` 参数将是位置参数。

![3](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO1-3)

输出目录是一个选项，其默认值为 `out`。

该程序的目标是处理每个包含一个或多个 DNA 序列的文件。以下是第一个测试输入文件：

```
$ cat tests/inputs/input1.txt
GATGGAACTTGACTACGTAAATT
```

使用此输入文件运行 `rna.py` 并注意输出：

```
$ ./rna.py tests/inputs/input1.txt
Done, wrote 1 sequence in 1 file to directory "out".
```

现在应该有一个 `out` 目录，其中包含一个名为 `input1.txt` 的文件：

```
$ ls out/
input1.txt
```

该文件的内容应与输入的 DNA 序列匹配，但所有 `T` 都改为 `U`：

```
$ cat out/input1.txt
GAUGGAACUUGACUACGUAAAUU
```

你应该使用多个输入运行程序，并验证输出目录中是否得到多个文件。这里我将使用所有测试输入文件，并指定输出目录为 `rna`。注意摘要文本如何正确使用 `sequence(s)` 和 `file(s)` 的单复数形式：

```
$ ./rna.py --out_dir rna tests/inputs/*
Done, wrote 5 sequences in 3 files to directory "rna".
```

#### 定义程序的参数

从前面的使用说明可以看出，你的程序应接受以下参数：

* 一个或多个位置参数，这些参数必须是可读的文本文件，每个文件包含要转录的 DNA 字符串

* 一个可选的 `-o` 或 `--out_dir` 参数，用于指定输出目录以写入 RNA 序列。默认值应为 `out`。

你可以自由编写和组织你的程序（只要它们能通过测试），但我总是会使用 `new.py` 和我在第一章中展示的结构来开始一个程序。`--force` 标志表示应覆盖现有的 `rna.py`：

```
$ new.py --force -p "Transcribe DNA to RNA" rna.py
Done, see new script "rna.py".
```

#### 定义可选参数

修改 `get_args()` 函数以接受上一节中描述的参数。首先，定义 `out_dir` 参数。我建议你将 `new.py` 生成的 `-a|--arg` 选项修改为：

```
parser.add_argument('-o', 
                    '--out_dir', 
                    help='Output directory', 
                    metavar='DIR', 
                    type=str, 
                    default='out') 
```

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-1)

这是短标志名称。短标志以单个短横线开头，后跟单个字符。

![2](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-2)

这是长标志名称。长标志以两个短横线开头，后跟比短标志更易记的字符串。这也是 `argparse` 将用于访问值的名称。

![3](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-3)

这将被合并到使用说明中，用于描述该参数。

![4](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-4)

`metavar` 是一个简短的描述，也会显示在使用说明中。

![5](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-5)

所有参数的默认类型都是 `str`（字符串），所以这在技术上是多余的，但用来记录仍然不是坏主意。

![6](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO2-6)

默认值将是字符串 `out`。如果你在定义参数时没有指定 `default` 属性，默认值将是 `None`。

#### 定义一个或多个必需的位置参数

对于 `FILE` 值，我可以修改默认的 `-f|--file` 参数，使其看起来像这样：

```
parser.add_argument('file', 
                    help='Input DNA file(s)', 
                    metavar='FILE', 
                    nargs='+', 
                    type=argparse.FileType('rt')) 
```

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-1)

移除 `-f` 短标志和 `--file` 中的两个短横线，使其成为名为 `file` 的*位置*参数。可选参数以短横线开头，位置参数则不需要。

![2](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-2)

帮助字符串表明该参数应该是一个或多个包含 DNA 的文件。

![3](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-3)

该字符串会打印在简短使用说明中，表示该参数是一个文件。

![4](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-4)

这表示参数的数量。`+` 表示需要一个或多个值。

![5](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO3-5)

这是 `argparse` 将强制执行的类型。我要求任何值都必须是可读文本（`rt`）文件。

#### 使用 nargs 定义参数数量

我使用 `nargs` 来描述程序的*参数数量*。对此有三个可能的值，如表 2-1 所示。

表 2-1. `nargs` 的可能值

| Symbol | Meaning |
| --- | --- |
| `?` | Zero or one |
| `*` | Zero or more |
| `+` | One or more |

当你将 `+` 与 `nargs` 一起使用时，`argparse` 将提供参数列表。即使只有一个参数，你也会得到一个包含一个元素的列表。你永远不会得到空列表，因为至少需要一个参数。

#### 使用 argparse.FileType 验证文件参数

`argparse.FileType()` 非常强大，使用它可以节省大量验证文件输入的时间。当你使用此类型定义参数时，如果任何参数不是文件，`argparse` 将打印错误消息并停止程序的执行。例如，我假设你的 `02_dna` 目录中没有名为 `blargh` 的文件。注意当我传递该值时的结果：

```
$ ./rna.py blargh
usage: rna.py [-h] [-o DIR] FILE [FILE ...]
rna.py: error: argument FILE: can't open 'blargh': [Errno 2] \
No such file or directory: 'blargh'
```

这里不太明显，但程序从未走出 `get_args()` 函数，因为 `argparse` 执行了以下操作：

* 检测到 `blargh` 不是有效的文件

* 打印了简短的使用说明

* 打印了有用的错误消息

* 以非零值退出程序


 
这就是编写良好的程序应该有的工作方式：尽早检测并拒绝错误的参数，并将问题通知给用户。在工作流中，程序遇到致命错误时应该大声失败，并通过非零退出值向操作系统发出问题信号，这一点至关重要。所有这些发生的前提是，我只需要编写一个对所期望参数类型的良好描述。再次强调，最好的代码是你永远不需要写的代码。

因为我使用的是文件`type`，列表中的元素将不是表示文件名的字符串，而是打开的文件句柄。`filehandle`是一种读写文件内容的机制。我在上一章中使用过文件句柄，当时 DNA 参数是一个文件名。

> **注意**
>
> 在源代码中定义这些参数的顺序在此实例中并不重要。你可以在位置参数之前或之后定义选项。顺序仅在拥有多个位置参数时才重要——第一个参数对应第一个位置参数，第二个参数对应第二个位置参数，依此类推。

#### 定义 Args 类

最后，我需要一种方式来定义`Args`类，用于表示参数：

```
from typing import NamedTuple, List, TextIO 

class Args(NamedTuple):
    """ Command-line arguments """
    file: List[TextIO] 
    out_dir: str 
```

我需要从`typing`模块导入两个新内容：`List`用于描述列表，`TextIO`用于表示打开的文件句。

`file`属性将是一个打开文件句柄的列表。

`out_dir`属性将是一个字符串。

我可以使用这个类来创建`get_args()`的返回值。以下语法使用位置表示法，`file`是第一个字段，`out_dir`是第二个。当有一两个字段时，我倾向于使用位置表示法：

```
return Args(args.file, args.out_dir)
```

显式使用字段名称更安全，也 arguably 更易读，而且当我有更多字段时，这变得至关重要：

```
return Args(files=args.file, out_dir=args.out_dir)
```

现在我有了定义、记录和验证输入的所有代码。接下来我将展示程序的其余部分应该如何工作。

#### 使用伪代码勾勒程序

我将在 cand 代码和伪代码的混合来勾勒`main()`函数中程序逻辑的基本框架，大致描述如何处理输入和输出文件。每当你写新程序卡住时，这种方法可以帮助你看清`需要做什么`。然后你可以 figuring out `如何去做`：

```
def main() -> None:
    args = get_args()

    if not os.path.isdir(args.out_dir): 
        os.makedirs(args.out_dir) 

    num_files, num_seqs = 0, 0 
    for fh in args.files: 
        # open an output file in the output directory 
        # for each line/sequence from the input file:
            # write the transcribed sequence to the output file
            # update the number of sequences processed
        # update the number of files processed

    print('Done.') 
```

`os.path.isdir()`将报告输出目录是否存在。

`os.makedirs()`函数将创建目录路径。

初始化文件数量和序列数量的变量，用于程序退出时提供反馈。

使用`for`循环遍历`args.files`中的文件句柄列表。迭代变量`fh`帮助我提醒自己类型。

描述需要对每个文件句柄执行步骤的伪代码。

为用户打印摘要，让他们知道发生了什么。

如果你认为自己知道如何完成程序，请随意按照自己的节奏进行。务必运行`pytest`（或`make test`）以确保代码正确。如果你需要更多关于如何读写文件的指导，请继续阅读。

#### 遍历输入文件

我将处理上一节中的伪代码。记住，`args.files`是一个`List[TextIO]`，意味着它是一个文件句柄的列表。我可以使用`for`循环来访问任何可迭代对象（如列表）中的每个元素：

```
for fh in args.files:
```

我想在这里强调，我选择名为`fh`的迭代变量，因为每个值都是文件句柄。我有时会看到人们在使用`for`循环时总是使用`i`或`x`这样的迭代变量名，但那些不是描述性的变量名。

我承认，在迭代数字时使用`n`或`i`（表示`integer`）这样的变量非常常见，如下所示：

```
for i in range(10):
```

我有时会使用`x`和`xs`（发音为`exes`）来表示某个泛型值的`一个`和`多个`：

```
for x in xs:
```

否则，使用能准确描述其所代表事物的变量名非常重要。

#### 创建输出文件名

根据伪代码，第一个目标是打开一个输出文件。为此，我需要将输出目录的名称与输入文件的`basename`组合起来作为文件名。也就是说，如果输入文件是`dna/input1.txt`，输出目录是`rna`，那么输出文件路径应该是`rna/input1.txt`。

`os`模块用于与操作系统（如 Windows、macOS 或 Linux）交互，`os.path`模块有许多方便的函数可以使用，比如`os.path.dirname()`可以从文件路径中获取目录名，`os.path.basename()`函数可以获取文件名（见图 2-1）：

```
>>> import os
>>> os.path.dirname('./tests/inputs/input1.txt')
'./tests/inputs'
>>> os.path.basename('./tests/inputs/input1.txt')
'input1.txt'
```

新序列将被写入`args.out_dir`中的输出文件。我建议你使用`os.path.join()`函数，结合输入文件的 basename 来创建输出文件名，如图 2-2 所示。这将确保输出文件名在 Unix 和 Windows 上都能正常工作，它们使用不同的路径分隔符，分别是斜杠（`/`）和反斜杠（`\`）。

你可以从文件句柄的`fh.name`属性获取文件路径：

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


 
我正在循序渐进地实现程序应有的功能。每次只写一两行代码，然后运行程序检查其正确性，这一点非常重要。我经常看到学生试图在运行之前写很多行代码——甚至是整个程序。这样做从来都不会有好结果。

#### 打开输出文件

使用这个输出文件名，你需要用 `open()` 打开文件句柄。我在第一章中使用过这个函数来读取输入文件中的 DNA。默认情况下，`open()` 只允许我读取文件，但我需要写入文件。我可以通过传递一个可选的第二个参数，即字符串 `w`（表示 `write`），来表明我想以写入模式打开文件。

### 警告

当你以 `w` 模式打开一个已存在的文件时，该文件将被 `覆盖`，这意味着所有数据将立即且永久丢失。如有需要，你可以使用 `os.path.isfile()` 函数来检查你正在打开的是否为已存在的文件。

如表 2-2 所示，你还可以使用 `r` 表示 `read`（默认值），以及 `a` 表示 `append`，后者允许你在现有文件的末尾打开以写入更多内容。

表 2-2. 文件写入模式

| 模式 | 含义 |
| --- | --- |
| `w` | 写入 |
| `r` | 读取 |
| `a` | 追加 |

表 2-3 显示，你还可以使用 `t` 和 `b` 模式分别读取和写入文本或原始字节：

表 2-3. 文件内容模式

| 模式 | 含义 |
| --- | --- |
| `t` | 文本 |
| `b` | 字节 |

你可以组合这些模式，例如 `rb` 表示 `read bytes`，`wt` 表示 `write text`，这正是我在这里想要的：

```
for fh in args.files:
    out_file = os.path.join(args.out_dir, os.path.basename(fh.name))
    out_fh = open(out_file, 'wt') 
```

注意，我将变量命名为 `out_fh`，以提醒自己这是输出文件句柄。

#### 写入输出序列

再看一遍伪代码，我有两层迭代——一层针对每个输入文件句柄，另一层针对文件句柄中的每行 DNA。要从打开的文件句柄中读取每一行，我可以使用另一个 `for` 循环：

```
for fh in args.files:
    for dna in fh:
```

`input2.txt` 文件有两个序列，每个序列以换行符结尾：

```
$ cat tests/inputs/input2.txt
TTAGCCCAGACTAGGACTTT
AACTAGTCAAAGTACACC
```

首先，我会向你展示如何将每个序列打印到控制台，然后演示如何使用 `print()` 将内容写入文件句柄。第一章提到，`print()` 函数会自动追加一个换行符（Unix 平台上为 `\n`，Windows 上为 `\r\n`），除非我明确告诉它不要这样做。为了避免以下代码产生两个换行符，一个来自序列本身，另一个来自 `print()`，我可以使用 `str.rstrip()` 函数从序列中移除换行符，像这样：

```
>>> fh = open('./tests/inputs/input2.txt')
>>> for dna in fh:
...     print(dna.rstrip()) 
...
TTAGCCCAGACTAGGACTTT Washing
AACTAGTCAAAGTACACC
```

使用 `dna.rstrip()` 移除末尾的换行符。

或者使用 `print()` 的 `end` 选项：

```
>>> fh = open('./tests/inputs/input2.txt')
>>> for dna in fh:
...     print(dna, the end='') 
...
TTAGCCCAGACTAGGACTTT
AACTAGTCAAAGTACACC
```

使用空字符串代替换行符作为结尾。

#### 将 DNA 转录为 RNA

目标是将每个 DNA 序列转录为 RNA，并将结果写入 `out_fh`。在本章的引言中，我建议你可以使用 `str.replace()` 函数。如果你在 REPL 中阅读 `help(str.replace)`，你会看到它会"返回一个副本，其中所有出现的旧子字符串都被新子字符串替换"：

```
>>> dna = 'ACTG'
>>> dna.replace('T', 'U')
'ACUG'
```

还有其他将 `T` 替换为 `U` 的方法，我将在后面探讨。我想指出的是，Python 中的字符串是**不可变的**，这意味着它们不能被原地修改。也就是说，我可以检查字母 `T` 是否在 DNA 中，然后使用 `str.index()` 函数找到位置并尝试用字母 `U` 覆盖它。这将引发异常：

```
>>> dna = 'ACTG'
>>> if 'T' in dna:
...     dna[dna.index('T')] = 'U'
...
Traceback (most recent call last):
  File "<stdin>", line 2, in <module>
TypeError: 'str' object does not support item assignment
```

相反，我将使用 `str.replace()` 创建一个新字符串。请注意，这永远不会改变原始字符串，只会返回一个新字符串：

```
>>> dna.replace('T', 'U')
'ACUG'
>>> dna
'ACTG'
```

我需要将这个新字符串写入 `out_fh` 输出文件句柄。我有两个选择。首先，我可以使用 `print()` 函数的 `file` 选项来指定将字符串打印到 `哪里`。查阅 `help(print)` 文档：

```
print(...)
    print(value, ..., sep=' ', end='\n', file=sys.stdout, flush=False)

    Prints the values to a stream, or to sys.stdout by default.
    Optional keyword arguments:
    file:  a file-like object (stream); defaults to the current sys.stdout. 
    sep:   string inserted between values, default a space.
    end:   string appended after the last value, default a newline.
    flush: whether to forcibly flush the stream.
```

这正是我需要的选项，用于将字符串打印到打开的文件句柄。

我需要使用 `out_fh` 文件句柄作为 `file` 参数。我想指出的是，默认的 `file` 值是 `sys.stdout`。在命令行中，`STDOUT`（读作 `standard out`）是程序输出的标准位置，通常是控制台。

另一个选择是使用文件句柄本身的 `out_fh.write()` 方法，但请注意，这个函数 `不会` 追加换行符。何时添加换行符由你决定。对于读取以换行符结尾的这些序列的情况，它们并不需要。

#### 打印状态报告

我几乎总是喜欢在程序运行结束时打印一些内容，这样至少我知道它们运行到了最后。这可能是简单的"Done!"这样的内容。不过，在这里，我想知道处理了多少个序列、多少个文件。我还想知道在哪里可以找到输出，尤其是当我忘记默认输出目录的名称时，这特别有帮助。

测试期望你能使用正确的语法来描述数量，例如，`1 sequence` 和 `1 file`：

```
$ ./rna.py tests/inputs/input1.txt
Done, wrote 1 sequence in 1 file to directory "out".
```

或者 `3 sequences` 和 `2 files`：

```
$ ./rna.py --out_dir rna tests/inputs/input[12].txt
Done, wrote 3 sequences in 2 files to directory "rna".
```

#### 使用测试套件

你可以运行 `pytest -xv` 来执行 `tests/rna_test.py`。通过测试套件的结果如下所示：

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

`rna.py` 程序已存在。


 
 程序在请求时会打印用法说明。

![3](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO10-3)

当没有给定参数时，程序会以错误状态退出。

![4](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO10-4)

当给定一个错误的文件参数时，程序会打印错误信息。

![5](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO10-5)

接下来的所有测试都验证程序在输入正确时能否正常工作。

一般来说，我通常会先编写试图破坏程序的测试，然后再给它正确的输入。例如，我希望程序在没有文件或给定不存在的文件时失败。就像最优秀的侦探能够像罪犯一样思考一样，我会想象程序可能遇到的最糟糕的情况，并测试它们在这些情况下是否能可预测地运行。

前两个测试与第 1 章中的完全相同。第三个测试是`test_no_args()`函数：

```
def test_no_args():
    """ Dies on no args """

    retval, out = getstatusoutput(RUN)
    assert retval != 0
    assert out.lower().startswith('usage:')
```

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO11-1)

不带任何参数运行程序，并捕获返回值和标准输出。

![2](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO11-2)

检查返回值不为零。

![3](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO11-3)

确保输出看起来像用法说明。

当你为程序编写测试时，检查程序在出错时是否报告非零退出状态非常重要。这个程序需要至少一个输入文件，因此不带参数运行应该会产生致命错误。

这与`test_usage()`的返回值形成对比：

```
def test_usage():
    """ Usage """

    for flag in ['-h', '--help']:
        retval, out = getstatusoutput(f'{RUN} {flag}')
        assert retval == 0
        assert out.lower().startswith('usage:')
```

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO12-1)

分别使用短标志和长标志运行程序以获取帮助。

![2](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO12-2)

确保这不会导致错误值。

![3](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO12-3)

检查小写输出以`usage:`开头。

同样，当我传入一个不存在的文件时，我期望得到非零退出值以及用法说明和错误信息。请注意，错误信息明确提到了有问题的值，这里是错误的文件名。你应该努力创建能让用户准确知道问题所在以及如何解决的反馈：

```
def test_bad_file():
    """ Die on missing input """

    bad = random_filename()
    retval, out = getstatusoutput(f'{RUN} {bad}')
    assert retval != 0
    assert re.match('usage:', out, re.IGNORECASE)
    assert re.search(f"No such file or directory: '{bad}'", out)
```

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-1)

这是我编写的一个函数，用于生成随机字符字符串。

![2](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-2)

使用这个不存在的文件运行程序。

![3](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-3)

确保退出值不为 0。

![4](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-4)

使用正则表达式（`regex`）在输出中查找用法说明。

![5](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO13-5)

使用另一个正则表达式在输出中查找描述错误输入文件名的错误信息。

我还没有介绍正则表达式，但它们将成为我后续解决方案的核心。要了解它们为何有用，请看程序在输入错误文件时的输出：

```
$ ./rna.py dKej82
usage: rna.py [-h] [-o DIR] FILE [FILE ...]
rna.py: error: argument FILE: can't open 'dKej82': \
[Errno 2] No such file or directory: 'dKej82'
```

使用`re.match()`函数，我在`out`文本的开头查找文本模式。使用`re.search()`函数，我在`out`文本内部的某个位置查找另一个模式。稍后我会有更多关于正则表达式的内容。现在只需指出它们非常有用就够了。

我将展示最后一个测试，验证程序在提供正确输入时能否正常运行。编写此类测试的方法有很多，所以不要认为这是唯一标准：

```
def test_good_input1():
    """ Runs on good input """

    out_dir = 'out'
    try:
        possession os.path.isdir(out_dir):
            shutil.rmtree(out_dir)

        retval, out = getstatusoutput(f'{RUN} {INPUT1}')
        assert retval == 0
        assert out == 'Done, wrote 1 sequence in 1 file to directory "out".'
        assert os.path.isdir(out_dir)
        out_file = os.path.join(out_dir, 'input1.txt')
        assert os.path.isfile(out_file)
        assert open(out_file).read().rstrip() == 'GAUGGAACUUGACUACGUAAAUU'

    finally:
        possession os.path.isdir(out_dir):
            shutil.rmtree(out_dir)
```

![1](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-1)

这是默认的输出目录名称。

![2](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-2)

`try`/`finally`块有助于确保测试失败时进行清理。

![3](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-3)

查看输出目录是否从之前的运行中遗留。

![4](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-4)

使用`shutil.rmtree()`函数删除目录及其内容。

![5](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-5)

使用已知的正确输入文件运行程序。

![6](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-6)

确保创建了预期的输出目录。

![7](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-7)

确保创建了预期的输出文件。

![8](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-8)

确保输出文件的内容正确。

![9](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-9)

即使`try`块中的某些内容失败，这个`finally`块也会运行。

![10](img/#ch02.xhtml-co-transcribing-dna-into-mrna-mutating-strings-reading-and-writing-files-co14-10)

清理测试环境。

我想强调检查程序应该执行的每个方面是多么重要。在这里，程序应该处理若干输入文件，创建输出目录，然后将处理后的数据放入输出目录的文件中。我正在使用已知输入测试这些要求中的每一项，以验证是否创建了预期的输出。


 
还有一些其他测试我在这里不会涉及，因为它们与我之前展示的类似，但我鼓励你阅读整个`tests/rna_test.py`程序。第一个输入文件有一个序列。第二个输入文件有两个序列，我用它来测试两个序列是否被写入输出文件。第三个输入文件有两个非常长的序列。通过单独和组合使用这些输入，我尝试测试我能想到的程序的每个方面。

你可以使用`pytest`运行所有这些测试。我还建议你使用`pylint`、`flake8`和`mypy`来检查你的程序。`make test`快捷方式可以帮你完成这些，因为它会执行带有额外参数的`pytest`来运行这些工具。你的目标应该是完全干净的测试套件。

### 注意

你可能会发现`pylint`会抱怨像`fh`这样的变量名太短，或者不符合`snake_case`（小写单词用下划线连接）。我在 GitHub 仓库的顶层包含了一个`pylintrc`配置文件。将其复制到你主目录中的`.pylintrc`文件以消除这些错误。

你应该有足够的信息和测试来帮助你完成这个程序。如果你在查看我的解决方案之前尝试自己编写可工作的程序，你将从本书中获得最大的收益。一旦你有了一个可工作的版本，尝试找到其他解决方法。如果你了解正则表达式，那是一个很好的解决方案。如果你不了解，我将演示一个使用它们的版本。

### 解决方案

以下两个解决方案的区别仅在于我如何将`T`替换为`U`。第一个使用`str.replace()`方法，第二个引入正则表达式并使用 Python 的`re.sub()`函数。

#### 解决方案 1：使用 `str.replace`

以下是使用我在本章介绍中讨论的`str.replace()`方法的完整解决方案：

```
#!/usr/bin/env python3
""" Transcribe DNA into RNA """

import argparse
import os
from typing import NamedTuple, List, TextIO

class Args(NamedTuple):
    """ Command-line arguments """
    file: List[TextIO]
    out_dir: str

# --------------------------------------------------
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

# --------------------------------------------------
def main() -> None:
    """ Make a jazz noise here """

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

    print(f'Done, wrote {num_seqs} sequence{"" if num_seqs == 1 else "s"} '
          f'in {num_files} file{"" if num_files == 1 else "s"} '
          f'to directory "{args.out_dir}".') 

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-1)

初始化文件和序列的计数器。

![2](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-2)

遍历文件句柄。

![3](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-3)

递增文件计数器。

![4](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-4)

为此输入文件打开输出文件。

![5](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-5)

遍历输入文件中的序列。

![6](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-6)

递增序列计数器。

![7](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-7)

将转录后的序列写入输出文件。

![8](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-8)

关闭输出文件句柄。

![9](img/#ch02.xhtml_co_transcDeprecation_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO15-9)

打印状态。注意，我依赖 Python 对相邻字符串的隐式连接来创建一个输出字符串。

#### 解决方案 2：使用 `re.sub`

我建议你可以探索如何使用正则表达式来解决这个问题。正则表达式是一种描述文本模式的语言。它们已经存在了几十年，远在 Python 被发明之前。尽管它们一开始可能看起来有些令人生畏，但正则表达式非常值得学习^(3)。

要在 Python 中使用正则表达式，我必须导入`re`模块：

```
>>> import re
```

你之前看到过我使用`re.search()`函数在另一个字符串中查找文本模式。对于这个程序，我要查找的模式是字母`T`，我可以将其写为字面字符串：

```
>>> re.search('T', 'ACGT') 
<re.Match object; span=(3, 4), match='T'> 
```

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO16-1)

在字符串"ACGT"中搜索模式"T"。

![2](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO16-2)

因为找到了`T`，返回值是一个匹配对象，显示找到模式的位置。搜索失败将返回`None`。

`span=(3, 4)`报告`T`的起始和结束索引。我可以使用这些位置通过切片提取子字符串：

```
>>> 'ACGT'[3:4]
'T'
```

不仅仅是找到`T`，我想将字符串"T"替换为"U"。如图 2-3 所示，`re.sub()`（用于替换）函数将完成这个操作。

![fig 2.3 re sub](img/fig_2.3_re_sub.png)

###### 图 2-3. `re.sub()`函数将返回一个新字符串，其中所有模式的实例都已被替换为新字符串。

结果是一个新字符串，其中`T`都被替换为`U`：

```
>>> re.sub('T', 'U', 'ACGT') 
'ACGU' 
```

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO17-1)

将字符串"ACGT"中的每个"T"替换为"U"。

![2](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO17-2)

结果是带有替换的新字符串。

要使用这个版本，我可以修改内部`for`循环，如下所示。注意，我选择使用`str.strip()`方法去除输入 DNA 字符串末尾的换行符，因为`print()`会添加一个换行符：

```
for dna in fh:
    num_seqs += 1
    print(re.sub('T', 'U', dna.rstrip()), file=out_fh) 
```

![1](img/#ch02.xhtml_co_transcribing_dna_into_mrna__mutating_strings__reading_and_writing_files_CO18-1)

去除`dna`中的换行符，将所有`T`替换为`U`，并将结果字符串打印到输出文件句柄。

### 基准测试


 
你可能好奇哪种方案更快。比较程序相对运行时间的过程称为*基准测试*，我将向你展示一种使用一些基本 `bash` 命令来比较这两种方案的简单方法。我将使用 `./tests/inputs/input3.txt` 文件，因为它是最大的测试文件。我可以用写一个 `for` 循环，语法与 Python 几乎相同。注意，我在此命令中使用了换行以提高可读性，`bash` 用 `>` 表示续行。你也可以用分号（`;`）将其写在一行：

```
$ for py in ./solution*
> do echo $py && time $py ./tests/inputs/input3.txt
> done
./solution1_str_replace.py
Done, wrote 2 sequences in 1 file to directory "out".

real	0m1.539s
user	0m0.046s
sys	0m0.036s
./solution2_re_sub.py
Done, wrote 2 sequences in 1 file to directory "out".

real	0m0.179s
user	0m0.035s
sys	0m0.013s
```

看起来使用正则表达式的第二种方案更快，但我真的没有足够的数据。我需要一个更大的输入文件。在 `02_rna` 目录中，你会找到一个我 写的名为 "genseq.py" 的程序，它将在 `seq.txt` 文件中生成 1,000 条长度为 1,000,000 个碱基的序列。当然，你可以修改参数：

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

使用默认参数生成的 `seq.txt` 文件约为 95 MB。以下是这些程序在处理一个更真实的输入文件时的表现：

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

现在看来，第一种方案明显更快。顺便一提，我想出了其他几种方案，但都比这两种方案差得多。我以为自己在创造越来越巧妙的方案，最终会带来最佳性能。当我自认为最好的程序实际上比前两种方案慢几个数量级时，我的自尊心受到了严重打击。正如俗语所说，当你有假设时，应该"信任，但要验证"。

#### 更进一步

修改你的程序，将序列的长度而不是转录后的 RNA 输出到文件中。让最终的状态报告输出最大、最小和平均序列长度。

### 回顾

- `argparse.FileType` 选项可以验证文件参数。
- `argparse` 的 `nargs` 选项允许你定义参数的有效数量。
- `os.path.isdir()` 函数可以检测目录是否存在。
- `os.makedirs()` 函数可以创建目录结构。
- `open()` 函数默认只允许读取文件。必须使用 `w` 选项才能写入文件句柄，`a` 选项用于向现有文件追加内容。
- 文件句柄可以用 `t` 选项以*文本*模式打开（默认），或用 `b` 选项以*字节*模式打开，例如读取图像文件时。
- 字符串是不可变的，有许多方法可以将字符串修改为新的字符串，包括 `str.replace()` 和 `re.sub()`。

^(1) "计算机科学中只有两件难事：缓存失效和命名。" —— Phil Karlton

^(2) 抱歉，但我改不了英语专业出身的毛病。

^(3) Jeffrey Friedl 的*精通正则表达式*（O'Reilly，2006）是我发现的最好的书之一。

# 第 3 章. DNA 链的互补：字符串操作

[Rosalind 反向互补挑战](http://rosalind.info/problems/revc/)解释了 DNA 的碱基形成 A-T 和 G-C 配对。此外，DNA 具有方向性，通常从 5' 端（*five-prime end*）向 3' 端（*three-prime end*）读取。如图 3-1 所示，DNA 字符串 "AAAACCCGGT" 的互补链是 "TTTTGGGCCA"。然后我将此字符串反转（从 3' 端读取），得到反向互补链 "ACCGGGTTTT"。

![fig 3.1 revc](img/fig_3.1_revc.png)

###### 图 3-1. DNA 的反向互补是从相反方向读取的互补链。

虽然你可以找到许多现有工具来生成 DNA 的反向互补链——而且我要剧透一下，最终方案将使用 Biopython 库中的一个函数——但编写我们自己的算法是为了探索 Python。在本章中，你将学习：

- 如何使用 `if`/`elif` 语句创建决策树
- 如何使用字典作为查找表
- 如何动态生成列表或字符串
- 如何使用 `reversed()` 函数，它是迭代器的一个例子
- Python 如何以类似方式处理字符串和列表
- 如何使用列表推导式生成列表
- 如何使用 `str.maketrans()` 和 `str.translate()` 转换字符串
- 如何使用 Biopython 的 `Bio.Seq` 模块
- 真正的宝藏是你一路上结交的朋友

#### 开始

此程序的代码和测试位于 `03_revc` 目录中。要了解程序的工作方式，请进入该目录并将第一个方案复制到名为 `revc.py` 的程序中：

```
$ cd 03_revc
$ cp solution1_for_loop.py revc.py
```

使用 `--help` 运行程序以查看用法：

```
$ ./revc.py --help
usage: revc.py [-h] DNA

Print the reverse complement of DNA

positional arguments:
  DNA         Input sequence or file

optional arguments:
  -h, --help  show this help message and exit
```

你可以看到程序需要 "DNA" 并会输出反向互补链，所以我给它一个字符串：

```
$ ./revc.py AAAACCCGGT
ACCGGGTTTT
```

如帮助所示，程序也接受文件作为输入。第一个测试输入有相同的字符串：

```
$ cat tests/inputs/input1.txt
AAAACCCGGT
```

所以输出应该相同：

```
$ ./revc.py tests/inputs/input1.txt
ACCGGGTTTT
```

注意，我想让程序的规格稍微难一点，因为测试会通过大写和小写输入。输出应保留输入的大小写：

```
$ ./revc.py aaaaCCCGGT
ACCGGGtttt
```

运行 `pytest` 或 `make test` 以查看程序应该通过哪些测试。当你对程序应该做什么有了感觉后，重新开始：

```
$ new.py -f -p 'Print the reverse complement of DNA' revc.py
Done, see new script "revc.py".
```

编辑 `get_args()` 函数，直到程序能输出上述用法。然后修改你的程序，使其能够回显来自命令行或输入文件的输入：

```
$ ./revc.py AAAACCCGGT
AAAACCCGGT
$ ./revc.py tests/inputs/input1.txt
AAAACCCGGT
```

如果你运行测试套件，应该会发现你的程序通过了前三个测试：


 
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

程序接收到的输入字符串是 `AAA-accb-AAAACCCGGT`，而测试期望它输出 `ACCGGGTTTT`。由于程序只是回显了输入，因此该测试失败。如果你认为自己知道如何编写一个程序来满足这些测试，那就放手去做吧。如果不知道，我将向你展示如何创建 DNA 的反向互补序列，从简单的方法开始，逐步深入到更优雅的解决方案。

#### 遍历反转后的字符串

先反转 DNA 再取补，或者先取补再反转，顺序并不重要，因为你会得到相同的结果。我先从如何反转字符串开始。碰巧 Python 有一个内置的 `reversed()` 函数，所以我们来试试：

```
>>> dna = 'AAAACCCGGT'
>>> reversed(dna)
<reversed object at 0x7ffc4c9013a0>
```

出乎意料！你可能期望看到的是字符串 `TGGCCCAAAA`。如果你在 REPL 中阅读 `help(reversed)`，你会看到这个函数将"返回给定序列的值的反向迭代器"。

什么是*迭代器*？[Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html#functional-howto-iterators) 是一篇关于迭代器的很好的入门文章，它被描述为"一个表示数据流的对象"。我之前提到过，可迭代对象是 Python 可以从头到尾遍历的任何对象，比如字符串或列表。迭代器是一种会生成值直到耗尽的东西。正如我可以从一个字符串的第一个字符（或列表的第一个元素，或文件的第一行）开始，一直读到字符串（或列表或文件）的末尾，迭代器也可以从它产生的第一个值开始迭代，直到结束。

在这种情况下，`reversed()` 函数返回的是一个承诺，一旦看起来你真正需要这些反转后的值时，它就会生成这些值。这是*惰性*函数的一个例子，因为它会等到被迫时才做任何工作。迫使 `reversed()` 生成值的一种方法是使用一个会消费这些值的函数。例如，如果唯一的目标只是反转字符串，那么我可以使用 `str.join()` 函数。我一直觉得这个函数的语法是反的，但通常你会使用在字符串字面量上调用的 `str.join()` 方法，该字符串字面量就是用于连接序列的元素。

这是另一种使用空字符串（`''`）将列表元素重新连接成新字符串来生成反转 DNA 的方法：

```
>>> ''.join(reversed(dna)) 
'TGGCCCAAAA'
```

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO1-1)

使用空字符串连接 DNA 的反转字符。

在 REPL 中，我可以使用 `list()` 函数强制从 `reversed()` 中获取惰性值：

```
>>> list(reversed(dna))
['T', 'G', 'G', 'C', 'C', 'C', 'A', 'A', 'A', 'A']
```

等等，发生了什么？`dna` 变量是一个字符串，但我得到的是一个列表——而且不仅仅是因为我使用了 `list()` 函数。`reversed()` 的文档显示，该函数接受一个*序列*，这意味着基本上任何返回一个接一个结果的数据结构或函数。在列表或迭代器上下文中，Python 将字符串视为字符列表：

```
>>> list(dna)
['A', 'A', 'A', 'A', 'C', 'C', 'C', 'G', 'G', 'T']
```

构建反转 DNA 的一种更冗长的方法是使用 `for` 循环遍历反转后的碱基，并将它们追加到字符串中。首先，我会声明一个 `rev` 变量，然后使用 `+=` 运算符按反向顺序追加每个碱基：

```
>>> rev = '' 
>>> for base in reversed(dna): 
...     rev += base 
...
>>> rev
'TGGCCCAAAA'
```

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO2-1)

用空字符串初始化 `rev` 变量。

![2](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO2-2)

遍历 DNA 的反转碱基。

![3](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO2-3)

将当前碱基追加到 `rev` 变量。

由于我还需要对碱基进行互补，所以还没完全完成。

#### 创建决策树

总共有八种互补关系：A 到 T 和 G 到 C，包括大写和小写，反之亦然。我还需要处理字符*不是* A、C、G 或 T 的情况。我可以使用 `if`/`elif` 语句来创建决策树。我将变量改为 `revc`，因为它现在是反向互补序列，然后我会为每个碱基找出正确的互补碱基：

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

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO3-1)

初始化一个变量来保存反向互补字符串。

![2](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO3-2)

遍历 DNA 中的反转碱基。

![3](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO3-3)

测试每个大写和小写碱基。

![4](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO3-4)

将互补碱基追加到变量。

![5](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO3-5)

如果碱基不符合任何这些测试，则按原样使用该碱基。

如果你检查 `revc` 变量，它看起来是正确的：

```
>>> revc
'ACCGGGraperTTTT'
```

你应该能够将这些思路整合到一个可以通过测试套件的程序中。要准确理解对你的程序有什么期望，请查看 `tests/revc_test.py` 文件。在你通过 `test_uppercase()` 函数后，看看 `test_lowercase()` 期望什么：

```
def test_lowercase():
    """ Runs on lowercase input """

    rv, out = getstatusoutput(f'{RUN} aaaaCCCGGT') 
    assert rv == 0 
    assert out == 'ACCGGGtttt' 
```

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO4-1)

使用小写和大写 DNA 运行程序。

![2](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO4-2)

退出值应为 0。

![3](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO4-3)

程序的输出应为所示字符串。

接下来的测试将文件作为输入：


 
 ```
def test_input1():
    """ Runs on file input """

    file, expected = TEST1 
    rv, out = getstatusoutput(f'{RUN} {file}') 
    assert rv == 0 
    assert out == open(expected).read().rstrip() 
```

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO5-1)

`TEST1` 元组包含一个输入文件和一个预期输出文件。

![2](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO5-2)

使用文件名运行程序。

![3](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO5-3)

确保退出值为 0。

![4](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO5-4)

打开并读取预期文件，然后与输出进行比较。

阅读和理解测试代码与学习如何编写解决方案同样重要。当你编写自己的程序时，你可能会发现可以借鉴这些测试中的许多思路，从而节省大量时间。

#### 重构

虽然上一节中的算法能够产生正确答案，但它并不是一个优雅的解决方案。不过，这是一个可以通过测试的起点。既然你现在对挑战有了更好的理解，是时候重构程序了。你会看到我给出的一些解决方案只有 1-2 行代码，因此我鼓励你探索其他选项：

* 使用字典作为查找表，替代 `if`/`elif` 链

* 将 `for` 循环改写为列表推导式

* 使用 `str.translate()` 方法来补全碱基

* 创建一个 `Bio.Seq` 对象，并找到能为你完成此操作的方法

真的不必急于继续阅读。慢慢来，尝试其他解决方案。我还没有介绍所有这些概念，所以我鼓励你研究任何未知的内容，看看能否自己解决。

我记得音乐学校的一位老师曾与我分享过这段话：

> 然后一位教师说，请向我们讲述教学。
>
> 他说：
>
> 没有人能向你揭示任何事物，除了那些已经半睡半醒地躺在你知识黎明中的东西。
>
> 在圣殿 lstemple 阴影中行走的教师，在他的追随者中间，给予的不是他的智慧，而是他的信念与慈爱。
>
> 如果他确实明智，他不会邀请你进入他智慧的殿堂，而是引导你到达你自己心灵的门槛 bri 门 n 槛。
>
> 纪伯伦

### 解决方案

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

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO6-1)

程序的唯一参数是一个 DNA 字符串。

![2](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO6-2)

处理读取文件输入的情况。

![3](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO6-3)

返回一个符合函数签名的 `Args` 对象。

#### 解决方案 1：使用 for 循环和决策树

这是我的第一个解决方案，使用 `if`/`else` 决策树：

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

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO7-1)

初始化一个变量来保存反向互补序列。

![2](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO7-2)

遍历 DNA 参数的反向碱基。

![3](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO7-3)

创建一个 `if`/`elif` 决策树来确定每个碱基的互补碱基。

![4](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO7-4)

打印结果。

##译文：

#### 解决方案 2：使用字典查找

我提到过，`if`/`else` 链是你应该尝试替换的。那是 18 行代码（LOC），可以更容易地用字典查找来表示：

```
>>> trans = {
...     'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
...     'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
... }
```

如果我使用 `for` 循环遍历 DNA 字符串，我可以使用 `dict.get()` 方法安全地请求 DNA 字符串中的每个碱基来创建互补序列（回到图 3-1）。注意，我将使用 `base` 作为 `dict.get` 的可选第二个参数。如果碱基不存在于查找表中，那么我将默认使用该碱基本身，就像第一个解决方案中的 `else` 情况一样：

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

你之前看到，在字符串上使用 `reversed()` 函数将返回字符串字符的反向列表：

```
>>> list(reversed(complement))
['A', 'C', 'C', 'G', 'G', 'G', 'T', 'T', 'T', 'T']
```

我可以使用 `str.join()` 函数从列表创建一个新字符串：

```
>>> ''.join(reversed(complement))
'ACCGGGTTTT'
```

当我把这些想法结合起来时，`main()` 函数变得显著更短。它也更容易扩展，因为向决策树添加新分支只需要向字典添加新的键/值对：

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

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO8-1)

这是一个字典，展示了如何将一个碱基翻译为其互补碱基。

![2](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO8-2)

初始化一个变量来保存 DNA 互补序列。

![3](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO8-3)

遍历 DNA 字符串中的每个碱基。

![4](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO8-4)

将碱基的翻译结果或碱基本身追加到互补序列中。

![5](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO8-5)

反转互补序列并将结果连接到一个空字符串上。

Python 的字符串和列表在某种程度上是可以互换的。看看我可以将 `complement` 变量改为列表，而程序中的其他部分没有任何变化：


 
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

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO9-1)

将 `complement` 初始 figuring out the complement to an empty list instead of figure out the complement to a string.

我在这里强调，`+=` 运算符既适用于字符串也适用于列表，用于在末尾追加新值。还有一个 `list.append()` 方法也能达到同样的效果：

```
for base in args.dna:
    complement.append(trans.get(base, base))
```

`reversed()` 函数对列表和字符串同样有效。让我颇感惊讶的是，为 `complement` 使用两种不同的类型，代码却只需做如此少的改动。

#### 方案 3：使用列表推导式

我建议你使用列表推导式，但还没告诉你那是什么。如果你从未用过，它本质上是一种在用于创建新列表的方括号（`[]`）内编写 `for` 循环的方式（见图 3-2）。当 `for` 循环的目标是构建一个新的字符串或列表时，使用列表推导式要合理得多。

![fig 3.2 list comprehension](img/fig_3.2_list_comprehension.png)

###### 图 3-2. 列表推导式使用 for 循环生成一个新列表。

这将初始化 `complement` 并遍历 DNA 的三行代码缩短为一行：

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

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO10-1)

用列表推导式替换 `for` 循环。

由于 `complement` 变量只使用了一次，我甚至可以进一步缩短代码，直接使用列表推导式：

```
print(''.join(reversed([trans.get(base, base) for base in args.dna])))
```

这是可以接受的，因为该行长度短于 PEP8 建议的 79 个字符的最大值，但它肯定不如长版本易读。你应该使用你觉得最容易立即理解的版本。

#### 方案 4：使用 str.translate

在第 2 章中，我将 DNA 转录为 RNA 时使用了 `str.replace()` 方法将所有 `T` 替换为 `U`。我能在这里使用它吗？让我们试试。我先初始化 DNA 字符串，然后将 `A` 替换为 `T`。记住，字符串是*不可变的*，这意味着我不能就地修改字符串，而必须用新值覆盖原字符串：

```
>>> dna = 'AAAACCCGGT'
>>> dna = dna.replace('A', 'T')
```

现在看看 DNA：

```
>>> dna
'TTTTCCCGGT'
```

你能看出哪里开始出问题了吗？我现在将 `T` 互补为 `A`，看看你能不能发现问题：

```
>>> dna = dna.replace('T', 'A')
>>> dna
'AAAACCCGGA'
```

如图 3-3 所示，第一步变成 `T` 的所有 `A` 又被改回了 `A`。显然，这条路通向疯狂。

![fig 3.3 str replace](img/fig_3.3_str_replace.png)

###### 图 3-3. 迭代使用 `str.replace()` 导致值的重复替换和错误答案。

幸运的是，Python 正好有 `str.translate()` 函数用于此目的。如果你阅读 `help(str.translate)`，会发现该函数需要一个表，"该表必须是将 Unicode 序数映射到 Unicode 序数、字符串或 None 的映射"。`trans` 字典表可以胜任，但首先必须将其传递给 `str.maketrans()` 函数，将互补表转换为使用键的*序数*值的形式：

```
>>> trans = {
...     'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
...     'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
... }
>>> str.maketrans(trans)
{65: 'T', 67: 'G', 71: 'C', 84: 'A', 97: 't', 99: 'g', 103: 'c', 116: 'a'}
```

你可以看到字符串键 `A` 被转换成了整数值 65，这与 `ord()` 函数返回的值相同：

```
>>> ord('A')
65
```

这个值表示字符 `A` 在 ASCII（美国信息交换标准代码，读作 *as-key*）表中的序数位置。也就是说，`A` 是该表中的第 65 个字符。`chr()` 函数可以逆转这一过程，提供由序数值表示的字符：

```
>>> chr(65)
'A'
```

`str.translate()` 函数要求互补表的键使用序数值，这正是我从 `str.maketrans()` 获得的：

```
>>> 'AAAACCCGGT'.translate(str.maketrans(trans))
'TTTTGGGCCA'
```

最后，我需要反转互补序列。以下是一个整合了所有这些思路的解决方案：

```
def main() -> None:
    args = get_args()

    trans = str.maketrans({ 
        'A': 'T', 'C': 'G', 'G': 'C', 'T': 'A',
        'a': 't', 'c': 'g', 'g': 'c', 't': 'a'
    })
    print(''.join(reversed(args.dna.translate(trans)))) 
```

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO11-1)

创建 `str.translate()` 函数所需的转换表。

![2](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO11-2)

使用 trans 表对 DNA 进行互补，反转并连接成新字符串。

但是，等等——还有更妙的！还有另一种甚至更简短的写法。如果你阅读 `help(str.translate)` 文档：

> 如果只有一个参数，它必须是映射 Unicode 序数（整数）或字符到 Unicode 序数、字符串或 None 的字典。字符键将被转换为序数。*如果有两个参数，它们必须是等长的字符串，在结果字典中，x 中的每个字符将映射到 y 中相同位置的字符。*

因此，我可以去掉 `trans` 字典，像这样写出整个解决方案：

```
def main() -> None:
    args = get_args()
    trans = str.maketrans('ACGTacgt', 'TGCAtgca') 
    print(''.join(reversed(args.seq.translate(trans)))) 
```

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO12-1)

使用两个等长字符串创建转换表。

![2](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO12-2)

创建反向互补序列。

如果你真的想毁掉某人的一天——而且很可能，那个人就是未来的你——这可以压缩成一行代码。

#### 方案 5：使用 Bio.Seq

我在开头就告诉过你，最终方案会涉及一个现有函数^(1)。有许多从事生物信息学工作的 Python 程序员创建了一套名为 [Biopython](https://biopython.org/) 的模块。他们编写并测试了许多极其有用的算法，而当你可以使用别人的代码时，自己写代码通常是不明智的。

请确保你已首先通过运行以下命令安装 `biopython`：

```
$ python3 -m pip install biopython
```

我可以使用 `import Bio` 导入整个模块，但只导入我需要的代码要合理得多。这里我只需要 `Seq` 类：

```
>>> from Bio import Seq
```

现在我可以使用 `Seq.reverse_complement()` 函数：

```
>>> Seq.reverse_complement('AAAACCCGGT')
'ACCGGGTTTT'
```

这个最终方案是我推荐的版本，因为它最短，而且使用了在 Python 生物信息学领域几乎无处不在的、经过充分测试和文档化的现有模块：

```
def main() -> None:
    args = get_args()
    print(Seq.reverse_complement(args.dna)) 
```

![1](img/#ch03.xhtml_co_complementing_a_strand_of_dna__string_manipulation_CO13-1)


 
使用 `Bio.Seq.reverse_complement()` 函数。

当你在此解决方案上运行 `mypy` 时（你正在每个程序上运行 `mypy`，对吧？），你可能会收到以下错误：

```
=================================== FAILURES ===================================
___________________________________ revc.py ____________________________________
6: error: Skipping analyzing 'Bio': found module but no type hints or library stubs
6: note: See https://mypy.readthedocs.io/en/latest/running_mypy.html#missing-imports
===================================== mypy =====================================
Found 1 error in 1 file (checked 2 source files)
mypy.ini: No [mypy] section in config file

=========================== short test summary info ============================
FAILED revc.py::mypy
!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!!!
========================= 1 failed, 1 skipped in 0.20s =========================
```

要消除此错误，你可以告诉 `mypy` 忽略缺少类型注解的导入文件。在 [GitHub 仓库的根目录](https://github.com/kyclark/biofx_python) 中，你会找到一个名为 `mypy.ini` 的文件，其内容如下：

```
$ cat mypy.ini
[mypy]
ignore_missing_imports = True
```

在任何工作目录中添加 `mypy.ini` 文件，可以让你对 `mypy` 在同一目录中运行时的默认设置进行更改。如果你想将此设为全局更改，以便无论你在哪个目录中 `mypy` 都会使用此设置，那么请将相同的内容放入 `$HOME/.mypy.ini`。

### 回顾

手动创建 DNA 的反向互补序列可以说是一种入门仪式。以下是我展示的内容：

* 你可以使用一系列 `if`/`else` 语句或使用字典作为查找表来编写决策树算法。

* 字符串和列表非常相似。两者都可以使用 `for` 循环进行迭代，并且都可以使用 `+=` 运算符进行追加。

* 列表推导式使用 `for` 循环来迭代序列并生成新列表。

* `reversed()` 函数是一个惰性函数，它将返回序列元素的反向迭代器。

* 在 REPL 中，你必须使用 `list()` 函数来强制惰性函数、迭代器和生成器生成它们的值。

* `str.maketrans()` 和 `str.translate()` 函数可用于执行字符串替换并生成新字符串。

* `ord()` 函数将返回字符的序数值，相反地，`chr()` 函数将返回给定序数值对应的字符。

* Biopython 是一组专门针对生物信息学的模块和函数。创建 DNA 反向互补序列的首选方法是使用 `Bio.Seq.reverse_complement()` 函数。

^(1) 这有点像我的高中微积分老师花了一周时间教我们如何进行手动求导，然后向我们展示如何在 20 秒内通过拉下指数等方式完成。

## 第 4 章 创建斐波那契数列：编写、测试和基准测试算法

编写斐波那契数列的实现是成为程序员的英雄之旅中的又一步。[Rosalind 的描述](http://rosalind.info/problems/fib/) 指出，该数列的起源是一个兔子繁殖的数学模拟，它依赖于一些重要（且不切实际）的假设：

* 第一个月开始时有一对新生兔子

* 兔子一个月后可以繁殖。

* 每个月，每只达到繁殖年龄的兔子都会与另一只达到繁殖年龄的兔子交配。

* 两只兔子交配后恰好一个月，它们会产下一窝相同大小的幼崽。

* 兔子是不朽的，永远不会停止交配。

该数列始终以数字 0 和 1 开始。随后的数字可以通过将列表中紧邻的前两个值相加来无限生成，如图 4-1 所示。

![图 4.1 斐波那契数列](img/fig_4.1_fib_seq.png)

###### 图 4-1. 斐波那契数列的前八个数字。在最初的 0 和 1 之后，后续数字是通过将前两个数字相加创建的。

如果你在互联网上搜索解决方案，你会发现有几十种不同的方法来生成该数列。我想重点介绍三种相当不同的方法。第一个解决方案使用非常命令式的方法，算法严格定义了每一步。下一个解决方案使用生成器函数，最后一个将专注于递归解决方案。递归虽然有趣，但随着我尝试生成更多数列，速度会呈指数级下降，但事实证明，使用缓存可以解决性能问题。

你将学到：

* 如何手动验证参数并抛出错误

* 如何使用列表作为栈

* 如何编写生成器函数

* 如何编写递归函数

* 为什么递归函数可能很慢，以及如何通过记忆化来修复

* 如何使用函数装饰器

#### 入门

本章的代码和测试位于 `04_fib` 目录中。首先将第一个解决方案复制到 `fib.py`：

```
$ cd 04_fib/
$ cp solution1_list.py fib.py
```

查看用法以了解参数是如何定义的。你可以使用 `n` 和 `k`，但我选择了 `generations` 和 `litter` 这两个名称：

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

这将是第一个接受非字符串参数的程序。Rosalind 挑战表明该程序应接受两个正整数值：

* `n` ≤ 40，代表世代数

* `k` ≤ 5，代表交配对产生的幼崽大小

尝试传递非整数值，注意程序是如何失败的：

```
$ ./fib.py foo
usage: fib.py [-h] generations litter
fib.py: error: argument generations: invalid int value: 'foo'
```

你看不出来，但除了打印简要用法和有用的错误消息外，程序还生成了非零退出值。在 Unix 命令行中，退出值为 0 表示成功。我将其理解为"零错误"。

在 `bash` shell 中，我可以检查 `$?` 变量来查看最近进程的退出状态。例如，`echo Hello` 命令应该以值 0 退出，确实如此：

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

退出状态 2 不如该值非零重要。这是一个表现良好的程序，因为它拒绝无效参数，打印有用的错误消息，并以非零状态退出。如果此程序是数据处理步骤链的一部分（例如 Makefile，见附录），非零退出值将导致整个进程停止，这是件好事。静默接受无效值并软失败或根本不失败的程序可能导致不可靠和不可重复的结果。程序正确验证参数并在无法继续时令人信服地失败，这一点至关重要。

该程序甚至对它接受的数字类型非常严格。值必须是整数。它也会拒绝任何浮点值：

```
$ ./fib.py 5 3.2
usage: fib.py [-h] generations litter
fib.py: error: argument litter: invalid int value: '3.2'
```

### 注意


 
程序的所有命令行参数在技术上都是以字符串形式接收的。尽管命令行上的"5"看起来像是`number` 5，但它实际上是`character` "5"。在这种情况下，我依靠`argparse`来尝试将该值从字符串转换为整数。当转换失败时，`argparse`会生成这些有用的错误消息。

此外，程序会拒绝不在允许范围内的`generations`和`litter`参数值。请注意，错误消息包含参数名称和违规值，以便向用户提供足够的反馈，让他们能够修复问题：

```
$ ./fib.py -3 2
usage: fib.py [-h] generations litter
fib.py: error: generations "-3" must be between 1 and 40 
$ ./fib.py 5 10
usage: fib.py [-h] generations litter
fib.py: error: litter "10" must be between 1 and 5 
```

值为`-3`的`generations`参数不在所述的值范围内。

值为`10`的`litter`参数过高。

查看解决方案的第一部分，了解如何实现这一点：

```
#!/usr/bin/env python3
""" Calculate Fibonacci """

import argparse
from typing import NamedTuple

class Args(NamedTuple):
    """ Command-line arguments """
    generations: int 
    litter: int 

# --------------------------------------------------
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

`generations`字段必须是`int`。

`litter`字段也必须是`int`。

`gen`位置参数首先定义，因此它将接收第一个 positional 值。

`type=int`表示所需的值类别。请注意，`int`是一个裸词，表示类别本身，而不是类别的名称。

`litter`位置参数第二个定义，因此它将接收第二个 positional 值。

尝试解析参数。任何失败都会导致错误消息，并且程序以非零值退出。

`args.gen`值现在是一个实际的`int`值，因此我可以对其进行数值比较。检查它是否在可接受的范围内。

使用`parser.error()`函数生成错误并退出程序。

同样检查`args.litter`参数的值。

生成包含用户修复问题所需信息的错误。

如果程序执行到这一点，那么参数是有效范围内的整数值，因此使用命名字段返回`Args`。

我可以在`main()`函数中检查`generations`和`litter`值是否在正确的范围内，但我更喜欢在`get_args()`函数中进行尽可能多的参数验证，这样我就可以使用`parser.error()`函数生成有用的消息，并以非零值退出程序。

删除`fib.py`程序，然后使用`new.py`或您首选的程序创建方法重新开始：

```
$ new.py -fp 'Calculate Fibonacci' fib.py
Done, see new script "fib.py".
```

您可以将`get_args()`替换为`#`前面的代码，然后像这样修改您的`main()`：

```
def main() -> None:
    args = get_args()
    print(f'generations = {args.generations}')
    print(f'litter = {args.litter}')
```

使用无效输入运行您的程序，并验证您看到所示类型的错误消息。使用可接受的值尝试您的程序，并验证您看到此类输出：

```
$ ./fib.py 1 2
generations = 1
litter = 2
```

运行`pytest`以查看您的程序通过和失败哪些测试。您应该通过前四个测试，但失败第五个：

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

第一个失败的测试。由于`-x`标志，测试在此处停止。

程序运行时使用`5`作为代数，`3`作为窝仔大小。

输出应该是`19`。

这显示了两个被比较的字符串不相等。


 
 ![5](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO3-5)

预期值为 `19`。

![6](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO3-6)

这是实际收到的输出。

`pytest` 的输出正在努力指出具体哪里出了问题。它展示了程序是如何运行的，以及预期结果与实际产生的结果之间的对比。程序本应打印 `19`，即当使用 `3` 作为窝仔数时，斐波那契数列的第五个数。如果你想自己完成这个程序，请直接开始。你应该使用 `pytest` 来验证你是否通过了所有测试。同时运行 `make test` 以使用 `pylint`、`flake8` 和 `mypy` 检查你的程序。如果你需要一些指导，我将介绍我描述的第一种方法。

#### 命令式方法

图 4-2 展示了斐波那契数列的增长情况。

![fig 4.2 rabbit tree](img/fig_4.2_rabbit_tree.png)

###### 图 4-2. 斐波那契数列增长的可视化，以窝仔数为 1 的兔子繁殖对表示。较小的兔子表示非繁殖对，它们必须成长为较大的、可繁殖的对。

你可以看到，要生成任何数字（前两个之后），我需要知道前两个数字。我可以使用这个公式来描述斐波那契数列中任意位置 `n` 的值（`F`）：

`F[n] = F[n−1] + F[n−2]`

在 Python 中，哪种数据结构可以让我们按顺序保存一系列数字，并按位置引用它们？列表。我从 `F[1] = 0` 和 `F[2] = 1` 开始：

```
>>> fib = [0, 1]
```

`F[3]` 的值是 `F[2] + F[1] = 0 + 1 = 1`。当生成下一个数字时，我将始终引用数列的*最后两个*元素。使用负索引来指示从列表*末尾*开始的位置将最为方便。列表中的最后一个值始终是 `-1`：

```
>>> fib[-1]
1
```

倒数第二个值在 `-2`：

```
>>> fib[-2]
0
```

我需要将这个值乘以窝仔数，以计算那一代产生的后代数量。首先，我考虑窝仔数为 `1` 的情况：

```
>>> litter = 1
>>> fib[-2] * litter
0
```

我想将这两个数字相加，并将结果追加到列表中：

```
>>> fib.append((fib[-2] * litter) + fib[-1])
>>> fib
[0, 1, 1]
```

如果我再次执行此操作，可以看到正确的序列正在形成：

```
>>> fib.append((fib[-2] * litter) + fib[-1])
>>> fib
[0, 1, 1, 2]
```

我需要重复此操作 *generations* 次。（严格来说，实际上是 *generations — 1* 次，因为 Python 使用从 0 开始的索引。）我可以使用 Python 的 `range()` 函数生成一个从 `0` 开始但不包括结束值的数字列表：

```
>>> fib = [0, 1]
>>> litter = 1
>>> generations = 5
>>> for i in range(generations - 1):
...     fib.append((fib[-2] * litter) + fib[-1])
...
>>> fib
[0, 1, 1, 2, 3, 5]
```

这应该足以让你创建一个能通过测试的解决方案。在下一部分中，我将介绍另外两个解决方案，它们展示了 Python 中一些非常有趣的部分。

### 解决方案

与之前的解决方案一样，以下所有方案都使用相同的 `get_args()`，此处省略。

#### 解决方案 1：使用列表作为栈的命令式解决方案

这是我编写的命令式解决方案。我将列表用作一种*栈*来跟踪过去的值。我不需要所有值，只需要最后两个，但不断扩展列表并引用最后两个值非常容易：

```
def main() -> None:
    args = get_args()

    fib = [0, 1] 
    for _ in range(args.generations - 1): 
        fib.append((fib[-2] * args.litter) + fib[-1]) 

    print(fib[-1]) 
```

![1](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO4-1)

从 `0` 和 `1` 开始。

![2](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO4-2)

使用 `range()` 函数创建正确数量的循环。

![3](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO4-3)

将下一个值追加到序列中。

![4](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO4-4)

打印序列中的最后一个数字。

### 注意

我在 `for` 循环中使用了 `_` 变量名来表示我不打算使用该变量。下划线是一个有效的 Python 标识符，而且使用它来表示*一次性*值也是一种约定。例如，代码检查工具可能会发现我给某个变量赋值但从未使用它——这通常可能表示存在错误。下划线变量将被忽略，用于表示我打算忽略该值。在这种情况下，我使用 `range()` 函数纯粹是为了产生创建所需循环次数的副作用。

这被认为是一种*命令式*解决方案 mit，因为代码直接编码了算法的每一条指令。当你阅读递归解决方案时，你会发现算法可以用更具声明性的方式编写，但这也会产生一些我必须处理的意外后果。

对此的一个轻微变体是将这段代码放在一个我将称为 `fib()` 的函数中。注意，在 Python 中可以在另一个函数内部声明函数，这里我将在 `main()` 内部创建 `fib()`。我这样做是为了能够引用 `args.litter` 参数，创建一个*闭包*，因为该函数捕获了窝仔数的运行时值：

```
def main() -> None:
    args = get_args()

    def fib(n: int) -> int: 
        nums = [0, 1] 
        for i in range(n - 1):
            nums.append((nums[-2] * args.litter) + nums[-1]) 
        return nums[-1] 

    print(fib(args.generations)) 
```

![1](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-1)

创建一个名为 `fib()` 的函数，它接受一个整数参数 `n` 并返回一个整数。

![2](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-2)

这与之前的代码相同。注意这个列表名为 `nums`，以免与函数名冲突。

![3](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-3)

该函数引用了 `args.litter` 参数，因此创建了一个闭包。

![4](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-4)

使用 `return` 将最终值返回给调用者。

![5](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO5-5)

使用 `args.generations` 参数调用 `fib()` 函数。

上述示例中 `fib()` 函数的作用域仅限于 `main()` 函数。*作用域*指的是程序中某个特定函数名或变量可见或合法的部分。

我不必使用闭包。以下是我可以用标准函数表达相同想法的方式：

```
def main() -> None:
    args = get_args()

    print(fib(args.generations, args.litter)) 

def fib(n: int, litter: int) -> int: 
    nums = [0, 1]
    for i in range(n - 1):
拟合中文语境，将"mit"修正为"解决方案"：

        nums.append((nums[-2] * litter) + nums[-1])

    return nums[-1]
```

![1](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO6-1)

`fib()` 函数必须传入两个参数。

![2](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO6-2)

该函数需要世代数和窝仔数两个参数。函数体基本相同。


 
在前面的代码中，你可以看到我必须向`fib()`传递两个参数，而闭包只需要一个参数，因为`litter`已经被捕获了。绑定值并减少参数数量是创建闭包的一个合理理由。

编写闭包的另一个原因是限制函数的作用域。`fib()`的闭包定义只在`main()`函数内部有效，但前面的版本在整个程序中都是可见的。将函数隐藏在另一个函数内部会使其更难测试。在这种情况下，`fib()`函数几乎就是整个程序，因此测试已经写在`tests/fib_test.py`中了。稍后，我将向你展示如何为函数编写和运行测试。

#### 解决方案 2：创建生成器函数

在之前的解决方案中，我生成了到请求值为止的斐波那契数列，然后停止了；然而，这个数列是无限的。我能创建一个可以生成数列中所有数字的函数吗？技术上可以，但它永远不会完成，毕竟它是无限的。

Python 有一种方法可以暂停生成可能无限序列的函数。我可以使用`yield`语句从函数返回一个值，暂时离开函数，然后在请求下一个值时从相同状态恢复。这种函数称为生成器，下面是我如何使用它来生成数列：

```
def fib(k: int) -> Generator[int, None, None]: 
    x, y = 0, 1 
    yield x 

    while True: 
        yield y 
        x, y = y * k, x + y 
```

类型签名表明该函数接受参数`k`（窝仔大小），它必须是`int`。它返回一种特殊类型的函数，类型为`Generator`，产生`int`值，没有`send`或`return`类型。

我只需要跟踪最近的两代，我将它们初始化为 0 和 1。

产生 0。

创建无限循环。

产生最近一代。

将`x`（两代之前）设置为当前代乘以窝仔大小。将`y`（一代之前）设置为两个当前代的和。

生成器的行为类似于迭代器，根据代码的请求产生值，直到耗尽为止。`Generator`的类型签名看起来有点复杂，因为它定义了 yield、send 和 return 的类型。我在这里不需要进一步深入，但我建议你阅读[typing 模块](https://docs.python.org/3/library/typing.html)的文档。由于这个生成器只会产生 yield 值，所以 send 和 return 类型都是`None`。除此之外，这段代码与程序的第一个版本所做的完全相同，只是封装在一个花哨的生成器函数中。参见图 4-3，了解该函数如何对两种不同的窝仔大小工作。

![fig 4.3 generator](img/fig_4.3_generator.png)

###### 图 4-3. `fib()`生成器的状态随时间变化（`n`=5）的示意图，针对两种窝仔大小（`k`=1 和 `50`）。

以下是使用方法：

```
def main() -> None:
    args = get_args()
    gen = fib(args.litter) 
    seq = [next(gen) for _ in range(args.generations + 1)] 
    print(seq[-1]) 
```

`fib()`函数将窝仔大小作为参数，并返回一个生成器。

使用`next()`函数从生成器检索下一个值。使用列表推导式执行正确次数，以生成到请求值为止的序列。

打印序列中的最后一个数字。

### 注意

`range()`有所不同，因为第一个版本已经包含了 0 和 1。这里我必须额外调用生成器两次来产生这些值。

虽然我更喜欢列表推导式，但我不需要整个列表。我只关心最终值，所以我可以像这样写：

```
def main() -> None:
    args = get_args()
    gen = fib(args.litter)
    answer = 0 
    for _ in range(args.generations + 1): 
        answer = next(gen) 
    print(answer) 
```

将答案初始化为 0。

创建正确数量的循环。

获取当前代的值。

打印答案。

碰巧的是，重复调用函数来生成列表是很常见的，因此有一个函数可以为我们做到这一点。`itertools.islice()`函数将"创建一个迭代器，返回可迭代对象中的选定元素"。以下是我可以使用它的方式：

```
def main() -> None:
    args = get_args()
    seq = list(islice(fib(args.litter), args.generations + 1)) 
    print(seq[-1]) 
```

`islice()`的第一个参数是要调用的函数，第二个参数是调用它的次数。该函数是惰性的，所以我使用`list()`来强制获取值。

打印最后一个值。

由于我只使用一次`seq`变量，我可以省略该赋值。如果基准测试证明以下版本是性能最好的，我可能会愿意写一行代码：

```
def main() -> None:
    args = get_args()
    print(list(islice(fib(args.litter), args.generations + 1))[-1])
```

巧妙的代码很有趣，但可能变得不可读。你已经受到警告。

> 愚蠢和聪明之间只有一线之隔。
>
> David St. Hubbins 和 Nigel Tufnel

生成器很酷，但比生成列表更复杂。它们是生成非常大或潜在无限值序列的适当方式，因为它们是惰性的，只在代码实际需要时才计算下一个值。

#### 解决方案 3：使用递归和记忆化

虽然还有更多有趣的方式来编写算法以产生无限数列，但我将再展示一种使用递归的方法，即函数调用自身：

```
def main() -> None:
    args = get_args()

    def fib(n: int) -> int: 
        return 1 if n in (1, 2) \ 
            else fib(n - 2) * args.litter + fib(n - 1) 

    print(fib(args.generations)) 
```

定义一个名为`fib()`的函数，它接受所需的代数作为`int`，并返回一个`int`。


 
如果 generation 为 1 或 2，则返回 1。这是至关重要的基准情况，不会进行递归调用。

对于所有其他情况，调用两次 `fib()` 函数，一次用于前两代，另一次用于前一代。像之前一样考虑窝仔数。

打印给定 generation 的 `fib()` 函数结果。

> **注意**
>
> 这里又出现了一个我在 `fib()` 函数内部定义 `ords.litter` 值的例子。原因是围绕 `args.litter` 形成闭包，有效地将该值绑定到函数上。如果我在 `main()` 函数外部定义该函数，就必须在递归调用时传递 `args.litter` 参数。

这是一个非常优雅的解决方案，几乎在每门计算机科学入门课程中都会教授。研究起来很有趣，但它实际上非常慢，因为最终我会调用函数很多次。也就是说，`fib(5)` 需要调用 `fib(4)` 和 `fib(3)` 来相加这些值。反过来，`fib(4)` 需要调用 `fib(3)` 和 `fib(2)`，依此类推。图 4-4 显示 `fib(5)` 产生了 14 次函数调用，却只得到 5 个不同的值。例如，`fib(2)` 被计算了三次，但我们其实只需要计算一次。

![fig 4.4 recursion](img/fig_4.4_recursion.png)

> **图 4-4.** `fib(5)` 的调用栈导致大量递归调用，随着输入值的增加，调用次数大约呈指数增长。

为了说明这个问题，我将对程序完成到最大 *n* 为 40 所需的时间进行采样。我再次使用 `bash` 中的 `for` 循环来展示我在命令行上通常如何对程序进行基准测试：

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

ricky@ricky-virtual-machine:~/Desktop$ for n in 10 20 30 40;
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

从 *n* = 30 时的 0.29 秒到 *n* = 40 时的 31 秒，这个跳跃是巨大的。想象一下到 50 及更高会怎样。我需要么找到加速的方法，要么彻底放弃递归。解决方案是缓存先前计算的结果。这称为*记忆化*（memoization），有多种实现方式。以下是其中一种方法。注意你需要导入 `typing.Callable`：

```
def memoize(f: Callable) -> Callable: 
    """ Memoize a function """

    cache = {} 

    def memo(x): 
        if x not in cache: 
            cache[x] = f(x) 
        return cache[x] 

    return memo 
```

定义一个函数，它接受一个函数（某个*可调用*对象）并返回一个函数。

使用字典来存储缓存值。

定义 `memo()` 作为围绕 cache 的闭包。该函数在调用时将接受某个参数 `x`。

查看参数值是否在缓存中。

如果不在，则用该参数调用函数，并将该参数值的结果存入缓存。

返回该参数的缓存值。

返回新函数。

注意 `memoize()` 函数返回一个新函数。在 Python 中，函数被视为*一等对象*，意味着它们可以像其他类型的变量一样使用——你可以将它们作为参数传递，并覆盖它们的定义。`memoize()` 函数是*高阶函数*（HOF）的一个例子，因为它接受其他函数作为参数。我将在整本书中使用其他高阶函数，如 `filter()` 和 `map()`。

要使用 `memoize()` 函数，我将定义 `fib()`，然后用*其记忆化版本重新定义它*。如果你运行这个，无论 *n* 多大，都会看到几乎即时的结果。

```
def main() -> None:
    args = get_args()

    def fib(n: int) -> int:
        return 1 if n in (1, 2) else fib(n - 2) * args.litter + fib(n - 1)

    fib = memoize(fib) 

    print(fib(args.generations))
```

用记忆化函数覆盖现有的 `fib()` 定义。

实现这一点的首选方法是使用*装饰器*，即修改另一个函数的函数：

```
def main() -> None:
    args = get_args()

    @memoize 
    def fib(n: int) -> int:
        return 1 if n in (1, 2) else fib(n - 2) * args.litter + fib(n - 1)

    print(fib(args.generations))
```

用 `memoize()` 函数装饰 `fib()` 函数。

尽管编写记忆化函数很有趣，但这再次证明这是一种如此常见的做法，以至于其他人已经为我们解决了这个问题。我可以移除 `memoize()` 函数，转而导入 `functools.lru_cache`（最近最少使用缓存）函数：

```
from functools import lru_cache
```

用 `lru_cache()` 函数装饰 `fib()` 函数，以最小的干扰实现记忆化：

```
def main() -> None:
    args = get_args()

    @lru_cache() 
    def fib(n: int) -> int:
        return 1 if n in (1, 2) else fib(n - 2) * args.litter + fib(n - 1)

    print(firb(args.generations))
```

通过 `lru_cache()` 函数装饰来记忆化 `fib()` 函数。注意 Python 3.6 需要括号，但 3.8 及更高版本不需要。

### 解决方案的基准测试

哪个解决方案最快？我已经展示了如何使用 bash 中的 `for` 循环配合 `time` 命令来比较命令的运行时间：

```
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

看起来使用 LRU 缓存的递归解决方案是最快的，但我的数据很少——每个程序只运行了一次。而且，我必须用肉眼查看这些数据并判断哪个最快。

有更好的方法。我安装了一个名为 [`hyperfine`](https://github.com/sharkdp/hyperfine) 的工具，可以多次运行每个命令并比较结果：


 
 ```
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

看起来 `hyperfine` 将每个命令运行了 60-66 次，对结果取平均值，发现 `solution3_recursion_lru_cache.py` 程序可能稍微快一点。另一个你可能会觉得有用的基准测试工具是 [`bench`](https://hackage.haskell.org/package/bench)，但你也可以在网上搜索其他可能更适合你口味的基准测试工具。无论你使用什么工具，基准测试与测试相结合对于挑战你关于代码的假设至关重要。

### 注意

我使用了 `--prepare` 选项来告诉 `hyperfine` 在运行命令之前移除 `__pycache__` 目录。这是由 Python 创建用于缓存程序 *字节码* 的目录。如果程序的源代码自上次运行以来没有变化，那么 Python 可以跳过编译，直接使用存在于 `__pycache__` 目录中的字节码版本。我需要移除这个目录，因为 `hyperfine` 在运行命令时检测到了统计异常值，这可能是由于缓存效应造成的。

### 测试好的、坏的和丑陋的

对于每个挑战，我希望你花一部分时间阅读测试。学习如何设计和编写测试与我展示给你的其他任何东西一样重要。正如我之前提到的，我的第一个测试检查预期的程序是否存在，并且会在请求时生成用法说明。之后，我通常会提供无效输入以确保程序失败。我想重点强调针对错误的 *n* 和 *k* 参数的测试。它们本质上是相同的，所以我只展示第一个，因为它演示了如何随机选择一个无效的整数值——可能是负数或太大：

```
def test_bad_n():
    """ Dies when n is bad """

    n = random.choice(list(range(-10, 0)) + list(range(41, 50))) 
    k = random.randint(1, 5) 
    rv, out = getstatusoutput(f'{RUN} {n} {k}') 
    assert rv != 0 
    assert out.lower().startswith('usage:') 
    assert re.search(f'n "{n}" must be between 1 and 40', out) 
```

![1](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-1)

将两个无效数字范围的列表连接起来，并随机选择一个值。

![2](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-2)

从 1 到 5 的范围中选择一个随机整数（包含两个边界）。

![3](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-3)

使用这些参数运行程序并捕获输出。

![4](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-4)

确保程序报告了失败（非零退出值）。

![5](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-5)

检查输出以用法说明开头。

![6](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO16-6)

查找描述 *n* 参数问题的错误信息。

我在测试时经常喜欢使用随机选择的无效值。这部分来自于为学生编写测试，这样他们就不会编写在单个错误输入上失败的程序，但我也发现这有助于我不小心为特定输入值编码。我还没有介绍过 `random` 模块，但它提供了一种进行伪随机选择的方式。首先，你需要导入该模块：

```
>>> import random
```

例如，你可以使用 `random.randint()` 从给定范围中选择一个整数：

```
>>> random.randint(1, 5)
2
>>> random.randint(1, 5)
5
```

或者使用 `random.choice()` 函数从某个序列中随机选择一个值。这里我想构造一个不连续的范围，将负数范围与正数范围分开：

```
>>> random.choice(list(range(-10, 0)) + list(range(41, 50)))
46
>>> random.choice(list(range(-10, 0)) + list(range(41, 50)))
-1
```

接下来的所有测试都为程序提供有效的输入，例如：

```
def test_2():
    """ Runs on good input """

    rv, out = getstatusoutput(f'{RUN} 30 4') 
    assert rv == 0 
    assert out == '436390025825' 
```

![1](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO17-1)

这些是我在尝试解决 Rosalind 挑战时得到的值。

![2](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO17-2)

程序不应在此输入上失败。

![3](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO17-3)

根据 Rosalind 的说法，这是正确答案。

测试，就像文档一样，是写给你未来自己的一封情书。尽管测试可能看起来乏味，但当你尝试添加一个功能却意外破坏了其他东西时，你会感激那些失败的测试。勤勉地编写和运行测试可以防止你部署有缺陷的程序。

### 在所有解决方案上运行测试套件

你已经看到，在每一章中我都会编写多个解决方案来探索解决问题的各种方法。我完全依赖我的测试来确保我的程序是正确的。你可能好奇我是如何自动化测试每个解决方案的过程的。看看 *Makefile* 中的 `all` 目标：

```
$ cat Makefile
.PHONY: test

test:
	python3 -m pytest -xv --flake8 --pylint --mypy fib.py tests/fib_test.py

all:
    ../bin/all_test.py fib.py
```

### 警告

`all_test.py` 程序会用每个解决方案覆盖 `fib.py` 程序，然后运行测试套件。这可能会覆盖你的解决方案。在运行 `make all` 之前，确保将你的版本提交到 Git 或至少复制一份，否则你可能会丢失你的工作。

以下是 `all` 目标运行的 `all_test.py` 程序。我将它分成两部分，从第一部分开始到 `get_args()` 为止。到目前为止，大部分内容你应该已经熟悉了：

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

![1](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO18-1)


 
 要测试的程序名称，在本例中为 `fib.py`。

![2](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO18-2)

一个布尔值 `True` 或 `False`，用于控制输出内容的多少

![3](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO18-3)

默认类型为 `str`

![4](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO18-4)

`action='store_true'` 使其成为一个布尔标志。如果该标志存在，值将为 `True`，否则为 `False`。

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

![1](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-1)

获取当前工作目录，如果你在 `04_fib` 目录中运行命令，那么这就是该目录。

![2](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-2)

在当前目录中查找所有 `solution*.py` 文件。

![3](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-3)

`filter()` 和 `partial()` 都是高阶函数（HOF），我将在下面解释。

![4](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-4)

文件名将是随机的，因此遍历排序后的文件。

![5](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-5)

将 `solution*.py` 文件复制到测试文件名。

![6](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-6)

使程序可执行。

![7](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-7)

运行 `make test` 命令，捕获返回值和输出。

![8](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-8)

检查返回值是否不为零。

![9](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-9)

退出此程序，同时打印测试输出并返回非零值。

![10](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-10)

除非程序应该保持安静，否则打印测试输出。

![11](img/#ch04.xhtml_co_creating_the_fibonacci_sequence__writing__testing__and_benchmarking_algorithms_CO19-11)

让用户知道程序正常完成。

我还没有介绍 `filter()` 或 `partial()`，但它们都是高阶函数。我将解释如何使用它们以及为什么使用它们。首先，`os.listdir()` 函数将返回目录的全部内容，包括文件和目录：

```
>>> import os
>>> files = os.listdir()
```

内容很多，所以我将从 `pprint` 模块导入 `pprint()` 函数来美化打印：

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

我想过滤出以 `solution` 开头并以 `.py` 结尾的名称。在命令行中，我会使用文件通配符如 `solution*.py` 来匹配这个模式，其中 `*` 表示*零个或多个任意字符*，`.` 是字面意义的点。这个模式的正则表达式版本稍微复杂一些，是 `solution.*\.py`，因为 `.`（点）是正则表达式元字符，表示*任意字符*，而 `*`（星号）表示*零个或多个*（见图 4-5）。要表示字面意义的点，我需要用反斜杠转义（`\.`）。注意，使用 r 字符串（*原始*字符串）来包裹这个模式是明智的。

![fig 4.5 regex](img/fig_4.5_regex.png)

###### 图 4-5. 用于查找匹配文件通配符 "solution*.py" 的正则表达式：

匹配成功时，会返回一个 `re.Match` 对象：

```
>>> import re
>>> re.match(r'solution.*\.py', 'solution1.py')
<re.Match object; span=(0, 12), match='solution1.py'>
```

匹配失败时，返回 `None` 值。这里我必须使用 `type()`，因为 `None` 值在 REPL 中不会显示：

```
>>> type(re.match(r'solution.*\.py', 'fib.py'))
<class 'NoneType'>
```

我想将这个匹配应用到 `os.listdir()` 返回的所有文件上。我可以使用 `filter()` 和 `lambda` 关键字来创建一个*匿名*函数。`files` 中的每个文件名都作为 `name` 参数传递给匹配。`filter()` 只返回给定函数返回真值的元素，因此那些匹配失败时返回 `None` 的文件名被排除：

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

你看 `re.match()` 函数接受两个参数——一个模式和一个要匹配的字符串。`partial()` 函数允许我*部分应用*该函数，结果是一个新函数。例如，`operator.add()` 函数期望两个值并返回它们的和：

```
>>> import operator
>>> operator.add(1, 2)
3
```

我可以创建一个给任意值加一的函数，如下所示：

```
>>> from functools import partial
>>> succ = partial(op.add, 1)
```

`succ()` 函数需要一个参数，并返回后继值：

```
>>> succ(3)
4
>>> succ(succ(3))
5
```

同样，我可以创建一个函数 `f()`，它用第一个参数（一个正则表达式模式）部分应用 `re.match()` 函数：

```
>>> f = partial(re.match, r'solution.*\.py')
```

`f()` 函数正在等待一个字符串来应用匹配：

```
>>> type(f('solution1.py'))
<class 're.Match'>
>>> type(f('fib.py'))
<class 'NoneType'>
```

如果你不带参数调用它，会得到一个异常：

```
>>> f()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: match() missing 1 required positional argument: 'string'
```

我可以用部分应用的函数替换 `lambda`，作为 `filter()` 的第一个参数：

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

我的编程风格严重依赖纯函数式编程思想。我发现这种风格就像玩乐高——小型、定义明确且经过测试的函数可以组合成更大的程序，并且运行良好。

### 深入探索


 
编程有多种不同的风格，例如过程式、函数式、面向对象等等。即使在像 Python 这样的面向对象语言中，我也可以采用截然不同的方法来编写代码。第一种解决方案可以被视为一种`动态规划`方法，因为你试图先解决较小的子问题来解决更大的问题。如果你觉得递归函数很有趣，汉诺塔问题则是另一个经典练习。像 Haskell 这样的纯函数式语言大多避免使用`for`循环等结构，而是严重依赖这类解决方案。无论是自然语言还是编程语言，都会塑造我们的思维方式，我鼓励你尝试用你熟悉的其他语言来解决这个问题，看看你能写出怎样不同的解决方案。

### 回顾

- 在`get_args()`函数中，你可以手动验证参数，并使用`parser.error()`函数来手动生成`argparse`错误。
- 列表可以通过压入和弹出元素来用作栈。
- 在函数中使用`yield`会将其转变为生成器。当函数产生一个值时，该值被返回，并且函数的状态会被保存，直到请求下一个值。生成器可用于创建可能无限的数据流。
- 递归函数会调用自身，递归可能导致严重的性能问题。一种解决方案是使用记忆化来缓存值，避免重复计算。
- 高阶函数是指以其他函数作为参数的函数。
- Python 的函数装饰器将高阶函数应用于其他函数。
- 基准测试是确定最佳性能算法的重要技术。`hyperfine`和`bench`工具允许用户在多次迭代中比较命令的运行时间。
- `random`模块提供了许多用于伪随机选择值的函数。

## 第 5 章 计算 GC 含量：解析 FASTA 和分析序列

在第 1 章中，你统计了 DNA 字符串中所有碱基的数量。在本练习中，你需要统计序列中 G 和 C 的数量，并除以序列长度来计算 GC 含量，具体描述见[Rosalind GC 页面](http://rosalind.info/problems/gc)。GC 含量在多个方面具有信息价值。较高的 GC 含量水平表明分子生物学中相对较高的熔解温度，编码蛋白质的 DNA 序列往往位于 GC 富集区域。解决这个问题有多种方法，它们都始于使用 Biopython 解析 FASTA 文件——生物信息学中的关键文件格式。我将向你展示如何使用`Bio.SeqIO`模块来遍历文件中的序列，以识别 GC 含量最高的序列。

你将学到：

- 如何使用`Bio.SeqIO`解析 FASTA 格式
- 使用列表推导式、`filter()`和`map()`表达`for`循环概念的多种方式
- 解析大文件时如何应对内存分配等运行时挑战
- 更多关于`sorted()`函数的知识
- 如何在格式字符串中包含格式化指令
- 如何使用`sum()`函数对数字列表求和
- 如何使用正则表达式统计字符串中模式出现的次数

#### 入门

本程序的所有代码和测试都在`05_gc`目录中。虽然我想把这个程序命名为`gc.py`，但这会与一个非常重要的 Python 模块[`gc.py`](https://docs.python.org/3/library/gc.html)冲突，该模块用于垃圾回收，例如释放内存。因此，我将使用`cgc.py`来表示`calculate GC`。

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

与第 2 章一样，本程序期望文件作为输入，并会拒绝无效或不可读的文件。为了说明后一点，使用`touch`创建一个空文件，然后使用`chmod`（更改模式）将权限设置为`000`（所有读/写/执行位关闭）：

```
$ touch cant-touch-this
$ chmod 000 cant-touch-this
```

注意错误消息明确告诉我没有读取该文件的权限：

```
$ ./cgc.py cant-touch-this
usage: cgc.py [-h] FILE
cgc.py: error: argument FILE: can't open 'cant-touch-this': \
[Errno 13] Permission denied: 'cant-touch-this'
```

现在用有效输入运行程序，观察程序打印出 GC 百分比最高的记录的 ID：

```
$ ./cgc.py tests/inputs/1.fa
Rosalind_0808 60.919540
```

开始之前，删除这个程序并重新开始：

```
$ new.py -fp 'Compute GC content' cgc.py
Done, see new script "cgc.py".
```

以下展示了如何修改程序的第一部分，以接受一个有效的、可读的文件作为位置参数：

```
class Args(NamedTuple):
    """ Command-line arguments """
    file: TextIO 

# --------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Compute GC content',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', 
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        help='Input sequence file')

    args = parser.parse_args()

    return Args(args.file)
```

`Args`类的唯一属性是一个文件句柄。

创建一个位置参数`file`，它必须是一个可读文本文件。

你的程序现在应该能重现前面的用法。将你的`main()`修改为此：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

验证它会打印输入文件的名称：

```
$ ./cgc.py tests/inputs/1.fa
tests/inputs/1.fa
```

最后，运行`pytest`看看你的进展。你应该通过前三个测试，第四个失败：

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

测试正在使用第一个输入文件运行程序。

预期输出是给定的字符串。

这是预期的字符串。


 
这是打印出的字符串。

到目前为止，你已经创建了一个语法正确、结构良好且有文档记录的程序，用于验证文件输入，而且所做的工作相对较少。接下来你需要弄清楚如何找到 GC 含量最高的序列。

#### 使用 Biopython 解析 FASTA

你已经验证了该程序的输入将是一个文件。现在我们来谈谈该文件的内容。它应该是 FASTA 格式的序列数据，这是表示生物序列的一种常见方式。让我们查看第一个文件以了解该格式：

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

FASTA 记录以行首的`>`开头。序列 ID 是`>`之后到空格之前的任何文本。

序列可以是任意长度，可以跨越多行，也可以放在单行上。

> **注意**
> 
> FASTA 文件的头部可能很快就会变得非常复杂。我鼓励你从 NCBI 查找真实序列，或者查看`17_synth/tests/inputs`目录中的文件以获取更多示例。

虽然教你手动解析这个文件会很有趣（对某些人来说），但我将直接使用 Biopython 的`Bio.SeqIO`模块：

```
>>> from Bio import SeqIO
>>> recs = SeqIO.parse('tests/inputs/1.fa', 'fasta') 
```

第一个参数是输入文件的名称。由于此函数可以解析许多不同的记录格式，第二个参数是数据的格式![](https://www.example.com/image.png)

`recs`的`type()`是什么？

```
>>> type(recs)
<class 'Bio.SeqIO.FastaIO.FastaIterator'>
```

我已经展示过几次迭代器了，甚至在第 4 章中创建了一个。在那个练习中，我使用`next()`函数从斐波那契序列生成器中获取下一个值。我将获取第一条记录并检查其`type()`：

```
>>> rec = next(recs)
>>> type(rec)
<class 'Bio.SeqRecord.SeqRecord'>
```

要了解更多关于序列记录的信息，我强烈建议你阅读[SeqRecord 文档](https://biopython.org/wiki/SeqRecord)，以及在 REPL 中使用`help(rec)`查看文档。FASTA 记录的数据必须被解析，这意味着要从其语法和结构中辨别出某些含义。如果你在 REPL 中计算`rec`的值，你会看到类似字典的内容。此输出与`repr(seq)`相同，用于"返回对象的规范字符串表示"：

```
SeqRecord(
  seq=Seq('CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGC...AGG'), 
  id='Rosalind_6404', 
  name='Rosalind_6404', 
  description='Rosalind_6404',
  dbxrefs=wk)
```

序列的多行被连接成一个由`Seq`对象表示的单一序列。

FASTA 记录的 ID 是头部中`>`之后的所有字符，直到第一个空格为止。

`SeqRecord`对象还旨在处理具有更多字段的数据，如`name`、`description`和数据库交叉引用（`dbxrefs`）。由于此 FASTA 记录中缺少这些字段，因此 ID 被复制为 name 和 description，而`dbxrefs`为空列表。

如果你`print()`序列，这些信息将被字符串化，因此更容易阅读。此输出与`str(rec)`相同，旨在提供对象的有用字符串表示：

```
>>> print(rec)
ID: Rosalind_6404
Name: Rosalind_6404
Description: Rosalind_6404
Number of features: 0
Seq('CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGC...AGG')
```

该程序最显著的特征是记录的序列。你可能期望这是一个`str`，但它实际上是另一个对象：

```
>>> type(rec.seq)
<class 'Bio.Seq.Seq'>
```

使用`help(rec.seq)`查看`Seq`对象提供的属性和方法。我只需要 DNA 序列本身，可以通过使用`str()`函数将序列强制转换为字符串来获取：

```
>>> str(rec.seq)
'CCTGCGGAAGATCGGCACTAGAATAGCCAGAACCGTTTCTCTGAGGCTTCCGGCCTTCCCTCCCACTAATAATTCTGAGG'
```

注意，这是我第 3 章最后一个解决方案中使用的相同类，用于创建反向互补序列。我可以在这里这样使用它：

```
>>> rec.seq.reverse_complement()
Seq('CCTCAGAATTATTAGTGGGAGGGAAGGCCGGAAGCCTCAGAGAAACGGTTCTGG...AGG')
```

`Seq`对象还有许多其他有用的方法，我鼓励你探索文档，因为这些方法可以节省你很多时间。此时，你可能觉得已经有足够的信息来完成挑战了。你需要遍历所有序列，确定有多少百分比的碱基是`G`或`C`，并返回具有最大值的记录的 ID 和 GC 含量。我鼓励你自己写一个解决方案。如果你需要更多帮助，我将向你展示一种方法，然后在解决方案中介绍几种变体。

#### 使用 for 循环迭代序列

因为我使用`argparse`来验证文件输入参数，`file`参数将是一个打开的文件句柄。之前我展示了`SeqIO.parse()`的第一个参数是文件名，它也可以使用文件句柄。请记住，该函数还需要知道输入文件的格式作为第二个参数：

```
>>> from Bio import SeqIO
>>> recs = SeqIO.parse(open('./tests/inputs/1.fa'), 'fasta')
```

我可以使用`for`循环遍历每条记录，打印 ID 和序列的前 10 个碱基：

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

之前我展示了`recs`是一个`Bio.SeqIO.FastaIO.FastaIterator`，像所有迭代器一样，它会产生值直到耗尽。如果你想再次遍历记录，你需要使用`SeqIO.parse()`函数重新创建`recs`对象。

目前，假设序列是这样的：

```
>>> seq = 'CCACCCTCGTGGTATGGCT'
```

我需要找到该字符串中有多少个 C 和 G。我可以使用另一个`for`循环来迭代序列的每个碱基，并在碱基为`G`或`C`时递增计数器。

```
gc = 0 
for base in seq: 
    if base in ('G', 'C'): 
        gc += 1 
```

初始化 G/C 碱基计数的变量。

迭代序列中的每个碱基（字符）。

查看碱基是否在包含`G`或`C`的元组中。

递增 GC 计数器。


 
要计算 GC 含量百分比，将 GC 计数除以序列长度：

```
>>> gc
12
>>> len(seq)
19
>>> gc / len(seq)
0.631578947368421
```

程序的输出应为 GC 含量最高的序列 ID、一个空格，以及截断至六位有效数字的 GC 含量。格式化数字最简单的方法是深入了解 `str.format()`。`help` 中的文档不多，因此我建议你阅读 [PEP 3101](https://www.python.org/dev/peps/pep-3101/) 了解高级字符串格式化。

我已经展示了如何使用 `{}` 作为占位符，通过 `str.format()` 或 f-string 来插值变量。我可以在花括号中的冒号（`:`）后添加格式化指令。其语法类似于类 C 语言中 `printf()` 函数的用法，因此 `{:0.6f}` 表示保留 6 位小数的浮点数：

```
>>> '{:0.6f}'.format(gc * 100 / len(seq))
'63.157895'
```

或者直接在 f-string 中执行代码：

```
>>> f'{gc * 100 / len(seq):0.06f}'
'63.157895'
```

要找出 GC 含量最高的序列，你有几种选择，我将在解决方案中演示两种：

* 创建一个包含所有 ID 和 GC 含量的列表（元组列表会很合适）。按 GC 含量对列表进行排序，并取最大值。
* 跟踪最大值的 ID 和 GC 含量。当发现新的最大值时，覆盖原有值。

我认为这些已经足够让你完成解决方案了。你可以的。恐惧是思维的杀手。坚持下去，直到通过 `all` 测试，包括那些用于代码风格检查和类型检查的测试。你的测试输出应该类似这样：

```
$ make test
python3 -m pytest -xv --disable-pytest-warnings --flake8 --pylint --mypy \
  cgc.py tests/cgc_test.py
============================= test session starts ==============================
...

cgc.py::FLAKE8 SKIPPED                                                   [ 10%]
cgc.py::mypy PASSED                                                      [ 20%]
tests/cgc_test.py::FLAKE8 SKIPPED                                        [ 30%]
tests/cgc_test.py::mypy PASSED                                           [ 40%]
tests/cgc_test.py::test_exists PASSED                                    [ 50%]
tests/cgc_test.py::test_usage PASSED                                     [ 60%]
tests/cgc_test.py::test_bad_input PASSED                                 [ 70%]
tests/cgc_test.py::test_good_input1 PASSED                               [ 80%]
tests/cgc_test.py::test_good_input2 PASSED                               [ 90%]
::mypy PASSED                                                            [100%]
===================================== mypy =====================================

Success: no issues found in 2 source files
========================= 8 passed, 2 skipped in 1.60s =========================
```

### 解决方案

和之前一样，所有解决方案共享相同的 `get_args()`，因此只展示差异部分。

#### 解决方案 1：使用列表

来看我的第一个解决方案。我总是尽量从最明显、最简单的方式开始，你会发现这通常也是最冗长的。一旦理解了逻辑，希望你能跟上更强大、更简洁的表达方式。对于第一个解决方案，请确保从 `typing` 模块导入 `List` 和 `Tuple`：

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

1. 初始化一个空列表，用于保存 GC 含量和序列 ID 组成的元组。
2. 遍历输入文件中的每条记录。
3. 初始化 GC 计数器。
4. 遍历每个碱基的大写序列，防止可能出现的混合大小写输入。
5. 检查碱基是否为 `C` 或 `G`。
6. 增加 GC 计数器。
7. 计算 GC 含量。
8. 追加一个包含 GC 含量和序列 ID 的新元组。
9. 取最大值。
10. 打印最高值对应的序列 ID 和 GC 含量。

> **注意**
>
> `seqs` 变量上的类型注解 `List[Tuple[float, str]]` 不仅提供了一种使用 `mypy` 等工具以编程方式检查代码的方法，还增加了一层文档说明。阅读这段代码的人不必跳到后面去看列表中会添加什么类型的数据，因为它已经通过类型进行了明确描述。

在这个解决方案中，我决定创建包含所有 ID 和 GC 百分比的列表，主要是为了展示如何创建元组列表。然后我想指出 Python 排序的一些神奇特性。先从 `sorted()` 函数开始，它对字符串的排序正如你所想：

```
>>> sorted(['McClintock', 'Curie', 'Doudna', 'Charpentier'])
['Charpentier', 'Curie', 'Doudna', 'McClintock']
```

当所有值都是数字时，它们将按数字排序，所以这对我来说很方便，这很好：

```
>>> sorted([2, 10, 1])
[1, 2, 10]
```

注意，相同的值作为 `字符串` 时将按字典序排序：

```
>>> sorted(['2', '10', '1'])
['1', '10', '2']
```

现在考虑一个元组列表，其中第一个元素是 `float`，第二个元素是 `str`。`sorted()` 会如何处理？首先按第一个元素以 `数字方式` 排序，然后按第二个元素以 `字典序` 排序：

```
>>> sorted([(0.2, 'foo'), (.01, 'baz'), (.01, 'bar')])
[(0.01, 'bar'), (0.01, 'baz'), (0.2, 'foo')]
```

将 `seqs` 的结构设为 `List[Tuple[float, str]]` 利用了 `sorted()` 的这种内置行为，使我能够快速按 GC 含量对序列进行排序，并选择最高值：

```
>>> high = sorted(seqs)[-1]
```

这与查找最高值相同，`max()` 函数可以更轻松地完成：

```
>>> high = max(seqs)
```

`high` 是一个元组，其中第 1 个位置是序列 ID，第 0 个位置是需要格式化的 GC 含量：

```
print(f'{high[1]} {high[0]:0.6f}')
```

#### 解决方案 2：类型注解和单元测试

隐藏在 `for` 循环中的是一段计算 GC 的代码核心，需要将其提取到一个带有测试的函数中。遵循测试驱动开发（TDD）的理念，我将首先定义一个 `find_gc()` 函数：

```
def find_gc(seq: str) -> float: 
    """ Calculate GC content """

    return 0. 
```

1. 该函数接受一个 `str` 并返回一个 `float`。


 
目前，返回 `0`。注意末尾的 `.` 告诉 Python 这是一个 `float`。这是 `0.0` 的简写。

接下来，我将定义一个用作单元测试的函数。由于我使用的是 `pytest`，这个函数的名称必须以 `test_` 开头。由于我要测试的是 `find_gc()` 函数，我喜欢将函数命名为 `test_find_gc`。我将使用一系列 `assert` 语句来测试函数对于给定输入是否返回预期结果。注意这个测试函数既作为正式测试，又作为额外的文档，因为读者可以清楚地看到输入和输出：

```
def test_find_gc():
    """ Test find_gc """

    assert find_gc('') == 0.
    assert find_gc('C') == 100.
    assert find_gc('G') == 100.
    assert find_gc('CGCCG') == 100.
    assert find_gc('ATTAA') == 0.
    assert find_gc('ACGT') == 50.
```

如果一个函数接受 `str`，我总是先用空字符串进行测试，以确保它返回有用的结果。

单个 `C` 应该是 100% GC。

单个 `G` 也是如此。

其他各种测试，以不同百分比混合碱基。

很少有可能穷尽检查函数的每一个可能输入，所以我经常依赖抽查。注意 `hypothesis` 模块可以生成随机值用于测试。想必，`find_gc()` 函数足够简单，这些 LOC 这些测试就足够了。我写函数的目标是使它们尽可能简单，但不过分简单。

> 编写代码有两种方式：编写简单到明显没有 bug 的代码，或者编写复杂到没有明显 bug 的代码。
>
> 托尼·霍尔

`find_gc()` 和 `test_find_gc()` 函数位于 `cgc.py` 程序中，而不是在 `tests/cgc_test.py` 模块中。要执行单元测试，我对源代码运行 `pytest`，*预期测试会失败*：

```
$ pytest -v cgc.py
============================ test session starts ============================
...

cgc.py::test_find_gc FAILED                                           [100%]

================================= FAILures =================================
__________________________________ test_gc __________________________________

    def test_find_gc():
        """ Test find_gc """

        assert find_gc('') == 0.
>       assert find_gc('C') == 100.
E       assert 0 == 100.0
E         +0
E         -100.0

cgc.py:74: AssertionError
========================== short test summary info ==========================
FAILED cgc.py::test_gc - assert 0 == 100.0
============================= 1 failed in 0.32s =============================
```

单元测试如预期般失败。

第一个测试通过了，因为它期望的是 0。

这个测试失败了，因为它应该返回 100。

现在我建立了一个可以从中继续推进的基线。我知道我的代码未能满足通过测试正式定义的一些预期。为了修复这个问题，我将所有相关代码从 `main()` 移到函数中：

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

这防止了当序列为空字符串时尝试除以 0。

如果没有序列，GC 含量为 0。

这与之前的代码相同。

再次运行 `pytest` 以检查函数是否正常工作：

```
$ pytest -v cgc.py
============================ test session starts ============================
...

cgc.py::test_gc PASSED                                                [100%]

============================= 1 passed in 0.30s =============================
```

这就是测试驱动开发：

* 定义要测试的函数
* 编写测试
* 确保函数未通过测试
* 使函数工作
* 确保函数通过测试（以及你之前的所有测试仍然通过）

如果你后来遇到触发代码 bug 的序列，你修复代码并将这些序列添加为更多测试。你不必担心 `find_gc()` 函数收到 `None` 或整数列表等奇怪情况，*因为我使用了类型注解*。测试很有用。类型注解很有用。将测试和类型结合起来，可以产生更容易验证和理解的代码。

我想对这个解决方案再做一处补充，即添加一个自定义类型来记录包含 GC 含量和序列 ID 的元组。我将它命名为 `MySeq`，只是为了避免与 `Bio.Seq` 类混淆。将其添加到 `Args` 定义下方：

```
class MySeq(NamedTuple):
    """ Sequence """
    gc: float
    name: str
```

GC 含量是一个百分比。

我更希望使用字段名 `id`，但这与 Python 内置的 `id()` *identity* 函数冲突。

以下是如何将其整合到代码中：

```
def main() -> None:
    args = get_args()
    seqs: List[MySeq] = []

    for rec in SeqIO.parse(args.file, 'fasta'):
        seqs.append(MySeq(find_gc(rec.seq), rec.id))

    high = sorted(seqs)[-1]
ink print(f'{high.name} {high.gc:0.6f}')
```

使用 `MySeq` 作为类型注解。

使用 `find_gc()` 函数的返回值和记录 ID 创建 `MySeq`。

这仍然有效，因为 `MySeq` 是一个元组。

使用字段访问而不是元组的索引位置。

这个版本的程序可以说更容易阅读。你可以而且应该创建尽可能多的自定义类型，以更好地记录和测试你的代码。

#### 解决方案 3：保持一个运行中的最大变量

之前的解决方案工作良好，但它有点冗长，并且不必要地跟踪了*所有*序列，而实际上我只关心最大值。鉴于测试输入很小，这永远不会成为问题，但生物信息学总是关于扩展。试图存储所有序列的解决方案最终会遇到瓶颈。考虑处理 100 万个序列，或 10 亿个，或 1000 亿个。最终，我会耗尽内存。

这里有一个可以扩展到任意数量序列的解决方案，因为它只分配一个元组来记住最高值：


 
 ```
def main():
    args = get_args()
    high = MySeq(0., '') 

    for rec in SeqIO.parse(args.file, 'fasta'):
        pct = find_gc(rec.seq) 
        if pct > high.gc: 
            high = MySeq(pct, rec.id) 

    print(f'{high.name} {high.gc:0.6f}') 
```

![1](img/#ch05.xhtml_co_computing_gc_content__parsing_fasta_and_analyzing_sequences_CO14-1)

初始化一个变量来记录最高值。类型注解是多余的，因为 `mypy` 会期望这个变量始终保持这种类型。

![2](img/#ch05.xhtml_co_computing_gc_content__parsing_fasta_and_analyzing_sequences_CO14-2)

计算 GC 含量。

![3](img/#ch05.xhtml_co_computing_gc_content__parsing_fasta_and_analyzing_sequences_CO14-3)

查看 GC 百分比是否大于最高值。

![4](img/#ch05.xhtml_co_computing_gc_content__parsing_fasta_and_analyzing_sequences_CO14-4)

如果是，用这个 GC 百分比和序列 ID 覆盖最高值。

![5](img/#ch05.xhtml_co_computing_gc_content__parsing_fasta_and_analyzing_sequences_CO14-5)

打印最高值。

对于这个解决方案，我还采用了一种稍有不同的方法来计算 GC：

```
def find_gc(seq: str) -> float:
    """ Calculate GC content """

    return (seq.upper().count('C') + 
            seq.upper().count('G')) * 100 / len(seq) if seq else 0 
```

![1](img/#ch05.xhtml_co_computing_gc_content__parsing_fasta_and_analyzing_sequences_CO15-1)

使用 `str.count()` 方法查找序列中的 C 和 G。

![2](img/#ch05.xhtml_co_computing_gc_content__parsing_fasta_and_analyzing_sequences_CO15-2)

由于序列的状态有两种条件——空字符串或非空字符串——我更喜欢使用单个 `return` 配合条件表达式来编写。

我将用最后一个解决方案与这个方案进行基准测试。首先，我需要生成一个包含大量序列的输入文件，比如 10K 条。在 `05_gc` 目录中，你会找到一个 `genseq.py` 文件，类似于我在 `02_rna` 目录中使用过的那个。这个文件生成一个 FASTA 文件：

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

下面是我生成输入文件的方法：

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

看起来第三个解决方案比第二个快大约四倍，运行在 10K 条序列上。你可以尝试生成更多更长的序列来进行自己的基准测试。我强烈建议你创建一个至少包含 100 万条序列的文件，并将你的第一个解决方案与这个版本进行比较。

#### 解决方案 4：使用带有守卫条件的列表推导式

图 5-1 展示了另一种查找序列中所有 C 和 G 的方法，即使用列表推导式以及第一个解决方案中的复合 `if` 比较，这被称为*守卫条件*：

![fig 5.1 if guard](img/fig_5.1_if_guard.png)

###### 图 5-1. 带有守卫条件的列表推导式只会选择那些对 `if` 表达式返回真值的元素。

列表推导式只产生通过守卫测试的元素，我可以进一步通过检查 `base` 是否在字符串 `'CG'` 中来缩短代码：

```
>>> gc = [base for base in 'CCACCCTCGTGGTATGGCT' if base in 'CG']
>>> gc
['C', 'C', 'C', 'C', 'C', 'C', '


 
你应该阅读 `help(re)`，因为这是一个非常有用的模块。我想使用 `re.findall()` 函数来查找字符串中某个模式的所有出现位置。我可以通过使用方括号括起想要包含的任何字符，为正则表达式引擎创建一个`字符类`模式。类 `[GC]` 表示`匹配 G 或 C`：

```
>>> re.findall('[GC]', 'CCACCCTCGTGGTATGGCT')
['C', 'C', 'C', 'C', 'C', 'C', '
```


 
 *   你可以使用多种结构来遍历可迭代对象中的所有元素，包括`for`循环、列表推导式以及`filter()`和`map()`函数。

*   在生物信息学中，输入文件可能非常庞大，因此避免编写读取整个文件的算法（如序列文件）通常很重要。

*   `sorted()`函数会分别按字典序和数值大小对同构的字符串列表和数字列表进行排序。它还可以使用元组的每个位置按顺序对同构的元组列表进行排序。

*   字符串的格式化模板可以包含类`printf()`的指令，以控制输出值的呈现方式。

*   `sum()`函数会将一个数字列表相加。

*   正则表达式可以在字符串中查找文本模式。

^(1) "数周的编码可以节省你数小时的规划。" —— 佚名

## 第 6 章 寻找汉明距离：计数点突变

汉明距离（以序言中提到的同一位理查德·汉明命名）是将一个字符串更改为另一个字符串所需的编辑次数。它是衡量序列相似性的一种指标。我还写过其他几种衡量指标，从第 1 章中计数所有碱基开始，到第 5 章中计算 GC 含量。虽然 GC 含量在实际中可以提供信息，因为编码区往往富含 GC，但四核苷酸频率却远不够有用。例如，序列`AAACCCGGGTTT`和`CGACGATATGTC`截然不同，却产生相同的特征：

```
$ ./dna.py AAACCCGGGTTT
3 3 3 3
$ ./dna.py CGACGATATGTC
3 3 3 3
```

单独来看，四核苷酸频率使这些序列看起来相同，但很明显它们会产生完全不同的蛋白质序列，因此功能上可能完全不同。图 6-1 展示了这两个序列的比对，表明 12 个碱基中只有 3 个是共享的，意味着它们只有 25%的相似性。

![fig 6.1 align](img/fig_6.1_align.png)

###### 图 6-1 两个序列的比对，竖线表示匹配的碱基。

相比之下，这些序列之间的汉明距离为 9，意味着需要改变 9 个碱基才能将一个序列转换为另一个序列。汉明距离在生物信息学中基本等同于单核苷酸多态性（SNPs，发音为*snips*）或单核苷酸变异（SNVs，发音为*snivs*）。请注意，该算法远不及序列比对等方法，因为后者可以识别插入和缺失，而它只考虑将一个碱基更改为另一个值的情况。例如，图 6-2 显示序列`AAACCCGGGTTT`和`AACCCGGGTTTA`在比对时（左侧）有 92%的相似性，因为它们只相差一个碱基。然而，汉明距离（右侧）显示只有 4 个碱基相同，这意味着它们只有 33%的相似性。

![fig 6.2 align2](img/fig_6.2_align2.png)

###### 图 6-2 这些序列的比对显示它们几乎相同，而汉明距离发现它们只有 33%的相似性。

该程序将始终严格从字符串的开头进行比较，这限制了其在实际生物信息学中的应用。尽管如此，这种简单的算法证明是序列相似性的一个有用的度量标准，而且编写实现过程展示了 Python 中许多有趣的解决方案。

在本章中，你将学习：

*   如何使用`abs()`和`min()`函数

*   如何组合两个可能不等长的列表中的元素

*   如何使用带守卫的列表推导式以及它与`filter()`的关系

*   如何使用`lambda`或现有函数编写`map()`

*   如何使用`operator`模块中的函数

*   如何使用`itertools.starmap()`函数

#### 入门

你应该在仓库的`06_hamm`目录中工作。我建议你先了解一下解决方案的工作原理，因此将其中一个复制到`hamm.py`程序并请求帮助：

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

该程序需要一个文件作为输入，因此你可以安全地假设它使用了`argparse.FileType`。该文件的结构应该如[Rosalind 页面](http://rosalind.info/problems/hamm/)上所示的输入，两个序列由换行符分隔：

```
$ cat tests/inputs/1.txt
GAGCCTACTAACGGGAT
CATCGTAATGACGGCCT
```

使用此输入运行程序并验证答案为 7：

```
$ ./hamm.py tests/inputs/1.txt
7
```

运行测试（使用`pytest`或`make test`）以查看通过的测试套件。一旦你觉得理解了预期内容，删除此文件并从头开始：

```
$ new.py -fp 'Hamming distance' hamm.py
Done, see new script "hamm.py".
```

定义参数，使程序需要单个位置文件参数：

```
import argparse
from typing import NamedTuple, TextIO

class Args(NamedTuple):
    """ Command-line arguments """
    file: TextIO

# --------------------------------------------------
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

修改`main()`以打印输入文件的内容。请记住，`args.file`是一个打开的文件句柄，因此我可以调用`args.file.read()`来读取全部内容。由于文件以换行符结尾，我将告诉`print()`不要添加自己的换行符：

```
def main() -> None:
    args = get_args()
    print(args.file.read(), end='')
```

此时，你应该有一个程序可以打印用法、验证文件输入并打印文件内容：

```
$ ./hamm.py tests/inputs/1.txt
GAGCCTACTAACGGGAT
CATCGTAATGACGGCCT
```

如果你运行`pytest`，应该会发现程序通过了前三个测试。它应该无法通过`test_input1`，并显示类似以下的消息：

```
=================================== FAILURES ===================================
_________________________________ test_input1 __________________________________

    def test_input1() -> None:
        """ Test with input1 """

>       run(INPUT1, '7')

tests/hamm_test.py:58:
_ _ _ _ _ _ _ _ _ _ _ _ _


 
读取内容，按换行符分割成列表，取前两个元素，解包到两个变量中。

要理解这是如何工作的，先看读取第一个输入文件的情况：

```
>>> fh = open('./tests/inputs/1.txt')
>>> contents = fh.read()
>>> contents
'GAGCCTACTAACGGGAT\nCATCGTAATGACGGCCT\n'
```

注意，文件句柄在调用 `fh.read()` 后已经被耗尽：

```
>>> fh.read()
''
```

这就是为什么我要将内容保存到变量中。若要再次读取该句柄，可以使用 `seek()` 将流位置移回开头：

```
>>> fh.seek(0)
0
>>> fh.read()
'GAGCCTACTAACGGGAT\nCATCGTAATGACGGCCT\n'
```

`str.splitlines()` 函数会按换行符将内容分割成列表，我可以使用切片语法确保只获取列表的前两个元素：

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

许多问题潜伏其中。例如，如果输入文件为空怎么办？在调用 `str.splitlines()` 之前一切正常，因为该函数会返回一个空列表：

```
>>> open('./tests/inputs/empty.txt').read().splitlines()
[]
```

Python 使用范围进行切片时，对于不存在的切片范围会返回空列表：

```
>>> open('./tests/inputs/empty.txt').read().splitlines()[:2]
[]
```

但当我尝试将空列表赋值给两个变量时，就会引发异常：

```
>>> seq1, seq2 = open('./tests/inputs/empty.txt').read().splitlines()[:2]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: not enough values to unpack (expected 2, got 0)
```

这段代码在第一个输入文件上运行良好：

```
$ ./hamm.py tests/inputs/1.txt
GAGCCTACTAACGGGAT CATCGTAATGACGGCCT
```

但在空文件上，未捕获的异常就露出了它丑陋的嘴脸：

```
$ ./hamm.py tests/inputs/empty.txt
Traceback (most recent call last):
  File "./hamm.py", line 48, in <module>
    main()
  File "./hamm.py", line 37, in main
    seq1, seq2 = args.file.read().splitlines()[:2]
ValueError: not enough values to unpack (expected 2, got 0)
```

虽然你可能理解这个错误信息，但假设你把程序交给了一位不懂 Python 的同事。他们能理解如何修复这个问题吗？从技术上讲，错误信息是明确的——它想要解包两个值但一个都没得到——但这对于除了相当熟练的 Python 程序员之外的任何人来说，几乎都是无法理解的。

### 注意

这里问题的根源在于，我将多个操作链式调用，而这些操作对数据有潜在的假设，当使用空文件时这些假设就被违反了。Python 中没有任何机制强制你去面对读取操作可能失败、`splitlines` 可能返回空值、列表切片赋值可能失败的事实。所有这些复杂性都落在了 Python 程序员的肩上，这就是为什么我必须极度谨慎。试着在 Haskell 或 Rust 中进行这种操作以作比较。虽然这些语言的代码最初可能更难写，但它们会强制你以编程方式处理所有可能的失败情况。

相反，我想确保输入文件恰好包含两行。我会将文件的行读取到列表中，并检查该列表是否恰好包含两个元素。我将使用 `sys.exit()` 函数生成更有用的错误信息，这意味着我需要添加 `import sys`：

```
def main():
    args = get_args()

    lines = args.file.read().splitlines() 

    if len(lines) != 2: 
        sys.exit(f'Input file "{args.file.name}" must have two lines') 

    seq1, seq2 = lines 
    print(seq1, seq2) 
```

读取输入文件并将内容按换行符分割成列表。

检查是否恰好有两行。

打印错误信息并以非零值退出程序。

解包序列。

打印序列

现在看看给定空文件时的区别。我应该通过提供 `useful` 错误信息来帮助用户解决他们自己的问題，以此表示对用户的尊重和体谅。

```
$ ./hamm.py tests/inputs/empty.txt
Input file "tests/inputs/empty.txt" must have two lines.
```

我现在要挑战你使用费曼算法来实现汉明距离的计算：

1. 写下问题。
2. 认真思考。
3. 写下解决方案。

花上几个小时甚至几天来解决这个问题完全没问题。不必急于找到解决方案。思考一下，例如，如何遍历两个字符串的位置并比较字符，以找出那些不相等的字符。如果你想获得正确的方向指引，请继续阅读，我会介绍一些思路，它们将构成第一个解决方案。

#### 遍历两个字符串的字符

此时，你已经安全地从文件中读取了两个序列作为输入。现在来求它们的汉明距离。首先，考虑这两个序列：

```
>>> seq1, seq2 = 'AC', 'ACGT'
```

距离是 2，因为你要么需要在第一个序列中添加 `GT`，要么需要从第二个序列中移除 `GT`。我认为基线距离是它们长度的差值。注意，Rosalind 挑战假设两个字符串长度相等，但我想利用这个练习来考虑不同长度的字符串。

根据你做减法的顺序，可能会得到负数：

```
>>> len(seq1) - len(seq2)
-2
```

使用 `abs()` 函数获取绝对值：

```
>>> distance = abs(len(seq1) - len(seq2))
>>> distance
2
```

现在我将考虑如何遍历它们共有的字符。我可以使用 `min()` 函数找到较短序列的长度：

```
>>> min(len(seq1), len(seq2))
2
```

并将其与 `range()` 一起使用来获取共有字符的索引：

```
>>> for i in range(min(len(seq1), len(seq2))):
...     print(seq1[i], seq2[i])
...
A A
C C
```

当这两个字符 `not` 相等时，`distance` 变量应该递增。我相信这些信息已经足够让你编写出能通过测试套件的解决方案。一旦你有了可行的解决方案，探索一下编写算法的其他方式，并继续使用测试套件检查你的工作。除了通过 `pytest` 运行测试外，务必使用 `make test` 选项来验证你的代码是否也通过了各种代码风格检查和类型检查测试。

### 解决方案

本节将逐步介绍八种计算汉明距离的方法，从完全手动的多行代码计算开始，到将多个函数组合在一行的解决方案结束。

#### 解决方案 1：遍历并计数

第一个解决方案遵循了引言中的建议：

```
def main():
    args = get_args()
    lines = args.file.read().splitlines()

    if len(lines) != 2:
        sys.exit(f'Input file "{args.file.name}" must have two lines.')

    seq1, seq2 = lines
    l1, l2 = len(seq1), len(seq2) 
    distance = abs(l1 - l2) 

    for i in range(min(l1, l2)): 
        if seq1[i] != seq2[i]: 
            distance += 1 

    print(distance) 
```

由于我会多次使用长度，所以将它们存入变量中。


 
基础距离是两个长度之间的差值。

![3](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO4-3)

使用较短的长度来找到共同的下标。

![4](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO4-4)

检查每个位置上的字母。

![5](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO4-5)

将距离加 1。

![6](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO4-6)

打印距离。

这个解决方案非常明确，列出了比较两个字符串所有字符所需的每一个步骤。接下来的解决方案将开始缩短许多步骤，所以请确保你完全理解我这里展示的内容。

#### 解决方案 2：创建单元测试

第一个解决方案让我感到有些不安，因为计算汉明距离的代码应该放在它自己的函数中，并配有测试。我将从想象函数的输入和输出开始：

```
def hamming(seq1: str, seq2: str) -> int: 
    """ Calculate Hamming distance """

    return 0 
```

![1](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO5-1)

该函数将接受两个字符串作为位置参数，并返回一个整数。

![2](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO5-2)

开始时，函数将始终返回 0。

### 注意

我想强调这样一个事实：该函数*不会打印*答案，而是*将其作为结果返回*。如果你让这个函数 `print()` 距离，你将无法编写单元测试。你将不得不完全依赖集成测试来检查程序是否打印了正确的答案。尽可能鼓励你编写*纯*函数，它们*只*作用于参数，没有副作用。打印是一种副作用，虽然程序最终确实需要打印答案，但函数的工作*只*是在给定两个字符串时返回一个整数。

我已经展示了一些可以编码的测试用例：

```
def test_hamming() -> None:
    """ Test hamming """

    assert hamming('', '') == 0 
    assert hamming('AC', 'ACGT') == 2 
    assert hamming('GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT') == 7 
```

![1](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO6-1)

我始终认为，对于字符串输入，发送空字符串是一个好的实践。

![2](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO6-2)

差异仅由长度造成。

![3](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO6-3)

来自文档的示例。

我知道这可能看起来有点极端，因为这个函数本质上就是整个程序。我知道我几乎是在复制集成测试，但我用这个例子来指出编写程序的最佳实践。`hamming()` 函数是一个很好的代码单元，它确实应该放在一个有测试的函数中。在一个更大的程序中，这可能是数十到数百个其他函数中的一个，每个函数都应该被*封装*、*文档化*和*测试*。

遵循测试驱动原则，对程序运行 `pytest` 以确保测试失败：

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

现在从 `main()` 复制代码来修复该函数：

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
========================== test session starts ==========================
...

hamm.py::test_hamming PASSED                                      [100%]

=========================== 1 passed in 0.02s ===========================
```

你可以像这样将其整合到你的 `main()` 函数中：

```
def main():
    args = get_args()
    lines = args.file.read().splitlines()

    if len(lines) != 2:
        sys.exit(f'Input file "{args.file.name}" must have two lines.')

    seq1, seq2 = lines 
    print(hamming(seq1, seq2)) 
```

![1](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO7-1)

解包两个序列。

![2](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO7-2)

打印函数的返回值。

这将程序的复杂性隐藏到一个命名良好、有文档记录、经过测试的单元中，缩短了程序的主体，提高了可读性。TDD 万岁。

#### 解决方案 3：使用 zip 函数

以下解决方案使用 `zip()` 函数来组合两个序列中的元素。结果是一个包含元组的列表，每个元组包含每个位置的字符（见图 6-3）。注意 `zip()` 是另一个惰性函数，所以我将使用 `list()` 在 REPL 中强制求值：

```
>>> list(zip('ABC', '123'))
[('A', '1'), ('B', '2'), ('C', '3')]
```

![fig 6.3 zip abc 123](img/fig_6.3_zip_abc_123.png)

###### 图 6-3. 元组由共同位置上的字符组成。

如果我使用 *AC* 和 *ACGT* 序列，你会注意到 `zip()` 在较短的序列处停止，如图 6-4 所示：

```
>>> list(zip('AC', 'ACGT'))
[('A', 'A'), ('C', 'C')]
```

![fig 6.4 zip](img/fig_6.4_zip.png)

###### 图 6-4. zip 函数将在最短序列处停止。

我可以使用 `for` 循环来遍历每一对。到目前为止，在我的 `for` 循环中，我使用单个变量来表示列表中的每个元素，像这样：

```
>>> for tup in zip('AC', 'ACGT'):
...     print(tup)
...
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

`zip()` 函数省去了第一个实现中的几行代码：

```
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    distance = abs(len(seq1) - len(seq2)) 

    for char1, char2 in zip(seq1, seq2): 
        if char1 != char2: 
            distance += 1 

    return distance
```

![1](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO8-1)

从长度的绝对差值开始。

![2](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO8-2)

使用 `zip()` 将两个字符串的字符配对。

![3](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO8-3)

检查两个字符是否不相等。

![4](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO8-4)

将距离加 1。

#### 解决方案 4：使用 zip_longest 函数

下一个解决方案从 `itertools` 模块导入 `zip_longest()` 函数。如图  Reader 所示，这个版本的函数会在序列耗尽时插入一个 `None` 值：


 
 ```
>>> from itertools import zip_longest
>>> list(zip_longest('AC', 'ACGT'))
[('A', 'A'), ('C', 'C'), (None, 'G'), (None, 'T')]
```

![fig 6.5 zip longest](img/fig_6.5_zip_longest.png)

###### 图 6-5. `zip_longest` 函数会在最长的序列处停止。

我不再需要先减去序列的长度。相反，我将距离变量初始化为 0，然后使用 `zip()` 创建要比较的碱基元组：

```
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    distance = 0 
    for char1, char2 in zip_longest(seq1, seq2): 
        if char1 != char2: 
            distance += 1 

    return distance
```

![1](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO9-1)

将距离初始化为 0。

![2](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO9-2)

对齐到最长的序列。

![3](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO9-3)

比较字符。

![4](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO9-4)

递增计数器。

#### 解决方案 5：使用列表推导式

到目前为止，所有解决方案都使用了 `for` 循环。我希望你开始预料到，接下来我将向你展示如何将其转换为列表推导式。当目标是创建一个新列表或将一列值缩减为某个答案时，使用列表推导式通常更短且更可取。

第一个版本将使用 if 表达式，如果两个字符相同则返回 1，不同则返回 0：

```
>>> seq1, seq2, = math = 'GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT'
>>> [1 if c1 != c2 else 0 for c1, c2 in zip_longest(seq1, seq2)]
[1, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 0, 0, 1, 1, 0]
```

那么，汉明距离就是这些值的 `sum()`：

```
>>> sum([1 if c1 != c2 else 0 for c1, c2 in zip_longest(seq1, seq2)])
7
```

表达这一思想的另一种方式是只生成 1，通过使用守卫条件：

```
>>> [1 for c1, c2 in zip_longest(seq1, seq2) if c1 != c2]
[1, 1, 1, 1, 1, 1, 


 
 ```
>>> 'AC' + 'GT'
'ACGT'
>>> operator.concat('AC', 'GT')
'ACGT'
```

关键在于，我已经有一个现有的函数，它接受两个参数并返回它们是否相等，我可以使用`starmap()`来正确地将元组展开为所需的参数：

```
>>> seq1, seq2 = 'AC', 'ACGT'
>>> list(starmap(operator.ne, zip_longest(seq1, seq2)))
[False, False, True, True]
```

和之前一样，汉明距离是未匹配对数的`sum()`：

```
>>> seq1, seq2, = 'GAGCCTACTAACGGGAT', 'CATCGTAATGACGGCCT'
>>> sum(starmap(operator.ne, zip_longest(seq1, seq2)))
7
```

来看看实际应用：

```
def hamming(seq1: str, seq2: str) -> int:
    """ Calculate Hamming distance """

    return sum(starmap(operator.ne, zip_longest(seq1, seq2))) 
```

![1](img/#ch06.xhtml_co_finding_the_hamming_distance__counting_point_mutations_CO11-1)

将序列进行 zip 操作，将元组转换为布尔比较，然后求和。

注意，这个最终解决方案完全依赖于四个我没有编写的函数。最好的代码是你不用写的代码（也不用测试或文档化）。

### 深入探索

*   在不查看`zip_longest()`源代码的情况下，编写你自己的版本。务必从测试开始，然后编写满足测试的函数。

*   扩展你的程序以处理两个以上的输入序列。首先创建一个新的输入文件并添加一个序列。让你的程序打印每对序列之间的汉明距离。这意味着程序将打印 *n* 选 *k* 个数，即 *n*! / *k*!(*n* - *k*)!。对于三个序列，你的程序将打印 3!/(2!(3-2)!) = 6/2 = 3 个距离对。

*   尝试编写一个序列比对算法，以显示例如序列 *AAACCCGGGTTT* 和 *AACCCGGGTTTA* 之间只有一个差异。

### 回顾

为了找到汉明距离，我们深入探索了一个相当深的"兔子洞"，但这突出了关于 Python 函数的许多有趣知识点：

*   内置的`zip()`函数将两个或多个列表组合成一个元组列表，将相同位置的元素分组。它在最短的序列处停止，因此如果你想处理最长的序列，请使用`itertools.zip_longest()`函数。

*   带有守卫条件的列表推导式只会生成那些使守卫条件返回真值的元素。这个守卫谓词的作用与`filter()`函数中的`lambda`相同。

*   `map()`和`filter()`都将函数应用于某个可迭代值。`map()`将返回由函数转换后的新序列，而`filter()`只返回那些应用函数后返回真值的元素。

*   用于`map()`和`filter()`的函数可以是由`lambda`创建的匿名函数，也可以是现有的函数。

*   `operator`模块包含许多像`ne()`（不等于）这样的函数，可以与`map()`和`filter()`一起使用。

*   `functools.starmap()`函数的工作方式与`map()`类似，但会将函数的传入值展开（splat）为值列表。

## 第 7 章 将 RNA 翻译成蛋白质：更多的函数式编程

根据分子生物学的中心法则，*DNA 制造 RNA，RNA 制造蛋白质*。你已经处理了 DNA 到 RNA 的转录，现在是时候将 RNA 翻译成蛋白质序列了。如[Rosalind 页面](http://rosalind.info/problems/prot/)所述，我需要编写一个接受 RNA 字符串并产生氨基酸序列的程序。我将展示使用列表、`for`循环、列表推导式、字典和高阶函数的几种解决方案，但我承认最后我会用一个 Biopython 函数。不过，这仍然会充满乐趣。

我主要将专注于如何编写、测试和组合小函数来创建解决方案。你将学到：

*   如何使用字符串切片从序列中提取密码子/k-mer

*   如何使用字典作为查找表

*   如何将`for`循环转换为列表推导式和`map()`表达式

*   如何使用`takewhile()`和`partial()`函数

*   如何使用`Bio.Seq`模块将 RNA 翻译成蛋白质

#### 开始

你需要在 *07_prot* 目录中进行此练习。我建议你首先将第一个解决方案复制到 `prot.py`，然后请求查看用法：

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

该程序需要 *RNA* 作为单个位置参数。我将使用 Rosalind 页面上的示例字符串：

```
$ ./prot.py AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA
MAMAPRTEINSTRING
```

我建议你运行 `make test` 以确保程序正常工作。当你对程序的工作方式有了较好的理解后，从头开始：

```
$ new.py -fp 'Translate RNA to proteins' prot.py
Done, see new script "prot.py".
```

修改你的参数，直到程序产生正确的用法，然后修改你的 `main()` 以打印传入的 RNA 字符串：

```
def main() -> None:
    args = get_args()
    print(args.rna)
```

验证它是否工作：

```
$ ./prot.py AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA
AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA
```

运行 `pytest` 看看你表现如何。像往常一样，前两个测试应该没问题，你应该在第三个测试中失败，那里的输出应该是蛋白质翻译。如果你认为自己能解决这个问题，那就继续你自己的解决方案。挣扎是完全没问题的。不用着急，如果需要可以花几天时间。确保在专注编码时间之外，也加入小睡和散步（发散思维时间）。如果你需要帮助，请继续阅读。

#### K-mer 和密码子

到目前为止，你已经看到了很多如何遍历字符串字符的例子，比如 DNA 的碱基。在这里，我需要将 RNA 的碱基每三个分组，以读取与表 7-1 所示翻译匹配的密码子：

表 7-1. RNA 密码子表描述了 RNA 的 3-mer 如何编码 22 种氨基酸。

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
| UUU F | UAA Stop | UAG Stop | UGA Stop |  |

给定某个 RNA 字符串：

```
>>> rna = 'AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA'
```

我想读取前 3 个碱基 *AUG*。如图 7-1 所示，我可以使用字符串切片手动抓取从索引 0 到 3 的字符（记住上限是不包含的）：

```
>>> rna[0:3]
'AUG'
```

![fig 7.1 codons](img/fig_7.1_codons.png)

###### 图 7-1. 使用字符串切片从 RNA 中提取密码子。

下一个密码子可以通过将起始和结束位置都加上 3 来找到：

```
>>> rna[3:6]
'GCC'
```

你能看出一个模式正在形成吗？对于第一个数字，我需要从 0 开始并加上 3。对于第二个数字，我需要给第一个数字加上 3（见图 7-2）。

![fig 7.2 range](img/fig_7.2_range.png)

###### 图 7-2. 每个切片是密码子起始位置的函数，可以使用 `range()` 函数找到。

我可以使用 `range()` 函数处理第一部分，它可以接受 1、2 或 3 个参数。只给一个参数时，它将产生从 0 到（但不包括）给定值的所有数字。注意这是一个惰性函数，我将用 `list()` 强制求值：

```
>>> list(range(10))
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

给定两个参数时，`range()` 将假设第一个是起始值，第二个是终止值：


 
 ```
>>> list(range(5, 10))
[5, 6, 7, 8, 9]
```

第三个参数会被解释为步长。在本例中，我想从 0 开始计数，一直到 RNA 的长度，步长为 3。这些是密码子的起始位置：

```
>>> list(range(0, len(rna), 3))
[0, 3, 6, 9, 12, 15, 18, 21, 24, 27, 30, 33, 36, 39, 42, 45, 48]
```

我可以使用列表推导式来生成起始和终止值作为元组。终止位置比起始位置大 3。我只展示前 5 个：

```
>>> [(n, n + 3) for n in range(0, len(rna), 3)][:5]
[(0, 3), (3, 6), (6, 9), (9, 12), (12, 15)]
```

我可以使用这些值来对 RNA 进行切片：

```
>>> [rna[n:n + 3] for n in range(0, len(rna), 3)][:5]
['AUG', 'GCC', 'AUG', 'GCG', 'CCC']
```

密码子是 RNA 的子序列，它们与 k-mer 类似。k 是大小，这里是 3，mer 是共享的意思，如同单词 polymer（聚合物）中的 mer。通常按大小来称呼 k-mer，因此这里我可以称它们为 3-mer。K-mer 之间重叠一个字符，所以窗口向右移动一个碱基。图 7-3 展示了输入 RNA 前 9 个碱基中找到的前 7 个 k-mer。

![fig 7.3 kmers](img/fig_7.3_kmers.png)

###### 图 7-3. RNA 序列前 9 个碱基中的所有 3-mer。

任何序列 s 中 k-mer 的数量 n 为：

n = len(s) - k + 1

该 RNA 序列的长度为 51，因此它包含 49 个 3-mer：

n = 51 - 3 + 1 = 49

密码子不重叠，因此移动 3 个位置（见图 7-4），得到 17 个密码子：

```
>>> len([rna[n:n + 3] for n in range(0, len(rna), 3)])
17
```

![fig 7.4 codons2](img/fig_7.4_codons2.png)

###### 图 7-4. 密码子是不重叠的 k-mer。

#### 翻译密码子

现在你已经知道如何从 RNA 中提取密码子，让我们考虑如何将密码子翻译成蛋白质。Rosalind 页面提供了以下翻译表：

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

字典是一种自然的数据结构，用于查找像 `AUG` 这样的字符串，以发现它翻译为蛋白质 `M`。我将把这个数据整合到你的程序中的任务留给你。顺便说一下，我在字典中将 `Stop` 改为 `*`，以表示终止密码子。我将我的字典命名为 `codon_to_aa`，我可以这样使用它：

```
>>> rna = 'AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA'
>>> aa = []
>>> for codon in [rna[n:n + 3] for n in range(0, len(rna), 3)]:
...     aa.append(codon_to_aa[codon])
...
>>> aa
['M', 'A', 'M', 'A', 'P', 'R', 'T', 'E', 'I', 'N', 'S', 'T', 'R', 'I',
 'N', 'G', '*']
```

`*` 密码子表示翻译应该结束的位置，不应包含在输出中。你的算法应该考虑到终止密码子可能出现在 RNA 字符串结束之前，并相应地停止。这些提示应该足以让你创建一个能通过测试的解决方案。务必运行 `pytest` 和 `make test`，以确保你的程序在逻辑和风格上都是正确的。

### 解决方案

在本节中，我将展示五种将 RNA 翻译成蛋白质的变体，从完全手动的解决方案（我用字典编码 RNA 密码子表）到使用 Biopython 中函数的单行代码。

#### 解决方案 1：使用 for 循环

这是我的第一个完整解决方案，它使用 `for` 循环遍历密码子，通过字典进行翻译：

```
#!/usr/bin/env python3
""" Translate RNA to proteins """

import argparse
from typing import NamedTuple

class Args(NamedTuple):
    """ Command-line arguments """
    rna: str

# --------------------------------------------------
def get_args() -> Args:
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Translate RNA to proteins',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('rna', type=str, metavar='RNA', help='RNA sequence')

    args = parser.parse_args()

    return Args(args.rna)

# --------------------------------------------------
def main() -> None:
    """Make a jazz noise here"""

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

    # Method 1: for loop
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

![1](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-1)

复制输入的 RNA，强制转换为大写。

![2](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-2)

使用字典创建密码子/氨基酸查找表。

![3](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-3)

建立查找 k-mer 的 k 值大小。

![4](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-4)

将蛋白质序列初始化为空字符串。

![5](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-5)

遍历 RNA 的密码子。

![6](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-6)

查找该密码子对应的氨基酸。

![7](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-7)

检查是否为终止密码子。

![8](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-8)

跳出 `for` 循环。

![9](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-9)

将氨基酸追加到蛋白质序列。

![10](img/#ch07.xhtml_co_translating_rna_into_protein__more_functional_programming_CO1-10)

打印蛋白质序列。

#### 解决方案 2：添加单元测试

第一个解决方案工作得相当好，而且对于这样一个短程序来说，组织结构也不错。问题是短程序通常会变成大程序。函数往往会变得越来越长，因此我想展示如何将 `main()` 中的代码拆分成几个更小的函数并添加测试。一般来说，我希望一个函数最多不超过 50 行。至于函数可以短到什么程度，我并不反对单行代码。


 
我的第一直觉是将寻找密码子的代码提取出来，并将其封装成一个带有单元测试的函数。我可以先定义一个函数的占位符，通过类型签名来帮助我思考该函数接受什么参数以及返回什么结果：

```
def codons(seq: str, k: int) -> List[str]: 
    """ Extract k-sized codons from a sequence """

    return [] 
```

该函数接受一个序列字符串和一个`k`整数值，并返回一个字符串列表。

目前，先返回一个空列表。

接下来，我定义一个`test_codons()`函数来设想它的工作方式。每当函数参数中有字符串时，我会尝试传入空字符串。每当函数参数中有整数时，我会尝试传入`0`。然后我尝试其他可能的值，并设想函数应该做什么：

```
def test_codons() -> None:
    """ Test codons """

    assert codons('', 0) == []
    assert codons('', 1) == []
    assert codons('A', 1) == ['A']
    assert codons('A', 2) == ['A']
    assert codons('ABC', 3) == ['ABC']
    assert codons('ABCDE', 3) == ['ABC', 'DE']
    assert codons('ABCDEF', 3) == ['ABC', 'DEF']
```

现在要编写能满足这些测试的函数。如果我将`main()`中的相关代码移到`codons()`函数中，会得到如下代码：

```
def codons(seq: str, k: int) -> List[str]:
    """ Extract k-sized codons from a sequence """

    ret = []
    for codon in [seq[i:i + k] for i in range(0, len(seq), k)]:
        ret.append(codon)

    return ret
```

当我尝试对这个程序运行`pytest`时，得到以下错误：

```
 def codons(seq: str, k: int) -> List[str]:
        """ Extract k-sized codons from a sequence """

        ret = []
>       for codon in [seq[i:i + k] for i in range(0, len(seq), k)]: 
E       ValueError: range() arg 3 must not be zero 

solution2_unit.py:119: ValueError
```

当`k`为`0`时，`range()`函数会抛出异常。

在错误信息中，`arg 3`指的是`k`。

我的函数在使用空字符串和`0`作为值的第一个测试中就失败了。问题在于`range()`函数在`k`为`0`时无法正常工作（`arg 3 must not be zero`）。虽然可以在函数签名中使用"`k: int`"来表示该值应该是整数，但要说明它必须是*正*整数就不那么容易了。如何修复这个问题呢？我可以在函数内部使用一个`assert`语句：

```
def codons(seq: str, k: int) -> List[str]:
    """ Extract k-sized codons from a sequence """

    assert k > 0 

    ret = []
    for codon in [seq[i:i + k] for i in range(0, len(seq), k)]:
        ret.append(codon)

    return ret
```

如果条件不满足，`assert`语句会抛出异常。

这个修复的问题在于，我现在引入了异常处理到程序中。如果你运行`pytest`，会发现测试仍然失败。我需要修改测试，以表明当`k`为`0`时，函数*应该抛出异常*。我还需要修改任何调用该函数的代码，以接受该函数可能抛出异常的可能性。

在我看来，异常会引入不必要的复杂性。如果在程序深处发现一个阻止进一步执行的运行时条件，我可能会选择抛出异常。但我更倾向于*不*捕获异常，而是让程序崩溃。

你可能会想"好吧，我只要确保从不传入非正值就行了"，但你不能依赖自己记住这一点。你本质上就像那个说"那就别那么做"的医生（第 5 章）。*相信自己不会犯错并不是解决方案。*更明智的做法是将如何处理意外或无效参数编码进去。我认为这里最简单的解决方案是，如果`k`不是正数，则返回空列表：

```
def codons(seq: str, k: int) -> List[str]:
    """ Extract k-sized codons from a sequence """

    if k < 1:
        return []

    ret = []
    for codon in [seq[i:i + k] for i in range(0, len(seq), k)]:
        ret.append(codon)

    return ret
```

由于`for`循环是用来构建返回列表的，从风格上来说，使用列表推导式会更好。我还可以使用 if 表达式来检查`k`的值，将代码压缩到一行：

```
def codons(seq: str, k: int) -> List[str]:
    """ Extract k-sized codons from a sequence """

    return [] if k < 1 else [seq[i:i + k] for i in range(0, len(seq), k)]
```

这是一个简洁的小函数，有文档说明和测试，将使其余代码更易读：

```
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
    for codon in codons(rna, 3): 
        aa = codon_to_aa.get(codon, '-')
        if aa == '*':
            break
        protein += aa

    print(protein)
```

寻找密码子的复杂性被隐藏在一个函数中。

此外，这个函数（及其测试）现在更容易整合到另一个程序中。最简单的情况是复制粘贴这些代码行，但更好的解决方案是共享该函数。让我用 REPL 来演示。如果你的`prot.py`程序中有`codons()`函数，那么导入该函数：

```
>>> hyphens = '-' * 10
```

现在你可以执行`codons()`函数：

```
>>> codons('AAACCCGGGTTT', 3)
['AAA', 'CCC', 'GGG', 'TTT']
```

或者你可以导入整个`prot`模块，然后这样调用函数：

```
>>> import prot
>>> prot.codons('AAACCCGGGTTT', 3)
['AAA', 'CCC', 'GGG', 'TTT']
```

Python*程序*也是可重用的*模块*代码。有时你执行一个源代码文件，它就成为一个程序，但在 Python 中，程序和模块之间并没有太大的区别。这就是所有程序末尾那对联语的含义：

```
if __name__ == '__main__': 
    main() 
```

当 Python 程序作为程序*执行*时，`__name__`的值是`__main__`。

调用`main()`函数来启动程序。


 
当一个 Python 模块被另一段代码`import`时，`__name__`就是该模块的名称，例如，在`prot.py`的情况下就是`prot`。如果你在程序末尾直接调用`main()`而不检查`__name__`，那么每当你的模块被导入时它都会被执行，这是不好的。

随着你编写的 Python 代码越来越多，你很可能会发现自己反复解决一些相同的问题。更好的做法是通过编写可在项目间共享的函数来分享通用解决方案，而不是复制粘贴代码片段。Python 使得将可复用函数放入模块并导入到其他程序中变得相当容易。

#### 方案 3：另一个函数和列表推导式

`codons()`函数简洁且有用，使`main()`函数更易于理解；然而，`main()`中剩余的代码都与蛋白质翻译有关。我想把它隐藏在一个`translate()`函数中，以下是我想要使用的测试：

```
def test_translate() -> None:
    """ Test translate """

    assert translate('') == '' 
    assert translate('AUG') == 'M' 
    assert translate('AUGCCGUAAUCU') == 'MP' 
    assert translate('AUGGCCAUGGCGCCCAGAACUGAGAU' 
                     'CAAUAGUACCCGUAUUAACGGGUGA') == 'MAMAPRTEINSTRING' 
```

我通常用空字符串来测试字符串参数。

测试单个氨基酸。

测试在序列结束前使用终止密码子。

注意相邻的字符串字面量会连接成一个字符串。这是在源代码中拆分长行的有用方法。

测试来自 Rosalind 的示例。

我将`main()`中的所有代码移到这里，将`for`循环改为列表推导式，并使用列表切片在终止密码子处截断蛋白质：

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
        'UGG': 'W', 'UGU': 'C', 'UUA': 'L', 'UUC': 'F', 'UUG':', 'L',
        'UUU': 'F', 'UAA': '*', 'UAG': '*', 'UGA': '*',
    }

    aa = [codon_to_aa.get(codon, '-') for codon in codons(rna, 3)] 
    if '*' in aa: 
        aa = aa[:aa.index('*')] 

    return ''.join(aa) 
```

使用列表推导式将密码子列表转换为氨基酸列表。

查看终止密码子（`*`）是否存在于氨基酸列表中。

使用列表切片覆盖终止密码子索引之前的氨基酸。

用空字符串连接氨基酸并返回新的蛋白质序列。

为了理解这一点，考虑以下 RNA 序列：

```
>>> rna = 'AUGCCGUAAUCU'
```

我可以使用`codons()`函数来获取密码子：

```
>>> from solution3_list_comp_slice import codons, translate
>>> codons(rna, 3)
['AUG', 'CCG', 'UAA', 'UCU']
```

并使用列表推导式将它们转换为氨基酸：

```
>>> codon_to_aa = {
...     'AAA': 'K', 'AAC': 'N', 'AAG': 'K', 'AAU': 'N', 'ACA': 'T',
...     'ACC': 'T', 'ACG': 'T', 'ACU': 'T', 'AGA': 'R', 'AGC': 'S',
...     'AGG': 'R', 'AGU': 'S', 'AUA': 'I', 'AUC': 'I', 'AUG': 'M',
...     'AUU': 'I', 'CAA': 'Q', 'CAC': 'H', 'CAG': 'Q', 'CAU': 'H',
...     'CCA': 'P', 'CCC': 'P', 'CCG': 'P', 'CCU': 'P', 'CGA': 'R',
...     'CGC': 'R', 'CGG': 'R', 'CGU': 'R', 'CUA': 'L', 'CUC': 'L',
...     'CUG': 'L', 'CUU': 'L', 'GAA': 'E', 'AAC': 'D', 'GAG': 'E',
...     'GAU': 'D', 'GCA': 'A', 'GCC': 'A', 'GCG': 'A', 'GCU': 'A',
...     'GGA': 'G', 'GGC': 'G', 'GGG': 'G', 'GGU': 'G', 'GUA': 'V',
...     'GUC': 'V', 'GUG': 'V', 'GUU': 'V', 'UAC': 'Y', 'UAU': 'Y',
...     'UCA': 'S', 'UCC': 'S', 'UCG': 'S', 'UCU': 'S', 'UGC': 'C',
...     'UGG': 'W', 'UGU': 'C', 'UUA': 'L', 'UUC': 'F', 'UUG': 'L',
...     'UUU': 'F', 'UAA': '*', 'UAG': '*', 'UGA': '*',
... }
>>> aa = [codon_to_aa.get(c, '-') for c in codons(rna, 3)]
>>> aa
['M', 'P', '*', 'S']
```

我可以看到存在终止密码子：

```
>>> '*' in aa
True
```

因此序列需要在索引 spelled 2 处截断：

```
>>> aa.index('*')
2
```

我可以使用列表切片选择到终止密码子位置为止。如果没有提供*起始*位置，Python 会假设为 0 或列表（或字符串）的开头：

```
>>> aa = aa[:aa.index('*')]
>>> aa
['M', 'P']
```

最后，这个列表需要用空字符串连接：

```
>>> ''.join(aa)
'MP'
```

`main()`函数整合了新功能，使程序非常易读：

```
def main() -> None:
    args = get_args()
    print(translate(args.rna.upper()))
```

这是单元测试几乎与集成测试重复的另一个例子。后者仍然很重要，因为它确保程序能工作、生成文档、处理参数等等。尽管这个方案可能看起来过度设计，但我想让你专注于如何将程序分解成更小的`functions`，以便你能理解、测试、组合和共享它们。

#### 方案 4：使用 map、partial 和 takewhile 函数的函数式编程

对于下一个方案，我想重点介绍如何使用三个高阶函数`map()`、`partial()`和`takewhile()`来重写部分逻辑。图 7-5 展示了如何将列表推导式重写为`map()`。

我可以使用`map()`来获取氨基酸序列：

```
>>> aa = list(map(lambda codon: codon_to_aa.get(codon, '-'), codons(rna, 3)))
>>> aa
['M', 'P', '*', 'S']
```

查找终止密码子和切片列表的代码可以使用`itertools.takewhile()`函数重写：

```
>>> from itertools import takewhile
```

顾名思义，这个函数会在满足谓词条件时从序列中*获取*元素。一旦谓词条件不满足，函数就停止接受值。这里的条件是残基不是`*`（终止）：

```
>>> list(takewhile(lambda residue: residue != '*', aa))
['M', 'P']
```

如果你喜欢使用这类高阶函数，你可以通过使用我在第 4 章展示的`functools.partial()`函数更进一步。同样，我想部分应用`operator.ne()`（不等于）函数：

```
>>> from functools import partial
>>> import operator
>>> not_stop = partial(operator.ne, '*')
```

记住，`not_stop()`是一个还需要一个字符串值才能返回结果的函数：


 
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

以下是我如何运用这些思路来编写 `translate()` 函数：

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

#### 方案 5：使用 Bio.Seq

如前所述，最后一个方案使用 Biopython。在第 3 章中，我使用了 `Bio.Seq.reverse_complement()` 函数，这里我可以使用 `Bio.Seq.translate()`。首先，导入 `Bio.Seq` 类：

```
>>> from Bio import Seq
```

然后调用翻译函数：

```
>>> rna = 'AUGGCCAUGGCGCCCAGAACUGAGAUCAAUAGUACCCGUAUUAACGGGUGA'
>>> Seq.translate(rna)
'MAMAPRTEINSTRING*'
```

与我的字典一样，终止密码子用 `*` 表示。注意，该函数默认不会在终止密码子处停止翻译：

```
>>> Seq.translate('AUGCCGUAAUCU')
'MP*S'
```

如果你在 REPL 中阅读 `help(Seq.translate)`，你会发现 `to_stop` 选项可以解决这个问题：

```
>>> Seq.translate('AUGCCGUAAUCU', to_stop=True)
'MP'
```

以下是我将所有内容整合在一起的方式：

```
def main() -> None:
    args = get_args()
    print(Seq.translate(args.rna, to_stop=True))
```

这是我推荐的方案，再次强调，这是因为它依赖于广泛使用的 Biopython 模块。虽然手动编写解决方案既有趣又有启发性，但使用由专门开发团队编写和测试过的代码是更好的实践。

### 深入探索

* 添加一个 `--frame-shift` 参数，默认值为 0，允许值为 0-2（含）。使用移码从 RNA 的替代位置开始读取。

### 回顾

本章的重点实际上是如何编写、测试和组合*函数*来单独解决手头的问题。我编写了函数来在序列中查找密码子并翻译 RNA。然后我展示了如何使用高阶函数来组合各种函数，最后，我使用了一个现成的函数来编写整个程序的主体。

* K-mer 是序列中所有长度为 *k* 的子序列。

* 密码子是不重叠的 3-mer。

* 字典作为查找表很有用，例如将密码子翻译为氨基酸。

* `for` 循环、列表推导式和 `map()` 都是将一种序列转换为另一种序列的方法。

* `takewhile()` 函数类似于 `filter()` 函数，都基于谓词或对值的测试来接受序列中的值。

* `partial()` 函数允许部分应用函数的参数。

* `Bio.Seq.translate()` 函数将 RNA 序列翻译为蛋白质序列。

# 第 8 章. 在 DNA 中寻找基序：探索序列相似性

在[这个 Rosalind 挑战](http://rosalind.info/problems/subs/)中，我将搜索一个序列可能出现在另一个序列中的任何位置。共享的子序列可能代表保守元件，如标记、基因或调控序列。两个生物体之间的保守序列可能暗示某种遗传或趋同性状。我将探索如何使用 Python 中的 `str`（字符串）类来编写解决方案，并将字符串与列表进行比较。然后我将探索如何使用高阶函数来表达这些思想，并继续我在第 7 章中开始的关于 k-mer 的讨论。最后，我将展示如何使用正则表达式来查找模式，并指出查找重叠匹配时的问题。

在本章中，我将演示：

* 如何使用 `str.find()`、`str.index()` 和字符串切片

* 如何使用集合来创建元素的唯一集合

* 如何组合高阶函数

* 如何使用 k-mer 查找子序列

* 如何使用正则表达式查找可能重叠的序列

#### 入门

本章的代码和测试位于 `08_subs` 中。我建议你从将第一个解决方案复制到程序 `subs.py` 并请求帮助开始：

```
$ cd 08_subs/
$ cp solution1_str_find.py subs.py
$ ./subs.py -h
usage: subs.py [-h] seq subseq

Find subsequences

positional arguments:
  seq         Sequence
  subseq      Sub-sequence

optional arguments:
  -h, --help  show this help message and exit
```

该程序应报告子序列在序列中可以找到的起始位置。如图 8-1 所示，子序列 *ATAT* 可以在序列 *GATATATGCATATACTT* 的位置 2、4 和 10 处找到：

```
$ ./subs.py GATATATGCATATACTT ATAT
2 4 10
```

![fig 8.1 subs](img/fig_8.1_subs.png)

###### 图 8-1. 子序列 *ATAT* 可以在位置 2、4 和 10 处找到。

运行测试以查看你是否理解所有预期内容，然后从头开始编写你的程序：

```
$ new.py -fp 'Find subsequences' subs.py
Done, see new script "subs.py".
```

修改参数，使你的程序打印正确的用法，然后更改你的 `main()` 以打印序列和子序列：

```
def main() -> None:
    args = get_args()
    print(f'sequence = {args.seq}')
    print(f'subsequence = {args.subseq}')
```

使用预期输入运行程序，并验证它是否正确打印参数：

```
$ ./subs.py GATATATGCATATACTT ATAT
sequence = GATATATGCATATACTT
subsequence = ATAT
```

现在你已经有了一个应该能通过前两个测试的程序。如果你认为自己可以独立完成，请继续；否则，我将向你展示一种查找一个字符串在另一个字符串中位置的方法。

#### 查找子序列

我将从定义以下序列和子序列开始：

```
>>> seq = 'GATATATGCATATACTT'
>>> subseq = 'ATAT'
```

我可以使用 `in` 来查找一个序列是否是另一个序列的子集。这也适用于列表或集合中的成员关系，或字典中的键：

```
>>> subseq in seq
True
```

这是有用的信息，但它没有告诉我字符串可以在*哪里*找到。幸运的是有 `str.find()` 函数，它表明 `subseq` 可以从索引 1 处开始找到（实际上是第 2 个字符）：

```
>>> seq.find(subseq)
1
```

我从 Rosalind 描述中知道答案应该是 2、4 和 10。我刚刚找到了 2，那么如何找到下一个呢？我不能再次调用相同的函数，因为我会得到相同的答案。我需要进一步查看序列。也许 `help(str.find)` 能派上用场？

```
>>> help(str.find)
find(...)
    S.find(sub[, start[, end]]) -> int

    Return the lowest index in S where substring sub is found,
    such that sub is contained within S[start:end].  Optional
    arguments start and end are interpreted as in slice notation.

    Return -1 on failure.
```

看来我可以指定一个 *start* 位置。我将使用比第一个子序列找到的位置大 1 的值（即 1，所以从 2 开始）

```
>>> seq.find(subseq, 2)
3
```

很好。这就是下一个答案——好吧，4 是下一个答案，但你明白我的意思。我再试一次，这次从 4 开始：

```
>>> seq.find(subseq, 4)
9
```


 
这完全出乎我的意料。如果我尝试使用 10 作为起始位置会怎样？正如文档所示，这将返回 `-1` 以表示无法找到该子序列：

```
>>> seq.find(subseq, 10)
-1
```

你能想到一种方法来遍历序列，记住子序列最后一次被发现的位置，直到无法找到为止吗？

另一个选择是使用 `str.index()`，但前提是该子序列存在：

```
>>> if subseq in seq:
...     seq.index(subseq)
...
1
```

要找到下一个出现的位置，你可以使用最后已知位置对序列进行切片。你需要将这个位置加到起始位置上，但你本质上执行的是相同的操作，即进一步深入序列以查找子序列是否存在以及在哪里：

```
>>> if subseq in seq[2:]:
...     seq.index(subseq[2:])
...
1
```

如果你阅读 `help(str.index)`，你会发现，与 `str.find()` 类似，该函数接受第二个可选的 `start` 参数作为开始查找的索引位置：

```
>>> if subseq in seq[2:]:
...     seq.index(subseq, 2)
...
3
```

另一种方法是使用 k-mer。如果子序列存在于序列中，那么根据定义，它就是一个 k-mer，其中 `k` 是子序列的长度。尝试从序列中提取所有 k-mer，并将它们与子序列进行比较。

最后，由于我在寻找文本模式，我可以使用正则表达式。在第 5 章中，我展示了 `re.findall()` 函数来查找 DNA 中所有的 G 和 C。我可以用类似的方法来查找序列中的所有子序列：

```
>>> import re
>>> re.findall(subseq, seq)
['ATAT', 'ATAT']
```

这似乎有几个问题。一是，它只返回了两个子序列，但我知道有三个。另一个问题是，这没有提供关于匹配位置的信息。别担心，`re.finditer()` 函数解决了第二个问题：

```
>>> list(re.finditer(subseq, seq))
[<re.Match object; span=(1, 5), match='ATAT'>,
 <re.Match object; span=(9, 13), match='ATAT'>]
```

现在很明显，它找到了第一个和最后一个子序列。为什么它找不到第二个实例呢？事实证明，正则表达式不能很好地处理重叠模式，但搜索模式的一些补充可以解决这个问题。我将把它留给你，并通过互联网搜索来寻找解决方案。

我提出了四种不同的方法来解决这个问题。看看你是否能用每种方法写出解决方案。重点是探索 Python 的各个角落，储存那些可能在未来的程序中起决定性作用的美味技巧和窍门。你花几个小时或几天来解决这个问题都是可以的。坚持下去，直到你有能通过 `pytest` 和 `make test` 的解决方案。

### 解决方案

所有解决方案都将共享相同的开头，因此我在这里展示：

```
#!/usr/bin/env python3
""" Find subsequences """

import argparse
from typing import NamedTuple

class Args(NamedTuple):
    """ Command-line arguments """
    seq: str
    subseq: str

# --------------------------------------------------
def get_args() -> Args:
    """ Get command-line arguments """

    parser = argparse.ArgumentParser(
        description='Find subsequences',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('seq', metavar='seq', help='Sequence')

    parser.add_argument('subseq', metavar='subseq', help='Sub-sequence')

    args = parser.parse_args()

    return Args(args.seq, args.subseq)
```

`Args` 将有两个字段，分别对应 `seq` 和 `subseq`。

该函数返回一个 `Args` 对象。

使用 `Args` 打包并返回参数。

#### 解决方案 1：使用 str.find 方法

这是我的第一个使用 `str.find()` 方法的解决方案：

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

将 `last` 位置初始化为 `0`，即序列的起始位置。

初始化一个列表来保存找到子序列的所有位置。

使用 `while` 创建一个无限循环。

使用 `str.find()` 从最后已知位置开始查找子序列。

检查返回值是否为 `-1`，这意味着未找到子序列。
跳出循环。

将比索引大 `1` 的值追加到找到位置的列表中。

用比找到的索引大 `1` 的值更新最后已知位置。

使用 `*` 打印找到的位置，以将列表展开为元素。该函数将使用空格分隔多个值。

这个解决方案的关键在于跟踪子序列被找到的 `last` 位置。我将其初始化为 `0`：

```
>>> last = 0
```

我用它与 `str.find()` 一起从最后已知位置开始查找子序列：

```
>>> seq = 'GATATATGCATATACTT'
>>> subseq = 'ATAT'
>>> pos = seq.find(subseq, last)
>>> pos
1
```

当函数返回值大于 `0` 时，我将最后位置更新为比找到的位置大 `1`，以便从下一个字符开始搜索：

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

最后，函数返回 `-1` 表示无法再继续找到该模式：

```
>>> last = pos + 1
>>> pos = seq.find(subseq, last)
>>> pos
-1
```

这个解决方案对于有 C 语言背景的人来说应该很容易理解。这是一种非常命令式的方法，包含大量用于更新算法状态的详细逻辑。状态是指我们程序中的数据如何随时间变化。例如，正确更新和使用最后已知位置是使这种方法奏效的关键。后面的方法使用的显式编码要少得多。

#### 解决方案 2：使用 str.index 方法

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

解包序列和子序列。




 
使用 `str.index()` 获取子序列的起始位置。`last` 变量通过将子序列索引加 1 来更新，以创建下一个起始位置。

![4](img/#ch08.xhtml_co_find_a_motif_in_dna__exploring_sequence_similarity_CO3-4)

将该位置追加到已找到位置的列表中。

![5](img/#ch08.xhtml_co_find_a_motif_in_dna__exploring_sequence_similarity_CO3-5)

使用 `map()` 将所有找到的整数位置强制转换为字符串，然后用空格连接它们并打印。

这里我再次依赖于跟踪上次找到子序列的位置。我从 0 或字符串的开头开始：

```
>>> last = 0
>>> if subseq in seq[last:]:
...     last = seq.index(subseq, last) + 1
...
>>> last
2
```

第一个解决方案中的 `while True` 循环是启动无限循环的常见方式。这里，`while` 循环仅在子序列被找到于序列的切片中时才会执行，这意味着算法不需要决定何时跳出循环：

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

在这种情况下，找到的位置是一个整数值列表。在第一个解决方案中，我使用 `*found` 来展开列表，并依靠 `print()` 将值强制转换为字符串并用空格连接。相反，如果我尝试使用 `str.join()` 从 `found` 创建一个新字符串，就会遇到问题。`str.join()` 函数将多个字符串连接成单个字符串，因此当你给它非字符串值时会引发异常：

```
>>> ' '.join(found)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: sequence item 0: expected str instance, int found
```

我可以使用列表推导式，利用 `str()` 函数将每个数字 `n` 转换为字符串：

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

#### 解决方案 3：纯函数式方法

接下来的解决方案结合了许多前述思想，采用纯函数式方法。首先，考虑前两个解决方案中用于将非负值追加到 found 列表的 `while` 循环。这听起来像是列表推导式可以做的事情吗？需要迭代的值范围包括从 0 到序列末尾减去子序列长度的所有位置：

```
>>> r = range(len(seq) - len(subseq))
>>> list(r)
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
```

列表推导式可以使用这些值与 `str.find()` 配合，从序列的这些位置开始搜索子序列：

```
>>> [seq.find(subseq, n) for n in r]
[1, 1, 3, 3, 9, 9, 9, 9, 9, 9

 
我还需要知道位置以及 k-mer。`enumerate()` 函数会返回序列中所有元素的索引和值。以下是前四个：

```
>>> kmers = list(enumerate([seq[i:i + k] for i in range(len(seq) - k + 1)]))
>>> kmers[:4]
[(0, 'GATA'), (1, 'ATAT'), (2, 'TATA'), (3, 'ATAT')]
```

我可以将其与 `filter()` 一起使用，但现在 `lambda` 接收的是一个包含索引和值的元组，因此我需要查看第二个字段（即索引 1 处的值）：

```
>>> list(filter(lambda t: t[1] == subseq, kmers))
[(1, 'ATAT'), (3, 'ATAT'), (9, 'ATAT')]
```

我只关心获取匹配 k-mer 的 `index`。我可以使用 `map()` 结合 if 表达式来重写这段代码，当匹配时返回索引位置，否则返回 `None`：

```
>>> list(map(lambda t: t[0] if t[1] == subseq else None, kmers))
[None, 1, None, 3, None, None, None, None, None, 9, None, None, None, None]
```

我发现使用元组难以理解，因此我将导入 `starmap` 函数，以便将元组解包为更有意义的名称。我还可以将索引 (`i`) 加 1：

```
>>> from itertools import starmap
>>> list(starmap(lambda i, kmer: i + 1 if kmer == subseq else None, kmers))
[None, 2, None, 4, None, None, None, None, None, 10, None, None, None, None]
]

这看起来可能是个奇怪的选择，直到我向你展示：如果 `filter()` 的 `lambda` 参数传入 `None`，它将使用每个值的真值性，从而排除 `None` 值。由于这行代码变得越来越长，我将传给 `map()` 的函数 `f` 拆分到单独一行：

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
    k = len(subseq) 
    kmers = [seq[i:i + k] for i in range(len(seq) - k + 1)] 
    found = [i + 1 for i, kmer in enumerate(kmers) if kmer == subseq] 
    print(*found) 
```

查找 k-mer 时，`k` 是子序列的长度。

使用列表推导式从序列中生成所有 k-mer。

遍历所有 k-mer 的索引和值，其中 k-mer 等于子序列。返回比索引位置大 1 的值。

打印找到的位置。

或者我可以使用纯函数式思想。注意 `mypy` 坚持要求为 `found` 变量添加类型注解：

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

生成 k-mer 的枚举列表。

选择等于子序列的那些 k-mer 的位置。

打印结果。

无论你偏好哪种解决方案，有趣的一点是 k-mer 在许多情况下都非常有用，例如部分序列比较。虽然像 BLAST 这样的比对工具在生物信息学中永远不会（很可能）被取代，但 k-mer 比较已被证明要快得多，而且极其准确。

#### 解决方案 5：使用正则表达式查找重叠模式

到目前为止，我一直在编写相当复杂的解决方案来查找字符串中的字符模式。这正是正则表达式的领域，因此手动编写解决方案实际上有些愚蠢。我在本章的介绍中展示了 `re.finditer()` 函数无法找到重叠匹配，因此只返回了 2 个命中，而我知道实际有 3 个：

```
>>> import re
>>> list(re.finditer(subseq, seq))
[<re.Match object; span=(1, 5), match='ATAT'>,
 <re.Match object; span=(9, 13), match='ATAT'>]
```

### 注意

我将向你展示解决方案相当简单，但我想强调的是，在为这一章进行研究之前，我并不知道这个解决方案。此外，我是通过搜索互联网并阅读多个答案才找到答案的。找到答案的关键在于知道使用什么搜索词——类似 `regex overlapping patterns` 的搜索就能找到几个有用的结果。这段题外话的要点是，没有人知道所有答案，你会不断搜索那些你甚至不知道存在的问题的解决方案。重要的不是你已知什么，而是你能学到什么。

问题原来在于正则表达式引擎在匹配时会 `消耗` 字符串。一旦引擎匹配了第一个 `ATAT`，它就从匹配的末尾开始搜索。解决方案是将搜索模式包装在 `look-ahead assertion`（前瞻断言）中，这样引擎就不会消耗匹配的字符串。注意这是 `positive`（正）前瞻，还有 `negative`（负）前瞻断言，以及正、负两种 look-behind assertion（后瞻断言）。

也就是说，如果子序列是 `ATAT`，那么我希望模式是 `?=(ATAT)`。现在的问题是正则表达式引擎不会 `保存` 匹配——我只是告诉它查找这个模式，但没有告诉它对找到的文本做什么。我需要进一步将断言用括号包裹起来，创建一个 `capture group`（捕获组）：

```
>>> list(re.finditer('(?=(ATAT))', 'GATATATGCATATACTT'))
[<re.Match object; span=(1, 1), match=''>,
 <re.Match object; span=(3, 3), match=''>,
 <re.Match object; span=(9, 9), match=''>]
```

我可以对这个迭代器使用列表推导式，对每个 `re.Match` 对象调用 `match.start()` 函数，加 1 来校正位置：

```
>>> [match.start() + 1 for match in re.finditer(f'(?=({subseq}))', seq)]
[2, 4, 10]
```

以下是我建议的最终解决方案，作为解决这个问题的最佳方式：

```
def main() -> None:
    args = get_args()
    seq, subseq = args.seq, args.subseq
    print(*[m.start() + 1 for m in re.finditer(f'(?=({subseq}))', seq)])
```

### 深入探索

扩展程序以在序列中查找子序列 `pattern`。例如，你可以搜索简单序列重复（又称 `SSRs` 或 `microsattelites`），如 `"GA(26)"` 表示 `"GA"` 重复 26 次，或 `"(GA)15GT(GA)2"` 表示 `"GA"` 重复 15 次，接着是 `GT`，然后是 `"GA"` 重复 2 次。

### 回顾

- `str.find()` 和 `str.index()` 方法可以确定子序列是否存在于给定字符串中。
- 集合可用于创建唯一的元素集合。
- K-mer 根据定义就是子序列，提取和比较起来相对快速。
- 正则表达式可以通过结合使用前瞻断言和捕获组来查找重叠序列。

# 第 9 章. 重叠图：使用共享 K-mer 进行序列组装


 
`图`（graph）是一种用于表示对象之间成对关系的结构。正如[Rosalind GRPH 挑战](http://rosalind.info/problems/grph/)中所述，目标是找到可以通过重叠区域连接的序列对，即从一个序列的末端到另一个序列的起始部分的重叠。其实际应用是将短 DNA 读段连接成更长的连续序列（`contigs`），甚至是完整的基因组。首先，我将只关注连接两个序列，但程序的第二版将使用图结构来连接任意数量的序列，以近似完整的组装。在此实现中，用于连接序列的重叠区域必须是精确匹配的。现实中的组装器必须允许重叠序列在大小和组成上存在变异。

你将学到：

* 如何使用 k-mer 创建重叠图
* 如何将运行时消息记录到文件
* 如何使用 `defaultdict()`
* 如何使用集合交集查找集合之间的共同元素
* 如何使用 `product()` 创建元素的所有组合
* 如何使用 `starfilter()` 函数
* 如何使用 Graphviz 建模和可视化图结构

#### 入门

本练习的代码和测试位于 `09_grph` 目录中。首先将其中一个解决方案复制到程序 `grph.py`，并请求查看用法：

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

位置参数是一个必需的 FASTA 格式序列文件。

`k` 选项控制重叠字符串的长度，默认为 3。

这是一个 `flag` 或布尔参数。当存在时，值为 `True`，否则为 `False`。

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

Rosalind 问题总是假设重叠窗口为三个碱基。我认为没有理由将此参数硬编码，因此我的版本包含一个 `k` 参数来指定重叠窗口的大小。例如，当 `k` 为默认值 3 时，有三对序列可以连接：

```
$ ./grph.py tests/inputs/1.fa
Rosalind_2391 Rosalind_2323
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

图 9-1 展示了这些序列如何通过三个共同碱基重叠：

![fig 9.1 overlap3](img/fig_9.1_overlap3.png)

###### 图 9-1. 三对序列在 3-mer 上连接形成重叠图。

如图 9-2 所示，当重叠窗口增加到四个碱基时，只有一对序列可以连接：

```
$ ./solution1.py -k 4 tests/inputs/1.fa
Rosalind_2391 Rosalind_2323
```

![fig 9.2 overlap4](img/fig_9.2_overlap4.png)

###### 图 9-2. 在 4-mer 上连接时，只有一对序列形成重叠图。

最后，`--debug` 选项是一个 `flag`，一个布尔参数，当参数存在时值为 `True`，否则为 `False`。当存在时，此选项指示程序将运行时日志消息打印到当前工作目录中名为 `.log` 的文件。这不是 Rosalind 挑战的要求，但我认为让你了解如何记录消息很重要。要查看它的实际效果，请使用此选项运行程序：

```
$ ./grph.py --debug tests/inputs/1.fa
Rosalind_2391 Rosalind_2323
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

现在应该有一个 `.log` 文件，内容如下，其含义将在后面变得更加清晰：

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

一旦你理解了程序的工作原理，就用新的 `grph.py` 程序重新开始：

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

`Args` 包含三个字段：`file` 是文件句柄，`k` 应该是正整数，`debug` 是一个布尔值标志。

使用 `argparge.FileType` 确保这是一个可读文本文件。

定义一个默认值为 3 的整数参数。

定义一个布尔标志，存在时存储 `True` 值。

检查 `k`（重叠）值是否为负数。

使用 `parser.error()` 终止程序并生成有用的错误消息。

返回验证后的参数。

我想强调这几行代码中发生了多少工作，以确保程序参数的正确性。这项工作应该在程序逻辑中`立即`完成。我遇到过太多程序，例如，从不验证文件参数，在程序深处才尝试打开一个不存在的文件，最终抛出一个凡人无法调试的晦涩异常。如果你想要`可复现的`程序，首要任务就是记录和验证所有参数。

将你的 `main()` 修改为以下内容：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

使用第一个测试输入文件运行程序，并验证你看到以下内容：

```
$ ./grph.py tests/inputs/1.fa
tests/inputs/1.fa
```


 
尝试使用无效的 `k` 值和文件输入来运行你的程序，然后运行 `pytest` 以验证你的程序通过了前四个测试。失败的测试期望得到 3 对可以连接的序列 ID，但程序却打印了输入文件的名称。在介绍如何创建重叠图之前，我想先介绍 `logging`，因为它对调试程序很有帮助。

#### 使用 STDOUT、STDERR 和日志管理运行时消息

我已经展示了如何使用 `print()` 将字符串和数据结构输出到控制台。事实上，你刚刚就通过打印输入文件名来验证程序是否正常工作。在编写和调试程序时打印此类消息，可以称为`日志驱动开发`。这是一种简单有效的调试程序的方法，已经存在数十年之久^(1)。

默认情况下，`print()` 会将消息输出到 `STDOUT`（`标准输出`），Python 使用 `sys.stdout` 来表示它。我可以使用 `print()` 函数的 `file` 选项，通过指定 `sys.stderr` 将其改为 `STDERR`（`标准错误`）。请看下面的 Python 程序：

```
$ cat log.py
#!/usr/bin/env python3

import sys

print('This is STDOUT.') 
print('This is also STDOUT.', file=sys.stdout) 
print('This is STDERR.', file=sys.stderr) 
```

![1](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO3-1)

默认的 `file` 值是 `STDOUT`。

![2](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO3-2)

我可以使用 `file` 选项来指定标准输出。

![3](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO3-3)

这会将消息打印到标准错误。

当我运行这个程序时，看起来所有输出都打印到了标准输出 Embed 输出：

```
$ ./log.py
This is STDOUT.
This is also STDOUT.
This is STDERR.
```

在 `bash` shell 中，我可以使用 `>` 进行文件重定向来分离和捕获这两个流。标准输出可以使用文件句柄 `1` 来捕获，标准错误可以使用 `2`。如果你运行以下命令，控制台应该不会显示任何输出：

```
$ ./log.py 1>out 2>err
```

现在应该有两个新文件，一个名为 `out`，包含打印到标准输出的两行：

```
$ cat out
This is STDOUT.
This is also STDOUT.
```

另一个名为 `err`，包含打印到标准错误的一行：

```
$ cat err
This is STDERR.
```

仅仅知道如何打印到这两个文件句柄并捕获它们，可能就足以满足你大多数调试需求；然而，有时你可能想要超过两个级别的打印，并且你可能希望从代码中控制这些消息的写入位置，而不是使用 shell 重定向。

这就引出了 `logging`，一种控制运行时消息是否打印、何时打印、如何打印以及打印到哪里的方法。Python 的 `logging` 模块为我们处理了所有这些，所以我首先导入这个模块：

```
import logging
```

对于这个程序，如果存在 `--debug` 标志，我将把调试消息打印到名为 `.log` 的文件（在当前工作目录中）。将你的 `main()` 修改为：

```
def main() -> None:
    args = get_args()

    logging.basicConfig( 
        filename='.log', 
        filemode='w', 
        level=logging.DEBUG if args.debug else logging.CRITICAL) 

    logging.debug('input file = "%s"', args.file.name) 
```

![1](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO4-1)

这将`全局地`影响后续所有对 `logging` 模块函数的调用。

![2](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO4-2)

所有输出都将写入当前工作目录中的 `.log` 文件。我选择以点开头的文件名，这样它通常会被隐藏起来。

![3](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO4-3)

输出文件将以 `w`（`写入`）选项打开，这意味着每次运行都会`覆盖`它。使用 `a` 模式可以`追加`，但要注意文件会在每次运行时增长，除非你手动处理，否则永远不会被截断或删除。

![4](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO4-4)

这设置了最低日志级别（见表 9-1）。任何低于设定级别的消息都将被忽略。

![5](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO4-5)

当日志级别设置为 `DEBUG` 时，使用 `logging.debug()` 函数将消息打印到日志文件。

### 注意

在前面的例子中，我在调用 `logging.debug()` 时使用了较旧的 `printf()` 格式化风格。占位符用 `%s` 等符号表示，要替换的值作为参数传递。你也可以使用 `str.format()` 和 f-string 来格式化日志消息，但 `pylint` 可能会建议你使用 `printf()` 风格。

日志记录的一个关键概念是日志级别的概念。如表 9-1 所示，`critical` 级别最高，`debug` 级别最低。要了解更多信息，我建议你阅读模块文档，可以在 REPL 中使用 `help(logging)`，或者查看[该模块的文档](https://docs.python.org/3/library/logging.html)。对于这个程序，我只使用最低的调试设置。当存在 `--debug` 标志时，日志级别设置为 `logging.DEBUG`，所有对 `logging.debug()` 的消息都会打印到日志文件中。当标志不存在时，日志级别设置为 `logging.CRITICAL`，只有使用 `logging.critical()` 记录的消息才会通过。

表 9-1. Python `logging` 模块中可用的日志级别。

| 级别 | 数值 |
| --- | --- |
| CRITICAL | 50 |
| ERROR | 40 |
| WARNING | 30 |
| INFO | 20 |
| DEBUG | 10 |
| NOTSET | 0 |

要查看实际效果，请按如下方式运行你的程序。注意，你也可以将 `--debug` 或 `-d` 标志放在位置参数`之后`，`argparse` 会正确理解其含义。其他参数解析器总是要求选项放在位置参数`之前`：

```
$ ./grph.py --debug tests/inputs/1.fa
```

看起来程序什么也没做，但现在应该有一个 `.log` 文件，内容如下：

```
$ cat .log
DEBUG:root:input file = "tests/inputs/1.fa"
```

再次运行程序，不带调试标志，注意 `.log` 文件是空的，因为它在打开时被覆盖，但没有内容被记录。如果你使用典型的基于 print 的调试技术，那么你必须找到并删除（或注释掉）程序中所有的 `print()` 语句来关闭调试。相反，如果你使用 `logging.debug()`，那么你可以在调试级别记录日志的同时调试程序，然后在部署程序时只记录 `critical` 消息。此外，你可以根据环境将日志消息写入不同的位置，所有这些都是`程序化地`在代码内部完成的，而不是依赖 shell 重定向将日志消息放到正确的地方。

没有测试来确保你的程序创建日志文件。这只是为了向你展示如何使用日志记录。注意，对 `logging.critical()` 和 `logging.debug()` 等函数的调用由 `logging` 模块的`全局`范围控制。我通常不喜欢程序由全局设置控制，但这是一个我会做的例外，主要是因为我别无选择。我鼓励你在代码中大量撒播 `logging.debug()` 调用，看看你能生成什么样的输出。考虑一下在笔记本电脑上编写程序时如何使用日志记录，与将其部署到 HPC 上无人值守运行时相比。

#### 查找重叠

接下来的任务是读取输入的 FASTA 文件。我首先在第五章展示了如何做到这一点。我将再次使用 `Bio.SeqIO` 模块，添加以下导入：

```
from Bio import SeqIO
```


 
我可以将 `main()` 修改为如下形式（省略任何日志调用）：

```
def main() -> None:
    args = get_args()

    for rec in SeqIO.parse(args.file, 'fasta'):
        print(rec.id, rec.seq)
```

然后在第一个输入文件上运行此程序，以确保程序正常工作：

```
$ ./grph.py tests/inputs/1.fa
Rosalind_0498 AAATAAA
Rosalind_2391 AAATTTT
Rosalind_2323 TTTTCCC
Rosalind_0442 AAATCCC
Rosalind_5013 GGGTGGG
```

### 注意

在每个练习中，我尝试展示如何逐步、有逻辑地编写程序。我希望你学会在心中有最终目标的情况下，对程序进行非常小的改动，然后运行程序查看输出。同时，运行测试以查看需要修复什么。采取小步骤并经常运行程序是学习编程的关键要素。

现在想想如何获取每条序列的首尾 `k` 个碱基。你能使用我在第 7 章首次展示的提取 k-mer 的代码吗？例如，尝试让你的程序打印出以下内容：

```
$ ./grph.py tests/inputs/1.fa
Rosalind_0498 AAATAAA first AAA last AAA
Rosalind_2391 AAATTTT first AAA last TTT
Rosalind_2323 TTTTCCC first TTT last CCC
Rosalind_0442 AAATCCC first AAA last CCC
Rosalind_5013 GGGTGGG first GGG last GGG
```

思考一下哪些 `first` 字符串与哪些 `end` 字符串匹配。例如，序列 0498 以 `AAA` 结尾，而序列 0442 以 `AAA` 开头。这些序列可以连接成重叠图。

将 `k` 的值改为 4：

```
$ ./grph.py tests/inputs/1.fa -k 4
Rosalind_0498 AAATAAA first AAAT last TAAA
Rosalind_2391 AAATTTT first AAAT last TTTT
Rosalind_2323 TTTTCCC first TTTT last TCCC
Rosalind_0442 AAATCCC first AAAT last TCCC
Rosalind_5013 GGGTGGG first GGGT last TGGG
```

现在你可以看到，只有两条序列，2391 和 2323，可以通过它们的重叠序列 `TTTT` 连接起来。将 `k` 从 1 变化到 10，并检查首尾区域。你有足够的信息来编写解决方案了吗？如果没有，让我们继续思考。

#### 按重叠对序列进行分组

`for` 循环逐个读取序列。在读取任何一条序列以找到起始和结束重叠区域时，我必然没有足够的信息来判断哪些其他序列可以连接。我将不得不创建某种数据结构来保存所有序列的重叠区域。只有这样，我才能回头找出哪些可以连接。这触及了序列组装器的一个关键要素——大多数组装器需要大量的内存来收集所有输入序列所需的信息，而这些输入序列可能多达数百万甚至数十亿。

我选择使用两个字典，一个用于 `start` 区域，一个用于 `end` 区域。我决定键将是 `k` 长度的序列，例如当 `k` 为 3 时的 `AAA`，而值将是共享此区域的序列 ID 列表。我可以使用值为 `k` 的字符串切片来提取这些前导和尾随序列：

```
>>> k = 3
>>> seq = 'AAATTTT'
>>> seq[:k] 
'AAA'
>>> seq[-k:] 
'TTT'
```

![1](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO5-1)

前 `k` 个碱基的切片

使用负索引从序列末尾开始的后 `k` 个碱基的切片。

这些是 k-mer，我在上一章中展示过。它们不断出现，所以编写一个 `find_kmers()` 函数来从序列中提取 k-mer 是有意义的。我将从定义函数的签名开始：

```
def find_kmers(seq: str, k: int) -> List[str]: 
    """ Find k-mers in string """

    return [] 
```

![1](img/#ch plag09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO6-1)

该函数将接受一个字符串（序列）和一个整数值 `k`，并返回一个字符串列表。

![2](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO6-2)

目前，返回空列表。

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

![1](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO7-1)

将空字符串作为序列传入，以确保函数返回空列表。

![2](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO7-2)

使用短序列检查所有 `k` 的值。

![3](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO7-3)

长度为 4 的字符串不存在 5-mer。

在继续阅读之前，尝试编写你自己的版本。以下是我编写的函数：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """Find k-mers in string"""

    n = len(seq) -Encoded
    return [] if n < 1 else [seq[i:i + k] for i in range(n)] 
```

![1](img/#ch plag09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO8-1)

找出字符串 `seq` 中 `k` 长度子串的数量 `n`。

![2](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO8-2)

如果 `n` 是负数，返回空列表；否则，使用列表推导式返回 k-mer。

现在我有了一个方便的方法来获取序列的前导和尾随 k-mer：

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

![1](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO9-1)

第一个元素是前导 k-mer。

![2](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO9-2)

最后一个元素是尾随 k-mer。

k-mer 为我提供了字典键所需的重叠序列。我希望字典的值是共享这些 k-mer 的序列 ID 列表。我在第 1 章介绍的 `collections.defaultdict()` 是用于此目的的良好数据结构。我需要导入它以及 `pprint.pformat()` 函数用于日志记录，因此添加以下内容：

```
from collections import defaultdict
from pprint import pformat
```

以下是我可以使用这些想法的方式：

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

![1](img/#ch09.xhtmlanches.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO10-1)

创建用于起始和结束区域的字典，这些字典将列表作为默认值。

![2](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO10-2)

遍历 FASTA 记录。

![3](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO10-3)

将 `Seq` 对象强制转换为字符串并查找 k-mer。`:=` 语法将返回值赋给 `kmers`，然后 `if` 评估 `kmers` 是否为真值。如果函数没有返回 k-mer，则以下代码块不会执行。

![4](img/#ch09.xhtml_co_overlap_graphs__sequence_assembly_using_shared_k_mers_CO10-4)

使用第一个 k-mer 作为 `start` 字典的键，并将此序列 ID 追加到列表中。


 
同样地，使用最后一个 k-mer 为 `end` 字典执行相同操作。

使用 `pprint.pformat()` 函数来格式化字典以便记录日志。

我在前面的章节中使用过 `pprint.pprint()` 函数，以比默认的 `print()` 函数更美观的格式打印复杂数据结构。这里不能使用 `pprint()`，因为它会输出到 `STDOUT`（或 `STDERR`）。相反，我需要将数据结构格式化，以便 `logging.debug()` 函数进行日志记录。

现在再次运行程序，使用第一个输入文件和调试标志，然后检查日志文件：

```
$ ./grph.py tests/inputs/1.fa -d
$ cat .log
DEBUG:root:input file = "tests/inputs/1.fa"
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

各种起始序列及其 ID 的字典。

有三个序列以 `AAA` 开头：0498、2391 和 0442。

各种结尾序列及其 ID 的字典。

只有一个序列以 `AAA` 结尾，即 0498。

此输入文件的正确配对及重叠的 3-mer 如下：

- Rosalind_0498, Rosalind_2391: AAA
- Rosalind_0498, Rosalind_0442: AAA
- Rosalind_2391, Rosalind_2323: TTT

例如，当你将以 `AAA` 结尾的序列（0498）与以该序列开头的序列（0498、2391、0442）组合时，会得到以下配对：

- Rosalind_0498, Rosalind_0498
- Rosalind_0498, Rosalind_2391
- Rosalind_0498, Rosalind_0442

由于我不能将一个序列与自身连接，第一对被淘汰。找到下一个共同的 `end` 和 `start` 序列，然后遍历所有序列对。我将留给你来完成这个练习：找到所有共同的 start 和 end 键，然后组合所有序列 ID 以打印可以连接的配对。配对可以以任意顺序输出，都能通过测试。我只想祝你好运。我们都指望你了。

### 解决方案

我有两个变体要与你分享。第一个解决了 Rosalind 问题，展示如何组合任意两个序列。第二个扩展了图，以创建所有序列的完整组装。

#### 解决方案 1：使用集合交集查找重叠

在以下解决方案中，我使用集合交集来查找 start 和 end 字典之间共享的 k-mer：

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

查找 `start` 和 `end` 字典之间的共同键。

遍历彼此不相等的结尾和起始序列对。

打印序列对。

最后 3 行代码我尝试了好几次才写出来。给定这些字典：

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

我从这个想法开始：

```python
>>> for kmer in end: 
...     if kmer in start: 
...         for seq_id in end[kmer]: 
...             for other in start[kmer]: 
...                 if seq_id != other: 
...                     print(seq_id, Pall other) 
...
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
Rosalind_2391 Rosalind_2323
```

从 `end` 字典的每个 k-mer 开始。对字典进行 `for` 循环将遍历字典的键。

查看此 k-mer 是否在 `start` 字典中。

遍历此 k-mer 的每个结尾序列 ID。

遍历此 k-mer 的每个起始序列 ID。

确保序列不相同。

打印序列 ID。

虽然这完全可以工作，但我让它沉淀了一段时间，然后回过头来问自己：我到底想做什么？前两行试图找到两个字典之间的共同键。集合交集是实现这一点的更简单方法。如果对字典使用 `set()` 函数，它会使用字典的键创建一个集合：

```python
>>> set(start)
{'TTT', 'GGG', 'AAA'}
>>> set(end)
{'TTT', 'CCC', 'AAA', 'GGG'}
```

然后我可以调用 `set.intersection()` 函数来找到共同的键：

```python
>>> set(start).intersection(set(end))
{'TTT', 'GGG', 'AAA'}
```

在前面的代码中，接下来的几行找到结尾和起始序列 ID 的所有组合。这更容易使用 `itertools.product()` 函数来实现。这里我将使用 k-mer `AAA`：

```python
>>> from itertools import product
>>> kmer = 'AAA'
>>> pairs = list(product(end[kmer], start[kmer]))
>>> pprint(pairs)
[('Rosalind_0498', 'Rosalind_0498'),
 ('Rosalind_0498', 'Rosalind_2391'),
 ('Rosalind_0498', 'Rosalind_0442')]
```

我想排除两个值相同的任何配对。我可以为此写一个 `filter()`：

```python
>>> list(filter(lambda p: p[0] != p[1], pairs)) 
[('Rosalind_0498', 'Rosalind_2391'), ('Rosalind_0498', 'Rosalind_0442')]
```

`lambda` 接收配对 `p` 并检查第 0 个和第 1 个元素不相等。


 
这样写虽然能用，但我对代码并不满意。我非常讨厌无法在传给 `filter()` 的 `lambda` 中解包元组值。我立刻开始思考在第 6 章和第 8 章用过的 `itertools.starmap()` 函数是如何做到这一点的，于是上网搜索了 `Python starfilter`，找到了函数 [`iteration_utilities.starfilter()`](https://iteration-utilities.readthedocs.io/en/latest/generated/starfilter.html)。我安装了这个模块并导入了该函数：

```
>>> from iteration_utilities import starfilter
>>> list(starfilter(lambda a, b: a != b, pairs))
[('Rosalind_0498', 'Rosalind_2391'), ('Rosalind_0498', 'Rosalind_0442')]
```

这有所改进，但我可以进一步简化，使用 `operator.ne()`（不等于）函数来省去 `lambda`：

```
>>> import operator as op
>>> list(starfilter(op.ne, pairs))
[('Rosalind_0498', 'Rosalind_2391'), ('Rosalind_0498', 'Rosalind_0442')]
```

最后，我将每对元素展开，让 `print()` 看到单独的字符串而非列表容器：

```
>>> for pair in starfilter(op.ne, pairs):
...     print(*pair)
...
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

我本可以写得更短，但担心这样会变得过于晦涩：

```
>>> print('\n'.join(map(' '.join, starfilter(op.ne, pairs))))
Rosalind_0498 Rosalind_2391
Rosalind_0498 Rosalind_0442
```

#### 方案 2：使用图查找所有路径

接下来的方案近似实现了序列的完整组装，使用图来连接所有重叠的序列。虽然这不是原始挑战的一部分，但思考起来仍然很有趣，而且实现起来出奇地简单，甚至可以可视化。由于挑战名称是 `GRPH`，研究如何在 Python 代码中表示图是合理的。

我可以手动对齐所有序列，如图 9-3 所示。这揭示了一个图结构，其中序列 `Rosalind_0498` 可以连接到 `Rosalind_2391` 或 `Rosalind_0442`，并且存在一条从 `Rosalind_0498` 到 `Rosalind_2391` 再到 `Rosalind_2323` 的链。

![fig 9.3 graph](img/fig_9.3_graph.png)

###### 图 9-3. 第一个输入文件中的所有序列都可以使用 3-mers 连接起来。

为了编码这个结构，我使用 [Graphviz](https://graphviz.org/) 工具来表示和可视化图结构。注意，你需要安装 `graphviz` 库才能运行。该程序的输出将是一个 [Dot 语言格式](https://graphviz.org/doc/info/lang.html) 的文本文件，可以通过 `dot` 程序转换为图形。仓库中的第二个方案有选项来控制输出文件名以及是否打开图像：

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

默认输出文件名是 `graph.txt`。还会自动生成一个 `.pdf Holl` 文件，这是图的可视化呈现。

此选项控制程序结束时是否自动打开 PDF。

如果在第一个测试输入上运行此程序，你会看到与之前相同的输出，因此它可以通过测试套件：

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

你可以使用 `dot` 程序将其转换为可视化图形。以下命令将图保存为 PNG 文件：

```
$ dot -O -Tpng 1.txt
```

图 9-4 展示了第一个 FASTA 文件中所有序列连接后的图可视化结果，重现了图 9-3 中的手动对齐。如果使用 `-v|--view` 标志运行程序，该图像将自动显示。在图术语中，每个序列是一个 `node`（节点），两个序列之间的关系是一个 `edge`（边）。

![fig 9.4 input1 graph](img/fig_9.4_input1_graph.png)

###### 图 9-4. `dot` 程序的输出，展示了第一个输入文件中的序列在 3-mers 上连接后的组装结果。

图可能有方向性，也可能没有。图 9-4 包含箭头，暗示存在从一个节点流向另一个节点的关系；因此，这是一个 `directed graph`（有向图）。以下展示了我如何创建和可视化这个图。注意，我导入了 `graphiz.Digraph` 来创建有向图，并且这段代码省略了实际方案中的日志代码：

```
def main() -> None:
    args = get_args()
    start, end = defaultdict(list), defaultdict(list)
    for rec in**bold** SeqIO.parse(args.file, 'fasta'):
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

创建有向图。

遍历共享的 k-mers。

找到共享 k-mer 的序列对，将两个序列 ID 解包到 `s1` 和 passthrough `s2`。

为测试打印输出。

为每个序列添加节点。

添加连接节点的边。

关闭输出文件句柄，以便图可以写入文件名。

将图结构写入输出文件名。根据 `args.view` 选项使用 `view` 选项来打开图像。

这几行代码对程序的输出产生了巨大的影响。例如，图 9-5 展示了该程序基本上可以创建第二个输入文件中 100 个序列的完整组装。

![fig 9.5 input2 graph](img/fig_9.5_input2_graph.png)

###### 图 9-5. 第二个测试输入文件的图。

这张图像充分说明了数据的复杂性和完整性；例如，右上角的序列对 —— `Rosalind_1144` 和 `Rosalind_2208` —— 无法与任何其他序列连接。我建议你尝试将 `k` 增加到 4，并检查生成的图，会看到截然不同的结果。


 
图（Graph）确实是一种强大的数据结构。正如引言中所述，图编码了成对关系。令人惊讶的是，图 9-5 中 100 条序列的组装仅用了寥寥数行代码来记录序列对就能实现。虽然可以用 Python 的列表和字典来表示图，但 Graphviz 工具让这一切变得更加简单。

我在这个练习中使用的是有向图，但这并非必需。这也可以是无向图，但我喜欢箭头。需要注意的是，你可能会遇到术语`有向无环图`（DAG），它表示没有环的有向图，即节点不会回连到自身。实际的序列组装会禁止环的存在，但真实世界的数据可能会出现形成不可解析路径的序列。如果你对这些概念感兴趣，可以研究一下德布鲁因图（De Bruijn graphs），它们通常由重叠的 k-mer 构建而成。

### 深入探索

添加一个汉明距离（Hamming distance）选项，允许重叠序列具有指定的编辑距离。也就是说，距离为 1 时，允许存在一个碱基差异的序列重叠。

### 回顾

* K-mer 可以快速找到每条序列的首尾 *k* 个碱基，以识别重叠区域。

* `logging` 模块可以轻松开启或关闭运行时消息到文件的日志记录。

* 我使用 `defaultdict(list)` 创建了一个字典，它会自动为任何不存在的键赋予默认值——空列表。

* 集合的交集可以找到集合之间的共同元素，例如两个字典共有的键。

* `itertools.product()` 函数可以找到所有可能的序列对。

* `iteration_utilities.starfilter()` 函数会将参数展开传递给 `filter()` 的 `lambda`，就像 `itertools.starmap()` 函数对 `map()` 所做的那样。

* Graphviz 工具可以高效地表示和可视化复杂的图结构。

* 图可以使用 Dot 语言进行文本表示，`dot` 程序可以生成多种格式的图 visualizations。

* 重叠图可用于创建两条或更多序列的完整组装。

^(1) 想象一下在没有控制台的情况下调试程序。20 世纪 50 年代，克劳德·香农（Claude Shannon）去英国拜访艾伦·图灵（Alan Turing）的实验室。在他们的谈话中，一个喇叭开始以固定间隔发出声音。图灵说这表明他的代码陷入了循环。在没有显示器的情况下，这就是他监控程序运行状态的方式。

## 第 10 章 寻找最长共享子序列：寻找 K-mer、编写和使用函数，以及二分查找

如[Rosalind LCSM 挑战](http://rosalind.info/problems/lcsm/)所述，本练习的目标是找到一组序列中最长的共享子串 53。与第 8 章类似，我需要在给定文件中寻找所有序列共有的基序（motif）。但在之前的挑战中，我知道该基序的身份。这次，我*事先*不知道是否存在任何共享基序——更不用说它的大小或组成了——所以我将寻找任何存在于每条序列中的序列长度。这是一个具有挑战性的练习，综合了我在前面章节中展示的许多思想。我将利用这些解决方案来探索算法设计、函数、测试和代码组织。

你将学到：

* 如何计数 k-mer 以找到共享子序列

* 如何使用 `itertools.chain()` 连接列表的列表

* 如何使用二分查找

* 关于`大 O`运行时间

* 如何最大化一个函数

* 如何在 `min()` 和 `max()` 中使用 `key` 选项

#### 开始

本挑战的所有代码和测试都在 `10_lcsm` 目录中。首先将第一个解决方案复制到 `lcsm.py` 程序并请求帮助：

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

唯一必需的参数是一个 FASTA 格式的 DNA 序列文件。与其他接受文件的程序一样，该程序会拒绝无效或无法读取的输入。以下是我将使用的第一个输入。这些序列中最长公共子序列是 `CA`、`TA` 和 `AC`，最后一个以粗体显示：

```
$ cat tests/inputs/1.fa
>Rosalind_1
GATTACA
>Rosalind_2
TAGACCA
>Rosalind_3
ATACA
```

这些答案中的任何一个都是可接受的。用第一个测试输入运行程序，注意它找到了一个可接受的 2-mer：

```
$ ./lcsm.py tests/inputs/1.fa
CA
```

第二个测试输入要大得多，你会注意到程序找到答案所需的时间明显更长。在我的笔记本电脑上，几乎需要 40 秒。在解决方案中，我将向你展示一种使用二分查找显著减少运行时间的方法：

```
$ time ./lcsm.py tests/inputs/2.fa
GCCTTTTGATTTTAACGTTTATCGGGTGTAGTAAGATTGCGCGCTAATTCCAATAAACGTATGGAGGACATTCCCCGT

real	0m39.244s
user	0m33.708s
sys	0m6.202s
```

虽然不是挑战的要求，但我包含了一个没有共享子序列的输入文件，程序应该对此给出合适的响应：

```
$ ./lcsm.py tests/inputs/none.fa
No common subsequence.
```

从头开始创建 `lcsm.py` 程序：

```
$ new.py -fp 'Longest Common Substring' lcsm.py
Done, see new script "lcsm.py".
```

按如下方式定义参数：

```
class Args(NamedTuple): 
    file: TextIO

# --------------------------------------------------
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

![1](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO1-1)

该程序的唯一输入是一个 FASTA 格式的文件。

![2](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO1-2)

定义单个 `file` 参数。

![3](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO1-3)

返回包含打开文件句柄的 `Args`。

然后更新 `main()` 以打印传入的文件名：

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

此时，你的程序应该通过前三个测试。如果你认为自己知道如何完成程序，那就放手去做吧。如果你想获得一些提示，请继续阅读。

#### 在 FASTA 文件中找到最短的序列

读取 FASTA 文件现在应该已经很熟悉了。我将像以前一样使用 `Bio.SeqIO.parse()`。我对这个问题的第一个想法是在最大化 *k* 的同时找到共享的 k-mer。我决定从 *k* 等于最短序列的长度开始，因为最长子序列不可能比它更长。找到最短序列需要我首先扫描*所有*记录。为了回顾如何做到这一点，`Bio.SeqIO.parse()` 函数返回一个迭代器，让我可以访问每个 FASTA 记录：

```
>>> from Bio import SeqIO
>>> fh = open('./tests/inputs/1.fa')
>>> recs = SeqIO.parse(fh, 'fasta')
>>> type(recs)
<class 'Bio.SeqIO.FastaIO.FastaIterator'>
```


 
我可以使用在第 4 章中首次展示的`next()`函数来强制迭代器生成下一个值，其类型为`SeqRecord`：

```
>>> rec = next(recs)
>>> type(rec)
<class 'Bio.SeqRecord.SeqRecord'>
```

除了序列本身，FASTA 记录还包含元数据，如序列 ID、名称等：

```
>>> rec
SeqRecord(seq=Seq('GATTACA'),
          id='Rosalind_1',
          name='Rosalind_1',
          description='Rosalind_1',
          dbxrefs=[])
```

读取的信息被包装在一个`Seq`对象中，该对象有许多有趣且有用的方法，你可以在 REPL 中使用`help(rec.seq)`来探索。我只关心原始序列，所以我可以使用`str()`函数将其强制转换为字符串：

```
>>> str(rec.seq)
'GATTACA'
```

我需要将所有序列放入一个列表中，以便找到最短序列的长度。我可以使用列表推导式将整个文件读入列表，因为我会多次使用这些序列：

```
>>> fh = open('./tests/inputs/1.fa') 
>>> seqs = [str(rec.seq) for rec in SeqIO.parse(fh, 'fasta')] 
>>> seqs
['GATTACA', 'TAGACCA', 'ATACA']
```

![1](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO2-1)

重新打开文件句柄，否则现有的文件句柄会从第二个读取位置继续。

![2](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO2-2)

创建一个列表，将每个记录的序列强制转换为字符串。

同样的思路也可以使用`map()`函数来表达：

```
>>> fh = open('./tests/inputs/1.fa')
>>> seqs = list(map(lambda rec: str(rec.seq), SeqIO.parse(fh, 'fasta')))
>>> seqs
['GATTACA', 'TAGACCA', 'ATACA']
```

要找到最短序列的长度，我需要找到所有序列的长度，这可以通过列表推导式完成：

```
>>> [len(seq) for seq in seqs]
[7, 7, 5]
```

我更喜欢使用`map()`的更简洁写法：

```
>>> list(map(len, seqs))
[7, 7, 5]
```

Python 内置了`min()`和`max()`函数，可以从列表中返回最小值或最大值：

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

#### 从序列中提取 k-mer

最长的共享子序列不可能超过最短序列的长度，并且必须被所有读取共享。因此，我的下一步是找到所有序列中的所有 k-mer，从*k*等于最短序列长度（5）开始。在第 9 章中，我编写了一个`find_kmers()`函数和测试，所以我会将该代码复制到这个程序中。记得导入`typing.List`：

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

一种合理的思路是从*k*的最大可能值开始，然后递减计数。到目前为止，我只使用`range()`函数来递增计数。我可以交换起始值和停止值让它递减计数吗？显然不行。如果起始值大于停止值，`range()`将产生一个空列表：

```
>>> list(range(shortest, 0))
[]
```

在第 7 章读取密码子时，我提到过`range()`函数最多接受三个参数，最后一个参数是*步长*，当时我用它来每次跳跃三个碱基。这里我需要使用-1 的步长来递减计数。记住停止值是不包含的：

```
>>> list(range(shortest, 0, -1))
[5, 4, 3, 2, 1]
```

另一种倒数的方法是正数计数然后反转结果：

```
>>> list(reversed(range(1, shortest + 1)))
[5, 4, 3, 2, 1]
```

无论哪种方式，我都希望遍历递减的*k*值，直到找到一个被所有序列共享的 k-mer。一个序列可能包含多个相同的 k-mer 副本，因此使用`set()`函数使结果唯一化非常重要：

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

你能看出如何用这个思路来统计每个*k*值的所有 k-mer 吗？寻找出现频率与序列数量相匹配的 k-mer。如果找到多个，打印其中任意一个即可。

### 解答

这个程序的两个变体使用相同的基本逻辑来寻找最长的共享子序列。第一个版本证明随着输入规模的增加，扩展性很差，因为它使用逐步线性的方法来遍历每个可能的*k*长度序列。第二个版本引入了二分查找来找到*k*的良好起始值，然后启动爬山搜索来发现*k*的最大值。

#### 解答 1：统计 k-mer 的频率

在引言中，我已经找到了从最短序列开始递减到 1 的所有*k*值对应的序列中的所有 k-mer。这里我从*k*为 5 开始，这是第一个 FASTA 文件中最短序列的长度：

```
>>> fh = open('./tests/inputs/1.fa')
>>> seqs = [str(rec.seq) for rec in SeqIO.parse(fh, 'fasta')]
>>> shortest = min(map(len, seqs))
>>> kmers = [set(find_kmers(seq, shortest)) for seq in seqs]
>>> kmers
[{'TTACA', 'GATTA', 'ATTAC'}, {'TAGAC', 'AGACC', 'GACCA'}, {'ATACA'}]
```

我需要一种方法来统计每个 k-mer 在所有序列中出现的次数。一种方法是使用我在第 1 章中首次展示的`collections.Counter()`：

```
>>> from collections import Counter
>>> counts = Counter()
```

我可以遍历每个序列的 k-mer 集合，并使用`Counter.update()`方法来添加它们：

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

或者我可以使用`itertools.chain()`将多个 k-mer 列表连接成一个单一列表：

```
>>> from itertools import chain
>>> list(chain.from_iterable(k150))
['TTACA', 'GATTA', 'ATTAC', 'TAGAC', 'AGACC', 'GACCA', 'ATACA']
```

将其作为`Counter()`的输入会产生相同的结果，显示每个 5-mer 都是唯一的：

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

`Counter()`底层是一个普通的字典，这意味着我可以访问所有字典方法。我想使用`dict.items()`方法将键和值作为成对遍历，以找到 k-mer 计数等于序列数量的位置：

```
>>> n = len(seqs)
>>> candidates = []
>>> for kmer, count in counts.items():
...     if count == n:
...         candidates.append(kmer)
...
>>> candidates
[]
```


 
当 `k` 为 5 时，没有候选序列，因此我需要尝试更小的值。由于我知道正确答案是 2，我将使用 `k` 为 2 重新运行这段代码，生成如下字典：

```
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

由此，我发现有三个候选 2-mer 的频率为 3，等于序列的数量：

```
>>> candidates = []
>>> for kmer, count in counts.items():
...     if count == n:
...         candidates.append(kmer)
...
>>> candidates
['CA', 'AC', 'TA']
```

选择哪个候选都可以，因此我将使用 `random.choice()` 函数，它从选项列表中返回一个值：

```
>>> import random
>>> random.choice(candidates)
'AC'
```

我很喜欢这个方向，所以我想把它放进一个函数里以便测试。以下是该函数的存根：

```
def common_kmers(seqs: List[str], k: int) -> List[str]:
    """ Find k-mers common to all sequences """

    kmers = [set(find_kmers(seq, k)) for seq in seqs]
    counts = Counter(chain.from_iterable(kmers))
    n = len(seqs) 
    return [seq for seq, freq in counts.items() if freq == n] 
```

![1](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO3-1)

查找序列的数量。

![2](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO3-2)

返回频率等于序列数量的序列。

这使得 `main()` 函数非常易读：

```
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

![1](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO4-1)

将所有序列读入列表。

![2](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__es_using_binary_search_CO4-2)

查找最短序列的长度。

![3](img/# explícitamente, el rango cuenta hacia atrás desde la secuencia más corta.)

![4](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO4-4)

使用此 `k` 值查找所有公共 k-mer。

![5](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO4-5)

如果找到任何 k-mer，则随机选择一个并打印。

![6](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO4-6)

使用退出值 0（无错误）退出程序。

![7](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO4-7)

如果执行到此处，则告知用户没有共享序列。

### 注意

该程序开始时将所有序列读入内存。FASTA 输入文件包含数千万条读取序列并不罕见。我在 `10_lcsm` 目录中提供了几个 Makefile 目标，它们会使用 `genseq.py` 程序生成带有公共基序的大型 FASTA 输入文件供你测试。该程序将所有序列读入内存，对于此解决方案来说运行尚可，但通常最佳做法是将大文件视为数据流来读取，而不是试图将它们全部装入内存。

#### 解决方案 2：使用二分查找加速

如引言所述，此解决方案随着输入规模的增加而变得越来越慢。跟踪程序进度的一种方法是在 `for` 循环开头放置一条 `print(k)` 语句。使用第二个输入文件运行，你会看到它从 1000 开始倒数，直到 78 才达到 `k` 的正确值。

每次减 1 倒数耗时太长。如果你的朋友让你猜一个 1 到 1,000 之间的数字，你不会从 1,000 开始每次减 1 地猜，而朋友一直在说"太大了"。更快（也更利于友谊）的做法是猜 500。如果你的朋友选的是 453，他们会说"太大了"，那么你明智地选择 250。他们回答"太小了"，于是你继续在上一次高猜和低猜之间取中间值，直到找到正确答案。这就是二分查找，它是从已排序的值列表中快速找到目标值位置的绝佳方法。

为了更好地理解这一点，我在 `10_lcsm` 目录中包含了一个名为 `binsearch.py` 的程序：

```
$ ./binsearch.py -h
usage: binsearch.py [-h] -n int -m int

Binary Search

optional arguments:
  -h, --help         show this help message and exit
  -n int, --num int  The number to guess (default: None)
  -m int, --max int  The maximum range (default: None)
```

以下是该程序的相关部分。你可以阅读源代码了解参数定义。`binary_search()` 函数是递归的，类似于第 4 章中斐波那契数列的一个版本。注意，二分查找要求搜索值必须已排序，而 `range()` 函数正好提供了这一点：

```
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

![1](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO5-1)

决定何时退出递归的基本情况。

![2](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO5-2)

中点是高低值之间的中间位置，使用向下取整除法。

![3](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO5-3)

如果元素恰好在中间，则返回中点。

![4](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO5-4)

检查中点处的值是否大于目标值。

![5](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO5-5)

搜索较低的值。

![6](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO5-6)

搜索较高的值。

![7](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO5-7)

未找到该值。

我添加了一些打印信息，以便使用前面的数字运行时，你可以看到低值和高值如何在 10 步内最终收敛到目标数字：


 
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

二分搜索可以告诉我某个值是否出现在一组值中，但这并不完全是我的问题。虽然我相当确定大多数数据集中至少会有一个共同的 2-mer 或 1-mer，但我包含了一个没有共同 k-mer 的文件：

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

如果存在一个可接受的 `k` 值，那么我需要找到*最大*值。我决定使用二分搜索来找到一个起点，用于*爬山*搜索以找到最大值。首先我会展示 `main()`，然后我会分解其他函数：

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

![1](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-1)

获取序列列表，作为字符串。

![2](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-2)

找到最短序列的长度。

![3](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-3)

用 `seqs` 输入部分应用 `common_kmers()` 函数。

![4](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-4)

使用二分搜索为给定函数找到一个起点，以 1 作为 `k` 的最小值，以最短序列长度作为最大值。

![5](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-5)

检查二分搜索是否找到了有用的结果。

![6](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-6)

初始化候选值列表。

![7](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-7)

使用二分搜索结果开始爬山。

![8](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-8)

查看使用此 `k` 值是否存在共同的 k-mer。

![9](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-9)

如果有，随机选择一个并添加到候选列表中。

![10](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-10)

如果没有共同的 k-mer，跳出循环。

![11](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-11)

选择长度最长的候选序列。

![12](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO6-12)

让用户知道没有答案。

虽然前面的代码有很多需要解释的地方，但我想重点强调对 `max()` 的调用。我之前展示过，这个函数会返回列表中的最大值。通常你可能会在数字列表上使用它：

```
>>> max([4, 2, 8, 1])
8
```

在前面的代码中，我想找到列表中最长的字符串。我可以使用 `map()` 将 `len()` 函数映射以找到它们的长度：

```
>>> seqs = ['A', 'CC', 'GGGG', 'TTT']
>>> list(map(len, seqs))
[1, 2, 4, 3]
```

这表明第三个序列 *GGGG* 是最长的。`max()` 函数接受一个可选的 `key` 参数，这是在比较之前应用于每个元素的函数。如果我使用 `len()` 函数，那么 `max()` 就能正确识别最长的序列：

```
>>> max(seqs, key=len)
'GGGG'
```

让我们看看我是如何修改 `binary_search()` 函数以满足我的需求的：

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

![1](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO7-1)

该函数接受另一个函数 `f` 以及低值和高值作为参数。

![2](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO7-2)

用 `k` 的最高值和最低值调用该函数。

![3](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO7-3)

找到 `k` 的中点值。

![4](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO7-4)

如果高值和低值都有结果，返回最大的 `k`。

![5](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO7-5)

如果高 `k` 没有找到结果但低值有，递归调用函数在较低的 `k` 值中搜索。

![6](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO7-6)

如果低 `k` 没有找到结果但高值有，递归调用函数在较高的 `k` 值中搜索。

![7](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO7-7)

返回 -1 表示未找到该值。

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

![1](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO8-1)

这些是我一直在使用的序列，它们有三个共同的 2-mer。

![2](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO8-2)

定义一个函数来查找第一组序列中的 k-mer。

![3](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO8-3)

搜索找到 `k` 为 2，这是正确的答案。
```


 
 ![4](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO8-4)

与之前相同的序列，但现在包含一个共享的 3-mer。

![5](img/#ch10.xhtml_co_finding_the_longest_shared_subsequence__finding_k_mers__writing_and_functions__and_using_binary_search_CO8-5)

搜索发现 `k` 为 3。

与之前的二分搜索不同，我的版本不（一定）会返回*精确*答案，而只是一个合理的起点。如果对于任何大小的 `k` 都没有共享序列，那么我会让用户知道：

```
$ ./solution2_binary_search.py tests/inputs/none.fa
No common subsequence.
```

如果存在共享子序列，这个版本的运行速度会显著加快——可能快达 28 倍。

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
   28.24 ± 0.79 times faster than './solution1_kmers_functional.py tests/inputs/2.fa'
```

当我从最大 `k` 值开始向下遍历时，我是在所有可能的值中进行*线性*搜索。这意味着搜索时间会随着数值数量 `n` 成比例（线性）增长。相比之下，二分搜索的增长速率为 log `n`。使用*大 O*表示法来讨论算法的运行时增长是很常见的，因此你可能会看到二分搜索被描述为 O(log `n`)，而线性搜索是 O(`n`)——这要差得多，非常差。

### 深入探索

* 与第 9 章中的建议一样，添加一个汉明距离选项，允许在确定共享 k-mer 时存在指定数量的差异。

### 回顾

* K-mer 可用于寻找序列的保守区域。
* 列表的列表可以使用 `itertools.chain()` 合并为单个列表。
* 二分搜索可用于在已排序的值中查找值，比线性遍历列表更快。
* 爬山法是一种最大化函数输入的方法。
* `min()` 和 `max()` 的 `key` 选项是一个函数，在比较值之前应用于这些值。

## 第 11 章 寻找蛋白质基序：获取数据和使用正则表达式

我们现在已经花了相当多的时间来寻找序列基序。如[罗莎琳德 MPRT 挑战](http://rosalind.info/problems/mprt/)中所述，蛋白质中共享或保守的序列意味着共享的功能。在这个练习中，我需要识别包含 N-糖基化基序的蛋白质序列。程序的输入是一个蛋白质 ID 列表，用于从 [UniProt 网站](https://www.uniprot.org/)下载序列。在演示如何手动和编程下载数据之后，我将展示如何使用正则表达式以及编写手动解决方案来找到该基序。

你将学到：

* 如何从互联网获取数据
* 如何编写正则表达式来寻找 N-糖基化基序
* 如何手动寻找 N-糖基化基序

#### 入门

本程序的所有代码和测试都位于 *11_mprt* 目录中。首先，将第一个解决方案复制到程序 `mprt.py`：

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

![1](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO1-1)

必需的位置参数是一个蛋白质 ID 文件。

![2](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO1-2)

可选的下载目录名称默认为 *fasta*。

输入文件将列出蛋白质 ID，每行一个。示例中提供的蛋白质 ID 构成了第一个测试输入文件：

```
$ cat tests/inputs/1.txt
A2Z669
B5ZC00
P07204_TRBM_HUMAN
P20840_SAG1_YEAST
```

使用此文件作为参数运行程序。程序的输出列出每个包含 N-糖基化基序的蛋白质 ID 以及可以找到它的位置：

```
$ ./mprt.py tests/inputs/1.txt
B5ZC00
85 118 142 306 395
P07204_TRBM_HUMAN
47 115 116 382 409
P20840_SAG1_YEAST
79 109 135 248 306 348 364 402 485 501 614
```

程序第一次运行时，会获取每个蛋白质 ID 的序列数据，并将 FASTA 文件写入指定的下载目录。后续使用这些蛋白质 ID 的运行会更快，因为将使用缓存的数据，除非你删除下载目录，例如，通过使用 `make clean` 目标。

运行上述命令后，你应该会看到默认的 *fasta* 目录已创建。在里面你应该能找到四个 FASTA 文件。某些记录的标题相当长。我在这里将它们换行显示，以免换行，但实际标题必须在一行上：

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

运行 `make test` 查看你的程序应该通过哪些测试。准备好后，从头开始创建程序：

```
$ new.py -fp 'Find locations of N-glycosylation motif' mprt.py
Done, see new script "mprt.py".
```

你应该定义一个位置文件参数和一个可选的下载目录作为程序的参数：

```python
class Args(NamedTuple):
    file: TextIO 
    download_dir: str 

def get_args() -> Args:
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Find location of N-glycosylation motif',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        help='Input text file of UniProt IDs',
                        metavar='FILE',
                        type=argparse.FileType('rt')) 

    parser.add_argument('-d',
                        '--download_dir',
                        help='Directory for downloads',
                        metavar='DIR',
                        type=str,
                        default='fasta') 

    args = parser.parse_args()

    return Args(args.file, args.download_dir)
```

![1](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO2-1)

`file` 应该是一个文件句柄。

![2](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO2-2)

`download_dir` 将是一个字符串。

![3](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO2-3)


 
确保参数是一个可读文本文件。

![4](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO2-4)

我总是为选项设置合理的默认值。

确保你的程序可以创建用法说明，然后开始从文件中打印蛋白质 ID。每个 ID 以换行符结尾，因此我将使用 `str.rstrip()`（*右侧去除*）方法去除右侧的任何空白字符：

```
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

如果你运行 `pytest`，你应该通过前三个测试，但第四个会失败。如果你觉得自己已经有足够的信息继续，欢迎完成这个程序。如果你想要更多指导，请继续阅读。

#### 在命令行下载序列文件

首要任务是获取蛋白质序列。每个蛋白质的 UniProt 信息可以通过将蛋白质 ID 代入 URL（统一资源定位符）*http://www.uniprot.org/uniprot/{uniprot_id}* 来找到。我将修改程序改为打印这个字符串：

```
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

将第一个 URL 粘贴到你的网页浏览器中并检查页面。这里有丰富的数据，都是人类可读的格式。向下滚动到序列部分，你应该看到 203 个氨基酸。如果要解析这个页面来提取序列，那将是非常糟糕的。幸运的是，我可以在 URL 末尾添加 *.fasta* 来获取该序列的 FASTA 文件。

在我展示如何使用 Python 下载序列之前，我认为你应该知道如何使用命令行工具来完成这件事，因为你会发现这是一项非常有用的技能。从命令行，你可以使用 `curl` 命令（你可能需要安装）来下载序列。默认情况下，这会将文件内容打印到 `STDOUT`：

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

你也可以使用 `wget`（*web get*，也可能需要安装）命令来下载序列文件，如下所示。

```
$ wget https://www.uniprot.org/uniprot/A2Z669.fasta
```

无论你使用哪种工具，你现在应该有一个名为 *A2Z669.fasta* 的文件，其中包含序列数据：

```
$ cat A2Z669.fasta
>sp|A2Z669|CSPLT_ORYSI CASP-like protein 5A2 OS=Oryza sativa subsp.
 indica OX=39946 GN=OsI_33147 PE=3 SV=1
MRASRPVVHPVEAPPPAALAVAAAAVAVEAGVGAGGGAAAHGGENAQPRGVRMKDPPGAP
GTPGGLGLRLVQAFFAAAALAVMASTDDFPSVSAFCYLVAAAILQCLWSLSLAVVDIYAL
LVKRSLRNPQAVCIFTIGDGITGTLTLGAACASAGITVLIGNDLNICANNHCASFETATA
MAFISWFALAPSCVLNFWSMASR
```

你可以通过编写一个 `bash` 脚本来自动化这个过程：

```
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

![1](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-1)

Shebang（`#!`）应该使用 `env`（环境）来查找 `bash`。

![2](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-2)

检查参数数量（`$#`）是否为 1。

![3](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-3)

使用程序的基本名称（`$0`）打印用法说明。

![4](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-4)

以非零值退出。

![5](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-5)

将输出目录定义为 *fasta*。注意在 `bash` 中，变量赋值时 `=` 周围不能有空格。

![6](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-6)

如果输出目录不存在，则创建它。

![7](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-7)

从文件中读取每一行到 `PROT_ID` 变量中。

![8](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-8)

打印当前蛋白质 ID，让用户知道正在处理中。

![9](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-9)

在双引号内使用变量插值来构建 URL。

![10](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-10)

通过组合输出目录和蛋白质 ID 来构建输出文件名。

![11](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-11)

使用 `-q`（安静）标志调用 `wget`，将 URL 获取到输出文件中。

![12](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-12)

这从第一个位置参数（`$1`）读取每一行，即输入文件名。

![13](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO3-13)

让用户知道程序已完成，以及在哪里可以找到输出。

我可以这样运行它：

```
$ ./fetch_fasta.sh tests/inputs/1.txt
A2Z669
B5ZC00
P07204_TRBM_HUMAN
P20840_SAG1_YEAST
Done, see output in "fasta".
```

现在应该有一个 *fasta* 目录，包含四个 FASTA 文件。编写 `mprt.py` 程序的一种方式是先用类似这样的方法获取所有输入文件，然后将 FASTA 文件作为参数提供。这是生物信息学中非常常见的模式，编写这样的 shell 脚本是记录你如何为分析检索数据的好方法。确保你总是将这样的程序提交到你的源代码仓库，并考虑添加一个名为 *fasta* 的 Makefile 目标，该目标左对齐，后跟冒号，命令在下一行用单个制表符缩进：

```
fasta:
	./fetch_fasta.sh tests/inputs/1.txt
```

现在你应该能够运行 `make fasta` 来自动化获取数据的过程。通过编写程序来接受输入文件作为参数，而不是硬编码，我可以使用这个程序和多个 Makefile 目标来自动化下载多个不同数据集的过程。可重复性万岁。

#### 用 Python 下载序列文件

我现在将把这个 `bash` 工具翻译成 Python。正如你从上面的程序中看到的，获取每个序列文件涉及几个步骤。我不想让这成为 `main()` 的一部分，因为它会使程序变得杂乱，所以我会为此编写一个函数：


 
 ```
def fetch_fasta(fh: TextIO, fasta_dir: str) -> List[str]: 
    """ Fetch the FASTA files into the download directory """

    return [] 
```

![1](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO4-1)

该函数将接受一个蛋白质 ID 的文件句柄和一个下载目录名称，并返回已下载文件的列表。请确保在导入中添加 `typing.List`。

![2](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO4-2)

目前先返回一个空列表。

我想这样调用它：

```
def main() -> None:
    args = get_args()
    files = fetch_fasta(args.file, args.download_dir)
    print('\n'.join(files))
```

运行你的程序，确保它能编译并通过且不输出任何内容。现在添加以下 Python 代码来获取序列。你需要导入 `os`、`sys` 和 [`requests`](https://requests.readthedocs.io/en/master/)，这是一个用于发起网络请求的库：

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

![1](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-1)

如果输出目录不存在，则创建它。

![2](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-2)

初始化要返回的文件名列表。

![3](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-3)

从文件中读取每个蛋白质 ID。

![4](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-4)

通过组合输出目录和蛋白质 ID 来构造输出文件名。

![5](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-5)

检查文件是否已经存在。

![6](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-6)

构造 FASTA 文件的 URL。

![7](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-7)

对文件发起 `GET` 请求。

![8](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-8)

响应码 200 表示成功。

![9](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-9)

将响应的文本写入输出文件。

![10](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-10)

向 `STDERR` 打印警告，提示无法获取该文件。

![11](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-11)

跳至下一次迭代。

![12](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-12)

将该文件追加到返回列表中。

![13](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO5-13)

返回现在本地已存在的文件。

该逻辑与 `bash` 程序几乎完全一致。如果你再次运行程序，应该会看到一个 `fasta` 目录，里面有四个文件，并且程序会打印已下载文件的名称：

```
$ childrens/inputs/1.txt
fasta/A2Z669.fasta
fasta/B5ZC00.fasta
fasta/P07204_TRBM_HUMAN.fasta
fasta/P20840_SAG1_YEAST.fasta
```

#### 编写正则表达式来查找基序

Rosalind 页面指出：

> 为了涵盖其不同形式的存在，蛋白质基序用一种简写表示：`[XY]` 表示 *X 或 Y*，而 `{X}` 表示 *除 X 以外的任何氨基酸*。例如，N-糖基化基序写作 `N{P}[ST]{P}`。

[Prosite 网站](https://prosite.expasy.org/)是一个蛋白质结构域、家族和功能位点的数据库。[N-糖基化基序的详细信息](https://prosite.expasy.org/PDOC00001)展示了类似的 *共有模式* 约定 `N-{P}-[ST]-{P}`。这两种模式都与图 11-1 所示的正则表达式非常接近。

![fig 11.1 re](img/fig_11.1_re.png)

###### 图 11-1. N-糖基化蛋白质基序的正则表达式。

在正则表达式中，`N` 表示字面字符 *N*。`[ST]` 是一个字符类，表示字符 *S* 或 *T*。这与我在第 5 章中编写的正则表达式 `[GC]` 相同，用于查找 *G* 或 *C*。`[^P]` 是一个 *否定* 字符类，这意味着它将匹配 *不是 P* 的任何字符。

有些人（好吧，主要是我）喜欢用有限状态机（FSM）的符号来表示正则表达式，如图 11-2 所示。想象模式从左侧进入。它首先需要找到字母 *N* 才能进入下一步。接下来可以是任何不是字母 *P* 的字符。之后，图中有两条通过字母 *S* 或 *T* 的替代路径，这两条路径后面都必须跟着一个非 P 字符。如果模式到达双圆圈，则匹配成功。

![fig 11.2 fsm](img/fig_11.2_fsm.png)

###### 图 11-2. 用于识别 N-糖基化基序的有限状态机（FSM）的图形表示。

在第 8 章中，我指出了使用正则表达式查找重叠文本时的问题。第一个测试文件中没有这种情况，但我用来解决问题的另一个数据集确实有两个重叠的基序。让我在 REPL 中演示一下：

```
>>> import re
>>> regex = re.compile('N[^P][ST][^P]')
```

### 注意

我在这里使用 `re.compile()` 函数来强制正则表达式引擎解析模式并创建执行匹配所需的内部代码。这类似于 C 等编译型语言如何使用人类可以编辑和阅读的源代码生成计算机可以直接执行的机器代码。当你使用 `re.compile()` 时，这种转换只发生一次，而像 `re.search()` 这样的函数必须在每次调用时重新编译正则表达式。

以下是蛋白质序列 *P07204_TRBM_HUMAN* 的相关部分，该模式在第一和第二个位置都开始出现（见图 11-3）。`re.findall()` 函数显示只找到了从第一个位置开始的模式：

```
>>> seq = 'NNTSYS'
>>> regex.findall(seq)
['NNTS']
```

![fig 11.3 overlap](img/fig_11.3_overlap.png)

###### 图 11-3. 该序列包含两个重叠的基序副本。

与第 8 章一样，解决方案是将正则表达式包装在先行断言中，而先行断言本身需要包装在捕获括号中：

```
>>> regex = re.compile('(?=(N[^P][ST][^P]))')
>>> regex.findall(seq)
['NNTS', 'NTSY']
```

我需要知道匹配的位置，这可以通过 `re.finditer()` 获得。这将返回一个 `re.Match` 对象的列表，每个对象都有一个 `match.start()` 函数，该函数返回匹配起始位置的从零开始的索引。我需要加一以使用基于 1 的计数来报告位置：

```
>>> [match.start() + 1 for match in regex.finditer(seq)]
[1, 2]
```


 
这应该足以让你解决剩下的问题。继续编写代码，直到通过所有测试。务必从 Rosalind 网站下载数据集，并验证解决方案给出的答案也能通过那里的测试。看看你是否还能写出不使用正则表达式的版本。回去学习 FSM 模型，并思考如何在 Python 中表达这些思想。

### 解决方案

我将给出两种变体来解决这个问题。第一种使用正则表达式来查找基序，第二种则设想在一个可怕的、荒凉的知识荒漠中如何解决问题——在那里正则表达式不存在。

#### 解决方案 1：使用正则表达式

以下是我使用正则表达式的最终解决方案。确保为此导入 `re` 和 `Bio.SeqIO`：

```
def main():
    args = get_args()
    files = fetch_fasta(args.file, args.download_dir) 
    regex = re.compile('(?=(N[^P][ST][^P]))') 

    for file in files: 
        prot_id, _ = os.path.splitext(os.path.basename(file)) 
        if recs := list(SeqIO.parse(file, 'fasta')): 
            if matches := list(regex.finditer(str(recs[0].seq))): 
                print(prot_id) 
                print(*[match.start() + 1 for match in matches]) 
```

获取给定文件中蛋白质 ID 的序列文件。将文件放入指定的下载目录。

编译用于 N-糖基化基序的正则表达式。

遍历这些文件。

从文件的基本名称中获取蛋白质 ID，并去掉文件扩展名。

尝试从 FASTA 文件中检索序列记录。应该只有一个。

将第一个记录的序列从 `Seq` 强制转换为 `str`，然后尝试查找基序的所有匹配项。

打印蛋白质 ID。

打印所有匹配项，修正为 1-based 计数 

 
我知道前两个 k-mer 应该匹配，事实也确实如此：

```
>>> for i, kmer in enumerate(find_kmers(seq, 4)):
...   kmer[0] == 'N' and kmer[1] != 'P' and kmer[2] in 'ST' and kmer[3] != 'P'
...
True
True
False
```

虽然有效，但这很繁琐。我至少希望把这段代码隐藏在一个函数里：

```
def is_match(s: str) -> bool:
    return s[0] == 'N' and s[1] != 'P' and s[2] in 'ST' and s[3] != 'P'
```

这让代码可读性大大提高：

```
>>> for i, kmer in enumerate(find_kmers(seq, 4)):
...     print(i, kmer, is_match(kmer))
...
0 NNTS True
1 NTSY True
2 TSYS False
```

我只想要匹配的 k-mer。我可以用一个带守卫条件的 if 表达式来写，这在第 5 章和第 6 章中展示过：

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

我只想要每个元组的第一个元素，所以我可以用 `map()` 来选择它们：

```
>>> matches = starfilter(lambda i, s: is_match(s), kmers)
>>> list(map(lambda t: t[0], matches))
[0, 1]
```

顺便一提，Haskell 大量使用元组，因此在 prelude 中包含了两个方便的函数，`fst()` 用于获取 2-元组的第一个元素，`snd()` 用于获取第二个。确保为此代码导入 `typing.Tuple`：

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

注意，如果我尝试使用之前展示过几次的 `filter()`/`starmap()` 技术，会有一个非常微妙的 bug：

```
>>> from itertools import starmap
>>> list(filter(None, starmap(lambda i, s: i if is_match(s) else None, kmers)))
[1]
```

它只返回第二个匹配。为什么呢？这是因为使用 `None` 作为 `filter()` 的谓词。根据 `help(filter)`，*如果 function 为 None，则返回为 true 的项*。在第 1 章中，我介绍了 truthy 和 falsey 的概念。布尔值 `True` 和 `False` 实际上分别由整数值 1 和 0 表示；因此，实际的数字 0（无论是 `int` 还是 `float`）技术上都是 `False`，这意味着任何非零数字都不是 `False`，或者说，是 truthy 的。Python 会在布尔上下文中评估许多数据类型，以判断它们是 truthy 还是 falsey。空字符串、列表和字典都是 falsey 的，因此这些类型的任何非空实例都是 truthy 的。

在这种情况下，使用 `None` 作为 `filter()` 的谓词会导致它移除数字 0：

```
>>> list(filter(None, [1, 0, 2]))
[1, 2]
```

### 注意

我从 Perl 和 JavaScript 转向 Python，这两种语言也会在不同上下文中静默强制转换值，所以我对这种行为并不感到惊讶。如果你来自 C 或 Haskell 等类型更严格的语言，这可能会非常困扰。我经常觉得，如果你始终清楚自己在做什么，Python 是一种非常强大的语言。这是一个很高的门槛，所以在编写 Python 时，大量使用类型和测试是极其重要的。

最终，我觉得列表推导式最容易阅读。以下是我编写的手动识别蛋白质基序的函数：

```
def find_motif(text: str) -> List[int]:
    """ Find a pattern in some text """

    def is_match(s: str) -> bool: 
        return s[0] == 'N' and s[1] != 'P' and s[2] in 'ST' and s[3] != 'P'

    kmers = list(enumerate(find_kmers(text, 4))) 
    return [i for i, kmer in kmers if is_match(kmer)] 
```

![1](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO9-1)

手动识别 N-糖基化基序。

![2](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO9-2)

从文本中获取 4-mer 的位置和值。

![3](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO9-3)

选择匹配基序的 k-mer 的位置。

使用这个函数几乎与使用正则表达式相同，这正是将复杂性隐藏在函数背后的意义所在：

```
def main() -> None:
    args = get_args()
    files = fetch_fasta(args.file, args.download_dir)

    for file in files:
        prot_id, _ = os.path.splitext(os.path.basename(file))
        if recs := list(SeqIO.parse(file, 'fasta')):
            if matches := find_motif(str(recs[0].seq)): 
                pos = map(lambda p: p + 1, matches) 
                print('\n'.join([prot_id, ' '.join(map(str, pos))])) 
```

![1](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO10-1)

尝试查找与基序的任何匹配。

![2](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO10-2)

匹配结果是基于 0 的索引列表，因此每个加 1。

![3](img/#ch11.xhtml_co_finding_a_protein_motif__fetching_data_and_using_regular_expressions_CO10-3)

将整数值转换为字符串并用空格连接以打印。

虽然这有效，而且写起来很有趣（因人而异），但我不想使用或维护这段代码。希望这能让你感受到正则表达式为我们做了多少工作。正则表达式让我能够描述*想要什么*，而不是*如何得到它*。

### 深入探索

*   [真核生物线性基序](http://elm.eu.org/elms)数据库示例提供了正则表达式来查找定义蛋白质功能位点的基序。编写一个程序，在给定的一组 FASTA 文件中搜索任何模式的出现。

### 回顾

*   你可以使用 `curl` 和 `wget` 等命令行工具从互联网获取数据。有时为此类任务编写 shell 脚本是有意义的，有时使用 Python 等语言来编码更好。

*   正则表达式可以找到 N-糖基化基序，但需要将其包装在先行断言和捕获括号中以找到重叠匹配。

*   手动查找 N-糖基化基序是可能的，但并不容易。

*   当需要分离文件名和扩展名时，`os.path.splitext()` 很有用。

*   文件扩展名是约定俗成的，可能不可靠。

# 第 12 章. 从蛋白质推断 mRNA：列表的积与归约

如 [Rosalind MRNA 挑战](http://rosalind.info/problems/mrna/) 所述，本程序的目标是逆向工程所有可能产生给定蛋白质序列的 mRNA 字符串。我希望展示如何通过尝试生成特定模式可以匹配的所有字符串来扭转正则表达式的局面。我将展示如何创建数字和列表的积，以及如何*归约*任何值列表为单个值。

你将学到：

*   如何使用 `itertools.product()` 创建值的组合

*   如何使用 `functools.reduce()` 函数创建用于数字相乘的 `product()` 函数

*   如何使用 Python 的 `%` 取模运算符

*   什么是幺半群（monoid）

*   如何通过翻转键和值来反转字典

#### 开始

你应该在仓库的 *12_mrna* 目录中工作。首先将第一个解决方案复制到程序 `mrna.py`：

```
$ cd 12_mrna/
$ cp solution1_dict.py mrna.py
```

像往常一样，先查看用法：

```
$ ./mrna.py -h
usage: mrna.py [-h] [-m int] protein

Inferring mRNA from Protein

positional arguments:
  protein               Input protein or file 

optional arguments:
  -h, --help            show this help message and exit
  -m int, --modulo int  Modulo value (default: 1000000) 
```


 
 ![1](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO1-1)

必需的位置参数是一个蛋白质序列或包含蛋白质序列的文件。

![2](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO1-2)

modulo 选项默认为 1,000,000。

使用 Rosalind 示例 `MA` 运行程序，并验证它输出数字 12：

```
$ ./mrna.py MA
12
```

该程序还可以从输入文件中读取序列。第一个输入文件中的序列长度为 998 个残基，结果应为 `448832`：

```
$ ./mrna.py tests/inputs/1.txt
448832
```

使用你选择的任何其他输入运行程序，并执行测试。当你确信自己理解了程序应该如何工作时，重新开始：

```
$ new.py -fp 'Infer mRNA from Protein' mrna.py
Done, see new script "mrna.py".
```

按照用法说明定义参数。`protein` 可以是字符串或文件名，但我选择将参数建模为字符串。如果用户提供了文件，我将读取其内容并传递给程序，正如我最初在第 3 章中演示的那样：

```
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

![1](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO2-1)

必需的 protein 参数应该是一个字符串，也可能是文件名。

![2](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO2-2)

modulo 选项是一个整数，默认值为 1,000,000。

![3](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO2-5)

如果 protein 参数指定了一个现有文件，则从文件中读取蛋白质序列。

修改你的 `main()` 以打印蛋白质序列：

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

#### 创建列表的乘积

当输入为 `MA` 时，你的程序应该输出 `12`。这意味着什么？这是可能产生该蛋白质序列的 mRNA 字符串数量，如图 12.1 所示。氨基酸 `M` 由一个 mRNA 密码子序列（`AUG`）编码，而 `A` 有四个可能的密码子（`GCA`、`GCC`、`GCG`、`GCU`），终止密码子有三个（`UAA`、`UAG`、`UGA`）。这三组的乘积为 1 × 4 × 3 = 12。

![fig 12.1 ma](img/fig_12.1_ma.png)

###### 图 12-1. 所有可能产生蛋白质序列 MA 的密码子的乘积。

我可以在 REPL 中使用 `itertools.product()` 函数来创建密码子的笛卡尔积，从而生成这个列表：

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

这个乘积的长度为 12：

```
>>> len(combos)
12
```

随着输入蛋白质序列长度的增长，可能的组合数量将变得极其庞大，因此问题要求答案为这个原始数字对 1,000,000 取*模*。例如，第一个输入文件中 998 个氨基酸的蛋白质可能产生的组合数约为 8.98 × 10²⁹。取模运算返回一个数除以另一个数时的余数。例如，5 mod 2 = 1，因为 5 = (2 × 2) + 1。Python 有 `%` 运算符来计算取模：

```
>>> 5 % 2
1
```

那个 998 个氨基酸的蛋白质的答案是一个更合理的 448,832。

我在第 7 章展示的 `prot.py` 程序中有一个 RNA 密码子表，你可以用它来找到蛋白质字符串中每个残基的所有可能密码子。这些信息应该足以创建一个可行的解决方案。继续工作，直到你的程序通过所有测试。

### 解决方案

我将展示三个解决方案，它们主要在用于表示 RNA 翻译信息的字典结构上有所不同。

#### 解决方案 1：使用字典表示 RNA 密码子表

对于第一个解决方案，我使用第 7 章解决方案中的 RNA 密码子表来查找编码每个残基的密码子数量：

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

我想遍历蛋白质序列 `MA` 中的每个氨基酸以及终止密码子 `*`，以找到所有编码密码子：

```
>>> protein = 'MA'
>>> for aa in protein + '*':
...     print(aa, [c for c, res in c2aa.items() if res == aa])
...
M ['AUG']
A ['GCA', 'GCC', 'GCG', 'GCU']
* ['UAA', 'UAG', 'UGA']
```

前面代码中的列表推导式非常强大，它结合了 `map()` 和 `filter()` 操作，而我觉得后两者可读性差得多：

```
>>> for aa in protein + '*':
...   codons = map(lambda t: t[0], filter(lambda t: t[1] == aa, c2aa.items()))
...   print(aa, list(codons))
...
M ['AUG']
A ['GCA', 'GCC', 'GCG', 'GCU']
* ['UAA', 'UAG', 'UGA']
```

在引言中，我展示了密码子的实际组合，但我只需要给定残基的密码子*数量*：

```
>>> possible = [
...     len([c for c, res in codon_to_aa.items() if res == aa])
...     for aa in protein + '*'
... ]
>>>
>>> possible
[1, 4, 3]
```

答案是这些值的乘积。在第 5 章中，我展示了 Python 有一个内置的 `sum()` 函数，可以返回数字列表的加法结果：

```
>>> sum(possible)
8
```

这可能会让你相信也存在一个 `product()` 函数。可惜，并没有；不过，这给了我们讨论将一系列值*归约*为单个值的机会。这实际上就是 `sum()` 函数对数字 1、4 和 3 所做的操作。首先我将 1 + 4 得到 5，然后将 5 + 3 得到 8。如果我将 `+` 改为 `*`，那么就得到乘积，结果是 12，如图 12-2 所示。


 
 ![fig 12.2 reduce](img/fig_12.2_reduce.png)

###### 图 12-2. 使用加法和乘法对数字列表进行归约。

这就是对数值列表进行归约的核心思想，而 `functools.reduce()` 函数正是为此而设计的。这是另一个高阶函数，与 `filter()`、`map()` 以及我之前使用过的其他高阶函数类似，但有一个重要区别：`lambda` 函数将接收*两个*参数而非一个。文档中实际上展示了如何编写 `sum()`：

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

以下是我使用它的方式：

```
>>> from functools import reduce
>>> reduce(lambda x, y: x + y, possible)
8
```

要计算乘积，我可以将加法改为乘法：

```
>>> reduce(lambda x, y: x * y, possible)
12
```

我可以使用 `reduce()` 编写自己的 `product()` 函数：

```
def product(xs: List[int]) -> int:
    """ Return the product """

    return reduce(lambda x, y: x * y, xs, 1)
```

![1](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO3-1)

返回整数列表的乘积。

![2](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO3-2)

使用 `functools.reduce()` 函数逐步将数值相乘。

以下是我编写的测试：

```
def test_product() -> None:
    """ Test product """

    assert product([]) == 1
    assert product([4]) == 4
    assert product([1, 2, 3, 4]) == 24
```

最终答案是这些数字的乘积对给定参数取模的结果。以下是我将所有内容整合在一起的方式：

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
    print(product(possible) % args.modulo)
```

![1](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO4-1)

一个将 RNA 密码子编码为氨基酸的字典。

![2](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO4-2)

遍历蛋白质中的残基以及终止密码子，然后找出与给定氨基酸匹配的密码子数量。

![3](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO4-3)

计算可能性的乘积，并对给定值取模。

#### 方案 2：翻转键值

对于接下来的方案，我决定翻转 RNA 密码子字典的键和值，使得唯一的氨基酸成为键，而值则是密码子列表。了解如何像这样翻转字典是很实用的，但这仅在值唯一时才有效。例如，我可以创建一个查找表，将 `A` 或 `T` 等 DNA 碱基映射到它们的名称：

```
>>> base_to_name = dict(A='adenine', G='guanine', C='cytosine', T='thymine')
>>> base_to_name['A']
'adenine'
```

如果我想将其翻转，以便从名称查找碱基，我可以使用 `dict.items()` 获取键/值对：

```
>>> list(base_to_name.items())
[('A', 'adenine'), ('G', 'guanine'), ('C', 'cytosine'), ('T', 'thymine')]
```

然后通过 `reversed()` 用 `map()` 将它们翻转，最后将结果传递给 `dict()` 函数来创建字典：

```
>>> dict(map(reversed, base_to_name.items()))
{'adenine': 'A', 'guanine': 'G', 'cytosine': 'C', 'thymine': 'T'}
```

然而，如果我在第一个方案的 RNA 密码子表上尝试这样做，我会得到：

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

你可以看到，我遗漏了大部分密码子。只有 `M` 和 `W` 实际上只有一个密码子。其余的到哪里去了？在创建字典时，Python 会用最新的值覆盖该键的任何现有值。例如，在原始表中，`UUG` 是 `L` 的最后一个值，所以这就是最终保留的值。请记住这个翻转字典键/值的技巧，并确保值是唯一的。

顺便一提，如果我真的需要这样做，我会使用 `collections.defaultdict()`：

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

这是我在以下方案中使用的数据结构：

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
    print(product(possible) % args.modulo)
```

![1](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO5-1)

将字典表示为以残基为键、密码子为值的形式。


 
 ![2](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO5-2)

找出蛋白质序列中编码每种氨基酸的密码子数量，再加上终止密码子。

![3](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO5-3)

计算乘积并对模值取`mod`。

#### 解决方案 3：编码最小信息

前面的解决方案编码了比求解所需更多的信息。由于我只需要编码给定氨基酸的密码子*数量*，而不是实际的列表，因此我可以创建如下查找表：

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

使用`map()`可以更简洁地表达：

```
>>> list(map(codons.get, 'MA*'))
[1, 4, 3]
```

由此得到以下代码：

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

![1](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO6-1)

编码每种氨基酸的密码子数量。

![2](img/#ch12.xhtml_co_inferring_mrna_from_protein__products_and_reductions_of_lists_CO6-2)

找出输入序列的密码子组合乘积，并对模值取`mod`。

### 深入探索

从某种意义上说，我通过创建所有可能的匹配字符串，反转了正则表达式匹配的思路。也就是说，能够产生蛋白质`MA`的 12 种模式如下：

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

本质上，我可以尝试使用这些信息来创建一个统一的正则表达式。这可能不容易，甚至不可能实现，但这是一个可能帮助我们找到蛋白质基因组来源的想法。例如，前两个序列的最后一个碱基不同。`A`和`G`之间的交替可以用字符类`[AG]`表示：

```
 AUGGCAUAA
+ AUGGCAUAG
  ---------
  AUGGCAUA[AG]
```

你能编写一个工具，将多个正则表达式模式合并为一个吗？

### 回顾

*   `itertools.product()`将创建输入可迭代对象的笛卡尔积。

*   `functools.reduce()`是一个高阶函数，提供了一种将可迭代对象中逐对元素组合起来的方法。

*   Python 的`%`取模运算符将返回除法后的余数。

*   数字和字符串的同质列表可以在加法、乘法和连接等幺半群操作下归约为单个值。

*   具有唯一值的字典可以通过翻转键和值来反转。

## 第 13 章 定位限制酶切位点：使用、测试和共享代码

如[Rosalind REVP 挑战](http://rosalind.info/problems/revp/)所述，大多数限制酶靶点都是*反向回文*形式，即序列等于其反向互补序列。例如，DNA 序列`GCATGC`的反向互补序列就是其本身：

```
>>> from Bio import Seq
>>> Seq.reverse_complement('GCATGC') == 'GCATGC'
True
```

通常这些限制酶的长度在 4 到 12 个核苷酸之间。本练习的目标是找出 DNA 序列中每个推定限制酶的位置。解决这个问题的代码可能非常复杂，但清楚理解一些函数式编程技术有助于创建简短、优雅的解决方案。我将探索`map()`、`zip()`和`enumerate()`，以及许多经过测试的小型函数。

你将学到：

*   如何找到反向回文

*   如何创建模块来共享通用函数

*   关于`PYTHONPATH`环境变量

#### 入门

本练习的代码和测试位于*13_revp*目录中。首先将解决方案复制到程序`revp.py`：

```
$ cd 13_revp
$ cp solution1_zip_enumerate.py revp.py
```

查看用法：

```
$ ./revp.py -h
usage: revp.py [-h] FILE

定位限制酶切位点

位置参数：
  FILE        输入 FASTA 文件

可选参数：
  -h, --help  显示此帮助信息并退出
```

![1](img/#ch13.xhtml_co_location_restriction_sites__using__testing__and_sharing_code_CO1-1)

唯一的参数是一个单独的位置 FASTA 文件。

查看第一个测试输入文件。内容与 Rosalind 页面上的示例相同：

```
$ cat tests/inputs/1.fa
>Rosalind_24
TCAATGCATGCGGGTCTATATGCAT
```

使用此输入运行程序，并验证你看到与 Rosalind 页面上所示相同的预期输出：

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

运行测试以验证程序通过，然后重新开始：

```
$ new.py -fp 'Locating Restriction Sites' revp.py
Done, see new script "revp.py".
```

以下是定义程序参数的一种方式：

```
class Args(NamedTuple):
    file: TextIO 

# --------------------------------------------------
def get_args() -> Args:
    """ 获取命令行参数 """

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

![1](img/#ch13.xhtml_co_location_restriction_sites__using__testing__and_sharing_code_CO2-1)

唯一的参数是一个文件句柄。

![2](img/#ch13.xhtml_co_location_restriction_sites__using__testing__and_sharing_code_CO2-2)

定义一个必须是可读文本文件的参数。

让`main()`暂时打印输入文件名：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

手动验证程序将产生正确的用法、会拒绝无效文件，并会打印有效输入的名称：

```
$ ./revp.py tests/inputs/1.fa
tests/inputs/1.fa
```

运行`pytest`，你应该会发现你通过了前两个测试。现在你已经准备好编写程序的主体了。

#### 使用 k-mer 查找所有子序列

第一步是从 FASTA 输入文件中读取序列。我知道对于本练习，文件中只有一个记录，因此将整个文件读入内存是安全的。通常情况下，更明智的做法是将记录视为惰性流，依靠迭代器按需检索数据：

```
>>> from Bio import SeqIO
>>> fh = open('tests/inputs/1.fa')
>>> seqs = [str(rec.seq) for rec in SeqIO.parse(fh, 'fasta')]
>>> seqs
['TCAATGCATGCGGGTCTATATGCAT']
```

我需要找到所有长度在 4 到 12 个碱基之间的序列。这听起来又是 k-mer 的工作，因此我将再次引入第 9 章的`find_kmers()`函数：

```
>>> def find_kmers(seq, k):
...     n = len(seq) - k + 1
...     return [] if n < 1 else [seq[i:i + k] for i in range(n)]
...
```

我可以使用`range()`生成 4 到 12 之间的所有数字，记住结束位置不包含在内，因此我必须上到 13。由于每个`k`都有许多 k-mer，我将打印`k`的值以及找到的 k-mer 数量：


 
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

#### 查找所有反向互补序列

我在第 3 章展示了多种查找反向互补序列的方法，并得出结论认为`Bio.Seq.reverse_complement()`可能是最简便的方法。首先查找所有的 12-mer：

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

无论哪种方式，你都应该得到 12 个反向互补序列：

```
>>> revc
['CGCATGCATTGA', 'CCGCATGCATTG', 'CCCGCATGCATT', 'ACCCGCATGCAT',
 'GACCCGCATGCA', 'AGACCCGCATGC', 'TAGACCCGCATG', 'ATAGACCCGCAT',
 'TATAGACCCGCA', 'ATATAGACCCGC', 'CATATAGACCCG', 'GCATATAGACCC',
 'TGCATATAGACC', 'ATGCATATAGAC']
```

#### 整合所有内容

你现在应该已经具备了完成这个挑战所需的一切知识。首先，将所有 k-mer 与其反向互补序列配对，找出相同的那些，并打印它们的位置。你可以使用`for`循环遍历它们，或者考虑使用我们在第 6 章首次介绍的`zip()`函数来创建配对。这是一个有趣的挑战，我相信你在阅读我的版本之前就能想出一个可行的解决方案。

### 解决方案

我将展示三种查找限制性酶切位点的变体，这些方法越来越依赖函数来隐藏程序的复杂性。

#### 解决方案 1：使用 zip 和 enumerate 函数

在我的第一个解决方案中，我首先使用`zip()`将 k-mer 和反向互补序列配对。假设`k`为 4：

```
>>> seq = 'TCAATGCATGCGGGTCTATATGCAT'
>>> kmers = find_kmers(seq, 4)
>>> revc = list(map(Seq.reverse_complement, kmers))
>>> pairs = list(zip(kmers, revc))
```

我还需要知道配对的位置，这可以通过`enumerate()`获得。如果我检查这些配对，会发现其中一些（4、6、16、17 和 20）是相同的：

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

我可以使用带守卫条件的列表推导式来找出所有配对相同的位置：

```
>>> [pos + 1 for pos, pair in enumerate(pairs) if pair[0] == pair[1]]
[5, 7, 17, 18, 21]
```

在第 11 章中，我介绍了`fst()`和`snd()`函数，用于从 2 元组中获取第一个或第二个元素。我想在这里使用它们，这样就不需要对元组进行索引。我还一直在使用前几章的`find_kmers()`函数。看来是时候将这些函数放到一个单独的模块中，以便在需要时导入，而不是复制。

如果你查看`common.py`模块，你会看到这些函数及其测试。我可以运行`pytest`来确保它们全部通过：

```
$ pytest -v common.py
============================= test session starts ==============================
...

common.py::test_fst PASSED                                               [ 33%]
common.py::test_snd PASSED                                               [ 66%]
common.py::test_find_kmers PASSED                                        [100%]

============================== 3 passed in 0.01s ===============================
```

由于`common.py`在当前目录中，我可以从中导入任何我需要的函数：

```
>>> from common import fst, snd
>>> [pos + 1 for pos, pair in enumerate(pairs) if fst(pair) == snd(pair)]
[5, 7, 17, 18, 21]
```

以下是我如何在第一个解决方案中整合这些想法：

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

使用`:=`将列表推导式赋值给`seqs`，然后让`if`判断结果是否为真值。这确保我至少有一个序列。

获取第一个序列。

遍历`k`的所有值。

查找此`k`对应的 k-mer。

查找 k-mer 的反向互补序列。

遍历 k-mer/反向互补序列配对的位置和配对。

检查配对的第一个元素是否与第二个元素相同。

打印位置加 1（以修正基于 0 的索引）和序列大小`k`。

从技术上讲，不一定需要让用户知道没有序列，但如果你碰巧解析了一个空文件，这样做是件好事。

#### 解决方案 2：使用 operator.eq 函数

虽然我喜欢`fst()`和`snd()`函数，并想强调如何共享模块和函数，但我在重复实现`operator.eq()`函数。我首次在第 6 章介绍这个模块是为了使用`operator.ne()`（不等于）函数，我还在其他地方使用了`operator.le()`（小于或等于）和`operator.add()`函数。

我可以像这样重写前面解决方案的一部分：

```
for pos, pair in enumerate(zip(kmers, revc)):
    if operator.eq(*pair): 
        print(pos + 1, k)
```

使用`==`运算符的函数版本来比较配对中的元素。注意需要使用`*`展开运算符将元组展开为两个值。

我更喜欢使用带守卫条件的列表推导式来压缩这段代码：

```
def main() -> None:
    args = get_args()

    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')]:
        seq = seqs[0]

        for k in range(4, 13):
            kmers = find_kmers(seq, k)
            revc = map(Seq.reverse_complement, kmers)
            pairs = enumerate(zip(kmers, revc))

            for pos in [pos + 1 for pos, pair in pairs if operator.eq(*pair)]: 
                print(pos, k)

    else:
        sys.exit(f'"{args.file.name}" contains no sequences.')
```


 
在等值比较时使用守卫，并修正列表推导式中的位置。

#### 解决方案 3：编写一个 `revp()` 函数

在最终的解决方案中，我最好编写一个 `revp()` 函数并创建一个测试。这将使程序更具可读性，也更容易将该函数移到类似 `common.py` 的模块中，以便在其他项目中共享。

像往常一样，我先设想函数的签名：

```
def revp(seq: str, k: int) -> List[int]: 
    """ Return positions of reverse palindromes """

    return [] 
```

我想传入一个序列和 `k` 的大小，然后返回一个列表，其中包含找到给定大小的反向回文的位置。

目前先返回空列表。

这是我编写的测试。注意，我决定该函数应将索引修正为基于 1 的计数：

```
def test_revp() -> None:
    """ Test revp """

    assert revp('CGCATGCATTGA", 4) == [3, 5]
    assert revp("CGCATGCATTGA", 5) == []
    assert revp("CGCATGCATTGA", 6) == [2, 4]
    assert revp("CGCATGCATTGA", 7) == []
    assert revp("CCCGCATGCATT", 4) == [5, 7]
    assert revp("CCCGCATGCATT", 5) == []
    assert revp("CCCGCATGCATT", 6) == [4, 6]
```

如果我将这些添加到我的 `revp.py` 程序中并运行 `pytest revp.py`，我会看到测试如预期般失败。现在我可以填充代码：

```
def revp(seq: str, k: int) -> List[int]:
    """ Return positions of reverse palindromes """

    kmers = find_kmers(seq, k)
    revc = map(Seq.reverse_complement, kmers)
    pairs = enumerate(zip(kmers, revc))
    return [pos + 1 for pos, pair in pairs if operator.eq(*pair)]
```

如果我再次运行 `pytest`，应该会看到测试通过。`main()` 函数变得更加可读：

```
def main() -> None:
    args = get_args()

    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')]:
        seq = seqs[0]
        for k in range(4, 13): 
            for pos in revp(seq, k): 
                print(pos, k) 
    else:
        sys.exit(f'"{args.file.name}" contains no sequences.')
```

遍历 `k` 的每个值。

遍历序列中找到的大小为 `k` 的每个反向回文。

打印反向回文的位置和大小。

注意，可以在列表推导式中使用多个迭代器。我可以将两个 `for` 循环合并为一个，如下所示：

```
for k, pos in [(k, pos) for k in range(4, 13) for pos in revp(seq, k)]: 
    print(pos, k)
```

首先迭代 `k` 值，然后用这些值来迭代 `revp()` 的值，将两者作为元组返回。

我可能不会使用这种结构。这让我想起我的老同事 Joe，他开玩笑说：*如果它很难写，那它就应该很难读！*

#### 测试程序

我想花点时间看看 `tests/revp_test.py` 中的集成测试。前两个测试总是相同的，检查预期程序是否存在，以及程序在请求时是否会生成一些 `usage` 语句。对于像这个接受文件作为输入的程序，我会包含一个测试来验证程序拒绝无效文件。我通常会挑战其他输入，比如在期望整数时传递字符串，以确保参数被拒绝。

在检查了程序的所有参数都经过验证之后，我开始传递良好的输入值，以查看程序是否按预期工作。这要求我使用有效的、已知的输入，并验证程序产生正确、预期的输出。在这种情况下，我使用 `tests/inputs` 目录中的文件对输入和输出进行编码。例如，输入文件 `1.fa` 的预期输出可以在 `1.fa.out` 中找到：

```
$ ls tests/inputs/
1.fa      1.fa.out  2.fa      2.fa.out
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

第二个输入文件明显比第一个大。这在 Rosalind 问题中很常见，因此试图将输入和输出值作为字面字符串包含在测试程序中会很丑陋。第二个文件的预期输出有 70 行。

在 `tests/revp_test.py` 中，我写了一个 `run()` 辅助函数，它接受输入文件的名称，读取预期的输出文件名，并使用输入运行程序以检查输出：

```
def run(file: str) -> None: 
    """ Run the test """

    expected_file = file + '.out' 
    assert os.path.isfile(expected_file) 

    rv, out = getstatusoutput(f'{PRG} {file}') 
    assert rv == 0 

    expected = set(open(expected_file).read().splitlines()) 
    assert set(out.splitlines()) == expected 
```

该函数接受输入文件的名称。

输出文件是输入文件的名称加上 `.out`。

确保输出文件存在。

使用输入文件运行程序，获取返回值和 `STDOUT`。

确保程序报告运行成功。

读取预期输出文件，按行拆分内容，并创建结果字符串的集合

将程序的输出按行拆分并创建一个集合，以便与预期结果进行比较。集合允许我忽略行的顺序。

这简化了测试。注意，`INPUT*` 变量在测试的顶部声明：

```
def test_ok1() -> None:
    run(INPUT1)

def test_ok2() -> None:
    run(INPUT2)
```

我鼓励你花些时间阅读每个程序的 `*_test.py` 文件。我希望你能将测试集成到你的开发工作流中，我相信你可以从我的测试中找到大量可以复制的代码，这将为你节省时间。

#### 更进一步

- 编写一个能够识别英语回文的程序，例如 "A man, a plan, a canal — Panama!" 首先创建一个新的仓库。找到几个有趣的回文用于你的测试。务必提供一些不是回文的短语，并验证你的算法也能拒绝这些。将你的代码发布到互联网上，享受编写开源软件带来的名声、荣耀和利润。

### 回顾

- 你可以将函数放入模块中并在需要时导入它们，从而实现函数的复用。

- `PYTHONPATH` 环境变量指示 Python 在查找代码模块时应添加的目录。

## 第 14 章 寻找开放阅读框


 
这是我在本书中要解决的最后一个 Rosalind 挑战。目标是[找出所有可能的开放阅读框](http://rosalind.info/problems/orf/)（ORFs），需要考虑正向和反向互补链以及移码。我喜欢这个问题，因为它将之前许多挑战整合在了一起：读取 FASTA 文件、获取反向互补链、使用字符串切片、查找 k-mer、使用多重 for 循环/迭代、DNA 翻译以及正则表达式。

你将学到：

* 如何将序列截断为能被密码子大小整除的长度
* 如何使用 `str.find()` 和 `str.partition()` 函数
* 如何使用代码格式、注释和 Python 的隐式字符串连接来文档化正则表达式

#### 入门

本挑战的代码、测试和解决方案位于 `14_orf` 目录中。首先将第一个解决方案复制到程序 `orf.py`：

```
$ cd 14_orf/
$ cp solution1_iterate_set.py orf.py
```

如果你请求使用说明，会看到该程序接受一个位置参数，即 FASTA 格式的序列文件：

```
$ ./orf.py -h
usage: orf.py [-h] FILE

Open Reading Frames

positional arguments:
  FILE        Input FASTA file

optional arguments:
  -h, --help  show this help message and exit
```

第一个测试输入文件的内容与 Rosalind 页面上的示例相同。注意我在这里将序列文件换行了，但输入文件中是一行：

```
$ cat tests/inputs/1.fa
>Rosalind_99
AGCCATGTAGCTAACTCAGGTTACATGGGGATGACCCCGCGACTTGGATTAGAGTCTCTTTTGGAATAAG\
CCTGAATGATCCGAGTAGCATCTCAG
```

使用此输入文件运行程序并注意输出。ORF 的顺序不重要：

```
$ ./orf.py tests/inputs/1.fa
M
MGMTPRLGLESLLE
MLLGSFRLIPKETLIQVAGSSPCNLS
MTPRLGLESLLE
```

运行测试套件以确保程序通过测试。当你对程序应该如何工作感到满意时，重新开始：

```
$ new.py -fp 'Open Reading Frames' orf.py
Done, see new script "orf.py".
```

此时，你可能在定义单个位置文件参数方面不需要帮助，但这里是可以使用的代码：

```
class Args(NamedTuple):
    file: TextIO

# --------------------------------------------------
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

![1](img/#ch14.xhtml_co_finding_open_reading_frames_CO1-1)

定义一个必须是可读文本文件的位置参数。

修改 `main()` 以打印传入的文件名：

```
def main() -> None:
    args = get_args()
    print(args.file.name)
```

验证程序会打印使用说明、拒绝错误文件，并为有效参数打印文件名：

```
$ ./orf.py tests/inputs/1.fa
tests/inputs/1.fa
```

此时，你的程序应该通过前三个测试。接下来我将讨论如何让程序查找 ORF。

#### 在每个移码中翻译蛋白质

写一点伪代码来帮助勾勒出需要发生的事情可能会有所帮助：

```
def main() -> None:
    args = get_args()

    # If there are DNA sequences in 文件:
        # Transcribe the first sequence from DNA to RNA
        # Iterate using the forward and reverse complement of the RNA:
            # Iterate through 0, 1, 2 for frame shifts in this sequence:
                # Translate the frame-shifted RNA into a protein sequence
                # Try to find the ORFs in this protein sequence
    # Else
        # Let the user know the file has no sequences
```

我可以从第 13 章借用代码，使用 `Bio.SeqIO` 读取序列：

```
def main() -> None:
    args = get_args()

    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')]: 
        seq = seqs[0] 
        print(seq)
    else:
        sys.exit(f'"{args.file.name}" contains no sequences.') 
```

![1](img/#ch14.xhtml_co_finding_open_reading_frames_CO2-1)

使用列表推导式从文件中读取所有序列。如果没有返回任何序列，`if` 将评估一个空列表，其值为假。

![2](img/#ch14.xhtml_co_finding_open_reading_frames_CO2-2)

文件中应该只有一个序列，所以获取第一个。

![3](img/#ch14.xhtml_co_finding_open_reading_frames_CO2-3)

`sys.exit()` 函数会将消息打印到 `STDERR`，然后以非零值退出程序以指示错误。

我可以运行程序来验证这是否有效：

```
$ ./orf.py tests/inputs/1.fa
AGCCATGTAGCTAACTCAGGTTACATGGGGATGACCCCGCGACTTGGATTAGAGTCTCTTTTGGA\
ATAAGCCTGAATGATCCGAGTAGCATCTCAG
```

有一个 `empty.fa` 文件可以用来确保程序打印错误：

```
$ ./solution1_iterate_set.py tests/inputs/empty.fa
"tests/inputs/empty.fa" contains no sequences.
```

我需要将其转录为 RNA，这涉及将所有 T 改为 U。我让你使用第 2 章中你喜欢的任何解决方案，只要你的程序现在可以打印出以下内容：

```
$ ./orf.py tests/inputs/1.fa
AGCCAUGUAGCUAACUCAGGUUACAUGGGGAUGACCCCGCGACUUGGAUUAGAGUCUCUUUUGGA\
AUAAGCCUGAAUGAUCCGAGUAGCAUCUCAG
```

接下来，参考第 3 章，让你的程序打印该序列的正向和反向互补链：

```
$ ./orf.py tests/inputs/1.fa
AGCCAUGUAGCUAACUCAGGUUACAUGGGGAUGACCCCGCGACUUGGAUUAGAGUCUCUUUUGGA\
AUAAGCCUGAAUGAUCCGAGUAGCAUCUCAG
CUGAGAUGCUACUCGGAUCAUUCAGGCUUAUUCCAAAAGAGACUCUAAUCCAAGUCGCGGGGUCA\
UCCCCAUGUAACCUGAGUUAGCUACAUGGCU
```

为了实现移码，你可以使用字符串切片从第 0^(th)、1^(st) 和 2^(nd) 个字符开始读取这些序列。参考第 7 章，找到可以将此 RNA 片段翻译成蛋白质序列的代码。如果你使用 Biopython 翻译 RNA 片段，可能会遇到警告 `Partial codon, len(sequence) not a multiple of three. Explicitly trim the sequence or add trailing N before translation. This may become an error in the future`。创建一个函数来将序列截断为能被某个值整除的最近长度可能会有所帮助：

```
def truncate(seq: str, k: int) -> str:
    """ Truncate a sequence to even division by k """

    return ''
```

图 14-1 展示了在字符串 `0123456789` 中进行移码并将每个结果截断为能被 3 整除的长度的结果。

![fig 14.1 truncate](img/fig_14.1_truncate.png)

###### 图 14-1. 将各种移码截断为能被密码子大小 3 整除的长度。

这里有一个你可以使用的测试：

```
def test_truncate() -> None:
    """ Test truncate """

    seq = '0123456789'
    assert truncate(seq, 3) == '012345678'
    assert truncate(seq[1:], 3) == '123456789'
    assert truncate(seq[2:], 3) == '234567'
```

你的程序现在应该能够打印 RNA 的正向和反向互补链的三个移码的蛋白质翻译，如下所示：

```
$ ./orf.py tests/inputs/1.fa
SHVANSGYMGMTPRLGLESLLE*A*MIRVASQ
AM*LTQVTWG*PRDLD*SLFWNKPE*SE*HL
PCS*LRLHGDDPATWIRVSFGISLNDPSSIS
LRCYSDHSGLFQKRL*SKSRGHPHVT*VSYMA
*DATRIIQAYSKRDSNPSRGVIPM*PELATW
EMLLGSFRLIPKETLIQVAGSSPCNLS*LHG
```

#### 在蛋白质序列中查找 ORF

现在程序可以找到 RNA 每个移码的所有蛋白质序列了，是时候在蛋白质中寻找开放阅读框了。你的代码需要考虑从每个起始密码子 `M` 到第一个后续终止密码子之间的每个区间。例如，图 14-2 显示氨基酸序列 `MAMAPR**` 包含两个起始密码子和一个终止密码子，因此有两个可能的蛋白质 `MAMAPR` 和 `MAPR`。


 
 ![fig 14.2 2orfs](img/fig_14.2_2orfs.png)

###### 图 14-2. 蛋白质序列 MAMAPR* 有两个重叠的开放阅读框。

我决定编写一个名为 `find_orfs()` 的函数，该函数接受一个氨基酸字符串并返回一个 ORF 列表：

```
defCollections: 
    """ 在 AA 序列中查找 ORF """

    return [] 
```

![1](img/#ch14.xhtml_co_finding_open_reading_frames_CO3-1)

该函数接受一个氨基酸字符串，并返回可能的蛋白质字符串列表。

![2](img/#ch14.xhtml_co_finding_open_reading_frames_CO3-2)

目前，返回空列表。

这是该函数的一个测试。如果你能实现通过此测试的 `find_orfs()`，那么你应该能够通过集成测试：

```
def test_find_orfs() -> None:
    """ 测试 find_orfs """

    assert find_orfs('') == [] 
    assert find_orfs('M') == [] 
    assert find_orfs('*') == [] 
    assert find_orfs('M*') == ['M'] 
    assert find_orfs('MAMAPR*') == ['MAMAPR', 'MAPR'] 
    assert find_orfs('MAMAPR*M') == ['MAMAPR', 'MAPR'] 
    assert find_orfs('MAMAPR*MP*') == ['MAMAPR', 'MAPR', 'MP'] 
```

![1](img/#ch14.xhtml_co_finding_open_reading_frames_CO4-1)

空字符串不应产生任何 ORF。

![2](img/#ch14.xhtml_co_finding_open_reading_frames_CO4-2)

单个起始密码子没有终止密码子不应产生任何 ORF。

![3](img/#ch14.xhtml_co_finding_open_reading_frames_CO4-3)

单个终止密码子前面没有起始密码子不应产生任何 ORF。

![4](img/#ch14.xhtml_co_finding_open_reading_frames_CO4-4)

即使没有中间碱基在终止密码子之前，函数也应返回起始密码子。

![5](img/#ch14.xhtml_co_finding_open_reading_frames_CO4-5)

该序列包含两个 ORF。

![6](img/#ch14.xhtml_co_finding_open_reading_frames_CO4-6)

该序列也只包含两个 ORF。

![7](img/#ch14.xhtml_co_finding_open_reading_frames_CO4-7)

该序列在两个独立区域包含三个 ORF。

一旦你能找到每个 RNA 序列中的所有 ORF，你应该将它们收集到一个不同的列表中。我建议你使用 `set()` 来实现。虽然我的解决方案按排序顺序打印 ORF，但测试并不要求这样做。

你的解决方案将结合许多你已经学到的技能。编写较长程序的技能在于组合你理解并测试过的小模块。继续努力，直到你通过所有测试。

### 解决方案

我将介绍三种使用两个字符串函数和正则表达式来查找 ORF 的解决方案。

#### 解决方案 1：使用 str.index 函数

首先，这是我编写的 `truncate()` 函数，当我尝试翻译各种移码的 RNA 序列时，它将改善 `Bio.Seq.translate()` 函数的功能：

```
def truncate(seq: str, k: int) -> str:
    """ 将序列截断为能被 k 整除 """

    length = len(seq) 
    end = length - (length % k) 
    return seq[:end] 
```

![1](img/#ch14.xhtml_co_finding_open_reading_frames_CO5-1)

找到序列的长度。

![2](img/#ch14.xhtml_co_finding_open_reading_frames_CO5-2)

所需子序列的结尾是长度减去长度对 `k` 取模。

![3](img/#ch14.xhtml_co_finding_open_reading_frames_CO5-3)

返回子序列。

接下来，这是一种使用 `str.index()` 函数编写 `find_orfs()` 的方法，该函数查找每个起始 `M` 密码子，后跟一个 `*` 终止密码子：

```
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

![1](img/#ch14.xhtml_co_finding_open_reading_frames_CO6-1)

初始化一个列表来保存 ORF。

![2](img/#ch14.xhtml_co_finding_open_reading_frames_CO6-2)

创建一个循环，在存在起始密码子时进行迭代。

![3](img/#ch14.xhtml_co_finding_open_reading_frames_CO6-3)

使用 `str.index()` 查找起始密码子的位置。

![4](img/#ch14.xhtml_co_finding_open_reading_frames_CO6-4)

查看终止密码子是否出现在起始密码子位置之后。

![5](img/#ch14.xhtml_co_finding_open_reading_frames_CO6-5)

获取起始密码子之后终止密码子的索引。

![6](img/#ch14.xhtml_co_finding_open_reading_frames_CO6-6)

使用字符串切片获取蛋白质。

![7](img/#ch14.xhtml_co_finding_open_reading_frames_CO6-7)

将氨基酸字符串设置为起始密码子位置之后的索引，以查找下一个起始密码子。

![8](img/#ch14.xhtml_co_finding_open_reading_frames_CO6-8)

如果没有终止密码子，则离开 `while` 循环。

以下是我如何将这些想法整合到程序中：

```
def main() -> None:
    args = get_args()
    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')]: 
        rna = seqs[0].replace('T', 'U') 
        orfs = set() 

        for seq in [rna, Seq.reverse_complement(rna)]: 
            for i in range(3): 
                if prot := Seq.translate(truncate(seq[i:], 3), to_stop=False): 
                    for orf in find_orfs(prot): 
                        orfs.add(orf) 

        print('\n'.join(sorted(orfs))) 
    else:
        sys.exit(f'"{args.file.name}" contains no sequences.') 
```

![1](img/#ch14.xhtml_co_finding_open_reading_frames_CO7-1)

尝试从输入文件中获取序列。

![2](img/#ch14.xhtml_co_finding_open_reading_frames_CO7-2)

假设程序：

```
def main() -> None:
    args = get_args()
    if seqs := [str(rec.seq) for rec in SeqIO.parse(args.file, 'fasta')]: 
        rna = seqs[0].replace('T', 'U') 
        orfs = set() 

        for seq in [rna, Seq.reverse_complement(rna)]: 
            for i in range(3): 
                if prot := Seq.translate(truncate(seq[i:], 3), to_stop=False): 
                    for orf in find_orfs(pros a single DNA sequence and transcribe it to RNA.
```

![3](img/#ch14.xhtml_co_finding_open_reading_frames_CO7-3)

创建一个空集合来保存所有 ORF。

![4](img/#ch14.xhtml_co_finding_open_reading_frames_CO7-4)

遍历 RNA 的正向和反向互补序列。

![5](img/#ch14.xhtml_co_finding open reading frames_CO7-5)

遍历移码。

![6](img/#ch14.xhtml_co_finding_open_reading_frames_CO7-6)

尝试将截断的、移码的 RNA 翻译成蛋白质序列。

![7](img/#ch14.xhtml_co_finding_open_reading_frames_CO7-7)

遍历蛋白质序列中找到的每个 ORF。

![8](img/#ch14.xhtml_co_finding_open_reading_frames_CO7-8)

将 ORF 添加到集合中以保持唯一列表。

![9](img/#ch14.xhtml_co_finding_open_reading_frames_CO7-9)

打印排序后的 ORF。

![10](img/#ch14.xhtml_co_finding_open_reading_frames_CO7-10)

通知用户输入文件不包含序列。

#### 解决方案 2：使用 str.partition 函数

这是另一种编写 `find_orfs()` 函数的方法，使用 `str.partition()`。该函数将字符串分成某个子串之前的部分、该子串本身和


 
第二个循环检查第一个分区，以找到所有以`M`起始密码子开头的子序列。因此在`MAMAPR`分区中，它找到两个序列`MAMAPR`和`MAPR`。然后代码将氨基酸序列截断到最后一个分区`MP`，重复此操作直到找到所有 ORF：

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

![1](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-1)

初始化一个用于返回 ORF 的列表。

![2](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-2)

创建第一个无限循环。

![3](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-3)

在终止密码子处分割氨基酸序列。

![4](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-4)

如果不存在终止密码子，middle 将为空，因此跳出外层循环。

![5](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-5)

设置一个临时变量来记录起始密码子的最后位置。

![6](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-6)

创建第二个无限循环。

![7](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-7)

使用`str.find()`方法定位起始密码子的索引。

![8](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-8)

值`-1`表示不存在起始密码子，因此离开内层循环。

![9](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-9)

将起始索引到末尾的子字符串添加到 ORF 列表中。

![10](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-10)

将最后已知位置移动到当前起始位置之后。

![11](img/#ch14.xhtml_co_finding_open_reading_frames_CO8-11)

将蛋白质序列截断为初始分区的最后一部分。

#### 解决方案 3：使用正则表达式

在这个最终解决方案中，我要再次指出，正则表达式可能是查找文本模式最合适的解决方案。这个模式总是以`M`开头，我可以使用`re.findall()`函数来找到该蛋白质序列中的四个`M`：

```
>>> import re
>>> re.findall('M', 'MAMAPR*MP*M')
['M', 'M', 'M', 'M']
```

ORF 以`M`开头，延伸到第一个终止密码子为止。在这之间，可以有零个或多个非终止密码子，我可以用否定字符类`[^*]`来表示，它排除了终止密码子，后面跟着`*`表示前面的模式可以有零个或多个：

```
>>> re.findall('M[^*]*', 'MAMAPR*MP*M')
['MAMAPR', 'MP', 'M']
```

我需要将终止密码子`*`添加到这个模式中。字面量星号是元字符，所以我可以使用反斜杠来转义它：

```
>>> re.findall('M[^*]*\*', 'MAMAPR*MP*M')
['MAMAPR*', 'MP*']
```

或者将它放在字符类中，在那里它没有元字符含义：

```
>>> re.findall('M[^*]*[*]', 'MAMAPR*MP*M')
['MAMAPR*', 'MP*']
```

我可以用有限状态机图来表示这个模式，如图 14-4 所示。

![fig 14.4 fsm](img/fig_14.4_fsm.png)

###### 图 14-4. 用于查找开放阅读框的正则表达式的有限状态机图

我可以看到这个模式接近正常工作了，但它只找到了三个 ORF 中的两个，因为第一个和第二个重叠了。正如在第 8 章和第 11 章中一样，我可以将模式包装在正向前瞻断言中。此外，我将使用括号在 ORF 到终止密码子之间创建一个捕获组：

```
>>> re.findall('(?=(M[^*]*)[*])', 'MAMAPR*MP*M')
['MAMAPR', 'MAPR', 'MP']
```

以下是使用这个模式的`find_orfs()`的一个版本：

```
def find_orfs(aa: str) -> List[str]:
    """ Find ORFs in AA sequence """

    return re.findall('(?=(M[^*]*)[*])', aa)
```

虽然这通过了`test_find_orfs()`，但这是一个复杂的正则表达式，每次我回头看它时都得重新学习。另一种写法是将正则表达式的每个功能部分放在单独的一行，后面跟着行尾注释，并依赖 Python 的隐式字符串连接（首次展示于第 2 章）将它们连接成一个字符串。这是我查找 ORF 的首选方法：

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

![1](img/#ch14.xhtml_co_finding_open_reading_frames_CO9-1)

括号将以下行分组，使 Python 自动将字符串连接成一个字符串。确保没有逗号，否则 Python 会创建一个元组。

![2](img/#ch14.xhtml_co_finding_open_reading_frames_CO9-2)

使用`re.findall()`函数配合该模式。

这是一个更长的函数，但下次我看到它时会更容易理解。一个缺点是，我用来格式化代码的`yapf`程序会移除注释的垂直对齐，所以我必须手动格式化这一部分。不过，我认为为了获得更具自文档性的代码，这是值得的。

### 深入探索

扩展程序以处理多个输入文件，将所有唯一的 ORF 写入指定的输出文件。

### 回顾

* 如果输入序列不能被 3 整除，`Bio.Seq.translate()`函数会打印警告，因此我编写了一个`truncate()`函数来修剪蛋白质。

* `str.find()`和`str.partition()`函数各自提供了在字符串中查找子序列的方法。

* 正则表达式仍然是我查找文本模式的首选方法。

* 复杂的正则表达式可以写成多行并带有注释，这样 Python 会隐式地将它们连接成一个字符串。

# 第二部分. 其他程序

在本部分的章节中，我将向你展示几个我编写的程序，它们捕捉了我反复使用的模式。

# 第 15 章. Seqmagique：创建和格式化报告

在生物信息学项目中，你经常会发现自己盯着满满一目录的序列文件，可能是 FASTA 或 FASTQ 格式。你可能想先了解文件中序列的分布情况，比如每个文件中有多少条序列，以及序列的平均长度、最小长度和最大长度。你需要知道是否有文件已损坏——也许它们没有完全从测序中心传输过来——或者是否有样本的读数远少，这可能表明测序运行不佳需要重做。在本章中，我将介绍使用哈希和[Seqmagick](https://github.com/fhcrc/seqmagick)工具检查序列文件的技术。然后我将编写一个小工具来模拟 Seqmagick 的部分功能，以说明如何创建格式化的文本表格。这个程序可以作为任何需要处理给定文件集中所有记录并生成汇总统计表的程序的模板。

你将学到：

* 如何安装`seqmagick`工具

* 如何使用 MD5 哈希

* 如何使用`numpy`模块

* 如何模拟文件句柄

* 如何使用`tabulate`和`rich`模块来格式化输出表格

#### 使用 Seqmagick 分析序列文件

Seqmagick 工具是一个用于处理序列文件的有用命令行工具。通常你可以用`pip`安装这个模块，如下所示：


 
 ```
$ python3 -m pip install seqmagick
```

截至撰写本书时，由于 Biopython 库的变化，安装可能会有些棘手。我在仓库的 `README.md` 文件中包含了如何安装可用版本的说明。在适当的时候，`pip` 应该能够像安装其他模块一样安装它。

如果你运行 `seqmagick --help`，你会看到该工具提供了许多选项。我只想关注 `info` 子命令。我可以在 `15_seqmagique` 目录中的测试输入 FASTA 文件上运行它，如下所示：

```
$ cd 15_seqmagique
$ seqmagick info tests/inputs/*.fa
name                  alignment    min_len   max_len   avg_len  num_seqs
tests/inputs/1.fa     FALSE             50        50     50.00         1
tests/inputs/2.fa     FALSE             49        79     64.00         5
tests/inputs/empty.fa FALSE              0         0      0.00         0
```

在这个练习中，你将创建一个名为 `seqmagique.py` 的程序来模拟这个输出。该程序的目的是提供给定文件集中序列的基本概览，以便你可以发现例如截断或损坏的文件。排队一个 HPC 作业让它整个周末运行，结果几天后回来发现整个分析必须重新运行，因为有一个或多个输入文件不完整——这真的、真的很糟糕。

将解决方案复制到 `seqmagique.py` 并查看用法：

```
$ cp solution1.py seqmagique.py
$ ./seqmagique.py -h
usage: seqmagique.py [-h] [-t table] FILE [FILE ...]

Argparse Python script

positional arguments:
  FILE                  Input FASTA file(s) 

optional arguments:
  -h, --help            show this help message and exit
  -t table, --tablefmt table 
                        Tabulate table style (default: plain)
```

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO1-1)

该程序接受一个或多个输入文件，这些文件应为 FASTA 格式。

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO1-2)

此选项控制输出表格的格式。

在相同的文件上运行此程序，注意输出几乎相同，只是我略去了 `alignment` 列：

```
$ ./seqmagique.py tests/inputs/*.fa
name                     min_len    max_len    avg_len    num_seqs
tests/inputs/1.fa             50         50      50.00           1
tests/inputs/2.fa             49         79      64.00           5
tests/inputs/empty.fa          0          0       0.00           0
```

`--tablefmt` 选项控制输出表格的格式。这是你要写的第一个将值限制为给定列表的程序。要查看实际效果，请使用一个无效值如 `foo`：

```
$ ./seqmagique.py -t foo tests/inputs/1.fa
usage: seqmagique.py [-h] [-t table] FILE [FILE ...]
seqmagique.py: error: argument -t/--tablefmt: invalid choice: 'foo'
(choose from 'plain', 'simple', 'grid', 'pipe', 'orgtbl', 'rst',
 'mediawiki', 'latex', 'latex_raw', 'latex_booktabs')
```

尝试不同的表格格式，例如 `simple`：

```
$ ./seqmagique.py -t simple tests/inputs/*.fa
name                     min_len    max_len    avg_len    num_seqs
---------------------  ---------  ---------  ---------  ----------
tests/inputs/1.fa             50         50      50.00           1
tests/inputs/2.fa             49         79      64.00           5
tests/inputs/empty.fa          0          0       0.00           0
```

用其他表格样式运行程序，然后尝试测试套件。接下来，我将讨论如何为程序获取分析数据。

#### 使用 MD5 哈希检查文件

大多数基因组学项目的第一步是将序列文件传输到某个可以分析它们的位置，而防止数据损坏的第一道防线是确保文件已完整复制。文件的来源可能是测序中心或 [GenBank](https://www.ncbi.nlm.nih.gov/genbank/) 或 [Sequence Read Archive (SRA)](https://www.ncbi.nlm.nih.gov/sra) 等公共存储库。文件可能通过 U 盘送达，或者你可能从互联网下载。如果是后者，你可能会发现连接中断，导致某些文件被截断或损坏。你如何发现这类错误呢？

检查文件是否完整的一种方法是将本地文件大小与服务器上的文件大小进行比较。例如，你可以使用 `ls -l` 命令查看文件的 `长` 列表，其中显示以字节为单位的文件大小。对于大型序列文件，这将是一个非常大的数字，你必须手动比较来源和目的地的文件大小，这既繁琐又容易出错。

另一种技术涉及使用文件的 `哈希` 或 `消息摘要`，这是由单向加密算法生成的文件内容签名，为每个可能的输入创建唯一的输出。虽然有许多工具可以用来创建哈希，但我将专注于使用 MD5 算法的工具。该算法最初是在密码学和安全的背景下开发的，但研究人员此后发现了许多缺陷，现在使其仅适用于验证数据完整性等用途。

在 macOS 上，我可以使用 `md5` 程序从第一个测试输入文件的内容生成 128 位哈希值，如下所示：

```
$ md5 -r tests/inputs/1.fa
c383c386a44d83c37ae287f0aa5ae11d tests/inputs/1.fa
```

我也可以使用 `openssl` 程序：

```
$ openssl md5 tests/inputs/1.fa
MD5(tests/inputs/1.fa)= c383c386a44d83c37ae287f0aa5ae11d
```

在 Linux 上，该程序称为 `md5sum`：

```
$ md5sum tests/inputs/1.fa
c383c386a44d83c37ae287f0aa5ae11d  tests/inputs/1.fa
```

如果我更改输入文件的哪怕一个比特位，都会生成不同的哈希值。反之，如果我找到另一个生成相同哈希值的文件，那么这两个文件的内容是相同的。例如，`empty.fa` 文件是我为测试创建的零长度文件，它具有以下哈希值：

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

数据提供者通常会创建校验和文件，以便你可以验证数据副本是否完整。我创建了一个 `tests/inputs/checksums.md5`，如下所示：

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

`md5sum` 工具有一个 `--check` 选项，我可以用来自动验证文件是否与给定文件中的校验和匹配：macOS 的 `md5` 工具没有此选项，但你可以使用 `brew install md5sha1sum` 安装一个等效的 `md5sum` 工具来实现此功能：

```
$ md5sum --check checksums.md5
1.fa: OK
2.fa: OK
empty.fa: OK
```

与手动检查文件大小相比，MD5 校验和提供了更完整、更简便的数据完整性验证方法。虽然文件摘要不是本练习的直接组成部分，但我认为在开始任何分析之前，了解如何验证你拥有完整且未损坏的数据是很重要的。

#### 入门

你应该在 `15_seqmagique` 目录中进行此练习。我将像往常一样开始编写程序：

```
$ new.py -fp 'Mimic seqmagick' seqmagique.py
Done, see new script "seqmagique.py".
```

首先，我需要让程序接受一个或多个文本文件作为位置参数。我还想创建一个选项来控制输出表格的格式。以下是该代码：


 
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

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO2-1)

定义一个位置参数，用于接收一个或多个可读文本文件。

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO2-2)

定义一个选项，使用 `choices` 将参数限制为列表中的某个值，并确保定义一个合理的 `default` 值。

对 `--tablefmt` 使用 `choices` 确实能帮你省去大量验证用户输入的工作。如本章引言所示，表格格式选项的错误值会触发一条有用的错误信息。

修改 `main()` 以打印输入文件名：

```
def main() -> None:
    args = get_args()
    for fh in args.file:
        print(fh.name)
```

验证其是否正常工作：

```
$ ./seqmagique.py tests/inputs/*.fa
tests/inputs/1.fa
tests/inputs/2.fa
tests/inputs/empty.fa
```

目标是遍历每个文件并打印以下内容：

* `name`: 文件名
* `min_len`: 最短序列的长度
* `max_len`: 最长序列的长度
* `avg_len`: 所有序列的平均长度
* `num_seqs`: 序列数量

如果你想为我们的程序准备一些真实的输入文件，可以使用 NCBI 的 [`fastq-dump`](https://ncbi.github.io/sra-tools/fastq-dump.html) 工具从研究项目["北太平洋副热带环流的浮游微生物群落"](https://trace.ncbi.nlm.nih.gov/Traces/sra/?study=SRP000109)中下载一些测序数据：

```
$ fastq-dump --split-3 SAMN00000013 
```

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO3-1)

`--split-3` 选项将确保双端测序数据被正确拆分为正向/反向/未配对读段。`SAMN00000013` 字符串是该实验中[某个样本](https://trace.ncbi.nlm.nih.gov/Traces/study/?acc=SAMN00000013&o=acc_s%3Aa)的登录号。

#### 使用 tabulate 格式化文本表格

程序的输出将是一个使用 `tabulate()` 函数格式化的文本表格。请务必阅读文档：

```
>>> from tabulate import tabulate
>>> help(tabulate)
```

我需要定义表格的表头，我决定使用与 Seqmagick 相同的表头（去掉 *alignment* 列）：

```
>>> hdr = ['name', 'min_len', 'max_len', 'avg_len', 'num_seqs']
```

第一个测试文件 `tests/data/1.fa` 只有一个长度为 50 个碱基的序列，因此该文件的各列数据如下：

```
>>> f1 = ['tests/inputs/1.fa', 50, 50, 50.00, 1]
```

第二个测试文件 `tests/data/2.fa` 有五个序列，长度从 49 到 79 个碱基不等，平均长度为 64 个碱基：

```
>>> f2 = ['tests/inputs/2.fa', 49, 79, 64.00, 5]
```

`tabulate()` 函数期望将表格数据以列表的列表形式作为位置参数传入，并且我可以将 `headers` 指定为关键字参数：

```
>>> print(tabulate([f1, f2], headers=hdr))
name                 min_len    max_len    avg_len    num_seqs
-----------------  ---------  ---------  ---------  ----------
tests/inputs/1.fa         50         50         50           1
tests/inputs/2.fa         49         79         64           5
```

或者，我可以将表头作为数据的第一行，并指明这是表头的位置：

```
>>> print(tabulate([hdr, f1, f2], headers='firstrow'))
name                 min_len    max_len    avg_len    num_seqs
-----------------  ---------  ---------  ---------  ----------
tests/inputs/1.fa         50         50         50           1
tests/inputs/2.fa         49         79         64           5
```

请注意，`tabulate()` 函数的默认表格样式是 `simple`，但 `plain` 格式才是匹配 Seqmagick 输出所需要的。使用 `tablefmt` 选项来设置：

```
>>> print(tabulate([f1, f2], headers=hdr, tablefmt='plain'))
name                 min_len    max_len    avg_len    num_seqs
tests/inputs/1.fa         50         50         50           1
tests/inputs/2.fa         49         79         64           5
```

另外需要注意的一点是，`avg_len` 列的数据显示为整数值，但应该格式化为保留两位小数的浮点数。`floatfmt` 选项可以控制这一点，使用与我之前展示的 f-string 数字格式化类似的语法：

```
>>> print(tabulate([f1, f2], headers=hdr, tablefmt='plain', floatfmt='.2f'))
name                 min_len    max_len    avg_len    num_seqs
tests/inputs/1.fa         50         50      50.00           1
tests/inputs/2.fa         49         79      64.00           5
```

你的任务是处理每个文件中的所有序列，找出统计信息并打印最终表格。这些信息应该足以让你解决问题。在能够通过所有测试之前，不要继续往下读。

### 解决方案

我将展示两个都能显示文件统计信息的解决方案，但它们在输出格式上有所不同。第一个解决方案使用 `tabulate()` 函数创建 ASCII 文本表格，而第二个使用 `rich` 模块创建更精美的表格，一定能让你的实验室同事和 PI 印象深刻。

#### 解决方案 1：使用 tabulate 格式化

对于我的解决方案，我首先决定编写一个 `process()` 函数来处理每个输入文件。每当我遇到需要处理项目列表的问题时，我更倾向于专注于如何处理其中**一个**项目。也就是说，与其试图找出所有文件的统计信息，我首先想弄清楚如何仅针对一个文件找到这些信息。

我的函数需要返回文件名和四个指标：最小/最大/平均序列长度以及序列数量。元组或字典都可以作为合适的数据结构，但我真的更喜欢基于 `NamedTuple` 创建一个类型，这样我就有一个 `mypy` 可以验证的静态类型容器：

```
class FastaInfo(NamedTuple):
    """ FASTA file information """
    filename: str
    min_len: int
    max_len: int
    avg_len: float
    num_seqs: int
```

现在我就可以定义一个返回这个数据结构的函数了。注意，我使用 `numpy.mean()` 函数来获取平均长度。`numpy` 模块提供了许多强大的数学运算来处理数值数据，对于多维数组和线性代数函数尤其有用。通常使用别名 `np` 导入 `numpy` 模块：

```
import numpy as np
```

以下是我如何整合它的方式：


 
 ```
def process(fh: TextIO) -> FastaInfo: 
    """ Process a file """

    if lengths := [len(rec.seq) for rec in SeqIO.parse(fh, 'fasta')]: 
        return FastaInfo(filename=fh.name, 
                         min_len=min(lengths), 
                         max_len=max(lengths), 
                         avg_len=round(np.mean(lengths), 2), 
                         num_seqs=len(lengths)) 

    return FastaInfo(filename=fh.name, 
                     min_len=0,
                     max_len=0,
                     avg_len=0,
                     num_seqs=0)
```

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO4-1)

该函数接受一个文件句柄，并返回一个 `FastaInfo` 对象。

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO4-2)

使用列表推导式从文件句柄中读取所有序列。使用 `len()` 函数返回每个序列的长度。

![3](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO4-3)

文件名可通过 `fh.name` 属性获取。

![4](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO4-4)

`min()` 函数将返回最小值。

![5](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO4-5)

`max()` 函数将返回最大值。

![6](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO4-6)

`np.mean()` 函数将从一列值中返回平均值。`round()` 函数用于将该浮点值四舍五入到两位有效数字。

![7](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO4-7)

序列的数量即列表的长度。

![8](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO4-8)

如果没有序列，则对所有值返回零。

和往常一样，我想为这个函数编写单元测试。由于该函数读取文件句柄，这就引出了如何编写此类测试的问题。我应该依赖 `tests/data` 目录中的文件，还是能以某种方式模拟一个文件句柄？在测试术语中，通常将这类伪造的对象和接口描述为*模拟对象（mocks）*。

第一个测试文件如下所示：

```
$ cat tests/inputs/1.fa
>SEQ0
GGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT
```

我可以使用 `io.StringIO()` 函数来创建一个行为类似于文件句柄的对象：

```
>>> f1 = '>SEQ0\nGGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT\n' 
>>> fh = io.StringIO(f1) 
>>> for line in fh: 
...     print(line, end='') 
...
>SEQ0
GGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT
```

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO5-1)

这是来自第一个输入文件的数据。

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO5-2)

创建一个模拟文件句柄。

![3](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO5-3)

遍历模拟文件句柄中的各行。

![4](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO5-4)

打印该行，该行已包含换行符，因此使用 `end` 参数来省略额外的换行符。

不过，有一个小问题，因为 `process()` 函数会调用 `fh.name` 属性来获取输入文件名，而这会引发异常：

```
>>> fh.name
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: '_io.StringIO' object has no attribute 'name'
```

幸运的是，还有另一种使用 Python 标准 `unittest` 模块创建模拟文件句柄的方法。虽然我几乎在所有编写的内容中都偏爱 `pytest` 模块，但 `unittest` 模块已经存在很长时间了，也是一个功能强大的测试编写和运行框架。在这种情况下，我只需要导入 [`unittest.mock.mock_open()`](https://docs.python.org/3/library/unittest.mock.html) 函数。以下是我可以使用第一个测试文件的数据创建模拟文件句柄的方法。我使用 `read_data` 来定义将由 `fh.read()` 方法返回的数据：

```
>>> from unittest.mock import mock_open
>>> fh = mock_open(read_data=f1)()
>>> fh.read()
'>SEQ0\nGGATAAAGCGAGAGGCTGGATCATGCACCAACTGCGTGCAACGAAGGAAT\n'
```

请注意，当请求文件句柄的名称时，不会引发异常：

```
>>> fh.name
<MagicMock name='open().name' id='140349116126880'>
```

虽然我通常将单元测试放在与其测试的函数相同的模块中，但在这种情况下，我更愿意将其放入单独的 `unit.py` 模块中，以保持主程序更简洁。我编写的测试处理空文件、包含一个序列的文件以及包含多个序列的文件（这也反映在三个输入测试文件中）。可以合理推测，如果该函数对这三种情况都有效，那么它应该对所有其他情况也有效：

```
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

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO6-1)

导入 `mock_open()` 函数。

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO6-2)

导入我正在测试的 `process()` 函数。

![3](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO6-3)

一个模拟的空文件句柄，其所有值都应为零。

![4](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO6-4)

一个包含三个碱基的单一序列。

![5](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO6-5)

一个包含两个序列的文件句柄，分别为三个和四个碱基。

我可以像这样使用 `pytest` 运行它：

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
    data = [process(fh) for fh in args.file] 
    hdr = ['name', 'min_len', 'max_len', 'avg_len', 'num_seqs'] 
    print(tabulate(data, tablefmt=args.tablefmt, headers=hdr, floatfmt='.2f')) 
```

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO7-1)

将所有输入文件处理为 `FastaInfo` 对象（元组）的列表。

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO7-2)

定义表格标题。

![3](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO7-3)

使用 `tabulate()` 函数打印格式化的输出表格。

为了测试这个程序，我使用以下输入运行程序：

* 空文件
* 包含一个序列的文件
* 包含两个序列的文件
* 所有输入文件

首先，我使用默认的表格样式运行所有这些测试。然后我需要验证所有 10 种表格样式都能正确创建。如果我将所有可能的测试输入与所有表格样式组合起来，就会产生很高的*圈复杂度*——即参数可以组合的不同方式的数量。


 
为了测试这个程序，我首先需要手动验证程序是否正常工作。然后，我需要为每个打算测试的组合生成示例输出。我编写了以下 `bash` 脚本，用于为给定的输入文件组合以及可能的表格样式创建 `out` 文件：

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

STYLES="plain simple grid pipe orgtbl rst mediawiki latex latex_raw latex_booktabs"

for FILE in $INPUT1 $INPUT2; do 
    for STYLE in $STYLES; do
        $PRG -t $STYLE $FILE > "$FILE.${STYLE}.out"
    done
done

echo Done.
```

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO8-1)

被测试的程序

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO8-2)

输入文件的目录

![3](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO8-3)

输入文件

![4](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO8-4)

使用三个输入文件和默认表格样式运行程序。

![5](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO8-5)

使用两个输入文件和所有表格样式运行程序。

测试套件将使用给定文件运行程序，并将输出与 `tests/inputs` 目录中的某个 `out` 文件进行比较。例如，测试定义输入和输出文件如下：

```
TEST1 = ('./tests/inputs/1.fa', './tests/inputs/1.fa.out')
```

我定义了一个测试运行函数如下：

```
def run(input_file: str, expected_file: str) -> None:
    """ Runs on command-line input """

    expected = open(expected_file).read().rstrip() 
    rv, out = getstatusoutput(f'{RUN} {input_file}') 
    assert rv == 0 
    assert out == expected 
```

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO9-1)

从文件中读取预期输出。

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO9-2)

使用默认表格样式，用给定的输入文件运行程序。

![3](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO9-3)

检查返回值是否为 0。

![4](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO9-4)

检查输出是否为预期值。

我这样运行它：

```
def test_input1() -> None:
    """ Runs on command-line input """

    run(*TEST1) 
```

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO10-1)

使用解包操作将元组中的两个值按位置传递给 `run()` 函数。

以下是我测试表格样式的方法：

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

![1](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO11-1)

定义所有可能的样式列表。

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO11-2)

使用两个非空文件。

![3](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO11-3)

遍历每种样式。

![4](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO11-4)

输出文件名为输入文件名加上样式和 `.out` 扩展名。

![5](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO11-5)

检查文件是否存在。

![6](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO11-6)

从文件中读取预期值。

![7](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO11-7)

随机选择短标志或长标志进行测试。

![8](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO11-8)

使用标志选项、样式和文件运行程序。

![9](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO11-9)

确保程序无错误运行并产生正确的输出。

如果我做了某些更改，导致程序不再产生与之前相同的输出，这些测试应该能发现。这是一种 `回归` 测试，我将程序当前的工作方式与之前的工作方式进行比较。也就是说，未能产生相同的输出将被视为回归。虽然我的测试套件并不完全穷尽，但它覆盖了足够多的组合，使我对程序的正确性充满信心。

#### 解决方案 2：使用 rich 进行格式化

在第二个解决方案中，我想展示一种不同的方式来创建输出表格，使用 `rich` 模块来跟踪输入文件的处理过程，并生成更精美的输出表格。图 15-1 展示了输出的不同外观：

![fig 15.1 rich](img/fig_15.1_rich.png)

###### 图 15-1. 使用 `rich` 模块的进度指示器和输出表格更加精美。

我仍然以相同的方式处理文件，因此唯一的区别在于创建输出。我首先需要导入所需的函数：

```
from rich import box
from rich.console import Console
from rich.progress import track
from rich.table import Table, Column
```

以下是我使用这些函数的方式：

```
def main() -> None:
    args = get_args()

    table = Table('Name', Column(header='Min. Len', justify='right'), 
                  Column(header='Max. Len', justify='right'),
                  Column(header='Avg. Len', justify='right'),
                  Column(header='Num. Seqs', justify='right'))

    for file in track([process(fh) for fh in args.file]): 
        table.add_row(file.filename, str(file.min_len), str(file.max_len), 
                      str(file.avg_len), str(file.num_seqs))

    Console().print(table) 
```

![1](img/1.png)

创建表格以容纳数据。`'Name'` 列是标准的左对齐字符串字段。其他所有列都需要右对齐，因此需要自定义的 `Column()` 对象。

![2](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO12-1)

使用 `track` 函数遍历每个文件的数据，为用户创建进度条。

![3](img/#ch15.xhtml_co_seqmagique__creating_and_formatting_reports_CO12-3)

将文件的统计信息添加到表格中。注意所有值必须是字符串。

![4](img/4.png)

将表格打印到控制台。

### 深入探索

`seqmagick` 工具还有许多其他有用的选项。尽可能多地实现你自己的版本。

### 回顾

*   `seqmagick` 工具提供了许多用于检查序列文件的实用选项。

*   有许多方法可以验证输入文件是否完整且未损坏，从检查文件大小到使用 MD5 哈希等消息摘要。

*   `tabulate` 和 `rich` 模块可以创建数据文本表格。

*   `numpy` 模块对许多数学运算很有用。

*   `io.StrioIO()` 和 `unittest.mock.mock_open()` 函数提供了两种模拟文件句柄进行测试的方法。

*   回归测试验证程序是否继续像以前一样工作。

# 第 16 章. FASTX Grep：创建一个用于选择序列的实用程序


 
有一次，一位同事让我找出 FASTQ 文件中所有描述或名称匹配 `LSU`（即 `long subunit`，大亚基）RNA 的序列。虽然对于 FASTQ 文件来说，可以使用 `grep` 程序来查找匹配某个模式的所有行，但用 Python 编写解决方案可以让我创建一个可扩展的程序，以便处理 FASTA 等其他格式，以及基于长度或 GC 含量等其他标准来选择记录。此外，我还可以添加选项来更改输出序列格式，并为用户提供便利功能，例如根据文件扩展名猜测输入文件的格式。

你将学到：

* FASTQ 文件的结构
* 如何进行不区分大小写的正则表达式匹配
* 代码中的 DWIM（按我的意思做）和 DRY（不要重复自己）理念
* 如何使用位运算来组合整数

#### 使用 grep 查找文件中的行

`grep` 程序可以查找文件中匹配给定模式的所有行。如果我在其中一个 FASTQ 文件中搜索 `LSU`，它会找到两条包含此模式的标题行：

```
$ grep LSU tests/inputs/lsu.fq
@ITSLSUmock2p.ITS_M01380:138:000000000-C9GKM:1:1101:14440:2042 2:N:0
@ITSLSUmock2p.ITS_M01384:138:000000000-C9GKM:1:1101:14440:2043 2:N:0
```

如果目标仅仅是找出有多少序列包含此字符串，我可以将其通过管道传递给 `wc`（字数统计）来统计行数：

```
$ grep LSU tests/inputs/lsu.fq | wc -l
       2
```

由于我的目标是提取标题中包含子串 `LSU` 的序列记录，我需要做更多的工作。只要输入文件是 FASTQ 格式，我仍然可以使用 `grep`，但这需要对该格式有更深入的理解。

#### FASTQ 记录的结构

FASTQ 序列格式是从测序仪接收序列数据的常用方式，因为它既包含序列，也包含每个碱基的质量分数（即 `FASTQ` 中的 `Q`）。也就是说，测序仪通常会报告一个碱基以及该碱基正确的可信度度量。例如，某些测序技术在均聚物序列（如多个 `A` 组成的 poly(A) 序列）上会遇到困难，测序仪可能无法准确计数。许多测序仪还会随着读长增加而降低碱基判读的可信度。质量分数是剔除或截断低质量读段的重要手段。

> 根据测序仪的不同，某些碱基可能难以区分，因此这种歧义可能使用我在第 1 章中描述的 IUPAC 代码来报告，例如 `R` 表示 `A` 或 `G`，`N` 表示任意碱基。

FASTQ 格式与 Rosalind 挑战中许多问题使用的 FASTA 序列格式有些相似。提醒一下，FASTA 记录以 `>` 符号开头，后跟一个标题行，用于标识序列并可能包含元数据。序列本身紧随其后，可以分成多行，也可以用一行（可能很长）文本表示。

相比之下，FASTQ 记录必须始终恰好为四行。以下是一个 FASTQ 记录示例：

```
@Paramo13_ITS__M01380:138:000000000-C9GKM:1:1101:8813:1878 1:N:0 
GGAAGGATCATTACAGAGAACATGCCCTTTGTGGTATATCTCCCACCCTTTGTTTACAATACTTTTTTTCTT\
TTCCTTCCCCTTCTTCTAGTCCTCTTGCCTTTTCTCCTCTTTTCCTGCCTAAGTTTCCCTAACACTGTTTTT\
TTTATGCTGTCTCATTTCTATACAATAGTTACAAACTTTCTACAACGTATCTCTTGTTTCTTGCTTCTATGA\
TGTTCTCAGCGACATGCGTTATGTAATGTGAATTTCAGAATTCATTGTATCATCCAATCTTT
+ 
GGG:@FGFGCFF<@FGGGGGG,C,66<C@F,,,,;,<,<<@,,6,9,69CC,<E@,<,,6,,CC6,CC+66<\
6,,:,,,66:,:4?E,C,,,,,,,<,,,,:B,,::,,5,9,5,55:,44,,,,,,55,55,49,6?,9ACA+\
4@>,C,3=,8,C,,,8,,6,3,,,33,,6@,,,,,445;3,,5,,,*3,7:;=A;,,54@;,,3,5,,,5,,\
++++5+5++**)))8*0))/))+;++331+++3:+3++))1943+31++/7)9)))).//76
```

1. 标题行以 `@` 符号开头。
2. 序列不能包含换行符。我使用 `\` 来表示长序列的续行。
3. 第三行以 `+` 符号开头，有时会重复标题。
4. 第四行包含序列中每个碱基的质量分数，同样不能包含换行符。

FASTQ 标题的结构与 FASTA 记录中的标题相同，只是它以 `@` 符号而不是 `>` 开头。序列标识符通常是 `@` 之后到第一个空格之间的所有字符。

包含序列的第二行不能包含任何换行符，序列中的每个碱基在第四行中都有对应的质量值。第四行的质量分数使用字符的 ASCII 值来编码碱基判读的可信度。这些分数使用 ASCII 表中的可打印字符表示，该表首次在第 3 章中介绍。

ASCII 表中的前 32 个值是不可打印的控制字符和空格。可打印字符从 33 开始，先是标点符号，然后是数字。第一个字母 `A` 直到 65 才出现，且大写字母排在小写字母之前。以下是仓库中包含的 `asciitbl.py` 程序的输出，显示了 ASCII 表中 128 个值的序数值：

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

查看前面 FASTQ 记录中的质量行，观察字符如何从开头的大写字母等较高值变化到末尾的标点符号和数字等较低值。注意第四行中的 `@` 和 `+` 符号代表可能的质量值，因此它们不会是表示记录开始或分隔行的元字符。因此，FASTQ 记录不能像 FASTA 记录那样引入换行符来拆分序列和质量行，因为 `@` 和 `+` 可能会成为某一行的第一个字符，从而无法找到记录的起始位置。组织 FASTQ 的唯一合理方式是每个记录始终使用四行，无论行变得多长。再加上完全无用的第三行——它通常只包含一个 `+` 符号，有时还会不必要地重复所有标题信息——你就会明白为什么永远不应该让生物学家来定义文件格式。

由于 FASTQ 记录必须是四行长，我可以使用 `grep` 的 `-A|--after-context` 选项来指定每次匹配后尾随上下文的行数：


 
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

只要目标子串仅出现在记录的首行（即标题行）中，这种方法就有效。如果 `grep` 在记录的其他行中找到了匹配，它会打印该行及其后的三行，产生无法使用的垃圾数据。考虑到我希望精确控制搜索记录的哪些部分，而且输入文件可能是 FASTQ、FASTA 或许多其他格式，很快就会发现 `grep` 并不能满足需求。

#### 入门

首先，我会展示我的解决方案是如何工作的，然后我会挑战你实现你自己的版本。本练习的所有代码和测试都在仓库的 `16_fastx_grep` 目录中。首先进入该目录，然后将解决方案复制到 `fastx_grep.py`：

```
$ cd 16_fastx_grep
$ cp solution.py fastx_grep.py
```

`grep` 程序需要两个位置参数：一个模式和一个或多个文件：

```
$ grep -h
usage: grep [-abcDEFGHhIiJLlmnOoqRSsUVvwxZ] [-A num] [-B num] [-C[num]]
	[-e pattern] [-f file] [--binary-files=value] [--color=when]
	[--context[=num]] [--directories=action] [--label] [--line-buffered]
	[--null] [pattern] [file ...]
```

向 `fastx_grep.py` 程序请求帮助，可以看到它有类似的接口，即需要一个模式和一个或多个输入文件。此外，该程序可以解析不同的输入文件格式、生成各种输出格式、将输出写入文件，以及执行不区分大小写的匹配：

```
$ ./fastx_grep.py -h
usage: fastx_grep.py [-h] [-f str] [-O str] [-o FILE] [-i] [-v]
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
  -v, --verbose         Be chatty (default: False)
```

这个程序的参数集比第 1 部分中的许多程序更复杂。像往常一样，我喜欢使用 `NamedTuple` 来建模选项：

```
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

要使用的正则表达式

一个或多个输入文件

输入文件的格式（例如，FASTA、FASTQ）

输出文件的格式

输出文件的名称

是否执行不区分大小写的搜索

是否打印进度

以下是我定义程序参数的方式：

```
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

模式将是一个字符串。

输入必须是可读的文本文件。

使用 `choices` 来限制输入值。默认值将从输入文件扩展名猜测。

使用 `choices` 限制值，默认使用输入格式。

输出文件将是一个可写的文本文件。默认值将是 `STDOUT`。

一个标志，表示不区分大小写的搜索。默认值是 `False`。

一个标志，用于在结束时打印状态。默认值是 `False`。

如果你运行以下命令在 `lsu.fq` 测试文件中搜索 `LSU`，你应该会看到八行输出，代表两个 FASTQ 记录：

```
$ ./fastx_grep.py LSU tests/inputs/lsu.fq | wc -l
       8
```

然而，如果你搜索小写的 `lsu`，你应该看不到任何输出：

```
$ ./fastx_grep.py lsu tests/inputs/lsu.fq | wc -l
       0
```

使用 `-i|--insensitive` 标志来执行不区分大小写的搜索：


 
 ```
$ ./fastx_grep.py -i lsu tests/inputs/lsu.fq  | wc -l
       8
```

你可以使用 `-o|--outfile` 选项将结果写入文件而不是 `STDOUT`，并且 `-v|--verbose` 标志会提供一个摘要状态：

```
$ ./fastx_grep.py -o out.fq -i lsu -v tests/inputs/lsu.fq
  1: tests/inputs/lsu.fq
Done, checked 4, wrote 2 to "out.fq".
```

如果你查看 `out.fq` 文件，会发现它的格式与原始输入一样，都是 FASTQ 格式。你可以使用 `-O|--outfmt` 选项将其更改为 FASTA 等格式：

```
$ ./fastx_grep.py -O fasta -o out.fa -i lsu -v tests/inputs/lsu.fq
  1: tests/inputs/lsu.fq
octoDone, checked 4, wrote 2 to "out.fa".
```

我可以验证这有效：

```
$ head -3 out.fa
>ITSLSUmock2p.ITS_M01380:138:000000000-C9GKM:1:1101:14440:2042 2:N:0
CAAGTTACTTCCTCTAAATGACCAAGCCTAGTGTAGAACCATGTCGTCAGTGTCAGTCTG
AGTGTAGATCTCGGTGG combattantGCCGTATCATTAAAAAAAAAAATGTAATACTACTAGTAATT
```

注意，该程序也适用于 FASTA 输入：

```
$ ./fastx_grep.py -o out.fa -i lsu -v tests/inputs/lsu.fa
  1: tests/inputs/lsu.fa
Done, checked 2, wrote 2 to "out.fa".
```

运行 `pytest -v` 可以查看程序的所有测试，包括猜测文件格式、处理空文件、搜索小写和大写输入（区分大小写和不区分大小写）、写入输出文件、打印详细输出以及写入不同输出格式。当你认为自己理解了程序必须处理的所有选项后，重新开始：

```
$ new.py -fp 'Grep through FASTX files' fastx_grep.py
Done, see new script "fastx_grep.py".
```

#### 猜测文件格式

如果你查看上一节创建的 `out.fa`，会发现它是 FASTA 格式，与输入格式一致，但我从未指明输入文件格式。程序会智能地检查输入文件的扩展名，并根据表 16-1 中的假设来猜测格式。同样，如果未指定输出格式，则假定输入文件格式为所需的输出格式。这是软件开发中 `DWIM` 原则的一个例子：按我的意思做（Do What I Mean）。

表 16-1. FASTA/Q 文件的常见文件扩展名

| 扩展名 | 格式 |
| --- | --- |
| `fasta` | FASTA |
| `fa` | FASTA |
| `fna` | FASTA（核苷酸） |
| `faa` | FASTA（氨基酸） |
| `fq` | FASTQ |
| `fastq` | FASTQ |

你的程序同样需要猜测输入文件的格式。我创建了一个 `guess_format()` 函数，它接受文件名并返回字符串 `fasta` 或 `fastq`。以下是该函数的存根：

```
def guess_format(filename: str) -> str:
    """ Guess format from extension """

    return ''
```

这是我编写的测试。在定义参数之后，我建议你从这个函数开始。在代码通过此测试之前，不要继续：

```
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

勾勒出程序应该如何工作可能会有所帮助。注意，在我的解决方案中，我将所有可选消息打印到 `STDERR`：

```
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

例如，我可以在三个输入文件上运行该程序。它检查六个序列，并将其中四个写入指定的输出文件：

```
$ ./fastx_grep.py -O fasta -o out.fa -i lsu -v tests/inputs/*.f[aq]
  1: tests/inputs/empty.fa
  2: tests/inputs/lsu.fa
  3: tests/inputs/lsu.fq
Done, checked 6, wrote 4 to "out.fa".
```

这是一个复杂的程序，可能需要相当长的时间才能完成。你的努力是有价值的，所以继续编写和运行测试，你也应该阅读这些测试以了解如何挑战你的程序。

### 解决方案

根据我的经验，这是一个 realistically complicated program that captures many patterns I write often. It starts by validating and processing some number of input files. I'm a truly lazy programmer who always wants to give as little information as possible to my programs, so I'm happy to write a little code to guess the file formats for me. I sometimes want to write the output to a file, and I sometimes want my program to be as quiet as possible. To handle each option, I encapuslate the logic inside one function or line of code, and I use tests to ensure the program works with and without the options. When it all comes together, I end up with a capable and flexible tool.

#### 根据文件扩展名猜测文件格式

我将从根据文件扩展名猜测文件格式的函数开始：

```
def guess_format(filename: str) -> str:
    """ Guess format from extension """

    ext = re.sub('^[.]', '', os.path.splitext(filename)[1]) 

    return 'fasta' if re.match('f(ast|a|n)?a$', ext) else 'fastq' if re.match( 
        ' Chromef(ast)?q$', ext) else ''
```

使用 `os.path.splitext()` 函数获取文件扩展名并移除前导点。

如果扩展名与表 16-1 中的某个 FASTA 文件模式匹配，则返回字符串 "fasta"；如果与 FASTQ 模式匹配，则返回 "fastq"；否则返回空字符串。

回想一下，`os.path.splitext()` 将返回文件名的根和扩展名，作为一个二元组：

```
>>> import os
>>> os.path.splitext('/foo/bar.fna')
('/foo/bar', '.fna')
```

由于我只对第二部分感兴趣，我可以使用 `_` 将元组的第一个成员分配给一个临时变量：

```
>>> _, ext = os.path.splitext('/foo/bar.fna')
>>> ext
'.fna'
```

相反，我选择对元组进行索引以仅选择扩展名：

```
>>> ext = os.path.splitext('/foo/bar.fna')[1]
>>> ext
'.fna'
```

由于我不想要前导点，我可以使用字符串切片来移除它，但这看起来非常晦涩难懂：

```
>>> ext = os.path.splitext('/foo/bar.fna')[1][1:]
>>> ext
'fna'
```

相反，我更愿意使用我在第 2 章首次介绍的 `re.sub()` 函数。我要查找的模式是字符串开头的字面点。脱字符 `^` 表示字符串的开头，`.` 是一个元字符，表示任意一个字符。为了表明我想要一个字面点，我必须在它前面加上反斜杠，如 `^\.`，或者将其放在字符类中，如 `^[.]`：

```
>>> import re
>>> ext = re.sub('^[.]', '', os.path.splitext('/foo/bar.fna')[1]) 
>>> ext
'fna'
```

如表 16-1 所示，FASTA 文件有四种常见扩展名，我可以用一个紧凑的正则表达式来表示它们。回想一下，`re` 模块中有两个用于搜索的函数：

1. `re.match()`：从字符串开头查找匹配
2. `re.search()`：在字符串内部任意位置查找匹配

在这个例子中，我使用 `re.match()` 函数来确保模式在扩展名的开头找到：

```
>>> re.match('f(ast|a|n)?a$', ext)
<re.Match object; span=(0, 3), match='fna'>
```


 
要从`re.search()`获得相同的结果，我需要在开头使用脱字符（caret）将模式锚定到字符串的起始位置：

```
>>> re.search('^f(ast|a|n)?a$', ext)
<re.Match object; span=(0, 3), match='fna'>
```

图 16-1 描述了该正则表达式的每个部分：

![fig 16 1 ext re fasta](img/fig_16_1_ext_re_fasta.png)

###### 图 16-1. 用于匹配四种 FASTA 模式的正则表达式。

将其绘制为有限状态机图可能会有所帮助，如图 16-2 所示。

![fig 16 2 fasta fsm](img/fig_16_2_fasta_fsm.png)

###### 图 16-2. 用于匹配四种 FASTA 模式的有限状态机图。

由于 FASTQ 文件只有两种模式，因此该模式相对简单一些：

```
>>> re.search('^f(ast)?q$', 'fq')
<re.Match object; span=(0, 2), match='fq'>
>>> re.search('^f(ast)?q$', 'fastq')
<re.Match object; span=(0, 5), match='fastq'>
```

图 16-3 解释了这个正则表达式。

![fig 16 3 ext re fastq](img/fig_16_3_ext_re_fastq.png)

###### 图 16-3. 用于匹配两种 FASTQ 模式的正则表达式。

图 16-4 展示了以有限状态机形式表达的相同概念。

![fig 16 4 fastq fsm](img/fig_16_4_fastq_fsm.png)

###### 图 16-4. 用于匹配两种 FASTQ 模式的有限状态机图。

#### 我喜欢计划成功的那一刻

以下是我使用本章第一部分介绍的结构编写`main()`的方式：

```
def main() -> None:
    args = get_args()

    def progress(msg: str) -> None: 
        if args.verbose:
            print(msg, file=sys.stderr)

    def search(text: str) -> Optional[Match[str]]: 
        flag = re.IGNORECASE if args.insensitive else 0
        return re.search(args.pattern, text, flag)

    num_checked, num_took = 0, 0 
    for i, fh in enumerate(args.files, start=1): 
        progress(f'{i:3}: {fh.name}') 
        input_format = args.input_format or guess_format(fh.name) 

        if not input_format: 
            sys.exit(f'Please specify file format for "{fh.name}"')

        output_format = args.output_format or input_format 

        for rec in SeqIO.parse(fh, input_format): 
            num_checked += 1 
            if any(map(search, [rec.id, rec.description])): 
                num_took += 1 
                SeqIO.write(rec, args.outfile, output_format)

    outfile = 'STDOUT' if args.outfile == sys.stdout else args.outfile.name 
    progress(f'Done, checked {num_checked}, wrote {num_took} to "{outfile}".')
```

![1](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-1)

定义一个函数来打印可选消息。

![2](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-3)

定义一个函数来执行正则表达式匹配。

![3](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-4)

初始化用于记录已检查和已选取序列数量的变量。

![4](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-5)

遍历每个输入文件。

![5](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-6)

可选地打印文件编号和名称。

![6](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-7)

使用输入格式或从文件名猜测格式。

![7](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-8)

如果没有输入格式则停止程序。

![8](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-9)

使用输出格式，或使用输入格式。

![9](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-10)

遍历文件中的每个序列。

![10](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-11)

增加已检查序列的数量。

![11](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-12)

在序列 ID 或描述中搜索该模式。

![12](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-13)

增加已选取计数器，并以正确的格式将序列写入输出文件。

![13](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO5-14)

创建并可选地打印最终状态。

`progress()`和`search()`函数作为闭包写在`main()`内部，以便引用`args`中的值。对于`progress()`，我只想在`args.verbose`为`True`时打印消息：

```
def progress(msg: str) -> None: 
    if args.verbose: 
        print(msg, file=sys.stderr) 
```

![1](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO6-1)

该函数接受一个字符串并返回`None`。

![2](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO6-2)

检查用户是否想要详细输出。

![3](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO6-3)

将给定消息打印到`STDERR`。

对于`search()`函数，我需要确定搜索是否应该忽略大小写：

```
def search(text: str) -> Optional[Match[str]]: 
    flag = re.IGNORECASE if args.insensitive else 0 
    return re.search(args.pattern, text, flag) 
```

![1](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO7-1)

该函数接受一个字符串，返回`re.Match`对象或`None`。

![2](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO7-2)

确定可选的搜索标志。

![3](img/#ch16.xhtml_co_fastx_grep__creating_a_utility_program_to_select_sequences_CO7-3)

使用正确的标志对给定文本执行搜索。

我还想特别说明一下我使用`any()`函数来同时搜索记录的 ID 和描述字段，但首先我需要解释一下`and`和`or`的位运算。

#### 组合正则表达式搜索标志

在前面的代码中，我将`re.IGNORECASE`标志作为可选的第三个参数传递给`re.search()`函数。正则表达式搜索标志需要一些解释。我认为最好从`help(re)`的文档开始：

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
    M  MULTILINE   "^' matches the beginning of lines (after a newline)
                   as well as the string.
                   "$" matches the end of lines (before a newline) as well
                   as the end of the string.
    S  DOTALL      "." matches any character at all, including the newline.
    X  VERBOSE     Ignore whitespace and comments for nicer looking RE's.
    U  UNICODE     For compatibility only. Ignored for string patterns (it
                   is the default), and forbidden for bytes patterns.
```

该程序需要同时处理区分大小写和不区分大小写的搜索。也就是说，如果我搜索小写的`lsu`，但记录标题只有大写的`LSU`，我预期这会失败：


 
 ```
>>> type(re.search('lsu', 'This contains LSU'))
<class 'NoneType'>
```

一种忽略大小写的方式是强制将搜索模式和字符串都转换为大写或小写：

```
>>> re.search('lsu'.upper(), 'This contains LSU'.upper())
<re.Match object; span=(14, 17), match='LSU'>
```

另一种方法是向 `re.search()` 函数提供一个可选的标志：

```
>>> re.search('lsu', 'This contains LSU', re.IGNORECASE)
<re.Match object; span=(14, 17), match='LSU'>
```

这可以简写为 `re.I`：

```
>>> re.search('lsu', 'This contains LSU', re.I)
<re.Match object; span=(14, 17), match='LSU'>
```

如果仔细查看，可以发现 `re.IGNORECASE` 是一个 [enum](https://docs.python.org/3/library/enum.html) 或 `enumeration`（枚举），表示可能的值：

```
>>> type(re.IGNORECASE)
<enum 'RegexFlag'>
```

根据[文档](https://python.readthedocs.io/en/stable/library/re.html)说明，这是 "`enum.IntFlag` 的一个子类"，其[描述如下](https://python.readthedocs.io/en/stable/library/enum.html#enum.IntFlag)：

> 用于创建枚举常量的基类，这些常量可以使用位运算符进行组合，而不会失去其 `IntFlag` 成员身份。`IntFlag` 成员也是 `int` 的子类。

这意味着 `re.IGNORECASE` 本质上是一个 `int`，就像 `False` 实际上是 `0`、`True` 实际上是 `1` 一样。我可以通过加上 `0` 来进行一些侦探工作，找出这些标志的整数值：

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

注意每个值都是 2 的幂，因此每个标志都可以用单个唯一的位来表示。这使得使用 `|` *位运算* 运算符来组合标志成为可能。为了演示，我可以使用前缀 `0b` 来表示原始字节串。以下是数字 1 和 2 的二进制表示。注意每个都只用了单个位设置为 `1`：

```
>>> one = 0b001
>>> two = 0b010
```

如果我使用 `|` 将位进行 *或* 运算，每个位都会根据表 16-2 所示的真值表进行组合。

表 16-2. OR 位运算真值表

| 第一个 | 第二个 | 结果 |
| --- | --- | --- |
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | F |

如图 16-5 show 所示，Python 会查看每一位，如果任一位是 `1` 则选择 `1`，只有当两位都是 `0` 时才选择 `0`，结果为 `0b011`，这是数字 3 的二进制表示，因为位置 1 和 2 的位都被设置了：

```
>>> one | two
3
```

![fig 16 5 binary or](img/fig_16_5_binary_or.png)

###### 图 16-5. 对每一列位进行 OR 运算时，任何位置上的 1 都会产生 1。如果所有位都是 0，则结果为 0。

当使用 `&` 运算符时，Python 只会在两位都是 `1` 时产生 `1`，否则为 `0`，如表 16-3 所示。

表 16-3. AND 位运算真值表

| 第一个 | 第二个 | 结果 |
| --- | --- | --- |
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | F |

这将产生值 `0b000`，即零：

```
>>> one & two
0
```

我可以使用 `|` 运算符通过位 *或* 来组合多个标志。例如，`re.IGNORECASE` 是 `2`，表示为 `0b010`，而 `re.LOCALE` 是 `4`，表示为 `0b100`。位或运算将它们组合为 `0b110`，即数字 `6`：

```
>>> 0b010 | 0b100
6
```

我可以验证这是正确的：

```
>>> (re.IGNORECASE | re.LOCALE) == 6
True
```

让我把所有这些带回我编写的 `search()` 函数。如果用户指示进行不区分大小写的搜索，那么我想执行类似这样的操作：

```
>>> re.search('lsu', 'This contains LSU', re.IGNORECASE)
<re.Match object; span=(14, 17), match='LSU'>
```

如果他们想要区分大小写，我不能指定 `None` 值。也就是说，以下代码会抛出一个难看的 `TypeError` 异常：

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

我真的很不喜欢这个解决方案，因为它导致 `re.search()` 被写了两次，而我通常遵循 *DRY* 原则，即"不要重复自己"。我必须在第三个位置放一个整数值，所以问题是哪个值表示 *无标志*？结果这个数字是 `0`。如果我想扩展这个程序以包含文档中的任何其他搜索标志，我可以使用 `|` 来组合每个标志的值或 `0`：

```
def search(text: str) -> Optional[Match[str]]:
    flag = re.IGNORECASE if args.insensitive else 0
    return re.search(args.pattern, text, flag)
```

我在第 6 章和第 12 章中讨论过将多个值 *归约* 为单个值的概念。例如，我可以使用加法将数字列表归约为它们的和，或使用乘法创建积。字符串列表可以使用 `str.join()` 函数连接成单个值。位运算同样可以应用于此来归约，例如，所有的正则表达式标志：

```
>>> (re.A | re.I | re.L | re.M | re.S | re.X | re.U) + 0
382
```

因为这些标志使用唯一的位，所以可以确切知道哪些标志被用来生成特定的值。也就是说，我可以使用 `&` 运算符来确定给定位是否开启。例如，之前我展示了如何使用 `|` 组合标志 `re.IGNORECASE` 和 `re.LOCALE`：

```
>>> flags = re.IGNORECASE | re.LOCALE
```

要查看给定标志是否存在于 `flags` 变量中，当我用 *与* 运算时会返回它，因为只有两个值中都存在的 `1` 位才会被返回：

```
>>> flags & re.IGNORECASE
re.IGNORECASE
```

如果我用 *与* 运算一个在组合值中不存在的标志，结果是 `0`：

```
>>> (flags & re.VERBOSE) + 0
0
```

#### 归约布尔值

让我把这个带回我在这个程序中使用的 `any()` 函数。与整数值的位组合类似，我同样可以归约多个布尔值。也就是说，以下是使用 `or` 运算符组合布尔值的相同信息，与表 16-2 相同：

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

这与使用 `any()` 与布尔值列表相同。如果 *任何* 一个值为真，则整个表达式为 `True`：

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

以下是使用 `and` 组合布尔值的相同数据，与表 16-3 相同：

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

这与使用 `all()` 相同。只有当 *所有* 值都为真时，整个表达式才为 `True`：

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

`map()` 函数将 `rec.id` 和 `rec.description` 的每个值传递给 `search()` 函数，产生一个可以解释其真值的值列表。如果其中任何一个为真，意味着我至少在一个字段中找到了匹配，那么 `any()` 将返回 `True`，因此该序列应该被写入输出文件。

### 进一步探索

* 有时序列头部包含键/值元数据，如 "Organism=*Oryza sativa*"。添加一个选项来搜索这些值。确保在 `tests/inputs` 目录中添加输入文件示例，并在 `tests/fastx_grep_test.py` 中添加适当的测试。


 
 *   扩展程序以处理更多输入文件格式，如 GenBank、EMBL、SwissProt 等。同样，请务必添加示例文件和测试，以确保程序正常工作。

*   修改程序，以选择具有某些最小长度和质量分数的序列。

### 审阅

*   FASTQ 文件格式要求每条记录由四行表示：一个标题、序列、分隔符和质量分数。

*   正则表达式匹配可以接受标志来控制，例如，是否执行不区分大小写的匹配。默认情况下，正则表达式是区分大小写的。

*   要指定多个正则表达式标志，请使用 `|`（或）位运算符来组合标志的整数值。

*   布尔值可以使用 `and` 和 `or` 运算以及 `any()` 和 `all()` 函数进行简化。

*   DWIM（按我的意思做，Do What I Mean）美学意味着你尝试预测用户希望程序自然且智能地执行什么操作。

*   DRY（不要重复自己，Don't Repeat Yourself）原则意味着你永远不会在代码中重复相同的想法，而是将其隔离到一个位置或函数中。

^(1) 这可能是 *global regular expression print* 的缩写。

^(2) 根据 *Programming Perl*（O'Reilly，2012），程序员的三大美德是懒惰、不耐烦和傲慢。

## 第 17 章 DNA 合成器：使用马尔可夫链创建合成数据

马尔可夫链是一种用于表示给定数据集中发现的一系列可能性的模型。它是一种机器学习（ML）算法，因为它从输入数据中发现或学习模式。在本练习中，我将展示如何使用在一组 DNA 序列上训练的马尔可夫链来生成新的 DNA 序列。

在本练习中，你将：

*   读取若干输入序列文件，以找到给定 `k` 的所有唯一 k-mer。

*   使用这些 k-mer 创建马尔可夫链，以生成数量由最小值和最大值限定长度的新序列。

*   了解生成器。

*   使用随机种子来复现随机选择。

#### 理解马尔可夫链

在克劳德·香农的《通信的数学理论》（1948 年）中，作者描述了一种"马尔可夫过程"，它与图和我一直用来演示正则表达式的有限状态图惊人地相似。香农将这一过程描述为"系统的有限数量的可能*状态*"以及一个状态将导致另一个状态的"一组转移概率"。

作为马尔可夫过程的一个例子，香农描述了一个通过从英语字母表的 26 个字母和一个空格中随机选择来生成文本字符串的系统。在"零阶近似"中，每个字符被选择的概率相等。这一过程生成的字符串中，像"BZ"和"QR"这样的字母组合可能与"ST"和"QU"一样频繁出现。然而，对实际英语单词的检查会表明，后两者比前两者常见几个数量级：

```
$ for LETTERS in bz qr st qu
> do echo -n $LETTERS && grep $LETTERS /usr/share/dict/words | wc -l; done
bz       4
qr       1
st   21433
qu    3553
```

为了更准确地模拟从一个字母到另一个字母的可能转移，香农引入了"一阶近似……通过独立地选择连续字母获得，但每个字母具有与它在自然语言中相同的概率"。对于这个模型，我需要用代表性的英语文本来训练选择过程。香农指出，字母 *E* 的概率为 0.12，反映了它在英语单词中的使用频率，而 *W* 由于使用频率低得多，概率为 0.02，如图 17-1 所示。

![fig 17.1 e w fsm](img/fig_17.1_e_w_fsm.png)

###### 图 17-1. 一个有限状态图，包含从英语中任何字符移动到字母"E"或"W"的概率。

香农继续描述"二阶近似"，其中后续字母"按照各种字母跟随第一个字母的频率来选择"。这引入了我曾在第一部分多次使用的 k-mer。在语言学中，这些被称为 N-gram。例如，给定 2-mer"TH"，可以创建哪些可能的 3-mer？字母"E"或"R"会相当可能，而"Z"则不可能，因为没有英语单词包含序列"THZ"。

我可以对这些模式的出现频率进行粗略估计。我使用 `wc -l` 计算系统字典的行数，找到大约 236K 个英语单词：

```
$ wc -l /usr/share/dict/words
  235886 /usr/share/dict/words
```

为了找到子串的频率，我需要考虑到某些单词可能包含两次该模式。例如，以下是一些包含多个"THE"模式的单词：

```
$ grep -E '.*the.*the.*' /usr/share/dict/words | head -3
diathermotherapy
enthelminthes
hyperthermesthesia
```

我可以使用 `grep -io` 以不区分大小写的方式（`-i`）搜索字符串"THR"和"THE"，而 `-o` 标志告诉 `grep` 仅返回匹配的字符串，这将揭示每个单词中的所有匹配。我发现"THR"出现 1270 次，而"THE"出现 3593 次：

```
$ grep -io thr /usr/share/dict/words | wc -l
    1270
$ grep -io the /usr/share/dict/words | wc -l
    3593
```

将这些数字除以单词总数，得到"THR"的频率为 0.005，"THE"的频率为 0.015，如图 17-2 所示。

![fig 17.2 thr the fsm](img/fig_17.2_thr_the_fsm.png)

###### 图 17-2. 一个有限状态图，显示从"TH"移动到"R"或"E"的概率。

我可以应用这些想法，通过读取一些样本序列并记录某个 k-mer（如 10 个碱基对）水平上碱基的排列顺序来生成新的 DNA 序列。使用 4 种碱基 A、C、T 和 G，可能的 10-mer 数量为 `4¹⁰` 或 1,048,576。这是一个非常大的数字，但实际样本中发现的实际 10-mer 数量可能要少得多。

TODO: 人类基因组中有多少个独特的 10-mer？

需要注意的是，不同的训练文本会影响模型。例如，英语单词和拼写随着时间的推移而变化，因此在《贝奥武夫》和《坎特伯雷故事集》等古英语文本上训练会产生与现代报纸文章不同的结果。这就是机器学习的*学习*部分。许多 ML 算法旨在从某些数据集中发现模式，以应用于另一组数据。就本程序而言，生成的序列在组成上与输入序列有一些相似之处。使用人类基因组作为训练数据运行程序将产生与使用来自海洋热液喷口的病毒宏基因组不同的结果。

#### 入门

你应该在包含本程序输入和测试的 `17_synth` 目录中工作。首先复制程序 `synth.py` 的解决方案：

```
$ cd 17_synth
$ cp solution.py synth.py
```

这个程序有大量参数。运行帮助以查看它们：


 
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

![1](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1- pretended-1)

唯一必需的参数是一个或多个输入文件。

![2](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-2)

输出文件名默认为 `out.fa`。

![3](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-3)

输入格式应为 `fasta` 或 `fastq`，默认为前者。

![4](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-4)

默认生成的序列数量为 100。

![5](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-5)

默认最大序列长度为 75 bp。

![6](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-6)

默认最小序列长度为 50 bp。

![7](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-7)

默认 k-mer 长度为 10 bp。

![8](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO1-8)

默认随机种子为 `None` 值。

像往常一样，我创建一个 `Args` 类来表示这些参数。我使用以下 `typing` 导入。注意 `Dict` 将在程序后面使用：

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

![1](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-1)

输入的 `files` 将是一个打开的文件句柄列表。

![2](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-2)

`outfile` 将是一个打开的文件句柄。

![3](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-3)

输入文件的 `file_format` 是一个字符串，如 `fasta` 或 `fastq`。

![4](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-4)

要生成的序列 `num` 数量是一个整数。

![5](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-5)

`min_len` 是一个整数。

![6](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-6)

`max_len` 是一个整数。

![7](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-7)

k-mer 长度的 `k` 是一个整数。

![8](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO2-8)

随机种子可以是 `None` 值或一个整数。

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

    args = parser.parse_args()

    return Args(file=args.file,
                outfile=args.outfile,
                file_format=args.format,
                num=args.num,
                min_len=args.min_len,
                max_len=args.max_len,
                k=args.kmer,
                seed=args.seed)
```

![1](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-1)

`type` 将值限制为可读文本文件，`nargs` 要求一个或多个值。

![2](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-2)

`type` 将值限制为可写文本文件，默认值为 `out.fa`。

![3](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-3)

`choices` 将值限制为 `fasta` 或 `fastq`，默认值为 `fasta`。

![4](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-4)

`type` 将其限制为有效的整数值，默认值为 100。

![5](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-5)

`type` 将其限制为有效的整数值，默认值为 75。

![6](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-6)

`type` 将其限制为有效的整数值，默认值为 50。

![7](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-7)

`type` 将其限制为有效的整数值，默认值为 10。

![8](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO3-8)

`type` 将其限制为有效的整数值，默认值为 `None`。


 
`seed` 的 `type=int` 但默认值为 `None`，这看起来可能有点奇怪，因为 `None` 不是整数。我的意思是，如果用户为 seed 提供了任何值，它必须是有效的整数；否则，该值将为 `None`。这也反映在 `Args.seed` 的定义中，即 `Optional[int]`，表示该值可以是 `int` 或 `None`。注意，这等价于 `typing.Union[int, None]`，即 `int` 类型和 `None` 值的并集。

#### 理解随机种子

该程序在生成序列时存在一定的随机性。我可以从香农的零阶实现开始，即独立随机地选择每个碱基。我可以使用 `random.choice()` 函数来选择一个碱基：

```
>>> bases = list('ACGT')
>>> import random
>>> random.choice(bases)
'G'
```

如果我想生成一个 10 bp 的序列，我可以使用列表推导式配合 `range()` 函数：

```
>>> [random.choice(bases) for _ in range(10)]
['G', 'T', 'A', 'A',random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'T', 'C', 'A', 'C', 'C', 'A', 'G', 'C', 'A', 'G']
```

如果你在计算机上执行上述代码，你很可能看不到与所示相同的结果。幸运的是，这些选择只是伪随机的，因为它们是由随机数生成器（RNG）确定性产生的。真正随机、不可重复的选择将使测试该程序变得不可能。

我可以使用 `seed` 或初始值来强制使后续的伪随机选择变得可预测。如果你阅读 `help(random.seed)`，你会看到"支持的种子类型有 None、int、float、str、bytes 和 bytearray"。例如，我可以使用整数作为种子：

```
>>> random.seed(1)
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['A', 'G', 'A', 'T', 'T', 'T', 'T', 'C', 'A', 'T', 'A', 'T']
```

我也可以使用字符串：

```
>>> random.seed('markov')
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'A', 'G', 'C', 'T', 'A', 'A', 'C', 'G', 'T', 'C', 'C', 'C', 'G', 'G']
```

如果你执行上述代码，你应该会得到所示的确切输出。默认情况下，随机种子是 `None`，你会注意到这是程序的默认值。这与完全不设置种子相同，因此当程序以默认设置运行时将表现为伪随机方式。测试时，我可以提供一个值来产生已知的结果，以验证程序是否正常工作。

注意，我强制用户提供一个整数值。虽然我发现使用整数很方便，但在编写自己的程序时，你可以使用字符串、数字或字节作为种子。只需记住，数字 `4` 和字符串 `'4'` 是两个不同的值，因此会产生不同的结果：

```
>>> random.seed(4) 
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'A', 'T', 'T', 'C', 'A', 'A', 'A', 'T', 'G', 'A', 'C', 'G']
>>> random.seed('4') 
>>> [random.choice(bases) for _ in range(random.randint(10, 20))]
['G', 'A', 'T', 'C', 'G', 'G', 'A', 'G', 'A', 'C', 'C', 'A']
```

使用整数值 `4` 作为种子

使用字符串值 `'4'` 作为种子

随机种子会影响此后每次对 `random` 函数的调用。这会对程序产生 `global`（全局）性的改变，因此应极其谨慎地看待。通常，我会在验证参数后立即在程序中设置随机种子：

```
def main() -> None:
    args = get_args()
    random.seed(args.seed)
```

如果种子是默认值 `None`，这将对 `random` 函数没有影响。如果用户提供了种子，那么所有后续的 `random` 调用都会受到影响。

#### 读取训练文件

程序的第一步是读取训练文件。由于我使用 `argparse` 定义了这个参数，验证输入文件的过程已经处理完毕，我知道我将得到一个 `List[TextIO]`，即一个打开的文件句柄列表。我将使用 `Bio.SeqIO.parse()`，如前几章所述，来读取序列。

从训练文件中，我想生成一个字典，描述每个 k-mer 之后可能出现的加权碱基。我认为使用类型别名来定义几个新类型来描述这一点很有帮助。首先，我想要一个字典，将碱基如 "A" 映射到 0 到 1 之间的浮点值，以描述选择该碱基的概率。我称之为 `WeightedChoice`：

```
WeightedChoice = Dict[str, float]
```

例如，在序列 "ACGTACGC" 中，3-mer "ACG" 后面可以跟 "T" 或 "C"，且可能性相等。我这样表示：

```
>>> choices = {'T': 0.5, 'C': 0.5}
```

接下来，我想要一个类型，将 k-mer "ACG" 映射到其选择。我称之为 `Chain`，因为它代表马尔可夫链：

```
Chain = Dict[str, WeightedChoice]
```

它看起来像这样：

```
>>> weighted = {'ACG': {'T': 0.5, 'C': 0.5}}
```

输入文件中序列的每个 k-mer 都会有一个加权选项字典，用于选择下一个碱基。以下是我如何用它来定义一个读取训练文件的函数：

```
def read_training(fhs: List[TextIO], file_format: str, k: int) -> Chain: 
    """ Read training files, return dict of chains """

    pass 
```

该函数接受一个文件句柄列表、文件的格式以及要读取的 k-mer 大小。它返回类型 `Chain`。

暂时使用 `pass` 什么都不做并返回 `None`。

由于 k-mer 在此解决方案中占有重要地位，你可能想使用第一部分的 `find_kmers()` 函数。作为提醒，对于具有此签名的函数：

```
def find_kmers(seq: str, k: int) -> List[str]:
    """ Find k-mers in string """
```

以下是我会使用的测试：

```
def test_find_kmers() -> None:
    """ Test find_kmers """

    assert find_kmers('ACTG', 2) == ['AC', 'CT', 'TG']
    assert find_kmers('ACTG', 3) == ['ACT', 'CTG']
    assert find_kmers('ACTG', 4) == ['ACTG']
```

我认为，准确了解该函数的输入和预期输出是很有帮助的。在 `tests/unit_test.py` 文件中，你会找到该程序的所有单元测试。以下是该函数的测试：

```
def test_read_training() -> None: 
    """ Test read_training """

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

该函数不接受任何参数并返回 `None`。

定义一个包含 FASTA 格式单个序列的模拟文件句柄。

以 FASTA 格式读取数据，并返回 4-mer 的马尔可夫链。

定义一个包含 FASTQ 格式单个序列的模拟文件句柄。


 
读取 FASTQ 格式的数据，并返回 5-mer 的马尔可夫链。

为了便于理解，我提供了一个名为 `kmer_tiler.py` 的程序，它可以展示给定序列中重叠的 k-mer。第一个测试是 3-mer "ACG" 后面有两个相等的可能选择 "T" 或 "C"，从而形成 4-mer "ACGT" 和 "ACGC"。查看 `kmer_tiler.py` 的输出，我可以看到这两种可能性：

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

"ACG" 后面跟着 "T"

"ACG" 后面跟着 "C"

利用这些信息，我可以创建香农的二阶近似。例如，如果我随机选择 3-mer "ACG" 来开始生成新序列，我可以以相等的概率添加 "T" 或 "C"。根据这些训练数据，我不可能附加 "A" 或 "G"，因为这些模式从未出现过。

这是一个棘手的函数，所以我给你一些提示。首先，你需要在所有文件的所有序列中找到所有的 k-mer。对于每个 k-mer，你需要找到长度为 `k` - 1 的序列的所有可能结尾。也就是说，如果 `k` 是 4，你首先找到所有的 4-mer，然后记录前导 3-mer 如何用最后一个碱基来完成。

我使用了 `collections.Counter`，最终得到如下所示的中间数据结构：

```
{
    'ACG': Counter({'T': 1, 'C': 1}),
    'CGT': Counter({'A': 1}),
    'GTA': Counter({'C': 1}),
    'TAC': Counter({'G': 1})
}
```

由于输入文件都是 DNA 序列，每个 k-mer 最多有 4 种可能的选择。马尔可夫链的关键在于给这些值赋予权重，因此接下来，我需要将每个选项除以选项的总数。对于 "ACG"，有两个可能的值，每个出现一次，所以它们各自的权重为 1/2 或 0.5。我从这个函数返回的数据结构如下所示：

```
{
    'ACG': {'T': 0.5, 'C': 0.5},
    'CGT': {'A': 1.0},
    'GTA': {'C': 1.0},
    'TAC': {'G': 1.0}
}
```

我建议你首先专注于编写一个能通过此测试的函数。

#### 生成序列

接下来，我建议你集中精力使用 `Chain` 来生成新序列。以下是你函数的存根：

```
def gen_seq(chain: Chain, k: int, min_len: int, max_len: int) -> Optional[str]: 
    """ Generate a sequence """

    return '' 
```

该函数接受 `Chain`、k-mer 的大小以及最小和最大序列长度。它可能会返回一个新序列作为字符串，原因我稍后会解释。

目前，返回空字符串。

> 在编写函数存根时，我会交替使用 `pass` 和返回一些虚拟值。这里我使用空字符串，因为函数返回 `str`。目的只是创建一个 Python 可以解析的函数，以便用于测试。此时，我*期望*函数失败。

以下是我为此编写的测试：

```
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

该函数不接受任何参数并返回 `None`。

这是 `read_training()` 函数返回的数据结构。

保存 `random` 模块的当前全局状态。

将状态设置为已知值 `1`。

验证是否生成了正确的序列。

将状态设置为另一个已知值 `2`。

验证是否生成了正确的序列。

将 `random` 模块恢复到任何先前的状态。

> 如前所述，调用 `random.seed()` 会全局修改 `random` 模块的状态。我使用 `random.getstate()` 在修改之前保存当前状态，然后在测试完成后恢复该状态。

这是一个棘手的函数，所以我给你一些指导。你首先需要随机选择要生成的序列长度。我建议使用 `random.randint()` 函数。注意上下限都是包含的：

```
>>> min_len, max_len = 5, 10
>>> import random
>>> seq_len = random.randint(min_len, max_len)
>>> seq_len
9
```

接下来，你应该使用马尔可夫 `Chain` 结构中的一个键来初始化序列。注意需要将 `list(chain.keys())` 强制转换，以避免出现 "`dict_keys` object is not subscriptable" 错误：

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

我决定设置一个循环，条件是序列长度小于所选序列长度：

```
>>> while len(seq) < seq_len:
...     break
...
```

在循环内部，我会持续追加碱基。要选择每个新碱基，我需要获取不断增长的序列的最后 `k` - 1 个碱基，这可以使用列表切片和负索引来实现：

```
>>> while len(seq) < seq_len:
...     prev = seq[-1 * (k - 1):]
...     print(prev)
...     break
...
ACG
```

如果这个先前的值出现在给定的链中，那么我可以使用 `random.choices()` 函数选择下一个碱基。如果你阅读 `help(random.choices)`，你会看到这个函数接受一个 `population` 用于选择，选择时要考虑的 `weights`，以及要返回的选择数量 `k`。给定 k-mer 的链的键就是 population：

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

注意需要使用 `list()` 强制转换键和值，而且 `random.choices()` 总是返回 `list`，即使你只要求一个，所以你需要选择第一个值：

```
>>> from random import choices
>>> next = choices(population=list(pop), weights=list(weights), k=1)
>>> next
['T']
```

我可以将其追加到序列中：

```
>>> seq += next[0]
>>> seq
'ACGT'
```


 
循环会一直重复，直到序列长度正确，或者我选中的前一个值在链中不存在。下一次进入循环时，`prev` 3-mer 将是 "CGT"，因为这是 `seq` 的最后 3 个碱基。碰巧 "CGT" 是 `chain` 中的一个键，但有时你可能会发现无法继续序列，因为下一个 k-mer 在 `chain` 中不存在。在这种情况下，你可以退出循环并从函数返回 `None`，这就是 `gen_seq()` 函数签名返回 `Optional[str]` 的原因。我不希望函数返回太短的序列。我建议在这个函数通过单元测试之前不要继续。

#### 构建程序

一旦你能够读取训练文件并使用马尔可夫链算法生成新序列，你就可以将新序列打印到输出文件了。以下是我的程序的大致工作流程：

```
def main() -> None:
    args = get_args()
    random.seed(args.seed)
    chains = read_training(...)
    seqs = calls to gen_seq(...)
    print each sequence to the output file
    print the final status
```

注意，程序只会生成 FASTA 输出，并且每个序列的 ID 应从 1 开始编号。也就是说，你的输出文件应该类似这样：

```
>1
GGATTAGATA
>2
AGTCAACG
```

测试套件相当大，因为需要检查的选项很多。我建议你运行 `make test` 或阅读 `Makefile` 以查看更长的命令，确保你正确运行了所有单元测试和集成测试。

### 解决方案

这个程序我只提供一种解决方案，因为它已经足够复杂了。我先从读取训练文件的函数开始：

```
def read_training(fhs: List[TextIO], file_format: str, k: int) -> Chain:
    """ Read training files, return dict of chains """

    counts: Dict[str, Dict[str, int]] = defaultdict(Counter) 
    for fh in fhs: 
        for rec in SeqIO.parse(fh, file_format): 
            for kmer in find_kmers(str(rec.seq), k): 
                counts[kmer[:k - 1]][kmer[-1]] += 1 

    def weight(freqs: Dict[str, int]) -> Dict[str, float]: 
        total = sum(freqs.values()) 
        return {base: freq / total for base, freq in freqs.items()} 

    return {kmer:reich(freqs) for kmer, freqs in counts.items()} 
```

![1](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-1)

初始化一个+C1:C2 一个字典来存储马尔可夫链。

![2](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-2)

遍历每个文件句柄。

![3](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-3)

遍历文件句柄中的每个序列。

![4](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-4)

遍历序列中的每个 k-mer。

![5](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-5)

使用 k-mer 的前缀作为马尔可夫链的键，增加最后一个碱基的计数。

![6](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-6)

定义一个函数，将计数转换为加权值。

![7](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-7)

计算碱基的总数。

![8](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-8)

将每个碱基的频率除以总数。

![9](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO10-9)

使用字典推导式将原始计数转换为权重。

这里使用了第一部分的 `find_kmers()` 函数，它是

```
def find_kmers(seq: str, k: int) -> List[str]:
    """ Find k-mers in string """

    n = len(seq) - k + 1 
    return [] if n < 1 else [seq[i:i + k] for i in range(n)] 
```

![1](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO11-1)

k-mer 的数量等于序列长度减去 *k* 再加 1。

![2](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO11-2)

使用列表推导式从序列中选取所有 k-mer。

以下是我编写的 `gen_seq()` 函数，用于生成单个序列：

```
def gen_seq(chains: Chain, k: int, min_len: int, max_len: int) -> Optional[str]:
    """ Generate a sequence """

    seq = random.choice(list(chains.keys())) 
    seq_len = random.randint(min_len, max_len) 

    while len(seq) < seq_len: 
        prev = seq[-1 * (k - 1):] 
        if choices := chains.get(prev): 
            seq += random.choices(population=list(choices.keys()), 
                                  weights=list(choices.values()),
                                  k=1)[0]
        else:
            break 

    return seq if len(seq) >= min_len else None 
```

![1](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-1)

将序列初始化为从链的键中随机选择的一个值。

![2](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-2)

选择序列的长度。

![3](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-3)

当序列长度小于期望长度时执行循环。

![4](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-4)

选择最后 *k* - 1 个碱基。

![5](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-5)

尝试获取该 k-mer 的选择列表。

![6](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-6)

使用加权选择随机选择下一个碱基。

![7](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-7)

如果在链中找不到该 k-mer，则退出循环。

![8](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO12-8)

如果新序列足够长则返回它，否则返回 `None`。

为了整合所有这些，这是我的 `main()` 函数：

```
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

![1](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-1)

设置随机种子。

![2](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-2)

使用给定格式和给定大小 *k* 读取训练文件。如果序列短于 *k*，这可能会失败。

![3](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-3)

创建一个生成器来生成序列。

![4](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-4)

使用 `filter()` 并以 `None` 为谓词，从 `seqs` 生成器中移除假值元素。使用 `enumerate()` 从 1 而不是 0 开始遍历索引位置和序列。

![5](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-5)

使用索引位置作为 ID，以 FASTA 格式打印序列。


 
 ![6](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-6)

如果已生成足够数量的序列，则跳出循环。

![7](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-7)

打印最终状态。

![8](img/#ch17.xhtml_co_dna_synthesizer__creating_synthetic_data_with_markov_chains_CO13-8)

让用户知道为什么无法生成序列。

我想花点时间解释一下前面代码中的生成器。我使用`range()`函数来生成所需数量的序列。我本可以使用列表推导式，像这样：

```
>>> from solution import gen_seq, read_training
>>> import io
>>> f1 = io.StringIO('>1\nACGTACGC\n')
>>> chain = read_training([f1], 'fasta', k=4)
>>> [gen_seq(chain, k=4, min_len=3, max_len=5) for _ in range(3)]
['CGTACG', 'CGTACG', 'TACGTA']
```

列表推导式会强制在继续下一行之前创建所有序列。如果我要创建数百万个序列，程序会在此处阻塞，而且很可能需要使用大量内存来存储所有序列。

如果我将列表推导式的方括号`[]`替换为括号`()`，那么它就变成了一个惰性生成器：

```
>>> seqs = (gen_seq(chain, k=4, min_len=3, max_len=5) for _ in range(num))
>>> type(seqs)
<class 'generator'>
```

我仍然可以通过迭代值来像列表 uilist 一样处理它，但这些值只在需要时才会产生。这意味着创建生成器的行几乎可以立即执行，然后继续进入`for`循环。此外，程序只使用产生下一个序列所需的内存。

使用`range()`和序列数量存在一个小问题，那就是我知道`gen_seq()`函数有时可能会返回`None`，以表明随机选择导致了一条无法产生足够长序列的链。我需要生成器无上限地运行，并且我会编写代码在生成足够数量的序列时停止请求序列。我可以使用`itertools.count()`来创建无限序列，并使用`filter()`配合`None`作为谓词来移除假值元素：

```
>>> seqs = ['ACGT', None, 'CCCGT']
>>> list(filter(None, seqs))
['ACGT', 'CCCGT']
```

我可以运行最终程序，使用默认设置创建输出文件：

```
$ ./synth.py tests/inputs/*
Done, see output in "out.fa".
```

然后使用第 15 章的`seqmagique.py`来验证它是否生成了正确数量的序列，且长度在预期范围内：

```
$ ../15_seqmagique/seqmagique.py out.fa
name      min_len    max_len    avg_len    num_seqs
out.fa         50         75      63.56         100
```

太棒了。

### 进阶探索

*   添加一个序列`--type`选项，用于生成 DNA 或 RNA。

既然你已经了解了马尔可夫链，你可能会有兴趣看看它们在生物信息学的其他领域是如何使用的。例如，[HMMER](http://hmmer.org/)工具使用隐马尔可夫模型在序列数据库中寻找同源物并创建序列比对。

### 回顾

*   随机种子用于复现伪随机选择。

*   马尔可夫链可用于编码图中节点转移到另一个节点或状态的概率。

*   列表推导式可以通过将方括号替换为括号来变成惰性生成器。
