# Python 数据科学手册


![](img/cover.png)

## 对*Python 数据科学手册*第二版的赞誉

> 如今市面上有许多数据科学书籍，但我发现 Jake VanderPlas 的这本书尤为出色。他将一个非常广泛且复杂的主题分解得易于理解，文笔出色，练习能让你快速运用概念。
>
> Celeste Stinger，站点可靠性工程师

> Jake VanderPlas 在分享知识方面的专业知识和热情毋庸置疑。这个全新更新的版本提供了清晰、易于遵循的示例，将帮助你成功设置和使用基本的数据科学和机器学习工具。如果你准备好深入探索使用基于 Python 的工具从数据中获取真正洞察的核心技术，那么这本书就是为你准备的！
>
> Anne Bonner，Content Simplicity 创始人兼首席执行官

> 多年来，*Python 数据科学手册*一直是我向数据科学学生推荐的最爱。第二版在已经非常出色的书籍基础上进行了改进，包含了引人入胜的 Jupyter 笔记本，让你可以在阅读的同时执行你最喜欢的数据科学流程。
>
> Noah Gift，杜克大学驻校高管及 Pragmatic AI Labs 创始人

> 这个更新版本很好地介绍了使 Python 成为数据科学和科学计算首选语言的库，以易于理解的风格呈现，并贯穿了优秀的示例。
>
> Allen Downey，《Think Python》和《Think Bayes》的作者

> *Python 数据科学手册*是学习 Python 数据科学栈的读者的绝佳指南。通过以平易近人的方式编写的完整实践示例，读者无疑将学会如何有效地存储、操作数据集并从中获取洞察。
>
> William Jamir Silva，Adjust GmbH 高级软件工程师

> Jake VanderPlas 一直致力于为学习数据科学的人分解 Python 核心概念和工具，在*Python 数据科学手册*的第二版中，他再次做到了这一点。在这本书中，他概述了入门所需的所有工具，并解释了某些事物为何如此的背景知识，而且是以一种易于理解的方式呈现。
>
> Jackie Kazil，Mesa 库创建者及数据科学领导者



## 前言

### 什么是数据科学？

这是一本关于使用 Python 进行数据科学的书，这立刻引出了一个问题：什么是*数据科学*？这是一个出奇难以精确定义的术语，尤其是考虑到这个词已经变得如此普遍。直言不讳的批评者曾将其斥为多余的标签（毕竟，哪门科学不涉及数据？）或仅仅是用来美化简历、吸引过度热情的技术招聘人员的简单流行语。

在我看来，这些批评忽略了一些重要的东西。数据科学，尽管其炒作的外表，或许是我们对跨学科技能的最佳标签，这些技能在工业和学术界的许多应用中正变得越来越重要。这个*跨学科*的部分是关键：在我看来，数据科学现有的最佳定义由 Drew Conway 的数据科学维恩图阐释，该图于 2010 年 9 月首次发表在他的博客上（图 P-1）。

虽然一些交集标签有点戏谑，但这个图捕捉到了我认为人们说“数据科学”时所指的本质：它从根本上说是一门跨学科的学科。数据科学包含三个不同且重叠的领域：*统计学家*的技能，他们知道如何建模和总结数据集（这些数据集正变得越来越大）；*计算机科学家*的技能，他们能够设计和使用算法来高效地存储、处理和可视化这些数据；以及*领域专业知识*——我们可能认为是某个学科的“经典”训练——这对于提出正确的问题并将答案置于上下文中都是必要的。

考虑到这一点，我鼓励你不要将数据科学视为一个需要学习的新知识领域，而是视为一套可以在你当前专业领域内应用的新技能。无论你是在报告选举结果、预测股票回报、优化在线广告点击、识别显微镜照片中的微生物、寻找新的天体类别，还是在任何其他领域处理数据，本书的目标都是赋予你针对所选主题领域提出和回答新问题的能力。

![pdsh2 0001](img/pdsh2_0001.png)

###### 图 P-1. Drew Conway 的数据科学维恩图（来源：[Drew Conway](https://oreil.ly/PkOOw)，经许可使用）

### 这本书适合谁？

在我于华盛顿大学以及各种技术会议和聚会上的教学中，我听到的最常见问题之一是：“我应该如何学习 Python？”提问者通常是具有技术背景的学生、开发者或研究人员，通常已经具备编写代码和使用计算及数值工具的扎实背景。这些人大多不是想学习 Python 本身，而是想学习这门语言，目的是将其作为数据密集型和计算科学的工具。虽然网上有大量针对这类受众的视频、博客文章和教程，但我长期以来一直对这个问题缺乏一个单一的好答案感到沮丧；正是这一点激发了我写这本书。




本书并非旨在作为 Python 或通用编程的入门指南；我假设读者已熟悉 Python 语言，包括定义函数、赋值变量、调用对象方法、控制程序流程以及其他基本任务。相反，本书旨在帮助 Python 用户学习使用 Python 的数据科学工具栈——即下一节提到的那些库及相关工具——以高效地存储、操作数据并从中获取洞察。

## 为何选择 Python？

在过去的几十年里，Python 已发展成为科学计算任务（包括大型数据集的分析和可视化）的一流工具。这对于 Python 语言的早期支持者来说可能有些意外：该语言本身并非专门为数据分析或科学计算而设计。Python 在数据科学领域的实用性主要源于庞大且活跃的第三方包生态系统：用于操作同质数组数据的`NumPy`，用于操作异质和带标签数据的`Pandas`，用于常见科学计算任务的`SciPy`，用于生成出版级质量可视化的`Matplotlib`，用于交互式执行和共享代码的`IPython`，用于机器学习的`Scikit-Learn`，以及后续页面将提到的许多其他工具。

如果您正在寻找 Python 语言本身的指南，我建议您参考本书的姊妹项目，[*《Python 快速上手》*](https://oreil.ly/jFtWj)。这份简短的报告概述了 Python 语言的基本特性，面向已经熟悉一种或多种其他编程语言的数据科学家。

## 本书大纲

本书的每个编号部分都专注于一个特定的包或工具，它们共同构成了 Python 数据科学故事的基础部分，并被分解为简短、独立的章节，每章讨论一个概念：

*   第一部分，“Jupyter：超越普通 Python” 介绍了`IPython`和`Jupyter`。这些包提供了许多使用 Python 的数据科学家工作的计算环境。

*   第二部分，“NumPy 入门” 专注于`NumPy`库，它提供了`ndarray`，用于在 Python 中高效存储和操作密集数据数组。

*   第三部分，“使用 Pandas 进行数据操作” 介绍了`Pandas`库，它提供了`DataFrame`，用于在 Python 中高效存储和操作带标签/列式数据。

*   第四部分，“使用 Matplotlib 进行可视化” 集中介绍`Matplotlib`，这是一个在 Python 中提供灵活数据可视化功能的库。

*   第五部分，“机器学习” 专注于`Scikit-Learn`库，它提供了最重要且成熟的机器学习算法的高效、简洁的 Python 实现。

PyData 的世界无疑远不止这六个包，而且每天都在增长。考虑到这一点，我在本书中始终尽力提供对其他有趣工作、项目和包的参考，这些都在推动 Python 所能实现的边界。然而，我所关注的包目前是 Python 数据科学领域许多工作的基础，即使生态系统在其周围持续发展，我预计它们仍将保持重要性。

## 安装注意事项

安装 Python 和支持科学计算的库套件非常简单。本节将概述设置计算机时需要注意的一些事项。

虽然有多种安装 Python 的方法，但我建议在数据科学中使用的是 Anaconda 发行版，无论您使用 Windows、Linux 还是 macOS，其工作方式都类似。Anaconda 发行版有两种形式：

*   [Miniconda](https://oreil.ly/dH7wJ) 提供了 Python 解释器本身，以及一个名为`conda`的命令行工具，它作为一个面向 Python 包的跨平台包管理器运行，其精神类似于 Linux 用户可能熟悉的`apt`或`yum`工具。

*   [Anaconda](https://oreil.ly/ndxjm) 包含 Python 和`conda`，此外还捆绑了一套其他预装的、面向科学计算的包。由于这个捆绑包的大小，预计安装将占用数 GB 的磁盘空间。

Anaconda 中包含的任何包也可以手动安装在 Miniconda 之上；因此，我建议从 Miniconda 开始。

要开始使用，请下载并安装 Miniconda 包——确保选择 Python 3 版本——然后安装本书中使用的核心包：

```
[~]$ conda install numpy pandas scikit-learn matplotlib seaborn jupyter
```

在整本书中，我们还将使用 Python 科学生态系统中其他更专业的工具；安装通常就像输入`conda install packagename`一样简单。如果您遇到默认`conda`通道中不可用的包，请务必查看[*conda-forge*](https://oreil.ly/CCvwQ)，这是一个广泛、社区驱动的`conda`包仓库。

有关`conda`的更多信息，包括创建和使用`conda`环境（我*强烈*推荐）的信息，请参阅[conda 的在线文档](https://oreil.ly/MkqPw)。

## 本书使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**`等宽粗体`**

显示用户应按字面意思输入的命令或其他文本。

*`等宽斜体`*

显示应替换为用户提供的值或由上下文确定的值的文本。

###### 注意

此元素表示一般性说明。

## 使用代码示例

补充材料（代码示例、图表等）可从 [*http://github.com/jakevdp/PythonDataScienceHandbook*](http://github.com/jakevdp/PythonDataScienceHandbook) 下载。

如果您对使用代码示例有技术问题或遇到问题，请发送电子邮件至 *bookquestions@oreilly.com*。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制大部分代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O'Reilly 书籍中的示例则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量的示例代码纳入产品文档则需要许可。

我们感谢但通常不要求署名。署名通常包括标题、作者、出版商和 ISBN。例如：“*Python Data Science Handbook*, 第 2 版，作者 Jake VanderPlas (O’Reilly)。版权所有 2023 Jake VanderPlas, 978-1-098-12122-8。”

如果您觉得您对代码示例的使用超出了合理使用范围或上述许可范围，请随时通过 *permissions@oreilly.com* 联系我们。

## O'Reilly 在线学习

###### 注意




四十多年来，[O'Reilly Media](https://oreilly.com) 一直致力于提供技术与商业培训、知识和见解，以帮助企业取得成功。

我们独特的专家与创新者网络，通过书籍、文章以及我们的在线学习平台分享他们的知识和专长。O'Reilly 的在线学习平台为您提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的海量文本和视频资源。欲了解更多信息，请访问 [`oreilly.com`](https://oreilly.com)。

### 如何联系我们

有关本书的意见和问题，请致函出版商：

*   O'Reilly Media, Inc.

*   1005 Gravenstein Highway North

*   Sebastopol, CA 95472

*   800-998-9938（美国或加拿大）

*   707-829-0515（国际或本地）

*   707-829-0104（传真）

我们为本书设有网页，列出了勘误、示例和任何其他信息。您可以通过 [`oreil.ly/python-data-science-handbook`](https://oreil.ly/python-data-science-handbook) 访问此页面。

发送电子邮件至 bookquestions@oreilly.com 以评论或提出有关本书的技术问题。

有关我们书籍和课程的新闻和信息，请访问 [`oreilly.com`](https://oreilly.com)。

在 LinkedIn 上找到我们：[`linkedin.com/company/oreilly-media`](https://linkedin.com/company/oreilly-media)。

在 Twitter 上关注我们：[`twitter.com/oreillymedia`](https://twitter.com/oreillymedia)。

在 YouTube 上观看我们：[`youtube.com/oreillymedia`](https://youtube.com/oreillymedia)。

## 第一部分 Jupyter：超越普通 Python

Python 的开发环境有很多选择，我经常被问到我自己工作中使用哪一个。我的回答有时会让人惊讶：我偏好的环境是 [IPython](http://ipython.org) 加上一个文本编辑器（对我来说，根据心情选择 Emacs 或 VSCode）。Jupyter 起源于 IPython shell，它由 Fernando Perez 于 2001 年创建，作为一个增强的 Python 解释器，此后已发展成为一个旨在提供（用 Perez 的话说）“覆盖整个研究计算生命周期的工具”的项目。如果 Python 是我们数据科学任务的引擎，那么你可以将 Jupyter 视为交互式控制面板。

Jupyter 不仅是 Python 的一个有用的交互式接口，还为该语言提供了一些有用的语法补充；我们将在此介绍其中最有用的部分。Jupyter 项目提供的最熟悉的界面可能是 Jupyter Notebook，这是一个基于浏览器的环境，对于开发、协作、共享甚至发布数据科学成果都非常有用。作为笔记本格式有用性的一个例子，看看你正在阅读的这一页就足够了：本书的整个手稿都是作为一组 Jupyter 笔记本编写的。

本书的这一部分将首先介绍一些对数据科学实践有用的 Jupyter 和 IPython 功能，特别关注它们在 Python 标准功能之外提供的语法。接下来，我们将更深入地探讨一些更有用的*魔法命令*，这些命令可以加速创建和使用数据科学代码的常见任务。最后，我们将介绍笔记本的一些特性，这些特性使其在理解数据和共享结果方面非常有用。

### 第 1 章 IPython 和 Jupyter 入门

在编写用于数据科学的 Python 代码时，我通常在三种工作模式之间切换：我使用 IPython shell 尝试简短的命令序列，使用 Jupyter Notebook 进行较长的交互式分析以及与他人共享内容，以及使用交互式开发环境（IDE）如 Emacs 或 VSCode 来创建可重用的 Python 包。本章重点介绍前两种模式：IPython shell 和 Jupyter Notebook。使用 IDE 进行软件开发是数据科学家工具箱中的重要第三种工具，但我们在此不会直接讨论。

#### 启动 IPython Shell

本部分的文本，像本书的大部分内容一样，不是设计来被动吸收的。我建议你在阅读时，跟随并尝试我们介绍的工具和语法：通过这样做建立的肌肉记忆将比仅仅阅读它有用得多。首先通过在命令行输入 `ipython` 来启动 IPython 解释器；或者，如果你安装了像 Anaconda 或 EPD 这样的发行版，可能会有一个特定于你系统的启动器。

一旦你这样做，你应该会看到如下提示符：

```
Python 3.9.2 (v3.9.2:1a79785e3e, Feb 19 2021, 09:06:10)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.21.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]:
```

有了这个，你就可以开始跟随操作了。

#### 启动 Jupyter Notebook

Jupyter Notebook 是 IPython shell 的基于浏览器的图形界面，并在其基础上构建了丰富的动态显示功能。除了执行 Python/IPython 语句外，笔记本还允许用户包含格式化文本、静态和动态可视化、数学方程、JavaScript 小部件等等。此外，这些文档可以保存为其他人可以在自己的系统上打开并执行代码的方式。

尽管你将通过网络浏览器窗口查看和编辑 Jupyter 笔记本，但它们必须连接到一个正在运行的 Python 进程才能执行代码。你可以通过在系统 shell 中运行以下命令来启动此进程（称为“内核”）：

```
 $ jupyter lab
```

此命令将启动一个本地 Web 服务器，该服务器将对你的浏览器可见。它会立即输出一个日志，显示它正在做什么；该日志将如下所示：

```
 $ jupyter lab
[ServerApp] Serving notebooks from local directory: /Users/jakevdp/ \
PythonDataScienceHandbook
[ServerApp] Jupyter Server 1.4.1 is running at:
[ServerApp] http://localhost:8888/lab?token=dd852649
[ServerApp] Use Control-C to stop this server and shut down all kernels
(twice to skip confirmation).
```

发出命令后，你的默认浏览器应自动打开并导航到列出的本地 URL；确切的地址将取决于你的系统。如果浏览器没有自动打开，你可以打开一个窗口并手动输入此地址（在此示例中为 `http://localhost:8888/lab/`）。

#### IPython 中的帮助和文档

如果你在本章中只读一节，请读这一节：我发现这里讨论的工具是 IPython 对我日常工作流程最具变革性的贡献。

当一个懂技术的人被要求帮助朋友、家人或同事解决计算机问题时，大多数时候这与其说是知道答案，不如说是知道如何快速找到未知的答案。在数据科学中也是如此：可搜索的网络资源，如在线文档、邮件列表讨论和 Stack Overflow 答案，包含大量信息，甚至（尤其是？）关于你之前发现自己搜索过的主题。成为一名有效的数据科学实践者，与其说是记住每种可能情况应该使用的工具或命令，不如说是学会有效地找到你不知道的信息，无论是通过网络搜索引擎还是其他方式。

IPython/Jupyter 最有用的功能之一是缩短用户与能帮助他们有效工作的文档和搜索类型之间的差距。虽然网络搜索在回答复杂问题方面仍然发挥作用，但仅通过 IPython 就可以找到大量信息。IPython 可以在几次按键内帮助回答的一些问题示例包括：

*   我如何调用这个函数？它有哪些参数和选项？



### 在 IPython 和 Jupyter 中访问文档与源代码

*   这个 Python 对象的源代码是什么样的？
*   我导入的这个包里有什么？
*   这个对象有哪些属性或方法？

这里我们将讨论 IPython shell 和 Jupyter Notebook 中提供的工具，以便快速访问这些信息，即使用 `?` 字符探索文档，使用 `??` 字符探索源代码，以及使用 Tab 键进行自动补全。

#### 使用 ? 访问文档

Python 语言及其数据科学生态系统在设计时充分考虑了用户需求，而其中重要的一部分就是文档的访问。每个 Python 对象都包含一个指向字符串的引用，称为 *docstring*（文档字符串），在大多数情况下，它会包含该对象的简要摘要及其使用方法。Python 有一个内置的 `help` 函数，可以访问此信息并打印结果。例如，要查看内置 `len` 函数的文档，你可以执行以下操作：

```
In [1]: help(len)
Help on built-in function len in module builtins:

len(obj, /)
    Return the number of items in a container.
```

根据你的解释器，此信息可能以内联文本或单独的弹出窗口形式显示。

由于查找对象的帮助信息非常常见且有用，IPython 和 Jupyter 引入了 `?` 字符作为访问此文档和其他相关信息的简写：

```
In [2]: len?
Signature: len(obj, /)
Docstring: Return the number of items in a container.
Type:      builtin_function_or_method
```

这种表示法几乎适用于任何内容，包括对象方法：

```
In [3]: L = [1, 2, 3]
In [4]: L.insert?
Signature: L.insert(index, object, /)
Docstring: Insert object before index.
Type:      builtin_function_or_method
```

甚至对象本身，会显示其类型的文档：

```
In [5]: L?
Type:        list
String form: [1, 2, 3]
Length:      3
Docstring:
Built-in mutable sequence.

If no argument is given, the constructor creates a new empty list.
The argument must be an iterable if specified.
```

重要的是，这甚至适用于你自己创建的函数或其他对象！这里我们将定义一个带有文档字符串的小函数：

```
In [6]: def square(a):
  ....:     """Return the square of a."""
  ....:     return a ** 2
  ....:
```

请注意，为了给我们的函数创建文档字符串，我们只需在第一行放置一个字符串字面量。由于文档字符串通常是多行的，按照惯例，我们使用 Python 的三引号表示法来编写多行字符串。

现在我们将使用 `?` 来查找此文档字符串：

```
In [7]: square?
Signature: square(a)
Docstring: Return the square of a.
File:      <ipython-input-6>
Type:      function
```

通过文档字符串快速访问文档，是你应该养成始终为编写的代码添加此类内联文档习惯的原因之一。

#### 使用 ?? 访问源代码

由于 Python 语言非常易于阅读，通常可以通过阅读你感兴趣对象的源代码来获得更深层次的理解。IPython 和 Jupyter 提供了使用双问号 (`??`) 访问源代码的快捷方式：

```
In [8]: square??
Signature: square(a)
Source:
def square(a):
    """Return the square of a."""
    return a ** 2
File:      <ipython-input-6>
Type:      function
```

对于像这样的简单函数，双问号可以快速揭示其底层细节。

如果你经常使用这个，你会注意到有时 `??` 后缀不会显示任何源代码：这通常是因为所讨论的对象不是用 Python 实现的，而是用 C 或其他编译扩展语言实现的。如果是这种情况，`??` 后缀的输出与 `?` 后缀相同。你会发现许多 Python 的内置对象和类型都是如此，包括前面的 `len` 函数：

```
In [9]: len??
Signature: len(obj, /)
Docstring: Return the number of items in a container.
Type:      builtin_function_or_method
```

使用 `?` 和/或 `??` 是查找任何 Python 函数或模块功能的强大而快捷的方式。

#### 使用 Tab 补全探索模块

另一个有用的接口是使用 Tab 键进行自动补全和探索对象、模块和命名空间的内容。在接下来的示例中，我将使用 `<TAB>` 来表示何时应按下 Tab 键。

##### 对象内容的 Tab 补全

每个 Python 对象都有各种与之关联的属性和方法。就像前面提到的 `help` 函数一样，Python 有一个内置的 `dir` 函数可以返回这些内容的列表，但 Tab 补全界面在实践中更容易使用。要查看对象所有可用属性的列表，你可以输入对象的名称，后跟一个句点 (`.`) 字符和 Tab 键：

```
In [10]: L.<TAB>
            append() count    insert   reverse
            clear    extend   pop      sort
            copy     index    remove
```

要缩小列表范围，你可以输入名称的第一个或几个字符，Tab 键将找到匹配的属性和方法：

```
In [10]: L.c<TAB>
             clear() count()
             copy()

In [10]: L.co<TAB>
              copy()  count()
```

如果只有一个选项，按下 Tab 键将为你完成该行。例如，以下内容将立即被替换为 `L.count`：

```
In [10]: L.cou<TAB>
```

虽然 Python 没有严格强制区分公共/外部属性和私有/内部属性，但按照惯例，前导下划线用于表示后者。为了清晰起见，这些私有方法和特殊方法默认情况下会从列表中省略，但可以通过显式输入下划线来列出它们：

```
In [10]: L._<TAB>
           __add__             __delattr__     __eq__
           __class__           __delitem__     __format__()
           __class_getitem__() __dir__()       __ge__            >
           __contains__        __doc__         __getattribute__
```

为简洁起见，我只显示了输出的前几列。其中大部分是 Python 的特殊双下划线方法（通常昵称为“dunder”方法）。

##### 导入时的 Tab 补全

Tab 补全在从包导入对象时也很有用。这里我们将使用它来查找 `itertools` 包中所有以 `co` 开头的可能导入：

```
In [10]: from itertools import co<TAB>
         combinations()                  compress()
         combinations_with_replacement() count()
```

同样，你可以使用 Tab 补全来查看你的系统上有哪些可用的导入（这将根据你的 Python 会话可见的第三方脚本和模块而变化）：

```
In [10]: import <TAB>
            abc                 anyio
            activate_this       appdirs
            aifc                appnope        >
            antigravity         argon2

In [10]: import h<TAB>
            hashlib html
            heapq   http
            hmac
```

##### 超越 Tab 补全：通配符匹配

如果你知道要查找的对象或属性名称的前几个字符，Tab 补全很有用，但如果你想匹配名称中间或末尾的字符，它就没什么帮助了。对于这种用例，IPython 和 Jupyter 提供了一种使用 `*` 字符进行名称通配符匹配的方法。

例如，我们可以用它来列出命名空间中所有名称以 `Warning` 结尾的对象：

```
In [10]: *Warning?
BytesWarning                  RuntimeWarning
DeprecationWarning            SyntaxWarning
FutureWarning                 UnicodeWarning
ImportWarning                 UserWarning
PendingDeprecationWarning     Warning
ResourceWarning
```

请注意，`*` 字符匹配任何字符串，包括空字符串。



同样，假设我们正在寻找一个名称中包含`find`一词的字符串方法。我们可以这样搜索：

```
In [11]: str.*find*?
str.find
str.rfind
```

我发现这种灵活的通配符搜索在熟悉新包或重新了解一个熟悉的包时，对于查找特定命令非常有用。

### IPython Shell 中的键盘快捷键

如果你在电脑上花费任何时间，你可能已经在工作流程中发现了键盘快捷键的用处。最熟悉的可能是`Cmd-c`和`Cmd-v`（或`Ctrl-c`和`Ctrl-v`），用于在各种程序和系统中复制和粘贴。高级用户往往更进一步：像 Emacs、Vim 等流行的文本编辑器通过复杂的按键组合为用户提供了令人难以置信的操作范围。

IPython shell 没有做到这一步，但它确实提供了一些键盘快捷键，以便在输入命令时快速导航。虽然其中一些快捷键在基于浏览器的笔记本中也能工作，但本节主要介绍 IPython shell 中的快捷键。

一旦你习惯了这些快捷键，它们对于快速执行某些命令而无需将手从“主”键盘位置移开会非常有用。如果你是 Emacs 用户或有使用 Linux 风格 shell 的经验，以下内容会非常熟悉。我将把这些快捷键分为几类：*导航快捷键*、*文本输入快捷键*、*命令历史快捷键*和*其他快捷键*。

#### 导航快捷键

虽然使用左右箭头键在行中前后移动是显而易见的，但还有其他选项不需要将手从“主”键盘位置移开：

| 按键 | 操作 |
| --- | --- |
| `Ctrl-a` | 将光标移动到行首 |
| `Ctrl-e` | 将光标移动到行尾 |
| `Ctrl-b` 或左箭头键 | 将光标向后移动一个字符 |
| `Ctrl-f` 或右箭头键 | 将光标向前移动一个字符 |

### 文本输入快捷键

虽然每个人都熟悉使用退格键删除前一个字符，但够到该键通常需要一些轻微的手指动作，而且一次只能删除一个字符。在 IPython 中，有几个快捷键可以删除你正在输入的文本的某些部分；其中最直接有用的是删除整行文本的命令。如果你发现自己使用`Ctrl-b`和`Ctrl-d`的组合而不是伸手去按退格键来删除前一个字符，那么你就知道这些快捷键已经成为第二天性了！

| 按键 | 操作 |
| --- | --- |
| 退格键 | 删除行中的前一个字符 |
| `Ctrl-d` | 删除行中的下一个字符 |
| `Ctrl-k` | 剪切从光标到行尾的文本 |
| `Ctrl-u` | 剪切从行首到光标处的文本 |
| `Ctrl-y` | 粘贴（即粘贴）之前剪切的文本 |
| `Ctrl-t` | 转置（即交换）前两个字符 |

#### 命令历史快捷键

也许这里讨论的最有影响力的快捷键是 IPython 提供的用于导航命令历史的快捷键。这个命令历史超出了你当前的 IPython 会话：你的整个命令历史都存储在 IPython 配置目录中的 SQLite 数据库中。

访问以前命令的最直接方法是使用上下箭头键逐步浏览历史记录，但也有其他选项：

| 按键 | 操作 |
| --- | --- |
| `Ctrl-p`（或上箭头键） | 访问历史记录中的上一个命令 |
| `Ctrl-n`（或下箭头键） | 访问历史记录中的下一个命令 |
| `Ctrl-r` | 反向搜索命令历史记录 |

反向搜索选项可能特别有用。回想一下，我们之前定义了一个名为`square`的函数。让我们从一个新的 IPython shell 中反向搜索我们的 Python 历史记录，再次找到这个定义。当你在 IPython 终端中按下`Ctrl-r`时，你会看到以下提示：

```
In [1]:
(reverse-i-search)`':
```

如果你在此提示符下开始输入字符，IPython 将自动填充最近匹配这些字符的命令（如果有的话）：

```
In [1]:
(reverse-i-search)`sqa': square??
```

在任何时候，你都可以添加更多字符来细化搜索，或者再次按`Ctrl-r`以进一步搜索匹配查询的另一个命令。如果你之前跟着操作了，再按两次`Ctrl-r`会得到：

```
In [1]:
(reverse-i-search)`sqa': def square(a):
    """Return the square of a"""
    return a ** 2
```

一旦找到你要找的命令，按回车键，搜索就会结束。然后你可以使用检索到的命令并继续你的会话：

```
In [1]: def square(a):
    """Return the square of a"""
    return a ** 2

In [2]: square(2)
Out[2]: 4
```

请注意，你可以使用`Ctrl-p`/`Ctrl-n`或上下箭头键以类似的方式搜索你的历史记录，但只能匹配行首的字符。也就是说，如果你输入`def`然后按`Ctrl-p`，它会找到历史记录中以字符`def`开头的最近命令（如果有的话）。

#### 其他快捷键

最后，还有一些其他快捷键不属于上述任何类别，但了解它们仍然很有用：

| 按键 | 操作 |
| --- | --- |
| `Ctrl-l` | 清除终端屏幕 |
| `Ctrl-c` | 中断当前的 Python 命令 |
| `Ctrl-d` | 退出 IPython 会话 |

特别是`Ctrl-c`快捷键在你不慎启动一个非常耗时的任务时会很有用。

虽然这里讨论的一些快捷键起初可能看起来有点晦涩，但通过练习它们很快就会变得自动化。一旦你形成了肌肉记忆，我甚至怀疑你会希望它们在其他环境中也能使用。

### 第 2 章 增强的交互功能

IPython 和 Jupyter 的大部分功能来自于它们提供的额外交互工具。本章将介绍其中的一些工具，包括所谓的魔法命令、探索输入输出历史的工具以及与 shell 交互的工具。

#### IPython 魔法命令

上一章展示了 IPython 如何让你高效且交互式地使用和探索 Python。这里我们将开始讨论 IPython 在正常 Python 语法之上添加的一些增强功能。这些在 IPython 中被称为*魔法命令*，以`%`字符为前缀。这些魔法命令旨在简洁地解决标准数据分析中的各种常见问题。魔法命令有两种类型：*行魔法*，由单个`%`前缀表示，对单行输入进行操作；以及*单元格魔法*，由双`%%`前缀表示，对多行输入进行操作。我将在这里演示和讨论几个简短的例子，稍后再更集中地讨论几个有用的魔法命令。

##### 运行外部代码：%run

当你开始开发更广泛的代码时，你可能会发现自己在 IPython 中进行交互式探索，同时使用文本编辑器存储你想重用的代码。与其在新窗口中运行此代码，不如在你的 IPython 会话中运行它会更方便。这可以通过`%run`魔法命令来完成。

例如，假设你创建了一个名为*myscript.py*的文件，内容如下：

```
# file: myscript.py

def square(x):
    """square a number"""
    return x ** 2

for N in range(1, 4):
    print(f"{N} squared is {square(N)}")
```

你可以从你的 IPython 会话中这样执行它：

```
In [1]: %run myscript.py
1 squared is 1
2 squared is 4
3 squared is 9
```

还要注意，在你运行此脚本后，其中定义的任何函数都可在你的 IPython 会话中使用：

```
In [2]: square(5)
Out[2]: 25
```

有几个选项可以微调代码的运行方式；你可以通过在 IPython 解释器中输入`%run?`来查看文档。



##### 计时代码执行：`%timeit`

另一个有用的魔法函数示例是 `%timeit`，它会自动计算紧随其后的单行 Python 语句的执行时间。例如，我们可能想检查列表推导式的性能：

```
In [3]: %timeit L = [n ** 2 for n in range(1000)]
430 µs ± 3.21 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

`%timeit` 的好处在于，对于短命令，它会自动执行多次运行以获得更可靠的结果。对于多行语句，添加第二个 `%` 符号会将其转换为单元格魔法，可以处理多行输入。例如，以下是使用 `for` 循环的等效构造：

```
In [4]: %%timeit
   ...: L = []
   ...: for n in range(1000):
   ...:     L.append(n ** 2)
   ...:
484 µs ± 5.67 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

我们可以立即看到，在这种情况下，列表推导式比等效的 `for` 循环构造快约 10%。我们将在 "分析和计时代码" 中探讨 `%timeit` 以及其他计时和分析代码的方法。

##### 获取魔法函数的帮助：`?`、`%magic` 和 `%lsmagic`

与普通 Python 函数一样，IPython 魔法函数也有文档字符串，并且可以通过标准方式访问这些有用的文档。因此，例如，要阅读 `%timeit` 魔法函数的文档，只需输入以下内容：

```
In [5]: %timeit?
```

其他函数的文档可以类似地访问。要获取可用魔法函数的通用描述（包括一些示例），可以输入以下内容：

```
In [6]: %magic
```

要快速获取所有可用魔法函数的简单列表，请输入以下内容：

```
In [7]: %lsmagic
```

最后，我要提到，如果您愿意，定义自己的魔法函数是相当简单的。我不会在这里讨论，但如果您感兴趣，请参阅 "更多 IPython 资源" 中列出的参考资料。

#### 输入和输出历史

之前您看到 IPython shell 允许您使用向上和向下箭头键访问先前的命令，或者等效地使用 `Ctrl-p`/`Ctrl-n` 快捷键。此外，在 shell 和笔记本中，IPython 提供了几种获取先前命令输出以及命令本身字符串版本的方法。我们将在这里探讨这些内容。

##### IPython 的 `In` 和 `Out` 对象

到现在，我想您已经熟悉了 IPython 使用的 `In [1]:`/`Out[1]:` 风格的提示符。但事实证明，这些不仅仅是漂亮的装饰：它们提供了如何在当前会话中访问先前输入和输出的线索。假设我们启动一个如下所示的会话：

```
In [1]: import math

In [2]: math.sin(2)
Out[2]: 0.9092974268256817

In [3]: math.cos(2)
Out[3]: -0.4161468365471424
```

我们导入了内置的 `math` 包，然后计算了数字 2 的正弦和余弦。这些输入和输出在 shell 中以 `In`/`Out` 标签显示，但不仅如此——IPython 实际上创建了一些名为 `In` 和 `Out` 的 Python 变量，这些变量会自动更新以反映此历史记录：

```
In [4]: In
Out[4]: ['', 'import math', 'math.sin(2)', 'math.cos(2)', 'In']

In [5]: Out
Out[5]:
{2: 0.9092974268256817,
 3: -0.4161468365471424,
 4: ['', 'import math', 'math.sin(2)', 'math.cos(2)', 'In', 'Out']}
```

`In` 对象是一个列表，它按顺序跟踪命令（列表中的第一个项目是占位符，以便 `In [1]` 可以引用第一个命令）：

```
In [6]: print(In[1])
import math
```

`Out` 对象不是列表，而是一个将输入编号映射到其输出（如果有）的字典：

```
In [7]: print(Out[2])
.9092974268256817
```

请注意，并非所有操作都有输出：例如，`import` 语句和 `print` 语句不会影响输出。后者可能令人惊讶，但如果您考虑到 `print` 是一个返回 `None` 的函数，这就说得通了；为简洁起见，任何返回 `None` 的命令都不会添加到 `Out` 中。

当您想与过去的结果交互时，这会很有用。例如，让我们使用先前计算的结果检查 `sin(2) ** 2` 和 `cos(2) ** 2` 的和：

```
In [8]: Out[2] ** 2 + Out[3] ** 2
Out[8]: 1.0
```

结果是 `1.0`，正如我们从著名的三角恒等式中所预期的那样。在这种情况下，使用这些先前的结果可能不是必需的，但如果您执行了一个非常昂贵的计算并且忘记将结果分配给变量，它会变得非常方便。

##### 下划线快捷方式和先前输出

标准 Python shell 只包含一个访问先前输出的简单快捷方式：变量 `_`（即单个下划线）会用先前的输出保持更新。这在 IPython 中也适用：

```
In [9]: print(_)
.0
```

但 IPython 更进一步——您可以使用双下划线访问倒数第二个输出，使用三下划线访问倒数第三个输出（跳过任何没有输出的命令）：

```
In [10]: print(__)
-0.4161468365471424

In [11]: print(___)
.9092974268256817
```

IPython 到此为止：超过三个下划线开始变得有点难以计数，此时按行号引用输出更容易。

不过，我应该提到另一个快捷方式——`Out[X]` 的简写是 `_X`（即单个下划线后跟行号）：

```
In [12]: Out[2]
Out[12]: 0.9092974268256817

In [13]: _2
Out[13]: 0.9092974268256817
```

##### 抑制输出

有时您可能希望抑制语句的输出（这可能最常见于我们将在 第 IV 部分 中探讨的绘图命令）。或者您正在执行的命令产生了一个您不希望存储在输出历史记录中的结果，也许是为了在其他引用被移除时可以将其释放。抑制命令输出的最简单方法是在行尾添加分号：

```
In [14]: math.sin(2) + math.cos(2);
```

结果被静默计算，输出既不显示在屏幕上，也不存储在 `Out` 字典中：

```
In [15]: 14 in Out
Out[15]: False
```

##### 相关魔法命令

要一次访问一批先前的输入，`%history` 魔法命令非常有用。以下是打印前四个输入的方法：

```
In [16]: %history -n 1-3
   1: import math
   2: math.sin(2)
   3: math.cos(2)
```

像往常一样，您可以输入 `%history?` 获取更多信息和可用选项的描述（有关 `?` 功能的详细信息，请参阅 第 1 章）。其他有用的魔法命令包括 `%rerun`（它将重新执行部分命令历史记录）和 `%save`（它将部分命令历史记录保存到文件）。

#### IPython 和 Shell 命令

在使用标准 Python 解释器进行交互式工作时，一个令人沮丧的地方是需要在多个窗口之间切换以访问 Python 工具和系统命令行工具。IPython 弥合了这一差距，并为您提供了一种直接从 IPython 终端内执行 shell 命令的语法。魔法发生在感叹号处：在行中 `!` 之后出现的任何内容都不会由 Python 内核执行，而是由系统命令行执行。

以下讨论假设您使用的是类 Unix 系统，例如 Linux 或 macOS。以下一些示例在 Windows 上会失败，因为 Windows 默认使用不同类型的 shell，但如果您使用 [*Windows Subsystem for Linux*](https://oreil.ly/H5MEE)，此处的示例应该可以正确运行。如果您不熟悉 shell 命令，我建议您查看由始终出色的 Software Carpentry Foundation 整理的 [Unix shell 教程](https://oreil.ly/RrD2Y)。

##### Shell 简介



全面介绍使用 shell/终端/命令行的内容远超本章范围，但为了初学者，我将在此提供一个简要介绍。Shell 是一种与计算机进行文本交互的方式。自 20 世纪 80 年代中期微软和苹果推出其如今无处不在的图形操作系统的早期版本以来，大多数计算机用户都通过熟悉的菜单选择和拖放操作与操作系统进行交互。但操作系统在这些图形用户界面出现之前就已存在，主要通过一系列文本输入进行控制：在提示符处，用户输入命令，计算机执行用户指示的操作。这些早期的提示符系统是当今大多数数据科学家仍在使用的 shell 和终端的前身。

不熟悉 shell 的人可能会问，既然许多相同的结果可以通过简单地点击图标和菜单来实现，为什么还要费心使用它呢？shell 用户可能会用另一个问题来回答：当你可以通过输入更轻松地完成任务时，为什么要费力去寻找图标和菜单项呢？虽然这听起来像是典型的技术偏好僵局，但当超越基本任务时，很快就会清楚 shell 提供了对高级任务的更多控制——尽管不可否认，学习曲线可能令人望而生畏。

举个例子，这是一个 Linux/macOS shell 会话的示例，用户在系统中探索、创建和修改目录和文件（`osx:~ $` 是提示符，`$` 之后的所有内容都是输入的命令；以 `#` 开头的文本仅作为描述，而非实际输入的内容）：

```
 osx:~ $ echo "hello world"            # echo 类似于 Python 的 print 函数
hello world

osx:~ $ pwd                            # pwd = 打印当前工作目录
/home/jake                             # 这是我们当前所在的“路径”

osx:~ $ ls                             # ls = 列出当前工作目录内容
notebooks  projects

osx:~ $ cd projects/                   # cd = 切换目录

osx:projects $ pwd
/home/jake/projects

osx:projects $ ls
datasci_book   mpld3   myproject.txt

osx:projects $ mkdir myproject          # mkdir = 创建新目录

osx:projects $ cd myproject/

osx:myproject $ mv ../myproject.txt ./  # mv = 移动文件。这里我们将文件
                                        # myproject.txt 从上一级目录 (../)
                                        # 移动到当前目录 (./)。
osx:myproject $ ls
myproject.txt
```

请注意，所有这些只是通过输入命令而非点击图标和菜单来执行熟悉操作（导航目录结构、创建目录、移动文件等）的一种紧凑方式。只需几个命令（`pwd`、`ls`、`cd`、`mkdir` 和 `cp`），你就可以完成许多最常见的文件操作，但只有当你超越这些基础时，shell 方法才真正变得强大。

##### IPython 中的 Shell 命令

任何标准 shell 命令都可以直接在 IPython 中使用，只需在前面加上 `!` 字符。例如，`ls`、`pwd` 和 `echo` 命令可以如下运行：

```
In [1]: !ls
myproject.txt

In [2]: !pwd
/home/jake/projects/myproject

In [3]: !echo "printing from the shell"
printing from the shell
```

##### 与 Shell 传递值

Shell 命令不仅可以从 IPython 中调用，还可以与 IPython 命名空间进行交互。例如，你可以使用赋值运算符 `=` 将任何 shell 命令的输出保存到 Python 列表中：

```
In [4]: contents = !ls

In [5]: print(contents)
['myproject.txt']

In [6]: directory = !pwd

In [7]: print(directory)
['/Users/jakevdp/notebooks/tmp/myproject']
```

这些结果不是作为列表返回的，而是作为 IPython 中定义的一种特殊 shell 返回类型：

```
In [8]: type(directory)
IPython.utils.text.SList
```

它看起来和行为都很像 Python 列表，但具有额外的功能，例如 `grep` 和 `fields` 方法，以及 `s`、`n` 和 `p` 属性，允许你以方便的方式搜索、过滤和显示结果。有关这些的更多信息，你可以使用 IPython 的内置帮助功能。

另一个方向的通信——将 Python 变量传递给 shell——可以使用 `{varname}` 语法实现：

```
In [9]: message = "hello from Python"

In [10]: !echo {message}
hello from Python
```

花括号中包含变量名，该变量名在 shell 命令中被替换为变量的内容。

##### 与 Shell 相关的魔术命令

如果你尝试使用 IPython 的 shell 命令一段时间，你可能会注意到无法使用 `!cd` 来导航文件系统：

```
In [11]: !pwd
/home/jake/projects/myproject

In [12]: !cd ..

In [13]: !pwd
/home/jake/projects/myproject
```

原因是 notebook 中的 shell 命令是在一个临时子 shell 中执行的，该子 shell 不会在命令之间保持状态。如果你想以更持久的方式更改工作目录，可以使用 `%cd` 魔术命令：

```
In [14]: %cd ..
/home/jake/projects
```

事实上，默认情况下，你甚至可以不使用 `%` 符号：

```
In [15]: cd myproject
/home/jake/projects/myproject
```

这被称为 *automagic* 函数，无需显式 `%` 即可执行此类命令的能力可以通过 `%automagic` 魔术函数进行切换。

除了 `%cd`，其他可用的类似 shell 的魔术函数包括 `%cat`、`%cp`、`%env`、`%ls`、`%man`、`%mkdir`、`%more`、`%mv`、`%pwd`、`%rm` 和 `%rmdir`，如果 `automagic` 开启，其中任何一个都可以不使用 `%` 符号。这使得你几乎可以将 IPython 提示符视为普通 shell：

```
In [16]: mkdir tmp

In [17]: ls
myproject.txt  tmp/

In [18]: cp myproject.txt tmp/

In [19]: ls tmp
myproject.txt

In [20]: rm -r tmp
```

从与 Python 会话相同的终端窗口中访问 shell，让你在工作流中更自然地结合 Python 和 shell，减少上下文切换。

### 第 3 章 调试与性能分析

除了上一章讨论的增强型交互工具外，Jupyter 还提供了多种方式来探索和理解你正在运行的代码，例如追踪逻辑中的错误或意外的缓慢执行。本章将讨论其中一些工具。

#### 错误与调试

代码开发和数据分析总是需要一些试错，而 IPython 包含简化此过程的工具。本节将简要介绍一些控制 Python 异常报告的选项，然后探讨调试代码错误的工具。

##### 控制异常：%xmode

大多数时候，当 Python 脚本失败时，它会引发异常。当解释器遇到这些异常之一时，可以在 *traceback* 中找到有关错误原因的信息，可以从 Python 内部访问。通过 `%xmode` 魔术函数，IPython 允许你控制引发异常时打印的信息量。考虑以下代码：

```
In [1]: def func1(a, b):
            return a / b

        def func2(x):
            a = x
            b = x - 1
            return func1(a, b)

In [2]: func2(1)
ZeroDivisionError                         Traceback (most recent call last)
<ipython-input-2-b2e110f6fc8f> in <module>()
----> 1 func2(1)

<ipython-input-1-d849e34d61fb> in func2(x)
      5     a = x
      6     b = x - 1
----> 7     return func1(a, b)

<ipython-input-1-d849e34d61fb> in func1(a, b)
      1 def func1(a, b):
----> 2     return a / b
      3
      4 def func2(x):
      5     a = x

ZeroDivisionError: division by zero
```




调用`func2`会导致错误，阅读打印的跟踪信息可以让我们确切地看到发生了什么。在默认模式下，此跟踪信息包含几行，显示了导致错误的每个步骤的上下文。使用`%xmode`魔术函数（*exception mode*的缩写），我们可以更改打印的信息。

`%xmode`接受一个参数，即模式，有三种可能性：`Plain`、`Context`和`Verbose`。默认是`Context`，它给出的输出就像刚才展示的那样。`Plain`更紧凑，提供的信息更少：

```
In [3]: %xmode Plain
Out[3]: Exception reporting mode: Plain

In [4]: func2(1)
Traceback (most recent call last):

  File "<ipython-input-4-b2e110f6fc8f>", line 1, in <module>
    func2(1)

  File "<ipython-input-1-d849e34d61fb>", line 7, in func2
    return func1(a, b)

  File "<ipython-input-1-d849e34d61fb>", line 2, in func1
    return a / b

ZeroDivisionError: division by zero
```

`Verbose`模式添加了一些额外信息，包括被调用的任何函数的参数：

```
In [5]: %xmode Verbose
Out[5]: Exception reporting mode: Verbose

In [6]: func2(1)
ZeroDivisionError                         Traceback (most recent call last)
<ipython-input-6-b2e110f6fc8f> in <module>()
----> 1 func2(1)
        global func2 = <function func2 at 0x103729320>

<ipython-input-1-d849e34d61fb> in func2(x=1)
      5     a = x
      6     b = x - 1
----> 7     return func1(a, b)
        global func1 = <function func1 at 0x1037294d0>
        a = 1
        b = 0

<ipython-input-1-d849e34d61fb> in func1(a=1, b=0)
      1 def func1(a, b):
----> 2     return a / b
        a = 1
        b = 0
      3
      4 def func2(x):
      5     a = x

ZeroDivisionError: division by zero
```

这些额外信息可以帮助你缩小异常被引发的原因范围。那么为什么不一直使用`Verbose`模式呢？随着代码变得复杂，这种跟踪信息可能会变得极其冗长。根据上下文，有时`Plain`或`Context`模式的简洁性更容易处理。

##### 调试：当阅读跟踪信息不够时

Python 的标准交互式调试工具是`pdb`，Python 调试器。这个调试器允许用户逐行浏览代码，以查看可能导致更困难错误的原因。IPython 增强版是`ipdb`，IPython 调试器。

启动和使用这两个调试器的方法有很多；我们不会在这里全面介绍。请参考这两个工具的在线文档以了解更多信息。

在 IPython 中，调试最方便的接口可能是`%debug`魔术命令。如果你在遇到异常后调用它，它将自动在异常点打开一个交互式调试提示符。`ipdb`提示符允许你探索当前的堆栈状态、探索可用的变量，甚至运行 Python 命令！

让我们看看最近的异常，然后做一些基本任务。我们将打印`a`和`b`的值，然后输入`quit`退出调试会话：

```
In [7]: %debug <ipython-input-1-d849e34d61fb>(2)func1()
      1 def func1(a, b):
----> 2     return a / b
      3

ipdb> print(a)
1
ipdb> print(b)
0
ipdb> quit
```

交互式调试器允许的远不止这些——我们甚至可以向上和向下浏览堆栈并探索那里的变量值：

```
In [8]: %debug <ipython-input-1-d849e34d61fb>(2)func1()
      1 def func1(a, b):
----> 2     return a / b
      3

ipdb> up <ipython-input-1-d849e34d61fb>(7)func2()
      5     a = x
      6     b = x - 1
----> 7     return func1(a, b)

ipdb> print(x)
1
ipdb> up <ipython-input-6-b2e110f6fc8f>(1)<module>()
----> 1 func2(1)

ipdb> down <ipython-input-1-d849e34d61fb>(7)func2()
      5     a = x
      6     b = x - 1
----> 7     return func1(a, b)

ipdb> quit
```

这使我们能够快速找出不仅是什么导致了错误，还有哪些函数调用导致了错误。

如果你希望调试器在每次引发异常时自动启动，可以使用`%pdb`魔术函数来打开此自动行为：

```
In [9]: %xmode Plain
        %pdb on
        func2(1)
Exception reporting mode: Plain
Automatic pdb calling has been turned ON
ZeroDivisionError: division by zero <ipython-input-1-d849e34d61fb>(2)func1()
      1 def func1(a, b):
----> 2     return a / b
      3

ipdb> print(b)
0
ipdb> quit
```

最后，如果你有一个脚本想从头开始在交互模式下运行，可以使用命令`%run -d`运行它，并使用`next`命令逐行交互式地浏览代码。

交互式调试的可用命令比我这里展示的要多得多。表 3-1 包含一些更常见和有用的命令的描述。

表 3-1\. 调试命令部分列表

| 命令 | 描述 |

| --- | --- |

| `l(ist)` | 显示文件中的当前位置 |

| `h(elp)` | 显示命令列表，或查找特定命令的帮助 |

| `q(uit)` | 退出调试器和程序 |

| `c(ontinue)` | 退出调试器，继续执行程序 |

| `n(ext)` | 转到程序的下一步 |

| `<enter>` | 重复上一个命令 |

| `p(rint)` | 打印变量 |

| `s(tep)` | 步入子程序 |

| `r(eturn)` | 从子程序返回 |

更多信息，请在调试器中使用`help`命令，或查看`ipdb`的[在线文档](https://oreil.ly/TVSAT)。

#### 性能分析和计时代码

在开发代码和创建数据处理管道的过程中，你经常可以在各种实现之间做出权衡。在开发算法的早期，担心这些事情可能是适得其反的。正如 Donald Knuth 的名言：“我们应该忘记小的效率，大约 97%的时间：过早优化是万恶之源。”

但一旦你的代码可以工作，深入了解其效率会很有用。有时检查给定命令或一组命令的执行时间很有用；其他时候，检查多行过程并确定复杂操作系列中的瓶颈所在很有用。IPython 提供了广泛的计时和性能分析功能。这里我们将讨论以下 IPython 魔术命令：

`%time`

计时单个语句的执行

`%timeit`

为了更准确，计时单个语句的重复执行

`%prun`

使用性能分析器运行代码

`%lprun`

使用逐行性能分析器运行代码

`%memit`

测量单个语句的内存使用

`%mprun`

使用逐行内存分析器运行代码

最后四个命令没有与 IPython 捆绑；要使用它们，你需要获取`line_profiler`和`memory_profiler`扩展，我们将在以下部分讨论。

##### 计时代码片段：%timeit 和 %time

我们在“IPython Magic Commands”中介绍魔术函数时看到了`%timeit`行魔术和`%%timeit`单元格魔术；这些可用于计时代码片段的重复执行：

```
In [1]: %timeit sum(range(100))
1.53 µs ± 47.8 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
```

请注意，由于此操作非常快，`%timeit`会自动进行大量重复。对于较慢的命令，`%timeit`会自动调整并执行较少的重复：

```
In [2]: %%timeit
        total = 0
        for i in range(1000):
            for j in range(1000):
                total += i * (-1) ** j
536 ms ± 15.9 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```




有时重复执行一个操作并非最佳选择。例如，如果我们有一个需要排序的列表，重复操作可能会产生误导；对已排序的列表进行排序比对未排序的列表快得多，因此重复操作会扭曲结果：

```
In [3]: import random
        L = [random.random() for i in range(100000)]
        %timeit L.sort()
Out[3]: 1.71 ms ± 334 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

为此，`%time` 魔术函数可能是更好的选择。对于运行时间较长的命令，当短暂的、与系统相关的延迟不太可能影响结果时，它也是一个不错的选择。让我们对未排序和已排序的列表进行排序计时：

```
In [4]: import random
        L = [random.random() for i in range(100000)]
        print("sorting an unsorted list:")
        %time L.sort()
Out[4]: sorting an unsorted list:
        CPU times: user 31.3 ms, sys: 686 µs, total: 32 ms
        Wall time: 33.3 ms
```

```
In [5]: print("sorting an already sorted list:")
        %time L.sort()
Out[5]: sorting an already sorted list:
        CPU times: user 5.19 ms, sys: 268 µs, total: 5.46 ms
        Wall time: 14.1 ms
```

注意已排序列表的排序速度快了多少，但也要注意，即使对于已排序的列表，`%time` 的计时也比 `%timeit` 长得多！这是因为 `%timeit` 在底层进行了一些巧妙的处理，以防止系统调用干扰计时。例如，它阻止了未使用的 Python 对象（称为*垃圾回收*）的清理，否则这些对象可能会影响计时。因此，`%timeit` 的结果通常明显快于 `%time` 的结果。

对于 `%time`，与 `%timeit` 一样，使用 `%%` 单元格魔术语法可以对多行脚本进行计时：

```
In [6]: %%time
        total = 0
        for i in range(1000):
            for j in range(1000):
                total += i * (-1) ** j
CPU times: user 655 ms, sys: 5.68 ms, total: 661 ms
Wall time: 710 ms
```

有关 `%time` 和 `%timeit` 以及其可用选项的更多信息，请使用 IPython 帮助功能（例如，在 IPython 提示符下输入 `%time?`）。

##### 分析完整脚本：`%prun`

一个程序由许多单个语句组成，有时在上下文中对这些语句进行计时比单独计时更重要。Python 包含一个内置的代码分析器（你可以在 Python 文档中阅读相关内容），但 IPython 提供了一种更方便的方式来使用此分析器，即魔术函数 `%prun`。

举个例子，我们将定义一个进行一些计算的简单函数：

```
In [7]: def sum_of_lists(N):
            total = 0
            for i in range(5):
                L = [j ^ (j >> i) for j in range(N)]
                total += sum(L)
            return total
```

现在我们可以使用函数调用调用 `%prun` 来查看分析结果：

```
In [8]: %prun sum_of_lists(1000000)
14 function calls in 0.932 seconds
Ordered by: internal time
ncalls  tottime  percall  cumtime  percall filename:lineno(function)
     5    0.808    0.162    0.808  0.162 <ipython-input-7-f105717832a2>:4(<listcomp>)
     5    0.066    0.013    0.066  0.013 {built-in method builtins.sum}
     1    0.044    0.044    0.918  0.918 <ipython-input-7-f105717832a2>:1
     > (sum_of_lists)
     1    0.014    0.014    0.932  0.932 <string>:1(<module>)
     1    0.000    0.000    0.932  0.932 {built-in method builtins.exec}
     1    0.000    0.000    0.000  0.000 {method 'disable' of '_lsprof.Profiler'
     > objects}
```

结果是一个表格，按每个函数调用的总时间顺序指示执行花费时间最多的地方。在这种情况下，大部分执行时间花在 `sum_of_lists` 内部的列表推导式中。由此，我们可以开始思考可以进行哪些更改来提高算法的性能。

有关 `%prun` 以及其可用选项的更多信息，请使用 IPython 帮助功能（即，在 IPython 提示符下输入 `%prun?`）。

##### 使用 `%lprun` 进行逐行分析

`%prun` 的逐函数分析很有用，但有时拥有逐行分析报告会更方便。这并非 Python 或 IPython 内置的功能，但有一个可安装的 `line_profiler` 包可以实现此功能。首先使用 Python 的打包工具 `pip` 安装 `line_profiler` 包：

```
 $ pip install line_profiler
```

接下来，你可以使用 IPython 加载 `line_profiler` IPython 扩展，该扩展作为此包的一部分提供：

```
In [9]: %load_ext line_profiler
```

现在 `%lprun` 命令将对任何函数进行逐行分析。在这种情况下，我们需要明确告诉它我们感兴趣的分析函数：

```
In [10]: %lprun -f sum_of_lists sum_of_lists(5000)
Timer unit: 1e-06 s

Total time: 0.014803 s
File: <ipython-input-7-f105717832a2>
Function: sum_of_lists at line 1

Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
      1                                           def sum_of_lists(N):
      2         1          6.0      6.0      0.0      total = 0
      3         6         13.0      2.2      0.1      for i in range(5):
      4         5      14242.0   2848.4     96.2          L = [j ^ (j >> i) for j
      5         5        541.0    108.2      3.7          total += sum(L)
      6         1          1.0      1.0      0.0      return total
```

顶部的信息为我们提供了阅读结果的关键：时间以微秒为单位报告，我们可以看到程序花费时间最多的地方。此时，我们可以利用这些信息修改脚本的各个方面，使其在我们的预期用例中表现更好。

有关 `%lprun` 以及其可用选项的更多信息，请使用 IPython 帮助功能（即，在 IPython 提示符下输入 `%lprun?`）。

##### 分析内存使用：`%memit` 和 `%mprun`

分析的另一个方面是操作使用的内存量。这可以通过另一个 IPython 扩展 `memory_profiler` 来评估。与 `line_profiler` 一样，我们首先使用 `pip` 安装该扩展：

```
 $ pip install memory_profiler
```

然后我们可以使用 IPython 加载它：

```
In [11]: %load_ext memory_profiler
```

内存分析器扩展包含两个有用的魔术函数：`%memit`（提供与 `%timeit` 等效的内存测量）和 `%mprun`（提供与 `%lprun` 等效的内存测量）。`%memit` 魔术函数可以相当简单地使用：

```
In [12]: %memit sum_of_lists(1000000)
peak memory: 141.70 MiB, increment: 75.65 MiB
```

我们看到这个函数使用了大约 140 MB 的内存。

要获取内存使用的逐行描述，我们可以使用 `%mprun` 魔术函数。不幸的是，这仅适用于在单独模块中定义的函数，而不是笔记本本身，因此我们将首先使用 `%%file` 单元格魔术创建一个名为 `mprun_demo.py` 的简单模块，其中包含我们的 `sum_of_lists` 函数，并添加一项使我们的内存分析结果更清晰的内容：

```
In [13]: %%file mprun_demo.py
         def sum_of_lists(N):
             total = 0
             for i in range(5):
                 L = [j ^ (j >> i) for j in range(N)]
                 total += sum(L)
                 del L # remove reference to L
             return total
Overwriting mprun_demo.py
```

我们现在可以导入这个函数的新版本并运行内存行分析器：



```
In [14]: from mprun_demo import sum_of_lists
         %mprun -f sum_of_lists sum_of_lists(1000000)

Filename: /Users/jakevdp/github/jakevdp/PythonDataScienceHandbook/notebooks_v2/
> m prun_demo.py

Line #    Mem usage    Increment  Occurrences   Line Contents
============================================================
     1     66.7 MiB     66.7 MiB           1   def sum_of_lists(N):
     2     66.7 MiB      0.0 MiB           1       total = 0
     3     75.1 MiB      8.4 MiB           6       for i in range(5):
     4    105.9 MiB     30.8 MiB     5000015           L = [j ^ (j >> i) for j
     5    109.8 MiB      3.8 MiB           5           total += sum(L)
     6     75.1 MiB    -34.6 MiB           5           del L # remove reference to L
     7     66.9 MiB     -8.2 MiB           1       return total
```

这里，`Increment` 列告诉我们每一行对总内存预算的影响有多大：观察一下，当我们创建和删除列表 `L` 时，内存使用量增加了大约 30 MB。这是在 Python 解释器本身背景内存使用量之上的额外开销。

有关 `%memit` 和 `%mprun` 的更多信息，以及它们可用的选项，请使用 IPython 的帮助功能（例如，在 IPython 提示符下输入 `%memit?`）。

#### 更多 IPython 资源

在本系列章节中，我们仅仅触及了使用 IPython 来支持数据科学任务的皮毛。无论是在印刷品还是网络上，都有更多信息可用，这里我将列出一些你可能觉得有用的其他资源。

##### 网络资源

[IPython 网站](http://ipython.org)

IPython 网站提供了指向文档、示例、教程和其他各种资源的链接。

[nbviewer 网站](http://nbviewer.jupyter.org)

该网站展示了互联网上任何 Jupyter notebook 的静态渲染。首页展示了一些示例 notebook，你可以浏览它们，看看其他人是如何使用 IPython 的！

[精选的 Jupyter notebook 集合](https://github.com/jupyter/jupyter/wiki)

这个由 nbviewer 支持的、不断增长的 notebook 列表，展示了你可以使用 IPython 进行的数值分析的深度和广度。它包含了从简短的示例和教程到完整的课程和以 notebook 格式编写的书籍！

视频教程

在互联网上搜索，你会发现许多关于 IPython 的视频教程。我特别推荐寻找 Fernando Perez 和 Brian Granger 在 PyCon、SciPy 和 PyData 会议上的教程，他们是 IPython 和 Jupyter 的主要创建者和维护者。

##### 书籍

[*Python for Data Analysis* (O’Reilly)](https://oreil.ly/ik2g7)

Wes McKinney 的书包含一章，涵盖了作为数据科学家使用 IPython 的内容。尽管很多材料与我们这里讨论的内容重叠，但另一个视角总是有帮助的。

*Learning IPython for Interactive Computing and Data Visualization* (Packt)

Cyrille Rossant 的这本简短的书很好地介绍了如何使用 IPython 进行数据分析。

*IPython Interactive Computing and Visualization Cookbook* (Packt)

同样由 Cyrille Rossant 所著，这本书更长、更深入地探讨了将 IPython 用于数据科学。尽管书名如此，它不仅仅关于 IPython；它还深入探讨了广泛的数据科学主题。

最后，提醒一下，你可以自己找到帮助：IPython 基于 `?` 的帮助功能（在第 1 章中讨论）如果你能很好地并经常使用它，会非常有用。当你浏览这里和其他地方的示例时，可以用它来熟悉 IPython 提供的所有工具。

## 第二部分：NumPy 入门

本书的这一部分，连同第三部分，概述了在 Python 中有效加载、存储和操作内存中数据的技术。这个主题非常广泛：数据集可以来自广泛的来源和各种格式，包括文档集合、图像集合、声音片段集合、数值测量集合，或者几乎任何其他东西。尽管存在这种明显的异质性，许多数据集本质上都可以表示为数字数组。

例如，图像——特别是数字图像——可以被视为简单的二维数字数组，代表整个区域的像素亮度。声音片段可以被视为强度随时间变化的一维数组。文本可以通过各种方式转换为数值表示，例如表示某些单词或单词对频率的二进制数字。无论数据是什么，使其可分析的第一步都是将其转换为数字数组。（我们将在第 40 章中讨论这个过程的一些具体例子。）

因此，高效地存储和操作数值数组对于数据科学过程至关重要。我们现在将看看 Python 用于处理此类数值数组的专用工具：NumPy 包和 Pandas 包（在第三部分中讨论）。

本书的这一部分将详细介绍 NumPy。NumPy（*Numerical Python* 的缩写）提供了一个高效的接口来存储和操作密集数据缓冲区。在某些方面，NumPy 数组类似于 Python 内置的 `list` 类型，但 NumPy 数组随着数组尺寸的增大，提供了更高效的存储和数据操作。NumPy 数组构成了 Python 中几乎所有数据科学工具生态系统的核心，因此，花时间学习如何有效地使用 NumPy，无论你对数据科学的哪个方面感兴趣，都是有价值的。

如果你遵循了前言中的建议并安装了 Anaconda 堆栈，那么你已经安装了 NumPy 并准备就绪。如果你更喜欢自己动手，可以访问 [NumPy.org](http://www.numpy.org) 并按照那里找到的安装说明进行操作。一旦完成，你可以导入 NumPy 并检查版本：

```
In [1]: import numpy
        numpy.__version__
Out[1]: '1.21.2'
```

对于这里讨论的包的部分，我建议使用 NumPy 1.8 或更高版本。按照惯例，你会发现 SciPy/PyData 世界中的大多数人会使用 `np` 作为别名来导入 NumPy：

```
In [2]: import numpy as np
```

在本章以及本书的其余部分中，你会发现这就是我们导入和使用 NumPy 的方式。

### 第 4 章：理解 Python 中的数据类型

有效的数据驱动科学和计算需要理解数据是如何存储和操作的。本章概述并对比了 Python 语言本身如何处理数据数组，以及 NumPy 如何改进这一点。理解这种差异是理解本书其余大部分内容的基础。

Python 用户通常被其易用性所吸引，其中之一就是动态类型。像 C 或 Java 这样的静态类型语言要求每个变量都必须显式声明，而像 Python 这样的动态类型语言则跳过了这个规范。例如，在 C 中，你可能会这样指定一个特定的操作：

```
/* C code */
int result = 0;
for(int i=0; i<100; i++){
    result += i;
}
```

而在 Python 中，等效的操作可以这样写：

```
# Python code
result = 0
for i in range(100):
    result += i
```

注意一个主要区别：在 C 中，每个变量的数据类型是显式声明的，而在 Python 中，类型是动态推断的。这意味着，例如，我们可以将任何类型的数据赋给任何变量：

```
# Python code
x = 4
x = "four"
```



这里我们将 `x` 的内容从整数切换为字符串。同样的操作在 C 语言中（取决于编译器设置）会导致编译错误或其他意外后果：

```c
/* C code */
int x = 4;
x = "four";  // FAILS
```

这种灵活性是使 Python 和其他动态类型语言便捷易用的一个要素。理解*如何*实现这一点，是学习如何高效、有效地使用 Python 分析数据的重要一环。但这种类型灵活性也指向一个事实：Python 变量不仅仅是它们的值；它们还包含关于值*类型*的额外信息。我们将在后续章节中进一步探讨这一点。

#### Python 整数不仅仅是整数

标准的 Python 实现是用 C 语言编写的。这意味着每个 Python 对象都只是一个巧妙伪装的 C 结构体，它不仅包含其值，还包含其他信息。例如，当我们在 Python 中定义一个整数，如 `x = 10000` 时，`x` 不仅仅是一个“原始”整数。它实际上是一个指向复合 C 结构体的指针，该结构体包含多个值。查阅 Python 3.10 的源代码，我们发现整数（long）类型的定义实际上看起来像这样（在展开 C 宏之后）：

```c
struct _longobject {
    long ob_refcnt;
    PyTypeObject *ob_type;
    size_t ob_size;
    long ob_digit[1];
};
```

Python 3.10 中的一个整数实际上包含四个部分：

*   `ob_refcnt`，一个引用计数，帮助 Python 静默地处理内存分配和释放

*   `ob_type`，编码变量的类型

*   `ob_size`，指定后续数据成员的大小

*   `ob_digit`，包含我们期望 Python 变量表示的实际整数值

这意味着，与 C 等编译型语言相比，在 Python 中存储整数会涉及一些开销，如 图 4-1 所示。

![pdsh2 0401](img/pdsh2_0401.png)

###### 图 4-1. C 和 Python 整数之间的区别

这里，`PyObject_HEAD` 是结构体中包含引用计数、类型代码和前面提到的其他部分的部分。

注意这里的区别：C 整数本质上是内存中一个位置的标签，其字节编码一个整数值。Python 整数是一个指向内存位置的指针，该位置包含所有 Python 对象信息，包括包含整数值的字节。Python 整数结构中的这种额外信息使得 Python 可以如此自由和动态地编码。然而，Python 类型中的所有这些额外信息都是有代价的，这在组合了许多此类对象的结构中变得尤为明显。

#### Python 列表不仅仅是列表

现在让我们考虑一下，当我们使用一个包含多个 Python 对象的 Python 数据结构时会发生什么。Python 中标准的可变多元素容器是列表。我们可以如下创建一个整数列表：

```python
In [1]: L = list(range(10))
        L
Out[1]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

```python
In [2]: type(L[0])
Out[2]: int
```

或者，类似地，一个字符串列表：

```python
In [3]: L2 = [str(c) for c in L]
        L2
Out[3]: ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
```

```python
In [4]: type(L2[0])
Out[4]: str
```

由于 Python 的动态类型，我们甚至可以创建异构列表：

```python
In [5]: L3 = [True, "2", 3.0, 4]
        [type(item) for item in L3]
Out[5]: [bool, str, float, int]
```

但这种灵活性是有代价的：为了允许这些灵活的类型，列表中的每个元素都必须包含自己的类型、引用计数和其他信息。也就是说，每个元素都是一个完整的 Python 对象。在所有变量都是相同类型的特殊情况下，这些信息中的大部分是冗余的，因此将数据存储在固定类型的数组中会高效得多。动态类型列表和固定类型（NumPy 风格）数组之间的区别如 图 4-2 所示。

![pdsh2 0402](img/pdsh2_0402.png)

###### 图 4-2. C 和 Python 列表之间的区别

在实现层面，数组本质上包含一个指向单个连续数据块的指针。另一方面，Python 列表包含一个指向指针块的指针，每个指针又指向一个完整的 Python 对象，就像我们之前看到的 Python 整数一样。同样，列表的优势在于灵活性：因为每个列表元素都是一个包含数据和类型信息的完整结构，所以列表可以填充任何所需类型的数据。固定类型的 NumPy 风格数组缺乏这种灵活性，但在存储和操作数据方面要高效得多。

#### Python 中的固定类型数组

Python 提供了多种不同的选项来将数据存储在高效的固定类型数据缓冲区中。内置的 `array` 模块（自 Python 3.3 起可用）可用于创建统一类型的密集数组：

```python
In [6]: import array
        L = list(range(10))
        A = array.array('i', L)
        A
Out[6]: array('i', [0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

这里，`'i'` 是一个类型代码，表示内容是整数。

然而，更有用的是 NumPy 包的 `ndarray` 对象。虽然 Python 的 `array` 对象提供了基于数组数据的有效存储，但 NumPy 在此基础上增加了对该数据的高效*操作*。我们将在后面的章节中探讨这些操作；接下来，我将向你展示几种创建 NumPy 数组的不同方法。

#### 从 Python 列表创建数组

我们将从标准的 NumPy 导入开始，使用别名 `np`：

```python
In [7]: import numpy as np
```

现在我们可以使用 `np.array` 从 Python 列表创建数组：

```python
In [8]: # Integer array
        np.array([1, 4, 2, 5, 3])
Out[8]: array([1, 4, 2, 5, 3])
```

请记住，与 Python 列表不同，NumPy 数组只能包含相同类型的数据。如果类型不匹配，NumPy 将根据其类型提升规则进行提升；这里，整数被提升为浮点数：

```python
In [9]: np.array([3.14, 4, 2, 3])
Out[9]: array([3.14, 4\.  , 2\.  , 3\.  ])
```

如果我们想显式设置结果数组的数据类型，可以使用 `dtype` 关键字：

```python
In [10]: np.array([1, 2, 3, 4], dtype=np.float32)
Out[10]: array([1., 2., 3., 4.], dtype=float32)
```

最后，与总是一维序列的 Python 列表不同，NumPy 数组可以是多维的。以下是使用列表的列表初始化多维数组的一种方法：

```python
In [11]: # Nested lists result in multidimensional arrays
         np.array([range(i, i + 3) for i in [2, 4, 6]])
Out[11]: array([[2, 3, 4],
                [4, 5, 6],
                [6, 7, 8]])
```

内部列表被视为结果二维数组的行。

#### 从头创建数组

特别是对于较大的数组，使用 NumPy 内置的例程从头创建数组更有效率。以下是几个示例：

```python
In [12]: # Create a length-10 integer array filled with 0s
         np.zeros(10, dtype=int)
Out[12]: array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
```

```python
In [13]: # Create a 3x5 floating-point array filled with 1s
         np.ones((3, 5), dtype=float)
Out[13]: array([[1., 1., 1., 1., 1.],
                [1., 1., 1., 1., 1.],
                [1., 1., 1., 1., 1.]])
```

```python
In [14]: # Create a 3x5 array filled with 3.14
         np.full((3, 5), 3.14)
Out[14]: array([[3.14, 3.14, 3.14, 3.14, 3.14],
                [3.14, 3.14, 3.14, 3.14, 3.14],
                [3.14, 3.14, 3.14, 3.14, 3.14]])
```

```python
In [15]: # Create an array filled with a linear sequence
         # starting at 0, ending at 20, stepping by 2
         # (this is similar to the built-in range function)
         np.arange(0, 20, 2)
Out[15]: array([ 0,  2,  4,  6,  8, 10, 12, 14, 16, 18])
```



```
In [16]: # 创建一个包含五个在 0 和 1 之间均匀分布的值的数组
         np.linspace(0, 1, 5)
Out[16]: array([0\.  , 0.25, 0.5 , 0.75, 1\.  ])
```

```
In [17]: # 创建一个 3x3 的数组，其中的值是在 0 和 1 之间均匀分布的
         # 伪随机数
         np.random.random((3, 3))
Out[17]: array([[0.09610171, 0.88193001, 0.70548015],
                [0.35885395, 0.91670468, 0.8721031 ],
                [0.73237865, 0.09708562, 0.52506779]])
```

```
In [18]: # 创建一个 3x3 的数组，其中的值是服从均值为 0、标准差为 1 的
         # 正态分布的伪随机数
         np.random.normal(0, 1, (3, 3))
Out[18]: array([[-0.46652655, -0.59158776, -1.05392451],
                [-1.72634268,  0.03194069, -0.51048869],
                [ 1.41240208,  1.77734462, -0.43820037]])
```

```
In [19]: # 创建一个 3x3 的数组，其中的值是区间[0, 10)内的伪随机整数
         np.random.randint(0, 10, (3, 3))
Out[19]: array([[4, 3, 8],
                [6, 5, 0],
                [1, 1, 4]])
```

```
In [20]: # 创建一个 3x3 的单位矩阵
         np.eye(3)
Out[20]: array([[1., 0., 0.],
                [0., 1., 0.],
                [0., 0., 1.]])
```

```
In [21]: # 创建一个包含三个整数的未初始化数组；其值将是
         # 该内存位置已存在的任何值
         np.empty(3)
Out[21]: array([1., 1., 1.])
```

### NumPy 标准数据类型

NumPy 数组包含单一类型的值，因此详细了解这些类型及其限制非常重要。由于 NumPy 是用 C 语言构建的，因此这些类型对于 C、Fortran 及其他相关语言的用户来说会很熟悉。

标准的 NumPy 数据类型列在 表 4-1 中。请注意，在构造数组时，可以使用字符串来指定它们：

```
np.zeros(10, dtype='int16')
```

或者使用关联的 NumPy 对象：

```
np.zeros(10, dtype=np.int16)
```

更高级的类型指定也是可能的，例如指定大端或小端数字；有关更多信息，请参阅 [NumPy 文档](http://numpy.org)。NumPy 还支持复合数据类型，这将在 第 12 章 中介绍。

表 4-1\. 标准 NumPy 数据类型

| 数据类型 | 描述 |
| --- | --- |
| `bool_` | 布尔值（`True` 或 `False`），存储为一个字节 |
| `int_` | 默认整数类型（与 C `long` 相同；通常是 `int64` 或 `int32`） |
| `intc` | 与 C `int` 相同（通常是 `int32` 或 `int64`） |
| `intp` | 用于索引的整数（与 C `ssize_t` 相同；通常是 `int32` 或 `int64`） |
| `int8` | 字节（–128 到 127） |
| `int16` | 整数（–32768 到 32767） |
| `int32` | 整数（–2147483648 到 2147483647） |
| `int64` | 整数（–9223372036854775808 到 9223372036854775807） |
| `uint8` | 无符号整数（0 到 255） |
| `uint16` | 无符号整数（0 到 65535） |
| `uint32` | 无符号整数（0 到 4294967295） |
| `uint64` | 无符号整数（0 到 18446744073709551615） |
| `float_` | `float64` 的简写 |
| `float16` | 半精度浮点数：符号位，5 位指数，10 位尾数 |
| `float32` | 单精度浮点数：符号位，8 位指数，23 位尾数 |
| `float64` | 双精度浮点数：符号位，11 位指数，52 位尾数 |
| `complex_` | `complex128` 的简写 |
| `complex64` | 复数，由两个 32 位浮点数表示 |
| `complex128` | 复数，由两个 64 位浮点数表示 |

### 第 5 章\. NumPy 数组基础

Python 中的数据操作几乎等同于 NumPy 数组操作：即使是像 Pandas（第 III 部分）这样的新工具也是围绕 NumPy 数组构建的。本章将提供几个使用 NumPy 数组操作来访问数据和子数组，以及分割、重塑和连接数组的示例。虽然这里展示的操作类型可能看起来有点枯燥和学究气，但它们构成了本书中许多其他示例的基础。请务必熟练掌握它们！

我们将在这里介绍几类基本的数组操作：

*数组的属性*

确定数组的大小、形状、内存消耗和数据类型

*数组的索引*

获取和设置单个数组元素的值

*数组的切片*

在较大数组中获取和设置较小的子数组

*数组的重塑*

改变给定数组的形状

*数组的连接与分割*

将多个数组组合成一个，或将一个数组分割成多个

#### NumPy 数组属性

首先，让我们讨论一些有用的数组属性。我们将从定义一维、二维和三维的随机数组开始。我们将使用 NumPy 的随机数生成器，并为其设置一个*种子*值，以确保每次运行此代码时都生成相同的随机数组：

```
In [1]: import numpy as np
        rng = np.random.default_rng(seed=1701)  # 设置种子以确保可重复性

        x1 = rng.integers(10, size=6)  # 一维数组
        x2 = rng.integers(10, size=(3, 4))  # 二维数组
        x3 = rng.integers(10, size=(3, 4, 5))  # 三维数组
```

每个数组都有属性，包括 `ndim`（维度数）、`shape`（每个维度的大小）、`size`（数组的总大小）和 `dtype`（每个元素的类型）：

```
In [2]: print("x3 ndim: ", x3.ndim)
        print("x3 shape:", x3.shape)
        print("x3 size: ", x3.size)
        print("dtype:   ", x3.dtype)
Out[2]: x3 ndim:  3
        x3 shape: (3, 4, 5)
        x3 size:  60
        dtype:    int64
```

有关数据类型的更多讨论，请参阅 第 4 章。

#### 数组索引：访问单个元素

如果你熟悉 Python 的标准列表索引，那么 NumPy 中的索引会感觉非常熟悉。在一维数组中，可以通过在方括号中指定所需的索引来访问第 *i* 个值（从零开始计数），就像使用 Python 列表一样：

```
In [3]: x1
Out[3]: array([9, 4, 0, 3, 8, 6])
```

```
In [4]: x1[0]
Out[4]: 9
```

```
In [5]: x1[4]
Out[5]: 8
```

要从数组末尾开始索引，可以使用负索引：

```
In [6]: x1[-1]
Out[6]: 6
```

```
In [7]: x1[-2]
Out[7]: 8
```

在多维数组中，可以使用逗号分隔的 `(`*`行`*`,` *`列`*`)` 元组来访问元素：

```
In [8]: x2
Out[8]: array([[3, 1, 3, 7],
               [4, 0, 2, 3],
               [0, 0, 6, 9]])
```

```
In [9]: x2[0, 0]
Out[9]: 3
```

```
In [10]: x2[2, 0]
Out[10]: 0
```

```
In [11]: x2[2, -1]
Out[11]: 9
```

也可以使用任何前述的索引表示法来修改值：

```
In [12]: x2[0, 0] = 12
         x2
Out[12]: array([[12,  1,  3,  7],
                [ 4,  0,  2,  3],
                [ 0,  0,  6,  9]])
```

请记住，与 Python 列表不同，NumPy 数组具有固定类型。这意味着，例如，如果你尝试将浮点值插入整数数组，该值将被静默截断。不要被这种行为弄得措手不及！

```
In [13]: x1[0] = 3.14159  # 这将被截断！
         x1
Out[13]: array([3, 4, 0, 3, 8, 6])
```

#### 数组切片：访问子数组

正如我们可以使用方括号访问单个数组元素一样，我们也可以使用它们通过 *切片* 表示法（以冒号 `:` 字符标记）来访问子数组。NumPy 切片语法遵循标准 Python 列表的语法；要访问数组 `x` 的切片，请使用：

```
x[start:stop:step]
```

如果其中任何一个未指定，它们将默认为 `start=0`、`stop=<维度大小>`、`step=1`。让我们看一些在一维和多维中访问子数组的示例。

##### 一维子数组

以下是一些访问一维子数组中元素的示例：

```
In [14]: x1
Out[14]: array([3, 4, 0, 3, 8, 6])
```



#### NumPy 数组的高级操作

##### 数组切片

```
In [15]: x1[:3]  # first three elements
Out[15]: array([3, 4, 0])
```

```
In [16]: x1[3:]  # elements after index 3
Out[16]: array([3, 8, 6])
```

```
In [17]: x1[1:4]  # middle subarray
Out[17]: array([4, 0, 3])
```

```
In [18]: x1[::2]  # every second element
Out[18]: array([3, 0, 8])
```

```
In [19]: x1[1::2]  # every second element, starting at index 1
Out[19]: array([4, 3, 6])
```

一个可能令人困惑的情况是当 `step` 值为负数时。此时，`start` 和 `stop` 的默认值会互换。这成为反转数组的一种便捷方式：

```
In [20]: x1[::-1]  # all elements, reversed
Out[20]: array([6, 8, 3, 0, 4, 3])
```

```
In [21]: x1[4::-2]  # every second element from index 4, reversed
Out[21]: array([8, 0, 3])
```

##### 多维子数组

多维切片的工作方式相同，多个切片用逗号分隔。例如：

```
In [22]: x2
Out[22]: array([[12,  1,  3,  7],
                [ 4,  0,  2,  3],
                [ 0,  0,  6,  9]])
```

```
In [23]: x2[:2, :3]  # first two rows & three columns
Out[23]: array([[12,  1,  3],
                [ 4,  0,  2]])
```

```
In [24]: x2[:3, ::2]  # three rows, every second column
Out[24]: array([[12,  3],
                [ 4,  2],
                [ 0,  6]])
```

```
In [25]: x2[::-1, ::-1]  # all rows & columns, reversed
Out[25]: array([[ 9,  6,  0,  0],
                [ 3,  2,  0,  4],
                [ 7,  3,  1, 12]])
```

一个常见的需求是访问数组的单行或单列。这可以通过组合索引和切片来实现，使用一个由单个冒号（`:`）标记的空切片：

```
In [26]: x2[:, 0]  # first column of x2
Out[26]: array([12,  4,  0])
```

```
In [27]: x2[0, :]  # first row of x2
Out[27]: array([12,  1,  3,  7])
```

在行访问的情况下，空切片可以省略，以获得更紧凑的语法：

```
In [28]: x2[0]  # equivalent to x2[0, :]
Out[28]: array([12,  1,  3,  7])
```

##### 子数组作为无拷贝视图

与 Python 列表切片不同，NumPy 数组切片返回的是数组数据的*视图*（*views*）而不是*副本*（*copies*）。考虑我们之前的二维数组：

```
In [29]: print(x2)
Out[29]: [[12  1  3  7]
          [ 4  0  2  3]
          [ 0  0  6  9]]
```

让我们从中提取一个 2 × 2 的子数组：

```
In [30]: x2_sub = x2[:2, :2]
         print(x2_sub)
Out[30]: [[12  1]
          [ 4  0]]
```

现在，如果我们修改这个子数组，我们会看到原始数组也被改变了！观察：

```
In [31]: x2_sub[0, 0] = 99
         print(x2_sub)
Out[31]: [[99  1]
          [ 4  0]]
```

```
In [32]: print(x2)
Out[32]: [[99  1  3  7]
          [ 4  0  2  3]
          [ 0  0  6  9]]
```

有些用户可能会对此感到惊讶，但这可能是有利的：例如，在处理大型数据集时，我们可以访问和处理这些数据集的部分数据，而无需复制底层的数据缓冲区。

##### 创建数组副本

尽管数组视图有其优点，但有时显式复制数组或子数组中的数据会很有用。这可以通过 `copy` 方法轻松完成：

```
In [33]: x2_sub_copy = x2[:2, :2].copy()
         print(x2_sub_copy)
Out[33]: [[99  1]
          [ 4  0]]
```

如果我们现在修改这个子数组，原始数组不会受到影响：

```
In [34]: x2_sub_copy[0, 0] = 42
         print(x2_sub_copy)
Out[34]: [[42  1]
          [ 4  0]]
```

```
In [35]: print(x2)
Out[35]: [[99  1  3  7]
          [ 4  0  2  3]
          [ 0  0  6  9]]
```

##### 数组重塑

另一种有用的操作是数组重塑，可以通过 `reshape` 方法完成。例如，如果你想将数字 1 到 9 放入一个 3 × 3 的网格中，你可以这样做：

```
In [36]: grid = np.arange(1, 10).reshape(3, 3)
         print(grid)
Out[36]: [[1 2 3]
          [4 5 6]
          [7 8 9]]
```

请注意，为了使其工作，初始数组的大小必须与重塑后的数组大小匹配，并且在大多数情况下，`reshape` 方法将返回初始数组的无拷贝视图。

一个常见的重塑操作是将一维数组转换为二维行或列矩阵：

```
In [37]: x = np.array([1, 2, 3])
         x.reshape((1, 3))  # row vector via reshape
Out[37]: array([[1, 2, 3]])
```

```
In [38]: x.reshape((3, 1))  # column vector via reshape
Out[38]: array([[1],
                [2],
                [3]])
```

一个方便的简写是在切片语法中使用 `np.newaxis`：

```
In [39]: x[np.newaxis, :]  # row vector via newaxis
Out[39]: array([[1, 2, 3]])
```

```
In [40]: x[:, np.newaxis]  # column vector via newaxis
Out[40]: array([[1],
                [2],
                [3]])
```

这是我们在本书剩余部分将经常使用的一种模式。

##### 数组的连接与拆分

前面的所有操作都是针对单个数组的。NumPy 还提供了将多个数组组合成一个数组的工具，以及反过来将单个数组拆分成多个数组的工具。

##### 数组的连接

在 NumPy 中，连接或连接两个数组主要通过 `np.concatenate`、`np.vstack` 和 `np.hstack` 例程完成。`np.concatenate` 接受一个数组的元组或列表作为其第一个参数，如下所示：

```
In [41]: x = np.array([1, 2, 3])
         y = np.array([3, 2, 1])
         np.concatenate([x, y])
Out[41]: array([1, 2, 3, 3, 2, 1])
```

你也可以一次连接两个以上的数组：

```
In [42]: z = np.array([99, 99, 99])
         print(np.concatenate([x, y, z]))
Out[42]: [ 1  2  3  3  2  1 99 99 99]
```

它也可以用于二维数组：

```
In [43]: grid = np.array([[1, 2, 3],
                          [4, 5, 6]])
```

```
In [44]: # concatenate along the first axis
         np.concatenate([grid, grid])
Out[44]: array([[1, 2, 3],
                [4, 5, 6],
                [1, 2, 3],
                [4, 5, 6]])
```

```
In [45]: # concatenate along the second axis (zero-indexed)
         np.concatenate([grid, grid], axis=1)
Out[45]: array([[1, 2, 3, 1, 2, 3],
                [4, 5, 6, 4, 5, 6]])
```

对于处理混合维度的数组，使用 `np.vstack`（垂直堆叠）和 `np.hstack`（水平堆叠）函数可能更清晰：

```
In [46]: # vertically stack the arrays
         np.vstack([x, grid])
Out[46]: array([[1, 2, 3],
                [1, 2, 3],
                [4, 5, 6]])
```

```
In [47]: # horizontally stack the arrays
         y = np.array([[99],
                       [99]])
         np.hstack([grid, y])
Out[47]: array([[ 1,  2,  3, 99],
                [ 4,  5,  6, 99]])
```

类似地，对于更高维度的数组，`np.dstack` 将沿第三轴堆叠数组。

###### 数组的拆分

连接的反面是拆分，由 `np.split`、`np.hsplit` 和 `np.vsplit` 函数实现。对于这些函数中的每一个，我们都可以传递一个索引列表来给出拆分点：

```
In [48]: x = [1, 2, 3, 99, 99, 3, 2, 1]
         x1, x2, x3 = np.split(x, [3, 5])
         print(x1, x2, x3)
Out[48]: [1 2 3] [99 99] [3 2 1]
```

请注意，*N* 个拆分点会导致 *N* + 1 个子数组。相关函数 `np.hsplit` 和 `np.vsplit` 类似：

```
In [49]: grid = np.arange(16).reshape((4, 4))
         grid
Out[49]: array([[ 0,  1,  2,  3],
                [ 4,  5,  6,  7],
                [ 8,  9, 10, 11],
                [12, 13, 14, 15]])
```

```
In [50]: upper, lower = np.vsplit(grid, [2])
         print(upper)
         print(lower)
Out[50]: [[0 1 2 3]
          [4 5 6 7]]
         [[ 8  9 10 11]
          [12 13 14 15]]
```

```
In [51]: left, right = np.hsplit(grid, [2])
         print(left)
         print(right)
Out[51]: [[ 0  1]
          [ 4  5]
          [ 8  9]
          [12 13]]
         [[ 2  3]
          [ 6  7]
          [10 11]
          [14 15]]
```

类似地，对于更高维度的数组，`np.dsplit` 将沿第三轴拆分数组。



### 第 6 章 NumPy 数组上的计算：通用函数

到目前为止，我们已经讨论了 NumPy 的一些基本构件。在接下来的几章中，我们将深入探讨 NumPy 在 Python 数据科学领域如此重要的原因：即它提供了一个简单而灵活的接口，用于优化数据数组的计算。

NumPy 数组上的计算可以非常快，也可以非常慢。使其快速的关键是使用向量化操作，这通常通过 NumPy 的*通用函数*（ufuncs）来实现。本章阐述了 NumPy 通用函数的必要性，它们可用于使数组元素上的重复计算更加高效。然后，它介绍了 NumPy 包中许多最常用和最有用的算术通用函数。

#### 循环的缓慢

Python 的默认实现（称为 CPython）在某些操作上非常缓慢。这部分是由于该语言的动态、解释型特性；类型是灵活的，因此操作序列无法像 C 和 Fortran 等语言那样被编译成高效的机器代码。最近，人们尝试了各种方法来解决这一弱点：著名的例子包括[PyPy 项目](http://pypy.org)，一个即时编译的 Python 实现；[Cython 项目](http://cython.org)，将 Python 代码转换为可编译的 C 代码；以及[Numba 项目](http://numba.pydata.org)，将 Python 代码片段转换为快速的 LLVM 字节码。每种方法都有其优缺点，但可以肯定地说，这三种方法都没有超越标准 CPython 引擎的覆盖范围和普及度。

Python 的相对迟缓通常体现在需要重复许多小操作的场景中；例如，遍历数组以对每个元素进行操作。例如，假设我们有一个值数组，并希望计算每个值的倒数。一种直接的方法可能如下所示：

```python
In [1]: import numpy as np
        rng = np.random.default_rng(seed=1701)

        def compute_reciprocals(values):
            output = np.empty(len(values))
            for i in range(len(values)):
                output[i] = 1.0 / values[i]
            return output

        values = rng.integers(1, 10, size=5)
        compute_reciprocals(values)
Out[1]: array([0.11111111, 0.25      , 1.        , 0.33333333, 0.125     ])
```

对于来自 C 或 Java 背景的人来说，这种实现可能感觉相当自然。但如果我们测量这段代码在大输入上的执行时间，我们会发现这个操作非常慢——可能慢得令人惊讶！我们将使用 IPython 的`%timeit`魔法命令（在"分析和计时代码"中讨论）进行基准测试：

```python
In [2]: big_array = rng.integers(1, 100, size=1000000)
        %timeit compute_reciprocals(big_array)
Out[2]: 2.61 s ± 192 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

计算这百万次操作并存储结果需要几秒钟！当即使是手机的处理速度也以每秒数十亿次浮点运算（即每秒数十亿次数值操作）来衡量时，这似乎慢得离谱。事实证明，这里的瓶颈不是操作本身，而是 CPython 在每个循环周期必须进行的类型检查和函数分派。每次计算倒数时，Python 首先检查对象的类型，并动态查找适用于该类型的正确函数。如果我们使用编译代码，这种类型规范将在代码执行前就已知，结果可以更高效地计算。

#### 介绍通用函数

对于许多类型的操作，NumPy 提供了一个方便的接口，用于这种静态类型、编译过的例程。这被称为*向量化*操作。对于像这里逐元素除法这样的简单操作，向量化就像直接在数组对象上使用 Python 算术运算符一样简单。这种向量化方法旨在将循环推送到 NumPy 底层的编译层，从而实现更快的执行。

比较以下两个操作的结果：

```python
In [3]: print(compute_reciprocals(values))
        print(1.0 / values)
Out[3]: [0.11111111 0.25       1.         0.33333333 0.125     ]
        [0.11111111 0.25       1.         0.33333333 0.125     ]
```

查看我们大数组的执行时间，我们看到它比 Python 循环快了几个数量级：

```python
In [4]: %timeit (1.0 / big_array)
Out[4]: 2.54 ms ± 383 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

NumPy 中的向量化操作是通过通用函数实现的，其主要目的是快速执行 NumPy 数组中值的重复操作。通用函数极其灵活——我们之前看到了标量和数组之间的操作，但我们也可以在两个数组之间进行操作：

```python
In [5]: np.arange(5) / np.arange(1, 6)
Out[5]: array([0.        , 0.5       , 0.66666667, 0.75      , 0.8       ])
```

而且通用函数操作不限于一维数组。它们也可以作用于多维数组：

```python
In [6]: x = np.arange(9).reshape((3, 3))
        2 ** x
Out[6]: array([[  1,   2,   4],
               [  8,  16,  32],
               [ 64, 128, 256]])
```

使用通用函数进行向量化计算几乎总是比使用 Python 循环实现的对应操作更高效，尤其是随着数组规模的增长。任何时候你在 NumPy 脚本中看到这样的循环，都应该考虑是否可以用向量化表达式来替换它。

#### 探索 NumPy 的通用函数

通用函数有两种形式：*一元通用函数*，对单个输入进行操作；以及*二元通用函数*，对两个输入进行操作。我们将在这里看到这两种类型函数的示例。

##### 数组算术

NumPy 的通用函数使用起来非常自然，因为它们利用了 Python 的原生算术运算符。标准的加法、减法、乘法和除法都可以使用：

```python
In [7]: x = np.arange(4)
        print("x      =", x)
        print("x + 5  =", x + 5)
        print("x - 5  =", x - 5)
        print("x * 2  =", x * 2)
        print("x / 2  =", x / 2)
        print("x // 2 =", x // 2)  # floor division
Out[7]: x      = [0 1 2 3]
        x + 5  = [5 6 7 8]
        x - 5  = [-5 -4 -3 -2]
        x * 2  = [0 2 4 6]
        x / 2  = [0.  0.5 1.  1.5]
        x // 2 = [0 0 1 1]
```

还有一个用于取负的一元通用函数，一个用于求幂的`**`运算符，以及一个用于取模的`%`运算符：

```python
In [8]: print("-x     = ", -x)
        print("x ** 2 = ", x ** 2)
        print("x % 2  = ", x % 2)
Out[8]: -x     =  [ 0 -1 -2 -3]
        x ** 2 =  [0 1 4 9]
        x % 2  =  [0 1 0 1]
```

此外，这些可以按你希望的方式串联起来，并且遵循标准的运算顺序：

```python
In [9]: -(0.5*x + 1) ** 2
Out[9]: array([-1.  , -2.25, -4.  , -6.25])
```

所有这些算术操作都只是 NumPy 内置特定通用函数的便捷包装器。例如，`+`运算符是`add`通用函数的包装器：

```python
In [10]: np.add(x, 2)
Out[10]: array([2, 3, 4, 5])
```

表 6-1 列出了 NumPy 中实现的算术运算符。

**表 6-1. NumPy 中实现的算术运算符**

| 运算符 | 等效的通用函数 | 描述 |
| --- | --- | --- |
| `+` | `np.add` | 加法（例如，`1 + 1 = 2`） |
| `-` | `np.subtract` | 减法（例如，`3 - 2 = 1`） |
| `-` | `np.negative` | 一元取负（例如，`-2`） |
| `*` | `np.multiply` | 乘法（例如，`2 * 3 = 6`） |
| `/` | `np.divide` | 除法（例如，`3 / 2 = 1.5`） |
| `//` | `np.floor_divide` | 向下取整除法（例如，`3 // 2 = 1`） |
| `**` | `np.power` | 求幂（例如，`2 ** 3 = 8`） |
| `%` | `np.mod` | 取模/余数（例如，`9 % 4 = 1`） |



此外，还有布尔/位运算符；我们将在第 9 章中探讨这些内容。

##### 绝对值

正如 NumPy 理解 Python 内置的算术运算符一样，它也理解 Python 内置的绝对值函数：

```
In [11]: x = np.array([-2, -1, 0, 1, 2])
         abs(x)
Out[11]: array([2, 1, 0, 1, 2])
```

对应的 NumPy 通用函数是`np.absolute`，它也可以通过别名`np.abs`使用：

```
In [12]: np.absolute(x)
Out[12]: array([2, 1, 0, 1, 2])
```

```
In [13]: np.abs(x)
Out[13]: array([2, 1, 0, 1, 2])
```

这个通用函数也可以处理复数数据，在这种情况下，它返回的是模：

```
In [14]: x = np.array([3 - 4j, 4 - 3j, 2 + 0j, 0 + 1j])
         np.abs(x)
Out[14]: array([5., 5., 2., 1.])
```

### 三角函数

NumPy 提供了大量有用的通用函数，其中对数据科学家最有用的一些是三角函数。我们将从定义一个角度数组开始：

```
In [15]: theta = np.linspace(0, np.pi, 3)
```

现在我们可以对这些值计算一些三角函数：

```
In [16]: print("theta      = ", theta)
         print("sin(theta) = ", np.sin(theta))
         print("cos(theta) = ", np.cos(theta))
         print("tan(theta) = ", np.tan(theta))
Out[16]: theta      =  [0\.         1.57079633 3.14159265]
         sin(theta) =  [0.0000000e+00 1.0000000e+00 1.2246468e-16]
         cos(theta) =  [ 1.000000e+00  6.123234e-17 -1.000000e+00]
         tan(theta) =  [ 0.00000000e+00  1.63312394e+16 -1.22464680e-16]
```

这些值是在机器精度范围内计算的，这就是为什么本应为零的值并不总是精确为零。反三角函数也可用：

```
In [17]: x = [-1, 0, 1]
         print("x         = ", x)
         print("arcsin(x) = ", np.arcsin(x))
         print("arccos(x) = ", np.arccos(x))
         print("arctan(x) = ", np.arctan(x))
Out[17]: x         =  [-1, 0, 1]
         arcsin(x) =  [-1.57079633  0\.          1.57079633]
         arccos(x) =  [3.14159265 1.57079633 0\.        ]
         arctan(x) =  [-0.78539816  0\.          0.78539816]
```

##### 指数和对数

NumPy 通用函数中其他常见的操作是指数函数：

```
In [18]: x = [1, 2, 3]
         print("x   =", x)
         print("e^x =", np.exp(x))
         print("2^x =", np.exp2(x))
         print("3^x =", np.power(3., x))
Out[18]: x   = [1, 2, 3]
         e^x = [ 2.71828183  7.3890561  20.08553692]
         2^x = [2\. 4\. 8.]
         3^x = [ 3\.  9\. 27.]
```

指数函数的逆运算，即对数，也是可用的。基本的`np.log`给出自然对数；如果你更喜欢计算以 2 为底的对数或以 10 为底的对数，这些也是可用的：

```
In [19]: x = [1, 2, 4, 10]
         print("x        =", x)
         print("ln(x)    =", np.log(x))
         print("log2(x)  =", np.log2(x))
         print("log10(x) =", np.log10(x))
Out[19]: x        = [1, 2, 4, 10]
         ln(x)    = [0\.         0.69314718 1.38629436 2.30258509]
         log2(x)  = [0\.         1\.         2\.         3.32192809]
         log10(x) = [0\.         0.30103    0.60205999 1\.        ]
```

还有一些专门的版本，对于处理非常小的输入以保持精度很有用：

```
In [20]: x = [0, 0.001, 0.01, 0.1]
         print("exp(x) - 1 =", np.expm1(x))
         print("log(1 + x) =", np.log1p(x))
Out[20]: exp(x) - 1 = [0\.         0.0010005  0.01005017 0.10517092]
         log(1 + x) = [0\.         0.0009995  0.00995033 0.09531018]
```

当`x`非常小时，这些函数比直接使用`np.log`或`np.exp`能给出更精确的值。

##### 专用通用函数

NumPy 还有更多可用的通用函数，包括双曲三角函数、位运算、比较运算、弧度到度的转换、取整和求余等等。浏览 NumPy 文档会发现很多有趣的功能。

另一个获取更专用通用函数的绝佳来源是子模块`scipy.special`。如果你想在数据上计算一些晦涩的数学函数，很可能它已经在`scipy.special`中实现了。函数太多，无法一一列举，但下面的代码片段展示了几个可能在统计学背景下出现的函数：

```
In [21]: from scipy import special
```

```
In [22]: # Gamma 函数（广义阶乘）及相关函数
         x = [1, 5, 10]
         print("gamma(x)     =", special.gamma(x))
         print("ln|gamma(x)| =", special.gammaln(x))
         print("beta(x, 2)   =", special.beta(x, 2))
Out[22]: gamma(x)     = [1.0000e+00 2.4000e+01 3.6288e+05]
         ln|gamma(x)| = [ 0\.          3.17805383 12.80182748]
         beta(x, 2)   = [0.5        0.03333333 0.00909091]
```

```
In [23]: # 误差函数（高斯积分）、
         # 其补函数及其反函数
         x = np.array([0, 0.3, 0.7, 1.0])
         print("erf(x)  =", special.erf(x))
         print("erfc(x) =", special.erfc(x))
         print("erfinv(x) =", special.erfinv(x))
Out[23]: erf(x)  = [0\.         0.32862676 0.67780119 0.84270079]
         erfc(x) = [1\.         0.67137324 0.32219881 0.15729921]
         erfinv(x) = [0\.         0.27246271 0.73286908        inf]
```

在 NumPy 和`scipy.special`中还有更多更多的通用函数。由于这些包的文档在线可用，进行类似“gamma function python”的网络搜索通常能找到相关信息。

#### 高级通用函数特性

许多 NumPy 用户在使用通用函数时从未学习过它们的全部特性。我将在这里概述通用函数的一些专门特性。

##### 指定输出

对于大型计算，有时能够指定存储计算结果的数组会很有用。对于所有通用函数，这可以通过函数的`out`参数来完成：

```
In [24]: x = np.arange(5)
         y = np.empty(5)
         np.multiply(x, 10, out=y)
         print(y)
Out[24]: [ 0\. 10\. 20\. 30\. 40.]
```

这甚至可以与数组视图一起使用。例如，我们可以将计算结果写入指定数组的每隔一个元素：

```
In [25]: y = np.zeros(10)
         np.power(2, x, out=y[::2])
         print(y)
Out[25]: [ 1\.  0\.  2\.  0\.  4\.  0\.  8\.  0\. 16\.  0.]
```

如果我们改为写`y[::2] = 2 ** x`，这将导致创建一个临时数组来保存`2 ** x`的结果，然后进行第二次操作将这些值复制到`y`数组中。对于这样小的计算来说，这并没有太大区别，但对于非常大的数组，谨慎使用`out`参数可以节省大量内存。

###### 聚合

对于二元通用函数，可以直接从对象计算聚合。例如，如果我们想用特定操作*归约*一个数组，我们可以使用任何通用函数的`reduce`方法。归约会反复将给定操作应用于数组的元素，直到只剩下一个结果。

例如，在`add`通用函数上调用`reduce`会返回数组中所有元素的和：

```
In [26]: x = np.arange(1, 6)
         np.add.reduce(x)
Out[26]: 15
```

类似地，在`multiply`通用函数上调用`reduce`会得到所有数组元素的乘积：

```
In [27]: np.multiply.reduce(x)
Out[27]: 120
```

如果我们想存储计算的所有中间结果，我们可以改用`accumulate`：

```
In [28]: np.add.accumulate(x)
Out[28]: array([ 1,  3,  6, 10, 15])
```

```
In [29]: np.multiply.accumulate(x)
Out[29]: array([  1,   2,   6,  24, 120])
```

请注意，对于这些特定情况，有专门的 NumPy 函数来计算结果（`np.sum`、`np.prod`、`np.cumsum`、`np.cumprod`），我们将在第 7 章中探讨。

##### 外积



最后，任何通用函数都可以使用`outer`方法计算所有不同输入对的输出。这让你能够用一行代码完成诸如创建乘法表这样的操作：

```
In [30]: x = np.arange(1, 6)
         np.multiply.outer(x, x)
Out[30]: array([[ 1,  2,  3,  4,  5],
                [ 2,  4,  6,  8, 10],
                [ 3,  6,  9, 12, 15],
                [ 4,  8, 12, 16, 20],
                [ 5, 10, 15, 20, 25]])
```

`ufunc.at`和`ufunc.reduceat`方法同样非常有用，我们将在第 10 章中探讨它们。

我们还将遇到通用函数在不同形状和大小的数组之间进行操作的能力，这组操作被称为*广播*。这个主题非常重要，我们将用一整章来讨论它（参见第 8 章）。

##### 通用函数：了解更多

关于通用函数的更多信息（包括可用函数的完整列表）可以在[NumPy](http://www.numpy.org)和[SciPy](http://www.scipy.org)的文档网站上找到。

回想一下，你也可以通过导入包并使用 IPython 的制表符补全和帮助（`?`）功能，直接从 IPython 内部访问信息，如第 1 章所述。

### 第 7 章. 聚合：最小值、最大值以及其间的一切

探索任何数据集的第一步通常是计算各种汇总统计量。最常见的汇总统计量可能是均值和标准差，它们允许你总结数据集中的“典型”值，但其他聚合也很有用（总和、乘积、中位数、最小值和最大值、分位数等）。

NumPy 有用于处理数组的快速内置聚合函数；我们将在这里讨论并尝试其中一些。

#### 数组值求和

作为一个快速示例，考虑计算数组中所有值的总和。Python 本身可以使用内置的`sum`函数来完成此操作：

```
In [1]: import numpy as np
        rng = np.random.default_rng()
```

```
In [2]: L = rng.random(100)
        sum(L)
Out[2]: 52.76825337322368
```

其语法与 NumPy 的`sum`函数非常相似，在最简单的情况下结果相同：

```
In [3]: np.sum(L)
Out[3]: 52.76825337322366
```

然而，由于它在编译后的代码中执行操作，NumPy 版本的操作计算速度要快得多：

```
In [4]: big_array = rng.random(1000000)
        %timeit sum(big_array)
        %timeit np.sum(big_array)
Out[4]: 89.9 ms ± 233 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
        521 µs ± 8.37 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

不过要小心：`sum`函数和`np.sum`函数并不完全相同，这有时会导致混淆！特别是，它们的可选参数具有不同的含义（`sum(x, 1)`将总和初始化为`1`，而`np.sum(x, 1)`沿轴`1`求和），并且`np.sum`能够感知多个数组维度，正如我们将在下一节中看到的。

#### 最小值和最大值

类似地，Python 有内置的`min`和`max`函数，用于查找任何给定数组的最小值和最大值：

```
In [5]: min(big_array), max(big_array)
Out[5]: (2.0114398036064074e-07, 0.9999997912802653)
```

NumPy 的相应函数具有类似的语法，并且同样运行得更快：

```
In [6]: np.min(big_array), np.max(big_array)
Out[6]: (2.0114398036064074e-07, 0.9999997912802653)
```

```
In [7]: %timeit min(big_array)
        %timeit np.min(big_array)
Out[7]: 72 ms ± 177 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
        564 µs ± 3.11 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

对于`min`、`max`、`sum`以及其他几个 NumPy 聚合函数，更简洁的语法是使用数组对象本身的方法：

```
In [8]: print(big_array.min(), big_array.max(), big_array.sum())
Out[8]: 2.0114398036064074e-07 0.9999997912802653 499854.0273321711
```

在操作 NumPy 数组时，只要可能，请确保使用这些聚合的 NumPy 版本！

##### 多维聚合

一种常见的聚合操作是沿行或列进行聚合。假设你有一些数据存储在二维数组中：

```
In [9]: M = rng.integers(0, 10, (3, 4))
        print(M)
Out[9]: [[0 3 1 2]
         [1 9 7 0]
         [4 8 3 7]]
```

NumPy 聚合将应用于多维数组的所有元素：

```
In [10]: M.sum()
Out[10]: 45
```

聚合函数接受一个额外的参数，指定聚合计算所沿的*轴*。例如，我们可以通过指定`axis=0`来找到每列的最小值：

```
In [11]: M.min(axis=0)
Out[11]: array([0, 3, 1, 0])
```

该函数返回四个值，对应于四列数字。

类似地，我们可以找到每行的最大值：

```
In [12]: M.max(axis=1)
Out[12]: array([3, 9, 8])
```

这里指定轴的方式对于来自其他语言的用户来说可能令人困惑。`axis`关键字指定将被*折叠*的数组维度，而不是将被返回的维度。因此，指定`axis=0`意味着轴 0 将被折叠：对于二维数组，每列内的值将被聚合。

##### 其他聚合函数

NumPy 提供了几个具有类似 API 的其他聚合函数，并且大多数还有一个`NaN`安全的对应函数，它在计算结果时忽略缺失值，缺失值由特殊的 IEEE 浮点`NaN`值标记（参见第 16 章）。

表 7-1 提供了 NumPy 中可用的有用聚合函数列表。

**表 7-1. NumPy 中可用的聚合函数**

| 函数名 | NaN 安全版本 | 描述 |
| --- | --- | --- |
| `np.sum` | `np.nansum` | 计算元素总和 |
| `np.prod` | `np.nanprod` | 计算元素乘积 |
| `np.mean` | `np.nanmean` | 计算元素均值 |
| `np.std` | `np.nanstd` | 计算标准差 |
| `np.var` | `np.nanvar` | 计算方差 |
| `np.min` | `np.nanmin` | 查找最小值 |
| `np.max` | `np.nanmax` | 查找最大值 |
| `np.argmin` | `np.nanargmin` | 查找最小值的索引 |
| `np.argmax` | `np.nanargmax` | 查找最大值的索引 |
| `np.median` | `np.nanmedian` | 计算元素中位数 |
| `np.percentile` | `np.nanpercentile` | 计算基于秩的元素统计量 |
| `np.any` | N/A | 评估是否有任何元素为真 |
| `np.all` | N/A | 评估是否所有元素为真 |

在本书的其余部分，你将经常看到这些聚合函数。

#### 示例：美国总统的平均身高是多少？

NumPy 中可用的聚合可以作为一组值的汇总统计量。作为一个小例子，让我们考虑所有美国总统的身高。这些数据在文件*president_heights.csv*中可用，这是一个由标签和值组成的逗号分隔列表：

```
In [13]: !head -4 data/president_heights.csv
Out[13]: order,name,height(cm)
         1,George Washington,189
         2,John Adams,170
         3,Thomas Jefferson,189
```

我们将使用 Pandas 包（我们将在第三部分中更全面地探讨它）来读取文件并提取此信息（注意身高以厘米为单位）：

```
In [14]: import pandas as pd
         data = pd.read_csv('data/president_heights.csv')
         heights = np.array(data['height(cm)'])
         print(heights)
Out[14]: [189 170 189 163 183 171 185 168 173 183 173 173 175 178 183 193 178 173
          174 183 183 168 170 178 182 180 183 178 182 188 175 179 183 193 182 183
          177 185 188 188 182 185 191 182]
```



既然我们有了这个数据数组，就可以计算各种汇总统计量：

```
In [15]: print("平均身高:       ", heights.mean())
         print("标准差:         ", heights.std())
         print("最小身高:       ", heights.min())
         print("最大身高:       ", heights.max())
Out[15]: 平均身高:        180.04545454545453
         标准差:          6.983599441335736
         最小身高:        163
         最大身高:        193
```

请注意，在每种情况下，聚合操作都将整个数组缩减为一个汇总值，这为我们提供了关于值分布的信息。我们可能还希望计算分位数：

```
In [16]: print("25%分位数:      ", np.percentile(heights, 25))
         print("中位数:         ", np.median(heights))
         print("75%分位数:      ", np.percentile(heights, 75))
Out[16]: 25%分位数:       174.75
         中位数:          182.0
         75%分位数:       183.5
```

我们看到，美国总统的中位身高是 182 厘米，略低于六英尺。

当然，有时查看数据的视觉表示更有用，我们可以使用 Matplotlib 中的工具来实现（我们将在第 IV 部分更全面地讨论 Matplotlib）。例如，以下代码生成图 7-1：

```
In [17]: %matplotlib inline
         import matplotlib.pyplot as plt
         plt.style.use('seaborn-whitegrid')
```

```
In [18]: plt.hist(heights)
         plt.title('美国总统身高分布')
         plt.xlabel('身高 (厘米)')
         plt.ylabel('人数');
```

![pdsh2 0701](img/pdsh2_0701.png)

###### 图 7-1\. 总统身高直方图

### 第 8 章\. 数组计算：广播

我们在第 6 章中看到，NumPy 的通用函数可用于*向量化*操作，从而消除缓慢的 Python 循环。本章讨论*广播*：一套规则，允许 NumPy 在不同大小和形状的数组之间应用二元操作（例如加法、减法、乘法等）。

#### 广播简介

回想一下，对于相同大小的数组，二元操作是逐元素执行的：

```
In [1]: import numpy as np
```

```
In [2]: a = np.array([0, 1, 2])
        b = np.array([5, 5, 5])
        a + b
Out[2]: array([5, 6, 7])
```

广播允许在不同大小的数组上执行这些类型的二元操作——例如，我们可以同样轻松地将标量（将其视为零维数组）添加到数组中：

```
In [3]: a + 5
Out[3]: array([5, 6, 7])
```

我们可以将其视为一个操作，将值`5`拉伸或复制到数组`[5, 5, 5]`中，然后将结果相加。

我们可以类似地将这个想法扩展到更高维度的数组。观察将一维数组添加到二维数组时的结果：

```
In [4]: M = np.ones((3, 3))
        M
Out[4]: array([[1., 1., 1.],
               [1., 1., 1.],
               [1., 1., 1.]])
```

```
In [5]: M + a
Out[5]: array([[1., 2., 3.],
               [1., 2., 3.],
               [1., 2., 3.]])
```

这里，一维数组`a`被拉伸或广播，跨越第二维度以匹配`M`的形状。

虽然这些例子相对容易理解，但更复杂的情况可能涉及两个数组的广播。考虑以下示例：

```
In [6]: a = np.arange(3)
        b = np.arange(3)[:, np.newaxis]

        print(a)
        print(b)
Out[6]: [0 1 2]
        [[0]
         [1]
         [2]]
```

```
In [7]: a + b
Out[7]: array([[0, 1, 2],
               [1, 2, 3],
               [2, 3, 4]])
```

就像我们之前拉伸或广播一个值以匹配另一个值的形状一样，这里我们拉伸了*a*和*b*以匹配一个共同的形状，结果是一个二维数组！这些例子的几何可视化见图 8-1。

浅色方框代表广播后的值。这种思考广播的方式可能会引发关于其内存使用效率的问题，但不用担心：NumPy 广播实际上并不会在内存中复制广播后的值。尽管如此，当我们思考广播时，这可以作为一个有用的心智模型。

![pdsh2 0801](img/pdsh2_0801.png)

###### 图 8-1\. NumPy 广播可视化（改编自[astroML 文档](http://astroml.org)中发布的一个来源，并经许可使用）^(1)

#### 广播规则

NumPy 中的广播遵循一套严格的规则来确定两个数组之间的交互：

规则 1

如果两个数组的维度数不同，则维度较少的数组的形状在其前导（左侧）用 1*填充*。

规则 2

如果两个数组在任何维度上的形状不匹配，则在该维度上形状等于 1 的数组被拉伸以匹配另一个形状。

规则 3

如果在任何维度上大小不一致且都不等于 1，则会引发错误。

为了使这些规则清晰，让我们详细考虑几个例子。

##### 广播示例 1

假设我们想将一个二维数组添加到一个一维数组：

```
In [8]: M = np.ones((2, 3))
        a = np.arange(3)
```

让我们考虑对这两个数组的操作，它们具有以下形状：

*   `M.shape`是`(2, 3)`

*   `a.shape`是`(3,)`

根据规则 1，我们看到数组`a`的维度较少，因此我们在其左侧用 1 填充：

*   `M.shape`保持`(2, 3)`

*   `a.shape`变为`(1, 3)`

根据规则 2，我们现在看到第一个维度不匹配，因此我们拉伸这个维度以匹配：

*   `M.shape`保持`(2, 3)`

*   `a.shape`变为`(2, 3)`

形状现在匹配，我们看到最终形状将是`(2, 3)`：

```
In [9]: M + a
Out[9]: array([[1., 2., 3.],
               [1., 2., 3.]])
```

##### 广播示例 2

现在让我们看一个两个数组都需要广播的例子：

```
In [10]: a = np.arange(3).reshape((3, 1))
         b = np.arange(3)
```

同样，我们将从确定数组的形状开始：

*   `a.shape`是`(3, 1)`

*   `b.shape`是`(3,)`

规则 1 说我们必须用 1 填充`b`的形状：

*   `a.shape`保持`(3, 1)`

*   `b.shape`变为`(1, 3)`

规则 2 告诉我们，我们必须将每个`1`升级以匹配另一个数组的相应大小：

*   `a.shape`变为`(3, 3)`

*   `b.shape`变为`(3, 3)`

因为结果匹配，所以这些形状是兼容的。我们可以在这里看到：

```
In [11]: a + b
Out[11]: array([[0, 1, 2],
                [1, 2, 3],
                [2, 3, 4]])
```

##### 广播示例 3

接下来，让我们看一个两个数组不兼容的例子：

```
In [12]: M = np.ones((3, 2))
         a = np.arange(3)
```

这与第一个例子的情况略有不同：矩阵`M`被转置了。这如何影响计算？数组的形状如下：

*   `M.shape`是`(3, 2)`

*   `a.shape`是`(3,)`

同样，规则 1 告诉我们必须用 1 填充`a`的形状：

*   `M.shape`保持`(3, 2)`

*   `a.shape`变为`(1, 3)`

根据规则 2，`a`的第一个维度然后被拉伸以匹配`M`的维度：

*   `M.shape`保持`(3, 2)`

*   `a.shape`变为`(3, 3)`

现在我们遇到了规则 3——最终形状不匹配，因此这两个数组不兼容，正如我们尝试此操作所观察到的：

```
In [13]: M + a
ValueError: operands could not be broadcast together with shapes (3,2) (3,)
```



请注意这里可能存在的混淆：你可能会想象通过，比如说，在`a`的形状右侧而非左侧填充 1 来使`a`和`M`兼容。但广播规则并非如此工作！这种灵活性在某些情况下可能有用，但它会导致潜在的歧义区域。如果你希望进行右侧填充，可以通过重塑数组来显式地实现（我们将使用第 5 章中介绍的`np.newaxis`关键字）：

```
In [14]: a[:, np.newaxis].shape
Out[14]: (3, 1)
```

```
In [15]: M + a[:, np.newaxis]
Out[15]: array([[1., 1.],
                [2., 2.],
                [3., 3.]])
```

虽然我们这里一直关注`+`运算符，但这些广播规则适用于*任何*二元通用函数。例如，这里是`logaddexp(a, b)`函数，它比朴素方法更精确地计算`log(exp(a) + exp(b))`：

```
In [16]: np.logaddexp(M, a[:, np.newaxis])
Out[16]: array([[1.31326169, 1.31326169],
                [1.69314718, 1.69314718],
                [2.31326169, 2.31326169]])
```

有关许多可用通用函数的更多信息，请参阅第 6 章。

#### 广播的实际应用

广播操作构成了你在本书中看到的许多示例的核心。我们现在来看一些它们可能有用的实例。

##### 数组居中

在第 6 章中，我们看到通用函数允许 NumPy 用户消除显式编写缓慢 Python 循环的需要。广播扩展了这种能力。数据科学中一个常见的例子是从数据数组中减去逐行均值。假设我们有一个包含 10 个观测值的数组，每个观测值由 3 个值组成。使用标准约定（参见第 38 章），我们将它存储在一个 10 × 3 的数组中：

```
In [17]: rng = np.random.default_rng(seed=1701)
         X = rng.random((10, 3))
```

我们可以使用`mean`聚合函数沿第一个维度计算每列的均值：

```
In [18]: Xmean = X.mean(0)
         Xmean
Out[18]: array([0.38503638, 0.36991443, 0.63896043])
```

现在我们可以通过减去均值来使`X`数组居中（这是一个广播操作）：

```
In [19]: X_centered = X - Xmean
```

为了仔细检查我们是否正确完成了此操作，我们可以检查居中后的数组均值是否接近零：

```
In [20]: X_centered.mean(0)
Out[20]: array([ 4.99600361e-17, -4.44089210e-17,  0.00000000e+00])
```

在机器精度范围内，均值现在为零。

##### 绘制二维函数

广播经常派上用场的一个地方是基于二维函数显示图像。如果我们想定义一个函数*z* = *f*(*x*, *y*)，可以使用广播来在整个网格上计算该函数：

```
In [21]: # x and y have 50 steps from 0 to 5
         x = np.linspace(0, 5, 50)
         y = np.linspace(0, 5, 50)[:, np.newaxis]

         z = np.sin(x) ** 10 + np.cos(10 + y * x) * np.cos(x)
```

我们将使用 Matplotlib 来绘制这个二维数组，如图 8-2 所示（这些工具将在第 28 章中详细讨论）：

```
In [22]: %matplotlib inline
         import matplotlib.pyplot as plt
```

```
In [23]: plt.imshow(z, origin='lower', extent=[0, 5, 0, 5])
         plt.colorbar();
```

![pdsh2 0802](img/pdsh2_0802.png)

###### 图 8-2\. 二维数组的可视化

结果是对该二维函数的一个引人注目的可视化。

^(1) 生成此图的代码可在在线[附录](https://oreil.ly/gtOaU)中找到。

### 第 9 章\. 比较、掩码和布尔逻辑

本章涵盖使用布尔掩码来检查和操作 NumPy 数组中的值。当你想根据某些标准提取、修改、计数或以其他方式操作数组中的值时，就会用到掩码：例如，你可能希望计数所有大于某个值的值，或移除所有高于某个阈值的异常值。在 NumPy 中，布尔掩码通常是完成此类任务最有效的方法。

#### 示例：计数雨天

假设你有一系列数据，代表给定城市一年中每天的降水量。例如，这里我们将使用 Pandas 加载西雅图市 2015 年的每日降雨统计数据（参见第三部分）：

```
In [1]: import numpy as np
        from vega_datasets import data

        # Use DataFrame operations to extract rainfall as a NumPy array
        rainfall_mm = np.array(
            data.seattle_weather().set_index('date')['precipitation']['2015'])
        len(rainfall_mm)
Out[1]: 365
```

该数组包含 365 个值，给出了 2015 年 1 月 1 日至 12 月 31 日的每日降雨量（毫米）。

作为第一个快速可视化，让我们看看图 9-1 中的雨天直方图，该图是使用 Matplotlib 生成的（我们将在第四部分中更全面地探讨此工具）：

```
In [2]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
```

```
In [3]: plt.hist(rainfall_mm, 40);
```

![pdsh2 0901](img/pdsh2_0901.png)

###### 图 9-1\. 2015 年西雅图降雨量直方图

这个直方图让我们对数据的外观有了一个大致的了解：尽管该市以多雨著称，但 2015 年西雅图绝大多数日子的测量降雨量接近零。但这并不能很好地传达我们希望看到的一些信息：例如，一年中有多少个雨天？那些雨天的平均降水量是多少？有多少天的降雨量超过 10 毫米？

一种方法是手动回答这些问题：我们可以遍历数据，每次看到某个期望范围内的值时就增加一个计数器。但正如本章所讨论的，从编写代码的时间和计算结果的时间来看，这种方法效率非常低。我们在第 6 章中看到，NumPy 的通用函数可以用来代替循环，对数组进行快速的逐元素算术运算；同样，我们可以使用其他通用函数对数组进行逐元素*比较*，然后我们可以操作结果来回答我们的问题。我们现在先搁置数据，讨论 NumPy 中一些使用*掩码*快速回答此类问题的通用工具。

#### 比较运算符作为通用函数

第 6 章介绍了通用函数，并特别关注了算术运算符。我们看到在数组上使用`+`、`-`、`*`、`/`和其他运算符会导致逐元素操作。NumPy 还将比较运算符如`<`（小于）和`>`（大于）实现为逐元素的通用函数。这些比较运算符的结果始终是一个布尔数据类型的数组。所有六种标准比较操作都可用：

```
In [4]: x = np.array([1, 2, 3, 4, 5])
```

```
In [5]: x < 3  # less than
Out[5]: array([ True,  True, False, False, False])
```

```
In [6]: x > 3  # greater than
Out[6]: array([False, False, False,  True,  True])
```

```
In [7]: x <= 3  # less than or equal
Out[7]: array([ True,  True,  True, False, False])
```

```
In [8]: x >= 3  # greater than or equal
Out[8]: array([False, False,  True,  True,  True])
```

```
In [9]: x != 3  # not equal
Out[9]: array([ True,  True, False,  True,  True])
```



#### 处理布尔数组

给定一个布尔数组，你可以执行许多有用的操作。我们将使用之前创建的二维数组 `x`：

```
In [14]: print(x)
Out[14]: [[9 4 0 3]
          [8 6 3 1]
          [3 7 4 0]]
```

##### 计数条目

要计算布尔数组中 `True` 条目的数量，`np.count_nonzero` 很有用：

```
In [15]: # 有多少个值小于 6？
         np.count_nonzero(x < 6)
Out[15]: 8
```

我们看到有八个数组条目小于 6。获取此信息的另一种方法是使用 `np.sum`；在这种情况下，`False` 被解释为 `0`，`True` 被解释为 `1`：

```
In [16]: np.sum(x < 6)
Out[16]: 8
```

`np.sum` 的好处在于，与其他 NumPy 聚合函数一样，这个求和也可以沿行或列进行：

```
In [17]: # 每行有多少个值小于 6？
         np.sum(x < 6, axis=1)
Out[17]: array([3, 2, 3])
```

这计算了矩阵每行中小于 6 的值的数量。

如果我们想快速检查是否有任何或所有值为 `True`，我们可以使用（你猜对了）`np.any` 或 `np.all`：

```
In [18]: # 是否有任何值大于 8？
         np.any(x > 8)
Out[18]: True
```

```
In [19]: # 是否有任何值小于零？
         np.any(x < 0)
Out[19]: False
```

```
In [20]: # 是否所有值都小于 10？
         np.all(x < 10)
Out[20]: True
```

```
In [21]: # 是否所有值都等于 6？
         np.all(x == 6)
Out[21]: False
```

`np.all` 和 `np.any` 也可以沿特定轴使用。例如：

```
In [22]: # 每行中的所有值是否都小于 8？
         np.all(x < 8, axis=1)
Out[22]: array([False, False,  True])
```

这里第三行的所有元素都小于 8，而其他行则不是这样。

最后，一个快速提醒：如 第 7 章 中所述，Python 有内置的 `sum`、`any` 和 `all` 函数。这些函数的语法与 NumPy 版本不同，特别是在多维数组上使用时会失败或产生意外结果。请确保在这些示例中使用 `np.sum`、`np.any` 和 `np.all`！

##### 布尔运算符

我们已经看到如何计算，例如，所有降雨量小于 20 毫米的天数，或所有降雨量大于 10 毫米的天数。但如果我们想知道降雨量大于 10 毫米且小于 20 毫米的天数有多少呢？我们可以使用 Python 的 *位逻辑运算符* `&`、`|`、`^` 和 `~` 来实现这一点。与标准算术运算符一样，NumPy 将这些运算符重载为 ufunc，它们在（通常是布尔）数组上逐元素工作。

例如，我们可以这样处理这类复合问题：

```
In [23]: np.sum((rainfall_mm > 10) & (rainfall_mm < 20))
Out[23]: 16
```

这告诉我们有 16 天的降雨量在 10 到 20 毫米之间。

这里的括号很重要。由于运算符优先级规则，如果去掉括号，该表达式将按如下方式求值，这会导致错误：

```
rainfall_mm > (10 & rainfall_mm) < 20
```

让我们演示一个更复杂的表达式。使用德摩根定律，我们可以用不同的方式计算相同的结果：

```
In [24]: np.sum(~( (rainfall_mm <= 10) | (rainfall_mm >= 20) ))
Out[24]: 16
```

在数组上组合比较运算符和布尔运算符可以实现各种高效的逻辑运算。

下表总结了位布尔运算符及其等效的 ufunc：

| 运算符 | 等效 ufunc | 运算符 | 等效 ufunc |
| --- | --- | --- | --- |
| `&` | `np.bitwise_and` | `\|` | `np.bitwise_or` |
| `^` | `np.bitwise_xor` | `~` | `np.bitwise_not` |

使用这些工具，我们可以开始回答关于天气数据的许多问题。以下是一些将布尔运算与聚合结合时可以计算的结果示例：

```
In [25]: print("无雨天数：      ", np.sum(rainfall_mm == 0))
         print("有雨天数：      ", np.sum(rainfall_mm != 0))
         print("降雨量超过 10 毫米的天数：", np.sum(rainfall_mm > 10))
         print("降雨量小于 5 毫米的雨天：", np.sum((rainfall_mm > 0) &
                                                     (rainfall_mm < 5)))
Out[25]: 无雨天数：       221
         有雨天数：       144
         降雨量超过 10 毫米的天数： 34
         降雨量小于 5 毫米的雨天： 83
```

#### 布尔数组作为掩码

在上一节中，我们研究了直接在布尔数组上计算的聚合。一种更强大的模式是使用布尔数组作为掩码，以选择数据本身的特定子集。让我们回到之前的 `x` 数组：

```
In [26]: x
Out[26]: array([[9, 4, 0, 3],
                [8, 6, 3, 1],
                [3, 7, 4, 0]])
```

假设我们想要数组中所有小于，比如说，5 的值。我们可以很容易地获得这个条件的布尔数组，正如我们已经看到的：

```
In [27]: x < 5
Out[27]: array([[False,  True,  True,  True],
                [False, False,  True,  True],
                [ True, False,  True,  True]])
```

现在，要从数组中 *选择* 这些值，我们只需在这个布尔数组上进行索引；这被称为 *掩码* 操作：

```
In [28]: x[x < 5]
Out[28]: array([4, 0, 3, 3, 1, 3, 4, 0])
```

返回的是一个一维数组，其中填充了所有满足此条件的值；换句话说，所有在掩码数组为 `True` 的位置上的值。

然后我们可以自由地对这些值进行我们想要的操作。例如，我们可以计算一些关于西雅图降雨数据的相关统计信息：

```
In [10]: x == 3  # 等于
Out[10]: array([False, False,  True, False, False])
```

也可以对两个数组进行逐元素比较，并包含复合表达式：

```
In [11]: (2 * x) == (x ** 2)
Out[11]: array([False,  True, False, False, False])
```

与算术运算符的情况一样，比较运算符在 NumPy 中实现为 ufunc；例如，当你写 `x < 3` 时，NumPy 内部使用 `np.less(x, 3)`。比较运算符及其等效 ufunc 的总结如下：

| 运算符 | 等效 ufunc | 运算符 | 等效 ufunc |
| --- | --- | --- | --- |
| `==` | `np.equal` | `!=` | `np.not_equal` |
| `<` | `np.less` | `<=` | `np.less_equal` |
| `>` | `np.greater` | `>=` | `np.greater_equal` |

就像算术 ufunc 的情况一样，这些函数适用于任何大小和形状的数组。这里是一个二维示例：

```
In [12]: rng = np.random.default_rng(seed=1701)
         x = rng.integers(10, size=(3, 4))
         x
Out[12]: array([[9, 4, 0, 3],
                [8, 6, 3, 1],
                [3, 7, 4, 0]])
```

```
In [13]: x < 6
Out[13]: array([[False,  True,  True,  True],
                [False, False,  True,  True],
                [ True, False,  True,  True]])
```

在每种情况下，结果都是一个布尔数组，NumPy 提供了许多直接的模式来处理这些布尔结果。



#### 使用关键字 `and`/`or` 与运算符 `&`/`|`

一个常见的困惑点是关键字 `and` 和 `or` 与运算符 `&` 和 `|` 之间的区别。什么时候应该使用哪一种？

区别在于：`and` 和 `or` 对整个对象进行操作，而 `&` 和 `|` 对对象内的元素进行操作。

当你使用 `and` 或 `or` 时，相当于要求 Python 将对象视为一个单一的布尔实体。在 Python 中，所有非零整数都会被评估为 `True`。因此：

```
In [30]: bool(42), bool(0)
Out[30]: (True, False)
```

```
In [31]: bool(42 and 0)
Out[31]: False
```

```
In [32]: bool(42 or 0)
Out[32]: True
```

当你对整数使用 `&` 和 `|` 时，表达式会操作元素的位表示，将 *与* 或 *或* 应用于组成数字的各个位：

```
In [33]: bin(42)
Out[33]: '0b101010'
```

```
In [34]: bin(59)
Out[34]: '0b111011'
```

```
In [35]: bin(42 & 59)
Out[35]: '0b101010'
```

```
In [36]: bin(42 | 59)
Out[36]: '0b111011'
```

请注意，二进制表示的对应位是按顺序进行比较以产生结果的。

当你在 NumPy 中有一个布尔值数组时，这可以被视为一个位串，其中 `1 = True`，`0 = False`，而 `&` 和 `|` 的操作方式与前面的示例类似：

```
In [37]: A = np.array([1, 0, 1, 0, 1, 0], dtype=bool)
         B = np.array([1, 1, 1, 0, 1, 1], dtype=bool)
         A | B
Out[37]: array([ True,  True,  True, False,  True,  True])
```

但是，如果你对这些数组使用 `or`，它将尝试评估整个数组对象的真假，这不是一个明确的值：

```
In [38]: A or B
ValueError: The truth value of an array with more than one element is
          > ambiguous.
          a.any() or a.all()
```

类似地，在评估给定数组上的布尔表达式时，你应该使用 `|` 或 `&`，而不是 `or` 或 `and`：

```
In [39]: x = np.arange(10)
         (x > 4) & (x < 8)
Out[39]: array([False, False, False, False, False,  True,  True,  True, False,
                False])
```

尝试评估整个数组的真假将导致与我们之前看到的相同的 `ValueError`：

```
In [40]: (x > 4) and (x < 8)
ValueError: The truth value of an array with more than one element is
          > ambiguous.
          a.any() or a.all()
```

所以，请记住这一点：`and` 和 `or` 对整个对象执行单个布尔评估，而 `&` 和 `|` 对对象的内容（各个位或字节）执行多个布尔评估。对于布尔 NumPy 数组，后者几乎总是所需的操作。

### 第 10 章 花式索引

前面的章节讨论了如何使用简单索引（例如 `arr[0]`）、切片（例如 `arr[:5]`）和布尔掩码（例如 `arr[arr > 0]`）来访问和修改数组的部分内容。在本章中，我们将探讨另一种数组索引风格，称为 *花式* 或 *向量化* 索引，其中我们传递索引数组来代替单个标量。这使我们能够非常快速地访问和修改数组值的复杂子集。

#### 探索花式索引

花式索引在概念上很简单：它意味着传递一个索引数组来一次访问多个数组元素。例如，考虑以下数组：

```
In [1]: import numpy as np
        rng = np.random.default_rng(seed=1701)

        x = rng.integers(100, size=10)
        print(x)
Out[1]: [90 40  9 30 80 67 39 15 33 79]
```

假设我们想访问三个不同的元素。我们可以这样做：

```
In [2]: [x[3], x[7], x[2]]
Out[2]: [30, 15, 9]
```

或者，我们可以传递一个索引列表或数组来获得相同的结果：

```
In [3]: ind = [3, 7, 4]
        x[ind]
Out[3]: array([30, 15, 80])
```

当使用索引数组时，结果的形状反映了 *索引数组* 的形状，而不是 *被索引数组* 的形状：

```
In [4]: ind = np.array([[3, 7],
                        [4, 5]])
        x[ind]
Out[4]: array([[30, 15],
               [80, 67]])
```

花式索引也适用于多维。考虑以下数组：

```
In [5]: X = np.arange(12).reshape((3, 4))
        X
Out[5]: array([[ 0,  1,  2,  3],
               [ 4,  5,  6,  7],
               [ 8,  9, 10, 11]])
```

与标准索引一样，第一个索引指的是行，第二个指的是列：

```
In [6]: row = np.array([0, 1, 2])
        col = np.array([2, 1, 3])
        X[row, col]
Out[6]: array([ 2,  5, 11])
```

请注意，结果中的第一个值是 `X[0, 2]`，第二个是 `X[1, 1]`，第三个是 `X[2, 3]`。花式索引中的索引配对遵循第 8 章中提到的所有广播规则。因此，例如，如果我们在索引中组合一个列向量和一个行向量，我们会得到一个二维结果：

```
In [7]: X[row[:, np.newaxis], col]
Out[7]: array([[ 2,  1,  3],
               [ 6,  5,  7],
               [10,  9, 11]])
```

在这里，每个行值都与每个列向量匹配，正如我们在算术运算的广播中看到的那样。例如：

```
In [8]: row[:, np.newaxis] * col
Out[8]: array([[0, 0, 0],
               [2, 1, 3],
               [4, 2, 6]])
```

在花式索引中，始终重要的是要记住，返回值反映的是 *索引的广播形状*，而不是被索引数组的形状。

#### 组合索引

为了进行更强大的操作，花式索引可以与我们见过的其他索引方案组合。例如，给定数组 `X`：

```
In [9]: print(X)
Out[9]: [[ 0  1  2  3]
         [ 4  5  6  7]
         [ 8  9 10 11]]
```

我们可以组合花式索引和简单索引：

```
In [10]: X[2, [2, 0, 1]]
Out[10]: array([10,  8,  9])
```

我们也可以将花式索引与切片组合：

```
In [11]: X[1:, [2, 0, 1]]
Out[11]: array([[ 6,  4,  5],
                [10,  8,  9]])
```

我们还可以将花式索引与掩码组合：

```
In [12]: mask = np.array([True, False, True, False])
         X[row[:, np.newaxis], mask]
Out[12]: array([[ 0,  2],
                [ 4,  6],
                [ 8, 10]])
```

所有这些索引选项的组合，为高效访问和修改数组值提供了一套非常灵活的操作。

#### 示例：选择随机点

花式索引的一个常见用途是从矩阵中选择行的子集。例如，我们可能有一个 *N* × *D* 矩阵，表示 *D* 维空间中的 *N* 个点，例如以下从二维正态分布中抽取的点：

```
In [13]: mean = [0, 0]
         cov = [[1, 2],
                [2, 5]]
         X = rng.multivariate_normal(mean, cov, 100)
         X.shape
Out[13]: (100, 2)
```



使用我们将在第四部分中讨论的绘图工具，我们可以将这些点可视化为散点图（图 10-1）。

```
In [14]: %matplotlib inline
         import matplotlib.pyplot as plt
         plt.style.use('seaborn-whitegrid')

         plt.scatter(X[:, 0], X[:, 1]);
```

![pdsh2 1001](img/pdsh2_1001.png)

###### 图 10-1\. 正态分布的点

让我们使用花式索引来选择 20 个随机点。我们将首先选择 20 个不重复的随机索引，然后使用这些索引来选择原始数组的一部分：

```
In [15]: indices = np.random.choice(X.shape[0], 20, replace=False)
         indices
Out[15]: array([82, 84, 10, 55, 14, 33,  4, 16, 34, 92, 99, 64,  8, 76, 68, 18, 59,
                80, 87, 90])
```

```
In [16]: selection = X[indices]  # 花式索引在此处使用
         selection.shape
Out[16]: (20, 2)
```

现在，为了查看哪些点被选中，让我们在选中点的位置上绘制大圆圈（参见图 10-2）。

```
In [17]: plt.scatter(X[:, 0], X[:, 1], alpha=0.3)
         plt.scatter(selection[:, 0], selection[:, 1],
                     facecolor='none', edgecolor='black', s=200);
```

![pdsh2 1002](img/pdsh2_1002.png)

###### 图 10-2\. 点的随机选择

这种策略通常用于快速划分数据集，这在统计模型验证的训练/测试分割中（参见第 39 章）以及在回答统计问题的抽样方法中经常需要。

#### 使用花式索引修改值

正如花式索引可用于访问数组的部分内容一样，它也可用于修改数组的部分内容。例如，假设我们有一个索引数组，并希望将数组中对应的项设置为某个值：

```
In [18]: x = np.arange(10)
         i = np.array([2, 1, 8, 4])
         x[i] = 99
         print(x)
Out[18]: [ 0 99 99  3 99  5  6  7 99  9]
```

我们可以使用任何赋值类型的运算符来实现这一点。例如：

```
In [19]: x[i] -= 10
         print(x)
Out[19]: [ 0 89 89  3 89  5  6  7 89  9]
```

但是请注意，使用这些操作时，重复的索引可能会导致一些潜在的意外结果。考虑以下情况：

```
In [20]: x = np.zeros(10)
         x[[0, 0]] = [4, 6]
         print(x)
Out[20]: [6\. 0\. 0\. 0\. 0\. 0\. 0\. 0\. 0\. 0.]
```

4 去哪了？这个操作首先将`x[0] = 4`赋值，然后将`x[0] = 6`赋值。当然，结果是`x[0]`包含值 6。

这很合理，但考虑这个操作：

```
In [21]: i = [2, 3, 3, 4, 4, 4]
         x[i] += 1
         x
Out[21]: array([6., 0., 1., 1., 1., 0., 0., 0., 0., 0.])
```

你可能期望`x[3]`包含值 2，`x[4]`包含值 3，因为这是每个索引重复的次数。为什么不是这样呢？从概念上讲，这是因为`x[i] += 1`是`x[i] = x[i] + 1`的简写。`x[i] + 1`被计算，然后结果被赋值给`x`中的索引。考虑到这一点，多次发生的不是增量操作，而是赋值操作，这导致了相当不直观的结果。

那么，如果你想要另一种行为，即操作被重复执行呢？为此，你可以使用 ufunc 的`at`方法，并执行以下操作：

```
In [22]: x = np.zeros(10)
         np.add.at(x, i, 1)
         print(x)
Out[22]: [0\. 0\. 1\. 2\. 3\. 0\. 0\. 0\. 0\. 0.]
```

`at`方法在指定的索引（此处为`i`）处就地应用给定的运算符和指定的值（此处为 1）。另一个精神上类似的方法是 ufunc 的`reduceat`方法，你可以在[NumPy 文档](https://oreil.ly/7ys9D)中阅读相关内容。

#### 示例：数据分箱

你可以利用这些想法来高效地对数据进行自定义分箱计算。例如，假设我们有 100 个值，并希望快速找到它们落在哪个箱中。我们可以使用`ufunc.at`来计算，如下所示：

```
In [23]: rng = np.random.default_rng(seed=1701)
         x = rng.normal(size=100)

         # 手动计算直方图
         bins = np.linspace(-5, 5, 20)
         counts = np.zeros_like(bins)

         # 为每个 x 找到合适的箱
         i = np.searchsorted(bins, x)

         # 将这些箱中的每个加 1
         np.add.at(counts, i, 1)
```

现在，计数反映了每个箱内的点数——换句话说，就是一个直方图（参见图 10-3）。

```
In [24]: # 绘制结果
         plt.plot(bins, counts, drawstyle='steps');
```

![pdsh2 1003](img/pdsh2_1003.png)

###### 图 10-3\. 手动计算的直方图

当然，每次想绘制直方图时都这样做会很不方便。这就是为什么 Matplotlib 提供了`plt.hist`例程，它用一行代码就能完成同样的工作：

```
plt.hist(x, bins, histtype='step');
```

这个函数将创建一个与刚才所示几乎相同的图。为了计算分箱，Matplotlib 使用了`np.histogram`函数，它执行的计算与我们之前所做的非常相似。让我们在这里比较一下两者：

```
In [25]: print(f"NumPy histogram ({len(x)} points):")
         %timeit counts, edges = np.histogram(x, bins)

         print(f"Custom histogram ({len(x)} points):")
         %timeit np.add.at(counts, np.searchsorted(bins, x), 1)
Out[25]: NumPy histogram (100 points):
         33.8 µs ± 311 ns per loop (mean ± std. dev. of 7 runs, 10000 loops each)
         Custom histogram (100 points):
         17.6 µs ± 113 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
```

我们自己的一行算法比 NumPy 中优化的算法快两倍！怎么会这样呢？如果你深入研究`np.histogram`的源代码（你可以在 IPython 中输入`np.histogram??`来查看），你会发现它比我们所做的简单搜索和计数要复杂得多；这是因为 NumPy 的算法更灵活，特别是当数据点数量变大时，它被设计为具有更好的性能：

```
In [26]: x = rng.normal(size=1000000)
         print(f"NumPy histogram ({len(x)} points):")
         %timeit counts, edges = np.histogram(x, bins)

         print(f"Custom histogram ({len(x)} points):")
         %timeit np.add.at(counts, np.searchsorted(bins, x), 1)
Out[26]: NumPy histogram (1000000 points):
         84.4 ms ± 2.82 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
         Custom histogram (1000000 points):
         128 ms ± 2.04 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

这个比较表明，算法效率几乎从来不是一个简单的问题。对大数据集高效的算法并不总是小数据集的最佳选择，反之亦然（参见第 11 章）。但是，自己编写这个算法的优势在于，理解了这些基本方法后，你的潜力是无限的：你不再局限于内置例程，而是可以创建自己的方法来探索数据。在数据密集型应用中高效使用 Python 的关键不仅在于了解像`np.histogram`这样的通用便捷例程及其适用场景，还在于知道在需要更精确的行为时如何利用底层功能。

### 第 11 章\. 数组排序



到目前为止，我们主要关注的是使用 NumPy 访问和操作数组数据的工具。本章涵盖了与 NumPy 数组中值排序相关的算法。这些算法是计算机科学入门课程中的热门话题：如果你曾经上过相关课程，你可能曾做过关于*插入排序*、*选择排序*、*归并排序*、*快速排序*、*冒泡排序*以及许多许多其他排序算法的梦（或者，根据你的性情，可能是噩梦）。所有这些都是完成类似任务的手段：对列表或数组中的值进行排序。

Python 有几个用于排序列表和其他可迭代对象的内置函数和方法。`sorted`函数接受一个列表并返回其排序后的版本：

```
In [1]: L = [3, 1, 4, 1, 5, 9, 2, 6]
        sorted(L)  # returns a sorted copy
Out[1]: [1, 1, 2, 3, 4, 5, 6, 9]
```

相比之下，列表的`sort`方法会原地排序列表：

```
In [2]: L.sort()  # acts in-place and returns None
        print(L)
Out[2]: [1, 1, 2, 3, 4, 5, 6, 9]
```

Python 的排序方法非常灵活，可以处理任何可迭代对象。例如，这里我们对一个字符串进行排序：

```
In [3]: sorted('python')
Out[3]: ['h', 'n', 'o', 'p', 't', 'y']
```

这些内置的排序方法很方便，但如前所述，Python 值的动态性意味着它们的性能不如专门为数字均匀数组设计的例程。这就是 NumPy 排序例程的用武之地。

#### NumPy 中的快速排序：`np.sort`和`np.argsort`

`np.sort`函数类似于 Python 内置的`sorted`函数，它将高效地返回数组的排序副本：

```
In [4]: import numpy as np

        x = np.array([2, 1, 4, 3, 5])
        np.sort(x)
Out[4]: array([1, 2, 3, 4, 5])
```

类似于 Python 列表的`sort`方法，你也可以使用数组的`sort`方法对数组进行原地排序：

```
In [5]: x.sort()
        print(x)
Out[5]: [1 2 3 4 5]
```

一个相关的函数是`argsort`，它返回的是排序后元素的*索引*：

```
In [6]: x = np.array([2, 1, 4, 3, 5])
        i = np.argsort(x)
        print(i)
Out[6]: [1 0 3 2 4]
```

这个结果的第一个元素给出了最小元素的索引，第二个值给出了第二小元素的索引，依此类推。如果需要，这些索引随后可以（通过花式索引）用于构建排序后的数组：

```
In [7]: x[i]
Out[7]: array([1, 2, 3, 4, 5])
```

你将在本章后面看到`argsort`的一个应用。

#### 沿行或列排序

NumPy 排序算法的一个有用特性是能够使用`axis`参数沿多维数组的特定行或列进行排序。例如：

```
In [8]: rng = np.random.default_rng(seed=42)
        X = rng.integers(0, 10, (4, 6))
        print(X)
Out[8]: [[0 7 6 4 4 8]
         [0 6 2 0 5 9]
         [7 7 7 7 5 1]
         [8 4 5 3 1 9]]
```

```
In [9]: # sort each column of X
        np.sort(X, axis=0)
Out[9]: array([[0, 4, 2, 0, 1, 1],
               [0, 6, 5, 3, 4, 8],
               [7, 7, 6, 4, 5, 9],
               [8, 7, 7, 7, 5, 9]])
```

```
In [10]: # sort each row of X
         np.sort(X, axis=1)
Out[10]: array([[0, 4, 4, 6, 7, 8],
                [0, 0, 2, 5, 6, 9],
                [1, 5, 7, 7, 7, 7],
                [1, 3, 4, 5, 8, 9]])
```

请记住，这会将每一行或每一列视为一个独立的数组，行或列值之间的任何关系都将丢失！

#### 部分排序：分区

有时我们并不关心对整个数组进行排序，而只是想找到数组中*k*个最小的值。NumPy 通过`np.partition`函数实现了这一点。`np.partition`接受一个数组和一个数字*k*；结果是一个新数组，其中最小的*k*个值位于分区的左侧，其余值位于右侧：

```
In [11]: x = np.array([7, 2, 3, 1, 6, 5, 4])
         np.partition(x, 3)
Out[11]: array([2, 1, 3, 4, 6, 5, 7])
```

请注意，结果数组中的前三个值是数组中最小的三个，其余数组位置包含剩余的值。在两个分区内部，元素的顺序是任意的。

类似于排序，我们可以沿多维数组的任意轴进行分区：

```
In [12]: np.partition(X, 2, axis=1)
Out[12]: array([[0, 4, 4, 7, 6, 8],
                [0, 0, 2, 6, 5, 9],
                [1, 5, 7, 7, 7, 7],
                [1, 3, 4, 5, 8, 9]])
```

结果是一个数组，其中每一行的前两个位置包含该行的最小值，其余值填充剩余的位置。

最后，正如存在一个计算排序索引的`np.argsort`函数一样，也存在一个计算分区索引的`np.argpartition`函数。我们将在下一节中看到这两者的实际应用。

#### 示例：k-近邻

让我们快速看看如何使用`argsort`函数沿多个轴来找到一组点中每个点的最近邻。我们将从在二维平面上创建 10 个随机点开始。按照标准惯例，我们将这些点排列成一个 10 × 2 的数组：

```
In [13]: X = rng.random((10, 2))
```

为了了解这些点的样子，让我们生成一个快速的散点图（参见图 11-1）。

```
In [14]: %matplotlib inline
         import matplotlib.pyplot as plt
         plt.style.use('seaborn-whitegrid')
         plt.scatter(X[:, 0], X[:, 1], s=100);
```

![pdsh2 1101](img/pdsh2_1101.png)

###### 图 11-1\. k-近邻示例中点的可视化

现在我们将计算每对点之间的距离。回想一下，两点之间的平方距离是每个维度上差值的平方和；使用 NumPy 提供的高效广播（第 8 章）和聚合（第 7 章）例程，我们可以在一行代码中计算出平方距离矩阵：

```
In [15]: dist_sq = np.sum((X[:, np.newaxis] - X[np.newaxis, :]) ** 2, axis=-1)
```

这个操作包含了很多内容，如果你不熟悉 NumPy 的广播规则，可能会有点困惑。当你遇到这样的代码时，将其分解为各个组成部分步骤会很有用：

```
In [16]: # for each pair of points, compute differences in their coordinates
         differences = X[:, np.newaxis] - X[np.newaxis, :]
         differences.shape
Out[16]: (10, 10, 2)
```

```
In [17]: # square the coordinate differences
         sq_differences = differences ** 2
         sq_differences.shape
Out[17]: (10, 10, 2)
```

```
In [18]: # sum the coordinate differences to get the squared distance
         dist_sq = sq_differences.sum(-1)
         dist_sq.shape
Out[18]: (10, 10)
```

作为对我们逻辑的快速检查，我们应该看到这个矩阵的对角线（即每个点与其自身之间的距离集合）全部为零：

```
In [19]: dist_sq.diagonal()
Out[19]: array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0.])
```

有了成对的平方距离，我们现在可以使用`np.argsort`沿每一行进行排序。最左边的列将给出最近邻的索引：

```
In [20]: nearest = np.argsort(dist_sq, axis=1)
         print(nearest)
Out[20]: [[0 9 3 5 4 8 1 6 2 7]
          [1 7 2 6 4 8 3 0 9 5]
          [2 7 1 6 4 3 8 0 9 5]
          [3 0 4 5 9 6 1 2 8 7]
          [4 6 3 1 2 7 0 5 9 8]
          [5 9 3 0 4 6 8 1 2 7]
          [6 4 2 1 7 3 0 5 9 8]
          [7 2 1 6 4 3 8 0 9 5]
          [8 0 1 9 3 4 7 2 6 5]
          [9 0 5 3 4 8 6 1 2 7]]
```

请注意，第一列按顺序给出了数字 0 到 9：这是因为每个点的最近邻是其自身，正如我们所预期的那样。



通过在这里使用完全排序，我们实际上在这个案例中做了超出必要的工作。如果我们仅仅对最近的 *k* 个邻居感兴趣，我们所需要做的就是对每一行进行分区，使得最小的 *k* + 1 个平方距离排在前面，而较大的距离填充数组的剩余位置。我们可以使用 `np.argpartition` 函数来实现这一点：

```
In [21]: K = 2
         nearest_partition = np.argpartition(dist_sq, K + 1, axis=1)
```

为了可视化这个邻居网络，让我们快速绘制这些点，并画出从每个点到其两个最近邻居的连接线（参见 图 11-2）。

```
In [22]: plt.scatter(X[:, 0], X[:, 1], s=100)

         # 从每个点画线到其两个最近的邻居
         K = 2

         for i in range(X.shape[0]):
             for j in nearest_partition[i, :K+1]:
                 # 从 X[i] 画一条线到 X[j]
                 # 使用一些 zip 技巧来实现：
                 plt.plot(*zip(X[j], X[i]), color='black')
```

![pdsh2 1102](img/pdsh2_1102.png)

###### 图 11-2\. 每个点的最近邻可视化

图中的每个点都画有连接到其两个最近邻居的线。乍一看，有些点似乎有超过两条线从它们延伸出来，这可能显得奇怪：这是由于这样一个事实，即如果点 A 是点 B 的两个最近邻居之一，这并不一定意味着点 B 是点 A 的两个最近邻居之一。

尽管这种方法的广播和逐行排序可能看起来不如编写一个循环那么直接，但事实证明，这是在 Python 中操作此类数据的一种非常高效的方式。你可能会想通过手动循环遍历数据并单独对每组邻居进行排序来执行相同类型的操作，但这几乎肯定会导致比我们使用的向量化版本更慢的算法。这种方法的美妙之处在于，它以一种与输入数据大小无关的方式编写：我们可以同样轻松地计算任意数量维度中 100 个或 1,000,000 个点之间的邻居，而代码看起来是一样的。

最后，我要指出，当进行非常大规模的最近邻搜索时，存在基于树和/或近似的算法，其扩展性可以达到 𝒪[*N*log *N*] 或更好，而不是暴力算法的 𝒪[*N*²]。其中一个例子是 KD-Tree，[在 Scikit-Learn 中实现](https://oreil.ly/lUFb8)。

### 第 12 章\. 结构化数据：NumPy 的结构化数组

虽然我们的数据通常可以由同质值数组很好地表示，但有时情况并非如此。本章演示了 NumPy 的 *结构化数组* 和 *记录数组* 的使用，它们为复合、异构数据提供了高效的存储。虽然这里展示的模式对于简单操作很有用，但像这样的场景通常适合使用 Pandas `DataFrame`，我们将在 第三部分 中探讨。

```
In [1]: import numpy as np
```

假设我们有关于若干人的几类数据（例如，姓名、年龄和体重），我们希望将这些值存储起来以在 Python 程序中使用。可以将它们存储在三个单独的数组中：

```
In [2]: name = ['Alice', 'Bob', 'Cathy', 'Doug']
        age = [25, 45, 37, 19]
        weight = [55.0, 85.5, 68.0, 61.5]
```

但这有点笨拙。这里没有任何东西告诉我们这三个数组是相关的；NumPy 的结构化数组允许我们更自然地做到这一点，使用一个单一的结构来存储所有这些数据。

回想一下，我们之前使用像这样的表达式创建了一个简单的数组：

```
In [3]: x = np.zeros(4, dtype=int)
```

我们可以类似地使用复合数据类型规范创建一个结构化数组：

```
In [4]: # 为结构化数组使用复合数据类型
        data = np.zeros(4, dtype={'names':('name', 'age', 'weight'),
                                  'formats':('U10', 'i4', 'f8')})
        print(data.dtype)
Out[4]: [('name', '<U10'), ('age', '<i4'), ('weight', '<f8')]
```

这里 `'U10'` 转换为“最大长度为 10 的 Unicode 字符串”，`'i4'` 转换为“4 字节（即 32 位）整数”，`'f8'` 转换为“8 字节（即 64 位）浮点数”。我们将在下一节讨论这些类型代码的其他选项。

现在我们已经创建了一个空的容器数组，我们可以用我们的值列表填充数组：

```
In [5]: data['name'] = name
        data['age'] = age
        data['weight'] = weight
        print(data)
Out[5]: [('Alice', 25, 55\. ) ('Bob', 45, 85.5) ('Cathy', 37, 68\. )
         ('Doug', 19, 61.5)]
```

正如我们所希望的，数据现在方便地排列在一个结构化数组中。

结构化数组的便利之处在于我们现在可以通过索引或名称来引用值：

```
In [6]: # 获取所有姓名
        data['name']
Out[6]: array(['Alice', 'Bob', 'Cathy', 'Doug'], dtype='<U10')
```

```
In [7]: # 获取第一行数据
        data[0]
Out[7]: ('Alice', 25, 55.)
```

```
In [8]: # 从最后一行获取姓名
        data[-1]['name']
Out[8]: 'Doug'
```

使用布尔掩码，我们甚至可以做一些更复杂的操作，例如按年龄过滤：

```
In [9]: # 获取年龄在 30 岁以下的姓名
        data[data['age'] < 30]['name']
Out[9]: array(['Alice', 'Doug'], dtype='<U10')
```

如果你想做任何比这些更复杂的操作，你可能应该考虑使用 Pandas 包，这将在 第四部分 中介绍。正如你将看到的，Pandas 提供了一个 `DataFrame` 对象，这是一个建立在 NumPy 数组之上的结构，它提供了各种有用的数据操作功能，类似于你在这里看到的，以及更多、更多。

#### 探索结构化数组的创建

结构化数组的数据类型可以通过多种方式指定。早些时候，我们看到了字典方法：

```
In [10]: np.dtype({'names':('name', 'age', 'weight'),
                   'formats':('U10', 'i4', 'f8')})
Out[10]: dtype([('name', '<U10'), ('age', '<i4'), ('weight', '<f8')])
```

为了清晰起见，数值类型可以使用 Python 类型或 NumPy `dtype` 来指定：

```
In [11]: np.dtype({'names':('name', 'age', 'weight'),
                   'formats':((np.str_, 10), int, np.float32)})
Out[11]: dtype([('name', '<U10'), ('age', '<i8'), ('weight', '<f4')])
```

复合类型也可以指定为元组列表：

```
In [12]: np.dtype([('name', 'S10'), ('age', 'i4'), ('weight', 'f8')])
Out[12]: dtype([('name', 'S10'), ('age', '<i4'), ('weight', '<f8')])
```

如果你不关心类型的名称，你可以只在逗号分隔的字符串中指定类型：

```
In [13]: np.dtype('S10,i4,f8')
Out[13]: dtype([('f0', 'S10'), ('f1', '<i4'), ('f2', '<f8')])
```

缩短的字符串格式代码可能不是立即直观的，但它们建立在简单的原则之上。第一个（可选）字符 `<` 或 `>` 分别表示“小端序”或“大端序”，并指定了有效位的排序约定。下一个字符指定数据的类型：字符、字节、整数、浮点数等（参见 表 12-1）。最后一个或多个字符表示对象的大小（以字节为单位）。

表 12-1\. NumPy 数据类型

| 字符 | 描述 | 示例 |
| --- | --- | --- |
| `'b'` | 字节 | `np.dtype('b')` |
| `'i'` | 有符号整数 | `np.dtype('i4') == np.int32` |
| `'u'` | 无符号整数 | `np.dtype('u1') == np.uint8` |
| `'f'` | 浮点数 | `np.dtype('f8') == np.int64` |
| `'c'` | 复数浮点数 | `np.dtype('c16') == np.complex128` |
| `'S'`, `'a'` | 字符串 | `np.dtype('S5')` |
| `'U'` | Unicode 字符串 | `np.dtype('U') == np.str_` |
| `'V'` | 原始数据（void） | `np.dtype('V') == np.void` |

#### 更高级的复合类型



甚至可以定义更高级的复合类型。例如，你可以创建一个类型，其中每个元素包含一个值的数组或矩阵。这里，我们将创建一个数据类型，其`mat`组件由一个 3 × 3 的浮点矩阵组成：

```
In [14]: tp = np.dtype([('id', 'i8'), ('mat', 'f8', (3, 3))])
         X = np.zeros(1, dtype=tp)
         print(X[0])
         print(X['mat'][0])
Out[14]: (0, [[0., 0., 0.], [0., 0., 0.], [0., 0., 0.]])
         [[0\. 0\. 0.]
          [0\. 0\. 0.]
          [0\. 0\. 0.]]
```

现在，`X`数组中的每个元素都包含一个`id`和一个 3 × 3 的矩阵。为什么你会使用这种结构，而不是简单的多维数组，或者 Python 字典呢？一个原因是，这个 NumPy `dtype`直接映射到 C 结构定义，因此包含数组内容的缓冲区可以在适当编写的 C 程序中直接访问。如果你发现自己正在为处理结构化数据的遗留 C 或 Fortran 库编写 Python 接口，那么结构化数组可以提供一个强大的接口。

#### 记录数组：结构化数组的变体

NumPy 还提供了记录数组（`np.recarray`类的实例），它们与刚才描述的结构化数组几乎完全相同，但有一个额外的功能：字段可以作为属性而不是字典键来访问。回想一下，我们之前通过以下方式访问示例数据集中的年龄：

```
In [15]: data['age']
Out[15]: array([25, 45, 37, 19], dtype=int32)
```

如果我们改为将数据视为记录数组，我们可以用更少的按键来访问它：

```
In [16]: data_rec = data.view(np.recarray)
         data_rec.age
Out[16]: array([25, 45, 37, 19], dtype=int32)
```

缺点是，对于记录数组，访问字段时会有一些额外的开销，即使使用相同的语法也是如此：

```
In [17]: %timeit data['age']
         %timeit data_rec['age']
         %timeit data_rec.age
Out[17]: 121 ns ± 1.4 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
         2.41 µs ± 15.7 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
         3.98 µs ± 20.5 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
```

更方便的表示法是否值得这点（轻微的）开销，将取决于你自己的应用。

#### 转向 Pandas

本章关于结构化和记录数组的内容特意安排在本书这部分的末尾，因为它很好地引出了我们将要介绍的下一个包：Pandas。结构化数组在某些情况下会派上用场，例如当你使用 NumPy 数组映射到 C、Fortran 或其他语言的二进制数据格式时。但对于日常的结构化数据使用，Pandas 包是一个好得多的选择；我们将在接下来的章节中深入探讨它。

## 第三部分：使用 Pandas 进行数据操作

在第二部分中，我们深入探讨了 NumPy 及其`ndarray`对象，它使得在 Python 中能够高效地存储和操作密集的类型化数组。在这里，我们将基于这些知识，深入研究 Pandas 库提供的数据结构。Pandas 是一个建立在 NumPy 之上的较新的包，它提供了`DataFrame`的高效实现。`DataFrame`本质上是带有附加行和列标签的多维数组，通常具有异构类型和/或缺失数据。除了为带标签的数据提供方便的存储接口外，Pandas 还实现了许多强大的数据操作，这些操作对于数据库框架和电子表格程序的用户来说都很熟悉。

正如我们所看到的，NumPy 的`ndarray`数据结构为数值计算任务中常见的干净、组织良好的数据类型提供了基本功能。虽然它很好地实现了这一目的，但当我们需要更大的灵活性（例如，为数据附加标签、处理缺失数据等）以及尝试那些不能很好地映射到逐元素广播的操作（例如，分组、透视等）时，它的局限性就变得明显了，而这些操作都是分析我们周围世界中以多种形式存在的、结构不那么规整的数据的重要组成部分。Pandas，特别是它的`Series`和`DataFrame`对象，建立在 NumPy 数组结构之上，并为这些占据数据科学家大部分时间的“数据整理”任务提供了高效的访问方式。

在本书的这一部分，我们将重点介绍有效使用`Series`、`DataFrame`和相关结构的机制。我们将在适当的时候使用来自真实数据集的示例，但这些示例不一定是重点。

###### 注意

在你的系统上安装 Pandas 需要 NumPy，如果你从源代码构建该库，你将需要适当的工具来编译 Pandas 所基于的 C 和 Cython 源代码。有关安装过程的详细信息可以在[Pandas 文档](http://pandas.pydata.org)中找到。如果你遵循了前言中概述的建议并使用了 Anaconda 发行版，那么你已经安装了 Pandas。

一旦安装了 Pandas，你可以导入它并检查版本；以下是本书使用的版本：

```
In [1]: import pandas
        pandas.__version__
Out[1]: '1.3.5'
```

就像我们通常以别名`np`导入 NumPy 一样，我们将以别名`pd`导入 Pandas：

```
In [2]: import pandas as pd
```

这种导入约定将在本书的剩余部分中使用。

### 第 13 章：介绍 Pandas 对象

在非常基础的层面上，Pandas 对象可以被视为 NumPy 结构化数组的增强版本，其中行和列是用标签而不是简单的整数索引来标识的。正如我们将在本章中看到的，Pandas 在基本数据结构之上提供了大量有用的工具、方法和功能，但接下来的几乎所有内容都需要理解这些结构是什么。因此，在我们进一步深入之前，让我们先看看这三个基本的 Pandas 数据结构：`Series`、`DataFrame`和`Index`。

我们将以标准的 NumPy 和 Pandas 导入开始我们的代码会话：

```
In [1]: import numpy as np
        import pandas as pd
```

#### Pandas Series 对象

Pandas `Series`是一个带索引的一维数据数组。它可以如下从列表或数组创建：

```
In [2]: data = pd.Series([0.25, 0.5, 0.75, 1.0])
        data
Out[2]: 0    0.25
        1    0.50
        2    0.75
        3    1.00
        dtype: float64
```

`Series`将一系列值与一个显式的索引序列结合起来，我们可以通过`values`和`index`属性来访问它们。`values`就是一个熟悉的 NumPy 数组：

```
In [3]: data.values
Out[3]: array([0.25, 0.5 , 0.75, 1\.  ])
```

`index`是一个`pd.Index`类型的类数组对象，我们稍后会更详细地讨论它：

```
In [4]: data.index
Out[4]: RangeIndex(start=0, stop=4, step=1)
```

与 NumPy 数组类似，可以通过熟悉的 Python 方括号表示法通过关联的索引访问数据：

```
In [5]: data[1]
Out[5]: 0.5
```

```
In [6]: data[1:3]
Out[6]: 1    0.50
        2    0.75
        dtype: float64
```

然而，正如我们将看到的，Pandas `Series`比它所模拟的一维 NumPy 数组要通用和灵活得多。

##### Series 作为通用的 NumPy 数组

从我们目前所看到的，`Series`对象可能看起来基本上可以与一维 NumPy 数组互换。本质的区别在于，NumPy 数组有一个*隐式定义*的整数索引用于访问值，而 Pandas `Series`有一个与值相关联的*显式定义*的索引。



这种显式的索引定义赋予了`Series`对象额外的能力。例如，索引不必是整数，而可以由任何所需类型的值组成。因此，如果我们愿意，可以使用字符串作为索引：

```
In [7]: data = pd.Series([0.25, 0.5, 0.75, 1.0],
                         index=['a', 'b', 'c', 'd'])
        data
Out[7]: a    0.25
        b    0.50
        c    0.75
        d    1.00
        dtype: float64
```

而数据项的访问也如预期般工作：

```
In [8]: data['b']
Out[8]: 0.5
```

我们甚至可以使用不连续或非顺序的索引：

```
In [9]: data = pd.Series([0.25, 0.5, 0.75, 1.0],
                         index=[2, 5, 3, 7])
        data
Out[9]: 2    0.25
        5    0.50
        3    0.75
        7    1.00
        dtype: float64
```

```
In [10]: data[5]
Out[10]: 0.5
```

##### Series 作为特化的字典

这样，你可以将 Pandas 的 `Series` 看作是 Python 字典的一种特化形式。字典是一种将任意键映射到一组任意值的结构，而 `Series` 则是一种将类型化的键映射到一组类型化的值的结构。这种类型化很重要：正如 NumPy 数组背后的类型特定编译代码使其在某些操作上比 Python 列表更高效一样，Pandas `Series` 的类型信息也使其在某些操作上比 Python 字典更高效。

通过直接从 Python 字典构建 `Series` 对象，`Series` 与字典的类比可以变得更加清晰，这里使用的是根据 2020 年人口普查得出的美国人口最多的五个州：

```
In [11]: population_dict = {'California': 39538223, 'Texas': 29145505,
                            'Florida': 21538187, 'New York': 20201249,
                            'Pennsylvania': 13002700}
         population = pd.Series(population_dict)
         population
Out[11]: California      39538223
         Texas           29145505
         Florida         21538187
         New York        20201249
         Pennsylvania    13002700
         dtype: int64
```

由此，可以执行典型的字典风格的数据项访问：

```
In [12]: population['California']
Out[12]: 39538223
```

然而，与字典不同的是，`Series` 还支持数组风格的操作，例如切片：

```
In [13]: population['California':'Florida']
Out[13]: California    39538223
         Texas         29145505
         Florida       21538187
         dtype: int64
```

我们将在第 14 章讨论 Pandas 索引和切片的一些特殊之处。

##### 构造 Series 对象

我们已经看到了几种从头构建 Pandas `Series` 的方法。它们都是以下形式的某种版本：

```
pd.Series(data, index=index)
```

其中 `index` 是一个可选参数，`data` 可以是多种实体之一。

例如，`data` 可以是一个列表或 NumPy 数组，在这种情况下 `index` 默认为整数序列：

```
In [14]: pd.Series([2, 4, 6])
Out[14]: 0    2
         1    4
         2    6
         dtype: int64
```

或者 `data` 可以是一个标量，它会被重复以填充指定的索引：

```
In [15]: pd.Series(5, index=[100, 200, 300])
Out[15]: 100    5
         200    5
         300    5
         dtype: int64
```

或者它可以是一个字典，在这种情况下 `index` 默认为字典的键：

```
In [16]: pd.Series({2:'a', 1:'b', 3:'c'})
Out[16]: 2    a
         1    b
         3    c
         dtype: object
```

在每种情况下，都可以显式设置索引以控制顺序或使用的键子集：

```
In [17]: pd.Series({2:'a', 1:'b', 3:'c'}, index=[1, 2])
Out[17]: 1    b
         2    a
         dtype: object
```

#### Pandas DataFrame 对象

Pandas 中下一个基本结构是 `DataFrame`。与上一节讨论的 `Series` 对象类似，`DataFrame` 可以被视为 NumPy 数组的泛化，或者是 Python 字典的特化。我们现在将从这两个角度来审视它。

##### DataFrame 作为泛化的 NumPy 数组

如果 `Series` 是带有显式索引的一维数组的类比，那么 `DataFrame` 就是带有显式行和列索引的二维数组的类比。正如你可能将二维数组视为对齐的一维列的有序序列一样，你也可以将 `DataFrame` 视为一系列对齐的 `Series` 对象。这里，“对齐”意味着它们共享相同的索引。

为了演示这一点，让我们首先构建一个新的 `Series`，列出上一节讨论的五个州的面积（单位：平方公里）：

```
In [18]: area_dict = {'California': 423967, 'Texas': 695662, 'Florida': 170312,
                      'New York': 141297, 'Pennsylvania': 119280}
         area = pd.Series(area_dict)
         area
Out[18]: California      423967
         Texas           695662
         Florida         170312
         New York        141297
         Pennsylvania    119280
         dtype: int64
```

现在我们有了这个以及之前的 `population` Series，我们可以使用字典来构建一个包含这些信息的单一二维对象：

```
In [19]: states = pd.DataFrame({'population': population,
                                'area': area})
         states
Out[19]:               population    area
         California      39538223  423967
         Texas           29145505  695662
         Florida         21538187  170312
         New York        20201249  141297
         Pennsylvania    13002700  119280
```

与 `Series` 对象一样，`DataFrame` 有一个 `index` 属性，可以访问索引标签：

```
In [20]: states.index
Out[20]: Index(['California', 'Texas', 'Florida', 'New York', 'Pennsylvania'],
          > dtype='object')
```

此外，`DataFrame` 有一个 `columns` 属性，它是一个包含列标签的 `Index` 对象：

```
In [21]: states.columns
Out[21]: Index(['population', 'area'], dtype='object')
```

因此，`DataFrame` 可以被视为二维 NumPy 数组的泛化，其中行和列都有一个泛化的索引用于访问数据。

##### DataFrame 作为特化的字典

同样，我们也可以将 `DataFrame` 视为字典的特化。字典将键映射到值，而 `DataFrame` 将列名映射到列数据的 `Series`。例如，请求 `'area'` 属性会返回包含我们之前看到的面积的 `Series` 对象：

```
In [22]: states['area']
Out[22]: California      423967
         Texas           695662
         Florida         170312
         New York        141297
         Pennsylvania    119280
         Name: area, dtype: int64
```

注意这里可能引起混淆的一点：在二维 NumPy 数组中，`data[0]` 将返回第一*行*。对于 `DataFrame`，`data['col0']` 将返回第一*列*。因此，将 `DataFrame` 视为泛化的字典可能比视为泛化的数组更好，尽管这两种看待情况的方式都很有用。我们将在第 14 章探讨更灵活的 `DataFrame` 索引方法。

##### 构造 DataFrame 对象

Pandas `DataFrame` 可以通过多种方式构造。这里我们将探讨几个例子。

###### 从单个 Series 对象

`DataFrame` 是 `Series` 对象的集合，单列 `DataFrame` 可以从单个 `Series` 构造：

```
In [23]: pd.DataFrame(population, columns=['population'])
Out[23]:              population
           California   39538223
                Texas   29145505
              Florida   21538187
             New York   20201249
         Pennsylvania   13002700
```

###### 从字典列表

任何字典列表都可以转换为 `DataFrame`。我们将使用一个简单的列表推导式来创建一些数据：



```
In [24]: data = [{'a': i, 'b': 2 * i}
                 for i in range(3)]
         pd.DataFrame(data)
Out[24]:    a  b
         0  0  0
         1  1  2
         2  2  4
```

即使字典中缺少某些键，Pandas 也会用 `NaN` 值（即“非数字”；参见第 16 章）来填充它们：

```
In [25]: pd.DataFrame([{'a': 1, 'b': 2}, {'b': 3, 'c': 4}])
Out[25]:      a  b    c
         0  1.0  2  NaN
         1  NaN  3  4.0
```

###### 从 Series 对象的字典构建

正如我们之前看到的，`DataFrame` 也可以从 `Series` 对象的字典构建：

```
In [26]: pd.DataFrame({'population': population,
                       'area': area})
Out[26]:               population    area
         California      39538223  423967
         Texas           29145505  695662
         Florida         21538187  170312
         New York        20201249  141297
         Pennsylvania    13002700  119280
```

###### 从二维 NumPy 数组构建

给定一个二维数据数组，我们可以创建一个具有任何指定列名和索引名的 `DataFrame`。如果省略，将为每个使用整数索引：

```
In [27]: pd.DataFrame(np.random.rand(3, 2),
                      columns=['foo', 'bar'],
                      index=['a', 'b', 'c'])
Out[27]:         foo       bar
         a  0.471098  0.317396
         b  0.614766  0.305971
         c  0.533596  0.512377
```

###### 从 NumPy 结构化数组构建

我们在第 12 章中介绍了结构化数组。Pandas `DataFrame` 的操作方式与结构化数组非常相似，并且可以直接从结构化数组创建：

```
In [28]: A = np.zeros(3, dtype=[('A', 'i8'), ('B', 'f8')])
         A
Out[28]: array([(0, 0.), (0, 0.), (0, 0.)], dtype=[('A', '<i8'), ('B', '<f8')])
```

```
In [29]: pd.DataFrame(A)
Out[29]:    A    B
         0  0  0.0
         1  0  0.0
         2  0  0.0
```

#### Pandas 索引对象

正如你所看到的，`Series` 和 `DataFrame` 对象都包含一个显式的 *索引*，让你可以引用和修改数据。这个 `Index` 对象本身就是一个有趣的结构，它可以被视为一个 *不可变数组* 或一个 *有序集合*（技术上是一个多重集，因为 `Index` 对象可能包含重复值）。这些视角在 `Index` 对象可用的操作方面有一些有趣的含义。作为一个简单的例子，让我们从一个整数列表构建一个 `Index`：

```
In [30]: ind = pd.Index([2, 3, 5, 7, 11])
         ind
Out[30]: Int64Index([2, 3, 5, 7, 11], dtype='int64')
```

##### 索引作为不可变数组

`Index` 在许多方面的操作类似于数组。例如，我们可以使用标准的 Python 索引表示法来检索值或切片：

```
In [31]: ind[1]
Out[31]: 3
```

```
In [32]: ind[::2]
Out[32]: Int64Index([2, 5, 11], dtype='int64')
```

`Index` 对象还具有许多从 NumPy 数组中熟悉的属性：

```
In [33]: print(ind.size, ind.shape, ind.ndim, ind.dtype)
Out[33]: 5 (5,) 1 int64
```

`Index` 对象和 NumPy 数组之间的一个区别是索引是不可变的——也就是说，它们不能通过正常方式修改：

```
In [34]: ind[1] = 0
TypeError: Index does not support mutable operations
```

这种不可变性使得在多个 `DataFrame` 和数组之间共享索引更加安全，而不会因无意中修改索引而产生副作用。

##### 索引作为有序集合

Pandas 对象旨在促进跨数据集的连接等操作，这些操作依赖于集合算术的许多方面。`Index` 对象遵循 Python 内置 `set` 数据结构使用的许多约定，因此可以以熟悉的方式计算并集、交集、差集和其他组合：

```
In [35]: indA = pd.Index([1, 3, 5, 7, 9])
         indB = pd.Index([2, 3, 5, 7, 11])
```

```
In [36]: indA.intersection(indB)
Out[36]: Int64Index([3, 5, 7], dtype='int64')
```

```
In [37]: indA.union(indB)
Out[37]: Int64Index([1, 2, 3, 5, 7, 9, 11], dtype='int64')
```

```
In [38]: indA.symmetric_difference(indB)
Out[38]: Int64Index([1, 2, 9, 11], dtype='int64')
```

### 第 14 章 数据索引与选择

在第二部分中，我们详细研究了访问、设置和修改 NumPy 数组中值的方法和工具。这些包括索引（例如 `arr[2, 1]`）、切片（例如 `arr[:, 1:5]`）、掩码（例如 `arr[arr > 0]`）、花式索引（例如 `arr[0, [1, 5]]`）以及它们的组合（例如 `arr[:, [1, 5]]`）。在这里，我们将研究在 Pandas `Series` 和 `DataFrame` 对象中访问和修改值的类似方法。如果你使用过 NumPy 模式，Pandas 中的相应模式会感觉非常熟悉，尽管有一些需要注意的怪癖。

我们将从一维 `Series` 对象的简单情况开始，然后转向更复杂的二维 `DataFrame` 对象。

#### Series 中的数据选择

正如你在上一章中看到的，`Series` 对象在许多方面表现得像一维 NumPy 数组，在许多方面又像标准的 Python 字典。如果你记住这两个重叠的类比，将有助于你理解这些数组中的数据索引和选择模式。

##### Series 作为字典

与字典一样，`Series` 对象提供从键集合到值集合的映射：

```
In [1]: import pandas as pd
        data = pd.Series([0.25, 0.5, 0.75, 1.0],
                         index=['a', 'b', 'c', 'd'])
        data
Out[1]: a    0.25
        b    0.50
        c    0.75
        d    1.00
        dtype: float64
```

```
In [2]: data['b']
Out[2]: 0.5
```

我们还可以使用类似字典的 Python 表达式和方法来检查键/索引和值：

```
In [3]: 'a' in data
Out[3]: True
```

```
In [4]: data.keys()
Out[4]: Index(['a', 'b', 'c', 'd'], dtype='object')
```

```
In [5]: list(data.items())
Out[5]: [('a', 0.25), ('b', 0.5), ('c', 0.75), ('d', 1.0)]
```

`Series` 对象也可以使用类似字典的语法进行修改。就像你可以通过赋值给新键来扩展字典一样，你可以通过赋值给新的索引值来扩展 `Series`：

```
In [6]: data['e'] = 1.25
        data
Out[6]: a    0.25
        b    0.50
        c    0.75
        d    1.00
        e    1.25
        dtype: float64
```

这种对象的易变性是一个方便的特性：在底层，Pandas 正在对可能需要发生的内存布局和数据复制做出决策，而用户通常不需要担心这些问题。

##### Series 作为一维数组

`Series` 建立在这种类似字典的接口之上，并通过与 NumPy 数组相同的基本机制提供数组风格的项选择——即切片、掩码和花式索引。示例如下：

```
In [7]: # 通过显式索引切片
        data['a':'c']
Out[7]: a    0.25
        b    0.50
        c    0.75
        dtype: float64
```

```
In [8]: # 通过隐式整数索引切片
        data[0:2]
Out[8]: a    0.25
        b    0.50
        dtype: float64
```

```
In [9]: # 掩码
        data[(data > 0.3) & (data < 0.8)]
Out[9]: b    0.50
        c    0.75
        dtype: float64
```

```
In [10]: # 花式索引
         data[['a', 'e']]
Out[10]: a    0.25
         e    1.25
         dtype: float64
```

其中，切片可能是最令人困惑的来源。请注意，当使用显式索引切片（例如 `data['a':'c']`）时，最终索引 *包含* 在切片中，而当使用隐式索引切片（例如 `data[0:2]`）时，最终索引 *不包含* 在切片中。

##### 索引器：loc 和 iloc

如果你的 `Series` 具有显式的整数索引，像 `data[1]` 这样的索引操作将使用显式索引，而像 `data[1:3]` 这样的切片操作将使用隐式的 Python 风格索引：



在 [11]: data = pd.Series(['a', 'b', 'c'], index=[1, 3, 5])
         data
Out[11]: 1    a
         3    b
         5    c
         dtype: object

在 [12]: # 索引时使用显式索引
         data[1]
Out[12]: 'a'

在 [13]: # 切片时使用隐式索引
         data[1:3]
Out[13]: 3    b
         5    c
         dtype: object

由于整数索引存在这种潜在的混淆，Pandas 提供了一些特殊的 *索引器* 属性，它们明确地暴露了某些索引方案。这些不是功能方法，而是向 `Series` 中的数据暴露特定切片接口的属性。

首先，`loc` 属性允许始终引用显式索引的索引和切片：

在 [14]: data.loc[1]
Out[14]: 'a'

在 [15]: data.loc[1:3]
Out[15]: 1    a
         3    b
         dtype: object

`iloc` 属性允许始终引用隐式 Python 风格索引的索引和切片：

在 [16]: data.iloc[1]
Out[16]: 'b'

在 [17]: data.iloc[1:3]
Out[17]: 3    b
         5    c
         dtype: object

Python 代码的一个指导原则是“显式优于隐式”。`loc` 和 `iloc` 的显式特性使它们有助于保持代码的整洁和可读性；特别是在整数索引的情况下，一致地使用它们可以防止由于混合索引/切片约定而导致的细微错误。

#### DataFrame 中的数据选择

回想一下，`DataFrame` 在许多方面表现得像一个二维或结构化数组，在其他方面又像一个共享相同索引的 `Series` 结构字典。在探索此结构中的数据选择时，记住这些类比会很有帮助。

##### DataFrame 作为字典

我们将考虑的第一个类比是将 `DataFrame` 视为相关 `Series` 对象的字典。让我们回到各州面积和人口的示例：

在 [18]: area = pd.Series({'California': 423967, 'Texas': 695662,
                           'Florida': 170312, 'New York': 141297,
                           'Pennsylvania': 119280})
         pop = pd.Series({'California': 39538223, 'Texas': 29145505,
                          'Florida': 21538187, 'New York': 20201249,
                          'Pennsylvania': 13002700})
         data = pd.DataFrame({'area':area, 'pop':pop})
         data
Out[18]:                 area       pop
         California    423967  39538223
         Texas         695662  29145505
         Florida       170312  21538187
         New York      141297  20201249
         Pennsylvania  119280  13002700

构成 `DataFrame` 列的各个 `Series` 可以通过列名的字典样式索引来访问：

在 [19]: data['area']
Out[19]: California      423967
         Texas           695662
         Florida         170312
         New York        141297
         Pennsylvania    119280
         Name: area, dtype: int64

等效地，我们可以对字符串列名使用属性样式访问：

在 [20]: data.area
Out[20]: California      423967
         Texas           695662
         Florida         170312
         New York        141297
         Pennsylvania    119280
         Name: area, dtype: int64

虽然这是一个有用的简写，但请记住它并不适用于所有情况！例如，如果列名不是字符串，或者列名与 `DataFrame` 的方法冲突，则无法使用这种属性样式访问。例如，`DataFrame` 有一个 `pop` 方法，因此 `data.pop` 将指向该方法而不是 `pop` 列：

在 [21]: data.pop is data["pop"]
Out[21]: False

特别是，你应该避免尝试通过属性进行列赋值的诱惑（即，使用 `data['pop'] = z` 而不是 `data.pop = z`）。

与前面讨论的 `Series` 对象一样，这种字典样式语法也可用于修改对象，在这种情况下是添加一个新列：

在 [22]: data['density'] = data['pop'] / data['area']
         data
Out[22]:                 area       pop     density
         California    423967  39538223   93.257784
         Texas         695662  29145505   41.896072
         Florida       170312  21538187  126.463121
         New York      141297  20201249  142.970120
         Pennsylvania  119280  13002700  109.009893

这展示了 `Series` 对象之间逐元素算术运算的直接语法预览；我们将在 第 15 章 中进一步探讨这一点。

##### DataFrame 作为二维数组

如前所述，我们也可以将 `DataFrame` 视为增强的二维数组。我们可以使用 `values` 属性检查原始底层数据数组：

在 [23]: data.values
Out[23]: array([[4.23967000e+05, 3.95382230e+07, 9.32577842e+01],
                [6.95662000e+05, 2.91455050e+07, 4.18960717e+01],
                [1.70312000e+05, 2.15381870e+07, 1.26463121e+02],
                [1.41297000e+05, 2.02012490e+07, 1.42970120e+02],
                [1.19280000e+05, 1.30027000e+07, 1.09009893e+02]])

有了这个概念，许多熟悉的类数组操作可以在 `DataFrame` 本身上完成。例如，我们可以转置整个 `DataFrame` 以交换行和列：

在 [24]: data.T
Out[24]:            California         Texas       Florida      New York  Pennsylvania
         area     4.239670e+05  6.956620e+05  1.703120e+05  1.412970e+05  1.192800e+05
         pop      3.953822e+07  2.914550e+07  2.153819e+07  2.020125e+07  1.300270e+07
         density  9.325778e+01  4.189607e+01  1.264631e+02  1.429701e+02  1.090099e+02

然而，当涉及到 `DataFrame` 对象的索引时，很明显，列的字典样式索引阻碍了我们简单地将其视为 NumPy 数组的能力。特别是，将单个索引传递给数组会访问一行：

在 [25]: data.values[0]
Out[25]: array([4.23967000e+05, 3.95382230e+07, 9.32577842e+01])

而将单个“索引”传递给 `DataFrame` 会访问一列：

在 [26]: data['area']
Out[26]: California      423967
         Texas           695662
         Florida         170312
         New York        141297
         Pennsylvania    119280
         Name: area, dtype: int64

因此，对于数组样式索引，我们需要另一种约定。这里 Pandas 再次使用了前面提到的 `loc` 和 `iloc` 索引器。使用 `iloc` 索引器，我们可以像索引简单的 NumPy 数组一样索引底层数组（使用隐式 Python 风格索引），但 `DataFrame` 索引和列标签会保留在结果中：

在 [27]: data.iloc[:3, :2]
Out[27]:               area       pop
         California  423967  39538223
         Texas       695662  29145505
         Florida     170312  21538187

类似地，使用 `loc` 索引器，我们可以以类数组样式索引底层数据，但使用显式索引和列名：

在 [28]: data.loc[:'Florida', :'pop']
Out[28]:               area       pop
         California  423967  39538223
         Texas       695662  29145505
         Florida     170312  21538187

任何熟悉的 NumPy 风格数据访问模式都可以在这些索引器中使用。例如，在 `loc` 索引器中，我们可以如下组合掩码和花式索引：

在 [29]: data.loc[data.density > 120, ['pop', 'density']]
Out[29]:                pop     density
         Florida   21538187  126.463121
         New York  20201249  142.970120

这些索引约定中的任何一个也可用于设置或修改值；这是以你可能习惯于使用 NumPy 的标准方式完成的：



```
In [30]: data.iloc[0, 2] = 90
         data
Out[30]:                 area       pop     density
         California    423967  39538223   90.000000
         Texas         695662  29145505   41.896072
         Florida       170312  21538187  126.463121
         New York      141297  20201249  142.970120
         Pennsylvania  119280  13002700  109.009893
```

为了提升你在 Pandas 数据操作方面的熟练度，我建议花些时间在一个简单的 `DataFrame` 上，探索这些不同的索引方法所允许的各种索引、切片、掩码和花式索引类型。

##### 额外的索引约定

有一些额外的索引约定可能与前面的讨论看似矛盾，但在实践中却很有用。首先，*索引*指的是列，而*切片*指的是行：

```
In [31]: data['Florida':'New York']
Out[31]:             area       pop     density
         Florida   170312  21538187  126.463121
         New York  141297  20201249  142.970120
```

这样的切片也可以通过数字而不是索引来引用行：

```
In [32]: data[1:3]
Out[32]:            area       pop     density
         Texas    695662  29145505   41.896072
         Florida  170312  21538187  126.463121
```

类似地，直接的掩码操作是按行解释的，而不是按列：

```
In [33]: data[data.density > 120]
Out[33]:             area       pop     density
         Florida   170312  21538187  126.463121
         New York  141297  20201249  142.970120
```

这两种约定在语法上与 NumPy 数组上的约定相似，虽然它们可能不完全符合 Pandas 约定的模式，但由于其实际效用而被包含在内。

### 第 15 章 在 Pandas 中操作数据

NumPy 的优势之一是它允许我们执行快速的逐元素操作，既包括基本算术运算（加法、减法、乘法等），也包括更复杂的操作（三角函数、指数和对数函数等）。Pandas 从 NumPy 继承了大部分功能，而第 6 章中介绍的通用函数（ufuncs）是实现这一点的关键。

然而，Pandas 包含了一些有用的改进：对于像取反和三角函数这样的单元操作，这些通用函数在输出中会*保留索引和列标签*；对于像加法和乘法这样的二元操作，Pandas 在将对象传递给通用函数时会自动*对齐索引*。这意味着，保持数据的上下文以及合并来自不同来源的数据——这两项在使用原始 NumPy 数组时可能容易出错的任务——在使用 Pandas 时变得基本万无一失。我们还将看到，一维 `Series` 结构和二维 `DataFrame` 结构之间有明确定义的操作。

#### 通用函数：索引保留

因为 Pandas 是为与 NumPy 协同工作而设计的，所以任何 NumPy 通用函数都可以用于 Pandas 的 `Series` 和 `DataFrame` 对象。让我们首先定义一个简单的 `Series` 和 `DataFrame` 来演示这一点：

```
In [1]: import pandas as pd
        import numpy as np
```

```
In [2]: rng = np.random.default_rng(42)
        ser = pd.Series(rng.integers(0, 10, 4))
        ser
Out[2]: 0    0
        1    7
        2    6
        3    4
        dtype: int64
```

```
In [3]: df = pd.DataFrame(rng.integers(0, 10, (3, 4)),
                          columns=['A', 'B', 'C', 'D'])
        df
Out[3]:    A  B  C  D
        0  4  8  0  6
        1  2  0  5  9
        2  7  7  7  7
```

如果我们对这些对象中的任何一个应用 NumPy 通用函数，结果将是另一个*保留了索引*的 Pandas 对象：

```
In [4]: np.exp(ser)
Out[4]: 0       1.000000
        1    1096.633158
        2     403.428793
        3      54.598150
        dtype: float64
```

对于更复杂的操作序列也是如此：

```
In [5]: np.sin(df * np.pi / 4)
Out[5]:               A             B         C         D
        0  1.224647e-16 -2.449294e-16  0.000000 -1.000000
        1  1.000000e+00  0.000000e+00 -0.707107  0.707107
        2 -7.071068e-01 -7.071068e-01 -0.707107 -0.707107
```

第 6 章中讨论的任何通用函数都可以以类似的方式使用。

#### 通用函数：索引对齐

对于两个 `Series` 或 `DataFrame` 对象的二元操作，Pandas 在执行操作的过程中会对齐索引。当处理不完整的数据时，这非常方便，正如我们将在接下来的一些示例中看到的那样。

##### Series 中的索引对齐

例如，假设我们正在合并两个不同的数据源，并且只想找出按*面积*排名前三的美国州和按*人口*排名前三的美国州：

```
In [6]: area = pd.Series({'Alaska': 1723337, 'Texas': 695662,
                          'California': 423967}, name='area')
        population = pd.Series({'California': 39538223, 'Texas': 29145505,
                                'Florida': 21538187}, name='population')
```

让我们看看当我们用它们相除来计算人口密度时会发生什么：

```
In [7]: population / area
Out[7]: Alaska              NaN
        California    93.257784
        Florida             NaN
        Texas         41.896072
        dtype: float64
```

结果数组包含两个输入数组索引的*并集*，这可以直接从这些索引中确定：

```
In [8]: area.index.union(population.index)
Out[8]: Index(['Alaska', 'California', 'Florida', 'Texas'], dtype='object')
```

任何一方没有条目的项目都用 `NaN`（即“非数字”）标记，这是 Pandas 标记缺失数据的方式（关于缺失数据的进一步讨论，请参见第 16 章）。对于任何 Python 内置的算术表达式，这种索引匹配都是这样实现的；任何缺失值都用 `NaN` 标记：

```
In [9]: A = pd.Series([2, 4, 6], index=[0, 1, 2])
        B = pd.Series([1, 3, 5], index=[1, 2, 3])
        A + B
Out[9]: 0    NaN
        1    5.0
        2    9.0
        3    NaN
        dtype: float64
```

如果使用 `NaN` 值不是期望的行为，可以使用适当对象的方法来修改填充值，而不是使用运算符。例如，调用 `A.add(B)` 等同于调用 `A + B`，但允许为 `A` 或 `B` 中可能缺失的任何元素显式指定填充值：

```
In [10]: A.add(B, fill_value=0)
Out[10]: 0    2.0
         1    5.0
         2    9.0
         3    5.0
         dtype: float64
```

##### DataFrame 中的索引对齐

在对 `DataFrame` 对象执行操作时，*列和索引*都会发生类似的对齐：

```
In [11]: A = pd.DataFrame(rng.integers(0, 20, (2, 2)),
                          columns=['a', 'b'])
         A
Out[11]:     a  b
         0  10  2
         1  16  9
```

```
In [12]: B = pd.DataFrame(rng.integers(0, 10, (3, 3)),
                          columns=['b', 'a', 'c'])
         B
Out[12]:    b  a  c
         0  5  3  1
         1  9  7  6
         2  4  8  5
```

```
In [13]: A + B
Out[12]:       a     b   c
         0  13.0   7.0 NaN
         1  23.0  18.0 NaN
         2   NaN   NaN NaN
```

请注意，无论两个对象中索引的顺序如何，索引都能正确对齐，并且结果中的索引是排序的。与 `Series` 的情况一样，我们可以使用关联对象的算术方法，并传递任何期望的 `fill_value` 来替代缺失的条目。这里我们将用 `A` 中所有值的平均值来填充：

```
In [14]: A.add(B, fill_value=A.values.mean())
Out[14]:        a      b      c
         0  13.00   7.00  10.25
         1  23.00  18.00  15.25
         2  17.25  13.25  14.25
```

表 15-1 列出了 Python 运算符及其等效的 Pandas 对象方法。



表 15-1. Python 运算符与 Pandas 方法的映射关系

| Python 运算符 | Pandas 方法 |
| --- | --- |
| `+` | `add` |
| `-` | `sub`, `subtract` |
| `*` | `mul`, `multiply` |
| `/` | `truediv`, `div`, `divide` |
| `//` | `floordiv` |
| `%` | `mod` |
| `**` | `pow` |

#### 通用函数：DataFrame 与 Series 之间的运算

在 `DataFrame` 和 `Series` 之间执行运算时，索引和列的对齐方式同样会被保持，其结果类似于二维和一维 NumPy 数组之间的运算。考虑一个常见的操作，即计算一个二维数组与其某一行之间的差值：

```
In [15]: A = rng.integers(10, size=(3, 4))
         A
Out[15]: array([[4, 4, 2, 0],
                [5, 8, 0, 8],
                [8, 2, 6, 1]])
```

```
In [16]: A - A[0]
Out[16]: array([[ 0,  0,  0,  0],
                [ 1,  4, -2,  8],
                [ 4, -2,  4,  1]])
```

根据 NumPy 的广播规则（参见第 8 章），二维数组与其某一行之间的减法是逐行应用的。

在 Pandas 中，默认情况下同样按行进行运算：

```
In [17]: df = pd.DataFrame(A, columns=['Q', 'R', 'S', 'T'])
         df - df.iloc[0]
Out[17]:    Q  R  S  T
         0  0  0  0  0
         1  1  4 -2  8
         2  4 -2  4  1
```

如果你想改为按列运算，可以使用前面提到的对象方法，同时指定 `axis` 关键字：

```
In [18]: df.subtract(df['R'], axis=0)
Out[18]:    Q  R  S  T
         0  0  0 -2 -4
         1 -3  0 -8  0
         2  6  0  4 -1
```

请注意，这些 `DataFrame`/`Series` 运算，与之前讨论的运算一样，会自动对齐两个元素之间的索引：

```
In [19]: halfrow = df.iloc[0, ::2]
         halfrow
Out[19]: Q    4
         S    2
         Name: 0, dtype: int64
```

```
In [20]: df - halfrow
Out[20]:      Q   R    S   T
         0  0.0 NaN  0.0 NaN
         1  1.0 NaN -2.0 NaN
         2  4.0 NaN  4.0 NaN
```

这种对索引和列的保持与对齐意味着，在 Pandas 中对数据进行操作将始终维护数据的上下文，从而防止在使用原始 NumPy 数组处理异构和/或未对齐数据时可能出现的常见错误。

### 第 16 章. 处理缺失数据

许多教程中找到的数据与现实世界数据之间的区别在于，现实世界的数据很少是干净且同质的。特别是，许多有趣的数据集都会有一定数量的数据缺失。更复杂的是，不同的数据源可能以不同的方式表示缺失数据。

在本章中，我们将讨论关于缺失数据的一些通用考虑因素，了解 Pandas 如何选择表示它，并探索一些用于在 Python 中处理缺失数据的 Pandas 内置工具。在本章及全书中，我将缺失数据统称为 *null*、*`NaN`* 或 *NA* 值。

#### 缺失数据约定的权衡

已经开发了许多方法来跟踪表或 `DataFrame` 中缺失数据的存在。通常，它们围绕两种策略之一：使用全局指示缺失值的 *掩码*，或选择一个表示缺失条目的 *哨兵值*。

在掩码方法中，掩码可能是一个完全独立的布尔数组，或者它可能涉及在数据表示中占用一个位来局部指示值的空状态。

在哨兵方法中，哨兵值可以是某些特定于数据的约定，例如用 –9999 或某种罕见的位模式表示缺失的整数值，或者它也可以是更通用的约定，例如用 `NaN`（非数字）表示缺失的浮点值，这是 IEEE 浮点规范的一部分的一个特殊值。

这两种方法都不是没有权衡的。使用单独的掩码数组需要分配额外的布尔数组，这会增加存储和计算的开销。哨兵值减少了可以表示的有效值的范围，并且可能需要在 CPU 和 GPU 算术中进行额外的（通常是非优化的）逻辑处理，因为像 `NaN` 这样的常见特殊值并非对所有数据类型都可用。

正如大多数情况下不存在普遍最优选择一样，不同的语言和系统使用不同的约定。例如，R 语言在每种数据类型中使用保留的位模式作为表示缺失数据的哨兵值，而 SciDB 系统则在每个单元格上附加一个额外的字节来表示 NA 状态。

#### Pandas 中的缺失数据

Pandas 处理缺失值的方式受到其依赖的 NumPy 包的限制，该包没有为非浮点数据类型内置 NA 值的概念。

也许 Pandas 可以效仿 R，为每种单独的数据类型指定位模式来表示空值，但这种方法结果证明相当笨拙。虽然 R 只有 4 种主要数据类型，但 NumPy 支持的数据类型*远*不止这些：例如，R 只有一种整数类型，而 NumPy 支持 14 种基本整数类型，这取决于可用的位宽、符号性和编码的字节序。在所有可用的 NumPy 类型中保留特定的位模式将导致为各种类型的各种操作进行特殊处理的开销变得笨拙，甚至可能需要 NumPy 包的一个新分支。此外，对于较小的数据类型（如 8 位整数），牺牲一个位用作掩码将显著减少它可以表示的值的范围。

由于这些限制和权衡，Pandas 有两种存储和操作空值的“模式”：

*   默认模式是使用基于哨兵的缺失数据方案，根据数据类型使用哨兵值 `NaN` 或 `None`。

*   或者，你可以选择使用 Pandas 提供的可空数据类型（dtypes）（本章稍后讨论），这将创建一个伴随的掩码数组来跟踪缺失条目。这些缺失条目随后以特殊的 `pd.NA` 值呈现给用户。

无论哪种情况，Pandas API 提供的数据操作和处理都将以可预测的方式处理和传播这些缺失条目。但为了对*为什么*做出这些选择形成一些直觉，让我们快速深入探讨 `None`、`NaN` 和 `NA` 固有的权衡。像往常一样，我们将从导入 NumPy 和 Pandas 开始：

```
In [1]: import numpy as np
        import pandas as pd
```

##### None 作为哨兵值

对于某些数据类型，Pandas 使用 `None` 作为哨兵值。`None` 是一个 Python 对象，这意味着任何包含 `None` 的数组必须具有 `dtype=object`——也就是说，它必须是一个 Python 对象的序列。

例如，观察将 `None` 传递给 NumPy 数组时会发生什么：

```
In [2]: vals1 = np.array([1, None, 2, 3])
        vals1
Out[2]: array([1, None, 2, 3], dtype=object)
```

这种 `dtype=object` 意味着 NumPy 能为数组内容推断出的最佳通用类型表示是它们是 Python 对象。以这种方式使用 `None` 的缺点是，对数据的操作将在 Python 层面进行，其开销远大于通常对具有原生类型的数组进行的快速操作：

```
In [3]: %timeit np.arange(1E6, dtype=int).sum()
Out[3]: 2.73 ms ± 288 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

```
In [4]: %timeit np.arange(1E6, dtype=object).sum()
Out[4]: 92.1 ms ± 3.42 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

此外，由于 Python 不支持与 `None` 进行算术运算，像 `sum` 或 `min` 这样的聚合通常会导致错误：

```
In [5]: vals1.sum()
TypeError: unsupported operand type(s) for +: 'int' and 'NoneType'
```



因此，Pandas 在其数值数组中不使用 `None` 作为哨兵值。

##### NaN：缺失的数值数据

另一个缺失数据的哨兵值 `NaN` 则不同；它是一个特殊的浮点值，所有使用标准 IEEE 浮点表示的系统都能识别：

```
In [6]: vals2 = np.array([1, np.nan, 3, 4])
        vals2
Out[6]: array([ 1., nan,  3.,  4.])
```

请注意，NumPy 为此数组选择了原生的浮点类型：这意味着与之前的对象数组不同，此数组支持推送到编译代码中的快速操作。请记住，`NaN` 有点像数据病毒——它会感染它接触到的任何其他对象。

无论进行何种操作，与 `NaN` 进行算术运算的结果都将是另一个 `NaN`：

```
In [7]: 1 + np.nan
Out[7]: nan
```

```
In [8]: 0 * np.nan
Out[8]: nan
```

这意味着对值进行的聚合操作是明确定义的（即不会导致错误），但并不总是有用：

```
In [9]: vals2.sum(), vals2.min(), vals2.max()
Out[9]: (nan, nan, nan)
```

话虽如此，NumPy 确实提供了感知 `NaN` 的聚合版本，它们会忽略这些缺失值：

```
In [10]: np.nansum(vals2), np.nanmin(vals2), np.nanmax(vals2)
Out[10]: (8.0, 1.0, 4.0)
```

`NaN` 的主要缺点是它特指一个浮点值；对于整数、字符串或其他类型，没有等效的 `NaN` 值。

##### Pandas 中的 NaN 和 None

`NaN` 和 `None` 各有其用武之地，Pandas 的构建方式使得它们几乎可以互换使用，并在适当时进行相互转换：

```
In [11]: pd.Series([1, np.nan, 2, None])
Out[11]: 0    1.0
         1    NaN
         2    2.0
         3    NaN
         dtype: float64
```

对于没有可用哨兵值的类型，当存在 NA 值时，Pandas 会自动进行类型转换。例如，如果我们将整数数组中的一个值设置为 `np.nan`，它将自动向上转换为浮点类型以容纳 NA：

```
In [12]: x = pd.Series(range(2), dtype=int)
         x
Out[12]: 0    0
         1    1
         dtype: int64
```

```
In [13]: x[0] = None
         x
Out[13]: 0    NaN
         1    1.0
         dtype: float64
```

请注意，除了将整数数组转换为浮点数外，Pandas 还会自动将 `None` 转换为 `NaN` 值。

虽然与 R 等领域特定语言中更统一的 NA 值处理方法相比，这种类型的魔法可能感觉有点取巧，但 Pandas 的哨兵值/类型转换方法在实践中效果很好，根据我的经验，很少引起问题。

表 16-1 列出了当引入 NA 值时 Pandas 中的向上转换约定。

表 16-1. Pandas 按类型处理 NA 的方式

| 类型类 | 存储 NA 时的转换 | NA 哨兵值 |
| --- | --- | --- |
| `floating` | 无变化 | `np.nan` |
| `object` | 无变化 | `None` 或 `np.nan` |
| `integer` | 转换为 `float64` | `np.nan` |
| `boolean` | 转换为 `object` | `None` 或 `np.nan` |

请记住，在 Pandas 中，字符串数据始终以 `object` 数据类型存储。

##### Pandas 可空数据类型

在 Pandas 的早期版本中，`NaN` 和 `None` 作为哨兵值是唯一可用的缺失数据表示。这带来的主要困难在于隐式类型转换：例如，无法表示一个带有缺失数据的真正整数数组。

为了解决这个困难，Pandas 后来添加了*可空数据类型*，它们通过名称首字母大写（例如，`pd.Int32` 与 `np.int32`）与常规数据类型区分开来。为了向后兼容，这些可空数据类型仅在明确请求时才使用。

例如，这是一个包含缺失数据的整数 `Series`，它由一个包含所有三种可用缺失数据标记的列表创建：

```
In [14]: pd.Series([1, np.nan, 2, None, pd.NA], dtype='Int32')
Out[14]: 0       1
         1    <NA>
         2       2
         3    <NA>
         4    <NA>
         dtype: Int32
```

这种表示可以在本章其余部分探讨的所有操作中与其他表示互换使用。

##### 处理空值

正如我们所看到的，Pandas 将 `None`、`NaN` 和 `NA` 视为本质上可互换的，用于表示缺失或空值。为了便于这种约定，Pandas 提供了几种方法来检测、删除和替换 Pandas 数据结构中的空值。它们是：

`isnull`
: 生成一个布尔掩码，指示缺失值

`notnull`
: `isnull` 的反面

`dropna`
: 返回数据的过滤版本

`fillna`
: 返回数据的副本，其中缺失值被填充或插补

我们将以对这些例程的简要探索和演示来结束本章。

###### 检测空值

Pandas 数据结构有两个用于检测空数据的有用方法：`isnull` 和 `notnull`。任何一个都会返回数据上的布尔掩码。例如：

```
In [15]: data = pd.Series([1, np.nan, 'hello', None])
```

```
In [16]: data.isnull()
Out[16]: 0    False
         1     True
         2    False
         3     True
         dtype: bool
```

如第 14 章所述，布尔掩码可以直接用作 `Series` 或 `DataFrame` 的索引：

```
In [17]: data[data.notnull()]
Out[17]: 0        1
         2    hello
         dtype: object
```

`isnull()` 和 `notnull()` 方法为 `DataFrame` 对象产生类似的布尔结果。

###### 删除空值

除了这些掩码方法外，还有便捷方法 `dropna`（删除 NA 值）和 `fillna`（填充 NA 值）。对于 `Series`，结果很直接：

```
In [18]: data.dropna()
Out[18]: 0        1
         2    hello
         dtype: object
```

对于 `DataFrame`，有更多的选项。考虑以下 `DataFrame`：

```
In [19]: df = pd.DataFrame([[1,      np.nan, 2],
                            [2,      3,      5],
                            [np.nan, 4,      6]])
         df
Out[19]:      0    1  2
         0  1.0  NaN  2
         1  2.0  3.0  5
         2  NaN  4.0  6
```

我们不能从 `DataFrame` 中删除单个值；我们只能删除整行或整列。根据应用程序的不同，你可能想要其中一种，因此 `dropna` 为 `DataFrame` 包含了许多选项。

默认情况下，`dropna` 将删除*任何*存在空值的行：

```
In [20]: df.dropna()
Out[20]:      0    1  2
         1  2.0  3.0  5
```

或者，你可以沿不同的轴删除 NA 值。使用 `axis=1` 或 `axis='columns'` 会删除所有包含空值的列：

```
In [21]: df.dropna(axis='columns')
Out[21]:    2
         0  2
         1  5
         2  6
```

但这也会删除一些好的数据；你可能更感兴趣的是删除具有*所有* NA 值或大多数 NA 值的行或列。这可以通过 `how` 或 `thresh` 参数来指定，它们允许精细控制允许通过的空值数量。

默认值是 `how='any'`，这样任何包含空值的行或列都将被删除。你也可以指定 `how='all'`，这将只删除包含*所有*空值的行/列：

```
In [22]: df[3] = np.nan
         df
Out[22]:      0    1  2   3
         0  1.0  NaN  2 NaN
         1  2.0  3.0  5 NaN
         2  NaN  4.0  6 NaN
```

```
In [23]: df.dropna(axis='columns', how='all')
Out[23]:      0    1  2
         0  1.0  NaN  2
         1  2.0  3.0  5
         2  NaN  4.0  6
```

为了更精细的控制，`thresh` 参数允许你指定行/列要保留的最小非空值数量：

```
In [24]: df.dropna(axis='rows', thresh=3)
Out[24]:      0    1  2   3
         1  2.0  3.0  5 NaN
```

这里，第一行和最后一行已被删除，因为它们各自只包含两个非空值。

###### 填充空值



有时，与其丢弃 NA 值，你可能更希望用一个有效值来替换它们。这个值可以是一个单独的数字，比如零，也可以是某种基于良好值的插补或插值。你可以使用 `isnull` 方法作为掩码就地执行此操作，但由于这是一个非常常见的操作，Pandas 提供了 `fillna` 方法，该方法返回一个替换掉空值的数组副本。

考虑以下 `Series`：

```
In [25]: data = pd.Series([1, np.nan, 2, None, 3], index=list('abcde'),
                           dtype='Int32')
         data
Out[25]: a       1
         b    <NA>
         c       2
         d    <NA>
         e       3
         dtype: Int32
```

我们可以用一个单独的值（例如零）来填充 NA 条目：

```
In [26]: data.fillna(0)
Out[26]: a    1
         b    0
         c    2
         d    0
         e    3
         dtype: Int32
```

我们可以指定前向填充，将前一个值向前传播：

```
In [27]: # forward fill
         data.fillna(method='ffill')
Out[27]: a    1
         b    1
         c    2
         d    2
         e    3
         dtype: Int32
```

或者我们可以指定后向填充，将后一个值向后传播：

```
In [28]: # back fill
         data.fillna(method='bfill')
Out[28]: a    1
         b    2
         c    2
         d    3
         e    3
         dtype: Int32
```

对于 `DataFrame`，选项类似，但我们还可以指定填充应沿哪个 `axis` 进行：

```
In [29]: df
Out[29]:      0    1  2   3
         0  1.0  NaN  2 NaN
         1  2.0  3.0  5 NaN
         2  NaN  4.0  6 NaN
```

```
In [30]: df.fillna(method='ffill', axis=1)
Out[30]:      0    1    2    3
         0  1.0  1.0  2.0  2.0
         1  2.0  3.0  5.0  5.0
         2  NaN  4.0  6.0  6.0
```

请注意，如果在前向填充过程中没有可用的前一个值，则 NA 值将保持不变。

### 第 17 章. 层级索引

到目前为止，我们主要关注存储在 Pandas `Series` 和 `DataFrame` 对象中的一维和二维数据。通常，超越这一点并存储更高维度的数据——即由多于一个或两个键索引的数据——会很有用。早期的 Pandas 版本提供了 `Panel` 和 `Panel4D` 对象，可以将其视为二维 `DataFrame` 的三维或四维类似物，但它们在实际使用中有些笨重。处理更高维度数据更常见的模式是利用*层级索引*（也称为*多级索引*）将多个索引*级别*合并到单个索引中。通过这种方式，高维数据可以在熟悉的一维 `Series` 和二维 `DataFrame` 对象中紧凑地表示。（如果你对具有 Pandas 风格灵活索引的真正 *N* 维数组感兴趣，可以研究优秀的 [Xarray 包](https://xarray.pydata.org)。）

在本章中，我们将探讨直接创建 `MultiIndex` 对象；在对多级索引数据进行索引、切片和计算统计信息时的注意事项；以及在简单索引和层级索引数据表示之间转换的实用例程。

我们从标准导入开始：

```
In [1]: import pandas as pd
        import numpy as np
```

#### 多级索引的 Series

让我们从考虑如何在一维 `Series` 中表示二维数据开始。具体来说，我们将考虑一个数据序列，其中每个点都有一个字符键和一个数字键。

##### 不好的方法

假设你想跟踪两个不同年份的州的数据。使用我们已经介绍过的 Pandas 工具，你可能会倾向于简单地使用 Python 元组作为键：

```
In [2]: index = [('California', 2010), ('California', 2020),
                 ('New York', 2010), ('New York', 2020),
                 ('Texas', 2010), ('Texas', 2020)]
        populations = [37253956, 39538223,
                       19378102, 20201249,
                       25145561, 29145505]
        pop = pd.Series(populations, index=index)
        pop
Out[2]: (California, 2010)    37253956
        (California, 2020)    39538223
        (New York, 2010)      19378102
        (New York, 2020)      20201249
        (Texas, 2010)         25145561
        (Texas, 2020)         29145505
        dtype: int64
```

使用这种索引方案，你可以直接基于这个元组索引来索引或切片该 Series：

```
In [3]: pop[('California', 2020):('Texas', 2010)]
Out[3]: (California, 2020)    39538223
        (New York, 2010)      19378102
        (New York, 2020)      20201249
        (Texas, 2010)         25145561
        dtype: int64
```

但便利性仅止于此。例如，如果你需要选择 2010 年的所有值，你需要进行一些混乱（且可能缓慢）的数据处理才能实现：

```
In [4]: pop[[i for i in pop.index if i[1] == 2010]]
Out[4]: (California, 2010)    37253956
        (New York, 2010)      19378102
        (Texas, 2010)         25145561
        dtype: int64
```

这产生了期望的结果，但不如我们在 Pandas 中习惯使用的切片语法那样简洁（或对大数据集高效）。

##### 更好的方法：Pandas MultiIndex

幸运的是，Pandas 提供了一种更好的方法。我们基于元组的索引本质上是一种初级的多级索引，而 Pandas 的 `MultiIndex` 类型为我们提供了希望拥有的操作类型。我们可以从元组创建一个多级索引，如下所示：

```
In [5]: index = pd.MultiIndex.from_tuples(index)
```

`MultiIndex` 表示多个索引*级别*——在这种情况下，是州名和年份——以及每个数据点的多个*标签*，这些标签编码了这些级别。

如果我们用这个 `MultiIndex` 重新索引我们的 Series，我们会看到数据的层级表示：

```
In [6]: pop = pop.reindex(index)
        pop
Out[6]: California  2010    37253956
                    2020    39538223
        New York    2010    19378102
                    2020    20201249
        Texas       2010    25145561
                    2020    29145505
        dtype: int64
```

这里 Series 表示的前两列显示了多个索引值，而第三列显示了数据。请注意，第一列中缺少一些条目：在这种多级索引表示中，任何空白条目都表示与上面一行相同的值。

现在，要访问第二个索引为 2020 的所有数据，我们可以使用 Pandas 切片表示法：

```
In [7]: pop[:, 2020]
Out[7]: California    39538223
        New York      20201249
        Texas         29145505
        dtype: int64
```

结果是一个单级索引的 Series，只包含我们感兴趣的键。这种语法比我们开始时使用的自制基于元组的多级索引解决方案方便得多（而且操作效率也高得多！）。我们现在将进一步讨论对层级索引数据的这种索引操作。

##### MultiIndex 作为额外维度

你可能还注意到另一件事：我们本可以轻松地使用一个带有索引和列标签的简单 `DataFrame` 来存储相同的数据。事实上，Pandas 的构建就考虑到了这种等价性。`unstack` 方法可以快速将多级索引的 `Series` 转换为常规索引的 `DataFrame`：

```
In [8]: pop_df = pop.unstack()
        pop_df
Out[8]:                 2010      2020
        California  37253956  39538223
        New York    19378102  20201249
        Texas       25145561  29145505
```

自然地，`stack` 方法提供了相反的操作：

```
In [9]: pop_df.stack()
Out[9]: California  2010    37253956
                    2020    39538223
        New York    2010    19378102
                    2020    20201249
        Texas       2010    25145561
                    2020    29145505
        dtype: int64
```



看到这里，你可能会想为什么我们要费心使用层次化索引。原因很简单：正如我们能够使用多级索引在一维`Series`中操作二维数据一样，我们也可以用它来操作`Series`或`DataFrame`中三维或更多维的数据。多级索引中的每一层都代表数据的一个额外维度；利用这一特性，我们在可表示的数据类型上获得了更大的灵活性。具体来说，我们可能想为每个州在每年添加另一列人口统计数据（比如 18 岁以下人口）；使用`MultiIndex`，这就像向`DataFrame`添加另一列一样简单：

```
In [10]: pop_df = pd.DataFrame({'total': pop,
                                'under18': [9284094, 8898092,
                                            4318033, 4181528,
                                            6879014, 7432474]})
         pop_df
Out[10]:                     total  under18
         California 2010  37253956  9284094
                    2020  39538223  8898092
         New York   2010  19378102  4318033
                    2020  20201249  4181528
         Texas      2010  25145561  6879014
                    2020  29145505  7432474
```

此外，第 15 章中讨论的所有通用函数和其他功能也适用于层次化索引。这里我们根据上述数据计算每年 18 岁以下人口的比例：

```
In [11]: f_u18 = pop_df['under18'] / pop_df['total']
         f_u18.unstack()
Out[11]:                 2010      2020
         California  0.249211  0.225050
         New York    0.222831  0.206994
         Texas       0.273568  0.255013
```

这使我们能够轻松快速地操作和探索高维数据。

#### MultiIndex 的创建方法

构建多级索引`Series`或`DataFrame`最直接的方法是简单地将两个或更多索引数组的列表传递给构造函数。例如：

```
In [12]: df = pd.DataFrame(np.random.rand(4, 2),
                           index=[['a', 'a', 'b', 'b'], [1, 2, 1, 2]],
                           columns=['data1', 'data2'])
         df
Out[12]:         data1     data2
         a 1  0.748464  0.561409
           2  0.379199  0.622461
         b 1  0.701679  0.687932
           2  0.436200  0.950664
```

创建`MultiIndex`的工作在后台完成。

类似地，如果你传递一个以适当元组为键的字典，Pandas 会自动识别这一点并默认使用`MultiIndex`：

```
In [13]: data = {('California', 2010): 37253956,
                 ('California', 2020): 39538223,
                 ('New York', 2010): 19378102,
                 ('New York', 2020): 20201249,
                 ('Texas', 2010): 25145561,
                 ('Texas', 2020): 29145505}
         pd.Series(data)
Out[13]: California  2010    37253956
                     2020    39538223
         New York    2010    19378102
                     2020    20201249
         Texas       2010    25145561
                     2020    29145505
         dtype: int64
```

然而，有时显式创建`MultiIndex`很有用；接下来我们将介绍几种方法。

##### 显式 MultiIndex 构造函数

为了在索引构建方式上获得更大的灵活性，你可以使用`pd.MultiIndex`类中可用的构造函数方法。例如，就像我们之前所做的那样，你可以从一个简单的数组列表构建`MultiIndex`，该列表给出了每个级别内的索引值：

```
In [14]: pd.MultiIndex.from_arrays([['a', 'a', 'b', 'b'], [1, 2, 1, 2]])
Out[14]: MultiIndex([('a', 1),
                     ('a', 2),
                     ('b', 1),
                     ('b', 2)],
                    )
```

或者你可以从一个元组列表构建它，该列表给出了每个点的多个索引值：

```
In [15]: pd.MultiIndex.from_tuples([('a', 1), ('a', 2), ('b', 1), ('b', 2)])
Out[15]: MultiIndex([('a', 1),
                     ('a', 2),
                     ('b', 1),
                     ('b', 2)],
                    )
```

你甚至可以从单个索引的笛卡尔积构建它：

```
In [16]: pd.MultiIndex.from_product([['a', 'b'], [1, 2]])
Out[16]: MultiIndex([('a', 1),
                     ('a', 2),
                     ('b', 1),
                     ('b', 2)],
                    )
```

类似地，你可以通过传递`levels`（一个包含每个级别可用索引值的列表的列表）和`codes`（一个引用这些标签的列表的列表）来直接使用其内部编码构建`MultiIndex`：

```
In [17]: pd.MultiIndex(levels=[['a', 'b'], [1, 2]],
                       codes=[[0, 0, 1, 1], [0, 1, 0, 1]])
Out[17]: MultiIndex([('a', 1),
                     ('a', 2),
                     ('b', 1),
                     ('b', 2)],
                    )
```

这些对象中的任何一个都可以在创建`Series`或`DataFrame`时作为`index`参数传递，或者传递给现有`Series`或`DataFrame`的`reindex`方法。

##### MultiIndex 级别名称

有时为`MultiIndex`的级别命名很方便。这可以通过将`names`参数传递给之前讨论的任何`MultiIndex`构造函数来实现，或者通过事后设置索引的`names`属性来实现：

```
In [18]: pop.index.names = ['state', 'year']
         pop
Out[18]: state       year
         California  2010    37253956
                     2020    39538223
         New York    2010    19378102
                     2020    20201249
         Texas       2010    25145561
                     2020    29145505
         dtype: int64
```

对于更复杂的数据集，这是一种跟踪各种索引值含义的有用方法。

##### 用于列的 MultiIndex

在`DataFrame`中，行和列是完全对称的，正如行可以有多个级别的索引一样，列也可以有多个级别。考虑以下内容，这是一些（有些现实的）医疗数据的模拟：

```
In [19]: # 层次化索引和列
         index = pd.MultiIndex.from_product([[2013, 2014], [1, 2]],
                                            names=['year', 'visit'])
         columns = pd.MultiIndex.from_product([['Bob', 'Guido', 'Sue'],
                                              ['HR', 'Temp']],
                                              names=['subject', 'type'])

         # 模拟一些数据
         data = np.round(np.random.randn(4, 6), 1)
         data[:, ::2] *= 10
         data += 37

         # 创建 DataFrame
         health_data = pd.DataFrame(data, index=index, columns=columns)
         health_data
Out[19]: subject      Bob       Guido         Sue
         type          HR  Temp    HR  Temp    HR  Temp
         year visit
         2013 1      30.0  38.0  56.0  38.3  45.0  35.8
              2      47.0  37.1  27.0  36.0  37.0  36.4
         2014 1      51.0  35.9  24.0  36.7  32.0  36.2
              2      49.0  36.3  48.0  39.2  31.0  35.7
```

这本质上是四维数据，其中维度是受试者、测量类型、年份和就诊次数。有了这个，我们可以通过人名索引顶级列，从而获得仅包含该人信息的完整`DataFrame`：

```
In [20]: health_data['Guido']
Out[20]: type          HR  Temp
         year visit
         2013 1      56.0  38.3
              2      27.0  36.0
         2014 1      24.0  36.7
              2      48.0  39.2
```

#### MultiIndex 的索引和切片

`MultiIndex`上的索引和切片设计得直观易懂，如果你将索引视为附加维度，会更容易理解。我们将首先查看多级索引`Series`的索引，然后是多级索引`DataFrame`对象。

##### 多级索引 Series




##### 多重索引系列

考虑我们之前看到的各州人口的多重索引 `Series`：

```
In [21]: pop
Out[21]: state       year
         California  2010    37253956
                     2020    39538223
         New York    2010    19378102
                     2020    20201249
         Texas       2010    25145561
                     2020    29145505
         dtype: int64
```

我们可以通过多级索引来访问单个元素：

```
In [22]: pop['California', 2010]
Out[22]: 37253956
```

`MultiIndex` 也支持*部分索引*，即只索引索引中的某一级。结果是另一个 `Series`，其中保留了较低级别的索引：

```
In [23]: pop['California']
Out[23]: year
         2010    37253956
         2020    39538223
         dtype: int64
```

只要 `MultiIndex` 是排序的，部分切片也是可用的（参见"排序和未排序索引"中的讨论）：

```
In [24]: poploc['california':'new york']
Out[24]: state       year
         california  2010    37253956
                     2020    39538223
         new york    2010    19378102
                     2020    20201249
         dtype: int64
```

对于排序的索引，可以通过在第一个索引中传递空切片来对较低级别执行部分索引：

```
In [25]: pop[:, 2010]
Out[25]: state
         california    37253956
         new york      19378102
         texas         25145561
         dtype: int64
```

其他类型的索引和选择（在第 14 章中讨论）也适用；例如，基于布尔掩码的选择：

```
In [26]: pop[pop > 22000000]
Out[26]: state       year
         California  2010    37253956
                     2020    39538223
         Texas       2010    25145561
                     2020    29145505
         dtype: int64
```

基于花式索引的选择也有效：

```
In [27]: pop[['California', 'Texas']]
Out[27]: state       year
         California  2010    37253956
                     2020    39538223
         Texas       2010    25145561
                     2020    29145505
         dtype: int64
```

##### 多重索引数据框

多重索引的 `DataFrame` 行为类似。考虑我们之前用过的示例医疗 `DataFrame`：

```
In [28]: health_data
Out[28]: subject      Bob       Guido         Sue
         type          HR  Temp    HR  Temp    HR  Temp
         year visit
         2013 1      30.0  38.0  56.0  38.3  45.0  35.8
              2      47.0  37.1  27.0  36.0  37.0  36.4
         2014 1      51.0  35.9  24.0  36.7  32.0  36.2
              2      49.0  36.3  48.0  39.2  31.0  35.7
```

请记住，在 `DataFrame` 中列是主要的，用于多重索引 `Series` 的语法适用于列。例如，我们可以通过一个简单的操作恢复 Guido 的心率数据：

```
In [29]: health_data['Guido', 'HR']
Out[29]: year  visit
         2013  1        56.0
               2        27.0
         2014  1        24.0
               2        48.0
         Name: (Guido, HR), dtype: float64
```

此外，与单索引情况一样，我们可以使用第 14 章中介绍的 `loc`、`iloc` 和 `ix` 索引器。例如：

```
In [30]: health_data.iloc[:2, :2]
Out[30]: subject      Bob
         type          HR  Temp
         year visit
         2013 1      30.0  38.0
              2      47.0  37.1
```

这些索引器提供了底层二维数据的类数组视图，但 `loc` 或 `iloc` 中的每个单独索引都可以传递一个包含多个索引的元组。例如：

```
In [31]: health_data.loc[:, ('Bob', 'HR')]
Out[31]: year  visit
         2013  1        30.0
               2        47.0
         2014  1        51.0
               2        49.0
         Name: (Bob, HR), dtype: float64
```

在这些索引元组中使用切片并不特别方便；尝试在元组中创建切片会导致语法错误：

```
In [32]: health_data.loc[(:, 1), (:, 'HR')]
SyntaxError: invalid syntax (3311942670.py, line 1)
```

你可以通过使用 Python 内置的 `slice` 函数显式构建所需的切片来绕过这个问题，但在这种情况下，更好的方法是使用 `IndexSlice` 对象，Pandas 正是为此情况提供了它。例如：

```
In [33]: idx = pd.IndexSlice
         health_data.loc[idx[:, 1], idx[:, 'HR']]
Out[33]: subject      Bob Guido   Sue
         type          HR    HR    HR
         year visit
         2013 1      30.0  56.0  45.0
         2014 1      51.0  24.0  32.0
```

如你所见，与多重索引的 `Series` 和 `DataFrame` 中的数据交互有很多方式，就像本书中的许多工具一样，熟悉它们的最佳方式就是亲自尝试！

#### 重新排列多重索引

处理多重索引数据的关键之一是知道如何有效地转换数据。有许多操作可以保留数据集中的所有信息，但为了各种计算目的而重新排列它。我们在 `stack` 和 `unstack` 方法中简要看到了一个例子，但还有更多方法可以精细控制层级索引和列之间的数据重新排列，我们将在此进行探讨。

##### 排序和未排序索引

我之前简要提到过一个注意事项，但这里应该更加强调。*如果索引未排序，许多 `MultiIndex` 切片操作将会失败。* 让我们仔细看看。

我们将从创建一些简单的多重索引数据开始，其中的索引*不是按字典顺序排序的*：

```
In [34]: index = pd.MultiIndex.from_product([['a', 'c', 'b'], [1, 2]])
         data = pd.Series(np.random.rand(6), index=index)
         data.index.names = ['char', 'int']
         data
Out[34]: char  int
         a     1      0.280341
               2      0.097290
         c     1      0.206217
               2      0.431771
         b     1      0.100183
               2      0.015851
         dtype: float64
```

如果我们尝试对这个索引进行部分切片，将会导致错误：

```
In [35]: try:
             data['a':'b']
         except KeyError as e:
             print("KeyError", e)
KeyError 'Key length (1) was greater than MultiIndex lexsort depth (0)'
```

尽管错误信息不完全清楚，但这是 `MultiIndex` 未排序的结果。由于各种原因，部分切片和其他类似操作要求 `MultiIndex` 中的级别按排序（即字典顺序）排列。Pandas 提供了许多便捷例程来执行此类排序，例如 `DataFrame` 的 `sort_index` 和 `sortlevel` 方法。我们将在这里使用最简单的 `sort_index`：

```
In [36]: data = data.sort_index()
         data
Out[36]: char  int
         a     1      0.280341
               2      0.097290
         b     1      0.100183
               2      0.015851
         c     1      0.206217
               2      0.431771
         dtype: float64
```

索引按此方式排序后，部分切片将按预期工作：

```
In [37]: data['a':'b']
Out[37]: char  int
         a     1      0.280341
               2      0.097290
         b     1      0.100183
               2      0.015851
         dtype: float64
```

##### 堆叠和解堆叠索引

正如我们之前简要看到的，可以将数据集从堆叠的多重索引转换为简单的二维表示，并可选择指定要使用的级别：

```
In [38]: pop.unstack(level=0)
Out[38]: year            2010      2020
         state
         California  37253956  39538223
         New York    19378102  20201249
         Texas       25145561  29145505
```




```
In [39]: pop.unstack(level=1)
Out[39]: state       year
         California  2010    37253956
                     2020    39538223
         New York    2010    19378102
                     2020    20201249
         Texas       2010    25145561
                     2020    29145505
         dtype: int64
```

`unstack`的相反操作是`stack`，这里可以用来恢复原始的 Series：

```
In [40]: pop.unstack().stack()
Out[40]: state       year
         California  2010    37253956
                     2020    39538223
         New York    2010    19378102
                     2020    20201249
         Texas       2010    25145561
                     2020    29145505
         dtype: int64
```

##### 索引设置与重置

另一种重新排列层次化数据的方法是将索引标签转换为列；这可以通过`reset_index`方法来实现。在人口字典上调用此方法将生成一个包含`state`和`year`列的`DataFrame`，这些列保存了原先在索引中的信息。为了清晰起见，我们可以选择性地指定列数据的名称：

```
In [41]: pop_flat = pop.reset_index(name='population')
         pop_flat
Out[41]:         state  year  population
         0  California  2010    37253956
         1  California  2020    39538223
         2    New York  2010    19378102
         3    New York  2020    20201249
         4       Texas  2010    25145561
         5       Texas  2020    29145505
```

一个常见的模式是从列值构建`MultiIndex`。这可以通过`DataFrame`的`set_index`方法来完成，该方法返回一个具有多重索引的`DataFrame`：

```
In [42]: pop_flat.set_index(['state', 'year'])
Out[42]:                  population
         state      year
         California 2010    37253956
                    2020    39538223
         New York   2010    19378102
                    2020    20201249
         Texas      2010    25145561
                    2020    29145505
```

在实践中，这种类型的重新索引是探索真实世界数据集时最有用的模式之一。

### 第 18 章 合并数据集：concat 与 append

一些最有趣的数据研究来自于合并不同的数据源。这些操作可以涉及从两个不同数据集的简单拼接到更复杂的数据库风格的连接和合并，这些操作能正确处理数据集之间的任何重叠。`Series`和`DataFrame`就是为这类操作而构建的，Pandas 包含了使这种数据整理快速而直接的函数和方法。

这里我们将看看使用`pd.concat`函数对`Series`和`DataFrame`进行简单拼接；稍后我们将深入探讨 Pandas 中实现的更复杂的内存合并和连接。

我们从标准导入开始：

```
In [1]: import pandas as pd
        import numpy as np
```

为了方便，我们将定义这个函数，它创建一个特定形式的`DataFrame`，这在后续示例中会很有用：

```
In [2]: def make_df(cols, ind):
            """Quickly make a DataFrame"""
            data = {c: [str(c) + str(i) for i in ind]
                    for c in cols}
            return pd.DataFrame(data, ind)

        # example DataFrame
        make_df('ABC', range(3))
Out[2]:     A   B   C
        0  A0  B0  C0
        1  A1  B1  C1
        2  A2  B2  C2
```

此外，我们将创建一个快速类，允许我们并排显示多个`DataFrame`。该代码利用了特殊的`_repr_html_`方法，IPython/Jupyter 使用它来实现其丰富的对象显示：

```
In [3]: class display(object):
            """Display HTML representation of multiple objects"""
            template = """<div style="float: left; padding: 10px;">
            <p style='font-family:"Courier New", Courier, monospace'>{0}{1}
            """
            def __init__(self, *args):
                self.args = args

            def _repr_html_(self):
                return '\n'.join(self.template.format(a, eval(a)._repr_html_())
                                 for a in self.args)

            def __repr__(self):
                return '\n\n'.join(a + '\n' + repr(eval(a))
                                   for a in self.args)
```

随着我们在下一节继续讨论，它的使用将变得更加清晰。

#### 回顾：NumPy 数组的拼接

`Series`和`DataFrame`对象的拼接行为类似于 NumPy 数组的拼接，这可以通过`np.concatenate`函数来完成，如第 5 章中所讨论的。回顾一下，使用它，你可以将两个或多个数组的内容组合成一个数组：

```
In [4]: x = [1, 2, 3]
        y = [4, 5, 6]
        z = [7, 8, 9]
        np.concatenate([x, y, z])
Out[4]: array([1, 2, 3, 4, 5, 6, 7, 8, 9])
```

第一个参数是要拼接的数组的列表或元组。此外，在多维数组的情况下，它接受一个`axis`关键字，允许你指定结果将沿哪个轴进行拼接：

```
In [5]: x = [[1, 2],
             [3, 4]]
        np.concatenate([x, x], axis=1)
Out[5]: array([[1, 2, 1, 2],
               [3, 4, 3, 4]])
```

#### 使用 pd.concat 进行简单拼接

`pd.concat`函数提供了与`np.concatenate`类似的语法，但包含了许多我们稍后将讨论的选项：

```
# Signature in Pandas v1.3.5
pd.concat(objs, axis=0, join='outer', ignore_index=False, keys=None,
          levels=None, names=None, verify_integrity=False,
          sort=False, copy=True)
```

`pd.concat`可用于`Series`或`DataFrame`对象的简单拼接，就像`np.concatenate`可用于数组的简单拼接一样：

```
In [6]: ser1 = pd.Series(['A', 'B', 'C'], index=[1, 2, 3])
        ser2 = pd.Series(['D', 'E', 'F'], index=[4, 5, 6])
        pd.concat([ser1, ser2])
Out[6]: 1    A
        2    B
        3    C
        4    D
        5    E
        6    F
        dtype: object
```

它也适用于拼接更高维度的对象，如`DataFrame`：

```
In [7]: df1 = make_df('AB', [1, 2])
        df2 = make_df('AB', [3, 4])
        display('df1', 'df2', 'pd.concat([df1, df2])')
Out[7]: df1           df2           pd.concat([df1, df2])
            A   B         A   B         A   B
        1  A1  B1     3  A3  B3     1  A1  B1
        2  A2  B2     4  A4  B4     2  A2  B2
                                    3  A3  B3
                                    4  A4  B4
```

它的默认行为是在`DataFrame`内按行拼接（即`axis=0`）。像`np.concatenate`一样，`pd.concat`允许指定拼接将沿哪个轴进行。考虑以下示例：

```
In [8]: df3 = make_df('AB', [0, 1])
        df4 = make_df('CD', [0, 1])
        display('df3', 'df4', "pd.concat([df3, df4], axis='columns')")
Out[8]: df3           df4           pd.concat([df3, df4], axis='columns')
            A   B         C   D         A   B   C   D
        0  A0  B0     0  C0  D0     0  A0  B0  C0  D0
        1  A1  B1     1  C1  D1     1  A1  B1  C1  D1
```

我们也可以等效地指定`axis=1`；这里我们使用了更直观的`axis='columns'`。

##### 重复索引

`np.concatenate`和`pd.concat`之间的一个重要区别是，Pandas 拼接会*保留索引*，即使结果会有重复的索引！考虑这个简短的例子：



#### 合并数据集：merge 与 join

##### 数组的连接

```
In [9]: x = make_df('AB', [0, 1])
        y = make_df('AB', [2, 3])
        y.index = x.index  # 使索引匹配
        display('x', 'y', 'pd.concat([x, y])')
Out[9]: x             y             pd.concat([x, y])
            A   B         A   B         A   B
        0  A0  B0     0  A2  B2     0  A0  B0
        1  A1  B1     1  A3  B3     1  A1  B1
                                    0  A2  B2
                                    1  A3  B3
```

请注意结果中重复的索引。虽然这在 `DataFrame` 中是有效的，但结果通常并不理想。`pd.concat` 提供了几种处理方式。

###### 将重复索引视为错误

如果你想简单地验证 `pd.concat` 结果中的索引没有重叠，可以包含 `verify_integrity` 标志。将其设置为 `True` 时，如果存在重复索引，连接操作将引发异常。下面是一个示例，为了清晰起见，我们将捕获并打印错误消息：

```
In [10]: try:
             pd.concat([x, y], verify_integrity=True)
         except ValueError as e:
             print("ValueError:", e)
ValueError: Indexes have overlapping values: Int64Index([0, 1], dtype='int64')
```

###### 忽略索引

有时索引本身并不重要，你更希望它被简单地忽略。可以使用 `ignore_index` 标志指定此选项。将其设置为 `True` 时，连接操作将为结果 `DataFrame` 创建一个新的整数索引：

```
In [11]: display('x', 'y', 'pd.concat([x, y], ignore_index=True)')
Out[11]: x              y             pd.concat([x, y], ignore_index=True)
             A   B          A   B         A   B
         0  A0  B0      0  A2  B2     0  A0  B0
         1  A1  B1      1  A3  B3     1  A1  B1
                                      2  A2  B2
                                      3  A3  B3
```

###### 添加多级索引键

另一个选项是使用 `keys` 选项为数据源指定标签；结果将是一个包含数据的具有层次化索引的序列：

```
In [12]: display('x', 'y', "pd.concat([x, y], keys=['x', 'y'])")
Out[12]: x              y             pd.concat([x, y], keys=['x', 'y'])
             A   B          A   B           A   B
         0  A0  B0      0  A2  B2     x 0  A0  B0
         1  A1  B1      1  A3  B3       1  A1  B1
                                      y 0  A2  B2
                                        1  A3  B3
```

我们可以使用第 17 章中讨论的工具，将这个具有多重索引的 `DataFrame` 转换为我们感兴趣的表示形式。

##### 带连接的连接

在我们刚刚看过的简短示例中，我们主要连接具有共享列名的 `DataFrame`。在实践中，来自不同来源的数据可能具有不同的列名集合，`pd.concat` 在这种情况下提供了几种选项。考虑以下两个 `DataFrame` 的连接，它们有一些（但不是全部！）共同的列：

```
In [13]: df5 = make_df('ABC', [1, 2])
         df6 = make_df('BCD', [3, 4])
         display('df5', 'df6', 'pd.concat([df5, df6])')
Out[13]: df5                df6                pd.concat([df5, df6])
             A   B   C          B   C   D         A   B   C    D
         1  A1  B1  C1      3  B3  C3  D3      1   A1  B1  C1  NaN
         2  A2  B2  C2      4  B4  C4  D4      2   A2  B2  C2  NaN
                                               3  NaN  B3  C3   D3
                                               4  NaN  B4  C4   D4
```

默认行为是用 NA 值填充没有可用数据的条目。要更改此行为，我们可以调整 `concat` 函数的 `join` 参数。默认情况下，连接是输入列的并集（`join='outer'`），但我们可以使用 `join='inner'` 将其更改为列的交集：

```
In [14]: display('df5', 'df6',
                 "pd.concat([df5, df6], join='inner')")
Out[14]: df5                df6
             A   B   C          B   C   D
         1  A1  B1  C1      3  B3  C3  D3
         2  A2  B2  C2      4  B4  C4  D4

         pd.concat([df5, df6], join='inner')
             B   C
         1  B1  C1
         2  B2  C2
         3  B3  C3
         4  B4  C4
```

另一个有用的模式是在连接之前使用 `reindex` 方法，以便更精细地控制要删除哪些列：

```
In [15]: pd.concat([df5, df6.reindex(df5.columns, axis=1)])
Out[15]:      A   B   C
         1   A1  B1  C1
         2   A2  B2  C2
         3  NaN  B3  C3
         4  NaN  B4  C4
```

##### append 方法

由于直接数组连接非常常见，`Series` 和 `DataFrame` 对象有一个 `append` 方法，可以用更少的按键完成相同的事情。例如，代替 `pd.concat([df1, df2])`，你可以使用 `df1.append(df2)`：

```
In [16]: display('df1', 'df2', 'df1.append(df2)')
Out[16]: df1            df2           df1.append(df2)
             A   B          A   B         A   B
         1  A1  B1      3  A3  B3     1  A1  B1
         2  A2  B2      4  A4  B4     2  A2  B2
                                      3  A3  B3
                                      4  A4  B4
```

请记住，与 Python 列表的 `append` 和 `extend` 方法不同，Pandas 中的 `append` 方法不会修改原始对象；相反，它创建一个包含组合数据的新对象。它也不是一个非常高效的方法，因为它涉及创建新的索引*和*数据缓冲区。因此，如果你计划执行多次 `append` 操作，通常最好构建一个 `DataFrame` 对象列表，然后将它们一次性传递给 `concat` 函数。

在下一章中，我们将探讨一种更强大的方法来组合来自多个来源的数据：`pd.merge` 中实现的数据库风格的合并/连接。有关 `concat`、`append` 和相关功能的更多信息，请参阅 [Pandas 文档中的“Merge, Join, Concatenate and Compare”](https://oreil.ly/cY16c)。

##### 关系代数

`pd.merge` 中实现的行为是*关系代数*的一个子集，关系代数是一组用于操作关系数据的形式化规则，构成了大多数数据库中可用操作的概念基础。关系代数方法的优势在于它提出了几个基本操作，这些操作成为对任何数据集进行更复杂操作的构建块。通过在数据库或其他程序中高效实现这些基本操作的词汇表，可以执行相当复杂的复合操作。

##### `display` 函数

为了方便起见，我们将在常规导入之后再次定义上一章中的 `display` 函数：

```
In [1]: import pandas as pd
        import numpy as np

        class display(object):
            """Display HTML representation of multiple objects"""
            template = """<div style="float: left; padding: 10px;">
            <p style='font-family:"Courier New", Courier, monospace'>{0}{1}
            """
            def __init__(self, *args):
                self.args = args

            def _repr_html_(self):
                return '\n'.join(self.template.format(a, eval(a)._repr_html_())
                                 for a in self.args)

            def __repr__(self):
                return '\n\n'.join(a + '\n' + repr(eval(a))
                                   for a in self.args)
```



Pandas 在 `pd.merge` 函数以及 `Series` 和 `DataFrame` 对象的 `join` 方法中实现了这些基本构建块。正如你将看到的，这些工具让你能够高效地链接来自不同来源的数据。

#### 连接的类型

`pd.merge` 函数实现了多种类型的连接：*一对一*、*多对一*和*多对多*。所有三种类型的连接都通过调用相同的 `pd.merge` 接口来访问；执行的连接类型取决于输入数据的形式。我们将从这三种合并类型的一些简单示例开始，稍后讨论详细选项。

##### 一对一连接

也许最简单的合并类型是一对一连接，它在许多方面类似于你在第 18 章中看到的按列连接。作为一个具体示例，考虑以下两个 `DataFrame` 对象，它们包含公司中几位员工的信息：

```
In [2]: df1 = pd.DataFrame({'employee': ['Bob', 'Jake', 'Lisa', 'Sue'],
                            'group': ['Accounting', 'Engineering',
                                      'Engineering', 'HR']})
        df2 = pd.DataFrame({'employee': ['Lisa', 'Bob', 'Jake', 'Sue'],
                            'hire_date': [2004, 2008, 2012, 2014]})
        display('df1', 'df2')
Out[2]: df1                         df2
          employee        group       employee  hire_date
        0      Bob   Accounting     0     Lisa       2004
        1     Jake  Engineering     1      Bob       2008
        2     Lisa  Engineering     2     Jake       2012
        3      Sue           HR     3      Sue       2014
```

要将这些信息合并到一个 `DataFrame` 中，我们可以使用 `pd.merge` 函数：

```
In [3]: df3 = pd.merge(df1, df2)
        df3
Out[3]:   employee        group  hire_date
        0      Bob   Accounting       2008
        1     Jake  Engineering       2012
        2     Lisa  Engineering       2004
        3      Sue           HR       2014
```

`pd.merge` 函数识别出每个 `DataFrame` 都有一个 `employee` 列，并自动使用此列作为键进行连接。合并的结果是一个新的 `DataFrame`，它组合了来自两个输入的信息。请注意，每个条目在列中的顺序不一定保持不变：在这种情况下，`employee` 列在 `df1` 和 `df2` 中的顺序不同，而 `pd.merge` 函数正确地处理了这一点。此外，请记住，合并通常会丢弃索引，除非是按索引合并的特殊情况（请参见稍后讨论的 `left_index` 和 `right_index` 关键字）。

##### 多对一连接

多对一连接是指两个键列之一包含重复条目的连接。对于多对一的情况，结果 `DataFrame` 将适当地保留这些重复条目。考虑以下多对一连接的示例：

```
In [4]: df4 = pd.DataFrame({'group': ['Accounting', 'Engineering', 'HR'],
                            'supervisor': ['Carly', 'Guido', 'Steve']})
        display('df3', 'df4', 'pd.merge(df3, df4)')
Out[4]: df3                                   df4
          employee        group  hire_date              group supervisor
        0      Bob   Accounting       2008      0   Accounting      Carly
        1     Jake  Engineering       2012      1  Engineering      Guido
        2     Lisa  Engineering       2004      2           HR      Steve
        3      Sue           HR       2014

        pd.merge(df3, df4)
          employee        group  hire_date supervisor
        0      Bob   Accounting       2008      Carly
        1     Jake  Engineering       2012      Guido
        2     Lisa  Engineering       2004      Guido
        3      Sue           HR       2014      Steve
```

结果 `DataFrame` 有一个额外的列，包含“主管”信息，其中信息根据输入的要求在一个或多个位置重复。

##### 多对多连接

多对多连接在概念上可能有点令人困惑，但仍然是明确定义的。如果左右数组中的键列都包含重复项，那么结果就是多对多合并。通过一个具体的例子，这一点可能会最清楚。考虑以下情况，我们有一个 `DataFrame` 显示与特定组相关联的一项或多项技能。

通过执行多对多连接，我们可以恢复与任何个人相关联的技能：

```
In [5]: df5 = pd.DataFrame({'group': ['Accounting', 'Accounting',
                                      'Engineering', 'Engineering', 'HR', 'HR'],
                            'skills': ['math', 'spreadsheets', 'software', 'math',
                                       'spreadsheets', 'organization']})
        display('df1', 'df5', "pd.merge(df1, df5)")
Out[5]: df1                       df5
        employee        group              group        skills
      0      Bob   Accounting     0   Accounting          math
      1     Jake  Engineering     1   Accounting  spreadsheets
      2     Lisa  Engineering     2  Engineering      software
      3      Sue           HR     3  Engineering          math
                                  4           HR  spreadsheets
                                  5           HR  organization

      pd.merge(df1, df5)
        employee        group        skills
      0      Bob   Accounting          math
      1      Bob   Accounting  spreadsheets
      2     Jake  Engineering      software
      3     Jake  Engineering          math
      4     Lisa  Engineering      software
      5     Lisa  Engineering          math
      6      Sue           HR  spreadsheets
      7      Sue           HR  organization
```

这三种类型的连接可以与其他 Pandas 工具结合使用，以实现广泛的功能。但在实践中，数据集很少像我们这里处理的那样干净。在下一节中，我们将考虑 `pd.merge` 提供的一些选项，这些选项使你能够调整连接操作的工作方式。

#### 指定合并键

我们已经看到了 `pd.merge` 的默认行为：它在两个输入之间查找一个或多个匹配的列名，并将其用作键。然而，通常列名不会如此完美地匹配，`pd.merge` 提供了多种选项来处理这种情况。

##### on 关键字

最简单的方法是，你可以使用 `on` 关键字显式指定键列的名称，该关键字接受一个列名或列名列表：

```
In [6]: display('df1', 'df2', "pd.merge(df1, df2, on='employee')")
Out[6]: df1                         df2
          employee        group       employee  hire_date
        0      Bob   Accounting     0     Lisa       2004
        1     Jake  Engineering     1      Bob       2008
        2     Lisa  Engineering     2     Jake       2012
        3      Sue           HR     3      Sue       2014

        pd.merge(df1, df2, on='employee')
          employee        group  hire_date
        0      Bob   Accounting       2008
        1     Jake  Engineering       2012
        2     Lisa  Engineering       2004
        3      Sue           HR       2014
```

此选项仅在左右 `DataFrame` 都具有指定的列名时才有效。

##### left_on 和 right_on 关键字

有时你可能希望合并两个具有不同列名的数据集；例如，我们可能有一个数据集，其中员工姓名标记为“name”而不是“employee”。在这种情况下，我们可以使用 `left_on` 和 `right_on` 关键字来指定两个列名：



#### 指定连接的集合运算

在前面的所有示例中，我们忽略了执行连接时的一个重要考虑因素：连接中使用的集合运算类型。当某个值出现在一个键列中但不在另一个键列中时，就会出现这种情况。考虑以下示例：

```
In [13]: df6 = pd.DataFrame({'name': ['Peter', 'Paul', 'Mary'],
                             'food': ['fish', 'beans', 'bread']},
                            columns=['name', 'food'])
         df7 = pd.DataFrame({'name': ['Mary', 'Joseph'],
                             'drink': ['wine', 'beer']},
                            columns=['name', 'drink'])
         display('df6', 'df7', 'pd.merge(df6, df7)')
Out[13]: df6                  df7
             name   food           name drink
         0  Peter   fish      0    Mary  wine
         1   Paul  beans      1  Joseph  beer
         2   Mary  bread

         pd.merge(df6, df7)
            name   food drink
         0  Mary  bread  wine
```

这里我们合并了两个数据集，它们只有一个共同的 "name" 条目：Mary。默认情况下，结果包含两个输入集合的*交集*；这就是所谓的*内连接*。我们可以使用 `how` 关键字显式指定这一点，其默认值为 `"inner"`：

```
In [14]: pd.merge(df6, df7, how='inner')
Out[14]:    name   food drink
         0  Mary  bread  wine
```

`how` 关键字的其他选项是 `'outer'`、`'left'` 和 `'right'`。*外连接*返回输入列的并集上的连接，并用 NA 填充缺失值：

```
In [15]: display('df6', 'df7', "pd.merge(df6, df7, how='outer')")
Out[15]: df6                  df7
             name   food           name drink
         0  Peter   fish      0    Mary  wine
         1   Paul  beans      1  Joseph  beer
         2   Mary  bread

         pd.merge(df6, df7, how='outer')
              name   food drink
         0   Peter   fish   NaN
         1    Paul  beans   NaN
         2    Mary  bread  wine
         3  Joseph    NaN  beer
```

*左连接*和*右连接*分别返回左输入条目和右输入条目上的连接。例如：

```
In [16]: display('df6', 'df7', "pd.merge(df6, df7, how='left')")
Out[16]: df6                  df7
             name   food           name drink
         0  Peter   fish      0    Mary  wine
         1   Paul  beans      1  Joseph  beer
         2   Mary  bread

         pd.merge(df6, df7, how='left')
             name   food drink
         0  Peter   fish   NaN
         1   Paul  beans   NaN
         2   Mary  bread  wine
```

输出行现在对应于左输入中的条目。使用 `how='right'` 的工作方式类似。

所有这些选项都可以直接应用于前面任何一种连接类型。

#### 重叠的列名：`suffixes` 关键字

最后，你可能会遇到两个输入 `DataFrame` 具有冲突列名的情况。考虑以下示例：

```
In [7]: df3 = pd.DataFrame({'name': ['Bob', 'Jake', 'Lisa', 'Sue'],
                            'salary': [70000, 80000, 120000, 90000]})
        display('df1', 'df3', 'pd.merge(df1, df3, left_on="employee",
                 right_on="name")')
Out[7]: df1                         df3
          employee        group        name  salary
        0      Bob   Accounting     0   Bob   70000
        1     Jake  Engineering     1  Jake   80000
        2     Lisa  Engineering     2  Lisa  120000
        3      Sue           HR     3   Sue   90000

        pd.merge(df1, df3, left_on="employee", right_on="name")
          employee        group  name  salary
        0      Bob   Accounting   Bob   70000
        1     Jake  Engineering  Jake   80000
        2     Lisa  Engineering  Lisa  120000
        3      Sue           HR   Sue   90000
```

结果中有一个多余的列，如果需要，我们可以删除它——例如，使用 `DataFrame.drop()` 方法：

```
In [8]: pd.merge(df1, df3, left_on="employee", right_on="name").drop('name', axis=1)
Out[8]:   employee        group  salary
        0      Bob   Accounting   70000
        1     Jake  Engineering   80000
        2     Lisa  Engineering  120000
        3      Sue           HR   90000
```

##### `left_index` 和 `right_index` 关键字

有时，你可能不想基于列进行合并，而是希望基于索引进行合并。例如，你的数据可能如下所示：

```
In [9]: df1a = df1.set_index('employee')
        df2a = df2.set_index('employee')
        display('df1a', 'df2a')
Out[9]: df1a                      df2a
                        group               hire_date
        employee                  employee
        Bob        Accounting     Lisa           2004
        Jake      Engineering     Bob            2008
        Lisa      Engineering     Jake           2012
        Sue                HR     Sue            2014
```

你可以通过在 `pd.merge()` 中指定 `left_index` 和/或 `right_index` 标志来使用索引作为合并的键：

```
In [10]: display('df1a', 'df2a',
                 "pd.merge(df1a, df2a, left_index=True, right_index=True)")
Out[10]: df1a                       df2a
                         group                hire_date
         employee                   employee
         Bob        Accounting      Lisa           2004
         Jake      Engineering      Bob            2008
         Lisa      Engineering      Jake           2012
         Sue                HR      Sue            2014

         pd.merge(df1a, df2a, left_index=True, right_index=True)
                         group  hire_date
         employee
         Bob        Accounting       2008
         Jake      Engineering       2012
         Lisa      Engineering       2004
         Sue                HR       2014
```

为了方便，Pandas 包含了 `DataFrame.join()` 方法，它无需额外的关键字即可执行基于索引的合并：

```
In [11]: df1a.join(df2a)
Out[11]:                 group  hire_date
         employee
         Bob        Accounting       2008
         Jake      Engineering       2012
         Lisa      Engineering       2004
         Sue                HR       2014
```

如果你想混合索引和列，可以将 `left_index` 与 `right_on` 或 `left_on` 与 `right_index` 结合使用，以获得所需的行为：

```
In [12]: display('df1a', 'df3', "pd.merge(df1a, df3, left_index=True,
                  right_on='name')")
Out[12]: df1a                       df3
                         group      name  salary
         employee                   0   Bob   70000
         Bob        Accounting      1  Jake   80000
         Jake      Engineering      2  Lisa  120000
         Lisa      Engineering      3   Sue   90000
         Sue                HR

         pd.merge(df1a, df3, left_index=True, right_on='name')
                  group  name  salary
         0   Accounting   Bob   70000
         1  Engineering  Jake   80000
         2  Engineering  Lisa  120000
         3           HR   Sue   90000
```

所有这些选项也适用于多个索引和/或多个列；此行为的接口非常直观。有关更多信息，请参阅 Pandas 文档中的 ["Merge, Join, and Concatenate" 部分](https://oreil.ly/ffyAp)。




#### 示例：美国各州数据

合并与连接操作在组合来自不同来源的数据时最为常见。这里我们将以一些[关于美国各州及其人口的数据](https://oreil.ly/aq6Xb)为例进行说明：

```
In [19]: # 以下是下载数据的命令
         # repo = "https://raw.githubusercontent.com/jakevdp/data-USstates/master"
         # !cd data && curl -O {repo}/state-population.csv
         # !cd data && curl -O {repo}/state-areas.csv
         # !cd data && curl -O {repo}/state-abbrevs.csv
```

让我们使用 Pandas 的 `read_csv` 函数查看这三个数据集：

```
In [20]: pop = pd.read_csv('data/state-population.csv')
         areas = pd.read_csv('data/state-areas.csv')
         abbrevs = pd.read_csv('data/state-abbrevs.csv')

         display('pop.head()', 'areas.head()', 'abbrevs.head()')
Out[20]: pop.head()
           state/region     ages  year  population
         0           AL  under18  2012   1117489.0
         1           AL    total  2012   4817528.0
         2           AL  under18  2010   1130966.0
         3           AL    total  2010   4785570.0
         4           AL  under18  2011   1125763.0

         areas.head()
                 state  area (sq. mi)
         0     Alabama          52423
         1      Alaska         656425
         2     Arizona         114006
         3    Arkansas          53182
         4  California         163707

         abbrevs.head()
                 state abbreviation
         0     Alabama           AL
         1      Alaska           AK
         2     Arizona           AZ
         3    Arkansas           AR
         4  California           CA
```

根据这些信息，假设我们想计算一个相对直接的结果：按 2010 年人口密度对美国各州和地区进行排名。我们显然拥有计算此结果所需的数据，但必须组合这些数据集才能完成。

我们将从一个多对一的合并开始，这将为我们提供人口 `DataFrame` 中的完整州名。我们希望基于 `pop` 的 `state/region` 列和 `abbrevs` 的 `abbreviation` 列进行合并。我们将使用 `how='outer'` 以确保不会因标签不匹配而丢弃任何数据：

```
In [21]: merged = pd.merge(pop, abbrevs, how='outer',
                           left_on='state/region', right_on='abbreviation')
         merged = merged.drop('abbreviation', axis=1) # 删除重复信息
         merged.head()
Out[21]:   state/region     ages  year  population    state
         0           AL  under18  2012   1117489.0  Alabama
         1           AL    total  2012   4817528.0  Alabama
         2           AL  under18  2010   1130966.0  Alabama
         3           AL    total  2010   4785570.0  Alabama
         4           AL  under18  2011   1125763.0  Alabama
```

让我们仔细检查是否存在任何不匹配，我们可以通过查找包含空值的行来实现：

```
In [22]: merged.isnull().any()
Out[22]: state/region    False
         ages            False
         year            False
         population       True
         state            True
         dtype: bool
```

一些 `population` 值为空；让我们找出这些是哪些！

```
In [23]: merged[merged['population'].isnull()].head()
Out[23]:      state/region     ages  year  population state
         2448           PR  under18  1990         NaN   NaN
         2449           PR    total  1990         NaN   NaN
         2450           PR    total  1991         NaN   NaN
         2451           PR  under18  1991         NaN   NaN
         2452           PR    total  1993         NaN   NaN
```

看起来所有空的人口值都来自 2000 年之前的波多黎各；这很可能是因为原始数据源中没有提供这些数据。

更重要的是，我们看到一些新的 `state` 条目也是空的，这意味着在 `abbrevs` 键中没有对应的条目！让我们找出哪些地区缺少这种匹配：

```
In [24]: merged.loc[merged['state'].isnull(), 'state/region'].unique()
Out[24]: array(['PR', 'USA'], dtype=object)
```

我们可以快速推断出问题所在：我们的人口数据包含了波多黎各（`PR`）和整个美国（`USA`）的条目，而这些条目并未出现在州缩写键中。我们可以通过填充适当的条目来快速修复这些问题：

```
In [25]: merged.loc[merged['state/region'] == 'PR', 'state'] = 'Puerto Rico'
         merged.loc[merged['state/region'] == 'USA', 'state'] = 'United States'
         merged.isnull().any()
Out[25]: state/region    False
         ages            False
         year            False
         population       True
         state           False
         dtype: bool
```

`state` 列中不再有空值：我们准备就绪！

现在我们可以使用类似的程序将结果与面积数据合并。检查我们的结果，我们希望基于两个数据集中的 `state` 列进行连接：

```
In [26]: final = pd.merge(merged, areas, on='state', how='left')
         final.head()
Out[26]:   state/region     ages  year  population    state  area (sq. mi)
         0           AL  under18  2012   1117489.0  Alabama        52423.0
         1           AL    total  2012   4817528.0  Alabama        52423.0
         2           AL  under18  2010   1130966.0  Alabama        52423.0
         3           AL    total  2010   4785570.0  Alabama        52423.0
         4           AL  under18  2011   1125763.0  Alabama        52423.0
```

再次，让我们检查空值以查看是否存在任何不匹配：

```
In [27]: final.isnull().any()
Out[27]: state/region     False
         ages             False
         year             False
         population        True
         state            False
         area (sq. mi)     True
         dtype: bool
```

`area` 列中存在空值；我们可以查看哪些地区在此被忽略了：

```
In [28]: final['state'][final['area (sq. mi)'].isnull()].unique()
Out[28]: array(['United States'], dtype=object)
```




我们看到，我们的`areas` `DataFrame`并未包含整个美国的面积。我们可以插入适当的值（例如，使用所有州面积的总和），但在本例中，我们只需删除空值，因为整个美国的人口密度与我们当前的讨论无关：

```
In [29]: final.dropna(inplace=True)
         final.head()
Out[29]:   state/region     ages  year  population    state  area (sq. mi)
         0           AL  under18  2012   1117489.0  Alabama        52423.0
         1           AL    total  2012   4817528.0  Alabama        52423.0
         2           AL  under18  2010   1130966.0  Alabama        52423.0
         3           AL    total  2010   4785570.0  Alabama        52423.0
         4           AL  under18  2011   1125763.0  Alabama        52423.0
```

现在我们拥有了所有需要的数据。为了回答我们感兴趣的问题，让我们首先选择对应于 2010 年和总人口的数据部分。我们将使用`query`函数快速完成此操作（这需要安装 NumExpr 包；参见第 24 章）：

```
In [30]: data2010 = final.query("year == 2010 & ages == 'total'")
         data2010.head()
Out[30]:     state/region   ages  year  population       state  area (sq. mi)
         3             AL  total  2010   4785570.0     Alabama        52423.0
         91            AK  total  2010    713868.0      Alaska       656425.0
         101           AZ  total  2010   6408790.0     Arizona       114006.0
         189           AR  total  2010   2922280.0    Arkansas        53182.0
         197           CA  total  2010  37333601.0  California       163707.0
```

现在让我们计算人口密度并按顺序显示。我们将首先按州重新索引数据，然后计算结果：

```
In [31]: data2010.set_index('state', inplace=True)
         density = data2010['population'] / data2010['area (sq. mi)']
```

```
In [32]: density.sort_values(ascending=False, inplace=True)
         density.head()
Out[32]: state
         District of Columbia    8898.897059
         Puerto Rico             1058.665149
         New Jersey              1009.253268
         Rhode Island             681.339159
         Connecticut              645.600649
         dtype: float64
```

结果是美国各州（加上华盛顿特区和波多黎各）按其 2010 年人口密度（每平方英里居民数）排序的排名。我们可以看到，该数据集中人口密度最高的地区是华盛顿特区（即哥伦比亚特区）；在各州中，密度最高的是新泽西州。

我们也可以查看列表的末尾：

```
In [33]: density.tail()
Out[33]: state
         South Dakota    10.583512
         North Dakota     9.537565
         Montana          6.736171
         Wyoming          5.768079
         Alaska           1.087509
         dtype: float64
```

我们看到，迄今为止人口密度最低的州是阿拉斯加，平均每平方英里略多于一名居民。

当试图使用真实世界的数据源回答问题时，这种类型的数据合并是一项常见任务。我希望这个例子能让你了解一些结合我们已涵盖的工具以从数据中获得洞见的方法！

### 第 20 章 聚合与分组

许多数据分析任务的一个基本部分是高效汇总：计算诸如`sum`、`mean`、`median`、`min`和`max`之类的聚合，其中单个数字总结了可能很大的数据集的某些方面。在本章中，我们将探索 Pandas 中的聚合，从类似于我们在 NumPy 数组上看到的简单操作，到基于`groupby`概念的更复杂操作。

为方便起见，我们将使用与前几章相同的`display`魔术函数：

```
In [1]: import numpy as np
        import pandas as pd

        class display(object):
            """Display HTML representation of multiple objects"""
            template = """<div style="float: left; padding: 10px;">
            <p style='font-family:"Courier New", Courier, monospace'>{0}{1}
            """
            def __init__(self, *args):
                self.args = args

            def _repr_html_(self):
                return '\n'.join(self.template.format(a, eval(a)._repr_html_())
                                 for a in self.args)

            def __repr__(self):
                return '\n\n'.join(a + '\n' + repr(eval(a))
                                   for a in self.args)
```

#### 行星数据

这里我们将使用行星数据集，可通过[Seaborn 包](http://seaborn.pydata.org)获取（参见第 36 章）。它提供了天文学家在其他恒星周围发现的行星（称为*系外行星*，简称*外行星*）的信息。可以通过简单的 Seaborn 命令下载：

```
In [2]: import seaborn as sns
        planets = sns.load_dataset('planets')
        planets.shape
Out[2]: (1035, 6)
```

```
In [3]: planets.head()
Out[3]:             method  number  orbital_period   mass  distance  year
        0  Radial Velocity       1         269.300   7.10     77.40  2006
        1  Radial Velocity       1         874.774   2.21     56.95  2008
        2  Radial Velocity       1         763.000   2.60     19.84  2011
        3  Radial Velocity       1         326.030  19.40    110.62  2007
        4  Radial Velocity       1         516.220  10.50    119.47  2009
```

这包含了截至 2014 年发现的超过一千颗系外行星的一些详细信息。

#### Pandas 中的简单聚合

在第 7 章中，我们探索了 NumPy 数组可用的一些数据聚合。与一维 NumPy 数组一样，对于 Pandas `Series`，聚合返回单个值：

```
In [4]: rng = np.random.RandomState(42)
        ser = pd.Series(rng.rand(5))
        ser
Out[4]: 0    0.374540
        1    0.950714
        2    0.731994
        3    0.598658
        4    0.156019
        dtype: float64
```

```
In [5]: ser.sum()
Out[5]: 2.811925491708157
```

```
In [6]: ser.mean()
Out[6]: 0.5623850983416314
```

对于`DataFrame`，默认情况下聚合返回每列内的结果：

```
In [7]: df = pd.DataFrame({'A': rng.rand(5),
                           'B': rng.rand(5)})
        df
Out[7]:           A         B
        0  0.155995  0.020584
        1  0.058084  0.969910
        2  0.866176  0.832443
        3  0.601115  0.212339
        4  0.708073  0.181825
```

```
In [8]: df.mean()
Out[8]: A    0.477888
        B    0.443420
        dtype: float64
```

通过指定`axis`参数，你可以改为在每行内进行聚合：

```
In [9]: df.mean(axis='columns')
Out[9]: 0    0.088290
        1    0.513997
        2    0.849309
        3    0.406727
        4    0.444949
        dtype: float64
```

Pandas `Series`和`DataFrame`对象包含第 7 章中提到的所有常见聚合；此外，还有一个便捷方法`describe`，它计算每列的几个常见聚合并返回结果。让我们在行星数据上使用它，目前先删除包含缺失值的行：



```
In [10]: planets.dropna().describe()
Out[10]:           number  orbital_period        mass    distance         year
         count  498.00000      498.000000  498.000000  498.000000   498.000000
         mean     1.73494      835.778671    2.509320   52.068213  2007.377510
         std      1.17572     1469.128259    3.636274   46.596041     4.167284
         min      1.00000        1.328300    0.003600    1.350000  1989.000000
         25%      1.00000       38.272250    0.212500   24.497500  2005.000000
         50%      1.00000      357.000000    1.245000   39.940000  2009.000000
         75%      2.00000      999.600000    2.867500   59.332500  2011.000000
         max      6.00000    17337.500000   25.000000  354.000000  2014.000000
```

此方法有助于我们理解数据集的整体属性。例如，我们从 `year` 列中看到，尽管系外行星的发现可以追溯到 1989 年，但数据集中有一半的行星直到 2010 年或之后才被发现。这在很大程度上要归功于*开普勒*任务，该任务旨在使用专门设计的太空望远镜寻找其他恒星周围的凌日行星。

表 20-1 总结了其他一些内置的 Pandas 聚合方法。

表 20-1. Pandas 聚合方法列表

| 聚合 | 返回值 |
| --- | --- |
| `count` | 项目总数 |
| `first`, `last` | 第一个和最后一个项目 |
| `mean`, `median` | 均值和中位数 |
| `min`, `max` | 最小值和最大值 |
| `std`, `var` | 标准差和方差 |
| `mad` | 平均绝对偏差 |
| `prod` | 所有项目的乘积 |
| `sum` | 所有项目的总和 |

这些都是 `DataFrame` 和 `Series` 对象的方法。

然而，要更深入地了解数据，简单的聚合通常是不够的。数据摘要的下一级是 `groupby` 操作，它允许你快速高效地计算数据子集的聚合。

#### groupby：拆分、应用、合并

简单的聚合可以让你对数据集有一个大致的了解，但我们通常更倾向于根据某些标签或索引进行条件聚合：这在所谓的 `groupby` 操作中实现。"group by" 这个名称来源于 SQL 数据库语言中的一个命令，但或许更富有启发性的是用 Rstats 名人 Hadley Wickham 首创的术语来思考它：*拆分、应用、合并*。

##### 拆分、应用、合并

这种拆分-应用-合并操作的一个典型例子，其中"应用"是求和聚合，如 图 20-1 所示。

图 20-1 展示了 `groupby` 操作所完成的工作：

*   *拆分*步骤涉及根据指定键的值拆分和分组一个 `DataFrame`。

*   *应用*步骤涉及在每个组内计算某个函数，通常是聚合、转换或过滤。

*   *合并*步骤将这些操作的结果合并到一个输出数组中。

![pdsh2 2001](img/pdsh2_2001.png)

###### 图 20-1. groupby 操作的可视化表示^(1)

虽然这当然可以使用前面介绍的掩码、聚合和合并命令的某种组合手动完成，但一个重要的认识是*中间拆分不需要显式实例化*。相反，`groupby` 可以（通常）在单次遍历数据时完成此操作，在过程中更新每个组的总和、均值、计数、最小值或其他聚合值。`groupby` 的强大之处在于它抽象了这些步骤：用户无需考虑计算在底层*如何*完成，而是可以将*操作视为一个整体*。

作为一个具体的例子，让我们看看如何使用 Pandas 进行下表所示的计算。我们将从创建输入 `DataFrame` 开始：

```
In [11]: df = pd.DataFrame({'key': ['A', 'B', 'C', 'A', 'B', 'C'],
                            'data': range(6)}, columns=['key', 'data'])
         df
Out[11]:  key  data
         0   A     0
         1   B     1
         2   C     2
         3   A     3
         4   B     4
         5   C     5
```

最基本的拆分-应用-合并操作可以使用 `DataFrame` 的 `groupby` 方法计算，传入所需键列的名称：

```
In [12]: df.groupby('key')
Out[12]: <pandas.core.groupby.generic.DataFrameGroupBy object at 0x11d241e20>
```

注意，返回的是一个 `DataFrameGroupBy` 对象，而不是一组 `DataFrame` 对象。这个对象是魔法所在：你可以将其视为 `DataFrame` 的一个特殊视图，它准备深入分组，但在应用聚合之前不进行任何实际计算。这种"惰性求值"方法意味着常见的聚合可以高效地实现，对用户几乎是透明的。

要产生结果，我们可以对此 `DataFrameGroupBy` 对象应用一个聚合，它将执行适当的 apply/combine 步骤以产生所需的结果：

```
In [13]: df.groupby('key').sum()
Out[13]:      data
         key
         A       3
         B       5
         C       7
```

`sum` 方法只是这里的一种可能性；你可以应用大多数 Pandas 或 NumPy 聚合函数，以及大多数 `DataFrame` 操作，正如你将在接下来的讨论中看到的那样。

##### GroupBy 对象

`GroupBy` 对象是一个灵活的抽象：在许多方面，它可以简单地被视为 `DataFrame` 的集合，尽管它在底层做了更复杂的事情。让我们看一些使用行星数据的例子。

`GroupBy` 提供的最重要的操作可能是*聚合*、*过滤*、*转换*和*应用*。我们将在下一节更全面地讨论每一个，但在那之前，让我们看看一些可以与基本 `GroupBy` 操作一起使用的其他功能。

###### 列索引

`GroupBy` 对象支持与 `DataFrame` 相同的列索引方式，并返回一个修改后的 `GroupBy` 对象。例如：

```
In [14]: planets.groupby('method')
Out[14]: <pandas.core.groupby.generic.DataFrameGroupBy object at 0x11d1bc820>
```

```
In [15]: planets.groupby('method')['orbital_period']
Out[15]: <pandas.core.groupby.generic.SeriesGroupBy object at 0x11d1bcd60>
```

这里我们通过引用列名从原始 `DataFrame` 组中选择了一个特定的 `Series` 组。与 `GroupBy` 对象一样，在我们调用某个聚合之前不会进行计算：

```
In [16]: planets.groupby('method')['orbital_period'].median()
Out[16]: method
         Astrometry                         631.180000
         Eclipse Timing Variations         4343.500000
         Imaging                          27500.000000
         Microlensing                      3300.000000
         Orbital Brightness Modulation        0.342887
         Pulsar Timing                       66.541900
         Pulsation Timing Variations       1170.000000
         Radial Velocity                    360.200000
         Transit                              5.714932
         Transit Timing Variations           57.011000
         Name: orbital_period, dtype: float64
```

这给出了每种方法所敏感的轨道周期（以天为单位）的大致规模概念。

###### 遍历组

`GroupBy` 对象支持直接遍历组，将每个组作为 `Series` 或 `DataFrame` 返回：



```
In [17]: for (method, group) in planets.groupby('method'):
             print("{0:30s} shape={1}".format(method, group.shape))
Out[17]: Astrometry                     shape=(2, 6)
         Eclipse Timing Variations      shape=(9, 6)
         Imaging                        shape=(38, 6)
         Microlensing                   shape=(23, 6)
         Orbital Brightness Modulation  shape=(3, 6)
         Pulsar Timing                  shape=(5, 6)
         Pulsation Timing Variations    shape=(1, 6)
         Radial Velocity                shape=(553, 6)
         Transit                        shape=(397, 6)
         Transit Timing Variations      shape=(4, 6)
```

这对于手动检查各组以进行调试很有用，但使用内置的 `apply` 功能通常要快得多，我们稍后将讨论这一点。

###### 分派方法

通过一些 Python 类的魔法，`GroupBy` 对象未显式实现的任何方法都会被传递并调用到各组上，无论它们是 `DataFrame` 还是 `Series` 对象。例如，使用 `describe` 方法等同于在表示每个组的 `DataFrame` 上调用 `describe`：

```
In [18]: planets.groupby('method')['year'].describe().unstack()
Out[18]:        method
         count  Astrometry                          2.0
                Eclipse Timing Variations           9.0
                Imaging                            38.0
                Microlensing                       23.0
                Orbital Brightness Modulation       3.0
                                                  ...
         max    Pulsar Timing                    2011.0
                Pulsation Timing Variations      2007.0
                Radial Velocity                  2014.0
                Transit                          2014.0
                Transit Timing Variations        2014.0
         Length: 80, dtype: float64
```

查看此表有助于我们更好地理解数据：例如，直到 2014 年，绝大多数行星是通过径向速度法和凌日法发现的，尽管后者方法在最近才变得普遍。最新的方法似乎是凌日计时变化法和轨道亮度调制法，它们直到 2011 年才被用于发现新行星。

请注意，这些分派方法是应用于*每个单独的组*，然后结果在 `GroupBy` 中组合并返回。同样，任何有效的 `DataFrame`/`Series` 方法都可以以类似的方式在相应的 `GroupBy` 对象上调用。

##### 聚合、过滤、转换、应用

前面的讨论集中在用于合并操作的聚合上，但还有更多可用的选项。特别是，`GroupBy` 对象具有 `aggregate`、`filter`、`transform` 和 `apply` 方法，这些方法在组合分组数据之前高效地实现各种有用的操作。

为了以下小节的目的，我们将使用这个 `DataFrame`：

```
In [19]: rng = np.random.RandomState(0)
         df = pd.DataFrame({'key': ['A', 'B', 'C', 'A', 'B', 'C'],
                            'data1': range(6),
                            'data2': rng.randint(0, 10, 6)},
                            columns = ['key', 'data1', 'data2'])
         df
Out[19]:   key  data1  data2
         0   A      0      5
         1   B      1      0
         2   C      2      3
         3   A      3      3
         4   B      4      7
         5   C      5      9
```

###### 聚合

你现在熟悉了使用 `sum`、`median` 等的 `GroupBy` 聚合，但 `aggregate` 方法提供了更大的灵活性。它可以接受一个字符串、一个函数或它们的列表，并一次性计算所有聚合。这是一个结合了所有这些的快速示例：

```
In [20]: df.groupby('key').aggregate(['min', np.median, max])
Out[20]:     data1            data2
               min median max   min median max
         key
         A       0    1.5   3     3    4.0   5
         B       1    2.5   4     0    3.5   7
         C       2    3.5   5     3    6.0   9
```

另一个常见的模式是传递一个字典，将列名映射到要应用于该列的操作：

```
In [21]: df.groupby('key').aggregate({'data1': 'min',
                                      'data2': 'max'})
Out[21]:      data1  data2
         key
         A        0      5
         B        1      7
         C        2      9
```

###### 过滤

过滤操作允许你根据组属性删除数据。例如，我们可能想保留所有标准差大于某个临界值的组：

```
In [22]: def filter_func(x):
             return x['data2'].std() > 4

         display('df', "df.groupby('key').std()",
                 "df.groupby('key').filter(filter_func)")
Out[22]: df                         df.groupby('key').std()
           key  data1  data2           data1     data2
         0   A      0      5        key
         1   B      1      0        A    2.12132  1.414214
         2   C      2      3        B    2.12132  4.949747
         3   A      3      3        C    2.12132  4.242641
         4   B      4      7
         5   C      5      9

         df.groupby('key').filter(filter_func)
           key  data1  data2
         1   B      1      0
         2   C      2      3
         4   B      4      7
         5   C      5      9
```

过滤函数应返回一个布尔值，指定该组是否通过过滤。这里，因为 A 组的标准差不大于 4，所以它从结果中被删除了。

###### 转换

虽然聚合必须返回数据的缩减版本，但转换可以返回完整数据的某种转换版本以重新组合。对于这样的转换，输出与输入具有相同的形状。一个常见的例子是通过减去组均值来使数据居中：

```
In [23]: def center(x):
             return x - x.mean()
         df.groupby('key').transform(center)
Out[23]:    data1  data2
         0   -1.5    1.0
         1   -1.5   -3.5
         2   -1.5   -3.0
         3    1.5   -1.0
         4    1.5    3.5
         5    1.5    3.0
```

###### apply 方法

`apply` 方法允许你将任意函数应用于组结果。该函数应接受一个 `DataFrame` 并返回一个 Pandas 对象（例如 `DataFrame`、`Series`）或一个标量；合并步骤的行为将根据返回的输出类型进行调整。

例如，这是一个 `apply` 操作，它通过第二列的和来规范化第一列：

```
In [24]: def norm_by_data2(x):
             # x is a DataFrame of group values
             x['data1'] /= x['data2'].sum()
             return x

         df.groupby('key').apply(norm_by_data2)
Out[24]:   key     data1  data2
         0   A  0.000000      5
         1   B  0.142857      0
         2   C  0.166667      3
         3   A  0.375000      3
         4   B  0.571429      7
         5   C  0.416667      9
```

`GroupBy` 中的 `apply` 是灵活的：唯一的标准是函数接受一个 `DataFrame` 并返回一个 Pandas 对象或标量。中间你做什么由你决定！

##### 指定分割键

在前面展示的简单示例中，我们根据单个列名分割 `DataFrame`。这只是定义组的众多选项之一，我们将在这里介绍一些其他指定组的选项。

###### 提供分组键的列表、数组、序列或索引

键可以是任何长度与 `DataFrame` 匹配的序列或列表。例如：

```
In [25]: L = [0, 1, 0, 1, 2, 0]
         df.groupby(L).sum()
Out[25]:    data1  data2
         0      7     17
         1      4      3
         2      4      7
```

当然，这意味着还有另一种更冗长的方式来完成之前的 `df.groupby('key')`：



```
In [26]: df.groupby(df['key']).sum()
Out[26]:      data1  data2
         key
         A        3      8
         B        5      7
         C        7     12
```

###### 将索引映射到分组的字典或序列

另一种方法是提供一个字典，将索引值映射到分组键：

```
In [27]: df2 = df.set_index('key')
         mapping = {'A': 'vowel', 'B': 'consonant', 'C': 'consonant'}
         display('df2', 'df2.groupby(mapping).sum()')
Out[27]: df2                    df2.groupby(mapping).sum()
             data1  data2                  data1  data2
         key                    key
         A        0      5      consonant     12     19
         B        1      0      vowel          3      8
         C        2      3
         A        3      3
         B        4      7
         C        5      9
```

###### 任何 Python 函数

与映射类似，你可以传递任何 Python 函数，该函数将输入索引值并输出分组：

```
In [28]: df2.groupby(str.lower).mean()
Out[28]:      data1  data2
         key
         a      1.5    4.0
         b      2.5    3.5
         c      3.5    6.0
```

###### 有效键的列表

此外，上述任何键选择都可以组合起来，对多级索引进行分组：

```
In [29]: df2.groupby([str.lower, mapping]).mean()
Out[29]:                data1  data2
         key key
         a   vowel        1.5    4.0
         b   consonant    2.5    3.5
         c   consonant    3.5    6.0
```

##### 分组示例

举个例子，用几行 Python 代码，我们可以将所有这些结合起来，按方法和年代统计发现的行星数量：

```
In [30]: decade = 10 * (planets['year'] // 10)
         decade = decade.astype(str) + 's'
         decade.name = 'decade'
         planets.groupby(['method', decade])['number'].sum().unstack().fillna(0)
Out[30]: decade                         1980s  1990s  2000s  2010s
         method
         Astrometry                       0.0    0.0    0.0    2.0
         Eclipse Timing Variations        0.0    0.0    5.0   10.0
         Imaging                          0.0    0.0   29.0   21.0
         Microlensing                     0.0    0.0   12.0   15.0
         Orbital Brightness Modulation    0.0    0.0    0.0    5.0
         Pulsar Timing                    0.0    9.0    1.0    1.0
         Pulsation Timing Variations      0.0    0.0    1.0    0.0
         Radial Velocity                  1.0   52.0  475.0  424.0
         Transit                          0.0    0.0   64.0  712.0
         Transit Timing Variations        0.0    0.0    0.0    9.0
```

这展示了在研究真实数据集时，结合我们迄今为止讨论过的许多操作的强大之处：我们能够快速粗略地了解在首次发现之后的岁月里，系外行星是何时以及如何被探测到的。

我建议深入研究这几行代码，并评估每个步骤，以确保你完全理解它们对结果做了什么。这无疑是一个有些复杂的例子，但理解这些部分将为你提供类似探索自己数据的手段。

^(1) 生成此图的代码可在[在线附录](https://oreil.ly/zHqzu)中找到。

### 第 21 章. 数据透视表

我们已经看到 `groupby` 抽象如何让我们探索数据集中的关系。*数据透视表*是一种类似的操作，在电子表格和其他处理表格数据的程序中很常见。数据透视表以简单的列式数据作为输入，并将条目分组到一个二维表中，该表提供数据的多维汇总。数据透视表和 `groupby` 之间的区别有时会引起混淆；对我来说，将数据透视表视为 `groupby` 聚合的*多维*版本会有所帮助。也就是说，你进行拆分-应用-合并，但拆分和合并都发生在二维网格上，而不仅仅是一维索引上。

#### 数据透视表的动机

对于本节中的示例，我们将使用 *Titanic* 号乘客数据库，该数据库可通过 Seaborn 库获得（参见第 36 章）：

```
In [1]: import numpy as np
        import pandas as pd
        import seaborn as sns
        titanic = sns.load_dataset('titanic')
```

```
In [2]: titanic.head()
Out[2]:    survived  pclass     sex   age  sibsp  parch     fare embarked  class  \
        0         0       3    male  22.0      1      0   7.2500        S  Third
        1         1       1  female  38.0      1      0  71.2833        C  First
        2         1       3  female  26.0      0      0   7.9250        S  Third
        3         1       1  female  35.0      1      0  53.1000        S  First
        4         0       3    male  35.0      0      0   8.0500        S  Third
```

```
 who  adult_male deck  embark_town alive  alone
        0    man        True  NaN  Southampton    no  False
        1  woman       False    C    Cherbourg   yes  False
        2  woman       False  NaN  Southampton   yes   True
        3  woman       False    C  Southampton   yes  False
        4    man        True  NaN  Southampton    no   True
```

如输出所示，这包含了关于那次不幸航行中每位乘客的许多数据点，包括性别、年龄、舱位、支付的费用等等。

#### 手动创建数据透视表

为了开始更深入地了解这些数据，我们可能会首先根据性别、生存状态或其某种组合进行分组。如果你阅读了上一章，你可能会倾向于应用 `groupby` 操作——例如，让我们看看按性别划分的生存率：

```
In [3]: titanic.groupby('sex')[['survived']].mean()
Out[3]:         survived
        sex
        female  0.742038
        male    0.188908
```

这给了我们一些初步的见解：总的来说，船上四分之三的女性幸存下来，而只有五分之一的男性幸存下来！

这很有用，但我们可能想更进一步，同时查看性别和，比如说，舱位的生存率。使用 `groupby` 的术语，我们可能会这样进行：我们首先按舱位和性别*分组*，然后*选择*生存状态，*应用*均值聚合，*合并*结果组，最后*展开*分层索引以揭示隐藏的多维性。代码如下：

```
In [4]: titanic.groupby(['sex', 'class'])['survived'].aggregate('mean').unstack()
Out[4]: class      First    Second     Third
        sex
        female  0.968085  0.921053  0.500000
        male    0.368852  0.157407  0.135447
```

这让我们更好地了解了性别和舱位如何影响生存，但代码开始显得有些混乱。虽然这个流程的每一步在我们之前讨论过的工具背景下都是合理的，但这一长串代码并不特别易于阅读或使用。这种二维的 `groupby` 非常常见，以至于 Pandas 包含了一个便捷例程 `pivot_table`，它可以简洁地处理这种类型的多维聚合。

#### 数据透视表语法

以下是使用 `DataFrame.pivot_table` 方法实现与上述操作等效的代码：

```
In [5]: titanic.pivot_table('survived', index='sex', columns='class', aggfunc='mean')
Out[5]: class      First    Second     Third
        sex
        female  0.968085  0.921053  0.500000
        male    0.368852  0.157407  0.135447
```

这比手动 `groupby` 方法更具可读性，并且产生相同的结果。正如你对 20 世纪初跨大西洋邮轮的预期，生存梯度有利于更高的舱位和数据中记录为女性的人。头等舱女性几乎肯定幸存（你好，Rose！），而只有大约八分之一的三等舱男性幸存（抱歉，Jack！）。

##### 多级数据透视表



## 数据透视表

与`groupby`类似，数据透视表中的分组可以通过多个层级和多种选项来指定。例如，我们可能希望将年龄作为第三个维度来考察。我们将使用`pd.cut`函数对年龄进行分箱：

```
In [6]: age = pd.cut(titanic['age'], [0, 18, 80])
        titanic.pivot_table('survived', ['sex', age], 'class')
Out[6]: class               First    Second     Third
        sex    age
        female (0, 18]   0.909091  1.000000  0.511628
               (18, 80]  0.972973  0.900000  0.423729
        male   (0, 18]   0.800000  0.600000  0.215686
               (18, 80]  0.375000  0.071429  0.133663
```

在处理列时，我们也可以应用相同的策略；让我们添加关于所付票价的信息，使用`pd.qcut`来自动计算分位数：

```
In [7]: fare = pd.qcut(titanic['fare'], 2)
        titanic.pivot_table('survived', ['sex', age], [fare, 'class'])
Out[7]: fare            (-0.001, 14.454]                     (14.454, 512.329]  \
        class                      First    Second     Third             First
        sex    age
        female (0, 18]               NaN  1.000000  0.714286          0.909091
               (18, 80]              NaN  0.880000  0.444444          0.972973
        male   (0, 18]               NaN  0.000000  0.260870          0.800000
               (18, 80]              0.0  0.098039  0.125000          0.391304

        fare
        class              Second     Third
        sex    age
        female (0, 18]   1.000000  0.318182
               (18, 80]  0.914286  0.391304
        male   (0, 18]   0.818182  0.178571
               (18, 80]  0.030303  0.192308
```

结果是一个具有层次化索引的四维聚合（参见第 17 章），以网格形式展示各值之间的关系。

##### 数据透视表的其他选项

`DataFrame.pivot_table`方法的完整调用签名如下：

```
# call signature as of Pandas 1.3.5
DataFrame.pivot_table(data, values=None, index=None, columns=None,
                      aggfunc='mean', fill_value=None, margins=False,
                      dropna=True, margins_name='All', observed=False,
                      sort=True)
```

我们已经看过了前三个参数的例子；这里我们将看看其余的一些参数。其中两个选项，`fill_value`和`dropna`，与缺失数据有关，并且相当直观；我将不在这里展示它们的例子。

`aggfunc`关键字控制应用何种类型的聚合，默认是均值。与`groupby`一样，聚合规范可以是一个表示几种常见选择的字符串（`'sum'`、`'mean'`、`'count'`、`'min'`、`'max'`等），也可以是一个实现聚合的函数（例如，`np.sum()`、`min()`、`sum()`等）。此外，它可以被指定为一个字典，将列映射到任何所需的选项：

```
In [8]: titanic.pivot_table(index='sex', columns='class',
                            aggfunc={'survived':sum, 'fare':'mean'})
Out[8]:               fare                       survived
        class        First     Second      Third    First Second Third
        sex
        female  106.125798  21.970121  16.118810       91     70    72
        male     67.226127  19.741782  12.661633       45     17    47
```

注意这里我们也省略了`values`关键字；当为`aggfunc`指定映射时，这会自动确定。

有时，计算每个分组的总和很有用。这可以通过`margins`关键字来完成：

```
In [9]: titanic.pivot_table('survived', index='sex', columns='class', margins=True)
Out[9]: class      First    Second     Third       All
        sex
        female  0.968085  0.921053  0.500000  0.742038
        male    0.368852  0.157407  0.135447  0.188908
        All     0.629630  0.472826  0.242363  0.383838
```

这里，它自动为我们提供了按性别划分的、与舱位无关的存活率，按舱位划分的、与性别无关的存活率，以及 38%的总体存活率。边际标签可以通过`margins_name`关键字指定；默认值为`"All"`。

#### 示例：出生率数据

作为另一个例子，让我们看看由疾病控制中心（CDC）提供的免费可用的[美国出生数据](https://oreil.ly/2NWnk)。（该数据集已被 Andrew Gelman 及其团队广泛分析；例如，参见这篇关于使用高斯过程进行信号处理的[博客文章](https://oreil.ly/5EqEp)）：^(1)

```
In [10]: # shell command to download the data:
         # !cd data && curl -O \
         # https://raw.githubusercontent.com/jakevdp/data-CDCbirths/master/births.csv
```

```
In [11]: births = pd.read_csv('data/births.csv')
```

查看数据，我们发现它相对简单——它包含了按日期和性别分组的出生人数：

```
In [12]: births.head()
Out[12]:    year  month  day gender  births
         0  1969      1  1.0      F    4046
         1  1969      1  1.0      M    4440
         2  1969      1  2.0      F    4454
         3  1969      1  2.0      M    4548
         4  1969      1  3.0      F    4548
```

我们可以通过使用数据透视表来更深入地理解这些数据。让我们添加一个`decade`列，并查看按十年划分的男性和女性出生情况：

```
In [13]: births['decade'] = 10 * (births['year'] // 10)
         births.pivot_table('births', index='decade', columns='gender',
                            aggfunc='sum')
Out[13]: gender         F         M
         decade
         1960     1753634   1846572
         1970    16263075  17121550
         1980    18310351  19243452
         1990    19479454  20420553
         2000    18229309  19106428
```

我们看到在每个十年中，男性出生人数都多于女性。为了更清晰地看到这一趋势，我们可以使用 Pandas 内置的绘图工具来可视化每年的总出生人数，如图 21-1 所示（关于使用 Matplotlib 绘图的讨论，请参见第四部分）：

```
In [14]: %matplotlib inline
         import matplotlib.pyplot as plt
         plt.style.use('seaborn-whitegrid')
         births.pivot_table(
             'births', index='year', columns='gender', aggfunc='sum').plot()
         plt.ylabel('total births per year');
```

![pdsh2 2101](img/pdsh2_2101.png)

###### 图 21-1\. 按年份和性别划分的美国总出生人数^(2)

通过一个简单的数据透视表和`plot`方法，我们可以立即看到按性别划分的年度出生趋势。肉眼观察，似乎在过去 50 年里，男性出生人数比女性多约 5%。

虽然这不一定与数据透视表直接相关，但使用到目前为止涵盖的 Pandas 工具，我们还可以从这个数据集中提取出一些更有趣的特征。我们必须首先对数据进行一些清理，移除由错误输入的日期（例如，6 月 31 日）或缺失值（例如，6 月 99 日）引起的异常值。一种一次性移除所有这些异常值的简单方法是进行截断；我们将通过一个稳健的 sigma-clipping 操作来完成：

```
In [15]: quartiles = np.percentile(births['births'], [25, 50, 75])
         mu = quartiles[1]
         sig = 0.74 * (quartiles[2] - quartiles[0])
```

最后一行是样本标准差的稳健估计，其中的 0.74 来自高斯分布的四分位距（关于 sigma-clipping 操作的更多信息，你可以阅读我与Željko Ivezić、Andrew J. Connolly 和 Alexander Gray 合著的《天文学中的统计、数据挖掘与机器学习》（普林斯顿大学出版社））。



通过这种方式，我们可以使用`query`方法（在第 24 章中进一步讨论）来过滤掉出生值超出这些范围的行：

```
In [16]: births = births.query('(births > @mu - 5 * @sig) &
                                (births < @mu + 5 * @sig)')
```

接下来，我们将`day`列设置为整数；之前它是一个字符串列，因为数据集中的一些列包含值`'null'`：

```
In [17]: # 将'day'列设置为整数；由于存在空值，它最初是字符串类型
         births['day'] = births['day'].astype(int)
```

最后，我们可以将日、月、年组合起来创建一个日期索引（参见第 23 章）。这使我们能够快速计算出每一行对应的星期几：

```
In [18]: # 从年、月、日创建一个日期时间索引
         births.index = pd.to_datetime(10000 * births.year +
                                       100 * births.month +
                                       births.day, format='%Y%m%d')

         births['dayofweek'] = births.index.dayofweek
```

利用这一点，我们可以绘制出几十年来按星期几分列的出生情况（参见图 21-2）。

```
In [19]: import matplotlib.pyplot as plt
         import matplotlib as mpl

         births.pivot_table('births', index='dayofweek',
                             columns='decade', aggfunc='mean').plot()
         plt.gca().set(xticks=range(7),
                       xticklabels=['Mon', 'Tues', 'Wed', 'Thurs',
                                    'Fri', 'Sat', 'Sun'])
         plt.ylabel('mean births by day');
```

显然，周末的出生率略低于工作日！请注意，1990 年代和 2000 年代的数据缺失，因为从 1989 年开始，CDC 数据只包含出生月份。

另一个有趣的视角是绘制按一年中每一天的平均出生数。让我们首先按月份和日期分别对数据进行分组：

```
In [20]: births_by_date = births.pivot_table('births',
                                             [births.index.month, births.index.day])
         births_by_date.head()
Out[20]:        births
         1 1  4009.225
           2  4247.400
           3  4500.900
           4  4571.350
           5  4603.625
```

![pdsh2 2102](img/pdsh2_2102.png)

###### 图 21-2\. 按星期几和年代划分的平均每日出生数^(3)

结果是一个按月份和日期的多级索引。为了使其可视化，让我们通过将这些月份和日期与一个虚拟年份变量关联起来，将它们转换为日期（确保选择一个闰年，以便正确处理 2 月 29 日！）：

```
In [21]: from datetime import datetime
         births_by_date.index = [datetime(2012, month, day)
                                 for (month, day) in births_by_date.index]
         births_by_date.head()
Out[21]:               births
         2012-01-01  4009.225
         2012-01-02  4247.400
         2012-01-03  4500.900
         2012-01-04  4571.350
         2012-01-05  4603.625
```

仅关注月份和日期，我们现在有了一个反映一年中按日期划分的平均出生数的时间序列。由此，我们可以使用`plot`方法来绘制数据。它揭示了一些有趣的趋势，如图 21-3 所示。

```
In [22]: # 绘制结果
         fig, ax = plt.subplots(figsize=(12, 4))
         births_by_date.plot(ax=ax);
```

![pdsh2 2103](img/pdsh2_2103.png)

###### 图 21-3\. 按日期划分的平均每日出生数^(4)

特别是，这张图的一个显著特征是美国节假日（例如，独立日、劳动节、感恩节、圣诞节、元旦）出生率的下降，尽管这可能反映了计划/诱导分娩的趋势，而不是对自然分娩的某种深层身心影响。关于这一趋势的更多讨论，请参阅[Andrew Gelman 的博客文章](https://oreil.ly/ugVHI)中的分析和链接。我们将在第 32 章中回到这个图表，届时我们将使用 Matplotlib 的工具来注释这个图表。

通过这个简短的例子，你可以看到我们到目前为止见过的许多 Python 和 Pandas 工具可以结合起来使用，从各种数据集中获取见解。我们将在未来的章节中看到这些数据操作的一些更复杂的应用！

^(1) 本节使用的 CDC 数据集使用出生时指定的性别，它称之为“gender”，并将数据限制为男性和女性。虽然性别是一个独立于生物学的谱系，但为了讨论此数据集的一致性和清晰性，我将使用相同的术语。

^(2) 此图的全彩版本可在[GitHub](https://oreil.ly/PDSH_GitHub)上找到。

^(3) 此图的全彩版本可在[GitHub](https://oreil.ly/PDSH_GitHub)上找到。

^(4) 此图的全尺寸版本可在[GitHub](https://oreil.ly/PDSH_GitHub)上找到。

### 第 22 章\. 向量化字符串操作

Python 的一个优势在于其处理和操作字符串数据的相对简便性。Pandas 在此基础上构建，并提供了一套全面的*向量化字符串操作*，这是处理（即清理）现实世界数据时所需的数据整理工作的重要组成部分。在本章中，我们将介绍一些 Pandas 字符串操作，然后看看如何使用它们来部分清理一个从互联网收集的非常混乱的食谱数据集。

#### 介绍 Pandas 字符串操作

我们在前面的章节中看到，像 NumPy 和 Pandas 这样的工具如何将算术运算泛化，使我们能够轻松快速地对许多数组元素执行相同的操作。例如：

```
In [1]: import numpy as np
        x = np.array([2, 3, 5, 7, 11, 13])
        x * 2
Out[1]: array([ 4,  6, 10, 14, 22, 26])
```

这种操作的*向量化*简化了操作数据数组的语法：我们不再需要担心数组的大小或形状，而只关心我们想要执行什么操作。对于字符串数组，NumPy 没有提供如此简单的访问方式，因此你不得不使用更冗长的循环语法：

```
In [2]: data = ['peter', 'Paul', 'MARY', 'gUIDO']
        [s.capitalize() for s in data]
Out[2]: ['Peter', 'Paul', 'Mary', 'Guido']
```

这对于处理某些数据可能足够了，但如果存在任何缺失值，这种方法就会失效，因此需要额外的检查：

```
In [3]: data = ['peter', 'Paul', None, 'MARY', 'gUIDO']
        [s if s is None else s.capitalize() for s in data]
Out[3]: ['Peter', 'Paul', None, 'Mary', 'Guido']
```

这种手动方法不仅冗长且不便，而且容易出错。

Pandas 包含了一些特性，既满足了对向量化字符串操作的需求，也满足了通过包含字符串的 Pandas `Series`和`Index`对象的`str`属性正确处理缺失数据的需求。因此，例如，如果我们用这些数据创建一个 Pandas `Series`，我们可以直接调用`str.capitalize`方法，该方法内置了缺失值处理：

```
In [4]: import pandas as pd
        names = pd.Series(data)
        names.str.capitalize()
Out[4]: 0    Peter
        1     Paul
        2     None
        3     Mary
        4    Guido
        dtype: object
```

#### Pandas 字符串方法表

如果你对 Python 中的字符串操作有很好的理解，大多数 Pandas 字符串语法是直观的，可能只需列出可用的方法就足够了。我们将从这里开始，然后再深入探讨一些细微之处。本节中的示例使用以下`Series`对象：



#### 与 Python 字符串方法类似的方法

Pandas 的向量化字符串方法几乎涵盖了 Python 所有内置的字符串方法。以下 Pandas `str` 方法与 Python 字符串方法相对应：

| `len` | `lower` | `translate` | `islower` | `ljust` |
| --- | --- | --- | --- | --- |
| `upper` | `startswith` | `isupper` | `rjust` | `find` |
| `endswith` | `isnumeric` | `center` | `rfind` | `isalnum` |
| `isdecimal` | `zfill` | `index` | `isalpha` | `split` |
| `strip` | `rindex` | `isdigit` | `rsplit` | `rstrip` |
| `capitalize` | `isspace` | `partition` | `lstrip` | `swapcase` |

请注意，这些方法的返回值各不相同。有些方法，如 `lower`，返回的是字符串序列：

```
In [6]: monte.str.lower()
Out[6]: 0    graham chapman
        1       john cleese
        2     terry gilliam
        3         eric idle
        4       terry jones
        5     michael palin
        dtype: object
```

但有些其他方法返回的是数字：

```
In [7]: monte.str.len()
Out[7]: 0    14
        1    11
        2    13
        3     9
        4    11
        5    13
        dtype: int64
```

或者布尔值：

```
In [8]: monte.str.startswith('T')
Out[8]: 0    False
        1    False
        2     True
        3    False
        4     True
        5    False
        dtype: bool
```

还有一些方法为每个元素返回列表或其他复合值：

```
In [9]: monte.str.split()
Out[9]: 0    [Graham, Chapman]
        1       [John, Cleese]
        2     [Terry, Gilliam]
        3         [Eric, Idle]
        4       [Terry, Jones]
        5     [Michael, Palin]
        dtype: object
```

在我们继续讨论时，会看到更多对这种“列表序列”对象的操作。

##### 使用正则表达式的方法

此外，还有一些方法接受正则表达式（regexps）来检查每个字符串元素的内容，并遵循 Python 内置 `re` 模块的部分 API 约定（参见 表 22-1）。

表 22-1. Pandas 方法与 Python `re` 模块函数之间的映射

| 方法 | 描述 |
| --- | --- |
| `match` | 对每个元素调用 `re.match`，返回布尔值。 |
| `extract` | 对每个元素调用 `re.match`，将匹配的组作为字符串返回。 |
| `findall` | 对每个元素调用 `re.findall` |
| `replace` | 用其他字符串替换模式的出现 |
| `contains` | 对每个元素调用 `re.search`，返回布尔值 |
| `count` | 计算模式出现的次数 |
| `split` | 等同于 `str.split`，但接受正则表达式 |
| `rsplit` | 等同于 `str.rsplit`，但接受正则表达式 |

利用这些方法，我们可以执行各种各样的操作。例如，我们可以通过要求每个元素开头的一组连续字符来提取名字：

```
In [10]: monte.str.extract('([A-Za-z]+)', expand=False)
Out[10]: 0     Graham
         1       John
         2      Terry
         3       Eric
         4      Terry
         5    Michael
         dtype: object
```

或者我们可以做更复杂的事情，比如利用字符串开头（`^`）和结尾（`$`）的正则表达式字符，找出所有以辅音开头和结尾的名字：

```
In [11]: monte.str.findall(r'^[^AEIOU].*[^aeiou]$')
Out[11]: 0    [Graham Chapman]
         1                  []
         2     [Terry Gilliam]
         3                  []
         4       [Terry Jones]
         5     [Michael Palin]
         dtype: object
```

能够简洁地在 `Series` 或 `DataFrame` 条目上应用正则表达式，为数据分析和清理开辟了许多可能性。

##### 杂项方法

最后，表 22-2 列出了其他杂项方法，这些方法提供了其他便捷操作。

表 22-2. 其他 Pandas 字符串方法

| 方法 | 描述 |
| --- | --- |
| `get` | 索引每个元素 |
| `slice` | 切片每个元素 |
| `slice_replace` | 用传入的值替换每个元素中的切片 |
| `cat` | 连接字符串 |
| `repeat` | 重复值 |
| `normalize` | 返回字符串的 Unicode 形式 |
| `pad` | 在字符串的左侧、右侧或两侧添加空白 |
| `wrap` | 将长字符串拆分为长度小于给定宽度的行 |
| `join` | 使用传入的分隔符连接 `Series` 中每个元素的字符串 |
| `get_dummies` | 将虚拟变量提取为 `DataFrame` |

###### 向量化项访问和切片

特别是 `get` 和 `slice` 操作，可以从每个数组中进行向量化元素访问。例如，我们可以使用 `str.slice(0, 3)` 获取每个数组的前三个字符的切片。这种行为也可以通过 Python 的普通索引语法实现；例如，`df.str.slice(0, 3)` 等同于 `df.str[0:3]`：

```
In [12]: monte.str[0:3]
Out[12]: 0    Gra
         1    Joh
         2    Ter
         3    Eri
         4    Ter
         5    Mic
         dtype: object
```

通过 `df.str.get(i)` 和 `df.str[i]` 进行索引也是类似的。

这些索引方法还允许你访问 `split` 返回的数组元素。例如，要提取每个条目的姓氏，可以将 `split` 与 `str` 索引结合使用：

```
In [13]: monte.str.split().str[-1]
Out[13]: 0    Chapman
         1     Cleese
         2    Gilliam
         3       Idle
         4      Jones
         5      Palin
         dtype: object
```

###### 指示变量

另一个需要稍作解释的方法是 `get_dummies` 方法。当你的数据包含一列某种编码指示符时，这很有用。例如，我们可能有一个数据集，其中包含以代码形式表示的信息，如 A = “出生在美国”，B = “出生在英国”，C = “喜欢奶酪”，D = “喜欢午餐肉”：

```
In [14]: full_monte = pd.DataFrame({'name': monte,
                                    'info': ['B|C|D', 'B|D', 'A|C',
                                             'B|D', 'B|C', 'B|C|D']})
         full_monte
Out[14]:              name   info
         0  Graham Chapman  B|C|D
         1     John Cleese    B|D
         2   Terry Gilliam    A|C
         3       Eric Idle    B|D
         4     Terry Jones    B|C
         5   Michael Palin  B|C|D
```

`get_dummies` 例程让我们可以将这些指示变量拆分为一个 `DataFrame`：

```
In [15]: full_monte['info'].str.get_dummies('|')
Out[15]:    A  B  C  D
         0  0  1  1  1
         1  0  1  0  1
         2  1  0  1  0
         3  0  1  0  1
         4  0  1  1  0
         5  0  1  1  1
```

有了这些操作作为构建块，你可以在清理数据时构建各种各样的字符串处理流程。

我们不会在这里深入探讨这些方法，但我鼓励你阅读 Pandas 在线文档中的[“处理文本数据”](https://oreil.ly/oYgWA)，或参考“进一步资源”中列出的资源。

#### 示例：食谱数据库

这些向量化字符串操作在清理混乱的真实世界数据时变得最为有用。这里我将通过一个例子来演示，使用一个从网络上各种来源汇编的开放食谱数据库。我们的目标是将食谱数据解析成配料列表，这样我们就可以根据手头的配料快速找到食谱。用于汇编此数据库的脚本可以在 [GitHub](https://oreil.ly/3S0Rg) 上找到，数据库最新版本的链接也在那里。

这个数据库大约 30 MB，可以使用以下命令下载并解压：

```
In [16]: # repo = "https://raw.githubusercontent.com/jakevdp/open-recipe-data/master"
         # !cd data && curl -O {repo}/recipeitems.json.gz
         # !gunzip data/recipeitems.json.gz
```



数据库采用 JSON 格式，因此我们将使用`pd.read_json`来读取它（此数据集需要设置`lines=True`参数，因为文件的每一行都是一个 JSON 条目）：

```
In [17]: recipes = pd.read_json('data/recipeitems.json', lines=True)
         recipes.shape
Out[17]: (173278, 17)
```

我们看到有近 175,000 个食谱和 17 列数据。让我们查看其中一行，看看我们有什么：

```
In [18]: recipes.iloc[0]
Out[18]: _id                                {'$oid': '5160756b96cc62079cc2db15'}
         name                                    Drop Biscuits and Sausage Gravy
         ingredients           Biscuits\n3 cups All-purpose Flour\n2 Tablespo...
         url                   http://thepioneerwoman.com/cooking/2013/03/dro...
         image                 http://static.thepioneerwoman.com/cooking/file...
         ts                                             {'$date': 1365276011104}
         cookTime                                                          PT30M
         source                                                  thepioneerwoman
         recipeYield                                                          12
         datePublished                                                2013-03-11
         prepTime                                                          PT10M
         description           Late Saturday afternoon, after Marlboro Man ha...
         totalTime                                                           NaN
         creator                                                             NaN
         recipeCategory                                                      NaN
         dateModified                                                        NaN
         recipeInstructions                                                  NaN
         Name: 0, dtype: object
```

这里有很多信息，但其中大部分形式非常混乱，这是从网络上抓取数据的典型特征。特别是，配料列表是字符串格式；我们需要仔细提取感兴趣的信息。让我们首先仔细查看配料：

```
In [19]: recipes.ingredients.str.len().describe()
Out[19]: count    173278.000000
         mean        244.617926
         std         146.705285
         min           0.000000
         25%         147.000000
         50%         221.000000
         75%         314.000000
         max        9067.000000
         Name: ingredients, dtype: float64
```

配料列表平均长度为 250 个字符，最短为 0，最长接近 10,000 个字符！

出于好奇，让我们看看哪个食谱的配料列表最长：

```
In [20]: recipes.name[np.argmax(recipes.ingredients.str.len())]
Out[20]: 'Carrot Pineapple Spice &amp; Brownie Layer Cake with Whipped Cream &amp;
          > Cream Cheese Frosting and Marzipan Carrots'
```

我们可以进行其他聚合探索；例如，我们可以查看有多少食谱是早餐食品（使用正则表达式语法匹配大小写字母）：

```
In [21]: recipes.description.str.contains('[Bb]reakfast').sum()
Out[21]: 3524
```

或者有多少食谱将肉桂列为配料：

```
In [22]: recipes.ingredients.str.contains('[Cc]innamon').sum()
Out[22]: 10526
```

我们甚至可以查看是否有食谱将配料拼写为“cinamon”：

```
In [23]: recipes.ingredients.str.contains('[Cc]inamon').sum()
Out[23]: 11
```

这就是使用 Pandas 字符串工具可以进行的数据探索类型。正是这类数据清洗工作，Python 表现得尤为出色。

##### 一个简单的食谱推荐器

让我们更进一步，开始构建一个简单的食谱推荐系统：给定一个配料列表，我们希望找到使用所有这些配料的食谱。虽然概念上很简单，但由于数据的异构性，这个任务变得复杂：例如，没有简单的操作可以从每一行中提取出干净的配料列表。所以，我们将稍微取巧：我们从一个常见配料列表开始，简单地搜索它们是否出现在每个食谱的配料列表中。为了简单起见，我们暂时只关注香草和香料：

```
In [24]: spice_list = ['salt', 'pepper', 'oregano', 'sage', 'parsley',
                       'rosemary', 'tarragon', 'thyme', 'paprika', 'cumin']
```

然后我们可以构建一个由`True`和`False`值组成的布尔`DataFrame`，指示每种配料是否出现在列表中：

```
In [25]: import re
         spice_df = pd.DataFrame({
             spice: recipes.ingredients.str.contains(spice, re.IGNORECASE)
             for spice in spice_list})
         spice_df.head()
Out[25]:     salt  pepper  oregano   sage  parsley  rosemary  tarragon  thyme   \
         0  False   False    False   True    False     False     False  False
         1  False   False    False  False    False     False     False  False
         2   True    True    False  False    False     False     False  False
         3  False   False    False  False    False     False     False  False
         4  False   False    False  False    False     False     False  False

            paprika   cumin
         0    False   False
         1    False   False
         2    False    True
         3    False   False
         4    False   False
```

现在，举个例子，假设我们想找到一个使用欧芹、辣椒粉和龙蒿的食谱。我们可以使用`DataFrame`的`query`方法非常快速地计算出来，这在第 24 章中有进一步讨论：

```
In [26]: selection = spice_df.query('parsley & paprika & tarragon')
         len(selection)
Out[26]: 10
```

我们发现只有 10 个食谱包含这种组合。让我们使用此选择返回的索引来查找这些食谱的名称：

```
In [27]: recipes.name[selection.index]
Out[27]: 2069      All cremat with a Little Gem, dandelion and wa...
         74964                         Lobster with Thermidor butter
         93768      Burton's Southern Fried Chicken with White Gravy
         113926                     Mijo's Slow Cooker Shredded Beef
         137686                     Asparagus Soup with Poached Eggs
         140530                                 Fried Oyster Po’boys
         158475                Lamb shank tagine with herb tabbouleh
         158486                 Southern fried chicken in buttermilk
         163175            Fried Chicken Sliders with Pickles + Slaw
         165243                        Bar Tartine Cauliflower Salad
         Name: name, dtype: object
```

现在我们已经将食谱选择范围从 175,000 个缩小到 10 个，我们可以更明智地决定晚餐想做什么。

##### 深入探索食谱

希望这个例子让你对 Pandas 字符串方法能够高效执行的数据清洗操作类型有了一点了解（呵呵）。当然，构建一个健壮的食谱推荐系统需要*更多*的工作！从每个食谱中提取完整的配料列表将是这项任务的重要组成部分；不幸的是，格式的多样性使得这成为一个相对耗时的过程。这指向了一个真理：在数据科学中，现实世界数据的清洗和整理通常占据了工作的大部分——而 Pandas 提供了可以帮助你高效完成这项工作的工具。

### 第 23 章. 处理时间序列

Pandas 最初是在金融建模的背景下开发的，因此正如你所料，它包含了一套用于处理日期、时间和时间索引数据的广泛工具。日期和时间数据有几种类型，我们将在此讨论：

*时间戳*

特定的时间点（例如，2021 年 7 月 4 日上午 7:00）。

*时间间隔*和*周期*



一个特定起点和终点之间的时间长度；例如，2021 年 6 月。周期通常指时间间隔的一种特殊情况，其中每个间隔长度均匀且不重叠（例如，由天组成的 24 小时长周期）。

*时间差*或*持续时间*

一个精确的时间长度（例如，22.56 秒的持续时间）。

本章将介绍如何在 Pandas 中处理这些类型的日期/时间数据。这绝不是 Python 或 Pandas 中可用时间序列工具的完整指南，而是旨在作为一个广泛的概述，介绍作为用户应如何处理时间序列。我们将首先简要讨论 Python 中处理日期和时间的工具，然后更具体地讨论 Pandas 提供的工具。最后，我们将回顾一些在 Pandas 中处理时间序列数据的简短示例。

#### Python 中的日期和时间

Python 世界中有多种可用的日期、时间、时间差和时间跨度的表示方式。虽然 Pandas 提供的时间序列工具对于数据科学应用往往最有用，但了解它们与 Python 中使用的其他工具的关系是有帮助的。

##### 原生 Python 日期和时间：datetime 和 dateutil

Python 中用于处理日期和时间的基本对象位于内置的`datetime`模块中。结合第三方的`dateutil`模块，你可以使用它快速执行许多有用的日期和时间功能。例如，你可以使用`datetime`类型手动构建一个日期：

```
In [1]: from datetime import datetime
        datetime(year=2021, month=7, day=4)
Out[1]: datetime.datetime(2021, 7, 4, 0, 0)
```

或者，使用`dateutil`模块，你可以从各种字符串格式解析日期：

```
In [2]: from dateutil import parser
        date = parser.parse("4th of July, 2021")
        date
Out[2]: datetime.datetime(2021, 7, 4, 0, 0)
```

一旦你有了一个`datetime`对象，你就可以做一些事情，比如打印星期几：

```
In [3]: date.strftime('%A')
Out[3]: 'Sunday'
```

这里我们使用了用于打印日期的标准字符串格式代码之一（`'%A'`），你可以在 Python 的[`datetime`文档](https://oreil.ly/AGVR9)的[`strftime`部分](https://oreil.ly/bjdsf)中阅读相关内容。其他有用的日期工具文档可以在[`dateutil`的在线文档](https://oreil.ly/Y5Rwd)中找到。一个需要了解的相关包是[`pytz`](https://oreil.ly/DU9Jr)，它包含处理时间序列数据中最令人头疼的元素——时区的工具。

`datetime`和`dateutil`的强大之处在于其灵活性和简单的语法：你可以使用这些对象及其内置方法轻松执行几乎任何你可能感兴趣的操作。它们的不足之处在于，当你希望处理大量日期和时间数组时：就像 Python 数值变量的列表与 NumPy 风格的类型化数值数组相比不是最优的一样，Python `datetime`对象的列表与编码日期的类型化数组相比也不是最优的。

##### 时间的类型化数组：NumPy 的 datetime64

NumPy 的`datetime64`数据类型将日期编码为 64 位整数，因此允许日期数组以紧凑的方式表示并以高效的方式操作。`datetime64`需要特定的输入格式：

```
In [4]: import numpy as np
        date = np.array('2021-07-04', dtype=np.datetime64)
        date
Out[4]: array('2021-07-04', dtype='datetime64[D]')
```

一旦我们以这种形式获得日期，我们就可以快速地对其进行向量化操作：

```
In [5]: date + np.arange(12)
Out[5]: array(['2021-07-04', '2021-07-05', '2021-07-06', '2021-07-07',
               '2021-07-08', '2021-07-09', '2021-07-10', '2021-07-11',
               '2021-07-12', '2021-07-13', '2021-07-14', '2021-07-15'],
              dtype='datetime64[D]')
```

由于 NumPy `datetime64`数组中的类型统一，这种操作可以比直接使用 Python 的`datetime`对象完成得快得多，尤其是当数组变大时（我们在第 6 章中介绍了这种向量化）。

`datetime64`和相关的`timedelta64`对象的一个细节是，它们建立在*基本时间单位*之上。由于`datetime64`对象仅限于 64 位精度，可编码的时间范围是 2⁶⁴倍的这个基本单位。换句话说，`datetime64`在*时间分辨率*和*最大时间跨度*之间进行了权衡。

例如，如果你想要 1 纳秒的时间分辨率，你只有足够的信息来编码 2⁶⁴纳秒的范围，即不到 600 年。NumPy 将从输入中推断出所需的单位；例如，这是一个基于天的`datetime`：

```
In [6]: np.datetime64('2021-07-04')
Out[6]: numpy.datetime64('2021-07-04')
```

这是一个基于分钟的 datetime：

```
In [7]: np.datetime64('2021-07-04 12:00')
Out[7]: numpy.datetime64('2021-07-04T12:00')
```

你可以使用多种格式代码之一来强制指定任何所需的基本单位；例如，这里我们将强制指定一个基于纳秒的时间：

```
In [8]: np.datetime64('2021-07-04 12:59:59.50', 'ns')
Out[8]: numpy.datetime64('2021-07-04T12:59:59.500000000')
```

表 23-1 摘自 NumPy `datetime64`文档，列出了可用的格式代码以及它们可以编码的相对和绝对时间跨度。

表 23-1\. 日期和时间代码描述

| 代码 | 含义 | 时间跨度（相对） | 时间跨度（绝对） |
| --- | --- | --- | --- |
| `Y` | 年 | ± 9.2e18 年 | [公元前 9.2e18 年, 公元 9.2e18 年] |
| `M` | 月 | ± 7.6e17 年 | [公元前 7.6e17 年, 公元 7.6e17 年] |
| `W` | 周 | ± 1.7e17 年 | [公元前 1.7e17 年, 公元 1.7e17 年] |
| `D` | 天 | ± 2.5e16 年 | [公元前 2.5e16 年, 公元 2.5e16 年] |
| `h` | 小时 | ± 1.0e15 年 | [公元前 1.0e15 年, 公元 1.0e15 年] |
| `m` | 分钟 | ± 1.7e13 年 | [公元前 1.7e13 年, 公元 1.7e13 年] |
| `s` | 秒 | ± 2.9e12 年 | [公元前 2.9e9 年, 公元 2.9e9 年] |
| `ms` | 毫秒 | ± 2.9e9 年 | [公元前 2.9e6 年, 公元 2.9e6 年] |
| `us` | 微秒 | ± 2.9e6 年 | [公元前 290301 年, 公元 294241 年] |
| `ns` | 纳秒 | ± 292 年 | [公元 1678 年, 公元 2262 年] |
| `ps` | 皮秒 | ± 106 天 | [公元 1969 年, 公元 1970 年] |
| `fs` | 飞秒 | ± 2.6 小时 | [公元 1969 年, 公元 1970 年] |
| `as` | 阿秒 | ± 9.2 秒 | [公元 1969 年, 公元 1970 年] |

对于我们在现实世界中看到的数据类型，一个有用的默认值是`datetime64[ns]`，因为它可以以足够精细的精度编码现代日期的有用范围。

最后，请注意，虽然`datetime64`数据类型解决了内置 Python `datetime`类型的一些缺陷，但它缺少`datetime`特别是`dateutil`提供的许多便捷方法和函数。更多信息可以在[NumPy 的`datetime64`文档](https://oreil.ly/XDbck)中找到。

##### Pandas 中的日期和时间：两全其美

Pandas 建立在刚刚讨论的所有工具之上，提供了一个`Timestamp`对象，它结合了`datetime`和`dateutil`的易用性以及`numpy.datetime64`的高效存储和向量化接口。从一组这些`Timestamp`对象中，Pandas 可以构建一个`DatetimeIndex`，可用于索引`Series`或`DataFrame`中的数据。

例如，我们可以使用 Pandas 工具来重复之前的演示。我们可以解析一个格式灵活的字符串日期，并使用格式代码输出星期几，如下所示：

```
In [9]: import pandas as pd
        date = pd.to_datetime("4th of July, 2021")
        date
Out[9]: Timestamp('2021-07-04 00:00:00')
```

```
In [10]: date.strftime('%A')
Out[10]: 'Sunday'
```

此外，我们可以直接在这个相同的对象上执行 NumPy 风格的向量化操作：



```
In [11]: date + pd.to_timedelta(np.arange(12), 'D')
Out[11]: DatetimeIndex(['2021-07-04', '2021-07-05', '2021-07-06', '2021-07-07',
                        '2021-07-08', '2021-07-09', '2021-07-10', '2021-07-11',
                        '2021-07-12', '2021-07-13', '2021-07-14', '2021-07-15'],
                       dtype='datetime64[ns]', freq=None)
```

在下一节中，我们将更深入地探讨如何使用 Pandas 提供的工具来操作时间序列数据。

##### Pandas 时间序列：按时间索引

当你开始按时间戳对数据进行索引时，Pandas 的时间序列工具才真正变得有用。例如，我们可以构建一个具有时间索引数据的 `Series` 对象：

```
In [12]: index = pd.DatetimeIndex(['2020-07-04', '2020-08-04',
                                   '2021-07-04', '2021-08-04'])
         data = pd.Series([0, 1, 2, 3], index=index)
         data
Out[12]: 2020-07-04    0
         2020-08-04    1
         2021-07-04    2
         2021-08-04    3
         dtype: int64
```

现在我们有了这个 `Series` 中的数据，就可以利用我们在前面章节中讨论过的任何 `Series` 索引模式，传入可以被强制转换为日期的值：

```
In [13]: data['2020-07-04':'2021-07-04']
Out[13]: 2020-07-04    0
         2020-08-04    1
         2021-07-04    2
         dtype: int64
```

还有一些额外的特殊日期索引操作，例如传入一个年份来获取该年所有数据的切片：

```
In [14]: data['2021']
Out[14]: 2021-07-04    2
         2021-08-04    3
         dtype: int64
```

稍后，我们将看到更多关于日期作为索引的便利性的例子。但首先，让我们更仔细地看看可用的时间序列数据结构。

##### Pandas 时间序列数据结构

本节将介绍用于处理时间序列数据的基本 Pandas 数据结构：

*   对于*时间戳*，Pandas 提供了 `Timestamp` 类型。如前所述，这本质上是 Python 原生 `datetime` 的替代品，但它基于更高效的 `numpy.datetime64` 数据类型。相关的 `Index` 结构是 `DatetimeIndex`。

*   对于*时间段*，Pandas 提供了 `Period` 类型。这编码了一个基于 `numpy.datetime64` 的固定频率间隔。相关的索引结构是 `PeriodIndex`。

*   对于*时间差*或*持续时间*，Pandas 提供了 `Timedelta` 类型。`Timedelta` 是 Python 原生 `datetime.timedelta` 类型的更高效替代品，基于 `numpy.timedelta64`。相关的索引结构是 `TimedeltaIndex`。

这些日期/时间对象中最基本的是 `Timestamp` 和 `DatetimeIndex` 对象。虽然可以直接调用这些类对象，但更常见的是使用 `pd.to_datetime` 函数，它可以解析各种格式。将单个日期传递给 `pd.to_datetime` 会生成一个 `Timestamp`；默认情况下，传递一系列日期会生成一个 `DatetimeIndex`，如下所示：

```
In [15]: dates = pd.to_datetime([datetime(2021, 7, 3), '4th of July, 2021',
                                '2021-Jul-6', '07-07-2021', '20210708'])
         dates
Out[15]: DatetimeIndex(['2021-07-03', '2021-07-04', '2021-07-06', '2021-07-07',
                        '2021-07-08'],
                       dtype='datetime64[ns]', freq=None)
```

任何 `DatetimeIndex` 都可以使用 `to_period` 函数转换为 `PeriodIndex`，并添加一个频率代码；这里我们将使用 `'D'` 表示每日频率：

```
In [16]: dates.to_period('D')
Out[16]: PeriodIndex(['2021-07-03', '2021-07-04', '2021-07-06', '2021-07-07',
                      '2021-07-08'],
                     dtype='period[D]')
```

例如，当一个日期减去另一个日期时，会创建一个 `TimedeltaIndex`：

```
In [17]: dates - dates[0]
Out[17]: TimedeltaIndex(['0 days', '1 days', '3 days', '4 days', '5 days'],
          > dtype='timedelta64[ns]', freq=None)
```

##### 规则序列：pd.date_range

为了使创建规则日期序列更加方便，Pandas 提供了几个函数：用于时间戳的 `pd.date_range`，用于时间段的 `pd.period_range`，以及用于时间差的 `pd.timedelta_range`。我们已经看到 Python 的 `range` 和 NumPy 的 `np.arange` 接受一个起点、一个终点和一个可选的步长，并返回一个序列。类似地，`pd.date_range` 接受一个开始日期、一个结束日期和一个可选的频率代码来创建一个规则的日期序列：

```
In [18]: pd.date_range('2015-07-03', '2015-07-10')
Out[18]: DatetimeIndex(['2015-07-03', '2015-07-04', '2015-07-05', '2015-07-06',
                        '2015-07-07', '2015-07-08', '2015-07-09', '2015-07-10'],
                       dtype='datetime64[ns]', freq='D')
```

或者，日期范围可以不用起点和终点来指定，而是用起点和时间段数量来指定：

```
In [19]: pd.date_range('2015-07-03', periods=8)
Out[19]: DatetimeIndex(['2015-07-03', '2015-07-04', '2015-07-05', '2015-07-06',
                        '2015-07-07', '2015-07-08', '2015-07-09', '2015-07-10'],
                       dtype='datetime64[ns]', freq='D')
```

可以通过修改 `freq` 参数来改变间隔，该参数默认为 `D`。例如，这里我们构建一个每小时的时间戳范围：

```
In [20]: pd.date_range('2015-07-03', periods=8, freq='H')
Out[20]: DatetimeIndex(['2015-07-03 00:00:00', '2015-07-03 01:00:00',
                        '2015-07-03 02:00:00', '2015-07-03 03:00:00',
                        '2015-07-03 04:00:00', '2015-07-03 05:00:00',
                        '2015-07-03 06:00:00', '2015-07-03 07:00:00'],
                       dtype='datetime64[ns]', freq='H')
```

要创建 `Period` 或 `Timedelta` 值的规则序列，类似的 `pd.period_range` 和 `pd.timedelta_range` 函数很有用。以下是一些月度时间段：

```
In [21]: pd.period_range('2015-07', periods=8, freq='M')
Out[21]: PeriodIndex(['2015-07', '2015-08', '2015-09',
                      '2015-10', '2015-11', '2015-12',
                      '2016-01', '2016-02'],
                     dtype='period[M]')
```

以及一个每小时递增的持续时间序列：

```
In [22]: pd.timedelta_range(0, periods=6, freq='H')
Out[22]: TimedeltaIndex(['0 days 00:00:00', '0 days 01:00:00', '0 days 02:00:00',
                         '0 days 03:00:00', '0 days 04:00:00', '0 days 05:00:00'],
                        dtype='timedelta64[ns]', freq='H')
```

所有这些都需要理解 Pandas 的频率代码，这将在下一节中总结。

##### 频率和偏移量

这些 Pandas 时间序列工具的基础是*频率*或*日期偏移*的概念。下表总结了主要的可用代码；正如前面章节中演示的 `D`（天）和 `H`（小时）代码一样，我们可以使用这些代码来指定任何所需的频率间隔。表 23-2 总结了主要的可用代码。

表 23-2. Pandas 频率代码列表

| 代码 | 描述 | 代码 | 描述 |
| --- | --- | --- | --- |
| `D` | 日历日 | `B` | 工作日 |
| `W` | 每周 |  |  |
| `M` | 月末 | `BM` | 工作月末 |
| `Q` | 季末 | `BQ` | 工作季末 |
| `A` | 年末 | `BA` | 工作年末 |
| `H` | 小时 | `BH` | 工作小时 |
| `T` | 分钟 |  |  |
| `S` | 秒 |  |  |
| `L` | 毫秒 |  |  |
| `U` | 微秒 |  |  |
| `N` | 纳秒 |  |  |

月度、季度和年度频率都在指定时间段的末尾标记。在这些代码中的任何一个后面添加 `S` 后缀，会使其改为在开始时标记（参见表 23-3）。

表 23-3. 起始索引频率代码列表

| 代码 | 描述 | 代码 | 描述 |
| --- | --- | --- | --- |
| `MS` | 月初 | `BMS` | 工作月初 |
| `QS` | 季初 | `BQS` | 工作季初 |




| `AS` | 年份开始 | `BAS` | 业务年份开始 |

此外，你可以通过添加一个三字母月份代码作为后缀来更改用于标记任何季度或年度代码的月份：

*   `Q-JAN`、`BQ-FEB`、`QS-MAR`、`BQS-APR` 等。

*   `A-JAN`、`BA-FEB`、`AS-MAR`、`BAS-APR` 等。

同样，可以通过添加一个三字母星期代码来修改周频率的分割点：`W-SUN`、`W-MON`、`W-TUE`、`W-WED` 等。

除此之外，代码可以与数字组合以指定其他频率。例如，对于 2 小时 30 分钟的频率，我们可以将小时（`H`）和分钟（`T`）代码组合如下：

```
In [23]: pd.timedelta_range(0, periods=6, freq="2H30T")
Out[23]: TimedeltaIndex(['0 days 00:00:00', '0 days 02:30:00', '0 days 05:00:00',
                         '0 days 07:30:00', '0 days 10:00:00', '0 days 12:30:00'],
                        dtype='timedelta64[ns]', freq='150T')
```

所有这些短代码都指的是 Pandas 时间序列偏移量的特定实例，可以在 `pd.tseries.offsets` 模块中找到。例如，我们可以直接创建一个工作日偏移量，如下所示：

```
In [24]: from pandas.tseries.offsets import BDay
         pd.date_range('2015-07-01', periods=6, freq=BDay())
Out[24]: DatetimeIndex(['2015-07-01', '2015-07-02', '2015-07-03', '2015-07-06',
                        '2015-07-07', '2015-07-08'],
                       dtype='datetime64[ns]', freq='B')
```

有关频率和偏移量使用的更多讨论，请参阅 Pandas 文档的 [`DateOffset` 部分](https://oreil.ly/J6JHA)。

#### 重采样、移位和窗口化

能够使用日期和时间作为索引来直观地组织和访问数据是 Pandas 时间序列工具的一个重要方面。索引数据的一般优势（操作期间的自动对齐、直观的数据切片和访问等）仍然适用，并且 Pandas 提供了几个额外的、特定于时间序列的操作。

我们将在这里查看其中的一些，以一些股票价格数据为例。由于 Pandas 主要是在金融环境中开发的，它包含一些非常特定于金融数据的工具。例如，附带的 `pandas-datareader` 包（可通过 `pip install pandas-datareader` 安装）知道如何从各种在线源导入数据。这里我们将加载标普 500 价格历史的一部分：

```
In [25]: from pandas_datareader import data

         sp500 = data.DataReader('^GSPC', start='2018', end='2022',
                                 data_source='yahoo')
         sp500.head()
Out[25]:                    High          Low         Open        Close      Volume \
         Date
         2018-01-02  2695.889893  2682.360107  2683.729980  2695.810059  3367250000
         2018-01-03  2714.370117  2697.770020  2697.850098  2713.060059  3538660000
         2018-01-04  2729.290039  2719.070068  2719.310059  2723.989990  3695260000
         2018-01-05  2743.449951  2727.919922  2731.330078  2743.149902  3236620000
         2018-01-08  2748.510010  2737.600098  2742.669922  2747.709961  3242650000

                       Adj Close
         Date
         2018-01-02  2695.810059
         2018-01-03  2713.060059
         2018-01-04  2723.989990
         2018-01-05  2743.149902
         2018-01-08  2747.709961
```

为简单起见，我们将只使用收盘价：

```
In [26]: sp500 = sp500['Close']
```

我们可以使用 `plot` 方法进行可视化，在正常的 Matplotlib 设置样板代码之后（参见 第 IV 部分）；结果如 图 23-1 所示。

```
In [27]: %matplotlib inline
         import matplotlib.pyplot as plt
         plt.style.use('seaborn-whitegrid')
         sp500.plot();
```

![pdsh2 2301](img/pdsh2_2301.png)

###### 图 23-1. 标普 500 收盘价随时间变化

##### 重采样和转换频率

处理时间序列数据时的一个常见需求是以更高或更低的频率进行重采样。这可以使用 `resample` 方法，或者更简单的 `asfreq` 方法来完成。两者之间的主要区别在于，`resample` 本质上是 *数据聚合*，而 `asfreq` 本质上是 *数据选择*。

让我们比较一下当我们对标普 500 收盘价数据进行降采样时，两者返回的结果。这里我们将在业务年结束时对数据进行重采样；图 23-2 显示了结果。

```
In [28]: sp500.plot(alpha=0.5, style='-')
         sp500.resample('BA').mean().plot(style=':')
         sp500.asfreq('BA').plot(style='--');
         plt.legend(['input', 'resample', 'asfreq'],
                    loc='upper left');
```

![pdsh2 2302](img/pdsh2_2302.png)

###### 图 23-2. 标普 500 收盘价的重采样

注意区别：在每个点上，`resample` 报告的是 *前一年的平均值*，而 `asfreq` 报告的是 *年末的值*。

对于上采样，`resample` 和 `asfreq` 在很大程度上是等效的，尽管 `resample` 有更多可用的选项。在这种情况下，两种方法的默认值都是将上采样点留空；即用 NA 值填充。就像 第 16 章 中讨论的 `pd.fillna` 函数一样，`asfreq` 接受一个 `method` 参数来指定如何插值。这里，我们将以每日频率（即包括周末）对工作日数据进行重采样；图 23-3 显示了结果。

```
In [29]: fig, ax = plt.subplots(2, sharex=True)
         data = sp500.iloc[:20]

         data.asfreq('D').plot(ax=ax[0], marker='o')

         data.asfreq('D', method='bfill').plot(ax=ax[1], style='-o')
         data.asfreq('D', method='ffill').plot(ax=ax[1], style='--o')
         ax[1].legend(["back-fill", "forward-fill"]);
```

![pdsh2 2303](img/pdsh2_2303.png)

###### 图 23-3. 前向填充和后向填充插值的比较

由于标普 500 数据仅存在于工作日，顶部面板有代表 NA 值的间隙。底部面板显示了填充间隙的两种策略之间的差异：前向填充和后向填充。

##### 时间移位

另一个常见的时间序列特定操作是数据在时间上的移位。为此，Pandas 提供了 `shift` 方法，可用于将数据移动给定数量的条目。对于以规则频率采样的时间序列数据，这可以为我们提供一种探索随时间变化趋势的方法。

例如，这里我们将数据重采样为每日值，并移位 364 以计算标普 500 随时间变化的 1 年投资回报率（参见 图 23-4）。

```
In [30]: sp500 = sp500.asfreq('D', method='pad')

         ROI = 100 * (sp500.shift(-365) - sp500) / sp500
         ROI.plot()
         plt.ylabel('% Return on Investment after 1 year');
```

![pdsh2 2304](img/pdsh2_2304.png)

###### 图 23-4. 一年后的投资回报率

最差的一年回报率出现在 2019 年 3 月左右，而与冠状病毒相关的市场崩盘恰好在一年后。正如你可能预料的那样，最好的一年回报率出现在 2020 年 3 月，对于那些有足够远见或运气在低位买入的人来说。

##### 滚动窗口

计算滚动统计量是 Pandas 实现的第三种时间序列特定操作。这可以通过 `Series` 和 `DataFrame` 对象的 `rolling` 属性来完成，该属性返回一个类似于我们在 `groupby` 操作中看到的视图（参见 第 20 章）。这个滚动视图默认提供许多聚合操作。




例如，我们可以查看股价的一年期居中滚动均值和标准差（参见图 23-5）。

```
In [31]: rolling = sp500.rolling(365, center=True)

         data = pd.DataFrame({'input': sp500,
                              'one-year rolling_mean': rolling.mean(),
                              'one-year rolling_median': rolling.median()})
         ax = data.plot(style=['-', '--', ':'])
         ax.lines[0].set_alpha(0.3)
```

![pdsh2 2305](img/pdsh2_2305.png)

###### 图 23-5\. 标普 500 指数的滚动统计量

与`groupby`操作类似，`aggregate`和`apply`方法可用于自定义滚动计算。

#### 示例：可视化西雅图自行车流量

作为处理时间序列数据的一个更复杂的例子，让我们看看西雅图[弗里蒙特大桥](https://oreil.ly/6qVBt)的自行车流量。这些数据来自 2012 年底安装的一个自动自行车计数器，该计数器在大桥东西两侧的人行道上装有感应器。每小时的自行车流量可以从[*http://data.seattle.gov*](http://data.seattle.gov)下载；弗里蒙特大桥自行车计数器数据集位于交通类别下。

本书使用的 CSV 文件可以按如下方式下载：

```
In [32]: # url = ('https://raw.githubusercontent.com/jakevdp/'
         #        'bicycle-data/main/FremontBridge.csv')
         # !curl -O {url}
```

下载此数据集后，我们可以使用 Pandas 将 CSV 输出读取到`DataFrame`中。我们将指定`Date`列作为索引，并希望自动解析这些日期：

```
In [33]: data = pd.read_csv('FremontBridge.csv', index_col='Date', parse_dates=True)
         data.head()
Out[33]:                      Fremont Bridge Total  Fremont Bridge East Sidewalk  \
         Date
         2019-11-01 00:00:00                  12.0                           7.0
         2019-11-01 01:00:00                   7.0                           0.0
         2019-11-01 02:00:00                   1.0                           0.0
         2019-11-01 03:00:00                   6.0                           6.0
         2019-11-01 04:00:00                   6.0                           5.0

                              Fremont Bridge West Sidewalk
         Date
         2019-11-01 00:00:00                           5.0
         2019-11-01 01:00:00                           7.0
         2019-11-01 02:00:00                           1.0
         2019-11-01 03:00:00                           0.0
         2019-11-01 04:00:00                           1.0
```

为方便起见，我们将缩短列名：

```
In [34]: data.columns = ['Total', 'East', 'West']
```

现在让我们看看这些数据的摘要统计：

```
In [35]: data.dropna().describe()
Out[35]:                Total           East           West
         count  147255.000000  147255.000000  147255.000000
         mean      110.341462      50.077763      60.263699
         std       140.422051      64.634038      87.252147
         min         0.000000       0.000000       0.000000
         25%        14.000000       6.000000       7.000000
         50%        60.000000      28.000000      30.000000
         75%       145.000000      68.000000      74.000000
         max      1097.000000     698.000000     850.000000
```

##### 可视化数据

我们可以通过可视化数据来获得一些洞察。让我们从绘制原始数据开始（参见图 23-6）。

```
In [36]: data.plot()
         plt.ylabel('Hourly Bicycle Count');
```

![pdsh2 2306](img/pdsh2_2306.png)

###### 图 23-6\. 西雅图弗里蒙特大桥的每小时自行车流量

大约 150,000 个每小时的样本点过于密集，我们难以从中看出太多信息。我们可以通过将数据重采样到更粗的网格上来获得更多洞察。让我们按周进行重采样（参见图 23-7）。

```
In [37]: weekly = data.resample('W').sum()
         weekly.plot(style=['-', ':', '--'])
         plt.ylabel('Weekly bicycle count');
```

这揭示了一些趋势：正如你可能预料的那样，人们在夏天骑自行车比冬天多，即使在特定季节内，自行车使用量也会逐周变化（可能取决于天气；参见第 42 章，我们在那里进一步探讨了这一点）。此外，从 2020 年初开始，COVID-19 大流行对通勤模式的影响相当明显。

![pdsh2 2307](img/pdsh2_2307.png)

###### 图 23-7\. 西雅图弗里蒙特大桥的每周自行车过桥次数

另一个用于聚合数据的便捷选项是使用滚动均值，利用`pd.rolling_mean`函数。这里我们将检查数据的 30 天滚动均值，并确保窗口居中（参见图 23-8）。

```
In [38]: daily = data.resample('D').sum()
         daily.rolling(30, center=True).sum().plot(style=['-', ':', '--'])
         plt.ylabel('mean hourly count');
```

![pdsh2 2308](img/pdsh2_2308.png)

###### 图 23-8\. 每周自行车流量的滚动均值

结果的锯齿状是由于窗口的硬性截断造成的。我们可以使用窗口函数获得更平滑的滚动均值版本——例如，高斯窗口，如图 23-9 所示。以下代码指定了窗口的宽度（此处为 50 天）和高斯窗口的宽度（此处为 10 天）：

```
In [39]: daily.rolling(50, center=True,
                       win_type='gaussian').sum(std=10).plot(style=['-', ':', '--']);
```

![pdsh2 2309](img/pdsh2_2309.png)

###### 图 23-9\. 高斯平滑后的每周自行车流量

##### 深入挖掘数据

虽然这些平滑的数据视图对于了解数据的总体趋势很有用，但它们隐藏了许多结构。例如，我们可能想看看平均交通量如何随一天中的时间变化。我们可以使用第 20 章讨论的`groupby`功能来实现这一点（参见图 23-10）。

```
In [40]: by_time = data.groupby(data.index.time).mean()
         hourly_ticks = 4 * 60 * 60 * np.arange(6)
         by_time.plot(xticks=hourly_ticks, style=['-', ':', '--']);
```

![pdsh2 2310](img/pdsh2_2310.png)

###### 图 23-10\. 平均每小时自行车流量

每小时的交通量是一个强烈的双峰序列，峰值出现在上午 8 点和下午 5 点左右。这很可能是通勤交通大量过桥的证据。数据还显示了方向性差异：根据数据，东侧人行道在上午通勤时段使用更多，而西侧人行道在下午通勤时段使用更多。

我们可能还好奇事情如何随星期几而变化。同样，我们可以用一个简单的`groupby`来实现（参见图 23-11）。

```
In [41]: by_weekday = data.groupby(data.index.dayofweek).mean()
         by_weekday.index = ['Mon', 'Tues', 'Wed', 'Thurs', 'Fri', 'Sat', 'Sun']
         by_weekday.plot(style=['-', ':', '--']);
```

![pdsh2 2311](img/pdsh2_2311.png)

###### 图 23-11\. 平均每日自行车流量

这显示了工作日和周末总量之间的显著差异，周一至周五的平均过桥骑行者数量大约是周六和周日的两倍。

考虑到这一点，让我们进行一个复合`groupby`，看看工作日与周末的每小时趋势。我们将首先按标记周末和一天中时间的标志进行分组：



```
In [42]: weekend = np.where(data.index.weekday < 5, 'Weekday', 'Weekend')
         by_time = data.groupby([weekend, data.index.time]).mean()
```

现在，我们将使用一些将在第 31 章中介绍的 Matplotlib 工具，将两个面板并排绘制，如图 23-12 所示。

```
In [43]: import matplotlib.pyplot as plt
         fig, ax = plt.subplots(1, 2, figsize=(14, 5))
         by_time.loc['Weekday'].plot(ax=ax[0], title='Weekdays',
                                     xticks=hourly_ticks, style=['-', ':', '--'])
         by_time.loc['Weekend'].plot(ax=ax[1], title='Weekends',
                                     xticks=hourly_ticks, style=['-', ':', '--']);
```

![pdsh2 2312](img/pdsh2_2312.png)

###### 图 23-12\. 按工作日和周末划分的平均小时自行车流量

结果显示，工作日呈现双峰通勤模式，而周末则呈现单峰休闲模式。深入挖掘这些数据，研究天气、温度、一年中的时间等因素对人们通勤模式的影响，可能会很有趣；进一步的讨论，请参阅我的博文[“西雅图的骑行量真的在增加吗？”](https://oreil.ly/j5oEI)，该文使用了此数据的一个子集。我们还将在第 42 章的建模背景下重新审视这个数据集。

### 第 24 章\. 高性能 Pandas：eval 和 query

正如我们在前面章节中已经看到的，PyData 技术栈的强大之处在于 NumPy 和 Pandas 能够通过直观的高级语法将基本操作推送到更底层的编译代码中：例如 NumPy 中的向量化/广播操作，以及 Pandas 中的分组类型操作。虽然这些抽象对于许多常见用例来说是高效且有效的，但它们通常依赖于创建临时中间对象，这可能导致计算时间和内存使用方面的不必要开销。

为了解决这个问题，Pandas 包含了一些方法，允许你直接访问 C 速度的操作，而无需昂贵的中间数组分配：`eval`和`query`，它们依赖于[NumExpr 包](https://oreil.ly/acvj5)。在本章中，我将引导你了解它们的用法，并提供一些关于何时可能考虑使用它们的经验法则。

#### 动机：query 和 eval：复合表达式

我们之前已经看到 NumPy 和 Pandas 支持快速的向量化操作；例如，当两个数组的元素相加时：

```
In [1]: import numpy as np
        rng = np.random.default_rng(42)
        x = rng.random(1000000)
        y = rng.random(1000000)
        %timeit x + y
Out[1]: 2.21 ms ± 142 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

正如在第 6 章中讨论的，这比通过 Python 循环或推导式进行加法要快得多：

```
In [2]: %timeit np.fromiter((xi + yi for xi, yi in zip(x, y)),
                            dtype=x.dtype, count=len(x))
Out[2]: 263 ms ± 43.4 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

但是，当计算复合表达式时，这种抽象可能会变得效率低下。例如，考虑以下表达式：

```
In [3]: mask = (x > 0.5) & (y < 0.5)
```

因为 NumPy 会计算每个子表达式，所以这大致等同于以下操作：

```
In [4]: tmp1 = (x > 0.5)
        tmp2 = (y < 0.5)
        mask = tmp1 & tmp2
```

换句话说，*每个中间步骤都在内存中显式分配*。如果`x`和`y`数组非常大，这可能导致显著的内存和计算开销。NumExpr 库使你能够逐个元素地计算这种类型的复合表达式，而无需分配完整的中间数组。[NumExpr 文档](https://oreil.ly/acvj5)有更多细节，但目前可以说，该库接受一个*字符串*，该字符串给出了你想要计算的 NumPy 风格的表达式：

```
In [5]: import numexpr
        mask_numexpr = numexpr.evaluate('(x > 0.5) & (y < 0.5)')
        np.all(mask == mask_numexpr)
Out[5]: True
```

这里的好处是 NumExpr 以一种尽可能避免临时数组的方式计算表达式，因此可能比 NumPy 高效得多，尤其是在对大型数组进行长序列计算时。我们将在此讨论的 Pandas `eval`和`query`工具在概念上是相似的，本质上是 NumExpr 功能的 Pandas 特定包装器。

#### pandas.eval 用于高效操作

Pandas 中的`eval`函数使用字符串表达式来高效地计算`DataFrame`对象上的操作。例如，考虑以下数据：

```
In [6]: import pandas as pd
        nrows, ncols = 100000, 100
        df1, df2, df3, df4 = (pd.DataFrame(rng.random((nrows, ncols)))
                              for i in range(4))
```

要使用典型的 Pandas 方法计算所有四个`DataFrame`的总和，我们可以直接写出求和：

```
In [7]: %timeit df1 + df2 + df3 + df4
Out[7]: 73.2 ms ± 6.72 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

通过将表达式构建为字符串，可以通过`pd.eval`计算相同的结果：

```
In [8]: %timeit pd.eval('df1 + df2 + df3 + df4')
Out[8]: 34 ms ± 4.2 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

该表达式的`eval`版本大约快 50%（并且使用更少的内存），同时给出相同的结果：

```
In [9]: np.allclose(df1 + df2 + df3 + df4,
                    pd.eval('df1 + df2 + df3 + df4'))
Out[9]: True
```

`pd.eval`支持广泛的操作。为了演示这些操作，我们将使用以下整数数据：

```
In [10]: df1, df2, df3, df4, df5 = (pd.DataFrame(rng.integers(0, 1000, (100, 3)))
                                    for i in range(5))
```

以下是`pd.eval`支持的操作摘要：

算术运算符

`pd.eval`支持所有算术运算符。例如：

```
In [11]: result1 = -df1 * df2 / (df3 + df4) - df5
         result2 = pd.eval('-df1 * df2 / (df3 + df4) - df5')
         np.allclose(result1, result2)
Out[11]: True
```

比较运算符

`pd.eval`支持所有比较运算符，包括链式表达式：

```
In [12]: result1 = (df1 < df2) & (df2 <= df3) & (df3 != df4)
         result2 = pd.eval('df1 < df2 <= df3 != df4')
         np.allclose(result1, result2)
Out[12]: True
```

位运算符

`pd.eval`支持`&`和`|`位运算符：

```
In [13]: result1 = (df1 < 0.5) & (df2 < 0.5) | (df3 < df4)
         result2 = pd.eval('(df1 < 0.5) & (df2 < 0.5) | (df3 < df4)')
         np.allclose(result1, result2)
Out[13]: True
```

此外，它支持在布尔表达式中使用字面量`and`和`or`：

```
In [14]: result3 = pd.eval('(df1 < 0.5) and (df2 < 0.5) or (df3 < df4)')
         np.allclose(result1, result3)
Out[14]: True
```

对象属性和索引

`pd.eval`支持通过`obj.attr`语法访问对象属性，以及通过`obj[index]`语法访问索引：

```
In [15]: result1 = df2.T[0] + df3.iloc[1]
         result2 = pd.eval('df2.T[0] + df3.iloc[1]')
         np.allclose(result1, result2)
Out[15]: True
```

其他操作

其他操作，例如函数调用、条件语句、循环和其他更复杂的构造，目前*未*在`pd.eval`中实现。如果你想执行这些更复杂的表达式类型，可以使用 NumExpr 库本身。

#### DataFrame.eval 用于按列操作

就像 Pandas 有一个顶级的`pd.eval`函数一样，`DataFrame`对象也有一个`eval`方法，其工作方式类似。`eval`方法的好处是可以按名称引用列。我们将使用这个带标签的数组作为示例：



#### 使用 `eval` 和 `query` 方法

In [16]: df = pd.DataFrame(rng.random((1000, 3)), columns=['A', 'B', 'C'])
         df.head()
Out[16]:           A         B         C
         0  0.850888  0.966709  0.958690
         1  0.820126  0.385686  0.061402
         2  0.059729  0.831768  0.652259
         3  0.244774  0.140322  0.041711
         4  0.818205  0.753384  0.578851

使用上一节介绍的 `pd.eval`，我们可以像这样计算涉及三列的表达式：

```
In [17]: result1 = (df['A'] + df['B']) / (df['C'] - 1)
         result2 = pd.eval("(df.A + df.B) / (df.C - 1)")
         np.allclose(result1, result2)
Out[17]: True
```

`DataFrame.eval` 方法允许更简洁地计算涉及列的表达式：

```
In [18]: result3 = df.eval('(A + B) / (C - 1)')
         np.allclose(result1, result3)
Out[18]: True
```

注意，这里我们在求值表达式中将*列名视为变量*，结果正是我们所期望的。

##### 在 `DataFrame.eval` 中进行赋值

除了刚才讨论的选项外，`DataFrame.eval` 还允许对任何列进行赋值。让我们使用之前的 `DataFrame`，它包含列 `'A'`、`'B'` 和 `'C'`：

```
In [19]: df.head()
Out[19]:           A         B         C
         0  0.850888  0.966709  0.958690
         1  0.820126  0.385686  0.061402
         2  0.059729  0.831768  0.652259
         3  0.244774  0.140322  0.041711
         4  0.818205  0.753384  0.578851
```

我们可以使用 `df.eval` 创建一个新列 `'D'`，并为其赋一个由其他列计算得出的值：

```
In [20]: df.eval('D = (A + B) / C', inplace=True)
         df.head()
Out[20]:           A         B         C          D
         0  0.850888  0.966709  0.958690   1.895916
         1  0.820126  0.385686  0.061402  19.638139
         2  0.059729  0.831768  0.652259   1.366782
         3  0.244774  0.140322  0.041711   9.232370
         4  0.818205  0.753384  0.578851   2.715013
```

同样，任何现有列都可以被修改：

```
In [21]: df.eval('D = (A - B) / C', inplace=True)
         df.head()
Out[21]:           A         B         C         D
         0  0.850888  0.966709  0.958690 -0.120812
         1  0.820126  0.385686  0.061402  7.075399
         2  0.059729  0.831768  0.652259 -1.183638
         3  0.244774  0.140322  0.041711  2.504142
         4  0.818205  0.753384  0.578851  0.111982
```

##### 在 `DataFrame.eval` 中使用局部变量

`DataFrame.eval` 方法支持一种额外的语法，使其能够与局部 Python 变量一起工作。考虑以下情况：

```
In [22]: column_mean = df.mean(1)
         result1 = df['A'] + column_mean
         result2 = df.eval('A + @column_mean')
         np.allclose(result1, result2)
Out[22]: True
```

这里的 `@` 字符标记一个*变量名*而非*列名*，它允许你高效地计算涉及两个“命名空间”的表达式：列的命名空间和 Python 对象的命名空间。请注意，这个 `@` 字符仅受 `DataFrame.eval` *方法*支持，而不受 `pandas.eval` *函数*支持，因为 `pandas.eval` 函数只能访问（Python）命名空间。

##### `DataFrame.query` 方法

`DataFrame` 还有另一个基于求值字符串的方法，称为 `query`。考虑以下情况：

```
In [23]: result1 = df[(df.A < 0.5) & (df.B < 0.5)]
         result2 = pd.eval('df[(df.A < 0.5) & (df.B < 0.5)]')
         np.allclose(result1, result2)
Out[23]: True
```

与我们在讨论 `DataFrame.eval` 时使用的示例一样，这是一个涉及 `DataFrame` 列的表达式。然而，它无法使用 `DataFrame.eval` 语法来表达！相反，对于这种类型的过滤操作，你可以使用 `query` 方法：

```
In [24]: result2 = df.query('A < 0.5 and B < 0.5')
         np.allclose(result1, result2)
Out[24]: True
```

除了计算效率更高之外，与掩码表达式相比，这种方法更易于阅读和理解。请注意，`query` 方法也接受 `@` 标志来标记局部变量：

```
In [25]: Cmean = df['C'].mean()
         result1 = df[(df.A < Cmean) & (df.B < Cmean)]
         result2 = df.query('A < @Cmean and B < @Cmean')
         np.allclose(result1, result2)
Out[25]: True
```

##### 性能：何时使用这些函数

在考虑是否使用 `eval` 和 `query` 时，有两个考虑因素：*计算时间*和*内存使用*。内存使用是最可预测的方面。如前所述，每个涉及 NumPy 数组或 Pandas `DataFrame` 的复合表达式都会导致临时数组的隐式创建。例如，这个：

```
In [26]: x = df[(df.A < 0.5) & (df.B < 0.5)]
```

大致等同于这个：

```
In [27]: tmp1 = df.A < 0.5
         tmp2 = df.B < 0.5
         tmp3 = tmp1 & tmp2
         x = df[tmp3]
```

如果临时 `DataFrame` 的大小与你的可用系统内存（通常是几 GB）相比很大，那么使用 `eval` 或 `query` 表达式是个好主意。你可以使用以下方法检查数组的大致大小（以字节为单位）：

```
In [28]: df.values.nbytes
Out[28]: 32000
```

在性能方面，即使你没有用尽系统内存，`eval` 也可能更快。问题在于你的临时对象与系统 L1 或 L2 CPU 缓存大小（通常是几 MB）的比较；如果它们大得多，那么 `eval` 可以避免在不同内存缓存之间移动值的潜在缓慢操作。实际上，我发现传统方法与 `eval`/`query` 方法之间的计算时间差异通常并不显著——如果有的话，对于较小的数组，传统方法更快！`eval`/`query` 的主要好处在于节省内存，以及它们有时提供的更简洁的语法。

我们在这里介绍了 `eval` 和 `query` 的大部分细节；有关更多信息，你可以参考 Pandas 文档。特别是，可以指定不同的解析器和引擎来运行这些查询；有关详细信息，请参阅文档中[“增强性能”部分](https://oreil.ly/DHNy8)的讨论。

#### 进一步资源

在本书的这一部分，我们介绍了使用 Pandas 进行有效数据分析的许多基础知识。然而，我们的讨论省略了很多内容。要了解更多关于 Pandas 的知识，我推荐以下资源：

- [Pandas 在线文档](http://pandas.pydata.org)：这是获取该软件包完整文档的首选来源。虽然文档中的示例通常基于小型生成数据集，但选项的描述是完整的，并且通常对于理解各种函数的使用非常有用。
- [*Python for Data Analysis*](https://oreil.ly/0hdsf)：由 Wes McKinney（Pandas 的原始创建者）撰写，这本书包含了比我们在本章中所能容纳的更多关于 Pandas 软件包的细节。特别是，McKinney 深入探讨了时间序列工具，这是他作为金融顾问的专长。这本书还有许多将 Pandas 应用于从真实数据集中获取见解的有趣示例。
- [*Effective Pandas*](https://oreil.ly/cn1ls)：这本由 Pandas 开发者 Tom Augspurger 撰写的简短电子书，提供了如何以有效和地道的方式使用 Pandas 库全部功能的简明大纲。
- [Pandas on PyVideo](https://oreil.ly/mh4wI)：从 PyCon 到 SciPy 再到 PyData，许多会议都设有 Pandas 开发者和高级用户的教程。特别是 PyCon 教程，通常由经过严格审查的演讲者主讲。

利用这些资源，结合这些章节中的讲解，我希望你将能够使用 Pandas 来解决你遇到的任何数据分析问题！

## 第四部分. 使用 Matplotlib 进行可视化



我们现在将深入探讨用于 Python 可视化的 Matplotlib 包。Matplotlib 是一个基于 NumPy 数组构建的多平台数据可视化库，旨在与更广泛的 SciPy 生态系统协同工作。它由 John Hunter 于 2002 年构想，最初是作为 IPython 的一个补丁，用于通过`gnuplot`从 IPython 命令行实现交互式 MATLAB 风格的绘图。IPython 的创建者 Fernando Perez 当时正忙于完成他的博士学位，他告诉 John，他可能需要几个月时间才能审查这个补丁。John 将此视为一个契机，决定独立开发，于是 Matplotlib 包诞生了，并于 2003 年发布了 0.1 版本。当它被空间望远镜科学研究所（哈勃望远镜背后的团队）选为首选绘图包时，它获得了早期的推动，该研究所为 Matplotlib 的开发提供了资金支持，并极大地扩展了其功能。

Matplotlib 最重要的特性之一是其能够与多种操作系统和图形后端良好协作。Matplotlib 支持数十种后端和输出类型，这意味着无论你使用哪种操作系统或需要哪种输出格式，都可以依赖它。这种跨平台、面向所有人的方法一直是 Matplotlib 的一大优势。它吸引了庞大的用户群，进而形成了活跃的开发者群体，并使 Matplotlib 在科学 Python 世界中拥有了强大的工具和无处不在的地位。

然而，近年来，Matplotlib 的界面和风格开始显得有些过时。R 语言中较新的工具如`ggplot`和`ggvis`，以及基于 D3js 和 HTML5 canvas 的网页可视化工具包，常常让 Matplotlib 显得笨重和过时。尽管如此，我认为我们不能忽视 Matplotlib 作为一个经过充分测试的跨平台图形引擎的优势。最近的 Matplotlib 版本使得设置新的全局绘图样式相对容易（参见第 34 章），并且人们一直在开发新的包，这些包基于其强大的内部机制，通过更简洁、更现代的 API 来驱动 Matplotlib——例如，Seaborn（在第 36 章中讨论）、[`ggpy`](http://yhat.github.io/ggpy)、[HoloViews](http://holoviews.org)，甚至 Pandas 本身也可以用作 Matplotlib API 的包装器。即使有了这样的包装器，深入研究 Matplotlib 的语法以调整最终绘图输出通常仍然很有用。因此，我相信即使新工具意味着社区逐渐不再直接使用 Matplotlib API，Matplotlib 本身仍将是数据可视化栈中的关键部分。

### 第 25 章. Matplotlib 通用技巧

在我们深入探讨使用 Matplotlib 创建可视化的细节之前，你应该了解一些关于使用该包的有用信息。

#### 导入 Matplotlib

正如我们使用`np`作为 NumPy 的简写，使用`pd`作为 Pandas 的简写一样，我们将使用一些标准的 Matplotlib 导入简写：

```
In [1]: import matplotlib as mpl
        import matplotlib.pyplot as plt
```

`plt`接口是我们将最常使用的，正如你将在本书的这一部分中看到的那样。

#### 设置样式

我们将使用`plt.style`指令为我们的图形选择合适的美学样式。这里我们将设置`classic`样式，这确保我们创建的绘图使用经典的 Matplotlib 样式：

```
In [2]: plt.style.use('classic')
```

在本章中，我们将根据需要调整此样式。有关样式表的更多信息，请参见第 34 章。

#### 显示或不显示？如何显示你的绘图

你看不到的可视化用处不大，但如何查看你的 Matplotlib 绘图取决于上下文。Matplotlib 的最佳使用方式因使用场景而异；大致来说，适用的三种场景是在脚本中、在 IPython 终端中或在 Jupyter notebook 中使用 Matplotlib。

##### 从脚本绘图

如果你在脚本中使用 Matplotlib，`plt.show`函数是你的帮手。`plt.show`启动一个事件循环，查找所有当前活动的`Figure`对象，并打开一个或多个交互式窗口来显示你的图形。

例如，你可能有一个名为*myplot.py*的文件，包含以下内容：

```
# file: myplot.py
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)

plt.plot(x, np.sin(x))
plt.plot(x, np.cos(x))

plt.show()
```

然后你可以从命令行提示符运行此脚本，这将打开一个窗口并显示你的图形：

```
 $ python myplot.py
```

`plt.show`命令在底层做了很多工作，因为它必须与你系统的交互式图形后端进行交互。此操作的细节可能因系统甚至安装而异，但 Matplotlib 会尽力为你隐藏所有这些细节。

需要注意的一点是：`plt.show`命令应*仅在每个 Python 会话中使用一次*，并且通常出现在脚本的末尾。多次使用`show`命令可能导致不可预测的、依赖于后端的行为，应尽量避免。

##### 从 IPython Shell 绘图

Matplotlib 也可以在 IPython shell 中无缝工作（参见第一部分）。如果你指定 Matplotlib 模式，IPython 可以很好地与 Matplotlib 协作。要启用此模式，你可以在启动`ipython`后使用`%matplotlib`魔术命令：

```
In [1]: %matplotlib
Using matplotlib backend: TkAgg

In [2]: import matplotlib.pyplot as plt
```

此时，任何`plt`绘图命令都会导致图形窗口打开，并且可以运行进一步的命令来更新绘图。某些更改（例如修改已绘制线条的属性）不会自动绘制：要强制更新，请使用`plt.draw`。在 IPython 的 Matplotlib 模式下，不需要使用`plt.show`。

##### 从 Jupyter Notebook 绘图

Jupyter notebook 是一个基于浏览器的交互式数据分析工具，可以将叙述、代码、图形、HTML 元素等组合成一个可执行的文档（参见第一部分）。

在 Jupyter notebook 中进行交互式绘图可以通过`%matplotlib`命令完成，其工作方式与 IPython shell 类似。你还可以选择将图形直接嵌入 notebook 中，有两种可能的选项：

*   `%matplotlib inline`会导致你的绘图以*静态*图像的形式嵌入 notebook 中。

*   `%matplotlib notebook`会导致*交互式*绘图嵌入 notebook 中。

对于本书，我们将通常坚持使用默认设置，图形渲染为静态图像（参见图 25-1 了解此基本绘图示例的结果）：

```
In [3]: %matplotlib inline
```

```
In [4]: import numpy as np
        x = np.linspace(0, 10, 100)

        fig = plt.figure()
        plt.plot(x, np.sin(x), '-')
        plt.plot(x, np.cos(x), '--');
```

![pdsh2 2501](img/pdsh2_2501.png)

###### 图 25-1\. 基本绘图示例

##### 将图形保存到文件

Matplotlib 的一个很好的特性是能够将图形保存为多种格式。保存图形可以使用`savefig`命令完成。例如，要将上一个图形保存为 PNG 文件，我们可以运行：

```
In [5]: fig.savefig('my_figure.png')
```

我们现在在当前工作目录中有一个名为*my_figure.png*的文件：

```
In [6]: !ls -lh my_figure.png
Out[6]: -rw-r--r--  1 jakevdp  staff    26K Feb  1 06:15 my_figure.png
```



为了确认它包含我们预期的内容，让我们使用 IPython 的 `Image` 对象来显示此文件的内容（参见图 25-2）。

```
In [7]: from IPython.display import Image
        Image('my_figure.png')
```

![pdsh2 2502](img/pdsh2_2502.png)

###### 图 25-2\. 基础绘图的 PNG 渲染

在 `savefig` 中，文件格式是从给定文件名的扩展名推断出来的。根据你安装的后端，可以使用许多不同的文件格式。你可以通过使用图形画布对象的以下方法来查找你的系统支持的文件类型列表：

```
In [8]: fig.canvas.get_supported_filetypes()
Out[8]: {'eps': 'Encapsulated Postscript',
         'jpg': 'Joint Photographic Experts Group',
         'jpeg': 'Joint Photographic Experts Group',
         'pdf': 'Portable Document Format',
         'pgf': 'PGF code for LaTeX',
         'png': 'Portable Network Graphics',
         'ps': 'Postscript',
         'raw': 'Raw RGBA bitmap',
         'rgba': 'Raw RGBA bitmap',
         'svg': 'Scalable Vector Graphics',
         'svgz': 'Scalable Vector Graphics',
         'tif': 'Tagged Image File Format',
         'tiff': 'Tagged Image File Format'}
```

请注意，在保存图形时，没有必要使用 `plt.show` 或之前讨论的相关命令。

#### 一举两得：两种接口

Matplotlib 一个可能令人困惑的特性是它的双重接口：一个方便的、基于状态的 MATLAB 风格接口，以及一个更强大的面向对象接口。我将在此快速强调两者之间的区别。

##### MATLAB 风格接口

Matplotlib 最初是为 MATLAB 用户设计的 Python 替代品，其大部分语法反映了这一事实。MATLAB 风格的工具包含在 `pyplot` (`plt`) 接口中。例如，以下代码对 MATLAB 用户来说可能看起来相当熟悉（图 25-3 显示了结果）。

```
In [9]: plt.figure()  # 创建一个绘图图形

        # 创建两个面板中的第一个并设置当前坐标轴
        plt.subplot(2, 1, 1) # (行数, 列数, 面板编号)
        plt.plot(x, np.sin(x))

        # 创建第二个面板并设置当前坐标轴
        plt.subplot(2, 1, 2)
        plt.plot(x, np.cos(x));
```

![pdsh2 2503](img/pdsh2_2503.png)

###### 图 25-3\. 使用 MATLAB 风格接口的子图

重要的是要认识到这个接口是*有状态的*：它跟踪“当前”图形和坐标轴，所有 `plt` 命令都应用于这些对象。你可以使用 `plt.gcf`（获取当前图形）和 `plt.gca`（获取当前坐标轴）例程来获取对这些对象的引用。

虽然这种有状态接口对于简单绘图来说快速且方便，但很容易遇到问题。例如，一旦创建了第二个面板，我们如何返回并添加内容到第一个面板？这在 MATLAB 风格接口中是可能的，但有点笨拙。幸运的是，有更好的方法。

##### 面向对象接口

面向对象接口适用于这些更复杂的情况，以及当你想要更多地控制图形时。在面向对象接口中，绘图函数不是依赖于某种“活动”图形或坐标轴的概念，而是显式 `Figure` 和 `Axes` 对象的*方法*。要使用这种绘图风格重新创建之前的图形，如图 25-4 所示，你可以这样做：

```
In [10]: # 首先创建一个绘图网格
         # ax 将是一个包含两个 Axes 对象的数组
         fig, ax = plt.subplots(2)

         # 在相应的对象上调用 plot() 方法
         ax[0].plot(x, np.sin(x))
         ax[1].plot(x, np.cos(x));
```

![pdsh2 2504](img/pdsh2_2504.png)

###### 图 25-4\. 使用面向对象接口的子图

对于更简单的绘图，选择哪种风格在很大程度上取决于个人偏好，但随着绘图变得越来越复杂，面向对象方法可能成为必需。在接下来的章节中，我们将根据最方便的情况，在 MATLAB 风格和面向对象接口之间切换。在大多数情况下，差异很小，就像将 `plt.plot` 切换为 `ax.plot`，但有一些陷阱，我将在后续章节中遇到时重点指出。

### 第 26 章 简单线图

也许所有绘图中最简单的是单个函数 *y* = *f*(*x*) 的可视化。在这里，我们将首次了解如何创建这种类型的简单绘图。与所有后续章节一样，我们将从设置笔记本以进行绘图并导入我们将使用的包开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

对于所有 Matplotlib 绘图，我们首先创建一个图形和坐标轴。在其最简单的形式中，可以这样做（参见图 26-1）。

```
In [2]: fig = plt.figure()
        ax = plt.axes()
```

在 Matplotlib 中，*图形*（`plt.Figure` 类的一个实例）可以被认为是一个单一的容器，包含所有代表坐标轴、图形、文本和标签的对象。*坐标轴*（`plt.Axes` 类的一个实例）就是我们上面看到的：一个带有刻度、网格和标签的边界框，它最终将包含构成我们可视化的绘图元素。在本书的这一部分，我将通常使用变量名 `fig` 来指代图形实例，使用 `ax` 来指代坐标轴实例或坐标轴实例组。

![pdsh2 2601](img/pdsh2_2601.png)

###### 图 26-1\. 一个空的网格坐标轴

一旦我们创建了坐标轴，我们就可以使用 `ax.plot` 方法来绘制一些数据。让我们从一个简单的正弦波开始，如图 26-2 所示。

```
In [3]: fig = plt.figure()
        ax = plt.axes()

        x = np.linspace(0, 10, 1000)
        ax.plot(x, np.sin(x));
```

![pdsh2 2602](img/pdsh2_2602.png)

###### 图 26-2\. 一个简单的正弦波

请注意，最后一行末尾的分号是有意为之的：它抑制了绘图的文本表示从输出中显示。

或者，我们可以使用 PyLab 接口，让图形和坐标轴在后台为我们创建（关于这两种接口的讨论，请参见第四部分）；如图 26-3 所示，结果是相同的。

```
In [4]: plt.plot(x, np.sin(x));
```

![pdsh2 2603](img/pdsh2_2603.png)

###### 图 26-3\. 通过面向对象接口绘制的简单正弦波

如果我们想创建一个包含多条线的单个图形（参见图 26-4），我们可以简单地多次调用 `plot` 函数：

```
In [5]: plt.plot(x, np.sin(x))
        plt.plot(x, np.cos(x));
```

这就是在 Matplotlib 中绘制简单函数的全部内容！我们现在将深入探讨一些关于如何控制坐标轴和线条外观的更多细节。

![pdsh2 2604](img/pdsh2_2604.png)

###### 图 26-4\. 多条线的重叠绘图

#### 调整绘图：线条颜色和样式

你可能希望对绘图进行的第一个调整是控制线条颜色和样式。`plt.plot` 函数接受额外的参数，可用于指定这些内容。要调整颜色，你可以使用 `color` 关键字，它接受一个字符串参数，代表几乎任何可以想象的颜色。颜色可以用多种方式指定；有关以下示例的输出，请参见图 26-5：



#### 调整绘图：坐标轴限制

Matplotlib 在为绘图选择默认坐标轴限制方面做得相当不错，但有时我们希望进行更精细的控制。调整限制最基本的方法是使用 `plt.xlim` 和 `plt.ylim` 函数（参见图 26-8）。

```
In [9]: plt.plot(x, np.sin(x))

        plt.xlim(-1, 11)
        plt.ylim(-1.5, 1.5);
```

![pdsh2 2608](img/pdsh2_2608.png)

###### 图 26-8. 设置坐标轴限制的示例

如果出于某种原因你希望某个坐标轴反向显示，只需反转参数的顺序即可（参见图 26-9）。

```
In [10]: plt.plot(x, np.sin(x))

         plt.xlim(10, 0)
         plt.ylim(1.2, -1.2);
```

![pdsh2 2609](img/pdsh2_2609.png)

###### 图 26-9. 反转 y 轴的示例

一个有用的关联方法是 `plt.axis`（注意这里 *axes*（带 *e*）和 *axis*（带 *i*）之间可能存在的混淆），它允许对坐标轴限制进行更定性的指定。例如，你可以自动收紧当前内容周围的边界，如图 26-10 所示。

```
In [11]: plt.plot(x, np.sin(x))
         plt.axis('tight');
```

![pdsh2 2610](img/pdsh2_2610.png)

###### 图 26-10. “紧凑”布局的示例

或者你可以指定你想要一个相等的坐标轴比例，使得 `x` 中的一个单位在视觉上等同于 `y` 中的一个单位，如图 26-11 所示。

```
In [12]: plt.plot(x, np.sin(x))
         plt.axis('equal');
```

![pdsh2 2611](img/pdsh2_2611.png)

###### 图 26-11. “相等”布局的示例，单位与输出分辨率匹配

其他坐标轴选项包括 `'on'`、`'off'`、`'square'`、`'image'` 等。有关这些选项的更多信息，请参阅 `plt.axis` 的文档字符串。

#### 标记绘图

作为本章的最后一部分，我们将简要介绍绘图的标记：标题、坐标轴标签和简单的图例。标题和坐标轴标签是最简单的此类标记——有方法可以快速设置它们（参见图 26-12）。

```
In [13]: plt.plot(x, np.sin(x))
         plt.title("A Sine Curve")
         plt.xlabel("x")
         plt.ylabel("sin(x)");
```

![pdsh2 2612](img/pdsh2_2612.png)

###### 图 26-12. 坐标轴标签和标题的示例

这些标签的位置、大小和样式可以通过函数的可选参数进行调整，具体描述见文档字符串。

当在单个坐标轴内显示多条线时，创建一个标记每种线型的绘图图例会很有用。同样，Matplotlib 有一种内置的快速创建此类图例的方法；它是通过（你猜对了）`plt.legend` 方法完成的。虽然有几种有效的使用方法，但我发现最简单的方法是使用 `plot` 函数的 `label` 关键字来指定每条线的标签（参见图 26-13）。

```
In [14]: plt.plot(x, np.sin(x), '-g', label='sin(x)')
         plt.plot(x, np.cos(x), ':b', label='cos(x)')
         plt.axis('equal')

         plt.legend();
```

![pdsh2 2613](img/pdsh2_2613.png)

###### 图 26-13. 绘图图例示例

如你所见，`plt.legend` 函数会跟踪线型和颜色，并将它们与正确的标签匹配。有关指定和格式化绘图图例的更多信息，请参阅 `plt.legend` 的文档字符串；此外，我们将在第 29 章中介绍一些更高级的图例选项。

#### Matplotlib 注意事项

虽然大多数 `plt` 函数可以直接转换为 `ax` 方法（`plt.plot` → `ax.plot`，`plt.legend` → `ax.legend` 等），但并非所有命令都是如此。特别是，用于设置限制、标签和标题的函数略有修改。在 MATLAB 风格的函数和面向对象的方法之间进行转换时，请进行以下更改：

*   `plt.xlabel` → `ax.set_xlabel`

*   `plt.ylabel` → `ax.set_ylabel`

*   `plt.xlim` → `ax.set_xlim`

*   `plt.ylim` → `ax.set_ylim`

*   `plt.title` → `ax.set_title`

在绘图的面向对象接口中，与其单独调用这些函数，使用 `ax.set` 方法一次性设置所有这些属性通常更方便（参见图 26-14）。

```
In [15]: ax = plt.axes()
         ax.plot(x, np.sin(x))
         ax.set(xlim=(0, 10), ylim=(-2, 2),
                xlabel='x', ylabel='sin(x)',
                title='A Simple Plot');
```

![pdsh2 2614](img/pdsh2_2614.png)

###### 图 26-14. 使用 `ax.set` 一次性设置多个属性的示例

### 第 27 章. 简单散点图

另一种常用的绘图类型是简单散点图，它是折线图的近亲。点不是由线段连接，而是用点、圆或其他形状单独表示。我们将从设置绘图笔记本和导入我们将使用的包开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

#### 使用 plt.plot 绘制散点图



在上一章中，我们学习了使用 `plt.plot`/`ax.plot` 来绘制线图。事实证明，这个相同的函数也可以用来生成散点图（参见图 27-1）。

```
In [2]: x = np.linspace(0, 10, 30)
        y = np.sin(x)

        plt.plot(x, y, 'o', color='black');
```

![pdsh2 2701](img/pdsh2_2701.png)

###### 图 27-1\. 散点图示例

函数调用中的第三个参数是一个字符，代表用于绘图的符号类型。正如你可以指定 `'-'` 或 `'--'` 等选项来控制线型一样，标记样式也有自己的一套短字符串代码。所有可用符号的完整列表可以在 `plt.plot` 的文档中查看，或者在 Matplotlib 的[在线文档](https://oreil.ly/tmYIL)中查看。大多数可能性都相当直观，这里演示了一些更常见的用法（参见图 27-2）。

```
In [3]: rng = np.random.default_rng(0)
        for marker in ['o', '.', ',', 'x', '+', 'v', '^', '<', '>', 's', 'd']:
            plt.plot(rng.random(2), rng.random(2), marker, color='black',
                     label="marker='{0}'".format(marker))
        plt.legend(numpoints=1, fontsize=13)
        plt.xlim(0, 1.8);
```

![pdsh2 2702](img/pdsh2_2702.png)

###### 图 27-2\. 点标记演示

为了获得更多可能性，这些字符代码可以与线条和颜色代码结合使用，以绘制点并用一条线连接它们（参见图 27-3）。

```
In [4]: plt.plot(x, y, '-ok');
```

![pdsh2 2703](img/pdsh2_2703.png)

###### 图 27-3\. 结合线和点标记

`plt.plot` 的其他关键字参数指定了线条和标记的各种属性，如图 27-4 所示。

```
In [5]: plt.plot(x, y, '-p', color='gray',
                 markersize=15, linewidth=4,
                 markerfacecolor='white',
                 markeredgecolor='gray',
                 markeredgewidth=2)
        plt.ylim(-1.2, 1.2);
```

![pdsh2 2704](img/pdsh2_2704.png)

###### 图 27-4\. 自定义线和点标记

这些选项使得 `plt.plot` 成为 Matplotlib 中二维绘图的主要工具。有关可用选项的完整描述，请参阅 [`plt.plot` 文档](https://oreil.ly/ON1xj)。

#### 使用 `plt.scatter` 绘制散点图

创建散点图的第二种、也是更强大的方法是 `plt.scatter` 函数，它的用法与 `plt.plot` 函数非常相似（参见图 27-5）。

```
In [6]: plt.scatter(x, y, marker='o');
```

![pdsh2 2705](img/pdsh2_2705.png)

###### 图 27-5\. 一个简单的散点图

`plt.scatter` 与 `plt.plot` 的主要区别在于，它可以用来创建散点图，其中每个点的属性（大小、面颜色、边颜色等）可以单独控制或映射到数据。

让我们通过创建一个具有多种颜色和大小点的随机散点图来展示这一点。为了更好地看到重叠的结果，我们还将使用 `alpha` 关键字来调整透明度级别（参见图 27-6）。

```
In [7]: rng = np.random.default_rng(0)
        x = rng.normal(size=100)
        y = rng.normal(size=100)
        colors = rng.random(100)
        sizes = 1000 * rng.random(100)

        plt.scatter(x, y, c=colors, s=sizes, alpha=0.3)
        plt.colorbar();  # 显示颜色条
```

![pdsh2 2706](img/pdsh2_2706.png)

###### 图 27-6\. 改变散点图中点的大小和颜色

请注意，颜色参数会自动映射到颜色条（此处由 `colorbar` 命令显示），而大小参数以像素为单位给出。通过这种方式，点的颜色和大小可以用来在可视化中传达信息，以实现多维数据的可视化。

例如，我们可以使用 Scikit-Learn 中的鸢尾花数据集，其中每个样本是三种花之一，并且其花瓣和萼片的大小都经过了仔细测量（参见图 27-7）。

```
In [8]: from sklearn.datasets import load_iris
        iris = load_iris()
        features = iris.data.T

        plt.scatter(features[0], features[1], alpha=0.4,
                    s=100*features[3], c=iris.target, cmap='viridis')
        plt.xlabel(iris.feature_names[0])
        plt.ylabel(iris.feature_names[1]);
```

![pdsh2 2707](img/pdsh2_2707.png)

###### 图 27-7\. 使用点属性编码鸢尾花数据的特征^(1)

我们可以看到，这个散点图使我们能够同时探索数据的四个不同维度：每个点的 (*x*, *y*) 位置对应于萼片的长度和宽度，点的大小与花瓣宽度有关，而颜色则与特定的花种有关。像这样的多色、多特征散点图对于数据的探索和展示都很有用。

#### `plot` 与 `scatter`：关于效率的说明

除了 `plt.plot` 和 `plt.scatter` 中可用的不同功能外，为什么你可能会选择使用其中一个而不是另一个？虽然对于少量数据来说这并不重要，但当数据集增长到几千个点以上时，`plt.plot` 可能会明显比 `plt.scatter` 更高效。原因是 `plt.scatter` 能够为每个点渲染不同的大小和/或颜色，因此渲染器必须执行额外的工作来单独构建每个点。另一方面，使用 `plt.plot` 时，每个点的标记保证是相同的，因此确定点外观的工作只需为整个数据集执行一次。对于大型数据集，这种差异可能导致性能上的巨大差异，因此，对于大型数据集，应优先选择 `plt.plot` 而不是 `plt.scatter`。

#### 可视化不确定性

对于任何科学测量，准确地说明不确定性几乎与准确报告数值本身同样重要，甚至更重要。例如，假设我正在使用一些天体物理观测来估计哈勃常数，即宇宙膨胀率的局部测量值。我知道目前的文献建议值约为 70 (km/s)/Mpc，而我用我的方法测量的值为 74 (km/s)/Mpc。这些值一致吗？根据这些信息，唯一正确的答案是：无法知道。

假设我用报告的不确定性来补充这些信息：目前的文献建议值为 70 ± 2.5 (km/s)/Mpc，而我的方法测量的值为 74 ± 5 (km/s)/Mpc。现在这些值一致吗？这是一个可以定量回答的问题。

在数据和结果的可视化中，有效地显示这些误差可以使图表传达更完整的信息。

##### 基本误差线

可视化不确定性的一种标准方法是使用误差线。基本的误差线可以通过单个 Matplotlib 函数调用来创建，如图 27-8 所示。

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

```
In [2]: x = np.linspace(0, 10, 50)
        dy = 0.8
        y = np.sin(x) + dy * np.random.randn(50)

        plt.errorbar(x, y, yerr=dy, fmt='.k');
```

这里的 `fmt` 是一个格式代码，用于控制线条和点的外观，其语法与上一章和本章前面概述的 `plt.plot` 中使用的简写相同。



![pdsh2 2708](img/pdsh2_2708.png)

###### 图 27-8\. 误差线示例

除了这些基本选项外，`errorbar` 函数还有许多选项可以微调输出。使用这些附加选项，你可以轻松自定义误差线图的美观性。我经常发现，特别是在拥挤的图中，让误差线比数据点本身更浅一些会很有帮助（参见图 27-9）。

```
In [3]: plt.errorbar(x, y, yerr=dy, fmt='o', color='black',
                     ecolor='lightgray', elinewidth=3, capsize=0);
```

![pdsh2 2709](img/pdsh2_2709.png)

###### 图 27-9\. 自定义误差线

除了这些选项，你还可以指定水平误差线、单侧误差线以及许多其他变体。有关可用选项的更多信息，请参阅 `plt.errorbar` 的文档字符串。

##### 连续误差

在某些情况下，希望在连续量上显示误差线。虽然 Matplotlib 没有为此类应用提供内置的便捷例程，但结合 `plt.plot` 和 `plt.fill_between` 等基本元素来获得有用的结果相对容易。

这里我们将执行一个简单的*高斯过程回归*，使用 Scikit-Learn API（详见第 38 章）。这是一种将非常灵活的非参数函数拟合到数据的方法，并带有连续的不确定性度量。我们在此不会深入探讨高斯过程回归的细节，而是专注于如何可视化这种连续的误差度量：

```
In [4]: from sklearn.gaussian_process import GaussianProcessRegressor

        # define the model and draw some data
        model = lambda x: x * np.sin(x)
        xdata = np.array([1, 3, 5, 6, 8])
        ydata = model(xdata)

        # Compute the Gaussian process fit
        gp = GaussianProcessRegressor()
        gp.fit(xdata[:, np.newaxis], ydata)

        xfit = np.linspace(0, 10, 1000)
        yfit, dyfit = gp.predict(xfit[:, np.newaxis], return_std=True)
```

我们现在有了 `xfit`、`yfit` 和 `dyfit`，它们采样了数据的连续拟合。我们可以像上一节那样将它们传递给 `plt.errorbar` 函数，但我们并不真的想绘制 1,000 个点和 1,000 条误差线。相反，我们可以使用 `plt.fill_between` 函数并配以浅色来可视化这种连续误差（参见图 27-10）。

```
In [5]: # Visualize the result
        plt.plot(xdata, ydata, 'or')
        plt.plot(xfit, yfit, '-', color='gray')
        plt.fill_between(xfit, yfit - dyfit, yfit + dyfit,
                         color='gray', alpha=0.2)
        plt.xlim(0, 10);
```

![pdsh2 2710](img/pdsh2_2710.png)

###### 图 27-10\. 用填充区域表示连续不确定性

看一下 `fill_between` 的调用签名：我们传递一个 x 值，然后是下 *y* 边界，再是上 *y* 边界，结果就是这些区域之间的面积被填充了。

生成的图形直观地展示了高斯过程回归算法的工作原理：在靠近测量数据点的区域，模型受到强烈约束，这反映在较小的模型不确定性上。在远离测量数据点的区域，模型没有受到强烈约束，模型不确定性增加。

有关 `plt.fill_between`（以及密切相关的 `plt.fill` 函数）可用选项的更多信息，请参阅函数文档字符串或 Matplotlib 文档。

最后，如果这对你来说似乎有点过于底层，请参阅第 36 章，其中我们讨论了 Seaborn 包，它拥有更简洁的 API 来可视化此类连续误差线。

^(1) 本图的全彩版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

### 第 28 章\. 密度图与等高线图

有时使用等高线或颜色编码区域在二维中显示三维数据很有用。有三个 Matplotlib 函数对此任务很有帮助：`plt.contour` 用于等高线图，`plt.contourf` 用于填充等高线图，`plt.imshow` 用于显示图像。本章将介绍使用这些函数的几个示例。我们将首先设置绘图环境并导入我们将使用的函数：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-white')
        import numpy as np
```

#### 可视化三维函数

我们的第一个示例演示了使用函数 *z* = *f*(*x*, *y*) 的等高线图，其中 *f* 采用以下特定选择（我们在第 8 章中见过这个例子，当时我们将其用作数组广播的激励示例）：

```
In [2]: def f(x, y):
            return np.sin(x) ** 10 + np.cos(10 + y * x) * np.cos(x)
```

可以使用 `plt.contour` 函数创建等高线图。它接受三个参数：*x* 值的网格、*y* 值的网格和 *z* 值的网格。*x* 和 *y* 值代表图上的位置，*z* 值将由等高线级别表示。准备此类数据最直接的方法可能是使用 `np.meshgrid` 函数，它从一维数组构建二维网格：

```
In [3]: x = np.linspace(0, 5, 50)
        y = np.linspace(0, 5, 40)

        X, Y = np.meshgrid(x, y)
        Z = f(X, Y)
```

现在让我们用标准的纯线条等高线图来看看这个结果（参见图 28-1）。

```
In [4]: plt.contour(X, Y, Z, colors='black');
```

![pdsh2 2801](img/pdsh2_2801.png)

###### 图 28-1\. 用等高线可视化三维数据

请注意，当使用单一颜色时，负值用虚线表示，正值用实线表示。或者，可以通过 `cmap` 参数指定颜色映射表来对线条进行颜色编码。这里我们还将指定希望绘制更多线条，在数据范围内以 20 个等间距间隔绘制，如图 28-2 所示。

```
In [5]: plt.contour(X, Y, Z, 20, cmap='RdGy');
```

![pdsh2 2802](img/pdsh2_2802.png)

###### 图 28-2\. 用彩色等高线可视化三维数据

这里我们选择了 `RdGy`（*Red–Gray* 的缩写）颜色映射表，这对于发散数据（即围绕零有正负变化的数据）是一个不错的选择。Matplotlib 有各种各样的颜色映射表可用，你可以在 IPython 中通过 `plt.cm` 模块的制表符补全轻松浏览：

```
plt.cm.<TAB>
```

我们的图看起来更好了，但线条之间的空白可能有点分散注意力。我们可以通过切换到使用 `plt.contourf` 函数的填充等高线图来改变这一点，其语法与 `plt.contour` 基本相同。

此外，我们将添加一个 `plt.colorbar` 命令，它为图创建一个带有标签颜色信息的附加轴（参见图 28-3）。

```
In [6]: plt.contourf(X, Y, Z, 20, cmap='RdGy')
        plt.colorbar();
```

![pdsh2 2803](img/pdsh2_2803.png)

###### 图 28-3\. 用填充等高线可视化三维数据

颜色条清楚地表明黑色区域是“山峰”，而红色区域是“山谷”。



这个图表的一个潜在问题是它有点斑驳：颜色的层次是离散的而非连续的，这并非总是我们想要的。可以通过将等高线数量设置为一个非常大的数字来解决这个问题，但这会导致绘图效率相当低下：Matplotlib 必须为每个层级渲染一个新的多边形。生成平滑表示的一个更好方法是使用 `plt.imshow` 函数，它提供了 `interpolation` 参数来生成数据的平滑二维表示（参见图 28-4）。

```
In [7]: plt.imshow(Z, extent=[0, 5, 0, 5], origin='lower', cmap='RdGy',
                   interpolation='gaussian', aspect='equal')
        plt.colorbar();
```

![pdsh2 2804](img/pdsh2_2804.png)

###### 图 28-4. 将三维数据表示为图像

然而，`plt.imshow` 有几个潜在的注意事项：

*   它不接受 *x* 和 *y* 网格，因此你必须手动指定图像在绘图上的 *extent* [*xmin*, *xmax*, *ymin*, *ymax*]。

*   默认情况下，它遵循标准图像数组定义，原点在左上角，而不是像大多数等高线图那样在左下角。在显示网格化数据时，必须更改此设置。

*   它会自动调整坐标轴的纵横比以匹配输入数据；这可以通过 `aspect` 参数来更改。

最后，有时将等高线图和图像图结合起来会很有用。例如，这里我们将使用一个半透明的背景图像（通过 `alpha` 参数设置透明度），并使用 `plt.clabel` 函数在等高线本身上叠加带有标签的等高线（参见图 28-5）。

```
In [8]: contours = plt.contour(X, Y, Z, 3, colors='black')
        plt.clabel(contours, inline=True, fontsize=8)

        plt.imshow(Z, extent=[0, 5, 0, 5], origin='lower',
                   cmap='RdGy', alpha=0.5)
        plt.colorbar();
```

![pdsh2 2805](img/pdsh2_2805.png)

###### 图 28-5. 图像上叠加带标签的等高线

这三个函数——`plt.contour`、`plt.contourf` 和 `plt.imshow`——的组合为在二维图中显示这类三维数据提供了几乎无限的可能性。有关这些函数中可用选项的更多信息，请参阅它们的文档字符串。如果你对这类数据的三维可视化感兴趣，请参阅第 35 章。

#### 直方图、分箱与密度

一个简单的直方图可以是理解数据集的绝佳第一步。早些时候，我们看到了 Matplotlib 直方图函数的预览（在第 9 章中讨论），一旦完成常规的样板导入，它就能用一行代码创建一个基本的直方图（参见图 28-6）。

```
In [1]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-white')

        rng = np.random.default_rng(1701)
        data = rng.normal(size=1000)
```

```
In [2]: plt.hist(data);
```

![pdsh2 2806](img/pdsh2_2806.png)

###### 图 28-6. 一个简单的直方图

`hist` 函数有许多选项可以调整计算和显示；这里有一个更自定义直方图的示例，如图 28-7 所示。

```
In [3]: plt.hist(data, bins=30, density=True, alpha=0.5,
                 histtype='stepfilled', color='steelblue',
                 edgecolor='none');
```

![pdsh2 2807](img/pdsh2_2807.png)

###### 图 28-7. 一个自定义的直方图

`plt.hist` 的文档字符串中有更多关于其他可用自定义选项的信息。我发现 `histtype='stepfilled'` 与一些透明度 `alpha` 的这种组合在比较多个分布的直方图时很有帮助（参见图 28-8）。

```
In [4]: x1 = rng.normal(0, 0.8, 1000)
        x2 = rng.normal(-2, 1, 1000)
        x3 = rng.normal(3, 2, 1000)

        kwargs = dict(histtype='stepfilled', alpha=0.3, density=True, bins=40)

        plt.hist(x1, **kwargs)
        plt.hist(x2, **kwargs)
        plt.hist(x3, **kwargs);
```

![pdsh2 2808](img/pdsh2_2808.png)

###### 图 28-8. 叠加多个直方图^(1)

如果你对计算但不显示直方图感兴趣（即计算给定分箱中的点数），可以使用 `np.histogram` 函数：

```
In [5]: counts, bin_edges = np.histogram(data, bins=5)
        print(counts)
Out[5]: [ 23 241 491 224  21]
```

#### 二维直方图与分箱

正如我们通过将数轴划分为分箱来创建一维直方图一样，我们也可以通过将点分配到二维分箱中来创建二维直方图。我们将简要介绍几种实现方法。首先定义一些数据——从多元高斯分布中抽取的 `x` 和 `y` 数组：

```
In [6]: mean = [0, 0]
        cov = [[1, 1], [1, 2]]
        x, y = rng.multivariate_normal(mean, cov, 10000).T
```

##### plt.hist2d：二维直方图

绘制二维直方图的一种直接方法是使用 Matplotlib 的 `plt.hist2d` 函数（参见图 28-9）。

```
In [7]: plt.hist2d(x, y, bins=30)
        cb = plt.colorbar()
        cb.set_label('counts in bin')
```

![pdsh2 2809](img/pdsh2_2809.png)

###### 图 28-9. 使用 plt.hist2d 绘制的二维直方图

就像 `plt.hist` 一样，`plt.hist2d` 有许多额外的选项来微调绘图和分箱，这些在函数文档字符串中有很好的概述。此外，正如 `plt.hist` 在 `np.histogram` 中有对应物一样，`plt.hist2d` 在 `np.histogram2d` 中也有对应物：

```
In [8]: counts, xedges, yedges = np.histogram2d(x, y, bins=30)
        print(counts.shape)
Out[8]: (30, 30)
```

有关当维度超过两个时这种直方图分箱的推广，请参阅 `np.histogramdd` 函数。

##### plt.hexbin：六边形分箱

二维直方图在坐标轴上创建了一个正方形的镶嵌。这种镶嵌的另一个自然形状是正六边形。为此，Matplotlib 提供了 `plt.hexbin` 例程，它表示在六边形网格内分箱的二维数据集（参见图 28-10）。

```
In [9]: plt.hexbin(x, y, gridsize=30)
        cb = plt.colorbar(label='count in bin')
```

![pdsh2 2810](img/pdsh2_2810.png)

###### 图 28-10. 使用 plt.hexbin 绘制的二维直方图

`plt.hexbin` 有许多额外的选项，包括为每个点指定权重以及将每个分箱的输出更改为任何 NumPy 聚合函数（权重的平均值、权重的标准差等）的能力。

##### 核密度估计

另一种在多维中估计和表示密度的常用方法是*核密度估计*（KDE）。这将在第 49 章中更详细地讨论，但现在我只想提到，KDE 可以被看作是一种将空间中的点“涂抹”开并将结果相加以获得平滑函数的方法。`scipy.stats` 包中存在一个极其快速和简单的 KDE 实现。这是一个使用 KDE 的快速示例（参见图 28-11）。



### 第 29 章 自定义绘图图例

绘图图例为可视化赋予意义，为各种绘图元素分配含义。我们之前已经了解了如何创建简单的图例；现在，我们将探讨如何在 Matplotlib 中自定义图例的位置和外观。

最简单的图例可以通过 `plt.legend` 命令创建，该命令会自动为任何带标签的绘图元素创建图例（参见 图 29-1）。

```python
In [1]: import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
```

```python
In [2]: %matplotlib inline
        import numpy as np
```

```python
In [3]: x = np.linspace(0, 10, 1000)
        fig, ax = plt.subplots()
        ax.plot(x, np.sin(x), '-b', label='Sine')
        ax.plot(x, np.cos(x), '--r', label='Cosine')
        ax.axis('equal')
        leg = ax.legend()
```

![pdsh2 2901](img/pdsh2_2901.png)

###### 图 29-1\. 默认的绘图图例

但是，我们可能希望以多种方式自定义这样的图例。例如，我们可以指定位置并开启边框（参见 图 29-2）。

```python
In [4]: ax.legend(loc='upper left', frameon=True)
        fig
```

![pdsh2 2902](img/pdsh2_2902.png)

###### 图 29-2\. 自定义的绘图图例

我们可以使用 `ncol` 命令来指定图例中的列数，如 图 29-3 所示。

```python
In [5]: ax.legend(loc='lower center', ncol=2)
        fig
```

![pdsh2 2903](img/pdsh2_2903.png)

###### 图 29-3\. 双列绘图图例

我们还可以使用圆角框（`fancybox`）或添加阴影、更改边框的透明度（alpha 值），或更改文本周围的填充（参见 图 29-4）。

```python
In [6]: ax.legend(frameon=True, fancybox=True, framealpha=1,
                  shadow=True, borderpad=1)
        fig
```

有关可用图例选项的更多信息，请参阅 `plt.legend` 的文档字符串。

![pdsh2 2904](img/pdsh2_2904.png)

###### 图 29-4\. 使用圆角框的绘图图例

#### 为图例选择元素

正如我们已经看到的，默认情况下，图例包含绘图中所有带标签的元素。如果这不是我们想要的，我们可以使用 `plot` 命令返回的对象来微调哪些元素和标签出现在图例中。`plt.plot` 能够一次创建多条线，并返回一个创建的线实例列表。将其中任何一个传递给 `plt.legend`，将告诉它要标识哪些元素，以及我们想要指定的标签（参见 图 29-5）。

```python
In [7]: y = np.sin(x[:, np.newaxis] + np.pi * np.arange(0, 2, 0.5))
        lines = plt.plot(x, y)

        # lines 是一个 plt.Line2D 实例的列表
        plt.legend(lines[:2], ['first', 'second'], frameon=True);
```

![pdsh2 2905](img/pdsh2_2905.png)

###### 图 29-5\. 自定义图例元素^(1)

我在实践中通常发现，使用第一种方法更清晰，即为希望在图例中显示的绘图元素应用标签（参见 图 29-6）。

```python
In [8]: plt.plot(x, y[:, 0], label='first')
        plt.plot(x, y[:, 1], label='second')
        plt.plot(x, y[:, 2:])
        plt.legend(frameon=True);
```

请注意，图例会忽略所有未设置 `label` 属性的元素。

![pdsh2 2906](img/pdsh2_2906.png)

###### 图 29-6\. 自定义图例元素的另一种方法^(2)

#### 表示点大小的图例

有时，图例的默认设置不足以满足给定的可视化需求。例如，也许你正在使用点的大小来标记数据的某些特征，并希望创建一个反映这一点的图例。下面是一个例子，我们将使用点的大小来表示加利福尼亚州城市的人口。我们希望有一个图例来指定点大小的比例，我们将通过绘制一些带标签但无条目的数据来实现这一点（参见 图 29-7）。

```python
In [9]: # 取消注释以下载数据
        # url = ('https://raw.githubusercontent.com/jakevdp/
        #        PythonDataScienceHandbook/''master/notebooks/data/
        #        california_cities.csv')
        # !cd data && curl -O {url}
```

```python
In [10]: import pandas as pd
         cities = pd.read_csv('data/california_cities.csv')

         # 提取我们感兴趣的数据
         lat, lon = cities['latd'], cities['longd']
         population, area = cities['population_total'], cities['area_total_km2']

         # 绘制散点图，使用大小和颜色，但不使用标签
         plt.scatter(lon, lat, label=None,
                     c=np.log10(population), cmap='viridis',
                     s=area, linewidth=0, alpha=0.5)
         plt.axis('equal')
         plt.xlabel('longitude')
         plt.ylabel('latitude')
         plt.colorbar(label='log$_{10}$(population)')
         plt.clim(3, 7)

         # 这里我们创建一个图例：
         # 我们将绘制具有所需大小和标签的空列表
         for area in [100, 300, 500]:
             plt.scatter([], [], c='k', alpha=0.3, s=area,
                         label=str(area) + ' km$²$')
         plt.legend(scatterpoints=1, frameon=False, labelspacing=1,
                    title='City Area')

         plt.title('California Cities: Area and Population');
```

![pdsh2 2907](img/pdsh2_2907.png)

###### 图 29-7\. 加利福尼亚州城市的位置、地理面积和人口

图例总是会引用绘图上的某个对象，因此如果我们想显示一个特定的形状，就需要绘制它。在这种情况下，我们想要的对象（灰色圆圈）不在绘图上，所以我们通过绘制空列表来模拟它们。回想一下，图例只列出指定了标签的绘图元素。

通过绘制空列表，我们创建了带标签的绘图对象，这些对象被图例捕获，现在我们的图例告诉了我们一些有用的信息。这种策略对于创建更复杂的可视化非常有用。



#### 多图例

有时在设计图表时，你可能希望在同一坐标轴上添加多个图例。遗憾的是，Matplotlib 并未提供便捷的实现方式：通过标准的 `legend` 接口，只能为整个图表创建一个图例。如果你尝试使用 `plt.legend` 或 `ax.legend` 创建第二个图例，它会直接覆盖第一个图例。我们可以通过从头创建一个新的图例艺术家（`Artist` 是 Matplotlib 用于视觉属性的基类）来绕过此限制，然后使用更底层的 `ax.add_artist` 方法手动将第二个艺术家添加到图表中（参见 图 29-8）。

```python
In [11]: fig, ax = plt.subplots()

         lines = []
         styles = ['-', '--', '-.', ':']
         x = np.linspace(0, 10, 1000)

         for i in range(4):
             lines += ax.plot(x, np.sin(x - i * np.pi / 2),
                              styles[i], color='black')
         ax.axis('equal')

         # Specify the lines and labels of the first legend
         ax.legend(lines[:2], ['line A', 'line B'], loc='upper right')

         # Create the second legend and add the artist manually
         from matplotlib.legend import Legend
         leg = Legend(ax, lines[2:], ['line C', 'line D'], loc='lower right')
         ax.add_artist(leg);
```

这让我们得以一窥构成任何 Matplotlib 图表的底层艺术家对象。如果你查看 `ax.legend` 的源代码（回想一下，你可以在 Jupyter notebook 中使用 `ax.legend??` 来查看），你会发现该函数实际上只包含一些创建合适 `Legend` 艺术家的逻辑，该艺术家随后被保存在 `legend_` 属性中，并在绘制图表时添加到图形中。

![pdsh2 2908](img/pdsh2_2908.png)

###### 图 29-8. 分割的图表图例

^(1) 本图的全彩版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

^(2) 本图的全彩版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

### 第 30 章. 自定义颜色条

图例用于标识离散点的离散标签。对于基于点、线或区域颜色的连续标签，带标签的颜色条是一个非常有用的工具。在 Matplotlib 中，颜色条被绘制为一个独立的坐标轴，可以为图表中颜色的含义提供图例。由于本书以黑白印刷，本章附有[在线补充材料](https://oreil.ly/PDSH_GitHub)，你可以在其中查看全彩图表。我们将首先设置绘图环境并导入我们将使用的函数：

```python
In [1]: import matplotlib.pyplot as plt
        plt.style.use('seaborn-white')
```

```python
In [2]: %matplotlib inline
        import numpy as np
```

正如我们已经多次看到的，最简单的颜色条可以使用 `plt.colorbar` 函数创建（参见 图 30-1）。

```python
In [3]: x = np.linspace(0, 10, 1000)
        I = np.sin(x) * np.cos(x[:, np.newaxis])

        plt.imshow(I)
        plt.colorbar();
```

###### 注意

全彩图表可在 [GitHub 上的补充材料](https://oreil.ly/PDSH_GitHub)中找到。

现在我们将讨论一些自定义这些颜色条并在各种情况下有效使用它们的想法。

![pdsh2 3001](img/pdsh2_3001.png)

###### 图 30-1. 一个简单的颜色条图例

#### 自定义颜色条

颜色映射表可以通过创建可视化的绘图函数的 `cmap` 参数来指定（参见 图 30-2）。

```python
In [4]: plt.imshow(I, cmap='Blues');
```

![pdsh2 3002](img/pdsh2_3002.png)

###### 图 30-2. 蓝色系颜色映射表

可用颜色映射表的名称位于 `plt.cm` 命名空间中；使用 IPython 的制表符补全功能将为你提供内置可能性的完整列表：

```python
plt.cm.<TAB>
```

但*能够*选择颜色映射表只是第一步：更重要的是如何在众多可能性中做出*决定*！这个选择的结果比你最初预期的要微妙得多。

##### 选择颜色映射表

关于可视化中颜色选择的全面讨论超出了本书的范围，但关于此主题及其他主题的有趣阅读，请参阅 Nicholas Rougier、Michael Droettboom 和 Philip Bourne 的文章[“Ten Simple Rules for Better Figures”](https://oreil.ly/g4GLV)。Matplotlib 的在线文档也有关于颜色映射表选择的[有趣讨论](https://oreil.ly/Ll1ir)。

广义上讲，你应该了解三种不同类别的颜色映射表：

*顺序颜色映射表*

这些由一个连续的颜色序列组成（例如，`binary` 或 `viridis`）。

*发散颜色映射表*

这些通常包含两种不同的颜色，显示相对于均值的正负偏差（例如，`RdBu` 或 `PuOr`）。

*定性颜色映射表*

这些混合了没有特定顺序的颜色（例如，`rainbow` 或 `jet`）。

`jet` 颜色映射表在 Matplotlib 2.0 版本之前是默认值，是定性颜色映射表的一个例子。它作为默认值的地位相当不幸，因为定性映射表通常不适合表示定量数据。其中的问题之一是，定性映射表通常不会在亮度上显示任何均匀的渐变。

我们可以通过将 `jet` 颜色条转换为黑白来观察这一点（参见 图 30-3）。

```python
In [5]: from matplotlib.colors import LinearSegmentedColormap

        def grayscale_cmap(cmap):
            """Return a grayscale version of the given colormap"""
            cmap = plt.cm.get_cmap(cmap)
            colors = cmap(np.arange(cmap.N))

            # Convert RGBA to perceived grayscale luminance
            # cf. http://alienryderflex.com/hsp.html
            RGB_weight = [0.299, 0.587, 0.114]
            luminance = np.sqrt(np.dot(colors[:, :3] ** 2, RGB_weight))
            colors[:, :3] = luminance[:, np.newaxis]

            return LinearSegmentedColormap.from_list(
                cmap.name + "_gray", colors, cmap.N)

        def view_colormap(cmap):
            """Plot a colormap with its grayscale equivalent"""
            cmap = plt.cm.get_cmap(cmap)
            colors = cmap(np.arange(cmap.N))

            cmap = grayscale_cmap(cmap)
            grayscale = cmap(np.arange(cmap.N))

            fig, ax = plt.subplots(2, figsize=(6, 2),
                                   subplot_kw=dict(xticks=[], yticks=[]))
            ax[0].imshow([colors], extent=[0, 10, 0, 1])
            ax[1].imshow([grayscale], extent=[0, 10, 0, 1])
```

```python
In [6]: view_colormap('jet')
```

![pdsh2 3003](img/pdsh2_3003.png)

###### 图 30-3. `jet` 颜色映射表及其不均匀的亮度刻度

注意灰度图像中的亮条纹。即使在全彩模式下，这种不均匀的亮度也意味着眼睛会被吸引到颜色范围的某些部分，这可能会强调数据集中不重要的部分。最好使用像 `viridis`（从 Matplotlib 2.0 开始作为默认值）这样的颜色映射表，它专门设计为在整个范围内具有均匀的亮度变化；因此，它不仅符合我们的颜色感知，而且在灰度打印时也能很好地呈现（参见 图 30-4）。

```python
In [7]: view_colormap('viridis')
```

![pdsh2 3004](img/pdsh2_3004.png)

###### 图 30-4. viridis 颜色映射表及其均匀的亮度刻度



对于其他情况，例如显示相对于某个均值的正负偏差，双色色条（如`RdBu`（*红-蓝*））会很有帮助。然而，正如你在图 30-5 中所见，需要注意的是，转换为灰度后，正/负信息将会丢失！

```
In [8]: view_colormap('RdBu')
```

![pdsh2 3005](img/pdsh2_3005.png)

###### 图 30-5\. `RdBu`色图及其亮度

我们将在后续内容中看到使用其中一些色图的示例。

Matplotlib 中有大量可用的色图；要查看它们的列表，你可以使用 IPython 来探索 `plt.cm` 子模块。若想在 Python 中以更系统的方式处理颜色，可以参考 Seaborn 库中的工具和文档（参见第 36 章）。

##### 颜色限制与扩展

Matplotlib 允许对色条进行大量自定义。色条本身只是 `plt.Axes` 的一个实例，因此我们目前见过的所有坐标轴和刻度格式化技巧都适用。色条具有一些有趣的灵活性：例如，我们可以通过设置 `extend` 属性来缩小颜色范围，并在顶部和底部用三角形箭头指示超出范围的值。这可能会派上用场，例如，在显示受噪声影响的图像时（参见图 30-6）。

```
In [9]: # make noise in 1% of the image pixels
        speckles = (np.random.random(I.shape) < 0.01)
        I[speckles] = np.random.normal(0, 3, np.count_nonzero(speckles))

        plt.figure(figsize=(10, 3.5))

        plt.subplot(1, 2, 1)
        plt.imshow(I, cmap='RdBu')
        plt.colorbar()

        plt.subplot(1, 2, 2)
        plt.imshow(I, cmap='RdBu')
        plt.colorbar(extend='both')
        plt.clim(-1, 1)
```

![pdsh2 3006](img/pdsh2_3006.png)

###### 图 30-6\. 指定色图扩展^(1)

请注意，在左侧面板中，默认的颜色限制会响应噪声像素，噪声的范围完全淹没了我们感兴趣的模式。在右侧面板中，我们手动设置了颜色限制并添加了扩展，以指示高于或低于这些限制的值。结果是，我们的数据可视化效果要好得多。

##### 离散色条

色图默认是连续的，但有时你希望表示离散值。最简单的方法是使用 `plt.cm.get_cmap` 函数，并传递合适的色图名称以及所需的分箱数量（参见图 30-7）。

```
In [10]: plt.imshow(I, cmap=plt.cm.get_cmap('Blues', 6))
         plt.colorbar(extend='both')
         plt.clim(-1, 1);
```

![pdsh2 3007](img/pdsh2_3007.png)

###### 图 30-7\. 离散化的色图

色图的离散版本可以像任何其他色图一样使用。

#### 示例：手写数字

作为一个应用示例，让我们来看一下 Scikit-Learn 中包含的 digits 数据集中一些手写数字的有趣可视化；它包含近 2,000 个 8 × 8 的缩略图，显示了各种手写数字。

现在，让我们先下载 digits 数据集，并使用 `plt.imshow` 可视化几个示例图像（参见图 30-8）。

```
In [11]: # load images of the digits 0 through 5 and visualize several of them
         from sklearn.datasets import load_digits
         digits = load_digits(n_class=6)

         fig, ax = plt.subplots(8, 8, figsize=(6, 6))
         for i, axi in enumerate(ax.flat):
             axi.imshow(digits.images[i], cmap='binary')
             axi.set(xticks=[], yticks=[])
```

![pdsh2 3008](img/pdsh2_3008.png)

###### 图 30-8\. 手写数字数据样本

因为每个数字都是由其 64 个像素的色调定义的，所以我们可以将每个数字视为位于 64 维空间中的一个点：每个维度代表一个像素的亮度。可视化如此高维的数据可能很困难，但处理此任务的一种方法是使用*降维*技术，如流形学习，在保持感兴趣关系的同时降低数据的维度。降维是无监督机器学习的一个例子，我们将在第 37 章中更详细地讨论它。

暂且不讨论这些细节，让我们看看 digits 数据的二维流形学习投影（详见第 46 章）：

```
In [12]: # project the digits into 2 dimensions using Isomap
         from sklearn.manifold import Isomap
         iso = Isomap(n_components=2, n_neighbors=15)
         projection = iso.fit_transform(digits.data)
```

我们将使用离散色图来查看结果，设置 `ticks` 和 `clim` 以改善生成色条的美观性（参见图 30-9）。

```
In [13]: # plot the results
         plt.scatter(projection[:, 0], projection[:, 1], lw=0.1,
                     c=digits.target, cmap=plt.cm.get_cmap('plasma', 6))
         plt.colorbar(ticks=range(6), label='digit value')
         plt.clim(-0.5, 5.5)
```

![pdsh2 3009](img/pdsh2_3009.png)

###### 图 30-9\. 手写数字像素的流形嵌入

该投影还让我们对数据集内的关系有了一些洞察：例如，在此投影中，数字 2 和 3 的范围几乎重叠，表明一些手写的 2 和 3 难以区分，并且可能更容易被自动分类算法混淆。其他值，如 0 和 1，则分离得更远，可能更不容易混淆。

我们将在第五部分中回到流形学习和数字分类。

^(1) 此图的完整尺寸版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

### 第 31 章\. 多子图

有时，并排比较数据的不同视图会很有帮助。为此，Matplotlib 引入了*子图*的概念：可以在单个图形中共同存在的较小坐标轴组。这些子图可以是插图、绘图网格或其他更复杂的布局。在本章中，我们将探索在 Matplotlib 中创建子图的四种方法。我们将从导入将要使用的包开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-white')
        import numpy as np
```

#### plt.axes：手动创建子图

创建坐标轴最基本的方法是使用 `plt.axes` 函数。正如我们之前所见，默认情况下，这会创建一个填充整个图形的标准坐标轴对象。`plt.axes` 还接受一个可选参数，该参数是图形坐标系中的四个数字列表（`[`*`left`*`,` *`bottom`*`,` *`width`*`,` *`height`*`]`），范围从图形左下角的 0 到图形右上角的 1。

例如，我们可以通过将 *x* 和 *y* 位置设置为 0.65（即从图形宽度和高度的 65% 处开始），并将 *x* 和 *y* 范围设置为 0.2（即坐标轴的大小为图形宽度和高度的 20%），在另一个坐标轴的右上角创建一个插图坐标轴。图 31-1 显示了结果：

```
In [2]: ax1 = plt.axes()  # standard axes
        ax2 = plt.axes([0.65, 0.65, 0.2, 0.2])
```

![pdsh2 3101](img/pdsh2_3101.png)

###### 图 31-1\. 插图坐标轴示例



在面向对象接口中，此命令的等效形式是 `fig.add_axes`。让我们用它来创建两个垂直堆叠的坐标轴，如 图 31-2 所示。

```
In [3]: fig = plt.figure()
        ax1 = fig.add_axes([0.1, 0.5, 0.8, 0.4],
                           xticklabels=[], ylim=(-1.2, 1.2))
        ax2 = fig.add_axes([0.1, 0.1, 0.8, 0.4],
                           ylim=(-1.2, 1.2))

        x = np.linspace(0, 10)
        ax1.plot(np.sin(x))
        ax2.plot(np.cos(x));
```

我们现在有两个坐标轴（上方的没有刻度标签），它们恰好相接：上面板的底部（位于位置 0.5）与下面板的顶部（位于位置 0.1 + 0.4）对齐。

![pdsh2 3102](img/pdsh2_3102.png)

###### 图 31-2. 垂直堆叠的坐标轴示例

#### plt.subplot：简单的子图网格

对齐的列或行子图是一种非常常见的需求，因此 Matplotlib 提供了几个便捷例程来简化创建过程。其中最底层的是 `plt.subplot`，它在网格中创建一个子图。如你所见，此命令接受三个整数参数——行数、列数以及在此方案中要创建的绘图的索引，索引从左上角到右下角运行（参见 图 31-3）。

```
In [4]: for i in range(1, 7):
            plt.subplot(2, 3, i)
            plt.text(0.5, 0.5, str((2, 3, i)),
                     fontsize=18, ha='center')
```

![pdsh2 3103](img/pdsh2_3103.png)

###### 图 31-3. plt.subplot 示例

命令 `plt.subplots_adjust` 可用于调整这些绘图之间的间距。以下代码使用了等效的面向对象命令 `fig.add_subplot`；图 31-4 展示了结果：

```
In [5]: fig = plt.figure()
        fig.subplots_adjust(hspace=0.4, wspace=0.4)
        for i in range(1, 7):
            ax = fig.add_subplot(2, 3, i)
            ax.text(0.5, 0.5, str((2, 3, i)),
                   fontsize=18, ha='center')
```

这里我们使用了 `plt.subplots_adjust` 的 `hspace` 和 `wspace` 参数，它们以子图大小为单位（在此例中，间距为子图宽度和高度的 40%）指定了沿图形高度和宽度的间距。

![pdsh2 3104](img/pdsh2_3104.png)

###### 图 31-4. 调整了边距的 plt.subplot

#### plt.subplots：一次性创建整个网格

当创建大型子图网格时，刚才描述的方法很快会变得繁琐，特别是如果你想隐藏内部绘图的 x 轴和 y 轴标签。为此，`plt.subplots` 是更易用的工具（注意 `subplots` 末尾的 `s`）。此函数不是创建单个子图，而是在一行代码中创建完整的子图网格，并将它们作为 NumPy 数组返回。参数是行数和列数，以及可选的关键字 `sharex` 和 `sharey`，它们允许你指定不同坐标轴之间的关系。

让我们创建一个 2 × 3 的子图网格，其中同一行的所有坐标轴共享其 y 轴刻度，同一列的所有坐标轴共享其 x 轴刻度（参见 图 31-5）。

```
In [6]: fig, ax = plt.subplots(2, 3, sharex='col', sharey='row')
```

![pdsh2 3105](img/pdsh2_3105.png)

###### 图 31-5. plt.subplots 中共享的 x 轴和 y 轴

通过指定 `sharex` 和 `sharey`，我们自动移除了网格内部的标签，使绘图更整洁。生成的坐标轴实例网格在 NumPy 数组中返回，允许使用标准数组索引表示法方便地指定所需的坐标轴（参见 图 31-6）。

```
In [7]: # axes are in a two-dimensional array, indexed by [row, col]
        for i in range(2):
            for j in range(3):
                ax[i, j].text(0.5, 0.5, str((i, j)),
                              fontsize=18, ha='center')
        fig
```

与 `plt.subplot` 相比，`plt.subplots` 更符合 Python 传统的基于零的索引方式，而 `plt.subplot` 使用的是 MATLAB 风格的基于一的索引。

![pdsh2 3106](img/pdsh2_3106.png)

###### 图 31-6. 在子图网格中识别绘图

#### plt.GridSpec：更复杂的布局

要超越规则网格，创建跨越多行多列的子图，`plt.GridSpec` 是最佳工具。`plt.GridSpec` 本身不创建绘图；它是一个便捷接口，可被 `plt.subplot` 命令识别。例如，一个具有指定宽度和高度间距的两行三列网格的 `GridSpec` 如下所示：

```
In [8]: grid = plt.GridSpec(2, 3, wspace=0.4, hspace=0.3)
```

由此，我们可以使用熟悉的 Python 切片语法来指定子图的位置和范围（参见 图 31-7）。

```
In [9]: plt.subplot(grid[0, 0])
        plt.subplot(grid[0, 1:])
        plt.subplot(grid[1, :2])
        plt.subplot(grid[1, 2]);
```

![pdsh2 3107](img/pdsh2_3107.png)

###### 图 31-7. 使用 `plt.GridSpec` 创建不规则子图

这种灵活的网格对齐方式用途广泛。我最常在创建多轴直方图时使用它，如 图 31-8 所示。

```
In [10]: # Create some normally distributed data
         mean = [0, 0]
         cov = [[1, 1], [1, 2]]
         rng = np.random.default_rng(1701)
         x, y = rng.multivariate_normal(mean, cov, 3000).T

         # Set up the axes with GridSpec
         fig = plt.figure(figsize=(6, 6))
         grid = plt.GridSpec(4, 4, hspace=0.2, wspace=0.2)
         main_ax = fig.add_subplot(grid[:-1, 1:])
         y_hist = fig.add_subplot(grid[:-1, 0], xticklabels=[], sharey=main_ax)
         x_hist = fig.add_subplot(grid[-1, 1:], yticklabels=[], sharex=main_ax)

         # Scatter points on the main axes
         main_ax.plot(x, y, 'ok', markersize=3, alpha=0.2)

         # Histogram on the attached axes
         x_hist.hist(x, 40, histtype='stepfilled',
                     orientation='vertical', color='gray')
         x_hist.invert_yaxis()

         y_hist.hist(y, 40, histtype='stepfilled',
                     orientation='horizontal', color='gray')
         y_hist.invert_xaxis()
```

![pdsh2 3108](img/pdsh2_3108.png)

###### 图 31-8. 使用 `plt.GridSpec` 可视化多维分布

这种分布图及其边缘分布图非常常见，以至于 Seaborn 包中为其提供了专门的绘图 API；更多详情请参见 第 36 章。

### 第 32 章. 文本与注释

创建一个好的可视化作品需要引导读者，让图表讲述一个故事。在某些情况下，这个故事可以完全通过视觉方式讲述，无需添加文本；但在其他情况下，小的文本提示和标签是必要的。你可能会用到的最基本的注释类型是坐标轴标签和标题，但选项远不止于此。让我们看一些数据，以及我们如何可视化和注释它，以帮助传达有趣的信息。我们将从设置绘图环境并导入我们将使用的函数开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        import matplotlib as mpl
        plt.style.use('seaborn-whitegrid')
        import numpy as np
        import pandas as pd
```

#### 示例：节假日对美国出生人数的影响



让我们回到之前处理过的一些数据，在"示例：出生率数据"中，我们生成了全年平均出生人数的图表。我们将从那里使用的相同清理程序开始，并绘制结果（参见图 32-1）。

```
# shell command to download the data:
# !cd data && curl -O \
# https://raw.githubusercontent.com/jakevdp/data-CDCbirths/master/
# births.csv
```

```python
from datetime import datetime

births = pd.read_csv('data/births.csv')

quartiles = np.percentile(births['births'], [25, 50, 75])
mu, sig = quartiles[1], 0.74 * (quartiles[2] - quartiles[0])
births = births.query('(births > @mu - 5 * @sig) &
                       (births < @mu + 5 * @sig)')

births['day'] = births['day'].astype(int)

births.index = pd.to_datetime(10000 * births.year +
                              100 * births.month +
                              births.day, format='%Y%m%d')
births_by_date = births.pivot_table('births',
                                    [births.index.month, births.index.day])
births_by_date.index = [datetime(2012, month, day)
                        for (month, day) in births_by_date.index]
```

```python
fig, ax = plt.subplots(figsize=(12, 4))
births_by_date.plot(ax=ax);
```

![pdsh2 3201](img/pdsh2_3201.png)

###### 图 32-1. 按日期统计的平均每日出生人数^(1)

当我们像这样可视化数据时，通常需要标注图表的某些特征以引起读者的注意。这可以通过 `plt.text`/`ax.text` 函数手动完成，这些函数会将文本放置在特定的 *x*/*y* 值处（参见图 32-2）。

```python
fig, ax = plt.subplots(figsize=(12, 4))
births_by_date.plot(ax=ax)

# Add labels to the plot
style = dict(size=10, color='gray')

ax.text('2012-1-1', 3950, "New Year's Day", **style)
ax.text('2012-7-4', 4250, "Independence Day", ha='center', **style)
ax.text('2012-9-4', 4850, "Labor Day", ha='center', **style)
ax.text('2012-10-31', 4600, "Halloween", ha='right', **style)
ax.text('2012-11-25', 4450, "Thanksgiving", ha='center', **style)
ax.text('2012-12-25', 3850, "Christmas ", ha='right', **style)

# Label the axes
ax.set(title='USA births by day of year (1969-1988)',
       ylabel='average daily births')

# Format the x-axis with centered month labels
ax.xaxis.set_major_locator(mpl.dates.MonthLocator())
ax.xaxis.set_minor_locator(mpl.dates.MonthLocator(bymonthday=15))
ax.xaxis.set_major_formatter(plt.NullFormatter())
ax.xaxis.set_minor_formatter(mpl.dates.DateFormatter('%h'));
```

![pdsh2 3202](img/pdsh2_3202.png)

###### 图 32-2. 带标注的按日期统计的平均每日出生人数^(2)

`ax.text` 方法接受一个 *x* 位置、一个 *y* 位置、一个字符串，然后是可选的关键字，用于指定文本的颜色、大小、样式、对齐方式和其他属性。这里我们使用了 `ha='right'` 和 `ha='center'`，其中 `ha` 是 *horizontal alignment*（水平对齐）的缩写。有关可用选项的更多信息，请参阅 `plt.text` 和 `mpl.text.Text` 的文档字符串。

#### 变换与文本位置

在前面的示例中，我们将文本标注锚定到数据位置。有时，最好将文本锚定到坐标轴或图形上的固定位置，与数据无关。在 Matplotlib 中，这是通过修改 *变换* 来完成的。

Matplotlib 使用几种不同的坐标系：一个位于 (*x*, *y*) = (1, 1) 的数据点对应于坐标轴或图形上的某个位置，而该位置又对应于屏幕上的特定像素。从数学上讲，在这些坐标系之间进行转换相对简单，Matplotlib 内部有一套完善的工具来执行这些转换（这些工具可以在 `matplotlib.transforms` 子模块中探索）。

普通用户很少需要担心变换的细节，但在考虑在图形上放置文本时，了解这些知识会很有帮助。在这种情况下，有三个预定义的变换可能很有用：

`ax.transData`

与数据坐标相关的变换

`ax.transAxes`

与坐标轴相关的变换（以坐标轴尺寸为单位）

`fig.transFigure`

与图形相关的变换（以图形尺寸为单位）

让我们看一个使用这些变换在不同位置绘制文本的示例（参见图 32-3）。

```python
fig, ax = plt.subplots(facecolor='lightgray')
ax.axis([0, 10, 0, 10])

# transform=ax.transData is the default, but we'll specify it anyway
ax.text(1, 5, ". Data: (1, 5)", transform=ax.transData)
ax.text(0.5, 0.1, ". Axes: (0.5, 0.1)", transform=ax.transAxes)
ax.text(0.2, 0.2, ". Figure: (0.2, 0.2)", transform=fig.transFigure);
```

![pdsh2 3203](img/pdsh2_3203.png)

###### 图 32-3. 比较 Matplotlib 的坐标系

Matplotlib 的默认文本对齐方式使得每个字符串开头的“.”大约标记指定的坐标位置。

`transData` 坐标给出与 x 轴和 y 轴标签相关的常用数据坐标。`transAxes` 坐标给出从坐标轴（白色框）左下角开始的位置，作为坐标轴总尺寸的分数。`transFigure` 坐标类似，但指定从图形（灰色框）左下角开始的位置，作为图形总尺寸的分数。

现在请注意，如果我们更改坐标轴限制，只有 `transData` 坐标会受到影响，而其他坐标保持不变（参见图 32-4）。

```python
ax.set_xlim(0, 2)
ax.set_ylim(-6, 6)
fig
```

![pdsh2 3204](img/pdsh2_3204.png)

###### 图 32-4. 比较 Matplotlib 的坐标系

通过交互式更改坐标轴限制可以更清楚地看到这种行为：如果你在笔记本中执行此代码，可以通过将 `%matplotlib inline` 更改为 `%matplotlib notebook` 并使用每个绘图的菜单与绘图进行交互来实现。

#### 箭头与标注

除了刻度线和文本，另一个有用的标注标记是简单的箭头。

虽然有一个 `plt.arrow` 函数可用，但我不建议使用它：它创建的箭头是 SVG 对象，会受到绘图纵横比变化的影响，使其难以正确设置。相反，我建议使用 `plt.annotate` 函数，它创建一些文本和一个箭头，并允许非常灵活地指定箭头。

以下是 `annotate` 及其几个选项的演示（参见图 32-5）。

```python
fig, ax = plt.subplots()

x = np.linspace(0, 20, 1000)
ax.plot(x, np.cos(x))
ax.axis('equal')

ax.annotate('local maximum', xy=(6.28, 1), xytext=(10, 4),
            arrowprops=dict(facecolor='black', shrink=0.05))

ax.annotate('local minimum', xy=(5 * np.pi, -1), xytext=(2, -6),
            arrowprops=dict(arrowstyle="->",
                            connectionstyle="angle3,angleA=0,angleB=-90"));
```

![pdsh2 3205](img/pdsh2_3205.png)

###### 图 32-5. 标注示例



箭头样式通过 `arrowprops` 字典进行控制，该字典提供了众多选项。这些选项在 Matplotlib 的在线文档中有详细说明，因此与其在此重复，不如直接展示一些示例。让我们使用之前的出生率图表（参见图 32-6）来演示几种可能的选项。

```python
In [9]: fig, ax = plt.subplots(figsize=(12, 4))
        births_by_date.plot(ax=ax)

        # Add labels to the plot
        ax.annotate("New Year's Day", xy=('2012-1-1', 4100),  xycoords='data',
                    xytext=(50, -30), textcoords='offset points',
                    arrowprops=dict(arrowstyle="->",
                                    connectionstyle="arc3,rad=-0.2"))

        ax.annotate("Independence Day", xy=('2012-7-4', 4250),  xycoords='data',
                    bbox=dict(boxstyle="round", fc="none", ec="gray"),
                    xytext=(10, -40), textcoords='offset points', ha='center',
                    arrowprops=dict(arrowstyle="->"))

        ax.annotate('Labor Day Weekend', xy=('2012-9-4', 4850), xycoords='data',
                    ha='center', xytext=(0, -20), textcoords='offset points')
        ax.annotate('', xy=('2012-9-1', 4850), xytext=('2012-9-7', 4850),
                    xycoords='data', textcoords='data',
                    arrowprops={'arrowstyle': '|-|,widthA=0.2,widthB=0.2', })

        ax.annotate('Halloween', xy=('2012-10-31', 4600),  xycoords='data',
                    xytext=(-80, -40), textcoords='offset points',
                    arrowprops=dict(arrowstyle="fancy",
                                    fc="0.6", ec="none",
                                    connectionstyle="angle3,angleA=0,angleB=-90"))

        ax.annotate('Thanksgiving', xy=('2012-11-25', 4500),  xycoords='data',
                    xytext=(-120, -60), textcoords='offset points',
                    bbox=dict(boxstyle="round4,pad=.5", fc="0.9"),
                    arrowprops=dict(
                        arrowstyle="->",
                        connectionstyle="angle,angleA=0,angleB=80,rad=20"))

        ax.annotate('Christmas', xy=('2012-12-25', 3850),  xycoords='data',
                     xytext=(-30, 0), textcoords='offset points',
                     size=13, ha='right', va="center",
                     bbox=dict(boxstyle="round", alpha=0.1),
                     arrowprops=dict(arrowstyle="wedge,tail_width=0.5", alpha=0.1));

        # Label the axes
        ax.set(title='USA births by day of year (1969-1988)',
               ylabel='average daily births')

        # Format the x-axis with centered month labels
        ax.xaxis.set_major_locator(mpl.dates.MonthLocator())
        ax.xaxis.set_minor_locator(mpl.dates.MonthLocator(bymonthday=15))
        ax.xaxis.set_major_formatter(plt.NullFormatter())
        ax.xaxis.set_minor_formatter(mpl.dates.DateFormatter('%h'));

        ax.set_ylim(3600, 5400);
```

丰富的选项使得 `annotate` 功能强大且灵活：你可以创建几乎任何你想要的箭头样式。不幸的是，这也意味着这类功能通常需要手动调整，而在制作出版级图形时，这个过程可能非常耗时！最后，我要指出，前面混合使用的样式绝非展示数据的最佳实践，而只是作为一些可用选项的演示。

更多关于可用箭头和注释样式的讨论和示例，可以在 Matplotlib 的[注释教程](https://oreil.ly/abuPw)中找到。

![pdsh2 3206](img/pdsh2_3206.png)

###### 图 32-6\. 按日期标注的平均出生率^(3)

^(1) 此图的完整版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

^(2) 此图的完整版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

^(3) 此图的完整版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

### 第 33 章\. 自定义刻度

Matplotlib 的默认刻度定位器和格式化器旨在满足许多常见情况下的基本需求，但绝非适用于每种图表的最优方案。本章将提供几个示例，展示如何为你感兴趣的特定图表类型调整刻度位置和格式。

然而，在进入示例之前，让我们再深入探讨一下 Matplotlib 图表的对象层次结构。Matplotlib 的目标是让一个 Python 对象代表图表上出现的所有内容：例如，回想一下 `Figure` 是包含所有绘图元素的边界框。每个 Matplotlib 对象也可以作为子对象的容器：例如，每个 `Figure` 可以包含一个或多个 `Axes` 对象，而每个 `Axes` 对象又包含代表绘图内容的其他对象。

刻度也不例外。每个坐标轴都有 `xaxis` 和 `yaxis` 属性，这些属性又包含构成坐标轴的线条、刻度和标签的所有属性。

#### 主刻度和次刻度

在每个坐标轴内，都有*主*刻度和*次*刻度的概念。顾名思义，主刻度通常更大或更明显，而次刻度通常较小。默认情况下，Matplotlib 很少使用次刻度，但你可以在对数图表中看到它们（参见图 33-1）。

```python
In [1]: import matplotlib.pyplot as plt
        plt.style.use('classic')
        import numpy as np

        %matplotlib inline
```

```python
In [2]: ax = plt.axes(xscale='log', yscale='log')
        ax.set(xlim=(1, 1E3), ylim=(1, 1E3))
        ax.grid(True);
```

![pdsh2 3301](img/pdsh2_3301.png)

###### 图 33-1\. 对数刻度和标签示例

在此图表中，每个主刻度显示一个大刻度线、标签和网格线，而每个次刻度显示一个较小的刻度线，没有标签或网格线。

这些刻度属性——即位置和标签——可以通过设置每个轴的 `formatter` 和 `locator` 对象来自定义。让我们检查一下刚才所示图表的 x 轴的这些对象：

```python
In [3]: print(ax.xaxis.get_major_locator())
        print(ax.xaxis.get_minor_locator())
Out[3]: <matplotlib.ticker.LogLocator object at 0x1129b9370>
        <matplotlib.ticker.LogLocator object at 0x1129aaf70>
```

```python
In [4]: print(ax.xaxis.get_major_formatter())
        print(ax.xaxis.get_minor_formatter())
Out[4]: <matplotlib.ticker.LogFormatterSciNotation object at 0x1129aaa00>
        <matplotlib.ticker.LogFormatterSciNotation object at 0x1129aac10>
```

我们看到，主刻度和次刻度标签的位置都由 `LogLocator` 指定（这对于对数图表是合理的）。然而，次刻度的标签由 `NullFormatter` 格式化：这意味着不会显示任何标签。

我们现在将看几个为各种图表设置这些定位器和格式化器的示例。

#### 隐藏刻度或标签

也许最常见的刻度/标签格式化操作是隐藏刻度或标签。这可以使用 `plt.NullLocator` 和 `plt.NullFormatter` 来完成，如下所示（参见图 33-2）。

```python
In [5]: ax = plt.axes()
        rng = np.random.default_rng(1701)
        ax.plot(rng.random(50))
        ax.grid()

        ax.yaxis.set_major_locator(plt.NullLocator())
        ax.xaxis.set_major_formatter(plt.NullFormatter())
```

![pdsh2 3302](img/pdsh2_3302.png)

###### 图 33-2\. 隐藏了刻度标签（x 轴）和刻度线（y 轴）的图表



我们移除了 x 轴的标签（但保留了刻度线/网格线），并移除了 y 轴的刻度线（因此也移除了标签和网格线）。在许多情况下，完全没有刻度线会很有用——例如，当你想展示一组图像网格时。例如，考虑图 33-3，其中包含不同人脸的图像，这是监督机器学习问题中常用的一个例子（例如，参见第 43 章）：

```
In [6]: fig, ax = plt.subplots(5, 5, figsize=(5, 5))
        fig.subplots_adjust(hspace=0, wspace=0)

        # Get some face data from Scikit-Learn
        from sklearn.datasets import fetch_olivetti_faces
        faces = fetch_olivetti_faces().images

        for i in range(5):
            for j in range(5):
                ax[i, j].xaxis.set_major_locator(plt.NullLocator())
                ax[i, j].yaxis.set_major_locator(plt.NullLocator())
                ax[i, j].imshow(faces[10 * i + j], cmap='binary_r')
```

![pdsh2 3303](img/pdsh2_3303.png)

###### 图 33-3. 在图像绘图中隐藏刻度线

每张图像都在其自己的坐标轴中显示，我们将刻度定位器设置为空，因为刻度值（在这种情况下是像素编号）对于这个特定的可视化来说不传达相关信息。

#### 减少或增加刻度线数量

默认设置的一个常见问题是，较小的子图最终可能会出现拥挤的标签。我们可以在此处显示的绘图网格中看到这一点（参见图 33-4）。

```
In [7]: fig, ax = plt.subplots(4, 4, sharex=True, sharey=True)
```

![pdsh2 3304](img/pdsh2_3304.png)

###### 图 33-4. 具有拥挤刻度线的默认绘图

特别是对于 x 轴刻度，数字几乎重叠，使其相当难以辨认。调整此问题的一种方法是使用`plt.MaxNLocator`，它允许我们指定将显示的最大刻度线数量。给定这个最大数量，Matplotlib 将使用内部逻辑来选择特定的刻度位置（参见图 33-5）。

```
In [8]: # For every axis, set the x and y major locator
        for axi in ax.flat:
            axi.xaxis.set_major_locator(plt.MaxNLocator(3))
            axi.yaxis.set_major_locator(plt.MaxNLocator(3))
        fig
```

![pdsh2 3305](img/pdsh2_3305.png)

###### 图 33-5. 自定义刻度线数量

这使得情况更加清晰。如果你想要对等间距刻度的位置进行更多控制，你也可以使用`plt.MultipleLocator`，我们将在下一节中讨论。

#### 花式刻度格式

Matplotlib 的默认刻度格式可能不尽如人意：它作为广泛的默认设置效果很好，但有时你希望做一些不同的事情。考虑这个正弦和余弦曲线的绘图（参见图 33-6）。

```
In [9]: # Plot a sine and cosine curve
        fig, ax = plt.subplots()
        x = np.linspace(0, 3 * np.pi, 1000)
        ax.plot(x, np.sin(x), lw=3, label='Sine')
        ax.plot(x, np.cos(x), lw=3, label='Cosine')

        # Set up grid, legend, and limits
        ax.grid(True)
        ax.legend(frameon=False)
        ax.axis('equal')
        ax.set_xlim(0, 3 * np.pi);
```

![pdsh2 3306](img/pdsh2_3306.png)

###### 图 33-6. 具有整数刻度的默认绘图

###### 注意

全彩图形可在[GitHub 上的补充材料](https://oreil.ly/PDSH_GitHub)中找到。

这里我们可能想做几个改变。首先，对于这些数据，将刻度线和网格线以*π*的倍数间隔会更自然。我们可以通过设置`MultipleLocator`来实现这一点，它将刻度定位在我们提供的数字的倍数处。为了更好地处理，我们将添加*π*/2 和*π*/4 倍数的主刻度和次刻度（参见图 33-7）。

```
In [10]: ax.xaxis.set_major_locator(plt.MultipleLocator(np.pi / 2))
         ax.xaxis.set_minor_locator(plt.MultipleLocator(np.pi / 4))
         fig
```

![pdsh2 3307](img/pdsh2_3307.png)

###### 图 33-7. 以π/2 和π/4 为倍数的刻度线

但现在这些刻度标签看起来有点傻：我们可以看到它们是*π*的倍数，但十进制表示并不能立即传达这一点。为了解决这个问题，我们可以更改刻度格式化器。对于我们要做的事情，没有内置的格式化器，因此我们将使用`plt.FuncFormatter`，它接受一个用户定义的函数，对刻度输出进行细粒度控制（参见图 33-8）。

```
In [11]: def format_func(value, tick_number):
             # find number of multiples of pi/2
             N = int(np.round(2 * value / np.pi))
             if N == 0:
                 return "0"
             elif N == 1:
                 return r"$\pi/2$"
             elif N == 2:
                 return r"$\pi$"
             elif N % 2 > 0:
                 return rf"${N}\pi/2$"
             else:
                 return rf"${N // 2}\pi$"

         ax.xaxis.set_major_formatter(plt.FuncFormatter(format_func))
         fig
```

这好多了！请注意，我们利用了 Matplotlib 的 LaTeX 支持，通过将字符串括在美元符号中来指定。这对于显示数学符号和公式非常方便：在这种情况下，`"$\pi$"`被渲染为希腊字符*π*。

![pdsh2 3308](img/pdsh2_3308.png)

###### 图 33-8. 具有自定义标签的刻度线

#### 格式化器和定位器总结

我们已经看到了一些可用的格式化器和定位器；我将通过列出所有内置的定位器选项（表 33-1）和格式化器选项（表 33-2）来结束本章。有关这些的更多信息，请参阅文档字符串或 Matplotlib 文档。以下每一项都可在`plt`命名空间中使用。

表 33-1. Matplotlib 定位器选项

| 定位器类 | 描述 |
| --- | --- |
| `NullLocator` | 无刻度线 |
| `FixedLocator` | 刻度位置固定 |
| `IndexLocator` | 索引绘图的定位器（例如，`x = range(len(y))`） |
| `LinearLocator` | 从最小值到最大值均匀间隔的刻度线 |
| `LogLocator` | 从最小值到最大值对数间隔的刻度线 |
| `MultipleLocator` | 刻度线和范围是基数的倍数 |
| `MaxNLocator` | 在合适的位置找到最多指定数量的刻度线 |
| `AutoLocator` | （默认）具有简单默认值的`MaxNLocator` |
| `AutoMinorLocator` | 次刻度线的定位器 |

表 33-2. Matplotlib 格式化器选项

| 格式化器类 | 描述 |
| --- | --- |
| `NullFormatter` | 刻度线上无标签 |
| `IndexFormatter` | 从标签列表设置字符串 |
| `FixedFormatter` | 手动为标签设置字符串 |
| `FuncFormatter` | 用户定义的函数设置标签 |
| `FormatStrFormatter` | 对每个值使用格式字符串 |
| `ScalarFormatter` | 标量值的默认格式化器 |
| `LogFormatter` | 对数轴的默认格式化器 |

我们将在本书的剩余部分看到更多这些例子。

### 第 34 章. 自定义 Matplotlib：配置和样式表

虽然前面章节涵盖的许多主题涉及逐一调整绘图元素的样式，但 Matplotlib 也提供了一次性调整图表整体样式的机制。在本章中，我们将介绍一些 Matplotlib 的运行时配置（*rc*）选项，并查看*样式表*功能，其中包含一些不错的默认配置集。

#### 手动绘图自定义



在本书的这一部分中，你已经了解了如何通过调整单个绘图设置，最终得到比默认设置看起来更美观一些的图表。同样，也可以为每个单独的图表进行这些自定义设置。例如，这里有一个相当单调的默认直方图，如图 34-1 所示。

```
In [1]: import matplotlib.pyplot as plt
        plt.style.use('classic')
        import numpy as np

        %matplotlib inline
```

```
In [2]: x = np.random.randn(1000)
        plt.hist(x);
```

![pdsh2 3401](img/pdsh2_3401.png)

###### 图 34-1. Matplotlib 默认样式下的直方图

我们可以手动调整它，使其成为一个视觉上更令人愉悦的图表，如图 34-2 所示。

```
In [3]: # 使用灰色背景
        fig = plt.figure(facecolor='white')
        ax = plt.axes(facecolor='#E6E6E6')
        ax.set_axisbelow(True)

        # 绘制实心白色网格线
        plt.grid(color='w', linestyle='solid')

        # 隐藏坐标轴边框
        for spine in ax.spines.values():
            spine.set_visible(False)

        # 隐藏顶部和右侧的刻度线
        ax.xaxis.tick_bottom()
        ax.yaxis.tick_left()

        # 使刻度线和标签颜色变浅
        ax.tick_params(colors='gray', direction='out')
        for tick in ax.get_xticklabels():
            tick.set_color('gray')
        for tick in ax.get_yticklabels():
            tick.set_color('gray')

        # 控制直方图的填充色和边框色
        ax.hist(x, edgecolor='#E6E6E6', color='#EE6666');
```

![pdsh2 3402](img/pdsh2_3402.png)

###### 图 34-2. 手动自定义后的直方图

这看起来好多了，你可能认出这种风格是受到了 R 语言 `ggplot` 可视化包的启发。但这需要花费大量精力！我们肯定不想每次创建图表时都进行所有这些调整。幸运的是，有一种方法可以一次性调整这些默认设置，使其适用于所有图表。

#### 更改默认设置：rcParams

每次 Matplotlib 加载时，它都会定义一个运行时配置，其中包含你创建的每个图表元素的默认样式。这个配置可以随时使用 `plt.rc` 便捷例程进行调整。让我们看看如何修改 rc 参数，使我们的默认图表看起来与我们之前所做的类似。

我们可以使用 `plt.rc` 函数来更改其中一些设置：

```
In [4]: from matplotlib import cycler
        colors = cycler('color',
                        ['#EE6666', '#3388BB', '#9988DD',
                         '#EECC55', '#88BB44', '#FFBBBB'])
        plt.rc('figure', facecolor='white')
        plt.rc('axes', facecolor='#E6E6E6', edgecolor='none',
               axisbelow=True, grid=True, prop_cycle=colors)
        plt.rc('grid', color='w', linestyle='solid')
        plt.rc('xtick', direction='out', color='gray')
        plt.rc('ytick', direction='out', color='gray')
        plt.rc('patch', edgecolor='#E6E6E6')
        plt.rc('lines', linewidth=2)
```

定义了这些设置后，我们现在可以创建一个图表并看到我们的设置生效（参见图 34-3）。

```
In [5]: plt.hist(x);
```

![pdsh2 3403](img/pdsh2_3403.png)

###### 图 34-3. 使用 rc 设置自定义的直方图

让我们看看使用这些 rc 参数的简单折线图是什么样子的（参见图 34-4）。

```
In [6]: for i in range(4):
            plt.plot(np.random.rand(10))
```

![pdsh2 3404](img/pdsh2_3404.png)

###### 图 34-4. 使用自定义样式的折线图

对于在屏幕上查看而非打印的图表，我发现这比默认样式在审美上更令人愉悦。如果你不同意我的审美观，好消息是你可以调整 rc 参数以适应你自己的品味！或者，这些设置可以保存在一个 *.matplotlibrc* 文件中，你可以在 [Matplotlib 文档](https://oreil.ly/UwM2u)中阅读相关内容。

#### 样式表

调整整体图表样式的更新机制是通过 Matplotlib 的 `style` 模块，它包含许多默认样式表，以及创建和打包你自己的样式的能力。这些样式表的格式与前面提到的 *.matplotlibrc* 文件类似，但必须使用 *.mplstyle* 扩展名命名。

即使你没有创建自己的样式，你也可能在内置样式表中找到你想要的。`plt.style.available` 包含可用样式的列表——这里为了简洁，我只列出前五个：

```
In [7]: plt.style.available[:5]
Out[7]: ['Solarize_Light2', '_classic_test_patch', 'bmh', 'classic',
        >'dark_background']
```

切换到样式表的标准方法是调用 `style.use`：

```
 plt.style.use('stylename')
```

但请记住，这将更改 Python 会话剩余部分的样式！或者，你可以使用样式上下文管理器，它会临时设置样式：

```
 with plt.style.context('stylename'):
    make_a_plot()
```

为了演示这些样式，让我们创建一个函数来生成两种基本类型的图表：

```
In [8]: def hist_and_lines():
            np.random.seed(0)
            fig, ax = plt.subplots(1, 2, figsize=(11, 4))
            ax[0].hist(np.random.randn(1000))
            for i in range(3):
                ax[1].plot(np.random.rand(10))
            ax[1].legend(['a', 'b', 'c'], loc='lower left')
```

我们将使用这个函数来探索使用各种内置样式时这些图表的外观。

###### 注意

全彩图表可在 [GitHub 上的补充材料](https://oreil.ly/PDSH_GitHub)中找到。

##### 默认样式

Matplotlib 的 `default` 样式在 2.0 版本中进行了更新；让我们先看看这个（参见图 34-5）。

```
In [9]: with plt.style.context('default'):
            hist_and_lines()
```

![pdsh2 3405](img/pdsh2_3405.png)

###### 图 34-5. Matplotlib 的 `default` 样式

##### FiveThiryEight 样式

`fivethirtyeight` 样式模仿了流行的 [FiveThirtyEight 网站](https://fivethirtyeight.com)上的图形。如图 34-6 所示，其特点是粗体颜色、粗线条和透明坐标轴：

```
In [10]: with plt.style.context('fivethirtyeight'):
             hist_and_lines()
```

![pdsh2 3406](img/pdsh2_3406.png)

###### 图 34-6. `fivethirtyeight` 样式

##### ggplot 样式

R 语言中的 `ggplot` 包是数据科学家中流行的可视化工具。Matplotlib 的 `ggplot` 样式模仿了该包的默认样式（参见图 34-7）。

```
In [11]: with plt.style.context('ggplot'):
             hist_and_lines()
```

![pdsh2 3407](img/pdsh2_3407.png)

###### 图 34-7. `ggplot` 样式

##### Bayesian Methods for Hackers 样式

有一本很棒的在线短书，名为 [*Probabilistic Programming and Bayesian Methods for Hackers*](https://oreil.ly/9JIb7)，作者是 Cameron Davidson-Pilon，书中使用了 Matplotlib 创建的图表，并使用了一套很好的 rc 参数，在整本书中创建了一致且视觉上吸引人的样式。这种样式在 `bmh` 样式表中得以重现（参见图 34-8）。

```
In [12]: with plt.style.context('bmh'):
             hist_and_lines()
```

![pdsh2 3408](img/pdsh2_3408.png)

###### 图 34-8. `bmh` 样式

##### 深色背景样式



在演示文稿中使用的图表，通常使用深色背景比浅色背景更实用。`dark_background` 样式提供了这种效果（参见图 34-9）。

```
In [13]: with plt.style.context('dark_background'):
             hist_and_lines()
```

![pdsh2 3409](img/pdsh2_3409.png)

###### 图 34-9\. `dark_background` 样式

##### 灰度样式

你可能会发现自己正在为不接受彩色图表的印刷出版物准备图表。为此，`grayscale` 样式（参见图 34-10）会很有用。

```
In [14]: with plt.style.context('grayscale'):
             hist_and_lines()
```

![pdsh2 3410](img/pdsh2_3410.png)

###### 图 34-10\. `grayscale` 样式

##### Seaborn 样式

Matplotlib 还有几种受 Seaborn 库启发的样式表（在第 36 章中有更详细的讨论）。我发现这些设置非常好，并倾向于在自己的数据探索中将它们用作默认设置（参见图 34-11）。

```
In [15]: with plt.style.context('seaborn-whitegrid'):
             hist_and_lines()
```

![pdsh2 3411](img/pdsh2_3411.png)

###### 图 34-11\. `seaborn` 绘图样式

花些时间探索内置选项，找到一个你喜欢的！在本书中，我通常会在创建图表时使用一种或多种这些样式约定。

### 第 35 章\. Matplotlib 中的三维绘图

Matplotlib 最初设计时只考虑了二维绘图。在 1.0 版本发布前后，一些三维绘图工具被构建在 Matplotlib 的二维显示之上，其结果是一套方便（尽管有些有限）的三维数据可视化工具集。通过导入包含在主 Matplotlib 安装中的 `mplot3d` 工具包，可以启用三维绘图：

```
In [1]: from mpl_toolkits import mplot3d
```

导入此子模块后，可以通过向任何常规坐标轴创建例程传递关键字 `projection='3d'` 来创建三维坐标轴，如下所示（参见图 35-1）。

```
In [2]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
```

```
In [3]: fig = plt.figure()
        ax = plt.axes(projection='3d')
```

启用此三维坐标轴后，我们现在可以绘制各种三维图表类型。三维绘图是那些从在笔记本中交互式而非静态地查看图表中受益匪浅的功能之一；请记住，要使用交互式图表，你可以在运行此代码时使用 `%matplotlib notebook` 而不是 `%matplotlib inline`。

![pdsh2 3501](img/pdsh2_3501.png)

###### 图 35-1\. 一个空的三维坐标轴

#### 三维点和线

最基本的三维图表是由 (x, y, z) 三元组集合创建的线或散点图集合。与前面讨论的更常见的二维图表类似，可以使用 `ax.plot3D` 和 `ax.scatter3D` 函数创建它们。这些函数的调用签名与其二维对应函数几乎相同，因此你可以参考第 26 章和第 27 章以获取有关控制输出的更多信息。这里我们将绘制一个三角螺旋线，以及在线附近随机绘制的一些点（参见图 35-2）。

```
In [4]: ax = plt.axes(projection='3d')

        # Data for a three-dimensional line
        zline = np.linspace(0, 15, 1000)
        xline = np.sin(zline)
        yline = np.cos(zline)
        ax.plot3D(xline, yline, zline, 'gray')

        # Data for three-dimensional scattered points
        zdata = 15 * np.random.random(100)
        xdata = np.sin(zdata) + 0.1 * np.random.randn(100)
        ydata = np.cos(zdata) + 0.1 * np.random.randn(100)
        ax.scatter3D(xdata, ydata, zdata, c=zdata, cmap='Greens');
```

![pdsh2 3502](img/pdsh2_3502.png)

###### 图 35-2\. 三维空间中的点和线

请注意，散点的透明度经过调整，以在页面上营造深度感。虽然三维效果有时在静态图像中难以看清，但交互式视图可以让你对点的布局产生一些很好的直观理解。

#### 三维等高线图

类似于我们在第 28 章中探索的等高线图，`mplot3d` 包含使用相同输入创建三维地形图的工具。与 `ax.contour` 类似，`ax.contour3D` 要求所有输入数据都采用二维规则网格的形式，其中 *z* 数据在每个点处求值。这里我们将展示一个三维正弦函数的三维等高线图（参见图 35-3）。

```
In [5]: def f(x, y):
            return np.sin(np.sqrt(x ** 2 + y ** 2))

        x = np.linspace(-6, 6, 30)
        y = np.linspace(-6, 6, 30)

        X, Y = np.meshgrid(x, y)
        Z = f(X, Y)
```

```
In [6]: fig = plt.figure()
        ax = plt.axes(projection='3d')
        ax.contour3D(X, Y, Z, 40, cmap='binary')
        ax.set_xlabel('x')
        ax.set_ylabel('y')
        ax.set_zlabel('z');
```

![pdsh2 3503](img/pdsh2_3503.png)

###### 图 35-3\. 三维等高线图

有时默认的视角不是最优的，在这种情况下，我们可以使用 `view_init` 方法来设置仰角和方位角。在下面的示例中，如图 35-4 所示，我们将使用 60 度的仰角（即，高于 x-y 平面 60 度）和 35 度的方位角（即，绕 z 轴逆时针旋转 35 度）：

```
In [7]: ax.view_init(60, 35)
        fig
```

同样，请注意，当使用 Matplotlib 的交互式后端之一时，可以通过单击和拖动来交互式地完成这种类型的旋转。

![pdsh2 3504](img/pdsh2_3504.png)

###### 图 35-4\. 调整三维图表的视角

#### 线框图和曲面图

另外两种适用于网格数据的三维图表类型是线框图和曲面图。它们接受一个值网格并将其投影到指定的三维曲面上，可以使生成的三维形式非常容易可视化。这是一个使用线框图的示例（参见图 35-5）。

```
In [8]: fig = plt.figure()
        ax = plt.axes(projection='3d')
        ax.plot_wireframe(X, Y, Z)
        ax.set_title('wireframe');
```

![pdsh2 3505](img/pdsh2_3505.png)

###### 图 35-5\. 线框图

曲面图类似于线框图，但线框的每个面都是一个填充多边形。为填充多边形添加颜色映射可以帮助感知正在可视化的曲面的拓扑结构，如你在图 35-6 中所见。

```
In [9]: ax = plt.axes(projection='3d')
        ax.plot_surface(X, Y, Z, rstride=1, cstride=1,
                        cmap='viridis', edgecolor='none')
        ax.set_title('surface');
```

![pdsh2 3506](img/pdsh2_3506.png)

###### 图 35-6\. 三维曲面图



尽管曲面图的数值网格需要是二维的，但它不必是直线型的。这里有一个创建部分极坐标网格的示例，当与`surface3D`绘图结合使用时，可以让我们窥见所可视化函数的一个切片（参见图 35-7）。

```
In [10]: r = np.linspace(0, 6, 20)
         theta = np.linspace(-0.9 * np.pi, 0.8 * np.pi, 40)
         r, theta = np.meshgrid(r, theta)

         X = r * np.sin(theta)
         Y = r * np.cos(theta)
         Z = f(X, Y)

         ax = plt.axes(projection='3d')
         ax.plot_surface(X, Y, Z, rstride=1, cstride=1,
                         cmap='viridis', edgecolor='none');
```

![pdsh2 3507](img/pdsh2_3507.png)

###### 图 35-7\. 极坐标曲面图

#### 曲面三角剖分

对于某些应用，前述程序所需的均匀采样网格限制太大。在这些情况下，基于三角剖分的绘图会派上用场。如果我们不是从笛卡尔或极坐标网格中均匀采样，而是有一组随机采样点呢？

```
In [11]: theta = 2 * np.pi * np.random.random(1000)
         r = 6 * np.random.random(1000)
         x = np.ravel(r * np.sin(theta))
         y = np.ravel(r * np.cos(theta))
         z = f(x, y)
```

我们可以创建这些点的散点图，以了解我们正在采样的曲面，如图 35-8 所示。

```
In [12]: ax = plt.axes(projection='3d')
         ax.scatter(x, y, z, c=z, cmap='viridis', linewidth=0.5);
```

![pdsh2 3508](img/pdsh2_3508.png)

###### 图 35-8\. 三维采样曲面

这个点云效果不尽如人意。在这种情况下，能帮助我们的函数是`ax.plot_trisurf`，它通过首先找到相邻点之间形成的一组三角形来创建曲面（请记住，这里的`x`、`y`和`z`是一维数组）；图 35-9 展示了结果：

```
In [13]: ax = plt.axes(projection='3d')
         ax.plot_trisurf(x, y, z,
                         cmap='viridis', edgecolor='none');
```

结果当然不如使用网格绘制时那么整洁，但这种三角剖分的灵活性允许创建一些非常有趣的三维图。例如，实际上可以使用它来绘制三维莫比乌斯带，我们接下来就会看到。

![pdsh2 3509](img/pdsh2_3509.png)

###### 图 35-9\. 三角剖分曲面图

#### 示例：可视化莫比乌斯带

莫比乌斯带类似于一张纸条，将其粘成一个环并扭转半圈，从而形成一个只有一个面的物体！这里我们将使用 Matplotlib 的三维工具来可视化这样一个物体。创建莫比乌斯带的关键在于思考其参数化：它是一个二维条带，因此我们需要两个内在维度。我们称它们为*θ*（在环上从 0 到 2*π*变化）和*w*（在条带宽度上从-1 到 1 变化）：

```
In [14]: theta = np.linspace(0, 2 * np.pi, 30)
         w = np.linspace(-0.25, 0.25, 8)
         w, theta = np.meshgrid(w, theta)
```

现在，根据这个参数化，我们必须确定嵌入条带的(*x*, *y*, *z*)位置。

思考一下，我们可能会意识到这里发生了两种旋转：一种是环绕其中心的位置变化（我们称之为*θ*），另一种是条带绕其轴的扭转（我们称之为*φ*）。对于莫比乌斯带，条带必须在绕环一周的过程中扭转半圈，即*Δ**φ* = *Δ**θ*/2：

```
In [15]: phi = 0.5 * theta
```

现在，我们运用三角函数知识来推导三维嵌入。我们将定义*r*，即每个点到中心的距离，并用它来找到嵌入的(*x*, *y*, *z*)坐标：

```
In [16]: # x-y 平面内的半径
         r = 1 + w * np.cos(phi)

         x = np.ravel(r * np.cos(theta))
         y = np.ravel(r * np.sin(theta))
         z = np.ravel(w * np.sin(phi))
```

最后，为了绘制该物体，我们必须确保三角剖分是正确的。最好的方法是在*底层参数化中定义三角剖分*，然后让 Matplotlib 将这个三角剖分投影到莫比乌斯带的三维空间中。这可以通过以下方式实现（参见图 35-10）。

```
In [17]: # 在底层参数化中进行三角剖分
         from matplotlib.tri import Triangulation
         tri = Triangulation(np.ravel(w), np.ravel(theta))

         ax = plt.axes(projection='3d')
         ax.plot_trisurf(x, y, z, triangles=tri.triangles,
                         cmap='Greys', linewidths=0.2);

         ax.set_xlim(-1, 1); ax.set_ylim(-1, 1); ax.set_zlim(-1, 1)
         ax.axis('off');
```

![pdsh2 3510](img/pdsh2_3510.png)

###### 图 35-10\. 可视化莫比乌斯带

结合所有这些技术，可以在 Matplotlib 中创建并显示各种各样的三维物体和图案。

### 第 36 章\. 使用 Seaborn 进行可视化

几十年来，Matplotlib 一直是 Python 科学可视化的核心，但即使是狂热的用户也会承认它常常不尽如人意。关于 Matplotlib 的常见抱怨有：

*   一个常见的早期抱怨（现已过时）：在 2.0 版本之前，Matplotlib 的颜色和样式默认设置有时很差，看起来过时。

*   Matplotlib 的 API 相对底层。进行复杂的统计可视化是可能的，但通常需要*大量*样板代码。

*   Matplotlib 比 Pandas 早出现十多年，因此并非为与 Pandas `DataFrame`对象配合使用而设计。为了可视化`DataFrame`中的数据，你必须提取每个`Series`，并且通常需要将它们连接成正确的格式。如果有一个绘图库能够智能地在绘图中使用`DataFrame`标签，那会更好。

这些问题的答案是[Seaborn](http://seaborn.pydata.org)。Seaborn 在 Matplotlib 之上提供了一个 API，它为绘图样式和颜色默认值提供了合理的选择，为常见的统计图类型定义了简单的高级函数，并与 Pandas 提供的功能集成。

公平地说，Matplotlib 团队已经适应了不断变化的环境：它添加了第 34 章中讨论的`plt.style`工具，并且 Matplotlib 开始更无缝地处理 Pandas 数据。但出于刚才讨论的所有原因，Seaborn 仍然是一个有用的附加组件。

按照惯例，Seaborn 通常作为`sns`导入：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        import seaborn as sns
        import numpy as np
        import pandas as pd

        sns.set()  # seaborn 设置其图表样式的方法
```

###### 注意

全彩图片可在[GitHub 上的补充材料](https://oreil.ly/PDSH_GitHub)中获取。

#### 探索 Seaborn 绘图

Seaborn 的主要思想是提供高级命令来创建各种对统计数据探索有用的绘图类型，甚至一些统计模型拟合。

让我们看看 Seaborn 中可用的一些数据集和绘图类型。请注意，以下所有内容*都可以*使用原始 Matplotlib 命令完成（事实上，Seaborn 在底层就是这样做的），但 Seaborn API 要方便得多。

##### 直方图、KDE 和密度图

在统计数据可视化中，通常你想要的是绘制直方图和变量的联合分布。我们已经看到这在 Matplotlib 中相对简单（参见图 36-1）。



#### Seaborn 数据可视化

##### 直方图与密度图

```python
In [2]: data = np.random.multivariate_normal([0, 0], [[5, 2], [2, 2]], size=2000)
        data = pd.DataFrame(data, columns=['x', 'y'])

        for col in 'xy':
            plt.hist(data[col], density=True, alpha=0.5)
```

![pdsh2 3601](img/pdsh2_3601.png)

###### 图 36-1. 直方图用于可视化分布

除了提供直方图作为可视化输出，我们还可以使用核密度估计（在第 28 章中介绍）来获得分布的平滑估计，Seaborn 通过 `sns.kdeplot` 实现这一点（参见图 36-2）。

```python
In [3]: sns.kdeplot(data=data, shade=True);
```

![pdsh2 3602](img/pdsh2_3602.png)

###### 图 36-2. 核密度估计用于可视化分布

如果我们将 `x` 和 `y` 列传递给 `kdeplot`，则会得到联合密度的二维可视化（参见图 36-3）。

```python
In [4]: sns.kdeplot(data=data, x='x', y='y');
```

![pdsh2 3603](img/pdsh2_3603.png)

###### 图 36-3. 二维核密度图

我们可以使用 `sns.jointplot` 同时查看联合分布和边缘分布，我们将在本章后面进一步探讨。

##### 成对图

当将联合图推广到更高维度的数据集时，就会得到*成对图*。当您希望绘制所有变量对之间的关系时，这对于探索多维数据之间的相关性非常有用。

我们将使用著名的鸢尾花数据集进行演示，该数据集列出了三种鸢尾花物种的花瓣和萼片测量值：

```python
In [5]: iris = sns.load_dataset("iris")
        iris.head()
Out[5]:    sepal_length  sepal_width  petal_length  petal_width species
        0           5.1          3.5           1.4          0.2  setosa
        1           4.9          3.0           1.4          0.2  setosa
        2           4.7          3.2           1.3          0.2  setosa
        3           4.6          3.1           1.5          0.2  setosa
        4           5.0          3.6           1.4          0.2  setosa
```

可视化样本之间的多维关系就像调用 `sns.pairplot` 一样简单（参见图 36-4）。

```python
In [6]: sns.pairplot(iris, hue='species', height=2.5);
```

![pdsh2 3604](img/pdsh2_3604.png)

###### 图 36-4. 显示四个变量之间关系的成对图

##### 分面直方图

有时查看数据的最佳方式是通过子集的直方图，如图 36-5 所示。Seaborn 的 `FacetGrid` 使这变得简单。我们将查看一些显示餐厅员工根据各种指标数据获得小费金额的数据：^(1)

```python
In [7]: tips = sns.load_dataset('tips')
        tips.head()
Out[7]:    total_bill   tip     sex smoker  day    time  size
        0       16.99  1.01  Female     No  Sun  Dinner     2
        1       10.34  1.66    Male     No  Sun  Dinner     3
        2       21.01  3.50    Male     No  Sun  Dinner     3
        3       23.68  3.31    Male     No  Sun  Dinner     2
        4       24.59  3.61  Female     No  Sun  Dinner     4
```

```python
In [8]: tips['tip_pct'] = 100 * tips['tip'] / tips['total_bill']

        grid = sns.FacetGrid(tips, row="sex", col="time", margin_titles=True)
        grid.map(plt.hist, "tip_pct", bins=np.linspace(0, 40, 15));
```

![pdsh2 3605](img/pdsh2_3605.png)

###### 图 36-5. 分面直方图示例

分面图为我们提供了一些关于数据集的快速洞察：例如，我们看到它包含的晚餐时段男性服务员的数据远多于其他类别，典型的小费金额似乎在 10% 到 20% 之间，两端有一些异常值。

##### 分类图

分类图对于这种可视化也很有用。它们允许您查看由任何其他参数定义的区间内的参数分布，如图 36-6 所示。

```python
In [9]: with sns.axes_style(style='ticks'):
            g = sns.catplot(x="day", y="total_bill", hue="sex",
                            data=tips, kind="box")
            g.set_axis_labels("Day", "Total Bill");
```

![pdsh2 3606](img/pdsh2_3606.png)

###### 图 36-6. 因子图示例，比较给定各种离散因子的分布

##### 联合分布

类似于我们之前看到的成对图，我们可以使用 `sns.jointplot` 来显示不同数据集之间的联合分布，以及相关的边缘分布（参见图 36-7）。

```python
In [10]: with sns.axes_style('white'):
             sns.jointplot(x="total_bill", y="tip", data=tips, kind='hex')
```

![pdsh2 3607](img/pdsh2_3607.png)

###### 图 36-7. 联合分布图

联合图甚至可以进行一些自动核密度估计和回归，如图 36-8 所示。

```python
In [11]: sns.jointplot(x="total_bill", y="tip", data=tips, kind='reg');
```

![pdsh2 3608](img/pdsh2_3608.png)

###### 图 36-8. 带有回归拟合的联合分布图

##### 条形图

时间序列可以使用 `sns.factorplot` 绘制。在以下示例中，我们将使用我们在第 20 章中首次看到的行星数据集；结果参见图 36-9。

```python
In [12]: planets = sns.load_dataset('planets')
         planets.head()
Out[12]:             method  number  orbital_period   mass  distance  year
         0  Radial Velocity       1         269.300   7.10     77.40  2006
         1  Radial Velocity       1         874.774   2.21     56.95  2008
         2  Radial Velocity       1         763.000   2.60     19.84  2011
         3  Radial Velocity       1         326.030  19.40    110.62  2007
         4  Radial Velocity       1         516.220  10.50    119.47  2009
```

```python
In [13]: with sns.axes_style('white'):
             g = sns.catplot(x="year", data=planets, aspect=2,
                             kind="count", color='steelblue')
             g.set_xticklabels(step=5)
```

![pdsh2 3609](img/pdsh2_3609.png)

###### 图 36-9. 作为因子图特例的直方图

我们可以通过查看每颗行星的发现*方法*来了解更多（参见图 36-10）。

```python
In [14]: with sns.axes_style('white'):
             g = sns.catplot(x="year", data=planets, aspect=4.0, kind='count',
                             hue='method', order=range(2001, 2015))
             g.set_ylabels('Number of Planets Discovered')
```

![pdsh2 3610](img/pdsh2_3610.png)

###### 图 36-10. 按年份和类型发现的行星数量

有关使用 Seaborn 绘图的更多信息，请参阅 [Seaborn 文档](https://oreil.ly/fCHxn)，特别是[示例库](https://oreil.ly/08xGE)。

#### 示例：探索马拉松完赛时间

在这里，我们将研究如何使用 Seaborn 来帮助可视化和理解马拉松的完赛结果。^(2) 我从网络上的来源抓取了数据，进行了汇总并删除了任何识别信息，然后将其放在 GitHub 上，可以下载。^(3)

我们将从下载数据并将其加载到 Pandas 开始：




##### 数据处理与可视化

###### 数据加载与初步检查

```python
In [15]: # url = ('https://raw.githubusercontent.com/jakevdp/'
         #        'marathon-data/master/marathon-data.csv')
         # !cd data && curl -O {url}
```

```python
In [16]: data = pd.read_csv('data/marathon-data.csv')
         data.head()
Out[16]:    age gender     split     final
         0   33      M  01:05:38  02:08:51
         1   32      M  01:06:26  02:09:28
         2   31      M  01:06:49  02:10:42
         3   38      M  01:06:16  02:13:45
         4   31      M  01:06:32  02:13:59
```

注意，Pandas 将时间列加载为 Python 字符串（类型为 `object`）；我们可以通过查看 `DataFrame` 的 `dtypes` 属性来确认这一点：

```python
In [17]: data.dtypes
Out[17]: age        int64
         gender    object
         split     object
         final     object
         dtype: object
```

###### 时间数据转换

让我们通过提供一个时间转换器来修复这个问题：

```python
In [18]: import datetime

         def convert_time(s):
             h, m, s = map(int, s.split(':'))
             return datetime.timedelta(hours=h, minutes=m, seconds=s)

         data = pd.read_csv('data/marathon-data.csv',
                            converters={'split':convert_time, 'final':convert_time})
         data.head()
Out[18]:    age gender           split           final
         0   33      M 0 days 01:05:38 0 days 02:08:51
         1   32      M 0 days 01:06:26 0 days 02:09:28
         2   31      M 0 days 01:06:49 0 days 02:10:42
         3   38      M 0 days 01:06:16 0 days 02:13:45
         4   31      M 0 days 01:06:32 0 days 02:13:59
```

```python
In [19]: data.dtypes
Out[19]: age                 int64
         gender             object
         split     timedelta64[ns]
         final     timedelta64[ns]
         dtype: object
```

这将使时间数据的处理更加容易。为了便于使用 Seaborn 绘图工具，我们接下来添加以秒为单位的时间列：

```python
In [20]: data['split_sec'] = data['split'].view(int) / 1E9
         data['final_sec'] = data['final'].view(int) / 1E9
         data.head()
Out[20]:    age gender           split           final  split_sec  final_sec
         0   33      M 0 days 01:05:38 0 days 02:08:51     3938.0     7731.0
         1   32      M 0 days 01:06:26 0 days 02:09:28     3986.0     7768.0
         2   31      M 0 days 01:06:49 0 days 02:10:42     4009.0     7842.0
         3   38      M 0 days 01:06:16 0 days 02:13:45     3976.0     8025.0
         4   31      M 0 days 01:06:32 0 days 02:13:59     3992.0     8039.0
```

###### 数据可视化

为了了解数据的分布情况，我们可以绘制一个 `jointplot`；图 36-11 展示了结果。

```python
In [21]: with sns.axes_style('white'):
             g = sns.jointplot(x='split_sec', y='final_sec', data=data, kind='hex')
             g.ax_joint.plot(np.linspace(4000, 16000),
                             np.linspace(8000, 32000), ':k')
```

虚线表示如果一个人以完全稳定的配速跑马拉松，其时间会落在的位置。分布位于此线之上表明（正如你可能预料的那样）大多数人在马拉松过程中速度会减慢。如果你参加过竞技比赛，你会知道那些做相反事情的人——在比赛的后半程跑得更快——被称为“负分割”了比赛。

![pdsh2 3611](img/pdsh2_3611.png)

###### 图 36-11. 前半程马拉松分段时间与全程马拉松完赛时间之间的关系

###### 分割比例分析

让我们在数据中创建另一个列，即分割比例，它衡量每个跑者负分割或正分割比赛的程度：

```python
In [22]: data['split_frac'] = 1 - 2 * data['split_sec'] / data['final_sec']
         data.head()
Out[22]:    age gender           split           final  split_sec  final_sec  \
         0   33      M 0 days 01:05:38 0 days 02:08:51     3938.0     7731.0
         1   32      M 0 days 01:06:26 0 days 02:09:28     3986.0     7768.0
         2   31      M 0 days 01:06:49 0 days 02:10:42     4009.0     7842.0
         3   38      M 0 days 01:06:16 0 days 02:13:45     3976.0     8025.0
         4   31      M 0 days 01:06:32 0 days 02:13:59     3992.0     8039.0

            split_frac
         0   -0.018756
         1   -0.026262
         2   -0.022443
         3    0.009097
         4    0.006842
```

当这个分割差值小于零时，该跑者以该比例负分割了比赛。让我们绘制这个分割比例的分布图（见图 36-12）。

```python
In [23]: sns.displot(data['split_frac'], kde=False)
         plt.axvline(0, color="k", linestyle="--");
```

![pdsh2 3612](img/pdsh2_3612.png)

###### 图 36-12. 分割比例的分布；0.0 表示前后半程用时相同的跑者

```python
In [24]: sum(data.split_frac < 0)
Out[24]: 251
```

在近 40,000 名参赛者中，只有 250 人负分割了他们的马拉松。

###### 相关性分析

让我们看看这个分割比例与其他变量之间是否存在任何相关性。我们将使用 `PairGrid` 来完成这项工作，它会绘制所有这些相关性的图表（见图 36-13）。

```python
In [25]: g = sns.PairGrid(data, vars=['age', 'split_sec', 'final_sec', 'split_frac'],
                          hue='gender', palette='RdBu_r')
         g.map(plt.scatter, alpha=0.8)
         g.add_legend();
```

![pdsh2 3613](img/pdsh2_3613.png)

###### 图 36-13. 马拉松数据集中各量之间的关系

看起来分割比例与年龄没有特别强的相关性，但与最终时间相关：跑得更快的跑者往往在马拉松时间上更接近均匀分割。让我们放大查看按性别分开的分割比例直方图，如图 36-14 所示。

```python
In [26]: sns.kdeplot(data.split_frac[data.gender=='M'], label='men', shade=True)
         sns.kdeplot(data.split_frac[data.gender=='W'], label='women', shade=True)
         plt.xlabel('split_frac');
```

![pdsh2 3614](img/pdsh2_3614.png)

###### 图 36-14. 按性别划分的分割比例分布

这里有趣的是，接近均匀分割的男性跑者比女性跑者多得多！这看起来几乎像是男性和女性中的双峰分布。让我们看看是否可以通过查看年龄分布来找出原因。

###### 小提琴图分析

比较分布的一个好方法是使用*小提琴图*，如图 36-15 所示。

```python
In [27]: sns.violinplot(x="gender", y="split_frac", data=data,
                        palette=["lightblue", "lightpink"]);
```

![pdsh2 3615](img/pdsh2_3615.png)

###### 图 36-15. 显示按性别划分的分割比例的小提琴图

让我们更深入地研究一下，按年龄比较这些小提琴图（见图 36-16）。我们将首先在数组中创建一个新列，指定每个人所在的年龄段（按十年划分）：




```
In [28]: data['age_dec'] = data.age.map(lambda age: 10 * (age // 10))
         data.head()
Out[28]:    age gender           split           final  split_sec  final_sec  \
         0   33      M 0 days 01:05:38 0 days 02:08:51     3938.0     7731.0
         1   32      M 0 days 01:06:26 0 days 02:09:28     3986.0     7768.0
         2   31      M 0 days 01:06:49 0 days 02:10:42     4009.0     7842.0
         3   38      M 0 days 01:06:16 0 days 02:13:45     3976.0     8025.0
         4   31      M 0 days 01:06:32 0 days 02:13:59     3992.0     8039.0

            split_frac  age_dec
         0   -0.018756       30
         1   -0.026262       30
         2   -0.022443       30
         3    0.009097       30
         4    0.006842       30
```

```
In [29]: men = (data.gender == 'M')
         women = (data.gender == 'W')

         with sns.axes_style(style=None):
             sns.violinplot(x="age_dec", y="split_frac", hue="gender", data=data,
                            split=True, inner="quartile",
                            palette=["lightblue", "lightpink"]);
```

![pdsh2 3616](img/pdsh2_3616.png)

###### 图 36-16. 一个显示按性别和年龄划分的分段时间比例的小提琴图

我们可以看到男性和女性的分布差异所在：与同龄（或任何年龄）的女性相比，20 多岁到 50 多岁的男性在分段时间比例上显示出明显的向较低比例集中的趋势。

同样令人惊讶的是，80 岁的女性似乎在分段时间上表现优于*所有人*，尽管这很可能是一个小样本效应，因为该年龄段的跑者只有少数几位：

```
In [30]: (data.age > 80).sum()
Out[30]: 7
```

回到那些负分段时间比例的男性：这些跑者是谁？这种分段时间比例是否与快速完赛相关？我们可以很容易地绘制出来。我们将使用`regplot`，它会自动为数据拟合一个线性回归模型（参见图 36-17）。

```
In [31]: g = sns.lmplot(x='final_sec', y='split_frac', col='gender', data=data,
                        markers=".", scatter_kws=dict(color='c'))
         g.map(plt.axhline, y=0.0, color="k", ls=":");
```

![pdsh2 3617](img/pdsh2_3617.png)

###### 图 36-17. 按性别划分的分段时间比例与完赛时间的关系

显然，在男性和女性中，分段时间比例较快的人往往是完赛时间在约 15,000 秒（即大约 4 小时）以内的更快跑者。比这慢的人则不太可能拥有较快的第二段分段时间。

#### 进一步资源

一本书的单一部分永远无法涵盖 Matplotlib 中所有可用的功能和图表类型。与我们见过的其他包一样，在探索 Matplotlib 的 API 时，大量使用 IPython 的标签补全和帮助功能（参见第 1 章）会非常有帮助。此外，Matplotlib 的[在线文档](http://matplotlib.org)可以作为一个有用的参考。特别要看看[Matplotlib 画廊](https://oreil.ly/WNiHP)，它展示了数百种不同图表类型的缩略图，每个缩略图都链接到一个包含用于生成该图表的 Python 代码片段的页面。这使你能够直观地检查和学习各种不同的绘图风格和可视化技术。

关于 Matplotlib 的全面介绍，我推荐*Interactive Applications Using Matplotlib*（Packt 出版），作者是 Matplotlib 核心开发者 Ben Root。

#### 其他 Python 可视化库

虽然 Matplotlib 是最著名的 Python 可视化库，但还有其他一些更现代的工具也值得探索。我在这里简要提及其中几个：

*   [Bokeh](http://bokeh.pydata.org)是一个 JavaScript 可视化库，带有 Python 前端，能够创建高度交互的可视化，可以处理非常大和/或流式数据集。

*   [Plotly](http://plot.ly)是 Plotly 公司的同名开源产品，在理念上与 Bokeh 相似。它正在积极开发中，并提供广泛的交互式图表类型。

*   [HoloViews](https://holoviews.org)是一个更声明式、统一的 API，用于在各种后端（包括 Bokeh 和 Matplotlib）生成图表。

*   [Vega](https://vega.github.io)和[Vega-Lite](https://vega.github.io/vega-lite)是声明式图形表示，是多年研究如何思考数据可视化和交互的成果。参考渲染实现是 JavaScript，而[Altair 包](https://altair-viz.github.io)提供了生成这些图表的 Python API。

Python 世界的可视化领域在不断发展，我预计到本书出版时，这个列表可能已经过时了。此外，由于 Python 在如此多的领域中使用，你会发现许多为更具体用例构建的其他可视化工具。要跟踪所有这些工具可能很困难，但了解各种可视化工具的一个好资源是[PyViz](https://pyviz.org)，这是一个开放的、社区驱动的网站，包含许多不同可视化工具的教程和示例。

^(1) 本节使用的餐厅员工数据将员工分为两种性别：女性和男性。生物性别并非二元的，但以下讨论和可视化受限于此数据。

^(2) 本节使用的马拉松数据将跑者分为两种性别：男性和女性。虽然性别是一个谱系，但以下讨论和可视化使用这种二元划分，因为它们依赖于数据。

^(3) 如果你有兴趣使用 Python 进行网络爬虫，我推荐 Ryan Mitchell 的[*Web Scraping with Python*](https://oreil.ly/e3Xdg)，同样来自 O’Reilly。

## 第五部分. 机器学习

这最后一部分是对机器学习这一广泛主题的介绍，主要通过 Python 的[Scikit-Learn 包](http://scikit-learn.org)。你可以将机器学习视为一类算法，允许程序检测数据集中的特定模式，从而“学习”数据并从中推断。这并非对机器学习领域的全面介绍；那是一个庞大的主题，需要比我们这里更技术性的方法。它也不是 Scikit-Learn 包使用的全面手册（对此，你可以参考“进一步的机器学习资源”中列出的资源）。相反，这里的目标是：

*   介绍机器学习的基本词汇和概念

*   介绍 Scikit-Learn API 并展示一些使用示例

*   深入探讨几种更重要的经典机器学习方法的细节，并培养对其工作原理以及何时何地适用的直觉

这些材料大部分来自我在 PyCon、SciPy、PyData 和其他会议上多次举办的 Scikit-Learn 教程和研讨会。以下页面的任何清晰之处，很可能归功于多年来许多研讨会参与者和共同讲师对这些材料给予的宝贵反馈！

### 第 37 章. 什么是机器学习？

在我们深入了解几种机器学习方法的细节之前，让我们先看看什么是机器学习，以及它不是什么。机器学习通常被归类为人工智能的一个子领域，但我发现这种归类可能会产生误导。机器学习的研究确实源于这个背景，但在机器学习方法的数据科学应用中，将其视为*构建数据模型*的一种手段会更有帮助。
```



在这种背景下，当我们为这些模型提供可以适应观测数据的*可调参数*时，“学习”便介入其中；通过这种方式，程序可以被认为是在从数据中“学习”。一旦这些模型拟合了先前看到的数据，它们就可以用来预测和理解新观测数据的各个方面。至于这种基于数学和模型的“学习”在多大程度上类似于人脑所表现出的“学习”，我将留给读者进行更深入的哲学探讨。

理解机器学习的问题背景对于有效使用这些工具至关重要，因此我们将从对本书将要讨论的方法类型进行一些宽泛的分类开始。

###### 注意

本章中的所有图表都是基于实际的机器学习计算生成的；其背后的代码可以在[在线附录](https://oreil.ly/o1Zya)中找到。

#### 机器学习的分类

机器学习可以分为两种主要类型：监督学习和无监督学习。

*监督学习*涉及以某种方式对数据的测量特征与数据相关的某些标签之间的关系进行建模；一旦确定了这个模型，就可以将其应用于新的、未知的数据。这有时会进一步细分为分类任务和回归任务：在*分类*中，标签是离散的类别，而在*回归*中，标签是连续的量。你将在下一节中看到这两种监督学习的示例。

*无监督学习*涉及在不参考任何标签的情况下对数据集的特征进行建模。这些模型包括*聚类*和*降维*等任务。聚类算法识别不同的数据组，而降维算法则寻找数据更简洁的表示。你同样将在下一节中看到这两种无监督学习的示例。

此外，还有所谓的*半监督学习*方法，它们介于监督学习和无监督学习之间。当只有不完整的标签可用时，半监督学习方法通常很有用。

#### 机器学习应用的定性示例

为了让这些概念更具体，让我们来看几个非常简单的机器学习任务示例。这些示例旨在为我们将在本书这一部分探讨的机器学习任务类型提供一个直观的、非定量的概述。在后面的章节中，我们将更深入地探讨特定的模型及其使用方法。要预览这些更技术性的方面，你可以在线[附录](https://oreil.ly/o1Zya)中找到生成图表的 Python 源代码。

##### 分类：预测离散标签

我们将首先看一个简单的分类任务，其中我们得到一组带标签的点，并希望用它们来对一些未标记的点进行分类。

想象一下，我们有图 37-1 所示的数据。这些数据是二维的：也就是说，每个点有两个*特征*，由点在平面上的(x,y)位置表示。此外，每个点有一个*类别标签*，这里用点的颜色表示。根据这些特征和标签，我们希望创建一个模型，让我们能够决定一个新点应该被标记为“蓝色”还是“红色”。

![pdsh2 3701](img/pdsh2_3701.png)

###### 图 37-1\. 一个简单的分类数据集

对于这样的分类任务，有许多可能的模型，但我们将从一个非常简单的模型开始。我们将假设这两个组可以通过在它们之间画一条穿过平面的直线来分离，使得直线两侧的点都属于同一组。这里的*模型*是“一条直线可以分离类别”这一陈述的量化版本，而*模型参数*则是描述该直线在我们数据中的位置和方向的具体数字。这些模型参数的最优值是从数据中学习到的（这就是机器学习中的“学习”），这通常被称为*训练模型*。

图 37-2 展示了针对此数据训练后的模型的可视化表示。

![pdsh2 3702](img/pdsh2_3702.png)

###### 图 37-2\. 一个简单的分类模型

现在这个模型已经训练好了，它可以被推广到新的、未标记的数据。换句话说，我们可以取一组新数据，画出这条线，并根据这个模型为新点分配标签（参见图 37-3）。这个阶段通常被称为*预测*。

![pdsh2 3703](img/pdsh2_3703.png)

###### 图 37-3\. 将分类模型应用于新数据

这就是机器学习中分类任务的基本思想，其中“分类”表示数据具有离散的类别标签。乍一看这似乎微不足道：很容易查看我们的数据并画出这样一条区分线来完成分类。然而，机器学习方法的一个好处是，它可以推广到更大规模、更多维度的数据集。例如，这类似于电子邮件的自动垃圾邮件检测任务。在这种情况下，我们可能会使用以下特征和标签：

*   *特征 1*、*特征 2*等 → 重要单词或短语（“Viagra”、“Extended warranty”等）的归一化计数

*   *标签* → “垃圾邮件”或“非垃圾邮件”

对于训练集，这些标签可能通过人工检查一小部分有代表性的电子邮件样本来确定；对于其余的电子邮件，标签将使用模型来确定。对于一个经过适当训练的分类算法，只要构建了足够多的特征（通常是数千或数百万个单词或短语），这种方法可以非常有效。我们将在第 41 章中看到一个基于文本的分类示例。

我们将更详细地讨论一些重要的分类算法，包括高斯朴素贝叶斯（参见第 41 章）、支持向量机（参见第 43 章）和随机森林分类（参见第 44 章）。

##### 回归：预测连续标签

与分类算法的离散标签相反，接下来我们将看一个简单的回归任务，其中的标签是连续的量。

考虑图 37-4 所示的数据，它由一组每个点都带有连续标签的点组成。

![pdsh2 3704](img/pdsh2_3704.png)

###### 图 37-4\. 一个简单的回归数据集

与分类示例一样，我们有二维数据：也就是说，有两个特征描述每个数据点。每个点的颜色代表该点的连续标签。

对于这类数据，我们可以使用多种可能的回归模型，但这里我们将使用一个简单的线性回归模型来预测这些点。这个简单的模型假设，如果我们把标签当作第三个空间维度，我们就可以用一个平面来拟合数据。这是对众所周知的用一条线拟合两个坐标数据的问题的更高层次的概括。

我们可以将这个设置可视化，如图 37-5 所示。

![pdsh2 3705](img/pdsh2_3705.png)

###### 图 37-5\. 回归数据的三维视图




##### 聚类：为无标签数据推断标签

我们刚刚看到的分类和回归示例都是监督学习算法的例子，其目标是构建一个能够为新数据预测标签的模型。无监督学习则涉及在不参考任何已知标签的情况下描述数据的模型。

无监督学习的一个常见情况是“聚类”，即数据被自动分配到若干离散的组中。例如，我们可能拥有一些二维数据，如图 37-8 所示。

![pdsh2 3708](img/pdsh2_3708.png)

###### 图 37-8\. 聚类示例数据

肉眼观察，很明显这些点中的每一个都属于一个不同的组。给定这种输入，聚类模型将利用数据的内在结构来确定哪些点是相关的。使用非常快速且直观的*k*-均值算法（参见第 47 章），我们找到了如图 37-9 所示的聚类结果。

![pdsh2 3709](img/pdsh2_3709.png)

###### 图 37-9\. 使用 k-均值聚类模型标记的数据

*k*-均值拟合一个由*k*个聚类中心组成的模型；最优中心被假定为使每个点到其分配中心的距离最小化的中心。同样，这在二维空间中可能看起来像是一项微不足道的任务，但随着我们的数据变得更大、更复杂，此类聚类算法可以继续用于从数据集中提取有用信息。

我们将在第 47 章更深入地讨论*k*-均值算法。其他重要的聚类算法包括高斯混合模型（参见第 48 章）和谱聚类（参见[Scikit-Learn 的聚类文档](https://oreil.ly/9FHKO)）。

##### 降维：推断无标签数据的结构

降维是无监督算法的另一个例子，其中标签或其他信息是从数据集本身的结构中推断出来的。降维比我们之前看过的例子更抽象一些，但通常它旨在提取数据的某种低维表示，这种表示在某种程度上保留了完整数据集的相关特性。不同的降维程序以不同的方式衡量这些相关特性，正如我们将在第 46 章中看到的那样。

作为一个例子，考虑图 37-10 中显示的数据。

![pdsh2 3710](img/pdsh2_3710.png)

###### 图 37-10\. 降维示例数据

从视觉上看，很明显这些数据中存在某种结构：它来自一条一维线，这条线在这个二维空间中呈螺旋状排列。从某种意义上说，你可以说这些数据“本质上”只是一维的，尽管这一维数据嵌入在二维空间中。在这种情况下，一个合适的降维模型应该对这种非线性嵌入结构敏感，并能够检测到这种低维表示。

图 37-11 展示了 Isomap 算法的结果可视化，这是一种流形学习算法，它正是这样做的。

请注意，颜色（代表提取的一维潜在变量）沿着螺旋均匀变化，这表明算法确实检测到了我们肉眼所见的结构。与前面的例子一样，降维算法在更高维的情况下其威力变得更加明显。例如，我们可能希望可视化一个具有 100 或 1,000 个特征的数据集中的重要关系。可视化 1,000 维数据是一个挑战，而我们可以使这更易于管理的一种方法是使用降维技术将数据减少到 2 或 3 维。

我们将讨论的一些重要的降维算法包括主成分分析（参见第 45 章）和各种流形学习算法，包括 Isomap 和局部线性嵌入（参见第 46 章）。

![pdsh2 3711](img/pdsh2_3711.png)

###### 图 37-11\. 通过降维学习到标签的数据

#### 总结

在这里，我们看到了一些基本机器学习方法类型的简单例子。不用说，我们忽略了许多重要的实际细节，但本章旨在让你对机器学习方法能够解决的问题类型有一个基本的了解。

简而言之，我们看到了以下内容：

*   *监督学习*：能够基于有标签的训练数据预测标签的模型

    *   *分类*：将标签预测为两个或更多离散类别的模型

    *   *回归*：预测连续标签的模型

*   *无监督学习*：能够识别无标签数据中结构的模型

    *   *聚类*：检测并识别数据中不同组的模型

    *   *降维*：检测并识别高维数据中低维结构的模型

在接下来的章节中，我们将更深入地探讨这些类别，并看到一些这些概念可以发挥作用的更有趣的例子。

### 第 38 章\. Scikit-Learn 简介




多个 Python 库为一系列机器学习算法提供了可靠的实现。其中最著名的是[Scikit-Learn](http://scikit-learn.org)，这个包提供了大量常见算法的高效版本。Scikit-Learn 的特点是拥有清晰、统一且精简的 API，以及非常有用且完整的文档。这种统一性的一个好处是，一旦你理解了 Scikit-Learn 针对一种模型的基本用法和语法，切换到新的模型或算法就非常直接了。

本章将概述 Scikit-Learn API。扎实理解这些 API 元素将为后续章节中更深入地讨论机器学习算法和方法的实践奠定基础。

我们将首先介绍 Scikit-Learn 中的数据表示，然后深入探讨 Estimator API，最后通过一个更有趣的例子来展示如何使用这些工具探索一组手写数字图像。

#### Scikit-Learn 中的数据表示

机器学习是从数据中创建模型；因此，我们将首先讨论数据如何表示。在 Scikit-Learn 中思考数据的最佳方式是将其视为*表格*。

一个基本的表格是一个二维的数据网格，其中行代表数据集的单个元素，列代表与每个元素相关的量。例如，考虑著名的[Iris 数据集](https://oreil.ly/TeWYs)，该数据集由 Ronald Fisher 在 1936 年进行了分析。我们可以使用[Seaborn 库](http://seaborn.pydata.org)以 Pandas `DataFrame`的形式下载这个数据集，并查看前几项：

```
In [1]: import seaborn as sns
        iris = sns.load_dataset('iris')
        iris.head()
Out[1]:    sepal_length  sepal_width  petal_length  petal_width species
        0           5.1          3.5           1.4          0.2  setosa
        1           4.9          3.0           1.4          0.2  setosa
        2           4.7          3.2           1.3          0.2  setosa
        3           4.6          3.1           1.5          0.2  setosa
        4           5.0          3.6           1.4          0.2  setosa
```

这里，数据的每一行指的是一个被观察到的花朵，行数就是数据集中花朵的总数。通常，我们将矩阵的行称为*样本*，行数称为`n_samples`。

同样，数据的每一列指的是描述每个样本的特定定量信息。通常，我们将矩阵的列称为*特征*，列数称为`n_features`。

##### 特征矩阵

表格布局清楚地表明，信息可以被视为一个二维的数值数组或矩阵，我们称之为*特征矩阵*。按照惯例，这个矩阵通常存储在名为`X`的变量中。特征矩阵被假定为二维的，形状为`[n_samples, n_features]`，通常包含在 NumPy 数组或 Pandas `DataFrame`中，尽管一些 Scikit-Learn 模型也接受 SciPy 稀疏矩阵。

样本（即行）总是指数据集描述的单个对象。例如，一个样本可能代表一朵花、一个人、一个文档、一张图像、一个声音文件、一个视频、一个天文对象，或者任何你可以用一组定量测量来描述的东西。

特征（即列）总是指以定量方式描述每个样本的不同观测值。特征通常是实数值，但在某些情况下也可能是布尔值或离散值。

### 目标数组

除了特征矩阵`X`，我们通常还会处理一个*标签*或*目标*数组，按照惯例我们通常称之为`y`。目标数组通常是一维的，长度为`n_samples`，通常包含在 NumPy 数组或 Pandas `Series`中。目标数组可以具有连续的数值，也可以是离散的类别/标签。虽然一些 Scikit-Learn 估计器确实处理二维的、形状为`[n_samples, n_targets]`的目标数组，但我们主要处理一维目标数组的常见情况。

一个常见的困惑点是目标数组与其他特征列有何不同。目标数组的显著特征是它通常是我们想要*从特征中预测*的量：在统计术语中，它是因变量。例如，给定前面的数据，我们可能希望构建一个模型，能够根据其他测量值预测花朵的物种；在这种情况下，`species`列将被视为目标数组。

考虑到这个目标数组，我们可以使用 Seaborn（在第 36 章中讨论）来方便地可视化数据（参见图 38-1）。

```
In [2]: %matplotlib inline
        import seaborn as sns
        sns.pairplot(iris, hue='species', height=1.5);
```

![pdsh2 3801](img/pdsh2_3801.png)

###### 图 38-1\. Iris 数据集的可视化^(1)

为了在 Scikit-Learn 中使用，我们将从`DataFrame`中提取特征矩阵和目标数组，我们可以使用第三部分中讨论的一些 Pandas `DataFrame`操作来完成：

```
In [3]: X_iris = iris.drop('species', axis=1)
        X_iris.shape
Out[3]: (150, 4)
```

```
In [4]: y_iris = iris['species']
        y_iris.shape
Out[4]: (150,)
```

总之，特征和目标值的预期布局如图 38-2 所示。

![pdsh2 3802](img/pdsh2_3802.png)

###### 图 38-2\. Scikit-Learn 的数据布局^(2)

有了正确格式化的数据，我们可以继续探讨 Scikit-Learn 的 Estimator API。

#### Estimator API

Scikit-Learn API 的设计遵循以下指导原则，如[Scikit-Learn API 论文](http://arxiv.org/abs/1309.0238)中所述：

*一致性*

所有对象共享一个从有限方法集合中提取的通用接口，并具有一致的文档。

*可检查性*

所有指定的参数值都作为公共属性公开。

*有限的对象层次结构*

只有算法由 Python 类表示；数据集以标准格式（NumPy 数组、Pandas `DataFrame`对象、SciPy 稀疏矩阵）表示，参数名使用标准的 Python 字符串。

*组合性*

许多机器学习任务可以表示为更基本算法的序列，Scikit-Learn 在可能的地方都利用了这一点。

*合理的默认值*

当模型需要用户指定的参数时，库会定义一个合适的默认值。

在实践中，一旦理解了基本原则，这些原则使得 Scikit-Learn 非常易于使用。Scikit-Learn 中的每个机器学习算法都是通过 Estimator API 实现的，该 API 为广泛的机器学习应用提供了一致的接口。

##### API 基础

使用 Scikit-Learn Estimator API 的步骤通常如下：

1.  通过从 Scikit-Learn 导入适当的估计器类来选择模型类。

2.  通过使用所需值实例化此类来选择模型超参数。

3.  如本章前面所述，将数据整理成特征矩阵和目标向量。

4.  通过调用模型实例的`fit`方法将模型拟合到你的数据。

5.  将模型应用于新数据：

    *   对于监督学习，我们通常使用`predict`方法为未知数据预测标签。

    *   对于无监督学习，我们通常使用`transform`或`predict`方法来转换或推断数据的属性。



我们现在将通过几个简单的例子来了解监督学习和无监督学习方法的应用。

##### 监督学习示例：简单线性回归

作为这个过程的一个例子，让我们考虑一个简单的线性回归——即，将一条直线拟合到（*x*，*y*）数据的常见情况。我们将使用以下简单数据作为回归示例（参见图 38-3）。

```
In [5]: import matplotlib.pyplot as plt
        import numpy as np

        rng = np.random.RandomState(42)
        x = 10 * rng.rand(50)
        y = 2 * x - 1 + rng.randn(50)
        plt.scatter(x, y);
```

![pdsh2 3803](img/pdsh2_3803.png)

###### 图 38-3\. 线性回归数据

有了这些数据，我们就可以使用前面概述的步骤。我们将在以下部分中逐步讲解这个过程。

###### 1\. 选择模型类

在 Scikit-Learn 中，每个模型类都由一个 Python 类表示。因此，例如，如果我们想计算一个简单的 `LinearRegression` 模型，我们可以导入线性回归类：

```
In [6]: from sklearn.linear_model import LinearRegression
```

请注意，还存在其他更通用的线性回归模型；你可以在 [`sklearn.linear_model` 模块文档](https://oreil.ly/YVOFd)中阅读更多相关信息。

###### 2\. 选择模型超参数

重要的一点是，*模型类与模型实例是不同的*。

一旦我们决定了模型类，仍然有一些选项可供我们选择。根据我们使用的模型类，我们可能需要回答一个或多个类似以下的问题：

*   我们是否想拟合偏移量（即，*y* 轴截距）？

*   我们是否希望模型被归一化？

*   我们是否想预处理我们的特征以增加模型的灵活性？

*   我们想在模型中使用何种程度的正则化？

*   我们想使用多少个模型组件？

这些是在*选择模型类后*必须做出的重要选择的例子。这些选择通常表示为*超参数*，即在模型拟合数据之前必须设置的参数。在 Scikit-Learn 中，超参数通过在模型实例化时传递值来选择。我们将在第 39 章中探讨如何定量地选择超参数。

对于我们的线性回归示例，我们可以实例化 `LinearRegression` 类，并使用 `fit_intercept` 超参数指定我们希望拟合截距：

```
In [7]: model = LinearRegression(fit_intercept=True)
        model
Out[7]: LinearRegression()
```

请记住，当模型被实例化时，唯一的操作是存储这些超参数值。特别是，我们尚未将模型应用于任何数据：Scikit-Learn API 非常清楚地区分了*模型的选择*和*将模型应用于数据*。

###### 3\. 将数据整理成特征矩阵和目标向量

之前我们研究了 Scikit-Learn 的数据表示，它需要一个二维特征矩阵和一个一维目标数组。这里我们的目标变量 `y` 已经是正确的形式（一个长度为 `n_samples` 的数组），但我们需要处理数据 `x`，使其成为一个大小为 `[n_samples, n_features]` 的矩阵。

在这种情况下，这相当于对一维数组进行简单的重塑：

```
In [8]: X = x[:, np.newaxis]
        X.shape
Out[8]: (50, 1)
```

###### 4\. 将模型拟合到数据

现在是时候将我们的模型应用于数据了。这可以通过模型的 `fit` 方法来完成：

```
In [9]: model.fit(X, y)
Out[9]: LinearRegression()
```

这个 `fit` 命令会引发许多依赖于模型的内部计算，这些计算的结果存储在用户可以探索的特定于模型的属性中。在 Scikit-Learn 中，按照惯例，所有在 `fit` 过程中学习到的模型参数都有一个尾随下划线；例如，在这个线性模型中，我们有以下内容：

```
In [10]: model.coef_
Out[10]: array([1.9776566])
```

```
In [11]: model.intercept_
Out[11]: -0.9033107255311146
```

这两个参数代表了数据的简单线性拟合的斜率和截距。将结果与数据定义进行比较，我们看到它们接近用于生成数据的值：斜率为 2，截距为 –1。

一个经常出现的问题是关于这些内部模型参数的不确定性。通常，Scikit-Learn 不提供从内部模型参数本身得出结论的工具：解释模型参数更多是一个*统计建模*问题，而不是一个*机器学习*问题。机器学习更关注模型*预测*什么。如果你想深入了解拟合参数在模型中的含义，可以使用其他工具，包括 [`statsmodels` Python 包](https://oreil.ly/adDFZ)。

###### 5\. 为未知数据预测标签

一旦模型训练完成，监督机器学习的主要任务就是根据它对不属于训练集的新数据的预测来评估它。在 Scikit-Learn 中，这可以使用 `predict` 方法来完成。为了这个示例，我们的“新数据”将是一个 *x* 值的网格，我们将询问模型预测的 *y* 值是什么：

```
In [12]: xfit = np.linspace(-1, 11)
```

和之前一样，我们需要将这些 *x* 值强制转换为 `[n_samples, n_features]` 特征矩阵，然后才能将其输入模型：

```
In [13]: Xfit = xfit[:, np.newaxis]
         yfit = model.predict(Xfit)
```

最后，让我们通过首先绘制原始数据，然后绘制这个模型拟合来可视化结果（参见图 38-4）。

```
In [14]: plt.scatter(x, y)
         plt.plot(xfit, yfit);
```

![pdsh2 3804](img/pdsh2_3804.png)

###### 图 38-4\. 数据的简单线性回归拟合

通常，模型的有效性是通过将其结果与某个已知的基线进行比较来评估的，正如我们将在下一个示例中看到的那样。

##### 监督学习示例：鸢尾花分类

让我们看看这个过程的另一个例子，使用我们之前讨论过的鸢尾花数据集。我们的问题是：给定一个在部分鸢尾花数据上训练的模型，我们能多好地预测剩余的标签？

对于这个任务，我们将使用一个简单的生成模型，称为*高斯朴素贝叶斯*，它假设每个类都来自一个轴对齐的高斯分布（更多细节请参见第 41 章）。由于它速度很快且没有需要选择的超参数，高斯朴素贝叶斯通常是一个很好的基线分类模型，然后我们再探索是否可以通过更复杂的模型找到改进。

我们希望在模型未见过的数据上评估它，因此我们将数据分为*训练集*和*测试集*。这可以手动完成，但使用 `train_test_split` 实用函数更方便：

```
In [15]: from sklearn.model_selection import train_test_split
         Xtrain, Xtest, ytrain, ytest = train_test_split(X_iris, y_iris,
                                                         random_state=1)
```

数据整理好后，我们可以按照我们的步骤来预测标签：

```
In [16]: from sklearn.naive_bayes import GaussianNB # 1\. 选择模型类
         model = GaussianNB()                       # 2\. 实例化模型
         model.fit(Xtrain, ytrain)                  # 3\. 将模型拟合到数据
         y_model = model.predict(Xtest)             # 4\. 在新数据上预测
```

最后，我们可以使用 `accuracy_score` 实用函数来查看预测标签与真实值匹配的比例：



```
In [17]: from sklearn.metrics import accuracy_score
         accuracy_score(ytest, y_model)
Out[17]: 0.9736842105263158
```

准确率超过 97%，我们看到即使这个非常简单的分类算法对于这个特定数据集也是有效的！

##### 无监督学习示例：鸢尾花数据降维

作为无监督学习问题的一个例子，让我们看看如何降低鸢尾花数据的维度，以便更容易地可视化它。回顾一下，鸢尾花数据是四维的：每个样本记录了四个特征。

降维任务的核心在于确定是否存在一个合适的低维表示，能够保留数据的基本特征。降维通常被用作数据可视化的辅助手段：毕竟，在二维空间中绘制数据比在四维或更高维空间中容易得多！

这里我们将使用*主成分分析*（PCA；参见第 45 章），这是一种快速的线性降维技术。我们将要求模型返回两个主成分——即数据的二维表示。

按照前面概述的步骤，我们有：

```
In [18]: from sklearn.decomposition import PCA  # 1\. choose model class
         model = PCA(n_components=2)            # 2\. instantiate model
         model.fit(X_iris)                      # 3\. fit model to data
         X_2D = model.transform(X_iris)         # 4\. transform the data
```

现在让我们绘制结果。一个快速的方法是将结果插入到原始的鸢尾花`DataFrame`中，并使用 Seaborn 的`lmplot`来显示结果（参见图 38-5）。

```
In [19]: iris['PCA1'] = X_2D[:, 0]
         iris['PCA2'] = X_2D[:, 1]
         sns.lmplot(x="PCA1", y="PCA2", hue='species', data=iris, fit_reg=False);
```

我们看到，在二维表示中，物种被相当好地分开了，即使 PCA 算法并不知道物种标签！这向我们表明，一个相对简单的分类方法可能在这个数据集上是有效的，正如我们之前所看到的。

![pdsh2 3805](img/pdsh2_3805.png)

###### 图 38-5\. 投影到二维的鸢尾花数据^(3)

##### 无监督学习示例：鸢尾花聚类

接下来，让我们看看将聚类应用于鸢尾花数据。聚类算法试图在不参考任何标签的情况下找到数据的不同分组。这里我们将使用一种强大的聚类方法，称为*高斯混合模型*（GMM），在第 48 章中有更详细的讨论。GMM 试图将数据建模为一组高斯分布的簇。

我们可以如下拟合高斯混合模型：

```
In [20]: from sklearn.mixture import GaussianMixture      # 1\. choose model class
         model = GaussianMixture(n_components=3,
                                 covariance_type='full')  # 2\. instantiate model
         model.fit(X_iris)                                # 3\. fit model to data
         y_gmm = model.predict(X_iris)                    # 4\. determine labels
```

和之前一样，我们将聚类标签添加到鸢尾花`DataFrame`中，并使用 Seaborn 绘制结果（参见图 38-6）。

```
In [21]: iris['cluster'] = y_gmm
         sns.lmplot(x="PCA1", y="PCA2", data=iris, hue='species',
                    col='cluster', fit_reg=False);
```

![pdsh2 3806](img/pdsh2_3806.png)

###### 图 38-6\. 鸢尾花数据中的 k-means 聚类^(4)

通过按聚类编号分割数据，我们确切地看到 GMM 算法在多大程度上恢复了底层标签：*setosa*物种在聚类 0 中被完美地分离出来，而*versicolor*和*virginica*之间仍然存在少量的混合。这意味着，即使没有专家告诉我们每朵花的物种标签，这些花的测量值也足够独特，以至于我们可以用一个简单的聚类算法*自动*识别出这些不同物种群的存在！这类算法可能进一步为该领域的专家提供关于他们所观察样本之间关系的线索。

#### 应用：探索手写数字

为了在一个更有趣的问题上展示这些原理，让我们考虑光学字符识别问题的一个部分：手写数字的识别。在实际场景中，这个问题涉及在图像中定位和识别字符。这里我们将走个捷径，使用 Scikit-Learn 内置的一组预格式化数字数据。

##### 加载和可视化数字数据

我们可以使用 Scikit-Learn 的数据访问接口来查看这些数据：

```
In [22]: from sklearn.datasets import load_digits
         digits = load_digits()
         digits.images.shape
Out[22]: (1797, 8, 8)
```

图像数据是一个三维数组：1,797 个样本，每个样本由一个 8×8 的像素网格组成。让我们可视化其中的前一百个（参见图 38-7）。

```
In [23]: import matplotlib.pyplot as plt

         fig, axes = plt.subplots(10, 10, figsize=(8, 8),
                                  subplot_kw={'xticks':[], 'yticks':[]},
                                  gridspec_kw=dict(hspace=0.1, wspace=0.1))

         for i, ax in enumerate(axes.flat):
             ax.imshow(digits.images[i], cmap='binary', interpolation='nearest')
             ax.text(0.05, 0.05, str(digits.target[i]),
                     transform=ax.transAxes, color='green')
```

![pdsh2 3807](img/pdsh2_3807.png)

###### 图 38-7\. 手写数字数据；每个样本由一个 8×8 的像素网格表示

为了在 Scikit-Learn 中处理这些数据，我们需要一个二维的、`[n_samples, n_features]`表示。我们可以通过将图像中的每个像素视为一个特征来实现这一点：即，将像素数组展平，这样我们就得到了一个长度为 64 的像素值数组来表示每个数字。此外，我们需要目标数组，它给出了每个数字先前确定的标签。这两个量分别内置在 digits 数据集的`data`和`target`属性中：

```
In [24]: X = digits.data
         X.shape
Out[24]: (1797, 64)
```

```
In [25]: y = digits.target
         y.shape
Out[25]: (1797,)
```

我们在这里看到有 1,797 个样本和 64 个特征。

##### 无监督学习示例：降维

我们希望将我们的点可视化在 64 维的参数空间中，但在如此高维的空间中有效地可视化点是很困难的。相反，我们将使用一种无监督方法来减少维度。这里，我们将利用一种称为 Isomap（参见第 46 章）的流形学习算法，并将数据转换为二维：

```
In [26]: from sklearn.manifold import Isomap
         iso = Isomap(n_components=2)
         iso.fit(digits.data)
         data_projected = iso.transform(digits.data)
         print(data_projected.shape)
Out[26]: (1797, 2)
```

我们看到投影后的数据现在是二维的。让我们绘制这些数据，看看是否能从其结构中学到什么（参见图 38-8）。

```
In [27]: plt.scatter(data_projected[:, 0], data_projected[:, 1], c=digits.target,
                     edgecolor='none', alpha=0.5,
                     cmap=plt.cm.get_cmap('viridis', 10))
         plt.colorbar(label='digit label', ticks=range(10))
         plt.clim(-0.5, 9.5);
```



这张图为我们提供了关于不同数字在更大的 64 维空间中分离程度的一些直观认识。例如，零和一在参数空间中的重叠非常少。直观上，这很合理：零在图像中间是空的，而一通常在中间有墨迹。另一方面，一和四之间似乎存在一个或多或少连续的谱：我们可以理解为，有些人画的一带有“帽子”，这使得它们看起来与四相似。

然而，总的来说，尽管在边缘处有一些混合，但不同的组在参数空间中似乎定位得相当好：这表明即使是一个非常直接的监督分类算法，在完整的高维数据集上也应该表现得相当不错。让我们试一试。

![pdsh2 3808](img/pdsh2_3808.png)

###### 图 38-8\. 数字数据的 Isomap 嵌入

##### 数字分类

让我们将分类算法应用于数字数据。就像我们之前对鸢尾花数据所做的那样，我们将数据分为训练集和测试集，并拟合一个高斯朴素贝叶斯模型：

```
In [28]: Xtrain, Xtest, ytrain, ytest = train_test_split(X, y, random_state=0)
```

```
In [29]: from sklearn.naive_bayes import GaussianNB
         model = GaussianNB()
         model.fit(Xtrain, ytrain)
         y_model = model.predict(Xtest)
```

现在我们有了模型的预测结果，我们可以通过比较测试集的真实值和预测值来评估其准确性：

```
In [30]: from sklearn.metrics import accuracy_score
         accuracy_score(ytest, y_model)
Out[30]: 0.8333333333333334
```

即使使用这个非常简单的模型，我们发现数字分类的准确率约为 83%！然而，这个单一的数字并不能告诉我们哪里出了问题。一个很好的方法是使用*混淆矩阵*，我们可以用 Scikit-Learn 计算并用 Seaborn 绘图（参见图 38-9）。

```
In [31]: from sklearn.metrics import confusion_matrix

         mat = confusion_matrix(ytest, y_model)

         sns.heatmap(mat, square=True, annot=True, cbar=False, cmap='Blues')
         plt.xlabel('predicted value')
         plt.ylabel('true value');
```

这向我们展示了错误标记的点倾向于出现在哪里：例如，这里的许多二被错误地分类为一或八。

![pdsh2 3809](img/pdsh2_3809.png)

###### 图 38-9\. 显示分类器错误分类频率的混淆矩阵

另一种获得模型特征直观认识的方法是再次绘制输入数据，并带上它们的预测标签。我们将使用绿色表示正确标签，红色表示错误标签；参见图 38-10。

```
In [32]: fig, axes = plt.subplots(10, 10, figsize=(8, 8),
                                  subplot_kw={'xticks':[], 'yticks':[]},
                                  gridspec_kw=dict(hspace=0.1, wspace=0.1))

         test_images = Xtest.reshape(-1, 8, 8)

         for i, ax in enumerate(axes.flat):
             ax.imshow(test_images[i], cmap='binary', interpolation='nearest')
             ax.text(0.05, 0.05, str(y_model[i]),
                     transform=ax.transAxes,
                     color='green' if (ytest[i] == y_model[i]) else 'red')
```

检查这部分数据可以让我们深入了解算法可能表现不佳的地方。为了超越我们 83%的分类成功率，我们可能会转向更复杂的算法，如支持向量机（参见第 43 章）、随机森林（参见第 44 章）或其他分类方法。

![pdsh2 3810](img/pdsh2_3810.png)

###### 图 38-10\. 显示正确（绿色）和错误（红色）标签的数据；此图的彩色版本请参见[在线版本](https://oreil.ly/PDSH_GitHub)

#### 总结

在本章中，我们介绍了 Scikit-Learn 数据表示和 Estimator API 的基本特征。无论使用何种类型的估计器，相同的导入/实例化/拟合/预测模式都适用。掌握了这些信息，您就可以探索 Scikit-Learn 文档，并在您的数据上尝试各种模型。

在下一章中，我们将探讨机器学习中或许最重要的主题：如何选择和验证您的模型。

^(1) 此图的全尺寸、全彩版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

^(2) 生成此图的代码可在[在线附录](https://oreil.ly/J8V6U)中找到。

^(3) 此图的全彩版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

^(4) 此图的全尺寸、全彩版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

### 第 39 章\. 超参数与模型验证

在上一章中，我们看到了应用监督机器学习模型的基本步骤：

1.  选择模型类别。

2.  选择模型超参数。

3.  将模型拟合到训练数据。

4.  使用模型预测新数据的标签。

前两部分——模型选择和超参数选择——可能是有效使用这些工具和技术最重要的部分。为了做出明智的选择，我们需要一种方法来*验证*我们的模型和超参数是否与数据匹配良好。虽然这听起来很简单，但要有效地做到这一点，必须避免一些陷阱。

#### 思考模型验证

原则上，模型验证非常简单：在选择模型及其超参数后，我们可以通过将其应用于部分训练数据，并将预测与已知值进行比较来估计其有效性。

本节将首先展示一种朴素的模型验证方法及其失败的原因，然后探讨使用留出集和交叉验证进行更稳健的模型评估。

##### 错误的模型验证方法

让我们从使用鸢尾花数据集的朴素验证方法开始，我们在上一章中见过它。我们将首先加载数据：

```
In [1]: from sklearn.datasets import load_iris
        iris = load_iris()
        X = iris.data
        y = iris.target
```

接下来，我们选择一个模型和超参数。这里我们将使用一个 *k* 近邻分类器，设置 `n_neighbors=1`。这是一个非常简单直观的模型，它表示“未知点的标签与其最近的训练点的标签相同”：

```
In [2]: from sklearn.neighbors import KNeighborsClassifier
        model = KNeighborsClassifier(n_neighbors=1)
```

然后我们训练模型，并用它来预测我们已知标签的数据的标签：

```
In [3]: model.fit(X, y)
        y_model = model.predict(X)
```

最后，我们计算正确标记点的比例：

```
In [4]: from sklearn.metrics import accuracy_score
        accuracy_score(y, y_model)
Out[4]: 1.0
```

我们看到准确度得分为 1.0，这表明我们的模型正确标记了 100%的点！但这真的在衡量预期的准确性吗？我们真的找到了一个我们期望 100%正确的模型吗？

正如您可能已经想到的，答案是否定的。事实上，这种方法存在一个根本缺陷：*它在相同的数据上训练和评估模型*。此外，这个最近邻模型是一个*基于实例*的估计器，它只是存储训练数据，并通过将新数据与这些存储的点进行比较来预测标签：除非在人为构造的情况下，否则它每次都会获得 100%的准确率！

##### 正确的模型验证方法：留出集



那么，我们能做些什么呢？要更好地评估模型的性能，可以使用所谓的*留出集*：即，我们从模型训练中保留一部分数据子集，然后使用这个留出集来检查模型的性能。这种划分可以使用 Scikit-Learn 中的 `train_test_split` 工具来完成：

```
In [5]: from sklearn.model_selection import train_test_split
        # split the data with 50% in each set
        X1, X2, y1, y2 = train_test_split(X, y, random_state=0,
                                          train_size=0.5)

        # fit the model on one set of data
        model.fit(X1, y1)

        # evaluate the model on the second set of data
        y2_model = model.predict(X2)
        accuracy_score(y2, y2_model)
Out[5]: 0.9066666666666666
```

我们在这里看到了一个更合理的结果：最近邻分类器在这个留出集上的准确率约为 90%。留出集类似于未知数据，因为模型之前没有“见过”它。

#### 通过交叉验证进行模型验证

使用留出集进行模型验证的一个缺点是，我们损失了一部分数据用于模型训练。在前面的例子中，数据集的一半没有参与模型的训练！这不是最优的，尤其是在初始训练数据集较小的情况下。

解决这个问题的一种方法是使用*交叉验证*；即，进行一系列拟合，其中数据的每个子集既用作训练集，也用作验证集。直观上看，它可能类似于图 39-1。

![pdsh2 3901](img/pdsh2_3901.png)

###### 图 39-1\. 两折交叉验证的可视化^(1)

这里我们进行两次验证试验，交替使用每一半数据作为留出集。使用之前划分的数据，我们可以这样实现：

```
In [6]: y2_model = model.fit(X1, y1).predict(X2)
        y1_model = model.fit(X2, y2).predict(X1)
        accuracy_score(y1, y1_model), accuracy_score(y2, y2_model)
Out[6]: (0.96, 0.9066666666666666)
```

得到的是两个准确率分数，我们可以将它们组合起来（例如，取平均值）以获得对全局模型性能的更好度量。这种特定形式的交叉验证是*两折交叉验证*——即，我们将数据分成两组，并依次将每组用作验证集。

我们可以扩展这个想法，使用更多的试验和更多的数据折——例如，图 39-2 展示了五折交叉验证的可视化描述。

![pdsh2 3902](img/pdsh2_3902.png)

###### 图 39-2\. 五折交叉验证的可视化^(2)

这里我们将数据分成五组，并依次使用每一组来评估模型在另外五分之四数据上的拟合情况。手动操作会相当繁琐，但我们可以使用 Scikit-Learn 的 `cross_val_score` 便捷程序来简洁地完成：

```
In [7]: from sklearn.model_selection import cross_val_score
        cross_val_score(model, X, y, cv=5)
Out[7]: array([0.96666667, 0.96666667, 0.93333333, 0.93333333, 1\.        ])
```

在不同的数据子集上重复验证，能让我们对算法的性能有更清晰的认识。

Scikit-Learn 实现了许多在特定情况下有用的交叉验证方案；这些方案通过 `model_selection` 模块中的迭代器实现。例如，我们可能希望达到折数等于数据点数的极端情况：即，在每次试验中，我们使用除一个点之外的所有点进行训练。这种类型的交叉验证称为*留一法*交叉验证，可以按如下方式使用：

```
In [8]: from sklearn.model_selection import LeaveOneOut
        scores = cross_val_score(model, X, y, cv=LeaveOneOut())
        scores
Out[8]: array([1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
               1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
               1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
               1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
               1., 1., 0., 1., 0., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 0., 1.,
               1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
               1., 1., 1., 1., 0., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
               0., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 0., 1., 1.,
               1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.])
```

因为我们有 150 个样本，所以留一法交叉验证会产生 150 次试验的分数，每个分数表示预测成功（1.0）或失败（0.0）。取这些分数的平均值可以估计错误率：

```
In [9]: scores.mean()
Out[9]: 0.96
```

其他交叉验证方案可以类似地使用。要了解 Scikit-Learn 中可用的方案，请使用 IPython 探索 `sklearn.model_selection` 子模块，或查看 Scikit-Learn 的[交叉验证文档](https://oreil.ly/rITkn)。

#### 选择最佳模型

既然我们已经探讨了验证和交叉验证的基础知识，我们将更深入地讨论模型选择和超参数选择。这些问题是机器学习实践中最重要的方面之一，但我发现这些信息在入门级机器学习教程中经常被略过。

核心重要的是以下问题：*如果我们的估计器表现不佳，我们应该如何推进？* 有几个可能的答案：

*   使用更复杂/更灵活的模型。

*   使用更简单/更不灵活的模型。

*   收集更多的训练样本。

*   收集更多数据以增加每个样本的特征。

这个问题的答案往往违反直觉。特别是，有时使用更复杂的模型会得到更差的结果，而增加更多的训练样本可能不会改善你的结果！能够确定哪些步骤将改善你的模型，是将成功的机器学习从业者与不成功的区分开来的能力。

##### 偏差-方差权衡

从根本上说，寻找“最佳模型”就是要在*偏差*和*方差*的权衡中找到一个最佳平衡点。考虑图 39-3，它展示了对同一数据集的两种回归拟合。

![pdsh2 3903](img/pdsh2_3903.png)

###### 图 39-3\. 高偏差和高方差回归模型^(3)

很明显，这两个模型都不是对数据的特别好的拟合，但它们失败的方式不同。

左边的模型试图找到一条穿过数据的直线拟合。因为在这种情况下，一条直线无法准确地分割数据，所以直线模型永远无法很好地描述这个数据集。这样的模型被称为*欠拟合*数据：即，它没有足够的灵活性来适当地解释数据中的所有特征。另一种说法是，该模型具有高偏差。

右边的模型试图用一个高阶多项式来拟合数据。这里的模型拟合有足够的灵活性，几乎可以完美地解释数据中的细微特征，但即使它非常准确地描述了训练数据，其精确形式似乎更多地反映了数据的特定噪声特性，而不是生成该数据的任何过程的内在特性。这样的模型被称为*过拟合*数据：即，它具有如此大的灵活性，以至于模型最终既解释了随机误差，也解释了底层数据分布。另一种说法是，该模型具有高方差。



换个角度来看，考虑一下如果我们使用这两个模型来预测一些新数据的*y*值会发生什么。在图 39-4 的图中，红色/较浅的点表示从训练集中省略的数据。

![pdsh2 3904](img/pdsh2_3904.png)

###### 图 39-4. 高偏差和高方差模型中的训练与验证得分^(4)

这里的得分是*R*²得分，或称[决定系数](https://oreil.ly/2AtV8)，它衡量模型相对于目标值简单均值的性能。*R*² = 1 表示完美匹配，*R*² = 0 表示模型并不比简单地取数据均值更好，而负值则意味着模型更差。从与这两个模型相关的得分中，我们可以得出一个更具普遍性的观察结果：

*   对于高偏差模型，模型在验证集上的性能与在训练集上的性能相似。

*   对于高方差模型，模型在验证集上的性能远差于在训练集上的性能。

如果我们想象我们有能力调整模型复杂度，我们预期训练得分和验证得分会如图 39-5 所示那样变化，这通常被称为*验证曲线*，我们看到以下特征：

*   训练得分在任何地方都高于验证得分。这通常是这样：模型对已见过的数据的拟合会比对未见过的数据更好。

*   对于非常低的模型复杂度（高偏差模型），训练数据拟合不足，这意味着模型对训练数据和任何先前未见过的数据都是一个较差的预测器。

*   对于非常高的模型复杂度（高方差模型），训练数据过拟合，这意味着模型对训练数据预测得很好，但对任何先前未见过的数据则失败。

*   对于某个中间值，验证曲线有一个最大值。这个复杂度水平表示偏差和方差之间的一个合适权衡。

调整模型复杂度的方法因模型而异；当我们在后面的章节中深入讨论各个模型时，我们将看到每个模型如何允许这种调整。

![pdsh2 3905](img/pdsh2_3905.png)

###### 图 39-5. 模型复杂度、训练得分和验证得分之间关系的示意图^(5)

##### Scikit-Learn 中的验证曲线

让我们看一个使用交叉验证来计算一类模型的验证曲线的例子。这里我们将使用一个*多项式回归*模型，这是一个广义线性模型，其中多项式的次数是一个可调参数。例如，一次多项式将一条直线拟合到数据；对于模型参数*a*和*b*：

*y* = *a**x* + *b*

三次多项式将一条三次曲线拟合到数据；对于模型参数*a*, *b*, *c*, *d*：

*y* = *a**x*³ + *b**x*² + *c**x* + *d*

我们可以将其推广到任意数量的多项式特征。在 Scikit-Learn 中，我们可以使用线性回归分类器结合多项式预处理器来实现这一点。我们将使用一个*管道*将这些操作串联起来（我们将在第 40 章中更全面地讨论多项式特征和管道）：

```
In [10]: from sklearn.preprocessing import PolynomialFeatures
         from sklearn.linear_model import LinearRegression
         from sklearn.pipeline import make_pipeline

         def PolynomialRegression(degree=2, **kwargs):
             return make_pipeline(PolynomialFeatures(degree),
                                  LinearRegression(**kwargs))
```

现在让我们创建一些数据来拟合我们的模型：

```
In [11]: import numpy as np

         def make_data(N, err=1.0, rseed=1):
             # randomly sample the data
             rng = np.random.RandomState(rseed)
             X = rng.rand(N, 1) ** 2
             y = 10 - 1\. / (X.ravel() + 0.1)
             if err > 0:
                 y += err * rng.randn(N)
             return X, y

         X, y = make_data(40)
```

我们现在可以可视化我们的数据，以及几个不同次数的多项式拟合（见图 39-6）。

```
In [12]: %matplotlib inline
         import matplotlib.pyplot as plt
         plt.style.use('seaborn-whitegrid')

         X_test = np.linspace(-0.1, 1.1, 500)[:, None]

         plt.scatter(X.ravel(), y, color='black')
         axis = plt.axis()
         for degree in [1, 3, 5]:
             y_test = PolynomialRegression(degree).fit(X, y).predict(X_test)
             plt.plot(X_test.ravel(), y_test, label='degree={0}'.format(degree))
         plt.xlim(-0.1, 1.0)
         plt.ylim(-2, 12)
         plt.legend(loc='best');
```

在这种情况下，控制模型复杂度的旋钮是多项式的次数，它可以是任何非负整数。一个需要回答的有用问题是：什么次数的多项式能在偏差（欠拟合）和方差（过拟合）之间提供合适的权衡？

![pdsh2 3906](img/pdsh2_3906.png)

###### 图 39-6. 三种不同的多项式模型拟合到一个数据集^(6)

我们可以通过可视化这个特定数据和模型的验证曲线来取得进展；这可以使用 Scikit-Learn 提供的`validation_curve`便捷例程轻松完成。给定一个模型、数据、参数名称和一个探索范围，此函数将自动计算该范围内的训练得分和验证得分（见图 39-7）。

```
In [13]: from sklearn.model_selection import validation_curve
         degree = np.arange(0, 21)
         train_score, val_score = validation_curve(
             PolynomialRegression(), X, y,
             param_name='polynomialfeatures__degree',
             param_range=degree, cv=7)

         plt.plot(degree, np.median(train_score, 1),
                  color='blue', label='training score')
         plt.plot(degree, np.median(val_score, 1),
                  color='red', label='validation score')
         plt.legend(loc='best')
         plt.ylim(0, 1)
         plt.xlabel('degree')
         plt.ylabel('score');
```

![pdsh2 3907](img/pdsh2_3907.png)

###### 图 39-7. 图 39-9 中数据的验证曲线

这精确地展示了我们预期的定性行为：训练得分在任何地方都高于验证得分，训练得分随着模型复杂度的增加而单调提高，而验证得分在模型变得过拟合之前达到最大值后下降。

从验证曲线中，我们可以确定偏差和方差之间的最佳权衡是在三次多项式时找到的。我们可以如下计算并显示这个拟合在原始数据上的情况（见图 39-8）。

```
In [14]: plt.scatter(X.ravel(), y)
         lim = plt.axis()
         y_test = PolynomialRegression(3).fit(X, y).predict(X_test)
         plt.plot(X_test.ravel(), y_test);
         plt.axis(lim);
```

![pdsh2 3908](img/pdsh2_3908.png)

###### 图 39-8. 图 39-6 中数据的交叉验证最优模型

请注意，找到这个最优模型实际上并不需要我们计算训练得分，但检查训练得分和验证得分之间的关系可以让我们对模型的性能有有用的洞察。

#### 学习曲线



模型复杂度的一个重要方面是，最优模型通常取决于训练数据的规模。例如，让我们生成一个包含五倍数据点的新数据集（参见图 39-9）。

```
In [15]: X2, y2 = make_data(200)
         plt.scatter(X2.ravel(), y2);
```

![pdsh2 3909](img/pdsh2_3909.png)

###### 图 39-9\. 用于演示学习曲线的数据

现在，让我们复制前面的代码，为这个更大的数据集绘制验证曲线；为了参考，我们也将之前的结果叠加绘制（参见图 39-10）。

```
In [16]: degree = np.arange(21)
         train_score2, val_score2 = validation_curve(
             PolynomialRegression(), X2, y2,
             param_name='polynomialfeatures__degree',
             param_range=degree, cv=7)

         plt.plot(degree, np.median(train_score2, 1),
                  color='blue', label='training score')
         plt.plot(degree, np.median(val_score2, 1),
                  color='red', label='validation score')
         plt.plot(degree, np.median(train_score, 1),
                  color='blue', alpha=0.3, linestyle='dashed')
         plt.plot(degree, np.median(val_score, 1),
                  color='red', alpha=0.3, linestyle='dashed')
         plt.legend(loc='lower center')
         plt.ylim(0, 1)
         plt.xlabel('degree')
         plt.ylabel('score');
```

实线显示了新结果，而较浅的虚线显示了之前较小数据集上的结果。从验证曲线可以清楚地看出，更大的数据集可以支持一个复杂得多的模型：这里的峰值可能在 6 次左右，但即使是 20 次模型也没有严重过拟合数据——验证分数和训练分数仍然非常接近。

![pdsh2 3910](img/pdsh2_3910.png)

###### 图 39-10\. 多项式模型拟合图 39-9 中数据的学习曲线^(7)

因此，验证曲线的行为不仅取决于一个，而是两个重要输入：模型复杂度和训练点数。我们可以通过探索模型行为作为训练点数的函数来获得进一步的洞察，这可以通过使用越来越大的数据子集来拟合模型来实现。训练/验证分数相对于训练集大小的图有时被称为*学习曲线*。

我们期望从学习曲线中看到的一般行为是：

*   一个给定复杂度的模型会*过拟合*一个小数据集：这意味着训练分数会相对较高，而验证分数会相对较低。

*   一个给定复杂度的模型会*欠拟合*一个大数据集：这意味着训练分数会下降，但验证分数会上升。

*   一个模型永远不会（除非偶然）在验证集上给出比训练集更好的分数：这意味着曲线应该越来越接近，但永远不会相交。

考虑到这些特征，我们期望学习曲线在定性上看起来像图 39-11 所示的那样。

![pdsh2 3911](img/pdsh2_3911.png)

###### 图 39-11\. 展示学习曲线典型解释的示意图^(8)

学习曲线的显著特征是随着训练样本数量的增加而收敛到一个特定的分数。特别是，一旦你有足够的点使得某个特定模型收敛，*添加更多训练数据将不会对你有所帮助！*在这种情况下，提高模型性能的唯一方法是使用另一个（通常更复杂的）模型。

Scikit-Learn 提供了一个方便的工具来从你的模型计算此类学习曲线；这里我们将为我们的原始数据集计算一个学习曲线，分别使用二阶多项式模型和九阶多项式（参见图 39-12）。

```
In [17]: from sklearn.model_selection import learning_curve

         fig, ax = plt.subplots(1, 2, figsize=(16, 6))
         fig.subplots_adjust(left=0.0625, right=0.95, wspace=0.1)

         for i, degree in enumerate([2, 9]):
             N, train_lc, val_lc = learning_curve(
                 PolynomialRegression(degree), X, y, cv=7,
                 train_sizes=np.linspace(0.3, 1, 25))

             ax[i].plot(N, np.mean(train_lc, 1),
                        color='blue', label='training score')
             ax[i].plot(N, np.mean(val_lc, 1),
                        color='red', label='validation score')
             ax[i].hlines(np.mean([train_lc[-1], val_lc[-1]]), N[0],
                          N[-1], color='gray', linestyle='dashed')

             ax[i].set_ylim(0, 1)
             ax[i].set_xlim(N[0], N[-1])
             ax[i].set_xlabel('training size')
             ax[i].set_ylabel('score')
             ax[i].set_title('degree = {0}'.format(degree), size=14)
             ax[i].legend(loc='best')
```

![pdsh2 3912](img/pdsh2_3912.png)

###### 图 39-12\. 低复杂度模型（左）和高复杂度模型（右）的学习曲线^(9)

这是一个有价值的诊断工具，因为它以可视化的方式展示了我们的模型如何响应不断增加的训练数据。特别是，当学习曲线已经收敛时（即训练曲线和验证曲线已经彼此接近），*添加更多训练数据将不会显著改善拟合！*这种情况在左侧面板中可以看到，即 2 次模型的学习曲线。

提高收敛分数的唯一方法是使用不同的（通常更复杂的）模型。我们在右侧面板中看到了这一点：通过转向一个复杂得多的模型，我们提高了收敛分数（由虚线表示），但代价是更高的模型方差（由训练分数和验证分数之间的差异表示）。如果我们添加更多的数据点，更复杂模型的学习曲线最终也会收敛。

为你特定选择的模型和数据集绘制学习曲线，可以帮助你做出关于如何改进分析的此类决策。

实线显示了新结果，而较浅的虚线显示了之前较小数据集上的结果。从验证曲线可以清楚地看出，更大的数据集可以支持一个复杂得多的模型：这里的峰值可能在 6 次左右，但即使是 20 次模型也没有严重过拟合数据——验证分数和训练分数仍然非常接近。

#### 实践中的验证：网格搜索

前面的讨论旨在让你对偏差和方差之间的权衡，以及它对模型复杂度和训练集大小的依赖性有一些直观的理解。在实践中，模型通常有不止一个旋钮可以调节，这意味着验证曲线和学习曲线的图从线变成了多维曲面。在这些情况下，这种可视化很困难，我们宁愿直接找到使验证分数最大化的特定模型。

Scikit-Learn 提供了一些工具来使这种搜索更加方便：这里我们将考虑使用网格搜索来找到最优的多项式模型。我们将探索一个二维的模型特征网格，即多项式次数和告诉我们是否拟合截距的标志。这可以使用 Scikit-Learn 的 `GridSearchCV` 元估计器来设置：



```
In [18]: from sklearn.model_selection import GridSearchCV

         param_grid = {'polynomialfeatures__degree': np.arange(21),
                       'linearregression__fit_intercept': [True, False]}

         grid = GridSearchCV(PolynomialRegression(), param_grid, cv=7)
```

请注意，与普通估计器一样，此时尚未将模型应用于任何数据。调用 `fit` 方法将在每个网格点上拟合模型，并在此过程中记录分数：

```
In [19]: grid.fit(X, y);
```

模型拟合完成后，我们可以按如下方式获取最佳参数：

```
In [20]: grid.best_params_
Out[20]: {'linearregression__fit_intercept': False, 'polynomialfeatures__degree': 4}
```

最后，如果需要，我们可以使用最佳模型，并利用之前的代码展示其对数据的拟合情况（参见图 39-13）。

```
In [21]: model = grid.best_estimator_

         plt.scatter(X.ravel(), y)
         lim = plt.axis()
         y_test = model.fit(X, y).predict(X_test)
         plt.plot(X_test.ravel(), y_test);
         plt.axis(lim);
```

![pdsh2 3913](img/pdsh2_3913.png)

###### 图 39-13\. 通过自动网格搜索确定的最佳拟合模型

`GridSearchCV` 的其他选项包括指定自定义评分函数、并行化计算、进行随机搜索等。更多信息，请参阅第 49 章和第 50 章的示例，或参考 Scikit-Learn 的[网格搜索文档](https://oreil.ly/xft8j)。

#### 总结

在本章中，我们开始探讨模型验证和超参数优化的概念，重点关注偏差-方差权衡的直观方面，以及它在将模型拟合到数据时如何发挥作用。我们特别发现，在调整参数以避免更复杂/灵活模型过拟合时，使用验证集或交叉验证方法至关重要。

在后续章节中，我们将讨论特别有用的模型的细节、这些模型可用的调整方法，以及这些自由参数如何影响模型复杂性。在继续阅读和学习这些机器学习方法时，请牢记本章的经验教训！

^(1) 生成此图的代码可在[在线附录](https://oreil.ly/jv0wb)中找到。

^(2) 生成此图的代码可在[在线附录](https://oreil.ly/2BP2o)中找到。

^(3) 生成此图的代码可在[在线附录](https://oreil.ly/j9G96)中找到。

^(4) 生成此图的代码可在[在线附录](https://oreil.ly/YfwRC)中找到。

^(5) 生成此图的代码可在[在线附录](https://oreil.ly/4AK15)中找到。

^(6) 此图的全彩版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

^(7) 此图的全彩版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

^(8) 生成此图的代码可在[在线附录](https://oreil.ly/omZ1c)中找到。

^(9) 此图的全尺寸版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

### 第 40 章\. 特征工程

前面的章节概述了机器学习的基本思想，但到目前为止的所有示例都假设你拥有整洁的、`[n_samples, n_features]` 格式的数值数据。在现实世界中，数据很少以这种形式出现。考虑到这一点，在实践中使用机器学习的一个更重要的步骤是*特征工程*：即利用你拥有的关于问题的任何信息，并将其转换为可用于构建特征矩阵的数字。

在本章中，我们将介绍特征工程任务的一些常见示例：我们将探讨用于表示分类数据、文本和图像的特征。此外，我们将讨论用于增加模型复杂性的派生特征以及缺失数据的填充。这个过程通常被称为向量化，因为它涉及将任意数据转换为行为良好的向量。

#### 分类特征

一种常见的非数值数据类型是*分类*数据。例如，假设你正在探索一些关于房价的数据，除了“价格”和“房间数”等数值特征外，你还有“街区”信息。例如，你的数据可能如下所示：

```
In [1]: data = [
            {'price': 850000, 'rooms': 4, 'neighborhood': 'Queen Anne'},
            {'price': 700000, 'rooms': 3, 'neighborhood': 'Fremont'},
            {'price': 650000, 'rooms': 3, 'neighborhood': 'Wallingford'},
            {'price': 600000, 'rooms': 2, 'neighborhood': 'Fremont'}
        ]
```

你可能会想用直接的数值映射来编码这些数据：

```
In [2]: {'Queen Anne': 1, 'Fremont': 2, 'Wallingford': 3};
```

但事实证明，这在 Scikit-Learn 中通常不是一个有用的方法。该包的模型基于一个基本假设，即数值特征反映代数量，因此这样的映射将意味着，例如，*Queen Anne < Fremont < Wallingford*，甚至 *Wallingford–Queen Anne = Fremont*，这（抛开小众的人口统计学笑话不谈）没有太大意义。

在这种情况下，一种经过验证的技术是使用*独热编码*，它有效地创建额外的列，用 1 或 0 分别表示某个类别的存在或不存在。当你的数据以字典列表的形式呈现时，Scikit-Learn 的 `DictVectorizer` 会为你完成这项工作：

```
In [3]: from sklearn.feature_extraction import DictVectorizer
        vec = DictVectorizer(sparse=False, dtype=int)
        vec.fit_transform(data)
Out[3]: array([[     0,      1,      0, 850000,      4],
               [     1,      0,      0, 700000,      3],
               [     0,      0,      1, 650000,      3],
               [     1,      0,      0, 600000,      2]])
```

请注意，`neighborhood` 列已被扩展为三个独立的列，分别代表三个街区标签，并且每行在其关联的街区列中都有一个 1。通过这种方式对分类特征进行编码后，你就可以像往常一样继续拟合 Scikit-Learn 模型。

要查看每列的含义，你可以检查特征名称：

```
In [4]: vec.get_feature_names_out()
Out[4]: array(['neighborhood=Fremont', 'neighborhood=Queen Anne',
               'neighborhood=Wallingford', 'price', 'rooms'], dtype=object)
```

这种方法有一个明显的缺点：如果你的类别有许多可能的值，这可能会*极大地*增加数据集的大小。然而，由于编码后的数据大部分是零，稀疏输出可能是一个非常高效的解决方案：

```
In [5]: vec = DictVectorizer(sparse=True, dtype=int)
        vec.fit_transform(data)
Out[5]: <4x5 sparse matrix of type '<class 'numpy.int64'>'
                with 12 stored elements in Compressed Sparse Row format>
```

几乎所有的 Scikit-Learn 估计器在拟合和评估模型时都接受这种稀疏输入。Scikit-Learn 包含的另外两个支持此类编码的工具是 `sklearn.preprocessing.OneHotEncoder` 和 `sklearn​.fea⁠ture_​extraction.FeatureHasher`。

#### 文本特征



特征工程中另一个常见的需求是将文本转换为一组具有代表性的数值。例如，大多数社交媒体数据的自动挖掘都依赖于某种将文本编码为数字的形式。编码这类数据最简单的方法之一是*词频统计*：你取每段文本，统计其中每个单词出现的次数，并将结果放入一个表格中。

例如，考虑以下三个短语的集合：

```
In [6]: sample = ['problem of evil',
                  'evil queen',
                  'horizon problem']
```

对于基于词频统计的数据向量化，我们可以构建代表单词“problem”、“of”、“evil”等的单独列。虽然对于这个简单的例子，手动完成是可能的，但使用 Scikit-Learn 的`CountVectorizer`可以避免这种繁琐的工作：

```
In [7]: from sklearn.feature_extraction.text import CountVectorizer

        vec = CountVectorizer()
        X = vec.fit_transform(sample)
        X
Out[7]: <3x5 sparse matrix of type '<class 'numpy.int64'>'
                with 7 stored elements in Compressed Sparse Row format>
```

结果是一个稀疏矩阵，记录了每个单词出现的次数；如果我们将其转换为带有标签列的`DataFrame`，会更容易检查：

```
In [8]: import pandas as pd
        pd.DataFrame(X.toarray(), columns=vec.get_feature_names_out())
Out[8]:    evil  horizon  of  problem  queen
        0     1        0   1        1      0
        1     1        0   0        0      1
        2     0        1   0        1      0
```

然而，使用简单的原始词频统计存在一些问题：它可能导致特征对出现频率非常高的单词赋予过高的权重，这在某些分类算法中可能不是最优的。解决这个问题的一种方法称为*词频-逆文档频率*（*TF-IDF*），它根据单词在文档中出现的频率来加权词频。计算这些特征的语法与前面的示例类似：

实线显示了新的结果，而较浅的虚线显示了之前较小数据集上的结果。从验证曲线可以清楚地看出，更大的数据集可以支持更复杂的模型：这里的峰值可能在 6 次左右，但即使是 20 次模型也没有严重过拟合数据——验证分数和训练分数仍然非常接近。

```
In [9]: from sklearn.feature_extraction.text import TfidfVectorizer
        vec = TfidfVectorizer()
        X = vec.fit_transform(sample)
        pd.DataFrame(X.toarray(), columns=vec.get_feature_names_out())
Out[9]:        evil   horizon        of   problem     queen
        0  0.517856  0.000000  0.680919  0.517856  0.000000
        1  0.605349  0.000000  0.000000  0.000000  0.795961
        2  0.000000  0.795961  0.000000  0.605349  0.000000
```

有关在分类问题中使用 TF-IDF 的示例，请参见第 41 章。

#### 图像特征

另一个常见的需求是为机器学习分析适当地编码图像。最简单的方法是我们在第 38 章中用于数字数据的方法：直接使用像素值本身。但根据应用程序的不同，这种方法可能不是最优的。

图像特征提取技术的全面总结远远超出了本章的范围，但你可以在[Scikit-Image 项目](http://scikit-image.org)中找到许多标准方法的优秀实现。有关结合使用 Scikit-Learn 和 Scikit-Image 的示例，请参见第 50 章。

#### 派生特征

另一种有用的特征类型是从某些输入特征数学派生出来的。我们在第 39 章中构造*多项式特征*时看到了一个例子。我们看到，我们可以通过转换输入，而不是改变模型，将线性回归转换为多项式回归！

例如，这些数据显然无法用一条直线很好地描述（参见图 40-1）：

```
In [10]: %matplotlib inline
         import numpy as np
         import matplotlib.pyplot as plt

         x = np.array([1, 2, 3, 4, 5])
         y = np.array([4, 2, 1, 3, 7])
         plt.scatter(x, y);
```

![pdsh2 4001](img/pdsh2_4001.png)

###### 图 40-1\. 无法用直线很好描述的数据

我们仍然可以使用`LinearRegression`拟合一条直线并获得最优结果，如图 40-2 所示：

```
In [11]: from sklearn.linear_model import LinearRegression
         X = x[:, np.newaxis]
         model = LinearRegression().fit(X, y)
         yfit = model.predict(X)
         plt.scatter(x, y)
         plt.plot(x, yfit);
```

![pdsh2 4002](img/pdsh2_4002.png)

###### 图 40-2\. 拟合效果不佳的直线

但很明显，我们需要一个更复杂的模型来描述*x*和*y*之间的关系。

一种方法是转换数据，添加额外的特征列以增加模型的灵活性。例如，我们可以通过以下方式向数据添加多项式特征：

```
In [12]: from sklearn.preprocessing import PolynomialFeatures
         poly = PolynomialFeatures(degree=3, include_bias=False)
         X2 = poly.fit_transform(X)
         print(X2)
Out[12]: [[  1\.   1\.   1.]
          [  2\.   4\.   8.]
          [  3\.   9\.  27.]
          [  4\.  16\.  64.]
          [  5\.  25\. 125.]]
```

派生的特征矩阵有一列代表*x*，第二列代表*x*²，第三列代表*x*³。在这个扩展的输入上计算线性回归，可以得到与数据更接近的拟合，如图 40-3 所示：

```
In [13]: model = LinearRegression().fit(X2, y)
         yfit = model.predict(X2)
         plt.scatter(x, y)
         plt.plot(x, yfit);
```

![pdsh2 4003](img/pdsh2_4003.png)

###### 图 40-3\. 对从数据派生的多项式特征进行的线性拟合

这种通过转换输入而不是改变模型来改进模型的思想，是许多更强大的机器学习方法的基础。我们将在第 42 章中*基函数回归*的背景下进一步探讨这个想法。更一般地说，这是通向称为*核方法*的强大技术集合的一条动机路径，我们将在第 43 章中探讨。

#### 缺失数据的插补

特征工程中另一个常见的需求是处理缺失数据。我们在第 16 章中讨论了`DataFrame`对象中缺失数据的处理，并看到`NaN`通常用于标记缺失值。例如，我们可能有一个如下所示的数据集：

```
In [14]: from numpy import nan
         X = np.array([[ nan, 0,   3  ],
                       [ 3,   7,   9  ],
                       [ 3,   5,   2  ],
                       [ 4,   nan, 6  ],
                       [ 8,   8,   1  ]])
         y = np.array([14, 16, -1,  8, -5])
```

当将典型的机器学习模型应用于此类数据时，我们需要首先用一些适当的填充值替换缺失值。这被称为缺失值的*插补*，策略范围从简单（例如，用列的平均值替换缺失值）到复杂（例如，使用矩阵补全或稳健模型来处理此类数据）。



复杂的方法往往非常特定于应用场景，我们在此不深入探讨。对于使用均值、中位数或最频繁值进行基线填充的方法，Scikit-Learn 提供了 `SimpleImputer` 类：

```
In [15]: from sklearn.impute import SimpleImputer
         imp = SimpleImputer(strategy='mean')
         X2 = imp.fit_transform(X)
         X2
Out[15]: array([[4.5, 0\. , 3\. ],
                [3\. , 7\. , 9\. ],
                [3\. , 5\. , 2\. ],
                [4\. , 5\. , 6\. ],
                [8\. , 8\. , 1\. ]])
```

我们看到，在结果数据中，两个缺失值已被替换为该列其余值的均值。然后，这些填充后的数据可以直接输入到例如 `LinearRegression` 估计器中：

```
In [16]: model = LinearRegression().fit(X2, y)
         model.predict(X2)
Out[16]: array([13.14869292, 14.3784627 , -1.15539732, 10.96606197, -5.33782027])
```

##### 特征管道

使用上述任何示例，手动进行转换很快就会变得繁琐，特别是如果你希望将多个步骤串联起来。例如，我们可能想要一个类似这样的处理管道：

1.  使用均值填充缺失值。

2.  将特征转换为二次项。

3.  拟合线性回归模型。

为了简化这类处理管道，Scikit-Learn 提供了一个 `Pipeline` 对象，可以按如下方式使用：

```
In [17]: from sklearn.pipeline import make_pipeline

         model = make_pipeline(SimpleImputer(strategy='mean'),
                               PolynomialFeatures(degree=2),
                               LinearRegression())
```

这个管道看起来和行为都像一个标准的 Scikit-Learn 对象，并将对任何输入数据应用所有指定的步骤：

```
In [18]: model.fit(X, y)  # X with missing values, from above
         print(y)
         print(model.predict(X))
Out[18]: [14 16 -1  8 -5]
         [14\. 16\. -1\.  8\. -5.]
```

模型的所有步骤都自动应用。请注意，为了简单起见，在此演示中我们将模型应用于它训练过的数据；这就是为什么它能够完美预测结果（有关进一步讨论，请参阅第 39 章）。

有关 Scikit-Learn 管道实际应用的一些示例，请参阅下一章关于朴素贝叶斯分类的内容，以及第 42 章和第 43 章。

### 第 41 章. 深入：朴素贝叶斯分类

前四章概述了机器学习的概念。在第 V 部分的其余部分，我们将首先仔细研究四种监督学习算法，然后是四种无监督学习算法。我们从这里开始介绍我们的第一种监督方法：朴素贝叶斯分类。

朴素贝叶斯模型是一组非常快速且简单的分类算法，通常适用于非常高维的数据集。由于它们速度极快且可调参数很少，最终成为分类问题中快速而粗略的基线方法。本章将提供朴素贝叶斯分类器工作原理的直观解释，随后是在一些数据集上应用的几个示例。

#### 贝叶斯分类

朴素贝叶斯分类器建立在贝叶斯分类方法之上。这些方法依赖于贝叶斯定理，这是一个描述统计量条件概率关系的方程。在贝叶斯分类中，我们感兴趣的是在给定一些观测特征的情况下，找到标签 *L* 的概率，我们可以将其写为 *P*(*L*                                  |                                  *f**e**a**t**u**r**e**s*)。贝叶斯定理告诉我们如何用我们可以更直接计算的量来表示这个概率：

$$P\left( L\mspace{600mu} \middle| \mspace{600mu}{features} \right) = \frac{P\left( {features}\mspace{600mu} \middle| \mspace{600mu} L \right)P(L)}{P({features})}$$

如果我们试图在两个标签之间做出决定——我们称它们为 *L*[1] 和 *L*[2]——那么做出这个决定的一种方法是计算每个标签的后验概率之比：

$$\frac{P\left( L_{1}\mspace{600mu} \middle| \mspace{600mu}{features} \right)}{P\left( L_{2}\mspace{600mu} \middle| \mspace{600mu}{features} \right)} = \frac{P\left( {features}\mspace{600mu} \middle| \mspace{600mu} L_{1} \right)}{P\left( {features}\mspace{600mu} \middle| \mspace{600mu} L_{2} \right)}\frac{P\left( L_{1} \right)}{P\left( L_{2} \right)}$$

我们现在需要的是一些模型，通过它我们可以计算每个标签的 *P*(*f**e**a**t**u**r**e**s*                                  |                                  *L*[*i*])。这样的模型被称为*生成模型*，因为它指定了生成数据的假设随机过程。为每个标签指定这个生成模型是训练此类贝叶斯分类器的主要部分。这种训练步骤的通用版本是一项非常困难的任务，但我们可以通过对模型形式做出一些简化假设来使其变得简单。

这就是“朴素贝叶斯”中“朴素”的由来：如果我们对每个标签的生成模型做出非常朴素的假设，我们就可以找到每个类的生成模型的粗略近似，然后继续进行贝叶斯分类。不同类型的朴素贝叶斯分类器依赖于对数据的不同朴素假设，我们将在以下部分中研究其中的一些。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
        import seaborn as sns
        plt.style.use('seaborn-whitegrid')
```

#### 高斯朴素贝叶斯

也许最容易理解的朴素贝叶斯分类器是高斯朴素贝叶斯。对于这个分类器，假设是*每个标签的数据来自一个简单的高斯分布*。想象一下我们有以下数据，如图 41-1 所示：

```
In [2]: from sklearn.datasets import make_blobs
        X, y = make_blobs(100, 2, centers=2, random_state=2, cluster_std=1.5)
        plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='RdBu');
```

![pdsh2 4101](img/pdsh2_4101.png)

###### 图 41-1. 用于高斯朴素贝叶斯分类的数据^(1)

最简单的高斯模型是假设数据由一个高斯分布描述，且维度之间没有协方差。这个模型可以通过计算每个标签内点的均值和标准差来拟合，这就是定义这样一个分布所需的全部。这种朴素高斯假设的结果如图 41-2 所示。

![pdsh2 4102](img/pdsh2_4102.png)

###### 图 41-2. 高斯朴素贝叶斯模型的可视化^(2)

这里的椭圆代表每个标签的高斯生成模型，越靠近椭圆中心概率越大。有了每个类的这个生成模型，我们就有了一个简单的方案来计算任何数据点的似然度 *P*(*f**e**a**t**u**r**e**s*                                  |                                  *L*[1])，因此我们可以快速计算后验比并确定给定点最可能的标签。

这个过程在 Scikit-Learn 的 `sklearn.naive_bayes.GaussianNB` 估计器中实现：

```
In [3]: from sklearn.naive_bayes import GaussianNB
        model = GaussianNB()
        model.fit(X, y);
```

让我们生成一些新数据并预测标签：



#### 多项式朴素贝叶斯

刚才描述的高斯假设绝不是唯一可用于指定每个标签生成分布的简单假设。另一个有用的示例是多项式朴素贝叶斯，其中假设特征是从简单的多项式分布生成的。多项式分布描述了在多个类别中观察到计数的概率，因此多项式朴素贝叶斯最适合表示计数或计数率的特征。

其思想与之前完全相同，只是我们不再用最佳拟合高斯分布来建模数据分布，而是用最佳拟合多项式分布来建模。

##### 示例：文本分类

多项式朴素贝叶斯常用于文本分类，其中特征与待分类文档中的单词计数或频率相关。我们在第 40 章中讨论了从文本中提取此类特征；这里我们将使用 Scikit-Learn 提供的 20 Newsgroups 语料库中的稀疏单词计数特征，来展示如何将这些短文档分类到不同类别中。

让我们下载数据并查看目标名称：

```
In [7]: from sklearn.datasets import fetch_20newsgroups

        data = fetch_20newsgroups()
        data.target_names
Out[7]: ['alt.atheism',
         'comp.graphics',
         'comp.os.ms-windows.misc',
         'comp.sys.ibm.pc.hardware',
         'comp.sys.mac.hardware',
         'comp.windows.x',
         'misc.forsale',
         'rec.autos',
         'rec.motorcycles',
         'rec.sport.baseball',
         'rec.sport.hockey',
         'sci.crypt',
         'sci.electronics',
         'sci.med',
         'sci.space',
         'soc.religion.christian',
         'talk.politics.guns',
         'talk.politics.mideast',
         'talk.politics.misc',
         'talk.religion.misc']
```

为简单起见，我们将只选择其中几个类别，并下载训练集和测试集：

```
In [8]: categories = ['talk.religion.misc', 'soc.religion.christian',
                      'sci.space', 'comp.graphics']
        train = fetch_20newsgroups(subset='train', categories=categories)
        test = fetch_20newsgroups(subset='test', categories=categories)
```

以下是数据中的一个代表性条目：

```
In [9]: print(train.data[5][48:])
Out[9]: Subject: Federal Hearing
        Originator: dmcgee@uluhe
        Organization: School of Ocean and Earth Science and Technology
        Distribution: usa
        Lines: 10

        Fact or rumor....?  Madalyn Murray O'Hare an atheist who eliminated the
        use of the bible reading and prayer in public schools 15 years ago is now
        going to appear before the FCC with a petition to stop the reading of the
        Gospel on the airways of America.  And she is also campaigning to remove
        Christmas programs, songs, etc from the public schools.  If it is true
        then mail to Federal Communications Commission 1919 H Street Washington DC
        20054 expressing your opposition to her request.  Reference Petition number

        2493.
```

为了将此数据用于机器学习，我们需要能够将每个字符串的内容转换为数字向量。为此，我们将使用 TF-IDF 向量化器（在第 40 章中介绍），并创建一个将其与多项式朴素贝叶斯分类器连接的管道：

```
In [10]: from sklearn.feature_extraction.text import TfidfVectorizer
         from sklearn.naive_bayes import MultinomialNB
         from sklearn.pipeline import make_pipeline

         model = make_pipeline(TfidfVectorizer(), MultinomialNB())
```

通过这个管道，我们可以将模型应用于训练数据，并预测测试数据的标签：

```
In [11]: model.fit(train.data, train.target)
         labels = model.predict(test.data)
```

现在我们已经预测了测试数据的标签，可以评估它们以了解估计器的性能。例如，让我们看看测试数据真实标签与预测标签之间的混淆矩阵（参见图 41-4）。

```
In [12]: from sklearn.metrics import confusion_matrix
         mat = confusion_matrix(test.target, labels)
         sns.heatmap(mat.T, square=True, annot=True, fmt='d', cbar=False,
                     xticklabels=train.target_names, yticklabels=train.target_names,
                     cmap='Blues')
         plt.xlabel('true label')
         plt.ylabel('predicted label');
```

显然，即使这个非常简单的分类器也能成功区分太空讨论和计算机讨论，但它在宗教讨论和基督教讨论之间会感到困惑。这或许是可以预料的！

这里很酷的是，我们现在有了工具来确定*任何*字符串的类别，使用这个管道的`predict`方法。这是一个返回单个字符串预测的实用函数：

```
In [13]: def predict_category(s, train=train, model=model):
             pred = model.predict([s])
             return train.target_names[pred[0]]
```

让我们试试看：

```
In [14]: predict_category('sending a payload to the ISS')
Out[14]: 'sci.space'
```

```
In [15]: predict_category('discussing the existence of God')
Out[15]: 'soc.religion.christian'
```

```
In [16]: predict_category('determining the screen resolution')
Out[16]: 'comp.graphics'
```

![pdsh2 4104](img/pdsh2_4104.png)

###### 图 41-4\. 多项式朴素贝叶斯文本分类器的混淆矩阵

请记住，这不过是字符串中每个单词（加权）频率的简单概率模型；然而，结果是惊人的。即使是一个非常朴素的算法，当被仔细使用并在大量高维数据上训练时，也可以非常有效。

#### 何时使用朴素贝叶斯




由于朴素贝叶斯分类器对数据做出了如此严格的假设，它们通常不会像更复杂的模型那样表现良好。话虽如此，它们有几个优点：

*   训练和预测速度都很快。

*   提供直接的概率预测。

*   通常易于解释。

*   可调参数很少（如果有的话）。

这些优点意味着朴素贝叶斯分类器通常是一个很好的初始基线分类选择。如果它表现得当，那么恭喜你：你为你的问题找到了一个非常快速、非常易于解释的分类器。如果它表现不佳，那么你可以开始探索更复杂的模型，并对其应有的表现水平有一些基线知识。

朴素贝叶斯分类器在以下情况下往往表现得特别好：

*   当朴素假设确实与数据匹配时（在实践中非常罕见）

*   对于类别区分度非常高的情况，此时模型复杂度不太重要

*   对于非常高维的数据，此时模型复杂度不太重要

最后两点看似不同，但实际上相关：随着数据集维度的增长，任何两个点被发现彼此接近的可能性大大降低（毕竟，它们必须在*每一个维度*上都接近，整体才会接近）。这意味着，假设新维度确实增加了信息，高维中的聚类平均而言比低维中的聚类更分离。因此，像这里讨论的简单分类器，随着维度的增长，往往表现得与更复杂的分类器一样好或更好：一旦你有足够的数据，即使是一个简单的模型也可以非常强大。

^(1) 本图的全彩版本可在 [GitHub](https://oreil.ly/PDSH_GitHub) 上找到。

^(2) 生成此图的代码可在[在线附录](https://oreil.ly/o0ENq)中找到。

### 第 42 章 深入探讨：线性回归

正如朴素贝叶斯（在第 41 章中讨论）是分类任务的一个良好起点一样，线性回归模型是回归任务的一个良好起点。这类模型很受欢迎，因为它们可以快速拟合且易于解释。你已经熟悉最简单的线性回归模型形式（即，将一条直线拟合到二维数据），但这些模型可以扩展以建模更复杂的数据行为。

在本章中，我们将首先快速回顾这个著名问题背后的数学原理，然后看看如何将线性模型推广以解释数据中更复杂的模式。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

#### 简单线性回归

我们将从最熟悉的线性回归开始，即用一条直线拟合数据。直线拟合是一种形式如下的模型：

*y* = *a**x* + *b*

其中 *a* 通常称为*斜率*，*b* 通常称为*截距*。

考虑以下数据，这些数据散布在一条斜率为 2、截距为-5 的直线周围（参见图 42-1）。

```
In [2]: rng = np.random.RandomState(1)
        x = 10 * rng.rand(50)
        y = 2 * x - 5 + rng.randn(50)
        plt.scatter(x, y);
```

![pdsh2 4201](img/pdsh2_4201.png)

###### 图 42-1. 线性回归的数据

我们可以使用 Scikit-Learn 的`LinearRegression`估计器来拟合这些数据并构建最佳拟合线，如图 42-2 所示。

```
In [3]: from sklearn.linear_model import LinearRegression
        model = LinearRegression(fit_intercept=True)

        model.fit(x[:, np.newaxis], y)

        xfit = np.linspace(0, 10, 1000)
        yfit = model.predict(xfit[:, np.newaxis])

        plt.scatter(x, y)
        plt.plot(xfit, yfit);
```

![pdsh2 4202](img/pdsh2_4202.png)

###### 图 42-2. 一个简单的线性回归模型

数据的斜率和截距包含在模型的拟合参数中，在 Scikit-Learn 中，这些参数总是以尾随下划线标记。这里相关的参数是`coef_`和`intercept_`：

```
In [4]: print("Model slope:    ", model.coef_[0])
        print("Model intercept:", model.intercept_)
Out[4]: Model slope:     2.0272088103606953
        Model intercept: -4.998577085553204
```

我们看到结果与用于生成数据的值非常接近，正如我们所希望的那样。

然而，`LinearRegression`估计器的能力远不止于此——除了简单的直线拟合，它还可以处理形式如下的多维线性模型：

*y* = *a*[0] + *a*[1]*x*[1] + *a*[2]*x*[2] + ⋯

其中存在多个*x*值。从几何上看，这类似于将一个平面拟合到三维空间中的点，或将一个超平面拟合到更高维空间中的点。

这种回归的多维性质使其更难可视化，但我们可以通过构建一些示例数据，使用 NumPy 的矩阵乘法运算符来查看其中一个拟合的实际效果：

```
In [5]: rng = np.random.RandomState(1)
        X = 10 * rng.rand(100, 3)
        y = 0.5 + np.dot(X, [1.5, -2., 1.])

        model.fit(X, y)
        print(model.intercept_)
        print(model.coef_)
Out[5]: 0.50000000000001
        [ 1.5 -2.   1. ]
```

这里的*y*数据是由三个随机*x*值的线性组合构建的，线性回归恢复了用于构建数据的系数。

通过这种方式，我们可以使用单个`LinearRegression`估计器将直线、平面或超平面拟合到我们的数据。看起来这种方法可能仅限于变量之间的严格线性关系，但事实证明我们也可以放宽这一点。

#### 基函数回归

你可以用来使线性回归适应变量之间非线性关系的一个技巧是根据*基函数*转换数据。我们之前在第 39 章和第 40 章使用的`PolynomialRegression`管道中见过一个版本。其思想是采用我们的多维线性模型：

*y* = *a*[0] + *a*[1]*x*[1] + *a*[2]*x*[2] + *a*[3]*x*[3] + ⋯

并从我们的单维输入*x*构建*x*[1]、*x*[2]、*x*[3]等等。也就是说，我们让*x*[*n*] = *f**n*，其中*f*[*n*]()是转换我们数据的某个函数。

例如，如果*f**n* = *x*^(*n*)，我们的模型就变成了多项式回归：

*y* = *a*[0] + *a*[1]*x* + *a*[2]*x*² + *a*[3]*x*³ + ⋯

注意，这*仍然是一个线性模型*——线性指的是系数*a*[*n*]从不相互相乘或相除。我们实际上做的是将我们的一维*x*值投影到更高的维度，这样线性拟合就可以拟合*x*和*y*之间更复杂的关系。

##### 多项式基函数

这种多项式投影非常有用，以至于它被内置到 Scikit-Learn 中，使用`PolynomialFeatures`转换器：

```
In [6]: from sklearn.preprocessing import PolynomialFeatures
        x = np.array([2, 3, 4])
        poly = PolynomialFeatures(3, include_bias=False)
        poly.fit_transform(x[:, None])
Out[6]: array([[ 2.,  4.,  8.],
               [ 3.,  9., 27.],
               [ 4., 16., 64.]])
```

我们在这里看到，转换器已将我们的一维数组转换为三维数组，其中每一列包含指数化的值。然后，这个新的、更高维的数据表示可以被插入到线性回归中。




正如我们在第 40 章中所见，实现这一点最简洁的方法是使用管道。让我们用这种方式构建一个 7 次多项式模型：

```
In [7]: from sklearn.pipeline import make_pipeline
        poly_model = make_pipeline(PolynomialFeatures(7),
                                   LinearRegression())
```

有了这个转换，我们就可以使用线性模型来拟合`x`和`y`之间更复杂的关系。例如，这里是一个带噪声的正弦波（参见图 42-3）。

```
In [8]: rng = np.random.RandomState(1)
        x = 10 * rng.rand(50)
        y = np.sin(x) + 0.1 * rng.randn(50)

        poly_model.fit(x[:, np.newaxis], y)
        yfit = poly_model.predict(xfit[:, np.newaxis])

        plt.scatter(x, y)
        plt.plot(xfit, yfit);
```

![pdsh2 4203](img/pdsh2_4203.png)

###### 图 42-3. 对非线性训练数据的线性多项式拟合

我们的线性模型，通过使用七阶多项式基函数，能够对这些非线性数据提供出色的拟合！

##### 高斯基函数

当然，其他基函数也是可能的。例如，一种有用的模式是拟合一个模型，它不是多项式基的和，而是高斯基的和。结果可能看起来像图 42-4。

![pdsh2 4204](img/pdsh2_4204.png)

###### 图 42-4. 对非线性数据的高斯基函数拟合^(1)

图中的阴影区域是缩放后的基函数，当它们相加时，会重现穿过数据的平滑曲线。这些高斯基函数并非内置于 Scikit-Learn 中，但我们可以编写一个自定义转换器来创建它们，如这里所示并在图 42-5 中说明（Scikit-Learn 转换器是作为 Python 类实现的；阅读 Scikit-Learn 的源代码是了解如何创建它们的好方法）：

```
In [9]: from sklearn.base import BaseEstimator, TransformerMixin

        class GaussianFeatures(BaseEstimator, TransformerMixin):
            """Uniformly spaced Gaussian features for one-dimensional input"""

            def __init__(self, N, width_factor=2.0):
                self.N = N
                self.width_factor = width_factor

            @staticmethod
            def _gauss_basis(x, y, width, axis=None):
                arg = (x - y) / width
                return np.exp(-0.5 * np.sum(arg ** 2, axis))

            def fit(self, X, y=None):
                # create N centers spread along the data range
                self.centers_ = np.linspace(X.min(), X.max(), self.N)
                self.width_ = self.width_factor*(self.centers_[1]-self.centers_[0])
                return self

            def transform(self, X):
                return self._gauss_basis(X[:, :, np.newaxis], self.centers_,
                                         self.width_, axis=1)

        gauss_model = make_pipeline(GaussianFeatures(20),
                                    LinearRegression())
        gauss_model.fit(x[:, np.newaxis], y)
        yfit = gauss_model.predict(xfit[:, np.newaxis])

        plt.scatter(x, y)
        plt.plot(xfit, yfit)
        plt.xlim(0, 10);
```

![pdsh2 4205](img/pdsh2_4205.png)

###### 图 42-5. 使用自定义转换器计算的高斯基函数拟合

我包含这个例子只是为了说明多项式基函数并没有什么神奇之处：如果你对数据的生成过程有某种直觉，认为某个基函数可能更合适，你就可以使用它。

#### 正则化

在我们的线性回归中引入基函数使模型更加灵活，但它也可能很快导致过拟合（请回顾第 39 章对此的讨论）。例如，图 42-6 展示了如果我们使用大量高斯基函数会发生什么：

```
In [10]: model = make_pipeline(GaussianFeatures(30),
                               LinearRegression())
         model.fit(x[:, np.newaxis], y)

         plt.scatter(x, y)
         plt.plot(xfit, model.predict(xfit[:, np.newaxis]))

         plt.xlim(0, 10)
         plt.ylim(-1.5, 1.5);
```

![pdsh2 4206](img/pdsh2_4206.png)

###### 图 42-6. 一个过于复杂的基函数模型，对数据过拟合

当数据被投影到 30 维基上时，模型具有过大的灵活性，并在受数据约束的位置之间达到极端值。如果我们绘制高斯基函数系数与其位置的关系图，如图 42-7 所示，我们就能看到原因。

```
In [11]: def basis_plot(model, title=None):
             fig, ax = plt.subplots(2, sharex=True)
             model.fit(x[:, np.newaxis], y)
             ax[0].scatter(x, y)
             ax[0].plot(xfit, model.predict(xfit[:, np.newaxis]))
             ax[0].set(xlabel='x', ylabel='y', ylim=(-1.5, 1.5))

             if title:
                 ax[0].set_title(title)

             ax[1].plot(model.steps[0][1].centers_,
                        model.steps[1][1].coef_)
             ax[1].set(xlabel='basis location',
                       ylabel='coefficient',
                       xlim=(0, 10))

         model = make_pipeline(GaussianFeatures(30), LinearRegression())
         basis_plot(model)
```

![pdsh2 4207](img/pdsh2_4207.png)

###### 图 42-7. 过于复杂模型中高斯基函数的系数

该图的下图显示了每个位置基函数的振幅。这是基函数重叠时典型的过拟合行为：相邻基函数的系数激增并相互抵消。我们知道这种行为是有问题的，如果我们能通过惩罚模型参数的大值来明确限制模型中的这种尖峰，那就太好了。这种惩罚被称为*正则化*，有多种形式。

##### 岭回归（L[2]正则化）

最常见的正则化形式之一被称为*岭回归*或*L*[2]*正则化*（有时也称为*Tikhonov 正则化*）。它通过对模型系数*θ*[*n*]的平方和（2-范数）进行惩罚来实现。在这种情况下，对模型拟合的惩罚将是：

$$P = \alpha\sum\limits_{n = 1}^{N}\theta_{n}^{2}$$

其中*α*是一个控制惩罚强度的自由参数。这种类型的惩罚模型内置于 Scikit-Learn 的`Ridge`估计器中（参见图 42-8）。

```
In [12]: from sklearn.linear_model import Ridge
         model = make_pipeline(GaussianFeatures(30), Ridge(alpha=0.1))
         basis_plot(model, title='Ridge Regression')
```

![pdsh2 4208](img/pdsh2_4208.png)

###### 图 42-8. 应用于过于复杂模型的岭（L[2]）正则化（与图 42-7 比较）

*α*参数本质上是一个控制最终模型复杂度的旋钮。在极限*α* → 0 时，我们恢复标准的线性回归结果；在极限*α* → ∞时，所有模型响应都将被抑制。岭回归的一个特别优势是它可以非常高效地计算——计算成本几乎不比原始线性回归模型高。

##### Lasso 回归（L[1]正则化）

另一种常见的正则化类型被称为*Lasso 回归*或*L[1]正则化*，它涉及对回归系数的绝对值和（1-范数）进行惩罚：



$$P = \alpha\sum\limits_{n = 1}^{N}\left| \theta_{n} \right|$$

虽然这在概念上与岭回归非常相似，但结果可能出奇地不同。例如，由于其构造方式，lasso 回归倾向于尽可能选择*sparse models*：也就是说，它优先将许多模型系数设置为恰好为零。

如果我们使用*L*[1]归一化系数（参见 Figure 42-9）来复制前面的例子，就可以看到这种行为。

```
In [13]: from sklearn.linear_model import Lasso
         model = make_pipeline(GaussianFeatures(30),
                               Lasso(alpha=0.001, max_iter=2000))
         basis_plot(model, title='Lasso Regression')
```

![pdsh2 4209](img/pdsh2_4209.png)

###### 图 42-9\. Lasso (L[1]) 正则化应用于过于复杂的模型（与图 42-8 比较）

使用 lasso 回归惩罚项，大多数系数恰好为零，其功能行为由可用基函数的一个小子集建模。与岭正则化一样，*α*参数调整惩罚的强度，应通过例如交叉验证来确定（请参阅第 39 章中的讨论）。

#### 示例：预测自行车交通流量

作为一个例子，让我们看看是否可以根据天气、季节和其他因素来预测西雅图弗里蒙特桥上的自行车出行次数。我们已经在第 23 章中看到了这些数据，但在这里，我们将自行车数据与另一个数据集连接起来，并尝试确定天气和季节因素——温度、降水量和日照时长——在多大程度上影响该走廊的自行车交通量。幸运的是，美国国家海洋和大气管理局（NOAA）提供了其每日[weather station data](https://oreil.ly/sE5zO)——我使用了站点 ID USW00024233——我们可以轻松地使用 Pandas 连接这两个数据源。我们将执行一个简单的线性回归，将天气和其他信息与自行车计数联系起来，以估计这些参数中任何一个的变化如何影响给定日期的骑手数量。

特别是，这是一个如何在统计建模框架中使用 Scikit-Learn 工具的例子，其中模型的参数被假定具有可解释的意义。如前所述，这不是机器学习中的标准方法，但这种解释对于某些模型是可能的。

让我们从加载两个数据集开始，按日期索引：

```
In [14]: # url = 'https://raw.githubusercontent.com/jakevdp/bicycle-data/main'
         # !curl -O {url}/FremontBridge.csv
         # !curl -O {url}/SeattleWeather.csv
```

```
In [15]: import pandas as pd
         counts = pd.read_csv('FremontBridge.csv',
                              index_col='Date', parse_dates=True)
         weather = pd.read_csv('SeattleWeather.csv',
                               index_col='DATE', parse_dates=True)
```

为简单起见，让我们查看 2020 年之前的数据，以避免 COVID-19 大流行的影响，该大流行显著影响了西雅图的通勤模式：

```
In [16]: counts = counts[counts.index < "2020-01-01"]
         weather = weather[weather.index < "2020-01-01"]
```

接下来，我们将计算每日自行车总流量，并将其放入自己的`DataFrame`中：

```
In [17]: daily = counts.resample('d').sum()
         daily['Total'] = daily.sum(axis=1)
         daily = daily[['Total']] # remove other columns
```

我们之前看到，使用模式通常因日而异。让我们通过添加指示星期几的二进制列来考虑这一点：

```
In [18]: days = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
         for i in range(7):
             daily[days[i]] = (daily.index.dayofweek == i).astype(float)
```

同样，我们可能预期骑手在节假日的行为会有所不同；让我们也添加一个指示器：

```
In [19]: from pandas.tseries.holiday import USFederalHolidayCalendar
         cal = USFederalHolidayCalendar()
         holidays = cal.holidays('2012', '2020')
         daily = daily.join(pd.Series(1, index=holidays, name='holiday'))
         daily['holiday'].fillna(0, inplace=True)
```

我们还可能怀疑日照时长会影响骑行人数。让我们使用标准的天文计算来添加此信息（参见图 42-10）。

```
In [20]: def hours_of_daylight(date, axis=23.44, latitude=47.61):
             """Compute the hours of daylight for the given date"""
             days = (date - pd.datetime(2000, 12, 21)).days
             m = (1\. - np.tan(np.radians(latitude))
                  * np.tan(np.radians(axis) * np.cos(days * 2 * np.pi / 365.25)))
             return 24\. * np.degrees(np.arccos(1 - np.clip(m, 0, 2))) / 180.

         daily['daylight_hrs'] = list(map(hours_of_daylight, daily.index))
         daily[['daylight_hrs']].plot()
         plt.ylim(8, 17)
Out[20]: (8.0, 17.0)
```

![pdsh2 4210](img/pdsh2_4210.png)

###### 图 42-10\. 西雅图日照时长可视化

我们还可以将平均温度和总降水量添加到数据中。除了降水量（英寸）外，让我们添加一个标志，指示某天是否干燥（降水量为零）：

```
In [21]: weather['Temp (F)'] = 0.5 * (weather['TMIN'] + weather['TMAX'])
         weather['Rainfall (in)'] = weather['PRCP']
         weather['dry day'] = (weather['PRCP'] == 0).astype(int)

         daily = daily.join(weather[['Rainfall (in)', 'Temp (F)', 'dry day']])
```

最后，让我们添加一个从第 1 天开始递增的计数器，以衡量已经过去了多少年。这将使我们能够衡量每日过境量的任何观察到的年度增减：

```
In [22]: daily['annual'] = (daily.index - daily.index[0]).days / 365.
```

现在我们的数据已经整理好了，我们可以查看一下：

```
In [23]: daily.head()
Out[23]:               Total  Mon  Tue  Wed  Thu  Fri  Sat  Sun  holiday \
         Date
         2012-10-03  14084.0  0.0  0.0  1.0  0.0  0.0  0.0  0.0      0.0
         2012-10-04  13900.0  0.0  0.0  0.0  1.0  0.0  0.0  0.0      0.0
         2012-10-05  12592.0  0.0  0.0  0.0  0.0  1.0  0.0  0.0      0.0
         2012-10-06   8024.0  0.0  0.0  0.0  0.0  0.0  1.0  0.0      0.0
         2012-10-07   8568.0  0.0  0.0  0.0  0.0  0.0  0.0  1.0      0.0

                     daylight_hrs Rainfall (in)  Temp (F)  dry day    annual
         Date
         2012-10-03     11.277359           0.0      56.0        1  0.000000
         2012-10-04     11.219142           0.0      56.5        1  0.002740
         2012-10-05     11.161038           0.0      59.5        1  0.005479
         2012-10-06     11.103056           0.0      60.5        1  0.008219
         2012-10-07     11.045208           0.0      60.5        1  0.010959
```

有了这些，我们可以选择要使用的列，并将线性回归模型拟合到我们的数据。我们将设置`fit_intercept=False`，因为每日标志本质上充当它们自己的每日特定截距：

```
In [24]: # Drop any rows with null values
         daily.dropna(axis=0, how='any', inplace=True)

         column_names = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun',
                         'holiday', 'daylight_hrs', 'Rainfall (in)',
                         'dry day', 'Temp (F)', 'annual']
         X = daily[column_names]
         y = daily['Total']

         model = LinearRegression(fit_intercept=False)
         model.fit(X, y)
         daily['predicted'] = model.predict(X)
```



最后，我们可以直观地比较总自行车流量和预测流量（参见图 42-11）。

```
In [25]: daily[['Total', 'predicted']].plot(alpha=0.5);
```

![pdsh2 4211](img/pdsh2_4211.png)

###### 图 42-11\. 我们的模型对自行车流量的预测

从数据与模型预测并未完全吻合这一事实可以看出，我们遗漏了一些关键特征。要么是我们的特征不完整（即人们决定是否骑车上班不仅仅基于这些特征），要么是我们未能考虑到一些非线性关系（例如，可能在高温和低温时人们骑车都较少）。尽管如此，我们的粗略近似仍能提供一些见解，我们可以查看线性模型的系数，以估算每个特征对每日自行车流量的贡献程度：

```
In [26]: params = pd.Series(model.coef_, index=X.columns)
         params
Out[26]: Mon              -3309.953439
         Tue              -2860.625060
         Wed              -2962.889892
         Thu              -3480.656444
         Fri              -4836.064503
         Sat             -10436.802843
         Sun             -10795.195718
         holiday          -5006.995232
         daylight_hrs       409.146368
         Rainfall (in)    -2789.860745
         dry day           2111.069565
         Temp (F)           179.026296
         annual             324.437749
         dtype: float64
```

这些数字在没有不确定性度量的情况下难以解释。我们可以使用数据的自助法重采样快速计算这些不确定性：

```
In [27]: from sklearn.utils import resample
         np.random.seed(1)
         err = np.std([model.fit(*resample(X, y)).coef_
                       for i in range(1000)], 0)
```

估计出这些误差后，让我们再次查看结果：

```
In [28]: print(pd.DataFrame({'effect': params.round(0),
                             'uncertainty': err.round(0)}))
Out[28]:                 effect  uncertainty
         Mon            -3310.0        265.0
         Tue            -2861.0        274.0
         Wed            -2963.0        268.0
         Thu            -3481.0        268.0
         Fri            -4836.0        261.0
         Sat           -10437.0        259.0
         Sun           -10795.0        267.0
         holiday        -5007.0        401.0
         daylight_hrs     409.0         26.0
         Rainfall (in)  -2790.0        186.0
         dry day         2111.0        101.0
         Temp (F)         179.0          7.0
         annual           324.0         22.0
```

这里的`effect`列，大致来说，显示了骑行者数量如何受相关特征变化的影响。例如，在星期几方面存在明显差异：周末的骑行者比工作日少数千人。我们还看到，每增加一小时日照时间，选择骑行的人数增加 409 ± 26 人；温度每升高一华氏度，会鼓励 179 ± 7 人骑上自行车；一个干燥的日子意味着平均多出 2,111 ± 101 名骑行者，而每英寸的降雨量会导致 2,790 ± 186 名骑行者选择其他交通方式。一旦考虑了所有这些影响，我们看到每年新增的日常骑行者数量适度增长了 324 ± 22 人。

我们的简单模型几乎肯定遗漏了一些相关信息。例如，如前所述，非线性效应（例如降水*和*低温的共同影响）以及每个变量内的非线性趋势（例如在极冷和极热温度下不愿骑行）无法在简单的线性模型中体现。此外，我们丢弃了一些更细粒度的信息（例如雨天上午和下午的区别），并且忽略了日期之间的相关性（例如星期二下雨可能对星期三数据的影响，或连续雨天后意外晴天的影响）。这些都是潜在的有趣效应，如果你愿意，现在你已拥有开始探索它们的工具！

^(1) 生成此图的代码可在[在线附录](https://oreil.ly/o1Zya)中找到。

### 第 43 章 深入探讨：支持向量机

支持向量机（SVM）是一类特别强大且灵活的监督算法，可用于分类和回归。在本章中，我们将探讨支持向量机背后的直觉及其在分类问题中的应用。

我们首先进行标准导入：

```
In [1]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        from scipy import stats
```

###### 注意

全尺寸、全彩图表可在[GitHub 上的补充材料](https://oreil.ly/PDSH_GitHub)中获取。

#### 支持向量机的动机

作为我们讨论贝叶斯分类（参见第 41 章）的一部分，我们了解了一种简单的模型，它描述了每个潜在类别的分布，并尝试使用它来概率性地确定新数据点的标签。那是*生成式分类*的一个例子；这里我们将考虑*判别式分类*。也就是说，我们不是对每个类别建模，而是简单地找到一条线或曲线（在二维中）或流形（在多维中），将类别彼此分开。

作为这方面的例子，考虑一个简单的分类任务，其中两类点被很好地分隔开（参见图 43-1）。

```
In [2]: from sklearn.datasets import make_blobs
        X, y = make_blobs(n_samples=50, centers=2,
                          random_state=0, cluster_std=0.60)
        plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn');
```

![pdsh2 4301](img/pdsh2_4301.png)

###### 图 43-1\. 用于分类的简单数据

一个线性判别分类器会尝试画一条直线来分隔这两组数据，从而创建一个分类模型。对于像这里展示的二维数据，这是一个我们可以手动完成的任务。但我们立刻看到一个问题：存在不止一条可能的分隔线可以完美地区分这两个类别！

我们可以如下画出其中一些；图 43-2 展示了结果：

```
In [3]: xfit = np.linspace(-1, 3.5)
        plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
        plt.plot([0.6], [2.1], 'x', color='red', markeredgewidth=2, markersize=10)

        for m, b in [(1, 0.65), (0.5, 1.6), (-0.2, 2.9)]:
            plt.plot(xfit, m * xfit + b, '-k')

        plt.xlim(-1, 3.5);
```

![pdsh2 4302](img/pdsh2_4302.png)

###### 图 43-2\. 针对我们的数据的三个完美的线性判别分类器

这是三个*非常*不同的分隔线，但它们都能完美地区分这些样本。根据你选择哪一条，一个新的数据点（例如，这个图中用“X”标记的那个）将被分配不同的标签！显然，我们“在类别之间画一条线”的简单直觉是不够的，我们需要更深入地思考。

#### 支持向量机：最大化间隔

支持向量机提供了一种改进方法。其直觉是：与其简单地在类别之间画一条零宽度的线，我们可以在每条线周围画一个具有一定宽度的*间隔*，直到最近的点。以下是这可能看起来的一个例子（图 43-3）。



```
In [4]: xfit = np.linspace(-1, 3.5)
        plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')

        for m, b, d in [(1, 0.65, 0.33), (0.5, 1.6, 0.55), (-0.2, 2.9, 0.2)]:
            yfit = m * xfit + b
            plt.plot(xfit, yfit, '-k')
            plt.fill_between(xfit, yfit - d, yfit + d, edgecolor='none',
                             color='lightgray', alpha=0.5)

        plt.xlim(-1, 3.5);
```

最大化这个间隔的直线就是我们将选择作为最优模型的直线。

![pdsh2 4303](img/pdsh2_4303.png)

###### 图 43-3\. 判别式分类器中“间隔”的可视化

##### 拟合支持向量机

让我们看看对这个数据进行实际拟合的结果：我们将使用 Scikit-Learn 的支持向量分类器（`SVC`）来训练一个 SVM 模型。目前，我们将使用线性核并将 `C` 参数设置为一个非常大的数值（我们稍后会更深入地讨论这些参数的含义）：

```
In [5]: from sklearn.svm import SVC # "Support vector classifier"
        model = SVC(kernel='linear', C=1E10)
        model.fit(X, y)
Out[5]: SVC(C=10000000000.0, kernel='linear')
```

为了更好地可视化这里发生的情况，让我们创建一个快速的便捷函数，它将为我们绘制 SVM 决策边界（图 43-4）。

```
In [6]: def plot_svc_decision_function(model, ax=None, plot_support=True):
            """Plot the decision function for a 2D SVC"""
            if ax is None:
                ax = plt.gca()
            xlim = ax.get_xlim()
            ylim = ax.get_ylim()

            # create grid to evaluate model
            x = np.linspace(xlim[0], xlim[1], 30)
            y = np.linspace(ylim[0], ylim[1], 30)
            Y, X = np.meshgrid(y, x)
            xy = np.vstack([X.ravel(), Y.ravel()]).T
            P = model.decision_function(xy).reshape(X.shape)

            # plot decision boundary and margins
            ax.contour(X, Y, P, colors='k',
                       levels=[-1, 0, 1], alpha=0.5,
                       linestyles=['--', '-', '--'])

            # plot support vectors
            if plot_support:
                ax.scatter(model.support_vectors_[:, 0],
                           model.support_vectors_[:, 1],
                           s=300, linewidth=1, edgecolors='black',
                           facecolors='none');
            ax.set_xlim(xlim)
            ax.set_ylim(ylim)
```

```
In [7]: plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
        plot_svc_decision_function(model);
```

![pdsh2 4304](img/pdsh2_4304.png)

###### 图 43-4\. 拟合到数据的支持向量机分类器，显示了间隔（虚线）和支持向量（圆圈）

这是最大化两组点之间间隔的分界线。请注意，有几个训练点恰好接触到间隔：它们在 图 43-5 中被圈出。这些点是这次拟合的关键元素；它们被称为*支持向量*，并赋予了该算法名称。在 Scikit-Learn 中，这些点的标识存储在分类器的 `support_vectors_` 属性中：

```
In [8]: model.support_vectors_
Out[8]: array([[0.44359863, 3.11530945],
               [2.33812285, 3.43116792],
               [2.06156753, 1.96918596]])
```

这个分类器成功的关键在于，对于拟合，只有支持向量的位置很重要；任何在正确一侧且离间隔更远的点都不会修改拟合。从技术上讲，这是因为这些点对用于拟合模型的损失函数没有贡献，因此只要它们不越过间隔，它们的位置和数量就不重要。

例如，如果我们绘制从该数据集的前 60 个点和前 120 个点学习到的模型，我们就可以看到这一点（图 43-5）。

```
In [9]: def plot_svm(N=10, ax=None):
            X, y = make_blobs(n_samples=200, centers=2,
                              random_state=0, cluster_std=0.60)
            X = X[:N]
            y = y[:N]
            model = SVC(kernel='linear', C=1E10)
            model.fit(X, y)

            ax = ax or plt.gca()
            ax.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
            ax.set_xlim(-1, 4)
            ax.set_ylim(-1, 6)
            plot_svc_decision_function(model, ax)

        fig, ax = plt.subplots(1, 2, figsize=(16, 6))
        fig.subplots_adjust(left=0.0625, right=0.95, wspace=0.1)
        for axi, N in zip(ax, [60, 120]):
            plot_svm(N, axi)
            axi.set_title('N = {0}'.format(N))
```

![pdsh2 4305](img/pdsh2_4305.png)

###### 图 43-5\. 新训练点对 SVM 模型的影响

在左侧面板中，我们看到了 60 个训练点的模型和支持向量。在右侧面板中，我们将训练点的数量增加了一倍，但模型没有改变：左侧面板中的三个支持向量与右侧面板中的支持向量相同。这种对远处点确切行为的不敏感性是 SVM 模型的优势之一。

如果你正在实时运行这个笔记本，你可以使用 IPython 的交互式小部件来交互式地查看 SVM 模型的这个特性：

```
In [10]: from ipywidgets import interact, fixed
         interact(plot_svm, N=(10, 200), ax=fixed(None));
Out[10]: interactive(children=(IntSlider(value=10, description='N', max=200, min=10),
          > Output()), _dom_classes=('widget-...
```

##### 超越线性边界：核 SVM

SVM 变得相当强大的地方在于它与*核*的结合。我们之前在 第 42 章 的基函数回归中见过核的一个版本。在那里，我们将数据投影到由多项式和高斯基函数定义的更高维空间中，从而能够用线性分类器拟合非线性关系。

在 SVM 模型中，我们可以使用相同思想的一个版本。为了说明对核的需求，让我们看一些线性不可分的数据（图 43-6）。

```
In [11]: from sklearn.datasets import make_circles
         X, y = make_circles(100, factor=.1, noise=.1)

         clf = SVC(kernel='linear').fit(X, y)

         plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
         plot_svc_decision_function(clf, plot_support=False);
```

![pdsh2 4306](img/pdsh2_4306.png)

###### 图 43-6\. 线性分类器在非线性边界上表现不佳

很明显，没有任何线性判别能够*永远*分离这些数据。但我们可以从 第 42 章 的基函数回归中吸取教训，并思考我们如何将数据投影到更高维度，使得线性分离器*能够*足够。例如，我们可以使用的一个简单投影是计算以中间簇为中心的*径向基函数*（RBF）：

```
In [12]: r = np.exp(-(X ** 2).sum(1))
```

我们可以使用三维图来可视化这个额外的数据维度，如 图 43-7 所示。

```
In [13]: from mpl_toolkits import mplot3d

         ax = plt.subplot(projection='3d')
         ax.scatter3D(X[:, 0], X[:, 1], r, c=y, s=50, cmap='autumn')
         ax.view_init(elev=20, azim=30)
         ax.set_xlabel('x')
         ax.set_ylabel('y')
         ax.set_zlabel('r');
```

![pdsh2 4307](img/pdsh2_4307.png)

###### 图 43-7\. 添加到数据的第三维度允许线性分离

我们可以看到，有了这个额外的维度，数据变得可以轻松地线性分离，例如在 *r*=0.7 处绘制一个分离平面。



在这种情况下，我们必须选择并仔细调整我们的投影：如果我们没有将径向基函数中心放置在正确的位置，我们就不会看到如此清晰、线性可分的结果。总的来说，需要做出这种选择本身就是一个问题：我们希望能够以某种方式自动找到要使用的最佳基函数。

为此，一种策略是计算以数据集中*每个*点为中心的基函数，并让 SVM 算法筛选结果。这种类型的基函数变换被称为*核变换*，因为它基于每对点之间的相似性关系（或核）。

这种策略——将*N*个点投影到*N*维空间——的一个潜在问题是，随着*N*的增长，计算量可能会变得非常大。然而，由于一个被称为[*核技巧*](https://oreil.ly/h7PBj)的巧妙小过程，对核变换数据的拟合可以隐式完成——也就是说，无需构建核投影的完整*N*维表示。这个核技巧内置于 SVM 中，是该方法如此强大的原因之一。

在 Scikit-Learn 中，我们只需使用`kernel`模型超参数将线性核更改为 RBF 核，即可应用核化 SVM：

```
In [14]: clf = SVC(kernel='rbf', C=1E6)
         clf.fit(X, y)
Out[14]: SVC(C=1000000.0)
```

让我们使用之前定义的函数来可视化拟合并识别支持向量（图 43-8）。

```
In [15]: plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
         plot_svc_decision_function(clf)
         plt.scatter(clf.support_vectors_[:, 0], clf.support_vectors_[:, 1],
                     s=300, lw=1, facecolors='none');
```

![pdsh2 4308](img/pdsh2_4308.png)

###### 图 43-8\. 核 SVM 对数据的拟合

使用这种核化支持向量机，我们学习到了一个合适的非线性决策边界。这种核变换策略在机器学习中经常使用，用于将快速的线性方法转变为快速的非线性方法，特别是对于可以使用核技巧的模型。

##### 调整 SVM：软化间隔

到目前为止，我们的讨论一直围绕着非常干净的数据集，其中存在完美的决策边界。但是，如果你的数据有一定量的重叠怎么办？例如，你可能拥有这样的数据（参见图 43-9）。

```
In [16]: X, y = make_blobs(n_samples=100, centers=2,
                           random_state=0, cluster_std=1.2)
         plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn');
```

![pdsh2 4309](img/pdsh2_4309.png)

###### 图 43-9\. 具有一定重叠程度的数据

为了处理这种情况，SVM 实现中有一个小的调整因子来“软化”间隔：也就是说，如果这样能获得更好的拟合，它允许一些点渗入间隔内。间隔的硬度由一个调整参数控制，通常称为`C`。对于非常大的`C`，间隔是硬的，点不能位于其中。对于较小的`C`，间隔更软，可以扩展以包含一些点。

图 43-10 中的图表直观地展示了变化的`C`如何通过软化间隔来影响最终拟合：

```
In [17]: X, y = make_blobs(n_samples=100, centers=2,
                           random_state=0, cluster_std=0.8)

         fig, ax = plt.subplots(1, 2, figsize=(16, 6))
         fig.subplots_adjust(left=0.0625, right=0.95, wspace=0.1)

         for axi, C in zip(ax, [10.0, 0.1]):
             model = SVC(kernel='linear', C=C).fit(X, y)
             axi.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
             plot_svc_decision_function(model, axi)
             axi.scatter(model.support_vectors_[:, 0],
                         model.support_vectors_[:, 1],
                         s=300, lw=1, facecolors='none');
             axi.set_title('C = {0:.1f}'.format(C), size=14)
```

![pdsh2 4310](img/pdsh2_4310.png)

###### 图 43-10\. `C`参数对支持向量拟合的影响

`C`的最佳值将取决于你的数据集，你应该使用交叉验证或类似程序来调整此参数（请参阅第 39 章）。

#### 示例：人脸识别

作为支持向量机实际应用的一个例子，让我们看看人脸识别问题。我们将使用“野外标记人脸”数据集，该数据集包含数千张整理好的各种公众人物的照片。Scikit-Learn 内置了该数据集的获取器：

```
In [18]: from sklearn.datasets import fetch_lfw_people
         faces = fetch_lfw_people(min_faces_per_person=60)
         print(faces.target_names)
         print(faces.images.shape)
Out[18]: ['Ariel Sharon' 'Colin Powell' 'Donald Rumsfeld' 'George W Bush'
          'Gerhard Schroeder' 'Hugo Chavez' 'Junichiro Koizumi' 'Tony Blair']
         (1348, 62, 47)
```

让我们绘制其中一些人脸，看看我们处理的是什么（参见图 43-11）。

```
In [19]: fig, ax = plt.subplots(3, 5, figsize=(8, 6))
         for i, axi in enumerate(ax.flat):
             axi.imshow(faces.images[i], cmap='bone')
             axi.set(xticks=[], yticks=[],
                     xlabel=faces.target_names[faces.target[i]])
```

![pdsh2 4311](img/pdsh2_4311.png)

###### 图 43-11\. 来自“野外标记人脸”数据集的示例

每张图像包含 62 × 47，即大约 3,000 个像素。我们可以简单地使用每个像素值作为特征，但通常使用某种预处理器来提取更有意义的特征会更有效；在这里，我们将使用主成分分析（参见第 45 章）来提取 150 个基本成分，然后输入到我们的支持向量机分类器中。我们可以通过将预处理器和分类器打包到一个单一的管道中来最直接地完成此操作：

```
In [20]: from sklearn.svm import SVC
         from sklearn.decomposition import PCA
         from sklearn.pipeline import make_pipeline

         pca = PCA(n_components=150, whiten=True,
                   svd_solver='randomized', random_state=42)
         svc = SVC(kernel='rbf', class_weight='balanced')
         model = make_pipeline(pca, svc)
```

为了测试我们的分类器输出，我们将数据分为训练集和测试集：

```
In [21]: from sklearn.model_selection import train_test_split
         Xtrain, Xtest, ytrain, ytest = train_test_split(faces.data, faces.target,
                                                         random_state=42)
```

最后，我们可以使用网格搜索交叉验证来探索参数组合。在这里，我们将调整`C`（控制间隔硬度）和`gamma`（控制径向基函数核的大小），并确定最佳模型：

```
In [22]: from sklearn.model_selection import GridSearchCV
         param_grid = {'svc__C': [1, 5, 10, 50],
                       'svc__gamma': [0.0001, 0.0005, 0.001, 0.005]}
         grid = GridSearchCV(model, param_grid)

         %time grid.fit(Xtrain, ytrain)
         print(grid.best_params_)
Out[22]: CPU times: user 1min 19s, sys: 8.56 s, total: 1min 27s
         Wall time: 36.2 s
         {'svc__C': 10, 'svc__gamma': 0.001}
```

最佳值落在我们网格的中间；如果它们落在边缘，我们将希望扩展网格以确保找到真正的最优值。

现在，使用这个经过交叉验证的模型，我们可以预测测试数据的标签，而模型之前尚未见过这些数据：

```
In [23]: model = grid.best_estimator_
         yfit = model.predict(Xtest)
```



让我们来看一些测试图像及其预测值（参见图 43-12）。

```python
In [24]: fig, ax = plt.subplots(4, 6)
         for i, axi in enumerate(ax.flat):
             axi.imshow(Xtest[i].reshape(62, 47), cmap='bone')
             axi.set(xticks=[], yticks=[])
             axi.set_ylabel(faces.target_names[yfit[i]].split()[-1],
                            color='black' if yfit[i] == ytest[i] else 'red')
         fig.suptitle('Predicted Names; Incorrect Labels in Red', size=14);
```

![pdsh2 4312](img/pdsh2_4312.png)

###### 图 43-12. 我们的模型预测的标签

在这个小样本中，我们的最优估计器只错误标记了一张人脸（底行的布什被错误标记为布莱尔）。我们可以使用分类报告来更好地了解估计器的性能，该报告逐标签列出了恢复统计信息：

```python
In [25]: from sklearn.metrics import classification_report
         print(classification_report(ytest, yfit,
                                     target_names=faces.target_names))
Out[25]:                    precision    recall  f1-score   support

              Ariel Sharon       0.65      0.73      0.69        15
              Colin Powell       0.80      0.87      0.83        68
           Donald Rumsfeld       0.74      0.84      0.79        31
             George W Bush       0.92      0.83      0.88       126
         Gerhard Schroeder       0.86      0.83      0.84        23
               Hugo Chavez       0.93      0.70      0.80        20
         Junichiro Koizumi       0.92      1.00      0.96        12
                Tony Blair       0.85      0.95      0.90        42

                  accuracy                           0.85       337
                 macro avg       0.83      0.84      0.84       337
              weighted avg       0.86      0.85      0.85       337
```

我们还可以显示这些类别之间的混淆矩阵（参见图 43-13）。

```python
In [26]: from sklearn.metrics import confusion_matrix
         import seaborn as sns
         mat = confusion_matrix(ytest, yfit)
         sns.heatmap(mat.T, square=True, annot=True, fmt='d',
                     cbar=False, cmap='Blues',
                     xticklabels=faces.target_names,
                     yticklabels=faces.target_names)
         plt.xlabel('true label')
         plt.ylabel('predicted label');
```

![pdsh2 4313](img/pdsh2_4313.png)

###### 图 43-13. 人脸数据的混淆矩阵

这有助于我们了解哪些标签可能被估计器混淆。

对于现实世界的人脸识别任务，照片并非预先裁剪成整齐的网格，人脸分类方案中唯一的区别在于特征选择：你需要使用更复杂的算法来找到人脸，并提取独立于像素化的特征。对于这类应用，一个不错的选择是利用 [OpenCV](http://opencv.org)，它除了其他功能外，还包含针对通用图像和特定人脸的最先进特征提取工具的预训练实现。

#### 总结

这是对支持向量机背后原理的简要直观介绍。这些模型是一种强大的分类方法，原因如下：

*   它们对相对较少的支持向量的依赖意味着它们紧凑且占用内存很少。

*   一旦模型训练完成，预测阶段非常快。

*   因为它们只受边界附近点的影响，所以它们在高维数据上表现良好——甚至对于维度多于样本的数据也是如此，这对其他算法来说是一个挑战。

*   它们与核方法的集成使其非常通用，能够适应多种类型的数据。

然而，SVM 也有一些缺点：

*   随着样本数量 *N* 的增加，其计算复杂度最坏情况下为 𝒪[*N*³]，对于高效实现则为 𝒪[*N*²]。对于大量的训练样本，这种计算成本可能是难以承受的。

*   结果强烈依赖于软化参数 `C` 的合适选择。这必须通过交叉验证仔细选择，随着数据集规模的增长，这可能代价高昂。

*   结果没有直接的概率解释。这可以通过内部交叉验证来估计（参见 `SVC` 的 `probability` 参数），但这种额外的估计代价很高。

考虑到这些特点，我通常只在其他更简单、更快、调优需求更少的方法被证明不足以满足我的需求时才转向 SVM。然而，如果你有足够的 CPU 周期来训练和交叉验证数据上的 SVM，该方法可以带来出色的结果。

### 第 44 章. 深入：决策树与随机森林

之前我们已经深入探讨了一个简单的生成式分类器（朴素贝叶斯；参见第 41 章）和一个强大的判别式分类器（支持向量机；参见第 43 章）。这里我们将看看另一个强大的算法：一种称为*随机森林*的非参数算法。随机森林是*集成*方法的一个例子，这意味着它依赖于聚合一组更简单估计器的结果。这种集成方法的一个有点令人惊讶的结果是，整体可以大于部分之和：也就是说，多个估计器的多数投票的预测准确性最终可能比任何单个进行投票的估计器都要好！我们将在接下来的章节中看到这方面的例子。

我们从标准导入开始：

```python
In [1]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
```

#### 引入随机森林：决策树

随机森林是建立在决策树之上的集成学习器的一个例子。因此，我们将首先讨论决策树本身。

决策树是分类或标记对象的极其直观的方式：你只需问一系列旨在确定分类的问题。例如，如果你想构建一个决策树来分类你在徒步旅行中遇到的动物，你可能会构建如图 44-1 所示的树。

![pdsh2 4401](img/pdsh2_4401.png)

###### 图 44-1. 二元决策树示例^(1)

二元分割使其非常高效：在构建良好的树中，每个问题将选项数量大约减少一半，即使在大量类别中也能迅速缩小选项范围。当然，诀窍在于决定在每一步问什么问题。在决策树的机器学习实现中，问题通常采用数据中轴对齐分割的形式：也就是说，树中的每个节点使用其中一个特征内的一个截止值将数据分成两组。现在让我们看一个这样的例子。

##### 创建决策树

考虑以下二维数据，它具有四个类别标签之一（参见图 44-2）。

```python
In [2]: from sklearn.datasets import make_blobs

        X, y = make_blobs(n_samples=300, centers=4,
                          random_state=0, cluster_std=1.0)
        plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='rainbow');
```

![pdsh2 4402](img/pdsh2_4402.png)

###### 图 44-2. 决策树分类器的数据



基于此数据构建的简单决策树会根据某个量化标准，沿一个或另一个轴迭代地分割数据，并在每个层级根据区域内点的多数投票分配新区域的标签。图 44-3 展示了该数据决策树分类器前四个层级的可视化。

![pdsh2 4403](img/pdsh2_4403.png)

###### 图 44-3\. 决策树如何分割数据的可视化^(2)

请注意，在第一次分割后，上分支中的每个点都保持不变，因此无需进一步细分该分支。除了包含单一颜色所有点的节点外，在每个层级，*每个*区域都会再次沿两个特征之一进行分割。

这个将决策树拟合到我们数据的过程可以在 Scikit-Learn 中使用 `DecisionTreeClassifier` 估计器来完成：

```
In [3]: from sklearn.tree import DecisionTreeClassifier
        tree = DecisionTreeClassifier().fit(X, y)
```

让我们编写一个实用函数来帮助我们可视化分类器的输出：

```
In [4]: def visualize_classifier(model, X, y, ax=None, cmap='rainbow'):
            ax = ax or plt.gca()

            # Plot the training points
            ax.scatter(X[:, 0], X[:, 1], c=y, s=30, cmap=cmap,
                       clim=(y.min(), y.max()), zorder=3)
            ax.axis('tight')
            ax.axis('off')
            xlim = ax.get_xlim()
            ylim = ax.get_ylim()

            # fit the estimator
            model.fit(X, y)
            xx, yy = np.meshgrid(np.linspace(*xlim, num=200),
                                 np.linspace(*ylim, num=200))
            Z = model.predict(np.c_[xx.ravel(), yy.ravel()]).reshape(xx.shape)

            # Create a color plot with the results
            n_classes = len(np.unique(y))
            contours = ax.contourf(xx, yy, Z, alpha=0.3,
                                   levels=np.arange(n_classes + 1) - 0.5,
                                   cmap=cmap, zorder=1)

            ax.set(xlim=xlim, ylim=ylim)
```

现在我们可以查看决策树分类的结果（参见图 44-4）。

```
In [5]: visualize_classifier(DecisionTreeClassifier(), X, y)
```

![pdsh2 4404](img/pdsh2_4404.png)

###### 图 44-4\. 决策树分类的可视化

如果你正在实时运行此笔记本，可以使用在线[附录](https://oreil.ly/etDrN)中包含的辅助脚本来调出决策树构建过程的交互式可视化：

```
In [6]: # helpers_05_08 is found in the online appendix
        import helpers_05_08
        helpers_05_08.plot_tree_interactive(X, y);
Out[6]: interactive(children=(Dropdown(description='depth', index=1, options=(1, 5),
         > value=5), Output()), _dom_classes...
```

请注意，随着深度增加，我们往往会得到形状非常奇怪的分类区域；例如，在深度为五时，黄色和蓝色区域之间有一个又高又瘦的紫色区域。很明显，这与其说是真实、内在数据分布的结果，不如说是数据特定采样或噪声特性的结果。也就是说，这个决策树，即使只有五层深，也明显在我们的数据上过拟合了。

##### 决策树与过拟合

这种过拟合原来是决策树的一个普遍特性：很容易在树中深入过深，从而拟合特定数据的细节，而不是其来源分布的整体特性。观察这种过拟合的另一种方法是查看在不同数据子集上训练的模型——例如，在图 44-5 中，我们训练了两个不同的树，每个树使用原始数据的一半。

![pdsh2 4405](img/pdsh2_4405.png)

###### 图 44-5\. 两个随机决策树的示例^(3)

很明显，在某些地方，两棵树产生了一致的结果（例如，在四个角落），而在其他地方，两棵树给出了非常不同的分类（例如，在任何两个簇之间的区域）。关键的观察是，不一致性往往发生在分类不太确定的地方，因此通过使用*这两棵*树的信息，我们可能会得到更好的结果！

如果你正在实时运行此笔记本，以下函数将允许你交互式地显示在数据随机子集上训练的树的拟合情况：

```
In [7]: # helpers_05_08 is found in the online appendix
        import helpers_05_08
        helpers_05_08.randomized_tree_interactive(X, y)
Out[7]: interactive(children=(Dropdown(description='random_state', options=(0, 100),
         > value=0), Output()), _dom_classes...
```

正如使用两棵树的信息可以改善我们的结果一样，我们可能期望使用许多树的信息会进一步改善我们的结果。

#### 估计器的集成：随机森林

这种多个过拟合估计器可以组合以减少过拟合影响的概念，是一种称为 *bagging* 的集成方法的基础。Bagging 利用一组并行估计器（可能是一个大杂烩），每个估计器都对数据过拟合，然后对结果取平均以找到更好的分类。一组随机化的决策树被称为 *随机森林*。

这种类型的 bagging 分类可以使用 Scikit-Learn 的 `BaggingClassifier` 元估计器手动完成，如下所示（参见图 44-6）。

```
In [8]: from sklearn.tree import DecisionTreeClassifier
        from sklearn.ensemble import BaggingClassifier

        tree = DecisionTreeClassifier()
        bag = BaggingClassifier(tree, n_estimators=100, max_samples=0.8,
                                random_state=1)

        bag.fit(X, y)
        visualize_classifier(bag, X, y)
```

在这个例子中，我们通过使用 80% 训练点的随机子集来拟合每个估计器，从而对数据进行了随机化。在实践中，决策树通过在选择分割方式时注入一些随机性来更有效地随机化：这样每次拟合都使用了所有数据，但拟合结果仍然具有所需的随机性。例如，在确定沿哪个特征进行分割时，随机化的树可能会从前几个特征中选择。你可以在 [Scikit-Learn 文档](https://oreil.ly/4jrv4)和其中的参考文献中阅读更多关于这些随机化策略的技术细节。

![pdsh2 4406](img/pdsh2_4406.png)

###### 图 44-6\. 随机决策树集成的决策边界

在 Scikit-Learn 中，这种优化的随机决策树集成在 `RandomForestClassifier` 估计器中实现，它会自动处理所有随机化。你只需要选择估计器的数量，它就会非常快速地——如果需要，可以并行地——拟合树的集成（参见图 44-7）。

```
In [9]: from sklearn.ensemble import RandomForestClassifier

        model = RandomForestClassifier(n_estimators=100, random_state=0)
        visualize_classifier(model, X, y);
```

![pdsh2 4407](img/pdsh2_4407.png)

###### 图 44-7\. 随机森林的决策边界，它是决策树的优化集成

我们看到，通过对一百个随机扰动模型取平均，我们最终得到一个整体模型，它更接近我们对参数空间应如何分割的直觉。

#### 随机森林回归



在上一节中，我们在分类的背景下讨论了随机森林。随机森林也可以用于回归问题（即处理连续变量而非分类变量）。为此使用的估计器是`RandomForestRegressor`，其语法与我们之前看到的非常相似。

考虑以下数据，它由快速和慢速振荡的组合生成（参见图 44-8）。

```
In [10]: rng = np.random.RandomState(42)
         x = 10 * rng.rand(200)

         def model(x, sigma=0.3):
             fast_oscillation = np.sin(5 * x)
             slow_oscillation = np.sin(0.5 * x)
             noise = sigma * rng.randn(len(x))

             return slow_oscillation + fast_oscillation + noise

         y = model(x)
         plt.errorbar(x, y, 0.3, fmt='o');
```

![pdsh2 4408](img/pdsh2_4408.png)

###### 图 44-8\. 用于随机森林回归的数据

使用随机森林回归器，我们可以找到最佳拟合曲线（图 44-9）。

```
In [11]: from sklearn.ensemble import RandomForestRegressor
         forest = RandomForestRegressor(200)
         forest.fit(x[:, None], y)

         xfit = np.linspace(0, 10, 1000)
         yfit = forest.predict(xfit[:, None])
         ytrue = model(xfit, sigma=0)

         plt.errorbar(x, y, 0.3, fmt='o', alpha=0.5)
         plt.plot(xfit, yfit, '-r');
         plt.plot(xfit, ytrue, '-k', alpha=0.5);
```

![pdsh2 4409](img/pdsh2_4409.png)

###### 图 44-9\. 拟合数据的随机森林模型

这里，真实模型由平滑的灰色曲线表示，而随机森林模型由锯齿状的红色曲线表示。非参数化的随机森林模型足够灵活，能够拟合多周期数据，而无需我们指定一个多周期模型！

#### 示例：用于数字分类的随机森林

在第 38 章中，我们通过一个使用 Scikit-Learn 自带数字数据集的例子进行了讲解。让我们再次使用它，看看随机森林分类器在此上下文中如何应用：

```
In [12]: from sklearn.datasets import load_digits
         digits = load_digits()
         digits.keys()
Out[12]: dict_keys(['data', 'target', 'frame', 'feature_names', 'target_names',
          > 'images', 'DESCR'])
```

为了提醒我们正在查看的内容，我们将可视化前几个数据点（参见图 44-10）。

```
In [13]: # set up the figure
         fig = plt.figure(figsize=(6, 6))  # figure size in inches
         fig.subplots_adjust(left=0, right=1, bottom=0, top=1,
                             hspace=0.05, wspace=0.05)

         # plot the digits: each image is 8x8 pixels
         for i in range(64):
             ax = fig.add_subplot(8, 8, i + 1, xticks=[], yticks=[])
             ax.imshow(digits.images[i], cmap=plt.cm.binary, interpolation='nearest')

             # label the image with the target value
             ax.text(0, 7, str(digits.target[i]))
```

![pdsh2 4410](img/pdsh2_4410.png)

###### 图 44-10\. 数字数据的表示

我们可以使用随机森林对数字进行分类，如下所示：

```
In [14]: from sklearn.model_selection import train_test_split

         Xtrain, Xtest, ytrain, ytest = train_test_split(digits.data, digits.target,
                                                         random_state=0)
         model = RandomForestClassifier(n_estimators=1000)
         model.fit(Xtrain, ytrain)
         ypred = model.predict(Xtest)
```

让我们看看这个分类器的分类报告：

```
In [15]: from sklearn import metrics
         print(metrics.classification_report(ypred, ytest))
Out[15]:               precision    recall  f1-score   support

                    0       1.00      0.97      0.99        38
                    1       0.98      0.98      0.98        43
                    2       0.95      1.00      0.98        42
                    3       0.98      0.96      0.97        46
                    4       0.97      1.00      0.99        37
                    5       0.98      0.96      0.97        49
                    6       1.00      1.00      1.00        52
                    7       1.00      0.96      0.98        50
                    8       0.94      0.98      0.96        46
                    9       0.98      0.98      0.98        47

             accuracy                           0.98       450
            macro avg       0.98      0.98      0.98       450
         weighted avg       0.98      0.98      0.98       450
```

为了更全面，我们绘制混淆矩阵（参见图 44-11）。

```
In [16]: from sklearn.metrics import confusion_matrix
         import seaborn as sns
         mat = confusion_matrix(ytest, ypred)
         sns.heatmap(mat.T, square=True, annot=True, fmt='d',
                     cbar=False, cmap='Blues')
         plt.xlabel('true label')
         plt.ylabel('predicted label');
```

我们发现，一个简单的、未经调优的随机森林就能对数字数据进行相当准确的分类。

![pdsh2 4411](img/pdsh2_4411.png)

###### 图 44-11\. 使用随机森林进行数字分类的混淆矩阵

#### 总结

本章简要介绍了集成估计器的概念，特别是随机森林，它是一种由随机决策树组成的集成方法。随机森林是一种强大的方法，具有以下几个优点：

*   训练和预测都非常快，这得益于底层决策树的简单性。此外，这两项任务都可以直接并行化，因为各个树是完全独立的实体。

*   多棵树允许进行概率分类：估计器之间的多数投票给出了概率估计（在 Scikit-Learn 中可通过`predict_proba`方法访问）。

*   非参数模型极其灵活，因此可以在其他估计器欠拟合的任务上表现良好。

随机森林的一个主要缺点是结果不易解释：也就是说，如果你想得出关于分类模型*意义*的结论，随机森林可能不是最佳选择。

^(1) 生成此图的代码可在[在线附录](https://oreil.ly/xP9ZI)中找到。

^(2) 生成此图的代码可在[在线附录](https://oreil.ly/H4WFg)中找到。

^(3) 生成此图的代码可在[在线附录](https://oreil.ly/PessV)中找到。

### 第 45 章\. 深入：主成分分析

到目前为止，我们一直在深入研究监督学习估计器：那些基于带标签的训练数据预测标签的估计器。现在我们开始研究几种无监督估计器，它们可以在不参考任何已知标签的情况下，突出数据的有趣方面。

在本章中，我们将探讨可能是最广泛使用的无监督算法之一：主成分分析（PCA）。PCA 本质上是一种降维算法，但它也可以作为可视化、噪声过滤、特征提取和工程等工具。在简要讨论 PCA 算法的概念之后，我们将探索几个此类进一步应用的例子。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
```

#### 介绍主成分分析



主成分分析是一种快速灵活的无监督降维方法，我们在第 38 章中曾简要介绍过。通过观察二维数据集，可以最直观地理解其行为。考虑这 200 个数据点（参见图 45-1）。

```
In [2]: rng = np.random.RandomState(1)
        X = np.dot(rng.rand(2, 2), rng.randn(2, 200)).T
        plt.scatter(X[:, 0], X[:, 1])
        plt.axis('equal');
```

![pdsh2 4501](img/pdsh2_4501.png)

###### 图 45-1\. PCA 演示数据

肉眼可见，*x*和*y*变量之间存在近乎线性的关系。这让我们联想到第 42 章中探讨的线性回归数据，但此处的问题设定略有不同：无监督学习问题并非试图从*x*值*预测**y*值，而是试图学习*x*和*y*值之间的*关系*。

在主成分分析中，这种关系通过寻找数据中的*主轴*列表来量化，并使用这些轴来描述数据集。使用 Scikit-Learn 的`PCA`估计器，我们可以如下计算：

```
In [3]: from sklearn.decomposition import PCA
        pca = PCA(n_components=2)
        pca.fit(X)
Out[3]: PCA(n_components=2)
```

拟合过程从数据中学习了一些量，最重要的是成分和解释方差：

```
In [4]: print(pca.components_)
Out[4]: [[-0.94446029 -0.32862557]
         [-0.32862557  0.94446029]]
```

```
In [5]: print(pca.explained_variance_)
Out[5]: [0.7625315 0.0184779]
```

为了理解这些数字的含义，让我们将它们可视化为输入数据上的向量，使用成分定义向量的方向，使用解释方差定义向量的平方长度（参见图 45-2）。

```
In [6]: def draw_vector(v0, v1, ax=None):
            ax = ax or plt.gca()
            arrowprops=dict(arrowstyle='->', linewidth=2,
                            shrinkA=0, shrinkB=0)
            ax.annotate('', v1, v0, arrowprops=arrowprops)

        # plot data
        plt.scatter(X[:, 0], X[:, 1], alpha=0.2)
        for length, vector in zip(pca.explained_variance_, pca.components_):
            v = vector * 3 * np.sqrt(length)
            draw_vector(pca.mean_, pca.mean_ + v)
        plt.axis('equal');
```

![pdsh2 4502](img/pdsh2_4502.png)

###### 图 45-2\. 数据中主轴的可视化

这些向量代表数据的主轴，每个向量的长度表示该轴在描述数据分布时的“重要性”——更准确地说，它是数据投影到该轴上时的方差度量。每个数据点在主轴上的投影就是数据的主成分。

如果我们将这些主成分与原始数据并排绘制，就会看到图 45-3 所示的图表。

![pdsh2 4503](img/pdsh2_4503.png)

###### 图 45-3\. 数据中变换后的主轴^(1)

这种从数据轴到主轴的变换是一种*仿射变换*，意味着它由平移、旋转和均匀缩放组成。

虽然寻找主成分的算法可能看起来只是数学上的好奇心，但它在机器学习和数据探索领域有着非常深远的应用。

##### PCA 作为降维

使用 PCA 进行降维涉及将一个或多个最小的主成分置零，从而得到数据的低维投影，同时保留最大的数据方差。

以下是使用 PCA 作为降维变换的示例：

```
In [7]: pca = PCA(n_components=1)
        pca.fit(X)
        X_pca = pca.transform(X)
        print("original shape:   ", X.shape)
        print("transformed shape:", X_pca.shape)
Out[7]: original shape:    (200, 2)
        transformed shape: (200, 1)
```

变换后的数据已降至一维。为了理解这种降维的效果，我们可以对这个降维后的数据执行逆变换，并将其与原始数据一起绘制（参见图 45-4）。

```
In [8]: X_new = pca.inverse_transform(X_pca)
        plt.scatter(X[:, 0], X[:, 1], alpha=0.2)
        plt.scatter(X_new[:, 0], X_new[:, 1], alpha=0.8)
        plt.axis('equal');
```

![pdsh2 4504](img/pdsh2_4504.png)

###### 图 45-4\. PCA 作为降维的可视化

浅色点是原始数据，深色点是投影后的版本。这清楚地说明了 PCA 降维的含义：沿着最不重要的主轴或多个主轴的信息被移除，只保留具有最高方差的数据成分。被剔除的方差比例（与上图中点围绕直线的分布范围成正比）大致衡量了在此次降维中丢弃了多少“信息”。

这个降维后的数据集在某种意义上“足够好”，能够编码点之间最重要的关系：尽管数据特征数量减少了 50%，但数据点之间的整体关系大部分得以保留。

##### PCA 用于可视化：手写数字

降维的效用在仅二维时可能不完全明显，但在观察高维数据时就变得清晰了。为了说明这一点，让我们快速看一下 PCA 在第 44 章中使用的手写数字数据集上的应用。

我们将从加载数据开始：

```
In [9]: from sklearn.datasets import load_digits
        digits = load_digits()
        digits.data.shape
Out[9]: (1797, 64)
```

回想一下，数字数据集由 8×8 像素的图像组成，这意味着它们是 64 维的。为了直观理解这些点之间的关系，我们可以使用 PCA 将它们投影到更易管理的维度，比如两个维度：

```
In [10]: pca = PCA(2)  # project from 64 to 2 dimensions
         projected = pca.fit_transform(digits.data)
         print(digits.data.shape)
         print(projected.shape)
Out[10]: (1797, 64)
         (1797, 2)
```

我们现在可以绘制每个点的前两个主成分来了解数据，如图 45-5 所示。

```
In [11]: plt.scatter(projected[:, 0], projected[:, 1],
                     c=digits.target, edgecolor='none', alpha=0.5,
                     cmap=plt.cm.get_cmap('rainbow', 10))
         plt.xlabel('component 1')
         plt.ylabel('component 2')
         plt.colorbar();
```

![pdsh2 4505](img/pdsh2_4505.png)

###### 图 45-5\. PCA 应用于手写数字数据

回想一下这些成分的含义：完整数据是一个 64 维的点云，这些点是每个数据点沿着最大方差方向的投影。本质上，我们找到了 64 维空间中的最佳拉伸和旋转，使我们能够在二维中看到数据的布局，而且我们是以无监督的方式完成的——也就是说，没有参考标签。

##### 这些成分意味着什么？



我们可以更进一步，开始探讨降维后的维度*意味着什么*。这种意义可以通过基向量的组合来理解。例如，训练集中的每张图像都由 64 个像素值定义，我们将这个集合称为向量`x`：

`x = [x[1], x[2], x[3]⋯x[64]]`

一种思考方式是基于像素基。也就是说，要构建图像，我们将向量的每个元素乘以其描述的像素，然后将结果相加来构建图像：

`image(x) = x[1] ⋅ (pixel1) + x[2] ⋅ (pixel2) + x[3] ⋅ (pixel3)⋯x[64] ⋅ (pixel64)`

一种想象中降低数据维度的方法是，将除少数几个基向量外的所有基向量置零。例如，如果我们只使用前八个像素，我们得到数据的一个八维投影（图 45-6）。然而，这并不能很好地反映整个图像：我们丢弃了近 90%的像素！

![pdsh2 4506](img/pdsh2_4506.png)

###### 图 45-6. 通过丢弃像素实现的朴素降维^(2)

上面一行面板显示了单个像素，下面一行显示了这些像素对构建图像的累积贡献。仅使用八个像素基分量，我们只能构建 64 像素图像的一小部分。如果我们继续这个序列并使用所有 64 个像素，我们将恢复原始图像。

但逐像素表示并不是基的唯一选择。我们也可以使用其他基函数，每个基函数都包含来自每个像素的一些预定义贡献，并写成类似的形式：

`image(x) = mean + x[1] ⋅ (basis1) + x[2] ⋅ (basis2) + x[3] ⋅ (basis3)⋯`

PCA 可以被视为一个选择最优基函数的过程，使得仅将前几个基函数相加就足以适当地重构数据集中的大部分元素。主成分作为我们数据的低维表示，仅仅是乘以该序列中每个元素的系数。图 45-7 展示了使用均值加上前八个 PCA 基函数重构相同数字的类似描述。

![pdsh2 4507](img/pdsh2_4507.png)

###### 图 45-7. 通过丢弃最不重要的主成分实现的更复杂的降维（与图 45-6 比较）^(3)

与像素基不同，PCA 基允许我们仅用一个均值加上八个分量就能恢复输入图像的显著特征！每个分量中每个像素的量，对应于我们二维示例中向量的方向。这就是 PCA 提供数据低维表示的意义：它发现了一组比输入数据的原生像素基更高效的基函数。

##### 选择分量数量

在实践中使用 PCA 的一个关键部分是能够估计需要多少个分量来描述数据。这可以通过查看累积*解释方差比*作为分量数量的函数来确定（参见图 45-8）。

```python
In [12]: pca = PCA().fit(digits.data)
         plt.plot(np.cumsum(pca.explained_variance_ratio_))
         plt.xlabel('number of components')
         plt.ylabel('cumulative explained variance');
```

这条曲线量化了前*N*个分量包含了多少总 64 维方差。例如，我们看到对于数字数据，前 10 个分量包含大约 75%的方差，而你需要大约 50 个分量来描述接近 100%的方差。

![pdsh2 4508](img/pdsh2_4508.png)

###### 图 45-8. 累积解释方差，衡量 PCA 保留数据内容的程度

这告诉我们，我们的二维投影丢失了很多信息（以解释方差衡量），我们需要大约 20 个分量来保留 90%的方差。查看高维数据集的此图可以帮助你理解其特征中存在的冗余程度。

##### PCA 作为噪声滤波器

PCA 也可以用作噪声数据的滤波方法。其思想是：任何方差远大于噪声影响的分量应该相对不受噪声影响。因此，如果你仅使用最大的主成分子集来重构数据，你应该会优先保留信号并丢弃噪声。

让我们看看这在数字数据上是什么样子。首先，我们将绘制几个无噪声的输入样本（图 45-9）。

```python
In [13]: def plot_digits(data):
             fig, axes = plt.subplots(4, 10, figsize=(10, 4),
                                      subplot_kw={'xticks':[], 'yticks':[]},
                                      gridspec_kw=dict(hspace=0.1, wspace=0.1))
             for i, ax in enumerate(axes.flat):
                 ax.imshow(data[i].reshape(8, 8),
                           cmap='binary', interpolation='nearest',
                           clim=(0, 16))
         plot_digits(digits.data)
```

![pdsh2 4509](img/pdsh2_4509.png)

###### 图 45-9. 无噪声的数字

现在让我们添加一些随机噪声来创建一个有噪声的数据集，并重新绘制它（图 45-10）。

```python
In [14]: rng = np.random.default_rng(42)
         rng.normal(10, 2)
Out[14]: 10.609434159508863
```

```python
In [15]: rng = np.random.default_rng(42)
         noisy = rng.normal(digits.data, 4)
         plot_digits(noisy)
```

![pdsh2 4510](img/pdsh2_4510.png)

###### 图 45-10. 添加了高斯随机噪声的数字

可视化清楚地显示了这种随机噪声的存在。让我们在有噪声的数据上训练一个 PCA 模型，要求投影保留 50%的方差：

```python
In [16]: pca = PCA(0.50).fit(noisy)
         pca.n_components_
Out[16]: 12
```

这里，50%的方差对应于 12 个主成分，而原始特征有 64 个。现在我们计算这些分量，然后使用变换的逆来重构滤波后的数字；图 45-11 显示了结果。

```python
In [17]: components = pca.transform(noisy)
         filtered = pca.inverse_transform(components)
         plot_digits(filtered)
```

![pdsh2 4511](img/pdsh2_4511.png)

###### 图 45-11. 使用 PCA“去噪”后的数字

这种信号保留/噪声滤波特性使得 PCA 成为一个非常有用的特征选择程序——例如，与其在非常高维的数据上训练分类器，你不如在低维的主成分表示上训练分类器，这将自动起到过滤输入中随机噪声的作用。

##### 示例：特征脸



之前我们探讨了一个使用 PCA 投影作为特征选择器，结合支持向量机进行人脸识别的示例（参见第 43 章）。现在，我们将回顾并进一步探讨其中涉及的内容。回想一下，我们使用的是通过 Scikit-Learn 提供的“野外标记人脸”（LFW）数据集：

```
In [18]: from sklearn.datasets import fetch_lfw_people
         faces = fetch_lfw_people(min_faces_per_person=60)
         print(faces.target_names)
         print(faces.images.shape)
Out[18]: ['Ariel Sharon' 'Colin Powell' 'Donald Rumsfeld' 'George W Bush'
          'Gerhard Schroeder' 'Hugo Chavez' 'Junichiro Koizumi' 'Tony Blair']
         (1348, 62, 47)
```

让我们看看跨越这个数据集的主轴。由于这是一个大型数据集，我们将在`PCA`估计器中使用`"random"`特征值求解器：它使用一种随机方法，以牺牲一些精度为代价，比标准方法更快地近似前*N*个主成分。这种权衡对于高维数据（此处维度接近 3000）很有用。我们将查看前 150 个成分：

```
In [19]: pca = PCA(150, svd_solver='randomized', random_state=42)
         pca.fit(faces.data)
Out[19]: PCA(n_components=150, random_state=42, svd_solver='randomized')
```

在这种情况下，可视化与前几个主成分相关的图像会很有趣（这些成分在技术上被称为*特征向量*，因此这类图像通常被称为*特征脸*；正如你在图 45-12 中看到的，它们听起来有多怪异，看起来就有多怪异）：

```
In [20]: fig, axes = plt.subplots(3, 8, figsize=(9, 4),
                                  subplot_kw={'xticks':[], 'yticks':[]},
                                  gridspec_kw=dict(hspace=0.1, wspace=0.1))
         for i, ax in enumerate(axes.flat):
             ax.imshow(pca.components_[i].reshape(62, 47), cmap='bone')
```

![pdsh2 4512](img/pdsh2_4512.png)

###### 图 45-12. 从 LFW 数据集学习到的特征脸可视化

结果非常有趣，让我们洞察到图像的变化方式：例如，前几个特征脸（从左上角开始）似乎与面部光照角度有关，而后面的主向量似乎在提取某些特征，如眼睛、鼻子和嘴唇。让我们看看这些成分的累积方差，以了解投影保留了多少数据信息（参见图 45-13）。

```
In [21]: plt.plot(np.cumsum(pca.explained_variance_ratio_))
         plt.xlabel('number of components')
         plt.ylabel('cumulative explained variance');
```

![pdsh2 4513](img/pdsh2_4513.png)

###### 图 45-13. LFW 数据的累积解释方差

我们选择的 150 个成分仅占方差的 90%多一点。这让我们相信，使用这 150 个成分，我们可以恢复数据的大部分本质特征。为了更具体地说明这一点，我们可以将输入图像与从这 150 个成分重建的图像进行比较（参见图 45-14）。

```
In [22]: # Compute the components and projected faces
         pca = pca.fit(faces.data)
         components = pca.transform(faces.data)
         projected = pca.inverse_transform(components)
```

```
In [23]: # Plot the results
         fig, ax = plt.subplots(2, 10, figsize=(10, 2.5),
                                subplot_kw={'xticks':[], 'yticks':[]},
                                gridspec_kw=dict(hspace=0.1, wspace=0.1))
         for i in range(10):
             ax[0, i].imshow(faces.data[i].reshape(62, 47), cmap='binary_r')
             ax[1, i].imshow(projected[i].reshape(62, 47), cmap='binary_r')

         ax[0, 0].set_ylabel('full-dim\ninput')
         ax[1, 0].set_ylabel('150-dim\nreconstruction');
```

![pdsh2 4514](img/pdsh2_4514.png)

###### 图 45-14. LFW 数据的 150 维 PCA 重建

这里顶行显示的是输入图像，而底行显示的是仅从约 3000 个初始特征中的 150 个重建的图像。这个可视化清楚地说明了为什么第 43 章中使用的 PCA 特征选择如此成功：尽管它将数据的维度降低了近 20 倍，但投影后的图像包含足够的信息，我们可能通过肉眼就能识别出每张图像中的个体。这意味着我们的分类算法只需要在 150 维数据上进行训练，而不是 3000 维数据，这根据我们选择的特定算法，可以带来更高效的分类。

#### 总结

在本章中，我们探讨了使用主成分分析进行降维、高维数据可视化、噪声过滤以及高维数据中的特征选择。由于其多功能性和可解释性，PCA 已被证明在各种环境和学科中都是有效的。对于任何高维数据集，我倾向于从 PCA 开始，以可视化点之间的关系（就像我们对数字数据所做的那样），理解数据中的主要方差（就像我们对特征脸所做的那样），并理解内在维度（通过绘制解释方差比）。当然，PCA 并非对每个高维数据集都有用，但它提供了一条直接而有效的途径来洞察高维数据。

PCA 的主要弱点是它往往受数据中异常值的影响很大。因此，已经开发了几种 PCA 的稳健变体，其中许多通过迭代丢弃被初始成分描述不佳的数据点来发挥作用。Scikit-Learn 在`sklearn.decomposition`子模块中包含了许多有趣的 PCA 变体；一个例子是`SparsePCA`，它引入了一个正则化项（参见第 42 章），用于强制成分的稀疏性。

在接下来的章节中，我们将探讨其他基于 PCA 思想的无监督学习方法。

^(1) 生成此图的代码可在[在线附录](https://oreil.ly/VmpjC)中找到。

^(2) 生成此图的代码可在[在线附录](https://oreil.ly/ixfc1)中找到。

^(3) 生成此图的代码可在[在线附录](https://oreil.ly/WSe0T)中找到。

### 第 46 章. 深入：流形学习

在上一章中，我们看到了 PCA 如何用于降维，在保持点之间基本关系的同时减少数据集的特征数量。虽然 PCA 灵活、快速且易于解释，但当数据中存在*非线性*关系时，它的表现并不好，我们很快就会看到一些例子。

为了解决这个缺陷，我们可以转向*流形学习算法*——一类无监督估计器，旨在将数据集描述为嵌入在高维空间中的低维流形。当你想到流形时，我建议想象一张纸：这是一个生活在我们熟悉的三维世界中的二维物体。



在流形学习的术语中，你可以将这张纸视为嵌入在三维空间中的二维流形。在三维空间中旋转、重新定向或拉伸这张纸并不会改变其平坦的几何特性：这类操作类似于线性嵌入。如果你弯曲、卷曲或揉皱这张纸，它仍然是一个二维流形，但嵌入到三维空间的方式不再是线性的。流形学习算法旨在学习纸张根本的二维特性，即使它被扭曲以填充三维空间。

我们将在此探讨多种流形方法，并深入研究其中的一个子集：多维缩放（`MDS`）、局部线性嵌入（`LLE`）和等距映射（`Isomap`）。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

#### 流形学习：“HELLO”

为了更清晰地理解这些概念，让我们首先生成一些可用于定义流形的二维数据。以下是一个创建“HELLO”形状数据的函数：

```
In [2]: def make_hello(N=1000, rseed=42):
            # 创建一个带有“HELLO”文本的图；保存为 PNG
            fig, ax = plt.subplots(figsize=(4, 1))
            fig.subplots_adjust(left=0, right=1, bottom=0, top=1)
            ax.axis('off')
            ax.text(0.5, 0.4, 'HELLO', va='center', ha='center',
                    weight='bold', size=85)
            fig.savefig('hello.png')
            plt.close(fig)

            # 打开此 PNG 并从中绘制随机点
            from matplotlib.image import imread
            data = imread('hello.png')[::-1, :, 0].T
            rng = np.random.RandomState(rseed)
            X = rng.rand(4 * N, 2)
            i, j = (X * data.shape).astype(int).T
            mask = (data[i, j] < 1)
            X = X[mask]
            X[:, 0] *= (data.shape[0] / data.shape[1])
            X = X[:N]
            return X[np.argsort(X[:, 0])]
```

让我们调用该函数并可视化生成的数据（图 46-1）。

```
In [3]: X = make_hello(1000)
        colorize = dict(c=X[:, 0], cmap=plt.cm.get_cmap('rainbow', 5))
        plt.scatter(X[:, 0], X[:, 1], **colorize)
        plt.axis('equal');
```

输出是二维的，由以“HELLO”形状绘制的点组成。这种数据形式将帮助我们直观地看到这些算法的作用。

![pdsh2 4601](img/pdsh2_4601.png)

###### 图 46-1\. 用于流形学习的数据

#### 多维缩放

观察这样的数据，我们可以看到数据集的特定 *x* 和 *y* 值选择并非数据最基本描述：我们可以缩放、缩小或旋转数据，而“HELLO”形状仍然清晰可见。例如，如果我们使用旋转矩阵旋转数据，*x* 和 *y* 值会改变，但数据本质上仍然是相同的（参见 图 46-2）。

```
In [4]: def rotate(X, angle):
            theta = np.deg2rad(angle)
            R = [[np.cos(theta), np.sin(theta)],
                 [-np.sin(theta), np.cos(theta)]]
            return np.dot(X, R)

        X2 = rotate(X, 20) + 5
        plt.scatter(X2[:, 0], X2[:, 1], **colorize)
        plt.axis('equal');
```

![pdsh2 4602](img/pdsh2_4602.png)

###### 图 46-2\. 旋转后的数据集

这证实了 *x* 和 *y* 值对于数据中的关系并非根本。在这种情况下，根本的是数据集中每个点之间的*距离*。一种常见的表示方法是使用距离矩阵：对于 *N* 个点，我们构建一个 *N* × *N* 数组，其中条目 (*i*, *j*) 包含点 *i* 和点 *j* 之间的距离。让我们使用 Scikit-Learn 高效的 `pairwise_distances` 函数为原始数据计算这个矩阵：

```
In [5]: from sklearn.metrics import pairwise_distances
        D = pairwise_distances(X)
        D.shape
Out[5]: (1000, 1000)
```

正如所承诺的，对于我们的 *N*=1,000 个点，我们得到了一个 1,000 × 1,000 的矩阵，可以如图所示进行可视化（参见 图 46-3）。

```
In [6]: plt.imshow(D, zorder=2, cmap='viridis', interpolation='nearest')
        plt.colorbar();
```

![pdsh2 4603](img/pdsh2_4603.png)

###### 图 46-3\. 点之间成对距离的可视化

如果我们类似地为旋转和平移后的数据构建距离矩阵，我们会发现它是相同的：

```
In [7]: D2 = pairwise_distances(X2)
        np.allclose(D, D2)
Out[7]: True
```

这个距离矩阵为我们提供了一种对旋转和平移不变的数据表示，但 图 46-3 中矩阵的可视化并不完全直观。在所示的表示中，我们失去了数据中有趣结构的任何可见迹象：我们之前看到的“HELLO”。

此外，虽然从 (*x*, *y*) 坐标计算这个距离矩阵很直接，但将距离转换回 *x* 和 *y* 坐标则相当困难。这正是多维缩放算法旨在解决的问题：给定点之间的距离矩阵，它恢复数据的 *D* 维坐标表示。让我们看看它如何应用于我们的距离矩阵，使用 `precomputed` 不相似性来指定我们传递的是距离矩阵（图 46-4）。

```
In [8]: from sklearn.manifold import MDS
        model = MDS(n_components=2, dissimilarity='precomputed', random_state=1701)
        out = model.fit_transform(D)
        plt.scatter(out[:, 0], out[:, 1], **colorize)
        plt.axis('equal');
```

![pdsh2 4604](img/pdsh2_4604.png)

###### 图 46-4\. 基于成对距离计算的 MDS 嵌入

`MDS` 算法恢复了我们数据的一种可能的二维坐标表示，*仅*使用描述数据点之间关系的 *N* × *N* 距离矩阵。

##### MDS 作为流形学习

当我们考虑到距离矩阵可以从*任何*维度的数据计算出来时，这一点的用处变得更加明显。因此，例如，我们不是简单地在二维平面中旋转数据，而是可以使用以下函数将其投影到三维空间（本质上是之前使用的旋转矩阵的三维推广）：

```
In [9]: def random_projection(X, dimension=3, rseed=42):
            assert dimension >= X.shape[1]
            rng = np.random.RandomState(rseed)
            C = rng.randn(dimension, dimension)
            e, V = np.linalg.eigh(np.dot(C, C.T))
            return np.dot(X, V[:X.shape[1]])

        X3 = random_projection(X, 3)
        X3.shape
Out[9]: (1000, 3)
```

让我们可视化这些点，看看我们正在处理什么（图 46-5）。

```
In [10]: from mpl_toolkits import mplot3d
         ax = plt.axes(projection='3d')
         ax.scatter3D(X3[:, 0], X3[:, 1], X3[:, 2],
                      **colorize);
```

![pdsh2 4605](img/pdsh2_4605.png)

###### 图 46-5\. 线性嵌入到三维空间的数据

我们现在可以要求 `MDS` 估计器输入这个三维数据，计算距离矩阵，然后确定该距离矩阵的最佳二维嵌入。结果恢复了原始数据的表示，如 图 46-6 所示。



```
In [11]: model = MDS(n_components=2, random_state=1701)
         out3 = model.fit_transform(X3)
         plt.scatter(out3[:, 0], out3[:, 1], **colorize)
         plt.axis('equal');
```

这本质上就是流形学习估计器的目标：给定高维嵌入数据，它寻求数据的低维表示，同时保留数据内部的某些关系。在 MDS 的情况下，保留的量是每对点之间的距离。

![pdsh2 4606](img/pdsh2_4606.png)

###### 图 46-6. 三维数据的 MDS 嵌入在旋转和反射后恢复了输入数据

##### 非线性嵌入：MDS 的失败之处

我们到目前为止的讨论都考虑了*线性*嵌入，这本质上是将数据通过旋转、平移和缩放映射到更高维空间。MDS 失效的地方在于嵌入是非线性的——也就是说，当它超越了这组简单的操作时。考虑以下嵌入，它将输入数据扭曲成三维空间中的“S”形：

```
In [12]: def make_hello_s_curve(X):
             t = (X[:, 0] - 2) * 0.75 * np.pi
             x = np.sin(t)
             y = X[:, 1]
             z = np.sign(t) * (np.cos(t) - 1)
             return np.vstack((x, y, z)).T

         XS = make_hello_s_curve(X)
```

这同样是三维数据，但正如我们在图 46-7 中看到的，嵌入要复杂得多。

```
In [13]: from mpl_toolkits import mplot3d
         ax = plt.axes(projection='3d')
         ax.scatter3D(XS[:, 0], XS[:, 1], XS[:, 2],
                      **colorize);
```

![pdsh2 4607](img/pdsh2_4607.png)

###### 图 46-7. 非线性嵌入到三维空间的数据

数据点之间的基本关系仍然存在，但这次数据是以非线性方式变换的：它被包裹成了“S”形。

如果我们尝试在这个数据上使用简单的 MDS 算法，它无法“解开”这个非线性嵌入，我们就会丢失嵌入流形中的基本关系（参见图 46-8）。

```
In [14]: from sklearn.manifold import MDS
         model = MDS(n_components=2, random_state=2)
         outS = model.fit_transform(XS)
         plt.scatter(outS[:, 0], outS[:, 1], **colorize)
         plt.axis('equal');
```

![pdsh2 4608](img/pdsh2_4608.png)

###### 图 46-8. 应用于非线性数据的 MDS 算法；它未能恢复底层结构

最佳的二维*线性*嵌入并没有解开 S 曲线，而是丢弃了原始的 y 轴。

#### 非线性流形：局部线性嵌入

我们该如何前进？退一步看，问题的根源在于 MDS 在构建嵌入时试图保留远距离点之间的距离。但如果我们修改算法，使其只保留近距离点之间的距离呢？由此产生的嵌入将更接近我们想要的结果。

从视觉上看，我们可以将其理解为图 46-9 所示。

这里每条淡线代表嵌入中应保留的距离。左侧是 MDS 使用的模型表示：它试图保留数据集中每对点之间的距离。右侧是一种称为*局部线性嵌入*的流形学习算法使用的模型表示：它不是保留*所有*距离，而是只试图保留*相邻点*之间的距离（在这种情况下，是每个点的最近 100 个邻居）。

思考左图，我们可以理解 MDS 为何失败：无法在充分保留两点之间每条线段长度的同时展开数据。另一方面，右图的情况看起来更乐观一些。我们可以想象以一种保持线段长度大致相同的方式展开数据。这正是 LLE 所做的，它通过全局优化一个反映此逻辑的代价函数来实现。

![pdsh2 4609](img/pdsh2_4609.png)

###### 图 46-9. MDS 和 LLE 中点之间连接的表示^(1)

LLE 有多种变体；这里我们将使用*改进的 LLE*算法来恢复嵌入的二维流形。通常，改进的 LLE 在恢复定义良好且变形极小的流形方面优于其他变体（参见图 46-10）。

```
In [15]: from sklearn.manifold import LocallyLinearEmbedding
         model = LocallyLinearEmbedding(
             n_neighbors=100, n_components=2,
             method='modified', eigen_solver='dense')
         out = model.fit_transform(XS)

         fig, ax = plt.subplots()
         ax.scatter(out[:, 0], out[:, 1], **colorize)
         ax.set_ylim(0.15, -0.15);
```

与我们原始的流形相比，结果仍然有些变形，但它捕捉到了数据中的基本关系！

![pdsh2 4610](img/pdsh2_4610.png)

###### 图 46-10. 局部线性嵌入可以从非线性嵌入的输入中恢复底层数据

#### 关于流形方法的一些思考

尽管这些例子可能很有说服力，但在实践中，流形学习技术往往非常挑剔，很少用于简单定性可视化高维数据以外的任何用途。

以下是流形学习的一些特定挑战，它们与 PCA 相比都表现不佳：

*   在流形学习中，没有好的框架来处理缺失数据。相比之下，PCA 中有直接的迭代方法来处理缺失数据。

*   在流形学习中，数据中的噪声可能会“短路”流形并极大地改变嵌入。相比之下，PCA 自然地从最重要的成分中过滤噪声。

*   流形嵌入结果通常高度依赖于所选的邻居数量，并且通常没有可靠的定量方法来选择最佳邻居数量。相比之下，PCA 不涉及这样的选择。

*   在流形学习中，全局最优的输出维度数很难确定。相比之下，PCA 让你可以根据解释方差来找到输出维度数。

*   在流形学习中，嵌入维度的含义并不总是清晰的。在 PCA 中，主成分具有非常清晰的含义。

*   在流形学习中，流形方法的计算成本按*O*[*N*²]或*O*[*N*³]缩放。对于 PCA，存在随机化方法，通常快得多（尽管对于一些更具可扩展性的流形学习实现，请参见[*megaman*包](https://oreil.ly/VLBly)）。

综上所述，流形学习方法相对于 PCA 的唯一明显优势是它们能够保留数据中的非线性关系；因此，我倾向于在首先使用 PCA 探索数据之后，再使用流形方法进行探索。

Scikit-Learn 实现了除 LLE 和 Isomap（我们在前面几章中使用过，并将在下一节中介绍）之外的几种常见流形学习变体：Scikit-Learn 文档有一个[很好的讨论和比较](https://oreil.ly/tFzS5)。根据我自己的经验，我会给出以下建议：

*   对于像我们之前看到的 S 曲线这样的玩具问题，LLE 及其变体（特别是改进的 LLE）表现非常好。这在`sklearn.manifold.LocallyLinearEmbedding`中实现。




对于来自现实世界的高维数据，LLE 通常效果不佳，而 Isomap 似乎通常能产生更有意义的嵌入。这在`sklearn.manifold.Isomap`中实现。

对于高度聚类的数据，*t-分布随机邻域嵌入*（t-SNE）似乎效果非常好，尽管与其他方法相比可能非常慢。这在`sklearn.manifold.TSNE`中实现。

如果你有兴趣了解这些方法的工作原理，我建议在本节的数据上运行每种方法。

#### 示例：在人脸数据上使用 Isomap

流形学习常用于理解高维数据点之间的关系。高维数据的一个常见例子是图像：例如，一组每张有 1,000 像素的图像可以被视为 1,000 维空间中的点集，其中每张图像中每个像素的亮度定义了该维度的坐标。

为了说明，让我们在“野外标记人脸”数据集的一些数据上应用 Isomap，我们之前在第 43 章和第 45 章中见过这个数据集。运行此命令将下载数据集并将其缓存在你的主目录中以供后续使用：

```
In [16]: from sklearn.datasets import fetch_lfw_people
         faces = fetch_lfw_people(min_faces_per_person=30)
         faces.data.shape
Out[16]: (2370, 2914)
```

我们有 2,370 张图像，每张有 2,914 个像素。换句话说，这些图像可以被视为 2,914 维空间中的数据点！

让我们显示其中几张图像，以提醒我们正在处理什么（参见图 46-11）。

```
In [17]: fig, ax = plt.subplots(4, 8, subplot_kw=dict(xticks=[], yticks=[]))
         for i, axi in enumerate(ax.flat):
             axi.imshow(faces.images[i], cmap='gray')
```

![pdsh2 4611](img/pdsh2_4611.png)

###### 图 46-11\. 输入人脸示例

当我们在第 45 章中遇到这些数据时，我们的目标本质上是压缩：使用主成分从低维表示中重建输入。

PCA 足够通用，我们也可以在此上下文中使用它，我们希望绘制 2,914 维数据的低维嵌入，以了解图像之间的基本关系。让我们再次查看解释方差比，它将告诉我们需要多少线性特征来描述数据（参见图 46-12）。

```
In [18]: from sklearn.decomposition import PCA
         model = PCA(100, svd_solver='randomized').fit(faces.data)
         plt.plot(np.cumsum(model.explained_variance_ratio_))
         plt.xlabel('n components')
         plt.ylabel('cumulative variance');
```

![pdsh2 4612](img/pdsh2_4612.png)

###### 图 46-12\. PCA 投影的累积方差

我们看到，对于这些数据，需要近 100 个主成分才能保留 90%的方差。这告诉我们，数据本质上是高维的——它无法仅用几个成分进行线性描述。

当出现这种情况时，像 LLE 和 Isomap 这样的非线性流形嵌入可能会有所帮助。我们可以使用之前展示的相同模式在这些人脸数据上计算 Isomap 嵌入：

```
In [19]: from sklearn.manifold import Isomap
         model = Isomap(n_components=2)
         proj = model.fit_transform(faces.data)
         proj.shape
Out[19]: (2370, 2)
```

输出是所有输入图像的二维投影。为了更好地理解投影告诉了我们什么，让我们定义一个函数，该函数将在投影位置输出图像缩略图：

```
In [20]: from matplotlib import offsetbox

         def plot_components(data, model, images=None, ax=None,
                             thumb_frac=0.05, cmap='gray'):
             ax = ax or plt.gca()

             proj = model.fit_transform(data)
             ax.plot(proj[:, 0], proj[:, 1], '.k')

             if images is not None:
                 min_dist_2 = (thumb_frac * max(proj.max(0) - proj.min(0))) ** 2
                 shown_images = np.array([2 * proj.max(0)])
                 for i in range(data.shape[0]):
                     dist = np.sum((proj[i] - shown_images) ** 2, 1)
                     if np.min(dist) < min_dist_2:
                         # don't show points that are too close
                         continue
                     shown_images = np.vstack([shown_images, proj[i]])
                     imagebox = offsetbox.AnnotationBbox(
                         offsetbox.OffsetImage(images[i], cmap=cmap),
                                               proj[i])
                     ax.add_artist(imagebox)
```

现在调用此函数，我们可以在图 46-13 中看到结果。

```
In [21]: fig, ax = plt.subplots(figsize=(10, 10))
         plot_components(faces.data,
                         model=Isomap(n_components=2),
                         images=faces.images[:, ::2, ::2])
```

![pdsh2 4613](img/pdsh2_4613.png)

###### 图 46-13\. LFW 数据的 Isomap 嵌入

结果很有趣。前两个 Isomap 维度似乎描述了全局图像特征：图像从左到右的整体亮度，以及人脸从下到上的大致朝向。这为我们提供了一个很好的视觉指示，展示了数据中的一些基本特征。

从这里，我们可以继续对这些数据进行分类（也许使用流形特征作为分类算法的输入），就像我们在第 43 章中所做的那样。

#### 示例：可视化数字数据中的结构

作为使用流形学习进行可视化的另一个例子，让我们看看 MNIST 手写数字数据集。这类似于我们在第 44 章中看到的数字数据集，但每张图像的像素要多得多。可以使用 Scikit-Learn 工具从[*http://openml.org*](http://openml.org)下载：

```
In [22]: from sklearn.datasets import fetch_openml
         mnist = fetch_openml('mnist_784')
         mnist.data.shape
Out[22]: (70000, 784)
```

该数据集包含 70,000 张图像，每张有 784 个像素（即图像是 28×28）。像之前一样，我们可以查看前几张图像（参见图 46-14）。

```
In [23]: mnist_data = np.asarray(mnist.data)
         mnist_target = np.asarray(mnist.target, dtype=int)

         fig, ax = plt.subplots(6, 8, subplot_kw=dict(xticks=[], yticks=[]))
         for i, axi in enumerate(ax.flat):
             axi.imshow(mnist_data[1250 * i].reshape(28, 28), cmap='gray_r')
```

![pdsh2 4614](img/pdsh2_4614.png)

###### 图 46-14\. MNIST 数字示例

这让我们了解了数据集中书写风格的多样性。

让我们计算整个数据的流形学习投影。为了速度，这里我们只使用 1/30 的数据，大约 2,000 个点（由于流形学习相对较差的扩展性，我发现几千个样本是在进行完整计算之前进行快速探索的一个很好的起点）。图 46-15 显示了结果。

```
In [24]: # Use only 1/30 of the data: full dataset takes a long time!
         data = mnist_data[::30]
         target = mnist_target[::30]

         model = Isomap(n_components=2)
         proj = model.fit_transform(data)

         plt.scatter(proj[:, 0], proj[:, 1], c=target,
                                 cmap=plt.cm.get_cmap('jet', 10))
         plt.colorbar(ticks=range(10))
         plt.clim(-0.5, 9.5);
```




![pdsh2 4615](img/pdsh2_4615.png)

###### 图 46-15. MNIST 数字数据的等距映射嵌入

生成的散点图显示了数据点之间的部分关系，但显得有些拥挤。我们可以通过一次只观察单个数字来获得更深入的见解（参见图 46-16）。

```
In [25]: # Choose 1/4 of the "1" digits to project
         data = mnist_data[mnist_target == 1][::4]

         fig, ax = plt.subplots(figsize=(10, 10))
         model = Isomap(n_neighbors=5, n_components=2, eigen_solver='dense')
         plot_components(data, model, images=data.reshape((-1, 28, 28)),
                         ax=ax, thumb_frac=0.05, cmap='gray_r')
```

![pdsh2 4616](img/pdsh2_4616.png)

###### 图 46-16. 仅针对 MNIST 数据集中数字 1 的等距映射嵌入

结果让你了解了数字 1 在数据集中可能呈现的多种形态。数据在投影空间中沿着一条宽阔的曲线分布，这条曲线似乎勾勒出了数字的走向。当你沿着图表向上移动时，你会发现带有“帽子”和/或“底座”的数字 1，尽管这些在数据集中非常稀疏。这种投影使我们能够识别出存在数据问题的异常值：例如，相邻数字的片段混入了提取的图像中。

现在，这本身对于数字分类任务可能没有直接用处，但它确实帮助我们理解了数据，并可能为我们提供如何继续前进的思路——例如，在构建分类流程之前，我们可能希望如何预处理数据。

^(1) 生成此图的代码可在[在线附录](https://oreil.ly/gu4iE)中找到。

### 第 47 章. 深入探讨：k-Means 聚类

在前面的章节中，我们探索了用于降维的无监督机器学习模型。现在，我们将转向另一类无监督机器学习模型：聚类算法。聚类算法旨在从数据的特性中学习，找到点组的最优划分或离散标签。

Scikit-Learn 及其他地方提供了许多聚类算法，但也许最容易理解的是一种称为 *k-means 聚类* 的算法，它在 `sklearn.cluster.KMeans` 中实现。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

#### 介绍 k-Means

*k*-means 算法在一个未标记的多维数据集中搜索预定数量的聚类。它通过一个关于最优聚类是什么样子的简单概念来实现这一点：

*   *聚类中心* 是属于该聚类的所有点的算术平均值。

*   每个点都比其他聚类中心更接近其自身的聚类中心。

这两个假设是 *k*-means 模型的基础。我们很快将深入探讨算法*如何*得出这个解决方案，但现在让我们先看一个简单的数据集，并查看 *k*-means 的结果。

首先，让我们生成一个包含四个不同簇的二维数据集。为了强调这是一个无监督算法，我们将在可视化中省略标签（参见图 47-1）。

```
In [2]: from sklearn.datasets import make_blobs
        X, y_true = make_blobs(n_samples=300, centers=4,
                               cluster_std=0.60, random_state=0)
        plt.scatter(X[:, 0], X[:, 1], s=50);
```

![pdsh2 4701](img/pdsh2_4701.png)

###### 图 47-1. 用于演示聚类的数据

肉眼观察，相对容易地就能挑出四个聚类。*k*-means 算法会自动完成此操作，并且在 Scikit-Learn 中使用典型的估计器 API：

```
In [3]: from sklearn.cluster import KMeans
        kmeans = KMeans(n_clusters=4)
        kmeans.fit(X)
        y_kmeans = kmeans.predict(X)
```

让我们通过绘制按这些标签着色的数据来可视化结果（图 47-2）。我们还将绘制由 *k*-means 估计器确定的聚类中心：

```
In [4]: plt.scatter(X[:, 0], X[:, 1], c=y_kmeans, s=50, cmap='viridis')

        centers = kmeans.cluster_centers_
        plt.scatter(centers[:, 0], centers[:, 1], c='black', s=200);
```

好消息是，*k*-means 算法（至少在这个简单案例中）将点分配到聚类的方式与我们肉眼观察分配的方式非常相似。但你可能想知道这个算法是如何如此快速地找到这些聚类的：毕竟，聚类分配的可能组合数量随数据点数量呈指数增长——穷举搜索将非常、非常昂贵。幸运的是，我们不需要进行这样的穷举搜索：相反，*k*-means 的典型方法涉及一种称为 *期望最大化* 的直观迭代方法。

![pdsh2 4702](img/pdsh2_4702.png)

###### 图 47-2. k-means 聚类中心，聚类由颜色指示

#### 期望最大化

期望最大化（E–M）是一种强大的算法，在数据科学的多种场景中都会出现。*k*-means 是该算法一个特别简单且易于理解的应用；我们将在此简要介绍。简而言之，这里的期望最大化方法包含以下步骤：

1.  猜测一些聚类中心。

2.  重复直到收敛：

    1.  *E 步*：将点分配到最近的聚类中心。

    2.  *M 步*：将聚类中心设置为其分配点的均值。

这里的 *E 步* 或 *期望步* 之所以得名，是因为它涉及更新我们对每个点所属聚类的期望。*M 步* 或 *最大化步* 之所以得名，是因为它涉及最大化定义聚类中心位置的某个适应度函数——在这种情况下，该最大化是通过取每个聚类中数据的简单平均值来实现的。

关于该算法的文献浩如烟海，但可以总结如下：在典型情况下，每次重复 E 步和 M 步都会得到对聚类特征更好的估计。

我们可以如图 47-3 所示来可视化该算法。对于此处显示的特定初始化，聚类仅在三次迭代后就收敛了。（有关此图的交互式版本，请参阅在线[附录](https://oreil.ly/wFnok)中的代码。）

![pdsh2 4703](img/pdsh2_4703.png)

###### 图 47-3. k-means 的 E–M 算法可视化^(1)

*k*-means 算法足够简单，我们可以用几行代码来编写它。以下是一个非常基础的实现（参见图 47-4）。

```
In [5]: from sklearn.metrics import pairwise_distances_argmin

        def find_clusters(X, n_clusters, rseed=2):
            # 1. Randomly choose clusters
            rng = np.random.RandomState(rseed)
            i = rng.permutation(X.shape[0])[:n_clusters]
            centers = X[i]

            while True:
                # 2a. Assign labels based on closest center
                labels = pairwise_distances_argmin(X, centers)

                # 2b. Find new centers from means of points
                new_centers = np.array([X[labels == i].mean(0)
                                        for i in range(n_clusters)])

                # 2c. Check for convergence
                if np.all(centers == new_centers):
                    break
                centers = new_centers

            return centers, labels

        centers, labels = find_clusters(X, 4)
        plt.scatter(X[:, 0], X[:, 1], c=labels,
                    s=50, cmap='viridis');
```

![pdsh2 4704](img/pdsh2_4704.png)



###### 图 47-4. 使用 k-means 标注的数据

大多数经过充分测试的实现，在底层会比这做得更多，但前面的函数给出了期望最大化方法的要点。在使用期望最大化算法时，有几个注意事项需要了解：

可能无法达到全局最优结果

首先，尽管 E–M 过程保证在每一步都能改进结果，但并不能保证它会导向*全局*最佳解决方案。例如，如果我们在简单过程中使用不同的随机种子，特定的初始猜测会导致较差的结果（参见图 47-5）。

```
In [6]: centers, labels = find_clusters(X, 4, rseed=0)
        plt.scatter(X[:, 0], X[:, 1], c=labels,
                    s=50, cmap='viridis');
```

![pdsh2 4705](img/pdsh2_4705.png)

###### 图 47-5. k-means 中收敛不佳的一个例子

这里 E–M 方法已经收敛，但并未收敛到全局最优配置。因此，通常会使用多个初始猜测来运行算法，Scikit-Learn 默认就是这样做的（数量由 `n_init` 参数设置，默认为 10）。

必须预先选择聚类数量

*k*-means 的另一个常见挑战是，你必须告诉它你期望有多少个聚类：它无法从数据中学习聚类数量。例如，如果我们要求算法识别六个聚类，它会愉快地进行并找到最佳的六个聚类，如图 40-1 所示：

```
In [7]: labels = KMeans(6, random_state=0).fit_predict(X)
        plt.scatter(X[:, 0], X[:, 1], c=labels,
                    s=50, cmap='viridis');
```

![pdsh2 4706](img/pdsh2_4706.png)

###### 图 47-6. 聚类数量选择不当的一个例子

结果是否有意义是一个难以明确回答的问题；一种相当直观但此处不再深入讨论的方法称为[轮廓分析](https://oreil.ly/xybmq)。

或者，你可能会使用更复杂的聚类算法，它对每个聚类数量的适应度有更好的定量度量（例如，高斯混合模型；参见第 48 章），或者它*能够*选择合适的聚类数量（例如，DBSCAN、均值漂移或亲和传播，所有这些都在 `sklearn.cluster` 子模块中可用）。

k-means 仅限于线性聚类边界

*k*-means 的基本模型假设（点会更接近其自身聚类中心而非其他中心）意味着，如果聚类具有复杂的几何形状，该算法通常会无效。

特别是，*k*-means 聚类之间的边界总是线性的，这意味着对于更复杂的边界它会失败。考虑以下数据，以及通过典型 *k*-means 方法找到的聚类标签（参见图 47-7）。

```
In [8]: from sklearn.datasets import make_moons
        X, y = make_moons(200, noise=.05, random_state=0)
```

```
In [9]: labels = KMeans(2, random_state=0).fit_predict(X)
        plt.scatter(X[:, 0], X[:, 1], c=labels,
                    s=50, cmap='viridis');
```

![pdsh2 4707](img/pdsh2_4707.png)

###### 图 47-7. k-means 在非线性边界上的失败

这种情况让人想起第 43 章中的讨论，我们使用核变换将数据投影到更高维度，在那里线性分离是可能的。我们可以想象使用同样的技巧来让 *k*-means 发现非线性边界。

这种核化 *k*-means 的一个版本在 Scikit-Learn 的 `SpectralClustering` 估计器中实现。它使用最近邻图来计算数据的更高维表示，然后使用 *k*-means 算法分配标签（参见图 47-8）。

```
In [10]: from sklearn.cluster import SpectralClustering
         model = SpectralClustering(n_clusters=2,
                                    affinity='nearest_neighbors',
                                    assign_labels='kmeans')
         labels = model.fit_predict(X)
         plt.scatter(X[:, 0], X[:, 1], c=labels,
                     s=50, cmap='viridis');
```

![pdsh2 4708](img/pdsh2_4708.png)

###### 图 47-8. SpectralClustering 学习到的非线性边界

我们看到，通过这种核变换方法，核化 *k*-means 能够找到聚类之间更复杂的非线性边界。

对于大量样本，k-means 可能很慢

因为 *k*-means 的每次迭代都必须访问数据集中的每个点，所以随着样本数量的增长，该算法可能相对较慢。你可能会想，是否可以放宽每次迭代都使用所有数据的要求；例如，你可能只使用数据的子集在每一步更新聚类中心。这就是基于批处理的 *k*-means 算法背后的思想，其中一种形式在 `sklearn.cluster.MiniBatchKMeans` 中实现。其接口与标准 `KMeans` 相同；我们将在继续讨论时看到一个使用示例。

#### 示例

注意算法的这些限制，我们可以在各种情况下利用 *k*-means 的优势。现在让我们看几个例子。

##### 示例 1：在数字上使用 k-Means

首先，让我们看看在第 44 和 45 章中看到的相同简单数字数据上应用 *k*-means。这里我们将尝试使用 *k*-means 来识别相似的数字，*而不使用原始标签信息*；这可能类似于从一个你没有任何*先验*标签信息的新数据集中提取意义的第一步。

我们将从加载数据集开始，然后找到聚类。回想一下，数字数据集包含 1,797 个样本，每个样本有 64 个特征，其中 64 个特征中的每一个都是 8 × 8 图像中一个像素的亮度：

```
In [11]: from sklearn.datasets import load_digits
         digits = load_digits()
         digits.data.shape
Out[11]: (1797, 64)
```

聚类可以像我们之前那样执行：

```
In [12]: kmeans = KMeans(n_clusters=10, random_state=0)
         clusters = kmeans.fit_predict(digits.data)
         kmeans.cluster_centers_.shape
Out[12]: (10, 64)
```

结果是 64 维空间中的 10 个聚类。注意聚类中心本身是 64 维点，可以被解释为代表聚类中的“典型”数字。让我们看看这些聚类中心是什么样子（参见图 47-9）。

```
In [13]: fig, ax = plt.subplots(2, 5, figsize=(8, 3))
         centers = kmeans.cluster_centers_.reshape(10, 8, 8)
         for axi, center in zip(ax.flat, centers):
             axi.set(xticks=[], yticks=[])
             axi.imshow(center, interpolation='nearest', cmap=plt.cm.binary)
```

![pdsh2 4709](img/pdsh2_4709.png)

###### 图 47-9. k-means 学习到的聚类中心

我们看到，*即使没有标签*，`KMeans` 也能找到中心是可识别数字的聚类，可能除了 1 和 8。

因为 *k*-means 对聚类的身份一无所知，所以 0–9 的标签可能是置换过的。我们可以通过将每个学习到的聚类标签与聚类中找到的真实标签进行匹配来修正这一点：

```
In [14]: from scipy.stats import mode

         labels = np.zeros_like(clusters)
         for i in range(10):
             mask = (clusters == i)
             labels[mask] = mode(digits.target[mask])[0]
```



现在我们可以检查无监督聚类在发现数据中相似数字方面的准确性：

```
In [15]: from sklearn.metrics import accuracy_score
         accuracy_score(digits.target, labels)
Out[15]: 0.7935447968836951
```

仅使用一个简单的*k*-均值算法，我们就为 80%的输入数字找到了正确的分组！让我们查看一下混淆矩阵，可视化结果见图 47-10。

```
In [16]: from sklearn.metrics import confusion_matrix
         import seaborn as sns
         mat = confusion_matrix(digits.target, labels)
         sns.heatmap(mat.T, square=True, annot=True, fmt='d',
                     cbar=False, cmap='Blues',
                     xticklabels=digits.target_names,
                     yticklabels=digits.target_names)
         plt.xlabel('true label')
         plt.ylabel('predicted label');
```

![pdsh2 4710](img/pdsh2_4710.png)

###### 图 47-10. k-均值分类器的混淆矩阵

正如我们从之前可视化的聚类中心所预期的那样，主要的混淆点在于数字八和一之间。但这仍然表明，使用*k*-均值，我们基本上可以构建一个*无需参考任何已知标签*的数字分类器！

为了更有趣，让我们尝试更进一步。我们可以在执行*k*-均值之前，使用 t-分布随机邻域嵌入算法（在第 46 章中提到）来预处理数据。t-SNE 是一种非线性嵌入算法，特别擅长保留聚类内的点。让我们看看它的效果：

```
In [17]: from sklearn.manifold import TSNE

         # Project the data: this step will take several seconds
         tsne = TSNE(n_components=2, init='random',
                     learning_rate='auto',random_state=0)
         digits_proj = tsne.fit_transform(digits.data)

         # Compute the clusters
         kmeans = KMeans(n_clusters=10, random_state=0)
         clusters = kmeans.fit_predict(digits_proj)

         # Permute the labels
         labels = np.zeros_like(clusters)
         for i in range(10):
             mask = (clusters == i)
             labels[mask] = mode(digits.target[mask])[0]

         # Compute the accuracy
         accuracy_score(digits.target, labels)
Out[17]: 0.9415692821368948
```

分类准确率达到了 94%，*且未使用标签*。这就是谨慎使用无监督学习的力量：它可以从数据集中提取出可能难以通过手工或肉眼提取的信息。

##### 示例 2：用于颜色压缩的 k-均值

聚类的一个有趣应用是图像中的颜色压缩（此示例改编自 Scikit-Learn 的[“使用 K-均值进行颜色量化”](https://oreil.ly/TwsxU)）。例如，想象你有一张包含数百万种颜色的图像。在大多数图像中，大量颜色是未使用的，图像中的许多像素具有相似甚至相同的颜色。

例如，考虑图 47-11 中显示的图像，它来自 Scikit-Learn 的`datasets`模块（要使其工作，你需要安装`PIL` Python 包）：^(2)

```
In [18]: # Note: this requires the PIL package to be installed
         from sklearn.datasets import load_sample_image
         china = load_sample_image("china.jpg")
         ax = plt.axes(xticks=[], yticks=[])
         ax.imshow(china);
```

![pdsh2 4711](img/pdsh2_4711.png)

###### 图 47-11. 输入图像

图像本身存储在一个大小为`(height, width, RGB)`的三维数组中，包含从 0 到 255 的整数表示的红/蓝/绿分量：

```
In [19]: china.shape
Out[19]: (427, 640, 3)
```

我们可以将这组像素视为三维颜色空间中的一个点云。我们将数据重塑为`[n_samples, n_features]`，并将颜色缩放至 0 到 1 之间：

```
In [20]: data = china / 255.0  # use 0...1 scale
         data = data.reshape(-1, 3)
         data.shape
Out[20]: (273280, 3)
```

我们可以在这个颜色空间中可视化这些像素，为了效率，使用 10,000 个像素的子集（见图 47-12）。

```
In [21]: def plot_pixels(data, title, colors=None, N=10000):
             if colors is None:
                 colors = data

             # choose a random subset
             rng = np.random.default_rng(0)
             i = rng.permutation(data.shape[0])[:N]
             colors = colors[i]
             R, G, B = data[i].T

             fig, ax = plt.subplots(1, 2, figsize=(16, 6))
             ax[0].scatter(R, G, color=colors, marker='.')
             ax[0].set(xlabel='Red', ylabel='Green', xlim=(0, 1), ylim=(0, 1))

             ax[1].scatter(R, B, color=colors, marker='.')
             ax[1].set(xlabel='Red', ylabel='Blue', xlim=(0, 1), ylim=(0, 1))

             fig.suptitle(title, size=20);
```

```
In [22]: plot_pixels(data, title='Input color space: 16 million possible colors')
```

![pdsh2 4712](img/pdsh2_4712.png)

###### 图 47-12. 像素在 RGB 颜色空间中的分布^(3)

现在，让我们使用跨像素空间的*k*-均值聚类，将这 1600 万种颜色减少到仅 16 种颜色。由于我们处理的是非常大的数据集，我们将使用小批量*k*-均值，它在数据子集上操作以计算结果（如图 47-13 所示），比标准*k*-均值算法快得多：

```
In [23]: from sklearn.cluster import MiniBatchKMeans
         kmeans = MiniBatchKMeans(16)
         kmeans.fit(data)
         new_colors = kmeans.cluster_centers_[kmeans.predict(data)]

         plot_pixels(data, colors=new_colors,
                     title="Reduced color space: 16 colors")
```

![pdsh2 4713](img/pdsh2_4713.png)

###### 图 47-13. RGB 颜色空间中的 16 个聚类^(4)

结果是对原始像素的重新着色，其中每个像素被分配其最近聚类中心的颜色。在图像空间而非像素空间中绘制这些新颜色，向我们展示了这种效果（见图 47-14）。

```
In [24]: china_recolored = new_colors.reshape(china.shape)

         fig, ax = plt.subplots(1, 2, figsize=(16, 6),
                                subplot_kw=dict(xticks=[], yticks=[]))
         fig.subplots_adjust(wspace=0.05)
         ax[0].imshow(china)
         ax[0].set_title('Original Image', size=16)
         ax[1].imshow(china_recolored)
         ax[1].set_title('16-color Image', size=16);
```

![pdsh2 4714](img/pdsh2_4714.png)

###### 图 47-14. 全彩图像（左）与 16 色图像（右）的比较

最右侧面板中确实丢失了一些细节，但整体图像仍然易于识别。就存储原始数据所需的字节数而言，右侧图像实现了约 100 万倍的压缩因子！当然，这种方法无法达到像 JPEG 这样的专用图像压缩方案的保真度，但该示例展示了使用*k*-均值等无监督方法进行创新思考的力量。

^(1) 生成此图的代码可在[在线附录](https://oreil.ly/yo6GV)中找到。

^(2) 有关此图及后续图像的彩色版本，请参见本书的[在线版本](https://oreil.ly/PDSH_GitHub)。

^(3) 此图的完整尺寸版本可在[GitHub](https://oreil.ly/PDSH_GitHub)上找到。



### 第 48 章 深入探讨：高斯混合模型

上一章探讨的*k*均值聚类模型简单且相对易于理解，但其简单性在实际应用中带来了挑战。特别是，*k*均值的非概率性质及其使用到聚类中心的简单距离来分配聚类成员的方式，导致其在许多现实场景中表现不佳。本章我们将探讨高斯混合模型，它可以被视为*k*均值背后思想的扩展，但也可以成为超越简单聚类的强大估计工具。

我们首先进行标准导入：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

#### 动机：k 均值的弱点

让我们看看*k*均值的一些弱点，并思考如何改进聚类模型。正如我们在上一章所看到的，对于简单、分离良好的数据，*k*均值能找到合适的聚类结果。

例如，如果我们有简单的数据团块，*k*均值算法可以快速地以一种与我们肉眼观察非常接近的方式标记这些聚类（参见图 48-1）。

```
In [2]: # Generate some data
        from sklearn.datasets import make_blobs
        X, y_true = make_blobs(n_samples=400, centers=4,
                               cluster_std=0.60, random_state=0)
        X = X[:, ::-1] # flip axes for better plotting
```

```
In [3]: # Plot the data with k-means labels
        from sklearn.cluster import KMeans
        kmeans = KMeans(4, random_state=0)
        labels = kmeans.fit(X).predict(X)
        plt.scatter(X[:, 0], X[:, 1], c=labels, s=40, cmap='viridis');
```

![pdsh2 4801](img/pdsh2_4801.png)

###### 图 48-1. 简单数据的 k 均值标签

从直观的角度来看，我们可能期望某些点的聚类分配比其他点更确定：例如，两个中间聚类之间似乎存在非常轻微的重叠，以至于我们可能无法完全确信它们之间点的聚类分配。不幸的是，*k*均值模型没有内在的概率或聚类分配不确定性度量（尽管可能可以使用 bootstrap 方法来估计这种不确定性）。为此，我们必须考虑将模型泛化。

思考*k*均值模型的一种方式是，它在每个聚类的中心放置一个圆（或在更高维度中是一个超球体），其半径由聚类中最远的点定义。这个半径在训练集内充当聚类分配的硬性截止：任何在此圆之外的点都不被视为该聚类的成员。我们可以用以下函数可视化这个聚类模型（参见图 48-2）。

```
In [4]: from sklearn.cluster import KMeans
        from scipy.spatial.distance import cdist

        def plot_kmeans(kmeans, X, n_clusters=4, rseed=0, ax=None):
            labels = kmeans.fit_predict(X)

            # plot the input data
            ax = ax or plt.gca()
            ax.axis('equal')
            ax.scatter(X[:, 0], X[:, 1], c=labels, s=40, cmap='viridis', zorder=2)

            # plot the representation of the KMeans model
            centers = kmeans.cluster_centers_
            radii = [cdist(X[labels == i], [center]).max()
                     for i, center in enumerate(centers)]
            for c, r in zip(centers, radii):
                ax.add_patch(plt.Circle(c, r, ec='black', fc='lightgray',
                                        lw=3, alpha=0.5, zorder=1))
```

```
In [5]: kmeans = KMeans(n_clusters=4, random_state=0)
        plot_kmeans(kmeans, X)
```

![pdsh2 4802](img/pdsh2_4802.png)

###### 图 48-2. k 均值模型隐含的圆形聚类

对于*k*均值的一个重要观察是，这些聚类模型*必须是圆形的*：*k*均值没有内置的方法来处理细长或椭圆形的聚类。因此，例如，如果我们取相同的数据并对其进行变换，聚类分配最终会变得混乱，正如你在图 48-3 中看到的那样。

```
In [6]: rng = np.random.RandomState(13)
        X_stretched = np.dot(X, rng.randn(2, 2))

        kmeans = KMeans(n_clusters=4, random_state=0)
        plot_kmeans(kmeans, X_stretched)
```

![pdsh2 4803](img/pdsh2_4803.png)

###### 图 48-3. k 均值对非圆形聚类的糟糕表现

肉眼观察，我们认识到这些变换后的聚类是非圆形的，因此圆形聚类将是一个糟糕的拟合。然而，*k*均值不够灵活，无法考虑这一点，并试图将数据强行拟合成四个圆形聚类。这导致了聚类分配的混合，其中生成的圆相互重叠：特别注意此图的右下角。人们可能想象通过使用 PCA（参见第 45 章）预处理数据来解决这个特定情况，但在实践中，无法保证这种全局操作会使各个组圆形化。

*k*均值的这两个缺点——其在聚类形状上的缺乏灵活性和缺乏概率性聚类分配——意味着对于许多数据集（尤其是低维数据集），它可能无法达到你所期望的性能。

你可能想象通过泛化*k*均值模型来解决这些弱点：例如，你可以通过比较每个点到*所有*聚类中心的距离，而不仅仅是最近的那个，来度量聚类分配的不确定性。你也可以想象允许聚类边界是椭圆而不是圆，以考虑非圆形聚类。事实证明，这是另一种聚类模型——高斯混合模型的两个基本组成部分。

#### 泛化 E–M：高斯混合模型

高斯混合模型试图找到最能建模任何输入数据集的多维高斯概率分布的混合。在最简单的情况下，GMM 可以用于以与*k*均值相同的方式查找聚类（参见图 48-4）。

```
In [7]: from sklearn.mixture import GaussianMixture
        gmm = GaussianMixture(n_components=4).fit(X)
        labels = gmm.predict(X)
        plt.scatter(X[:, 0], X[:, 1], c=labels, s=40, cmap='viridis');
```

![pdsh2 4804](img/pdsh2_4804.png)

###### 图 48-4. 数据的高斯混合模型标签

但由于 GMM 在底层包含一个概率模型，因此也可以找到概率性的聚类分配——在 Scikit-Learn 中，这是通过`predict_proba`方法完成的。这返回一个大小为`[n_samples, n_clusters]`的矩阵，衡量任何点属于给定聚类的概率：

```
In [8]: probs = gmm.predict_proba(X)
        print(probs[:5].round(3))
Out[8]: [[0.    0.531 0.469 0.   ]
         [0.    0.    0.    1.   ]
         [0.    0.    0.    1.   ]
         [0.    1.    0.    0.   ]
         [0.    0.    0.    1.   ]]
```

我们可以通过例如使每个点的大小与其预测的确定性成正比来可视化这种不确定性；查看图 48-5，我们可以看到，正是聚类边界上的点反映了这种聚类分配的不确定性：



```
In [9]: size = 50 * probs.max(1) ** 2  # 平方操作用于强调差异
        plt.scatter(X[:, 0], X[:, 1], c=labels, cmap='viridis', s=size);
```

![pdsh2 4805](img/pdsh2_4805.png)

###### 图 48-5. GMM 概率标签：概率由点的大小表示

在底层，高斯混合模型与 *k*-means 非常相似：它使用一种期望最大化方法，其定性过程如下：

1.  为位置和形状选择初始猜测。

2.  重复直到收敛：

    1.  *E 步*：对于每个点，找到编码其属于每个簇的概率的权重。

    2.  *M 步*：对于每个簇，利用*所有*数据点及其权重，更新其位置、归一化和形状。

其结果是，每个簇不再与一个边界清晰的球体相关联，而是与一个平滑的高斯模型相关联。正如 *k*-means 的期望最大化方法一样，该算法有时可能会错过全局最优解，因此在实践中通常使用多次随机初始化。

让我们创建一个函数，通过根据 GMM 输出绘制椭圆来帮助我们可视化 GMM 簇的位置和形状：

```
In [10]: from matplotlib.patches import Ellipse

         def draw_ellipse(position, covariance, ax=None, **kwargs):
             """根据给定的位置和协方差绘制椭圆"""
             ax = ax or plt.gca()

             # 将协方差转换为主轴
             if covariance.shape == (2, 2):
                 U, s, Vt = np.linalg.svd(covariance)
                 angle = np.degrees(np.arctan2(U[1, 0], U[0, 0]))
                 width, height = 2 * np.sqrt(s)
             else:
                 angle = 0
                 width, height = 2 * np.sqrt(covariance)

             # 绘制椭圆
             for nsig in range(1, 4):
                 ax.add_patch(Ellipse(position, nsig * width, nsig * height,
                                      angle, **kwargs))

         def plot_gmm(gmm, X, label=True, ax=None):
             ax = ax or plt.gca()
             labels = gmm.fit(X).predict(X)
             if label:
                 ax.scatter(X[:, 0], X[:, 1], c=labels, s=40, cmap='viridis',
                            zorder=2)
             else:
                 ax.scatter(X[:, 0], X[:, 1], s=40, zorder=2)
             ax.axis('equal')

             w_factor = 0.2 / gmm.weights_.max()
             for pos, covar, w in zip(gmm.means_, gmm.covariances_, gmm.weights_):
                 draw_ellipse(pos, covar, alpha=w * w_factor)
```

有了这个函数，我们可以看看四分量 GMM 为我们的初始数据提供了什么（参见图 48-6）。

```
In [11]: gmm = GaussianMixture(n_components=4, random_state=42)
         plot_gmm(gmm, X)
```

![pdsh2 4806](img/pdsh2_4806.png)

###### 图 48-6. 存在圆形簇时的四分量 GMM

类似地，我们可以使用 GMM 方法来拟合我们拉伸的数据集；允许使用完全协方差，该模型甚至可以拟合非常细长、拉伸的簇，正如我们在图 48-7 中看到的。

```
In [12]: gmm = GaussianMixture(n_components=4, covariance_type='full',
                               random_state=42)
         plot_gmm(gmm, X_stretched)
```

![pdsh2 4807](img/pdsh2_4807.png)

###### 图 48-7. 存在非圆形簇时的四分量 GMM

这清楚地表明，GMM 解决了之前遇到的 *k*-means 的两个主要实际问题。

#### 选择协方差类型

如果你查看前面拟合的细节，你会看到 `covariance_type` 选项在每个拟合中设置不同。这个超参数控制每个簇形状的自由度；对于任何给定的问题，仔细设置它至关重要。默认值是 `covariance_type="diag"`，这意味着簇在每个维度上的大小可以独立设置，生成的椭圆被约束为与坐标轴对齐。`covariance_type="spherical"` 是一个稍微简单和更快的模型，它约束簇的形状使得所有维度相等。生成的聚类将具有与 *k*-means 相似的特征，尽管不完全等同。一个更复杂且计算成本更高的模型（尤其是随着维度数量的增加）是使用 `covariance_type="full"`，它允许每个簇被建模为具有任意方向的椭圆。图 48-8 展示了单个簇的这三种选择。

![pdsh2 4808](img/pdsh2_4808.png)

###### 图 48-8. GMM 协方差类型可视化^(1)

#### 高斯混合模型作为密度估计

尽管 GMM 通常被归类为聚类算法，但从根本上说，它是一种*密度估计算法*。也就是说，GMM 拟合某些数据的结果在技术上不是一个聚类模型，而是一个描述数据分布的生成概率模型。

作为一个例子，考虑一些由 Scikit-Learn 的 `make_moons` 函数生成的数据，该函数在第 47 章中介绍（参见图 48-9）。

```
In [13]: from sklearn.datasets import make_moons
         Xmoon, ymoon = make_moons(200, noise=.05, random_state=0)
         plt.scatter(Xmoon[:, 0], Xmoon[:, 1]);
```

![pdsh2 4809](img/pdsh2_4809.png)

###### 图 48-9. GMM 应用于具有非线性边界的簇

如果我们尝试用一个作为聚类模型的二分量 GMM 来拟合它，结果并不是特别有用（参见图 48-10）。

```
In [14]: gmm2 = GaussianMixture(n_components=2, covariance_type='full',
                                random_state=0)
         plot_gmm(gmm2, Xmoon)
```

![pdsh2 4810](img/pdsh2_4810.png)

###### 图 48-10. 二分量 GMM 拟合非线性簇

但如果我们改用更多的分量并忽略簇标签，我们会发现拟合结果更接近输入数据（参见图 48-11）。

```
In [15]: gmm16 = GaussianMixture(n_components=16, covariance_type='full',
                                 random_state=0)
         plot_gmm(gmm16, Xmoon, label=False)
```

![pdsh2 4811](img/pdsh2_4811.png)

###### 图 48-11. 使用多个 GMM 簇来建模点的分布

这里，16 个高斯分量的混合不是为了找到分离的数据簇，而是为了建模输入数据的整体*分布*。这是分布的生成模型，意味着 GMM 给出了生成与输入分布相似的新随机数据的配方。例如，这里是从这个拟合我们原始数据的 16 分量 GMM 中抽取的 400 个新点（参见图 48-12）。

```
In [16]: Xnew, ynew = gmm16.sample(400)
         plt.scatter(Xnew[:, 0], Xnew[:, 1]);
```

![pdsh2 4812](img/pdsh2_4812.png)

###### 图 48-12. 从 16 分量 GMM 中抽取的新数据

GMM 作为一种灵活的手段，可以方便地建模任意多维数据分布。
```



高斯混合模型（GMM）作为一种生成模型，为我们提供了一种确定给定数据集最优成分数的自然方法。生成模型本质上是数据集的概率分布，因此我们可以简单地评估模型下数据的*似然度*，并使用交叉验证来避免过拟合。另一种校正过拟合的方法是使用某些分析准则调整模型似然度，例如[赤池信息准则（AIC）](https://oreil.ly/BmH9X)或[贝叶斯信息准则（BIC）](https://oreil.ly/Ewivh)。Scikit-Learn 的`GaussianMixture`估计器实际上内置了计算这两种准则的方法，因此使用这种方法非常容易操作。

让我们看看我们的月牙数据集的 AIC 和 BIC 与 GMM 成分数的关系（参见图 48-13）。

```python
In [17]: n_components = np.arange(1, 21)
         models = [GaussianMixture(n, covariance_type='full',
                                   random_state=0).fit(Xmoon)
                   for n in n_components]

         plt.plot(n_components, [m.bic(Xmoon) for m in models], label='BIC')
         plt.plot(n_components, [m.aic(Xmoon) for m in models], label='AIC')
         plt.legend(loc='best')
         plt.xlabel('n_components');
```

![pdsh2 4813](img/pdsh2_4813.png)

###### 图 48-13. 用于选择 GMM 成分数的 AIC 和 BIC 可视化

最优聚类数是使 AIC 或 BIC 最小化的值，具体取决于我们希望使用哪种近似。AIC 告诉我们，我们之前选择的 16 个成分可能太多了：大约 8-12 个成分会是更好的选择。正如这类问题的典型情况，BIC 推荐一个更简单的模型。

请注意重要的一点：这种成分数的选择衡量的是 GMM 作为*密度估计器*的效果，而不是它作为*聚类算法*的效果。我建议你主要将 GMM 视为密度估计器，仅在简单数据集内有充分理由时才将其用于聚类。

#### 示例：使用 GMM 生成新数据

我们刚刚看到了一个使用 GMM 作为生成模型以从输入数据定义的分布中创建新样本的简单例子。在这里，我们将沿着这个思路，从我们之前使用过的标准数字语料库中生成*新的手写数字*。

首先，让我们使用 Scikit-Learn 的数据工具加载数字数据：

```python
In [18]: from sklearn.datasets import load_digits
         digits = load_digits()
         digits.data.shape
Out[18]: (1797, 64)
```

接下来，让我们绘制前 50 个数字，以回顾我们正在处理的内容（参见图 48-14）。

```python
In [19]: def plot_digits(data):
             fig, ax = plt.subplots(5, 10, figsize=(8, 4),
                                    subplot_kw=dict(xticks=[], yticks=[]))
             fig.subplots_adjust(hspace=0.05, wspace=0.05)
             for i, axi in enumerate(ax.flat):
                 im = axi.imshow(data[i].reshape(8, 8), cmap='binary')
                 im.set_clim(0, 16)
         plot_digits(digits.data)
```

![pdsh2 4814](img/pdsh2_4814.png)

###### 图 48-14. 手写数字输入

我们有近 1800 个 64 维的数字，我们可以在这些数据上构建一个 GMM 来生成更多数字。GMM 在如此高维的空间中可能难以收敛，因此我们将首先对数据使用一个可逆的降维算法。这里我们将使用一个直接的 PCA，要求它保留投影数据中 99%的方差：

```python
In [20]: from sklearn.decomposition import PCA
         pca = PCA(0.99, whiten=True)
         data = pca.fit_transform(digits.data)
         data.shape
Out[20]: (1797, 41)
```

结果是 41 维，减少了近 1/3，几乎没有信息损失。给定这个投影数据，让我们使用 AIC 来衡量我们应该使用的 GMM 成分数（参见图 48-15）。

```python
In [21]: n_components = np.arange(50, 210, 10)
         models = [GaussianMixture(n, covariance_type='full', random_state=0)
                   for n in n_components]
         aics = [model.fit(data).aic(data) for model in models]
         plt.plot(n_components, aics);
```

![pdsh2 4815](img/pdsh2_4815.png)

###### 图 48-15. 用于选择合适 GMM 成分数的 AIC 曲线

看起来大约 140 个成分使 AIC 最小化；我们将使用这个模型。让我们快速将其拟合到数据并确认它已收敛：

```python
In [22]: gmm = GaussianMixture(140, covariance_type='full', random_state=0)
         gmm.fit(data)
         print(gmm.converged_)
Out[22]: True
```

现在我们可以使用 GMM 作为生成模型，在这个 41 维的投影空间中抽取 100 个新点的样本：

```python
In [23]: data_new, label_new = gmm.sample(100)
         data_new.shape
Out[23]: (100, 41)
```

最后，我们可以使用 PCA 对象的逆变换来构建新的数字（参见图 48-16）。

```python
In [24]: digits_new = pca.inverse_transform(data_new)
         plot_digits(digits_new)
```

![pdsh2 4816](img/pdsh2_4816.png)

###### 图 48-16. 从 GMM 估计器的底层模型中随机抽取的“新”数字

结果在很大程度上看起来像是来自数据集的合理数字！

思考一下我们在这里所做的：给定手写数字的样本，我们对该数据的分布进行了建模，使得我们可以从数据中生成全新的数字样本：这些是“手写数字”，它们在原始数据集中并不单独出现，而是捕捉了由混合模型建模的输入数据的一般特征。这样的数字生成模型可以作为贝叶斯生成分类器的一个组成部分，证明非常有用，正如我们将在下一章中看到的那样。

^(1) 生成此图的代码可以在[在线附录](https://oreil.ly/MLsk8)中找到。

### 第 49 章. 深入：核密度估计

在第 48 章中，我们介绍了高斯混合模型，这是一种介于聚类估计器和密度估计器之间的混合体。回想一下，密度估计器是一种算法，它接受一个*D*维数据集，并产生该数据所来自的*D*维概率分布的估计。GMM 算法通过将密度表示为高斯分布的加权和来实现这一点。*核密度估计*（KDE）在某种意义上是一种将高斯混合思想推向逻辑极致的算法：它使用一个由*每个点*一个高斯成分组成的混合，从而产生一个本质上非参数的密度估计器。在本章中，我们将探讨 KDE 的动机和用途。

我们从标准导入开始：

```python
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

#### 核密度估计的动机：直方图

如前所述，密度估计器是一种旨在建模生成数据集的概率分布的算法。对于一维数据，你可能已经熟悉一种简单的密度估计器：直方图。直方图将数据划分为离散的区间，计算落入每个区间的点数，然后以直观的方式可视化结果。

例如，让我们创建一些来自两个正态分布的数据：



```
In [2]: def make_data(N, f=0.3, rseed=1):
            rand = np.random.RandomState(rseed)
            x = rand.randn(N)
            x[int(f * N):] += 5
            return x

        x = make_data(1000)
```

我们之前已经看到，标准的基于计数的直方图可以通过`plt.hist`函数创建。通过指定直方图的`density`参数，我们最终得到一个归一化的直方图，其中柱子的高度不再反映计数，而是反映概率密度（参见图 49-1）。

```
In [3]: hist = plt.hist(x, bins=30, density=True)
```

![pdsh2 4901](img/pdsh2_4901.png)

###### 图 49-1\. 从正态分布组合中抽取的数据

请注意，对于等宽分箱，这种归一化只是改变了 y 轴的刻度，而相对高度与基于计数构建的直方图基本相同。选择这种归一化是为了使直方图下的总面积等于 1，我们可以通过查看直方图函数的输出来确认这一点：

```
In [4]: density, bins, patches = hist
        widths = bins[1:] - bins[:-1]
        (density * widths).sum()
Out[4]: 1.0
```

使用直方图作为密度估计器的问题之一在于，分箱大小和位置的选择可能导致具有定性不同特征的表示。例如，如果我们查看只有 20 个点的数据版本，绘制分箱的方式可能导致对数据的完全不同的解释！考虑这个例子，可视化在图 49-2 中。

```
In [5]: x = make_data(20)
        bins = np.linspace(-5, 10, 10)
```

```
In [6]: fig, ax = plt.subplots(1, 2, figsize=(12, 4),
                               sharex=True, sharey=True,
                               subplot_kw={'xlim':(-4, 9),
                                           'ylim':(-0.02, 0.3)})
        fig.subplots_adjust(wspace=0.05)
        for i, offset in enumerate([0.0, 0.6]):
            ax[i].hist(x, bins=bins + offset, density=True)
            ax[i].plot(x, np.full_like(x, -0.01), '|k',
                       markeredgewidth=1)
```

![pdsh2 4902](img/pdsh2_4902.png)

###### 图 49-2\. 直方图的问题：分箱位置会影响解释

在左边，直方图清楚地表明这是一个双峰分布。在右边，我们看到一个带有长尾的单峰分布。如果不看前面的代码，你可能不会猜到这两个直方图是基于相同的数据构建的。考虑到这一点，你如何相信直方图所传达的直觉？我们又该如何改进呢？

退一步讲，我们可以将直方图视为一堆方块，我们在每个分箱中将一个方块堆叠在数据集中的每个点之上。让我们直接查看这一点（参见图 49-3）。

```
In [7]: fig, ax = plt.subplots()
        bins = np.arange(-3, 8)
        ax.plot(x, np.full_like(x, -0.1), '|k',
                markeredgewidth=1)
        for count, edge in zip(*np.histogram(x, bins)):
            for i in range(count):
                ax.add_patch(plt.Rectangle(
                    (edge, i), 1, 1, ec='black', alpha=0.5))
        ax.set_xlim(-4, 8)
        ax.set_ylim(-0.2, 8)
Out[7]: (-0.2, 8.0)
```

![pdsh2 4903](img/pdsh2_4903.png)

###### 图 49-3\. 直方图作为方块堆

我们两种分箱的问题源于这样一个事实：方块堆的高度通常反映的不是附近点的实际密度，而是分箱与数据点对齐方式的巧合。点与其方块之间的这种错位是此处看到的直方图结果不佳的一个潜在原因。但是，如果不是将方块与*分箱*对齐堆叠，而是将方块与*它们所代表的点*对齐堆叠呢？如果我们这样做，方块将不会对齐，但我们可以将它们在 x 轴上每个位置的贡献相加来找到结果。让我们尝试一下（参见图 49-4）。

```
In [8]: x_d = np.linspace(-4, 8, 2000)
        density = sum((abs(xi - x_d) < 0.5) for xi in x)

        plt.fill_between(x_d, density, alpha=0.5)
        plt.plot(x, np.full_like(x, -0.1), '|k', markeredgewidth=1)

        plt.axis([-4, 8, -0.2, 8]);
```

![pdsh2 4904](img/pdsh2_4904.png)

###### 图 49-4\. 一个“直方图”，其中方块以每个单独的点为中心；这是核密度估计的一个例子

结果看起来有点乱，但它比标准直方图更能稳健地反映实际数据特征。尽管如此，粗糙的边缘在美学上并不令人愉悦，也没有反映数据的任何真实属性。为了平滑它们，我们可能决定用平滑函数（如高斯函数）替换每个位置的方块。让我们在每个点使用标准正态曲线代替方块（参见图 49-5）。

```
In [9]: from scipy.stats import norm
        x_d = np.linspace(-4, 8, 1000)
        density = sum(norm(xi).pdf(x_d) for xi in x)

        plt.fill_between(x_d, density, alpha=0.5)
        plt.plot(x, np.full_like(x, -0.1), '|k', markeredgewidth=1)

        plt.axis([-4, 8, -0.2, 5]);
```

![pdsh2 4905](img/pdsh2_4905.png)

###### 图 49-5\. 使用高斯核的核密度估计

这个平滑后的图，在每个输入点的位置贡献一个高斯分布，更准确地反映了数据分布的形状，并且方差更小（即，对采样差异的响应变化更小）。

我们在最后两个图中得到的是所谓的一维核密度估计：我们在每个点的位置放置了一个“核”——前者是方形或平顶帽状核，后者是高斯核——并将它们的和用作密度的估计。有了这个直觉，我们现在将更详细地探讨核密度估计。

#### 实践中的核密度估计

核密度估计的自由参数是*核*，它指定了放置在每个点的分布的形状，以及*核带宽*，它控制每个点核的大小。在实践中，有许多核可用于核密度估计：特别是，Scikit-Learn 的 KDE 实现支持六种核，你可以在文档的[“密度估计”部分](https://oreil.ly/2Ae4a)中阅读相关内容。

虽然 Python 中有几个版本的 KDE 实现（特别是在 SciPy 和`statsmodels`包中），但我更喜欢使用 Scikit-Learn 的版本，因为它高效且灵活。它在`sklearn.neighbors.KernelDensity`估计器中实现，该估计器使用六种核之一和几十种距离度量之一来处理多维 KDE。由于 KDE 可能计算密集，Scikit-Learn 估计器在底层使用基于树的算法，并可以使用`atol`（绝对容差）和`rtol`（相对容差）参数在计算时间和准确性之间进行权衡。核带宽可以使用 Scikit-Learn 的标准交叉验证工具来确定，我们很快就会看到。

让我们首先展示一个使用 Scikit-Learn `KernelDensity`估计器复制前面图的简单示例（参见图 49-6）。



```
In [10]: from sklearn.neighbors import KernelDensity

         # 实例化并拟合 KDE 模型
         kde = KernelDensity(bandwidth=1.0, kernel='gaussian')
         kde.fit(x[:, None])

         # score_samples 返回概率密度的对数
         logprob = kde.score_samples(x_d[:, None])

         plt.fill_between(x_d, np.exp(logprob), alpha=0.5)
         plt.plot(x, np.full_like(x, -0.01), '|k', markeredgewidth=1)
         plt.ylim(-0.02, 0.22);
```

![pdsh2 4906](img/pdsh2_4906.png)

###### 图 49-6. 使用 Scikit-Learn 计算的核密度估计

此处的结果经过归一化处理，使得曲线下面积等于 1。

#### 通过交叉验证选择带宽

KDE 过程产生的最终估计对带宽的选择可能相当敏感，带宽是控制密度估计中偏差-方差权衡的关键参数。带宽过窄会导致高方差估计（即过拟合），单个点的存在与否会产生很大影响。带宽过宽会导致高偏差估计（即欠拟合），数据中的结构会被宽核模糊掉。

统计学中有着悠久的历史，基于对数据相当严格的假设来快速估计最佳带宽的方法：例如，如果你查看 SciPy 和`statsmodels`包中的 KDE 实现，你会看到基于其中一些规则的实现。

在机器学习环境中，我们已经看到这种超参数调整通常通过交叉验证方法经验性地完成。考虑到这一点，Scikit-Learn 的`KernelDensity`估计器被设计成可以直接在其标准网格搜索工具中使用。这里我们将使用`GridSearchCV`来优化前述数据集的带宽。由于我们处理的是非常小的数据集，我们将使用留一法交叉验证，这可以最小化每次交叉验证试验中训练集大小的减少：

```
In [11]: from sklearn.model_selection import GridSearchCV
         from sklearn.model_selection import LeaveOneOut

         bandwidths = 10 ** np.linspace(-1, 1, 100)
         grid = GridSearchCV(KernelDensity(kernel='gaussian'),
                             {'bandwidth': bandwidths},
                             cv=LeaveOneOut())
         grid.fit(x[:, None]);
```

现在我们可以找到使得分（在这种情况下默认为对数似然）最大化的带宽选择：

```
In [12]: grid.best_params_
Out[12]: {'bandwidth': 1.1233240329780276}
```

最佳带宽恰好与我们之前示例图中使用的非常接近，其中带宽为 1.0（即`scipy.stats.norm`的默认宽度）。

#### 示例：不那么朴素的贝叶斯

本示例探讨使用 KDE 进行贝叶斯生成分类，并演示如何使用 Scikit-Learn 架构创建自定义估计器。

在第 41 章中，我们探讨了朴素贝叶斯分类，其中我们为每个类创建一个简单的生成模型，并使用这些模型构建快速分类器。对于高斯朴素贝叶斯，生成模型是一个简单的轴对齐高斯分布。使用像 KDE 这样的密度估计算法，我们可以移除“朴素”元素，并为每个类使用更复杂的生成模型执行相同的分类。它仍然是贝叶斯分类，但不再朴素。

生成分类的一般方法如下：

1.  按标签分割训练数据。

2.  对于每个集合，拟合一个 KDE 以获得数据的生成模型。这允许你，对于任何观测值*x*和标签*y*，计算似然*P*(*x*                                  |                                  *y*)。

3.  根据训练集中每个类的样本数量，计算*类先验概率*，*P*(*y*)。

4.  对于一个未知点*x*，每个类的后验概率是*P*(*y*                                  |                                  *x*) ∝ *P*(*x*                                  |                                  *y*)*P*(*y*)。使该后验概率最大化的类即为分配给该点的标签。

该算法直接且易于理解；更困难的部分是将其置于 Scikit-Learn 框架内，以便利用网格搜索和交叉验证架构。

这是在 Scikit-Learn 框架内实现该算法的代码；我们将在代码块之后逐步讲解：

```
In [13]: from sklearn.base import BaseEstimator, ClassifierMixin

         class KDEClassifier(BaseEstimator, ClassifierMixin):
             """基于 KDE 的贝叶斯生成分类

             Parameters
             ----------
             bandwidth : float
                 每个类内的核带宽
             kernel : str
                 核名称，传递给 KernelDensity
             """
             def __init__(self, bandwidth=1.0, kernel='gaussian'):
                 self.bandwidth = bandwidth
                 self.kernel = kernel

             def fit(self, X, y):
                 self.classes_ = np.sort(np.unique(y))
                 training_sets = [X[y == yi] for yi in self.classes_]
                 self.models_ = [KernelDensity(bandwidth=self.bandwidth,
                                               kernel=self.kernel).fit(Xi)
                                 for Xi in training_sets]
                 self.logpriors_ = [np.log(Xi.shape[0] / X.shape[0])
                                    for Xi in training_sets]
                 return self

             def predict_proba(self, X):
                 logprobs = np.array([model.score_samples(X)
                                      for model in self.models_]).T
                 result = np.exp(logprobs + self.logpriors_)
                 return result / result.sum(axis=1, keepdims=True)

             def predict(self, X):
                 return self.classes_[np.argmax(self.predict_proba(X), 1)]
```

##### 自定义估计器剖析

让我们逐步讲解这段代码并讨论其基本特征：

```
from sklearn.base import BaseEstimator, ClassifierMixin

class KDEClassifier(BaseEstimator, ClassifierMixin):
    """基于 KDE 的贝叶斯生成分类

    Parameters
    ----------
    bandwidth : float
        每个类内的核带宽
    kernel : str
        核名称，传递给 KernelDensity
    """
```

Scikit-Learn 中的每个估计器都是一个类，最方便的做法是让这个类继承自`BaseEstimator`类以及提供标准功能的适当混入类。例如，这里的`BaseEstimator`包含（除其他外）克隆/复制估计器以用于交叉验证程序所需的逻辑，而`ClassifierMixin`定义了此类程序使用的默认`score`方法。我们还提供了一个文档字符串，它将被 IPython 的帮助功能捕获（参见第 1 章）。

接下来是类初始化方法：

```
 def __init__(self, bandwidth=1.0, kernel='gaussian'):
        self.bandwidth = bandwidth
        self.kernel = kernel
```

这是当使用`KDEClassifier`实例化对象时实际执行的代码。在 Scikit-Learn 中，重要的是*初始化不包含任何操作*，除了按名称将传递的值分配给`self`。这是由于`BaseEstimator`中包含的逻辑，用于克隆和修改估计器以进行交叉验证、网格搜索和其他功能。同样，`__init__`的所有参数都应该是显式的：即应避免使用`*args`或`**kwargs`，因为它们在交叉验证程序中无法被正确处理。

接下来是`fit`方法，我们在此处理训练数据：



```
def fit(self, X, y):
    self.classes_ = np.sort(np.unique(y))
    training_sets = [X[y == yi] for yi in self.classes_]
    self.models_ = [KernelDensity(bandwidth=self.bandwidth,
                                  kernel=self.kernel).fit(Xi)
                    for Xi in training_sets]
    self.logpriors_ = [np.log(Xi.shape[0] / X.shape[0])
                       for Xi in training_sets]
    return self
```

这里我们找到了训练数据中的唯一类别，为每个类别训练一个 `KernelDensity` 模型，并根据输入样本的数量计算类别先验概率。最后，`fit` 方法应始终返回 `self`，以便我们可以链式调用命令。例如：

```
label = model.fit(X, y).predict(X)
```

请注意，`fit` 的每个持久化结果都以一个下划线结尾存储（例如 `self.logpriors_`）。这是 Scikit-Learn 中使用的一种约定，这样你可以快速扫描估计器的成员（使用 IPython 的制表符补全功能），并准确看到哪些成员是基于训练数据拟合的。

最后，我们有了在新数据上预测标签的逻辑：

```
def predict_proba(self, X):
    logprobs = np.vstack([model.score_samples(X)
                          for model in self.models_]).T
    result = np.exp(logprobs + self.logpriors_)
    return result / result.sum(axis=1, keepdims=True)

def predict(self, X):
    return self.classes_[np.argmax(self.predict_proba(X), 1)]
```

因为这是一个概率分类器，我们首先实现了 `predict_proba`，它返回一个形状为 `[n_samples, n_classes]` 的类别概率数组。该数组的条目 `[i, j]` 是样本 `i` 属于类别 `j]` 的后验概率，通过将似然乘以类别先验并进行归一化计算得出。

`predict` 方法使用这些概率，并简单地返回概率最大的类别。

##### 使用我们的自定义估计器

让我们在一个我们之前见过的问题上尝试这个自定义估计器：手写数字的分类。这里我们将加载数字数据，并使用 `GridSearchCV` 元估计器计算一系列候选带宽的交叉验证分数（请参阅第 39 章）：

```
In [14]: from sklearn.datasets import load_digits
         from sklearn.model_selection import GridSearchCV

         digits = load_digits()

         grid = GridSearchCV(KDEClassifier(),
                             {'bandwidth': np.logspace(0, 2, 100)})
         grid.fit(digits.data, digits.target);
```

接下来，我们可以绘制交叉验证分数随带宽变化的曲线（参见图 49-7）。

```
In [15]: fig, ax = plt.subplots()
         ax.semilogx(np.array(grid.cv_results_['param_bandwidth']),
                     grid.cv_results_['mean_test_score'])
         ax.set(title='KDE Model Performance', ylim=(0, 1),
                xlabel='bandwidth', ylabel='accuracy')
         print(f'best param: {grid.best_params_}')
         print(f'accuracy = {grid.best_score_}')
Out[15]: best param: {'bandwidth': 6.135907273413174}
         accuracy = 0.9677298050139276
```

![pdsh2 4907](img/pdsh2_4907.png)

###### 图 49-7. 基于 KDE 的贝叶斯分类器的验证曲线

这表明我们的 KDE 分类器达到了超过 96% 的交叉验证准确率，而朴素贝叶斯分类器的准确率约为 80%：

```
In [16]: from sklearn.naive_bayes import GaussianNB
         from sklearn.model_selection import cross_val_score
         cross_val_score(GaussianNB(), digits.data, digits.target).mean()
Out[16]: 0.8069281956050759
```

这种生成式分类器的一个好处是结果的可解释性：对于每个未知样本，我们不仅得到概率分类，还得到了我们与之比较的点分布的*完整模型*！如果需要，这提供了一个直观的窗口，可以了解特定分类的原因，而像 SVM 和随机森林这样的算法往往会掩盖这些原因。

如果你想进一步探索，这里有一些可以改进我们的 KDE 分类器模型的想法：

*   你可以允许每个类别的带宽独立变化。

*   你可以优化这些带宽，不是基于它们的预测分数，而是基于每个类别内生成模型下训练数据的似然（即使用 `KernelDensity` 本身的分数，而不是全局预测准确率）。

最后，如果你想练习构建自己的估计器，你可以尝试使用高斯混合模型而不是 KDE 来构建一个类似的贝叶斯分类器。

### 第 50 章. 应用：人脸检测流水线

本书的这一部分探讨了机器学习的一些核心概念和算法。但将这些概念转化为现实世界的应用可能是一个挑战。现实世界的数据集是嘈杂且异构的；它们可能有缺失特征，数据可能难以映射到一个干净的 `[n_samples, n_features]` 矩阵。在应用此处讨论的任何方法之前，你必须首先从数据中提取这些特征：没有适用于所有领域的通用公式，因此这正是你作为数据科学家必须运用自己的直觉和专业知识的地方。

机器学习一个有趣且引人注目的应用是图像，我们已经看到了一些使用像素级特征进行分类的例子。同样，现实世界的数据很少如此统一，简单的像素并不适用：这导致了大量关于图像数据*特征提取*方法的文献（参见第 40 章）。

在本章中，我们将介绍一种这样的特征提取技术：[方向梯度直方图 (HOG)](https://oreil.ly/eiJ4X)，它将图像像素转换为一种向量表示，这种表示对广泛的信息性图像特征敏感，而不受照明等混淆因素的影响。我们将使用这些特征来开发一个简单的人脸检测流水线，使用我们在本书这一部分中见过的机器学习算法和概念。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

#### HOG 特征

HOG 是一种直接的特征提取过程，是在识别图像中行人的背景下开发的。它涉及以下步骤：

1.  可选地对图像进行预归一化。这导致特征能够抵抗照明变化的影响。

2.  用两个对水平和垂直亮度梯度敏感的滤波器对图像进行卷积。这些滤波器捕获边缘、轮廓和纹理信息。

3.  将图像细分为预定大小的单元格，并计算每个单元格内梯度方向的直方图。

4.  通过与相邻单元格块进行比较来归一化每个单元格中的直方图。这进一步抑制了图像中照明的影响。

5.  从每个单元格的信息中构建一维特征向量。

Scikit-Image 项目内置了一个快速的 HOG 提取器，我们可以相对快速地尝试它，并可视化每个单元格内的方向梯度（参见图 50-1）。



```
In [2]: from skimage import data, color, feature
        import skimage.data

        image = color.rgb2gray(data.chelsea())
        hog_vec, hog_vis = feature.hog(image, visualize=True)

        fig, ax = plt.subplots(1, 2, figsize=(12, 6),
                               subplot_kw=dict(xticks=[], yticks=[]))
        ax[0].imshow(image, cmap='gray')
        ax[0].set_title('输入图像')

        ax[1].imshow(hog_vis)
        ax[1].set_title('HOG 特征可视化');
```

![pdsh2 5001](img/pdsh2_5001.png)

###### 图 50-1. 从图像计算出的 HOG 特征可视化

#### HOG 实战：一个简单的人脸检测器

利用这些 HOG 特征，我们可以使用任何 Scikit-Learn 估计器构建一个简单的人脸检测算法；这里我们将使用线性支持向量机（如果需要复习，请回顾第 43 章）。步骤如下：

1.  获取一组人脸图像缩略图，构成“正”训练样本。

2.  获取一组非人脸图像缩略图，构成“负”训练样本。

3.  从这些训练样本中提取 HOG 特征。

4.  在这些样本上训练一个线性 SVM 分类器。

5.  对于一张“未知”图像，使用滑动窗口遍历图像，利用模型评估每个窗口是否包含人脸。

6.  如果检测结果重叠，则将它们合并到一个窗口中。

让我们逐步进行并尝试一下。

##### 1. 获取一组正训练样本

我们将首先寻找一些展示各种人脸的正训练样本。我们有一组易于使用的数据——“野外标记人脸”数据集，可以通过 Scikit-Learn 下载：

```
In [3]: from sklearn.datasets import fetch_lfw_people
        faces = fetch_lfw_people()
        positive_patches = faces.images
        positive_patches.shape
Out[3]: (13233, 62, 47)
```

这为我们提供了 13,000 张人脸图像样本用于训练。

##### 2. 获取一组负训练样本

接下来，我们需要一组大小相似但*不*包含人脸的缩略图。一种获取方法是取任意输入图像集，并从中提取各种缩略图。这里我们将使用 Scikit-Image 附带的一些图像，以及 Scikit-Learn 的 `PatchExtractor`：

```
In [4]: data.camera().shape
Out[4]: (512, 512)
```

```
In [5]: from skimage import data, transform

        imgs_to_use = ['camera', 'text', 'coins', 'moon',
                       'page', 'clock', 'immunohistochemistry',
                       'chelsea', 'coffee', 'hubble_deep_field']
        raw_images = (getattr(data, name)() for name in imgs_to_use)
        images = [color.rgb2gray(image) if image.ndim == 3 else image
                  for image in raw_images]
```

```
In [6]: from sklearn.feature_extraction.image import PatchExtractor

        def extract_patches(img, N, scale=1.0, patch_size=positive_patches[0].shape):
            extracted_patch_size = tuple((scale * np.array(patch_size)).astype(int))
            extractor = PatchExtractor(patch_size=extracted_patch_size,
                                       max_patches=N, random_state=0)
            patches = extractor.transform(img[np.newaxis])
            if scale != 1:
                patches = np.array([transform.resize(patch, patch_size)
                                    for patch in patches])
            return patches

        negative_patches = np.vstack([extract_patches(im, 1000, scale)
                                      for im in images for scale in [0.5, 1.0, 2.0]])
        negative_patches.shape
Out[6]: (30000, 62, 47)
```

我们现在有 30,000 个不包含人脸的合适图像块。让我们可视化其中一些，以了解它们的样子（参见图 50-2）。

```
In [7]: fig, ax = plt.subplots(6, 10)
        for i, axi in enumerate(ax.flat):
            axi.imshow(negative_patches[500 * i], cmap='gray')
            axi.axis('off')
```

我们希望这些样本能充分覆盖算法可能遇到的“非人脸”空间。

![pdsh2 5002](img/pdsh2_5002.png)

###### 图 50-2. 不包含人脸的负图像块

##### 3. 合并集合并提取 HOG 特征

现在我们有了这些正样本和负样本，可以将它们合并并计算 HOG 特征。这一步需要一些时间，因为涉及对每张图像进行非平凡的计算：

```
In [8]: from itertools import chain
        X_train = np.array([feature.hog(im)
                            for im in chain(positive_patches,
                                            negative_patches)])
        y_train = np.zeros(X_train.shape[0])
        y_train[:positive_patches.shape[0]] = 1
```

```
In [9]: X_train.shape
Out[9]: (43233, 1215)
```

我们得到了 43,000 个训练样本，每个样本有 1,215 个维度，现在我们的数据已经可以输入 Scikit-Learn 了！

##### 4. 训练支持向量机

接下来，我们使用这里探索的工具来创建一个缩略图块分类器。对于这种高维二元分类任务，线性支持向量机是一个不错的选择。我们将使用 Scikit-Learn 的 `LinearSVC`，因为与 `SVC` 相比，它在处理大量样本时通常具有更好的扩展性。

不过，首先让我们使用一个简单的高斯朴素贝叶斯估计器来快速获得一个基线：

```
In [10]: from sklearn.naive_bayes import GaussianNB
         from sklearn.model_selection import cross_val_score

         cross_val_score(GaussianNB(), X_train, y_train)
Out[10]: array([0.94795883, 0.97143518, 0.97224471, 0.97501735, 0.97374508])
```

我们看到，在我们的训练数据上，即使是一个简单的朴素贝叶斯算法也能达到 95% 以上的准确率。让我们尝试支持向量机，并对 `C` 参数的几个选择进行网格搜索：

```
In [11]: from sklearn.svm import LinearSVC
         from sklearn.model_selection import GridSearchCV
         grid = GridSearchCV(LinearSVC(), {'C': [1.0, 2.0, 4.0, 8.0]})
         grid.fit(X_train, y_train)
         grid.best_score_
Out[11]: 0.9885272620319941
```

```
In [12]: grid.best_params_
Out[12]: {'C': 1.0}
```

这使我们达到了接近 99% 的准确率。让我们选取最佳估计器，并在完整数据集上重新训练它：

```
In [13]: model = grid.best_estimator_
         model.fit(X_train, y_train)
Out[13]: LinearSVC()
```

##### 5. 在新图像中查找人脸

现在我们有了这个模型，让我们抓取一张新图像，看看模型表现如何。为简单起见，我们将使用图 50-3 中所示宇航员图像的一部分（有关此部分的讨论见下一节），并在其上运行滑动窗口，评估每个图像块：

```
In [14]: test_image = skimage.data.astronaut()
         test_image = skimage.color.rgb2gray(test_image)
         test_image = skimage.transform.rescale(test_image, 0.5)
         test_image = test_image[:160, 40:180]

         plt.imshow(test_image, cmap='gray')
         plt.axis('off');
```

![pdsh2 5003](img/pdsh2_5003.png)

###### 图 50-3. 我们将尝试定位人脸的图像

接下来，让我们创建一个遍历此图像块的窗口，并为每个图像块计算 HOG 特征：



```
In [15]: def sliding_window(img, patch_size=positive_patches[0].shape,
                            istep=2, jstep=2, scale=1.0):
             Ni, Nj = (int(scale * s) for s in patch_size)
             for i in range(0, img.shape[0] - Ni, istep):
                 for j in range(0, img.shape[1] - Ni, jstep):
                     patch = img[i:i + Ni, j:j + Nj]
                     if scale != 1:
                         patch = transform.resize(patch, patch_size)
                     yield (i, j), patch

         indices, patches = zip(*sliding_window(test_image))
         patches_hog = np.array([feature.hog(patch) for patch in patches])
         patches_hog.shape
Out[15]: (1911, 1215)
```

最后，我们可以利用这些具有 HOG 特征的图像块，并使用我们的模型来评估每个图像块是否包含人脸：

```
In [16]: labels = model.predict(patches_hog)
         labels.sum()
Out[16]: 48.0
```

我们看到，在近 2000 个图像块中，我们找到了 48 个检测结果。让我们利用关于这些图像块的信息，在测试图像上显示它们的位置，将其绘制为矩形（参见图 50-4）。

```
In [17]: fig, ax = plt.subplots()
         ax.imshow(test_image, cmap='gray')
         ax.axis('off')

         Ni, Nj = positive_patches[0].shape
         indices = np.array(indices)

         for i, j in indices[labels == 1]:
             ax.add_patch(plt.Rectangle((j, i), Nj, Ni, edgecolor='red',
                                        alpha=0.3, lw=2, facecolor='none'))
```

![pdsh2 5004](img/pdsh2_5004.png)

###### 图 50-4\. 被判定为包含人脸的窗口

所有检测到的图像块都重叠并找到了图像中的人脸！对于几行 Python 代码来说，这效果相当不错。

#### 注意事项与改进方向

如果你更深入地研究前面的代码和示例，你会发现，在声称拥有一个可用于生产环境的人脸检测器之前，我们还有一些工作要做。我们目前的做法存在几个问题，也有几个可以改进的地方。特别是：

我们的训练集，尤其是负样本特征，并不十分完整

核心问题在于，训练集中缺少许多类似人脸的纹理，因此我们当前的模型非常容易产生误报。如果你在*完整的*宇航员图像上尝试该算法，就能看到这一点：当前模型会在图像的其他区域导致许多错误检测。

我们或许可以通过向负样本训练集中添加更多样化的图像来解决这个问题，这可能会带来一些改善。另一个选择是使用更有针对性的方法，例如*困难负样本挖掘*，即我们取一组分类器未曾见过的新图像，找出所有代表误报的图像块，并在重新训练分类器之前，将它们明确地作为负样本实例添加到训练集中。

我们当前的流程只在单一尺度上进行搜索

按照目前的写法，我们的算法会遗漏那些尺寸不接近 62 × 47 像素的人脸。这可以通过使用多种尺寸的滑动窗口，并在将每个图像块输入模型之前使用`skimage.transform.resize`调整其大小来直接解决。事实上，这里使用的`sliding_window`工具函数在设计时已经考虑到了这一点。

我们应该合并重叠的检测图像块

对于一个可用于生产环境的流程，我们不希望对同一张人脸有 30 个检测结果，而是希望以某种方式将重叠的检测组减少为单个检测。这可以通过无监督聚类方法（均值漂移聚类是一个很好的候选方案）或通过程序化方法（如*非极大值抑制*，这是机器视觉中常用的一种算法）来实现。

流程应该精简

一旦我们解决了上述问题，最好还能创建一个更精简的流程，用于处理训练图像和预测滑动窗口输出。这正是 Python 作为数据科学工具真正大放异彩的地方：只需稍加努力，我们就可以将原型代码封装成一个设计良好的面向对象 API，让用户能够轻松使用。我将此留作一个所谓的“读者练习”。

最新的进展：深度学习

最后，我应该补充一点，在机器学习领域，HOG 和其他程序化特征提取方法并非总是被使用。相反，许多现代物体检测流程使用深度神经网络的变体（通常被称为*深度学习*）：一种理解神经网络的方式是，它们是能够从数据中确定最优特征提取策略的估计器，而不是依赖于用户的直觉。

尽管该领域近年来取得了惊人的成果，但深度学习在概念上与前面章节探讨的机器学习模型并无太大不同。主要的进步在于能够利用现代计算硬件（通常是大型高性能机器集群）在更大的训练数据语料库上训练更灵活的模型。尽管规模不同，但最终目标非常相似：从数据中构建模型。

如果你有兴趣进一步探索，下一节的参考文献列表应该能提供一个有用的起点！

#### 更多机器学习资源

本书的这一部分是对 Python 中机器学习的快速概览，主要使用 Scikit-Learn 库中的工具。尽管这些章节篇幅不短，但仍然太短，无法涵盖许多有趣且重要的算法、方法和讨论。在这里，我想为那些有兴趣的人推荐一些学习 Python 中机器学习的资源：

[Scikit-Learn 网站](http://scikit-learn.org)

Scikit-Learn 网站拥有令人印象深刻的文档和示例广度，涵盖了此处讨论的一些模型以及更多内容。如果你想对最重要且常用的机器学习算法有一个简要的了解，这是一个很好的起点。

*SciPy、PyCon 和 PyData 教程视频*

Scikit-Learn 和其他机器学习主题是许多以 Python 为中心的会议系列教程环节的常年热门，特别是 PyCon、SciPy 和 PyData 会议。这些会议大多免费在线发布其主题演讲、演讲和教程的视频，你应该能够通过合适的网络搜索（例如，“PyCon 2022 videos”）轻松找到它们。

[*Python 机器学习入门*](https://oreil.ly/kaQQs)，作者：Andreas C. Müller 和 Sarah Guido (O’Reilly)

本书涵盖了这些章节中讨论的许多机器学习基础知识，但特别相关的是它涵盖了 Scikit-Learn 的更高级功能，包括额外的估计器、模型验证方法和管道化。

[*使用 PyTorch 和 Scikit-Learn 进行机器学习*](https://oreil.ly/p268i)，作者：Sebastian Raschka (Packt)

Sebastian Raschka 的最新著作从这些章节涵盖的一些基本主题开始，但更深入地展示了这些概念如何应用于使用著名的[PyTorch 库](https://pytorch.org)的更复杂和计算密集型的深度学习和强化学习模型。

## 索引

### 符号

*   & (与号), 使用关键字 and/or 与运算符 &/|

*   * (星号), 超越标签补全：通配符匹配

*   : (冒号), 数组切片：访问子数组

*   ? (问号), 使用 ? 访问文档

*   ?? (双问号), 使用 ?? 访问源代码

*   _ (下划线) 快捷方式, 下划线快捷方式与之前的输出



### A

*   `|`（运算符），使用关键字 and/or 与运算符 &/|

*   绝对值函数，绝对值

*   `aggregate()` 方法，聚合

*   聚合
    *   直接从对象计算，聚合
    *   多维，多维聚合
    *   用聚合总结一组值，示例：美国总统的平均身高是多少？

*   聚合（NumPy），聚合：最小值、最大值及中间的一切-示例：美国总统的平均身高是多少？
    *   最小值和最大值，最小值和最大值
    *   多维聚合，多维聚合
    *   总统平均身高示例，示例：美国总统的平均身高是多少？
    *   数组求和，数组求和
    *   各种函数，其他聚合函数

*   聚合（Pandas），聚合与分组-分组示例
    *   `groupby()` 操作，groupby：拆分、应用、合并-分组示例
    *   用于聚合的行星数据集，行星数据
    *   简单聚合，Pandas 中的简单聚合-分组示例

*   赤池信息量准则（AIC），高斯混合模型作为密度估计-高斯混合模型作为密度估计

*   算法效率，数据集大小与，示例：数据分箱

*   Altair，其他 Python 可视化库

*   和号（`&`），使用关键字 and/or 与运算符 &/|

*   Anaconda，安装注意事项

*   `and` 关键字，使用关键字 and/or 与运算符 &/|

*   图表注释，文本与注释-箭头与注释
    *   箭头，箭头与注释-箭头与注释
    *   节假日/美国出生示例，示例：节假日对美国出生的影响-示例：节假日对美国出生的影响
    *   变换与文本位置，变换与文本位置-变换与文本位置

*   API（参见 Estimator API）

*   `append()` 方法，Pandas 与 Python，append 方法

*   `apply()` 方法，apply 方法

*   算术运算符，数组算术

*   数组
    *   访问单行/列，多维子数组
    *   算术运算符，数组算术
    *   属性，NumPy 数组属性
    *   基础，NumPy 数组基础-数组拆分
    *   布尔，使用布尔数组-布尔数组作为掩码
    *   广播，数组计算：广播-绘制二维函数
    *   居中，数组居中
    *   数组计算，NumPy 数组计算：通用函数-Ufunc：了解更多
    *   连接，数组连接与拆分-数组拆分，回顾：NumPy 数组的连接
    *   创建副本，创建数组副本
    *   从 Python 列表创建，从 Python 列表创建数组
    *   从头创建，从头创建数组
    *   数据作为数组，NumPy 简介
    *   DataFrame 对象作为数组，DataFrame 作为通用 NumPy 数组
    *   从数组构建 DataFrame 对象，从二维 NumPy 数组
    *   固定类型，Python 中的固定类型数组
    *   Index 对象作为不可变数组，Index 作为不可变数组
    *   Index 对象与数组，Pandas Index 对象
    *   索引：访问单个元素，数组索引：访问单个元素
    *   重塑，数组重塑
    *   Series 对象与数组，Series 作为通用 NumPy 数组
    *   切片，数组切片：访问子数组-创建数组副本
    *   多维子数组切片，多维子数组
    *   一维子数组切片，一维子数组
    *   指定输出到数组，指定输出
    *   拆分，数组拆分
    *   标准数据类型，NumPy 标准数据类型
    *   结构化，结构化数据：NumPy 的结构化数组-记录数组：结构化数组的变体
    *   子数组作为无拷贝视图，子数组作为无拷贝视图
    *   数组求和，数组求和
    *   通用函数，NumPy 数组计算：通用函数-Ufunc：了解更多

*   箭头，箭头与注释-箭头与注释

*   `asfreq()` 方法，重采样与频率转换-重采样与频率转换

*   星号（`*`），超越制表符补全：通配符匹配

*   `%automagic`，与 Shell 相关的魔法命令

*   `automagic` 函数，与 Shell 相关的魔法命令

*   坐标轴限制，调整图表：坐标轴限制-调整图表：坐标轴限制

### B

*   袋装法，估计器集成：随机森林

*   带宽（参见核带宽）

*   竖线（`|`）运算符，使用关键字 and/or 与运算符 &/|

*   条形图，条形图

*   基函数回归，派生特征，基函数回归-高斯基函数
    *   高斯基函数，高斯基函数-高斯基函数




### B

*   多项式基函数，多项式基函数
*   贝叶斯定理，贝叶斯分类
*   贝叶斯分类，贝叶斯分类，示例：非朴素贝叶斯-使用我们的自定义估计器
*   贝叶斯信息准则 (BIC)，高斯混合模型作为密度估计
*   《黑客的贝叶斯方法》样式表，《黑客的贝叶斯方法》风格
*   偏差-方差权衡
    *   核带宽与，通过交叉验证选择带宽
    *   模型选择与，偏差-方差权衡-偏差-方差权衡
*   自行车流量预测
    *   线性回归，示例：预测自行车流量-示例：预测自行车流量
    *   时间序列，示例：可视化西雅图自行车计数-深入数据
*   二元通用函数，探索 NumPy 的通用函数
*   分箱，plt.hexbin：六边形分箱
*   位逻辑运算符，布尔运算符
*   Bokeh，其他 Python 可视化库
*   布尔数组
    *   布尔运算符与，布尔运算符
    *   计数条目，计数条目
*   布尔掩码，比较、掩码和布尔逻辑-使用关键字 and/or 与运算符 &/|
    *   布尔数组作为，布尔数组作为掩码
    *   降雨统计，示例：统计降雨天数
    *   使用布尔数组，布尔数组作为掩码
*   布尔运算符，布尔运算符
*   广播，数组计算：广播-绘制二维函数
    *   将二维数组添加到一维数组，广播示例 1
    *   基础，广播简介-广播简介
    *   数组居中，数组居中
    *   定义，外积，数组计算：广播
    *   绘制二维函数，绘制二维函数
    *   实践中，广播实践
    *   规则，广播规则-广播示例 3
    *   两个兼容数组，广播示例 2
    *   两个不兼容数组，广播示例 3

### C

*   分类数据，分类特征
*   分类图，分类图
*   类别标签（针对数据点），分类：预测离散标签
*   分类任务
    *   定义，机器学习的类别
    *   机器学习，分类：预测离散标签-分类：预测离散标签
*   聚类，机器学习的类别
    *   基础，聚类：在无标签数据上推断标签-聚类：在无标签数据上推断标签
    *   高斯混合模型，无监督学习示例：鸢尾花聚类，深入：高斯混合模型-示例：使用 GMM 生成新数据
    *   k-means，聚类：在无标签数据上推断标签，深入：k-Means 聚类-示例 2：使用 k-Means 进行颜色压缩
*   代码
    *   用于确定执行时间的魔法命令，计时代码执行：%timeit
    *   用于运行外部代码的魔法命令，运行外部代码：%run
    *   性能分析和计时，性能分析和计时-分析内存使用：%memit 和 %mprun
    *   代码片段计时，计时代码片段：%timeit 和 %time
*   决定系数，偏差-方差权衡
*   冒号 (:)，数组切片：访问子数组
*   颜色压缩，示例 2：使用 k-Means 进行颜色压缩-示例 2：使用 k-Means 进行颜色压缩
*   颜色条
    *   颜色限制和扩展，颜色限制和扩展
    *   颜色映射选择，自定义颜色条-离散颜色条
    *   自定义，自定义颜色条-示例：手写数字
    *   离散，离散颜色条
    *   手写数字示例，示例：手写数字-示例：手写数字
*   颜色映射，自定义颜色条-离散颜色条
*   列
    *   访问单列，多维子数组
    *   索引，列索引
    *   多级索引，列的多级索引
    *   沿列排序数组，沿行或列排序
    *   后缀关键字和重叠名称，重叠列名：suffixes 关键字
*   逐列操作，使用 DataFrame.eval 进行逐列操作-DataFrame.eval 中的局部变量
*   命令历史快捷键，命令历史快捷键
*   比较运算符，作为通用函数的比较运算符-作为通用函数的比较运算符
*   连接
    *   数组，数组连接和分割-数组分割，回顾：NumPy 数组的连接
    *   使用 `pd.concat()`，使用 pd.concat 进行简单连接-append 方法
*   混淆矩阵，数字分类
*   等高线图，密度和等高线图-核密度估计
    *   密度与，密度和等高线图-核密度估计




### D

*   深色背景样式表，深色背景样式

*   数据
    *   作为数组，NumPy 简介
    *   缺失值（参见缺失数据）

*   数据表示（Scikit-Learn 包），Scikit-Learn 中的数据表示-目标数组
    *   数据作为表格，Scikit-Learn 中的数据表示
    *   特征矩阵，特征矩阵
    *   目标数组，目标数组-目标数组

*   数据科学，定义，什么是数据科学？

*   数据类型，理解 Python 中的数据类型-NumPy 标准数据类型
    *   固定类型数组，Python 中的固定类型数组
    *   整数，Python 整数不仅仅是整数
    *   列表，Python 列表不仅仅是列表-Python 列表不仅仅是列表
    *   NumPy，NumPy 标准数据类型

*   DataFrame 对象（Pandas），Pandas DataFrame 对象-从 NumPy 结构化数组创建
    *   构造，构造 DataFrame 对象
    *   数据选择，DataFrame 中的数据选择
    *   定义，使用 Pandas 进行数据操作
    *   作为字典，DataFrame 作为字典
    *   作为广义 NumPy 数组，DataFrame 作为广义 NumPy 数组
    *   索引对齐，DataFrame 中的索引对齐
    *   掩码，其他索引约定
    *   多重索引，多重索引 DataFrame
    *   与 Series 对象之间的操作，通用函数：DataFrame 和 Series 之间的操作
    *   切片，其他索引约定
    *   作为专用字典，DataFrame 作为专用字典
    *   作为二维数组，DataFrame 作为二维数组-DataFrame 作为二维数组

*   `DataFrame.eval()` 方法，使用 DataFrame.eval 进行列操作-DataFrame.eval 中的局部变量
    *   赋值，DataFrame.eval 中的赋值
    *   局部变量，DataFrame.eval 中的局部变量

*   `DataFrame.query()` 方法，DataFrame.query 方法

*   数据集
    *   追加，append 方法
    *   合并，合并数据集：concat 和 append-append 方法
    *   合并/连接，合并数据集：merge 和 join-示例：美国各州数据

*   `datetime` 模块，Python 原生日期和时间：datetime 和 dateutil

*   `datetime64` 数据类型，时间类型数组：NumPy 的 datetime64-时间类型数组：NumPy 的 datetime64

*   `dateutil` 模块，Python 原生日期和时间：datetime 和 dateutil

*   `%debug`，调试：当阅读回溯信息不够时

*   调试，调试与性能分析-调试：当阅读回溯信息不够时

*   决策树，随机森林的动机：决策树-决策树与过拟合
    *   创建，创建决策树-创建决策树
    *   过拟合，决策树与过拟合

*   深度学习，注意事项与改进

*   密度估计器
    *   高斯混合模型，高斯混合模型作为密度估计-示例：使用 GMM 生成新数据
    *   直方图作为，核密度估计的动机：直方图
    *   KDE（参见核密度估计）

*   `describe()` 方法，分派方法

*   开发，IPython
    *   性能分析和计时代码，性能分析和计时代码-内存使用分析：%memit 和 %mprun
    *   分析完整脚本，分析完整脚本：%prun
    *   代码片段计时，代码片段计时：%timeit 和 %time

*   字典
    *   DataFrame 作为字典的特化，DataFrame 作为专用字典
    *   从字典列表构造的 DataFrame 对象，从字典列表创建
    *   Pandas Series 对象与字典，Series 作为专用字典

*   数字，识别（参见光学字符识别）

*   降维，示例：手写数字
    *   机器学习，降维：推断未标记数据的结构-降维：推断未标记数据的结构
    *   主成分分析，PCA 作为降维

*   判别分类，支持向量机的动机-支持向量机的动机

*   文档，访问
    *   IPython，启动 Jupyter Notebook，使用 Pandas 进行数据操作
    *   Pandas，使用 Pandas 进行数据操作

*   双问号（`??`），使用 ?? 访问源代码

*   `dropna()` 方法，删除空值

*   动态类型，理解 Python 中的数据类型

### E

*   特征脸，示例：特征脸-示例：特征脸

*   集成估计器/方法，深入：决策树与随机森林

*   集成学习器，随机森林的动机：决策树

*   误差线，基础误差线

*   错误（参见不确定性，可视化）



### E

*   `Estimator API`，Estimator API-无监督学习示例：鸢尾花聚类
    *   基础，API 基础
    *   鸢尾花分类示例，监督学习示例：鸢尾花分类
    *   鸢尾花聚类示例，无监督学习示例：鸢尾花聚类
    *   鸢尾花降维示例，无监督学习示例：鸢尾花降维
    *   简单线性回归示例，监督学习示例：简单线性回归-5\. 为未知数据预测标签

*   `eval()` 函数，pandas.eval 实现高效操作-DataFrame.eval 中的局部变量
    *   `DataFrame.eval()` 方法与，DataFrame.eval 实现列级操作-DataFrame.eval 中的局部变量
    *   `pd.eval()` 函数与，pandas.eval 实现高效操作-DataFrame.eval 中的局部变量
    *   使用时机，性能：何时使用这些函数

*   异常控制，控制异常：%xmode

*   期望最大化（E-M）算法
    *   高斯混合模型作为其推广，推广 E–M：高斯混合模型-推广 E–M：高斯混合模型
    *   k-means 聚类与，期望–最大化-期望–最大化
    *   局限性，期望–最大化-期望–最大化

*   解释方差比，选择成分数

*   指数，指数与对数

*   外部代码，运行的魔法命令，运行外部代码：%run

### F

*   人脸识别
    *   方向梯度直方图，应用：人脸检测流程-注意事项与改进
    *   Isomap，示例：Isomap 在人脸上的应用-示例：Isomap 在人脸上的应用
    *   主成分分析，示例：特征脸-示例：特征脸
    *   支持向量机，示例：人脸识别-示例：人脸识别

*   分面直方图，分面直方图

*   花式索引，花式索引-示例：数据分箱
    *   基础，探索花式索引
    *   数据分箱，示例：数据分箱
    *   与其他索引方案结合，组合索引
    *   使用花式索引修改值，使用花式索引修改值
    *   选择随机点，示例：选择随机点

*   特征工程，特征工程-特征管道
    *   分类特征，分类特征
    *   派生特征，派生特征-派生特征
    *   图像特征，图像特征
    *   缺失数据填充，缺失数据填充
    *   处理管道，特征管道
    *   文本特征，文本特征-文本特征

*   特征，数据点，分类：预测离散标签

*   特征矩阵，特征矩阵

*   `fillna()` 方法，删除空值，填充空值

*   `filter()` 方法，过滤

*   FiveThirtyEight 样式表，FiveThiryEight 样式

*   固定类型数组，Python 中的固定类型数组

### G

*   高斯基函数，高斯基函数-高斯基函数

*   高斯混合模型（GMMs），深入：高斯混合模型-示例：使用 GMMs 生成新数据
    *   选择协方差类型，选择协方差类型
    *   使用其进行聚类，无监督学习示例：鸢尾花聚类
    *   使用其纠正过拟合，高斯混合模型作为密度估计
    *   密度估计算法，高斯混合模型作为密度估计-高斯混合模型作为密度估计
    *   E–M 推广，推广 E–M：高斯混合模型-推广 E–M：高斯混合模型
    *   手写数据生成示例，示例：使用 GMMs 生成新数据-示例：使用 GMMs 生成新数据
    *   解决 k-means 的弱点，引入高斯混合模型：k-Means 的弱点-引入高斯混合模型：k-Means 的弱点
    *   核密度估计与，深入：核密度估计

*   高斯朴素贝叶斯分类，监督学习示例：鸢尾花分类，数字分类，高斯朴素贝叶斯-高斯朴素贝叶斯，4\. 训练支持向量机

*   高斯过程回归（GPR），连续误差

*   生成模型，贝叶斯分类

*   `get()` 操作，向量化项访问与切片

*   `get_dummies()` 方法，指示变量

*   ggplot 样式表，ggplot 样式

*   GMMs（参见高斯混合模型）

*   GPR（高斯过程回归），连续误差

*   灰度样式表，灰度样式

*   GroupBy 聚合，数据透视表

*   GroupBy 对象，GroupBy 对象-分派方法
    *   `aggregate()` 方法，聚合
    *   `apply()` 方法，apply 方法
    *   列索引，列索引
    *   分派方法，分派方法
    *   `filter()` 方法，过滤
    *   分组迭代，分组迭代
    *   `transform()` 方法，转换




### groupby() 操作 (Pandas)

*   groupby：拆分、应用、合并-分组示例
*   GroupBy 对象以及，GroupBy 对象-分派方法
*   分组示例，分组示例
*   数据透视表与之对比，数据透视表
*   拆分键的指定，指定拆分键
*   拆分-应用-合并示例，拆分、应用、合并-拆分、应用、合并

### H

*   手写数字，识别（参见光学字符识别）
*   难负例挖掘，注意事项与改进
*   帮助
    *   IPython，启动 Jupyter Notebook
    *   魔法函数，魔法函数帮助：?、%magic 和 %lsmagic
*   `help()` 函数，使用 ? 访问文档
*   六边形分箱，plt.hexbin：六边形分箱
*   层级索引，层级索引-索引设置与重置
    *   （另请参见 MultiIndex 类型）
    *   在一维 Series 中，多重索引的 Series-MultiIndex 作为额外维度
    *   使用 Python 元组作为键，不好的方式
    *   重新排列多重索引，重新排列多重索引-索引设置与重置
    *   `unstack()` 方法，MultiIndex 作为额外维度
*   方向梯度直方图 (HOG)
    *   注意事项与改进，注意事项与改进-注意事项与改进
    *   用于人脸检测流程，应用：人脸检测流程-注意事项与改进
    *   特征，HOG 特征
    *   简单人脸检测器，HOG 实战：简单人脸检测器-5\. 在新图像中查找人脸
*   直方图，直方图、分箱与密度-核密度估计
    *   对数据进行分箱以创建，示例：数据分箱
    *   分面直方图，分面直方图
    *   核密度估计与之，核密度估计，核密度估计的动机：直方图-核密度估计的动机：直方图
    *   手动自定义，手动图表定制-手动图表定制
    *   `plt.hexbin()` 函数，plt.hexbin：六边形分箱
    *   `plt.hist2d()` 函数，plt.hist2d：二维直方图
    *   Seaborn，直方图、KDE 与密度-直方图、KDE 与密度
    *   简单直方图，直方图、分箱与密度-直方图、分箱与密度
    *   二维直方图，二维直方图与分箱-核密度估计
*   `%history`，相关魔法命令
*   HOG（参见方向梯度直方图）
*   留出集，正确的模型验证方式：留出集
*   Holo Views，其他 Python 可视化库
*   Hunter, John，使用 Matplotlib 进行可视化
*   超参数，2\. 选择模型超参数
    *   （另请参见模型验证）

### I

*   `iloc` 属性 (Pandas)，索引器：loc 和 iloc
*   图像，用于机器学习分析的编码，图像特征
*   不可变数组，索引对象作为，索引作为不可变数组
*   导入，制表符补全，导入时的制表符补全
*   In 对象，IPython，IPython 的 In 和 Out 对象
*   索引对齐
    *   在 DataFrame 中，DataFrame 中的索引对齐
    *   在 Series 中，Series 中的索引对齐
*   索引对象 (Pandas)，Pandas 索引对象
    *   作为不可变数组，索引作为不可变数组
    *   作为有序集合，索引作为有序集合
*   索引
    *   花式（参见花式索引）
    *   层级（参见层级索引）
    *   NumPy 数组：访问单个元素，数组索引：访问单个元素
    *   Pandas，数据索引与选择-其他索引约定
*   IndexSlice 对象，多重索引的 DataFrame
*   指示变量，向量化项目访问与切片
*   内连接，为连接指定集合运算
*   输入/输出历史，IPython，输入与输出历史-相关魔法命令
    *   In 和 Out 对象，IPython 的 In 和 Out 对象
    *   与 shell 相关的魔法命令，与 Shell 相关的魔法命令
    *   抑制输出，抑制输出
    *   下划线快捷方式与先前输出，下划线快捷方式与先前输出
*   安装，Python，安装注意事项
*   整数，Python，Python 整数不仅仅是整数
*   IPython
    *   使用 ? 访问文档，使用 ? 访问文档
    *   使用 ?? 访问源代码，使用 ?? 访问源代码
    *   shell 中的命令行命令，IPython 与 Shell 命令
    *   控制异常，控制异常：%xmode
    *   调试，调试：当阅读回溯信息不够时-调试：当阅读回溯信息不够时
    *   文档，启动 Jupyter Notebook
    *   增强的交互功能，增强的交互功能-与 Shell 相关的魔法命令
    *   错误处理，调试与性能分析-调试：当阅读回溯信息不够时
    *   使用制表符补全探索模块，使用制表符补全探索模块-超越制表符补全：通配符匹配
    *   帮助与文档，启动 Jupyter Notebook





### I

*   输入/输出历史，输入与输出历史-相关魔法命令
*   IPython Shell 中的键盘快捷键，IPython Shell 中的键盘快捷键-其他快捷键
*   启动 Jupyter notebook，启动 Jupyter Notebook
*   启动 shell，启动 IPython Shell
*   学习资源，更多 IPython 资源
*   魔法命令，IPython 魔法命令-魔法函数帮助：?、%magic 和 %lsmagic
*   notebook（参见 Jupyter notebook）
*   从 shell 绘图，从 IPython Shell 绘图
*   性能分析和计时代码，性能分析和计时代码-内存使用分析：%memit 和 %mprun
*   shell 命令，IPython 和 Shell 命令-与 Shell 相关的魔法命令
*   与 shell 相关的魔法命令，与 Shell 相关的魔法命令
*   网络资源，网络资源
*   通配符匹配，超越 Tab 补全：通配符匹配

*   Iris 数据集
    *   分类，监督学习示例：Iris 分类
    *   聚类，无监督学习示例：Iris 聚类
    *   降维，无监督学习示例：Iris 降维
    *   配对图，配对图
    *   散点图，使用 plt.scatter 的散点图
    *   作为表格，Scikit-Learn 中的数据表示
    *   可视化，目标数组

*   `isnull()` 方法，处理空值

*   Isomap
    *   降维，降维：推断未标记数据的结构，无监督学习示例：降维
    *   人脸数据，示例：Isomap 在人脸数据上的应用-示例：Isomap 在人脸数据上的应用

### J

*   jet 颜色映射，选择颜色映射
*   连接，使用连接进行合并
    *   （另请参阅 合并）
    *   类别，连接的类别-多对多连接
    *   数据集，组合数据集：merge 和 join-示例：美国各州数据
    *   多对一，多对一连接
    *   一对一，一对一连接
    *   集合运算，为连接指定集合运算
*   联合分布，联合分布
*   Jupyter notebook，Jupyter：超越普通 Python
    *   调试，调试：当阅读回溯信息不够时-调试：当阅读回溯信息不够时
    *   启动，启动 Jupyter Notebook
    *   从 notebook 绘图，从 Jupyter Notebook 绘图

### K

*   k-means 聚类，聚类：推断未标记数据的标签，深入探讨：k-Means 聚类-示例 2：k-Means 用于颜色压缩
    *   基础，k-Means 简介-k-Means 简介
    *   颜色压缩示例，示例 2：k-Means 用于颜色压缩-示例 2：k-Means 用于颜色压缩
    *   期望最大化算法，期望最大化-期望最大化
    *   高斯混合模型作为解决其弱点的方法，引入高斯混合模型：k-Means 的弱点-引入高斯混合模型：k-Means 的弱点
    *   简单数字数据应用，示例 1：k-Means 在数字数据上的应用-示例 1：k-Means 在数字数据上的应用
*   k-近邻分类器，示例：k-近邻-示例：k-近邻
*   核（定义），实践中的核密度估计
*   核带宽
    *   定义，实践中的核密度估计
    *   通过交叉验证选择，通过交叉验证选择带宽
*   核密度估计 (KDE)，深入探讨：核密度估计-使用我们的自定义估计器
    *   通过交叉验证选择带宽，通过交叉验证选择带宽
    *   使用其进行贝叶斯生成分类，示例：非朴素贝叶斯-使用我们的自定义估计器
    *   自定义估计器，自定义估计器剖析-使用我们的自定义估计器
    *   直方图与，引入核密度估计：直方图-引入核密度估计：直方图
    *   Matplotlib，核密度估计
    *   实践中，实践中的核密度估计-实践中的核密度估计
    *   Seaborn，直方图、KDE 和密度图
*   核 SVM，超越线性边界：核 SVM-超越线性边界：核 SVM
*   核变换，超越线性边界：核 SVM
*   核技巧，超越线性边界：核 SVM
*   键盘快捷键，IPython shell，IPython Shell 中的键盘快捷键-其他快捷键
    *   命令历史，命令历史快捷键
    *   导航，导航快捷键
    *   文本输入，文本输入快捷键
*   Knuth, Donald，性能分析和计时代码

### L

*   标签/标记
    *   分类任务，分类：预测离散标签-分类：预测离散标签
    *   聚类，聚类：推断未标记数据的标签-聚类：推断未标记数据的标签
    *   降维与，降维：推断未标记数据的结构-降维：推断未标记数据的结构




### M

*   机器学习，机器学习
    *   基础，什么是机器学习？-总结
    *   类别，机器学习的类别
    *   分类任务，分类：预测离散标签-分类：预测离散标签
    *   聚类，聚类：在无标签数据上推断标签-聚类：在无标签数据上推断标签
    *   决策树与随机森林，深入探讨：决策树与随机森林-总结
    *   定义，什么是机器学习？
    *   降维，降维：推断无标签数据的结构-降维：推断无标签数据的结构
    *   教育资源，更多机器学习资源
    *   人脸检测流程，应用：人脸检测流程-注意事项与改进
    *   特征工程，特征工程-特征流程
    *   高斯混合模型，深入探讨：高斯混合模型-示例：使用 GMM 生成新数据
    *   超参数与模型验证，超参数与模型验证-总结
    *   k-means 聚类，深入探讨：k-Means 聚类-示例 2：使用 k-Means 进行颜色压缩
    *   核密度估计，深入探讨：核密度估计-使用我们的自定义估计器
    *   线性回归，深入探讨：线性回归-示例：预测自行车流量
    *   流形学习，深入探讨：流形学习-示例：可视化数字中的结构
    *   朴素贝叶斯分类，深入探讨：朴素贝叶斯分类-何时使用朴素贝叶斯
    *   主成分分析，深入探讨：主成分分析-总结
    *   定性示例，机器学习应用的定性示例-降维：推断无标签数据的结构
    *   回归任务，回归：预测连续标签-回归：预测连续标签
    *   Scikit-Learn 基础，Scikit-Learn 简介-总结
    *   监督学习，机器学习的类别
    *   支持向量机，深入探讨：支持向量机-总结
    *   无监督学习，机器学习的类别
*   `%magic`，魔法函数帮助：?, %magic, 和 %lsmagic
*   魔法命令，IPython 魔法命令-魔法函数帮助：?, %magic, 和 %lsmagic
    *   代码执行计时，代码执行计时：%timeit
    *   帮助命令，魔法函数帮助：?, %magic, 和 %lsmagic
    *   IPython 输入/输出历史，输入与输出历史-相关魔法命令
    *   运行外部代码，运行外部代码：%run




*   与 shell 相关，Shell 相关魔法命令

*   流形学习，深入：流形学习-示例：可视化数字中的结构
    *   优缺点，关于流形方法的一些思考
    *   在人脸数据上应用 Isomap，示例：在人脸数据上应用 Isomap-示例：在人脸数据上应用 Isomap
    *   定义，深入：流形学习
    *   HELLO 函数，流形学习："HELLO"
    *   k-means 聚类（参见 k-means 聚类）
    *   多维缩放，多维缩放-非线性嵌入：MDS 失效之处
    *   可视化数字中的结构，示例：可视化数字中的结构-示例：可视化数字中的结构

*   多对一连接，多对一连接

*   间隔，最大化，支持向量机：最大化间隔-调整 SVM：软化间隔

*   掩码，附加索引约定
    *   （另请参见布尔掩码）
    *   布尔数组，布尔数组作为掩码
    *   布尔掩码，比较、掩码和布尔逻辑-使用关键字 and/or 与运算符&/|

*   MATLAB 风格接口，MATLAB 风格接口

*   Matplotlib，使用 Matplotlib 进行可视化
    *   折线图的坐标轴限制，调整绘图：坐标轴限制-调整绘图：坐标轴限制
    *   通过 rcParams 更改默认值，更改默认值：rcParams
    *   颜色条自定义，自定义颜色条-示例：手写数字
    *   配置和样式表，自定义 Matplotlib：配置和样式表-Seaborn 样式
    *   密度和等高线图，密度和等高线图-核密度估计
    *   通用技巧，Matplotlib 通用技巧-面向对象接口
    *   常见问题，Matplotlib 常见问题
    *   直方图、分箱和密度，直方图、分箱和密度-核密度估计
    *   导入，导入 Matplotlib
    *   接口，一个价格，两种接口-面向对象接口
    *   为简单折线图添加标签，为绘图添加标签
    *   线条颜色和样式，调整绘图：线条颜色和样式-调整绘图：线条颜色和样式
    *   MATLAB 风格接口，MATLAB 风格接口
    *   多子图，多子图-plt.GridSpec：更复杂的布局
    *   绘图的对象层次结构，自定义刻度
    *   面向对象接口，面向对象接口
    *   绘图自定义，手动自定义绘图-手动自定义绘图
    *   绘图显示上下文，显示还是不显示？如何展示你的绘图-面向对象接口
    *   绘图图例自定义，自定义绘图图例-多个图例
    *   从脚本绘图，从脚本绘图
    *   从 IPython notebook 绘图，从 Jupyter Notebook 绘图
    *   从 IPython shell 绘图，从 IPython Shell 绘图
    *   资源和文档，更多资源
    *   将图形保存到文件，将图形保存到文件
    *   Seaborn 与，使用 Seaborn 进行可视化-其他 Python 可视化库
    *   设置样式，设置样式
    *   简单折线图，简单折线图-Matplotlib 常见问题
    *   简单散点图，简单散点图-连续误差
    *   样式表，样式表-Seaborn 样式
    *   文本和注释，文本和注释-箭头和注释
    *   三维函数可视化，可视化三维函数-可视化三维函数
    *   三维绘图，Matplotlib 中的三维绘图-示例：可视化莫比乌斯带
    *   刻度自定义，自定义刻度-格式化器和定位器总结
    *   不确定性可视化，可视化不确定性-连续误差
    *   使用 Seaborn 进行可视化，使用 Seaborn 进行可视化-其他 Python 可视化库

*   `%matplotlib`，从 IPython Shell 绘图

*   `max()`函数，最小值和最大值

*   MDS（参见多维缩放）

*   `%memit`，分析内存使用：%memit 和%mprun

*   内存使用，分析，分析内存使用：%memit 和%mprun

*   合并键
    *   on 关键字，on 关键字
    *   规范，合并键的规范-left_index 和 right_index 关键字

*   合并，组合数据集：merge 和 join-示例：美国各州数据
    *   （另请参见连接）
    *   键规范，合并键的规范-left_index 和 right_index 关键字
    *   关系代数与，关系代数
    *   美国各州人口数据示例，示例：美国各州数据-示例：美国各州数据

*   `min()`函数，最小值和最大值

*   Miniconda，安装注意事项

*   缺失数据
    *   特征工程与，特征管道
    *   处理，处理缺失数据-填充空值





*   `NaN`，`NaN`：缺失的数值数据

*   `None`，`None` 作为哨兵值

*   在 Pandas 中操作空值，操作空值-填充空值

*   约定中的权衡，缺失数据约定的权衡

*   莫比乌斯带，示例：可视化莫比乌斯带

*   `%mode`，控制异常：`%xmode`

*   模型（定义），分类：预测离散标签

*   模型参数（定义），分类：预测离散标签

*   模型选择，选择最佳模型-Scikit-Learn 中的验证曲线

    *   偏差-方差权衡，偏差-方差权衡-偏差-方差权衡

    *   Scikit-Learn 中的验证曲线，Scikit-Learn 中的验证曲线-Scikit-Learn 中的验证曲线

*   模型验证，超参数与模型验证-总结

    *   偏差-方差权衡，偏差-方差权衡-偏差-方差权衡

    *   交叉验证，通过交叉验证进行模型验证-通过交叉验证进行模型验证

    *   网格搜索示例，实践中的验证：网格搜索-实践中的验证：网格搜索

    *   留出集，正确的模型验证方式：留出集

    *   学习曲线，学习曲线-学习曲线

    *   模型选择，选择最佳模型-Scikit-Learn 中的验证曲线

    *   朴素方法，错误的模型验证方式

    *   验证曲线，Scikit-Learn 中的验证曲线-Scikit-Learn 中的验证曲线

*   模块，IPython，使用 Tab 补全探索模块-超越 Tab 补全：通配符匹配

*   `%mprun`，分析内存使用：`%memit` 和 `%mprun`

*   多重索引（参见分层索引）

*   多维缩放（MDS），多维缩放-非线性嵌入：MDS 失效之处

    *   基础，多维缩放-多维缩放

    *   局部线性嵌入与，非线性流形：局部线性嵌入-非线性流形：局部线性嵌入

    *   作为流形学习，作为流形学习的 MDS

    *   非线性嵌入，非线性嵌入：MDS 失效之处-非线性嵌入：MDS 失效之处

*   `MultiIndex` 类型，多重索引 Series-MultiIndex 作为额外维度

    *   用于列，用于列的 MultiIndex

    *   创建方法，MultiIndex 的创建方法-用于列的 MultiIndex

    *   显式构造函数，显式 MultiIndex 构造函数

    *   数据的额外维度，MultiIndex 作为额外维度

    *   索引设置/重置，索引设置与重置

    *   索引和切片，索引和切片 MultiIndex-多重索引 DataFrame

    *   键选项，添加 MultiIndex 键

    *   级别名称，MultiIndex 级别名称

    *   多重索引 DataFrame，多重索引 DataFrame

    *   多重索引 Series，多重索引 Series

    *   重排，重排多重索引-索引设置与重置

    *   已排序/未排序索引，已排序和未排序索引

    *   堆叠/解堆叠索引，堆叠与解堆叠索引

*   多项式朴素贝叶斯分类，多项式朴素贝叶斯-示例：文本分类

### N

*   朴素贝叶斯分类，深入探讨：朴素贝叶斯分类-何时使用朴素贝叶斯

    *   优点/缺点，何时使用朴素贝叶斯

    *   贝叶斯分类与，贝叶斯分类

    *   高斯，高斯朴素贝叶斯-高斯朴素贝叶斯

    *   多项式，多项式朴素贝叶斯-示例：文本分类

    *   文本分类示例，示例：文本分类-示例：文本分类

*   `NaN`（非数字）值，从字典列表，Series 中的索引对齐，NaN：缺失的数值数据

*   导航快捷键，导航快捷键

*   神经网络，注意事项与改进

*   噪声过滤，PCA 作为，PCA 作为噪声过滤-PCA 作为噪声过滤

*   `None` 对象，`None` 作为哨兵值

*   非线性嵌入，MDS 与，非线性嵌入：MDS 失效之处-非线性嵌入：MDS 失效之处

*   `notnull()` 方法，操作空值

*   `np.argsort()` 函数，NumPy 中的快速排序：`np.sort` 和 `np.argsort`

*   `np.concatenate()` 函数，数组的连接，回顾：NumPy 数组的连接

*   `np.sort()` 函数，NumPy 中的快速排序：`np.sort` 和 `np.argsort`

*   空值，操作空值-填充空值

    *   检测，检测空值

    *   删除，删除空值-删除空值

    *   填充，填充空值

*   可空数据类型，Pandas 可空数据类型

*   NumPy，NumPy 简介

    *   聚合，聚合：最小值、最大值及之间的一切-示例：美国总统的平均身高是多少？

    *   数组属性，NumPy 数组属性





### A

*   数组基础，NumPy 数组基础-数组的拆分
*   数组索引：访问单个元素，数组索引：访问单个元素
*   数组切片：访问子数组，一维子数组
*   布尔掩码，比较、掩码和布尔逻辑-使用关键字 and/or 与运算符 &/|
*   广播，数组计算：广播-绘制二维函数
*   比较运算符作为通用函数，比较运算符作为通用函数-比较运算符作为通用函数
*   数组计算，NumPy 数组计算：通用函数-通用函数：了解更多
*   Python 中的数据类型，理解 Python 中的数据类型-NumPy 标准数据类型
*   datetime64 数据类型，时间类型数组：NumPy 的 datetime64-时间类型数组：NumPy 的 datetime64
*   文档，NumPy 简介
*   花式索引，花式索引-示例：数据分箱
*   关键字 and/or 与运算符 &/|，使用关键字 and/or 与运算符 &/|
*   数组排序，数组排序-示例：k-近邻算法
*   标准数据类型，NumPy 标准数据类型
*   结构化数组，结构化数据：NumPy 的结构化数组-记录数组：结构化数组的变体
*   通用函数，NumPy 数组计算：通用函数-通用函数：了解更多

### O

*   面向对象接口，面向对象接口
*   偏移量，时间序列，频率和偏移量-频率和偏移量
*   on 关键字，on 关键字
*   独热编码，分类特征
*   一对一连接，一对一连接
*   光学字符识别
    *   数字分类，数字分类-数字分类
    *   高斯混合模型，示例：使用 GMM 生成新数据-示例：使用 GMM 生成新数据
    *   k-均值聚类，示例 1：对数字进行 k-均值聚类-示例 1：对数字进行 k-均值聚类
    *   加载/可视化数字数据，加载和可视化数字数据-加载和可视化数字数据
    *   主成分分析作为噪声过滤，PCA 作为噪声过滤-PCA 作为噪声过滤
    *   用于可视化的主成分分析，用于可视化的 PCA：手写数字-PCA 作为噪声过滤
    *   用于分类数字的随机森林，示例：用于数字分类的随机森林-示例：用于数字分类的随机森林
    *   Scikit-Learn 应用，应用：探索手写数字-数字分类
    *   可视化数字中的结构，示例：可视化数字中的结构-示例：可视化数字中的结构
*   or 关键字，使用关键字 and/or 与运算符 &/|
*   有序集合，作为有序集合的 Index 对象，作为有序集合的索引
*   Out 对象，IPython，IPython 的 In 和 Out 对象
*   外连接，为连接指定集合运算
*   外积，外积
*   异常值，PCA 和，总结
*   输出，抑制，抑制输出
*   过拟合，学习曲线，决策树与过拟合

## P

*   成对图，成对图
*   Pandas，使用 Pandas 进行数据操作
    *   （另请参阅通用函数）
    *   聚合和分组，聚合和分组-分组示例
    *   追加数据集，append 方法
    *   内置文档，使用 Pandas 进行数据操作
    *   合并数据集，合并数据集：concat 和 append-append 方法
    *   复合表达式，query 和 eval 的动机：复合表达式
    *   数据索引和选择，数据索引和选择-其他索引约定
    *   DataFrame 中的数据选择，DataFrame 中的数据选择-其他索引约定
    *   Series 中的数据选择，Series 中的数据选择-索引器：loc 和 iloc
    *   DataFrame 对象，Pandas DataFrame 对象-从 NumPy 结构化数组创建
    *   eval() 和 query()，高性能 Pandas：eval 和 query-性能：何时使用这些函数
    *   处理缺失数据，处理缺失数据-填充空值
    *   层级索引，层级索引-索引设置和重置
    *   Index 对象，Pandas Index 对象
    *   安装，使用 Pandas 进行数据操作
    *   合并/连接数据集，合并数据集：merge 和 join-示例：美国各州数据
    *   Pandas 中的 NaN 和 None，Pandas 中的 NaN 和 None
    *   空值，空值操作-填充空值
    *   可空数据类型，Pandas 可空数据类型
    *   对象，Pandas 对象简介-作为有序集合的索引
    *   数据操作，Pandas 中的数据操作-通用函数：DataFrame 和 Series 之间的操作
    *   数据透视表，数据透视表-示例：出生率数据





## Series 对象
The Pandas Series Object-Constructing Series Objects

### 时间序列
Working with Time Series-Digging into the Data

## 向量化字符串操作
Vectorized String Operations-Going Further with Recipes

## `pandas.eval()` 函数
pandas.eval for Efficient Operations-Local Variables in DataFrame.eval

## 部分切片
Multiply Indexed Series

## 分区（部分排序）
Partial Sorts: Partitioning

## PCA（参见主成分分析）

## `pd.concat()` 函数
- 将重复项视为错误，Treating repeated indices as an error
- 使用进行连接，Simple Concatenation with pd.concat-The append Method
- 使用连接进行连接，Concatenation with Joins
- 重复索引，Duplicate Indices
- 忽略索引，Ignoring the index
- MultiIndex 键，Adding MultiIndex keys

## `pd.date_range()` 函数
Regular Sequences: pd.date_range

## `pd.eval()` 函数
pandas.eval for Efficient Operations-pandas.eval for Efficient Operations

## `pd.merge()` 函数
Combining Datasets: merge and join-Example: US States Data
- 连接的类别，Categories of Joins-Many-to-Many Joins
- 关键字，Specification of the Merge Key-The left_index and right_index Keywords
- left_index/right_index 关键字，The left_on and right_on Keywords-The left_index and right_index Keywords
- 连接键规范，Specification of the Merge Key-The left_index and right_index Keywords
- 关系代数与，Relational Algebra
- 为连接指定集合运算，Specifying Set Arithmetic for Joins

## pdb（Python 调试器）
Debugging: When Reading Tracebacks Is Not Enough

## Perez, Fernando
Jupyter: Beyond Normal Python, Visualization with Matplotlib

## Period 类型
Pandas Time Series Data Structures

## 管道
Validation Curves in Scikit-Learn, Feature Pipelines

## 数据透视表
Pivot Tables-Example: Birthrate Data
- groupby() 操作与，Pivot Tables
- 多级，Multilevel Pivot Tables
- 语法，Pivot Table Syntax-Additional Pivot Table Options
- 泰坦尼克号乘客示例，Motivating Pivot Tables
- 美国出生率数据示例，Example: Birthrate Data-Example: Birthrate Data

## 行星数据集
- 聚合与分组，Planets Data
- 条形图，Bar Plots

## 图例
- 选择元素，Choosing Elements for the Legend
- 自定义，Customizing Plot Legends-Multiple Legends
- 同一坐标轴上的多个图例，Multiple Legends
- 点的大小，Legend for Size of Points

## Plotly
Other Python Visualization Libraries

## 绘图
- 简单折线图的坐标轴限制，Adjusting the Plot: Axes Limits-Adjusting the Plot: Axes Limits
- 条形图，Bar Plots
- 分类图，Categorical Plots
- 通过 rcParams 更改默认值，Changing the Defaults: rcParams
- 颜色条，Customizing Colorbars-Example: Handwritten Digits
- 密度图和等高线图，Density and Contour Plots-Kernel Density Estimation
- 显示上下文，show or No show? How to Display Your Plots-Object-oriented interface
- 直方图、分箱和密度，Histograms, Binnings, and Density-Kernel Density Estimation
- IPython notebook，Plotting from a Jupyter Notebook
- 从 IPython shell，Plotting from an IPython Shell
- 联合分布，Joint Distributions
- 为简单折线图添加标签，Labeling Plots
- 线条颜色和样式，Adjusting the Plot: Line Colors and Styles-Adjusting the Plot: Line Colors and Styles
- 手动自定义，Plot Customization by Hand-Plot Customization by Hand
- Matplotlib，Visualization with Matplotlib
- 多子图，Multiple Subplots-plt.GridSpec: More Complicated Arrangements
- 不确定性可视化，Visualizing Uncertainties-Continuous Errors
- 配对图，Pair Plots
- 图例，Customizing Plot Legends-Multiple Legends
- 从脚本，Plotting from a Script
- Seaborn，Exploring Seaborn Plots-Example: Exploring Marathon Finishing Times
- 简单的 Matplotlib 折线图，Simple Line Plots-Matplotlib Gotchas
- 简单散点图，Matplotlib Gotchas
- 样式表，Stylesheets-Seaborn Style
- 文本和注释，Text and Annotation-Arrows and Annotation
- 三维，Three-Dimensional Plotting in Matplotlib-Example: Visualizing a Möbius Strip
- 三维函数，Visualizing a Three-Dimensional Function-Visualizing a Three-Dimensional Function
- 刻度，Customizing Ticks-Summary of Formatters and Locators





## P

*   二维函数，绘制二维函数
*   各种 Python 图形库，其他 Python 可视化库
*   `plt.axes()`函数，plt.axes：手动创建子图-plt.axes：手动创建子图
*   `plt.contour()`函数，可视化三维函数-可视化三维函数
*   `plt.GridSpec()`函数，plt.GridSpec：更复杂的布局-plt.GridSpec：更复杂的布局
*   `plt.hist2d()`函数，plt.hist2d：二维直方图
*   `plt.imshow()`函数，可视化三维函数-可视化三维函数
*   `plt.legend()`命令，点大小的图例-多个图例
*   `plt.plot()`函数
    *   颜色参数，调整绘图：线条颜色和样式
    *   与`plt.scatter`的对比，使用 plt.scatter 绘制散点图，plot 与 scatter：效率说明
    *   使用其绘制散点图，使用 plt.plot 绘制散点图-使用 plt.plot 绘制散点图
*   `plt.scatter()`函数
    *   与`plt.plot`的对比，使用 plt.scatter 绘制散点图，plot 与 scatter：效率说明
    *   使用其绘制简单散点图，Matplotlib 的注意事项
*   `plt.subplot()`函数，plt.subplot：简单的子图网格-plt.subplot：简单的子图网格
*   `plt.subplots()`函数，plt.subplots：一次性创建整个网格-plt.subplots：一次性创建整个网格
*   多项式基函数，多项式基函数
*   多项式回归模型，Scikit-Learn 中的验证曲线
*   `pop()`方法，DataFrame 作为字典
*   人口数据，美国，合并与连接操作，示例：美国各州数据-示例：美国各州数据
*   主轴，主成分分析简介-PCA 用于降维
*   主成分分析（PCA），深入理解主成分分析-总结
    *   基础知识，主成分分析简介-PCA 用于噪声过滤
    *   选择成分数，选择成分数
    *   降维，PCA 用于降维
    *   特征脸示例，示例：特征脸-示例：特征脸
    *   人脸识别示例，示例：特征脸-示例：特征脸
    *   手写数字示例，PCA 用于可视化：手写数字-选择成分数
    *   成分的含义，成分的含义是什么？-成分的含义是什么？
    *   噪声过滤，PCA 用于噪声过滤-PCA 用于噪声过滤
    *   优点/缺点，总结
    *   用于可视化，PCA 用于可视化：手写数字
*   性能分析
    *   完整脚本，分析完整脚本：%prun
    *   逐行分析，使用%lprun 进行逐行分析
    *   内存使用，分析内存使用：%memit 和%mprun
*   `%prun`，分析完整脚本：%prun
*   Python（通用）
    *   安装注意事项，安装注意事项
    *   使用原因，为什么选择 Python？

## Q

*   `query()`方法
    *   `DataFrame.query()`方法，DataFrame.query 方法
    *   何时使用，性能：何时使用这些函数
*   问号（`?`），使用其访问 IPython 文档，使用?访问文档

## R

*   径向基函数（RBF），超越线性边界：核 SVM
*   降雨量统计，示例：统计降雨天数
*   随机森林，估计器的集成：随机森林-总结
    *   优点/缺点，总结
    *   基础知识，估计器的集成：随机森林-估计器的集成：随机森林
    *   使用其进行数字分类，示例：使用随机森林进行数字分类-示例：使用随机森林进行数字分类
    *   定义，估计器的集成：随机森林
    *   估计器的集成，估计器的集成：随机森林-总结
    *   通过决策树引入，引入随机森林：决策树-决策树与过拟合
    *   回归，随机森林回归-随机森林回归
*   RBF（径向基函数），超越线性边界：核 SVM
*   `rcParams`字典，通过其更改默认值，更改默认值：rcParams
*   RdBu 颜色映射，选择颜色映射
*   记录数组，记录数组：带点花样的结构化数组
*   `reduce()`方法，聚合
*   回归，随机森林回归-随机森林回归
    *   （另见具体形式，例如线性回归）
*   回归任务
    *   定义，机器学习的类别
    *   机器学习，回归：预测连续标签-回归：预测连续标签
*   正则表达式，使用正则表达式的方法
*   正则化，正则化-Lasso 回归（L1 正则化）
    *   Lasso 正则化，Lasso 回归（L1 正则化）
    *   岭回归，岭回归（L2 正则化）
*   关系代数，关系代数
*   `resample()`方法，重采样与频率转换-重采样与频率转换




### S

*   `reset_index()` 方法，索引的设置与重置

*   重塑，数组的重塑

*   岭回归（L2 正则化），岭回归（L2 正则化）

*   右连接，为连接指定集合运算

*   `right_index` 关键字，`left_on` 和 `right_on` 关键字-`left_index` 和 `right_index` 关键字

*   滚动统计，滚动窗口

*   行，沿行排序数组，沿行或列排序

*   `%run`，运行外部代码：%run

*   运行时配置（rc），更改默认值：rcParams

*   散点图（参见简单散点图）

*   `Scikit-Learn` 包，机器学习，Scikit-Learn 简介-总结

    *   基础，Scikit-Learn 简介-总结

    *   数据表示为表格，Scikit-Learn 中的数据表示

    *   数据表示，Scikit-Learn 中的数据表示-目标数组

    *   估计器 API，估计器 API-无监督学习示例：鸢尾花聚类

    *   特征矩阵，特征矩阵

    *   手写数字应用，应用：探索手写数字-数字分类

    *   学习曲线，学习曲线

    *   支持向量分类器，拟合支持向量机-拟合支持向量机

    *   目标数组，目标数组-目标数组

*   `scipy.special` 子模块，专用通用函数

*   脚本

    *   从脚本绘图，从脚本绘图

    *   性能分析，分析完整脚本：%prun

*   `Seaborn`，使用 Seaborn 进行可视化-其他 Python 可视化库

    *   条形图，条形图

    *   分类图，分类图

    *   数据集和绘图类型，探索 Seaborn 绘图-示例：探索马拉松完赛时间

    *   分面直方图，分面直方图

    *   直方图、核密度估计和密度，直方图、KDE 和密度-直方图、KDE 和密度

    *   联合分布，联合分布

    *   马拉松完赛时间示例，示例：探索马拉松完赛时间-示例：探索马拉松完赛时间

    *   Matplotlib 与 Seaborn 对比，探索 Seaborn 绘图-示例：探索马拉松完赛时间

    *   成对图，成对图

    *   样式表，Seaborn 样式

    *   使用 Seaborn 可视化，使用 Seaborn 进行可视化-其他 Python 可视化库

*   西雅图，自行车交通预测

    *   线性回归，示例：预测自行车交通-示例：预测自行车交通

    *   时间序列，示例：可视化西雅图自行车计数-深入数据

*   西雅图，降雨统计，示例：统计雨天

*   半监督学习，机器学习的类别

*   哨兵值，缺失数据约定的权衡，None 作为哨兵值

*   `Series` 对象（Pandas），Pandas Series 对象-构造 Series 对象

    *   构造，构造 Series 对象

    *   数据索引/选择，Series 中的数据选择-索引器：loc 和 iloc

    *   `DataFrame` 作为其字典，DataFrame 作为字典

    *   由其构造的 `DataFrame` 对象，从单个 Series 对象构造

    *   由其字典构造的 `DataFrame` 对象，从 Series 对象字典构造

    *   作为字典，Series 作为专用字典，Series 作为字典

    *   广义 `NumPy` 数组，Series 作为广义 NumPy 数组

    *   层级索引，层级索引-索引的设置与重置

    *   索引对齐，Series 中的索引对齐

    *   索引器属性，索引器：loc 和 iloc

    *   多重索引，多重索引 Series

    *   一维数组，Series 作为一维数组

    *   与 `DataFrame` 之间的操作，通用函数：DataFrame 与 Series 之间的操作

*   Shell，IPython

    *   基础，Shell 快速入门

    *   命令行命令，IPython 和 Shell 命令

    *   命令，IPython 和 Shell 命令-与 Shell 相关的魔法命令

    *   键盘快捷键，IPython Shell 中的键盘快捷键-其他快捷键

    *   启动，启动 IPython Shell

    *   魔法命令，与 Shell 相关的魔法命令

    *   向 Shell 传递值和从 Shell 获取值，向 Shell 传递值和从 Shell 获取值

*   `shift()` 函数，时间位移

*   快捷键

    *   访问上一个输出，下划线快捷键和上一个输出

    *   命令历史，命令历史快捷键

    *   IPython Shell，IPython Shell 中的键盘快捷键-其他快捷键

    *   导航，导航快捷键

    *   文本输入，文本输入快捷键

*   简单直方图，直方图、分箱和密度-直方图、分箱和密度

*   简单线图

    *   坐标轴范围，调整绘图：坐标轴范围-调整绘图：坐标轴范围

    *   标签，为绘图添加标签



*   线条颜色与样式，调整绘图：线条颜色与样式-调整绘图：线条颜色与样式

*   Matplotlib，简单线图-Matplotlib 注意事项

*   简单线性回归，简单线性回归-简单线性回归

*   简单散点图，简单散点图-连续误差

    *   加州城市人口，点大小的图例-多个图例

    *   Matplotlib，Matplotlib 注意事项

    *   plt.plot，使用 plt.plot 绘制散点图-使用 plt.plot 绘制散点图

    *   plt.plot 与 plt.scatter，使用 plt.scatter 绘制散点图，plot 与 scatter：关于效率的说明

    *   plt.scatter，Matplotlib 注意事项

*   slice() 操作，向量化项目访问与切片

*   切片

    *   具有已排序/未排序索引的 MultiIndex，已排序与未排序索引

    *   多重索引 DataFrame，多重索引 DataFrame

    *   NumPy 数组，数组切片：访问子数组-创建数组副本

    *   NumPy 数组：多维子数组，多维子数组

    *   NumPy 数组：一维子数组，一维子数组

    *   NumPy 与 Python，子数组作为无拷贝视图

    *   Pandas 约定，其他索引约定

    *   向量化项目访问与，向量化项目访问与切片

*   数组排序，数组排序-示例：k-近邻算法

    *   沿行或列排序，沿行或列排序

    *   基础，数组排序

    *   使用 np.sort 和 np.argsort 进行快速排序，NumPy 中的快速排序：np.sort 和 np.argsort

    *   k-近邻算法示例，示例：k-近邻算法-示例：k-近邻算法

    *   分区，部分排序：分区

*   源代码，访问，使用 ?? 访问源代码

*   数组分割，数组分割

*   字符串操作（参见向量化字符串操作）

*   结构化数组，结构化数据：NumPy 的结构化数组-记录数组：结构化数组的变体

    *   高级复合类型，更高级的复合类型

    *   创建，探索结构化数组的创建

    *   记录数组，记录数组：结构化数组的变体

*   样式表

    *   《黑客的贝叶斯方法》，《黑客的贝叶斯方法》样式

    *   深色背景，深色背景样式

    *   默认样式，默认样式

    *   FiveThirtyEight 样式，FiveThiryEight 样式

    *   ggplot，ggplot 样式

    *   灰度，灰度样式

    *   Matplotlib，样式表-Seaborn 样式

    *   Seaborn，Seaborn 样式

*   子数组

    *   创建副本，创建数组副本

    *   无拷贝视图，子数组作为无拷贝视图

    *   多维切片，多维子数组

    *   一维切片，一维子数组

*   子图

    *   手动自定义，plt.axes：手动创建子图-plt.axes：手动创建子图

    *   多个，多个子图-plt.GridSpec：更复杂的排列

    *   使用 plt.axes()，plt.axes：手动创建子图-plt.axes：手动创建子图

    *   使用 plt.GridSpec()，plt.GridSpec：更复杂的排列-plt.GridSpec：更复杂的排列

    *   使用 plt.subplot()，plt.subplot：简单的子图网格-plt.subplot：简单的子图网格

    *   使用 plt.subplots()，plt.subplots：一次性创建整个网格-plt.subplots：一次性创建整个网格

*   suffixes 关键字，重叠列名：suffixes 关键字

*   监督学习，机器学习的类别

    *   分类任务，分类：预测离散标签-分类：预测离散标签

    *   回归任务，回归：预测连续标签-回归：预测连续标签

*   支持向量（定义），拟合支持向量机

*   支持向量分类器，拟合支持向量机-拟合支持向量机

*   支持向量机（SVM），深入理解支持向量机-总结

    *   优点/缺点，总结

    *   人脸识别示例，示例：人脸识别-示例：人脸识别

    *   拟合，拟合支持向量机-拟合支持向量机

    *   核函数与，超越线性边界：核 SVM-超越线性边界：核 SVM

    *   最大化间隔，支持向量机：最大化间隔

    *   动机，支持向量机的动机-调整 SVM：软化间隔

    *   简单人脸检测器，HOG 实战：简单人脸检测器

    *   软化间隔，调整 SVM：软化间隔-调整 SVM：软化间隔

*   曲面图，三维，线框图与曲面图-线框图与曲面图

### T

*   t-分布随机邻域嵌入（t-SNE），关于流形方法的一些思考，示例 1：在数字上使用 k-Means

*   制表符补全




### 探索 IPython 模块
- 使用 Tab 补全探索模块 - 超越 Tab 补全：通配符匹配
- 对象内容的补全，对象内容的 Tab 补全
- 导入时的补全，导入时的 Tab 补全

### 表格，数据作为
Scikit-Learn 中的数据表示

### 目标数组
目标数组 - 目标数组

### 词频-逆文档频率 (TF-IDF)
文本特征

### 文本
文本与注释 - 箭头与注释
- （另见图表注释）
- 特征工程，文本特征 - 文本特征
- 变换与位置，变换与文本位置 - 变换与文本位置

### 文本输入快捷键
文本输入快捷键

### 三维绘图
- 等高线图，三维等高线图 - 三维等高线图
- 使用 Matplotlib，Matplotlib 中的三维绘图 - 示例：可视化莫比乌斯带
- 莫比乌斯带可视化，示例：可视化莫比乌斯带
- 点与线，三维点与线
- 曲面图，线框图与曲面图 - 线框图与曲面图
- 曲面三角剖分，曲面三角剖分
- 线框图，线框图与曲面图 - 曲面三角剖分

### 刻度（刻度线）
- 自定义，自定义刻度 - 格式化器与定位器总结
- 花式格式，花式刻度格式 - 花式刻度格式
- 格式化器/定位器选项，格式化器与定位器总结
- 隐藏刻度或标签，隐藏刻度或标签 - 隐藏刻度或标签
- 主刻度与次刻度，主刻度与次刻度
- 减少/增加数量，减少或增加刻度数量

### 吉洪诺夫正则化
岭回归（L2 正则化）

### %time
计时代码片段：%timeit 和 %time

### 时间序列
- 条形图，条形图
- Pandas 中的日期与时间，Pandas 中的日期与时间：两全其美
- datetime64，时间类型化数组：NumPy 的 datetime64 - 时间类型化数组：NumPy 的 datetime64
- 频率代码，频率与偏移量 - 频率与偏移量
- 按时间戳索引数据，Pandas 时间序列：按时间索引
- 原生 Python 日期与时间，原生 Python 日期与时间：datetime 和 dateutil
- 偏移量，频率与偏移量 - 频率与偏移量
- Pandas，处理时间序列 - 深入数据
- Pandas 时间序列数据结构，Pandas 时间序列数据结构
- `pd.date_range()`，规则序列：pd.date_range
- Python 与 Pandas，Python 中的日期与时间 - Pandas 中的日期与时间：两全其美
- 重采样与转换频率，重采样与转换频率 - 重采样与转换频率
- 滚动统计，滚动窗口
- 西雅图自行车计数示例，示例：可视化西雅图自行车计数 - 深入数据
- 时间偏移，时间偏移
- 类型化数组，时间类型化数组：NumPy 的 datetime64 - 时间类型化数组：NumPy 的 datetime64

### Timedelta 类型
Pandas 时间序列数据结构

### %timeit
计时代码执行：%timeit，计时代码片段：%timeit 和 %time

### Timestamp 类型
Pandas 时间序列数据结构

### 时间戳，按时间戳索引数据
Pandas 时间序列：按时间索引

### 计时，代码
计时代码执行：%timeit，分析与计时代码 - 计时代码片段：%timeit 和 %time

### transform() 方法
变换

### 变换
- 修改，变换与文本位置 - 变换与文本位置
- 文本位置与，变换与文本位置 - 变换与文本位置

### 三角剖分曲面图
曲面三角剖分

### 三角函数
三角函数

### 二折交叉验证
通过交叉验证进行模型验证

### U

### ufuncs（参见通用函数）

### 一元 ufuncs
探索 NumPy 的 Ufuncs

### 不确定性，可视化
- 基本误差线，基本误差线
- 连续误差，连续误差
- Matplotlib，可视化不确定性 - 连续误差

### 欠拟合
偏差-方差权衡，学习曲线

### 下划线 (_) 快捷键
下划线快捷键与之前的输出

### 通用函数 (ufuncs)
NumPy 数组上的计算：通用函数 - Ufuncs：了解更多
- 绝对值，绝对值
- 高级特性，高级 Ufunc 特性 - 外积
- 聚合，聚合
- 数组算术，数组算术
- 基础，Ufuncs 简介 - 专用 Ufuncs
- 比较运算符作为，比较运算符作为 Ufuncs - 比较运算符作为 Ufuncs
- 指数，指数与对数





### U

*   索引对齐，Ufuncs: 索引对齐-DataFrame 中的索引对齐
*   索引保留，Ufuncs: 索引保留
*   对数，指数与对数
*   在 Pandas 中操作数据，在 Pandas 中操作数据-Ufuncs: DataFrame 与 Series 之间的操作
*   DataFrame 与 Series 之间的操作，Ufuncs: DataFrame 与 Series 之间的操作
*   外积，外积
*   Python 循环的缓慢，循环的缓慢
*   专用 ufuncs，专用 Ufuncs
*   指定输出，指定输出
*   三角函数，三角函数
*   `unstack()` 方法，MultiIndex 作为额外维度
*   无监督学习
    *   聚类，聚类：为无标签数据推断标签-聚类：为无标签数据推断标签，无监督学习示例：鸢尾花聚类
    *   定义，机器学习的类别
    *   降维，示例：手写数字，降维：推断无标签数据的结构-降维：推断无标签数据的结构，无监督学习示例：鸢尾花降维，无监督学习示例：降维
    *   PCA（参见主成分分析）

### V

*   验证（参见模型验证）
*   验证曲线，Scikit-Learn 中的验证曲线-Scikit-Learn 中的验证曲线
*   变量
    *   动态类型，理解 Python 中的数据类型
    *   与 Shell 传递值，向 Shell 传递值及从 Shell 获取值
*   方差，在偏差-方差权衡中，偏差-方差权衡-偏差-方差权衡
*   向量化字符串操作，向量化字符串操作-进一步探索食谱
    *   基础，向量化字符串操作
    *   指示变量，向量化项访问与切片
    *   类似 Python 字符串方法的方法，类似 Python 字符串方法的方法
    *   使用正则表达式的方法，使用正则表达式的方法
    *   食谱数据库示例，示例：食谱数据库-进一步探索食谱
    *   表格，Pandas 字符串方法表格-指示变量
    *   向量化项访问与切片，向量化项访问与切片
*   Vega/Vega-Lite，其他 Python 可视化库
*   小提琴图，示例：探索马拉松完赛时间
*   viridis 颜色映射，选择颜色映射
*   可视化软件（参见 Matplotlib；Seaborn）

### W

*   Wickham, Hadley，groupby：拆分、应用、合并
*   通配符匹配，超越 Tab 补全：通配符匹配
*   线框图，线框图与曲面图-曲面三角剖分
*   词频统计，文本特征

## 关于作者

**Jake VanderPlas** 是 Google Research 的一名软件工程师，致力于开发支持数据密集型研究的工具。Jake 创建并开发了用于数据密集型科学的 Python 工具，包括 Scikit-Learn、SciPy、AstroPy、Altair、JAX 等众多软件包。他积极参与更广泛的数据科学社区，在数据科学领域的各种会议上开发并展示关于科学计算主题的演讲和教程。

## 版权页

*Python Data Science Handbook* 封面上的动物是墨西哥珠毒蜥（*Heloderma horridum*），一种在墨西哥和危地马拉部分地区发现的爬行动物。希腊语 *heloderma* 翻译为“有凸起的皮肤”，指的是这种蜥蜴皮肤独特的珠状纹理。这些凸起是*皮内成骨*，每个都包含一小块骨头，起到保护性盔甲的作用。

墨西哥珠毒蜥呈黑色，带有黄色斑块和条纹。它头部宽阔，尾巴粗壮，储存脂肪以帮助其在炎热的夏季月份（此时它不活跃）生存。平均而言，这些蜥蜴长 22-36 英寸，重约 1.8 磅。与大多数蛇和蜥蜴一样，墨西哥珠毒蜥的舌头是其主要的感觉器官。它会反复伸出舌头，从环境中收集气味颗粒，并探测猎物（或在交配季节探测潜在的配偶）。

它和吉拉毒蜥（一种近亲）是世界上仅有的有毒蜥蜴。当受到威胁时，墨西哥珠毒蜥会咬住并紧紧钳住，不断咀嚼，因为它无法一次性释放大量毒液。这种咬伤和毒液的后效极其痛苦，但对人类很少致命。珠毒蜥的毒液含有已被合成用于帮助治疗糖尿病的酶，进一步的药理学研究正在进行中。它因栖息地丧失、为宠物贸易而偷猎以及当地人出于恐惧而杀害而濒临灭绝。这种动物在其生活的两个国家都受到法律保护。O'Reilly 封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由 Karen Montgomery 制作，基于 Wood 的 *Animate Creation* 中的一幅黑白版画。封面字体是 Gilroy Semibold 和 Guardian Sans。正文字体是 Adobe Minion Pro；标题字体是 Adobe Myriad Condensed；代码字体是 Dalton Maag 的 Ubuntu Mono。

