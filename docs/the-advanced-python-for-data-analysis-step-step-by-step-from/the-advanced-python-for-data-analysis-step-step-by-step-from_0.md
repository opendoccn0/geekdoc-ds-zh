# Python 数据分析高级指南：从中级到高级的 Python 编码、NumPy、Pandas 数据分析分步指南。快速提升技能


![](img/image_rsrcDF.jpg)




## 引言

在当今 AI、机器学习和数据科学成为主导技术的世界里，所有这些技术都以某种方式依赖于 Python 编程语言。因此，精通 Python 可以为你的职业生涯打开许多大门，并让你有机会获得全球范围内一些最好的职位。

我希望作为读者的你，要么是 Python 初学者，要么正在努力成为专家，或者可能正在用更难的问题挑战自己的 Python 技能。无论你如何评估自己的 Python 技能水平，尝试参与 Python 项目无疑会提升你的技能，并为你应对外部竞争激烈的世界积累资本。虽然 Python 书籍和教程非常有帮助，并提供了相当详细的知识，但你学习成果的最终考验将来自于你能够编写代码并创造出属于自己的东西的能力。

在直接跳入项目创意之前，让我们先了解一下 Python 项目如何帮助你成为一名 Python 开发者，以及在开始任何 Python 项目之前你应该考虑哪个平台。

## 初级 Python 项目创意

这里我们为初级 Python 开发者列出了 Python 项目。

- **文字游戏生成器**：这个 Python 初级项目是初级软件开发者的良好开端，因为它涉及字符串、变量和连接等概念。文字游戏生成器教你如何操作用户输入的数据，因为文字游戏指的是用户输入的一系列内容。用户的输入可以是形容词、代词，甚至是动词。在所有输入完成后，应用程序会获取所有数据并将其排列以构建一个故事模板。
- **猜数字**：这个项目是一个令人兴奋的有趣游戏，适合初学者构建。程序生成一个 1 到 10 或 1 到 100 之间（任何指定范围）的随机数，用户必须在计算机给出提示后猜出这个数字。每次用户猜错时，系统会给出更多提示以帮助他们更容易猜出数字，但代价是分数会降低。提示可以是任何数学线索，如倍数、可整除、大于或小于，或所有这些的组合。该程序还需要函数来检查用户是否输入了实际数字，将输入数字与实际数字进行比较，并找出两个数字之间的差值。
- **石头剪刀布**：这个程序或小游戏是在你找不到人一起玩或独自隔离时设计的。这个程序需要许多函数，让我们来概述一下每个函数。
    - 一个随机函数：生成石头、剪刀或布。
    - 一个验证函数：检查动作的有效性。
    - 一个结果函数：宣布本轮的获胜者。
    - 一个记分员：跟踪分数。
    程序要求用户在程序做出动作之前先出招。一旦动作被验证，输入就会被评估，输入可以是字符串或字母。评估输入字符串后，结果函数决定获胜者，记分员函数更新本轮的分数。
- **网页拦截器**：我们都知道在浏览网络时，许多不需要的网站会弹出来分散我们的注意力。这个项目在这种情况下很有帮助，因为它可以构建来阻止某些网站打开。该程序对那些容易分心、在处理严肃事务时切换到社交媒体网站的人很有益处。
- **二分查找算法**：这个名称足以概述该项目。该程序要求你创建一个从 0 到你选择的任意范围的数字列表，每个后续数字之间相差 2。当用户输入一个要搜索的随机数时，程序通过将列表分成两半开始搜索。搜索前半部分是否包含所需数字，如果找到，则拒绝后半部分，反之亦然。搜索持续进行，直到找到数字或子数组大小变为零。这个 Python 项目创意也可以帮助你编写一个在列表中搜索元素的程序。

## 中级 Python 项目

1.  **计算器**：构建这个项目，你将学会设计图形用户界面，并熟悉像 Tkinter 这样的库。这个库使你能够创建按钮来执行不同的操作，并在屏幕上显示结果。
2.  **闹钟**：这是一个有趣的命令行界面（CLI）Python 应用程序，适合中级开发者。全球各地的人们都在设备中使用闹钟功能，但这个项目可以稍作修改。可以将一些特定的 YouTube 链接添加到一个文本文件中，项目被编程为当用户设置闹钟时，代码会从视频中随机选择一个链接并开始播放 YouTube 链接。
3.  **井字棋**：这个游戏在我们所有人中都很受欢迎，作为 Python 项目构建也很有趣。我敢肯定我们大多数人都知道怎么玩，但让我快速回顾一下。这是一个两人游戏，包含一个九宫格。每个玩家选择他们的动作，用 O 或 X 标记他们的格子，每次机会标记一个。成功将他们的标记连成一条线（无论是对角线、水平线还是垂直线）的玩家获胜。对另一个玩家的挑战是阻止对手的游戏，同时也要形成自己的链条。为了用 Python 构建这个项目，你可以使用 Pygame Python 库，它包含了所有的计算机图形和声音。
4.  **目录树生成器**：这个项目对于可视化文件和目录之间的关系以及使它们的定位易于理解非常有用。可以使用 Python OS 库来列出特定目录中的文件和目录。这个项目的优秀框架是 Docopt 和 Argparse。
5.  **货币转换器**：这是一个带有简单 GUI 的直接项目。这个名称非常清楚地描述了项目的作用，即将货币从一种单位转换为另一种单位。例如，将印度卢比转换为美元或欧元。可以使用标准的 Python 接口 Tkinter 来设计和开发这个应用程序。

## 高级项目创意

