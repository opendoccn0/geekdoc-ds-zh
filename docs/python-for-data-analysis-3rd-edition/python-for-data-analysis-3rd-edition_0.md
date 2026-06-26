# 数据分析 Python 指南，第 3 版

# 第 1 章 准备工作

## 1.1 本书内容是什么？

本书关注的是在 Python 中操作、处理、清洗和整理数据的具体细节。我的目标是提供一份指南，涵盖 Python 编程语言及其面向数据的库生态系统和工具中那些能让你成为高效数据分析师的部分。虽然书名中有“数据分析”，但重点特别放在 Python 编程、库和工具上，而非数据分析方法论。这是你进行数据分析*所需*的 Python 编程。

在我最初于 2012 年出版本书后不久，人们开始使用“数据科学”这个术语来笼统地描述从简单的描述性统计到更高级的统计分析和机器学习的一切。用于数据分析（或数据科学）的 Python 开源生态系统自那时起也得到了显著扩展。现在有许多其他书籍专门关注这些更高级的方法论。我希望本书能提供足够的准备，使你能够继续学习更特定领域的资源。

> **注意**
> 有些人可能会将本书的大部分内容描述为“数据操作”而非“数据分析”。我们也使用“整理”或“清洗”等术语来指代数据操作。

### 数据类型有哪些？

当我说“数据”时，我具体指的是什么？主要关注点是*结构化数据*，这是一个有意为之的模糊术语，涵盖了多种常见的数据形式，例如：

*   表格或类似电子表格的数据，其中每列可以是不同的类型（字符串、数值、日期或其他）。这包括通常存储在关系数据库或制表符或逗号分隔的文本文件中的大多数数据类型。
*   多维数组（矩阵）。
*   通过关键列相互关联的多个数据表（对于 SQL 用户来说，这些列可能是主键或外键）。
*   等间隔或不等间隔的时间序列。

这绝不是一个完整的列表。尽管可能并不总是显而易见，但很大一部分数据集可以转换为更适合分析和建模的结构化形式。如果不能，也许可以从数据集中提取特征到结构化形式中。例如，一组新闻文章可以处理成词频表，然后用于进行情感分析。

大多数使用电子表格程序（如 Microsoft Excel，可能是世界上使用最广泛的数据分析工具）的用户，对这些类型的数据都不会感到陌生。

## 1.2 为什么选择 Python 进行数据分析？

对许多人来说，Python 编程语言具有强大的吸引力。自 1991 年首次出现以来，Python 已成为最受欢迎的解释型编程语言之一，与 Perl、Ruby 等并列。自 2005 年左右起，Python 和 Ruby 因其众多的 Web 框架（如 Rails（Ruby）和 Django（Python））而特别流行于构建网站。这类语言通常被称为*脚本*语言，因为它们可用于快速编写小程序或*脚本*以自动化其他任务。我不喜欢“脚本语言”这个术语，因为它带有一种暗示，即它们不能用于构建严肃的软件。在解释型语言中，由于各种历史和文化原因，Python 已经发展出一个庞大而活跃的科学计算和数据分析社区。在过去的 20 年里，Python 已从一种前沿或“风险自负”的科学计算语言，发展成为学术界和工业界中数据科学、机器学习和通用软件开发最重要的语言之一。

对于数据分析、交互式计算和数据可视化，Python 不可避免地会与其他广泛使用的开源和商业编程语言及工具（如 R、MATLAB、SAS、Stata 等）进行比较。近年来，Python 改进的开源库（如 pandas 和 scikit-learn）使其成为数据分析任务的热门选择。结合 Python 在通用软件工程方面的整体优势，它是构建数据应用程序的首选语言的绝佳选择。

### Python 作为粘合剂

Python 在科学计算方面取得成功的一部分原因在于其易于集成 C、C++和 FORTRAN 代码。大多数现代计算环境共享一组类似的遗留 FORTRAN 和 C 库，用于执行线性代数、优化、积分、快速傅里叶变换和其他类似算法。对于许多使用 Python 将数十年遗留软件粘合在一起的公司和国家实验室来说，情况也是如此。

许多程序由少量代码组成，其中大部分时间都花在这些代码上，而大量的“粘合代码”则不常运行。在许多情况下，粘合代码的执行时间微不足道；将精力投入到优化计算瓶颈上最为有效，有时可以通过将代码迁移到更底层的语言（如 C）来实现。

### 解决“两种语言”问题

在许多组织中，使用更专业的计算语言（如 SAS 或 R）来研究、原型设计和测试新想法，然后将这些想法移植到用 Java、C#或 C++编写的更大生产系统中，是很常见的做法。人们越来越发现，Python 不仅适合进行研究和原型设计，也适合构建生产系统。当一种语言就能满足需求时，为什么要维护两种开发环境呢？我相信越来越多的公司会走这条路，因为让研究人员和软件工程师使用同一套编程工具通常能带来显著的组织效益。



过去十年间，出现了一些解决“双语言”问题的新方法，例如 Julia 编程语言。在许多情况下，要充分发挥 Python 的优势，*需要*使用 C 或 C++等低级语言进行编程，并为该代码创建 Python 绑定。话虽如此，像 Numba 这样的库提供的“即时”（JIT）编译器技术，为在不离开 Python 编程环境的情况下，在许多计算算法中实现卓越性能提供了一条途径。

## 为何不选择 Python？

虽然 Python 是构建多种分析应用和通用系统的优秀环境，但也存在一些 Python 可能不太适用的用途。

由于 Python 是一种解释型编程语言，通常大多数 Python 代码的运行速度会显著慢于用 Java 或 C++等编译语言编写的代码。由于*程序员时间*通常比*CPU 时间*更有价值，许多人乐于接受这种权衡。然而，在对延迟要求极低或资源利用要求苛刻的应用（例如高频交易系统）中，花费时间在 C++等低级（但生产力也较低）语言中编程以实现最大可能性能，可能是值得的。

Python 对于构建高度并发、多线程的应用程序可能是一个具有挑战性的语言，特别是那些包含许多 CPU 密集型线程的应用程序。原因在于它具有所谓的*全局解释器锁*（GIL），这是一种防止解释器一次执行多条 Python 指令的机制。GIL 存在的技术原因超出了本书的范围。虽然在许多大数据处理应用中，确实可能需要计算机集群在合理时间内处理数据集，但仍然存在需要单进程、多线程系统的情况。

这并不是说 Python 无法执行真正的多线程并行代码。使用原生多线程（在 C 或 C++中）的 Python C 扩展可以在不受 GIL 影响的情况下并行运行代码，只要它们不需要与 Python 对象进行频繁交互。

# 1.3 核心 Python 库

对于那些不太熟悉 Python 数据生态系统以及本书中使用的库的人，我将简要介绍其中一些。

## NumPy

[NumPy](https://numpy.org)（Numerical Python 的缩写）长期以来一直是 Python 数值计算的基石。它为大多数涉及 Python 数值数据的科学应用提供了所需的数据结构、算法和库粘合剂。NumPy 包含但不限于：

*   一个快速高效的多维数组对象`ndarray`

*   用于对数组执行逐元素计算或数组间数学运算的函数

*   用于将基于数组的数据集读写到磁盘的工具

*   线性代数运算、傅里叶变换和随机数生成

*   一个成熟的 C API，使 Python 扩展和原生 C 或 C++代码能够访问 NumPy 的数据结构和计算设施

除了 NumPy 为 Python 带来的快速数组处理能力外，它在数据分析中的主要用途之一是作为在算法和库之间传递数据的容器。对于数值数据，NumPy 数组比其他内置 Python 数据结构在存储和操作数据方面更高效。此外，用 C 或 Fortran 等低级语言编写的库可以直接操作存储在 NumPy 数组中的数据，而无需将数据复制到其他内存表示中。因此，许多 Python 数值计算工具要么将 NumPy 数组作为主要数据结构，要么旨在与 NumPy 互操作。

## pandas

[pandas](https://pandas.pydata.org)提供了高级数据结构和函数，旨在使处理结构化或表格数据变得快速、简单且富有表现力。自 2010 年出现以来，它帮助 Python 成为一个强大且高效的数据分析环境。本书中将使用的主要 pandas 对象是`DataFrame`（一个具有行和列标签的表格化、面向列的数据结构）和`Series`（一个一维带标签的数组对象）。

pandas 将 NumPy 的数组计算思想与电子表格和关系数据库（如 SQL）中的数据操作能力相结合。它提供了便捷的索引功能，便于重塑、切片、执行聚合以及选择数据子集。由于数据操作、准备和清理是数据分析中如此重要的技能，pandas 是本书的主要关注点之一。

作为背景介绍，我于 2008 年初在 AQR 资本管理公司（一家量化投资管理公司）任职期间开始构建 pandas。当时，我有一系列独特的需求，而我手头的任何单一工具都无法很好地满足：

*   支持自动或显式数据对齐的带标签轴的数据结构——这可以防止因数据未对齐以及处理来自不同源、索引不同的数据而导致的常见错误

*   集成的时间序列功能

*   相同的数据结构同时处理时间序列数据和非时间序列数据

*   保留元数据的算术运算和归约操作

*   灵活处理缺失数据

*   合并和其他关系操作，这些操作在流行数据库（例如基于 SQL 的数据库）中很常见

我希望能够在一个地方完成所有这些操作，最好使用一种适合通用软件开发的语言。Python 是这方面的良好候选语言，但当时还没有一套集成的数据结构和工具提供此功能。由于最初是为解决金融和商业分析问题而构建的，pandas 具有特别深入的时间序列功能以及非常适合处理业务流程生成的时间索引数据的工具。

2011 年和 2012 年的大部分时间，我与我的前 AQR 同事 Adam Klein 和 Chang She 一起扩展了 pandas 的功能。2013 年，我不再深度参与日常项目开发，此后 pandas 已成为一个完全由社区拥有和维护的项目，拥有全球超过 2000 名独立贡献者。

对于使用 R 语言进行统计计算的用户来说，DataFrame 这个名字会很熟悉，因为该对象就是以类似的 R `data.frame`对象命名的。与 Python 不同，数据框是 R 编程语言及其标准库的内置部分。因此，pandas 中的许多功能通常是 R 核心实现的一部分，或者由附加包提供。

pandas 这个名字本身源自*面板数据*（panel data），这是一个计量经济学术语，指多维结构化数据集，同时也是对*Python 数据分析*（Python data analysis）这个短语的巧妙化用。

## matplotlib

[matplotlib](https://matplotlib.org)是用于生成图表和其他二维数据可视化的最流行 Python 库。它最初由 John D. Hunter 创建，现在由一个大型开发团队维护。它旨在创建适合出版的图表。虽然 Python 程序员还有其他可视化库可用，但 matplotlib 仍然被广泛使用，并且与生态系统其余部分集成得相当好。我认为将其作为默认可视化工具是一个稳妥的选择。

## IPython 和 Jupyter



[IPython 项目](https://ipython.org)始于 2001 年，最初是 Fernando Pérez 的一个副项目，旨在打造一个更好的交互式 Python 解释器。在随后的 20 年里，它已成为现代 Python 数据栈中最重要的工具之一。虽然 IPython 本身不提供任何计算或数据分析工具，但它专为交互式计算和软件开发工作而设计。它鼓励一种*执行-探索*的工作流程，而非许多其他编程语言典型的*编辑-编译-运行*工作流程。它还提供了与操作系统 shell 和文件系统的集成访问；这在许多情况下减少了在终端窗口和 Python 会话之间切换的需要。由于数据分析编码的大部分工作涉及探索、试错和迭代，IPython 可以帮助你更快地完成工作。

2014 年，Fernando 和 IPython 团队宣布了[Jupyter 项目](https://jupyter.org)，这是一个更广泛的倡议，旨在设计与语言无关的交互式计算工具。IPython 的 Web 笔记本成为了 Jupyter Notebook，现在支持超过 40 种编程语言。IPython 系统现在可以作为*内核*（一种编程语言模式）与 Jupyter 一起使用 Python。

IPython 本身已成为更广泛的 Jupyter 开源项目的一个组成部分，该项目为交互式和探索性计算提供了一个高效的环境。其最古老、最简单的“模式”是一个增强的 Python shell，旨在加速 Python 代码的编写、测试和调试。你也可以通过 Jupyter Notebook 使用 IPython 系统，这是一个基于 Web 的交互式代码“笔记本”，支持数十种编程语言。IPython shell 和 Jupyter Notebook 对于数据探索和可视化特别有用。

Jupyter Notebook 系统还允许你使用 Markdown 和 HTML 编写内容，为你提供了一种创建包含代码和文本的富文本文档的方法。其他编程语言也为 Jupyter 实现了内核，使你能够在 Jupyter 中使用 Python 以外的语言。

我个人在 Python 工作中经常使用 IPython 和 Jupyter，无论是运行、调试还是测试代码。

在[配套书籍材料](https://github.com/wesm/pydata-book)中，你会发现包含每章所有代码示例的 Jupyter Notebook。

## SciPy

[SciPy](https://scipy.org)是一系列软件包的集合，解决了科学计算中的许多基础性问题。以下是其各个模块中包含的一些工具：

`scipy.integrate`

数值积分例程和微分方程求解器

`scipy.linalg`

线性代数例程和矩阵分解，扩展了`numpy.linalg`提供的功能

`scipy.optimize`

函数优化器（最小化器）和求根算法

`scipy.signal`

信号处理工具

`scipy.sparse`

稀疏矩阵和稀疏线性系统求解器

`scipy.special`

对 SPECFUN 的封装，这是一个实现了许多常见数学函数（如`gamma`函数）的 Fortran 库

`scipy.stats`

标准的连续和离散概率分布（密度函数、采样器、连续分布函数）、各种统计检验以及更多描述性统计

NumPy 和 SciPy 共同构成了许多传统科学计算应用相当完整和成熟的计算基础。

## scikit-learn

自 2010 年项目启动以来，[scikit-learn](https://scikit-learn.org)已成为 Python 程序员的首选通用机器学习工具包。截至本文撰写时，已有超过 2000 名不同的个人为该项目贡献了代码。它包含用于以下模型的子模块：

*   分类：SVM、最近邻、随机森林、逻辑回归等。

*   回归：Lasso、岭回归等。

*   聚类：*k*-均值、谱聚类等。

*   降维：PCA、特征选择、矩阵分解等。

*   模型选择：网格搜索、交叉验证、评估指标

*   预处理：特征提取、归一化

与 pandas、statsmodels 和 IPython 一起，scikit-learn 对于使 Python 成为高效的数据科学编程语言至关重要。虽然我无法在本书中包含 scikit-learn 的全面指南，但我将简要介绍其一些模型以及如何与本书中介绍的其他工具一起使用。

## statsmodels

[statsmodels](https://statsmodels.org)是一个统计分析软件包，其种子源于斯坦福大学统计学教授 Jonathan Taylor 的工作，他实现了 R 编程语言中流行的许多回归分析模型。Skipper Seabold 和 Josef Perktold 于 2010 年正式创建了新的 statsmodels 项目，此后该项目已发展到拥有大量活跃用户和贡献者的临界规模。Nathaniel Smith 开发了 Patsy 项目，它为 statsmodels 提供了一个公式或模型规范框架，灵感来源于 R 的公式系统。

与 scikit-learn 相比，statsmodels 包含用于经典（主要是频率学派）统计和计量经济学的算法。这包括以下子模块：

*   回归模型：线性回归、广义线性模型、稳健线性模型、线性混合效应模型等。

*   方差分析（ANOVA）

*   时间序列分析：AR、ARMA、ARIMA、VAR 及其他模型

*   非参数方法：核密度估计、核回归

*   统计模型结果的可视化

statsmodels 更侧重于统计推断，为参数提供不确定性估计和*p*值。相比之下，scikit-learn 更侧重于预测。

与 scikit-learn 一样，我将简要介绍 statsmodels 以及如何与 NumPy 和 pandas 一起使用它。

## 其他软件包

在我撰写本文的 2021 年，还有许多其他 Python 库可能在关于数据科学的书籍中被讨论。这包括一些较新的项目，如 TensorFlow 或 PyTorch，它们在机器学习或人工智能工作中变得流行。既然现在有其他更专注于这些项目的书籍，我建议使用本书来建立通用 Python 数据处理的基础。然后，你应该能很好地准备转向更高级的资源，这些资源可能假设你具备一定的专业知识水平。

# 1.4 安装与设置

由于每个人使用 Python 的应用场景不同，因此没有单一的解决方案来设置 Python 和获取必要的附加软件包。许多读者可能没有一个完整的 Python 开发环境来跟随本书学习，因此我将在这里提供在每个操作系统上进行设置的详细说明。我将使用 Miniconda，这是 conda 包管理器的最小化安装，以及[conda-forge](https://conda-forge.org/)，这是一个基于 conda 的社区维护的软件发行版。本书通篇使用 Python 3.8，但如果你在未来阅读本书，欢迎安装更新版本的 Python。本书第一版使用的是 Python 2.7，但整个 Python 2.x 系列解释器已于 2020 年达到生命周期终点。

如果由于某种原因，当你阅读本书时这些说明已经过时，你可以查看[本书的网站](https://wesmckinney.com/py4da)，我将努力使其保持最新的安装说明。

## Windows 上的 Miniconda



要在 Windows 上开始使用，请下载适用于最新 Python 版本（目前为 3.8）的 [Miniconda 安装程序](https://conda.io/)。我建议按照 conda 网站上提供的 Windows 安装说明进行操作，这些说明可能在本书出版到您阅读期间有所变化。大多数人会选择 64 位版本，但如果您的 Windows 机器无法运行，也可以安装 32 位版本。

当提示您选择仅为当前用户安装还是为系统所有用户安装时，请选择最适合您的选项。仅为当前用户安装就足以跟随本书学习。安装程序还会询问您是否要将 Miniconda 添加到系统 PATH 环境变量中。如果您选择此项（我通常会这样做），那么此 Miniconda 安装可能会覆盖您已安装的其他 Python 版本。如果您不选择此项，则需要使用安装的 Windows 开始菜单快捷方式才能使用此 Miniconda。此开始菜单项可能名为“Anaconda3 (64-bit)”。

我将假设您没有将 Miniconda 添加到系统 PATH 中。要验证配置是否正确，请在开始菜单的“Anaconda3 (64-bit)”下打开“Anaconda Prompt (Miniconda3)”条目。然后尝试通过输入 `python` 来启动 Python 解释器。您应该会看到类似这样的消息：

```
(base) C:\Users\Wes>python
Python 3.8.5 [MSC v.1916 64 bit (AMD64)] :: Anaconda, Inc. on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

要退出 Python shell，请输入命令 `exit()` 并按 Enter 键。

## macOS 上的 Miniconda

下载 macOS Miniconda 安装程序，其名称应类似于 `Miniconda3-latest-MacOSX-x86_64.pkg`。双击 `.pkg` 文件以运行安装程序。当安装程序运行时，默认情况下它会自动在您的默认 shell 环境（位于 `/Users/$USER/.bash_profile` 的 `.bash_profile` 文件）中配置 Miniconda。我建议让它这样做；如果您不想允许安装程序修改您的默认 shell 环境，则需要查阅 Miniconda 文档才能继续。

要验证一切是否正常工作，请尝试在系统 shell 中启动 Python（打开终端应用程序以获取命令提示符）：

```
$ python
Python 3.8.5 (default, Sep  4 2020, 02:22:02)
[Clang 10.0.0 ] :: Anaconda, Inc. on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

要退出 shell，请按 Ctrl-D 或输入 `exit()` 并按 Enter 键。

## GNU/Linux

Linux 的细节会因您的 Linux 发行版类型而略有不同，但这里我提供了适用于 Debian、Ubuntu、CentOS 和 Fedora 等发行版的详细信息。设置与 macOS 类似，只是 Miniconda 的安装方式不同。安装程序是一个必须在终端中执行的 shell 脚本。根据您使用的是 32 位还是 64 位系统，您将需要安装 x86（32 位）或 x86_64（64 位）安装程序。然后您将拥有一个名为类似 `Miniconda3-latest-Linux-x86_64.sh` 的文件。要安装它，请使用 bash 执行此脚本：

```
$ bash Miniconda3-latest-Linux-x86_64.sh
```

> **注意**
>
> 一些 Linux 发行版在其包管理器中包含了所有必需的 Python 包（尽管在某些情况下是过时的版本），可以使用 `apt` 等工具进行安装。这里描述的设置使用 Miniconda，因为它既易于在不同发行版之间重现，也更容易将包升级到最新版本。

您将看到一个选择，询问将 Miniconda 文件放在哪里。我建议将文件安装在主目录的默认位置；例如，`/home/$USER/miniconda`（当然是使用您的用户名）。

安装程序会询问您是否希望修改 shell 脚本以自动激活 Miniconda。我建议这样做（回答“yes”），以方便使用。

完成安装后，启动一个新的终端进程，并验证您是否正在使用新的 Miniconda 安装：

```
(base) $ which python
/home/wesm/miniconda/bin/python

(base) $ python
Python 3.8.5 (default, Sep  4 2020, 07:30:14)
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

> **注意**
>
> 在撰写本文时，基于 ARM 架构的 Linux 平台（相对于基于 x86 的平台）在桌面用户中并不普遍，但这在未来几年似乎可能会改变。如果您使用的是基于 ARM 的平台，我建议您查阅 Miniconda 网站或进行互联网搜索，以找到适用于您平台的最新安装说明。

## 安装必要的包

现在我们已经在您的系统上设置了 Miniconda，是时候安装本书中将要使用的主要包了。第一步是通过在 shell 中运行以下命令，将 `conda-forge` 配置为您的默认包通道：

```
(base) $ conda config --add channels conda-forge
(base) $ conda config --set channel_priority strict
```

现在，我们将使用 `conda create` 命令创建一个新的 conda“环境”，使用 Python 3.8：

```
 (base) $ conda create -n pydata-book python=3.8
```

在确认创建环境（输入“Y”）后，使用 `conda activate` 激活环境：

```
(base) $ conda activate pydata-book
(pydata-book) $
```

现在，我们将使用 `conda install` 安装本书中使用的基本包（及其依赖项）：

```
(pydata-book) $ conda install -y pandas jupyter matplotlib
```

我们还将使用一些其他包，但这些包可以在需要时再安装。安装包有两种方式：`conda install` 和 `pip install`。使用 Miniconda 时应始终优先使用 `conda install`，但有些包在 conda 中不可用，因此如果 `conda install $package_name` 失败，请尝试 `pip install $package_name`。

您可以使用 `conda update` 命令更新包：

```
conda update package_name
```

`pip` 也支持使用 `--upgrade` 标志进行升级：

```
pip install --upgrade package_name
```

在本书中，您将有多次机会尝试这些命令。

> **注意**
>
> 虽然您可以同时使用 conda 和 pip 来安装包，但应避免使用 pip 更新最初使用 conda 安装的包（反之亦然），因为这样做可能导致环境问题。我建议尽可能坚持使用 conda，仅在 `conda install` 无法安装包时才使用 pip。

## 集成开发环境（IDE）和文本编辑器

当被问及我的标准开发环境时，我几乎总是说“IPython 加上一个文本编辑器”。我通常编写程序，并在 IPython 或 Jupyter notebooks 中迭代测试和调试每个部分。能够交互式地处理数据并直观地验证特定的数据操作是否正确也很有用。像 pandas 和 NumPy 这样的库被设计为易于在 shell 中使用。

然而，在构建软件时，一些用户可能更喜欢使用功能更丰富的 IDE，而不是像 Emacs 或 Vim 这样开箱即提供更简约环境的编辑器。以下是一些您可以探索的 IDE：

*   PyDev（免费），一个基于 Eclipse 平台构建的 IDE

*   JetBrains 的 PyCharm（商业用户需订阅，开源开发者免费）

*   Visual Studio 的 Python 工具（适用于 Windows 用户）

*   Spyder（免费），一个目前随 Anaconda 一起分发的 IDE

*   Komodo IDE（商业软件）

由于 Python 的流行，大多数文本编辑器，如 VS Code 和 Sublime Text 2，都具有出色的 Python 支持。

## 社区和会议

除了互联网搜索之外，各种与科学和数据相关的 Python 邮件列表通常都很有帮助，并且对问题响应迅速。一些值得一看的包括：



*   `pydata`：一个用于讨论与 Python 数据分析和 pandas 相关问题的 Google Group 邮件列表。

*   `pystatsmodels`：用于讨论 statsmodels 或 pandas 相关问题。

*   `scikit-learn`（`scikit-learn@python.org`）的邮件列表，以及通常与 Python 机器学习相关的讨论。

*   `numpy-discussion`：用于讨论与 NumPy 相关的问题。

*   `scipy-user`：用于讨论一般的 SciPy 或科学 Python 问题。

我特意没有提供这些列表的 URL，以防它们发生变化。通过互联网搜索可以轻松找到它们。

每年，世界各地都会举办许多面向 Python 程序员的会议。如果您希望与其他有共同兴趣的 Python 程序员建立联系，我鼓励您在可能的情况下探索参加一次会议。许多会议为无法承担入场费或前往会议地点费用的人提供经济支持。以下是一些值得考虑的会议：

*   PyCon 和 EuroPython：分别是北美和欧洲两个主要的综合性 Python 会议。

*   SciPy 和 EuroSciPy：分别是北美和欧洲以科学计算为导向的会议。

*   PyData：一个全球性的区域性会议系列，专注于数据科学和数据分析用例。

*   国际性和区域性的 PyCon 会议（完整列表请参见[`https://pycon.org`](https://pycon.org)）。

# 1.6 本书导航

如果您以前从未使用 Python 编程，您将需要花一些时间阅读第 2 章和第 3 章，我在其中放置了关于 Python 语言特性、IPython shell 和 Jupyter notebooks 的精简教程。这些是阅读本书其余部分的先决知识。如果您已经有 Python 经验，您可以选择略读或跳过这些章节。

接下来，我将简要介绍 NumPy 的关键特性，更高级的 NumPy 用法将留待附录 A。然后，我将介绍 pandas，并将本书剩余部分用于讨论应用 pandas、NumPy 和 matplotlib（用于可视化）进行数据分析的主题。我以增量方式组织了材料，尽管章节之间偶尔会有一些轻微的交叉，有些情况下会使用尚未介绍的概念。

虽然读者可能有许多不同的最终目标，但所需的任务通常可以归为几个不同的大类：

与外部世界交互

使用多种文件格式和数据存储进行读写

准备

清理、整理、合并、规范化、重塑、切片和切块，以及转换数据以进行分析

转换

对数据集组应用数学和统计操作以派生新数据集（例如，按分组变量聚合大表）

建模和计算

将您的数据连接到统计模型、机器学习算法或其他计算工具

展示

创建交互式或静态的图形可视化或文本摘要

## 代码示例

本书中的大多数代码示例都以在 IPython shell 或 Jupyter notebooks 中执行时的输入和输出形式显示：

```
In [5]: CODE EXAMPLE
Out[5]: OUTPUT
```

当您看到这样的代码示例时，其意图是让您在编码环境中的`In`块中输入示例代码，并通过按 Enter 键（或在 Jupyter 中按 Shift-Enter）执行它。您应该看到与`Out`块中显示的输出类似的输出。

## 示例数据

每章示例的数据集托管在[一个 GitHub 仓库](https://github.com/wesm/pydata-book)中。您可以使用命令行上的 Git 版本控制系统下载此数据，也可以从网站下载仓库的 zip 文件。如果您遇到问题，请访问[我的网站](https://wesmckinney.com)获取有关获取本书材料的最新说明。

###### 注意

某些国家/地区的读者可能无法访问 GitHub；如果适用，请访问我的网站寻求帮助。

我已尽一切努力确保其中包含重现示例所需的一切，但我可能犯了一些错误或遗漏。如果是这样，请给我发送电子邮件：`book@wesmckinney.com`。报告书中错误的最佳方式是在[O'Reilly 网站的勘误页面](https://bit.ly/pyDataAnalysis_errata)上。

## 导入约定

Python 社区为常用模块采用了一些命名约定：

```
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
import statsmodels as sm
```

这意味着当您看到`np.arange`时，这是对 NumPy 中`arange`函数的引用。这样做是因为在 Python 软件开发中，从像 NumPy 这样的大型包中导入所有内容（`from numpy import *`）被认为是不良实践。

# 第 2 章 Python 语言基础、IPython 和 Jupyter Notebooks

当我在 2011 年和 2012 年撰写本书第一版时，可用于学习在 Python 中进行数据分析的资源较少。这在一定程度上是一个鸡生蛋蛋生鸡的问题；我们现在认为理所当然的许多库，如 pandas、scikit-learn 和 statsmodels，在当时还相对不成熟。现在到了 2021 年，关于数据科学、数据分析和机器学习的文献日益增多，补充了之前面向计算科学家、物理学家和其他研究领域专业人士的通用科学计算著作。还有关于学习 Python 编程语言本身和成为高效软件工程师的优秀书籍。

由于本书旨在作为在 Python 中处理数据的入门教材，我认为从数据处理的角度对 Python 内置数据结构和库的一些最重要特性进行独立概述是有价值的。因此，我将在本章和第 3 章中仅提供足够的信息，使您能够跟上本书其余部分的内容。

本书大部分内容侧重于基于表格的分析和数据准备工具，用于处理足够小以适合您个人计算机的数据集。为了使用这些工具，您有时必须进行一些整理，将杂乱的数据整理成更美观的表格（或*结构化*）形式。幸运的是，Python 是执行此操作的理想语言。您对 Python 语言及其内置数据类型的熟练程度越高，您为分析准备新数据集就越容易。

本书中的一些工具最好从 IPython 或 Jupyter 的实时会话中探索。一旦您学会了如何启动 IPython 和 Jupyter，我建议您跟随示例操作，以便您可以进行实验并尝试不同的事情。与任何基于键盘的控制台环境一样，为常用命令培养肌肉记忆也是学习曲线的一部分。

###### 注意

本章未涵盖一些 Python 入门概念，如类和面向对象编程，您可能会发现它们在您涉足 Python 数据分析时很有用。

为了加深您的 Python 语言知识，我建议您用[官方 Python 教程](http://docs.python.org)补充本章，并可能参考许多关于通用 Python 编程的优秀书籍之一。以下是一些推荐供您入门：

*   《Python Cookbook，第三版》，作者 David Beazley 和 Brian K. Jones（O'Reilly）

*   《流畅的 Python》，作者 Luciano Ramalho（O'Reilly）

*   《Effective Python》，作者 Brett Slatkin（Pearson）

# 2.1 Python 解释器

Python 是一种*解释型*语言。Python 解释器通过一次执行一条语句来运行程序。标准的交互式 Python 解释器可以在命令行上使用`python`命令调用：



```
$ python
Python 3.8.6 | packaged by conda-forge | (default, Jan 25 2021, 23:22:12)
[Clang 11.0.1 ] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> a = 5
>>> print(a)
5
```

你看到的 `>>>` 是*提示符*，你将在此输入代码表达式。要退出 Python 解释器，可以输入 `exit()` 或按 Ctrl-D。

运行 Python 程序就像调用 `python` 命令并将 *.py* 文件作为第一个参数一样简单。假设我们创建了包含以下内容的 *hello_world.py* 文件：

```
print('Hello world')
```

你可以通过执行以下命令来运行它（*hello_world.py* 文件必须位于你当前的工作终端目录中）：

```
$ python hello_world.py
Hello world
```

虽然一些 Python 程序员以这种方式执行所有 Python 代码，但从事数据分析或科学计算的人会使用 IPython（一个增强的 Python 解释器）或 Jupyter notebooks（最初在 IPython 项目中创建的基于 Web 的代码笔记本）。本章将介绍如何使用 IPython 和 Jupyter，并在附录 A 中更深入地探讨 IPython 的功能。当你使用 `%run` 命令时，IPython 会在同一进程中执行指定文件中的代码，使你能够在完成后交互式地探索结果：

```
$ ipython
Python 3.8.6 | packaged by conda-forge | (default, Jan 25 2021, 23:22:12)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.20.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: %run hello_world.py
Hello world

In [2]:
```

默认的 IPython 提示符采用带编号的 `In [2]:` 样式，与标准的 `>>>` 提示符不同。

# 2.2 IPython 基础

在本节中，我们将帮助你开始使用 IPython shell 和 Jupyter notebook，并介绍一些基本概念。

## 运行 IPython Shell

你可以在命令行上像启动常规 Python 解释器一样启动 IPython shell，只是使用 `ipython` 命令：

```
$ ipython
Python 3.8.6 | packaged by conda-forge | (default, Jan 25 2021, 23:22:12)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.20.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: a = 5

In [2]: a
Out[2]: 5
```

你可以通过输入任意 Python 语句并按 Return（或 Enter）键来执行它们。当你在 IPython 中只输入一个变量时，它会渲染该对象的字符串表示形式：

```
In [5]: import numpy as np

In [6]: data = {i : np.random.randn() for i in range(7)}

In [7]: data
Out[7]: 
{0: -0.20470765948471295,
 1: 0.47894333805754824,
 2: -0.5194387150567381,
 3: -0.55573030434749,
 4: 1.9657805725027142,
 5: 1.3934058329729904,
 6: 0.09290787674371767}
```

前两行是 Python 代码语句；第二条语句创建了一个名为 `data` 的变量，它引用一个新创建的 Python 字典。最后一行在控制台中打印 `data` 的值。

许多类型的 Python 对象会被格式化得更易读，即*美化打印*，这与使用 `print` 的普通打印不同。如果你在标准 Python 解释器中打印上面的 `data` 变量，它的可读性会差很多：

```
>>> from numpy.random import randn
>>> data = {i : randn() for i in range(7)}
>>> print(data)
{0: -1.5948255432744511, 1: 0.10569006472787983, 2: 1.972367135977295,
3: 0.15455217573074576, 4: -0.24058577449429575, 5: -1.2904897053651216,
6: 0.3308507317325902}
```

IPython 还提供了执行任意代码块（通过一种略显高级的复制粘贴方式）和整个 Python 脚本的功能。你也可以使用 Jupyter notebook 来处理更大的代码块，我们很快就会看到。

## 运行 Jupyter Notebook

Jupyter 项目的主要组件之一是 *notebook*，这是一种用于代码、文本（包括 Markdown）、数据可视化和其他输出的交互式文档。Jupyter notebook 与 *kernels*（内核）交互，这些内核是针对不同编程语言的 Jupyter 交互式计算协议的实现。Python 的 Jupyter 内核使用 IPython 系统作为其底层行为。

要启动 Jupyter，请在终端中运行命令 `jupyter notebook`：

```
$ jupyter notebook
[I 15:20:52.739 NotebookApp] Serving notebooks from local directory:
/home/wesm/code/pydata-book
[I 15:20:52.739 NotebookApp] 0 active kernels
[I 15:20:52.739 NotebookApp] The Jupyter Notebook is running at:
http://localhost:8888/
[I 15:20:52.740 NotebookApp] Use Control-C to stop this server and shut down
all kernels (twice to skip confirmation).
Created new window in existing browser session.
```

在许多平台上，Jupyter 会自动在你的默认 Web 浏览器中打开（除非你使用 `--no-browser` 启动它）。否则，你可以导航到启动 notebook 时打印的 HTTP 地址，这里是 `http://localhost:8888/`。参见图 2-1 了解其在 Google Chrome 中的样子。

> **注意**
>
> 许多人将 Jupyter 用作本地计算环境，但它也可以部署在服务器上并远程访问。我不会在此处介绍这些细节，但如果这与你的需求相关，鼓励你在网上探索这个主题。

![Jupyter notebook 着陆页](img/jupyter_landing_page.png)

*图 2-1. Jupyter notebook 着陆页*

要创建新的 notebook，请单击 New 按钮并选择“Python 3”选项。你应该会看到类似图 2-2 的内容。如果这是你第一次使用，尝试单击空的代码“单元格”并输入一行 Python 代码。然后按 Shift-Enter 执行它。

![Jupyter 新 notebook 视图](img/jupyter_new_notebook.png)

*图 2-2. Jupyter 新 notebook 视图*

当你保存 notebook（参见 notebook File 菜单下的“Save and Checkpoint”）时，它会创建一个扩展名为 *.ipynb* 的文件。这是一种自包含的文件格式，包含 notebook 中当前的所有内容（包括任何已评估的代码输出）。其他 Jupyter 用户可以加载和编辑这些文件。要加载现有的 notebook，请将文件放在你启动 notebook 进程的同一目录中（或其子文件夹中），然后从着陆页双击其名称。你可以尝试使用我 GitHub 上 *wesm/pydata-book* 仓库中的 notebook。参见图 2-3。

虽然 Jupyter notebook 可能感觉与 IPython shell 是不同的体验，但本章中几乎所有的命令和工具都可以在任一环境中使用。

![Jupyter 现有 notebook 示例视图](img/jupyter_notebook_example.png)

*图 2-3. Jupyter 现有 notebook 示例视图*

## Tab 补全

表面上看，IPython shell 像是标准终端 Python 解释器（通过 `python` 调用）的一个外观不同的版本。与标准 Python shell 相比，主要改进之一是 *tab 补全*，这在许多 IDE 或其他交互式计算分析环境中都能找到。在 shell 中输入表达式时，按 Tab 键会搜索命名空间中与你已输入字符匹配的任何变量（对象、函数等），并在方便的下拉菜单中显示结果：

```
In [1]: an_apple = 27

In [2]: an_example = 42

In [3]: an<Tab>
an_apple    and         an_example  any
```

在此示例中，请注意 IPython 显示了我定义的两个变量以及 Python 关键字 `and` 和内置函数 `any`。此外，你也可以在输入句点后补全任何对象的方法和属性：

```
In [3]: b = [1, 2, 3]

In [4]: b.<Tab>
b.append  b.count   b.insert  b.reverse
b.clear   b.extend  b.pop     b.sort
b.copy    b.index   b.remove
```

对于模块也是如此：



```
In [1]: import datetime

In [2]: datetime.<Tab>
datetime.date          datetime.MAXYEAR       datetime.timedelta
datetime.datetime      datetime.MINYEAR       datetime.timezone
datetime.datetime_CAPI datetime.time          datetime.tzinfo
```

###### 注意

请注意，IPython 默认会隐藏以下划线开头的方法和属性，例如魔术方法和内部的“私有”方法与属性，以避免显示混乱（并让新手用户感到困惑！）。这些也可以通过 Tab 键补全，但你必须先输入一个下划线才能看到它们。如果你希望在 Tab 补全时始终看到这些方法，可以在 IPython 配置中更改此设置。请参阅 IPython 文档以了解如何操作。

Tab 补全功能在许多场景下都适用，不仅限于搜索交互式命名空间和补全对象或模块属性。当输入任何看起来像文件路径的内容时（即使是在 Python 字符串中），按下 Tab 键将补全你计算机文件系统中与你输入内容匹配的任何内容：

```
In [7]: datasets/movielens/<Tab>
datasets/movielens/movies.dat    datasets/movielens/README
datasets/movielens/ratings.dat   datasets/movielens/users.dat

In [7]: path = 'datasets/movielens/<Tab>
datasets/movielens/movies.dat    datasets/movielens/README
datasets/movielens/ratings.dat   datasets/movielens/users.dat
```

结合 `%run` 命令（参见 "%run 命令"），此功能可以为你节省大量击键操作。

Tab 补全节省时间的另一个领域是补全函数的关键字参数（并包括 `=` 号！）。参见 图 2-4。

![](img/jupyter_autocomplete_keywords.png)

###### 图 2-4\. Jupyter notebook 中的函数关键字自动补全

我们稍后会更详细地讨论函数。

## 内省

在变量前或后使用问号（`?`）将显示有关该对象的一些通用信息：

```
In [1]: b = [1, 2, 3]

In [2]: b?
Type:        list
String form: [1, 2, 3]
Length:      3
Docstring:
Built-in mutable sequence.

If no argument is given, the constructor creates a new empty list.
The argument must be an iterable if specified.

In [3]: print?
Docstring:
print(value, ..., sep=' ', end='\n', file=sys.stdout, flush=False)

Prints the values to a stream, or to sys.stdout by default.
Optional keyword arguments:
file:  a file-like object (stream); defaults to the current sys.stdout.
sep:   string inserted between values, default a space.
end:   string appended after the last value, default a newline.
flush: whether to forcibly flush the stream.
Type:      builtin_function_or_method
```

这被称为 *对象内省*。如果对象是函数或实例方法，并且定义了文档字符串，那么它也会被显示。假设我们编写了以下函数（你可以在 IPython 或 Jupyter 中重现）：

```
def add_numbers(a, b):
    """
    Add two numbers together

    Returns
    -------
    the_sum : type of arguments
    """
    return a + b
```

然后使用 `?` 会向我们显示文档字符串：

```
In [6]: add_numbers?
Signature: add_numbers(a, b)
Docstring:
Add two numbers together
Returns
-------
the_sum : type of arguments
File:      <ipython-input-9-6a548a216e27>
Type:      function
```

使用 `??` 如果可能的话还会显示函数的源代码：

```
In [7]: add_numbers??
Signature: add_numbers(a, b)
Source:
def add_numbers(a, b):
    """
    Add two numbers together

    Returns
    -------
    the_sum : type of arguments
    """
    return a + b
File:      <ipython-input-9-6a548a216e27>
Type:      function
```

`?` 还有最后一种用法，即以类似于标准 Unix 或 Windows 命令行的方式搜索 IPython 命名空间。将一些字符与通配符（`*`）组合将显示所有匹配通配符表达式的名称。例如，我们可以获取顶级 NumPy 命名空间中所有包含 `load` 的函数列表：

```
In [10]: np.*load*?
np.__loader__
np.load
np.loads
np.loadtxt
```

## %run 命令

你可以使用 `%run` 命令在 IPython 会话的环境中将任何文件作为 Python 程序运行。假设你有一个存储在 *ipython_script_test.py* 中的简单脚本：

```
def f(x, y, z):
    return (x + y) / z

a = 5
b = 6
c = 7.5

result = f(a, b, c)
```

你可以通过将文件名传递给 `%run` 来执行它：

```
In [14]: %run ipython_script_test.py
```

该脚本在一个 *空命名空间* 中运行（没有导入或定义其他变量），因此其行为应与在命令行上使用 `python script.py` 运行程序相同。文件中定义的所有变量（导入、函数和全局变量）（直到引发异常，如果有的话）随后都可在 IPython shell 中访问：

```
In [15]: c
Out [15]: 7.5

In [16]: result
Out[16]: 1.4666666666666666
```

如果 Python 脚本期望命令行参数（在 `sys.argv` 中找到），这些参数可以在文件路径之后传递，就像在命令行上运行一样。

###### 注意

如果你想让脚本访问已在交互式 IPython 命名空间中定义的变量，请使用 `%run -i` 而不是普通的 `%run`。

在 Jupyter notebook 中，你也可以使用相关的 `%load` 魔术函数，它将脚本导入到代码单元格中：

```
>>> %load ipython_script_test.py

    def f(x, y, z):
        return (x + y) / z

    a = 5
    b = 6
    c = 7.5

    result = f(a, b, c)
```

### 中断运行中的代码

在任何代码运行时按下 Ctrl-C，无论是通过 `%run` 运行的脚本还是长时间运行的命令，都会引发 `KeyboardInterrupt`。这将导致几乎所有 Python 程序立即停止，除非在某些特殊情况下。

###### 警告

当一段 Python 代码调用了某些编译的扩展模块时，按下 Ctrl-C 并不总是会导致程序执行立即停止。在这种情况下，你必须等待控制权返回给 Python 解释器，或者在更糟糕的情况下，在操作系统中强制终止 Python 进程（例如在 Windows 上使用任务管理器或在 Linux 上使用 `kill` 命令）。

## 从剪贴板执行代码

如果你使用的是 Jupyter notebook，你可以将代码复制并粘贴到任何代码单元格中并执行它。也可以在 IPython shell 中从剪贴板运行代码。假设你在其他应用程序中有以下代码：

```
x = 5
y = 7
if x > 5:
    x += 1

    y = 8
```

最万无一失的方法是使用 `%paste` 和 `%cpaste` 魔术函数。`%paste` 获取剪贴板中的任何文本，并将其作为单个块在 shell 中执行：

```
In [17]: %paste
x = 5
y = 7
if x > 5:
    x += 1

    y = 8
## -- End pasted text --
```

`%cpaste` 类似，不同之处在于它为你提供了一个特殊的提示符来粘贴代码：

```
In [18]: %cpaste
Pasting code; enter '--' alone on the line to stop or use Ctrl-D.
:x = 5
:y = 7
:if x > 5:
:    x += 1
:
:    y = 8
:--
```

使用 `%cpaste` 块，你可以自由地粘贴任意多的代码，然后再执行它。你可能决定使用 `%cpaste` 以便在执行之前查看粘贴的代码。如果你不小心粘贴了错误的代码，可以通过按 Ctrl-C 退出 `%cpaste` 提示符。

## 终端键盘快捷键

IPython 有许多用于导航提示符（这对于 Emacs 文本编辑器或 Unix bash shell 的用户来说很熟悉）和与 shell 命令历史记录交互的键盘快捷键。表 2-1 总结了一些最常用的快捷键。有关其中一些快捷键的说明，例如光标移动，请参见 图 2-5。

![](img/pyda_0301.png)

###### 图 2-5\. IPython shell 中一些键盘快捷键的说明

表 2-1\. 标准 IPython 键盘快捷键



| 键盘快捷键 | 描述 |
| --- | --- |
| `Ctrl-P` 或 `上箭头` | 在命令历史记录中向后搜索以当前输入文本开头的命令 |
| `Ctrl-N` 或 `下箭头` | 在命令历史记录中向前搜索以当前输入文本开头的命令 |
| `Ctrl-R` | Readline 风格的反向历史记录搜索（部分匹配） |
| `Ctrl-Shift-V` | 从剪贴板粘贴文本 |
| `Ctrl-C` | 中断当前正在执行的代码 |
| `Ctrl-A` | 将光标移动到行首 |
| `Ctrl-E` | 将光标移动到行尾 |
| `Ctrl-K` | 删除从光标到行尾的文本 |
| `Ctrl-U` | 丢弃当前行上的所有文本 |
| `Ctrl-F` | 将光标向前移动一个字符 |
| `Ctrl-B` | 将光标向后移动一个字符 |
| `Ctrl-L` | 清屏 |

请注意，Jupyter notebook 有一套基本独立的键盘快捷键用于导航和编辑。由于这些快捷键的演变速度比 IPython 的更快，我鼓励你探索 Jupyter notebook 菜单中的集成帮助系统。

## 关于魔法命令

IPython 的特殊命令（这些命令并非内置于 Python 本身）被称为“魔法”命令。它们旨在简化常见任务，并使你能够轻松控制 IPython 系统的行为。任何以百分号 `%` 为前缀的命令都是魔法命令。例如，你可以使用 `%timeit` 魔法函数（稍后将更详细地讨论）来检查任何 Python 语句（例如矩阵乘法）的执行时间：

```
In [20]: a = np.random.randn(100, 100)

In [20]: %timeit np.dot(a, a)
92.5 µs ± 3.43 µs per loop (mean ± std. dev. of 7 runs, 10000 loops each)
```

魔法命令可以被视为在 IPython 系统内运行的命令行程序。其中许多命令都有额外的“命令行”选项，正如你可能预期的那样，所有这些选项都可以使用 `?` 来查看：

```
In [21]: %debug?
Docstring:
::

  %debug [--breakpoint FILE:LINE] [statement [statement ...]]

Activate the interactive debugger.

This magic command support two ways of activating debugger.
One is to activate debugger before executing code.  This way, you
can set a break point, to step through the code from the point.
You can use this mode by giving statements to execute and optionally
a breakpoint.

The other one is to activate debugger in post-mortem mode.  You can
activate this mode simply running %debug without any argument.
If an exception has just occurred, this lets you inspect its stack
frames interactively.  Note that this will always work only on the last
traceback that occurred, so you must call this quickly after an
exception that you wish to inspect has fired, because if another one
occurs, it clobbers the previous one.

If you want IPython to automatically do this on every exception, see
the %pdb magic for more details.

.. versionchanged:: 7.3
    When running code, user variables are no longer expanded,
    the magic line is always left unmodified.

positional arguments:
  statement             Code to run in debugger. You can omit this in cell magic mode.

optional arguments:
  --breakpoint <FILE:LINE>, -b <FILE:LINE>
                        Set break point at LINE in FILE.
```

默认情况下，只要没有定义与相关魔法函数同名的变量，就可以在不使用百分号的情况下使用魔法函数。此功能称为 *automagic*，可以通过 `%automagic` 启用或禁用。

一些魔法函数的行为类似于 Python 函数，其输出可以赋值给一个变量：

```
In [22]: %pwd
Out[22]: '/home/wesm/code/pydata-book'

In [23]: foo = %pwd

In [24]: foo
Out[24]: '/home/wesm/code/pydata-book'
```

由于 IPython 的文档可以从系统内部访问，我鼓励你通过输入 `%quickref` 或 `%magic` 来探索所有可用的特殊命令。表 2-2 突出显示了在 IPython 中进行交互式计算和 Python 开发时，对提高效率最为关键的一些命令。

表 2-2. 一些常用的 IPython 魔法命令

| 命令 | 描述 |
| --- | --- |
| `%quickref` | 显示 IPython 快速参考卡 |
| `%magic` | 显示所有可用魔法命令的详细文档 |
| `%debug` | 在最后一个异常回溯的底部进入交互式调试器 |
| `%hist` | 打印命令输入（以及可选的输出）历史记录 |
| `%pdb` | 在任何异常后自动进入调试器 |
| `%paste` | 执行剪贴板中预格式化的 Python 代码 |
| `%cpaste` | 打开一个特殊提示符，用于手动粘贴要执行的 Python 代码 |
| `%reset` | 删除交互式命名空间中定义的所有变量/名称 |
| `%page` `OBJECT` | 美化打印对象并通过分页器显示它 |
| `%run` `script.py` | 在 IPython 内部运行 Python 脚本 |
| `%prun` `statement` | 使用 `cProfile` 执行 `statement` 并报告分析器输出 |
| `%time` `statement` | 报告单个语句的执行时间 |
| `%timeit` `statement` | 多次运行一个语句以计算平均执行时间；对于计时执行时间非常短的代码很有用 |
| `%who, %who_ls, %whos` | 显示交互式命名空间中定义的变量，提供不同级别的信息/详细程度 |
| `%xdel` `variable` | 删除一个变量并尝试清除 IPython 内部对该对象的所有引用 |

## Matplotlib 集成

IPython 在分析计算领域受欢迎的原因之一是它与数据可视化和其他用户界面库（如 matplotlib）集成良好。如果你以前从未使用过 matplotlib，请不要担心；本书稍后将更详细地讨论它。`%matplotlib` 魔法函数配置了它与 IPython shell 或 Jupyter notebook 的集成。这一点很重要，因为否则你创建的绘图要么不会出现（notebook），要么会控制会话直到关闭（shell）。

在 IPython shell 中，运行 `%matplotlib` 会设置集成，这样你就可以创建多个绘图窗口而不会干扰控制台会话：

```
In [26]: %matplotlib
Using matplotlib backend: Qt5Agg
```

在 Jupyter 中，命令略有不同（图 2-6）：

```
In [26]: %matplotlib inline
```

![](img/jupyter_matplotlib_inline.png)

图 2-6. Jupyter 内联 matplotlib 绘图

# 2.3 Python 语言基础

在本节中，我将概述 Python 编程的基本概念和语言机制。在下一章中，我将更详细地介绍 Python 的数据结构、函数和其他内置工具。

## 语言语义

Python 语言设计的特点在于其强调可读性、简洁性和明确性。有些人甚至将其比作“可执行的伪代码”。

### 缩进，而非花括号

Python 使用空白字符（制表符或空格）来构建代码，而不是像许多其他语言（如 R、C++、Java 和 Perl）那样使用花括号。考虑一个排序算法中的 `for` 循环：

```
for x in array:
    if x < pivot:
        less.append(x)
    else:
        greater.append(x)
```

冒号表示缩进代码块的开始，之后所有代码必须缩进相同的量，直到代码块结束。

无论你喜欢与否，显著的空白字符对 Python 程序员来说都是一个事实。虽然一开始可能看起来很陌生，但希望你能逐渐习惯。

> **注意**



我强烈建议使用*四个空格*作为默认缩进，并用四个空格替换制表符。许多文本编辑器都有自动将制表符替换为空格的设置（请务必启用！）。有些人使用制表符或不同数量的空格，两个空格的缩进也并不少见。总的来说，四个空格是绝大多数 Python 程序员采用的标准（特别是，这是官方 Python 风格指南 PEP 8 所推荐的），因此我建议在没有充分理由的情况下采用这一标准。

正如你现在所看到的，Python 语句也不需要用分号结尾。然而，分号可以用来分隔单行上的多个语句：

```
a = 5; b = 6; c = 7
```

在 Python 中，将多个语句放在一行通常是不鼓励的，因为这会降低代码的可读性。

### 一切都是对象

Python 语言的一个重要特点是其*对象模型*的一致性。每个数字、字符串、数据结构、函数、类、模块等等，在 Python 解释器中都存在于自己的“盒子”中，这被称为一个*Python 对象*。每个对象都有一个关联的*类型*（例如，*整数*、*字符串*或*函数*）和内部数据。在实践中，这使得语言非常灵活，因为即使是函数也可以像任何其他对象一样被对待。

### 注释

任何以井号（#号）`#`开头的文本都会被 Python 解释器忽略。这通常用于向代码添加注释。有时你可能也想排除某些代码块而不删除它们。一个简单的解决方案是*注释掉*代码：

```
results = []
for line in file_handle:
    # keep the empty lines for now
    # if len(line) == 0:
    #   continue
    results.append(line.replace('foo', 'bar'))
```

注释也可以出现在一行可执行代码之后。虽然一些程序员更喜欢将注释放在特定代码行的前面，但有时这样做也很有用：

```
print("Reached this line")  # Simple status report
```

### 函数和对象方法调用

你使用圆括号调用函数，并传递零个或多个参数，可以选择将返回值赋给一个变量：

```
result = f(x, y, z)
g()
```

Python 中几乎每个对象都有附加的函数，称为*方法*，这些方法可以访问对象的内部内容。你可以使用以下语法调用它们：

```
obj.some_method(x, y, z)
```

函数可以接受*位置*参数和*关键字*参数：

```
result = f(a, b, c, d=5, e='foo')
```

稍后会详细介绍。

### 变量和参数传递

在 Python 中给变量（或*名称*）赋值时，你是在创建一个对等号右侧对象的*引用*。实际上，考虑一个整数列表：

```
In [8]: a = [1, 2, 3]
```

假设我们将`a`赋给一个新变量`b`：

```
In [9]: b = a

In [10]: b
Out[10]: [1, 2, 3]
```

在某些语言中，`b`的赋值会导致数据`[1, 2, 3]`被复制。在 Python 中，`a`和`b`实际上现在指向同一个对象，即原始列表`[1, 2, 3]`（示意图见图 2-7）。你可以通过向`a`追加一个元素然后检查`b`来证明这一点：

```
In [11]: a.append(4)

In [12]: b
Out[12]: [1, 2, 3, 4]
```

![](img/pyda_1301.png)

###### 图 2-7. 同一对象的两个引用

理解 Python 中引用的语义以及数据何时、如何以及为何被复制，在处理 Python 中的大型数据集时尤为重要。

###### 注意

赋值也被称为*绑定*，因为我们将一个名称绑定到一个对象。已被赋值的变量名有时也被称为绑定变量。

当你将对象作为参数传递给函数时，会创建新的局部变量来引用原始对象，而不会进行任何复制。如果你在函数内部将一个新对象绑定到一个变量，这不会覆盖函数“作用域”（“父作用域”）之外的同名变量。因此，可以修改可变参数的内部内容。假设我们有以下函数：

```
def append_element(some_list, element):
    some_list.append(element)
```

那么我们有：

```
In [27]: data = [1, 2, 3]

In [28]: append_element(data, 4)

In [29]: data
Out[29]: [1, 2, 3, 4]
```

### 动态引用，强类型

与许多编译语言（如 Java 和 C++）相比，Python 中的对象*引用*没有固有的类型与之关联。以下代码没有问题：

```
In [13]: a = 5

In [14]: type(a)
Out[14]: int

In [15]: a = 'foo'

In [16]: type(a)
Out[16]: str
```

变量是特定命名空间中对象的名称；类型信息存储在对象本身中。一些观察者可能会草率地得出结论，认为 Python 不是一种“类型语言”。这是不正确的；考虑这个例子：

```
In [17]: '5' + 5
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-17-4dd8efb5fac1> in <module>
----> 1 '5' + 5
TypeError: can only concatenate str (not "int") to str
```

在某些语言中，如 Visual Basic，字符串`'5'`可能会被隐式转换（或*强制转换*）为整数，从而得到 10。然而在其他语言中，如 JavaScript，整数`5`可能会被强制转换为字符串，得到连接后的字符串`'55'`。在这方面，Python 被认为是一种*强类型*语言，这意味着每个对象都有一个特定的类型（或*类*），隐式转换只会在某些明显的情况下发生，例如以下情况：

```
In [18]: a = 4.5

In [19]: b = 2

# String formatting, to be visited later
In [20]: print('a is {0}, b is {1}'.format(type(a), type(b)))
a is <class 'float'>, b is <class 'int'>

In [21]: a / b
Out[21]: 2.25
```

了解对象的类型很重要，并且能够编写处理多种不同输入的函数也很有用。你可以使用`isinstance`函数检查一个对象是否是特定类型的实例：

```
In [22]: a = 5

In [23]: isinstance(a, int)
Out[23]: True
```

如果你想检查对象的类型是否是元组中存在的类型之一，`isinstance`可以接受一个类型元组：

```
In [24]: a = 5; b = 4.5

In [25]: isinstance(a, (int, float))
Out[25]: True

In [26]: isinstance(b, (int, float))
Out[26]: True
```

### 属性和方法

Python 中的对象通常既有属性（存储在对象“内部”的其他 Python 对象）也有方法（与对象关联的函数，可以访问对象的内部数据）。两者都通过语法`obj.attribute_name`访问：

```
In [1]: a = 'foo'

In [2]: a.<Press Tab>
a.capitalize  a.format      a.isupper     a.rindex      a.strip
a.center      a.index       a.join        a.rjust       a.swapcase
a.count       a.isalnum     a.ljust       a.rpartition  a.title
a.decode      a.isalpha     a.lower       a.rsplit      a.translate
a.encode      a.isdigit     a.lstrip      a.rstrip      a.upper
a.endswith    a.islower     a.partition   a.split       a.zfill
a.expandtabs  a.isspace     a.replace     a.splitlines
a.find        a.istitle     a.rfind       a.startswith
```

属性和方法也可以通过`getattr`函数按名称访问：

```
In [28]: getattr(a, 'split')
Out[28]: <function str.split(sep=None, maxsplit=-1)>
```

在其他语言中，按名称访问对象通常被称为“反射”。虽然我们不会在本书中广泛使用`getattr`及相关函数`hasattr`和`setattr`，但它们可以非常有效地用于编写通用、可重用的代码。

### 鸭子类型



通常你可能并不关心对象的类型，而只关心它是否具有某些方法或行为。这有时被称为“鸭子类型”，源于“如果它走起来像鸭子，叫起来也像鸭子，那它就是鸭子”的说法。例如，你可以通过检查对象是否实现了*迭代器协议*来验证它是否可迭代。对于许多对象来说，这意味着它有一个名为`__iter__`的“魔法方法”，不过一种替代且更好的检查方式是尝试使用`iter`函数：

```python
def isiterable(obj):
    try:
        iter(obj)
        return True
    except TypeError: # not iterable
        return False
```

这个函数对于字符串以及大多数 Python 集合类型都会返回`True`：

```
In [30]: isiterable('a string')
Out[30]: True

In [31]: isiterable([1, 2, 3])
Out[31]: True

In [32]: isiterable(5)
Out[32]: False
```

我经常使用这个功能的地方是编写可以接受多种输入的函数。一个常见的例子是编写一个可以接受任何类型序列（列表、元组、ndarray）甚至迭代器的函数。你可以先检查对象是否是列表（或 NumPy 数组），如果不是，就将其转换为列表：

```python
if not isinstance(x, list) and isiterable(x):
    x = list(x)
```

### 导入

在 Python 中，*模块*就是一个包含 Python 代码的*.py*文件。假设我们有以下模块：

```python
# some_module.py
PI = 3.14159

def f(x):
    return x + 2

def g(a, b):
    return a + b
```

如果我们想从同一目录下的另一个文件访问`some_module.py`中定义的变量和函数，可以这样做：

```python
import some_module
result = some_module.f(5)
pi = some_module.PI
```

或者等价地：

```python
from some_module import f, g, PI
result = g(5, PI)
```

通过使用`as`关键字，你可以为导入的模块或函数指定不同的变量名：

```python
import some_module as sm
from some_module import PI as pi, g as gf

r1 = sm.f(pi)
r2 = gf(6, pi)
```

### 二元运算符和比较

大多数二元数学运算和比较使用其他编程语言中常见的数学语法：

```
In [33]: 5 - 7
Out[33]: -2

In [34]: 12 + 21.5
Out[34]: 33.5

In [35]: 5 <= 2
Out[35]: False
```

所有可用的二元运算符请参见表 2-3。

要检查两个变量是否引用同一个对象，请使用`is`关键字。类似地，可以使用`is not`来检查两个对象是否不同：

```
In [36]: a = [1, 2, 3]

In [37]: b = a

In [38]: c = list(a)

In [39]: a is b
Out[39]: True

In [40]: a is not c
Out[40]: True
```

由于`list`函数总是创建一个新的 Python 列表（即一个副本），我们可以确定`c`与`a`是不同的。使用`is`进行比较与`==`运算符不同，因为在这种情况下我们有：

```
In [41]: a == c
Out[41]: True
```

`is`和`is not`的一个常见用途是检查变量是否为`None`，因为`None`只有一个实例：

```
In [42]: a = None

In [43]: a is None
Out[43]: True
```

表 2-3. 二元运算符

| 操作 | 描述 |
| --- | --- |
| `a + b` | 将`a`和`b`相加 |
| `a - b` | 从`a`中减去`b` |
| `a * b` | 将`a`乘以`b` |
| `a / b` | 将`a`除以`b` |
| `a // b` | 将`a`除以`b`并向下取整，丢弃任何小数余数 |
| `a ** b` | 将`a`的`b`次幂 |
| `a & b` | 如果`a`和`b`都为`True`，则结果为`True`；对于整数，执行按位`与`运算 |
| `a &#124; b` | 如果`a`或`b`为`True`，则结果为`True`；对于整数，执行按位`或`运算 |
| `a ^ b` | 对于布尔值，如果`a`或`b`为`True`但不同时为`True`，则结果为`True`；对于整数，执行按位`异或`运算 |
| `a == b` | 如果`a`等于`b`，则结果为`True` |
| `a != b` | 如果`a`不等于`b`，则结果为`True` |
| `a <= b, a < b` | 如果`a`小于（小于或等于）`b`，则结果为`True` |
| `a > b, a >= b` | 如果`a`大于（大于或等于）`b`，则结果为`True` |
| `a is b` | 如果`a`和`b`引用同一个 Python 对象，则结果为`True` |
| `a is not b` | 如果`a`和`b`引用不同的 Python 对象，则结果为`True` |

### 可变对象和不可变对象

Python 中的大多数对象，如列表、字典、NumPy 数组以及大多数用户定义的类型（类），都是*可变的*。这意味着对象或其包含的值可以被修改：

```
In [44]: a_list = ['foo', 2, [4, 5]]

In [45]: a_list[2] = (3, 4)

In [46]: a_list
Out[46]: ['foo', 2, (3, 4)]
```

其他对象，如字符串和元组，则是不可变的，这意味着它们的内部数据无法更改：

```
In [47]: a_tuple = (3, 5, (4, 5))

In [48]: a_tuple[1] = 'four'
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-48-23fe12da1ba6> in <module>
----> 1 a_tuple[1] = 'four'
TypeError: 'tuple' object does not support item assignment
```

请记住，仅仅因为你*可以*修改一个对象，并不意味着你总是*应该*这样做。此类操作被称为*副作用*。例如，在编写函数时，任何副作用都应在函数的文档或注释中明确告知用户。如果可能，我建议尽量避免副作用并*倾向于使用不可变对象*，即使涉及可变对象。

## 标量类型

Python 及其标准库提供了一小组内置类型，用于处理数值数据、字符串、布尔值（`True`或`False`）以及日期和时间。这些“单值”类型有时被称为*标量类型*，我们在本书中将其称为标量。主要标量类型的列表请参见表 2-4。日期和时间的处理将单独讨论，因为它们由标准库中的`datetime`模块提供。

表 2-4. 标准 Python 标量类型

| 类型 | 描述 |
| --- | --- |
| `None` | Python 的“空”值（`None`对象只有一个实例） |
| `str` | 字符串类型；使用 UTF-8 编码存储 Unicode 字符串 |
| `bytes` | 原始二进制数据 |
| `float` | 双精度（64 位）浮点数（注意没有单独的`double`类型） |
| `bool` | `True`或`False`值 |
| `int` | 任意精度的有符号整数 |

### 数值类型

Python 的主要数值类型是`int`和`float`。`int`可以存储任意大的数字：

```
In [49]: ival = 17239871

In [50]: ival ** 6
Out[50]: 26254519291092456596965462913230729701102721
```

浮点数用 Python 的`float`类型表示。每个浮点数在底层都是一个双精度（64 位）值。它们也可以用科学计数法表示：

```
In [51]: fval = 7.243

In [52]: fval2 = 6.78e-5
```

不产生整数的整数除法总是会得到一个浮点数：

```
In [53]: 3 / 2
Out[53]: 1.5
```

要获得 C 风格的整数除法（如果结果不是整数，则丢弃小数部分），请使用地板除法运算符`//`：

```
In [54]: 3 // 2
Out[54]: 1
```

### 字符串

许多人使用 Python 是因为其内置的字符串处理功能。你可以使用单引号`'`或双引号`"`来编写*字符串字面量*：

```python
a = 'one way of writing a string'
b = "another way"
```

对于包含换行符的多行字符串，你可以使用三引号，即`'''`或`"""`：

```python
c = """
This is a longer string that
spans multiple lines
"""
```

你可能会惊讶地发现，这个字符串`c`实际上包含四行文本；`"""`之后和`lines`之后的换行符都包含在字符串中。我们可以使用`c`的`count`方法来计算换行符的数量：

```
In [56]: c.count('\n')
Out[56]: 3
```

Python 字符串是不可变的；你不能修改字符串：



# Python 字符串与数据类型

## 字符串基础

字符串是不可变的序列。尝试修改字符串中的字符会引发 `TypeError`：

```
In [57]: a = 'this is a string'

In [58]: a[10] = 'f'
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-58-2151a30ed055> in <module>
----> 1 a[10] = 'f'
TypeError: 'str' object does not support item assignment
```

可以使用 `replace()` 方法创建新字符串：

```
In [59]: b = a.replace('string', 'longer string')

In [60]: b
Out[60]: 'this is a longer string'
```

操作后，变量 `a` 保持不变：

```
In [61]: a
Out[61]: 'this is a string'
```

许多 Python 对象可以使用 `str()` 函数转换为字符串：

```
In [62]: a = 5.6

In [63]: s = str(a)

In [64]: print(s)
5.6
```

## 字符串序列操作

字符串是 Unicode 字符序列，因此可以像其他序列（如列表和元组）一样处理：

```
In [65]: s = 'python'

In [66]: list(s)
Out[66]: ['p', 'y', 't', 'h', 'o', 'n']

In [67]: s[:3]
Out[67]: 'pyt'
```

语法 `s[:3]` 称为切片，适用于多种 Python 序列。本书后续将详细解释。

## 转义字符与原始字符串

反斜杠 `\` 是转义字符，用于指定特殊字符（如换行符 `\n`）。要编写包含反斜杠的字符串字面量，需要转义它们：

```
In [68]: s = '12\\34'

In [69]: print(s)
12\34
```

如果字符串包含大量反斜杠且无特殊字符，可以在字符串前加 `r` 前缀，表示字符应按原样解释：

```
In [70]: s = r'this\has\no\special\characters'

In [71]: s
Out[71]: 'this\\has\\no\\special\\characters'
```

`r` 代表原始字符串。

## 字符串连接

将两个字符串相加会连接它们并产生新字符串：

```
In [72]: a = 'this is the first half '

In [73]: b = 'and this is the second half'

In [74]: a + b
Out[74]: 'this is the first half and this is the second half'
```

## 字符串格式化

字符串对象有 `format()` 方法，可用于将格式化参数替换到字符串中：

```
In [75]: template = '{0:.2f} {1:s} are worth US${2:d}'
```

在此字符串中：
- `{0:.2f}` 表示将第一个参数格式化为带两位小数的浮点数。
- `{1:s}` 表示将第二个参数格式化为字符串。
- `{2:d}` 表示将第三个参数格式化为精确整数。

要替换这些格式参数，我们向 `format()` 方法传递参数序列：

```
In [76]: template.format(88.46, 'Argentine Pesos', 1)
Out[76]: '88.46 Argentine Pesos are worth US$1'
```

Python 3.6 引入了 f-string（格式化字符串字面量），使创建格式化字符串更便捷。在字符串字面量前加 `f` 字符，并在字符串内用花括号括起 Python 表达式：

```
In [77]: amount = 10

In [78]: rate = 88.46

In [79]: currency = 'Pesos'

In [80]: result = f'{amount} {currency} is worth US${amount / rate}'
```

格式说明符可使用与字符串模板相同的语法添加到每个表达式后：

```
In [81]: f'{amount} {currency} is worth US${amount / rate:.2f}'
Out[81]: '10 Pesos is worth US$0.11'
```

字符串格式化是一个深入的话题；有多种方法和众多选项可用于控制值在结果字符串中的格式化方式。要了解更多，建议查阅[官方 Python 文档](https://docs.python.org/3.6/library/string.html)。

## 字节与 Unicode

在现代 Python（即 Python 3.0 及以上版本）中，Unicode 已成为一等字符串类型，以更一致地处理 ASCII 和非 ASCII 文本。在旧版本中，字符串都是字节，没有显式的 Unicode 编码。如果知道字符编码，可以转换为 Unicode。示例如下：

```
In [82]: val = "español"

In [83]: val
Out[83]: 'español'
```

可以使用 `encode()` 方法将此 Unicode 字符串转换为其 UTF-8 字节表示：

```
In [84]: val_utf8 = val.encode('utf-8')

In [85]: val_utf8
Out[85]: b'espa\xc3\xb1ol'

In [86]: type(val_utf8)
Out[86]: bytes
```

如果知道 `bytes` 对象的 Unicode 编码，可以使用 `decode()` 方法转换回来：

```
In [87]: val_utf8.decode('utf-8')
Out[87]: 'español'
```

虽然 UTF-8 是首选编码，但出于历史原因，你可能会遇到其他编码的数据：

```
In [88]: val.encode('latin1')
Out[88]: b'espa\xf1ol'

In [89]: val.encode('utf-16')
Out[89]: b'\xff\xfee\x00s\x00p\x00a\x00\xf1\x00o\x00l\x00'

In [90]: val.encode('utf-16le')
Out[90]: b'e\x00s\x00p\x00a\x00\xf1\x00o\x00l\x00'
```

在处理文件时，`bytes` 对象最常见，因为隐式解码所有数据为 Unicode 字符串可能不是期望的。

虽然很少需要，但可以通过在字符串前加 `b` 前缀定义自己的字节字面量：

```
In [91]: bytes_val = b'this is bytes'

In [92]: bytes_val
Out[92]: b'this is bytes'

In [93]: decoded = bytes_val.decode('utf8')

In [94]: decoded  # this is str (Unicode) now
Out[94]: 'this is bytes'
```

## 布尔值

Python 中的两个布尔值写作 `True` 和 `False`。比较和其他条件表达式的结果为 `True` 或 `False`。布尔值使用 `and` 和 `or` 关键字组合：

```
In [95]: True and True
Out[95]: True

In [96]: False or True
Out[96]: True
```

转换为数字时，`False` 变为 0，`True` 变为 1：

```
In [97]: int(False)
Out[97]: 0

In [98]: int(True)
Out[98]: 1
```

## 类型转换

`str()`、`bool()`、`int()` 和 `float()` 类型也是函数，可用于将值转换为这些类型：

```
In [99]: s = '3.14159'

In [100]: fval = float(s)

In [101]: type(fval)
Out[101]: float

In [102]: int(fval)
Out[102]: 3

In [103]: bool(fval)
Out[103]: True

In [104]: bool(0)
Out[104]: False
```

## None

`None` 是 Python 的空值类型。如果函数没有显式返回值，则隐式返回 `None`：

```
In [105]: a = None

In [106]: a is None
Out[106]: True

In [107]: b = 5

In [108]: b is not None
Out[108]: True
```

`None` 也是函数参数的常见默认值：

```
def add_and_maybe_multiply(a, b, c=None):
    result = a + b

    if c is not None:
        result = result * c

    return result
```

虽然这是一个技术点，但值得注意的是，`None` 不仅是保留关键字，还是 `NoneType` 的单例实例：

```
In [109]: type(None)
Out[109]: NoneType

In [110]: None is None
Out[110]: True
```

## 日期与时间

内置的 Python `datetime` 模块提供 `datetime`、`date` 和 `time` 类型。`datetime` 类型结合了 `date` 和 `time` 的信息，是最常用的：

```
In [111]: from datetime import datetime, date, time

In [112]: dt = datetime(2011, 10, 29, 20, 30, 21)

In [113]: dt.day
Out[113]: 29

In [114]: dt.minute
Out[114]: 30
```

给定一个 `datetime` 实例，可以通过调用同名方法提取等效的 `date` 和 `time` 对象：

```
In [115]: dt.date()
Out[115]: datetime.date(2011, 10, 29)

In [116]: dt.time()
Out[116]: datetime.time(20, 30, 21)
```

`strftime()` 方法将 `datetime` 格式化为字符串。



# 2.4 结论

## 日期时间格式化与操作

可以使用 `strptime` 函数将字符串转换（解析）为 `datetime` 对象：

```python
In [118]: datetime.strptime('20091031', '%Y%m%d')
Out[118]: datetime.datetime(2009, 10, 31, 0, 0)
```

完整的格式规范列表请参见 表 2-5。

当你在聚合或以其他方式分组时间序列数据时，有时替换一系列 `datetime` 的时间字段会很有用——例如，将分钟和秒字段替换为零：

```python
In [119]: dt_hour = dt.replace(minute=0, second=0)

In [120]: dt_hour
Out[120]: datetime.datetime(2011, 10, 29, 20, 0)
```

由于 `datetime.datetime` 是不可变类型，像 `replace` 这样的方法总是产生新对象。因此，在上面的例子中，`dt` 并未被 `replace` 修改：

```python
In [121]: dt
Out[121]: datetime.datetime(2011, 10, 29, 20, 30, 21)
```

两个 `datetime` 对象相减会产生一个 `datetime.timedelta` 类型：

```python
In [122]: dt2 = datetime(2011, 11, 15, 22, 30)

In [123]: delta = dt2 - dt

In [124]: delta
Out[124]: datetime.timedelta(days=17, seconds=7179)

In [125]: type(delta)
Out[125]: datetime.timedelta
```

输出 `timedelta(17, 7179)` 表示该时间增量编码了 17 天 7,179 秒的偏移量。

将 `timedelta` 加到 `datetime` 上会产生一个新的偏移后的 `datetime`：

```python
In [126]: dt
Out[126]: datetime.datetime(2011, 10, 29, 20, 30, 21)

In [127]: dt + delta
Out[127]: datetime.datetime(2011, 11, 15, 22, 30)
```

### 表 2-5. 日期时间格式规范（兼容 ISO C89）

| 类型 | 描述 |
| --- | --- |
| `%Y` | 四位数年份 |
| `%y` | 两位数年份 |
| `%m` | 两位数月份 [01, 12] |
| `%d` | 两位数日期 [01, 31] |
| `%H` | 小时（24 小时制） [00, 23] |
| `%I` | 小时（12 小时制） [01, 12] |
| `%M` | 两位数分钟 [00, 59] |
| `%S` | 秒 [00, 61]（秒数 60、61 用于处理闰秒） |
| `%w` | 星期几，整数表示 [0（星期日）, 6] |
| `%U` | 年中的周数 [00, 53]；星期日被视为一周的第一天，当年第一个星期日之前的日期属于“第 0 周” |
| `%W` | 年中的周数 [00, 53]；星期一被视为一周的第一天，当年第一个星期一之前的日期属于“第 0 周” |
| `%z` | UTC 时区偏移量，格式为 `+HHMM` 或 `-HHMM`；如果时区信息缺失则为空 |
| `%F` | `%Y-%m-%d` 的快捷方式（例如 `2012-4-18`） |
| `%D` | `%m/%d/%y` 的快捷方式（例如 `04/18/12`） |

## 控制流

Python 有几个内置关键字用于条件逻辑、循环以及其他在其他编程语言中常见的标准*控制流*概念。

### if、elif 和 else

`if` 语句是最著名的控制流语句类型之一。它检查一个条件，如果为 `True`，则执行其后代码块中的代码：

```python
if x < 0:
    print("It's negative")
```

`if` 语句后面可以可选地跟一个或多个 `elif` 代码块，以及一个当所有条件都为 `False` 时执行的 `else` 代码块：

```python
if x < 0:
    print("It's negative")
elif x == 0:
    print("Equal to zero")
elif 0 < x < 5:
    print("Positive but smaller than 5")
else:
    print("Positive and larger than or equal to 5")
```

如果任何一个条件为 `True`，则不会执行后续的 `elif` 或 `else` 代码块。对于使用 `and` 或 `or` 的复合条件，条件从左到右求值，并且会短路：

```python
In [128]: a = 5; b = 7

In [129]: c = 8; d = 4

In [130]: if a < b or c > d:
   .....:     print('Made it')
Made it
```

在这个例子中，比较 `c > d` 永远不会被求值，因为第一个比较结果为 `True`。

也可以进行链式比较：

```python
In [131]: 4 > 3 > 2 > 1
Out[131]: True
```

### for 循环

`for` 循环用于遍历一个集合（如列表或元组）或一个迭代器。`for` 循环的标准语法是：

```python
for value in collection:
    # do something with value
```

你可以使用 `continue` 关键字将 `for` 循环推进到下一次迭代，跳过当前代码块的剩余部分。考虑这段代码，它对列表中的整数求和并跳过 `None` 值：

```python
sequence = [1, 2, None, 4, None, 5]
total = 0
for value in sequence:
    if value is None:
        continue
    total += value
```

可以使用 `break` 关键字完全退出 `for` 循环。这段代码对列表元素求和，直到遇到 5 为止：

```python
sequence = [1, 2, 0, 4, 6, 5, 2, 1]
total_until_5 = 0
for value in sequence:
    if value == 5:
        break
    total_until_5 += value
```

`break` 关键字只终止最内层的 `for` 循环；任何外层的 `for` 循环将继续运行：

```python
In [132]: for i in range(4):
   .....:     for j in range(4):
   .....:         if j > i:
   .....:             break
   .....:         print((i, j))
   .....:
(0, 0)
(1, 0)
(1, 1)
(2, 0)
(2, 1)
(2, 2)
(3, 0)
(3, 1)
(3, 2)
(3, 3)
```

正如我们将更详细地看到的，如果集合或迭代器中的元素是序列（比如元组或列表），它们可以方便地在 `for` 循环语句中*解包*到变量中：

```python
for a, b, c in iterator:
    # do something
```

### while 循环

`while` 循环指定一个条件和一个代码块，该代码块将被执行，直到条件求值为 `False` 或循环被 `break` 显式终止：

```python
x = 256
total = 0
while x > 0:
    if total > 500:
        break
    total += x
    x = x // 2
```

### pass

`pass` 是 Python 中的“空操作”（或“什么都不做”）语句。它可以在不需要执行任何操作的代码块中使用（或作为尚未实现的代码的占位符）；它之所以必要，仅仅是因为 Python 使用空白符来分隔代码块：

```python
if x < 0:
    print('negative!')
elif x == 0:
    # TODO: put something smart here
    pass
else:
    print('positive!')
```

### range

`range` 函数返回一个迭代器，该迭代器生成一个等间隔的整数序列：

```python
In [133]: range(10)
Out[133]: range(0, 10)

In [134]: list(range(10))
Out[134]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

可以指定起始值、结束值和步长（步长可以为负数）：

```python
In [135]: list(range(0, 20, 2))
Out[135]: [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

In [136]: list(range(5, 0, -1))
Out[136]: [5, 4, 3, 2, 1]
```

如你所见，`range` 生成的整数不包括结束点。`range` 的一个常见用途是通过索引遍历序列：

```python
seq = [1, 2, 3, 4]
for i in range(len(seq)):
    val = seq[i]
```

虽然你可以使用像 `list` 这样的函数将 `range` 生成的所有整数存储在其他数据结构中，但通常默认的迭代器形式正是你想要的。这段代码片段对 0 到 99,999 之间所有是 3 或 5 的倍数的数字求和：

```python
sum = 0
for i in range(100000):
    # % 是取模运算符
    if i % 3 == 0 or i % 5 == 0:
        sum += i
```

虽然生成的范围可以任意大，但在任何给定时间点的内存使用量可能非常小。

### 三元表达式

Python 中的*三元表达式*允许你将一个产生值的 `if-else` 代码块组合成单行或单个表达式。Python 中的语法是：

```python
value = true-expr if condition else false-expr
```

这里，`true-expr` 和 `false-expr` 可以是任何 Python 表达式。它与下面更冗长的写法效果完全相同：

```python
if condition:
    value = true-expr
else:
    value = false-expr
```

这是一个更具体的例子：

```python
In [137]: x = 5

In [138]: 'Non-negative' if x >= 0 else 'Negative'
Out[138]: 'Non-negative'
```

与 `if-else` 代码块一样，只有一个表达式会被执行。因此，三元表达式的“if”和“else”两侧可能包含代价高昂的计算，但只有为真的分支会被求值。

虽然总是使用三元表达式来精简代码可能很诱人，但要意识到，如果条件以及真、假表达式都非常复杂，你可能会牺牲代码的可读性。



本章简要介绍了一些基本的 Python 语言概念以及 IPython 和 Jupyter 编程环境。在下一章中，我将讨论许多内置的数据类型、函数和输入输出工具，这些内容将在本书后续部分持续使用。

# 第 3 章 内置数据结构、函数和文件

本章讨论 Python 语言内置的功能，这些功能将在本书中普遍使用。虽然像 pandas 和 NumPy 这样的附加库为处理更大数据集提供了高级计算功能，但它们的设计初衷是与 Python 内置的数据操作工具协同使用。

我们将从 Python 的主力数据结构开始：元组、列表、字典和集合。然后，我们将讨论如何创建你自己的可重用 Python 函数。最后，我们将探讨 Python 文件对象的工作机制以及如何与本地硬盘进行交互。

## 3.1 数据结构和序列

Python 的数据结构简单而强大。掌握它们的使用是成为一名熟练 Python 程序员的关键部分。

### 元组

元组是一个固定长度、不可变的 Python 对象序列。创建元组最简单的方法是使用逗号分隔的值序列：

```
In [2]: tup = 4, 5, 6

In [3]: tup
Out[3]: (4, 5, 6)
```

在更复杂的表达式中定义元组时，通常需要将值括在括号中，例如这个创建元组的元组的例子：

```
In [4]: nested_tup = (4, 5, 6), (7, 8)

In [5]: nested_tup
Out[5]: ((4, 5, 6), (7, 8))
```

你可以通过调用`tuple`将任何序列或迭代器转换为元组：

```
In [6]: tuple([4, 0, 2])
Out[6]: (4, 0, 2)

In [7]: tup = tuple('string')

In [8]: tup
Out[8]: ('s', 't', 'r', 'i', 'n', 'g')
```

可以使用方括号`[]`访问元素，就像大多数其他序列类型一样。与 C、C++、Java 和许多其他语言一样，Python 中的序列索引从 0 开始：

```
In [9]: tup[0]
Out[9]: 's'
```

虽然存储在元组中的对象本身可能是可变的，但一旦元组创建，就无法修改每个槽位中存储的对象：

```
In [10]: tup = tuple(['foo', [1, 2], True])

In [11]: tup[2] = False
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-11-b89d0c4ae599> in <module>
----> 1 tup[2] = False
TypeError: 'tuple' object does not support item assignment
```

如果元组内部的对象是可变的，例如列表，你可以就地修改它：

```
In [12]: tup[1].append(3)

In [13]: tup
Out[13]: ('foo', [1, 2, 3], True)
```

你可以使用`+`运算符连接元组以产生更长的元组：

```
In [14]: (4, None, 'foo') + (6, 0) + ('bar',)
Out[14]: (4, None, 'foo', 6, 0, 'bar')
```

将元组乘以一个整数，与列表一样，其效果是将该元组连接多次：

```
In [15]: ('foo', 'bar') * 4
Out[15]: ('foo', 'bar', 'foo', 'bar', 'foo', 'bar', 'foo', 'bar')
```

请注意，对象本身没有被复制，只是复制了对它们的引用。

#### 解包元组

如果你尝试将一个类似元组的变量表达式*赋值*，Python 会尝试*解包*等号右侧的值：

```
In [16]: tup = (4, 5, 6)

In [17]: a, b, c = tup

In [18]: b
Out[18]: 5
```

即使是包含嵌套元组的序列也可以解包：

```
In [19]: tup = 4, 5, (6, 7)

In [20]: a, b, (c, d) = tup

In [21]: d
Out[21]: 7
```

使用此功能，你可以轻松地交换变量名，这在许多语言中可能看起来像这样：

```
tmp = a
a = b
b = tmp
```

但是，在 Python 中，交换可以这样完成：

```
In [22]: a, b = 1, 2

In [23]: a
Out[23]: 1

In [24]: b
Out[24]: 2

In [25]: b, a = a, b

In [26]: a
Out[26]: 2

In [27]: b
Out[27]: 1
```

变量解包的一个常见用途是迭代元组或列表的序列：

```
In [28]: seq = [(1, 2, 3), (4, 5, 6), (7, 8, 9)]

In [29]: for a, b, c in seq:
   ....:     print('a={0}, b={1}, c={2}'.format(a, b, c))
a=1, b=2, c=3
a=4, b=5, c=6
a=7, b=8, c=9
```

另一个常见用途是从函数返回多个值。我将在后面更详细地介绍这一点。

Python 语言最近引入了一些更高级的元组解包功能，以帮助处理你可能想要从元组开头“提取”几个元素的情况。这使用了特殊的语法`*rest`，该语法也用于函数签名中以捕获任意长度的位置参数列表：

```
In [30]: values = 1, 2, 3, 4, 5

In [31]: a, b, *rest = values

In [32]: a, b
Out[32]: (1, 2)

In [33]: rest
Out[33]: [3, 4, 5]
```

这个`rest`部分有时是你想要丢弃的；`rest`这个名字本身没有特殊含义。按照惯例，许多 Python 程序员会使用下划线（`_`）表示不需要的变量：

```
In [34]: a, b, *_ = values
```

#### 元组方法

由于元组的大小和内容不能修改，它的实例方法非常少。一个特别有用的方法（在列表上也可用）是`count`，它计算一个值出现的次数：

```
In [35]: a = (1, 2, 2, 2, 3, 4, 2)

In [36]: a.count(2)
Out[36]: 4
```

### 列表

与元组相反，列表是可变长度的，其内容可以就地修改。你可以使用方括号`[]`或`list`类型函数来定义它们：

```
In [37]: a_list = [2, 3, 7, None]

In [38]: tup = ('foo', 'bar', 'baz')

In [39]: b_list = list(tup)

In [40]: b_list
Out[40]: ['foo', 'bar', 'baz']

In [41]: b_list[1] = 'peekaboo'

In [42]: b_list
Out[42]: ['foo', 'peekaboo', 'baz']
```

列表和元组在语义上相似（尽管元组不能修改），并且可以在许多函数中互换使用。

`list`函数在数据处理中经常用作具体化迭代器或生成器表达式的方式：

```
In [43]: gen = range(10)

In [44]: gen
Out[44]: range(0, 10)

In [45]: list(gen)
Out[45]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

#### 添加和删除元素

可以使用`append`方法将元素添加到列表末尾：

```
In [46]: b_list.append('dwarf')

In [47]: b_list
Out[47]: ['foo', 'peekaboo', 'baz', 'dwarf']
```

使用`insert`，你可以在列表中的特定位置插入一个元素：

```
In [48]: b_list.insert(1, 'red')

In [49]: b_list
Out[49]: ['foo', 'red', 'peekaboo', 'baz', 'dwarf']
```

插入索引必须在 0 到列表长度之间（包含两端）。

> **警告**
> 与`append`相比，`insert`在计算上开销更大，因为必须在内部移动后续元素的引用以为新元素腾出空间。如果你需要在序列的开头和结尾都插入元素，你可能希望探索`collections.deque`，一个双端队列，来实现此目的。

`insert`的逆操作是`pop`，它移除并返回特定索引处的元素：

```
In [50]: b_list.pop(2)
Out[50]: 'peekaboo'

In [51]: b_list
Out[51]: ['foo', 'red', 'baz', 'dwarf']
```

可以使用`remove`按值移除元素，它会定位第一个这样的值并将其从列表中移除：

```
In [52]: b_list.append('foo')

In [53]: b_list
Out[53]: ['foo', 'red', 'baz', 'dwarf', 'foo']

In [54]: b_list.remove('foo')

In [55]: b_list
Out[55]: ['red', 'baz', 'dwarf', 'foo']
```

如果性能不是问题，通过使用`append`和`remove`，你可以将 Python 列表用作类似集合的数据结构（尽管 Python 有实际的集合对象，将在后面讨论）。

使用`in`关键字检查列表是否包含某个值：

```
In [56]: 'dwarf' in b_list
Out[56]: True
```

关键字`not`可用于否定`in`：

```
In [57]: 'dwarf' not in b_list
Out[57]: False
```



检查一个列表是否包含某个值，比在字典和集合（稍后介绍）中进行同样的操作要慢得多，因为 Python 会对列表的值进行线性扫描，而对其他数据结构（基于哈希表）的检查则可以在常数时间内完成。

### 连接和组合列表

与元组类似，使用 `+` 将两个列表相加会连接它们：

```
In [58]: [4, None, 'foo'] + [7, 8, (2, 3)]
Out[58]: [4, None, 'foo', 7, 8, (2, 3)]
```

如果你已经定义了一个列表，可以使用 `extend` 方法向其追加多个元素：

```
In [59]: x = [4, None, 'foo']

In [60]: x.extend([7, 8, (2, 3)])

In [61]: x
Out[61]: [4, None, 'foo', 7, 8, (2, 3)]
```

请注意，通过加法连接列表是一个相对昂贵的操作，因为必须创建一个新列表并复制对象。使用 `extend` 向现有列表追加元素，尤其是在构建大型列表时，通常是更优的选择。因此，

```
everything = []
for chunk in list_of_lists:
    everything.extend(chunk)
```

比连接替代方案更快：

```
everything = []
for chunk in list_of_lists:
    everything = everything + chunk
```

## 排序

你可以通过调用列表的 `sort` 函数进行原地排序（不创建新对象）：

```
In [62]: a = [7, 2, 5, 1, 3]

In [63]: a.sort()

In [64]: a
Out[64]: [1, 2, 3, 5, 7]
```

`sort` 有一些偶尔会派上用场的选项。其中一个是可以传递一个次要的 *排序键*——即一个生成用于排序对象的值的函数。例如，我们可以按字符串的长度对字符串集合进行排序：

```
In [65]: b = ['saw', 'small', 'He', 'foxes', 'six']

In [66]: b.sort(key=len)

In [67]: b
Out[67]: ['He', 'saw', 'six', 'small', 'foxes']
```

稍后，我们将介绍 `sorted` 函数，它可以生成一个通用序列的排序副本。

### 二分查找和维护有序列表

内置的 `bisect` 模块实现了二分查找和向有序列表中插入元素。`bisect.bisect` 找到应插入元素以保持其有序的位置，而 `bisect.insort` 则实际将元素插入到该位置：

```
In [68]: import bisect

In [69]: c = [1, 2, 2, 2, 3, 4, 7]

In [70]: bisect.bisect(c, 2)
Out[70]: 4

In [71]: bisect.bisect(c, 5)
Out[71]: 6

In [72]: bisect.insort(c, 6)

In [73]: c
Out[73]: [1, 2, 2, 2, 3, 4, 6, 7]
```

###### 注意

`bisect` 模块的函数不会检查列表是否已排序，因为这样做计算成本很高。因此，对未排序的列表使用它们会成功执行而不会报错，但可能导致结果不正确。

### 切片

你可以使用切片表示法选择大多数序列类型的片段，其基本形式是传递给索引运算符 `[]` 的 `start:stop`：

```
In [74]: seq = [7, 2, 3, 7, 5, 6, 0, 1]

In [75]: seq[1:5]
Out[75]: [2, 3, 7, 5]
```

切片也可以用一个序列进行赋值：

```
In [76]: seq[3:5] = [6, 3]

In [77]: seq
Out[77]: [7, 2, 3, 6, 3, 6, 0, 1]
```

虽然 `start` 索引处的元素被包含，但 `stop` 索引处的元素 *不被包含*，因此结果中的元素数量为 `stop - start`。

`start` 或 `stop` 可以省略，在这种情况下，它们分别默认为序列的开头和结尾：

```
In [78]: seq[:5]
Out[78]: [7, 2, 3, 6, 3]

In [79]: seq[3:]
Out[79]: [6, 3, 6, 0, 1]
```

负索引相对于序列末尾进行切片：

```
In [80]: seq[-4:]
Out[80]: [3, 6, 0, 1]

In [81]: seq[-6:-2]
Out[81]: [3, 6, 3, 6]
```

切片语义需要一点时间来适应，特别是如果你来自 R 或 MATLAB。有关于使用正负整数进行切片的有用图示，请参见 图 3-1。在图中，索引显示在“箱边缘”处，以帮助显示使用正或负索引进行切片选择的开始和停止位置。

在第二个冒号之后也可以使用 `step`，例如，每隔一个元素取一个：

```
In [82]: seq[::2]
Out[82]: [7, 3, 3, 0]
```

一个巧妙的用法是传递 `-1`，这具有反转列表或元组的有用效果：

```
In [83]: seq[::-1]
Out[83]: [1, 0, 6, 3, 6, 3, 2, 7]
```

![](img/pyda_1302.png)

###### 图 3-1\. Python 切片约定图示

## 内置序列函数

Python 有一些有用的序列函数，你应该熟悉它们并在任何机会使用。

### enumerate

在迭代序列时，通常需要跟踪当前项的索引。一种自己动手的方法如下：

```
i = 0
for value in collection:
   # do something with value
   i += 1
```

由于这种情况非常常见，Python 有一个内置函数 `enumerate`，它返回一个 `(i, value)` 元组的序列：

```
for i, value in enumerate(collection):
   # do something with value
```

当你索引数据时，一个使用 `enumerate` 的有用模式是计算一个 `dict`，将序列的值（假设是唯一的）映射到它们在序列中的位置：

```
In [84]: some_list = ['foo', 'bar', 'baz']

In [85]: mapping = {}

In [86]: for i, v in enumerate(some_list):
   ....:     mapping[v] = i

In [87]: mapping
Out[87]: {'foo': 0, 'bar': 1, 'baz': 2}
```

### sorted

`sorted` 函数从任何序列的元素返回一个新的排序列表：

```
In [88]: sorted([7, 1, 2, 6, 0, 3, 2])
Out[88]: [0, 1, 2, 2, 3, 6, 7]

In [89]: sorted('horse race')
Out[89]: [' ', 'a', 'c', 'e', 'e', 'h', 'o', 'r', 'r', 's']
```

`sorted` 函数接受与列表上的 `sort` 方法相同的参数。

### zip

`zip` 将多个列表、元组或其他序列的元素“配对”以创建一个元组列表：

```
In [90]: seq1 = ['foo', 'bar', 'baz']

In [91]: seq2 = ['one', 'two', 'three']

In [92]: zipped = zip(seq1, seq2)

In [93]: list(zipped)
Out[93]: [('foo', 'one'), ('bar', 'two'), ('baz', 'three')]
```

`zip` 可以接受任意数量的序列，它产生的元素数量由 *最短* 的序列决定：

```
In [94]: seq3 = [False, True]

In [95]: list(zip(seq1, seq2, seq3))
Out[95]: [('foo', 'one', False), ('bar', 'two', True)]
```

`zip` 的一个常见用途是同时迭代多个序列，可能还与 `enumerate` 结合使用：

```
In [96]: for i, (a, b) in enumerate(zip(seq1, seq2)):
   ....:     print('{0}: {1}, {2}'.format(i, a, b))
   ....:
0: foo, one
1: bar, two
2: baz, three
```

给定一个“已压缩”的序列，可以巧妙地应用 `zip` 来“解压缩”该序列。另一种思考方式是将 *行* 列表转换为 *列* 列表。其语法看起来有点神奇：

```
In [97]: pitchers = [('Nolan', 'Ryan'), ('Roger', 'Clemens'),
   ....:             ('Curt', 'Schilling')]

In [98]: first_names, last_names = zip(*pitchers)

In [99]: first_names
Out[99]: ('Nolan', 'Roger', 'Curt')

In [100]: last_names
Out[100]: ('Ryan', 'Clemens', 'Schilling')
```

### reversed

`reversed` 按相反顺序迭代序列的元素：

```
In [101]: list(reversed(range(10)))
Out[101]: [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

请记住，`reversed` 是一个生成器（稍后将更详细地讨论），因此它在具体化之前（例如使用 `list` 或 `for` 循环）不会创建反转的序列。

## dict

`dict` 可能是最重要的内置 Python 数据结构。在其他编程语言中，字典有时被称为 *哈希映射* 或 *关联数组*。字典是 *键值* 对的无序集合，其中 *键* 和 *值* 都是 Python 对象。每个键都与一个值相关联，以便在给定特定键时可以方便地检索、插入、修改或删除值。创建字典的一种方法是使用花括号 `{}` 和冒号来分隔键和值：



# 字典与集合

## 字典操作

你可以使用与访问列表或元素相同的语法来访问、插入或设置字典的元素：

```python
In [105]: d1[7] = 'an integer'

In [106]: d1
Out[106]: {'a': 'some value', 'b': [1, 2, 3, 4], 7: 'an integer'}

In [107]: d1['b']
Out[107]: [1, 2, 3, 4]
```

你可以使用与检查列表或元素是否包含某个值相同的语法来检查字典是否包含某个键：

```python
In [108]: 'b' in d1
Out[108]: True
```

你可以使用 `del` 关键字或 `pop` 方法来删除值（后者会同时返回值并删除键）：

```python
In [109]: d1[5] = 'some value'

In [110]: d1
Out[110]: 
{'a': 'some value',
 'b': [1, 2, 3, 4],
 7: 'an integer',
 5: 'some value'}

In [111]: d1['dummy'] = 'another value'

In [112]: d1
Out[112]: 
{'a': 'some value',
 'b': [1, 2, 3, 4],
 7: 'an integer',
 5: 'some value',
 'dummy': 'another value'}

In [113]: del d1[5]

In [114]: d1
Out[114]: 
{'a': 'some value',
 'b': [1, 2, 3, 4],
 7: 'an integer',
 'dummy': 'another value'}

In [115]: ret = d1.pop('dummy')

In [116]: ret
Out[116]: 'another value'

In [117]: d1
Out[117]: {'a': 'some value', 'b': [1, 2, 3, 4], 7: 'an integer'}
```

`keys` 和 `values` 方法分别返回字典键和值的迭代器。键的顺序取决于它们的插入顺序，这些函数按相同的顺序输出键和值：

```python
In [118]: list(d1.keys())
Out[118]: ['a', 'b', 7]

In [119]: list(d1.values())
Out[119]: ['some value', [1, 2, 3, 4], 'an integer']
```

你可以使用 `update` 方法将一个字典合并到另一个字典中：

```python
In [120]: d1.update({'b' : 'foo', 'c' : 12})

In [121]: d1
Out[121]: {'a': 'some value', 'b': 'foo', 7: 'an integer', 'c': 12}
```

`update` 方法会就地修改字典，因此传递给 `update` 的数据中任何已存在的键，其旧值都会被丢弃。

### 从序列创建字典

有时你会遇到两个序列，想将它们逐对组合成一个字典。最初，你可能会这样写代码：

```python
mapping = {}
for key, value in zip(key_list, value_list):
    mapping[key] = value
```

由于字典本质上是二元组的集合，`dict` 函数接受一个二元组列表：

```python
In [122]: mapping = dict(zip(range(5), reversed(range(5))))

In [123]: mapping
Out[123]: {0: 4, 1: 3, 2: 2, 3: 1, 4: 0}
```

稍后我们将讨论*字典推导式*，这是构造字典的另一种方式。

### 默认值

常见的逻辑如下：

```python
if key in some_dict:
    value = some_dict[key]
else:
    value = default_value
```

因此，字典方法 `get` 和 `pop` 可以接受一个默认值作为返回值，这样上面的 `if-else` 块可以简单地写成：

```python
value = some_dict.get(key, default_value)
```

`get` 在键不存在时默认返回 `None`，而 `pop` 会引发异常。在*设置*值时，字典中的值可能是另一种集合，比如列表。例如，你可以想象将一个单词列表按首字母分类为一个列表字典：

```python
In [124]: words = ['apple', 'bat', 'bar', 'atom', 'book']

In [125]: by_letter = {}

In [126]: for word in words:
   .....:     letter = word[0]
   .....:     if letter not in by_letter:
   .....:         by_letter[letter] = [word]
   .....:     else:
   .....:         by_letter[letter].append(word)
   .....:

In [127]: by_letter
Out[127]: {'a': ['apple', 'atom'], 'b': ['bat', 'bar', 'book']}
```

`setdefault` 字典方法可用于简化此工作流程。前面的 `for` 循环可以重写为：

```python
for word in words:
    letter = word[0]
    by_letter.setdefault(letter, []).append(word)
```

内置的 `collections` 模块有一个有用的类 `defaultdict`，它使这变得更容易。要创建一个，你需要传递一个类型或函数来为字典中的每个槽位生成默认值：

```python
from collections import defaultdict
by_letter = defaultdict(list)
for word in words:
    by_letter[word[0]].append(word)
```

### 有效的字典键类型

虽然字典的值可以是任何 Python 对象，但键通常必须是不可变对象，如标量类型（`int`、`float`、`string`）或元组（元组中的所有对象也必须是不可变的）。这里的术语是*可哈希性*。你可以使用 `hash` 函数检查一个对象是否可哈希（可以用作字典的键）：

```python
In [128]: hash('string')
Out[128]: -9080266779362402528

In [129]: hash((1, 2, (2, 3)))
Out[129]: -9209053662355515447

In [130]: hash((1, 2, [2, 3])) # fails because lists are mutable
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-130-473c35a62c0b> in <module>
----> 1 hash((1, 2, [2, 3])) # fails because lists are mutable
TypeError: unhashable type: 'list'
```

要使用列表作为键，一个选项是将其转换为元组，只要其元素也可哈希，元组就可以被哈希：

```python
In [131]: d = {}

In [132]: d[tuple([1, 2, 3])] = 5

In [133]: d
Out[133]: {(1, 2, 3): 5}
```

## 集合

集合是唯一元素的无序集合。你可以将它们想象成只有键没有值的字典键。集合可以通过两种方式创建：使用 `set` 函数或使用花括号的*集合字面量*：

```python
In [134]: set([2, 2, 2, 1, 3, 3])
Out[134]: {1, 2, 3}

In [135]: {2, 2, 2, 1, 3, 3}
Out[135]: {1, 2, 3}
```

集合支持数学*集合运算*，如并集、交集、差集和对称差集。考虑以下两个示例集合：

```python
In [136]: a = {1, 2, 3, 4, 5}

In [137]: b = {3, 4, 5, 6, 7, 8}
```

这两个集合的并集是出现在任一集合中的不同元素的集合。这可以使用 `union` 方法或 `|` 二元运算符计算：

```python
In [138]: a.union(b)
Out[138]: {1, 2, 3, 4, 5, 6, 7, 8}

In [139]: a | b
Out[139]: {1, 2, 3, 4, 5, 6, 7, 8}
```

交集包含同时出现在两个集合中的元素。可以使用 `&` 运算符或 `intersection` 方法：

```python
In [140]: a.intersection(b)
Out[140]: {3, 4, 5}

In [141]: a & b
Out[141]: {3, 4, 5}
```

有关常用集合方法的列表，请参见 表 3-1。

### 表 3-1. Python 集合操作

| 函数 | 替代语法 | 描述 |
| --- | --- | --- |
| `a.add(x)` | N/A | 将元素 `x` 添加到集合 `a` |
| `a.clear()` | N/A | 将集合 `a` 重置为空状态，丢弃其所有元素 |
| `a.remove(x)` | N/A | 从集合 `a` 中移除元素 `x` |
| `a.pop()` | N/A | 从集合 `a` 中移除一个任意元素，如果集合为空则引发 `KeyError` |
| `a.union(b)` | `a &#124; b` | `a` 和 `b` 中的所有唯一元素 |
| `a.update(b)` | `a &#124;= b` | 将 `a` 的内容设置为 `a` 和 `b` 中元素的并集 |
| `a.intersection(b)` | `a & b` | `a` 和 `b` *中*的所有元素 |
| `a.intersection_update(b)` | `a &= b` | 将 `a` 的内容设置为 `a` 和 `b` 中元素的交集 |
| `a.difference(b)` | `a - b` | `a` 中不在 `b` 中的元素 |
| `a.difference_update(b)` | `a -= b` | 将 `a` 设置为 `a` 中不在 `b` 中的元素 |
| `a.symmetric_difference(b)` | `a ^ b` | 在 `a` 或 `b` 中但*不同时*在两者中的所有元素 |
| `a.symmetric_difference_update(b)` | `a ^= b` | 将 `a` 设置为包含在 `a` 或 `b` 中但*不同时*在两者中的元素 |
| `a.issubset(b)` | `<=` | 如果 `a` 的所有元素都包含在 `b` 中，则为 `True` |
| `a.issuperset(b)` | `>=` | 如果 `b` 的所有元素都包含在 `a` 中，则为 `True` |
| `a.isdisjoint(b)` | N/A | 如果 `a` 和 `b` 没有共同元素，则为 `True` |



所有逻辑集合操作都有对应的就地操作版本，这使你能够用操作结果替换操作左侧集合的内容。对于非常大的集合，这可能更高效：

```
In [142]: c = a.copy()

In [143]: c |= b

In [144]: c
Out[144]: {1, 2, 3, 4, 5, 6, 7, 8}

In [145]: d = a.copy()

In [146]: d &= b

In [147]: d
Out[147]: {3, 4, 5}
```

与`dict`的键类似，集合的元素通常必须是不可变的，并且必须是*可哈希的*（这意味着对值调用`hash`不会引发异常）。为了在集合中存储类似列表的元素（或其他可变序列），你可以将它们转换为元组：

```
In [148]: my_data = [1, 2, 3, 4]

In [149]: my_set = {tuple(my_data)}

In [150]: my_set
Out[150]: {(1, 2, 3, 4)}
```

你还可以检查一个集合是否是另一个集合的子集（包含于）或超集（包含所有元素）：

```
In [151]: a_set = {1, 2, 3, 4, 5}

In [152]: {1, 2, 3}.issubset(a_set)
Out[152]: True

In [153]: a_set.issuperset({1, 2, 3})
Out[153]: True
```

当且仅当两个集合的内容相等时，它们才相等：

```
In [154]: {1, 2, 3} == {3, 2, 1}
Out[154]: True
```

## 列表、集合和字典推导式

*列表推导式*是 Python 语言中一个方便且广泛使用的特性。它们允许你通过过滤集合的元素，并在一个简洁的表达式中转换通过过滤的元素，从而简洁地形成一个新的列表。它们的基本形式如下：

```
[expr for val in collection if condition]
```

这等价于以下`for`循环：

```
result = []
for val in collection:
    if condition:
        result.append(expr)
```

过滤条件可以省略，只保留表达式。例如，给定一个字符串列表，我们可以过滤出长度小于等于 2 的字符串，并将它们转换为大写，如下所示：

```
In [155]: strings = ['a', 'as', 'bat', 'car', 'dove', 'python']

In [156]: [x.upper() for x in strings if len(x) > 2]
Out[156]: ['BAT', 'CAR', 'DOVE', 'PYTHON']
```

集合和字典推导式是自然的扩展，以类似的方式生成集合和字典，而不是列表。字典推导式如下所示：

```
dict_comp = {key-expr : value-expr for value in collection
             if condition}
```

集合推导式看起来与等效的列表推导式类似，只是用花括号代替了方括号：

```
set_comp = {expr for value in collection if condition}
```

与列表推导式一样，集合和字典推导式主要是为了方便，但它们同样可以使代码更易于编写和阅读。考虑之前的字符串列表。假设我们想要一个只包含集合中字符串长度的集合；我们可以使用集合推导式轻松计算：

```
In [157]: unique_lengths = {len(x) for x in strings}

In [158]: unique_lengths
Out[158]: {1, 2, 3, 4, 6}
```

我们也可以使用稍后介绍的`map`函数以更函数式的方式表达：

```
In [159]: set(map(len, strings))
Out[159]: {1, 2, 3, 4, 6}
```

作为一个简单的字典推导式示例，我们可以创建一个查找映射，将这些字符串映射到它们在列表中的位置：

```
In [160]: loc_mapping = {val : index for index, val in enumerate(strings)}

In [161]: loc_mapping
Out[161]: {'a': 0, 'as': 1, 'bat': 2, 'car': 3, 'dove': 4, 'python': 5}
```

### 嵌套列表推导式

假设我们有一个包含一些英文和西班牙文名字的列表的列表：

```
In [162]: all_data = [['John', 'Emily', 'Michael', 'Mary', 'Steven'],
   .....:             ['Maria', 'Juan', 'Javier', 'Natalia', 'Pilar']]
```

假设我们想要获取一个包含所有名字中包含两个或更多`a`的单个列表。我们当然可以用一个简单的`for`循环来完成：

```
for names in all_data:
    enough_as = [name for name in names if name.count('a') >= 2]
    names_of_interest.extend(enough_as)
```

实际上，你可以将整个操作包装在一个*嵌套列表推导式*中，它看起来像这样：

```
In [164]: result = [name for names in all_data for name in names
   .....:           if name.count('a') >= 2]

In [165]: result
Out[165]: ['Maria', 'Natalia']
```

起初，嵌套列表推导式有点难以理解。列表推导式的`for`部分按照嵌套的顺序排列，任何过滤条件都像以前一样放在最后。这是另一个示例，我们将一个整数元组列表“扁平化”为一个简单的整数列表：

```
In [166]: some_tuples = [(1, 2, 3), (4, 5, 6), (7, 8, 9)]

In [167]: flattened = [x for tup in some_tuples for x in tup]

In [168]: flattened
Out[168]: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

请记住，如果你编写嵌套的`for`循环而不是列表推导式，`for`表达式的顺序将是相同的：

```
flattened = []

for tup in some_tuples:
    for x in tup:
        flattened.append(x)
```

你可以有任意多层的嵌套，尽管如果你有超过两层或三层的嵌套，你可能应该开始质疑这从代码可读性的角度来看是否有意义。重要的是要区分刚刚显示的语法与列表推导式内部的列表推导式，后者也是完全有效的：

```
In [170]: [[x for x in tup] for tup in some_tuples]
Out[170]: [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
```

这会产生一个列表的列表，而不是所有内部元素的扁平化列表。

## 3.2 函数

函数是 Python 中代码组织和重用的主要且最重要的方法。根据经验，如果你预计需要重复相同或非常相似的代码超过一次，那么编写一个可重用的函数可能是值得的。函数还可以通过给一组 Python 语句命名来帮助使你的代码更具可读性。

函数使用`def`关键字声明。函数包含一个代码块，可选择性地使用`return`关键字：

```
def my_function(x, y, z=1.5):
    if z > 1:
        return z * (x + y)
    else:
        return z / (x + y)
```

当遇到带有`return`的行时，`return`之后的值或表达式被发送到调用该函数的上下文，例如：

```
In [172]: my_function(1, 2)
Out[172]: 4.5

In [173]: result = my_function(1, 2)

In [174]: result
Out[174]: 4.5
```

拥有多个`return`语句没有问题。如果 Python 到达函数末尾而没有遇到`return`语句，则会自动返回`None`。例如：

```
In [175]: def function_without_return(x):
   .....:     print(x)

In [176]: result = function_without_return('hello!')
hello!

In [177]: print(result)
None
```

每个函数可以有*位置*参数和*关键字*参数。关键字参数最常用于指定默认值或可选参数。在前面的函数中，`x`和`y`是位置参数，而`z`是关键字参数。这意味着该函数可以通过以下任何一种方式调用：

```
In [178]: my_function(5, 6, z=0.7)
Out[178]: 0.06363636363636363

In [179]: my_function(3.14, 7, 3.5)
Out[179]: 35.49

In [180]: my_function(10, 20)
Out[180]: 45.0
```

函数参数的主要限制是关键字参数*必须*跟在位置参数（如果有）之后。你可以按任何顺序指定关键字参数；这使你不必记住函数参数指定的顺序，而只需记住它们的名称。

**注意**

也可以使用关键字来传递位置参数。在前面的示例中，我们也可以这样写：

```
my_function(x=5, y=6, z=7)
my_function(y=6, x=5, z=7)
```

在某些情况下，这有助于提高可读性。

## 命名空间、作用域和局部函数



函数可以访问函数内部创建的变量，也可以访问更高作用域（甚至是*全局*作用域）中的变量。在 Python 中，描述变量作用域的另一个更具描述性的名称是*命名空间*。在函数内赋值的任何变量默认都分配给局部命名空间。局部命名空间在函数被调用时创建，并立即由函数的参数填充。函数执行完毕后，局部命名空间即被销毁（有一些例外情况不在本章讨论范围内）。考虑以下函数：

```python
def func():
    a = []
    for i in range(5):
        a.append(i)
```

当调用`func()`时，会创建一个空列表`a`，添加五个元素，然后在函数退出时`a`被销毁。假设我们改为如下声明`a`：

```python
a = []
def func():
    for i in range(5):
        a.append(i)
```

每次调用`func`都会修改列表`a`：

```python
In [182]: func()

In [183]: a
Out[183]: [0, 1, 2, 3, 4]

In [184]: func()

In [185]: a
Out[185]: [0, 1, 2, 3, 4, 0, 1, 2, 3, 4]
```

在函数作用域之外赋值变量是可能的，但这些变量必须使用`global`或`nonlocal`关键字显式声明：

```python
In [186]: a = None

In [187]: def bind_a_variable():
   .....:     global a
   .....:     a = []
   .....: bind_a_variable()
   .....:

In [188]: print(a)
[]
```

`nonlocal`允许函数修改在更高层级作用域（非全局作用域）中定义的变量。由于其用法有些深奥（我在本书中从未使用过），我建议您参考 Python 文档以了解更多相关信息。

###### 注意

我通常不鼓励使用`global`关键字。通常，全局变量用于在系统中存储某种状态。如果您发现自己使用了大量的全局变量，这可能表明需要面向对象编程（使用类）。

## 返回多个值

当我最初从 Java 和 C++转向 Python 编程时，我最喜欢的功能之一就是能够用简单的语法从函数返回多个值。以下是一个示例：

```python
def f():
    a = 5
    b = 6
    c = 7
    return a, b, c

a, b, c = f()
```

在数据分析和其他科学应用中，您可能会经常这样做。这里发生的情况是，函数实际上只返回*一个*对象，一个元组，然后该元组被解包到结果变量中。在前面的例子中，我们也可以这样做：

```python
return_value = f()
```

在这种情况下，`return_value`将是一个包含三个返回变量的 3 元组。与之前返回多个值相比，一个可能更吸引人的替代方法是返回一个字典：

```python
def f():
    a = 5
    b = 6
    c = 7
    return {'a' : a, 'b' : b, 'c' : c}
```

这种替代技术可能很有用，具体取决于您想要实现的目标。

## 函数是对象

由于 Python 函数是对象，许多在其他语言中难以实现的构造可以轻松表达。假设我们正在进行一些数据清理，需要对以下字符串列表应用一系列转换：

```python
In [189]: states = ['   Alabama ', 'Georgia!', 'Georgia', 'georgia', 'FlOrIda',
   .....:           'south   carolina##', 'West virginia?']
```

任何处理过用户提交的调查数据的人都见过这样混乱的结果。需要做很多事情才能使这个字符串列表统一并准备好进行分析：去除空白、删除标点符号以及标准化大小写。一种方法是使用内置字符串方法以及`re`标准库模块进行正则表达式操作：

```python
import re

def clean_strings(strings):
    result = []
    for value in strings:
        value = value.strip()
        value = re.sub('[!#?]', '', value)
        value = value.title()
        result.append(value)
    return result
```

结果如下所示：

```python
In [191]: clean_strings(states)
Out[191]: 
['Alabama',
 'Georgia',
 'Georgia',
 'Georgia',
 'Florida',
 'South   Carolina',
 'West Virginia']
```

您可能会发现另一种有用的方法是创建一个操作列表，应用于特定的字符串集合：

```python
def remove_punctuation(value):
    return re.sub('[!#?]', '', value)

clean_ops = [str.strip, remove_punctuation, str.title]

def clean_strings(strings, ops):
    result = []
    for value in strings:
        for func in ops:
            value = func(value)
        result.append(value)
    return result
```

然后我们得到以下结果：

```python
In [193]: clean_strings(states, clean_ops)
Out[193]: 
['Alabama',
 'Georgia',
 'Georgia',
 'Georgia',
 'Florida',
 'South   Carolina',
 'West Virginia']
```

这种更*函数式*的模式使您能够轻松地在非常高的层次上修改字符串的转换方式。`clean_strings`函数现在也更具可重用性和通用性。

您可以将函数作为参数传递给其他函数，例如内置的`map`函数，它将一个函数应用于某种序列：

```python
In [194]: for x in map(remove_punctuation, states):
   .....:     print(x)
Alabama 
Georgia
Georgia
georgia
FlOrIda
south   carolina
West virginia
```

## 匿名（Lambda）函数

Python 支持所谓的*匿名*或*lambda*函数，这是一种编写由单个语句组成的函数的方式，其结果就是返回值。它们使用`lambda`关键字定义，除了“我们正在声明一个匿名函数”之外没有其他含义：

```python
def short_function(x):
    return x * 2

equiv_anon = lambda x: x * 2
``

在本书的其余部分，我通常将这些称为 lambda 函数。它们在数据分析中特别方便，因为正如您将看到的，有许多情况下数据转换函数会将函数作为参数。传递 lambda 函数通常比编写完整的函数声明甚至将 lambda 函数赋值给局部变量更少输入（也更清晰）。例如，考虑这个简单的例子：

```python
def apply_to_list(some_list, f):
    return [f(x) for x in some_list]

ints = [4, 0, 1, 5, 6]
apply_to_list(ints, lambda x: x * 2)
```

您也可以写成`[x * 2 for x in ints]`，但在这里我们能够简洁地将自定义操作符传递给`apply_to_list`函数。

再举一个例子，假设您想根据每个字符串中不同字母的数量对字符串集合进行排序：

```python
In [195]: strings = ['foo', 'card', 'bar', 'aaaa', 'abab']
```

这里我们可以将 lambda 函数传递给列表的`sort`方法：

```python
In [196]: strings.sort(key=lambda x: len(set(list(x))))

In [197]: strings
Out[197]: ['aaaa', 'foo', 'abab', 'bar', 'card']
```

###### 注意

lambda 函数被称为匿名函数的一个原因是，与使用`def`关键字声明的函数不同，函数对象本身从未被赋予显式的`__name__`属性。

## 柯里化：部分参数应用

*柯里化*是计算机科学术语（以数学家 Haskell Curry 命名），指的是通过*部分参数应用*从现有函数派生新函数。例如，假设我们有一个简单的函数，将两个数字相加：

```python
def add_numbers(x, y):
    return x + y
```

使用这个函数，我们可以派生一个单变量函数`add_five`，它将 5 加到其参数上：

```python
add_five = lambda y: add_numbers(5, y)
```

`add_numbers`的第二个参数被称为*柯里化*。这里没有什么特别花哨的，因为我们所做的只是定义一个调用现有函数的新函数。内置的`functools`模块可以使用`partial`函数简化此过程：

```python
from functools import partial
add_five = partial(add_numbers, 5)
```

## 生成器



# 迭代器与生成器

拥有一种一致的方式来遍历序列（如列表中的对象或文件中的行）是 Python 的一个重要特性。这通过*迭代器协议*实现，它是一种使对象可迭代的通用方式。例如，遍历一个字典会得到字典的键：

```
In [198]: some_dict = {'a': 1, 'b': 2, 'c': 3}

In [199]: for key in some_dict:
   .....:     print(key)
a
b
c
```

当你编写`for key in some_dict`时，Python 解释器首先尝试从`some_dict`创建一个迭代器：

```
In [200]: dict_iterator = iter(some_dict)

In [201]: dict_iterator
Out[201]: <dict_keyiterator at 0x7fd550fe0090>
```

迭代器是任何在`for`循环等上下文中使用时，会向 Python 解释器生成对象的对象。大多数期望列表或类列表对象的方法也会接受任何可迭代对象。这包括内置方法如`min`、`max`和`sum`，以及类型构造函数如`list`和`tuple`：

```
In [202]: list(dict_iterator)
Out[202]: ['a', 'b', 'c']
```

*生成器*是一种便捷的方式，类似于编写普通函数，用于构建新的可迭代对象。普通函数一次执行并返回一个结果，而生成器则惰性地返回一系列多个结果，在每次返回后暂停，直到请求下一个结果。要创建生成器，请在函数中使用`yield`关键字代替`return`：

```
def squares(n=10):
    print('Generating squares from 1 to {0}'.format(n ** 2))
    for i in range(1, n + 1):
        yield i ** 2
```

当你实际调用生成器时，不会立即执行任何代码：

```
In [204]: gen = squares()

In [205]: gen
Out[205]: <generator object squares at 0x7fd550fdbcf0>
```

直到你从生成器请求元素时，它才开始执行其代码：

```
In [206]: for x in gen:
   .....:     print(x, end=' ')
Generating squares from 1 to 100
1 4 9 16 25 36 49 64 81 100
```

## 生成器表达式

创建生成器的另一种方式是使用*生成器表达式*。这是列表、字典和集合推导式的生成器类比。要创建一个，将原本是列表推导式的内容放在圆括号内，而不是方括号内：

```
In [207]: gen = (x ** 2 for x in range(100))

In [208]: gen
Out[208]: <generator object <genexpr> at 0x7fd550fdb900>
```

这等同于以下更冗长的生成器：

```
def _make_gen():
    for x in range(100):
        yield x ** 2
gen = _make_gen()
```

在某些情况下，生成器表达式可以代替列表推导式作为函数参数：

```
In [209]: sum(x ** 2 for x in range(100))
Out[209]: 328350

In [210]: dict((i, i **2) for i in range(5))
Out[210]: {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

根据推导式表达式产生的元素数量，生成器版本有时可以显著更快。

## itertools 模块

标准库`itertools`模块包含许多常见数据算法的生成器集合。例如，`groupby`接受任何序列和一个函数，按函数的返回值对序列中的连续元素进行分组。以下是一个示例：

```
In [211]: import itertools

In [212]: first_letter = lambda x: x[0]

In [213]: names = ['Alan', 'Adam', 'Wes', 'Will', 'Albert', 'Steven']

In [214]: for letter, names in itertools.groupby(names, first_letter):
   .....:     print(letter, list(names)) # names is a generator
A ['Alan', 'Adam']
W ['Wes', 'Will']
A ['Albert']
S ['Steven']
```

有关其他一些我经常发现有用的`itertools`函数列表，请参见表 3-2。你可能想查看[官方 Python 文档](https://docs.python.org/3/library/itertools.html)以了解更多关于这个有用的内置实用模块的信息。

表 3-2\. 一些有用的 itertools 函数

| 函数 | 描述 |
| --- | --- |
| `combinations(iterable, k)` | 生成可迭代对象中所有可能的`k`元组序列，忽略顺序且不重复（另见配套函数`combinations_with_replacement`） |
| `permutations(iterable, k)` | 生成可迭代对象中所有可能的`k`元组序列，考虑顺序 |
| `groupby(iterable[, keyfunc])` | 为每个唯一键生成`(key, sub-iterator)` |
| `product(*iterables, repeat=1)` | 生成输入可迭代对象的笛卡尔积作为元组，类似于嵌套`for`循环 |

## 错误与异常处理

优雅地处理 Python 错误或*异常*是构建健壮程序的重要组成部分。在数据分析应用中，许多函数仅适用于特定类型的输入。例如，Python 的`float`函数能够将字符串转换为浮点数，但在输入不当时会引发`ValueError`：

```
In [215]: float('1.2345')
Out[215]: 1.2345

In [216]: float('something')
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-216-2649e4ade0e6> in <module>
----> 1 float('something')
ValueError: could not convert string to float: 'something'
```

假设我们想要一个优雅失败的`float`版本，返回输入参数。我们可以通过编写一个函数来实现，该函数将对`float`的调用放在`try`/`except`块中：

```
def attempt_float(x):
    try:
        return float(x)
    except:
        return x
```

只有当`float(x)`引发异常时，才会执行`except`部分的代码：

```
In [218]: attempt_float('1.2345')
Out[218]: 1.2345

In [219]: attempt_float('something')
Out[219]: 'something'
```

你可能注意到`float`可以引发除`ValueError`之外的异常：

```
In [220]: float((1, 2))
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-220-82f777b0e564> in <module>
----> 1 float((1, 2))
TypeError: float() argument must be a string or a number, not 'tuple'
```

你可能只想抑制`ValueError`，因为`TypeError`（输入不是字符串或数值）可能表示程序中的一个合法错误。为此，在`except`后写上异常类型：

```
def attempt_float(x):
    try:
        return float(x)
    except ValueError:
        return x
```

然后我们有：

```
In [222]: attempt_float((1, 2))
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-222-8b0026e9e6b7> in <module>
----> 1 attempt_float((1, 2))
<ipython-input-221-6209ddecd2b5> in attempt_float(x)
      1 def attempt_float(x):
      2     try:
----> 3         return float(x)
      4     except ValueError:
      5         return x
TypeError: float() argument must be a string or a number, not 'tuple'
```

你可以通过编写异常类型的元组来捕获多种异常类型（需要圆括号）：

```
def attempt_float(x):
    try:
        return float(x)
    except (TypeError, ValueError):
        return x
```

在某些情况下，你可能不想抑制异常，但希望无论`try`块中的代码是否成功，都执行一些代码。为此，使用`finally`：

```
f = open(path, 'w')

try:
    write_to_file(f)
finally:
    f.close()
```

这里，文件句柄`f`将*始终*被关闭。类似地，你可以使用`else`让代码仅在`try:`块成功时执行：

```
f = open(path, 'w')

try:
    write_to_file(f)
except:
    print('Failed')
else:
    print('Succeeded')
finally:
    f.close()
```

## IPython 中的异常



如果在使用 `%run` 运行脚本或执行任何语句时引发异常，IPython 默认会打印完整的调用堆栈跟踪（traceback），并在堆栈的每个位置显示几行上下文：

```
In [10]: %run examples/ipython_bug.py
---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
/home/wesm/code/pydata-book/examples/ipython_bug.py in <module>()
     13     throws_an_exception()
     14
---> 15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in calling_things()
     11 def calling_things():
     12     works_fine()
---> 13     throws_an_exception()
     14
     15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in throws_an_exception()
      7     a = 5
      8     b = 6
----> 9     assert(a + b == 10)
     10
     11 def calling_things():

AssertionError:
```

拥有额外的上下文信息本身就是一个相对于标准 Python 解释器（它不提供任何额外上下文）的巨大优势。你可以使用 `%xmode` 魔术命令来控制显示的上下文量，从 `Plain`（与标准 Python 解释器相同）到 `Verbose`（它会内联显示函数参数值等更多信息）。正如你将在附录 B 中看到的，你可以在错误发生后*进入堆栈*（使用 `%debug` 或 `%pdb` 魔术命令）进行交互式事后调试。

# 3.3 文件与操作系统

本书大部分内容使用像 `pandas.read_csv` 这样的高级工具从磁盘读取数据文件到 Python 数据结构中。然而，理解如何在 Python 中处理文件的基础知识很重要。幸运的是，这相对简单，这也是 Python 在文本和文件处理方面如此受欢迎的原因之一。

要打开一个文件进行读取或写入，可以使用内置的 `open` 函数，并传入相对或绝对文件路径：

```
In [224]: path = 'examples/segismundo.txt'

In [225]: f = open(path)
```

默认情况下，文件以只读模式 `'r'` 打开。然后我们可以像处理列表一样处理文件句柄 `f`，并像这样迭代其行：

```
for line in f:
    pass
```

从文件中读取的行会保留行尾（EOL）标记，因此你经常会看到像这样的代码来获取文件中不含行尾标记的行列表：

```
In [226]: lines = [x.rstrip() for x in open(path)]

In [227]: lines
Out[227]: 
['Sueña el rico en su riqueza,',
 'que más cuidados le ofrece;',
 '',
 'sueña el pobre que padece',
 'su miseria y su pobreza;',
 '',
 'sueña el que a medrar empieza,',
 'sueña el que afana y pretende,',
 'sueña el que agravia y ofende;',
 '',
 'y en el mundo, en conclusión,',
 'todos sueñan lo que son,',
 'aunque ninguno lo entiende.',
 '']
```

当你使用 `open` 创建文件对象时，建议在使用完毕后关闭文件。关闭文件会将其资源释放回操作系统：

```
In [228]: f.close()
```

使清理已打开文件更容易的方法之一是使用 `with` 语句：

```
In [229]: with open(path) as f:
   .....:     lines = [x.rstrip() for x in f]
```

这将在退出 `with` 块时自动关闭文件 `f`。未能确保文件关闭在许多小程序或脚本中不会引起问题，但在需要与大量文件交互的程序中可能会成为问题。

如果我们输入了 `f = open(path, 'w')`，则会在 *examples/segismundo.txt* 处创建一个*新文件*（小心！），覆盖该位置的任何现有文件。还有 `'x'` 文件模式，它创建一个可写文件，但如果文件路径已存在则会失败。有关所有有效文件读/写模式的列表，请参见表 3-3。

对于可读文件，一些最常用的方法是 `read`、`seek` 和 `tell`。`read` 从文件中返回一定数量的字符。什么构成一个“字符”由文件的编码（例如 UTF-8）决定，或者如果文件以二进制模式打开，则就是原始字节：

```
In [230]: f = open(path)

In [231]: f.read(10)
Out[231]: 'Sueña el r'

In [232]: f2 = open(path, 'rb')  # Binary mode

In [233]: f2.read(10)
Out[233]: b'Sue\xc3\xb1a el '
```

`read` 方法会将文件句柄的位置向前移动读取的字节数。`tell` 给出你当前位置：

```
In [234]: f.tell()
Out[234]: 11

In [235]: f2.tell()
Out[235]: 10
```

尽管我们从文件中读取了 10 个字符，但位置是 11，因为使用默认编码解码 10 个字符需要那么多字节。你可以在 `sys` 模块中检查默认编码：

```
In [236]: import sys

In [237]: sys.getdefaultencoding()
Out[237]: 'utf-8'
```

`seek` 将文件位置更改为文件中指示的字节位置：

```
In [238]: f.seek(3)
Out[238]: 3

In [239]: f.read(1)
Out[239]: 'ñ'
```

最后，我们记得关闭文件：

```
In [240]: f.close()

In [241]: f2.close()
```

表 3-3. Python 文件模式

| 模式 | 描述 |
| --- | --- |
| `r` | 只读模式 |
| `w` | 只写模式；创建一个新文件（会擦除同名文件的数据） |
| `x` | 只写模式；创建一个新文件，但如果文件路径已存在则失败 |
| `a` | 追加到现有文件（如果文件不存在则创建） |
| `r+` | 读写模式 |
| `b` | 二进制文件的附加模式（即 `'rb'` 或 `'wb'`） |
| `t` | 文件的文本模式（自动将字节解码为 Unicode）。如果未指定，这是默认模式。将 `t` 添加到其他模式以使用此模式（即 `'rt'` 或 `'xt'`） |

要将文本写入文件，你可以使用文件的 `write` 或 `writelines` 方法。例如，我们可以创建一个没有空行的 *examples/segismundo.txt* 版本，如下所示：

```
In [242]: path
Out[242]: 'examples/segismundo.txt'

In [243]: with open('tmp.txt', 'w') as handle:
   .....:     handle.writelines(x for x in open(path) if len(x) > 1)

In [244]: with open('tmp.txt') as f:
   .....:     lines = f.readlines()

In [245]: lines
Out[245]: 
['Sueña el rico en su riqueza,\n',
 'que más cuidados le ofrece;\n',
 'sueña el pobre que padece\n',
 'su miseria y su pobreza;\n',
 'sueña el que a medrar empieza,\n',
 'sueña el que afana y pretende,\n',
 'sueña el que agravia y ofende;\n',
 'y en el mundo, en conclusión,\n',
 'todos sueñan lo que son,\n',
 'aunque ninguno lo entiende.\n']
```

有关许多最常用文件方法的列表，请参见表 3-4。

表 3-4. 重要的 Python 文件方法或属性

| 方法 | 描述 |
| --- | --- |
| `read([size])` | 以字符串形式返回文件数据，可选的 `size` 参数表示要读取的字节数 |
| `readable()` | 如果文件支持 `read` 操作则返回 `True` |
| `readlines([size])` | 返回文件中的行列表，可选的 `size` 参数 |
| `write(str)` | 将传入的字符串写入文件 |
| `writable()` | 如果文件支持 `write` 操作则返回 `True` |
| `writelines(strings)` | 将传入的字符串序列写入文件 |
| `close()` | 关闭句柄 |
| `flush()` | 将内部 I/O 缓冲区刷新到磁盘 |
| `seek(pos)` | 移动到指示的文件位置（整数） |
| `seekable()` | 如果文件对象支持寻址（即随机访问）则返回 `True`（某些类文件对象不支持） |
| `tell()` | 以整数形式返回当前文件位置 |
| `closed` | 如果文件已关闭则为 `True` |
| `encoding` | 用于将文件中的字节解释为 Unicode 的编码（通常是 UTF-8） |

## 文件中的字节与 Unicode



Python 文件（无论可读还是可写）的默认行为是*文本模式*，这意味着你打算处理 Python 字符串（即 Unicode）。这与*二进制模式*形成对比，后者可以通过在文件模式后添加`b`来获得。回顾上一节中包含非 ASCII 字符（UTF-8 编码）的文件，我们有：

```
In [248]: with open(path) as f:
   .....:     chars = f.read(10)

In [249]: chars
Out[249]: 'Sueña el r'
```

UTF-8 是一种变长 Unicode 编码，因此当我请求文件中的一定数量的字符时，Python 会从文件中读取足够的字节（可能少至 10 字节，多至 40 字节）来解码那么多字符。如果我改为以`'rb'`模式打开文件，`read`会请求精确数量的字节：

```
In [250]: with open(path, 'rb') as f:
   .....:     data = f.read(10)

In [251]: data
Out[251]: b'Sue\xc3\xb1a el '
```

根据文本编码，你可能能够自己将字节解码为`str`对象，但前提是每个编码的 Unicode 字符都是完整形成的：

```
In [252]: data.decode('utf8')
Out[252]: 'Sueña el '

In [253]: data[:4].decode('utf8')
---------------------------------------------------------------------------
UnicodeDecodeError                        Traceback (most recent call last)
<ipython-input-253-0ad9ad6a11bd> in <module>
----> 1 data[:4].decode('utf8')
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xc3 in position 3: unexpected end of data
```

文本模式结合`open`的`encoding`选项，提供了一种从一种 Unicode 编码转换到另一种的便捷方式：

```
In [254]: sink_path = 'sink.txt'

In [255]: with open(path) as source:
   .....:     with open(sink_path, 'xt', encoding='iso-8859-1') as sink:
   .....:         sink.write(source.read())

In [256]: with open(sink_path, encoding='iso-8859-1') as f:
   .....:     print(f.read(10))
Sueña el r
```

注意，当以二进制模式以外的任何模式打开文件时使用`seek`。如果文件位置落在定义 Unicode 字符的字节中间，那么后续的读取将导致错误：

```
In [258]: f = open(path)

In [259]: f.read(5)
Out[259]: 'Sueña'

In [260]: f.seek(4)
Out[260]: 4

In [261]: f.read(1)
---------------------------------------------------------------------------
UnicodeDecodeError                        Traceback (most recent call last)
<ipython-input-261-5a354f952aa4> in <module>
----> 1 f.read(1)
/miniconda/envs/book-env/lib/python3.8/codecs.py in decode(self, input, final)
    320         # decode input (taking the buffer into account)
    321         data = self.buffer + input
--> 322         (result, consumed) = self._buffer_decode(data, self.errors, final)
    323         # keep undecoded input until the next call
    324         self.buffer = data[consumed:]
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xb1 in position 0: invalid start byte

In [262]: f.close()
```

如果你发现自己经常对非 ASCII 文本数据进行数据分析，掌握 Python 的 Unicode 功能将证明非常有价值。更多信息请参阅[Python 的在线文档](https://docs.python.org/)。

## 3.4 结论

在掌握了 Python 环境和语言的一些基础知识之后，现在是时候继续学习 NumPy 和 Python 中的面向数组计算了。

# 第 4 章 NumPy 基础：数组与向量化计算

NumPy，即 Numerical Python 的缩写，是 Python 中最重要的数值计算基础包之一。许多提供科学计算功能的计算包都使用 NumPy 的数组对象作为数据交换的标准接口*通用语言*。

以下是你将在 NumPy 中找到的一些内容：

*   `ndarray`，一个高效的多维数组，提供快速的面向数组的算术运算和灵活的*广播*能力。

*   用于对整个数据数组进行快速操作的数学函数，无需编写循环。

*   用于将数组数据读写到磁盘以及处理内存映射文件的工具。

*   线性代数、随机数生成和傅里叶变换功能。

*   用于将 NumPy 与用 C、C++或 FORTRAN 编写的库连接的 C API。

由于 NumPy 提供了全面且文档完善的 C API，因此可以轻松地将数据传递给用低级语言编写的外部库，也可以让外部库将数据作为 NumPy 数组返回给 Python。这一特性使得 Python 成为包装遗留 C、C++或 Fortran 代码库并为其提供动态且易于使用的接口的首选语言。

虽然 NumPy 本身不提供建模或科学计算功能，但理解 NumPy 数组和面向数组计算将帮助你更有效地使用具有数组计算语义的工具，如 pandas。由于 NumPy 是一个庞大的主题，我将在后面更深入地介绍许多高级 NumPy 功能，如广播（参见附录 A）。其中许多高级功能对于阅读本书其余部分并非必需，但它们可能在你深入 Python 科学计算时对你有所帮助。

对于大多数数据分析应用，我将重点关注的主要功能领域是：

*   用于数据整理和清洗、子集化和过滤、转换以及任何其他类型计算的快速基于数组的操作

*   常见的数组算法，如排序、唯一值和集合操作

*   高效的描述性统计和数据聚合/汇总

*   用于合并和连接异构数据集的数据对齐和关系数据操作

*   将条件逻辑表示为数组表达式，而不是使用`if-elif-else`分支的循环

*   分组数据操作（聚合、转换、函数应用）

虽然 NumPy 为通用数值数据处理提供了计算基础，但许多读者会希望将 pandas 作为大多数统计或分析的基础，尤其是在表格数据方面。pandas 还提供了一些更特定领域的功能，如时间序列操作，这些在 NumPy 中并不存在。

### 注意

Python 中的面向数组计算可以追溯到 1995 年，当时 Jim Hugunin 创建了 Numeric 库。在接下来的 10 年里，许多科学编程社区开始在 Python 中进行数组编程，但在 2000 年代初期，库生态系统变得支离破碎。2005 年，Travis Oliphant 能够将当时的 Numeric 和 Numarray 项目整合成 NumPy 项目，将社区团结在一个单一的数组计算框架周围。

NumPy 在 Python 数值计算中如此重要的原因之一是它专为处理大型数据数组的效率而设计。这有以下几个原因：

*   NumPy 在内部将数据存储在连续的内存块中，独立于其他内置 Python 对象。NumPy 用 C 语言编写的算法库可以操作这块内存，无需任何类型检查或其他开销。NumPy 数组也比内置 Python 序列使用更少的内存。

*   NumPy 操作对整个数组执行复杂计算，无需 Python `for`循环，这对于大型序列来说可能很慢。NumPy 比常规 Python 代码更快，因为其基于 C 的算法避免了常规解释型 Python 代码中存在的开销。

为了让你了解性能差异，考虑一个包含一百万个整数的 NumPy 数组和一个等效的 Python 列表：

```
In [7]: import numpy as np

In [8]: my_arr = np.arange(1000000)

In [9]: my_list = list(range(1000000))
```

现在让我们将每个序列乘以 2：



```
In [10]: %time for _ in range(10): my_arr2 = my_arr * 2
CPU times: user 13.5 ms, sys: 3.84 ms, total: 17.3 ms
Wall time: 16.7 ms

In [11]: %time for _ in range(10): my_list2 = [x * 2 for x in my_list]
CPU times: user 406 ms, sys: 101 ms, total: 507 ms
Wall time: 507 ms
```

基于 NumPy 的算法通常比纯 Python 对应算法快 10 到 100 倍（甚至更多），并且使用的内存显著更少。

# 4.1 NumPy ndarray：多维数组对象

NumPy 的一个关键特性是其 N 维数组对象，即`ndarray`，它是 Python 中用于大型数据集的快速、灵活的容器。数组使你能够使用与标量元素之间等效操作类似的语法，对整个数据块执行数学操作。

为了让你初步了解 NumPy 如何使用与内置 Python 对象上的标量值类似的语法进行批量计算，我首先导入 NumPy 并生成一个小型随机数据数组：

```
In [12]: import numpy as np

# Generate some random data
In [13]: data = np.random.randn(2, 3)

In [14]: data
Out[14]: 
array([[-0.2047,  0.4789, -0.5194],
       [-0.5557,  1.9658,  1.3934]])
```

然后我用`data`编写数学运算：

```
In [15]: data * 10
Out[15]: 
array([[-2.0471,  4.7894, -5.1944],
       [-5.5573, 19.6578, 13.9341]])

In [16]: data + data
Out[16]: 
array([[-0.4094,  0.9579, -1.0389],
       [-1.1115,  3.9316,  2.7868]])
```

在第一个例子中，所有元素都乘以了 10。在第二个例子中，数组中每个“单元格”中的对应值彼此相加。

###### 注意

在本章和全书中，我使用标准的 NumPy 约定，始终使用`import numpy as np`。当然，你可以在代码中使用`from numpy import *`以避免编写`np.`，但我建议不要养成这个习惯。`numpy`命名空间很大，包含许多与内置 Python 函数（如`min`和`max`）名称冲突的函数。

`ndarray`是用于同质数据的通用多维容器；也就是说，所有元素必须是相同类型。每个数组都有一个`shape`，一个表示每个维度大小的元组，以及一个`dtype`，一个描述数组*数据类型*的对象：

```
In [17]: data.shape
Out[17]: (2, 3)

In [18]: data.dtype
Out[18]: dtype('float64')
```

本章将向你介绍使用 NumPy 数组的基础知识，这应该足以让你跟上本书的其余部分。虽然对于许多数据分析应用来说，深入理解 NumPy 并非必需，但精通面向数组的编程和思维是成为 Python 科学大师的关键一步。

###### 注意

当你在本书文本中看到“array”、“NumPy array”或“ndarray”时，在大多数情况下它们都指的是`ndarray`对象。

## 创建 ndarray

创建数组最简单的方法是使用`array`函数。它接受任何类似序列的对象（包括其他数组）并生成一个新的 NumPy 数组，其中包含传递的数据。例如，列表是转换的一个好候选：

```
In [19]: data1 = [6, 7.5, 8, 0, 1]

In [20]: arr1 = np.array(data1)

In [21]: arr1
Out[21]: array([6\. , 7.5, 8\. , 0\. , 1\. ])
```

嵌套序列，如等长列表的列表，将被转换为多维数组：

```
In [22]: data2 = [[1, 2, 3, 4], [5, 6, 7, 8]]

In [23]: arr2 = np.array(data2)

In [24]: arr2
Out[24]: 
array([[1, 2, 3, 4],
       [5, 6, 7, 8]])
```

由于`data2`是列表的列表，NumPy 数组`arr2`有两个维度，其形状从数据中推断出来。我们可以通过检查`ndim`和`shape`属性来确认这一点：

```
In [25]: arr2.ndim
Out[25]: 2

In [26]: arr2.shape
Out[26]: (2, 4)
```

除非明确指定（稍后会详细介绍），`np.array`会尝试为它创建的数组推断一个合适的数据类型。数据类型存储在一个特殊的`dtype`元数据对象中；例如，在前面的两个例子中，我们有：

```
In [27]: arr1.dtype
Out[27]: dtype('float64')

In [28]: arr2.dtype
Out[28]: dtype('int64')
```

除了`np.array`，还有许多其他函数用于创建新数组。例如，`zeros`和`ones`分别创建给定长度或形状的全 0 或全 1 数组。`empty`创建一个数组，但不将其值初始化为任何特定值。要使用这些方法创建更高维的数组，请为形状传递一个元组：

```
In [29]: np.zeros(10)
Out[29]: array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0.])

In [30]: np.zeros((3, 6))
Out[30]: 
array([[0., 0., 0., 0., 0., 0.],
       [0., 0., 0., 0., 0., 0.],
       [0., 0., 0., 0., 0., 0.]])

In [31]: np.empty((2, 3, 2))
Out[31]: 
array([[[0., 0.],
        [0., 0.],
        [0., 0.]],
       [[0., 0.],
        [0., 0.],
        [0., 0.]]])
```

###### 警告

不要假设`np.empty`会返回一个全零数组。此函数返回未初始化的内存，因此可能包含非零的“垃圾”值。

`arange`是内置 Python `range`函数的数组版本：

```
In [32]: np.arange(15)
Out[32]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14])
```

有关标准数组创建函数的简短列表，请参见表 4-1。由于 NumPy 专注于数值计算，如果未指定数据类型，在许多情况下将是`float64`（浮点数）。

表 4-1\. 一些重要的 NumPy 数组创建函数

| 函数 | 描述 |
| --- | --- |
| `array` | 将输入数据（列表、元组、数组或其他序列类型）转换为`ndarray`，通过推断`dtype`或显式指定`dtype`；默认情况下复制输入数据 |
| `asarray` | 将输入转换为`ndarray`，但如果输入已经是`ndarray`则不复制 |
| `arange` | 类似于内置`range`，但返回`ndarray`而不是列表 |
| `ones, ones_like` | 生成给定形状和`dtype`的全 1 数组；`ones_like`接受另一个数组并生成相同形状和`dtype`的全 1 数组 |
| `zeros, zeros_like` | 类似于`ones`和`ones_like`，但生成全 0 数组 |
| `empty, empty_like` | 通过分配新内存创建新数组，但不像`ones`和`zeros`那样填充任何值 |
| `full, full_like` | 生成给定形状和`dtype`的数组，所有值设置为指定的“填充值”；`full_like`接受另一个数组并生成相同形状和`dtype`的填充数组 |
| `eye, identity` | 创建一个 N × N 的单位矩阵（对角线上为 1，其他位置为 0） |

## ndarray 的数据类型

*数据类型*或`dtype`是一个特殊对象，包含`ndarray`将一块内存解释为特定类型数据所需的信息（或*元数据*，关于数据的数据）：

```
In [33]: arr1 = np.array([1, 2, 3], dtype=np.float64)

In [34]: arr2 = np.array([1, 2, 3], dtype=np.int32)

In [35]: arr1.dtype
Out[35]: dtype('float64')

In [36]: arr2.dtype
Out[36]: dtype('int32')
```

`dtype`是 NumPy 与来自其他系统的数据交互的灵活性的来源。在大多数情况下，它们提供直接映射到底层磁盘或内存表示，这使得将二进制数据流读写到磁盘以及连接到用 C 或 Fortran 等低级语言编写的代码成为可能。数值`dtype`的命名方式相同：一个类型名称，如`float`或`int`，后跟一个数字，表示每个元素的位数。标准双精度浮点值（Python `float`对象底层使用的）占用 8 字节或 64 位。因此，这种类型在 NumPy 中被称为`float64`。有关 NumPy 支持的数据类型的完整列表，请参见表 4-2。

###### 注意



不必担心记忆 NumPy 的数据类型，尤其是如果你是新用户。通常只需关注你正在处理的数据的*大致种类*即可，无论是浮点数、复数、整数、布尔值、字符串还是通用的 Python 对象。当你需要更精细地控制数据在内存和磁盘上的存储方式时，尤其是处理大型数据集，了解你可以控制存储类型会很有帮助。

### 表 4-2. NumPy 数据类型

| 类型 | 类型代码 | 描述 |
| --- | --- | --- |
| `int8, uint8` | `i1, u1` | 有符号和无符号 8 位（1 字节）整数类型 |
| `int16, uint16` | `i2, u2` | 有符号和无符号 16 位整数类型 |
| `int32, uint32` | `i4, u4` | 有符号和无符号 32 位整数类型 |
| `int64, uint64` | `i8, u8` | 有符号和无符号 64 位整数类型 |
| `float16` | `f2` | 半精度浮点数 |
| `float32` | `f4 or f` | 标准单精度浮点数；与 C 的 float 兼容 |
| `float64` | `f8 or d` | 标准双精度浮点数；与 C 的 double 和 Python 的`float`对象兼容 |
| `float128` | `f16 or g` | 扩展精度浮点数 |
| `complex64`, `complex128`, `complex256` | `c8, c16, c32` | 分别由两个 32 位、64 位或 128 位浮点数表示的复数 |
| `bool` | ? | 存储`True`和`False`值的布尔类型 |
| `object` | O | Python 对象类型；值可以是任何 Python 对象 |
| `string_` | S | 固定长度 ASCII 字符串类型（每个字符 1 字节）；例如，要创建一个长度为 10 的字符串 dtype，使用`'S10'` |
| `unicode_` | U | 固定长度 Unicode 类型（字节数取决于平台）；与`string_`具有相同的规范语义（例如，`'U10'`） |

你可以使用`ndarray`的`astype`方法显式地将数组从一种 dtype 转换或*转换*为另一种：

```
In [37]: arr = np.array([1, 2, 3, 4, 5])

In [38]: arr.dtype
Out[38]: dtype('int64')

In [39]: float_arr = arr.astype(np.float64)

In [40]: float_arr
Out[40]: array([1., 2., 3., 4., 5.])

In [41]: float_arr.dtype
Out[41]: dtype('float64')
```

在这个例子中，整数被转换为浮点数。如果我将一些浮点数转换为整数 dtype，小数部分将被截断：

```
In [42]: arr = np.array([3.7, -1.2, -2.6, 0.5, 12.9, 10.1])

In [43]: arr
Out[43]: array([ 3.7, -1.2, -2.6,  0.5, 12.9, 10.1])

In [44]: arr.astype(np.int32)
Out[44]: array([ 3, -1, -2,  0, 12, 10], dtype=int32)
```

如果你有一个表示数字的字符串数组，你可以使用`astype`将它们转换为数值形式：

```
In [45]: numeric_strings = np.array(['1.25', '-9.6', '42'], dtype=np.string_)

In [46]: numeric_strings.astype(float)
Out[46]: array([ 1.25, -9.6 , 42\.  ])
```

> **注意**
>
> 使用`numpy.string_`类型时要小心，因为 NumPy 中的字符串数据是固定大小的，可能会在不警告的情况下截断输入。pandas 在处理非数值数据时具有更直观的开箱即用行为。

如果转换由于某种原因失败（例如，无法转换为`float64`的字符串），将引发`ValueError`。这里我有点懒，写了`float`而不是`np.float64`；NumPy 将 Python 类型别名为其自身的等效数据 dtype。

你也可以使用另一个数组的`dtype`属性：

```
In [47]: int_array = np.arange(10)

In [48]: calibers = np.array([.22, .270, .357, .380, .44, .50], dtype=np.float64)

In [49]: int_array.astype(calibers.dtype)
Out[49]: array([0., 1., 2., 3., 4., 5., 6., 7., 8., 9.])
```

你也可以使用简写的类型代码字符串来引用 dtype：

```
In [50]: empty_uint32 = np.empty(8, dtype='u4')

In [51]: empty_uint32
Out[51]: 
array([         0, 1075314688,          0, 1075707904,          0,
       1075838976,          0, 1072693248], dtype=uint32)
```

> **注意**
>
> 调用`astype`*总是*会创建一个新数组（数据的副本），即使新的 dtype 与旧的 dtype 相同。

## NumPy 数组的算术运算

数组之所以重要，是因为它们使你能够表达对数据的批量操作，而无需编写任何`for`循环。NumPy 用户称之为*向量化*。任何大小相等的数组之间的算术运算都会逐元素地应用该操作：

```
In [52]: arr = np.array([[1., 2., 3.], [4., 5., 6.]])

In [53]: arr
Out[53]: 
array([[1., 2., 3.],
       [4., 5., 6.]])

In [54]: arr * arr
Out[54]: 
array([[ 1.,  4.,  9.],
       [16., 25., 36.]])

In [55]: arr - arr
Out[55]: 
array([[0., 0., 0.],
       [0., 0., 0.]])
```

与标量的算术运算会将标量参数传播到数组中的每个元素：

```
In [56]: 1 / arr
Out[56]: 
array([[1\.    , 0.5   , 0.3333],
       [0.25  , 0.2   , 0.1667]])

In [57]: arr ** 0.5
Out[57]: 
array([[1\.    , 1.4142, 1.7321],
       [2\.    , 2.2361, 2.4495]])
```

相同大小数组之间的比较会产生布尔数组：

```
In [58]: arr2 = np.array([[0., 4., 1.], [7., 2., 12.]])

In [59]: arr2
Out[59]: 
array([[ 0.,  4.,  1.],
       [ 7.,  2., 12.]])

In [60]: arr2 > arr
Out[60]: 
array([[False,  True, False],
       [ True, False,  True]])
```

不同大小数组之间的操作求值称为*广播*，将在附录 A 中更详细地讨论。对于本书的大部分内容，深入理解广播并非必要。

## 基本索引和切片

NumPy 数组索引是一个深入的话题，因为你可能有很多方式来选择数据的子集或单个元素。一维数组很简单；表面上它们的行为类似于 Python 列表：

```
In [61]: arr = np.arange(10)

In [62]: arr
Out[62]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

In [63]: arr[5]
Out[63]: 5

In [64]: arr[5:8]
Out[64]: array([5, 6, 7])

In [65]: arr[5:8] = 12

In [66]: arr
Out[66]: array([ 0,  1,  2,  3,  4, 12, 12, 12,  8,  9])
```

如你所见，如果你将一个标量值赋给一个切片，如`arr[5:8] = 12`，该值会被传播（或*广播*）到整个选择区域。与 Python 内置列表的一个重要区别是，数组切片是原始数组的*视图*。这意味着数据不会被复制，对视图的任何修改都将反映在源数组中。

为了举例说明这一点，我首先创建`arr`的一个切片：

```
In [67]: arr_slice = arr[5:8]

In [68]: arr_slice
Out[68]: array([12, 12, 12])
```

现在，当我更改`arr_slice`中的值时，这些更改会反映在原始数组`arr`中：

```
In [69]: arr_slice[1] = 12345

In [70]: arr
Out[70]: 
array([    0,     1,     2,     3,     4,    12, 12345,    12,     8,
           9])
```

“裸”切片`[:]`将赋值给数组中的所有值：

```
In [71]: arr_slice[:] = 64

In [72]: arr
Out[72]: array([ 0,  1,  2,  3,  4, 64, 64, 64,  8,  9])
```

如果你是 NumPy 的新用户，你可能会对此感到惊讶，特别是如果你使用过其他更倾向于复制数据的数组编程语言。由于 NumPy 被设计为能够处理非常大的数组，你可以想象如果 NumPy 坚持总是复制数据，可能会带来性能和内存问题。

> **注意**
>
> 如果你想要一个`ndarray`切片的副本而不是视图，你需要显式地复制数组——例如，`arr[5:8].copy()`。

对于更高维度的数组，你有更多选择。在二维数组中，每个索引处的元素不再是标量，而是一维数组：

```
In [73]: arr2d = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

In [74]: arr2d[2]
Out[74]: array([7, 8, 9])
```

因此，可以递归地访问单个元素。但这有点太麻烦了，所以你可以传递一个逗号分隔的索引列表来选择单个元素。所以这两种方式是等效的：

```
In [75]: arr2d[0][2]
Out[75]: 3

In [76]: arr2d[0, 2]
Out[76]: 3
```

有关二维数组索引的图示，请参见图 4-1。我发现将轴 0 视为数组的“行”，将轴 1 视为“列”会很有帮助。



![](img/pyda_0401.png)

###### 图 4-1\. NumPy 数组中的元素索引

在多维数组中，如果省略后面的索引，返回的对象将是一个由较高维度所有数据组成的较低维度的 `ndarray`。因此，在 2 × 2 × 3 的数组 `arr3d` 中：

```
In [77]: arr3d = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]]])

In [78]: arr3d
Out[78]: 
array([[[ 1,  2,  3],
        [ 4,  5,  6]],
       [[ 7,  8,  9],
        [10, 11, 12]]])
```

`arr3d[0]` 是一个 2 × 3 的数组：

```
In [79]: arr3d[0]
Out[79]: 
array([[1, 2, 3],
       [4, 5, 6]])
```

标量值和数组都可以赋值给 `arr3d[0]`：

```
In [80]: old_values = arr3d[0].copy()

In [81]: arr3d[0] = 42

In [82]: arr3d
Out[82]: 
array([[[42, 42, 42],
        [42, 42, 42]],
       [[ 7,  8,  9],
        [10, 11, 12]]])

In [83]: arr3d[0] = old_values

In [84]: arr3d
Out[84]: 
array([[[ 1,  2,  3],
        [ 4,  5,  6]],
       [[ 7,  8,  9],
        [10, 11, 12]]])
```

类似地，`arr3d[1, 0]` 会给你所有索引以 `(1, 0)` 开头的值，形成一个一维数组：

```
In [85]: arr3d[1, 0]
Out[85]: array([7, 8, 9])
```

这个表达式与我们分两步索引是等效的：

```
In [86]: x = arr3d[1]

In [87]: x
Out[87]: 
array([[ 7,  8,  9],
       [10, 11, 12]])

In [88]: x[0]
Out[88]: array([7, 8, 9])
```

请注意，在所有这些选择数组子部分的案例中，返回的数组都是视图。

### 使用切片进行索引

与一维对象（如 Python 列表）类似，`ndarray` 可以使用熟悉的语法进行切片：

```
In [89]: arr
Out[89]: array([ 0,  1,  2,  3,  4, 64, 64, 64,  8,  9])

In [90]: arr[1:6]
Out[90]: array([ 1,  2,  3,  4, 64])
```

考虑之前的二维数组 `arr2d`。切片这个数组有点不同：

```
In [91]: arr2d
Out[91]: 
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])

In [92]: arr2d[:2]
Out[92]: 
array([[1, 2, 3],
       [4, 5, 6]])
```

如你所见，它是沿着轴 0（第一个轴）进行切片的。因此，切片是沿着一个轴选择一系列元素。将表达式 `arr2d[:2]` 读作“选择 `arr2d` 的前两行”会很有帮助。

你可以传递多个切片，就像传递多个索引一样：

```
In [93]: arr2d[:2, 1:]
Out[93]: 
array([[2, 3],
       [5, 6]])
```

像这样切片时，你总是获得相同维度的数组视图。通过混合整数索引和切片，你可以获得更低维度的切片。

例如，我可以选择第二行但只选择前两列，如下所示：

```
In [94]: arr2d[1, :2]
Out[94]: array([4, 5])
```

类似地，我可以选择第三列但只选择前两行，如下所示：

```
In [95]: arr2d[:2, 2]
Out[95]: array([3, 6])
```

参见 图 4-2 以获取图示。请注意，单独的冒号表示取整个轴，因此你可以通过以下方式仅切片较高维度的轴：

```
In [96]: arr2d[:, :1]
Out[96]: 
array([[1],
       [4],
       [7]])
```

当然，对切片表达式赋值会赋值给整个选择区域：

```
In [97]: arr2d[:2, 1:] = 0

In [98]: arr2d
Out[98]: 
array([[1, 0, 0],
       [4, 0, 0],
       [7, 8, 9]])
```

![](img/pyda_0402.png)

###### 图 4-2\. 二维数组切片

## 布尔索引

让我们考虑一个例子，其中我们有一些数组数据和一个包含重复项的名称数组。我将在这里使用 `numpy.random` 中的 `randn` 函数来生成一些随机正态分布数据：

```
In [99]: names = np.array(['Bob', 'Joe', 'Will', 'Bob', 'Will', 'Joe', 'Joe'])

In [100]: data = np.random.randn(7, 4)

In [101]: names
Out[101]: array(['Bob', 'Joe', 'Will', 'Bob', 'Will', 'Joe', 'Joe'], dtype='<U4')

In [102]: data
Out[102]: 
array([[ 0.0929,  0.2817,  0.769 ,  1.2464],
       [ 1.0072, -1.2962,  0.275 ,  0.2289],
       [ 1.3529,  0.8864, -2.0016, -0.3718],
       [ 1.669 , -0.4386, -0.5397,  0.477 ],
       [ 3.2489, -1.0212, -0.5771,  0.1241],
       [ 0.3026,  0.5238,  0.0009,  1.3438],
       [-0.7135, -0.8312, -2.3702, -1.8608]])
```

假设每个名称对应 `data` 数组中的一行，我们想要选择所有对应名称为 `'Bob'` 的行。与算术运算一样，与数组的比较（如 `==`）也是向量化的。因此，将 `names` 与字符串 `'Bob'` 进行比较会产生一个布尔数组：

```
In [103]: names == 'Bob'
Out[103]: array([ True, False, False,  True, False, False, False])
```

这个布尔数组可以在索引数组时传递：

```
In [104]: data[names == 'Bob']
Out[104]: 
array([[ 0.0929,  0.2817,  0.769 ,  1.2464],
       [ 1.669 , -0.4386, -0.5397,  0.477 ]])
```

布尔数组的长度必须与其索引的数组轴的长度相同。你甚至可以将布尔数组与切片或整数（或整数序列；稍后会详细介绍）混合搭配使用。

在这些示例中，我从 `names == 'Bob'` 的行中选择，并索引列：

```
In [105]: data[names == 'Bob', 2:]
Out[105]: 
array([[ 0.769 ,  1.2464],
       [-0.5397,  0.477 ]])

In [106]: data[names == 'Bob', 3]
Out[106]: array([1.2464, 0.477 ])
```

要选择除 `'Bob'` 之外的所有内容，你可以使用 `!=` 或使用 `~` 来否定条件：

```
In [107]: names != 'Bob'
Out[107]: array([False,  True,  True, False,  True,  True,  True])

In [108]: ~(names == 'Bob')
Out[108]: array([False,  True,  True, False,  True,  True,  True])

In [109]: data[~(names == 'Bob')]
Out[109]: 
array([[ 1.0072, -1.2962,  0.275 ,  0.2289],
       [ 1.3529,  0.8864, -2.0016, -0.3718],
       [ 3.2489, -1.0212, -0.5771,  0.1241],
       [ 0.3026,  0.5238,  0.0009,  1.3438],
       [-0.7135, -0.8312, -2.3702, -1.8608]])
```

当你想要反转由变量引用的布尔数组时，`~` 运算符会很有用：

```
In [110]: cond = names == 'Bob'

In [111]: data[~cond]
Out[111]: 
array([[ 1.0072, -1.2962,  0.275 ,  0.2289],
       [ 1.3529,  0.8864, -2.0016, -0.3718],
       [ 3.2489, -1.0212, -0.5771,  0.1241],
       [ 0.3026,  0.5238,  0.0009,  1.3438],
       [-0.7135, -0.8312, -2.3702, -1.8608]])
```

要从三个名称中选择两个来组合多个布尔条件，请使用布尔算术运算符，如 `&`（与）和 `|`（或）：

```
In [112]: mask = (names == 'Bob') | (names == 'Will')

In [113]: mask
Out[113]: array([ True, False,  True,  True,  True, False, False])

In [114]: data[mask]
Out[114]: 
array([[ 0.0929,  0.2817,  0.769 ,  1.2464],
       [ 1.3529,  0.8864, -2.0016, -0.3718],
       [ 1.669 , -0.4386, -0.5397,  0.477 ],
       [ 3.2489, -1.0212, -0.5771,  0.1241]])
```

通过布尔索引从数组中选择数据*总是*会创建数据的副本，即使返回的数组没有变化。

###### 注意

Python 关键字 `and` 和 `or` 不适用于布尔数组。请改用 `&`（与）和 `|`（或）。

使用布尔数组设置值的工作原理是将右侧的值或值替换到布尔数组值为 `True` 的位置。要将 `data` 中的所有负值设置为 0，我们只需这样做：

```
In [115]: data[data < 0] = 0

In [116]: data
Out[116]: 
array([[0.0929, 0.2817, 0.769 , 1.2464],
       [1.0072, 0\.    , 0.275 , 0.2289],
       [1.3529, 0.8864, 0\.    , 0\.    ],
       [1.669 , 0\.    , 0\.    , 0.477 ],
       [3.2489, 0\.    , 0\.    , 0.1241],
       [0.3026, 0.5238, 0.0009, 1.3438],
       [0\.    , 0\.    , 0\.    , 0\.    ]])
```

使用一维布尔数组设置整行或整列也很容易：

```
In [117]: data[names != 'Joe'] = 7

In [118]: data
Out[118]: 
array([[7\.    , 7\.    , 7\.    , 7\.    ],
       [1.0072, 0\.    , 0.275 , 0.2289],
       [7\.    , 7\.    , 7\.    , 7\.    ],
       [7\.    , 7\.    , 7\.    , 7\.    ],
       [7\.    , 7\.    , 7\.    , 7\.    ],
       [0.3026, 0.5238, 0.0009, 1.3438],
       [0\.    , 0\.    , 0\.    , 0\.    ]])
```



正如我们稍后将看到的，对二维数据进行此类操作，使用`pandas`会非常方便。

## 花式索引

*花式索引*是 NumPy 采用的一个术语，用于描述使用整数数组进行索引。假设我们有一个 8 × 4 的数组：

```
In [119]: arr = np.empty((8, 4))

In [120]: for i in range(8):
   .....:     arr[i] = i

In [121]: arr
Out[121]: 
array([[0., 0., 0., 0.],
       [1., 1., 1., 1.],
       [2., 2., 2., 2.],
       [3., 3., 3., 3.],
       [4., 4., 4., 4.],
       [5., 5., 5., 5.],
       [6., 6., 6., 6.],
       [7., 7., 7., 7.]])
```

要按特定顺序选取行的子集，只需传递一个整数列表或`ndarray`来指定所需的顺序：

```
In [122]: arr[[4, 3, 0, 6]]
Out[122]: 
array([[4., 4., 4., 4.],
       [3., 3., 3., 3.],
       [0., 0., 0., 0.],
       [6., 6., 6., 6.]])
```

希望这段代码达到了你的预期！使用负索引可以从末尾选取行：

```
In [123]: arr[[-3, -5, -7]]
Out[123]: 
array([[5., 5., 5., 5.],
       [3., 3., 3., 3.],
       [1., 1., 1., 1.]])
```

传递多个索引数组会做些稍微不同的事情；它会选取与每个索引元组相对应的一维元素数组：

```
In [124]: arr = np.arange(32).reshape((8, 4))

In [125]: arr
Out[125]: 
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11],
       [12, 13, 14, 15],
       [16, 17, 18, 19],
       [20, 21, 22, 23],
       [24, 25, 26, 27],
       [28, 29, 30, 31]])

In [126]: arr[[1, 5, 7, 2], [0, 3, 1, 2]]
Out[126]: array([ 4, 23, 29, 10])
```

我们将在附录 A 中更详细地介绍`reshape`方法。

这里选取了元素`(1, 0), (5, 3), (7, 1)`和`(2, 2)`。无论数组有多少维（这里只有 2 维），使用多个整数数组进行花式索引的结果总是一维的。

这种情况下花式索引的行为与一些用户（包括我自己）可能预期的略有不同，即选取矩阵行和列的子集所形成的矩形区域。以下是实现该目标的一种方法：

```
In [127]: arr[[1, 5, 7, 2]][:, [0, 3, 1, 2]]
Out[127]: 
array([[ 4,  7,  5,  6],
       [20, 23, 21, 22],
       [28, 31, 29, 30],
       [ 8, 11,  9, 10]])
```

请记住，花式索引与切片不同，它总是将数据复制到一个新数组中。

## 数组转置和轴交换

转置是重塑的一种特殊形式，同样返回底层数据的视图而不复制任何内容。数组有`transpose`方法和特殊的`T`属性：

```
In [128]: arr = np.arange(15).reshape((3, 5))

In [129]: arr
Out[129]: 
array([[ 0,  1,  2,  3,  4],
       [ 5,  6,  7,  8,  9],
       [10, 11, 12, 13, 14]])

In [130]: arr.T
Out[130]: 
array([[ 0,  5, 10],
       [ 1,  6, 11],
       [ 2,  7, 12],
       [ 3,  8, 13],
       [ 4,  9, 14]])
```

在进行矩阵计算时，你可能会经常这样做——例如，使用`np.dot`计算矩阵内积时：

```
In [131]: arr = np.random.randn(6, 3)

In [132]: arr
Out[132]: 
array([[-0.8608,  0.5601, -1.2659],
       [ 0.1198, -1.0635,  0.3329],
       [-2.3594, -0.1995, -1.542 ],
       [-0.9707, -1.307 ,  0.2863],
       [ 0.378 , -0.7539,  0.3313],
       [ 1.3497,  0.0699,  0.2467]])

In [133]: np.dot(arr.T, arr)
Out[133]: 
array([[ 9.2291,  0.9394,  4.948 ],
       [ 0.9394,  3.7662, -1.3622],
       [ 4.948 , -1.3622,  4.3437]])
```

`@`中缀运算符是进行矩阵乘法的另一种方式：

```
In [134]: arr.T @ arr
Out[134]: 
array([[ 9.2291,  0.9394,  4.948 ],
       [ 0.9394,  3.7662, -1.3622],
       [ 4.948 , -1.3622,  4.3437]])
```

对于更高维的数组，`transpose`可以接受一个轴编号的元组来重新排列轴：

```
In [135]: arr = np.arange(16).reshape((2, 2, 4))

In [136]: arr
Out[136]: 
array([[[ 0,  1,  2,  3],
        [ 4,  5,  6,  7]],
       [[ 8,  9, 10, 11],
        [12, 13, 14, 15]]])

In [137]: arr.transpose((1, 0, 2))
Out[137]: 
array([[[ 0,  1,  2,  3],
        [ 8,  9, 10, 11]],
       [[ 4,  5,  6,  7],
        [12, 13, 14, 15]]])
```

这里，轴被重新排序，第二个轴在前，第一个轴在后，最后一个轴保持不变。虽然多维转置可能难以可视化，但它是数组的一种“重新定向”，不会导致任何数据被复制或移动。

使用`.T`进行简单转置是交换轴的一个特例。`ndarray`有`swapaxes`方法，它接受一对轴编号并交换指定的轴以重新排列数据：

```
In [138]: arr
Out[138]: 
array([[[ 0,  1,  2,  3],
        [ 4,  5,  6,  7]],
       [[ 8,  9, 10, 11],
        [12, 13, 14, 15]]])

In [139]: arr.swapaxes(1, 2)
Out[139]: 
array([[[ 0,  4],
        [ 1,  5],
        [ 2,  6],
        [ 3,  7]],
       [[ 8, 12],
        [ 9, 13],
        [10, 14],
        [11, 15]]])
```

`swapaxes`同样返回数据的视图而不进行复制。

## 4.2 通用函数：快速的逐元素数组函数

通用函数，或*ufunc*，是对`ndarray`中的数据执行逐元素操作的函数。你可以将它们视为对简单函数的快速向量化包装，这些函数接受一个或多个标量值并产生一个或多个标量结果。

许多 ufunc 是简单的逐元素变换，如`sqrt`或`exp`：

```
In [140]: arr = np.arange(10)

In [141]: arr
Out[141]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

In [142]: np.sqrt(arr)
Out[142]: 
array([0\.    , 1\.    , 1.4142, 1.7321, 2\.    , 2.2361, 2.4495, 2.6458,
       2.8284, 3\.    ])

In [143]: np.exp(arr)
Out[143]: 
array([   1\.    ,    2.7183,    7.3891,   20.0855,   54.5982,  148.4132,
        403.4288, 1096.6332, 2980.958 , 8103.0839])
```

这些被称为*一元*ufunc。其他的，如`add`或`maximum`，接受两个数组（因此是*二元*ufunc）并返回一个数组作为结果：

```
In [144]: x = np.random.randn(8)

In [145]: y = np.random.randn(8)

In [146]: x
Out[146]: 
array([-0.0119,  1.0048,  1.3272, -0.9193, -1.5491,  0.0222,  0.7584,
       -0.6605])

In [147]: y
Out[147]: 
array([ 0.8626, -0.01  ,  0.05  ,  0.6702,  0.853 , -0.9559, -0.0235,
       -2.3042])

In [148]: np.maximum(x, y)
Out[148]: 
array([ 0.8626,  1.0048,  1.3272,  0.6702,  0.853 ,  0.0222,  0.7584,
       -0.6605])
```

这里，`numpy.maximum`计算了`x`和`y`中元素的逐元素最大值。

虽然不常见，但一个 ufunc 可以返回多个数组。`modf`就是一个例子，它是内置 Python `divmod`的向量化版本；它返回浮点数组的小数部分和整数部分：

```
In [149]: arr = np.random.randn(7) * 5

In [150]: arr
Out[150]: array([-3.2623, -6.0915, -6.663 ,  5.3731,  3.6182,  3.45  ,  5.0077])

In [151]: remainder, whole_part = np.modf(arr)

In [152]: remainder
Out[152]: array([-0.2623, -0.0915, -0.663 ,  0.3731,  0.6182,  0.45  ,  0.0077])

In [153]: whole_part
Out[153]: array([-3., -6., -6.,  5.,  3.,  3.,  5.])
```

Ufunc 接受一个可选的`out`参数，允许它们将结果赋值给现有数组而不是创建一个新数组：

```
In [154]: arr
Out[154]: array([-3.2623, -6.0915, -6.663 ,  5.3731,  3.6182,  3.45  ,  5.0077])

In [155]: out = np.zeros_like(arr)

In [156]: np.add(arr, 1)
Out[156]: array([-2.2623, -5.0915, -5.663 ,  6.3731,  4.6182,  4.45  ,  6.0077])

In [157]: np.add(arr, 1, out=out)
Out[157]: array([-2.2623, -5.0915, -5.663 ,  6.3731,  4.6182,  4.45  ,  6.0077])

In [158]: out
Out[158]: array([-2.2623, -5.0915, -5.663 ,  6.3731,  4.6182,  4.45  ,  6.0077])
```

有关 NumPy 部分 ufunc 的列表，请参见表 4-3 和 4-4。新的 ufunc 不断被添加到 NumPy 中，因此查阅在线 NumPy 文档是获取完整列表的最佳方式。

表 4-3\. 部分一元 ufunc



| 函数 | 描述 |
| --- | --- |
| `abs, fabs` | 逐元素计算整数、浮点数或复数值的绝对值 |
| `sqrt` | 计算每个元素的平方根（等价于 `arr ** 0.5`） |
| `square` | 计算每个元素的平方（等价于 `arr ** 2`） |
| `exp` | 计算每个元素的指数 e^x |
| `log, log10, log2, log1p` | 分别计算自然对数（以 *e* 为底）、以 10 为底的对数、以 2 为底的对数以及 log(1 + x) |
| `sign` | 计算每个元素的符号：1（正数）、0（零）或 –1（负数） |
| `ceil` | 计算每个元素的向上取整值（即大于或等于该数的最小整数） |
| `floor` | 计算每个元素的向下取整值（即小于或等于该数的最大整数） |
| `rint` | 将元素四舍五入到最接近的整数，保留 `dtype` |
| `modf` | 将数组的小数部分和整数部分作为单独的数组返回 |
| `isnan` | 返回布尔数组，指示每个值是否为 `NaN`（非数字） |
| `isfinite, isinf` | 分别返回布尔数组，指示每个元素是有限（非 `inf`，非 `NaN`）还是无限 |
| `cos, cosh, sin, sinh, tan, tanh` | 常规和双曲三角函数 |
| `arccos, arccosh, arcsin, arcsinh, arctan, arctanh` | 反三角函数 |
| `logical_not` | 逐元素计算 `not x` 的真值（等价于 `~arr`）。 |

表 4-4\. 部分二元通用函数

| 函数 | 描述 |
| --- | --- |
| `add` | 将数组中对应元素相加 |
| `subtract` | 从第一个数组中减去第二个数组的元素 |
| `multiply` | 数组元素相乘 |
| `divide, floor_divide` | 除法或向下取整除法（截断余数） |
| `power` | 将第一个数组的元素提升到第二个数组指定的幂 |
| `maximum, fmax` | 逐元素取最大值；`fmax` 忽略 `NaN` |
| `minimum, fmin` | 逐元素取最小值；`fmin` 忽略 `NaN` |
| `mod` | 逐元素取模（除法的余数） |
| `copysign` | 将第二个参数值的符号复制到第一个参数值 |
| `greater, greater_equal, less, less_equal, equal, not_equal` | 执行逐元素比较，生成布尔数组（等价于中缀运算符 `>, >=, <, <=, ==, !=`） |
| `logical_and` | 计算逐元素的 AND (`&`) 逻辑运算真值。 |
| `logical_or` | 计算逐元素的 OR (`&#124;`) 逻辑运算真值。 |
| `logical_xor` | 计算逐元素的 XOR (`^`) 逻辑运算真值。 |

# 4.3 面向数组的编程

使用 NumPy 数组可以将许多数据处理任务表达为简洁的数组表达式，否则可能需要编写循环。这种用数组表达式替代显式循环的做法被一些人称为*向量化*。通常，向量化数组操作会比纯 Python 等效操作快得多，在任何数值计算中影响最大。稍后，在附录 A 中，我将解释*广播*，这是一种强大的向量化计算方法。

举一个简单的例子，假设我们希望在一个规则的值网格上评估函数 `sqrt(x² + y²)`。`np.meshgrid` 函数接受两个一维数组，并生成两个二维矩阵，对应于两个数组中所有 `(x, y)` 对：

```
In [159]: points = np.arange(-5, 5, 0.01) # 1000 个等间距点

In [160]: xs, ys = np.meshgrid(points, points)

In [161]: ys
Out[161]: 
array([[-5\.  , -5\.  , -5\.  , ..., -5\.  , -5\.  , -5\.  ],
       [-4.99, -4.99, -4.99, ..., -4.99, -4.99, -4.99],
       [-4.98, -4.98, -4.98, ..., -4.98, -4.98, -4.98],
       ...,
       [ 4.97,  4.97,  4.97, ...,  4.97,  4.97,  4.97],
       [ 4.98,  4.98,  4.98, ...,  4.98,  4.98,  4.98],
       [ 4.99,  4.99,  4.99, ...,  4.99,  4.99,  4.99]])
```

现在，评估该函数就像编写与两个点相同的表达式一样简单：

```
In [162]: z = np.sqrt(xs ** 2 + ys ** 2)

In [163]: z
Out[163]: 
array([[7.0711, 7.064 , 7.0569, ..., 7.0499, 7.0569, 7.064 ],
       [7.064 , 7.0569, 7.0499, ..., 7.0428, 7.0499, 7.0569],
       [7.0569, 7.0499, 7.0428, ..., 7.0357, 7.0428, 7.0499],
       ...,
       [7.0499, 7.0428, 7.0357, ..., 7.0286, 7.0357, 7.0428],
       [7.0569, 7.0499, 7.0428, ..., 7.0357, 7.0428, 7.0499],
       [7.064 , 7.0569, 7.0499, ..., 7.0428, 7.0499, 7.0569]])
```

作为[即将链接]的预览，我使用 matplotlib 创建这个二维数组的可视化：

```
In [164]: import matplotlib.pyplot as plt

In [165]: plt.imshow(z, cmap=plt.cm.gray); plt.colorbar()
Out[165]: <matplotlib.colorbar.Colorbar at 0x7fb1cbbfb880>

In [166]: plt.title("Image plot of $\sqrt{x² + y²}$ for a grid of values")
Out[166]: Text(0.5, 1.0, 'Image plot of $\\sqrt{x² + y²}$ for a grid of values'
)
```

参见图 4-3。这里我使用了 matplotlib 函数 `imshow`，从函数值的二维数组创建图像图。

![](img/numpy_vectorize_circle.png)

###### 图 4-3\. 在网格上评估的函数图

###### 注意

术语*向量化*用于描述其他一些计算机科学概念，但在本书中，我用它来描述对整个数据数组同时进行操作，而不是使用 Python `for` 循环逐个值处理。

## 将条件逻辑表达为数组操作

`numpy.where` 函数是三元表达式 `x if condition else y` 的向量化版本。假设我们有一个布尔数组和两个值数组：

```
In [169]: xarr = np.array([1.1, 1.2, 1.3, 1.4, 1.5])

In [170]: yarr = np.array([2.1, 2.2, 2.3, 2.4, 2.5])

In [171]: cond = np.array([True, False, True, True, False])
```

假设我们希望在 `cond` 中对应值为 `True` 时从 `xarr` 取值，否则从 `yarr` 取值。使用列表推导式实现可能如下：

```
In [172]: result = [(x if c else y)
   .....:           for x, y, c in zip(xarr, yarr, cond)]

In [173]: result
Out[173]: [1.1, 2.2, 1.3, 1.4, 2.5]
```

这存在多个问题。首先，对于大型数组，它不会很快（因为所有工作都在解释型 Python 代码中完成）。其次，它不适用于多维数组。使用 `np.where`，你可以通过一次函数调用完成：

```
In [174]: result = np.where(cond, xarr, yarr)

In [175]: result
Out[175]: array([1.1, 2.2, 1.3, 1.4, 2.5])
```

`np.where` 的第二个和第三个参数不需要是数组；其中一个或两个可以是标量。`where` 在数据分析中的一个典型用法是基于另一个数组生成新的值数组。假设你有一个随机生成的数据矩阵，并且想将所有正值替换为 2，所有负值替换为 –2。使用 `np.where` 可以非常容易地做到这一点：

```
In [176]: arr = np.random.randn(4, 4)

In [177]: arr
Out[177]: 
array([[-0.5031, -0.6223, -0.9212, -0.7262],
       [ 0.2229,  0.0513, -1.1577,  0.8167],
       [ 0.4336,  1.0107,  1.8249, -0.9975],
       [ 0.8506, -0.1316,  0.9124,  0.1882]])

In [178]: arr > 0
Out[178]: 
array([[False, False, False, False],
       [ True,  True, False,  True],
       [ True,  True,  True, False],
       [ True, False,  True,  True]])

In [179]: np.where(arr > 0, 2, -2)
Out[179]: 
array([[-2, -2, -2, -2],
       [ 2,  2, -2,  2],
       [ 2,  2,  2, -2],
       [ 2, -2,  2,  2]])
```

使用 `np.where` 时可以组合标量和数组。例如，我可以像这样将 `arr` 中的所有正值替换为常数 2：

```
In [180]: np.where(arr > 0, 2, arr) # 仅将正值设置为 2
Out[180]: 
array([[-0.5031, -0.6223, -0.9212, -0.7262],
       [ 2\.    ,  2\.    , -1.1577,  2\.    ],
       [ 2\.    ,  2\.    ,  2\.    , -0.9975],
       [ 2\.    , -0.1316,  2\.    ,  2\.    ]])
```



传递给 `np.where` 的数组可以不仅仅是等大小的数组或标量。

## 数学和统计方法

一组用于计算整个数组或沿轴数据的统计信息的数学函数，可作为数组类的方法使用。你可以通过调用数组实例方法或使用顶级 NumPy 函数来使用聚合（有时称为 *归约*）函数，如 `sum`、`mean` 和 `std`（标准差）。

这里我生成一些正态分布的随机数据，并计算一些聚合统计量：

```
In [181]: arr = np.random.randn(5, 4)

In [182]: arr
Out[182]: 
array([[ 2.1695, -0.1149,  2.0037,  0.0296],
       [ 0.7953,  0.1181, -0.7485,  0.585 ],
       [ 0.1527, -1.5657, -0.5625, -0.0327],
       [-0.929 , -0.4826, -0.0363,  1.0954],
       [ 0.9809, -0.5895,  1.5817, -0.5287]])

In [183]: arr.mean()
Out[183]: 0.19607051119998253

In [184]: np.mean(arr)
Out[184]: 0.19607051119998253

In [185]: arr.sum()
Out[185]: 3.9214102239996507
```

像 `mean` 和 `sum` 这样的函数接受一个可选的 `axis` 参数，用于沿指定轴计算统计量，结果是一个维度减少一的数组：

```
In [186]: arr.mean(axis=1)
Out[186]: array([ 1.022 ,  0.1875, -0.502 , -0.0881,  0.3611])

In [187]: arr.sum(axis=0)
Out[187]: array([ 3.1693, -2.6345,  2.2381,  1.1486])
```

这里，`arr.mean(1)`（等同于 `arr.mean(axis=1)`）表示“跨列计算均值”，而 `arr.sum(0)` 表示“沿行求和”。

其他方法如 `cumsum` 和 `cumprod` 不进行聚合，而是生成一个包含中间结果的数组：

```
In [188]: arr = np.array([0, 1, 2, 3, 4, 5, 6, 7])

In [189]: arr.cumsum()
Out[189]: array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

在多维数组中，像 `cumsum` 这样的累积函数返回一个大小相同的数组，但根据每个较低维度的切片，沿指定轴计算部分聚合：

```
In [190]: arr = np.array([[0, 1, 2], [3, 4, 5], [6, 7, 8]])

In [191]: arr
Out[191]: 
array([[0, 1, 2],
       [3, 4, 5],
       [6, 7, 8]])

In [192]: arr.cumsum(axis=0)
Out[192]: 
array([[ 0,  1,  2],
       [ 3,  5,  7],
       [ 9, 12, 15]])

In [193]: arr.cumprod(axis=1)
Out[193]: 
array([[  0,   0,   0],
       [  3,  12,  60],
       [  6,  42, 336]])
```

完整列表请参见 表 4-5。我们将在后续章节中看到许多这些方法的实际应用示例。

表 4-5. 基本数组统计方法

| 方法 | 描述 |
| --- | --- |
| `sum` | 数组所有元素或沿轴的和；零长度数组的和为 0 |
| `mean` | 算术平均值；在零长度数组上无效（返回 `NaN`） |
| `std, var` | 分别为标准差和方差 |
| `min, max` | 最小值和最大值 |
| `argmin, argmax` | 分别为最小和最大元素的索引 |
| `cumsum` | 从 0 开始的元素累积和 |
| `cumprod` | 从 1 开始的元素累积积 |

## 布尔数组的方法

在前面的方法中，布尔值被强制转换为 1 (`True`) 和 0 (`False`)。因此，`sum` 常被用作计算布尔数组中 `True` 值数量的手段：

```
In [194]: arr = np.random.randn(100)

In [195]: (arr > 0).sum() # 正值的数量
Out[195]: 42

In [196]: (arr <= 0).sum() # 非正值的数量
Out[196]: 58
```

还有两个额外的方法 `any` 和 `all`，对布尔数组特别有用。`any` 测试数组中是否有一个或多个值为 `True`，而 `all` 检查是否所有值都为 `True`：

```
In [197]: bools = np.array([False, False, True, False])

In [198]: bools.any()
Out[198]: True

In [199]: bools.all()
Out[199]: False
```

这些方法也适用于非布尔数组，其中非零元素被视为 `True`。

## 排序

与 Python 的内置列表类型类似，NumPy 数组可以使用 `sort` 方法进行原地排序：

```
In [200]: arr = np.random.randn(6)

In [201]: arr
Out[201]: array([ 0.6095, -0.4938,  1.24  , -0.1357,  1.43  , -0.8469])

In [202]: arr.sort()

In [203]: arr
Out[203]: array([-0.8469, -0.4938, -0.1357,  0.6095,  1.24  ,  1.43  ])
```

你可以通过向 `sort` 传递轴号，沿轴对多维数组中的每个一维部分进行原地排序：

```
In [204]: arr = np.random.randn(5, 3)

In [205]: arr
Out[205]: 
array([[ 0.6033,  1.2636, -0.2555],
       [-0.4457,  0.4684, -0.9616],
       [-1.8245,  0.6254,  1.0229],
       [ 1.1074,  0.0909, -0.3501],
       [ 0.218 , -0.8948, -1.7415]])

In [206]: arr.sort(1)

In [207]: arr
Out[207]: 
array([[-0.2555,  0.6033,  1.2636],
       [-0.9616, -0.4457,  0.4684],
       [-1.8245,  0.6254,  1.0229],
       [-0.3501,  0.0909,  1.1074],
       [-1.7415, -0.8948,  0.218 ]])
```

顶级方法 `np.sort` 返回数组的排序副本，而不是原地修改数组。例如：

```
In [208]: arr2 = np.array([5, -10, 7, 1, 0, -3])

In [209]: sorted_arr2 = np.sort(arr2)

In [210]: sorted_arr2
Out[210]: array([-10,  -3,   0,   1,   5,   7])
```

有关使用 NumPy 排序方法的更多细节，以及更高级的技术（如间接排序），请参见 附录 A。其他与排序相关的数据操作（例如，按一列或多列对数据表进行排序）也可以在 pandas 中找到。

## 唯一值和其他集合逻辑

NumPy 为一维 ndarray 提供了一些基本的集合操作。一个常用的是 `np.unique`，它返回数组中排序后的唯一值：

```
In [211]: names = np.array(['Bob', 'Joe', 'Will', 'Bob', 'Will', 'Joe', 'Joe'])

In [212]: np.unique(names)
Out[212]: array(['Bob', 'Joe', 'Will'], dtype='<U4')

In [213]: ints = np.array([3, 3, 3, 2, 2, 1, 1, 4, 4])

In [214]: np.unique(ints)
Out[214]: array([1, 2, 3, 4])
```

将 `np.unique` 与纯 Python 替代方案进行对比：

```
In [215]: sorted(set(names))
Out[215]: ['Bob', 'Joe', 'Will']
```

另一个函数 `np.in1d` 测试一个数组中的值是否存在于另一个数组中，返回一个布尔数组：

```
In [216]: values = np.array([6, 0, 0, 3, 2, 5, 6])

In [217]: np.in1d(values, [2, 3, 6])
Out[217]: array([ True, False, False,  True,  True, False,  True])
```

NumPy 中的集合函数列表请参见 表 4-6。

表 4-6. 数组集合操作

| 方法 | 描述 |
| --- | --- |
| `unique(x)` | 计算 `x` 中排序后的唯一元素 |
| `intersect1d(x, y)` | 计算 `x` 和 `y` 中排序后的公共元素 |
| `union1d(x, y)` | 计算元素的排序并集 |
| `in1d(x, y)` | 计算一个布尔数组，指示 `x` 的每个元素是否包含在 `y` 中 |
| `setdiff1d(x, y)` | 集合差，`x` 中不在 `y` 中的元素 |
| `setxor1d(x, y)` | 集合对称差；存在于任一数组中但不同时存在于两个数组中的元素 |

## 数组的文件输入和输出

NumPy 能够以某些文本或二进制格式将数据保存到磁盘或从磁盘加载。在本节中，我只讨论 NumPy 的内置二进制格式，因为大多数用户会更喜欢使用 pandas 和其他工具来加载文本或表格数据（更多内容请参见 第 6 章）。

`np.save` 和 `np.load` 是用于高效保存和加载磁盘上数组数据的两个主要函数。数组默认以未压缩的原始二进制格式保存，文件扩展名为 *.npy*：

```
In [218]: arr = np.arange(10)

In [219]: np.save('some_array', arr)
```

如果文件路径尚未以 *.npy* 结尾，将自动添加该扩展名。然后可以使用 `np.load` 加载磁盘上的数组：

```
In [220]: np.load('some_array.npy')
Out[220]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

你可以使用 `np.savez` 将多个数组保存到未压缩的归档文件中，并将数组作为关键字参数传递：

```
In [221]: np.savez('array_archive.npz', a=arr, b=arr)
```



当加载一个 `*.npz*` 文件时，你会得到一个类似字典的对象，它会延迟加载各个数组：

```
In [222]: arch = np.load('array_archive.npz')

In [223]: arch['b']
Out[223]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

如果你的数据压缩效果很好，你可能希望改用 `numpy.savez_compressed`：

```
In [224]: np.savez_compressed('arrays_compressed.npz', a=arr, b=arr)
```

## 4.5 线性代数

线性代数运算，如矩阵乘法、分解、行列式以及其他方阵数学运算，是许多数组库的重要组成部分。与某些语言（如 MATLAB）不同，使用 `*` 乘以两个二维数组执行的是逐元素乘积，而不是矩阵点积。因此，有一个函数 `dot`，它既是数组方法，也是 `numpy` 命名空间中的一个函数，用于矩阵乘法：

```
In [228]: x = np.array([[1., 2., 3.], [4., 5., 6.]])

In [229]: y = np.array([[6., 23.], [-1, 7], [8, 9]])

In [230]: x
Out[230]: 
array([[1., 2., 3.],
       [4., 5., 6.]])

In [231]: y
Out[231]: 
array([[ 6., 23.],
       [-1.,  7.],
       [ 8.,  9.]])

In [232]: x.dot(y)
Out[232]: 
array([[ 28.,  64.],
       [ 67., 181.]])
```

`x.dot(y)` 等同于 `np.dot(x, y)`：

```
In [233]: np.dot(x, y)
Out[233]: 
array([[ 28.,  64.],
       [ 67., 181.]])
```

一个二维数组与一个大小合适的二维数组之间的矩阵乘积会产生一个一维数组：

```
In [234]: np.dot(x, np.ones(3))
Out[234]: array([ 6., 15.])
```

`@` 符号（自 Python 3.5 起）也可以作为中缀运算符执行矩阵乘法：

```
In [235]: x @ np.ones(3)
Out[235]: array([ 6., 15.])
```

`numpy.linalg` 拥有一套标准的矩阵分解函数，以及求逆和行列式等函数。这些函数底层是通过与其他语言（如 MATLAB 和 R）中使用的、经过实战检验的优化线性代数库实现的，例如 BLAS、LAPACK，或者（取决于你的 NumPy 构建）专有的 Intel MKL（数学核心库）：

```
In [236]: from numpy.linalg import inv, qr

In [237]: X = np.random.randn(5, 5)

In [238]: mat = X.T.dot(X)

In [239]: inv(mat)
Out[239]: 
array([[ 5.4892, -1.8761, -6.2379, -0.8607, -2.075 ],
       [-1.8761,  2.0624,  3.5714,  0.4462,  1.181 ],
       [-6.2379,  3.5714,  9.6618,  1.2522,  2.2175],
       [-0.8607,  0.4462,  1.2522,  0.2479,  0.2776],
       [-2.075 ,  1.181 ,  2.2175,  0.2776,  1.6894]])

In [240]: mat.dot(inv(mat))
Out[240]: 
array([[ 1., -0., -0.,  0.,  0.],
       [ 0.,  1.,  0.,  0., -0.],
       [-0., -0.,  1., -0., -0.],
       [-0.,  0., -0.,  1., -0.],
       [-0., -0., -0., -0.,  1.]])

In [241]: q, r = qr(mat)

In [242]: r
Out[242]: 
array([[-4.0096,  5.1162, -2.9918, -4.5474, -4.0954],
       [ 0\.    , -1.2957,  1.123 , -5.4974,  0.3109],
       [ 0\.    ,  0\.    , -1.3738, 10.0454,  0.1552],
       [ 0\.    ,  0\.    ,  0\.    , -1.7988,  0.7472],
       [ 0\.    ,  0\.    ,  0\.    ,  0\.    ,  0.2717]])
```

表达式 `X.T.dot(X)` 计算 `X` 与其转置 `X.T` 的点积。

有关一些最常用线性代数函数的列表，请参见 表 4-7。

### 表 4-7. 常用的 numpy.linalg 函数

| 函数 | 描述 |
| --- | --- |
| `diag` | 将方阵的对角线（或非对角线）元素作为一维数组返回，或将一维数组转换为非对角线元素为零的方阵 |
| `dot` | 矩阵乘法 |
| `trace` | 计算对角线元素之和 |
| `det` | 计算矩阵行列式 |
| `eig` | 计算方阵的特征值和特征向量 |
| `inv` | 计算方阵的逆矩阵 |
| `pinv` | 计算矩阵的 Moore-Penrose 伪逆 |
| `qr` | 计算 QR 分解 |
| `svd` | 计算奇异值分解 (SVD) |
| `solve` | 求解线性方程组 Ax = b 中的 x，其中 A 是方阵 |
| `lstsq` | 计算 `Ax = b` 的最小二乘解 |

## 4.6 伪随机数生成

`numpy.random` 模块补充了 Python 内置的 `random` 模块，提供了从多种概率分布中高效生成整个样本值数组的函数。例如，你可以使用 `normal` 从标准正态分布中获取一个 4 × 4 的样本数组：

```
In [243]: samples = np.random.normal(size=(4, 4))

In [244]: samples
Out[244]: 
array([[-0.5816, -1.2604,  0.4646, -1.0702],
       [ 0.8042, -0.1567,  2.0104, -0.8871],
       [-0.9779, -0.2672,  0.4833, -0.4003],
       [ 0.4499,  0.3996, -0.1516, -2.5579]])
```

相比之下，Python 内置的 `random` 模块一次只采样一个值。从这个基准测试中可以看出，对于生成非常大的样本，`numpy.random` 的速度快了一个数量级以上：

```
In [245]: from random import normalvariate

In [246]: N = 1000000

In [247]: %timeit samples = [normalvariate(0, 1) for _ in range(N)]
1.07 s +- 14.5 ms per loop (mean +- std. dev. of 7 runs, 1 loop each)

In [248]: %timeit np.random.normal(size=N)
24.1 ms +- 1.64 ms per loop (mean +- std. dev. of 7 runs, 10 loops each)
```

我们称这些为*伪随机*数，因为它们是由一个基于随机数生成器*种子*的确定性行为算法生成的。你可以使用 `np.random.seed` 更改 NumPy 的随机数生成种子：

```
In [249]: np.random.seed(1234)
```

`numpy.random` 中的数据生成函数使用全局随机种子。为了避免全局状态，你可以使用 `numpy.random.RandomState` 创建一个与其他生成器隔离的随机数生成器：

```
In [250]: rng = np.random.RandomState(1234)

In [251]: rng.randn(10)
Out[251]: 
array([ 0.4714, -1.191 ,  1.4327, -0.3127, -0.7206,  0.8872,  0.8596,
       -0.6365,  0.0157, -2.2427])
```

有关 `numpy.random` 中可用函数的部分列表，请参见 表 4-8。我将在下一节中给出一些利用这些函数一次性生成大量样本数组能力的示例。

### 表 4-8. numpy.random 函数的部分列表

| 函数 | 描述 |
| --- | --- |
| `seed` | 为随机数生成器设置种子 |
| `permutation` | 返回序列的随机排列，或返回一个排列后的范围 |
| `shuffle` | 就地随机排列序列 |
| `rand` | 从均匀分布中抽取样本 |
| `randint` | 从给定的低到高范围内抽取随机整数 |
| `randn` | 从均值为 0、标准差为 1 的正态分布中抽取样本（类似 MATLAB 的接口） |
| `binomial` | 从二项分布中抽取样本 |
| `normal` | 从正态（高斯）分布中抽取样本 |
| `beta` | 从 beta 分布中抽取样本 |
| `chisquare` | 从卡方分布中抽取样本 |
| `gamma` | 从 gamma 分布中抽取样本 |
| `uniform` | 从均匀 [0, 1) 分布中抽取样本 |

## 4.7 示例：随机游走

[随机游走](https://en.wikipedia.org/wiki/Random_walk)的模拟提供了一个利用数组操作的说明性应用。让我们首先考虑一个从 0 开始、步长为 1 和 –1 且出现概率相等的简单随机游走。

以下是使用内置 `random` 模块实现一个包含 1,000 步的单次随机游走的纯 Python 方法：

```
In [252]: import random
   .....: position = 0
   .....: walk = [position]
   .....: steps = 1000
   .....: for i in range(steps):
   .....:     step = 1 if random.randint(0, 1) else -1
   .....:     position += step
   .....:     walk.append(position)
   .....:
```

有关其中一个随机游走的前 100 个值的示例图，请参见 图 4-4：

```
In [254]: plt.plot(walk[:100])
```

![](img/figure_random_walk1.png)

###### 图 4-4. 一个简单的随机游走



你可能会观察到，`walk` 是随机步长的累积和，可以作为一个数组表达式来计算。因此，我使用 `np.random` 模块一次性生成 1,000 次抛硬币的结果，将这些结果设为 1 和 –1，然后计算累积和：

```
In [256]: nsteps = 1000

In [257]: draws = np.random.randint(0, 2, size=nsteps)

In [258]: steps = np.where(draws > 0, 1, -1)

In [259]: walk = steps.cumsum()
```

由此，我们可以开始提取一些统计数据，比如随机游走轨迹的最小值和最大值：

```
In [260]: walk.min()
Out[260]: -3

In [261]: walk.max()
Out[261]: 31
```

一个更复杂的统计量是*首次穿越时间*，即随机游走达到某个特定值的步数。这里我们可能想知道，随机游走需要多长时间才能从原点 0 出发，在任一方向上至少移动 10 步。`np.abs(walk) >= 10` 给出了一个布尔数组，指示游走何时达到或超过 10，但我们想要的是*第一次*达到 10 或 –10 的索引。事实证明，我们可以使用 `argmax` 来计算这个值，它返回布尔数组中最大值（`True` 是最大值）的第一个索引：

```
In [262]: (np.abs(walk) >= 10).argmax()
Out[262]: 37
```

请注意，这里使用 `argmax` 并不总是高效的，因为它总是会完整扫描数组。在这个特殊情况下，一旦观察到 `True`，我们就知道它是最大值。

## 同时模拟多个随机游走

如果你的目标是模拟多个随机游走，比如 5,000 个，你可以对前面的代码进行微小的修改来生成所有的随机游走。如果传入一个 2 元组，`numpy.random` 函数将生成一个二维的抽样数组，我们可以计算每一行的累积和，从而一次性计算出所有 5,000 个随机游走：

```
In [263]: nwalks = 5000

In [264]: nsteps = 1000

In [265]: draws = np.random.randint(0, 2, size=(nwalks, nsteps)) # 0 or 1

In [266]: steps = np.where(draws > 0, 1, -1)

In [267]: walks = steps.cumsum(1)

In [268]: walks
Out[268]: 
array([[  1,   0,   1, ...,   8,   7,   8],
       [  1,   0,  -1, ...,  34,  33,  32],
       [  1,   0,  -1, ...,   4,   5,   4],
       ...,
       [  1,   2,   1, ...,  24,  25,  26],
       [  1,   2,   3, ...,  14,  13,  14],
       [ -1,  -2,  -3, ..., -24, -23, -22]])
```

现在，我们可以计算所有游走中获得的最大值和最小值：

```
In [269]: walks.max()
Out[269]: 138

In [270]: walks.min()
Out[270]: -133
```

在这些游走中，让我们计算达到 30 或 –30 的最小穿越时间。这有点棘手，因为并非所有 5,000 个游走都能达到 30。我们可以使用 `any` 方法来检查这一点：

```
In [271]: hits30 = (np.abs(walks) >= 30).any(1)

In [272]: hits30
Out[272]: array([False,  True, False, ..., False,  True, False])

In [273]: hits30.sum() # Number that hit 30 or -30
Out[273]: 3410
```

我们可以使用这个布尔数组来选择 `walks` 中实际穿越绝对值 30 水平的行，并沿轴 1 调用 `argmax` 来获取穿越时间：

```
In [274]: crossing_times = (np.abs(walks[hits30]) >= 30).argmax(1)

In [275]: crossing_times
Out[275]: array([735, 409, 253, ..., 327, 453, 447])
```

最后，我们计算平均最小穿越时间：

```
In [276]: crossing_times.mean()
Out[276]: 498.8897360703812
```

你可以尝试使用不同于等概率抛硬币的其他分布来生成步长。你只需要使用不同的随机数生成函数，比如 `normal` 来生成具有某个均值和标准差的正态分布步长：

```
In [277]: steps = np.random.normal(loc=0, scale=0.25,
   .....:                          size=(nwalks, nsteps))
```

> **注意**
>
> 请记住，这种向量化方法需要创建一个包含 `nwalks * nsteps` 个元素的数组，对于大规模模拟，这可能会占用大量内存。如果内存限制更严格，则需要采用不同的方法。

## 4.8 结论

虽然本书其余大部分内容将专注于使用 pandas 构建数据处理技能，但我们将继续以类似的基于数组的风格进行工作。在附录 A 中，我们将更深入地探讨 NumPy 的特性，以帮助你进一步发展数组计算技能。

# 第 5 章 pandas 入门

pandas 将是本书其余大部分内容中主要关注的工具。它包含旨在使 Python 中的数据清洗和分析变得快速而简单的数据结构和数据操作工具。pandas 通常与 NumPy 和 SciPy 等数值计算工具、statsmodels 和 scikit-learn 等分析库以及 matplotlib 等数据可视化库结合使用。pandas 采用了 NumPy 基于数组的计算风格的大部分精髓，特别是基于数组的函数和偏好不使用 `for` 循环进行数据处理。

虽然 pandas 从 NumPy 借鉴了许多编码风格，但最大的区别在于 pandas 是为处理表格型或异构数据而设计的。相比之下，NumPy 最适合处理同质类型的数值数组数据。

自 2010 年成为开源项目以来，pandas 已经发展成为一个相当庞大的库，适用于广泛的现实世界用例。开发者社区已增长到超过 2500 名不同的贡献者，他们在使用 pandas 解决日常数据问题的同时，也帮助构建了这个项目。pandas 活跃的开发者和用户社区是其成功的关键部分。

> **注意**
>
> 许多人不知道，自 2013 年以来，我并未积极参与 pandas 的日常开发；从那时起，它一直是一个完全由社区管理的项目。请务必将你的感谢传递给核心开发团队和所有贡献者，感谢他们的辛勤工作！

在本书的其余部分，我使用以下 pandas 导入约定：

```
In [1]: import pandas as pd
```

因此，无论何时你在代码中看到 `pd.`，它都指的是 pandas。你可能也会发现将 `Series` 和 `DataFrame` 导入本地命名空间会更容易，因为它们使用得非常频繁：

```
In [2]: from pandas import Series, DataFrame
```

## 5.1 pandas 数据结构简介

要开始使用 pandas，你需要熟悉它的两个主力数据结构：`Series` 和 `DataFrame`。虽然它们不是解决每个问题的通用解决方案，但它们为各种数据应用提供了坚实、易于使用的基础。

### Series

`Series` 是一个一维的类数组对象，包含一个值序列（类型与 NumPy 类型相似）和一个关联的数据标签数组，称为其*索引*。最简单的 `Series` 仅由一个数据数组构成：

```
In [13]: obj = pd.Series([4, 7, -5, 3])

In [14]: obj
Out[14]: 
0    4
1    7
2   -5
3    3
dtype: int64
```

交互式显示的 `Series` 的字符串表示形式在左侧显示索引，在右侧显示值。由于我们没有为数据指定索引，因此会创建一个默认索引，由整数 `0` 到 `N - 1`（其中 `N` 是数据的长度）组成。你可以通过 `Series` 的 `array` 和 `index` 属性分别获取其数组表示和索引对象：

```
In [15]: obj.array
Out[15]: 
<PandasArray>
[4, 7, -5, 3]
Length: 4, dtype: int64

In [16]: obj.index
Out[16]: RangeIndex(start=0, stop=4, step=1)
```

通常，我们希望创建一个带有索引的 `Series`，该索引用标签标识每个数据点：

```
In [17]: obj2 = pd.Series([4, 7, -5, 3], index=['d', 'b', 'a', 'c'])

In [18]: obj2
Out[18]: 
d    4
b    7
a   -5
c    3
dtype: int64

In [19]: obj2.index
Out[19]: Index(['d', 'b', 'a', 'c'], dtype='object')
```

与 NumPy 数组相比，你可以在选择单个值或一组值时使用索引中的标签：

```
In [20]: obj2['a']
Out[20]: -5

In [21]: obj2['d'] = 6

In [22]: obj2[['c', 'a', 'd']]
Out[22]: 
c    3
a   -5
d    6
dtype: int64
```



这里 `['c', 'a', 'd']` 被解释为一个索引列表，尽管它包含的是字符串而非整数。

使用 NumPy 函数或类 NumPy 操作（例如用布尔数组进行过滤、标量乘法或应用数学函数）将保留索引与值的关联：

```
In [23]: obj2[obj2 > 0]
Out[23]: 
d    6
b    7
c    3
dtype: int64

In [24]: obj2 * 2
Out[24]: 
d    12
b    14
a   -10
c     6
dtype: int64

In [25]: import numpy as np

In [26]: np.exp(obj2)
Out[26]: 
d     403.428793
b    1096.633158
a       0.006738
c      20.085537
dtype: float64
```

理解 Series 的另一种方式是将其视为一个固定长度的有序字典，因为它是索引值到数据值的映射。它可以在许多你可能使用字典的场景中使用：

```
In [27]: 'b' in obj2
Out[27]: True

In [28]: 'e' in obj2
Out[28]: False
```

如果你的数据包含在一个 Python 字典中，你可以通过传递该字典来创建一个 Series：

```
In [29]: sdata = {'Ohio': 35000, 'Texas': 71000, 'Oregon': 16000, 'Utah': 5000}

In [30]: obj3 = pd.Series(sdata)

In [31]: obj3
Out[31]: 
Ohio      35000
Texas     71000
Oregon    16000
Utah       5000
dtype: int64
```

当你只传递一个字典时，生成的 Series 中的索引将遵循字典 `keys` 方法的键顺序，这取决于键的插入顺序。你可以通过传递一个索引来覆盖此行为，该索引包含你希望在结果 Series 中出现的字典键顺序：

```
In [32]: states = ['California', 'Ohio', 'Oregon', 'Texas']

In [33]: obj4 = pd.Series(sdata, index=states)

In [34]: obj4
Out[34]: 
California        NaN
Ohio          35000.0
Oregon        16000.0
Texas         71000.0
dtype: float64
```

这里，`sdata` 中找到的三个值被放置在了相应的位置，但由于没有找到 `'California'` 的值，它显示为 `NaN`（非数字），在 pandas 中这被用来标记缺失值或 *NA* 值。由于 `'Utah'` 未包含在 `states` 中，它被排除在结果对象之外。

我将交替使用术语“缺失”、“NA”或“null”来指代缺失数据。应使用 pandas 中的 `isna` 和 `notna` 函数来检测缺失数据：

```
In [35]: pd.isna(obj4)
Out[35]: 
California     True
Ohio          False
Oregon        False
Texas         False
dtype: bool

In [36]: pd.notna(obj4)
Out[36]: 
California    False
Ohio           True
Oregon         True
Texas          True
dtype: bool
```

Series 也有这些作为实例方法：

```
In [37]: obj4.isna()
Out[37]: 
California     True
Ohio          False
Oregon        False
Texas         False
dtype: bool
```

我将在[后续链接]中更详细地讨论处理缺失数据。

Series 对许多应用来说一个有用的功能是，它在算术运算中会自动按索引标签对齐：

```
In [38]: obj3
Out[38]: 
Ohio      35000
Texas     71000
Oregon    16000
Utah       5000
dtype: int64

In [39]: obj4
Out[39]: 
California        NaN
Ohio          35000.0
Oregon        16000.0
Texas         71000.0
dtype: float64

In [40]: obj3 + obj4
Out[40]: 
California         NaN
Ohio           70000.0
Oregon         32000.0
Texas         142000.0
Utah               NaN
dtype: float64
```

数据对齐特性将在后面更详细地讨论。如果你有数据库经验，可以将其视为类似于连接操作。

Series 对象本身及其索引都有一个 `name` 属性，它与 pandas 的其他功能领域集成：

```
In [41]: obj4.name = 'population'

In [42]: obj4.index.name = 'state'

In [43]: obj4
Out[43]: 
state
California        NaN
Ohio          35000.0
Oregon        16000.0
Texas         71000.0
Name: population, dtype: float64
```

Series 的索引可以通过赋值就地更改：

```
In [44]: obj
Out[44]: 
0    4
1    7
2   -5
3    3
dtype: int64

In [45]: obj.index = ['Bob', 'Steve', 'Jeff', 'Ryan']

In [46]: obj
Out[46]: 
Bob      4
Steve    7
Jeff    -5
Ryan     3
dtype: int64
```

## DataFrame

DataFrame 表示一个矩形的数据表，并包含一个有序的、命名的列集合，每列可以是不同的值类型（数字、字符串、布尔值等）。DataFrame 既有行索引也有列索引；它可以被视为一个共享相同索引的 Series 字典。

### 注意

虽然 DataFrame 在物理上是二维的，但你可以使用它来表示更高维度的数据，采用表格格式，使用层次化索引，这是我们将要在[后续链接]中讨论的主题，也是 pandas 中一些更高级数据处理功能的组成部分。

构建 DataFrame 有许多方法，其中最常见的一种是从等长列表或 NumPy 数组的字典创建：

```
data = {'state': ['Ohio', 'Ohio', 'Ohio', 'Nevada', 'Nevada', 'Nevada'],
        'year': [2000, 2001, 2002, 2001, 2002, 2003],
        'pop': [1.5, 1.7, 3.6, 2.4, 2.9, 3.2]}
frame = pd.DataFrame(data)
```

生成的 DataFrame 将像 Series 一样自动分配索引，列则根据 `data` 中键的顺序放置（这取决于它们在 `dict` 中的插入顺序）：

```
In [48]: frame
Out[48]: 
    state  year  pop
0    Ohio  2000  1.5
1    Ohio  2001  1.7
2    Ohio  2002  3.6
3  Nevada  2001  2.4
4  Nevada  2002  2.9
5  Nevada  2003  3.2
```

### 注意

如果你使用的是 Jupyter notebook，pandas DataFrame 对象将显示为更易于浏览器查看的 HTML 表格。

对于大型 DataFrame，`head` 方法只选择前五行：

```
In [49]: frame.head()
Out[49]: 
    state  year  pop
0    Ohio  2000  1.5
1    Ohio  2001  1.7
2    Ohio  2002  3.6
3  Nevada  2001  2.4
4  Nevada  2002  2.9
```

如果你指定一个列序列，DataFrame 的列将按该顺序排列：

```
In [50]: pd.DataFrame(data, columns=['year', 'state', 'pop'])
Out[50]: 
   year   state  pop
0  2000    Ohio  1.5
1  2001    Ohio  1.7
2  2002    Ohio  3.6
3  2001  Nevada  2.4
4  2002  Nevada  2.9
5  2003  Nevada  3.2
```

如果你传递一个字典中不包含的列，它将在结果中显示为缺失值：

```
In [51]: frame2 = pd.DataFrame(data, columns=['year', 'state', 'pop', 'debt'],
   ....:                       index=['one', 'two', 'three', 'four',
   ....:                              'five', 'six'])

In [52]: frame2
Out[52]: 
       year   state  pop debt
one    2000    Ohio  1.5  NaN
two    2001    Ohio  1.7  NaN
three  2002    Ohio  3.6  NaN
four   2001  Nevada  2.4  NaN
five   2002  Nevada  2.9  NaN
six    2003  Nevada  3.2  NaN

In [53]: frame2.columns
Out[53]: Index(['year', 'state', 'pop', 'debt'], dtype='object')
```

DataFrame 中的列可以通过类似字典的表示法或通过属性检索为 Series：

```
In [54]: frame2['state']
Out[54]: 
one        Ohio
two        Ohio
three      Ohio
four     Nevada
five     Nevada
six      Nevada
Name: state, dtype: object

In [55]: frame2.year
Out[55]: 
one      2000
two      2001
three    2002
four     2001
five     2002
six      2003
Name: year, dtype: int64
```

### 注意

属性式访问（例如 `frame2.year`）和 IPython 中列名的制表符补全是为了方便而提供的。

`frame2[column]` 适用于任何列名，但 `frame2.column` 仅在列名是有效的 Python 变量名且不与 DataFrame 中的任何方法名冲突时才有效。

请注意，返回的 Series 与 DataFrame 具有相同的索引，并且它们的 `name` 属性已被适当设置。

行也可以通过位置或名称使用特殊的 `loc` 属性检索（后面会详细讨论）：

```
In [56]: frame2.loc['three']
Out[56]: 
year     2002
state    Ohio
pop       3.6
debt      NaN
Name: three, dtype: object
```

列可以通过赋值进行修改。例如，空的 `'debt'` 列可以被赋予一个标量值或一个值数组：



# DataFrame 操作与索引对象

## 列的赋值与删除

当你将列表或数组赋值给一列时，值的长度必须与 `DataFrame` 的长度匹配。如果你赋值一个 `Series`，它的标签将精确地与 `DataFrame` 的索引对齐，为任何不存在的索引值插入缺失值：

```python
In [57]: frame2['debt'] = 16.5

In [58]: frame2
Out[58]: 
       year   state  pop  debt
one    2000    Ohio  1.5  16.5
two    2001    Ohio  1.7  16.5
three  2002    Ohio  3.6  16.5
four   2001  Nevada  2.4  16.5
five   2002  Nevada  2.9  16.5
six    2003  Nevada  3.2  16.5

In [59]: frame2['debt'] = np.arange(6.)

In [60]: frame2
Out[60]: 
       year   state  pop  debt
one    2000    Ohio  1.5   0.0
two    2001    Ohio  1.7   1.0
three  2002    Ohio  3.6   2.0
four   2001  Nevada  2.4   3.0
five   2002  Nevada  2.9   4.0
six    2003  Nevada  3.2   5.0
```

```python
In [61]: val = pd.Series([-1.2, -1.5, -1.7], index=['two', 'four', 'five'])

In [62]: frame2['debt'] = val

In [63]: frame2
Out[63]: 
       year   state  pop  debt
one    2000    Ohio  1.5   NaN
two    2001    Ohio  1.7  -1.2
three  2002    Ohio  3.6   NaN
four   2001  Nevada  2.4  -1.5
five   2002  Nevada  2.9  -1.7
six    2003  Nevada  3.2   NaN
```

赋值一个不存在的列会创建一个新列。`del` 关键字可以像删除字典一样删除列。

作为 `del` 的一个例子，我首先添加一个新列，其中 `state` 列等于 `'Ohio'` 的布尔值：

```python
In [64]: frame2['eastern'] = frame2.state == 'Ohio'

In [65]: frame2
Out[65]: 
       year   state  pop  debt  eastern
one    2000    Ohio  1.5   NaN     True
two    2001    Ohio  1.7  -1.2     True
three  2002    Ohio  3.6   NaN     True
four   2001  Nevada  2.4  -1.5    False
five   2002  Nevada  2.9  -1.7    False
six    2003  Nevada  3.2   NaN    False
```

> **注意**
> 不能使用 `frame2.eastern` 语法创建新列。

然后可以使用 `del` 方法删除此列：

```python
In [66]: del frame2['eastern']

In [67]: frame2.columns
Out[67]: Index(['year', 'state', 'pop', 'debt'], dtype='object')
```

> **注意**
> 从 `DataFrame` 索引返回的列是底层数据的*视图*，而不是副本。因此，对 `Series` 的任何就地修改都会反映在 `DataFrame` 中。可以使用 `Series` 的 `copy` 方法显式复制该列。

## 从字典创建 DataFrame

另一种常见的数据形式是嵌套字典：

```python
In [68]: pop = {'Ohio': {2000: 1.5, 2001: 1.7, 2002: 3.6},
   ....:        'Nevada': {2001: 2.4, 2002: 2.9}}
```

如果将嵌套字典传递给 `DataFrame`，`pandas` 将把外层字典的键解释为列，内层键解释为行索引：

```python
In [69]: frame3 = pd.DataFrame(pop)

In [70]: frame3
Out[70]: 
      Ohio  Nevada
2000   1.5     NaN
2001   1.7     2.4
2002   3.6     2.9
```

你可以使用与 `NumPy` 数组类似的语法转置 `DataFrame`（交换行和列）：

```python
In [71]: frame3.T
Out[71]: 
        2000  2001  2002
Ohio     1.5   1.7   3.6
Nevada   NaN   2.4   2.9
```

> **警告**
> 请注意，如果列不都具有相同的数据类型，转置会丢弃列数据类型，因此转置然后再次转置可能会导致先前的类型信息丢失。在这种情况下，列会变成纯 `Python` 对象的数组。

内层字典的键被组合并排序以形成结果中的索引。如果指定了显式索引，则情况并非如此：

```python
In [72]: pd.DataFrame(pop, index=[2001, 2002, 2003])
Out[72]: 
      Ohio  Nevada
2001   1.7     2.4
2002   3.6     2.9
2003   NaN     NaN
```

`Series` 字典的处理方式大致相同：

```python
In [73]: pdata = {'Ohio': frame3['Ohio'][:-1],
   ....:          'Nevada': frame3['Nevada'][:2]}

In [74]: pd.DataFrame(pdata)
Out[74]: 
      Ohio  Nevada
2000   1.5     NaN
2001   1.7     2.4
```

有关可以传递给 `DataFrame` 构造函数的许多内容，请参见 表 5-1。

如果 `DataFrame` 的 `index` 和 `columns` 设置了 `name` 属性，这些也将被显示：

```python
In [75]: frame3.index.name = 'year'; frame3.columns.name = 'state'

In [76]: frame3
Out[76]: 
state  Ohio  Nevada
year               
2000    1.5     NaN
2001    1.7     2.4
2002    3.6     2.9
```

`DataFrame` 的 `to_numpy` 方法将 `DataFrame` 中包含的数据作为二维 `ndarray` 返回：

```python
In [77]: frame3.to_numpy()
Out[77]: 
array([[1.5, nan],
       [1.7, 2.4],
       [3.6, 2.9]])
```

如果 `DataFrame` 的列具有不同的数据类型，返回的数组的数据类型将被选择以适应所有列：

```python
In [78]: frame2.to_numpy()
Out[78]: 
array([[2000, 'Ohio', 1.5, nan],
       [2001, 'Ohio', 1.7, -1.2],
       [2002, 'Ohio', 3.6, nan],
       [2001, 'Nevada', 2.4, -1.5],
       [2002, 'Nevada', 2.9, -1.7],
       [2003, 'Nevada', 3.2, nan]], dtype=object)
```

**表 5-1. 可以传递给 `DataFrame` 构造函数的数据输入**

| 类型 | 说明 |
| --- | --- |
| 二维 `ndarray` | 数据矩阵，传递可选的行和列标签 |
| 数组、列表或元组的字典 | 每个序列成为 `DataFrame` 中的一列；所有序列必须具有相同的长度 |
| `NumPy` 结构化/记录数组 | 视为“数组字典”情况 |
| `Series` 字典 | 每个值成为一列；如果未传递显式索引，则每个 `Series` 的索引被联合以形成结果的行索引 |
| 字典的字典 | 每个内层字典成为一列；键被联合以形成行索引，如“`Series` 字典”情况 |
| 字典或 `Series` 列表 | 每个项成为 `DataFrame` 中的一行；字典键或 `Series` 索引的联合成为 `DataFrame` 的列标签 |
| 列表或元组列表 | 视为“二维 `ndarray`”情况 |
| 另一个 `DataFrame` | 使用 `DataFrame` 的索引，除非传递不同的索引 |
| `NumPy` MaskedArray | 类似于“二维 `ndarray`”情况，但掩码值在 `DataFrame` 结果中成为缺失值 |

## 索引对象

`pandas` 的 `Index` 对象负责保存轴标签和其他元数据（如轴名称）。在构造 `Series` 或 `DataFrame` 时使用的任何数组或其他标签序列都在内部转换为 `Index`：

```python
In [79]: obj = pd.Series(range(3), index=['a', 'b', 'c'])

In [80]: index = obj.index

In [81]: index
Out[81]: Index(['a', 'b', 'c'], dtype='object')

In [82]: index[1:]
Out[82]: Index(['b', 'c'], dtype='object')
```

`Index` 对象是不可变的，因此用户无法修改：

```python
index[1] = 'd'  # TypeError
```

不可变性使得在数据结构之间共享 `Index` 对象更安全：

```python
In [83]: labels = pd.Index(np.arange(3))

In [84]: labels
Out[84]: Int64Index([0, 1, 2], dtype='int64')

In [85]: obj2 = pd.Series([1.5, -2.5, 0], index=labels)

In [86]: obj2
Out[86]: 
0    1.5
1   -2.5
2    0.0
dtype: float64

In [87]: obj2.index is labels
Out[87]: True
```

> **注意**
> 一些用户不会经常利用索引提供的功能，但因为某些操作会产生包含索引数据的结果，所以理解它们的工作原理很重要。

除了像数组一样，`Index` 的行为也像一个固定大小的集合：

```python
In [88]: frame3
Out[88]: 
state  Ohio  Nevada
year               
2000    1.5     NaN
2001    1.7     2.4
2002    3.6     2.9

In [89]: frame3.columns
Out[89]: Index(['Ohio', 'Nevada'], dtype='object', name='state')

In [90]: 'Ohio' in frame3.columns
Out[90]: True

In [91]: 2003 in frame3.index
Out[91]: False
```

与 `Python` 集合不同，`pandas Index` 可以包含重复的标签：

```python
In [92]: dup_labels = pd.Index(['foo', 'foo', 'bar', 'bar'])

In [93]: dup_labels
Out[93]: Index(['foo', 'foo', 'bar', 'bar'], dtype='object')
```

使用重复标签的选择将选择该标签的所有出现。

每个 `Index` 都有许多用于集合逻辑的方法和属性，这些方法和属性回答了关于其包含数据的其他常见问题。一些有用的方法总结在 表 5-2 中。



表 5-2\. 部分 Index 方法与属性

| 方法 | 描述 |
| --- | --- |
| `append` | 与额外的 Index 对象进行连接，生成一个新的 Index |
| `difference` | 计算集合差集，并以 Index 形式返回 |
| `intersection` | 计算集合交集 |
| `union` | 计算集合并集 |
| `isin` | 计算布尔数组，指示每个值是否包含在传入的集合中 |
| `delete` | 计算新的 Index，删除索引 `i` 处的元素 |
| `drop` | 通过删除传入的值来计算新的 Index |
| `insert` | 通过在索引 `i` 处插入元素来计算新的 Index |
| `is_monotonic` | 如果每个元素都大于或等于前一个元素，则返回 `True` |
| `is_unique` | 如果 Index 没有重复值，则返回 `True` |
| `unique` | 计算 Index 中唯一值的数组 |

# 5.2 基本功能

本节将引导你了解与 Series 或 DataFrame 中包含的数据进行交互的基本机制。在接下来的章节中，我们将更深入地探讨使用 pandas 进行数据分析和操作的主题。本书并非旨在作为 pandas 库的详尽文档；相反，我们将专注于让你熟悉常用功能，而将不太常见（即更晦涩）的内容留给你通过阅读在线 pandas 文档来进一步学习。

## 重新索引

pandas 对象上的一个重要方法是 `reindex`，其含义是创建一个新对象，其中的值被重新排列以与新的索引对齐。考虑以下示例：

```
In [94]: obj = pd.Series([4.5, 7.2, -5.3, 3.6], index=['d', 'b', 'a', 'c'])

In [95]: obj
Out[95]: 
d    4.5
b    7.2
a   -5.3
c    3.6
dtype: float64
```

在该 Series 上调用 `reindex` 会根据新索引重新排列数据，如果任何索引值原本不存在，则会引入缺失值：

```
In [96]: obj2 = obj.reindex(['a', 'b', 'c', 'd', 'e'])

In [97]: obj2
Out[97]: 
a   -5.3
b    7.2
c    3.6
d    4.5
e    NaN
dtype: float64
```

对于像时间序列这样的有序数据，在重新索引时可能需要进行一些插值或值填充。`method` 选项允许我们这样做，使用诸如 `ffill` 之类的方法，它会向前填充值：

```
In [98]: obj3 = pd.Series(['blue', 'purple', 'yellow'], index=[0, 2, 4])

In [99]: obj3
Out[99]: 
0      blue
2    purple
4    yellow
dtype: object

In [100]: obj3.reindex(range(6), method='ffill')
Out[100]: 
0      blue
1      blue
2    purple
3    purple
4    yellow
5    yellow
dtype: object
```

对于 DataFrame，`reindex` 可以改变（行）索引、列或两者。当只传入一个序列时，它会对结果中的行进行重新索引：

```
In [101]: frame = pd.DataFrame(np.arange(9).reshape((3, 3)),
   .....:                      index=['a', 'c', 'd'],
   .....:                      columns=['Ohio', 'Texas', 'California'])

In [102]: frame
Out[102]: 
   Ohio  Texas  California
a     0      1           2
c     3      4           5
d     6      7           8

In [103]: frame2 = frame.reindex(['a', 'b', 'c', 'd'])

In [104]: frame2
Out[104]: 
   Ohio  Texas  California
a   0.0    1.0         2.0
b   NaN    NaN         NaN
c   3.0    4.0         5.0
d   6.0    7.0         8.0
```

可以使用 `columns` 关键字对列进行重新索引：

```
In [105]: states = ['Texas', 'Utah', 'California']

In [106]: frame.reindex(columns=states)
Out[106]: 
   Texas  Utah  California
a      1   NaN           2
c      4   NaN           5
d      7   NaN           8
```

有关 `reindex` 参数的更多信息，请参见 表 5-3。

正如我们稍后将探讨的，你也可以使用 `loc` 运算符进行重新索引，许多用户更喜欢始终采用这种方式。这仅在所有新索引标签都已存在于 DataFrame 中时有效（而 `reindex` 会为新标签插入缺失数据）：

```
In [107]: frame.loc[['a', 'c', 'd'], ['Texas', 'California']]
Out[107]: 
   Texas  California
a      1           2
c      4           5
d      7           8
```

表 5-3\. reindex 函数参数

| 参数 | 描述 |
| --- | --- |
| `labels` | 用作索引的新序列。可以是 Index 实例或任何其他类似序列的 Python 数据结构。Index 将按原样使用，不会进行任何复制。 |
| `axis` | 要重新索引的轴，可以是 `'index'`（行）或 `'columns'`。默认为 `'index'`。你也可以使用 `reindex(index=new_labels)` 或 `reindex(columns=new_labels)`。 |
| `method` | 插值（填充）方法；`'ffill'` 向前填充，而 `'bfill'` 向后填充。 |
| `fill_value` | 通过重新索引引入缺失数据时使用的替代值。当你希望不存在的标签在结果中具有空值时，使用 `fill_value='missing'`（默认行为）。 |
| `limit` | 向前或向后填充时，要填充的最大间隔大小（以元素数量计）。 |
| `tolerance` | 向前或向后填充时，对于不精确匹配，要填充的最大间隔大小（以绝对数值距离计）。 |
| `level` | 在 MultiIndex 的级别上匹配简单 Index；否则选择子集。 |
| `copy` | 如果为 `True`，即使新索引等同于旧索引，也始终复制底层数据；如果为 `False`，当索引等同时则不复制数据。 |

## 从轴上删除条目

如果你已经拥有一个不包含这些条目的索引数组或列表，那么从轴上删除一个或多个条目很容易。由于这可能需要一些数据整理和集合逻辑，`drop` 方法将返回一个新对象，其中从轴上删除了指定的值或值：

```
In [108]: obj = pd.Series(np.arange(5.), index=['a', 'b', 'c', 'd', 'e'])

In [109]: obj
Out[109]: 
a    0.0
b    1.0
c    2.0
d    3.0
e    4.0
dtype: float64

In [110]: new_obj = obj.drop('c')

In [111]: new_obj
Out[111]: 
a    0.0
b    1.0
d    3.0
e    4.0
dtype: float64

In [112]: obj.drop(['d', 'c'])
Out[112]: 
a    0.0
b    1.0
e    4.0
dtype: float64
```

对于 DataFrame，可以从任一轴删除索引值。为了说明这一点，我们首先创建一个示例 DataFrame：

```
In [113]: data = pd.DataFrame(np.arange(16).reshape((4, 4)),
   .....:                     index=['Ohio', 'Colorado', 'Utah', 'New York'],
   .....:                     columns=['one', 'two', 'three', 'four'])

In [114]: data
Out[114]: 
          one  two  three  four
Ohio        0    1      2     3
Colorado    4    5      6     7
Utah        8    9     10    11
New York   12   13     14    15
```

使用标签序列调用 `drop` 将从行标签（轴 0）中删除值：

```
In [115]: data.drop(['Colorado', 'Ohio'])
Out[115]: 
          one  two  three  four
Utah        8    9     10    11
New York   12   13     14    15
```

你可以通过传递 `axis=1` 或 `axis='columns'` 来从列中删除值：

```
In [116]: data.drop('two', axis=1)
Out[116]: 
          one  three  four
Ohio        0      2     3
Colorado    4      6     7
Utah        8     10    11
New York   12     14    15

In [117]: data.drop(['two', 'four'], axis='columns')
Out[117]: 
          one  three
Ohio        0      2
Colorado    4      6
Utah        8     10
New York   12     14
```

许多像 `drop` 这样修改 Series 或 DataFrame 大小或形状的函数，可以*就地*操作对象而不返回新对象：

```
In [118]: obj.drop('c', inplace=True)

In [119]: obj
Out[119]: 
a    0.0
b    1.0
d    3.0
e    4.0
dtype: float64
```

请小心使用 `inplace`，因为它会销毁任何被删除的数据。如果我们能回到过去，我们可能会选择在许多函数中不提供就地操作选项。

## 索引、选择与过滤

Series 索引（`obj[...]`）的工作方式类似于 NumPy 数组索引，不同之处在于你可以使用 Series 的索引值而不仅仅是整数。以下是一些示例：




# Pandas 数据索引与选择

## Series 数据选择

你可以通过标签选择数据，但更推荐使用特殊的 `loc` 运算符来选择索引值：

```python
In [120]: obj = pd.Series(np.arange(4.), index=['a', 'b', 'c', 'd'])

In [121]: obj
Out[121]: 
a    0.0
b    1.0
c    2.0
d    3.0
dtype: float64

In [122]: obj['b']
Out[122]: 1.0

In [123]: obj[1]
Out[123]: 1.0

In [124]: obj[2:4]
Out[124]: 
c    2.0
d    3.0
dtype: float64

In [125]: obj[['b', 'a', 'd']]
Out[125]: 
b    1.0
a    0.0
d    3.0
dtype: float64

In [126]: obj[[1, 3]]
Out[126]: 
b    1.0
d    3.0
dtype: float64

In [127]: obj[obj < 2]
Out[127]: 
a    0.0
b    1.0
dtype: float64
```

推荐使用 `loc` 的原因是，使用 `[]` 索引时对整数的处理方式不同。常规的 `[]` 索引在索引包含整数时会将整数视为标签，因此行为会因索引的数据类型而异。例如：

```python
In [128]: obj.loc[['b', 'a', 'd']]
Out[128]: 
b    1.0
a    0.0
d    3.0
dtype: float64
```

```python
In [129]: obj1 = pd.Series([1, 2, 3], index=[2, 0, 1])

In [130]: obj2 = pd.Series([1, 2, 3], index=['a', 'b', 'c'])

In [131]: obj1
Out[131]: 
2    1
0    2
1    3
dtype: int64

In [132]: obj2
Out[132]: 
a    1
b    2
c    3
dtype: int64

In [133]: obj1[[0, 1, 2]]
Out[133]: 
0    2
1    3
2    1
dtype: int64

In [134]: obj2[[0, 1, 2]]
Out[134]: 
a    1
b    2
c    3
dtype: int64
```

使用 `loc` 时，表达式 `obj.loc[[0, 1, 2]]` 在索引不包含整数时会失败：

```python
In [135]: obj1.loc[[0, 1, 2]]
Out[135]: 
0    2
1    3
2    1
dtype: int64
```

由于 `loc` 运算符仅使用标签进行索引，因此还有一个 `iloc` 运算符，它仅使用整数进行索引，无论索引是否包含整数，都能保持一致的行为：

```python
In [136]: obj1.iloc[[0, 1, 2]]
Out[136]: 
2    1
0    2
1    3
dtype: int64

In [137]: obj2.iloc[[0, 1, 2]]
Out[137]: 
a    1
b    2
c    3
dtype: int64
```

你也可以使用标签进行切片，但它的行为与普通的 Python 切片不同，因为端点是包含在内的：

```python
In [138]: obj.loc['b':'c']
Out[138]: 
b    1.0
c    2.0
dtype: float64
```

使用这些方法进行 *设置* 会修改 Series 的相应部分：

```python
In [139]: obj.loc['b':'c'] = 5

In [140]: obj
Out[140]: 
a    0.0
b    5.0
c    5.0
d    3.0
dtype: float64
```

## DataFrame 数据选择

对 DataFrame 进行索引是为了检索一个或多个列，可以使用单个值或序列：

```python
In [141]: data = pd.DataFrame(np.arange(16).reshape((4, 4)),
   .....:                     index=['Ohio', 'Colorado', 'Utah', 'New York'],
   .....:                     columns=['one', 'two', 'three', 'four'])

In [142]: data
Out[142]: 
          one  two  three  four
Ohio        0    1      2     3
Colorado    4    5      6     7
Utah        8    9     10    11
New York   12   13     14    15

In [143]: data['two']
Out[143]: 
Ohio         1
Colorado     5
Utah         9
New York    13
Name: two, dtype: int64

In [144]: data[['three', 'one']]
Out[144]: 
          three  one
Ohio          2    0
Colorado      6    4
Utah         10    8
New York     14   12
```

这种索引方式有一些特殊情况。首先，使用布尔数组进行切片或选择数据：

```python
In [145]: data[:2]
Out[145]: 
          one  two  three  four
Ohio        0    1      2     3
Colorado    4    5      6     7

In [146]: data[data['three'] > 5]
Out[146]: 
          one  two  three  four
Colorado    4    5      6     7
Utah        8    9     10    11
New York   12   13     14    15
```

行选择语法 `data[:2]` 是一种便捷方式。向 `[]` 运算符传递单个元素或列表会选择列。

另一个用例是使用布尔 DataFrame 进行索引，例如由标量比较产生的布尔 DataFrame：

```python
In [147]: data < 5
Out[147]: 
            one    two  three   four
Ohio       True   True   True   True
Colorado   True  False  False  False
Utah      False  False  False  False
New York  False  False  False  False

In [148]: data[data < 5] = 0

In [149]: data
Out[149]: 
          one  two  three  four
Ohio        0    0      0     0
Colorado    0    5      6     7
Utah        8    9     10    11
New York   12   13     14    15
```

### 使用 loc 和 iloc 选择 DataFrame

与 Series 类似，DataFrame 也有特殊的 `loc` 和 `iloc` 运算符，分别用于基于标签和基于整数的索引。由于 DataFrame 是二维的，你可以使用类似 NumPy 的表示法，通过轴标签 (`loc`) 或整数 (`iloc`) 选择行和列的子集。

首先，让我们通过标签选择单行和多列：

```python
In [150]: data.loc['Colorado', ['two', 'three']]
Out[150]: 
two      5
three    6
Name: Colorado, dtype: int64
```

然后，我们将使用 `iloc` 通过整数执行一些类似的选择：

```python
In [151]: data.iloc[2, [3, 0, 1]]
Out[151]: 
four    11
one      8
two      9
Name: Utah, dtype: int64

In [152]: data.iloc[2]
Out[152]: 
one       8
two       9
three    10
four     11
Name: Utah, dtype: int64

In [153]: data.iloc[[1, 2], [3, 0, 1]]
Out[153]: 
          four  one  two
Colorado     7    0    5
Utah        11    8    9
```

这两个索引函数除了支持单个标签或标签列表外，还支持切片：

```python
In [154]: data.loc[:'Utah', 'two']
Out[154]: 
Ohio        0
Colorado    5
Utah        9
Name: two, dtype: int64

In [155]: data.iloc[:, :3][data.three > 5]
Out[155]: 
          one  two  three
Colorado    0    5      6
Utah        8    9     10
New York   12   13     14
```

因此，有多种方法可以选择和重新排列 pandas 对象中包含的数据。对于 DataFrame，表 5-4 提供了许多方法的简要总结。正如你稍后将看到的，还有许多其他选项可用于处理层次化索引。

**表 5-4\. DataFrame 索引选项**

| 类型 | 说明 |
| --- | --- |
| `df[val]` | 从 DataFrame 中选择单列或列序列；特殊情况便捷方式：布尔数组（过滤行）、切片（切片行）或布尔 DataFrame（根据某些条件设置值） |
| `df.loc[val]` | 通过标签从 DataFrame 中选择单行或行子集 |
| `df.loc[:, val]` | 通过标签选择单列或列子集 |
| `df.loc[val1, val2]` | 通过标签同时选择行和列 |
| `df.iloc[where]` | 通过整数位置从 DataFrame 中选择单行或行子集 |
| `df.iloc[:, where]` | 通过整数位置选择单列或列子集 |
| `df.iloc[where_i, where_j]` | 通过整数位置同时选择行和列 |
| `df.at[label_i, label_j]` | 通过行和列标签选择单个标量值 |
| `df.iat[i, j]` | 通过行和列位置（整数）选择单个标量值 |
| `reindex` 方法 | 通过标签选择行或列 |
| `get_value, set_value` 方法 | 通过行和列标签选择单个值 |

## 整数索引的陷阱

使用整数索引的 pandas 对象时，由于与内置 Python 数据结构（如列表和元组）的索引语义存在一些差异，这常常会让新用户感到困惑。例如，你可能不期望以下代码会生成错误：

```python
ser = pd.Series(np.arange(3.))
ser
ser[-1]
```

在这种情况下，pandas 可以“回退”到整数索引，但通常很难做到这一点而不引入细微的错误。这里我们有一个包含 0、1、2 的索引，但推断用户想要什么（基于标签的索引还是基于位置的索引）是困难的：

```python
In [157]: ser
Out[157]: 
0    0.0
1    1.0
2    2.0
dtype: float64
```

另一方面，对于非整数索引，不存在歧义的可能性：

```python
In [158]: ser2 = pd.Series(np.arange(3.), index=['a', 'b', 'c'])

In [159]: ser2[-1]
Out[159]: 2.0
```




如果你有一个包含整数的轴索引，数据选择将始终以标签为导向。正如我上面所说，如果你使用 `loc`（基于标签）或 `iloc`（基于整数），你将得到你想要的结果：

```
In [160]: ser[-1]
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
/miniconda/envs/book-env/lib/python3.8/site-packages/pandas/core/indexes/range.py
 in get_loc(self, key, method, tolerance)
    350                 try:
--> 351                     return self._range.index(new_key)
    352                 except ValueError as err:
ValueError: -1 is not in range
The above exception was the direct cause of the following exception:
KeyError                                  Traceback (most recent call last)
<ipython-input-160-44969a759c20> in <module>
----> 1 ser[-1]
/miniconda/envs/book-env/lib/python3.8/site-packages/pandas/core/series.py in __g
etitem__(self, key)
    822 
    823         elif key_is_scalar:
--> 824             return self._get_value(key)
    825 
    826         if is_hashable(key):
/miniconda/envs/book-env/lib/python3.8/site-packages/pandas/core/series.py in _ge
t_value(self, label, takeable)
    930 
    931         # Similar to Index.get_value, but we do not fall back to position
al
--> 932         loc = self.index.get_loc(label)
    933         return self.index._get_values_for_loc(self, loc, label)
    934 
/miniconda/envs/book-env/lib/python3.8/site-packages/pandas/core/indexes/range.py
 in get_loc(self, key, method, tolerance)
    351                     return self._range.index(new_key)
    352                 except ValueError as err:
--> 353                     raise KeyError(key) from err
    354             raise KeyError(key)
    355         return super().get_loc(key, method=method, tolerance=tolerance)
KeyError: -1

In [161]: ser.iloc[-1]
Out[161]: 2.0
```

另一方面，使用整数进行切片始终以整数为导向：

```
In [162]: ser[:2]
Out[162]: 
0    0.0
1    1.0
dtype: float64
```

## 算术运算与数据对齐

pandas 的一个重要特性（对某些应用而言）是不同索引对象之间算术运算的行为。当你将对象相加时，如果任何索引对不相同，结果中的相应索引将是索引对的并集。对于有数据库经验的用户来说，这类似于在索引标签上进行自动外连接。让我们看一个例子：

```
In [163]: s1 = pd.Series([7.3, -2.5, 3.4, 1.5], index=['a', 'c', 'd', 'e'])

In [164]: s2 = pd.Series([-2.1, 3.6, -1.5, 4, 3.1],
   .....:                index=['a', 'c', 'e', 'f', 'g'])

In [165]: s1
Out[165]: 
a    7.3
c   -2.5
d    3.4
e    1.5
dtype: float64

In [166]: s2
Out[166]: 
a   -2.1
c    3.6
e   -1.5
f    4.0
g    3.1
dtype: float64
```

将它们相加得到：

```
In [167]: s1 + s2
Out[167]: 
a    5.2
c    1.1
d    NaN
e    0.0
f    NaN
g    NaN
dtype: float64
```

内部数据对齐在不重叠的标签位置引入了缺失值。然后，缺失值将在进一步的算术计算中传播。

对于 DataFrame，对齐在行和列上都执行：

```
In [168]: df1 = pd.DataFrame(np.arange(9.).reshape((3, 3)), columns=list('bcd'),
   .....:                    index=['Ohio', 'Texas', 'Colorado'])

In [169]: df2 = pd.DataFrame(np.arange(12.).reshape((4, 3)), columns=list('bde'),
   .....:                    index=['Utah', 'Ohio', 'Texas', 'Oregon'])

In [170]: df1
Out[170]: 
            b    c    d
Ohio      0.0  1.0  2.0
Texas     3.0  4.0  5.0
Colorado  6.0  7.0  8.0

In [171]: df2
Out[171]: 
          b     d     e
Utah    0.0   1.0   2.0
Ohio    3.0   4.0   5.0
Texas   6.0   7.0   8.0
Oregon  9.0  10.0  11.0
```

将它们相加返回一个 DataFrame，其索引和列是每个 DataFrame 中索引和列的并集：

```
In [172]: df1 + df2
Out[172]: 
            b   c     d   e
Colorado  NaN NaN   NaN NaN
Ohio      3.0 NaN   6.0 NaN
Oregon    NaN NaN   NaN NaN
Texas     9.0 NaN  12.0 NaN
Utah      NaN NaN   NaN NaN
```

由于 `'c'` 和 `'e'` 列在两个 DataFrame 对象中都不存在，它们在结果中显示为全缺失值。标签不是两个对象共有的行也是如此。

如果你添加的 DataFrame 对象没有共同的列或行标签，结果将包含所有空值：

```
In [173]: df1 = pd.DataFrame({'A': [1, 2]})

In [174]: df2 = pd.DataFrame({'B': [3, 4]})

In [175]: df1
Out[175]: 
   A
0  1
1  2

In [176]: df2
Out[176]: 
   B
0  3
1  4

In [177]: df1 + df2
Out[177]: 
    A   B
0 NaN NaN
1 NaN NaN
```

### 带填充值的算术方法

在不同索引对象之间的算术运算中，你可能希望在某个轴标签在一个对象中存在而在另一个对象中不存在时，用一个特殊值（如 0）来填充。这里有一个例子，我们通过将 `np.nan` 赋值给它来将一个特定值设置为 NA（空值）：

```
In [178]: df1 = pd.DataFrame(np.arange(12.).reshape((3, 4)),
   .....:                    columns=list('abcd'))

In [179]: df2 = pd.DataFrame(np.arange(20.).reshape((4, 5)),
   .....:                    columns=list('abcde'))

In [180]: df2.loc[1, 'b'] = np.nan

In [181]: df1
Out[181]: 
     a    b     c     d
0  0.0  1.0   2.0   3.0
1  4.0  5.0   6.0   7.0
2  8.0  9.0  10.0  11.0

In [182]: df2
Out[182]: 
      a     b     c     d     e
0   0.0   1.0   2.0   3.0   4.0
1   5.0   NaN   7.0   8.0   9.0
2  10.0  11.0  12.0  13.0  14.0
3  15.0  16.0  17.0  18.0  19.0
```

将它们相加会导致不重叠的位置出现缺失值：

```
In [183]: df1 + df2
Out[183]: 
      a     b     c     d   e
0   0.0   2.0   4.0   6.0 NaN
1   9.0   NaN  13.0  15.0 NaN
2  18.0  20.0  22.0  24.0 NaN
3   NaN   NaN   NaN   NaN NaN
```

在 `df1` 上使用 `add` 方法，我传入 `df2` 和一个 `fill_value` 参数：

```
In [184]: df1.add(df2, fill_value=0)
Out[184]: 
      a     b     c     d     e
0   0.0   2.0   4.0   6.0   4.0
1   9.0   5.0  13.0  15.0   9.0
2  18.0  20.0  22.0  24.0  14.0
3  15.0  16.0  17.0  18.0  19.0
```

有关 Series 和 DataFrame 算术方法的列表，请参见 表 5-5。它们中的每一个都有一个以字母 `r` 开头的对应方法，其参数是翻转的。因此，以下两条语句是等价的：

```
In [185]: 1 / df1
Out[185]: 
       a         b         c         d
0    inf  1.000000  0.500000  0.333333
1  0.250  0.200000  0.166667  0.142857
2  0.125  0.111111  0.100000  0.090909

In [186]: df1.rdiv(1)
Out[186]: 
       a         b         c         d
0    inf  1.000000  0.500000  0.333333
1  0.250  0.200000  0.166667  0.142857
2  0.125  0.111111  0.100000  0.090909
```

类似地，当重新索引 Series 或 DataFrame 时，你也可以指定一个不同的填充值：

```
In [187]: df1.reindex(columns=df2.columns, fill_value=0)
Out[187]: 
     a    b     c     d  e
0  0.0  1.0   2.0   3.0  0
1  4.0  5.0   6.0   7.0  0
2  8.0  9.0  10.0  11.0  0
```

表 5-5. 灵活的算术方法

| 方法 | 描述 |
| --- | --- |
| `add, radd` | 加法 (+) 的方法 |
| `sub, rsub` | 减法 (-) 的方法 |
| `div, rdiv` | 除法 (/) 的方法 |
| `floordiv, rfloordiv` | 整除 (//) 的方法 |
| `mul, rmul` | 乘法 (*) 的方法 |
| `pow, rpow` | 求幂 (**) 的方法 |

### DataFrame 与 Series 之间的运算

与不同维度的 NumPy 数组一样，DataFrame 和 Series 之间的算术运算也是定义的。首先，作为一个启发性的例子，考虑一个二维数组与其一行之间的差异：



## 函数应用与映射

NumPy 的 ufunc（逐元素数组方法）同样适用于 pandas 对象：

```
In [203]: frame = pd.DataFrame(np.random.randn(4, 3), columns=list('bde'),
   .....:                      index=['Utah', 'Ohio', 'Texas', 'Oregon'])

In [204]: frame
Out[204]: 
               b         d         e
Utah   -0.204708  0.478943 -0.519439
Ohio   -0.555730  1.965781  1.393406
Texas   0.092908  0.281746  0.769023
Oregon  1.246435  1.007189 -1.296221

In [205]: np.abs(frame)
Out[205]: 
               b         d         e
Utah    0.204708  0.478943  0.519439
Ohio    0.555730  1.965781  1.393406
Texas   0.092908  0.281746  0.769023
Oregon  1.246435  1.007189  1.296221
```

另一个常见操作是将一维数组上的函数应用到每一列或每一行。DataFrame 的 `apply` 方法正是用于此目的：

```
In [206]: f = lambda x: x.max() - x.min()

In [207]: frame.apply(f)
Out[207]: 
b    1.802165
d    1.684034
e    2.689627
dtype: float64
```

这里，函数 `f`（计算 Series 最大值与最小值之差）在 `frame` 的每一列上被调用一次。结果是一个以 `frame` 的列作为其索引的 Series。

如果你向 `apply` 传递 `axis='columns'`，函数将改为在每一行上调用一次：

```
In [208]: frame.apply(f, axis='columns')
Out[208]: 
Utah      0.998382
Ohio      2.521511
Texas     0.676115
Oregon    2.542656
dtype: float64
```

许多最常见的数组统计方法（如 `sum` 和 `mean`）本身就是 DataFrame 的方法，因此使用 `apply` 并非必要。

传递给 `apply` 的函数不必返回标量值；它也可以返回一个包含多个值的 Series：

```
In [209]: def f(x):
   .....:     return pd.Series([x.min(), x.max()], index=['min', 'max'])

In [210]: frame.apply(f)
Out[210]: 
            b         d         e
min -0.555730  0.281746 -1.296221
max  1.246435  1.965781  1.393406
```

也可以使用逐元素的 Python 函数。假设你想从 `frame` 中的每个浮点值计算一个格式化的字符串。你可以使用 `applymap` 来实现：

```
In [211]: format = lambda x: '%.2f' % x

In [212]: frame.applymap(format)
Out[212]: 
            b     d      e
Utah    -0.20  0.48  -0.52
Ohio    -0.56  1.97   1.39
Texas    0.09  0.28   0.77
Oregon   1.25  1.01  -1.30
```

之所以命名为 `applymap`，是因为 Series 有一个用于应用逐元素函数的 `map` 方法：

```
In [213]: frame['e'].map(format)
Out[213]: 
Utah      -0.52
Ohio       1.39
Texas      0.77
Oregon    -1.30
Name: e, dtype: object
```

## 排序与排名

按某个标准对数据集进行排序是另一个重要的内置操作。要按行或列索引进行字典序排序，请使用 `sort_index` 方法，它返回一个新的、已排序的对象：

```
In [214]: obj = pd.Series(range(4), index=['d', 'a', 'b', 'c'])

In [215]: obj.sort_index()
Out[215]: 
a    1
b    2
c    3
d    0
dtype: int64
```

对于 DataFrame，你可以按任一轴的索引进行排序：

```
In [216]: frame = pd.DataFrame(np.arange(8).reshape((2, 4)),
   .....:                      index=['three', 'one'],
   .....:                      columns=['d', 'a', 'b', 'c'])

In [217]: frame.sort_index()
Out[217]: 
       d  a  b  c
one    4  5  6  7
three  0  1  2  3

In [218]: frame.sort_index(axis=1)
Out[218]: 
       a  b  c  d
three  1  2  3  0
one    5  6  7  4
```

数据默认按升序排序，但也可以按降序排序：

```
In [219]: frame.sort_index(axis=1, ascending=False)
Out[219]: 
       d  c  b  a
three  0  3  2  1
one    4  7  6  5
```

要按值对 Series 进行排序，请使用其 `sort_values` 方法：

```
In [220]: obj = pd.Series([4, 7, -3, 2])

In [221]: obj.sort_values()
Out[221]: 
2   -3
3    2
0    4
1    7
dtype: int64
```

默认情况下，任何缺失值都会被排序到 Series 的末尾：

```
In [222]: obj = pd.Series([4, np.nan, 7, np.nan, -3, 2])

In [223]: obj.sort_values()
Out[223]: 
4   -3.0
5    2.0
0    4.0
2    7.0
1    NaN
3    NaN
dtype: float64
```

对 DataFrame 排序时，你可以使用一列或多列的数据作为排序键。为此，请将一个或多个列名传递给 `sort_values` 的 `by` 选项：

```
In [224]: frame = pd.DataFrame({'b': [4, 7, -3, 2], 'a': [0, 1, 0, 1]})

In [225]: frame
Out[225]: 
   b  a
0  4  0
1  7  1
2 -3  0
3  2  1

In [226]: frame.sort_values(by='b')
Out[226]: 
   b  a
2 -3  0
3  2  1
0  4  0
1  7  1
```

要按多列排序，请传递一个名称列表：

```
In [227]: frame.sort_values(by=['a', 'b'])
Out[227]: 
   b  a
2 -3  0
0  4  0
3  2  1
1  7  1
```

*排名*会为数组中的有效数据点分配从 1 到数据点数量的排名。Series 和 DataFrame 的 `rank` 方法是查看排名的地方；默认情况下，`rank` 通过为每个组分配平均排名来处理并列情况：

```
In [228]: obj = pd.Series([7, -5, 7, 4, 2, 0, 4])

In [229]: obj.rank()
Out[229]: 
0    6.5
1    1.0
2    6.5
3    4.5
4    3.0
5    2.0
6    4.5
dtype: float64
```

排名也可以根据数据中观察到的顺序来分配：

```
In [230]: obj.rank(method='first')
Out[230]: 
0    6.0
1    1.0
2    7.0
3    4.0
4    3.0
5    2.0
6    5.0
dtype: float64
```

这里，条目 0 和 2 没有使用平均排名 6.5，而是被设置为 6 和 7，因为标签 0 在数据中先于标签 2 出现。

你也可以按降序进行排名：



# 为并列值分配组内最大排名

```python
In [231]: obj.rank(ascending=False, method='max')
Out[231]: 
0    2.0
1    7.0
2    2.0
3    4.0
4    5.0
5    6.0
6    4.0
dtype: float64
```

有关可用的并列值处理方法列表，请参阅表 5-6。

DataFrame 可以按行或按列计算排名：

```python
In [232]: frame = pd.DataFrame({'b': [4.3, 7, -3, 2], 'a': [0, 1, 0, 1],
   .....:                       'c': [-2, 5, 8, -2.5]})

In [233]: frame
Out[233]: 
     b  a    c
0  4.3  0 -2.0
1  7.0  1  5.0
2 -3.0  0  8.0
3  2.0  1 -2.5

In [234]: frame.rank(axis='columns')
Out[234]: 
     b    a    c
0  3.0  2.0  1.0
1  3.0  1.0  2.0
2  1.0  2.0  3.0
3  3.0  2.0  1.0
```

表 5-6. `rank` 的并列值处理方法

| 方法 | 描述 |
| --- | --- |
| `'average'` | 默认：为相等组中的每个条目分配平均排名 |
| `'min'` | 使用整个组的最小排名 |
| `'max'` | 使用整个组的最大排名 |
| `'first'` | 按照数据中值出现的顺序分配排名 |
| `'dense'` | 类似于 `method='min'`，但排名在组之间总是增加 1，而不是组中相等元素的数量 |

## 具有重复标签的轴索引

到目前为止，我们看到的所有示例都具有唯一的轴标签（索引值）。虽然许多 pandas 函数（如 `reindex`）要求标签是唯一的，但这并非强制性的。让我们考虑一个具有重复索引的小型 Series：

```python
In [235]: obj = pd.Series(range(5), index=['a', 'a', 'b', 'b', 'c'])

In [236]: obj
Out[236]: 
a    0
a    1
b    2
b    3
c    4
dtype: int64
```

索引的 `is_unique` 属性可以告诉你其标签是否唯一：

```python
In [237]: obj.index.is_unique
Out[237]: False
```

数据选择是处理重复标签时行为差异的主要方面之一。索引具有多个条目的标签会返回一个 Series，而单个条目则返回一个标量值：

```python
In [238]: obj['a']
Out[238]: 
a    0
a    1
dtype: int64

In [239]: obj['c']
Out[239]: 4
```

这可能会使你的代码更复杂，因为索引的输出类型可能因标签是否重复而异。

同样的逻辑也适用于 DataFrame 中的行索引：

```python
In [240]: df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'a', 'b', 'b', 'c'
])

In [241]: df
Out[241]: 
          0         1         2
a  0.274992  0.228913  1.352917
a  0.886429 -2.001637 -0.371843
b  1.669025 -0.438570 -0.539741
b  0.476985  3.248944 -1.021228
c -0.577087  0.124121  0.302614

In [242]: df.loc['b']
Out[242]: 
          0         1         2
b  1.669025 -0.438570 -0.539741
b  0.476985  3.248944 -1.021228

In [243]: df.loc['c']
Out[243]: 
0   -0.577087
1    0.124121
2    0.302614
Name: c, dtype: float64
```

# 5.3 汇总和计算描述性统计

pandas 对象配备了一组常见的数学和统计方法。其中大多数属于*归约*或*汇总统计*的范畴，这些方法从 Series 或 DataFrame 的行或列中提取单个值（如总和或均值）或一系列值。与 NumPy 数组上的类似方法相比，它们内置了对缺失数据的处理。考虑一个小型 DataFrame：

```python
In [244]: df = pd.DataFrame([[1.4, np.nan], [7.1, -4.5],
   .....:                    [np.nan, np.nan], [0.75, -1.3]],
   .....:                   index=['a', 'b', 'c', 'd'],
   .....:                   columns=['one', 'two'])

In [245]: df
Out[245]: 
    one  two
a  1.40  NaN
b  7.10 -4.5
c   NaN  NaN
d  0.75 -1.3
```

调用 DataFrame 的 `sum` 方法会返回一个包含列总和的 Series：

```python
In [246]: df.sum()
Out[246]: 
one    9.25
two   -5.80
dtype: float64
```

传递 `axis='columns'` 或 `axis=1` 则会按列求和：

```python
In [247]: df.sum(axis='columns')
Out[247]: 
a    1.40
b    2.60
c    0.00
d   -0.55
dtype: float64
```

当整行或整列包含所有 NA 值时，总和为 0。可以通过 `skipna` 选项禁用此行为：

```python
In [248]: df.sum(axis='columns', skipna=False)
Out[248]: 
a     NaN
b    2.60
c     NaN
d   -0.55
dtype: float64
```

某些聚合函数，如 `mean`，需要至少一个非 NA 值才能产生数值结果，因此我们有：

```python
In [249]: df.mean(axis='columns')
Out[249]: 
a    1.400
b    1.300
c      NaN
d   -0.275
dtype: float64
```

有关每种归约方法的常见选项列表，请参阅表 5-7。

表 5-7. 归约方法的选项

| 方法 | 描述 |
| --- | --- |
| `axis` | 要归约的轴；0 表示 DataFrame 的行，1 表示列 |
| `skipna` | 排除缺失值；默认为 `True` |
| `level` | 如果轴是分层索引（MultiIndex），则按级别分组归约 |

一些方法，如 `idxmin` 和 `idxmax`，返回间接统计量，例如达到最小值或最大值的索引值：

```python
In [250]: df.idxmax()
Out[250]: 
one    b
two    d
dtype: object
```

其他方法是*累积*的：

```python
In [251]: df.cumsum()
Out[251]: 
    one  two
a  1.40  NaN
b  8.50 -4.5
c   NaN  NaN
d  9.25 -5.8
```

另一类方法既不是归约也不是累积。`describe` 就是一个这样的例子，它一次性生成多个汇总统计量：

```python
In [252]: df.describe()
Out[252]: 
            one       two
count  3.000000  2.000000
mean   3.083333 -2.900000
std    3.493685  2.262742
min    0.750000 -4.500000
25%    1.075000 -3.700000
50%    1.400000 -2.900000
75%    4.250000 -2.100000
max    7.100000 -1.300000
```

对于非数值数据，`describe` 会产生替代的汇总统计：

```python
In [253]: obj = pd.Series(['a', 'a', 'b', 'c'] * 4)

In [254]: obj.describe()
Out[254]: 
count     16
unique     3
top        a
freq       8
dtype: object
```

有关汇总统计和相关方法的完整列表，请参阅表 5-8。

表 5-8. 描述性和汇总统计

| 方法 | 描述 |
| --- | --- |
| `count` | 非 NA 值的数量 |
| `describe` | 计算 Series 或每个 DataFrame 列的汇总统计集 |
| `min, max` | 计算最小值和最大值 |
| `argmin, argmax` | 分别计算获得最小值或最大值的索引位置（整数） |
| `idxmin, idxmax` | 分别计算获得最小值或最大值的索引标签 |
| `quantile` | 计算从 0 到 1 的样本分位数 |
| `sum` | 值的总和 |
| `mean` | 值的平均值 |
| `median` | 值的算术中位数（50% 分位数） |
| `mad` | 与平均值的平均绝对偏差 |
| `prod` | 所有值的乘积 |
| `var` | 值的样本方差 |
| `std` | 值的样本标准差 |
| `skew` | 值的样本偏度（三阶矩） |
| `kurt` | 值的样本峰度（四阶矩） |
| `cumsum` | 值的累积和 |
| `cummin, cummax` | 分别是值的累积最小值或最大值 |
| `cumprod` | 值的累积乘积 |
| `diff` | 计算一阶差分（对时间序列有用） |
| `pct_change` | 计算百分比变化 |

## 相关性和协方差

一些汇总统计量，如相关性和协方差，是从参数对计算得出的。让我们考虑一些最初从雅虎财经获取并以二进制 Python pickle 文件形式提供的股票价格和成交量 DataFrame，你可以在本书的配套数据集（GitHub 上）中找到：

```python
In [255]: price = pd.read_pickle('examples/yahoo_price.pkl')

In [256]: volume = pd.read_pickle('examples/yahoo_volume.pkl')
```

我现在计算价格的百分比变化，这是一个时间序列操作，将在[待补充链接]中进一步探讨：



# 相关性、协方差与唯一值

## 相关性与协方差

`Series` 的 `corr` 方法计算两个 `Series` 中重叠、非空、按索引对齐的值的相关性。类似地，`cov` 计算协方差：

```python
In [259]: returns['MSFT'].corr(returns['IBM'])
Out[259]: 0.49976361144151144

In [260]: returns['MSFT'].cov(returns['IBM'])
Out[260]: 8.870655479703546e-05
```

由于 `MSFT` 是一个有效的 Python 属性，我们也可以使用更简洁的语法来选择这些列：

```python
In [261]: returns.MSFT.corr(returns.IBM)
Out[261]: 0.49976361144151144
```

另一方面，`DataFrame` 的 `corr` 和 `cov` 方法分别返回一个完整的相关性或协方差矩阵作为 `DataFrame`：

```python
In [262]: returns.corr()
Out[262]: 
          AAPL      GOOG       IBM      MSFT
AAPL  1.000000  0.407919  0.386817  0.389695
GOOG  0.407919  1.000000  0.405099  0.465919
IBM   0.386817  0.405099  1.000000  0.499764
MSFT  0.389695  0.465919  0.499764  1.000000

In [263]: returns.cov()
Out[263]: 
          AAPL      GOOG       IBM      MSFT
AAPL  0.000277  0.000107  0.000078  0.000095
GOOG  0.000107  0.000251  0.000078  0.000108
IBM   0.000078  0.000078  0.000146  0.000089
MSFT  0.000095  0.000108  0.000089  0.000215
```

使用 `DataFrame` 的 `corrwith` 方法，你可以计算 `DataFrame` 的列或行与另一个 `Series` 或 `DataFrame` 之间的成对相关性。传递一个 `Series` 会返回一个 `Series`，其中包含为每一列计算的相关性值：

```python
In [264]: returns.corrwith(returns.IBM)
Out[264]: 
AAPL    0.386817
GOOG    0.405099
IBM     1.000000
MSFT    0.499764
dtype: float64
```

传递一个 `DataFrame` 会计算匹配列名的相关性。这里我计算了百分比变化与成交量的相关性：

```python
In [265]: returns.corrwith(volume)
Out[265]: 
AAPL   -0.075565
GOOG   -0.007067
IBM    -0.204849
MSFT   -0.092950
dtype: float64
```

传递 `axis='columns'` 则会逐行进行计算。在所有情况下，数据点在计算相关性之前都会按标签对齐。

## 唯一值、值计数与成员资格

另一类相关方法用于提取一维 `Series` 中包含的值的信息。为了说明这些方法，考虑以下示例：

```python
In [266]: obj = pd.Series(['c', 'a', 'd', 'a', 'a', 'b', 'b', 'c', 'c'])
```

第一个函数是 `unique`，它返回 `Series` 中唯一值的数组：

```python
In [267]: uniques = obj.unique()

In [268]: uniques
Out[268]: array(['c', 'a', 'd', 'b'], dtype=object)
```

唯一值不一定按排序顺序返回，但可以在需要时进行排序（`uniques.sort()`）。类似地，`value_counts` 计算一个包含值频率的 `Series`：

```python
In [269]: obj.value_counts()
Out[269]: 
a    3
c    3
b    2
d    1
dtype: int64
```

为了方便，`Series` 按值降序排序。`value_counts` 也可以作为顶级 `pandas` 方法使用，可用于任何数组或序列：

```python
In [270]: pd.value_counts(obj.values, sort=False)
Out[270]: 
b    2
a    3
d    1
c    3
dtype: int64
```

`isin` 执行向量化的集合成员资格检查，可用于将数据集过滤到 `Series` 或 `DataFrame` 中列的值的子集：

```python
In [271]: obj
Out[271]: 
0    c
1    a
2    d
3    a
4    a
5    b
6    b
7    c
8    c
dtype: object

In [272]: mask = obj.isin(['b', 'c'])

In [273]: mask
Out[273]: 
0     True
1    False
2    False
3    False
4    False
5     True
6     True
7     True
8     True
dtype: bool

In [274]: obj[mask]
Out[274]: 
0    c
5    b
6    b
7    c
8    c
dtype: object
```

与 `isin` 相关的是 `Index.get_indexer` 方法，它从一个可能包含非唯一值的数组到另一个唯一值数组的索引数组：

```python
In [275]: to_match = pd.Series(['c', 'a', 'b', 'b', 'c', 'a'])

In [276]: unique_vals = pd.Series(['c', 'b', 'a'])

In [277]: indices = pd.Index(unique_vals).get_indexer(to_match)

In [278]: indices
Out[278]: array([0, 2, 1, 1, 0, 2])
```

有关这些方法的参考，请参见 表 5-9。

**表 5-9. 唯一值、值计数和集合成员资格方法**

| 方法 | 描述 |
| --- | --- |
| `isin` | 计算布尔数组，指示每个 `Series` 值是否包含在传递的值序列中 |
| `get_indexer` | 计算数组中每个值到另一个唯一值数组的整数索引；有助于数据对齐和连接类型操作 |
| `unique` | 计算 `Series` 中唯一值的数组，按观察顺序返回 |
| `value_counts` | 返回一个 `Series`，其中唯一值作为索引，频率作为值，按计数降序排列 |

在某些情况下，你可能希望计算 `DataFrame` 中多个相关列的直方图。以下是一个示例：

```python
In [279]: data = pd.DataFrame({'Qu1': [1, 3, 4, 3, 4],
   .....:                      'Qu2': [2, 3, 1, 2, 3],
   .....:                      'Qu3': [1, 5, 2, 4, 4]})

In [280]: data
Out[280]: 
   Qu1  Qu2  Qu3
0    1    2    1
1    3    3    5
2    4    1    2
3    3    2    4
4    4    3    4
```

将 `pandas.value_counts` 传递给此 `DataFrame` 的 `apply` 函数会得到：

```python
In [281]: result = data.apply(pd.value_counts).fillna(0)

In [282]: result
Out[282]: 
   Qu1  Qu2  Qu3
1  1.0  1.0  1.0
2  0.0  2.0  1.0
3  2.0  2.0  0.0
4  2.0  0.0  2.0
5  0.0  0.0  1.0
```

这里，结果中的行标签是所有列中出现的不同值。值是这些值在每一列中的相应计数。

还有一个 `DataFrame.value_counts` 方法，但它通过将 `DataFrame` 的每一行视为一个元组来计算计数，以确定每个不同行的出现次数：

```python
In [283]: data = pd.DataFrame({'a': [1, 1, 1, 2, 2], 'b': [0, 0, 1, 0, 0]})

In [284]: data
Out[284]: 
   a  b
0  1  0
1  1  0
2  1  1
3  2  0
4  2  0

In [285]: data.value_counts()
Out[285]: 
a  b
1  0    2
2  0    2
1  1    1
dtype: int64
```

在这种情况下，结果有一个索引，表示作为层次索引的不同行，我们将在 [即将推出的链接] 中更详细地探讨这个主题。

# 5.4 结论

在下一章中，我们将讨论使用 `pandas` 读取（或*加载*）和写入数据集的工具。之后，我们将更深入地探讨使用 `pandas` 进行数据清理、整理、分析和可视化的工具。

# 第 6 章. 数据加载、存储和文件格式

访问数据是使用本书中大多数工具的必要第一步。我将专注于使用 `pandas` 进行数据输入和输出，尽管其他库中有许多工具可以帮助读取和写入各种格式的数据。

输入和输出通常分为几个主要类别：读取文本文件和其他更高效的磁盘格式、从数据库加载数据以及与网络源（如 Web API）进行交互。

# 6.1 读取和写入文本格式的数据

`pandas` 提供了许多函数，用于将表格数据读取为 `DataFrame` 对象。表 6-1 总结了其中一些；`read_csv` 是本书中最常用的函数之一。

**表 6-1. pandas 中的解析函数**

| 函数 | 描述 |
| --- | --- |
| `read_csv` | 从文件、URL 或类文件对象加载分隔数据；默认使用逗号作为分隔符 |
| `read_fwf` | 读取固定宽度列格式的数据（即无分隔符） |
| `read_clipboard` | `read_csv` 的一个版本，从剪贴板读取数据；对于从网页转换表格很有用 |




# 数据读取函数概览

| 函数 | 描述 |
| :--- | :--- |
| `read_excel` | 从 Excel XLS 或 XLSX 文件读取表格数据 |
| `read_hdf` | 读取由 pandas 写入的 HDF5 文件 |
| `read_html` | 读取给定 HTML 文档中找到的所有表格 |
| `read_json` | 从 JSON（JavaScript 对象表示法）字符串表示中读取数据 |
| `read_feather` | 读取 Feather 二进制文件格式 |
| `read_orc` | 读取 Apache ORC 二进制文件格式 |
| `read_parquet` | 读取 Apache Parquet 二进制文件格式 |
| `read_pickle` | 读取以 Python pickle 格式存储的任意对象 |
| `read_sas` | 读取以 SAS 系统自定义存储格式之一存储的 SAS 数据集 |
| `read_spss` | 读取由 SPSS 创建的数据文件 |
| `read_sql` | 将 SQL 查询的结果（使用 SQLAlchemy）作为 pandas DataFrame 读取 |
| `read_sql_table` | 将整个 SQL 表（使用 SQLAlchemy）作为 pandas DataFrame 读取（等同于使用 `read_sql` 选择该表中所有内容的查询） |
| `read_stata` | 从 Stata 文件格式读取数据集 |

我将概述这些函数的机制，它们旨在将文本数据转换为 DataFrame。这些函数的可选参数可能分为几类：

## 索引

可以将一列或多列视为返回的 DataFrame，并且是否从文件、您提供的参数或根本不获取列名。

## 类型推断和数据转换

这包括用户定义的值转换和自定义的缺失值标记列表。

## 日期和时间解析

包括组合能力，将分布在多列中的日期和时间信息组合到结果中的单个列中。

## 迭代

支持对非常大的文件进行分块迭代。

## 不干净的数据问题

跳过行或页脚、注释，或其他小问题，如带有千位分隔符的数字数据。

由于现实世界中的数据可能非常混乱，一些数据加载函数（特别是 `read_csv`）随着时间的推移积累了大量的可选参数。对如此多的不同参数（`read_csv` 大约有 50 个）感到不知所措是很正常的。在线 pandas 文档有许多关于每个参数如何工作的示例，因此如果您在读取特定文件时遇到困难，可能会有一个足够相似的示例来帮助您找到正确的参数。

其中一些函数，如 `pandas.read_csv`，执行*类型推断*，因为列数据类型不是数据格式的一部分。这意味着您不必指定哪些列是数字、整数、布尔值或字符串。其他数据格式，如 HDF5、ORC 和 Parquet，将数据类型信息嵌入在格式中。

处理日期和其他自定义类型可能需要额外的努力。让我们从一个小型逗号分隔（CSV）文本文件开始：

```
In [10]: !cat examples/ex1.csv
a,b,c,d,message
1,2,3,4,hello
5,6,7,8,world
9,10,11,12,foo
```

###### 注意

这里我使用了 Unix `cat` shell 命令将文件的原始内容打印到屏幕上。如果您使用的是 Windows，可以使用 `type` 代替 `cat` 来达到相同的效果。

由于这是逗号分隔的，我们可以使用 `read_csv` 将其读入 DataFrame：

```
In [11]: df = pd.read_csv('examples/ex1.csv')

In [12]: df
Out[12]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```

文件并不总是有标题行。考虑这个文件：

```
In [13]: !cat examples/ex2.csv
1,2,3,4,hello
5,6,7,8,world
9,10,11,12,foo
```

要读取此文件，您有几个选择。您可以允许 pandas 分配默认列名，也可以自己指定名称：

```
In [14]: pd.read_csv('examples/ex2.csv', header=None)
Out[14]: 
   0   1   2   3      4
0  1   2   3   4  hello
1  5   6   7   8  world
2  9  10  11  12    foo

In [15]: pd.read_csv('examples/ex2.csv', names=['a', 'b', 'c', 'd', 'message'])
Out[15]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```

假设您希望 `message` 列作为返回 DataFrame 的索引。您可以使用 `index_col` 参数指示您想要索引为 4 的列或名为 `'message'` 的列：

```
In [16]: names = ['a', 'b', 'c', 'd', 'message']

In [17]: pd.read_csv('examples/ex2.csv', names=names, index_col='message')
Out[17]: 
         a   b   c   d
message               
hello    1   2   3   4
world    5   6   7   8
foo      9  10  11  12
```

如果您想从多列形成层次索引（稍后详细讨论），请传递列号或名称的列表：

```
In [18]: !cat examples/csv_mindex.csv
key1,key2,value1,value2
one,a,1,2
one,b,3,4
one,c,5,6
one,d,7,8
two,a,9,10
two,b,11,12
two,c,13,14
two,d,15,16

In [19]: parsed = pd.read_csv('examples/csv_mindex.csv',
   ....:                      index_col=['key1', 'key2'])

In [20]: parsed
Out[20]: 
           value1  value2
key1 key2                
one  a          1       2
     b          3       4
     c          5       6
     d          7       8
two  a          9      10
     b         11      12
     c         13      14
     d         15      16
```

在某些情况下，表格可能没有固定的分隔符，使用空格或其他模式来分隔字段。考虑一个看起来像这样的文本文件：

```
In [21]: list(open('examples/ex3.txt'))
Out[21]: 
['            A         B         C\n',
 'aaa -0.264438 -1.026059 -0.619500\n',
 'bbb  0.927272  0.302904 -0.032399\n',
 'ccc -0.264273 -0.386314 -0.217601\n',
 'ddd -0.871858 -0.348382  1.100491\n']
```

虽然您可以手动进行一些处理，但这里的字段由可变数量的空格分隔。在这些情况下，您可以将正则表达式作为 `read_csv` 的分隔符传递。这可以由正则表达式 `\s+` 表示，因此我们有：

```
In [22]: result = pd.read_csv('examples/ex3.txt', sep='\s+')

In [23]: result
Out[23]: 
            A         B         C
aaa -0.264438 -1.026059 -0.619500
bbb  0.927272  0.302904 -0.032399
ccc -0.264273 -0.386314 -0.217601
ddd -0.871858 -0.348382  1.100491
```

因为列名比数据行数少一个，`read_csv` 在这种特殊情况下推断第一列应该是 DataFrame 的索引。

解析器函数有许多额外的参数来帮助您处理出现的各种异常文件格式（部分列表见 表 6-2）。例如，您可以使用 `skiprows` 跳过文件的第一、第三和第四行：

```
In [24]: !cat examples/ex4.csv
# hey!
a,b,c,d,message
# just wanted to make things more difficult for you
# who reads CSV files with computers, anyway?
1,2,3,4,hello
5,6,7,8,world
9,10,11,12,foo
In [25]: pd.read_csv('examples/ex4.csv', skiprows=[0, 2, 3])
Out[25]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```

处理缺失值是文件解析过程中一个重要且经常微妙的部分。缺失数据通常不存在（空字符串）或由某个*哨兵*（占位符）值标记。默认情况下，pandas 使用一组常见的哨兵值，如 `NA` 和 `NULL`：

```
In [26]: !cat examples/ex5.csv
something,a,b,c,d,message
one,1,2,3,4,NA
two,5,6,,8,world
three,9,10,11,12,foo
In [27]: result = pd.read_csv('examples/ex5.csv')

In [28]: result
Out[28]: 
  something  a   b     c   d message
0       one  1   2   3.0   4     NaN
1       two  5   6   NaN   8   world
2     three  9  10  11.0  12     foo

In [29]: pd.isna(result)
Out[29]: 
   something      a      b      c      d  message
0      False  False  False  False  False     True
1      False  False  False   True  False    False
2      False  False  False  False  False    False
```

`na_values` 选项可以接受一个字符串列表或集合来考虑缺失值：




# 读写文本文件

## 读取 CSV 文件

```python
In [30]: result = pd.read_csv('examples/ex5.csv', na_values=['NULL'])

In [31]: result
Out[31]: 
  something  a   b     c   d message
0       one  1   2   3.0   4     NaN
1       two  5   6   NaN   8   world
2     three  9  10  11.0  12     foo
```

可以通过字典为每列指定不同的 NA 标记值：

```python
In [32]: sentinels = {'message': ['foo', 'NA'], 'something': ['two']}

In [33]: pd.read_csv('examples/ex5.csv', na_values=sentinels)
Out[33]: 
  something  a   b     c   d message
0       one  1   2   3.0   4     NaN
1       NaN  5   6   NaN   8   world
2     three  9  10  11.0  12     NaN
```

表 6-2 列出了 `pandas.read_csv` 的一些常用选项。

### 表 6-2. `read_csv` 函数的部分参数

| 参数 | 说明 |
| --- | --- |
| `path` | 表示文件系统位置、URL 或文件类对象的字符串 |
| `sep` 或 `delimiter` | 用于分隔每行中各字段的字符序列或正则表达式 |
| `header` | 用作列名的行号；默认为 0（第一行），但如果无标题行则应为 `None` |
| `index_col` | 用作结果中行索引的列号或列名；可以是单个名称/数字，也可以是用于层次化索引的列表 |
| `names` | 结果的列名列表。 |
| `skiprows` | 文件开头要忽略的行数，或要跳过的行号列表（从 0 开始）。 |
| `na_values` | 要替换为 NA 的值序列。 |
| `comment` | 用于从行尾分割注释的字符。 |
| `parse_dates` | 尝试将数据解析为 `datetime`；默认为 `False`。如果为 `True`，将尝试解析所有列。否则可以指定要解析的列号或列名列表。如果列表元素是元组或列表，则会将多列组合在一起并解析为日期（例如，如果日期/时间分布在两列中）。 |
| `keep_date_col` | 如果连接列以解析日期，则保留连接的列；默认为 `False`。 |
| `converters` | 包含列号或列名映射到函数的字典（例如，`{'foo': f}` 会将函数 `f` 应用于 `'foo'` 列中的所有值）。 |
| `dayfirst` | 解析可能不明确的日期时，将其视为国际格式（例如，7/6/2012 -> 2012 年 6 月 7 日）；默认为 `False`。 |
| `date_parser` | 用于解析日期的函数。 |
| `nrows` | 从文件开头读取的行数。 |
| `iterator` | 返回一个 `TextFileReader` 对象，用于分块读取文件。此对象也可与 `with` 语句一起使用。 |
| `chunksize` | 用于迭代的文件块大小。 |
| `skip_footer` | 文件末尾要忽略的行数。 |
| `verbose` | 打印各种解析器输出信息，例如放置在非数字列中的缺失值数量。 |
| `encoding` | Unicode 文本编码（例如，UTF-8 编码文本使用 `'utf-8'`）。 |
| `squeeze` | 如果解析的数据只包含一列，则返回一个 Series。 |
| `thousands` | 千位分隔符（例如，`','` 或 `'.'`）。 |

## 分块读取文本文件

在处理非常大的文件或确定正确处理大文件的参数集时，你可能只想读取文件的一小部分或遍历文件的较小块。

在查看大文件之前，我们先让 pandas 的显示设置更紧凑：

```python
In [34]: pd.options.display.max_rows = 10
```

现在我们有：

```python
In [35]: result = pd.read_csv('examples/ex6.csv')

In [36]: result
Out[36]: 
           one       two     three      four key
0     0.467976 -0.038649 -0.295344 -1.824726   L
1    -0.358893  1.404453  0.704965 -0.200638   B
2    -0.501840  0.659254 -0.421691 -0.057688   G
3     0.204886  1.074134  1.388361 -0.982404   R
4     0.354628 -0.133116  0.283763 -0.837063   Q
...        ...       ...       ...       ...  ..
9995  2.311896 -0.417070 -1.409599 -0.515821   L
9996 -0.479893 -0.650419  0.745152 -0.646038   E
9997  0.523331  0.787112  0.486066  1.093156   K
9998 -0.362559  0.598894 -1.843201  0.887292   G
9999 -0.096376 -1.012999 -0.657431 -0.573315   0
[10000 rows x 5 columns]
```

如果你想只读取少量行（避免读取整个文件），可以用 `nrows` 指定：

```python
In [37]: pd.read_csv('examples/ex6.csv', nrows=5)
Out[37]: 
        one       two     three      four key
0  0.467976 -0.038649 -0.295344 -1.824726   L
1 -0.358893  1.404453  0.704965 -0.200638   B
2 -0.501840  0.659254 -0.421691 -0.057688   G
3  0.204886  1.074134  1.388361 -0.982404   R
4  0.354628 -0.133116  0.283763 -0.837063   Q
```

要分块读取文件，可以指定 `chunksize` 为行数：

```python
In [38]: chunker = pd.read_csv('examples/ex6.csv', chunksize=1000)

In [39]: chunker
Out[39]: <pandas.io.parsers.TextFileReader at 0x7f728a742970>
```

`read_csv` 返回的 `TextFileReader` 对象允许你根据 `chunksize` 遍历文件的各个部分。例如，我们可以遍历 `ex6.csv`，聚合 `'key'` 列的值计数，如下所示：

```python
chunker = pd.read_csv('examples/ex6.csv', chunksize=1000)

tot = pd.Series([])
for piece in chunker:
    tot = tot.add(piece['key'].value_counts(), fill_value=0)

tot = tot.sort_values(ascending=False)
```

然后我们得到：

```python
In [41]: tot[:10]
Out[41]: 
E    368.0
X    364.0
L    346.0
O    343.0
Q    340.0
M    338.0
J    337.0
F    335.0
K    334.0
H    330.0
dtype: float64
```

`TextFileReader` 还配备了一个 `get_chunk` 方法，使你能够读取任意大小的块。

## 将数据写入文本格式

数据也可以导出为分隔符格式。让我们考虑之前读取的一个 CSV 文件：

```python
In [42]: data = pd.read_csv('examples/ex5.csv')

In [43]: data
Out[43]: 
  something  a   b     c   d message
0       one  1   2   3.0   4     NaN
1       two  5   6   NaN   8   world
2     three  9  10  11.0  12     foo
```

使用 `DataFrame` 的 `to_csv` 方法，我们可以将数据写入逗号分隔文件：

```python
In [44]: data.to_csv('examples/out.csv')

In [45]: !cat examples/out.csv
,something,a,b,c,d,message
0,one,1,2,3.0,4,
1,two,5,6,,8,world
2,three,9,10,11.0,12,foo
```

当然，也可以使用其他分隔符（写入 `sys.stdout`，这样文本结果会打印到控制台而不是文件）：

```python
In [46]: import sys

In [47]: data.to_csv(sys.stdout, sep='|')
|something|a|b|c|d|message
0|one|1|2|3.0|4|
1|two|5|6||8|world
2|three|9|10|11.0|12|foo
```

缺失值在输出中显示为空字符串。你可能希望用其他标记值来表示它们：

```python
In [48]: data.to_csv(sys.stdout, na_rep='NULL')
,something,a,b,c,d,message
0,one,1,2,3.0,4,NULL
1,two,5,6,NULL,8,world
2,three,9,10,11.0,12,foo
```

如果没有指定其他选项，行和列标签都会被写入。两者都可以禁用：

```python
In [49]: data.to_csv(sys.stdout, index=False, header=False)
one,1,2,3.0,4,
two,5,6,,8,world
three,9,10,11.0,12,foo
```

你也可以只写入列的子集，并按你选择的顺序：

```python
In [50]: data.to_csv(sys.stdout, index=False, columns=['a', 'b', 'c'])
a,b,c
1,2,3.0
5,6,
9,10,11.0
```

`Series` 也有一个 `to_csv` 方法：

```python
In [51]: index = np.arange(10, 17)

In [52]: series = pd.Series(np.arange(7), index=index)

In [53]: series.to_csv('examples/series.csv')

In [54]: !cat examples/series.csv
,0
10,0
11,1
12,2
13,3
14,4
15,5
16,6
```

## 处理分隔符格式

可以使用 `pandas.read_csv` 等函数从磁盘加载大多数形式的表格数据。然而，在某些情况下，可能需要一些手动处理。收到一个包含一行或多行格式错误的文件，导致 `read_csv` 出错的情况并不少见。为了说明基本工具，考虑一个小 CSV 文件：

```python
In [55]: !cat examples/ex7.csv
"a","b","c"
"1","2","3"
"1","2","3"
```

对于任何使用单字符分隔符的文件，你可以使用 Python 内置的 `csv` 模块。要使用它，将任何打开的文件或文件类对象传递给 `csv.reader`：



# CSV 和 JSON 数据

## CSV 数据

```python
import csv
f = open('examples/ex7.csv')

reader = csv.reader(f)
```

像文件一样遍历 reader 会生成值列表，其中任何引号字符都会被移除：

```
In [57]: for line in reader:
   ....:     print(line)
['a', 'b', 'c']
['1', '2', '3']
['1', '2', '3']
```

接下来，你需要进行必要的数据整理，将数据转换成你需要的形式。让我们一步步来。首先，我们将文件读入一个行列表：

```
In [58]: with open('examples/ex7.csv') as f:
   ....:     lines = list(csv.reader(f))
```

然后，我们将行拆分为标题行和数据行：

```
In [59]: header, values = lines[0], lines[1:]
```

接着，我们可以使用字典推导式和表达式 `zip(*values)`（注意，对于大文件这会占用大量内存）来创建一个数据列字典，该表达式将行转置为列：

```
In [60]: data_dict = {h: v for h, v in zip(header, zip(*values))}

In [61]: data_dict
Out[61]: {'a': ('1', '1'), 'b': ('2', '2'), 'c': ('3', '3')}
```

CSV 文件有许多不同的格式。要定义具有不同分隔符、字符串引号约定或行终止符的新格式，我们定义一个 `csv.Dialect` 的简单子类：

```python
class my_dialect(csv.Dialect):
    lineterminator = '\n'
    delimiter = ';'
    quotechar = '"'
    quoting = csv.QUOTE_MINIMAL
```

```python
reader = csv.reader(f, dialect=my_dialect)
```

我们也可以将单个 CSV 方言参数作为关键字传递给 `csv.reader`，而无需定义子类：

```python
reader = csv.reader(f, delimiter='|')
```

可能的选项（`csv.Dialect` 的属性）及其作用可以在 表 6-3 中找到。

### 表 6-3. CSV 方言选项

| 参数 | 描述 |
| --- | --- |
| `delimiter` | 用于分隔字段的单字符字符串；默认为 `','`。 |
| `lineterminator` | 用于写入的行终止符；默认为 `'\r\n'`。读取器会忽略此设置并识别跨平台的行终止符。 |
| `quotechar` | 用于包含特殊字符（如分隔符）的字段的引号字符；默认为 `'"'`。 |
| `quoting` | 引号约定。选项包括 `csv.QUOTE_ALL`（引用所有字段）、`csv.QUOTE_MINIMAL`（仅引用包含特殊字符（如分隔符）的字段）、`csv.QUOTE_NONNUMERIC` 和 `csv.QUOTE_NONE`（不引用）。完整详情请参阅 Python 文档。默认为 `QUOTE_MINIMAL`。 |
| `skipinitialspace` | 忽略每个分隔符后的空白；默认为 `False`。 |
| `doublequote` | 如何处理字段内的引号字符；如果为 `True`，则重复该字符（完整详情和行为请参阅在线文档）。 |
| `escapechar` | 如果 `quoting` 设置为 `csv.QUOTE_NONE`，则用于转义分隔符的字符串；默认禁用。 |

> **注意**
> 对于具有更复杂或固定多字符分隔符的文件，你将无法使用 `csv` 模块。在这些情况下，你必须使用字符串的 `split` 方法或正则表达式方法 `re.split` 来进行行分割和其他清理工作。值得庆幸的是，`pandas.read_csv` 能够处理几乎所有你需要的情况，只要你传递必要的选项，因此你很少需要手动解析文件。

要*手动*编写分隔文件，你可以使用 `csv.writer`。它接受一个打开的、可写的文件对象，以及与 `csv.reader` 相同的方言和格式选项：

```python
with open('mydata.csv', 'w') as f:
    writer = csv.writer(f, dialect=my_dialect)
    writer.writerow(('one', 'two', 'three'))
    writer.writerow(('1', '2', '3'))
    writer.writerow(('4', '5', '6'))
    writer.writerow(('7', '8', '9'))
```

## JSON 数据

JSON（JavaScript Object Notation 的缩写）已成为通过 HTTP 请求在 Web 浏览器和其他应用程序之间发送数据的标准格式之一。它比像 CSV 这样的表格文本形式自由得多。这里有一个例子：

```python
obj = """
{"name": "Wes",
 "cities_lived": ["Akron", "Nashville", "New York", "San Francisco"],
 "pet": null,
 "siblings": [{"name": "Scott", "age": 34, "hobbies": ["guitars", "soccer"]},
              {"name": "Katie", "age": 42, "hobbies": ["diving", "art"]}]}
"""
```

JSON 几乎是有效的 Python 代码，除了其空值 `null` 和一些其他细微差别（例如不允许列表末尾有尾随逗号）。基本类型是对象（字典）、数组（列表）、字符串、数字、布尔值和空值。对象中的所有键都必须是字符串。有几个用于读写 JSON 数据的 Python 库。我将在这里使用 `json`，因为它内置于 Python 标准库中。要将 JSON 字符串转换为 Python 形式，请使用 `json.loads`：

```
In [63]: import json

In [64]: result = json.loads(obj)

In [65]: result
Out[65]: 
{'name': 'Wes',
 'cities_lived': ['Akron', 'Nashville', 'New York', 'San Francisco'],
 'pet': None,
 'siblings': [{'name': 'Scott',
   'age': 34,
   'hobbies': ['guitars', 'soccer']},
  {'name': 'Katie', 'age': 42, 'hobbies': ['diving', 'art']}]}
```

另一方面，`json.dumps` 将 Python 对象转换回 JSON：

```
In [66]: asjson = json.dumps(result)
```

如何将 JSON 对象或对象列表转换为 DataFrame 或其他用于分析的数据结构将由你决定。方便的是，你可以将字典列表（之前是 JSON 对象）传递给 DataFrame 构造函数，并选择数据字段的子集：

```
In [67]: siblings = pd.DataFrame(result['siblings'], columns=['name', 'age'])

In [68]: siblings
Out[68]: 
    name  age
0  Scott   34
1  Katie   42
```

`pandas.read_json` 可以自动将特定排列的 JSON 数据集转换为 Series 或 DataFrame。例如：

```
In [69]: !cat examples/example.json
[{"a": 1, "b": 2, "c": 3},
 {"a": 4, "b": 5, "c": 6},
 {"a": 7, "b": 8, "c": 9}]
```

`pandas.read_json` 的默认选项假设 JSON 数组中的每个对象都是表中的一行：

```
In [70]: data = pd.read_json('examples/example.json')

In [71]: data
Out[71]: 
   a  b  c
0  1  2  3
1  4  5  6
2  7  8  9
```

关于读取和操作 JSON 数据（包括嵌套记录）的扩展示例，请参阅 [待补充链接] 中的 USDA 食品数据库示例。

如果你需要将数据从 pandas 导出到 JSON，一种方法是使用 Series 和 DataFrame 上的 `to_json` 方法：

```
In [72]: print(data.to_json())
{"a":{"0":1,"1":4,"2":7},"b":{"0":2,"1":5,"2":8},"c":{"0":3,"1":6,"2":9}}

In [73]: print(data.to_json(orient='records'))
[{"a":1,"b":2,"c":3},{"a":4,"b":5,"c":6},{"a":7,"b":8,"c":9}]
```

## XML 和 HTML：网页抓取

Python 有许多用于读写普遍存在的 HTML 和 XML 格式数据的库。例如 [lxml](http://lxml.de)、Beautiful Soup 和 html5lib。虽然 lxml 通常快得多，但其他库能更好地处理格式错误的 HTML 或 XML 文件。

pandas 有一个内置函数 `read_html`，它使用像 lxml 和 Beautiful Soup 这样的库自动从 HTML 文件中解析表格并将其转换为 DataFrame 对象。为了展示这是如何工作的，我从美国 FDIC 政府机构下载了一个 HTML 文件（用于 pandas 文档），显示银行倒闭情况。^(1) 首先，你必须安装 `read_html` 使用的一些额外库：

```
conda install lxml
pip install beautifulsoup4 html5lib
```

如果你不使用 conda，`pip install lxml` 也应该可以工作。

`pandas.read_html` 函数有许多选项，但默认情况下它会搜索并尝试解析 `<table>` 标签内包含的所有表格数据。结果是一个 DataFrame 对象列表：



```
In [74]: tables = pd.read_html('examples/fdic_failed_bank_list.html')

In [75]: len(tables)
Out[75]: 1

In [76]: failures = tables[0]

In [77]: failures.head()
Out[77]: 
                      Bank Name             City  ST   CERT  \
0                   Allied Bank         Mulberry  AR     91   
1  The Woodbury Banking Company         Woodbury  GA  11297   
2        First CornerStone Bank  King of Prussia  PA  35312   
3            Trust Company Bank          Memphis  TN   9956   
4    North Milwaukee State Bank        Milwaukee  WI  20364   
                 Acquiring Institution        Closing Date       Updated Date  
0                         Today's Bank  September 23, 2016  November 17, 2016  
1                          United Bank     August 19, 2016  November 17, 2016  
2  First-Citizens Bank & Trust Company         May 6, 2016  September 6, 2016  
3           The Bank of Fayette County      April 29, 2016  September 6, 2016  
4  First-Citizens Bank & Trust Company      March 11, 2016      June 16, 2016 
```

由于`failures`包含很多列，pandas 插入了一个换行符`\`。

正如你将在后面的章节中学到的，从这里我们可以继续进行一些数据清洗和分析，比如计算每年的银行倒闭数量：

```
In [78]: close_timestamps = pd.to_datetime(failures['Closing Date'])

In [79]: close_timestamps.dt.year.value_counts()
Out[79]: 
2010    157
2009    140
2011     92
2012     51
2008     25
       ... 
2001      4
2004      4
2003      3
2007      3
2000      2
Name: Closing Date, Length: 15, dtype: int64
```

### 使用 lxml.objectify 解析 XML

XML 是另一种常见的结构化数据格式，支持带有元数据的层次化、嵌套数据。你正在阅读的这本书实际上就是从一系列大型 XML 文档创建的。

之前，我展示了`pandas.read_html`函数，它在底层使用 lxml 或 Beautiful Soup 从 HTML 解析数据。XML 和 HTML 在结构上相似，但 XML 更通用。这里，我将展示一个如何使用 lxml 从更通用的 XML 格式解析数据的例子。

多年来，纽约大都会运输署（MTA）以 XML 格式发布了许多关于其巴士和火车服务的数据系列。这里我们将查看性能数据，这些数据包含在一组 XML 文件中。每个火车或巴士服务都有一个不同的文件（例如，用于 Metro-North Railroad 的`Performance_MNR.xml`），其中包含作为一系列 XML 记录的月度数据，如下所示：

```
<INDICATOR>
  <INDICATOR_SEQ>373889</INDICATOR_SEQ>
  <PARENT_SEQ></PARENT_SEQ>
  <AGENCY_NAME>Metro-North Railroad</AGENCY_NAME>
  <INDICATOR_NAME>Escalator Availability</INDICATOR_NAME>
  <DESCRIPTION>Percent of the time that escalators are operational
  systemwide. The availability rate is based on physical observations performed
  the morning of regular business days only. This is a new indicator the agency
  began reporting in 2009.</DESCRIPTION>
  <PERIOD_YEAR>2011</PERIOD_YEAR>
  <PERIOD_MONTH>12</PERIOD_MONTH>
  <CATEGORY>Service Indicators</CATEGORY>
  <FREQUENCY>M</FREQUENCY>
  <DESIRED_CHANGE>U</DESIRED_CHANGE>
  <INDICATOR_UNIT>%</INDICATOR_UNIT>
  <DECIMAL_PLACES>1</DECIMAL_PLACES>
  <YTD_TARGET>97.00</YTD_TARGET>
  <YTD_ACTUAL></YTD_ACTUAL>
  <MONTHLY_TARGET>97.00</MONTHLY_TARGET>
  <MONTHLY_ACTUAL></MONTHLY_ACTUAL>
</INDICATOR>
```

使用`lxml.objectify`，我们解析文件并通过`getroot`获取 XML 文件根节点的引用：

```
from lxml import objectify

path = 'datasets/mta_perf/Performance_MNR.xml'
parsed = objectify.parse(open(path))
root = parsed.getroot()
```

`root.INDICATOR`返回一个生成器，该生成器逐个生成每个`<INDICATOR>` XML 元素。对于每条记录，我们可以填充一个从标签名（如`YTD_ACTUAL`）到数据值的字典（排除一些标签）：

```
data = []

skip_fields = ['PARENT_SEQ', 'INDICATOR_SEQ',
               'DESIRED_CHANGE', 'DECIMAL_PLACES']

for elt in root.INDICATOR:
    el_data = {}
    for child in elt.getchildren():
        if child.tag in skip_fields:
            continue
        el_data[child.tag] = child.pyval
    data.append(el_data)
```

最后，将这个字典列表转换为 DataFrame：

```
In [82]: perf = pd.DataFrame(data)

In [83]: perf.head()
Out[83]: 
            AGENCY_NAME                        INDICATOR_NAME  \
0  Metro-North Railroad  On-Time Performance (West of Hudson)   
1  Metro-North Railroad  On-Time Performance (West of Hudson)   
2  Metro-North Railroad  On-Time Performance (West of Hudson)   
3  Metro-North Railroad  On-Time Performance (West of Hudson)   
4  Metro-North Railroad  On-Time Performance (West of Hudson)   
                                                                  DESCRIPTION  \
0  Percent of commuter trains that arrive at their destinations within 5 m...   
1  Percent of commuter trains that arrive at their destinations within 5 m...   
2  Percent of commuter trains that arrive at their destinations within 5 m...   
3  Percent of commuter trains that arrive at their destinations within 5 m...   
4  Percent of commuter trains that arrive at their destinations within 5 m...   
   PERIOD_YEAR  PERIOD_MONTH            CATEGORY FREQUENCY INDICATOR_UNIT  \
0         2008             1  Service Indicators         M              %   
1         2008             2  Service Indicators         M              %   
2         2008             3  Service Indicators         M              %   
3         2008             4  Service Indicators         M              %   
4         2008             5  Service Indicators         M              %   
  YTD_TARGET YTD_ACTUAL MONTHLY_TARGET MONTHLY_ACTUAL  
0       95.0       96.9           95.0           96.9  
1       95.0       96.0           95.0           95.0  
2       95.0       96.3           95.0           96.9  
3       95.0       96.8           95.0           98.3  
4       95.0       96.6           95.0           95.8 
```

XML 数据可能比这个例子复杂得多。每个标签也可以有元数据。考虑一个 HTML 链接标签，它也是有效的 XML：

```
from io import StringIO
tag = '<a href="http://www.google.com">Google</a>'
root = objectify.parse(StringIO(tag)).getroot()
```

你现在可以访问标签中的任何字段（如`href`）或链接文本：

```
In [85]: root
Out[85]: <Element a at 0x7f72821a9200>

In [86]: root.get('href')
Out[86]: 'http://www.google.com'

In [87]: root.text
Out[87]: 'Google'
```

## 6.2 二进制数据格式

一种以二进制格式高效存储数据（也称为*序列化*）的简单方法是使用 Python 内置的`pickle`序列化。pandas 对象都有一个`to_pickle`方法，可以将数据以 pickle 格式写入磁盘：

```
In [88]: frame = pd.read_csv('examples/ex1.csv')

In [89]: frame
Out[89]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo

In [90]: frame.to_pickle('examples/frame_pickle')
```

你可以使用内置的`pickle`直接读取存储在文件中的任何“pickled”对象，或者更方便地使用`pandas.read_pickle`：

```
In [91]: pd.read_pickle('examples/frame_pickle')
Out[91]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```

> **注意**
> `pickle`仅推荐作为短期存储格式。问题在于很难保证格式随时间保持稳定；今天 pickled 的对象可能无法用库的后续版本 unpickle。pandas 在可能的情况下一直努力保持向后兼容性，但在未来的某个时候，可能有必要“打破”pickle 格式。

pandas 内置支持其他几种开源二进制数据格式，如 HDF5、ORC 和 Parquet。我将在下一节给出一些 HDF5 示例，但我鼓励你探索不同的文件格式，看看它们的速度以及它们在你的分析中表现如何。

### 使用 HDF5 格式



# HDF5 文件格式与 pandas

HDF5 是一种用于存储大量科学数组数据的知名文件格式。它以 C 库的形式提供，并拥有多种其他语言的接口，包括 Java、Julia、MATLAB 和 Python。HDF5 中的“HDF”代表*分层数据格式*。每个 HDF5 文件可以存储多个数据集和相关的元数据。与更简单的格式相比，HDF5 支持多种压缩模式的实时压缩，使得具有重复模式的数据可以更高效地存储。对于处理无法完全放入内存的数据集，HDF5 是一个不错的选择，因为你可以高效地读写更大数组中的小部分数据。

要开始使用 HDF5 和 pandas，你必须首先通过 `conda` 或 `pip` 安装 `tables` 包来安装 PyTables：

```
conda install tables
```

虽然可以直接使用 PyTables 或 h5py 库访问 HDF5 文件，但 pandas 提供了一个高级接口，简化了存储 `Series` 和 `DataFrame` 对象的过程。`HDFStore` 类的工作方式类似于字典，并处理底层细节：

```
In [94]: frame = pd.DataFrame({'a': np.random.randn(100)})

In [95]: store = pd.HDFStore('mydata.h5')

In [96]: store['obj1'] = frame

In [97]: store['obj1_col'] = frame['a']

In [98]: store
Out[98]: 
<class 'pandas.io.pytables.HDFStore'>
File path: mydata.h5
```

然后可以使用相同的类字典 API 检索 HDF5 文件中包含的对象：

```
In [99]: store['obj1']
Out[99]: 
           a
0  -0.204708
1   0.478943
2  -0.519439
3  -0.555730
4   1.965781
..       ...
95  0.795253
96  0.118110
97 -0.748532
98  0.584970
99  0.152677
[100 rows x 1 columns]
```

`HDFStore` 支持两种存储模式：`'fixed'` 和 `'table'`。后者通常较慢，但它支持使用特殊语法进行查询操作：

```
In [100]: store.put('obj2', frame, format='table')

In [101]: store.select('obj2', where=['index >= 10 and index <= 15'])
Out[101]: 
           a
10  1.007189
11 -1.296221
12  0.274992
13  0.228913
14  1.352917
15  0.886429

In [102]: store.close()
```

`put` 是 `store['obj2'] = frame` 方法的显式版本，但允许我们设置其他选项，如存储格式。

`pandas.read_hdf` 函数为你提供了使用这些工具的快捷方式：

```
In [103]: frame.to_hdf('mydata.h5', 'obj3', format='table')

In [104]: pd.read_hdf('mydata.h5', 'obj3', where=['index < 5'])
Out[104]: 
          a
0 -0.204708
1  0.478943
2 -0.519439
3 -0.555730
4  1.965781
```

###### 注意

如果你正在处理存储在远程服务器（如 Amazon S3 或 HDFS）上的数据，使用为分布式存储设计的其他二进制格式（如 [Apache Parquet](http://parquet.apache.org)）可能更合适。

如果你在本地处理大量数据，我鼓励你探索 PyTables 和 h5py，看看它们如何满足你的需求。由于许多数据分析问题是 I/O 密集型的（而不是 CPU 密集型的），使用像 HDF5 这样的工具可以极大地加速你的应用程序。

###### 警告

HDF5 *不是*数据库。它最适合一次写入、多次读取的数据集。虽然可以随时向文件添加数据，但如果多个写入者同时这样做，文件可能会损坏。

## 读取 Microsoft Excel 文件

pandas 还支持使用 `ExcelFile` 类或 `pandas.read_excel` 函数读取存储在 Excel 2003（及更高版本）文件中的表格数据。在内部，这些工具使用附加包 `xlrd` 和 `openpyxl` 分别读取 XLS 和 XLSX 文件。这些必须使用 `pip` 或 `conda` 从 pandas 单独安装。

要使用 `ExcelFile`，通过传递 `xls` 或 `xlsx` 文件的路径来创建一个实例：

```
In [106]: xlsx = pd.ExcelFile('examples/ex1.xlsx')
```

然后可以使用 `parse` 将工作表中存储的数据读入 `DataFrame`：

```
In [107]: pd.read_excel(xlsx, 'Sheet1')
Out[107]: 
   Unnamed: 0  a   b   c   d message
0           0  1   2   3   4   hello
1           1  5   6   7   8   world
2           2  9  10  11  12     foo
```

如果你正在读取文件中的多个工作表，那么创建 `ExcelFile` 会更快，但你也可以简单地将文件名传递给 `pandas.read_excel`：

```
In [108]: frame = pd.read_excel('examples/ex1.xlsx', 'Sheet1')

In [109]: frame
Out[109]: 
   Unnamed: 0  a   b   c   d message
0           0  1   2   3   4   hello
1           1  5   6   7   8   world
2           2  9  10  11  12     foo
```

要将 pandas 数据写入 Excel 格式，你必须首先创建一个 `ExcelWriter`，然后使用 pandas 对象的 `to_excel` 方法将数据写入其中：

```
In [110]: writer = pd.ExcelWriter('examples/ex2.xlsx')

In [111]: frame.to_excel(writer, 'Sheet1')

In [112]: writer.save()
```

你也可以将文件路径传递给 `to_excel` 并避免使用 `ExcelWriter`：

```
In [113]: frame.to_excel('examples/ex2.xlsx')
```

# 6.3 与 Web API 交互

许多网站通过 JSON 或其他格式提供公共 API 数据源。有多种方法可以从 Python 访问这些 API；我推荐的一种方法是使用 [`requests` 包](http://docs.python-requests.org)。

要查找 GitHub 上 pandas 的最近 30 个问题，我们可以使用附加的 `requests` 库发出 `GET` HTTP 请求：

```
In [115]: import requests

In [116]: url = 'https://api.github.com/repos/pandas-dev/pandas/issues'

In [117]: resp = requests.get(url)

In [118]: resp
Out[118]: <Response [200]>
```

`Response` 对象的 `json` 方法将返回一个字典，其中包含解析为原生 Python 对象的 JSON：

```
In [119]: data = resp.json()

In [120]: data[0]['title']
Out[120]: 'ENH: Support timespec argument in Timestamp.isoformat()'
```

`data` 中的每个元素都是一个字典，包含 GitHub 问题页面上找到的所有数据（评论除外）。我们可以将 `data` 直接传递给 `DataFrame` 并提取感兴趣的字段：



```
In [121]: issues = pd.DataFrame(data, columns=['number', 'title',
   .....:                                      'labels', 'state'])

In [122]: issues
Out[122]: 
    number  \
0    44397   
1    44396   
2    44395   
3    44393   
4    44392   
..     ...   
25   44352   
26   44351   
27   44350   
28   44349   
29   44347   
                                                                         title  \
0                      ENH: Support timespec argument in Timestamp.isoformat()   
1                                [ArrayManager] Array version of putmask logic   
2                                            TST: parametrize arithmetic tests   
3   BUG: `date_range` ignores `nanoseconds` component of `DateOffset` frequ...   
4    BUG: `Series.map` passes `DatetimeIndex` as first argument on some series   
..                                                                         ...   
25  changed shape argument for ndarray from int to tuple in ./core/strings/...   
26     REGR: Series.duplicated with category dtype and nulls raises ValueError   
27                                                               BUG: groupby    
28                                                   TYP: misc typing in _libs   
29                                       ENH: Use find_stack_level universally   
                                                                        labels  \
0                                                                           []   
1   [{'id': 49094459, 'node_id': 'MDU6TGFiZWw0OTA5NDQ1OQ==', 'url': 'https:...   
2                                                                           []   
3   [{'id': 76811, 'node_id': 'MDU6TGFiZWw3NjgxMQ==', 'url': 'https://api.g...   
4   [{'id': 76811, 'node_id': 'MDU6TGFiZWw3NjgxMQ==', 'url': 'https://api.g...   
..                                                                         ...   
25                                                                          []   
26  [{'id': 76811, 'node_id': 'MDU6TGFiZWw3NjgxMQ==', 'url': 'https://api.g...   
27  [{'id': 76811, 'node_id': 'MDU6TGFiZWw3NjgxMQ==', 'url': 'https://api.g...   
28  [{'id': 1280988427, 'node_id': 'MDU6TGFiZWwxMjgwOTg4NDI3', 'url': 'http...   
29  [{'id': 76812, 'node_id': 'MDU6TGFiZWw3NjgxMg==', 'url': 'https://api.g...   
   state  
0   open  
1   open  
2   open  
3   open  
4   open  
..   ...  
25  open  
26  open  
27  open  
28  open  
29  open  
[30 rows x 4 columns]
```

通过一些努力，你可以为常见的 Web API 创建一些更高级的接口，这些接口返回 DataFrame 对象以便于分析。

## 6.4 与数据库交互

在商业环境中，大多数数据可能并非存储在文本或 Excel 文件中。基于 SQL 的关系型数据库（如 SQL Server、PostgreSQL 和 MySQL）被广泛使用，许多其他类型的数据库也变得相当流行。数据库的选择通常取决于应用程序的性能、数据完整性和可扩展性需求。

pandas 提供了一些函数，可以简化将 SQL 查询结果加载到 DataFrame 的过程。例如，我将使用 Python 内置的 `sqlite3` 驱动程序创建一个 SQLite 数据库：

```
In [123]: import sqlite3

In [124]: query = """
   .....: CREATE TABLE test
   .....: (a VARCHAR(20), b VARCHAR(20),
   .....:  c REAL,        d INTEGER
   .....: );"""

In [125]: con = sqlite3.connect('mydata.sqlite')

In [126]: con.execute(query)
Out[126]: <sqlite3.Cursor at 0x7f7280ab0b20>

In [127]: con.commit()
```

然后，插入几行数据：

```
In [128]: data = [('Atlanta', 'Georgia', 1.25, 6),
   .....:         ('Tallahassee', 'Florida', 2.6, 3),
   .....:         ('Sacramento', 'California', 1.7, 5)]

In [129]: stmt = "INSERT INTO test VALUES(?, ?, ?, ?)"

In [130]: con.executemany(stmt, data)
Out[130]: <sqlite3.Cursor at 0x7f7280b57f10>

In [131]: con.commit()
```

大多数 Python SQL 驱动程序（PyODBC、psycopg2、MySQLdb、turbodbc 等）在从表中选择数据时返回一个元组列表：

```
In [132]: cursor = con.execute('select * from test')

In [133]: rows = cursor.fetchall()

In [134]: rows
Out[134]: 
[('Atlanta', 'Georgia', 1.25, 6),
 ('Tallahassee', 'Florida', 2.6, 3),
 ('Sacramento', 'California', 1.7, 5)]
```

你可以将元组列表传递给 DataFrame 构造函数，但你还需要列名，这些列名包含在游标的 `description` 属性中：

```
In [135]: cursor.description
Out[135]: 
(('a', None, None, None, None, None, None),
 ('b', None, None, None, None, None, None),
 ('c', None, None, None, None, None, None),
 ('d', None, None, None, None, None, None))

In [136]: pd.DataFrame(rows, columns=[x[0] for x in cursor.description])
Out[136]: 
             a           b     c  d
0      Atlanta     Georgia  1.25  6
1  Tallahassee     Florida  2.60  3
2   Sacramento  California  1.70  5
```

这是相当多的数据整理工作，你肯定不想每次查询数据库时都重复这些操作。[SQLAlchemy 项目](http://www.sqlalchemy.org/)是一个流行的 Python SQL 工具包，它抽象掉了 SQL 数据库之间许多常见的差异。pandas 有一个 `read_sql` 函数，使你能够轻松地从通用的 SQLAlchemy 连接中读取数据。在这里，我们将使用 SQLAlchemy 连接到同一个 SQLite 数据库，并从之前创建的表中读取数据：

```
In [137]: import sqlalchemy as sqla

In [138]: db = sqla.create_engine('sqlite:///mydata.sqlite')

In [139]: pd.read_sql('select * from test', db)
Out[139]: 
             a           b     c  d
0      Atlanta     Georgia  1.25  6
1  Tallahassee     Florida  2.60  3
2   Sacramento  California  1.70  5
```

## 6.5 总结

获取数据通常是数据分析过程的第一步。在本章中，我们已经介绍了一些有用的工具，这些工具应该能帮助你入门。在接下来的章节中，我们将深入探讨数据整理、数据可视化、时间序列分析和其他主题。

^(1) 完整列表请参见 [*https://www.fdic.gov/bank/individual/failed/banklist.html*](https://www.fdic.gov/bank/individual/failed/banklist.html)。

# 附录 A. 高级 NumPy

在本附录中，我将更深入地介绍用于数组计算的 NumPy 库。这将包括更多关于 ndarray 类型的内部细节，以及更高级的数组操作和算法。

本附录包含一些杂项主题，不一定需要按顺序阅读。

## A.1 ndarray 对象内部机制

NumPy 的 ndarray 提供了一种将一块同类型数据（连续或步进）解释为多维数组对象的方式。数据类型，或 *dtype*，决定了数据被解释为浮点数、整数、布尔值还是我们之前看过的任何其他类型。

使 ndarray 灵活的部分原因在于，每个数组对象都是对一块数据的 *步进* 视图。你可能会想，例如，数组视图 `arr[::2, ::-1]` 如何不复制任何数据。原因是 ndarray 不仅仅是一块内存和一个 dtype；它还具有“步进”信息，使数组能够以不同的步长在内存中移动。更准确地说，ndarray 内部由以下部分组成：

*   一个 *指向数据的指针*——即 RAM 或内存映射文件中的一块数据

*   *数据类型* 或 dtype，描述数组中固定大小的值单元格

*   一个表示数组 *形状* 的元组

*   一个 *步长* 元组，整数表示沿某个维度前进一个元素需要“步进”的字节数

有关 ndarray 内部结构的简单示意图，请参见 图 A-1。

例如，一个 10 × 5 的数组的形状为 `(10, 5)`：

```
In [12]: np.ones((10, 5)).shape
Out[12]: (10, 5)
```



一个典型的（C 顺序）3 × 4 × 5 的`float64`（8 字节）值数组，其步幅为`(160, 40, 8)`（了解步幅很有用，因为通常来说，某个轴上的步幅越大，沿该轴执行计算的成本就越高）：

```
In [13]: np.ones((3, 4, 5), dtype=np.float64).strides
Out[13]: (160, 40, 8)
```

虽然典型的 NumPy 用户很少会关心数组的步幅，但它们对于构建“零拷贝”数组视图是必需的。步幅甚至可以是负数，这使得数组可以在内存中“向后”移动（例如，在像`obj[::-1]`或`obj[:, ::-1]`这样的切片中就会出现这种情况）。

![](img/pyda_1201.png)

###### 图 A-1. NumPy ndarray 对象

## NumPy dtype 层次结构

你可能偶尔会遇到需要检查数组包含整数、浮点数、字符串还是 Python 对象的代码。因为浮点数有多种类型（从`float16`到`float128`），检查 dtype 是否属于某个类型列表会非常冗长。幸运的是，dtype 有像`np.integer`和`np.floating`这样的超类，可以与`np.issubdtype`函数结合使用：

```
In [14]: ints = np.ones(10, dtype=np.uint16)

In [15]: floats = np.ones(10, dtype=np.float32)

In [16]: np.issubdtype(ints.dtype, np.integer)
Out[16]: True

In [17]: np.issubdtype(floats.dtype, np.floating)
Out[17]: True
```

你可以通过调用类型的`mro`方法来查看特定 dtype 的所有父类：

```
In [18]: np.float64.mro()
Out[18]: 
[numpy.float64,
 numpy.floating,
 numpy.inexact,
 numpy.number,
 numpy.generic,
 float,
 object]
```

因此，我们还有：

```
In [19]: np.issubdtype(ints.dtype, np.number)
Out[19]: True
```

大多数 NumPy 用户永远不需要了解这一点，但它偶尔很有用。有关 dtype 层次结构和父类-子类关系的图表，请参见图 A-2。^(1)

![](img/pyda_1202.png)

###### 图 A-2. NumPy dtype 类层次结构

# A.2 高级数组操作

除了花式索引、切片和布尔子集之外，还有很多处理数组的方法。虽然数据分析应用的大部分繁重工作都由 pandas 中的高级函数处理，但你可能在某些时候需要编写一个现有库中没有的数据算法。

## 重塑数组

在许多情况下，你可以将数组从一种形状转换为另一种形状，而无需复制任何数据。为此，请将表示新形状的元组传递给`reshape`数组实例方法。例如，假设我们有一个一维值数组，希望将其重新排列成一个矩阵（这在图 A-3 中进行了说明）：

```
In [20]: arr = np.arange(8)

In [21]: arr
Out[21]: array([0, 1, 2, 3, 4, 5, 6, 7])

In [22]: arr.reshape((4, 2))
Out[22]: 
array([[0, 1],
       [2, 3],
       [4, 5],
       [6, 7]])
```

![](img/pyda_1203.png)

###### 图 A-3. 按 C（行优先）或 Fortran（列优先）顺序重塑

多维数组也可以重塑：

```
In [23]: arr.reshape((4, 2)).reshape((2, 4))
Out[23]: 
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])
```

传递的形状维度之一可以是–1，在这种情况下，该维度的值将从数据中推断：

```
In [24]: arr = np.arange(15)

In [25]: arr.reshape((5, -1))
Out[25]: 
array([[ 0,  1,  2],
       [ 3,  4,  5],
       [ 6,  7,  8],
       [ 9, 10, 11],
       [12, 13, 14]])
```

由于数组的`shape`属性是一个元组，它也可以传递给`reshape`：

```
In [26]: other_arr = np.ones((3, 5))

In [27]: other_arr.shape
Out[27]: (3, 5)

In [28]: arr.reshape(other_arr.shape)
Out[28]: 
array([[ 0,  1,  2,  3,  4],
       [ 5,  6,  7,  8,  9],
       [10, 11, 12, 13, 14]])
```

`reshape`从一维到更高维度的相反操作通常称为*展平*或*拉平*：

```
In [29]: arr = np.arange(15).reshape((5, 3))

In [30]: arr
Out[30]: 
array([[ 0,  1,  2],
       [ 3,  4,  5],
       [ 6,  7,  8],
       [ 9, 10, 11],
       [12, 13, 14]])

In [31]: arr.ravel()
Out[31]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14])
```

如果结果中的值在原始数组中是连续的，`ravel`不会产生底层值的副本。`flatten`方法的行为类似于`ravel`，只是它总是返回数据的副本：

```
In [32]: arr.flatten()
Out[32]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14])
```

数据可以按不同的顺序重塑或拉平。对于 NumPy 新手来说，这是一个稍微有些微妙的话题，因此是下一个子主题。

## C 顺序与 Fortran 顺序

NumPy 能够适应内存中数据的多种不同布局。默认情况下，NumPy 数组是按*行优先*顺序创建的。从空间上讲，这意味着如果你有一个二维数据数组，数组中每一行的元素都存储在相邻的内存位置。行优先顺序的替代方案是*列优先*顺序，这意味着数据每一列中的值都存储在相邻的内存位置。

由于历史原因，行优先和列优先顺序也分别称为 C 顺序和 Fortran 顺序。在 FORTRAN 77 语言中，矩阵都是列优先的。

像`reshape`和`ravel`这样的函数接受一个`order`参数，指示使用数组中数据的顺序。在大多数情况下，这通常设置为`'C'`或`'F'`（也有较少使用的选项`'A'`和`'K'`；请参阅 NumPy 文档，并参考图 A-3 了解这些选项的说明）：

```
In [33]: arr = np.arange(12).reshape((3, 4))

In [34]: arr
Out[34]: 
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])

In [35]: arr.ravel()
Out[35]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])

In [36]: arr.ravel('F')
Out[36]: array([ 0,  4,  8,  1,  5,  9,  2,  6, 10,  3,  7, 11])
```

重塑超过两个维度的数组可能有点令人费解（参见图 A-3）。C 顺序和 Fortran 顺序之间的关键区别在于遍历维度的方式：

C/行优先顺序

*首先*遍历较高维度（例如，在轴 0 上前进之前先遍历轴 1）。

Fortran/列优先顺序

*最后*遍历较高维度（例如，在轴 1 上前进之前先遍历轴 0）。

## 连接和拆分数组

`numpy.concatenate`接受一个数组序列（元组、列表等），并沿输入轴按顺序将它们连接在一起：

```
In [37]: arr1 = np.array([[1, 2, 3], [4, 5, 6]])

In [38]: arr2 = np.array([[7, 8, 9], [10, 11, 12]])

In [39]: np.concatenate([arr1, arr2], axis=0)
Out[39]: 
array([[ 1,  2,  3],
       [ 4,  5,  6],
       [ 7,  8,  9],
       [10, 11, 12]])

In [40]: np.concatenate([arr1, arr2], axis=1)
Out[40]: 
array([[ 1,  2,  3,  7,  8,  9],
       [ 4,  5,  6, 10, 11, 12]])
```

有一些便捷函数，如`vstack`和`hstack`，用于常见的连接类型。前面的操作可以表示为：

```
In [41]: np.vstack((arr1, arr2))
Out[41]: 
array([[ 1,  2,  3],
       [ 4,  5,  6],
       [ 7,  8,  9],
       [10, 11, 12]])

In [42]: np.hstack((arr1, arr2))
Out[42]: 
array([[ 1,  2,  3,  7,  8,  9],
       [ 4,  5,  6, 10, 11, 12]])
```

另一方面，`split`沿一个轴将数组切分成多个数组：



# A.2 数组操作

## 数组拆分

```python
In [43]: arr = np.random.randn(5, 2)

In [44]: arr
Out[44]: 
array([[-0.2047,  0.4789],
       [-0.5194, -0.5557],
       [ 1.9658,  1.3934],
       [ 0.0929,  0.2817],
       [ 0.769 ,  1.2464]])

In [45]: first, second, third = np.split(arr, [1, 3])

In [46]: first
Out[46]: array([[-0.2047,  0.4789]])

In [47]: second
Out[47]: 
array([[-0.5194, -0.5557],
       [ 1.9658,  1.3934]])

In [48]: third
Out[48]: 
array([[0.0929, 0.2817],
       [0.769 , 1.2464]])
```

传递给 `np.split` 的值 `[1, 3]` 表示将数组拆分成几块的索引位置。

参见 表 A-1 了解所有相关的连接和拆分函数列表，其中一些函数仅作为非常通用的 `concatenate` 的便捷提供。

表 A-1. 数组连接函数

| 函数 | 描述 |
| --- | --- |
| `concatenate` | 最通用的函数，沿一个轴连接数组集合 |
| `vstack, row_stack` | 按行（沿轴 0）堆叠数组 |
| `hstack` | 按列（沿轴 1）堆叠数组 |
| `column_stack` | 类似 `hstack`，但先将 1D 数组转换为 2D 列向量 |
| `dstack` | 按“深度”（沿轴 2）堆叠数组 |
| `split` | 沿特定轴在传递的位置拆分数组 |
| `hsplit`/`vsplit` | 分别用于在轴 0 和轴 1 上拆分的便捷函数 |

### 堆叠辅助工具：`r_` 和 `c_`

在 NumPy 命名空间中有两个特殊对象 `r_` 和 `c_`，它们使堆叠数组更加简洁：

```python
In [49]: arr = np.arange(6)

In [50]: arr1 = arr.reshape((3, 2))

In [51]: arr2 = np.random.randn(3, 2)

In [52]: np.r_[arr1, arr2]
Out[52]: 
array([[ 0\.    ,  1\.    ],
       [ 2\.    ,  3\.    ],
       [ 4\.    ,  5\.    ],
       [ 1.0072, -1.2962],
       [ 0.275 ,  0.2289],
       [ 1.3529,  0.8864]])

In [53]: np.c_[np.r_[arr1, arr2], arr]
Out[53]: 
array([[ 0\.    ,  1\.    ,  0\.    ],
       [ 2\.    ,  3\.    ,  1\.    ],
       [ 4\.    ,  5\.    ,  2\.    ],
       [ 1.0072, -1.2962,  3\.    ],
       [ 0.275 ,  0.2289,  4\.    ],
       [ 1.3529,  0.8864,  5\.    ]])
```

这些还可以将切片转换为数组：

```python
In [54]: np.c_[1:6, -10:-5]
Out[54]: 
array([[  1, -10],
       [  2,  -9],
       [  3,  -8],
       [  4,  -7],
       [  5,  -6]])
```

有关 `c_` 和 `r_` 的更多用法，请参阅其文档字符串。

## 重复元素：`tile` 和 `repeat`

用于重复或复制数组以产生更大数组的两个有用工具是 `repeat` 和 `tile` 函数。`repeat` 将数组中的每个元素复制若干次，产生一个更大的数组：

```python
In [55]: arr = np.arange(3)

In [56]: arr
Out[56]: array([0, 1, 2])

In [57]: arr.repeat(3)
Out[57]: array([0, 0, 0, 1, 1, 1, 2, 2, 2])
```

> **注意**
> 在 NumPy 中，复制或重复数组的需求可能不如在其他数组编程框架（如 MATLAB）中常见。原因之一是 *广播* 通常能更好地满足这一需求，这是下一节的主题。

默认情况下，如果传递一个整数，每个元素将被重复该次数。如果传递一个整数数组，每个元素可以被重复不同的次数：

```python
In [58]: arr.repeat([2, 3, 4])
Out[58]: array([0, 0, 1, 1, 1, 2, 2, 2, 2])
```

多维数组可以沿特定轴重复其元素。

```python
In [59]: arr = np.random.randn(2, 2)

In [60]: arr
Out[60]: 
array([[-2.0016, -0.3718],
       [ 1.669 , -0.4386]])

In [61]: arr.repeat(2, axis=0)
Out[61]: 
array([[-2.0016, -0.3718],
       [-2.0016, -0.3718],
       [ 1.669 , -0.4386],
       [ 1.669 , -0.4386]])
```

请注意，如果未传递轴，数组将首先被展平，这可能不是你想要的。类似地，当重复多维数组时，你可以传递一个整数数组，以将给定切片重复不同的次数：

```python
In [62]: arr.repeat([2, 3], axis=0)
Out[62]: 
array([[-2.0016, -0.3718],
       [-2.0016, -0.3718],
       [ 1.669 , -0.4386],
       [ 1.669 , -0.4386],
       [ 1.669 , -0.4386]])

In [63]: arr.repeat([2, 3], axis=1)
Out[63]: 
array([[-2.0016, -2.0016, -0.3718, -0.3718, -0.3718],
       [ 1.669 ,  1.669 , -0.4386, -0.4386, -0.4386]])
```

另一方面，`tile` 是沿轴堆叠数组副本的快捷方式。从视觉上看，你可以认为它类似于“铺瓷砖”：

```python
In [64]: arr
Out[64]: 
array([[-2.0016, -0.3718],
       [ 1.669 , -0.4386]])

In [65]: np.tile(arr, 2)
Out[65]: 
array([[-2.0016, -0.3718, -2.0016, -0.3718],
       [ 1.669 , -0.4386,  1.669 , -0.4386]])
```

第二个参数是瓷砖的数量；对于标量，平铺是逐行进行的，而不是逐列进行的。`tile` 的第二个参数可以是一个元组，指示“平铺”的布局：

```python
In [66]: arr
Out[66]: 
array([[-2.0016, -0.3718],
       [ 1.669 , -0.4386]])

In [67]: np.tile(arr, (2, 1))
Out[67]: 
array([[-2.0016, -0.3718],
       [ 1.669 , -0.4386],
       [-2.0016, -0.3718],
       [ 1.669 , -0.4386]])

In [68]: np.tile(arr, (3, 2))
Out[68]: 
array([[-2.0016, -0.3718, -2.0016, -0.3718],
       [ 1.669 , -0.4386,  1.669 , -0.4386],
       [-2.0016, -0.3718, -2.0016, -0.3718],
       [ 1.669 , -0.4386,  1.669 , -0.4386],
       [-2.0016, -0.3718, -2.0016, -0.3718],
       [ 1.669 , -0.4386,  1.669 , -0.4386]])
```

## 花式索引等效方法：`take` 和 `put`

正如你可能从 第 4 章 中回忆起的，获取和设置数组子集的一种方法是使用整数数组进行 *花式* 索引：

```python
In [69]: arr = np.arange(10) * 100

In [70]: inds = [7, 1, 2, 6]

In [71]: arr[inds]
Out[71]: array([700, 100, 200, 600])
```

有替代的 `ndarray` 方法在仅对单个轴进行选择的特殊情况下很有用：

```python
In [72]: arr.take(inds)
Out[72]: array([700, 100, 200, 600])

In [73]: arr.put(inds, 42)

In [74]: arr
Out[74]: array([  0,  42,  42, 300, 400, 500,  42,  42, 800, 900])

In [75]: arr.put(inds, [40, 41, 42, 43])

In [76]: arr
Out[76]: array([  0,  41,  42, 300, 400, 500,  43,  40, 800, 900])
```

要沿其他轴使用 `take`，你可以传递 `axis` 关键字：

```python
In [77]: inds = [2, 0, 2, 1]

In [78]: arr = np.random.randn(2, 4)

In [79]: arr
Out[79]: 
array([[-0.5397,  0.477 ,  3.2489, -1.0212],
       [-0.5771,  0.1241,  0.3026,  0.5238]])

In [80]: arr.take(inds, axis=1)
Out[80]: 
array([[ 3.2489, -0.5397,  3.2489,  0.477 ],
       [ 0.3026, -0.5771,  0.3026,  0.1241]])
```

`put` 不接受 `axis` 参数，而是索引到数组的展平（一维，C 顺序）版本中。因此，当你需要使用索引数组在其他轴上设置元素时，最好使用基于 `[]` 的索引。

# A.3 广播

*广播* 决定了不同形状的数组之间如何进行操作。它可能是一个强大的特性，但也可能引起混淆，即使是经验丰富的用户也不例外。广播最简单的例子发生在将标量值与数组结合时：

```python
In [81]: arr = np.arange(5)

In [82]: arr
Out[82]: array([0, 1, 2, 3, 4])

In [83]: arr * 4
Out[83]: array([ 0,  4,  8, 12, 16])
```

这里我们说标量值 4 已被 *广播* 到乘法运算中的所有其他元素。

例如，我们可以通过减去列均值来对数组的每一列进行去均值处理。在这种情况下，只需减去一个包含每列均值的数组：

```python
In [84]: arr = np.random.randn(4, 3)

In [85]: arr.mean(0)
Out[85]: array([-0.3928, -0.3824, -0.8768])

In [86]: demeaned = arr - arr.mean(0)

In [87]: demeaned
Out[87]: 
array([[ 0.3937,  1.7263,  0.1633],
       [-0.4384, -1.9878, -0.9839],
       [-0.468 ,  0.9426, -0.3891],
       [ 0.5126, -0.6811,  1.2097]])

In [88]: demeaned.mean(0)
Out[88]: array([-0.,  0., -0.])
```




参见图 A-4 了解此操作的图示。将行去均值作为广播操作需要更加谨慎。幸运的是，只要遵循规则，就可以将潜在的低维值广播到数组的任何维度（例如，从二维数组的每一列中减去行均值）。

这引出了：

![](img/pyda_1204.png)

###### 图 A-4\. 使用一维数组在轴 0 上进行广播

即使作为经验丰富的 NumPy 用户，我也经常发现自己在思考广播规则时需要停下来画图。考虑最后一个例子，假设我们希望改为从每一行中减去均值。由于`arr.mean(0)`的长度为 3，它可以在轴 0 上进行广播，因为`arr`的尾部维度是 3，因此匹配。根据规则，要在轴 1 上进行减法（即从每一行中减去行均值），较小的数组必须具有形状`(4, 1)`：

```
In [89]: arr
Out[89]: 
array([[ 0.0009,  1.3438, -0.7135],
       [-0.8312, -2.3702, -1.8608],
       [-0.8608,  0.5601, -1.2659],
       [ 0.1198, -1.0635,  0.3329]])

In [90]: row_means = arr.mean(1)

In [91]: row_means.shape
Out[91]: (4,)

In [92]: row_means.reshape((4, 1))
Out[92]: 
array([[ 0.2104],
       [-1.6874],
       [-0.5222],
       [-0.2036]])

In [93]: demeaned = arr - row_means.reshape((4, 1))

In [94]: demeaned.mean(1)
Out[94]: array([ 0., -0.,  0.,  0.])
```

参见图 A-5 了解此操作的图示。

![](img/pyda_1205.png)

###### 图 A-5\. 在二维数组的轴 1 上进行广播

参见图 A-6 了解另一个图示，这次是在轴 0 上将一个二维数组添加到一个三维数组。

![](img/pyda_1206.png)

###### 图 A-6\. 在三维数组的轴 0 上进行广播

## 在其他轴上广播

使用更高维数组进行广播可能看起来更加令人费解，但这实际上是一个遵循规则的问题。如果不遵循，你会得到这样的错误：

```
In [95]: arr - arr.mean(1)
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-95-8b8ada26fac0> in <module>
----> 1 arr - arr.mean(1)
ValueError: operands could not be broadcast together with shapes (4,3) (4,) 
```

在轴 0 以外的轴上使用低维数组执行算术操作是很常见的。根据广播规则，较小数组中的“广播维度”必须为 1。在本文所示的行去均值示例中，这意味着将行均值重塑为形状`(4, 1)`而不是`(4,)`：

```
In [96]: arr - arr.mean(1).reshape((4, 1))
Out[96]: 
array([[-0.2095,  1.1334, -0.9239],
       [ 0.8562, -0.6828, -0.1734],
       [-0.3386,  1.0823, -0.7438],
       [ 0.3234, -0.8599,  0.5365]])
```

在三维情况下，在三个维度中的任何一个上进行广播都只是将数据重塑为形状兼容的问题。图 A-7 很好地可视化了在三维数组的每个轴上进行广播所需的形状。

因此，一个常见的问题是需要添加一个长度为 1 的新轴，专门用于广播目的。使用`reshape`是一个选项，但插入轴需要构造一个元组来指示新形状。这通常是一项繁琐的工作。因此，NumPy 数组提供了一种特殊的语法，通过索引来插入新轴。我们使用特殊的`np.newaxis`属性以及“完整”切片来插入新轴：

```
In [97]: arr = np.zeros((4, 4))

In [98]: arr_3d = arr[:, np.newaxis, :]

In [99]: arr_3d.shape
Out[99]: (4, 1, 4)

In [100]: arr_1d = np.random.normal(size=3)

In [101]: arr_1d[:, np.newaxis]
Out[101]: 
array([[-2.3594],
       [-0.1995],
       [-1.542 ]])

In [102]: arr_1d[np.newaxis, :]
Out[102]: array([[-2.3594, -0.1995, -1.542 ]])
```

![](img/pyda_1207.png)

###### 图 A-7\. 用于在三维数组上进行广播的兼容二维数组形状

因此，如果我们有一个三维数组并希望去均值轴 2，我们需要编写：

```
In [103]: arr = np.random.randn(3, 4, 5)

In [104]: depth_means = arr.mean(2)

In [105]: depth_means
Out[105]: 
array([[-0.4735,  0.3971, -0.0228,  0.2001],
       [-0.3521, -0.281 , -0.071 , -0.1586],
       [ 0.6245,  0.6047,  0.4396, -0.2846]])

In [106]: depth_means.shape
Out[106]: (3, 4)

In [107]: demeaned = arr - depth_means[:, :, np.newaxis]

In [108]: demeaned.mean(2)
Out[108]: 
array([[ 0.,  0., -0., -0.],
       [ 0.,  0., -0.,  0.],
       [ 0.,  0., -0., -0.]])
```

你可能想知道是否有办法在不牺牲性能的情况下对轴进行泛化去均值。有，但这需要一些索引技巧：

```
def demean_axis(arr, axis=0):
    means = arr.mean(axis)

    # This generalizes things like [:, :, np.newaxis] to N dimensions
    indexer = [slice(None)] * arr.ndim
    indexer[axis] = np.newaxis
    return arr - means[indexer]
```

## 通过广播设置数组值

控制算术操作的相同广播规则也适用于通过数组索引设置值。在简单情况下，我们可以这样做：

```
In [109]: arr = np.zeros((4, 3))

In [110]: arr[:] = 5

In [111]: arr
Out[111]: 
array([[5., 5., 5.],
       [5., 5., 5.],
       [5., 5., 5.],
       [5., 5., 5.]])
```

但是，如果我们有一个一维数组的值，我们希望将其设置到数组的列中，只要形状兼容，我们就可以这样做：

```
In [112]: col = np.array([1.28, -0.42, 0.44, 1.6])

In [113]: arr[:] = col[:, np.newaxis]

In [114]: arr
Out[114]: 
array([[ 1.28,  1.28,  1.28],
       [-0.42, -0.42, -0.42],
       [ 0.44,  0.44,  0.44],
       [ 1.6 ,  1.6 ,  1.6 ]])

In [115]: arr[:2] = [[-1.37], [0.509]]

In [116]: arr
Out[116]: 
array([[-1.37 , -1.37 , -1.37 ],
       [ 0.509,  0.509,  0.509],
       [ 0.44 ,  0.44 ,  0.44 ],
       [ 1.6  ,  1.6  ,  1.6  ]])
```

# A.4 高级 ufunc 用法

虽然许多 NumPy 用户只会使用通用函数提供的快速逐元素操作，但还有一些额外的功能偶尔可以帮助你编写更简洁的代码，而无需显式循环。

## ufunc 实例方法

NumPy 的每个二元 ufunc 都有特殊的方法来执行某些类型的特殊向量化操作。这些在表 A-2 中进行了总结，但我将给出几个具体的例子来说明它们是如何工作的。

`reduce`接受一个单个数组，并通过执行一系列二元操作来聚合其值，可选地沿某个轴。例如，对数组元素求和的另一种方法是使用`np.add.reduce`：

```
In [117]: arr = np.arange(10)

In [118]: np.add.reduce(arr)
Out[118]: 45

In [119]: arr.sum()
Out[119]: 45
```

起始值（例如，`add`的 0）取决于 ufunc。如果传递了轴，则沿该轴执行归约。这允许你以简洁的方式回答某些类型的问题。作为一个不那么平凡的例子，我们可以使用`np.logical_and`来检查数组每一行中的值是否已排序：

```
In [120]: np.random.seed(12346)  # for reproducibility

In [121]: arr = np.random.randn(5, 5)

In [122]: arr[::2].sort(1) # sort a few rows

In [123]: arr[:, :-1] < arr[:, 1:]
Out[123]: 
array([[ True,  True,  True,  True],
       [False,  True, False, False],
       [ True,  True,  True,  True],
       [ True, False,  True,  True],
       [ True,  True,  True,  True]])

In [124]: np.logical_and.reduce(arr[:, :-1] < arr[:, 1:], axis=1)
Out[124]: array([ True, False,  True, False,  True])
```

请注意，`logical_and.reduce`等同于`all`方法。




`accumulate` 通用函数方法与 `reduce` 的关系，类似于 `cumsum` 与 `sum` 的关系。它生成一个大小相同的数组，其中包含中间的“累积”值：

```
In [125]: arr = np.arange(15).reshape((3, 5))

In [126]: np.add.accumulate(arr, axis=1)
Out[126]: 
array([[ 0,  1,  3,  6, 10],
       [ 5, 11, 18, 26, 35],
       [10, 21, 33, 46, 60]])
```

`outer` 在两个数组之间执行成对的叉积：

```
In [127]: arr = np.arange(3).repeat([1, 2, 2])

In [128]: arr
Out[128]: array([0, 1, 1, 2, 2])

In [129]: np.multiply.outer(arr, np.arange(5))
Out[129]: 
array([[0, 0, 0, 0, 0],
       [0, 1, 2, 3, 4],
       [0, 1, 2, 3, 4],
       [0, 2, 4, 6, 8],
       [0, 2, 4, 6, 8]])
```

`outer` 的输出维度将是输入维度的连接：

```
In [130]: x, y = np.random.randn(3, 4), np.random.randn(5)

In [131]: result = np.subtract.outer(x, y)

In [132]: result.shape
Out[132]: (3, 4, 5)
```

最后一个方法 `reduceat` 执行“局部归约”，本质上是一个数组的“分组”操作，将数组的切片聚合在一起。它接受一个“分箱边界”序列，指示如何分割和聚合值：

```
In [133]: arr = np.arange(10)

In [134]: np.add.reduceat(arr, [0, 5, 8])
Out[134]: array([10, 18, 17])
```

结果是对 `arr[0:5]`、`arr[5:8]` 和 `arr[8:]` 执行的归约（此处为求和）。与其他方法一样，你可以传递 `axis` 参数：

```
In [135]: arr = np.multiply.outer(np.arange(4), np.arange(5))

In [136]: arr
Out[136]: 
array([[ 0,  0,  0,  0,  0],
       [ 0,  1,  2,  3,  4],
       [ 0,  2,  4,  6,  8],
       [ 0,  3,  6,  9, 12]])

In [137]: np.add.reduceat(arr, [0, 2, 4], axis=1)
Out[137]: 
array([[ 0,  0,  0],
       [ 1,  5,  4],
       [ 2, 10,  8],
       [ 3, 15, 12]])
```

有关通用函数方法的部分列表，请参见表 A-2。

### 表 A-2. 通用函数方法

| 方法 | 描述 |
| --- | --- |
| `accumulate(x)` | 聚合值，保留所有部分聚合结果 |
| `at(x, indices, b=None)` | 在 `x` 的指定索引处就地执行操作。参数 `b` 是需要两个数组输入的通用函数的第二个输入。 |
| `reduce(x)` | 通过连续应用操作来聚合值 |
| `reduceat(x, bins)` | “局部”归约或“分组”；归约连续的数据切片以生成聚合数组 |
| `outer(x, y)` | 对 `x` 和 `y` 中的所有元素对应用操作；结果数组的形状为 `x.shape + y.shape` |

## 在 Python 中编写新的通用函数

有多种方法可以创建自己的 NumPy 通用函数。最通用的方法是使用 NumPy C API，但这超出了本书的范围。在本节中，我们将探讨纯 Python 通用函数。

`numpy.frompyfunc` 接受一个 Python 函数以及输入和输出数量的规范。例如，一个简单的逐元素相加的函数可以指定为：

```
In [138]: def add_elements(x, y):
   .....:     return x + y

In [139]: add_them = np.frompyfunc(add_elements, 2, 1)

In [140]: add_them(np.arange(8), np.arange(8))
Out[140]: array([0, 2, 4, 6, 8, 10, 12, 14], dtype=object)
```

使用 `frompyfunc` 创建的函数总是返回 Python 对象的数组，这可能不太方便。幸运的是，有一个替代（但功能稍弱）的函数 `numpy.vectorize`，允许你指定输出类型：

```
In [141]: add_them = np.vectorize(add_elements, otypes=[np.float64])

In [142]: add_them(np.arange(8), np.arange(8))
Out[142]: array([ 0.,  2.,  4.,  6.,  8., 10., 12., 14.])
```

这些函数提供了一种创建类似通用函数的方法，但它们非常慢，因为它们需要 Python 函数调用来计算每个元素，这比 NumPy 基于 C 的通用函数循环慢得多：

```
In [143]: arr = np.random.randn(10000)

In [144]: %timeit add_them(arr, arr)
3.05 ms +- 62.8 us per loop (mean +- std. dev. of 7 runs, 100 loops each)

In [145]: %timeit np.add(arr, arr)
3.42 us +- 113 ns per loop (mean +- std. dev. of 7 runs, 100000 loops each)
```

本章后面我们将展示如何使用 [Numba 库](http://numba.pydata.org/) 在 Python 中创建快速的通用函数。

# A.5 结构化数组和记录数组

你可能已经注意到，到目前为止 `ndarray` 是一个*同质*的数据容器；也就是说，它表示一块内存，其中每个元素占据相同数量的字节，由 `dtype` 决定。表面上看，这似乎不允许你表示异构或表格数据。*结构化*数组是一种 `ndarray`，其中每个元素可以看作表示 C 语言中的一个*结构体*（因此得名“结构化”）或 SQL 表中具有多个命名字段的一行：

```
In [146]: dtype = [('x', np.float64), ('y', np.int32)]

In [147]: sarr = np.array([(1.5, 6), (np.pi, -2)], dtype=dtype)

In [148]: sarr
Out[148]: array([(1.5   ,  6), (3.1416, -2)], dtype=[('x', '<f8'), ('y', '<i4')])
```

有几种方法可以指定结构化 `dtype`（请参阅在线 NumPy 文档）。一种典型的方式是作为 `(field_name, field_data_type)` 元组的列表。现在，数组的元素是类似元组的对象，其元素可以像字典一样访问：

```
In [149]: sarr[0]
Out[149]: (1.5, 6)

In [150]: sarr[0]['y']
Out[150]: 6
```

字段名存储在 `dtype.names` 属性中。当你访问结构化数组上的字段时，会返回数据上的步幅视图，因此不会复制任何内容：

```
In [151]: sarr['x']
Out[151]: array([1.5   , 3.1416])
```

## 嵌套数据类型和多维字段

在指定结构化 `dtype` 时，你还可以传递一个形状（作为整数或元组）：

```
In [152]: dtype = [('x', np.int64, 3), ('y', np.int32)]

In [153]: arr = np.zeros(4, dtype=dtype)

In [154]: arr
Out[154]: 
array([([0, 0, 0], 0), ([0, 0, 0], 0), ([0, 0, 0], 0), ([0, 0, 0], 0)],
      dtype=[('x', '<i8', (3,)), ('y', '<i4')])
```

在这种情况下，`x` 字段现在对每条记录引用一个长度为 3 的数组：

```
In [155]: arr[0]['x']
Out[155]: array([0, 0, 0])
```

方便的是，访问 `arr['x']` 现在返回一个二维数组，而不是像前面示例中那样的一维数组：

```
In [156]: arr['x']
Out[156]: 
array([[0, 0, 0],
       [0, 0, 0],
       [0, 0, 0],
       [0, 0, 0]])
```

这使你能够将更复杂的嵌套结构表示为数组中的单个内存块。你也可以嵌套数据类型以创建更复杂的结构。这里有一个例子：

```
In [157]: dtype = [('x', [('a', 'f8'), ('b', 'f4')]), ('y', np.int32)]

In [158]: data = np.array([((1, 2), 5), ((3, 4), 6)], dtype=dtype)

In [159]: data['x']
Out[159]: array([(1., 2.), (3., 4.)], dtype=[('a', '<f8'), ('b', '<f4')])

In [160]: data['y']
Out[160]: array([5, 6], dtype=int32)

In [161]: data['x']['a']
Out[161]: array([1., 3.])
```

`pandas` DataFrame 不以相同的方式支持此功能，尽管它类似于层次化索引。

## 为什么使用结构化数组？

与 `pandas` DataFrame 相比，NumPy 结构化数组是更底层的工具。它们提供了一种将内存块解释为具有嵌套列的表格结构的方法。由于数组中的每个元素在内存中都表示为固定数量的字节，因此结构化数组提供了一种高效的方式来将数据写入和读出磁盘（包括内存映射）、通过网络传输数据以及其他类似用途。结构化数组中每个值的内存布局基于 C 编程语言中 `struct` 数据类型的二进制表示。



作为结构化数组的另一个常见用途，将数据文件写成固定长度记录的字节流是 C 和 C++代码中序列化数据的常用方法，这在工业界的遗留系统中有时会遇到。只要知道文件的格式（每条记录的大小，以及每个元素的顺序、字节大小和数据类型），就可以使用`np.fromfile`将数据读入内存。像这样的专门用途超出了本书的范围，但值得了解的是，这类操作是可能的。

# A.6 关于排序的更多内容

与 Python 内置的列表类似，`ndarray`的`sort`实例方法是*原地*排序，这意味着数组内容会被重新排列，而不会产生新的数组：

```
In [162]: arr = np.random.randn(6)

In [163]: arr.sort()

In [164]: arr
Out[164]: array([-1.082 ,  0.3759,  0.8014,  1.1397,  1.2888,  1.8413])
```

在对数组进行原地排序时，请记住，如果该数组是另一个`ndarray`的视图，那么原始数组也会被修改：

```
In [165]: arr = np.random.randn(3, 5)

In [166]: arr
Out[166]: 
array([[-0.3318, -1.4711,  0.8705, -0.0847, -1.1329],
       [-1.0111, -0.3436,  2.1714,  0.1234, -0.0189],
       [ 0.1773,  0.7424,  0.8548,  1.038 , -0.329 ]])

In [167]: arr[:, 0].sort()  # 原地排序第一列的值

In [168]: arr
Out[168]: 
array([[-1.0111, -1.4711,  0.8705, -0.0847, -1.1329],
       [-0.3318, -0.3436,  2.1714,  0.1234, -0.0189],
       [ 0.1773,  0.7424,  0.8548,  1.038 , -0.329 ]])
```

另一方面，`numpy.sort`会创建一个新的、已排序的数组副本。除此之外，它接受与`ndarray`的`sort`方法相同的参数（例如`kind`）：

```
In [169]: arr = np.random.randn(5)

In [170]: arr
Out[170]: array([-1.1181, -0.2415, -2.0051,  0.7379, -1.0614])

In [171]: np.sort(arr)
Out[171]: array([-2.0051, -1.1181, -1.0614, -0.2415,  0.7379])

In [172]: arr
Out[172]: array([-1.1181, -0.2415, -2.0051,  0.7379, -1.0614])
```

所有这些排序方法都接受一个`axis`参数，用于沿指定轴独立地对数据的各个部分进行排序：

```
In [173]: arr = np.random.randn(3, 5)

In [174]: arr
Out[174]: 
array([[ 0.5955, -0.2682,  1.3389, -0.1872,  0.9111],
       [-0.3215,  1.0054, -0.5168,  1.1925, -0.1989],
       [ 0.3969, -1.7638,  0.6071, -0.2222, -0.2171]])

In [175]: arr.sort(axis=1)

In [176]: arr
Out[176]: 
array([[-0.2682, -0.1872,  0.5955,  0.9111,  1.3389],
       [-0.5168, -0.3215, -0.1989,  1.0054,  1.1925],
       [-1.7638, -0.2222, -0.2171,  0.3969,  0.6071]])
```

你可能注意到，这些排序方法都没有提供按降序排序的选项。这在实践中是一个问题，因为数组切片产生的是视图，因此不会产生副本或需要任何计算工作。许多 Python 用户熟悉一个“技巧”：对于列表`values`，`values[::-1]`会返回一个逆序的列表。对于`ndarray`也是如此：

```
In [177]: arr[:, ::-1]
Out[177]: 
array([[ 1.3389,  0.9111,  0.5955, -0.1872, -0.2682],
       [ 1.1925,  1.0054, -0.1989, -0.3215, -0.5168],
       [ 0.6071,  0.3969, -0.2171, -0.2222, -1.7638]])
```

## 间接排序：`argsort`和`lexsort`

在数据分析中，你可能需要根据一个或多个键重新排列数据集。例如，一个关于某些学生的数据表可能需要先按姓氏排序，然后再按名字排序。这是一个*间接*排序的例子，如果你读过 pandas 相关的章节，你已经见过许多更高级的例子。给定一个或多个键（一个值数组或多个值数组），你希望获得一个整数*索引*数组（我口语化地称之为*索引器*），它告诉你如何重新排列数据以使其处于排序顺序。实现这一点的两种方法是`argsort`和`numpy.lexsort`。举个例子：

```
In [178]: values = np.array([5, 0, 1, 3, 2])

In [179]: indexer = values.argsort()

In [180]: indexer
Out[180]: array([1, 2, 4, 3, 0])

In [181]: values[indexer]
Out[181]: array([0, 1, 2, 3, 5])
```

一个更复杂的例子，这段代码根据二维数组的第一行重新排列数组：

```
In [182]: arr = np.random.randn(3, 5)

In [183]: arr[0] = values

In [184]: arr
Out[184]: 
array([[ 5\.    ,  0\.    ,  1\.    ,  3\.    ,  2\.    ],
       [-0.3636, -0.1378,  2.1777, -0.4728,  0.8356],
       [-0.2089,  0.2316,  0.728 , -1.3918,  1.9956]])

In [185]: arr[:, arr[0].argsort()]
Out[185]: 
array([[ 0\.    ,  1\.    ,  2\.    ,  3\.    ,  5\.    ],
       [-0.1378,  2.1777,  0.8356, -0.4728, -0.3636],
       [ 0.2316,  0.728 ,  1.9956, -1.3918, -0.2089]])
```

`lexsort`类似于`argsort`，但它对多个键数组执行间接的*字典序*排序。假设我们想要根据名字和姓氏对一些数据进行排序：

```
In [186]: first_name = np.array(['Bob', 'Jane', 'Steve', 'Bill', 'Barbara'])

In [187]: last_name = np.array(['Jones', 'Arnold', 'Arnold', 'Jones', 'Walters'])

In [188]: sorter = np.lexsort((first_name, last_name))

In [189]: sorter
Out[189]: array([1, 2, 3, 0, 4])

In [190]: list(zip(last_name[sorter], first_name[sorter]))
Out[190]: 
[('Arnold', 'Jane'),
 ('Arnold', 'Steve'),
 ('Jones', 'Bill'),
 ('Jones', 'Bob'),
 ('Walters', 'Barbara')]
```

`lexsort`在你第一次使用时可能会有点令人困惑，因为用于排序数据的键的顺序是从*最后*传递的数组开始的。在这里，`last_name`在`first_name`之前被使用。

## 替代排序算法

*稳定*排序算法会保持相等元素的相对位置。这在间接排序中尤其重要，因为相对顺序是有意义的：

```
In [191]: values = np.array(['2:first', '2:second', '1:first', '1:second',
   .....:                    '1:third'])

In [192]: key = np.array([2, 2, 1, 1, 1])

In [193]: indexer = key.argsort(kind='mergesort')

In [194]: indexer
Out[194]: array([2, 3, 4, 0, 1])

In [195]: values.take(indexer)
Out[195]: 
array(['1:first', '1:second', '1:third', '2:first', '2:second'],
      dtype='<U8')
```

唯一可用的稳定排序是*归并排序*，它保证`O(n log n)`的性能，但其平均性能比默认的快速排序方法要差。有关可用方法及其相对性能（以及性能保证）的摘要，请参见表 A-3。这不是大多数用户需要考虑的事情，但了解它的存在是有用的。

表 A-3. 数组排序方法

| 类型 | 速度 | 稳定 | 工作空间 | 最坏情况 |
| --- | --- | --- | --- | --- |
| `'quicksort'` | 1 | 否 | 0 | `O(n²)` |
| `'mergesort'` | 2 | 是 | `n / 2` | `O(n log n)` |
| `'heapsort'` | 3 | 否 | 0 | `O(n log n)` |

## 部分排序数组

排序的目标之一可能是确定数组中最大或最小的元素。NumPy 有快速方法`numpy.partition`和`np.argpartition`，用于围绕第`k`个最小元素对数组进行分区：

```
In [196]: np.random.seed(12345)

In [197]: arr = np.random.randn(20)

In [198]: arr
Out[198]: 
array([-0.2047,  0.4789, -0.5194, -0.5557,  1.9658,  1.3934,  0.0929,
        0.2817,  0.769 ,  1.2464,  1.0072, -1.2962,  0.275 ,  0.2289,
        1.3529,  0.8864, -2.0016, -0.3718,  1.669 , -0.4386])

In [199]: np.partition(arr, 3)
Out[199]: 
array([-2.0016, -1.2962, -0.5557, -0.5194, -0.3718, -0.4386, -0.2047,
        0.2817,  0.769 ,  0.4789,  1.0072,  0.0929,  0.275 ,  0.2289,
        1.3529,  0.8864,  1.3934,  1.9658,  1.669 ,  1.2464])
```

调用`np.partition(arr, 3)`后，结果中的前三个元素是数组中最小的三个值，但顺序不确定。`numpy.argpartition`类似于`numpy.argsort`，它返回将数据重新排列成等效顺序的索引：



```
In [200]: indices = np.argpartition(arr, 3)

In [201]: indices
Out[201]: 
array([16, 11,  3,  2, 17, 19,  0,  7,  8,  1, 10,  6, 12, 13, 14, 15,  5,
        4, 18,  9])

In [202]: arr.take(indices)
Out[202]: 
array([-2.0016, -1.2962, -0.5557, -0.5194, -0.3718, -0.4386, -0.2047,
        0.2817,  0.769 ,  0.4789,  1.0072,  0.0929,  0.275 ,  0.2289,
        1.3529,  0.8864,  1.3934,  1.9658,  1.669 ,  1.2464])
```

## numpy.searchsorted：在有序数组中查找元素

`searchsorted` 是一个数组方法，它对有序数组执行二分查找，返回数组中需要插入该值以保持数组有序的位置：

```
In [203]: arr = np.array([0, 1, 7, 12, 15])

In [204]: arr.searchsorted(9)
Out[204]: 3
```

你也可以传入一个值数组来获取一个索引数组：

```
In [205]: arr.searchsorted([0, 8, 11, 16])
Out[205]: array([0, 3, 3, 5])
```

你可能已经注意到，`searchsorted` 对 `0` 元素返回了 `0`。这是因为默认行为是返回一组相等值左侧的索引：

```
In [206]: arr = np.array([0, 0, 0, 1, 1, 1, 1])

In [207]: arr.searchsorted([0, 1])
Out[207]: array([0, 3])

In [208]: arr.searchsorted([0, 1], side='right')
Out[208]: array([3, 7])
```

作为 `searchsorted` 的另一个应用，假设我们有一个值在 0 到 10,000 之间的数组，以及一个单独的“分箱边界”数组，我们想用它来对数据进行分箱：

```
In [209]: data = np.floor(np.random.uniform(0, 10000, size=50))

In [210]: bins = np.array([0, 100, 1000, 5000, 10000])

In [211]: data
Out[211]: 
array([9940., 6768., 7908., 1709.,  268., 8003., 9037.,  246., 4917.,
       5262., 5963.,  519., 8950., 7282., 8183., 5002., 8101.,  959.,
       2189., 2587., 4681., 4593., 7095., 1780., 5314., 1677., 7688.,
       9281., 6094., 1501., 4896., 3773., 8486., 9110., 3838., 3154.,
       5683., 1878., 1258., 6875., 7996., 5735., 9732., 6340., 8884.,
       4954., 3516., 7142., 5039., 2256.])
```

为了得到每个数据点所属区间的标签（其中 1 表示区间 `[0, 100)`），我们可以简单地使用 `searchsorted`：

```
In [212]: labels = bins.searchsorted(data)

In [213]: labels
Out[213]: 
array([4, 4, 4, 3, 2, 4, 4, 2, 3, 4, 4, 2, 4, 4, 4, 4, 4, 2, 3, 3, 3, 3,
       4, 3, 4, 3, 4, 4, 4, 3, 3, 3, 4, 4, 3, 3, 4, 3, 3, 4, 4, 4, 4, 4,
       4, 3, 3, 4, 4, 3])
```

这可以与 pandas 的 `groupby` 结合使用，对数据进行分箱：

```
In [214]: pd.Series(data).groupby(labels).mean()
Out[214]: 
2     498.000000
3    3064.277778
4    7389.035714
dtype: float64
```

# A.7 使用 Numba 编写快速 NumPy 函数

[Numba](http://numba.pydata.org/) 是一个开源项目，它使用 CPU、GPU 或其他硬件为类 NumPy 数据创建快速函数。它使用 [LLVM 项目](http://llvm.org/) 将 Python 代码翻译成编译后的机器码。

为了介绍 Numba，让我们考虑一个纯 Python 函数，它使用 `for` 循环计算表达式 `(x - y).mean()`：

```
import numpy as np

def mean_distance(x, y):
    nx = len(x)
    result = 0.0
    count = 0
    for i in range(nx):
        result += x[i] - y[i]
        count += 1
    return result / count
```

这个函数非常慢：

```
In [209]: x = np.random.randn(10000000)

In [210]: y = np.random.randn(10000000)

In [211]: %timeit mean_distance(x, y)
1 loop, best of 3: 2 s per loop

In [212]: %timeit (x - y).mean()
100 loops, best of 3: 14.7 ms per loop
```

NumPy 版本快了 100 多倍。我们可以使用 `numba.jit` 函数将这个函数转换为编译后的 Numba 函数：

```
In [213]: import numba as nb

In [214]: numba_mean_distance = nb.jit(mean_distance)
```

我们也可以将其写成装饰器：

```
@nb.jit
def numba_mean_distance(x, y):
    nx = len(x)
    result = 0.0
    count = 0
    for i in range(nx):
        result += x[i] - y[i]
        count += 1
    return result / count
```

生成的函数实际上比向量化的 NumPy 版本更快：

```
In [215]: %timeit numba_mean_distance(x, y)
100 loops, best of 3: 10.3 ms per loop
```

Numba 无法编译所有纯 Python 代码，但它支持 Python 的一个显著子集，这对于编写数值算法非常有用。

Numba 是一个功能强大的库，支持不同类型的硬件、编译模式和用户扩展。它还能够编译 NumPy Python API 的大部分子集，而无需显式的 `for` 循环。Numba 能够识别可以编译为机器码的构造，同时将对 CPython API 的调用替换为它不知道如何编译的函数。Numba 的 `jit` 函数有一个选项 `nopython=True`，它将允许的代码限制为可以编译为 LLVM 而无需任何 Python C API 调用的 Python 代码。`jit(nopython=True)` 有一个更短的别名 `numba.njit`。

在前面的例子中，我们可以这样写：

```
from numba import float64, njit

@njit(float64(float64[:], float64[:]))
def mean_distance(x, y):
    return (x - y).mean()
```

我鼓励你通过阅读 [Numba 的在线文档](http://numba.pydata.org/) 来了解更多。下一节展示了创建自定义 NumPy ufunc 对象的示例。

## 使用 Numba 创建自定义 numpy.ufunc 对象

`numba.vectorize` 函数创建编译后的 NumPy ufunc，其行为类似于内置 ufunc。让我们考虑一个 `numpy.add` 的 Python 实现：

```
from numba import vectorize

@vectorize
def nb_add(x, y):
    return x + y
```

现在我们有：

```
In [13]: x = np.arange(10)

In [14]: nb_add(x, x)
Out[14]: array([  0.,   2.,   4.,   6.,   8.,  10.,  12.,  14.,  16.,  18.])

In [15]: nb_add.accumulate(x, 0)
Out[15]: array([  0.,   1.,   3.,   6.,  10.,  15.,  21.,  28.,  36.,  45.])
```

# A.8 高级数组输入与输出

在第 4 章中，我们熟悉了使用 `np.save` 和 `np.load` 将数组以二进制格式存储在磁盘上。对于更复杂的用法，还有许多额外的选项需要考虑。特别是，内存映射还有一个额外的好处，即允许你对无法放入内存的数据集执行某些操作。

## 内存映射文件

*内存映射*文件是一种与磁盘上的二进制数据进行交互的方法，就好像它存储在内存中的数组中一样。NumPy 实现了一个 `memmap` 对象，它类似于 ndarray，允许读取和写入大文件的小片段，而无需将整个数组读入内存。此外，`memmap` 具有与内存中数组相同的方法，因此可以替代许多需要 ndarray 的算法。

要创建新的内存映射，请使用 `np.memmap` 函数并传入文件路径、dtype、shape 和文件模式：

```
In [216]: mmap = np.memmap('mymmap', dtype='float64', mode='w+',
   .....:                  shape=(10000, 10000))

In [217]: mmap
Out[217]: 
memmap([[0., 0., 0., ..., 0., 0., 0.],
        [0., 0., 0., ..., 0., 0., 0.],
        [0., 0., 0., ..., 0., 0., 0.],
        ...,
        [0., 0., 0., ..., 0., 0., 0.],
        [0., 0., 0., ..., 0., 0., 0.],
        [0., 0., 0., ..., 0., 0., 0.]])
```

对 `memmap` 进行切片会返回磁盘上数据的视图：

```
In [218]: section = mmap[:5]
```

如果你向这些视图分配数据，它将被缓冲在内存中，这意味着如果你在另一个应用程序中读取该文件，更改不会立即反映在磁盘文件中。任何修改都可以通过调用 `flush` 同步到磁盘：
```



每当一个内存映射超出作用域并被垃圾回收时，任何更改也会被刷新到磁盘。当*打开一个现有的内存映射*时，你仍然必须指定`dtype`和`shape`，因为文件只是一块二进制数据，没有任何数据类型信息、形状或步幅：

```
In [223]: mmap = np.memmap('mymmap', dtype='float64', shape=(10000, 10000))

In [224]: mmap
Out[224]: 
memmap([[ 0.7584, -0.6605,  0.8626, ...,  0.6046, -0.6212,  2.0542],
        [-1.2113, -1.0375,  0.7093, ..., -1.4117, -0.1719, -0.8957],
        [-0.1419, -0.3375,  0.4329, ...,  1.2914, -0.752 , -0.44  ],
        ...,
        [ 0\.    ,  0\.    ,  0\.    , ...,  0\.    ,  0\.    ,  0\.    ],
        [ 0\.    ,  0\.    ,  0\.    , ...,  0\.    ,  0\.    ,  0\.    ],
        [ 0\.    ,  0\.    ,  0\.    , ...,  0\.    ,  0\.    ,  0\.    ]])
```

内存映射也适用于结构化或嵌套的 dtype，如前一节所述。

如果你在你的计算机上运行了这个示例，你可能想要删除我们上面创建的大文件：

```
In [225]: %xdel mmap

In [226]: !rm mymmap
```

## HDF5 和其他数组存储选项

PyTables 和 h5py 是两个 Python 项目，它们为在高效且可压缩的 HDF5 格式（HDF 代表*分层数据格式*）中存储数组数据提供了对 NumPy 友好的接口。你可以安全地在 HDF5 格式中存储数百 GB 甚至 TB 的数据。要了解更多关于在 Python 中使用 HDF5 的信息，我建议阅读 [pandas 在线文档](http://pandas.pydata.org)。

# A.9 性能提示

将数据处理代码调整为使用 NumPy 通常会使事情变得快得多，因为数组操作通常可以替代原本极其缓慢的纯 Python 循环。以下是一些提示，可帮助你从该库中获得最佳性能：

*   将 Python 循环和条件逻辑转换为数组操作和布尔数组操作

*   尽可能使用广播

*   使用数组视图（切片）以避免复制数据

*   利用 ufuncs 和 ufunc 方法

如果你在用尽 NumPy 本身提供的功能后仍无法获得所需的性能，请考虑用 C、Fortran 或 Cython 编写代码。我经常在自己的工作中使用 [Cython](http://cython.org)，作为一种以通常少得多的开发时间获得类似 C 性能的方式。

## 连续内存的重要性

虽然这个主题的全部内容有点超出本书的范围，但在某些应用中，数组的内存布局会显著影响计算速度。这部分基于与 CPU 缓存层次结构相关的性能差异；访问连续内存块的操作（例如，对 C 顺序数组的行求和）通常会是最快的，因为内存子系统会将相应的内存块缓冲到低延迟的 L1 或 L2 CPU 缓存中。此外，NumPy C 代码库中的某些代码路径针对连续情况进行了优化，可以避免通用的步幅内存访问。

说一个数组的内存布局是*连续的*，意味着元素在内存中存储的顺序与它们在数组中出现的顺序一致，遵循 Fortran（列优先）或 C（行优先）顺序。默认情况下，NumPy 数组被创建为 *C 连续* 或简称连续。列优先数组，例如 C 连续数组的转置，因此被称为 Fortran 连续。这些属性可以通过 `ndarray` 上的 `flags` 属性显式检查：

```
In [227]: arr_c = np.ones((100, 10000), order='C')

In [228]: arr_f = np.ones((100, 10000), order='F')

In [229]: arr_c.flags
Out[229]: 
  C_CONTIGUOUS : True
  F_CONTIGUOUS : False
  OWNDATA : True
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False

In [230]: arr_f.flags
Out[230]: 
  C_CONTIGUOUS : False
  F_CONTIGUOUS : True
  OWNDATA : True
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False

In [231]: arr_f.flags.f_contiguous
Out[231]: True
```

在这个例子中，理论上，对这些数组的行求和，`arr_c` 应该比 `arr_f` 更快，因为行在内存中是连续的。这里我使用 IPython 中的 `%timeit` 进行检查（这些结果在你的机器上可能不同）：

```
In [232]: %timeit arr_c.sum(1)
444 us +- 15.7 us per loop (mean +- std. dev. of 7 runs, 1000 loops each)

In [233]: %timeit arr_f.sum(1)
622 us +- 30.2 us per loop (mean +- std. dev. of 7 runs, 1000 loops each)
```

当你希望从 NumPy 中挤出更多性能时，这通常是一个值得投入精力的地方。如果你有一个数组没有所需的内存顺序，你可以使用 `copy` 并传递 `'C'` 或 `'F'`：

```
In [234]: arr_f.copy('C').flags
Out[234]: 
  C_CONTIGUOUS : True
  F_CONTIGUOUS : False
  OWNDATA : True
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False
```

在构造数组的视图时，请记住结果不保证是连续的：

```
In [235]: arr_c[:50].flags.contiguous
Out[235]: True

In [236]: arr_c[:, :50].flags
Out[236]: 
  C_CONTIGUOUS : False
  F_CONTIGUOUS : False
  OWNDATA : False
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False
```

^(1) 一些 dtype 的名称中带有尾随下划线。这些是为了避免 NumPy 特定类型和 Python 内置类型之间的变量名冲突。

# 附录 B. 关于 IPython 系统的更多信息

在第 2 章中，我们了解了使用 IPython shell 和 Jupyter notebook 的基础知识。在本章中，我们探讨了 IPython 系统中一些更深入的功能，这些功能可以在控制台或 Jupyter 中使用。

## B.1 使用命令历史

IPython 维护一个小型的磁盘数据库，其中包含你执行的每个命令的文本。这有多种用途：

*   以最少的输入搜索、补全和执行先前执行过的命令

*   在会话之间持久化命令历史

*   将输入/输出历史记录到文件

这些功能在 shell 中比在 notebook 中更有用，因为 notebook 设计上会记录每个代码单元格的输入和输出。

### 搜索和重用命令历史

IPython shell 允许你搜索并执行以前的代码或其他命令。这很有用，因为你可能经常发现自己在重复相同的命令，例如 `%run` 命令或其他一些代码片段。假设你运行了：

```
In[7]: %run first/second/third/data_script.py
```

然后探索了脚本的结果（假设它成功运行），结果发现你做了一个不正确的计算。在弄清楚问题并修改 `data_script.py` 后，你可以开始输入 `%run` 命令的几个字母，然后按 `Ctrl-P` 组合键或向上箭头键。这将搜索命令历史以查找与你输入的字母匹配的第一个先前命令。多次按 `Ctrl-P` 或向上箭头键将继续搜索历史记录。如果你错过了你想要执行的命令，别担心。你可以通过按 `Ctrl-N` 或向下箭头键在命令历史中*向前*移动。这样做了几次后，你可能会开始不假思索地按这些键！



使用 `Ctrl-R` 可以获得与 Unix 风格 shell（如 bash shell）中 `readline` 提供的相同的部分增量搜索功能。在 Windows 上，IPython 会模拟 `readline` 功能。要使用此功能，请按 `Ctrl-R`，然后输入你想搜索的输入行中包含的几个字符：

```
In [1]: a_command = foo(x, y, z)

(reverse-i-search)`com': a_command = foo(x, y, z)
```

按 `Ctrl-R` 将循环浏览历史记录中与你输入的字符匹配的每一行。

## 输入和输出变量

忘记将函数调用的结果赋值给变量可能会非常烦人。IPython 会话会将*输入*命令和输出 Python 对象的引用存储在特殊变量中。前两个输出分别存储在 `_`（一个下划线）和 `__`（两个下划线）变量中：

```
In [18]: 'input1'
Out[18]: 'input1'

In [19]: 'input2'
Out[19]: 'input2'

In [20]: __
Out[20]: 'input1'

In [21]: 'input3'
Out[21]: 'input3'

In [22]: _
Out[22]: 'input3'
```

输入变量存储在名为 `_iX` 的变量中，其中 `X` 是输入行号。对于每个输入变量，都有一个对应的输出变量 `_X`。因此，在输入第 27 行之后，会有两个新变量 `_27`（用于输出）和 `_i27`（用于输入）：

```
In [26]: foo = 'bar'

In [27]: foo
Out[27]: 'bar'

In [28]: _i27
Out[28]: u'foo'

In [29]: _27
Out[29]: 'bar'
```

由于输入变量是字符串，它们可以使用 Python 的 `eval` 关键字再次执行：

```
In [30]: eval(_i27)
Out[30]: 'bar'
```

这里的 `_i27` 指的是 `In [27]` 中输入的代码。

几个魔术函数允许你处理输入和输出历史记录。`%hist` 能够打印全部或部分输入历史记录，带或不带行号。`%reset` 用于清除交互式命名空间，并可选择性地清除输入和输出缓存。`%xdel` 魔术函数旨在从 IPython 机制中移除对*特定*对象的所有引用。有关这两个魔术函数的更多详细信息，请参阅文档。

### 警告

处理非常大的数据集时，请记住，IPython 的输入和输出历史记录可能会导致其中引用的对象无法被垃圾回收（释放内存），即使你使用 `del` 关键字从交互式命名空间中删除了变量。在这种情况下，谨慎使用 `%xdel` 和 `%reset` 可以帮助你避免遇到内存问题。

## B.2 与操作系统交互

IPython 的另一个功能是允许你访问文件系统和操作系统 shell。这意味着，除其他事项外，你可以像在 Windows 或 Unix（Linux、macOS）shell 中一样执行大多数标准命令行操作，而无需退出 IPython。这包括 shell 命令、更改目录以及将命令结果存储在 Python 对象（列表或字符串）中。还有命令别名和目录书签功能。

有关调用 shell 命令的魔术函数和语法的摘要，请参见 表 B-1。我将在接下来的几节中简要介绍这些功能。

**表 B-1. IPython 系统相关命令**

| 命令 | 描述 |
| --- | --- |
| `!cmd` | 在系统 shell 中执行 `cmd` |
| `output = !cmd args` | 运行 `cmd` 并将标准输出存储在 `output` 中 |
| `%alias alias_name cmd` | 为系统（shell）命令定义别名 |
| `%bookmark` | 使用 IPython 的目录书签系统 |
| `%cd directory` | 将系统工作目录更改为传递的目录 |
| `%pwd` | 返回当前系统工作目录 |
| `%pushd directory` | 将当前目录压入堆栈并更改为目标目录 |
| `%popd` | 更改为从堆栈顶部弹出的目录 |
| `%dirs` | 返回包含当前目录堆栈的列表 |
| `%dhist` | 打印已访问目录的历史记录 |
| `%env` | 以字典形式返回系统环境变量 |
| `%matplotlib` | 配置 matplotlib 集成选项 |

### Shell 命令和别名

在 IPython 中以感叹号 `!`（或 bang）开头的一行，告诉 IPython 在系统 shell 中执行 bang 之后的所有内容。这意味着你可以删除文件（使用 `rm` 或 `del`，取决于你的操作系统）、更改目录或执行任何其他进程。

你可以通过将用 `!` 转义的表达式赋值给变量，将 shell 命令的控制台输出存储在变量中。例如，在我通过以太网连接到互联网的 Linux 机器上，我可以将我的 IP 地址获取为 Python 变量：

```
In [1]: ip_info = !ifconfig wlan0 | grep "inet "

In [2]: ip_info[0].strip()
Out[2]: 'inet addr:10.0.0.11  Bcast:10.0.0.255  Mask:255.255.255.0'
```

返回的 Python 对象 `ip_info` 实际上是一个自定义列表类型，包含控制台输出的各种版本。

IPython 还可以在使用 `!` 时替换当前环境中定义的 Python 值。为此，请在变量名前加上美元符号 `$`：

```
In [3]: foo = 'test*'

In [4]: !ls $foo
test4.py  test.py  test.xml
```

`%alias` 魔术函数可以为 shell 命令定义自定义快捷方式。例如：

```
In [1]: %alias ll ls -l

In [2]: ll /usr
total 332
drwxr-xr-x   2 root root  69632 2012-01-29 20:36 bin/
drwxr-xr-x   2 root root   4096 2010-08-23 12:05 games/
drwxr-xr-x 123 root root  20480 2011-12-26 18:08 include/
drwxr-xr-x 265 root root 126976 2012-01-29 20:36 lib/
drwxr-xr-x  44 root root  69632 2011-12-26 18:08 lib32/
lrwxrwxrwx   1 root root      3 2010-08-23 16:02 lib64 -> lib/
drwxr-xr-x  15 root root   4096 2011-10-13 19:03 local/
drwxr-xr-x   2 root root  12288 2012-01-12 09:32 sbin/
drwxr-xr-x 387 root root  12288 2011-11-04 22:53 share/
drwxrwsr-x  24 root src    4096 2011-07-17 18:38 src/
```

你可以像在命令行上一样，通过用分号分隔来执行多个命令：

```
In [558]: %alias test_alias (cd examples; ls; cd ..)

In [559]: test_alias
macrodata.csv  spx.csv	tips.csv
```

你会注意到，IPython 会在会话关闭后立即“忘记”你交互式定义的任何别名。要创建永久别名，你需要使用配置系统。

### 目录书签系统

IPython 有一个目录书签系统，使你能够保存常用目录的别名，以便轻松跳转。例如，假设你想创建一个指向本书补充材料的书签：

```
In [6]: %bookmark py4da /home/wesm/code/pydata-book
```

完成此操作后，当我们使用 `%cd` 魔术函数时，我们可以使用任何已定义的书签：

```
In [7]: cd py4da
(bookmark:py4da) -> /home/wesm/code/pydata-book
/home/wesm/code/pydata-book
```

如果书签名称与当前工作目录中的目录名冲突，你可以使用 `-b` 标志来覆盖并使用书签位置。使用 `%bookmark` 的 `-l` 选项可以列出所有书签：

```
In [8]: %bookmark -l
Current bookmarks:
py4da -> /home/wesm/code/pydata-book-source
```

与别名不同，书签会在 IPython 会话之间自动持久化。

## B.3 软件开发工具

除了作为交互式计算和数据探索的舒适环境外，IPython 也可以成为通用 Python 软件开发的有用伙伴。在数据分析应用中，首先拥有*正确*的代码很重要。幸运的是，IPython 紧密集成并增强了内置的 Python `pdb` 调试器。其次，你希望你的代码是*快速*的。为此，IPython 提供了易于使用的代码计时和性能分析工具。我将在这里详细概述这些工具。

### 交互式调试器



IPython 的调试器在 `pdb` 的基础上增强了制表符补全、语法高亮以及异常回溯中每行的上下文信息。调试代码的最佳时机之一就是错误发生后立即进行。在异常发生后立即输入 `%debug` 命令，会调用“事后”调试器，并将你带入引发异常的栈帧：

```
In [2]: run examples/ipython_bug.py
---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
/home/wesm/code/pydata-book/examples/ipython_bug.py in <module>()
     13     throws_an_exception()
     14
---> 15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in calling_things()
     11 def calling_things():
     12     works_fine()
---> 13     throws_an_exception()
     14
     15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in throws_an_exception()
      7     a = 5
      8     b = 6
----> 9     assert(a + b == 10)
     10
     11 def calling_things():

AssertionError:

In [3]: %debug
> /home/wesm/code/pydata-book/examples/ipython_bug.py(9)throws_an_exception()
      8     b = 6
----> 9     assert(a + b == 10)
     10

ipdb>
```

进入调试器后，你可以执行任意 Python 代码，并探索每个栈帧内的所有对象和数据（这些数据已被解释器“保持存活”）。默认情况下，你会从发生错误的最低层级开始。通过按 `u`（向上）和 `d`（向下），你可以在栈跟踪的不同层级之间切换：

```
ipdb> u
> /home/wesm/code/pydata-book/examples/ipython_bug.py(13)calling_things()
     12     works_fine()
---> 13     throws_an_exception()
     14
```

执行 `%pdb` 命令会使 IPython 在任何异常发生后自动调用调试器，这种模式对许多用户来说会很有用。

使用调试器来辅助开发代码也很容易，特别是当你希望设置断点或单步执行函数或脚本以检查每个阶段的状态时。有几种方法可以实现这一点。第一种是使用带有 `-d` 标志的 `%run`，它会在执行传递脚本中的任何代码之前调用调试器。你必须立即按 `s`（单步进入）来进入脚本：

```
In [5]: run -d examples/ipython_bug.py
Breakpoint 1 at /home/wesm/code/pydata-book/examples/ipython_bug.py:1
NOTE: Enter 'c' at the ipdb>  prompt to start your script.
> <string>(1)<module>()

ipdb> s
--Call--
> /home/wesm/code/pydata-book/examples/ipython_bug.py(1)<module>()
1---> 1 def works_fine():
      2     a = 5
      3     b = 6
```

在此之后，如何逐步处理文件就取决于你了。例如，在前面的异常中，我们可以在调用 `works_fine` 函数之前设置一个断点，并通过按 `c`（继续）运行脚本直到到达断点：

```
ipdb> b 12
ipdb> c
> /home/wesm/code/pydata-book/examples/ipython_bug.py(12)calling_things()
     11 def calling_things():
2--> 12     works_fine()
     13     throws_an_exception()
```

此时，你可以 `step` 进入 `works_fine()` 或通过按 `n`（下一步）执行 `works_fine()` 并前进到下一行：

```
ipdb> n
> /home/wesm/code/pydata-book/examples/ipython_bug.py(13)calling_things()
2    12     works_fine()
---> 13     throws_an_exception()
     14
```

然后，我们可以单步进入 `throws_an_exception` 并前进到发生错误的行，并查看作用域中的变量。请注意，调试器命令优先于变量名；在这种情况下，可以在变量前加上 `!` 来检查其内容：

```
ipdb> s
--Call--
> /home/wesm/code/pydata-book/examples/ipython_bug.py(6)throws_an_exception()
      5
----> 6 def throws_an_exception():
      7     a = 5

ipdb> n
> /home/wesm/code/pydata-book/examples/ipython_bug.py(7)throws_an_exception()
      6 def throws_an_exception():
----> 7     a = 5
      8     b = 6

ipdb> n
> /home/wesm/code/pydata-book/examples/ipython_bug.py(8)throws_an_exception()
      7     a = 5
----> 8     b = 6
      9     assert(a + b == 10)

ipdb> n
> /home/wesm/code/pydata-book/examples/ipython_bug.py(9)throws_an_exception()
      8     b = 6
----> 9     assert(a + b == 10)
     10

ipdb> !a
5
ipdb> !b
6
```

根据我的经验，熟练掌握交互式调试器需要时间和练习。完整的调试器命令目录请参见 表 B-2。如果你习惯使用 IDE，可能会觉得基于终端的调试器起初有点不近人情，但随着时间的推移会有所改善。一些 Python IDE 拥有出色的 GUI 调试器，因此大多数用户都能找到适合自己的工具。

### 表 B-2. (I)Python 调试器命令

| 命令 | 动作 |
| --- | --- |
| `h(elp)` | 显示命令列表 |
| `help` `command` | 显示 `command` 的文档 |
| `c(ontinue)` | 恢复程序执行 |
| `q(uit)` | 退出调试器，不再执行任何代码 |
| `b(reak)` `number` | 在当前文件的 `number` 行设置断点 |
| `b` `path/to/file.py:number` | 在指定文件的 `number` 行设置断点 |
| `s(tep)` | 单步*进入*函数调用 |
| `n(ext)` | 执行当前行并前进到当前层级的下一行 |
| `u(p)`/`d(own)` | 在函数调用栈中向上/向下移动 |
| `a(rgs)` | 显示当前函数的参数 |
| `debug` `statement` | 在新的（递归）调试器中调用语句 `statement` |
| `l(ist)` `statement` | 显示当前栈层级的当前位置和上下文 |
| `w(here)` | 打印带有当前位置上下文的完整栈跟踪 |

### 使用调试器的其他方法

还有其他几种有用的方法来调用调试器。第一种是使用一个特殊的 `set_trace` 函数（以 `pdb.set_trace` 命名），它基本上是一个“穷人版的断点”。这里有两个小技巧，你可能想放在某个地方供通用使用（可能像我一样将它们添加到你的 IPython 配置文件中）：

```
from IPython.core.debugger import Pdb

def set_trace():
    Pdb(.set_trace(sys._getframe().f_back)

def debug(f, *args, **kwargs):
    pdb = Pdb()
    return pdb.runcall(f, *args, **kwargs)
```

第一个函数 `set_trace` 提供了一种方便的方法，可以在代码中的任何位置设置断点。你可以在代码的任何部分使用 `set_trace`，以便在需要更仔细检查时临时停止（例如，就在异常发生之前）：

```
In [7]: run examples/ipython_bug.py
> /home/wesm/code/pydata-book/examples/ipython_bug.py(16)calling_things()
     15     set_trace()
---> 16     throws_an_exception()
     17
```

按 `c`（继续）将使代码正常恢复，不会造成任何损害。

我们刚才看到的 `debug` 函数使你能够轻松地在任意函数调用上启动交互式调试器。假设我们编写了如下函数，并希望单步执行其逻辑：

```
def f(x, y, z=1):
    tmp = x + y
    return tmp / z
```

通常使用 `f` 看起来像 `f(1, 2, z=3)`。要改为单步进入 `f`，请将 `f` 作为第一个参数传递给 `debug`，后面跟着要传递给 `f` 的位置参数和关键字参数：

```
In [6]: debug(f, 1, 2, z=3)
> <ipython-input>(2)f()
      1 def f(x, y, z):
----> 2     tmp = x + y
      3     return tmp / z

ipdb>
```

多年来，这两个技巧为我节省了大量时间。

最后，调试器可以与 `%run` 结合使用。通过使用 `%run -d` 运行脚本，你将直接进入调试器，准备好设置任何断点并启动脚本：

```
In [1]: %run -d examples/ipython_bug.py
Breakpoint 1 at /home/wesm/code/pydata-book/examples/ipython_bug.py:1
NOTE: Enter 'c' at the ipdb>  prompt to start your script.
> <string>(1)<module>()

ipdb>
```

添加 `-b` 和一个行号会启动调试器并已设置好断点：



## 代码计时：`%time` 和 `%timeit`

对于更大规模或运行时间更长的数据分析应用，您可能希望测量各个组件、单条语句或函数调用的执行时间。您可能需要一份报告，了解在复杂过程中哪些函数耗时最多。幸运的是，IPython 使您能够在开发和测试代码时方便地获取这些信息。

使用内置的 `time` 模块及其函数 `time.clock` 和 `time.time` 手动计时代码通常既繁琐又重复，因为您必须编写相同的、枯燥的样板代码：

```python
import time
start = time.time()
for i in range(iterations):
    # some code to run here
elapsed_per = (time.time() - start) / iterations
```

由于这是一个非常常见的操作，IPython 提供了两个魔法函数 `%time` 和 `%timeit` 来为您自动化此过程。

`%time` 运行一条语句一次，报告总执行时间。假设我们有一个大型字符串列表，并且想要比较选择所有以特定前缀开头的字符串的不同方法。这里有一个包含 600,000 个字符串的列表，以及两种选择仅以 `'foo'` 开头的字符串的相同方法：

```python
# a very large list of strings
strings = ['foo', 'foobar', 'baz', 'qux',
           'python', 'Guido Van Rossum'] * 100000

method1 = [x for x in strings if x.startswith('foo')]

method2 = [x for x in strings if x[:3] == 'foo']
```

看起来它们在性能上应该差不多，对吧？我们可以使用 `%time` 来确认：

```
In [561]: %time method1 = [x for x in strings if x.startswith('foo')]
CPU times: user 0.19 s, sys: 0.00 s, total: 0.19 s
Wall time: 0.19 s

In [562]: %time method2 = [x for x in strings if x[:3] == 'foo']
CPU times: user 0.09 s, sys: 0.00 s, total: 0.09 s
Wall time: 0.09 s
```

`Wall time`（“挂钟时间”的缩写）是主要关注的数字。因此，看起来第一种方法耗时超过两倍，但这并不是一个非常精确的测量。如果您自己多次尝试 `%time` 这些语句，您会发现结果有些波动。要获得更精确的测量，请使用 `%timeit` 魔法函数。给定任意一条语句，它有一种启发式方法，会多次运行该语句以产生更准确的平均运行时间（这些结果在您的系统上可能不同）：

```
In [563]: %timeit [x for x in strings if x.startswith('foo')]
10 loops, best of 3: 159 ms per loop

In [564]: %timeit [x for x in strings if x[:3] == 'foo']
10 loops, best of 3: 59.3 ms per loop
```

这个看似无害的例子说明，理解 Python 标准库、NumPy、pandas 以及本书中使用的其他库的性能特征是值得的。在更大规模的数据分析应用中，这些毫秒会开始累积起来！

`%timeit` 对于分析执行时间非常短的语句和函数特别有用，甚至可以达到微秒（百万分之一秒）或纳秒（十亿分之一秒）级别。这些时间量似乎微不足道，但当然，一个 20 微秒的函数调用 100 万次会比一个 5 微秒的函数多花 15 秒。在前面的例子中，我们可以非常直接地比较这两个字符串操作以了解它们的性能特征：

```
In [565]: x = 'foobar'

In [566]: y = 'foo'

In [567]: %timeit x.startswith(y)
1000000 loops, best of 3: 267 ns per loop

In [568]: %timeit x[:3] == y
10000000 loops, best of 3: 147 ns per loop
```

## 基本性能分析：`%prun` 和 `%run -p`

代码性能分析与代码计时密切相关，不同之处在于它关注的是确定时间花在*哪里*。主要的 Python 性能分析工具是 `cProfile` 模块，它完全不特定于 IPython。`cProfile` 在执行程序或任何任意代码块时，会跟踪每个函数花费的时间。

使用 `cProfile` 的一种常见方式是在命令行上运行整个程序，并输出每个函数的聚合时间。假设我们有一个脚本，在循环中执行一些线性代数运算（计算一系列 100 × 100 矩阵的最大绝对特征值）：

```python
import numpy as np
from numpy.linalg import eigvals

def run_experiment(niter=100):
    K = 100
    results = []
    for _ in range(niter):
        mat = np.random.randn(K, K)
        max_eigenvalue = np.abs(eigvals(mat)).max()
        results.append(max_eigenvalue)
    return results
some_results = run_experiment()
print('Largest one we saw: {0}'.format(np.max(some_results)))
```

您可以在命令行中使用以下命令通过 `cProfile` 运行此脚本：

```
python -m cProfile cprof_example.py
```

如果您尝试这样做，您会发现输出是按函数名排序的。这使得很难直观地看出时间主要花在哪里，因此使用 `-s` 标志指定*排序顺序*很有用：

```
$ python -m cProfile -s cumulative cprof_example.py
Largest one we saw: 11.923204422
    15116 function calls (14927 primitive calls) in 0.720 seconds

Ordered by: cumulative time

ncalls  tottime  percall  cumtime  percall filename:lineno(function)
     1    0.001    0.001    0.721    0.721 cprof_example.py:1(<module>)
   100    0.003    0.000    0.586    0.006 linalg.py:702(eigvals)
   200    0.572    0.003    0.572    0.003 {numpy.linalg.lapack_lite.dgeev}
     1    0.002    0.002    0.075    0.075 __init__.py:106(<module>)
   100    0.059    0.001    0.059    0.001 {method 'randn')
     1    0.000    0.000    0.044    0.044 add_newdocs.py:9(<module>)
     2    0.001    0.001    0.037    0.019 __init__.py:1(<module>)
     2    0.003    0.002    0.030    0.015 __init__.py:2(<module>)
     1    0.000    0.000    0.030    0.030 type_check.py:3(<module>)
     1    0.001    0.001    0.021    0.021 __init__.py:15(<module>)
     1    0.013    0.013    0.013    0.013 numeric.py:1(<module>)
     1    0.000    0.000    0.009    0.009 __init__.py:6(<module>)
     1    0.001    0.001    0.008    0.008 __init__.py:45(<module>)
   262    0.005    0.000    0.007    0.000 function_base.py:3178(add_newdoc)
   100    0.003    0.000    0.005    0.000 linalg.py:162(_assertFinite)
   ...
```

仅显示了输出的前 15 行。最简单的阅读方式是向下扫描 `cumtime` 列，查看每个函数*内部*花费的总时间。请注意，如果一个函数调用了其他函数，*计时器不会停止运行*。`cProfile` 记录每个函数调用的开始和结束时间，并使用这些信息来生成计时结果。

除了命令行用法外，`cProfile` 也可以通过编程方式使用，以分析任意代码块，而无需运行新进程。IPython 通过 `%prun` 命令和 `%run` 的 `-p` 选项为此功能提供了便捷的接口。`%prun` 接受与 `cProfile` 相同的“命令行选项”，但将分析任意 Python 语句，而不是整个 *.py* 文件：



```
In [4]: %prun -l 7 -s cumulative run_experiment()
         4203 次函数调用，耗时 0.643 秒

按累计时间排序
由于限制 <7>，列表从 32 项缩减为 7 项

调用次数  总时间  每次调用  累计时间  每次调用  文件名:行号(函数)
     1    0.000    0.000    0.643    0.643 <string>:1(<module>)
     1    0.001    0.001    0.643    0.643 cprof_example.py:4(run_experiment)
   100    0.003    0.000    0.583    0.006 linalg.py:702(eigvals)
   200    0.569    0.003    0.569    0.003 {numpy.linalg.lapack_lite.dgeev}
   100    0.058    0.001    0.058    0.001 {method 'randn'}
   100    0.003    0.000    0.005    0.000 linalg.py:162(_assertFinite)
   200    0.002    0.000    0.002    0.000 {method 'all' of 'numpy.ndarray'}
```

类似地，调用 `%run -p -s cumulative cprof_example.py` 与命令行方式效果相同，只是你无需离开 IPython 环境。

在 Jupyter notebook 中，你可以使用 `%%prun` 魔术命令（两个 `%` 符号）来分析整个代码块。这会弹出一个单独的窗口显示分析结果。这对于快速解答诸如“为什么那段代码运行时间这么长？”之类的问题非常有用。

在使用 IPython 或 Jupyter 时，还有其他工具可以帮助你更轻松地理解分析结果。其中之一是 [SnakeViz](https://github.com/jiffyclub/snakeviz/)，它使用 d3.js 生成分析结果的交互式可视化图表。

## 逐行分析函数

在某些情况下，你从 `%prun`（或其他基于 `cProfile` 的分析方法）获得的信息可能无法完全反映函数的执行时间全貌，或者结果可能过于复杂，按函数名聚合后难以解读。针对这种情况，有一个名为 `line_profiler` 的小型库（可通过 PyPI 或包管理工具获取）。它包含一个 IPython 扩展，启用了一个新的魔术函数 `%lprun`，可以对一个或多个函数进行逐行分析。你可以通过修改 IPython 配置（参见 IPython 文档或本章后面的配置部分）来启用此扩展，添加以下行：

```
# 要加载的 IPython 扩展的点分模块名列表。
c.InteractiveShellApp.extensions = ['line_profiler']
```

你也可以运行命令：

```
%load_ext line_profiler
```

`line_profiler` 可以通过编程方式使用（参见完整文档），但当在 IPython 中交互式使用时，它可能最为强大。假设你有一个模块 `prof_mod`，其中包含以下进行 NumPy 数组操作的代码（如果你想重现此示例，请将此代码放入新文件 `prof_mod.py`）：

```
from numpy.random import randn

def add_and_sum(x, y):
    added = x + y
    summed = added.sum(axis=1)
    return summed

def call_function():
    x = randn(1000, 1000)
    y = randn(1000, 1000)
    return add_and_sum(x, y)
```

如果我们想了解 `add_and_sum` 函数的性能，`%prun` 给出如下结果：

```
In [569]: %run prof_mod

In [570]: x = randn(3000, 3000)

In [571]: y = randn(3000, 3000)

In [572]: %prun add_and_sum(x, y)
         4 次函数调用，耗时 0.049 秒
   按内部时间排序
   调用次数  总时间  每次调用  累计时间  每次调用  文件名:行号(函数)
        1    0.036    0.036    0.046    0.046 prof_mod.py:3(add_and_sum)
        1    0.009    0.009    0.009    0.009 {method 'sum' of 'numpy.ndarray'}
        1    0.003    0.003    0.049    0.049 <string>:1(<module>)
```

这并没有提供太多有用信息。激活 `line_profiler` IPython 扩展后，会有一个新的命令 `%lprun` 可用。用法上的唯一区别是，我们必须指示 `%lprun` 我们希望分析哪个或哪些函数。通用语法是：

```
%lprun -f func1 -f func2 statement_to_profile
```

在这种情况下，我们想分析 `add_and_sum`，所以我们运行：

```
In [573]: %lprun -f add_and_sum add_and_sum(x, y)
Timer unit: 1e-06 s
File: prof_mod.py
Function: add_and_sum at line 3
Total time: 0.045936 s
Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
     3                                           def add_and_sum(x, y):
     4         1        36510  36510.0     79.5      added = x + y
     5         1         9425   9425.0     20.5      summed = added.sum(axis=1)
     6         1            1      1.0      0.0      return summed
```

这会更容易解读。在这种情况下，我们分析了语句中使用的同一个函数。查看前面的模块代码，我们也可以调用 `call_function` 并分析它以及 `add_and_sum`，从而获得代码性能的全貌：

```
In [574]: %lprun -f add_and_sum -f call_function call_function()
Timer unit: 1e-06 s
File: prof_mod.py
Function: add_and_sum at line 3
Total time: 0.005526 s
Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
     3                                           def add_and_sum(x, y):
     4         1         4375   4375.0     79.2      added = x + y
     5         1         1149   1149.0     20.8      summed = added.sum(axis=1)
     6         1            2      2.0      0.0      return summed
File: prof_mod.py
Function: call_function at line 8
Total time: 0.121016 s
Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
     8                                           def call_function():
     9         1        57169  57169.0     47.2      x = randn(1000, 1000)
    10         1        58304  58304.0     48.2      y = randn(1000, 1000)
    11         1         5543   5543.0      4.6      return add_and_sum(x, y)
```

作为一般经验法则，我倾向于使用 `%prun` (`cProfile`) 进行“宏观”分析，使用 `%lprun` (`line_profiler`) 进行“微观”分析。深入了解这两种工具是值得的。

> **注意**
>
> 你必须明确指定希望用 `%lprun` 分析的函数名称的原因是，“追踪”每一行执行时间的开销很大。追踪不相关的函数可能会显著改变分析结果。

## 使用 IPython 进行高效代码开发的技巧

以一种易于开发、调试并最终*交互式*使用的方式编写代码，对许多用户来说可能是一种范式转变。有些程序性细节，如代码重载，可能需要一些调整，还有编码风格方面的考虑。

因此，实施本节描述的大部分策略更像是一门艺术而非科学，需要你进行一些实验，以确定一种对你有效的 Python 代码编写方式。最终，你希望以一种易于迭代使用、能够尽可能轻松地探索程序或函数运行结果的方式来组织代码。我发现，为 IPython 设计的软件比仅设计为独立命令行应用程序运行的代码更容易使用。当出现问题，而你必须诊断你或他人可能在数月或数年前编写的代码中的错误时，这一点变得尤为重要。

### 重载模块依赖项

在 Python 中，当你输入 `import some_lib` 时，`some_lib` 中的代码会被执行，其中定义的所有变量、函数和导入都存储在新创建的 `some_lib` 模块命名空间中。下次你输入 `import some_lib` 时，你将获得对现有模块命名空间的引用。交互式 IPython 代码开发中潜在的困难出现在，例如，你 `%run` 一个依赖于其他模块的脚本，而你可能已经对这些模块进行了更改。假设我在 *test_script.py* 中有以下代码：
```



```
import some_lib

x = 5
y = [1, 2, 3, 4]
result = some_lib.get_answer(x, y)
```

如果你执行了 `%run test_script.py`，然后修改了 `some_lib.py`，那么下次再执行 `%run test_script.py` 时，由于 Python 的“一次加载”模块系统，你仍然会得到 `some_lib.py` 的*旧版本*。这种行为与一些其他数据分析环境（如 MATLAB）不同，后者会自动传播代码更改。^(1) 为了应对这个问题，你有几个选择。第一种方法是使用标准库中 `importlib` 模块的 `reload` 函数：

```
import some_lib
import importlib

importlib.reload(some_lib)
```

这保证了每次运行 `test_script.py` 时，你都会获得 `some_lib.py` 的一个全新副本。显然，如果依赖关系更深，在各处插入 `reload` 的用法可能会有点棘手。针对这个问题，IPython 有一个特殊的 `dreload` 函数（*不是*魔术函数），用于“深度”（递归）重载模块。如果我运行 `some_lib.py` 然后输入 `dreload(some_lib)`，它将尝试重新加载 `some_lib` 及其所有依赖项。不幸的是，这并非在所有情况下都有效，但当它有效时，它比必须重启 IPython 要好得多。

## 代码设计技巧

这里没有简单的万能公式，但以下是一些我在自己的工作中发现有效的高层次原则。

### 保持相关对象和数据存活

在为命令行编写的程序中，看到类似以下结构的代码并不罕见：

```
from my_functions import g

def f(x, y):
    return g(x + y)

def main():
    x = 6
    y = 7.5
    result = x + y

if __name__ == '__main__':
    main()
```

你看出如果在 IPython 中运行这个程序可能会出什么问题了吗？程序运行结束后，`main` 函数中定义的结果或对象在 IPython shell 中都将无法访问。一个更好的方法是让 `main` 中的代码直接在模块的全局命名空间中执行（或者在 `if __name__ == '__main__':` 块中，如果你希望模块也可以被导入的话）。这样，当你 `%run` 代码时，你将能够查看 `main` 中定义的所有变量。这等同于在 Jupyter notebook 的单元格中定义顶层变量。

### 扁平优于嵌套

深度嵌套的代码让我想到洋葱的许多层。在测试或调试一个函数时，你必须剥开多少层洋葱才能到达感兴趣的代码？“扁平优于嵌套”是 Python 之禅的一部分，它也普遍适用于为交互式使用而开发的代码。让函数和类尽可能解耦和模块化，会使它们更容易测试（如果你正在编写单元测试）、调试和交互式使用。

### 克服对较长文件的恐惧

如果你来自 Java（或其他类似语言）背景，你可能被告知要保持文件简短。在许多语言中，这是合理的建议；过长通常是一个糟糕的“代码异味”，表明可能需要重构或重组。然而，在使用 IPython 开发代码时，处理 10 个虽小但相互关联的文件（比如每个文件少于 100 行）通常比处理两三个较长的文件更让你头疼。更少的文件意味着需要重载的模块更少，编辑时在文件间跳转也更少。我发现维护较大的模块，每个模块都具有高度的*内部*内聚性（代码都与解决同类问题相关），要实用得多，也更符合 Python 风格。在迭代出一个解决方案后，当然有时将较大的文件重构为较小的文件是有意义的。

显然，我不支持将这个论点推向极端，那就是把所有代码都放在一个巨大的文件中。为大型代码库找到一个合理且直观的模块和包结构通常需要一些工作，但在团队中尤其重要。每个模块应该内部内聚，并且应该尽可能明显地找到负责每个功能领域的函数和类。

# B.5 高级 IPython 功能

充分利用 IPython 系统可能会让你以稍微不同的方式编写代码，或者深入研究其配置。

## 让你自己的类对 IPython 友好

IPython 会尽力为你检查的任何对象显示一个控制台友好的字符串表示。对于许多对象，如字典、列表和元组，使用内置的 `pprint` 模块来进行漂亮的格式化。然而，在用户定义的类中，你必须自己生成所需的字符串输出。假设我们有以下这个小类：

```
class Message:
    def __init__(self, msg):
        self.msg = msg
```

如果你这样写了，你会失望地发现你的类的默认输出并不太好：

```
In [576]: x = Message('I have a secret')

In [577]: x
Out[577]: <__main__.Message instance at 0x60ebbd8>
```

IPython 获取 `__repr__` 魔术方法返回的字符串（通过执行 `output = repr(obj)`）并将其打印到控制台。因此，我们可以在前面的类中添加一个简单的 `__repr__` 方法，以获得更有用的输出：

```
class Message:
    def __init__(self, msg):
        self.msg = msg

    def __repr__(self):
        return 'Message: %s' % self.msg
```

```
In [579]: x = Message('I have a secret')

In [580]: x
Out[580]: Message: I have a secret
```

## 配置文件和配置

IPython 和 Jupyter 环境的外观（颜色、提示符、行间距等）和行为的大多数方面都可以通过一个广泛的配置系统进行配置。以下是你可以通过配置做的一些事情：

*   更改配色方案

*   更改输入和输出提示符的外观，或删除 `Out` 之后和下一个 `In` 提示符之前的空行

*   执行任意的 Python 语句列表（例如，你经常使用的导入语句或任何你希望每次启动 IPython 时发生的事情）

*   启用始终开启的 IPython 扩展，如 `line_profiler` 中的 `%lprun` 魔术命令

*   启用 Jupyter 扩展

*   定义你自己的魔术命令或系统别名

IPython shell 的配置在特殊的 `ipython_config.py` 文件中指定，这些文件通常位于用户主目录的 `.ipython/` 目录中。配置基于特定的*配置文件*执行。当你正常启动 IPython 时，默认加载存储在 `profile_default` 目录中的*默认配置文件*。因此，在我的 Linux 操作系统上，我的默认 IPython 配置文件的完整路径是：

```
/home/wesm/.ipython/profile_default/ipython_config.py
```

要在你的系统上初始化此文件，请在终端中运行：

```
ipython profile create default
```

我将省略此文件内容的完整细节。幸运的是，它有注释描述每个配置选项的用途，所以我将留给读者去尝试和自定义。另一个有用的功能是，可以拥有*多个配置文件*。假设你想有一个为特定应用程序或项目量身定制的替代 IPython 配置。创建一个新配置文件需要输入以下内容：

```
ipython profile create secret_project
```

完成此操作后，编辑新创建的 `profile_secret_project` 目录中的配置文件，然后像这样启动 IPython：

```
$ ipython --profile=secret_project
Python 3.8.0 | packaged by conda-forge | (default, Nov 22 2019, 19:11:19)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.22.0 -- An enhanced Interactive Python. Type '?' for help.

IPython profile: secret_project
```

一如既往，在线 IPython 文档是获取有关配置文件和配置更多信息的绝佳资源。




Jupyter 的配置方式略有不同，因为你可以将其笔记本用于 Python 以外的语言。要创建一个类似的 Jupyter 配置文件，请运行：

```
jupyter notebook --generate-config
```

这会将一个默认配置文件写入你主目录下的 `*.jupyter/jupyter_notebook_config.py*` 目录。根据你的需求编辑此文件后，你可以将其重命名为不同的文件，例如：

```
$ mv ~/.jupyter/jupyter_notebook_config.py ~/.jupyter/my_custom_config.py
```

启动 Jupyter 时，你可以添加 `--config` 参数：

```
jupyter notebook --config=~/.jupyter/my_custom_config.py
```

## B.6 结论

当你学习本书中的代码示例并提升你的 Python 编程技能时，我鼓励你继续了解 IPython 和 Jupyter 生态系统。由于这些项目旨在提高用户生产力，你可能会发现一些工具，使你能够比单独使用 Python 语言及其计算库更轻松地完成工作。

你还可以在 [nbviewer 网站](https://nbviewer.jupyter.org/) 上找到大量有趣的 Jupyter 笔记本。

^(1) 由于一个模块或包可能在特定程序的许多不同地方被导入，Python 会在第一次导入时缓存模块的代码，而不是每次执行模块中的代码。否则，模块化和良好的代码组织可能会导致应用程序效率低下。

## 关于作者

**Wes McKinney** 是一位常驻纽约的软件开发者和企业家。2007 年在麻省理工学院完成数学本科学位后，他前往康涅狄格州格林威治的 AQR 资本管理公司从事量化金融工作。由于对繁琐的数据分析工具感到沮丧，他学习了 Python 并开始构建后来成为 pandas 项目的内容。他现在是 Python 数据社区的活跃成员，并倡导在数据分析、金融和统计计算应用中使用 Python。

Wes 后来成为 DataPad 的联合创始人兼首席执行官，该公司的技术资产和团队于 2014 年被 Cloudera 收购。此后，他参与了大数据技术，加入了 Apache 软件基金会的 Apache Arrow 和 Apache Parquet 项目的管理委员会。2016 年，他加入了纽约市的 Two Sigma 投资公司，在那里他继续致力于通过开源软件使数据分析更快、更轻松。

