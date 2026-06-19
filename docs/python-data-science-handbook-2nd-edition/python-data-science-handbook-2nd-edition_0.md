
![](img/cover.png)

# Python 数据科学手册

作者：杰克·范德普拉斯

版权所有 © 2022 杰克·范德普拉斯。保留所有权利。

印刷于美国。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广。大多数图书也提供在线版本（[`oreilly.com`](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 `corporate@oreilly.com`。

*   组稿编辑：杰西卡·哈伯曼
*   开发编辑：吉尔·伦纳德
*   制作编辑：丹尼尔·埃尔法鲍姆
*   内页设计师：大卫·富塔托
*   封面设计师：凯伦·蒙哥马利
*   插画师：凯特·杜利亚
*   2022 年 12 月：第二版

# 早期发布版本修订历史

*   2022-01-18：首次发布

发布详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098121228`](http://oreilly.com/catalog/errata.csp?isbn=9781098121228)。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Python 数据科学手册*、封面图片及相关商业外观是 O'Reilly Media, Inc. 的商标。

本书所表达的观点为作者个人观点，不代表出版商观点。虽然出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的损害。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-12116-7

[LSI]

# 前言

## 什么是数据科学？

这是一本关于使用 Python 进行数据科学的书，这立刻引出了一个问题：什么是*数据科学*？这是一个出奇难以精确定义的概念，尤其是考虑到这个术语已经变得如此普遍。直言不讳的批评者们各执一词，有人认为这个术语是多余的标签（毕竟，哪门科学不涉及数据？），也有人认为它只是一个简单的流行词，仅仅是为了给简历增色和吸引过度热情的技术招聘人员的注意。

在我看来，这些批评忽略了一些重要的东西。数据科学，尽管其表面充满炒作，或许是我们对跨学科技能集合的最佳标签，这些技能在工业和学术界的许多应用中正变得日益重要。这种跨学科特性是关键：在我看来，数据科学目前最好的定义体现在德鲁·康威的数据科学维恩图中，该图于 2010 年 9 月首次发表在他的博客上：

![数据科学维恩图](img/Data_Science_VD.png)

###### 图 P-1。德鲁·康威的数据科学维恩图

（来源：[德鲁·康威](http://drewconway.com/zia/2013/3/26/the-data-science-venn-diagram)。经许可使用。）

虽然图中的一些交集标签有点戏谑，但这个图表抓住了我认为人们所说的“数据科学”的本质：它从根本上说是一门*跨学科*的学科。数据科学包含三个截然不同但相互重叠的领域：*统计学家*的技能，他们懂得如何建模和总结数据集（这些数据集正变得越来越大）；*计算机科学家*的技能，他们能够设计和使用算法来高效地存储、处理和可视化这些数据；以及*领域专业知识*——我们可以将其视为某个学科的“经典”训练——这对于提出正确的问题并将答案置于相应背景中都是必需的。

考虑到这一点，我鼓励您不要将数据科学视为一个需要学习的新知识领域，而是将其视为一套可以在您当前专业领域内应用的新技能。无论您是在报告选举结果、预测股票回报、优化在线广告点击、识别显微镜照片中的微生物、寻找新的天体类别，还是在任何其他领域处理数据，本书的目标都是让您能够针对所选主题领域提出并回答新的问题。

## 本书适合谁？

在我于华盛顿大学以及各种技术会议和聚会上的教学中，我听到的最常见问题之一是：“我应该如何学习 Python？”提问者通常是具有技术背景的学生、开发者或研究人员，他们通常已经具备了编写代码和使用计算与数值工具的扎实基础。这些人大多不是想学习 Python *本身*，而是想学习这门语言，目的是将其作为数据密集型和计算科学的工具。虽然网上有大量针对这类受众的视频、博客文章和教程，但我一直对这个问题缺乏一个统一的好答案感到沮丧；这正是本书的灵感来源。

本书并非 Python 或通用编程的入门读物；我假设读者已经熟悉 Python 语言，包括定义函数、赋值变量、调用对象方法、控制程序流程以及其他基本任务。相反，它旨在帮助 Python 用户学习使用 Python 的数据科学栈——诸如 `IPython`、`NumPy`、`Pandas`、`Matplotlib`、`Scikit-Learn` 等库及相关工具——来有效地存储、操作数据并从中获取洞察。

## 为什么选择 Python？

在过去的几十年里，Python 已经成为科学计算任务（包括大型数据集的分析和可视化）的一流工具。这对于 Python 语言的早期支持者来说可能有些意外：该语言本身并非专门为数据分析或科学计算而设计。Python 在数据科学中的实用性主要源于庞大而活跃的第三方包生态系统：用于操作同质数组数据的 `NumPy`，用于操作异质和带标签数据的 `Pandas`，用于常见科学计算任务的 `SciPy`，用于出版级可视化的 `Matplotlib`，用于交互式执行和共享代码的 `IPython`，用于机器学习的 `Scikit-Learn`，以及后续页面将提到的许多其他工具。

如果您正在寻找 Python 语言本身的指南，我建议您参考本书的姊妹项目，“[Python 语言快速之旅](https://github.com/jakevdp/WhirlwindTourOfPython)”。这份简短的报告概述了 Python 语言的基本特性，面向已经熟悉一种或多种其他编程语言的数据科学家。

## 本书大纲

本书每一章都聚焦于一个特定的包或工具，它们共同构成了 Python 数据科学故事的基础部分。

1.  IPython 和 Jupyter：这些包提供了许多使用 Python 的数据科学家工作的计算环境。
2.  NumPy：该库提供了 `ndarray`，用于在 Python 中高效存储和操作密集数据数组。
3.  Pandas：该库提供了 `DataFrame`，用于在 Python 中高效存储和操作带标签/列式数据。
4.  Matplotlib：该库提供了在 Python 中进行灵活范围数据可视化的能力。
5.  Scikit-Learn：该库提供了最重要且成熟的机器学习算法的高效且简洁的 Python 实现。



PyData 的世界无疑远不止这五个包，而且每天都在发展壮大。考虑到这一点，我通过这些页面尽一切努力提供其他有趣的工作、项目和包的参考，这些都在推动 Python 所能实现的边界。尽管如此，这五个包目前仍是 Python 数据科学领域许多工作的基础，即使生态系统在其周围持续发展，我预计它们仍将保持重要性。

# 使用代码示例

补充材料（代码示例、图表等）可在[`http://github.com/jakevdp/PythonDataScienceHandbook/`](http://github.com/jakevdp/PythonDataScienceHandbook/)下载。本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在你的程序和文档中使用它。除非你复制了代码的很大一部分，否则你不需要联系我们获取许可。例如，编写一个使用本书中几个代码块的程序不需要许可。销售或分发 O'Reilly 书籍示例的 CD-ROM 则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量的示例代码纳入你的产品文档则需要许可。

我们感谢但不要求署名。署名通常包括标题、作者、出版商和 ISBN。例如：

##### 示例 P-1.

**Python 数据科学手册** 作者：Jake VanderPlas (O’Reilly)。版权所有 2016 Jake VanderPlas, 978-1-491-91205-8。

如果你觉得你对代码示例的使用超出了合理使用或上述许可的范围，请随时通过`permissions@oreilly.com`联系我们。

# 安装注意事项

安装 Python 和支持科学计算的库套件非常直接。本节将概述设置计算机时的一些注意事项。

虽然有多种安装 Python 的方法，但我建议在数据科学中使用的是 Anaconda 发行版，无论你使用 Windows、Linux 还是 Mac OS X，其工作方式都类似。Anaconda 发行版有两种形式：

*   [`Miniconda`](http://conda.pydata.org/miniconda.html) 提供 Python 解释器本身，以及一个名为`conda`的命令行工具，它作为一个面向 Python 包的跨平台包管理器，其精神类似于 Linux 用户可能熟悉的`apt`或`yum`工具。

*   [`Anaconda`](https://www.continuum.io/downloads) 包含 Python 和`conda`，此外还捆绑了一套其他预装的、面向科学计算的包。由于这个捆绑包的大小，预计安装将占用几个 GB 的磁盘空间。

Anaconda 中包含的任何包也可以手动安装在 Miniconda 之上；因此，我建议从 Miniconda 开始。

要开始，请下载并安装 Miniconda 包——确保选择 Python 3 版本——然后安装本书中使用的核心包：

```
[~]$ conda install numpy pandas scikit-learn matplotlib seaborn jupyter
```

在整本书中，我们还将使用 Python 科学生态系统中其他更专业的工具；安装通常就像输入`conda install packagename`一样简单。有关`conda`的更多信息，包括有关创建和使用`conda`环境的信息（我*强烈*推荐），请参阅[`conda`的在线文档](http://conda.pydata.org/docs/)。

# 第 1 章 IPython：超越普通 Python

Python 的开发环境有很多选择，我经常被问到我自己工作中使用哪一个。我的回答有时会让人惊讶：我偏好的环境是[`IPython`](http://ipython.org/)加上一个文本编辑器（在我的情况下，根据我的心情选择 Emacs 或 VSCode）。`IPython`（*交互式 Python*的缩写）由 Fernando Perez 于 2001 年启动，作为一个增强的 Python 解释器，此后已发展成为一个旨在提供 Perez 所说的“研究计算整个生命周期的工具”的项目。如果 Python 是我们数据科学任务的引擎，你可以将`IPython`视为交互式控制面板。

除了作为 Python 的有用交互式接口外，`IPython`还为语言提供了许多有用的语法补充；我们将在这里介绍其中最有用的部分。此外，`IPython`与[`Jupyter`项目](http://jupyter.org)紧密相连，该项目提供了一个基于浏览器的笔记本，对开发、协作、共享甚至发布数据科学结果非常有用。`IPython`笔记本实际上是更广泛的`Jupyter`笔记本结构的一个特例，该结构涵盖了 Julia、R 和其他编程语言的笔记本。作为笔记本格式有用性的一个例子，看看你正在阅读的页面：本书的整个手稿都是作为一组`IPython`笔记本编写的。

`IPython`是关于有效地使用 Python 进行交互式科学和数据密集型计算。本章将首先介绍一些对数据科学实践有用的`IPython`特性，特别关注它在 Python 标准特性之外提供的语法。接下来，我们将更深入地探讨一些更有用的“魔法命令”，这些命令可以加速创建和使用数据科学代码的常见任务。最后，我们将介绍笔记本的一些特性，这些特性使其在理解数据和共享结果方面非常有用。

## Shell 还是 Notebook？

本章我们将讨论使用`IPython`的两种主要方式：`IPython` shell 和`IPython` notebook。本章的大部分内容与两者都相关，示例将根据最方便的方式在两者之间切换。在少数仅与其中一种相关的部分，我们将明确说明这一事实。在我们开始之前，先说说如何启动`IPython` shell 和`IPython` notebook。

### 启动 IPython Shell

本章，像本书的大部分内容一样，不是设计来被动吸收的。我建议你在阅读时，跟随并尝试我们介绍的工具和语法：通过这样做建立的肌肉记忆将比仅仅阅读它有用得多。首先通过在命令行输入`ipython`来启动`IPython`解释器；或者，如果你安装了像 Anaconda 或 EPD 这样的发行版，可能会有一个特定于你系统的启动器（我们将在“IPython 中的帮助和文档”中更全面地讨论这一点）。

一旦你这样做，你应该会看到如下提示：

```
Python 3.9.2 (v3.9.2:1a79785e3e, Feb 19 2021, 09:06:10)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.21.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]:
```

这样，你就准备好跟随了。

### 启动 Jupyter Notebook

`Jupyter` notebook 是`IPython` shell 的基于浏览器的图形界面，并在其基础上构建了丰富的动态显示功能。除了执行 Python/`IPython`语句外，笔记本还允许用户包含格式化文本、静态和动态可视化、数学方程、JavaScript 小部件等等。此外，这些文档可以保存为一种方式，让其他人可以在自己的系统上打开并执行代码。

尽管`IPython` notebook 是通过你的网络浏览器窗口查看和编辑的，但它必须连接到一个正在运行的 Python 进程才能执行代码。这个进程（称为“内核”）可以通过在你的系统 shell 中运行以下命令来启动：

```
$ jupyter lab
```



此命令将启动一个本地 Web 服务器，你的浏览器可以访问它。它会立即输出一条日志，显示其正在执行的操作；该日志将类似于以下内容：

```
$ jupyter lab
[ServerApp] Serving notebooks from local directory: /Users/jakevdp/PythonDataScienceHandbook
[ServerApp] Jupyter Server 1.4.1 is running at:
[ServerApp] http://localhost:8888/lab?token=dd852649
[ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
```

执行该命令后，你的默认浏览器应会自动打开并导航到列出的本地 URL；确切地址取决于你的系统。如果浏览器未自动打开，你可以打开一个窗口并手动输入此地址（本例中为 `http://localhost:8888/lab`）。

## IPython 中的帮助与文档

如果你在本章中只阅读一个部分，请阅读这一节：我发现这里讨论的工具是 IPython 对我日常工作流程最具变革性的贡献。

当一个精通技术的人被要求帮助朋友、家人或同事解决计算机问题时，大多数情况下，这与其说是知道答案，不如说是知道如何快速找到未知的答案。在数据科学中也是如此：可搜索的网络资源，如在线文档、邮件列表讨论和 StackOverflow 答案，包含大量信息，即使（尤其是？）是你之前曾搜索过的主题。成为一名有效的数据科学实践者，与其说是记住每种可能情况应使用的工具或命令，不如说是学会如何有效地找到你不知道的信息，无论是通过网络搜索引擎还是其他方式。

IPython/Jupyter 最有用的功能之一是缩短用户与能帮助他们有效工作的文档和搜索之间的差距。虽然网络搜索在回答复杂问题时仍然发挥作用，但仅通过 IPython 就能找到大量惊人的信息。以下是一些 IPython 可以通过几次按键帮助回答的问题示例：

*   我如何调用这个函数？它有哪些参数和选项？

*   这个 Python 对象的源代码是什么样的？

*   我导入的这个包里有什么？这个对象有哪些属性或方法？

在这里，我们将讨论 IPython 用于快速访问这些信息的工具，即用于探索文档的 `?` 字符、用于探索源代码的 `??` 字符，以及用于自动补全的 Tab 键。

### 使用 `?` 访问文档

Python 语言及其数据科学生态系统是以用户为中心构建的，其中很大一部分就是文档的访问。每个 Python 对象都包含一个字符串的引用，称为 *doc string*（文档字符串），在大多数情况下，它包含对象的简要摘要及其使用方法。Python 有一个内置的 `help()` 函数，可以访问此信息并打印结果。例如，要查看内置 `len` 函数的文档，你可以执行以下操作：

```
In [1]: help(len)
Help on built-in function len in module builtins:

len(obj, /)
    Return the number of items in a container.
```

根据你的解释器，此信息可能显示为内联文本，或在某个单独的弹出窗口中显示。

由于查找对象的帮助信息非常常见且有用，IPython 引入了 `?` 字符作为访问此文档和其他相关信息的简写：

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

甚至对象本身，带有其类型的文档：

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

请注意，要为我们的函数创建文档字符串，我们只需在第一行放置一个字符串字面量。因为文档字符串通常是多行的，按照惯例，我们使用 Python 的三引号表示法来表示多行字符串。

现在我们将使用 `?` 标记来查找此文档字符串：

```
In [7]: square?
Signature: square(a)
Docstring: Return the square of a.
File:      <ipython-input-6>
Type:      function
```

通过文档字符串快速访问文档是你应该养成始终为编写的代码添加此类内联文档习惯的原因之一！

### 使用 `??` 访问源代码

因为 Python 语言非常易于阅读，通常可以通过阅读你好奇对象的源代码来获得更深层次的理解。IPython 提供了一个使用双问号 (`??`) 访问源代码的快捷方式：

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

对于像这样的简单函数，双问号可以快速洞察其底层细节。

如果你经常使用它，你会注意到有时 `??` 后缀不显示任何源代码：这通常是因为相关对象不是用 Python 实现的，而是用 C 或其他一些编译扩展语言实现的。如果是这种情况，`??` 后缀将给出与 `?` 后缀相同的输出。你会发现这在许多 Python 内置对象和类型中尤其常见，例如上面的 `len`：

```
In [9]: len??
Signature: len(obj, /)
Docstring: Return the number of items in a container.
Type:      builtin_function_or_method
```

使用 `?` 和/或 `??` 提供了一个强大而快捷的接口，用于查找有关任何 Python 函数或模块功能的信息。

### 使用 Tab 补全探索模块

IPython 的另一个有用接口是使用 Tab 键进行自动补全和探索对象、模块和命名空间的内容。在接下来的示例中，我们将使用 `<TAB>` 来表示何时应按下 Tab 键。

#### 对象内容的 Tab 补全

每个 Python 对象都有各种与之关联的属性和方法。就像之前讨论的 `help` 函数一样，Python 有一个内置的 `dir` 函数，它返回这些属性和方法的列表，但 Tab 补全界面在实践中更容易使用。要查看对象所有可用属性的列表，你可以输入对象的名称，后跟一个句点 (`.`) 字符和 Tab 键：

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



尽管 Python 并未严格区分公共/外部属性与私有/内部属性，但按照惯例，会使用前导下划线来表示此类方法。为清晰起见，这些私有方法和特殊方法默认情况下会从列表中省略，但可以通过显式输入下划线来列出它们：

```
In [10]: L._<TAB>
           __add__             __delattr__     __eq__
           __class__           __delitem__     __format__()
           __class_getitem__() __dir__()       __ge__            >
           __contains__        __doc__         __getattribute__
```

为简洁起见，我们仅展示了输出的前几列。其中大部分是 Python 的特殊双下划线方法（通常昵称为“dunder”方法）。

#### 导入时的 Tab 补全

Tab 补全在从包中导入对象时也很有用。这里我们将用它来查找 `itertools` 包中所有以 `co` 开头的可能导入项：

```
In [10]: from itertools import co<TAB>
         combinations()                  compress()
         combinations_with_replacement() count()
```

类似地，你可以使用 Tab 补全来查看你的系统上有哪些可用的导入项（这会根据你的 Python 会话可见的第三方脚本和模块而变化）：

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

#### 超越 Tab 补全：通配符匹配

如果你知道要查找的对象或属性的前几个字符，Tab 补全很有用，但如果你想匹配单词中间或末尾的字符，它就没什么帮助了。针对这种用例，IPython 提供了一种使用 `*` 字符进行名称通配符匹配的方法。

例如，我们可以用它来列出命名空间中所有以 `Warning` 结尾的对象：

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

类似地，假设我们正在寻找一个名称中包含 `find` 这个词的字符串方法。我们可以这样搜索：

```
In [11]: str.*find*?
str.find
str.rfind
```

我发现这种灵活的通配符搜索在熟悉新包或重新了解一个熟悉的包时，对于查找特定命令非常有用。

## IPython Shell 中的键盘快捷键

如果你在电脑上花费任何时间，你可能已经在工作流程中发现了键盘快捷键的用处。最熟悉的可能是用于在各种程序和系统中复制粘贴的 `Cmd-C` 和 `Cmd-V`（或 `Ctrl-C` 和 `Ctrl-V`）。高级用户往往更进一步：像 Emacs、Vim 等流行的文本编辑器通过复杂的按键组合为用户提供了令人难以置信的操作范围。

IPython shell 没有做到这一步，但它确实提供了一些键盘快捷键，以便在输入命令时快速导航。这些快捷键实际上并非由 IPython 本身提供，而是通过其依赖的 GNU Readline 库实现的：因此，以下某些快捷键可能会因你的系统配置而异。此外，虽然其中一些快捷键在基于浏览器的 notebook 中也有效，但本节主要介绍 IPython shell 中的快捷键。

一旦你习惯了这些快捷键，它们对于在不将手从“主”键盘位置移开的情况下快速执行某些命令非常有用。如果你是 Emacs 用户或有使用 Linux 风格 shell 的经验，以下内容会非常熟悉。我们将这些快捷键分为几类：*导航快捷键*、*文本输入快捷键*、*命令历史快捷键*和*杂项快捷键*。

### 导航快捷键

虽然使用左右箭头键在行中前后移动是显而易见的，但还有其他选项不需要将手从“主”键盘位置移开：

| 按键 | 操作 |
| --- | --- |
| `Ctrl-a` | 将光标移动到行首 |
| `Ctrl-e` | 将光标移动到行尾 |
| `Ctrl-b` 或左箭头键 | 将光标向后移动一个字符 |
| `Ctrl-f` 或右箭头键 | 将光标向前移动一个字符 |

### 文本输入快捷键

虽然每个人都熟悉使用 Backspace 键删除前一个字符，但够到该键通常需要一些轻微的手指动作，而且一次只能删除一个字符。在 IPython 中，有几个快捷键可以删除你正在输入的文本的某些部分。其中最直接有用的是删除整行文本的命令。如果你发现自己使用 `Ctrl-b` 和 `Ctrl-d` 的组合而不是伸手去按 Backspace 来删除前一个字符，那么你就知道这些快捷键已经成为你的第二天性了！

| 按键 | 操作 |
| --- | --- |
| Backspace 键 | 删除行中的前一个字符 |
| `Ctrl-d` | 删除行中的下一个字符 |
| `Ctrl-k` | 剪切从光标到行尾的文本 |
| `Ctrl-u` | 剪切从行首到光标处的文本 |
| `Ctrl-y` | 粘贴（即恢复）之前剪切的文本 |
| `Ctrl-t` | 转置（即交换）前两个字符 |

### 命令历史快捷键

也许这里讨论的最有影响力的快捷键是 IPython 提供的用于导航命令历史的快捷键。这个命令历史超出了你当前的 IPython 会话：你的整个命令历史都存储在你的 IPython 配置目录中的一个 SQLite 数据库中。访问这些历史记录最直接的方法是使用上下箭头键逐步浏览历史记录，但也有其他选项：

| 按键 | 操作 |
| --- | --- |
| `Ctrl-p`（或上箭头键） | 访问历史记录中的上一个命令 |
| `Ctrl-n`（或下箭头键） | 访问历史记录中的下一个命令 |
| `Ctrl-r` | 反向搜索命令历史记录 |

反向搜索可能特别有用。回想一下，在上一节中我们定义了一个名为 `square` 的函数。让我们在一个新的 IPython shell 中反向搜索我们的 Python 历史记录，再次找到这个定义。当你在 IPython 终端中按下 `Ctrl-r` 时，你会看到以下提示：

```
In [1]:
(reverse-i-search)`':
```

如果你开始在此提示符下输入字符，IPython 将自动填充最近匹配这些字符的命令（如果有的话）：

```
In [1]:
(reverse-i-search)`sqa': square??
```

在任何时候，你都可以添加更多字符来细化搜索，或者再次按 `Ctrl-r` 来进一步搜索匹配查询的另一个命令。如果你在上一节中跟着操作了，再按两次 `Ctrl-r` 会得到：

```
In [1]:
(reverse-i-search)`sqa': def square(a):
    """Return the square of a"""
    return a ** 2
```

一旦找到你要找的命令，按 Return 键，搜索就会结束。然后我们可以使用检索到的命令，并继续我们的会话：

```
In [1]: def square(a):
    """Return the square of a"""
    return a ** 2

In [2]: square(2)
Out[2]: 4
```

请注意，`Ctrl-p`/`Ctrl-n` 或上下箭头键也可以用来搜索历史记录，但只能匹配行首的字符。也就是说，如果你输入 `def` 然后按 `Ctrl-p`，它会找到你历史记录中最近一个以字符 `def` 开头的命令（如果有的话）。

### 杂项快捷键

最后，还有一些不属于上述任何类别的杂项快捷键，但了解它们仍然很有用：

| 按键 | 操作 |
| --- | --- |
| `Ctrl-l` | 清除终端屏幕 |



| `Ctrl-c` | 中断当前 Python 命令 |
| `Ctrl-d` | 退出 IPython 会话 |

特别是 `Ctrl-c`，当你无意中启动了一个非常耗时的任务时，它会非常有用。

虽然这里讨论的一些快捷键起初可能看起来有点繁琐，但通过练习，它们很快就会变得自动化。一旦你形成了肌肉记忆，我甚至怀疑你会希望在其他环境中也能使用它们。

## IPython 魔法命令

前两节展示了 IPython 如何让你高效且交互式地使用和探索 Python。这里我们将开始讨论 IPython 在标准 Python 语法之上添加的一些增强功能。这些在 IPython 中被称为魔法命令，并以 `%` 字符为前缀。这些魔法命令旨在简洁地解决标准数据分析中的各种常见问题。魔法命令有两种类型：行魔法，以单个 `%` 前缀表示，作用于单行输入；单元格魔法，以双 `%%` 前缀表示，作用于多行输入。我们将在这里演示和讨论几个简短的例子，并在本章后面更详细地讨论几个有用的魔法命令。

### 粘贴代码块：`%paste` 和 `%cpaste`

在 IPython 解释器中工作时，一个常见的陷阱是粘贴多行代码块可能会导致意外错误，尤其是在涉及缩进和解释器标记时。一个常见的情况是，你在网站上找到一些示例代码，并想将其粘贴到你的解释器中。考虑以下简单函数：

```
>>> def donothing(x):
...     return x
```

代码的格式与在 Python 解释器中显示的一样，如果你直接将其复制并粘贴到旧版本的 IPython 中，你会得到一个错误：

```
In [2]: >>> def donothing(x):
   ...:     ...     return x
   ...:
  File "<ipython-input-20-5a66c8964687>", line 2
    ...     return x
                 ^
SyntaxError: invalid syntax
```

在直接粘贴时，解释器被额外的提示字符搞混了。但不要担心——IPython 的 `%paste` 魔法函数正是为处理这种多行、带标记的输入而设计的：

```
In [3]: %paste
>>> def donothing(x):
...     return x

== -- End pasted text --
```

`%paste` 命令既输入又执行代码，所以现在这个函数就可以使用了：

```
In [4]: donothing(10)
Out[4]: 10
```

一个具有类似意图的命令是 `%cpaste`，它打开一个交互式多行提示符，你可以在其中粘贴一个或多个代码块以批量执行：

```
In [5]: %cpaste
Pasting code; enter '--' alone on the line to stop or use Ctrl-D.
:>>> def donothing(x):
:...     return x
:--
```

这些魔法命令，就像我们将看到的其他命令一样，提供了在标准 Python 解释器中难以或不可能实现的功能。

### 运行外部代码：`%run`

当你开始开发更广泛的代码时，你可能会发现自己既在 IPython 中进行交互式探索，又在文本编辑器中存储想要重用的代码。与其在新窗口中运行这些代码，不如在你的 IPython 会话中运行它会更方便。这可以通过 `%run` 魔法来完成。

例如，假设你创建了一个 `myscript.py` 文件，内容如下：

```python
# file: myscript.py

def square(x):
    """square a number"""
    return x ** 2

for N in range(1, 4):
    print(f"{N} squared is {square(N)}")
```

你可以从你的 IPython 会话中执行它，如下所示：

```
In [6]: %run myscript.py
1 squared is 1
2 squared is 4
3 squared is 9
```

还要注意，在运行此脚本后，其中定义的任何函数都可在你的 IPython 会话中使用：

```
In [7]: square(5)
Out[7]: 25
```

有几个选项可以微调代码的运行方式；你可以通过在 IPython 解释器中输入 `%run?` 来查看文档。

### 计时代码执行：`%timeit`

另一个有用的魔法函数的例子是 `%timeit`，它将自动确定其后单行 Python 语句的执行时间。例如，我们可能想检查列表推导式的性能：

```
In [8]: %timeit L = [n ** 2 for n in range(1000)]
430 µs ± 3.21 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

`%timeit` 的好处在于，对于短命令，它会自动执行多次运行以获得更稳健的结果。对于多行语句，添加第二个 `%` 符号会将其转换为单元格魔法，可以处理多行输入。例如，以下是使用 `for` 循环的等效构造：

```
In [9]: %%timeit
   ...: L = []
   ...: for n in range(1000):
   ...:     L.append(n ** 2)
   ...:
484 µs ± 5.67 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

我们可以立即看到，在这种情况下，列表推导式比等效的 `for` 循环构造快约 10%。我们将在 "Profiling and Timing Code" 中探讨 `%timeit` 以及其他计时和分析代码的方法。

### 获取魔法函数的帮助：`?`、`%magic` 和 `%lsmagic`

与普通 Python 函数一样，IPython 魔法函数也有文档字符串，这些有用的文档可以通过标准方式访问。因此，例如，要阅读 `%timeit` 魔法的文档，只需输入以下内容：

```
In [10]: %timeit?
```

其他函数的文档可以类似地访问。要获取可用魔法函数的一般描述，包括一些示例，你可以输入以下内容：

```
In [11]: %magic
```

要快速简单地列出所有可用的魔法函数，请输入以下内容：

```
In [12]: %lsmagic
```

最后，我要提到，如果你愿意，定义自己的魔法函数是相当简单的。我们不会在这里讨论，但如果你感兴趣，请参阅 "More IPython Resources" 中列出的参考资料。

## 输入和输出历史

之前我们看到，IPython shell 允许你使用向上和向下箭头键，或者等效的 `Ctrl-p`/`Ctrl-n` 快捷键来访问先前的命令。此外，在 shell 和 notebook 中，IPython 都提供了几种获取先前命令输出以及命令本身字符串版本的方法。我们将在这里探讨这些。

### IPython 的 `In` 和 `Out` 对象

到现在，我想你已经熟悉了 IPython 使用的 `In [1]:`/`Out[1]:` 风格的提示符。但事实证明，这些不仅仅是漂亮的装饰：它们提供了如何在当前会话中访问先前输入和输出的线索。想象一下，你启动了一个如下所示的会话：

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

`In` 对象是一个列表，它按顺序跟踪命令（列表中的第一个项目是一个占位符，以便 `In[1]` 可以引用第一个命令）：

```
In [6]: print(In[1])
import math
```

`Out` 对象不是列表，而是一个将输入编号映射到其输出（如果有）的字典：

```
In [7]: print(Out[2])
.9092974268256817
```




注意，并非所有操作都有输出：例如，`import`语句和`print`语句不会影响输出。后者可能令人惊讶，但如果你考虑到`print`是一个返回`None`的函数，这就说得通了；为简洁起见，任何返回`None`的命令都不会被添加到`Out`中。

这在你想要与过去的结果交互时会很有用。例如，让我们使用之前计算的结果来检查`sin(2) ** 2`和`cos(2) ** 2`的和：

```
In [8]: Out[2] ** 2 + Out[3] ** 2
Out[8]: 1.0
```

结果是`1.0`，正如我们从著名的三角恒等式中所预期的那样。在这种情况下，使用这些先前的结果可能不是必需的，但如果你执行了一个非常昂贵的计算并希望重用结果，它会变得非常方便！

### 下划线快捷方式和先前输出

标准的 Python shell 只包含一个访问先前输出的简单快捷方式；变量`_`（即单个下划线）会用前一个输出更新；这在 IPython 中也有效：

```
In [9]: print(_)
.0
```

但 IPython 更进一步——你可以使用双下划线访问倒数第二个输出，使用三下划线访问倒数第三个输出（跳过任何没有输出的命令）：

```
In [10]: print(__)
-0.4161468365471424

In [11]: print(___)
.9092974268256817
```

IPython 到此为止：超过三个下划线开始变得有点难以计数，此时按行号引用输出更容易。

然而，还有一个快捷方式我们应该提到——`Out[X]`的简写是`_X`（即单个下划线后跟行号）：

```
In [12]: Out[2]
Out[12]: 0.9092974268256817

In [13]: _2
Out[13]: 0.9092974268256817
```

### 抑制输出

有时你可能希望抑制一条语句的输出（这在我们将要探索的绘图命令中可能最常见）。或者你正在执行的命令产生了一个你不想存储在输出历史记录中的结果，也许是为了在其他引用被移除时它可以被释放。抑制命令输出的最简单方法是在行尾添加一个分号：

```
In [14]: math.sin(2) + math.cos(2);
```

结果被静默计算，输出既不显示在屏幕上，也不存储在`Out`字典中：

```
In [15]: 14 in Out
Out[15]: False
```

### 相关魔术命令

要一次访问一批先前的输入，`%history`魔术命令非常有用。以下是如何打印前四个输入：

```
In [16]: %history -n 1-3
   1: import math
   2: math.sin(2)
   3: math.cos(2)
```

像往常一样，你可以输入`%history?`以获取更多信息和可用选项的描述。其他类似的魔术命令包括`%rerun`（它将重新执行命令历史记录的某一部分）和`%save`（它将命令历史记录的某组保存到文件）。有关更多信息，我建议使用在["IPython 中的帮助和文档"](https://example.com/ch01.xhtml_section-0101-help-and-documentation)中讨论的`?`帮助功能来探索这些命令。

## IPython 和 Shell 命令

在与标准 Python 解释器进行交互式工作时，一个令人沮丧的地方是需要在多个窗口之间切换以访问 Python 工具和系统命令行工具。IPython 弥合了这一差距，并为你提供了一种直接从 IPython 终端执行 shell 命令的语法。魔法发生在感叹号处：出现在行中`!`之后的任何内容都将由系统命令行执行，而不是由 Python 内核执行。

以下假设你使用的是类 Unix 系统，例如 Linux 或 Mac OSX。接下来的一些示例在 Windows 上会失败，Windows 默认使用不同类型的 shell，但如果你使用*Windows Subsystem for Linux*，这里的示例应该能正确运行。如果你不熟悉 shell 命令，我建议你查看由优秀的 Software Carpentry Foundation 编写的[Shell 教程](http://swcarpentry.github.io/shell-novice/)。

### Shell 简介

使用 shell/终端/命令行的完整介绍远远超出了本章的范围，但为了不熟悉的人，我们将在这里提供一个快速介绍。shell 是一种与计算机进行文本交互的方式。自 20 世纪 80 年代中期以来，当微软和苹果推出其现在无处不在的图形操作系统的第一个版本时，大多数计算机用户通过熟悉的菜单点击和拖放操作与其操作系统进行交互。但操作系统在这些图形用户界面之前就已存在，主要通过文本输入序列进行控制：在提示符处，用户会输入一个命令，计算机会按照用户的指示执行。那些早期的提示系统是大多数数据科学家今天仍在使用的 shell 和终端的前身。

不熟悉 shell 的人可能会问，既然许多结果可以通过简单地点击图标和菜单来完成，为什么还要费心使用它。shell 用户可能会用另一个问题来回答：当你可以通过打字更轻松地完成事情时，为什么要寻找图标和点击菜单呢？虽然这听起来像是一个典型的技术偏好僵局，但当超越基本任务时，很快就会清楚 shell 提供了对高级任务的更多控制，尽管学习曲线可能令人生畏。

例如，这是一个 Linux/OSX shell 会话的示例，用户在其中探索、创建和修改系统上的目录和文件（`osx:~ $`是提示符，`$`符号之后的所有内容都是输入的命令；以`#`开头的文本仅作为描述，而不是你实际会输入的内容）：

```
osx:~ $ echo "hello world"             # echo 类似于 Python 的 print 函数
hello world

osx:~ $ pwd                            # pwd = 打印工作目录
/home/jake                             # 这是我们所在的"路径"

osx:~ $ ls                             # ls = 列出工作目录内容
notebooks  projects

osx:~ $ cd projects/                   # cd = 更改目录

osx:projects $ pwd
/home/jake/projects

osx:projects $ ls
datasci_book   mpld3   myproject.txt

osx:projects $ mkdir myproject          # mkdir = 创建新目录

osx:projects $ cd myproject/

osx:myproject $ mv ../myproject.txt ./  # mv = 移动文件。这里我们将文件
                                        # myproject.txt 从上一级目录(../)
                                        # 移动到当前目录(./)
osx:myproject $ ls
myproject.txt
```

请注意，所有这些只是通过输入命令而不是点击图标和菜单来执行熟悉操作（导航目录结构、创建目录、移动文件等）的一种紧凑方式。只需几个命令（`pwd`、`ls`、`cd`、`mkdir`和`cp`），你就可以完成许多最常见的文件操作。当你超越这些基础知识时，shell 方法才会变得真正强大。

### IPython 中的 Shell 命令

任何标准的 shell 命令都可以通过在前面加上`!`字符直接在 IPython 中使用。例如，`ls`、`pwd`和`echo`命令可以如下运行：

```
In [1]: !ls
myproject.txt

In [2]: !pwd
/home/jake/projects/myproject

In [3]: !echo "printing from the shell"
printing from the shell
```

### 将值传递给 Shell 和从 Shell 获取

Shell 命令不仅可以从 IPython 调用，还可以与 IPython 命名空间交互。例如，你可以使用赋值运算符将任何 shell 命令的输出保存到 Python 列表中：

```
In [4]: contents = !ls

In [5]: print(contents)
['myproject.txt']

In [6]: directory = !pwd

In [7]: print(directory)
['/Users/jakevdp/notebooks/tmp/myproject']
```




这些结果不是以列表形式返回，而是以 IPython 中定义的一种特殊 shell 返回类型呈现：

```
In [8]: type(directory)
IPython.utils.text.SList
```

它看起来和行为上都很像 Python 列表，但具有额外的功能，例如`grep`和`fields`方法，以及`s`、`n`和`p`属性，允许你以便捷的方式搜索、过滤和显示结果。要了解更多相关信息，你可以使用 IPython 的内置帮助功能。

反向通信——将 Python 变量传递给 shell——可以使用`{varname}`语法实现：

```
In [9]: message = "hello from Python"

In [10]: !echo {message}
hello from Python
```

花括号内包含变量名，该变量名在 shell 命令中会被替换为变量的内容。

## 与 Shell 相关的魔法命令

如果你尝试使用 IPython 的 shell 命令一段时间，你可能会注意到无法使用`!cd`来导航文件系统：

```
In [11]: !pwd
/home/jake/projects/myproject

In [12]: !cd ..

In [13]: !pwd
/home/jake/projects/myproject
```

原因是 notebook 中的 shell 命令是在一个临时子 shell 中执行的，该子 shell 不会在命令之间保持状态。如果你想以更持久的方式更改工作目录，可以使用`%cd`魔法命令：

```
In [14]: %cd ..
/home/jake/projects
```

事实上，默认情况下，你甚至可以不使用`%`符号：

```
In [15]: cd myproject
/home/jake/projects/myproject
```

这被称为`automagic`函数，无需显式`%`即可执行此类命令的能力可以通过`%automagic`魔法函数进行切换。

除了`%cd`，其他可用的类似 shell 的魔法函数包括`%cat`、`%cp`、`%env`、`%ls`、`%man`、`%mkdir`、`%more`、`%mv`、`%pwd`、`%rm`和`%rmdir`，如果`automagic`开启，其中任何一个都可以不使用`%`符号。这使得你几乎可以将 IPython 提示符视为普通 shell：

```
In [16]: mkdir tmp

In [17]: ls
myproject.txt  tmp/

In [18]: cp myproject.txt tmp/

In [19]: ls tmp
myproject.txt

In [20]: rm -r tmp
```

从与 Python 会话相同的终端窗口访问 shell，让你在工作流中更自然地结合 Python 和 shell，减少上下文切换。

## 错误与调试

代码开发和数据分析总是需要一些试错，IPython 包含简化此过程的工具。本节将简要介绍一些控制 Python 异常报告的选项，然后探讨调试代码错误的工具。

### 控制异常：`%xmode`

大多数时候，当 Python 脚本失败时，它会引发一个异常。当解释器遇到这些异常之一时，可以在*回溯*中找到有关错误原因的信息，可以从 Python 内部访问。使用`%xmode`魔法函数，IPython 允许你控制异常引发时打印的信息量。考虑以下代码：

```
def func1(a, b):
    return a / b

def func2(x):
    a = x
    b = x - 1
    return func1(a, b)
```

```
func2(1)
```

```
 ZeroDivisionError: division by zero
```

调用`func2`会导致错误，阅读打印的回溯信息可以让我们确切地看到发生了什么。在默认模式下，此回溯包含几行，显示导致错误的每个步骤的上下文。使用`%xmode`魔法函数（*Exception mode*的缩写），我们可以更改打印的信息。

`%xmode`接受一个参数，即模式，有三种可能性：`Plain`、`Context`和`Verbose`。默认是`Context`，输出如上所示。`Plain`更紧凑，提供更少的信息：

```
%xmode Plain
```

```
Exception reporting mode: Plain
```

```
func2(1)
```

```
 ZeroDivisionError: division by zero
```

`Verbose`模式添加了一些额外信息，包括任何被调用函数的参数：

```
%xmode Verbose
```

```
Exception reporting mode: Verbose
```

```
func2(1)
```

```
 ZeroDivisionError: division by zero
```

这些额外信息可以帮助缩小异常引发的原因。那么为什么不一直使用`Verbose`模式呢？随着代码变得复杂，这种回溯可能变得非常长。根据上下文，有时`Plain`或`Context`模式的简洁性更容易处理。

### 调试：当阅读回溯信息不够时

Python 的标准交互式调试工具是`pdb`，Python 调试器。此调试器允许用户逐行单步执行代码，以查看可能导致更困难错误的原因。IPython 增强版本是`ipdb`，IPython 调试器。

有多种方式启动和使用这两个调试器；我们不会在这里全面介绍。请参阅这两个工具的在线文档以了解更多信息。

在 IPython 中，也许最方便的调试接口是`%debug`魔法命令。如果你在遇到异常后调用它，它将自动在异常点打开一个交互式调试提示符。`ipdb`提示符允许你探索当前堆栈状态、探索可用变量，甚至运行 Python 命令！

让我们查看最近的异常，然后执行一些基本任务——打印`a`和`b`的值，并输入`quit`退出调试会话：

```
%debug
```

```
> <ipython-input-1-d849e34d61fb>(2)func1()
      1 def func1(a, b):
```

> 2 return a / b 3

ipdb> print(a) 1 ipdb> print(b) 0 ipdb> quit

```
交互式调试器允许更多操作——我们甚至可以在堆栈中上下移动并探索那里的变量值：

[source, python]
```

%debug

> <ipython-input-1-d849e34d61fb>(2)func1() 1 def func1(a, b):

```
> 2     return a / b
      3

ipdb> up
> <ipython-input-1-d849e34d61fb>(7)func2()
      5     a = x
      6     b = x - 1
```

> 7 return func1(a, b)

ipdb> print(x) 1 ipdb> up > <ipython-input-6-b2e110f6fc8f>(1)<module>()

```
> 1 func2(1)

ipdb> down
> <ipython-input-1-d849e34d61fb>(7)func2()
      5     a = x
      6     b = x - 1
```

> 7 return func1(a, b)

ipdb> quit

```
这使你能够快速找出不仅是什么导致了错误，还有哪些函数调用导致了错误。

如果你希望调试器在每次引发异常时自动启动，可以使用`%pdb`魔法函数开启此自动行为：

[source, python]
```

%xmode Plain %pdb on func2(1)

Exception reporting mode: Plain Automatic pdb calling has been turned ON ZeroDivisionError: division by zero > <ipython-input-1-d849e34d61fb>(2)func1() 1 def func1(a, b):

```
> 2     return a / b
      3

ipdb> print(b)
0
ipdb> quit
```

最后，如果你有一个脚本想从头开始以交互模式运行，可以使用命令`%run -d`运行它，并使用`next`命令交互式地单步执行代码行。

#### 调试命令的部分列表

交互式调试的可用命令比我们在此列出的要多得多；下表包含一些更常见和有用的命令的描述：

| 命令 | 描述 |
| --- | --- |
| `l(ist)` | 显示文件中的当前位置 |
| `h(elp)` | 显示命令列表，或查找特定命令的帮助 |
| `q(uit)` | 退出调试器和程序 |
| `c(ontinue)` | 退出调试器，继续程序执行 |
| `n(ext)` | 转到程序的下一步 |
| `<enter>` | 重复上一个命令 |
| `p(rint)` | 打印变量 |
| `s(tep)` | 单步进入子程序 |
| `r(eturn)` | 从子程序返回 |

更多信息，请在调试器中使用`help`命令，或查看`ipdb`的[在线文档](https://github.com/gotcha/ipdb)。

## 性能分析与计时代码



在开发代码和创建数据处理管道的过程中，各种实现方式之间往往存在权衡。在算法开发的早期阶段，过分关注这些事情可能适得其反。正如唐纳德·克努特的名言：“我们应该忘记小的效率提升，大约 97%的时间都是如此：过早优化是万恶之源。”

但一旦你的代码能够运行，深入探究其效率就变得有用了。有时检查给定命令或一组命令的执行时间很有用；其他时候，检查一个多行过程并确定某个复杂操作序列中的瓶颈所在也很有用。IPython 提供了广泛的计时和性能分析功能。这里我们将讨论以下 IPython 魔术命令：

*   `%time`：计时单条语句的执行

*   `%timeit`：通过重复执行单条语句来获得更准确的计时

*   `%prun`：使用性能分析器运行代码

*   `%lprun`：使用逐行性能分析器运行代码

*   `%memit`：测量单条语句的内存使用

*   `%mprun`：使用逐行内存分析器运行代码

最后四个命令并未与 IPython 捆绑——你需要获取 `line_profiler` 和 `memory_profiler` 扩展，我们将在后续章节中讨论。

### 计时代码片段：`%timeit` 和 `%time`

我们在 "IPython 魔术命令" 中介绍魔术函数时见过 `%timeit` 行魔术和 `%%timeit` 单元格魔术；它可以用来计时代码片段的重复执行：

```
%timeit sum(range(100))
```

```
1.53 µs ± 47.8 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
```

请注意，由于此操作非常快，`%timeit` 会自动执行大量重复。对于较慢的命令，`%timeit` 会自动调整并执行较少的重复：

```
%%timeit
total = 0
for i in range(1000):
    for j in range(1000):
        total += i * (-1) ** j
```

```
536 ms ± 15.9 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

有时重复操作并非最佳选择。例如，如果我们有一个想要排序的列表，重复操作可能会误导我们。对已排序的列表进行排序比对未排序的列表快得多，因此重复会使结果产生偏差：

```
import random
L = [random.random() for i in range(100000)]
%timeit L.sort()
```

```
1.71 ms ± 334 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

为此，`%time` 魔术函数可能是更好的选择。对于运行时间较长的命令，当短暂的、与系统相关的延迟不太可能影响结果时，它也是一个不错的选择。让我们对未排序和已排序列表的排序进行计时：

```
import random
L = [random.random() for i in range(100000)]
print("sorting an unsorted list:")
%time L.sort()
```

```
sorting an unsorted list:
CPU times: user 31.3 ms, sys: 686 µs, total: 32 ms
Wall time: 33.3 ms
```

```
print("sorting an already sorted list:")
%time L.sort()
```

```
sorting an already sorted list:
CPU times: user 5.19 ms, sys: 268 µs, total: 5.46 ms
Wall time: 14.1 ms
```

注意已排序列表的排序速度快了多少，但也要注意 `%time` 比 `%timeit` 耗时长了多少，即使是对于已排序的列表也是如此！这是因为 `%timeit` 在底层做了一些巧妙的事情来防止系统调用干扰计时。例如，它防止清理未使用的 Python 对象（称为*垃圾回收*），否则这可能会影响计时。因此，`%timeit` 的结果通常明显快于 `%time` 的结果。

对于 `%time`，与 `%timeit` 一样，使用双百分号单元格魔术语法可以计时多行脚本：

```
%%time
total = 0
for i in range(1000):
    for j in range(1000):
        total += i * (-1) ** j
```

```
CPU times: user 655 ms, sys: 5.68 ms, total: 661 ms
Wall time: 710 ms
```

有关 `%time` 和 `%timeit` 以及其可用选项的更多信息，请使用 IPython 帮助功能（即在 IPython 提示符下输入 `%time?`）。

### 分析完整脚本：`%prun`

一个程序由许多单条语句组成，有时在上下文中计时这些语句比单独计时更重要。Python 包含一个内置的代码分析器（你可以在 Python 文档中阅读相关内容），但 IPython 提供了一种更方便的方式来使用此分析器，即魔术函数 `%prun`。

举个例子，我们将定义一个进行一些计算的简单函数：

```
def sum_of_lists(N):
    total = 0
    for i in range(5):
        L = [j ^ (j >> i) for j in range(N)]
        total += sum(L)
    return total
```

现在我们可以用函数调用调用 `%prun` 来查看分析结果：

```
%prun sum_of_lists(1000000)
```

```
 14 function calls in 0.932 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        5    0.808    0.162    0.808    0.162 <ipython-
 > input-7-f105717832a2>:4(<listcomp>)
        5    0.066    0.013    0.066    0.013 {built-in method builtins.sum}
        1    0.044    0.044    0.918    0.918 <ipython-
 > input-7-f105717832a2>:1(sum_of_lists)
        1    0.014    0.014    0.932    0.932 <string>:1(<module>)
        1    0.000    0.000    0.932    0.932 {built-in method builtins.exec}
        1    0.000    0.000    0.000    0.000 {method 'disable' of
 > '_lsprof.Profiler' objects}
```

结果是一个表格，按每个函数调用的总时间顺序指示执行时间花在哪里。在这种情况下，大部分执行时间花在 `sum_of_lists` 内部的列表推导式中。由此，我们可以开始思考可以对算法进行哪些更改以提高性能。

有关 `%prun` 以及其可用选项的更多信息，请使用 IPython 帮助功能（即在 IPython 提示符下输入 `%prun?`）。

### 使用 `%lprun` 进行逐行分析

`%prun` 的逐函数分析很有用，但有时拥有逐行分析报告会更方便。这并非 Python 或 IPython 内置，但有一个可安装的 `line_profiler` 包可以实现此功能。首先使用 Python 的打包工具 `pip` 安装 `line_profiler` 包：

```
$ pip install line_profiler
```

接下来，你可以使用 IPython 加载 `line_profiler` IPython 扩展，该扩展作为此包的一部分提供：

```
%load_ext line_profiler
```

现在 `%lprun` 命令将对任何函数进行逐行分析——在这种情况下，我们需要明确告诉它我们感兴趣的函数：

```
%lprun -f sum_of_lists sum_of_lists(5000)
```

```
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
 > in range(N)]
     5         5        541.0    108.2      3.7          total += sum(L)
     6         1          1.0      1.0      0.0      return total
```

顶部的信息为我们提供了阅读结果的关键：时间以微秒为单位报告，我们可以看到程序将大部分时间花在哪里。此时，我们或许可以利用这些信息修改脚本的某些方面，使其在我们的预期用例中表现更好。



关于`%lprun`及其可用选项的更多信息，请使用 IPython 的帮助功能（即在 IPython 提示符下输入`%lprun?`）。

### 分析内存使用：`%memit` 和 `%mprun`

分析的另一个方面是操作使用的内存量。这可以通过另一个 IPython 扩展`memory_profiler`来评估。与`line_profiler`一样，我们首先通过`pip`安装该扩展：

```
$ pip install memory_profiler
```

然后我们可以使用 IPython 加载该扩展：

```
%load_ext memory_profiler
```

内存分析器扩展包含两个有用的魔法函数：`%memit`魔法（提供与`%timeit`等效的内存测量功能）和`%mprun`函数（提供与`%lprun`等效的内存测量功能）。`%memit`函数的使用相当简单：

```
%memit sum_of_lists(1000000)
```

```
peak memory: 141.70 MiB, increment: 75.65 MiB
```

我们看到这个函数使用了大约 140 MB 的内存。

要逐行描述内存使用情况，我们可以使用`%mprun`魔法。不幸的是，这个魔法只适用于在单独模块中定义的函数，而不是笔记本本身，因此我们将首先使用`%%file`魔法创建一个名为`mprun_demo.py`的简单模块，其中包含我们的`sum_of_lists`函数，并添加一项使内存分析结果更清晰的改进：

```
%%file mprun_demo.py
def sum_of_lists(N):
    total = 0
    for i in range(5):
        L = [j ^ (j >> i) for j in range(N)]
        total += sum(L)
        del L # remove reference to L
    return total
```

```
Overwriting mprun_demo.py
```

我们现在可以导入这个函数的新版本并运行内存行分析器：

```
from mprun_demo import sum_of_lists
%mprun -f sum_of_lists sum_of_lists(1000000)
```

```
Filename: /Users/jakevdp/github/jakevdp/PythonDataScienceHandbook/notebooks_v2/m
 > prun_demo.py

Line #    Mem usage    Increment  Occurences   Line Contents
============================================================
     1     66.7 MiB     66.7 MiB           1   def sum_of_lists(N):
     2     66.7 MiB      0.0 MiB           1       total = 0
     3     75.1 MiB      8.4 MiB           6       for i in range(5):
     4    105.9 MiB     30.8 MiB     5000015           L = [j ^ (j >> i) for j
 > in range(N)]
     5    109.8 MiB      3.8 MiB           5           total += sum(L)
     6     75.1 MiB    -34.6 MiB           5           del L # remove reference
 > to L
     7     66.9 MiB     -8.2 MiB           1       return total
```

这里的`Increment`列告诉我们每一行对总内存预算的影响：请注意，当我们创建和删除列表`L`时，我们增加了大约 30 MB 的内存使用量。这是在 Python 解释器本身背景内存使用量之上的。

关于`%memit`和`%mprun`及其可用选项的更多信息，请使用 IPython 的帮助功能（即在 IPython 提示符下输入`%memit?`）。

## 更多 IPython 资源

在本章中，我们只是触及了使用 IPython 来支持数据科学任务的皮毛。在印刷品和网络上都有更多信息可用，这里我们将列出一些您可能觉得有用的其他资源。

### 网络资源

*   [IPython 网站](http://ipython.org)：IPython 网站链接到文档、示例、教程和其他各种资源。

*   [nbviewer 网站](http://nbviewer.jupyter.org/)：此站点显示互联网上任何可用 IPython 笔记本的静态渲染。首页展示了一些示例笔记本，您可以浏览以了解其他人如何使用 IPython！

*   [精选的 Jupyter 笔记本集合](https://github.com/jupyter/jupyter/wiki)：这个由 nbviewer 支持的不断增长的笔记本列表，展示了使用 IPython 可以进行的数值分析的深度和广度。它包括从简短的示例和教程到以笔记本格式编写的完整课程和书籍！

*   视频教程：在互联网上搜索，您会找到许多关于 IPython 的视频录制教程。我特别推荐寻找 Fernando Perez 和 Brian Granger 在 PyCon、SciPy 和 PyData 会议上的教程，他们是 IPython 和 Jupyter 的主要创建者和维护者。

### 书籍

*   [*Python for Data Analysis*](http://shop.oreilly.com/product/0636920023784.do)：Wes McKinney 的书包含一章，涵盖了作为数据科学家使用 IPython 的内容。尽管许多材料与我们这里讨论的内容重叠，但另一个视角总是有帮助的。

*   [*Learning IPython for Interactive Computing and Data Visualization*](https://www.packtpub.com/big-data-and-business-intelligence/learning-ipython-interactive-computing-and-data-visualization)：Cyrille Rossant 的这本简短的书很好地介绍了使用 IPython 进行数据分析。

*   [*IPython Interactive Computing and Visualization Cookbook*](https://www.packtpub.com/big-data-and-business-intelligence/ipython-interactive-computing-and-visualization-cookbook)：同样由 Cyrille Rossant 所著，这本书更长、更深入地探讨了使用 IPython 进行数据科学。尽管它的名字如此，但它不仅仅关于 IPython——它还深入探讨了广泛的数据科学主题。

最后，提醒一下，您可以自己找到帮助：IPython 基于`?`的帮助功能（在“IPython 中的帮助和文档”中讨论）如果您善用并经常使用它，会非常有用。当您浏览这里和其他地方的示例时，这可以帮助您熟悉 IPython 提供的所有工具。

# 第 2 章 NumPy 简介

本章与第 3 章一起，概述了在 Python 中有效加载、存储和操作内存中数据的技术。主题非常广泛：数据集可以来自广泛的来源和广泛的格式，包括文档集合、图像集合、声音片段集合、数值测量集合，或几乎任何其他东西。尽管存在这种明显的异质性，但将所有数据从根本上视为数字数组将对我们有所帮助。

例如，图像——特别是数字图像——可以被视为简单的二维数字数组，代表整个区域的像素亮度。声音片段可以被视为强度与时间的一维数组。文本可以通过各种方式转换为数值表示，可能是代表某些单词或单词对频率的二进制数字。无论数据是什么，使其可分析的第一步都是将其转换为数字数组。（我们将在稍后链接中讨论此过程的一些具体示例）

因此，数值数组的高效存储和操作对于数据科学过程绝对至关重要。我们现在将看看 Python 用于处理此类数值数组的专用工具：NumPy 包和 Pandas 包（在第 3 章中讨论）。

本章将详细介绍 NumPy。NumPy（*Numerical Python*的缩写）提供了存储和操作密集数据缓冲区的有效接口。在某些方面，NumPy 数组类似于 Python 内置的`list`类型，但 NumPy 数组随着数组尺寸的增大提供了更高效的存储和数据操作。NumPy 数组构成了 Python 中几乎所有数据科学工具生态系统的核心，因此花时间学习如何有效使用 NumPy，无论您对数据科学的哪个方面感兴趣，都将是有价值的。




如果你遵循了前言中概述的建议并安装了 Anaconda 套件，那么你已经安装并准备好使用 NumPy 了。如果你更倾向于自己动手，可以访问[`www.numpy.org/`](http://www.numpy.org/)并按照那里的安装说明进行操作。安装完成后，你可以导入 NumPy 并检查其版本：

```
import numpy
numpy.__version__
```

```
'1.21.2'
```

对于本书中讨论的 NumPy 部分，我建议使用 1.8 或更高版本的 NumPy。按照惯例，你会发现 SciPy/PyData 社区中的大多数人会使用`np`作为别名来导入 NumPy：

```
import numpy as np
```

在本章以及本书的其余部分，你会发现我们将始终使用这种方式来导入和使用 NumPy。

## 关于内置文档的提醒

在阅读本章时，请不要忘记 IPython 提供了快速探索包内容（使用 Tab 补全功能）以及查看各种函数文档（使用`?`字符——请回顾“IPython 中的帮助与文档”）的能力。

例如，要显示 numpy 命名空间的所有内容，你可以输入：

```
In [3]: np.<TAB>
```

要显示 NumPy 的内置文档，你可以使用：

```
In [4]: np?
```

更详细的文档、教程和其他资源可以在[`www.numpy.org`](http://www.numpy.org)找到。

## 理解 Python 中的数据类型

有效的数据驱动科学和计算需要理解数据是如何存储和操作的。本节概述并对比了 Python 语言本身如何处理数据数组，以及 NumPy 如何对此进行改进。理解这种差异是理解本书后续大部分内容的基础。

Python 用户常常因其易用性而被吸引，其中一个方面就是动态类型。像 C 或 Java 这样的静态类型语言要求每个变量都必须显式声明，而像 Python 这样的动态类型语言则跳过了这一规范。例如，在 C 中你可能会这样指定一个特定操作：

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

注意一个主要区别：在 C 中，每个变量的数据类型是显式声明的，而在 Python 中，类型是动态推断的。这意味着，例如，我们可以将任何类型的数据赋值给任何变量：

```
# Python code
x = 4
x = "four"
```

这里我们将`x`的内容从整数切换到了字符串。在 C 中做同样的事情会导致（取决于编译器设置）编译错误或其他意外后果：

```
/* C code */
int x = 4;
x = "four";  // FAILS
```

这种灵活性是使 Python 和其他动态类型语言方便易用的一个方面。理解*如何*实现这一点是学习如何高效有效地使用 Python 分析数据的重要部分。但这种类型灵活性也指向一个事实：Python 变量不仅仅是它们的值；它们还包含关于值类型的额外信息。我们将在接下来的章节中更深入地探讨这一点。

### Python 整数不仅仅是整数

标准的 Python 实现是用 C 编写的。这意味着每个 Python 对象都只是一个巧妙伪装的 C 结构体，它不仅包含其值，还包含其他信息。例如，当我们在 Python 中定义一个整数，比如`x = 10000`，`x`不仅仅是一个“原始”整数。它实际上是一个指向复合 C 结构体的指针，该结构体包含多个值。查看 Python 3.10 的源代码，我们发现整数（long）类型的定义实际上看起来像这样（在展开 C 宏之后）：

```
struct _longobject {
    long ob_refcnt;
    PyTypeObject *ob_type;
    size_t ob_size;
    long ob_digit[1];
};
```

Python 3.10 中的单个整数实际上包含四个部分：

*   `ob_refcnt`，一个引用计数，帮助 Python 在后台处理内存分配和释放。

*   `ob_type`，编码了变量的类型。

*   `ob_size`，指定了后续数据成员的大小。

*   `ob_digit`，包含我们期望 Python 变量表示的实际整数值。

这意味着，与 C 等编译语言中的整数相比，在 Python 中存储整数存在一些开销，如图 2-1 所示。

![cint vs pyint](img/cint_vs_pyint.png)

###### 图 2-1. C 整数与 Python 整数的区别

这里的`PyObject_HEAD`是结构体中包含引用计数、类型代码和前面提到的其他部分的部分。

注意这里的区别：C 整数本质上是内存中一个位置的标签，其字节编码了一个整数值。Python 整数是一个指向内存位置的指针，该位置包含所有 Python 对象信息，包括包含整数值的字节。Python 整数结构中的这种额外信息使得 Python 能够如此自由和动态地编码。然而，所有这些额外的 Python 类型信息都是有代价的，在组合了许多此类对象的结构中，这一点变得尤为明显。

### Python 列表不仅仅是列表

现在让我们考虑一下，当我们使用一个包含许多 Python 对象的 Python 数据结构时会发生什么。Python 中标准的可变多元素容器是列表。我们可以这样创建一个整数列表：

```
L = list(range(10))
L
```

```
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

```
type(L[0])
```

```
int
```

或者，类似地，一个字符串列表：

```
L2 = [str(c) for c in L]
L2
```

```
['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
```

```
type(L2[0])
```

```
str
```

由于 Python 的动态类型，我们甚至可以创建异构列表：

```
L3 = [True, "2", 3.0, 4]
[type(item) for item in L3]
```

```
[bool, str, float, int]
```

但这种灵活性是有代价的：为了允许这些灵活的类型，列表中的每个元素都必须包含自己的类型信息、引用计数和其他信息——也就是说，每个元素都是一个完整的 Python 对象。在所有变量都是相同类型的特殊情况下，这些信息中的大部分是冗余的：将数据存储在固定类型的数组中会高效得多。动态类型列表和固定类型（NumPy 风格）数组之间的区别如图 2-2 所示。

![array vs list](img/array_vs_list.png)

###### 图 2-2. C 数组与 Python 列表的区别

在实现层面，数组本质上包含一个指向单个连续数据块的指针。而 Python 列表包含一个指向指针块的指针，每个指针又指向一个完整的 Python 对象，就像我们之前看到的 Python 整数一样。同样，列表的优势在于灵活性：因为每个列表元素都是一个包含数据和类型信息的完整结构，所以列表可以填充任何所需类型的数据。固定类型的 NumPy 风格数组缺乏这种灵活性，但在存储和操作数据方面要高效得多。

### Python 中的固定类型数组

Python 提供了几种不同的选项来将数据存储在高效的固定类型数据缓冲区中。内置的`array`模块（自 Python 3.3 起可用）可用于创建统一类型的密集数组：

```
import array
L = list(range(10))
A = array.array('i', L)
A
```

```
array('i', [0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

这里的`'i'`是一个类型代码，表示内容是整数。




然而，更有用的是 NumPy 包的`ndarray`对象。虽然 Python 的`array`对象提供了基于数组数据的高效存储，但 NumPy 在此基础上增加了对数据的高效*操作*。我们将在后续章节中探讨这些操作；这里我们将演示创建 NumPy 数组的几种方法。

我们将从标准的 NumPy 导入开始，使用别名`np`：

```python
import numpy as np
```

### 从 Python 列表创建数组

首先，我们可以使用`np.array`从 Python 列表创建数组：

```python
# 整数数组：
np.array([1, 4, 2, 5, 3])
```

```
array([1, 4, 2, 5, 3])
```

请记住，与 Python 列表不同，NumPy 要求数组中的所有元素必须是相同类型。如果类型不匹配，NumPy 会尽可能进行向上转换（在这里，整数被向上转换为浮点数）：

```python
np.array([3.14, 4, 2, 3])
```

```
array([3.14, 4\.  , 2\.  , 3\.  ])
```

如果我们想明确设置结果数组的数据类型，可以使用`dtype`关键字：

```python
np.array([1, 2, 3, 4], dtype=np.float32)
```

```
array([1., 2., 3., 4.], dtype=float32)
```

最后，与 Python 列表不同，NumPy 数组可以明确地是多维的；这里有一种使用列表的列表初始化多维数组的方法：

```python
# 嵌套列表会产生多维数组
np.array([range(i, i + 3) for i in [2, 4, 6]])
```

```
array([[2, 3, 4],
       [4, 5, 6],
       [6, 7, 8]])
```

内部列表被视为结果二维数组的行。

### 从头创建数组

特别是对于较大的数组，使用 NumPy 内置的例程从头创建数组更有效率。以下是几个示例：

```python
# 创建一个长度为 10 的整数数组，用零填充
np.zeros(10, dtype=int)
```

```
array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
```

```python
# 创建一个 3x5 的浮点数数组，用 1 填充
np.ones((3, 5), dtype=float)
```

```
array([[1., 1., 1., 1., 1.],
       [1., 1., 1., 1., 1.],
       [1., 1., 1., 1., 1.]])
```

```python
# 创建一个 3x5 的数组，用 3.14 填充
np.full((3, 5), 3.14)
```

```
array([[3.14, 3.14, 3.14, 3.14, 3.14],
       [3.14, 3.14, 3.14, 3.14, 3.14],
       [3.14, 3.14, 3.14, 3.14, 3.14]])
```

```python
# 创建一个线性序列数组
# 从 0 开始，到 20 结束，步长为 2
# （这类似于内置的 range()函数）
np.arange(0, 20, 2)
```

```
array([ 0,  2,  4,  6,  8, 10, 12, 14, 16, 18])
```

```python
# 创建一个包含五个均匀分布在 0 和 1 之间的值的数组
np.linspace(0, 1, 5)
```

```
array([0\.  , 0.25, 0.5 , 0.75, 1\.  ])
```

```python
# 创建一个 3x3 的数组，包含均匀分布的
# 伪随机值，范围在 0 和 1 之间
np.random.random((3, 3))
```

```
array([[0.09610171, 0.88193001, 0.70548015],
       [0.35885395, 0.91670468, 0.8721031 ],
       [0.73237865, 0.09708562, 0.52506779]])
```

```python
# 创建一个 3x3 的数组，包含正态分布的伪随机值
# 均值为 0，标准差为 1
np.random.normal(0, 1, (3, 3))
```

```
array([[-0.46652655, -0.59158776, -1.05392451],
       [-1.72634268,  0.03194069, -0.51048869],
       [ 1.41240208,  1.77734462, -0.43820037]])
```

```python
# 创建一个 3x3 的数组，包含区间[0, 10)内的伪随机整数
np.random.randint(0, 10, (3, 3))
```

```
array([[4, 3, 8],
       [6, 5, 0],
       [1, 1, 4]])
```

```python
# 创建一个 3x3 的单位矩阵
np.eye(3)
```

```
array([[1., 0., 0.],
       [0., 1., 0.],
       [0., 0., 1.]])
```

```python
# 创建一个未初始化的包含三个整数的数组
# 值将是该内存位置已存在的任何值
np.empty(3)
```

```
array([1., 1., 1.])
```

### NumPy 标准数据类型

NumPy 数组包含单一类型的值，因此详细了解这些类型及其限制非常重要。因为 NumPy 是用 C 构建的，所以这些类型对于 C、Fortran 和其他相关语言的用户来说会很熟悉。

标准的 NumPy 数据类型列在下表中。请注意，在构造数组时，可以使用字符串指定它们：

```python
np.zeros(10, dtype='int16')
```

或者使用关联的 NumPy 对象：

```python
np.zeros(10, dtype=np.int16)
```

| 数据类型 | 描述 |
| --- | --- |
| `bool_` | 布尔值（`True`或`False`），存储为一个字节 |
| `int_` | 默认整数类型（与 C `long`相同；通常是`int64`或`int32`） |
| `intc` | 与 C `int`相同（通常是`int32`或`int64`） |
| `intp` | 用于索引的整数（与 C `ssize_t`相同；通常是`int32`或`int64`） |
| `int8` | 字节（-128 到 127） |
| `int16` | 整数（-32768 到 32767） |
| `int32` | 整数（-2147483648 到 2147483647） |
| `int64` | 整数（-9223372036854775808 到 9223372036854775807） |
| `uint8` | 无符号整数（0 到 255） |
| `uint16` | 无符号整数（0 到 65535） |
| `uint32` | 无符号整数（0 到 4294967295） |
| `uint64` | 无符号整数（0 到 18446744073709551615） |
| `float_` | `float64`的简写。 |
| `float16` | 半精度浮点数：符号位，5 位指数，10 位尾数 |
| `float32` | 单精度浮点数：符号位，8 位指数，23 位尾数 |
| `float64` | 双精度浮点数：符号位，11 位指数，52 位尾数 |
| `complex_` | `complex128`的简写。 |
| `complex64` | 复数，由两个 32 位浮点数表示 |
| `complex128` | 复数，由两个 64 位浮点数表示 |

更高级的类型指定也是可能的，例如指定大端或小端数字；有关更多信息，请参阅[NumPy 文档](http://numpy.org/)。NumPy 还支持复合数据类型，这将在“结构化数据：NumPy 的结构化数组”中介绍。

## NumPy 数组基础

Python 中的数据操作几乎等同于 NumPy 数组操作：即使是像 Pandas（[链接待补充]）这样的新工具也是围绕 NumPy 数组构建的。本节将提供几个使用 NumPy 数组操作来访问数据和子数组，以及分割、重塑和连接数组的示例。虽然这里展示的操作类型可能看起来有点枯燥和学究气，但它们构成了本书中许多其他示例的基础。请务必熟悉它们！

我们将在这里介绍几类基本的数组操作：

*   *数组的属性*：确定数组的大小、形状、内存消耗和数据类型

*   *数组的索引*：获取和设置单个数组元素的值

*   *数组的切片*：获取和设置较大数组中的较小子数组

*   *数组的重塑*：更改给定数组的形状

*   *数组的连接和分割*：将多个数组组合成一个，或将一个数组分割成多个

### NumPy 数组属性

首先让我们讨论一些有用的数组属性。我们将从定义一维、二维和三维的随机数组开始。我们将使用 NumPy 的随机数生成器，我们将用一个设定的值来*播种*它，以确保每次运行此代码时都会生成相同的随机数组：

```python
import numpy as np
rng = np.random.default_rng(seed=1701)  # 播种以确保可重复性

x1 = rng.integers(10, size=6)  # 一维数组
x2 = rng.integers(10, size=(3, 4))  # 二维数组
x3 = rng.integers(10, size=(3, 4, 5))  # 三维数组
```

每个数组都有属性，包括`ndim`（维度数）、`shape`（每个维度的大小）、`size`（数组的总大小）和`dtype`（每个元素的类型）；

```python
print("x3 ndim: ", x3.ndim)
print("x3 shape:", x3.shape)
print("x3 size: ", x3.size)
print("dtype:   ", x3.dtype)
```

```
x3 ndim:  3
x3 shape: (3, 4, 5)
x3 size:  60
dtype:    int64
```

有关`dtype`的更多讨论，请参阅“理解 Python 中的数据类型”）：

### 数组索引：访问单个元素



如果你熟悉 Python 的标准列表索引，那么在 NumPy 中进行索引操作会感觉非常相似。在一维数组中，可以通过在方括号中指定所需的索引来访问第 *i* 个值（从零开始计数），就像使用 Python 列表一样：

```
x1
```

```
array([9, 4, 0, 3, 8, 6])
```

```
x1[0]
```

```
9
```

```
x1[4]
```

```
8
```

要从数组末尾开始索引，可以使用负索引：

```
x1[-1]
```

```
6
```

```
x1[-2]
```

```
8
```

在多维数组中，可以使用逗号分隔的 `(行, 列)` 元组来访问元素：

```
x2
```

```
array([[3, 1, 3, 7],
       [4, 0, 2, 3],
       [0, 0, 6, 9]])
```

```
x2[0, 0]
```

```
3
```

```
x2[2, 0]
```

```
0
```

```
x2[2, -1]
```

```
9
```

也可以使用上述任何索引表示法来修改值：

```
x2[0, 0] = 12
x2
```

```
array([[12,  1,  3,  7],
       [ 4,  0,  2,  3],
       [ 0,  0,  6,  9]])
```

请记住，与 Python 列表不同，NumPy 数组具有固定类型。这意味着，例如，如果你尝试向整数数组插入一个浮点值，该值将被静默截断。不要被这种行为弄得措手不及！

```
x1[0] = 3.14159  # this will be truncated!
x1
```

```
array([3, 4, 0, 3, 8, 6])
```

### 数组切片：访问子数组

正如我们可以使用方括号访问单个数组元素一样，我们也可以使用它们通过 *切片* 表示法（以冒号 (`:`) 字符标记）来访问子数组。NumPy 的切片语法遵循标准 Python 列表的语法；要访问数组 `x` 的一个切片，请使用：

```
x[start:stop:step]
```

如果其中任何一个未指定，它们将默认为 `start=0`、`stop=维度大小`、`step=1`。我们将看看如何在一维和多维中访问子数组。

#### 一维子数组

```
x1
```

```
array([3, 4, 0, 3, 8, 6])
```

```
x1[:3]  # first three elements
```

```
array([3, 4, 0])
```

```
x1[3:]  # elements after index 3
```

```
array([3, 8, 6])
```

```
x1[1:4]  # middle sub-array
```

```
array([4, 0, 3])
```

```
x1[::2]  # every other element
```

```
array([3, 0, 8])
```

```
x1[1::2]  # every other element, starting at index 1
```

```
array([4, 3, 6])
```

一个可能令人困惑的情况是当 `step` 值为负数时。在这种情况下，`start` 和 `stop` 的默认值会互换。这成为反转数组的一种便捷方式：

```
x1[::-1]  # all elements, reversed
```

```
array([6, 8, 3, 0, 4, 3])
```

```
x1[4::-2]  # reversed every other from index 4
```

```
array([8, 0, 3])
```

#### 多维子数组

多维切片的工作方式相同，多个切片用逗号分隔。例如：

```
x2
```

```
array([[12,  1,  3,  7],
       [ 4,  0,  2,  3],
       [ 0,  0,  6,  9]])
```

```
x2[:2, :3]  # first two rows & three columns
```

```
array([[12,  1,  3],
       [ 4,  0,  2]])
```

```
x2[:3, ::2]  # three rows, every other column
```

```
array([[12,  3],
       [ 4,  2],
       [ 0,  6]])
```

```
x2[::-1, ::-1]  # all rows & columns, reversed
```

```
array([[ 9,  6,  0,  0],
       [ 3,  2,  0,  4],
       [ 7,  3,  1, 12]])
```

##### 访问数组的行和列

一个常见的需求是访问数组的单行或单列。这可以通过组合索引和切片来完成，使用由单个冒号 (`:`) 标记的空切片：

```
x2[:, 0]  # first column of x2
```

```
array([12,  4,  0])
```

```
x2[0, :]  # first row of x2
```

```
array([12,  1,  3,  7])
```

在访问行的情况下，可以省略空切片以获得更紧凑的语法：

```
x2[0]  # equivalent to x2[0, :]
```

```
array([12,  1,  3,  7])
```

#### 子数组是无拷贝的视图

与 Python 列表切片不同，NumPy 数组切片返回的是数组数据的 *视图* 而不是 *副本*。考虑我们之前的二维数组：

```
print(x2)
```

```
[[12  1  3  7]
 [ 4  0  2  3]
 [ 0  0  6  9]]
```

让我们从中提取一个 2 × 2 的子数组：

```
x2_sub = x2[:2, :2]
print(x2_sub)
```

```
[[12  1]
 [ 4  0]]
```

现在，如果我们修改这个子数组，我们会看到原始数组也被改变了！观察：

```
x2_sub[0, 0] = 99
print(x2_sub)
```

```
[[99  1]
 [ 4  0]]
```

```
print(x2)
```

```
[[99  1  3  7]
 [ 4  0  2  3]
 [ 0  0  6  9]]
```

有些用户可能会对此感到惊讶，但这可能是有利的：例如，在处理大型数据集时，我们可以访问和处理这些数据集的部分数据，而无需复制底层的数据缓冲区。

#### 创建数组的副本

尽管数组视图具有很好的特性，但有时显式复制数组或子数组中的数据是有用的。这可以通过 `copy()` 方法轻松完成：

```
x2_sub_copy = x2[:2, :2].copy()
print(x2_sub_copy)
```

```
[[99  1]
 [ 4  0]]
```

如果我们现在修改这个子数组，原始数组不会受到影响：

```
x2_sub_copy[0, 0] = 42
print(x2_sub_copy)
```

```
[[42  1]
 [ 4  0]]
```

```
print(x2)
```

```
[[99  1  3  7]
 [ 4  0  2  3]
 [ 0  0  6  9]]
```

### 数组的重塑

另一种有用的操作类型是数组的重塑，可以通过 `reshape` 方法完成。例如，如果你想将数字 1 到 9 放入一个 3 × 3 的网格中，你可以这样做：

```
grid = np.arange(1, 10).reshape(3, 3)
print(grid)
```

```
[[1 2 3]
 [4 5 6]
 [7 8 9]]
```

请注意，为了使其工作，初始数组的大小必须与重塑后的数组大小匹配，并且在大多数情况下，`reshape` 方法将返回初始数组的无拷贝视图。

一个常见的重塑操作是将一维数组转换为二维行或列矩阵：

```
x = np.array([1, 2, 3])
x.reshape((1, 3))  # row vector via reshape
```

```
array([[1, 2, 3]])
```

```
x.reshape((3, 1))  # column vector via reshape
```

```
array([[1],
       [2],
       [3]])
```

一个方便的简写是在切片语法中使用 `np.newaxis`：

```
x[np.newaxis, :]  # row vector via newaxis
```

```
array([[1, 2, 3]])
```

```
x[:, np.newaxis]  # column vector via newaxis
```

```
array([[1],
       [2],
       [3]])
```

这是我们在本书剩余部分将经常使用的一种模式。

### 数组的连接与拆分

前面所有的操作都是针对单个数组的。NumPy 还提供了将多个数组组合成一个数组的工具，以及反过来将单个数组拆分成多个数组的工具。

#### 数组的连接

NumPy 中的连接或连接两个数组主要通过 `np.concatenate`、`np.vstack` 和 `np.hstack` 例程完成。`np.concatenate` 接受一个数组的元组或列表作为其第一个参数，正如我们在这里看到的：

```
x = np.array([1, 2, 3])
y = np.array([3, 2, 1])
np.concatenate([x, y])
```

```
array([1, 2, 3, 3, 2, 1])
```

你也可以一次连接两个以上的数组：

```
z = np.array([99, 99, 99])
print(np.concatenate([x, y, z]))
```

```
[ 1  2  3  3  2  1 99 99 99]
```

它也可以用于二维数组：

```
grid = np.array([[1, 2, 3],
                 [4, 5, 6]])
```

```
# concatenate along the first axis
np.concatenate([grid, grid])
```

```
array([[1, 2, 3],
       [4, 5, 6],
       [1, 2, 3],
       [4, 5, 6]])
```

```
# concatenate along the second axis (zero-indexed)
np.concatenate([grid, grid], axis=1)
```

```
array([[1, 2, 3, 1, 2, 3],
       [4, 5, 6, 4, 5, 6]])
```

对于处理混合维度的数组，使用 `np.vstack`（垂直堆叠）和 `np.hstack`（水平堆叠）函数可能更清晰：

```
# vertically stack the arrays
np.vstack([x, grid])
```

```
array([[1, 2, 3],
       [1, 2, 3],
       [4, 5, 6]])
```

```
# horizontally stack the arrays
y = np.array([[99],
              [99]])
np.hstack([grid, y])
```

```
array([[ 1,  2,  3, 99],
       [ 4,  5,  6, 99]])
```

类似地，对于更高维度的数组，`np.dstack` 将沿第三轴堆叠数组。



#### 数组的分割

与连接相反的是分割，它通过 `np.split`、`np.hsplit` 和 `np.vsplit` 函数实现。对于这些函数中的每一个，我们都可以传递一个索引列表来指定分割点：

```python
x = [1, 2, 3, 99, 99, 3, 2, 1]
x1, x2, x3 = np.split(x, [3, 5])
print(x1, x2, x3)
```

```
[1 2 3] [99 99] [3 2 1]
```

请注意，*N* 个分割点会产生 *N + 1* 个子数组。相关的函数 `np.hsplit` 和 `np.vsplit` 类似：

```python
grid = np.arange(16).reshape((4, 4))
grid
```

```
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11],
       [12, 13, 14, 15]])
```

```python
upper, lower = np.vsplit(grid, [2])
print(upper)
print(lower)
```

```
[[0 1 2 3]
 [4 5 6 7]]
[[ 8  9 10 11]
 [12 13 14 15]]
```

```python
left, right = np.hsplit(grid, [2])
print(left)
print(right)
```

```
[[ 0  1]
 [ 4  5]
 [ 8  9]
 [12 13]]
[[ 2  3]
 [ 6  7]
 [10 11]
 [14 15]]
```

类似地，对于更高维度的数组，`np.dsplit` 将沿第三个轴分割数组。

### NumPy 数组上的计算：通用函数

到目前为止，我们已经讨论了 NumPy 的一些基本构件；在接下来的几节中，我们将深入探讨 NumPy 在 Python 数据科学领域如此重要的原因。也就是说，它提供了一个简单而灵活的接口，用于对数据数组进行优化计算。

NumPy 数组上的计算可能非常快，也可能非常慢。使其快速的关键是使用*向量化*操作，这通常通过 NumPy 的*通用函数*（ufuncs）来实现。本节将阐述 NumPy ufuncs 的必要性，它们可用于使数组元素上的重复计算更加高效。然后，它将介绍 NumPy 包中许多最常见和最有用的算术 ufuncs。

#### 循环的缓慢

Python 的默认实现（称为 CPython）在某些操作上非常缓慢。这部分是由于该语言的动态、解释型特性：类型是灵活的，因此操作序列无法像 C 和 Fortran 等语言那样被编译成高效的机器代码。最近，人们尝试了各种方法来解决这个弱点：著名的例子有 [PyPy](http://pypy.org/) 项目，一个即时编译的 Python 实现；[Cython](http://cython.org) 项目，将 Python 代码转换为可编译的 C 代码；以及 [Numba](http://numba.pydata.org/) 项目，将 Python 代码片段转换为快速的 LLVM 字节码。每种方法都有其优缺点，但可以肯定地说，这三种方法都没有超越标准 CPython 引擎的覆盖范围和普及度。

Python 的相对缓慢通常表现在需要重复许多小操作的情况下——例如，循环遍历数组以对每个元素进行操作。例如，假设我们有一个值数组，我们想计算每个值的倒数。一个直接的方法可能看起来像这样：

```python
import numpy as np
rng = np.random.default_rng(seed=1701)

def compute_reciprocals(values):
    output = np.empty(len(values))
    for i in range(len(values)):
        output[i] = 1.0 / values[i]
    return output

values = rng.integers(1, 10, size=5)
compute_reciprocals(values)
```

```
array([0.11111111, 0.25      , 1\.        , 0.33333333, 0.125     ])
```

对于来自 C 或 Java 背景的人来说，这种实现可能感觉相当自然。但是，如果我们测量这段代码在大输入上的执行时间，我们会发现这个操作非常慢，可能慢得令人惊讶！我们将使用 IPython 的 `%timeit` 魔术命令（在“分析和计时代码”中讨论）进行基准测试：

```python
big_array = rng.integers(1, 100, size=1000000)
%timeit compute_reciprocals(big_array)
```

```
2.61 s ± 192 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

计算这些百万次操作并存储结果需要几秒钟！当即使是手机的处理速度也以 Giga-FLOPS（即每秒数十亿次数值操作）来衡量时，这似乎慢得离谱。事实证明，这里的瓶颈不是操作本身，而是 CPython 在每个循环周期中必须进行的类型检查和函数分派。每次计算倒数时，Python 首先检查对象的类型，并动态查找适用于该类型的正确函数。如果我们使用编译代码，这种类型规范将在代码执行前就已知，结果可以更高效地计算。

#### 介绍 UFuncs

对于许多类型的操作，NumPy 提供了一个方便的接口来访问这种静态类型、编译过的例程。这被称为*向量化*操作。对于像这里逐元素除法这样的简单操作，向量化就像直接在数组对象上使用 Python 算术运算符一样简单。这种向量化方法旨在将循环推送到 NumPy 底层的编译层，从而大大提高执行速度。

比较以下两种方法的结果：

```python
print(compute_reciprocals(values))
print(1.0 / values)
```

```
[0.11111111 0.25       1\.         0.33333333 0.125     ]
[0.11111111 0.25       1\.         0.33333333 0.125     ]
```

查看我们大数组的执行时间，我们看到它比 Python 循环快了几个数量级：

```python
%timeit (1.0 / big_array)
```

```
2.54 ms ± 383 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

NumPy 中的向量化操作是通过 *ufuncs* 实现的，其主要目的是快速执行 NumPy 数组中值的重复操作。Ufuncs 非常灵活——我们之前看到了标量和数组之间的操作，但我们也可以在两个数组之间进行操作：

```python
np.arange(5) / np.arange(1, 6)
```

```
array([0\.        , 0.5       , 0.66666667, 0.75      , 0.8       ])
```

而且 ufunc 操作不限于一维数组——它们也可以作用于多维数组：

```python
x = np.arange(9).reshape((3, 3))
2 ** x
```

```
array([[  1,   2,   4],
       [  8,  16,  32],
       [ 64, 128, 256]])
```

使用 ufuncs 进行向量化计算几乎总是比使用 Python 循环实现的对应操作更高效，尤其是当数组规模增大时。任何时候你在 NumPy 脚本中看到这样的循环，都应该考虑是否可以用向量化表达式来替代它。

#### 探索 NumPy 的 UFuncs

Ufuncs 有两种类型：*一元 ufuncs*，对单个输入进行操作；*二元 ufuncs*，对两个输入进行操作。我们将在这里看到这两种类型函数的示例。

##### 数组算术

NumPy 的 ufuncs 使用起来非常自然，因为它们利用了 Python 的原生算术运算符。标准的加法、减法、乘法和除法都可以使用：

```python
x = np.arange(4)
print("x      =", x)
print("x + 5  =", x + 5)
print("x - 5  =", x - 5)
print("x * 2  =", x * 2)
print("x / 2  =", x / 2)
print("x // 2 =", x // 2)  # floor division
```

```
x      = [0 1 2 3]
x + 5  = [5 6 7 8]
x - 5  = [-5 -4 -3 -2]
x * 2  = [0 2 4 6]
x / 2  = [0\.  0.5 1\.  1.5]
x // 2 = [0 0 1 1]
```

还有一个用于取负的一元 ufunc，一个用于求幂的 `**` 运算符，以及一个用于取模的 `%` 运算符：

```python
print("-x     = ", -x)
print("x ** 2 = ", x ** 2)
print("x % 2  = ", x % 2)
```

```
-x     =  [ 0 -1 -2 -3]
x ** 2 =  [0 1 4 9]
x % 2  =  [0 1 0 1]
```

此外，这些可以按你希望的方式串联起来，并且遵循标准的运算顺序：

```python
-(0.5*x + 1) ** 2
```

```
array([-1\.  , -2.25, -4\.  , -6.25])
```

这些算术操作中的每一个都只是 NumPy 内置特定 ufuncs 的便捷包装器；例如，`+` 运算符是 `add` ufunc 的包装器：

```python
np.add(x, 2)
```




# NumPy 通用函数

```
array([2, 3, 4, 5])
```

下表列出了 NumPy 中实现的算术运算符：

| 运算符 | 等效的通用函数 | 描述 |
| --- | --- | --- |
| `+` | `np.add` | 加法（例如，`1 + 1 = 2`） |
| `-` | `np.subtract` | 减法（例如，`3 - 2 = 1`） |
| `-` | `np.negative` | 一元取负（例如，`-2`） |
| `*` | `np.multiply` | 乘法（例如，`2 * 3 = 6`） |
| `/` | `np.divide` | 除法（例如，`3 / 2 = 1.5`） |
| `//` | `np.floor_divide` | 向下取整除法（例如，`3 // 2 = 1`） |
| `**` | `np.power` | 求幂（例如，`2 ** 3 = 8`） |
| `%` | `np.mod` | 取模/求余（例如，`9 % 4 = 1`） |

此外还有布尔/位运算符；我们将在"比较、掩码和布尔逻辑"中探讨这些内容。

### 绝对值

正如 NumPy 理解 Python 的内置算术运算符一样，它也理解 Python 的内置绝对值函数：

```python
x = np.array([-2, -1, 0, 1, 2])
abs(x)
```

```
array([2, 1, 0, 1, 2])
```

对应的 NumPy 通用函数是 `np.absolute`，它也可以通过别名 `np.abs` 使用：

```python
np.absolute(x)
```

```
array([2, 1, 0, 1, 2])
```

```python
np.abs(x)
```

```
array([2, 1, 0, 1, 2])
```

这个通用函数也可以处理复数数据，其中绝对值返回的是模：

```python
x = np.array([3 - 4j, 4 - 3j, 2 + 0j, 0 + 1j])
np.abs(x)
```

```
array([5., 5., 2., 1.])
```

### 三角函数

NumPy 提供了大量有用的通用函数，其中对数据科学家最有用的一些是三角函数。我们首先定义一个角度数组：

```python
theta = np.linspace(0, np.pi, 3)
```

现在我们可以对这些值计算一些三角函数：

```python
print("theta      = ", theta)
print("sin(theta) = ", np.sin(theta))
print("cos(theta) = ", np.cos(theta))
print("tan(theta) = ", np.tan(theta))
```

```
theta      =  [0\.         1.57079633 3.14159265]
sin(theta) =  [0.0000000e+00 1.0000000e+00 1.2246468e-16]
cos(theta) =  [ 1.000000e+00  6.123234e-17 -1.000000e+00]
tan(theta) =  [ 0.00000000e+00  1.63312394e+16 -1.22464680e-16]
```

这些值是在机器精度内计算的，这就是为什么本应为零的值并不总是精确地等于零。反三角函数也可用：

```python
x = [-1, 0, 1]
print("x         = ", x)
print("arcsin(x) = ", np.arcsin(x))
print("arccos(x) = ", np.arccos(x))
print("arctan(x) = ", np.arctan(x))
```

```
x         =  [-1, 0, 1]
arcsin(x) =  [-1.57079633  0\.          1.57079633]
arccos(x) =  [3.14159265 1.57079633 0\.        ]
arctan(x) =  [-0.78539816  0\.          0.78539816]
```

### 指数和对数

NumPy 通用函数中另一种常见的操作类型是指数运算：

```python
x = [1, 2, 3]
print("x   =", x)
print("e^x =", np.exp(x))
print("2^x =", np.exp2(x))
print("3^x =", np.power(3., x))
```

```
x   = [1, 2, 3]
e^x = [ 2.71828183  7.3890561  20.08553692]
2^x = [2\. 4\. 8.]
3^x = [ 3\.  9\. 27.]
```

指数的逆运算，即对数，也是可用的。基本的 `np.log` 给出自然对数；如果你更喜欢计算以 2 为底的对数或以 10 为底的对数，这些也是可用的：

```python
x = [1, 2, 4, 10]
print("x        =", x)
print("ln(x)    =", np.log(x))
print("log2(x)  =", np.log2(x))
print("log10(x) =", np.log10(x))
```

```
x        = [1, 2, 4, 10]
ln(x)    = [0\.         0.69314718 1.38629436 2.30258509]
log2(x)  = [0\.         1\.         2\.         3.32192809]
log10(x) = [0\.         0.30103    0.60205999 1\.        ]
```

还有一些专门的版本，对于处理非常小的输入以保持精度很有用：

```python
x = [0, 0.001, 0.01, 0.1]
print("exp(x) - 1 =", np.expm1(x))
print("log(1 + x) =", np.log1p(x))
```

```
exp(x) - 1 = [0\.         0.0010005  0.01005017 0.10517092]
log(1 + x) = [0\.         0.0009995  0.00995033 0.09531018]
```

当 `x` 非常小时，这些函数比直接使用 `np.log` 或 `np.exp` 给出更精确的值。

### 专门的通用函数

NumPy 还有更多可用的通用函数，包括双曲三角函数、位运算、比较运算符、弧度到度的转换、舍入和求余等等。浏览 NumPy 文档会发现许多有趣的功能。

另一个获取更专业和生僻通用函数的绝佳来源是子模块 `scipy.special`。如果你想在数据上计算一些生僻的数学函数，很可能它已经在 `scipy.special` 中实现了。函数太多，无法一一列举，但以下代码片段展示了几个可能在统计学上下文中出现的函数：

```python
from scipy import special
```

```python
# Gamma 函数（广义阶乘）及相关函数
x = [1, 5, 10]
print("gamma(x)     =", special.gamma(x))
print("ln|gamma(x)| =", special.gammaln(x))
print("beta(x, 2)   =", special.beta(x, 2))
```

```
gamma(x)     = [1.0000e+00 2.4000e+01 3.6288e+05]
ln|gamma(x)| = [ 0\.          3.17805383 12.80182748]
beta(x, 2)   = [0.5        0.03333333 0.00909091]
```

```python
# 误差函数（高斯积分）
# 它的补函数及其反函数
x = np.array([0, 0.3, 0.7, 1.0])
print("erf(x)  =", special.erf(x))
print("erfc(x) =", special.erfc(x))
print("erfinv(x) =", special.erfinv(x))
```

```
erf(x)  = [0\.         0.32862676 0.67780119 0.84270079]
erfc(x) = [1\.         0.67137324 0.32219881 0.15729921]
erfinv(x) = [0\.         0.27246271 0.73286908        inf]
```

在 NumPy 和 `scipy.special` 中还有更多更多的通用函数。由于这些包的文档在线可用，进行类似“gamma function python”的网络搜索通常会找到相关信息。

### 高级通用函数特性

许多 NumPy 用户在使用通用函数时从未学习过它们的全部特性。我们将在这里概述通用函数的一些专门特性。

#### 指定输出

对于大型计算，有时能够指定计算结果存储的数组会很有用。这可以用来将计算结果直接写入你希望它们所在的内存位置，而不是创建一个临时数组。对于所有通用函数，这可以通过函数的 `out` 参数来完成：

```python
x = np.arange(5)
y = np.empty(5)
np.multiply(x, 10, out=y)
print(y)
```

```
[ 0\. 10\. 20\. 30\. 40.]
```

这甚至可以与数组视图一起使用。例如，我们可以将计算结果写入指定数组的每隔一个元素：

```python
y = np.zeros(10)
np.power(2, x, out=y[::2])
print(y)
```

```
[ 1\.  0\.  2\.  0\.  4\.  0\.  8\.  0\. 16\.  0.]
```

如果我们改为写 `y[::2] = 2 ** x`，这将导致创建一个临时数组来保存 `2 ** x` 的结果，然后进行第二次操作将这些值复制到 `y` 数组中。对于如此小的计算来说，这并没有太大区别，但对于非常大的数组，谨慎使用 `out` 参数可以节省大量内存。

#### 聚合

对于二元通用函数，有一些有趣的聚合可以直接从对象计算。例如，如果我们想用特定操作*归约*一个数组，我们可以使用任何通用函数的 `reduce` 方法。归约会反复将给定操作应用于数组的元素，直到只剩下一个结果。

例如，在 `add` 通用函数上调用 `reduce` 会返回数组中所有元素的和：

```python
x = np.arange(1, 6)
np.add.reduce(x)
```

```
15
```

类似地，在 `multiply` 通用函数上调用 `reduce` 会得到所有数组元素的乘积：

```python
np.multiply.reduce(x)
```

```
120
```

如果我们想存储计算的所有中间结果，我们可以改用 `accumulate`：

```python
np.add.accumulate(x)
```

```
array([ 1,  3,  6, 10, 15])
```

```python
np.multiply.accumulate(x)
```

```
array([  1,   2,   6,  24, 120])
```




请注意，对于这些特定情况，有专门的 NumPy 函数来计算结果（`np.sum`、`np.prod`、`np.cumsum`、`np.cumprod`），我们将在"聚合：最小值、最大值及中间所有值"中探讨这些函数。

##### 外积

最后，任何通用函数都可以使用`outer`方法计算两个不同输入的所有配对的输出。这使你能够用一行代码完成诸如创建乘法表这样的操作：

```python
x = np.arange(1, 6)
np.multiply.outer(x, x)
```

```
array([[ 1,  2,  3,  4,  5],
       [ 2,  4,  6,  8, 10],
       [ 3,  6,  9, 12, 15],
       [ 4,  8, 12, 16, 20],
       [ 5, 10, 15, 20, 25]])
```

`ufunc.at`和`ufunc.reduceat`方法也很有用，我们将在"花式索引"中探讨它们。

我们还将遇到通用函数在不同形状和大小的数组之间进行操作的能力，这组操作被称为*广播*。这个主题非常重要，我们将用一整节来讨论它（参见"数组计算：广播"）。

#### 通用函数：了解更多

关于通用函数的更多信息（包括可用函数的完整列表）可以在[NumPy](http://www.numpy.org)和[SciPy](http://www.scipy.org)文档网站上找到。

回想一下，你也可以通过导入包并使用 IPython 的制表符补全和帮助（`?`）功能直接从 IPython 内部访问信息，如"IPython 中的帮助和文档"中所述。

# 聚合：最小值、最大值及中间所有值

探索任何数据集的第一步通常是计算各种汇总统计量。最常见的汇总统计量可能是均值和标准差，它们允许你总结数据集中的“典型”值，但其他聚合也很有用（总和、乘积、中位数、最小值和最大值、分位数等）。

NumPy 有用于处理数组的快速内置聚合函数；我们将在这里讨论并演示其中一些。

### 数组值求和

作为一个快速示例，考虑计算数组中所有值的总和。Python 本身可以使用内置的`sum`函数来完成此操作：

```python
import numpy as np
rng = np.random.default_rng()
```

```python
L = rng.random(100)
sum(L)
```

```
52.76825337322368
```

语法与 NumPy 的`sum`函数非常相似，在最简单的情况下结果相同：

```python
np.sum(L)
```

```
52.76825337322366
```

然而，由于它在编译代码中执行操作，NumPy 版本的操作计算速度要快得多：

```python
big_array = rng.random(1000000)
%timeit sum(big_array)
%timeit np.sum(big_array)
```

```
89.9 ms ± 233 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
521 µs ± 8.37 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

不过要小心：`sum`函数和`np.sum`函数并不完全相同，这有时会导致混淆！特别是，它们的可选参数具有不同的含义，并且`np.sum`可以感知多个数组维度，正如我们将在下一节中看到的那样。

### 最小值和最大值

类似地，Python 有内置的`min`和`max`函数，用于查找任何给定数组的最小值和最大值：

```python
min(big_array), max(big_array)
```

```
(2.0114398036064074e-07, 0.9999997912802653)
```

NumPy 的相应函数具有类似的语法，并且同样运行得更快：

```python
np.min(big_array), np.max(big_array)
```

```
(2.0114398036064074e-07, 0.9999997912802653)
```

```python
%timeit min(big_array)
%timeit np.min(big_array)
```

```
72 ms ± 177 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
564 µs ± 3.11 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

对于`min`、`max`、`sum`以及其他几个 NumPy 聚合函数，更简洁的语法是使用数组对象本身的方法：

```python
print(big_array.min(), big_array.max(), big_array.sum())
```

```
2.0114398036064074e-07 0.9999997912802653 499854.0273321711
```

在操作 NumPy 数组时，只要可能，请确保使用这些聚合的 NumPy 版本！

#### 多维聚合

一种常见的聚合操作类型是沿行或列进行聚合。假设你有一些数据存储在二维数组中：

```python
M = rng.integers(0, 10, (3, 4))
print(M)
```

```
[[0 3 1 2]
 [1 9 7 0]
 [4 8 3 7]]
```

NumPy 聚合将应用于多维数组的所有元素：

```python
M.sum()
```

```
45
```

聚合函数接受一个额外的参数，指定聚合计算的*轴*。例如，我们可以通过指定`axis=0`来找到每列的最小值：

```python
M.min(axis=0)
```

```
array([0, 3, 1, 0])
```

该函数返回四个值，对应于四列数字。

类似地，我们可以找到每行的最大值：

```python
M.max(axis=1)
```

```
array([3, 9, 8])
```

这里指定轴的方式对于来自其他语言的用户来说可能令人困惑。`axis`关键字指定*将被折叠的数组维度*，而不是将被返回的维度。因此，指定`axis=0`意味着第一个轴将被折叠：对于二维数组，每列内的值将被聚合。

#### 其他聚合函数

NumPy 提供了几个具有类似 API 的其他聚合函数，并且大多数还有一个`NaN`安全的对应函数，该函数在计算结果时忽略缺失值，缺失值由特殊的 IEEE 浮点`NaN`值标记（参见[待添加链接]）。

下表提供了 NumPy 中可用的有用聚合函数列表：

| 函数名称 | NaN 安全版本 | 描述 |
| --- | --- | --- |
| `np.sum` | `np.nansum` | 计算元素总和 |
| `np.prod` | `np.nanprod` | 计算元素乘积 |
| `np.mean` | `np.nanmean` | 计算元素均值 |
| `np.std` | `np.nanstd` | 计算标准差 |
| `np.var` | `np.nanvar` | 计算方差 |
| `np.min` | `np.nanmin` | 查找最小值 |
| `np.max` | `np.nanmax` | 查找最大值 |
| `np.argmin` | `np.nanargmin` | 查找最小值索引 |
| `np.argmax` | `np.nanargmax` | 查找最大值索引 |
| `np.median` | `np.nanmedian` | 计算元素中位数 |
| `np.percentile` | `np.nanpercentile` | 计算基于秩的元素统计量 |
| `np.any` | N/A | 评估是否有任何元素为真 |
| `np.all` | N/A | 评估是否所有元素为真 |

我们将在本书的其余部分经常看到这些聚合函数。

### 示例：美国总统的平均身高是多少？

NumPy 中可用的聚合可以作为一组值的汇总统计量。作为一个简单的例子，让我们考虑所有美国总统的身高。这些数据在文件*president_heights.csv*中可用，这是一个简单的逗号分隔的标签和值列表：

```bash
!head -4 data/president_heights.csv
```

```
order,name,height(cm)
1,George Washington,189
2,John Adams,170
3,Thomas Jefferson,189
```

我们将使用 Pandas 包（我们将在[待添加链接]中更全面地探讨它）来读取文件并提取此信息（注意身高以厘米为单位）。

```python
import pandas as pd
data = pd.read_csv('data/president_heights.csv')
heights = np.array(data['height(cm)'])
print(heights)
```

```
[189 170 189 163 183 171 185 168 173 183 173 173 175 178 183 193 178 173
 174 183 183 168 170 178 182 180 183 178 182 188 175 179 183 193 182 183
 177 185 188 188 182 185 191 182]
```

现在我们有了这个数据数组，我们可以计算各种汇总统计量：



## 数组计算：广播机制

我们在前一节中了解了如何利用 NumPy 的通用函数来*向量化*操作，从而避免缓慢的 Python 循环。本节将讨论*广播*：一套 NumPy 允许你在不同大小和形状的数组之间执行二元运算（例如加法、减法、乘法等）的规则集。

### 广播机制简介

回顾一下，对于相同大小的数组，二元运算是逐元素执行的：

```python
import numpy as np
```

```python
a = np.array([0, 1, 2])
b = np.array([5, 5, 5])
a + b
```

```
array([5, 6, 7])
```

广播机制允许在不同大小的数组之间执行这类二元运算——例如，我们可以同样轻松地将一个标量（可将其视为零维数组）加到数组上：

```python
a + 5
```

```
array([5, 6, 7])
```

我们可以将此视为一个操作，它将值 `5` 拉伸或复制成数组 `[5, 5, 5]`，然后将结果相加。NumPy 广播的优势在于，这种值的复制实际上并不会发生，但作为我们理解广播机制的一个思维模型，它非常有用。

我们可以类似地将这个想法扩展到更高维度的数组。观察将一个一维数组加到一个二维数组时的结果：

```python
M = np.ones((3, 3))
M
```

```
array([[1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

```python
M + a
```

```
array([[1., 2., 3.],
       [1., 2., 3.],
       [1., 2., 3.]])
```

这里，一维数组 `a` 被拉伸或广播到第二个维度，以匹配 `M` 的形状。

虽然这些例子相对容易理解，但更复杂的情况可能涉及两个数组的广播。考虑以下示例：

```python
a = np.arange(3)
b = np.arange(3)[:, np.newaxis]

print(a)
print(b)
```

```
[0 1 2]
[[0]
 [1]
 [2]]
```

```python
a + b
```

```
array([[0, 1, 2],
       [1, 2, 3],
       [2, 3, 4]])
```

正如我们之前拉伸或广播一个值以匹配另一个值的形状一样，这里我们拉伸了 *a* 和 *b* 两者以匹配一个共同的形状，结果是一个二维数组！这些示例的几何可视化见 图 2-4（生成此图的代码可在在线[链接待补充]中找到，并改编自 [astroML](http://astroml.org) 文档中发布的源代码。经许可使用）。

![02.05 broadcasting](img/02.05-broadcasting.png)

###### 图 2-4\. NumPy 广播机制的可视化

浅色方框代表被广播的值：同样，这种额外的内存在操作过程中实际上并未分配，但从概念上想象它的存在是有用的。

### 广播规则

NumPy 中的广播遵循一套严格的规则来确定两个数组之间的交互：

*   规则 1：如果两个数组的维度数不同，则维度较少的数组的形状将在其前导（左侧）用 1 进行*填充*。

*   规则 2：如果两个数组在任何维度上的形状不匹配，则在该维度上形状等于 1 的数组将被拉伸以匹配另一个形状。

*   规则 3：如果在任何维度上大小不一致且都不等于 1，则会引发错误。

为了使这些规则清晰，让我们详细考虑几个例子。

#### 广播示例 1

让我们看看将一个二维数组加到一个一维数组的情况：

```python
M = np.ones((2, 3))
a = np.arange(3)
```

让我们考虑对这两个数组的操作。数组的形状是

*   `M.shape = (2, 3)`

*   `a.shape = (3,)`

根据规则 1，我们看到数组 `a` 的维度较少，因此我们在其左侧用 1 进行填充：

*   `M.shape -> (2, 3)`

*   `a.shape -> (1, 3)`

根据规则 2，我们现在看到第一个维度不匹配，因此我们拉伸这个维度以匹配：

*   `M.shape -> (2, 3)`

*   `a.shape -> (2, 3)`

形状匹配，我们看到最终的形状将是 `(2, 3)`：

```python
M + a
```

```
array([[1., 2., 3.],
       [1., 2., 3.]])
```

#### 广播示例 2

让我们看一个两个数组都需要广播的例子：

```python
a = np.arange(3).reshape((3, 1))
b = np.arange(3)
```

同样，我们首先写出数组的形状：

*   `a.shape = (3, 1)`

*   `b.shape = (3,)`

规则 1 说我们必须用 1 填充 `b` 的形状：

*   `a.shape -> (3, 1)`

*   `b.shape -> (1, 3)`

规则 2 告诉我们将这些 1 升级以匹配另一个数组的相应大小：

*   `a.shape -> (3, 3)`

*   `b.shape -> (3, 3)`

因为结果匹配，所以这些形状是兼容的。我们可以在这里看到：

```python
a + b
```

```
array([[0, 1, 2],
       [1, 2, 3],
       [2, 3, 4]])
```

#### 广播示例 3

现在让我们看一个两个数组不兼容的例子：

```python
M = np.ones((3, 2))
a = np.arange(3)
```

这与第一个示例的情况略有不同：矩阵 `M` 被转置了。这如何影响计算？数组的形状是

*   `M.shape = (3, 2)`

*   `a.shape = (3,)`

同样，规则 1 告诉我们必须用 1 填充 `a` 的形状：

*   `M.shape -> (3, 2)`

*   `a.shape -> (1, 3)`

根据规则 2，`a` 的第一个维度被拉伸以匹配 `M` 的维度：

*   `M.shape -> (3, 2)`

*   `a.shape -> (3, 3)`

现在我们遇到了规则 3——最终的形状不匹配，因此这两个数组是不兼容的，我们可以通过尝试此操作来观察：

```python
M + a
```

```
 ValueError: operands could not be broadcast together with shapes (3,2) (3,)
```

注意这里潜在的混淆：你可能会想象通过，比如说，在右侧而不是左侧用 1 填充 `a` 的形状来使 `a` 和 `M` 兼容。但这并不是广播规则的工作方式！这种灵活性在某些情况下可能有用，但它会导致潜在的歧义区域。如果你希望右侧填充，你可以通过重塑数组来显式地做到这一点（我们将使用在 “NumPy 数组基础” 中介绍的 `np.newaxis` 关键字）：

```python
a[:, np.newaxis].shape
```

```
(3, 1)
```

```python
M + a[:, np.newaxis]
```

```
array([[1., 1.],
       [2., 2.],
       [3., 3.]])
```



另外请注意，虽然我们这里主要讨论了 `+` 运算符，但这些广播规则适用于*任何*二元`通用函数`。例如，`logaddexp(a, b)` 函数，它计算 `log(exp(a) + exp(b))`，比朴素方法具有更高的精度：

```
np.logaddexp(M, a[:, np.newaxis])
```

```
array([[1.31326169, 1.31326169],
       [1.69314718, 1.69314718],
       [2.31326169, 2.31326169]])
```

有关众多可用通用函数的更多信息，请参阅"NumPy 数组的计算：通用函数"。

### 广播的实际应用

广播操作构成了本书中我们将看到的许多示例的核心。现在，让我们来看几个它们可能有用的简单示例。

#### 数组居中

在上一节中，我们看到通用函数允许 NumPy 用户无需显式编写缓慢的 Python 循环。广播扩展了这一能力。一个常见的例子是使数据数组居中。假设你有一个包含 10 个观测值的数组，每个观测值由 3 个值组成。使用标准约定（参见[待添加链接]），我们将它存储在一个 10 × 3 的数组中：

```
rng = np.random.default_rng(seed=1701)
X = rng.random((10, 3))
```

我们可以使用 `mean` 聚合函数沿第一个维度计算每个特征的均值：

```
Xmean = X.mean(0)
Xmean
```

```
array([0.38503638, 0.36991443, 0.63896043])
```

现在我们可以通过减去均值来使 `X` 数组居中（这是一个广播操作）：

```
X_centered = X - Xmean
```

为了仔细检查我们是否正确完成，我们可以检查居中后的数组均值是否接近零：

```
X_centered.mean(0)
```

```
array([ 4.99600361e-17, -4.44089210e-17,  0.00000000e+00])
```

在机器精度范围内，均值现在为零。

#### 绘制二维函数

广播派上用场的一个地方是基于二维函数显示图像。如果我们想定义一个函数 *z* = *f*(*x*, *y*)，可以使用广播来在整个网格上计算该函数：

```
# x 和 y 从 0 到 5 有 50 个步长
x = np.linspace(0, 5, 50)
y = np.linspace(0, 5, 50)[:, np.newaxis]

z = np.sin(x) ** 10 + np.cos(10 + y * x) * np.cos(x)
```

我们将使用 Matplotlib 来绘制这个二维数组（这些工具将在[待添加链接]中详细讨论）：

```
%matplotlib inline
import matplotlib.pyplot as plt
```

```
plt.imshow(z, origin='lower', extent=[0, 5, 0, 5])
plt.colorbar();
```

[[0205-computation-on-arrays-broadcasting_files_in_output_52_0]] .二维数组图像的可视化::02.05-Computation-on-arrays-broadcasting_files/output_52_0.png[]

结果是对二维函数的一个引人注目的可视化。

## 比较、掩码和布尔逻辑

本节介绍如何使用布尔掩码来检查和操作 NumPy 数组中的值。当你想根据某些标准提取、修改、计数或以其他方式操作数组中的值时，就会用到掩码：例如，你可能希望计数所有大于某个值的值，或者可能移除所有高于某个阈值的异常值。在 NumPy 中，布尔掩码通常是完成此类任务最有效的方法。

### 示例：统计雨天

假设你有一系列数据，代表给定城市一年中每天的降水量。例如，这里我们将使用 Pandas（参见[待添加链接]）加载 2015 年西雅图市的每日降雨统计数据：

```
import numpy as np
from vega_datasets import data

# 使用 dataframe 操作将降雨量提取为 NumPy 数组
rainfall_mm = np.array(
    data.seattle_weather().set_index('date')['precipitation']['2015'])
len(rainfall_mm)
```

```
365
```

该数组包含 365 个值，给出了 2015 年 1 月 1 日至 12 月 31 日的每日降雨量（毫米）。

作为第一个快速可视化，让我们看看雨天的直方图，它是使用 Matplotlib 生成的（我们将在[待添加链接]中更全面地探讨这个工具）：

```
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')
```

```
plt.hist(rainfall_mm, 40);
```

![output 6 0](img/output_6_0.png)

###### 图 2-5\. 2014 年西雅图降雨量直方图

这个直方图让我们对数据的外观有了一个大致的了解：尽管该市以多雨著称，但 2015 年西雅图绝大多数日子的测量降雨量接近零。但这并不能很好地传达我们想看到的一些信息：例如，一年中有多少个雨天？那些雨天的平均降水量是多少？有多少天的降雨量超过 10 毫米？

#### 深入数据

一种方法是手动回答这些问题：遍历数据，每次看到某个期望范围内的值时就增加一个计数器。由于本章讨论的原因，这种方法效率非常低，无论是从编写代码的时间还是计算结果的时间来看。我们在"NumPy 数组的计算：通用函数"中看到，NumPy 的通用函数可以用来代替循环，对数组进行快速的逐元素算术运算；同样，我们可以使用其他通用函数对数组进行逐元素*比较*，然后我们可以操作结果来回答我们的问题。我们现在先不讨论数据，而是讨论 NumPy 中一些使用*掩码*来快速回答此类问题的通用工具。

### 比较运算符作为通用函数

在"NumPy 数组的计算：通用函数"中，我们介绍了通用函数，并特别关注了算术运算符。我们看到在数组上使用 `+`、`-`、`*`、`/` 等会导致逐元素操作。NumPy 还将比较运算符（如 `<`（小于）和 `>`（大于））实现为逐元素的通用函数。这些比较运算符的结果始终是一个布尔数据类型的数组。所有六种标准比较操作都可用：

```
x = np.array([1, 2, 3, 4, 5])
```

```
x < 3  # 小于
```

```
array([ True,  True, False, False, False])
```

```
x > 3  # 大于
```

```
array([False, False, False,  True,  True])
```

```
x <= 3  # 小于或等于
```

```
array([ True,  True,  True, False, False])
```

```
x >= 3  # 大于或等于
```

```
array([False, False,  True,  True,  True])
```

```
x != 3  # 不等于
```

```
array([ True,  True, False,  True,  True])
```

```
x == 3  # 等于
```

```
array([False, False,  True, False, False])
```

也可以对两个数组进行逐元素比较，并包含复合表达式：

```
(2 * x) == (x ** 2)
```

```
array([False,  True, False, False, False])
```

与算术运算符的情况一样，比较运算符在 NumPy 中被实现为通用函数；例如，当你写 `x < 3` 时，NumPy 内部使用 `np.less(x, 3)`。比较运算符及其等效通用函数的摘要如下所示：

> ```
> 运算符 | 等效通用函数 || 运算符 | 等效通用函数 |
> ```

|————-|——————-||————|——————| |`==` |`np.equal` ||`!=` |`np.not_equal` | |`<` |`np.less` ||`<=` |`np.less_equal` | |`>` |`np.greater` ||`>=` |`np.greater_equal`|

就像算术通用函数的情况一样，这些函数适用于任何大小和形状的数组。这里有一个二维示例：

```
rng = np.random.default_rng(seed=1701)
x = rng.integers(10, size=(3, 4))
x
```

```
array([[9, 4, 0, 3],
       [8, 6, 3, 1],
       [3, 7, 4, 0]])
```

```
x < 6
```

```
array([[False,  True,  True,  True],
       [False, False,  True,  True],
       [ True, False,  True,  True]])
```

在每种情况下，结果都是一个布尔数组，NumPy 提供了许多直接的模式来处理这些布尔结果。

### 使用布尔数组




给定一个布尔数组，你可以执行许多有用的操作。我们将使用之前创建的二维数组 `x`。

```
print(x)
```

```
[[9 4 0 3]
 [8 6 3 1]
 [3 7 4 0]]
```

#### 计数条目

要计算布尔数组中 `True` 条目的数量，`np.count_nonzero` 很有用：

```
# 有多少个值小于 6？
np.count_nonzero(x < 6)
```

```
8
```

我们看到有八个数组条目小于 6。获取此信息的另一种方法是使用 `np.sum`；在这种情况下，`False` 被解释为 `0`，`True` 被解释为 `1`：

```
np.sum(x < 6)
```

```
8
```

`sum()` 的好处在于，与其他 NumPy 聚合函数一样，此求和也可以沿行或列进行：

```
# 每行有多少个值小于 6？
np.sum(x < 6, axis=1)
```

```
array([3, 2, 3])
```

这计算了矩阵每行中小于 6 的值的数量。

如果我们想快速检查是否有任何或所有值为真，我们可以使用（你猜对了）`np.any` 或 `np.all`：

```
# 是否有任何值大于 8？
np.any(x > 8)
```

```
True
```

```
# 是否有任何值小于零？
np.any(x < 0)
```

```
False
```

```
# 是否所有值都小于 10？
np.all(x < 10)
```

```
True
```

```
# 是否所有值都等于 6？
np.all(x == 6)
```

```
False
```

`np.all` 和 `np.any` 也可以沿特定轴使用。例如：

```
# 每行中的所有值是否都小于 8？
np.all(x < 8, axis=1)
```

```
array([False, False,  True])
```

这里第三行的所有元素都小于 8，而其他行则不是这样。

最后，一个快速警告：如"聚合：最小值、最大值以及介于两者之间的一切"中所述，Python 有内置的 `sum()`、`any()` 和 `all()` 函数。这些函数的语法与 NumPy 版本不同，特别是在多维数组上使用时会失败或产生意外结果。请确保在这些示例中使用 `np.sum()`、`np.any()` 和 `np.all()`！

#### 布尔运算符

我们已经看到如何计算，例如，所有降雨量小于 20 毫米的天数，或所有降雨量大于 10 毫米的天数。但如果我们想知道所有降雨量小于 20 毫米**且**大于 10 毫米的天数呢？这可以通过 Python 的*按位逻辑运算符* `&`、`|`、`^` 和 `~` 来实现。与标准算术运算符一样，NumPy 将这些运算符重载为 ufunc，它们对（通常是布尔）数组进行逐元素操作。

例如，我们可以这样处理这类复合问题：

```
np.sum((rainfall_mm > 10) & (rainfall_mm < 20))
```

```
16
```

所以我们看到有 16 天的降雨量在 10 到 20 毫米之间。

这里的括号很重要——由于运算符优先级规则，如果去掉括号，该表达式将按如下方式求值，这会导致错误：

```
rainfall_mm > (10 & rainfall_mm) < 20
```

让我们演示一个更复杂的表达式：使用德摩根定律，我们可以用不同的方式计算相同的结果：

```
np.sum(~( (rainfall_mm <= 10) | (rainfall_mm >= 20) ))
```

```
16
```

在数组上组合比较运算符和布尔运算符可以实现各种高效的逻辑运算。

下表总结了按位布尔运算符及其等效的 ufunc：

> ```
> 运算符 | 等效的 ufunc || 运算符 | 等效的 ufunc |
> ```

|————-|——————-||————-|——————-| |`&` |`np.bitwise_and` ||| |`np.bitwise_or` | |`^` |`np.bitwise_xor` ||`~` |`np.bitwise_not` |

使用这些工具，我们可能开始回答关于天气数据的问题。以下是一些结合掩码和聚合可以计算的结果示例：

```
print("Number days without rain:  ", np.sum(rainfall_mm == 0))
print("Number days with rain:     ", np.sum(rainfall_mm != 0))
print("Days with more than 10 mm: ", np.sum(rainfall_mm > 10))
print("Rainy days with < 5 mm:    ", np.sum((rainfall_mm > 0) &
                                            (rainfall_mm < 5)))
```

```
Number days without rain:   221
Number days with rain:      144
Days with more than 10 mm:  34
Rainy days with < 5 mm:     83
```

### 布尔数组作为掩码

在上一节中，我们研究了直接在布尔数组上计算的聚合。一种更强大的模式是使用布尔数组作为掩码，以选择数据本身的特定子集。回到我们之前的 `x` 数组，假设我们想要一个数组中所有小于，比如说，5 的值的数组：

```
x
```

```
array([[9, 4, 0, 3],
       [8, 6, 3, 1],
       [3, 7, 4, 0]])
```

我们可以很容易地获得此条件的布尔数组，正如我们已经看到的：

```
x < 5
```

```
array([[False,  True,  True,  True],
       [False, False,  True,  True],
       [ True, False,  True,  True]])
```

现在要从数组中*选择*这些值，我们可以简单地在这个布尔数组上进行索引；这被称为*掩码*操作：

```
x[x < 5]
```

```
array([4, 0, 3, 3, 1, 3, 4, 0])
```

返回的是一个一维数组，其中填充了所有满足此条件的值；换句话说，所有在掩码数组为 `True` 的位置上的值。

然后我们可以自由地对这些值进行我们想要的操作。例如，我们可以计算西雅图降雨数据的一些相关统计信息：

```
# 构建所有雨天的掩码
rainy = (rainfall_mm > 0)

# 构建所有夏季天的掩码（6 月 21 日是第 172 天）
days = np.arange(365)
summer = (days > 172) & (days < 262)

print("Median precip on rainy days in 2015 (mm):   ",
      np.median(rainfall_mm[rainy]))
print("Median precip on summer days in 2015 (mm):  ",
      np.median(rainfall_mm[summer]))
print("Maximum precip on summer days in 2015 (mm): ",
      np.max(rainfall_mm[summer]))
print("Median precip on non-summer rainy days (mm):",
      np.median(rainfall_mm[rainy & ~summer]))
```

```
Median precip on rainy days in 2015 (mm):    3.8
Median precip on summer days in 2015 (mm):   0.0
Maximum precip on summer days in 2015 (mm):  32.5
Median precip on non-summer rainy days (mm): 4.1
```

通过结合布尔运算、掩码操作和聚合，我们可以非常快速地为我们的数据集回答这类问题。

### 旁注：使用关键字 and/or 与运算符 &/|

一个常见的困惑点是关键字 `and` 和 `or` 与运算符 `&` 和 `|` 之间的区别。什么时候使用其中一个而不是另一个？

区别在于：`and` 和 `or` 衡量的是*整个对象*的真假，而 `&` 和 `|` 指的是*每个对象内的位*。

当你使用 `and` 或 `or` 时，相当于要求 Python 将对象视为一个单一的布尔实体。在 Python 中，所有非零整数都将评估为 True。因此：

```
bool(42), bool(0)
```

```
(True, False)
```

```
bool(42 and 0)
```

```
False
```

```
bool(42 or 0)
```

```
True
```

当你在整数上使用 `&` 和 `|` 时，表达式对元素的位进行操作，将 *and* 或 *or* 应用于组成数字的各个位：

```
bin(42)
```

```
'0b101010'
```

```
bin(59)
```

```
'0b111011'
```

```
bin(42 & 59)
```

```
'0b101010'
```

```
bin(42 | 59)
```

```
'0b111011'
```

请注意，二进制表示的对应位按顺序进行比较以产生结果。

当你在 NumPy 中有一个布尔值数组时，这可以被认为是一个位串，其中 `1 = True`，`0 = False`，`&` 和 `|` 的结果与上述类似：

```
A = np.array([1, 0, 1, 0, 1, 0], dtype=bool)
B = np.array([1, 1, 1, 0, 1, 1], dtype=bool)
A | B
```

```
array([ True,  True,  True, False,  True,  True])
```

在这些数组上使用 `or` 将尝试评估整个数组对象的真假，这不是一个明确定义的值：

```
A or B
```




```
ValueError: The truth value of an array with more than one element is
> ambiguous.
a.any() or a.all()
```

同样地，当对给定数组进行布尔表达式运算时，你应该使用 `|` 或 `&`，而不是 `or` 或 `and`：

```
x = np.arange(10)
(x > 4) & (x < 8)
```

```
array([False, False, False, False, False,  True,  True,  True, False,
       False])
```

尝试评估整个数组的真值或假值将导致与我们之前看到的相同的 `ValueError`：

```
(x > 4) and (x < 8)
```

```
ValueError: The truth value of an array with more than one element is
> ambiguous.
a.any() or a.all()
```

所以请记住这一点：`and` 和 `or` 对整个对象执行单次布尔评估，而 `&` 和 `|` 对对象的内容（各个位或字节）执行多次布尔评估。对于布尔型 NumPy 数组，后者几乎总是所需的操作。

## 花式索引

在前面的章节中，我们看到了如何使用简单索引（例如 `arr[0]`）、切片（例如 `arr[:5]`）和布尔掩码（例如 `arr[arr > 0]`）来访问和修改数组的部分内容。在本节中，我们将探讨另一种数组索引方式，称为 *花式* 或 *向量化* 索引，其中我们传递索引数组来代替单个标量。这使我们能够非常快速地访问和修改数组值的复杂子集。

### 探索花式索引

花式索引在概念上很简单：它意味着传递一个索引数组来一次访问多个数组元素。例如，考虑以下数组：

```
import numpy as np
rng = np.random.default_rng(seed=1701)

x = rng.integers(100, size=10)
print(x)
```

```
[90 40  9 30 80 67 39 15 33 79]
```

假设我们想访问三个不同的元素。我们可以这样做：

```
[x[3], x[7], x[2]]
```

```
[30, 15, 9]
```

或者，我们可以传递一个索引列表或数组来获得相同的结果：

```
ind = [3, 7, 4]
x[ind]
```

```
array([30, 15, 80])
```

当使用索引数组时，结果的形状反映的是 *索引数组* 的形状，而不是 *被索引数组* 的形状：

```
ind = np.array([[3, 7],
                [4, 5]])
x[ind]
```

```
array([[30, 15],
       [80, 67]])
```

花式索引也适用于多维。考虑以下数组：

```
X = np.arange(12).reshape((3, 4))
X
```

```
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])
```

与标准索引一样，第一个索引指的是行，第二个指的是列：

```
row = np.array([0, 1, 2])
col = np.array([2, 1, 3])
X[row, col]
```

```
array([ 2,  5, 11])
```

请注意，结果中的第一个值是 `X[0, 2]`，第二个是 `X[1, 1]`，第三个是 `X[2, 3]`。花式索引中的索引配对遵循在 "数组计算：广播" 中提到的所有广播规则。因此，例如，如果我们在索引中组合一个列向量和一个行向量，我们会得到一个二维结果：

```
X[row[:, np.newaxis], col]
```

```
array([[ 2,  1,  3],
       [ 6,  5,  7],
       [10,  9, 11]])
```

在这里，每个行值都与每个列向量匹配，正如我们在算术运算的广播中看到的那样。例如：

```
row[:, np.newaxis] * col
```

```
array([[0, 0, 0],
       [2, 1, 3],
       [4, 2, 6]])
```

在花式索引中，始终重要的是要记住，返回值反映的是 *索引的广播形状*，而不是被索引数组的形状。

### 组合索引

为了实现更强大的操作，花式索引可以与我们见过的其他索引方案组合使用：

```
print(X)
```

```
[[ 0  1  2  3]
 [ 4  5  6  7]
 [ 8  9 10 11]]
```

我们可以组合花式索引和简单索引：

```
X[2, [2, 0, 1]]
```

```
array([10,  8,  9])
```

我们也可以将花式索引与切片组合：

```
X[1:, [2, 0, 1]]
```

```
array([[ 6,  4,  5],
       [10,  8,  9]])
```

我们还可以将花式索引与掩码组合：

```
mask = np.array([True, False, True, False])
X[row[:, np.newaxis], mask]
```

```
array([[ 0,  2],
       [ 4,  6],
       [ 8, 10]])
```

所有这些索引选项的组合，为高效访问和修改数组值提供了一套非常灵活的操作。

### 示例：选择随机点

花式索引的一个常见用途是从矩阵中选择行的子集。例如，我们可能有一个 *N* 乘 *D* 的矩阵，表示 *D* 维空间中的 *N* 个点，例如以下从二维正态分布中抽取的点：

```
mean = [0, 0]
cov = [[1, 2],
       [2, 5]]
X = rng.multivariate_normal(mean, cov, 100)
X.shape
```

```
(100, 2)
```

使用我们将在 [待补充链接] 中讨论的绘图工具，我们可以将这些点可视化为散点图：

```
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')

plt.scatter(X[:, 0], X[:, 1]);
```

![output 31 0](img/output_31_0.png)

###### 图 2-6\. 正态分布点

让我们使用花式索引来选择 20 个随机点。我们将首先选择 20 个不重复的随机索引，然后使用这些索引来选择原始数组的一部分：

```
indices = np.random.choice(X.shape[0], 20, replace=False)
indices
```

```
array([82, 84, 10, 55, 14, 33,  4, 16, 34, 92, 99, 64,  8, 76, 68, 18, 59,
       80, 87, 90])
```

```
selection = X[indices]  # 这里使用了花式索引
selection.shape
```

```
(20, 2)
```

现在，为了查看选择了哪些点，让我们在选定的点的位置上叠加绘制大圆圈：

```
plt.scatter(X[:, 0], X[:, 1], alpha=0.3)
plt.scatter(selection[:, 0], selection[:, 1],
            facecolor='none', edgecolor='black', s=200);
```

![output 36 0](img/output_36_0.png)

###### 图 2-7\. 点中的随机选择

这种策略通常用于快速划分数据集，这在统计模型验证的训练/测试分割（见 [待补充链接]）以及回答统计问题的抽样方法中经常需要。

### 使用花式索引修改值

正如花式索引可用于访问数组的部分内容一样，它也可用于修改数组的部分内容。例如，假设我们有一个索引数组，并希望将数组中对应的项设置为某个值：

```
x = np.arange(10)
i = np.array([2, 1, 8, 4])
x[i] = 99
print(x)
```

```
[ 0 99 99  3 99  5  6  7 99  9]
```

我们可以使用任何赋值类型的运算符来实现这一点。例如：

```
x[i] -= 10
print(x)
```

```
[ 0 89 89  3 89  5  6  7 89  9]
```

但是请注意，这些操作中的重复索引可能导致一些潜在的意外结果。考虑以下情况：

```
x = np.zeros(10)
x[[0, 0]] = [4, 6]
print(x)
```

```
[6\. 0\. 0\. 0\. 0\. 0\. 0\. 0\. 0\. 0.]
```

4 去哪里了？此操作的结果是首先赋值 `x[0] = 4`，然后赋值 `x[0] = 6`。当然，结果是 `x[0]` 包含值 6。

这很合理，但考虑这个操作：

```
i = [2, 3, 3, 4, 4, 4]
x[i] += 1
x
```

```
array([6., 0., 1., 1., 1., 0., 0., 0., 0., 0.])
```

你可能期望 `x[3]` 包含值 2，`x[4]` 包含值 3，因为这是每个索引重复的次数。为什么不是这样呢？从概念上讲，这是因为 `x[i] += 1` 是 `x[i] = x[i] + 1` 的简写。`x[i] + 1` 被计算，然后结果被赋值给 x 中的索引。考虑到这一点，多次发生的不是增量操作，而是赋值操作，这导致了相当不直观的结果。

那么，如果你想要另一种行为，即操作被重复执行呢？为此，你可以使用 ufunc 的 `at()` 方法并执行以下操作：

```
x = np.zeros(10)
np.add.at(x, i, 1)
print(x)
```

```
[0\. 0\. 1\. 2\. 3\. 0\. 0\. 0\. 0\. 0.]
```



`at()` 方法在指定索引（此处为 `i`）处，就地应用给定的运算符和指定的值（此处为 1）。另一个精神上类似的方法是 ufunc 的 `reduceat()` 方法，你可以在 NumPy 文档中阅读相关内容。

### 示例：数据分箱

你可以利用这些想法来高效地对数据进行分箱，从而手动创建直方图。例如，假设我们有 1,000 个值，并希望快速找出它们落在哪个箱（bin）的范围内。我们可以使用 `ufunc.at` 来计算，如下所示：

```python
rng = np.random.default_rng(seed=1701)
x = rng.normal(size=100)

# compute a histogram by hand
bins = np.linspace(-5, 5, 20)
counts = np.zeros_like(bins)

# find the appropriate bin for each x
i = np.searchsorted(bins, x)

# add 1 to each of these bins
np.add.at(counts, i, 1)
```

现在，`counts` 反映了每个箱内的点数——换句话说，这是一个直方图：

```python
# plot the results
plt.plot(bins, counts, drawstyle='steps');
```

[[0207-fancy-indexing_files_in_output_52_0]] .手动计算的直方图 image::02.07-Fancy-Indexing_files/output_52_0.png[]

当然，每次想绘制直方图都这样做是愚蠢的。这就是为什么 Matplotlib 提供了 `plt.hist()` 例程，它用一行代码就能完成同样的工作：

```python
plt.hist(x, bins, histtype='step');
```

这个函数将创建一个与这里看到的几乎相同的图。为了计算分箱，`matplotlib` 使用了 `np.histogram` 函数，它执行的计算与我们之前所做的非常相似。让我们在这里比较一下两者：

```python
print(f"NumPy histogram ({len(x)} points):")
%timeit counts, edges = np.histogram(x, bins)

print(f"Custom histogram ({len(x)} points):")
%timeit np.add.at(counts, np.searchsorted(bins, x), 1)
```

```
NumPy histogram (100 points):
33.8 µs ± 311 ns per loop (mean ± std. dev. of 7 runs, 10000 loops each)
Custom histogram (100 points):
17.6 µs ± 113 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
```

我们自己的一行算法比 NumPy 中优化过的算法快两倍！怎么会这样？如果你深入研究 `np.histogram` 的源代码（你可以在 IPython 中输入 `np.histogram??` 来查看），你会发现它比我们所做的简单搜索和计数要复杂得多；这是因为 NumPy 的算法更灵活，特别是当数据点数量变大时，它被设计为具有更好的性能：

```python
x = rng.normal(size=1000000)
print(f"NumPy histogram ({len(x)} points):")
%timeit counts, edges = np.histogram(x, bins)

print(f"Custom histogram ({len(x)} points):")
%timeit np.add.at(counts, np.searchsorted(bins, x), 1)
```

```
NumPy histogram (1000000 points):
84.4 ms ± 2.82 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
Custom histogram (1000000 points):
128 ms ± 2.04 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

这个比较表明，算法效率几乎从来不是一个简单的问题。对大数据集高效的算法并不总是小数据集的最佳选择，反之亦然（参见 02.08-Sorting.ipynb#Aside:-Big-O-Notation[Big-O 表示法]）。但是，自己编写这个算法的优势在于，理解了这些基本方法后，你可以使用这些构建块来扩展它，以实现一些非常有趣的自定义行为。在数据密集型应用中高效使用 Python 的一个关键，是了解像 `np.histogram` 这样的通用便捷例程以及它们何时适用，同时也要知道在需要更具体的行为时如何利用底层功能。

## 数组排序

到目前为止，我们主要关注的是使用 NumPy 访问和操作数组数据的工具。本节涵盖了与 NumPy 数组中值排序相关的算法。这些算法是计算机科学入门课程中的热门话题：如果你上过这类课程，你可能曾做过关于*插入排序*、*选择排序*、*归并排序*、*快速排序*、*冒泡排序*等等的梦（或者，根据你的性情，是噩梦）。所有这些都是完成类似任务的方法：对列表或数组中的值进行排序。

例如，一个简单的*选择排序*会反复从列表中找到最小值，并进行交换，直到列表排序完成。我们只需几行 Python 代码就能实现它：

```python
import numpy as np

def selection_sort(x):
    for i in range(len(x)):
        swap = i + np.argmin(x[i:])
        (x[i], x[swap]) = (x[swap], x[i])
    return x
```

```python
x = np.array([2, 1, 4, 3, 5])
selection_sort(x)
```

```
array([1, 2, 3, 4, 5])
```

正如任何计算机科学专业一年级学生都会告诉你的，选择排序因其简单性而有用，但对于较大的数组来说，它太慢了，不实用。对于一个包含 *N* 个值的列表，它需要 *N* 次循环，每次循环大约进行 *N* 次比较来找到要交换的值。用通常用来描述这些算法的“大 O”表示法（参见 #Aside:-Big-O-Notation[Big-O 表示法]）来说，选择排序平均是 𝒪[*N*²]：如果你将列表中的项目数量加倍，执行时间将增加大约四倍。

然而，即使是选择排序，也比我一直以来最喜欢的排序算法——*Bogosort*（混乱排序）——要好得多：

```python
def bogosort(x):
    while np.any(x[:-1] > x[1:]):
        np.random.shuffle(x)
    return x
```

```python
x = np.array([2, 1, 4, 3, 5])
bogosort(x)
```

```
array([1, 2, 3, 4, 5])
```

这种愚蠢的排序方法完全依赖于纯粹的运气：它反复对数组进行随机洗牌，直到结果碰巧是有序的。其平均缩放复杂度为 𝒪[*N* × *N*!]（即 *N* 乘以 *N* 的阶乘），这显然——永远不应该用于任何实际计算。

幸运的是，Python 包含内置的排序算法，它们比刚才展示的两种简单算法*高效得多*。我们将首先看看 Python 的内置函数，然后看看 NumPy 中包含的、为 NumPy 数组优化的例程。

### NumPy 中的快速排序：`np.sort` 和 `np.argsort`

虽然 Python 有内置的 `sort` 和 `sorted` 函数来处理列表，但我们不会在这里讨论它们，因为 NumPy 的 `np.sort` 函数对于我们的目的来说更高效、更有用。默认情况下，`np.sort` 使用 𝒪[*N*log *N*] 的*快速排序*算法，但*归并排序*和*堆排序*也可用。对于大多数应用，默认的快速排序绰绰有余。

要返回数组的排序版本而不修改输入，你可以使用 `np.sort`：

```python
x = np.array([2, 1, 4, 3, 5])
np.sort(x)
```

```
array([1, 2, 3, 4, 5])
```

如果你更喜欢就地排序数组，可以改用数组的 `sort` 方法：

```python
x.sort()
print(x)
```

```
[1 2 3 4 5]
```

一个相关的函数是 `argsort`，它返回的是排序后元素的*索引*：

```python
x = np.array([2, 1, 4, 3, 5])
i = np.argsort(x)
print(i)
```

```
[1 0 3 2 4]
```

这个结果的第一个元素给出了最小元素的索引，第二个值给出了第二小元素的索引，依此类推。如果需要，这些索引随后可以（通过花式索引）用来构建排序后的数组：

```python
x[i]
```

```
array([1, 2, 3, 4, 5])
```

#### 沿行或列排序

NumPy 排序算法的一个有用特性是能够使用 `axis` 参数沿多维数组的特定行或列进行排序。例如：

```python
rng = np.random.default_rng(seed=42)
X = rng.integers(0, 10, (4, 6))
print(X)
```

```
[[0 7 6 4 4 8]
 [0 6 2 0 5 9]
 [7 7 7 7 5 1]
 [8 4 5 3 1 9]]
```

```python
# sort each column of X
np.sort(X, axis=0)
```

```
array([[0, 4, 2, 0, 1, 1],
       [0, 6, 5, 3, 4, 8],
       [7, 7, 6, 4, 5, 9],
       [8, 7, 7, 7, 5, 9]])
```

```python
# sort each row of X
np.sort(X, axis=1)
```

```
array([[0, 4, 4, 6, 7, 8],
       [0, 0, 2, 5, 6, 9],
       [1, 5, 7, 7, 7, 7],
       [1, 3, 4, 5, 8, 9]])
```



请记住，这种方法将每一行或每一列视为独立的数组，行或列值之间的任何关系都将丢失！

### 部分排序：分区

有时我们并不关心对整个数组进行排序，而只是想找到数组中最小的 *k* 个值。NumPy 在 `np.partition` 函数中提供了此功能。`np.partition` 接受一个数组和一个数字 *K*；结果是一个新数组，其中最小的 *K* 个值位于分区的左侧，其余值位于右侧，顺序任意：

```python
x = np.array([7, 2, 3, 1, 6, 5, 4])
np.partition(x, 3)
```

```
array([2, 1, 3, 4, 6, 5, 7])
```

请注意，结果数组中的前三个值是数组中最小的三个值，其余数组位置包含剩余值。在两个分区内部，元素的顺序是任意的。

类似于排序，我们可以沿多维数组的任意轴进行分区：

```python
np.partition(X, 2, axis=1)
```

```
array([[0, 4, 4, 7, 6, 8],
       [0, 0, 2, 6, 5, 9],
       [1, 5, 7, 7, 7, 7],
       [1, 3, 4, 5, 8, 9]])
```

结果是一个数组，其中每行的前两个槽位包含该行的最小值，其余值填充剩余槽位。

最后，正如存在计算排序索引的 `np.argsort` 一样，也存在计算分区索引的 `np.argpartition`。我们将在下一节中看到它的实际应用。

### 示例：k-近邻算法

让我们快速看看如何使用这个 `argsort` 函数沿多个轴来找到一组点中每个点的最近邻。我们将从在二维平面上创建 10 个随机点开始。按照标准惯例，我们将它们排列成一个 10 × 2 的数组：

```python
X = rng.random((10, 2))
```

为了了解这些点的样子，让我们快速绘制一个散点图：

```python
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')
plt.scatter(X[:, 0], X[:, 1], s=100);
```

![output 30 0](img/output_30_0.png)

###### 图 2-8\. k-近邻示例中的点可视化

现在我们将计算每对点之间的距离。回想一下，两点之间的平方距离是每个维度上差值的平方和；使用 NumPy 提供的高效广播（"数组计算：广播"）和聚合（"聚合：最小值、最大值及中间所有值"）例程，我们可以用一行代码计算平方距离矩阵：

```python
dist_sq = np.sum((X[:, np.newaxis] - X[np.newaxis, :]) ** 2, axis=-1)
```

这个操作包含了很多内容，如果你不熟悉 NumPy 的广播规则，可能会有点困惑。当你遇到这样的代码时，将其分解为各个步骤会很有用：

```python
# 对于每一对点，计算它们坐标之间的差异
differences = X[:, np.newaxis] - X[np.newaxis, :]
differences.shape
```

```
(10, 10, 2)
```

```python
# 对坐标差异求平方
sq_differences = differences ** 2
sq_differences.shape
```

```
(10, 10, 2)
```

```python
# 对坐标差异求和以得到平方距离
dist_sq = sq_differences.sum(-1)
dist_sq.shape
```

```
(10, 10)
```

作为对我们逻辑的快速检查，我们应该看到这个矩阵的对角线（即每个点到其自身的距离集合）全部为零：

```python
dist_sq.diagonal()
```

```
array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0.])
```

有了成对的平方距离，我们现在可以使用 `np.argsort` 沿每一行进行排序。最左边的列将给出最近邻的索引：

```python
nearest = np.argsort(dist_sq, axis=1)
print(nearest)
```

```
[[0 9 3 5 4 8 1 6 2 7]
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

请注意，第一列按顺序给出了数字 0 到 9：这是因为每个点最近的邻居是其自身，正如我们所预期的那样。

通过在这里使用完整排序，我们实际上做了比需要更多的工作。如果我们只对最近的 *k* 个邻居感兴趣，我们只需要对每一行进行分区，使得最小的 *k* + 1 个平方距离排在前面，更大的距离填充数组的剩余位置。我们可以使用 `np.argpartition` 函数来完成：

```python
K = 2
nearest_partition = np.argpartition(dist_sq, K + 1, axis=1)
```

为了可视化这个邻居网络，让我们快速绘制这些点以及从每个点到其两个最近邻的连接线：

```python
plt.scatter(X[:, 0], X[:, 1], s=100)

# 从每个点向其两个最近邻绘制线条
K = 2

for i in range(X.shape[0]):
    for j in nearest_partition[i, :K+1]:
        # 绘制从 X[i] 到 X[j] 的线
        # 使用一些 zip 技巧来实现：
        plt.plot(*zip(X[j], X[i]), color='black')
```

![output 44 0](img/output_44_0.png)

###### 图 2-9\. 每个点的邻居可视化

图中的每个点都有线条连接到其两个最近邻。乍一看，有些点有超过两条线从它们延伸出来可能显得奇怪：这是因为如果点 A 是点 B 的两个最近邻之一，这并不一定意味着点 B 是点 A 的两个最近邻之一。

尽管这种方法的广播和逐行排序可能看起来不如编写循环那么直接，但事实证明这是在 Python 中操作此类数据的一种非常高效的方式。你可能会想通过手动循环遍历数据并单独对每组邻居进行排序来执行相同类型的操作，但这几乎肯定会导致比我们使用的向量化版本更慢的算法。这种方法的美妙之处在于它以一种与输入数据大小无关的方式编写：我们可以同样轻松地计算 100 个或 1,000,000 个点在任何数量维度上的邻居，代码看起来都是一样的。

最后，我要指出，当进行非常大的最近邻搜索时，存在基于树和/或近似的算法，其扩展性可以达到 𝒪[*N*log *N*] 或更好，而不是暴力算法的 𝒪[*N*²]。其中一个例子是 KD-Tree，[在 Scikit-learn 中实现](http://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KDTree.html)。

### 附注：大 O 表示法

大 O 表示法是一种描述算法所需操作数量如何随输入规模增长而扩展的方法。正确使用它需要深入计算机科学理论领域，并仔细区分它与相关的小 o 表示法、大-*θ* 表示法、大-*Ω* 表示法，以及可能的许多混合变体。虽然这些区别增加了关于算法扩展性陈述的精确性，但在计算机科学理论考试和迂腐的博客评论者之外，你很少会在实践中看到这样的区别。在数据科学领域更常见的是对大 O 表示法的一种不那么严格的使用：作为算法扩展性的一般（即使不精确）描述。在此向理论家和迂腐者致歉，这将是我们在本书中使用的解释。



大 O 表示法，在这种宽泛的意义上，告诉你随着数据量的增加，你的算法将花费多少时间。如果你有一个`𝒪[N]`（读作“*N*阶”）算法，处理长度为`N=1,000`的列表需要 1 秒，那么你应该预计处理长度为`N=5,000`的列表大约需要 5 秒。如果你有一个`𝒪[N²]`（读作“*N*平方阶”）算法，处理`N=1000`需要 1 秒，那么你应该预计处理`N=5,000`大约需要 25 秒。

就我们的目的而言，`N`通常表示数据集大小的某个方面（点的数量、维度的数量等）。当试图分析数十亿或数万亿个样本时，`𝒪[N]`和`𝒪[N²]`之间的差异可能决定你分析的成败！

请注意，大 O 表示法本身并不告诉你计算的实际挂钟时间，而只告诉你随着`N`变化时的缩放情况。通常，例如，`𝒪[N]`算法被认为比`𝒪[N²]`算法具有更好的缩放性，这是有充分理由的。但特别是对于小数据集，具有更好缩放性的算法可能并不更快。例如，在一个给定的问题中，`𝒪[N²]`算法可能需要 0.01 秒，而一个“更好”的`𝒪[N]`算法可能需要 1 秒。然而，将`N`扩大 1000 倍，`𝒪[N]`算法将胜出。

## 结构化数据：NumPy 的结构化数组

虽然我们的数据通常可以由同质值数组很好地表示，但有时情况并非如此。本节演示 NumPy 的*结构化数组*和*记录数组*的使用，它们为复合、异构数据提供了高效的存储。虽然这里展示的模式对于简单操作很有用，但像这样的场景通常适合使用 Pandas `Dataframe`，我们将在[待添加链接]中探讨。

```python
import numpy as np
```

假设我们有关于若干人的几类数据（比如，姓名、年龄和体重），我们希望将这些值存储起来以在 Python 程序中使用。可以将它们存储在三个单独的数组中：

```python
name = ['Alice', 'Bob', 'Cathy', 'Doug']
age = [25, 45, 37, 19]
weight = [55.0, 85.5, 68.0, 61.5]
```

但这有点笨拙。这里没有任何东西告诉我们这三个数组是相关的；NumPy 的结构化数组允许我们更自然地做到这一点，使用单个结构来存储所有这些数据。

回想一下，我们之前使用这样的表达式创建了一个简单数组：

```python
x = np.zeros(4, dtype=int)
```

我们可以类似地使用复合数据类型规范创建一个结构化数组：

```python
### 为结构化数组使用复合数据类型
data = np.zeros(4, dtype={'names':('name', 'age', 'weight'),
                          'formats':('U10', 'i4', 'f8')})
print(data.dtype)
```

```
[('name', '<U10'), ('age', '<i4'), ('weight', '<f8')]
```

这里`'U10'`翻译为“最大长度为 10 的 Unicode 字符串”，`'i4'`翻译为“4 字节（即 32 位）整数”，`'f8'`翻译为“8 字节（即 64 位）浮点数”。我们将在下一节讨论这些类型代码的其他选项。

现在我们已经创建了一个空的容器数组，我们可以用我们的值列表填充数组：

```python
data['name'] = name
data['age'] = age
data['weight'] = weight
print(data)
```

```
[('Alice', 25, 55. ) ('Bob', 45, 85.5) ('Cathy', 37, 68. )
 ('Doug', 19, 61.5)]
```

正如我们所希望的，数据现在方便地排列在一个结构化数组中。

结构化数组的便利之处在于，你现在可以通过索引或名称来引用值：

```python
# 获取所有姓名
data['name']
```

```
array(['Alice', 'Bob', 'Cathy', 'Doug'], dtype='<U10')
```

```python
# 获取第一行数据
data[0]
```

```
('Alice', 25, 55.)
```

```python
# 从最后一行获取姓名
data[-1]['name']
```

```
'Doug'
```

使用布尔掩码，这甚至允许你进行一些更复杂的操作，例如按年龄过滤：

```python
# 获取年龄在 30 岁以下的姓名
data[data['age'] < 30]['name']
```

```
array(['Alice', 'Doug'], dtype='<U10')
```

如果你想进行比这些更复杂的操作，你可能应该考虑 Pandas 包，这将在下一章介绍。正如我们将看到的，Pandas 提供了一个`Dataframe`对象，这是一个建立在 NumPy 数组之上的结构，它提供了各种有用的数据操作功能，类似于我们在这里展示的内容，以及更多更多。

### 探索结构化数组的创建

结构化数组数据类型可以通过多种方式指定。之前，我们看到了字典方法：

```python
np.dtype({'names':('name', 'age', 'weight'),
          'formats':('U10', 'i4', 'f8')})
```

```
dtype([('name', '<U10'), ('age', '<i4'), ('weight', '<f8')])
```

为了清晰起见，数值类型可以使用 Python 类型或 NumPy `dtype`来指定：

```python
np.dtype({'names':('name', 'age', 'weight'),
          'formats':((np.str_, 10), int, np.float32)})
```

```
dtype([('name', '<U10'), ('age', '<i8'), ('weight', '<f4')])
```

复合类型也可以指定为元组列表：

```python
np.dtype([('name', 'S10'), ('age', 'i4'), ('weight', 'f8')])
```

```
dtype([('name', 'S10'), ('age', '<i4'), ('weight', '<f8')])
```

如果类型名称对你不重要，你可以只在逗号分隔的字符串中指定类型：

```python
np.dtype('S10,i4,f8')
```

```
dtype([('f0', 'S10'), ('f1', '<i4'), ('f2', '<f8')])
```

缩短的字符串格式代码可能不是立即直观的，但它们建立在简单的原则之上。第一个（可选）字符是`<`或`>`，分别表示“小端序”或“大端序”，并指定了有效位的排序约定。下一个字符指定数据类型：字符、字节、整数、浮点数等（见下表）。最后一个或多个字符表示对象的大小（以字节为单位）。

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

### 更高级的复合类型

可以定义更高级的复合类型。例如，你可以创建一个类型，其中每个元素包含一个值数组或矩阵。这里，我们将创建一个数据类型，其`mat`组件由一个 3×3 浮点矩阵组成：

```python
tp = np.dtype([('id', 'i8'), ('mat', 'f8', (3, 3))])
X = np.zeros(1, dtype=tp)
print(X[0])
print(X['mat'][0])
```

```
(0, [[0., 0., 0.], [0., 0., 0.], [0., 0., 0.]])
[[0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]]
```

现在`X`数组中的每个元素都由一个`id`和一个 3×3 矩阵组成。为什么你会使用这个而不是简单的多维数组，或者可能是 Python 字典？一个原因是这个 NumPy `dtype`直接映射到 C 结构定义，因此包含数组内容的缓冲区可以在适当编写的 C 程序中直接访问。如果你发现自己正在编写一个用于操作结构化数据的遗留 C 或 Fortran 库的 Python 接口，结构化数组可以提供一个强大的接口。

### RecordArrays：结构化数组的变体

NumPy 还提供了`np.recarray`类，它与刚才描述的结构化数组几乎相同，但有一个额外的功能：字段可以作为属性而不是字典键来访问。回想一下，我们之前通过编写来访问年龄：

```python
data['age']
```

```
array([25, 45, 37, 19], dtype=int32)
```

如果我们改为将数据视为记录数组，我们可以用更少的按键来访问它：

```python
data_rec = data.view(np.recarray)
data_rec.age
```



```
array([25, 45, 37, 19], dtype=int32)
```

缺点在于，对于记录数组，即使使用相同的语法，访问字段时也会有一些额外的开销：

```
%timeit data['age']
%timeit data_rec['age']
%timeit data_rec.age
```

```
121 ns ± 1.4 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
2.41 µs ± 15.7 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
3.98 µs ± 20.5 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
```

更便捷的表示法是否值得这点（轻微的）开销，将取决于你自己的应用场景。

### 接下来是 Pandas

本节关于结构化数组和记录数组的内容特意放在本章末尾，因为它能很好地引出我们将要介绍的下一个包：Pandas 包。了解这里讨论的结构化数组在某些情况下很有用，特别是当你使用 NumPy 数组映射到 C、Fortran 或其他语言的二进制数据格式时。对于日常的结构化数据使用，Pasdas 包是更好的选择，我们将在接下来的章节中深入讨论它。

# 关于作者

**Jake VanderPlas** 是 Google Research 的一名软件工程师，从事支持数据密集型研究的工具开发。他维护着一个技术博客 *Pythonic Perambulations*，分享与统计学、开源软件和 Python 科学计算相关的教程和观点。他创建并开发用于数据密集型科学的 Python 工具，包括 Scikit-Learn、SciPy、AstroPy、Altair、JAX 等众多包。他积极参与更广泛的数据科学社区，在数据科学领域的各种会议上开发并演讲关于科学计算主题的报告和教程。