1.  **内容聚合器**：浏览不同的网站和文章以寻找优质和真实的内容是一个耗时的过程。这个 Python 项目可以帮助你节省寻找内容的时间。内容聚合器搜索流行网站以查找相关内容，然后将所有内容汇编起来，为用户提供无偏见的内容。
2.  **抄袭检查器**：随着内容创作和博客成为市场上良好的业务之一，每个人都想尝试，但有些人缺乏足够的资金来为他们的文章进行免费的抄袭检查，因为大多数抄袭检查器不是免费的。可以在这里构建一个 Python 抄袭检查器，使用自然语言处理库以及搜索 API 来搜索 Google 的前几页并检测是否存在抄袭。
3.  **网络爬虫**：网络爬虫项目是一个自动化脚本，旨在浏览互联网并存储某些网页的内容。网络爬虫特别有用，可以使用其程序中的多线程概念来查找最新信息。爬虫机器人是使用 Python 的 request 模块或 Scrapy 构建的，Scrapy 是一个专门为网络抓取和通过 API 提取数据而设计的 Python 开源网络爬虫框架。在这里你可以看到这个 python 项目的源代码。
4.  **音乐播放器**：构建你自己的个人音乐播放器怎么样？这对我来说听起来真的很令人兴奋。创建并构建不仅是一个普通的音乐应用，而且是一个搜索文件并探索你的程序目录以查找音乐的应用。构建一个交互式界面供其他用户使用。考虑添加诸如浏览曲目、音量控制、歌曲/艺术家/专辑/电影显示、数据库管理、算法构建和数据处理等功能，以开发一个功能齐全的交互式应用。
5.  **Instagram 照片下载器**：当你希望删除 Instagram 账户但希望保留你的图片收藏时，这个应用程序就派上用场了。因为这个应用程序使用用户凭证打开他们的账户，然后查找他们朋友的 ID 并下载他们的照片。

本书关注的是在 Python 中操作、处理、清理和分析数据的具体细节。它也是针对数据密集型应用量身定制的、关于 Python 科学计算的实用、现代入门。这是一本关于你需要有效解决广泛数据分析问题所需的 Python 语言和库部分的书。本书不是一本关于使用 Python 作为实现语言的分析方法的阐述。

当我说“数据”时，我具体指的是什么？主要关注的是结构化数据，这是一个刻意模糊的术语，涵盖了许多不同的常见数据形式，例如：

- 多维数组（矩阵）
- 表格或类似电子表格的数据，其中每列可以是不同的类型（字符串、数值、日期或其他）。这包括通常存储在关系数据库或制表符或逗号分隔的文本文件中的大多数数据类型
- 通过关键列相互关联的多个数据表（对于 SQL 用户来说，这些是主键或外键）
- 均匀或不均匀间隔的时间序列

这绝不是一个完整的列表。尽管可能并不总是显而易见，但很大一部分数据集可以转换为更适合分析和建模的结构化形式。如果不能，也许可以从数据集中提取特征到结构化形式中。例如，一组新闻文章可以被处理成一个词频表，然后可以用来进行情感分析。

大多数电子表格程序（如 Microsoft Excel，可能是世界上使用最广泛的数据分析工具）的用户对这些类型的数据都不会陌生。

## 为何选择 Python 进行数据分析？

对许多人（包括我自己）来说，Python 语言很容易让人爱上。自 1991 年首次出现以来，Python 已成为最受欢迎的动态编程语言之一，与 Perl、Ruby 等并列。近年来，Python 和 Ruby 因其众多的 Web 框架（如 Rails（Ruby）和 Django（Python））在构建网站方面变得特别受欢迎。这类语言通常被称为脚本语言，因为它们可以用来编写快速而粗糙的小程序或脚本。我不喜欢“脚本语言”这个术语，因为它带有一种不能用于构建关键任务软件的含义。在解释型语言中，Python 因其庞大而活跃的科学计算社区而脱颖而出。自 21 世纪初以来，Python 在科学计算领域的采用（包括行业应用和学术研究）显著增加。

对于数据分析和交互式、探索性计算以及数据可视化，Python 不可避免地会与许多其他领域特定的开源和商业编程语言和工具（如 R、MATLAB、SAS、Stata 等）进行比较。近年来，Python 改进的库支持（主要是 pandas）使其成为数据操作任务的有力替代方案。结合 Python 在通用编程方面的优势，它是构建以数据为中心的应用程序的绝佳单一语言选择。

## Python 作为粘合剂

Python 作为科学计算平台成功的部分原因在于它易于集成 C、C++和 FORTRAN 代码。大多数现代计算环境共享一组类似的遗留 FORTRAN 和 C 库，用于执行线性代数、优化、积分、快速傅里叶变换和其他类似算法。对于许多使用 Python 将 30 年遗留软件粘合在一起的公司和国家实验室来说，情况也是如此。

大多数程序由少量代码组成，其中大部分时间都花在这些代码上，而大量的“粘合代码”则不经常运行。在许多情况下，粘合代码的执行时间微不足道；将精力投入到优化计算瓶颈上最为有效，有时通过将代码移动到像 C 这样的低级语言来实现。

在过去的几年里，Cython 项目（http://cython.org）已成为为 Python 创建快速编译扩展以及与 C 和 C++代码接口的首选方式之一。

## 解决“两种语言”问题

在许多组织中，使用更领域特定的计算语言（如 MATLAB 或 R）来研究、原型设计和测试新想法，然后将这些想法移植到用 Java、C#或 C++编写的更大生产系统中，是很常见的。人们越来越发现，Python 不仅适合进行研究和原型设计，也适合构建生产系统。我相信越来越多的公司会走这条路，因为让科学家和技术人员使用同一套编程工具通常会带来显著的组织效益。

## 为何不选择 Python？

虽然 Python 是构建计算密集型科学应用和大多数通用系统的绝佳环境，但也有一些用途可能不太适合 Python。

由于 Python 是一种解释型编程语言，通常大多数 Python 代码的运行速度会比用 Java 或 C++等编译语言编写的代码慢得多。由于程序员的时间通常比 CPU 时间更宝贵，许多人乐于做出这种权衡。然而，在对延迟要求非常低的应用程序（例如高频交易系统）中，使用像 C++这样的低级、低生产力语言来编程以实现最大性能可能是值得的。

