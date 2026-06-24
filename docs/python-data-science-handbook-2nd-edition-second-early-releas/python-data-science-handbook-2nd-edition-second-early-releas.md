

# O'REILLY

# 第2版

# Python数据科学手册

数据处理必备工具

![](img/35dfe77dc27e9ce6009e9c204a349fe5_0_0.png)

早期发布
原始未编辑

Jake VanderPlas

# Python数据科学手册

第2版

数据处理必备工具

> 通过早期发布的电子书，您可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——从而在这些书籍正式发布之前很久就能利用这些技术。

## Jake VanderPlas

# Python数据科学手册

作者：Jake VanderPlas

版权所有 © 2022 Jake VanderPlas。保留所有权利。

印刷于美国。

由O’Reilly Media, Inc.出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly书籍可用于教育、商业或销售推广用途。大多数书籍也提供在线版本（[http://oreilly.com](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938或*corporate@oreilly.com*。

收购编辑：Jessica Haberman

开发编辑：Jill Leonard

制作编辑：Daniel Elfanbaum

内页设计师：David Futato

封面设计师：Karen Montgomery

插画师：Kate Dullea

2022年12月：第二版

## 早期发布修订历史

- 2022-01-18：首次发布
- 2022-03-29：第二次发布

发布详情请参见[http://oreilly.com/catalog/errata.csp?isbn=9781098121228](http://oreilly.com/catalog/errata.csp?isbn=9781098121228)。

O’Reilly标志是O’Reilly Media, Inc.的注册商标。*Python数据科学手册*、封面图像及相关商业外观是O’Reilly Media, Inc.的商标。

本书中表达的观点是作者的观点，不代表出版商的观点。虽然出版商和作者已尽最大努力确保本书中包含的信息和说明准确无误，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本书而造成的损害的责任。使用本书中包含的信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权的约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-12116-7

[LSI]

# 前言

> **给早期发布读者的说明**

通过早期发布的电子书，您可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——从而在这些书籍正式发布之前很久就能利用这些技术。

如果您对我们如何改进本书的内容和/或示例有意见，或者您在本章中发现缺失的材料，请联系编辑[jleonard@oreilly.com](mailto:jleonard@oreilly.com)。

## 什么是数据科学？

这是一本关于使用Python进行数据科学的书，这立即引出了一个问题：什么是*数据科学*？这是一个出奇难以定义的概念，尤其是考虑到这个术语已经变得如此普遍。直言不讳的批评者曾以各种方式贬低这个术语，认为它是一个多余的标签（毕竟，哪门科学不涉及数据？）或者是一个简单的流行词，只是为了给简历增色并吸引过度热情的技术招聘人员的注意。

在我看来，这些批评忽略了一些重要的东西。数据科学，尽管其充满炒作的外表，或许是我们对跨学科技能的最佳标签，这些技能在工业和学术界的许多应用中正变得越来越重要。这种跨学科的特性是关键：在我看来，数据科学现有的最佳定义由Drew Conway的数据科学维恩图阐释，该图于2010年9月首次发表在他的博客上：

![](img/35dfe77dc27e9ce6009e9c204a349fe5_5_0.png)

图 P-1. Drew Conway的数据科学维恩图

（来源：Drew Conway。经许可使用。）

虽然一些交叉标签有点戏谑，但这个图捕捉到了我认为人们说“数据科学”时所指的本质：它从根本上说是一门*跨学科*的学科。数据科学包含三个不同且重叠的领域：*统计学家*的技能，他们知道如何建模和总结数据集（这些数据集正变得越来越大）；*计算机科学家*的技能，他们能够设计和使用算法来高效地存储、处理和可视化这些数据；以及*领域专业知识*——我们可能认为是某个学科的“经典”训练——这对于提出正确的问题并将答案置于上下文中都是必要的。

考虑到这一点，我鼓励您不要将数据科学视为一个需要学习的新知识领域，而是将其视为一套可以在您当前专业领域内应用的新技能。无论您是在报告选举结果、预测股票回报、优化在线广告点击、识别显微镜照片中的微生物、寻找新的天体类别，还是在任何其他领域处理数据，本书的目标都是让您能够就您选择的主题领域提出并回答新的问题。

## 这本书适合谁？

在我在华盛顿大学以及各种以技术为重点的会议和聚会上的教学中，我听到的最常见问题之一是：“我应该如何学习Python？”提问者通常是具有技术思维的学生、开发者或研究人员，通常已经具备编写代码和使用计算及数值工具的扎实背景。这些人大多不是想学习Python本身，而是想学习这门语言，目的是将其用作数据密集型和计算科学的工具。虽然网上有大量针对这类受众的视频、博客文章和教程，但我长期以来一直对这个问题缺乏一个单一的好答案感到沮丧；这就是本书的灵感来源。

本书并非旨在作为Python或一般编程的入门；我假设读者熟悉Python语言，包括定义函数、赋值变量、调用对象方法、控制程序流程以及其他基本任务。相反，它旨在帮助Python用户学习使用Python的数据科学栈——如IPython、NumPy、Pandas、Matplotlib、Scikit-Learn等库及相关工具——来有效地存储、操作和从数据中获取洞察。

## 为什么选择Python？

在过去的几十年里，Python已经成为科学计算任务的一流工具，包括大型数据集的分析和可视化。这对Python语言的早期支持者来说可能是个惊喜：语言本身并非专门针对数据分析或科学计算而设计。Python在数据科学中的有用性主要源于庞大而活跃的第三方包生态系统：*NumPy*用于操作基于同质数组的数据，*Pandas*用于操作异构和带标签的数据，*SciPy*用于常见的科学计算任务，*Matplotlib*用于出版级可视化，*IPython*用于交互式执行和共享代码，*Scikit-Learn*用于机器学习，以及后续页面中将提到的许多其他工具。

如果您正在寻找Python语言本身的指南，我建议您参考本书的姊妹项目“Python语言快速之旅”（https://github.com/jakevdp/WhirlwindTourOfPython）。这份简短的报告提供了Python语言基本功能的概览，面向已经熟悉一种或多种其他编程语言的数据科学家。

## 本书大纲

本书的每一章都专注于一个特定的包或工具，它们共同构成了Python数据科学故事的基础部分。

1. IPython和Jupyter：这些包提供了许多使用Python的数据科学家工作的计算环境。
2. NumPy：该库提供了`ndarray`，用于在Python中高效存储和操作密集数据数组。
3. Pandas：该库提供了`DataFrame`，用于在Python中高效存储和操作带标签/列式数据。
4. Matplotlib：该库提供了在Python中进行灵活范围数据可视化的能力。
5. Scikit-Learn：该库提供了最重要且成熟的机器学习算法的高效且简洁的Python实现。

PyData世界当然远不止这五个包，并且每天都在增长。考虑到这一点，我尽一切努力在本书中提供对其他有趣工作、项目和包的引用，这些都在推动Python所能实现的边界。尽管如此，这五个包目前仍然是Python数据科学领域许多工作的基础，即使生态系统在其周围继续发展，我预计它们仍将保持重要地位。

## 使用代码示例

补充材料（代码示例、图表等）可在 http://github.com/jakevdp/PythonDataScienceHandbook/ 下载。本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在自己的程序和文档中使用它。除非你复制了大量代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码片段的程序不需要许可。销售或分发包含O'Reilly书籍示例的CD-ROM则需要许可。通过引用本书和示例代码来回答问题不需要许可。将本书中大量示例代码整合到你的产品文档中则需要许可。

我们感谢但不强制要求署名。署名通常包括书名、作者、出版社和ISBN。例如：

*示例 P-1.*

**Python数据科学手册** 作者：Jake VanderPlas (O'Reilly)。版权所有 2016 Jake VanderPlas, 978-1-491-91205-8。

如果你认为你对代码示例的使用超出了合理使用范围或上述许可范围，请随时通过 permissions@oreilly.com 联系我们。

## 安装注意事项

安装Python及支持科学计算的库套件非常简单。本节将概述设置计算机时的一些注意事项。

虽然安装Python有多种方法，但我建议在数据科学中使用的是Anaconda发行版，它在Windows、Linux或Mac OS X上的工作方式类似。Anaconda发行版有两种形式：

- **Miniconda** 提供Python解释器本身，以及一个名为`conda`的命令行工具，它作为一个面向Python包的跨平台包管理器，其精神类似于Linux用户可能熟悉的apt或yum工具。
- **Anaconda** 包含Python和conda，此外还捆绑了一套其他预装的、面向科学计算的包。由于这个捆绑包的大小，预计安装将占用数GB的磁盘空间。

Anaconda中包含的任何包也可以手动安装在Miniconda之上；因此，我建议从Miniconda开始。

要开始，请下载并安装Miniconda包——确保选择Python 3版本——然后安装本书中使用的核心包：

```
[~]$ conda install numpy pandas scikit-learn matplotlib seaborn jupyter
```

在整本书中，我们还将使用Python科学生态系统中其他更专业的工具；安装通常就像输入**conda install packagename**一样简单。有关conda的更多信息，包括有关创建和使用conda环境（我*强烈*推荐）的信息，请参阅[conda的在线文档](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html)。

# 第1章 IPython：超越普通Python

> ### 给早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第1章。你可以在[GitHub](https://github.com)上找到初步的代码和笔记本文件。

如果你对我们如何改进本书的内容和/或示例有意见，或者你注意到本章中有缺失的材料，请联系编辑 [jleonard@oreilly.com](mailto:jleonard@oreilly.com)。

Python的开发环境有很多选择，我经常被问到我自己工作中使用哪一个。我的回答有时会让人惊讶：我偏好的环境是[IPython](https://ipython.org)加上一个文本编辑器（在我的情况下，根据心情选择Emacs或VSCode）。IPython（*交互式Python*的缩写）由Fernando Perez于2001年作为增强型Python解释器启动，此后已发展成为一个旨在提供Perez所说的“研究计算整个生命周期的工具”的项目。如果Python是我们数据科学任务的引擎，你可以将IPython视为交互式控制面板。

除了作为Python的有用交互式接口外，IPython还为语言提供了许多有用的语法补充；我们将在这里介绍其中最有用的部分。此外，IPython与[Jupyter项目](https://jupyter.org)紧密相连，该项目提供了一个基于浏览器的笔记本，对开发、协作、共享甚至发布数据科学结果非常有用。IPython笔记本实际上是更广泛的Jupyter笔记本结构的一个特例，该结构涵盖了Julia、R和其他编程语言的笔记本。作为笔记本格式有用性的一个例子，看看你正在阅读的页面就足够了：本书的整个手稿都是作为一组IPython笔记本编写的。

IPython是关于有效地使用Python进行交互式科学和数据密集型计算。本章将首先介绍一些对数据科学实践有用的IPython功能，特别关注它在Python标准功能之外提供的语法。接下来，我们将更深入地介绍一些更有用的“魔法命令”，这些命令可以加速创建和使用数据科学代码的常见任务。最后，我们将介绍笔记本的一些功能，这些功能使其在理解数据和共享结果方面非常有用。

## Shell还是笔记本？

本章我们将讨论使用IPython的两种主要方式：IPython shell和IPython notebook。本章的大部分内容与两者都相关，示例将根据最方便的方式在两者之间切换。在仅与其中一种相关的少数部分中，我们将明确说明这一点。在我们开始之前，先说说如何启动IPython shell和IPython notebook。

## 启动IPython Shell

本章，像本书的大部分内容一样，不是设计来被动吸收的。我建议你在阅读时，跟随并尝试我们介绍的工具和语法：通过这样做建立的肌肉记忆将比仅仅阅读它有用得多。首先通过在命令行输入**ipython**来启动IPython解释器；或者，如果你安装了像Anaconda或EPD这样的发行版，可能会有一个特定于你系统的启动器（我们将在“IPython中的帮助和文档”中更全面地讨论这一点）。

一旦你这样做，你应该会看到类似以下的提示符：

```
Python 3.9.2 (v3.9.2:1a79785e3e, Feb 19 2021, 09:06:10)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.21.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]:
```

有了这个，你就可以开始跟随了。

## 启动Jupyter Notebook

Jupyter notebook是IPython shell的基于浏览器的图形界面，并在其基础上构建了丰富的动态显示功能。除了执行Python/IPython语句外，笔记本还允许用户包含格式化文本、静态和动态可视化、数学方程、JavaScript小部件等等。此外，这些文档可以保存为其他人可以在自己的系统上打开并执行代码的方式。

虽然IPython notebook是通过你的Web浏览器窗口查看和编辑的，但它必须连接到一个正在运行的Python进程才能执行代码。这个进程（称为“内核”）可以通过在系统shell中运行以下命令来启动：

```
$ jupyter lab
```

此命令将启动一个本地Web服务器，你的浏览器将可以看到它。它会立即输出一个日志，显示它正在做什么；该日志将如下所示：

```
$ jupyter lab
[ServerApp] Serving notebooks from local directory:
/Users/jakevdp/PythonDataScienceHandbook
[ServerApp] Jupyter Server 1.4.1 is running at:
```

执行该命令后，你的默认浏览器应会自动打开并导航至列出的本地URL；具体地址取决于你的系统。若浏览器未自动打开，你可以手动打开窗口并输入此地址（本例中为 `http://localhost:8888/lab/`）。

## IPython 中的帮助与文档

如果你只打算阅读本章的某一节，请阅读本节：我认为此处讨论的工具是 IPython 对我日常工作流程最具变革性的贡献。

当一位精通技术的人被要求帮助朋友、家人或同事解决计算机问题时，大多数情况下，这与其说是知道答案，不如说是知道如何快速找到未知答案。在数据科学领域也是如此：可搜索的网络资源，如在线文档、邮件列表讨论串和 StackOverflow 答案，包含了丰富的信息，即使（尤其是？）是你之前曾搜索过的话题。成为一名高效的数据科学实践者，与其说是记住每种可能情况应使用的工具或命令，不如说是学会如何有效地找到你不知道的信息，无论是通过网络搜索引擎还是其他方式。

IPython/Jupyter 最有用的功能之一，就是缩短用户与能帮助他们高效工作的文档和搜索之间的差距。虽然网络搜索在回答复杂问题时仍有一席之地，但仅通过 IPython 就能找到大量惊人的信息。以下是一些 IPython 能通过几次按键帮助回答的问题示例：

-   如何调用此函数？它有哪些参数和选项？
-   这个 Python 对象的源代码是什么样的？
-   我导入的这个包里有什么？这个对象有哪些属性或方法？

在此，我们将讨论 IPython 用于快速访问这些信息的工具，即用于探索文档的 `?` 字符、用于探索源代码的 `??` 字符，以及用于自动补全的 Tab 键。

### 使用 ? 访问文档

Python 语言及其数据科学生态系统在设计时就考虑到了用户，其中很大一部分就是文档的访问。每个 Python 对象都包含一个指向字符串的引用，称为 *文档字符串*，在大多数情况下，它会包含该对象的简要摘要及其使用方法。Python 有一个内置的 `help()` 函数，可以访问此信息并打印结果。例如，要查看内置 `len` 函数的文档，你可以执行以下操作：

```
In [1]: help(len)
Help on built-in function len in module builtins:

len(obj, /)
    Return the number of items in a container.
```

根据你的解释器，此信息可能以内联文本形式显示，或在某个单独的弹出窗口中显示。
由于查找对象的帮助信息如此常见且有用，IPython 引入了 `?` 字符作为访问此文档和其他相关信息的简写：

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

If no argument is given, the constructor creates a new empty
list.
The argument must be an iterable if specified.
```

重要的是，这甚至适用于你创建的函数或其他对象！这里我们将定义一个带有文档字符串的小函数：

```
In [6]: def square(a):
   ...:     """Return the square of a."""
   ...:     return a ** 2
   ...:
```

请注意，要为我们的函数创建文档字符串，我们只需在第一行放置一个字符串字面量。因为文档字符串通常是多行的，按照惯例，我们使用 Python 的三引号表示法来编写多行字符串。
现在我们将使用 `?` 标记来查找此文档字符串：

```
In [7]: square?
Signature: square(a)
Docstring: Return the square of a.
File:      <ipython-input-6>
Type:      function
```

通过文档字符串快速访问文档，是你应该养成始终为编写的代码添加此类内联文档习惯的原因之一！

### 使用 ?? 访问源代码

因为 Python 语言非常易于阅读，通常可以通过阅读你感兴趣对象的源代码来获得更深层次的理解。IPython 提供了一个使用双问号（??）访问源代码的快捷方式：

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

如果你经常使用这个，你会注意到有时 ?? 后缀不显示任何源代码：这通常是因为所讨论的对象不是用 Python 实现的，而是用 C 或其他编译扩展语言实现的。如果是这种情况，?? 后缀给出的输出与 ? 后缀相同。你会发现许多 Python 的内置对象和类型都是如此，例如上面的 `len`：

```
In [9]: len??
Signature: len(obj, /)
Docstring: Return the number of items in a container.
Type:      builtin_function_or_method
```

使用 ? 和/或 ?? 提供了一个强大而快捷的接口，用于查找任何 Python 函数或模块的功能信息。

### 使用 Tab 补全探索模块

IPython 的另一个有用接口是使用 Tab 键进行自动补全和探索对象、模块和命名空间的内容。在接下来的示例中，我们将使用 `<TAB>` 来表示何时应按下 Tab 键。

#### 对象内容的 Tab 补全

每个 Python 对象都有各种与之关联的属性和方法。就像之前讨论的 `help` 函数一样，Python 有一个内置的 `dir` 函数可以返回这些内容的列表，但 Tab 补全接口在实践中更容易使用。要查看对象所有可用属性的列表，你可以输入对象名称，后跟一个句点（.）字符和 Tab 键：

```
In [10]: L.<TAB>
        append() count    insert  reverse
        clear    extend   pop     sort
        copy     index    remove
```

要缩小列表范围，你可以输入名称的首字符或几个字符，Tab 键将找到匹配的属性和方法：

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

虽然 Python 没有严格强制区分公共/外部属性和私有/内部属性，但按照惯例，使用前导下划线来表示此类方法。为了清晰起见，这些私有方法和特殊方法默认情况下会从列表中省略，但可以通过显式输入下划线来列出它们：

```
In [10]: L._<TAB>
        __add__          __delattr__      __eq__
        __class__        __delitem__      __format__()
        __class_getitem__() __dir__()     __ge__
        >
        __contains__     __doc__          __getattribute__
```

为简洁起见，我们只显示了输出的前几列。其中大部分是 Python 的特殊双下划线方法（通常昵称为“dunder”方法）。

#### 导入时的 Tab 补全

Tab 补全在从包导入对象时也很有用。这里我们将用它来查找 `itertools` 包中所有以 `co` 开头的可能导入：

```
In [10]: from itertools import co<TAB>
        combinations()          compress()
        combinations_with_replacement() count()
```

同样，你可以使用 Tab 补全来查看你的系统上有哪些可用的导入（这将根据你的 Python 会话可见的第三方脚本和模块而变化）：

```
In [10]: import <TAB>
        abc                 anyio
        activate_this       appdirs
        aifc                appnope
        >
        antigravity         argon2

In [10]: import h<TAB>
        hashlib html
        heapq   http
        hmac
```

## 超越制表符补全：通配符匹配

如果你知道要查找的对象或属性的前几个字符，制表符补全会很有用，但如果你想匹配单词中间或末尾的字符，它就帮不上什么忙了。针对这种用例，IPython 提供了一种使用 `*` 字符进行名称通配符匹配的方法。

例如，我们可以用它来列出命名空间中所有以 `Warning` 结尾的对象：

```
In [10]: *Warning?
BytesWarning              RuntimeWarning
DeprecationWarning        SyntaxWarning
FutureWarning             UnicodeWarning
ImportWarning             UserWarning
PendingDeprecationWarning Warning
ResourceWarning
```

请注意，`*` 字符匹配任何字符串，包括空字符串。类似地，假设我们正在寻找一个名称中包含 `find` 这个词的字符串方法。我们可以这样搜索：

```
In [11]: str.*find*?
str.find
str.rfind
```

我发现这种灵活的通配符搜索在熟悉一个新包或重新认识一个熟悉的包时，对于查找特定命令非常有用。

## IPython Shell 中的键盘快捷键

如果你在电脑上花费任何时间，你可能已经在工作流程中发现了键盘快捷键的用处。最熟悉的可能是用于在各种程序和系统中复制和粘贴的 Cmd-C 和 Cmd-V（或 Ctrl-C 和 Ctrl-V）。高级用户往往更进一步：像 Emacs、Vim 等流行的文本编辑器通过复杂的按键组合为用户提供了令人难以置信的各种操作。

IPython shell 没有做到这一步，但它确实提供了许多键盘快捷键，以便在输入命令时快速导航。这些快捷键实际上并非由 IPython 本身提供，而是通过其依赖的 GNU Readline 库提供的：因此，以下一些快捷键可能因你的系统配置而异。此外，虽然其中一些快捷键在基于浏览器的 notebook 中确实有效，但本节主要讨论的是 IPython shell 中的快捷键。

一旦你习惯了这些快捷键，它们对于在不将手从“主”键盘位置移开的情况下快速执行某些命令非常有用。如果你是 Emacs 用户或有使用 Linux 风格 shell 的经验，以下内容会非常熟悉。我们将这些快捷键分为几类：*导航快捷键*、*文本输入快捷键*、*命令历史快捷键*和*杂项快捷键*。

### 导航快捷键

虽然使用左右箭头键在行中前后移动是显而易见的，但还有其他选项不需要将手从“主”键盘位置移开：

| 按键 | 操作 |
| :--- | :--- |
| `Ctrl-a` | 将光标移动到行首 |
| `Ctrl-e` | 将光标移动到行尾 |
| `Ctrl-b` 或左箭头键 | 将光标向后移动一个字符 |
| `Ctrl-f` 或右箭头键 | 将光标向前移动一个字符 |

### 文本输入快捷键

虽然每个人都熟悉使用退格键删除前一个字符，但够到该键通常需要一些轻微的手指动作，而且它一次只能删除一个字符。在 IPython 中，有几个快捷键可以删除你正在输入的文本的某些部分。其中最直接有用的是删除整行文本的命令。如果你发现自己使用 `Ctrl-b` 和 `Ctrl-d` 的组合而不是伸手去按退格键来删除前一个字符，那么你就知道这些快捷键已经成为第二天性了！

| 按键 | 操作 |
| :--- | :--- |
| 退格键 | 删除行中的前一个字符 |
| `Ctrl-d` | 删除行中的下一个字符 |
| `Ctrl-k` | 剪切从光标到行尾的文本 |
| `Ctrl-u` | 剪切从行首到光标的文本 |
| `Ctrl-y` | 粘贴（即恢复）之前剪切的文本 |
| `Ctrl-t` | 转置（即交换）前两个字符 |

### 命令历史快捷键

也许这里讨论的最有影响力的快捷键是 IPython 提供的用于导航命令历史的快捷键。这个命令历史超出了你当前的 IPython 会话：你的整个命令历史都存储在你的 IPython 配置目录中的一个 SQLite 数据库中。访问这些历史记录最直接的方法是使用上下箭头键逐步浏览历史记录，但也有其他选项：

| 按键 | 操作 |
| :--- | :--- |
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

在任何时候，你都可以添加更多字符来细化搜索，或者再次按 `Ctrl-r` 以进一步搜索匹配查询的另一个命令。如果你在上一节中跟着操作了，再按两次 `Ctrl-r` 会得到：

```
In [1]:
(reverse-i-search)`sqa': def square(a):
    """Return the square of a"""
    return a ** 2
```

一旦找到你要找的命令，按回车键，搜索就会结束。然后我们可以使用检索到的命令，并继续我们的会话：

```
In [1]: def square(a):
    """Return the square of a"""
    return a ** 2

In [2]: square(2)
Out[2]: 4
```

请注意，`Ctrl-p`/`Ctrl-n` 或上下箭头键也可以用来搜索历史记录，但只能匹配行首的字符。也就是说，如果你输入 **def** 然后按 `Ctrl-p`，它会找到你历史记录中以字符 `def` 开头的最近命令（如果有的话）。

### 杂项快捷键

最后，还有一些不属于上述任何类别的杂项快捷键，但了解它们仍然很有用：

| 按键 | 操作 |
| :--- | :--- |
| `Ctrl-l` | 清除终端屏幕 |
| `Ctrl-c` | 中断当前的 Python 命令 |
| `Ctrl-d` | 退出 IPython 会话 |

特别是 `Ctrl-c`，当你无意中启动了一个运行时间很长的任务时会很有用。

虽然这里讨论的一些快捷键起初可能看起来有点繁琐，但通过练习它们很快就会变得自动化。一旦你形成了肌肉记忆，我甚至怀疑你会希望它们在其他环境中也能使用。

## IPython 魔术命令

前两节展示了 IPython 如何让你高效且交互式地使用和探索 Python。在这里，我们将开始讨论 IPython 在正常 Python 语法之上添加的一些增强功能。这些在 IPython 中被称为 *魔术命令*，并以 `%` 字符为前缀。这些魔术命令旨在简洁地解决标准数据分析中的各种常见问题。魔术命令有两种类型：*行魔术命令*，由单个 `%` 前缀表示，对单行输入进行操作；以及*单元格魔术命令*，由双 `%%` 前缀表示，对多行输入进行操作。我们将在本节中演示和讨论几个简短的例子，并在本章后面更详细地讨论几个有用的魔术命令。

### 粘贴代码块：%paste 和 %cpaste

在 IPython 解释器中工作时，一个常见的陷阱是粘贴多行代码块可能会导致意外错误，尤其是在涉及缩进和解释器标记时。一个常见的情况是你在网站上找到一些示例代码，想将其粘贴到你的解释器中。考虑以下简单函数：

```
>>> def donothing(x):
...     return x
```

代码的格式与它在 Python 解释器中出现的格式相同，如果你直接将其复制并粘贴到旧版本的 IPython 中，你会得到一个错误：

## 运行外部代码：%run

随着你开始编写更复杂的代码，你可能会发现自己既在IPython中进行交互式探索，又在文本编辑器中存储想要重用的代码。与其在新窗口中运行这些代码，不如在IPython会话中直接运行它们，这会方便得多。这可以通过 `%run` 魔术命令来实现。

例如，假设你创建了一个名为 `myscript.py` 的文件，内容如下：

```
#
# file: myscript.py

def square(x):
    """square a number"""
    return x ** 2

for N in range(1, 4):
    print(f"{N} squared is {square(N)}")
```

你可以从IPython会话中这样执行它：

```
In [6]: %run myscript.py
1 squared is 1
2 squared is 4
3 squared is 9
```

请注意，在运行此脚本后，其中定义的任何函数都可在你的IPython会话中使用：

```
In [7]: square(5)
Out[7]: 25
```

有几种选项可以微调代码的运行方式；你可以通过在IPython解释器中输入 `%run?` 来查看文档。

## 计时代码执行：%timeit

另一个有用的魔术函数示例是 `%timeit`，它会自动确定紧随其后的单行Python语句的执行时间。例如，我们可能想检查列表推导式的性能：

```
In [8]: %timeit L = [n ** 2 for n in range(1000)]
430 µs ± 3.21 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

`%timeit` 的好处在于，对于短命令，它会自动执行多次运行以获得更稳健的结果。对于多行语句，添加第二个 `%` 符号会将其转换为单元格魔术，可以处理多行输入。例如，以下是使用 `for` 循环的等效构造：

```
In [9]: %%timeit
   ...: L = []
   ...: for n in range(1000):
   ...:     L.append(n ** 2)
   ...:
484 µs ± 5.67 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

我们可以立即看到，在这种情况下，列表推导式比等效的 `for` 循环构造快约10%。我们将在“分析和计时代码”中探讨 `%timeit` 以及其他计时和分析代码的方法。

## 获取魔术函数的帮助：?、%magic 和 %lsmagic

与普通Python函数一样，IPython魔术函数也有文档字符串，这些有用的文档可以通过标准方式访问。因此，例如，要阅读 `%timeit` 魔术的文档，只需输入：

```
In [10]: %timeit?
```

其他函数的文档可以类似地访问。要获取可用魔术函数的一般描述（包括一些示例），你可以输入：

```
In [11]: %magic
```

要快速获取所有可用魔术函数的简单列表，请输入：

```
In [12]: %lsmagic
```

最后，我要提一下，如果你愿意，定义自己的魔术函数是相当简单的。我们不会在这里讨论，但如果你感兴趣，请参阅“更多IPython资源”中列出的参考文献。

## 输入和输出历史

之前我们看到，IPython shell允许你使用向上和向下箭头键（或等效的Ctrl-p/Ctrl-n快捷键）访问先前的命令。此外，在shell和notebook中，IPython都提供了多种方式来获取先前命令的输出以及命令本身的字符串版本。我们将在这里探讨这些。

### IPython的In和Out对象

到现在，我想你已经熟悉了IPython使用的 `In [1]:/Out[1]:` 风格的提示符。但事实证明，这些不仅仅是漂亮的装饰：它们为你提供了如何在当前会话中访问先前输入和输出的线索。想象你启动一个如下所示的会话：

```
In [1]: import math

In [2]: math.sin(2)
Out[2]: 0.9092974268256817

In [3]: math.cos(2)
Out[3]: -0.4161468365471424
```

我们导入了内置的 `math` 包，然后计算了数字2的正弦和余弦。这些输入和输出在shell中以 `In/Out` 标签显示，但不仅如此——IPython实际上创建了一些名为 `In` 和 `Out` 的Python变量，它们会自动更新以反映此历史记录：

```
In [4]: In
Out[4]: ['', 'import math', 'math.sin(2)', 'math.cos(2)', 'In']

In [5]: Out
Out[5]:
{2: 0.9092974268256817,
 3: -0.4161468365471424,
 4: ['', 'import math', 'math.sin(2)', 'math.cos(2)', 'In',
 'Out']}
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

请注意，并非所有操作都有输出：例如，`import` 语句和 `print` 语句不会影响输出。后者可能令人惊讶，但如果你考虑到 `print` 是一个返回 `None` 的函数，这就说得通了；为简洁起见，任何返回 `None` 的命令都不会添加到 `Out` 中。

这在你想与过去的结果交互时会很有用。例如，让我们使用先前计算的结果检查 `sin(2) ** 2` 和 `cos(2) ** 2` 的和：

```
In [8]: Out[2] ** 2 + Out[3] ** 2
Out[8]: 1.0
```

结果是 `1.0`，正如我们从著名的三角恒等式中所预期的那样。在这种情况下，使用这些先前的结果可能不是必需的，但如果你执行了一个非常昂贵的计算并想重用结果，它会变得非常方便！

### 下划线快捷方式和先前输出

标准Python shell只包含一个访问先前输出的简单快捷方式；变量 `_`（即单个下划线）会用先前的输出保持更新；这在IPython中也适用：

```
In [9]: print(_)
.0
```

但IPython更进一步——你可以使用双下划线访问倒数第二个输出，使用三下划线访问倒数第三个输出（跳过任何没有输出的命令）：

```
In [10]: print(__)
-0.4161468365471424

In [11]: print(___)
.9092974268256817
```

IPython到此为止：超过三个下划线开始变得有点难数，此时按行号引用输出更容易。
然而，还有一个快捷方式我们应该提到——`Out[X]` 的简写是 `_X`（即单个下划线后跟行号）：

```
In [12]: Out[2]
Out[12]: 0.9092974268256817

In [13]: _2
Out[13]: 0.9092974268256817
```

### 抑制输出

有时你可能希望抑制语句的输出（这在我们将要探讨的绘图命令中可能最常见）。或者你正在执行的命令产生了一个你不想存储在输出历史记录中的结果，也许是为了在其他引用被移除时可以将其释放。抑制命令输出的最简单方法是在行尾添加分号：

```
In [14]: math.sin(2) + math.cos(2);
```

结果被静默计算，输出既不显示在屏幕上，也不存储在 `Out` 字典中：

```
In [15]: 14 in Out
Out[15]: False
```

### 相关魔术命令

要一次访问一批先前的输入，`%history` 魔术命令非常有用。以下是如何打印前四个输入：

```
In [16]: %history -n 1-3
1: import math
2: math.sin(2)
3: math.cos(2)
```

通常，你可以输入 `%history?` 来获取更多信息和可用选项的描述。其他类似的魔法命令包括 `%rerun`（它将重新执行部分命令历史记录）和 `%save`（它将部分命令历史记录保存到文件）。如需更多信息，我建议使用“IPython 中的帮助与文档”一节中讨论的 ? 帮助功能来探索这些命令。

## IPython 与 Shell 命令

在使用标准 Python 解释器进行交互式工作时，一个令人沮丧的地方是需要在多个窗口之间切换以访问 Python 工具和系统命令行工具。IPython 弥合了这一差距，并为你提供了一种直接在 IPython 终端内执行 shell 命令的语法。魔法发生在感叹号处：出现在一行中 `!` 之后的任何内容都不会由 Python 内核执行，而是由系统命令行执行。

以下内容假设你使用的是类 Unix 系统，例如 Linux 或 Mac OSX。接下来的一些示例在 Windows 上会失败，因为 Windows 默认使用不同类型的 shell，但如果你使用 *Windows Subsystem for Linux*，这里的示例应该能正确运行。如果你不熟悉 shell 命令，我建议你查阅由优秀的 Software Carpentry Foundation 整理的 [Shell 教程](https://software-carpentry.org/)。

### Shell 简介

关于使用 shell/终端/命令行的完整介绍远超本章范围，但为了不熟悉的人，我们将在此提供一个快速介绍。Shell 是一种与计算机进行文本交互的方式。自 1980 年代中期微软和苹果推出其现在无处不在的图形操作系统的早期版本以来，大多数计算机用户通过熟悉的菜单点击和拖放操作与操作系统进行交互。但操作系统在这些图形用户界面出现之前就已存在，并且主要通过文本输入序列进行控制：在提示符处，用户会输入命令，计算机就会执行用户告诉它的操作。这些早期的提示符系统是大多数数据科学家今天仍在使用的 shell 和终端的前身。

不熟悉 shell 的人可能会问，既然许多结果可以通过简单地点击图标和菜单来完成，为什么还要费心使用它。shell 用户可能会用另一个问题来回答：既然可以通过打字更轻松地完成事情，为什么还要费力去寻找图标和点击菜单呢？虽然这听起来像是典型的技术偏好僵局，但当超越基本任务时，很快就会清楚 shell 提供了对高级任务的更多控制，尽管学习曲线可能令人生畏。

举个例子，这是一个 Linux/OSX shell 会话的示例，用户在其中探索、创建和修改系统上的目录和文件（`osx:~ $` 是提示符，`$` 符号之后的所有内容都是输入的命令；以 `#` 开头的文本仅作为描述，而不是你实际会输入的内容）：

```
osx:~ $ echo "hello world"           # echo 类似于 Python 的 print 函数
hello world

osx:~ $ pwd                           # pwd = 打印工作目录
/home/jake                            # 这是我们当前所在的“路径”

osx:~ $ ls                            # ls = 列出工作目录内容
notebooks  projects

osx:~ $ cd projects/                  # cd = 更改目录

osx:projects $ pwd
/home/jake/projects

osx:projects $ ls
datasci_book  mpld3  myproject.txt
```

```
osx:projects $ mkdir myproject          # mkdir = 创建新目录
osx:projects $ cd myproject/
osx:myproject $ mv ../myproject.txt ./  # mv = 移动文件。这里我们将文件
                                        # myproject.txt 从上一级目录
                                        # (../) 移动到当前目录 (./)
osx:myproject $ ls
myproject.txt
```

请注意，所有这些只是通过输入命令而不是点击图标和菜单来执行熟悉操作（导航目录结构、创建目录、移动文件等）的一种紧凑方式。只需几个命令（`pwd`、`ls`、`cd`、`mkdir` 和 `cp`），你就可以完成许多最常见的文件操作。只有当你超越这些基础知识时，shell 方法才会变得真正强大。

### IPython 中的 Shell 命令

任何标准的 shell 命令都可以通过在前面加上 `!` 字符直接在 IPython 中使用。例如，`ls`、`pwd` 和 `echo` 命令可以如下运行：

```
In [1]: !ls
myproject.txt

In [2]: !pwd
/home/jake/projects/myproject

In [3]: !echo "printing from the shell"
printing from the shell
```

### 与 Shell 传递值

Shell 命令不仅可以从 IPython 中调用，还可以与 IPython 命名空间进行交互。例如，你可以使用赋值运算符将任何 shell 命令的输出保存到 Python 列表中：

```
In [4]: contents = !ls

In [5]: print(contents)
['myproject.txt']

In [6]: directory = !pwd

In [7]: print(directory)
['/Users/jakevdp/notebooks/tmp/myproject']
```

这些结果不是作为列表返回的，而是作为 IPython 中定义的一种特殊的 shell 返回类型：

```
In [8]: type(directory)
IPython.utils.text.SList
```

这看起来和行为都很像 Python 列表，但具有额外的功能，例如 `grep` 和 `fields` 方法，以及 `s`、`n` 和 `p` 属性，允许你以方便的方式搜索、过滤和显示结果。有关这些的更多信息，你可以使用 IPython 的内置帮助功能。

另一个方向的通信——将 Python 变量传递到 shell 中——可以使用 `{varname}` 语法实现：

```
In [9]: message = "hello from Python"

In [10]: !echo {message}
hello from Python
```

花括号中包含变量名，该变量名在 shell 命令中会被变量的内容替换。

### 与 Shell 相关的魔法命令

如果你尝试使用 IPython 的 shell 命令一段时间，你可能会注意到你无法使用 `!cd` 来导航文件系统：

```
In [11]: !pwd
/home/jake/projects/myproject

In [12]: !cd ..

In [13]: !pwd
/home/jake/projects/myproject
```

原因是 notebook 中的 shell 命令是在一个临时子 shell 中执行的，该子 shell 不会在命令之间保持状态。如果你想以更持久的方式更改工作目录，可以使用 `%cd` 魔法命令：

```
In [14]: %cd ..
/home/jake/projects
```

事实上，默认情况下，你甚至可以不使用 % 号来使用它：

```
In [15]: cd myproject
/home/jake/projects/myproject
```

这被称为自动魔法功能，而无需显式 % 即可执行此类命令的能力可以通过 %automagic 魔法函数进行切换。

除了 %cd，其他可用的类似 shell 的魔法函数包括 %cat、%cp、%env、%ls、%man、%mkdir、%more、%mv、%pwd、%rm 和 %rmdir，如果 automagic 开启，其中任何一个都可以不使用 % 号。这使得你几乎可以将 IPython 提示符视为普通 shell：

```
In [16]: mkdir tmp

In [17]: ls
myproject.txt  tmp/

In [18]: cp myproject.txt tmp/

In [19]: ls tmp
myproject.txt

In [20]: rm -r tmp
```

从与 Python 会话相同的终端窗口中访问 shell，使你能够更自然地在工作流中结合 Python 和 shell，减少上下文切换。

## 错误与调试

代码开发和数据分析总是需要一些试错，IPython 包含简化此过程的工具。本节将简要介绍一些控制 Python 异常报告的选项，然后探索调试代码错误的工具。

### 控制异常：%xmode

大多数时候，当 Python 脚本失败时，它会引发一个异常。当解释器遇到这些异常之一时，有关错误原因的信息可以在回溯中找到，回溯可以从 Python 内部访问。使用 `%xmode` 魔法函数，IPython 允许你控制异常引发时打印的信息量。考虑以下代码：

```
def func1(a, b):
    return a / b

def func2(x):
    a = x
    b = x - 1
    return func1(a, b)

func2(1)

ZeroDivisionError: division by zero
```

调用 func2 会导致错误，阅读打印的回溯可以让我们确切地看到发生了什么。在默认模式下，此回溯包含几行，显示导致错误的每个步骤的上下文。使用 `%xmode`magic 函数（*Exception mode* 的简称），我们可以更改打印的信息。

`%xmode` 接受一个参数，即模式，有三种可能：`Plain`、`Context` 和 `Verbose`。默认是 `Context`，输出如前所示。`Plain` 更紧凑，提供的信息较少：

```python
%xmode Plain

Exception reporting mode: Plain

func2(1)

ZeroDivisionError: division by zero
```

`Verbose` 模式会添加一些额外信息，包括任何被调用函数的参数：

```python
%xmode Verbose

Exception reporting mode: Verbose

func2(1)

ZeroDivisionError: division by zero
```

这些额外信息有助于缩小异常发生的原因范围。那么为什么不一直使用 `Verbose` 模式呢？随着代码变得复杂，这种回溯信息可能会变得极其冗长。根据具体情况，有时 `Plain` 或 `Context` 模式的简洁性更易于处理。

### 调试：当阅读回溯信息不够时

Python 用于交互式调试的标准工具是 `pdb`，即 Python 调试器。这个调试器允许用户逐行执行代码，以查看可能导致更复杂错误的原因。IPython 增强版是 `ipdb`，即 IPython 调试器。

启动和使用这两个调试器的方法有很多；我们不会在这里全面介绍。请参阅这两个工具的在线文档以了解更多信息。

在 IPython 中，调试最方便的接口可能是 `%debug` magic 命令。如果你在遇到异常后调用它，它会自动在异常点打开一个交互式调试提示符。`ipdb` 提示符允许你探索当前的栈状态、探索可用的变量，甚至运行 Python 命令！

让我们查看最近的异常，然后执行一些基本任务——打印 `a` 和 `b` 的值，并输入 `quit` 退出调试会话：

```
%debug

> <ipython-input-1-d849e34d61fb>(2)func1()
    1 def func1(a, b):

2 return a / b 3
ipdb> print(a) 1 ipdb> print(b) 0 ipdb> quit
```

交互式调试器允许的功能远不止这些——我们甚至可以在栈中上下移动，并探索那里的变量值：

```python
%debug

<ipython-input-1-d849e34d61fb>(2)func1() 1 def func1(a, b):

> 2     return a / b
    3
```

```
ipdb> up
> <ipython-input-1-d849e34d61fb>(7) func2()
    5     a = x
    6     b = x - 1

7 return func1(a, b)
ipdb> print(x) 1 ipdb> up > <ipython-input-6-b2e110f6fc8f>(1)<module>()

> 1 func2(1)

ipdb> down
> <ipython-input-1-d849e34d61fb>(7) func2()
    5     a = x
    6     b = x - 1

7 return func1(a, b)
ipdb> quit
```

这使你能够快速找出不仅是什么导致了错误，还有哪些函数调用导致了错误。

如果你希望调试器在每次引发异常时自动启动，可以使用 `%pdb` magic 函数来开启这种自动行为：

```python
%xmode Plain %pdb on func2(1)

Exception reporting mode: Plain Automatic pdb calling has been turned ON
ZeroDivisionError: division by zero > <ipython-input-1-d849e34d61fb>
(2)func1() 1 def func1(a, b):

> 2     return a / b
    3

ipdb> print(b)
0
ipdb> quit
```

最后，如果你有一个脚本想从头开始以交互模式运行，可以使用命令 `%run -d` 运行它，并使用 `next` 命令逐行交互式地执行代码。

### 调试命令部分列表

交互式调试可用的命令比我们这里列出的要多得多；下表包含一些更常见和有用的命令的描述：

| 命令 | 描述 |
| :--- | :--- |
| `l(ist)` | 显示文件中的当前位置 |
| `h(elp)` | 显示命令列表，或查找特定命令的帮助 |
| `q(uit)` | 退出调试器和程序 |
| `c(ontinue)` | 退出调试器，继续执行程序 |
| `n(ext)` | 进入程序的下一步 |
| `<enter>` | 重复上一个命令 |
| `p(rint)` | 打印变量 |
| `s(tep)` | 步入子程序 |
| `r(eturn)` | 从子程序返回 |

如需更多信息，请在调试器中使用 `help` 命令，或查看 `ipdb` 的[在线文档](https://github.com/gotcha/ipdb)。

## 性能分析和计时代码

在开发代码和创建数据处理管道的过程中，你经常需要在各种实现之间进行权衡。在开发算法的早期，担心这些事情可能适得其反。正如 Donald Knuth 的名言：“我们应该忘记小的效率提升，大约 97% 的时间是这样：过早优化是万恶之源。”

但一旦你的代码可以运行，深入了解其效率可能会很有用。有时检查给定命令或一组命令的执行时间很有用；其他时候，检查多行过程并确定某个复杂操作序列中的瓶颈所在很有用。IPython 提供了广泛的计时和性能分析功能。这里我们将讨论以下 IPython magic 命令：

- `%time`：对单个语句的执行进行计时
- `%timeit`：对单个语句的重复执行进行计时以获得更高精度
- `%prun`：使用性能分析器运行代码
- `%lprun`：使用逐行性能分析器运行代码
- `%memit`：测量单个语句的内存使用情况
- `%mprun`：使用逐行内存分析器运行代码

最后四个命令不是 IPython 自带的——你需要获取 `line_profiler` 和 `memory_profiler` 扩展，我们将在后续部分讨论。

### 对代码片段计时：%timeit 和 %time

我们在“IPython Magic Commands”中介绍 magic 函数时看到了 `%timeit` 行 magic 和 `%%timeit` 单元格 magic；它可以用于对代码片段的重复执行进行计时：

```
%timeit sum(range(100))
```

1.53 µs ± 47.8 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)

请注意，由于此操作非常快，`%timeit` 会自动执行大量重复。对于较慢的命令，`%timeit` 会自动调整并执行较少的重复：

```
%%timeit
total = 0
for i in range(1000):
    for j in range(1000):
        total += i * (-1) ** j
```

536 ms ± 15.9 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)

有时重复操作不是最佳选择。例如，如果我们有一个要排序的列表，重复操作可能会误导我们。对已排序的列表进行排序比对未排序的列表进行排序快得多，因此重复会使结果产生偏差：

```python
import random
L = [random.random() for i in range(100000)]
%timeit L.sort()
```

1.71 ms ± 334 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)

为此，`%time` magic 函数可能是更好的选择。对于运行时间较长的命令，当短暂的、与系统相关的延迟不太可能影响结果时，它也是一个不错的选择。让我们对未排序和已排序列表的排序进行计时：

```python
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

```python
print("sorting an already sorted list:")
%time L.sort()
```

```
sorting an already sorted list:
CPU times: user 5.19 ms, sys: 268 µs, total: 5.46 ms
Wall time: 14.1 ms
```

注意已排序列表排序快得多，但也要注意 `%time` 比 `%timeit` 耗时长得多，即使是已排序的列表也是如此！这是因为 `%timeit` 在底层执行了一些巧妙的操作，以防止系统调用干扰计时。例如，它防止清理未使用的 Python 对象（称为*垃圾回收*），否则可能会影响计时。因此，`%timeit` 的结果通常明显快于 `%time` 的结果。

对于 `%time` 和 `%timeit` 一样，使用双百分号单元格 magic 语法可以对多行脚本进行计时：

```
%%time
total = 0
for i in range(1000):
    for j in range(1000):
        total += i * (-1) ** j

CPU times: user 655 ms, sys: 5.68 ms, total: 661 ms
Wall time: 710 ms
```

有关 `%time` 和 `%timeit` 以及其可用选项的更多信息，请使用 IPython 帮助功能（即在 IPython 提示符下输入 `%time?`）。

### 对完整脚本进行性能分析：%prun

一个程序由许多单个语句组成，有时在上下文中对这些语句进行计时比单独计时更重要。

Python 内置了一个代码分析器（你可以在 Python 文档中阅读相关内容），但 IPython 提供了一种更便捷的方式来使用此分析器，即通过魔术函数 `%prun`。
举个例子，我们将定义一个执行一些计算的简单函数：

```python
def sum_of_lists(N):
    total = 0
    for i in range(5):
        L = [j ^ (j >> i) for j in range(N)]
        total += sum(L)
    return total
```

现在，我们可以使用 `%prun` 并传入一个函数调用来查看分析结果：

```
%prun sum_of_lists(1000000)

        14 function calls in 0.932 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        5    0.808    0.162    0.808    0.162 <ipython-input-7-f105717832a2>:4(<listcomp>)
        5    0.066    0.013    0.066    0.013 {built-in method builtins.sum}
        1    0.044    0.044    0.918    0.918 <ipython-input-7-f105717832a2>:1(sum_of_lists)
        1    0.014    0.014    0.932    0.932 <string>:1(<module>)
        1    0.000    0.000    0.932    0.932 {built-in method builtins.exec}
        1    0.000    0.000    0.000    0.000 {method 'disable' of '_lsprof.Profiler' objects}
```

结果是一个表格，它按每个函数调用的总时间顺序，指出了执行时间花费最多的地方。在这个例子中，大部分执行时间花在了 `sum_of_lists` 内部的列表推导式上。由此，我们可以开始思考可以对算法进行哪些修改以提高性能。

有关 `%prun` 及其可用选项的更多信息，请使用 IPython 的帮助功能（即在 IPython 提示符下输入 `%prun?`）。

### 使用 %lprun 进行逐行分析

`%prun` 的逐函数分析很有用，但有时逐行分析报告会更方便。这并非 Python 或 IPython 内置的功能，但有一个可安装的 `line_profiler` 包可以实现此功能。首先，使用 Python 的包管理工具 `pip` 安装 `line_profiler` 包：

```
$ pip install line_profiler
```

接下来，你可以使用 IPython 加载 `line_profiler` IPython 扩展，该扩展是此包的一部分：

```
%load_ext line_profiler
```

现在，`%lprun` 命令将对任何函数进行逐行分析——在这个例子中，我们需要明确告诉它我们感兴趣的函数是哪个：

```
%lprun -f sum_of_lists sum_of_lists(5000)
```

```
Timer unit: 1e-06 s

Total time: 0.014803 s
File: <ipython-input-7-f105717832a2>
Function: sum_of_lists at line 1

Line #      Hits         Time  Per Hit  % Time  Line Contents
==============================================================
     1                                           def sum_of_lists(N):
     2         1          6.0      6.0     0.0      total = 0
     3         6         13.0      2.2     0.1      for i in range(5):
     4         5      14242.0   2848.4    96.2      L = [j ^ (j >> i) for j in range(N)]
     5         5        541.0    108.2     3.7      total += sum(L)
     6         1          1.0      1.0     0.0      return total
```

顶部的信息给出了解读结果的关键：时间以微秒为单位报告，我们可以看到程序将大部分时间花在了哪里。此时，我们或许可以利用这些信息来修改脚本的某些方面，使其在我们的预期用例中表现得更好。

有关 `%lprun` 及其可用选项的更多信息，请使用 IPython 的帮助功能（即在 IPython 提示符下输入 `%lprun?`）。

### 分析内存使用：%memit 和 %mprun

分析的另一个方面是操作使用的内存量。这可以通过另一个 IPython 扩展 `memory_profiler` 来评估。与 `line_profiler` 一样，我们首先通过 pip 安装该扩展：

```
$ pip install memory_profiler
```

然后我们可以使用 IPython 加载该扩展：

```
%load_ext memory_profiler
```

内存分析器扩展包含两个有用的魔术函数：`%memit` 魔术函数（提供与 `%timeit` 等效的内存测量功能）和 `%mprun` 函数（提供与 `%lprun` 等效的内存测量功能）。`%memit` 函数的使用相当简单：

```
%memit sum_of_lists(1000000)

peak memory: 141.70 MiB, increment: 75.65 MiB
```

我们看到这个函数使用了大约 140 MB 的内存。
要获取内存使用的逐行描述，我们可以使用 `%mprun` 魔术函数。不幸的是，此魔术函数仅适用于在单独模块中定义的函数，而不适用于笔记本本身，因此我们将首先使用 `%%file` 魔术函数创建一个名为 `mprun_demo.py` 的简单模块，其中包含我们的 `sum_of_lists` 函数，并添加一项内容以使我们的内存分析结果更清晰：

```python
%%file mprun_demo.py
def sum_of_lists(N):
    total = 0
    for i in range(5):
        L = [j ^ (j >> i) for j in range(N)]
        total += sum(L)
        del L # remove reference to L
    return total
```

正在覆盖 mprun_demo.py

我们现在可以导入这个函数的新版本并运行内存行分析器：

```
from mprun_demo import sum_of_lists
%mprun -f sum_of_lists sum_of_lists(1000000)
```

```
Filename: /Users/jakevdp/github/jakevdp/PythonDataScienceHandbook/notebooks_v2/mprun_demo.py

Line #    Mem usage    Increment   Occurrences   Line Contents
=============================================================
     1     66.7 MiB     66.7 MiB               1   def sum_of_lists(N):
     2     66.7 MiB      0.0 MiB               1       total = 0
     3     75.1 MiB      8.4 MiB               6       for i in range(5):
     4    105.9 MiB     30.8 MiB        5000015           L = [j ^ (j >> i) for j in range(N)]
     5    109.8 MiB      3.8 MiB               5           total += sum(L)
     6    109.8 MiB      0.0 MiB               1       del L # remove reference to L
     7    109.8 MiB      0.0 MiB               1       return total
```

这里的 `Increment` 列告诉我们每一行对总内存预算的影响有多大：观察可知，当我们创建和删除列表 `L` 时，我们增加了大约 30 MB 的内存使用量。这是在 Python 解释器本身的基础内存使用量之上增加的。

有关 `%memit` 和 `%mprun` 及其可用选项的更多信息，请使用 IPython 的帮助功能（即在 IPython 提示符下输入 `%memit?`）。

## 更多 IPython 资源

在本章中，我们仅仅触及了使用 IPython 来支持数据科学任务的皮毛。无论是在印刷品还是网络上，都有更多信息可用，这里我们将列出一些你可能觉得有用的其他资源。

### 网络资源

- **IPython 网站**：IPython 网站链接到文档、示例、教程和其他各种资源。
- **nbviewer 网站**：此网站显示互联网上任何 IPython 笔记本的静态渲染。首页展示了一些示例笔记本，你可以浏览它们，看看其他人是如何使用 IPython 的！
- **精选的 Jupyter Notebooks 集合**：这个由 nbviewer 支持的不断增长的笔记本列表，展示了你可以使用 IPython 进行的数值分析的深度和广度。它涵盖了从简短示例和教程到以笔记本格式编写的完整课程和书籍的所有内容！
- **视频教程**：在互联网上搜索，你会发现许多关于 IPython 的视频录制教程。我特别推荐寻找 Fernando Perez 和 Brian Granger 在 PyCon、SciPy 和 PyData 会议上提供的教程，他们是 IPython 和 Jupyter 的主要创建者和维护者。

### 书籍

- *Python for Data Analysis*：Wes McKinney 的这本书包含一章，涵盖了作为数据科学家使用 IPython 的内容。尽管许多材料与我们这里讨论的内容重叠，但另一个视角总是有帮助的。
- *Learning IPython for Interactive Computing and Data Visualization*：Cyrille Rossant 的这本简短书籍很好地介绍了如何使用 IPython 进行数据分析。
- *IPython Interactive Computing and Visualization Cookbook*：同样由 Cyrille Rossant 所著，这本书更长、更深入地探讨了使用 IPython 进行数据科学。尽管书名如此，它不仅仅关于 IPython——它还深入探讨了广泛的数据科学主题。

最后，提醒一下，你可以自己找到帮助：IPython 基于 ? 的帮助功能（在“IPython 中的帮助和文档”中讨论）如果你能很好地并经常使用它，会非常有用。当你浏览这里和其他地方的示例时，可以利用它来熟悉 IPython 提供的所有工具。

# 第2章 NumPy 入门

> ### 给早期版本读者的说明

通过早期版本电子书，您可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，从而在这些书籍正式发布之前就利用这些技术。

这将是最终书籍的第2章。您可以在 [GitHub](https://github.com) 上找到初步的代码和笔记本文件。

如果您对我们如何改进本书的内容和/或示例有意见，或者您注意到本章中有缺失的内容，请通过 [jleonard@oreilly.com](mailto:jleonard@oreilly.com) 联系编辑。

本章与第3章概述了在 Python 中有效加载、存储和操作内存中数据的技术。这个主题非常广泛：数据集可以来自各种来源和各种格式，包括文档集合、图像集合、声音片段集合、数值测量集合，或者几乎任何其他东西。尽管存在这种明显的异构性，但将所有数据从根本上视为数字数组将有助于我们思考。

例如，图像——特别是数字图像——可以被视为简单的二维数组，表示整个区域的像素亮度。声音片段可以被视为强度随时间变化的一维数组。文本可以通过各种方式转换为数值表示，可能是表示某些单词或单词对频率的二进制数字。无论数据是什么，使其可分析的第一步都是将其转换为数字数组。（我们将在[稍后链接]中讨论此过程的一些具体示例）

因此，数值数组的高效存储和操作对于数据科学过程至关重要。我们现在将看看 Python 用于处理此类数值数组的专用工具：NumPy 包和 Pandas 包（在第3章中讨论）。

本章将详细介绍 NumPy。NumPy（*Numerical Python* 的缩写）提供了存储和操作密集数据缓冲区的高效接口。在某些方面，NumPy 数组类似于 Python 的内置 `list` 类型，但 NumPy 数组随着数组尺寸的增大提供了更高效的存储和数据操作。NumPy 数组构成了 Python 中几乎所有数据科学工具生态系统的核心，因此，无论您对数据科学的哪个方面感兴趣，花时间学习如何有效使用 NumPy 都将是有价值的。

如果您遵循了前言中概述的建议并安装了 Anaconda 堆栈，那么您已经安装了 NumPy 并可以使用了。如果您更喜欢自己动手，可以访问 http://www.numpy.org/ 并按照那里的安装说明进行操作。一旦完成，您可以导入 NumPy 并检查版本：

```
import numpy
numpy.__version__

'1.21.2'
```

对于此处讨论的包的部分，我建议使用 NumPy 1.8 或更高版本。按照惯例，您会发现 SciPy/PyData 世界中的大多数人会使用 `np` 作为别名导入 NumPy：

```
import numpy as np
```

在本章以及本书的其余部分中，您会发现这是我们导入和使用 NumPy 的方式。

## 关于内置文档的提醒

在阅读本章时，请不要忘记 IPython 使您能够快速探索包的内容（使用制表符完成功能）以及各种函数的文档（使用 ? 字符——请参阅“IPython 中的帮助和文档”）。

例如，要显示 numpy 命名空间的所有内容，您可以输入：

```
In [3]: np.<TAB>
```

要显示 NumPy 的内置文档，您可以使用：

```
In [4]: np?
```

更详细的文档以及教程和其他资源可以在 http://www.numpy.org 找到。

## 理解 Python 中的数据类型

有效的数据驱动科学和计算需要理解数据的存储和操作方式。本节概述并对比了 Python 语言本身如何处理数据数组，以及 NumPy 如何改进这一点。理解这种差异是理解本书其余部分大部分内容的基础。

Python 用户通常因其易用性而被吸引，其中之一是动态类型。虽然像 C 或 Java 这样的静态类型语言要求每个变量都显式声明，但像 Python 这样的动态类型语言跳过了这个规范。例如，在 C 中，您可能会这样指定特定操作：

```
/* C code */
int result = 0;
for(int i=0; i<100; i++) {
    result += i;
}
```

而在 Python 中，等效操作可以这样写：

```
# Python code
result = 0
for i in range(100):
    result += i
```

注意一个主要区别：在 C 中，每个变量的数据类型是显式声明的，而在 Python 中，类型是动态推断的。这意味着，例如，我们可以将任何类型的数据分配给任何变量：

```
# Python code
x = 4
x = "four"
```

这里我们将 x 的内容从整数切换到了字符串。在 C 中做同样的事情会导致（取决于编译器设置）编译错误或其他意外后果：

```
/* C code */
int x = 4;
x = "four"; // FAILS
```

这种灵活性是使 Python 和其他动态类型语言方便易用的一个方面。理解*如何*运作是学习如何使用 Python 高效有效地分析数据的重要部分。但这种类型灵活性也指向一个事实，即 Python 变量不仅仅是它们的值；它们还包含关于值类型的额外信息。我们将在接下来的部分中进一步探讨这一点。

### Python 整数不仅仅是整数

标准的 Python 实现是用 C 编写的。这意味着每个 Python 对象都只是一个巧妙伪装的 C 结构，它不仅包含其值，还包含其他信息。例如，当我们在 Python 中定义一个整数时，比如 `x = 10000`，`x` 不仅仅是一个“原始”整数。它实际上是一个指向复合 C 结构的指针，该结构包含多个值。查看 Python 3.10 源代码，我们发现整数（long）类型定义实际上看起来像这样（一旦 C 宏展开）：

```
struct _longobject {
    long ob_refcnt;
    PyTypeObject *ob_type;
    size_t ob_size;
    long ob_digit[1];
};
```

Python 3.10 中的单个整数实际上包含四个部分：

- `ob_refcnt`，一个引用计数，帮助 Python 静默处理内存分配和释放
- `ob_type`，编码变量的类型
- `ob_size`，指定后续数据成员的大小
- `ob_digit`，包含我们期望 Python 变量表示的实际整数值。

这意味着在 Python 中存储整数与在像 C 这样的编译语言中存储整数相比有一些开销，如图 2-1 所示。

![](img/35dfe77dc27e9ce6009e9c204a349fe5_56_0.png)

这里 `PyObject_HEAD` 是结构中包含引用计数、类型代码和前面提到的其他部分的部分。

注意这里的区别：C 整数本质上是内存中某个位置的标签，其字节编码一个整数值。Python 整数是指向内存中某个位置的指针，该位置包含所有 Python 对象信息，包括包含整数值的字节。Python 整数结构中的这种额外信息使得 Python 可以如此自由和动态地编码。然而，Python 类型中的所有这些额外信息都是有代价的，这在组合了许多此类对象的结构中变得尤为明显。

### Python 列表不仅仅是列表

现在让我们考虑一下，当我们使用一个包含许多 Python 对象的 Python 数据结构时会发生什么。Python 中标准的可变多元素容器是列表。我们可以创建一个整数列表，如下所示：

```
L = list(range(10))
L

[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

type(L[0])

int
```

或者，类似地，一个字符串列表：

```
L2 = [str(c) for c in L]
L2

['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']

type(L2[0])

str
```

由于 Python 的动态类型特性，我们甚至可以创建异构列表：

```
L3 = [True, "2", 3.0, 4]
[type(item) for item in L3]

[bool, str, float, int]
```

但这种灵活性是有代价的：为了容纳这些灵活的类型，列表中的每个元素都必须包含自己的类型信息、引用计数和其他信息——也就是说，每个元素都是一个完整的 Python 对象。在所有变量都是相同类型的特殊情况下，这些信息大部分是冗余的：将数据存储在固定类型的数组中会高效得多。动态类型列表与固定类型（NumPy 风格）数组之间的区别如图 2-2 所示。

![](img/35dfe77dc27e9ce6009e9c204a349fe5_58_0.png)

在实现层面，数组本质上包含一个指向连续数据块的指针。而 Python 列表则包含一个指向指针块的指针，每个指针又指向一个完整的 Python 对象，就像我们之前看到的 Python 整数一样。同样，列表的优势在于灵活性：因为每个列表元素都是一个包含数据和类型信息的完整结构，所以列表可以填充任何所需类型的数据。固定类型的 NumPy 风格数组缺乏这种灵活性，但在存储和操作数据方面要高效得多。

### Python 中的固定类型数组

Python 提供了多种选项来将数据存储在高效的固定类型数据缓冲区中。内置的 `array` 模块（自 Python 3.3 起可用）可用于创建同质类型的密集数组：

```
import array
L = list(range(10))
A = array.array('i', L)
A
```

```
array('i', [0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

这里的 `'i'` 是一个类型代码，表示内容是整数。然而，更有用的是 NumPy 包的 `ndarray` 对象。虽然 Python 的 `array` 对象提供了基于数组数据的高效存储，但 NumPy 在此基础上增加了对数据的高效*操作*。我们将在后续章节中探讨这些操作；这里我们将演示几种创建 NumPy 数组的方法。我们将从标准的 NumPy 导入开始，使用别名 `np`：

```
import numpy as np
```

### 从 Python 列表创建数组

首先，我们可以使用 `np.array` 从 Python 列表创建数组：

```
# 整数数组：
np.array([1, 4, 2, 5, 3])
```

```
array([1, 4, 2, 5, 3])
```

请记住，与 Python 列表不同，NumPy 被限制为所有元素包含相同类型的数组。如果类型不匹配，NumPy 会在可能的情况下进行类型提升（这里，整数被提升为浮点数）：

```
np.array([3.14, 4, 2, 3])

array([3.14, 4. , 2. , 3. ])
```

如果我们想显式设置结果数组的数据类型，可以使用 `dtype` 关键字：

```
np.array([1, 2, 3, 4], dtype=np.float32)

array([1., 2., 3., 4.], dtype=float32)
```

最后，与 Python 列表不同，NumPy 数组可以显式地是多维的；这里有一种使用列表的列表初始化多维数组的方法：

```
# 嵌套列表产生多维数组
np.array([range(i, i + 3) for i in [2, 4, 6]])

array([[2, 3, 4],
       [4, 5, 6],
       [6, 7, 8]])
```

内部列表被视为结果二维数组的行。

### 从头创建数组

特别是对于较大的数组，使用 NumPy 内置的例程从头创建数组更有效率。以下是几个示例：

```
# 创建一个长度为 10 的整数数组，用零填充
np.zeros(10, dtype=int)

array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
```

```
# 创建一个 3x5 的浮点数数组，用 1 填充
np.ones((3, 5), dtype=float)

array([[1., 1., 1., 1., 1.],
       [1., 1., 1., 1., 1.],
       [1., 1., 1., 1., 1.]])
```

```
# 创建一个 3x5 的数组，用 3.14 填充
np.full((3, 5), 3.14)

array([[3.14, 3.14, 3.14, 3.14, 3.14],
       [3.14, 3.14, 3.14, 3.14, 3.14],
       [3.14, 3.14, 3.14, 3.14, 3.14]])
```

```
# 创建一个线性序列数组
# 从 0 开始，到 20 结束，步长为 2
# （这类似于内置的 range() 函数）
np.arange(0, 20, 2)

array([ 0,  2,  4,  6,  8, 10, 12, 14, 16, 18])
```

```
# 创建一个包含五个均匀分布在 0 和 1 之间的值的数组
np.linspace(0, 1, 5)

array([0.  , 0.25, 0.5 , 0.75, 1.  ])
```

```
# 创建一个 3x3 的数组，包含均匀分布的
# 伪随机值，范围在 0 和 1 之间
np.random.random((3, 3))

array([[0.09610171, 0.88193001, 0.70548015],
       [0.35885395, 0.91670468, 0.8721031 ],
       [0.73237865, 0.09708562, 0.52506779]])
```

```
# 创建一个 3x3 的数组，包含正态分布的伪随机值
# 均值为 0，标准差为 1
np.random.normal(0, 1, (3, 3))

array([[-0.46652655, -0.59158776, -1.05392451],
       [-1.72634268,  0.03194069, -0.51048869],
       [ 1.41240208,  1.77734462, -0.43820037]])
```

```
# 创建一个 3x3 的数组，包含区间 [0, 10) 内的伪随机整数
np.random.randint(0, 10, (3, 3))

array([[4, 3, 8],
       [6, 5, 0],
       [1, 1, 4]])
```

```
# 创建一个 3x3 的单位矩阵
np.eye(3)

array([[1., 0., 0.],
       [0., 1., 0.],
       [0., 0., 1.]])
```

```
# 创建一个未初始化的包含三个整数的数组
# 值将是该内存位置已存在的任何值
np.empty(3)

array([1., 1., 1.])
```

## NumPy 标准数据类型

NumPy 数组包含单一类型的值，因此详细了解这些类型及其限制非常重要。因为 NumPy 是用 C 构建的，所以这些类型对于 C、Fortran 和其他相关语言的用户来说会很熟悉。

标准 NumPy 数据类型列在下表中。请注意，在构造数组时，可以使用字符串指定它们：

```
np.zeros(10, dtype='int16')
```

或者使用关联的 NumPy 对象：

```
np.zeros(10, dtype=np.int16)
```

| 数据类型 | 描述 |
| --- | --- |
| `bool_` | 布尔值（True 或 False），存储为一个字节 |
| `int_` | 默认整数类型（与 C `long` 相同；通常是 `int64` 或 `int32`） |
| `intc` | 与 C `int` 相同（通常是 `int32` 或 `int64`） |
| `intp` | 用于索引的整数（与 C `ssize_t` 相同；通常是 `int32` 或 `int64`） |
| `int8` | 字节（-128 到 127） |
| `int16` | 整数（-32768 到 32767） |
| `int32` | 整数（-2147483648 到 2147483647） |
| `int64` | 整数（-9223372036854775808 到 9223372036854775807） |
| `uint8` | 无符号整数（0 到 255） |
| `uint16` | 无符号整数（0 到 65535） |
| `uint32` | 无符号整数（0 到 4294967295） |
| `uint64` | 无符号整数（0 到 18446744073709551615） |
| `float_` | `float64` 的简写。 |
| `float16` | 半精度浮点数：符号位，5 位指数，10 位尾数 |
| `float32` | 单精度浮点数：符号位，8 位指数，23 位尾数 |
| `float64` | 双精度浮点数：符号位，11 位指数，52 位尾数 |
| `complex_` | `complex128` 的简写。 |
| `complex64` | 复数，由两个 32 位浮点数表示 |
| `complex128` | 复数，由两个 64 位浮点数表示 |

更高级的类型指定也是可能的，例如指定大端或小端数字；更多信息，请参阅 [NumPy 文档](https://numpy.org/doc/stable/reference/arrays.dtypes.html)。NumPy 还支持复合数据类型，这将在“结构化数据：NumPy 的结构化数组”中介绍。

## NumPy 数组基础

Python 中的数据操作几乎等同于 NumPy 数组操作：即使是像 Pandas（第 3 章）这样的新工具也是围绕 NumPy 数组构建的。本节将提供几个使用 NumPy 数组操作来访问数据和子数组，以及分割、重塑和连接数组的示例。虽然这里展示的操作类型可能看起来有点枯燥和学究气，但它们构成了本书中许多其他示例的基础。请务必熟悉它们！

我们将在这里介绍几类基本的数组操作：

- *数组的属性*：确定数组的大小、形状、内存消耗和数据类型
- *数组的索引*：获取和设置单个数组元素的值
- *数组的切片*：获取和设置较大数组中的较小子数组
- *数组的重塑*：更改给定数组的形状
- *数组的连接和分割*：将多个数组组合成一个，以及将一个数组分割成多个

### NumPy 数组属性

首先，我们来讨论一些有用的数组属性。我们将从定义一维、二维和三维的随机数组开始。我们将使用NumPy的随机数生成器，并为其*设定*一个固定值作为种子，以确保每次运行此代码时生成相同的随机数组：

```python
import numpy as np
rng = np.random.default_rng(seed=1701)  # seed for reproducibility

x1 = rng.integers(10, size=6)  # One-dimensional array
x2 = rng.integers(10, size=(3, 4))  # Two-dimensional array
x3 = rng.integers(10, size=(3, 4, 5))  # Three-dimensional array
```

每个数组都有属性，包括 `ndim`（维度数量）、`shape`（每个维度的大小）、`size`（数组的总大小）和 `dtype`（每个元素的类型）：

```python
print("x3 ndim: ", x3.ndim)
print("x3 shape:", x3.shape)
print("x3 size: ", x3.size)
print("dtype:    ", x3.dtype)

x3 ndim:  3
x3 shape: (3, 4, 5)
x3 size:  60
dtype:    int64
```

关于 `dtype` 的更多讨论，请参阅“理解Python中的数据类型”。

### 数组索引：访问单个元素

如果你熟悉Python标准列表的索引方式，那么NumPy中的索引会感觉非常相似。在一维数组中，可以通过在方括号中指定所需的索引来访问第 $i^{th}$ 个值（从零开始计数），就像Python列表一样：

```python
x1
```

```
array([9, 4, 0, 3, 8, 6])
```

```python
x1[0]
```

```
9
```

```python
x1[4]
```

```
8
```

要从数组末尾开始索引，可以使用负索引：

```python
x1[-1]
```

```
6
```

```python
x1[-2]
```

```
8
```

在多维数组中，可以使用逗号分隔的（行，列）元组来访问元素：

```python
x2
```

```
array([[3, 1, 3, 7],
       [4, 0, 2, 3],
       [0, 0, 6, 9]])
```

```python
x2[0, 0]
```

```
3
```

```python
x2[2, 0]
```

```
0
```

```python
x2[2, -1]
```

也可以使用上述任何索引表示法来修改值：

```python
x2[0, 0] = 12
x2
```

```
array([[12,  1,  3,  7],
       [ 4,  0,  2,  3],
       [ 0,  0,  6,  9]])
```

请记住，与Python列表不同，NumPy数组具有固定类型。这意味着，例如，如果你尝试向整数数组插入一个浮点值，该值将被静默截断。不要被这种行为弄得措手不及！

```python
x1[0] = 3.14159  # this will be truncated!
x1
```

```
array([3, 4, 0, 3, 8, 6])
```

### 数组切片：访问子数组

正如我们可以使用方括号访问单个数组元素一样，我们也可以使用它们通过*切片*表示法（以冒号 `:` 字符标记）来访问子数组。NumPy的切片语法遵循标准Python列表的语法；要访问数组 `x` 的一个切片，请使用：

```python
x[start:stop:step]
```

如果其中任何一个未指定，它们将默认为 `start=0`、`stop=`__`维度大小`__、`step=1`。我们将看看如何在一维和多维中访问子数组。

#### 一维子数组

```python
x1
```

```
array([3, 4, 0, 3, 8, 6])
```

```python
x1[:3]  # first three elements
```

```
array([3, 4, 0])
```

```python
x1[3:]  # elements after index 3
```

```
array([3, 8, 6])
```

```python
x1[1:4]  # middle sub-array
```

```
array([4, 0, 3])
```

```python
x1[::2]  # every other element
```

```
array([3, 0, 8])
```

```python
x1[1::2]  # every other element, starting at index 1
```

```
array([4, 3, 6])
```

一个可能令人困惑的情况是当 `step` 值为负数时。在这种情况下，`start` 和 `stop` 的默认值会互换。这成为反转数组的一种便捷方式：

```python
x1[::-1]  # all elements, reversed
```

```
array([6, 8, 3, 0, 4, 3])
```

```python
x1[4::-2]  # reversed every other from index 4
```

```
array([8, 0, 3])
```

#### 多维子数组

多维切片的工作方式相同，多个切片用逗号分隔。例如：

```python
x2
```

```
array([[12,  1,  3,  7],
       [ 4,  0,  2,  3],
       [ 0,  0,  6,  9]])
```

```python
x2[:2, :3]  # first two rows & three columns
```

```
array([[12,  1,  3],
       [ 4,  0,  2]])
```

```python
x2[:3, ::2]  # three rows, every other column
```

```
array([[12,  3],
       [ 4,  2],
       [ 0,  6]])
```

```python
x2[::-1, ::-1]  # all rows & columns, reversed
```

```
array([[ 9,  6,  0,  0],
       [ 3,  2,  0,  4],
       [ 7,  3,  1, 12]])
```

#### 访问数组的行和列

一个常见的需求是访问数组的单行或单列。这可以通过组合索引和切片来完成，使用一个由单个冒号 (`:`) 标记的空切片：

```python
x2[:, 0]  # first column of x2
```

```
array([12,  4,  0])
```

```python
x2[0, :]  # first row of x2
```

```
array([12,  1,  3,  7])
```

在行访问的情况下，空切片可以省略，以获得更紧凑的语法：

```python
x2[0]  # equivalent to x2[0, :]
```

```
array([12,  1,  3,  7])
```

#### 子数组作为无拷贝视图

与Python列表切片不同，NumPy数组切片作为数组数据的*视图*而非*副本*返回。考虑我们之前的二维数组：

```python
print(x2)
```

```
[[12  1  3  7]
 [ 4  0  2  3]
 [ 0  0  6  9]]
```

让我们从中提取一个 2 × 2 的子数组：

```python
x2_sub = x2[:2, :2]
print(x2_sub)
```

```
[[12  1]
 [ 4  0]]
```

现在，如果我们修改这个子数组，我们会看到原始数组也被改变了！观察：

```python
x2_sub[0, 0] = 99
print(x2_sub)
```

```
[[99  1]
 [ 4  0]]
```

```python
print(x2)
```

```
[[99  1  3  7]
 [ 4  0  2  3]
 [ 0  0  6  9]]
```

有些用户可能会对此感到惊讶，但这可能是有利的：例如，在处理大型数据集时，我们可以访问和处理这些数据集的部分数据，而无需复制底层数据缓冲区。

#### 创建数组的副本

尽管数组视图具有很好的特性，但有时显式复制数组或子数组中的数据会很有用。这可以通过 `copy()` 方法轻松完成：

```python
x2_sub_copy = x2[:2, :2].copy()
print(x2_sub_copy)
```

```
[[99  1]
 [ 4  0]]
```

如果我们现在修改这个子数组，原始数组不会受到影响：

```python
x2_sub_copy[0, 0] = 42
print(x2_sub_copy)
```

```
[[42  1]
 [ 4  0]]
```

```python
print(x2)
```

```
[[99  1  3  7]
 [ 4  0  2  3]
 [ 0  0  6  9]]
```

### 数组的重塑

另一种有用的操作类型是数组的重塑，可以通过 `reshape` 方法完成。例如，如果你想将数字1到9放入一个 3 × 3 的网格中，你可以这样做：

```python
grid = np.arange(1, 10).reshape(3, 3)
print(grid)
```

```
[[1 2 3]
 [4 5 6]
 [7 8 9]]
```

请注意，要使其工作，初始数组的大小必须与重塑后的数组大小匹配，并且在大多数情况下，`reshape` 方法将返回初始数组的无拷贝视图。

一个常见的重塑操作是将一维数组转换为二维行或列矩阵：

```python
x = np.array([1, 2, 3])
x.reshape((1, 3))  # row vector via reshape
```

```
array([[1, 2, 3]])
```

```python
x.reshape((3, 1))  # column vector via reshape
```

```
array([[1],
       [2],
       [3]])
```

一个方便的简写是在切片语法中使用 `np.newaxis`：

```python
x[np.newaxis, :]  # row vector via newaxis
```

```
array([[1, 2, 3]])
```

```python
x[:, np.newaxis]  # column vector via newaxis
```

```
array([[1],
       [2],
       [3]])
```

这是我们在本书剩余部分将经常使用的一种模式。

### 数组的拼接与分割

前面所有的操作都是针对单个数组的。NumPy还提供了将多个数组组合成一个数组的工具，以及反过来将单个数组分割成多个数组的工具。

#### 数组的拼接

NumPy中两个数组的拼接或连接主要通过 `np.concatenate`、`np.vstack` 和 `np.hstack` 例程完成。`np.concatenate` 接受一个数组的元组或列表作为其第一个参数，如下所示：

```python
x = np.array([1, 2, 3])
y = np.array([3, 2, 1])
np.concatenate([x, y])
```

```
array([1, 2, 3, 3, 2, 1])
```

你也可以一次拼接两个以上的数组：

```python
z = np.array([99, 99, 99])
print(np.concatenate([x, y, z]))
```

```
[ 1  2  3  3  2  1 99 99 99]
```

它也可以用于二维数组：

```python
grid = np.array([[1, 2, 3],
                 [4, 5, 6]])
```

```python
# concatenate along the first axis
np.concatenate([grid, grid])
```

```
array([[1, 2, 3],
       [4, 5, 6],
       [1, 2, 3],
       [4, 5, 6]])
```

```python
# concatenate along the second axis (zero-indexed)
np.concatenate([grid, grid], axis=1)
```

#### 数组的分割

与连接相反的是分割，它通过 `np.split`、`np.hsplit` 和 `np.vsplit` 函数实现。对于这些函数中的每一个，我们都可以传递一个索引列表来指定分割点：

```
x = [1, 2, 3, 99, 99, 3, 2, 1]
x1, x2, x3 = np.split(x, [3, 5])
print(x1, x2, x3)
```

```
[1 2 3] [99 99] [3 2 1]
```

请注意，$N$ 个分割点会产生 $N + 1$ 个子数组。相关的函数 `np.hsplit` 和 `np.vsplit` 是类似的：

```
grid = np.arange(16).reshape((4, 4))
grid
```

```
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11],
       [12, 13, 14, 15]])
```

```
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

```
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

类似地，对于更高维度的数组，`np.dsplit` 将沿着第三个轴分割数组。

## NumPy 数组上的计算：通用函数

到目前为止，我们已经讨论了 NumPy 的一些基本构件；在接下来的几节中，我们将深入探讨 NumPy 在 Python 数据科学领域如此重要的原因。也就是说，它提供了一个简单而灵活的接口，用于对数据数组进行优化计算。

NumPy 数组上的计算可能非常快，也可能非常慢。使其快速的关键是使用*向量化*操作，这通常通过 NumPy 的*通用函数*（ufuncs）来实现。本节将阐述 NumPy ufuncs 的必要性，它们可用于使数组元素上的重复计算更加高效。然后，它将介绍 NumPy 包中许多最常见和最有用的算术 ufuncs。

### 循环的缓慢

Python 的默认实现（称为 CPython）在某些操作上非常缓慢。这部分是由于该语言的动态、解释型特性：类型是灵活的，因此操作序列无法像 C 和 Fortran 等语言那样被编译成高效的机器代码。最近有各种尝试来解决这个弱点：著名的例子有 PyPy 项目，一个即时编译的 Python 实现；Cython 项目，将 Python 代码转换为可编译的 C 代码；以及 Numba 项目，将 Python 代码片段转换为快速的 LLVM 字节码。每种方法都有其优缺点，但可以肯定地说，这三种方法都没有超越标准 CPython 引擎的覆盖范围和普及度。

Python 的相对缓慢通常体现在许多小操作被重复执行的情况下——例如，循环遍历数组以对每个元素进行操作。例如，假设我们有一个值数组，我们想计算每个值的倒数。一个直接的方法可能看起来像这样：

```
import numpy as np
rng = np.random.default_rng(seed=1701)

def compute_reciprocals(values):
    output = np.empty(len(values))
    for i in range(len(values)):
        output[i] = 1.0 / values[i]
    return output
```

```
values = rng.integers(1, 10, size=5)
compute_reciprocals(values)

array([0.11111111, 0.25       , 1.         , 0.33333333, 0.125      ])
```

这种实现对于来自 C 或 Java 背景的人来说可能感觉相当自然。但是，如果我们测量这段代码在大输入上的执行时间，我们会发现这个操作非常慢，也许令人惊讶地慢！我们将使用 IPython 的 `%timeit` 魔术命令（在“分析和计时代码”中讨论）进行基准测试：

```
big_array = rng.integers(1, 100, size=1000000)
%timeit compute_reciprocals(big_array)

2.61 s ± 192 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

计算这百万次操作并存储结果需要几秒钟！当即使是手机的处理速度也以 Giga-FLOPS（即每秒数十亿次数值操作）来衡量时，这似乎慢得离谱。事实证明，这里的瓶颈不是操作本身，而是 CPython 在每个循环周期必须进行的类型检查和函数分派。每次计算倒数时，Python 首先检查对象的类型，并动态查找适用于该类型的正确函数。如果我们使用编译代码，这种类型规范将在代码执行前就已知，结果可以更高效地计算。

### 介绍 UFuncs

对于许多类型的操作，NumPy 提供了一个方便的接口来访问这种静态类型、编译过的例程。这被称为*向量化*操作。对于像这里逐元素除法这样的简单操作，向量化就像直接在数组对象上使用 Python 算术运算符一样简单。这种向量化方法旨在将循环推送到 NumPy 底层的编译层，从而实现更快的执行。

比较以下两个的结果：

```
print(compute_reciprocals(values))
print(1.0 / values)
```

```
[0.11111111 0.25        1.         0.33333333 0.125      ]
[0.11111111 0.25        1.         0.33333333 0.125      ]
```

查看我们大数组的执行时间，我们看到它比 Python 循环快了几个数量级：

```
%timeit (1.0 / big_array)
```

```
2.54 ms ± 383 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

NumPy 中的向量化操作是通过 *ufuncs* 实现的，其主要目的是快速执行 NumPy 数组中值的重复操作。Ufuncs 非常灵活——我们之前看到了标量和数组之间的操作，但我们也可以在两个数组之间进行操作：

```
np.arange(5) / np.arange(1, 6)
```

```
array([0.        , 0.5       , 0.66666667, 0.75      , 0.8       ])
```

而且 ufunc 操作不限于一维数组——它们也可以作用于多维数组：

```
x = np.arange(9).reshape((3, 3))
2 ** x
```

```
array([[  1,   2,   4],
       [  8,  16,  32],
       [ 64, 128, 256]])
```

使用 ufuncs 进行向量化计算几乎总是比使用 Python 循环实现的对应操作更高效，尤其是当数组规模增大时。任何时候你在 NumPy 脚本中看到这样的循环，都应该考虑是否可以用向量化表达式来替换它。

### 探索 NumPy 的 UFuncs

Ufuncs 有两种类型：*一元 ufuncs*，对单个输入进行操作；和*二元 ufuncs*，对两个输入进行操作。我们将在这里看到这两种类型函数的示例。

#### 数组算术

NumPy 的 ufuncs 使用起来非常自然，因为它们利用了 Python 的原生算术运算符。标准的加法、减法、乘法和除法都可以使用：

```
x = np.arange(4)
print("x         =", x)
print("x + 5     =", x + 5)
print("x - 5     =", x - 5)
print("x * 2     =", x * 2)
print("x / 2     =", x / 2)
print("x // 2    =", x // 2)  # floor division

x         = [0 1 2 3]
x + 5     = [5 6 7 8]
x - 5     = [-5 -4 -3 -2]
x * 2     = [0 2 4 6]
x / 2     = [0.  0.5 1.  1.5]
x // 2    = [0 0 1 1]
```

还有一个用于取负的一元 ufunc，一个用于求幂的 ** 运算符，以及一个用于取模的 % 运算符：

```
print("-x       = ", -x)
print("x ** 2   = ", x ** 2)
print("x % 2    = ", x % 2)
```

#### 算术运算

```
-x      =  [ 0 -1 -2 -3]
x ** 2  =  [0 1 4 9]
x % 2   =  [0 1 0 1]
```

此外，这些运算可以按你希望的任何方式组合在一起，并且遵循标准的运算顺序：

```
-(0.5*x + 1) ** 2

array([-1. , -2.25, -4. , -6.25])
```

这些算术运算中的每一个都只是对 NumPy 内置特定通用函数的便捷封装；例如，`+` 运算符是 `add` 通用函数的封装：

```
np.add(x, 2)

array([2, 3, 4, 5])
```

下表列出了 NumPy 中实现的算术运算符：

| 运算符 | 等效的通用函数 | 描述 |
| :--- | :--- | :--- |
| + | np.add | 加法（例如，1 + 1 = 2） |
| - | np.subtract | 减法（例如，3 - 2 = 1） |
| - | np.negative | 一元取负（例如，-2） |
| * | np.multiply | 乘法（例如，2 * 3 = 6） |
| / | np.divide | 除法（例如，3 / 2 = 1.5） |
| // | np.floor_divide | 向下取整除法（例如，3 // 2 = 1） |
| ** | np.power | 求幂（例如，2 ** 3 = 8） |
| % | np.mod | 取模/求余（例如，9 % 4 = 1） |

此外还有布尔/位运算符；我们将在“比较、掩码和布尔逻辑”中探讨这些内容。

#### 绝对值

正如 NumPy 理解 Python 内置的算术运算符一样，它也理解 Python 内置的绝对值函数：

```
x = np.array([-2, -1, 0, 1, 2])
abs(x)

array([2, 1, 0, 1, 2])
```

对应的 NumPy 通用函数是 `np.absolute`，它也可以通过别名 `np.abs` 使用：

```
np.absolute(x)

array([2, 1, 0, 1, 2])
```

```
np.abs(x)

array([2, 1, 0, 1, 2])
```

这个通用函数也可以处理复数数据，此时绝对值返回的是模：

```
x = np.array([3 - 4j, 4 - 3j, 2 + 0j, 0 + 1j])
np.abs(x)

array([5., 5., 2., 1.])
```

#### 三角函数

NumPy 提供了大量有用的通用函数，其中对数据科学家最有用的一些是三角函数。我们首先定义一个角度数组：

```
theta = np.linspace(0, np.pi, 3)
```

现在我们可以对这些值计算一些三角函数：

```
print("theta       = ", theta)
print("sin(theta) = ", np.sin(theta))
print("cos(theta) = ", np.cos(theta))
print("tan(theta) = ", np.tan(theta))
```

```
theta       =  [0.         1.57079633 3.14159265]
sin(theta) =  [0.0000000e+00 1.0000000e+00 1.2246468e-16]
cos(theta) =  [ 1.0000000e+00  6.123234e-17 -1.0000000e+00]
tan(theta) =  [ 0.00000000e+00  1.63312394e+16 -1.22464680e-16]
```

这些值是在机器精度范围内计算的，这就是为什么本应为零的值并不总是精确地等于零。反三角函数也是可用的：

```
x = [-1, 0, 1]
print("x          = ", x)
print("arcsin(x)  = ", np.arcsin(x))
print("arccos(x)  = ", np.arccos(x))
print("arctan(x)  = ", np.arctan(x))
```

```
x          = [-1, 0, 1]
arcsin(x)  = [-1.57079633  0.          1.57079633]
arccos(x)  = [3.14159265 1.57079633 0.        ]
arctan(x)  = [-0.78539816  0.          0.78539816]
```

#### 指数和对数

NumPy 通用函数中另一种常见的操作类型是指数运算：

```
x = [1, 2, 3]
print("x    =", x)
print("e^x  =", np.exp(x))
print("2^x  =", np.exp2(x))
print("3^x  =", np.power(3., x))
```

```
x    = [1, 2, 3]
e^x  = [ 2.71828183  7.3890561  20.08553692]
2^x  = [2. 4. 8.]
3^x  = [ 3.  9. 27.]
```

指数的逆运算，即对数，也是可用的。基本的 `np.log` 给出自然对数；如果你更喜欢计算以 2 为底或以 10 为底的对数，这些也是可用的：

```
x = [1, 2, 4, 10]
print("x          =", x)
print("ln(x)      =", np.log(x))
print("log2(x)    =", np.log2(x))
print("log10(x)   =", np.log10(x))
```

```
x          = [1, 2, 4, 10]
ln(x)      = [0.         0.69314718 1.38629436 2.30258509]
log2(x)    = [0.         1.         2.         3.32192809]
log10(x)   = [0.         0.30103    0.60205999 1.        ]
```

还有一些专门的版本，对于处理非常小的输入以保持精度很有用：

```
x = [0, 0.001, 0.01, 0.1]
print("exp(x) - 1 =", np.expm1(x))
print("log(1 + x) =", np.log1p(x))
```

```
exp(x) - 1 = [0.         0.0010005  0.01005017 0.10517092]
log(1 + x) = [0.         0.0009995  0.00995033 0.09531018]
```

当 x 非常小时，这些函数比直接使用 `np.log` 或 `np.exp` 给出更精确的值。

#### 专门的通用函数

NumPy 还有更多可用的通用函数，包括双曲三角函数、位运算、比较运算符、弧度到度的转换、舍入和求余等等。浏览 NumPy 文档会发现许多有趣的功能。

另一个获取更专业和生僻通用函数的绝佳来源是子模块 `scipy.special`。如果你想对数据计算一些生僻的数学函数，很可能它已经在 `scipy.special` 中实现了。函数太多无法一一列举，但以下代码片段展示了几个可能在统计学上下文中出现的函数：

```
from scipy import special

# Gamma 函数（广义阶乘）及相关函数
x = [1, 5, 10]
print("gamma(x)      =", special.gamma(x))
print("ln|gamma(x)|  =", special.gammaln(x))
print("beta(x, 2)    =", special.beta(x, 2))
```

```
gamma(x)      = [1.0000e+00 2.4000e+01 3.6288e+05]
ln|gamma(x)|  = [ 0.         3.17805383 12.80182748]
beta(x, 2)    = [0.5        0.03333333 0.00909091]
```

```
# 误差函数（高斯积分）
# 它的补函数，以及它的反函数
x = np.array([0, 0.3, 0.7, 1.0])
print("erf(x)  =", special.erf(x))
print("erfc(x) =", special.erfc(x))
print("erfinv(x) =", special.erfinv(x))
```

```
erf(x)  = [0.         0.32862676 0.67780119 0.84270079]
erfc(x) = [1.         0.67137324 0.32219881 0.15729921]
erfinv(x) = [0.         0.27246271 0.73286908        inf]
```

在 NumPy 和 `scipy.special` 中还有更多更多的通用函数。由于这些包的文档在线可用，进行类似“gamma function python”的网络搜索通常会找到相关信息。

### 高级通用函数特性

许多 NumPy 用户在使用通用函数时从未学习过它们的全部特性。我们将在这里概述通用函数的一些专门特性。

#### 指定输出

对于大型计算，有时能够指定存储计算结果的数组会很有用。这可以用来将计算结果直接写入你希望它们所在的内存位置，而不是创建一个临时数组。对于所有通用函数，这可以通过函数的 `out` 参数来完成：

```
x = np.arange(5)
y = np.empty(5)
np.multiply(x, 10, out=y)
print(y)
```

```
[ 0. 10. 20. 30. 40.]
```

这甚至可以与数组视图一起使用。例如，我们可以将计算结果写入指定数组的每隔一个元素：

```
y = np.zeros(10)
np.power(2, x, out=y[::2])
print(y)
```

```
[ 1.  0.  2.  0.  4.  0.  8.  0. 16.  0.]
```

如果我们改为写 `y[::2] = 2 ** x`，这将导致创建一个临时数组来保存 `2 ** x` 的结果，然后进行第二次操作将这些值复制到 `y` 数组中。对于如此小的计算来说这没什么区别，但对于非常大的数组，谨慎使用 `out` 参数可以节省大量内存。

##### 聚合

对于二元通用函数，有一些有趣的聚合可以直接从对象计算。例如，如果我们想用特定操作*归约*一个数组，我们可以使用任何通用函数的 `reduce` 方法。归约会重复地将给定操作应用于数组的元素，直到只剩下一个结果。

例如，在 `add` 通用函数上调用 `reduce` 会返回数组中所有元素的和：

```
x = np.arange(1, 6)
np.add.reduce(x)
```

```
15
```

类似地，在 `multiply` 通用函数上调用 `reduce` 会得到所有数组元素的乘积：

```
np.multiply.reduce(x)
```

```
120
```

如果我们想存储计算的所有中间结果，我们可以改用 `accumulate`：np.add.accumulate(x)

array([ 1,  3,  6, 10, 15])

np.multiply.accumulate(x)

array([  1,   2,   6,  24, 120])

请注意，对于这些特定情况，有专门的 NumPy 函数来计算结果（`np.sum`、`np.prod`、`np.cumsum`、`np.cumprod`），我们将在“聚合：最小值、最大值及一切”中进行探讨。

#### 外积

最后，任何通用函数都可以使用 `outer` 方法计算两个不同输入的所有配对的输出。这使你能够用一行代码完成诸如创建乘法表这样的事情：

```
x = np.arange(1, 6)
np.multiply.outer(x, x)

array([[ 1,  2,  3,  4,  5],
       [ 2,  4,  6,  8, 10],
       [ 3,  6,  9, 12, 15],
       [ 4,  8, 12, 16, 20],
       [ 5, 10, 15, 20, 25]])
```

`ufunc.at` 和 `ufunc.reduceat` 方法也很有用，我们将在“花式索引”中探讨它们。
我们还将遇到通用函数在不同形状和大小的数组之间进行操作的能力，这组操作被称为广播。这个主题非常重要，我们将用一整节来讨论它（参见“数组计算：广播”）。

### 通用函数：了解更多

关于通用函数的更多信息（包括可用函数的完整列表）可以在 NumPy 和 SciPy 的文档网站上找到。
回想一下，你也可以通过导入包并使用 IPython 的制表符补全和帮助（`?`）功能，直接从 IPython 内部访问信息，如“IPython 中的帮助和文档”中所述。

## 聚合：最小值、最大值及一切

探索任何数据集的第一步通常是计算各种汇总统计量。最常见的汇总统计量可能是均值和标准差，它们允许你总结数据集中的“典型”值，但其他聚合也很有用（总和、乘积、中位数、最小值和最大值、分位数等）。
NumPy 有快速的内置聚合函数用于处理数组；我们将在这里讨论并演示其中一些。

### 数组值求和

作为一个快速示例，考虑计算数组中所有值的总和。Python 本身可以使用内置的 `sum` 函数来完成此操作：

```
import numpy as np
rng = np.random.default_rng()

L = rng.random(100)
sum(L)

52.76825337322368
```

其语法与 NumPy 的 `sum` 函数非常相似，并且在最简单的情况下结果相同：

```
np.sum(L)
```

52.76825337322366

然而，由于它在编译后的代码中执行操作，NumPy 版本的操作计算速度要快得多：

```
big_array = rng.random(1000000)
%timeit sum(big_array)
%timeit np.sum(big_array)
```

```
89.9 ms ± 233 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
521 µs ± 8.37 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

不过要小心：`sum` 函数和 `np.sum` 函数并不完全相同，这有时会导致混淆！特别是，它们的可选参数具有不同的含义，并且 `np.sum` 能感知多个数组维度，正如我们将在下一节中看到的。

### 最小值和最大值

类似地，Python 有内置的 `min` 和 `max` 函数，用于查找任何给定数组的最小值和最大值：

```
min(big_array), max(big_array)
```

```
(2.0114398036064074e-07, 0.9999997912802653)
```

NumPy 的相应函数具有类似的语法，并且同样运行得更快：

```
np.min(big_array), np.max(big_array)
```

```
(2.0114398036064074e-07, 0.9999997912802653)
```

```
%timeit min(big_array)
%timeit np.min(big_array)
```

```
72 ms ± 177 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
564 µs ± 3.11 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

对于 `min`、`max`、`sum` 和其他几个 NumPy 聚合函数，一种更简洁的语法是使用数组对象本身的方法：

```
print(big_array.min(), big_array.max(), big_array.sum())
```

```
2.0114398036064074e-07 0.9999997912802653 499854.0273321711
```

在操作 NumPy 数组时，只要可能，请确保使用这些聚合的 NumPy 版本！

### 多维聚合

一种常见的聚合操作是沿行或列进行聚合。假设你有一些数据存储在二维数组中：

```
M = rng.integers(0, 10, (3, 4))
print(M)
```

```
[[0 3 1 2]
 [1 9 7 0]
 [4 8 3 7]]
```

NumPy 聚合将应用于多维数组的所有元素：

```
M.sum()
```

```
45
```

聚合函数接受一个额外的参数，指定聚合计算的 `axis`（轴）。例如，我们可以通过指定 `axis=0` 来找到每列的最小值：

```
M.min(axis=0)
```

```
array([0, 3, 1, 0])
```

该函数返回四个值，对应于四列数字。

类似地，我们可以找到每行的最大值：

```
M.max(axis=1)
```

```
array([3, 9, 8])
```

这里指定轴的方式对于来自其他语言的用户来说可能令人困惑。`axis` 关键字指定*将被折叠的数组维度*，而不是将被返回的维度。因此，指定 `axis=0` 意味着第一个轴将被折叠：对于二维数组，将聚合每列中的值。

### 其他聚合函数

NumPy 提供了其他几个具有类似 API 的聚合函数，并且大多数还有一个 `NaN` 安全的对应函数，该函数在计算结果时忽略缺失值，缺失值由特殊的 IEEE 浮点 `NaN` 值标记（参见“处理缺失数据”）。

下表提供了 NumPy 中可用的有用聚合函数列表：

| 函数名称 | NaN 安全版本 | 描述 |
| :--- | :--- | :--- |
| np.sum | np.nansum | 计算元素的总和 |
| np.prod | np.nanprod | 计算元素的乘积 |
| np.mean | np.nanmean | 计算元素的平均值 |
| np.std | np.nanstd | 计算标准差 |
| np.var | np.nanvar | 计算方差 |
| np.min | np.nanmin | 查找最小值 |
| np.max | np.nanmax | 查找最大值 |
| np.argmin | np.nanargmin | 查找最小值的索引 |
| np.argmax | np.nanargmax | 查找最大值的索引 |
| np.median | np.nanmedian | 计算元素的中位数 |
| np.percentile | np.nanpercentile | 计算基于元素排名的统计量 |
| np.any | N/A | 评估是否有任何元素为真 |
| np.all | N/A | 评估是否所有元素都为真 |

我们将在本书的其余部分经常看到这些聚合函数。

### 示例：美国总统的平均身高是多少？

NumPy 中可用的聚合可以作为一组值的汇总统计量。作为一个简单的例子，让我们考虑所有美国总统的身高。

这些数据在文件 *president_heights.csv* 中可用，这是一个简单的逗号分隔的标签和值列表：

```
!head -4 data/president_heights.csv
```

```
order,name,height(cm)
1,George Washington,189
2,John Adams,170
3,Thomas Jefferson,189
```

我们将使用 Pandas 包（我们将在第 3 章更全面地探讨它）来读取文件并提取此信息（注意身高以厘米为单位）。

```
import pandas as pd
data = pd.read_csv('data/president_heights.csv')
heights = np.array(data['height(cm)'])
print(heights)
```

```
[189 170 189 163 183 171 185 168 173 183 173 173 175 178 183 193
178 173
 174 183 183 168 170 178 182 180 183 178 182 188 175 179 183 193
182 183
 177 185 188 188 182 185 191 182]
```

现在我们有了这个数据数组，我们可以计算各种汇总统计量：

```
print("Mean height:      ", heights.mean())
print("Standard deviation:", heights.std())
print("Minimum height:   ", heights.min())
print("Maximum height:   ", heights.max())
```

```
Mean height:      180.04545454545453
Standard deviation: 6.983599441335736
Minimum height:   163
Maximum height:   193
```

请注意，在每种情况下，聚合操作都将整个数组缩减为一个汇总值，这为我们提供了关于值的分布。我们可能还希望计算分位数：

```
print("25th percentile:   ", np.percentile(heights, 25))
print("Median:             ", np.median(heights))
print("75th percentile:   ", np.percentile(heights, 75))
```

```
25th percentile:   174.75
Median:             182.0
75th percentile:   183.5
```

我们看到美国总统的身高中位数是182厘米，略低于六英尺。

当然，有时查看数据的视觉表示更有用，我们可以使用Matplotlib中的工具来实现（我们将在[待补充链接]中更全面地讨论Matplotlib）。例如，以下代码生成图2-3。

```
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')

plt.hist(heights)
plt.title('Height Distribution of US Presidents')
plt.xlabel('height (cm)')
plt.ylabel('number');
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_95_0.png)

图2-3. 总统身高的直方图

## 数组计算：广播

我们在前面的章节中看到，NumPy的通用函数可以用于*向量化*操作，从而消除缓慢的Python循环。本节讨论*广播*：一套规则，允许NumPy在不同大小和形状的数组之间应用二元操作（例如加法、减法、乘法等）。

### 广播简介

回想一下，对于相同大小的数组，二元操作是逐元素执行的：

```
python
import numpy as np

a = np.array([0, 1, 2])
b = np.array([5, 5, 5])
a + b

array([5, 6, 7])
```

广播允许在不同大小的数组上执行这些类型的二元操作——例如，我们可以同样轻松地将标量（将其视为零维数组）添加到数组中：

```
a + 5
```

```
array([5, 6, 7])
```

我们可以将此视为一个操作，将值5扩展或复制到数组[5, 5, 5]中，然后将结果相加。NumPy广播的优势在于，这种值的复制实际上不会发生，但当我们思考广播时，这是一个有用的心理模型。我们可以类似地将这个想法扩展到更高维度的数组。观察当我们将一维数组添加到二维数组时的结果：

```
M = np.ones((3, 3))
M
```

```
array([[1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

```
M + a
```

```
array([[1., 2., 3.],
       [1., 2., 3.],
       [1., 2., 3.]])
```

这里一维数组a被扩展或广播到第二维，以匹配M的形状。虽然这些示例相对容易理解，但更复杂的情况可能涉及两个数组的广播。考虑以下示例：

```
a = np.arange(3)
b = np.arange(3)[:, np.newaxis]
```

```
print(a)
print(b)
```

```
[0 1 2]
[[0]
 [1]
 [2]]
```

```
a + b
```

```
array([[0, 1, 2],
       [1, 2, 3],
       [2, 3, 4]])
```

就像之前我们扩展或广播一个值以匹配另一个的形状一样，这里我们扩展了*a和b*以匹配一个共同的形状，结果是一个二维数组！这些示例的几何图形在图2-4中可视化（生成此图的代码可在在线[待补充链接]中找到，并改编自astroML文档中发布的源代码。经许可使用）。

![](img/35dfe77dc27e9ce6009e9c204a349fe5_97_0.png)

浅色框代表广播的值：同样，这种额外的内存在操作过程中实际上并未分配，但从概念上想象它是有用的。

### 广播规则

NumPy中的广播遵循一套严格的规则来确定两个数组之间的交互：

- 规则1：如果两个数组的维度数不同，则维度较少的数组的形状在其前导（左侧）用1*填充*。
- 规则2：如果两个数组在任何维度上的形状不匹配，则在该维度上形状等于1的数组被扩展以匹配另一个形状。
- 规则3：如果在任何维度上大小不一致且都不等于1，则会引发错误。

为了使这些规则清晰，让我们详细考虑几个示例。

### 广播示例1

让我们看看将二维数组添加到一维数组：

```
M = np.ones((2, 3))
a = np.arange(3)
```

让我们考虑对这两个数组的操作。数组的形状是

- M.shape = (2, 3)
- a.shape = (3,)

我们根据规则1看到数组a的维度较少，因此我们在其左侧用1填充：

- M.shape -> (2, 3)
- a.shape -> (1, 3)

根据规则2，我们现在看到第一维不匹配，因此我们扩展此维度以匹配：

- M.shape -> (2, 3)
- a.shape -> (2, 3)

形状匹配，我们看到最终形状将是(2, 3)：

```
M + a

array([[1., 2., 3.],
       [1., 2., 3.]])
```

### 广播示例2

让我们看一个两个数组都需要广播的示例：

```
a = np.arange(3).reshape((3, 1))
b = np.arange(3)
```

同样，我们将首先写出数组的形状：

- a.shape = (3, 1)
- b.shape = (3,)

规则1说我们必须用1填充b的形状：

- a.shape -> (3, 1)
- b.shape -> (1, 3)

规则2告诉我们，我们将每个1升级以匹配另一个数组的相应大小：

- a.shape -> (3, 3)
- b.shape -> (3, 3)

因为结果匹配，所以这些形状是兼容的。我们可以在这里看到：

```
a + b
```

```
array([[0, 1, 2],
       [1, 2, 3],
       [2, 3, 4]])
```

### 广播示例3

现在让我们看一个两个数组不兼容的示例：

```
M = np.ones((3, 2))
a = np.arange(3)
```

这与第一个示例的情况略有不同：矩阵M被转置了。这如何影响计算？数组的形状是

- M.shape = (3, 2)
- a.shape = (3,)

同样，规则1告诉我们必须用1填充a的形状：

- M.shape -> (3, 2)
- a.shape -> (1, 3)

根据规则2，a的第一维被扩展以匹配M：

- M.shape -> (3, 2)
- a.shape -> (3, 3)

现在我们遇到了规则3——最终形状不匹配，因此这两个数组不兼容，我们可以通过尝试此操作来观察：

```
M + a
```

```
ValueError: operands could not be broadcast together with shapes (3,2) (3,)
```

注意这里潜在的混淆：你可以想象通过，比如说，在右侧而不是左侧填充a的形状来使a和M兼容。但这不是广播规则的工作方式！这种灵活性在某些情况下可能有用，但它会导致潜在的歧义区域。如果你想要右侧填充，你可以通过重塑数组来显式地完成（我们将使用“NumPy数组基础”中介绍的`np.newaxis`关键字）：

```
a[:, np.newaxis].shape

(3, 1)

M + a[:, np.newaxis]

array([[1., 1.],
       [2., 2.],
       [3., 3.]])
```

还要注意，虽然我们这里一直关注+运算符，但这些广播规则适用于*任何*二元`ufunc`。例如，这里是`logaddexp(a, b)`函数，它比朴素方法更精确地计算`log(exp(a) + exp(b))`：

```
np.logaddexp(M, a[:, np.newaxis])

array([[1.31326169, 1.31326169],
       [1.69314718, 1.69314718],
       [2.31326169, 2.31326169]])
```

有关许多可用通用函数的更多信息，请参阅“NumPy数组计算：通用函数”。

### 广播实践

广播操作构成了我们在本书中将看到的许多示例的核心。我们现在将看几个它们可能有用的简单示例。

#### 居中数组

在上一节中，我们看到通用函数允许NumPy用户消除显式编写缓慢Python循环的需要。广播扩展了这一能力。一个常见的例子是在居中数据数组时。想象你有一个包含10个观测值的数组，每个观测值由3个值组成。使用标准约定（参见[待补充链接]），我们将它存储在一个10 × 3的数组中：

```
rng = np.random.default_rng(seed=1701)
X = rng.random((10, 3))
```

我们可以使用`mean`聚合函数沿第一维计算每个特征的均值：

```
Xmean = X.mean(0)
Xmean
```

```
array([0.38503638, 0.36991443, 0.63896043])
```

现在我们可以通过减去均值来居中X数组（这是一个广播操作）：

```
X_centered = X - Xmean
```

为了仔细检查我们是否正确完成，我们可以检查居中数组的均值是否接近零：

```
X_centered.mean(0)
```

```
array([ 4.99600361e-17, -4.44089210e-17,  0.00000000e+00])
```

在机器精度范围内，均值现在为零。

#### 绘制二维函数

广播派上用场的一个地方是基于二维函数显示图像。如果我们想定义一个函数 $z = f(x, y)$，广播可用于在整个网格上计算函数：

```python
# x and y have 50 steps from 0 to 5
x = np.linspace(0, 5, 50)
y = np.linspace(0, 5, 50)[:, np.newaxis]

z = np.sin(x) ** 10 + np.cos(10 + y * x) * np.cos(x)
```

我们将使用 Matplotlib 来绘制这个二维数组（这些工具将在[链接待补充]中详细讨论）：

```python
%matplotlib inline
import matplotlib.pyplot as plt

plt.imshow(z, origin='lower', extent=[0, 5, 0, 5])
plt.colorbar();
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_103_0.png)

结果是对这个二维函数的一个引人注目的可视化。

## 比较、掩码和布尔逻辑

本节介绍如何使用布尔掩码来检查和操作 NumPy 数组中的值。当你想根据某些标准提取、修改、计数或以其他方式操作数组中的值时，就会用到掩码：例如，你可能希望统计所有大于某个值的值，或者移除所有超过某个阈值的异常值。在 NumPy 中，布尔掩码通常是完成这类任务最有效的方法。

### 示例：统计降雨天数

假设你有一组数据，代表某个城市一年中每天的降水量。例如，这里我们将使用 Pandas 加载西雅图市 2015 年的每日降雨统计数据（参见第 3 章）：

```python
import numpy as np
from vega_datasets import data

# use dataframe operations to extract rainfall as a NumPy array
rainfall_mm = np.array(
    data.seattle_weather().set_index('date')['precipitation']
    ['2015'])
len(rainfall_mm)
```

365

该数组包含 365 个值，给出了 2015 年 1 月 1 日至 12 月 31 日的每日降雨量（毫米）。

作为第一个快速可视化，让我们看看使用 Matplotlib 生成的降雨天数直方图（我们将在[链接待补充]中更全面地探讨这个工具）：

```python
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')

plt.hist(rainfall_mm, 40);
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_105_0.png)

图 2-6. 2014 年西雅图降雨量直方图

这个直方图让我们对数据的样貌有了一个大致的了解：尽管该市以多雨著称，但 2015 年西雅图绝大多数日子的测量降雨量接近于零。但这并不能很好地传达我们想看到的一些信息：例如，一年中有多少个雨天？这些雨天的平均降水量是多少？有多少天的降雨量超过 10 毫米？

### 深入挖掘数据

一种方法是手动回答这些问题：遍历数据，每次看到某个期望范围内的值时就增加一个计数器。正如本章所讨论的，这种方法效率非常低，无论是从编写代码的时间还是计算结果的时间来看都是如此。我们在“NumPy 数组的计算：通用函数”中看到，NumPy 的 ufunc 可以用来代替循环，对数组进行快速的逐元素算术运算；同样地，我们可以使用其他 ufunc 对数组进行逐元素*比较*，然后我们可以操作结果来回答我们的问题。我们现在先不讨论数据，而是讨论 NumPy 中一些使用*掩码*来快速回答这类问题的通用工具。

### 比较运算符作为 ufunc

在“NumPy 数组的计算：通用函数”中，我们介绍了 ufunc，并特别关注了算术运算符。我们看到在数组上使用 +、-、*、/ 等会导致逐元素操作。NumPy 还将比较运算符（如 <（小于）和 >（大于））实现为逐元素的 ufunc。这些比较运算符的结果始终是一个布尔数据类型的数组。所有六种标准比较操作都可用：

```python
x = np.array([1, 2, 3, 4, 5])

x < 3  # less than
array([ True,  True, False, False, False])

x > 3  # greater than
array([False, False, False,  True,  True])

x <= 3  # less than or equal
array([ True,  True,  True, False, False])

x >= 3  # greater than or equal
array([False, False,  True,  True,  True])

x != 3  # not equal
array([ True,  True, False,  True,  True])

x == 3  # equal
array([False, False,  True, False, False])
```

也可以对两个数组进行逐元素比较，并包含复合表达式：

```python
(2 * x) == (x ** 2)
```

```
array([False, True, False, False, False])
```

与算术运算符的情况一样，比较运算符在 NumPy 中被实现为 ufunc；例如，当你写 `x < 3` 时，NumPy 内部使用 `np.less(x, 3)`。比较运算符及其等效 ufunc 的总结如下：

| 运算符 | 等效 ufunc | 运算符 | 等效 ufunc |
| --- | --- | --- | --- |
| `==` | `np.equal` | `!=` | `np.not_equal` |
| `<` | `np.less` | `<=` | `np.less_equal` |
| `>` | `np.greater` | `>=` | `np.greater_equal` |

就像算术 ufunc 的情况一样，这些运算符适用于任何大小和形状的数组。这里有一个二维示例：

```python
rng = np.random.default_rng(seed=1701)
x = rng.integers(10, size=(3, 4))
x
```

```
array([[9, 4, 0, 3],
       [8, 6, 3, 1],
       [3, 7, 4, 0]])
```

```python
x < 6
```

```
array([[False, True, True, True],
       [False, False, True, True],
       [True, False, True, True]])
```

在每种情况下，结果都是一个布尔数组，NumPy 提供了许多直接的模式来处理这些布尔结果。

### 处理布尔数组

给定一个布尔数组，你可以进行许多有用的操作。我们将使用之前创建的二维数组 `x`。

```python
print(x)
```

```
[[9 4 0 3]
 [8 6 3 1]
 [3 7 4 0]]
```

### 统计条目

要统计布尔数组中 `True` 条目的数量，`np.count_nonzero` 很有用：

```python
# how many values less than 6?
np.count_nonzero(x < 6)
```

```
8
```

我们看到有八个数组条目小于 6。获取此信息的另一种方法是使用 `np.sum`；在这种情况下，`False` 被解释为 0，`True` 被解释为 1：

```python
np.sum(x < 6)
```

```
8
```

`sum()` 的好处在于，与其他 NumPy 聚合函数一样，这个求和也可以沿行或列进行：

```python
# how many values less than 6 in each row?
np.sum(x < 6, axis=1)
```

```
array([3, 2, 3])
```

这统计了矩阵每一行中小于 6 的值的数量。如果我们想快速检查是否有任何值或所有值为真，我们可以使用（你猜对了）`np.any` 或 `np.all`：

```python
# are there any values greater than 8?
np.any(x > 8)
```

```
True
```

```python
# are there any values less than zero?
np.any(x < 0)
```

```
False
```

```python
# are all values less than 10?
np.all(x < 10)
```

```
True
```

```python
# are all values equal to 6?
np.all(x == 6)
```

```
False
```

`np.all` 和 `np.any` 也可以沿特定轴使用。例如：

```python
# are all values in each row less than 8?
np.all(x < 8, axis=1)
```

```
array([False, False,  True])
```

这里第三行的所有元素都小于 8，而其他行则不是这样。

最后，一个快速提醒：正如在“聚合：最小值、最大值和中间的一切”中提到的，Python 有内置的 `sum()`、`any()` 和 `all()` 函数。这些函数的语法与 NumPy 版本不同，特别是当用于多维数组时，它们会失败或产生意外结果。请确保在这些示例中使用 `np.sum()`、`np.any()` 和 `np.all()`！

### 布尔运算符

我们已经看到如何统计，比如说，所有降雨量小于 20 毫米的天数，或者所有降雨量大于 10 毫米的天数。但如果我们想知道所有降雨量小于 20 毫米**且**大于 10 毫米的天数呢？这可以通过 Python 的*位逻辑运算符* &、|、^ 和 ~ 来实现。与标准算术运算符一样，NumPy 将这些运算符重载为 ufunc，它们在（通常是布尔）数组上逐元素工作。

例如，我们可以这样处理这类复合问题：

```python
np.sum((rainfall_mm > 10) & (rainfall_mm < 20))
```

```
16
```

所以我们看到有 16 天的降雨量在 10 到 20 毫米之间。

这里的括号很重要——因为运算符优先级规则，如果去掉括号，这个表达式将按如下方式求值，这会导致错误：

```python
rainfall_mm > (10 & rainfall_mm) < 20
```

让我们演示一个更复杂的表达式：使用德摩根定律，我们可以用不同的方式计算相同的结果：

```python
np.sum(~( (rainfall_mm <= 10) | (rainfall_mm >= 20) ))
```

```
16
```

在数组上组合比较运算符和布尔运算符可以实现各种高效的逻辑运算。

下表总结了位布尔运算符及其等效的 ufunc：

| 运算符 | 等效 ufunc | 运算符 | 等效 ufunc |
| --- | --- | --- | --- |
| & | np.bitwise_and | \| | np.bitwise_or |
| ^ | np.bitwise_xor | ~ | np.bitwise_not |

### 布尔数组作为掩码

在上一节中，我们研究了直接在布尔数组上计算的聚合操作。一个更强大的模式是使用布尔数组作为掩码，来选择数据本身的特定子集。回到我们之前的 `x` 数组，假设我们想要一个数组中所有小于，比如说，5的值：

```
x
```

```
array([[9, 4, 0, 3],
       [8, 6, 3, 1],
       [3, 7, 4, 0]])
```

我们可以很容易地获得这个条件的布尔数组，正如我们已经看到的：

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

返回的是一个一维数组，其中填充了所有满足此条件的值；换句话说，就是掩码数组为 `True` 的位置上的所有值。

然后我们可以自由地对这些值进行我们想要的操作。例如，我们可以计算一些关于西雅图降雨数据的相关统计信息：

```
# 构建所有降雨日的掩码
rainy = (rainfall_mm > 0)

# 构建所有夏季日的掩码（6月21日是第172天）
days = np.arange(365)
summer = (days > 172) & (days < 262)

print("2015年降雨日的中位降水量 (mm): ",
      np.median(rainfall_mm[rainy]))
print("2015年夏季日的中位降水量 (mm): ",
      np.median(rainfall_mm[summer]))
print("2015年夏季日的最大降水量 (mm): ",
      np.max(rainfall_mm[summer]))
print("非夏季降雨日的中位降水量 (mm):",
      np.median(rainfall_mm[rainy & ~summer]))
```

```
Median precip on rainy days in 2015 (mm):     3.8
Median precip on summer days in 2015 (mm):    0.0
Maximum precip on summer days in 2015 (mm):  32.5
Median precip on non-summer rainy days (mm):  4.1
```

通过结合布尔操作、掩码操作和聚合，我们可以非常快速地为我们的数据集回答这类问题。

### 旁注：使用关键字 and/or 与运算符 &/|

一个常见的困惑点是关键字 `and` 和 `or` 与运算符 `&` 和 `|` 之间的区别。什么时候使用前者，什么时候使用后者？

区别在于：`and` 和 `or` 评估的是*整个对象*的真假，而 `&` 和 `|` 指的是*每个对象内的位*。

当你使用 `and` 或 `or` 时，相当于要求 Python 将对象视为一个单一的布尔实体。在 Python 中，所有非零整数都将被评估为 True。因此：

```
bool(42), bool(0)

(True, False)

bool(42 and 0)

False

bool(42 or 0)

True
```

当你对整数使用 `&` 和 `|` 时，表达式会操作元素的位，将 *and* 或 *or* 应用于组成数字的各个位：

```
bin(42)

'0b101010'

bin(59)

'0b111011'

bin(42 & 59)

'0b101010'

bin(42 | 59)

'0b111011'
```

请注意，二进制表示的对应位是按顺序比较以产生结果的。

当你在 NumPy 中有一个布尔值数组时，这可以被视为一个位串，其中 1 = True，0 = False，而 & 和 | 的结果与上述类似：

```
A = np.array([1, 0, 1, 0, 1, 0], dtype=bool)
B = np.array([1, 1, 1, 0, 1, 1], dtype=bool)
A | B

array([ True,  True,  True, False,  True,  True])
```

在这些数组上使用 `or` 将尝试评估整个数组对象的真假，这不是一个明确定义的值：

```
A or B

ValueError: The truth value of an array with more than one element is
> ambiguous.
a.any() or a.all()
```

类似地，当对给定数组进行布尔表达式时，你应该使用 `|` 或 `&`，而不是 `or` 和 `and`：

```
x = np.arange(10)
(x > 4) & (x < 8)

array([False, False, False, False, False,  True,  True,  True,
       False, False])
```

尝试评估整个数组的真假将给出我们之前看到的相同 `ValueError`：

```
(x > 4) and (x < 8)
```

```
ValueError: The truth value of an array with more than one element is
> ambiguous.
a.any() or a.all()
```

所以请记住这一点：`and` 和 `or` 对整个对象执行单个布尔评估，而 `&` 和 `|` 对对象的内容（各个位或字节）执行多个布尔评估。对于布尔 NumPy 数组，后者几乎总是所需的操作。

## 花式索引

在前面的章节中，我们看到了如何使用简单索引（例如 `arr[0]`）、切片（例如 `arr[:5]`）和布尔掩码（例如 `arr[arr > 0]`）来访问和修改数组的部分内容。在本节中，我们将研究另一种风格的数组索引，称为*花式*或*向量化*索引，其中我们传递索引数组来代替单个标量。这使我们能够非常快速地访问和修改数组值的复杂子集。

### 探索花式索引

花式索引在概念上很简单：它意味着传递一个索引数组来一次访问多个数组元素。例如，考虑以下数组：

```
import numpy as np
rng = np.random.default_rng(seed=1701)

x = rng.integers(100, size=10)
print(x)

[90 40  9 30 80 67 39 15 33 79]
```

假设我们想访问三个不同的元素。我们可以这样做：

```
[x[3], x[7], x[2]]

[30, 15, 9]
```

或者，我们可以传递一个索引列表或数组来获得相同的结果：

```
ind = [3, 7, 4]
x[ind]

array([30, 15, 80])
```

当使用索引数组时，结果的形状反映了*索引数组*的形状，而不是*被索引数组*的形状：

```
ind = np.array([[3, 7],
                [4, 5]])
x[ind]

array([[30, 15],
       [80, 67]])
```

花式索引也适用于多维。考虑以下数组：

```
X = np.arange(12).reshape((3, 4))
X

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

请注意，结果中的第一个值是 X[0, 2]，第二个是 X[1, 1]，第三个是 X[2, 3]。花式索引中的索引配对遵循“数组计算：广播”中提到的所有广播规则。因此，例如，如果我们在索引中组合一个列向量和一个行向量，我们会得到一个二维结果：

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

在花式索引中，始终重要的是要记住，返回值反映的是*索引的广播形状*，而不是被索引数组的形状。

### 组合索引

为了实现更强大的操作，花式索引可以与我们见过的其他索引方案结合使用：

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

我们也可以将花式索引与切片结合：

```
X[1:, [2, 0, 1]]
```

```
array([[ 6,  4,  5],
       [10,  8,  9]])
```

我们还可以将花式索引与掩码结合：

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

花式索引的一个常见用途是从矩阵中选择行的子集。例如，我们可能有一个 $N$ 乘 $D$ 的矩阵，表示 $D$ 维空间中的 $N$ 个点，例如以下从二维正态分布中抽取的点：

```
mean = [0, 0]
cov = [[1, 2],
       [2, 5]]
```

X = rng.multivariate_normal(mean, cov, 100)
X.shape

(100, 2)

使用我们将在[链接待补充]中讨论的绘图工具，我们可以将这些点可视化为散点图：

```python
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')

plt.scatter(X[:, 0], X[:, 1]);
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_119_0.png)

让我们使用花式索引来选择20个随机点。我们将首先选择20个不重复的随机索引，然后使用这些索引从原始数组中选择一部分：

```python
indices = np.random.choice(X.shape[0], 20, replace=False)
indices

array([82, 84, 10, 55, 14, 33,  4, 16, 34, 92, 99, 64,  8, 76,
       68, 18, 59, 80, 87, 90])

selection = X[indices]  # 这里使用了花式索引
selection.shape
```

(20, 2)

现在，为了查看哪些点被选中，让我们在选中点的位置上叠加绘制大圆圈：

```python
plt.scatter(X[:, 0], X[:, 1], alpha=0.3)
plt.scatter(selection[:, 0], selection[:, 1],
            facecolor='none', edgecolor='black', s=200);
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_120_0.png)

这种策略通常用于快速划分数据集，这在统计模型验证的训练/测试分割（参见[链接待补充]）以及回答统计问题的抽样方法中经常需要。

### 使用花式索引修改值

正如花式索引可用于访问数组的部分内容一样，它也可用于修改数组的部分内容。例如，假设我们有一个索引数组，并希望将数组中对应的项设置为某个值：

```python
x = np.arange(10)
i = np.array([2, 1, 8, 4])
x[i] = 99
print(x)
```

```
[ 0 99 99 3 99 5 6 7 99 9]
```

我们可以使用任何赋值类型的运算符来实现这一点。例如：

```python
x[i] -= 10
print(x)
```

```
[ 0 89 89 3 89 5 6 7 89 9]
```

但是请注意，使用这些操作时，重复的索引可能会导致一些意想不到的结果。考虑以下情况：

```python
x = np.zeros(10)
x[[0, 0]] = [4, 6]
print(x)
```

```
[6. 0. 0. 0. 0. 0. 0. 0. 0. 0.]
```

4去哪了？这个操作的结果是首先将 x[0] 赋值为 4，然后将 x[0] 赋值为 6。当然，结果是 x[0] 包含值 6。

这很合理，但考虑这个操作：

```python
i = [2, 3, 3, 4, 4, 4]
x[i] += 1
x
```

```
array([6., 0., 1., 1., 1., 0., 0., 0., 0., 0.])
```

你可能期望 x[3] 包含值 2，x[4] 包含值 3，因为这是每个索引重复的次数。为什么不是这样呢？从概念上讲，这是因为 x[i] += 1 是 x[i] = x[i] + 1 的简写。首先计算 x[i] + 1，然后将结果赋值给 x 中的索引。考虑到这一点，重复发生的不是增量操作，而是赋值操作，这导致了相当不直观的结果。

那么，如果你想要另一种行为，即操作被重复执行呢？为此，你可以使用 ufunc 的 `at()` 方法，并执行以下操作：

```python
x = np.zeros(10)
np.add.at(x, i, 1)
print(x)
```

```
[0. 0. 1. 2. 3. 0. 0. 0. 0. 0.]
```

`at()` 方法在指定的索引（此处为 `i`）处，使用指定的值（此处为 1）就地应用给定的运算符。另一个精神上类似的方法是 ufunc 的 `reduceat()` 方法，你可以在 NumPy 文档中阅读相关内容。

### 示例：数据分箱

你可以利用这些想法来高效地对数据进行分箱，从而手动创建直方图。例如，假设我们有 1,000 个值，并希望快速找到它们落在分箱数组中的位置。我们可以使用 `ufunc.at` 来计算，如下所示：

```python
rng = np.random.default_rng(seed=1701)
x = rng.normal(size=100)

# 手动计算直方图
bins = np.linspace(-5, 5, 20)
counts = np.zeros_like(bins)

# 为每个 x 找到合适的 bin
i = np.searchsorted(bins, x)

# 将每个 bin 的计数加 1
np.add.at(counts, i, 1)
```

现在，counts 反映了每个 bin 内的点数——换句话说，就是一个直方图：

```python
# 绘制结果
plt.plot(bins, counts, drawstyle='steps');
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_123_0.png)

图 2-9. 手动计算的直方图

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

我们自己的一行算法比 NumPy 中的优化算法快两倍！怎么会这样？如果你深入研究 `np.histogram` 的源代码（你可以在 IPython 中输入 `np.histogram??` 来查看），你会发现它比我们所做的简单搜索和计数要复杂得多；这是因为 NumPy 的算法更灵活，特别是当数据点数量变大时，它被设计为具有更好的性能：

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

这个比较表明，算法效率几乎从来不是一个简单的问题。对大数据集高效的算法并不总是小数据集的最佳选择，反之亦然（参见 02.08-Sorting.ipynb#Aside:-Big-O-Notation[Big-O Notation]）。但是，自己编写这个算法的优势在于，通过理解这些基本方法，你可以使用这些构建块来扩展它，以实现一些非常有趣的自定义行为。在数据密集型应用中高效使用 Python 的一个关键是了解像 `np.histogram` 这样的通用便利例程以及它们何时适用，但也要知道在需要更具体的行为时如何利用底层功能。

## 数组排序

到目前为止，我们主要关注的是使用 NumPy 访问和操作数组数据的工具。本节涵盖了与 NumPy 数组中值排序相关的算法。这些算法是入门计算机科学课程中的热门话题：如果你曾经上过一门这样的课程，你可能做过关于*插入排序*、*选择排序*、*归并排序*、*快速排序*、*冒泡排序*等等的梦（或者，根据你的性情，可能是噩梦）。所有这些都是完成类似任务的方法：对列表或数组中的值进行排序。

例如，一个简单的*选择排序*会反复从列表中找到最小值，并进行交换，直到列表排序完成。我们只需几行 Python 代码就能实现这一点：

```python
import numpy as np

def selection_sort(x):
    for i in range(len(x)):
        swap = i + np.argmin(x[i:])
        (x[i], x[swap]) = (x[swap], x[i])
    return x

x = np.array([2, 1, 4, 3, 5])
selection_sort(x)

array([1, 2, 3, 4, 5])
```

正如任何计算机科学专业一年级学生都会告诉你的，选择排序因其简单性而有用，但对于较大的数组来说，它太慢了，不实用。对于一个包含 $N$ 个值的列表，它需要 $N$ 次循环，每次循环大约进行 $\sim N$ 次比较来找到交换值。用通常用于描述这些算法的“大 O”符号（参见 #Aside:-Big-O-Notation[Big-O Notation]）来说，选择排序平均为 $\mathcal{O}[N^2]$：如果你将列表中的项目数量加倍，执行时间将增加大约四倍。

然而，即使是选择排序也比我一直以来最喜欢的排序算法——*Bogosort*——要好得多：

```python
def bogosort(x):
    while np.any(x[:-1] > x[1:]):
        np.random.shuffle(x)
    return x
```

x = np.array([2, 1, 4, 3, 5])
bogosort(x)

array([1, 2, 3, 4, 5])

这种愚蠢的排序方法完全依赖于运气：它反复随机打乱数组，直到结果碰巧是有序的。其平均时间复杂度为 $\mathcal{O}[N \times N!]$（即 $N$ 乘以 $N$ 的阶乘），这显然——绝不应该用于任何实际计算。

幸运的是，Python 内置的排序算法比刚才展示的两种简单算法*高效*得多。我们将首先介绍 Python 的内置函数，然后看看 NumPy 中包含的、针对 NumPy 数组优化的例程。

### NumPy 中的快速排序：`np.sort` 和 `np.argsort`

虽然 Python 有内置的 `sort` 和 `sorted` 函数来处理列表，但我们这里不讨论它们，因为 NumPy 的 `np.sort` 函数对我们来说更高效、更实用。默认情况下，`np.sort` 使用 $\mathcal{O}[N \log N]$ 的*快速排序*算法，不过*归并排序*和*堆排序*也可用。对于大多数应用，默认的快速排序已经绰绰有余。

要返回数组的排序版本而不修改输入，可以使用 `np.sort`：

```
x = np.array([2, 1, 4, 3, 5])
np.sort(x)

array([1, 2, 3, 4, 5])
```

如果你更喜欢就地排序数组，可以改用数组的 `sort` 方法：

```
x.sort()
print(x)

[1 2 3 4 5]
```

一个相关的函数是 `argsort`，它返回的是排序后元素的*索引*：

```
x = np.array([2, 1, 4, 3, 5])
i = np.argsort(x)
print(i)

[1 0 3 2 4]
```

这个结果的第一个元素给出了最小元素的索引，第二个值给出了第二小元素的索引，依此类推。如果需要，这些索引随后可以（通过花式索引）用来构建排序后的数组：

```
x[i]

array([1, 2, 3, 4, 5])
```

### 沿行或列排序

NumPy 排序算法的一个有用特性是能够使用 `axis` 参数沿多维数组的特定行或列进行排序。例如：

```
rng = np.random.default_rng(seed=42)
X = rng.integers(0, 10, (4, 6))
print(X)

[[0 7 6 4 4 8]
 [0 6 2 0 5 9]
 [7 7 7 7 5 1]
 [8 4 5 3 1 9]]
```

```
# 对 X 的每一列进行排序
np.sort(X, axis=0)

array([[0, 4, 2, 0, 1, 1],
       [0, 6, 5, 3, 4, 8],
       [7, 7, 6, 4, 5, 9],
       [8, 7, 7, 7, 5, 9]])
```

```
# 对 X 的每一行进行排序
np.sort(X, axis=1)

array([[0, 4, 4, 6, 7, 8],
       [0, 0, 2, 5, 6, 9],
       [1, 5, 7, 7, 7, 7],
       [1, 3, 4, 5, 8, 9]])
```

请记住，这会将每一行或每一列视为一个独立的数组，行或列值之间的任何关系都将丢失！

### 部分排序：分区

有时我们并不关心对整个数组进行排序，而只是想找到数组中最小的 $k$ 个值。NumPy 在 `np.partition` 函数中提供了这个功能。`np.partition` 接受一个数组和一个数字 $K$；结果是一个新数组，其中最小的 $K$ 个值位于分区的左侧，其余值位于右侧，顺序任意：

```
x = np.array([7, 2, 3, 1, 6, 5, 4])
np.partition(x, 3)

array([2, 1, 3, 4, 6, 5, 7])
```

请注意，结果数组中的前三个值是数组中最小的三个，其余数组位置包含剩余的值。在两个分区内部，元素的顺序是任意的。

类似于排序，我们可以沿多维数组的任意轴进行分区：

```
np.partition(X, 2, axis=1)

array([[0, 4, 4, 7, 6, 8],
       [0, 0, 2, 6, 5, 9],
       [1, 5, 7, 7, 7, 7],
       [1, 3, 4, 5, 8, 9]])
```

结果是一个数组，其中每一行的前两个位置包含该行的最小值，其余值填充剩余位置。

最后，正如存在计算排序索引的 `np.argsort` 一样，也存在计算分区索引的 `np.argpartition`。我们将在下一节中看到它的实际应用。

### 示例：k-近邻

让我们快速看看如何使用这个 `argsort` 函数沿多个轴来找到一组点中每个点的最近邻。我们将首先在二维平面上创建 10 个随机点。按照标准惯例，我们将它们排列成一个 10 × 2 的数组：

```
X = rng.random((10, 2))
```

为了了解这些点的样子，让我们快速绘制一个散点图：

```
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')
plt.scatter(X[:, 0], X[:, 1], s=100);
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_130_0.png)

图 2-10. k-近邻示例中的点可视化

现在我们将计算每对点之间的距离。回想一下，两点之间的平方距离是每个维度上差值的平方和；使用 NumPy 提供的高效广播（“数组计算：广播”）和聚合（“聚合：最小值、最大值及一切”）例程，我们可以用一行代码计算出平方距离矩阵：

```
dist_sq = np.sum((X[:, np.newaxis] - X[np.newaxis, :]) ** 2,
                  axis=-1)
```

这个操作包含了很多内容，如果你不熟悉 NumPy 的广播规则，可能会有点困惑。当你遇到这样的代码时，将其分解为各个步骤会很有帮助：

```
# 对于每一对点，计算它们坐标之间的差异
differences = X[:, np.newaxis] - X[np.newaxis, :]
differences.shape

(10, 10, 2)

# 对坐标差异求平方
sq_differences = differences ** 2
sq_differences.shape

(10, 10, 2)

# 对坐标差异求和以得到平方距离
dist_sq = sq_differences.sum(-1)
dist_sq.shape

(10, 10)
```

作为对我们逻辑的快速检查，我们应该看到这个矩阵的对角线（即每个点到自身的距离集合）全部为零：

```
dist_sq.diagonal()

array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0.])
```

有了成对的平方距离，我们现在可以使用 `np.argsort` 沿每一行进行排序。最左边的列将给出最近邻的索引：

```
nearest = np.argsort(dist_sq, axis=1)
print(nearest)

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

请注意，第一列按顺序给出了数字 0 到 9：这是因为每个点最近的邻居是它自己，正如我们所预期的那样。

通过在这里使用完全排序，我们实际上做了比需要更多的工作。如果我们只对最近的 $k$ 个邻居感兴趣，我们只需要对每一行进行分区，使得最小的 $k + 1$ 个平方距离排在前面，更大的距离填充数组的剩余位置。我们可以使用 `np.argpartition` 函数来完成：

```
K = 2
nearest_partition = np.argpartition(dist_sq, K + 1, axis=1)
```

为了可视化这个邻居网络，让我们快速绘制这些点以及从每个点到其两个最近邻的连接线：

```
plt.scatter(X[:, 0], X[:, 1], s=100)

# 从每个点向其两个最近邻绘制连线
K = 2

for i in range(X.shape[0]):
    for j in nearest_partition[i, :K+1]:
        # 从 X[i] 到 X[j] 绘制一条线
        # 使用一些 zip 技巧来实现：
        plt.plot(*zip(X[j], X[i]), color='black')
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_132_0.png)

图 2-11. 每个点的邻居可视化

图中的每个点都有线连接到它的两个最近邻。乍一看，有些点有超过两条线从它们延伸出来可能显得奇怪：这是因为如果点 A 是点 B 的两个最近邻之一，这并不一定意味着点 B 是点 A 的两个最近邻之一。

尽管这种方法的广播和逐行排序可能看起来不如编写循环那么直接，但事实证明这是一种非常在Python中处理这类数据的高效方式。你可能会想通过手动循环遍历数据并逐个排序每组邻域来进行相同类型的操作，但这几乎肯定会比我们使用的向量化版本算法更慢。这种方法的美妙之处在于，它的编写方式与输入数据的大小无关：我们同样可以轻松地计算100个或1,000,000个点在任意维度上的邻域，而代码看起来是一样的。

最后，我要指出，当进行非常大规模的最近邻搜索时，存在基于树和/或近似的算法，其扩展性可以达到$\mathcal{O}[N \log N]$或更好，而不是暴力算法的$\mathcal{O}[N^2]$。其中一个例子是KD-树，[在Scikit-learn中实现](https://scikit-learn.org/stable/modules/neighbors.html#k-d-tree)。

### 旁注：大O表示法

大O表示法是一种描述算法所需操作数量如何随输入规模增长而扩展的方法。要正确使用它，需要深入计算机科学理论领域，并仔细区分它与相关的小o表示法、大$\Theta$表示法、大$\Omega$表示法，以及可能的许多混合变体。虽然这些区别增加了关于算法扩展性陈述的精确性，但在计算机科学理论考试和学究式博客评论者的言论之外，实践中很少看到这种区分。在数据科学领域，更常见的是对大O表示法的一种不那么严格的使用：作为算法扩展性的通用（即使不精确的）描述。在此向理论家和学究们致歉，这正是我们在本书中将采用的解释。

在这个宽松的意义上，大O表示法告诉你，随着数据量的增加，你的算法将花费多少时间。如果你有一个$\mathcal{O}[N]$（读作“$N$阶”）算法，处理长度为$N=1,000$的列表需要1秒，那么你应该预期处理长度为$N=5,000$的列表大约需要5秒。如果你有一个$\mathcal{O}[N^2]$（读作“$N$平方阶”）算法，处理$N=1000$需要1秒，那么你应该预期处理$N=5000$大约需要25秒。

就我们的目的而言，$N$通常表示数据集大小的某个方面（点数、维度数等）。当试图分析数十亿或数万亿个样本时，$\mathcal{O}[N]$和$\mathcal{O}[N^2]$之间的差异可能决定你分析的成败！

请注意，大O表示法本身并不能告诉你计算的实际挂钟时间，而只能告诉你当你改变$N$时它的扩展性如何。通常，例如，$\mathcal{O}[N]$算法被认为比$\mathcal{O}[N^2]$算法具有更好的扩展性，这是有充分理由的。但特别是对于小数据集，具有更好扩展性的算法可能并不更快。例如，在给定问题中，一个$\mathcal{O}[N^2]$算法可能需要0.01秒，而一个“更好”的$\mathcal{O}[N]$算法可能需要1秒。然而，将$N$扩大1000倍，$\mathcal{O}[N]$算法将胜出。

## 结构化数据：NumPy的结构化数组

虽然我们的数据通常可以很好地用同质值数组来表示，但有时情况并非如此。本节演示了NumPy的*结构化数组*和*记录数组*的使用，它们为复合、异构数据提供了高效的存储。虽然这里展示的模式对于简单操作很有用，但这类场景通常适合使用Pandas的*Dataframes*，我们将在第3章中探讨。

```python
import numpy as np
```

假设我们有关于若干人的几类数据（比如，姓名、年龄和体重），我们希望将这些值存储起来以在Python程序中使用。可以将它们存储在三个单独的数组中：

```python
name = ['Alice', 'Bob', 'Cathy', 'Doug']
age = [25, 45, 37, 19]
weight = [55.0, 85.5, 68.0, 61.5]
```

但这有点笨拙。这里没有任何东西告诉我们这三个数组是相关的；NumPy的结构化数组允许我们更自然地做到这一点，使用单个结构来存储所有这些数据。

回想一下，我们之前使用这样的表达式创建了一个简单数组：

```python
x = np.zeros(4, dtype=int)
```

我们可以类似地使用复合数据类型规范创建一个结构化数组：

```python
# Use a compound data type for structured arrays
data = np.zeros(4, dtype={'names':('name', 'age', 'weight'),
                        'formats':('U10', 'i4', 'f8')})
print(data.dtype)
```

```
[('name', '<U10'), ('age', '<i4'), ('weight', '<f8')]
```

这里'U10'翻译为“最大长度为10的Unicode字符串”，'i4'翻译为“4字节（即32位）整数”，'f8'翻译为“8字节（即64位）浮点数”。我们将在下一节讨论这些类型代码的其他选项。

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
# Get all names
data['name']

array(['Alice', 'Bob', 'Cathy', 'Doug'], dtype='<U10')

# Get first row of data
data[0]

('Alice', 25, 55.)

# Get the name from the last row
data[-1]['name']

'Doug'
```

使用布尔掩码，这甚至允许你进行一些更复杂的操作，例如按年龄过滤：

```python
# Get names where age is under 30
data[data['age'] < 30]['name']

array(['Alice', 'Doug'], dtype='<U10')
```

如果你想进行比这些更复杂的操作，你可能应该考虑使用Pandas包，这将在下一章介绍。正如我们将看到的，Pandas提供了一个`Dataframe`对象，这是一个建立在NumPy数组之上的结构，提供了各种有用的数据操作功能，类似于我们在这里展示的内容，以及更多更多。

### 探索结构化数组的创建

结构化数组数据类型可以通过多种方式指定。早些时候，我们看到了字典方法：

```python
np.dtype({'names':('name', 'age', 'weight'),
          'formats':('U10', 'i4', 'f8')})
```

```
dtype([('name', '<U10'), ('age', '<i4'), ('weight', '<f8')])
```

为了清晰起见，数值类型可以使用Python类型或NumPy dtypes来指定：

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

缩短的字符串格式代码可能不是立即直观的，但它们建立在简单的原则之上。第一个（可选）字符是<或>，分别表示“小端序”或“大端序”，并指定有效位的排序约定。下一个字符指定数据类型：字符、字节、整数、浮点数等（见下表）。最后一个或多个字符表示对象的大小（以字节为单位）。

| 字符 | 描述 | 示例 |
| :--- | :--- | :--- |
| 'b' | 字节 | np.dtype('b') |
| 'i' | 有符号整数 | np.dtype('i4') == np.int32 |
| 'u' | 无符号整数 | np.dtype('u1') == np.uint8 |
| 'f' | 浮点数 | np.dtype('f8') == np.float64 |
| 'c' | 复数浮点数 | np.dtype('c16') == np.complex128 |
| 'S', 'a' | 字符串 | np.dtype('S5') |
| 'U' | Unicode字符串 | np.dtype('U') == np.str_ |
| 'V' | 原始数据（void） | np.dtype('V') == np.void |

### 更高级的复合类型

可以定义更高级的复合类型。例如，你可以创建一个类型，其中每个元素包含一个值数组或矩阵。这里，我们将创建一个数据类型，其`mat`组件由一个3×3浮点矩阵组成：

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

现在，X 数组中的每个元素都包含一个 id 和一个 3 × 3 矩阵。为什么你会选择使用它，而不是一个简单的多维数组，或者一个 Python 字典呢？一个原因是，这种 NumPy dtype 可以直接映射到 C 结构体定义，因此包含数组内容的缓冲区可以在适当编写的 C 程序中直接访问。如果你发现自己正在编写一个 Python 接口，用于操作结构化数据的遗留 C 或 Fortran 库，那么结构化数组可以提供一个强大的接口。

### RecordArrays：别具一格的结构化数组

NumPy 还提供了 `np.recarray` 类，它与刚才描述的结构化数组几乎完全相同，但有一个额外的功能：字段可以作为属性访问，而不是作为字典键。回想一下，我们之前通过以下方式访问年龄：

```
data['age']

array([25, 45, 37, 19], dtype=int32)
```

如果我们把数据视为记录数组，就可以用更少的按键来访问它：

```
data_rec = data.view(np.recarray)
data_rec.age

array([25, 45, 37, 19], dtype=int32)
```

缺点是，对于记录数组，访问字段时会有一些额外的开销，即使使用相同的语法也是如此：

```
%timeit data['age']
%timeit data_rec['age']
%timeit data_rec.age

121 ns ± 1.4 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
2.41 µs ± 15.7 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
3.98 µs ± 20.5 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
```

更方便的表示法是否值得这点（轻微的）开销，将取决于你自己的应用。

### 转向 Pandas

本节关于结构化和记录数组的内容特意放在本章末尾，因为它能很好地引出我们将要介绍的下一个包：Pandas 包。了解像这里讨论的结构化数组这样的知识在某些情况下很有用，特别是当你使用 NumPy 数组映射到 C、Fortran 或其他语言的二进制数据格式时。对于日常的结构化数据使用，Pasdas 包是一个好得多的选择，我们将在接下来的章节中深入讨论它。

# 第 3 章. 使用 Pandas 进行数据操作

> **致早期发布读者的说明**

通过早期发布电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始、未经编辑的内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 1 章。你可以在 [GitHub](https://github.com) 上找到初步的代码和笔记本文件。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的材料，请联系编辑 [jleonard@oreilly.com](mailto:jleonard@oreilly.com)。

在上一章中，我们深入探讨了 NumPy 及其 `ndarray` 对象，它为 Python 中的密集类型化数组提供了高效的存储和操作。在这里，我们将基于这些知识，详细研究 Pandas 库提供的数据结构。Pandas 是一个构建在 NumPy 之上的较新的包，它提供了 `DataFrame` 的高效实现。`DataFrames` 本质上是带有附加行和列标签的多维数组，通常具有异构类型和/或缺失数据。除了为带标签的数据提供方便的存储接口外，Pandas 还实现了许多强大的数据操作，这些操作对于数据库框架和电子表格程序的用户来说都很熟悉。

正如我们所看到的，NumPy 的 `ndarray` 数据结构为数值计算任务中常见的那种干净、组织良好的数据提供了基本功能。虽然它很好地实现了这一目的，但当我们需要更大的灵活性（例如，为数据附加标签、处理缺失数据等）以及尝试那些不能很好地映射到逐元素广播的操作（例如，分组、透视等）时，它的局限性就变得明显了，而这些操作都是分析我们周围世界中以多种形式存在的、结构不那么规整的数据的重要组成部分。Pandas，特别是它的 `Series` 和 `DataFrame` 对象，建立在 NumPy 数组结构之上，为这些占据数据科学家大部分时间的“数据整理”任务提供了高效的访问方式。

在本章中，我们将重点介绍有效使用 `Series`、`DataFrame` 和相关结构的机制。我们将在适当的时候使用来自真实数据集的示例，但这些示例不一定是重点。

## 安装和使用 Pandas

在你的系统上安装 Pandas 需要先安装 NumPy，并且如果从源代码构建库，则需要适当的工具来编译 Pandas 所基于的 C 和 Cython 源代码。有关此安装的详细信息，请参阅 [Pandas 文档](https://pandas.pydata.org/docs/getting_started/install.html)。如果你遵循了[前言](https://www.oreilly.com/library/view/python-data-science/9781492037651/preface01.html)中概述的建议并使用了 Anaconda 堆栈，那么你已经安装了 Pandas。

一旦安装了 Pandas，你就可以导入它并检查版本：

```
python
import pandas
pandas.__version__



'1.3.5'
```

就像我们通常使用别名 `np` 导入 NumPy 一样，我们将使用别名 `pd` 导入 Pandas：

```
python
import pandas as pd
```

这种导入约定将在本书的剩余部分中使用。

## 关于内置文档的提醒

在阅读本章时，不要忘记 IPython 使你能够快速探索包的内容（使用 Tab 补全功能）以及各种函数的文档（使用 `?` 字符）。（如果你需要复习，请参阅“IPython 中的帮助和文档”。）

例如，要显示 pandas 命名空间的所有内容，你可以输入

```
In [3]: pd.<TAB>
```

要显示 Pandas 的内置文档，你可以使用：

```
In [4]: pd?
```

更详细的文档，以及教程和其他资源，可以在 http://pandas.pydata.org/ 找到。

## 介绍 Pandas 对象

在最基本的层面上，Pandas 对象可以被视为 NumPy 结构化数组的增强版本，其中行和列是用标签而不是简单的整数索引来标识的。正如我们将在本章中看到的，Pandas 在基本数据结构之上提供了大量有用的工具、方法和功能，但接下来的几乎所有内容都需要理解这些结构是什么。因此，在我们进一步深入之前，让我们先介绍这三个基本的 Pandas 数据结构：Series、DataFrame 和 Index。

我们将以标准的 NumPy 和 Pandas 导入开始我们的代码会话：

```
import numpy as np
import pandas as pd
```

### Pandas Series 对象

Pandas Series 是一个带索引的一维数据数组。它可以如下从列表或数组创建：

```
data = pd.Series([0.25, 0.5, 0.75, 1.0])
data
```

```
0    0.25
1    0.50
2    0.75
3    1.00
dtype: float64
```

Series 将一系列值与一个显式的索引序列结合起来，我们可以通过 `values` 和 `index` 属性来访问它们。这些值就是一个熟悉的 NumPy 数组：

```
data.values
```

```
array([0.25, 0.5 , 0.75, 1.  ])
```

索引是一个类似数组的对象，类型为 `pd.Index`，我们稍后会更详细地讨论它。

```
data.index
```

```
RangeIndex(start=0, stop=4, step=1)
```

与 NumPy 数组一样，可以通过熟悉的 Python 方括号表示法通过关联的索引访问数据：

```
data[1]

0.5

data[1:3]

1    0.50
2    0.75
dtype: float64
```

然而，正如我们将看到的，Pandas `Series` 比它所模拟的一维 NumPy 数组要通用和灵活得多。

#### Series 作为通用的 NumPy 数组

从我们目前所看到的，`Series` 对象可能看起来基本上可以与一维 NumPy 数组互换。本质区别在于，NumPy 数组有一个*隐式定义*的整数索引用于访问值，而 Pandas `Series` 有一个与值关联的*显式定义*的索引。
这种显式的索引定义赋予了 `Series` 对象额外的能力。例如，索引不必是整数，而可以由任何所需类型的值组成。例如，如果我们愿意，可以使用字符串作为索引：

```
data = pd.Series([0.25, 0.5, 0.75, 1.0],
                 index=['a', 'b', 'c', 'd'])
data

a    0.25
b    0.50
c    0.75
d    1.00
dtype: float64
```

项目访问按预期工作：

```
data['b']

0.5
```

我们甚至可以使用不连续或非顺序的索引：

```
data = pd.Series([0.25, 0.5, 0.75, 1.0],
                 index=[2, 5, 3, 7])
data

2    0.25
5    0.50
3    0.75
7    1.00
dtype: float64

data[5]

0.5
```

#### Series 作为专用的字典

这样看来，你可以将 Pandas 的 `Series` 视为 Python 字典的一种特化形式。字典是一种将任意键映射到任意值集合的结构，而 `Series` 则是将类型化的键映射到类型化值集合的结构。这种类型化很重要：正如 NumPy 数组背后的类型特定编译代码使其在某些操作上比 Python 列表更高效，Pandas `Series` 的类型信息也使其在某些操作上比 Python 字典更高效。

通过直接从 Python 字典构建 `Series` 对象，`Series` 与字典的类比可以变得更加清晰。以下是根据 2020 年人口普查得出的美国人口最多的五个州：

```
population_dict = {'California': 39538223, 'Texas': 29145505,
                  'Florida': 21538187, 'New York': 20201249,
                  'Pennsylvania': 13002700}
population = pd.Series(population_dict)
population
```

```
California       39538223
Texas            29145505
Florida          21538187
New York         20201249
Pennsylvania     13002700
dtype: int64
```

由此，可以执行典型的字典式项访问：

```
population['California']
```

```
39538223
```

然而，与字典不同的是，`Series` 还支持数组式操作，例如切片：

```
population['California':'Florida']
```

```
California       39538223
Texas            29145505
Florida          21538187
dtype: int64
```

我们将在“数据索引与选择”中讨论 Pandas 索引和切片的一些特殊之处。

#### 构造 Series 对象

我们已经看到了几种从头构建 Pandas `Series` 的方法；它们都是以下形式的某种版本：

```
pd.Series(data, index=index)
```

其中 `index` 是一个可选参数，`data` 可以是多种实体之一。
例如，`data` 可以是列表或 NumPy 数组，此时 `index` 默认为整数序列：

```
pd.Series([2, 4, 6])
```

```
0    2
1    4
2    6
dtype: int64
```

`data` 可以是标量，它会重复填充以填充指定的索引：

```
pd.Series(5, index=[100, 200, 300])
```

```
100    5
200    5
300    5
dtype: int64
```

`data` 可以是字典，此时 `index` 默认为字典的键：

```
pd.Series({2:'a', 1:'b', 3:'c'})
```

```
2    a
1    b
3    c
dtype: object
```

在每种情况下，都可以显式设置索引以控制顺序或使用的键子集：

```
pd.Series({2:'a', 1:'b', 3:'c'}, index=[1, 2])
```

```
1    b
2    a
dtype: object
```

### Pandas DataFrame 对象

Pandas 中的下一个基本结构是 `DataFrame`。与上一节讨论的 `Series` 对象类似，`DataFrame` 可以被视为 NumPy 数组的泛化，或者是 Python 字典的特化。我们现在将从这两个角度来审视它。

#### DataFrame 作为泛化的 NumPy 数组

如果 `Series` 是具有显式索引的一维数组的类比，那么 `DataFrame` 就是具有显式行和列索引的二维数组的类比。正如你可以将二维数组视为对齐的一维列的有序序列一样，你也可以将 `DataFrame` 视为对齐的 `Series` 对象的序列。这里，“对齐”意味着它们共享相同的索引。

为了演示这一点，让我们首先构建一个新的 `Series`，列出上一节讨论的五个州的面积（单位：平方公里）：

```
area_dict = {'California': 423967, 'Texas': 695662, 'Florida': 170312,
            'New York': 141297, 'Pennsylvania': 119280}
area = pd.Series(area_dict)
area
```

```
California      423967
Texas           695662
Florida         170312
New York        141297
Pennsylvania    119280
dtype: int64
```

现在我们有了这个以及之前的 `population` `Series`，我们可以使用字典来构建一个包含这些信息的单一二维对象：

```
states = pd.DataFrame({'population': population,
                      'area': area})
states
```

| | population | area |
|---|---|---|
| California | 39538223 | 423967 |
| Texas | 29145505 | 695662 |
| Florida | 21538187 | 170312 |
| New York | 20201249 | 141297 |
| Pennsylvania | 13002700 | 119280 |

与 `Series` 对象一样，`DataFrame` 有一个 `index` 属性，用于访问索引标签：

```
states.index

Index(['California', 'Texas', 'Florida', 'New York', 'Pennsylvania'],
      dtype='object')
```

此外，`DataFrame` 有一个 `columns` 属性，它是一个保存列标签的 `Index` 对象：

```
states.columns

Index(['population', 'area'], dtype='object')
```

因此，`DataFrame` 可以被视为二维 NumPy 数组的泛化，其中行和列都有一个泛化的索引用于访问数据。

#### DataFrame 作为特化的字典

类似地，我们也可以将 `DataFrame` 视为字典的特化。字典将键映射到值，而 `DataFrame` 将列名映射到列数据的 `Series`。例如，请求 `'area'` 属性会返回包含我们之前看到的面积的 `Series` 对象：

```
states['area']

California       423967
Texas            695662
Florida          170312
New York         141297
Pennsylvania     119280
Name: area, dtype: int64
```

注意这里可能引起混淆的一点：在二维 NumPy 数组中，`data[0]` 将返回第一*行*。对于 `DataFrame`，`data['col0']` 将返回第一*列*。因此，将 `DataFrame` 视为泛化的字典可能比视为泛化的数组更好，尽管这两种看待方式都有用。我们将在“数据索引与选择”中探讨更灵活的 `DataFrame` 索引方法。

#### 构造 DataFrame 对象

Pandas `DataFrame` 可以通过多种方式构造。这里我们将给出几个例子。

##### 从单个 Series 对象

`DataFrame` 是 `Series` 对象的集合，单列 `DataFrame` 可以从单个 `Series` 构造：

```
pd.DataFrame(population, columns=['population'])
```

| | population |
|---|---|
| California | 39538223 |
| Texas | 29145505 |
| Florida | 21538187 |
| New York | 20201249 |
| Pennsylvania | 13002700 |

##### 从字典列表

任何字典列表都可以转换为 `DataFrame`。我们将使用一个简单的列表推导式来创建一些数据：

```
data = [{'a': i, 'b': 2 * i}
        for i in range(3)]
pd.DataFrame(data)
```

| | a | b |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 1 | 2 |
| 2 | 2 | 4 |

即使字典中缺少某些键，Pandas 也会用 `NaN`（即“非数字”）值填充它们：

```
pd.DataFrame([{'a': 1, 'b': 2}, {'b': 3, 'c': 4}])
```

| | a | b | c |
|---|---|---|---|
| 0 | 1.0 | 2 | NaN |
| 1 | NaN | 3 | 4.0 |

##### 从 Series 对象的字典

正如我们之前看到的，`DataFrame` 也可以从 `Series` 对象的字典构造：

```
pd.DataFrame({'population': population,
               'area': area})
```

| | population | area |
|---|---|---|
| California | 39538223 | 423967 |
| Texas | 29145505 | 695662 |
| Florida | 21538187 | 170312 |
| New York | 20201249 | 141297 |
| Pennsylvania | 13002700 | 119280 |

##### 从二维 NumPy 数组

给定一个二维数据数组，我们可以创建一个具有任何指定列名和索引名的 `DataFrame`。如果省略，将为每个使用整数索引：

```
pd.DataFrame(np.random.rand(3, 2),
             columns=['foo', 'bar'],
             index=['a', 'b', 'c'])
```

| | foo | bar |
|---|---|---|
| a | 0.471098 | 0.317396 |
| b | 0.614766 | 0.305971 |
| c | 0.533596 | 0.512377 |

##### 从 NumPy 结构化数组

我们在“结构化数据：NumPy 的结构化数组”中介绍了结构化数组。Pandas `DataFrame` 的操作方式与结构化数组非常相似，可以直接从结构化数组创建：

```
A = np.zeros(3, dtype=[('A', 'i8'), ('B', 'f8')])
A
```

```
array([(0, 0.), (0, 0.), (0, 0.)], dtype=[('A', '<i8'), ('B', '<f8')])
```

```
pd.DataFrame(A)
```

| | A | B |
|---|---|---|
| 0 | 0 | 0.0 |
| 1 | 0 | 0.0 |
| 2 | 0 | 0.0 |

### Pandas 索引对象

我们在此已经看到，`Series` 和 `DataFrame` 对象都包含一个显式的 `index`，它允许你引用和修改数据。这个 `Index` 对象本身就是一个有趣的结构，它可以被视为一个*不可变数组*或一个*有序集合*（技术上是一个多重集，因为 `Index` 对象可能包含重复值）。这些视角在 `Index` 对象可用的操作中产生了一些有趣的结果。作为一个简单的例子，让我们从一个整数列表构建一个 `Index`：

```
ind = pd.Index([2, 3, 5, 7, 11])
ind

Int64Index([2, 3, 5, 7, 11], dtype='int64')
```

#### 索引作为不可变数组

`Index` 在许多方面的操作类似于数组。例如，我们可以使用标准的 Python 索引表示法来检索值或切片：

```
ind[1]

3

ind[:2]

Int64Index([2, 5, 11], dtype='int64')
```

`Index` 对象还具有许多从 NumPy 数组中熟悉的属性：

```
print(ind.size, ind.shape, ind.ndim, ind.dtype)

5 (5,) 1 int64
```

`Index` 对象和 NumPy 数组之间的一个区别是索引是不可变的——也就是说，它们不能通过正常方式修改：

```
ind[1] = 0

TypeError: Index does not support mutable operations
```

这种不可变性使得在多个 `DataFrame` 和数组之间共享索引更加安全，避免了因无意中修改索引而产生副作用的可能性。

#### 索引作为有序集合

Pandas 对象旨在促进跨数据集的操作，例如连接，这些操作依赖于集合算术的许多方面。`Index` 对象遵循 Python 内置 `set` 数据结构使用的许多约定，因此可以以熟悉的方式计算并集、交集、差集和其他组合：

```
indA = pd.Index([1, 3, 5, 7, 9])
indB = pd.Index([2, 3, 5, 7, 11])

indA.intersection(indB)

Int64Index([3, 5, 7], dtype='int64')

indA.union(indB)

Int64Index([1, 2, 3, 5, 7, 9, 11], dtype='int64')

indA.symmetric_difference(indB)

Int64Index([1, 2, 9, 11], dtype='int64')
```

## 数据索引与选择

在第 2 章中，我们详细研究了访问、设置和修改 NumPy 数组中值的方法和工具。这些包括索引（例如 `arr[2, 1]`）、切片（例如 `arr[:, 1:5]`）、掩码（例如 `arr[arr > 0]`）、花式索引（例如 `arr[0, [1, 5]]`）以及它们的组合（例如 `arr[:, [1, 5]]`）。在这里，我们将研究在 Pandas `Series` 和 `DataFrame` 对象中访问和修改值的类似方法。如果你使用过 NumPy 模式，Pandas 中的相应模式会感觉非常熟悉，尽管有一些怪癖需要注意。

我们将从一维 `Series` 对象的简单情况开始，然后转向更复杂的二维 `DataFrame` 对象。

### Series 中的数据选择

正如我们在上一节中看到的，`Series` 对象在许多方面表现得像一维 NumPy 数组，在许多方面又像标准的 Python 字典。如果我们记住这两个重叠的类比，将有助于我们理解这些数组中的数据索引和选择模式。

#### Series 作为字典

与字典类似，`Series` 对象提供从键集合到值集合的映射：

```
import pandas as pd
data = pd.Series([0.25, 0.5, 0.75, 1.0],
                index=['a', 'b', 'c', 'd'])
data

a    0.25
b    0.50
c    0.75
d    1.00
dtype: float64

data['b']

0.5
```

我们还可以使用类似字典的 Python 表达式和方法来检查键/索引和值：

```
'a' in data

True
```

```
data.keys()

Index(['a', 'b', 'c', 'd'], dtype='object')
```

```
list(data.items())

[('a', 0.25), ('b', 0.5), ('c', 0.75), ('d', 1.0)]
```

Series 对象也可以使用类似字典的语法进行修改。就像你可以通过赋值给新键来扩展字典一样，你可以通过赋值给新索引值来扩展 Series：

```
data['e'] = 1.25
data

a    0.25
b    0.50
c    0.75
d    1.00
e    1.25
dtype: float64
```

这种对象的易变性是一个方便的特性：在底层，Pandas 正在对可能需要发生的内存布局和数据复制做出决策；用户通常不需要担心这些问题。

#### Series 作为一维数组

Series 建立在这种类似字典的接口之上，并通过与 NumPy 数组相同的基本机制提供数组风格的项目选择——即切片、掩码和花式索引。以下是这些示例：

```
# 通过显式索引切片
data['a':'c']

a    0.25
b    0.50
c    0.75
dtype: float64
```

```
# 通过隐式整数索引切片
data[0:2]

a    0.25
b    0.50
dtype: float64
```

```
# 掩码
data[(data > 0.3) & (data < 0.8)]

b    0.50
c    0.75
dtype: float64
```

```
## 花式索引
data[['a', 'e']]

a    0.25
e    1.25
dtype: float64
```

其中，切片可能是最令人困惑的来源。请注意，当使用显式索引切片（即 `data['a' : 'c']`）时，最终索引*包含*在切片中，而当使用隐式索引切片（即 `data[0:2]`）时，最终索引*不包含*在切片中。

#### 索引器：loc 和 iloc

这些切片和索引约定可能成为混淆的来源。例如，如果你的 `Series` 具有显式整数索引，像 `data[1]` 这样的索引操作将使用显式索引，而像 `data[1:3]` 这样的切片操作将使用隐式的 Python 风格索引。

```
python
data = pd.Series(['a', 'b', 'c'], index=[1, 3, 5])
data

1    a
3    b
5    c
dtype: object
```

```
python
# 索引时使用显式索引
data[1]

'a'
```

```
python
# 切片时使用隐式索引
data[1:3]

3    b
5    c
dtype: object
```

由于整数索引情况下存在这种潜在的混淆，Pandas 提供了一些特殊的 *indexer* 属性，这些属性显式地暴露了某些索引方案。它们不是功能方法，而是暴露 `Series` 中数据特定切片接口的属性。

首先，`loc` 属性允许始终引用显式索引的索引和切片：

```
python
data.loc[1]

'a'
```

```
python
data.loc[1:3]

1    a
3    b
dtype: object
```

`iloc` 属性允许始终引用隐式 Python 风格索引的索引和切片：

```
python
data.iloc[1]

'b'
```

```
python
data.iloc[1:3]

3    b
5    c
dtype: object
```

Python 代码的一个指导原则是“显式优于隐式”。`loc` 和 `iloc` 的显式性质使它们在维护干净和可读的代码方面非常有用；特别是在整数索引的情况下，一致地使用它们可以防止由于混合索引/切片约定而导致的细微错误。

### DataFrame 中的数据选择

回想一下，`DataFrame` 在许多方面表现得像二维或结构化数组，在其他方面又像共享相同索引的 `Series` 结构的字典。在探索此结构中的数据选择时，记住这些类比会很有帮助。

#### DataFrame 作为字典

我们将考虑的第一个类比是将 `DataFrame` 视为相关 `Series` 对象的字典。让我们回到州面积和人口的示例：

```
area = pd.Series({'California': 423967, 'Texas': 695662,
                  'Florida': 170312, 'New York': 141297,
                  'Pennsylvania': 119280})
pop = pd.Series({'California': 39538223, 'Texas': 29145505,
                 'Florida': 21538187, 'New York': 20201249,
                 'Pennsylvania': 13002700})
data = pd.DataFrame({'area':area, 'pop':pop})
data
```

| | area | pop |
|---|---|---|
| California | 423967 | 39538223 |
| Texas | 695662 | 29145505 |
| Florida | 170312 | 21538187 |
| New York | 141297 | 20201249 |
| Pennsylvania | 119280 | 13002700 |

组成 `DataFrame` 列的各个 `Series` 可以通过列名的字典风格索引访问：

```
data['area']

California      423967
Texas           695662
Florida         170312
New York        141297
Pennsylvania    119280
Name: area, dtype: int64
```

同样，我们可以对字符串列名使用属性风格访问：

```
data.area

California      423967
Texas           695662
Florida         170312
New York        141297
Pennsylvania    119280
Name: area, dtype: int64
```

尽管这是一种有用的简写方式，但请记住它并不适用于所有情况！例如，如果列名不是字符串，或者列名与 `DataFrame` 的方法冲突，这种属性风格的访问就无法实现。例如，`DataFrame` 有一个 `pop()` 方法，因此 `data.pop` 将指向该方法，而不是名为 "pop" 的列：

```
data.pop is data["pop"]

False
```

特别要注意的是，应避免尝试通过属性进行列赋值（即使用 `data['pop'] = z` 而不是 `data.pop = z`）。
与之前讨论的 `Series` 对象类似，这种字典风格的语法也可用于修改对象，在此例中是添加一个新列：

```
data['density'] = data['pop'] / data['area']
data
```

| | area | pop | density |
|---|---|---|---|
| California | 423967 | 39538223 | 93.257784 |
| Texas | 695662 | 29145505 | 41.896072 |
| Florida | 170312 | 21538187 | 126.463121 |
| New York | 141297 | 20201249 | 142.970120 |
| Pennsylvania | 119280 | 13002700 | 109.009893 |

这展示了 `Series` 对象之间逐元素算术运算的直接语法；我们将在“Pandas 中的数据操作”中进一步探讨这一点。

#### DataFrame 作为二维数组

如前所述，我们也可以将 `DataFrame` 视为增强的二维数组。我们可以使用 `values` 属性检查原始的底层数据数组：

```
data.values

array([[4.23967000e+05, 3.95382230e+07, 9.32577842e+01],
       [6.95662000e+05, 2.91455050e+07, 4.18960717e+01],
       [1.70312000e+05, 2.15381870e+07, 1.26463121e+02],
       [1.41297000e+05, 2.02012490e+07, 1.42970120e+02],
       [1.19280000e+05, 1.30027000e+07, 1.09009893e+02]])
```

有了这个概念，许多熟悉的类数组操作都可以在 `DataFrame` 本身上进行。例如，我们可以转置整个 `DataFrame` 以交换行和列：

```
data.T
```

| | California | Texas | Florida | New York | Pennsylvania |
|---|---|---|---|---|---|
| area | 4.239670e+05 | 6.956620e+05 | 1.703120e+05 | 1.412970e+05 | 1.192800e+05 |
| pop | 3.953822e+07 | 2.914550e+07 | 2.153819e+07 | 2.020125e+07 | 1.300270e+07 |
| density | 9.325778e+01 | 4.189607e+01 | 1.264631e+02 | 1.429701e+02 | 1.090099e+02 |

然而，当涉及到 `DataFrame` 对象的索引时，很明显，列的字典风格索引使得我们无法简单地将其视为 NumPy 数组。特别是，向数组传递单个索引会访问一行：

```
data.values[0]

array([4.23967000e+05, 3.95382230e+07, 9.32577842e+01])
```

而向 `DataFrame` 传递单个“索引”则会访问一列：

```
data['area']

California       423967
Texas            695662
Florida          170312
New York         141297
Pennsylvania     119280
Name: area, dtype: int64
```

因此，对于数组风格的索引，我们需要另一种约定。这里 Pandas 再次使用了前面提到的 `loc` 和 `iloc` 索引器。使用 `iloc` 索引器，我们可以像处理简单的 NumPy 数组一样对底层数组进行索引（使用隐式的 Python 风格索引），但结果中会保留 `DataFrame` 的索引和列标签：

```
data.iloc[:3, :2]
```

| | area | pop |
|---|---|---|
| California | 423967 | 39538223 |
| Texas | 695662 | 29145505 |
| Florida | 170312 | 21538187 |

类似地，使用 `loc` 索引器，我们可以以数组风格对底层数据进行索引，但使用显式的索引和列名：

```
data.loc[:'Florida', :'pop']
```

| | area | pop |
|---|---|---|
| California | 423967 | 39538223 |
| Texas | 695662 | 29145505 |
| Florida | 170312 | 21538187 |

任何熟悉的 NumPy 风格数据访问模式都可以在这些索引器中使用。例如，在 `loc` 索引器中，我们可以像下面这样结合掩码和花式索引：

```
data.loc[data.density > 120, ['pop', 'density']]
```

| | pop | density |
|---|---|---|
| Florida | 21538187 | 126.463121 |
| New York | 20201249 | 142.970120 |

这些索引约定中的任何一种也可用于设置或修改值；这可以通过你习惯的 NumPy 标准方式完成：

```
data.iloc[0, 2] = 90
data
```

| | area | pop | density |
|---|---|---|---|
| California | 423967 | 39538223 | 90.000000 |
| Texas | 695662 | 29145505 | 41.896072 |
| Florida | 170312 | 21538187 | 126.463121 |
| New York | 141297 | 20201249 | 142.970120 |
| Pennsylvania | 119280 | 13002700 | 109.009893 |

为了提高你在 Pandas 数据操作方面的熟练度，我建议花一些时间在一个简单的 `DataFrame` 上，探索这些不同索引方法所允许的索引、切片、掩码和花式索引类型。

#### 附加索引约定

有一些额外的索引约定可能与前面的讨论看似矛盾，但在实践中仍然很有用。首先，*索引*指的是列，而*切片*指的是行：

```
data['Florida':'New York']
```

| | area | pop | density |
|---|---|---|---|
| Florida | 170312 | 21538187 | 126.463121 |
| New York | 141297 | 20201249 | 142.970120 |

这样的切片也可以通过数字而不是索引来引用行：

```
data[1:3]
```

| | area | pop | density |
|---|---|---|---|
| Texas | 695662 | 29145505 | 41.896072 |
| Florida | 170312 | 21538187 | 126.463121 |

类似地，直接的掩码操作也是按行而不是按列解释的：

```
data[data.density > 120]
```

| | area | pop | density |
|---|---|---|---|
| Florida | 170312 | 21538187 | 126.463121 |
| New York | 141297 | 20201249 | 142.970120 |

这两种约定在语法上类似于 NumPy 数组上的约定，尽管它们可能不完全符合 Pandas 约定的模式，但由于其实际效用而被包含在内。

## Pandas 中的数据操作

NumPy 的优势之一是能够执行快速的逐元素操作，既包括基本算术运算（加法、减法、乘法等），也包括更复杂的操作（三角函数、指数和对数函数等）。Pandas 从 NumPy 继承了大部分此功能，我们在“NumPy 数组计算：通用函数”中介绍的 ufunc 是关键。

然而，Pandas 包含一些有用的改进：对于像取反和三角函数这样的单元操作，这些 ufunc 将在输出中*保留索引和列标签*；对于像加法和乘法这样的二元操作，Pandas 在将对象传递给 ufunc 时会自动*对齐索引*。这意味着，保持数据上下文和组合来自不同来源的数据——这两项在使用原始 NumPy 数组时可能容易出错的任务——在使用 Pandas 时基本上变得万无一失。我们还将看到，一维 `Series` 结构和二维 `DataFrame` 结构之间有明确定义的操作。

### Ufunc：索引保留

因为 Pandas 是为与 NumPy 协同工作而设计的，所以任何 NumPy ufunc 都可以用于 Pandas `Series` 和 `DataFrame` 对象。让我们首先定义一个简单的 `Series` 和 `DataFrame` 来演示这一点：

```
import pandas as pd
import numpy as np

rng = np.random.default_rng(42)
ser = pd.Series(rng.integers(0, 10, 4))
ser
```

```
0    0
1    7
2    6
3    4
dtype: int64
```

```
df = pd.DataFrame(rng.integers(0, 10, (3, 4)),
                  columns=['A', 'B', 'C', 'D'])
df
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | 4 | 8 | 0 | 6 |
| 1 | 2 | 0 | 5 | 9 |
| 2 | 7 | 7 | 7 | 7 |

如果我们对这些对象中的任何一个应用 NumPy ufunc，结果将是另一个*保留了索引*的 Pandas 对象：

```
np.exp(ser)
```

```
0       1.000000
1    1096.633158
2     403.428793
3      54.598150
dtype: float64
```

对于更复杂的操作序列也是如此：

```
np.sin(df * np.pi / 4)
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | 1.224647e-16 | -2.449294e-16 | 0.000000 | -1.000000 |
| 1 | 1.000000e+00 | 0.000000e+00 | -0.707107 | 0.707107 |
| 2 | -7.071068e-01 | -7.071068e-01 | -0.707107 | -0.707107 |

在“NumPy数组计算：通用函数”中讨论的任何通用函数都可以用类似的方式使用。

### 通用函数：索引对齐

对于两个`Series`或`DataFrame`对象的二元操作，Pandas会在执行操作的过程中对齐索引。当处理不完整数据时，这非常方便，正如我们将在接下来的一些示例中看到的那样。

#### Series中的索引对齐

例如，假设我们正在合并两个不同的数据源，并且只找到了按*面积*计算的美国前三个州和按*人口*计算的美国前三个州：

```python
area = pd.Series({'Alaska': 1723337, 'Texas': 695662,
                  'California': 423967}, name='area')
population = pd.Series({'California': 39538223, 'Texas': 29145505,
                        'Florida': 21538187}, name='population')
```

让我们看看当我们用这些数据相除来计算人口密度时会发生什么：

```python
population / area
```

```
Alaska                    NaN
California    93.257784
Florida                 NaN
Texas         41.896072
dtype: float64
```

结果数组包含两个输入数组索引的*并集*，这可以直接从这些索引中确定：

```python
area.index.union(population.index)
```

```
Index(['Alaska', 'California', 'Florida', 'Texas'], dtype='object')
```

对于任何一个数组中没有条目的任何项目，都标记为`NaN`，即“非数字”，这是Pandas标记缺失数据的方式（关于缺失数据的进一步讨论，请参见“处理缺失数据”）。这种索引匹配对于Python的任何内置算术表达式都以这种方式实现；任何缺失值都由`NaN`标记：

```python
A = pd.Series([2, 4, 6], index=[0, 1, 2])
B = pd.Series([1, 3, 5], index=[1, 2, 3])
A + B
```

```
0    NaN
1    5.0
2    9.0
3    NaN
dtype: float64
```

如果使用`NaN`值不是期望的行为，可以使用适当的对象方法修改填充值，而不是使用运算符。例如，调用`A.add(B)`等同于调用`A + B`，但允许可选地显式指定`A`或`B`中可能缺失的任何元素的填充值：

```python
A.add(B, fill_value=0)
```

```
0    2.0
1    5.0
2    9.0
3    5.0
dtype: float64
```

#### DataFrame中的索引对齐

在对`DataFrame`对象执行操作时，*列*和索引都会发生类似的对齐：

```python
A = pd.DataFrame(rng.integers(0, 20, (2, 2)),
                 columns=['a', 'b'])
A
```

|   |   a |   b |
|--:|----:|----:|
| 0 |  10 |   2 |
| 1 |  16 |   9 |

```python
B = pd.DataFrame(rng.integers(0, 10, (3, 3)),
                 columns=['b', 'a', 'c'])
B
```

|   |   b |   a |   c |
|--:|----:|----:|----:|
| 0 |   5 |   3 |   1 |
| 1 |   9 |   7 |   6 |
| 2 |   4 |   8 |   5 |

```python
A + B
```

|   |     a |     b |   c |
|--:|------:|------:|----:|
| 0 |  13.0 |   7.0 | NaN |
| 1 |  23.0 |  18.0 | NaN |
| 2 |   NaN |   NaN | NaN |

请注意，无论两个对象中索引的顺序如何，索引都会正确对齐，并且结果中的索引是排序的。与`Series`的情况一样，我们可以使用关联对象的算术方法，并传递任何期望的`fill_value`来代替缺失条目。这里我们将用A中所有值的平均值来填充：

```python
A.add(B, fill_value=A.values.mean())
```

|   |      a |      b |      c |
|--:|-------:|-------:|-------:|
| 0 |  13.00 |   7.00 |  10.25 |
| 1 |  23.00 |  18.00 |  15.25 |
| 2 |  17.25 |  13.25 |  14.25 |

下表列出了Python运算符及其等效的Pandas对象方法：

| Python运算符 | Pandas方法 |
|---|---|
| + | add() |
| - | sub(), subtract() |
| * | mul(), multiply() |
| / | truediv(), div(), divide() |
| // | floordiv() |
| % | mod() |
| ** | pow() |

### 通用函数：DataFrame与Series之间的操作

在`DataFrame`和`Series`之间执行操作时，索引和列的对齐同样被保持，结果类似于二维和一维NumPy数组之间的操作。考虑一个常见的操作，我们找到一个二维数组与其一行之间的差值：

```python
A = rng.integers(10, size=(3, 4))
A
```

```
array([[4, 4, 2, 0],
       [5, 8, 0, 8],
       [8, 2, 6, 1]])
```

```python
A - A[0]
```

```
array([[ 0,  0,  0,  0],
       [ 1,  4, -2,  8],
       [ 4, -2,  4,  1]])
```

根据NumPy的广播规则（参见“数组计算：广播”），二维数组与其一行之间的减法是按行应用的。

在Pandas中，约定同样默认按行操作：

```python
df = pd.DataFrame(A, columns=['Q', 'R', 'S', 'T'])
df - df.iloc[0]
```

|   |   Q |   R |   S |   T |
|--:|----:|----:|----:|----:|
| 0 |   0 |   0 |   0 |   0 |
| 1 |   1 |   4 |  -2 |   8 |
| 2 |   4 |  -2 |   4 |   1 |

如果你想改为按列操作，可以使用前面提到的对象方法，同时指定`axis`关键字：

```python
df.subtract(df['R'], axis=0)
```

|   |   Q |   R |   S |   T |
|--:|----:|----:|----:|----:|
| 0 |   0 |   0 |  -2 |  -4 |
| 1 |  -3 |   0 |  -8 |   0 |
| 2 |   6 |   0 |   4 |  -1 |

请注意，这些`DataFrame/Series`操作，就像上面讨论的操作一样，会自动对齐两个元素之间的索引：

```python
halfrow = df.iloc[0, ::2]
halfrow
```

```
Q    4
S    2
Name: 0, dtype: int64
```

```python
df - halfrow
```

|   |    Q |   R |    S |   T |
|--:|-----:|----:|-----:|----:|
| 0 |  0.0 | NaN |  0.0 | NaN |
| 1 |  1.0 | NaN | -2.0 | NaN |
| 2 |  4.0 | NaN |  4.0 | NaN |

这种索引和列的保留与对齐意味着Pandas中的数据操作将始终保持数据上下文，这可以防止在处理原始NumPy数组中的异构和/或未对齐数据时可能出现的常见错误。

## 处理缺失数据

许多教程中找到的数据与现实世界数据之间的区别在于，现实世界的数据很少是干净且同质的。特别是，许多有趣的数据集都会有一定程度的数据缺失。更复杂的是，不同的数据源可能以不同的方式表示缺失数据。

在本节中，我们将讨论一些关于缺失数据的一般考虑因素，讨论Pandas如何选择表示它，并演示一些用于在Python中处理缺失数据的内置Pandas工具。在本节以及整本书中，我们将缺失数据统称为*null*、*NaN*或*NA*值。

### 缺失数据约定的权衡

已经开发了许多方法来跟踪表或DataFrame中缺失数据的存在。通常，它们围绕两种策略之一：使用全局指示缺失值的*掩码*，或选择指示缺失条目的*哨兵值*。

在掩码方法中，掩码可能是一个完全独立的布尔数组，或者它可能涉及在数据表示中占用一位来局部指示值的空状态。

在哨兵方法中，哨兵值可以是某些特定于数据的约定，例如用-9999或一些罕见的位模式表示缺失的整数值，或者它也可以是更全局的约定，例如用NaN（非数字）表示缺失的浮点值，NaN是IEEE浮点规范的一部分的特殊值。

这些方法都不是没有权衡的：使用单独的掩码数组需要分配额外的布尔数组，这会增加存储和计算的开销。哨兵值减少了可以表示的有效值的范围，并且可能需要额外的（通常未优化的）逻辑在CPU和GPU算术中。像NaN这样的常见特殊值并非对所有数据类型都可用。

正如在大多数没有普遍最优选择的情况下一样，不同的语言和系统使用不同的约定。例如，R语言在每种数据类型中使用保留的位模式作为表示缺失数据的哨兵值，而SciDB系统使用附加到每个单元格的额外字节来指示NA状态。

### Pandas中的缺失数据

Pandas处理缺失值的方式受到其依赖NumPy包的限制，NumPy包对于非浮点数据类型没有内置的NA值概念。

也许pandas可以效仿R，为每种单独的数据类型指定位模式来表示空值，但这种方法结果证明相当笨拙。虽然R包含四种基本数据类型，但NumPy支持*远多于*此：例如，虽然R只有一个整数类型，但NumPy支持*十四*种基本整数类型，一旦你考虑到可用的精度、符号性和编码的字节序。在所有可用的NumPy类型中保留特定的位模式将导致为各种类型的各种操作进行特殊处理的开销量非常大，甚至可能需要NumPy包的一个新分支。此外，对于较小的数据类型（如8位整数），牺牲一位用作掩码将显著减少它可以表示的值的范围。

由于这些限制和权衡，Pandas有两种存储和操作空值的“模式”：

- 默认模式是使用基于哨兵的缺失数据方案，根据数据类型使用哨兵值`NaN`或`None`。
- 或者，你可以选择使用pandas的*可空数据类型*，这会导致创建一个伴随的掩码数组来跟踪缺失条目。这些缺失条目随后作为特殊的`pd.NA`值呈现给用户。

无论哪种情况，pandas API 提供的数据操作和处理都会以可预测的方式处理和传播这些缺失条目。但为了培养对*为什么*做出这些选择的直觉，让我们快速深入探讨 `None`、`NaN` 和 `NA` 固有的权衡取舍。

```python
import numpy as np
import pandas as pd
```

#### None 作为哨兵值

对于某些数据类型，pandas 使用 `None` 作为哨兵值。`None` 是一个 Python 对象，这意味着任何包含 `None` 的数组都必须具有 `dtype=object`，即它必须是一个 Python 对象的序列。

例如，观察将 `None` 传递给 numpy 数组时会发生什么：

```python
vals1 = np.array([1, None, 2, 3])
vals1
```

```
array([1, None, 2, 3], dtype=object)
```

这个 `dtype=object` 意味着 NumPy 能为数组内容推断出的最佳通用类型表示是它们是 Python 对象。以这种方式使用 `None` 的缺点是，对数据的操作将在 Python 层面进行，开销比通常对具有原生类型的数组进行的快速操作要大得多：

```python
%timeit np.arange(1E6, dtype=int).sum()
```

```
2.73 ms ± 288 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

```python
%timeit np.arange(1E6, dtype=object).sum()
```

```
92.1 ms ± 3.42 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

此外，由于 Python 不支持与 `None` 进行算术运算，因此像 `sum()` 或 `min()` 这样的聚合通常会导致错误：

```python
vals1.sum()
```

```
TypeError: unsupported operand type(s) for +: 'int' and 'NoneType'
```

因此，pandas 不在其数值数组中使用 `None` 作为哨兵值。

#### NaN：缺失的数值数据

另一个缺失数据的哨兵值 `NaN`（*Not a Number* 的缩写）则不同；它是一个特殊的浮点值，被所有使用标准 IEEE 浮点表示的系统所识别：

```python
vals2 = np.array([1, np.nan, 3, 4])
vals2
```

```
array([ 1., nan, 3., 4.])
```

请注意，NumPy 为此数组选择了原生的浮点类型：这意味着与之前的对象数组不同，此数组支持推送到编译代码中的快速操作。请记住，`NaN` 有点像数据病毒——它会感染它接触到的任何其他对象。无论进行何种操作，与 `NaN` 进行算术运算的结果都将是另一个 `NaN`：

```python
1 + np.nan
```

```
nan
```

```python
0 * np.nan
```

```
nan
```

这意味着对值的聚合是明确定义的（即，它们不会导致错误），但并不总是有用的：

```python
vals2.sum(), vals2.min(), vals2.max()
```

```
(nan, nan, nan)
```

话虽如此，NumPy 确实提供了 NaN 感知的聚合版本，这些版本将忽略这些缺失值：

```python
np.nansum(vals2), np.nanmin(vals2), np.nanmax(vals2)
```

```
(8.0, 1.0, 4.0)
```

NaN 的主要缺点是它专门是一个浮点值；对于整数、字符串或其他类型，没有等效的 NaN 值。

#### Pandas 中的 NaN 和 None

NaN 和 None 各有其用，Pandas 的构建使得它们几乎可以互换处理，并在适当时进行相互转换：

```python
pd.Series([1, np.nan, 2, None])
```

```
0    1.0
1    NaN
2    2.0
3    NaN
dtype: float64
```

对于没有可用哨兵值的类型，Pandas 在存在 NA 值时会自动进行类型转换。例如，如果我们将整数数组中的一个值设置为 np.nan，它将自动向上转换为浮点类型以容纳 NA：

```python
x = pd.Series(range(2), dtype=int)
x
```

```
0    0
1    1
dtype: int64
```

```python
x[0] = None
x
```

```
0    NaN
1    1.0
dtype: float64
```

请注意，除了将整数数组转换为浮点数外，Pandas 还会自动将 None 转换为 NaN 值。（请注意，有一个提案建议将来在 Pandas 中添加原生整数 NA；在撰写本文时，它尚未被包含在内）。

虽然与 R 等领域特定语言中更统一的 NA 值处理方法相比，这种类型的魔法可能感觉有点 hackish，但 Pandas 的哨兵/转换方法在实践中效果很好，根据我的经验，很少引起问题。

下表列出了在引入 NA 值时 Pandas 中的向上转换约定：

| 类型类别 | 存储 NA 时的转换 | NA 哨兵值 |
| :--- | :--- | :--- |
| `floating` | 无变化 | `np.nan` |
| `object` | 无变化 | `None` 或 `np.nan` |
| `integer` | 转换为 `float64` | `np.nan` |
| `boolean` | 转换为 `object` | `None` 或 `np.nan` |

请记住，在 Pandas 中，字符串数据始终以 `object` dtype 存储。

#### Pandas 可空数据类型

在早期版本的 Pandas 中，`NaN` 和 `None` 作为哨兵值是唯一可用的缺失数据表示。这主要的困难在于隐式类型转换：例如，无法表示一个带有缺失数据的真正整数数组。

为了解决这个困难，Pandas 后来添加了*可空数据类型*，它们通过名称的大写（例如 `pd.Int32` 与 `np.int32`）与常规数据类型区分开来。为了向后兼容，这些可空数据类型仅在明确请求时才使用。

例如，这是一个包含缺失数据的整数 `Series`，由包含所有三种可用缺失数据标记的列表创建：

```python
pd.Series([1, np.nan, 2, None, pd.NA], dtype='Int32')
```

```
0       1
1    <NA>
2       2
3    <NA>
4    <NA>
dtype: Int32
```

这种表示可以在本节其余部分探讨的所有操作中与其他表示互换使用。

### 操作空值

正如我们所看到的，Pandas 将 `None`、`NaN` 和 `NA` 视为本质上可互换的，用于表示缺失或空值。为了便于这种约定，pandas 提供了几种方法来检测、删除和替换 Pandas 数据结构中的空值。它们是：

- `isnull()`：生成一个指示缺失值的布尔掩码
- `notnull()`：`isnull()` 的反向操作
- `dropna()`：返回数据的过滤版本
- `fillna()`：返回数据的副本，其中缺失值已填充或插补

我们将以对这些例程的简要探索和演示来结束本节。

#### 检测空值

Pandas 数据结构有两个用于检测空数据的有用方法：`isnull()` 和 `notnull()`。任何一个都会返回数据上的布尔掩码。例如：

```python
data = pd.Series([1, np.nan, 'hello', None])

data.isnull()
```

```
0    False
1     True
2    False
3     True
dtype: bool
```

如“数据索引和选择”中所述，布尔掩码可以直接用作 `Series` 或 `DataFrame` 的索引：

```python
data[data.notnull()]
```

```
0        1
2    hello
dtype: object
```

`isnull()` 和 `notnull()` 方法为 `DataFrame` 对象产生类似的布尔结果。

#### 删除空值

除了这些掩码方法外，还有便捷方法 `dropna()`（删除 NA 值）和 `fillna()`（填充 NA 值）。对于 `Series`，结果很直接：

```python
data.dropna()
```

```
0        1
2    hello
dtype: object
```

对于 `DataFrame`，有更多的选项。考虑以下 `DataFrame`：

```python
df = pd.DataFrame([[1,       np.nan, 2],
                   [2,       3,      5],
                   [np.nan, 4,      6]])
df
```

| | 0 | 1 | 2 |
|---|---|---|---|
| 0 | 1.0 | NaN | 2 |
| 1 | 2.0 | 3.0 | 5 |
| 2 | NaN | 4.0 | 6 |

我们不能从 `DataFrame` 中删除单个值；我们只能删除整行或整列。根据应用程序，你可能想要其中一种，因此 `dropna()` 为 `DataFrame` 包含了许多选项。

默认情况下，`dropna()` 将删除*任何*存在空值的行：

```python
df.dropna()
```

| | 0 | 1 | 2 |
|---|---|---|---|
| 1 | 2.0 | 3.0 | 5 |

或者，你可以沿不同的轴删除 NA 值；`axis=1` 或 `axis='columns'` 删除所有包含空值的列：

```python
df.dropna(axis='columns')
```

| | 2 |
|---|---|
| 0 | 2 |
| 1 | 5 |
| 2 | 6 |

但这也会删除一些好的数据；你可能更感兴趣的是删除*所有* NA 值或大多数 NA 值的行或列。这可以通过 `how` 或 `thresh` 参数来指定，这些参数允许对允许通过的空值数量进行精细控制。

默认值是 `how='any'`，这样任何包含空值的行或列都将被删除。你也可以指定 `how='all'`，这将只删除*全部*是空值的行/列：

```python
df[3] = np.nan
df
```

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 1.0 | NaN | 2 | NaN |
| 1 | 2.0 | 3.0 | 5 | NaN |
| 2 | NaN | 4.0 | 6 | NaN |

```python
df.dropna(axis='columns', how='all')
```

| | 0 | 1 | 2 |
|---|---|---|---|
| 0 | 1.0 | NaN | 2 |
| 1 | 2.0 | 3.0 | 5 |
| 2 | NaN | 4.0 | 6 |

为了进行更精细的控制，`thresh` 参数允许你指定保留行/列所需的最小非空值数量：

```
df.dropna(axis='rows', thresh=3)
```

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 1 | 2.0 | 3.0 | 5 | NaN |

这里第一行和最后一行被删除了，因为它们只包含两个非空值。

#### 填充空值

有时，与其删除 NA 值，你可能更愿意用一个有效值来替换它们。这个值可能是一个单一的数字，比如零，也可能是从有效值中进行的某种插补或插值。你可以使用 `isnull()` 方法作为掩码就地执行此操作，但由于这是一个非常常见的操作，Pandas 提供了 `fillna()` 方法，该方法返回一个替换空值后的数组副本。

考虑以下 `Series`：

```
data = pd.Series([1, np.nan, 2, None, 3], index=list('abcde'), dtype='Int32')
data
```

```
a       1
b    <NA>
c       2
d    <NA>
e       3
dtype: Int32
```

我们可以用一个单一的值（例如零）来填充 NA 条目：

```
data.fillna(0)
```

```
a    1
b    0
c    2
d    0
e    3
dtype: Int32
```

我们可以指定前向填充，将前一个值向前传播：

```
# 前向填充
data.fillna(method='ffill')
```

```
a    1
b    1
c    2
d    2
e    3
dtype: Int32
```

或者我们可以指定后向填充，将后一个值向后传播：

```
# 后向填充
data.fillna(method='bfill')
```

```
a    1
b    2
c    2
d    3
e    3
dtype: Int32
```

对于 `DataFrame`，选项类似，但我们还可以指定填充发生的 `axis`（轴）：

```
df
```

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 1.0 | NaN | 2 | NaN |
| 1 | 2.0 | 3.0 | 5 | NaN |
| 2 | NaN | 4.0 | 6 | NaN |

```
df.fillna(method='ffill', axis=1)
```

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 1.0 | 1.0 | 2.0 | 2.0 |
| 1 | 2.0 | 3.0 | 5.0 | 5.0 |
| 2 | NaN | 4.0 | 6.0 | 6.0 |

请注意，如果在前向填充过程中没有可用的前一个值，则 NA 值将保持不变。

## 层次化索引

到目前为止，我们主要关注存储在 Pandas `Series` 和 `DataFrame` 对象中的一维和二维数据。通常，超越这一点并存储更高维度的数据——即由多于一个或两个键索引的数据——是很有用的。早期的 Pandas 版本提供了 `Panel` 和 `Panel4D` 对象，可以看作是二维 `DataFrame` 的 3D 或 4D 类比，但它们在实践中使用起来有些笨拙。处理更高维度数据更常见的模式是利用*层次化索引*（也称为*多级索引*）将多个索引*级别*合并到单个索引中。通过这种方式，高维数据可以在熟悉的一维 `Series` 和二维 `DataFrame` 对象中紧凑地表示。（如果你对具有 pandas 风格灵活索引的真正 N 维数组感兴趣，可以研究优秀的 `xarray` 包）。

在本节中，我们将探讨 `MultiIndex` 对象的直接创建、在索引、切片和跨多重索引数据计算统计信息时的考虑因素，以及在简单和层次化索引表示之间转换数据的有用例程。

我们从标准导入开始：

```
import pandas as pd
import numpy as np
```

### 多重索引的 Series

让我们首先考虑如何在一维 `Series` 中表示二维数据。具体来说，我们将考虑一个数据序列，其中每个点都有一个字符键和一个数值键。

#### 不好的方法

假设你想跟踪两个不同年份的州的数据。使用我们已经介绍过的 Pandas 工具，你可能倾向于简单地使用 Python 元组作为键：

```
index = [('California', 2010), ('California', 2020),
         ('New York', 2010), ('New York', 2020),
         ('Texas', 2010), ('Texas', 2020)]
populations = [37253956, 39538223,
               19378102, 20201249,
               25145561, 29145505]
pop = pd.Series(populations, index=index)
pop
```

```
(California, 2010)    37253956
(California, 2020)    39538223
(New York, 2010)      19378102
(New York, 2020)      20201249
(Texas, 2010)         25145561
(Texas, 2020)         29145505
dtype: int64
```

使用这种索引方案，你可以直接基于这个元组索引来索引或切片 Series：

```
pop[('California', 2020):('Texas', 2010)]
```

```
(California, 2020)    39538223
(New York, 2010)      19378102
(New York, 2020)      20201249
(Texas, 2010)         25145561
dtype: int64
```

但便利性仅止于此。例如，如果你需要选择 2010 年的所有值，你需要进行一些混乱（且可能缓慢）的数据处理才能实现：

```
pop[[i for i in pop.index if i[1] == 2010]]
```

```
(California, 2010)    37253956
(New York, 2010)      19378102
(Texas, 2010)         25145561
dtype: int64
```

这产生了所需的结果，但不如我们在 Pandas 中习惯使用的切片语法那样简洁（或对大数据集高效）。

#### 更好的方法：Pandas MultiIndex

幸运的是，Pandas 提供了一种更好的方法。我们基于元组的索引本质上是一种初级的多级索引，而 Pandas 的 `MultiIndex` 类型提供了我们希望拥有的操作类型。我们可以从元组创建一个多级索引，如下所示：

```
index = pd.MultiIndex.from_tuples(index)
```

`MultiIndex` 表示多个*级别*的索引——在本例中是州名和年份，以及每个数据点的多个*标签*，这些标签编码了这些级别。如果我们用这个 `MultiIndex` 重新索引我们的 Series，我们会看到数据的层次化表示：

```
pop = pop.reindex(index)
pop
```

```
California  2010    37253956
            2020    39538223
New York    2010    19378102
            2020    20201249
Texas       2010    25145561
            2020    29145505
dtype: int64
```

这里 `Series` 表示的前两列显示了多个索引值，而第三列显示了数据。请注意，第一列中缺少一些条目：在这种多级索引表示中，任何空白条目都表示与上面一行相同的值。现在，要访问第二个索引为 2020 的所有数据，我们可以使用 Pandas 切片表示法：

```
pop[:, 2020]
```

```
California    39538223
New York      20201249
Texas         29145505
dtype: int64
```

结果是一个单级索引的 Series，只包含我们感兴趣的键。这种语法比我们开始时使用的基于元组的自制多级索引解决方案方便得多（而且操作效率也高得多！）。我们现在将进一步讨论在层次化索引数据上进行的这种索引操作。

#### MultiIndex 作为额外维度

你可能还注意到另一件事：我们本可以轻松地使用一个简单的 `DataFrame`（带有索引和列标签）来存储相同的数据。事实上，Pandas 的构建就考虑到了这种等价性。`unstack()` 方法可以快速将多重索引的 `Series` 转换为常规索引的 `DataFrame`：

```
pop_df = pop.unstack()
pop_df
```

| | 2010 | 2020 |
|---|---|---|
| California | 37253956 | 39538223 |
| New York | 19378102 | 20201249 |
| Texas | 25145561 | 29145505 |

自然地，`stack()` 方法提供了相反的操作：

```
pop_df.stack()
```

```
California  2010    37253956
            2020    39538223
New York    2010    19378102
            2020    20201249
Texas       2010    25145561
            2020    29145505
dtype: int64
```

看到这一点，你可能会想为什么我们还要费心使用层次化索引。原因很简单：正如我们能够使用多级索引在一维 `Series` 中操作二维数据一样，我们也可以使用它在 `Series` 或 `DataFrame` 中操作三维或更多维度的数据。多级索引中的每个额外级别代表数据的一个额外维度；利用这一特性，我们在可以表示的数据类型方面获得了更大的灵活性。具体来说，我们可能想为每个州在每个年份添加另一列人口统计数据（例如，18 岁以下人口）；使用 `MultiIndex`，这就像向 `DataFrame` 添加另一列一样简单：

```
pop_df = pd.DataFrame({'total': pop,
                       'under18': [9284094, 8898092,
                                  4318033, 4181528,
                                  6879014, 7432474]})

pop_df
```

| | | total | under18 |
|---|---|---|---|
| California | 2010 | 37253956 | 9284094 |
| | 2020 | 39538223 | 8898092 |
| New York | 2010 | 19378102 | 4318033 |
| | 2020 | 20201249 | 4181528 |
| Texas | 2010 | 25145561 | 6879014 |
| | 2020 | 29145505 | 7432474 |

此外，“Pandas 中的数据操作”中讨论的所有 ufunc 和其他功能也适用于层次化索引。这里我们根据上述数据计算每年 18 岁以下人口的比例：

```
f_u18 = pop_df['under18'] / pop_df['total']
f_u18.unstack()
```

| | 2010 | 2020 |
|---|---|---|
| 加利福尼亚州 | 0.249211 | 0.225050 |
| 纽约州 | 0.222831 | 0.206994 |
| 德克萨斯州 | 0.273568 | 0.255013 |

这使我们能够轻松、快速地操作和探索甚至高维数据。

### 创建MultiIndex的方法

构建具有多重索引的`Series`或`DataFrame`最直接的方法是简单地将一个包含两个或多个索引数组的列表传递给构造函数。例如：

```
df = pd.DataFrame(np.random.rand(4, 2),
                  index=[['a', 'a', 'b', 'b'], [1, 2, 1, 2]],
                  columns=['data1', 'data2'])
df
```

| | | data1 | data2 |
|---|---|---|---|
| | 1 | 0.748464 | 0.561409 |
| a | 2 | 0.379199 | 0.622461 |
| | 1 | 0.701679 | 0.687932 |
| b | 2 | 0.436200 | 0.950664 |

创建`MultiIndex`的工作在后台完成。

类似地，如果你传递一个以适当元组为键的字典，Pandas会自动识别这一点，并默认使用`MultiIndex`：

```
data = {('California', 2010): 37253956,
        ('California', 2020): 39538223,
        ('New York', 2010): 19378102,
        ('New York', 2020): 20201249,
        ('Texas', 2010): 25145561,
        ('Texas', 2020): 29145505}
pd.Series(data)
```

```
California  2010    37253956
            2020    39538223
New York    2010    19378102
            2020    20201249
Texas       2010    25145561
            2020    29145505
dtype: int64
```

然而，有时显式创建`MultiIndex`很有用；我们将在这里看到几种这样的方法。

#### 显式MultiIndex构造函数

为了在索引构建方式上获得更大的灵活性，你可以使用`pd.MultiIndex`中可用的类方法构造函数。例如，就像我们之前所做的那样，你可以从一个简单的数组列表构建`MultiIndex`，该列表给出了每个级别内的索引值：

```
pd.MultiIndex.from_arrays([['a', 'a', 'b', 'b'], [1, 2, 1, 2]])

MultiIndex([('a', 1),
            ('a', 2),
            ('b', 1),
            ('b', 2)],
           )
```

你可以从一个元组列表构建它，该列表给出了每个点的多重索引值：

```
pd.MultiIndex.from_tuples([('a', 1), ('a', 2), ('b', 1), ('b', 2)])

MultiIndex([('a', 1),
            ('a', 2),
            ('b', 1),
            ('b', 2)],
           )
```

你甚至可以从单个索引的笛卡尔积构建它：

```
pd.MultiIndex.from_product([['a', 'b'], [1, 2]])

MultiIndex([('a', 1),
            ('a', 2),
            ('b', 1),
            ('b', 2)],
           )
```

类似地，你可以通过传递`levels`（一个包含每个级别可用索引值的列表的列表）和`codes`（一个引用这些标签的列表的列表）来直接使用其内部编码构建`MultiIndex`：

```
pd.MultiIndex(levels=[['a', 'b'], [1, 2]],
               codes=[[0, 0, 1, 1], [0, 1, 0, 1]])

MultiIndex([('a', 1),
            ('a', 2),
            ('b', 1),
            ('b', 2)],
           )
```

这些对象中的任何一个都可以在创建`Series`或`DataFrame`时作为`index`参数传递，或者传递给现有`Series`或`DataFrame`的`reindex`方法。

#### MultiIndex级别名称

有时为`MultiIndex`的级别命名很方便。这可以通过将`names`参数传递给上述任何`MultiIndex`构造函数来实现，或者在事后设置索引的`names`属性来实现：

```
pop.index.names = ['state', 'year']
pop

state       year
California  2010    37253956
            2020    39538223
New York    2010    19378102
            2020    20201249
Texas       2010    25145561
            2020    29145505
dtype: int64
```

对于更复杂的数据集，这是一种跟踪各种索引值含义的有用方法。

#### 用于列的MultiIndex

在DataFrame中，行和列是完全对称的，就像行可以有多个级别的索引一样，列也可以有多个级别。考虑以下内容，这是一些（有些真实的）医疗数据的模拟：

```
# 层次化索引和列
index = pd.MultiIndex.from_product([[2013, 2014], [1, 2]],
                                   names=['year', 'visit'])
columns = pd.MultiIndex.from_product([['Bob', 'Guido', 'Sue'], ['HR', 'Temp']],
                                     names=['subject', 'type'])

# 模拟一些数据
data = np.round(np.random.randn(4, 6), 1)
data[:, ::2] *= 10
data += 37

# 创建DataFrame
health_data = pd.DataFrame(data, index=index, columns=columns)
health_data
```

| | subject | Bob | | Guido | | Sue | |
|---|---|---|---|---|---|---|---|
| | type | HR | Temp | HR | Temp | HR | Temp |
| year | visit | | | | | | |
| 2013 | 1 | 30.0 | 38.0 | 56.0 | 38.3 | 45.0 | 35.8 |
| | 2 | 47.0 | 37.1 | 27.0 | 36.0 | 37.0 | 36.4 |
| 2014 | 1 | 51.0 | 35.9 | 24.0 | 36.7 | 32.0 | 36.2 |
| | 2 | 49.0 | 36.3 | 48.0 | 39.2 | 31.0 | 35.7 |

这本质上是四维数据，其中维度是受试者、测量类型、年份和就诊次数。有了这个，例如，我们可以通过人名索引顶级列，并获得仅包含该人信息的完整DataFrame：

```
health_data['Guido']
```

| year | type | HR | Temp |
|---|---|---|---|
| | visit | | |
| 2013 | 1 | 56.0 | 38.3 |
| | 2 | 27.0 | 36.0 |
| 2014 | 1 | 24.0 | 36.7 |
| | 2 | 48.0 | 39.2 |

### MultiIndex的索引和切片

`MultiIndex`上的索引和切片设计得直观易懂，如果你将索引视为附加维度，会有所帮助。我们将首先查看多重索引`Series`的索引，然后是多重索引`DataFrame`对象。

#### 多重索引Series

考虑我们之前看到的多重索引的州人口`Series`：

```
pop

state       year
California  2010    37253956
            2020    39538223
New York    2010    19378102
            2020    20201249
Texas       2010    25145561
            2020    29145505
dtype: int64
```

我们可以通过使用多个项进行索引来访问单个元素：

```
pop['California', 2010]

37253956
```

`MultiIndex`还支持*部分索引*，或仅索引索引中的一个级别。结果是另一个`Series`，保留了较低级别的索引：

```
pop['California']

year
2010    37253956
2020    39538223
dtype: int64
```

只要`MultiIndex`是排序的（参见<<section-#sorted-and-unsorted-indices[排序和未排序索引]>>中的讨论），也可以进行部分切片：

```
pop['California':'New York']

state       year
California  2010    37253956
            2020    39538223
New York    2010    19378102
            2020    20201249
dtype: int64
```

使用排序索引，可以通过在第一个索引中传递空切片来对较低级别执行部分索引：

```
pop[:, 2010]

state
California    37253956
New York      19378102
Texas         25145561
dtype: int64
```

其他类型的索引和选择（在link:0302-data-indexing-and-selection>>中讨论）也适用；例如，基于布尔掩码的选择：

```
pop[pop > 22000000]

state        year
California   2010    37253956
             2020    39538223
Texas        2010    25145561
             2020    29145505
dtype: int64
```

基于花式索引的选择也适用：

```
pop[['California', 'Texas']]

state        year
California   2010    37253956
             2020    39538223
Texas        2010    25145561
             2020    29145505
dtype: int64
```

#### 多重索引DataFrames

多重索引的`DataFrame`行为类似。考虑我们之前的玩具医疗`DataFrame`：

```
health_data
```

| | subject | Bob | | Guido | | Sue | |
|---|---|---|---|---|---|---|---|
| | type | HR | Temp | HR | Temp | HR | Temp |
| year | visit | | | | | | |
| 2013 | 1 | 30.0 | 38.0 | 56.0 | 38.3 | 45.0 | 35.8 |
| | 2 | 47.0 | 37.1 | 27.0 | 36.0 | 37.0 | 36.4 |
| 2014 | 1 | 51.0 | 35.9 | 24.0 | 36.7 | 32.0 | 36.2 |
| | 2 | 49.0 | 36.3 | 48.0 | 39.2 | 31.0 | 35.7 |

请记住，在`DataFrame`中列是主要的，并且用于多重索引`Series`的语法适用于列。例如，我们可以通过一个简单的操作恢复Guido的心率数据：health_data['Guido', 'HR']

```
year  visit
2013  1       56.0
      2       27.0
2014  1       24.0
      2       48.0
Name: (Guido, HR), dtype: float64
```

同样，与单索引的情况一样，我们可以使用在“数据索引与选择”中介绍的 `loc`、`iloc` 和 `ix` 索引器。例如：

```
health_data.iloc[:2, :2]
```

| | subject | Bob |
|---|---|---|
| | type | HR | Temp |
| year | visit | |
| | 1 | 30.0 | 38.0 |
| 2013 | 2 | 47.0 | 37.1 |

这些索引器提供了底层二维数据的类数组视图，但 `loc` 或 `iloc` 中的每个单独索引都可以传递一个包含多个索引的元组。例如：

```
health_data.loc[:, ('Bob', 'HR')]
```

```
year  visit
2013  1       30.0
      2       47.0
2014  1       51.0
      2       49.0
Name: (Bob, HR), dtype: float64
```

在这些索引元组中使用切片并不特别方便；尝试在元组内创建切片会导致语法错误：

```
health_data.loc[(:, 1), (:, 'HR')]
```

```
SyntaxError: invalid syntax (3311942670.py, line 1)
```

你可以通过使用 Python 内置的 `slice()` 函数显式构建所需的切片来绕过这个问题，但在这种情况下，更好的方法是使用 `IndexSlice` 对象，Pandas 正是为此情况提供了它。例如：

```
idx = pd.IndexSlice
health_data.loc[idx[:, 1], idx[:, 'HR']]
```

| | subject | Bob | Guido | Sue |
|---|---|---|---|---|
| | type | HR | HR | HR |
| year | visit | | | |
| 2013 | 1 | 30.0 | 56.0 | 45.0 |
| 2014 | 1 | 51.0 | 24.0 | 32.0 |

与多重索引的 `Series` 和 `DataFrame` 交互的方式有很多，就像本书中的许多工具一样，熟悉它们的最佳方式就是亲自尝试！

### 重新排列多重索引

处理多重索引数据的关键之一是知道如何有效地转换数据。有许多操作可以保留数据集中的所有信息，但会为了各种计算目的而重新排列它。我们在 `stack()` 和 `unstack()` 方法中简要看到了一个例子，但还有更多方法可以精细控制层次索引和列之间的数据重新排列，我们将在这里探讨它们。

#### 已排序和未排序的索引

之前，我们简要提到了一个注意事项，但这里我们应该更加强调它。*如果索引未排序，许多多重索引切片操作将会失败*。让我们在这里看看这一点。

我们将从创建一些简单的多重索引数据开始，其中的索引*不是*按字典顺序排序的：

```
index = pd.MultiIndex.from_product([['a', 'c', 'b'], [1, 2]])
data = pd.Series(np.random.rand(6), index=index)
data.index.names = ['char', 'int']
data
```

```
char  int
a     1    0.280341
      2    0.097290
c     1    0.206217
      2    0.431771
b     1    0.100183
      2    0.015851
dtype: float64
```

如果我们尝试对这个索引进行部分切片，将会导致错误：

```
try:
    data['a':'b']
except KeyError as e:
    print("KeyError", e)
```

```
KeyError 'Key length (1) was greater than MultiIndex lexsort depth (0)'
```

尽管错误信息并不完全清楚，但这是多重索引未排序的结果。由于各种原因，部分切片和其他类似操作要求 `MultiIndex` 中的级别处于已排序（即字典顺序）状态。Pandas 提供了许多便捷例程来执行此类排序；例如 `DataFrame` 的 `sort_index()` 和 `sortlevel()` 方法。我们将在这里使用最简单的 `sort_index()`：

```
data = data.sort_index()
data
```

```
char  int
a     1      0.280341
      2      0.097290
b     1      0.100183
      2      0.015851
c     1      0.206217
      2      0.431771
dtype: float64
```

索引以这种方式排序后，部分切片将按预期工作：

```
data['a':'b']
```

```
char  int
a     1      0.280341
      2      0.097290
b     1      0.100183
      2      0.015851
dtype: float64
```

#### 堆叠和解堆叠索引

正如我们之前简要看到的，可以将数据集从堆叠的多重索引转换为简单的二维表示，并可选择指定要使用的级别：

```
pop.unstack(level=0)
```

| state | California | New York | Texas |
|---|---|---|---|
| year | | | |
| 2010 | 37253956 | 19378102 | 25145561 |
| 2020 | 39538223 | 20201249 | 29145505 |

```
pop.unstack(level=1)
```

| year | 2010 | 2020 |
|---|---|---|
| state | | |
| California | 37253956 | 39538223 |
| New York | 19378102 | 20201249 |
| Texas | 25145561 | 29145505 |

`unstack()` 的反向操作是 `stack()`，这里可以用来恢复原始的 Series：

```
pop.unstack().stack()
```

```
state       year
california  2010    37253956
            2020    39538223
new york    2010    19378102
            2020    20201249
texas       2010    25145561
            2020    29145505
dtype: int64
```

#### 索引设置和重置

重新排列层次数据的另一种方法是将索引标签转换为列；这可以通过 `reset_index` 方法完成。在人口字典上调用此方法将生成一个 `DataFrame`，其中包含 `state` 和 `year` 列，这些列保存了以前在索引中的信息。为了清晰起见，我们可以选择指定列表示形式的数据列名称：

```
pop_flat = pop.reset_index(name='population')
pop_flat
```

| | state | year | population |
|---|---|---|---|
| 0 | California | 2010 | 37253956 |
| 1 | California | 2020 | 39538223 |
| 2 | New York | 2010 | 19378102 |
| 3 | New York | 2020 | 20201249 |
| 4 | Texas | 2010 | 25145561 |
| 5 | Texas | 2020 | 29145505 |

在现实世界中处理数据时，原始输入数据通常看起来像这样，并且从列值构建 `MultiIndex` 是很有用的。这可以通过 `DataFrame` 的 `set_index` 方法完成，该方法返回一个多重索引的 `DataFrame`：

```
pop_flat.set_index(['state', 'year'])
```

| state | year | population |
|---|---|---|
| California | 2010 | 37253956 |
| | 2020 | 39538223 |
| New York | 2010 | 19378102 |
| | 2020 | 20201249 |
| Texas | 2010 | 25145561 |
| | 2020 | 29145505 |

实际上，这种重新索引类型在探索真实世界数据集时是更有用的模式之一。

## 组合数据集：连接和追加

一些最有趣的数据研究来自于组合不同的数据源。这些操作可以涉及从两个不同数据集的非常直接的连接，到更复杂的数据库风格的连接和合并，这些操作可以正确处理数据集之间的任何重叠。Series 和 DataFrame 的构建就考虑了这种类型的操作，Pandas 包含使这种数据整理快速而直接的函数和方法。

在这里，我们将使用 `pd.concat` 函数查看 Series 和 DataFrame 的简单连接；稍后我们将深入探讨 Pandas 中实现的更复杂的内存合并和连接。

我们从标准导入开始：

```
import pandas as pd
import numpy as np
```

为了方便起见，我们将定义这个函数，它创建一个特定形式的 DataFrame，这在下面会很有用：

```
def make_df(cols, ind):
    """Quickly make a DataFrame"""
    data = {c: [str(c) + str(i) for i in ind]
            for c in cols}
    return pd.DataFrame(data, ind)

# example DataFrame
make_df('ABC', range(3))
```

| | A | B | C |
|---|---|---|---|
| 0 | A0 | B0 | C0 |
| 1 | A1 | B1 | C1 |
| 2 | A2 | B2 | C2 |

此外，我们将创建一个快速类，允许我们并排显示多个 DataFrame。该代码利用了特殊的 `_repr_html_` 方法，IPython/Jupyter 使用该方法来实现其丰富的对象显示：

```
class display(object):
    """Display HTML representation of multiple objects"""
    template = """<div style="float: left; padding: 10px;">
    <p style='font-family:"Courier New", Courier, monospace'>{0}{1}</p>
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

### 回顾：NumPy 数组的连接

`Series` 和 `DataFrame` 对象的连接行为与 NumPy 数组的连接类似，可以通过 `np.concatenate` 函数完成，正如在“NumPy 数组基础”中所讨论的。回顾一下，使用该函数，你可以将两个或多个数组的内容组合成一个数组：

```python
x = [1, 2, 3]
y = [4, 5, 6]
z = [7, 8, 9]
np.concatenate([x, y, z])
```

```
array([1, 2, 3, 4, 5, 6, 7, 8, 9])
```

第一个参数是要连接的数组列表或元组。此外，对于多维数组，它接受一个 `axis` 关键字，允许你指定结果将沿哪个轴进行连接：

```python
x = [[1, 2],
     [3, 4]]
np.concatenate([x, x], axis=1)
```

```
array([[1, 2, 1, 2],
       [3, 4, 3, 4]])
```

### 使用 pd.concat 进行简单连接

`pd.concat()` 函数提供了与 `np.concatenate` 类似的语法，但包含许多我们稍后将讨论的选项：

```python
# Pandas v1.3.5 中的签名
pd.concat(objs, axis=0, join='outer', ignore_index=False, keys=None,
         levels=None, names=None, verify_integrity=False,
         sort=False, copy=True)
```

`pd.concat()` 可用于 `Series` 或 `DataFrame` 对象的简单连接，就像 `np.concatenate()` 可用于数组的简单连接一样：

```python
ser1 = pd.Series(['A', 'B', 'C'], index=[1, 2, 3])
ser2 = pd.Series(['D', 'E', 'F'], index=[4, 5, 6])
pd.concat([ser1, ser2])
```

```
1    A
2    B
3    C
4    D
5    E
6    F
dtype: object
```

它也适用于连接更高维度的对象，例如 `DataFrames`：

```python
df1 = make_df('AB', [1, 2])
df2 = make_df('AB', [3, 4])
display('df1', 'df2', 'pd.concat([df1, df2])')
```

| | A | B |
|---|---|---|
| 1 | A1 | B1 |
| 2 | A2 | B2 |
| 3 | A3 | B3 |
| 4 | A4 | B4 |

其默认行为是在 `DataFrame` 内按行连接（即 `axis=0`）。与 `np.concatenate` 类似，`pd.concat` 允许指定连接将沿哪个轴进行。考虑以下示例：

```python
df3 = make_df('AB', [0, 1])
df4 = make_df('CD', [0, 1])
display('df3', 'df4', "pd.concat([df3, df4], axis='columns')")
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | A0 | B0 | C0 | D0 |
| 1 | A1 | B1 | C1 | D1 |

我们也可以等效地指定 `axis=1`；这里我们使用了更直观的 `axis='columns'`。

#### 重复索引

`np.concatenate` 和 `pd.concat` 之间的一个重要区别是，Pandas 连接*会保留索引*，即使结果将具有重复索引！考虑这个简单的例子：

```python
x = make_df('AB', [0, 1])
y = make_df('AB', [2, 3])
y.index = x.index  # 使索引匹配
display('x', 'y', 'pd.concat([x, y])')
```

| | A | B |
|---|---|---|
| 0 | A0 | B0 |
| 1 | A1 | B1 |
| 0 | A2 | B2 |
| 1 | A3 | B3 |

请注意结果中的重复索引。虽然这在 `DataFrame` 中是有效的，但结果通常不理想。`pd.concat()` 提供了几种处理方法。

#### 将重复索引视为错误

如果你想简单地验证 `pd.concat()` 结果中的索引没有重叠，可以指定 `verify_integrity` 标志。将其设置为 True 时，如果存在重复索引，连接将引发异常。这是一个示例，为了清晰起见，我们将捕获并打印错误消息：

```python
try:
    pd.concat([x, y], verify_integrity=True)
except ValueError as e:
    print("ValueError:", e)
```

```
ValueError: Indexes have overlapping values: Int64Index([0, 1], dtype='int64')
```

#### 忽略索引

有时索引本身并不重要，你宁愿直接忽略它。可以使用 `ignore_index` 标志指定此选项。将其设置为 true 时，连接将为结果 DataFrame 创建一个新的整数索引：

```python
display('x', 'y', 'pd.concat([x, y], ignore_index=True)')
```

| | A | B |
|---|---|---|
| 0 | A0 | B0 |
| 1 | A1 | B1 |
| 2 | A2 | B2 |
| 3 | A3 | B3 |

#### 添加 MultiIndex 键

另一个选项是使用 `keys` 选项为数据源指定标签；结果将是一个包含数据的层次化索引序列：

```python
display('x', 'y', "pd.concat([x, y], keys=['x', 'y'])")
```

| | A | B |
|---|---|---|
| 0 | A0 | B0 |
| 1 | A1 | B1 |
| 0 | A2 | B2 |
| 1 | A3 | B3 |

结果是一个多重索引的 `DataFrame`，我们可以使用“层次化索引”中讨论的工具将此数据转换为我们感兴趣的表示形式。

#### 使用连接进行连接

在我们刚刚看到的简单示例中，我们主要连接具有共享列名的 `DataFrame`。在实践中，来自不同来源的数据可能具有不同的列名集合，`pd.concat` 在这种情况下提供了几种选项。考虑以下两个 `DataFrame` 的连接，它们有一些（但不是全部！）共同的列：

```python
df5 = make_df('ABC', [1, 2])
df6 = make_df('BCD', [3, 4])
display('df5', 'df6', 'pd.concat([df5, df6])')
```

| | A | B | C | D |
|---|---|---|---|---|
| 1 | A1 | B1 | C1 | NaN |
| 2 | A2 | B2 | C2 | NaN |
| 3 | NaN | B3 | C3 | D3 |
| 4 | NaN | B4 | C4 | D4 |

默认行为是用 NA 值填充没有可用数据的条目。要更改此行为，我们可以调整连接函数的 `join` 参数。默认情况下，连接是输入列的并集（`join='outer'`），但我们可以使用 `join='inner'` 将其更改为列的交集：

```python
display('df5', 'df6',
        "pd.concat([df5, df6], join='inner')")
```

| | B | C |
|---|---|---|
| 1 | B1 | C1 |
| 2 | B2 | C2 |
| 3 | B3 | C3 |
| 4 | B4 | C4 |

另一个有用的模式是在连接之前使用 `reindex` 方法，以便更精细地控制要删除哪些列：

```python
pd.concat([df5, df6.reindex(df5.columns, axis=1)])
```

| | A | B | C |
|---|---|---|---|
| 1 | A1 | B1 | C1 |
| 2 | A2 | B2 | C2 |
| 3 | NaN | B3 | C3 |
| 4 | NaN | B4 | C4 |

#### append() 方法

由于直接数组连接非常常见，`Series` 和 `DataFrame` 对象有一个 `append` 方法，可以用更少的按键完成相同的事情。例如，代替 `pd.concat([df1, df2])`，你可以使用 `df1.append(df2)`：

```python
display('df1', 'df2', 'df1.append(df2)')
```

| | A | B |
|---|---|---|
| 1 | A1 | B1 |
| 2 | A2 | B2 |
| 3 | A3 | B3 |
| 4 | A4 | B4 |

请记住，与 Python 列表的 `append()` 和 `extend()` 方法不同，Pandas 中的 `append()` 方法不会修改原始对象——而是创建一个包含组合数据的新对象。它也不是一个非常高效的方法，因为它涉及创建新的索引*和*数据缓冲区。因此，如果你计划执行多次追加操作，通常最好构建一个 DataFrame 列表，然后将它们全部传递给 `concat()` 函数。

在下一节中，我们将探讨另一种更强大的方法来组合来自多个源的数据，即在 `pd.merge` 中实现的数据库风格的合并/连接。有关 `concat()`、`append()` 和相关功能的更多信息，请参阅 Pandas 文档的“合并、连接和连接”部分。

## 组合数据集：合并和连接

Pandas 提供的一个重要功能是其高性能、内存中的连接和合并操作，如果你曾经使用过数据库，你可能对此很熟悉。这主要接口是 `pd.merge` 函数，我们将看到一些关于它在实践中如何工作的示例。

为了方便起见，我们将再次定义上一节中的 `display()` 功能：

```python
import pandas as pd
import numpy as np

class display(object):
    """Display HTML representation of multiple objects"""
    template = """<div style="float: left; padding: 10px;">
    <p style='font-family:"Courier New", Courier, monospace'>{0}{1}</p>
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

### 关系代数

`pd.merge()` 中实现的行为是*关系代数*的一个子集，关系代数是一组用于操作关系数据的形式化规则，构成了大多数数据库中可用操作的概念基础。关系代数方法的优势在于它提出了几个基本操作，这些操作成为对任何数据集进行更复杂操作的构建块。通过在数据库或其他程序中高效实现这些基本操作的词汇表，可以执行相当复杂的复合操作。

Pandas 在 `pd.merge()` 函数和 `Series` 和 `DataFrame` 对象的相关 `join()` 方法中实现了几个这样的基本构建块。正如我们将看到的，这些方法允许你高效地链接来自不同来源的数据。

### 连接的类别

`pd.merge()` 函数实现了多种类型的连接：*一对一*、*多对一*和*多对多*连接。所有三种类型的连接都通过调用相同的 `pd.merge()` 接口来访问；执行的连接类型取决于输入数据的形式。这里我们将展示三种类型合并的简单示例，并在下面详细讨论选项。

#### 一对一连接

也许最简单的合并表达式类型是一对一连接，它在许多方面与“组合数据集：连接和追加”中看到的按列连接非常相似。作为一个具体的例子，考虑以下两个 `DataFrame` 对象，它们包含公司中几位员工的信息：

#### 多对一连接

多对一连接是指两个键列中有一个包含重复条目的连接。对于多对一的情况，生成的 `DataFrame` 将根据需要保留这些重复条目。考虑以下多对一连接的示例：

```python
df4 = pd.DataFrame({'group': ['Accounting', 'Engineering', 'HR'],
                   'supervisor': ['Carly', 'Guido', 'Steve']})
display('df3', 'df4', 'pd.merge(df3, df4)')
```

| | employee | group | hire_date | supervisor |
|---|---|---|---|---|
| 0 | Bob | Accounting | 2008 | Carly |
| 1 | Jake | Engineering | 2012 | Guido |
| 2 | Lisa | Engineering | 2004 | Guido |
| 3 | Sue | HR | 2014 | Steve |

生成的 `DataFrame` 有一个额外的列，包含“supervisor”信息，其中信息会根据输入的要求在一个或多个位置重复出现。

#### 多对多连接

多对多连接在概念上可能有点令人困惑，但定义明确。如果左右数组中的键列都包含重复项，那么结果就是一个多对多合并。通过一个具体的例子，这一点会变得最为清晰。考虑以下情况，我们有一个 `DataFrame` 显示与特定组相关联的一项或多项技能。通过执行多对多连接，我们可以恢复与任何个人相关联的技能：

```python
df5 = pd.DataFrame({'group': ['Accounting', 'Accounting',
                                'Engineering', 'Engineering', 'HR', 'HR'],
                    'skills': ['math', 'spreadsheets', 'software', 'math',
                               'spreadsheets', 'organization']})

display('df1', 'df5', "pd.merge(df1, df5)")
```

| | employee | group | skills |
|---|---|---|---|
| 0 | Bob | Accounting | math |
| 1 | Bob | Accounting | spreadsheets |
| 2 | Jake | Engineering | software |
| 3 | Jake | Engineering | math |
| 4 | Lisa | Engineering | software |
| 5 | Lisa | Engineering | math |
| 6 | Sue | HR | spreadsheets |
| 7 | Sue | HR | organization |

这三种类型的连接可以与其他 Pandas 工具结合使用，以实现广泛的功能。但在实践中，数据集很少像我们这里使用的这样干净。在下一节中，我们将考虑 `pd.merge()` 提供的一些选项，这些选项使你能够调整连接操作的工作方式。

### 指定合并键

我们已经看到了 `pd.merge()` 的默认行为：它在两个输入之间查找一个或多个匹配的列名，并将其用作键。然而，通常列名不会如此完美地匹配，`pd.merge()` 提供了多种处理方式。

#### `on` 关键字

最简单的方法是，你可以使用 `on` 关键字显式指定键列的名称，该关键字接受一个列名或列名列表：

```python
display('df1', 'df2', "pd.merge(df1, df2, on='employee')")
```

| | employee | group | hire_date |
|---|---|---|---|
| 0 | Bob | Accounting | 2008 |
| 1 | Jake | Engineering | 2012 |
| 2 | Lisa | Engineering | 2004 |
| 3 | Sue | HR | 2014 |

此选项仅在左右 `DataFrame` 都具有指定的列名时才有效。

#### `left_on` 和 `right_on` 关键字

有时你可能希望合并两个具有不同列名的数据集；例如，我们可能有一个数据集，其中员工姓名标记为“name”而不是“employee”。在这种情况下，我们可以使用 `left_on` 和 `right_on` 关键字来指定两个列名：

```python
df3 = pd.DataFrame({'name': ['Bob', 'Jake', 'Lisa', 'Sue'],
                   'salary': [70000, 80000, 120000, 90000]})
display('df1', 'df3', 'pd.merge(df1, df3, left_on="employee", right_on="name")')
```

| | employee | group | name | salary |
|---|---|---|---|---|
| 0 | Bob | Accounting | Bob | 70000 |
| 1 | Jake | Engineering | Jake | 80000 |
| 2 | Lisa | Engineering | Lisa | 120000 |
| 3 | Sue | HR | Sue | 90000 |

结果有一个冗余列，如果需要，我们可以删除它——例如，使用 `DataFrame.drop()` 方法：

```python
pd.merge(df1, df3, left_on="employee", right_on="name").drop('name', axis=1)
```

| | employee | group | salary |
|---|---|---|---|
| 0 | Bob | Accounting | 70000 |
| 1 | Jake | Engineering | 80000 |
| 2 | Lisa | Engineering | 120000 |
| 3 | Sue | HR | 90000 |

#### `left_index` 和 `right_index` 关键字

有时，你可能希望基于索引而不是列进行合并。例如，你的数据可能如下所示：

```python
df1a = df1.set_index('employee')
df2a = df2.set_index('employee')
display('df1a', 'df2a')
```

| | hire_date |
|---|---|
| employee | |
| Lisa | 2004 |
| Bob | 2008 |
| Jake | 2012 |
| Sue | 2014 |

你可以通过在 `pd.merge()` 中指定 `left_index` 和/或 `right_index` 标志来使用索引作为合并的键：

```python
display('df1a', 'df2a',
        "pd.merge(df1a, df2a, left_index=True, right_index=True)")
```

| employee | group | hire_date |
|---|---|---|
| Bob | Accounting | 2008 |
| Jake | Engineering | 2012 |
| Lisa | Engineering | 2004 |
| Sue | HR | 2014 |

为了方便，Pandas 包含了 `DataFrame.join()` 方法，它无需额外的关键字即可执行基于索引的合并：

```python
df1a.join(df2a)
```

| employee | group | hire_date |
|---|---|---|
| Bob | Accounting | 2008 |
| Jake | Engineering | 2012 |
| Lisa | Engineering | 2004 |
| Sue | HR | 2014 |

如果你想混合索引和列，可以将 `left_index` 与 `right_on` 或 `left_on` 与 `right_index` 结合使用，以获得所需的行为：

```python
display('df1a', 'df3', "pd.merge(df1a, df3, left_index=True, right_on='name')")
```

| | group | name | salary |
|---|---|---|---|
| 0 | Accounting | Bob | 70000 |
| 1 | Engineering | Jake | 80000 |
| 2 | Engineering | Lisa | 120000 |
| 3 | HR | Sue | 90000 |

所有这些选项也适用于多个索引和/或多个列；此行为的接口非常直观。有关更多信息，请参阅 Pandas 文档中的“合并、连接和拼接”部分。

### 为连接指定集合运算

在前面的所有示例中，我们忽略了执行连接时的一个重要考虑因素：连接中使用的集合运算类型。当某个值出现在一个键列中但不在另一个键列中时，就会出现这种情况。考虑这个示例：

```python
df6 = pd.DataFrame({'name': ['Peter', 'Paul', 'Mary'],
                   'food': ['fish', 'beans', 'bread']},
                  columns=['name', 'food'])
df7 = pd.DataFrame({'name': ['Mary', 'Joseph'],
                   'drink': ['wine', 'beer']},
                  columns=['name', 'drink'])
display('df6', 'df7', 'pd.merge(df6, df7)')
```

```
df6
```

| name | food | drink |
|---|---|---|
| Mary | bread | wine |

这里我们合并了两个数据集，它们只有一个共同的“name”条目：Mary。默认情况下，结果包含两个输入集合的*交集*；这就是所谓的*内连接*。我们可以使用 `how` 关键字显式指定这一点，其默认值为 "inner"：

```python
pd.merge(df6, df7, how='inner')
```

| name | food | drink |
|---|---|---|
| Mary | bread | wine |

`how` 关键字的其他选项是 'outer'、'left' 和 'right'。*外连接*返回输入列的并集上的连接，并用 NA 填充所有缺失值：

```python
display('df6', 'df7', "pd.merge(df6, df7, how='outer')")
```

```
df6
```

| | name | food | drink |
|---|---|---|---|
| 0 | Peter | fish | NaN |
| 1 | Paul | beans | NaN |
| 2 | Mary | bread | wine |
| 3 | Joseph | NaN | beer |

*左连接*和*右连接*分别返回左条目和右条目上的连接。例如：

```python
display('df6', 'df7', "pd.merge(df6, df7, how='left')")
```

```
df6
```

| | name | food | drink |
|---|---|---|---|
| 0 | Peter | fish | NaN |
| 1 | Paul | beans | NaN |
| 2 | Mary | bread | wine |

输出行现在对应于左侧输入中的条目。使用 `how='right'` 的工作方式类似。
所有这些选项都可以直接应用于前面任何一种连接类型。

### 重叠的列名：`suffixes` 关键字

最后，你可能会遇到两个输入 *DataFrame* 具有冲突列名的情况。考虑这个示例：

```python
df8 = pd.DataFrame({'name': ['Bob', 'Jake', 'Lisa', 'Sue'],
                   'rank': [1, 2, 3, 4]})
df9 = pd.DataFrame({'name': ['Bob', 'Jake', 'Lisa', 'Sue'],
                   'rank': [3, 1, 4, 2]})
display('df8', 'df9', 'pd.merge(df8, df9, on="name")')
```

```
df8
```

| | name | rank_x | rank_y |
|---|---|---|---|
| 0 | Bob | 1 | 3 |
| 1 | Jake | 2 | 1 |
| 2 | Lisa | 3 | 4 |
| 3 | Sue | 4 | 2 |

因为输出会有两个冲突的列名，所以 merge 函数会自动附加后缀 `_x` 或 `_y` 以使输出列唯一。如果这些默认值不合适，可以使用 `suffixes` 关键字指定自定义后缀：

```python
pd.merge(df8, df9, on="name", suffixes=["_L", "_R"])
```

| | name | rank_L | rank_R |
|---|---|---|---|
| 0 | Bob | 1 | 3 |
| 1 | Jake | 2 | 1 |
| 2 | Lisa | 3 | 4 |
| 3 | Sue | 4 | 2 |

这些后缀适用于任何可能的连接模式，如果存在多个重叠列也同样有效。
有关这些模式的更多信息，请参阅“聚合与分组”，我们在其中更深入地探讨了关系代数。另请参阅 Pandas 的“合并、连接和拼接”文档，以进一步讨论这些主题。

### 示例：美国各州数据

合并和连接操作在组合来自不同来源的数据时最常出现。这里我们将考虑一个关于美国各州及其人口的数据示例。数据文件可在 http://github.com/jakevdp/data-USstates/ 找到：

```python
# 以下是下载数据的命令
# repo = "https://raw.githubusercontent.com/jakevdp/data-USstates/master"
# !cd data && curl -O {repo}/state-population.csv
# !cd data && curl -O {repo}/state-areas.csv
# !cd data && curl -O {repo}/state-abbrevs.csv
```

让我们使用 Pandas 的 `read_csv()` 函数查看这三个数据集：

```python
pop = pd.read_csv('data/state-population.csv')
areas = pd.read_csv('data/state-areas.csv')
abbrevs = pd.read_csv('data/state-abbrevs.csv')

display('pop.head()', 'areas.head()', 'abbrevs.head()')
```

```
pop.head()
```

| | state | abbreviation |
|---|---|---|
| 0 | Alabama | AL |
| 1 | Alaska | AK |
| 2 | Arizona | AZ |
| 3 | Arkansas | AR |
| 4 | California | CA |

根据这些信息，假设我们想计算一个相对简单的结果：按 2010 年人口密度对美国各州和地区进行排名。我们显然有数据可以找到这个结果，但我们需要组合数据集来找到结果。

我们将从一个多对一合并开始，这将为我们提供人口 `DataFrame` 中的完整州名。我们希望基于 `pop` 的 `state/region` 列和 `abbrevs` 的 `abbreviation` 列进行合并。我们将使用 `how='outer'` 以确保没有数据因标签不匹配而被丢弃。

```python
merged = pd.merge(pop, abbrevs, how='outer',
                   left_on='state/region', right_on='abbreviation')
merged = merged.drop('abbreviation', axis=1) # 删除重复信息
merged.head()
```

| | state/region | ages | year | population | state |
|---|---|---|---|---|---|
| 0 | AL | under18 | 2012 | 1117489.0 | Alabama |
| 1 | AL | total | 2012 | 4817528.0 | Alabama |
| 2 | AL | under18 | 2010 | 1130966.0 | Alabama |
| 3 | AL | total | 2010 | 4785570.0 | Alabama |
| 4 | AL | under18 | 2011 | 1125763.0 | Alabama |

让我们仔细检查一下这里是否有任何不匹配，我们可以通过查找包含空值的行来做到这一点：

```python
merged.isnull().any()
```

```
state/region    False
ages            False
year            False
population       True
state            True
dtype: bool
```

一些 `population` 信息为空；让我们找出这些是哪些！

```python
merged[merged['population'].isnull()].head()
```

| | state/region | ages | year | population | state |
|---|---|---|---|---|---|
| 2448 | PR | under18 | 1990 | NaN | NaN |
| 2449 | PR | total | 1990 | NaN | NaN |
| 2450 | PR | total | 1991 | NaN | NaN |
| 2451 | PR | under18 | 1991 | NaN | NaN |
| 2452 | PR | total | 1993 | NaN | NaN |

似乎所有空的人口值都来自 2000 年之前的波多黎各；这可能是由于原始来源没有提供这些数据。

更重要的是，我们还看到一些新的 `state` 条目也是空的，这意味着在 `abbrevs` 键中没有对应的条目！让我们找出哪些地区缺少这种匹配：

```python
merged.loc[merged['state'].isnull(), 'state/region'].unique()
```

```
array(['PR', 'USA'], dtype=object)
```

我们可以快速推断出问题所在：我们的人口数据包括波多黎各 (PR) 和整个美国 (USA) 的条目，而这些条目并未出现在州缩写键中。我们可以通过填入适当的条目来快速修复这些问题：

```python
merged.loc[merged['state/region'] == 'PR', 'state'] = 'Puerto Rico'
merged.loc[merged['state/region'] == 'USA', 'state'] = 'United States'
merged.isnull().any()
```

```
state/region    False
ages            False
year            False
population       True
state           False
dtype: bool
```

`state` 列中不再有空值：我们准备就绪！

现在我们可以使用类似的程序将结果与区域数据合并。检查我们的结果，我们希望基于两个表中的 `state` 列进行连接：

```python
final = pd.merge(merged, areas, on='state', how='left')
final.head()
```

| 州/地区 | 年龄段 | 年份 | 人口 | 州 | 面积（平方英里） |
|---|---|---|---|---|---|
| AL | under18 | 2012 | 1117489.0 | Alabama | 52423.0 |
| AL | total | 2012 | 4817528.0 | Alabama | 52423.0 |
| AL | under18 | 2010 | 1130966.0 | Alabama | 52423.0 |
| AL | total | 2010 | 4785570.0 | Alabama | 52423.0 |
| AL | under18 | 2011 | 1125763.0 | Alabama | 52423.0 |

再次，我们检查空值，看看是否存在任何不匹配：

```
final.isnull().any()

state/region    False
ages            False
year            False
population       True
state           False
area (sq. mi)    True
dtype: bool
```

`area` 列中存在空值；我们可以查看一下哪些地区被忽略了：

```
final['state'][final['area (sq. mi)'].isnull()].unique()

array(['United States'], dtype=object)
```

我们看到，我们的 `areas` DataFrame 不包含整个美国的面积。我们可以插入适当的值（例如，使用所有州面积的总和），但在这种情况下，我们将直接删除空值，因为整个美国的人口密度与我们当前的讨论无关：

```
final.dropna(inplace=True)
final.head()
```

| 州/地区 | 年龄段 | 年份 | 人口 | 州 | 面积（平方英里） |
|---|---|---|---|---|---|
| AL | under18 | 2012 | 1117489.0 | Alabama | 52423.0 |
| AL | total | 2012 | 4817528.0 | Alabama | 52423.0 |
| AL | under18 | 2010 | 1130966.0 | Alabama | 52423.0 |
| AL | total | 2010 | 4785570.0 | Alabama | 52423.0 |
| AL | under18 | 2011 | 1125763.0 | Alabama | 52423.0 |

现在我们拥有了所有需要的数据。为了回答我们感兴趣的问题，让我们首先选择对应于2010年和总人口的数据部分。我们将使用 `query()` 函数快速完成此操作（这需要安装 `numexpr` 包；参见“高性能 Pandas：eval() 和 query()”）：

```
data2010 = final.query("year == 2010 & ages == 'total'")
data2010.head()
```

| 州/地区 | 年龄段 | 年份 | 人口 | 州 | 面积（平方英里） |
|---|---|---|---|---|---|
| AL | total | 2010 | 4785570.0 | Alabama | 52423.0 |
| AK | total | 2010 | 713868.0 | Alaska | 656425.0 |
| AZ | total | 2010 | 6408790.0 | Arizona | 114006.0 |
| AR | total | 2010 | 2922280.0 | Arkansas | 53182.0 |
| CA | total | 2010 | 37333601.0 | California | 163707.0 |

现在让我们计算人口密度并按顺序显示。我们将首先以州为索引重新索引数据，然后计算结果：

```
data2010.set_index('state', inplace=True)
density = data2010['population'] / data2010['area (sq. mi)']

density.sort_values(ascending=False, inplace=True)
density.head()
```

```
state
District of Columbia    8898.897059
Puerto Rico             1058.665149
New Jersey              1009.253268
Rhode Island             681.339159
Connecticut              645.600649
dtype: float64
```

结果是美国各州（加上华盛顿特区和波多黎各）按2010年人口密度（每平方英里居民数）排序的排名。我们可以看到，在这个数据集中，迄今为止人口密度最高的地区是华盛顿特区（即哥伦比亚特区）；在各州中，密度最高的是新泽西州。
我们也可以查看列表的末尾：

```
density.tail()
```

```
state
South Dakota    10.583512
North Dakota     9.537565
Montana          6.736171
Wyoming          5.768079
Alaska           1.087509
dtype: float64
```

我们看到，迄今为止人口密度最低的州是阿拉斯加，平均每平方英里略多于一名居民。
当试图使用真实世界的数据源回答问题时，这种混乱的数据合并是一项常见任务。我希望这个例子能让你了解如何结合我们已经介绍过的工具，从数据中获得洞察力！

## 聚合与分组

大数据分析的一个基本部分是高效汇总：计算诸如 `sum()`、`mean()`、`median()`、`min()` 和 `max()` 之类的聚合，其中单个数字总结了潜在大型数据集的各个方面。在本节中，我们将探索 Pandas 中的聚合，从类似于我们在 NumPy 数组上看到的简单操作，到基于 `groupby` 概念的更复杂操作。

为方便起见，我们将使用前面章节中见过的相同的 `display` 魔术函数：

```
import numpy as np
import pandas as pd

class display(object):
    """Display HTML representation of multiple objects"""
    template = """<div style="float: left; padding: 10px;">
    <p style='font-family:"Courier New", Courier, monospace'>{0}</p>{1}
    </div>"""
    def __init__(self, *args):
        self.args = args
    
    def _repr_html_(self):
        return '\n'.join(self.template.format(a, eval(a)._repr_html_())
                         for a in self.args)
    
    def __repr__(self):
        return '\n\n'.join(a + '\n' + repr(eval(a))
                           for a in self.args)
```

### 行星数据

这里我们将使用行星数据集，该数据集可通过 Seaborn 包获得（参见[待添加链接]）。它提供了天文学家在其他恒星周围发现的行星（称为*系外行星*）的信息。可以通过简单的 Seaborn 命令下载：

```
import seaborn as sns
planets = sns.load_dataset('planets')
planets.shape

(1035, 6)

planets.head()
```

| method | number | orbital_period | mass | distance | year |
|---|---|---|---|---|---|
| Radial Velocity | 1 | 269.300 | 7.10 | 77.40 | 2006 |
| Radial Velocity | 1 | 874.774 | 2.21 | 56.95 | 2008 |
| Radial Velocity | 1 | 763.000 | 2.60 | 19.84 | 2011 |
| Radial Velocity | 1 | 326.030 | 19.40 | 110.62 | 2007 |
| Radial Velocity | 1 | 516.220 | 10.50 | 119.47 | 2009 |

这包含了截至2014年发现的1000多颗系外行星的一些详细信息。

### Pandas 中的简单聚合

早些时候，我们探索了 NumPy 数组可用的一些数据聚合（“聚合：最小值、最大值及所有中间值”）。与一维 NumPy 数组一样，对于 Pandas `Series`，聚合返回单个值：

```
rng = np.random.RandomState(42)
ser = pd.Series(rng.rand(5))
ser
```

```
0    0.374540
1    0.950714
2    0.731994
3    0.598658
4    0.156019
dtype: float64
```

```
ser.sum()
```

```
2.811925491708157
```

```
ser.mean()
```

```
0.5623850983416314
```

对于 DataFrame，默认情况下，聚合返回每列内的结果：

```
df = pd.DataFrame({'A': rng.rand(5),
                   'B': rng.rand(5)})
df
```

| A | B |
|---|---|
| 0.155995 | 0.020584 |
| 0.058084 | 0.969910 |
| 0.866176 | 0.832443 |
| 0.601115 | 0.212339 |
| 0.708073 | 0.181825 |

```
df.mean()
```

```
A    0.477888
B    0.443420
dtype: float64
```

通过指定 `axis` 参数，你可以改为在每行内进行聚合：

```
df.mean(axis='columns')
```

```
0    0.088290
1    0.513997
2    0.849309
3    0.406727
4    0.444949
dtype: float64
```

Pandas Series 和 DataFrame 包含 <<section-0204-computation-on-arrays-aggregates>> 中提到的所有常见聚合；此外，还有一个便捷方法 `describe()`，它计算每列的几个常见聚合并返回结果。让我们在行星数据上使用它，目前先删除缺失值的行：

```
planets.dropna().describe()
```

| number | orbital_period | mass | distance | year |
|---|---|---|---|---|
| count | 498.00000 | 498.000000 | 498.000000 | 498.000000 | 498.000000 |
| mean | 1.73494 | 835.778671 | 2.509320 | 52.068213 | 2007.377510 |
| std | 1.17572 | 1469.128259 | 3.636274 | 46.596041 | 4.167284 |
| min | 1.00000 | 1.328300 | 0.003600 | 1.350000 | 1989.000000 |
| 25% | 1.00000 | 38.272250 | 0.212500 | 24.497500 | 2005.000000 |
| 50% | 1.00000 | 357.000000 | 1.245000 | 39.940000 | 2009.000000 |
| 75% | 2.00000 | 999.600000 | 2.867500 | 59.332500 | 2011.000000 |
| max | 6.00000 | 17337.500000 | 25.000000 | 354.000000 | 2014.000000 |

此方法帮助我们理解数据集的整体属性。例如，我们在 `year` 列中看到，尽管系外行星早在1989年就被发现，但数据集中一半的行星直到2010年或之后才被发现。这在很大程度上要归功于*开普勒*任务，这是一个专门设计用于寻找其他恒星周围凌日行星的太空望远镜。
下表总结了其他一些内置的 Pandas 聚合：

| 聚合 | 描述 |
|---|---|
| `count()` | 项目总数 |
| `first()`, `last()` | 第一个和最后一个项目 |
| `mean()`, `median()` | 均值和中位数 |
| `min()`, `max()` | 最小值和最大值 |
| `std()`, `var()` | 标准差和方差 |
| `mad()` | 平均绝对偏差 |
| `prod()` | 所有项目的乘积 |
| `sum()` | 所有项目的总和 |

这些都是 `DataFrame` 和 `Series` 对象的方法。
然而，要更深入地了解数据，简单的聚合通常是不够的。数据汇总的下一级是 `groupby` 操作，它允许你快速高效地计算数据子集的聚合。

### GroupBy：拆分、应用、合并

简单的聚合可以让你对数据集有一个大致的了解，但我们通常更喜欢根据某些标签或索引进行条件聚合：这就是所谓的 `groupby` 操作所实现的。“group by”这个名字来源于

#### 分割、应用、合并

这种分割-应用-合并操作的一个典型例子，其中“应用”是求和聚合，如图所示：

![](img/35dfe77dc27e9ce6009e9c204a349fe5_205_0.png)

[链接待补充]

这说明了 `groupby` 操作完成了什么：

- *分割*步骤涉及根据指定键的值拆分并分组一个 `DataFrame`。
- *应用*步骤涉及在每个分组内计算某个函数，通常是聚合、转换或过滤。
- *合并*步骤将这些操作的结果合并到一个输出数组中。

虽然这当然可以通过组合前面介绍的掩码、聚合和合并命令手动完成，但一个重要的认识是*中间分割不需要显式实例化*。相反，`groupby`（通常）可以在一次数据遍历中完成此操作，在过程中更新每个分组的总和、均值、计数、最小值或其他聚合值。`groupby` 的强大之处在于它抽象了这些步骤：用户无需考虑计算在底层*如何*完成，而是考虑*整个操作*。

作为一个具体的例子，让我们看看如何使用 Pandas 计算此图中所示的内容。我们将从创建输入 `DataFrame` 开始：

```python
df = pd.DataFrame({'key': ['A', 'B', 'C', 'A', 'B', 'C'],
                   'data': range(6)}, columns=['key', 'data'])
df
```

| | key | data |
|---|---|---|
| 0 | A | 0 |
| 1 | B | 1 |
| 2 | C | 2 |
| 3 | A | 3 |
| 4 | B | 4 |
| 5 | C | 5 |

最基本的分割-应用-合并操作可以通过 `DataFrame` 的 `groupby()` 方法计算，传入所需键列的名称：

```python
df.groupby('key')
```

```
<pandas.core.groupby.generic.DataFrameGroupBy object at 0x11d241e20>
```

请注意，返回的不是一组 `DataFrame` 对象，而是一个 `DataFrameGroupBy` 对象。这个对象是魔法所在：你可以将其视为 `DataFrame` 的一个特殊视图，它准备深入分组，但在应用聚合之前不进行任何实际计算。这种“惰性求值”方法意味着常见的聚合可以高效地实现，对用户几乎是透明的。

要产生结果，我们可以对此 `DataFrameGroupBy` 对象应用一个聚合，它将执行适当的合并/应用步骤以产生所需的结果：

```python
df.groupby('key').sum()
```

| | data |
|---|---|
| key | |
| A | 3 |
| B | 5 |
| C | 7 |

`sum()` 方法只是这里的一种可能性；你可以应用几乎任何常见的 Pandas 或 NumPy 聚合函数，以及几乎任何有效的 `DataFrame` 操作，正如我们将在下面的讨论中看到的。

#### GroupBy 对象

`GroupBy` 对象是一个灵活的抽象：在许多方面，它可以简单地被视为 `DataFrame` 的集合，尽管它在底层做了更复杂的事情。让我们看一些使用行星数据的例子。

也许 `GroupBy` 提供的最重要的操作是*聚合*、*过滤*、*转换*和*应用*。我们将在下面的“过滤、转换、应用”中更详细地讨论每一个，但在此之前，让我们介绍一些可以与基本 `GroupBy` 操作一起使用的其他功能。

##### 列索引

`GroupBy` 对象支持与 `DataFrame` 相同的列索引方式，并返回一个修改后的 `GroupBy` 对象。例如：

```python
planets.groupby('method')
```

```
<pandas.core.groupby.generic.DataFrameGroupBy object at 0x11d1bc820>
```

```python
planets.groupby('method')['orbital_period']
```

```
<pandas.core.groupby.generic.SeriesGroupBy object at 0x11d1bcd60>
```

这里我们通过引用列名从原始 `DataFrame` 组中选择了一个特定的 `Series` 组。与 `GroupBy` 对象一样，在我们调用对象上的某个聚合之前不会进行计算：

```python
planets.groupby('method')['orbital_period'].median()
```

```
method
Astrometry                     631.180000
Eclipse Timing Variations    4343.500000
Imaging                      27500.000000
Microlensing                  3300.000000
Orbital Brightness Modulation     0.342887
Pulsar Timing                  66.541900
Pulsation Timing Variations  1170.000000
Radial Velocity               360.200000
Transit                         5.714932
Transit Timing Variations      57.011000
Name: orbital_period, dtype: float64
```

这给出了每种方法敏感的轨道周期（以天为单位）的一般规模概念。

##### 分组迭代

`GroupBy` 对象支持直接迭代分组，将每个分组作为 `Series` 或 `DataFrame` 返回：

```python
for (method, group) in planets.groupby('method'):
    print("{0:30s} shape={1}".format(method, group.shape))
```

```
Astrometry                     shape=(2, 6)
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

这对于手动检查分组以进行调试很有用，但使用内置的 `apply` 功能通常要快得多，我们稍后将讨论这一点。

##### 分派方法

通过一些 Python 类魔法，`GroupBy` 对象未显式实现的任何方法都将被传递并调用在分组上，无论它们是 `DataFrame` 还是 `Series` 对象。例如，`describe()` 方法等同于在表示每个分组的 `DataFrame` 上调用 `describe()`：

```python
planets.groupby('method')['year'].describe().unstack()
```

```
method
count	Astrometry	2.0
	Eclipse Timing Variations	9.0
	Imaging	38.0
	Microlensing	23.0
	Orbital Brightness Modulation	3.0
	...
max	Pulsar Timing	2011.0
	Pulsation Timing Variations	2007.0
	Radial Velocity	2014.0
	Transit	2014.0
	Transit Timing Variations	2014.0
Length: 80, dtype: float64
```

查看此表有助于我们更好地理解数据：例如，直到 2014 年，绝大多数行星是通过径向速度法和凌日法发现的，尽管后者方法在最近才变得常见。最新的方法似乎是凌日计时变化法和轨道亮度调制法，直到 2011 年才用于发现新行星。

请注意，这些分派方法是*应用于每个单独的分组*，然后结果在 `GroupBy` 中合并并返回。同样，任何有效的 `DataFrame`/`Series` 方法都可以以类似的方式在相应的 `GroupBy` 对象上调用。

#### 聚合、过滤、转换、应用

前面的讨论集中在合并操作的聚合上，但还有更多可用的选项。特别是，`GroupBy` 对象具有 `aggregate()`、`filter()`、`transform()` 和 `apply()` 方法，这些方法在合并分组数据之前高效地实现各种有用的操作。

为了以下小节的目的，我们将使用这个 `DataFrame`：

```python
rng = np.random.RandomState(0)
df = pd.DataFrame({'key': ['A', 'B', 'C', 'A', 'B', 'C'],
                   'data1': range(6),
                   'data2': rng.randint(0, 10, 6)},
                  columns = ['key', 'data1', 'data2'])
df
```

| | key | data1 | data2 |
|---|---|---|---|
| 0 | A | 0 | 5 |
| 1 | B | 1 | 0 |
| 2 | C | 2 | 3 |
| 3 | A | 3 | 3 |
| 4 | B | 4 | 7 |
| 5 | C | 5 | 9 |

##### 聚合

我们现在熟悉了使用 `sum()`、`median()` 等的 `GroupBy` 聚合，但 `aggregate()` 方法提供了更大的灵活性。它可以接受一个字符串、一个函数或它们的列表，并一次性计算所有聚合。这里是一个快速示例，结合了所有这些：

##### 过滤

过滤操作允许你根据分组属性来丢弃数据。例如，我们可能希望保留所有标准差大于某个临界值的分组：

```python
def filter_func(x):
    return x['data2'].std() > 4

display('df', "df.groupby('key').std()",
        "df.groupby('key').filter(filter_func)")
```

```
<div style="float: left; padding: 10px;">
    <p style='font-family:"Courier New", Courier, monospace'>df
```

| | key | data1 | data2 |
|---|---|---|---|
| 1 | B | 1 | 0 |
| 2 | C | 2 | 3 |
| 4 | B | 4 | 7 |
| 5 | C | 5 | 9 |

过滤函数应返回一个布尔值，指定该分组是否通过过滤。这里因为分组 A 的标准差不大于 4，所以它从结果中被丢弃了。

##### 转换

聚合必须返回数据的缩减版本，而转换可以返回完整数据的某种转换版本以重新组合。对于这样的转换，输出与输入具有相同的形状。一个常见的例子是通过减去分组均值来使数据居中：

```python
df.groupby('key').transform(lambda x: x - x.mean())
```

| | data1 | data2 |
|---|---|---|
| 0 | -1.5 | 1.0 |
| 1 | -1.5 | -3.5 |
| 2 | -1.5 | -3.0 |
| 3 | 1.5 | -1.0 |
| 4 | 1.5 | 3.5 |
| 5 | 1.5 | 3.0 |

##### `apply()` 方法

`apply()` 方法允许你将任意函数应用于分组结果。该函数应接受一个 DataFrame，并返回一个 Pandas 对象（例如，DataFrame、Series）或一个标量；组合步骤的行为将根据返回的输出类型进行调整。

例如，这里有一个 `apply()`，它通过第二列的和来归一化第一列：

```python
def norm_by_data2(x):
    # x is a DataFrame of group values
    x['data1'] /= x['data2'].sum()
    return x

df.groupby('key').apply(norm_by_data2)
```

| | key | data1 | data2 |
|---|---|---|---|
| 0 | A | 0.000000 | 5 |
| 1 | B | 0.142857 | 0 |
| 2 | C | 0.166667 | 3 |
| 3 | A | 0.375000 | 3 |
| 4 | B | 0.571429 | 7 |
| 5 | C | 0.416667 | 9 |

`GroupBy` 中的 `apply()` 非常灵活：唯一的标准是函数接受一个 `DataFrame` 并返回一个 Pandas 对象或标量；中间你做什么完全由你决定！

### 指定分组键

在前面展示的简单示例中，我们根据单个列名拆分 `DataFrame`。这只是定义分组的众多选项之一，我们将在这里介绍一些其他指定分组的选项。

*提供分组键的列表、数组、Series 或索引*

键可以是任何长度与 `DataFrame` 匹配的 Series 或列表。例如：

```python
L = [0, 1, 0, 1, 2, 0]
df.groupby(L).sum()
```

| | data1 | data2 |
|---|---|---|
| 0 | 7 | 17 |
| 1 | 4 | 3 |
| 2 | 4 | 7 |

当然，这意味着还有另一种更冗长的方式来完成之前的 `df.groupby('key')`：

```python
df.groupby(df['key']).sum()
```

| key | data1 | data2 |
|---|---|---|
| A | 3 | 8 |
| B | 5 | 7 |
| C | 7 | 12 |

#### 将索引映射到分组的字典或 Series

另一种方法是提供一个字典，将索引值映射到分组键：

```python
df2 = df.set_index('key')
mapping = {'A': 'vowel', 'B': 'consonant', 'C': 'consonant'}
display('df2', 'df2.groupby(mapping).sum()')
```

```
<div style="float: left; padding: 10px;">
    <p style='font-family:"Courier New", Courier, monospace'>df2</p>
</div>
```

| key | data1 | data2 |
|---|---|---|
| consonant | 12 | 19 |
| vowel | 3 | 8 |

#### 任何 Python 函数

类似于映射，你可以传递任何 Python 函数，该函数将输入索引值并输出分组：

```python
df2.groupby(str.lower).mean()
```

| key | data1 | data2 |
|---|---|---|
| a | 1.5 | 4.0 |
| b | 2.5 | 3.5 |
| c | 3.5 | 6.0 |

#### 有效键的列表

此外，前面任何键的选择都可以组合起来，对多级索引进行分组：

```python
df2.groupby([str.lower, mapping]).mean()
```

| key | key | data1 | data2 |
|---|---|---|---|
| a | vowel | 1.5 | 4.0 |
| b | consonant | 2.5 | 3.5 |
| c | consonant | 3.5 | 6.0 |

### 分组示例

作为一个例子，用几行 Python 代码，我们可以将所有这些结合起来，按方法和年代统计发现的行星数量：

```python
decade = 10 * (planets['year'] // 10)
decade = decade.astype(str) + 's'
decade.name = 'decade'
planets.groupby(['method', decade])['number'].sum().unstack().fillna(0)
```

| decade | 1980s | 1990s | 2000s | 2010s |
|---|---|---|---|---|
| method | | | | |
| Astrometry | 0.0 | 0.0 | 0.0 | 2.0 |
| Eclipse Timing Variations | 0.0 | 0.0 | 5.0 | 10.0 |
| Imaging | 0.0 | 0.0 | 29.0 | 21.0 |
| Microlensing | 0.0 | 0.0 | 12.0 | 15.0 |
| Orbital Brightness Modulation | 0.0 | 0.0 | 0.0 | 5.0 |
| Pulsar Timing | 0.0 | 9.0 | 1.0 | 1.0 |
| Pulsation Timing Variations | 0.0 | 0.0 | 1.0 | 0.0 |
| Radial Velocity | 1.0 | 52.0 | 475.0 | 424.0 |
| Transit | 0.0 | 0.0 | 64.0 | 712.0 |
| Transit Timing Variations | 0.0 | 0.0 | 0.0 | 9.0 |

这展示了在查看真实数据集时，结合我们到目前为止讨论的许多操作的强大功能。我们很快就能粗略了解在首次发现之后的那些年里，系外行星是何时以及如何被探测到的。

在这里，我建议深入研究这几行代码，并评估各个步骤，以确保你完全理解它们对结果做了什么。这无疑是一个有些复杂的例子，但理解这些部分将为你提供类似探索自己数据的手段。

## 数据透视表

我们已经看到 *groupby* 抽象如何让我们探索数据集中的关系。*数据透视表* 是一种类似的操作，常见于电子表格和其他处理表格数据的程序中。数据透视表以简单的列式数据作为输入，并将条目分组到一个二维表中，该表提供数据的多维汇总。数据透视表和 `GroupBy` 之间的区别有时会引起混淆；对我来说，将数据透视表视为 `GroupBy` 聚合的 *多维* 版本会有所帮助。也就是说，你进行拆分-应用-组合，但拆分和组合不是在一维索引上进行，而是在二维网格上进行。

### 数据透视表的动机

对于本节的示例，我们将使用 *泰坦尼克号* 上乘客的数据库，该数据库可通过 Seaborn 库获得（参见 [待添加链接]）：

```python
import numpy as np
import pandas as pd
import seaborn as sns
titanic = sns.load_dataset('titanic')

titanic.head()
```

| | survived | pclass | sex | age | sibsp | parch | fare |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 3 | male | 22.0 | 1 | 0 | 7.25 |
| 1 | 1 | 1 | female | 38.0 | 1 | 0 | 71.28 |
| 2 | 1 | 3 | female | 26.0 | 0 | 0 | 7.92 |
| 3 | 1 | 1 | female | 35.0 | 1 | 0 | 53.1 |
| 4 | 0 | 3 | male | 35.0 | 0 | 0 | 8.05 |

这包含了那次不幸航行中每位乘客的许多数据点，包括性别、年龄、舱位、支付的费用等等。

### 手动创建数据透视表

为了开始更多地了解这些数据，我们可能首先根据性别、生存状态或它们的某种组合进行分组。如果你阅读了前面的部分，你可能会倾向于应用 `groupby` 操作——例如，让我们看看按性别划分的生存率：

```python
titanic.groupby('sex')[['survived']].mean()
```

| | survived |
|---|---|
| sex | |
| female | 0.742038 |
| male | 0.188908 |

这给了我们一些初步的见解：总的来说，船上每四个女性中有三个幸存下来，而每五个男性中只有一个幸存下来！

这很有用，但我们可能想更进一步，同时按性别和，比如说，阶层来观察生存情况。使用`groupby`的术语，我们可以这样操作：我们*按*阶层和性别*分组*，*选择*生存列，*应用*一个均值聚合，*合并*结果组，然后*解堆叠*层级索引以揭示隐藏的多维性。代码如下：

```
titanic.groupby(['sex', 'class'])['survived'].aggregate('mean').unstack()
```

| class | First | Second | Third |
|---|---|---|---|
| **sex** | | | |
| female | 0.968085 | 0.921053 | 0.500000 |
| male | 0.368852 | 0.157407 | 0.135447 |

这让我们更清楚地看到性别和阶层如何影响生存，但代码开始显得有些杂乱。虽然这个流程的每一步在我们之前讨论的工具背景下都合理，但这一长串代码并不特别易于阅读或使用。这种二维的`groupby`非常常见，以至于Pandas包含了一个便捷例程`pivot_table`，它简洁地处理这种多维聚合。

### 数据透视表语法

以下是使用`DataFrame.pivot_table`方法实现与前述操作等效的代码。

```
titanic.pivot_table('survived', index='sex', columns='class')
```

| class | First | Second | Third |
|---|---|---|---|
| **sex** | | | |
| female | 0.968085 | 0.921053 | 0.500000 |
| male | 0.368852 | 0.157407 | 0.135447 |

这比手动`groupby`方法可读性高得多，并且产生相同的结果。正如你可能对20世纪初跨大西洋邮轮的预期，生存梯度有利于女性和更高阶层。头等舱女性几乎确定能生存（你好，Rose！），而只有十分之一的三等舱男性幸存（抱歉，Jack！）。

### 多级数据透视表

就像在`groupby`中一样，数据透视表中的分组可以通过多个级别和多种选项来指定。例如，我们可能对将年龄作为第三个维度感兴趣。我们将使用`pd.cut`函数对年龄进行分箱：

```
age = pd.cut(titanic['age'], [0, 18, 80])
titanic.pivot_table('survived', ['sex', age], 'class')
```

| class | First | Second | Third |
|---|---|---|---|
| sex | age | | |
| female | (0, 18] | 0.909091 | 1.000000 | 0.511628 |
| | (18, 80] | 0.972973 | 0.900000 | 0.423729 |
| male | (0, 18] | 0.800000 | 0.600000 | 0.215686 |
| | (18, 80] | 0.375000 | 0.071429 | 0.133663 |

我们也可以在处理列时应用相同的策略；让我们使用`pd.qcut`添加支付的票价信息以自动计算分位数：

```
fare = pd.qcut(titanic['fare'], 2)
titanic.pivot_table('survived', ['sex', age], [fare, 'class'])
```

| fare | (-0.001, 14.454] | | | (14.454, 512.329] | | |
|---|---|---|---|---|---|---|
| class | First | Second | Third | First | Second | Third |
| sex | age | | | | | |
| female | (0, 18] | NaN | 1.000000 | 0.714286 | 0.909091 | 1.000000 | 0.3... |
| | (18, 80] | NaN | 0.880000 | 0.444444 | 0.972973 | 0.914286 | 0.3... |
| male | (0, 18] | NaN | 0.000000 | 0.260870 | 0.800000 | 0.818182 | 0.1... |
| | (18, 80] | 0.0 | 0.098039 | 0.125000 | 0.391304 | 0.030303 | 0.1... |

结果是一个具有层级索引的四维聚合（参见“层级索引”），以网格形式展示值之间的关系。

### 其他数据透视表选项

`DataFrame.pivot_table`方法的完整调用签名如下：

```
# call signature as of Pandas 1.3.5
DataFrame.pivot_table(data, values=None, index=None, columns=None,
                     aggfunc='mean', fill_value=None, margins=False,
                     dropna=True, margins_name='All', observed=False,
                     sort=True)
```

我们已经看过前三个参数的例子；这里我们将快速查看其余参数中的一些。其中两个选项`fill_value`和`dropna`与缺失数据有关，并且相当直接；我们这里不展示它们的例子。

`aggfunc`关键字控制应用何种类型的聚合，默认是均值。就像在`GroupBy`中一样，聚合规范可以是一个字符串，代表几种常见选择之一（例如，'sum'、'mean'、'count'、'min'、'max'等），或者是一个实现聚合的函数（例如，`np.sum()`、`min()`、`sum()`等）。此外，它可以被指定为一个字典，将列映射到任何上述期望的选项：

```
titanic.pivot_table(index='sex', columns='class',
                  aggfunc={'survived':sum, 'fare':'mean'})
```

| class | fare First | fare Second | fare Third | survived First | survived Second | survived Third |
|---|---|---|---|---|---|---|
| sex | | | | | | |
| female | 106.125798 | 21.970121 | 16.118810 | 91 | 70 | 72 |
| male | 67.226127 | 19.741782 | 12.661633 | 45 | 17 | 47 |

还要注意这里我们省略了`values`关键字；当为`aggfunc`指定映射时，这会自动确定。

有时计算每个分组的总计很有用。这可以通过`margins`关键字完成：

```
titanic.pivot_table('survived', index='sex', columns='class', margins=True)
```

| class | First | Second | Third | All |
|---|---|---|---|---|
| sex | | | | |
| female | 0.968085 | 0.921053 | 0.500000 | 0.742038 |
| male | 0.368852 | 0.157407 | 0.135447 | 0.188908 |
| All | 0.629630 | 0.472826 | 0.242363 | 0.383838 |

这里它自动为我们提供了按性别的、与阶层无关的生存率，按阶层的、与性别无关的生存率，以及38%的总体生存率。边际标签可以通过`margins_name`关键字指定，默认为“All”。

### 示例：出生率数据

作为一个更有趣的例子，让我们看看由疾病控制中心（CDC）提供的关于美国出生的免费数据。该数据可在[https://raw.githubusercontent.com/jakevdp/data-CDCbirths/master/births.csv](https://raw.githubusercontent.com/jakevdp/data-CDCbirths/master/births.csv)找到（该数据集已被Andrew Gelman及其团队广泛分析；例如，参见[这篇博客文章](https://raw.githubusercontent.com/jakevdp/data-CDCbirths/master/births.csv)）：

```
# shell command to download the data:
# !cd data && curl -O \
#   https://raw.githubusercontent.com/jakevdp/data-CDCbirths/master/births.csv

births = pd.read_csv('data/births.csv')
```

查看数据，我们发现它相对简单——它包含按日期和性别分组的出生数量：

```
births.head()
```

| | year | month | day | gender | births |
|---|---|---|---|---|---|
| 0 | 1969 | 1 | 1.0 | F | 4046 |
| 1 | 1969 | 1 | 1.0 | M | 4440 |
| 2 | 1969 | 1 | 2.0 | F | 4454 |
| 3 | 1969 | 1 | 2.0 | M | 4548 |
| 4 | 1969 | 1 | 3.0 | F | 4548 |

我们可以使用数据透视表开始更深入地理解这些数据。让我们添加一个十年列，并查看男性和女性出生数量随十年的变化：

```
births['decade'] = 10 * (births['year'] // 10)
births.pivot_table('births', index='decade', columns='gender', aggfunc='sum')
```

| gender | F | M |
|---|---|---|
| decade | | |
| 1960 | 1753634 | 1846572 |
| 1970 | 16263075 | 17121550 |
| 1980 | 18310351 | 19243452 |
| 1990 | 19479454 | 20420553 |
| 2000 | 18229309 | 19106428 |

我们看到每个十年男性出生数量都超过女性。为了更清楚地看到这一趋势，我们可以使用Pandas内置的绘图工具来可视化每年的总出生数（关于使用Matplotlib绘图的讨论，请参见[待添加链接]）：

```
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')
births.pivot_table(
    'births', index='year', columns='gender', aggfunc='sum').plot()
plt.ylabel('total births per year');
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_218_0.png)

通过一个简单的数据透视表和`plot()`方法，我们可以立即看到按性别划分的年度出生趋势。目测，在过去50年里，男性出生数量比女性多约5%。

### 进一步的数据探索

虽然这不一定与数据透视表相关，但使用到目前为止涵盖的Pandas工具，我们还可以从该数据集中提取一些更有趣的特征。我们必须首先清理数据，移除由错误输入的日期（例如，6月31日）或缺失值（例如，6月99日）引起的异常值。一种一次性移除所有这些异常值的简单方法是截断异常值；我们将通过一个稳健的sigma裁剪操作来完成：

```
quartiles = np.percentile(births['births'], [25, 50, 75])
mu = quartiles[1]
sig = 0.74 * (quartiles[2] - quartiles[0])
```

最后一行是样本标准差的稳健估计，其中0.74来自高斯分布的四分位距（你可以在Željko Ivezić、Andrew J. Connolly和Alexander Gray与我合著的《天文学中的统计、数据挖掘和机器学习》（普林斯顿大学出版社，2020年）一书中了解更多关于sigma裁剪操作的信息）。

有了这个，我们可以使用`query()`方法（在“高性能Pandas：eval()和query()”中进一步讨论）来过滤掉出生数超出这些值的行：

```
births = births.query('(births > @mu - 5 * @sig) & (births < @mu + 5 * @sig)')
```

接下来，我们将`day`列设置为整数；之前它是一个字符串，因为数据集中的一些列包含值'null'：

```
# set 'day' column to integer; it originally was a string due to nulls
births['day'] = births['day'].astype(int)
```

最后，我们可以组合日、月和年来创建一个日期索引（参见“处理时间序列”）。这使我们能够快速计算每行对应的星期几：

```
# create a datetime index from the year, month, day
births.index = pd.to_datetime(10000 * births.year +
                             100 * births.month +
                             births.day, format='%Y%m%d')

births['dayofweek'] = births.index.dayofweek
```

使用这个，我们可以绘制几十年来按星期几划分的出生数：

```
import matplotlib.pyplot as plt
import matplotlib as mpl

births.pivot_table('births', index='dayofweek',
                   columns='decade', aggfunc='mean').plot()
plt.gca().set(xticks=range(7),
             xticklabels=['Mon', 'Tues', 'Wed', 'Thurs', 'Fri', 'Sat', 'Sun'])
plt.ylabel('mean births by day');
```

显然，周末的出生率略低于工作日！请注意，1990年代和2000年代的数据缺失，因为美国疾病控制与预防中心（CDC）的数据从1989年开始仅包含出生月份。

另一个有趣的视角是按*年*中的日期绘制平均出生人数。让我们首先按月份和日期分别对数据进行分组：

```python
births_by_date = births.pivot_table('births',
                                    [births.index.month, births.index.day])
births_by_date.head()
```

| | births |
|---|---|
| 1 | 4009.225 |
| 2 | 4247.400 |
| 3 | 4500.900 |
| 4 | 4571.350 |
| 5 | 4603.625 |

结果是一个按月份和日期的多级索引。为了使其可视化，让我们通过将这些月份和日期与一个虚拟年份变量关联起来，将它们转换为日期（确保选择闰年，以便正确处理2月29日！）。

```python
from datetime import datetime
births_by_date.index = [datetime(2012, month, day)
                        for (month, day) in births_by_date.index]
births_by_date.head()
```

| | births |
|---|---|
| 2012-01-01 | 4009.225 |
| 2012-01-02 | 4247.400 |
| 2012-01-03 | 4500.900 |
| 2012-01-04 | 4571.350 |
| 2012-01-05 | 4603.625 |

仅关注月份和日期，我们现在得到了一个反映按年中日期平均出生人数的时间序列。由此，我们可以使用`plot`方法绘制数据。它揭示了一些有趣的趋势：

```python
# Plot the results
fig, ax = plt.subplots(figsize=(12, 4))
births_by_date.plot(ax=ax);
```

特别是，这张图的一个显著特征是美国节假日（例如，独立日、劳动节、感恩节、圣诞节、元旦）出生率的下降，尽管这可能反映的是计划/诱导分娩的趋势，而非对自然分娩的某种深层身心影响。关于这一趋势的更多讨论，请参阅[Andrew Gelman的博客文章](http://andrewgelman.com/2012/06/14/have-some-holiday-babies-please/)中的分析和链接。我们将在04.09-Text-and-Annotation.ipynb#Example:-Effect-of-Holidays-on-US-Births[Example:-Effect-of-Holidays-on-US-Births]中再次讨论这个图表，届时我们将使用Matplotlib的工具来注释此图。

通过这个简短的例子，你可以看到我们迄今为止见过的许多Python和Pandas工具可以组合使用，从各种数据集中获取见解。我们将在未来的章节中看到这些数据操作的一些更复杂的应用！

## 向量化字符串操作

Python的一个优势在于其处理和操作字符串数据的相对简便性。Pandas在此基础上构建，并提供了一套全面的*向量化字符串操作*，这是处理（即清理）现实世界数据时所需的数据整理工作的重要组成部分。在本节中，我们将介绍一些Pandas字符串操作，然后看看如何使用它们来部分清理从互联网收集的非常混乱的食谱数据集。

### 介绍Pandas字符串操作

我们在前面的章节中看到，像NumPy和Pandas这样的工具如何泛化算术运算，使我们能够轻松快速地对许多数组元素执行相同的操作。例如：

```python
import numpy as np
x = np.array([2, 3, 5, 7, 11, 13])
x * 2
```

```
array([ 4,  6, 10, 14, 22, 26])
```

这种操作的*向量化*简化了对数据数组进行操作的语法：我们不再需要担心数组的大小或形状，而只需考虑我们想要执行什么操作。对于字符串数组，NumPy没有提供如此简单的访问方式，因此你不得不使用更冗长的循环语法：

```python
data = ['peter', 'Paul', 'MARY', 'gUIDO']
[s.capitalize() for s in data]
```

```
['Peter', 'Paul', 'Mary', 'Guido']
```

这对于处理某些数据可能足够了，但如果存在任何缺失值，这种方法就会失效，因此需要额外的检查：

```python
data = ['peter', 'Paul', None, 'MARY', 'gUIDO']
[s if s is None else s.capitalize() for s in data]
```

```
['Peter', 'Paul', None, 'Mary', 'Guido']
```

这种手动方法不仅冗长且不便，而且容易出错。
Pandas包含了一些功能，通过包含字符串的Pandas Series和Index对象的`str`属性，既满足了对向量化字符串操作的需求，也满足了正确处理缺失数据的需求。因此，例如，如果我们用这些数据创建一个Pandas Series，我们可以直接调用`str.capitalize()`方法，该方法内置了缺失值处理：

```python
import pandas as pd
names = pd.Series(data)
names.str.capitalize()
```

```
0    Peter
1     Paul
2     None
3     Mary
4    Guido
dtype: object
```

使用`str`属性的制表符补全将列出Pandas可用的所有向量化字符串方法。

### Pandas字符串方法表

如果你对Python中的字符串操作有很好的理解，大多数Pandas字符串语法是直观的，因此可能只需列出可用方法的表格就足够了；我们将在深入探讨一些细节之前先从这里开始。本节中的示例使用以下`Series`对象：

```python
monte = pd.Series(['Graham Chapman', 'John Cleese', 'Terry Gilliam',
                   'Eric Idle', 'Terry Jones', 'Michael Palin'])
```

#### 类似于Python字符串方法的方法

几乎所有Python的内置字符串方法都有对应的Pandas向量化字符串方法。以下是与Python字符串方法对应的Pandas `str`方法列表：

| len() | lower() | translate() | islower() |
| ljust() | upper() | startswith() | isupper() |
| rjust() | find() | endswith() | isnumeric() |
| center() | rfind() | isalnum() | isdecimal() |
| zfill() | index() | isalpha() | split() |
| strip() | rindex() | isdigit() | rsplit() |
| rstrip() | capitalize() | isspace() | partition() |
| lstrip() | swapcase() | istitle() | rpartition() |

请注意，这些方法有不同的返回值。有些，如`lower()`，返回一个字符串系列：

```python
monte.str.lower()
```

```
0    graham chapman
1        john cleese
2      terry gilliam
3          eric idle
4        terry jones
5    michael palin
dtype: object
```

但有些返回数字：

```python
monte.str.len()
```

```
0    14
1    11
2    13
3     9
4    11
5    13
dtype: int64
```

或布尔值：

```python
monte.str.startswith('T')
```

```
0    False
1    False
2     True
3    False
4     True
5    False
dtype: bool
```

还有一些为每个元素返回列表或其他复合值：

```python
monte.str.split()
```

```
0    [Graham, Chapman]
1        [John, Cleese]
2      [Terry, Gilliam]
3          [Eric, Idle]
4      [Terry, Jones]
5    [Michael, Palin]
dtype: object
```

我们将在继续讨论时看到对这种列表系列对象的进一步操作。

#### 使用正则表达式的方法

此外，还有几种方法接受正则表达式来检查每个字符串元素的内容，并遵循Python内置`re`模块的一些API约定：

| 方法 | 描述 |
| :--- | :--- |
| `match()` | 对每个元素调用`re.match()`，返回一个布尔值。 |
| `extract()` | 对每个元素调用`re.match()`，将匹配的组作为字符串返回。 |
| `findall()` | 对每个元素调用`re.findall()` |
| `replace()` | 将模式的出现替换为其他字符串 |
| `contains()` | 对每个元素调用`re.search()`，返回一个布尔值 |
| `count()` | 计算模式的出现次数 |
| `split()` | 等同于`str.split()`，但接受正则表达式 |
| `rsplit()` | 等同于`str.rsplit()`，但接受正则表达式 |

使用这些方法，你可以执行各种有趣的操作。例如，我们可以通过要求每个元素开头的连续字符组来提取名字：

```python
monte.str.extract('([A-Za-z]+)', expand=False)
```

```
0     Graham
1       John
2      Terry
3       Eric
4      Terry
5    Michael
dtype: object
```

或者我们可以做更复杂的事情，比如找到所有以辅音开头和结尾的名字，利用字符串开头（^）和结尾（$）的正则表达式字符：

```python
monte.str.findall(r'^[^AEIOU].*[^aeiou]$')
```

```
0    [Graham Chapman]
1                   []
2     [Terry Gilliam]
3                   []
4      [Terry Jones]
5    [Michael Palin]
dtype: object
```

能够简洁地对`Series`或`Dataframe`条目应用正则表达式，为数据分析和清理开辟了许多可能性。

#### 杂项方法

最后，还有一些杂项方法，可以实现其他便捷操作：

| 方法 | 描述 |
| :--- | :--- |
| get() | 索引每个元素 |
| slice() | 切片每个元素 |
| slice_replace() | 用传入的值替换每个元素中的切片 |
| cat() | 连接字符串 |
| repeat() | 重复值 |
| normalize() | 返回字符串的 Unicode 形式 |
| pad() | 在字符串的左侧、右侧或两侧添加空白 |
| wrap() | 将长字符串拆分为长度小于给定宽度的行 |
| join() | 使用传入的分隔符连接 Series 中每个元素的字符串 |
| get_dummies() | 提取虚拟变量作为数据框 |

### 向量化项访问与切片

`get()` 和 `slice()` 操作特别支持从每个数组进行向量化元素访问。例如，我们可以使用 `str.slice(0, 3)` 获取每个数组的前三个字符的切片。请注意，此行为也可以通过 Python 的常规索引语法实现——例如，`df.str.slice(0, 3)` 等同于 `df.str[0:3]`：

```
monte.str[0:3]

0    Gra
1    Joh
2    Ter
3    Eri
4    Ter
5    Mic
dtype: object
```

通过 `df.str.get(i)` 和 `df.str[i]` 进行索引也是类似的。
这些索引方法还允许你访问 `split()` 返回的数组元素。例如，要提取每个条目的姓氏，我们可以将 `split()` 与 `str` 索引结合使用：

```
monte.str.split().str[-1]

0    Chapman
1    Cleese
2    Gilliam
3       Idle
4      Jones
5      Palin
dtype: object
```

### 指示变量

另一个需要稍作解释的方法是 `get_dummies()` 方法。当你的数据包含某种编码指示符的列时，此方法非常有用。例如，我们可能有一个数据集，其中包含以代码形式表示的信息，例如 A="出生于美国"，B="出生于英国"，C="喜欢奶酪"，D="喜欢午餐肉"：

```
full_monte = pd.DataFrame({'name': monte,
                            'info': ['B|C|D', 'B|D', 'A|C',
                                     'B|D', 'B|C', 'B|C|D']})
full_monte
```

| | name | info |
|---|---|---|
| 0 | Graham Chapman | B|C|D |
| 1 | John Cleese | B|D |
| 2 | Terry Gilliam | A|C |
| 3 | Eric Idle | B|D |
| 4 | Terry Jones | B|C |
| 5 | Michael Palin | B|C|D |

`get_dummies()` 例程允许你将这些指示变量拆分为一个 `DataFrame`：

```
full_monte['info'].str.get_dummies('|')
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 2 | 1 | 0 | 1 | 0 |
| 3 | 0 | 1 | 0 | 1 |
| 4 | 0 | 1 | 1 | 0 |
| 5 | 0 | 1 | 1 | 1 |

以这些操作为基础，你可以在清理数据时构建各种字符串处理流程。

我们不会在此深入探讨这些方法，但我鼓励你阅读 Pandas 在线文档中的[处理文本数据](https://pandas.pydata.org/pandas-docs/stable/user_guide/text.html)，或参考“进一步资源”中列出的资源。

### 示例：食谱数据库

这些向量化字符串操作在清理混乱的真实世界数据时变得最为有用。这里我将通过一个示例来演示，使用一个从网络上各种来源编译的开放食谱数据库。我们的目标是将食谱数据解析为配料列表，以便我们可以根据手头的配料快速找到食谱。

用于编译此数据库的脚本可在 https://github.com/fictivekin/openrecipes 找到，数据库最新版本的链接也在那里。
该数据库约为 30 MB，可以使用以下命令下载并解压缩：

```
# repo = "https://raw.githubusercontent.com/jakevdp/open-recipe-data/master"
# !cd data && curl -O {repo}/recipeitems.json.gz
# !gunzip data/recipeitems.json.gz
```

数据库采用 JSON 格式，因此我们将使用 pd.read_json 来读取它（对于此数据集，需要设置 lines=True，因为文件的每一行都是一个 JSON 条目）：

```
recipes = pd.read_json('data/recipeitems.json', lines=True)
recipes.shape

(173278, 17)
```

我们看到有近 175,000 个食谱和 17 列。让我们查看一行以了解其内容：

```
recipes.iloc[0]

_id                          {'$oid': '5160756b96cc62079cc2db15'}
name                            Drop Biscuits and Sausage Gravy
ingredients      Biscuits\n3 cups All-purpose Flour\n2 Tablespo...
url          http://thepioneerwoman.com/cooking/2013/03/dro...
image        http://static.thepioneerwoman.com/cooking/file...
ts                              {'$date': 1365276011104}
cookTime                                          PT30M
source                                      thepioneerwoman
recipeYield                                          12
datePublished                                  2013-03-11
prepTime                                          PT10M
description      Late Saturday afternoon, after Marlboro Man ha...
totalTime                                            NaN
creator                                              NaN
recipeCategory                                      NaN
dateModified                                         NaN
recipeInstructions                                   NaN
Name: 0, dtype: object
```

这里有很多信息，但其中大部分形式非常混乱，这是从网络抓取数据的典型特征。特别是，配料列表是字符串格式；我们需要仔细提取感兴趣的信息。让我们首先仔细查看配料：

```
recipes.ingredients.str.len().describe()

count    173278.000000
mean        244.617926
std         146.705285
min           0.000000
25%         147.000000
50%         221.000000
75%         314.000000
max        9067.000000
Name: ingredients, dtype: float64
```

配料列表平均长度为 250 个字符，最小值为 0，最大值接近 10,000 个字符！

出于好奇，让我们看看哪个食谱的配料列表最长：

```
recipes.name[np.argmax(recipes.ingredients.str.len())]
```

'Carrot Pineapple Spice &amp; Brownie Layer Cake with Whipped Cream &amp; Cream > Cheese Frosting and Marzipan Carrots'

我们可以进行其他聚合探索；例如，让我们看看有多少食谱是早餐食品（使用正则表达式语法匹配小写和大写）：

```
recipes.description.str.contains('[Bb]reakfast').sum()
```

3524

或者有多少食谱将肉桂列为配料：

```
recipes.ingredients.str.contains('[Cc]innamon').sum()
```

10526

我们甚至可以查看是否有任何食谱将配料拼写为“cinamon”：

```
recipes.ingredients.str.contains('[Cc]inamon').sum()
```

11

这就是使用 Pandas 字符串工具可以进行的数据探索类型。正是这种数据处理，Python 真正擅长。

### 一个简单的食谱推荐器

让我们更进一步，开始构建一个简单的食谱推荐系统：给定一个配料列表，找到一个使用所有这些配料的食谱。虽然概念上很简单，但由于数据的异构性，任务变得复杂：例如，没有简单的操作可以从每一行提取干净的配料列表。所以我们将稍微取巧：我们将从一个常见配料列表开始，简单地搜索它们是否出现在每个食谱的配料列表中。为简单起见，我们暂时只关注香草和香料：

```
spice_list = ['salt', 'pepper', 'oregano', 'sage', 'parsley',
             'rosemary', 'tarragon', 'thyme', 'paprika', 'cumin']
```

然后我们可以构建一个由 True 和 False 值组成的布尔 DataFrame，指示该配料是否出现在列表中：

```
import re
spice_df = pd.DataFrame({
    spice: recipes.ingredients.str.contains(spice, re.IGNORECASE)
    for spice in spice_list})
spice_df.head()
```

| | salt | pepper | oregano | sage | parsley | rosemary | tarragon |
|---|---|---|---|---|---|---|---|
| 0 | False | False | False | True | False | False | False |
| 1 | False | False | False | False | False | False | False |
| 2 | True | True | False | False | False | False | False |
| 3 | False | False | False | False | False | False | False |
| 4 | False | False | False | False | False | False | False |

现在，举个例子，假设我们想找到一个使用欧芹、辣椒粉和龙蒿的食谱。我们可以使用`DataFrames`的`query()`方法非常快速地计算出来，该方法在“高性能Pandas：eval()和query()”中讨论过：

```
selection = spice_df.query('parsley & paprika & tarragon')
len(selection)

10
```

我们发现只有10个食谱包含这种组合；让我们使用此选择返回的索引来查找包含此组合的食谱名称：

```
recipes.name[selection.index]

2069          All cremat with a Little Gem, dandelion and wa...
74964                     Lobster with Thermidor butter
93768     Burton's Southern Fried Chicken with White Gravy
113926              Mijo's Slow Cooker Shredded Beef
137686          Asparagus Soup with Poached Eggs
140530                  Fried Oyster Po'boys
158475          Lamb shank tagine with herb tabbouleh
158486       Southern fried chicken in buttermilk
163175    Fried Chicken Sliders with Pickles + Slaw
165243              Bar Tartine Cauliflower Salad
Name: name, dtype: object
```

现在，我们已经将食谱选择范围从175,000个缩小到10个，我们可以更明智地决定晚餐想做什么。

### 进一步探索食谱

希望这个例子能让你对Pandas字符串方法高效支持的各类数据清洗操作有所了解（呵呵）。当然，构建一个非常健壮的食谱推荐系统需要*更多*的工作！从每个食谱中提取完整的配料清单将是这项任务的重要组成部分；不幸的是，格式的多样性使得这成为一个相对耗时的过程。这指向了一个真理：在数据科学中，现实世界数据的清洗和整理通常占据了大部分工作，而Pandas提供了能帮助你高效完成这些工作的工具。

## 处理时间序列

Pandas最初是在金融建模的背景下开发的，因此正如你可能预料的那样，它包含了一套相当全面的工具，用于处理日期、时间和时间索引数据。日期和时间数据有几种形式，我们将在此讨论：

- *时间戳*指的是特定的时间点（例如，2021年7月4日上午7:00）。
- *时间间隔*和*周期*指的是从特定起点到终点之间的一段时间长度；例如，六月这一个月。
    1. 周期通常指的是时间间隔的一种特殊情况，其中每个间隔长度均匀且不重叠（例如，由天组成的24小时周期）。
- *时间差*或*持续时间*指的是一个确切的时间长度（例如，22.56秒的持续时间）。

在本节中，我们将介绍如何在Pandas中处理每种类型的日期/时间数据。这个简短的部分绝不是Python或Pandas中可用时间序列工具的完整指南，而是旨在为你作为用户提供一个关于如何处理时间序列的广泛概述。我们将从简要讨论Python中处理日期和时间的工具开始，然后更具体地讨论Pandas提供的工具。在列出一些更深入的资源后，我们将回顾一些在Pandas中处理时间序列数据的简短示例。

### Python中的日期和时间

Python世界中有多种可用的日期、时间、时间差和时间跨度的表示方式。虽然Pandas提供的时间序列工具对于数据科学应用往往最有用，但了解它们与其他Python包的关系是有帮助的。

#### 原生Python日期和时间：`datetime`和`dateutil`

Python中用于处理日期和时间的基本对象位于内置的`datetime`模块中。结合第三方`dateutil`模块，你可以使用它快速执行许多有用的日期和时间功能。例如，你可以使用`datetime`类型手动构建一个日期：

```
from datetime import datetime
datetime(year=2021, month=7, day=4)

datetime.datetime(2021, 7, 4, 0, 0)
```

或者，使用`dateutil`模块，你可以从各种字符串格式解析日期：

```
from dateutil import parser
date = parser.parse("4th of July, 2021")
date

datetime.datetime(2021, 7, 4, 0, 0)
```

一旦你有了一个`datetime`对象，你就可以做诸如打印星期几之类的事情：

```
date.strftime('%A')

'Sunday'
```

在最后一行，我们使用了用于打印日期的标准字符串格式代码之一（`%A`），你可以在Python的`datetime`文档的`strftime`部分中阅读相关内容。其他有用日期工具的文档可以在`dateutil`的在线文档中找到。一个需要了解的相关包是`pytz`，它包含处理时间序列数据中最令人头疼的部分——时区——的工具。

`datetime`和`dateutil`的强大之处在于其灵活性和简单的语法：你可以使用这些对象及其内置方法轻松执行几乎任何你可能感兴趣的操作。它们的不足之处在于当你希望处理大型日期和时间数组时：正如Python数值变量的列表与NumPy风格的类型化数值数组相比是次优的，Python datetime对象的列表与编码日期的类型化数组相比也是次优的。

#### 时间的类型化数组：NumPy的`datetime64`

NumPy的`datetime64`数据类型将日期编码为64位整数，从而允许日期数组以紧凑的方式表示并以高效的方式操作。`datetime64`需要非常特定的输入格式：

```
import numpy as np
date = np.array('2021-07-04', dtype=np.datetime64)
date

array('2021-07-04', dtype='datetime64[D]')
```

一旦我们以这种形式获得日期，我们就可以快速地对其进行向量化操作：

```
date + np.arange(12)

array(['2021-07-04', '2021-07-05', '2021-07-06', '2021-07-07',
       '2021-07-08', '2021-07-09', '2021-07-10', '2021-07-11',
       '2021-07-12', '2021-07-13', '2021-07-14', '2021-07-15'],
      dtype='datetime64[D]')
```

由于NumPy `datetime64`数组中的类型统一，这种类型的操作可以比直接使用Python的`datetime`对象完成得快得多，尤其是当数组变大时（我们在“NumPy数组上的计算：通用函数”中介绍了这种向量化类型）。

`datetime64`和相关的`timedelta64`对象的一个细节是它们建立在*基本时间单位*之上。由于`datetime64`对象限于64位精度，可编码的时间范围是$2^{64}$乘以这个基本单位。换句话说，`datetime64`在*时间分辨率*和*最大时间跨度*之间强加了一个权衡。

例如，如果你想要纳秒级的时间分辨率，你只有足够的信息来编码$2^{64}$纳秒的范围，即不到600年。NumPy将从输入中推断出所需的单位；例如，这是一个基于天的datetime：

```
np.datetime64('2021-07-04')

numpy.datetime64('2021-07-04')
```

这是一个基于分钟的datetime：

```
np.datetime64('2021-07-04 12:00')

numpy.datetime64('2021-07-04T12:00')
```

你可以使用众多格式代码之一来强制指定任何所需的基本单位；例如，这里我们将强制指定一个基于纳秒的时间：

```
np.datetime64('2021-07-04 12:59:59.50', 'ns')

numpy.datetime64('2021-07-04T12:59:59.500000000')
```

下表摘自[NumPy datetime64文档](https://numpy.org/doc/stable/reference/arrays.datetime.html)，列出了可用的格式代码及其可以编码的相对和绝对时间跨度：

| 代码 | 含义 | 时间跨度（相对） | 时间跨度（绝对） |
|---|---|---|---|
| Y | 年 | ± 9.2e18 年 | [公元前9.2e18年, 公元后9.2e18年] |
| M | 月 | ± 7.6e17 年 | [公元前7.6e17年, 公元后7.6e17年] |
| W | 周 | ± 1.7e17 年 | [公元前1.7e17年, 公元后1.7e17年] |
| D | 天 | ± 2.5e16 年 | [公元前2.5e16年, 公元后2.5e16年] |
| h | 小时 | ± 1.0e15 年 | [公元前1.0e15年, 公元后1.0e15年] |
| m | 分钟 | ± 1.7e13 年 | [公元前1.7e13年, 公元后1.7e13年] |
| s | 秒 | ± 2.9e12 年 | [公元前2.9e9年, 公元后2.9e9年] |
| ms | 毫秒 | ± 2.9e9 年 | [公元前2.9e6年, 公元后2.9e6年] |
| us | 微秒 | ± 2.9e6 年 | [公元前290301年, 公元后294241年] |
| ns | 纳秒 | ± 292 年 | [公元1678年, 公元2262年] |
| ps | 皮秒 | ± 106 天 | [公元1969年, 公元1970年] |
| fs | 飞秒 | ± 2.6 小时 | [公元1969年, 公元1970年] |
| as | 阿秒 | ± 9.2 秒 | [公元1969年, 公元1970年] |

对于我们在现实世界中看到的数据类型，一个有用的默认值是`datetime64[ns]`，因为它可以以足够精细的精度编码一个有用的现代日期范围。

最后，我们将注意到，虽然`datetime64`数据类型解决了内置Python `datetime`类型的一些缺陷，但它缺少`datetime`特别是`dateutil`提供的许多便捷方法和函数。更多信息可以在NumPy的datetime64文档中找到。

#### Pandas中的日期和时间：两全其美

Pandas建立在刚刚讨论的所有工具之上，提供了一个`Timestamp`对象，它结合了`datetime`和`dateutil`的易用性以及`numpy.datetime64`的高效存储和向量化接口。从一组这些`Timestamp`对象中，Pandas可以构造一个`DatetimeIndex`，可用于索引`Series`或`DataFrame`中的数据；我们将在下面看到许多这样的例子。

例如，我们可以使用Pandas工具重复上面的演示。我们可以解析一个格式灵活的字符串日期，并使用格式代码输出星期几：

```
import pandas as pd
date = pd.to_datetime("4th of July, 2021")
date

Timestamp('2021-07-04 00:00:00')

date.strftime('%A')

'Sunday'
```

此外，我们可以直接在这个相同的对象上执行NumPy风格的向量化操作：date + pd.to_timedelta(np.arange(12), 'D')

```
DatetimeIndex(['2021-07-04', '2021-07-05', '2021-07-06', '2021-07-07',
              '2021-07-08', '2021-07-09', '2021-07-10', '2021-07-11',
              '2021-07-12', '2021-07-13', '2021-07-14', '2021-07-15'],
             dtype='datetime64[ns]', freq=None)
```

在下一节中，我们将更深入地探讨如何使用 Pandas 提供的工具来操作时间序列数据。

### Pandas 时间序列：按时间索引

Pandas 时间序列工具真正变得有用的地方在于，当你开始*按时间戳索引数据*时。例如，我们可以构建一个具有时间索引数据的 `Series` 对象：

```
index = pd.DatetimeIndex(['2020-07-04', '2020-08-04',
                        '2021-07-04', '2021-08-04'])
data = pd.Series([0, 1, 2, 3], index=index)
data
```

```
2020-07-04    0
2020-08-04    1
2021-07-04    2
2021-08-04    3
dtype: int64
```

现在我们有了这个 `Series` 中的数据，我们可以利用之前章节讨论过的任何 `Series` 索引模式，传入可以强制转换为日期的值：

```
data['2020-07-04':'2021-07-04']
```

```
2020-07-04    0
2020-08-04    1
2021-07-04    2
dtype: int64
```

还有一些额外的特殊日期索引操作，例如传入一个年份来获取该年所有数据的切片：

```
data['2021']
```

```
2021-07-04    2
2021-08-04    3
dtype: int64
```

稍后，我们将看到更多关于日期作为索引的便利性的例子。但首先，让我们更仔细地看看可用的时间序列数据结构。

### Pandas 时间序列数据结构

本节将介绍用于处理时间序列数据的基本 Pandas 数据结构：

- 对于*时间戳*，Pandas 提供了 `Timestamp` 类型。如前所述，它本质上是 Python 原生 `datetime` 的替代品，但基于更高效的 `numpy.datetime64` 数据类型。相关的索引结构是 `DatetimeIndex`。
- 对于*时间段*，Pandas 提供了 `Period` 类型。这编码了一个基于 `numpy.datetime64` 的固定频率区间。相关的索引结构是 `PeriodIndex`。
- 对于*时间差*或*持续时间*，Pandas 提供了 `Timedelta` 类型。`Timedelta` 是 Python 原生 `datetime.timedelta` 类型的更高效替代品，基于 `numpy.timedelta64`。相关的索引结构是 `TimedeltaIndex`。

这些日期/时间对象中最基本的是 `Timestamp` 和 `DatetimeIndex` 对象。虽然可以直接调用这些类对象，但更常见的是使用 `pd.to_datetime()` 函数，它可以解析各种格式。将单个日期传递给 `pd.to_datetime()` 会生成一个 `Timestamp`；默认情况下传递一系列日期会生成一个 `DatetimeIndex`：

```
dates = pd.to_datetime([datetime(2021, 7, 3), '4th of July, 2021',
                       '2021-Jul-6', '07-07-2021', '20210708'])
dates
```

```
DatetimeIndex(['2021-07-03', '2021-07-04', '2021-07-06', '2021-07-07',
               '2021-07-08'],
              dtype='datetime64[ns]', freq=None)
```

任何 `DatetimeIndex` 都可以通过 `to_period()` 函数转换为 `PeriodIndex`，并添加一个频率代码；这里我们将使用 'D' 表示每日频率：

```
dates.to_period('D')
```

```
PeriodIndex(['2021-07-03', '2021-07-04', '2021-07-06', '2021-07-07',
             '2021-07-08'],
            dtype='period[D]')
```

`TimedeltaIndex` 是在例如一个日期减去另一个日期时创建的：

```
dates - dates[0]
```

```
TimedeltaIndex(['0 days', '1 days', '3 days', '4 days', '5 days'],
               dtype='timedelta64[ns]', freq=None)
```

### 规则序列：pd.date_range()

为了使创建规则日期序列更加方便，Pandas 提供了几个函数：用于时间戳的 `pd.date_range()`，用于时间段的 `pd.period_range()`，以及用于时间差的 `pd.timedelta_range()`。我们已经看到 Python 的 `range()` 和 NumPy 的 `np.arange()` 接受一个起点、一个终点和一个可选的步长，并返回一个序列。类似地，`pd.date_range()` 接受一个开始日期、一个结束日期和一个可选的频率代码来创建一个规则的日期序列：

```
pd.date_range('2015-07-03', '2015-07-10')
```

```
DatetimeIndex(['2015-07-03', '2015-07-04', '2015-07-05', '2015-07-06',
               '2015-07-07', '2015-07-08', '2015-07-09', '2015-07-10'],
              dtype='datetime64[ns]', freq='D')
```

或者，日期范围可以不用起点和终点来指定，而是用一个起点和时间段数量来指定：

```
pd.date_range('2015-07-03', periods=8)
```

```
DatetimeIndex(['2015-07-03', '2015-07-04', '2015-07-05', '2015-07-06',
               '2015-07-07', '2015-07-08', '2015-07-09', '2015-07-10'],
              dtype='datetime64[ns]', freq='D')
```

可以通过修改 `freq` 参数来改变间隔，该参数默认为 D。例如，这里我们将构建一个每小时的时间戳范围：

```
pd.date_range('2015-07-03', periods=8, freq='H')
```

```
DatetimeIndex(['2015-07-03 00:00:00', '2015-07-03 01:00:00',
               '2015-07-03 02:00:00', '2015-07-03 03:00:00',
               '2015-07-03 04:00:00', '2015-07-03 05:00:00',
               '2015-07-03 06:00:00', '2015-07-03 07:00:00'],
              dtype='datetime64[ns]', freq='H')
```

要创建 Period 或 Timedelta 值的规则序列，非常相似的 `pd.period_range()` 和 `pd.timedelta_range()` 函数很有用。以下是一些月度时间段：

```
pd.period_range('2015-07', periods=8, freq='M')
```

```
PeriodIndex(['2015-07', '2015-08', '2015-09', '2015-10', '2015-11', '2015-12',
            '2016-01', '2016-02'],
           dtype='period[M]')
```

以及一个每小时递增的持续时间序列：

```
pd.timedelta_range(0, periods=6, freq='H')
```

```
TimedeltaIndex(['0 days 00:00:00', '0 days 01:00:00', '0 days 02:00:00',
               '0 days 03:00:00', '0 days 04:00:00', '0 days 05:00:00'],
              dtype='timedelta64[ns]', freq='H')
```

所有这些都需要理解 Pandas 频率代码，我们将在下一节中进行总结。

### 频率和偏移量

这些 Pandas 时间序列工具的基础是频率或日期偏移的概念。正如我们上面看到的 D（天）和 H（小时）代码，我们可以使用这样的代码来指定任何所需的频率间隔。下表总结了主要的可用代码：

| 代码 | 描述 | 代码 | 描述 |
| :--- | :--- | :--- | :--- |
| D | 日历日 | B | 工作日 |
| W | 每周 | | |
| M | 月末 | BM | 工作月末 |
| Q | 季末 | BQ | 工作季末 |
| A | 年末 | BA | 工作年末 |
| H | 小时 | BH | 工作时间 |
| T | 分钟 | | |
| S | 秒 | | |
| L | 毫秒 | | |
| U | 微秒 | | |
| N | 纳秒 | | |

月度、季度和年度频率都在指定周期的末尾标记。通过在这些代码中的任何一个后面添加 S 后缀，它们将在周期的开头标记：

| 代码 | 描述 | 代码 | 描述 |
| :--- | :--- | :--- | :--- |
| MS | 月初 | BMS | 工作月初 |
| QS | 季初 | BQS | 工作季初 |
| AS | 年初 | BAS | 工作年初 |

此外，你可以通过添加一个三字母的月份代码作为后缀来更改用于标记任何季度或年度代码的月份：

- Q-JAN, BQ-FEB, QS-MAR, BQS-APR, 等等。
- A-JAN, BA-FEB, AS-MAR, BAS-APR, 等等。

同样，可以通过添加一个三字母的星期代码来修改每周频率的分割点：

- W-SUN, W-MON, W-TUE, W-WED, 等等。

在此之上，代码可以与数字组合以指定其他频率。例如，对于 2 小时 30 分钟的频率，我们可以将小时（H）和分钟（T）代码组合如下：

```
pd.timedelta_range(0, periods=6, freq="2H30T")
```

```
TimedeltaIndex(['0 days 00:00:00', '0 days 02:30:00', '0 days 05:00:00',
               '0 days 07:30:00', '0 days 10:00:00', '0 days 12:30:00'],
              dtype='timedelta64[ns]', freq='150T')
```

所有这些短代码都指的是 Pandas 时间序列偏移量的特定实例，可以在 `pd.tseries.offsets` 模块中找到。例如，我们可以直接创建一个工作日偏移量，如下所示：

```
from pandas.tseries.offsets import BDay
pd.date_range('2015-07-01', periods=6, freq=BDay())
```

```
DatetimeIndex(['2015-07-01', '2015-07-02', '2015-07-03', '2015-07-06',
               '2015-07-07', '2015-07-08'],
              dtype='datetime64[ns]', freq='B')
```

有关频率和偏移量使用的更多讨论，请参阅 Pandas 文档中的 DateOffset 部分。

### 重采样、移位和窗口化

能够使用日期和时间作为索引来直观地组织和访问数据是 Pandas 时间序列工具的重要组成部分。索引数据的一般好处（操作期间的自动对齐、直观的数据切片和访问等）仍然适用，Pandas 还提供了一些额外的特定于时间序列的操作。

我们将在这里看一些这样的操作，以一些股票价格数据为例。因为 Pandas 主要在金融环境中开发，它包含一些非常特定于金融数据的工具。例如，附带的 `pandas-datareader` 包（可通过 `pip install pandas-datareader` 安装）知道如何从各种在线源导入数据。这里我们将加载道琼斯工业平均指数价格历史的一部分：

```
from pandas_datareader import data

djia = data.DataReader('DJIA', start='2018', end='2022',
                       data_source='yahoo')
djia.head()
```

| 日期 | 最高价 | 最低价 | 开盘价 | 收盘价 | 成交量 | 调整后收盘价 |
|---|---|---|---|---|---|---|
| 2018-01-02 | 24983.480469 | 24632.800781 | 24809.349609 | 24824.009766 | 3.367250e+09 | 24824.009766 |
| 2018-01-03 | 25033.640625 | 24719.460938 | 24850.449219 | 24922.679688 | 3.538660e+09 | 24922.679688 |
| 2018-01-04 | 25207.640625 | 24889.359375 | 24964.859375 | 25075.130859 | 3.695260e+09 | 25075.130859 |
| 2018-01-05 | 25369.890625 | 24995.640625 | 25114.919922 | 25295.869141 | 3.236620e+09 | 25295.869141 |
| 2018-01-08 | 25442.390625 | 25114.060547 | 25308.400391 | 25283.000000 | 3.242650e+09 | 25283.000000 |

为简单起见，我们只使用收盘价：

```
djia = djia['Close']
```

在完成标准的 Matplotlib 设置样板代码后（参见[待补充链接]），我们可以使用 `plot()` 方法进行可视化：

```
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')
djia.plot();
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_237_0.png)

#### 重采样与频率转换

时间序列数据的一个常见需求是以更高或更低的频率进行重采样。这可以通过 `resample()` 方法或更简单的 `asfreq()` 方法来完成。两者的主要区别在于，`resample()` 本质上是*数据聚合*，而 `asfreq()` 本质上是*数据选择*。

让我们看看道琼斯工业平均指数的收盘价，比较一下在降采样数据时两者返回的结果。这里我们将在每个商业年末对数据进行重采样：

```
djia.plot(alpha=0.5, style='-')
djia.resample('BA').mean().plot(style=':')
djia.asfreq('BA').plot(style='--');
plt.legend(['input', 'resample', 'asfreq'],
           loc='upper left');
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_238_0.png)

注意区别：在每个点上，`resample` 报告的是*前一年的平均值*，而 `asfreq` 报告的是*年末的值*。

对于升采样，`resample()` 和 `asfreq()` 基本上是等效的，尽管 `resample` 有更多可用的选项。在这种情况下，两种方法的默认行为都是将升采样的点留空，即用 NA 值填充。就像之前讨论的 `pd.fillna()` 函数一样，`asfreq()` 接受一个 `method` 参数来指定如何填充值。这里，我们将把商业日数据重采样为每日频率（即包括周末）：

```
fig, ax = plt.subplots(2, sharex=True)
data = djia.iloc[:20]

data.asfreq('D').plot(ax=ax[0], marker='o')

data.asfreq('D', method='bfill').plot(ax=ax[1], style='-o')
data.asfreq('D', method='ffill').plot(ax=ax[1], style='--o')
ax[1].legend(["back-fill", "forward-fill"]);
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_238_1.png)

由于道琼斯工业平均指数数据仅存在于商业日，顶部面板存在代表 NA 值的间隙。底部面板显示了两种填充间隙策略之间的差异：前向填充和后向填充。

#### 时间平移

另一个常见的时间序列特定操作是数据在时间上的平移。为此，pandas 提供了 `shift()` 方法，可用于将数据平移给定数量的条目。对于以固定频率采样的时间序列数据，这可以为我们提供一种探索随时间变化趋势的方法。

例如，这里我们将数据重采样为每日值，并平移 364 以计算道琼斯工业平均指数随时间变化的 1 年投资回报率：

```
djia = djia.asfreq('D', method='pad')

ROI = 100 * (djia.shift(-365) - djia) / djia
ROI.plot()
plt.ylabel('% Return on Investment after 1 year');
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_239_0.png)

最差的 1 年回报率出现在 2019 年 3 月左右，而与冠状病毒相关的市场崩盘恰好在一年后。正如你可能预料的那样，最好的 1 年回报率出现在 2020 年 3 月，那是给那些有足够远见或运气在低位买入的人的。

这有助于我们看到谷歌股票的整体趋势：迄今为止，投资谷歌最赚钱的时间（事后看来并不意外）是在其 IPO 后不久，以及 2009 年经济衰退中期。

#### 滚动窗口

滚动统计是 Pandas 实现的第三种时间序列特定操作。这可以通过 `Series` 和 `DataFrame` 对象的 `rolling()` 属性来完成，该属性返回一个类似于我们在 `groupby` 操作中看到的视图（参见“聚合与分组”）。这个滚动视图默认提供许多聚合操作。

例如，这里是股票价格的一年期居中滚动均值和标准差：

```
rolling = djia.rolling(365, center=True)

data = pd.DataFrame({'input': djia,
                     'one-year rolling_mean': rolling.mean(),
                     'one-year rolling_median': rolling.median()})
ax = data.plot(style=['-', '--', ':'])
ax.lines[0].set_alpha(0.3)
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_239_1.png)

与分组操作一样，`aggregate()` 和 `apply()` 方法可用于自定义滚动计算。

### 进一步学习资源

本节仅简要概述了 Pandas 提供的一些最基本的时间序列工具功能；更全面的讨论，你可以参考 Pandas 在线文档的“时间序列/日期”部分。

另一个极好的资源是 Wes McKinney 的教科书 [Python for Data Analysis](https://www.oreilly.com/library/view/python-for-data/9781491957653/)（O'Reilly, 2017）。尽管它已有几年历史，但它仍然是关于 Pandas 使用的宝贵资源。特别是，这本书在商业和金融背景下强调时间序列工具，并更侧重于商业日历、时区及相关主题的具体细节。

一如既往，你也可以使用 IPython 的帮助功能来探索和尝试此处讨论的函数和方法的更多选项。我发现这通常是学习新 Python 工具的最佳方式。

### 示例：可视化西雅图自行车流量

作为处理一些时间序列数据的更复杂示例，让我们看看西雅图弗里蒙特桥的自行车流量。这些数据来自一个自动自行车计数器，该计数器于 2012 年底安装，桥的东西两侧人行道上装有感应器。每小时的自行车流量可以从 http://data.seattle.gov/ 下载；这是数据集的直接链接。

截至 2022 年初，CSV 可以按如下方式下载：

```
# url = ('https://data.seattle.gov/api/views/65db-xm6k/'
#        'rows.csv?accessType=DOWNLOAD')
# !cd data && curl -o FremontBridge.csv {url}
```

下载此数据集后，我们可以使用 Pandas 将 CSV 输出读取到 DataFrame 中。我们将指定我们希望将日期作为索引，并且希望自动解析这些日期：

```
data = pd.read_csv('data/FremontBridge.csv', index_col='Date', parse_dates=True)
data.head()
```

| 日期 | 弗里蒙特桥总计 | 弗里蒙特桥东侧人行道 | 弗里蒙特桥西侧人行道 |
| :--- | :--- | :--- | :--- |
| 2019-11-01 00:00:00 | 12.0 | 7.0 | 5.0 |
| 2019-11-01 01:00:00 | 7.0 | 0.0 | 7.0 |
| 2019-11-01 02:00:00 | 1.0 | 0.0 | 1.0 |
| 2019-11-01 03:00:00 | 6.0 | 6.0 | 0.0 |
| 2019-11-01 04:00:00 | 6.0 | 5.0 | 1.0 |

为方便起见，我们将缩短列名：

```
data.columns = ['Total', 'East', 'West']
```

现在让我们看看这些数据的摘要统计信息：

```
data.dropna().describe()
```

| | 总计 | 东侧 | 西侧 |
|---|---|---|---|
| 计数 | 147255.000000 | 147255.000000 | 147255.000000 |
| 均值 | 110.341462 | 50.077763 | 60.263699 |
| 标准差 | 140.422051 | 64.634038 | 87.252147 |
| 最小值 | 0.000000 | 0.000000 | 0.000000 |
| 25% | 14.000000 | 6.000000 | 7.000000 |
| 50% | 60.000000 | 28.000000 | 30.000000 |
| 75% | 145.000000 | 68.000000 | 74.000000 |
| 最大值 | 1097.000000 | 698.000000 | 850.000000 |

### 可视化数据

我们可以通过可视化数据来获得一些洞察。让我们从绘制原始数据开始：

```
data.plot()
plt.ylabel('Hourly Bicycle Count');
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_241_0.png)

大约 150,000 个每小时样本点过于密集，我们无法从中获得太多信息。我们可以通过将数据重采样到更粗的网格来获得更多洞察。让我们按周重采样：

```
weekly = data.resample('W').sum()
weekly.plot(style=['-', ':', '--'])
plt.ylabel('Weekly bicycle count');
```

![](img/35dfe77dc27e9ce6009e9c204a349fe5_241_1.png)

这向我们展示了一些有趣的季节性趋势：正如你可能预料的那样，人们在夏天骑自行车比在冬天多，甚至在特定季节内，自行车使用量每周都有变化（可能取决于天气；参见[待补充链接]，我们在那里进一步探讨这一点）。此外，从 2020 年初开始，疫情对通勤模式的影响相当明显。

另一种聚合数据的便捷方法是使用滚动均值，利用 `pd.rolling_mean()` 函数。这里我们将对数据进行30天滚动均值计算，并确保窗口居中：

```
daily = data.resample('D').sum()
daily.rolling(30, center=True).sum().plot(style=['-', ':', '--'])
plt.ylabel('mean hourly count');
```

![](img/35dfe77dc27e9ce6009e9c20a349fe5_242_0.png)

结果的锯齿状是由于窗口的硬性截断造成的。我们可以使用窗口函数（例如高斯窗口）来获得更平滑的滚动均值版本。以下代码指定了窗口的宽度（我们选择了50天）以及窗口内高斯函数的宽度（我们选择了10天）：

```
daily.rolling(50, center=True,
              win_type='gaussian').sum(std=10).plot(style=['-', ':', '--']);
```

![](img/35dfe77dc27e9ce6009e9c20a349fe5_242_1.png)

### 深入探究数据

虽然这些平滑的数据视图有助于了解数据的总体趋势，但它们隐藏了许多有趣的结构。例如，我们可能想查看作为一天中时间函数的平均交通流量。我们可以使用“聚合与分组”中讨论的 GroupBy 功能来实现这一点：

```
by_time = data.groupby(data.index.time).mean()
hourly_ticks = 4 * 60 * 60 * np.arange(6)
by_time.plot(xticks=hourly_ticks, style=['-', ':', '--']);
```

![](img/35dfe77dc27e9ce6009e9c20a349fe5_242_2.png)

每小时交通流量呈强双峰分布，峰值出现在早上8点左右和下午5点左右。这很可能是通勤交通大量过桥的有力证据。数据还显示存在方向性差异：根据数据，东侧人行道在上午通勤时段使用更多，而西侧人行道在下午通勤时段使用更多。

我们可能还好奇事情如何随星期几而变化。同样，我们可以用一个简单的 groupby 来实现：

```
by_weekday = data.groupby(data.index.dayofweek).mean()
by_weekday.index = ['Mon', 'Tues', 'Wed', 'Thurs', 'Fri', 'Sat', 'Sun']
by_weekday.plot(style=['-', ':', '--']);
```

![](img/35dfe77dc27e9ce6009e9c20a349fe5_243_0.png)

这显示了工作日和周末总量之间的显著差异，周一至周五的平均过桥骑行者数量大约是周六和周日的两倍。

考虑到这一点，让我们进行一个复合 GroupBy，查看工作日与周末的每小时趋势。我们将首先按标记周末的标志和一天中的时间进行分组：

```
weekend = np.where(data.index.weekday < 5, 'Weekday', 'Weekend')
by_time = data.groupby([weekend, data.index.time]).mean()
```

现在，我们将使用 [即将发布的链接] 中描述的一些 Matplotlib 工具来并排绘制两个面板：

```
import matplotlib.pyplot as plt
fig, ax = plt.subplots(1, 2, figsize=(14, 5))
by_time.loc['Weekday'].plot(ax=ax[0], title='Weekdays',
                           xticks=hourly_ticks, style=['-', ':', '--'])
by_time.loc['Weekend'].plot(ax=ax[1], title='Weekends',
                           xticks=hourly_ticks, style=['-', ':', '--']);
```

![](img/35dfe77dc27e9ce6009e9c20a349fe5_243_1.png)

结果非常有趣：我们看到工作日期间是双峰通勤模式，而周末是单峰休闲模式。更详细地挖掘这些数据，并研究天气、温度、一年中的时间以及其他因素对人们通勤模式的影响，将会很有趣；进一步的讨论，请参阅我的博文“西雅图的骑行量真的在增加吗？”，该文使用了此数据的一个子集。我们还将在 [即将发布的链接] 的建模背景下重新审视此数据集。

## 高性能 Pandas：eval() 和 query()

正如我们在前面章节中已经看到的，PyData 技术栈的强大之处在于 NumPy 和 Pandas 能够通过直观的语法将基本操作推送到 C 层执行：例如 NumPy 中的向量化/广播操作，以及 Pandas 中的分组类型操作。虽然这些抽象对于许多常见用例来说既高效又有效，但它们通常依赖于创建临时中间对象，这可能导致计算时间和内存使用方面的不必要开销。

为了解决这个问题，pandas 包含一些方法，允许你直接访问 C 速度的操作，而无需昂贵的中间数组分配。这些就是 `eval()` 和 `query()` 函数，它们依赖于 `Numexpr` 包。在本笔记本中，我们将介绍它们的用法，并给出一些关于何时可能考虑使用它们的经验法则。

### 动机：query() 和 eval()：复合表达式

我们之前已经看到 NumPy 和 Pandas 支持快速的向量化操作；例如，当添加两个数组的元素时：

```
import numpy as np
rng = np.random.default_rng(42)
x = rng.random(1000000)
y = rng.random(1000000)
%timeit x + y
```

2.21 ms ± 142 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)

正如“NumPy 数组的计算：通用函数”中所讨论的，这比通过 Python 循环或列表推导式进行加法要快得多：

```
%timeit np.fromiter((xi + yi for xi, yi in zip(x, y)),
                    dtype=x.dtype, count=len(x))
```

263 ms ± 43.4 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)

但是，当计算复合表达式时，这种抽象的效率可能会降低。例如，考虑以下表达式：

```
mask = (x > 0.5) & (y < 0.5)
```

因为 NumPy 会计算每个子表达式，所以这大致等同于：

```
tmp1 = (x > 0.5)
tmp2 = (y < 0.5)
mask = tmp1 & tmp2
```

换句话说，*每个中间步骤都在内存中显式分配*。如果 `x` 和 `y` 数组非常大，这可能导致显著的内存和计算开销。Numexpr 库使你能够逐元素计算这种复合表达式，而无需分配完整的中间数组。`Numexpr 文档` 有更多细节，但目前只需说明该库接受一个 *字符串*，该字符串给出了你想要计算的 NumPy 风格表达式：

```
import numexpr
mask_numexpr = numexpr.evaluate('(x > 0.5) & (y < 0.5)')
np.allclose(mask, mask_numexpr)
```

True

这里的好处是 Numexpr 以一种尽可能避免临时数组的方式计算表达式，因此可能比 NumPy 高效得多，尤其是在对大数组进行长序列计算时。我们将在此讨论的 Pandas `eval()` 和 `query()` 工具在概念上是相似的，并且依赖于 Numexpr 包。

### pandas.eval() 用于高效操作

Pandas 中的 `eval()` 函数使用字符串表达式来高效地计算 `DataFrame` 对象上的操作。例如，考虑以下数据：

```
import pandas as pd
nrows, ncols = 100000, 100
df1, df2, df3, df4 = (pd.DataFrame(rng.random((nrows, ncols)))
                    for i in range(4))
```

要使用典型的 Pandas 方法计算所有四个 `DataFrame` 的总和，我们可以直接写出求和：

```
%timeit df1 + df2 + df3 + df4

73.2 ms ± 6.72 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

通过将表达式构建为字符串，可以通过 `pd.eval` 计算出相同的结果：

```
%timeit pd.eval('df1 + df2 + df3 + df4')

34 ms ± 4.2 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

该表达式的 `eval()` 版本大约快 50%（并且使用更少的内存），同时给出相同的结果：

```
np.allclose(df1 + df2 + df3 + df4,
           pd.eval('df1 + df2 + df3 + df4'))

True
```

#### pd.eval() 支持的操作

`pd.eval()` 支持广泛的操作。为了演示这些操作，我们将使用以下整数数据：

```
df1, df2, df3, df4, df5 = (pd.DataFrame(rng.integers(0, 1000, (100, 3)))
                         for i in range(5))
```

##### 算术运算符

`pd.eval()` 支持所有算术运算符。例如：

```
result1 = -df1 * df2 / (df3 + df4) - df5
result2 = pd.eval('-df1 * df2 / (df3 + df4) - df5')
np.allclose(result1, result2)

True
```

##### 比较运算符

`pd.eval()` 支持所有比较运算符，包括链式表达式：

```
result1 = (df1 < df2) & (df2 <= df3) & (df3 != df4)
result2 = pd.eval('df1 < df2 <= df3 != df4')
np.allclose(result1, result2)
```

##### 位运算符

`pd.eval()` 支持 `&` 和 `|` 位运算符：

```
result1 = (df1 < 0.5) & (df2 < 0.5) | (df3 < df4)
result2 = pd.eval('(df1 < 0.5) & (df2 < 0.5) | (df3 < df4)')
np.allclose(result1, result2)
```

True

此外，它还支持在布尔表达式中使用字面量 `and` 和 `or`：

```
result3 = pd.eval('(df1 < 0.5) and (df2 < 0.5) or (df3 < df4)')
np.allclose(result1, result3)
```

True

##### 对象属性和索引

`pd.eval()` 支持通过 `obj.attr` 语法访问对象属性，以及通过 `obj[index]` 语法访问索引：

```
result1 = df2.T[0] + df3.iloc[1]
result2 = pd.eval('df2.T[0] + df3.iloc[1]')
np.allclose(result1, result2)
```

True

##### 其他操作

其他操作，如函数调用、条件语句、循环以及其他更复杂的构造，目前在 `pd.eval()` 中*尚未*实现。如果你想执行这些更复杂的表达式类型，可以使用 Numexpr 库本身。

### 用于按列操作的 DataFrame.eval()

正如 Pandas 有一个顶层的 `pd.eval()` 函数一样，`DataFrame` 对象也有一个 `eval()` 方法，其工作方式类似。`eval()` 方法的好处在于可以*按名称*引用列。我们将使用这个带标签的数组作为示例：

```
df = pd.DataFrame(rng.random((1000, 3)), columns=['A', 'B', 'C'])
df.head()
```

| | A | B | C |
|---|---|---|---|
| 0 | 0.850888 | 0.966709 | 0.958690 |
| 1 | 0.820126 | 0.385686 | 0.061402 |
| 2 | 0.059729 | 0.831768 | 0.652259 |
| 3 | 0.244774 | 0.140322 | 0.041711 |
| 4 | 0.818205 | 0.753384 | 0.578851 |

使用上面的 `pd.eval()`，我们可以这样计算涉及这三列的表达式：

```
result1 = (df['A'] + df['B']) / (df['C'] - 1)
result2 = pd.eval("(df.A + df.B) / (df.C - 1)")
np.allclose(result1, result2)
```

True

`DataFrame.eval()` 方法允许更简洁地计算涉及列的表达式：

```
result3 = df.eval('(A + B) / (C - 1)')
np.allclose(result1, result3)
```

True

注意，这里我们在求值表达式中将*列名视为变量*，结果正是我们所期望的。

#### DataFrame.eval() 中的赋值

除了刚才讨论的选项外，`DataFrame.eval()` 还允许对任何列进行赋值。让我们使用之前的 DataFrame，它包含 'A'、'B' 和 'C' 列：

```
df.head()
```

| | A | B | C |
|---|---|---|---|
| 0 | 0.850888 | 0.966709 | 0.958690 |
| 1 | 0.820126 | 0.385686 | 0.061402 |
| 2 | 0.059729 | 0.831768 | 0.652259 |
| 3 | 0.244774 | 0.140322 | 0.041711 |
| 4 | 0.818205 | 0.753384 | 0.578851 |

我们可以使用 `df.eval()` 创建一个新列 'D'，并为其分配一个由其他列计算出的值：

```
df.eval('D = (A + B) / C', inplace=True)
df.head()
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | 0.850888 | 0.966709 | 0.958690 | 1.895916 |
| 1 | 0.820126 | 0.385686 | 0.061402 | 19.638139 |
| 2 | 0.059729 | 0.831768 | 0.652259 | 1.366782 |
| 3 | 0.244774 | 0.140322 | 0.041711 | 9.232370 |
| 4 | 0.818205 | 0.753384 | 0.578851 | 2.715013 |

同样，可以修改任何现有列：

```
df.eval('D = (A - B) / C', inplace=True)
df.head()
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | 0.850888 | 0.966709 | 0.958690 | -0.120812 |
| 1 | 0.820126 | 0.385686 | 0.061402 | 7.075399 |
| 2 | 0.059729 | 0.831768 | 0.652259 | -1.183638 |
| 3 | 0.244774 | 0.140322 | 0.041711 | 2.504142 |
| 4 | 0.818205 | 0.753384 | 0.578851 | 0.111982 |

#### DataFrame.eval() 中的局部变量

`DataFrame.eval()` 方法支持一种额外的语法，使其能够与局部 Python 变量一起工作。考虑以下情况：

```
column_mean = df.mean(1)
result1 = df['A'] + column_mean
result2 = df.eval('A + @column_mean')
np.allclose(result1, result2)

True
```

这里的 `@` 字符标记一个*变量名*而不是*列名*，它允许你高效地计算涉及两个“命名空间”的表达式：列的命名空间和 Python 对象的命名空间。请注意，这个 `@` 字符仅由 `DataFrame.eval()` *方法*支持，而不被 `pandas.eval()` *函数*支持，因为 `pandas.eval()` 函数只能访问一个（Python）命名空间。

### DataFrame.query() 方法

`DataFrame` 还有另一个基于求值字符串的方法，称为 `query()` 方法。考虑以下情况：

```
result1 = df[(df.A < 0.5) & (df.B < 0.5)]
result2 = pd.eval('df[(df.A < 0.5) & (df.B < 0.5)]')
np.allclose(result1, result2)

True
```

与我们在讨论 `DataFrame.eval()` 时使用的示例一样，这是一个涉及 `DataFrame` 列的表达式。然而，它无法用 `DataFrame.eval()` 语法来表达！相反，对于这种类型的过滤操作，你可以使用 `query()` 方法：

```
result2 = df.query('A < 0.5 and B < 0.5')
np.allclose(result1, result2)

True
```

除了计算效率更高之外，与掩码表达式相比，它也更容易阅读和理解。请注意，`query()` 方法也接受 `@` 标志来标记局部变量：

```
Cmean = df['C'].mean()
result1 = df[(df.A < Cmean) & (df.B < Cmean)]
result2 = df.query('A < @Cmean and B < @Cmean')
np.allclose(result1, result2)

True
```

### 性能：何时使用这些函数

在考虑是否使用 `eval()` 和 `query()` 时，有两个考虑因素：*计算时间*和*内存使用*。内存使用是最可预测的方面。如前所述，每个涉及 NumPy 数组或 Pandas `DataFrame` 的复合表达式都会导致临时数组的隐式创建：例如，这个：

```
x = df[(df.A < 0.5) & (df.B < 0.5)]
```

大致等同于这个：

```
tmp1 = df.A < 0.5
tmp2 = df.B < 0.5
tmp3 = tmp1 & tmp2
x = df[tmp3]
```

如果临时 `DataFrame` 的大小与你的可用系统内存（通常是几 GB）相比很大，那么使用 `eval()` 或 `query()` 表达式是个好主意。你可以使用以下方法检查数组的大致大小（以字节为单位）：

```
df.values.nbytes

32000
```

在性能方面，即使你没有耗尽系统内存，`eval()` 也可能更快。问题在于你的临时对象与系统 L1 或 L2 CPU 缓存大小（通常是几 MB）的比较；如果它们大得多，那么 `eval()` 可以避免在不同内存缓存之间移动值的潜在缓慢操作。实际上，我发现传统方法与 `eval`/`query` 方法之间的计算时间差异通常并不显著——如果有的话，对于较小的数组，传统方法更快！`eval`/`query` 的主要好处在于节省内存，以及它们有时提供的更简洁的语法。

我们在这里涵盖了 `eval()` 和 `query()` 的大部分细节；有关更多信息，你可以参考 Pandas 文档。特别是，可以指定不同的解析器和引擎来运行这些查询；有关详细信息，请参阅“增强性能”部分中的讨论。

### 进一步资源

在本章中，我们涵盖了有效使用 Pandas 进行数据分析的许多基础知识。然而，我们的讨论省略了很多内容。要了解更多关于 Pandas 的知识，我推荐以下资源：

- **Pandas 在线文档**：这是获取该软件包完整文档的首选来源。虽然文档中的示例通常是小型生成的数据集，但选项的描述是完整的，并且通常对于理解各种函数的使用非常有用。
- *Python for Data Analysis* 由 Wes McKinney（Pandas 的原始创建者）撰写，这本书包含了比我们在本章中所能容纳的更多关于 Pandas 包的细节。特别是，他深入探讨了时间序列工具，这是他作为金融顾问的看家本领。这本书还有许多将 Pandas 应用于从真实世界数据集中获取见解的有趣示例。
- *Effective Pandas* 是 Pandas 开发者 Tom Augspurger 撰写的一本简短的电子书，它提供了如何以有效和地道的方式使用 Pandas 库全部功能的简明概述。
- *Pandas on PyVideo*：从 PyCon 到 SciPy 再到 PyData，许多会议都展示了 Pandas 开发者和高级用户的教程。特别是 PyCon 教程，往往由经过严格审查的演讲者主讲。

利用这些资源，结合本章给出的讲解，我希望你将能够使用 Pandas 来解决你遇到的任何数据分析问题！

## 关于作者

**杰克·范德普拉斯**是谷歌研究院的一名软件工程师，致力于开发支持数据密集型研究的工具。他维护着一个名为*Pythonic Perambulations*的技术博客，分享与统计学、开源软件以及Python科学计算相关的教程和观点。他创建并开发了用于数据密集型科学的Python工具，包括Scikit-Learn、SciPy、AstroPy、Altair、JAX等众多软件包。他积极参与更广泛的数据科学社区，在数据科学领域的各种会议上就科学计算主题进行演讲和授课。