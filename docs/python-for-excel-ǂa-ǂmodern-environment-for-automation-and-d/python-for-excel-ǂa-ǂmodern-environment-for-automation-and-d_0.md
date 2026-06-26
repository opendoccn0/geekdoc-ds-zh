# Excel 的 Python：自动化与数据分析的现代环境

## 前言

微软在 [UserVoice](https://excel.uservoice.com/forums/304921-excel-for-windows-desktop-application/filters/top) 上运行着一个关于 Excel 的反馈论坛，每个人都可以提交新想法供他人投票。得票最高的功能请求是“将 Python 作为 Excel 的脚本语言”，其票数大约是第二高功能请求的两倍。尽管自 2015 年该想法提出以来并未有实质性进展，但在 2020 年底，当 Python 的创造者 Guido van Rossum [发推文](https://twitter.com/gvanrossum/status/1326932991566700549) 表示他的“退休生活很无聊”并即将加入微软时，Excel 用户们重新燃起了希望。我不知道他的加入是否会对 Excel 与 Python 的整合产生影响。然而，我确实知道是什么让这种组合如此引人入胜，以及你如何能够从今天开始一起使用 Excel 和 Python。简而言之，这就是本书的核心内容。

*Python for Excel* 故事背后的主要驱动力在于我们生活在一个数据驱动的世界。如今，海量数据集对每个人、关于每件事都触手可及。通常，这些数据集如此庞大，以至于无法再放入电子表格中。几年前，这可能被称为*大数据*，但如今，一个包含数百万行的数据集已不足为奇。Excel 已经进化以应对这一趋势：它引入了 *Power Query* 来加载和清理无法放入电子表格的数据集，以及 *Power Pivot*，一个用于对这些数据集进行数据分析并呈现结果的加载项。Power Query 基于 *Power Query M 公式语言*，而 Power Pivot 则使用*数据分析表达式*（DAX）来定义公式。如果你还想在 Excel 文件中自动化一些操作，那么你会使用 Excel 的内置自动化语言 *Visual Basic for Applications*（VBA）。也就是说，对于相当简单的任务，你最终可能需要使用 VBA、M 和 DAX。这里的一个问题是，所有这些语言都只在微软世界中为你服务，最突出的是在 Excel 和 Power BI 中（我将在第 1 章简要介绍 Power BI）。

另一方面，Python 是一种通用编程语言，已成为分析师和数据科学家最受欢迎的选择之一。如果你将 Python 与 Excel 结合使用，你就能够使用一种在各个方面都表现出色的编程语言，无论是自动化 Excel、访问和准备数据集，还是执行数据分析和可视化任务。最重要的是，你可以在 Excel 之外重用你的 Python 技能：如果你需要扩展计算能力，你可以轻松地将你的量化模型、模拟或机器学习应用迁移到云端，那里几乎无限的计算资源正等着你。

## 我为何写这本书

通过我在 `xlwings`（本书第四部分将介绍的 Excel 自动化包）上的工作，我与许多使用 Python 处理 Excel 的用户保持着密切联系——无论是通过 GitHub 上的[问题跟踪器](https://github.com/xlwings/xlwings/issues)、[StackOverflow](https://stackoverflow.com) 上的问题，还是在聚会或会议等线下活动中。

我经常被问到推荐入门 Python 的资源。虽然 Python 入门资料肯定不缺，但它们往往要么过于宽泛（不涉及数据分析），要么过于专业（完整的科学入门）。然而，Excel 用户往往处于中间地带：他们当然处理数据，但完整的科学入门可能过于技术化。他们也经常有特定的需求和问题，而这些在现有资料中得不到解答。其中一些问题是：

*   哪个 Python-Excel 包适用于哪个任务？
*   如何将我的 Power Query 数据库连接迁移到 Python？
*   Python 中与 Excel 的自动筛选或数据透视表等效的功能是什么？

我写这本书是为了让你从零 Python 知识开始，能够自动化以 Excel 为中心的任务，并在 Excel 中利用 Python 的数据分析和科学计算工具，无需任何绕弯路。

## 本书适合谁

如果你是一位高级 Excel 用户，希望用现代编程语言突破 Excel 的限制，那么本书适合你。最典型的情况是，你每个月花费数小时下载、清理并将大量数据复制/粘贴到关键业务电子表格中。虽然克服 Excel 限制的方法有多种，但本书将重点介绍如何使用 Python 完成此任务。

你应该具备基本的编程理解：如果你已经编写过函数或 for 循环（无论使用哪种编程语言），并且了解整数或字符串是什么，这会很有帮助。如果你习惯于编写复杂的单元格公式或有调整录制的 VBA 宏的经验，你甚至可能能够掌握本书。不过，你不需要任何 Python 特定的经验，因为我们将对所有使用的工具进行介绍，包括 Python 本身的介绍。

如果你是一位经验丰富的 VBA 开发人员，你会发现本书中经常将 Python 与 VBA 进行比较，这将帮助你避开常见的陷阱并快速上手。

如果你是一位 Python 开发人员，需要了解 Python 处理 Excel 应用程序和 Excel 文件的不同方式，以便根据业务用户的需求选择正确的包，本书也会对你有所帮助。

## 本书的组织结构

在本书中，我将向你展示 *Python for Excel* 故事的各个方面，分为四个部分：

第一部分：Python 入门



本部分首先探讨 Python 为何能成为 Excel 如此愉快的伴侣，然后介绍本书将使用的工具：Anaconda Python 发行版、Visual Studio Code 和 Jupyter 笔记本。本部分还将教授你足够的 Python 知识，以便掌握本书的其余内容。

## 第二部分：pandas 入门

pandas 是 Python 进行数据分析的首选库。我们将学习如何用 Jupyter 笔记本和 pandas 的组合来替代 Excel 工作簿。通常，pandas 代码比 Excel 工作簿更易于维护且效率更高，并且可以处理无法放入电子表格的数据集。与 Excel 不同，pandas 允许你在任何地方运行代码，包括云端。

## 第三部分：无需 Excel 即可读写 Excel 文件

本部分介绍如何使用以下 Python 包之一来操作 Excel 文件：pandas、OpenPyXL、XlsxWriter、pyxlsb、xlrd 和 xlwt。这些包能够直接在磁盘上读写 Excel 工作簿，从而替代 Excel 应用程序：由于不需要安装 Excel，它们可以在 Python 支持的任何平台上运行，包括 Windows、macOS 和 Linux。读取包的典型用例是读取每天早上从外部公司或系统收到的 Excel 文件，并将其内容存储在数据库中。写入包的典型用例是为几乎所有应用程序中都有的著名*导出到 Excel*按钮提供背后的功能。

## 第四部分：使用 xlwings 编程 Excel 应用程序

在本部分，我们将学习如何使用 Python 与`xlwings`包来自动化 Excel 应用程序，而不是在磁盘上读写 Excel 文件。因此，本部分要求你本地安装 Excel。我们将学习如何打开 Excel 工作簿并在我们眼前操作它们。除了通过 Excel 读写文件外，我们还将构建交互式 Excel 工具：这些工具允许我们点击按钮，让 Python 执行例如计算量大的计算——这可能是你以前用 VBA 宏完成的操作。我们还将学习如何用 Python 而不是 VBA 编写用户定义函数^(1)（UDFs）。

理解读写 Excel*文件*（第三部分）和编程 Excel*应用程序*（第四部分）之间的根本区别非常重要，如图 P-1 所示。

![pyfe 0001](img/pyfe_0001.png)

###### 图 P-1. 读写 Excel 文件（第三部分）与编程 Excel（第四部分）

由于第三部分不需要安装 Excel，因此所有操作都可以在 Python 支持的所有平台上进行，主要是 Windows、macOS 和 Linux。然而，第四部分仅适用于 Microsoft Excel 支持的平台，即 Windows 和 macOS，因为代码依赖于本地安装的 Microsoft Excel。

# Python 和 Excel 版本

本书基于 Python 3.8，这是在撰写本文时随 Anaconda Python 发行版最新版本附带的 Python 版本。如果你想使用更新版本的 Python，请按照[书籍主页](https://www.xlwings.org/book)上的说明操作，但请确保不要使用更旧的版本。如果 Python 3.9 有变化，我偶尔会进行说明。

本书还要求你使用现代版本的 Excel，即 Windows 上至少为 Excel 2007，macOS 上至少为 Excel 2016。随 Microsoft 365 订阅附带的本地安装版 Excel 也能完美运行——事实上，我甚至推荐它，因为它具有其他版本 Excel 中没有的最新功能。这也是我撰写本书时使用的版本，因此如果你使用其他版本的 Excel，有时可能会在菜单项的名称或位置上看到细微差别。

# 本书中使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL 和电子邮件地址。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、文件名、文件扩展名、数据库、数据类型、环境变量、语句和关键字。

**`等宽粗体`**

显示用户应按字面意思输入的命令或其他文本。

*`等宽斜体`*

显示应替换为用户提供的值或由上下文确定的值的文本。

###### 提示

此元素表示提示或建议。

###### 注意

此元素表示一般说明。

###### 警告

此元素表示警告或注意事项。

# 使用代码示例

我维护着一个[主页](https://www.xlwings.org/book)，其中包含帮助你使用本书的额外信息。请务必查看，尤其是在遇到问题时。

补充材料（代码示例、练习等）可从[*https://github.com/fzumstein/python-for-excel*](https://github.com/fzumstein/python-for-excel)下载。要下载此*配套仓库*，请点击绿色的`Code`按钮，然后选择`Download ZIP`。下载后，在 Windows 上右键单击该文件并选择`Extract All`，将包含的文件解压到一个文件夹中。在 macOS 上，只需双击文件即可解压。如果你知道如何使用 Git，也可以使用 Git 将仓库克隆到本地硬盘。你可以将文件夹放在任何地方，但我在本书中会偶尔这样引用它：

```
C:\Users\username\python-for-excel
```

请注意，在 Windows 上只需下载并解压 ZIP 文件，最终会得到一个类似于这样的文件夹结构（注意重复的文件夹名称）：

```
C:\...\Downloads\python-for-excel-1st-edition\python-for-excel-1st-edition
```

将此文件夹的内容复制到你在`C:\Users\username\python-for-excel`下创建的文件夹中，可能会让你更容易跟随操作。macOS 上的情况相同，即将文件复制到`/Users/username/python-for-excel`。

如果你有技术问题或使用代码示例时遇到问题，请发送电子邮件至*bookquestions@oreilly.com*。

本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在程序和文档中使用它。除非你复制了大部分代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O'Reilly 书籍中的示例则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量示例代码纳入产品文档则需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和 ISBN。例如：“*Python for Excel* by Felix Zumstein (O’Reilly). Copyright 2021 Zoomer Analytics LLC, 978-1-492-08100-5。”

如果你觉得你对代码示例的使用超出了合理使用或上述许可的范围，请随时通过*permissions@oreilly.com*联系我们。

# O'Reilly 在线学习

###### 注意

40 多年来，[*O'Reilly Media*](http://oreilly.com)一直提供技术和业务培训、知识和见解，帮助企业取得成功。



我们独特的专家与创新者网络，通过书籍、文章以及我们的在线学习平台分享他们的知识与专长。O'Reilly 的在线学习平台为您提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的海量文本与视频资源。欲了解更多信息，请访问 [`oreilly.com`](http://oreilly.com)。

# 如何联系我们

请将有关本书的意见和问题寄给出版商：

*   O’Reilly Media, Inc.

*   1005 Gravenstein Highway North

*   Sebastopol, CA 95472

*   800-998-9938（美国或加拿大）

*   707-829-0515（国际或本地）

*   707-829-0104（传真）

我们为本书设有网页，列出了勘误、示例及任何附加信息。您可以通过 [`oreil.ly/py4excel`](https://oreil.ly/py4excel) 访问此页面。

发送电子邮件至 bookquestions@oreilly.com 可对本书发表评论或提出技术问题。

欲了解更多关于我们的书籍、课程、会议和新闻的信息，请访问我们的网站 [`www.oreilly.com`](http://www.oreilly.com)。

在 Facebook 上找到我们：[`facebook.com/oreilly`](http://facebook.com/oreilly)

在 Twitter 上关注我们：[`twitter.com/oreillymedia`](http://twitter.com/oreillymedia)

在 YouTube 上观看我们：[`www.youtube.com/oreillymedia`](http://www.youtube.com/oreillymedia)

# 致谢

作为一名初次写作的作者，我非常感激一路上得到的许多人的帮助——他们让这段旅程变得轻松了许多！

在 O'Reilly，我要感谢我的编辑 Melissa Potter，她在保持我的动力和进度方面做得非常出色，并帮助我将这本书整理成可读的形式。我还要感谢 Michelle Smith，她与我合作完成了最初的图书提案，以及 Daniel Elfanbaum，他不厌其烦地回答我的技术问题。

非常感谢我所有的同事、朋友和客户，他们投入了大量时间阅读我最早的草稿版本。他们的反馈对于使本书更易于理解至关重要，其中一些案例研究的灵感来源于他们与我分享的真实世界 Excel 问题。我要感谢 Adam Rodriguez、Mano Beeslar、Simon Schiegg、Rui Da Costa、Jürg Nager 和 Christophe de Montrichard。

我还从 O'Reilly 在线学习平台发布的早期版本读者那里获得了有益的反馈。感谢 Felipe Maion、Ray Doue、Kolyu Minevski 和 David Ruggles！

我非常幸运，这本书得到了高水平技术审阅者的评审，我非常感谢他们在巨大的时间压力下付出的辛勤工作。感谢你们所有的帮助，Jordan Goldmeier、George Mount、Andreas Clenow、Werner Broennimann 和 Eric Moreira！

特别感谢 Björn Stiel，他不仅是一位技术审阅者，我还从他那里学到了许多我在本书中撰写的内容。我很享受过去几年与你的合作！

最后但同样重要的是，我要向 Eric Reynolds 表示感谢，他在 2016 年将他的`ExcelPython`项目合并到了`xlwings`代码库中，并完全重写了我早期糟糕的`xlwings` API，将其转变为在我看来拥有当今最优美 API 的 Excel-Python 包。

^(1) Microsoft 已开始使用*自定义函数*一词来代替 UDF。但在本书中，我仍然称它们为 UDF。

# 第一部分. Python 简介

# 第一章. 为什么选择 Python 与 Excel 配合使用？

通常，Excel 用户在遇到限制时才会开始质疑他们的电子表格工具。一个典型的例子是，当 Excel 工作簿包含大量数据和公式，导致其运行缓慢或在最坏的情况下崩溃。然而，在情况恶化之前质疑你的设置是有道理的：如果你处理的是关键任务工作簿，错误可能导致财务或声誉损失，或者你每天花费数小时手动更新 Excel 工作簿，那么你应该学习如何使用编程语言来自动化你的流程。自动化消除了人为错误的风险，并让你能够将时间投入到比将数据复制/粘贴到 Excel 电子表格更有成效的任务上。

在本章中，我将给你几个理由，说明为什么 Python 是与 Excel 结合使用的绝佳选择，以及与 Excel 内置的自动化语言 VBA 相比有何优势。在介绍 Excel 作为一种编程语言并理解其特性之后，我将指出使 Python 比 VBA 强大得多的具体特性。不过，首先让我们快速了解一下我们两位主角的起源！

在计算机技术方面，Excel 和 Python 都已经存在了很长时间：Excel 于 1985 年由 Microsoft 首次推出——这可能会让许多人感到惊讶——它最初仅适用于 Apple Macintosh。直到 1987 年，Microsoft Windows 才以 Excel 2.0 的形式推出了其第一个版本。然而，Microsoft 并不是电子表格市场的先行者：VisiCorp 于 1979 年推出了*VisiCalc*，随后 Lotus Software 于 1983 年推出了*Lotus 1-2-3*。而且 Microsoft 也不是以 Excel 起步的：三年前，他们发布了*Multiplan*，一个可以在 MS-DOS 和一些其他操作系统上使用，但不能在 Windows 上使用的电子表格程序。

Python 诞生于 1991 年，仅比 Excel 晚六年。虽然 Excel 很早就流行起来，但 Python 花了更长的时间才在某些领域（如 Web 开发或系统管理）得到采用。2005 年，随着*NumPy*（一个用于基于数组的计算和线性代数的包）的首次发布，Python 开始成为科学计算的一个严肃选择。NumPy 结合了两个前身包，因此将所有围绕科学计算的开发工作整合到一个项目中。如今，它构成了无数科学包的基础，包括*pandas*，该包于 2008 年发布，在很大程度上促成了 Python 在 2010 年后开始在数据科学和金融领域的广泛采用。得益于 pandas，Python 与 R 一起，已成为数据分析、统计和机器学习等数据科学任务最常用的语言之一。

Python 和 Excel 都是很久以前发明的，这并不是它们唯一的共同点：Excel 和 Python 也都是一种编程语言。虽然你可能对 Python 是编程语言并不感到惊讶，但对于 Excel，这可能需要解释一下，我将在接下来的内容中为你说明。

# Excel 是一种编程语言

本节首先将 Excel 作为一种编程语言进行介绍，这将帮助你理解为什么电子表格问题会定期出现在新闻中。然后，我们将看看软件开发社区中出现的一些最佳实践，这些实践可以让你避免许多典型的 Excel 错误。最后，我们将简要介绍 Power Query 和 Power Pivot，这是两个现代 Excel 工具，涵盖了我们将使用 pandas 来替代的那类功能。



如果你使用 Excel 不仅仅是为了列购物清单，那你肯定用过像 `=SUM(A1:A4)` 这样的函数来对单元格区域求和。如果你稍加思考其工作原理，就会注意到一个单元格的值通常依赖于一个或多个其他单元格，而这些单元格可能又使用了依赖于其他单元格的函数，如此嵌套下去。这种嵌套函数调用的方式与其他编程语言并无二致，只不过你是在单元格中编写代码，而非文本文件。如果这还不足以说服你：2020 年底，微软宣布引入 *lambda 函数*，允许你在 Excel 自己的公式语言中编写可复用的函数，即无需依赖 VBA 等其他语言。据 Excel 产品负责人 Brian Jones 所言，这是让 Excel 成为一门“真正”编程语言的最后一块拼图。^(1) 这也意味着，Excel 用户其实应该被称为 Excel 程序员！

不过，Excel 程序员有个特别之处：他们大多数是业务用户或领域专家，没有接受过正规的计算机科学教育。他们可能是交易员、会计师或工程师，仅举几例。他们的电子表格工具旨在解决业务问题，常常忽略了软件开发的最佳实践。因此，这些电子表格工具常常将输入、计算和输出混合在同一张工作表上，可能需要执行一些非显而易见的步骤才能正常工作，并且关键的更改是在没有任何安全网的情况下完成的。换句话说，这些电子表格工具缺乏坚实的应用架构，且常常没有文档记录和测试。有时，这些问题会产生灾难性的后果：如果你在下单交易前忘记重新计算你的交易工作簿，你可能会买卖错误数量的股票，从而导致亏损。而如果你交易的不仅仅是自己的钱，我们可能会在新闻中读到相关报道，正如我们接下来将看到的。

## Excel 在新闻中

Excel 是新闻中的常客，仅在我撰写本书期间，就有两则新故事登上了头条。第一则关于 HUGO 基因命名委员会，他们重命名了几个基因，以免被 Excel 误读为日期。例如，为防止基因 `MARCH1` 被转换为 `1-Mar`，它被重命名为 `MARCHF1`。^(2) 在第二则故事中，Excel 被指责导致英格兰 16,000 份 Covid-19 检测结果延迟上报。问题出在检测结果被写入了旧版 Excel 文件格式（`xls`），该格式限制在大约 65,000 行。这意味着超出此限制的大型数据集会被直接截断。^(3) 虽然这两个故事展示了 Excel 在当今世界持续的重要性和主导地位，但可能没有其他“Excel 事件”比“伦敦鲸”更出名了。

*伦敦鲸* 是一位交易员的绰号，他的交易失误迫使摩根大通在 2012 年宣布了高达 60 亿美元的惊人亏损。这次爆仓的根源是一个基于 Excel 的风险价值模型，该模型严重低估了其投资组合之一的真实亏损风险。《摩根大通管理特别工作组关于 2012 年首席信息官亏损的报告》^(4)（2013 年）提到，“该模型通过一系列 Excel 电子表格运行，这些表格必须通过将数据从一个电子表格复制粘贴到另一个电子表格的过程手动完成”。除了这些操作问题，他们还有一个逻辑错误：在一次计算中，他们除以的是总和而不是平均值。

如果你想了解更多此类故事，请查看 [恐怖故事](http://www.eusprig.org/horror-stories.htm)，这是由欧洲电子表格风险兴趣小组（EuSpRIG）维护的网页。

为了防止你的公司以类似的故事登上新闻，接下来让我们看看一些能让你使用 Excel 工作更安全的最佳实践。

## 编程最佳实践

本节将向你介绍最重要的编程最佳实践，包括关注点分离、DRY 原则、测试和版本控制。正如我们将看到的，当你开始将 Python 与 Excel 一起使用时，遵循这些原则会更容易。

### 关注点分离

编程中最重要的设计原则之一是 *关注点分离*，有时也称为 *模块化*。它意味着一组相关的功能应该由程序的一个独立部分来处理，这样就可以在不影响应用程序其余部分的情况下轻松替换它。在最高层次上，应用程序通常分为以下几层：^(5)

*   表示层

*   业务层

*   数据层

为了解释这些层，考虑一个简单的货币转换器，如 图 1-1 所示。你可以在配套代码库的 `xl` 文件夹中找到 Excel 文件。

![pyfe 0101](img/pyfe_0101.png)

###### 图 1-1\. currency_converter.xlsx

应用程序的工作方式如下：在单元格 `A4` 和 `B4` 中分别输入 `金额` 和 `货币`，Excel 将在单元格 `D4` 中将其转换为美元。许多电子表格应用程序遵循这样的设计，并被企业每天使用。让我将应用程序分解为它的各层：

表示层

这是你看到并与之交互的部分，即用户界面：单元格 `A4`、`B4` 和 `D4` 的值及其标签构成了货币转换器的表示层。

业务层

这一层处理特定于应用程序的逻辑：单元格 `D4` 定义了金额如何转换为美元。公式 `=A4 * VLOOKUP(B4, F4:G11, 2, FALSE)` 转换为 `金额 x 汇率`。

数据层

顾名思义，这一层负责访问数据：单元格 `D4` 中的 `VLOOKUP` 部分就在执行这项工作。

数据层从从单元格 `F3` 开始的汇率表中访问数据，该表充当这个小型应用程序的数据库。如果你仔细观察，可能已经注意到单元格 `D4` 出现在所有三层中：这个简单的应用程序将表示层、业务层和数据层混合在一个单元格中。对于这个简单的货币转换器来说，这不一定是个问题，但通常，一个开始时很小的 Excel 文件很快就会变成一个更大的应用程序。如何改善这种情况？大多数专业的 Excel 开发资源建议你为每一层使用单独的工作表，在 Excel 术语中通常称为 *输入*、*计算* 和 *输出*。通常，这会与为每一层定义特定的颜色代码相结合，例如，所有输入单元格使用蓝色背景。在 第 11 章 中，我们将基于这些层构建一个真正的应用程序：Excel 将作为表示层，而业务层和数据层将移至 Python，在那里更容易正确地组织你的代码。

现在你知道了关注点分离的含义，让我们来看看 DRY 原则是什么！

### DRY 原则

Hunt 和 Thomas 的《程序员修炼之道》（Pearson Education）推广了 DRY 原则：*不要重复自己*。没有重复的代码意味着更少的代码行和更少的错误，这使得代码更易于维护。如果你的业务逻辑存在于单元格公式中，实际上不可能应用 DRY 原则，因为没有机制允许你在另一个工作簿中重用它。不幸的是，这意味着开始一个新的 Excel 项目的常见方式是从上一个项目或模板复制工作簿。



如果你编写 VBA 代码，最常见的可复用代码形式是函数。例如，函数允许你从多个宏中访问同一代码块。如果你有多个经常使用的函数，可能希望在工作簿之间共享它们。在工作簿间共享 VBA 代码的标准工具是加载项，但 VBA 加载项缺乏可靠的分发和更新机制。虽然微软推出了 Excel 内部加载项商店来解决这个问题，但这仅适用于基于 JavaScript 的加载项，因此对 VBA 开发者来说并非可行选项。这意味着在 VBA 中使用复制/粘贴方法仍然非常普遍：假设你需要在 Excel 中使用*三次样条*函数。三次样条函数是一种基于坐标系中几个给定点进行曲线插值的方法，固定收益交易员常用它来根据几个已知的期限/利率组合推导整个期限结构的利率曲线。如果你在网上搜索"Cubic Spline Excel"，很快就能找到实现该功能的 VBA 代码页面。问题在于，这些函数通常由个人编写，可能出于良好意图但缺乏正式文档和测试。它们或许对大多数输入有效，但遇到不常见的边缘情况呢？如果你交易着数百万美元的固定收益投资组合，你需要确保代码的可靠性。至少当内部审计人员发现代码来源时，你会听到这样的要求。

Python 通过使用包管理器使代码分发变得容易，正如我们将在本章最后一节看到的。但在那之前，让我们继续探讨测试——这是稳健软件开发的基石之一。

### 测试

当你要求 Excel 开发者测试他们的工作簿时，他们很可能会进行一些随机检查：点击按钮查看宏是否仍按预期工作，或修改几个输入检查输出是否合理。然而，这是一种高风险策略：Excel 使得引入难以发现的错误变得非常容易。例如，你可能用硬编码值覆盖了公式，或者忘记调整隐藏列中的公式。

当你要求专业软件开发者测试代码时，他们会编写*单元测试*。顾名思义，这是测试程序各个组件的机制。例如，单元测试确保程序的单个函数正常工作。大多数编程语言都提供自动运行单元测试的方法。运行自动化测试将显著提高代码库的可靠性，并合理确保你在编辑代码时不会破坏当前正常工作的功能。

查看图 1-1 中的货币转换工具，你可以编写一个测试来检查单元格`D4`中的公式是否在以下输入下正确返回 105 美元：金额 100 欧元，EURUSD 汇率 1.05。这为什么有帮助？假设你不小心删除了包含转换公式的单元格`D4`，需要重写它——你没有将金额乘以汇率，而是除以它（毕竟处理货币可能令人困惑）。当你运行上述测试时，由于 100 欧元/1.05 不再等于测试预期的 105 美元，测试会失败。这样，你可以在将电子表格交给用户之前检测并修复公式。

几乎所有传统编程语言都提供一种或多种测试框架来轻松编写单元测试——但 Excel 没有。幸运的是，单元测试的概念足够简单，通过将 Excel 与 Python 连接，你可以使用 Python 强大的单元测试框架。虽然更深入地介绍单元测试超出了本书范围，但我邀请你查看我的[博客文章](https://www.xlwings.org/blog/unittests-for-microsoft-excel)，其中我通过实际示例引导你了解这个主题。

单元测试通常设置为在将代码提交到版本控制系统时自动运行。下一节将解释什么是版本控制系统，以及为什么它们难以与 Excel 文件配合使用。

### 版本控制

专业程序员的另一个特点是使用*版本控制*或*源代码控制*系统。*版本控制系统*（VCS）跟踪源代码随时间的变化，允许你查看谁在何时更改了什么以及原因，并允许你随时恢复到旧版本。如今最流行的版本控制系统是[Git](https://git-scm.com)。它最初是为了管理 Linux 源代码而创建的，此后征服了编程世界——甚至微软在 2017 年也采用 Git 来管理 Windows 源代码。相比之下，在 Excel 世界中，迄今为止最流行的版本控制系统是以文件夹形式存在的，文件像这样归档：

```
currency_converter_v1.xlsx
currency_converter_v2_2020_04_21.xlsx
currency_converter_final_edits_Bob.xlsx
currency_converter_final_final.xlsx
```

如果 Excel 开发者像这个示例一样遵循文件命名约定，这本身没有问题。但将文件版本历史保存在本地，你就无法享受源代码控制的重要方面，如更轻松的协作、同行评审、签核流程和审计日志。如果你想让工作簿更安全、更稳定，就不应错过这些功能。通常，专业程序员将 Git 与基于 Web 的平台（如 GitHub、GitLab、Bitbucket 或 Azure DevOps）结合使用。这些平台允许你使用所谓的*拉取请求*或*合并请求*。它们允许开发者正式请求将他们的更改合并到主代码库中。拉取请求提供以下信息：

*   更改的作者是谁

*   更改是何时进行的

*   *提交信息*中描述的更改目的是什么

*   *差异视图*显示的更改详情是什么，即以绿色高亮显示新代码、红色显示已删除代码的视图

这使得同事或团队负责人可以审查更改并发现异常。通常，额外的审查能够发现一两个问题，或为程序员提供有价值的反馈。既然有这么多优势，为什么 Excel 开发者更喜欢使用本地文件系统和自己的命名约定，而不是像 Git 这样的专业系统？

*   许多 Excel 用户根本不知道 Git，或者因为 Git 学习曲线较陡而早早放弃。

*   Git 允许多个用户并行处理同一文件的本地副本。在所有人提交工作后，Git 通常可以自动合并所有更改，无需手动干预。但这对 Excel 文件无效：如果它们在单独副本上并行更改，Git 不知道如何将这些更改合并回单个文件。

*   即使你设法解决了前面的问题，Git 对 Excel 文件的价值也远不如对文本文件：Git 无法显示 Excel 文件之间的更改，阻碍了正式的同行评审流程。



正因为存在这些问题，我的公司开发了 [xltrail](https://www.xltrail.com)，这是一个基于 Git 的版本控制系统，专门用于处理 Excel 文件。它隐藏了 Git 的复杂性，让业务用户能够轻松上手，同时也允许你连接到外部 Git 系统——例如，如果你已经在使用 GitHub 跟踪文件的话。xltrail 会跟踪工作簿的不同组件，包括单元格公式、命名区域、Power Query 和 VBA 代码，让你能够充分利用版本控制的经典优势，例如同行评审。

另一个让 Excel 版本控制更简便的方法是将业务逻辑从 Excel 迁移到 Python 文件中，这正是我们将在第 10 章中要做的。由于 Python 文件很容易用 Git 进行跟踪，你就能将电子表格工具中最重要的部分置于掌控之下。

虽然本节标题是*编程最佳实践*，但主要指出了为什么在 Excel 中遵循这些实践比在 Python 等传统编程语言中更困难。在我们将注意力转向 Python 之前，我想简要介绍一下 Power Query 和 Power Pivot，这是微软为实现 Excel 现代化所做的尝试。

## 现代 Excel

Excel 的现代时代始于 Excel 2007，当时引入了功能区菜单和新的文件格式（例如 `xlsx` 代替 `xls`）。然而，Excel 社区使用 *现代 Excel* 来特指 Excel 2010 中新增的工具：最重要的是 Power Query 和 Power Pivot。它们允许你连接外部数据源，并分析那些大到无法放入电子表格的数据。由于它们的功能与我们将在第 5 章中使用 pandas 实现的功能有重叠，我将在本节的第一部分简要介绍它们。第二部分是关于 Power BI 的，它可以被描述为一个独立的商业智能应用程序，结合了 Power Query 和 Power Pivot 的功能以及可视化能力——并且它内置了对 Python 的支持！

### Power Query 和 Power Pivot

Excel 2010 引入了一个名为 *Power Query* 的加载项。Power Query 可以连接到多种数据源，包括其他 Excel 工作簿、CSV 文件或 SQL 数据库。它还提供对 Salesforce 等平台的连接，甚至可以扩展以连接那些未内置支持的系统。Power Query 的核心功能是处理那些大到无法放入电子表格的数据集。加载数据后，你可以执行额外的步骤来清理和操作数据，使其以可用的形式呈现在 Excel 中。例如，你可以将一列拆分为两列、合并两个表，或者对数据进行筛选和分组。自 Excel 2016 起，Power Query 不再是一个加载项，而是可以直接通过功能区选项卡 `数据` 上的 `获取数据` 按钮访问。Power Query 在 macOS 上仅部分可用——不过，它正在积极开发中，因此应该会在未来的 Excel 版本中得到完全支持。

*Power Pivot* 与 Power Query 相辅相成：从概念上讲，它是使用 Power Query 获取和清理数据之后的第二步。Power Pivot 帮助你直接在 Excel 中以吸引人的方式分析和呈现数据。可以将其视为传统的数据透视表，但与 Power Query 一样，它能够处理大型数据集。Power Pivot 允许你定义具有关系和层次结构的正式数据模型，并且你可以通过 DAX 公式语言添加计算列。Power Pivot 也是在 Excel 2010 中引入的，但仍然是一个加载项，目前在 macOS 上不可用。

如果你喜欢使用 Power Query 和 Power Pivot，并希望在此基础上构建仪表板，那么 Power BI 值得一看——让我们看看为什么！

### Power BI

*Power BI* 是一个独立的应用程序，于 2015 年发布。它是微软对 Tableau 或 Qlik 等商业智能工具的回应。*Power BI Desktop* 是免费的，所以如果你想尝试一下，可以访问 [Power BI 主页](https://powerbi.microsoft.com) 并下载它——但请注意，Power BI Desktop 仅适用于 Windows。Power BI 旨在通过将大型数据集可视化为交互式仪表板来理解它们。其核心依赖于与 Excel 相同的 Power Query 和 Power Pivot 功能。商业计划允许你在线协作和共享仪表板，但这些与桌面版本是分开的。在本书的背景下，Power BI 令人兴奋的主要原因是它自 2018 年起就支持 Python 脚本。Python 可以用于查询部分，也可以通过使用 Python 的绘图库用于可视化部分。对我来说，在 Power BI 中使用 Python 感觉有点笨拙，但这里重要的是微软已经认识到 Python 在数据分析方面的重要性。因此，人们寄予厚望，希望有一天 Python 也能以官方方式进入 Excel。

那么，Python 到底有什么特别之处，以至于进入了微软的 Power BI？下一节将给出一些答案！

# 用于 Excel 的 Python

Excel 的核心在于存储、分析和可视化数据。而 Python 在科学计算领域尤其强大，因此与 Excel 结合是天作之合。Python 也是极少数既能吸引专业程序员，又能吸引那些每隔几周才写几行代码的初学者用户的语言之一。一方面，专业程序员喜欢使用 Python，因为它是一种通用编程语言，因此可以让你几乎无需费力就能实现任何目标。另一方面，初学者喜欢 Python，因为它比其他语言更容易学习。因此，Python 既用于临时数据分析和小型自动化任务，也用于像 Instagram 后端这样的大型生产代码库。^(6) 这也意味着，当你的 Python 驱动的 Excel 工具变得非常受欢迎时，很容易为项目添加一名 Web 开发人员，他将把你的 Excel-Python 原型转变为一个成熟的 Web 应用程序。Python 的独特优势在于，包含业务逻辑的部分很可能不需要重写，可以直接从 Excel 原型迁移到生产 Web 环境中。

在本节中，我将介绍 Python 的核心概念，并将其与 Excel 和 VBA 进行比较。我将涉及代码可读性、Python 的标准库和包管理器、科学计算栈、现代语言特性和跨平台兼容性。让我们首先深入了解可读性！

## 可读性和可维护性

如果你的代码是可读的，这意味着它易于跟踪和理解——尤其是对于那些没有亲自编写代码的外部人员。这使得发现错误和后续维护代码变得更容易。这就是为什么 *Python 之禅* 中有一句是“可读性很重要”。Python 之禅是对 Python 核心设计原则的精炼总结，我们将在下一章学习如何打印它。让我们看看下面的 VBA 代码片段：

```
If i < 5 Then
    Debug.Print "i is smaller than 5"
ElseIf i <= 10 Then
    Debug.Print "i is between 5 and 10"
Else
    Debug.Print "i is bigger than 10"
End If
```

在 VBA 中，你可以将该片段重新格式化为以下完全等效的形式：

```
If i < 5 Then
    Debug.Print "i is smaller than 5"
    ElseIf i <= 10 Then
    Debug.Print "i is between 5 and 10"
    Else
    Debug.Print "i is bigger than 10"
End If
```

在第一个版本中，视觉上的缩进与代码的逻辑对齐。这使得代码易于阅读和理解，从而更容易发现错误。在第二个版本中，一个刚接触这段代码的开发者，在第一次浏览时可能看不到 `ElseIf` 和 `Else` 条件——如果代码是更大代码库的一部分，这一点显然更加明显。



Python 不接受像第二个示例那样格式化的代码：它强制你将视觉缩进与代码逻辑对齐，从而避免可读性问题。Python 能够做到这一点，是因为它依赖缩进来定义代码块，就像你在 `if` 语句或 `for` 循环中使用的那样。大多数其他语言使用花括号，而 VBA 则使用像 `End If` 这样的关键字，正如我们在代码片段中看到的那样。使用缩进来定义代码块的原因在于，在编程中，大部分时间都花在维护代码上，而不是最初编写它。拥有可读的代码有助于新程序员（或几个月后你自己）回过头来理解代码的运作方式。

我们将在第 3 章中学习 Python 的所有缩进规则，但现在让我们继续了解标准库：Python 开箱即用的功能。

## 标准库与包管理器

Python 附带了一套丰富的功能，这些功能由其*标准库*提供。Python 社区喜欢用“自带电池”来形容它。无论你需要解压缩 ZIP 文件、读取 CSV 文件的值，还是想从互联网获取数据：Python 的标准库都能满足你的需求，通常只需几行代码即可实现。在 VBA 中实现相同的功能则需要编写大量代码或安装插件。而且，你在网上找到的解决方案通常只适用于 Windows，而不适用于 macOS。

虽然 Python 的标准库涵盖了令人印象深刻的功能量，但仅依赖标准库时，有些任务编程起来仍然很繁琐或运行缓慢。这就是 [PyPI](https://pypi.org/) 的用武之地。PyPI 代表 *Python 包索引*，是一个巨大的仓库，每个人（包括你！）都可以上传开源 Python 包，为 Python 添加额外的功能。

### PyPI 与 PyPy

PyPI 的发音是“pie pea eye”。这是为了将 PyPI 与发音为“pie pie”的 PyPy 区分开来，后者是 Python 的一种快速替代实现。

例如，为了更轻松地从互联网源获取数据，你可以安装 `Requests` 包，以访问一组强大且易于使用的命令。要安装它，你需要使用 Python 的包管理器 `pip`，在命令提示符或终端中运行。`pip` 是 *pip installs packages* 的递归缩写。如果现在听起来有点抽象，请不要担心，我将在下一章详细展示其工作原理。现在更重要的是理解为什么包管理器如此重要。主要原因之一是，任何合理的包不仅依赖于 Python 的标准库，还依赖于其他同样托管在 PyPI 上的开源包。这些依赖项可能又依赖于子依赖项，如此循环往复。`pip` 会递归检查包的依赖项和子依赖项，并下载和安装它们。`pip` 还使更新包变得容易，从而保持你的依赖项最新。这使得遵循 DRY 原则变得更加容易，因为你无需重新发明或复制/粘贴 PyPI 上已有的内容。通过 `pip` 和 PyPI，你还拥有一个可靠的机制来分发和安装这些依赖项，这是 Excel 传统插件所缺乏的。

通过 `pip`，你可以安装几乎任何东西的包，但对于 Excel 用户来说，最有趣的包无疑是用于科学计算的包。让我们在下一节中更多地了解 Python 的科学计算！

## 科学计算

Python 成功的一个重要原因是它被创建为一种通用编程语言。科学计算的能力是后来以第三方包的形式添加的。这具有独特的优势，即数据科学家可以使用与 Web 开发人员相同的语言进行实验和研究，而 Web 开发人员最终可能会围绕计算核心构建一个生产就绪的应用程序。能够使用同一种语言构建科学应用程序减少了摩擦、实施时间和成本。像 `NumPy`、`SciPy` 和 `pandas` 这样的科学包为我们提供了一种非常简洁的方式来表述数学问题。例如，让我们看看一个更著名的金融公式，用于根据现代投资组合理论计算投资组合方差：

*σ*² = *w*^(*T*)*C**w*

投资组合方差用 *σ*² 表示，其中 *w* 是各个资产的权重向量，*C* 是投资组合的协方差矩阵。如果 `w` 和 `C` 是 Excel 范围，你可以在 VBA 中这样计算投资组合方差：

```
var = Application.MMult(Application.MMult(Application.Transpose(w), C), w)
```

将其与 Python 中几乎数学符号的表示进行比较，假设 `w` 和 `C` 是 `pandas` DataFrame 或 `NumPy` 数组（我将在第二部分中正式介绍它们）：

```
var = w.T @ C @ w
```

但这不仅仅是关于美观和可读性：`NumPy` 和 `pandas` 在底层使用编译的 Fortran 和 C 代码，与 VBA 相比，在处理大型矩阵时为你提供了性能提升。

缺乏对科学计算的支持是 VBA 的一个明显局限性。但即使你查看核心语言特性，VBA 也已经落后了，正如我将在下一节中指出的那样。

## 现代语言特性

自 Excel 97 以来，VBA 语言在语言特性方面没有任何重大变化。然而，这并不意味着 VBA 不再受支持：微软在每次发布 Excel 时都会发布更新，以便能够自动化该版本引入的新 Excel 功能。例如，Excel 2016 添加了对自动化 Power Query 的支持。一种停止进化超过二十年的语言错过了多年来在所有主要编程语言中引入的现代语言概念。例如，VBA 中的错误处理真的显示出其年代感。如果你想在 VBA 中优雅地处理错误，大致是这样的：

```
Sub PrintReciprocal(number As Variant)
    ' There will be an error if the number is 0 or a string
    On Error GoTo ErrorHandler
        result = 1 / number
    On Error GoTo 0
    Debug.Print "There was no error!"
Finally:
    ' Runs whether or not an error occurs
    If result = "" Then
        result = "N/A"
    End If
    Debug.Print "The reciprocal is: " & result
    Exit Sub
ErrorHandler:
    ' Runs only in case of an error
    Debug.Print "There was an error: " & Err.Description
    Resume Finally
End Sub
```

VBA 的错误处理涉及使用像示例中的 `Finally` 和 `ErrorHandler` 这样的*标签*。标签是标记，你通过 `GoTo` 或 `Resume` 语句指示代码跳转到这些位置。它们很早就被认为是许多程序员所说的*意大利面条式代码*的罪魁祸首：这是对代码流程难以跟踪、因此难以维护的一种委婉说法。这就是为什么几乎所有积极开发的语言都引入了 *try/catch* 机制——在 Python 中称为 *try/except*——我将在第 11 章中介绍。如果你是一个熟练的 VBA 开发人员，你可能也会喜欢 Python 支持对象继承这一点，这是 VBA 在面向对象编程方面的一个限制。

除了现代语言特性，现代编程语言还有另一个要求：跨平台兼容性。让我们看看为什么这很重要！

## 跨平台兼容性



即使你是在运行 Windows 或 macOS 的本地计算机上开发代码，也很可能在某个时刻希望将程序运行在服务器或云端。服务器允许你的代码按计划执行，并让你的应用程序能够从任何你想要的地方访问，同时提供所需的计算能力。事实上，我将在下一章通过介绍托管的 Jupyter 笔记本，向你展示如何在服务器上运行 Python 代码。绝大多数服务器运行在 Linux 上，因为它是一个稳定、安全且经济高效的操作系统。而且，由于 Python 程序在所有主要操作系统上无需修改即可运行，这将大大减轻你从本地机器迁移到生产环境时的痛苦。

相比之下，尽管 Excel VBA 可以在 Windows 和 macOS 上运行，但很容易引入仅在 Windows 上运行的功能。在官方 VBA 文档或论坛中，你经常会看到这样的代码：

```
Set fso = CreateObject("Scripting.FileSystemObject")
```

每当你遇到 `CreateObject` 调用，或者被告知要在 VBA 编辑器中转到 `工具` > `引用` 来添加引用时，你几乎总是在处理只能在 Windows 上运行的代码。另一个需要特别注意的领域，如果你希望你的 Excel 文件能在 Windows 和 macOS 上都能工作，那就是 ActiveX 控件。ActiveX 控件仅在 Windows 上工作，它们是你可以放置在工作表上的按钮和下拉列表等元素。如果你希望你的工作簿也能在 macOS 上运行，请务必避免使用它们！

# 结论

在本章中，我们认识了 Python 和 Excel，这两项非常流行的技术已经存在了几十年——与我们今天使用的许多其他技术相比，时间很长。“伦敦鲸”事件作为一个例子，展示了在关键业务工作簿中不正确使用 Excel 可能导致多大的错误（以美元计）。这激发了我们去探索一套最小化的编程最佳实践：应用关注点分离、遵循 DRY 原则以及利用自动化测试和版本控制。接着，我们了解了 Power Query 和 Power Pivot，这是微软处理超出电子表格容量数据的方法。然而，我认为它们通常不是正确的解决方案，因为它们将你锁定在微软的世界中，阻止你利用现代基于云的解决方案的灵活性和强大功能。

Python 具备 Excel 所缺乏的令人信服的特性：标准库、包管理器、科学计算库以及跨平台兼容性。通过学习如何将 Excel 与 Python 结合使用，你可以兼得两者的优势，通过自动化节省时间，通过更容易遵循编程最佳实践来减少错误，并且如果你需要，你将能够将你的应用程序扩展到 Excel 之外。

既然你已经知道为什么 Python 是 Excel 如此强大的伙伴，是时候设置你的开发环境，以便编写你的第一行 Python 代码了！

^(1) 你可以在 [Excel 博客](https://techcommunity.microsoft.com/t5/excel-blog/announcing-lambda-turn-excel-formulas-into-custom-functions/ba-p/1925546) 上阅读关于 lambda 函数的公告。

^(2) James Vincent, “科学家重命名人类基因以阻止 Microsoft Excel 将其误读为日期”, *The Verge*, 2020 年 8 月 6 日, [*https://www.theverge.com/2020/8/6/21355674/human-genes-rename-microsoft-excel-misreading-dates*](https://www.theverge.com/2020/8/6/21355674/human-genes-rename-microsoft-excel-misreading-dates).

^(3) Leo Kelion, “Excel：为什么使用微软的工具导致 Covid-19 结果丢失”, *BBC News*, 2020 年 10 月 5 日, [*https://www.bbc.com/news/technology-54423988*](https://www.bbc.com/news/technology-54423988).

^(4) 维基百科在其关于该案例的文章中的一条[脚注](https://en.wikipedia.org/wiki/2012_JPMorgan_Chase_trading_loss#cite_note-35)中链接到了该文件。

^(5) 术语取自 *Microsoft Application Architecture Guide, 2nd Edition*，该书可在 [*https://docs.microsoft.com/en-us/previous-versions/msp-n-p/ff650706(v=pandp.10)*](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/ff650706(v=pandp.10)) 在线获取。

^(6) 你可以在他们的[工程博客](https://instagram-engineering.com/static-analysis-at-scale-an-instagram-story-8f498ab71a0c)上了解更多关于 Instagram 如何使用 Python 的信息。

## 第 2 章 开发环境

你可能已经迫不及待地想学习 Python 的基础知识了，但在我们开始之前，你首先需要相应地设置你的计算机。要编写 VBA 代码或 Power Query，只需启动 Excel 并分别打开 VBA 或 Power Query 编辑器即可。对于 Python，则需要多做一些工作。

本章我们将从安装 Anaconda Python 发行版开始。除了安装 Python，Anaconda 还将为我们提供 Anaconda Prompt 和 Jupyter 笔记本，这是我们在本书中将一直使用的两个基本工具。*Anaconda Prompt* 是一个特殊的命令提示符（Windows）或终端（macOS），它将允许我们运行 Python 脚本和本书中将遇到的其他命令行工具。*Jupyter 笔记本* 允许我们以交互方式处理数据、代码和图表，这使它们成为 Excel 工作簿的有力竞争者。在熟悉 Jupyter 笔记本之后，我们将安装 *Visual Studio Code* (VS Code)，一个强大的文本编辑器。VS Code 非常适合编写、运行和调试 Python 脚本，并带有一个集成的终端。图 2-1 总结了 Anaconda 和 VS Code 中包含的内容。

![pyfe 0201](img/pyfe_0201.png)

###### 图 2-1. 开发环境

由于本书是关于 Excel 的，我在本章中重点关注 Windows 和 macOS。然而，直到并包括第三部分的所有内容也都可以在 Linux 上运行。让我们从安装 Anaconda 开始吧！

### Anaconda Python 发行版

Anaconda 可以说是用于数据科学最流行的 Python 发行版，它预装了数百个第三方包：它包括 Jupyter 笔记本和本书将广泛使用的大多数其他包，包括 pandas、OpenPyXL 和 xlwings。*Anaconda 个人版* 对个人使用是免费的，并保证所有包含的包彼此兼容。它安装到一个单独的文件夹中，并且可以轻松卸载。安装后，我们将在 Anaconda Prompt 上学习一些基本命令，并运行一个交互式 Python 会话。然后我们将了解包管理器 Conda 和 pip，最后以 Conda 环境结束本节。让我们从下载和安装 Anaconda 开始吧！

## 安装

访问 [Anaconda 主页](https://www.anaconda.com/products/individual) 并下载最新版本的 Anaconda 安装程序（个人版）。确保下载适用于 Python 3.x 版本的 64 位图形安装程序。^(1) 下载完成后，双击安装程序开始安装过程，并确保接受所有默认设置。有关更详细的安装说明，请参阅[官方文档](https://docs.anaconda.com/anaconda/install/)。

### 其他 Python 发行版

本书中的说明假设你已安装了 Anaconda 个人版。然而，所示的代码和概念也适用于任何其他 Python 安装。

安装 Anaconda 后，我们现在可以开始使用 Anaconda Prompt 了。让我们看看这是什么以及它是如何工作的！

### Anaconda Prompt



`Anaconda Prompt` 实际上就是 Windows 上的命令提示符和 macOS 上的终端，它们被配置为使用正确的 Python 解释器和第三方包来运行。`Anaconda Prompt` 是运行 Python 代码最基本的工具，我们将在本书中广泛使用它来运行 Python 脚本以及各种包提供的命令行工具。

# 没有 Anaconda 的 Anaconda Prompt

如果你不使用 Anaconda Python 发行版，那么每当我指示你使用 `Anaconda Prompt` 时，你将不得不在 Windows 上使用 `Command Prompt`，在 macOS 上使用 `Terminal`。

如果你从未在 Windows 上使用过 `Command Prompt` 或在 macOS 上使用过 `Terminal`，别担心：你只需要知道少数几个命令，就能获得强大的功能。一旦你习惯了，使用 `Anaconda Prompt` 通常比通过图形用户菜单点击操作更快、更方便。让我们开始吧：

### Windows

点击开始菜单按钮，然后开始输入 `Anaconda Prompt`。在出现的条目中，选择 `Anaconda Prompt`，而不是 `Anaconda Powershell Prompt`。你可以用方向键选择它并按 `Enter`，或者用鼠标点击它。如果你更喜欢从开始菜单文件夹打开它，你会在 `Anaconda3` 文件夹下找到它。将 `Anaconda Prompt` 固定到 Windows 任务栏是个好主意，因为你在本书中会经常使用它。`Anaconda Prompt` 的输入行将以 `(base)` 开头：

```
(base) C:\Users\felix>
```

### macOS

在 macOS 上，你找不到名为 `Anaconda Prompt` 的应用程序。相反，我所说的 `Anaconda Prompt` 指的是由 Anaconda 安装程序设置为自动激活 Conda 环境的 `Terminal`（我稍后会详细说明 Conda 环境）：按 `Command+空格键` 或打开 Launchpad，然后输入 `Terminal` 并按 `Enter`。或者，打开 Finder 并导航到 `应用程序` > `实用工具`，在那里你可以找到 `Terminal` 应用程序并双击它。一旦 `Terminal` 出现，它应该看起来像这样，即输入行必须以 `(base)` 开头：

```
(base) felix@MacBook-Pro ~ %
```

如果你使用的是较旧版本的 macOS，它看起来更像这样：

```
(base) MacBook-Pro:~ felix$
```

与 Windows 上的 `Command Prompt` 不同，macOS 上的 `Terminal` 不会显示当前目录的完整路径。相反，波浪号代表主目录，通常是 `/Users/username`。要查看当前目录的完整路径，请输入 `pwd` 后跟 `Enter`。`pwd` 代表 *print working directory*（打印工作目录）。

如果安装 Anaconda 后，你的 `Terminal` 中的输入行不以 `(base)` 开头，这里有一个常见原因：如果你在 Anaconda 安装期间运行了 `Terminal`，你需要重启它。请注意，点击 `Terminal` 窗口左上角的红色叉号只会隐藏它，而不会退出它。相反，请在 Dock 中右键单击 `Terminal` 并选择 `Quit`，或者在 `Terminal` 是你的活动窗口时按 `Command+Q`。当你再次启动它，并且 `Terminal` 在新行的开头显示 `(base)` 时，你就准备好了。将 `Terminal` 保留在 Dock 中是个好主意，因为你在本书中会经常使用它。

启动并运行 `Anaconda Prompt` 后，尝试 表 2-1 中概述的命令。我将在表格之后更详细地解释每个命令。

表 2-1. Anaconda Prompt 的命令

| 命令 | Windows | macOS |
| --- | --- | --- |
| 列出当前目录中的文件 | `dir` | `ls -la` |
| 更改目录（相对路径） | `cd path\to\dir` | `cd path/to/dir` |
| 更改目录（绝对路径） | `cd C:\path\to\dir` | `cd /path/to/dir` |
| 切换到 D 盘 | `D:` | （不存在） |
| 切换到父目录 | `cd ..` | `cd ..` |
| 滚动查看之前的命令 | ↑ (`上箭头`) | ↑ (`上箭头`) |

## 列出当前目录中的文件

在 Windows 上，输入 `dir`（代表 *directory*），然后按 `Enter`：这将打印你当前所在目录的内容。

在 macOS 上，输入 `ls -la` 后跟 `Enter`。`ls` 是 *list directory contents*（列出目录内容）的缩写，`-la` 将以 *长列表* 格式打印输出，并包括 *所有* 文件，包括隐藏文件。

## 更改目录

输入 `cd Down` 并按 `Tab` 键。`cd` 代表 *change directory*（更改目录）。如果你在主文件夹中，`Anaconda Prompt` 应该能够自动补全为 `cd Downloads`。如果你在不同的文件夹中，或者没有名为 `Downloads` 的文件夹，只需在按 `Tab` 键自动补全之前，开始输入你之前使用命令（`dir` 或 `ls -la`）看到的目录名称的开头。然后按 `Enter` 进入自动补全的目录。如果你在 Windows 上并且需要更改驱动器，你需要先输入驱动器名称，然后才能更改为正确的目录：

```
 C:\Users\felix> D:
D:\> cd data
D:\data>
```

请注意，通过以当前目录中的目录或文件名开头，你使用的是 *相对路径*，例如 `cd Downloads`。如果你想转到当前目录之外，可以输入 *绝对路径*，例如在 Windows 上输入 `cd C:\Users` 或在 macOS 上输入 `cd /Users`（注意开头的正斜杠）。

## 切换到父目录

要转到父目录，即目录层次结构中的上一级，请输入 `cd ..` 后跟 `Enter`（确保 `cd` 和点之间有一个空格）。你可以将其与目录名称结合使用，例如，如果你想向上一级，然后切换到 `Desktop`，请执行：`cd ..\Desktop`。在 macOS 上，将反斜杠替换为正斜杠。

## 滚动查看之前的命令

按 `上箭头` 键滚动查看之前的命令。如果你需要一遍又一遍地运行相同的命令，这将为你节省许多按键。如果你滚动得太远，请使用 `下箭头` 键向回滚动。

就是这样！你现在可以启动 `Anaconda Prompt` 并在所需的目录中运行命令了。你将在下一节中立即使用它，届时我将向你展示如何启动交互式 Python 会话。

# Python REPL：交互式 Python 会话

你可以通过在 `Anaconda Prompt` 上运行 `python` 命令来启动交互式 Python 会话：

```
 (base) C:\Users\felix>python
Python 3.8.5 (default, Sep 3 2020, 21:29:08) [...] :: Anaconda, Inc. on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

在 macOS 的 `Terminal` 中打印的文本会略有不同，但除此之外，工作方式相同。本书基于 Python 3.8——如果你想使用更新版本的 Python，请务必查阅 [本书主页](https://www.xlwings.org/book) 获取说明。

# Anaconda Prompt 表示法

接下来，我将以 `(base)>` 开头的代码行来表示它们是输入到 `Anaconda Prompt` 中的。例如，要启动交互式 Python 解释器，我会写：

```
 (base)> python
```

在 Windows 上看起来类似于：

```
 (base) C:\Users\felix>python
```

在 macOS 上类似于（记住，在 macOS 上，`Terminal` 就是你的 `Anaconda Prompt`）：

```
 (base) felix@MacBook-Pro ~ % python
```

让我们玩一下！请注意，交互式会话中的 `>>>` 表示 Python 期望你的输入，你不必输入这个。通过输入每一行以 `>>>` 开头的代码并按 `Enter` 键确认来跟随操作：

```
 >>> 3 + 4
7
>>> "python " * 3
'python python python '
```



这个交互式 Python 会话也被称为 Python `REPL`，即 `read-eval-print loop`（读取-求值-打印循环）：Python 读取你的输入，对其进行求值，并立即打印结果，同时等待你的下一次输入。还记得我在上一章提到的 Python 之禅吗？你现在可以阅读完整版本，以深入了解 Python 的指导原则（包含微笑）。只需输入以下内容并按 `Enter` 键即可运行：

```
>>> import this
```

要退出 Python 会话，请输入 `quit()` 然后按 `Enter` 键。或者，在 Windows 上输入 `Ctrl+Z`，然后按 `Enter` 键。在 macOS 上，只需按 `Ctrl+D`，无需按 `Enter`。

退出 Python REPL 后，现在是熟悉 Conda 和 pip 的好时机，它们是 Anaconda 安装附带的包管理器。

## 包管理器：Conda 和 pip

我在上一章已经简要介绍了 pip，Python 的包管理器：pip 负责下载、安装、更新和卸载 Python 包及其依赖项和子依赖项。虽然 Anaconda 可以与 pip 配合使用，但它内置了一个名为 Conda 的替代包管理器。Conda 的一个优势是它不仅可以安装 Python 包，还可以安装例如额外版本的 Python 解释器。简要回顾一下：包为你的 Python 安装添加了标准库未涵盖的额外功能。`pandas` 就是这样一个包的例子，我将在第 5 章中正式介绍它。不过，由于它已预装在 Anaconda 的 Python 安装中，你无需手动安装。

### Conda 与 pip

使用 Anaconda 时，你应该尽可能通过 Conda 安装所有内容，只使用 pip 安装 Conda 找不到的包。否则，Conda 可能会覆盖之前通过 pip 安装的文件。

表 2-2 概述了你将最常使用的命令。这些命令需要在 Anaconda Prompt 中输入，它们将允许你安装、更新和卸载第三方包。

**表 2-2. Conda 和 pip 命令**

| 操作 | Conda | pip |
| --- | --- | --- |
| 列出所有已安装的包 | `conda list` | `pip freeze` |
| 安装最新版本的包 | `conda install package` | `pip install package` |
| 安装特定版本的包 | `conda install package=1.0.0` | `pip install package==1.0.0` |
| 更新包 | `conda update package` | `pip install --upgrade package` |
| 卸载包 | `conda remove package` | `pip uninstall package` |

例如，要查看你的 Anaconda 发行版中已包含哪些包，请输入：

```
(base)> conda list
```

每当本书需要一个未包含在 Anaconda 安装中的包时，我都会明确指出并展示如何安装它。不过，现在就处理安装缺失的包可能是个好主意，这样你以后就不必再处理了。让我们首先安装 `plotly` 和 `xlutils`，这些包可以通过 Conda 获得：

```
(base)> conda install plotly xlutils
```

运行此命令后，Conda 会向你展示它将执行的操作，并要求你通过输入 `y` 并按 `Enter` 键来确认。完成后，你可以使用 pip 安装 `pyxlsb` 和 `pytrends`，因为这些包无法通过 Conda 获得：

```
(base)> pip install pyxlsb pytrends
```

与 Conda 不同，pip 在你按 `Enter` 键后会立即安装包，无需确认。

### 包版本

许多 Python 包会频繁更新，有时会引入不向后兼容的更改。这可能会破坏本书中的一些示例。我将努力跟上这些更改，并在[本书主页](https://www.xlwings.org/book)上发布修复程序，但你也可以创建一个 Conda 环境，使用与我撰写本书时使用的相同版本的包。我将在下一节介绍 Conda 环境，你可以在附录 A 中找到关于如何创建具有特定包的 Conda 环境的详细说明。

你现在知道如何使用 Anaconda Prompt 启动 Python 解释器并安装额外的包了。在下一节中，我将解释 Anaconda Prompt 开头的 `(base)` 是什么意思。

## Conda 环境

你可能一直想知道为什么 Anaconda Prompt 在每个输入行的开头都显示 `(base)`。它是当前活动的 `Conda 环境` 的名称。Conda 环境是一个独立的“Python 世界”，具有特定版本的 Python 和一组具有特定版本的已安装包。为什么这是必要的？当你开始并行处理不同的项目时，它们会有不同的要求：一个项目可能使用 Python 3.8 和 `pandas` 0.25.0，而另一个项目可能使用 Python 3.9 和 `pandas` 1.0.0。为 `pandas` 0.25.0 编写的代码通常需要修改才能在 `pandas` 1.0.0 上运行，因此你不能在不修改代码的情况下直接升级你的 Python 和 `pandas` 版本。为每个项目使用一个 Conda 环境可以确保每个项目都使用正确的依赖项运行。虽然 Conda 环境是 Anaconda 发行版特有的，但这个概念在每个 Python 安装中都存在，称为 `虚拟环境`。不过，Conda 环境更强大，因为它们更容易处理不同版本的 Python 本身，而不仅仅是包。

在学习本书的过程中，你无需更改你的 Conda 环境，因为我们始终使用默认的 `base` 环境。然而，当你开始构建实际项目时，良好的实践是为每个项目使用一个 Conda 或虚拟环境，以避免其依赖项之间可能出现的任何冲突。关于如何处理多个 Conda 环境的所有必要知识都在附录 A 中解释。在那里，你还可以找到关于如何创建一个包含我撰写本书时使用的精确版本包的 Conda 环境的说明。这将使你能够在未来的许多年里原样运行本书的示例。另一个选择是关注[本书主页](https://www.xlwings.org/book)，了解针对更新版本的 Python 和包可能需要的更改。

解决了 Conda 环境的谜团后，是时候介绍下一个工具了，一个我们将在本书中频繁使用的工具：Jupyter notebooks！

## Jupyter Notebooks

在上一节中，我向你展示了如何从 Anaconda Prompt 启动一个交互式 Python 会话。如果你想在一个精简的环境中测试简单的东西，这很有用。然而，对于你的大部分工作，你想要一个更易于使用的环境。例如，在 Anaconda Prompt 中运行的 Python REPL 中，返回到之前的命令和显示图表是很困难的。幸运的是，Anaconda 不仅仅包含 Python 解释器：它还包括 `Jupyter notebooks`，这已成为在数据科学领域运行 Python 代码最受欢迎的方式之一。Jupyter notebooks 允许你通过将可执行的 Python 代码与格式化文本、图片和图表组合成一个在浏览器中运行的交互式笔记本，来讲述一个故事。它们对初学者友好，因此对于你 Python 学习之旅的初始阶段特别有用。然而，它们在教学、原型设计和研究中也非常受欢迎，因为它们促进了可重复的研究。



Jupyter notebooks 已成为 Excel 的有力竞争者，因为它们覆盖了与工作簿大致相同的用例：你可以快速准备、分析和可视化数据。与 Excel 的不同之处在于，所有这些操作都是通过编写 Python 代码完成的，而不是用鼠标在 Excel 中点击。另一个优势是 Jupyter notebooks 不会将数据和业务逻辑混在一起：Jupyter notebook 保存你的代码和图表，而你通常从外部 CSV 文件或数据库中获取数据。在 notebook 中可见的 Python 代码使得理解正在发生的事情变得容易，相比之下，Excel 中的公式隐藏在单元格的值后面。Jupyter notebooks 也易于在本地和远程服务器上运行。服务器通常比你的本地机器强大得多，并且可以完全无人值守地运行你的代码，这在 Excel 中很难做到。

在本节中，我将向你展示运行和导航 Jupyter notebook 的基础知识：我们将了解 notebook 单元格，并查看编辑模式和命令模式之间的区别。然后，我们将理解为什么单元格的运行顺序很重要，最后通过学习如何正确关闭 notebook 来结束本节。让我们开始我们的第一个 notebook 吧！

## 运行 Jupyter Notebooks

在你的 Anaconda Prompt 中，切换到配套仓库的目录，然后启动 Jupyter notebook 服务器：

```
 (base)> cd C:\Users\username\python-for-excel
(base)> jupyter notebook
```

这将自动打开你的浏览器并显示 Jupyter 仪表板，其中包含你运行命令时所在目录的文件。在 Jupyter 仪表板的右上角，点击 `New`，然后从下拉列表中选择 `Python 3`，参见 图 2-2。

![pyfe 0202](img/pyfe_0202.png)

###### 图 2-2. Jupyter 仪表板

这将打开一个新的浏览器标签页，其中包含你的第一个空 Jupyter notebook，如 图 2-3 所示。

![pyfe 0203](img/pyfe_0203.png)

###### 图 2-3. 一个空的 Jupyter notebook

点击 Jupyter 标志旁边的 `Untitled1` 将你的工作簿重命名为更有意义的名称，例如 `first_notebook`，这是一个好习惯。图 2-3 的下半部分显示了一个 notebook 单元格——继续下一节以了解更多关于它们的信息！

## Notebook 单元格

在 图 2-3 中，你看到一个带有闪烁光标的空单元格。如果光标不闪烁，请用鼠标点击单元格内部，即 `In [ ]` 的右侧。现在重复上一节的练习：输入 `3 + 4` 并通过点击顶部菜单栏中的 `Run` 按钮或——更简单地——按 `Shift+Enter` 来运行单元格。这将运行单元格中的代码，在单元格下方打印结果并跳转到下一个单元格。在这种情况下，由于我们目前只有一个单元格，它会在下方插入一个空单元格。更详细地说：当单元格正在计算时，它显示 `In [*]`，完成后，星号变成一个数字，例如 `In [1]`。在单元格下方，你将看到带有相同编号的相应输出：`Out [1]`。每次运行单元格时，计数器都会增加一，这有助于你查看单元格的执行顺序。接下来，我将以此格式展示代码示例，例如，之前的 REPL 示例看起来像这样：

```
In [1]: 3 + 4
```

```
Out[1]: 7
```

这种表示法允许你通过在 notebook 单元格中输入输入行 `3 + 4` 来轻松跟随。通过按 `Shift+Enter` 运行它，你将得到我在 `Out[1]` 下显示的输出。如果你以支持颜色的电子格式阅读本书，你会注意到输入单元格使用不同的颜色格式化字符串、数字等，以使其更易于阅读：这称为 *语法高亮*。

## 单元格输出

如果单元格的最后一行返回一个值，它会自动由 Jupyter notebook 在 `Out [ ]` 下打印。但是，当你使用 `print` 函数或遇到异常时，它会直接打印在 `In` 单元格下方，而没有 `Out [ ]` 标签。本书中的代码示例格式反映了这种行为。

单元格可以有不同的类型，其中两种是我们感兴趣的：

Code

这是默认类型。当你想运行 Python 代码时使用它。

Markdown

Markdown 是一种使用标准文本字符进行格式化的语法，可用于在你的 notebook 中包含格式良好的解释和说明。

要将单元格类型更改为 Markdown，请选择该单元格，然后在单元格模式下拉菜单中选择 `Markdown`，参见 图 2-3。我将在 表 2-3 中向你展示更改单元格模式的键盘快捷键。将空单元格更改为 Markdown 单元格后，输入以下文本，其中解释了一些 Markdown 规则：

```
# This is a first-level heading

## This is a second-level heading

You can make your text *italic* or **bold** or `monospaced`.

* This is a bullet point
* This is another bullet point
```

按 `Shift+Enter` 后，文本将被渲染成格式良好的 HTML。此时，你的 notebook 应该看起来像 图 2-4。Markdown 单元格还允许你包含图像、视频或公式，参见 [Jupyter notebook 文档](https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html#Markdown-Cells)。

![pyfe 0204](img/pyfe_0204.png)

###### 图 2-4. 运行代码单元格和 Markdown 单元格后的 notebook

现在你了解了代码和 Markdown 单元格类型，是时候学习一种更简单的在单元格之间导航的方法了：下一节将介绍编辑模式和命令模式以及一些键盘快捷键。

## 编辑模式与命令模式

当你在 Jupyter notebook 中与单元格交互时，你处于 *编辑模式* 或 *命令模式*：

Edit mode

点击单元格内部开始编辑模式：所选单元格周围的边框变为绿色，单元格中的光标闪烁。除了点击单元格内部，你也可以在单元格被选中时按 `Enter`。

Command mode

要切换到命令模式，按 `Escape` 键：所选单元格周围的边框将变为蓝色，并且没有光标闪烁。在命令模式下可以使用的最重要的键盘快捷键显示在 表 2-3 中。

表 2-3. 键盘快捷键（命令模式）

| 快捷键 | 操作 |

| --- | --- |

| `Shift+Enter` | 运行单元格（在编辑模式下也有效） |

| ↑ (`上箭头`) | 将单元格选择器向上移动 |

| ↓ (`下箭头`) | 将单元格选择器向下移动 |

| `b` | 在当前单元格 *下方* 插入一个新单元格 |

| `a` | 在当前单元格 *上方* 插入一个新单元格 |

| `dd` | 删除当前单元格（输入两次字母 `d`） |

| `m` | 将单元格类型更改为 Markdown |

| `y` | 将单元格类型更改为代码 |

了解这些键盘快捷键将使你能够高效地使用 notebook，而无需在键盘和鼠标之间不断切换。在下一节中，我将向你展示使用 Jupyter notebooks 时需要注意的一个常见陷阱：按顺序运行单元格的重要性。

## 运行顺序很重要

尽管 notebook 易于上手且用户友好，但如果你不按顺序运行单元格，它们也很容易让你陷入混乱的状态。假设你有以下 notebook 单元格，它们从上到下运行：

```
In [2]: a = 1
```

```
In [3]: a
```

```
Out[3]: 1
```

```
In [4]: a = 2
```

单元格 `Out[3]` 按预期打印值 `1`。但是，如果你现在返回并再次运行 `In[3]`，你将陷入以下情况：

```
In [2]: a = 1
```

```
In [5]: a
```

```
Out[5]: 2
```

```
In [4]: a = 2
```



`Out[5]` 现在显示的值是 `2`，当你从笔记本顶部阅读时，这可能不是你期望的结果，特别是如果单元格 `In[4]` 距离较远，需要你向下滚动。为了防止这种情况，我建议你不仅重新运行单个单元格，还要重新运行其之前的所有单元格。Jupyter 笔记本提供了一种简单的方法来实现这一点，即在菜单 `Cell` > `Run all above` 下操作。在这些提醒之后，让我们看看如何正确关闭笔记本！

## 关闭 Jupyter 笔记本

每个笔记本都在一个独立的 *Jupyter 内核* 中运行。内核是运行你在笔记本单元格中输入的 Python 代码的“引擎”。每个内核都以 CPU 和 RAM 的形式使用操作系统的资源。因此，当你关闭笔记本时，你也应该关闭其内核，以便资源可以被其他任务再次使用——这将防止你的系统变慢。实现这一点的最简单方法是通过 `File` > `Close and Halt` 关闭笔记本。如果你只是关闭浏览器标签页，内核不会自动关闭。或者，在 Jupyter 仪表板上，你可以从 `Running` 标签页关闭正在运行的笔记本。

要关闭整个 Jupyter 服务器，请单击 Jupyter 仪表板右上角的 `Quit` 按钮。如果你已经关闭了浏览器，可以在运行笔记本服务器的 Anaconda Prompt 中输入两次 `Ctrl+C`，或者直接关闭 Anaconda Prompt。

既然你知道了如何使用 Jupyter 笔记本，让我们继续学习如何编写和运行标准的 Python 脚本。为此，我们将使用 Visual Studio Code，这是一个功能强大的文本编辑器，具有出色的 Python 支持。

# Visual Studio Code

在本节中，我们将安装和配置 *Visual Studio Code* (VS Code)，这是微软推出的一款免费开源文本编辑器。在介绍其最重要的组件之后，我们将编写第一个 Python 脚本，并以几种不同的方式运行它。然而，首先我将解释何时使用 Jupyter 笔记本与运行 Python 脚本，以及为什么我为本书选择了 VS Code。

虽然 Jupyter 笔记本对于交互式工作流程（如研究、教学和实验）非常出色，但如果你想要编写面向生产环境、不需要笔记本可视化功能的 Python 脚本，它们就不太理想了。此外，涉及多个文件和开发者的更复杂的项目很难用 Jupyter 笔记本来管理。在这种情况下，你需要使用合适的文本编辑器来编写和运行经典的 Python 文件。理论上，你可以使用几乎任何文本编辑器（甚至记事本也可以），但实际上，你需要一个“理解” Python 的编辑器。也就是说，一个至少支持以下功能的文本编辑器：

语法高亮

编辑器根据单词代表的是函数、字符串、数字等，用不同的颜色显示它们。这使得代码更易于阅读和理解。

自动补全

自动补全或微软所称的 *IntelliSense*，会自动建议文本组件，从而减少你的输入量，进而减少错误。

很快，你就会有其他需求，希望直接从编辑器中访问：

运行代码

在文本编辑器和外部 Anaconda Prompt（即命令提示符或终端）之间来回切换以运行代码可能很麻烦。

调试器

调试器允许你逐行执行代码，以查看发生了什么。

版本控制

如果你使用 Git 对文件进行版本控制，那么直接在编辑器中处理 Git 相关的事情是有意义的，这样你就无需在两个应用程序之间来回切换。

有各种各样的工具可以帮助你完成所有这些工作，通常，每个开发者都有不同的需求和偏好。有些人可能确实更喜欢使用一个简洁的文本编辑器加上外部的命令提示符。其他人可能更喜欢 *集成开发环境* (IDE)：IDE 试图将你可能需要的所有功能都放在一个工具中，这可能会使它们变得臃肿。

我为本书选择了 VS Code，因为它在 2015 年首次发布后，迅速成为开发者中最受欢迎的代码编辑器之一：在 [StackOverflow 开发者调查 2019](https://insights.stackoverflow.com/survey/2019) 中，它被评为最受欢迎的开发环境。是什么让 VS Code 如此受欢迎？本质上，它是基础文本编辑器和全功能 IDE 之间的完美平衡：VS Code 是一个迷你 IDE，开箱即用地提供了编程所需的一切，但不多不少：

跨平台

VS Code 可在 Windows、macOS 和 Linux 上运行。也有云托管版本，如 [GitHub Codespaces](https://github.com/features/codespaces)。

集成工具

VS Code 自带调试器、Git 版本控制支持，并有一个集成的终端，你可以将其用作 Anaconda Prompt。

扩展

其他所有功能，例如 Python 支持，都通过扩展添加，只需单击即可安装。

轻量级

根据你的操作系统，VS Code 安装程序只有 50-100 MB。

# Visual Studio Code 与 Visual Studio

不要将 Visual Studio Code 与 Visual Studio（IDE）混淆！虽然你可以使用 Visual Studio 进行 Python 开发（它附带 PTVS，即 *Python tools for Visual Studio*），但它是一个非常庞大的安装包，传统上用于处理 .NET 语言，如 C#。

要了解你是否同意我对 VS Code 的赞扬，最好的方法就是安装它并亲自尝试。下一节将帮助你入门！

## 安装和配置

从 [VS Code 主页](https://code.visualstudio.com/) 下载安装程序。有关最新的安装说明，请始终参考官方文档。

Windows

双击安装程序并接受所有默认设置。然后通过 Windows 开始菜单打开 VS Code，你会在 `Visual Studio Code` 文件夹中找到它。

macOS

双击 ZIP 文件以解压应用程序。然后将 `Visual Studio Code.app` 拖放到 `Applications` 文件夹中：你现在可以从启动台启动它。如果应用程序无法启动，请转到 `System Preferences` > `Security & Privacy` > `General` 并选择 `Open Anyway`。

当你第一次打开 VS Code 时，它看起来像 图 2-5。请注意，我已从默认的深色主题切换到浅色主题，以使截图更易于阅读。

![pyfe 0205](img/pyfe_0205.png)

###### 图 2-5\. Visual Studio Code

活动栏

在左侧，你可以看到活动栏，从上到下有以下图标：

*   资源管理器

*   搜索

*   源代码管理

*   运行

*   扩展

状态栏

在编辑器底部，有状态栏。一旦你完成配置并编辑 Python 文件，你将看到 Python 解释器显示在那里。

命令面板

你可以通过 `F1` 或键盘快捷键 `Ctrl+Shift+P` (Windows) 或 `Command+Shift+P` (macOS) 显示命令面板。如果你对某些功能不确定，你的第一站应该是命令面板，因为它可以让你轻松访问几乎可以在 VS Code 中执行的所有操作。例如，如果你正在寻找键盘快捷键，输入 `keyboard shortcuts`，选择条目 `Help: Keyboard Shortcuts Reference` 并按 `Enter`。

VS Code 开箱即用就是一个很棒的文本编辑器，但要让它与 Python 良好配合，还需要配置一些其他内容：单击活动栏上的 `Extensions` 图标并搜索 `Python`。安装显示作者为 Microsoft 的官方 Python 扩展。安装需要一些时间，完成后，你可能需要单击 `Reload Required` 按钮以完成——或者，你也可以完全重启 VS Code。根据你的平台完成配置：

Windows



打开命令面板并输入：`default shell`。在出现的条目上按`Enter`：`Terminal: Select Default Shell`。在下拉菜单中，选择`Command Prompt`并按`Enter`确认。这是必需的，否则 VS Code 无法正确激活 Conda 环境。

macOS

打开命令面板并输入：`shell command`。在出现的条目上按`Enter`：`Shell Command: Install 'code' command in PATH`。这是必需的，以便你可以从 Anaconda Prompt（即终端）方便地启动 VS Code。

现在 VS Code 已经安装并配置好了，让我们用它来编写并运行我们的第一个 Python 脚本！

## 运行 Python 脚本

虽然你可以通过 Windows 的开始菜单或 macOS 的启动台打开 VS Code，但通常从 Anaconda Prompt 打开 VS Code 更快，在那里你可以通过`code`命令启动 VS Code。以这种方式启动 VS Code 还可以防止 macOS 上的权限问题。因此，打开一个新的 Anaconda Prompt，并使用`cd`命令切换到你想要工作的目录，然后指示 VS Code 打开当前目录（用点表示）：

```
 (base)> cd C:\Users\username\python-for-excel
(base)> code .
```

VS Code 运行后，点击活动栏中的资源管理器。当鼠标悬停在文件列表上时，你会看到`New File`按钮出现，如图 2-6 所示。点击`New File`并将你的文件命名为`hello_world.py`，然后按`Enter`。一旦它在编辑器中打开，写下以下代码行：

```
print("hello world!")
```

还记得 Jupyter notebooks 会方便地自动打印最后一行的返回值吗？当你运行传统的 Python 脚本时，你需要明确告诉 Python 要打印什么，这就是为什么你需要在这里使用`print`函数。在状态栏中，你现在应该看到你的 Python 版本，例如`Python 3.8.5 64-bit (conda)`。如果你点击它，命令面板将打开，允许你选择不同的 Python 解释器（如果你有多个的话，这包括 Conda 环境）。你的设置现在应该看起来像图 2-6。

![pyfe 0206](img/pyfe_0206.png)

###### 图 2-6. 打开 hello_world.py 的 VS Code

在我们运行脚本之前，请确保通过按 Windows 上的`Ctrl+S`或 macOS 上的`Command+S`来保存它。使用 Jupyter notebooks 时，我们可以简单地选择一个单元格并按`Shift+Enter`来运行该单元格。使用 VS Code，你可以从 Anaconda Prompt 运行代码，或者点击运行按钮。从 Anaconda Prompt 运行 Python 代码是你最可能运行服务器上脚本的方式，因此了解其工作原理很重要。

### Anaconda Prompt

打开一个 Anaconda Prompt，`cd`到包含脚本的目录，然后像这样运行脚本：

```
 (base)> cd C:\Users\username\python-for-excel
(base)> python hello_world.py
hello world!
```

最后一行是脚本打印的输出。请注意，如果你不在与 Python 文件相同的目录中，你需要使用 Python 文件的完整路径：

```
 (base)> python C:\Users\username\python-for-excel\hello_world.py
hello world!
```

### Anaconda Prompt 中的长文件路径

处理长文件路径的一种便捷方法是将文件拖放到你的 Anaconda Prompt 上。这将在光标所在位置写入完整路径。

### VS Code 中的 Anaconda Prompt

你不需要离开 VS Code 来使用 Anaconda Prompt：VS Code 有一个集成终端，你可以通过键盘快捷键`` Ctrl+` ``或通过`View` > `Terminal`来显示它。由于它在项目文件夹中打开，你不需要先更改目录：

```
 (base)> python hello_world.py
hello world!
```

### VS Code 中的运行按钮

在 VS Code 中，有一种简单的方法可以运行代码而无需使用 Anaconda Prompt：当你编辑 Python 文件时，你会在右上角看到一个小的绿色播放按钮，如图 2-6 所示。点击它将自动在底部打开终端并在那里运行代码。

## 打开模式

VS Code 在资源管理器（活动栏）中单击文件时有一个非常规的默认行为：文件以*预览模式*打开，这意味着你单击的下一个文件将替换它，除非你对该文件进行了一些更改。如果你想关闭单击行为（这样单击将选择文件，双击将打开它），请转到`Preferences` > `Settings`（Windows 上为`Ctrl+,`，macOS 上为`Command+,`），并将`Workbench` > `List: Open Mode`下的下拉菜单设置为`doubleClick`。

此时，你知道如何在 VS Code 中创建、编辑和运行 Python 脚本。VS Code 还能做更多事情：在附录 B 中，我解释了如何使用调试器以及如何使用 VS Code 运行 Jupyter notebooks。

# 结论

在本章中，我向你展示了如何安装和使用我们将要使用的工具：Anaconda Prompt、Jupyter notebooks 和 VS Code。我们还在 Python REPL、Jupyter notebook 和 VS Code 脚本中运行了一些 Python 代码。

我确实建议你熟悉 Anaconda Prompt，因为一旦你习惯了它，它将给你带来很大的便利。在云端使用 Jupyter notebooks 也非常方便，因为它允许你在浏览器中运行本书前三部分的代码示例。

有了一个正常工作的开发环境，你现在准备好学习下一章了，在那里你将学到足够的 Python 知识，以便能够跟上本书的其余部分。

^(1) 32 位系统仅存在于 Windows 上，并且已经变得罕见。找出你拥有哪个 Windows 版本的一个简单方法是转到文件资源管理器中的`C:\`驱动器。如果你同时看到`Program Files`和`Program Files (x86)`文件夹，那么你使用的是 64 位版本的 Windows。如果你只能看到`Program Files`文件夹，那么你使用的是 32 位系统。

# 第 3 章. Python 入门

安装了 Anaconda 并运行了 Jupyter notebooks 后，你已经具备了开始学习 Python 所需的一切。虽然本章没有超出基础知识太多，但它仍然涵盖了很多内容。如果你处于编程生涯的初期，可能会有很多内容需要消化。然而，一旦你在后面的章节中将它们作为实际示例的一部分使用，大多数概念会变得更加清晰，所以如果你第一次没有完全理解某些内容，也不必担心。每当 Python 和 VBA 有显著差异时，我会指出来，以确保你能顺利地从 VBA 过渡到 Python，并意识到明显的陷阱。如果你以前没有做过任何 VBA，可以随意忽略这些部分。

我将从 Python 的基本数据类型开始本章，例如整数和字符串。之后，我将介绍索引和切片，这是 Python 中的一个核心概念，它允许你访问序列的特定元素。接下来是可以容纳多个对象的数据结构，如列表和字典。我将继续介绍 if 语句以及 for 和 while 循环，然后介绍函数和模块，它们允许你组织和构建代码。为了结束本章，我将向你展示如何正确格式化你的 Python 代码。正如你现在可能已经猜到的，本章的技术性很强。因此，在 Jupyter notebook 中自己运行示例是一个好主意，可以让一切更具互动性和趣味性。你可以自己输入示例，也可以使用配套仓库中提供的 notebook 来运行它们。

## 数据类型



Python，像所有其他编程语言一样，通过为数字、文本、布尔值等分配不同的*数据类型*来区别对待它们。我们将最常使用的数据类型是整数、浮点数、布尔值和字符串。在本节中，我将通过几个例子逐一介绍它们。然而，为了能够理解数据类型，我首先需要解释什么是对象。

## 对象

在 Python 中，*一切*都是对象，包括数字、字符串、函数以及我们将在本章中遇到的所有其他内容。对象可以通过让你访问一组变量和函数，使复杂的事情变得简单直观。所以，在开始之前，让我先简单说说变量和函数！

### 变量

在 Python 中，*变量*是你使用等号分配给对象的名称。在下面示例的第一行中，名称`a`被分配给了对象`3`：

```
In [1]: a = 3
        b = 4
        a + b
```

```
Out[1]: 7
```

这对所有对象都适用，与 VBA 相比更简单，在 VBA 中，对于数字和字符串等数据类型使用等号，而对于工作簿或工作表等对象则使用`Set`语句。在 Python 中，你只需将变量分配给一个新对象就可以改变它的类型。这被称为*动态类型*：

```
In [2]: a = 3
        print(a)
        a = "three"
        print(a)
```

```
3
three
```

与 VBA 不同，Python 区分大小写，因此`a`和`A`是两个不同的变量。变量名必须遵循特定规则：

*   必须以字母或下划线开头

*   必须由字母、数字和下划线组成

在简要介绍了变量之后，让我们看看如何进行函数调用！

## 函数

我将在本章后面更详细地介绍函数。目前，你只需要知道如何调用内置函数，比如我们在前面代码示例中使用的`print`。要调用一个函数，你需要在函数名后添加括号，并在括号内提供参数，这与数学表示法非常相似：

```
function_name(argument1, argument2, ...)
```

现在让我们看看变量和函数在对象上下文中是如何工作的！

### 属性和方法

在对象的上下文中，变量被称为*属性*，函数被称为*方法*：属性让你访问对象的数据，方法允许你执行操作。要访问属性和方法，你使用点表示法，像这样：`myobject.attribute` 和 `myobject.method()`。

让我们把这个变得更具体一点：如果你编写一个赛车游戏，你很可能会使用一个代表汽车的对象。`car`对象可能有一个`speed`属性，允许你通过`car.speed`获取当前速度，你可能还可以通过调用加速方法来加速汽车：`car.accelerate(10)`，这将使速度增加每小时十英里。

对象的类型及其行为由*类*定义，因此前面的示例需要你编写一个`Car`类。从`Car`类中获取`car`对象的过程称为*实例化*，你通过以与调用函数相同的方式调用类来实例化一个对象：`car = Car()`。我们不会在本书中编写自己的类，但如果你对这如何工作感兴趣，请查看附录 C。

我们将在下一节中使用第一个对象方法将文本字符串转换为大写，并在本章末尾讨论`datetime`对象时回到对象和类的主题。现在，让我们继续讨论那些具有数值数据类型的对象！

## 数值类型

数据类型`int`和`float`分别表示*整数*和*浮点数*。要找出给定对象的数据类型，使用内置的`type`：

```
In [3]: type(4)
```

```
Out[3]: int
```

```
In [4]: type(4.4)
```

```
Out[4]: float
```

如果你想强制一个数字为`float`而不是`int`，使用尾随小数点或`float`构造函数就足够了：

```
In [5]: type(4.)
```

```
Out[5]: float
```

```
In [6]: float(4)
```

```
Out[6]: 4.0
```

最后一个例子也可以反过来：使用`int`构造函数，你可以将`float`转换为`int`。如果小数部分不为零，它将被截断：

```
In [7]: int(4.9)
```

```
Out[7]: 4
```

### Excel 单元格总是存储浮点数

当你从 Excel 单元格读取一个数字并将其作为参数提供给期望整数的 Python 函数时，你可能需要将`float`转换为`int`。原因是 Excel 单元格中的数字在后台总是存储为浮点数，即使 Excel 向你显示的看起来像整数。

Python 还有更多数值类型，但本书不会使用：有`decimal`、`fraction`和`complex`数据类型。如果浮点不精确性（见侧边栏）是个问题，请使用`decimal`类型以获得精确结果。不过这些情况非常罕见。经验法则是：如果 Excel 足以满足计算需求，就使用浮点数。

### 数学运算符

使用数字进行计算需要使用数学运算符，如加号或减号。除了幂运算符之外，如果你来自 Excel，应该不会有任何意外：

```
In [9]: 3 + 4  # 求和
```

```
Out[9]: 7
```

```
In [10]: 3 - 4 # 减法
```

```
Out[10]: -1
```

```
In [11]: 3 / 4  # 除法
```

```
Out[11]: 0.75
```

```
In [12]: 3 * 4  # 乘法
```

```
Out[12]: 12
```

```
In [13]: 3**4  # 幂运算符（Excel 使用 3⁴）
```

```
Out[13]: 81
```

```
In [14]: 3 * (3 + 4)  # 使用括号
```

```
Out[14]: 21
```

介绍了整数和浮点数之后，让我们直接进入下一节关于布尔值的内容！

## 布尔值

Python 中的布尔类型是`True`或`False`，与 VBA 完全相同。然而，布尔运算符`and`、`or`和`not`都是小写的，而 VBA 显示它们是大写的。布尔表达式与 Excel 中的工作方式类似，除了相等和不等运算符：

```
In [17]: 3 == 4  # 相等（Excel 使用 3 = 4）
```

```
Out[17]: False
```

```
In [18]: 3 != 4  # 不等（Excel 使用 3 <> 4）
```

```
Out[18]: True
```

```
In [19]: 3 < 4  # 小于。使用 > 表示大于。
```

```
Out[19]: True
```

```
In [20]: 3 <= 4  # 小于或等于。使用 >= 表示大于或等于。
```

```
Out[20]: True
```

```
In [21]: # 你可以链接逻辑表达式
         # 在 VBA 中，这将是：10 < 12 And 12 < 17
         # 在 Excel 公式中，这将是：=AND(10 < 12, 12 < 17)
         10 < 12 < 17
```

```
Out[21]: True
```

```
In [22]: not True  # "not" 运算符
```

```
Out[22]: False
```

```
In [23]: False and True  # "and" 运算符
```

```
Out[23]: False
```

```
In [24]: False or True  # "or" 运算符
```

```
Out[24]: True
```

每个 Python 对象都计算为`True`或`False`。大多数对象是`True`，但有些计算为`False`，包括`None`（见侧边栏）、`False`、`0`或空数据类型，例如空字符串（我将在下一节介绍字符串）。

要再次检查一个对象是`True`还是`False`，使用`bool`构造函数：

```
In [25]: bool(2)
```

```
Out[25]: True
```

```
In [26]: bool(0)
```

```
Out[26]: False
```

```
In [27]: bool("some text")  # 我们马上就会介绍字符串
```

```
Out[27]: True
```

```
In [28]: bool("")
```

```
Out[28]: False
```

```
In [29]: bool(None)
```

```
Out[29]: False
```

掌握了布尔值之后，还剩下一个基本数据类型：文本数据，也就是更广为人知的*字符串*。

## 字符串



如果你曾在 VBA 中处理过超过一行、包含变量和字面引号的字符串，你可能希望它能更简单些。幸运的是，这正是 Python 特别擅长的领域。字符串可以使用双引号（`"`）或单引号（`'`）来表示。唯一的条件是必须以相同类型的引号开始和结束字符串。你可以使用`+`连接字符串，或使用`*`重复字符串。由于我在上一章尝试 Python REPL 时已经展示了重复的情况，这里是一个使用加号的示例：

```
In [30]: "A double quote string. " + 'A single quote string.'
```

```
Out[30]: 'A double quote string. A single quote string.'
```

根据你想写的内容，使用单引号或双引号可以帮助你轻松打印字面引号，而无需转义它们。如果你仍然需要转义一个字符，可以在它前面加上反斜杠：

```
In [31]: print("Don't wait! " + 'Learn how to "speak" Python.')
```

```
Don't wait! Learn how to "speak" Python.
```

```
In [32]: print("It's easy to \"escape\" characters with a leading \\.")
```

```
It's easy to "escape" characters with a leading \.
```

当你将字符串与变量混合使用时，通常使用*f-strings*，即*格式化字符串字面量*的简称。只需在字符串前加上`f`，并在花括号中使用变量：

```
In [33]: # 注意 Python 如何让你在一行中方便地将多个值赋给多个变量
         first_adjective, second_adjective = "free", "open source"
         f"Python is {first_adjective} and {second_adjective}."
```

```
Out[33]: 'Python is free and open source.'
```

正如我在本节开头提到的：字符串像其他一切一样是对象，它们提供了一些方法（即函数）来对该字符串执行操作。例如，这就是如何在大小写字母之间转换：

```
In [34]: "PYTHON".lower()
```

```
Out[34]: 'python'
```

```
In [35]: "python".upper()
```

```
Out[35]: 'PYTHON'
```

处理字符串时，一项常规任务是选择字符串的一部分：例如，你可能想从`EURUSD`汇率表示法中获取`USD`部分。下一节将向你展示 Python 强大的索引和切片机制，它允许你做到这一点。

# 索引和切片

索引和切片让你能够访问序列的特定元素。由于字符串是字符序列，我们可以用它们来学习其工作原理。在下一节中，我们将遇到其他支持索引和切片的序列，如列表和元组。

## 索引

图 3-1 介绍了*索引*的概念：Python 是基于零的，这意味着序列中的第一个元素由索引`0`引用。从`-1`开始的负索引允许你从序列末尾引用元素。

![pyfe 0301](img/pyfe_0301.png)

###### 图 3-1. 从序列的开头和末尾进行索引

# VBA 开发者的常见错误陷阱

如果你来自 VBA，索引是一个常见的错误陷阱。VBA 对大多数集合（如工作表`Sheets(1)`）使用基于一的索引，但对数组`MyArray(0)`使用基于零的索引，尽管该默认值可以更改。另一个区别是 VBA 使用圆括号进行索引，而 Python 使用方括号。

索引的语法如下：

```
sequence[index]
```

因此，你可以这样访问字符串中的特定元素：

```
In [36]: language = "PYTHON"
```

```
In [37]: language[0]
```

```
Out[37]: 'P'
```

```
In [38]: language[1]
```

```
Out[38]: 'Y'
```

```
In [39]: language[-1]
```

```
Out[39]: 'N'
```

```
In [40]: language[-2]
```

```
Out[40]: 'O'
```

然而，通常你想提取的不止一个字符——这就是切片的用武之地。

## 切片

如果你想从序列中获取多个元素，可以使用*切片*语法，其工作方式如下：

```
sequence[start:stop:step]
```

Python 使用半开区间：`start`索引包含在内，而`stop`索引不包含在内。如果你省略`start`或`stop`参数，它将分别包含从开头到末尾的所有内容。`step`决定了方向和步长：例如，`2`将从左到右返回每个第二个元素，`-3`将从右到左返回每个第三个元素。默认步长为 1：

```
In [41]: language[:3]  # 等同于 s[0:3]
```

```
Out[41]: 'PYT'
```

```
In [42]: language[1:3]
```

```
Out[42]: 'YT'
```

```
In [43]: language[-3:]  # 等同于 s[-3:6]
```

```
Out[43]: 'HON'
```

```
In [44]: language[-3:-1]
```

```
Out[44]: 'HO'
```

```
In [45]: language[::2]  # 每第二个元素
```

```
Out[45]: 'PTO'
```

```
In [46]: language[-1:-4:-1]  # 负步长从右到左
```

```
Out[46]: 'NOH'
```

到目前为止，我们只看了单个索引或切片操作，但 Python 还允许你将多个索引和切片操作*链接*在一起。例如，如果你想获取最后三个字符中的第二个字符，可以这样做：

```
In [47]: language[-3:][1]
```

```
Out[47]: 'O'
```

这等同于`language[-2]`，所以在这种情况下，使用链接没有太大意义，但当我们使用列表（我将在下一节介绍的数据结构之一）进行索引和切片时，它会更有意义。

# 数据结构

Python 提供了强大的数据结构，使得处理对象集合变得非常容易。在本节中，我将介绍列表、字典、元组和集合。虽然每种数据结构都有略微不同的特性，但它们都能够容纳多个对象。在 VBA 中，你可能使用过集合或数组来容纳多个值。VBA 甚至提供了一种称为字典的数据结构，其概念与 Python 的字典相同。然而，它仅在 Windows 版本的 Excel 中默认可用。让我们从列表开始，这可能是你最常用的数据结构。

## 列表

*列表*能够容纳不同数据类型的多个对象。它们非常通用，你会一直使用它们。你可以这样创建一个列表：

```
[element1, element2, ...]
```

这里有两个列表，一个包含 Excel 文件的名称，另一个包含一些数字：

```
In [48]: file_names = ["one.xlsx", "two.xlsx", "three.xlsx"]
         numbers = [1, 2, 3]
```

像字符串一样，列表可以使用加号轻松连接。这也向你展示了列表可以容纳不同类型的对象：

```
In [49]: file_names + numbers
```

```
Out[49]: ['one.xlsx', 'two.xlsx', 'three.xlsx', 1, 2, 3]
```

由于列表像其他一切一样是对象，列表也可以将其他列表作为其元素。我将它们称为*嵌套列表*：

```
In [50]: nested_list = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
```

如果你将其重新排列以跨越多行，你可以很容易地认识到这是矩阵或电子表格单元格范围的非常好的表示。注意方括号隐式地允许你换行（参见边栏）。通过索引和切片，你可以获得所需的元素：

```
In [51]: cells = [[1, 2, 3],
                  [4, 5, 6],
                  [7, 8, 9]]
```

```
In [52]: cells[1]  # 第二行
```

```
Out[52]: [4, 5, 6]
```

```
In [53]: cells[1][1:]  # 第二行，第二和第三列
```

```
Out[53]: [5, 6]
```

你可以更改列表中的元素：

```
In [56]: users = ["Linda", "Brian"]
```

```
In [57]: users.append("Jennifer")  # 最常见的是添加到末尾
         users
```

```
Out[57]: ['Linda', 'Brian', 'Jennifer']
```

```
In [58]: users.insert(0, "Kim")  # 在索引 0 处插入"Kim"
         users
```

```
Out[58]: ['Kim', 'Linda', 'Brian', 'Jennifer']
```



要删除一个元素，可以使用 `pop` 或 `del`。虽然 `pop` 是一个方法，但 `del` 在 Python 中是作为语句实现的：

```
In [59]: users.pop()  # 默认移除并返回最后一个元素
```

```
Out[59]: 'Jennifer'
```

```
In [60]: users
```

```
Out[60]: ['Kim', 'Linda', 'Brian']
```

```
In [61]: del users[0] # del 移除指定索引处的元素
```

你还可以对列表进行一些其他有用的操作：

```
In [62]: len(users)  # 长度
```

```
Out[62]: 2
```

```
In [63]: "Linda" in users  # 检查 users 是否包含 "Linda"
```

```
Out[63]: True
```

```
In [64]: print(sorted(users))  # 返回一个新的已排序列表
         print(users)  # 原始列表保持不变
```

```
['Brian', 'Linda']
['Linda', 'Brian']
```

```
In [65]: users.sort()  # 对原始列表进行排序
         users
```

```
Out[65]: ['Brian', 'Linda']
```

请注意，`len` 和 `in` 也可以用于字符串：

```
In [66]: len("Python")
```

```
Out[66]: 6
```

```
In [67]: "free" in "Python is free and open source."
```

```
Out[67]: True
```

要访问列表中的元素，你需要通过它们的位置或索引来引用——这并不总是实用的。下一节的主题——字典，允许你通过键（通常是一个名称）来访问元素。

## 字典

*字典*将键映射到值。你会经常遇到键/值组合。创建字典最简单的方法如下：

```
{key1: value1, key2: value2, ...}
```

虽然列表允许你通过索引（即位置）访问元素，但字典允许你通过键访问元素。与索引一样，键也是通过方括号访问的。以下代码示例将使用一个货币对（键）映射到汇率（值）：

```
In [68]: exchange_rates = {"EURUSD": 1.1152,
                           "GBPUSD": 1.2454,
                           "AUDUSD": 0.6161}
```

```
In [69]: exchange_rates["EURUSD"]  # 访问 EURUSD 汇率
```

```
Out[69]: 1.1152
```

以下示例展示了如何更改现有值以及添加新的键/值对：

```
In [70]: exchange_rates["EURUSD"] = 1.2  # 更改现有值
         exchange_rates
```

```
Out[70]: {'EURUSD': 1.2, 'GBPUSD': 1.2454, 'AUDUSD': 0.6161}
```

```
In [71]: exchange_rates["CADUSD"] = 0.714  # 添加新的键/值对
         exchange_rates
```

```
Out[71]: {'EURUSD': 1.2, 'GBPUSD': 1.2454, 'AUDUSD': 0.6161, 'CADUSD': 0.714}
```

合并两个或多个字典最简单的方法是将它们*解包*到一个新字典中。你通过使用两个前导星号来解包字典。如果第二个字典包含第一个字典中的键，则第一个字典中的值将被覆盖。你可以通过查看 `GBPUSD` 汇率并与本节开头的原始汇率进行比较来观察到这一点：

```
In [72]: {**exchange_rates, **{"SGDUSD": 0.7004, "GBPUSD": 1.2222}}
```

```
Out[72]: {'EURUSD': 1.2,
          'GBPUSD': 1.2222,
          'AUDUSD': 0.6161,
          'CADUSD': 0.714,
          'SGDUSD': 0.7004}
```

Python 3.9 引入了管道字符作为字典的专用合并运算符，这允许你将上面的表达式简化为：

```
exchange_rates | {"SGDUSD": 0.7004, "GBPUSD": 1.2222}
```

许多对象都可以用作键，例如整数：

```
In [73]: currencies = {1: "EUR", 2: "USD", 3: "AUD"}
```

```
In [74]: currencies[1]
```

```
Out[74]: 'EUR'
```

通过使用 `get` 方法，字典允许你在键不存在时使用默认值：

```
In [75]: # currencies[100] 会引发异常。除了 100，
         # 你也可以使用任何其他不存在的键。
         currencies.get(100, "N/A")
```

```
Out[75]: 'N/A'
```

当你在 VBA 中使用 `Case` 语句时，通常可以使用字典。上面的例子在 VBA 中可以这样写：

```
Select Case x
Case 1
    Debug.Print "EUR"
Case 2
    Debug.Print "USD"
Case 3
    Debug.Print "AUD"
Case Else
    Debug.Print "N/A"
End Select
```

既然你知道了如何使用字典，让我们继续介绍下一个数据结构：元组。它们与列表相似，但有一个很大的区别，我们将在下一节中看到。

## 元组

*元组*与列表相似，不同之处在于它们是*不可变的*：一旦创建，其元素就不能更改。虽然你经常可以互换使用元组和列表，但对于在整个程序中从不改变的集合，元组是显而易见的选择。元组通过用逗号分隔值来创建：

```
mytuple = element1, element2, ...
```

使用括号通常使它更易于阅读：

```
In [76]: currencies = ("EUR", "GBP", "AUD")
```

元组允许你以与列表相同的方式访问元素，但不允许你更改元素。相反，连接元组将在后台创建一个新元组，然后将你的变量绑定到这个新元组：

```
In [77]: currencies[0]  # 访问第一个元素
```

```
Out[77]: 'EUR'
```

```
In [78]: # 连接元组将返回一个新元组。
         currencies + ("SGD",)
```

```
Out[78]: ('EUR', 'GBP', 'AUD', 'SGD')
```

我在附录 C 中详细解释了*可变*与*不可变*对象的区别，但现在，让我们看看本节的最后一个数据结构：集合。

## 集合

*集合*是没有重复元素的集合。虽然你可以将它们用于集合论操作，但在实践中，它们通常有助于获取列表或元组的唯一值。你通过使用花括号来创建集合：

```
{element1, element2, ...}
```

要获取列表或元组中的唯一对象，请使用 `set` 构造函数，如下所示：

```
In [79]: set(["USD", "USD", "SGD", "EUR", "USD", "EUR"])
```

```
Out[79]: {'EUR', 'SGD', 'USD'}
```

除此之外，你还可以应用集合论操作，如交集和并集：

```
In [80]: portfolio1 = {"USD", "EUR", "SGD", "CHF"}
         portfolio2 = {"EUR", "SGD", "CAD"}
```

```
In [81]: # 等同于 portfolio2.union(portfolio1)
         portfolio1.union(portfolio2)
```

```
Out[81]: {'CAD', 'CHF', 'EUR', 'SGD', 'USD'}
```

```
In [82]: # 等同于 portfolio2.intersection(portfolio1)
         portfolio1.intersection(portfolio2)
```

```
Out[82]: {'EUR', 'SGD'}
```

有关集合操作的完整概述，请参阅[官方文档](https://docs.python.org/3/library/stdtypes.html)。在继续之前，让我们快速回顾一下我们刚刚在表 3-1 中遇到的四种数据结构。它展示了每种数据结构的一个示例，使用了我在前面段落中使用的符号，即所谓的*字面量*。此外，我还列出了它们的构造函数，这些构造函数提供了使用字面量的替代方法，并且通常用于从一种数据结构转换为另一种数据结构。例如，要将元组转换为列表，请执行：

```
In [83]: currencies = "USD", "EUR", "CHF"
         currencies
```

```
Out[83]: ('USD', 'EUR', 'CHF')
```

```
In [84]: list(currencies)
```

```
Out[84]: ['USD', 'EUR', 'CHF']
```

表 3-1\. 数据结构

| 数据结构 | 字面量 | 构造函数 |

| --- | --- | --- |

| 列表 | `[1, 2, 3]` | `list((1, 2, 3))` |

| 字典 | `{"a": 1, "b": 2}` | `dict(a=1, b=2)` |

| 元组 | `(1, 2, 3)` | `tuple([1, 2, 3])` |

| 集合 | `{1, 2, 3}` | `set((1, 2, 3))` |

至此，你已经了解了所有重要的数据类型，包括基本类型（如浮点数和字符串）以及数据结构（如列表和字典）。在下一节中，我们将继续介绍控制流。

# 控制流



本节将介绍 `if` 语句以及 `for` 和 `while` 循环。`if` 语句允许你在满足特定条件时执行某些代码行，而 `for` 和 `while` 循环则会重复执行一段代码块。在本节末尾，我还将介绍列表推导式，这是一种构建列表的方法，通常可以作为 `for` 循环的替代方案。本节将从代码块的定义开始，为此我还需要介绍 Python 最显著的特性之一：有意义的空白字符。

## 代码块与 `pass` 语句

*代码块*定义了源代码中用于特定目的的部分。例如，你使用代码块来定义程序循环执行的行，或者它构成了函数的定义。在 Python 中，你通过缩进来定义代码块，而不是像 VBA 那样使用关键字，或像大多数其他语言那样使用花括号。这被称为*有意义的空白字符*。Python 社区已约定使用四个空格作为缩进，但你通常通过按 `Tab` 键来输入它们：Jupyter notebooks 和 VS Code 都会自动将你的 `Tab` 键转换为四个空格。让我通过 `if` 语句来展示代码块是如何正式定义的：

```
if condition:
    pass  # Do nothing
```

代码块之前的行总是以冒号结尾。由于当你不再缩进一行时，代码块就结束了，因此如果你想创建一个什么都不做的虚拟代码块，就需要使用 `pass` 语句。在 VBA 中，这对应于以下内容：

```
If condition Then
    ' Do nothing
End If
```

既然你知道了如何定义代码块，让我们在下一节中开始使用它们，届时我将正式介绍 `if` 语句。

## `if` 语句与条件表达式

为了介绍 *`if` 语句*，让我重现第 1 章中“可读性与可维护性”的例子，但这次用 Python 来写：

```
In [85]: i = 20
         if i < 5:
             print("i is smaller than 5")
         elif i <= 10:
             print("i is between 5 and 10")
         else:
             print("i is bigger than 10")
```

```
i is bigger than 10
```

如果你像我们在第 1 章中那样做，即缩进 `elif` 和 `else` 语句，你会得到一个 `SyntaxError`。Python 不会让你以不同于逻辑的方式缩进代码。与 VBA 相比，关键字是小写的，并且 Python 使用 `elif` 而不是 VBA 中的 `ElseIf`。`if` 语句是判断一个程序员是 Python 新手还是已经采用了 *Pythonic* 风格的简单方法：在 Python 中，一个简单的 `if` 语句不需要任何括号，并且要测试一个值是否为 `True`，你不需要显式地这样做。以下是我的意思：

```
In [86]: is_important = True
         if is_important:
             print("This is important.")
         else:
             print("This is not important.")
```

```
This is important.
```

如果你想检查一个序列（如列表）是否为空，同样的方法也适用：

```
In [87]: values = []
         if values:
             print(f"The following values were provided: {values}")
         else:
             print("There were no values provided.")
```

```
There were no values provided.
```

来自其他语言的程序员通常会写类似 `if (is_important == True)` 或 `if len(values) > 0` 的代码。

*条件表达式*，也称为*三元运算符*，允许你使用更紧凑的风格来编写简单的 `if`/`else` 语句：

```
In [88]: is_important = False
         print("important") if is_important else print("not important")
```

```
not important
```

掌握了 `if` 语句和条件表达式后，让我们在下一节中将注意力转向 `for` 和 `while` 循环。

## `for` 和 `while` 循环

如果你需要重复执行某些操作，比如打印十个不同变量的值，那么不复制粘贴十次 `print` 语句对你来说是大有裨益的。相反，使用 `for` 循环来为你完成这项工作。`for` 循环遍历序列（如列表、元组或字符串）的项（记住，字符串是字符序列）。作为一个入门示例，让我们创建一个 `for` 循环，它获取 `currencies` 列表的每个元素，将其赋值给变量 `currency` 并打印它——一个接一个，直到列表中没有更多元素：

```
In [89]: currencies = ["USD", "HKD", "AUD"]

         for currency in currencies:
             print(currency)
```

```
USD
HKD
AUD
```

顺便提一下，VBA 的 `For Each` 语句与 Python 的 `for` 循环工作方式相似。上面的例子在 VBA 中可以这样写：

```
Dim currencies As Variant
Dim curr As Variant  'currency is a reserved word in VBA

currencies = Array("USD", "HKD", "AUD")

For Each curr In currencies
    Debug.Print curr
Next
```

在 Python 中，如果你需要在 `for` 循环中使用计数器变量，`range` 或 `enumerate` 内置函数可以帮到你。让我们先看看 `range`，它提供一个数字序列：你可以通过提供单个 `stop` 参数，或者提供 `start` 和 `stop` 参数（以及可选的 `step` 参数）来调用它。与切片类似，`start` 是包含的，`stop` 是不包含的，`step` 决定步长，默认值为 1：

```
range(stop)
range(start, stop, step)
```

`range` 是惰性求值的，这意味着除非你明确要求，否则你不会看到它生成的序列：

```
In [90]: range(5)
```

```
Out[90]: range(0, 5)
```

将 range 转换为列表可以解决这个问题：

```
In [91]: list(range(5))  # stop argument
```

```
Out[91]: [0, 1, 2, 3, 4]
```

```
In [92]: list(range(2, 5, 2))  # start, stop, step arguments
```

```
Out[92]: [2, 4]
```

不过，大多数时候没有必要用 `list` 包裹 `range`：

```
In [93]: for i in range(3):
             print(i)
```

```
0
1
2
```

如果你在遍历序列时需要一个计数器变量，请使用 `enumerate`。它返回一个 `(index, element)` 元组的序列。默认情况下，索引从零开始，每次递增一。你可以在循环中这样使用 `enumerate`：

```
In [94]: for i, currency in enumerate(currencies):
             print(i, currency)
```

```
0 USD
1 HKD
2 AUD
```

遍历元组和集合的方式与列表相同。当你遍历字典时，Python 会遍历键：

```
In [95]: exchange_rates = {"EURUSD": 1.1152,
                           "GBPUSD": 1.2454,
                           "AUDUSD": 0.6161}
         for currency_pair in exchange_rates:
             print(currency_pair)
```

```
EURUSD
GBPUSD
AUDUSD
```

通过使用 `items` 方法，你可以同时获取键和值作为元组：

```
In [96]: for currency_pair, exchange_rate in exchange_rates.items():
             print(currency_pair, exchange_rate)
```

```
EURUSD 1.1152
GBPUSD 1.2454
AUDUSD 0.6161
```

要退出循环，请使用 `break` 语句：

```
In [97]: for i in range(15):
             if i == 2:
                 break
             else:
                 print(i)
```

```
0
1
```

你可以使用 `continue` 语句跳过循环的剩余部分，这意味着执行将继续到新的循环和下一个元素：

```
In [98]: for i in range(4):
             if i == 2:
                 continue
             else:
                 print(i)
```

```
0
1
3
```

比较 VBA 和 Python 中的 `for` 循环时，有一个微妙的区别：在 VBA 中，计数器变量在循环结束后会增加到超过你的上限：

```
For i = 1 To 3
    Debug.Print i
Next i
Debug.Print i
```

这会打印：

```
1
2
3
4
```

在 Python 中，它的行为可能符合你的预期：

```
In [99]: for i in range(1, 4):
             print(i)
         print(i)
```

```
1
2
3
3
```



除了遍历序列，你也可以使用 *while 循环* 在某个条件为真时持续运行循环：

```
In [100]: n = 0
          while n <= 2:
              print(n)
              n += 1
```

```
0
1
2
```

# 增强赋值

我在上一个示例中使用了 *增强赋值* 符号：`n += 1`。这等同于编写 `n = n + 1`。它适用于我之前介绍的所有其他数学运算符，例如，对于减法，你可以写 `n -= 1`。

通常，你需要将某些元素收集到一个列表中以进行进一步处理。在这种情况下，Python 提供了编写循环的替代方案：列表、字典和集合推导式。

## 列表、字典和集合推导式

列表、字典和集合推导式在技术上是创建相应数据结构的一种方式，但它们经常替代 for 循环，这就是我在这里介绍它们的原因。假设在以下美元货币对列表中，你想挑选出美元作为第二货币的货币对。你可以编写以下 for 循环：

```
In [101]: currency_pairs = ["USDJPY", "USDGBP", "USDCHF",
                            "USDCAD", "AUDUSD", "NZDUSD"]
```

```
In [102]: usd_quote = []
          for pair in currency_pairs:
              if pair[3:] == "USD":
                  usd_quote.append(pair[:3])
          usd_quote
```

```
Out[102]: ['AUD', 'NZD']
```

使用 *列表推导式* 通常更容易编写。列表推导式是创建列表的一种简洁方式。你可以从这个示例中掌握其语法，它与前面的 for 循环功能相同：

```
In [103]: [pair[:3] for pair in currency_pairs if pair[3:] == "USD"]
```

```
Out[103]: ['AUD', 'NZD']
```

如果你没有任何条件需要满足，只需省略 if 部分即可。例如，要反转所有货币对，使第一种货币变为第二种，反之亦然，你可以这样做：

```
In [104]: [pair[3:] + pair[:3] for pair in currency_pairs]
```

```
Out[104]: ['JPYUSD', 'GBPUSD', 'CHFUSD', 'CADUSD', 'USDAUD', 'USDNZD']
```

对于字典，有字典推导式：

```
In [105]: exchange_rates = {"EURUSD": 1.1152,
                            "GBPUSD": 1.2454,
                            "AUDUSD": 0.6161}
          {k: v * 100 for (k, v) in exchange_rates.items()}
```

```
Out[105]: {'EURUSD': 111.52, 'GBPUSD': 124.54, 'AUDUSD': 61.61}
```

对于集合，有集合推导式：

```
In [106]: {s + "USD" for s in ["EUR", "GBP", "EUR", "HKD", "HKD"]}
```

```
Out[106]: {'EURUSD', 'GBPUSD', 'HKDUSD'}
```

至此，你已经能够编写简单的脚本，因为你已经了解了 Python 的大部分基础构建模块。在下一节中，你将学习如何组织代码，以便在脚本开始变大时保持其可维护性。

# 代码组织

在本节中，我们将探讨如何将你的代码组织成可维护的结构：我将首先介绍函数及其所有常用细节，然后向你展示如何将代码拆分成不同的 Python 模块。关于模块的知识将使我们能够通过研究标准库中的 `datetime` 模块来结束本节。

## 函数

即使你只使用 Python 编写简单脚本，你仍然会经常编写函数：它们是每种编程语言最重要的构造之一，允许你从程序中的任何位置重用相同的代码行。我们将通过定义一个函数来开始本节，然后看看如何调用它！

### 定义函数

要在 Python 中编写自己的函数，你必须使用关键字 `def`，它代表函数 *定义*。与 VBA 不同，Python 不区分函数和子程序。在 Python 中，子程序的等价物只是一个不返回任何值的函数。Python 中的函数遵循代码块的语法，即你用冒号结束第一行，并缩进函数体：

```
def function_name(required_argument, optional_argument=default_value, ...):
    return value1, value2, ...
```

必需参数

必需参数没有默认值。多个参数用逗号分隔。

可选参数

你通过提供默认值使参数成为可选的。如果没有有意义的默认值，通常使用 `None` 使参数可选。

返回值

`return` 语句定义函数返回的值。如果你省略它，函数会自动返回 `None`。Python 方便地允许你返回多个值，用逗号分隔。

为了能够使用函数，让我们定义一个能够将温度从华氏度或开尔文转换为摄氏度的函数：

```
In [107]: def convert_to_celsius(degrees, source="fahrenheit"):
              if source.lower() == "fahrenheit":
                  return (degrees-32) * (5/9)
              elif source.lower() == "kelvin":
                  return degrees - 273.15
              else:
                  return f"Don't know how to convert from {source}"
```

我使用了字符串方法 `lower`，它将提供的字符串转换为小写。这允许我们接受任何大小写的 `source` 字符串，同时比较仍然有效。定义了 `convert_to_celsius` 函数后，让我们看看如何调用它！

### 调用函数

正如本章开头简要提到的，你通过在函数名后添加括号来调用函数，括号内包含函数参数：

```
value1, value2, ... = function_name(positional_arg, arg_name=value, ...)
```

位置参数

如果你提供一个值作为位置参数（`positional_arg`），则根据函数定义中的位置将值与参数匹配。

关键字参数

通过以 `arg_name=value` 的形式提供参数，你提供的是关键字参数。这样做的好处是你可以以任何顺序提供参数。它对读者来说也更明确，可以更容易理解。例如，如果函数定义为 `f(a, b)`，你可以这样调用函数：`f(b=1, a=2)`。这个概念也存在于 VBA 中，你可以通过这样调用函数来使用关键字参数：`f(b:=1, a:=1)`。

让我们使用 `convert_to_celsius` 函数来实际操作一下，看看这一切在实践中是如何工作的：

```
In [108]: convert_to_celsius(100, "fahrenheit")  # 位置参数
```

```
Out[108]: 37.77777777777778
```

```
In [109]: convert_to_celsius(50)  # 将使用默认的 source（fahrenheit）
```

```
Out[109]: 10.0
```

```
In [110]: convert_to_celsius(source="kelvin", degrees=0)  # 关键字参数
```

```
Out[110]: -273.15
```

现在你知道了如何定义和调用函数，让我们看看如何借助模块来组织它们。

## 模块和导入语句

当你为更大的项目编写代码时，你最终必须将其拆分成不同的文件，以便将其组织成可维护的结构。正如我们在上一章中已经看到的，Python 文件的扩展名是 `.py`，你通常将主文件称为 *脚本*。如果你现在希望你的主脚本访问其他文件中的功能，你需要先 *导入* 该功能。在这种情况下，Python 源文件被称为 *模块*。为了更好地理解这是如何工作的以及不同的导入选项是什么，请使用 VS Code 打开配套仓库中的 `temperature.py` 文件，参见 示例 3-1。

##### 示例 3-1\. temperature.py



```
TEMPERATURE_SCALES = ("fahrenheit", "kelvin", "celsius")

def convert_to_celsius(degrees, source="fahrenheit"):
    if source.lower() == "fahrenheit":
        return (degrees-32) * (5/9)
    elif source.lower() == "kelvin":
        return degrees - 273.15
    else:
        return f"Don't know how to convert from {source}"

print("This is the temperature module.")
```

为了能从你的 Jupyter notebook 中导入 `temperature` 模块，你需要将 Jupyter notebook 和 `temperature` 模块放在同一个目录下——就像配套代码仓库中的情况一样。导入时，你只需使用模块的名称，无需加上 `.py` 后缀。运行导入语句后，你就可以通过点号表示法访问该 Python 模块中的所有对象。例如，使用 `temperature.convert_to_celsius()` 来执行转换：

```
In [111]: import temperature
```

```
This is the temperature module.
```

```
In [112]: temperature.TEMPERATURE_SCALES
```

```
Out[112]: ('fahrenheit', 'kelvin', 'celsius')
```

```
In [113]: temperature.convert_to_celsius(120, "fahrenheit")
```

```
Out[113]: 48.88888888888889
```

请注意，我使用大写字母来命名 `TEMPERATURE_SCALES`，以表示它是一个常量——我将在本章末尾对此做更多说明。当你执行包含 `import temperature` 的单元格时，Python 会从上到下运行 `temperature.py` 文件。你可以很容易地看到这一点，因为导入模块会触发 `temperature.py` 底部的 print 函数。

# 模块只被导入一次

如果你再次运行 `import temperature` 单元格，你会注意到它不再打印任何内容。这是因为 Python 模块在每个会话中只被导入一次。如果你修改了已导入模块中的代码，你需要重启 Python 解释器才能应用所有更改，即在 Jupyter notebook 中，你需要点击 `Kernel` > `Restart`。

实际上，你通常不会在模块中放置 print 语句。这里只是为了向你展示多次导入模块的效果。最常见的是在模块中放置函数和类（关于类的更多信息，请参见附录 C）。如果你不想每次使用 temperature 模块中的对象时都输入 `temperature`，可以像这样更改导入语句：

```
In [114]: import temperature as tp
```

```
In [115]: tp.TEMPERATURE_SCALES
```

```
Out[115]: ('fahrenheit', 'kelvin', 'celsius')
```

为模块指定一个简短的别名 `tp` 可以使其更易于使用，同时仍然能清楚地知道对象的来源。许多第三方包在使用别名时建议采用特定的约定。例如，pandas 使用 `import pandas as pd`。还有一种从另一个模块导入对象的方式：

```
In [116]: from temperature import TEMPERATURE_SCALES, convert_to_celsius
```

```
In [117]: TEMPERATURE_SCALES
```

```
Out[117]: ('fahrenheit', 'kelvin', 'celsius')
```

# `__pycache__` 文件夹

当你导入 `temperature` 模块时，你会看到 Python 创建了一个名为 `__pycache__` 的文件夹，其中包含扩展名为 `.pyc` 的文件。这些是字节码编译文件，是 Python 解释器在导入模块时创建的。就我们的目的而言，我们可以简单地忽略这个文件夹，因为它是 Python 运行代码的一个技术细节。

使用 `from x import y` 语法时，你只导入特定的对象。这样做时，你将它们直接导入到主脚本的*命名空间*中：也就是说，如果不查看导入语句，你将无法判断导入的对象是在当前 Python 脚本或 Jupyter notebook 中定义的，还是来自另一个模块。这可能会导致冲突：如果你的主脚本有一个名为 `convert_to_celsius` 的函数，它将覆盖你从 temperature 模块导入的那个。然而，如果你使用前两种方法之一，你的本地函数和导入模块中的函数可以共存，分别为 `convert_to_celsius` 和 `temperature.convert_to_celsius`。

# 不要将你的脚本命名为与现有包相同的名称

一个常见的错误来源是将你的 Python 文件命名为与现有 Python 包或模块相同的名称。如果你创建一个文件来测试某些 pandas 功能，请不要将该文件命名为 `pandas.py`，因为这可能会导致冲突。

现在你知道了导入机制是如何工作的，让我们立即使用它来导入 `datetime` 模块！这也将让我们学习更多关于对象和类的知识。

## `datetime` 类

在 Excel 中处理日期和时间是常见操作，但它有局限性：例如，Excel 的时间单元格格式不支持小于毫秒的单位，并且完全不支持时区。在 Excel 中，日期和时间存储为一个简单的浮点数，称为*日期序列号*。然后 Excel 单元格被格式化以将其显示为日期和/或时间。例如，1900 年 1 月 1 日的日期序列号是 1，这意味着这也是你可以在 Excel 中使用的最早日期。时间被转换为浮点数的小数部分，例如 `01/01/1900 10:10:00` 表示为 `1.4236111111`。

在 Python 中，要处理日期和时间，你需要导入 `datetime` 模块，它是标准库的一部分。`datetime` 模块包含一个同名的类，允许我们创建 `datetime` 对象。由于模块和类同名可能会引起混淆，我将在本书中使用以下导入约定：`import datetime as dt`。这使得区分模块（`dt`）和类（`datetime`）变得容易。

到目前为止，我们大多数时候使用*字面量*来创建对象，如列表或字典。字面量指的是 Python 识别为特定对象类型的语法——对于列表，这类似于 `[1, 2, 3]`。然而，大多数对象必须通过调用它们的类来创建：这个过程称为*实例化*，因此对象也称为类的*实例*。调用类与调用函数的方式相同，即在类名后添加括号，并以与函数相同的方式提供参数。要实例化一个 `datetime` 对象，你需要像这样调用类：

```
import datetime as dt
dt.datetime(year, month, day, hour, minute, second, microsecond, timezone)
```

让我们通过几个例子来看看如何在 Python 中使用 `datetime` 对象。在本介绍中，让我们忽略时区，使用时区无关的 `datetime` 对象：

```
In [118]: # Import the datetime module as "dt"
          import datetime as dt
```

```
In [119]: # Instantiate a datetime object called "timestamp"
          timestamp = dt.datetime(2020, 1, 31, 14, 30)
          timestamp
```

```
Out[119]: datetime.datetime(2020, 1, 31, 14, 30)
```

```
In [120]: # Datetime objects offer various attributes, e.g. to get the day
          timestamp.day
```

```
Out[120]: 31
```

```
In [121]: # The difference of two datetime objects returns a timedelta object
          timestamp - dt.datetime(2020, 1, 14, 12, 0)
```

```
Out[121]: datetime.timedelta(days=17, seconds=9000)
```

```
In [122]: # Accordingly, you can also work with timedelta objects
          timestamp + dt.timedelta(days=1, hours=4, minutes=11)
```

```
Out[122]: datetime.datetime(2020, 2, 1, 18, 41)
```

要将 `datetime` 对象*格式化*为字符串，请使用 `strftime` 方法；要*解析*字符串并将其转换为 `datetime` 对象，请使用 `strptime` 函数（你可以在 [datetime 文档](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-behavior)中找到接受的格式代码概览）：

```
In [123]: # Format a datetime object in a specific way
          timestamp.strftime("%d/%m/%Y %H:%M")
```

```
Out[123]: '31/01/2020 14:30'
```



```
In [124]: # 将字符串解析为 datetime 对象
          dt.datetime.strptime("12.1.2020", "%d.%m.%Y")
```

```
Out[124]: datetime.datetime(2020, 1, 12, 0, 0)
```

在简要介绍了`datetime`模块之后，让我们继续本章的最后一个主题：如何正确地格式化你的代码。

# PEP 8：Python 代码风格指南

你可能一直在想，为什么我有时会使用带下划线的变量名，或者全部大写的变量名。本节将为你提供一些规则，让你的代码遵循 Python 的官方风格指南。Python 使用所谓的*Python 增强提案*（PEP）来讨论新语言特性的引入。其中之一，*Python 代码风格指南*，通常以其编号 PEP 8 来指代。PEP 8 是 Python 社区的一套风格建议：如果每个处理相同代码的人都遵循相同的风格指南，代码的可读性就会大大提高。这在开源世界中尤为重要，因为许多程序员在同一个项目上工作，彼此之间往往并不认识。示例 3-2 展示了一个简短的 Python 文件，以介绍最重要的约定。

##### 示例 3-2\. pep8_sample.py

```
"""此脚本展示了一些 PEP 8 规则。
"""

import datetime as dt

TEMPERATURE_SCALES = ("fahrenheit", "kelvin",
                      "celsius")

class TemperatureConverter:
    pass  # 目前不执行任何操作

def convert_to_celsius(degrees, source="fahrenheit"):
    """此函数将华氏度或开尔文温度转换为摄氏度。
    """
    if source.lower() == "fahrenheit":
        return (degrees-32) * (5/9)
    elif source.lower() == "kelvin":
        return degrees - 273.15
    else:
        return f"不知道如何从{source}转换"

celsius = convert_to_celsius(44, source="fahrenheit")
non_celcius_scales = TEMPERATURE_SCALES[:-1]

print("当前时间: " + dt.datetime.now().isoformat())
print(f"摄氏温度为: {celsius}")
```

![1](img/#ch03.xhtml_co_getting_started_with_python_CO1-1)

在顶部使用*文档字符串*解释脚本/模块的功能。文档字符串是一种特殊类型的字符串，用三引号括起来。除了作为记录代码的字符串外，文档字符串还使得编写多行字符串变得容易，并且当你的文本包含大量双引号或单引号时非常有用，因为你不需要转义它们。它们对于编写多行 SQL 查询也很有用，我们将在第 11 章中看到。

![2](img/#ch03.xhtml_co_getting_started_with_python_CO1-2)

所有导入语句都放在文件顶部，每行一个。首先列出标准库的导入，然后是第三方包的导入，最后是你自己模块的导入。此示例仅使用标准库。

![3](img/#ch03.xhtml_co_getting_started_with_python_CO1-3)

常量使用大写字母和下划线。最大行长度为七十九个字符。如果可能，利用圆括号、方括号或花括号进行隐式换行。

![4](img/#ch03.xhtml_co_getting_started_with_python_CO1-4)

类和函数与其余代码之间用两个空行分隔。

![5](img/#ch03.xhtml_co_getting_started_with_python_CO1-5)

尽管许多类（如`datetime`）都是全小写的，但你自己的类应该使用`大写单词`作为名称。有关类的更多信息，请参见附录 C。

![6](img/#ch03.xhtml_co_getting_started_with_python_CO1-6)

行内注释应与代码至少隔开两个空格。代码块应缩进四个空格。

![7](img/#ch03.xhtml_co_getting_started_with_python_CO1-7)

函数和函数参数应使用小写字母和下划线（如果它们能提高可读性）。参数名与其默认值之间不要使用空格。

![8](img/#ch03.xhtml_co_getting_started_with_python_CO1-8)

函数的文档字符串也应列出并解释函数参数。我在这里没有这样做是为了保持示例简短，但你会在配套仓库中的`excel.py`文件中找到完整的文档字符串，我们将在第 8 章中遇到它。

![9](img/#ch03.xhtml_co_getting_started_with_python_CO1-9)

冒号周围不要使用空格。

![10](img/#ch03.xhtml_co_getting_started_with_python_CO1-10)

数学运算符周围使用空格。如果使用了不同优先级的运算符，你可以考虑只在优先级最低的运算符周围添加空格。由于本例中的乘法优先级最低，我在其周围添加了空格。

![11](img/#ch03.xhtml_co_getting_started_with_python_CO1-11)

变量使用小写字母和下划线（如果它们能提高可读性）。在赋值时，等号周围使用空格。但是，在调用函数时，关键字参数的等号周围不要使用空格。

![12](img/#ch03.xhtml_co_getting_started_with_python_CO1-12)

在索引和切片时，方括号周围不要使用空格。

这是 PEP 8 的简化总结，因此当你开始更认真地使用 Python 时，最好查看原始的[PEP 8](https://www.python.org/dev/peps/pep-0008/)。PEP 8 明确指出它是一个建议，你自己的风格指南将具有优先权。毕竟，一致性是最重要的因素。如果你对其他公开可用的指南感兴趣，你可能想看看[Google 的 Python 风格指南](https://google.github.io/styleguide/pyguide.html)，它与 PEP 8 相当接近。在实践中，大多数 Python 程序员都松散地遵循 PEP 8，而忽略七十九个字符的最大行长度可能是最常见的违规行为。

由于在编写代码时可能难以正确格式化，你可以自动检查你的风格。下一节将向你展示如何在 VS Code 中实现这一点。

## PEP 8 与 VS Code

使用 VS Code 时，有一种简单的方法可以确保你的代码遵循 PEP 8：使用*代码检查工具*。代码检查工具会检查你的源代码是否存在语法和风格错误。启动命令面板（在 Windows 上按`Ctrl+Shift+P`，在 macOS 上按`Commmand+Shift+P`），然后搜索`Python: Select Linter`。一个流行的选择是*flake8*。如果启用，VS Code 每次保存文件时都会用波浪线标出问题。将鼠标悬停在这样的波浪线上，会在工具提示中给出解释。你可以通过在命令面板中搜索`Python: Enable Linting`并选择`Disable Linting`来再次关闭代码检查工具。如果你愿意，你也可以在 Anaconda Prompt 上运行`flake8`来打印报告（该命令仅在违反 PEP 8 时才打印内容，因此在`pep8_sample.py`上运行不会打印任何内容，除非你引入了违规行为）：

```
 (base)> cd C:\Users\username\python-for-excel
(base)> flake8 pep8_sample.py
```

Python 最近通过添加对*类型提示*的支持，将静态代码分析更进一步。下一节将解释它们是如何工作的。

## 类型提示



在 VBA 中，你经常会看到代码为每个变量添加数据类型缩写前缀，例如`strEmployeeName`或`wbWorkbookName`。虽然在 Python 中这样做也不会有人阻止你，但这并不常见。你也找不到与 VBA 的`Option Explicit`或`Dim`语句等效的变量类型声明方式。相反，Python 3.5 引入了一个名为*类型提示*的功能。类型提示也被称为*类型注解*，允许你声明变量的数据类型。它们完全是可选的，并且对 Python 解释器运行代码的方式没有影响（不过，像[pydantic](https://pydantic-docs.helpmanual.io)这样的第三方包可以在运行时强制执行类型提示）。类型提示的主要目的是让 VS Code 等文本编辑器在运行代码之前捕获更多错误，但它们也可以改善 VS Code 和其他编辑器的代码自动补全功能。对于类型注解代码，最流行的类型检查器是*mypy*，VS Code 允许你将其选为代码检查工具。为了了解类型注解在 Python 中如何工作，这里有一个没有类型提示的简短示例：

```
x = 1

def hello(name):
    return f"Hello {name}!"
```

以及带有类型提示的版本：

```
x: int = 1

def hello(name: str) -> str:
    return f"Hello {name}!"
```

由于类型提示在较大的代码库中通常更有意义，我将在本书的剩余部分中不使用它们。

# 结论

本章是对 Python 的一个相对紧凑的介绍。我们学习了这门语言最重要的构建块，包括数据结构、函数和模块。我们还触及了 Python 的一些特性，比如有意义的空白和代码格式化指南，也就是众所周知的 PEP 8。要继续阅读本书，你不需要了解所有细节：作为一个初学者，只要了解列表和字典、索引和切片，以及如何使用函数、模块、for 循环和 if 语句，你就能走得很远了。

与 VBA 相比，我发现 Python 更一致、更强大，但同时也更容易学习。如果你是一个 VBA 的铁杆粉丝，而本章还没有说服你，我非常确定下一部分会：在那里，我将向你介绍基于数组的计算，然后开始我们使用 pandas 库进行数据分析的旅程。让我们通过学习一些 NumPy 的基础知识来开始第二部分吧！

# 第二部分. pandas 简介

# 第 4 章. NumPy 基础

正如你可能从第 1 章中回忆的那样，NumPy 是 Python 中科学计算的核心包，为基于数组的计算和线性代数提供支持。由于 NumPy 是 pandas 的支柱，我将在本章中介绍其基础知识：在解释了 NumPy 数组是什么之后，我们将探讨向量化和广播，这两个重要的概念允许你编写简洁的数学代码，并且你将在 pandas 中再次遇到它们。之后，我们将了解为什么 NumPy 提供称为通用函数的特殊函数，最后通过学习如何获取和设置数组的值，以及解释 NumPy 数组的视图和副本之间的区别来结束本章。即使我们在本书中几乎不会直接使用 NumPy，了解其基础知识将使你在下一章中更容易学习 pandas。

# NumPy 入门

在本节中，我们将学习一维和二维 NumPy 数组，以及技术术语向量化、广播和通用函数背后的含义。

## NumPy 数组

要对上一章中遇到的嵌套列表执行基于数组的计算，你必须编写某种循环。例如，要向嵌套列表中的每个元素添加一个数字，你可以使用以下嵌套列表推导式：

```
In [1]: matrix = [[1, 2, 3],
                  [4, 5, 6],
                  [7, 8, 9]]
```

```
In [2]: [[i + 1 for i in row] for row in matrix]
```

```
Out[2]: [[2, 3, 4], [5, 6, 7], [8, 9, 10]]
```

这不太易读，更重要的是，如果你对大数组这样做，遍历每个元素会变得非常慢。根据你的用例和数组的大小，使用 NumPy 数组而不是 Python 列表进行计算，可以使你的计算速度提高几倍到大约一百倍。NumPy 通过利用用 C 或 Fortran 编写的代码来实现这种性能——这些是编译型编程语言，比 Python 快得多。NumPy 数组是一个用于*同质数据*的 N 维数组。同质意味着数组中的所有元素必须是相同的数据类型。最常见的是，你处理的是浮点数的一维和二维数组，如图 4-1 所示。

![pyfe 0401](img/pyfe_0401.png)

###### 图 4-1. 一维和二维 NumPy 数组

让我们创建一个一维和二维数组，以便在本章中使用：

```
In [3]: # 首先，让我们导入 NumPy
        import numpy as np
```

```
In [4]: # 用简单列表构造数组会得到一个一维数组
        array1 = np.array([10, 100, 1000.])
```

```
In [5]: # 用嵌套列表构造数组会得到一个二维数组
        array2 = np.array([[1., 2., 3.],
                           [4., 5., 6.]])
```

# 数组维度

注意一维和二维数组之间的区别很重要：一维数组只有一个轴，因此没有明确的列或行方向。虽然这与 VBA 中的数组行为相似，但如果你来自像 MATLAB 这样的语言，可能需要适应一下，在那里一维数组总是有列或行方向。

即使`array1`由整数组成（除了最后一个元素是浮点数），NumPy 数组的同质性强制数组的数据类型为`float64`，这能够容纳所有元素。要了解数组的数据类型，请访问其`dtype`属性：

```
In [6]: array1.dtype
```

```
Out[6]: dtype('float64')
```

由于`dtype`返回的是`float64`而不是我们在上一章中遇到的`float`，你可能已经猜到 NumPy 使用了自己的数值数据类型，这些类型比 Python 的数据类型更细粒度。不过，这通常不是问题，因为大多数时候，Python 和 NumPy 之间不同数据类型的转换是自动发生的。如果你需要显式地将 NumPy 数据类型转换为 Python 的基本数据类型之一，只需使用相应的构造函数：

```
In [7]: float(array1[0])
```

```
Out[7]: 10.0
```

有关 NumPy 数据类型的完整列表，请参阅[NumPy 文档](https://numpy.org/devdocs/user/basics.types.html)。使用 NumPy 数组，你可以编写简单的代码来执行基于数组的计算，正如我们接下来将看到的。

## 向量化和广播

如果你将一个标量和一个 NumPy 数组相加，NumPy 将执行逐元素操作，这意味着你不必自己遍历元素。NumPy 社区将此称为*向量化*。它允许你编写简洁的代码，几乎代表了数学符号：

```
In [8]: array2 + 1
```

```
Out[8]: array([[2., 3., 4.],
               [5., 6., 7.]])
```

# 标量

*标量*指的是基本的 Python 数据类型，如浮点数或字符串。这是为了将它们与具有多个元素的数据结构（如列表和字典）或一维和二维 NumPy 数组区分开来。

同样的原理适用于你使用两个数组时：NumPy 执行逐元素操作：

```
In [9]: array2 * array2
```

```
Out[9]: array([[ 1.,  4.,  9.],
               [16., 25., 36.]])
```

如果你在算术运算中使用两个形状不同的数组，NumPy 会自动（如果可能）将较小的数组扩展到较大的数组上，以使它们的形状兼容。这被称为*广播*。



```
In [10]: array2 * array1
```

```
Out[10]: array([[  10.,  200., 3000.],
                [  40.,  500., 6000.]])
```

要执行矩阵乘法或点积，请使用 `@` 运算符：

```
In [11]: array2 @ array2.T  # array2.T 是 array2.transpose() 的快捷方式
```

```
Out[11]: array([[14., 32.],
                [32., 77.]])
```

不要被本节中介绍的术语（如标量、向量化或广播）吓到！如果你曾在 Excel 中使用过数组，这一切应该会感觉非常自然，如 图 4-2 所示。该截图来自 `array_calculations.xlsx`，你可以在配套代码库的 `xl` 目录中找到它。

![pyfe 0402](img/pyfe_0402.png)

###### 图 4-2\. Excel 中基于数组的计算

你现在知道数组执行逐元素的算术运算，但如何对数组中的每个元素应用函数呢？这就是通用函数的用途。

## 通用函数 (ufunc)

*通用函数* (ufunc) 作用于 NumPy 数组中的每个元素。例如，如果你对 NumPy 数组使用 Python 标准 `math` 模块中的平方根函数，你会得到一个错误：

```
In [12]: import math
```

```
In [13]: math.sqrt(array2)  # 这将引发错误
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-13-5c37e8f41094> in <module>
----> 1 math.sqrt(array2)  # 这将引发错误

TypeError: only size-1 arrays can be converted to Python scalars
```

当然，你可以编写一个嵌套循环来获取每个元素的平方根，然后从结果重新构建一个 NumPy 数组：

```
In [14]: np.array([[math.sqrt(i) for i in row] for row in array2])
```

```
Out[14]: array([[1\.        , 1.41421356, 1.73205081],
                [2\.        , 2.23606798, 2.44948974]])
```

在 NumPy 没有提供 ufunc 且数组足够小的情况下，这种方法是可行的。但是，如果 NumPy 有 ufunc，请使用它，因为在处理大数组时它会快得多——而且更易于输入和阅读：

```
In [15]: np.sqrt(array2)
```

```
Out[15]: array([[1\.        , 1.41421356, 1.73205081],
                [2\.        , 2.23606798, 2.44948974]])
```

NumPy 的一些 ufunc，如 `sum`，还可以作为数组方法使用：如果你想求每列的和，可以这样做：

```
In [16]: array2.sum(axis=0)  # 返回一个一维数组
```

```
Out[16]: array([5., 7., 9.])
```

参数 `axis=0` 指的是沿行的轴，而 `axis=1` 指的是沿列的轴，如 图 4-1 所示。省略 `axis` 参数则对整个数组求和：

```
In [17]: array2.sum()
```

```
Out[17]: 21.0
```

你将在本书中遇到更多 NumPy ufunc，因为它们可以与 pandas DataFrame 一起使用。

到目前为止，我们一直处理的是整个数组。下一节将向你展示如何操作数组的部分内容，并介绍一些有用的数组构造函数。

# 创建和操作数组

本节将从获取和设置数组的特定元素开始，然后介绍一些有用的数组构造函数，包括一个用于创建可用于蒙特卡洛模拟的伪随机数的构造函数。最后，我将解释数组的视图和副本之间的区别。

## 获取和设置数组元素

在上一章中，我向你展示了如何索引和切片列表以访问特定元素。当你处理像本章第一个示例中的 `matrix` 这样的嵌套列表时，你可以使用*链式索引*：`matrix[0][0]` 将获取第一行的第一个元素。然而，对于 NumPy 数组，你可以在一对方括号中为两个维度提供索引和切片参数：

```
numpy_array[row_selection, column_selection]
```

对于一维数组，这简化为 `numpy_array[selection]`。当你选择单个元素时，你将得到一个标量，否则，你将得到一个一维或二维数组。请记住，切片表示法使用起始索引（包含）和结束索引（不包含），中间用冒号分隔，如 `start:end`。通过省略起始和结束索引，你只剩下一个冒号，因此它代表二维数组中的所有行或所有列。我在 图 4-3 中可视化了几个示例，但你可能也想再看看 图 4-1，因为我在那里标注了索引和轴。请记住，通过切片二维数组的列或行，你最终得到的是一个一维数组，而不是一个二维的列或行向量！

![pyfe 0403](img/pyfe_0403.png)

###### 图 4-3\. 选择 NumPy 数组的元素

通过运行以下代码，尝试 图 4-3 中显示的示例：

```
In [18]: array1[2]  # 返回一个标量
```

```
Out[18]: 1000.0
```

```
In [19]: array2[0, 0]  # 返回一个标量
```

```
Out[19]: 1.0
```

```
In [20]: array2[:, 1:]  # 返回一个二维数组
```

```
Out[20]: array([[2., 3.],
                [5., 6.]])
```

```
In [21]: array2[:, 1]  # 返回一个一维数组
```

```
Out[21]: array([2., 5.])
```

```
In [22]: array2[1, :2] # 返回一个一维数组
```

```
Out[22]: array([4., 5.])
```

到目前为止，我都是手动构建示例数组，即通过在列表中提供数字。但 NumPy 也提供了一些有用的函数来构造数组。

## 有用的数组构造函数

NumPy 提供了几种构造数组的方法，这些方法对于创建 pandas DataFrame 也很有帮助，我们将在 第 5 章 中看到。一种轻松创建数组的方法是使用 `arange` 函数。这代表*数组范围*，类似于我们在上一章遇到的内置 `range`——不同之处在于 `arange` 返回一个 NumPy 数组。将其与 `reshape` 结合使用，可以快速生成具有所需维度的数组：

```
In [23]: np.arange(2 * 5).reshape(2, 5)  # 2 行，5 列
```

```
Out[23]: array([[0, 1, 2, 3, 4],
                [5, 6, 7, 8, 9]])
```

另一个常见的需求，例如在蒙特卡洛模拟中，是生成正态分布的伪随机数数组。NumPy 使这变得简单：

```
In [24]: np.random.randn(2, 3)  # 2 行，3 列
```

```
Out[24]: array([[-0.30047275, -1.19614685, -0.13652283],
                [ 1.05769357,  0.03347978, -1.2153504 ]])
```

其他值得探索的有用构造函数包括 `np.ones` 和 `np.zeros`，分别用于创建全为 1 和全为 0 的数组，以及 `np.eye` 用于创建单位矩阵。我们将在下一章中再次遇到其中一些构造函数，但现在，让我们来了解 NumPy 数组的视图和副本之间的区别。

## 视图 vs. 副本

当你对 NumPy 数组进行切片时，它们返回的是*视图*。这意味着你正在处理原始数组的一个子集，而无需复制数据。因此，在视图上设置值也会更改原始数组：

```
In [25]: array2
```

```
Out[25]: array([[1., 2., 3.],
                [4., 5., 6.]])
```

```
In [26]: subset = array2[:, :2]
         subset
```

```
Out[26]: array([[1., 2.],
                [4., 5.]])
```

```
In [27]: subset[0, 0] = 1000
```

```
In [28]: subset
```

```
Out[28]: array([[1000.,    2.],
                [   4.,    5.]])
```

```
In [29]: array2
```

```
Out[29]: array([[1000.,    2.,    3.],
                [   4.,    5.,    6.]])
```

如果这不是你想要的，你需要将 `In [26]` 修改如下：

```
subset = array2[:, :2].copy()
```

在副本上操作将保持原始数组不变。

# 结论



在本章中，我向你展示了如何使用 NumPy 数组，以及诸如向量化和广播等表达式背后的原理。抛开这些技术术语不谈，鉴于数组与数学符号非常接近，使用数组应该感觉相当直观。虽然 NumPy 是一个功能极其强大的库，但当你想用它进行数据分析时，有两个主要问题：

*   整个 NumPy 数组必须具有相同的数据类型。例如，这意味着当你的数组包含文本和数字的混合时，你无法执行本章中我们做过的任何算术运算。一旦涉及文本，数组的数据类型就会变成 `object`，这将不允许进行数学运算。

*   使用 NumPy 数组进行数据分析使得很难知道每一列或每一行指的是什么，因为你通常通过它们的位置来选择列，就像 `array2[:, 1]` 这样。

pandas 通过在 NumPy 数组之上提供更智能的数据结构解决了这些问题。它们是什么以及如何工作是下一章的主题。

# 第 5 章 使用 pandas 进行数据分析

本章将向你介绍 pandas，即 *Python 数据分析库*，或者——我喜欢这样称呼它——基于 Python 的、拥有超能力的电子表格。它功能如此强大，以至于我合作过的一些公司通过用 Jupyter notebooks 和 pandas 的组合来完全取代 Excel。然而，作为本书的读者，我假设你会保留 Excel，在这种情况下，pandas 将作为数据进出电子表格的接口。pandas 使得在 Excel 中特别痛苦的任务变得更容易、更快且更不易出错。其中一些任务包括从外部源获取大型数据集以及处理统计、时间序列和交互式图表。pandas 最重要的超能力是向量化和数据对齐。正如我们在上一章 NumPy 数组中已经看到的，向量化允许你编写简洁的、基于数组的代码，而数据对齐确保在处理多个数据集时不会出现数据不匹配的情况。

本章涵盖了整个数据分析流程：它从清理和准备数据开始，然后向你展示如何通过聚合、描述性统计和可视化来理解更大的数据集。在本章的最后，我们将看到如何使用 pandas 导入和导出数据。但首先——让我们从介绍 pandas 的主要数据结构 DataFrame 和 Series 开始吧！

# DataFrame 和 Series

DataFrame 和 Series 是 pandas 中的核心数据结构。在本节中，我将重点介绍 DataFrame 的主要组成部分：索引、列和数据来介绍它们。*DataFrame* 类似于一个二维的 NumPy 数组，但它带有列和行标签，并且每一列可以容纳不同的数据类型。通过从 DataFrame 中提取单列或单行，你会得到一个一维的 Series。同样，*Series* 类似于一个带标签的一维 NumPy 数组。当你查看 图 5-1 中 DataFrame 的结构时，不需要太多想象力就能看出 DataFrame 将成为你的基于 Python 的电子表格。

![pyfe 0501](img/pyfe_0501.png)

###### 图 5-1. 一个 pandas Series 和 DataFrame

为了向你展示从电子表格过渡到 DataFrame 有多么容易，请看 图 5-2 中的以下 Excel 表格，它显示了在线课程的参与者及其分数。你可以在配套代码库的 `xl` 文件夹中找到相应的文件 `course_participants.xlsx`。

![pyfe 0502](img/pyfe_0502.png)

###### 图 5-2. course_participants.xlsx

要在 Excel 中使用这个 Excel 表格，首先导入 pandas，然后使用其 `read_excel` 函数，该函数将返回一个 DataFrame：

```
In [1]: import pandas as pd
```

```
In [2]: pd.read_excel("xl/course_participants.xlsx")
```

```
Out[2]:    user_id   name  age  country  score continent
        0     1001   Mark   55    Italy    4.5    Europe
        1     1000   John   33      USA    6.7   America
        2     1002    Tim   41      USA    3.9   America
        3     1003  Jenny   12  Germany    9.0    Europe
```

# 使用 Python 3.9 的 read_excel 函数

如果你使用 Python 3.9 或更高版本运行 `pd.read_excel`，请确保至少使用 pandas 1.2，否则在读取 `xlsx` 文件时会出错。

如果你在 Jupyter notebook 中运行此代码，DataFrame 将被格式化为漂亮的 HTML 表格，这使其看起来更接近 Excel 中的表格。我将在 第 7 章 中专门介绍使用 pandas 读写 Excel 文件，所以这只是一个介绍性的例子，向你展示电子表格和 DataFrame 确实非常相似。现在让我们不从 Excel 文件读取，而是从头开始重新创建这个 DataFrame：创建 DataFrame 的一种方法是提供嵌套列表形式的数据，以及 `columns` 和 `index` 的值：

```
In [3]: data=[["Mark", 55, "Italy", 4.5, "Europe"],
              ["John", 33, "USA", 6.7, "America"],
              ["Tim", 41, "USA", 3.9, "America"],
              ["Jenny", 12, "Germany", 9.0, "Europe"]]
        df = pd.DataFrame(data=data,
                          columns=["name", "age", "country",
                                   "score", "continent"],
                          index=[1001, 1000, 1002, 1003])
        df
```

```
Out[3]:        name  age  country  score continent
        1001   Mark   55    Italy    4.5    Europe
        1000   John   33      USA    6.7   America
        1002    Tim   41      USA    3.9   America
        1003  Jenny   12  Germany    9.0    Europe
```

通过调用 `info` 方法，你将获得一些基本信息，最重要的是数据点的数量和每列的数据类型：

```
In [4]: df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
Int64Index: 4 entries, 1001 to 1003
Data columns (total 5 columns):
 #   Column     Non-Null Count  Dtype
---  ------     --------------  -----
 0   name       4 non-null      object
 1   age        4 non-null      int64
 2   country    4 non-null      object
 3   score      4 non-null      float64
 4   continent  4 non-null      object
dtypes: float64(1), int64(1), object(3)
memory usage: 192.0+ bytes
```

如果你只对列的数据类型感兴趣，可以改为运行 `df.dtypes`。包含字符串或混合数据类型的列的数据类型将是 `object`。^(1) 现在让我们仔细看看 DataFrame 的索引和列。

## 索引

DataFrame 的行标签称为 *索引*。如果你没有有意义的索引，在构建 DataFrame 时可以省略它。pandas 将自动创建一个从零开始的整数索引。我们在从 Excel 文件读取 DataFrame 的第一个例子中就看到了这一点。索引将允许 pandas 更快地查找数据，并且对于许多常见操作（例如组合两个 DataFrame）至关重要。你可以这样访问索引对象：

```
In [5]: df.index
```

```
Out[5]: Int64Index([1001, 1000, 1002, 1003], dtype='int64')
```

如果合适，给索引一个名称。让我们遵循 Excel 中的表格，给它命名为 `user_id`：

```
In [6]: df.index.name = "user_id"
        df
```

```
Out[6]:           name  age  country  score continent
        user_id
        1001      Mark   55    Italy    4.5    Europe
        1000      John   33      USA    6.7   America
        1002       Tim   41      USA    3.9   America
        1003     Jenny   12  Germany    9.0    Europe
```




与数据库的主键不同，DataFrame 的索引可以包含重复值，但这种情况下查找值可能会变慢。要将索引转换为常规列，请使用 `reset_index`；要设置新索引，请使用 `set_index`。如果你不想在设置新索引时丢失现有索引，请确保先重置它：

```
In [7]: # "reset_index" 将索引转换为一列，并用默认索引替换原索引。
        # 这对应于我们最初从 Excel 加载的 DataFrame。
        df.reset_index()
```

```
Out[7]:    user_id   name  age  country  score continent
        0     1001   Mark   55    Italy    4.5    Europe
        1     1000   John   33      USA    6.7   America
        2     1002    Tim   41      USA    3.9   America
        3     1003  Jenny   12  Germany    9.0    Europe
```

```
In [8]: # "reset_index" 将 "user_id" 转换为常规列，
        # "set_index" 将 "name" 列转换为索引
        df.reset_index().set_index("name")
```

```
Out[8]:        user_id  age  country  score continent
        name
        Mark      1001   55    Italy    4.5    Europe
        John      1000   33      USA    6.7   America
        Tim       1002   41      USA    3.9   America
        Jenny     1003   12  Germany    9.0    Europe
```

通过执行 `df.reset_index().set_index("name")`，你使用了*方法链*：由于 `reset_index()` 返回一个 DataFrame，你可以直接调用另一个 DataFrame 方法，而无需先写出中间结果。

# DataFrame 方法返回副本

每当以 `df.method_name()` 的形式调用 DataFrame 的方法时，你都会得到一个应用了该方法的 DataFrame 副本，而原始 DataFrame 保持不变。我们刚才调用 `df.reset_index()` 就是这样做的。如果你想更改原始 DataFrame，你需要将返回值赋回原始变量，像这样：`df = df.reset_index()`。由于我们没有这样做，这意味着我们的变量 `df` 仍然保存着其原始数据。接下来的示例也会调用 DataFrame 方法，即不会更改原始 DataFrame。

要更改索引，请使用 `reindex` 方法：

```
In [9]: df.reindex([999, 1000, 1001, 1004])
```

```
Out[9]:          name   age country  score continent
        user_id
        999       NaN   NaN     NaN    NaN       NaN
        1000     John  33.0     USA    6.7   America
        1001     Mark  55.0   Italy    4.5    Europe
        1004      NaN   NaN     NaN    NaN       NaN
```

这是数据对齐的一个初步示例：`reindex` 将保留所有与新索引匹配的行，并在没有信息的地方引入包含缺失值（`NaN`）的行。你省略的索引元素将被丢弃。我将在本章稍后正式介绍 `NaN`。最后，要对索引进行排序，请使用 `sort_index` 方法：

```
In [10]: df.sort_index()
```

```
Out[10]:           name  age  country  score continent
         user_id
         1000      John   33      USA    6.7   America
         1001      Mark   55    Italy    4.5    Europe
         1002       Tim   41      USA    3.9   America
         1003     Jenny   12  Germany    9.0    Europe
```

相反，如果你想按一列或多列对行进行排序，请使用 `sort_values`：

```
In [11]: df.sort_values(["continent", "age"])
```

```
Out[11]:           name  age  country  score continent
         user_id
         1000      John   33      USA    6.7   America
         1002       Tim   41      USA    3.9   America
         1003     Jenny   12  Germany    9.0    Europe
         1001      Mark   55    Italy    4.5    Europe
```

该示例展示了如何先按 `continent` 排序，然后按 `age` 排序。如果你想只按一列排序，也可以将列名作为字符串提供：`df.sort_values("continent")`。

以上涵盖了索引工作原理的基础知识。现在让我们将注意力转向其水平对应部分——DataFrame 的列！

## 列

要获取 DataFrame 列的信息，请运行以下代码：

```
In [12]: df.columns
```

```
Out[12]: Index(['name', 'age', 'country', 'score', 'continent'], dtype='object')
```

如果在构建 DataFrame 时未提供任何列名，pandas 将从零开始用整数为列编号。然而，对于列来说，这几乎从来都不是一个好主意，因为列代表变量，因此很容易命名。你可以像之前处理索引一样为列标题分配名称：

```
In [13]: df.columns.name = "properties"
         df
```

```
Out[13]: properties   name  age  country  score continent
         user_id
         1001         Mark   55    Italy    4.5    Europe
         1000         John   33      USA    6.7   America
         1002          Tim   41      USA    3.9   America
         1003        Jenny   12  Germany    9.0    Europe
```

如果你不喜欢列名，请重命名它们：

```
In [14]: df.rename(columns={"name": "First Name", "age": "Age"})
```

```
Out[14]: properties First Name  Age  country  score continent
         user_id
         1001             Mark   55    Italy    4.5    Europe
         1000             John   33      USA    6.7   America
         1002              Tim   41      USA    3.9   America
         1003            Jenny   12  Germany    9.0    Europe
```

如果你想删除列，请使用以下语法（该示例展示了如何同时删除列和索引）：

```
In [15]: df.drop(columns=["name", "country"],
                 index=[1000, 1003])
```

```
Out[15]: properties  age  score continent
         user_id
         1001         55    4.5    Europe
         1002         41    3.9   America
```

DataFrame 的列和索引都由 `Index` 对象表示，因此你可以通过转置 DataFrame 将列变为行，反之亦然：

```
In [16]: df.T  # df.transpose() 的快捷方式
```

```
Out[16]: user_id       1001     1000     1002     1003
         properties
         name          Mark     John      Tim    Jenny
         age             55       33       41       12
         country      Italy      USA      USA  Germany
         score          4.5      6.7      3.9        9
         continent   Europe  America  America   Europe
```

这里值得记住的是，我们的 DataFrame `df` 仍然没有改变，因为我们从未将方法调用返回的 DataFrame 重新赋值回原始的 `df` 变量。如果你想重新排列 DataFrame 的列，可以使用我们用于索引的 `reindex` 方法，但按所需顺序选择列通常更直观：

```
In [17]: df.loc[:, ["continent", "country", "name", "age", "score"]]
```

```
Out[17]: properties continent  country   name  age  score
         user_id
         1001          Europe    Italy   Mark   55    4.5
         1000         America      USA   John   33    6.7
         1002         America      USA    Tim   41    3.9
         1003          Europe  Germany  Jenny   12    9.0
```

最后一个示例需要相当多的解释：关于 `loc` 以及数据选择如何工作的所有内容是下一节的主题。

# 数据操作

现实世界的数据很少被直接呈现，因此在使用之前，你需要清理它并将其整理成易于处理的形式。本节我们将首先探讨如何从 DataFrame 中选择数据、如何更改数据以及如何处理缺失和重复的数据。然后，我们将对 DataFrame 进行一些计算，并了解如何处理文本数据。最后，我们将弄清楚 pandas 何时返回视图与数据的副本。本节中的许多概念与我们已经看到的 NumPy 数组相关。

## 选择数据




让我们先从通过标签和位置访问数据开始，然后再探讨其他方法，包括布尔索引和使用多级索引选择数据。

### 按标签选择

访问 DataFrame 数据最常见的方式是通过其标签。使用属性`loc`（代表*位置*）来指定要检索的行和列：

```
df.loc[row_selection, column_selection]
]
```

`loc`支持切片表示法，因此可以使用冒号来分别选择所有行或列。此外，你还可以提供包含标签的列表，以及单个列名或行名。请查看表 5-1，了解如何从示例 DataFrame `df`中选择不同部分的几个示例。

表 5-1. 按标签选择数据

| 选择方式 | 返回数据类型 | 示例 |
| --- | --- | --- |
| 单个值 | 标量 | `df.loc[1000, "country"]` |
| 单列（1 维） | Series | `df.loc[:, "country"]` |
| 单列（2 维） | DataFrame | `df.loc[:, ["country"]]` |
| 多列 | DataFrame | `df.loc[:, ["country", "age"]]` |
| 列范围 | DataFrame | `df.loc[:, "name":"country"]` |
| 单行（1 维） | Series | `df.loc[1000, :]` |
| 单行（2 维） | DataFrame | `df.loc[[1000], :]` |
| 多行 | DataFrame | `df.loc[[1003, 1000], :]` |
| 行范围 | DataFrame | `df.loc[1000:1002, :]` |

# 标签切片是闭区间

使用标签的切片表示法与 Python 和 pandas 中其他所有操作的工作方式不一致：它们*包含*上界。

运用我们在表 5-1 中学到的知识，让我们使用`loc`来选择标量、Series 和 DataFrame：

```
In [18]: # 对行和列选择都使用标量会返回一个标量
         df.loc[1001, "name"]
```

```
Out[18]: 'Mark'
```

```
In [19]: # 在行或列选择中使用标量会返回一个 Series
         df.loc[[1001, 1002], "age"]
```

```
Out[19]: user_id
         1001    55
         1002    41
         Name: age, dtype: int64
```

```
In [20]: # 选择多行和多列会返回一个 DataFrame
         df.loc[:1002, ["name", "country"]]
```

```
Out[20]: properties  name country
         user_id
         1001        Mark   Italy
         1000        John     USA
         1002         Tim     USA
```

理解包含一列或多列的 DataFrame 与 Series 之间的区别很重要：即使只有一列，DataFrame 也是二维的，而 Series 是一维的。DataFrame 和 Series 都有索引，但只有 DataFrame 有列标题。当你选择一列作为 Series 时，列标题就变成了 Series 的名称。许多函数或方法可以同时作用于 Series 和 DataFrame，但当你执行算术计算时，行为会有所不同：对于 DataFrame，pandas 会根据列标题对齐数据——本章稍后会详细介绍这一点。

# 列选择的快捷方式

由于选择列是非常常见的操作，pandas 提供了一种快捷方式。与其写：

```
df.loc[:, column_selection]
```

你可以写：

```
df[column_selection]
```

例如，`df["country"]`从我们的示例 DataFrame 中返回一个 Series，而`df[["name", "country"]]`返回一个包含两列的 DataFrame。

### 按位置选择

按位置选择 DataFrame 的子集对应于我们在本章开头使用 NumPy 数组所做的操作。然而，对于 DataFrame，你必须使用`iloc`属性，它代表*整数位置*：

```
df.iloc[row_selection, column_selection]
```

使用切片时，你处理的是标准的半开区间。表 5-2 给出了与我们之前在表 5-1 中看到的相同情况。

表 5-2. 按位置选择数据

| 选择方式 | 返回数据类型 | 示例 |
| --- | --- | --- |
| 单个值 | 标量 | `df.iloc[1, 2]` |
| 单列（1 维） | Series | `df.iloc[:, 2]` |
| 单列（2 维） | DataFrame | `df.iloc[:, [2]]` |
| 多列 | DataFrame | `df.iloc[:, [2, 1]]` |
| 列范围 | DataFrame | `df.iloc[:, :3]` |
| 单行（1 维） | Series | `df.iloc[1, :]` |
| 单行（2 维） | DataFrame | `df.iloc[[1], :]` |
| 多行 | DataFrame | `df.iloc[[3, 1], :]` |
| 行范围 | DataFrame | `df.iloc[1:3, :]` |

以下是使用`iloc`的方法——同样使用我们之前在`loc`中使用的相同示例：

```
In [21]: df.iloc[0, 0]  # 返回一个标量
```

```
Out[21]: 'Mark'
```

```
In [22]: df.iloc[[0, 2], 1]  # 返回一个 Series
```

```
Out[22]: user_id
         1001    55
         1002    41
         Name: age, dtype: int64
```

```
In [23]: df.iloc[:3, [0, 2]]  # 返回一个 DataFrame
```

```
Out[23]: properties  name country
         user_id
         1001        Mark   Italy
         1000        John     USA
         1002         Tim     USA
```

通过标签或位置选择数据并不是访问 DataFrame 子集的唯一方式。另一种重要的方式是使用布尔索引，让我们看看它是如何工作的！

### 按布尔索引选择

布尔索引指的是借助一个数据仅由`True`或`False`组成的 Series 或 DataFrame 来选择 DataFrame 的子集。布尔 Series 用于选择 DataFrame 的特定列和行，而布尔 DataFrame 用于选择整个 DataFrame 中的特定值。最常见的是，你将使用布尔索引来过滤 DataFrame 的行。可以将其视为 Excel 中的自动筛选功能。例如，以下是如何过滤你的 DataFrame，使其仅显示居住在美国且年龄超过 40 岁的人：

```
In [24]: tf = (df["age"] > 40) & (df["country"] == "USA")
         tf  # 这是一个只包含 true/false 的 Series
```

```
Out[24]: user_id
         1001    False
         1000    False
         1002     True
         1003    False
         dtype: bool
```

```
In [25]: df.loc[tf, :]
```

```
Out[25]: properties name  age country  score continent
         user_id
         1002        Tim   41     USA    3.9   America
```

这里有两点需要解释。首先，由于技术限制，你不能将 Python 的布尔运算符（来自第 3 章）与 DataFrame 一起使用。相反，你需要使用表 5-3 中所示的符号。

表 5-3. 布尔运算符

| 基本 Python 数据类型 | DataFrame 和 Series |
| --- | --- |
| `and` | `&` |
| `or` | `&#124;` |
| `not` | `~` |

其次，如果你有多个条件，请确保将每个布尔表达式都放在括号中，这样运算符优先级就不会妨碍你：例如，`&`的运算符优先级高于`==`。因此，如果没有括号，示例中的表达式将被解释为：

```
df["age"] > (40 & df["country"]) == "USA"
```

如果你想过滤索引，可以将其引用为`df.index`：

```
In [26]: df.loc[df.index > 1001, :]
```

```
Out[26]: properties   name  age  country  score continent
         user_id
         1002          Tim   41      USA    3.9   America
         1003        Jenny   12  Germany    9.0    Europe
```

对于你在基本 Python 数据结构（如列表）中使用`in`运算符的地方，在 Series 中使用`isin`。以下是如何过滤你的 DataFrame 以显示来自意大利和德国的参与者：

```
In [27]: df.loc[df["country"].isin(["Italy", "Germany"]), :]
```

```
Out[27]: properties   name  age  country  score continent
         user_id
         1001         Mark   55    Italy    4.5    Europe
         1003        Jenny   12  Germany    9.0    Europe
```

虽然你使用`loc`来提供布尔 Series，但 DataFrame 提供了一种不使用`loc`的特殊语法，用于根据完整的布尔 DataFrame 选择值：

```
df[boolean_df]
```



如果你的 DataFrame 只包含数字，这尤其有用。提供一个布尔型 DataFrame，会在布尔型 DataFrame 为`False`的位置返回`NaN`。关于`NaN`的更详细讨论稍后会进行。让我们先创建一个名为`rainfall`的新示例 DataFrame，它只包含数字：

```
In [28]: # 这可能是以毫米为单位的年降雨量
         rainfall = pd.DataFrame(data={"City 1": [300.1, 100.2],
                                       "City 2": [400.3, 300.4],
                                       "City 3": [1000.5, 1100.6]})
         rainfall
```

```
Out[28]:    City 1  City 2  City 3
         0   300.1   400.3  1000.5
         1   100.2   300.4  1100.6
```

```
In [29]: rainfall < 400
```

```
Out[29]:    City 1  City 2  City 3
         0    True   False   False
         1    True    True   False
```

```
In [30]: rainfall[rainfall < 400]
```

```
Out[30]:    City 1  City 2  City 3
         0   300.1     NaN     NaN
         1   100.2   300.4     NaN
```

请注意，在这个例子中，我使用了一个字典来构建新的 DataFrame——如果数据已经以这种形式存在，这通常很方便。像我们刚才那样使用布尔值，最常用于过滤特定值，例如异常值。

为了结束数据选择部分，我将介绍一种特殊类型的索引：MultiIndex。

### 使用 MultiIndex 进行选择

*MultiIndex*是一种具有多个级别的索引。它允许你对数据进行分层分组，并轻松访问子集。例如，如果你将示例 DataFrame `df`的索引设置为`continent`和`country`的组合，你可以轻松选择某个大洲的所有行：

```
In [31]: # MultiIndex 需要排序
         df_multi = df.reset_index().set_index(["continent", "country"])
         df_multi = df_multi.sort_index()
         df_multi
```

```
Out[31]: properties         user_id   name  age  score
         continent country
         America   USA         1000   John   33    6.7
                   USA         1002    Tim   41    3.9
         Europe    Germany     1003  Jenny   12    9.0
                   Italy       1001   Mark   55    4.5
```

```
In [32]: df_multi.loc["Europe", :]
```

```
Out[32]: properties  user_id   name  age  score
         country
         Germany        1003  Jenny   12    9.0
         Italy          1001   Mark   55    4.5
```

请注意，pandas 通过不为每一行重复最左边的索引级别（大洲）来美化 MultiIndex 的输出。相反，它只在大洲发生变化时才打印大洲。通过提供元组来选择多个索引级别：

```
In [33]: df_multi.loc[("Europe", "Italy"), :]
```

```
Out[33]: properties         user_id  name  age  score
         continent country
         Europe    Italy       1001  Mark   55    4.5
```

如果你想选择性地重置`MultiIndex`的一部分，请将级别作为参数提供。零是左边的第一列：

```
In [34]: df_multi.reset_index(level=0)
```

```
Out[34]: properties continent  user_id   name  age  score
         country
         USA          America     1000   John   33    6.7
         USA          America     1002    Tim   41    3.9
         Germany       Europe     1003  Jenny   12    9.0
         Italy         Europe     1001   Mark   55    4.5
```

虽然我们不会在本书中手动创建`MultiIndex`，但某些操作（如`groupby`）会导致 pandas 返回一个带有`MultiIndex`的 DataFrame，因此了解它是什么是有好处的。我们将在本章后面遇到`groupby`。

既然你知道了各种*选择*数据的方法，是时候学习如何*更改*数据了。

## 设置数据

更改 DataFrame 数据最简单的方法是使用`loc`或`iloc`属性为特定元素赋值。这是本节的起点，然后我们将转向操作现有 DataFrame 的其他方式：替换值和添加新列。

### 按标签或位置设置数据

正如本章前面指出的，当你调用 DataFrame 方法（如`df.reset_index()`）时，该方法总是应用于副本，原始 DataFrame 保持不变。但是，通过`loc`和`iloc`属性赋值会更改原始 DataFrame。由于我想保持我们的 DataFrame `df`不变，我在这里使用一个名为`df2`的副本。如果你想更改单个值，请执行以下操作：

```
In [35]: # 首先复制 DataFrame 以保持原始数据不变
         df2 = df.copy()
```

```
In [36]: df2.loc[1000, "name"] = "JOHN"
         df2
```

```
Out[36]: properties   name  age  country  score continent
         user_id
         1001         Mark   55    Italy    4.5    Europe
         1000         JOHN   33      USA    6.7   America
         1002          Tim   41      USA    3.9   America
         1003        Jenny   12  Germany    9.0    Europe
```

你也可以同时更改多个值。更改 ID 为 1000 和 1001 的用户分数的一种方法是使用列表：

```
In [37]: df2.loc[[1000, 1001], "score"] = [3, 4]
         df2
```

```
Out[37]: properties   name  age  country  score continent
         user_id
         1001         Mark   55    Italy    4.0    Europe
         1000         JOHN   33      USA    3.0   America
         1002          Tim   41      USA    3.9   America
         1003        Jenny   12  Germany    9.0    Europe
```

通过`iloc`按位置更改数据的方式相同。现在让我们继续看看如何使用布尔索引更改数据。

### 通过布尔索引设置数据

我们用来过滤行的布尔索引也可以用来为 DataFrame 赋值。假设你需要匿名化所有年龄小于 20 岁或来自美国的人的姓名：

```
In [38]: tf = (df2["age"] < 20) | (df2["country"] == "USA")
         df2.loc[tf, "name"] = "xxx"
         df2
```

```
Out[38]: properties  name  age  country  score continent
         user_id
         1001        Mark   55    Italy    4.0    Europe
         1000         xxx   33      USA    3.0   America
         1002         xxx   41      USA    3.9   America
         1003         xxx   12  Germany    9.0    Europe
```

有时，你有一个数据集，需要在全局范围内替换某些值，即不特定于某些列。在这种情况下，再次使用特殊语法，并提供带有布尔值的整个 DataFrame，如下所示（此示例再次使用`rainfall` DataFrame）：

```
In [39]: # 首先复制 DataFrame 以保持原始数据不变
         rainfall2 = rainfall.copy()
         rainfall2
```

```
Out[39]:    City 1  City 2  City 3
         0   300.1   400.3  1000.5
         1   100.2   300.4  1100.6
```

```
In [40]: # 将低于 400 的值设置为 0
         rainfall2[rainfall2 < 400] = 0
         rainfall2
```

```
Out[40]:    City 1  City 2  City 3
         0     0.0   400.3  1000.5
         1     0.0     0.0  1100.6
```

如果你只想用另一个值替换某个值，有更简单的方法，我接下来会展示给你。

### 通过替换值设置数据

如果你想在整个 DataFrame 或选定的列中替换某个值，请使用`replace`方法：

```
In [41]: df2.replace("USA", "U.S.")
```

```
Out[41]: properties  name  age  country  score continent
         user_id
         1001        Mark   55    Italy    4.0    Europe
         1000         xxx   33     U.S.    3.0   America
         1002         xxx   41     U.S.    3.9   America
         1003         xxx   12  Germany    9.0    Europe
```

相反，如果你只想对`country`列进行操作，可以使用以下语法：

```
df2.replace({"country": {"USA": "U.S."}})
```



在这种情况下，由于`USA`仅出现在`country`列中，其结果与上一个示例相同。为了结束本节，让我们看看如何向 DataFrame 添加额外的列。

### 通过添加新列设置数据

要向 DataFrame 添加新列，只需为新列名赋值即可。这适用于标量值或例如列表：

```
In [42]: df2.loc[:, "discount"] = 0
         df2.loc[:, "price"] = [49.9, 49.9, 99.9, 99.9]
         df2
```

```
Out[42]: properties  name  age  country  score continent  discount  price
         user_id
         1001        Mark   55    Italy    4.0    Europe         0   49.9
         1000         xxx   33      USA    3.0   America         0   49.9
         1002         xxx   41      USA    3.9   America         0   99.9
         1003         xxx   12  Germany    9.0    Europe         0   99.9
```

添加新列通常涉及向量化计算：

```
In [43]: df2 = df.copy()  # 让我们从一个全新的副本开始
         df2.loc[:, "birth year"] = 2021 - df2["age"]
         df2
```

```
Out[43]: properties   name  age  country  score continent  birth year
         user_id
         1001         Mark   55    Italy    4.5    Europe        1966
         1000         John   33      USA    6.7   America        1988
         1002          Tim   41      USA    3.9   America        1980
         1003        Jenny   12  Germany    9.0    Europe        2009
```

我稍后会向你展示更多关于使用 DataFrame 进行计算的内容，但在我们开始之前：你还记得我已经使用过几次`NaN`了吗？下一节终于将为你提供更多关于缺失数据主题的背景信息。

## 缺失数据

缺失数据可能是一个问题，因为它有可能使你的数据分析结果产生偏差，从而降低你结论的稳健性。尽管如此，数据集中存在需要处理的空缺是非常常见的。在 Excel 中，你通常需要处理空单元格或`#N/A`错误，但 pandas 使用 NumPy 的`np.nan`来表示缺失数据，显示为`NaN`。`NaN`是*非数字*的浮点数标准。对于时间戳，使用`pd.NaT`代替；对于文本，pandas 使用`None`。使用`None`或`np.nan`，你可以引入缺失值：

```
In [44]: df2 = df.copy() # 让我们从一个全新的副本开始
         df2.loc[1000, "score"] = None
         df2.loc[1003, :] = None
         df2
```

```
Out[44]: properties  name   age country  score continent
         user_id
         1001        Mark  55.0   Italy    4.5    Europe
         1000        John  33.0     USA    NaN   America
         1002         Tim  41.0     USA    3.9   America
         1003        None   NaN    None    NaN      None
```

要清理 DataFrame，你通常希望移除包含缺失数据的行。这很简单：

```
In [45]: df2.dropna()
```

```
Out[45]: properties  name   age country  score continent
         user_id
         1001        Mark  55.0   Italy    4.5    Europe
         1002         Tim  41.0     USA    3.9   America
```

但是，如果你只想移除*所有*值都缺失的行，请使用`how`参数：

```
In [46]: df2.dropna(how="all")
```

```
Out[46]: properties  name   age country  score continent
         user_id
         1001        Mark  55.0   Italy    4.5    Europe
         1000        John  33.0     USA    NaN   America
         1002         Tim  41.0     USA    3.9   America
```

要获取一个布尔型 DataFrame 或 Series，取决于是否存在`NaN`，请使用`isna`：

```
In [47]: df2.isna()
```

```
Out[47]: properties   name    age  country  score  continent
         user_id
         1001        False  False    False  False      False
         1000        False  False    False   True      False
         1002        False  False    False  False      False
         1003         True   True     True   True       True
```

要填充缺失值，请使用`fillna`。例如，用 score 列的平均值替换`NaN`（我很快会介绍像`mean`这样的描述性统计量）：

```
In [48]: df2.fillna({"score": df2["score"].mean()})
```

```
Out[48]: properties  name   age country  score continent
         user_id
         1001        Mark  55.0   Italy    4.5    Europe
         1000        John  33.0     USA    4.2   America
         1002         Tim  41.0     USA    3.9   America
         1003        None   NaN    None    4.2      None
```

缺失数据并不是唯一需要我们清理数据集的情况。重复数据也是如此，所以让我们看看我们有哪些选择！

## 重复数据

与缺失数据一样，重复数据会降低你分析的可靠性。要移除重复行，请使用`drop_duplicates`方法。你可以选择性地提供列的子集作为参数：

```
In [49]: df.drop_duplicates(["country", "continent"])
```

```
Out[49]: properties   name  age  country  score continent
         user_id
         1001         Mark   55    Italy    4.5    Europe
         1000         John   33      USA    6.7   America
         1003        Jenny   12  Germany    9.0    Europe
```

默认情况下，这将保留第一次出现的行。要找出某一列是否包含重复项或获取其唯一值，请使用以下两个命令（如果你想在索引上运行此操作，请使用`df.index`代替`df["country"]`）：

```
In [50]: df["country"].is_unique
```

```
Out[50]: False
```

```
In [51]: df["country"].unique()
```

```
Out[51]: array(['Italy', 'USA', 'Germany'], dtype=object)
```

最后，要了解哪些行是重复的，请使用`duplicated`方法，它返回一个布尔型 Series：默认情况下，它使用参数`keep="first"`，保留第一次出现的行，并仅将重复项标记为`True`。通过设置参数`keep=False`，它将为所有行返回`True`，包括其第一次出现的行，从而轻松获取包含所有重复行的 DataFrame。在下面的示例中，我们查看`country`列中的重复项，但实际上，你通常查看索引或整行。在这种情况下，你必须使用`df.index.duplicated()`或`df.duplicated()`代替：

```
In [52]: # 默认情况下，它仅将重复项标记为 True，即
         # 不包括第一次出现的行
         df["country"].duplicated()
```

```
Out[52]: user_id
         1001    False
         1000    False
         1002     True
         1003    False
         Name: country, dtype: bool
```

```
In [53]: # 要获取所有"country"重复的行，请使用
         # keep=False
         df.loc[df["country"].duplicated(keep=False), :]
```

```
Out[53]: properties  name  age country  score continent
         user_id
         1000        John   33     USA    6.7   America
         1002         Tim   41     USA    3.9   America
```

一旦你通过移除缺失和重复数据清理了 DataFrame，你可能想要执行一些算术运算——下一节将向你介绍这是如何工作的。

## 算术运算

与 NumPy 数组一样，DataFrame 和 Series 利用了向量化。例如，要向整个 DataFrame 添加一个数字，只需这样做：

```
In [54]: rainfall
```

```
Out[54]:    City 1  City 2  City 3
         0   300.1   400.3  1000.5
         1   100.2   300.4  1100.6
```

```
In [55]: rainfall + 100
```

```
Out[55]:    City 1  City 2  City 3
         0   400.1   500.3  1100.5
         1   200.2   400.4  1200.6
```

然而，pandas 真正的强大之处在于其自动*数据对齐*机制：当你对多个 DataFrame 使用算术运算符时，pandas 会自动根据它们的列和行索引进行对齐。让我们创建第二个具有一些相同行和列标签的 DataFrame。然后我们构建求和：




# 合并数据框

```
In [56]: more_rainfall = pd.DataFrame(data=[[100, 200], [300, 400]],
                                      index=[1, 2],
                                      columns=["City 1", "City 4"])
         more_rainfall
```

```
Out[56]:    City 1  City 4
         1     100     200
         2     300     400
```

```
In [57]: rainfall + more_rainfall
```

```
Out[57]:    City 1  City 2  City 3  City 4
         0     NaN     NaN     NaN     NaN
         1   200.2     NaN     NaN     NaN
         2     NaN     NaN     NaN     NaN
```

结果数据框的索引和列是两个数据框索引和列的并集：在两个数据框中都有值的字段显示求和结果，而数据框的其余部分则显示 `NaN`。如果你来自 Excel，这可能是你需要适应的地方，因为在 Excel 中，空单元格在算术运算中会自动转换为零。要获得与 Excel 相同的行为，请使用 `add` 方法并指定 `fill_value` 参数，将 `NaN` 值替换为零：

```
In [58]: rainfall.add(more_rainfall, fill_value=0)
```

```
Out[58]:    City 1  City 2  City 3  City 4
         0   300.1   400.3  1000.5     NaN
         1   200.2   300.4  1100.6   200.0
         2   300.0     NaN     NaN   400.0
```

其他算术运算符的工作方式类似，如 表 5-4 所示。

表 5-4. 算术运算符

| 运算符 | 方法 |
| --- | --- |
| `*` | `mul` |
| `+` | `add` |
| `-` | `sub` |
| `/` | `div` |
| `**` | `pow` |

当计算中涉及数据框和序列时，默认情况下，序列会沿着索引进行广播：

```
In [59]: # 从一行中提取的序列
         rainfall.loc[1, :]
```

```
Out[59]: City 1     100.2
         City 2     300.4
         City 3    1100.6
         Name: 1, dtype: float64
```

```
In [60]: rainfall + rainfall.loc[1, :]
```

```
Out[60]:    City 1  City 2  City 3
         0   400.3   700.7  2101.1
         1   200.4   600.8  2201.2
```

因此，要按列添加序列，你需要使用 `add` 方法并显式指定 `axis` 参数：

```
In [61]: # 从一列中提取的序列
         rainfall.loc[:, "City 2"]
```

```
Out[61]: 0    400.3
         1    300.4
         Name: City 2, dtype: float64
```

```
In [62]: rainfall.add(rainfall.loc[:, "City 2"], axis=0)
```

```
Out[62]:    City 1  City 2  City 3
         0   700.4   800.6  1400.8
         1   400.6   600.8  1401.0
```

虽然本节讨论的是包含数字的数据框及其在算术运算中的行为，但下一节将展示在处理数据框中的文本时你有哪些选择。

## 处理文本列

正如我们在本章开头所看到的，包含文本或混合数据类型的列的数据类型为 `object`。要对包含文本字符串的列执行操作，请使用 `str` 属性，它允许你访问 Python 的字符串方法。我们已经在 第 3 章 中介绍过一些字符串方法，但查看 [Python 文档](https://docs.python.org/3.8/library/stdtypes.html#string-methods) 中可用的方法也无妨。例如，要删除前导和尾随空格，请使用 `strip` 方法；要将所有首字母大写，请使用 `capitalize` 方法。将这些方法链接起来，可以清理那些通常是手动数据输入结果的混乱文本列：

```
In [63]: # 让我们创建一个新的数据框
         users = pd.DataFrame(data=[" mArk ", "JOHN  ", "Tim", " jenny"],
                              columns=["name"])
         users
```

```
Out[63]:      name
         0   mArk
         1  JOHN
         2     Tim
         3   jenny
```

```
In [64]: users_cleaned = users.loc[:, "name"].str.strip().str.capitalize()
         users_cleaned
```

```
Out[64]: 0     Mark
         1     John
         2      Tim
         3    Jenny
         Name: name, dtype: object
```

或者，查找所有以 "J" 开头的名字：

```
In [65]: users_cleaned.str.startswith("J")
```

```
Out[65]: 0    False
         1     True
         2    False
         3     True
         Name: name, dtype: bool
```

字符串方法易于使用，但有时你可能需要以非内置的方式操作数据框。在这种情况下，创建你自己的函数并将其应用于你的数据框，如下一节所示。

## 应用函数

数据框提供了 `applymap` 方法，该方法将函数应用于每个单独的元素，这在没有可用的 NumPy 通用函数时非常有用。例如，没有用于字符串格式化的通用函数，因此我们可以像这样格式化数据框的每个元素：

```
In [66]: rainfall
```

```
Out[66]:    City 1  City 2  City 3
         0   300.1   400.3  1000.5
         1   100.2   300.4  1100.6
```

```
In [67]: def format_string(x):
             return f"{x:,.2f}"
```

```
In [68]: # 注意我们传递的是函数本身，而不是调用它，
         # 即 format_string 而不是 format_string()！
         rainfall.applymap(format_string)
```

```
Out[68]:    City 1  City 2    City 3
         0  300.10  400.30  1,000.50
         1  100.20  300.40  1,100.60
```

分解一下：以下 f-string 将 `x` 作为字符串返回：`f"{x}"`。要添加格式化，请在变量后附加一个冒号，然后是格式化字符串 `,.2f`。逗号是千位分隔符，`.2f` 表示 *保留两位小数的定点表示法*。有关如何格式化字符串的更多详细信息，请参阅 Python 文档中的 [格式规范迷你语言](https://docs.python.org/3/library/string.html#format-specification-mini-language)。

对于这类用例，*lambda 表达式* 被广泛使用，因为它们允许你在单行中编写相同的逻辑，而无需定义单独的函数，参见侧边栏。因此，我们可以将前面的示例重写如下：

```
In [69]: rainfall.applymap(lambda x: f"{x:,.2f}")
```

```
Out[69]:    City 1  City 2    City 3
         0  300.10  400.30  1,000.50
         1  100.20  300.40  1,100.60
```

我已经提到了所有重要的数据操作方法，但在继续之前，理解 pandas 何时使用数据框的视图以及何时使用副本非常重要。

## 视图与副本

你可能还记得上一章中，切片 NumPy 数组返回的是视图。对于数据框，情况不幸地更为复杂：无法总是轻易预测 `loc` 和 `iloc` 返回的是视图还是副本，这使其成为更令人困惑的主题之一。由于你是更改视图还是数据框的副本存在很大差异，pandas 在认为你以非预期方式设置数据时会定期发出以下警告：`SettingWithCopyWarning`。为了规避这个相当晦涩的警告，这里有一些建议：

*   在原始数据框上设置值，而不是在从另一个数据框切片得到的数据框上设置值

*   如果你想在切片后拥有一个独立的数据框，请进行显式复制：

    ```
    selection = df.loc[:, ["country", "continent"]].copy()
    ```

虽然 `loc` 和 `iloc` 的情况很复杂，但值得记住的是，*所有* 数据框方法，如 `df.dropna()` 或 `df.sort_values("column_name")`，*总是* 返回副本。

到目前为止，我们主要一次处理一个数据框。下一节将向你展示将多个数据框合并为一个的各种方法，这是 pandas 提供强大工具来完成的一项非常常见的任务。




在 Excel 中合并不同的数据集可能是一项繁琐的任务，通常需要使用大量的`VLOOKUP`公式。幸运的是，合并 DataFrame 是 pandas 的杀手级功能之一，其数据对齐能力将使你的工作变得非常轻松，从而大大减少引入错误的可能性。合并和连接 DataFrame 可以通过多种方式完成：本节仅介绍使用`concat`、`join`和`merge`的最常见情况。虽然它们有重叠之处，但每个函数都使特定任务变得非常简单。我将从`concat`函数开始，然后解释`join`的不同选项，最后介绍`merge`，这是三者中最通用的函数。

## 连接

要简单地将多个 DataFrame 粘合在一起，`concat`函数是你最好的朋友。正如你从函数名称中可以看出的，这个过程的技术名称是*连接*。默认情况下，`concat`沿着行将 DataFrame 粘合在一起，并自动对齐列。在下面的示例中，我创建了另一个 DataFrame `more_users`，并将其附加到我们的示例 DataFrame `df`的底部：

```
In [70]: data=[[15, "France", 4.1, "Becky"],
               [44, "Canada", 6.1, "Leanne"]]
         more_users = pd.DataFrame(data=data,
                                   columns=["age", "country", "score", "name"],
                                   index=[1000, 1011])
         more_users
```

```
Out[70]:       age country  score    name
         1000   15  France    4.1   Becky
         1011   44  Canada    6.1  Leanne
```

```
In [71]: pd.concat([df, more_users], axis=0)
```

```
Out[71]:         name  age  country  score continent
         1001    Mark   55    Italy    4.5    Europe
         1000    John   33      USA    6.7   America
         1002     Tim   41      USA    3.9   America
         1003   Jenny   12  Germany    9.0    Europe
         1000   Becky   15   France    4.1       NaN
         1011  Leanne   44   Canada    6.1       NaN
```

请注意，你现在有了重复的索引，因为`concat`在指定的轴（行）上将数据粘合在一起，而只在另一个轴（列）上对齐数据，从而自动匹配列名——即使它们在两个 DataFrame 中的顺序不同！如果你想沿着列将两个 DataFrame 粘合在一起，请设置`axis=1`：

```
In [72]: data=[[3, 4],
               [5, 6]]
         more_categories = pd.DataFrame(data=data,
                                        columns=["quizzes", "logins"],
                                        index=[1000, 2000])
         more_categories
```

```
Out[72]:       quizzes  logins
         1000        3       4
         2000        5       6
```

```
In [73]: pd.concat([df, more_categories], axis=1)
```

```
Out[73]:        name   age  country  score continent  quizzes  logins
         1000   John  33.0      USA    6.7   America      3.0     4.0
         1001   Mark  55.0    Italy    4.5    Europe      NaN     NaN
         1002    Tim  41.0      USA    3.9   America      NaN     NaN
         1003  Jenny  12.0  Germany    9.0    Europe      NaN     NaN
         2000    NaN   NaN      NaN    NaN       NaN      5.0     6.0
```

`concat`的一个特殊且非常有用的功能是它接受两个以上的 DataFrame。我们将在下一章中使用它从多个 CSV 文件创建一个单一的 DataFrame：

```
pd.concat([df1, df2, df3, ...])
```

另一方面，`join`和`merge`只适用于两个 DataFrame，我们接下来会看到。

## 连接与合并

当你*连接*两个 DataFrame 时，你将每个 DataFrame 的列组合成一个新的新 DataFrame，同时依赖集合论来决定行如何处理。如果你以前使用过关系数据库：这与 SQL 查询中的`JOIN`子句概念相同。图 5-3 展示了四种连接类型（即内连接、左连接、右连接和外连接）如何使用两个示例 DataFrame `df1`和`df2`工作。

![pyfe 0503](img/pyfe_0503.png)

###### 图 5-3\. 连接操作

使用`join`时，pandas 使用两个 DataFrame 的索引来对齐行。*内连接*返回一个 DataFrame，其中仅包含索引重叠的行。*左连接*获取左侧 DataFrame `df1`的所有行，并根据索引匹配右侧 DataFrame `df2`的行。当`df2`没有匹配的行时，pandas 将填充`NaN`。左连接对应于 Excel 中的`VLOOKUP`情况。*右连接*获取右侧表`df2`的所有行，并根据索引与`df1`的行匹配。最后，*外连接*（*full outer join*的简称）获取两个 DataFrame 索引的并集，并在可能的地方匹配值。表 5-5 是图 5-3 的文本形式等价物。

表 5-5\. 连接类型

| 类型 | 描述 |

| --- | --- |

| `inner` | 仅索引在两个 DataFrame 中都存在的行 |

| `left` | 左侧 DataFrame 的所有行，匹配右侧 DataFrame 的行 |

| `right` | 右侧 DataFrame 的所有行，匹配左侧 DataFrame 的行 |

| `outer` | 两个 DataFrame 行索引的并集 |

让我们看看这在实践中是如何工作的，将图 5-3 中的示例变为现实：

```
In [74]: df1 = pd.DataFrame(data=[[1, 2], [3, 4], [5, 6]],
                            columns=["A", "B"])
         df1
```

```
Out[74]:    A  B
         0  1  2
         1  3  4
         2  5  6
```

```
In [75]: df2 = pd.DataFrame(data=[[10, 20], [30, 40]],
                            columns=["C", "D"], index=[1, 3])
         df2
```

```
Out[75]:     C   D
         1  10  20
         3  30  40
```

```
In [76]: df1.join(df2, how="inner")
```

```
Out[76]:    A  B   C   D
         1  3  4  10  20
```

```
In [77]: df1.join(df2, how="left")
```

```
Out[77]:    A  B     C     D
         0  1  2   NaN   NaN
         1  3  4  10.0  20.0
         2  5  6   NaN   NaN
```

```
In [78]: df1.join(df2, how="right")
```

```
Out[78]:      A    B   C   D
         1  3.0  4.0  10  20
         3  NaN  NaN  30  40
```

```
In [79]: df1.join(df2, how="outer")
```

```
Out[79]:      A    B     C     D
         0  1.0  2.0   NaN   NaN
         1  3.0  4.0  10.0  20.0
         2  5.0  6.0   NaN   NaN
         3  NaN  NaN  30.0  40.0
```

如果你想根据一个或多个 DataFrame 列进行连接，而不是依赖索引，请使用`merge`而不是`join`。`merge`接受`on`参数，提供一个或多个列作为*连接条件*：这些列必须存在于两个 DataFrame 中，用于匹配行：

```
In [80]: # 向两个 DataFrame 添加一个名为"category"的列
         df1["category"] = ["a", "b", "c"]
         df2["category"] = ["c", "b"]
```

```
In [81]: df1
```

```
Out[81]:    A  B category
         0  1  2        a
         1  3  4        b
         2  5  6        c
```

```
In [82]: df2
```

```
Out[82]:     C   D category
         1  10  20        c
         3  30  40        b
```

```
In [83]: df1.merge(df2, how="inner", on=["category"])
```

```
Out[83]:    A  B category   C   D
         0  3  4        b  30  40
         1  5  6        c  10  20
```

```
In [84]: df1.merge(df2, how="left", on=["category"])
```

```
Out[84]:    A  B category     C     D
         0  1  2        a   NaN   NaN
         1  3  4        b  30.0  40.0
         2  5  6        c  10.0  20.0
```

由于`join`和`merge`接受相当多的可选参数以适应更复杂的场景，我建议你查看[官方文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html)以了解更多关于它们的信息。

你现在知道如何操作一个或多个 DataFrame 了，这使我们进入数据分析之旅的下一步：理解数据。

# 描述性统计与数据聚合



理解大型数据集的一种方法是计算描述性统计量，例如对整个数据集或有意义的子集计算总和或均值。本节首先介绍如何在 pandas 中实现这一点，然后介绍两种将数据聚合到子集的方法：`groupby` 方法和 `pivot_table` 函数。

## 描述性统计

*描述性统计* 允许你使用定量度量来总结数据集。例如，数据点的数量就是一个简单的描述性统计量。像均值、中位数或众数这样的平均值是其他常见的例子。DataFrame 和 Series 允许你通过 `sum`、`mean` 和 `count` 等方法方便地访问描述性统计量，这里仅列举了几个。你将在本书中遇到许多这样的方法，完整列表可通过 [pandas 文档](https://pandas.pydata.org/pandas-docs/stable/reference/frame.html#computations-descriptive-stats) 获取。默认情况下，它们沿着 `axis=0` 返回一个 Series，这意味着你得到的是列的统计量：

```
In [85]: rainfall
```

```
Out[85]:    City 1  City 2  City 3
         0   300.1   400.3  1000.5
         1   100.2   300.4  1100.6
```

```
In [86]: rainfall.mean()
```

```
Out[86]: City 1     200.15
         City 2     350.35
         City 3    1050.55
         dtype: float64
```

如果你想获得每行的统计量，请提供 `axis` 参数：

```
In [87]: rainfall.mean(axis=1)
```

```
Out[87]: 0    566.966667
         1    500.400000
         dtype: float64
```

默认情况下，缺失值不包含在 `sum` 或 `mean` 等描述性统计中。这与 Excel 处理空单元格的方式一致，因此在包含空单元格的范围上使用 Excel 的 `AVERAGE` 公式，将得到与在包含相同数字和 `NaN` 值（而非空单元格）的 Series 上应用 `mean` 方法相同的结果。

有时，获取整个 DataFrame 所有行的统计量并不足够，你需要更细粒度的信息——例如每个类别的平均值。让我们看看如何实现！

## 分组

再次使用我们的示例 DataFrame `df`，让我们找出每个大洲的平均分数！为此，你首先按大洲对行进行分组，然后应用 `mean` 方法，该方法将计算 *每个组* 的均值。所有非数字列会自动排除：

```
In [88]: df.groupby(["continent"]).mean()
```

```
Out[88]: properties   age  score
         continent
         America     37.0   5.30
         Europe      33.5   6.75
```

如果你包含多个列，结果 DataFrame 将具有层次化索引——即我们之前遇到的 MultiIndex：

```
In [89]: df.groupby(["continent", "country"]).mean()
```

```
Out[89]: properties         age  score
         continent country
         America   USA       37    5.3
         Europe    Germany   12    9.0
                   Italy     55    4.5
```

除了 `mean`，你还可以使用 pandas 提供的大多数描述性统计量。如果你想使用自己的函数，请使用 `agg` 方法。例如，以下是获取每个组最大值和最小值之差的方法：

```
In [90]: df.groupby(["continent"]).agg(lambda x: x.max() - x.min())
```

```
Out[90]: properties  age  score
         continent
         America       8    2.8
         Europe       43    4.5
```

在 Excel 中获取每个组统计量的一种流行方法是使用数据透视表。它们引入了第二个维度，非常适合从不同角度查看数据。pandas 也有数据透视表功能，我们接下来将看到。

## 透视与逆透视

如果你在 Excel 中使用数据透视表，那么应用 pandas 的 `pivot_table` 函数将不会遇到任何困难，因为它们的工作方式大致相同。以下 DataFrame 中的数据组织方式与数据库中通常存储记录的方式相同：每行显示特定水果在特定区域的销售交易：

```
In [91]: data = [["Oranges", "North", 12.30],
                 ["Apples", "South", 10.55],
                 ["Oranges", "South", 22.00],
                 ["Bananas", "South", 5.90],
                 ["Bananas", "North", 31.30],
                 ["Oranges", "North", 13.10]]

         sales = pd.DataFrame(data=data,
                              columns=["Fruit", "Region", "Revenue"])
         sales
```

```
Out[91]:      Fruit Region  Revenue
         0  Oranges  North    12.30
         1   Apples  South    10.55
         2  Oranges  South    22.00
         3  Bananas  South     5.90
         4  Bananas  North    31.30
         5  Oranges  North    13.10
```

要创建数据透视表，你需要将 DataFrame 作为第一个参数提供给 `pivot_table` 函数。`index` 和 `columns` 分别定义 DataFrame 的哪一列将成为数据透视表的行标签和列标签。`values` 将通过 `aggfunc` 聚合到结果 DataFrame 的数据部分：`aggfunc` 是一个可以作为字符串或 NumPy ufunc 提供的函数。最后，`margins` 对应于 Excel 中的 `Grand Total`，即如果你省略 `margins` 和 `margins_name`，则不会显示 `Total` 列和行：

```
In [92]: pivot = pd.pivot_table(sales,
                                index="Fruit", columns="Region",
                                values="Revenue", aggfunc="sum",
                                margins=True, margins_name="Total")
         pivot
```

```
Out[92]: Region   North  South  Total
         Fruit
         Apples     NaN  10.55  10.55
         Bananas   31.3   5.90  37.20
         Oranges   25.4  22.00  47.40
         Total     56.7  38.45  95.15
```

总之，透视数据意味着获取某一列（在我们的例子中是 `Fruits`）的唯一值，并将它们转换为数据透视表的列标题，从而聚合另一列的值。这使得跨感兴趣的维度读取摘要信息变得容易。在我们的数据透视表中，你可以立即看到北部地区没有销售苹果，或者在南部地区，大部分收入来自橙子。如果你想反其道而行之，将列标题转换为单个列的值，请使用 `melt`。从这个意义上说，`melt` 是 `pivot_table` 函数的反向操作：

```
In [93]: pd.melt(pivot.iloc[:-1,:-1].reset_index(),
                 id_vars="Fruit",
                 value_vars=["North", "South"], value_name="Revenue")
```

```
Out[93]:      Fruit Region  Revenue
         0   Apples  North      NaN
         1  Bananas  North    31.30
         2  Oranges  North    25.40
         3   Apples  South    10.55
         4  Bananas  South     5.90
         5  Oranges  South    22.00
```

在这里，我提供透视后的 DataFrame 作为输入，但我使用 `iloc` 来移除总计行和列。我还重置了索引，以便所有信息都作为常规列可用。然后我提供 `id_vars` 来指示标识符，并提供 `value_vars` 来定义我想要“逆透视”的列。如果你想准备数据以便将其存储回期望此格式的数据库，逆透视会很有用。

处理聚合统计量有助于你理解数据，但没有人喜欢阅读满页的数字。为了使信息易于理解，没有什么比创建可视化效果更好的了，这是我们下一个主题。虽然 Excel 使用 *图表* 这个术语，但 pandas 通常将其称为 *绘图*。在本书中，我将交替使用这两个术语。

# 绘图

绘图允许你可视化数据分析的结果，这很可能是数据分析过程中最重要的一步。对于绘图，我们将使用两个库：我们首先介绍 Matplotlib，这是 pandas 的默认绘图库，然后我们专注于 Plotly，这是一个现代绘图库，它在 Jupyter notebooks 中为我们提供了更交互式的体验。

## Matplotlib



Matplotlib 是一个历史悠久的绘图包，已包含在 Anaconda 发行版中。借助它，你可以生成多种格式的图表，包括用于高质量印刷的矢量图形。当你调用 DataFrame 的 `plot` 方法时，pandas 默认会生成一个 Matplotlib 图表。要在 Jupyter notebook 中使用 Matplotlib，你需要先运行两个魔法命令之一（参见侧边栏 "Magic Commands"）：`%matplotlib inline` 或 `%matplotlib notebook`。它们会配置 notebook，使图表能够直接在 notebook 中显示。后者命令增加了更多交互性，允许你更改图表的大小或缩放比例。让我们开始吧，使用 pandas 和 Matplotlib 创建第一个图表，参见 图 5-4：

```
In [94]: import numpy as np
         %matplotlib inline
         # Or %matplotlib notebook
```

```
In [95]: data = pd.DataFrame(data=np.random.rand(4, 4) * 100000,
                             index=["Q1", "Q2", "Q3", "Q4"],
                             columns=["East", "West", "North", "South"])
         data.index.name = "Quarters"
         data.columns.name = "Region"
         data
```

```
Out[95]: Region            East          West         North         South
         Quarters
         Q1        23254.220271  96398.309860  16845.951895  41671.684909
         Q2        87316.022433  45183.397951  15460.819455  50951.465770
         Q3        51458.760432   3821.139360  77793.393899  98915.952421
         Q4        64933.848496   7600.277035  55001.831706  86248.512650
```

```
In [96]: data.plot()  # Shortcut for data.plot.line()
```

```
Out[96]: <AxesSubplot:xlabel='Quarters'>
```

![pyfe 0504](img/pyfe_0504.png)

###### 图 5-4\. Matplotlib 图表

请注意，在此示例中，我使用了一个 NumPy 数组来构建 pandas DataFrame。提供 NumPy 数组可以让你利用我们在上一章中介绍的 NumPy 构造函数：这里，我们使用 NumPy 基于伪随机数生成一个 pandas DataFrame。因此，当你在自己端运行此示例时，会得到不同的值。

即使你使用了魔法命令 `%matplotlib notebook`，你可能也注意到 Matplotlib 最初是为静态图表设计的，而非网页上的交互式体验。这就是为什么我们接下来要使用 Plotly，一个专为网页设计的绘图库。

## Plotly

Plotly 是一个基于 JavaScript 的库，并且——自 4.8.0 版本起——可以作为 pandas 的绘图后端使用，具有出色的交互性：你可以轻松缩放、点击图例选择或取消选择类别，并获取有关你悬停数据点的更多信息的工具提示。Plotly 未包含在 Anaconda 安装中，因此如果你尚未安装，请立即运行以下命令进行安装：

```
 (base)> conda install plotly
```

一旦你运行以下单元格，整个 notebook 的绘图后端将被设置为 Plotly，如果你重新运行之前的单元格，它也将被渲染为 Plotly 图表。对于 Plotly，你无需运行魔法命令，只需在绘图前将其设置为后端即可，参见 图 5-5 和 图 5-6：

```
In [97]: # Set the plotting backend to Plotly
         pd.options.plotting.backend = "plotly"
```

```
In [98]: data.plot()
```

![pyfe 0505](img/pyfe_0505.png)

###### 图 5-5\. Plotly 折线图

```
In [99]: # Display the same data as bar plot
         data.plot.bar(barmode="group")
```

![pyfe 0506](img/pyfe_0506.png)

###### 图 5-6\. Plotly 柱状图

## 绘图后端的差异

如果你使用 Plotly 作为绘图后端，你需要直接查阅 Plotly 文档来了解绘图函数接受的参数。例如，要理解 `barmode=group` 参数，请参阅 [Plotly 的柱状图文档](https://plotly.com/python/bar-charts/)。

pandas 和底层的绘图库提供了丰富的图表类型和选项，可以几乎以任何所需的方式格式化图表。也可以将多个图表排列成一系列子图。作为概览，表 5-6 显示了可用的图表类型。

表 5-6\. Pandas 图表类型

| 类型 | 描述 |
| --- | --- |
| `line` | 折线图，运行 `df.plot()` 时的默认类型 |
| `bar` | 垂直柱状图 |
| `barh` | 水平柱状图 |
| `hist` | 直方图 |
| `box` | 箱线图 |
| `kde` | 密度图，也可通过 `density` 使用 |
| `area` | 面积图 |
| `scatter` | 散点图 |
| `hexbin` | 六边形分箱图 |
| `pie` | 饼图 |

除此之外，pandas 还提供了一些由多个独立组件组成的高级绘图工具和技术。详情请参阅 [pandas 可视化文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html)。

我们将在下一章创建更多图表来分析时间序列，但在开始之前，让我们通过学习如何使用 pandas 导入和导出数据来结束本章！

## 导入和导出 DataFrame

到目前为止，我们使用嵌套列表、字典或 NumPy 数组从头开始构建 DataFrame。这些技巧很重要，但通常数据已经可用，你只需要将其转换为 DataFrame。为此，pandas 提供了各种读取函数。但即使你需要访问一个 pandas 没有内置读取器的专有系统，你通常也有一个 Python 包可以连接到该系统，一旦你有了数据，将其转换为 DataFrame 就相当容易了。在 Excel 中，数据导入是你通常使用 Power Query 处理的工作类型。

在分析和更改数据集后，你可能希望将结果推回数据库或导出到 CSV 文件，或者——鉴于本书的标题——在 Excel 工作簿中呈现给你的经理。要导出 pandas DataFrame，请使用 DataFrame 提供的导出方法之一。表 5-7 仅概述了最流行的导入和导出方法。

表 5-7\. 导入和导出 DataFrame

| 数据格式/系统 | 导入：pandas (pd) 函数 | 导出：DataFrame (df) 方法 |
| --- | --- | --- |
| CSV 文件 | `pd.read_csv` | `df.to_csv` |
| JSON | `pd.read_json` | `df.to_json` |
| HTML | `pd.read_html` | `df.to_html` |
| 剪贴板 | `pd.read_clipboard` | `df.to_clipboard` |
| Excel 文件 | `pd.read_excel` | `df.to_excel` |
| SQL 数据库 | `pd.read_sql` | `df.to_sql` |

我们将在 第 11 章 中遇到 `pd.read_sql` 和 `pd.to_sql`，届时我们将在一个案例研究中使用它们。由于我将用整个 第 7 章 来介绍使用 pandas 读写 Excel 文件的主题，因此本节我将重点介绍 CSV 文件的导入和导出。让我们从导出一个现有的 DataFrame 开始！

### 导出 CSV 文件

如果你需要将 DataFrame 传递给可能不使用 Python 或 pandas 的同事，以 CSV 文件的形式传递通常是个好主意：几乎每个程序都知道如何导入它们。要将我们的示例 DataFrame `df` 导出为 CSV 文件，请使用 `to_csv` 方法：

```
In [100]: df.to_csv("course_participants.csv")
```

如果你想将文件存储在不同的目录中，请提供文件的完整路径，例如 `pd.read_to(r'C:\path\to\desired\location\msft.csv')`。

### 在 Windows 上为文件路径使用原始字符串

在字符串中，反斜杠用于转义某些字符。这就是为什么在 Windows 上处理文件路径时，你需要使用双反斜杠（`C:\\path\\to\\file.csv`）或在字符串前加上 `r` 将其转换为*原始字符串*，该字符串会按字面意思解释字符。这在 macOS 或 Linux 上不是问题，因为它们在路径中使用正斜杠。



正如我所做的那样，仅提供文件名，它将在与笔记本相同的目录中生成文件 `course_participants.csv`，内容如下：

```
user_id,name,age,country,score,continent
1001,Mark,55,Italy,4.5,Europe
1000,John,33,USA,6.7,America
1002,Tim,41,USA,3.9,America
1003,Jenny,12,Germany,9.0,Europe
```

现在你知道如何使用 `df.to_csv` 方法了，让我们看看如何导入 CSV 文件！

## 导入 CSV 文件

导入本地 CSV 文件就像将其路径提供给 `read_csv` 函数一样简单。`MSFT.csv` 是我从雅虎财经下载的一个 CSV 文件，它包含了微软公司的每日历史股价——你可以在配套代码库的 `csv` 文件夹中找到它：

```
In [101]: msft = pd.read_csv("csv/MSFT.csv")
```

通常，你需要向 `read_csv` 提供的参数不仅仅是文件名。例如，`sep` 允许你告诉 pandas CSV 文件使用什么分隔符或定界符，以防它不是默认的逗号。我们将在下一章中使用更多参数，但要了解完整概述，请查看 [pandas 文档](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)。

现在我们处理的是包含数千行的大型 DataFrame，通常首先要做的是运行 `info` 方法以获取 DataFrame 的摘要。接下来，你可能想使用 `head` 和 `tail` 方法查看 DataFrame 的前几行和后几行。这些方法默认返回五行，但可以通过提供所需的行数作为参数来更改。你还可以运行 `describe` 方法来获取一些基本统计信息：

```
In [102]: msft.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 8622 entries, 0 to 8621
Data columns (total 7 columns):
 #   Column     Non-Null Count  Dtype
---  ------     --------------  -----
 0   Date       8622 non-null   object
 1   Open       8622 non-null   float64
 2   High       8622 non-null   float64
 3   Low        8622 non-null   float64
 4   Close      8622 non-null   float64
 5   Adj Close  8622 non-null   float64
 6   Volume     8622 non-null   int64
dtypes: float64(5), int64(1), object(1)
memory usage: 471.6+ KB
```

```
In [103]: # 由于空间问题，我选择了几列
          # 你也可以直接运行：msft.head()
          msft.loc[:, ["Date", "Adj Close", "Volume"]].head()
```

```
Out[103]:          Date  Adj Close      Volume
          0  1986-03-13   0.062205  1031788800
          1  1986-03-14   0.064427   308160000
          2  1986-03-17   0.065537   133171200
          3  1986-03-18   0.063871    67766400
          4  1986-03-19   0.062760    47894400
```

```
In [104]: msft.loc[:, ["Date", "Adj Close", "Volume"]].tail(2)
```

```
Out[104]:             Date   Adj Close    Volume
          8620  2020-05-26  181.570007  36073600
          8621  2020-05-27  181.809998  39492600
```

```
In [105]: msft.loc[:, ["Adj Close", "Volume"]].describe()
```

```
Out[105]:          Adj Close        Volume
          count  8622.000000  8.622000e+03
          mean     24.921952  6.030722e+07
          std      31.838096  3.877805e+07
          min       0.057762  2.304000e+06
          25%       2.247503  3.651632e+07
          50%      18.454313  5.350380e+07
          75%      25.699224  7.397560e+07
          max     187.663330  1.031789e+09
```

`Adj Close` 代表*调整后收盘价*，它根据股票拆分等公司行为对股价进行调整。*Volume* 是交易的股票数量。我在表 5-8 中总结了本章中我们见过的各种 DataFrame 探索方法。

表 5-8. DataFrame 探索方法和属性

| DataFrame (df) 方法/属性 | 描述 |
| --- | --- |
| `df.info()` | 提供数据点数量、索引类型、数据类型和内存使用情况。 |
| `df.describe()` | 提供基本统计信息，包括计数、均值、标准差、最小值、最大值和百分位数。 |
| `df.head(n=5)` | 返回 DataFrame 的前 n 行。 |
| `df.tail(n=5)` | 返回 DataFrame 的后 n 行。 |
| `df.dtypes` | 返回每列的数据类型。 |

`read_csv` 函数也接受 URL 而不是本地 CSV 文件。以下是如何直接从配套代码库读取 CSV 文件的方法：

```
In [106]: # URL 中的换行符只是为了使其适应页面
          url = ("https://raw.githubusercontent.com/fzumstein/"
                 "python-for-excel/1st-edition/csv/MSFT.csv")
          msft = pd.read_csv(url)
```

```
In [107]: msft.loc[:, ["Date", "Adj Close", "Volume"]].head(2)
```

```
Out[107]:          Date  Adj Close      Volume
          0  1986-03-13   0.062205  1031788800
          1  1986-03-14   0.064427   308160000
```

我们将在下一章关于时间序列的内容中继续使用此数据集和 `read_csv` 函数，届时我们将把 `Date` 列转换为 `DatetimeIndex`。

# 结论

本章充满了用于分析 pandas 数据集的新概念和工具。我们学习了如何加载 CSV 文件，如何处理缺失或重复数据，以及如何利用描述性统计。我们还看到了将 DataFrame 转换为交互式图表是多么容易。虽然可能需要一段时间来消化所有内容，但你可能不会花太长时间就能理解通过将 pandas 添加到你的工具箱中所获得的巨大威力。在此过程中，我们将 pandas 与以下 Excel 功能进行了比较：

- 自动筛选功能：参见"通过布尔索引选择"。
- VLOOKUP 公式：参见"连接和合并"。
- 数据透视表：参见"透视和逆透视"。
- Power Query：这是"导入和导出 DataFrame"、"数据操作"和"组合 DataFrame"的结合。

下一章是关于时间序列分析，这是导致 pandas 被金融行业广泛采用的功能。让我们看看为什么 pandas 的这一部分比 Excel 有如此大的优势！

^(1) pandas 1.0.0 引入了专用的 `string` 数据类型，以使某些操作更简单、与文本更一致。由于它仍然是实验性的，我不会在本书中使用它。

## 第 6 章. 使用 pandas 进行时间序列分析

*时间序列*是沿时间轴排列的一系列数据点，在许多不同场景中扮演着核心角色：交易员使用历史股价来计算风险指标，而天气预报则基于由测量温度、湿度和气压的传感器生成的时间序列。数字营销部门则依赖于由网页生成的时间序列，例如每小时的来源和页面浏览量，并将利用它们来得出有关其营销活动的结论。

时间序列分析是数据科学家和分析师开始寻找 Excel 更好替代方案的主要驱动力之一。以下几点总结了这一转变背后的一些原因：

- **大型数据集**：时间序列可以迅速增长到超出 Excel 每个工作表大约一百万行的限制。例如，如果你处理的是逐笔报价级别的日内股价，你通常需要处理数十万条记录——每只股票每天！
- **日期和时间**：正如我们在第 3 章中所看到的，Excel 在处理时间序列的支柱——日期和时间方面存在各种限制。缺乏对时区的支持以及仅限于毫秒的数字格式就是其中一些。pandas 支持时区并使用 NumPy 的 `datetime64[ns]` 数据类型，该类型提供高达纳秒的分辨率。
- **缺失的功能**



Excel 甚至缺乏以合理方式处理时间序列数据的基本工具。例如，将每日时间序列转换为每月时间序列是一项常见任务，但在 Excel 中却没有简便的方法来完成。

DataFrame 允许你使用各种基于时间的索引：`DatetimeIndex` 是最常见的，它代表一个带有时间戳的索引。其他索引类型，如 `PeriodIndex`，则基于时间间隔，例如小时或月份。然而，在本章中，我们只关注 `DatetimeIndex`，我现在将更详细地介绍它。

# DatetimeIndex

在本节中，我们将学习如何构建 `DatetimeIndex`，如何将此类索引筛选到特定时间范围，以及如何处理时区。

## 创建 DatetimeIndex

要构建 `DatetimeIndex`，pandas 提供了 `date_range` 函数。它接受一个开始日期、一个频率，以及时间段数或结束日期：

```
In [1]: # 让我们从导入本章使用的包开始
        # 并将绘图后端设置为 Plotly
        import pandas as pd
        import numpy as np
        pd.options.plotting.backend = "plotly"
```

```
In [2]: # 这基于开始时间戳、时间段数和频率（"D" = 每日）创建一个 DatetimeIndex。
        daily_index = pd.date_range("2020-02-28", periods=4, freq="D")
        daily_index
```

```
Out[2]: DatetimeIndex(['2020-02-28', '2020-02-29', '2020-03-01', '2020-03-02'],
         dtype='datetime64[ns]', freq='D')
```

```
In [3]: # 这基于开始/结束时间戳创建一个 DatetimeIndex。
        # 频率设置为"每周日"（"W-SUN"）。
        weekly_index = pd.date_range("2020-01-01", "2020-01-31", freq="W-SUN")
        weekly_index
```

```
Out[3]: DatetimeIndex(['2020-01-05', '2020-01-12', '2020-01-19', '2020-01-26'],
         dtype='datetime64[ns]', freq='W-SUN')
```

```
In [4]: # 基于 weekly_index 构建一个 DataFrame。这可以是
        # 一个只在周日开放的博物馆的访客数量。
        pd.DataFrame(data=[21, 15, 33, 34],
                     columns=["visitors"], index=weekly_index)
```

```
Out[4]:             visitors
        2020-01-05        21
        2020-01-12        15
        2020-01-19        33
        2020-01-26        34
```

现在让我们回到上一章的微软股票时间序列。当你仔细查看列类型时，你会注意到 `Date` 列的类型是 `object`，这意味着 pandas 将时间戳解释为字符串：

```
In [5]: msft = pd.read_csv("csv/MSFT.csv")
```

```
In [6]: msft.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 8622 entries, 0 to 8621
Data columns (total 7 columns):
 #   Column     Non-Null Count  Dtype
---  ------     --------------  -----
 0   Date       8622 non-null   object
 1   Open       8622 non-null   float64
 2   High       8622 non-null   float64
 3   Low        8622 non-null   float64
 4   Close      8622 non-null   float64
 5   Adj Close  8622 non-null   float64
 6   Volume     8622 non-null   int64
dtypes: float64(5), int64(1), object(1)
memory usage: 471.6+ KB
```

有两种方法可以修复此问题并将其转换为 `datetime` 数据类型。第一种是在该列上运行 `to_datetime` 函数。如果你想在源数据中进行更改，请确保将转换后的列赋值回原始 DataFrame：

```
In [7]: msft.loc[:, "Date"] = pd.to_datetime(msft["Date"])
```

```
In [8]: msft.dtypes
```

```
Out[8]: Date         datetime64[ns]
        Open                float64
        High                float64
        Low                 float64
        Close               float64
        Adj Close           float64
        Volume                int64
        dtype: object
```

另一种可能性是通过使用 `parse_dates` 参数告诉 `read_csv` 哪些列包含时间戳。`parse_dates` 期望一个列名或索引的列表。此外，你几乎总是希望将时间戳转换为 DataFrame 的索引，因为这将允许你轻松筛选数据，我们稍后会看到。为了省去额外的 `set_index` 调用，通过 `index_col` 参数提供你希望用作索引的列，同样可以是列名或索引：

```
In [9]: msft = pd.read_csv("csv/MSFT.csv",
                           index_col="Date", parse_dates=["Date"])
```

```
In [10]: msft.info()
```

```
<class 'pandas.core.frame.DataFrame'>
DatetimeIndex: 8622 entries, 1986-03-13 to 2020-05-27
Data columns (total 6 columns):
 #   Column     Non-Null Count  Dtype
---  ------     --------------  -----
 0   Open       8622 non-null   float64
 1   High       8622 non-null   float64
 2   Low        8622 non-null   float64
 3   Close      8622 non-null   float64
 4   Adj Close  8622 non-null   float64
 5   Volume     8622 non-null   int64
dtypes: float64(5), int64(1)
memory usage: 471.5 KB
```

正如 `info` 所揭示的，你现在处理的是一个具有 `DatetimeIndex` 的 DataFrame。如果你需要更改另一个数据类型，比如你希望 `Volume` 是 `float` 而不是 `int`，你同样有两个选择：要么向 `read_csv` 函数提供 `dtype={'Volume': float}` 作为参数，要么按如下方式应用 `astype` 方法：

```
In [11]: msft.loc[:, "Volume"] = msft["Volume"].astype("float")
         msft["Volume"].dtype
```

```
Out[11]: dtype('float64')
```

对于时间序列，在开始分析之前，确保索引已正确排序总是一个好主意：

```
In [12]: msft = msft.sort_index()
```

最后，如果你只需要访问 `DatetimeIndex` 的部分，比如不带时间的日期部分，可以像这样访问 `date` 属性：

```
In [13]: msft.index.date
```

```
Out[13]: array([datetime.date(1986, 3, 13), datetime.date(1986, 3, 14),
                datetime.date(1986, 3, 17), ..., datetime.date(2020, 5, 22),
                datetime.date(2020, 5, 26), datetime.date(2020, 5, 27)],
               dtype=object)
```

除了 `date`，你还可以使用日期的各个部分，如 `year`、`month`、`day` 等。要在数据类型为 `datetime` 的常规列上访问相同的功能，你必须使用 `dt` 属性，例如 `df["column_name"].dt.date`。

有了排序后的 `DatetimeIndex`，让我们看看如何将 DataFrame 筛选到特定时间段！

## 筛选 DatetimeIndex

如果你的 DataFrame 具有 `DatetimeIndex`，有一种简单的方法可以通过使用 `loc` 并配合格式为 `YYYY-MM-DD HH:MM:SS` 的字符串来选择特定时间段的行。pandas 会将此字符串转换为切片，因此它覆盖整个时间段。例如，要选择 2019 年的所有行，请将年份作为*字符串*提供，而不是数字：

```
In [14]: msft.loc["2019", "Adj Close"]
```

```
Out[14]: Date
         2019-01-02     99.099190
         2019-01-03     95.453529
         2019-01-04     99.893005
         2019-01-07    100.020401
         2019-01-08    100.745613
                          ...
         2019-12-24    156.515396
         2019-12-26    157.798309
         2019-12-27    158.086731
         2019-12-30    156.724243
         2019-12-31    156.833633
         Name: Adj Close, Length: 252, dtype: float64
```

让我们更进一步，绘制 2019 年 6 月至 2020 年 5 月之间的数据，参见 图 6-1：

```
In [15]: msft.loc["2019-06":"2020-05", "Adj Close"].plot()
```

![pyfe 0601](img/pyfe_0601.png)

###### 图 6-1\. MSFT 的调整后收盘价

将鼠标悬停在 Plotly 图表上以读取工具提示中的值，并通过用鼠标绘制矩形来放大。双击图表可返回默认视图。

我们将在下一节中使用调整后收盘价来处理时区。

## 处理时区



微软在纳斯达克股票交易所上市。纳斯达克位于纽约，股市于下午 4 点收盘。为了将这些额外信息添加到 DataFrame 的索引中，首先，通过`DateOffset`将收盘时间添加到日期中，然后通过`tz_localize`为时间戳附加正确的时区。由于收盘时间仅适用于收盘价，让我们创建一个新的 DataFrame 来包含它：

```
In [16]: # 将时间信息添加到日期
         msft_close = msft.loc[:, ["Adj Close"]].copy()
         msft_close.index = msft_close.index + pd.DateOffset(hours=16)
         msft_close.head(2)
```

```
Out[16]:                      Adj Close
         Date
         1986-03-13 16:00:00   0.062205
         1986-03-14 16:00:00   0.064427
```

```
In [17]: # 使时间戳具有时区感知
         msft_close = msft_close.tz_localize("America/New_York")
         msft_close.head(2)
```

```
Out[17]:                            Adj Close
         Date
         1986-03-13 16:00:00-05:00   0.062205
         1986-03-14 16:00:00-05:00   0.064427
```

如果你想将时间戳转换为`UTC`时区，请使用 DataFrame 方法`tz_convert`。UTC 代表*协调世界时*，是格林威治标准时间（GMT）的继承者。请注意，根据纽约是否实行夏令时（DST），收盘时间在 UTC 中会发生变化：

```
In [18]: msft_close = msft_close.tz_convert("UTC")
         msft_close.loc["2020-01-02", "Adj Close"]  # 无夏令时，21:00
```

```
Out[18]: Date
         2020-01-02 21:00:00+00:00    159.737595
         Name: Adj Close, dtype: float64
```

```
In [19]: msft_close.loc["2020-05-01", "Adj Close"]  # 有夏令时，20:00
```

```
Out[19]: Date
         2020-05-01 20:00:00+00:00    174.085175
         Name: Adj Close, dtype: float64
```

像这样准备时间序列，即使时间信息缺失或以本地时区给出，你也可以比较来自不同时区的股票交易所的收盘价。

既然你知道了什么是`DatetimeIndex`，让我们在下一节中尝试一些常见的时间序列操作，通过计算和比较股票表现。

# 常见时间序列操作

在本节中，我将向你展示如何执行常见的时间序列分析任务，例如计算股票回报率、绘制各种股票的表现图以及在热力图中可视化它们回报率的相关性。我们还将看到如何更改时间序列的频率以及如何计算滚动统计量。

## 移位和百分比变化

在金融中，股票的*对数收益率*通常被假定为正态分布。对数收益率，我指的是当前价格与前一价格之比的自然对数。为了了解每日对数收益率的分布情况，让我们绘制一个直方图。然而，首先，我们需要计算对数收益率。在 Excel 中，这通常使用一个涉及两行单元格的公式来完成，如图 6-2 所示。

![pyfe 0602](img/pyfe_0602.png)

###### 图 6-2. 在 Excel 中计算对数收益率

# Excel 和 Python 中的对数

Excel 使用`LN`表示自然对数，`LOG`表示以 10 为底的对数。然而，Python 的`math`模块和 NumPy 使用`log`表示自然对数，`log10`表示以 10 为底的对数。

使用 pandas，你不需要一个访问两个不同行的公式，而是使用`shift`方法将值向下移动一行。这允许你对单行进行操作，因此你的计算可以利用向量化。`shift`接受一个正整数或负整数，将时间序列向下或向上移动相应的行数。让我们首先看看`shift`是如何工作的：

```
In [20]: msft_close.head()
```

```
Out[20]:                            Adj Close
         Date
         1986-03-13 21:00:00+00:00   0.062205
         1986-03-14 21:00:00+00:00   0.064427
         1986-03-17 21:00:00+00:00   0.065537
         1986-03-18 21:00:00+00:00   0.063871
         1986-03-19 21:00:00+00:00   0.062760
```

```
In [21]: msft_close.shift(1).head()
```

```
Out[21]:                            Adj Close
         Date
         1986-03-13 21:00:00+00:00        NaN
         1986-03-14 21:00:00+00:00   0.062205
         1986-03-17 21:00:00+00:00   0.064427
         1986-03-18 21:00:00+00:00   0.065537
         1986-03-19 21:00:00+00:00   0.063871
```

你现在可以编写一个易于阅读和理解的基于向量的单一公式。要获得自然对数，请使用 NumPy 的`log`通用函数，它应用于每个元素。然后我们可以绘制一个直方图，参见图 6-3：

```
In [22]: returns = np.log(msft_close / msft_close.shift(1))
         returns = returns.rename(columns={"Adj Close": "returns"})
         returns.head()
```

```
Out[22]:                             returns
         Date
         1986-03-13 21:00:00+00:00       NaN
         1986-03-14 21:00:00+00:00  0.035097
         1986-03-17 21:00:00+00:00  0.017082
         1986-03-18 21:00:00+00:00 -0.025749
         1986-03-19 21:00:00+00:00 -0.017547
```

```
In [23]: # 绘制每日对数收益率的直方图
         returns.plot.hist()
```

![pyfe 0603](img/pyfe_0603.png)

###### 图 6-3. 直方图

要获得*简单收益率*，请使用 pandas 内置的`pct_change`方法。默认情况下，它计算与前一行的百分比变化，这也是简单收益率的定义：

```
In [24]: simple_rets = msft_close.pct_change()
         simple_rets = simple_rets.rename(columns={"Adj Close": "simple rets"})
         simple_rets.head()
```

```
Out[24]:                            simple rets
         Date
         1986-03-13 21:00:00+00:00          NaN
         1986-03-14 21:00:00+00:00     0.035721
         1986-03-17 21:00:00+00:00     0.017229
         1986-03-18 21:00:00+00:00    -0.025421
         1986-03-19 21:00:00+00:00    -0.017394
```

到目前为止，我们只看了微软的股票。在下一节中，我们将加载更多的时间序列，以便我们可以查看需要多个时间序列的其他 DataFrame 方法。

## 基准化和相关性

当我们处理多个时间序列时，事情会变得稍微有趣一些。让我们加载一些额外的亚马逊（`AMZN`）、谷歌（`GOOGL`）和苹果（`AAPL`）的调整后收盘价，这些数据也从雅虎财经下载：

```
In [25]: parts = []  # 用于收集各个 DataFrame 的列表
         for ticker in ["AAPL", "AMZN", "GOOGL", "MSFT"]:
             # "usecols"允许我们只读取 Date 和 Adj Close
             adj_close = pd.read_csv(f"csv/{ticker}.csv",
                                     index_col="Date", parse_dates=["Date"],
                                     usecols=["Date", "Adj Close"])
             # 将列重命名为股票代码符号
             adj_close = adj_close.rename(columns={"Adj Close": ticker})
             # 将股票的 DataFrame 附加到 parts 列表
             parts.append(adj_close)
```

```
In [26]: # 将 4 个 DataFrame 合并为一个 DataFrame
         adj_close = pd.concat(parts, axis=1)
         adj_close
```



```
Out[26]:                   AAPL         AMZN        GOOGL        MSFT
         Date
         1980-12-12    0.405683          NaN          NaN         NaN
         1980-12-15    0.384517          NaN          NaN         NaN
         1980-12-16    0.356296          NaN          NaN         NaN
         1980-12-17    0.365115          NaN          NaN         NaN
         1980-12-18    0.375698          NaN          NaN         NaN
         ...                ...          ...          ...         ...
         2020-05-22  318.890015  2436.879883  1413.239990  183.509995
         2020-05-26  316.730011  2421.860107  1421.369995  181.570007
         2020-05-27  318.109985  2410.389893  1420.280029  181.809998
         2020-05-28  318.250000  2401.100098  1418.239990         NaN
         2020-05-29  317.940002  2442.370117  1433.520020         NaN

         [9950 rows x 4 columns]
```

你看到`concat`的威力了吗？pandas 已经自动将各个时间序列沿日期对齐。这就是为什么对于那些历史不如苹果公司悠久的股票，你会得到`NaN`值。而且由于`MSFT`在最近的日期有`NaN`值，你可能已经猜到我比下载其他文件早两天下载了`MSFT.csv`。按日期对齐时间序列是一项典型操作，用 Excel 来做非常繁琐，因此也极易出错。删除所有包含缺失值的行将确保所有股票拥有相同数量的数据点：

```
In [27]: adj_close = adj_close.dropna()
         adj_close.info()
```

```
<class 'pandas.core.frame.DataFrame'>
DatetimeIndex: 3970 entries, 2004-08-19 to 2020-05-27
Data columns (total 4 columns):
 #   Column  Non-Null Count  Dtype
---  ------  --------------  -----
 0   AAPL    3970 non-null   float64
 1   AMZN    3970 non-null   float64
 2   GOOGL   3970 non-null   float64
 3   MSFT    3970 non-null   float64
dtypes: float64(4)
memory usage: 155.1 KB
```

现在让我们重新调整价格，使所有时间序列都从 100 开始。这使我们能够在图表中比较它们的相对表现，参见图 6-4。要重新调整时间序列，需将每个值除以其起始值，然后乘以 100（新的基准）。如果你在 Excel 中这样做，通常需要编写一个结合绝对和相对单元格引用的公式，然后为每一行和每个时间序列复制该公式。在 pandas 中，得益于向量化和广播机制，你只需处理一个公式：

```
In [28]: # 使用 2019 年 6 月 - 2020 年 5 月的样本
         adj_close_sample = adj_close.loc["2019-06":"2020-05", :]
         rebased_prices = adj_close_sample / adj_close_sample.iloc[0, :] * 100
         rebased_prices.head(2)
```

```
Out[28]:                   AAPL        AMZN      GOOGL        MSFT
         Date
         2019-06-03  100.000000  100.000000  100.00000  100.000000
         2019-06-04  103.658406  102.178197  101.51626  102.770372
```

```
In [29]: rebased_prices.plot()
```

![pyfe 0604](img/pyfe_0604.png)

###### 图 6-4\. 重新调整后的时间序列

要了解不同股票的收益率有多独立，可以使用`corr`方法查看它们的相关性。遗憾的是，pandas 没有提供内置的绘图类型来将相关矩阵可视化为热力图，因此我们需要直接通过 Plotly 的`plotly.express`接口来实现，参见图 6-5：

```
In [30]: # 日对数收益率的相关性
         returns = np.log(adj_close / adj_close.shift(1))
         returns.corr()
```

```
Out[30]:            AAPL      AMZN     GOOGL      MSFT
         AAPL   1.000000  0.424910  0.503497  0.486065
         AMZN   0.424910  1.000000  0.486690  0.485725
         GOOGL  0.503497  0.486690  1.000000  0.525645
         MSFT   0.486065  0.485725  0.525645  1.000000
```

```
In [31]: import plotly.express as px
```

```
In [32]: fig = px.imshow(returns.corr(),
                         x=adj_close.columns,
                         y=adj_close.columns,
                         color_continuous_scale=list(
                             reversed(px.colors.sequential.RdBu)),
                         zmin=-1, zmax=1)
         fig.show()
```

如果你想详细了解`imshow`的工作原理，请查看[Plotly Express API 文档](https://plotly.com/python-api-reference/generated/plotly.express.html)。

![pyfe 0605](img/pyfe_0605.png)

###### 图 6-5\. 相关性热力图

至此，我们已经学习了不少关于时间序列的知识，包括如何组合和清理它们，以及如何计算收益率和相关性。但如果你认为日收益率不是分析的良好基础，而想要月收益率呢？如何改变时间序列数据的频率是下一节的主题。

## 重采样

时间序列的一项常规任务是*上采样*和*下采样*。上采样意味着将时间序列转换为更高频率的序列，而下采样意味着将其转换为更低频率的序列。例如，在金融数据表中，你经常展示月度或季度表现。要将日时间序列转换为月时间序列，请使用`resample`方法，该方法接受一个频率字符串，如`M`表示*日历月末*，或`BM`表示*工作月末*。你可以在[pandas 文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#dateoffset-objects)中找到所有频率字符串的列表。类似于`groupby`的工作方式，然后链接一个定义*如何*重采样的方法。我使用`last`来始终获取该月的最后一个观测值：

```
In [33]: end_of_month = adj_close.resample("M").last()
         end_of_month.head()
```

```
Out[33]:                 AAPL       AMZN      GOOGL       MSFT
         Date
         2004-08-31  2.132708  38.139999  51.236237  17.673630
         2004-09-30  2.396127  40.860001  64.864868  17.900215
         2004-10-31  3.240182  34.130001  95.415413  18.107374
         2004-11-30  4.146072  39.680000  91.081078  19.344421
         2004-12-31  3.982207  44.290001  96.491493  19.279480
```

除了`last`，你还可以选择任何其他适用于`groupby`的方法，如`sum`或`mean`。还有`ohlc`，它方便地返回该期间的开盘价、最高价、最低价和收盘价。这可以作为创建典型 K 线图的数据源，K 线图常用于股票价格。

如果这个月末时间序列是你拥有的全部，而你需要从中生成一个周时间序列，你就必须对时间序列进行上采样。通过使用`asfreq`，你是在告诉 pandas 不要应用任何转换，因此你会看到大多数值显示为`NaN`。相反，如果你想*前向填充*最后一个已知值，请使用`ffill`方法：

```
In [34]: end_of_month.resample("D").asfreq().head()  # 不进行转换
```

```
Out[34]:                 AAPL       AMZN      GOOGL      MSFT
         Date
         2004-08-31  2.132708  38.139999  51.236237  17.67363
         2004-09-01       NaN        NaN        NaN       NaN
         2004-09-02       NaN        NaN        NaN       NaN
         2004-09-03       NaN        NaN        NaN       NaN
         2004-09-04       NaN        NaN        NaN       NaN
```

```
In [35]: end_of_month.resample("W-FRI").ffill().head()  # 前向填充
```

```
Out[35]:                 AAPL       AMZN      GOOGL       MSFT
         Date
         2004-09-03  2.132708  38.139999  51.236237  17.673630
         2004-09-10  2.132708  38.139999  51.236237  17.673630
         2004-09-17  2.132708  38.139999  51.236237  17.673630
         2004-09-24  2.132708  38.139999  51.236237  17.673630
         2004-10-01  2.396127  40.860001  64.864868  17.900215
```

下采样数据是平滑时间序列的一种方法。计算滚动窗口上的统计量是另一种方法，我们接下来将看到。

## 滚动窗口



当你计算时间序列统计量时，通常会需要滚动统计量，例如移动平均线。移动平均线会查看时间序列的一个子集（比如二十五天），计算该子集的平均值，然后将窗口向前移动一天。这将产生一个更平滑、更不易受异常值影响的新时间序列。如果你从事算法交易，可能会关注移动平均线与股票价格的交叉点，并将此（或其某种变体）作为交易信号。DataFrame 有一个 `rolling` 方法，它接受观测数量作为参数。然后你可以将其与要使用的统计方法链接起来——对于移动平均线，就是 `mean`。通过查看图 6-6，你可以轻松地将原始时间序列与平滑后的移动平均线进行比较：

```
In [36]: # 绘制 2019 年 MSFT 的移动平均线
         msft19 = msft.loc["2019", ["Adj Close"]].copy()
         # 将 25 日移动平均线作为新列添加到 DataFrame
         msft19.loc[:, "25day average"] = msft19["Adj Close"].rolling(25).mean()
         msft19.plot()
```

![pyfe 0606](img/pyfe_0606.png)

###### 图 6-6. 移动平均线图

除了 `mean`，你还可以使用许多其他统计量，包括 `count`、`sum`、`median`、`min`、`max`、`std`（标准差）或 `var`（方差）。

至此，我们已经了解了 pandas 最重要的功能。然而，了解 pandas 的局限性同样重要，即使这些局限性目前可能还很遥远。

## pandas 的局限性

当你的 DataFrame 开始变大时，了解 DataFrame 能容纳的上限是个好主意。与 Excel 不同，Excel 每个工作表有大约一百万行和 12,000 列的硬性限制，而 pandas 只有一个软性限制：所有数据必须能放入你机器的可用内存中。如果无法满足，可能有一些简单的解决方法：只加载数据集中需要的列，或者删除中间结果以释放一些内存。如果这没有帮助，有不少项目对 pandas 用户来说会感觉很熟悉，但它们适用于大数据。其中一个项目 [Dask](https://dask.org) 构建在 NumPy 和 pandas 之上，它允许你通过将大数据集拆分成多个 pandas DataFrame，并将工作负载分配到多个 CPU 核心或机器上来处理大数据集。其他使用某种 DataFrame 的大数据项目包括 [Modin](https://modin.readthedocs.io)、[Koalas](https://koalas.readthedocs.io)、[Vaex](https://vaex.io)、[PySpark](https://spark.apache.org)、[cuDF](https://docs.rapids.ai/api/cudf/stable/)、[Ibis](http://ibis-project.org) 和 [PyArrow](https://arrow.apache.org/docs/python)。我们将在下一章简要介绍 Modin，但除此之外，本书不会进一步探讨这些内容。

# 结论

时间序列分析是我觉得 Excel 落后最多的领域，因此在阅读本章后，你可能理解了为什么 pandas 在严重依赖时间序列的金融行业如此成功。我们已经看到处理时区、重采样时间序列或生成相关矩阵是多么容易，这些功能在 Excel 中要么不支持，要么需要繁琐的变通方法。

知道如何使用 pandas 并不意味着你必须抛弃 Excel，因为这两个世界可以很好地协同工作：pandas DataFrame 是在两者之间传输数据的好方法，正如我们将在下一部分看到的，该部分将介绍如何在无需安装 Excel 应用程序的情况下读写 Excel 文件。这非常有用，因为它意味着你可以在 Python 支持的每个操作系统（包括 Linux）上使用 Python 操作 Excel 文件。为了开始这段旅程，下一章将向你展示如何使用 pandas 来自动化繁琐的手动流程，例如将多个 Excel 文件汇总成摘要报告。

# 第三部分. 无需 Excel 读写 Excel 文件

## 第 7 章. 使用 pandas 操作 Excel 文件

在经历了六章对工具、Python 和 pandas 的密集介绍后，我将让你稍作休息，并以一个实际案例研究开始本章，让你能够运用新学到的技能：只需十行 pandas 代码，你就能将数十个 Excel 文件合并成一份 Excel 报告，准备发送给你的经理。案例研究之后，我将更深入地介绍 pandas 提供的用于处理 Excel 文件的工具：用于读取的 `read_excel` 函数和 `ExcelFile` 类，以及用于写入的 `to_excel` 方法和 `ExcelWriter` 类。pandas 不依赖 Excel 应用程序来读写 Excel 文件，这意味着本章中的所有代码示例都可以在任何运行 Python 的地方运行，包括 Linux。

### 案例研究：Excel 报告

这个案例研究的灵感来源于我过去几年参与的几个实际报告项目。尽管这些项目发生在完全不同的行业，包括电信、数字营销和金融，但它们仍然非常相似：起点通常是一个包含需要处理成 Excel 报告的 Excel 文件的目录——通常是按月、按周或按日。在配套代码库的 `sales_data` 目录中，你会找到一些虚构的销售交易 Excel 文件，这些文件来自一家在美国多家门店销售不同套餐（Bronze、Silver、Gold）的电信提供商。每个月有两个文件，一个在 `new` 子文件夹中用于新合同，另一个在 `existing` 子文件夹中用于现有客户。由于报告来自不同的系统，它们的格式也不同：新客户以 `xlsx` 文件形式提供，而现有客户则以较旧的 `xls` 格式提供。每个文件最多包含 10,000 笔交易，我们的目标是生成一份 Excel 报告，显示每个门店和每个月的总销售额。首先，让我们看看 `new` 子文件夹中的 `January.xlsx` 文件，如图 7-1 所示。

![pyfe 0701](img/pyfe_0701.png)

###### 图 7-1. January.xlsx 的前几行

`existing` 子文件夹中的 Excel 文件看起来几乎相同，只是缺少 `status` 列，并且以旧版 `xls` 格式存储。第一步，让我们使用 pandas 的 `read_excel` 函数读取一月份的新交易：

```
In [1]: import pandas as pd
```

```
In [2]: df = pd.read_excel("sales_data/new/January.xlsx")
        df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 9493 entries, 0 to 9492
Data columns (total 7 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   transaction_id    9493 non-null   object
 1   store             9493 non-null   object
 2   status            9493 non-null   object
 3   transaction_date  9493 non-null   datetime64[ns]
 4   plan              9493 non-null   object
 5   contract_type     9493 non-null   object
 6   amount            9493 non-null   float64
dtypes: datetime64ns, float64(1), object(5)
memory usage: 519.3+ KB
```

### 使用 Python 3.9 的 `read_excel` 函数

这与第 5 章中的警告相同：如果你使用 Python 3.9 或更高版本运行 `pd.read_excel`，请确保至少使用 pandas 1.2，否则在读取 `xlsx` 文件时会出错。



如你所见，pandas 已正确识别了所有列的数据类型，包括 `transaction_date` 的日期格式。这使我们无需进一步准备即可处理数据。由于此示例特意设计得较为简单，我们可以继续创建一个名为 `sales_report_pandas.py` 的简短脚本，如 示例 7-1 所示。该脚本将读取两个目录中的所有 Excel 文件，汇总数据，并将汇总表写入一个新的 Excel 文件。你可以使用 VS Code 自行编写脚本，或从配套代码库中打开它。如果你自行创建，请确保将其放置在 `sales_data` 文件夹旁边——这样你无需调整任何文件路径即可运行脚本。

##### 示例 7-1. sales_report_pandas.py

```python
from pathlib import Path

import pandas as pd

# Directory of this file
this_dir = Path(__file__).resolve().parent 

# Read in all Excel files from all subfolders of sales_data
parts = []
for path in (this_dir / "sales_data").rglob("*.xls*"): 
    print(f'Reading {path.name}')
    part = pd.read_excel(path, index_col="transaction_id")
    parts.append(part)

# Combine the DataFrames from each file into a single DataFrame
# pandas takes care of properly aligning the columns
df = pd.concat(parts)

# Pivot each store into a column and sum up all transactions per date
pivot = pd.pivot_table(df,
                       index="transaction_date", columns="store",
                       values="amount", aggfunc="sum")

# Resample to end of month and assign an index name
summary = pivot.resample("M").sum()
summary.index.name = "Month"

# Write summary report to Excel file
summary.to_excel(this_dir / "sales_report_pandas.xlsx")
```

![1](img/#ch07.xhtml_co_excel_file_manipulation_with_pandas_CO1-1)

在本章之前，我使用字符串来指定文件路径。通过改用标准库 `pathlib` 模块中的 `Path` 类，你可以使用一套强大的工具：路径对象使你能够通过正斜杠连接各个部分来轻松构建路径，就像下面四行代码中使用 `this_dir / "sales_data"` 那样。这些路径跨平台工作，并允许你应用过滤器，如 `rglob`，将在下一点中解释。`__file__` 在运行时解析为源代码文件的路径——使用其 `parent` 将给你此文件所在目录的名称。我们在调用 `parent` 之前使用的 `resolve` 方法，会将路径转换为绝对路径。如果你从 Jupyter notebook 运行此脚本，则需要将此行替换为 `this_dir = Path(".").resolve()`，其中点代表当前目录。在大多数情况下，接受字符串形式路径的函数和类也接受路径对象。

![2](img/#ch07.xhtml_co_excel_file_manipulation_with_pandas_CO1-2)

从某个目录递归读取所有 Excel 文件的最简单方法是使用路径对象的 `rglob` 方法。`glob` 是 *globbing* 的缩写，指使用通配符进行路径名扩展。`?` 代表恰好一个字符，而 `*` 代表任意数量的字符（包括零个）。`rglob` 中的 *r* 表示 *递归* globbing，即它将在所有子目录中查找匹配的文件——相应地，`glob` 会忽略子目录。使用 `*.xls*` 作为 globbing 表达式可确保找到旧版和新版 Excel 文件，因为它同时匹配 `.xls` 和 `.xlsx`。通常，像这样稍微增强表达式是个好主意：`[!~$]*.xls*`。这会忽略临时 Excel 文件（其文件名以 `~$` 开头）。有关如何在 Python 中使用 globbing 的更多背景信息，请参阅 [Python 文档](https://docs.python.org/3/library/glob.html)。

运行脚本，例如通过单击 VS Code 右上角的播放按钮。脚本将需要一些时间完成，完成后，Excel 工作簿 `sales_report_pandas.xlsx` 将出现在与脚本相同的目录中。`Sheet1` 的内容应如 图 7-2 所示。仅用十行代码就得到这样的结果相当令人印象深刻——即使你需要调整第一列的宽度才能看到日期！

![pyfe 0702](img/pyfe_0702.png)

###### 图 7-2. sales_report_pandas.xlsx（原样，未调整任何列宽）

对于像这样简单的情况，pandas 提供了一个非常简单的解决方案来处理 Excel 文件。然而，我们可以做得更好——毕竟，一个标题、一些格式（包括列宽和一致的小数位数）以及一个图表不会有坏处。这正是我们将在下一章中通过直接使用 pandas 底层使用的写入库来处理的内容。不过，在此之前，让我们更详细地了解如何使用 pandas 读写 Excel 文件。

# 使用 pandas 读写 Excel 文件

该案例研究使用了 `read_excel` 和 `to_excel` 及其默认参数以保持简单。在本节中，我将向你展示使用 pandas 读写 Excel 文件时最常用的参数和选项。我们将从 `read_excel` 函数和 `ExcelFile` 类开始，然后查看 `to_excel` 方法和 `ExcelWriter` 类。在此过程中，我还将介绍 Python 的 `with` 语句。

## read_excel 函数和 ExcelFile 类

该案例研究使用了数据方便地位于第一个工作表单元格 `A1` 中的 Excel 工作簿。在现实中，你的 Excel 文件可能组织得没那么好。在这种情况下，pandas 提供了参数来微调读取过程。对于接下来的几个示例，我们将使用你可以在配套代码库的 `xl` 文件夹中找到的 `stores.xlsx` 文件。第一个工作表如 图 7-3 所示。

![pyfe 0703](img/pyfe_0703.png)

###### 图 7-3. stores.xlsx 的第一个工作表

通过使用参数 `sheet_name`、`skiprows` 和 `usecols`，我们可以告诉 pandas 我们想要读取的单元格范围。通常，运行 `info` 方法查看返回 DataFrame 的数据类型是个好主意：

```python
In [3]: df = pd.read_excel("xl/stores.xlsx",
                           sheet_name="2019", skiprows=1, usecols="B:F")
        df
```

```
Out[3]:            Store  Employees    Manager      Since Flagship
        0       New York         10      Sarah 2018-07-20    False
        1  San Francisco         12     Neriah 2019-11-02  MISSING
        2        Chicago          4    Katelin 2020-01-31      NaN
        3         Boston          5  Georgiana 2017-04-01     True
        4  Washington DC          3       Evan        NaT    False
        5      Las Vegas         11       Paul 2020-01-06    False
```

```python
In [4]: df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6 entries, 0 to 5
Data columns (total 5 columns):
 #   Column     Non-Null Count  Dtype
---  ------     --------------  -----
 0   Store      6 non-null      object
 1   Employees  6 non-null      int64
 2   Manager    6 non-null      object
 3   Since      5 non-null      datetime64[ns]
 4   Flagship   5 non-null      object
dtypes: datetime64ns, int64(1), object(3)
memory usage: 368.0+ bytes
```

除了 `Flagship` 列外，一切看起来都很好——其数据类型应为 `bool` 而不是 `object`。为了解决这个问题，我们可以提供一个转换函数来处理该列中的问题单元格（我们本可以提供一个 lambda 表达式，而不是编写 `fix_missing` 函数）：

```python
In [5]: def fix_missing(x):
            return False if x in ["", "MISSING"] else x
```

```python
In [6]: df = pd.read_excel("xl/stores.xlsx",
                           sheet_name="2019", skiprows=1, usecols="B:F",
                           converters={"Flagship": fix_missing})
        df
```



# 使用 pandas 读取 Excel 文件

`Out[6]:            Store  Employees    Manager      Since  Flagship
        0       New York         10      Sarah 2018-07-20     False
        1  San Francisco         12     Neriah 2019-11-02     False
        2        Chicago          4    Katelin 2020-01-31     False
        3         Boston          5  Georgiana 2017-04-01      True
        4  Washington DC          3       Evan        NaT     False
        5      Las Vegas         11       Paul 2020-01-06     False`

```
In [7]: # Flagship 列现在的数据类型是 "bool"
        df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6 entries, 0 to 5
Data columns (total 5 columns):
 #   Column     Non-Null Count  Dtype
---  ------     --------------  -----
 0   Store      6 non-null      object
 1   Employees  6 non-null      int64
 2   Manager    6 non-null      object
 3   Since      5 non-null      datetime64[ns]
 4   Flagship   6 non-null      bool
dtypes: bool(1), datetime64ns, int64(1), object(2)
memory usage: 326.0+ bytes
```

`read_excel` 函数也接受一个工作表名称的列表。在这种情况下，它返回一个字典，其中 DataFrame 作为值，工作表名称作为键。要读取所有工作表，你需要提供 `sheet_name=None`。另外，请注意我使用 `usecols` 的方式略有不同，这里提供的是表格的列名：

```
In [8]: sheets = pd.read_excel("xl/stores.xlsx", sheet_name=["2019", "2020"],
                               skiprows=1, usecols=["Store", "Employees"])
        sheets["2019"].head(2)
```

```
Out[8]:            Store  Employees
        0       New York         10
        1  San Francisco         12
```

如果源文件没有列标题，请设置 `header=None` 并通过 `names` 提供列名。请注意，`sheet_name` 也接受工作表索引：

```
In [9]: df = pd.read_excel("xl/stores.xlsx", sheet_name=0,
                           skiprows=2, skipfooter=3,
                           usecols="B:C,F", header=None,
                           names=["Branch", "Employee_Count", "Is_Flagship"])
        df
```

```
Out[9]:           Branch  Employee_Count Is_Flagship
        0       New York              10       False
        1  San Francisco              12     MISSING
        2        Chicago               4         NaN
```

要处理 `NaN` 值，请结合使用 `na_values` 和 `keep_default_na`。下一个示例告诉 pandas 只将包含 `MISSING` 这个词的单元格解释为 `NaN`，而不解释其他任何内容：

```
In [10]: df = pd.read_excel("xl/stores.xlsx", sheet_name="2019",
                            skiprows=1, usecols="B,C,F", skipfooter=2,
                            na_values="MISSING", keep_default_na=False)
         df
```

```
Out[10]:            Store  Employees Flagship
         0       New York         10    False
         1  San Francisco         12      NaN
         2        Chicago          4
         3         Boston          5     True
```

pandas 提供了一种使用 `ExcelFile` 类读取 Excel 文件的替代方法。这主要在你想从旧版 `xls` 格式的文件中读取多个工作表时有所不同：在这种情况下，使用 `ExcelFile` 会更快，因为它可以防止 pandas 多次读取整个文件。`ExcelFile` 可以用作上下文管理器（参见侧边栏），以便文件能被正确关闭。

让我们看看 `ExcelFile` 类的实际应用：

```
In [13]: with pd.ExcelFile("xl/stores.xls") as f:
             df1 = pd.read_excel(f, "2019", skiprows=1, usecols="B:F", nrows=2)
             df2 = pd.read_excel(f, "2020", skiprows=1, usecols="B:F", nrows=2)

         df1
```

```
Out[13]:            Store  Employees Manager      Since Flagship
         0       New York         10   Sarah 2018-07-20    False
         1  San Francisco         12  Neriah 2019-11-02  MISSING
```

`ExcelFile` 还允许你访问所有工作表的名称：

```
In [14]: stores = pd.ExcelFile("xl/stores.xlsx")
         stores.sheet_names
```

```
Out[14]: ['2019', '2020', '2019-2020']
```

最后，pandas 允许你从 URL 读取 Excel 文件，类似于我们在第 5 章中处理 CSV 文件的方式。让我们直接从配套仓库读取它：

```
In [15]: url = ("https://raw.githubusercontent.com/fzumstein/"
                "python-for-excel/1st-edition/xl/stores.xlsx")
         pd.read_excel(url, skiprows=1, usecols="B:E", nrows=2)
```

```
Out[15]:            Store  Employees Manager      Since
         0       New York         10   Sarah 2018-07-20
         1  San Francisco         12  Neriah 2019-11-02
```

# 通过 pandas 读取 xlsb 文件

如果你使用的 pandas 版本低于 1.3，读取 `xlsb` 文件需要你在 `read_excel` 函数或 `ExcelFile` 类中明确指定引擎：

```
pd.read_excel("xl/stores.xlsb", engine="pyxlsb")
```

但这需要安装 `pyxlsb` 包，因为它不是 Anaconda 的一部分——我们将在下一章讨论这个以及其他引擎。

总结一下，表 7-1 向你展示了最常用的 `read_excel` 参数。你可以在[官方文档](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html#pandas.read_excel)中找到完整列表。

## 表 7-1. read_excel 的选定参数

| 参数 | 描述 |
| --- | --- |
| `sheet_name` | 除了提供工作表名称，你也可以提供工作表的索引（从零开始），例如 `sheet_name=0`。如果你设置 `sheet_name=None`，pandas 将读取整个工作簿并返回一个格式为 `{"sheetname": df}` 的字典。要读取选定的工作表，请提供一个包含工作表名称或索引的列表。 |
| `skiprows` | 这允许你跳过指定数量的行。 |
| `usecols` | 如果 Excel 文件包含列标题的名称，请将它们作为列表提供以选择列，例如 `["Store", "Employees"]`。或者，它也可以是列索引的列表（例如 `[1, 2]`）或 Excel 列名的字符串（不是列表！），包括范围，例如 `"B:D,G"`。你也可以提供一个函数：例如，要只包含以 `Manager` 开头的列，请使用：`usecols=lambda x: x.startswith("Manager")`。 |
| `nrows` | 你想要读取的行数。 |
| `index_col` | 指示哪一列应作为索引，接受列名或索引，例如 `index_col=0`。如果你提供一个包含多列的列表，将创建一个分层索引。 |
| `header` | 如果你设置 `header=None`，将分配默认的整数标题，除非你通过 `names` 参数提供了所需的名称。如果你提供一个索引列表，将创建分层列标题。 |
| `names` | 以列表形式提供你所需的列名。 |
| `na_values` | pandas 默认将以下单元格值解释为 `NaN`（我在第 5 章中介绍了 `NaN`）：空单元格、`#NA`、`NA`、`null`、`#N/A`、`N/A`、`NaN`、`n/a`、`-NaN`、`1.#IND`、`nan`、`#N/A N/A`、`-1.#QNAN`、`-nan`、`NULL`、`-1.#IND`、`<NA>`、`1.#QNAN`。如果你想向该列表添加一个或多个值，请通过 `na_values` 提供它们。 |
| `keep_default_na` | 如果你想忽略 pandas 默认解释为 `NaN` 的值，请设置 `keep_default_na=False`。 |
| `convert_float` | Excel 在内部将所有数字存储为浮点数，默认情况下，pandas 会将没有有效小数的数字转换为整数。如果你想改变这种行为，请设置 `convert_float=False`（这可能会快一点）。 |
| `converters` | 允许你为每列提供一个函数来转换其值。例如，要将某一列的文本转换为大写，请使用 `converters={"column_name": lambda x: x.upper()}`。 |

关于使用 pandas 读取 Excel 文件的内容就到这里——现在让我们转换视角，在下一节学习写入 Excel 文件！

## to_excel 方法和 ExcelWriter 类



使用 pandas 写入 Excel 文件最简单的方法是调用 DataFrame 的 `to_excel` 方法。该方法允许你指定要将 DataFrame 写入哪个工作表的哪个单元格。你还可以决定是否包含列标题和 DataFrame 的索引，以及如何处理像 `np.nan` 和 `np.inf` 这类在 Excel 中没有等效表示的数据类型。让我们从创建一个包含不同数据类型的 DataFrame 开始，并使用其 `to_excel` 方法：

```
In [16]: import numpy as np
         import datetime as dt
```

```
In [17]: data=[[dt.datetime(2020,1,1, 10, 13), 2.222, 1, True],
               [dt.datetime(2020,1,2), np.nan, 2, False],
               [dt.datetime(2020,1,2), np.inf, 3, True]]
         df = pd.DataFrame(data=data,
                           columns=["Dates", "Floats", "Integers", "Booleans"])
         df.index.name="index"
         df
```

```
Out[17]:                     Dates  Floats  Integers  Booleans
         index
         0     2020-01-01 10:13:00   2.222         1      True
         1     2020-01-02 00:00:00     NaN         2     False
         2     2020-01-02 00:00:00     inf         3      True
```

```
In [18]: df.to_excel("written_with_pandas.xlsx", sheet_name="Output",
                     startrow=1, startcol=1, index=True, header=True,
                     na_rep="<NA>", inf_rep="<INF>")
```

运行 `to_excel` 命令将创建如 图 7-4 所示的 Excel 文件（你需要将 `C` 列加宽才能正确查看日期）：

![pyfe 0704](img/pyfe_0704.png)

###### 图 7-4. written_with_pandas.xlsx

如果你想将多个 DataFrame 写入相同或不同的工作表，你需要使用 `ExcelWriter` 类。以下示例将同一个 DataFrame 写入 `Sheet1` 的两个不同位置，再写入 `Sheet2` 一次：

```
In [19]: with pd.ExcelWriter("written_with_pandas2.xlsx") as writer:
             df.to_excel(writer, sheet_name="Sheet1", startrow=1, startcol=1)
             df.to_excel(writer, sheet_name="Sheet1", startrow=10, startcol=1)
             df.to_excel(writer, sheet_name="Sheet2")
```

由于我们将 `ExcelWriter` 类用作上下文管理器，当退出上下文管理器（即缩进结束）时，文件会自动写入磁盘。否则，你需要显式调用 `writer.save()`。关于 `to_excel` 接受的最常用参数摘要，请参阅 表 7-2。你可以在[官方文档](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html#pandas.read_excel)中找到完整的参数列表。

表 7-2. `to_excel` 的部分参数

| 参数 | 描述 |
| --- | --- |
| `sheet_name` | 要写入的工作表名称。 |
| `startrow` 和 `startcol` | `startrow` 是 DataFrame 将被写入的第一行，`startcol` 是第一列。这使用从零开始的索引，因此如果你想将 DataFrame 写入单元格 `B3`，请使用 `startrow=2` 和 `startcol=1`。 |
| `index` 和 `header` | 如果你想隐藏索引和/或标题，请分别将它们设置为 `index=False` 和 `header=False`。 |
| `na_rep` 和 `inf_rep` | 默认情况下，`np.nan` 将被转换为空单元格，而 `np.inf`（NumPy 的无穷大表示）将被转换为字符串 `inf`。提供值可以改变此行为。 |
| `freeze_panes` | 通过提供一个元组来冻结前几行和列：例如 `(2, 1)` 将冻结前两行和第一列。 |

正如你所看到的，使用 pandas 读写简单的 Excel 文件效果很好。但也存在一些限制——让我们看看是哪些！

# 使用 pandas 处理 Excel 文件时的限制

使用 pandas 接口读写 Excel 文件在简单情况下效果很好，但也存在限制：

*   将 DataFrame 写入文件时，无法包含标题或图表。
*   无法更改 Excel 中标题和索引的默认格式。
*   读取文件时，pandas 会自动将包含 `#REF!` 或 `#NUM!` 等错误的单元格转换为 `NaN`，使得无法在电子表格中搜索特定错误。
*   处理大型 Excel 文件可能需要额外的设置，而直接使用读取器和写入器包会更容易控制，我们将在下一章中看到。

# 结论

pandas 的优点在于它提供了一个一致的接口来处理所有支持的 Excel 文件格式，无论是 `xls`、`xlsx`、`xlsm` 还是 `xlsb`。这使得我们能够轻松地读取一个 Excel 文件目录、汇总数据并将摘要转储到 Excel 报告中——仅需十行代码。

然而，pandas 本身并不做繁重的工作：在底层，它选择一个读取器或写入器包来完成任务。在下一章中，我将向你展示 pandas 使用哪些读取器和写入器包，以及如何直接使用它们或与 pandas 结合使用。

# 第 8 章. 使用读取器和写入器包操作 Excel 文件

本章将向你介绍 OpenPyXL、XlsxWriter、pyxlsb、xlrd 和 xlwt：这些是能够读写 Excel 文件的包，当你调用 `read_excel` 或 `to_excel` 函数时，pandas 在底层会使用它们。直接使用读取器和写入器包可以让你创建更复杂的 Excel 报告，并微调读取过程。此外，如果你在一个项目中只需要读写 Excel 而不需要 pandas 的其他功能，安装完整的 NumPy/pandas 栈可能有些大材小用。本章将从学习何时使用哪个包以及它们的语法如何工作开始，然后探讨一些高级主题，包括如何处理大型 Excel 文件以及如何将 pandas 与读取器和写入器包结合使用以改进 DataFrame 的样式。最后，我们将重新拾起上一章开头的案例研究，通过格式化表格和添加图表来增强 Excel 报告。与上一章一样，本章不需要安装 Excel，这意味着所有代码示例都可以在 Windows、macOS 和 Linux 上运行。

# 读取器和写入器包

读取器和写入器的格局可能有点令人眼花缭乱：在本节中，我们将介绍不少于六个包，因为几乎每种 Excel 文件类型都需要不同的包。每个包使用不同的语法，且通常与原始 Excel 对象模型有显著差异，这并没有让事情变得更容易——我将在下一章中更多地讨论 Excel 对象模型。这意味着即使你是一个经验丰富的 VBA 开发人员，也很可能需要查阅大量命令。本节首先概述何时需要哪个包，然后介绍一个辅助模块，使使用这些包变得稍微容易一些。之后，它将以食谱风格介绍每个包，你可以在其中查找最常用命令的工作方式。

## 何时使用哪个包

本节介绍以下六个用于读取、写入和编辑 Excel 文件的包：

*   [OpenPyXL](https://openpyxl.readthedocs.io)
*   [XlsxWriter](https://xlsxwriter.readthedocs.io)
*   [pyxlsb](https://github.com/willtrnr/pyxlsb)
*   [xlrd](https://xlrd.readthedocs.io)
*   [xlwt](https://xlwt.readthedocs.io)
*   [xlutils](https://xlutils.readthedocs.io)

要了解哪个包能做什么，请参阅 表 8-1。例如，要读取 `xlsx` 文件格式，你必须使用 OpenPyXL 包：

表 8-1. 何时使用哪个包

| Excel 文件格式 | 读取 | 写入 | 编辑 |
| --- | --- | --- | --- |
| `xlsx` | OpenPyXL | OpenPyXL, XlsxWriter | OpenPyXL |
| `xlsm` | OpenPyXL | OpenPyXL, XlsxWriter | OpenPyXL |
| `xltx`, `xltm` | OpenPyXL | OpenPyXL | OpenPyXL |
| `xlsb` | pyxlsb | - | - |



| `xls`, `xlt` | xlrd | xlwt | xlutils |

如果你想写入`xlsx`或`xlsm`文件，你需要在 OpenPyXL 和 XlsxWriter 之间做出选择。这两个包的功能相似，但每个包可能拥有一些对方没有的独特功能。由于这两个库都在积极开发中，这种差异也在不断变化。以下是它们主要区别的高层概述：

*   OpenPyXL 可以读取、写入和编辑，而 XlsxWriter 只能写入。

*   OpenPyXL 更容易生成带有 VBA 宏的 Excel 文件。

*   XlsxWriter 的文档更完善。

*   XlsxWriter 通常比 OpenPyXL 更快，但根据你所写工作簿的大小，差异可能并不显著。

# xlwings 在哪里？

如果你想知道 xlwings 在表表 8-1 中的位置，那么答案是*无处不在*或*无处可寻*，这取决于你的用例：与本章中的任何包不同，xlwings 依赖于 Excel 应用程序，而这通常不可用，例如，如果你需要在 Linux 上运行脚本。另一方面，如果你愿意在 Windows 或 macOS 上运行脚本，并且可以访问 Excel 安装，那么 xlwings 确实可以作为本章所有包的替代品。由于对 Excel 的依赖是 xlwings 与所有其他 Excel 包之间的一个根本区别，我将在本书第四部分的下一章中介绍 xlwings。

pandas 会使用它能找到的写入包，如果你同时安装了 OpenPyXL 和 XlsxWriter，默认使用的是 XlsxWriter。如果你想选择 pandas 使用哪个包，请在`read_excel`或`to_excel`函数，或`ExcelFile`和`ExcelWriter`类中分别指定`engine`参数。引擎是包名的小写形式，因此要使用 OpenPyXL 而不是 XlsxWriter 写入文件，请运行以下代码：

```
df.to_excel("filename.xlsx", engine="openpyxl")
```

一旦你知道需要哪个包，第二个挑战就在等着你了：大多数这些包都需要你编写相当多的代码来读取或写入一系列单元格，而且每个包使用不同的语法。为了让你的生活更轻松，我创建了一个辅助模块，接下来将介绍它。

## excel.py 模块

我创建了`excel.py`模块，以便在使用读取器和写入器包时让你的生活更轻松，因为它处理了以下问题：

包切换

切换读取器或写入器包是一个相对常见的场景。例如，Excel 文件往往会随着时间的推移而增大，许多用户通过将文件格式从`xlsx`切换到`xlsb`来应对，因为这可以显著减小文件大小。在这种情况下，你将不得不从 OpenPyXL 切换到 pyxlsb。这迫使你重写 OpenPyXL 代码以反映 pyxlsb 的语法。

数据类型转换

这与上一点相关：切换包时，你不仅需要调整代码的语法，还需要注意这些包对相同单元格内容返回的不同数据类型。例如，OpenPyXL 对空单元格返回`None`，而 xlrd 返回空字符串。

单元格循环

读取器和写入器包是*底层*包：这意味着它们缺少可以让你轻松处理常见任务的便捷函数。例如，大多数包要求你循环遍历你要读取或写入的每一个单元格。

你可以在配套仓库中找到`excel.py`模块，我们将在接下来的部分中使用它，但作为预览，以下是读取和写入值的语法：

```
import excel
values = excel.read(sheet_object, first_cell="A1", last_cell=None)
excel.write(sheet_object, values, first_cell="A1")
```

`read`函数接受来自以下包之一的`sheet`对象：xlrd、openpyxl 或 pyxlsb。它还接受可选参数`first_cell`和`last_cell`。它们可以以`A1`表示法提供，也可以作为 Excel 基于 1 的索引的行-列元组提供：`(1, 1)`。`first_cell`的默认值是`A1`，而`last_cell`的默认值是已用范围的右下角。因此，如果你只提供工作表对象，它将读取整个工作表。`write`函数的工作方式类似：它期望一个来自 xlwt、openpyxl 或 xlsxwriter 的工作表对象，以及嵌套列表形式的值和一个可选的`first_cell`，该参数标记嵌套列表将被写入的左上角。`excel.py`模块还统一了数据类型转换，如表 8-2 所示。

表 8-2\. 数据类型转换

| Excel 表示 | Python 数据类型 |

| --- | --- |

| 空单元格 | `None` |

| 日期格式的单元格 | `datetime.datetime`（pyxlsb 除外） |

| 布尔值的单元格 | `bool` |

| 错误的单元格 | `str`（错误消息） |

| 字符串 | `str` |

| 浮点数 | `float`或`int` |

有了`excel.py`模块，我们现在准备好深入研究这些包了：接下来的四个部分是关于 OpenPyXL、XlsxWriter、pyxlsb 和 xlrd/xlwt/xlutils 的。它们遵循食谱风格，让你可以快速上手每个包。我建议你不要按顺序阅读，而是根据表 8-1 选择你需要的包，然后直接跳转到相应的部分。

# with 语句

我们将在本章的各种场合使用`with`语句。如果你需要复习，请查看第 7 章中的侧边栏"上下文管理器和 with 语句"。

## OpenPyXL

OpenPyXL 是本节中唯一既能读取又能写入 Excel 文件的包。你甚至可以用它来编辑 Excel 文件——尽管只能编辑简单的文件。让我们从了解读取是如何工作的开始！

### 使用 OpenPyXL 读取

以下示例代码向你展示了使用 OpenPyXL 读取 Excel 文件时执行常见任务的方法。要获取单元格值，你需要使用`data_only=True`打开工作簿。默认值为`False`，这将返回单元格的公式：

```
In [1]: import pandas as pd
        import openpyxl
        import excel
        import datetime as dt
```

```
In [2]: # 打开工作簿以读取单元格值。
        # 加载数据后文件会自动关闭。
        book = openpyxl.load_workbook("xl/stores.xlsx", data_only=True)
```

```
In [3]: # 通过名称或索引（基于 0）获取工作表对象
        sheet = book["2019"]
        sheet = book.worksheets[0]
```

```
In [4]: # 获取所有工作表名称的列表
        book.sheetnames
```

```
Out[4]: ['2019', '2020', '2019-2020']
```

```
In [5]: # 循环遍历工作表对象。
        # openpyxl 使用"title"而不是"name"。
        for i in book.worksheets:
            print(i.title)
```

```
2019
2020
2019-2020
```

```
In [6]: # 获取维度，
        # 即工作表的已用范围
        sheet.max_row, sheet.max_column
```

```
Out[6]: (8, 6)
```

```
In [7]: # 使用"A1"表示法和单元格索引（基于 1）读取单个单元格的值
        sheet["B6"].value
        sheet.cell(row=6, column=2).value
```

```
Out[7]: 'Boston'
```

```
In [8]: # 使用我们的 excel 模块读取一系列单元格值
        data = excel.read(book["2019"], (2, 2), (8, 6))
        data[:2]  # 打印前两行
```

```
Out[8]: [['Store', 'Employees', 'Manager', 'Since', 'Flagship'],
         ['New York', 10, 'Sarah', datetime.datetime(2018, 7, 20, 0, 0), False]]
```

### 使用 OpenPyXL 写入

OpenPyXL 在内存中构建 Excel 文件，并在你调用`save`方法时写出文件。以下代码生成如图 8-1 所示的文件：



# OpenPyXL 与 XlsxWriter

## 使用 OpenPyXL 创建工作簿

```python
In [9]: import openpyxl
        from openpyxl.drawing.image import Image
        from openpyxl.chart import BarChart, Reference
        from openpyxl.styles import Font, colors
        from openpyxl.styles.borders import Border, Side
        from openpyxl.styles.alignment import Alignment
        from openpyxl.styles.fills import PatternFill
        import excel
```

```python
In [10]: # 实例化一个工作簿
         book = openpyxl.Workbook()

         # 获取第一个工作表并为其命名
         sheet = book.active
         sheet.title = "Sheet1"

         # 使用 A1 表示法和单元格索引（从 1 开始）写入单个单元格
         sheet["A1"].value = "Hello 1"
         sheet.cell(row=2, column=1, value="Hello 2")

         # 格式化：填充颜色、对齐方式、边框和字体
         font_format = Font(color="FF0000", bold=True)
         thin = Side(border_style="thin", color="FF0000")
         sheet["A3"].value = "Hello 3"
         sheet["A3"].font = font_format
         sheet["A3"].border = Border(top=thin, left=thin,
                                     right=thin, bottom=thin)
         sheet["A3"].alignment = Alignment(horizontal="center")
         sheet["A3"].fill = PatternFill(fgColor="FFFF00", fill_type="solid")

         # 数字格式化（使用 Excel 的格式化字符串）
         sheet["A4"].value = 3.3333
         sheet["A4"].number_format = "0.00"

         # 日期格式化（使用 Excel 的格式化字符串）
         sheet["A5"].value = dt.date(2016, 10, 13)
         sheet["A5"].number_format = "mm/dd/yy"

         # 公式：你必须使用公式的英文名称，并以逗号作为分隔符
         sheet["A6"].value = "=SUM(A4, 2)"

         # 图片
         sheet.add_image(Image("images/python.png"), "C1")

         # 二维列表（我们使用自己的 excel 模块）
         data = [[None, "North", "South"],
                 ["Last Year", 2, 5],
                 ["This Year", 3, 6]]
         excel.write(sheet, data, "A10")

         # 图表
         chart = BarChart()
         chart.type = "col"
         chart.title = "Sales Per Region"
         chart.x_axis.title = "Regions"
         chart.y_axis.title = "Sales"
         chart_data = Reference(sheet, min_row=11, min_col=1,
                                max_row=12, max_col=3)
         chart_categories = Reference(sheet, min_row=10, min_col=2,
                                      max_row=10, max_col=3)
         # from_rows 解释数据的方式与你在 Excel 中手动添加图表时相同
         chart.add_data(chart_data, titles_from_data=True, from_rows=True)
         chart.set_categories(chart_categories)
         sheet.add_chart(chart, "A15")

         # 保存工作簿会在磁盘上创建文件
         book.save("openpyxl.xlsx")
```

## 创建模板文件

如果你想写入一个 Excel 模板文件，你需要在保存之前将 `template` 属性设置为 `True`：

```python
In [11]: book = openpyxl.Workbook()
         sheet = book.active
         sheet["A1"].value = "This is a template"
         book.template = True
         book.save("template.xltx")
```

## 颜色值的十六进制表示

正如你在代码中看到的，OpenPyXL 通过提供像 `FF0000` 这样的字符串来设置颜色。这个值由三个十六进制值（`FF`、`00` 和 `00`）组成，它们对应于所需颜色的红/绿/蓝值。十六进制代表 *十六进制*，它使用十六进制基数来表示数字，而不是我们标准十进制系统使用的十进制基数。

### 查找颜色的十六进制值

要在 Excel 中查找所需颜色的十六进制值，请单击用于更改单元格填充颜色的油漆下拉菜单，然后选择 `更多颜色`。现在选择你的颜色，并从菜单中读取其十六进制值。

![pyfe 0801](img/pyfe_0801.png)

###### 图 8-1. 由 OpenPyXL 写入的文件 (`openpyxl.xlsx`)

## 使用 OpenPyXL 编辑文件

没有读取器/写入器包可以真正编辑 Excel 文件：实际上，OpenPyXL 读取文件时会理解所有内容，然后从头开始重新写入文件——包括你在其间所做的任何更改。这对于主要包含格式化单元格、数据和公式的简单 Excel 文件来说非常强大，但当你的电子表格中包含图表和其他更高级的内容时，它的功能就有限了，因为 OpenPyXL 会更改它们或完全丢弃它们。例如，截至 v3.0.5，OpenPyXL 会重命名图表并删除其标题。下面是一个简单的编辑示例：

```python
In [12]: # 读取 stores.xlsx 文件，更改一个单元格
         # 并将其存储在新的位置/名称下。
         book = openpyxl.load_workbook("xl/stores.xlsx")
         book["2019"]["A1"].value = "modified"
         book.save("stores_edited.xlsx")
```

### 编写包含宏的文件

如果你想写入一个 `xlsm` 文件，OpenPyXL 必须基于一个现有文件工作，你需要使用 `keep_vba` 参数设置为 `True` 来加载该文件：

```python
In [13]: book = openpyxl.load_workbook("xl/macro.xlsm", keep_vba=True)
         book["Sheet1"]["A1"].value = "Click the button!"
         book.save("macro_openpyxl.xlsm")
```

示例文件中的按钮调用了一个显示消息框的宏。OpenPyXL 覆盖的功能比我能在本节中介绍的要多得多，因此最好查看一下[官方文档](https://openpyxl.readthedocs.io/)。我们还将在本章末尾再次回顾上一章的案例研究时，看到更多功能。

## XlsxWriter

顾名思义，XlsxWriter 只能写入 Excel 文件。以下代码生成了与我们之前使用 OpenPyXL 生成的相同的工作簿，如图 8-1 所示。请注意，XlsxWriter 使用从零开始的单元格索引，而 OpenPyXL 使用从一开始的单元格索引——如果你在包之间切换，请确保考虑到这一点：

```python
In [14]: import datetime as dt
         import xlsxwriter
         import excel
```



```
# XlsxWriter、pyxlsb、xlrd、xlwt 和 xlutils

## XlsxWriter

In [15]: # 实例化一个工作簿
         book = xlsxwriter.Workbook("xlxswriter.xlsx")

         # 添加一个工作表并为其命名
         sheet = book.add_worksheet("Sheet1")

         # 使用 A1 表示法和单元格索引（从 0 开始）
         # 写入单个单元格
         sheet.write("A1", "Hello 1")
         sheet.write(1, 0, "Hello 2")

         # 格式化：填充颜色、对齐方式、边框和字体
         formatting = book.add_format({"font_color": "#FF0000",
                                       "bg_color": "#FFFF00",
                                       "bold": True, "align": "center",
                                       "border": 1, "border_color": "#FF0000"})
         sheet.write("A3", "Hello 3", formatting)

         # 数字格式化（使用 Excel 的格式字符串）
         number_format = book.add_format({"num_format": "0.00"})
         sheet.write("A4", 3.3333, number_format)

         # 日期格式化（使用 Excel 的格式字符串）
         date_format = book.add_format({"num_format": "mm/dd/yy"})
         sheet.write("A5", dt.date(2016, 10, 13), date_format)

         # 公式：你必须使用公式的英文名称，
         # 并以逗号作为分隔符
         sheet.write("A6", "=SUM(A4, 2)")

         # 图片
         sheet.insert_image(0, 2, "images/python.png")

         # 二维列表（我们使用自己的 excel 模块）
         data = [[None, "North", "South"],
                 ["Last Year", 2, 5],
                 ["This Year", 3, 6]]
         excel.write(sheet, data, "A10")

         # 图表：请参阅配套仓库中的文件 "sales_report_xlsxwriter.py"
         # 以了解如何使用索引而非单元格地址
         chart = book.add_chart({"type": "column"})
         chart.set_title({"name": "Sales per Region"})
         chart.add_series({"name": "=Sheet1!A11",
                           "categories": "=Sheet1!B10:C10",
                           "values": "=Sheet1!B11:C11"})
         chart.add_series({"name": "=Sheet1!A12",
                           "categories": "=Sheet1!B10:C10",
                           "values": "=Sheet1!B12:C12"})
         chart.set_x_axis({"name": "Regions"})
         chart.set_y_axis({"name": "Sales"})
         sheet.insert_chart("A15", chart)

         # 关闭工作簿会在磁盘上创建文件
         book.close()
```

与 OpenPyXL 相比，XlsxWriter 作为一个纯写入包，必须采用更复杂的方法来写入 `xlsm` 文件。首先，你需要在 Anaconda Prompt 中从现有的 Excel 文件中提取宏代码（示例使用了 `macro.xlsm` 文件，你可以在配套仓库的 `xl` 文件夹中找到它）：

### Windows

首先切换到 `xl` 目录，然后找到 Python 脚本的路径：

```
 (base)> cd C:\Users\username\python-for-excel\xl
(base)> where vba_extract.py
C:\Users\username\Anaconda3\Scripts\vba_extract.py
```

然后在以下命令中使用此路径：

```
 (base)> python C:\...\Anaconda3\Scripts\vba_extract.py macro.xlsm
```

### macOS

在 macOS 上，该命令作为可执行脚本提供，可以这样运行：

```
 (base)> cd /Users/username/python-for-excel/xl
(base)> vba_extract.py macro.xlsm
```

这会将文件 `vbaProject.bin` 保存到你运行命令的目录中。我也在配套仓库的 `xl` 文件夹中包含了提取的文件。我们在下面的示例中使用它来写入一个带有宏按钮的工作簿：

```
In [16]: book = xlsxwriter.Workbook("macro_xlxswriter.xlsm")
         sheet = book.add_worksheet("Sheet1")
         sheet.write("A1", "Click the button!")
         book.add_vba_project("xl/vbaProject.bin")
         sheet.insert_button("A3", {"macro": "Hello", "caption": "Button 1",
                                    "width": 130, "height": 35})
         book.close()
```

## pyxlsb

与其他读取库相比，pyxlsb 提供的功能较少，但它是读取二进制 `xlsb` 格式 Excel 文件的唯一选择。pyxlsb 不是 Anaconda 的一部分，因此如果你尚未安装，则需要安装它。目前它也无法通过 Conda 获得，因此请使用 pip 安装：

```
 (base)> pip install pyxlsb
```

你可以按如下方式读取工作表和单元格值：

```
In [17]: import pyxlsb
         import excel
```

```
In [18]: # 遍历工作表。使用 pyxlsb 时，工作簿
         # 和工作表对象可以用作上下文管理器。
         # book.sheets 返回的是工作表名称列表，而不是对象！
         # 要获取工作表对象，请改用 get_sheet()。
         with pyxlsb.open_workbook("xl/stores.xlsb") as book:
             for sheet_name in book.sheets:
                 with book.get_sheet(sheet_name) as sheet:
                     dim = sheet.dimension
                     print(f"Sheet '{sheet_name}' has "
                           f"{dim.h} rows and {dim.w} cols")
```

```
Sheet '2019' has 7 rows and 5 cols
Sheet '2020' has 7 rows and 5 cols
Sheet '2019-2020' has 20 rows and 5 cols
```

```
In [19]: # 使用我们的 excel 模块读取一系列单元格的值。
         # 除了 "2019"，你也可以使用其索引（从 1 开始）。
         with pyxlsb.open_workbook("xl/stores.xlsb") as book:
             with book.get_sheet("2019") as sheet:
                 data = excel.read(sheet, "B2")
         data[:2]  # 打印前两行
```

```
Out[19]: [['Store', 'Employees', 'Manager', 'Since', 'Flagship'],
          ['New York', 10.0, 'Sarah', 43301.0, False]]
```

pyxlsb 目前无法识别包含日期的单元格，因此你需要手动将日期格式单元格的值转换为 `datetime` 对象，如下所示：

```
In [20]: from pyxlsb import convert_date
         convert_date(data[1][3])
```

```
Out[20]: datetime.datetime(2018, 7, 20, 0, 0)
```

请记住，当你使用低于 1.3 版本的 pandas 读取 `xlsb` 文件格式时，需要明确指定引擎：

```
In [21]: df = pd.read_excel("xl/stores.xlsb", engine="pyxlsb")
```

## xlrd、xlwt 和 xlutils

xlrd、xlwt 和 xlutils 的组合为旧版 `xls` 格式提供了与 OpenPyXL 为 `xlsx` 格式提供的大致相同的功能：xlrd 读取，xlwt 写入，xlutils 编辑 `xls` 文件。这些包不再积极开发，但只要 `xls` 文件仍然存在，它们就可能仍然相关。xlutils 不是 Anaconda 的一部分，因此如果你尚未安装，请安装它：

```
 (base)> conda install xlutils
```

让我们从读取部分开始！

### 使用 xlrd 读取

以下示例代码向你展示如何使用 xlrd 从 Excel 工作簿中读取值：

```
In [22]: import xlrd
         import xlwt
         from xlwt.Utils import cell_to_rowcol2
         import xlutils
         import excel
```

```
In [23]: # 打开工作簿以读取单元格值。加载数据后
         # 文件会自动关闭。
         book = xlrd.open_workbook("xl/stores.xls")
```

```
In [24]: # 获取包含所有工作表名称的列表
         book.sheet_names()
```

```
Out[24]: ['2019', '2020', '2019-2020']
```

```
In [25]: # 遍历工作表对象
         for sheet in book.sheets():
             print(sheet.name)
```

```
2019
2020
2019-2020
```

```
In [26]: # 通过名称或索引（从 0 开始）获取工作表对象
         sheet = book.sheet_by_index(0)
         sheet = book.sheet_by_name("2019")
```

```
In [27]: # 维度
         sheet.nrows, sheet.ncols
```

```
Out[27]: (8, 6)
```

```
In [28]: # 使用 "A1" 表示法和单元格索引（从 0 开始）
         # 读取单个单元格的值。
         # "*" 将 cell_to_rowcol2 返回的元组
         # 解包为单独的参数。
         sheet.cell(*cell_to_rowcol2("B3")).value
         sheet.cell(2, 1).value
```

```
Out[28]: 'New York'
```



# 已用范围

与 OpenPyXL 和 pyxlsb 不同，xlrd 在使用 `sheet.nrows` 和 `sheet.ncols` 时，返回的是包含值的单元格的尺寸，而不是工作表的*已用范围*。Excel 返回的已用范围通常包含范围底部和右侧边界的空行和空列。例如，当你删除行的内容（通过按 `Delete` 键）而不是删除行本身（通过右键单击并选择 `Delete`）时，就可能发生这种情况。

## 使用 xlwt 写入

以下代码重现了我们之前使用 OpenPyXL 和 XlsxWriter 所完成的操作，如 图 8-1 所示。然而，xlwt 无法生成图表，并且仅支持 `bmp` 格式的图片：

```
In [30]: import xlwt
         from xlwt.Utils import cell_to_rowcol2
         import datetime as dt
         import excel
```

```
In [31]: # 实例化一个工作簿
         book = xlwt.Workbook()

         # 添加一个工作表并为其命名
         sheet = book.add_sheet("Sheet1")

         # 使用 A1 表示法和单元格索引（从 0 开始）
         # 写入单个单元格
         sheet.write(*cell_to_rowcol2("A1"), "Hello 1")
         sheet.write(r=1, c=0, label="Hello 2")

         # 格式化：填充颜色、对齐、边框和字体
         formatting = xlwt.easyxf("font: bold on, color red;"
                                  "align: horiz center;"
                                  "borders: top_color red, bottom_color red,"
                                           "right_color red, left_color red,"
                                           "left thin, right thin,"
                                           "top thin, bottom thin;"
                                  "pattern: pattern solid, fore_color yellow;")
         sheet.write(r=2, c=0, label="Hello 3", style=formatting)

         # 数字格式（使用 Excel 的格式字符串）
         number_format = xlwt.easyxf(num_format_str="0.00")
         sheet.write(3, 0, 3.3333, number_format)

         # 日期格式（使用 Excel 的格式字符串）
         date_format = xlwt.easyxf(num_format_str="mm/dd/yyyy")
         sheet.write(4, 0, dt.datetime(2012, 2, 3), date_format)

         # 公式：你必须使用公式的英文名称，
         # 并以逗号作为分隔符
         sheet.write(5, 0, xlwt.Formula("SUM(A4, 2)"))

         # 二维列表（我们使用自己的 excel 模块）
         data = [[None, "North", "South"],
                 ["Last Year", 2, 5],
                 ["This Year", 3, 6]]
         excel.write(sheet, data, "A10")

         # 图片（仅允许添加 bmp 格式）
         sheet.insert_bitmap("images/python.bmp", 0, 2)

         # 这会将文件写入磁盘
         book.save("xlwt.xls")
```

## 使用 xlutils 编辑

xlutils 充当 xlrd 和 xlwt 之间的桥梁。这明确表明这不是一个真正的编辑操作：电子表格通过 xlrd 读取（通过设置 `formatting_info=True`）包括格式，然后通过 xlwt 写出，包括在中间所做的更改：

```
In [32]: import xlutils.copy
```

```
In [33]: book = xlrd.open_workbook("xl/stores.xls", formatting_info=True)
         book = xlutils.copy.copy(book)
         book.get_sheet(0).write(0, 0, "changed!")
         book.save("stores_edited.xls")
```

至此，你已经知道如何以特定格式读写 Excel 工作簿。下一节将介绍一些高级主题，包括处理大型 Excel 文件以及结合使用 pandas 和读写器包。

# 高级读写器主题

如果你的文件比我们到目前为止在示例中使用的简单 Excel 文件更大、更复杂，依赖默认选项可能就不再足够好了。因此，本节首先介绍如何处理较大的文件。然后，我们将学习如何将 pandas 与读写器包结合使用：这将使你能够按照自己的方式设置 pandas DataFrame 的样式。最后，我们将运用本章所学的一切，使上一章案例研究中的 Excel 报告看起来更加专业。

## 处理大型 Excel 文件

处理大文件可能导致两个问题：读写过程可能很慢，或者你的计算机可能内存不足。通常，内存问题更令人担忧，因为它会导致程序崩溃。一个文件何时被视为*大*总是取决于你系统上的可用资源以及你对*慢*的定义。本节展示了各个包提供的优化技术，使你能够处理突破极限的 Excel 文件。我将首先介绍写入库的选项，然后是读取库的选项。在本节末尾，我将向你展示如何并行读取工作簿的工作表以减少处理时间。

### 使用 OpenPyXL 写入

使用 OpenPyXL 写入大文件时，请确保已安装 `lxml` 包，因为这会使写入过程更快。它包含在 Anaconda 中，因此你无需做任何操作。然而，关键选项是 `write_only=True` 标志，它确保内存消耗保持在较低水平。但是，它强制你使用 `append` 方法逐行写入，并且不再允许你写入单个单元格：

```
In [34]: book = openpyxl.Workbook(write_only=True)
         # 使用 write_only=True 时，book.active 不起作用
         sheet = book.create_sheet()
         # 这将生成一个包含 1000 x 200 个单元格的工作表
         for row in range(1000):
             sheet.append(list(range(200)))
         book.save("openpyxl_optimized.xlsx")
```

### 使用 XlsxWriter 写入

XlsxWriter 有一个类似于 OpenPyXL 的选项，称为 `constant_memory`。它也强制你顺序写入行。你可以通过提供一个 `options` 字典来启用该选项，如下所示：

```
In [35]: book = xlsxwriter.Workbook("xlsxwriter_optimized.xlsx",
                                    options={"constant_memory": True})
         sheet = book.add_worksheet()
         # 这将生成一个包含 1000 x 200 个单元格的工作表
         for row in range(1000):
             sheet.write_row(row , 0, list(range(200)))
         book.close()
```

### 使用 xlrd 读取

读取旧版 `xls` 格式的大文件时，xlrd 允许你按需加载工作表，如下所示：

```
In [36]: with xlrd.open_workbook("xl/stores.xls", on_demand=True) as book:
             sheet = book.sheet_by_index(0)  # 仅加载第一个工作表
```

如果你不使用我们这里使用的工作簿作为上下文管理器，你需要手动调用 `book.release_resources()` 来正确关闭工作簿。要在 pandas 中使用 xlrd 的此模式，请按如下方式使用：

```
In [37]: with xlrd.open_workbook("xl/stores.xls", on_demand=True) as book:
             with pd.ExcelFile(book, engine="xlrd") as f:
                 df = pd.read_excel(f, sheet_name=0)
```

### 使用 OpenPyXL 读取

为了在使用 OpenPyXL 读取大 Excel 文件时控制内存，你应该使用 `read_only=True` 加载工作簿。由于 OpenPyXL 不支持 `with` 语句，你需要确保在完成后关闭文件。如果你的文件包含指向外部工作簿的链接，你可能还需要使用 `keep_links=False` 使其更快。`keep_links` 确保保留对外部工作簿的引用，如果你只对读取工作簿的值感兴趣，这可能会不必要地减慢该过程：



```
In [38]: book = openpyxl.load_workbook("xl/big.xlsx",
                                       data_only=True, read_only=True,
                                       keep_links=False)
         # 在此处执行所需的读取操作
         book.close()  # 使用 read_only=True 时必须关闭
```

### 并行读取工作表

当你使用 pandas 的 `read_excel` 函数读取大型工作簿中的多个工作表时，你会发现这需要很长时间（我们稍后会看到一个具体例子）。原因是 pandas 按顺序读取工作表，即一个接一个地读取。为了加快速度，你可以并行读取工作表。虽然由于文件内部结构的原因，没有简单的方法来并行化工作簿的写入，但并行读取多个工作表则简单得多。然而，由于并行化是一个高级主题，我在 Python 入门部分没有涉及，这里也不会详细展开。

在 Python 中，如果你想利用每台现代计算机都有的多个 CPU 核心，你需要使用标准库中的 `multiprocessing` 包。这将生成多个 Python 解释器（通常每个 CPU 核心一个），它们并行处理任务。你不再是一个接一个地处理工作表，而是一个 Python 解释器处理第一个工作表，同时第二个 Python 解释器处理第二个工作表，以此类推。然而，每个额外的 Python 解释器都需要一些启动时间并占用额外的内存，因此如果你处理的是小文件，并行化读取过程很可能会比顺序读取更慢，而不是更快。对于包含多个大工作表的大文件，`multiprocessing` 可以显著加快处理速度——当然，前提是你的系统有足够的内存来处理工作负载。如果你像第 2 章所示那样在 Binder 上运行 Jupyter notebook，你将没有足够的内存，因此并行化版本会运行得更慢。在配套代码仓库中，你会找到 `parallel_pandas.py`，这是一个使用 OpenPyXL 作为引擎并行读取工作表的简单实现。它使用起来很简单，所以你不需要了解任何关于 `multiprocessing` 的知识：

```
import parallel_pandas
parallel_pandas.read_excel(filename, sheet_name=None)
```

默认情况下，它会读取所有工作表，但你可以提供一个要处理的工作表名称列表。与 pandas 类似，该函数返回一个字典，形式如下：`{"sheetname": df}`，即键是工作表名称，值是 DataFrame。

让我们看看并行化版本读取配套代码仓库 `xl` 文件夹中的 `big.xlsx` 文件快了多少：

```
In [39]: %%time
         data = pd.read_excel("xl/big.xlsx",
                              sheet_name=None, engine="openpyxl")
```

```
Wall time: 49.5 s
```

```
In [40]: %%time
         import parallel_pandas
         data = parallel_pandas.read_excel("xl/big.xlsx", sheet_name=None)
```

```
Wall time: 12.1 s
```

要获取代表 `Sheet1` 的 DataFrame，在这两种情况下你都会写 `data["Sheet1"]`。查看两个示例的运行时间，你会看到在这个特定的工作簿上，在我这台拥有 6 个 CPU 核心的笔记本电脑上，并行化版本比 `pd.read_excel` 快了好几倍。如果你想让它更快，可以直接并行化 OpenPyXL：你也会在配套代码仓库中找到相应的实现（`parallel_openpyxl.py`），以及一个用于并行读取旧版 `xls` 格式的 `xlrd` 实现（`parallel_xlrd.py`）。直接使用底层包而不是 pandas，可以让你跳过转换为 DataFrame 的步骤，或者只应用你需要的清理步骤，这很可能会帮助你加快速度——如果这是你最关心的问题。

既然你知道了如何处理大文件，让我们继续前进，看看如何将 pandas 和底层包结合起来，以改进将 DataFrame 写入 Excel 文件时的默认格式！

# 在 Excel 中格式化 DataFrame

要按照我们想要的方式格式化 Excel 中的 DataFrame，我们可以编写结合使用 pandas 和 OpenPyXL 或 XlsxWriter 的代码。我们将首先使用这种组合为导出的 DataFrame 添加标题。然后，我们将在结束本节之前格式化 DataFrame 的标题和索引，并格式化 DataFrame 的数据部分。结合使用 pandas 和 OpenPyXL 进行读取有时也很有用，所以让我们从这个开始：

```
In [41]: with pd.ExcelFile("xl/stores.xlsx", engine="openpyxl") as xlfile:
             # 读取一个 DataFrame
             df = pd.read_excel(xlfile, sheet_name="2020")

             # 获取 OpenPyXL 工作簿对象
             book = xlfile.book

             # 从这里开始，是 OpenPyXL 代码
             sheet = book["2019"]
             value = sheet["B3"].value  # 读取单个值
```

写入工作簿时，工作方式类似：

```
In [42]: with pd.ExcelWriter("pandas_and_openpyxl.xlsx",
                             engine="openpyxl") as writer:
             df = pd.DataFrame({"col1": [1, 2, 3, 4], "col2": [5, 6, 7, 8]})
             # 写入一个 DataFrame
             df.to_excel(writer, "Sheet1", startrow=4, startcol=2)

             # 获取 OpenPyXL 工作簿和工作表对象
             book = writer.book
             sheet = writer.sheets["Sheet1"]

             # 从这里开始，是 OpenPyXL 代码
             sheet["A1"].value = "This is a Title"  # 写入单个单元格值
```

这些示例使用了 OpenPyXL，但与其他包的工作方式相同。最后一个示例向你展示了如何轻松地为 Excel 中的 DataFrame 报告添加标题。现在让我们继续了解如何格式化 DataFrame 的索引和标题。

### 格式化 DataFrame 的索引和标题

完全控制索引和列标题格式的最简单方法是直接自己编写它们。以下示例分别向你展示了如何使用 OpenPyXL 和 XlsxWriter 来实现这一点。你可以在图 8-2 中看到输出。让我们首先创建一个 DataFrame：

```
In [43]: df = pd.DataFrame({"col1": [1, -2], "col2": [-3, 4]},
                            index=["row1", "row2"])
         df.index.name = "ix"
         df
```

```
Out[43]:       col1  col2
         ix
         row1     1    -3
         row2    -2     4
```

要使用 OpenPyXL 格式化索引和标题，请按如下操作：

```
In [44]: from openpyxl.styles import PatternFill
```

```
In [45]: with pd.ExcelWriter("formatting_openpyxl.xlsx",
                             engine="openpyxl") as writer:
             # 使用默认格式将 df 写入 A1
             df.to_excel(writer, startrow=0, startcol=0)

             # 使用自定义索引/标题格式将 df 写入 A6
             startrow, startcol = 0, 5
             # 1\. 写入 DataFrame 的数据部分
             df.to_excel(writer, header=False, index=False,
                         startrow=startrow + 1, startcol=startcol + 1)
             # 获取工作表对象并创建样式对象
             sheet = writer.sheets["Sheet1"]
             style = PatternFill(fgColor="D9D9D9", fill_type="solid")

             # 2\. 写入带样式的列标题
             for i, col in enumerate(df.columns):
                 sheet.cell(row=startrow + 1, column=i + startcol + 2,
                            value=col).fill = style

             # 3\. 写入带样式的索引
             index = [df.index.name if df.index.name else None] + list(df.index)
             for i, row in enumerate(index):
                 sheet.cell(row=i + startrow + 1, column=startcol + 1,
                            value=row).fill = style
```

要改用 XlsxWriter 格式化索引和标题，你需要稍微调整一下代码：



# 在 Excel 中格式化 DataFrame

## 使用 XlsxWriter 格式化索引/表头

```python
In [46]: # 使用 XlsxWriter 格式化索引/表头
         with pd.ExcelWriter("formatting_xlsxwriter.xlsx",
                             engine="xlsxwriter") as writer:
             # 使用默认格式将 df 写入 A1 单元格
             df.to_excel(writer, startrow=0, startcol=0)

             # 使用自定义索引/表头格式将 df 写入 A6 单元格
             startrow, startcol = 0, 5
             # 1\. 写入 DataFrame 的数据部分
             df.to_excel(writer, header=False, index=False,
                         startrow=startrow + 1, startcol=startcol + 1)
             # 获取工作簿和工作表对象，并创建样式对象
             book = writer.book
             sheet = writer.sheets["Sheet1"]
             style = book.add_format({"bg_color": "#D9D9D9"})

             # 2\. 写入带样式的列标题
             for i, col in enumerate(df.columns):
                 sheet.write(startrow, startcol + i + 1, col, style)

             # 3\. 写入带样式的索引
             index = [df.index.name if df.index.name else None] + list(df.index)
             for i, row in enumerate(index):
                 sheet.write(startrow + i, startcol, row, style)
```

![pyfe 0802](img/pyfe_0802.png)

###### 图 8-2. 使用默认格式（左）和自定义格式（右）的 DataFrame

索引和表头格式化完成后，让我们看看如何为数据部分设置样式！

## 格式化 DataFrame 的数据部分

格式化 DataFrame 数据部分的可能性取决于你使用的包：如果你使用 pandas 的 `to_excel` 方法，OpenPyXL 可以对每个单元格应用格式，而 XlsxWriter 只能按行或列应用格式。例如，要将单元格的数字格式设置为三位小数并居中对齐内容，如 图 8-3 所示，请使用 OpenPyXL 执行以下操作：

```python
In [47]: from openpyxl.styles import Alignment
```

```python
In [48]: with pd.ExcelWriter("data_format_openpyxl.xlsx",
                             engine="openpyxl") as writer:
             # 写入 DataFrame
             df.to_excel(writer)

             # 获取工作簿和工作表对象
             book = writer.book
             sheet = writer.sheets["Sheet1"]

             # 格式化单个单元格
             nrows, ncols = df.shape
             for row in range(nrows):
                 for col in range(ncols):
                     # +1 以考虑表头/索引
                     # +1 因为 OpenPyXL 是基于 1 的索引
                     cell = sheet.cell(row=row + 2,
                                       column=col + 2)
                     cell.number_format = "0.000"
                     cell.alignment = Alignment(horizontal="center")
```

对于 XlsxWriter，请相应调整代码：

```python
In [49]: with pd.ExcelWriter("data_format_xlsxwriter.xlsx",
                             engine="xlsxwriter") as writer:
             # 写入 DataFrame
             df.to_excel(writer)

             # 获取工作簿和工作表对象
             book = writer.book
             sheet = writer.sheets["Sheet1"]

             # 格式化列（无法格式化单个单元格）
             number_format = book.add_format({"num_format": "0.000",
                                              "align": "center"})
             sheet.set_column(first_col=1, last_col=2,
                              cell_format=number_format)
```

![pyfe 0803](img/pyfe_0803.png)

###### 图 8-3. 数据部分已格式化的 DataFrame

作为替代方案，pandas 提供了对 DataFrame `style` 属性的*实验性*支持。实验性意味着语法可能随时更改。由于样式最初是为了格式化 HTML 格式的 DataFrame 而引入的，因此它们使用 CSS 语法。CSS 代表*层叠样式表*，用于定义 HTML 元素的样式。要应用与前面示例相同的格式（三位小数并居中对齐），你需要通过 `applymap` 将一个函数应用于 `Styler` 对象的每个元素。你可以通过 `df.style` 属性获取 `Styler` 对象：

```python
In [50]: df.style.applymap(lambda x: "number-format: 0.000;"
                                     "text-align: center")\
                 .to_excel("styled.xlsx")
```

此代码的输出与 图 8-3 所示相同。有关 DataFrame 样式方法的更多详细信息，请直接参考[样式文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/style.html)。

无需依赖 style 属性，pandas 也提供了格式化日期和日期时间对象的支持，如 图 8-4 所示：

```python
In [51]: df = pd.DataFrame({"Date": [dt.date(2020, 1, 1)],
                            "Datetime": [dt.datetime(2020, 1, 1, 10)]})
         with pd.ExcelWriter("date.xlsx",
                             date_format="yyyy-mm-dd",
                             datetime_format="yyyy-mm-dd hh:mm:ss") as writer:
             df.to_excel(writer)
```

![pyfe 0804](img/pyfe_0804.png)

###### 图 8-4. 日期已格式化的 DataFrame

现在你知道了如何在 Excel 中格式化 DataFrame，是时候再次尝试上一章的案例研究，看看我们能否运用本章的知识改进 Excel 报告了！

## 案例研究（回顾）：Excel 报告

读完本章，你已经掌握了足够的知识，可以回到上一章案例研究中的 Excel 报告，并使其在视觉上更具吸引力。如果你愿意，请回到配套仓库中的 `sales_report_pandas.py`，尝试将其转换为 图 8-5 所示的报告。

![pyfe 0805](img/pyfe_0805.png)

###### 图 8-5. 由 `sales_report_openpyxl.py` 创建的改进版销售报告

红色数字是低于 20,000 的销售额。本章并未涉及格式化的所有方面（例如如何应用条件格式），因此你需要参考所选包的文档。为了比较你的解决方案，我在配套仓库中包含了生成此报告的两个版本的脚本。第一个版本基于 OpenPyXL (`sales_report_openpyxl.py`)，另一个基于 XlsxWriter (`sales_report_xlsxwriter.py`)。并排查看这些脚本也可能帮助你更明智地决定下一个写入任务要选择哪个包。我们将在下一章再次回到这个案例研究：届时，我们将依赖 Microsoft Excel 的安装来处理报告模板。

# 总结

在本章中，我向你介绍了 pandas 底层使用的读取器和写入器包。直接使用它们允许我们在不安装 pandas 的情况下读取和写入 Excel 工作簿。然而，将它们与 pandas 结合使用，使我们能够通过添加标题、图表和格式来增强 Excel DataFrame 报告。虽然当前的读取器和写入器包功能极其强大，但我仍然希望有一天能看到一个“NumPy 时刻”，将所有开发者的努力统一到一个项目中。如果能不用先查看表格，也不用为每种 Excel 文件类型使用不同的语法，就知道该使用哪个包，那就太好了。从这个意义上说，从 pandas 开始，只在需要 pandas 未涵盖的额外功能时才回退到读取器和写入器包是合理的。



然而，Excel 远不止是一个数据文件或报告：Excel 应用程序是最直观的用户界面之一，用户只需输入几个数字，就能让它显示所需的信息。自动化 Excel 应用程序，而不是仅仅读写 Excel 文件，将开启一系列全新的功能，我们将在第四部分中进行探索。下一章将通过展示如何从 Python 远程控制 Excel 来开启这段旅程。

# 第四部分 使用 xlwings 编程 Excel 应用程序

# 第 9 章 Excel 自动化

到目前为止，我们已经学习了如何用 pandas 替代典型的 Excel 任务（第二部分），以及如何将 Excel 文件既用作数据源，也用作报告的文件格式（第三部分）。本章开启了第四部分，我们将从使用读写包操作 Excel*文件*，转向使用 xlwings 自动化 Excel*应用程序*。

xlwings 的主要用例是构建交互式应用程序，其中 Excel 电子表格充当用户界面，允许你通过点击按钮或调用用户定义函数来调用 Python——这是读写包所不具备的功能类型。但这并不意味着 xlwings 不能用于读写文件，只要你使用的是 macOS 或 Windows 系统，并且安装了 Excel。xlwings 在这方面的一个优势是能够真正编辑 Excel 文件（所有格式），而不会改变或丢失任何现有内容或格式。另一个优势是你可以直接从 Excel 工作簿中读取单元格值，而无需先保存它。然而，将 Excel 读写包与 xlwings 结合使用也完全有意义，正如我们将在再次探讨第 7 章的报告案例研究时所看到的。

本章将首先介绍 Excel 对象模型以及 xlwings：我们将先学习基础知识，如连接工作簿或读写单元格值，然后深入探讨转换器和选项如何让我们能够处理 pandas DataFrame 和 NumPy 数组。我们还将了解如何与图表、图片和定义名称进行交互，然后再进入最后一节，解释 xlwings 的工作原理：这将为你提供所需的知识，使你的脚本高效运行，并绕过缺失的功能。从本章开始，你需要在 Windows 或 macOS 上运行代码示例，因为它们依赖于本地安装的 Microsoft Excel。^(1)

# xlwings 入门

xlwings 的目标之一是作为 VBA 的直接替代品，允许你在 Windows 和 macOS 上从 Python 与 Excel 交互。由于 Excel 的网格是显示 Python 数据结构（如嵌套列表、NumPy 数组和 pandas DataFrame）的完美布局，xlwings 的核心功能之一就是让从 Excel 读写这些数据结构变得尽可能简单。本节将首先介绍 Excel 作为数据查看器——这在你于 Jupyter 笔记本中与 DataFrame 交互时非常有用。然后，我将解释 Excel 对象模型，再通过 xlwings 进行交互式探索。最后，我将展示如何调用你可能仍在旧工作簿中使用的 VBA 代码。由于 xlwings 是 Anaconda 的一部分，我们无需手动安装它。

## 将 Excel 用作数据查看器

你可能在前面的章节中注意到，默认情况下，Jupyter 笔记本会隐藏较大数据集的大部分内容，只显示顶部和底部几行以及首尾几列。更好地了解数据的一种方法是绘制图表——这可以帮助你发现异常值或其他不规则之处。然而，有时能够滚动浏览数据表确实非常有帮助。阅读第 7 章后，你知道如何在 DataFrame 上使用`to_excel`方法。虽然这可行，但可能有点繁琐：你需要给 Excel 文件命名，在文件系统中找到它，打开它，然后在对 DataFrame 进行更改后，你需要关闭 Excel 文件并重新运行整个过程。一个更好的方法可能是运行`df.to_clipboard()`，它将 DataFrame `df`复制到剪贴板，允许你将其粘贴到 Excel 中，但还有一个更简单的方法——使用 xlwings 自带的`view`函数：

```
In [1]: # 首先，让我们导入本章将使用的包
        import datetime as dt
        import xlwings as xw
        import pandas as pd
        import numpy as np
```

```
In [2]: # 让我们基于伪随机数创建一个 DataFrame，并且
        # 包含足够的行数，使得只显示头部和尾部
        df = pd.DataFrame(data=np.random.randn(100, 5),
                          columns=[f"Trial {i}" for i in range(1, 6)])
        df
```

```
Out[2]:      Trial 1   Trial 2   Trial 3   Trial 4   Trial 5
        0  -1.313877  1.164258 -1.306419 -0.529533 -0.524978
        1  -0.854415  0.022859 -0.246443 -0.229146 -0.005493
        2  -0.327510 -0.492201 -1.353566 -1.229236  0.024385
        3  -0.728083 -0.080525  0.628288 -0.382586 -0.590157
        4  -1.227684  0.498541 -0.266466  0.297261 -1.297985
        ..       ...       ...       ...       ...       ...
        95 -0.903446  1.103650  0.033915  0.336871  0.345999
        96 -1.354898 -1.290954 -0.738396 -1.102659  0.115076
        97 -0.070092 -0.416991 -0.203445 -0.686915 -1.163205
        98 -1.201963  0.471854 -0.458501 -0.357171  1.954585
        99  1.863610  0.214047 -1.426806  0.751906 -2.338352

        [100 rows x 5 columns]
```

```
In [3]: # 在 Excel 中查看 DataFrame
        xw.view(df)
```

`view`函数接受所有常见的 Python 对象，包括数字、字符串、列表、字典、元组、NumPy 数组和 pandas DataFrame。默认情况下，它会打开一个新工作簿，并将对象粘贴到第一个工作表的`A1`单元格——它甚至会使用 Excel 的`autofit`功能调整列宽。你也可以通过向`view`函数提供一个 xlwings `sheet`对象作为第二个参数来重用同一个工作簿：`xw.view(df, mysheet)`。如何获取这样的`sheet`对象以及它如何融入 Excel 对象模型，是我接下来要解释的内容。

# macOS：权限

在 macOS 上，请确保从 Anaconda Prompt（即通过终端）运行 Jupyter 笔记本和 VS Code，如第 2 章所示。这将确保当你首次使用 xlwings 时，会看到两个弹出窗口：第一个是`"终端"想要访问控制"系统事件"`，第二个是`"终端"想要访问控制"Microsoft Excel"`。你需要确认这两个弹出窗口，以允许 Python 自动化 Excel。理论上，任何运行 xlwings 代码的应用程序都应该触发这些弹出窗口，但实践中通常并非如此，因此通过终端运行可以避免麻烦。此外，你需要打开 Excel 的`偏好设置`，在`常规`类别下取消选中`打开 Excel 时显示工作簿画廊`。这将使 Excel 直接打开一个空白工作簿，而不是先打开画廊，否则当你通过 xlwings 打开新的 Excel 实例时，画廊会妨碍你。

## Excel 对象模型



当你以编程方式操作 Excel 时，你会与它的组件（如工作簿或工作表）进行交互。这些组件被组织在 *Excel 对象模型* 中，这是一个代表 Excel 图形用户界面的层次结构，参见 图 9-1。微软在其官方支持的所有编程语言（无论是 VBA、Office Scripts（用于网页版 Excel 的 JavaScript 接口）还是 C#）中，大体上都使用相同的对象模型。与 第 8 章 中的读写包相比，xlwings 非常紧密地遵循 Excel 对象模型，只是带来了一股清新的气息：例如，xlwings 使用 `app` 而不是 `application`，使用 `book` 而不是 `workbook`：

*   一个 `app` 包含 `books` 集合

*   一个 `book` 包含 `sheets` 集合

*   一个 `sheet` 可以访问 `range` 对象和集合，例如图表

*   一个 `range` 包含一个或多个连续的单元格作为其项目

![pyfe 0901](img/pyfe_0901.png)

###### 图 9-1\. xlwings 实现的 Excel 对象模型（节选）

虚线框是 *集合*，包含一个或多个相同类型的对象。一个 `app` 对应一个 Excel 实例，即一个作为独立进程运行的 Excel 应用程序。高级用户有时会并行使用多个 Excel 实例来两次打开同一个工作簿，例如，以便使用不同的输入并行计算一个工作簿。在较新版本的 Excel 中，微软使得手动打开多个 Excel 实例稍微复杂了一些：启动 Excel，然后在 Windows 任务栏中右键单击其图标。在出现的菜单中，按住 `Alt` 键的同时左键单击 Excel 条目——会弹出一个提示，询问你是否要启动一个新的 Excel 实例。在 macOS 上，没有手动方式来启动同一程序的多个实例，但你可以通过 xlwings 以编程方式启动多个 Excel 实例，我们稍后会看到。总而言之，一个 Excel 实例是一个 *沙盒化* 的环境，这意味着一个实例无法与另一个实例通信。^(2) `sheet` 对象让你可以访问图表、图片和定义名称等集合——这些主题我们将在本章的第二节中探讨。

为了感受 Excel 对象模型，通常最好以交互方式操作它。让我们从 `Book` 类开始：它允许你创建新的工作簿并连接到现有的工作簿，参见 表 9-1 了解概览：

表 9-1\. 使用 Excel 工作簿

| 命令 | 描述 |

| --- | --- |

| `xw.Book()` | 返回一个代表活动 Excel 实例中新的 Excel 工作簿的 book 对象。如果没有活动实例，Excel 将被启动。 |

| `xw.Book("Book1")` | 返回一个代表名为 `Book1`（不带文件扩展名）的未保存工作簿的 book 对象。 |

| `xw.Book("Book1.xlsx")` | 返回一个代表名为 `Book1.xlsx`（带文件扩展名）的先前保存的工作簿的 book 对象。该文件必须已打开或位于当前工作目录中。 |

| `xw.Book(r"C:\path\Book1.xlsx")` | 返回一个先前保存的工作簿（完整文件路径）的 book 对象。该文件可以是打开的或关闭的。前导 `r` 将字符串转换为原始字符串，以便在 Windows 上路径的反斜杠被按字面意思解释（我在 第 5 章 中介绍了原始字符串）。在 macOS 上，不需要 `r`，因为文件路径使用正斜杠而不是反斜杠。 |

| `xw.books.active` | 返回一个代表活动 Excel 实例中活动工作簿的 book 对象。 |

让我们看看如何从 book 对象向下遍历对象模型层次结构到 range 对象：

```
In [4]: # 创建一个新的空工作簿并打印其名称。这是我们将在本章中运行大多数代码示例时使用的工作簿。
        book = xw.Book()
        book.name
```

```
Out[4]: 'Book2'
```

```
In [5]: # 访问 sheets 集合
        book.sheets
```

```
Out[5]: Sheets([<Sheet [Book2]Sheet1>])
```

```
In [6]: # 通过索引或名称获取 sheet 对象。如果你的工作表名称不同，你需要调整 "Sheet1"。
        sheet1 = book.sheets[0]
        sheet1 = book.sheets["Sheet1"]
```

```
In [7]: sheet1.range("A1")
```

```
Out[7]: <Range [Book2]Sheet1!$A$1>
```

有了 `range` 对象，我们就到达了层次结构的底部。打印在尖括号之间的字符串为你提供了关于该对象的有用信息，但要执行某些操作，你通常需要将对象与属性一起使用，如下一个示例所示：

```
In [8]: # 最常见的任务：写入值...
        sheet1.range("A1").value = [[1, 2],
                                    [3, 4]]
        sheet1.range("A4").value = "Hello!"
```

```
In [9]: # ... 并读取值
        sheet1.range("A1:B2").value
```

```
Out[9]: [[1.0, 2.0], [3.0, 4.0]]
```

```
In [10]: sheet1.range("A4").value
```

```
Out[10]: 'Hello!'
```

如你所见，默认情况下，xlwings `range` 对象的 `value` 属性接受并返回嵌套列表（对于二维区域）和标量（对于单个单元格）。我们到目前为止使用的所有内容几乎与 VBA 相同：假设 `book` 分别是 VBA 或 xlwings 工作簿对象，以下是在 VBA 和 xlwings 中访问单元格 `A1` 到 `B2` 的 `value` 属性的方式：

```
book.Sheets(1).Range("A1:B2").Value  # VBA
book.sheets[0].range("A1:B2").value  # xlwings
```

区别在于：

属性

Python 使用小写字母，可能带有下划线，这是我在 第 3 章 中介绍的 Python 风格指南 PEP 8 所建议的。

索引

Python 使用方括号和从零开始的索引来访问 `sheets` 集合中的元素。

表 9-2 概述了 xlwings `range` 接受的字符串：

表 9-2\. 使用 A1 表示法定义区域的字符串

| 单元格字符串 | 描述 |

| --- | --- |

| `"A1"` | 单个单元格 |

| `"A1:B2"` | 从 `A1` 到 `B2` 的单元格 |

| `"A:A"` | A 列 |

| `"A:B"` | A 到 B 列 |

| `"1:1"` | 第 1 行 |

| `"1:2"` | 第 1 到 2 行 |

索引和切片适用于 xlwings `range` 对象——注意尖括号之间的地址（打印的对象表示形式），以查看你最终得到的单元格区域：

```
In [11]: # 索引
         sheet1.range("A1:B2")[0, 0]
```

```
Out[11]: <Range [Book2]Sheet1!$A$1>
```

```
In [12]: # 切片
         sheet1.range("A1:B2")[:, 1]
```

```
Out[12]: <Range [Book2]Sheet1!$B$1:$B$2>
```

索引对应于在 VBA 中使用 `Cells` 属性：

```
book.Sheets(1).Range("A1:B2").Cells(1, 1)  # VBA
book.sheets[0].range("A1:B2")[0, 0]  # xlwings
```

除了显式地将 `range` 作为 `sheet` 对象的属性使用外，你还可以通过对 `sheet` 对象进行索引和切片来获取 `range` 对象。使用 `A1` 表示法可以让你输入更少，而使用整数索引则让 Excel 工作表感觉像一个 NumPy 数组：

```
In [13]: # 单个单元格：A1 表示法
         sheet1["A1"]
```

```
Out[13]: <Range [Book2]Sheet1!$A$1>
```

```
In [14]: # 多个单元格：A1 表示法
         sheet1["A1:B2"]
```

```
Out[14]: <Range [Book2]Sheet1!$A$1:$B$2>
```

```
In [15]: # 单个单元格：索引
         sheet1[0, 0]
```

```
Out[15]: <Range [Book2]Sheet1!$A$1>
```

```
In [16]: # 多个单元格：切片
         sheet1[:2, :2]
```

```
Out[16]: <Range [Book2]Sheet1!$A$1:$B$2>
```

然而，有时通过引用区域的左上角和右下角单元格来定义区域可能更直观。以下示例分别引用了单元格区域 `D10` 和 `D10:F11`，让你能够理解对 `sheet` 对象进行索引/切片与使用 `range` 对象之间的区别：



# 通过工作表索引访问 D10
```
In [17]: sheet1[9, 3]
```
```
Out[17]: <Range [Book2]Sheet1!$D$10>
```

# 通过 range 对象访问 D10
```
In [18]: sheet1.range((10, 4))
```
```
Out[18]: <Range [Book2]Sheet1!$D$10>
```

# 通过工作表切片访问 D10:F11
```
In [19]: sheet1[9:11, 3:6]
```
```
Out[19]: <Range [Book2]Sheet1!$D$10:$F$11>
```

# 通过 range 对象访问 D10:F11
```
In [20]: sheet1.range((10, 4), (11, 6))
```
```
Out[20]: <Range [Book2]Sheet1!$D$10:$F$11>
```

使用元组定义 `range` 对象与 VBA 中 `Cells` 属性的工作方式非常相似，如下对比所示——这里同样假设 `book` 是一个 VBA 工作簿对象或 xlwings 的 `book` 对象。我们先来看 VBA 版本：

```
With book.Sheets(1)
    myrange = .Range(.Cells(10, 4), .Cells(11, 6))
End With
```

这等同于以下 xlwings 表达式：

```
myrange = book.sheets[0].range((10, 4), (11, 6))
```

# 零基索引与一基索引

作为一个 Python 包，xlwings 在通过 Python 的索引或切片语法（即使用方括号）访问元素时，始终使用零基索引。然而，xlwings 的 `range` 对象使用的是 Excel 的一基行和列索引。拥有与 Excel 用户界面相同的行/列索引有时可能很有用。如果你更喜欢只使用 Python 的零基索引，只需使用 `sheet[row_selection, column_selection]` 语法即可。

以下示例展示了如何从一个 `range` 对象（`sheet1["A1"]`）一路回溯到 `app` 对象。请记住，`app` 对象代表一个 Excel 实例：

```
In [21]: sheet1["A1"].sheet.book.app
```
```
Out[21]: <Excel App 9092>
```

既然已经到达了 Excel 对象模型的最顶层，现在是了解如何处理多个 Excel 实例的好时机。如果你想在多个 Excel 实例中打开同一个工作簿，或者出于性能考虑想将工作簿分配到不同的实例中，就需要显式使用 `app` 对象。另一个直接使用 `app` 对象的常见用例是在隐藏的 Excel 实例中打开工作簿：这允许你在后台运行 xlwings 脚本，同时不会阻止你在 Excel 中进行其他工作：

```
In [22]: # 从已打开的工作簿获取一个 app 对象
         # 并创建一个额外的不可见 app 实例
         visible_app = sheet1.book.app
         invisible_app = xw.App(visible=False)
```

```
In [23]: # 使用列表推导式列出每个实例中打开的工作簿名称
         [book.name for book in visible_app.books]
```
```
Out[23]: ['Book1', 'Book2']
```

```
In [24]: [book.name for book in invisible_app.books]
```
```
Out[24]: ['Book3']
```

```
In [25]: # app 键代表进程 ID (PID)
         xw.apps.keys()
```
```
Out[25]: [5996, 9092]
```

```
In [26]: # 也可以通过 pid 属性访问
         xw.apps.active.pid
```
```
Out[26]: 5996
```

```
In [27]: # 在不可见的 Excel 实例中操作工作簿
         invisible_book = invisible_app.books[0]
         invisible_book.sheets[0]["A1"].value = "Created by an invisible app."
```

```
In [28]: # 将 Excel 工作簿保存到 xl 目录
         invisible_book.save("xl/invisible.xlsx")
```

```
In [29]: # 退出不可见的 Excel 实例
         invisible_app.quit()
```

# macOS：以编程方式访问文件系统

如果你在 macOS 上运行 `save` 命令，Excel 中会弹出一个 `Grant File Access`（授予文件访问权限）提示框，你需要点击 `Select`（选择）按钮，然后点击 `Grant Access`（授予访问权限）来确认。在 macOS 上，Excel 是*沙盒化*的，这意味着你的程序只能通过确认此提示来访问 Excel 应用程序之外的文件和文件夹。一旦确认，Excel 会记住这些位置，下次运行脚本时就不会再打扰你了。

如果你在两个 Excel 实例中打开了同一个工作簿，或者想指定在哪个 Excel 实例中打开工作簿，就不能再使用 `xw.Book` 了。相反，你需要使用工作簿集合，如 表 9-3 所述。请注意，`myapp` 代表一个 xlwings 的 `app` 对象。如果你将 `myapp` 替换为 `xw.books`，xlwings 将使用活动的 `app`。

表 9-3\. 使用工作簿集合

| 命令 | 描述 |
| --- | --- |
| `myapp.books.add()` | 在 `myapp` 指向的 Excel 实例中创建一个新的 Excel 工作簿，并返回相应的 `book` 对象。 |
| `myapp.books.open(r"C:\path\Book.xlsx")` | 如果工作簿已打开，则返回该 `book`；否则先在 `myapp` 指向的 Excel 实例中打开它。请记住，前导 `r` 将文件路径转换为原始字符串，以按字面意思解释反斜杠。 |
| `myapp.books["Book.xlsx"]` | 如果工作簿已打开，则返回该 `book` 对象。如果尚未打开，将引发 `KeyError`。请确保使用名称而不是完整路径。如果你需要知道工作簿是否已在 Excel 中打开，请使用此方法。 |

在我们深入探讨 xlwings 如何*替代*你的 VBA 宏之前，让我们看看 xlwings 如何与你现有的 VBA 代码*交互*：如果你有大量遗留代码且没有时间将所有内容迁移到 Python，这会很有用。

## 运行 VBA 代码

如果你有包含大量 VBA 代码的遗留 Excel 项目，将所有内容迁移到 Python 可能会很费力。在这种情况下，你可以使用 Python 来运行你的 VBA 宏。以下示例使用了你可以在配套仓库的 `xl` 文件夹中找到的 `vba.xlsm` 文件。它在 `Module1` 中包含以下代码：

```
Function MySum(x As Double, y As Double) As Double
    MySum = x + y
End Function

Sub ShowMsgBox(msg As String)
    MsgBox msg
End Sub
```

要通过 Python 调用这些函数，你首先需要实例化一个 xlwings 的 `macro` 对象，然后调用它，使其感觉就像一个原生的 Python 函数：

```
In [30]: vba_book = xw.Book("xl/vba.xlsm")
```

```
In [31]: # 使用 VBA 函数实例化一个宏对象
         mysum = vba_book.macro("Module1.MySum")
         # 调用 VBA 函数
         mysum(5, 4)
```
```
Out[31]: 9.0
```

```
In [32]: # 对于 VBA Sub 过程，工作方式相同
         show_msgbox = vba_book.macro("Module1.ShowMsgBox")
         show_msgbox("Hello xlwings!")
```

```
In [33]: # 再次关闭工作簿（请确保先关闭消息框）
         vba_book.close()
```

# 不要将 VBA 函数存储在工作表和 ThisWorkbook 模块中

如果你将 VBA 函数 `MySum` 存储在工作簿模块 `ThisWorkbook` 或工作表模块（例如 `Sheet1`）中，你必须将其引用为 `ThisWorkbook.MySum` 或 `Sheet1.MySum`。然而，你将无法从 Python 访问该函数的返回值，因此请确保将 VBA 函数存储在标准 VBA 代码模块中，你可以通过在 VBA 编辑器中右键单击 `Modules` 文件夹来插入该模块。

现在你知道了如何与现有的 VBA 代码交互，我们可以继续探索 xlwings，看看如何将其与 DataFrame、NumPy 数组以及图表、图片和定义名称等集合一起使用。

# 转换器、选项和集合

在本章的介绍性代码示例中，我们已经通过使用 xlwings `range` 对象的 `value` 属性从 Excel 读取和写入字符串和嵌套列表。我将从本节开始，向你展示如何使用 pandas DataFrame 来实现这一点，然后更仔细地研究 `options` 方法，该方法允许我们影响 xlwings 读取和写入值的方式。接下来我们将介绍图表、图片和定义名称，这些是你通常从 `sheet` 对象访问的集合。掌握了这些 xlwings 基础知识后，我们将再次审视 第 7 章 中的报告案例研究。

## 使用 DataFrame



将 DataFrame 写入 Excel 与将标量或嵌套列表写入 Excel 并无不同：只需将 DataFrame 赋值给 Excel 区域的左上角单元格即可：

```
In [34]: data=[["Mark", 55, "Italy", 4.5, "Europe"],
               ["John", 33, "USA", 6.7, "America"]]
         df = pd.DataFrame(data=data,
                           columns=["name", "age", "country",
                                    "score", "continent"],
                           index=[1001, 1000])
         df.index.name = "user_id"
         df
```

```
Out[34]:          name  age country  score continent
         user_id
         1001     Mark   55   Italy    4.5    Europe
         1000     John   33     USA    6.7   America
```

```
In [35]: sheet1["A6"].value = df
```

但是，如果你希望省略列标题和/或索引，可以像这样使用`options`方法：

```
In [36]: sheet1["B10"].options(header=False, index=False).value = df
```

将 Excel 区域读取为 DataFrame 需要你在`options`方法中提供`DataFrame`类作为`convert`参数。默认情况下，它期望你的数据同时包含标题和索引，但你可以再次使用`index`和`header`参数来更改此设置。除了使用转换器，你也可以先将值读取为嵌套列表，然后手动构建 DataFrame，但使用转换器可以更轻松地处理索引和标题。

# expand 方法

在下面的代码示例中，我将介绍`expand`方法，该方法可以轻松读取一个连续的单元格块，其效果与在 Excel 中执行`Shift+Ctrl+向下箭头+向右箭头`相同，只是`expand`会跳过左上角的空单元格。

```
In [37]: df2 = sheet1["A6"].expand().options(pd.DataFrame).value
         df2
```

```
Out[37]:          name   age country  score continent
         user_id
         1001.0   Mark  55.0   Italy    4.5    Europe
         1000.0   John  33.0     USA    6.7   America
```

```
In [38]: # 如果你希望索引是整数索引，
         # 可以更改其数据类型
         df2.index = df2.index.astype(int)
         df2
```

```
Out[38]:       name   age country  score continent
         1001  Mark  55.0   Italy    4.5    Europe
         1000  John  33.0     USA    6.7   America
```

```
In [39]: # 通过设置 index=False，它会将 Excel 中的所有值放入
         # DataFrame 的数据部分，并使用默认索引
         sheet1["A6"].expand().options(pd.DataFrame, index=False).value
```

```
Out[39]:    user_id  name   age country  score continent
         0   1001.0  Mark  55.0   Italy    4.5    Europe
         1   1000.0  John  33.0     USA    6.7   America
```

读取和写入 DataFrame 是转换器和选项如何工作的第一个例子。它们是如何正式定义的，以及如何与其他数据结构一起使用，是我们接下来要探讨的内容。

## 转换器和选项

正如我们刚刚看到的，xlwings `range`对象的`options`方法允许你影响从 Excel 读取和写入值的方式。也就是说，`options`仅在你对`range`对象调用`value`属性时才会被求值。语法如下（`myrange`是一个 xlwings `range`对象）：

```
myrange.options(convert=None, option1=value1, option2=value2, ...).value
```

表 9-4 展示了内置转换器，即`convert`参数接受的值。它们被称为*内置*转换器，因为 xlwings 提供了一种编写自定义转换器的方法，如果你需要在写入值之前或读取值之后反复应用额外的转换，这将非常有用——要了解其工作原理，请查看[xlwings 文档](https://docs.xlwings.org/en/stable/converters.html#custom-converter)。

表 9-4\. 内置转换器

| 转换器 | 描述 |
| --- | --- |
| `dict` | 无嵌套的简单字典，即`{key1: value1, key2: value2, ...}`的形式 |
| `np.array` | NumPy 数组，需要`import numpy as np` |
| `pd.Series` | Pandas Series，需要`import pandas as pd` |
| `pd.DataFrame` | Pandas DataFrame，需要`import pandas as pd` |

我们已经在 DataFrame 示例中使用了`index`和`header`选项，但还有更多可用选项，如表 9-5 所示。

表 9-5\. 内置选项

| 选项 | 描述 |
| --- | --- |
| `empty` | 默认情况下，空单元格被读取为`None`。通过为`empty`提供一个值来更改此行为。 |
| `date` | 接受一个函数，该函数应用于来自日期格式单元格的值。 |
| `number` | 接受一个函数，该函数应用于数字。 |
| `ndim` | *维度数*：读取时，使用`ndim`强制区域的值以特定维度到达。必须是`None`、`1`或`2`。可在将值读取为列表或 NumPy 数组时使用。 |
| `transpose` | 转置值，即将列变为行，反之亦然。 |
| `index` | 与 pandas DataFrame 和 Series 一起使用：读取时，用于定义 Excel 区域是否包含索引。可以是`True`/`False`或一个整数。该整数定义应将多少列转换为`MultiIndex`。例如，`2`将使用最左边的两列作为索引。写入时，你可以通过将`index`设置为`True`或`False`来决定是否写出索引。 |
| `header` | 工作方式与`index`相同，但应用于列标题。 |

让我们更仔细地看看`ndim`：默认情况下，当你从 Excel 读取单个单元格时，你会得到一个标量（例如浮点数或字符串），当你读取一列或一行时，你会得到一个简单的列表，最后，当你读取一个二维区域时，你会得到一个嵌套（即二维）列表。这不仅自身一致，而且与 NumPy 数组的切片工作方式等效，如第 4 章所示。一维情况是一个特例：有时，一列可能只是一个二维区域的边缘情况。在这种情况下，强制区域始终以二维列表到达是有意义的：

```
In [40]: # 水平区域（一维）
         sheet1["A1:B1"].value
```

```
Out[40]: [1.0, 2.0]
```

```
In [41]: # 垂直区域（一维）
         sheet1["A1:A2"].value
```

```
Out[41]: [1.0, 3.0]
```

```
In [42]: # 水平区域（二维）
         sheet1["A1:B1"].options(ndim=2).value
```

```
Out[42]: [[1.0, 2.0]]
```

```
In [43]: # 垂直区域（二维）
         sheet1["A1:A2"].options(ndim=2).value
```

```
Out[43]: [[1.0], [3.0]]
```

```
In [44]: # 使用 NumPy 数组转换器的行为相同：
         # 垂直区域导致一维数组
         sheet1["A1:A2"].options(np.array).value
```

```
Out[44]: array([1., 3.])
```

```
In [45]: # 保持列方向
         sheet1["A1:A2"].options(np.array, ndim=2).value
```

```
Out[45]: array([[1.],
                [3.]])
```

```
In [46]: # 如果你需要垂直写出一个列表，
         # "transpose"选项就派上用场了
         sheet1["D1"].options(transpose=True).value = [100, 200]
```

使用`ndim=1`可以强制将单个单元格的值读取为列表而不是标量。对于 pandas，你不需要`ndim`，因为 DataFrame 总是二维的，而 Series 总是一维的。这里还有一个例子，展示`empty`、`date`和`number`选项如何工作：

```
In [47]: # 写出一些示例数据
         sheet1["A13"].value = [dt.datetime(2020, 1, 1), None, 1.0]
```

```
In [48]: # 使用默认选项读回
         sheet1["A13:C13"].value
```

```
Out[48]: [datetime.datetime(2020, 1, 1, 0, 0), None, 1.0]
```



```
In [49]: # 使用非默认选项读回数据
         sheet1["A13:C13"].options(empty="NA",
                                   dates=dt.date,
                                   numbers=int).value
```

```
Out[49]: [datetime.date(2020, 1, 1), 'NA', 1]
```

到目前为止，我们已经使用了 `book`、`sheet` 和 `range` 对象。现在，让我们继续学习如何处理从 `sheet` 对象访问的集合，例如图表！

## 图表、图片和定义名称

在本节中，我将向你展示如何使用通过 `sheet` 或 `book` 对象访问的三个集合：图表、图片和定义名称。^(3) xlwings 仅支持最基本的图表功能，但由于你可以使用模板，你可能不会错过太多功能。作为补偿，xlwings 允许你将 Matplotlib 图表作为图片嵌入——你可能还记得第 5 章中提到 Matplotlib 是 pandas 的默认绘图后端。让我们从创建第一个 Excel 图表开始！

### Excel 图表

要添加新图表，请使用 `charts` 集合的 `add` 方法，然后设置图表类型和源数据：

```
In [50]: sheet1["A15"].value = [[None, "North", "South"],
                                ["Last Year", 2, 5],
                                ["This Year", 3, 6]]
```

```
In [51]: chart = sheet1.charts.add(top=sheet1["A19"].top,
                                   left=sheet1["A19"].left)
         chart.chart_type = "column_clustered"
         chart.set_source_data(sheet1["A15"].expand())
```

这将生成图 9-2 左侧所示的图表。要查找可用的图表类型，请查看 [xlwings 文档](https://docs.xlwings.org/en/stable/api.html#xlwings.Chart.chart_type)。如果你更喜欢使用 pandas 图表而不是 Excel 图表，或者想使用 Excel 中不可用的图表类型，xlwings 可以满足你的需求——让我们看看如何实现！

### 图片：Matplotlib 图表

当你使用 pandas 的默认绘图后端时，你正在创建一个 Matplotlib 图表。要将这样的图表导入 Excel，你首先需要获取其 `figure` 对象，并将其作为参数提供给 `pictures.add`——这会将图表转换为图片并发送到 Excel：

```
In [52]: # 将图表数据读取为 DataFrame
         df = sheet1["A15"].expand().options(pd.DataFrame).value
         df
```

```
Out[52]:            North  South
         Last Year    2.0    5.0
         This Year    3.0    6.0
```

```
In [53]: # 使用 notebook 魔术命令启用 Matplotlib
         # 并切换到 "seaborn" 样式
         %matplotlib inline
         import matplotlib.pyplot as plt
         plt.style.use("seaborn")
```

```
In [54]: # pandas 的 plot 方法返回一个 "axis" 对象，
         # 你可以从中获取 figure。"T" 转置 DataFrame，
         # 使图表呈现所需的方向。
         ax = df.T.plot.bar()
         fig = ax.get_figure()
```

```
In [55]: # 将图表发送到 Excel
         plot = sheet1.pictures.add(fig, name="SalesPlot",
                                    top=sheet1["H19"].top,
                                    left=sheet1["H19"].left)
         # 将图表缩放至 70%
         plot.width, plot.height = plot.width * 0.7, plot.height * 0.7
```

要使用新图表更新图片，只需使用 `update` 方法并提供另一个 `figure` 对象——从技术上讲，这将替换 Excel 中的图片，但会保留所有属性，如位置、大小和名称：

```
In [56]: ax = (df + 1).T.plot.bar()
         plot = plot.update(ax.get_figure())
```

![pyfe 0902](img/pyfe_0902.png)

###### 图 9-2. Excel 图表（左）和 Matplotlib 图表（右）

图 9-2 展示了 `update` 调用后 Excel 图表和 Matplotlib 图表的对比。

## 确保已安装 Pillow

处理图片时，请确保已安装 [Pillow](https://pillow.readthedocs.io/)，这是 Python 处理图片的首选库：这将确保图片以正确的尺寸和比例到达 Excel。Pillow 是 Anaconda 的一部分，因此如果你使用其他发行版，你需要通过运行 `conda install pillow` 或 `pip install pillow` 来安装它。请注意，`pictures.add` 也接受磁盘上图片的路径，而不仅仅是 Matplotlib 图表。

图表和图片是通过 `sheet` 对象访问的集合。定义名称是我们接下来要查看的集合，可以从 `sheet` 或 `book` 对象访问。让我们看看这有什么不同！

### 定义名称

在 Excel 中，你通过为范围、公式或常量分配名称来创建*定义名称*。^(4) 为范围分配名称可能是最常见的情况，称为*命名范围*。使用命名范围，你可以使用描述性名称而不是 `A1:B2` 形式的抽象地址在公式和代码中引用 Excel 范围。在 xlwings 中使用它们可以使你的代码更灵活和可靠：从命名范围读取和写入值使你能够灵活地重构工作簿，而无需调整 Python 代码：即使你通过插入新行来移动单元格，名称也会粘附在单元格上。定义名称可以设置在全局工作簿范围或本地工作表范围。具有工作表范围的名称的优点在于，你可以复制工作表而不会遇到重复命名范围的冲突。在 Excel 中，你可以通过转到 `公式` > `定义名称` 或选择范围，然后将所需名称写入名称框来手动添加定义名称——这是公式栏左侧的文本框，默认情况下显示单元格地址。以下是如何使用 xlwings 管理定义名称：

```
In [57]: # 工作簿范围是默认范围
         sheet1["A1:B2"].name = "matrix1"
```

```
In [58]: # 对于工作表范围，在工作表名称前加上感叹号
         sheet1["B10:E11"].name = "Sheet1!matrix2"
```

```
In [59]: # 现在你可以通过名称访问范围
         sheet1["matrix1"]
```

```
Out[59]: <Range [Book2]Sheet1!$A$1:$B$2>
```

```
In [60]: # 如果你通过 "sheet1" 对象访问 names 集合，
         # 它只包含该工作表范围的名称
         sheet1.names
```

```
Out[60]: [<Name 'Sheet1!matrix2': =Sheet1!$B$10:$E$11>]
```

```
In [61]: # 如果你通过 "book" 对象访问 names 集合，
         # 它包含所有名称，包括工作簿和工作表范围
         book.names
```

```
Out[61]: [<Name 'matrix1': =Sheet1!$A$1:$B$2>, <Name 'Sheet1!matrix2':
          =Sheet1!$B$10:$E$11>]
```

```
In [62]: # 名称具有各种方法和属性。
         # 例如，你可以获取相应的 range 对象。
         book.names["matrix1"].refers_to_range
```

```
Out[62]: <Range [Book2]Sheet1!$A$1:$B$2>
```

```
In [63]: # 如果你想为常量或公式分配名称，
         # 请使用 "add" 方法
         book.names.add("EURUSD", "=1.1151")
```

```
Out[63]: <Name 'EURUSD': =1.1151>
```

通过转到 `公式` > `名称管理器` 打开名称管理器，查看在 Excel 中生成的定义名称，参见图 9-3。请注意，macOS 上的 Excel 没有名称管理器——相反，请转到 `公式` > `定义名称`，你将看到现有的名称。

![pyfe 0903](img/pyfe_0903.png)

###### 图 9-3. 通过 xlwings 添加一些定义名称后的 Excel 名称管理器

此时，你已经知道如何使用 Excel 工作簿中最常用的组件。这意味着我们可以再次查看第 7 章中的报告案例研究：让我们看看当我们引入 xlwings 时会发生什么变化！

## 案例研究（再次回顾）：Excel 报告



通过 xlwings 真正编辑 Excel 文件的能力，使我们能够处理模板文件，无论这些文件多么复杂或以何种格式存储，都能 100%保留其原有格式——例如，你可以轻松编辑`xlsb`文件，而这是我们在前一章中遇到的任何写入器包目前都不支持的情况。当你查看配套仓库中的`sales_report_openpxyl.py`时，会发现准备`summary` DataFrame 后，我们不得不编写近四十行代码来使用 OpenPyXL 创建一个图表并设置一个 DataFrame 的样式。而使用 xlwings，如示例 9-1 所示，仅需六行代码即可实现相同效果。能够处理 Excel 模板中的格式将为你节省大量工作。然而，这需要付出代价：xlwings 需要安装 Excel 才能运行——如果你只是偶尔在自己的机器上创建这些报告，这通常没问题，但如果你试图在服务器上作为 Web 应用程序的一部分创建报告，这可能就不那么理想了。首先，你需要确保你的 Microsoft Office 许可证涵盖了服务器上的安装；其次，Excel 并非为无人值守的自动化而设计，这意味着你可能会遇到稳定性问题，尤其是在短时间内需要生成大量报告的情况下。话虽如此，我见过不止一个客户成功地这样做了，所以如果出于某种原因你无法使用写入器包，在服务器上运行 xlwings 很可能是一个值得探索的选项。只需确保通过`app = xw.App()`在每个新的 Excel 实例中运行每个脚本，以规避典型的稳定性问题。你可以在配套仓库的`sales_report_xlwings.py`中找到完整的 xlwings 脚本（前半部分与我们使用 OpenPyXL 和 XlsxWriter 时相同）。它也是将读取器包与 xlwings 结合使用的完美示例：虽然 pandas（通过 OpenPyXL 和 xlrd）在从磁盘读取多个文件时更快，但 xlwings 使得填充预格式化模板变得更加容易。

##### 示例 9-1\. sales_report_xlwings.py（仅第二部分）

```
# 打开模板，粘贴数据，自动调整列宽
# 并调整图表数据源。然后以不同的名称保存。
template = xw.Book(this_dir / "xl" / "sales_report_template.xlsx")
sheet = template.sheets["Sheet1"]
sheet["B3"].value = summary
sheet["B3"].expand().columns.autofit()
sheet.charts["Chart 1"].set_source_data(sheet["B3"].expand()[:-1, :-1])
template.save(this_dir / "sales_report_xlwings.xlsx")
```

当你第一次在 macOS 上运行此脚本时（例如在 VS Code 中打开并点击播放按钮），你将需要再次确认一个弹出窗口以授予文件系统访问权限，这是我们在本章前面已经遇到过的情况。使用格式化的 Excel 模板，你可以非常快速地构建漂亮的 Excel 报告。你还可以使用像`autofit`这样的方法，这是写入器包所不具备的，因为它依赖于 Excel 应用程序执行的计算：这允许你根据单元格内容正确设置单元格的宽度和高度。图 9-4 展示了由 xlwings 生成的销售报告的上半部分，其中包含自定义的表头以及应用了`autofit`方法的列。

![pyfe 0904](img/pyfe_0904.png)

###### 图 9-4\. 基于预格式化模板的销售报告表格

当你开始将 xlwings 用于不仅仅是填充模板中的几个单元格时，了解其内部工作原理会很有帮助：下一节将探讨 xlwings 在底层是如何工作的。

# 高级 xlwings 主题

本节将向你展示如何使你的 xlwings 代码高效运行，以及如何解决功能缺失的问题。然而，要理解这些主题，我需要先简要说明 xlwings 如何与 Excel 通信。

## xlwings 基础

xlwings 依赖其他 Python 包与各自操作系统的自动化机制进行通信：

Windows

在 Windows 上，xlwings 依赖于 COM 技术，即*组件对象模型*的缩写。COM 是一种允许两个进程相互通信的标准——在我们的例子中是 Excel 和 Python。xlwings 使用 Python 包[pywin32](https://github.com/mhammond/pywin32)来处理 COM 调用。

macOS

在 macOS 上，xlwings 依赖于*AppleScript*。AppleScript 是苹果公司的脚本语言，用于自动化可编写脚本的应用程序——幸运的是，Excel 就是这样一个可编写脚本的应用程序。为了运行 AppleScript 命令，xlwings 使用 Python 包[appscript](https://github.com/hhas/appscript)。

现在你已经了解了 xlwings 的底层技术，让我们看看如何加速运行缓慢的脚本！

## 提高性能

为了保持你的 xlwings 脚本高效运行，有几种策略：最重要的是将跨应用程序调用保持在绝对最小值。使用原始值是另一种选择，最后，设置正确的`app`属性也可能有所帮助。让我们逐一介绍这些选项！

### 最小化跨应用程序调用

至关重要的是要知道，从 Python 到 Excel 的每一次跨应用程序调用都是“昂贵的”，即缓慢的。因此，应尽可能减少此类调用。最简单的方法是读取和写入整个 Excel 区域，而不是循环遍历单个单元格。在下面的例子中，我们首先通过循环遍历每个单元格来读写 150 个单元格，然后通过一次调用处理整个区域：

```
In [64]: # 添加一个新工作表并写入 150 个值
         # 以便有数据可供操作
         sheet2 = book.sheets.add()
         sheet2["A1"].value = np.arange(150).reshape(30, 5)
```

```
In [65]: %%time
         # 这进行了 150 次跨应用程序调用
         for cell in sheet2["A1:E30"]:
             cell.value += 1
```

```
Wall time: 909 ms
```

```
In [66]: %%time
         # 这只进行了两次跨应用程序调用
         values = sheet2["A1:E30"].options(np.array).value
         sheet2["A1"].value = values + 1
```

```
Wall time: 97.2 ms
```

在 macOS 上，这些数字甚至更为极端，第二种选项在我的机器上比第一种快约五十倍。

### 原始值

xlwings 最初设计时主要关注便利性而非速度。然而，如果你处理的是巨大的单元格区域，你可能会遇到可以通过跳过 xlwings 的数据清理步骤来节省时间的情况：xlwings 在读写数据时会循环遍历每个值，例如，以对齐 Windows 和 macOS 之间的数据类型。通过在`options`方法中使用字符串`raw`作为转换器，你可以跳过此步骤。虽然这应该会使所有操作更快，但除非你在 Windows 上写入大型数组，否则差异可能并不显著。然而，使用原始值意味着你不能再直接使用 DataFrame。相反，你需要将值作为嵌套列表或元组提供。此外，你还需要提供要写入区域的完整地址——仅提供左上角单元格不再足够：

```
In [67]: # 使用原始值时，你必须提供完整的目标区域，
         # sheet["A35"] 不再有效
         sheet1["A35:B36"].options("raw").value = [[1, 2], [3, 4]]
```

### App 属性

根据工作簿的内容，更改`app`对象的属性也可以帮助代码运行得更快。通常，你需要查看以下属性（`myapp`是一个 xlwings `app`对象）：

*   `myapp.screen_updating = False`

*   `myapp.calculation = "manual"`

*   `myapp.display_alerts = False`

在脚本结束时，确保将属性设置回其原始状态。如果你在 Windows 上，通过`xw.App(visible=False)`在隐藏的 Excel 实例中运行脚本，也可能看到轻微的性能提升。



既然你已经知道如何控制性能，接下来让我们看看如何扩展 xlwings 的功能。

## 如何处理缺失的功能

xlwings 为最常用的 Excel 命令提供了 Python 风格的接口，并使其能在 Windows 和 macOS 上运行。然而，Excel 对象模型的许多方法和属性尚未被 xlwings 原生支持——但别灰心！xlwings 允许你通过任何 xlwings 对象的 `api` 属性访问底层的 `pywin32` 对象（在 Windows 上）或 `appscript` 对象（在 macOS 上）。这样，你就能访问整个 Excel 对象模型，但代价是失去了跨平台兼容性。例如，假设你想清除单元格的格式。以下是具体步骤：

*   首先检查该方法是否在 xlwings 的 `range` 对象上可用，例如在 Jupyter notebook 中，在 `range` 对象后输入点号后按 `Tab` 键，运行 `dir(sheet["A1"])`，或搜索 [xlwings API 参考文档](https://docs.xlwings.org/en/stable/api.html)。在 VS Code 中，可用的方法应会自动显示在工具提示中。

*   如果所需功能缺失，请使用 `api` 属性获取底层对象：在 Windows 上，`sheet["A1"].api` 将返回一个 `pywin32` 对象；在 macOS 上，则返回一个 `appscript` 对象。

*   查阅 [Excel VBA 参考文档](https://docs.microsoft.com/en-us/office/vba/api/overview/excel) 中的 Excel 对象模型。要清除区域的格式，你需要找到 [`Range.ClearFormats`](https://docs.microsoft.com/en-us/office/vba/api/excel.range.clearformats) 方法。

*   在 Windows 上，大多数情况下，你可以直接将 VBA 方法或属性用于你的 `api` 对象。如果是一个方法，请确保在 Python 中添加括号：`sheet["A1"].api.ClearFormats()`。如果你在 macOS 上执行此操作，情况会更复杂，因为 `appscript` 使用的语法可能难以猜测。最好的方法是查阅 [xlwings 源代码](https://github.com/xlwings/xlwings/blob/master/DEVELOPER_GUIDE.md) 中的开发者指南。不过，清除单元格格式相对简单：只需对方法名应用 Python 的语法规则，使用小写字母和下划线即可：`sheet["A1"].api.clear_formats()`。

如果你需要确保 `ClearFormats` 在两个平台上都能工作，可以这样做（`darwin` 是 macOS 的内核，`sys.platform` 将其用作名称）：

```python
import sys
if sys.platform.startswith("darwin"):
    sheet["A10"].api.clear_formats()
elif sys.platform.startswith("win"):
    sheet["A10"].api.ClearFormats()
```

无论如何，值得在 xlwings 的 [GitHub 仓库](https://github.com/xlwings/xlwings) 上提交一个 issue，以便在未来版本中包含此功能。

# 结论

本章向你介绍了 Excel 自动化的概念：通过 xlwings，你可以使用 Python 来完成传统上在 VBA 中执行的任务。我们学习了 Excel 对象模型，以及 xlwings 如何让你与 `sheet` 和 `range` 等对象进行交互。掌握了这些知识后，我们回顾了第 7 章中的报告案例研究，并使用 xlwings 填充了一个预格式化的报告模板：这向你展示了将读取包和 xlwings 结合使用的场景。我们还了解了 xlwings 底层使用的库，以便理解如何提高性能和处理缺失的功能。我最喜欢的 xlwings 特性是它在 macOS 上和 Windows 上一样出色。这更加令人兴奋，因为 macOS 上的 Power Query 尚未具备 Windows 版本的所有功能：无论缺少什么，你都应该能够轻松地用 pandas 和 xlwings 的组合来替代。

既然你已经掌握了 xlwings 的基础知识，就可以进入下一章了：在那里，我们将迈出下一步，从 Excel 本身调用 xlwings 脚本，让你能够构建由 Python 驱动的 Excel 工具。

^(1) 在 Windows 上，你需要至少 Excel 2007；在 macOS 上，你需要至少 Excel 2016。或者，你可以安装作为 Microsoft 365 订阅一部分的 Excel 桌面版。请查看你的订阅详情以了解如何操作。

^(2) 有关独立 Excel 实例的更多信息，请参阅[什么是 Excel 实例，为什么这很重要？](https://answers.microsoft.com/en-us/msoffice/forum/msoffice_excel-mso_win10-mso_2016/what-are-excel-instances-and-why-is-this-important/20c39a6f-0857-4033-b713-18bf72e91d8b)。

^(3) 另一个流行的集合是 `tables`。要使用它们，你需要至少 xlwings 0.21.0，详见[文档](https://docs.xlwings.org/en/stable/api.html#xlwings.main.Tables)。

^(4) 带有公式的定义名称也用于 *lambda 函数*，这是一种无需 VBA 或 JavaScript 即可定义用户自定义函数的新方法，微软在 2020 年 12 月宣布将其作为 Microsoft 365 订阅者的新功能。

## 第 10 章. Python 驱动的 Excel 工具

在上一章中，我们学习了如何编写 Python 脚本来自动化 Microsoft Excel。虽然这非常强大，但用户必须习惯使用 Anaconda Prompt 或 VS Code 等编辑器来运行脚本。如果你的工具是给业务用户使用的，情况很可能并非如此。对他们来说，你会希望隐藏 Python 部分，让 Excel 工具感觉像一个普通的启用宏的工作簿。如何用 xlwings 实现这一点是本章的主题：我将首先展示从 Excel 运行 Python 代码的最短路径，然后探讨部署 xlwings 工具的挑战——这也将让我们更详细地了解 xlwings 提供的可用设置。与上一章一样，本章要求你在 Windows 或 macOS 上安装 Microsoft Excel。

## 使用 Excel 作为 xlwings 的前端

*前端*是用户看到并与之交互的应用程序部分。前端的其他常见名称是*图形用户界面*（GUI）或简称*用户界面*（UI）。当我问 xlwings 用户为什么选择用 Excel 而不是构建现代 Web 应用程序来创建他们的工具时，我通常听到的是：“Excel 是我们的用户熟悉的界面”。依赖电子表格单元格可以让用户快速直观地提供输入，这通常比使用一个半成品的 Web 界面效率更高。本节我将首先向你介绍 xlwings Excel 加载项和 xlwings CLI（命令行界面），然后通过 `quickstart` 命令创建我们的第一个项目。最后，我将展示两种从 Excel 调用 Python 代码的方法：点击加载项中的 `Run main` 按钮，以及在 VBA 中使用 `RunPython` 函数。让我们从安装 xlwings Excel 加载项开始吧！

### Excel 加载项

由于 xlwings 包含在 Anaconda 发行版中，在上一章中，我们可以直接在 Python 中运行 xlwings 命令。但是，如果你想从 Excel 调用 Python 脚本，你需要安装 Excel 加载项或将工作簿设置为独立模式。虽然我将在“部署”部分介绍独立模式，但本节将向你展示如何使用加载项。要安装它，请在 Anaconda Prompt 中运行以下命令：

```
 (base)> xlwings addin install
```



每次更新 xlwings 时，你都需要保持 Python 包版本与加载项版本同步。因此，更新 xlwings 时应始终运行两条命令——一条用于 Python 包，另一条用于 Excel 加载项。根据你使用的是 Conda 还是 pip 包管理器，更新 xlwings 安装的方法如下：

Conda（适用于 Anaconda Python 发行版）

```
 (base)> conda update xlwings
(base)> xlwings addin install
```

pip（适用于其他任何 Python 发行版）

```
 (base)> pip install --upgrade xlwings
(base)> xlwings addin install
```

# 防病毒软件

不幸的是，xlwings 加载项有时会被防病毒软件标记为恶意加载项，尤其是在你使用全新版本时。如果这种情况发生在你的机器上，请进入防病毒软件的设置，你应该能够将 xlwings 标记为安全运行。通常，也可以通过软件主页报告此类误报。

当你在 Anaconda Prompt 中输入 `xlwings` 时，你正在使用 xlwings CLI。除了使 xlwings 加载项的安装变得简单外，它还提供了更多命令：我将在需要时介绍它们，但你随时可以在 Anaconda Prompt 中输入 `xlwings` 并按 `Enter` 键来打印可用选项。现在让我们仔细看看 `xlwings addin install` 的作用：

## 安装

加载项的实际安装是通过将 `xlwings.xlam` 从 Python 包的目录复制到 Excel 的 `XLSTART` 文件夹来完成的，这是一个特殊文件夹：Excel 每次启动时都会打开此文件夹中的所有文件。当你在 Anaconda Prompt 上运行 `xlwings addin status` 时，它会打印 `XLSTART` 目录在你的系统上的位置以及加载项是否已安装。

## 配置

当你首次安装加载项时，它还会配置为使用你运行 `install` 命令的 Python 解释器或 Conda 环境：如你在 图 10-1 中所见，`Conda Path` 和 `Conda Env` 的值由 xlwings CLI 自动填充。^(1) 这些值存储在主目录下 `.xlwings` 文件夹中的 `xlwings.conf` 文件中。在 Windows 上，这通常是 `C:\Users\`*`username`*`\.xlwings\xlwings.conf`，在 macOS 上是 `/Users/`*`username`*`/.xlwings/xlwings.conf`。在 macOS 上，以点开头的文件夹和文件默认是隐藏的。当你在 Finder 中时，按键盘快捷键 `Command+Shift+.` 可以切换它们的可见性。

运行安装命令后，你需要重启 Excel 才能在功能区中看到 xlwings 选项卡，如 图 10-1 所示。

![pyfe 1001](img/pyfe_1001.png)

###### 图 10-1\. 运行安装命令后的 xlwings 功能区加载项

# macOS 上的功能区加载项

在 macOS 上，功能区看起来有些不同，因为它缺少关于用户定义函数和 Conda 的部分：虽然 macOS 不支持用户定义函数，但 Conda 环境不需要特殊处理，即在 `Python` 组下配置为 `Interpreter`。

现在你已经安装了 xlwings 加载项，我们需要一个工作簿和一些 Python 代码来测试它。最快的方法是使用 `quickstart` 命令，我将在接下来展示。

## 快速启动命令

为了使创建你的第一个 xlwings 工具尽可能简单，xlwings CLI 提供了 `quickstart` 命令。在 Anaconda Prompt 上，使用 `cd` 命令切换到你想创建第一个项目的目录（例如 `cd Desktop`），然后运行以下命令创建一个名为 `first_project` 的项目：

```
 (base)> xlwings quickstart first_project
```

项目名称必须是有效的 Python 模块名称：它可以包含字符、数字和下划线，但不能包含空格或破折号，并且不能以数字开头。我将在 “RunPython 函数” 中展示如何将 Excel 文件的名称更改为不必遵循这些规则的名称。运行 `quickstart` 命令将在当前目录中创建一个名为 `first_project` 的文件夹。当你在 Windows 的文件资源管理器或 macOS 的 Finder 中打开它时，你会看到两个文件：`first_project.xlsm` 和 `first_project.py`。打开这两个文件——Excel 文件在 Excel 中打开，Python 文件在 VS Code 中打开。从 Excel 运行 Python 代码最简单的方法是使用加载项中的 `Run main` 按钮——让我们看看它是如何工作的！

## 运行主函数

在更详细地查看 `first_project.py` 之前，当 `first_project.xlsm` 是你的活动文件时，点击 xlwings 加载项最左边的 `Run main` 按钮：它会将“Hello xlwings!”写入第一个工作表的 `A1` 单元格。再次点击该按钮，它将变为“Bye xlwings!”。恭喜，你刚刚从 Excel 运行了你的第一个 Python 函数！毕竟，这并不比编写 VBA 宏难多少，对吧？现在让我们看看 示例 10-1 中的 `first_project.py`。

##### 示例 10-1\. first_project.py

```
import xlwings as xw

def main():
    wb = xw.Book.caller() 
    sheet = wb.sheets[0]
    if sheet["A1"].value == "Hello xlwings!":
        sheet["A1"].value = "Bye xlwings!"
    else:
        sheet["A1"].value = "Hello xlwings!"

@xw.func 
def hello(name):
    return f"Hello {name}!"

if __name__ == "__main__": 
    xw.Book("first_project.xlsm").set_mock_caller()
    main()
```

![1](img/#ch10.xhtml_co_python_powered_excel_tools_CO1-1)

`xw.Book.caller()` 是一个 xlwings `book` 对象，它指的是你点击 `Run main` 按钮时活动的 Excel 工作簿。在我们的例子中，它对应于 `xw.Book("first_project.xlsm")`。使用 `xw.Book.caller()` 允许你在文件系统上重命名和移动 Excel 文件，而不会破坏引用。它还确保如果你在多个 Excel 实例中打开工作簿，你正在操作的是正确的工作簿。

![2](img/#ch10.xhtml_co_python_powered_excel_tools_CO1-2)

在本章中，我们将忽略函数 `hello`，因为这将是 第 12 章 的主题。如果你在 macOS 上运行 `quickstart` 命令，你无论如何都不会看到 `hello` 函数，因为用户定义函数仅在 Windows 上受支持。

![3](img/#ch10.xhtml_co_python_powered_excel_tools_CO1-3)

我将在下一章讨论调试时解释最后三行。出于本章的目的，忽略甚至删除第一个函数之后的所有内容。

Excel 加载项中的 `Run main` 按钮是一个便捷功能：它允许你调用与 Excel 文件同名的 Python 模块中名为 `main` 的函数，而无需先向工作簿添加按钮。即使你将工作簿保存为无宏的 `xlsx` 格式，它也能工作。但是，如果你想调用一个或多个不名为 `main` 且不属于与工作簿同名的模块的 Python 函数，你必须改用 VBA 中的 `RunPython` 函数。下一节有详细信息！

## RunPython 函数

如果你需要更多控制如何调用 Python 代码，请使用 VBA 函数 `RunPython`。因此，`RunPython` 要求你的工作簿保存为由 `quickstart` 命令创建的启用宏的工作簿。

# 启用宏

当你打开启用宏的工作簿（`xlsm` 扩展名），例如由 `quickstart` 命令生成的工作簿时，你需要单击“启用内容”（Windows）或“启用宏”（macOS）。在 Windows 上，当你使用配套存储库中的 `xlsm` 文件时，你必须额外单击“启用编辑”，否则 Excel 将无法正确打开从互联网下载的文件。



`RunPython` 接受一个包含 Python 代码的字符串：最常见的情况是，你导入一个 Python 模块并运行其函数之一。当你通过 `Alt+F11`（Windows）或 `Option+F11`（macOS）打开 VBA 编辑器时，你会看到 `quickstart` 命令在一个名为 `Module1` 的 VBA 模块中添加了一个名为 `SampleCall` 的宏，参见 图 10-2。如果你没有看到 `SampleCall`，请在左侧的 VBA 项目树中双击 `Module1`。

![pyfe 1002](img/pyfe_1002.png)

###### 图 10-2. 显示 Module1 的 VBA 编辑器

代码看起来有点复杂，但这只是为了使其动态工作，无论你在运行 `quickstart` 命令时选择什么项目名称。由于我们的 Python 模块名为 `first_project`，你可以用以下易于理解的等效代码替换它：

```
Sub SampleCall()
    RunPython "import first_project; first_project.main()"
End Sub
```

由于在 VBA 中编写多行字符串并不方便，我们使用 Python 接受的分号来代替换行符。有几种方法可以运行此代码：例如，当你在 VBA 编辑器中时，将光标放在 `SampleCall` 宏的任意一行上，然后按 `F5`。然而，通常你会从 Excel 工作表而不是 VBA 编辑器运行代码。因此，请关闭 VBA 编辑器并切换回工作簿。输入 `Alt+F8`（Windows）或 `Option+F8`（macOS）将调出宏菜单：选择 `SampleCall` 并点击 `运行` 按钮。或者，为了使其更用户友好，你可以向 Excel 工作簿添加一个按钮并将其与 `SampleCall` 关联：首先，确保功能区中显示了 `开发工具` 选项卡。如果没有，请转到 `文件` > `选项` > `自定义功能区` 并勾选 `开发工具` 旁边的复选框（在 macOS 上，你需要在 `Excel` > `偏好设置` > `功能区与工具栏` 下找到它）。要插入按钮，请转到 `开发工具` 选项卡，在 `控件` 组中，点击 `插入` > `按钮`（在表单控件下）。在 macOS 上，你会直接看到按钮，而无需先转到 `插入`。当你点击按钮图标时，你的光标会变成一个小十字：用它在你的工作表上绘制一个按钮，按住鼠标左键并拖动以绘制一个矩形。一旦你松开鼠标左键，将出现 `指定宏` 菜单——选择 `SampleCall` 并点击 `确定`。点击你刚刚创建的按钮（在我的例子中它叫 `Button 1`），它将再次运行我们的 `main` 函数，参见 图 10-3。

![pyfe 1003](img/pyfe_1003.png)

###### 图 10-3. 在工作表上绘制按钮

# 表单控件与 ActiveX 控件

在 Windows 上，你有两种类型的控件：表单控件和 ActiveX 控件。虽然你可以使用任一组中的按钮来关联你的 `SampleCall` 宏，但只有来自表单控件的按钮在 macOS 上也能工作。在下一章中，我们将使用矩形作为按钮，使它们看起来更现代一些。

现在让我们看看如何更改 `quickstart` 命令分配的默认名称：回到你的 Python 文件，将其从 `first_project.py` 重命名为 `hello.py`。同时，将你的 `main` 函数重命名为 `hello_world`。确保保存文件，然后通过 `Alt+F11`（Windows）或 `Option+F11`（macOS）再次打开 VBA 编辑器，并按如下方式编辑 `SampleCall` 以反映更改：

```
Sub SampleCall()
    RunPython "import hello; hello.hello_world()"
End Sub
```

回到工作表，点击 `Button 1` 以确保一切仍然正常工作。最后，你可能还想将 Python 脚本和 Excel 文件保存在两个不同的目录中。为了理解其影响，我首先需要谈谈 Python 的 *模块搜索路径*：如果你在代码中导入一个模块，Python 会在各种目录中搜索它。首先，Python 检查是否存在具有此名称的内置模块，如果没有找到，则继续在当前工作目录和所谓的 `PYTHONPATH` 提供的目录中查找。xlwings 会自动将工作簿的目录添加到 `PYTHONPATH`，并允许你通过加载项添加其他路径。要尝试此操作，请将现在名为 `hello.py` 的 Python 脚本移动到你在家目录下创建的名为 `pyscripts` 的文件夹中：在我的例子中，在 Windows 上是 `C:\Users\felix\pyscripts`，在 macOS 上是 `/Users/felix/pyscripts`。当你现在再次点击按钮时，你将在弹出窗口中看到以下错误：

```
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'first_project'
```

要修复此问题，只需将 `pyscripts` 目录的路径添加到 xlwings 功能区中的 `PYTHONPATH` 设置中，参见 图 10-4。当你现在再次点击按钮时，它将再次工作。

![pyfe 1004](img/pyfe_1004.png)

###### 图 10-4. PYTHONPATH 设置

我还没有谈到的是 Excel 工作簿的名称：一旦你的 `RunPython` 函数调用使用了像 `first_project` 这样的显式模块名称，而不是 `quickstart` 添加的代码，你就可以自由地将你的 Excel 工作簿重命名为任何你想要的名称。

如果你开始一个新的 xlwings 项目，依赖 `quickstart` 命令是最简单的方法。但是，如果你有一个现有的工作簿，你可能更喜欢手动设置它。让我们看看如何操作！

### 不使用 quickstart 命令的 RunPython

如果你想在未通过 `quickstart` 命令创建的现有工作簿中使用 `RunPython` 函数，你需要手动处理 `quickstart` 命令通常为你完成的事情。请注意，以下步骤仅适用于 `RunPython` 调用，而不适用于当你想使用 `Run main` 按钮时：

1.  首先，确保将你的工作簿保存为启用宏的工作簿，扩展名为 `xlsm` 或 `xlsb`。

2.  添加一个 VBA 模块：通过 `Alt+F11`（Windows）或 `Option+F11`（macOS）打开 VBA 编辑器，并确保在左侧的树视图中选择你的工作簿的 `VBAProject`，然后右键单击它并选择 `插入` > `模块`，参见 图 10-5。这将插入一个空的 VBA 模块，你可以在其中编写包含 `RunPython` 调用的 VBA 宏。

    ![pyfe 1005](img/pyfe_1005.png)

    ###### 图 10-5. 添加 VBA 模块

3.  添加对 xlwings 的引用：`RunPython` 是 xlwings 加载项的一部分函数。要使用它，你需要确保在你的 VBA 项目中设置了对 `xlwings` 的引用。同样，首先在 VBA 编辑器左侧的树视图中选择正确的工作簿，然后转到 `工具` > `引用` 并勾选 xlwings 的复选框，参见 图 10-6。

    ![pyfe 1006](img/pyfe_1006.png)

    ###### 图 10-6. RunPython 需要对 xlwings 的引用

你的工作簿现在可以再次与 `RunPython` 调用一起使用了。一旦一切在你的机器上正常工作，下一步通常是在你的同事的机器上使其工作——让我们通过几个选项来使这部分更容易！

# 部署

在软件开发中，术语 *部署* 指的是分发和安装软件，以便最终用户能够使用它。对于 xlwings 工具，了解哪些依赖项是必需的以及哪些设置可以使部署更容易会有所帮助。我将从最重要的依赖项 Python 开始，然后查看已设置为独立模式以摆脱 xlwings Excel 加载项的工作簿。我将通过更仔细地了解 xlwings 的配置工作方式来结束本节。

## Python 依赖项



要运行 xlwings 工具，您的最终用户必须安装 Python。但即使他们尚未安装 Python，也并不意味着没有简便的安装方法。以下是几种可选方案：

## Anaconda

指导您的用户下载并安装 Anaconda 发行版。为稳妥起见，您需要约定一个特定的 Anaconda 版本，以确保他们使用的包含包版本与您一致。如果您仅使用 Anaconda 中包含的包，这是一个不错的选择。

## 共享驱动器

如果您有一个速度尚可的共享驱动器，或许可以直接将 Python 安装在上面，这样所有人都无需本地安装 Python 即可使用工具。

## 冻结可执行文件

在 Windows 上，xlwings 允许您使用*冻结可执行文件*，即包含 Python 及所有依赖项的 `.exe` 扩展名文件。一个流行的生成冻结可执行文件的包是 [PyInstaller](https://www.pyinstaller.org/)。冻结可执行文件的优点在于它们只打包程序所需的内容，并且可以生成单个文件，从而简化分发过程。有关如何使用冻结可执行文件的更多详情，请参阅 [xlwings 文档](https://docs.xlwings.org/en/stable/deployment.html#runfrozenpython)。请注意，当您将 xlwings 用于用户定义函数（我将在第 12 章中介绍的功能）时，冻结可执行文件将无法工作。

虽然 Python 是硬性要求，但 xlwings 加载项的安装则不是，接下来我将解释这一点。

## 独立工作簿：摆脱 xlwings 加载项

在本章中，我们一直依赖 xlwings 加载项来调用 Python 代码，无论是通过点击 `Run main` 按钮还是使用 `RunPython` 函数。即使 xlwings CLI 使得安装加载项变得容易，对于不习惯使用 Anaconda Prompt 的技术能力较弱的用户来说，这可能仍然是个麻烦。此外，由于 xlwings 加载项和 xlwings Python 包需要版本一致，您可能会遇到冲突：您的接收者已经安装了 xlwings 加载项，但版本与您的工具所需不同。不过有一个简单的解决方案：xlwings 并不强制要求 Excel 加载项，而是可以设置为*独立工作簿*。在这种情况下，加载项的 VBA 代码直接存储在您的工作簿中。与往常一样，设置所有内容最简单的方法是使用 `quickstart` 命令，这次加上 `--standalone` 标志：

```
(base)> xlwings quickstart second_project --standalone
```

当您在 Excel 中打开生成的 `second_project.xlsm` 工作簿并按下 `Alt+F11`（Windows）或 `Option+F11`（macOS）时，您将看到替代加载项所需的 `xlwings` 模块和 `Dictionary` 类模块。最重要的是，独立项目不得再引用 xlwings。虽然使用 `--standalone` 标志时会自动配置，但如果您想转换现有工作簿，则必须手动移除引用：在 VBA 编辑器中转到 `工具` > `引用`，并取消选中 `xlwings` 的复选框。

## 构建自定义加载项

虽然本节向您展示了如何摆脱对 xlwings 加载项的依赖，但有时您可能希望构建自己的加载项用于部署。如果您想在多个不同的工作簿中使用相同的宏，这很有意义。有关如何构建自定义加载项的说明，请参阅 [xlwings 文档](https://docs.xlwings.org/en/latest/customaddin.html)。

在探讨了 Python 和加载项之后，现在让我们更深入地了解 xlwings 的配置是如何工作的。

## 配置层次结构

如本章开头所述，功能区将其配置存储在用户主目录下的 `.xlwings\xlwings.conf` 中。*配置*由各个*设置*组成，例如我们本章开头已经遇到的 `PYTHONPATH`。您在加载项中设置的设置可以在目录和工作簿级别被覆盖——xlwings 按以下位置和顺序查找设置：

### 工作簿配置

首先，xlwings 查找名为 `xlwings.conf` 的工作表。这是配置工作簿以进行部署的推荐方式，因为您无需处理额外的配置文件。当您运行 `quickstart` 命令时，它会在名为 `_xlwings.conf` 的工作表上创建一个示例配置：移除名称中的前导下划线以激活它。如果您不想使用它，可以随意删除该工作表。

### 目录配置

接下来，xlwings 在与 Excel 工作簿相同的目录中查找名为 `xlwings.conf` 的文件。

### 用户配置

最后，xlwings 在用户主目录的 `.xlwings` 文件夹中查找名为 `xlwings.conf` 的文件。通常，您不会直接编辑此文件——相反，每当您更改设置时，加载项会创建并编辑它。

如果 xlwings 在这三个位置都没有找到任何设置，它将回退到默认值。

当您通过 Excel 加载项编辑设置时，它会自动编辑 `xlwings.conf` 文件。如果您想直接编辑该文件，请查阅 [xlwings 文档](https://docs.xlwings.org/en/stable/addin.html) 以了解确切的格式和可用设置，但接下来我将指出在部署上下文中最有用的设置。

## 设置

最关键的设置无疑是 Python 解释器——如果您的 Excel 工具找不到正确的 Python 解释器，一切都不会工作。`PYTHONPATH` 设置允许您控制放置 Python 源文件的位置，而 `Use UDF Server` 设置在 Windows 上使 Python 解释器在调用之间保持运行，这可以大大提高性能。

### Python 解释器

xlwings 依赖于本地安装的 Python。然而，这并不一定意味着您的 xlwings 工具的接收者需要在使用工具之前进行复杂的配置。如前所述，您可以告诉他们使用默认设置安装 Anaconda 发行版，这将安装在用户主目录中。如果您在配置中使用*环境变量*，xlwings 将找到正确的 Python 解释器路径。环境变量是在用户计算机上设置的变量，允许程序查询特定于此环境的信息，例如当前用户的主文件夹名称。例如，在 Windows 上，将 `Conda Path` 设置为 `%USERPROFILE%\anaconda3`，在 macOS 上，将 `Interpreter_Mac` 设置为 `$HOME/opt/anaconda3/bin/python`。这些路径随后将动态解析为 Anaconda 的默认安装路径。

### PYTHONPATH

默认情况下，xlwings 在与 Excel 文件相同的目录中查找 Python 源文件。当您将工具交给不熟悉 Python 的用户时，这可能并不理想，因为他们在移动 Excel 文件时可能会忘记将两个文件放在一起。相反，您可以将 Python 源文件放在一个专用文件夹中（这可以在共享驱动器上），并将此文件夹添加到 `PYTHONPATH` 设置中。或者，您也可以将源文件放在已经是 Python 模块搜索路径一部分的路径上。实现这一点的一种方法是将您的源代码作为 Python 包分发——安装它会将其放置在 Python 的 `site-packages` 目录中，Python 将在那里找到您的代码。有关如何构建 Python 包的更多信息，请参阅 [Python 打包用户指南](https://packaging.python.org/tutorials/packaging-projects)。

### RunPython：使用 UDF 服务器（仅限 Windows）



你可能已经注意到，`RunPython` 调用可能相当缓慢。这是因为 xlwings 会启动一个 Python 解释器，运行 Python 代码，最后再关闭解释器。在开发阶段这可能问题不大，因为它确保每次调用 `RunPython` 命令时都从头加载所有模块。然而，一旦你的代码稳定下来，你可能想激活 `RunPython: Use UDF Server` 复选框（仅在 Windows 上可用）。这将使用与用户定义函数相同的 Python 服务器（第 12 章的主题），并在调用之间保持 Python 会话运行，这将快得多。但请注意，代码更改后，你需要点击功能区中的 `Restart UDF Server` 按钮。

# 结论

本章首先向你展示了从 Excel 运行 Python 代码是多么简单：安装 Anaconda 后，你只需运行 `xlwings addin install`，然后运行 `xlwings quickstart myproject`，就可以点击 xlwings 插件中的 `Run main` 按钮或使用 `RunPython` VBA 函数了。第二部分介绍了一些设置，使你更容易将 xlwings 工具部署给最终用户。xlwings 预装在 Anaconda 中这一事实，大大降低了新用户的入门门槛。

在本章中，我们仅仅使用了 hello world 示例来学习一切是如何工作的。下一章将在此基础上构建 Python Package Tracker，一个功能齐全的商业应用程序。

^(1) 如果你使用的是 macOS 或非 Anaconda 的 Python 发行版，它将配置 `Interpreter` 而不是 Conda 设置。

# 第 11 章. Python 包追踪器

在本章中，我们将创建一个典型的商业应用程序，它从互联网下载数据并将其存储在数据库中，然后在 Excel 中进行可视化。这将帮助你理解 xlwings 在此类应用程序中扮演的角色，并让你了解使用 Python 连接外部系统是多么容易。为了构建一个接近真实应用但又相对易于理解的项目，我设计了 *Python 包追踪器*，一个显示给定 Python 包每年发布数量的 Excel 工具。尽管这是一个案例研究，但你可能会发现这个工具对于了解某个 Python 包是否在积极开发中很有用。

在熟悉应用程序之后，我们将讨论一些需要理解的主题，以便能够跟随其代码：我们将了解如何从互联网下载数据以及如何与数据库交互，然后学习如何在 Python 中处理异常，这是应用程序开发中的一个重要概念。完成这些准备工作后，我们将逐一介绍 Python 包追踪器的各个组件，看看它们是如何协同工作的。最后，我们将探讨如何调试 xlwings 代码。与前两章一样，本章要求你在 Windows 或 macOS 上安装 Microsoft Excel。让我们开始试用 Python 包追踪器吧！

# 我们将构建什么

前往配套代码库，你会找到 `packagetracker` 文件夹。该文件夹中有几个文件，但现在只需打开 Excel 文件 `packagetracker.xlsm` 并转到 `Database` 工作表：我们首先需要将一些数据放入数据库中，以便有内容可供处理。如 图 11-1 所示，输入一个包名，例如 “xlwings”，然后点击 `Add Package`。你可以选择 [Python 包索引](https://pypi.org) (PyPI) 上存在的任何包名。

# macOS：确认访问文件夹

在 macOS 上添加第一个包时，你必须确认一个弹出窗口，以便应用程序可以访问 `packagetracker` 文件夹。这与我们在 第 9 章 中遇到的弹出窗口相同。

![pyfe 1101](img/pyfe_1101.png)

###### 图 11-1. Python 包追踪器（Database 工作表）

如果一切按计划进行，你将在输入包名的右侧看到消息 “Added xlwings successfully”。此外，你将在 `Update Database` 部分下方看到一个 `Last updated` 时间戳，以及一个更新的 `Log` 部分，其中显示它已成功下载 xlwings 并将其存储到数据库中。让我们再做一次，添加 pandas 包，这样我们就有更多数据可以操作了。现在，切换到 `Tracker` 工作表，从单元格 `B5` 的下拉菜单中选择 xlwings，然后点击 `Show History`。你的屏幕现在应该类似于 图 11-2，显示该包的最新版本以及一个显示历年发布数量的图表。

![pyfe 1102](img/pyfe_1102.png)

###### 图 11-2. Python 包追踪器（Tracker 工作表）

你现在可以返回 `Database` 工作表并添加其他包。每当你想用 PyPI 的最新信息更新数据库时，点击 `Update Database` 按钮：这将使你的数据库与 PyPI 的最新数据同步。

在从用户角度了解了 Python 包追踪器的工作原理后，现在让我向你介绍其核心功能。

# 核心功能

在本节中，我将向你介绍 Python 包追踪器的核心功能：如何通过 Web API 获取数据以及如何查询数据库。我还将向你展示如何处理异常，这是编写应用程序代码时不可避免会遇到的话题。让我们从 Web API 开始！

## Web API

Web API 是应用程序从互联网获取数据最流行的方式之一：API 代表 *应用程序编程接口*，它定义了你如何以编程方式与应用程序交互。因此，Web API 是通过网络（通常是互联网）访问的 API。为了理解 Web API 的工作原理，让我们退一步，看看（简化地说）当你在浏览器中打开一个网页时会发生什么：在地址栏输入 URL 后，你的浏览器会向服务器发送一个 *GET 请求*，请求你想要的网页。GET 请求是 HTTP 协议的一种方法，你的浏览器使用它与服务器通信。当服务器收到请求时，它会通过发回请求的 HTML 文档来响应，你的浏览器会显示该文档：*瞧*，你的网页已加载。HTTP 协议还有其他各种方法，除了 GET 请求之外，最常见的是 *POST 请求*，用于向服务器发送数据，例如当你在网页上填写联系表单时。

虽然服务器返回格式良好的 HTML 页面以与人类交互是有意义的，但应用程序并不关心设计，只对数据感兴趣。因此，对 Web API 的 GET 请求就像请求网页一样工作，但你通常会以 *JSON* 格式而不是 HTML 格式获得数据。JSON 代表 *JavaScript 对象表示法*，是一种几乎每种编程语言都能理解的数据结构，这使其成为在不同系统之间交换数据的理想选择。尽管该表示法使用 JavaScript 语法，但它与 Python 中使用（嵌套）字典和列表的方式非常接近。区别如下：

*   JSON 只接受双引号作为字符串

*   JSON 使用 `null`，而 Python 使用 `None`

*   JSON 使用小写的 `true` 和 `false`，而在 Python 中它们是大写的

*   JSON 只接受字符串作为键，而 Python 字典接受各种对象作为键

标准库中的 `json` 模块允许你将 Python 字典转换为 JSON 字符串，反之亦然：

```
In [1]: import json
```



```
In [2]: # 一个 Python 字典...
        user_dict = {"name": "Jane Doe",
                     "age": 23,
                     "married": False,
                     "children": None,
                     "hobbies": ["hiking", "reading"]}
```

```
In [3]: # ...通过 json.dumps（"dump string"）转换为 JSON 字符串。
        # "indent" 参数是可选的，用于美化打印输出。
        user_json = json.dumps(user_dict, indent=4)
        print(user_json)
```

```
{
    "name": "Jane Doe",
    "age": 23,
    "married": false,
    "children": null,
    "hobbies": [
        "hiking",
        "reading"
    ]
}
```

```
In [4]: # 将 JSON 字符串转换回原生 Python 数据结构
        json.loads(user_json)
```

```
Out[4]: {'name': 'Jane Doe',
         'age': 23,
         'married': False,
         'children': None,
         'hobbies': ['hiking', 'reading']}
```

使用 Web API 通常非常简单（我们稍后会看到如何在 Python 中实现这一点），并且几乎每个服务都提供一个。如果你想下载你最喜欢的 Spotify 播放列表，你需要发出以下 GET 请求，参见 [Spotify Web API 参考](https://developer.spotify.com/documentation/web-api/reference/playlists/get-playlist)：

```
GET https://api.spotify.com/v1/playlists/playlist_id
```

或者，如果你想获取你最近的 Uber 行程信息，你需要运行以下 GET 请求，参见 [Uber REST API](https://developer.uber.com/docs/riders/references/api/v1.2/history-get)：

```
GET https://api.uber.com/v1.2/history
```

然而，要使用这些 API，你需要进行身份验证，这通常意味着你需要一个账户和一个可以随请求一起发送的令牌。对于 Python 包追踪器，我们需要从 PyPI 获取数据以获取特定包的发布信息。幸运的是，PyPI 的 Web API 不需要任何身份验证，所以我们少了一件需要担心的事情。当你查看 [PyPI JSON API 文档](https://warehouse.pypa.io/api-reference/json.html) 时，你会看到只有两个 *端点*，即附加到公共 *基础 URL* `https://pypi.org/pypi` 的 URL 片段：

```
GET /project_name/json
GET /project_name/version/json
```

第二个端点提供的信息与第一个相同，但仅针对特定版本。对于 Python 包追踪器，第一个端点就足以获取包过去发布的详细信息，所以让我们看看这是如何工作的：在 Python 中，与 Web API 交互的一种简单方法是使用预装在 Anaconda 中的 Requests 包。运行以下命令以获取关于 pandas 的 PyPI 数据：

```
In [5]: import requests
```

```
In [6]: response = requests.get("https://pypi.org/pypi/pandas/json")
        response.status_code
```

```
Out[6]: 200
```

每个响应都带有一个 HTTP 状态码：例如，`200` 表示 *OK*，`404` 表示 *Not Found*。你可以在例如 [Mozilla 网络文档](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) 上查找完整的 HTTP 响应状态码列表。你可能熟悉状态码 `404`，因为你的浏览器有时会在你点击一个失效链接或输入一个不存在的地址时显示它。类似地，如果你运行一个 GET 请求，而包名在 PyPI 上不存在，你也会得到一个 `404` 状态码。要查看响应的内容，最简单的方法是调用响应对象的 `json` 方法，它会将响应的 JSON 字符串转换为 Python 字典：

```
In [7]: response.json()
```

响应非常长，所以我在这里打印一个简短的子集，以便你理解其结构：

```
Out[7]: {
            'info': {
                'bugtrack_url': None,
                'license': 'BSD',
                'maintainer': 'The PyData Development Team',
                'maintainer_email': 'pydata@googlegroups.com',
                'name': 'pandas'
            },
            'releases': {
                '0.1': [
                    {
                        'filename': 'pandas-0.1.tar.gz',
                        'size': 238458,
                        'upload_time': '2009-12-25T23:58:31'
                    },
                    {
                        'filename': 'pandas-0.1.win32-py2.5.exe',
                        'size': 313639,
                        'upload_time': '2009-12-26T17:14:35'
                    }
                ]
            }
        }
```

要获取包含所有发布版本及其日期的列表（这是 Python 包追踪器所需要的），我们可以运行以下代码来遍历 `releases` 字典：

```
In [8]: releases = []
        for version, files in response.json()['releases'].items():
            releases.append(f"{version}: {files[0]['upload_time']}")
        releases[:3]  # 显示列表的前 3 个元素
```

```
Out[8]: ['0.1: 2009-12-25T23:58:31',
         '0.10.0: 2012-12-17T16:52:06',
         '0.10.1: 2013-01-22T05:22:09']
```

请注意，我们任意地从列表中出现的第一个包中选取发布的时间戳。一个特定的发布通常有多个包，以适应不同的 Python 版本和操作系统。总结这个话题，你可能还记得 第 5 章 中 pandas 有一个 `read_json` 方法，可以直接从 JSON 字符串返回一个 DataFrame。然而，这在这里对我们没有帮助，因为来自 PyPI 的响应结构无法直接转换为 DataFrame。

这是对 Web API 的简短介绍，以理解它们在 Python 包追踪器代码库中的用途。现在让我们看看如何与数据库通信，这是我们在应用程序中使用的另一个外部系统！

## 数据库

为了能够在没有互联网连接时使用来自 PyPI 的数据，你需要在下载后存储它。虽然你可以将 JSON 响应作为文本文件存储在磁盘上，但一个更舒适的解决方案是使用数据库：这允许你以简单的方式查询数据。Python 包追踪器使用 [SQLite](https://www.sqlite.org)，一个 *关系型数据库*。关系型数据库系统因其 *关系* 而得名，这指的是数据库表本身（而不是表之间的关系，这是一个常见的误解）：它们的最高目标是数据完整性，它们通过将数据分割到不同的表中（这个过程称为 *规范化*）并应用约束来避免不一致和冗余的数据来实现这一目标。关系型数据库使用 SQL（*结构化查询语言*）来执行数据库查询，最流行的基于服务器的关系型数据库系统包括 [Oracle](https://www.oracle.com/database)、[SQL Server](https://www.microsoft.com/sql-server)、[PostgreSQL](https://www.postgresql.org) 和 [MySQL](https://www.mysql.com)。作为 Excel 用户，你可能也熟悉基于文件的 [Microsoft Access](https://www.microsoft.com/access) 数据库。

SQLite，我们将要使用的数据库，是一个像 Microsoft Access 一样的基于文件的数据库。然而，与仅在 Windows 上工作的 Microsoft Access 不同，SQLite 在 Python 支持的所有平台上都能工作。另一方面，SQLite 不允许你构建像 Microsoft Access 那样的用户界面，但 Excel 在这部分可以派上用场。

现在让我们看看包追踪器数据库的结构，然后了解如何使用 Python 连接到数据库并进行 SQL 查询。然后，作为关于数据库介绍的总结，我们将看看 SQL 注入，这是数据库驱动应用程序的一个常见漏洞。

### 包追踪器数据库



Python 包追踪器的数据库结构非常简单，仅包含两张表：`packages` 表存储包名，`package_versions` 表存储版本字符串和上传日期。这两张表通过 `package_id` 字段关联：`package_versions` 表中并未存储 `package_name`，而是通过*规范化*设计将其存放在 `packages` 表中。这种设计消除了冗余数据——例如，修改名称只需在数据库中更新单个字段即可。要直观了解加载了 xlwings 和 pandas 包后的数据库结构，请参阅表 11-1 和表 11-2。

表 11-1. packages 表

| package_id | package_name |
| --- | --- |
| `1` | `xlwings` |
| `2` | `pandas` |

表 11-2. package_versions 表（每个 package_id 的前三行数据）

| package_id | version_string | uploaded_at |
| --- | --- | --- |
| `1` | `0.1.0` | `2014-03-19 18:18:49.000000` |
| `1` | `0.1.1` | `2014-06-27 16:26:36.000000` |
| `1` | `0.2.0` | `2014-07-29 17:14:22.000000` |
| `...` | `...` | `...` |
| `2` | `0.1` | `2009-12-25 23:58:31.000000` |
| `2` | `0.2beta` | `2010-05-18 15:05:11.000000` |
| `2` | `0.2b1` | `2010-05-18 15:09:05.000000` |
| `...` | `...` | `...` |

图 11-3 是数据库关系图，以示意图形式再次展示了这两张表。你可以从中读取表名和列名，并了解主键和外键的信息：

主键

关系型数据库要求每张表都有一个*主键*。主键是一个或多个列，用于唯一标识一行（一行也称为一条*记录*）。在 `packages` 表中，主键是 `package_id`；在 `package_versions` 表中，主键是一个所谓的*复合键*，即 `package_id` 和 `version_string` 的组合。

外键

`package_versions` 表中的 `package_id` 列是 `packages` 表中同名列的*外键*，由连接两张表的线段表示：外键是一种约束，在我们的例子中，它确保 `packages_versions` 表中的每个 `package_id` 都存在于 `packages` 表中——这保证了数据的完整性。连接线右端的分支符号表示关系的性质：一个 `package` 可以拥有多个 `package_versions`，这被称为*一对多*关系。

![pyfe 1103](img/pyfe_1103.png)

###### 图 11-3. 数据库关系图（主键为粗体）

要查看数据库表的内容并运行 SQL 查询，你可以安装一个名为 SQLite 的 VS Code 扩展（详情请参阅 [SQLite 扩展文档](https://marketplace.visualstudio.com/items?itemName=alexcvzz.vscode-sqlite)），或者使用众多专用的 SQLite 管理软件之一。不过，我们将使用 Python 来运行 SQL 查询。首先，让我们看看如何连接到数据库！

### 数据库连接

要从 Python 连接到数据库，你需要一个*驱动程序*，即一个知道如何与你所使用的数据库通信的 Python 包。每个数据库需要不同的驱动程序，每个驱动程序使用不同的语法，但幸运的是，有一个强大的包叫做 [SQLAlchemy](https://www.sqlalchemy.org/)，它抽象了不同数据库和驱动程序之间的大部分差异。SQLAlchemy 主要用作*对象关系映射器*（ORM），它将你的数据库记录转换为 Python 对象，许多开发者（尽管不是全部）认为这种概念更自然。为了简单起见，我们忽略 ORM 功能，只使用 SQLAlchemy 来简化原始 SQL 查询的运行。当你使用 pandas 以 DataFrame 的形式读写数据库表时，SQLAlchemy 也在后台被使用——从 pandas 运行数据库查询涉及三个层次的包：pandas、SQLAlchemy 和数据库驱动程序，参见图 11-4。你可以从这三个层次中的任何一个运行数据库查询。

![pyfe 1104](img/pyfe_1104.png)

###### 图 11-4. 从 Python 访问数据库

表 11-3 展示了 SQLAlchemy 默认使用的驱动程序（某些数据库可以使用多个驱动程序）。它还提供了数据库连接字符串的格式——我们稍后运行实际 SQL 查询时会用到连接字符串。

表 11-3. SQLAlchemy 默认驱动程序和连接字符串

| 数据库 | 默认驱动程序 | 连接字符串 |
| --- | --- | --- |
| SQLite | `sqlite3` | `sqlite:///`*`filepath`* |
| PostgreSQL | `psycopg2` | `postgresql://`*`username`*`:`*`password`*`@`*`host`*`:`*`port`*`/`*`database`* |
| MySQL | `mysql-python` | `mysql://`*`username`*`:`*`password`*`@`*`host`*`:`*`port`*`/`*`database`* |
| Oracle | `cx_oracle` | `oracle://`*`username`*`:`*`password`*`@`*`host`*`:`*`port`*`/`*`database`* |
| SQL Server | `pyodbc` | `mssql+pyodbc://`*`username`*`:`*`password`*`@`*`host`*`:`*`port`*`/`*`database`* |

除了 SQLite，连接数据库通常需要密码。由于连接字符串是 URL，如果你的密码包含特殊字符，你必须使用其 URL 编码版本。以下是如何打印密码的 URL 编码版本：

```
In [9]: import urllib.parse
```

```
In [10]: urllib.parse.quote_plus("pa$$word")
```

```
Out[10]: 'pa%24%24word'
```

在介绍了 pandas、SQLAlchemy 和数据库驱动程序这三个我们可以连接数据库的层次之后，让我们通过几个 SQL 查询来看看它们在实践中如何比较！

### SQL 查询

即使你是 SQL 新手，也应该能轻松理解我将在以下示例和 Python 包追踪器中使用的几个 SQL 查询。SQL 是一种*声明式语言*，这意味着你告诉数据库*你想要什么*，而不是*怎么做*。有些查询读起来几乎像纯英语：

```
SELECT * FROM packages
```

这告诉数据库你想*从 packages 表中选择所有列*。在生产代码中，你不应该使用通配符 `*`（表示*所有列*），而应该明确指定每一列，因为这样可以减少查询出错的可能性：

```
SELECT package_id, package_name FROM packages
```

# 数据库查询 vs. pandas DataFrame

SQL 是一种*基于集合*的语言，这意味着你操作的是一组行，而不是逐行循环。这与你使用 pandas DataFrame 的方式非常相似。SQL 查询：

```
SELECT package_id, package_name FROM packages
```

对应于以下 pandas 表达式（假设 `packages` 是一个 DataFrame）：

```
packages.loc[:, ["package_id", "package_name"]]
```

以下代码示例使用了你可以在配套代码仓库的 `packagetracker` 文件夹中找到的 `packagetracker.db` 文件。这些示例假设你已经像我在本章开头所做的那样，通过 Python 包追踪器的 Excel 前端将 xlwings 和 pandas 添加到了数据库中——否则你将只得到空结果。按照图 11-4 从下往上的顺序，我们将首先直接从驱动程序运行 SQL 查询，然后使用 SQLAlchemy，最后使用 pandas：

```
In [11]: # 让我们从导入开始
         import sqlite3
         from sqlalchemy import create_engine
         import pandas as pd
```

```
In [12]: # 我们的 SQL 查询："从 packages 表中选择所有列"
         sql = "SELECT * FROM packages"
```



```
In [13]: # 选项 1：数据库驱动程序（sqlite3 是标准库的一部分）
         # 将连接用作上下文管理器会自动提交事务，
         # 或在发生错误时回滚事务。
         with sqlite3.connect("packagetracker/packagetracker.db") as con:
             cursor = con.cursor()  # 我们需要一个游标来运行 SQL 查询
             result = cursor.execute(sql).fetchall()  # 返回所有记录
         result
```

```
Out[13]: [(1, 'xlwings'), (2, 'pandas')]
```

```
In [14]: # 选项 2：SQLAlchemy
         # "create_engine"需要你的数据库连接字符串。
         # 在这里，我们可以将查询作为连接对象的方法来执行。
         engine = create_engine("sqlite:///packagetracker/packagetracker.db")
         with engine.connect() as con:
             result = con.execute(sql).fetchall()
         result
```

```
Out[14]: [(1, 'xlwings'), (2, 'pandas')]
```

```
In [15]: # 选项 3：pandas
         # 向"read_sql"提供表名可以读取整个表。
         # Pandas 需要一个 SQLAlchemy 引擎，我们从上一个示例中复用它。
         df = pd.read_sql("packages", engine, index_col="package_id")
         df
```

```
Out[15]:            package_name
         package_id
         1               xlwings
         2                pandas
```

```
In [16]: # "read_sql"也接受 SQL 查询
         pd.read_sql(sql, engine, index_col="package_id")
```

```
Out[16]:            package_name
         package_id
         1               xlwings
         2                pandas
```

```
In [17]: # DataFrame 方法"to_sql"将 DataFrame 写入表
         # "if_exists"必须是"fail"、"append"或"replace"
         # 它定义了当表已存在时会发生什么
         df.to_sql("packages2", con=engine, if_exists="append")
```

```
In [18]: # 上一条命令创建了一个新表"packages2"并插入了 DataFrame df 中的记录，
         # 我们可以通过读回它来验证
         pd.read_sql("packages2", engine, index_col="package_id")
```

```
Out[18]:            package_name
         package_id
         1               xlwings
         2                pandas
```

```
In [19]: # 让我们通过 SQLAlchemy 运行"drop table"命令来再次删除该表
         with engine.connect() as con:
             con.execute("DROP TABLE packages2")
```

你应该使用数据库驱动程序、SQLAlchemy 还是 pandas 来运行查询，这在很大程度上取决于你的个人偏好：我个人喜欢使用 SQLAlchemy 所带来的细粒度控制，并且很享受能够使用相同的语法操作不同的数据库。另一方面，pandas 的`read_sql`很方便，可以将查询结果以 DataFrame 的形式获取。

# SQLite 中的外键

有点令人惊讶的是，SQLite 在运行查询时默认不遵守外键约束。但是，如果你使用 SQLAlchemy，你可以轻松地强制执行外键约束，参见[SQLAlchemy 文档](https://docs.sqlalchemy.org/en/latest/dialects/sqlite.html#foreign-key-support)。如果你从 pandas 运行查询，这同样有效。你可以在配套代码仓库的`packagetracker`文件夹中的`database.py`模块顶部找到相应的代码。

既然你知道了如何运行简单的 SQL 查询，让我们通过了解 SQL 注入来结束本节，SQL 注入可能对你的应用程序构成安全风险。

### SQL 注入

如果你没有妥善保护你的 SQL 查询，恶意用户可以通过在数据输入字段中注入 SQL 语句来运行任意 SQL 代码：例如，他们不是在 Python 包跟踪器的下拉菜单中选择像`xlwings`这样的包名，而是可能发送一条会改变你预期查询的 SQL 语句。这可能会暴露敏感信息或执行破坏性操作，比如删除表。你如何防止这种情况？让我们首先看一下当包跟踪器在你选择`xlwings`并点击`Show History`时运行的以下数据库查询：^(1)

```sql
SELECT v.uploaded_at, v.version_string
FROM packages p
INNER JOIN package_versions v ON p.package_id = v.package_id
WHERE p.package_id = 1
```

这个查询将两个表连接在一起，并只返回`package_id`为`1`的行。为了帮助你根据我们在第 5 章中学到的内容来理解这个查询：如果`packages`和`package_versions`是 pandas DataFrame，你可以这样写：

```python
df = packages.merge(package_versions, how="inner", on="package_id")
df.loc[df["package_id"] == 1, ["uploaded_at", "version_string"]]
```

很明显，`package_id`需要是一个变量，而我们现在有一个硬编码的`1`来根据所选包返回正确的行。了解了第 3 章中的 f-string，你可能会想这样修改 SQL 查询的最后一行：

```python
f"WHERE p.package_id = {package_id}"
```

虽然这在技术上可行，但你绝不能这样做，因为它为 SQL 注入打开了大门：例如，有人可能发送`'1 OR TRUE'`而不是一个代表`package_id`的整数。生成的查询将返回整个表的行，而不仅仅是`package_id`为`1`的行。因此，始终使用 SQLAlchemy 为你提供的占位符语法（它们以冒号开头）：

```
In [20]: # 让我们从导入 SQLAlchemy 的 text 函数开始
         from sqlalchemy.sql import text
```

```
In [21]: # ":package_id"是占位符
         sql = """
         SELECT v.uploaded_at, v.version_string
         FROM packages p
         INNER JOIN package_versions v ON p.package_id = v.package_id
         WHERE p.package_id = :package_id
         ORDER BY v.uploaded_at
         """
```

```
In [22]: # 通过 SQLAlchemy
         with engine.connect() as con:
             result = con.execute(text(sql), package_id=1).fetchall()
         result[:3]  # 打印前 3 条记录
```

```
Out[22]: [('2014-03-19 18:18:49.000000', '0.1.0'),
          ('2014-06-27 16:26:36.000000', '0.1.1'),
          ('2014-07-29 17:14:22.000000', '0.2.0')]
```

```
In [23]: # 通过 pandas
         pd.read_sql(text(sql), engine, parse_dates=["uploaded_at"],
                     params={"package_id": 1},
                     index_col=["uploaded_at"]).head(3)
```

```
Out[23]:                     version_string
         uploaded_at
         2014-03-19 18:18:49          0.1.0
         2014-06-27 16:26:36          0.1.1
         2014-07-29 17:14:22          0.2.0
```

用 SQLAlchemy 的`text`函数包装 SQL 查询的优点在于，你可以在不同的数据库之间使用相同的占位符语法。否则，你将不得不使用数据库驱动程序使用的占位符：例如，`sqlite3`使用`?`，而`psycopg2`使用`%s`。

你可能会争辩说，当你的用户可以直接访问 Python 并可能在数据库上运行任意代码时，SQL 注入并不是什么大问题。但如果你有一天将你的 xlwings 原型转换成一个 Web 应用程序，这将成为一个巨大的问题，所以最好从一开始就正确处理。

除了 Web API 和数据库，我们到目前为止还跳过了另一个对于稳健的应用程序开发不可或缺的主题，那就是异常处理。让我们看看它是如何工作的！

## 异常



我在第 1 章中提到异常处理时，曾以 VBA 的*GoTo*机制为例说明其已落后。本节将向你展示 Python 如何使用*try/except*机制来处理程序中的错误。只要存在超出你控制范围的情况，错误就可能发生。例如，当你尝试发送邮件时邮件服务器可能宕机，或者程序所需的文件可能缺失——以 Python 包追踪器为例，这可能是数据库文件。处理用户输入是另一个需要为无意义输入做好准备的领域。让我们来实践一下——如果以下函数被传入零值，你将得到一个`ZeroDivisionError`：

```
In [24]: def print_reciprocal(number):
             result = 1 / number
             print(f"The reciprocal is: {result}")
```

```
In [25]: print_reciprocal(0)  # This will raise an error
```

```
---------------------------------------------------------------------------
ZeroDivisionError                         Traceback (most recent call last)
<ipython-input-25-095f19ebb9e9> in <module>
----> 1 print_reciprocal(0)  # This will raise an error

<ipython-input-24-88fdfd8a4711> in print_reciprocal(number)
      1 def print_reciprocal(number):
----> 2     result = 1 / number
      3     print(f"The reciprocal is: {result}")

ZeroDivisionError: division by zero
```

为了让程序优雅地应对此类错误，请使用`try/except`语句（这与第 1 章中的 VBA 示例等效）：

```
In [26]: def print_reciprocal(number):
             try:
                 result = 1 / number
             except Exception as e:
                 # "as e" makes the Exception object available as variable "e"
                 # "repr" stands for "printable representation" of an object
                 # and gives you back a string with the error message
                 print(f"There was an error: {repr(e)}")
                 result = "N/A"
             else:
                 print("There was no error!")
             finally:
                 print(f"The reciprocal is: {result}")
```

每当`try`块中发生错误时，代码执行会跳转到`except`块，在那里你可以处理错误：这使你能够向用户提供有用的反馈或将错误写入日志文件。`else`子句仅在`try`块期间未引发错误时运行，而`finally`块无论是否引发错误都会运行。通常，你只需使用`try`和`except`块即可。让我们看看函数在不同输入下的输出：

```
In [27]: print_reciprocal(10)
```

```
There was no error!
The reciprocal is: 0.1
```

```
In [28]: print_reciprocal("a")
```

```
There was an error: TypeError("unsupported operand type(s) for /: 'int'
 and 'str'")
The reciprocal is: N/A
```

```
In [29]: print_reciprocal(0)
```

```
There was an error: ZeroDivisionError('division by zero')
The reciprocal is: N/A
```

我使用`except`语句的方式意味着`try`块中发生的任何异常都会导致代码执行继续到`except`块。通常，这不是你想要的。你应该尽可能检查特定的错误，并只处理你预期的那些错误。否则，你的程序可能会因为完全意想不到的原因而失败，这会使调试变得困难。为了解决这个问题，请按如下方式重写函数，显式检查我们预期的两种错误（我省略了`else`和`finally`语句）：

```
In [30]: def print_reciprocal(number):
             try:
                 result = 1 / number
                 print(f"The reciprocal is: {result}")
             except (TypeError, ZeroDivisionError):
                 print("Please type in any number except 0.")
```

让我们再次运行代码：

```
In [31]: print_reciprocal("a")
```

```
Please type in any number except 0.
```

如果你想根据异常类型以不同方式处理错误，请分别处理它们：

```
In [32]: def print_reciprocal(number):
             try:
                 result = 1 / number
                 print(f"The reciprocal is: {result}")
             except TypeError:
                 print("Please type in a number.")
             except ZeroDivisionError:
                 print("The reciprocal of 0 is not defined.")
```

```
In [33]: print_reciprocal("a")
```

```
Please type in a number.
```

```
In [34]: print_reciprocal(0)
```

```
The reciprocal of 0 is not defined.
```

现在你已经了解了错误处理、Web API 和数据库，可以继续下一节内容，我们将逐一介绍 Python 包追踪器的各个组件。

# 应用程序结构

在本节中，我们将深入了解 Python 包追踪器的幕后工作原理。首先，我们将介绍应用程序的前端，即 Excel 文件，然后再看其后端，即 Python 代码。最后，我们将介绍如何调试 xlwings 项目，这对于像包追踪器这样规模和复杂度的项目来说是一项有用的技能。

在配套代码库的`packagetracker`目录中，你会找到四个文件。还记得我在第 1 章中谈到的*关注点分离*吗？我们现在可以将这些文件映射到不同的层，如表 11-4 所示：

表 11-4\. 关注点分离

| 层 | 文件 | 描述 |
| --- | --- | --- |
| 表示层 | `packagetracker.xlsm` | 这是前端，因此是最终用户唯一交互的文件。 |
| 业务层 | `packagetracker.py` | 此模块通过 Web API 处理数据下载，并使用 pandas 进行数据计算。 |
| 数据层 | `database.py` | 此模块处理所有数据库查询。 |
| 数据库 | `packagetracker.db` | 这是一个 SQLite 数据库文件。 |

在此背景下，值得一提的是，表示层（即 Excel 文件）不包含任何单元格公式，这使得该工具更易于审计和控制。

现在你已经知道每个文件的职责，让我们进一步了解 Excel 前端是如何设置的！

## 前端

构建 Web 应用程序时，你需要区分*前端*（在浏览器中运行的部分）和*后端*（在服务器上运行的代码）。我们可以将相同的术语应用于 xlwings 工具：前端是 Excel 文件，后端是通过`RunPython`调用的 Python 代码。如果你想从头开始构建前端，请在 Anaconda 提示符下运行以下命令（确保先`cd`到你选择的目录）：

```
 (base)> xlwings quickstart packagetracker
```

导航到`packagetracker`目录，并在 Excel 中打开`packagetracker.xlsm`。首先添加三个工作表：`Tracker`、`Database`和`Dropdown`，如图 11-5 所示。

![pyfe 1105](img/pyfe_1105.png)

###### 图 11-5\. 构建用户界面

虽然你应该能够从图 11-5 中获取文本和格式，但我需要向你提供更多关于不可见部分的细节：

### 按钮

为了让工具看起来不那么像 Windows 3.1，我没有使用上一章中使用的标准宏按钮。相反，我转到`插入` > `形状`，并插入了一个`圆角矩形`。如果你想使用标准按钮，那也可以，但此时先不要分配宏。

### 命名范围

为了使工具更易于维护，我们将在 Python 代码中使用命名范围而不是单元格地址。因此，请按照表 11-5 所示添加命名范围。

表 11-5\. 命名范围




| 工作表 | 单元格 | 名称 |
| --- | --- | --- |
| `Tracker` | `B5` | `package_selection` |
| `Tracker` | `B11` | `latest_release` |
| `Database` | `B5` | `new_package` |
| `Database` | `B13` | `updated_at` |
| `Database` | `B18` | `log` |

添加命名范围的一种方法是选中单元格，然后在名称框中输入名称，最后按 `Enter` 键确认，参见 图 11-6。

![pyfe 1106](img/pyfe_1106.png)

###### 图 11-6. 名称框

## 表格

在 `Dropdown` 工作表上，在单元格 `A1` 中输入“packages”后，选中 `A1`，然后转到 `插入` > `表格`，并确保勾选 `表包含标题` 复选框。要完成操作，在选中表格的情况下，转到功能区选项卡 `表格设计`（Windows）或 `表格`（macOS），并将表格从 `Table1` 重命名为 `dropdown_content`，参见 图 11-7。

![pyfe 1107](img/pyfe_1107.png)

###### 图 11-7. 重命名 Excel 表格

## 数据验证

我们使用数据验证在 `Tracker` 工作表的单元格 `B5` 中提供下拉列表。要添加它，选中单元格 `B5`，然后转到 `数据` > `数据验证`，在 `允许` 下选择 `序列`。在来源中设置以下公式：`=INDIRECT("dropdown_content[packages]")`，然后点击 `确定` 确认。这只是对表格主体的引用，但由于 Excel 不直接接受表格引用，我们必须将其包装在 `INDIRECT` 公式中，该公式会将表格解析为其地址。尽管如此，通过使用表格，当我们添加更多包时，它会正确调整下拉列表中显示的范围。

## 条件格式

当你添加一个包时，可能会出现一些我们希望向用户显示的错误：字段可能为空，包可能已存在于数据库中，或者可能在 PyPI 上找不到。为了将错误显示为红色，其他消息显示为黑色，我们将使用一个基于条件格式的简单技巧：我们希望当消息包含“error”一词时字体为红色。在 `Database` 工作表上，选中单元格 `C5`，这是我们将写出消息的地方。然后转到 `开始` > `条件格式` > `突出显示单元格规则` > `文本包含`。输入值 `error`，并在下拉列表中选择 `红色文本`，如 图 11-8 所示，然后点击 `确定`。将相同的条件格式应用于 `Tracker` 工作表上的单元格 `C5`。

![pyfe 1108](img/pyfe_1108.png)

###### 图 11-8. Windows（左）和 macOS（右）上的条件格式

## 网格线

在 `Tracker` 和 `Database` 工作表上，通过取消选中 `页面布局` > `网格线` 下的 `视图` 复选框，网格线已被隐藏。

此时，用户界面已完成，应如 图 11-5 所示。我们现在需要在 VBA 编辑器中添加 `RunPython` 调用，并将它们与按钮连接起来。点击 `Alt+F11`（Windows）或 `Option+F11`（macOS）打开 VBA 编辑器，然后在 `packagetracker.xlsm` 的 VBAProject 下，双击左侧 `模块` 下的 `Module1` 以打开它。删除现有的 `SampleCall` 代码，并用以下宏替换：

```
Sub AddPackage()
    RunPython "import packagetracker; packagetracker.add_package()"
End Sub

Sub ShowHistory()
    RunPython "import packagetracker; packagetracker.show_history()"
End Sub

Sub UpdateDatabase()
    RunPython "import packagetracker; packagetracker.update_database()"
End Sub
```

接下来，右键单击每个按钮，选择 `指定宏`，然后选择与该按钮对应的宏。图 11-9 显示了 `Show History` 按钮，但 `Add Package` 和 `Update Database` 按钮的操作方式相同。

![pyfe 1109](img/pyfe_1109.png)

###### 图 11-9. 将 ShowHistory 宏分配给 Show History 按钮

前端现在完成了，我们可以继续处理 Python 后端。

## 后端

两个 Python 文件 `packagetracker.py` 和 `database.py` 的代码太长，无法在此处显示，因此你需要从配套仓库中在 VS Code 中打开它们。不过，我将在本节中引用一些代码片段来解释几个关键概念。让我们看看当你在 `Database` 工作表上点击 `Add Package` 按钮时会发生什么。该按钮分配了以下 VBA 宏：

```
Sub AddPackage()
    RunPython "import packagetracker; packagetracker.add_package()"
End Sub
```

如你所见，`RunPython` 函数调用了 `packagetracker` 模块中的 `add_package` Python 函数，如 示例 11-1 所示。

### 非生产代码

该应用程序保持尽可能简单，以便于理解——它没有检查所有可能出错的情况。在生产环境中，你会希望它更健壮：例如，如果找不到数据库文件，你会显示一个用户友好的错误。

##### 示例 11-1. packagetracker.py 中的 add_package 函数（无注释）

```
def add_package():
    db_sheet = xw.Book.caller().sheets["Database"]
    package_name = db_sheet["new_package"].value
    feedback_cell = db_sheet["new_package"].offset(column_offset=1)

    feedback_cell.clear_contents()

    if not package_name:
        feedback_cell.value = "Error: Please provide a name!" 
        return
    if requests.get(f"{BASE_URL}/{package_name}/json",
                    timeout=6).status_code != 200: 
        feedback_cell.value = f"Error: Package not found!"
        return

    error = database.store_package(package_name) 
    db_sheet["new_package"].clear_contents()

    if error:
        feedback_cell.value = f"Error: {error}"
    else:
        feedback_cell.value = f"Added {package_name} successfully."
        update_database() 
        refresh_dropdown() 
```

![1](img/#ch11.xhtml_co_the_python_package_tracker_CO1-1)

反馈消息中的“error”将通过条件格式在 Excel 中触发红色字体。

![2](img/#ch11.xhtml_co_the_python_package_tracker_CO1-2)

默认情况下，`Requests` 会永远等待响应，这可能导致应用程序在 PyPI 出现问题且响应缓慢时“挂起”。这就是为什么对于生产代码，你应该始终包含一个显式的 `timeout` 参数。

![3](img/#ch11.xhtml_co_the_python_package_tracker_CO1-3)

`store_package` 函数在操作成功时返回 `None`，否则返回包含错误消息的字符串。

![4](img/#ch11.xhtml_co_the_python_package_tracker_CO1-4)

为了简单起见，整个数据库都会被更新。在生产环境中，你只会添加新包的记录。

![5](img/#ch11.xhtml_co_the_python_package_tracker_CO1-5)

这将使用 `packages` 表的内容更新 `Dropdown` 工作表上的表格。结合我们在 Excel 中设置的数据验证，这确保了所有包都出现在 `Tracker` 工作表的下拉列表中。如果你允许从 Excel 文件外部填充数据库，你需要给用户提供一种直接调用此函数的方法。只要你有多个用户从不同的 Excel 文件使用同一个数据库，就会出现这种情况。

你应该能够在代码注释的帮助下理解 `packagetracker.py` 文件中的其他函数。现在让我们将注意力转向 `database.py` 文件。前几行如下所示：

##### 示例 11-2. database.py（包含相关导入的摘录）

```
from pathlib import Path

import sqlalchemy
import pandas as pd

...

# 我们希望数据库文件位于此文件旁边。
# 这里，我们将路径转换为绝对路径。
this_dir = Path(__file__).resolve().parent 
db_path = this_dir / "packagetracker.db"

# 数据库引擎
engine = sqlalchemy.create_engine(f"sqlite:///{db_path}")
```

![1](img/#ch11.xhtml_co_the_python_package_tracker_CO2-1)




如果你需要回顾一下这行代码的作用，请查看第 7 章的开头部分，我在销售报告的代码中对此进行了解释。

虽然这段代码片段是关于拼接数据库文件路径的，但它也向你展示了在处理任何类型的文件（无论是图片、CSV 文件，还是像本例中的数据库文件）时，如何规避一个常见的错误。当你快速编写一个 Python 脚本时，你可能只会像我在大多数 Jupyter notebook 示例中那样使用相对路径：

```python
engine = sqlalchemy.create_engine("sqlite:///packagetracker.db")
```

只要你的文件位于工作目录中，这就能正常工作。然而，当你通过`RunPython`从 Excel 运行此代码时，工作目录可能不同，这会导致 Python 在错误的文件夹中查找文件——你会得到一个`File not found`错误。你可以通过提供绝对路径，或者像我们在示例 11-2 中那样创建路径来解决这个问题。这确保了即使你通过`RunPython`从 Excel 执行代码，Python 也会在与源文件相同的目录中查找文件。

如果你想从头开始创建 Python 包裹追踪器，你需要手动创建数据库：将`database.py`文件作为脚本运行，例如通过点击 VS Code 中的播放按钮。这将创建包含两个表的数据库文件`packagetracker.db`。创建数据库的代码位于`database.py`的最底部：

```python
if __name__ == "__main__":
    create_db()
```

虽然最后一行调用了`create_db`函数，但前面的 if 语句的含义将在下面的提示中解释。

## if __name__ == "__main__"

你会在许多 Python 文件的底部看到这个 if 语句。它确保这段代码仅在你*将文件作为脚本运行*时才执行，例如通过 Anaconda Prompt 运行`python database.py`或点击 VS Code 中的播放按钮。然而，当你*通过导入模块来运行文件*时（即在你的代码中执行`import database`），它不会被触发。原因是，如果你直接作为脚本运行，Python 会将`__main__`这个名称赋值给该文件，而当你通过`import`语句运行它时，它将通过其模块名（`database`）被调用。由于 Python 在一个名为`__name__`的变量中跟踪文件名，因此 if 语句仅在你将其作为脚本运行时才会评估为`True`，而在你导入它（例如在`packagetracker.py`文件中）时不会被触发。

`database`模块的其余部分通过 SQLAlchemy 以及 pandas 的`to_sql`和`read_sql`方法执行 SQL 语句，因此你可以对这两种方法都有所了解。

当你创建像 Python 包裹追踪器这样复杂度的工具时，你可能会遇到一些问题：例如，你可能在 Excel 中重命名了一个命名范围，但忘记相应地调整 Python 代码。现在是了解调试工作原理的好时机！

## 调试

要轻松调试你的 xlwings 脚本，请直接从 VS Code 运行你的函数，而不是通过点击 Excel 中的按钮来运行。`packagetracker.py`文件最底部的以下几行将帮助你调试`add_package`函数（这也是你可以在`quickstart`项目底部找到的相同代码）：

```python
if __name__ == "__main__": 
    xw.Book("packagetracker.xlsm").set_mock_caller() 
    add_package()
```

![1](img/#ch11.xhtml_co_the_python_package_tracker_CO3-1)

我们刚才在查看`database.py`代码时已经看到了这个 if 语句是如何工作的，请参阅前面的提示。

![2](img/#ch11.xhtml_co_the_python_package_tracker_CO3-2)

由于此代码仅在你直接从 Python 作为脚本运行文件时执行，因此`set_mock_caller()`命令仅用于调试目的：当你在 VS Code 或从 Anaconda Prompt 运行文件时，它会将`xw.Book.caller()`设置为`xw.Book("first_project.xlsm")`。这样做的唯一目的是能够从 Python 和 Excel 两侧运行你的脚本，而无需在`add_package`函数中来回切换工作簿对象（当你从 VS Code 调用时使用`xw.Book("packagetracker.xlsm")`，当你从 Excel 调用时使用`xw.Book.caller()`）。

在 VS Code 中打开`packagetracker.py`，通过点击行号左侧在`add_package`函数的任意行上设置断点。然后按`F5`并在对话框中选择`Python File`以启动调试器，并使你的代码在断点处停止。确保按`F5`而不是使用播放按钮，因为播放按钮会忽略断点。

## 使用 VS Code 和 Anaconda 进行调试

在 Windows 上，当你第一次使用包含 pandas 的代码运行 VS Code 调试器时，你可能会遇到一个错误：`Exception has occurred: ImportError, Unable to import required dependencies: numpy`。这是因为调试器在 Conda 环境完全激活之前就已经启动并运行了。作为解决方法，点击停止图标停止调试器，然后再次按`F5`——第二次就能正常工作了。

如果你不熟悉 VS Code 调试器的工作原理，请查看附录 B，我在其中解释了所有相关的功能和按钮。我们还将在下一章的相应部分再次讨论这个主题。如果你想调试不同的函数，请停止当前的调试会话，然后调整文件底部的函数名。例如，要调试`show_history`函数，请在再次按`F5`之前，将`packagetracker.py`中的最后一行修改如下：

```python
if __name__ == "__main__":
    xw.Book("packagetracker.xlsm").set_mock_caller()
    show_history()
```

在 Windows 上，你还可以在 xlwings 加载项中勾选`Show Console`复选框，这将在`RunPython`调用运行时显示一个命令提示符。^(2) 这允许你打印额外信息以帮助调试问题。例如，你可以打印一个变量的值，以便在命令提示符上检查它。然而，代码运行后，命令提示符将被关闭。如果你需要让它保持打开更长时间，有一个简单的技巧：在你的函数中添加`input()`作为最后一行。这会导致 Python 等待用户输入，而不是立即关闭命令提示符。当你检查完输出后，在命令提示符中按`Enter`键关闭它——只需确保在取消勾选`Show Console`选项之前再次移除`input()`行！

# 结论

本章向你展示了，只需付出最少的努力，就可以构建相当复杂的应用程序。能够利用像 Requests 或 SQLAlchemy 这样强大的 Python 包，与 VBA 相比，对我来说意义重大，因为在 VBA 中与外部系统通信要困难得多。如果你有类似用例，我强烈建议你更深入地了解 Requests 和 SQLAlchemy——能够高效地处理外部数据源将使你告别复制/粘贴。

一些用户更喜欢通过使用单元格公式来创建他们的 Excel 工具，而不是点击按钮。下一章将向你展示 xlwings 如何让你用 Python 编写用户定义函数，从而允许你重用我们迄今为止学到的大部分 xlwings 概念。

^(1) 实际上，该工具使用`package_name`而不是`package_id`以简化代码。

^(2) 在撰写本文时，此选项在 macOS 上尚不可用。

## 第 12 章 用户定义函数 (UDFs)



前三章向你展示了如何使用 Python 脚本自动化 Excel，以及如何通过点击按钮从 Excel 运行此类脚本。本章将介绍用户定义函数（UDF），作为使用 xlwings 从 Excel 调用 Python 代码的另一种选择。UDF 是你在 Excel 单元格中使用的 Python 函数，其使用方式与内置函数（如`SUM`或`AVERAGE`）相同。与上一章一样，我们将从`quickstart`命令开始，它能让我们快速尝试第一个 UDF。然后，我们将通过一个从 Google Trends 获取和处理数据的案例研究，来深入探讨更复杂的 UDF：我们将学习如何使用 pandas DataFrame 和绘图，以及如何调试 UDF。在本章最后，我们将深入探讨一些高级主题，重点关注性能。遗憾的是，xlwings 不支持在 macOS 上使用 UDF，这使得本章成为唯一需要你在 Windows 上运行示例的章节。^(1)

# 给 macOS 和 Linux 用户的说明

即使你不在 Windows 上，你可能仍然想看看 Google Trends 的案例研究，因为你可以轻松地将其调整为在 macOS 上使用`RunPython`调用。你也可以使用第 8 章中的某个写入库来生成报告，这甚至可以在 Linux 上运行。

# UDF 入门

本节首先介绍编写 UDF 的先决条件，然后我们将使用`quickstart`命令运行我们的第一个 UDF。要跟随本章中的示例操作，你需要安装 xlwings 加载项，并启用 Excel 选项`信任对 VBA 工程对象模型的访问`：

## 加载项

我假设你已经按照第 10 章中的说明安装了 xlwings 加载项。但这并非硬性要求：虽然它使开发变得容易，特别是点击`导入函数`按钮，但它并非部署所必需，可以通过将工作簿设置为独立模式来替代——详情请参见第 10 章。

## 信任对 VBA 工程对象模型的访问

要编写你的第一个 UDF，你需要更改 Excel 中的一个设置：转到`文件` > `选项` > `信任中心` > `信任中心设置` > `宏设置`，并勾选`信任对 VBA 工程对象模型的访问`复选框，参见图 12-1。这使得 xlwings 能够在你点击加载项中的`导入函数`按钮时，自动将 VBA 模块插入到你的工作簿中，我们稍后会看到。由于你只在导入过程中依赖此设置，因此应将其视为开发人员设置，最终用户无需关心。

![pyfe 1201](img/pyfe_1201.png)

###### 图 12-1. 信任对 VBA 工程对象模型的访问

有了这两个先决条件，你就可以运行你的第一个 UDF 了！

## UDF 快速入门

通常，最简单的入门方法是使用`quickstart`命令。在运行以下命令之前，请确保通过`cd`命令切换到你选择的目录。例如，如果你在主目录中并想切换到桌面，请先运行`cd Desktop`：

```
 (base)> xlwings quickstart first_udf
```

在文件资源管理器中导航到`first_udf`文件夹，在 Excel 中打开`first_udf.xlsm`，在 VS Code 中打开`first_udf.py`。然后，在 xlwings 功能区加载项中，点击`导入函数`按钮。默认情况下，这是一个静默操作，即只有在出错时才会看到信息。但是，如果你在 Excel 加载项中勾选`显示控制台`复选框并再次点击`导入函数`按钮，将打开一个命令提示符并打印以下内容：

```
xlwings server running [...]
Imported functions from the following modules: first_udf
```

第一行打印了一些我们可以忽略的更多细节——重要的是，一旦打印出此行，Python 就已启动并运行。第二行确认它已正确导入了`first_udf`模块中的函数。现在，在`first_udf.xlsm`的活动工作表的单元格`A1`中输入`=hello("xlwings")`，按下`Enter`后，你将看到公式被计算，如图 12-2 所示。

![pyfe 1202](img/pyfe_1202.png)

###### 图 12-2. first_udf.xlsm

让我们分解一下，看看这一切是如何工作的：首先查看`first_udf.py`中的`hello`函数，这是我们之前忽略的`quickstart`代码部分，参见示例 12-1。

##### 示例 12-1. first_udf.py（摘录）

```
import xlwings as xw

@xw.func
def hello(name):
    return f"Hello {name}!"
```

每个用`@xw.func`标记的函数，在你点击 xlwings 加载项中的`导入函数`时，都会被导入到 Excel 中。导入函数使其在 Excel 中可用，因此你可以在单元格公式中使用它——我们稍后会介绍技术细节。`@xw.func`是一个*装饰器*，这意味着你必须将其直接放在函数定义的正上方。如果你想了解更多关于装饰器如何工作的信息，请查看侧边栏。

默认情况下，如果函数参数是单元格区域，xlwings 会为你提供这些单元格区域的值，而不是 xlwings 的`range`对象。在绝大多数情况下，这非常方便，允许你使用单元格作为参数调用`hello`函数。例如，你可以在单元格`A2`中输入“xlwings”，然后将`A1`中的公式更改为：

```
=hello(A2)
```

结果将与图 12-2 相同。我将在本章最后一节向你展示如何更改此行为，使参数以 xlwings `range`对象的形式传递——正如我们稍后将看到的，在某些情况下你会需要这个。在 VBA 中，等效的`hello`函数如下所示：

```
Function hello(name As String) As String
    hello = "Hello " & name & "!"
End Function
```

当你点击加载项中的`导入函数`按钮时，xlwings 会将一个名为`xlwings_udfs`的 VBA 模块插入到你的 Excel 工作簿中。它包含你导入的每个 Python 函数对应的 VBA 函数：这些包装 VBA 函数负责在 Python 中运行相应的函数。虽然没有人阻止你通过按`Alt+F11`打开 VBA 编辑器来查看`xlwings_udfs` VBA 模块，但你可以忽略它，因为代码是自动生成的，任何更改在你再次点击`导入函数`按钮时都会丢失。现在让我们在`first_udf.py`中玩一下我们的`hello`函数，将返回值中的`Hello`替换为`Bye`：

```
@xw.func
def hello(name):
    return f"Bye {name}!"
```

要在 Excel 中重新计算函数，可以双击单元格`A1`编辑公式（或选择单元格并按`F2`进入编辑模式），然后按`Enter`。或者，键入键盘快捷键`Ctrl+Alt+F9`：这将*强制*重新计算所有打开工作簿中的所有工作表，包括`hello`公式。请注意，`F9`（重新计算所有打开工作簿中的所有工作表）或`Shift+F9`（重新计算活动工作表）不会重新计算 UDF，因为 Excel 仅在依赖单元格更改时才触发 UDF 的重新计算。要更改此行为，你可以通过向`func`装饰器添加相应参数使函数*易变*：

```
@xw.func(volatile=True)
def hello(name):
    return f"Bye {name}!"
```



易失性函数在每次 Excel 执行重新计算时都会被求值——无论该函数的依赖项是否已更改。Excel 的一些内置函数是易失性的，例如 `=RAND()` 或 `=NOW()`，大量使用它们会使你的工作簿变慢，因此请不要过度使用。当你更改函数的名称、参数或我们刚才所做的 `func` 装饰器时，你需要通过再次点击 `Import Functions` 按钮来重新导入你的函数：这将重启 Python 解释器，然后导入更新后的函数。当你现在将函数从 `Bye` 改回 `Hello` 时，只需使用键盘快捷键 `Shift+F9` 或 `F9` 即可使公式重新计算，因为该函数现在是易失性的。

# 更改后保存 Python 文件

一个常见的陷阱是忘记在更改后保存 Python 源文件。因此，在点击 `Import Functions` 按钮或在 Excel 中重新计算 UDF 之前，请务必仔细检查 Python 文件是否已保存。

默认情况下，xlwings 从与 Excel 文件同名且位于同一目录的 Python 文件中导入函数。重命名和移动你的 Python 源文件需要进行类似于第 10 章中的更改，当时我们对 `RunPython` 调用做了同样的操作：请将文件从 `first_udf.py` 重命名为 `hello.py`。要让 xlwings 知道这一更改，请将模块名称（即 `hello`，不带 `.py` 扩展名！）添加到 xlwings 加载项中的 `UDF Modules`，参见图 12-3。

![pyfe 1203](img/pyfe_1203.png)

###### 图 12-3. UDF Modules 设置

点击 `Import Functions` 按钮以重新导入函数。然后在 Excel 中重新计算公式，以确保一切仍然正常工作。

# 从多个 Python 模块导入函数

如果你想从多个模块导入函数，请在 `UDF Modules` 设置中使用分号分隔它们的名称，例如 `hello;another_module`。

现在，请将 `hello.py` 移动到你的桌面：这需要你将桌面的路径添加到 xlwings 加载项的 `PYTHONPATH` 中。如第 10 章所示，你可以使用环境变量来实现这一点，即你可以将加载项中的 `PYTHONPATH` 设置为 `%USERPROFILE%\Desktop`。如果你仍然在其中保留了来自第 10 章的 `pyscripts` 文件夹路径，可以覆盖它或将其保留在那里，用分号分隔路径。进行这些更改后，再次点击 `Import Functions` 按钮，然后在 Excel 中重新计算函数以验证一切仍然正常工作。

# 配置与部署

在本章中，我始终指的是在加载项中更改设置，然而，第 10 章中关于配置和部署的所有内容也可以应用于本章。这意味着设置也可以在 `xlwings.conf` 工作表或与 Excel 文件位于同一目录的配置文件中进行更改。而且，你可以使用已设置为独立模式的工作簿，而不是使用 xlwings 加载项。对于 UDF，构建你自己的自定义加载项也是有意义的——这允许你在所有工作簿之间共享你的 UDF，而无需将它们导入每个工作簿。有关构建你自己的自定义加载项的更多信息，请参阅 [xlwings 文档](https://docs.xlwings.org/en/latest/customaddin.html)。

如果你更改了 UDF 的 Python 代码，xlwings 会在你保存 Python 文件时自动获取更改。如前所述，只有当你更改了函数的名称、参数或装饰器时，才需要重新导入你的 UDF。但是，如果你的源文件从其他模块导入代码，并且你更改了这些模块中的某些内容，让 Excel 获取所有更改的最简单方法是点击 `Restart UDF Server`。

至此，你已经知道如何用 Python 编写一个简单的 UDF 以及如何在 Excel 中使用它。下一节的案例研究将向你介绍更真实的 UDF，这些 UDF 利用了 pandas DataFrame。

# 案例研究：Google Trends

在这个案例研究中，我们将使用来自 Google Trends 的数据，学习如何使用 pandas DataFrame 和动态数组——这是微软在 2020 年正式推出的 Excel 中最令人兴奋的新功能之一。然后，我们将创建一个直接连接到 Google Trends 的 UDF，以及一个使用 DataFrame 的 `plot` 方法的 UDF。在结束本节之前，我们将看看如何使用 UDF 进行调试。让我们从 Google Trends 的简短介绍开始吧！

## Google Trends 简介

[Google Trends](https://www.google.com/trends) 是一项 Google 服务，允许你分析 Google 搜索查询随时间和地区的受欢迎程度。图 12-4 显示了添加了一些流行的编程语言、选择 `Worldwide` 作为地区以及 `1/1/16 - 12/26/20` 作为时间范围后的 Google Trends。每个搜索词都选择了在输入搜索词后出现的下拉菜单中的 *Programming language* 上下文。这确保我们忽略 Python（蛇）和 Java（岛屿）。Google 在选定的时间范围和位置内对数据进行索引，其中 100 代表最大的搜索兴趣。在我们的示例中，这意味着在给定的时间范围和位置内，最高搜索兴趣是在 2016 年 2 月的 Java。有关 Google Trends 的更多详细信息，请查看他们的官方[博客文章](https://medium.com/google-news-lab/what-is-google-trends-data-and-what-does-it-mean-b48f07342ee8)。

![pyfe 1204](img/pyfe_1204.png)

###### 图 12-4. 随时间变化的兴趣，数据来源：Google Trends ([*https://www.google.com/trends*](https://www.google.com/trends))

# 随机样本

Google Trends 的数字基于随机样本，这意味着即使你使用与截图中相同的地点、时间范围和搜索词，你也可能看到与图 12-4 略有不同的图片。

我点击了你在图 12-4 中看到的下载按钮，以获取一个 CSV 文件，然后我将数据复制到了 `quickstart` 项目的 Excel 工作簿中。在下一节中，我将向你展示在哪里可以找到这个工作簿——我们将使用它来直接在 Excel 中使用 UDF 分析数据！

## 使用 DataFrame 和动态数组

既然你已经读到了本书的这一部分，pandas DataFrame 也是 UDF 的最佳朋友，这应该不会让你感到惊讶。要了解 DataFrame 和 UDF 如何协同工作以及学习动态数组，请导航到配套仓库的 `udfs` 目录中的 `describe` 文件夹，并在 Excel 中打开 `describe.xlsm`，在 VS Code 中打开 `describe.py`。Excel 文件包含来自 Google Trends 的数据，在 Python 文件中，你将找到一个简单的起始函数，如示例 12-2 所示。

##### 示例 12-2. describe.py

```
import xlwings as xw
import pandas as pd

@xw.func
@xw.arg("df", pd.DataFrame, index=True, header=True)
def describe(df):
    return df.describe()
```

与 `quickstart` 项目中的 `hello` 函数相比，你会注意到第二个装饰器：

```
@xw.arg("df", pd.DataFrame, index=True, header=True)
```

`arg` 是 *argument* 的缩写，允许你应用与我在第 9 章中介绍 xlwings 语法时使用的相同的转换器和选项。换句话说，该装饰器为 UDF 提供了与 xlwings `range` 对象的 `options` 方法相同的功能。形式上，这是 `arg` 装饰器的语法：

```
@xw.arg("argument_name", convert=None, option1=value1, option2=value2, ...)
```




为了帮助你回顾第 9 章，以脚本形式呈现的`describe`函数等效代码如下（此代码假设`describe.xlsm`已在 Excel 中打开，并且该函数应用于范围`A3:F263`）：

```python
import xlwings as xw
import pandas as pd

data_range = xw.Book("describe.xlsm").sheets[0]["A3:F263"]
df = data_range.options(pd.DataFrame, index=True, header=True).value
df.describe()
```

`index`和`header`选项并非必需，因为它们使用的是默认参数，但我将它们包含进来是为了向你展示它们如何与 UDF 一起使用。将`describe.xlsm`设为你的活动工作簿，点击`Import Functions`按钮，然后在空单元格（例如`H3`）中输入`=describe(A3:F263)`。按下`Enter`键后会发生什么，取决于你的 Excel 版本——更具体地说，取决于你的 Excel 版本是否足够新以支持*动态数组*。如果支持，你将看到如图 12-5 所示的情况，即`describe`函数在单元格`H3:M11`中的输出被一个细蓝色边框包围。只有当你的光标位于数组内时，你才能看到蓝色边框，而且它非常细微，如果你在本书的印刷版中查看截图，可能难以清晰辨认。我们稍后将了解动态数组的行为，你也可以在侧边栏"动态数组"中了解更多相关信息。

![pyfe 1205](img/pyfe_1205.png)

###### 图 12-5. 使用动态数组的 describe 函数

然而，如果你使用的 Excel 版本不支持动态数组，看起来就像什么都没发生：默认情况下，公式只会返回`H3`中左上角的单元格，而该单元格是空的。要解决这个问题，请使用微软现在称为传统*CSE 数组*的方法。CSE 数组需要通过键入`Ctrl+Shift+Enter`组合键来确认，而不是仅按`Enter`键，因此得名。让我们详细看看它们是如何工作的：

*   通过选中单元格`H3`并按`Delete`键，确保`H3`是一个空单元格。

*   从单元格`H3`开始选择输出范围，然后选择到`M11`的所有单元格。

*   选中范围`H3:M11`后，输入公式`=describe(A3:F263)`，然后按`Ctrl+Shift+Enter`确认。

你现在应该看到与图 12-5 几乎相同的画面，但有以下不同：

*   范围`H3:M11`周围没有蓝色边框。

*   公式显示花括号，将其标记为 CSE 数组：`{=describe(A3:F263)}`。

*   虽然你可以通过转到左上角单元格并按`Delete`键来删除动态数组，但对于 CSE 数组，你总是必须先选择整个数组才能删除它。

现在，让我们通过引入一个名为`selection`的可选参数来使我们的函数更有用，该参数将允许我们指定希望在输出中包含哪些列。如果你有很多列，并且只想在`describe`函数中包含一个子集，这可能成为一个有用的功能。按如下方式修改函数：

```python
@xw.func
@xw.arg("df", pd.DataFrame) 
def describe(df, selection=None): 
    if selection is not None:
        return df.loc[:, selection].describe() 
    else:
        return df.describe()
```

![1](img/#ch12.xhtml_co_user_defined_functions__udfs__CO1-1)

我移除了`index`和`header`参数，因为它们使用的是默认值，但你可以随意保留它们。

![2](img/#ch12.xhtml_co_user_defined_functions__udfs__CO1-2)

添加参数`selection`，并通过将其默认值赋为`None`使其成为可选参数。

![3](img/#ch12.xhtml_co_user_defined_functions__udfs__CO1-3)

如果提供了`selection`，则根据它过滤 DataFrame 的列。

修改函数后，请确保保存它，然后点击 xlwings 加载项中的`Import Functions`按钮——这是必需的，因为我们添加了一个新参数。在单元格`A2`中输入`Selection`，在单元格`B2:F2`中输入`TRUE`。最后，根据你是否有动态数组，调整单元格`H3`中的公式：

使用动态数组

选中`H3`，然后将公式更改为`=describe(A3:F263, B2:F2)`并按`Enter`。

不使用动态数组

从单元格`H3`开始，选中`H3:M11`，然后按`F2`激活单元格`H3`的编辑模式，并将公式更改为`=describe(A3:F263, B2:F2)`。要完成操作，请按`Ctrl+Shift+Enter`。

为了试用增强后的函数，让我们将单元格`E2`中的 Java 的`TRUE`更改为`FALSE`，看看会发生什么：使用动态数组时，你会看到表格神奇地缩小了一列。然而，使用传统的 CSE 数组时，你最终会得到一列难看的`#N/A`值，参见图 12-6。

![pyfe 1206](img/pyfe_1206.png)

###### 图 12-6. 排除一列后的动态数组（上）与 CSE 数组（下）

为了解决这个问题，xlwings 可以通过使用 return 装饰器来调整传统 CSE 数组的大小。通过如下方式修改你的函数来添加它：

```python
@xw.func
@xw.arg("df", pd.DataFrame)
@xw.ret(expand="table") 
def describe(df, selection=None):
    if selection is not None:
        return df.loc[:, selection].describe()
    else:
        return df.describe()
```

![1](img/#ch12.xhtml_co_user_defined_functions__udfs__CO2-1)

通过添加带有选项`expand="table"`的 return 装饰器，xlwings 将调整 CSE 数组的大小以匹配返回的 DataFrame 的维度。

添加 return 装饰器后，保存 Python 源文件，切换到 Excel 并按`Ctrl+Alt+F9`重新计算：这将调整 CSE 数组的大小并移除`#N/A`列。由于这是一种变通方法，我强烈建议你尽一切努力获取支持动态数组的 Excel 版本。

# 函数装饰器的顺序

确保将`xw.func`装饰器放在`xw.arg`和`xw.ret`装饰器的顶部。`xw.arg`和`xw.ret`的顺序无关紧要。

*return 装饰器*在概念上与参数装饰器的工作方式相同，唯一的区别是你不必指定参数的名称。其语法形式如下：

```python
@xw.ret(convert=None, option1=value1, option2=value2, ...)
```

你通常不必提供显式的`convert`参数，因为 xlwings 会自动识别返回值的类型——这与我们在第 9 章中使用`options`方法将值写入 Excel 时看到的行为相同。例如，如果你想抑制返回的 DataFrame 的索引，请使用此装饰器：

```python
@xw.ret(index=False)
```

下载 CSV 文件并将值复制/粘贴到 Excel 文件中对于这个入门级 DataFrame 示例来说效果很好，但复制/粘贴是一个容易出错的过程，你会希望尽可能摆脱它。对于 Google Trends，你确实可以做到，下一节将向你展示如何操作！

## 从 Google Trends 获取数据




前面的例子都非常简单，基本上只是对单个 pandas 函数的封装。为了接触一个更贴近实际的案例，让我们创建一个 UDF，它可以直接从 Google Trends 下载数据，这样你就无需再手动上网下载 CSV 文件了。Google Trends 没有官方 API（应用程序编程接口），但有一个名为 [pytrends](https://github.com/GeneralMills/pytrends) 的 Python 包填补了这一空白。由于不是官方 API，Google 可能随时更改它，因此本节中的示例存在在某个时间点停止工作的风险。然而，考虑到截至撰写本文时 `pytrends` 已经存在了五年多，它也很有可能会更新以适应变化并再次工作。无论如何，它作为一个很好的例子向你展示了*几乎任何事情都有一个 Python 包*——这是我在第 1 章中提出的一个主张。如果你被限制使用 Power Query，你可能需要投入更多时间才能让某些功能工作——至少，我没有找到一个免费的即插即用解决方案。由于 `pytrends` 不是 Anaconda 的一部分，也没有官方的 Conda 包，如果你还没有安装它，让我们用 `pip` 来安装：

```
 (base)> pip install pytrends
```

为了复现 Google Trends 在线版本中的确切案例，如图 12-4 所示，我们需要找到带有 `Programming language` 上下文的搜索词的正确标识符。为此，`pytrends` 可以打印 Google Trends 在下拉菜单中建议的不同搜索上下文或*类型*。在下面的代码示例中，`mid` 代表 *Machine ID*，这正是我们正在寻找的 ID：

```
In [4]: from pytrends.request import TrendReq
```

```
In [5]: # 首先，让我们实例化一个 TrendRequest 对象
        trend = TrendReq()
```

```
In [6]: # 现在我们可以打印建议，就像它们在 Google Trends
        # 在线下拉菜单中输入 "Python" 后出现的那样
        trend.suggestions("Python")
```

```
Out[6]: [{'mid': '/m/05z1_', 'title': 'Python', 'type': 'Programming language'},
         {'mid': '/m/05tb5', 'title': 'Python family', 'type': 'Snake'},
         {'mid': '/m/0cv6_m', 'title': 'Pythons', 'type': 'Snake'},
         {'mid': '/m/06bxxb', 'title': 'CPython', 'type': 'Topic'},
         {'mid': '/g/1q6j3gsvm', 'title': 'python', 'type': 'Topic'}]
```

对其他编程语言重复此操作，我们可以检索到所有语言的正确 `mid`，然后可以编写如示例 12-3 所示的 UDF。你可以在配套仓库的 `udfs` 文件夹中的 `google_trends` 目录下找到源代码。

##### 示例 12-3\. `google_trends.py` 中的 `get_interest_over_time` 函数（包含相关导入语句的摘录）

```
import pandas as pd
from pytrends.request import TrendReq
import xlwings as xw

@xw.func(call_in_wizard=False) 
@xw.arg("mids", doc="Machine IDs: A range of max 5 cells") 
@xw.arg("start_date", doc="A date-formatted cell")
@xw.arg("end_date", doc="A date-formatted cell")
def get_interest_over_time(mids, start_date, end_date):
    """查询 Google Trends - 在返回值中将常见编程语言的
    机器 ID (mid) 替换为其人类可读的等效名称，
    例如，返回 "Python" 而不是 "/m/05z1_"。
    """ 
    # 检查并转换参数
    assert len(mids) <= 5, "Too many mids (max: 5)" 
    start_date = start_date.date().isoformat() 
    end_date = end_date.date().isoformat()

    # 发出 Google Trends 请求并返回 DataFrame
    trend = TrendReq(timeout=10) 
    trend.build_payload(kw_list=mids,
                        timeframe=f"{start_date} {end_date}") 
    df = trend.interest_over_time() 

    # 将 Google 的 "mid" 替换为人类可读的单词
    mids = {"/m/05z1_": "Python", "/m/02p97": "JavaScript",
            "/m/0jgqg": "C++", "/m/07sbkfb": "Java", "/m/060kv": "PHP"}
    df = df.rename(columns=mids) 

    # 删除 isPartial 列
    return df.drop(columns="isPartial") 
```

![1](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-1)

默认情况下，当你在函数向导中打开函数时，Excel 会调用该函数。由于这可能会使其变慢，尤其是在涉及 API 请求时，我们将其关闭。

![2](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-2)

可选地为函数参数添加文档字符串，当你编辑相应参数时，该字符串将显示在函数向导中，参见图 12-8。

![3](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-3)

函数的文档字符串显示在函数向导中，参见图 12-8。

![4](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-4)

`assert` 语句是在用户提供过多 `mid` 时引发错误的简便方法。Google Trends 每次查询最多允许五个 `mid`。

![5](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-5)

`pytrends` 期望开始和结束日期是以 `YYYY-MM-DD YYYY-MM-DD` 形式的单个字符串。由于我们提供的是日期格式的单元格，它们将作为 `datetime` 对象到达。对它们调用 `date` 和 `isoformat` 方法将正确格式化它们。

![6](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-6)

我们正在实例化一个 `pytrends` 请求对象。通过将 `timeout` 设置为十秒，我们降低了看到 `requests.exceptions.ReadTimeout` 错误的风险，如果 Google Trends 响应时间稍长，偶尔会发生这种情况。如果你仍然看到此错误，只需再次运行函数或增加超时时间。

![7](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-7)

我们向请求对象提供 `kw_list` 和 `timeframe` 参数。

![8](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-8)

我们通过调用 `interest_over_time` 发出实际请求，该请求将返回一个 pandas DataFrame。

![9](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-9)

我们将 `mid` 重命名为其人类可读的等效名称。

![10](img/#ch12.xhtml_co_user_defined_functions__udfs__CO3-10)

最后一列名为 `isPartial`。`True` 表示当前间隔（例如一周）仍在进行中，因此尚未拥有所有数据。为了保持简单并与在线版本保持一致，我们在返回 DataFrame 时删除了此列。

现在从配套仓库中打开 `google_trends.xlsm`，在 xlwings 插件中单击 `Import Functions`，然后从单元格 `A4` 调用 `get_interest_over_time` 函数，如图 12-7 所示。

![pyfe 1207](img/pyfe_1207.png)

###### 图 12-7\. `google_trends.xlsm`

要获取有关函数参数的帮助，请在选中单元格 `A4` 时单击公式栏左侧的 `Insert Function` 按钮：这将打开函数向导，你可以在 `xlwings` 类别下找到你的 UDF。选择 `get_interest_over_time` 后，你将看到函数参数的名称以及作为函数描述的文档字符串（限制为前 256 个字符），参见图 12-8。或者，在单元格 `A4` 中开始输入 `=get_interest_over_time(`（包括左括号），然后单击 `Insert Function` 按钮——这将直接带你到图 12-8 所示的视图。请注意，UDF 返回的日期未格式化。要解决此问题，请右键单击包含日期的列，选择 `Format Cells`，然后在 `Date` 类别下选择你选择的格式。



![pyfe 1208](img/pyfe_1208.png)

###### 图 12-8. 函数向导

如果你仔细观察图 12-7，可以通过结果数组周围的蓝色边框看出我再次使用了动态数组。由于截图底部被裁剪，且数组从最左侧开始，你只能看到从单元格 `A4` 开始的顶部和右侧边框，甚至在截图上可能都难以辨认。如果你的 Excel 版本不支持动态数组，请使用以下变通方法：在 `get_interest_over_time` 函数中添加以下返回装饰器（位于现有装饰器下方）：

```
@xw.ret(expand="table")
```

既然你已经了解了如何使用更复杂的 UDF，让我们看看如何将图表与 UDF 结合使用！

## 使用 UDF 绘图

你可能还记得第 5 章，调用 DataFrame 的 `plot` 方法默认会返回一个 Matplotlib 图表。在第 9 章和第 11 章中，我们已经了解了如何将这样的图表作为图片添加到 Excel 中。使用 UDF 时，有一种简单的方法来生成图表：查看 `google_trends.py` 中的第二个函数，如示例 12-4 所示。

##### 示例 12-4. google_trends.py 中的绘图函数（包含相关导入语句的摘录）

```
import xlwings as xw
import pandas as pd
import matplotlib.pyplot as plt

@xw.func
@xw.arg("df", pd.DataFrame)
def plot(df, name, caller): 
    plt.style.use("seaborn") 
    if not df.empty: 
        caller.sheet.pictures.add(df.plot().get_figure(), 
                                  top=caller.offset(row_offset=1).top, 
                                  left=caller.left,
                                  name=name, update=True) 
    return f"<Plot: {name}>" 
```

![1](img/#ch12.xhtml_co_user_defined_functions__udfs__CO4-1)

`caller` 参数是 xlwings 保留的一个特殊参数：当你从 Excel 单元格调用此函数时，该参数不会被暴露。相反，`caller` 将由 xlwings 在后台提供，并对应于你调用该函数的单元格（以 xlwings `range` 对象的形式）。拥有调用单元格的 `range` 对象使得例如使用 `pictures.add` 的 `top` 和 `left` 参数来放置图表变得容易。`name` 参数将定义 Excel 中图片的名称。

![2](img/#ch12.xhtml_co_user_defined_functions__udfs__CO4-2)

我们设置 `seaborn` 样式以使图表在视觉上更具吸引力。

![3](img/#ch12.xhtml_co_user_defined_functions__udfs__CO4-3)

仅在 DataFrame 非空时才调用 `plot` 方法。对空 DataFrame 调用 `plot` 方法会引发错误。

![4](img/#ch12.xhtml_co_user_defined_functions__udfs__CO4-4)

`get_figure()` 从 DataFrame 图表返回 Matplotlib 图形对象，这正是 `pictures.add` 所期望的。

![5](img/#ch12.xhtml_co_user_defined_functions__udfs__CO4-5)

参数 `top` 和 `left` 仅在首次插入图表时使用。提供的参数会将图表放置在一个方便的位置——即调用此函数的单元格下方一个单元格。

![6](img/#ch12.xhtml_co_user_defined_functions__udfs__CO4-6)

参数 `update=True` 确保重复的函数调用会更新 Excel 中具有指定名称的现有图片，而不会更改其位置或大小。如果没有此参数，xlwings 会报错，提示 Excel 中已存在同名图片。

![7](img/#ch12.xhtml_co_user_defined_functions__udfs__CO4-7)

虽然严格来说你不需要返回任何内容，但如果你返回一个字符串，这会让你的生活轻松很多：这使你能够识别出你的绘图函数在工作表中的位置。

在 `google_trends.xlsm` 中，在单元格 `H3` 中，像这样调用绘图函数：

```
=plot(A4:F263, "History")
```

如果你的 Excel 版本支持动态数组，请使用 `A4#` 代替 `A4:F263`，以使数据源动态化，如图 12-9 所示。

![pyfe 1209](img/pyfe_1209.png)

###### 图 12-9. 绘图函数运行效果

假设你对 `get_interest_over_time` 函数的工作方式感到有些困惑。一个更好的理解方式是调试代码——下一节将向你展示如何在 UDF 中进行调试！

## 调试 UDF

调试 UDF 的一个简单方法是使用 print 函数。如果你在 xlwings 插件中启用了 `Show Console` 设置，你将能够在调用 UDF 时弹出的命令提示符中打印变量的值。一个稍微更舒适的选择是使用 VS Code 的调试器，它允许你在断点处暂停并逐行执行代码。要使用 VS Code 调试器（或任何其他 IDE 的调试器），你需要做两件事：

1.  在 Excel 插件中，勾选 `Debug UDFs` 复选框。这可以防止 Excel 自动启动 Python，这意味着你必须按照下一点所述手动启动它。

2.  手动运行 Python UDF 服务器的最简单方法是在你尝试调试的文件的最底部添加以下几行。我已在配套仓库的 `google_trends.py` 文件底部添加了这些行：

    ```
    if __name__ == "__main__":
        xw.serve()
    ```

    你可能还记得第 11 章，这个 if 语句确保代码仅在你将文件作为脚本运行时才执行——当你将代码作为模块导入时不会执行。添加 `serve` 命令后，在 VS Code 中以调试模式运行 `google_trends.py`，按 `F5` 并选择 `Python File`——确保不要通过单击播放按钮来运行文件，因为这会忽略断点。

让我们通过单击行号左侧在第 `29` 行设置一个断点。如果你不熟悉使用 VS Code 的调试器，请查看附录 B，我在其中更详细地介绍了它。现在，当你重新计算单元格 `A4` 时，你的函数调用将在断点处停止，你可以检查变量。在调试过程中始终有帮助的是运行 `df.info()`。激活 `Debug Console` 选项卡，在底部的提示符中输入 `df.info()` 并按 `Enter` 确认，如图 12-10 所示。

![pyfe 1210](img/pyfe_1210.png)

###### 图 12-10. 在代码暂停于断点时使用调试控制台

## 使用 VS Code 和 Anaconda 进行调试

这与第 11 章中的警告相同：在 Windows 上，当你首次使用包含 pandas 的代码运行 VS Code 调试器时，你可能会遇到错误：`Exception has occurred: ImportError, Unable to import required dependencies: numpy`。这是因为调试器在 Conda 环境完全激活之前就已经启动并运行。作为变通方法，单击停止图标停止调试器，然后再次按 `F5`——第二次就会成功。

如果你将程序在断点处暂停超过九十秒，Excel 会显示一个弹出窗口，提示 `Microsoft Excel is waiting for another application to complete an OLE action`。这除了在你完成调试后需要确认弹出窗口使其消失外，不会对你的调试体验产生其他影响。要结束此调试会话，请单击 VS Code 中的停止按钮，并确保再次取消 xlwings 功能区插件中的 `Debug UDFs` 设置。如果你忘记取消 `Debug UDFs` 设置，下次重新计算函数时它们将返回错误。



本节通过 Google Trends 案例研究，向你展示了最常用的 UDF 功能。下一节将介绍一些高级主题，包括 UDF 性能和`xw.sub`装饰器。

# 高级 UDF 主题

如果你在工作簿中使用大量 UDF，性能可能会成为问题。本节首先介绍与第 9 章中相同的基本性能优化方法，但应用于 UDF。第二部分将讨论缓存，这是我们可以与 UDF 一起使用的另一种性能优化技术。在此过程中，我们还将学习如何让函数参数以 xlwings `range`对象的形式到达，而不是作为值。在本节末尾，我将向你介绍`xw.sub`装饰器，如果你完全在 Windows 上工作，它可以作为`RunPython`调用的替代方案。

## 基本性能优化

本部分介绍两种性能优化技术：如何最小化跨应用程序调用以及如何使用原始值转换器。

### 最小化跨应用程序调用

你可能还记得第 9 章中的内容，跨应用程序调用（即 Excel 和 Python 之间的调用）相对较慢，因此 UDF 越少越好。因此，你应该尽可能使用数组——拥有支持动态数组的 Excel 版本无疑使这部分工作更容易。当你使用 pandas DataFrame 时，不太容易出错，但某些公式你可能不会自动想到使用数组。考虑图 12-11 中的示例，该示例计算总收入，即给定基本费用加上由用户数乘以价格确定的可变费用之和。

![pyfe 1211](img/pyfe_1211.png)

###### 图 12-11\. 单元格公式（左）与基于数组的公式（右）

单元格公式

图 12-11 中的左侧表格在单元格`B9`中使用公式`=revenue($B$5, $A9, B$8)`。然后将此公式应用于整个范围`B9:E13`。这意味着你有二十个调用`revenue`函数的单元格公式。

基于数组的公式

图 12-11 中的右侧表格使用公式`=revenue2(H5, G9:G13, H8:K8)`。如果你的 Excel 版本没有动态数组，你需要为`revenue2`函数添加装饰器`xw.ret(expand="table")`，或者通过选择`H9:K13`、按`F2`编辑公式并用`Ctrl+Shift+Enter`确认，将数组转换为传统的 CSE 数组。与单元格公式不同，此版本仅调用`revenue2`函数一次。

你可以在示例 12-5 中查看这两个 UDF 的 Python 代码，源文件位于配套仓库`udfs`目录下的`revenues`文件夹中。

##### 示例 12-5\. revenues.py

```python
import numpy as np
import xlwings as xw

@xw.func
def revenue(base_fee, users, price):
    return base_fee + users * price

@xw.func
@xw.arg("users", np.array, ndim=2)
@xw.arg("price", np.array)
def revenue2(base_fee, users, price):
    return base_fee + users * price
```

当你分别更改单元格`B5`或`H5`中的基本费用时，你会看到右侧示例比左侧示例快得多。Python 函数之间的差异很小，仅在参数装饰器上有所不同：基于数组的版本将`users`和`prices`作为 NumPy 数组读入——这里唯一的注意事项是通过在参数装饰器中设置`ndim=2`将`users`作为二维列向量读入。你可能记得 NumPy 数组类似于 DataFrame，但没有索引或标题，并且只有一种数据类型，但如果你需要更详细的复习，请再次查看第 4 章。

### 使用原始值

使用原始值意味着你跳过了 xlwings 在 pywin32（xlwings 在 Windows 上的依赖项）之上进行的数据准备和清理步骤。例如，这意味着你不能再直接使用 DataFrame，因为 pywin32 不理解它们，但如果你使用列表或 NumPy 数组，这可能不是问题。要使用带有原始值的 UDF，请在参数或返回装饰器中使用字符串`raw`作为`convert`参数。这等同于通过 xlwings `range`对象的`options`方法使用`raw`转换器，正如我们在第 9 章中所做的那样。与我们当时看到的一致，你在写操作期间将获得最大的速度提升。例如，在我的笔记本电脑上，调用以下函数而不使用返回装饰器会慢大约三倍：

```python
import numpy as np
import xlwings as xw

@xw.func
@xw.ret("raw")
def randn(i=1000, j=1000):
    """Returns an array with dimensions (i, j) with normally distributed
    pseudorandom numbers provided by NumPy's random.randn
    """
    return np.random.randn(i, j)
```

你可以在配套仓库`udfs`目录下的`raw_values`文件夹中找到相应的示例。使用 UDF 时，你还有另一个简单的选项来提高性能：通过缓存结果来防止重复计算慢速函数。

## 缓存

当你调用一个*确定性*函数时，即一个给定相同输入总是返回相同输出的函数，你可以将结果存储在*缓存*中：函数的重复调用不必再等待缓慢的计算，而是可以从缓存中获取已经预先计算好的结果。这最好用一个简短的例子来解释。一个非常基本的缓存机制可以用字典编程实现：

```python
In [7]: import time
```

```python
In [8]: cache = {}

        def slow_sum(a, b):
            key = (a, b)
            if key in cache:
                return cache[key]
            else:
                time.sleep(2)  # sleep for 2 seconds
                result = a + b
                cache[key] = result
                return result
```

当你第一次调用此函数时，`cache`是空的。因此，代码将执行`else`子句，其中包含模拟缓慢计算的人为两秒暂停。执行计算后，它会在返回结果之前将结果添加到`cache`字典中。现在，如果你在相同的 Python 会话中使用相同的参数第二次调用此函数，它将在`cache`中找到它并立即返回，而无需再次执行缓慢的计算。基于参数缓存结果也称为*记忆化*。因此，当你第一次和第二次调用函数时，你会看到时间差异：

```python
In [9]: %%time
        slow_sum(1, 2)
```

```
Wall time: 2.01 s
```

```
Out[9]: 3
```

```python
In [10]: %%time
         slow_sum(1, 2)
```

```
Wall time: 0 ns
```

```
Out[10]: 3
```

Python 有一个内置装饰器叫做`lru_cache`，它可以使你的生活变得非常轻松，你可以从标准库的`functools`模块中导入它。`lru`代表*最近最少使用*缓存，意味着它在丢弃最旧的结果之前保存最大数量的结果（默认为 128）。我们可以将其与上一节中的`google_trends`示例一起使用。只要我们只查询历史值，我们就可以安全地缓存结果。这不仅会使多次调用更快，还会减少我们发送给 Google 的请求数量，降低 Google 阻止我们的可能性——如果你在短时间内发送太多请求，这种情况可能会发生。以下是`get_interest_over_time`函数的前几行，其中包含应用缓存所需的更改：



```
from functools import lru_cache 

import pandas as pd
from pytrends.request import TrendReq
import matplotlib.pyplot as plt
import xlwings as xw

@lru_cache 
@xw.func(call_in_wizard=False)
@xw.arg("mids", xw.Range, doc="Machine IDs: A range of max 5 cells") 
@xw.arg("start_date", doc="A date-formatted cell")
@xw.arg("end_date", doc="A date-formatted cell")
def get_interest_over_time(mids, start_date, end_date):
    """查询 Google Trends - 在返回值中将常见编程语言的机器 ID (mid) 替换为其人类可读的等效名称，
    例如，返回 "Python" 而不是 "/m/05z1_"。
    """
    mids = mids.value 
```

![1](img/#ch12.xhtml_co_user_defined_functions__udfs__CO5-1)

导入 `lru_cache` 装饰器。

![2](img/#ch12.xhtml_co_user_defined_functions__udfs__CO5-2)

使用该装饰器。此装饰器必须位于 `xw.func` 装饰器之上。

![3](img/#ch12.xhtml_co_user_defined_functions__udfs__CO5-3)

默认情况下，`mids` 是一个列表。这在此处会产生问题，因为以列表作为参数的函数无法被缓存。根本原因在于列表是可变对象，不能用作字典的键，有关可变与不可变对象的更多信息，请参见附录 C。使用 `xw.Range` 转换器允许我们将 `mids` 作为 xlwings `range` 对象而非列表来获取，从而解决了我们的问题。

![4](img/#ch12.xhtml_co_user_defined_functions__udfs__CO5-4)

为了让代码的其余部分再次正常工作，我们现在需要通过 xlwings `range` 对象的 `value` 属性来获取值。

# 使用不同 Python 版本进行缓存

如果你使用的 Python 版本低于 3.8，你将不得不使用带括号的装饰器，如下所示：`@lru_cache()`。如果你使用的是 Python 3.9 或更高版本，请将 `@lru_cache` 替换为 `@cache`，它等同于 `@lru_cache(maxsize=None)`，即缓存永远不会清除旧值。你还需要从 `functools` 导入 `cache` 装饰器。

`xw.Range` 转换器在其他情况下也可能有用，例如，如果你需要在 UDF 中访问单元格公式而非值。在前面的例子中，你可以编写 `mids.formula` 来访问单元格的公式。你可以在配套代码库的 `udfs` 目录下的 `google_trends_cache` 文件夹中找到完整的示例。

既然你已经知道如何调整 UDF 的性能，让我们通过介绍 `xw.sub` 装饰器来结束本节。

## Sub 装饰器

在第 10 章中，我向你展示了如何通过激活 `Use UDF Server` 设置来加速 `RunPython` 调用。如果你只在 Windows 环境下工作，`xw.sub` 装饰器提供了一种替代 `RunPython`/`Use UDF Server` 组合的方式。这将允许你将 Python 函数作为 `Sub` 过程导入 Excel，而无需手动编写任何 `RunPython` 调用。在 Excel 中，你需要一个 `Sub` 过程才能将其附加到按钮上——使用 `xw.func` 装饰器得到的 Excel `Function` 是行不通的。要尝试此功能，请创建一个名为 `importsub` 的新 `quickstart` 项目。照例，首先 `cd` 到你希望创建项目的目录：

```
 (base)> xlwings quickstart importsub
```

在文件资源管理器中，导航到创建的 `importsub` 文件夹，在 Excel 中打开 `importsub.xlsm`，在 VS Code 中打开 `importsub.py`，然后如示例 12-6 所示，用 `@xw.sub` 装饰 `main` 函数。

##### 示例 12-6\. importsub.py（摘录）

```
import xlwings as xw

@xw.sub
def main():
    wb = xw.Book.caller()
    sheet = wb.sheets[0]
    if sheet["A1"].value == "Hello xlwings!":
        sheet["A1"].value = "Bye xlwings!"
    else:
        sheet["A1"].value = "Hello xlwings!"
```

在 xlwings 加载项中，点击 `Import Functions`，然后按 `Alt+F8` 查看可用的宏：除了使用 `RunPython` 的 `SampleCall` 之外，你现在还会看到一个名为 `main` 的宏。选择它并点击 `Run` 按钮——你将在单元格 `A1` 中看到熟悉的问候语。现在你可以像我们在第 10 章中所做的那样，将 `main` 宏分配给一个按钮。虽然 `xw.sub` 装饰器可以在 Windows 上让你的生活更轻松，但请记住，使用它会失去跨平台兼容性。通过 `xw.sub`，我们已经介绍了所有的 xlwings 装饰器——我在表 12-1 中再次进行了总结。

表 12-1\. xlwings 装饰器

| 装饰器 | 描述 |

| --- | --- |

| `xw.func` | 将此装饰器放在所有你希望作为 Excel 函数导入 Excel 的函数之上。 |

| `xw.sub` | 将此装饰器放在所有你希望作为 Excel Sub 过程导入 Excel 的函数之上。 |

| `xw.arg` | 对参数应用转换器和选项，例如，通过 `doc` 参数添加文档字符串，或者你可以通过提供 `pd.DataFrame` 作为第一个参数让一个范围作为 DataFrame 到达（这假设你已将 pandas 导入为 pd）。 |

| `xw.ret` | 对返回值应用转换器和选项，例如，通过提供 `index=False` 来抑制 DataFrame 的索引。 |

有关这些装饰器的更多详细信息，请查看 [xlwings 文档](https://docs.xlwings.org/en/stable/api.html#udf-decorators)。

# 结论

本章是关于编写 Python 函数并将其作为 UDF 导入 Excel，允许你通过单元格公式调用它们。通过 Google Trends 案例研究，你学习了如何分别使用 `arg` 和 `ret` 装饰器来影响函数参数和返回值的行为。最后一部分向你展示了一些性能技巧，并介绍了 `xw.sub` 装饰器，如果你只在 Windows 上工作，可以将其用作 `RunPython` 的替代品。用 Python 编写 UDF 的一个好处是，它允许你用更易于理解和维护的 Python 代码替换冗长复杂的单元格公式。我处理 UDF 的首选方式绝对是将 pandas DataFrames 与 Excel 的新动态数组结合使用，这种组合使得处理我们从 Google Trends 获得的这类数据（即具有动态行数的 DataFrame）变得容易。

就是这样——我们已经到达了本书的结尾！非常感谢你对我所诠释的现代 Excel 自动化和数据分析环境的兴趣！我的想法是向你介绍 Python 及其强大的开源包的世界，让你能够为下一个项目编写 Python 代码，而不是不得不处理 Excel 自己的解决方案（如 VBA 或 Power Query），从而在需要时轻松地从 Excel 转向其他工具。我希望我能给你一些实际的例子，让入门变得更容易。读完本书后，你现在知道如何：

*   用 Jupyter notebook 和 pandas 代码替换 Excel 工作簿

*   通过使用 OpenPyXL、xlrd、pyxlsb 或 xlwings 读取 Excel 工作簿，并用 pandas 进行合并，来批量处理它们

*   使用 OpenPyXL、XlsxWriter、xlwt 或 xlwings 生成 Excel 报告

*   使用 Excel 作为前端，并通过 xlwings 将其连接到几乎任何你想要的东西，无论是通过点击按钮还是编写 UDF

然而，你很快就会想要超越本书的范围。我邀请你时不时地查看[本书主页](https://www.xlwings.org/book)以获取更新和补充材料。本着这种精神，这里有一些你可以自己探索的想法：

*   使用 Windows 上的任务计划程序或 macOS/Linux 上的 cron 作业来定期运行 Python 脚本。例如，你可以每周五基于从 REST API 或数据库获取的数据创建一份 Excel 报告。



*   编写一个 Python 脚本，当 Excel 文件中的值满足特定条件时发送电子邮件警报。例如，当从多个工作簿汇总的账户余额低于某个值，或显示与内部数据库预期不同的值时。

*   编写代码以查找 Excel 工作簿中的错误：检查单元格错误，如`#REF!`或`#VALUE!`，或逻辑错误，例如确保公式包含其应包含的所有单元格。如果你开始使用专业的版本控制系统（如 Git）跟踪关键任务工作簿，甚至可以在每次提交新版本时自动运行这些测试。

如果这本书启发你自动化日常或每周下载数据并复制粘贴到 Excel 的流程，我将无比高兴。自动化不仅能为你节省时间，还能显著减少犯错的机会。如果你有任何反馈，请告诉我！你可以通过 O’Reilly 联系我，或在[配套仓库](https://github.com/fzumstein/python-for-excel)上提交问题，或在 Twitter 上@felixzumstein。

^(1) Windows 实现使用 COM 服务器（我在第 9 章中简要介绍了 COM 技术）。由于 macOS 上不存在 COM，UDF 必须从头重新实现，这是一项大量工作，目前尚未完成。

# 附录 A. Conda 环境

在第 2 章中，我通过解释 Anaconda Prompt 开头的`(base)`代表当前活动的名为`base`的 Conda 环境来介绍 Conda 环境。Anaconda 要求你始终在激活的环境中工作，但在 Windows 上启动 Anaconda Prompt 或在 macOS 上启动终端时，`base`环境会自动激活。使用 Conda 环境可以正确分离项目的依赖关系：如果你想尝试更新版本的包（如 pandas）而不更改`base`环境，可以在单独的 Conda 环境中进行。在本附录的第一部分，我将引导你创建一个名为`xl38`的 Conda 环境，我们将在其中安装我编写本书时使用的所有包版本。这将使你能够按原样运行本书中的示例，即使某些包在此期间发布了具有重大更改的新版本。在第二部分，我将向你展示如果你不喜欢默认行为，如何禁用`base`环境的自动激活。

# 创建新的 Conda 环境

在 Anaconda Prompt 上运行以下命令，创建一个名为`xl38`的新环境，使用 Python 3.8：

```
 (base)> conda create --name xl38 python=3.8
```

按下`Enter`后，Conda 将打印它将安装到新环境中的内容，并要求你确认：

```
Proceed ([y]/n)?
```

按`Enter`确认，或输入`n`取消。安装完成后，按如下方式激活新环境：

```
 (base)> conda activate xl38
(xl38)>
```

环境名称从`base`更改为`xl38`，你现在可以使用 Conda 或 pip 将包安装到这个新环境中，而不会影响任何其他环境（提醒：仅在包通过 Conda 不可用时使用 pip）。让我们继续安装本书中我使用的所有包版本。首先，仔细检查你是否在`xl38`环境中，即 Anaconda Prompt 显示`(xl38)`，然后按如下方式安装 Conda 包（以下命令应作为单个命令输入，换行仅用于显示目的）：

```
 (xl38)> conda install lxml=4.6.1 matplotlib=3.3.2 notebook=6.1.4 openpyxl=3.0.5
                      pandas=1.1.3 pillow=8.0.1 plotly=4.14.1
                      python-dateutil=2.8.1 requests=2.24.0 sqlalchemy=1.3.20
                      xlrd=1.2.0 xlsxwriter=1.3.7 xlutils=2.0.0 xlwings=0.20.8
                      xlwt=1.3.0
```

确认安装计划，并通过使用 pip 安装剩余的两个依赖项来完成环境设置：

```
 (xl38)> pip install pyxlsb==1.0.7 pytrends==4.7.3
(xl38)>
```

# 如何使用 xl38 环境

如果你想使用`xl38`环境而不是`base`环境来学习本书中的示例，请确保始终通过运行以下命令激活你的`xl38`环境：

```
 (base)> conda activate xl38
```

也就是说，无论我在哪里显示 Anaconda Prompt 为`(base)>`，你都希望它显示为`(xl38)>`。

要再次停用环境并返回`base`环境，请输入：

```
 (xl38)> conda deactivate
(base)>
```

如果你想完全删除环境，请运行以下命令：

```
 (base)> conda env remove --name xl38
```

除了手动执行步骤来创建`xl38`环境外，你还可以利用我包含在配套仓库的`conda`文件夹中的环境文件`xl38.yml`。运行以下命令即可完成所有操作：

```
 (base)> cd C:\Users\username\python-for-excel\conda
(base)> conda env create -f xl38.yml
(base)> conda activate xl38
(xl38)>
```

默认情况下，Anaconda 在 macOS 上打开终端或在 Windows 上打开 Anaconda Prompt 时总是激活`base`环境。如果你不喜欢这样，可以按照我接下来的说明禁用自动激活。

# 禁用自动激活

如果你不希望每次启动 Anaconda Prompt 时自动激活`base`环境，可以禁用它：这将要求你在命令提示符（Windows）或终端（macOS）上手动输入`conda activate base`才能使用 Python。

Windows

在 Windows 上，你需要使用常规命令提示符而不是 Anaconda Prompt。以下步骤将在普通命令提示符中启用`conda`命令。确保将第一行中的路径替换为 Anaconda 在你系统上安装的路径：

```
 > cd C:\Users\username\Anaconda3\condabin
> conda init cmd.exe
```

现在在普通命令提示符中按如下方式激活`base`环境：

```
 > conda activate base
(base)>
```

macOS

在 macOS 上，只需在终端中运行以下命令即可禁用自动激活：

```
 (base)> conda config --set auto_activate_base false
```

如果你想恢复，请使用`true`而不是`false`再次运行相同的命令。更改将在重启终端后生效。今后，你需要在再次使用`python`命令之前按如下方式激活`base`环境：

```
 > conda activate base
(base)>
```

# 附录 B. 高级 VS Code 功能

本附录向你展示 VS Code 中的调试器如何工作，以及如何直接从 VS Code 内部运行 Jupyter 笔记本。这些主题彼此独立，因此你可以按任何顺序阅读它们。

# 调试器

如果你曾经在 Excel 中使用过 VBA 调试器，我有个好消息：使用 VS Code 进行调试是非常相似的体验。让我们首先在 VS Code 中打开配套仓库中的文件`debugging.py`。点击行号`4`左侧的边距，使红点出现——这是你的断点，代码执行将在此处暂停。现在按`F5`开始调试：命令面板将出现，并显示调试配置选项。选择`Python File`以调试活动文件并运行代码，直到命中断点。该行将被高亮显示，代码执行暂停，参见图 B-1。调试时，状态栏变为橙色。

![pyfe ab01](img/pyfe_ab01.png)

###### 图 B-1\. VS Code 调试器在断点处停止



如果*变量窗格*没有自动出现在左侧，请确保点击`运行`菜单以查看变量的值。或者，你也可以将鼠标悬停在源代码中的变量上，查看其值的工具提示。在顶部，你会看到*调试工具栏*，它提供了以下按钮（从左到右）：`继续`、`逐过程`、`逐语句`、`跳出`、`重新启动`和`停止`。当你将鼠标悬停在它们上面时，还会看到键盘快捷键。让我们看看每个按钮的功能：

## 继续

这会继续运行程序，直到遇到下一个断点或程序结束。如果到达程序末尾，调试过程将停止。

## 逐过程

调试器将前进一行。*逐过程*意味着调试器不会逐行执行不属于当前作用域的代码。例如，它不会逐行进入你调用的函数代码——但该函数仍会被调用！

## 逐语句

如果你有调用函数的代码，*逐语句*将导致调试器进入该函数。如果该函数在不同的文件中，调试器将为你打开该文件。

## 跳出

如果你使用`逐语句`进入了某个函数，*跳出*将使调试器返回到上一级，直到最终回到最初调用`逐语句`的最高级别。

## 重新启动

这将停止当前的调试过程，并从头开始一个新的调试过程。

## 停止

这将停止当前的调试过程。

现在你知道了每个按钮的功能，点击`逐过程`前进一行，看看变量`c`如何出现在变量窗格中，然后点击`继续`完成此调试练习。

如果你保存了调试配置，每次按`F5`时，命令面板就不会再弹出并询问你配置：点击活动栏中的`运行`图标，然后按链接`创建 launch.json 文件`。这将导致命令面板再次出现，当你选择`Python 文件`时，它会在名为`.vscode`的目录下创建`launch.json`文件。现在当你按`F5`时，调试器将立即启动。如果你需要更改配置或想再次看到命令面板弹出，请编辑或删除`.vscode`目录中的`launch.json`文件。

# VS Code 中的 Jupyter Notebooks

除了在网页浏览器中运行 Jupyter notebooks，你也可以直接用 VS Code 运行它们。此外，VS Code 还提供了便捷的变量资源管理器以及将 notebook 转换为标准 Python 文件而不丢失单元格功能的选项。这使得使用调试器或在不同 notebooks 之间复制/粘贴单元格变得更加容易。让我们开始在 VS Code 中运行一个 notebook 吧！

## 运行 Jupyter Notebooks

点击活动栏上的`资源管理器`图标，并从配套仓库中打开`ch05.ipynb`。要继续，你需要通过点击弹出通知中的`信任`来使 notebook 成为受信任的。notebook 的布局看起来与浏览器中的略有不同，以匹配 VS Code 的其余部分，但除此之外，体验是相同的，包括所有键盘快捷键。让我们通过`Shift+Enter`运行前三个单元格。如果 Jupyter notebook 服务器尚未运行，这将启动它（你会在 notebook 的右上角看到状态）。运行单元格后，点击 notebook 顶部菜单中的计算器按钮：这将打开*变量资源管理器*，你可以在其中查看当前存在的所有变量的值，参见图 B-2。也就是说，你只能找到已运行单元格中的变量。

## 在 VS Code 中保存 Jupyter Notebooks

要在 VS Code 中保存 notebooks，你需要使用 notebook 顶部的`保存`按钮，或在 Windows 上按`Ctrl+S`，在 macOS 上按`Command+S`。`文件` > `保存`将不起作用。

![pyfe ab02](img/pyfe_ab02.png)

###### 图 B-2. Jupyter notebook 变量资源管理器

如果你使用像嵌套列表、NumPy 数组或 DataFrames 这样的数据结构，你可以双击变量：这将打开*数据查看器*，并为你提供熟悉的类似电子表格的视图。图 B-3 显示了双击变量 `df` 后的数据查看器。

![pyfe ab03](img/pyfe_ab03.png)

###### 图 B-3. Jupyter notebook 数据查看器

虽然 VS Code 允许你运行标准的 Jupyter notebook 文件，但它也允许你将 notebooks 转换为普通的 Python 文件——而不会丢失你的单元格。让我们看看它是如何工作的！

## 带有代码单元格的 Python 脚本

要在标准 Python 文件中使用 Jupyter notebook 单元格，VS Code 使用一个特殊的注释来标记单元格：`# %%`。要转换现有的 Jupyter notebook，请打开它并点击 notebook 顶部菜单中的`导出为`按钮，参见图 B-2。这将允许你从命令面板中选择`Python 文件`。然而，与其转换现有文件，不如让我们创建一个名为 `cells.py` 的新文件，内容如下：

```
# %%
3 + 4
# %% [markdown]
# # This is a Title
#
# Some markdown content
```

Markdown 单元格需要以 `# %% [markdown]` 开头，并且整个单元格需要标记为注释。如果你想将这样的文件作为 notebook 运行，请将鼠标悬停在第一个单元格上时出现的`在下方运行`链接。这将在右侧打开*Python 交互式窗口*，参见图 B-4。

![pyfe ab04](img/pyfe ab04.png)

###### 图 B-4. Python 交互式窗口

Python 交互式窗口再次显示为 notebook。要将你的文件导出为 `ipynb` 格式，请点击 Python 交互式窗口顶部的`保存`图标（*导出为 Jupyter notebook*）。Python 交互式窗口还在底部为你提供了一个单元格，你可以在其中交互式地执行代码。使用常规 Python 文件而不是 Jupyter notebooks，允许你使用 VS Code 调试器，并使版本控制工作更容易，因为输出单元格（通常在版本之间增加很多噪音）会被忽略。

# 附录 C. 高级 Python 概念

在本附录中，我们将仔细研究以下三个主题：类和对象、时区感知的 datetime 对象以及可变与不可变对象。这些主题彼此独立，因此你可以按任何顺序阅读它们。

## 类和对象

在本节中，我们将编写自己的类，以更好地理解类和对象之间的关系。类定义了新的对象类型：类的行为就像你用来烤蛋糕的弹簧扣活底模具。根据你使用的原料，你会得到不同的蛋糕，例如，巧克力蛋糕或芝士蛋糕。从弹簧扣模具（类）中取出蛋糕（对象）的过程称为*实例化*，这就是为什么对象也被称为类的*实例*。无论是巧克力蛋糕还是芝士蛋糕，它们都是蛋糕的一种*类型*：类允许你定义新的数据类型，将相关的数据（*属性*）和函数（*方法*）放在一起，从而帮助你构建和组织代码。现在让我回到第 3 章中的赛车游戏示例，来定义我们自己的类：

```
In [1]: class Car:
            def __init__(self, color, speed=0):
                self.color = color
                self.speed = speed

            def accelerate(self, mph):
                self.speed += mph
```



这是一个简单的 `Car` 类，包含两个方法。方法是类定义的一部分，本质上是函数。这个类有一个名为 `accelerate` 的常规方法，它会改变该类实例的数据（速度）。还有一个特殊方法，以双下划线开头和结尾，名为 `__init__`。当对象被*初始化*时，Python 会自动调用它，以便为对象附加一些初始数据。每个方法的第一个参数代表类的实例，按照惯例称为 `self`。当你看到如何使用 `Car` 类时，这一点会变得更清楚。首先，让我们实例化两个汽车对象。你调用类的方式与调用函数相同：通过添加括号并提供 `__init__` 方法的参数来调用类。你永远不需要为 `self` 提供任何内容，因为 Python 会处理它。在这个示例中，`self` 将分别是 `car1` 或 `car2`：

```
In [2]: # 让我们实例化两个汽车对象
        car1 = Car("red")
        car2 = Car(color="blue")
```

当你调用一个类时，你实际上是在调用 `__init__` 函数，这就是为什么所有关于函数参数的规则也适用于此：对于 `car1`，我们提供的是位置参数，而对于 `car2`，我们使用的是关键字参数。从 `Car` 类实例化两个汽车对象后，我们将查看它们的属性并调用它们的方法。正如我们将看到的，在加速 `car1` 之后，`car1` 的速度发生了变化，但 `car2` 的速度保持不变，因为这两个对象是相互独立的：

```
In [3]: # 默认情况下，对象会打印其内存地址
        car1
```

```
Out[3]: <__main__.Car at 0x7fea812e3890>
```

```
In [4]: # 属性允许你访问对象的数据
        car1.color
```

```
Out[4]: 'red'
```

```
In [5]: car1.speed
```

```
Out[5]: 0
```

```
In [6]: # 在 car1 上调用 accelerate 方法
        car1.accelerate(20)
```

```
In [7]: # car1 的 speed 属性发生了变化
        car1.speed
```

```
Out[7]: 20
```

```
In [8]: # car2 的 speed 属性保持不变
        car2.speed
```

```
Out[8]: 0
```

Python 还允许你直接更改属性，而无需使用方法：

```
In [9]: car1.color = "green"
```

```
In [10]: car1.color
```

```
Out[10]: 'green'
```

```
In [11]: car2.color  # 未改变
```

```
Out[11]: 'blue'
```

总结一下：类定义了对象的属性和方法。类允许你将相关的函数（“方法”）和属性（“数据”）分组在一起，以便通过点表示法方便地访问它们：`myobject.attribute` 或 `myobject.method()`。

# 使用时区感知的 `datetime` 对象

在第 3 章中，我们简要介绍了时区无关的 `datetime` 对象。如果时区很重要，你通常在 *UTC* 时区工作，只在显示时转换为本地时区。UTC 代表*协调世界时*，是格林威治标准时间（GMT）的继承者。当你使用 Excel 和 Python 时，你可能希望将 Excel 提供的无时区时间戳转换为时区感知的 `datetime` 对象。对于 Python 中的时区支持，你可以使用 `dateutil` 包，它不是标准库的一部分，但随 Anaconda 预装。以下示例展示了使用 `datetime` 对象和时区时的一些常见操作：

```
In [12]: import datetime as dt
         from dateutil import tz
```

```
In [13]: # 时区无关的 datetime 对象
         timestamp = dt.datetime(2020, 1, 31, 14, 30)
         timestamp.isoformat()
```

```
Out[13]: '2020-01-31T14:30:00'
```

```
In [14]: # 时区感知的 datetime 对象
         timestamp_eastern = dt.datetime(2020, 1, 31, 14, 30,
                                         tzinfo=tz.gettz("US/Eastern"))
         # 以 isoformat 打印可以轻松看出
         # 与 UTC 的偏移量
         timestamp_eastern.isoformat()
```

```
Out[14]: '2020-01-31T14:30:00-05:00'
```

```
In [15]: # 将时区分配给无时区的 datetime 对象
         timestamp_eastern = timestamp.replace(tzinfo=tz.gettz("US/Eastern"))
         timestamp_eastern.isoformat()
```

```
Out[15]: '2020-01-31T14:30:00-05:00'
```

```
In [16]: # 从一个时区转换到另一个时区。
         # 由于 UTC 时区非常常用，
         # 有一个快捷方式：tz.UTC
         timestamp_utc = timestamp_eastern.astimezone(tz.UTC)
         timestamp_utc.isoformat()
```

```
Out[16]: '2020-01-31T19:30:00+00:00'
```

```
In [17]: # 从时区感知转换为无时区
         timestamp_eastern.replace(tzinfo=None)
```

```
Out[17]: datetime.datetime(2020, 1, 31, 14, 30)
```

```
In [18]: # 不带时区的当前时间
         dt.datetime.now()
```

```
Out[18]: datetime.datetime(2021, 1, 3, 11, 18, 37, 172170)
```

```
In [19]: # UTC 时区的当前时间
         dt.datetime.now(tz.UTC)
```

```
Out[19]: datetime.datetime(2021, 1, 3, 10, 18, 37, 176299, tzinfo=tzutc())
```

# 可变与不可变的 Python 对象

在 Python 中，可以改变其值的对象称为*可变*对象，不能改变的称为*不可变*对象。表 C-1 展示了不同数据类型的分类。

**表 C-1. 可变和不可变数据类型**

| 可变性 | 数据类型 |
| --- | --- |
| 可变 | 列表、字典、集合 |
| 不可变 | 整数、浮点数、布尔值、字符串、datetime、元组 |

了解这种区别很重要，因为可变对象的行为可能与你习惯的其他语言（包括 VBA）不同。看看下面的 VBA 代码片段：

```
Dim a As Variant, b As Variant
a = Array(1, 2, 3)
b = a
a(1) = 22
Debug.Print a(0) & ", " & a(1) & ", " & a(2)
Debug.Print b(0) & ", " & b(1) & ", " & b(2)
```

这会打印出以下内容：

```
1, 22, 3
1, 2, 3
```

现在让我们在 Python 中用列表（list）来完成同样的例子，这里我们用列表代替了 VBA 中的数组：

```
In [20]: a = [1, 2, 3]
         b = a
         a[1] = 22
         print(a)
         print(b)
```

```
[1, 22, 3]
[1, 22, 3]
```

这里发生了什么？在 Python 中，变量是“附加”到对象上的名称。通过执行 `b = a`，你将两个名称附加到同一个对象，即列表 `[1, 2, 3]`。因此，所有附加到该对象的变量都会显示对列表的更改。但这只发生在可变对象上：如果你将列表替换为不可变对象（如元组），更改 `a` 不会改变 `b`。如果你想让像 `b` 这样的可变对象独立于 `a` 的更改，你必须显式复制列表：

```
In [21]: a = [1, 2, 3]
         b = a.copy()
```

```
In [22]: a
```

```
Out[22]: [1, 2, 3]
```

```
In [23]: b
```

```
Out[23]: [1, 2, 3]
```

```
In [24]: a[1] = 22  # 更改 "a"...
```

```
In [25]: a
```

```
Out[25]: [1, 22, 3]
```

```
In [26]: b  # ...不会影响 "b"
```

```
Out[26]: [1, 2, 3]
```

通过使用列表的 `copy` 方法，你创建的是一个*浅拷贝*：你会得到列表的一个副本，但如果列表包含可变元素，这些元素仍然是共享的。如果你想递归地复制所有元素，你需要使用标准库中的 `copy` 模块进行*深拷贝*：

```
In [27]: import copy
         b = copy.deepcopy(a)
```

现在让我们看看当使用可变对象作为函数参数时会发生什么。

## 使用可变对象作为参数调用函数

如果你来自 VBA，你可能习惯于将函数参数标记为按引用传递（`ByRef`）或按值传递（`ByVal`）：当你将一个变量作为参数传递给函数时，函数将能够更改它（`ByRef`）或在值的副本上操作（`ByVal`），从而保持原始变量不变。`ByRef` 是 VBA 中的默认方式。考虑以下 VBA 函数：

```
Function increment(ByRef x As Integer) As Integer
    x = x + 1
    increment = x
End Function
```

然后，像这样调用函数：




## 子过程 call_increment()

```vb
Sub call_increment()
    Dim a As Integer
    a = 1
    Debug.Print increment(a)
    Debug.Print a
End Sub
```

这将打印以下内容：

```
2
2
```

然而，如果你将 `increment` 函数中的 `ByRef` 改为 `ByVal`，它将打印：

```
2
1
```

这在 Python 中是如何工作的？当你传递变量时，你传递的是指向对象的名称。这意味着行为取决于对象是否可变。让我们先使用一个不可变对象：

```python
In [28]: def increment(x):
             x = x + 1
             return x
```

```python
In [29]: a = 1
         print(increment(a))
         print(a)
```

```
2
1
```

现在让我们用一个可变对象重复这个例子：

```python
In [30]: def increment(x):
             x[0] = x[0] + 1
             return x
```

```python
In [31]: a = [1]
         print(increment(a))
         print(a)
```

```
[2]
[2]
```

如果对象是可变的，而你希望保持原始对象不变，你需要传入该对象的一个副本：

```python
In [32]: a = [1]
         print(increment(a.copy()))
         print(a)
```

```
[2]
[1]
```

另一个需要注意的情况是在函数定义中使用可变对象作为默认参数——让我们看看为什么！

## 使用可变对象作为默认参数的函数

当你编写函数时，通常不应该使用可变对象作为默认参数。原因是默认参数的值只在函数定义时计算一次，而不是在每次调用函数时都计算。因此，使用可变对象作为默认参数可能导致意外行为：

```python
In [33]: # Don't do this:
         def add_one(x=[]):
             x.append(1)
             return x
```

```python
In [34]: add_one()
```

```
Out[34]: [1]
```

```python
In [35]: add_one()
```

```
Out[35]: [1, 1]
```

如果你想使用一个空列表作为默认参数，请改用以下方法：

```python
In [36]: def add_one(x=None):
             if x is None:
                 x = []
             x.append(1)
             return x
```

```python
In [37]: add_one()
```

```
Out[37]: [1]
```

```python
In [38]: add_one()
```

```
Out[38]: [1]
```