Python 不是高度并发、多线程应用程序的理想语言，特别是具有许多 CPU 密集型线程的应用程序。原因在于它具有所谓的全局解释器锁（GIL），这是一种防止解释器一次执行多个 Python 字节码指令的机制。GIL 存在的技术原因超出了本书的范围，但就目前而言，GIL 似乎不太可能很快消失。虽然在许多大数据处理应用程序中，可能需要计算机集群在合理的时间内处理数据集，但仍然存在需要单进程、多线程系统的情况。

这并不是说 Python 不能执行真正的多线程、并行代码；只是这些代码不能在单个 Python 进程中执行。例如，Cython 项目具有与 OpenMP（一个用于并行计算的 C 框架）轻松集成的功能，以并行化循环，从而显著加速数值算法。

## 核心 Python 库

对于那些不太熟悉科学 Python 生态系统和本书中使用的库的人，我提供以下每个库的概述。

### NumPy

NumPy，即 Numerical Python 的缩写，是 Python 科学计算的基础包。本书的大部分内容将基于 NumPy 和构建在 NumPy 之上的库。它提供了，除其他外：

- 一个快速高效的多维数组对象`ndarray`
- 用于对数组执行逐元素计算或数组之间数学运算的函数
- 用于将基于数组的数据集读写到磁盘的工具
- 线性代数运算、傅里叶变换和随机数生成
- 用于将 C、C++和 Fortran 代码集成到 Python 中的工具

除了 NumPy 为 Python 添加的快速数组处理能力外，它在数据分析方面的主要目的之一是作为算法之间传递数据的主要容器。对于数值数据，NumPy 数组比其他内置 Python 数据结构更高效地存储和操作数据。此外，用低级语言（如 C 或 Fortran）编写的库可以操作存储在 NumPy 数组中的数据，而无需复制任何数据。

### Pandas

Pandas 提供了丰富的数据结构和函数，旨在使处理结构化数据变得快速、简单和富有表现力。正如你将看到的，它是使 Python 成为强大而高效的数据分析环境的关键要素之一。本书中将使用的主要 pandas 对象是`DataFrame`，一个二维的、表格化的、面向列的数据结构，具有行和列标签：

```
>>> frame
   Total bill   tip     sex smoker  day    time  size
1      16.99  1.01  Female     No  Sun  Dinner     2
2      10.34  1.66    Male     No  Sun  Dinner     3
3      21.01  3.50    Male     No  Sun  Dinner     3
4      23.68  3.31    Male     No  Sun  Dinner     2
5      24.59  3.61  Female     No  Sun  Dinner     4
6      25.29  4.71    Male     No  Sun  Dinner     4
7       8.77  2.00    Male     No  Sun  Dinner     2
8      26.88  3.12    Male     No  Sun  Dinner     4
9      15.04  1.96    Male     No  Sun  Dinner     2
10     14.78  3.23    Male     No  Sun  Dinner     2
```

Pandas 结合了 NumPy 的高性能数组计算功能以及电子表格和关系数据库（如 SQL）的灵活数据操作能力。它提供了复杂的索引功能，可以轻松地重塑、切片和切块、执行聚合以及选择数据子集。Pandas 是我们在本书中将使用的主要工具。

对于金融用户，pandas 具有丰富的高性能时间序列功能和工具，非常适合处理金融数据。事实上，我最初设计 pandas 就是作为金融数据分析应用的理想工具。

对于使用 R 语言进行统计计算的用户，`DataFrame`这个名字会很熟悉，因为该对象是根据类似的 R `data.frame`对象命名的。然而，它们并不相同；R 中`data.frame`提供的功能本质上是 pandas `DataFrame`提供的功能的一个严格子集。虽然这是一本关于 Python 的书，但我偶尔会与 R 进行比较，因为它是使用最广泛的开源数据分析环境之一，并且许多读者会熟悉它。

pandas 这个名字本身来源于面板数据（panel data），一个计量经济学中用于多维结构化数据集的术语，以及 Python 数据分析本身。

### Matplotlib

Matplotlib 是用于生成图表和其他 2D 数据可视化的最流行的 Python 库。它最初由 John D. Hunter (JDH)创建，现在由一个大型开发团队维护。它非常适合创建适合出版的图表。它与 IPython（见下文）集成良好，从而为绘图和探索数据提供了舒适的交互式环境。图表也是交互式的；你可以放大图表的一部分，并使用图表窗口中的工具栏平移图表。

### IPython

IPython 是标准科学 Python 工具集中的组件，它将所有内容联系在一起。它为交互式和探索性计算提供了强大而高效的环境。它是一个增强的 Python shell，旨在加速 Python 代码的编写、测试和调试。它对于交互式处理数据和使用 matplotlib 可视化数据特别有用。IPython 通常涉及我大部分的 Python 工作，包括运行、调试和测试代码。

除了基于标准终端的 IPython shell 外，该项目还提供：

- 一个类似 Mathematica 的 HTML 笔记本，用于通过 Web 浏览器连接到 IPython（稍后会详细介绍）。
- 一个基于 Qt 框架的 GUI 控制台，具有内联绘图、多行编辑和语法高亮功能
- 一个用于交互式并行和分布式计算的基础设施

我将专门用一章来介绍 IPython 以及如何充分利用其功能。我强烈建议在阅读本书时使用它。

### SciPy

SciPy 是一组解决科学计算中许多不同标准问题领域的软件包集合。以下是包含的一些软件包示例：

- `scipy.integrate`：数值积分例程和微分方程求解器
- `scipy.linalg`：线性代数例程和矩阵分解，扩展了`numpy.linalg`提供的功能。
- `scipy.optimize`：函数优化器（最小化器）和求根算法
- `scipy.signal`：信号处理工具
- `scipy.sparse`：稀疏矩阵和稀疏线性系统求解器
- `scipy.special`：对 SPECFUN 的封装，SPECFUN 是一个实现许多常见数学函数（如 gamma 函数）的 Fortran 库
- `scipy.stats`：标准连续和离散概率分布（密度函数、采样器、连续分布函数）、各种统计检验和更多描述性统计
- `scipy.weave`：使用内联 C++代码加速数组计算的工具

NumPy 和 SciPy 共同构成了对 MATLAB 及其一些附加工具箱的合理完整的计算替代方案。

## 安装与设置

由于每个人使用 Python 的应用程序不同，因此没有单一的解决方案来设置 Python 和所需的附加软件包。许多读者可能没有一个完整的科学 Python 环境来跟随本书，因此我将在这里给出在每个操作系统上设置的详细说明。我建议使用以下基础 Python 发行版之一：

- **Enthought Python Distribution**：来自 Enthought（http://www.enthought.com）的科学导向的 Python 发行版。这包括 EPDFree，一个免费的基础科学发行版（包含 NumPy、SciPy、matplotlib、Chaco 和 IPython）和 EPD Full，一个包含 100 多个跨多个领域的科学软件包的综合套件。EPD Full 对学术用途免费，但对非学术用户收取年费。
- **Python(x,y)**（http://pythonxy.googlecode.com）：一个免费的科学导向的 Python 发行版，适用于 Windows。

我将使用 EPDFree 进行安装指南，但欢迎您根据自己的需求采取其他方法。在撰写本文时，EPD 包含 Python 2.7，尽管这在未来某个时候可能会改变。安装后，你将拥有以下可导入的软件包：

- 科学 Python 基础：NumPy、SciPy、matplotlib 和 IPython。这些都包含在 EPDFree 中。
- IPython Notebook 依赖项：tornado 和 pyzmq。这些包含在 EPDFree 中。
- pandas（版本 0.8.2 或更高）。

在阅读过程中，你可能希望安装以下一个或多个软件包：statsmodels、PyTables、PyQt（或等效的 PySide）、xlrd、lxml、basemap、pymongo 和 requests。这些在各种示例中使用。安装这些可选库不是必需的，我建议等到你需要它们时再安装。例如，在 OS X 或 Linux 上从源代码安装 PyQt 或 PyTables 可能相当费力。现在，最重要的是用最少的东西启动并运行：EPDFree 和 pandas。

### Windows

要在 Windows 上开始，请从 http://www.enthought.com 下载 EPDFree 安装程序，这应该是一个名为`epd_free-7.3-1-win-x86.msi`的 MSI 安装程序。运行安装程序并接受默认安装位置`C:\Python27\`。如果你之前在此位置安装过 Python，你可能需要先手动删除它（或使用“添加/删除程序”）。

接下来，你需要验证 Python 已成功添加到系统路径，并且与任何先前安装的 Python 版本没有冲突。首先，通过转到“开始”菜单并启动命令提示符应用程序（也称为`cmd.exe`）来打开命令提示符。尝试通过输入`python`来启动 Python 解释器。你应该看到一条与你安装的 EPDFree 版本匹配的消息：

```
C:\Users\Wes>python
Python 2.7.3 |EPD_free 7.3-1 (32-bit)| (default, Apr 12 2012, 14:30:37) on win32
Type "credits", "demo" or "enthought" for more information.
>>>
```

如果你看到一条关于不同版本 EPD 的消息，或者它根本不起作用，你需要清理你的 Windows 环境变量。在 Windows 7 上，你可以在程序搜索字段中开始输入“环境变量”，然后选择“编辑账户的环境变量”。在 Windows XP 上，你需要转到控制面板 > 系统 > 高级 > 环境变量。在弹出的窗口中，你要找的是`Path`变量。它需要包含以下两个目录路径，用分号分隔：

```
C:\Python27;C:\Python27\Scripts
```

如果你安装了其他版本的 Python，请确保从系统和用户`Path`变量中删除任何其他与 Python 相关的目录。进行路径更改后，你必须重新启动命令提示符才能使更改生效。

一旦你可以从命令提示符成功启动 Python，你需要安装 pandas。最简单的方法是从 http://pypi.python.org/pypi/pandas 下载相应的二进制安装程序。对于 EPDFree，这应该是`pandas-0.9.0.win32-py2.7.exe`。运行此程序后，让我们启动 IPython 并检查是否正确安装了所有内容，通过导入 pandas 并制作一个简单的 matplotlib 图表：

```
C:\Users\Wes>ipython --pylab
Python 2.7.3 |EPD_free 7.3-1 (32-bit)|
Type "copyright", "credits" or "license" for more information.

IPython 0.12.1 -- An enhanced Interactive Python.
?         -> Introduction and overview of IPython's features.
%quickref -> Quick reference.
Help       -> Python's own help system.
Object?    -> Details about 'object', use 'object??' for extra details.

Welcome to pylab, a matplotlib-based Python environment [backend: WXAgg].
For more information, type 'help(pylab)'.

In [1]: import pandas

In [2]: plot(arange(10))
```

如果成功，应该没有错误消息，并且会出现一个绘图窗口。你还可以通过输入以下命令检查 IPython HTML 笔记本是否可以成功运行：

```
$ ipython notebook --pylab=inline
```

Windows 上的 EPDFree 仅包含 32 位可执行文件。如果你想要或需要在 Windows 上使用 64 位设置，使用 EPD Full 是最简单的方法。如果你宁愿从头开始安装而不支付 EPD 订阅费，加州大学欧文分校的 Christoph Gohlke 发布了本书所有必要软件包的非官方二进制安装程序（http://www.lfd.uci.edu/~gohlke/pythonlibs/），适用于 32 位和 64 位 Windows。

### Apple OS X

要在 OS X 上开始，你必须首先安装 Xcode，它包含 Apple 的软件开发工具套件。我们目的所需的组件是`gcc` C 和 C++编译器套件。Xcode 安装程序可以在随计算机附带的 OS X 安装 DVD 上找到，或者直接从 Apple 下载。安装 Xcode 后，通过导航到应用程序 > 实用工具来启动终端（`Terminal.app`）。输入`gcc`并按回车键。你应该会看到类似这样的内容：

```
$ gcc
i686-apple-darwin10-gcc-4.2.1: no input files
```

现在你需要安装 EPDFree。下载安装程序，它应该是一个名为`epd_free-7.3-1-macosx-i386.dmg`的磁盘映像。双击`.dmg`文件以挂载它，然后双击内部的`.mpkg`文件以运行安装程序。

当安装程序运行时，它会自动将 EPDFree 可执行路径附加到你的`.bash_profile`文件中。该文件位于`/Users/your_uname/.bash_profile`：

```
### Setting PATH for EPD_free-7.3-1
PATH="/Library/Frameworks/Python.framework/Versions/Current/bin:${PATH}"
export PATH
```

如果在后续步骤中遇到任何问题，你需要检查你的`.bash_profile`并可能将上述目录添加到你的路径中。

现在，是时候安装 pandas 了。在终端中执行此命令：

```
$ sudo easy_install pandas
Searching for pandas
Reading http://pypi.python.org/simple/pandas/
Reading http://pandas.pydata.org
Reading http://pandas.sourceforge.net
Best match: pandas 0.9.0
Downloading http://pypi.python.org/packages/source/p/pandas/pandas-0.9.0.zip
Processing pandas-0.9.0.zip
Writing /tmp/easy_install-H5mIX6/pandas-0.9.0/setup.cfg
Running pandas-0.9.0/setup.py -q bdist_egg --dist-dir /tmp/easy_install-H5mIX6/pandas-0.9.0/egg-dist-tmp-RhLG0z
Adding pandas 0.9.0 to easy-install.pth file
Installed /Library/Frameworks/Python.framework/Versions/7.3/lib/python2.7/site-packages/pandas-0.9.0-py2.7-macosx-10.5-i386.egg
Processing dependencies for pandas
Finished processing dependencies for pandas
```

要验证一切正常，请在 Pylab 模式下启动 IPython，测试导入 pandas，然后交互式地制作图表：

```
$ ipython --pylab
22:29 ~/VirtualBox VMs/WindowsXP $ ipython
Python 2.7.3 |EPD_free 7.3-1 (32-bit)| (default, Apr 12 2012, 11:28:34)
Type "copyright", "credits" or "license" for more information.

IPython 0.12.1 -- An enhanced Interactive Python.
?         -> Introduction and overview of IPython's features.
%quickref -> Quick reference.
Help       -> Python's own help system.
Object?    -> Details about 'object', use 'object??' for extra details.

Welcome to pylab, a matplotlib-based Python environment [backend: WXAgg].
For more information, type 'help(pylab)'.

In [1]: import pandas

In [2]: plot(arange(10))
```

如果成功，应该会弹出一个带有直线的绘图窗口。

### GNU/Linux

一些（但不是全部）Linux 发行版包含所有必需 Python 软件包的足够新版本，可以使用内置的包管理工具（如`apt`）进行安装。我详细介绍了使用 EPDFree 的设置，因为它很容易在不同发行版之间复制。

Linux 的细节会因你的 Linux 版本而异，但这里我给出了基于 Debian 的 GNU/Linux 系统（如 Ubuntu 和 Mint）的详细信息。设置与 OS X 类似，只是 EPDFree 的安装方式不同。安装程序是一个必须在终端中执行的 shell 脚本。根据你拥有 32 位还是 64 位系统，你将需要安装 x86（32 位）或 x86_64（64 位）安装程序。然后你将拥有一个名为类似`epd_free-7.3-1-rh5-x86_64.sh`的文件。要安装它，请使用 bash 执行此脚本：

```
$ bash epd_free-7.3-1-rh5-x86_64.sh
```

接受许可后，你将看到一个选择，询问将 EPDFree 文件放在哪里。我建议将文件安装在你的主目录中，例如`/home/wesm/epd`（用你自己的用户名替换`wesm`）。

安装程序完成后，你需要将 EPDFree 的`bin`目录添加到你的`$PATH`变量中。如果你使用的是 bash shell（例如 Ubuntu 中的默认 shell），这意味着在你的`.bashrc`中添加以下路径：

```
export PATH=/home/wesm/epd/bin:$PATH
```

显然，用你使用的安装目录替换`/home/wesm/epd/`。完成此操作后，你可以启动一个新的终端进程，或者使用`source ~/.bashrc`再次执行你的`.bashrc`。

你需要一个 C 编译器，如`gcc`，才能继续；许多 Linux 发行版包含`gcc`，但其他发行版可能不包含。在 Debian 系统上，你可以通过执行以下命令安装`gcc`：

```
$ sudo apt-get install gcc
```

如果你在命令行输入`gcc`，它应该会显示类似这样的内容：

```
$ gcc
gcc: no input files
```

现在，是时候安装 pandas 了：

```
$ easy_install pandas
```

如果你以 root 身份安装了 EPDFree，你可能需要在命令中添加`sudo`并输入 sudo 或 root 密码。要验证一切正常，请执行与 OS X 部分相同的检查。

### Python 2 和 Python 3

Python 社区目前正经历从 Python 2 系列解释器到 Python 3 系列的漫长过渡。在 Python 3.0 出现之前，所有 Python 代码都是向后兼容的。社区决定，为了推动语言发展，某些向后不兼容的更改是必要的。

我写这本书是以 Python 2.7 为基础，因为大多数科学 Python 社区尚未过渡到 Python 3。好消息是，除了一些例外，如果你碰巧使用 Python 3.2，你应该可以毫无困难地跟随本书。

### 集成开发环境（IDE）

当被问及我的标准开发环境时，我几乎总是说“IPython 加上文本编辑器”。我通常编写一个程序，并在 IPython 中迭代测试和调试每个部分。能够交互式地处理数据并直观地验证特定数据操作是否正确也很有用。像 pandas 和 NumPy 这样的库被设计为在 shell 中易于使用。

然而，有些人仍然更喜欢在 IDE 中工作，而不是文本编辑器。它们确实提供了许多不错的“代码智能”功能，如自动完成或快速调出与函数和类相关的文档。以下是一些你可以探索的：

- Eclipse with PyDev Plugin
- Python Tools for Visual Studio（适用于 Windows 用户）
- PyCharm
- Spyder
- Komodo IDE

### 社区与会议

除了互联网搜索之外，科学 Python 邮件列表通常对问题有帮助且响应迅速。以下是一些值得关注的：

- Pydata：一个关于 Python 数据分析和 pandas 相关问题的 Google Group 列表
- Pystatsmodels：关于 statsmodels 或 pandas 相关问题
- Numpy-discussion：关于 NumPy 相关问题
- Scipy-user：关于一般 SciPy 或科学 Python 问题

我故意没有发布这些的 URL，以防它们发生变化。它们可以通过互联网搜索轻松找到。

每年世界各地都会举办许多面向 Python 程序员的会议。PyCon 和 EuroPython 分别是美国和欧洲的两个主要通用 Python 会议。SciPy 和 EuroSciPy 是面向科学的 Python 会议，如果你在阅读本书后更深入地参与使用 Python 进行数据分析，你可能会在那里找到许多“志同道合”的人。

## 导航本书

如果你以前从未用 Python 编程过，你可能实际上想从书的末尾开始，我在那里放置了一个关于 Python 语法、语言特性和内置数据结构（如元组、列表和字典）的简明教程。这些内容被认为是本书其余部分的先决知识。

本书首先向你介绍 IPython 环境。接下来，我简要介绍了 NumPy 的关键特性，将更高级的 NumPy 用法留到本书末尾的另一章。然后，我介绍了 pandas，并将本书的其余部分用于应用 pandas、NumPy 和 matplotlib（用于可视化）的数据分析主题。我以尽可能增量的方式组织材料，尽管章节之间偶尔会有一些轻微的交叉。

每章的数据文件和相关材料作为 git 仓库托管在 GitHub 上：

http://github.com/pydata/pydata-book

我鼓励你下载数据，并使用它来复制本书的代码示例，并尝试每章中介绍的工具。我将很乐意接受贡献、脚本、IPython 笔记本或任何其他你希望贡献给本书仓库以供所有人享用的材料。

### 代码示例

本书中的大多数代码示例都显示了输入和输出，就像在 IPython shell 中执行时一样。

```
In [5]: code
Out [5]: output
```

有时，为了清晰起见，会并排显示多个代码示例。这些应该从左到右阅读并分别执行。

```
In [5]: code    In [6]: code2
Out [5]: output Out [6]: output2
```

### 示例数据

每章示例的数据集托管在 GitHub 上的一个仓库中：http://github.com/pydata/pydata-book。你可以使用 git 版本控制命令行程序下载此数据，或者从网站下载仓库的 zip 文件。

我已尽一切努力确保它包含重现示例所需的一切，但我可能犯了一些错误或遗漏。如果是这样，请给我发电子邮件：wesmckinn@gmail.com。

### 导入约定

Python 社区为常用模块采用了一些命名约定：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

### 术语

我将使用一些在编程和数据科学中都很常见的术语，你可能不熟悉。因此，这里有一些简要的定义：

- **Munge/Munging/Wrangling**：描述将非结构化和/或混乱数据操作成结构化或干净形式的整体过程。这个词已经悄悄进入了许多现代数据黑客的行话中。Munge 与“lunge”押韵。
- **伪代码**：对算法或过程的描述，采用类似代码的形式，但可能不是实际有效的源代码。
- **语法糖**：不添加新功能，但使某些东西更方便或更容易输入的编程语法。

## 绘图与可视化

制作图表和静态或交互式可视化是数据分析中最重要的任务之一。它可能是探索过程的一部分；例如，帮助识别异常值、需要的数据转换或为模型提出想法。对于其他人来说，使用像 d3.js（http://d3js.org/）这样的工具包为 Web 构建交互式可视化可能是最终目标。Python 有许多可视化工具（见本章末尾），但我将主要关注 matplotlib（http://matplotlib.sourceforge.net）。

Matplotlib 是一个（主要是 2D）桌面绘图包，旨在创建出版物质量的图表。该项目由 John Hunter 于 2002 年启动，旨在 Python 中实现类似 MATLAB 的绘图接口。他、Fernando Pérez（IPython 的创建者）以及其他人自那时起合作多年，使 IPython 与 matplotlib 结合成为一个非常功能齐全且高效的科学计算环境。当与 GUI 工具包（例如，在 IPython 中）结合使用时，matplotlib 具有缩放和平移等交互功能。它在所有操作系统上支持许多不同的 GUI 后端，此外还可以将图形导出为所有常见的矢量和光栅图形格式：PDF、SVG、JPG、PNG、BMP、GIF 等。我用它制作了本书中除图表外的几乎所有图形。

Matplotlib 有许多附加工具包，例如用于 3D 绘图的`mpl_toolkits.mplot3d`和用于地图和投影的`basemap`。我将在本章末尾给出一个使用`basemap`在地图上绘制数据和读取 shapefile 的示例。

要跟随本章中的代码示例，请确保你已在 Pylab 模式下启动 IPython（`ipython --pylab`）或使用`%gui`魔术命令启用了 GUI 事件循环集成。

## matplotlib API 简明指南

有几种方法可以与 matplotlib 交互。最常见的是通过 IPython 中的 pylab 模式，运行`ipython --pylab`。这会启动配置为能够支持你选择的 matplotlib GUI 后端（Tk、wxPython、PyQt、Mac OS X 原生、GTK）的 IPython。对于大多数用户来说，默认后端就足够了。Pylab 模式还将大量模块和函数导入 IPython，以提供更类似 MATLAB 的接口。你可以通过制作一个简单的图表来测试一切是否正常：

```
plot(np.arange(10))
```

如果一切设置正确，应该会弹出一个带有折线图的新窗口。你可以使用鼠标或输入`close()`来关闭它。像`plot`和`close`这样的 matplotlib API 函数都在`matplotlib.pyplot`模块中，通常按惯例导入为：

```
import matplotlib.pyplot as plt
```

虽然稍后描述的 pandas 绘图函数处理了许多制作图表的繁琐细节，但如果你希望超越函数选项进行自定义，你需要了解一些 matplotlib API。

### 图表与子图

matplotlib 中的图表位于`Figure`对象中。你可以使用`plt.figure`创建一个新图表：

```
In [13]: fig = plt.figure()
```

如果你在 IPython 的 pylab 模式下，应该会弹出一个新的空窗口。`plt.figure`有许多选项，特别是`figsize`将保证图表具有特定的大小和宽高比（如果保存到磁盘）。matplotlib 中的图表还支持编号方案（例如`plt.figure(2)`），模仿 MATLAB。你可以使用`plt.gcf()`获取对活动图表的引用。

你不能用空白图表制作图表。你必须使用`add_subplot`创建一个或多个子图：

```
In [14]: ax1 = fig.add_subplot(2, 2, 1)
```

### 颜色、标记和线条样式

Matplotlib 的主要绘图函数接受 X 和 Y 坐标的数组，以及可选的表示颜色和线条样式的字符串缩写。例如，要绘制 x 对 y 的绿色虚线图，你可以执行：

```
ax.plot(x, y, 'g--')
```

这种在字符串中同时指定颜色和线条样式的方式是为了方便；实际上，如果你以编程方式创建图表，你可能更愿意不必将字符串拼接在一起以创建具有所需样式的图表。相同的图表也可以更明确地表示为：

```
ax.plot(x, y, linestyle='--', color='g')
```

有许多颜色缩写用于常用颜色，但光谱上的任何颜色都可以通过指定其 RGB 值（例如`'#CECECE'`）来使用。你可以通过查看`plot`的文档字符串来查看完整的线条样式集。

折线图还可以有标记来突出显示实际的数据点。由于 matplotlib 创建连续的折线图，在点之间进行插值，因此有时不清楚点的位置。标记可以是样式字符串的一部分，样式字符串必须包含颜色，后跟标记类型和线条样式：

```
In [28]: plt.plot(randn(30).cumsum(), 'ko--')
```

### 刻度、标签和图例

对于大多数类型的图表装饰，有两种主要方法：使用过程式`pyplot`接口（MATLAB 用户会非常熟悉）和更面向对象的原生 matplotlib API。

`pyplot`接口设计用于交互式使用，包含像`xlim`、`xticks`和`xticklabels`这样的方法。它们分别控制绘图范围、刻度位置和刻度标签。它们可以以两种方式使用：

- 不带参数调用返回当前参数值。例如`plt.xlim()`返回当前 X 轴绘图范围
- 带参数调用设置参数值。所以`plt.xlim([0, 10])`将 X 轴范围设置为 0 到 10

所有这些方法都作用于活动或最近创建的`AxesSubplot`。每个方法都对应于子图对象本身的两个方法；在`xlim`的情况下，它们是`ax.get_xlim`和`ax.set_xlim`。为了明确起见（特别是在处理多个子图时），我更喜欢使用子图实例方法，但你当然可以使用你认为更方便的任何一种。

### 在子图上添加注释和绘图

除了标准的图表类型外，你可能希望绘制自己的图表注释，这些注释可以由文本、箭头或其他形状组成。

可以使用`text`、`arrow`和`annotate`函数添加注释和文本。文本在给定坐标（x, y）处绘制文本，并带有可选的自定义样式：

```
ax.text(x, y, 'Hello world!',
        family='monospace', fontsize=10)
```

注释可以绘制文本和箭头，并适当排列。例如，让我们绘制自 2007 年以来的标准普尔 500 指数收盘价（从雅虎财经获取），并用 2008-2009 年金融危机中的一些重要日期进行注释。

### 将图表保存到文件

可以使用`plt.savefig`将活动图表保存到文件。此方法等同于图表对象的`savefig`实例方法。例如，要保存图表的 SVG 版本，你只需输入：

```
plt.savefig('figpath.svg')
```

文件类型从文件扩展名推断。所以如果你使用`.pdf`，你会得到一个 PDF。我经常使用几个重要的选项来发布图形：`dpi`，控制每英寸点数分辨率，和`bbox_inches`，可以修剪实际图表周围的空白。要获得与上面 PNG 相同的图表，且图表周围空白最小，分辨率为 400 DPI，你可以这样做：

```
plt.savefig('figpath.png', dpi=400, bbox_inches='tight')
```

### Matplotlib 配置

Matplotlib 配置了主要针对准备出版图表的颜色方案和默认值。幸运的是，几乎所有默认行为都可以通过一组广泛的全局参数进行自定义，这些参数控制图表大小、子图间距、颜色、字体大小、网格样式等。与 matplotlib 配置系统交互有两种主要方式。第一种是使用`rc`方法从 Python 编程方式。例如，要将全局默认图表大小设置为 10 x 10，你可以输入：

```
plt.rc('figure', figsize=(10, 10))
```

对于更广泛的自定义以及查看所有选项的列表，matplotlib 在`matplotlib/mpl-data`目录中附带了一个配置文件`matplotlibrc`。如果你自定义此文件并将其放在主目录中，命名为`.matplotlibrc`，它将在每次使用 matplotlib 时加载。

## pandas 中的绘图函数

正如你所看到的，matplotlib 实际上是一个相当低级的工具。你从其基本组件组装图表：数据显示（图表类型：折线图、条形图、箱线图、散点图、等高线图等）、图例、标题、刻度标签和其他注释。部分原因在于，在许多情况下，制作完整图表所需的数据分散在许多对象中。在 pandas 中，我们有行标签、列标签，可能还有分组信息。这意味着许多通常需要大量 matplotlib 代码才能完成的完整图表可以用一两句简洁的语句来表达。因此，pandas 拥有越来越多的高级绘图方法，用于创建利用`DataFrame`对象中数据组织方式的标准可视化。

在撰写本文时，pandas 中的绘图功能正在经历相当多的工作。作为 2012 年 Google Summer of Code 计划的一部分，一名学生正在全职工作以添加功能并使接口更一致、更可用。因此，这段代码可能比本书中的其他内容更快过时。在线的 pandas 文档将是这种情况下的最佳资源。

### 折线图

`Series`和`DataFrame`都有一个`plot`方法，用于制作许多不同类型的图表。默认情况下，它们制作折线图。

```
In [55]: s = Series(np.random.randn(10).cumsum(), index=np.arange(0, 100, 10))

In [56]: s.plot()
```

`Series`对象的索引被传递给 matplotlib 以在 X 轴上绘制，尽管可以通过传递`use_index=False`来禁用此功能。X 轴刻度和限制可以使用`xticks`和`xlim`选项进行调整，Y 轴分别使用`yticks`和`ylim`进行调整。

大多数 pandas 绘图方法接受一个可选的`ax`参数，该参数可以是一个 matplotlib 子图对象。这为你在网格布局中更灵活地放置子图提供了更多灵活性。在后面关于 matplotlib API 的部分将对此进行更多介绍。

### 直方图与密度图

直方图，你可能很熟悉，是一种条形图，提供值频率的离散化显示。数据点被分成离散的、均匀间隔的箱，并绘制每个箱中的数据点数量。使用之前的小费数据，我们可以使用`Series`上的`hist`方法制作小费占总账单百分比的直方图。

```
In [76]: tips['tip_pct'] = tips['tip'] / tips['total_bill']

In [77]: tips['tip_pct'].hist(bins=50)
```

一个相关的图表类型是密度图，它通过计算可能生成观测数据的连续概率分布的估计值来形成。通常的过程是将此分布近似为核的混合，即更简单的分布，如正态（高斯）分布。因此，密度图也称为 KDE（核密度估计）图。使用`plot`并设置`kind='kde'`可以使用标准混合正态 KDE 制作密度图：

```
In [79]: tips['tip_pct'].plot(kind='kde')
```

这两种图表类型通常一起绘制；直方图以标准化形式（给出分箱密度）绘制，顶部绘制核密度估计。例如，考虑一个由两个不同标准正态分布的抽样组成的双峰分布：

```
In [81]: comp1 = np.random.normal(0, 1, size=200) # N(0, 1)

In [82]: comp2 = np.random.normal(10, 2, size=200) # N(10, 4)

In [83]: values = Series(np.concatenate([comp1, comp2]))

In [84]: values.hist(bins=100, alpha=0.3, color='k', normed=True)
Out[84]: <matplotlib.axes.AxesSubplot at 0x5cd2350>

In [85]: values.plot(kind='kde', style='k--')
```

### 散点图

散点图是检查两个一维数据系列之间关系的有用方法。Matplotlib 有一个散点图绘制方法，是制作这类图表的主力。举个例子，我从 statsmodels 项目加载`macrodata`数据集，选择几个变量，然后计算对数差分：

```
In [86]: macro = pd.read_csv('ch08/macrodata.csv')

In [87]: data = macro[['cpi', 'm1', 'tbilrate', 'unemp']]

In [88]: trans_data = np.log(data).diff().dropna()

In [89]: trans_data[-5:]
Out[89]:
          cpi        m1  tbilrate     unemp
198 -0.007904  0.045361 -0.396881  0.105361
199 -0.021979  0.066753 -2.277267  0.139762
200  0.002340  0.010286  0.606136  0.160343
201  0.008419  0.037461 -0.200671  0.127339
202  0.008894  0.012202 -0.405465  0.042560
```

在探索性数据分析中，能够查看一组变量之间的所有散点图很有帮助；这被称为配对图或散点图矩阵。从头开始制作这样的图表有点工作量，因此 pandas 有一个`scatter_matrix`函数，可以从`DataFrame`创建一个。它还支持在每个变量的对角线上放置直方图或密度图。

### 绘制地图：可视化海地地震危机数据

Ushahidi 是一家非营利软件公司，它通过短信实现与自然灾害和地缘政治事件相关的信息众包。然后，这些数据集中的许多被发布在其网站上进行分析和可视化。

## Python 可视化工具生态系统

与开源一样，Python 中有大量的图形创建选项（太多无法列出）。除了开源之外，还有许多带有 Python 绑定的商业库。

在本章和整本书中，我主要关注 matplotlib，因为它是 Python 中使用最广泛的绘图工具。虽然它是科学 Python 生态系统的重要组成部分，但在创建和显示统计图形方面，matplotlib 有很多缺点。MATLAB 用户可能会觉得 matplotlib 很熟悉，而 R 用户（特别是优秀的 ggplot2 和 trellis 包的用户）可能会有些失望（至少在撰写本文时）。可以在 matplotlib 中制作漂亮的图表用于在 Web 上显示，但这通常需要大量努力，因为该库是为印刷页面设计的。抛开美学不谈，它足以满足大多数需求。在 pandas 中，我与其他开发者一起，寻求构建一个方便的用户界面，使制作数据分析中常见的大多数类型的图表变得更加容易。

还有许多其他广泛使用的可视化工具。我在这里列出其中一些，并鼓励你探索这个生态系统。

## 结论

这带我们来到了充满乐趣的 Python 项目创意。我希望你读起来和我写起来一样感到兴奋。所以把你所有的理论知识结合起来，并实际实施它，以提高你的 Python 编码技能。在找工作时，创建项目可能是一个加分项，你也可以考虑阅读 Python 面试问题来为你的竞争性准备做准备。

想精通 Python 编程吗？Python Mega Course: Build 10 Real World Applications 是一个高度评价和推荐的 Python 学习课程。

你更喜欢构建哪个项目？或者你已经构建了其中一些？你对这些项目的反馈是什么？与我们分享，我们很想听到你的声音，也希望能激励其他 Python 开发者。
