

# Python 科学家工具：Anaconda、JupyterLab 与 Python 科学库使用指南


## 关于作者

李·沃恩是一位程序员、教育家，著有《*不切实际的Python项目*》（No Starch Press, 2019）和《*真实世界的Python*》（No Starch Press, 2021）。作为埃克森美孚的高管级科学家，他曾构建和审查计算机模型，开发和测试软件，并培训地球科学家和工程师。他的书籍致力于帮助自学者发展和磨练他们的Python技能，并从中获得乐趣！

## 关于技术审校

约翰·梅休是一位地球科学家，在数学、数据分析和科学计算方面拥有广泛的背景。他是非营利组织 Land of Jershon 的联合创始人，目前担任其董事会成员兼首席执行官。他还创立了慈善捐赠咨询机构 East Gate Advocates，旨在将捐赠者与非营利项目联系起来。


## 致谢

感谢 No Starch Press 的创始人兼总裁 Bill Pollock 允许我再写一本书。同时感谢 Frances Saux 在两本书的整个过程中一直陪伴着我，并提供了金钱能买到的最好的编辑工作。感谢 Gina Redman、Jill Franklin 和 Octopod Studios 创作了另一幅精彩的封面插图。感谢 Sarah De Vos 的营销协助，Katrina Horlbeck Olsen 的生产编辑，以及 No Starch Press 其他不知疲倦地制作“极客娱乐精品”的员工。

特别感谢 Anaconda Inc. 联合创始人兼首席执行官 Peter Wang，他怀揣着“用数据素养赋能全世界”的远见。感谢 Anaconda 定制服务总监 James Bednar，他在数据可视化章节方面提供了宝贵的时间、指导和建议。同时感谢 Anaconda 数据科学家 Albert DeFusco 在设置 Anaconda 发行版方面的技术协助，以及围绕项目管理最佳实践和理解 Anaconda Cloud 与 Nucleus 等产品之间关系的有益讨论。

感谢 John Mayhew 彻底的技术审查和有益的建议。两个脑袋确实比一个好！同时感谢 Real Python 的内容撰稿人 Mike Driscoll 关于 Jupyter Notebook 和 JupyterLab 章节的建议。

最后，特别感谢埃克森美孚地质建模师 Andy Maas，他就 Python 丰富的绘图和编码工具选择进行了坦率而令人沮丧的讨论。尽管其他人也表达了同样的担忧，但他直接启发了这本书的创作。希望我为这些问题增添了一些清晰度。

## 引言

本书面向希望在工作中使用 Python 编程语言的科学家和新兴科学家。它教授 Python 的基础知识，并展示获取 Python 科学库宇宙最简单、最流行的方式，记录工作的首选方法，以及如何将不同项目分隔开并确保其安全。

作为一种成熟、开源且易于学习的语言，Python 拥有庞大的用户群和一个乐于助你提升技能的友好社区。这个用户群为科学探索贡献了丰富的工具和支持库（预编译例程的集合），涵盖数据科学、机器学习、语言处理、机器人技术、计算机视觉等多个领域。因此，Python 已成为学术界和工业界最重要的科学计算语言之一。

然而，流行是有代价的。Python 生态系统正逐渐演变成一片难以穿越的丛林。事实上，本书源于与企业界科学界同事的对话。他们作为 Python 新手，感到沮丧、压力重重，并饱受*分析瘫痪*之苦。在每一步，他们都觉得必须做出关键而艰难的决定，比如使用哪个库来绘制图表，使用哪个文本编辑器来编写程序。他们没有时间或意愿去学习多种工具，因此希望选择那些长远来看影响最小的选项。

本书旨在解决这些顾虑。其目标是帮助你尽可能快速、无痛地开始科学计算。可以把它想象成一把砍刀，助你劈开 Python 发行版、工具和库组成的茂密丛林（图 1）。

为实现此目标，我将帮助你做出一些决定。由于每个人的需求都是独特的，这些决定可能并不总是完美的，但它们应该代表明智的、“无悔”的选择，让你在积累更多经验后能够自定义你的设置。

首先，你将使用免费的 *Anaconda 发行版* Python。作为最受欢迎的 Python 发行平台，它在全球拥有超过 3000 万用户。由 Anaconda 公司（*https://www.anaconda.com/*）提供，它是 Python 数据科学的首选平台。Anaconda 将使安装 Python、设置计算环境以及随着时间的推移保持其有序和更新变得轻而易举。

请注意，本书面向为自己或团队编写脚本的科学家。它并非针对专业软件开发者或从事*企业*软件的工程师。它也仅涉及免费、开源软件。你的工作场所可能使用专有或商业库，这些库可能取代此处列出的库。

最后，本书不会教你如何*进行*科学、数据分析或你工作所需的任何内容。它不会教你如何使用操作系统，也不会提供如何使用每个重要科学库的详细说明。这些都需要大量专门的书籍，你可以在书店或网上轻松找到。相反，本书将向你介绍对广泛科学学科有用的基础工具和库，帮助你安装它们，并帮助你开始使用它们。并且，希望它能大大减轻设置和使用 Python 进行科学研究的压力。

### 为什么选择 Python？

因为你正在阅读本书，你可能已经决定使用 Python。然而，如果你仍在考虑，让我们看看你可能选择 Python 进行科学编程的一些原因。否则，请随意跳转到下一节“本书导航”（第 xxvii 页）。

Python 的设计哲学强调简洁性、可读性和灵活性。这些优先级使其成为研究和科学探索所有阶段的有用语言，包括通用计算、实验设计、构建设备接口、连接和控制多个硬件/软件工具、繁重的数值计算以及数据分析和可视化。让我们看看 Python 的一些关键特性，以及它们为何是科学领域的绝佳卖点：

- **免费且开源：** Python 是*开源*的，这意味着其原始源代码可自由获取，并可由任何人重新分发和修改。它由志愿者团队持续开发，并由非营利的 Python 软件基金会（*www.python.org/*）管理。开源软件的一个优势是它经过了*强化*；也就是说，通过庞大而活跃的用户群，它被清除了错误和其他问题。此外，这些用户经常发布和分享他们的代码，使整个社区都能获得最新的技术。另一方面，开源软件可能比商业替代品更容易受到恶意用户的攻击，用户友好性较差，文档和支持也更差。

- **高级语言：** Python 是一种*高级*编程语言。这意味着计算系统的大部分区域，如内存管理，都是自动化的并隐藏在幕后。因此，Python 的语法对人类非常可读，使其易于学习和使用。

- **解释型：** Python 是一种*解释型*语言，这意味着它立即执行指令——类似于在电子表格中应用计算——而无需编译代码。这为你提供了即时反馈，使 Python 具有高度交互性，并帮助你在错误发生时立即捕获它们。然而，与 Java 和 C++ 等编译语言相比，这确实会减慢语言的执行速度。

- **平台中立：** Python 可在 Windows、macOS 和 Linux/Unix 上运行，并且有适用于 Android 和 iOS 的应用程序。

- **广泛的支持和共享学习：** 数百万开发者为 Python 提供了强大的支持系统。得益于这个庞大的社区，所有主要的 Python 产品都包含在线文档，并且你可以通过免费和付费的在线支持网站和教程轻松找到帮助和指导。同样，近年来与 Python 相关的印刷和电子书数量激增，涵盖了从初学者到高级用户的广泛主题。

Python 有益的用户群很重要，因为编程的关键不在于记住所有命令，而在于*理解你想做什么*。你花在在线搜索引擎上的时间将和花在 Python 上的时间一样多，知道如何构建一个*特定任务*的问题（例如“如何在 OpenCV 中在图像上发布文本？”）将成为一项基本技能（图 2）。

更受欢迎的支持网站之一是 Stack Overflow (https://stackoverflow.com/)。在许多情况下，你会发现你的问题已经得到了回答。如果没有，请务必查看导览 (https://stackoverflow.com/tour/) 并访问*提问*部分 (https://stackoverflow.com/help/asking/)，以了解正确提问的方式。

你还可以找到专门针对 Python 在特定科学中使用的网站。例如，*天文学家实用 Python* (https://python4astronomers.github.io/) 是天文学家的有用网站，而 *Analytics Vidhya* (https://www.analyticsvidhya.com/) 则是为数据科学家设计的。

- **自带电池：** Python 的一个口号是“自带电池”，这意味着它包含了实现完整可用性所需的所有可能部分。除了包含大量有用工具的*标准库*外，Python 还可以从众多第三方库中轻松升级。这些是由领域专家编写和测试的 Python 程序，你可以将其应用于自己的工作。一些例子包括用于处理图像和视频数据的 OpenCV；用于机器学习项目的 TensorFlow；以及用于生成图表和图表的 Matplotlib。这些库将大大减少你进行实验、分析和可视化数据、设计模拟以及完成项目所需的代码量。

- **可扩展：** Python 可以轻松处理科学和工程中常用的大数据集。你的主要限制将是计算机的处理速度和内存。相比之下，Microsoft Excel 电子表格在数据点少至数万时就会出现速度和稳定性问题。随着电子表格数量的增长，复杂的 Excel 项目会变得脆弱，导致难以识别、查找和修复的错误。

Python 支持过程式和面向对象编程，这将帮助你为小型和大型项目编写清晰、逻辑严密的代码。Python 还会在错误发生时立即为你捕获它们。

- **灵活：** Python 可以处理多种数据格式，并可以运行用于科学实验和数据收集的仪器和传感器。作为一种“胶水”语言，它易于与 C、C++ 和 FORTRAN 等低级语言集成，并且对于连接多个脚本或系统（包括数据库和 Web 服务）非常有用。大量可用的第三方库使 Python 可扩展到许多任务。

### 导读本书

本书既适合真正的初学者，也适合那些熟悉Python但不熟悉Anaconda或某些科学库的用户。它旨在成为“一站式”指南，让你快速上手，掌握足够的知识，开始处理数据并编写自己的程序。

希望快速入门Python的真正初学者应首先阅读图3中框出的章节，然后返回第一部分完成第5章和第6章。

### 第一部分：设置你的科学编程环境

- 1 安装与启动Anaconda
- 2 使用Conda环境保持条理
- 3 在Jupyter Qt控制台中进行简单脚本编写
- 4 使用Spyder进行严肃的脚本编写
- 5 Jupyter Notebook：用于计算研究的交互式日志
- 6 JupyterLab：你的科学中心

### 第二部分：Python入门

- 7 整数、浮点数和字符串
- 8 变量
- 9 容器数据类型
- 10 流程控制
- 11 函数与模块
- 12 文件与文件夹
- 13 面向对象编程
- 14 记录你的工作

### 第三部分：Anaconda生态系统

- 15 科学库
- 16 信息可视化、科学可视化和仪表板库
- 17 地理可视化库

### 第四部分：核心库

- 18 NumPy：Python的数值计算
- 19 揭秘Matplotlib
- 20 pandas、seaborn和scikit-learn
- 21 使用Python和Pandas管理日期与时间
- 附录：“测试你的知识”挑战题答案

图3：学习Python的快速通道

经验更丰富的用户可能希望跳着阅读（例如，跳过Python入门部分）。考虑到这一点，以下是本书内容的简要概述。

### 第一部分：设置你的科学编程环境

第一部分提供了关于如何安装、启动和导航Anaconda的说明，以及如何使用conda包管理器——一个可在Windows、macOS和Linux上运行的开源包和环境管理系统。此外，你将接触到shell、解释器、文本编辑器、笔记本和集成开发环境（IDE）的世界，包括何时以及为何需要它们。第一部分包含以下章节：

**第1章，安装与启动Anaconda：** 如何在Windows、macOS和Linux上安装Anaconda，随后介绍Anaconda Navigator图形用户界面（GUI）和基于终端的命令提示符替代方案。

**第2章，使用Conda环境保持条理：** 介绍虚拟环境的概念，它允许你隔离项目并使用不同版本的Python及其科学库。你将设置你的第一个*conda环境*，这是一个包含特定版本Python的目录，你将在其中安装特定的conda包集合。这将使你能够保持项目条理清晰，并防止不同版本的Python和/或各种库之间发生任何冲突。

**第3章，Jupyter Qt控制台中的简单脚本编写：** 介绍*Jupyter (IPython) Qt控制台*，一个轻量级的界面，适用于交互式编码、快速概念测试和数据探索。

**第4章，使用Spyder进行严肃的脚本编写：** 介绍*Spyder*，即随Anaconda附带的*科学Python开发环境*。Spyder由科学家、工程师和数据分析师设计，提供了全面开发工具的高级编辑、分析、调试和性能分析功能，以及科学应用的数据探索、交互式执行、深度检查和可视化能力。如果你是Python完全新手，请跳到第二部分，在那里你将使用此工具和Qt控制台来学习Python基础。

**第5章，Jupyter Notebook：用于计算研究的交互式日志：** 介绍*Jupyter (IPython) Notebook*，一个基于Web的交互式计算平台，结合了实时代码、方程式、描述性文本、交互式可视化和其他类型的媒体。在Jupyter中编写的程序可以就地进行广泛记录，并转化为可发布的文章、交互式仪表板和演示级幻灯片。

**第6章，JupyterLab：你的科学中心：** 介绍*JupyterLab*，一个基于Web的交互式开发环境，用于Jupyter笔记本、代码和数据。JupyterLab的灵活界面可以配置为支持数据科学、科学计算和机器学习中的广泛工作流程。事实上，你可能会在这里度过大部分科学计算“生涯”，特别是如果你是一名数据科学家。

### 第二部分：Python入门

第二部分是对Python编程语言的快速介绍。如果你已经熟悉基础知识，可以跳过这部分，仅在需要时将其作为参考。第二部分包含以下章节：

- **第7章，整数、浮点数和字符串：** 介绍Python的一些基本数据类型、运算符和错误消息。
- **第8章，变量：** 介绍变量和变量命名约定。
- **第9章，容器数据类型：** 介绍Python的元组、列表、集合和字典数据类型。
- **第10章，流程控制：** 介绍流程控制语句、行结构以及处理异常（错误）的方法。
- **第11章，函数与模块：** 介绍抽象和封装等重要概念，用于使程序更易于阅读和维护。
- **第12章，文件与文件夹：** 介绍用于处理文件、文件夹和目录路径的模块和函数。
- **第13章，面向对象编程：** 介绍面向对象编程（OOP）的基础知识，用于使程序更易于维护和更新。
- **第14章，记录你的工作：** 介绍代码内文档的最佳实践。

### 第三部分：Anaconda生态系统

第三部分介绍了Anaconda Python生态系统，并包含对许多重要科学和可视化库的高级概述，例如NumPy、pandas和Matplotlib，以及如何在众多可用选项中进行选择。第三部分包含以下章节：

**第15章，科学库：** 按功能分组概述核心科学库，例如数据分析、机器学习、语言处理、计算机视觉、深度学习等。提供了在竞争库之间进行选择的指南，并讨论了处理超大数据集的方法和库。

**第16章，信息可视化、科学可视化和仪表板库：** 概述用于绘制统计和3D数据以及生成仪表板的最重要库。提供了在竞争库之间进行选择的指南。

**第17章，地理可视化库：** 概述用于绘制地理空间数据的最重要库。提供了在竞争库之间进行选择的指南。

### 第四部分：核心库

第四部分向你介绍使用NumPy、Matplotlib和pandas——Python科学库的“三巨头”——的基础知识。这些库非常重要且广受欢迎，许多其他库都基于它们构建。第四部分包含以下章节：

**第18章，NumPy：Python的数值计算：** 介绍*NumPy*，用于Python中数学计算的模块。许多有用的科学库，如pandas和Matplotlib，都建立在NumPy之上。本节涵盖其一些关键概念和基本功能。

**第19章，揭秘Matplotlib：** 涵盖Matplotlib的基础知识，它是Python绘图领域的鼻祖，包括其一些更令人困惑的方面。

**第20章，pandas、seaborn和scikit-learn：** 介绍*pandas*，一个专为数据加载、操作和分析设计的Python库。它提供了用于操作数值表格和时间序列的数据结构和操作，并包含数据可视化功能。本章围绕一个机器学习分类问题构建，该问题还涉及seaborn（用于更轻松的Matplotlib绘图）和scikit-learn（用于构建预测模型）。

**第21章，使用Python和Pandas管理日期与时间：** 讨论在原生Python和pandas中处理日期和时间的方法。

# 附录

附录提供了贯穿全书的“测试你的知识”挑战题的答案。

### 更新与勘误

本书可能会有多次印刷，你可以在 https://www.nostarch.com/python-tools-scientists 查看任何更新或更正。如果你发现任何拼写错误或错误，请报告至 errata@nostarch.com。请务必包含书名和受影响的页码（电子书读者应提及章节和小节）。

由于Python、Anaconda和科学库在不断发展，我在适当的地方提供了指向其官方网站的链接，以便你始终能找到关于这些产品的最新信息。

## 留下评论

如果您觉得本书有帮助，请花时间留下在线评论，即使是简单的星级评分也好。您客观的意见将帮助其他用户在日益拥挤的Python编程书籍市场中做出选择。

# 第一部分
## 搭建您的科学编码环境

在第一部分中，您将创建一个科学编码环境，为未来数年的使用打下基础。您将首先安装*Anaconda*，这是一个适用于Windows、macOS和Linux的Python发行版，提供了本书中将使用的科学库。然后，您将学习使用conda包和环境管理器来保持项目的有序和更新。之后，您将熟悉流行的编码工具：Jupyter Qt控制台、Spyder、Jupyter Notebook和JupyterLab。

这些编码工具帮助您编写代码、运行代码和查看输出，其概要总结在表I-1中。如果您不确定表中任何术语的含义，请参阅“术语”侧边栏。

**表I-1：** 编码工具概要

| 工具 | 网站 | 描述 |
|---|---|---|
| Qt Console | https://qtconsole.readthedocs.io/ | 一个类似终端的GUI应用程序，具有内联图形、语法高亮、媒体输出、会话导出等增强功能。适合学习和测试。 |
| Notebook | https://jupyter-notebook.readthedocs.io/ | 一个基于Web的计算平台，允许您在单个文档中与代码、小部件、方程式、叙述文本、绘图、图像和视频进行交互。 |
| Spyder | https://docs.spyder-ide.org/current/index.html | 一个科学IDE，具有编辑、分析、调试和性能分析功能，以及数据探索、交互式执行、自省和可视化功能。 |
| JupyterLab | https://jupyterlab.readthedocs.io/en/stable/ | 一个类似IDE的Jupyter界面，允许用户以灵活、集成和可扩展的方式使用Jupyter笔记本、文本编辑器和自定义组件。 |

Jupyter Qt控制台允许您在称为IPython解释器的窗口中执行命令，并立即显示结果。您可以使用此控制台与数据交互和可视化数据。它也非常适合学习Python。

著名的Jupyter Notebook是一个Web应用程序，允许您创建和共享包含实时代码、方程式、可视化和叙述文本的文档。它是一个非常流行的数据科学工具，让您可以完成从探索和清理数据到制作精美且交互式的报告、演示文稿和仪表板的所有工作。使用基于云的*JupyterHub*，您可以将Jupyter笔记本提供给多个用户，例如一个班级的学生或一个科学研究小组。

Spyder和JupyterLab是*集成开发环境（IDE）*。IDE是一种为程序员提供一套软件开发工具的应用程序。例如，IDE可能包括用于调试软件和计时代码或部分代码运行时间的工具。IDE旨在与特定的应用平台协同工作，并消除开发生命周期中的障碍。它们通常用于比控制台或笔记本中通常进行的更繁重的编程任务。*JupyterLab*是Anaconda的Project Jupyter的下一代用户界面，它将经典的Jupyter Notebook与提供类似IDE体验的用户界面相结合。它终有一天会取代Jupyter Notebook。

这些编码工具是*交互式Python（IPython）*的产物，IPython是一个用于交互式计算的命令shell。（*命令shell*将操作系统的服务暴露给程序或人类用户。）IPython仍在发展中，2015年该项目进行了拆分，将与语言无关的部分（如笔记本格式、Qt控制台、Web应用程序、消息协议等）放入了Jupyter项目。

*Jupyter*的名称参考了Julia、Python和R语言，尽管该项目支持超过40种语言。拆分后，一些术语发生了变化。最值得注意的是，IPython Notebook变成了Jupyter Notebook。IPython产品的功能也存在一些重叠。这可能会引起混淆，特别是考虑到有大量引用旧术语的在线文章和教程。如果您对IPython和Jupyter Notebook的历史感兴趣，请查看datacamp博客文章“IPython or Jupyter?”，网址为https://www.datacamp.com/community/blog/ipython-jupyter/。

> ## 术语

以下是我们将在第一部分中使用的一些重要术语。

**调试**
一个用于查找、隔离和解决阻碍程序正常运行的问题（称为*bug*）的多步骤过程。调试通常使用一个恰当地称为*调试器*的程序来执行。调试器在受控条件下以逐步模式运行有问题的程序，以跟踪其操作。这通常涉及在特定点运行或暂停程序、跳过某些部分、显示内存内容、显示导致程序崩溃的错误位置等。

**可扩展**
*可扩展性*是软件工程和系统设计中使用的一个原则，它指示一个工具是否为未来的增长提供了支持。例如，JupyterLab被设计为一个可扩展的环境。JupyterLab *扩展*是为JupyterLab界面提供新交互功能的附加组件。例如，*JupyterLab LaTeX*是一个允许您实时编辑LaTeX文档的扩展，*JupyterLab Plotly*是一个用于渲染Plotly图表的扩展，*JupyterLab System Monitor*允许您监控自己的资源使用情况，例如内存和CPU时间。您甚至可以为自己的项目编写自定义插件。

**IDE**
IDE是一种将其他专用工具集成到单一编程环境中的编码工具。这些专用工具包括文本编辑器、调试器、代码自动完成功能、错误高亮功能、文件管理器、项目管理器、性能分析器、部署工具、编译器等。通过将常见的软件编写工具组合到一个应用程序中，IDE提高了程序员的生产力，并使管理具有大量相互关联脚本的大型项目变得更容易。缺点是IDE可能很*重*，这意味着它们可能占用大量系统资源。对于初学者和只需要编写相对简单脚本的人来说，它们也可能有点过于复杂。

**自省**
在运行时确定对象类型并检查其属性的能力。在Python中，*对象*是一个具有属性和方法的代码特性；您将在第13章中了解更多关于这些的内容。代码自省动态地检查这些对象并提供有关它们的信息。当自省可用时，将光标悬停在代码中的对象上将启动一个弹出窗口，列出对象的类型以及有关使用它的有用提示。

**内核**
操作系统核心的计算引擎。它始终驻留在内存中，这意味着操作系统不允许将其交换到存储设备。内核管理磁盘、任务和内存，并充当应用程序与硬件级别执行的数据处理之间的桥梁。

**性能分析**
一种分析，用于测量程序或程序组件运行所需的时间或内存。性能分析信息可以优化代码并提高其性能。像Spyder这样的IDE内置了性能分析工具。

**Qt**
发音为*cute*，这是一个用于创建图形用户界面和跨平台应用程序的部件（“Windows小工具”）工具包，可在Windows、macOS、Linux和Android上运行。

**终端**
在现代用法中，*终端*指的是*终端模拟器*，而不是实际的硬件，如显示器和键盘。模拟器提供了一个基于文本的界面，用于输入命令，也可以称为*命令行界面（CLI）*、*命令提示符*、*控制台*或*shell*。所有主要操作系统都附带某种类型的终端。Windows包括命令提示符可执行文件*cmd.exe*，用于运行磁盘操作系统（DOS）命令并连接到其他服务器。macOS自带了名为*Terminal*（终端）的程序，你可以用它在操作系统中运行Unix命令，或使用Zsh（Z shell）访问其他机器。Unix通常包含一个名为*xterm*的程序，它可以运行*Bash*或其他Unix shell。

终端并非非常用户友好，但它们允许访问有时仅在中央计算机（如文件传输协议（FTP）服务器）上可用的信息和软件。在操作系统中处理成千上万的文件和文件夹，在终端中也比在图形窗口中更容易。你可以自动化并加速计算机上的工作流程，节省你的时间和精力。此外，你可以从终端运行Python程序以及许多Anaconda操作（作为使用Anaconda Navigator图形界面的替代方案）。最重要的是，知道如何使用终端会让你的同事印象深刻。

完成第一部分的第4章后，你可以继续第二部分“Python入门”，了解Python编程。如果你熟悉Python，可以完成第一部分后直接进入第三部分“Anaconda生态系统”，了解更多关于科学计算必备包的知识。

### 1 安装和启动Anaconda

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_44_0.png)

Anaconda是全球最受欢迎的数据科学平台，提供了对大量常用科学库的访问。本章将引导你完成Windows、macOS和Linux上的Anaconda安装过程。为了验证安装，你将启动Navigator（Anaconda的图形用户界面），并快速浏览其功能。

#### 关于Anaconda

除了其他功能外，Anaconda包含帮助你编写代码和处理数据集的工具；Python语言本身；称为*包*的预写程序集合；Navigator图形界面；以及*Nucleus*，一个社区学习和共享资源。这些内容中的大部分（如图1-1所示）由其他组织创建和维护，并通过Anaconda分发。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_45_0.png)

图1-1：Anaconda的关键组件

如果你是编程新手，可能不熟悉包的概念。包是*模块*的集合，模块是执行其他程序可以使用的任务的单个程序。例如，一个模块可能加载图像并将其从彩色转换为灰度。另一个模块可能调整图像大小或裁剪图像。几个这样的图像处理模块可以组合成一个包，而包的组形成一个*库*（图1-2）。例如，OpenCV计算机视觉库包括执行简单图像处理的包、处理流视频的包，以及执行机器学习任务（如人脸检测）的包。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_45_1.png)

图1-2：模块、包和库的定义

不幸的是，*模块*、*包*和*库*这些术语经常互换使用，以至于它们可能指的是同一件事。

更糟糕的是，*包*也可能指一个分发单元，可以与社区共享，其中可能包含一个库、一个可执行文件或两者兼有。所以，你不应该过于纠结于定义。

许多随Anaconda附带的科学包需要许多*依赖项*（其他支持包的特定版本）才能运行。它们可能还需要特定版本的Python。为了防止各种Python安装和其他包相互干扰和破坏，并保持它们更新，Anaconda使用了一个名为*conda*的二进制包和环境管理器。你可以使用conda从Anaconda公共仓库安装数千个包。还有来自conda-forge等社区渠道的数万个包。这些是除了随Anaconda自动安装的数百个包之外的。

Conda将确保每个库都安装所有必要的依赖项，为你省去不少麻烦。如果你缺少依赖项，它也会提醒你。最后，为了防止各种包冲突，conda允许你创建*conda环境*，这是为你的科学项目提供的安全、隔离的实验室。conda环境中的包不会干扰其他位置的包，当你共享环境时，你可以确保包含所有必要的包。你将在第2章学习如何创建conda环境。

当你下载Anaconda时，你可以访问*Anaconda.org*，这是一个包管理系统，可以轻松查找、访问、存储和共享公共笔记本、环境、数据库以及conda和Python包索引（PyPI）中的包。你可以使用它在云端协作共享你的工作，或搜索和下载流行的Python包和笔记本。你还可以使用conda-build构建新的conda包，然后将它们上传到云端与他人共享（或从任何地方访问它们）。

Anaconda由Anaconda, Inc.开发和维护。除了我们将使用的免费Anaconda发行版（以前称为*Anaconda个人版*）外，该公司还提供商业版本。你可以在*https://docs.anaconda.com/anacondaorg/*找到所有版本的官方文档。Anaconda也是R编程语言的一个发行版，conda为Ruby、Lua、Scala、Java、JavaScript、C/C++、FORTRAN等多种语言提供包、依赖项和环境管理。然而，在本书中，我们将只关注其与Python的使用。

你需要大约5GB的可用硬盘空间来安装Anaconda。否则，你需要安装Miniconda，这是一个最小安装，需要大约400MB，附带Python但不包含其他预装库。在安装Anaconda之前，也不需要卸载任何现有的Python安装或包。

如果你遇到问题，请参阅故障排除指南*https://docs.anaconda.com/anaconda/user-guide/troubleshooting/*和常见问题解答*https://docs.anaconda.com/anaconda/user-guide/faq/*。如果你在说明中遇到任何分歧，请以安装向导中的说明为准。

#### 在Windows上安装Anaconda

你可以在*https://docs.anaconda.com/anaconda/install/windows/*找到官方的Windows特定安装说明。第一步是下载Anaconda安装程序。你可能需要在32位或64位安装程序之间进行选择。除非你有一台非常旧的计算机，否则你应该点击64位选项。如果你不确定，应该可以通过导航到**设置** ▸ **系统** ▸ **关于**来验证你的系统类型。

点击安装程序会将一个*.exe*文件下载到你的*下载*文件夹（这可能需要几分钟才能完成）。此时，你可以选择使用SHA-256*校验和*检查安装程序的完整性，这是一种检查文件是否损坏的数学算法。将新生成的校验和与预先生成的进行比较，可以让你检测到数据传输过程中引入的错误。如果你选择运行校验和，请参阅https://docs.anaconda.com/anaconda/install/hashes/中的说明。

要开始安装，右键单击下载的.exe文件，从弹出窗口中选择**以管理员身份运行**选项。作为管理员，你将有权在系统上的任何位置安装Anaconda。安装程序将请求你允许对计算机进行更改。点击**是**。现在应该出现安装向导。点击**下一步**，然后同意许可协议。

下一个窗口要求你选择安装类型。选择推荐的**仅我**选项，然后点击**下一步**。接下来，要求你选择安装位置。安装程序将建议C:\驱动器上你用户名下的一个文件夹。请注意，此路径应仅包含7位ASCII字符（数字、字母和某些符号），且不包含空格。记下此默认位置，然后点击**下一步**。

在高级安装选项窗口中，将Anaconda注册为*默认Python*，不要将其添加到PATH。这是推荐的方法。这只是意味着你需要使用开始菜单打开Anaconda Navigator或Anaconda命令提示符。通过选择环境变量复选框将Anaconda3添加到我的PATH，你将能够在命令提示符中使用Anaconda；但是，这可能会在以后引起问题。此外，你以后总是可以将Anaconda添加到PATH。点击**安装**继续。安装完成后，点击**下一步**。

安装窗口关闭后，你可能会看到安装PyCharm或DataSpell IDE的选项。如果是这样，请忽略它并点击**下一步**。我们将使用Spyder IDE，它预装在Anaconda上。

安装现在应该完成了。在最后一个窗口中，如果你想稍后查看教程，请勾选教程框，然后点击**完成**。此时，可能会打开一个窗口，欢迎你使用Anaconda并邀请你注册Anaconda Nucleus。你还应该在开始菜单中看到一个*Anaconda3*文件夹（图1-3）。此文件夹应包含许多项目，如Navigator和提示符，这些用于输入文本命令的终端。你可能还会看到用于启动 Jupyter 和 Spyder 的图标。

要验证 Anaconda 是否正确加载，请点击 Windows **开始** 按钮，导航到 Anaconda3 应用程序，然后从下拉菜单中启动 Anaconda Navigator。你也可以在 Anaconda Prompt 终端中输入 `anaconda-navigator`。此窗口并非总是自动弹出，因此请务必检查屏幕底部的任务栏。

要查看有关你的 Anaconda 发行版和 Python 版本的详细信息，请在 Anaconda Prompt 中输入 `conda info`。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_49_0.png)

*图 1-3：Windows 开始菜单中的 Anaconda3 程序文件夹*

#### 在 macOS 上安装 Anaconda

你可以使用图形安装向导或通过命令行在 macOS 上安装 Anaconda Individual Edition。你可以在 [https://docs.anaconda.com/anaconda/install/mac-os/](https://docs.anaconda.com/anaconda/install/mac-os/) 找到两者的说明。

滚动到下载页面底部，选择适合你操作系统版本的安装程序。下载完成后，你可以选择使用 SHA-256 校验和算法验证数据的完整性（参见第 9 页“在 Windows 上安装 Anaconda”一节）。然后，双击下载的文件并点击 **Continue** 以启动安装过程。

你将经历必要的介绍、自述文件和许可协议屏幕。自述文件屏幕中的“重要信息”框将包含特定说明，以防你希望偏离任何推荐的默认选项。完成这些屏幕后，点击 **Install** 按钮将 Anaconda 安装到你的 ~/opt 目录中。这是推荐的位置，尽管你可以使用“更改安装位置”按钮进行更改。

在下一个屏幕上，选择 **Install for me only**，然后点击 **Continue**。你现在可能可以选择安装 PyCharm 或 DataSpell IDE。我们将使用 Anaconda 预装的 Spyder IDE，因此请点击 **Continue** 跳过此步骤。此时，你应该会看到一个指示安装成功的屏幕。我强烈建议花时间查看快速入门指南和教程。

要结束安装过程，请点击 **Close**。

要验证安装，请点击 **Launchpad**，然后选择 **Anaconda Navigator**。或者，使用 CMD-SPACE 打开 Spotlight 搜索，然后输入 Navigator 以打开程序。你也可以通过访问 Mac 终端并输入 `conda info` 来查看有关已安装的 Anaconda 发行版和 Python 版本的详细信息。

#### 在 Linux 上安装 Anaconda

由于 Linux 有如此多的版本，我强烈建议你访问 Anaconda 官方安装说明：https://docs.anaconda.com/anaconda/install/linux/。如果你在 IBM PowerPC 或 Power ISA 计算机上运行 Linux，请参阅 https://docs.anaconda.com/anaconda/install/linux-power8/。这些网站将帮助你安装在特定 Linux 发行版上使用 GUI 包所需的依赖项。本节介绍的说明适用于 x86 架构。

Linux 没有用于安装 Anaconda 的图形安装选项，因此你需要在大部分过程中使用命令行。首先，滚动到下载页面底部，点击适合你系统的安装程序。下载完成后，你可以选择使用 SHA-256 校验和算法验证数据的完整性（参见第 9 页“在 Windows 上安装 Anaconda”一节）。打开一个终端并输入以下内容：

```
sha256sum /path/filename
```

然后，输入以下内容开始安装：

```
bash ~/Downloads/Anaconda4-202x.xx-Linux-x86_64.sh
```

请注意上面 .sh 文件名中的日期。这应设置为你下载的文件的名称。如果你没有将安装程序下载到“下载”目录，请将 ~/Downloads/ 替换为正确的路径。

在安装程序提示符处，点击 **Enter** 查看许可条款，然后点击 **Yes** 同意。接下来，安装程序将提示你点击 **Enter** 接受默认安装位置（推荐），或指定备用安装目录。如果你接受默认设置，安装程序将显示以下内容：

```
PREFIX=/home/<user>/anaconda<2 or 3>
```

然后继续安装，这可能需要几分钟才能完成。当安装程序询问“你是否希望安装程序通过运行 conda init 来初始化 Anaconda3？”时，推荐的答案是“是”。如果出于某种原因你决定说“否”，请参阅安装网站上的说明和常见问题解答。

安装程序完成后，你会看到一条感谢你安装 Anaconda 的消息。忽略安装 PyCharm 或 DataSpell IDE 的链接，因为我们将使用预装的 Spyder IDE。

要使安装生效，你需要关闭并重新打开终端窗口，或输入命令 `source ~/.bashrc`。要控制每个 shell 会话是否默认激活基础环境，请运行 `conda config --set auto_activate_base True`。如果不需要激活基础环境，请将其设置为 `False`。通常，你会希望使用基础环境作为默认环境。

要验证安装，请打开终端并输入 `conda list`。如果 Anaconda 工作正常，这将显示所有已安装包及其版本号的列表。你也可以输入 `anaconda-navigator` 来打开 Navigator。

#### 了解 Anaconda Navigator

Anaconda Navigator 是一个桌面 GUI。它提供了一个友好的点击式替代方案，无需打开命令提示符或终端并使用键入的命令来操作 Anaconda。你可以使用 Navigator 启动应用程序、在 *Anaconda.org* 或本地 Anaconda 仓库中搜索包、管理 conda 环境、通道和包，以及访问大量培训材料。它适用于 Windows、macOS 和 Linux。

#### 启动 Navigator

在 Windows 上，安装程序将为 Navigator 创建一个开始菜单快捷方式。对于通过 `*.sh` 安装程序安装了 Anaconda 的 Linux 或 macOS（如我们之前所做的），请打开一个终端并输入 `anaconda-navigator`。如果你在 macOS 上使用了 GUI（`.pkg`）安装程序，请点击 Launchpad 中的 Navigator 图标。

#### 主页选项卡

Navigator 打开时会显示一个类似于图 1-4 所示的窗口。应用程序磁贴（如 Jupyter Notebook 和 Spyder）在你的视图中可能排列方式不同。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_53_0.png)

你看到的初始窗口是主页选项卡 ❶。其他页面列在主页下方，包括环境、学习和社区。启动 Navigator 时，你将从基础（root）环境 ❷ 开始。环境只是用于隔离和管理包的文件夹或目录。基础环境是安装 Anaconda 的文件夹，例如 Windows 上的 $C:\Users\<your\_username>\anaconda3\$。

可滚动的主屏幕充满了应用程序的方形磁贴，例如 Datalore、Spyder、命令提示符等 ❸。每个磁贴包含一个徽标图标、应用程序名称、应用程序描述，以及一个“启动” ④ 或“安装” ⑤ 按钮，具体取决于其当前状态。每个磁贴右上角的“齿轮”图标还允许你安装应用程序，以及更新、删除或安装特定版本。Anaconda 的一个优点是，当它安装应用程序时，它会自动查找并安装该应用程序运行所需的所有依赖项（其他包），并在弹出窗口中向你显示这些依赖项的列表。

如果你从 Anaconda Prompt 命令行界面安装包或工具，Navigator 主页选项卡可能不会反映更改。为确保此选项卡始终是最新的，你可以点击右上角的刷新按钮 ⑥。

在主页选项卡的左下角，你可能会看到一个 Anaconda Nucleus 链接 ⑦。你可以在此处加入，或使用右上角的按钮 ⑧ 登录现有账户。请注意，此按钮可能命名为“登录”或“连接”。只有当你打算访问 Anaconda Nucleus 以通过云共享项目，或者访问 *Anaconda.org* 等仓库时，才需要登录。

#### 环境选项卡

现在让我们看看环境选项卡（图 1-5）。要打开它，请点击主页下方的 **Environments** 链接 ①。在这里，你将能够管理 conda 环境，并从 Anaconda、conda forge 和其他站点安装和卸载库。我们将在第 2 章中详细介绍这一点。

#### Anaconda Navigator 环境选项卡

此时，你应该只能看到 base（根）环境 ❷。其他显示的环境，如“Levy”、“golden_spiral”和“penguins”，是我之前使用屏幕底部的“创建”按钮 ❸ 创建的。请注意，还有用于克隆、导入和删除环境的其他按钮。较新版本可能会显示一个用于将环境备份到云端的额外按钮。

一次只能激活一个环境。点击一个环境链接会停用当前环境（例如“base”），并激活你点击的那个（例如“penguins”）。屏幕更新可能需要几秒钟。屏幕的右半部分现在会显示该环境中已安装的软件包列表，以及描述和版本号。另请注意，你可以使用“主页”选项卡下拉菜单中的应用程序来更改环境。

如果你点击“已安装”下拉菜单，你会看到“未安装”、“可更新”、“已选定”和“全部” ④ 的选项。在屏幕底部，你会看到当前已安装和可用的软件包数量 ⑤。对于 base 环境，Anaconda 预装的软件包可能会随时间略有变化，因此你看到的数量可能有所不同。

> **注意**
>
> *你也可以通过访问 https://docs.anaconda.com/anaconda/packages/pkg-docs/ 来查看哪些软件包是 Anaconda 预装的。你需要知道你的操作系统和 Python 版本。*

当你选择 **未安装** 时，你会看到一个来自 Anaconda 但当前未安装在所选环境中的可用软件包列表。要查看来自其他来源（如 conda-forge）的可用软件包，只需点击 **频道** 按钮 ⑥ 并选择或添加一个新频道（图 1-6）。*频道* 只是 conda 查找软件包的路径。处理软件包的其他选项包括更新已启用频道的软件包列表（更新索引）和搜索软件包。

图 1-6：频道下拉菜单允许你添加、更新和删除频道。

要从活动环境中移除一个软件包，请点击该软件包旁边的复选框（图 1-7）。这会打开一个菜单，提供诸如标记软件包以供移除或安装特定版本号等选项，后者会打开另一个菜单。

图 1-7：标记软件包以执行操作

我们将在下一章中更详细地讨论管理软件包。你也可以访问 Anaconda 文档以获取更多相关信息（https://docs.anaconda.com/anaconda/navigator/tutorials/manage-packages/）。

#### 学习选项卡

在“学习”选项卡（图 1-8）上，你可以了解更多关于 Navigator、Anaconda 平台和开放数据科学的信息。要打开它，请点击“主页” ❶ 下方的 **学习** 链接。

点击“文档”、“培训”、“网络研讨会”或“视频”按钮 ❷ 可以看到相关的磁贴项目 ❸。你可以一次打开所有类别。要关闭一个高亮显示的类别，只需再次点击它。点击一个磁贴项目按钮将在浏览器窗口中打开它 4。按钮选项有“阅读”、“查看”和“探索”。

#### 社区选项卡

在“社区”选项卡（图 1-9）上，你可以了解更多关于与 Navigator 相关的活动、免费支持论坛和社交网络的信息。要打开它，请点击“主页” 1 下方的 **社区** 链接。

点击“活动”、“论坛”或“社交”按钮 2 会更改显示的磁贴。根据磁贴类型，你可以“了解更多” 3、“探索” 4 或“参与” 5。点击磁贴按钮会在浏览器窗口中打开它。

#### 文件菜单

Navigator 屏幕左上角的“文件”菜单包含允许你设置首选项（图 1-10）和退出程序的选项。macOS 用户会在“首选项”菜单中看到其他选项，包括“服务”（用于链接到你计算机的系统首选项菜单）、“隐藏 Anaconda-Navigator”（用于隐藏 Navigator 窗口）、“隐藏其他”（用于隐藏除 Navigator 外的所有窗口）和“显示全部”（用于显示所有窗口）。有关“首选项”菜单选项的详细说明，请参见 https://docs.anaconda.com/anaconda/navigator/overview/。

“退出”选项会关闭 Navigator 并释放 Anaconda 使用的内存资源。

至此，Anaconda Navigator 的概述就完成了。你可以在官方文档 https://docs.anaconda.com/anaconda/navigator/ 中找到更多信息。在下一章中，我们将使用 Navigator 以及命令行界面来设置 conda 环境，使你的项目保持独立、安全和有序。

图 1-10：Windows 上的 Anaconda Navigator 文件 ▸ 首选项菜单

### 总结

在你的计算机上安装了 Anaconda 后，你现在可以轻松访问 Python 及其包含数千个有用软件包的生态系统。你也是 Anaconda 社区的一员，拥有存储选项、大量学习机会以及上传和分享你自己构建的软件包的能力。最后，你已经熟悉了 Navigator 界面，可以让你通过点击方式方便地运行 Anaconda。

### 2 使用 CONDA 环境保持有序

你的每个 Python 项目都应该有自己的 conda 环境。Conda 环境允许你使用任何版本的任何软件包，包括 Python，而不会有兼容性冲突的风险。你可以根据项目需求组织软件包，而不是用不必要的软件包弄乱你的基础目录。你还可以与他人共享你的环境，使他们能够完美地重现你的项目。

上一章介绍的 Anaconda Navigator 提供了一个简单的点击界面来管理环境和软件包。为了获得更多的控制权，conda 允许你在 Anaconda Prompt（适用于 Windows）或终端（适用于 macOS 或 Linux）中使用文本命令执行类似的任务。

在本章中，我们将同时使用 Navigator 和 conda 来创建 conda 环境、安装软件包、管理软件包、删除环境等等。在开始之前，让我们仔细看看为什么 conda 环境很有用。

#### 理解 Conda 环境

你可以将 conda 环境视为独立的 Python 安装。*conda 环境管理器*（由图 2-1 中的货船表示）将每个环境都视为一个安全的运输集装箱。每个“集装箱”都可以拥有自己的 Python 版本以及你为特定项目运行所需的任何其他软件包的版本。这些集装箱只不过是你计算机目录树中的专用目录。

如图 2-1 所示，你的计算机上可以加载不同版本的 Python 和相同库的不同版本。如果它们在不同的环境中，它们将是隔离的，不会相互冲突。这一点很重要，因为你可能会继承一些只能在较旧版本的某些软件包上运行的遗留项目。

*conda 包管理器*（由图 2-1 中的起重机表示）会查找软件包并将其安装到你的环境中。将每个软件包想象成一个单独的物品，装在一个运输集装箱里，就像那箱你本该在多年前就回收的《国家地理》杂志一样。

包管理器确保你拥有软件包的最新稳定版本或你指定的版本。它还会查找并加载主软件包运行所需的所有*依赖项*，并确保版本正确匹配。依赖项只是另一个提供支持功能的 Python 软件包。例如，Matplotlib（用于绘图）和 pandas（用于数据分析）都建立在 NumPy（数值 Python）之上，没有它就无法运行。因此，最好尽可能同时安装项目所需的所有软件包，以避免依赖冲突。

如果你担心在每个 conda 环境中安装软件包是糟糕的空间管理，那就放心吧。不会创建副本。Conda 将软件包下载到一个软件包缓存中，每个环境都链接到该缓存中的相应软件包。

默认情况下，此软件包缓存位于你的 Anaconda 发行版的 `pkgs` 目录中。要找到它，请打开 Anaconda Prompt 或终端（参见第 1 章的说明）并输入 `conda info`。根据你的操作系统，你应该能在 `C:\Users\<username>\anaconda3\pkgs`（Windows）、`~/opt/anaconda3`（macOS）或 `/home/<username>/anaconda3/pkgs`（Linux）找到软件包缓存。

当然，这里的 `<username>` 指的是你的个人用户名。显示的 macOS 位置是用于图形安装的。如果你使用 shell 安装了 Anaconda，可以在 `/Users/<username>/anaconda3` 找到它。无论如何，`conda info` 命令都会显示其位置。

> **注意**
>
> 默认情况下，每个用户都有自己不与他人共享的软件包缓存。可以设置共享的软件包缓存以节省磁盘空间并减少安装时间。如果你想在多个用户之间共享软件包，请参阅 https://docs.anaconda.com/anaconda/user-guide/tasks/shared-pkg-cache/ 上的说明。

你也可以使用 `conda info` 命令（或 `conda info --envs`）来显示你的 conda 环境存储的位置。例如，在 Windows 中，默认位置是 `C:\Users\<username>\anaconda3\envs`。

base 环境是在安装 Anaconda 时默认创建的，它包括一个 Python 安装以及 conda 的核心系统库和依赖项。作为一般准则，*避免在你的 base 环境中安装额外的软件包*。如果你需要为新项目安装额外的软件包，请首先创建一个新的 conda 环境。

#### CONDA 与 PIP

你偶尔会遇到无法通过 conda 安装的包。在这种情况下，你需要使用 Python *包管理工具 (pip)* 来安装。Conda 和 pip 的工作方式类似，但有两个例外。首先，pip 仅适用于 Python，而 conda 支持多种语言。其次，pip 从 *Python 包索引 (https://pypi.org/)*（也称为 *PyPI*）安装包，而 conda 从 *Anaconda 仓库 (https://repo.anaconda.com/)* 和 *Anaconda.org (https://anaconda.org/)* 安装包。你也可以在激活的 conda 环境中使用 pip 从 PyPI 安装包。为了方便起见，conda 会在你创建的每个新环境中自动安装一份 pip。

不幸的是，当 conda 和 pip 一起用于创建环境时，可能会出现问题，尤其是当这些工具被连续多次使用时，会建立一个难以重现的状态。这些问题大多源于 conda（像其他包管理器一样）对其未安装的包的控制能力有限。当同时使用 conda 和 pip 时，请遵循以下一般准则：

-   仅在安装了通过 conda 可用的包之后，再安装需要 pip 的包。
-   不要在根环境中运行 pip。
-   如果需要更改，请从头开始重新创建 conda 环境。
-   将 conda 和 pip 的依赖项存储在环境（文本）文件中。

有关此问题的更多详细信息，请参阅 *https://www.anaconda.com/blog/using-pip-in-a-conda-environment/*。有关 pip 的更多信息，请参阅 *https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment/*。我们将在本章后面介绍如何创建 requirements 文本文件。

#### 使用 Navigator 管理 Conda 环境

设置你的第一个 conda 环境很容易。在接下来的章节中，我们将使用 Anaconda Navigator 图形界面来管理 conda 环境。在本章后面，我们将在 Anaconda Prompt（或终端）中使用 conda 来完成相同的操作。Anaconda Prompt 和 Navigator 在第 1 章中已介绍。

#### 启动 Navigator

在 Windows 中，转到开始菜单并单击 Anaconda Navigator 桌面应用程序。在 macOS 中，打开 Launchpad，然后单击 Anaconda-Navigator 图标。在 Linux 中，打开终端窗口并输入 `anaconda-navigator`。

当 Navigator 启动时，它会自动检查新版本。如果你看到一个更新应用程序的消息框，询问你是否要更新 Navigator，请单击 **是**。有关 Navigator 界面的回顾，请参阅第 1 章。

##### 创建新环境

在 Navigator 中，选择 **环境** 选项卡，然后单击 **创建** 按钮。这将打开“创建新环境”对话框（图 2-2）。因为这是你的第一个环境，请将其命名为 *my_first_env*。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_67_0.png)

请注意图 2-2 中的位置信息。默认情况下，conda 环境存储在 Anaconda 安装目录下的 *envs* 文件夹中。因此，使用 Navigator 时，你必须为每个环境指定一个唯一的名称。也可以使用命令行界面在其他位置创建环境。我们将在本节后面的“指定环境位置”（第 37 页）中介绍此选项。

首先安装的包是 Python。默认情况下，这与你下载和安装 Anaconda 时使用的 Python 版本相同。如果你想安装其他版本，可以使用下拉菜单进行选择。

单击 **创建**。大约一分钟后，你应该能在“环境”选项卡上看到新环境。你现在应该有两个环境：*base (root)* 和 *my_first_env*。名称右侧的箭头表示 *my_first_env* 现在是活动环境（图 2-3）。*活动* 意味着这是你现在正在工作的环境，你加载的任何包都将放入此文件夹中。单击列表中的某个名称会激活该名称，并停用任何其他环境。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_68_0.png)

*图 2-3：Navigator 环境选项卡上新创建的活动环境 (my_first_env)*

在“环境”选项卡上，还列出了 *my_first_env* 中安装的包及其版本号（图 2-4）。在窗口底部，你可以看到安装了 12 个包。这些都是与 Python 相关的包。随着时间的推移，包的数量可能会发生变化，因此你看到的数字可能不同。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_69_0.png)

*图 2-4：Navigator 环境选项卡上初始安装的包列表*

恭喜，你刚刚创建了你的第一个 conda 环境！你可以立即开始使用 Python。但如果你需要额外的包，例如 pandas 和 NumPy，你必须在此环境中安装它们。那么，让我们开始吧。

##### 管理包

创建环境后，你可以使用“环境”选项卡来查看已安装的包、检查可用的包、查找特定包并安装它，以及更新和删除包。

#### 查找和安装包

要查找已安装的包，请通过单击其名称激活要搜索的环境（参见图 2-3）。如果右侧窗格中的已安装包列表很长，你不想滚动，请在“搜索包”框中开始输入包的名称。这将减少显示的包数量，直到只剩下你想要的包。

要查找未安装的包，请通过单击其上方的下拉菜单并选择 **未安装** 来更改右侧窗格中显示的包选择（参见图 2-5）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_70_0.png)

*图 2-5：Navigator 环境选项卡上可用但未安装的包列表*

如图 2-5 左下角所示，创建新环境后，目前有 8,601 个包自动可用（此数字可能会随时间变化，因此你看到的数字可能不同）。要查看更多包，你可以使用“环境”选项卡上的“通道”按钮添加通道。

单击 **通道** 打开一个对话框（图 2-6）。然后，输入 **conda-forge** 以访问 conda-forge 社区通道。此通道由数千名贡献者组成，他们为各种软件提供包（更多信息，请参阅 https://conda-forge.org/docs/user/introduction.xhtml）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_71_0.png)

*图 2-6：使用“通道”对话框添加 conda-forge*

按 ENTER 键，然后单击 **更新通道** 按钮以添加 conda-forge（图 2-7）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_71_1.png)

*图 2-7：使用“通道”对话框更新通道*

“环境”选项卡右侧的窗格现在应该刷新，显示你有数万个可用的包。你可以通过单击对话框中相应的垃圾桶来删除通道（参见图 2-7）。

> **注意**
>
> *如果所需的包在 Anaconda 中不可用，你可以尝试使用 pip 从 Python 包索引 (PyPI.org/) 安装它，conda 默认在 conda 环境中安装 pip（参见第 24 页的“Conda 与 PIP”侧边栏）。*

记住我们想要添加 NumPy 和 pandas。因为 NumPy 是 pandas 的依赖项，所以它包含在 pandas 的依赖列表中。因此，你只需要安装 pandas。在右侧窗格顶部的搜索框中输入 **pandas**（图 2-8）。然后，单击 pandas 包旁边的复选框，并单击右下角的 **应用**。要同时安装多个包，请在单击“应用”之前单击每个相应的复选框。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_73_0.png)

*图 2-8：在“环境”选项卡上查找并安装 pandas 包*

将打开一个新对话框，片刻之后，显示 pandas 依赖的包列表（图 2-9）。如你所见，NumPy 就在其中。单击 **应用** 按钮以完成 pandas 的安装。

如果你切换到“已安装”列表，已安装的包数量将会增加，并且列表将同时包含 pandas 和 NumPy。请注意，你可能需要清除“搜索包”框才能看到完整列表。

#### 更新和移除软件包

随着时间的推移，已安装软件包的较新版本可能会发布。要检查这些更新，请在“环境”选项卡右侧面板顶部选择**可更新**筛选器（图2-11）。你看到的列表可能与示例中显示的不完全一致。

在此示例中，Python版本已过时，因此我们将其更新到当前版本。如果你的版本已是最新，请尝试更新“可更新”列表中的另一个软件包。

首先，勾选Python旁边的复选框，然后从弹出菜单中选择**标记为更新**（图2-12）。

点击右下角的**应用**按钮。这将打开“更新软件包”窗口，显示哪些软件包将被修改，哪些将被安装（图2-13）。

点击**应用**继续。几分钟后，Python将从“可更新”列表中消失。将筛选器更改为**已安装**，你会看到Python的版本已经改变。基础（根）环境中的Python版本并未改变，因为你所做的所有更改仅针对*活动的*conda环境，即*my_first_env*。

你应该谨慎地更新软件包，因为其他软件包可能依赖于较旧的版本。如果你确实以这种方式破坏了你的环境，也并非世界末日；你可以使用环境文件来恢复它，我们将在本章后面讨论。

如果你想安装软件包的*特定版本*，请勾选已安装软件包名称旁边的复选框，并使用图2-12中的菜单。点击**标记为特定版本安装**，然后从出现的弹出窗口中选择版本号。点击**应用**启动安装。

如果可更新软件包列表很长，你不想逐个点击复选框，可以使用命令行以提高效率。在“环境”选项卡上，点击活动环境名称旁边的三角形箭头（参见图2-3）。然后，选择**打开终端**并输入以下内容：

```
conda update --all
```

系统将显示要更新的软件包列表，并询问你是否继续。在本章后面，当我们查看命令行界面时，我们将更详细地讨论此命令。我们还将讨论锁定或冻结软件包以防止其更新的方法。

要从环境中移除软件包，请勾选其复选框，选择**标记为移除**选项（参见图2-12），然后点击**应用**。这将移除该软件包，*包括其依赖项*。最后一点很重要。如果你从*my_first_env*中移除pandas，你也会移除NumPy！为了防止这种情况，你需要在安装pandas之前显式安装NumPy。

#### 复制环境

“环境”窗格底部的“克隆”和“导入”按钮（图2-14）分别允许你创建环境的精确副本以及从规范文件创建新环境。要克隆环境，你首先必须通过点击其名称来激活该环境。使用“导入”时，系统会提示你为新环境命名并指向一个规范文件。我们将在第44页的“复制和共享环境”部分更深入地探讨如何从文件创建新环境。

#### 备份环境

在较新版本的Anaconda Navigator中，你可能会在“导入”按钮旁边看到一个“备份”按钮。此按钮允许你将环境备份到云端并将其导入回来。你可以使用此功能为你的工作设置检查点、保留副本以进行灾难恢复或在机器之间迁移。你需要拥有一个Anaconda Nucleus账户。详情请访问 https://www.anaconda.com/blog/keeping-your-conda-environments-safe-and-secure-with-your-anaconda-nucleus-account/。

#### 移除环境

要删除conda环境，请首先点击要移除的环境名称，然后点击“环境”选项卡底部的**移除**按钮（带有垃圾桶图标）（图2-14）。然后，一个弹出窗口将显示环境的位置并请求确认。

在删除环境之前创建一个环境文件是一个好习惯，以便在必要时可以恢复它。我们将在后面的章节中介绍如何操作。

还要注意，环境就是文件夹，你存储在该文件夹中的任何数据在移除环境时都会被删除。你应该将数据保存在单独的文件夹中。

#### 使用命令行界面操作Conda环境

你也可以在*命令行界面*（或*CLI*，发音为*Clie*）中操作conda环境。高级用户可能更喜欢这种基于文本的界面所提供的控制，而不是Navigator提供的点击功能。

##### 启动命令行界面

在Windows上，使用开始菜单启动Anaconda Prompt；在macOS或Linux上，打开终端窗口。在CLI中，`conda`命令是管理环境和安装各种软件包的主要接口。与Navigator一样，你可以使用它执行以下操作：

- 查询和搜索Anaconda软件包索引以及当前的Anaconda安装
- 创建和管理conda环境
- 将软件包安装和更新到现有的conda环境中

与Navigator一样，你应该首先创建一个新的conda环境或激活一个现有的环境。表2-1列出了一些用于操作环境的更实用的单行`conda`命令。这些命令使你能够复制和增强Navigator中的功能。你需要将所有大写的单词替换为特定的名称。例如，对于*ENVNAME*，你应该替换为你环境的实际名称，例如*my_first_env*。你还可以将许多以两个破折号（--）开头的命令选项缩写为一个破折号加上选项的首字母。换句话说，你可以使用`-n`代替`--name`，使用`-e`代替`--envs`。我们将在后续章节中更详细地介绍这些命令。

**表2-1：** 用于操作环境的实用conda命令

| 命令 | 描述 |
| :--- | :--- |
| `conda help` | 显示conda位置参数的说明 |
| `conda info` | 验证安装、版本号、目录位置 |
| `conda update --name base conda` | 将conda更新到当前版本 |
| `conda create --name ENVNAME python` | 创建一个新环境并安装Python |
| `conda create --name ENVNAME python=3.x` | 创建一个具有特定Python版本的新环境 |
| `conda create --prefix path\ENVNAME` | 在指定的磁盘位置创建一个新环境 |
| `conda activate ENVNAME` | 激活指定的环境 |
| `conda activate path\to\environment-dir` | 激活指定磁盘位置的环境 |
| `conda deactivate` | 停用当前环境 |
| `conda list` | 列出活动环境中的所有软件包和版本 |
| `conda list --name ENVNAME` | 列出指定环境中的所有软件包和版本 |
| `conda list --revisions` | 列出活动环境的版本历史 |
| `conda install -n ENVNAME --revision REVNUM` | 将环境恢复到之前的版本 |
| `conda remove --name ENVNAME --all` | 删除一个已停用的环境 |
| `conda create --clone ENVNAME --name NEWENV` | 创建环境的精确副本 |
| `conda env export --name ENVNAME > envname.yml` | 将环境导出为可读的YAML文件 |
| `conda env create --file ENVNAME.yml` | 从YAML文件创建环境 |
| `conda list --explicit > pkgs.txt` | 导出具有特定操作系统精确版本的环境 |

##### 创建新环境

假设我们已经使用 Navigator 创建了 `my_first_env`，现在让我们创建一个名为 `my_second_env` 的新 conda 环境。在 Anaconda Prompt 窗口或终端中，输入以下命令：

```
conda create --name my_second_env python
```

这将创建一个包含当前版本 Python 的新环境。当被询问是否继续时，输入 y（并在本章后续操作中持续这样做）。

> **注意**

你可以通过在命令末尾添加 `--yes` 或 `-y` 标志来禁用验证提示。这在自动化流程时很有用，但在日常工作中应避免使用，以减少出错的可能性。

如果你想安装特定版本的 Python，比如 3.9，可以使用此命令（但现在不要运行）：

```
conda create --name my_second_env python=3.9
```

这个命令很微妙。因为我们在指定 Python 版本时使用了*单个*等号（=），结果将是 Python 3.9 分支中的*最新*版本（例如 Python 3.9.4）。要获得*确切的* Python 3.9，必须在指定版本号时使用双等号（==）。

要在创建环境时安装多个包，请在 Python 安装后列出它们（现在也不要这样做）：

```
conda create --name my_second_env python numpy pandas
```

要激活新环境，请输入以下命令：

```
conda activate my_second_env
```

接下来，让我们检查环境是否已创建并处于活动状态：

```
conda env list
```

这将产生如图 2-15 所示的列表。星号 (*) 标记活动环境。你还可以看到 *my_first_env*，这是我们在上一节中使用 Navigator 创建的，以及我之前创建的一些环境，其中一些将在本书后面使用。

为了让你始终清楚哪个环境是活动的，命令提示符现在包含环境名称（图 2-15 中的第一行）。

要查看环境中当前安装的包列表，请输入 **conda list**。这将返回包名称、版本、构建和渠道信息。要查看*非活动*环境（如 *my_first_env*）的内容，请使用 `conda list -n my_first_env`。记住，-n 只是 --name 的简写。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_83_0.png)

图 2-15：Anaconda Prompt 窗口中 `conda env list` 命令的输出

##### 指定环境位置

你创建的 conda 环境默认存储在 Anaconda 安装目录下的 envs 文件夹中。例如，在我的 Windows 机器上，我们刚刚创建的环境存储在 C:\Users\hanna\anaconda3\envs\my_second_env。（我的妻子 Hannah 设置了这台电脑；因此，她被列为用户。）

然而，可以将环境存储在其他位置。这允许你将 conda 环境放在项目文件夹中，并始终将其命名为类似 conda_env 的名称（图 2-16）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_84_0.png)

图 2-16：在默认位置之外存储 conda 环境的目录树示例

要在默认 envs 文件夹之外创建 conda 环境，请将 --name (-n) 标志替换为 --prefix (-p)：

```
conda create -p D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

要激活环境，请运行以下命令：

```
conda activate D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

将 conda 环境放在项目目录中有几个好处。首先，你可以立即确定项目是否使用了隔离环境。其次，它使你的项目自成一体，而不是将环境、数据和 Jupyter 笔记本等内容存储在不同的、不相关的位置。第三，你可以为所有环境使用相同的名称，例如 conda_env，使任何人都能立即识别。

与默认位置中的环境一样，你的新环境在使用 `conda env list` 和 `conda info -e` 命令时也会显示，尽管它没有官方名称，例如 *my_first_env* 或 *base*（见图 2-17 中的 *）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_85_0.png)

图 2-17：`conda info -e` 命令的输出，显示 D:\ 驱动器上的活动环境

毫不奇怪，在创建 conda 环境时指定默认位置以外的安装路径会有一些缺点。例如，conda 将无法使用 `--name` 标志找到你的环境。例如，要列出位于默认位置的 *my_first_env* 的内容，你可以简单地输入以下命令：

```
conda list -n my_first_env
```

对于其他位置的环境，你必须使用 `--prefix` 标志加上完整路径：

```
conda list -p D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

另一个问题是，你的命令提示符现在以活动环境的*绝对路径*为前缀，而不是环境的*名称*。这可能会导致提示符又长又笨拙，如图 2-17 中的第一行所示。

你可以通过修改 `.condarc` 文件中的 `env_prompt` 设置来强制 conda 始终在提示符中使用环境名称。这是 *conda 配置文件*，一个可选的运行时配置文件，允许高级用户配置 conda 的各个方面，例如搜索包的渠道。你可以在文档 https://conda.io/projects/conda/en/latest/user-guide/configuration/index.xhtml 中阅读相关内容。

如果你想修改（或创建）.condarc 文件以缩短 shell 提示符中的长前缀，请使用此命令：

```
conda config --set env_prompt '({name})'
```

现在，无论环境存储在哪里，你都只会在提示符中看到环境名称。如果你使用通用的 conda_env 名称，这不会很有启发性，并且你有混淆并在错误环境中工作的风险。因此，你可能希望坚持使用长前缀格式，或者在每个环境名称后附加项目名称，例如 conda_env_penguins 或 conda_env_covid。

##### 管理包

创建环境后，你可以使用 conda 检查所有可用的包、查找特定包并安装它，以及更新和删除包。如“启动 Navigator”部分所述，你应该同时安装项目所需的所有包，以确保没有依赖冲突。

表 2-2 列出了一些用于处理包的有用 conda 命令。该表主要显示在活动环境中工作的命令，因为这被认为是最佳实践。你需要将所有大写的单词替换为特定名称。

表 2-2：用于处理包的有用 conda 命令

| 命令 | 描述 |
| :--- | :--- |
| `conda search PKGNAME` | 在当前配置的渠道中搜索包 |
| `conda search PKGNAME=3.9` | 在配置的渠道中搜索特定版本 |
| `conda search PKGNAME --info` | 获取包的详细信息，包括其依赖项 |
| `conda install PKGNAME` | 在活动环境中安装包的当前版本 |
| `conda install PKGNAME=3.4.2` | 在活动环境中安装特定包版本 |
| `conda install PKG1 PKG2 PKG3` | 在活动环境中安装多个包 |
| `conda create --name NEWENV --file pkgs.txt` | 基于确切的包版本创建环境 |

有关完整命令列表，请参阅 https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf 上的“conda 速查表”。

> **注意**

本章假设你已按照第 1 章的说明安装了 Anaconda。这样做将确保 Anaconda 正确添加到你的 PATH 环境变量中，该变量指定计算机上可执行程序所在的一组目录。这对于在 macOS 和 Linux 的终端中使用 conda 命令非常重要。

| 命令 | 描述 |
| :--- | :--- |
| `conda install -c CHANNELNAME PKGNAME=3.4.2` | 在活动环境中从指定通道安装特定版本 |
| `conda uninstall PKGNAME` | 从活动环境中移除一个包 |
| `conda update PKGNAME` | 在活动环境中更新特定包 |
| `conda update --all` | 在活动环境中更新所有可更新的包 |
| `conda list` | 列出活动环境中的所有包 |
| `conda list anaconda` | 显示已安装的 Anaconda 发行版的版本号 |
| `conda clean --all` | 移除未使用的缓存文件，包括未使用的包 |
| `conda config --show` | 查看 conda 配置文件 |
| `PKGNAME --version` | 显示已安装包的版本号 |

有关完整的命令列表，请参阅 https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf 上的“conda 速查表”。

##### 安装包

使用 conda 安装包的推荐方式是*在活动环境内进行*。或者，你也可以使用 `--name` 标志或带有目录路径的 `--prefix` 标志从环境外部安装包。这种方法并不推荐。它不仅更麻烦，而且你还有在错误环境中安装包的风险。

为了演示如何使用 conda 查找和安装包，让我们向 *my_second_env* 添加两个包：Matplotlib（用于绘图）和 pillow（用于处理图像）。首先，激活环境：

```
conda activate my_second_env
```

最好在安装时指定每个包的版本。这将有助于你明确记录环境中包含的内容，以便将来需要重建或共享项目时使用。由于我们不需要使用旧版本的 Matplotlib 或 pillow，让我们搜索该包以查看其当前版本号：

```
conda search matplotlib
```

这将返回一个包含所有可用 Matplotlib 版本的长列表，为简洁起见，下例中显示为截断形式。最右侧的列代表通道信息。当然，版本号会随时间变化，因此你会看到不同的列表：

```
--snip--
matplotlib           3.3.4    py39haa95532_0    pkgs/main
matplotlib           3.3.4    py39hcbf5309_0    conda-forge
matplotlib           3.4.1    py37h03978a9_0    conda-forge
matplotlib           3.4.1    py38haa244fe_0    conda-forge
matplotlib           3.4.1    py39hcbf5309_0    conda-forge
matplotlib           3.4.2    py37h03978a9_0    conda-forge
matplotlib           3.4.2    py38haa244fe_0    conda-forge
matplotlib           3.4.2    py39hcbf5309_0    conda-forge
```

*pkgs/main* 通道是 conda *defaults* 通道中的最高优先级通道，默认设置为 Anaconda 仓库。在此示例中，请注意 defaults 通道有 Matplotlib 3.3.4，而 conda-forge 通道有 Matplotlib 3.4.2。

conda-forge 上的包可能比 defaults 通道上的包更新，并且你可以在 conda-forge 上找到 defaults 中没有的包。然而，使用 defaults 通道，你可以确信可用的包已经过兼容性检查，因此使其成为“最安全”的选择。

如果你不指定通道，Anaconda 将自动使用 *.condarc* 文件中通道配置列表*顶部*的通道。要查看你的通道列表，请输入：

```
conda config --show channels
```

这将产生以下输出：

```
channels:
  - conda-forge
  - defaults
```

如本例所示配置，Anaconda 将首先在 conda-forge 通道中查找包。

如果你要查找的包在最高优先级通道中，它将被安装，*即使列表中下一个通道有更新的版本可用*。在这种情况下，如果你在不指定版本或通道的情况下安装 Matplotlib，你最终将获得可用的最新版本，因为 conda-forge 具有最高优先级。

当我对 pillow 包重复之前的练习时，我看到两个通道使用相同的版本（8.2.0），因此通道无关紧要。现在，让我们在 *my_second_env* 中一起安装这两个包，指定最新版本（使用此处显示的版本号或将其更新为你当前的版本）：

```
conda install matplotlib=3.4.2 pillow=8.2.0
```

现在让我们验证安装：

```
conda list
```

你应该看到包的正确版本以及 conda-forge 源通道。然而，defaults 通道将在“Channel”列中显示为空白。

如果你想让 conda 在*任何*列出的通道中安装包的最新版本，你可以使用以下命令关闭通道优先级顺序：

```
conda config --set channel_priority: false
```

你可以通过使用 `--channel` 标志和通道名称来强制 conda 使用特定通道，如下所示（对于 defaults 通道）：

```
conda install -c defaults matplotlib=3.3.4
```

要获取该通道上可用的最新版本，你可以省略版本号，尽管不建议这样做。

要更改配置文件中通道列表的成员资格和顺序，你可以使用 `--remove`、`--append` 和 `--prepend` 等标志。通常，你会希望 defaults 通道在顶部，因此让我们通过先移除它然后重新添加它来将其上移：

```
conda config --remove channels defaults
conda config --prepend channels defaults
```

注意：你可以通过在 https://anaconda.org/ 注册并上传你自己的 conda 包来添加你自己的通道。

如果你无法通过 Anaconda 找到你需要的包，请尝试 Python 包索引（https://pypi.org/）。有关此资源的更多信息，请参阅第 24 页的“Conda 和 PIP”侧边栏。当你使用 pip 安装包然后使用 `conda list` 命令时，该包的通道指定将为“pypi”。

最后，如果你想在每个创建的环境中安装基础包或一组包，你可以编辑配置文件以自动添加它们。例如，要始终默认安装最高版本的 Python，请运行以下命令：

```
conda config --add create_default_packages python
```

现在，每次你创建一个新的 conda 环境时，Python 都将默认包含在内。如果你做大量的数据科学工作，你可能还想添加 NumPy、pandas 和一个绘图库。你可以通过输入以下内容来查看默认包列表：

```
conda config --show
```

要从默认包列表中移除包，请使用 `--remove` 标志代替 `--add`。你也可以在命令提示符下使用 `--no-default-packages` 标志来覆盖此选项。

有关编辑配置文件的更多选项，请输入 `conda config --help`。有关安装包和管理通道的更多信息，请访问 https://docs.conda.io/ 并分别搜索“installing with conda”和“managing channels”。

##### 更新和移除包

随着时间的推移，已安装包的新版本可能会变得可用。以下命令将帮助你保持环境更新。

首先，确保 conda 是最新的，运行以下命令（从任何位置）：

```
conda update -n base conda
```

要检查活动环境中特定包（如 pip）是否有更新可用，请输入：

```
conda update pip
```

如果有更新可用，你将看到新的包信息，例如其版本、构建、内存要求和通道，并且系统会提示你接受或拒绝更新。

要将活动环境中的所有包更新到当前版本，请输入：

```
conda update --all
```

要更新非活动环境，请输入以下内容，其中 *ENV_NAME* 是环境的名称。

```
conda update -n *ENV_NAME* --all
```

尽管 `update` 命令试图使所有内容尽可能新，但它可能无法将所有包升级到最新版本。如果你的环境中存在冲突的约束，Anaconda 在更新时可能会使用一些包的旧版本来满足依赖约束。

能力越大，责任越大。在更新 Anaconda 包本身时要小心，因为此元包的升级发布频率低于其他包。因此，你可能会在不知情的情况下通过更新降级包。也永远不要尝试在基础（根）环境中管理一组精确的包。后者是特定 conda 环境的工作。

有关这些主题的更多信息，请参阅 https://www.anaconda.com/blog/keeping-anaconda-date/、https://docs.anaconda.com/anaconda/install/update-version/ 和 https://www.anaconda.com/blog/whats-in-a-name-clarifying-the-anaconda-metapackage/。

> **注意**：可以通过创建例外列表并将其保存为名为 pinned.txt 的文件到环境的 conda-meta 目录中来防止某些包更新。你可以在 https://docs.conda.io/ 的“Preventing packages from updating (pinning)”中了解更多信息。

要从活动环境中*移除*一个包（例如 Matplotlib），请输入：

```
conda remove matplotlib
```

要同时移除多个包，请将它们依次列出。现在我们来为 *my_second_env* 执行此操作：

```
conda remove matplotlib pillow
```

要从非活动环境中移除同一个包，请使用 `--name` (`-n`) 标志提供环境名称：

```
conda remove -n ENV_NAME matplotlib
```

请记住，不鼓励以这种方式处理非活动环境，因为出错的可能性会增加。无论你使用 Navigator 还是 conda，都极易搞错当前操作的环境，从而引发各种混乱。

要验证更新和移除包的结果，请在活动环境中使用 `conda list` 命令。

##### 复制和共享环境

你可以通过克隆环境或使用一个列出其内容的特殊文件来精确复制环境，这使得与他人共享环境、归档环境或恢复已删除的版本变得容易。

##### 克隆环境

复制环境最简单的方法是使用 `--clone` 标志。例如，要创建一个名为 *my_third_env* 的 *my_second_env* 的精确副本，请使用以下命令：

```
conda create --name my_third_env --clone my_second_env
```

要验证结果，请输入：

```
conda env list
```

##### 使用环境文件

你也可以通过记录环境内容来复制环境。*环境文件*是一个文本文件，列出了环境中安装的所有包及其版本，包括使用 pip 安装的包。这有助于你恢复环境并与他人共享。

环境文件以 *YAML (.yml)* 格式编写，这是一种用于数据存储的、人类可读的数据序列化格式。YAML 最初代表“另一种标记语言”，但现在代表“YAML 不是标记语言”，以强调它不仅仅是一个文档标记工具。

要生成环境文件，你必须先激活环境，然后导出它。以下是为 *my_second_env* 创建文件的方法：

```
conda activate my_second_env
conda env export > environment.yml
```

你可以将文件命名为任何有效的文件名，例如 *my_second_env.yml*，但要小心，因为同名的现有文件将被覆盖。

默认情况下，此文件写入用户目录。对于我的 Windows 设置，这是 *C:\Users\hanna*。以下是文件内容（特定版本和日期已替换为 *x*，因为这些值是时间相关的，你的输出可能有所不同）：

```
name: my_second_env
channels:
  - conda-forge
  - defaults
dependencies:
  - ca-certificates=202x.xx.x=h5b45459_0
  - certifi=202x.xx.x=py39hcbf5309_1
  - openssl=1.1.1k=h8ffe710_0
  - pip=21.1.x=pyhd8ed1ab_0
  - python=3.x.x=h7840368_0_cpython
  - python_abi=3.x=1_cp39
  - setuptools=49.x.x=py39hcbf5309_3
  - sqlite=3.xx.x=h8ffe710_0
  - tzdata=202x=he74cb21_0
  - vc=14.c=hb210afc_4
  - vs20xx_runtime=14.28.29325=h5e1d092_4
  - wheel=0.xx.x=pyhd3deb0d_0
  - wincertstore=0.x=py39hcbf5309_1006
prefix: C:\Users\hanna\anaconda3\envs\my_second_env
```

你现在可以将此文件通过电子邮件发送给同事，他们可以完美地复现你的环境。如果他们使用不同的操作系统，你可以使用 *--from-history* 标志生成一个跨平台可用的文件：

```
conda env export --from-history > environment.yml
```

新的环境文件内容如下：

```
name: my_second_env
channels:
  - conda-forge
  - defaults
dependencies:
  - python
prefix: C:\Users\hanna\anaconda3\envs\my_second_env
```

在这种情况下，环境文件仅包含你明确要求的包（如 Python），而不包括它们的依赖项。解决依赖项可能会引入在不同平台上可能不兼容的包，因此它们未被包含在内。

还记得我说过安装包时最好指定版本号，即使你想安装最新版本吗？看看上一个环境文件列表中的 -python：*没有版本号*。当你使用历史记录标志时，环境文件包含*你明确要求的内容*。通过不指定版本，你告诉 conda 安装当前版本的 Python。如果有人在 Python 新版本发布后使用你的文件，他们不仅无法复现你的环境（假设你没有更新它），而且他们甚至*不知道*他们没有复现！

获得 *environment.yml* 文件后，你可以用它来重新创建环境。例如，同事可以通过输入以下命令来复制 *my_second_env*：

```
conda env create -n my_second_env -f \directory\path\to\environment.yml
```

你也可以通过提供环境名称（此处用 *ENV_NAME* 表示）将文件中的包添加到另一个环境：

```
conda env update -n ENV_NAME -f \directory\path\to\environment.yml
```

有关环境文件的更多信息，包括如何手动创建它们，请访问 *https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.xhtml#sharing-an-environment/*。

##### 使用规格文件

如果你的环境不包含使用 pip 安装的包，你也可以使用*规格文件*在相同的操作系统上复现 conda 环境。要创建规格文件，请激活一个环境（例如 *my_second_env*），然后输入以下命令：

```
conda list --explicit > exp_spec_list.txt
```

这将产生以下输出（为简洁起见已截断）：

```
# This file may be used to create an environment using:
# $ conda create --name <env> --file <this file>
# platform: win-64
@EXPLICIT
https://conda.anaconda.org/conda-forge/win-64/ca-certificates-202x.xx.x-h5b45459_0.tar.bz2
https://conda.anaconda.org/conda-forge/noarch/tzdata-202xx-he74cb21_0.tar.bz2
--snip--
```

要使用此文本文件重新创建 *my_second_env*，请运行以下命令：

```
conda create -n my_second_env -f \directory\path\to\exp_spec_list.txt
```

请注意，`--explicit` 标志确保目标平台在文件中被标注，在此例中是第三行的 `# platform: win-64`。

##### 恢复环境

因为 conda 保留了对环境所做的所有更改的历史记录，你总是可以回滚到以前的版本。要查看可用版本的列表，首先激活环境，然后输入以下命令：

```
conda list --revisions
```

在修订列表中，包名前的加号 ( + ) 表示它被添加，减号 ( - ) 表示它被卸载，名称前没有符号表示它被更新。

要将环境恢复到以前的版本，例如修订版 3，请使用此命令：

```
conda install --revision 3
```

或者，输入以下命令：

```
conda install --rev 3
```

如果你恢复到较旧的修订版，该修订版将获得自己的编号，因此你仍然可以恢复到更早的版本。例如，如果修订列表显示八个修订版，而你恢复到修订版 6，当你重新生成修订列表时，你会看到九个修订版。修订版 9 将与修订版 6 相同。

##### 删除环境

要删除 conda 环境，你必须首先通过运行以下命令停用它：

```
conda deactivate
```

然后，要移除已停用的环境，请运行此命令，将环境名称替换为 *ENVNAME*：

```
conda remove -n *ENVNAME* --all
```

或者，你可以运行以下命令：

```
conda env remove -n *ENVNAME* --all
```

要验证移除结果，请运行：

```
conda env list
```

你也可以使用 `info` 命令来验证：

```
conda info -e
```

已删除的环境应从环境列表中消失。请记住，对于位于 Anaconda *envs* 文件夹之外的环境，你需要包含目录路径：

```
conda remove -p *PATH\ENVNAME* --all
```

##### 清理包缓存

随着时间的推移，当你创建和删除环境、安装和卸载包时，你的 *anaconda3* 文件夹将占用越来越多的磁盘空间。你可以通过清理包缓存来回收部分空间。正如第 22 页“理解 Conda 环境”中所讨论的，这是存放所有已安装包的文件夹。

要清理包缓存，请在任何环境中运行 `conda clean` 命令。要预览它标记为要删除的文件，你可以进行试运行：

```
conda clean --all --dry-run
```

若要执行清理，请使用：

```
conda clean --all
```

此命令将删除 *pkgs* 目录下的索引缓存、未使用的缓存包（即不再链接到任何环境的包）、tarball 文件（合并并压缩多个文件的文件）以及锁文件。Windows 用户在运行此命令后可能需要重启系统。

有关运行 `conda clean` 时的更多选项，请参阅 https://docs.conda.io/projects/conda/en/latest/commands/clean.xhtml。

### 总结

每个 Python 项目都应拥有自己的 conda 环境，以保持工作有序、隔离、最新、可复现且可共享。尽管 Anaconda Navigator 提供了便捷的图形化环境管理，但要实现完全控制，您仍需掌握一些命令行界面命令。

### 3 在 Jupyter Qt 控制台中进行简单脚本编写

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_98_0.png)

*Jupyter Qt 控制台*是一款轻量级应用程序，它融合了终端的简洁性与图形用户界面（GUI）才具备的功能，例如查看内联图形。它专为快速测试想法、探索数据集和学习教程而设计，而非用于长时间的交互式使用。

我所说的 Qt 控制台“轻量级”，是指它占用内存小，不会给 CPU 带来负担。同样，它也不会用令人眼花缭乱的控件和选项让用户不知所措。其界面简洁清爽（图 3-1），类似于 Python 自带的交互式 shell，但进行了诸多改进。这些改进包括行号显示、多标签页支持、富媒体输出（如图像、视频、音频和交互元素）、跨会话命令历史检索、支持语法高亮的多行编辑、会话导出等等。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_99_0.png)

图 3-1：带有两个标签页（内核 0 和内核 1）和一个内联图形的 Jupyter Qt 控制台

接下来的章节将对 Qt 控制台进行广泛介绍。如需更深入的研究，您可以查阅官方文档：https://qtconsole.readthedocs.io/。

#### 安装 seaborn

如果您想复现本章中展示的图表，需要安装 seaborn 数据可视化库。请使用上一章创建的 *my_first_env* conda 环境。

打开 Anaconda Prompt（Windows 系统）或终端（macOS 和 Linux 系统），然后输入以下命令：

```
conda activate my_first_env
conda install seaborn
```

您还需要了解多行编辑的知识，相关内容将在本章后面的“多行编辑”部分介绍。

#### 使用 Navigator 安装和启动 Jupyter Qt 控制台

有两种方法可以使用 Anaconda Navigator 安装 Jupyter Qt 控制台。如果第一种方法遇到问题，请尝试第二种。

最简单的方法是使用“主页”选项卡上的 Qt Console 磁贴。首先，通过选择“主页”选项卡顶部附近的 **Applications on** 下拉菜单来激活环境（图 3-2）。在本例中，我们使用的是上一章创建的 *my_first_env*。接下来，点击 Qt Console 应用磁贴上的 **Install** 按钮。您可能需要向下滚动“主页”选项卡才能找到该磁贴。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_101_0.png)

图 3-2：Anaconda Navigator 主页选项卡，显示活动环境（my_first_env）和 Qt Console 磁贴

> **注意**

请忽略名为 jupyter console 的包。此版本的控制台纯粹基于终端，不涉及用于图形的 Qt。

片刻之后，Install 按钮应变为 Launch 按钮。点击此按钮即可启动控制台。请注意，尽管“主页”选项卡上的磁贴带有 IPython (IP[y]) 图标，但控制台窗口名称是 Qt Console。

如果由于某种原因您在“主页”选项卡上看不到安装磁贴，请点击 **Environments** 选项卡，将视图切换为 **Not installed**，在 **Search Packages** 框中搜索 **qtconsole**，然后点击列表中 **qtconsole** 旁边的按钮（图 3-3）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_102_0.png)

图 3-3：通过 Environments 选项卡安装 Jupyter Qt 控制台

接下来，点击屏幕底部的 **Apply** 按钮，然后在弹出的窗口中点击 **Apply**。现在您应该能在“主页”选项卡上看到 Qt Console 磁贴（图 3-3）。如果没有，请尝试点击“主页”选项卡右上角的 **Refresh** 按钮。

通过在每个环境中安装 Qt 控制台，您将能够在该环境中导入和使用其他包。

#### 使用 CLI 安装和启动 Jupyter Qt 控制台

要使用命令行界面（CLI）而非 Anaconda Navigator 在新环境中安装 Jupyter Qt 控制台，请先打开 Anaconda Prompt（Windows 系统）或终端（macOS 和 Linux 系统）并激活 conda 环境。让我们为上一章创建的 *my_first_env* 执行此操作：

```
conda activate my_first_env
```

接下来，使用 conda 安装控制台：

```
conda install qtconsole
```

请注意要安装的包列表中包含 PyQt。此库允许在与代码相同的窗口中使用图形，这也解释了 Jupyter Qt 控制台中“Qt”的由来。在提示时输入 y 以完成安装。

要启动程序，请输入：

```
jupyter qtconsole
```

如果控制台没有自动出现，请检查您的任务栏。之后，如果您想更新应用程序，请输入以下命令：

```
conda update qtconsole
```

> **注意**

*如果您同时打开了 Navigator 和 Anaconda Prompt（或终端），并在两者之间进行操作，那么在使用 conda 安装或移除包之后，您需要点击 Navigator 主屏幕上的 Refresh 按钮。这将更新 Navigator 应用磁贴上的 Install 和 Launch 按钮至正确状态。*

#### Qt 控制台控件

Qt 控制台是*交互式*的，这意味着它的行为类似于电子计算器。您输入的任何指令都会立即执行。实际上，您可以将控制台用作计算器：

```
In [1]: 5 * 2 + (10 / 2)
Out[1]: 15.0
```

请注意控制台如何区分输入和输出，并包含行号。虽然在黑白书籍中您可能看不到，但 Qt 控制台还使用不同的颜色来区分关键字、注释、错误信息等。这种称为*语法高亮*的颜色编码有助于您直观地对代码进行分类。

您还可以选择浅色或深色背景。实际上，现在正是尝试一些屏幕配置选项的好时机，看看您最喜欢哪一种。

#### 选择语法样式

在 Jupyter Qt 控制台窗口顶部，点击 **View ▸ Syntax Style**。您将看到大约 36 种样式类型的列表，包括流行的 `emacs`、`vim` 和 `vs` 样式。选择一种，然后输入图 3-4 中的代码，这将让您看到该主题的一些颜色选择。除非另有说明，本书使用 `default` 语法样式。

要比较样式，请使用 **File ▸ New Tab with New kernel** 打开新标签页。然后使用 **Window ▸ Rename Current Tab** 为当前显示的样式命名（例如图 3-4 中的“Monokai”）。您可以将代码从一个标签页复制到另一个标签页，以查看高亮显示的变化。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_105_0.png)

图 3-4：Monokai 语法样式

如果您从命令行启动 Jupyter Qt 控制台，可以同时指定样式。例如，要选择 Monokai，请输入以下命令：

```
jupyter qtconsole --style monokai
```

当然，无需指定默认样式。
甚至可以配置控制台并设置您自己的样式（请参阅 https://qtconsole.readthedocs.io/_/downloads/en/stable/pdf/ 中的“颜色和高亮”和“字体”部分）。

#### 使用键盘快捷键

Jupyter Qt 控制台支持键盘快捷键，或称*键绑定*，包括熟悉的 CTRL-C 和 CTRL-V 用于复制和粘贴，

#### 使用标签页与内核

Jupyter Qt 控制台支持多标签页，你可以通过**文件**菜单打开新标签页。打开时必须选择一个内核选项，即执行代码的活动“计算引擎”。共有三种选择：

- **使用新内核的新标签页** 打开一个带有新 IPython 内核的新标签页。
- **使用相同内核的新标签页** 创建一个父内核的子内核，该父内核加载在特定标签页上。在父标签页上初始化的对象将在两个标签页中都可访问。
- **使用现有内核的新标签页** 打开一个新标签页，并允许你从 IPython 以外的内核中进行选择。

#### 打印与保存

如果你是那种喜欢将程序打印到纸上并用红笔编辑的“老派”人士，你会喜欢**文件 ▸ 打印**命令，它将生成控制台中代码的硬拷贝。

你可以使用**文件 ▸ 保存为 HTML/XHTML** 将 Qt 控制台会话保存为 HTML 或 XHTML 文件。如果你有任何内联图形或图像，可以选择将它们写入外部 PNG 文件。PNG 图像可以保存在外部文件夹中，也可以内联以创建更大但更便于携带的文件。在 Windows 中，名为 *ipython_files* 的外部文件夹存储在 HTML 文件位置下方。

使用 XHTML 选项时，你的图形将内联为 SVG 文件。要将内联图形的格式从默认的 PNG 格式切换为 SVG，请参阅 https://qtconsole.readthedocs.io/ 上的“保存与打印”。

尽管 Qt 控制台旨在用于交互式工作，但你可以从保存的 HTML/XHTML 文件或外部文本编辑器中复制代码到控制台再次运行。不过，你需要删除任何输出行，并且会丢失行号格式（比较图 3-5 和图 3-1）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_109_0.png)

图 3-5：从 HTML 文件复制并在新的 Qt 控制台会话中再次运行的代码

你也可以使用 `%load` 魔术命令，将任何脚本（如文本文件或现有的 Python 文件）的内容粘贴为 Qt 控制台中的下一个输入。然后你可以编辑它或直接执行。

> **注意**
>
> *魔术命令是普通 Python 代码之上添加的特殊 IPython 增强功能，旨在简化加载文件等常见任务。Qt 控制台中使用的行魔术命令以百分号（%）为前缀。*

要查看 `%load` 命令的工作原理，请为你的平台打开文本编辑器并输入以下内容：

```
print()
print("This is just a test.")
```

`print()` 函数是一个内置的 Python 例程（小程序），用于将输出打印到屏幕。我们将在第 11 章更详细地讨论函数。

将其保存为 *test.py* 或 *test.txt*。在 Qt 控制台中，输入 `%load` 加上文件路径，如图 3-6 中的示例。按 ENTER 加载文件，再次按 ENTER 执行代码。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_110_0.png)

图 3-6：使用 %load 魔术命令从文本文件加载并执行代码

`%load` 命令也可以从其他来源（如 URL）加载代码。

表 3-2 列出了一些常用的魔术命令子集。你可以在 https://ipython.readthedocs.io/en/stable/interactive/magics.xhtml 上阅读更多关于它们的信息。

正如你从这个例子中看到的，编写 Python 程序不需要花哨的工具；一个简单的记事本应用程序就足够了。但你可以做得更好。专用于编程的文本编辑器，如 Emacs、Vim、IDLE、Notepad++、Sublime Text 等，具有内置功能，可以帮助你更高效地编写代码。我们将在下一章介绍 Spyder 的文本编辑器。

**表 3-2：** 常用行魔术命令

| 命令 | 描述 |
| :--- | :--- |
| %cd | 更改当前工作目录 |
| %cls (或 %clear) | 清屏 |
| %conda | 在当前内核中运行 conda 包管理器 |
| %load | 将代码加载到当前前端 |
| %lsmagic | 列出当前可用的魔术函数（按 ESC 退出） |
| %matplotlib qt | 在交互式 Qt 窗口中显示 Matplotlib 图，而非内联显示 |
| %pprint | 切换美化打印开/关 |
| %precision | 设置美化打印的浮点精度 |
| %pwd | 返回当前工作目录路径 |
| %quickref | 显示魔术函数的参考材料（按 ESC 退出） |
| %reset | 从会话内存中移除所有变量 |
| %timeit | 计时 Python 语句或表达式的执行时间 |
| %MAGIC? | 在魔术命令后添加“?”会显示其文档字符串 |

#### 多行编辑

*多行编辑* 是一个有用的功能，终端不支持，但 Qt 控制台支持。它允许你使用 CTRL-ENTER 代替 ENTER 来输入多行代码而不立即执行。

> **注意**
>
> 本书使用 Windows 约定。macOS 用户在使用键盘快捷键时，应将 CONTROL 键替换为 COMMAND 键，将 ALT 键替换为 OPTION 键。

如果你仔细观察图 3-1 中的代码，你会注意到第 4 行看起来很奇怪。第二行没有编号；相反，它前面是三个点：

```
In [4]: chart = sns.FacetGrid(tips, row='day', ...
    ...: chart.map(sns.kdeplot, 'tip');
```

因为我在输入第 4 行后按了 CTRL-ENTER，所以该行没有执行。结果，我能够在绘制图表之前完全定义它。如果我独立输入并执行每一行，我将得到图 3-7 中所示的不可接受的结果。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_113_0.png)

图 3-7：单独执行每一行会导致图表在没有数据的情况下绘制

此外，在多行块中的任何位置，你都可以使用 SHIFT-ENTER 强制执行（无需等到最后一行）。

多行编辑是一个便捷的功能，它使 Jupyter Qt 控制台区别于更基础的解释器。它非常适合简短的代码片段，但随着你的程序变长，你会希望使用真正的文本编辑器所带来的效率和持久性。

### 总结

Jupyter Qt 控制台是一个轻量级应用程序，用于编写代码片段、快速探索数据集和测试想法，以及完成编码教程。对于编写大型持久程序，你会希望使用其他编码工具，如 Jupyter Notebook、JupyterLab 或 Spyder。

# 4
## 使用 SPYDER 进行严肃的脚本编写

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_115_0.png)

*科学 Python 开发 IDE (Spyder)* 是一个开源的交互式开发环境，由科学家*为*科学家设计。它将众多专业工具（如文本编辑器、调试器、性能分析器、代码检查器和控制台）集成到一个全面的软件开发工具中。

Spyder 专为繁重工作而构建，因此与上一章介绍的 Jupyter Qt 控制台相比，它具有更大的系统占用空间和更复杂的界面（图 4-1）。但这并不意味着你不能将 Spyder 用于小型任务。它既包含用于执行临时代码的控制台，也包含用于编写任何大小、易于编辑的持久脚本的文本编辑器。我们将在本书的第二部分使用 Spyder，该部分提供了 Python 编程入门，以防你需要学习 Python 或复习某些概念。

#### 使用 Anaconda Navigator 安装和启动 Spyder

Spyder 已预装在你的 *base* 环境中。要使用 Anaconda Navigator 将其安装到其他环境，首先需通过选择 **Home** 选项卡顶部附近的 **Applications on** 下拉菜单中的环境名称来激活该环境（图 4-2）。在本示例中，我们使用的是第 2 章创建的 *my_first_env*。接下来，点击 Spyder 应用磁贴上的 **Install** 按钮进行安装。你可能需要向下滚动 Home 选项卡才能找到该磁贴。

几分钟后，Install 按钮应变为 Launch 按钮。点击它即可启动 Spyder。请记住，如果你想安装特定版本的 Spyder，请点击磁贴右上角的齿轮图标以查看可用版本号列表。

有关安装 Spyder 的更多信息，请参阅安装指南：https://docs.spyder-ide.org/current/installation.xhtml

#### 使用命令行界面安装和启动 Spyder

Spyder 已预装在你的 *base* 环境中。要使用 conda 将其安装到新环境，首先打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 和 Linux 中），然后激活 conda 环境。我们通过输入以下命令为 *my_first_env* 执行此操作：

```
conda activate my_first_env
```

接下来，使用 conda 安装 spyder：

```
conda install spyder
```

要安装特定版本，例如 5.0.3，请输入：

```
conda install spyder=5.0.3
```

要从命令行启动 Spyder，请输入：

```
spyder
```

有关安装 Spyder 的更多信息，请参阅安装指南：https://docs.spyder-ide.org/current/installation.xhtml

#### 从开始菜单启动 Spyder

在大多数平台上，官方文档建议从 Anaconda Navigator 启动 Spyder。然而，在 Windows 中，推荐的方法是从开始菜单启动 Spyder（图 4-3）。

在那里，你应该能在 *Anaconda3* 文件夹下看到所有 Spyder 安装及其所在环境的列表。

#### 配置 Spyder 界面

图 4-4 展示了带有主要窗格和工具栏标签的 Spyder 界面。请注意，为了便于本次讲解并在黑白书籍中更清晰地显示，我已将其外观从“出厂设置”视图进行了更改。不要被所有的控件和窗格吓到。Spyder 可以像你希望的那样简单或复杂。

为了让你更容易跟随操作，让我们将你的屏幕配置得更接近图 4-4 所示。首先，在首选项窗口中设置语法高亮主题，方法是：在 Windows 和 Linux 中点击顶部工具栏的 **Tools ▸ Preferences**；在 macOS 中点击 **Python/Spyder ▸ Preferences**；或者点击屏幕顶部主工具栏附近的扳手图标（图 4-4）。

找到 Syntax highlighting theme 菜单，选择 **Spyder** 选项，然后点击 **Ok**。这会将背景设置为白色（如果你的眼睛敏感，请使用 **Spyder Dark**）。请注意，你有许多代码高亮颜色可供选择，就像上一章中的 Jupyter Qt 控制台一样。

现在，让我们将文件资源管理器窗格移动到屏幕左侧。从界面顶部的工具栏，点击 **View ▸ Unlock panes and toolbars**。这允许你像移动桌面上的窗口一样拖动它们。在右上角的窗格中，找到标有 **Files** 的灰色选项卡并点击它。右上角窗格现在应显示一个文件资源管理器窗口。抓住它的顶部并将其拖动到界面的左侧，如图 4-4 所示。你可以抓住窗格的边缘来调整其大小。

从顶部工具栏，点击 **Run ▸ Run profiler**，然后点击 **Source ▸ Run code analysis**。这些应自动作为选项卡出现在右上角窗格中，如图 4-4 所示。使用分析器，你可以测量代码的运行时间，而代码分析则检查样式违规和潜在错误。

要保存此或任何布局，在顶部工具栏选择 **View ▸ Window layouts ▸ Save current layout** 并为布局指定一个唯一的名称。这将成为你启动 Spyder 时的默认布局。要选择另一个布局，请在 **View ▸ Window layouts** 下查找。

如你所见，Spyder 具有高度可配置性。你可以通过将窗格拖出 Spyder 来取消停靠它们。你可以分别使用 **View ▸ Panes** 和 **View ▸ Toolbars** 来打开和关闭窗格和工具栏。随着时间的推移，你的界面将不断演变并变得独一无二。只需记住保存该窗口布局！

在接下来的部分中，我们将探讨如何在不同环境中使用 Spyder、设置 Spyder 项目以及使用 Spyder 的窗格和工具栏。其他有用的参考资料包括 Spyder 主页 (https://www.spyder-ide.org/)、文档 (http://docs.spyder-ide.org/current/index.xhtml) 和常见问题解答 (https://docs.spyder-ide.org/5/faq.xhtml)。

#### 在环境和包中使用 Spyder

Spyder 是一个与其他包一样的包，必须安装在 *某个* conda 环境中。这意味着，如果你尝试导入和使用一个与 Spyder 不在同一环境中的包，将会出错。为了解决这个问题，让我们看看简单但资源消耗大的 *朴素方法* 和更轻量但更复杂的 *模块化方法*。

##### 朴素方法

在环境中使用 Spyder 的最简单解决方案是将 Spyder 直接安装到每个 conda 环境中，并从那里运行它，正如我们在前面的安装示例中所做的那样。这适用于所有 Spyder 版本，并且在 IDE 安装后应该不需要额外配置。不幸的是，这会导致需要管理多个安装，并且不如其他替代方案灵活或可配置。

例如，假设你在一月份开始一个新项目并创建了一个新环境，并在该环境中安装了当前版本的 Spyder。六个月后，在七月份，你开始另一个项目并在该项目的新环境中加载 Spyder。这个版本的 Spyder 可能比你一月份安装的版本更新。此时，你的 `pkgs` 文件夹中有两个独立的 Spyder 安装占用空间。如果你不需要保留旧版本，一个选项是在你的环境中运行 `conda update spyder`，将它们全部更新到当前版本，然后运行 `conda clean -all` 来删除任何未链接到环境的版本。

如果你不打算经常使用 Spyder，或者不会同时处理很多项目，或者你的系统资源不是非常紧张，你可能会发现朴素方法是一个合适的解决方案。它当然符合 *科学第一，编程第二* 的理念。否则，请查看下一节中的模块化方法。

##### 模块化方法

处理现有环境的另一种方法是在一个位置安装 Spyder，然后更改其默认的 Python 解释器。解释器是位于每个 conda 环境文件夹中的 `python.exe` 文件。根据你的系统，你可能会看到它被称为 `python.exe`、`pythonw.exe`、`python` 或 `pythonw`。

使用模块化方法，你只需安装一次 Spyder 并将其放在一个专用环境中（我们称之为 `spyder_env`）。这样，你可以将其与其他包分开更新并避免冲突。你可以执行 Spyder 的最小安装，或包含所有可选依赖项以实现完整功能的完整安装。

让我们使用命令行来创建专用环境并执行完整安装，添加 NumPy、pandas 等包：

```
conda create -n spyder_env spyder numpy scipy pandas matplotlib sympy cython
```

从现在开始，你将从这个专用环境启动 Spyder。

为了允许 *spyder_env* 中的 Spyder 包导入和使用另一个环境中的包，你必须使用 Navigator 或 conda 将轻量级的 *spyder_kernels* 包安装到另一个环境中。例如，我们在第 2 章创建的 *my_second_env* 中没有安装 Spyder。要在那里使用 Spyder，请激活该环境并运行如下安装命令：

```
conda activate my_second_env
conda install spyder_kernels
```

现在，你可以将运行在 *spyder_env* 中的 Spyder 应用程序指向 *my_second_env* 中的解释器，这样它就能找到并使用安装在 *my_second_env* 中的包。

要更改 Spyder 中的 Python 解释器，请单击 **Status** 栏中的当前环境名称（参见图 4-4），然后选择 **Change default environment in Preferences**（你也可以使用主工具栏中的“扳手”图标）。在“Preferences”对话框中，选择 **Python interpreter**，然后单击 **Use the following Python interpreter** 旁边的单选按钮（图 4-5）。从下拉列表中选择环境，或使用文本框（或文本框右侧的“Select file”图标）提供你想要使用的 Python 解释器的路径。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_124_0.png)

图 4-5：使用 Preferences 对话框更改 Python 解释器

单击 **OK** 以更改解释器，然后单击顶部工具栏上的 **Consoles ▸ Restart kernel** 以使更改生效。状态栏上的环境名称应从 *spyder_env* 更改为 *my_second_env*（图 4-6）。现在，无论 Spyder 包位于何处，Spyder 都可以找到并导入所选环境中的包。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_124_1.png)

图 4-6：Spyder 状态栏显示 Python 解释器的源环境名称

请注意，如果你将解释器更改为未安装 Spyder 或 spyder-kernels 包的环境，当你尝试重启控制台时，你会在控制台中收到一条错误消息。同样，如果你尝试启动一个新的控制台，你会收到如图 4-7 所示的提示信息。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_125_0.png)

图 4-7：在没有 spyder-kernels 包的环境中启动新控制台会产生有用的错误消息。

可以想象，使用多环境的模块化方法可能会变得繁琐，你可能会忘记自己正在哪个环境中工作。Spyder 的某些功能，如变量资源管理器，可能无法正确处理特定的数据类型。而且，如果你需要在特定项目中锁定特定版本的 Spyder，你最终可能不得不运行多个 Spyder 安装，以便其他项目使用最新版本。

有关模块化方法的更多详细信息，请参阅 Spyder 开发团队关于使用环境和包的指南：https://github.com/spyder-ide/spyder/wiki/Working-with-packages-and-environments-in-Spyder/。

#### 使用项目文件和文件夹

Spyder 允许你创建特殊的 *项目文件* 来存储你所做的一切。这些文件有助于你保持条理，并让你以后可以重新加载项目以无缝继续工作。项目通过 Spyder 顶部工具栏上的 **Projects** 菜单进行管理（打开、关闭、创建等）。

##### 在新目录中创建项目

要将新项目文件创建为新目录，请在顶部工具栏上单击 **Projects ▸ New Project**。这将打开如图 4-8 所示的“Create New Project”对话框。将新项目命名为 *my_spyder_proj*，选择磁盘位置，然后单击 **Create**。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_126_0.png)

*图 4-8：Create New Project 对话框*

这将创建如图 4-9 所示的目录结构。除了显示的文件夹外，Spyder 还会创建八个文件来帮助管理你的项目。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_126_1.png)

*图 4-9：使用 Spyder 创建新项目后的初始目录结构*

为了保持项目井然有序，你可以向 *my_spyder_proj* 添加额外的文件夹。理想情况下，这些文件夹应使用清晰简洁的标准化名称，以便你可以轻松地在项目之间工作并与他人共享。我们现在就以此为例。如果你已经有自己的系统，请随意使用。

在 Spyder 的“File Explorer”窗格中，右键单击 *my_spyder_proj*，然后从弹出菜单中选择 **New ▸ Folder**。在现有的 *.spyproject* 文件夹下方添加如下所示的文件夹，如图 4-10 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_127_0.png)

图 4-10：在“File Explorer”窗格中显示的新项目文件夹

在所示的命名格式中，*code* 用于你的 Python 代码；*data* 用于数据文件，如 Excel 电子表格、*.csv* 文件、图像等；*documents* 用于文本文档，如报告；*output* 用于你的代码生成的图表和表格等内容；*misc* 用于其他所有内容。

为了使你的项目真正自包含，我建议将你的 conda 环境及其 Python 包列表包含在项目文件夹中。为此，请在现有目录中创建 Spyder 项目，如下一节所述。

##### 在现有目录中创建项目

有时你会希望在 *现有* 目录中创建你的 Spyder 项目。一个很好的例子是，当你希望将 conda 环境包含在项目中时，这样这个重要的文件夹就可以与其他项目文件捆绑在一起，使你能够轻松地共享或归档项目。

当存储在 Spyder 项目中时，环境文件夹应命名为类似 *env* 或 *conda_env* 的名称。如果你处理多个项目，你可能需要附加一个项目名称——如果名称较长则缩写——例如 *env_PROJ_NAME*。这样，当你从 Windows **Start** 菜单启动时，你就可以识别正确的 Spyder 安装。请记住，在默认 *pkgs* 文件夹之外创建环境有一些小缺点，因此在确定之前，你可能需要回顾第 37 页的“指定环境位置”。

要将 conda 环境文件夹包含在你的 Spyder 项目中，我们将使用命令行同时创建项目和环境文件夹。让我们将项目文件夹命名为 *spyder_proj_w_env*，并使用 conda 同时创建这两个文件夹。在此示例中，我将其放在 Windows 中的 *C:\Users\hanna\* 文件夹下，但你可以将其放在任何你想要的位置。

> **注意**

*后续说明遵循本章前面“在 Spyder 中使用环境和包”中描述的简单方法：如果你使用模块化方法，你只需要在项目的 conda 环境中安装 spyder-kernels 包。之后，从其专用环境启动 Spyder，然后将其 Python 解释器更改为你的项目 conda 环境。*

首先，如果 Spyder 当前正在运行，请使用顶部工具栏上的 **File ▸ Quit** 退出它。接下来，打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 和 Linux 中），然后输入以下内容：

```
conda create -p C:\Users\hanna\spyder_proj_w_env\conda_env python=3.9 spyder=5.0.3
```

记住，-p 是 --prefix 的缩写，它允许你包含目录路径。我们还同时安装了 Python 和 Spyder，并按建议指定了版本号。这代表了 Spyder 的最小安装。要安装所有可选的 Spyder 依赖项以获得完整功能，你可以在上一个命令中的 Spyder 后面附加这些包名称（为简洁起见，我省略了版本号）：

```
numpy scipy pandas matplotlib sympy cython
```

现在，通过输入以下两行命令（将路径替换为你的环境路径）来激活新环境并启动 Spyder：

```
conda activate C:\Users\hanna\spyder_proj_w_env\conda_env
spyder
```

此时，你可以通过从 Spyder 的顶部工具栏选择 **Projects** ▸ **New Project** 来创建一个新项目。只是这一次，选择 **Existing directory**，将项目名称留空，并将位置设置为新项目文件夹 *spyder_proj_w_env* 的路径，如图 4-11 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_129_0.png)

图 4-11：使用现有目录创建新的 Spyder 项目

现在，你可以像上一节那样，为代码、数据等添加额外的文件夹。此时，你将拥有一个自包含的项目（图4-12）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_130_0.png)

图4-12：带有嵌入式conda环境（conda_env文件夹）的新Spyder项目

同样，你可以使用任何你喜欢的文件组织系统，但我强烈建议不要将所有内容直接丢入项目文件夹。这会造成混乱，尤其是在大型项目中。

##### 使用项目窗格

在处理项目文件夹时，你有几种选择。图4-10来自Spyder的文件资源管理器窗格。如果你更希望在使用Spyder时只看到项目文件夹，可以通过点击顶部工具栏的**视图 ▸ 窗格 ▸ 项目**来打开项目窗格。要关闭文件资源管理器窗格，请使用该窗格右上角的“汉堡”图标，或通过顶部工具栏的**视图 ▸ 窗格**，然后取消选中该窗格。

> **注意**

*你也可以在Spyder中通过操作系统的文件资源管理器查看项目文件夹。在项目或文件资源管理器窗格中，右键点击项目文件夹，然后选择**在文件夹中显示**。*

#### 帮助窗格

Spyder的帮助窗格对初学者和经验丰富的程序员都很有用。要激活它，请点击图4-4中右上窗格底部的**帮助**选项卡。

首次启动Spyder时，你会在帮助窗格中看到一条消息，要求你阅读一个简短的入门教程（图4-13）。我强烈推荐你阅读，但如果你想稍后阅读，可以使用顶部工具栏的帮助菜单。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_131_0.png)

图4-13：初始启动时的帮助窗格

除了入门导览，工具栏的帮助菜单还提供了更长的Spyder教程，该教程显示在帮助窗格中（图4-14）。你还可以观看视频、访问Spyder和IPython文档、查看键盘快捷键摘要等。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_132_0.png)

图4-14：帮助菜单和显示在帮助窗格中的Spyder教程

如果你在编码时打开帮助窗格，它可以查找、渲染并显示任何具有*文档字符串*（描述性文本摘要）的对象的文档，包括模块、类、函数和方法。这让你可以直接在Spyder中访问文档，而无需中断工作流程去别处查找。

帮助窗格顶部的源菜单允许你在编辑器和IPython控制台之间进行选择（图4-15）。手动点击一个对象，例如图4-15中的`print()`函数，然后按CTRL-I（macOS中为CMD-I）将显示该项目的信息。你也可以通过在窗格顶部的**对象**文本框中手动输入对象名称（例如“print”）来获取帮助。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_133_0.png)

图4-15：在编辑器中使用的print()函数的帮助输出，在Windows中使用CTRL-I调用

要为编辑器和控制台启用自动帮助，请首先点击主工具栏上的扳手图标（见图4-4），然后选择**帮助**，并在自动连接下点击编辑器和IPython控制台的单选按钮。然后，可以使用帮助窗格顶部的“锁”图标来开启或关闭此功能。开启后，只需在函数或方法名称后输入一个左括号字符(（），就会显示其相关的帮助文档。

你也可以通过将鼠标悬停在编辑器中的对象上来访问摘要帮助。点击悬停弹出窗口将在帮助窗格中打开完整文档。只需确保源菜单设置为“编辑器”即可。

最后，帮助窗格右上角的“汉堡”图标允许你切换显示模式中的功能，例如富文本或纯文本、停靠和取消停靠窗格、关闭窗口等。

#### IPython控制台

IPython控制台位于图4-4的右下窗格，代表与Python的直接连接，允许你交互式地运行代码。我们在第3章中回顾了它的大部分功能，因此这里不再重复。

使用Spyder，你可以打开多个控制台、重启内核、清除命名空间、查看历史记录、取消停靠窗口以及执行类似任务。你可以通过点击IPython控制台窗格顶部的命名选项卡、使用窗格右上角的“汉堡”图标，或点击顶部工具栏的**控制台**来选择部分或所有这些选项。你还可以获得与增强型Spyder调试器和变量资源管理器的完整GUI集成，我们将在后续章节中介绍。

##### 使用控制台进行输出和绘图

当你使用Spyder的文本编辑器时，任何基于文本的输出都将出现在控制台中。同样，任何基于Matplotlib的图形将显示在控制台中（如你在第3章所见）或Spyder的绘图窗格中。绘图窗格是默认位置，但你可以通过打开**绘图**窗格，点击右上角的“汉堡”图标，然后取消选中**静音内联绘图**来强制图形显示在控制台*内部*。你也可以通过选择**工具 ▸ 首选项 ▸ IPython控制台 ▸ 图形**，然后从图形后端菜单中选择来控制图形显示（图4-16）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_135_0.png)

如果你想保存交互式会话的记录，在控制台中显示图形是一个不错的选择。但是，如果你需要与图形进行交互，例如缩放、配置子图、操作文件以及使用不同格式保存它们，你将需要在新窗口中打开它。你可以通过在程序顶部的导入语句之后添加魔术命令`%matplotlib qt`来实现这一点。

> **注意**

*某些类型的图形无法在Spyder中显示，而是会在浏览器或外部原生窗口中打开。这些包括基于Web的图形以及Turtle和TKinter窗口。*

##### 将内核与控制台一起使用

Python内核是执行代码的计算引擎。你有几种在控制台中使用内核的选项，包括启动新内核和中断正在运行的内核。这些可以通过顶部工具栏的控制台、命名的控制台选项卡或IPython控制台窗格上的“汉堡”图标来访问。

你还可以通过控制台菜单连接到外部本地和远程内核（包括由Jupyter Notebook或Qt控制台管理的内核）。要了解更多信息，请参阅 https://docs.spyder-ide.org/5/panes/ipythonconsole.xhtml。

##### 清除命名空间

Python内核会跟踪你在编码时使用的对象，如变量和函数。在任何给定时间在控制台中定义的这组对象称为*命名空间*。为了防止命名空间变得杂乱，Spyder允许你随时清除它。

让我们看一个例子。图4-17的左窗格是文本编辑器，右窗格是控制台。你可以使用两者来编写代码。在编辑器中，我设置了x = 5，然后按F5运行程序。因为我没有包含`print()`函数，所以似乎什么也没发生，但在内部，Python已经将变量x赋值为5。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_136_0.png)

现在我决定停下来，在控制台中测试一个编码想法。我想使用x值为10，但我忘记输入了。相反，我立即将x乘以10，得到输出50（图4-17）。通常，这会引发错误，因为我还没有命名x，但因为我在编辑器中（在我认为是一个单独的程序中）之前做过这个操作，x已经在命名空间中了。从我的角度来看，这个结果是出乎意料的。

在这样一个小片段中调试很容易，但想象一下你正在处理更长、更复杂的程序。单个x变量的出现可能隐藏在200行代码中。即使是小程序，一个常见的错误是运行程序，删除一些重要的东西，然后没有注意到错误，因为程序运行正确，而被删除的对象驻留在内存中。

这些持久对象很容易被遗忘，并且可能来自许多来源，包括先前执行的代码、控制台中的交互工作或库的便捷导入（Spyder可能会自动执行一些便捷导入）。要删除这些对象并清除命名空间而无需重启内核，你可以点击顶部工具栏控制台菜单下的**删除所有变量**，或控制台窗格控制台选项卡下的**删除所有变量**。你也可以通过在控制台中输入以下内容来删除所有变量：

```
%reset
```

如果你想查看会话全局命名空间中定义的对象，请使用：

```
dir()
```

请注意，即使删除了所有变量，大约十几个内置对象仍将保留。命名空间永远不会完全为空。

作为一条规则，每当你完成一个程序的编码时，你应该通过首先删除所有变量或启动新内核来检查它是否独立运行。

#### 历史记录窗格

历史记录窗格（图4-4）包含你在控制台中运行的所有命令和代码的时间戳记录。你可以使用此日志来回溯你的步骤并重现你的工作。然而，它不会显示输出或消息，并且如果你在编辑器窗格中运行程序，它只会显示文件已*运行*，而不会显示执行了哪些命令。无论你打开多少个控制台，都只有一个历史记录窗格。所有来自不同控制台的命令将按执行顺序列出，不会标明来源控制台。

你可以从历史记录窗格中复制命令，并将其粘贴到控制台和编辑器中。目前，窗格中只能显示1000行历史记录，并且无法清除历史记录。命令列表存储在用户主文件夹（例如Windows上的*C:/Users/<username>*，macOS上的*/Users/<username>*，GNU/Linux上的*/home/<username>*）中*.spyder-py3*目录下的*history.py*文件中。

## **特殊控制台**

除了IPython控制台，Spyder还支持几种*特殊控制台*，你可以从顶部工具栏的“控制台”菜单或通过IPython控制台窗格上的“汉堡”图标启动它们。例如，Cython控制台允许你使用Cython（Python语言的超集）来加速你的代码并直接从Python调用C函数。SymPy控制台支持创建和显示符号数学表达式。你也可以通过**首选项 ▸ IPython控制台 ▸ 高级设置 ▸ 使用符号数学**来激活符号数学功能，前提是你已安装SymPy包。有关更多信息，请点击顶部工具栏的**帮助 ▸ Spyder教程**。

## **编辑器窗格**

文本编辑器（图4-4）是Spyder的核心和灵魂。控制台基本上是一个“草稿本”，用于临时的、交互式的脚本编写，几乎没有持久性；而Spyder的编辑器窗格允许你创建可以保存并稍后运行（或编辑）的程序。你可以将其视为一个具有编码友好功能的文字处理器，例如语法高亮、实时代码和样式分析、按需补全、常用键盘快捷键、水平和垂直分割等。

## **使用编辑器编写程序**

要试用编辑器，请使用命令行或Navigator激活你在本章前面“在现有目录中创建项目”部分创建的*spyder_proj_w_env*环境。要在IDE中尝试绘图，请使用Navigator或命令行在活动环境中安装NumPy和Matplotlib包。在命令行中，这看起来像这样：

```
conda install matplotlib numpy -y
```

-y（--yes的缩写）只是在执行时确认安装命令，这样你就不必在过程中手动确认。我展示这个是为了方便，但手动确认安装和卸载总是更安全。这给了你另一个机会来确认正确的环境已激活，并且conda不会因为某些依赖关系而不得不降级现有包。

接下来，从同一环境启动Spyder，可以使用Windows开始菜单（确保选择带有正确环境名称的图标）、Anaconda Navigator或命令行。现在你已准备好使用编辑器编写你的第一个程序。

为了评估Spyder的绘图能力，让我们使用Matplotlib画廊（https://matplotlib.org/stable/gallery/index.xhtml）中的“茎图”示例。通过点击顶部工具栏的**文件 ▸ 新建文件**或使用CTRL-N来开始一个新文件。你会在编辑器窗格中看到一个新的“未命名”标签页。

删除编辑器窗格中的样板文本，并输入以下代码。与控制台不同，按ENTER键添加新行是可以的。在脚本模式下，你的代码稍后使用特殊命令执行。如果你是完全初学者，不用担心代码细节；现在，专注于编辑器窗格的工作原理：

```
"""Stem plot example from matplotlib gallery"""

import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0.1, 2 * np.pi, 41)

y = np.exp(np.sin(x))

plt.stem(x, y)

print("\nThis is a stem plot.")
```

虽然现在就可以运行这段代码，但让我们先使用顶部工具栏的**文件 ▸ 另存为**保存它。将文件命名为*stem_plot.py*，并将其保存在你的Spyder项目的*code*文件夹中。

> **注意**

*文本编辑器支持许多键盘快捷键。要查看列表，请在顶部工具栏点击**帮助 ▸ 快捷键摘要**。要搜索特定的快捷键，请点击**工具 ▸ 首选项 ▸ 键盘快捷键**，同样在顶部工具栏。*

要执行代码，你有几个选择。你可以使用运行工具栏左侧的“播放”箭头（图4-4），在编辑器窗格内点击并按CTRL-ENTER，或者在编辑器窗格内按F5（或FN-F5，取决于你的键盘）。

如果这是你第一次在Spyder中运行程序，你将被要求选择一个运行配置（图4-18）。选择默认选项，**在当前控制台中执行**。我们将在本章后面的“设置运行配置”中讨论这意味着什么。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_141_0.png)

图4-18：运行设置对话框

你现在应该看到图4-19所示的结果。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_142_0.png)

图4-19：执行stem_plot.py程序后的Spyder界面

图4-19中需要注意的一点是，文本输出“This is a stem plot”出现在控制台窗口中。与在控制台中编程相比，这是一个更整洁的结果，在控制台中，你的代码以及任何输出——包括错误消息——都显示在同一个窗口中。

在编辑器中运行程序后，它就被控制台“知道”了。这意味着它会记住命名的变量和定义的函数等内容。要查看示例，请在IPython控制台中输入以下内容，然后按ENTER：

```
plt.stem(x, y)
```

这应该会重新生成图4-19中的茎图。

在开发和调试复杂程序以及探索不想多次加载的大型数据集时，这种行为非常有用。正如本章前面“清除命名空间”中所讨论的，它也可能导致意外结果。

现在，让我们看看另一种显示绘图的方法。在编辑器窗格中，在导入语句下方添加`%matplotlib qt`魔术命令，如下所示：

```
"""Stem plot example from matplotlib gallery"""

import matplotlib.pyplot as plt
import numpy as np
%matplotlib qt
--snip--
```

将文件保存为`stem_plot.py`，然后使用CTRL-ENTER运行程序。在这种情况下，绘图会显示在一个外部窗口中（如果没有弹出，请检查你的任务栏图标）。这个Qt窗口有一个工具栏，提供了比内联显示更多的选项（图4-20）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_143_0.png)

现在是重新审视全局命名空间的好时机。关闭Qt窗口。现在，从文件中删除`%matplotlib qt`魔术命令，并通过按CTRL-S保存文件。无论你是从编辑器重新运行文件，还是像之前那样在控制台中使用plt.stem(x, y)，Qt窗口都会再次弹出。即使你从文件中删除了它，旧的命令仍然持久存在于内存中。

要恢复内联绘图，请重启内核或运行魔术命令%matplotlib inline，可以在控制台中或通过编辑器执行。

##### 定义代码单元格

在前面的示例中，你在编辑器窗格中输入了一个完整的程序，然后运行它。你也可以一次运行一行，或者运行一组相连的行，称为“代码单元格”。

要查看示例，请创建一个新文件，但这次使用文件工具栏左侧的矩形“新建文件”图标（图4-4）。将文件命名为temperature_converter.py，并将其保存在code文件夹中。

在这个示例中，假设你总是需要将温度测量值从一种刻度转换为另一种刻度，并且为了方便，你想将几个转换方程放在一个文件中。你不想每次都运行整个程序，因为你通常只执行一次转换，例如从华氏度到摄氏度，或从摄氏度到开尔文。在这种情况下，代码单元格是一个方便的解决方案。

将以下代码输入到新文件中并保存。使用#%%将代码分成离散的单元格：

```
#%% Convert Temperature: Fahrenheit to Celsius
degrees_f = 0
degrees_c = (degrees_f - 32) * 5 / 9
print(f"{degrees_f} F = {degrees_c} C")

#%% Convert Temperature: Celsius to Fahrenheit
degrees_c = -40
degrees_f = (degrees_c * 9 / 5) + 32
print(f"{degrees_c} C = {degrees_f} F")

#%% Convert Temperature Celsius to Kelvin
degrees_c = 0
degrees_k = degrees_c + 273.15
print(f"{degrees_c} C = {degrees_k} K")
```

在分隔符右侧添加描述，不仅能记录单元格的功能，还能在**大纲**窗格中为其命名。要激活此窗格，请前往顶部工具栏，点击 **View ▸ Panes ▸ Outline**。图 4-21 展示了编辑器窗格和大纲窗格并排显示的效果。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_145_0.png)

图 4-21：temperature_converter.py 程序的编辑器窗格（左）和大纲窗格（右）

在图 4-21 的编辑器窗格中，请注意水平线如何以 `#%%` 分隔符为起点，将脚本划分为多个单元格。在大纲窗格中，单元格的描述按从上到下的顺序依次显示。点击某个描述，编辑器窗格中对应的单元格将被高亮并激活。您也可以通过在文本编辑器中点击单元格来高亮显示它。

要查看运行单元格的选项，请将光标悬停在**运行**工具栏的图标上（图 4-4）。这也会显示键盘快捷键。要运行将摄氏度转换为华氏度的中间单元格，请点击该单元格，然后按 CTRL-ENTER 或点击工具栏上的**运行当前单元格**图标。您也可以使用图标或 F9 键来运行选定的代码或单行代码。

运行选定单元格或单行代码的能力在设计和调试程序时非常有用。例如，在不重新加载所有输入数据的情况下，更改绘图参数并评估结果时也很方便。您还可以使用此功能更新程序的一部分，而无需重新运行所有代码，但请记住，控制台只会“记住”最后运行的内容。如果这变得令人困惑，您需要通过重启内核或从命名空间中移除所有变量来刷新控制台。

##### 设置运行配置

当您首次在编辑器中运行程序时，无论是使用工具栏上的 **Run ▸ Run** 还是按 F5，都会打开一个对话框，要求您选择执行文件的方法（参见图 4-18）。您将有三个选择：

- 在当前控制台中执行（默认）
- 在专用控制台中执行
- 在外部系统控制台中执行

我们接下来将更详细地介绍前两种，但对初学者的建议是使用默认选项 **Execute in current console**，然后验证已完成的代码是否独立执行。这需要在检查程序之前，通过移除所有变量或重启内核来清除命名空间。

不必担心做出决定后无法更改。您可以随时通过从顶部工具栏选择 **Run ▸ Configuration per file** 来更改运行配置。

##### 在当前控制台中执行

当文件在当前控制台中执行时，文件运行后您可以继续与控制台交互。这使您可以检查和交互执行期间创建的任何对象。这是增量编码、测试和调试的有用功能。正如您在“使用编辑器编写程序”中所看到的，它允许您从控制台调用命令和函数，而无需再次执行文件。

然而，这是有代价的。对象可能从代码执行前就持续存在于全局命名空间中（参见第 76 页的“清除命名空间”）。确保您的代码不依赖于命名空间中现有但临时对象的一种方法是在新控制台中执行文件，如下所述。

##### 在专用控制台中执行

选择 **Execute in a dedicated console** 选项意味着每次在编辑器中执行代码时都会打开一个新的 IPython 控制台。使用此选项，您可以确保没有持久的全局对象污染命名空间，例如未定义的函数、未命名的变量或未导入的包。这是一个安全的选项，但它在与代码交互方面提供了一点灵活性。它还可能生成许多需要管理的控制台选项卡。因此，如果您了解命名空间问题，**Executing in the current console** 选项是首选。

##### 自动补全文本

为了节省您的击键次数，文本编辑器和控制台都支持使用 TAB 键进行*自动补全*。例如，在编辑器中输入以下长变量名：

```
supercalifragilisticexpialidocious = 'wonderful'
```

现在，慢慢开始再次输入它，并观察会发生什么。

当您开始输入对象的名称（如命令、函数、变量、类等）时，编辑器会向您显示以这些字母开头的对象列表（图 4-22）。在控制台中，您必须按 TAB 键才能显示列表。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_148_0.png)

图 4-22：使用自动补全功能

如果名称是唯一的，或者位于列表顶部，您可以立即按 TAB 或 ENTER 键，Spyder 将填写名称的其余部分。如果有多个选择，您可以继续输入，直到只剩下您想要的名称，然后按 TAB 或 ENTER；使用箭头键选择正确的名称并按 TAB 或 ENTER；或者用鼠标双击正确的名称。您可以通过转到顶部工具栏的 **Tools ▸ Preferences ▸ Completion and Linting** 来更改需要输入的字符数以查看建议的补全列表。

自动补全是一个很棒的功能，因为它支持编写易于阅读的“Pythonic”代码。通过自动补全，您可以使用高度描述性的变量和函数名称，例如 `photoshpere_temperature_in_celsius` 或 `step_2_apply_Gaussian_blur()`，而不会导致重复性劳损。

#### 代码分析窗格

Python 有一套社区期望遵循的编写代码的准则。目标是生成其他人可以轻松上手和理解的 Pythonic 代码。我们将在第二部分稍后探讨这些准则。现在，请知道 *linters* 是审查您的代码并提供反馈的工具，指出您可能违反准则的地方。Spyder 在其代码分析窗格中使用了同类最佳的 *Pylint* linter。

代码分析将通过检测样式问题、不良实践和潜在错误来帮助您改进代码。在通过 linter 运行程序之前，您不应认为程序已完成——或准备好发布到在线帮助站点。

让我们看看这是如何工作的。使用顶部工具栏的 **Projects ▸ Open Project** 打开您之前在“在现有目录中创建项目”中创建的 *spyder_proj_w_env* 项目。然后，使用顶部工具栏的 **File ▸ Open** 在编辑器中打开 *stem_plot.py* 文件。我们之前在“使用编辑器编写程序”中创建了此文件。接下来，通过点击编辑器窗格并按 F8，或使用顶部工具栏的 **Source ▸ Run Code Analysis** 来打开代码分析窗格。您应该会得到如图 4-23 所示的结果。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_149_0.png)

图 4-23：*stem_plot.py* 程序的编辑器窗格（左）和代码分析窗格（右）

在右侧代码分析窗格的顶部，您可以看到代码获得了 8.33/10 的高评价分数。唯一的违规是程序末尾有尾随换行符（空行）。

您可以通过点击 **Tools ▸ Preferences**，然后从 **General、Linting、Code style and formatting 和 Docstring style** 选项卡中进行选择来自定义代码分析。有很多选择，包括忽略某些错误和警告、更改用于格式化代码的工具、选择用于 lint 文档字符串的约定、为错误和警告添加下划线等等。

您还可以通过向代码添加特定注释来抑制消息。例如，一个期望是全局空间中的大多数变量代表*常量*，应使用全大写字母命名。在简短的程序中，您可以通过在文件顶部插入以下注释来选择忽略此问题：

```
# pylint: disable=invalid-name
```

要找到正确的消息名称，例如“trailing-newlines”，请检查代码分析窗格中的结果（参见图 4-23）。

有关代码分析的更多信息，请参阅 Spyder 文档的“窗格详解”部分（https://docs.spyder-ide.org/）。有关 Python 风格指南的更多信息，请参阅 https://pep8.org/。

#### 变量资源管理器窗格

变量资源管理器窗格允许您查看和编辑在文本编辑器中执行程序期间生成的变量，或直接在 IPython 控制台中输入的变量。这些是当前 IPython 控制台会话的命名空间内容，您可以使用变量资源管理器通过各种基于 GUI 的编辑器来检查、添加、删除和编辑它们的值。

让我们试一试。首先，在顶部工具栏上，点击 **Consoles ▸ Restart kernel** 以启动新的 IPython 控制台会话。这将删除可能持久存在于内存中的任何旧变量。现在，在右上角窗格中，点击 **Variable Explorer** 选项卡，或在顶部工具栏上点击 **View ▸ Panes ▸ Variable Explorer**。

在 IPython 控制台中，输入以下内容：

In [1]: import numpy as np

In [2]: an_array = np.random.randn(10, 5)

In [3]: a_list = ['talc', 'gypsum', 'calcite']

In [4]: a_dictionary = {'gold': 'Au', 'silver': 'Ag'}

In [5]: a_sum = 1 + 2 + 3

In [6]: a_float = 10 / 3

In [7]: a_string = "latchstring"

每次你按下回车键，变量资源管理器窗格都应更新，直到其外观如图4-24所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_151_0.png)

该窗格向你展示变量的名称；其类型，例如整数、字符串、字典等；其大小；以及其值。在变量资源管理器中右键单击对象会显示用于进一步绘制和分析这些对象的选项。该窗格支持编辑列表、字符串、字典、NumPy数组、pandas DataFrame、pandas Series、Pillow图像等，让你可以一键绘制和可视化它们。例如，尽管这个10行5列的NumPy数组太大，无法在“值”列中显示，但如果你双击它，会出现一个对象查看器窗口，让你查看数组并操作其内容（图4-25）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_152_0.png)

图4-25：对象查看器显示的an_array对象

同样，在变量资源管理器窗格中双击列表对象所在行的任意位置，将启动一个对象查看器（图4-26）。通过在对象查看器的行中右键单击，你可以执行诸如插入行和添加新项目（如“萤石”）等操作。

如果你在当前会话中再次使用`a_list`变量，它将包含新项目“萤石”。你也可以使用变量资源管理器的工具栏将当前会话的数据保存为`.spydata`文件，以便稍后加载以恢复所有存储的变量。但是，请注意，在对象查看器中更改对象的值不会更改你的代码。如果你重新运行生成`a_list`变量的代码，无论是从文件还是控制台运行，它都不会包含“萤石”。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_153_0.png)

图4-26：对象查看器显示的列表对象

你可以通过单击窗格右上角的“汉堡”图标来过滤变量资源管理器中的项目。如果某个项目可以绘制，你可以通过右键单击该对象来生成其值的绘图，该绘图适合其数据类型。例如，右键单击`an_array`对象，然后选择**显示图像**。这将生成该数组的彩色热图（图4-27）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_154_0.png)

图4-27：an_array对象的热图

变量资源管理器不会做的一件事是让你查看在函数内部定义的“局部”变量（我们将在第11章介绍函数）。如果你使用以下代码定义一个函数，你将无法在窗格中看到`var1`和`var2`变量。

```
In [1]: def a_function():
   ...:     var1 = 42
   ...:     var2 = "spam"
   ...:
```

变量资源管理器让你跟踪程序的全局变量。它通过允许以友好的GUI格式检查和编辑变量，帮助你开发和测试程序。要了解更多可用选项，请参阅Spyder文档：https://docs.spyder-ide.org/5/panes/variableexplorer.xhtml。

#### 分析器窗格

分析器通过测量文件中调用的每个函数或方法的运行时间和调用次数来帮助你优化代码。你可以用它来识别瓶颈，并在进行更改后定量衡量性能改进。

让我们看一个例子，了解它是如何工作的。在顶部工具栏上，单击**文件 ▸ 新建文件**在编辑器中打开一个新文件。将此文件保存在你的*spyder_proj_w_env*项目的*code*文件夹中（或你想要的任何其他位置），命名为*boot.py*。现在，输入以下代码：

```
def search_list(my_iterable):
    if 'hoot' in my_iterable:
        print("Hooty hoot!")

def search_set(my_iterable):
    if 'hoot' in my_iterable:
        print("Hooty hoot!")

my_list = [i for i in range(1000)]
my_list[998] = 'hoot'

my_set = set(my_list)

search_list(my_list)
search_set(my_set)
```

在这个例子中，我们定义了两个函数，*search_list*和*search_set*，它们除了名称外完全相同。我们将使用分析器来证明在Python *set*中搜索项目比在Python *list*中快得多，因此我们需要区分这两个函数（我们将在第9章更详细地介绍集合和列表）。

接下来，我们创建了一个包含数字0到999的列表（Python从0开始计数，而不是1），并将倒数第二个项目（索引998）替换为“hoot”。然后我们从这个列表创建了一个集合，命名为*my_set*。现在我们调用每个函数，并根据情况传递列表或集合（*pass*意味着我们在函数的括号中输入列表或集合的名称）。当每个函数在列表或集合中找到“hoot”项目时，它会立即在控制台中打印“Hooty hoot!”。

通过单击编辑器窗格并按F5来运行文件。你应该会在IPython控制台中看到*Hooty hoot!*显示两次。

要查看每个函数运行了多长时间，请从顶部工具栏单击**运行 ▸ 运行分析器**。这将启动分析器窗格并显示运行统计信息（图4-28）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_156_0.png)

图4-28：分析器窗格

“总时间”列显示指定项目及其调用的每个函数（在其下方缩进）所花费的时间。“本地时间”列仅计算特定可调用对象自身作用域内花费的时间。根据本地时间，列表对象运行耗时14.8微秒，而集合仅耗时400纳秒。由于这两个函数除了输入外完全相同，我们可以推断，对于成员搜索，可哈希的集合是比列表更好的数据类型。

请注意，你可以使用分析器窗格顶部的文本框选择文件，并使用框右侧的绿色“播放”箭头运行它们（图4-28）。其他选项包括显示程序输出、保存分析数据、加载分析数据进行比较以及清除比较。

要了解更多关于分析器的信息，包括测量代码内存使用情况的选项，请参阅https://docs.spyder-ide.org/5/panes/profiler.xhtml。

#### 调试器窗格

调试是检测和移除代码中可能导致崩溃、返回错误结果或以其他方式表现异常的错误（“bug”）的过程。Python会自动生成错误消息，可以帮助你确定代码的哪一部分出了问题。

为了更复杂的方法，Spyder集成了Python标准库中的增强型ipdb调试器。使用调试器工具，你可以逐行检查代码以查找问题。

深入探讨调试器的细节超出了本书的范围，你可能在编写大量代码时并不需要它。然而，如果你好奇，可以在https://docs.spyder-ide.org/5/panes/debugging.xhtml获得很好的概述，并且有许多使用真实编码示例的调试器在线教程和视频。

### 总结

Spyder功能强大，足以满足全职开发人员的需求，因此这里有很多内容我们没有涵盖。但尽管它很复杂，初学者也很容易上手使用，如果你只想编写简短的脚本，它的编辑器和IPython控制台非常棒。尽管你的大部分科学编程可能将在接下来介绍的Jupyter Notebook中进行，但有许多编码任务Spyder更合适，你会很高兴在你的技能库中有它。

如果你是Python新手，想立即开始学习这门语言，你可以跳到第二部分“Python入门”。完成后，别忘了回到第一部分，查看关于Jupyter Notebook和JupyterLab的章节（第5章和第6章）。

### 5 JUPYTER NOTEBOOK：用于计算研究的交互式日志

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_158_0.png)

经典的Jupyter Notebook是世界上最流行的数据科学工具。作为一个可保存的基于Web的应用程序，Notebook让你能够捕获整个计算过程，从加载和探索数据到开发和执行代码，甚至记录和呈现结果。难怪Notebook已成为基于代码的研究的默认环境。

用Anaconda定制服务总监James Bednar的话来说，*笔记本讲述故事*。它们旨在捕获和传达一个基于代码的叙述，该叙述具有线性流程，并由小型、人类易于理解的步骤组成。它们可以包含简洁而精确地解释正在发生的事情的文档。这有助于科学家、研究人员、开发人员和学生生成*可重复的*基于代码的研究。

就像个人科学日志一样，Jupyter笔记本可以作为计算会话的完整记录。为了让你的工作更易于理解和重复，你可以将输入和输出与叙述性文本、数学公式、图像、链接等交织在一起。你还可以直接共享你的笔记本，或将其转换为交互式幻灯片或仪表板。

在本章中，我们将深入探讨经典版本的Jupyter Notebook的细节。在下一章中，我们将介绍JupyterLab中的较新实现，它是Project Jupyter的下一代界面。除了菜单的一些轻微重新排列外，较新版本的工作方式与经典Notebook相同，并使用相同的文件格式。事实上，两者可以并行运行。

在同一台计算机上，JupyterLab甚至提供了一个用于启动经典版本的按钮。

> **注意**
>
> *在后续页面中，Jupyter Notebook或Notebook（大写“N”）指的是应用程序，而Jupyter notebook或notebook（小写“n”）指的是由该应用程序生成的实际笔记本文件。这些文件具有.ipynb扩展名，是“IPython notebook”的缩写。*

为补充本章内容，您可以在https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/找到快速入门指南，并在https://jupyter-notebook.readthedocs.io/en/stable/notebook.xhtml查看完整文档。

#### 安装Jupyter Notebook

Jupyter Notebook是一个开源软件包，预装在Anaconda的*base*环境中。然而，在*base*环境中处理项目并不是一个好主意，因为这可能会变得混乱。为了保持项目软件包的有序、安全和可共享，它们需要位于专用的conda环境中。

要将Jupyter Notebook与conda环境一起使用，您有两个主要选择。您可以直接在每个conda环境中安装Jupyter Notebook，或者可以将每个环境链接到*base*环境中的Notebook安装。为了模仿我们在第4章中使用Spyder的方式，我们将第一种方法称为*朴素*方法，第二种称为*模块化*方法。虽然通常推荐使用模块化方法，但如果项目需要锁定特定版本的Notebook，则需要使用朴素方法。

## *朴素方法*

朴素方法是直接在每个conda环境中安装Jupyter Notebook。然后，Notebook可以导入并使用同一环境中安装的任何软件包。

这是最简单的方法，但随着时间的推移，当您的*pkgs*文件夹中充斥着不同版本的Notebook时，它可能会变得资源密集。您可能还难以保持所有安装都是最新的，并且可能无法在Notebook中查看或切换到其他环境。

##### 使用Anaconda Navigator安装和启动Jupyter Notebook

要使用Anaconda Navigator在新环境中安装Jupyter Notebook，首先使用Windows中的“开始”菜单、macOS中的Launchpad或在Linux终端中输入`anaconda-navigator`来启动Navigator。然后，在“主页”选项卡顶部附近的“应用程序来自”下拉菜单中（图5-1），通过选择环境名称来激活该环境。在此示例中，我们使用第2章中创建的*my_first_env*。如果您在第2章中跳过了此步骤，请参阅第36页的“创建新环境”。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_160_0.png)

接下来，找到**Jupyter Notebook**应用磁贴，然后单击**安装**按钮。您可能需要向下滚动“主页”选项卡才能找到该磁贴。这将从“主页”选项卡顶部附近“通道”列表中的顶级通道安装当前可用的最新版本Notebook。如果您想安装特定版本的Jupyter Notebook，请单击Notebook磁贴右上角的“齿轮”图标以查看可用版本号列表（见图5-1）。

片刻之后，“安装”按钮应变为“启动”按钮。此按钮会在您的计算机上启动一个本地Web服务器，显示Jupyter仪表板。因为它在本地运行，所以您不需要活动的互联网连接。但是，您需要保持Navigator打开，因为它正在运行Notebook的本地服务器，使您能够与Web浏览器进行交互。

##### 使用CLI安装和启动Jupyter Notebook

要使用conda在新环境中安装Jupyter Notebook，首先打开Anaconda Prompt（在Windows中）或终端（在macOS和Linux中），然后激活conda环境。让我们为第2章中创建的*my_second_env*执行此操作。

如果您在第2章中跳过了此步骤，请使用以下命令创建环境：

```
conda create --name my_second_env
```

现在，通过输入以下命令激活环境：

```
conda activate my_second_env
```

接下来，使用conda安装Notebook：

```
conda install notebook
```

要安装特定版本，例如6.4.1，您将使用以下命令：

```
conda install notebook=6.4.1
```

要启动Notebook，请输入：

```
jupyter notebook
```

这会在您的计算机上启动一个本地Web服务器，显示Jupyter仪表板。因为它在本地运行，所以您不需要活动的互联网连接。但是，您需要保持Prompt窗口或终端打开，因为它正在运行Notebook的本地服务器，使您能够与Web浏览器进行交互。

> **注意**
>
> 有名为notebook和jupyter的conda软件包。notebook软件包是经典的Jupyter Notebook应用程序。更大的jupyter软件包捆绑了Jupyter Notebook、Qt控制台和IPython内核。

##### 模块化方法

模块化方法将每个conda环境链接回您安装Anaconda时加载在base环境中的Notebook软件包。这种方法资源效率高，让您可以轻松地保持Notebook软件包更新，并允许您从同一个Notebook中查看和选择不同的环境。

您可以将模块化方法与Navigator或CLI一起使用。为简单起见，让我们使用CLI。打开Anaconda Prompt（在Windows中）或终端（在macOS或Linux中），然后输入以下命令创建一个名为my_jupe_env的新环境：

```
conda create --name my_jupe_env
```

在提示时输入y以接受安装。接下来，激活新环境：

```
conda activate my_jupe_env
```

要将此环境与base环境中的Jupyter Notebook安装链接，请使用以下命令：

```
conda install ipykernel
```

因为我们使用的是ipykernel软件包，所以我们不需要在环境中显式安装Python。但是，如果您确实需要在项目中使用特定版本的Python，则需要在环境中安装它。

现在，停用my_jupe_env，这将返回您到base，然后安装nb_conda_kernels软件包（您只需执行一次此操作）：

```
conda deactivate
conda install nb_conda_kernels
```

nb_conda_kernels软件包使环境中的Jupyter实例能够自动识别任何其他已安装ipykernel软件包的环境。正是base环境中的nb_conda_kernels与其他conda环境中的ipykernel的这种组合，允许您使用单个Jupyter Notebook安装。

要从*base*启动Notebook，您需要输入以下命令：

```
jupyter notebook
```

这会在您的计算机上启动一个本地Web服务器，显示Jupyter仪表板。因为它在本地运行，所以您不需要活动的互联网连接。但是，您需要保持Prompt窗口或终端打开，因为它正在运行Notebook的本地服务器，使您能够与Web浏览器进行交互。

#### 您的第一个Jupyter Notebook

首先，让我们通过一个示例来学习。在这个例子中，我们将使用一个笔记本总结黄石国家公园著名的“老忠实”间歇泉的喷发周期。我们将加载一些数据，准备数据，绘制数据，然后添加一张装饰性图片。

如果您在前面的章节中启动了Notebook，您的浏览器会打开一个如图5-2所示的仪表板页面。现在使用页面右上角的**退出**按钮将其关闭，然后关闭浏览器选项卡。如果Navigator是打开的，请通过选择**文件 ▸ 退出**将其关闭。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_163_0.png)

图5-2：启动Jupyter Notebook时，Jupyter仪表板会出现在您的浏览器中。

接下来，我们将使用上一节描述的模块化方法，因此如果您尚未在*base*环境中安装nb_conda_kernels软件包，请确保安装它。要使用CLI执行此操作，请打开Anaconda Prompt（Windows）或终端（macOS或Linux），然后激活*base*：

```
conda activate base
```

然后输入以下命令：

```
conda install nb_conda_kernels
```

notebook软件包随Anaconda一起提供，因此它已经存在于*base*环境中。

##### 创建专用项目文件夹

Jupyter笔记本保存到您启动应用程序的文件夹中。这意味着笔记本往往会累积在您的主目录或用户目录中。此外，Anaconda使用专用文件夹来跟踪您安装的软件包和conda环境（参见第2章）。虽然Anaconda旨在与此结构顺畅协作并帮助您导航，但并非每个人都希望他们的项目文件分散在目录树中。正如我们在上一章中讨论的，将所有项目文件保存在一个文件夹中有多种好处。

对于这个项目，让我们将conda环境和Jupyter笔记本存储在一个名为*my_nb_proj*的文件夹中，这是“我的笔记本项目”的缩写。我将在Windows中的用户目录中创建此文件夹，我建议您在系统上使用类似的位置。虽然您可以通过Anaconda Navigator执行此操作，但命令行更简洁，因此我们将继续使用它。

要为项目创建目录，请打开Anaconda Prompt（在Windows中）或终端（在macOS或Linux中），然后输入以下命令（使用您自己的目录路径）：

```
mkdir C:\Users\hanna\my_nb_proj
mkdir C:\Users\hanna\my_nb_proj\notebooks
mkdir C:\Users\hanna\my_nb_proj\data
```

这将创建一个*my_nb_proj*目录，其中包含*notebooks*和*data*子目录。接下来，在项目中创建一个名为*my_nb_proj_env*的conda环境目录，激活它，并安装一些库（根据需要替换你自己的路径）：

```
conda create --prefix C:\Users\hanna\my_nb_proj\my_nb_proj_env
conda activate C:\Users\hanna\my_nb_proj\my_nb_proj_env
conda install ipykernel pandas seaborn
```

如前所述，`ipykernel` 包允许你在 *base* 环境中使用 Jupyter Notebook 应用程序。`pandas` 包是 Python 的主要数据分析库，而 `seaborn` 是一个包含一些有用数据集的绘图库。（我们将在本书后面更详细地介绍这些库。）

此时，你的项目目录结构应如图 5-3 所示。当然，对于一个真实的项目，你可能会为特定类型的数据、非 notebook 脚本、杂项项目等添加额外的文件夹。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_165_0.png)

*图 5-3：my_nb_proj 的目录结构*

Jupyter Notebook 喜欢保存到其当前目录。第一次保存文件时，最简单的方法是从该文件夹内启动 Notebook。之后，你可以从任何地方启动 Notebook 并仍然访问该文件。要在新的 *notebooks* 文件夹中启动 Notebook，首先激活 *base* 环境（Jupyter Notebook 安装在此），然后使用 `cd` 命令更改目录：

```
conda activate base
cd C:\Users\hanna\my_nb_proj\notebooks
```

因为这个文件夹已经在我的用户目录中，我也可以使用相对路径：

```
cd my_nb_proj\notebooks
```

要启动 Notebook，输入：

```
jupyter notebook
```

你现在应该在浏览器中看到 Jupyter 仪表板。

##### 导航 Notebook 仪表板和用户界面

Jupyter Notebook 仪表板，也称为 *主页*，打开时会显示一个直观的文件资源管理器选项卡（见图 5-4）。此选项卡显示启动 Notebook 时所在目录中的 notebook 文档和其他文件，该目录称为 *当前目录*。当你单击文件或文件夹时，会看到标准选项，如复制、重命名、删除等。仪表板还帮助你创建新的 notebook、退出应用程序以及管理当前正在运行的 Jupyter 进程和用于并行处理的集群。

因为我们是从空的 *notebooks* 文件夹启动 Notebook 的，所以看不到任何文件或文件夹。让我们通过创建一个新的 notebook 来解决这个问题。首先单击“文件”选项卡右上角的 **New** 按钮以打开下拉菜单，如图 5-4 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_166_0.png)

该菜单为你提供了在你创建的各种 conda 环境中选择内核的选项，包括不在默认 *envs* 文件夹中的环境。这得益于安装在 *base* 中的 `nb_conda_kernels` 包和安装在每个环境中的 `ipykernel` 包。在列表底部，你还有其他选择，包括创建新的文本文件、文件夹或终端。

要激活 *my_nb_proj* 环境中的内核，请从列表中选择 **Python [conda env:my_nb_proj_env]**。这将打开 notebook 的用户界面（UI）。notebook UI 是你交互式构建 notebook 文档的地方。其主要组件是菜单栏、工具栏和单元格（图 5-5）。我鼓励你通过单击菜单中的 **Help ▸ User Interface Tour** 来快速交互式地浏览这些组件。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_167_0.png)

在菜单栏的右侧，你会看到活动的内核和 conda 环境（*Python[conda env:my_nb_proj_env]*）。如果这不是你期望的名称，那么你正在使用来自不同环境的包，这些包可能不包含你需要的包或其正确版本。

Jupyter Notebook 的模块化特性是其成功的关键。它由称为 *单元格* 的块构建而成，这些块可以包含代码或“文本”（如标题、项目符号列表、图像和超链接）。代码单元格可以独立运行或全部一起运行，每个单元格都有自己的输出区域。这让你可以将计算问题分解成小块，并将相关想法组织到单元格中。当你让一个（或多个）单元格正常工作后，就可以继续前进。这对于交互式探索非常方便，对于每次会话只需运行一次的长时间运行过程尤其有用。

##### 命名 Notebook

让我们通过积极创建一个 notebook 来了解 UI 组件和工作流程。首先，通过单击位于菜单栏正上方的 **Untitled**，在文本框中输入 **geyser**，然后单击 **Rename**（图 5-6）来为你的新 notebook 命名。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_168_0.png)

此时，你应该会看到项目 *notebooks* 文件夹中出现一个新文件和文件夹。*geyser.ipynb* 文件是 notebook 文档。这只是一个以 *.ipynb* 扩展名保存的纯文本 JSON 文件。*.ipynb_checkpoints* 文件夹包含 *geyser-checkpoint.ipynb* 文件，它允许你将 notebook 恢复到以前的版本。

你还会看到 notebook 文件出现在仪表板中（图 5-7）。如果你单击其名称旁边的框，将启动一个菜单栏，其中包含用于处理文件的选项，例如移动、重命名和删除它（“垃圾桶”图标）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_168_1.png)

要将来打开 geyser notebook，只需在仪表板中单击文件名。“书本”图标将变为绿色，表示一个正在运行的 notebook，你可以使用文件名正上方的下拉菜单来过滤所有正在运行的 notebook。请注意，你无法访问仪表板中显示的目录树根目录之外（上方）的 notebook 文件。根目录是你启动 Notebook 时所在的目录。

##### 使用 Markdown 单元格添加文本

现在让我们为 notebook 提供一个描述性标题，让人们知道它的内容，并引用间歇泉数据的来源。单击第一个单元格，左侧标记为 `In [ ]:`。接下来，在工具栏上，将单元格类型从 **Code** 更改为 **Markdown**，如图 5-8 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_169_0.png)

*Markdown* (https://daringfireball.net/projects/markdown/) 是 HTML 标记语言的超集，允许你向 notebook 添加解释性文本。你可以通过多种方式设置此文本的样式，包括文本大小、粗体、斜体和删除线。你可以更改颜色、使用样式表、制作列表和添加超链接。你甚至可以将图像和视频拖放到 Markdown 单元格中。

表 5-1 列出了一些常用的 Markdown 样式。为你自己的文本替换全大写的单词。要查看其他样式，请在 *https://jupyter-notebook.readthedocs.io/* 搜索“Markdown cells”。

表 5-1：常用 Markdown 样式

| 样式语法 | 描述 |
|---|---|
| # YOUR TEXT | 标题大小；#（最大）→ #####（最小） |
| **YOUR TEXT** | 使文本**加粗** |
| *YOUR TEXT* | 使文本*斜体* |
| ~~YOUR TEXT~~ | 删除线 ~~文本~~ |
| - YOUR TEXT | 创建项目符号列表（也接受 + 和 *） |
| <span style="color:red">YOUR TEXT</span> | 将文本更改为指定颜色（在 JupyterLab 中） |
| [Text](URL) | 插入指向网站 URL 的超链接 |
| ![title](FILENAME) ![title](URL) | 使用文件名或 URL 地址插入图像。你也可以将图像拖放到单元格中。 |

> **注意**

样式菜单中的“标题”选项已被弃用，不再起作用。Notebook 将引导你使用 Markdown 选项来创建标题。

要为你的 notebook 创建标题，请在单元格中单击并输入以下内容：

```
## Old Faithful geyser eruption dataset
### (Weisberg (2005) in *Applied Linear Regression*)
```

确保在井号后包含一个空格。你的单元格应如图 5-9 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_170_0.png)

要运行单元格，请单击工具栏上的 **Run** 按钮，或在键盘上按 SHIFT-ENTER。你的单元格应如图 5-10 所示。注意“Applied Linear Regression”是斜体。要返回并再次编辑单元格，只需双击它。

##### 使用代码单元格添加代码和绘制图表

Notebook 支持在浏览器中进行代码编辑，并包含了 Spyder 中的一些功能，例如自动语法高亮、缩进以及制表符补全/自省。换句话说，你可以在浏览器中执行代码，并在笔记本中专用的输出单元格内查看计算结果，包括图表和图像。

要开始编码，请点击新的代码单元格并输入以下内容：

```
%matplotlib inline
import pandas as pd
import seaborn as sns

df = sns.load_dataset('geyser')  # Times are in minutes.
display(df.head())
df = df.rename(columns={'kind': 'eruption_cycle'})
```

这次，使用 CTRL-ENTER 来运行单元格。你可能已经注意到，这与 Jupyter Qt 控制台相反，在 Qt 控制台中，你按 ENTER 执行代码，而使用 CTRL-ENTER 添加多行而不执行。

要以另一种方式添加另一个单元格，请从菜单栏点击 **插入 ▸ 在下方插入单元格**。点击这个新单元格，输入并运行以下代码来制作一个“小提琴图”：

```
sns.violinplot(x=df.eruption_cycle, y=df.duration, inner=None);
```

行末的分号可以防止 Notebook 显示关于绘图对象的*文本*信息。你的笔记本现在应该看起来像图 5-11。

刚才发生了一些重要的事情。在第一个单元格中，你导入了包，将 seaborn 的“geysers”数据集加载为 pandas DataFrame，查看了 DataFrame 的前五行（`df.head()`），然后将其中一个列的名称更改为更有意义的名称。在第二个单元格中，你绘制了 DataFrame 的图表。

这里的关键在于，你将数据加载和准备这些（可能）耗时的步骤隔离在它们自己的单元格中。如果你在第一个单元格（标记为 `In [1]:`）中导入包并加载数据集，那么你就可以在后续单元格中自由地“操作”数据。没有理由在每次执行时都等待数据加载。你在 Spyder 中看到了类似的单元格方法（参见第 81 页的“定义代码单元格”）。

另一件值得注意的事情是，你使用了一个魔法命令让 Matplotlib 在笔记本*内部*绘图（你不需要显式导入 Matplotlib 库，因为它是 seaborn 的依赖项）。你也可以通过使用 `%matplotlib notebook` 为图表添加简单的交互性，尽管这可能会减慢渲染速度。魔法命令在第 3 章首次介绍。要查看魔法命令列表，包括*单元格*魔法命令，请在单元格中运行 `%lsmagic`。单元格魔法命令以*两个*百分号（`%%`）开头。

图表本身显示，老忠实泉有短和长的喷发周期。你等待的时间越长，喷发持续的时间往往就越长，所以作为游客，你的耐心会得到回报。

##### 处理输出单元格

默认情况下，Notebook 只显示代码单元格中最后一个命令的输出。根据情况，你可以通过使用 `print()` 或 `display()` 函数来绕过这个限制。在上一节中，我们使用 `display()` 来显示 DataFrame 的头部（前几行）。将多个命令用逗号分隔放在同一行也可以。或者，你可以在笔记本开头导入 IPython InteractiveShell 并将其交互性选项设置为“all”：

```
from IPython.core.interactiveshell import InteractiveShell
InteractiveShell.ast_node_interactivity = "all"
```

除了 `all`，其他 `InteractiveShell` 选项包括 `none`、`last`、`last_expr` 和 `last_expr_or_assign`（其中“expr”代表“表达式”，“assign”代表“赋值”）。

要对输出单元格进行更多控制，请使用单元格菜单（图 5-12）。“当前输出”和“所有输出”选项允许你分别隐藏输出、清除输出或为单个单元格或整个笔记本切换滚动。

滚动选项在你显示的对象对于输出单元格来说太大时很有帮助。图 5-12 在 geyser 笔记本中显示了完整的 DataFrame（使用 `display(df)`），打开滚动条可以让你查看 DataFrame 的最后几行。

##### 使用 Markdown 单元格添加图像

为了完成笔记本，让我们添加 Jim Peaco 从国家公园管理局图片库中获取的老忠实泉鸟瞰图。插入一个新单元格并将其类型更改为 **Markdown**。输入并运行以下代码，该代码引用了图像的网络地址：

假设你有一个活跃的互联网连接，这将产生图 5-13 中的输出。

```
sns.violinplot(x=df.eruption_cycle, y=df.duration, inner=None);
```

如果你想控制图像的大小，请使用此命令：

```
<img src=https://www.nps.gov/npgallery/GetAsset/393757C9-1DD8-B71B-0BEF06BE19C76D4D/proxy/hires width="250">
```

如果你不想担心链接失效、不可靠的互联网连接或跟踪外部文件，你可以通过菜单栏的 **编辑 ▸ 插入图像**、从剪贴板粘贴或将图像拖放到 Markdown 单元格中来将图像嵌入笔记本。嵌入的图像使你的笔记本更具可移植性，但缺点是会增加文件大小并使代码修订变得不那么友好。

Markdown 单元格以及笔记本总体上使得在格式化文档中包含代码、方程和图形变得容易。事实上，许多在线文章，例如 *Medium* 和 *Towards Data Science* 上的文章，都是使用 Jupyter Notebook 创建的。

##### 保存笔记本

Notebook 会在设定的时间后自动保存，通常是 120 秒。你可以通过在单元格中运行 `%autosave n` 魔法命令来覆盖此设置，其中 `n` 是秒数，`n=0` 禁用自动保存。这仅适用于单个笔记本和当前会话。每次打开笔记本时，你都需要运行包含魔法命令的单元格才能使其生效。有关如何全局更改所有笔记本的自动保存设置的说明，请在线搜索 `autosavetime` Jupyter 扩展（我们将在本章后面介绍如何使用扩展）。

要随时手动保存笔记本，请使用工具栏上的 **保存** 图标、键盘快捷键 CTRL-S 或菜单栏上的 **文件 ▸ 保存并检查点**。

每次手动保存笔记本时，你都会在名为 `.ipynb_checkpoints` 的文件夹中创建一个*检查点*文件，该文件夹位于初始 `.ipynb` 文件所在的同一文件夹中。你可以通过点击菜单中的 **文件 ▸ 恢复到检查点**，然后点击上次检查点的时间戳，将笔记本重置为检查点版本。

检查点很重要，因为自动保存只更新 `.ipynb` 文件。这让你可以安全地工作一段时间而无需手动保存。如果你发现自己走进了死胡同或犯了一些错误，你总是可以使用检查点文件恢复到早期的副本。

##### 关闭笔记本

要正确关闭笔记本，请从菜单栏选择 **文件 ▸ 关闭并停止**。接下来，在仪表板中，点击 **退出** 按钮，然后关闭窗口。

如果你登录到另一个服务器，而不是在本地工作，你需要使用笔记本右上角的 **注销** 按钮或 Jupyter 仪表板右上角的 **注销** 按钮来注销。

##### 获取帮助

帮助菜单虽然非常直观，但足够有用，值得提及。除了 Notebook 界面导览和文档外，它还提供了指向许多有用库文档的便捷链接，如 Python、NumPy、pandas、Matplotlib 等（图 5-14）。

##### 键盘快捷键

你还可以调出*命令*模式和*编辑*模式的键盘快捷键列表。你可能已经注意到，单元格边框开始是蓝色的，当你点击它们内部时会变成绿色。*蓝色*单元格表示你处于命令模式；*绿色*单元格表示编辑模式。

在命令模式下，整个笔记本被选中。在编辑模式下，焦点在单个单元格上。尽管有一些重叠，但命令模式的键盘快捷键（表 5-2）帮助你操作*单元格*，而编辑模式的快捷键（表 5-3）帮助你处理*单元格中的文本*。

## 表 5-2：选定的命令模式键盘快捷键

| 快捷键 | 描述 |
| :--- | :--- |
| H | 显示所有键盘快捷键 |
| ENTER | 进入单元格编辑模式 |
| SHIFT-ENTER | 运行单元格并选择下方单元格 |
| CTRL-ENTER | 运行选定的单元格 |
| F | 查找和替换 |
| Y | 将单元格模式更改为代码 |
| M | 将单元格模式更改为 Markdown |
| 1 到 6 | 将单元格更改为标题模式（1 = 最大；6 = 最小） |
| UP | 选择上方单元格 |
| DOWN | 选择下方单元格 |
| A | 在上方插入单元格 |
| B | 在下方插入单元格 |
| X | 剪切选定的单元格 |
| C | 复制选定的单元格 |
| V | 在下方粘贴单元格 |
| SHIFT-V | 在上方粘贴单元格 |
| D, D | 删除选定的单元格 |
| Z | 撤销单元格删除 |
| SHIFT-M | 合并选定的单元格，如果只选定了一个，则与下方单元格合并 |
| S (或 CTRL-S) | 保存并创建检查点 |
| L | 切换行号显示 |
| O | 切换选定单元格的输出显示 |
| I, I | 中断内核 |
| SPACE | 向下滚动笔记本 |
| SHIFT-SPACE | 向上滚动笔记本 |

## 表 5-3：选定的编辑模式键盘快捷键

| 快捷键 | 描述 |
| :--- | :--- |
| CTRL-M (或 ESC) | 进入命令模式 |
| UP | 向上移动光标 |
| DOWN | 向下移动光标 |
| CTRL-UP | 移动到单元格开头 |
| CTRL-DOWN | 移动到单元格末尾 |
| CTRL-LEFT | 向左移动一个单词 |
| CTRL-RIGHT | 向右移动一个单词 |
| CTRL-] | 增加缩进 |
| CTRL-[ | 减少缩进 |
| CTRL-/ | 切换注释 |
| CTRL-D | 删除整行 |
| CTRL-A | 全选 |
| CTRL-Z | 撤销 |
| CTRL-Y | 重做 |
| CTRL-BACKSPACE | 删除前一个单词 |
| CTRL-DELETE | 删除后一个单词 |
| SHIFT-ENTER | 运行单元格并选择下方单元格 |
| CTRL-ENTER | 运行选定的单元格 |
| CTRL-SHIFT-连字符 | 在光标处分割单元格 |
| INSERT | 切换覆盖标志 |
| CTRL-S | 保存并创建检查点 |

要查看可用快捷键的完整列表，请单击 **帮助 ▸ 键盘快捷键**，或在命令模式下按键盘上的 H 键。如果这些快捷键不够用，你可以使用 **编辑键盘快捷键** 项在 Notebook 应用程序内部自定义命令模式快捷键。一个对话框将指导你完成添加自定义键盘快捷键的过程。之后，Notebook 内部的键盘快捷键集将保存到你的配置文件中。

##### 命令面板

你可以将鼠标悬停在工具栏中的项目上（图 5-5）以显示其用途。这些都很直观，除了可能像键盘形状的命令面板图标。

在 Jupyter Notebook 和 JupyterLab 中，所有用户操作都通过一个集中的命令系统进行处理。这包括菜单栏、上下文菜单、键盘快捷键等。为了方便起见，命令面板提供了一种键盘驱动的方式来搜索和运行这些命令（图 5-15）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_180_0.png)

图 5-15：命令面板的一部分

你也可以在命令模式下使用 P 键，在编辑模式下使用 CTRL-SHIFT-P 键打开命令面板。要退出命令面板，请按 ESC 键。

#### 使用 Notebook 扩展

你可以通过使用用 JavaScript 编写的扩展来扩展 Notebook 环境的功能。这些模块被称为 *nbextensions*，基本上是附加组件或插件，用于执行诸如自动完成代码、隐藏编码单元格、拼写检查 Markdown 单元格、创建目录、打开用于隔离实验的“草稿本”单元格等操作。你也可以编写自己的自定义扩展。要查看可用扩展的完整列表，请访问 *https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions.xhtml*。

> **注意**

*经典 Notebook 扩展在 JupyterLab 版本中不起作用，JupyterLab 有自己的一套扩展。你可以在下一章中阅读相关内容。*

##### 安装扩展

*jupyter_contrib_nbextensions* 包是一个社区贡献的 nbextensions 集合。要在本地浏览器中加载这些扩展，你需要在你的 *base* 环境（如果使用模块化方法）或你的项目环境（如果使用简单方法）中安装它。例如，要使用 CLI 在 *base* 中安装，首先使用以下命令激活环境：

```
conda activate base
```

然后，输入以下内容：

```
conda install -c conda-forge jupyter_contrib_nbextensions
```

最后，将 JavaScript 和 CSS 文件安装到 Notebook 可以找到的位置：

```
jupyter contrib nbextension install --user
```

CSS（*层叠样式表*的缩写）描述了笔记本中 HTML 元素的显示方式。`--user` 标志将扩展安装到用户的主 Jupyter 目录中。或者，使用 `--system` 标志将安装到系统范围的 Jupyter 目录中。

确认安装后，重启笔记本服务器。

##### 启用扩展

你现在应该在 Jupyter 主页上有一个 Nbextensions 选项卡，其中包含可选择的 nbextensions 列表，如图 5-16 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_181_0.png)

单击扩展名称会启动其 README 文件。例如，如果你单击 **Tree Filter** nbextension 并向下滚动，你将看到对其功能的描述以及如何使用的演示（图 5-17）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_182_0.png)

单击扩展旁边的复选框会启用该扩展。你也可以从 CLI 启用和禁用 nbextensions（其中 *<extension_name>* 代表扩展的名称）：

```
bash
jupyter nbextension enable <extension_name>
```

以及：

```
bash
jupyter nbextension disable <extension_name>
```

要了解更多关于 jupyter_contrib_nbextension 包的信息，请访问 https://jupyter-contrib-nbextensions.readthedocs.io/。要查找最新的扩展，请在线搜索“有用的 Jupyter Notebook 扩展”。

#### 使用小部件

小部件是“Windows Gadgets”的缩写，是交互式对象，如滑块、单选按钮、下拉菜单、复选框等。小部件允许你为笔记本构建图形用户界面（GUI），使其更容易探索数据、设置模拟、接受用户输入等。

在本节中，我们将使用 *ipywidgets* 扩展来创建小部件。图 5-18 显示了一些示例。有关小部件及其可配置参数的完整列表，请访问文档 https://ipywidgets.readthedocs.io/en/stable/examples/Widget%20List.xhtml。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_183_0.png)

图 5-18：ipywidgets 中可用的众多小部件类型中的一部分

我们不会在这里涵盖每种类型的小部件，但我们将涵盖足够多的内容，让你有信心自行探索。

##### 安装 ipywidgets

ipywidgets 扩展可以像任何包一样安装。以下说明将使用 CLI，但你可以轻松地使用 Navigator GUI 重复这些步骤。

如果你使用的是简单方法，即 notebook 包安装在你的 conda 环境中，请打开 Anaconda Prompt（Windows）或终端（macOS 和 Linux），激活目标环境，然后输入以下内容：

```
conda install -c conda-forge ipywidgets
```

如果你使用的是模块化方法，即你的 Jupyter Notebook 和 IPython 内核安装在不同的环境中，你还需要在包含 Jupyter Notebook 服务器的环境中安装 *widgetsnbextension* 包。widgetsnbextension 包配置经典 Jupyter Notebook 以显示和使用小部件。现在让我们为 *base* 和 *my_nb_proj_env* 环境执行此操作（你需要替换为你的 *my_nb_proj_env* 路径）：

```
conda install -n base -c conda-forge widgetsnbextension
conda install -p C:\Users\hanna\my_nb_proj\my_nb_proj_env -c conda-forge ipywidgets
```

安装了 ipywidget 包后，你可以轻松地手动或使用 interact 或 interactive 类创建小部件。

##### 使用 Interact 创建小部件

*ipywidgets.interact* 类帮助你生成用于探索和交互数据的小部件。让我们在一个新的笔记本中尝试一下。

打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中）。你应该处于 *base* 环境中（如果没有，请输入 **conda activate base**）。因为我们要保存一个新的笔记本，所以在启动 Jupyter Notebook 之前，导航到你的 *my_nb_proj\notebooks* 目录：

```
cd C:\Users\hanna\my_nb_proj\notebooks
jupyter notebook
```

从 Jupyter 仪表板中，选择 **新建 ▸ Python [conda env:my_nb_proj_env]**。当未命名的笔记本出现在你的浏览器中时，将其重命名为 *widgets* 并保存。

在第一个单元格中，输入并运行以下代码：

```
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interact

x = np.linspace(0, 6)

def sine_wave(w=1.0):
    plt.plot(x, np.sin(w * x))
    plt.show()
```

通过这段代码，你导入了 NumPy、Matplotlib 以及来自 ipywidgets 的 interact 类 ❶。然后，你使用 NumPy 的 `linspace()` 方法返回一个在指定区间（0-6）内均匀分布的数字数组，并将其赋值给变量 x（我们将在第 18 章详细探讨 NumPy）。接下来，你定义了一个简短的函数，该函数将 x 值乘以 x 的正弦值再乘以一个名为 w 的标量，并绘制结果。最后，你调用 `interact()` 并将 `sine_wave()` 函数传递给它 ❷。这将生成如图 5-19 所示的滑块控件。滑动控制旋钮会重新定义 w 的值，并自动调用 `sine_wave()` 函数以更新绘图。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_185_0.png)

请注意，你无需指定滑块控件。Ipywidgets 检测到我们传递给 `sine_wave()` 函数的是一个浮点值（w=1.0），因此知道使用浮点滑块。如果我们传递的是整数，它就会生成一个整数滑块。

你也可以将 `interact()` 用作 Python *装饰器*。我们在第 13 章介绍过装饰器；它们是用于增强另一个函数行为的函数。要将 `interact()` 用作装饰器，请在你的 *widgets* 笔记本底部插入一个新单元格，并运行以下代码：

```
@interact(w=1.0)
def sine_wave(w):
    plt.plot(x, np.sin(w * x))
    plt.show()
```

你必须运行前面的单元格才能使其工作，因为我们没有重新导入库或重新分配 x 值。当你运行当前单元格时，装饰器 ❶ 会为你调用正弦波函数。

在这些示例中，`interact()` 会尝试在你移动滑块时更新绘图，有时会在显示中引入延迟。为了防止 `interact()` 立即更新，你可以改为从 ipywidgets 导入 `interact_manual()` 方法，并用它来调用 `sine_wave()` 函数。在这种情况下，绘图不会更新，直到你停止移动滑块并按下 **Run Interact** 按钮（图 5-20）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_186_0.png)

如你所见，`interact` 根据输入确定要生成的控件类型。如果你传递一个布尔值，例如 `x=True`，它将生成一个复选框。一个字符串，如 `x='Hello, World!'`，会生成一个文本框。传递一个列表或字典将生成一个下拉菜单。例如，在你的 *widgets* 笔记本底部插入一个新单元格，并运行以下代码：

```
def languages(descriptor):
    return descriptor

options = {'The King': 'Python', 'Not bad': 'Julia', 'Up and Coming': 'Go'}
interact(languages, descriptor=options);
```

你应该会得到如图 5-21 所示的输出。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_186_1.png)

interact 类抽象了许多决策，因此易于使用。为了获得更多控制，你将需要尝试 interactive 类或手动生成控件。

##### 使用 Interactive 创建控件

ipywidgets.interactive 类让你能够访问与控件绑定的信息，例如其关键字参数和结果。与 interact() 不同，你需要使用 display() 方法在屏幕上显式显示控件。

让我们看一个例子。在你的 widgets 笔记本底部插入一个新单元格，并输入以下代码：

```
from ipywidgets import interactive

def my_function(x):
    return x

widget = interactive(my_function, x=5)
display(widget)
```

运行单元格并将滑块移动到值 8。现在，在下方插入一个单元格并运行此代码：

```
print(widget.result)
```

输出应为 8。这让你可以在后续代码中使用控件的结果，而不仅仅是查看结果。

##### 手动创建控件

interact 和 interactive 类使创建控件几乎自动化。但如果你想对过程有更多控制，你可以通过指定要使用的控件来“手动”创建它们。你将能够定义布局和样式、命名控件、将它们链接在一起、获取事件等等。

让我们来做一个例子。首先在你的 widgets.ipynb 笔记本底部插入一个新单元格，然后运行此代码：

```
import ipywidgets as widgets

slider = widgets.IntSlider(value=0,
                          min=0,
                          max=20,
                          step=2,
                          description='A Slider',
                          orientation='horizontal')
display(slider)
```

这将生成如图 5-22 所示的整数滑块条。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_188_0.png)

图 5-22：一个命名的整数滑块条

通过直接构建控件，你能够指定额外的参数，如显示的名称（description）和方向（水平或垂直）。要查看所有可用参数，请在当前单元格中添加 display(slider.keys)，或在新单元格中运行 slider.keys。你可以在前面引用的文档链接中找到示例用例。

滑块条本身用处不大，但与 interactive 类一样，你可以访问滑块值，在本例中通过 .value 属性。在一个新单元格中，运行此代码：

```
print(f"Slider value = {slider.value}")
```

这应该产生以下输出：

```
Slider value = 0
```

##### 处理事件

用户与控件交互会创建一个事件。例如，当你按下按钮控件时，会发生点击事件。当你处理事件时，你告诉程序如何处理结果。这通常涉及编写一个“事件处理程序”函数。

为了捕获输出并确保其显示，你必须将其发送到 Output 控件，或者将要显示的信息放入 HTML 控件中。让我们看一个 Output 示例。

在你的 widgets 笔记本底部插入一个新单元格，然后运行以下代码：

```
import ipywidgets as widgets
from IPython.display import clear_output

button1 = widgets.Button(description='Python')
button2 = widgets.Button(description='Go')
button3 = widgets.Button(description='Rust')
output = widgets.Output()

print("Pick your favorite language:")
display(button1, button2, button3, output)
```

```
def event_handler(button):
    with output:
        clear_output()
        print("Your favorite language is {}".format(button.description))
```

```
button1.on_click(event_handler)
button2.on_click(event_handler)
button3.on_click(event_handler)
```

这将产生如图 5-23 所示的输出。点击按钮会打印出按钮的描述（名称）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_189_0.png)

图 5-23：处理按钮点击事件

每次点击按钮，输出都会保留在输出单元格中，因此从 IPython 导入 `clear_output()` 方法 ❶。此方法将让你在每次点击按钮时都能重新开始。接下来，创建三个按钮控件和一个输出控件来显示结果 ❷。

要处理按钮点击事件，定义一个名为 `event_handler()` 的函数，该函数接受一个按钮对象作为参数 ❸。使用输出控件，首先清除显示以移除任何先前按钮点击的输出，然后打印被点击按钮的名称。最后，对于每个按钮，使用 Button 控件的 `on_click()` 方法，并将事件处理程序函数传递给它 ❹。这将函数绑定到按钮点击事件。

##### 自定义控件

ipywidgets 提供的控件开箱即用就很吸引人，但如果你愿意，可以修改它们。控件的 `layout` 属性让你可以控制诸如控件大小、边框、对齐和位置等事项。你还可以将控件排列成网格模式。

在上一节的事件处理代码示例中，在 `button1` 变量赋值上方添加以下行，并按此处所示更改 `button1` 代码：

```
layout = widgets.Layout(width='300px', height='50px', border='solid 2px')
button1 = widgets.Button(description='Python', layout=layout)
```

运行单元格，你应该会得到如图 5-24 所示的输出。正如你可能猜到的，*px* 代表 *像素*。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_190_0.png)

图 5-24：Python 按钮（button1）的新布局

方便的是，许多控件允许你使用预定义的样式。在前面的示例中，按如下方式更改 `button1` 赋值，然后运行单元格：

```
button1 = widgets.Button(description='Python', button_style='danger')
```

Python 按钮应该变成红色。其他预定义的按钮样式选择有 `primary`（蓝色）、`success`（绿色）、`info`（青色）和 `warning`（橙色）。

如果你需要更多控制，`style` 属性公开了控件的非布局相关样式属性。此属性的属性是控件特定的；你可以使用 `keys` 属性列出它们。例如，对于前面示例中的 `button1`，你可以运行 `button1.style.keys`。

假设你希望 Python 按钮是粉红色的，这是一种在预定义样式中不可用的颜色。在这种情况下，你首先将 `button1` 恢复到其原始状态，然后使用 `style` 属性设置其背景颜色：

```
button1 = widgets.Button(description='Python')
button1.style.button_color = 'pink'
```

这些示例只是你能做的一小部分。要查看更多选项，请访问文档 https://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Styling.xhtml。

##### 将控件嵌入其他格式

Notebook 菜单栏提供了一个 **Widgets** 选项，用于将交互式小部件嵌入到静态网页、Sphinx 文档（即我们熟悉的 "Read the Docs" 网页）以及 *nbviewer* 网页应用中转换后的 HTML 笔记本中。以下是菜单项：

- **保存笔记本小部件状态**：保存当前小部件状态作为元数据，允许笔记本文件在渲染时显示已渲染的小部件。
- **清除笔记本小部件状态**：删除已保存的状态（你需要重启内核）。
- **下载小部件状态**：触发下载一个 JSON 文件，其中包含当前使用的所有小部件模型的序列化状态。
- **嵌入小部件**：提供一个包含 HTML 页面的对话框，该页面嵌入了当前的小部件。为了支持自定义小部件，它使用了 RequireJS 嵌入器。

要了解更多关于嵌入的信息，请访问 https://ipywidgets.readthedocs.io/en/latest/embedding.xhtml#。

#### 共享笔记本

科学工作很少是孤立完成的。你需要一种方法来共享你的笔记本。在某些情况下，你可能想共享一个*可执行*版本；例如，给那些将运行和修改笔记本的同事（比如程序员）。在其他情况下，你可能想共享一个*已执行*笔记本的静态副本，其中包含所有生成的图表和输出（比如非程序员）。后一类可能包括不想安装 Notebook、处理其数据或包依赖项，或等待长时间运行的笔记本完成的利益相关者。

笔记本以 JSON 格式保存，需要渲染才能阅读。在接下来的章节中，我们将讨论一些下载和共享笔记本的方法。

##### 使用内核菜单检查和运行笔记本

笔记本的一个问题是单元格可以乱序运行，可以被删除，并且无法保证正确的执行顺序容易重复。正如我们在之前关于 Jupyter Qt 控制台和 Spyder 的章节中看到的，驻留在内存中的导入和变量赋值可能会导致混淆和意外后果。

因此，在共享你的工作之前，强烈建议你点击 **内核** 菜单中的 **重启并运行所有**（图 5-25）。如果发生错误，修复第一个错误，重复该命令，然后继续下一个。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_192_0.png)

*图 5-25：Notebook 内核菜单*

另一个有用的菜单项是 **中断**。这对于长时间运行的笔记本很方便，以防你忘记更改参数或发现代码或输入中存在某些错误。

##### 下载笔记本

笔记本会自动保存为交互式的 *.ipynb* 文件。你可以直接将这些文件通过电子邮件发送给使用 Notebook 的同事。或者，**文件 ▸ 下载为** 命令允许你将笔记本保存为多种不同格式（图 5-26）。其中一些格式，如通过 LaTeX 生成 PDF，需要安装某些软件包（如果未安装，别担心，你会收到一条错误消息，告知你需要什么）。比较重要的格式包括 HTML 和 Python。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_193_0.png)

*图 5-26：Notebook 文件菜单*

Python 选项会将你的笔记本保存为一个扩展名为 .py 的文本文件到你的下载文件夹中。然后你可以在控制台或像 Spyder 这样的 IDE 中将此文件作为 Python 脚本运行。Markdown 单元格、单元格编号和其他非代码材料会使用 # 符号注释掉。

例如，如果你使用 Python (.py) 从上一节下载 geyser 笔记本，你将得到以下脚本：

```
#!/usr/bin/env python
# coding: utf-8

#  ## Old Faithful geyser eruption dataset
#  ### (Weisberg (2005) in *Applied Linear Regression*)

# In[1]:
get_ipython().run_line_magic('matplotlib', 'inline')
import pandas as pd
import seaborn as sns

df = sns.load_dataset('geyser')  # Times are in minutes.
display(df.head())
df = df.rename(columns={'kind': 'eruption_cycle'})

# In[2]:
sns.violinplot(x=df.eruption_cycle, y=df.duration, inner=None);

# ![title](https://www.nps.gov/npgallery/GetAsset/393757C9-1DD8-B71B-0BEF06BE19C76D4D/proxy/hires)
```

如果你在 Spyder 中打开这个 *geyser.py* 文件并运行它，你将看到表格化的 DataFrame 输出和小提琴图，但看不到标题或老忠实泉的图片。

你也可以使用 *nbconvert* 工具从命令行导出笔记本。该工具已经支持 **下载为** 菜单选项，但当在命令行界面（CLI）中使用时（通过 `jupyter nbconvert` 调用），你可以方便地使用单个命令将一批笔记本文件转换为另一种格式。要了解更多，请访问 *https://nbconvert.readthedocs.io/*。

在你以适当的格式下载笔记本后，你仍然需要共享它。电子邮件是一种选择，但对于协作工作，你需要包含你使用的任何外部数据文件。如果你的笔记本使用了第三方包，你可能希望共享一个环境或 requirements 文件（参见第 2 章），以便与你共享的人可以设置相同的环境。在接下来的章节中，我们将探讨一些通过第三方网站共享笔记本的便捷方法。

##### 通过 GitHub 和 Gist 共享笔记本

部署笔记本的一种简单灵活的方法是将它们放入*代码仓库*。这些网站存储源代码存档，提供版本控制以跟踪更改，并具有公共和私有组件。尽管有许多免费的主机可供选择，但最受欢迎的是 *GitHub*。

GitHub, Inc. 是微软的子公司，是一家提供互联网托管服务的公司，用于软件开发和使用 *Git* 程序进行版本控制。Git 允许你将要共享的笔记本存储在计算机上的一个文件夹中，你可以将其视为一个*本地*仓库。为了使这个文件夹充当仓库，Git 还会在一个名为 *.git* 的隐藏文件夹中存储快照（特定时间点版本状态的记录）和元数据。这使它可以跟踪文件的内容和更改。你还可以包含支持数据文件和文件夹。

GitHub 网站允许你在线托管这些 Git 仓库的克隆，以便共享、执行协作工作和提供安全备份。你可以包含一个 *README.md* 文件来描述仓库中的内容。其他用户可以下载你的笔记本以运行和编辑它们。他们可以使用 Git 的版本控制系统上传他们的更改，这确保了你的原始工作不会被覆盖。

要查看示例仓库，请访问此链接：*https://github.com/rlvaugh/Impractical_Python_Projects/*。请务必向下滚动以查看 README 文件。

你可以从命令行运行 Git，但如果你是新手，或者只是想共享笔记本，我建议使用 *GitHub Desktop* 图形用户界面。Desktop 网站（https://docs.github.com/en/desktop/）将引导你完成设置免费帐户和创建第一个仓库的步骤。此外，快速在线搜索会发现许多使用 GitHub 的优秀教程。

或者，如果你想快速、简单、轻量地共享笔记本，可以使用 *GitHub Gist*。Gist 基本上是一个共享文本的工具，由于笔记本以 JSON 格式保存，它们符合条件。Gist 是一个简单的解决方案，当你不需要一个大型仓库时，你仍然可以获得 Git 的版本控制系统。事实上，一个 *gist* 就是一个 Git 仓库，具有完整的提交历史、差异（diffs）、fork 和 clone 选项等。

当你创建一个 gist 时，你可以选择添加多个文件，但有限制。例如，要添加一个 Excel 电子表格，你需要将其保存为逗号分隔值（CSV）文件。同样，你不能添加图像文件。也不能添加目录。因此，如果你的项目数据量很大，你可能需要使用 GitHub Desktop 或通过命令行使用 Git 创建一个完整的 GitHub 仓库。

鉴于我们的 *geyser.ipynb* 笔记本简单且独立，让我们将其添加到 Gist。首先，访问网站 https://gist.github.com/。如果你已经有 GitHub 帐户，请点击 Gist 横幅右侧的 **登录**（图 5-27）。否则，点击 **注册** 创建一个免费帐户。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_195_0.png)

*图 5-27：GitHub Gist 启动横幅*

登录后，点击横幅上的加号（+）（图 5-28）以创建一个 gist。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_195_1.png)

*图 5-28：登录后的 GitHub Gist 横幅*

在下一个窗口中，你会看到一个用于添加文本的大空白区域（图 5-29）。系统还会提示你添加一个带扩展名的文件名。输入 **geyser.ipynb**，然后在 **Gist 描述** 框中输入 **Old Faithful eruption notebook**。

##### 通过 Jupyter Notebook Viewer 共享笔记本

*Jupyter nbviewer*，或称 *Notebook Viewer*，是一项免费服务，用于在线渲染托管在 GitHub 上的笔记本。当 GitHub 渲染引擎遇到困难时，例如处理大型笔记本、使用移动设备或使用某些基于 JavaScript 的库时，它非常有用。同事和利益相关者可以使用 nbviewer 查看输入和输出，但要执行代码，他们必须将笔记本下载到本地 Jupyter 安装中。

要使用 nbviewer，你只需启动网站 (https://nbviewer.jupyter.org/) 并将笔记本的 URL 粘贴到文本框中（图 5-33）。这会将笔记本渲染为静态 HTML 网页，并为你提供一个指向该页面的稳定链接，你可以与他人共享此链接。只要笔记本在 GitHub 仓库中的位置不变，此链接将保持有效。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_199_0.png)

图 5-33：nbviewer 网页应用程序

该应用程序还支持浏览笔记本集合以及以其他格式（如幻灯片和脚本）渲染笔记本。要共享多个笔记本，首先将它们全部放在同一个仓库中。然后，将 nbviewer 指向该仓库的地址，它将自动为用户创建一个可导航的索引。

你可以使用我们在上一节中制作的 gist 来测试 nbviewer。只需使用“嵌入”菜单或剪贴板图标复制链接（参见图 5-32），然后将其粘贴到 nbviewer 中。

##### 通过 Binder 共享笔记本

Binder (https://mybinder.org) 是一个免费网站，专为与公共仓库（如 GitHub 上的仓库）配合使用而设计。Binder 允许你通过构建仓库的 Docker 镜像来运行存储在这些静态仓库中的笔记本。Docker 镜像是一种文件系统和参数的组合（参见 https://www.docker.com/）。当你通过 URL 共享笔记本时，Binder 会提供你的代码以及运行它所需的所有软件。用户无需下载或安装任何东西。

Binder 的基础环境是精简的。如果你的项目使用任何第三方包，例如 Matplotlib 或 NumPy，你的 GitHub 仓库应包含一个 `environment.yml` 或 `requirements.txt` 文件。这些文件列出了你项目的包依赖项（参见第 44 页的“复制和共享环境”）。Binder 将读取该文件并将任何包包含在 Docker 镜像中。如果你向 GitHub 提交新的更改，它将更新此镜像。

镜像构建完成后，你可以使用 Binder URL 共享你的笔记本。Binder 使用一个免费的 JupyterHub (https://jupyter.org/hub) 服务器来托管你的仓库。JupyterHub 是一项开源服务，允许机构在大量用户之间共享笔记本。通过你提供的公共 IP 地址，用户可以在一个实时的 JupyterHub 实例中与你的代码和环境进行交互。

图 5-34 显示了 Binder 的启动屏幕。我强烈建议通过点击此图顶部可见的 Python 链接来查看“Zero-to-Binder”初学者教程。主页底部还包含其他指南（未显示）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_200_0.png)

图 5-34：用于共享交互式笔记本的 Binder 在线表单

用户可以执行你的笔记本，因此你需要提供任何数据依赖项。如果这些数据文件需要 10MB 或更少的内存，最简单的解决方案是将它们直接添加到你的 GitHub 仓库中。请记住，这必须是一个公共仓库，Binder 才能访问它，因此你不希望包含任何敏感信息。并且你需要记住，Binder 仅在构建 Docker 镜像时下载数据，而不是在点击 Binder 链接时。镜像仅在仓库有新的提交时才会重新构建。

对于 10MB 到几百 MB 之间的数据大小，你需要向仓库添加一个名为 *postBuild* 的文件。此文件是一个 shell 脚本，作为 Docker 镜像构建的一部分执行，并且仅在构建新镜像时执行一次。要了解更多信息，请参阅文档 *https://mybinder.readthedocs.io/en/latest/using/config_files.xhtml#postbuild-run-code-after-installing-the-environment/*。

将大文件放入你的 GitHub 仓库或直接包含在 Binder 构建的镜像中是不切实际的。你最好使用特定于数据格式的库，在使用数据时流式传输数据。或者，你可以将其作为代码的一部分按需下载。出于安全原因，出站流量仅限于 HTTP 或 GitHub 连接，因此你无法使用 FTP 站点通过 Binder 获取数据。

如果用户通过 Binder 更改了你的笔记本，他们将无法保存或推送更改到 GitHub 仓库。要保存更改，他们需要通过点击 **File ▸ Download as ▸ Notebook (.ipynb)** 将笔记本下载到他们的计算机。

由于其数据限制、保存问题以及缺乏版本控制，Binder 最适合查看和运行笔记本。要协作*开发*笔记本，首选使用 Git 和 GitHub。

##### 其他共享选项

共享笔记本的其他选项包括但不限于 *Jovian* (https://jovian.ai/docs/)、*Google Colaboratory* (https://colab.research.google.com/notebooks/intro.ipynb/) 和 *Microsoft Azure Notebooks* (https://notebooks.azure.com/)。这些选项往往比我们之前讨论的选项需要更多的设置，并且可能与 GitHub 配合不佳。所有选项都需要你拥有一个账户，而 Jovian 需要在本地安装。在 Google 和 Microsoft 选项中，笔记本界面看起来会有些不同。

Colab 允许用户协作并运行利用 Google 云资源的代码。这包括使用免费 GPU、将文档保存到 Google Drive 以及直接在浏览器中运行 *TensorFlow* 机器学习库。事实上，Google 有一个“Seedbank”示例深度学习笔记本库，你可以一键打开并运行。

Jovian 允许单元格级别的评论和讨论以辅助协作。Azure 帮助你从笔记本创建交互式演示文稿并轻松共享，尽管无论使用何种工具，这都很容易做到。

最后，如果你想完全控制谁可以访问你的笔记本以及如何使用它们，你可以设置自己的 *JupyterHub* 多用户 *Hub*。这使你可以向学生班级、企业数据科学工作组、科学研究项目等提供笔记本服务器。

要使用 JupyterHub，你需要一个 Unix 服务器（通常是 Linux）在某个地方运行，并且可以通过网络被你的用户访问。这可能需要配置公共服务器，最好由 IT 团队完成，以确保安全问题得到妥善处理。要了解更多信息，请访问https://jupyterhub.readthedocs.io/en/latest/ 和 https://jupyter-server.readthedocs.io/en/latest/operators/public-server.xhtml。

> **注意**

如果你只需要远程访问个人电脑，可以按照 https://jupyter-notebook.readthedocs.io/en/stable/public_server.xhtml 的说明设置单用户公共服务器。

#### 信任笔记本

如果你在本地计算机上运行 Notebook，你的笔记本与计算机一样安全。但如果你远程访问笔记本、共享笔记本，或为多用户创建服务器，黑客利用笔记本的潜在风险就会增加。

问题在于，笔记本包含存在于可执行代码（通过 JavaScript）上下文中的输出。理想情况下，代码不应仅因用户打开笔记本就执行，尤其是他们未编写的代码。但一旦用户决定执行笔记本中的代码，无论其内容如何，都应被视为可信。

为解决此问题，Jupyter 开发者实现了安全模型，旨在防止在没有明确用户输入的情况下执行不受信任的代码。为确保笔记本“可信”，每次执行和保存时，都会根据笔记本内容的摘要和密钥计算签名。该签名存储在数据库中，仅当前用户可写入。默认情况下，数据库位置如下：

- Windows 系统：`%APPDATA%/jupyter/nbsignatures.db`
- macOS 系统：`~/Library/Jupyter/nbsignatures.db`
- Linux 系统：`~/.local/share/jupyter/nbsignatures.db`

每个签名代表一系列输出，这些输出由用户执行的代码生成。如前所述，在交互会话中生成并保存的任何输出都被视为可信。

当用户打开笔记本时，服务器会计算其签名。如果在用户数据库中找到该签名，所有 HTML 和 JavaScript 输出将被视为可信；否则，将被视为不受信任。

在协作笔记本时，其他用户拥有不同的密钥，因此共享给他们的笔记本将处于不受信任状态。推荐使用以下三种方法管理此情况：

- 打开后重新运行笔记本（并非总是可行，且应信任发送者）。
- 通过 **文件 ▸ 受信任的笔记本**（参见图 5-26）显式信任笔记本，或在命令行运行 `jupyter trust /path/to/notebook.ipynb`。这些方法会加载笔记本、计算新签名，并将该签名添加到用户数据库中。
- 共享“笔记本签名数据库”并使用项目专用配置。

有关最后一种方法的详细说明，以及笔记本和服务器安全的更多信息，请参阅文档 *https://jupyter-notebook.readthedocs.io/en/stable/security.xhtml*。

#### 将笔记本转换为幻灯片

完成项目后，你可以通过将笔记本转换为幻灯片直接展示结果。这与 Microsoft PowerPoint 类似，显著区别在于你可以实时运行代码，获得动态且沉浸式的体验。让我们通过一个示例来演示，使用模块化方法，即从 *base* 环境运行 Jupyter Notebook。

##### 安装 RISE 扩展

要在幻灯片中启用交互式编码，你需要安装 *Reveal.js – Jupyter/IPython Slideshow Extension (RISE)*。首先，关闭所有当前运行的 Jupyter 笔记本。接下来，打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux），在 *base* 环境中运行以下命令：

```
conda install -c conda-forge rise
```

现在，Notebook 可以找到此扩展并将其显示在仪表板页面的 nbextensions 选项卡上。确保在安装 Notebook 的 conda 环境中安装 RISE。

##### 创建幻灯片

让我们创建一个新笔记本，用于演示幻灯片功能。由于我们要保存新文件，将从之前创建的 *notebooks* 文件夹启动 Notebook。

激活 *base* 环境（已安装 Jupyter Notebook）。接下来，使用 `cd` 命令和你的个人路径打开 *notebooks* 目录，然后启动 Notebook：

```
conda activate base
cd C:\Users\hanna\my_nb_proj\notebooks
jupyter notebook
```

当 Notebook 仪表板在浏览器中打开时，点击 **Files** 选项卡右上角的 **New** 按钮，打开下拉菜单（图 5-4）。要激活 *my_nb_proj* 环境中的内核，从列表中选择 **Python [conda env:my_nb_proj_env]**。请记住，这允许我们从 *base* 环境启动 Notebook，然后在 *另一个* 环境中工作。

当空白笔记本出现时，点击窗口顶部的 **Untitled**，将新笔记本重命名为 **slideshow** 并保存。你还应该在工具栏最右侧看到新的 RISE 图标（图 5-35）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_204_0.png)

从顶部菜单，点击 **View ▸ Cell Toolbar ▸ Slideshow**。笔记本中的第一个空单元格现在应包含一个用于选择幻灯片类型的下拉菜单，如图 5-36 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_204_1.png)

此菜单提供六个选项，如表 5-4 所述。最常用的是 Slide、Skip 和 Notes。

**表 5-4：幻灯片类型菜单**

| 幻灯片类型 | 描述 |
|---|---|
| Slide | 开始新幻灯片。演示时使用左右箭头键切换幻灯片。 |
| Sub-slide | 创建带有过渡动画的子页面。使用上下箭头键切换。 |
| Fragment | 创建幻灯片的隐藏部分，使用空格键过渡显示。 |
| Skip | 指示所选幻灯片应跳过且不显示。适用于隐藏不生成演示可视化的代码。 |
| Notes | 指示所选幻灯片代表演讲者备注。 |
| - | 指示当前单元格应与前一个单元格行为相同。 |

现在，让我们制作一个关于 *对数螺线* 的简短幻灯片，这是自然界中常见的形状（图 5-37）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_205_0.png)

图 5-37：自然界中对数螺线的一些示例

首先制作标题幻灯片。在第一个单元格中，将 **Slide Type** 菜单设置为 **Slide**。然后，使用顶部工具栏将单元格类型更改为 **Markdown** 并输入以下内容：

```
# Spira mirabilis: The Miraculous Spiral
```

在键盘上按 CTRL-ENTER 退出 Markdown 模式。

在标题下方插入新单元格，将其类型设置为 **Slide** 和 **Markdown**，然后输入以下内容：

```
### - 为什么飓风看起来像星系？或者鹦鹉螺壳中的腔室类似于松果中的漩涡？

### - 自然界的增长是几何级数，而几何增长的螺线是 *对数* 螺线。

### - 对数螺线可以使用 Python 和极坐标方程绘制：
## $r = ae^{b\theta}$
*其中：
r = 半径
a 是缩放因子（螺线大小）
b 是控制“开放度”的增长因子
$\theta$ 控制螺线长度*
```

按 **CTRL-ENTER** 执行代码。

插入新单元格，将其类型设置为 **Slide** 和 **Code**。接下来，输入以下代码，该代码应用极坐标方程并生成交互式滑块。这些滑块允许你评估参数 a、b 和 θ 的影响。现在不必担心所有细节；我们将在本书后面介绍 NumPy 和 Matplotlib 库。

```
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interact

def log_spiral(a=1, b=0.2, t=4):
    theta_radians = np.arange(0, t * np.pi, 0.1)
    radii = [a * np.exp(b * rad) for rad in theta_radians]
    plt.polar(theta_radians, radii, 'o', c='black')

interact(log_spiral);
```

接下来，在上一个单元格下方插入新单元格，将其类型设置为 **Notes** 和 **Markdown**。此单元格可以在你向观众描述动态图表时提示参数的含义。输入以下内容，然后按 CTRL-ENTER 执行：

```
#### a: (缩放因子) 控制大小
#### b: (增长因子) 控制开放度
#### t: (theta) 控制长度
```

代表“幻灯片备注”的单元格必须紧随其关联的单元格之后。

使用类型设置为 **Slide** 和 **Markdown** 的新单元格结束演示。输入以下内容，然后按 CTRL-ENTER：

```
# 结束
```

要启动幻灯片放映，首先保存笔记本，然后点击顶部单元格，接着点击 **RISE** 按钮（图 5-35）。要操作幻灯片放映，请使用表 5-5 中的键盘快捷键。要查看完整的快捷键列表（包括操作虚拟黑板的快捷键），请点击每张幻灯片左下角可见的 ? 图标。

**表 5-5：部分 RISE 键盘快捷键**

| 快捷键 | 结果 |
| :--- | :--- |
| ALT-R | 进入或退出 RISE（幻灯片放映模式） |
| SPACE | 前进到下一张幻灯片 |
| SHIFT-SPACE | 返回到上一张幻灯片 |
| SHIFT-ENTER | 执行并选择下一个可见单元格 |
| HOME/END | 跳转到开头/结尾 |
| T | 打开演讲者备注窗口 |

使用空格键导航到代码单元格。如果你尚未执行此单元格，请立即通过按 CTRL-ENTER 或 SHIFT-ENTER 来执行。你可能需要手动调整窗口以使绘图正确显示。缓慢移动滑块以查看参数如何影响绘图。在 PowerPoint 中你无法做到这一点！

##### 使用演讲者备注

幻灯片放映附带一个演讲者备注窗口，可帮助你运行演示文稿。它显示当前幻灯片、下一张幻灯片、演讲者备注以及当前和已用时间（图 5-38）。你可以在投影幻灯片放映时，在笔记本电脑屏幕上打开此窗口。要进入此模式，请在幻灯片放映期间按 T 键。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_208_0.png)

图 5-38：RISE 演讲者备注窗口

对于远程会议，Binder（在第 129 页“通过 Binder 共享笔记本”中讨论）允许你在浏览器中免费托管一个实时幻灯片放映会话，用户无需 Python 或 Jupyter 即可查看。对于非实时查看，幻灯片放映可以导出为单个 HTML 文件。

关于幻灯片放映，还有很多内容我无法在此涵盖。Jupyter 项目文档并未包含太多关于幻灯片放映模式的内容，但你可以通过在线搜索“Jupyter Notebook slideshow”找到大量详细的教程和技巧。

### 总结

Jupyter Notebook 非常受欢迎是有充分理由的；它实用、简单且有趣！通过允许你将所有分析和评论存储在一个地方，笔记本使记录你的工作、分享、展示以及快速接续之前的工作变得简单。

尽管如此，不要*过于*迷恋笔记本，因为它们并不完美。它们的单元格组织方式鼓励污染全局命名空间，不利于编写可重用的函数和类，并且使源代码控制和单元测试变得困难。这些是我们第 4 章学习 Spyder 以及接下来将探讨 JupyterLab 的部分原因。掌握了 Notebook、Spyder 和 JupyterLab 的知识，你将始终准备好为手头的任务应用最佳工具。

### 6 JUPYTERLAB：你的科学中心

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_210_0.png)

*JupyterLab* 是 Project Jupyter 的一个基于 Web 的界面。它将你需要的所有科学计算组件组合到一个交互式和协作式环境中。其灵活的布局让你能够高效地执行完整的计算工作流程，从加载数据到生成最终报告。它的架构也是可修改的，这意味着它是可扩展的，并且对开发者开放。

如果你从本书开头一直阅读，你已经接触过多个 JupyterLab 组件，例如控制台（第 3 章）、文本编辑器（第 4 章）和 Jupyter Notebook（第 5 章）。因此，我们不会在此重复这些内容；相反，我们将重点介绍新界面以及 JupyterLab 带来的其他一些功能。

> **注意**
> *JupyterLab 正在积极开发中，新功能正在定期添加。为确保你了解 JupyterLab 的最新状态，请务必查看完整文档 https://jupyterlab.readthedocs.io/。*

#### 何时使用 JupyterLab 而非 Notebook？

JupyterLab 开发者基于 2015 年用户体验调查的结果创建了新界面，该调查表明 Jupyter Notebook 需要更多的灵活性和集成。用户不仅希望轻松访问笔记本，还希望轻松访问文本编辑器、终端、数据查看器、调试器、Markdown 编辑器、CSV 编辑器、文件浏览器、IPython 集群管理器等。

JupyterLab 不仅提供了这些工具，还允许你在它们之间共享内核。在一个浏览器窗口中，你可以在一个标签页中处理笔记本，在另一个标签页中编辑相关数据文件，在终端中检查资源或进程，在控制台中测试概念，在文件管理器中轻松查找和打开文件，更改显示语言等等。和 Notebook 一样，它是免费且开源的。

虽然 Jupyter Notebook 非常适合数据探索、增量软件开发和文档编写，但 JupyterLab 通过提供许多传统 IDE 中的功能，允许进行更严肃的软件开发。但如果你喜欢 Notebook，别担心；JupyterLab 基本上是一个存在于现有 Jupyter 架构之上的新前端。它使用与经典 Jupyter Notebook 相同的服务器和文件格式，因此与你现有的笔记本完全兼容。事实上，你可以在同一台计算机上并行运行经典 Notebook 应用和 JupyterLab。

#### 安装 JupyterLab

正如我们在第 2 章讨论的，最好为你的每个项目设置一个专用的 conda 环境。要使用 JupyterLab 处理这些环境，你有两个主要选择：你可以直接在每个 conda 环境中安装 JupyterLab，或者你可以将每个环境链接到 *base* 环境中的 JupyterLab 安装。我们将第一种选择称为*朴素*方法，第二种称为*模块化*方法。虽然通常推荐模块化方法，但如果项目需要锁定特定版本的 JupyterLab，你将需要使用朴素方法。

##### 朴素方法

使用朴素方法，你直接在 conda 环境中安装 JupyterLab。然后你可以导入和使用同一环境中安装的任何包。这是最简单的方法，但随着时间的推移，当你的 *pkgs* 文件夹中充斥着不同版本的 JupyterLab 时，它可能会变得资源密集。

###### 使用 Anaconda Navigator 安装和启动 JupyterLab

要使用 Anaconda Navigator 在新环境中安装 JupyterLab，首先使用 Windows 中的“开始”菜单、macOS 中的 Launchpad 或在 Linux 中输入 `anaconda-navigator` 来启动 Navigator。然后，通过在“主页”选项卡顶部附近的 **Applications on** 下拉菜单中选择环境名称来激活环境（图 6-1）。在此示例中，我们使用的是 *base* 环境。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_212_0.png)

图 6-1：Anaconda Navigator 主页选项卡，显示活动环境（base 或 root）和 JupyterLab 磁贴

接下来，找到 JupyterLab 应用磁贴并点击 **Install** 按钮。你可能需要向下滚动主页选项卡才能找到该磁贴。如果你找不到该磁贴，请使用下一节中描述的 CLI 安装 JupyterLab。

> **注意**
> *如果你看到的是 Launch 按钮而不是 Install 按钮，那么 JupyterLab 现在已随 Anaconda 预装。*

Install 按钮将从“Channels”列表（位于主页选项卡顶部附近）中的顶级渠道安装当前可用的最新版本 JupyterLab。如果你想安装特定版本，请点击 JupyterLab 磁贴右上角的“齿轮”图标（见图 6-1）以查看可用版本号列表。

如果你需要绝对最新的 JupyterLab 版本，请确保 conda-forge 渠道位于你的渠道列表顶部。defaults 渠道中的包可能稍旧，但作为补偿，它们通过了最严格的兼容性测试。有关使用渠道的更多信息，请参见第 2 章。

片刻之后，Install 按钮应变为 Launch 按钮。此按钮会在你的计算机上启动一个本地 Web 服务器，显示 JupyterLab 界面。因为它在本地运行，所以你不需要活动的互联网连接；但是，你需要保持 Navigator 运行。

###### 使用 CLI 安装和启动 JupyterLab

要使用 conda 在新环境中安装 JupyterLab，首先打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 和 Linux 中）并激活 conda 环境。让我们为第 2 章中创建的 *my_second_env* 执行此操作。如果你在第 2 章中跳过了此步骤，请通过执行以下操作创建环境：

```
conda create --name my_second_env
```

现在，激活环境：

```
conda activate my_second_env
```

接下来，使用 conda 安装 JupyterLab：

```
conda install -c conda-forge jupyterlab
```

要安装特定版本，例如 3.1.4，你将使用以下命令：

```
conda install -c conda-forge jupyterlab=3.1.4
```

要从命令行启动 JupyterLab，请输入：

```
jupyter lab
```

这会在你的计算机上启动一个本地 Web 服务器，显示 JupyterLab 界面。因为它在本地运行，所以你不需要活动的互联网连接。但是，你需要保持你的 Prompt 窗口或终端打开，因为它正在运行 Notebook 的本地服务器，使你能够与 Web 浏览器交互。

##### 模块化方法

使用模块化方法，你将每个 conda 环境链接回 *base* 环境中的 JupyterLab 包。这种方法资源效率高。它还让你可以轻松地保持包更新，并从同一个 JupyterLab 实例中选择不同的环境。

你可以将模块化方法与 Navigator 或 CLI 一起使用。为简单起见，让我们使用 CLI。打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中）并输入以下命令以创建一个名为 *my_lab_env* 的新环境：

```
conda create --name my_lab_env
```

在提示时输入 y 以接受安装。接下来，激活新环境：

```
conda activate my_lab_env
```

要将此环境与 *base* 环境中的 JupyterLab 安装关联起来，请输入以下命令：

```
conda install ipykernel
```

得益于 ipykernel，我们无需在环境中显式安装 Python。但是，如果你确实需要在项目中使用 *特定* 版本的 Python，则需要在环境中显式安装它。

现在，停用 *my_lab_env*，这将返回到 *base* 环境：

```
conda deactivate
```

如果 JupyterLab 已经安装在 *base* 环境中，你可以跳过下一步。否则，请使用此命令安装 JupyterLab：

```
conda install -c conda-forge jupyterlab
```

要安装特定版本，例如 3.1.4，你将使用以下命令：

```
conda install -c conda-forge jupyterlab=3.1.4
```

接下来，将 nb_conda_kernels 包安装到 *base* 环境。你只需执行一次此操作，因此如果你已经完成了第 5 章的内容，它应该已经安装好了（你可以通过在激活环境后运行 `conda list nb_conda_kernels` 来检查）：

```
conda install nb_conda_kernels
```

nb_conda_kernels 包使得一个环境中的 Jupyter 实例能够自动识别任何其他已安装 ipykernel 包的环境。正是 *base* 环境中的 nb_conda_kernels 与其他 conda 环境中的 ipykernel 的这种组合，使你能够使用单个 JupyterLab 安装。

要从活动的 *base* 环境启动 JupyterLab，请输入以下命令：

这将在你的计算机上启动一个本地 Web 服务器，显示 JupyterLab 界面。因为它是在本地运行的，所以你不需要活动的互联网连接。然而，你需要保持你的 Prompt 窗口或终端打开，因为它正在运行一个本地服务器，让你能够与 Web 浏览器进行交互。

#### 构建 3D 天文模拟

是时候开始使用 JupyterLab 了！在这个示例中，我们将使用 JupyterLab 来构建一个天文奇观的 3D 模拟：一个 *球状星团*。球状星团是围绕大多数螺旋星系（如我们的银河系）运行的球形恒星集合。它们是星系中最古老的特征之一，可以包含数百万颗紧密堆积的恒星。

为了避免混淆，让我们从头开始。如果你在前面的章节中启动了 JupyterLab，请转到它打开的浏览器页面，并通过点击 **File ▸ Shut Down** 关闭它。如果 Navigator 是打开的，请通过选择 **File ▸ Quit** 关闭它。

接下来，我们将使用模块化方法，因此请确保在你的 *base* 环境中安装 JupyterLab 和 nb_conda_kernels 包，如前一节所述。

##### 使用专用项目文件夹

Anaconda 使用专用文件夹来跟踪你安装的包和 conda 环境（参见第 2 章）。虽然 Anaconda 旨在与此结构顺畅协作并帮助你导航，但并非每个人都希望他们的项目文件分散在目录树中。正如我们在第 4 章中讨论的，将项目的所有文件和文件夹保存在一个主文件夹中有多种好处。

让我们通过一个示例来说明，我们将 conda 环境和 Jupyter 笔记本存储在一个名为 *my_jlab_proj* 的文件夹中，这是“我的 JupyterLab 项目”的缩写。我将在 Windows 中的用户目录（*C:\Users\banna\*）中创建这个文件夹，我建议你在系统上使用类似的位置。

> **注意**

JupyterLab 文件浏览器的根目录（即层次结构中的最高目录）是你启动 JupyterLab 的目录。这通常是包含 anaconda3 文件夹的主目录。因此，你将无法在 JupyterLab 中访问此目录结构之上的文件或文件夹。

虽然你可以使用 Anaconda Navigator 创建目录和环境，但命令行更简洁，因此我们将继续使用它。要为项目创建目录，请打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中），并输入以下内容（使用你自己的目录路径直到 \my_jlab_proj）：

```
mkdir C:\Users\hanna\my_jlab_proj
mkdir C:\Users\hanna\my_jlab_proj\notebooks
mkdir C:\Users\hanna\my_jlab_proj\data
```

这将创建一个包含 notebooks 和 data 子目录的 *my_jlab_proj* 目录。接下来，在项目目录下创建一个名为 *my_jlab_proj_env* 的 conda 环境，激活它，并安装一些库（根据需要替换你自己的路径）：

```
conda create --prefix C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda activate C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda install ipykernel matplotlib
```

如前所述，ipykernel 包允许你使用安装在 *base* 环境中的单个 JupyterLab 应用程序。Matplotlib 包是 Python 的主要绘图库。它包含 NumPy（数值 Python）包作为依赖项。我们将在本书的后续章节中更详细地探讨这些库。

此时，你的项目目录结构应如图 6-2 所示。当然，对于一个真实的项目，你可能会包含用于特定类型数据、非笔记本脚本、杂项项目等的额外文件夹。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_216_0.png)

图 6-2：my_jlab_proj 的目录结构

要启动 JupyterLab，首先返回到 base 环境：

```
conda deactivate
```

然后，输入以下命令：

```
jupyter lab
```

##### JupyterLab 界面

当你启动 JupyterLab 时，浏览器中应该会出现一个新标签页，左侧是文件管理器，主工作区是启动器标签页（图 6-3）。如果由于某种原因你没有看到启动器窗格，请在顶部的菜单栏上选择 **File ▸ New Launcher**。

图 6-3 中的默认视图只是一个起点。实际上，JupyterLab 的构建块非常灵活且可定制，以至于没有所谓的标准视图，尽管有一些共同特征。

JupyterLab 会话驻留在一个 *工作区* 中，该工作区包含 JupyterLab 的 *状态*；即当前打开的文件、应用程序区域和标签页的布局等。工作区由一个 *主工作区* 或 *启动器* 窗格组成，其中包含文档和活动的标签页；一个 *菜单栏*；以及一个可折叠的 *左侧边栏*。左侧边栏包含文件浏览器、打开标签页和正在运行的内核及终端的列表图标、目录以及扩展管理器。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_217_0.png)

在启动器窗格中，你会看到笔记本和控制台部分。其中包含你各种 conda 环境中内核的磁贴（你的视图将与图 6-3 不同，因为我在自己的环境中设置了一些环境）。你还会看到一个“其他”部分，从中你可以打开终端、文本文件、Markdown 文件、Python 文件或上下文帮助页面。

##### 菜单栏

JupyterLab 顶部的菜单栏（图 6-3）提供顶级菜单，显示可用的操作及其键盘快捷键。这些特定于主工作区中活动的标签页；不可用的操作将可见但呈灰色（半强度）。为方便起见，一些操作在左侧边栏中重复出现。以下是默认菜单：

- **文件** 与文件和文件夹相关的操作，包括关闭和注销
- **编辑** 与编辑文档和处理笔记本单元格相关的操作
- **视图** 更改 JupyterLab 外观和打开命令面板的操作
- **运行** 在笔记本和控制台中运行代码的操作
- **内核** 管理内核的操作
- **标签页** 处理标签页的操作，以及打开标签页的列表
- **设置** 主题、语言、键盘映射、字体大小等的设置
- **帮助** JupyterLab 帮助链接，以及经典 Jupyter Notebook 的启动器

JupyterLab 扩展也可以在菜单栏中创建新的顶级菜单。这些将特定于该扩展。

##### 左侧边栏

左侧边栏提供对常用标签页的访问，例如文件浏览器、打开标签页和正在运行的终端及内核的列表、目录生成器以及第三方扩展管理器，如图 6-4 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_218_0.png)

当你关闭笔记本、代码控制台或终端时，服务器上运行的底层内核或终端会继续运行。这使你能够执行长时间运行的操作并稍后返回。“正在运行”面板（图 6-5）允许你重新打开

##### 创建新笔记本

让我们在 *notebooks* 文件夹中创建一个新的 Jupyter 笔记本，用于存放我们的球状星团代码和输出。在文件管理器视图（也称为 *左侧边栏*）中，导航到该文件夹并打开它。然后，在启动器窗格的笔记本部分，找到并点击标记为 `Python[conda env:my_jlab_proj_env]` 的磁贴（如果磁贴标签被截断，请将鼠标悬停在磁贴上以查看完整名称）。这将打开一个使用指定环境中内核的新未命名笔记本（图 6-6）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_220_0.png)

请注意，笔记本的标签页顶部有一条彩色边框（默认为蓝色）。工作区只允许一个当前活动，这让你知道哪个标签页是活动的。

如果你读过第 5 章，你可能已经熟悉笔记本界面，尽管与经典 Notebook 相比有一些变化。单元格顶部（Untitled.ipynb 标签页下方的工具栏）的图标和菜单选项更加精简和简化，并且它们与界面顶部更功能齐全的菜单栏共享功能。花点时间将鼠标悬停在工具栏图标上，然后点击主菜单项，如文件、编辑和运行，以查看可用选项。这些你应该从第 5 章中熟悉。

##### 命名笔记本

现在，让我们重命名笔记本。你可以通过几种方式之一来完成。你可以使用主菜单中的 **文件 ▸ 重命名笔记本**。或者，你可以通过右键点击 **Untitled.ipynb** 标签页或右键点击文件浏览器中的文件名并选择 **重命名** 来打开上下文菜单（图 6-7）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_221_0.png)

图 6-7：文件浏览器用于处理文件的上下文菜单

> **注意**
>
> *JupyterLab 附带了许多便捷的上下文菜单。几乎所有可点击的内容，包括笔记本单元格下方的空白区域，都有可用的菜单。*

使用图 6-7 所示的上下文菜单将笔记本命名为 **globular.ipynb**。笔记本标签页名称也应随之更改。

##### 使用 Markdown 单元格

要创建描述性标题，请点击第一个单元格，并使用笔记本顶部的工具栏（图 6-8）将单元格类型从 **代码** 更改为 **Markdown**。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_221_1.png)

图 6-8：笔记本工具栏

现在，输入以下内容并按 CTRL-ENTER 运行单元格：

```
## Simulate a Globular Star Cluster with Matplotlib
```

有关 Markdown 的更多信息，请参见第 102 页的“使用 Markdown 单元格添加文本”。

##### 添加代码和绘图

你可以轻松地在单个单元格中运行模拟器代码，但为了叙述方便，让我们将其分散到多个单元格中。像这样创建模块化程序有其优势。例如，你可以在第一个单元格中隔离导入和数据加载，这样你就不需要在后续单元格中每次更改时都重新运行它们。

首先，使用笔记本工具栏中的“+”添加一个新单元格（图 6-8）。新单元格自动是代码单元格，因此你可以开始编码了。第一步是导入构建模拟所需的库：

```
%matplotlib inline
import numpy as np
from matplotlib import pyplot as plt
plt.style.use('dark_background')
```

这段代码以一个魔法命令开头，使 Matplotlib *内联* 绘图。这意味着它将绘制到笔记本 *内* 的输出单元格中。接下来的两行导入 NumPy 和 Matplotlib。最后一行选择 Matplotlib 的深色主题进行绘图，这样我们的白色恒星将有黑色背景。通过按 SHIFT-ENTER 执行单元格，这将运行单元格并在下方添加一个新的代码单元格，或者点击工具栏中的三角形“播放”图标（ ▶ ）（图 6-8）。

现在定义一个通用函数，该函数创建一个在球形体积内排列的 x、y、z 坐标列表。在新单元格中，输入以下内容：

```
def spherical_coords(num_pts, radius):
    """Return list of uniformly distributed points in a sphere."""
    position_list = []
    for _ in range(num_pts):
        coords = np.random.normal(0, 1, 3)
        coords *= radius
        position_list.append(list(coords))
    return position_list
```

该函数接受点数（num_pts）和球体半径（radius）作为参数。这决定了星团的大小及其包含的恒星数量。然后你创建一个空列表 ❶ 来保存坐标，并循环遍历点数，每次从均值为 0、标准差为 1 的正态分布中绘制三个随机值 ❷。这三个值将代表一颗恒星的 x、y、z 坐标。将坐标乘以半径会拉伸或收缩星团的大小。在每次循环结束时，你将坐标附加到列表中，并通过返回列表结束函数。

按 SHIFT-ENTER 运行单元格，在笔记本底部添加一个新单元格。

现在，创建一个球状星团并绘制它。在新单元格中，输入以下代码：

```
rim_radius = 1
num_rim_stars = 3000
rim_stars = spherical_coords(num_rim_stars, rim_radius)
❶ core_stars = spherical_coords(int(num_rim_stars/4), rim_radius/2.5)

❷ fig, ax = plt.subplots(1, 1, subplot_kw={'projection':'3d'})
ax.axis('off')
❸ ax.scatter(*zip(*core_stars), s=0.5, c='white')
ax.scatter(*zip(*rim_stars), s=0.1, c='white')
❹ ax.set_xlim(-(rim_radius * 4), (rim_radius * 4))
ax.set_ylim(-(rim_radius * 4), (rim_radius * 4))
ax.set_zlim(-(rim_radius * 3), (rim_radius * 3))
ax.set_aspect('auto')
```

“rim”变量代表整个星团的半径和恒星数量。通过调用你的函数生成坐标。然后，再次调用它来生成星团中心密集核心区域恒星的坐标 ❶。注意你如何在将输入参数传递给函数时修改它们，通过除以缩放因子并确保恒星数量变量保持为整数。你可以调整这些缩放器来改变核心区域的外观。

是时候绘制恒星了。现在不用担心 Matplotlib 晦涩的语法；我们将在本书后面更详细地介绍这一点。基本上，称为轴（简称 ax）的绘图位于图形（fig）对象中，这些对象充当容器 ❷。要创建一个 3D ax 对象，你需要调用 plt.subplots() 方法并将投影类型设置为 3d。然后，关闭绘图的 x、y 和 z 轴；我们希望我们的星团漂浮在黑暗的太空中。

要发布恒星点，调用 scatter() 方法两次：一次用于边缘恒星，一次用于核心 ❸。这让你可以为两个区域指定不同的点大小。scatter() 方法期望 x、y、z 点，但数据目前是一个列表的列表，每个点的坐标都在自己的列表中：

```
[[-1.3416146295620397, 0.24853387721205472, -1.3228171973149565],
 [-0.23230429303889005, 0.04705622148151854, 0.7578767084376479]...]
```

要提取这些坐标，我们将使用 Python 内置的 zip() 函数及其解包多个变量的星号（*）运算符。最后，设置轴限制，使它们的宽高比相等，并且足够大以容纳星团 ❹。通过将限制与 rim_radius 变量相关联，而不是指定绝对大小，如果你更改半径值，绘图将自动调整。

按 CTRL-ENTER 运行单元格并生成图表，而不会添加新单元格。你完成的笔记本应如图 6-9 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_224_0.png)

图 6-9：完成的球状星团笔记本

要保存你的工作，请在工具栏上点击软盘图标，或使用 CTRL-S。

##### 添加控制台

到目前为止我们所做的一切，你都可以在经典的 Jupyter Notebook 应用中完成。现在让我们看看 JupyterLab 能带来什么，即能够使用多个连接到同一内核的选项卡。

当你处理代码，尤其是从队友那里继承的代码时，你会想要研究数据类型、列表内容、函数返回值等等。通常，研究这些旁支问题会使你的笔记本变得杂乱。但 JupyterLab 允许你打开多个选项卡*并且*将这些选项卡连接到正在运行的内核。这使你能够在笔记本之外但在工作区内进行探索性工作。

要打开一个连接到当前内核的控制台，请在任意单元格中右键单击，然后在打开的上下文菜单中选择 **New Console for Notebook**。控制台应出现在你的笔记本下方，如图 6-10 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_225_0.png)

要查看 `rim_stars` 列表中坐标的格式，请将光标放在控制台底部的空框中，输入以下内容，然后按 SHIFT-ENTER 运行：

```python
print(rim_stars[:3])
```

这将显示列表的前三行：

```
[[0.9223767036280706, -1.0746823426729988, 0.30774451034833233],
 [0.25440816717656933, 0.21302429871155004, 0.7991568645529153],
 [-0.922974317327836, 0.49065537767349343, 0.5170958730770349]]
```

你可以看到你正在处理一个列表的列表，每个嵌套列表包含三个浮点值，分别代表 x、y 和 z 坐标。因为笔记本和控制台共享同一个内核，一旦你运行了笔记本，任何导入、变量赋值、函数定义等都会驻留在内存中并可供控制台访问。你甚至可以将单元格 [3] 的所有内容复制到控制台中，调整参数并在那里绘制结果，而让你的笔记本保持不变。

要保持控制台整洁，请打开其上下文菜单并选择 **Clear Console Cells**。

##### 显示图像文件

如果你想将你的输出与球状星团的照片进行比较，以帮助你调整输入变量以获得逼真的模拟效果，该怎么办？你总是可以将图像添加到 Markdown 单元格中，但你可能需要向下滚动才能看到它，并且之后必须记得删除它。为了避免这种麻烦，你可以在单独的 JupyterLab 窗口中显示图像。

首先，访问 Wikimedia Commons 网站 (https://commons.wikimedia.org/) 并搜索 “The Great Globular Cluster in Hercules – M13”。将图像保存或下载到你的 *my_jlab_proj\data* 文件夹中。我使用了 https://upload.wikimedia.org/wikipedia/commons/thumb/6/6f/The_Great_Globular_Cluster_in_Hercules_-_M13.jpg/640px-The_Great_Globular_Cluster_in_Hercules_-_M13.jpg 处提供的 640 像素分辨率图像。

回到 JupyterLab，在文件浏览器中导航到该图像，通过右键单击文件名然后选择 **Open**，或通过双击来打开它。接下来，将新的图像窗格和控制台都拖动并堆叠到屏幕右侧，以产生如图 6-11 所示的布局。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_227_0.png)

图 6-11：我们的最终工作区，包含文件浏览器（左）、笔记本（中）、控制台（右上）和 .jpg 图像（右下）

一个类似这样的工作区，包含文件浏览器、笔记本和控制台，对于初学者来说是一个很好的设置。

##### 探索模拟

你可以通过在外部窗口中打开模拟、更改背景颜色、添加网格线等来改变模拟的外观。要在 3D 中探索模拟，请将单元格 [1] 中的第一行更改为：

```python
%matplotlib qt
```

然后，从主菜单中选择 **Run ▸ Run All Cells**。这将打开一个外部 Qt 窗口，让你可以旋转星团以从各个角度查看它。如果窗口没有自动出现，请检查你的任务栏。

如果你想看到图表的 3D 网格，最好使用负片图像。首先，找到并使用 CTRL / 或 CMD / 快捷键注释掉以下两行：

```python
# plt.style.use('dark_background')
# ax.axis('off')
```

然后，将星星颜色更改为黑色：

```python
ax.scatter(*zip(*core_stars), s=0.5, c='black')
ax.scatter(*zip(*rim_stars), s=0.1, c='black')
```

将笔记本保存为 *globular_black.ipynb* 并运行所有单元格。你可能需要重新启动内核以清除深色背景绘图样式。如果是这样，请从菜单栏中选择 **Kernel ▸ Restart Kernel and Run All Cells**。你应该会得到如图 6-12 所示的图表。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_228_0.png)

图 6-12：带有网格线的“黑色”星团模拟

> **注意**

你可以使用 *jupyterlab-matplotlib* 扩展在笔记本输出单元格内与图表进行交互。我们将在本章后面介绍 JupyterLab 扩展。

##### 打开多个笔记本

JupyterLab 的一个优势是它允许你同时处理多个笔记本项目。假设你想编辑你在第 5 章中制作的 *geyser.ipynb* 文件。使用 JupyterLab，你可以在文件管理器中导航到该笔记本并双击它以打开一个新选项卡（图 6-13）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_229_0.png)

图 6-13：在同一浏览器窗口中打开的两个笔记本

你现在在同一浏览器窗口中打开了两个笔记本，并且它们使用不同的内核，如每个笔记本右上角所示。

##### 保存工作区

工作区内的文档，如 Jupyter 笔记本和文本文件，可以使用标准命令保存，例如 CTRL-S、**File ▸ Save Notebook** 等等。此外，你的工作区的*布局*（即你打开的选项卡、它们的排列方式和内容）可以保存为 *.jupyterlab-workspace* 文件。

如果你打算多次使用当前布局，或者如果你打算拥有多个依赖于项目的布局，你会希望为每个工作区提供一个唯一的名称。要将此布局文件存储在你的项目文件夹中，请转到 JupyterLab 文件浏览器并确保你在 *my_jlab_proj* 文件夹中。接下来，使用新建文件夹图标（一个带有“+”的文件夹）创建一个名为 *workspaces* 的文件夹（图 6-14）。现在打开这个文件夹。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_229_1.png)

图 6-14：添加 workspaces 文件夹

要保留 JupyterLab 的当前状态，请在菜单栏上选择 **File ▸ Save Current Workspace As**。一个弹出窗口会要求你提供一个名称，格式如下：

```
my_jlab_proj/new-workspace.jupyterlab-workspace
```

将 *new-workspace* 文本更改为 *globular*，然后点击 **Save**：

my_jlab_proj/globular.jupyterlab-workspace

要恢复到已保存的工作区，只需打开 .jupyterlab-workspace 文件即可。

##### 清除工作区

要清除工作区的内容，请使用 `reset` URL 参数。此处的示例显示了通用格式：

```
http(s)://<server:port>/<lab-location>/lab/workspaces/<workspace-name>?reset
```

例如，要重置我们的 globular 工作区，请在浏览器的地址栏中使用 `reset`，如下所示：

```
http://localhost:8888/lab/workspaces/globular?reset
```

这将配置你的工作区，类似于图 6-3 所示。如果你按照上一节所述将其保存在 .jupyterlab-workspace 文件中，你仍然可以恢复之前的布局。

有关管理工作区的更多信息，请访问 https://jupyterlab.readthedocs.io/en/stable/user/urls.xhtml。

##### 关闭工作区

与 Jupyter Notebook 一样，只需关闭浏览器选项卡并不会停止 JupyterLab。要完全关闭它，请在菜单栏上使用 **File ▸ Shut Down**。如果你登录到另一个服务器而不是在本地工作，你可以使用 **File ▸ Log Out** 注销。

> **注意**

请注意，某些服务提供商（如大学）可能对其服务器有特定的注销程序。不遵循这些协议可能会浪费分配的时间资源，并可能导致意外的使用费用。

#### 利用 JupyterLab 界面

希望前面的例子让你对 JupyterLab 界面有了欣赏。在接下来的章节中，我们将更仔细地研究其众多组件和控件中的许多。其中许多是不言自明的，因此我们将专注于最有用和最不直观的部分。

正如你在球状星团练习中所见，工作区允许你将工具以自定义布局组合在一起。它还为 Jupyter 笔记本带来了一些出色的功能，包括通过拖放单元格来重新排列笔记本、在笔记本之间拖动单元格以复制内容，以及创建同一笔记本的多个同步视图。

##### 创建同步视图

让我们来看看同步视图的最后一种情况。想要同时查看一个长笔记本的顶部和底部，或者向下滚动查看交互式输出，这并不少见。为了管理这一点，JupyterLab 允许你多次打开同一个笔记本。

要了解其工作原理，请在球状星团会话中，点击 *globular* 笔记本，然后选择 **文件 ▸ 新建笔记本视图**。接下来，调整布局，使两个笔记本并排显示。然后，缩短浏览器窗口，使其无法同时显示整个笔记本及其输出，模拟一个长笔记本。在左侧笔记本中，向上滚动查看代码。在右侧笔记本中，向下滚动查看绘图，如图 6-15 所示。现在，重新运行第一个笔记本中的单元格。右侧的绘图应该会更新。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_231_0.png)

或者，你可以将输出单元格移动到一个新的窗格中。只需在包含球状星团模拟的输出单元格中打开上下文菜单，然后选择 **为输出创建新视图**（图 6-16）。然后你可以将其拖动到工作区中的任何位置。

如果你使用滑块或其他小部件来交互式地更改参数并更新可视化，这些内容也将包含在新视图中。这让你可以在工作区内创建伪仪表板。

##### 在笔记本之间复制单元格

要在笔记本之间拖动和复制单元格，请使用 **文件 ▸ 新建 ▸ 笔记本** 打开一个新笔记本。将新笔记本拖到 *globular* 笔记本旁边。从 *globular* 笔记本中，将光标点击在一个单元格的 *编号*（例如 [1]:）上，并将其拖入新的无标题笔记本中。你应该会看到类似图 6-17 所示的结果。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_232_0.png)

图 6-16：球状星团笔记本，输出单元格位于单独的窗格中

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_233_0.png)

图 6-17：将左侧笔记本中的第一个单元格拖入右侧笔记本的结果

##### 使用单文档模式保持专注

经典 Jupyter Notebook 的一个优点是，你可以专注于一项任务，而不会让应用程序“妨碍你”。JupyterLab 的开发者注意到了这一点，并包含了一个设置，让你可以专注于单个文档或活动，而无需关闭主工作区中的所有其他标签页。

要切换此设置，请通过点击激活一个标签页，然后从菜单栏中选择 **视图 ▸ 简洁界面**，或使用 JupyterLab 窗口左下角的 **简洁** 切换开关。工作区应仅显示活动标签页。如果你为 *globular* 工作区切换此设置，你可能会发现一个缺点。当你返回常规视图时，你*可能*会丢失首选的标签页排列（比较图 6-18 和 6-11）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_234_0.png)

图 6-18：为球状星团会话关闭简洁界面模式后的工作区标签页排列

如果你的视图确实发生了变化，你可以手动恢复原始布局，或使用保存的 `.jupyterlab-workspace` 文件。因为这有点繁琐，所以只有在你计划在单个文档或活动中花费较长时间时，才应使用简洁界面选项。

##### 使用文本编辑器

JupyterLab 包含一个文本编辑器，你可以用它来编写 Python 脚本。我们在 *globular* 会话中没有介绍这个，所以让我们在这里使用勾股定理来完成一个简单的例子。这是著名的 $a^2 + b^2 = c^2$ 公式，用于求直角三角形的斜边。

如果你已经关闭了 JupyterLab，请从你的 *base* 环境启动它。打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux），然后输入以下内容：

```
jupyter lab
```

这应该会打开图 6-3 所示的默认布局。
如果你已经运行了 JupyterLab，请通过编辑 URL 使其以 */lab* 结尾来返回默认工作区。例如：
`http://localhost:8888/lab`
如果由于某种原因你的工作区看起来不像图 6-3 中的那个，请通过添加 *?reset* URL 参数来重置它，如下所示：
`http://localhost:8888/lab?reset`
现在，从启动器窗格中，启动一个新的文本文件或 Python 文件。应该会为无标题文件打开一个新标签页。点击文件并输入以下内容：

```
def pythagoras(a, b):
    return (a**2 + b**2)**0.5

for i in range(9):
    a = i
    b = i + 1
    print(f"a = {a}, b = {b}, c = {pythagoras(a, b)}")
```

从菜单栏中，选择 **文件 ▸ 另存为**（如果你选择了 Python 文件选项，则选择 **文件 ▸ 将 Python 文件另存为**），并将文件命名为 *pythagoras.py*。当你点击 **保存** 时，文件应该会出现在你的文件浏览器中。如果你返回并再次点击文件菜单，你会注意到保存选项现在是 **保存 Python 文件** 和 **将 Python 文件另存为**，即使你最初使用的是文本文件。JupyterLab 现在将其识别为 Python 文件。
你需要在运行脚本之前保存它们。你可以通过查看标签页来判断文件是否已保存。未保存的文件在文件名旁边会有一个黑点，已保存的文件会有一个 X（图 6-19）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_235_0.png)

图 6-19：未保存的文本文件标签页中显示 •，与已保存的文本文件标签页中显示 X 的对比

尽管 JupyterLab 文本编辑器不如 Spyder（第 4 章）中的编辑器强大，但它比像记事本这样的简单编辑器更复杂。如果你点击菜单栏上的 **设置**，你会看到几个用于更改其外观和行为的子菜单，如图 6-20 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_236_0.png)

*图 6-20：设置菜单*

有一个键映射，允许你使用与 Sublime Text、vim 和 emacs 编辑器相同的按键。有多种编辑器主题选择、更改字体大小、设置制表符缩进级别以及自动关闭括号的选项。在高级设置编辑器下，你可以更改编辑器的配置文件。键盘快捷键也可用，并且取决于你选择的键映射。你可以在线搜索每个映射的按键绑定列表。

默认情况下，编辑器使用 *纯文本* 语法高亮样式，但你可以通过从菜单栏选择 **视图 ▸ 文本编辑器语法高亮**（或 **文本编辑器主题**）从详尽的列表中进行选择。今后，我将使用默认的 Jupyter 主题、键映射和语法高亮。有关高亮的更多信息，请参见第 3 章。

回到我们的脚本。你有几种选择来运行你在编辑器中编写的代码。在接下来的几节中，我们将看看涉及终端和笔记本的选项。

##### 在终端中运行脚本

要在终端模拟器中运行保存的 *pythagoras.py* 文件，请在菜单栏上选择 **文件 ▸ 新建 ▸ 终端**。接下来，点击终端窗格并输入以下内容：

```
python pythagoras.py
```

按 ENTER 键，脚本应该会运行（图 6-21）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_237_0.png)

根据你的机器，你可能需要使用 *python3* 代替 *python*：

```
python3 pythagoras.py
```

如果你编辑了 Python 文件并想在终端中重新运行它，请记住你可以使用箭头键选择以前的命令，从而节省按键。

##### 在笔记本中运行脚本

要在笔记本中运行保存的 *pythagoras.py* 文件，请在菜单栏上选择 **文件 ▸ 新建 ▸ 笔记本**。如果提示选择内核，请接受 **Python3** 或从下拉菜单中选择 **my_jlab_proj_env** 中的那个。接下来，点击笔记本单元格并输入以下内容：

```
%run pythagoras.py
```

按 CTRL-ENTER，你应该会在笔记本中看到输出（图 6-22）。

##### 同时编写和记录代码

JupyterLab 让你可以在单一工作区中记录代码、检查文档中的代码是否能运行，并预览结果。让我们来看一个示例。

在文件浏览器中，导航到你的用户目录。从菜单栏使用 **文件 ▸ 新建 ▸ 文本文件** 打开一个新的文本编辑器。将其重命名为 *doc.md*（*.md* 文件是使用 Markdown 语言的纯文本格式文件，类似于 Notebook 的 Markdown 单元格），然后输入以下内容：

```
## 在 JupyterLab 中预览代码文档的示例。
```

现在，在编辑器窗格中，打开上下文菜单，然后选择 **显示 Markdown 预览**。

回到编辑器，输入以下内容：

```
### 让我们在控制台中运行一些代码。

import matplotlib.pyplot as plt

plt.plot([0, 1, 2, 3], [0, 1, 2, 3])
plt.savefig('doc_test.png')
```

在编辑器窗格中，打开上下文菜单，然后选择 **为编辑器创建控制台**。如果提示选择内核，请选择一个安装了 Matplotlib 的内核，例如 Python [conda env:my_jlab_proj_env]。现在，将前面的代码（从 import 语句开始）复制到控制台中，然后使用 SHIFT-ENTER 运行它。

接下来，在编辑器中输入以下代码，以便在 Markdown 预览中显示绘图：

```
![](doc_test.png)
```

你的布局应类似于图 6-23。
你也可以使用 **为编辑器创建控制台** 选项在文本编辑器中运行代码。打开控制台后，高亮显示编辑器中的代码，然后从菜单中选择 **运行 ▸ 运行代码**。
JupyterLab 多功能的布局和可共享的内核支持高效的工作流程，从而提高生产力。如果你发现自己在编写代码时不断切换标签页和滚动窗格，你可能没有充分利用 JupyterLab 的功能。

#### 使用 JupyterLab 扩展

JupyterLab 扩展是即插即用的附加组件，用于“扩展” JupyterLab 的功能。每个扩展可以包含一个或多个插件（可扩展性的基本单元）。任何人都可以创建扩展，包括你自己。引用文档的话，“[整个] JupyterLab 本身就是一个扩展集合，它们并不比任何自定义扩展更强大或更特殊。”

表 6-1 列出了一些流行的 JupyterLab 扩展。一些以前流行的扩展，如目录和调试器扩展，现在已内置到 JupyterLab 中。还有一些扩展可用于处理绘图和仪表板库，如 Plotly、Bokeh 和 Dash。我们将在第 16 章中介绍这些库。

JupyterLab 扩展包含在浏览器中运行的 JavaScript。扩展有两种类型：*源代码* 和 *预构建*。激活源代码扩展需要安装 Node.js 并重新构建 JupyterLab。预构建扩展（例如作为 Python 包发布的扩展）不需要重新构建 JupyterLab。扩展还可以包含扩展运行所需的服务器端组件。

表 6-1：有用的 JupyterLab 扩展

| 扩展 | 描述 | 网站 |
| :--- | :--- | :--- |
| nbdime | 用于比较和合并 Jupyter 笔记本的工具 | https://nbdime.readthedocs.io/en/latest/ |
| jupyterlab-git | 使用 Git 进行版本控制 | https://github.com/jupyterlab/jupyterlab-git/ |
| JupyterLab GitHub | 从仓库访问笔记本 | https://www.npmjs.com/package/@jupyterlab/github/ |
| Jupyter-ML Workspace | 专用于机器学习的 IDE | https://github.com/ml-tooling/ml-workspace/ |
| JupyterLab System Monitor | 监控内存和 CPU 使用情况 | https://github.com/jtpio/jupyterlab-system-monitor/ |
| jupyterlab_html | 查看渲染的 HTML 文件 | https://github.com/mflevine/jupyterlab_html |
| jupyterlab matplotlib | 交互式内联 Matplotlib | https://github.com/matplotlib/ipympl/ |
| JupyterLab LaTeX | 实时编辑 LaTeX 文档 | https://github.com/jupyterlab/jupyterlab-latex/ |
| JupyterLab Code Formatter | 使用 Black 或 Autopep8 等格式化程序强制执行样式指南 | https://github.com/ryantam626/jupyterlab_code_formatter/ |
| jupyterlab-spellchecker | Markdown 单元格和文本文件的拼写检查器 | https://github.com/ocordes/jupyterlab_spellchecker/ |
| jupyterlab-google-drive | 通过 Google Drive 进行云存储 | https://github.com/jupyterlab/jupyterlab-google-drive |

> **注意**

我们在第 5 章中回顾的经典 Jupyter Notebook 扩展与 JupyterLab 不兼容。尽管许多有用的扩展已经移植到 JupyterLab，但其他扩展仍在更新中。如果你想要的扩展不可用，请耐心等待，并定期检查扩展管理器以获取更改信息。扩展的网站也可能包含有关更新的新闻。

##### 使用扩展管理器安装和管理扩展

你可以使用左侧边栏的扩展管理器（见图 6-3）来安装和管理作为单个 JavaScript 包在 *npm*（*node 包管理器*，https://www.npmjs.com/）上分发的扩展。扩展管理器默认是关闭的，但你可以通过单击 **启用** 按钮（图 6-24）来打开它。

安装扩展允许它们在服务器、内核和浏览器上执行任意代码。由于第三方扩展未经审查，可能引入安全风险或包含恶意代码，因此需要你明确启用该操作。

扩展管理器窗格有三个部分：一个搜索栏、一个已安装扩展列表，以及一个用于 NPM 注册表上所有 JupyterLab 扩展的“发现”部分。结果根据注册表的排序顺序列出（参见 https://docs.npmjs.com/searching-for-and-choosing-packages-to-download#package-search-rank-criteria/）。此顺序的一个例外是 Jupyter 组织发布的扩展。这些扩展名称旁边有一个小的 Jupyter 图标，并且始终会出现在搜索结果列表的顶部（图 6-25）。

要查找可用的扩展，你可以向下滚动列表或使用扩展管理器的搜索框。要了解有关扩展的更多信息，请单击其名称。这将在新的浏览器窗口中打开扩展的网站（通常在 GitHub 上）。

你可以使用管理器的 **安装** 按钮来安装扩展。对于源代码扩展，你需要 Node.js。要从 *defaults* 频道在你的 *base* 环境中安装它，请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux）并输入以下内容：

```
conda install nodejs
```

要从 *conda-forge* 频道安装它，请输入以下内容：

```
conda install -c conda-forge nodejs
```

现在你已准备好安装扩展。

因为大多数扩展是 *源代码* 扩展，所以当你单击管理器的 **安装** 按钮时，搜索栏下方应出现一个下拉菜单，表明扩展已下载但需要重新构建才能完成安装。你应该单击 **重新构建**，但如果你出于某种原因忽略了这一点，下次刷新浏览器、更改工作区或启动 JupyterLab 时，你将看到一个 **构建** 按钮。单击该按钮，你将被要求“不保存重新加载”或“保存并重新加载”。

如果你想同时管理其他扩展，你可以忽略重新构建通知，直到完成所有更改。之后，单击 **重新构建** 按钮在后台开始重新构建。完成后，将打开一个对话框，表明需要重新加载页面才能将最新构建加载到浏览器中。此时，扩展将出现在管理器的“已安装”部分，你可以在其中选择卸载或禁用它（图 6-26）。禁用扩展会阻止其被激活，但无需重新构建应用程序。

> **注意**

*避免安装你不信任的扩展，并注意任何试图伪装成受信任扩展的扩展。通过 Jupyter 组织发布的扩展将在扩展名称右侧有一个小的 Jupyter 图标。*

在安装过程中，JupyterLab 会检查软件包元数据，查找任何配套软件包，例如 Notebook 服务器扩展或内核软件包。如果 JupyterLab 找到了配套软件包的安装说明，它会显示一个信息对话框来通知你。是否考虑这些说明，将由你自行决定。

要了解更多关于扩展管理器的信息，请访问文档：https://jupyterlab.readthedocs.io/en/stable/user/extensions.xhtml。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_244_0.png)

图 6-26：用户安装的扩展可以在扩展管理器中卸载或禁用

##### 使用命令行界面安装和管理扩展

除了扩展管理器，还有其他方式安装扩展。不过，安装源代码扩展仍然需要你安装 Node.js 并重新构建 JupyterLab，并且你需要了解相同的安全问题（详见上一节）。

在管理器中点击扩展名称会带你到该扩展的网站。在这里，你可能会找到使用命令行界面安装的说明。例如，要安装 `jupyterlab-git` 扩展（它允许你使用 Git 进行版本控制），请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux），然后输入以下命令：

```
conda install -c conda-forge jupyterlab-git
```

要卸载该扩展，请使用：

```
conda remove jupyterlab-git
```

同样在命令行界面中，你可以使用 `jupyter labextension` 命令来从 NPM 安装或卸载源代码扩展、列出所有已安装的扩展，或禁用扩展。

要安装扩展，请使用以下格式，其中 `<extension-name>` 代表扩展的名称：

```
jupyter labextension install <extension-name>
```

要安装多个扩展，请输入：

```
jupyter labextension install <extension-name> <another-extension-name>
```

要安装特定版本的扩展，请使用：

```
jupyter labextension install <extension-name>@1.2.3
```

要卸载扩展，请使用：

```
jupyter labextension uninstall <extension-name> <another-extension-name>
```

如果你分阶段安装/卸载多个扩展，你可能希望在安装/卸载步骤中包含 `--no-build` 标志，以推迟重新构建 JupyterLab。当你准备好重新构建时，可以运行命令：

```
jupyter lab build
```

你可以使用以下命令列出扩展：

```
jupyter labextension list
```

> **注意**

`jupyter labextension` 命令使用扩展的 JavaScript 包名称，这可能与用于分发扩展的 conda 包名称不同。

要在不重新构建 JupyterLab 的情况下禁用扩展，请使用：

```
jupyter labextension disable <extension-name>
```

禁用扩展会保留加载的代码，但阻止插件运行。

你可以使用以下命令启用已禁用的扩展：

```
jupyter labextension enable <extension-name>
```

已安装的扩展默认是启用的，除非有配置明确禁用它们。
要获取 `jupyter labextension` 命令的帮助，请输入：

```
jupyter labextension --help
```

要了解更多关于此命令的信息，请访问文档：https://jupyterlab.readthedocs.io/en/stable/user/extensions.xhtml。

##### 为 JupyterLab 安装 ipywidgets

在第 5 章中，我们使用了 ipywidgets 扩展在经典 Jupyter Notebook 中使用小部件。大多数情况下，安装 ipywidgets 会自动配置 JupyterLab 以使用小部件，因为它依赖于 `jupyterlab_widgets` 软件包，该软件包配置 JupyterLab 以显示和使用小部件。
如果你使用的是模块化方法（即 JupyterLab 和 IPython 内核安装在不同的环境中），安装 ipywidgets 需要两个步骤：

1. 在包含 JupyterLab 的环境中安装 `jupyterlab_widgets` 软件包。
2. 在每个将使用 ipywidgets 的内核环境中安装 ipywidgets。

例如，假设 JupyterLab 安装在你的 *base* 环境中，而内核安装在你之前创建的 *my_jlab_proj_env* 环境中，请使用以下命令，将路径替换为你的 *my_jlab_proj_env* 文件夹路径：

```
conda activate base
conda install -c conda-forge jupyterlab_widgets
conda activate C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda install -c conda-forge ipywidgets
```

##### 创建自定义扩展

JupyterLab 扩展是一个包含一个或多个 JupyterLab 插件的软件包。你可以编写自己的插件，并将它们打包成一个 JupyterLab 扩展。这方面的细节超出了本书的范围，但你可以在 *扩展开发者指南* 中找到所需信息：https://jupyterlab.readthedocs.io/en/stable/extension/extension_dev.xhtml。

#### 共享

当我们谈论 JupyterLab 中的共享时，我们主要指的是共享笔记本。由于我们在第 122 页的“共享笔记本”中已经介绍了这个主题，这里就不再重复了。不过，作为补充，你可以在 https://jupyterlab.readthedocs.io/en/stable/user/jupyterhub.xhtml 找到更多关于在 JupyterHub 上使用 JupyterLab 的信息。要了解如何使用 JupyterLab 进行实时协作，请参阅 https://jupyterlab.readthedocs.io/en/stable/user/rtc.xhtml。

### 总结

JupyterLab 建立在 Jupyter Notebook 的基础之上，提供了一个类似集成开发环境的环境，用于开发代码、探索数据集和进行实验。凭借其可扩展的环境，JupyterLab 让我们离真正的*文学化编程*又近了一步，在这种编程方式中，逻辑的阐述与普通人类语言融为一体。

尽管 JupyterLab 已经可以投入使用，但它仍在开发中，你需要查阅官方文档以了解最新的新增功能、更改和弃用信息。除了核心程序的工作外，第三方扩展的开发也将继续。像 *nbdev* (https://nbdev.fast.ai/) 和调试器 (https://jupyterlab.readthedocs.io/en/stable/user/debugger.xhtml) 这样的新工具正在将 JupyterLab 变成一个功能齐全的集成开发环境。

2021 年底的一个发展是发布了跨平台的独立 *JupyterLab App* (https://github.com/jupyterlab/jupyterlab-desktop/)。有了这个应用程序，JupyterLab 不再“寄生”于网络浏览器中，而是作为一个独立的桌面应用程序存在。为了方便，它捆绑了一个 Python 环境，其中包含几个在科学计算和数据科学工作流中常用的流行库。这些库包括 pandas、NumPy、Matplotlib、SciPy 等。然而，目前的一个缺点是，该应用程序只提供 `pip` 安装，而不是 conda 安装。这意味着与网络版本相比，安装某些库不那么容易。

本书第一部分到此结束。在第 4 章末尾，建议 Python 新手学习第二部分，即 Python 入门。如果你已经完成——或者不需要——请继续第三部分，该部分概述了通过 Anaconda 可用的重要科学和可视化包，包括如何根据你的需求选择最佳包的提示。

# 第二部分
## PYTHON 入门

如果你以前从未使用过 Python 编程语言，这个入门指南将帮助你快速上手。你将学习该语言的基础知识，以及独立解决实际问题的有用提示和技巧。如果你已经了解一些 Python，请将此入门指南作为参考资料，在需要时帮助你回忆。

当你在学校学习一门人类语言时，你从字母表和词性（如名词、动词和副词）开始。接下来，你可能会学习如何使用这些基本构件来分析句子，将它们串联起来形成连贯的思想。

学习一门编程语言的方式非常相似。正如人类语言使用语法规则将词性组合成可理解的表达式一样，Python 使用语法规则将对象组合成可执行的程序。但这不是一个线性的过程。就像一个蹒跚学步的孩子学习说话一样，很多事情是同时发生的。

从一开始，你就会获得很多“嵌套”的知识。不理解对象就无法理解变量，不理解值就无法理解对象，不理解数据类型就无法理解值。因此，如果你浏览初级编程书籍的目录，你会发现呈现信息的方式并不一致。

在接下来的章节中，我将尝试按照逻辑顺序逐步讲解这门语言，使每一步都建立在前一步的基础上。然而，有时我们需要在定义函数之前就运行它们，或者在完全展开一个概念之前就触及它。这没关系。人类通过实践学习，我们擅长利用上下文和推断来填补知识空白。

当然，这个简短的介绍无法详细涵盖 Python 的所有特性，但它应该为你打下良好的基础，以便开始自行编程。如果你想更全面地了解Python，我建议阅读埃里克·马瑟斯所著的*《Python编程从入门到实践（第2版）：基于项目的编程入门》*（No Starch Press，2019）。或者，如果你想获得更技术性、更硬核的入门介绍，可以尝试马克·卢茨的*《Python学习手册（第5版）》*（O’Reilly Media，2013）。为了在入门书籍之外拓展知识，我建议阅读阿尔·斯维加特的*《Python进阶：写出优雅代码的最佳实践》*（No Starch Press，2021）。

要查找在线教程、训练营、视频等，请访问 https://wiki.python.org/moin/BeginnersGuide/Programmers/。这个Wiki页面包含针对非程序员（https://wiki.python.org/moin/BeginnersGuide/NonProgrammers/）以及具有不同编程经验人群的部分，将帮助你找到更多资源。我还发现*Real Python*网站（https://realpython.com/）是获取Python教程和信息的绝佳来源，它包含免费和付费内容。

要成为一名真正的Pythonista，你需要了解*Python之禅*（https://www.python.org/dev/peps/pep-0020/），这是影响Python语言设计的19条指导原则的集合。根据这些原则，“应该有一种——最好只有一种——显而易见的方法来做事。”本着提供单一、显而易见的“正确”做事方式并围绕这些实践建立共识的精神，Python社区发布了被称为*Python增强提案*（PEP）的编码规范。

最重要的PEP是*PEP 8*（https://www.python.org/dev/peps/pep-0008/），它是一套关于Python代码风格的标准。它包括命名约定；关于空行、制表符和空格使用的规则；最大行长度；注释格式等等。目标是提高代码的可读性，并使其在广泛的Python程序中保持一致。另一个有用的风格指南是PEP 257（https://www.python.org/dev/peps/pep-0257/），它涵盖了代码文档。我们将在后续章节中探讨这两个指南。

最后，如果书籍和在线搜索无法满足你的需求，下一步就是向他人求助。如果没有同事或同学可以帮忙，你可以在线寻求帮助，可以是付费的，也可以在像Stack Overflow（https://stackoverflow.com/）这样的免费论坛上。但请注意：这些网站的成员对愚蠢的问题可没什么耐心。发帖前务必阅读他们的“如何提出好问题？”页面。你可以在 http://stackoverflow.com/help/how-to-ask/ 找到关于Stack Overflow的建议和指导。

### 7 整数、浮点数和字符串

在本章中，你将学习表达式和语句的区别，了解如何为变量赋值，并熟悉Python中最常见的数据类型：整数、浮点数和字符串。在此过程中，你可能会惊讶于使用简单的数学运算就能完成多少编程工作。

在学习本章及后续章节时，我建议运行代码示例，而不仅仅是阅读它们。输入命令将帮助你记住它们，并减少你可能对编程产生的任何顾虑。在本入门指南中，我将使用Spyder中的控制台和文本编辑器进行示例演示。我建议你也这样做，以便能够跟着操作。如果你需要复习这些工具，请参阅第3章关于Jupyter Qt控制台的内容，以及第4章关于Spyder IDE的内容。

#### 数学表达式

在计算机科学中，*表达式*是计算出单个值的指令。最常见的表达式是数学表达式，例如1 + 2，其计算结果为3。使用Python，你可以将方程式融入你的程序中（甚至可以使用交互式控制台作为计算器）。为此，你需要熟悉数学运算符。

##### 数学运算符

用于表示动作或过程的符号称为*运算符*。它们执行某种功能或以某种方式操作值。常见的运算符是加号（+）和减号（-），分别用于加法和减法。表7-1列出了一些Python中可用的数学运算符。其中大多数你应该很熟悉，有几个例外我们接下来会详细说明。

**表7-1：** 数学运算符

| 运算符 | 描述 | 示例 | 结果 |
| :--- | :--- | :--- | :--- |
| + | 加法 | 5 + 3 | 8 |
| - | 减法 | 5 - 3 | 2 |
| * | 乘法 | 5 * 3 | 15 |
| / | 除法 | 5/3 | 1.6666666666666667 |
| // | 除法（向下取整或整数除法） | 5 // 3 | 1 |
| % | 取模（余数） | 5 % 3 | 2 |
| ** | 幂运算 | 5**3 | 125 |

除法运算符（/）表示真除法，而*向下取整*除法（//）返回一个整数，忽略任何小数部分。请注意，向下取整除法不会向上舍入。如果结果是1.99999，你得到的答案仍然是1。

如果你只想要除法运算的分数部分，即*余数*，请使用*取模*运算符（%）。余数可能看起来是个奇怪的东西，但它很有用。例如，你可以用它来识别偶数和奇数。在控制台中输入以下代码：

```
In [1]: 4 % 2
Out[1]: 0
```

> **注意**

*执行代码的命令取决于你使用的工具。对于Jupyter Qt控制台，这将是按键盘上的ENTER键（如果你在缩进代码块内，则按SHIFT-ENTER）。*

在前面的例子中，使用取模运算符将4除以2返回0，意味着运算没有余数，因此4是偶数。取模的其他用途包括指示你的程序每隔*n*次执行一次操作，以及将秒转换为小时、分钟和秒。

幂运算，或*指数*运算符，也有一个非直观的特性。你不仅可以将数字提升到某个幂，还可以通过在**运算符后使用小数值来计算根。例如，要计算9的平方根，输入以下内容：

```
In [2]: 9**0.5
Out[2]: 3.0
```

要计算27的立方根，输入：

```
In [3]: 27**(1/3)
Out[3]: 3.0
```

#### 赋值运算符

将Python用作手持计算器有点像用空袭对付蚂蚁。要使程序真正有用，你需要以可重用的方式存储表达式的输出。这就是赋值语句、赋值运算符和变量的用武之地。

表达式计算出单个值，而*语句执行*某些操作。例如，*赋值*语句创建一个新的*变量*。变量只是对存储在内存中的数据的*引用*。在赋值语句中，等号（=）是一个赋值*运算符*，它将一个值或表达式赋给一个变量（图7-1）。一个简单的例子是 `my_name = 'Lee'`。

在赋值语句中，等号左边的项是变量的名称。这充当访问内存中信息的标签。右边的项是变量的值。这些值不必是数字。文本数据、项目列表，甚至图像和音乐都可以存储为变量。

既然你了解了赋值语句，让我们用它们来使我们的数学表达式更持久、更有目的性，方法是将结果赋给一个变量。因为这是一个非常常见的编程任务，Python通过提供特殊的*增强*赋值运算符来帮助你，我们接下来会讨论。

#### 增强赋值运算符

为了方便，你可以将数学运算符组合起来形成*增强赋值运算符*，让你同时执行两个操作。这是一个*没有*增强运算符的例子：

```
In [4]: x = 5

In [5]: x = x + 5

In [6]: x
Out[6]: 10
```

注意，你可以将一个变量加到它自身，并且在控制台中输入变量名会显示其值。在文本编辑器中，你需要使用 `print(x)` 将值显示到屏幕上。

使用增强赋值运算符（+=），你可以将5加到x上，而无需重复输入x：

```
In [7]: x += 5

In [8]: x
Out[8]: 15
```

要创建增强赋值运算符，只需在等号（=）前加上数学运算符（表7-1）。例如，要将x乘以2，你可以输入以下内容：

```
In [9]: x *= 2

In [10]: x
Out[10]: 30
```

注意，由于你将每个表达式的结果赋给变量x，因此每个表达式都可以在前一个表达式的基础上构建。

#### 运算符优先级

Python中的数学表达式使用熟悉的优先级规则（表7-2）。括号内的表达式总是最先执行，同一优先级内的操作从左到右计算。

## 表 7-2：数学运算符优先级

| 级别 | 运算符 | 描述 |
| :--- | :--- | :--- |
| 1（最高） | () | 圆括号 |
| 2 | ** | 幂运算 |
| 3 | -n, +n | 正负号 |
| 4 | *, /, //, % | 乘法、除法、整除、取模 |
| 5 | +, - | 加法和减法 |

以下是运算符优先级的实际应用示例。请在脑中跟随计算，看看你得到的答案是否与 Python 一致：

```
In [11]: 10**2 + (6 - 2) / 2 * 3
Out[11]: 106.0
```

优先级会影响你在表达式中如何使用*空格*。例如，以下表达式可以执行，但你可能会觉得它不如前一个版本易读：

```
In [12]: 10 ** 2 + (6-2)/2*3
Out[12]: 106.0
```

你可以在 PEP8 (https://pep8.org/) 中找到提高表达式可读性的指南。虽然有一些固定规则——例如，永远不要使用超过一个空格，数学运算符两侧始终使用相同数量的空格，以及在赋值运算符（=）和增强赋值运算符（如 +=）两侧各加一个空格——但你基本上可以自由判断。如果你视力不佳，可能会倾向于使用比推荐更多的空格。

#### math 模块

Python 标准库包含一个 `math` 模块，它提供了对底层 C 库函数的访问。*函数*就像执行一项或多项任务的小程序。它们将这些程序的细节隐藏起来，以便你可以编写更简洁的代码。

要使用一个函数，请输入函数名，后跟圆括号。你在圆括号中输入的值或变量将作为输入传递给函数。我们将在第 11 章更详细地探讨函数，包括如何编写自己的自定义函数。

相关的函数组通常被收集到*模块*中。`math` 模块让你能够高效地执行常见且有用的数学计算，包括处理阶乘、二次方程以及三角函数、指数函数和双曲函数。它还包括常量，如 $\pi$ 和 $e$。表 7-3 列出了部分可用函数。

要使用 `math` 模块，你首先必须使用 `import` 语句*导入*它。可以将其想象成从图书馆借书。由于实际上有成千上万个可用模块，你不会希望它们全部默认加载。这就像把图书馆里所有的书架一次性清空到你的桌子上。相反，你只拿取需要的书。导入模块在计算机内存方面遵循这一原则。

**表 7-3：Python math 模块函数子集**

| 函数 | 描述 |
| :--- | :--- |
| `ceil(x)` | 返回大于或等于 x 的最小整数 |
| `fabs(x)` | 返回 x 的绝对值，作为浮点数 |
| `factorial(x)` | 返回 x 的阶乘 |
| `floor(x)` | 返回小于或等于 x 的最大整数 |
| `frexp(x)` | 返回 x 的尾数和指数，以 (m, e) 对的形式 |
| `isnan(x)` | 如果 x 是 NaN（非数字），则返回 True |
| `exp(x)` | 返回 e**x |
| `log(x[, b])` | 返回以 b 为底的 x 的对数（默认为 e） |
| `log2(x)` | 返回以 2 为底的 x 的对数 |
| `log10(x)` | 返回以 10 为底的 x 的对数 |
| `pow(x, y)` | 返回 x 的 y 次幂 |
| `sqrt(x)` | 返回 x 的平方根 |
| `acos(x)` | 返回 x 的反余弦值 |
| `asin(x)` | 返回 x 的反正弦值 |
| `atan(x)` | 返回 x 的反正切值 |
| `atan2(y, x)` | 返回 y / x 的反正切值 |
| `cos(x)` | 返回 x 的余弦值 |
| `hypot(x, y)` | 返回欧几里得范数，sqrt(x**2 + y**2) |
| `sin(x)` | 返回 x 的正弦值 |
| `tan(x)` | 返回 x 的正切值 |
| `degrees(x)` | 将 x 从弧度转换为角度 |
| `radians(x)` | 将 x 从角度转换为弧度 |

让我们使用 `math` 模块来计算 45 度的余弦值：

```
In [13]: import math

In [14]: x = math.radians(45)

In [15]: math.cos(x)
Out[15]: 0.7071067811865476
```

首先导入 `math` 模块，将 45 转换为弧度（Python 中所有三角函数计算都使用弧度），并将结果赋值给变量 x。注意，你输入模块名称，后跟一个点（.），然后是 `radians()` 函数，并在圆括号中放入要转换的角度。以这种方式使用点称为*点表示法*。它告诉 Python 使用 `math` 模块的 `radians()` 函数。你可以将其视为表示所有格的撇号：“math 的 `radians()` 函数。”

最后，对 x 调用 `cos()` 函数。你也可以将此值赋给一个变量，如下所示：

```
In [16]: cos_x = math.cos(x)

In [17]: cos_x
Out[17]: 0.7071067811865476
```

接下来，让我们使用 `math` 来访问 π 并计算直径为 100 单位的圆的周长：

```
In [18]: 100 * math.pi
Out[18]: 314.1592653589793
```

`math` 模块能很好地处理基础数学，但对于更高级的功能，如微积分，你将需要使用外部库，如 *SymPy*，我们将在后面的章节中探讨。同时，要了解更多关于 `math` 的信息，并查看可用函数和常量的完整列表以及详细文档，请访问 https://docs.python.org/3/library/math.xhtml。

> **注意**

回忆你最近学到的信息有助于你保留知识。花几分钟时间完成这个简短的测验。你可以在附录中找到答案和建议。

### 测试你的知识

1. 判断对错：语句是计算指令，其求值结果为单个值。
2. 表达式 12%4 的求值结果是：
   a. 3
   b. 48
   c. 0
   d. 12.4
3. 优先级最高的数学运算符是：
   a. 幂运算 (**)
   b. 整除 (//)
   c. 圆括号 (())
   d. 正负号 (-n, +n)
4. 编写一行代码，首先计算 42 的平方根，然后将结果提升到 4 次幂。

#### 错误消息

一旦你开始编码，你就会犯错。一个问题是计算机比人类更拘泥于字面意思。你和我可以在上下文含义、语法甚至拼写方面非常灵活，但对于计算机来说，所见即所得（图 7-2）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_259_0.png)

图 7-2：计算机对一切都照字面理解。

你不能像弯曲人类语言的语法规则那样弯曲 Python 的语法规则。当你尝试在 Python 中执行非法操作时，例如将一个数除以零，它会停止执行并显示错误消息，这个过程称为*引发异常*。

让我们看一个人类可以处理但 Python 不能处理的例子：

```
In [16]: 25 / 'five'
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_8852/1797604750.py", line 1, in <module>
    25 / 'five'

TypeError: unsupported operand type(s) for /: 'int' and 'str'
```

Python 显示了一条错误消息，指示 `TypeError`，因为你尝试将一个整数（`int`）除以一个文本字符串（`str`）。虽然你和我很容易猜出正确答案，但 Python 甚至不会尝试，因为你混合了*数据类型*（稍后会详细介绍）。对 Python 来说，这就像用 25 除以“Steve”一样荒谬。

现在，让我们尝试除以零：

```
In [20]: x = 42 / 0
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_22688/3599633117.py", line 1, in <module>
    42 / 0

ZeroDivisionError: division by zero
```

这引发了恰如其名的 `ZeroDivisionError`，并再次提供了一个称为*回溯*的记录，它描述了解释器在你的代码中遇到问题的位置。在这种情况下，回溯包括导致异常的赋值语句和遇到的错误类型。对于某些错误，它还会提供一个指针（^）来指示异常在行中的位置。

> **注意**

*在许多情况下，是回溯中引用行的前一行导致了问题。所以一定要记得向上看！*

了解解释器遇到的错误类型将帮助你在犯错时调试代码。表 7-4 列出了一些你将遇到的常见错误类型（你可以在 https://docs.python.org/3/library/exceptions.xhtml 找到更多）。如果现在不理解它们也不用担心。到本入门结束时，它们应该会更有意义。

**表 7-4：一些常见的 Python 错误类型**

| 错误类型 | 抛出时机... |
| :--- | :--- |
| SyntaxError | 遇到语法错误时。 |
| IndexError | 尝试访问无效索引处的项时。 |
| ModuleNotFoundError | 找不到模块或包时。 |
| KeyError | 找不到字典键时。 |
| ImportError | 加载模块或包时出现问题。 |
| StopIteration | next() 函数超出迭代器项时。 |
| TypeError | 将操作或函数应用于不适当类型的数据时。 |
| ValueError | 函数的参数类型不适当。 |
| NameError | 找不到对象（变量、函数等）。 |
| RecursionError | 超过最大递归深度（长时间运行的循环终止）。 |
| ZeroDivisionError | 除法运算中的分母为零。 |
| MemoryError | 操作内存不足。 |
| KeyboardInterrupt | 用户在执行期间按下中断键（如 CTRL-C）。 |

错误没什么大不了的。回溯的最后一行包括错误类型和简要说明（例如 `NameError: name 'load' is not defined`）。如果你将这一行复制并粘贴到搜索引擎中，你会找到很多友好的解释。

比回溯报告和官方文档中提供的那些过于技术性的描述更容易理解。

接下来，我们将探讨处理特定异常的方法，以便程序在遇到异常时能够继续运行，而不是崩溃。如果内置的异常类型不足以满足需求，还可以为特定程序编写自定义异常。

#### 数据类型

正如错误有类型一样，Python 中的每个值都会自动被赋予特定的数据类型。这使得 Python 能够区分字母（如 "abc"）和数字（如 "123"）。

同样的原则也适用于人类。我们不会尝试将字母相乘（除非是在做代数运算），也不会用数字给孩子取名（除非你是埃隆·马斯克）。无需刻意思考，我们的大脑就能识别不同类型的数据，并在对数据进行分类后，知道如何使用它们。

在计算机科学中，*数据类型*是一种分类，它规定了对象可以持有哪些值（换句话说，哪些输入是可接受的）以及如何使用它们（可以执行哪些操作，例如将文本转换为小写）。许多编程语言使用*静态类型*，要求你为创建的任何变量显式声明数据类型，而 Python 使用*动态类型*，变量可以是任何数据类型，甚至在执行过程中可以改变类型。这使得 Python 成为一种更友好的语言，但代价是使用静态类型的语言在捕获错误方面表现更好，因为它们可以在程序运行前检查数据是否被正确使用。

> **注意**

*Python 允许使用类型提示进行可选的静态类型声明。我们在此不作介绍，但你可以在 https://www.python.org/dev/peps/pep-0484/ 了解更多。*

让我们首先了解一些你将在 Python 中使用的内置数据类型（表 7-5）。由于数字和文本几乎出现在每个计算机程序中，这里我们将重点介绍三种数据类型：*字符串*、*整数*和浮点数（float）；其他数据类型将在后续章节中介绍。这三种数据类型在表 7-5 中以粗体突出显示。

表 7-5：一些常见的数据类型

| 类别 | 数据类型 | 示例 |
| :--- | :--- | :--- |
| **数值类型** | **整数** | **-1, 0, 1, 4000** |
| **数值类型** | **浮点数** | **-1.5, 0.0, 0.33, 4000.001** |
| 数值类型 | 复数 | a = 4 + 3j |
| **文本类型** | **字符串** | **'a', "b", "Hello, world"** |
| 序列类型 | 元组 | (2, 5, 'Pluto', 4.56) |
| 序列类型 | 列表 | [2, 5, 'Pluto', 4.56] |
| 序列类型 | 范围 | range(0, 10, 1) |
| 集合类型 | 集合 | {2, 5, 'Pluto', 4.56} |
| 集合类型 | 冻结集合 | frozenset({2, 5, 'Pluto', 4.56}) |
| 映射类型 | 字典 | {'key': 'value'} |
| 布尔类型 | 布尔值 | True, False |

表 7-5 中未列出的其他二进制类型包括字节、字节数组和内存视图。有关所有这些内置类型的更多信息，请访问 https://docs.python.org/3/library/stdtypes.xhtml。

#### 访问数据类型

你可以使用 Python 内置的 `type()` 函数来查询数据类型。在括号中输入一个值或变量，如下所示：

```
In [21]: type(0.5)
Out[21]: float

In [22]: type(0)
Out[22]: int
```

你也可以使用 `isinstance()` 函数来检查一个变量是否是特定数据类型的实例。例如，要检查整数 42 是整数还是字符串，可以在括号中输入 42 以及你要检查的数据类型，如下所示：

```
In [23]: x = 42

In [24]: isinstance(x, int)
Out[24]: True

In [25]: isinstance(x, str)
Out[25]: False
```

与人脑非常相似，Python 可以根据上下文识别数据类型。没有小数点的数字被视为整数。带有小数点的数字是浮点数，即使小数点后没有数值（例如 5.）。字符串通过将字符括在引号中来识别（例如 "Hello" 或 '123'）。

#### 整数

*整数*类型表示整数，如 0、42 和 5,280。整数的长度仅受系统最大可用内存的限制。

Python 通过没有小数点来识别整数：

```
In [26]: whole_number = 42

In [27]: type(whole_number)
Out[27]: int
```

处理大数字时，你可以使用下划线 (_) 来分隔千位，例如用 15_000_000 表示 15000000。Python 不需要这个分隔符来理解这些值，但这样阅读起来会更容易。它可以减少输入错误，并省去你数很多零的麻烦：

```
In [28]: 30_000_000 * 2
Out[28]: 60000000
```

本章后面，我们还将探讨如何使输出更具可读性。

#### 浮点数

*浮点数*或*浮点数*有小数点。它们包括 0.0、0.42 和 3.14159。浮点数有 15 到 17 位有效数字的精度。由于通用 CPU 需要以二进制系统存储数字，导致的小舍入误差意味着浮点数并不总是完全精确。例如，请注意以下加法结果多出了 0.0000000000000004：

```
In [29]: 0.1 + 0.1 + 0.1
Out[29]: 0.30000000000000004
```

如果你在科学工作中需要更精确的精度，可以使用内置的 `decimal` 模块 (https://docs.python.org/3/library/decimal.xhtml)。有关浮点数精度的更多信息，请参阅 https://docs.python.org/3/tutorial/floatingpoint.xhtml。

#### 转换浮点数和整数

使用整数的运算有时返回整数，有时返回浮点数。在控制台中尝试以下操作：

```
In [30]: x = 42 * 2

In [31]: x
Out[31]: 84

In [32]: type(x)
Out[32]: int

In [33]: y = 42 / 2

In [34]: y
Out[34]: 21.0

In [35]: type(y)
Out[35]: float
```

尽管大多数整数之间的运算总是产生整数，但除法可能不会（例如 42 / 5）。因为整数除以整数可能产生浮点数，所以 Python 会自动将商转换为浮点值，即使结果仍然是整数。

从一种数据类型转换为另一种数据类型的过程称为*类型转换*。这可以*隐式*发生，如前面的示例，也可以*显式*发生，即你使用预定义的函数。显式类型转换通常用于用户输入，以确保输入值是后续操作所需的正确类型。

在 Python 中，你可以通过多种方式将整数转换为浮点数。一种是在同一个数学运算中组合它们。请注意，将浮点值加到整数上会将该整数转换为浮点数：

```
In [36]: x = 5

In [37]: type(x)
Out[37]: int

In [38]: x += 0.0

In [39]: type(x)
Out[39]: float
```

你也可以使用内置函数 `float()` 进行显式类型转换：

```
In [40]: x = float(5)
```

如果 x 是整数，以下方法也有效：

```
In [41]: x = float(x)
```

要将浮点数转换为整数，请使用内置函数 `int()`：

```
In [42]: y = 5.8
In [43]: y = int(y)
In [44]: y
Out[44]: 5
```

请注意，`int()` 只是丢弃小数部分，保留小数点左边的整数部分。如果你想考虑任何小数余数，则需要使用四舍五入。

#### 四舍五入

要将浮点数四舍五入到最近的整数，而不是仅仅移除小数部分，你需要使用内置的 `round()` 函数。在下面的示例中，我们使用 `round()` 将浮点数 5.89 四舍五入到最近的整数 6：

```
In [45]: y = 5.89
In [46]: y = round(5.89)
In [47]: y
Out[47]: 6
In [48]: type(y)
Out[48]: int
```

`round()` 函数默认四舍五入到没有小数位，并返回一个整数。要指定四舍五入的有效位数，请在要四舍五入的值后面加上该数字。在下面的示例中，我们将变量 y 的值四舍五入到一位小数：

```
In [49]: y = 5.89
In [50]: y = round(y, 1)
In [51]: y
Out[51]: 5.9
```

因为保留了小数点后的值，y 仍然是浮点数。在交互式控制台中工作时，你也可以直接对数字进行四舍五入，而无需使用变量：

```
In [52]: round(5.678, 2)
Out[52]: 5.68
```

如果一个浮点值恰好位于两个整数值的中间，四舍五入函数会将奇数向上舍入，偶数向下舍入，如下所示：

```
In [53]: round(5.5)
Out[53]: 6
In [54]: round(4.5)
Out[54]: 4
```

从前面的示例中可以看出，在处理数字时，你应该始终注意数据类型。整数在代码处理过程中可以自动转换为浮点数，反之亦然。例如，执行任何*使用*浮点数的操作（如 5 *= 1.0）或*产生*浮点数的操作（如 5 /= 3）都会产生浮点数。

### 测试你的知识

- 5. 编写一个会引发 `SyntaxError` 的表达式。
- 6. 你期望表达式 `round('Alice')` 会产生什么错误：
    a. `TypeError`
    b. `ValueError`
    c. `NameError`
    d. `SyntaxError`
- 7. 将 π 四舍五入到五位小数。
- 8. 使用 Python 确定此对象的数据类型：(1, 2, 3)。
- 9. 正确还是错误：浮点数中有时出现的微小不准确是 Python 特有的问题。

#### 字符串

字符串，也称为字符串字面量，就是我们通常所说的文本值。你可以通过引号来识别它们。编程中最著名的字符串值 "Hello, World!" 通常是你要学习打印的第一个东西。

字符串应该用引号括起来，引号标记了字符串的开始和结束。在控制台中，输入：

```
In [55]: a_string = "Hello, World!"

In [56]: print(a_string)
Hello, World!

In [57]: type(a_string)
Out[57]: str

In [58]: type('1234')
Out[58]: str

In [59]: """Multiline strings can be encased in triple quotes \n    ...: so you don't have to type the marks over and over \n    ...: like a chump."""
Out[59]: "Multiline strings can be encased in triple quotes so you don't have
to type the marks over and over like a chump."
```

通常，你应该用单引号将字符串括起来，但如果你需要在字符串中包含一个单引号，比如作为撇号，你可以使用双引号，如第 In [55] 行所示。在第 In [58] 行，注意如果数字被引号括起来，它们会被当作字符串处理。如果不将它们转换为数字类型（如整数或浮点数），你将无法在数学表达式中使用这些数字。

三引号（`"""`）允许你将字符串跨多行书写。虽然计算机不关心一行代码有多长，但人类关心。为了可读性，PEP 8 建议最大行长度为 79 个字符。如果你想写一个非常长的字符串，比如用于代码内文档，你可以在字符串的开头和结尾使用三引号，如第 In [59] 行所示。

为了遵守行长度指南，你可以使用行续接字符（`\`）在三引号之间换行。但请注意，如果你使用的是带单引号或双引号的字符串，你需要将其放在字符串外部，如下所示：

```
In [60]: 'Hello, ' \n    ...: 'World!'
Out[60]: 'Hello, World!'
```

三引号还允许你向程序中添加简单的绘图，例如在井字棋游戏中显示棋盘位置的网格：

```
"""
0 | 1 | 2
---------
3 | 4 | 5
---------
6 | 7 | 8
"""
```

最后，你可以使用 `str()` 函数将其他数据类型转换为字符串。以下示例将一个整数转换为字符串：

```
In [61]: x = 42

In [62]: type(x)
Out[62]: int

In [63]: x = str(x)

In [64]: type(x)
Out[64]: str
```

> **注意**

*在底层，字符串是 Unicode 字符序列，Unicode 是一种国际编码标准，其中每个字母、数字或符号都被分配了一个唯一的数值。Unicode 确保世界各地的计算机都将 A 看作 A，将 ☺ 看作笑脸。*

#### 转义序列

*转义序列*是特殊字符，允许你将原本非法的文本插入字符串中。在上一节中，我们能够通过首先将字符串括在三引号中来包含单引号撇号。使用反斜杠（`\`）转义字符，*在引号内*使用，我们可以只使用单引号：

```
In [65]: print('I don\'t have a banana.')
I don't have a banana.
```

请注意，反斜杠不会出现在最终字符串中。要打印反斜杠字符，你需要用另一个反斜杠对其进行转义：

```
In [66]: print("I don't have an apple\banana.")
I don't have an apple\banana.
```

表 7-6 列出了一些有用的转义序列及其结果。

表 7-6：有用的 Python 转义序列

| 转义序列 | 结果 |
| :--- | :--- |
| \' | 单引号 (') |
| \" | 双引号 (") |
| \\ | 反斜杠 (\) |
| \a | ASCII 响铃（例如在 Windows 10 中使用 `print('\a')`） |
| \n | ASCII 换行符 |
| \r | ASCII 回车符 |
| \t | ASCII 制表符 |

有关完整的转义序列列表，请访问文档 https://docs.python.org/3/reference/lexical_analysis.xhtml。

#### 原始字符串

原始字符串不识别转义序列。当你需要处理大量反斜杠时，例如在 Windows 路径名中，这很有帮助。在普通字符串中，你必须使用 `\` 转义序列来转义反斜杠，这可能会变得很麻烦：

```
In [67]: print('C:\Users\hanna\anaconda3\envs')
C:\Users\hanna\anaconda3\envs
```

使用原始字符串，所见即所得。要使用它，只需在字符串的第一个引号之前添加一个 `r` 前缀：

```
In [68]: print(r'C:\Users\hanna\anaconda3\envs')
C:\Users\hanna\anaconda3\envs
```

##### 运算符重载

Python 可以根据运算符是用于数字还是字符串来应用上下文。一个运算符对不同数据类型执行不同操作被称为*运算符重载*。这听起来很糟糕，但事实并非如此。要查看示例，请输入以下代码：

```
In [69]: 'Hello, ' + 'world!'
Out[69]: 'Hello, world!'
```

当与字符串一起使用时，`+` 加法运算符变成了*字符串连接*运算符。还要注意，空格是合法字符，所以我在 Hello 末尾的单引号前添加了一个空格。或者，空格也可以添加在 world 之前，或者完全分开，如下所示：

```
In [70]: 'Hello,' + ' ' + 'world!'
Out[70]: 'Hello, world!'
```

同样，当字符串乘以整数时，`*` 乘法运算符变成了*字符串复制*运算符：

```
In [71]: 'Ha' * 7
Out[71]: 'HaHaHaHaHaHaHa'
```

这在脚本中绘图时很有用，例如在代码中生成分隔线：

```
In [72]: '-' * 20
Out[72]: '--------------------'
```

当然，你不能轻易地在数据类型之间混合使用这些运算符。例如，你不能将数字加到字符串上，也不能将两个单词相乘。

#### 字符串格式化

在许多情况下，你会想要创建一个包含其他字符串的字符串。例如，你可能想在 `print()` 函数中引用一个变量。*格式化字符串*，也称为 *f-字符串*，使这变得容易。你只需要在字符串前加上一个 `f`，并将变量名放在花括号中，如下所示：

```
In [73]: solute = 'salt'
In [74]: solvent = 'water'
In [75]: print(f'{solute} dissolves in {solvent}')
salt dissolves in water
```

> 注意

如果你在控制台中工作，你可以省略 `print()` 函数并直接应用 f-字符串（例如：`f'{solute} dissolves in {solvent}'`）。

在 f-字符串中，花括号中的表达式在运行时被求值：

```
In [76]: print(f"The circumference of a 10-inch circle is {10 * 3.14159}")
The circumference of a 10-inch circle is 31.4159
```

你还可以使用 f-字符串指定文本的对齐方式，从而创建表格输出。在以下示例中，保留了 25 个空格，`<` 将这些空格左对齐，`^` 将文本居中，`>` 右对齐：

```
In [77]: print(f'{"output1" : <25}')
...: print(f'{"output2" : ^25}')
...: print(f'{"output3" : >25}')
output1
            output2
                      output3
```

你可以使用 f-字符串来格式化数值。要为长数字添加逗号，请使用以下格式：

```
In [78]: long_number = 93000000

In [79]: print(f'{long_number:,}')
93,000,000
```

要使用科学计数法，请使用 `e` 限定符：

```
In [80]: speed_of_light = 299792458

In [81]: print(f'{speed_of_light:e}')
2.997925e+08
```

要将数字格式化为特定精度，请使用 `f` 限定符。例如，要将欧拉数 *e* 打印到小数点后三位，请输入：

```
In [82]: e = 2.718281828459045

In [83]: print(f'{e:.3f}')
2.718
```

要将数字转换为百分比，请使用 `%` 限定符。包含一个数字以指定要保留的小数位数：

```
In [84]: num = 0.456

In [85]: print(f'{num:.2%}')
45.60%
```

如你所见，f-字符串使代码非常易读，只要你的变量名有意义。

> 测试你的知识

10. 如果 x = '30_000_000'，x 是什么数据类型？
11. 在 Jupyter Qt 控制台中运行代码 `f'{3.14159:.2f}'` 的结果是以下哪一项？
    a. '3.14'
    b. '314,159'
    c. '3.141590e+00'
    d. '314.15%'
12. 在文本编辑器中画一只猫头鹰并将其打印到屏幕上。每行代码不应超过 79 个字符。
13. 编写一个程序，将 1,824 秒转换为分钟和秒，然后打印结果。

#### 字符串切片

字符串中的每个字符都有一个唯一的索引，用于定位它在字符串中的位置。可以将此视为字符的地址。Python 从 0 开始计数；因此，字符串中第一个字符的索引是 0，而不是 1。

在控制台中，输入以下内容以检索字符串 'PYTHON' 中的第一个和最后一个字符：

```
In [86]: x = 'PYTHON'

In [87]: x[0]
Out[87]: 'P'

In [88]: x[5]
Out[88]: 'N'
```

要使用索引，请输入变量名（例如 x）以及方括号（`[]`）中所需的索引。请注意，尽管 PYTHON 有六个字符，但最后一个索引是 5，再次因为 Python 从 0 开始计数。

如果你请求的索引超出了字符串的末尾，你会得到（非常常见的）索引超出范围错误：

```
In [89]: x[6]
Traceback (most recent call last):

  File "<ipython-input-89-04aa5bc9ecce>", line 1, in <module>
    x[6]

IndexError: string index out of range
```

你也可以使用索引对字符串（以及许多其他数据类型）进行*切片*。切片允许你将字符串分割成更小的部分。例如，你可能想取前三个字符、最后两个字符、中间的字符等等。

要切片一个字符串，请输入包含你感兴趣字符的端点。例如，要获取 `PYTHON` 的前三个字符，请输入以下内容：

```
In [90]: x[0:3]
Out[90]: 'PYT'
```

请注意，你得到了索引为 0、1 和 2 的字符，但不包括索引为 3 的字符。切片时，Python 会获取*直到*但*不包括*结束索引的所有内容。

因为起始和结束索引使用得非常频繁，Python 提供了一种简写技术，你可以省略这些索省略这些索引。重新运行前面的代码，省略 0：

```
In [91]: x[:3]
Out[91]: 'PYT'
```

要返回整个字符串，你可以只使用冒号：

```
In [92]: x[:]
Out[92]: 'PYTHON'
```

你也可以通过指定步长在字符串中进行更大跨度的移动。默认步长为 1。如果你想从开头开始并每隔一个字符取一个，请添加另一个冒号，后跟步长 2：

```
In [93]: x[::2]
Out[93]: 'PTO'
```

需要额外的冒号，因为我们使用的是语法 `x[start:end:step]`。当未提供值时，Python 默认为方便起见，会获取起始和结束索引。

你可以向前或向后切片字符串。要反向切片，你使用*负*索引。例如，如果你只想获取字符串的末尾部分，可以在切片时使用负索引。要分别获取最后一个字符和最后三个字符，请输入：

```
In [94]: x[-1]
Out[94]: 'N'

In [95]: x[-3:]
Out[95]: 'HON'
```

请注意，反向的“第一个”索引是 -1，而不是你可能预期的 0。
要反向打印字符串，请使用 -1 一次向后移动一个字符：

```
In [96]: x[::-1]
Out[96]: 'NOHTYP'
```

#### 成员运算符

`in` 和 `not in` 运算符告诉你一个字符或子字符串是否存在于字符串中。例如：

```
In [97]: 'e' in 'scientist'
Out[97]: True

In [98]: 'engineer' not in 'I am a scientist'
Out[98]: True
```

此功能在条件语句中很有用，我们将在后面更详细地介绍。例如，如果你想知道 'Waldo' 是否是变量 x 中包含的字符串的一部分，你可以输入以下内容：

```
In [99]: x = "Here's Waldo!"

In [100]: if 'Waldo' in x:
    ...:     print("I found Waldo!")
I found Waldo!
```

#### 字符串方法

数据类型的一个优点是它们带有方法（一种函数），可以帮助你操作它们。方法代表数据类型可以执行的操作。例如，虽然 `in` 运算符告诉你一个字符或子字符串*存在*，但它没有告诉你它出现了多少次。如果你想计算出现次数，你可以使用 `count()` 方法。

要计算小写字母“i”在字符串“I am a scientist”中出现的次数，请输入字符串（或表示字符串的变量），后跟一个点（.）和 count() 方法，并在括号中放入你要搜索的字符或子字符串：

```
In [101]: 'I am a scientist'.count('i')
Out[101]: 2
```

Python 附带了一个很长的字符串方法列表（参见 https://docs.python.org/3/library/stdtypes.xhtml#string-methods/）。一些更常用的方法列在表 7-7 中。你应该用你的特定字符串或子字符串替换粗体文本。斜体文本是可选的。例如，如果你选择忽略 start 和 end 索引选项，它们默认为字符串的起始和结束索引。

表 7-7：常用字符串方法

| 方法 | 描述 |
|---|---|
| str.capitalize() | 将第一个字符大写，其余字符小写 |
| str.count(sub, start, end) | 计算字符或子字符串的出现次数 |
| str.endswith(suffix, start, end) | 如果字符串以后缀结尾则返回 True |
| str.find(sub, start, end) | 返回在切片中找到子字符串的最低索引 |
| str.isalnum() | 如果所有字符串字符都是字母数字则返回 True |
| str.isalpha() | 如果所有字符串字符都是字母则返回 True |
| str.isdigit() | 如果所有字符串字符都是数字则返回 True |
| str.islower() | 如果所有字符串字符都是小写则返回 True |
| str.isupper() | 如果所有字符串字符都是大写则返回 True |
| str.lower() | 将所有有大小写的字符更改为小写 |
| str.replace(old, new, count) | 用新子字符串替换旧子字符串 |
| str.split(sep=None, maxsplit=-1) | 返回以“sep”字符为分隔符的单词列表 |
| str.startswith(prefix, start, end) | 如果字符串以前缀开头则返回 True |
| `str.strip(chars)` | 移除前导和尾随字符；如果未指定字符则移除空白 |
| `str.title()` | 将每个单词的第一个字符大写 |
| `str.upper()` | 将所有有大小写的字符更改为大写 |

因为字符串是*不可变*的（不可更改的），这些方法返回字符串的*副本*，而不是更改原始对象。在控制台中输入以下内容：

```
In [102]: x = 'string'

In [103]: print(x.upper())
STRING

In [104]: x
Out[104]: 'string'
```

在这个例子中，你将一个小写字符串（`'string'`）赋值给了 `x` 变量。然后你在打印它时调用了 `x` 上的 `upper()` 字符串方法。Python 能够看到并使用大写字符串，但当你稍后使用 `x` 变量时，它仍然是原始的小写形式。

要使 `x` 始终引用一个大写字符串，你需要将其重新赋值给自身，如下所示：

```
In [105]: x = x.upper()

In [106]: x
Out[106]: 'STRING'
```

要看到字符串不可变性的另一个例子，让我们尝试使用索引将 `'STRING'` 中的 `I` 更改为 `A`：

```
In [107]: x[3] = 'A'
Traceback (most recent call last):

File "<ipython-input-106-124534701dc6>", line 1, in <module>
    x[3] = 'A'

TypeError: 'str' object does not support item assignment
```

这引发了 `TypeError`，因为字符串数据类型是不可变的。

要（某种程度上）绕过不可变性，请使用 `replace()` 方法，这需要创建一个新变量：

```
In [108]: old_string = "I'm the old string."

In [109]: new_string = old_string.replace('old', 'new')

In [110]: new_string
Out[110]: "I'm the new string."
```

split() 方法将字符串分解并返回一个列表数据类型（在第 9 章介绍）。例如：

```
In [111]: caesar_said = 'Tee-hee, Brutus.'

In [112]: words = caesar_said.split()

In [113]: print(words)
Out[113]: ['Tee-hee,', 'Brutus.']
```

如果你仔细观察结果，你会注意到标点符号与单词混在一起。

默认情况下，split() 使用空格作为分隔符来分割字符串。你也可以指定一个分隔符，例如连字符，或者在以下情况下，一个带尾随空格的逗号：

```
In [114]: words = caesar_said.split(sep=', ')

In [115]: words
Out[115]: ['Tee-hee', 'Brutus.']
```

请注意，与输出行 out[113] 相比，逗号不再附着在 Tee-hee 上，但句点仍然附着在 Brutus 项上。

要剥离标点符号，请导入 string 模块（其中包含一个标点字符串），并使用内置的 translate() 函数来消除它们：

```
In [116]: from string import punctuation

In [117]: print(punctuation)
!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~

In [118]: no_punc = caesar_said.translate(str.maketrans('', '', punctuation))

In [119]: no_punc
Out[119]: 'Teehee Brutus'
```

maketrans() 方法接受三个参数；前两个是空字符串（''），第三个是要移除的标点符号列表。这告诉函数将所有标点符号替换为 None。

现在，你可以按空格分割字符串，只得到单词列表：

In [120]: no_punc.split()
Out[120]: ['Teehee', 'Brutus']

请注意，Out[120]行中剩余的逗号是列表的一部分，用于分隔列表中的项目，例如 Teehee 和 Brutus。它不被视为字符串的一部分。还要注意，Teehee 中的连字符消失了。这是因为标点字符串中包含了一个连字符。

使用 Python 从字符串中去除不需要的字符有很多方法。对于处理大量文本，你会想使用*正则表达式*（regex）或*自然语言处理*库。这些工具是专门为处理文本而设计的，我们将在第 15 章中探讨其中一些。

#### 检验你的知识

- 14. 运行代码 'latchstring'[2:8] 的结果是以下哪个？
    a. 'atchstr'
    b. 'tchstr'
    c. 'gnirts'
    d. 'atchst'

- 15. 要获取字符串值的子集，你应该使用：
    a. 负索引
    b. 字符串迭代
    c. 增强运算符
    d. 字符串切片

- 16. 运行代码 'latchstring'[12] 会导致：
    a. 语法错误
    b. StopIteration 错误
    c. IndexError 错误
    d. ValueError 错误

- 17. 使用之前的 caesar_said 示例，使用 translate() 函数删除所有标点符号，*除了*连字符。

- 18. 将字符串 'impractical python projects' 转换为“标题”格式。

### 总结

在本章中，你学习了*表达式*是计算出单个值的指令，就像数学公式一样。*语句*表达要执行的某些操作，但不会计算出一个值。*运算符*是用于表示动作或过程的符号，执行函数或以某种方式操作值。

你还学习了*变量*是存储在内存中的数据的*标签*。变量有*名称*和*值*。Python 中的每个值都自动分配一个*数据类型*，你学习了三种最基本的类型：*整数*、*浮点数*和*字符串*。

在下一章中，你将学习更多关于变量的知识，变量是让你连接和操作数据的对象。

# 8
## 变量

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_280_0.png)

变量是初学者程序员需要理解的最重要的概念之一，因此本章将详细探讨这些特性。从技术上讲，变量是用于存储值的保留内存位置。它是内存中对象的引用或*指针*，但它本身不是对象。变量让你能够访问和操作每个对象的关联元数据（*属性*）和功能（*方法*）。

在上一章中，你学习了如何给变量赋值。在本章中，你将学习更多关于赋值语句的知识，了解如何清晰地命名变量，使用内置函数获取用户输入，并练习比较一个变量与另一个变量。

#### 变量具有标识

Python 将数据和操作这些数据的函数封装到称为*对象*的命名实体中。作为语言的基本构建块，Python 中的一切都是对象，每个对象都有一个*标识*（内存地址）、一个*类型*和一个*值*。数字 42 是一个对象，句子“Hello, world!”也是一个对象。对象的标识和类型永远不会改变，但其值有时可以改变。

变量可以被视为对象的标签。就像你可以有多个名字和昵称（图 8-1）一样，Python 中的一个对象可以被多个变量引用。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_281_0.png)

图 8-1：我们可以有多个名字；Python 中的对象也可以。

当你使用赋值语句，例如 x = 5 时，变量 x 被初始化为对等号右侧对象的引用。它还被赋予一个整数作为标识。这个数字对于所有现有对象都是唯一的。你可以使用 Python 自带的内置 id() 函数查看这个数字。请注意，你在计算机上看到的 ID 号可能与我的不同。

```
In [1]: x = 5

In [2]: id(x)
Out[2]: 140718638636928
```

你可以通过给变量赋新值来覆盖它：

```
In [3]: x = 15

In [4]: id(x)
Out[4]: 140718638637248
```

重新赋值的 x 现在有了一个新的标识。在第一个例子中，变量 x 是对一个值为 5 的整数对象的引用。当你用新值 15 覆盖 x 时，旧对象继续存在，但如果没有变量引用它，它的*引用计数*就会变为零。此时，它将被*垃圾回收*，这是 Python 定期回收不再使用的内存块的过程。在其他一些语言中，你必须在代码中手动指定和释放内存分配。Python 自动管理内存和“清理自身混乱”的能力使其成为一种非常友好的语言！

因为变量只是引用，所以多个变量可以指向同一个对象：

```
In [5]: x = 42

In [6]: id(x)
Out[6]: 140718638638112

In [7]: y = x

In [8]: y
Out[8]: 42

In [9]: id(y)
Out[9]: 140718638638112
```

通过在 In [7] 行将 x 赋值给 y，两个变量现在都引用同一个对象，正如它们具有相同的标识所证明的那样。这种内存高效的行为类型称为*别名*。

如果你覆盖 x，它的标识会改变，但 y 仍然指向“旧”对象：

```
In [10]: x = 50

In [11]: id(x)
Out[11]: 140718638638368

In [12]: y
Out[12]: 42

In [13]: id(y)
Out[13]: 140718638638112
```

因此，旧对象的引用计数大于一，所以它不会在垃圾回收期间被删除，并会保留下来供你在表达式、函数等中使用。

#### 给变量赋值

在 Python 中，将值赋给变量称为*绑定*。除了直接的“x = y”方法给变量赋值外，你还可以使用表达式、运算符重载、函数等进行赋值。基本上，值和返回值的东西都可以赋给变量。

##### 使用表达式

表达式的结果可以赋给变量：

```
In [14]: x = 6 * 7

In [15]: x
Out[15]: 42
```

##### 运算符重载

同样，你可以在给变量赋值时使用运算符重载。如上一章所述，运算符重载是指运算符能够以不同方式处理不同数据类型的能力。经典的例子是使用 + 号来添加数字*和*连接字符串。

运算符重载可以直接与字符串或其他变量一起使用。这里，我们将其与字符串一起使用：

```
In [16]: name = 'Hari ' + 'Seldon'

In [17]: print(name)
Hari Seldon
```

这里，与变量一起使用：

```
In [18]: first_name = 'Hari'

In [19]: surname = 'Seldon'

In [20]: full_name = first_name + ' ' + surname

In [21]: print(full_name)
Hari Seldon
```

在 In [20] 行，注意我是如何在名字之间添加空格的。没有它，打印结果将是 HariSeldon。
这是运算符重载的另一个例子：

```
In [22]: repeat_name = (full_name + ' ') * 5

In [23]: print(repeat_name)
Hari Seldon Hari Seldon Hari Seldon Hari Seldon Hari Seldon
```

注意你可以如何使用运算符的优先级。要查看影响，请在没有括号的情况下再次运行 In [22] 行并打印结果。

##### 使用函数

虽然我们还没有涵盖它们，但你可以在赋值语句中使用函数。这里，我们将使用内置的 count() 字符串方法与赋值语句：

```
In [24]: number_of_y_in_python = 'Python'.count('y')

In [25]: number_of_y_in_python
Out[25]: 1
```

在这种情况下，count() 方法返回值 1，然后存储在变量中。

##### 链式赋值和驻留

你可以使用链式赋值同时将相同的值赋给多个变量：

```
In [26]: answer_to_life = answer_to_the_universe = answer_to_everything = 42
```

有趣的是，Python 并没有为这些变量中的每一个创建一个新对象；它们都具有相同的标识：

```
In [27]: id(answer_to_life)
Out[27]: 140718641390624

In [28]: id(answer_to_the_universe)
Out[28]: 140718641390624

In [29]: id(answer_to_everything)
Out[29]: 140718641390624
```

为了提高处理速度，Python 在启动时创建了一个小的内存地址缓存。它将其中一些用于小整数值列表（-5 到 256）。使用引用代替相等对象副本的编程实践称为*驻留*。不在缓存中的较大值将获得新地址。例如：

```
In [30]: big_var1 = 5**9

In [31]: big_var2 = 5**9

In [32]: id(big_var1)
Out[32]: 2642973757040

In [33]: id(big_var2)
Out[33]: 2642973756016
```

一些字符串也会被 Python 作为优化而驻留。随着 Python 代码的编译，标识符（如变量名、函数名和类名）会被驻留。其他字符串也可能被驻留。Python 会根据代码逐个自动做出这个决定。

字符串驻留的一个优点是，当你比较两个变量时，Python 可以比较*内存地址*。这比逐个字符比较每个字符串更快。

通常，Python 的默认驻留已经足够，但你永远不应该依赖它。如果你需要*确保*一个字符串被驻留，请导入系统模块（`import sys`）并使用 `sys.intern()` 方法，将你的字符串放在括号中（参见 *https://docs.python.org/3/library/sys.xhtml*）。

#### 使用 f-字符串

你可以将 f-字符串（参见第 192 页的“字符串格式化”部分）与变量一起使用。只需在赋值语句前加上 `f`，后跟一个起始的单引号或双引号。将要使用的变量放在花括号内，然后添加结束引号。以下是一个示例：

```
In [34]: first_component = 'hydrogen'
In [35]: second_component = 'sulfide'
In [36]: compound = f'{first_component} {second_component}'
In [37]: print(compound)
hydrogen sulfide
```

你甚至可以在赋值语句中格式化字符串。例如：

```
In [38]: compound = f'{first_component.title()} {second_component.title()}'
In [39]: print(compound)
Hydrogen Sulfide
```

在这种情况下，我们对花括号中的每个变量调用了 `title()` 字符串方法。此方法将单词的首字母大写，并将其余字母转换为小写。

#### 变量命名

程序被阅读的频率远高于其编写频率。你的代码应尽可能具有可读性，这不仅是为了其他用户，也是为了你自己。回到几个月前编写的程序却完全不知道它是如何工作的情况，实在太常见了。

一句常见的说法是“代码应该是自文档化的”。这意味着读者应该能够理解你的代码，而无需依赖解释性注释。为了让你的代码“自文档化”，你需要非常注意变量的命名方式。这包括确保你的名称是合法的，并使其尽可能合乎逻辑且简洁。

变量命名有三条主要规则：

- 变量只能包含字母、数字或下划线（_）
- 第一个字符不能是数字
- 名称不能是*保留关键字*

##### 保留关键字

Python 保留了一组关键字供其自身使用（表 8-1）。你不能将这些用作变量名、函数名或任何其他标识符。

**表 8-1：** Python 的保留关键字

| 关键字 | 描述 |
|---|---|
| and | 逻辑运算符 |
| as | 用于为导入的模块或工具创建别名 |
| assert | 用于调试 |
| async | 用于定义异步函数 |
| await | 指定异步函数中控制权交还给事件循环的点 |
| break | 跳出循环 |
| class | 用于在面向对象编程中定义类 |
| continue | 继续循环的下一次迭代 |
| def | 定义函数 |
| del | 删除对象 |
| elif | else-if 条件语句 |
| else | 条件语句 |
| except | 处理异常的指令 |
| False | 布尔值 |
| finally | 用于无论是否发生异常都会执行的代码块 |
| for | 创建 for 循环 |
| from | 导入模块的特定部分 |
| global | 声明全局变量 |
| if | 条件语句 |
| import | 加载模块 |
| in | 检查值是否存在 |
| is | 测试两个变量是否相等 |
| lambda | 动态创建匿名函数 |
| None | 空值 |
| nonlocal | 声明非局部变量 |
| not | 逻辑运算符 |
| or | 逻辑运算符 |
| pass | 不执行任何操作的语句 |
| raise | 引发异常 |
| return | 退出函数并返回一个或多个值 |
| True | 布尔值 |
| try | 创建 try/except 语句 |
| while | 创建 while 循环 |
| with | 简化异常处理；加载后自动关闭文件 |
| yield | 暂停生成器函数并返回一个值 |

你不需要记住所有这些关键字；如果你尝试将其中一个用作变量名，Python 会引发 `SyntaxError`。以下是你尝试将值 5 赋给 `pass` 关键字时会发生的情况：

```
In [40]: pass = 5
File "<ipython-input-40-85539e45a032>", line 1
    pass = 5
    ^
SyntaxError: invalid syntax
```

你也可以通过 Python 查看关键字列表。只需运行 `import keyword`，然后运行 `keyword.kwlist`。

除了关键字，你还应该避免使用 Python 内置函数的名称（如 `print()` 或 `id()`）作为变量名。然而，没有什么能阻止这种情况发生。例如：

```
In [41]: print = 5

In [42]: print
Out[42]: 5
```

你会后悔这样做，因为 `print` 现在指的是整数 5。如果你尝试使用 `print()` 函数，Python 会引发错误：

```
In [43]: print("Hello, World!")
Traceback (most recent call last):

File "<ipython-input-43-2223c92d0779>", line 1, in <module>
    print(print)

TypeError: 'int' object is not callable
```

要修复此问题，你需要使用 `del(print)` 删除 `print` 变量。这将恢复 `print()` 函数并使其再次工作。

许多这些函数名称都是你可能会忍不住使用的，例如 `min`、`max`、`sorted`、`list`、`set`、`slice` 和 `sum`。我们将在第 11 章查看这些内置函数及其用途的列表。与此同时，你在命名变量时只需保持观察力。Spyder 中的控制台和文本编辑器会用独特的颜色突出显示这些特殊名称。我无法在黑白书中展示这一点，但你可以通过在控制台中输入以下代码亲自查看：

```
In [44]: spam = 42

In [45]: list
```

`spam` 变量应该与 `list` 变量颜色不同，因为 `list` 是一个内置函数名。如果 `list` 在你的控制台中显示为紫色，请避免使用紫色名称作为变量。

> **注意**

*如果你坚持使用保留关键字或内置函数名称，可以通过在变量名中添加下划线来避免冲突，例如 `sum_`、`max_` 或 `class_`。更好的是，在下划线后添加描述符，例如 `max_pressure`。这样大家就都满意了！*

##### 变量区分大小写

Python 是一种区分大小写的编程语言。你不仅必须正确拼写变量名才能访问它们，还必须使用相同的大写和小写字符排列。例如：

```
In [46]: declination = 80

In [47]: print(declination)
80

In [48]: print(Declination)
Traceback (most recent call last):

File "<ipython-input-48-d1839757958b>", line 1, in <module>
    print(Declination)

NameError: name 'Declination' is not defined
```

Python 由于首字母大写而无法识别 `Declination` 变量，因此引发了 `NameError`。

##### 变量命名的最佳实践

以下是一些确保你的变量名符合 Python 风格的建议。你也可以在 Python 的 PEP8 风格指南中找到关于命名约定的部分，网址为 https://pep8.org/#naming-conventions/。

你应该使用下划线（_）来分隔变量名中的单词。例如：

```
In [49]: the_answer_to_life_the_universe_and_everything = 42
```

在大多数情况下，你还应该使用*小写*字符，并将大写字母保留用于特殊对象，例如*常量*。常量是在程序执行期间不应更改的值，你可以通过使用全大写字母命名变量来让其他人知道该变量代表一个常量。例如，要将光速赋值给一个常量，你可以使用以下方式：

```
In [50]: SPEED_OF_LIGHT = 299_792_458
```

Python 中的常量具有*上下文*含义，但 Python 解释器并不强制执行。使用全大写名称只是提醒其他程序员你的意图。否则，常量可以像任何其他变量一样被覆盖。

变量名应该是合乎逻辑且具有描述性的，但要尝试使用尽可能少的字符来实现这一目标。长变量名不仅难以输入，还可能导致行换行，使代码难以阅读。

以下是一个清晰到极致的名称示例：

```
In [51]: distance_from_earth_to_the_sun_in_kilometers = 149_597_870
```

有几种方法可以缩短此名称，例如：

```
In [52]: earth_sun_distance_km = 149_597_870
```

或：

```
In [53]: earth_to_sun_km = 149_597_870
```

或者，你可以在*不可执行的注释*中包含重要信息，例如单位。这些将帮助你控制变量名的长度。我们将在第 14 章讨论注释，但这里有一个内联注释的示例：

```
In [54]: SPEED_OF_LIGHT = 299_792_458  # 真空中的米每秒。
```

Python 会忽略 `#` 标记之后的所有文本，但阅读你代码的人能够从中获取比变量名所传达的更多信息。

命名变量是一项优化工作。你会惊讶于自己能多么频繁地返回一个程序并改进变量名。然而，你应该避免走极端，因为很容易过度优化。如果你习惯使用英制单位，`mps` 代表英里每秒对你来说可能显而易见，但对世界上大多数人来说，它代表的是米每秒。

同样，避免使用以数字后缀结尾的变量名，如 `step1` 或 `step2`。这些名字没有意义，如果你添加或删除一个步骤，你就需要重构整个程序。最好使用描述性的名称来引用该步骤，例如 `denoised_image` 或 `kalman_filtered`。此外，永远不要在名称中使用 `final`。这会惹恼众神，而且在“最终”变量之后你肯定还需要另一个变量。

你还应该避免使用字符“l”（小写字母 L）、“O”（大写字母 o）或“I”（大写字母 i）作为单字符变量名。这些字符可能与数字 1 和 0 混淆。事实上，你应该完全避免使用单字符名称，除非该字母是普遍理解的，例如使用 `x` 和 `y` 表示笛卡尔坐标值。在进行简单的教程练习时，使用短名称也是可以接受的，就像我们在这里一直使用的那样。

#### 管理动态类型问题

在上一章中，我们讨论了 Python 是一种动态类型语言，这意味着 Python 可以根据上下文分配数据类型，变量没有固定类型。这可能导致复杂且难以调试的代码，因为一个名为 `x` 的变量在程序的不同位置可能代表整数、字符串甚至函数。

管理此问题的一种方法是在变量更改数据类型时更改其名称。比较以下代码：

```
In [55]: x = '42'

In [56]: x = int(x)

In [57]: x = float(x)
In [58]: type(x)

Out[58]: float
```

与以下代码：

```
In [59]: x_string = '42'

In [60]: x_integer = int(x_string)

In [61]: x_float = float(x_integer)

In [62]: type(x_float)
Out[62]: float
```

在这两个示例中，变量 `x` 最初是一个字符串，最终变成一个浮点数。然而，第二个示例中仔细且周到的命名实践有助于你跟踪发生了什么，即使程序有许多分支和循环，并且赋值语句相隔多行。

> **注意**

*通过 Spyder 获得的 Linter（如 Pylint (https://pylint.pycqa.org/)）会在你将变量重新分配给不同类型时提醒你。*

没有理由重用变量名，因为每次赋值都会创建一个新对象。你也不需要像前面的示例那样明确地在名称中包含数据类型。重要的是在更改数据类型时更改名称。

#### 处理不重要的变量

用作占位符的变量通常使用单个小写字母命名，通常是“i”。这是一个使用 `for` 循环的示例（我们将在第 10 章介绍）：

```
In [63]: for i in 'Python':
   ...:     print(i)
P
y
t
h
o
n
```

记住在 `print(i)` 之后使用 SHIFT-ENTER 来在 Qt 控制台中执行代码。

虽然从技术上讲这种策略没有问题，但检查代码是否符合 PEP8 指南（如我们在第 4 章讨论的）的 Linter 会将 `i` 标记为“未使用的变量”。虽然你可以忽略这一点，但它会变得很烦人。

为了不违反编码标准，你可以使用下划线作为临时变量名，例如在此示例中：

```
In [64]: for _ in 'Python':
   ...:     print(_)
P
y
t
h
o
n
```

这将使 Linter 保持安静和愉快。

### 测试你的知识

1. 哪些变量名是有效的？
   a. _steve
   b. br549
   c. light-speed
   d. O579
2. 常量推荐使用哪种命名风格？
   a. GravConstant
   b. GRAV_CONSTANT
   c. GRAV_constant
   d. grav_constant
3. 何时应该使用单个下划线作为变量名？
   a. 当你想使用保留关键字时
   b. 当你想保持变量私有时
   c. 当你需要迭代的占位符时
   d. 当你想不出好名字时
4. 当你更改变量的数据类型时，你应该 ____________。
5. 创建一个新变量，然后删除它。

#### 获取用户输入

到目前为止，*我们*一直在为变量赋值。在许多情况下，你会希望直接从用户那里获取输入；例如，对于一个单位转换程序。因为这是一个非常常见的做法，Python 提供了内置的 `input()` 函数。以下是它的工作原理：

```
In [65]: first_name = input('Enter your first name: ')

Enter your first name: Robert

In [66]: first_name
Out[66]: 'Robert'
```

`input()` 函数接受一个问题，称为*提示*，并将其呈现给用户。此提示应尽可能明确，以便用户知道要输入什么（以及以什么格式）。然后该函数暂停程序，直到用户输入一个值。因为该函数期望字符串，所以你不需要在输入中使用引号。

`input()` 函数返回一个*字符串*，这意味着根据程序将对输入执行的操作，数字可能需要转换为整数或浮点数。要进行转换，请在赋值语句中调用 `int()` 或 `float()` 函数。例如，要确保 `age` 变量是整数，请输入以下内容：

```
In [67]: age = int(input('Enter your age in years: '))

Enter your age in years: 42

In [68]: type(age)
Out[68]: int
```

你可能还希望输入保持一致。因为 Python 区分大小写，所以通常将输入转换为小写以避免以后遇到任何问题。在控制台中输入以下内容：

```
In [69]: name = input('Enter your full name: ').lower()

Enter your full name: Chesterfield Walkingstick

In [70]: print(name)
chesterfield walkingstick
```

在这个例子中，我们调用了 `lower()` 字符串方法来自动将输入转换为小写。

> **注意**

*当你的程序与真实的人类用户交互时，如果可能出错，就会出错。没有什么能阻止用户将他们的年龄输入为“forty-two”而不是“42”。幸运的是，Python 提供了诸如 while 循环、try 语句和条件语句之类的东西，让你可以检查输入中的错误，并直接修复问题或要求用户以期望的格式重新输入值。我们将在后面的章节中探讨这些内容。*

`input()` 函数是一种相当原始的获取用户输入的方式。稍后，在本书中，我们将研究更复杂的方法，例如使用带有菜单、单选按钮、文本框等的 GUI。

#### 使用比较运算符

Python 提供了*比较*运算符，也称为*关系*运算符（见表 8-2），让你比较变量并确定它们之间的关系。每个运算符返回 `True` 或 `False`。

**表 8-2：** Python 关系运算符

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| `==` | 如果值相等，则条件为 True | `(a == a)` 为 `True` |
| `!=` | 如果值不相等，则条件为 True | `(a != b)` 为 `True` |
| `<>` | 如果值不相等，则条件为 True | `(a <> b)` 为 `True` |
| `>` | 如果左值大于右值，则为 True | `(2 > 6)` 为 `False` |
| `<` | 如果左值小于右值，则为 True | `(2 < 6)` 为 `True` |
| `>=` | 如果左值大于或等于右值，则为 True | `(2 >= 6)` 为 `False` |
| `<=` | 如果左值小于或等于右值，则为 True | `(2 <= 6)` 为 `True` |
| `is` | 对象标识 | `(a is a)` 为 `True` |
| `is not` | 否定的对象标识 | `(a is not b)` 为 `True` |

运算符从左到右求值。例如，要检查 10 是否大于 2：

```
In [71]: 10 > 2
Out[71]: True
```

比较运算符会计算出一个*布尔*数据类型，该类型有两个值：True 和 False。这些值总是大写的，并且与字符串不同，它们不需要引号。你可以像检查其他任何值一样检查它们的类型：

```
In [72]: type(False)
Out[72]: bool
```

因为计算机以二进制方式工作，True 代表 1（或 1.0），False 代表 0（或 0.0）。你可以在控制台中自己测试这一点，如下所示：

```
In [73]: a = True
In [74]: int(a)
Out[74]: 1

In [75]: b = False

In [76]: float(b)
Out[76]: 0.0
```

从这个例子中可以看出，你可以将布尔值存储在变量中，在表达式中使用它们，并将它们转换为整数和浮点数，而不会引发异常。

前两个运算符都用于评估相等性，适用于任何数据类型：

```
In [77]: 42 == 42
Out[77]: True

In [78]: 'Steve' != 'Steve'
Out[78]: False
```

其他运算符，如 > 和 <=，仅适用于浮点值和整数。为了方便，你可以在一行中链接这些运算符，例如 `2 < x < 5`，它表示 x 大于 2 但小于 5。

你可以使用这些关系来控制程序的行为。这里有一个使用条件语句的例子，我们将在第 10 章中详细研究。这个例子比较了三个样本的 pH 值，以确定哪个酸性最强：

```
In [79]: sample1_pH = 1.6

In [80]: sample2_pH = 6.0

In [81]: sample3_pH = 7.8

In [82]: if sample1_pH <= sample2_pH:
    ...:     print('Sample 1 is more acidic.')
    ...: else:
    ...:     print('Sample 2 is more acidic.')
Sample 1 is more acidic.
```

在前面的例子中，关系运算符决定了打印哪个语句。你也可以链接多个变量的比较，如下所示：

```
In [83]: sample1_pH < sample2_pH < sample3_pH
Out[83]: True
```

`is` 和 `is not` 运算符检查两个对象是否共享相同的标识（换句话说，是否指向内存中的同一个对象）。这与等于 (`==`) 和不等于 (`!=`) 运算符不同，后者检查的是*相等性*。让我们看一个例子：

```
In [84]: x = 1_000_000

In [85]: y = 1_000_000

In [86]: x == y
Out[86]: True

In [87]: x is y
Out[87]: False
```

因为我们给 x 和 y 赋了一个大数，它们的值相等，但不是同一个对象。然而，如果我们使用小值，由于 Python 使用启动内存缓存（如第 205 页“链式赋值和驻留”中所讨论的），它们将是同一个对象。例如：

```
In [88]: a = 256

In [89]: b = 256

In [90]: a is b
Out[90]: True
```

### 测试你的知识

- 6. 如果 x = 257 且 y = 257，代码 `x is y` 的计算结果是什么？
  a. True
  b. False
- 7. 编写一个代码片段，提示用户输入他们的名字，然后以相反的顺序打印该名字。
- 8. 编写一个会生成 NameError 的赋值语句。
- 9. 编写一个会生成 TypeError 的赋值语句。
- 10. 在控制台中，`'hydrogen sulfide'.title()` 的输出是什么？
  a. 'Hydrogen Sulfide'
  b. 'HYDROGEN SULFIDE'
  c. AttributeError: 'str' object has no attribute 'title'
  d. NameError: name 'title' is not defined

### 总结

在本章中，你更深入地了解了变量的工作原理以及如何使用它们。你学习了更多关于变量赋值的知识，以及一些关于如何命名、比较变量和获取用户输入的规则和建议。

因为变量只是内存中对象的标签，所以它们有时会表现得出乎意料，尤其是在处理可变对象时。这将在下一章变得明显，届时我们将探索容器数据类型，如列表、集合和字典。

# 9
## 容器数据类型

根据*韦氏词典*，*数据*在形式上是复数。如果你正在处理数据，你就是在处理事物的*集合*，例如班级中学生的姓名或星系中恒星的亮度。你需要一个地方来存放所有这些集合。这就是容器数据类型（如元组、列表、集合和字典）派上用场的地方。每一种都有其特殊的目的和特殊的能力。它们将共同帮助你组织和控制你的老鼠、基因、土壤样本和温度测量值。

在本章中，我们将探讨表 9-1 中列出的内置数据结构及其一些主要特征。请记住，*可变性*是指某物在创建后是否可以被更改（突变）。不可变对象必须被复制到新对象才能更改、追加或删除其值。

**表 9-1：** 容器数据类型

| 类别 | 数据类型 | 可变性 | 特征 | 示例 |
| :--- | :--- | :--- | :--- | :--- |
| 序列类型 | 元组 | 不可变 | 快速、高效且不可更改 | (2, 5, 'Pluto', 4.56) |
| 序列类型 | 列表 | 可变 | 灵活，具有许多内置函数 | [2, 5, 'Pluto', 4.56] |
| 集合类型 | 集合 | 可变 | 无重复元素，搜索速度快 | {2, 5, 'Pluto', 4.56} |
| 集合类型 | 冻结集合 | 不可变 | 无重复元素，搜索速度快 | frozenset({2, 5, 'Pluto', 4.56}) |
| 映射类型 | 字典 | 可变 | 将唯一的键映射到值 | {'key': 'value'} |

让我们从最简单的元组开始。

#### 元组

元组（发音为 TOO-pul）是一个固定长度、可迭代、不可变、有序的值序列。这些值通常被称为项或元素。这是一个元组的示例，其中每个名称代表一个项：

('K. L. Putney', 'M. B. Clark', 'S. B. Vaughan')

> **注意**

可迭代对象是你可循环遍历的项的集合，例如字符串、元组、列表和集合。序列是按位置排序的项的集合，充当单个存储单元。

元组与字符串非常相似，但字符串只能包含字符，而元组是异构的，可以包含任何类型的值，包括不同类型的混合。你甚至可以创建元组的元组。

元组不如列表数据类型常用，并且作用于它们的方法较少。但正如老话所说，“各有所长。”有时元组比其他容器类型更可取。

例如，因为它们是不可变的，元组是存储密码等对象的好地方。当你使用元组时，其他程序员会明白你不希望这些值被更改。由于其不可变性，元组也比列表更节省内存，并且元组操作的大小更小，这使得它们在处理大量元素时稍微快一些。

##### 创建元组

元组由逗号分隔的值序列组成，并用括号括起来。但 Python 很聪明，就像它可以通过上下文识别不同的数据类型（如浮点数和整数）一样，你可以在创建元组时打破规则，省略括号：

```
In [1]: tup = 1, 2, 3

In [2]: tup
Out[2]: (1, 2, 3)
```

然而，大多数时候，你会希望包含括号，既为了清晰，也为了当你使用更复杂的代码（如嵌套元组，即存储在元组中的元组）时：

```
In [3]: nested = (1, 2, 3), ('Alice', 'Bob')

In [4]: nested
Out[4]: ((1, 2, 3), ('Alice', 'Bob'))
```

因为元组可以容纳单个值，所以用逗号分隔值比使用括号更重要。要了解原因，请在控制台中输入以下内容并检查对象的类型：

```
In [5]: what_am_I = (1)
In [6]: type(what_am_I)
Out[6]: int
```

在这种情况下，Python 认为你只是在括号中输入了一个整数！现在，添加一个尾随逗号：

```
In [7]: what_am_I = (1,)

In [8]: type(what_am_I)
Out[8]: tuple
```

关键点是单元素元组需要一个尾随逗号。

##### 将其他类型转换为元组

你也可以通过使用内置的 `tuple()` 函数将其他数据类型转换为元组来创建元组。在控制台中输入以下内容：

```
In [9]: x = tuple('Hello, World!')

In [10]: x
Out[10]: ('H', 'e', 'l', 'l', 'o', ',', ' ', 'W', 'o', 'r', 'l', 'd', '!')
```

这段代码片段将字符串 `Hello, World!` 转换成了一个元组。请注意，字符串中的每个字符现在都成为了元组中的一个独立元素。

> **注意**

由于 "tuple" 是一个函数的名称，因此永远不要将其用作变量名。

你也可以使用 `tuple()` 将一个列表（由方括号 `[]` 表示）转换为元组，如下所示：

```
In [11]: planet_list = ['Venus', 'Earth', 'Mars']

In [12]: planet_tup = tuple(planet_list)

In [13]: planet_tup
Out[13]: ('Venus', 'Earth', 'Mars')
```

在这种情况下，字符串作为单词被保留了下来，因为每个字符串在列表中都是一个独立的项。

##### 使用元组

元组可以像字符串（参见第7章）一样进行索引和切片。由于元组是不可变的，不能被修改，因此它们没有很多内置方法。然而，为了增加实用性，你可以在使用它们时利用 Python 标准库中的通用内置函数。其中一些函数和方法列在表 9-2 中。你应该用真实的变量和值名称替换表中斜体显示的名称。

表 9-2：有用的内置函数和元组方法

| 函数 | 描述 | 示例 |
| :--- | :--- | :--- |
| `tuple()` | 将一个序列转换为元组 | `tuple(seq_name)` |
| `len()` | 返回序列的长度 | `len(tuple_name)` |
| `min()` | 返回序列中值最小的项 | `min(tuple_name)` |
| `max()` | 返回序列中值最大的项 | `max(tuple_name)` |
| `count()` | 返回指定值的计数 | `tuple_name.count(value)` |
| `index()` | 返回指定值的位置 | `tuple_name.index(value)` |

请注意，元组的*方法*是在元组名称之后使用点表示法调用的，例如 `tuple_name.count(value)`。你在上一节中已经看到了 `tuple()` 的实际应用，所以让我们从 `len()` 开始看起。

##### 获取元组的长度

创建一个元组后，它总是具有固定的长度。你可以使用内置的 `len()` 函数来找到这个长度。让我们使用上一节中创建的元组来看看这是如何工作的：

```
In [14]: len(tup)
Out[14]: 3

In [15]: len(nested)
Out[15]: 2
```

第一个结果 3 是直观的，因为 `tup` 中有三个项。但是嵌套元组的长度只有 2，而其中显然有五个项。
要理解发生了什么，让我们使用索引来查看每个元组中的第一个项：

```
In [16]: tup[0]
Out[16]: 1

In [17]: nested[0]
Out[17]: (1, 2, 3)
```

括号中的值被视为元组中整个项序列中的*单个项*。如果你需要访问一个项*内部*的值，可以添加另一个索引。例如，要查看每个嵌套项中的第一个元素，请输入以下内容：

```
In [18]: nested[0][0]
Out[18]: 1

In [19]: nested[1][0]
Out[19]: 'Alice'

In [20]: nested[1][0][0]
Out[20]: 'A'
```

这在图 9-1 中以图表形式展示。因为第二个嵌套元组中的项是字符串（'Alice', 'Bob'），而字符串又由元素（字母）组成，所以你需要索引到三层才能访问 `nested[1]` 中的所有元素。第一个索引获取嵌套元组，第二个索引获取嵌套元组中的一个字符串，第三个索引获取字符串中的一个字符。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_306_0.png)

理解这种行为很重要，特别是当你想遍历一个元组以逐个获取其值时（我们还没有介绍循环，请稍安勿躁）。对于非嵌套元组，这很简单：

```
In [21]: for i in tup:
    ...:     print(i * 10)
10
20
30
```

对于嵌套元组，你需要遍历*每个*嵌套元组中的元素才能获取所有项：

```
In [22]: for item in nested:
    ...:     for element in item:
    ...:         print(element * 5)
5
10
15
AliceAliceAliceAliceAlice
BobBobBobBobBob
```

术语 "item" 和 "element" 没有特殊含义。你也可以称它们为 "i" 和 "j" 或 "Fred" 和 "George"。

##### 获取元组的最小值和最大值

`min()` 和 `max()` 函数分别返回元组中的最小值和最大值。这里有一个例子：

```
In [23]: min(tup)
Out[23]: 1

In [24]: max(tup)
Out[24]: 3
```

这很简单，但如果我们尝试在嵌套元组上使用它呢？让我们看看会发生什么：

```
In [25]: min(nested)
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_25576/1378168620.py", line 1, in <module>
    min(nested)

TypeError: '<' not supported between instances of 'str' and 'int'
```

Python 抛出一个 `TypeError`，因为它不知道如何区分最小字符串和最小整数。然而，你可以在字符串元组中找到最小值。看看这个：

```
In [26]: test = ('c', 'bob', 'z')

In [27]: min(test)
Out[27]: 'bob'

In [28]: test = ('a', 'A')

In [29]: min(test)
Out[29]: 'A'
```

`min()` 和 `max()` 函数使用 ASCII 排序顺序对字符串进行排序。在 ASCII 表中（参见 https://www.asciitable.com/），特殊字符（如标点符号）排在字母之前，大写字母排在小写字母之前。

许多其他内置函数也适用于多种数据类型。例如，`len()` 函数适用于字符串、元组、集合、列表和字典。你在第 7 章学到的成员运算符也适用于多种类型。这里有一个例子：

```
In [30]: elements = 'carbon', 'calcium', 'oxygen'

In [31]: 'carbon' in elements
Out[31]: True
```

##### 解包元组

你可以使用一个称为*解包*的过程，将元组中的值一次性赋给多个变量。假设你编写了一个函数，该函数返回一个笛卡尔坐标 (x, y) 对作为元组。你想在程序的后面使用单独的 x 和 y 值。你可以这样获取这些值：

```
In [32]: coordinates = (45, 160)

In [33]: x, y = coordinates

In [34]: x
Out[34]: 45

In [35]: y
Out[35]: 160
```

要使用嵌套元组，请使用相同的括号结构来赋值变量。让我们重新审视我们的嵌套元组：

```
In [36]: nested = (1, 2, 3), ('Alice', 'Bob'), 549

In [37]: (a, b, c), (d, e), f = nested

In [38]: a
Out[38]: 1

In [39]: e
Out[39]: 'Bob'
```

你不需要获取所有元素。假设你只想要嵌套元组中的前三个数字。如果你尝试直接获取它们，会引发一个异常：

```
In [40]: (a, b, c) = nested
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_25576/3799313898.py", line 1, in <module>
    (a, b, c) = nested

ValueError: not enough values to unpack (expected 3, got 2)
```

Python 期望你解包元组中的每一项。为了解决这个问题，你可以使用 *splat*（或 *star*）运算符 (*) 和不重要的变量符号 (_) 来解包元组。Splat 允许任意数量的项，因此在这种情况下，你是在告诉 Python "获取其余部分" 并将它们赋给 _：

```
In [41]: (a, b, c), *_ = nested

In [42]: a
Out[42]: 1

In [43]: b
Out[43]: 2

In [44]: c
Out[44]: 3

In [45]: _
Out[45]: [('Alice', 'Bob'), 549]
```

你不需要使用 _ 中的值。当 Python 执行常规垃圾回收时，这些值稍后会从内存中清除。

##### 元组的运算符重载

你可以像对字符串一样对元组使用运算符重载。例如，将两个元组相加会产生一个包含两个元组值的新元组：

```
In [46]: tup1 = 1, 2, 3

In [47]: tup2 = 4, 5, 6

In [48]: tup3 = tup1 + tup2

In [49]: tup3
Out[49]: (1, 2, 3, 4, 5, 6)
```

将乘法运算符与整数一起使用会连接元组的多个副本以及对其包含对象的引用的副本：

```
In [50]: tup1 * 3
Out[50]: (1, 2, 3, 1, 2, 3, 1, 2, 3)
```

##### 元组的意外行为

元组不可变的规则存在漏洞。例如，如果一个元组包含一个*可变*数据类型，你可以更改该元组中的该项。让我们尝试使用一个可变列表（包含在方括号中；我们将在下一节中更详细地介绍列表）：

```
In [51]: tup_with_list = (1, 2, ['Alice', 'Bob'], 3)
```

在这个例子中，我们成功地将列表中的第二项（[2][1]）从 Bob 改为了 Steve，尽管元组是不可变的。这属于那些你*可以*做，但*不应该*做的事情！

##### 打印元组

对元组运行 `print()` 可能会令人沮丧，因为默认显示包含逗号和引号：

```
In [55]: names = 'Harry', 'Ron', 'Hermione'

In [56]: print(names)
('Harry', 'Ron', 'Hermione')
```

要解决这个问题，你可以使用 `join()` 字符串方法来仅打印元组中的字符串：

```
In [57]: print(' '.join(names))
Harry Ron Hermione
```

在这个例子中，我们使用空格（' '）连接了元组中的每个项目。你可以使用其他字符来连接项目，例如换行转义序列（\n）：

```
In [58]: print('\n'.join(names))
Harry
Ron
Hermione
```

`join()` 方法仅适用于由字符串组成的序列。要处理混合数据类型，需要包含 `map()` 内置函数：

```
In [59]: tup = 'Steve', 5, 'a', 5

In [60]: print(' '.join(map(str, tup)))
Steve 5 a 5
```

你也可以使用星号运算符（*）来高效且美观地打印元组：

```
In [61]: print(*tup, sep='\n')
Steve
5
a
5
```

星号将元组作为输入，并将其展开为函数调用中的位置参数。最后一个参数是用于打印项目之间的分隔符。默认分隔符是空格（sep=' '）。

> 测试你的知识

1. 对于 tup = (1, 2, 3)，运行代码 tup[3] 会发生什么？
2. 如果 test = ('a', '!')，运行 min(test) 的结果是什么？
3. 使用索引从 tup = ('Rust', 'R', 'Go', 'Julia'), ('Python') 中分离出字母“y”。
4. 以下哪些是元组的特征？
   a. 固定长度
   b. 有序值
   c. 内容不可更改
   d. 仅包含整数、浮点数和字符串
5. 创建一个包含以下五个项目的“实地考察”元组：遮阳帽、岩石锤、手持放大镜、登山靴和太阳镜。然后，编写代码从元组中移除遮阳帽（因为我不会戴那个！）。

#### 列表

列表是一个可变长度、可迭代、可变、有序的值序列。它们看起来像元组，只是用方括号而不是圆括号括起来：

```
['K. L. Putney', 'M. B. Clark', 'S. B. Vaughan']
```

因为列表是可变的，所以你可以随意更改它们的值。你可以添加项目、更改项目和删除项目。除此之外，列表就像元组。它们可以包含多种数据类型，包括混合类型。你可以对它们进行索引、切片、连接、嵌套、使用内置函数等等。列表是 Python 中真正的主力，你会一直使用它们。

> **注意**

列表是可以被视为值的对象。也就是说，它们可以存储在变量中并传递给函数。如果你遇到“列表值”这个术语，请注意它指的是整个列表，而不是其中的某个值。

##### 创建列表

要创建一个列表，请将一个值或逗号分隔的值括在方括号（[]）中：

```
In [62]: dna_bases = ['adenosine', 'guanine', 'cytosine', 'thymidine']

In [63]: dna_bases
Out[63]: ['adenosine', 'guanine', 'cytosine', 'thymidine']
```

因为列表是可变的，所以你可以从一个空列表开始。例如，你可能设置一个空列表来在程序稍后保存用户输入。方法如下：

```
In [64]: empty_list = []
```

你也可以使用内置的 `list()` 函数将其他数据类型（如元组和字符串）转换为列表：

```
In [65]: my_tuple = 1, 2, 3

In [66]: my_tuple
Out[66]: (1, 2, 3)

In [67]: my_list = list(my_tuple)

In [68]: my_list
Out[68]: [1, 2, 3]
```

> **注意**

因为“list”是一个函数的名称，所以永远不要将其用作变量名。

##### 使用列表

因为列表是可变的，所以你可以对它们做比元组更多的事情，并且它们具有更多的内置功能。表 9-3 总结了列表方法。你需要用你自己的名称替换其中的斜体名称。

此外，你可以将表 9-2 中的 `len()`、`min()` 和 `max()` 内置函数与列表一起使用。

**表 9-3：** 内置列表方法

| 方法 | 描述 | 示例 |
| :--- | :--- | :--- |
| `append()` | 将单个项目添加到列表末尾 | `list_name.append(item)` |
| `extend()` | 将可迭代项目添加到列表末尾 | `list_name.extend(iterable)` |
| `insert()` | 在给定索引（i）之前插入一个项目 | `list_name.insert(i, item)` |
| `remove()` | 从列表中移除第一个值为 item 的项目 | `list_name.remove(item)` |
| `pop()` | 移除并返回给定索引处的项目 | `list_name.pop(index)` |
| `clear()` | 从列表中移除所有项目 | `list_name.clear()` |
| `index()` | 返回第一个值为 item 的项目的索引 | `list_name.index(item)` |
| `count()` | 返回项目在列表中出现的次数 | `list_name.count(item)` |
| `sort()` | 就地对列表项目排序 | `list_name.sort()` |
| `reverse()` | 就地反转列表项目 | `list_name.reverse()` |
| `copy()` | 返回列表的浅拷贝 | `list_name.copy()` |

列表方法的工作方式与你在第 7 章学到的字符串方法不同。字符串方法执行其任务并返回一个新字符串，而列表方法通常修改列表并返回 `None`。例如，要对列表进行排序，你应该使用 `list_name.sort()`，而不是 `list_name = list_name.sort()`。

> **注意**

*所有用于打印元组的方法也适用于列表，因此请参阅第 228 页的“打印元组”。*

##### 向列表添加项目

`append` 项目允许你将一个项目添加到列表的末尾。

```
In [69]: patroni = ['stag', 'otter', 'dog']

In [70]: patroni.append('doe')

In [71]: patroni
Out[71]: ['stag', 'otter', 'dog', 'doe']
```

要向列表末尾添加*多个*项目，这些项目需要是可迭代的形式。让我们尝试将一只苍鹭和一只野兔添加到 `patroni` 列表中：

```
In [72]: patroni.extend('heron', 'hare')
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_24452/4246633803.py", line 1, in <module>
    patroni.extend('heron', 'hare')

TypeError: extend() takes exactly one argument (2 given)
```

你会得到一个 `TypeError`，因为 `extend()` 方法需要一个参数（括号中的内容），而不是两个。现在，尝试传递一个名称元组：

```
In [73]: extra_patroni = 'heron', 'hare'

In [74]: patroni.extend(extra_patroni)

In [75]: patroni
Out[75]: ['cat', 'stag', 'otter', 'dog', 'doe', 'heron', 'hare']
```

成功了！`append()` 和 `extend()` 在循环遍历值并将其中一些添加到列表时，或者在添加函数返回的值时都很有用。

##### 向列表插入值

如果你需要在列表中的特定位置（而不仅仅是末尾）插入一个项目，请使用 `insert()` 方法，并*传递*（添加在括号中）你想要放置项目的*之前*的索引，然后是项目，用逗号分隔。例如，要将一个项目添加到 `patroni` 列表的开头，请使用索引 0：

```
In [76]: patroni.insert(0, 'cat')

In [77]: patroni
Out[77]: ['cat', 'stag', 'otter', 'dog', 'doe']
```

`insert()` 方法会移动每个项目的索引以容纳新项目。然而，这在计算上代价高昂，应尽可能避免。

##### 从列表中移除项目

如果你想从列表中的任何位置移除一个项目，请使用 `pop()` 方法。让我们移除 `cat` 守护神。因为 `pop()` 在移除项目的同时也会返回该项目，所以我们也可以以某种方式使用它，例如将其赋值给一个变量，尽管这是可选的。让我们看看：

```
In [78]: Umbridge_patronus = patroni.pop(0)

In [79]: Umbridge_patronus
Out[79]: 'cat'
In [80]: patroni
Out[80]: ['stag', 'otter', 'dog', 'doe', 'heron', 'hare']
```

我们现在有了一个包含字符串 `cat` 的新变量，而 `patroni` 列表不再包含该项目。
如果你不指定索引，`pop()` 会移除列表中的最后一个项目。
另一种移除项目的方法是使用 `del` 运算符，它是“delete”的缩写。
只需传递索引：

```
In [81]: names = ['Harry', 'Ron', 'Hermione', 'Ginny']

In [82]: del names[1]

In [83]: names
Out[83]: ['Harry', 'Hermione', 'Ginny']
```

`del` 运算符也允许切片：

```
In [84]: del names[:2]

In [85]: names
Out[85]: ['Ginny']
```

你也可以通过在 `remove()` 方法中命名项目来移除它：

```
In [86]: my_list = ['a', 'b', 'c', 'a', 'b', 'c']

In [87]: my_list.remove('a')

In [88]: my_list
Out[88]: ['b', 'c', 'a', 'b', 'c']
```

请注意，只有第一个出现的'a'会被移除。此外，如果指定的项目不在列表中，Python将引发一个ValueError。

##### 更改列表中的项目值

你可以通过使用索引来更改列表中的项目值。让我们将野兔守护神更改为狼：

```
In [89]: patroni[5] = 'wolf'

In [90]: patroni
Out[90]: ['stag', 'otter', 'dog', 'doe', 'heron', 'wolf']
```

因为野兔位于列表的末尾，我们也可以使用内置的`len()`函数来找到列表的末尾并使用其返回值：

```
In [91]: patroni[len(patroni) - 1] = 'wolf'
```

你需要从列表长度中减去一，因为在Python中迭代和索引从0开始，所以最后一个索引总是比列表长度小一。

##### 查找列表中项目的索引

与`remove()`方法类似，`index()`方法将返回列表中指定项目首次出现的从零开始的索引。如果项目不存在，它也会引发一个ValueError。让我们获取`dog`在`patroni`列表中的索引：

```
In [92]: patroni
Out[92]: ['stag', 'otter', 'dog', 'doe', 'heron', 'wolf']

In [93]: patroni.index('dog')
Out[93]: 2
```

你也可以在列表上使用切片表示法，将搜索限制在特定的子序列中。只需在项目名称后添加可选的`start`和`end`参数。然而，返回的索引仍然是相对于整个序列的开头计算的：

```
In [94]: patroni.index('dog', 2, 5)
Out[94]: 2
```

在这个例子中，`index()`方法查看了索引2到5之间的项目（从`dog`到`wolf`）。

`count()`方法返回一个项目在列表中出现的次数：

```
In [95]: my_list.count('b')
Out[95]: 2
```

##### 对列表中的值进行排序

`sort()`方法可以对列表进行原地排序，按字母顺序或数字顺序。例如：

```
In [96]: letters = ['c', 'a', 'c', 'b', 'd']

In [97]: letters.sort()

In [98]: letters
Out[98]: ['a', 'b', 'c', 'c', 'd']
```

然而，计算机非常字面化，事情可能不会按计划进行。注意，如果你尝试对一个包含不同大小写字母的列表进行字母排序时会发生什么：

```
In [99]: letters_mixed_case = ['C', 'a', 'c', 'B', 'd']

In [100]: letters_mixed_case.sort()

In [101]: letters_mixed_case
Out[101]: ['B', 'C', 'a', 'c', 'd']
```

Python的默认设置是将大写字母放在小写字母之前。因此，这个混合大小写的例子按Python的标准是正确的，但可能不是你所期望或想要的。为了强制Python进行公平比较，你可以使用可选的`key`参数在排序前将所有字符串转换为小写：

```
In [102]: letters_mixed_case.sort(key=str.lower)

In [103]: letters_mixed_case
Out[103]: ['a', 'B', 'C', 'c', 'd']
```

`sort()`方法还有一个可选的第二个参数，用于*反转*列表中项目的顺序：

```
In [104]: letters_mixed_case.sort(reverse=True)

In [105]: letters_mixed_case
Out[105]: ['d', 'c', 'a', 'C', 'B']
```

你可以向`sort()`传递一个*排序键*，让它知道你想按什么参数排序。在这个例子中，我们使用`len`排序键根据字符串的长度进行排序：

```
In [106]: my_list = ['longest', 'long', 'longer']

In [107]: my_list.sort(key=len)

In [108]: my_list
Out[108]: ['long', 'longer', 'longest']
```

你甚至可以编写并传递一个自定义函数给`sort()`以进行更复杂的排序。要了解更多信息，请访问排序教程：https://docs.python.org/3/howto/sorting.xhtml。

##### 复制的奇特案例

复制列表的行为揭示了Python语言中可能最大的“陷阱”。给自己倒杯咖啡，因为这可能是你今天学到的最重要的事情。

还记得变量名是对对象的引用，而不是对象本身吗？同样，当你使用赋值语句复制对象时，你只复制了对该对象的引用。当这种行为与可变对象结合时，可能会导致混乱。

让我们将一个列表赋值给另一个列表，这看起来是一件简单直接的事情：

```
In [109]: my_patroni = ['cat', 'hare', 'doe']

In [110]: your_patroni = my_patroni

In [111]: your_patroni
Out[111]: ['cat', 'hare', 'doe']
```

你可能认为`my_patroni`和`your_patroni`是包含相同值的独立列表，但它们不是。每个名称都指向内存中的同一个对象。你可以通过检查每个对象的标识来确认这一点：

```
In [112]: id(my_patroni), id(your_patroni)
Out[112]: (2181240760640, 2181240760640)
```

它们是同一个对象。所以，如果你修改一个，你也会修改另一个：

```
In [113]: my_patroni[0] = 'stag'

In [114]: my_patroni
Out[114]: ['stag', 'hare', 'doe']

In [115]: your_patroni
Out[115]: ['stag', 'hare', 'doe']
```

更改`my_patroni`中的第一个项目也更改了`your_patroni`中的同一个项目。这种行为可能会让你整夜都在调试。

要正确复制一个可变对象，如列表，请使用`copy()`方法：

```
In [116]: my_patroni = ['cat', 'hare', 'doe']

In [117]: your_patroni = my_patroni.copy()

In [118]: your_patroni
Out[118]: ['cat', 'hare', 'doe']
```

或者，你可以使用切片表示法从头到尾复制整个列表：

```
In [119]: your_patroni = my_patroni[:]
```

无论使用哪种方法，每个列表对象都有独立的标识：

```
In [120]: id(my_patroni), id(your_patroni)
Out[120]: (2181240443968, 2181240620288)
```

这很好，但我们还没完。切片和`copy()`方法进行的是*浅*拷贝。这意味着如果一个列表包含嵌套列表，`copy()`只会复制对内部嵌套列表的*引用*。让我们看一个例子：

```
In [121]: my_patroni = [['cat', 'hare'], ['doe', 'stag']]

In [122]: your_patroni = my_patroni.copy()

In [123]: id(my_patroni), id(your_patroni)
Out[123]: (2181240513024, 2181240710976)
```

正如预期的那样，这两个列表有不同的标识，意味着它们是不同的对象。现在让我们检查第一个嵌套列表（索引0处）的标识：

```
In [124]: id(my_patroni[0]), id(your_patroni[0])
Out[124]: (2181240520640, 2181240520640)
```

这个内部列表在两个列表中是同一个对象。为了证明这一点，将这个列表中的第一个项目更改为`wolf`。记住，第一个索引引用第一个嵌套列表，第二个索引引用这个列表中的第一个项目。

```
In [125]: my_patroni[0][0] = 'wolf'

In [126]: my_patroni
Out[126]: [['wolf', 'hare'], ['doe', 'stag']]

In [127]: your_patroni
Out[127]: [['wolf', 'hare'], ['doe', 'stag']]
```

同样，更改一个列表中的项目也更改了另一个列表中的同一个项目。请注意，这种行为仅限于*嵌套*列表。如果你向`my_patroni`列表追加一个新项目，它不会影响`your_patroni`：

```
In [128]: my_patroni.append('Manx cat')

In [129]: my_patroni
Out[129]: [['wolf', 'hare'], ['doe', 'stag'], 'Manx cat']

In [130]: your_patroni
Out[130]: [['wolf', 'hare'], ['doe', 'stag']]
```

为了避免这种行为，你应该导入内置的`copy`模块并使用其`deepcopy()`方法：

```
In [131]: import copy

In [132]: their_patroni = copy.deepcopy(your_patroni)

In [133]: their_patroni
Out[133]: [['wolf', 'hare'], ['doe', 'stag']]

In [134]: id(your_patroni[0]), id(their_patroni[0])
Out[134]: (2181240520640, 2181240818368)
```

现在，嵌套列表是独立的对象，你已经创建了原始列表的真正副本。不再有“量子纠缠”和“超距作用”。

虽然`deepcopy()`会使你的代码稍微变慢，但它将确保你复制任何内部对象引用。这包括列表中每个可能层级的所有可变对象，从而避免那些可能花费你更多时间来查找和修正的错误。

##### 检查成员资格

你可以使用`in`和`not in`关键字来检查一个项目是否出现在列表中。这些关键字也适用于其他容器数据类型，如下所示：

```
In [135]: my_patroni = ['cat', 'hare', 'doe']

In [136]: 'hare' in my_patroni
Out[137]: True

In [138]: 'wolf' in my_patroni
Out[138]: False
```

然而，对于大型列表，不建议这样做。检查列表中的成员资格在计算上开销很大，因此速度较慢。Python 必须检查列表中的每个值才能执行此操作，而在其他集合数据类型（如集合和字典）中，它可以使用非常快速的哈希表，从而显著提高性能。为此，可以轻松地将列表转换为集合，我们将在本章后面进行介绍。

> 测试你的知识

6.  创建一个名为 `patroni` 的空列表，然后一次性向其中添加一只老虎、一条鲨鱼和一只黄鼠狼。
7.  删除上一个 `patroni` 列表中的所有项目。
8.  将“shrew”添加到 `patroni` 列表的*错误*方式是哪个？
    a. `patroni.append('shrew')`
    b. `patroni += ['shrew']`
    c. `patroni = patroni + 'shrew'`
    d. `patroni = patroni + ['shrew']`
9.  为什么不应该使用 `patroni += 'shrew'`？
    a. 你会引发 `TypeError: can only concatenate list (not "str") to list`
    b. 增强运算符仅适用于字符串和数学表达式
    c. “shrew”中的每个字母都将成为列表中的一个单独项目
    d. 没有人用鼩鼱作为守护神
10. J.K. 罗琳的个人守护神是：
    a. 曼岛猫
    b. 杰克罗素梗
    c. 苍鹭
    d. 蜂鸟

#### 集合

*集合*是一个可变的、无序的、可迭代的*唯一*元素集合（不允许重复）。集合的设计旨在像其数学对应物一样工作，因此支持并集、交集和差集等操作。集合看起来像元组和列表，只是它们用花括号括起来：

```
{'K. L. Putney', 'M. B. Clark', 'S. B. Vaughan'}
```

集合基于一种称为*哈希表*的数据结构，这使得向其中添加和搜索元素非常快（我们在第90页的“调试器窗格”中讨论过这种数据结构）。深入讨论哈希表超出了本书的范围，但基本上，哈希是一个过程，其中键或字符串被转换为更短、固定长度的值，以便于查找，这些值存储在哈希表中以便于查找。

除了在成员资格测试方面明显快于元组和列表外，集合还允许你通过将它们转换为集合来高效地从这些数据类型中删除重复值。另一方面，集合在迭代时稍慢，并且占用更多内存。而且由于集合是无序的，你不能像使用元组和列表那样使用索引访问元素。

##### 创建集合

集合由逗号分隔的值序列组成，用花括号 ({}) 括起来：

```
In [139]: a_set = {1, 2, 3}

In [140]: a_set
Out[140]: {1, 2, 3}
```

你也可以使用内置的 set() 函数复制集合：

```
In [141]: new_set = set(a_set)

In [142]: new_set
Out[142]: {1, 2, 3}
```

set() 函数还将其他数据类型转换为集合：

```
In [143]: a_string = ('Hello, World!')

In [144]: a_set = set(a_string)

In [145]: a_set
Out[145]: {' ', '!', ',', 'H', 'W', 'd', 'e', 'l', 'o', 'r'}
```

此代码片段将字符串 `a_string` 转换为集合。请注意，字符串中的每个字符现在都是集合中的一个单独元素，重复项已被删除，并且元素是无序的。

顺便提一下，要创建一个空集合，你必须使用 `set()`，而不是 `{}`，因为后者创建的是一个空字典，我们将在下一节介绍这种数据结构。

> **注意**

*因为“set”是一个函数的名称，所以你不应该将其用作变量名。*

集合中的元素必须是*可哈希的*，这意味着它们必须是不可变的。因为 Python 对集合中的每个元素进行哈希并存储哈希值，所以如果你就地更改一个元素，它会被再次哈希，并且新的哈希值存储在哈希表中的不同位置。这可能导致冲突和元素丢失，从而阻止集合正常工作。

整数、浮点数和字符串是不可变的，由不可变项组成的元组也是如此。你可以使用 `hash()` 函数检查 Python 中的对象是否可哈希：

```
In [146]: hash('astrolabe')
Out[146]: -4570350835965251752
```

因为字符串 `'astrolabe'` 是不可变的，所以它被分配了一个哈希值。但是，如果你对可变列表尝试此操作，你将引发 `TypeError`。

要在集合中使用可变序列，你必须先将其转换为元组。在此示例中，我们在将其赋值给集合时将列表转换为元组：

```
In [147]: my_set = {tuple(['a', 'list'])}

In [148]: my_set
Out[148]: {('a', 'list')}
```

这仅在元组不包含可变项（如列表）时有效：

```
In [149]: a_tuple = (1, 2, 3, ['Hello, World!'])

In [150]: my_set = set(a_tuple)
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_3856/1713377465.py", line 1, in <module>
    my_set = set(a_tuple)

TypeError: unhashable type: 'list'
```

如果你的元组中有列表，你也需要将它们转换为元组。

因为集合使用哈希表，所以它们比元组和列表占用更多内存。在控制台中输入以下代码以查看差异：

```
In [151]: import sys  # For system module.

In [152]: a_list = list(range(10_000))

In [153]: a_tuple = tuple(a_list)

In [154]: a_set = set(a_list)

In [155]: sys.getsizeof(a_list)
Out[155]: 87616

In [156]: sys.getsizeof(a_tuple)
Out[156]: 80040

In [157]: sys.getsizeof(a_set)
Out[157]: 524504
```

一个包含10,000个元素的集合占用的内存大约是相同大小列表的6倍，是相同大小元组的6.5倍。

##### 使用集合

表9-4列出了一些用于处理集合的常用方法。你应该用你自己的变量名替换*斜体*中显示的变量名。除了这些方法之外，你还可以将许多Python内置函数（如 `min()`、`max()` 和 `len()`）与集合一起使用。

表9-4：有用的内置集合方法

| 方法 | 运算符语法 | 描述 |
| :--- | :--- | :--- |
| `set1.add(item)` | | 将项目添加到集合 |
| `set1.clear()` | | 重置为空 |
| `set1.copy()` | | 返回集合的浅拷贝 |
| `set1.difference(set2)` | `set1 - set2` | 返回不共享的项目 |
| `set1.difference_update(set2)` | `set1 -= set2` | 将 set1 设置为不在 set2 中的项目 |
| `set1.discard(item)` | | 从集合中移除选定的项目 |
| `set1.intersection(set2)` | `set1 & set2` | 返回两个集合中的所有项目 |
| `set1.intersection_update(set2)` | `set1 &= set2` | 将 set1 设置为相交的项目 |
| `set1.isdisjoint(set2)` | | 如果没有共享项目则返回 True |
| `set1.issubset(set2)` | `set1 <= set2` | 如果 set2 包含 set1 则返回 True |
| `set1.issuperset(set2)` | `set1 >= set2` | 如果 set1 包含 set2 则返回 True |
| `set_name.pop()` | | 从集合中移除任意元素 |
| `set_name.remove(item)` | | 从集合中移除一个项目 |
| `set1.symmetric_difference(set2)` | `set1 ^ set2` | 返回 set1 和 set2 中不共享的项目 |
| `set1.symmetric_difference_update(set2)` | `set1 ^= set2` | 将 set1 设置为不共享的项目 |
| `set1.union(set2)` | `set1 \| set2` | 返回两个集合中的所有唯一项目 |
| `set1.update(set2)` | `set1 /= set2` | 将 set1 设置为 set1 和 set2 的唯一项目 |

运算符语法列表示你可以与某些方法一起使用的简写语法。这些显然不如完整的方法名可读。

集合是不能包含重复项且需要与其他数据集进行比较的数据集的良好选择。假设你正在研究两个农场池塘中的动物群。为了方便起见，我们将数据集设得很短，但想象它是一个更广泛的列表（并使用正确的分类命名）：

```
In [158]: pond1 = {'catfish', 'bullfrog', 'snail', 'planaria', 'turtle'}

In [159]: pond2 = {'bullfrog', 'crayfish', 'snail', 'leech', 'planaria'}
```

接下来，向 pond1 添加一条雀鳝：

```
In [160]: pond1.add('gar')

In [161]: pond1
Out[161]: {'bullfrog', 'catfish', 'gar', 'planaria', 'turtle', 'snail'}
```

如果你尝试向 pond1 添加另一条雀鳝，一切似乎都会正常工作，但集合中仍然只有一条雀鳝条目，因为不允许重复。

##### 查找两个集合之间的差异

假设你已经完成，每个集合中的动物太多，无法进行视觉比较。没关系；你可以使用 difference() 方法查看每个池塘独有的动物。图9-2使用维恩图演示了此方法返回的内容。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_326_0.png)

将其应用于我们的池塘集合，得到以下结果：

```
In [162]: pond1_unique_animals = pond1.difference(pond2)

In [163]: pond1_unique_animals
Out[163]: {'catfish', 'gar', 'turtle'}

In [164]: pond2_unique_animals = pond2.difference(pond1)

In [165]: pond2_unique_animals
Out[165]: {'crayfish', 'leech'}
```

因为没有哪个池塘里没有乌龟，这些结果表明你需要再去池塘2实地考察一次。

##### 查找两个集合中的重复项

要查看哪些动物是两个池塘共有的，请使用`intersection()`方法，如图9-3所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_327_0.png)

图9-3：`intersection()`集合方法

在我们的池塘数据上使用此方法会得到以下结果：

```
In [166]: pond_common_animals = pond1.intersection(pond2)

In [167]: pond_common_animals
Out[167]: {'bullfrog', 'planaria', 'snail'}
```

你只需要对`pond1`执行此操作，因为`pond2.intersection(pond1)`会得到相同的结果。

##### 合并集合

现在，假设你对一个大湖进行采样，发现的动物种类比小池塘多：

```
In [168]: lake1 = {'bream', 'planaria', 'mussel', 'catfish', 'gar', 'snail', 'crayfish',
'turtle', 'bullfrog', 'cottonmouth', 'leech', 'alligator'}
```

你好奇湖泊环境是否像一个包含相同动物外加一些其他动物的大池塘。要确定这一点，你首先必须使用`union()`方法将池塘动物合并成一个集合，如图9-4所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_328_0.png)

图9-4：`union()`集合方法

```
In [170]: pond_animals = pond1.union(pond2)

In [171]: print(pond_animals)
{'planaria', 'catfish', 'gar', 'snail', 'crayfish', 'turtle', 'bullfrog', 'leech'}
```

> **注意**
你可以使用以下语法一次合并多个集合：`set1.union(set2, set3, set4...)`。

##### 判断一个集合是否是另一个集合的超集

如果`lake1`集合包含`pond_animals`集合中的所有动物，它就被认为是超集。图9-5展示了超集和子集的工作原理。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_328_1.png)

图9-5：`issuperset()`和`issubset()`集合方法

如果你对湖泊集合运行`issuperset()`，它将返回`True`，表明所有池塘动物都存在于湖泊中：

```
In [172]: lake1.issuperset(pond_animals)
Out[172]: True
```

##### 创建冻结集合

内置的`frozenset()`函数接受一个可迭代对象作为输入，并使其不可变。生成的“冻结集合”是一个元素不能被添加、删除或更改的集合。

冻结集合主要用作字典键（必须是不可变的）或作为其他集合的元素，因为集合不能插入到集合中。冻结集合比普通集合“更安全”，因为在代码后续部分没有意外更改冻结集合元素的风险。

要创建一个冻结集合，请向函数传递一个可迭代对象，例如另一个集合：

```
In [173]: a_set = {1, 2, 3}

In [174]: a_frozenset = frozenset(a_set)

In [175]: a_frozenset
Out[175]: frozenset({1, 2, 3})
```

只要不改变冻结集合，你可以对冻结集合使用与普通集合相同的函数和方法。数学集合操作，如交集、差集和并集，都适用于冻结集合。

> 测试你的知识

11. 为什么不应该对集合使用`count()`方法？
12. 要获取`set1`和`set2`中所有元素，但不包括同时存在于两个集合中的元素，你会使用以下哪种方法？
    a. `set1.difference(set2)`
    b. `set1.intersection(set2)`
    c. `set1.symmetric_difference(set2)`
    d. `set1.issubset(set2)`
13. 判断对错：创建空集合的最佳方式是使用`set()`函数。
14. 哪种方法不能用于冻结集合？
    a. `frozenset1.union(frozenset2)`
    b. `len(frozenset1)`
    c. `frozenset1.pop()`
    d. `frozenset1.copy()`

#### 字典

字典（*dict*）数据类型是字典的简称，它是一个有序的、可迭代的、可变的值集合，通过*键*而不是数字进行索引。键可以是几乎任何数据类型，并映射到一个或多个值。字典被认为是存储和访问数据最重要的Python结构。

字典看起来与元组、列表和集合不同，因为它有键值对。但像集合一样，它用花括号括起来：

```
{'a_key': 'a_value', 'another_key': 'another_value'}
```

键具有与集合元素相同的属性：它们必须是唯一的且不可变，因为它们会被哈希。事实上，集合只是没有对应值的字典键的集合。而且像集合一样，由于使用了哈希过程，字典会占用更多内存。

字典键就像语言词典中的一个单词，值代表该单词的定义。键可以是多个对象（如一个词对），只要这些多个对象是不可变的（可以使用元组，但不能使用列表）。

另一方面，值可以是可变对象。就像语言词典中的一个单词可以有多个定义一样，一个键映射多个值也是可以的。

因为字典将一个事物与另一个事物关联或映射，所以当集合中的项目被标记时，它们往往被使用。你可以将它们用作简单的数据库，其数据具有键值关系，例如学生姓名和学号。

##### 创建字典

字典由逗号分隔的键值对组成，这些键值对用花括号（`{}`）括起来。键值对用冒号分隔，如下所示：

```
{'hello': 'hola', 'goodbye': 'adios'}
```

冒号的使用将字典与同样使用花括号的集合区分开来。

现在让我们创建一个将一些字母映射到其等效摩尔斯电码符号的字典：

```
In [176]: morse = {'e': '.', 'h': '....', 'l': '.-..', 'o': '---', 's': '...'}

In [177]: morse
Out[177]: {'e': '.', 'h': '....', 'l': '.-..', 'o': '---', 's': '...'}
```

如你所见，字典保留了键值对的*插入*顺序。这主要影响查看字典时的可读性，在输入数据时应考虑到这一点。

现在，使用这个`morse`字典，你可以遍历一个单词并将其翻译成摩尔斯电码：

```
In [178]: for letter in 'hello':
   ...:     print(morse[letter])
....
.
.-..
.-.
--
```

请注意，字典键区分大小写，因此以下代码将引发`KeyError`：

```
In [179]: morse['S']
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_6456/1793354668.py", line 1, in <module>
    morse['S']

KeyError: 'S'
```

如果你正在做类似遍历字典中字母的事情，可以通过在键索引时将字母转换为小写来避免此错误，如下所示：

```
In [180]: for letter in 'SOS':
   ...:     print(morse[letter.lower()])
...
---
...
```

你也可以使用内置的`dict()`函数来创建字典。这样做的一个优点是你可以使用关键字参数作为键，从而避免输入那么多单引号：

```
In [181]: frank_sez = dict(bread='good', fire='bad')

In [182]: frank_sez
Out[182]: {'bread': 'good', 'fire': 'bad'}
```

> **注意**

因为“dict”是一个函数名，所以永远不要将其用作变量名。

##### 将两个序列组合成字典

你可以将两个序列（如元组或列表）配对成一个字典。当然，序列应该包含相同数量的项目，并且应该适当排序，以便一个列表中的索引5与第二个列表中索引5处的任何内容配对。这是一个将英语单词翻译成西班牙语单词的例子。`zip()`内置函数通过映射相似的索引，逐项配对两个列表：

```
In [183]: english = ['then', 'but', 'cold']

In [184]: spanish = ['entonces', 'pero', ['frio', 'fria']]

In [185]: translation = {}

In [186]: for key, value in zip(english, spanish):
    ...:     translation[key] = value

In [187]: translation
Out[187]:
{'then': 'entonces',
 'but': 'pero',
 'cold': ['frio', 'fria']}
```

因为西班牙语中“cold”一词既有阳性形式也有阴性形式，所以这两种形式存储在一个嵌套列表中（为了内存效率，你也可以使用元组）。你可以使用标准的列表索引来访问列表中的项目：

```
In [188]: translation['cold'][0]
Out[188]: 'frio'
```

当然，你会希望在嵌套列表中，要么阳性形式要么阴性形式始终排在第一位，这样你总是使用相同的索引来获取它。或者，你可以嵌套一个指定阳性（m）和阴性（f）的字典：

```
In [189]: english = ['then', 'but', 'cold']

In [190]: spanish = ['entonces', 'pero', {'m': 'frio', 'f': 'fria'}]

In [191]: translation = {}

In [192]: for key, value in zip(english, spanish):
    ...:     translation[key] = value

In [193]: translation['cold']['f']
Out[193]: 'fria'

In [194]: translation['cold']['m']
Out[194]: 'frio'
```

通过使用字典，你无需将翻译映射到任意索引，代码的可读性大大增强，也更不易出错。如果你想让代码更简洁，可以使用以下方式构建翻译字典：
`translation = dict(zip(english, spanish))`。

##### 创建空字典和值

要创建一个空字典，使用花括号：

```python
In [195]: empty_dict = {}
```

值也可以为空。这对于设置占位符键非常方便，你可以在后续为其赋值，例如加载新列表或用户提供输入时。以下是一个示例：

```python
In [196]: empty_dict['color'] = None
In [197]: empty_dict['weight'] = ''
In [198]: empty_dict
Out[198]: {'color': None, 'weight': ''}
```

##### 使用字典

表 9-5 总结了一些字典方法。你需要将其中的斜体名称替换为你自己的名称。此外，你可以将许多内置函数（如 `len()`、`min()` 和 `max()`）与字典一起使用。

**表 9-5：内置字典方法**

| 方法 | 描述 | 示例 |
| :--- | :--- | :--- |
| `clear()` | 移除所有字典元素 | `dict_name.clear()` |
| `copy()` | 返回字典的一个副本 | `dict_name.copy()` |
| `fromkeys()` | 返回一个具有指定键和值的字典 | `dict_name = dict.fromkeys(key_tuple, value)` |
| `get()` | 返回指定键的值 | `dict_name.get(key)` |
| `items()` | 返回所有键值对的元组 | `dict_name.items()` |
| `keys()` | 返回字典键的列表 | `dict_name.keys()` |
| `pop()` | 移除指定键的元素 | `dict_name.pop(key)` |
| `popitem()` | 移除最后插入的键值对 | `dict_name.popitem()` |
| `setdefault()` | 如果键不存在，则插入指定的键和值；如果键存在，则返回该值 | `dict_name.setdefault(key, value)` |
| `update()` | 使用指定的键值对更新字典 | `dict_name.update({key: value})` |
| `values()` | 返回字典中值的列表 | `dict_name.values()` |

> **注意**
>
> 虽然你可以更改映射到键的值，但没有字典方法允许你向现有键添加值。为此，你需要导入并使用 `collections` 第三方模块。我们将在第 11 章中介绍 `collections` 和其他有用的模块。

##### 获取字典的内容

`keys()`、`values()` 和 `items()` 方法分别以名为 `dict_keys`、`dict_values` 和 `dict_items` 的类列表数据类型返回字典的内容。你可以遍历（循环）这些结构，但除此之外，它们的行为不像真正的列表。以下是它们的工作方式：

```python
In [199]: chems = dict(HCl='acid', NaOH='base', HNO3='acid')

In [200]: chems.keys()
Out[200]: dict_keys(['HCl', 'NaOH', 'HNO3'])

In [201]: chems.values()
Out[201]: dict_values(['acid', 'base', 'acid'])

In [202]: chems.items()
Out[202]: dict_items([('HCl', 'acid'), ('NaOH', 'base'), ('HNO3', 'acid')])
```

如果你想将此输出用作列表，可以使用 `list()` 函数进行转换：

```python
In [203]: chems_keys = list(chems.keys())
In [204]: chems_keys
Out[204]: ['HCl', 'NaOH', 'HNO3']
```

与 `items()` 一起使用时，它会返回一个键值对元组的列表：

```python
In [205]: list(chems.items())
Out[205]: [('HCl', 'acid'), ('NaOH', 'base'), ('HNO3', 'acid')]
```

##### 获取字典键的值

如你所见，如果你只想获取字典中某个键的值，可以像使用列表索引一样使用该键，如下所示：

```python
In [206]: chems['HCl']
Out[206]: 'acid'
```

这在你请求一个不存在的键之前都运行良好，此时 Python 会引发 `KeyError`。为避免这种情况，请使用 `get()` 方法，它允许你为不存在的键提供一个默认值：

```python
In [207]: chems.get('KOH', 'unknown')
Out[207]: 'unknown'
```

传递给 `get()` 方法的第二个参数（`'unknown'`）是默认返回值。现在，当你请求一个缺失的键（如氢氧化钾）时，该方法返回 `'unknown'`。

你也可以使用 `in` 关键字检查键是否存在：

```python
In [208]: 'NaOH' in chems
Out[208]: True
```

##### 向字典添加键值对

要向字典添加键值对，你可以使用索引方法（参见第 `In [196]:` 行）或使用 `update()` 方法：

```python
In [209]: chems.update({'KOH': 'base'})

In [210]: chems
Out[210]: {'HCl': 'acid', 'NaOH': 'base', 'HNO3': 'acid', 'KOH': 'base'}
```

##### 合并字典

你也可以使用 `update()` 将一个字典添加到另一个字典，但更简洁的方法是使用 `**` 运算符。让我们将三个字典链接在一起形成第四个：

```python
In [212]: d1 = dict(Harry='good', Draco='bad')

In [213]: d2 = dict(Hermione='good', Tom='bad')

In [214]: d3 = dict(Ron='good', Dolores='bad')

In [215]: d4 = {**d1, **d2, **d3}

In [216]: d4
Out[216]:
{'Harry': 'good',
 'Draco': 'bad',
 'Hermione': 'good',
 'Tom': 'bad',
 'Ron': 'good',
 'Dolores': 'bad'}
```

##### 从字典中移除键值对

要移除一个键值对，请将该键传递给 `pop()` 方法：

```python
In [217]: chems.pop('Ca(OH)2')
Out[217]: 'base'

In [218]: chems
Out[218]: {'HCl': 'acid', 'NaOH': 'base', 'HNO3': 'acid', 'KOH': 'base'}
```

请注意，此方法会返回该值，因此你可以在弹出时将其赋值给一个变量：

```python
In [219]: val = chems.pop('KOH')

In [220]: val
Out[220]: 'base'
```

你也可以使用 `del` 关键字移除元素；例如，`del chems['KHO']`。

##### 为键创建默认值

`setdefault()` 方法允许你检查键是否存在，并在不存在时为其设置一个值。否则，它返回该键的值。以下是一个示例：

```python
In [221]: solar_system = {'Sol': 0, 'Mercury': 1, 'Venus': 2, 'Earth': 3}

In [222]: solar_system.setdefault('Mars', 4)
Out[222]: 4

In [223]: solar_system
Out[223]: {'Sol': 0, 'Mercury': 1, 'Venus': 2, 'Earth': 3, 'Mars': 4}
```

因为键 'Mars' 不存在，所以该方法将其及其在太阳系中的顺序（4）一起添加了进去。但如果你尝试更改一个现有的键，比如 'Earth'，该方法只会返回其值而不做任何更改：

```python
In [224]: solar_system.setdefault('Earth', 42)
Out[224]: 3

In [225]: solar_system
Out[225]: {'Sol': 0, 'Mercury': 1, 'Venus': 2, 'Earth': 3, 'Mars': 4}
```

假设你想统计 2021 年与冠状病毒相关的文章中，辉瑞、莫德纳和强生公司被提及的次数。你计划将计数存储在一个字典中。`fromkeys()` 方法将帮助你设置这个字典，用具有相同初始值的键填充它。默认值是 `None`，但在本例中，使用 0。你需要以元组的形式传递键，后跟一个值：

```python
In [226]: companies = ('Pfizer', 'Moderna', 'Johnson & Johnson')

In [227]: company_counts = dict.fromkeys(companies, 0)

In [228]: company_counts
Out[228]: {'Pfizer': 0, 'Moderna': 0, 'Johnson & Johnson': 0}
```

##### 执行反向查找

字典经过优化，可以高效地查找给定键的值。但有时你可能想找到与给定值对应的所有键（例如，根据电话号码查找关联的姓名）。没有内置功能可以执行“反向查找”，因此你需要定义一个函数来完成此任务。让我们看看：

```python
In [229]: def lookup_keys(d, v):
    ...:     keys = []
    ...:     for k in d:
    ...:         if d[k] == v:
    ...:             keys.append(k)
    ...:     return keys
```

我们还没有介绍函数，所以我来解释一下。我们使用 `def` 关键字定义了一个名为 `lookup_keys` 的函数，它有两个参数：`d`（代表字典）和 `v`（代表值）。当你按 ENTER 键时，Python 会自动缩进四个空格，这表示你正在函数内部工作。因为同一个值可以与多个键关联，所以我们创建了一个名为 `keys` 的空列表来保存这些值。接下来，我们遍历字典中的键，如果键的值与指定的值（`v`）匹配，就将其追加到列表中。循环结束后，我们使用 `return` 关键字返回列表，这结束了函数并使列表可供程序的其余部分访问。

让我们使用上一节中的 `solar_system` 字典来测试这个函数。在括号内传递字典的名称和 3（代表第三颗行星）：

```python
In [230]: lookup_keys(solar_system, 3)
Out[230]: ['Earth']
```

正如你所料，反向查找比正向查找运行得慢。

##### 打印字典

如果你使用 `print()` 函数打印字典，你会得到构建字典时使用的所有花括号、引号和逗号。为了解决这个问题，你可以使用“美化打印”技术。

如果你在线搜索“美化打印 Python 字典”，你会发现许多方法，例如 `pprint()`，它们比内置的 `print()` 函数产生更可读的输出。让我们在这里看一个，即 `json.dumps()` 方法。

`json.dumps()` 方法将 Python 对象转换为 JSON 字符串。这反过来将字典格式化为美观的 JSON 格式。该方法接受三个用于美化打印的参数：字典名称、一个布尔值（`True` 或 `False`）表示是否对键进行排序，以及缩进的空格数。

在下面的示例中，我们导入 `json`，创建一个字典（`d`），然后使用 `print()` 函数和 `json.dumps()` 打印它以进行比较：

```python
In [231]: import json

In [232]: letter_order = dict(z=26, c=3, a=1, b=2, g=7, t=20)

In [233]: print(letter_order)
{'z': 26, 'c': 3, 'a': 1, 'b': 2, 'g': 7, 't': 20}
```

```json
{
    "z": 26,
    "c": 3,
    "a": 1,
    "b": 2,
    "g": 7,
    "t": 20
}
```

JSON输出比`print()`返回的水平布局更易于阅读。不过，它只适用于JSON支持的数据类型，这意味着嵌入的集合和函数将会失败。

虽然我们有点超前了，但值得注意的是，你可以使用`for`循环、内置的`sorted()`函数和`print()`来遍历、排序和打印字典。你甚至可以用f-字符串来“美化”它，就像这个例子：

```
In [235]: for k in sorted(letter_order):
    ...:     print(f'{k}: {letter_order[k]}')
a: 1
b: 2
c: 3
g: 7
t: 20
z: 26
```

你可以通过在`print`命令的第一个单引号后添加空格或制表符（`\t`）来缩进输出，类似于`json.dumps()`方法。试试看。

#### 检验你的知识

- 15. 你会用什么来初始化一个所有值都为空的字典？
    a. `setdefault()`方法
    b. `fromkeys()`方法
    c. `update()`方法
    d. 内置的`zip()`函数
- 16. 关于字典，以下哪项陈述是错误的？
    a. 成员搜索非常快。
    b. 字典经过优化，可以为给定的值查找对应的键。
    c. 你可以用`pprint()`模块来美化打印字典。
    d. 字典比列表更耗费内存。
- 17. 创建一个笑话字典，将铺垫句映射到笑点。这里有几个供你开始：“你听说那个绑架案了吗？他睡了三个小时。”“我组建了一个叫‘999兆字节’的乐队。”“你永远也得不到演出机会。”“我听说你不得不射杀你的狗。它生气了吗？”“它对此可不太高兴！”
- 18. 在`contacts['Nix', 'Goaty'] = 'goatynix@gmail.com'`中，方括号内包含的是什么数据类型？
    a. 字符串
    b. 列表
    c. 元组
    d. 集合

### 总结

在本章中，你学习了Python中用于处理集合的四种数据类型。元组是一种不可变的序列类型，它按定义的顺序保存一组对象，通过整数索引。列表是一种可变的序列类型，它按定义的顺序保存一组对象，通过整数索引。集合是一种可变的集合类型，它保存一组无序的唯一对象。字典是一种可变的映射类型，它保存一组有序的唯一对象（键），这些键映射到关联的对象（值）。

这些内置的数据结构各有其用途和独特的行为。元组内存效率高，并且是保存对象“安全”的好地方，因为它们在创建后不可更改。列表是可变的，灵活且适用于许多任务，尽管成员搜索较慢。集合可用于高效地从数据集中删除重复项，提供非常快速的成员搜索，并允许你执行数学集合操作，如并集和交集。字典也提供快速的成员搜索，并让你轻松地为带标签的数据建立关联数据库。如果你不确定某种数据类型的行为，请在将其纳入代码之前，花时间在交互式控制台中进行测试。

还有很多东西需要学习。*推导式*，我们将在下一章介绍，它提供了创建列表、集合和字典的简写方法。可导入的模块，如*collections*和*itertools*，为处理容器数据类型提供了有用的工具。我们将在第11章中介绍这些。然后，在第12章中，我们将研究如何将外部数据集加载到列表、集合等中，而不是逐项输入它们。现在，是时候学习*流程控制*了。

# 10
## 流程控制

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_342_0.png)

到目前为止，我们一直专注于程序的组成部分，例如表达式、变量和数据类型。我们已经将其中一些组合成简单的可执行指令，但这些指令大多是线性的；换句话说，它们是按照编写的顺序执行的。更复杂的程序将包括跳过整个代码部分、跳回开头或在多个选项中做出选择的分支指令。要处理这些情况，你需要一种控制代码流程的方法。

*执行流程*指的是程序中语句运行的顺序。执行从代码顶部开始，执行第一条语句，之后语句按顺序读取。但这个顺序不必是从上到下。事实上，大多数程序中的流程就像繁忙十字路口的汽车一样改变方向。

*流程控制语句*赋予Python决定接下来执行哪些指令的能力。你可以将这些语句视为流程图中的菱形，表示需要做出决策才能继续前进（图10-1）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_343_0.png)

图10-1：菱形代表流程图中的一个决策。

此流程图评估`number`变量是否大于或等于3。由此产生的决策导致代码选择一条路径或另一条路径，这个过程称为*分支*。

在本章中，我们将讨论`if`、`else`、`elif`、`while`、`for`、`break`和`continue`流程控制语句和子句。我们还将研究监控流程执行和处理可能发生的任何异常的方法。

#### if语句

`if`语句是一个条件或关系语句。所有控制语句，包括`if`语句，都以冒号（:）结尾，后跟一个缩进的代码块。只有当`if`语句的条件为`True`时，这个缩进的子句才会执行。否则，该子句将被跳过。

例如，此代码片段检查42是否小于2。只有当条件测试结果为`True`时，它才会打印消息：

```
In [1]: if 42 < 2:
   ...:     print("That's crazy!")
In [2]:
```

所有`if`语句都必须表达一个*条件*，这是一个真或假的表达式。此示例使用比较运算符（<）来表达条件。另一种选择是使用布尔值（在第8章中介绍）。

如果你运行此代码，你应该注意到什么也没发生。这是因为该语句的计算结果为False。这没关系，但在大多数情况下，你会希望显式处理False结果，即使只是为了明确表示没有遗漏代码。

你可以通过添加一个`else`子句来实现这一点，该子句在`if`语句不执行时执行。图10-1中的菱形代表一个if-else语句，其工作原理如下：

```
In [3]: number = 2

In [4]: if number <= 3:
   ...:     print(number)
   ...: else:
   ...:     print('Out of range.')
2
```

`else`子句代表图10-1中的False分支。如果`if`语句中的条件未满足，它将打印字符串'Out of range.'。

##### 处理代码块

`if`语句和`else`子句正下方的代码行是缩进的。缩进代码告诉Python解释器一组语句属于特定的代码块。这些代码块作为一个单元执行，并在缩进级别降回零或与包含块相同的级别时结束。

大多数编程语言使用特定的语法来构建代码，例如用花括号（{}）标记块，用分号（;）结束行。Python使用空格，因为它在视觉上更容易理解，如图10-2所示，该图说明了前面的if语句。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_344_0.png)

第一行末尾的冒号让Python知道一个新的代码块即将出现。此块中的每一行必须缩进相同的量。在图中，Block 1是当`if`语句的条件为`True`时运行的代码。

接下来的`else`子句返回到之前的缩进级别。`else`后的冒号表示另一个块的开始（当`if`语句的条件为`False`时运行的块，即Block 2），这也必须缩进。

我们一直在处理单个缩进级别，但代码块可以包含更深层次缩进或*嵌套*的代码块。在下面的示例中，第`In [7]`行之后的每一行输入都代表一个新的代码块：

```
In [5]: genus = 'rattus'

In [6]: species = 'norvegicus'

In [7]: if genus == 'rattus':
    ...:     if species == 'norvegicus':
    ...:         print('The common brown rat.')
The common brown rat.
```

如果你在缩进代码时犯了错误，别担心，Python会告诉你。根据错误发生的位置（例如在函数外部或内部），它将引发`SyntaxError`或`IndentationError`。

> **注意**

根据PEP8风格指南（https://pep8.org/#indentation/），你应该每个缩进级别使用四个空格，并且优先使用空格而不是制表符。默认情况下，Spyder文本编辑器会将制表符转换为四个空格，因此你可以减少重复性劳损的风险。你可以在工具 ▸ 首选项 ▸ 编辑器 ▸ 源代码 ▸ 缩进字符下找到此选项。

##### 使用else和elif子句

`if`语句附带另一个可选子句，称为`elif`（“else-if”的缩写），当`if`语句的计算结果为`False`时，它会测试另一个条件。`elif`子句允许你检查多个表达式是否为`True`，并在其中一个条件计算结果为`True`时立即执行一个代码块。然后，你可以使用`else`子句作为最终的“兜底”，在之前的条件都不满足时运行。

让我们使用`elif`和`else`来比较一个代表核反应堆核心温度（以摄氏度为单位）的变量与几个可能的响应：

```
In [8]: core = 300

In [9]: if core < 200:
    ...:     print("Core is shut down")
    ...: elif 200 <= core < 300:
    ...:     print("Core is below optimum")
    ...: elif core == 300:
    ...:     print("Core is at optimum")
    ...: elif 300 < core < 1800:
    ...:     print("Core is above optimum")
    ...: else:
    ...:     print("Meltdown! Run for your life!")
Core is at optimum
```

代码首先将核心变量的最佳工作温度赋值为300摄氏度。接下来，一个if语句测试温度是否低于200°。如果是，核心应该被关闭，因此会打印相应的消息。然后，一系列elif子句检查其他结果，例如核心温度恰好为300°，并打印适当的响应。最后，如果所有前面的条件都评估为False，则执行else子句。这将捕获大于或等于1800的核心值。用else子句结束if语句块可确保至少执行一个子句，而不会留下空响应。

使用else子句时，需要非常小心，确保你的代码能正确处理所有可能的值范围。例如，以下代码打印了熔毁警告，尽管核心温度只有200°。看看你能否找出问题所在：

```
In [10]: core = 200

In [11]: if core < 200:
    ...:     print("Core is shutdown")
    ...: elif 200 < core < 300:
    ...:     print("Core is below optimum")
    ...: elif core == 300:
    ...:     print("Core is at optimum")
    ...: elif 300 < core < 1800:
    ...:     print("Core is above optimum")
    ...: else:
    ...:     print("Meltdown! Run your life!")
Meltdown! Run your life!
```

因为这段代码未能明确处理核心值恰好为200的情况，它在else子句中被评估，导致了不正确的消息和许多不必要的惊慌。

同时确保*只有一个*条件评估为True。使用`elif`的一个优点是，如果一个条件评估为True，程序将执行其对应的代码块并立即退出该语句。这是高效的，但如果多个`elif`条件评估为True，只有与*第一个*True条件关联的代码块会执行。

为了说明，这里有一段编写不当的代码，它使用`elif`来增加多个条件重叠的计数变量：

```
In [12]: dogs = ('poodle', 'bulldog', 'husky')

In [13]: cats = ('persian', 'siamese', 'burmese')

In [14]: popular_breeds = ('poodle', 'persian', 'siamese')

In [15]: dog_count = 0

In [16]: cat_count = 0

In [17]: popular_breeds_count = 0

In [18]: animal = 'poodle'

In [19]: if animal in dogs:
    ...:     dog_count += 1
    ...: elif animal in cats:
    ...:     cat_count += 1
    ...: elif animal in popular_breeds:
    ...:     popular_breeds_count += 1

In [20]: dog_count
Out[20]: 1

In [21]: cat_count
Out[21]: 0

In [22]: popular_breeds_count
Out[22]: 0
```

这段代码首先赋值了狗品种、猫品种和综合流行品种的元组。然后为每个类别赋值了计数变量，之后将贵宾犬品种赋值给`animal`变量。

接下来，一系列条件语句评估`animal`变量。如果它在`dogs`元组中，则`dog_count`变量增加1。否则，如果它在`cats`元组中，则`cat_count`变量增加，然后，如果它只在`popular_breeds`元组中，则`popular_breeds_count`增加。

当你运行代码并检查计数时，它们是不正确的。尽管“贵宾犬”同时存在于`dogs`和`popular_breeds`元组中，但只有`dog_count`变量被更新了。因为第一个`elif`子句评估为True，if语句立即终止，流行品种的评估从未执行。

##### 使用三元表达式

为了方便，Python允许你将if-else块组合成一个称为三元表达式的单一表达式，其语法如下：

```
true expression if condition else false expression
```

这是一个例子：

```
In [23]: core = 1801

In [24]: 'Run for your lives!' if core >= 1800 else 'So far so good!'
Out[24]: 'Run for your lives!'
```

三元表达式让你以牺牲可读性为代价编写简洁的代码。它们应该只用于简单直接的条件和表达式。

##### 使用布尔运算符

为了进一步帮助你进行比较，Python提供了and、or和not运算符。这三个运算符比较布尔值并评估为一个布尔值。

布尔运算符的可能结果可以用真值表表示，我们在表10-1中展示。

表10-1：and/or运算符的真值表

| 表达式 | 评估结果 |
|---|---|
| True and True | True |
| True and False | False |
| False and True | False |
| False and False | False |
| True or True | True |
| True or False | True |
| False or True | True |
| False or False | False |

如你所见，`and`运算符仅当*两个*布尔值都为`True`时，才将表达式评估为`True`。`or`运算符在*任一*布尔值为`True`时评估为`True`。例如，如果你早餐吃了玉米片*或*葡萄干麸皮，你可以说你吃了“麦片”，但除非你同时吃了培根*和*鸡蛋，否则你不能说你吃了“培根和鸡蛋”。

`not`运算符仅作用于*一个*表达式或布尔值，并评估为*相反*的布尔值。例如：

```
In [25]: not False
Out[25]: True
```

使用`and`、`or`和`not`，你可以构建更复杂的比较来指导代码的执行流程。在控制台中尝试几个例子：

```
In [26]: 'a' == 'a' and 10 > 2
Out[26]: True

In [27]: (10 > 2) and (42 > 2) and ('a' == 'b')
Out[27]: False

In [28]: (10 < 2) or ('a' != 'b')
Out[28]: True
```

Python将从左到右评估每个表达式，直到得到一个单一的布尔值。然后将这些布尔值评估为一个单一的值，要么是`True`，要么是`False`。运算顺序如下：

数学运算符 → 比较运算符 → `not`运算符 → `and`运算符 → `or`运算符

使用布尔运算符，你可以在`if`语句中比较多个变量。这里有一个例子，你使用腿的数量和发出的声音来区分动物：

```
In [29]: legs = 4

In [30]: sound = 'bark'

In [31]: if legs == 4 and sound == 'bark':
    ...:     print('a dog')
    ...: elif legs == 4 and sound == 'meow':
    ...:     print('a cat')
a dog
```

在前面的例子中，两个条件都必须为`True`，`if`语句才会执行。在下面的例子中，只需要其中一个条件为`True`：

```
In [32]: today = 'Sunday'

In [33]: if today in ('Saturday', 'Sunday'):
    ...:     print('Enjoy your weekend!')
Enjoy your weekend!
```

如果今天是星期六或星期天，你就处于周末，print()函数就会被调用。

请注意，使用if语句语法时很容易出错。以下代码看起来合乎逻辑，但无论today变量的值是什么，它都会评估为True：

```
In [34]: today = 'Saturday'

In [35]: if today == 'Saturday' or 'Sunday':
    ...:     print('Enjoy your weekend!')
Enjoy your weekend!
```

#### 循环

循环允许在关键字下缩进的某些步骤重复执行。重复持续到满足某个条件，这使得循环很像if语句，但它们可以运行不止一次。

Python使用while和for关键字进行循环。它们分别对应于条件控制循环和集合控制循环。

while关键字加上一个条件构成一个while语句。这些用于重复执行一段代码块，直到给定的条件评估为False。此时，程序中循环之后的下一行代码被执行。语法如下：

```
while some condition is True:
    do something
```

for关键字用于将一段代码块重复固定次数或遍历一系列项目。基本语法如下：

```
for something in something:
    do something
```

当for循环用完项目时，其底层条件变为False，循环结束并将控制权返回到for循环块下的第一行代码。

##### while 语句

while 语句会测试一个条件，并反复执行代码块，直到该条件为 False（图 10-3）或你使用 break 语句显式结束循环（稍后会详细介绍）。事实上，while 循环可以无限期地运行下去。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_351_0.png)

while 循环适用于执行某些操作直到达到目标。例如，你可以模拟一群鹿的种群增长，直到种群数量达到目标值，此时模拟循环可以停止并记录详细信息，例如达到目标所需的时间或成年鹿的平均体重。

一个更简单的例子是密码测试。在下面的代码中，我们给用户设定一个固定的次数来输入正确的值。

```
In [36]: password = ''

In [37]: count = 0

In [38]: ❶ while password != 'Python':
    ...:     password = input("Enter your password: ")
    ...:     count += 1
    ...:     ❷ if count > 3:
    ...:         print("No more tries.")
    ...:         break
```

在这个例子中，我们首先创建一个空的密码变量，并将计数变量设置为 0。然后我们使用 while 关键字开始一个循环 ❶。如果 password 不等于 "Python"，缩进的 while 子句将提示用户输入密码。然后它将 `count` 变量加 1，并使用 `if` 语句检查是否超过了允许的尝试次数 ②。如果此条件评估为 `True`，则通知用户已超过允许的尝试次数，并且 `break` 关键字结束循环。如果 `count` 小于或等于 3，循环将继续提示用户输入密码。如果用户输入了正确的密码，循环将悄然结束。

图 10-4 用流程图记录了这个循环。注意 `while` 和 `if` 条件是如何用菱形标记的。这是因为它们代表了决策点。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_352_0.png)

图 10-4：密码 while 循环的流程图

循环的每次执行称为一次*迭代*。`while` 循环可以*无限*迭代，因为循环次数在开始时并未明确指定。`while` 循环可以运行一百万次，也可以在第一次迭代后结束，这取决于其条件是否满足。

> **注意**

*如果你的程序陷入无限循环，可以使用 CTRL-C 来停止程序并退出。*

### 测试你的知识

1. 每个新的代码块应该缩进 _____ 个空格。
2. 判断对错：`or` 运算符仅当*两个*布尔值都为 `True` 时，才将表达式评估为 `True`。
3. 编写一个永不结束的 `while` 循环，然后使用 CTRL-C 停止它。
4. 哪些值可以用来表示 `False`？
   a. 0
   b. 0.0
   c. F
   d. 以上所有
5. 要形成猪拉丁语，需要取一个以辅音开头的英语单词，将辅音移到末尾，并在其后添加 "ay"。如果单词以元音开头，则只需在末尾添加 "way"。使用 Spyder 文本编辑器编写一个程序，该程序接受一个单词作为输入，并使用索引和切片返回其猪拉丁语等效形式。保持程序运行，直到用户决定退出。

##### for 语句

`for` 语句允许你执行一个循环固定次数。这个次数通常使用内置的 `range()` 函数来指定。这个内存高效的函数返回一个从 0（默认）开始、在指定终点之前结束的均匀间隔的数字序列。以下是 `range()` 函数的语法：

range(start, stop, step)。

start 和 step 参数是可选的。如果省略，start 参数默认为 0，step 默认为 1。

下面是一个 for 循环使用 range() 打印五个数字的例子：

```
In [39]: for i in range(5):
   ...:     print(i)
0
1
2
3
4
```

注意 5 没有包含在输出中。这是因为函数读取到 stop 值但不包含它。for 语句下方的代码块是缩进的，就像在 while 循环中一样。

下面是一个使用 range() 中所有三个参数（start, stop, step）来打印从 1 到 6 的每隔一个数字的例子：

```
In [40]: for i in range(1, 6, 2):
   ...:     print(i)
1
3
5
```

注意，前面代码中的 i 是迭代数字范围时的约定用法。任何合法的变量名（如 num 或 number）都可以。如果你使用代码检查工具，下划线 (_) 是首选；其他名称有时可能会触发未使用变量的警告。

你可以将 range() 与 len() 函数结合使用，以获取任意大小序列的终点。下面是一个例子：

```
In [41]: my_list = ['a', 'b', 'c', 'd', 'e']

In [42]: for i in range(len(my_list)):
   ...:     print(my_list[i])
a
b
c
d
e
```

这段代码首先将一个字母列表赋值给 my_list 变量。在下面的 if 语句中，将 range() 函数传递给这个列表的长度（由 len() 函数确定）来设置迭代次数。在每次迭代中，i 的当前值用作列表的索引，并打印相应的字母。

虽然这行得通，但这段代码不是很 Pythonic。幸运的是，你可以直接在 for 语句中使用可迭代对象。记住，可迭代对象是可以一次返回其项的对象。这些包括 range、list、tuple、string、set 等序列类型。因此，你不需要跟踪可迭代对象的大小或使用运行索引。以下是使用这种格式的前面代码片段：

```
In [43]: for item in my_list:
   ...:     print(item)
a
b
c
d
e
```

注意这段代码读起来几乎像英语。没有比这更 Pythonic 的了！

> **注意**

切勿在循环遍历列表时添加或删除项目。如果你想在循环中更改列表，请将更改附加到新列表中。

你甚至可以循环遍历字符串并打印其字符，而无需使用中间变量来保存字符串：

```
In [44]: for letter in "Python":
   ...:     print(letter)
p
y
t
h
o
n
```

如果你在循环过程中需要项目的索引，最好的解决方案是使用内置的 enumerate() 函数。此函数为可迭代对象的每个项目添加一个计数器，并返回一个 enumerate 对象，允许你循环遍历可迭代对象并跟踪迭代次数。第一个索引值默认从 0 开始，但你可以通过指定起始索引来覆盖它。以下示例从列表数据类型中生成一个带编号的项目列表（从 1 开始）：

```
In [45]: equipment_list = ['binoculars', 'rock hammer', 'hand lens']

In [46]: for index, item in enumerate(equipment_list, start=1):
    ...:     print(index, item)
1 binoculars
2 rock hammer
3 hand lens
```

`enumerate()` 的其他一些用途包括从列表中选择每 *n* 个项目、在 *n* 个项目后结束循环，以及在绘图时使用索引作为线宽或符号大小。

##### 循环控制语句

*循环控制语句*用于循环内部以改变正常的执行顺序。之前，你使用了 `break` 语句来中断并结束 `while` 循环。Python 还使用 `continue` 和 `pass` 语句来控制循环。

###### break 语句

`break` 关键字允许你随时退出循环的代码块。一个常见的用法是将 `while` 设置为 `True`（`while True:`），然后在满足条件时“手动”跳出循环。因为 `True` 总是评估为真，所以没有条件可以停止循环，因此你必须使用 `break` 来强制结束。

在嵌套循环中，`break` 只终止它所在的块以及任何内部块。外部循环将继续运行。例如，以下示例包含两个嵌套循环：

```
In [47]: mythbusters = ['Kari', 'Grant', 'Tory']

In [48]: MYTHBUSTERS = ['Adam', 'Jamie']

In [49]: for star in mythbusters:
    ...:     for big_star in MYTHBUSTERS:
    ...:         if big_star == 'Adam':
    ...:             break
    ...:     print(star, big_star)
Kari Adam
Grant Adam
Tory Adam
```

即使 `break` 语句中断了内部 `for` 循环并阻止了 "Jamie" 的打印，外部循环仍然运行完成。

###### continue 语句

`continue` 关键字会立即将控制权返回到循环的开头，跳过其下方的所有循环语句。例如，以下示例使用 `while` 循环来验证用户的用户名和密码。在 Jupyter Qt 控制台中输入代码，然后使用 SHIFT-ENTER 运行：

```
In [50]: while True:
    ...:     name = input('Enter your username: ')
    ...:     if name != 'Alice':
    ...:         ❶ continue
    ...:     ❷ pwd = input('Enter your password: ')
    ...:     if pwd == 'Star_Lord':
    ...:         ❸ break
    ...:     else:
    ...:         print('That password is incorrect')
```

当然，第一步是获取正确的用户名。如果第一个 `if` 语句的条件评估为 `True`（即用户名*不是* “Alice”），`continue` 语句会中断循环并重新开始序列 ❶。如果用户名通过测试，则跳过 `continue` 语句，并提示用户输入密码 ❷。如果用户输入了正确的值，`break` 语句会结束循环 ❸。否则，会提示用户密码错误，然后循环重新开始。

###### pass 语句

你可以使用 `pass` 关键字来构建“空”循环，即不执行任何操作的代码块。这些关键字用作未来代码的占位符，或标记你有意省略某些内容的地方。例如，以下代码片段中，我们选择不打印 Python 中的 `h`：

```
In [51]: word = 'Python'
In [52]: count = 0
In [53]: while count < len(word):
    ...:     if count < 3:
    ...:         print(word[count])
    ...:     ❶ elif count == 3:
    ...:         pass
    ...:     else:
    ...:         print(word[count])
    ...:     count += 1
P
y
t
o
n
```

这段代码将 “Python” 赋值给 `word` 变量，将 0 赋值给 `count` 变量。当 `count` 的值小于 `word` 的长度时，循环会打印 `word` 中当前 `count` 值索引处的每个字符。但是，如果 `count` 等于 3，则使用 `pass` 关键字继续循环而不执行任何操作。

你本可以通过只打印 `count < 3` 和 `count > 3` 来实现相同的效果，但这事后可能被视为索引错误（参见前面核心温度示例中的行 In [10]-[11]）。通过包含对 `h` 的引用并使用 `pass` ❶，可以清楚地表明你知道自己在做什么。你基本上是在说：“我知道这个索引处有一个字母，我故意不打印它。”

##### 用推导式替代循环

在 Python 中，*推导式* 是一种从现有序列（如列表、集合或字典）构建新序列的方式。例如，你可能想创建一个包含另一个列表中数字的对数的新列表。作为标准 `for` 循环的替代方案，推导式更快、更优雅、更简洁。

推导式的一个缺点是，你无法在循环中嵌入 `print()` 函数来帮助你跟踪正在发生的事情。当使用复杂的表达式时，它们也可能相当难以阅读，但对于简单的表达式，它们是无与伦比的。Python 支持列表、字典、集合的推导式，以及我们将在下一章讨论的生成器。

###### 列表推导式

要使用 *列表推导式* 创建新列表，请将推导式表达式括在方括号中。要使用条件从现有可迭代对象中选择项目，请使用以下语法：

```
new_list = [item for item in iterable if item satisfies condition]
```

如果你想在将项目添加到新列表之前更改这些项目或生成新项目，请使用以下语法：

```
new_list = [expression for item in iterable if condition]
```

例如，以下示例接受一个字符串，遍历它，将每个字母大写，并将大写字母附加到新列表中：

```
In [54]: word = 'Python'

In [55]: letters = [letter.upper() for letter in word]

In [56]: letters
Out[56]: ['P', 'Y', 'T', 'H', 'O', 'N']
```

在这里，我们将一个字符串赋值给 `word` 变量，然后使用列表推导式 `[letter.upper() for letter in word]` 创建了 `letters` 列表。注意语法有点反向，因为循环变量 (`letter`) 出现在它被定义之前。

以下示例从 “Python” 中提取大写的 “P”。注意如何在推导式中使用 `if` 语句：

```
In [57]: cap = [letter.upper() for letter in word if letter.isupper()]

In [58]: cap
Out[58]: ['P']
```

行 `In [57]` 中的单行列表推导式等效于以下使用标准 `for` 循环的代码：

```
In [59]: cap = []

In [60]: for letter in word:
    ...:     if letter.isupper():
    ...:         cap.append(letter)
```

在这种情况下，列表推导式为你节省了三行代码。
你也可以使用嵌套的 `for` 循环创建列表推导式，如下所示：

```
In [61]: first = ['Python is']

In [62]: last = ['fun', 'easy', 'neat']

In [63]: print([f + ' ' + l for f in first for l in last])
['Python is fun', 'Python is easy', 'Python is neat']
```

你可以在 https://docs.python.org/3/tutorial/datastructures.xhtml 查看更多列表推导式的示例。

###### 字典推导式

*字典推导式* 类似于列表推导式，不同之处在于它们使用键值 (k, v) 对代替项目，用花括号括起来，并返回字典而不是列表。

你可以在现有字典上使用字典推导式，在这种情况下，你要么根据某些条件从现有字典中选择键值 (k, v) 对，要么根据条件对键和/或值使用表达式。通用语法是：

```
new_dict = {k:v for (k, v) in dictionary if k, v satisfy condition}
```

或：

```
new_dict = {k-expr:v-expr for (k, v) in dictionary if condition}
```

当在另一种类型的可迭代对象（如列表）上使用字典推导式时，你选择和/或更改可迭代对象中的现有项目，以作为新字典中的键值对。语法各不相同，但大致如下：

```
new_dict = {item:item-expr for item in iterable if condition}
```

请注意，表达式可以更改用于键、值或两者的项目。
以下示例中，我们从列表中提取偶数并将其映射到其平方：

```
In [64]: inputs = [1, 2, 3, 4, 5, 6]

In [65]: new_dict = {item:item**2 for item in inputs if item % 2 == 0}

In [66]: new_dict
Out[66]: {2: 4, 4: 16, 6: 36}
```

在这里，我们将两个元组（mineral 和 hardness 变量）组合在一起，创建莫氏矿物硬度等级的一部分：

```
In [67]: mineral = 'talc', 'gypsum', 'calcite'

In [68]: hardness = 1, 2, 3

In [69]: mohs = {m: h for (m, h) in zip(mineral, hardness)}

In [70]: mohs
Out[70]: {'talc': 1, 'gypsum': 2, 'calcite': 3}
```

请注意，你也可以通过调用内置的 `dict()` 函数来生成 mohs 字典，如下所示：

```
In [71]: mohs = dict(zip(mineral, hardness))
```

###### 集合推导式

集合推导式用花括号括起来，返回无序的集合。你可以使用以下语法从可迭代对象中选择现有项目：

```
new_set = {item for item in iterable if item satisfies condition}
```

或者，你可以在将项目添加到新集合之前，通过应用基于条件的表达式来更改项目或派生新项目：

```
new_set = {expression for item in iterable if condition}
```

以下示例返回字符串中的所有唯一字符，因为集合不允许重复值（这与 `set()` 函数相同）：

```
In [72]: pond_animals = ['turtle', 'duck', 'frog', 'turtle', 'snail', 'duck']

In [73]: unique_animals = {animal for animal in pond_animals}

In [74]: unique_animals
Out[74]: {'duck', 'frog', 'snail', 'turtle'}
```

在这里，我们使用表达式计算单词长度：

```
In [75]: unique_word_lengths = {len(word) for word in pond_animals}

In [76]: unique_word_lengths
Out[76]: {4, 5, 6}
```

#### 处理异常

当 Python 在执行过程中遇到错误时，会发生异常。这会导致它“引发异常”并生成一个表示错误的 Python 对象。如果不立即处理，异常会导致程序终止并显示错误消息。

幸运的是，异常可以通过流程控制被“捕获”和处理。这为你提供了修复问题、重试、提供更有帮助的错误消息或抑制错误的机会。

##### 使用 try 和 except

Python 提供了一个带有 `except` 子句的 `try` 语句来帮助你处理异常。`try` 语句让你可以隔离可能包含错误并导致程序崩溃的代码。如果代码包含错误，`except` 子句将通过提供仅在异常引发时执行的代码来处理它。

最简单的异常处理只是防止你的程序突然崩溃。它会显示一个警报和（希望是）一条有用的消息。下面是一个旨在处理用户错误输入的示例：

```
In [77]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except:
    ...:     print("Please start again and enter a whole number.")

Enter your age in years: Harry
Please start again and enter a whole number.
```

在这个例子中，`age` 值被转换为整数，因为我们希望 `age` 是一个以年为单位的整数。但用户输入了字母（`Harry`），这引发了 `ValueError` 异常，因为字母无法转换为整数。然而，你没有看到这个错误消息，因为我们使用 `try` 语句捕获了异常，它正如其名。它尝试隔离代码，让我们有机会在程序崩溃之前做点什么。在这里，我们向用户打印了一条消息，以便程序能够相对优雅地结束。

在大多数情况下，你希望指定要处理的异常类型，而不是像我们在前面的代码片段中那样捕获所有内置异常。你可以在第 183 页的表 7-4 中找到异常类型的列表。你也可以在控制台中创建你正在寻找的错误，并从生成的 `Traceback` 消息中读取异常名称。

让我们重写前面的代码片段以捕获 `ValueError`。只需在 `except` 后放置正确的异常名称，如下所示：

```
In [78]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except ValueError:
    ...:     print("Please start again and enter a whole number.")
```

你也可以通过将它们作为元组放在括号中放在 `except` 后面来捕获多种异常类型：

```
In [79]: except (ValueError, TypeError):
```

如果你想对每种错误类型使用不同的消息或采取不同的操作，只需在 `try` 语句中使用多个堆叠的 `except` 子句，格式如下：

```
try:
    something...
except ValueError:
    do something...
except TypeError:
    do something else...
```

你也可以将 Python 的错误消息融入你自己的定制版本中。异常有 `arguments`，这是 Python 提供的描述发生了什么的官方消息。你可以通过在异常类型后指定一个变量来使用参数，并在前面加上关键字 `as`。下面是一个例子：

```
In [80]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except ValueError as e:
    ...:     print(e)
    ...:     print("Please start again and enter a whole number.")

Enter your age in years: Steve
invalid literal for int() with base 10: "Steve"
Please start again and enter a whole number.
```

现在你两全其美：Python 精确但技术性的解释与为非程序员提供的更友好的说明相结合。

最后，你可以在所有 `except` 子句的末尾添加一个 `else` 子句。如果在 `try` 块的其他地方没有引发异常，这让你可以做一些事情，比如确认操作成功：

```
In [81]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except ValueError as e:
    ...:     print(f'\n{e}')
    ...:     print("Please start again and enter a whole number.")
    ...: else:
    ...:     print(f"You entered an age of {age} years")

Enter your age in years: 42
You entered an age of 42 years
```

##### 使用 raise 关键字强制引发异常

Python 的 `raise` 关键字允许你在发生特定条件时强制引发指定的异常。你可以用它来引发内置错误类型或你自己的自定义错误。它在验证输入时特别有用，例如强制使用最大值，或在处理正数时处理负数的输入。

要了解如何创建你自己的自定义错误，请在 Spyder 的文本编辑器中输入以下内容，并以你喜欢的任何名称保存：

```
word = input("Enter Harry's last name: ")
if word.lower() != 'potter':
    raise Exception('I was looking for Potter!')
```

在这里，你从用户那里接受一个名称，将其转换为小写，并与“potter”进行比较。如果名称不匹配，你使用 `raise` 关键字并调用 `Exception` 类，传递一个自定义消息。

现在，运行该文件并在提示时输入“Houdini”。你应该在控制台中看到如下大致输出（为简洁起见已截断）：

```
Enter Harry's last name: Houdini
Traceback (most recent call last):

--snip--

  File "C:/Users/hanna/file_play/junk.py", line 1, in <module>
    raise Exception('I was looking for Potter!')
Exception: I was looking for Potter!
```

要强制 Python 引发其内置异常之一，请用内置异常类的名称（见表 7-4）替换你之前使用的 `Exception` 类。在这个例子中，我们引发 Python 的内置 `TypeError` 异常：

```
number = 'Steve'
if isinstance(number, int):
    pass
else:
    raise TypeError("Only integers are accepted.")
```

你可以在 https://docs.python.org/3/tutorial/errors.xhtml 阅读更多关于 `raise` 的内容。

##### 忽略错误

如果你想在循环时忽略错误怎么办？例如，假设你已经使用 Python 的 `None` 关键字来定义数据集（data）中缺失或为空的样本值：

```
In [82]: data = [24, 42, 5, 26, None, 101]
```

你不想从数据集中删除这个占位符，因为它包含有价值的信息。它让你知道数据集不完整以及缺失数据的位置。但如果你尝试遍历数据并对其执行某些操作，例如将每个值除以 2，`None` 值将引发 `TypeError` 并导致程序崩溃：

```
In [83]: for sample in data:
    ...:     print(f'{sample / 2}')
12.0
21.0
2.5
13.0
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_5140/163932511.py", line 2, in <module>
    print(f'{sample / 2}')

TypeError: unsupported operand type(s) for /: 'NoneType' and 'int'
```

我们可以结合多个流程控制元素来处理这些缺失数据。在这里，我们在 `for` 循环中使用带有 `except` 子句的 `try` 语句：

```
In [84]: for sample in data:
    ...:     try:
    ...:         x = sample / 2
    ...:         print(x)
    ...:     except TypeError:
    ...:         print("missing data")
12.0
21.0
2.5
13.0
missing data
50.5
```

现在，循环运行完成并标记出数据缺失的位置。

然而，如果你想完全跳过缺失数据怎么办？例如，你想将输出传递给其他数学运算，而“缺失数据”值会干扰运算？在这种情况下，请使用 `continue` 语句，如下所示：

```
In [85]: for sample in data:
    ...:     try:
    ...:         x = sample / 2
    ...:         print(x)
    ...:     except TypeError:
    ...:         continue
12.0
21.0
2.5
13.0
50.5
```

现在，循环将缺失值视为不存在，因为它在遇到该值时继续循环。记住，`continue` 会立即将控制权返回到循环的开头。

#### 使用日志记录跟踪执行

要控制程序的流程，你需要知道它在关键位置返回了什么。跟踪这一点的一种方法是使用 `print()` 函数。这让你可以打印输出、变量的数据类型或关于重要步骤的其他有用信息。

`print()` 函数适用于小型程序，但如果你仅用它来对代码进行质量控制，可能会付出代价。为了清理你的代码和输出，你可能需要稍后返回并删除所有包含 `print()` 的行，或者将它们注释掉（在行首放置一个 #），这样它们就不会运行。

对于大型程序，更好的选择是使用 `logging` 模块。该模块是 Python 标准库的一部分，它可以提供关于你的程序在你选择的任何位置正在做什么的定制报告。五个 *日志级别* 让你按重要性对消息进行分类。这些列在表 10-3 中。

表 10-3：Python 的日志级别

| 级别 | 函数 | 描述 |
| :--- | :--- | :--- |
| **DEBUG** | `logging.debug()` | 用于诊断问题的详细信息 |
| **INFO** | `logging.info()` | 确认事情按预期进行 |
| **WARNING** | `logging.warning()` | 正常工作代码中的意外事件或潜在的未来问题 |
| **ERROR** | `logging.error()` | 错误阻止代码按预期运行 |

| 级别 | 函数 | 描述 |
| :--- | :--- | :--- |
| CRITICAL | logging.critical() | 可能导致程序停止的严重错误 |

需要记录消息的大型程序很难在控制台中编写，因此请在 Spyder 的文本编辑器中输入以下示例，并将其保存为 *logging.py* 之类的名称。此代码使用 `logging` 来检查一个元音计数程序是否正常工作：

```python
import logging
❶ logging.basicConfig(level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s - %(message)s')

word = 'scarecrow'
VOWELS = 'aeiouy'
num_vowels = 0

for letter in word:
    if letter in VOWELS:
        num_vowels += 1
❷ logging.debug('letter & vowel count = %s-%s', letter, num_vowels)
```

保存文件并按 F5（或单击 **Run** 按钮）执行代码。你应该会看到如下大致输出：

```
In [86]: runfile('C:/Users/hanna/.spyder-py3/temp.py', wdir='C:/Users/hanna/.spyder-py3')
202x-09-27 14:37:30,578 DEBUG - letter & vowel count = s-0
202x-09-27 14:37:30,580 DEBUG - letter & vowel count = c-0
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = a-1
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = r-1
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = e-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = c-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = r-2
202x-09-27 14:37:30,583 DEBUG - letter & vowel count = o-3
202x-09-27 14:37:30,583 DEBUG - letter & vowel count = w-3
```

让我们看看你做了什么。导入模块后，你使用了 `basicConfig()` 方法来设置和格式化你想要看到的调试信息 ❶。`DEBUG` 级别是最低的信息级别，用于诊断详细信息。在此处添加时间戳 (`%(asctime)s`) 并非必要，但在调试长时间运行的程序时，它可能会变得重要。

在设置好要计数的单词、元音常量和计数变量后，你启动了一个 `for` 循环遍历单词中的字母，并将每个字母与 `VOWELS` 的内容进行比较。如果字母匹配，你就将 `num_vowels` 计数器加 1。

对于评估的每个字母，你都使用 `logging.debug()` 来输入自定义文本消息，以显示当前计数 ❷。`logging` 输出显示在控制台中。你可以看到时间戳、日志级别和累计的元音计数，以及哪些字母改变了计数。在这种情况下，只有元音会改变计数，因此程序似乎按预期工作。

你可以将记录的消息重定向到一个永久的 *文本文件*，而不是在屏幕上显示它们。只需在 `logging.basicConfig()` 函数中使用 `filename` 关键字，如下所示：

```python
logging.basicConfig(filename='vowel_counter_log.txt',
                    level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s - %(message)s')
```

如上所述，此代码会将日志文件保存到与你的 Python 文件相同的文件夹中。要将其保存到其他位置，你需要指定一个路径。

`print()` 函数和 `logging` 都会减慢你的程序速度。不过，禁用 `logging` 消息更容易。使用 `logging.disable()` 函数，你可以用一行代码关闭某个级别的所有消息，如下所示：

```python
import logging
logging.disable(logging.CRITICAL)
```

将 `logging.disable()` 放在程序顶部附近，就在 import 语句下方，可以让你轻松找到它，并通过用井号注释掉来切换消息的开启和关闭，如下所示：

```python
import logging
#logging.disable(logging.CRITICAL)
```

`logging.disable()` 方法将抑制指定级别及以下的所有消息。因为 `CRITICAL` 是最高级别，所以你可以用它来禁用每个级别的消息。这比查找并删除（或注释掉）多个 `print()` 调用要容易得多。

有关 `logging` 模块的更多详细信息，请查看 [https://docs.python.org/3/library/logging.xhtml](https://docs.python.org/3/library/logging.xhtml) 处的文档。有关基础教程，请访问 [https://docs.python.org/3/howto/logging.xhtml](https://docs.python.org/3/howto/logging.xhtml)。

#### 检验你的知识

- 6. 编写一个代码片段，要求用户输入用户名和密码。如果用户名不正确，则持续询问直到用户输入正确。如果只有密码不正确，则持续询问正确的密码，但不要重复用户名请求。
- 7. for 循环只是 while 循环的简洁版本。编写一个行为类似于 for 循环并打印单词 "Python" 五次的 while 循环。
- 8. 使用列表推导式创建一个包含 1 到 10 之间所有偶数的列表。
- 9. 使用带有 range() 函数的 for 循环打印一个从 10 到 0 的 NASA 风格倒计时。
- 10. 一条秘密信息隐藏在以下每个单词的中心：“age”、“moody”、“knock”、“adder”、“project”、“stoop”、“blubber”。使用 for 循环查找并打印该信息。
- 11. 使用文本编辑器编写一个“猜数字”游戏，该游戏随机选择一个 1 到 100 之间的整数（使用 random.randint()），并告诉玩家他们的答案是太高还是太低，直到他们猜对为止。在玩家获胜时通知他们，并告诉他们尝试了多少次。
- 12. 使用文本编辑器编写一个“幸运饼干”程序，向用户提供三个选项的菜单：退出、打开幸运饼干或打开不幸饼干。创建一个正面运势列表和一个有趣的“不幸”列表，并使用 random 模块的 choice() 函数从每个列表中随机选择。将结果打印到屏幕上。

### 总结

编程的魔力在于程序在执行过程中做出决策的能力。这些决策通过评估为 True 或 False 的条件来实现。通过将比较和布尔运算符与 `if`、`elif` 和 `else` 等条件语句结合使用，你可以控制代码的功能以及执行时机。

*缩进*（空白）用于将代码分隔成功能相似的段落，称为 *块*。缩进级别让 Python 知道块的开始和结束位置。这反过来又帮助你控制程序的执行流程。

`while` 循环会导致代码反复执行，直到满足某个条件。另一方面，`for` 循环会运行指定的次数，或者直到耗尽容器数据类型（如列表）中的项目。两种类型的循环都可以用 `break` 语句手动中断，或者使用 `continue` 语句强制跳回开始。

`for` 循环可以使用 *推导式* 简化为单行代码。你可以将这些推导式用于列表、集合和字典。对于简单表达式，推导式不仅比 `for` 循环更简洁，而且更快。

因为错误会影响代码的流程，Python 提供了带有 `except` 子句的 `try` 语句，以帮助你通过抑制错误、修复错误、创建自定义错误消息或让用户重试来处理错误。为了帮助你查找和调试错误及其他问题，Python 提供了 `logging` 模块。与 `print()` 函数相比，`logging` 是一种更复杂且更易于管理的方式来监控大型程序的执行流程。

另一种控制流程的方法是编写函数。我们将在下一章中探讨这些重要的“小程序”。

# 11
## 函数和模块

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_371_0.png)

*函数* 是一组可重用的指令，用于执行特定任务。当函数完成其任务时，执行流程会返回到更大代码结构中的适当位置。*模块* 是程序，通常包含函数，用于执行一个任务或一组相关任务。虽然你可以就地定义函数，但必须将模块导入 Python 程序才能使用它们。

函数和模块都允许你通过 *抽象* 过程来简化代码。抽象是将某些过程的细节移入一个看似更简单的对象中，远离主例程的行为。之后，你可以通过在单行代码中调用对象的名称来执行任务。

最好的函数和模块名称是简短且描述性的。它们允许你浏览程序的主例程并了解正在发生什么，就像阅读摘要一样。一个很好的类比是本书的目录。尽管许多细节隐藏在实际章节中，但标题和子标题让你很好地了解每章的内容。

在前面的章节中，你导入了像 `math` 和 `os` 这样的模块，并使用了像 `print()` 和 `input()` 这样的内置函数。它们的代码被抽象到你从未见过的程度。你只需调用一个函数，就会发生一些事情。然而，有时预构建的解决方案要么不可用，要么不够用，你需要自己创建函数。

通过编写自己的函数来重用代码单元，你可以创建更易读、组织更好且冗余更少的程序。在本章中，你将编写自定义函数和模块，并熟悉额外的内置函数和第三方模块，这些工具旨在让你的生活更轻松。

#### 定义函数

要在 Python 中编写函数，你需要使用 `def` 关键字，后跟函数名、圆括号和冒号来定义它。一如既往，冒号之后的代码必须缩进，缩进的行代表可执行代码。以下是 Spyder IDE 中 IPython 控制台的一个示例：

```
In [1]: def warning():
   ...:     print("WARNING: Converting units from metric to Imperial!")
```

> **注意**

在控制台中，你可以通过按两次 ENTER 键或使用 SHIFT-ENTER 来完成一个函数。在编辑器中，当你返回到与 `def` 关键字相同的缩进级别时，函数的代码块就结束了。

现在你已经将一条警告消息封装在 `warning()` 函数中。要再次使用该消息，你只需*调用*该函数，输入其名称和圆括号即可。这省去了你一遍又一遍输入完整消息的麻烦：

```
In [2]: warning()
WARNING: Converting units from metric to Imperial!
```

在函数名中，圆括号 `()`，有时被称为*调用运算符*，让 Python 知道一个对象可以被*调用*，这是一种花哨的说法，意思是“执行这个命令”。

像 Python 中的其他一切一样，函数也是对象。它们属于 `function` 数据类型：

```
In [3]: type(warning)
Out[3]: function
```

你可以将函数赋值给变量，在其他函数中使用它们，在其他函数中定义它们，将它们作为值从其他函数中返回，并将它们存储在数据结构中（例如，作为列表中的一个元素）。

根据 Python 的 PEP 8 风格指南 (https://pep8.org/)，你应该在顶层函数（在缩进级别 0 定义的函数）周围留两个空行。在函数内部，你应该（谨慎地）使用空行来表示逻辑部分。

#### 使用参数和实参

你可以向函数提交或*传递*输入；对输入执行一些操作；然后输出或*返回*结果。为此，你在圆括号内使用参数和实参，并用逗号分隔它们。

*参数*是一种特殊的变量，由函数定义，在函数被调用时接收一个值。它们指的是作为输入提供的数据片段，而不是数据本身。例如，以下代码定义了一个函数，当传入质量和加速度参数时，使用著名的方程 *F=MA* 计算力值：

```
In [4]: def calc_force(mass, acceleration):
   ...:     return mass * acceleration
```

*实参*是在调用函数时输入的实际数据值。例如，你可以使用这些实参调用 `calc_force()` 函数：

```
In [5]: calc_force(15000, 9.78033)
Out[5]: 146704.94999999998
```

图 11-1 标识了 `calc_force()` 函数定义中的参数以及调用时传递给它的实参。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_373_0.png)

像 `calc_force()` 这样返回值的函数被称为*有返回值*函数。执行操作但不返回值的函数被称为*无返回值*函数。上一节中的 `warning()` 函数就是无返回值函数的一个例子。

对于有返回值函数，`return` 语句会导致执行退出函数，并在调用该函数的指令之后的代码点恢复执行，该点被称为其*返回地址*。列在 `return` 关键字*之后*且在同一行的值会传递回调用该函数的代码。对于 `calc_force()` 函数，这将是第 `out[5]` 行中的值。

`return` 关键字总是结束一个函数，并阻止执行函数内的任何后续代码。

> **注意**

*从技术上讲，所有函数都需要计算出一个返回值。无返回值函数通过自动返回 Python 的空值 `None` 来满足这一要求，`None` 属于 `NoneType` 数据类型。*

##### 位置参数和关键字参数

函数实参可以是两种类型：*位置*和*关键字*。位置参数必须按照函数定义中参数的顺序正确输入。如图 11-1 所示，`calc_force()` 函数使用位置参数，因此提交的第一个参数对应于质量，第二个对应于加速度。

关键字（或*命名*）参数在提交的值之前包含一个关键字和一个等号。这些用于增加清晰度并使函数的意图明确。以下是使用关键字调用 `calc_force()` 函数的方法：

```
In [6]: calc_force(mass=15000, acceleration=9.78)
Out[6]: 146700.0
```

> **注意**

*根据 Python 风格指南，关键字参数中的等号周围不应使用空格。*

关键字参数的另一个优点是你不需要记住参数定义的顺序。在这里，我们以相反的顺序输入参数：

```
In [7]: calc_force(acceleration=9.78, mass=15000)
Out[7]: 146700.0
```

你可以在调用函数时同时输入位置参数和关键字参数。但是，在使用关键字参数之后，你不能在同一次函数调用中再使用位置参数。因此，这段代码可以工作：

```
In [8]: calc_force(15000, acceleration=9.78)
Out[8]: 146700.0
```

但这段代码会失败：

```
In [9]: calc_force(mass=15000, 9.78)
File "C:\Users\hanna\AppData\Local\Temp\ipykernel_3212/3649549750.py", line 1
calc_force(mass=15000, 9.78)
    ^
SyntaxError: positional argument follows keyword argument
```

你可以通过在定义函数时将星号 (*) 作为第一个参数来强制使用关键字参数：

```
In [10]: def calc_force(*, mass, acceleration):
   ...:     return(mass * acceleration)
```

现在，如果你尝试使用位置参数，Python 将引发异常并通知你位置参数不被接受：

```
In [11]: calc_force(15000, 9.78)
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_3212/2133932729.py", line 1, in <module>
    calc_force(15000, 9.78)
TypeError: calc_force() takes 0 positional arguments but 2 were given
```

##### 使用默认值

你可以为一个或多个参数指定默认值。这让你可以在参数通常使用特定值时简化函数调用。它还可以在用户不确定输入什么时引导用户使用可接受的值。
默认参数应放在任何非默认参数*之后*。这是一个函数的示例，如果用户按 ENTER 键而没有响应提示问题，则使用默认值：

```
In [12]: def default_input(prompt, default=None):
    ...:     prompt = f'{prompt} [{default}]:'
    ...:     response = input(prompt)
    ...:     if not response and default:
    ...:         return default
    ...:     else:
    ...:         return response
```

此函数接受一个提示和一个默认值作为参数。提示和默认值将在调用函数时指定，程序将在方括号中显示默认值 ❶。`response` 变量保存用户的输入。如果用户没有输入任何内容且存在默认值，则返回默认值 ❷。否则，返回用户的响应。

让我们使用此函数获取用户的出生国家。对于目前在美国的用户，我们将默认值设置为 "USA"，这样他们只需按 ENTER 键，而无需输入国家名称。请注意，此默认值如何让你在多种选择可能时（例如 "America"、"United States"、"United States of America"、"US" 等）*控制*响应：

```
In [13]: birth_country = default_input('Enter your country of birth:', 'USA')
Enter your country of birth: [USA]:

In [14]: birth_country
Out[14]: 'USA'
```

用户可以通过输入响应来覆盖默认值：

```
In [15]: birth_country = default_input('Enter your country of birth:', 'USA')
Enter your country of birth: [USA]: Scotland

In [16]: birth_country
Out[16]: 'Scotland'
```

在大多数情况下，你会希望避免在 Python 中使用可变对象（如字典、集合或列表）作为默认参数值。这是因为默认可变对象仅在函数*定义*时初始化*一次*，而不是在每次函数*调用*时初始化。这可能会产生意外的输出。以下是一个示例：

```
In [17]: def dog_breeds(new, current=['bulldog', 'dachshund']):
    ...:     current.append(new)
    ...:     return current

In [18]: my_dogs = dog_breeds('pomeranian')

In [19]: my_dogs
Out[19]: ['bulldog', 'dachshund', 'pomeranian']
```

##### 返回值

当函数返回一个值时，你可以使用赋值语句将结果存储在变量中。例如，以下代码将运行 `calc_force()` 函数返回的值存储在名为 `force` 的变量中：

```
In [23]: force = calc_force(15000, 9.78033)

In [24]: force
Out[24]: 146704.94999999998
```

你甚至可以返回多个值，用逗号分隔。你需要一个变量来保存每个值，就像这个例子一样，函数接受一个数字作为参数，并返回该数字的平方和立方：

```
In [25]: def square_and_cube(a_number):
    ...:     return a_number**2, a_number**3

In [26]: squared, cubed = square_and_cube(2)

In [27]: squared, cubed
Out[27]: (4, 8)
```

最后，函数可以包含多个 `return` 语句。每个语句在给定条件下执行，一旦其中一个执行，函数就会结束。在控制台中试试这个：

```
In [28]: def goldilocks(a_number):
    ...:     num = int(a_number)
    ...:     if num > 42:
    ...:         return "too high"
    ...:     elif num < 42:
    ...:         return "too low"
    ...:     else:
    ...:         return "just right!"

In [29]: goldilocks(43)
Out[29]: 'too high'

In [30]: goldilocks(41)
Out[30]: 'too low'

In [31]: goldilocks(42)
Out[31]: 'just right!'
```

在这个例子中，`goldilocks()` 函数接受一个数字作为参数，将其转换为整数，然后与 42 进行比较。三种可能的结果（大于、小于或等于）中的每一种都有自己的 `return` 语句。

#### 命名函数

命名函数的指南与命名变量的指南相同（参见第 206 页的“命名变量”）。你可以使用字母、下划线和数字，只要第一个字符不是数字。所有字符都应该是小写的，并且你应该用下划线分隔单词。你需要避免使用保留关键字和内置函数的名称。

因为函数执行一个动作，一个好的命名策略是包含一个描述该动作的动词和一个名词。一些例子是 `reset_password()`、`register_image()` 和 `plot_light_curve()`。

有关命名和定义函数的更多信息，请访问文档 https://docs.python.org/3/tutorial/controlflow.xhtml#defining-functions/。

#### 内置函数

Python 附带了多个内置函数，使你的编码生活更轻松。你已经使用过其中许多，包括 `print()`、`len()`、`type()`、`list()`、`input()`、`round()` 等等。

表 11-1 列出了一些更常用的内置函数。要查看完整列表以及每个函数的详细描述，请访问 https://docs.python.org/3/library/functions.xhtml。

表 11-1：常用内置函数

| 函数 | 描述 |
| :--- | :--- |
| `abs()` | 返回一个数字的绝对值。 |
| `all()` | 如果可迭代对象的所有元素都为真，或者可迭代对象为空，则返回 `True`。 |
| `any()` | 如果可迭代对象的任何元素为真，则返回 `True`，如果可迭代对象为空，则返回 `False`。 |
| `chr()` | 返回一个表示输入 Unicode 码位的字符串（chr(97) 返回 'a'）。 |
| `dict()` | 创建一个新的字典对象。 |
| `dir()` | 无参数时，返回当前本地作用域中的名称。如果传递一个对象作为参数，则返回该对象的属性和方法列表。 |
| `enumerate()` | 为可迭代对象的每个项目添加一个计数器，并返回一个枚举对象。 |
| `filter()` | 从可迭代对象中那些函数返回 True 的元素返回一个迭代器。 |
| `float()` | 从数字或字符串构造一个浮点数。 |
| `frozenset()` | 返回一个冻结集对象。 |
| `hash()` | 如果对象有哈希值，则返回该对象的哈希值。 |
| `help()` | 调用内置帮助系统（用于交互式使用）。 |
| `hex()` | 将整数转换为以“0x”为前缀的小写十六进制字符串。 |
| `id()` | 返回对象的标识。 |
| `input()` | 使用提示获取用户输入并将其作为字符串返回。 |
| `int()` | 从数字或字符串构造一个整数。 |
| `isinstance()` | 如果指定对象是指定类型，则返回 True；否则返回 False。 |
| `len()` | 返回序列或集合（如字符串、列表或集合）中的项目数。 |
| `list()` | 创建一个新的列表对象。 |
| `max()` | 返回可迭代对象中的最大项，或两个或多个参数中的最大项。 |
| `min()` | 返回可迭代对象中的最小项，或两个或多个参数中的最小项。 |
| `next()` | 从迭代器中检索下一个项目。 |
| `open()` | 打开一个文件并返回相应的文件对象。 |
| `ord()` | 返回字符的 Unicode 码位（ord('a') 返回 97）。 |
| `pow()` | 返回一个数字的指定次幂。 |
| `print()` | 将指定消息打印到屏幕或其他标准输出设备。 |
| `range()` | 为给定的起始和停止整数生成一个不可变的数字序列。 |
| `repr()` | 返回一个包含对象可打印表示的字符串。 |
| `reversed()` | 返回一个反转的迭代器。 |
| `round()` | 返回一个四舍五入到小数点后 n 位精度的数字。 |
| `set()` | 创建一个新的集合对象。 |
| `sorted()` | 从可迭代对象中的项目返回一个新的排序列表（正向或反向）。 |
| `str()` | 返回对象的字符串版本。 |
| `sum()` | 返回可迭代对象中所有项目的总和。 |
| `tuple()` | 创建一个新的元组对象。 |
| `type()` | 返回对象的类型。 |
| `zip()` | 并行迭代多个可迭代对象，生成包含每个可迭代对象中一个项目的元组。 |

在自己编写代码之前，检查是否存在针对特定任务的内置函数是一个好习惯。

> 测试你的知识

1. 当你调用一个接受输入的函数时，你传递的是：
   a. 参数
   b. 对象
   c. 实参
   d. def 关键字
2. 理想情况下，函数名应同时包含：
   a. 名词和下划线
   b. 动词和下划线
   c. 动词和名词
   d. 数字和下划线
3. 不返回值的函数称为：
   a. 有返回值的函数
   b. 无返回值的函数
   c. 警告函数
   d. 模块
4. 编写一个函数，接受用户的名字，然后返回去掉元音字母的名字。你需要创建一个元音字符串，遍历名字中的字母，并将每个字母与元音字符串的内容进行比较。
5. 编写一个函数，仅使用关键字参数计算动量（质量 * 速度）。

#### 函数与执行流程

与条件语句和循环一样，函数会导致代码分支或跳转。在下面的例子中，我们定义了两个函数，并在第二个函数内部调用第一个函数：

```
In [32]: def success():
   ...:     print("You found the number 3!")

In [33]: def find_3():
   ...:     for i in range(6):
   ...:         if i == 3:
   ...:             success()

In [34]: find_3()
You found the number 3!
```

当你调用 `find_3()` 函数时，执行流程进入该函数。但该函数不是返回一个值——以及控制权——回到主程序，而是调用另一个函数，理论上该函数可以调用在代码中更高位置定义的另一个函数。

这两个函数的定义不需要按顺序排列，可以被其他代码隔开，只要对函数的调用发生在它们的定义*之后*。在 Spyder 主菜单上，点击 **控制台 ▸ 重启内核**，然后输入以下代码，现在先定义 `find()`，再定义 `success()`，中间有一些其他代码：

```
In [35]: def find_3():
   ...:     for i in range(6):
   ...:         if i == 3:
   ...:             success()

In [36]: print("Here's some other code...")
Here's some other code...

In [37]: print("Here's some more code...")
Here's some more code...

In [38]: def success():
   ...:     print("You found the number 3!")

In [39]: find_3()
You found the number 3!
```

如你所见，定义这两个函数的顺序并不重要；重要的是你在它们定义*之后*才调用了 `find_3()`。

#### 使用命名空间和作用域

*命名空间*是名称的集合。在幕后，Python 使用命名空间将名称映射到内存中相应的对象。这使得 Python 能够跟踪当前使用的所有名称，并防止*冲突*，即两个不同的对象共享相同的名称。

不同的、隔离的命名空间，称为*作用域*，可以同时存在于单个程序中。当你在控制台或文本编辑器中开始输入程序时，你处于*全局*作用域，所有对象名称共享同一个命名空间。每次定义一个函数时，你就进入了该函数的*局部*作用域，函数内使用的所有名称共享一个新的命名空间，该命名空间对全局作用域和其他函数的局部作用域都是隐藏的。因此，可以在一个函数中使用与另一个函数中或全局作用域的主程序中相同的对象名称（参见图 11-2）。

##### 使用全局变量

在全局作用域中赋值的任何变量，在全局作用域和局部作用域中都是可见的。为了表明你正在访问一个全局变量（而不是通过参数传递给函数），并使其在函数内完全可用，你必须使用 *global 语句* 将其指定为函数内的 *全局变量*，如下所示：

```
In [45]: x = 42

In [46]: def local_scope():
    ...:     global x
    ...:     x = 5
    ...:     print(x)

In [47]: local_scope()
5

In [48]: print(x)
5
```

通过在 `local_scope()` 函数的定义中添加 `global x` 这一行，你赋予了该函数访问全局作用域中 `x` 变量的权限。现在，当你在函数内更改 `x` 的值时，该更改会反映在全局作用域中，打印 `x` 将返回 5，而不是之前的 42。

> **注意**

*全局空间中的变量可以在函数内部更改，无需使用 global 语句，前提是它们是可变对象。*

由于可以在函数的局部作用域中使用全局变量，因此应避免为局部变量和全局变量使用相同的名称。同样，也应避免在局部作用域中为变量使用相同的名称。尽管不可能在全局范围内或与其他函数共享局部变量，但这可能会引起混淆。为两个不同的事物使用相同的名称很少是个好主意，即使它们永远不会交互。

通常不鼓励使用全局变量，尤其是在大型和复杂的程序中。想象一下，你有数百行代码和数十个函数。其中一个函数由于错误或逻辑故障，将全局变量更改为错误的值。要找到并纠正此问题，你必须搜索 *整个* 程序，而不是专注于单个函数或函数调用。

> **注意**

“不使用全局变量”规则的一个例外是全局常量。在程序顶部附近的全局作用域中为常量赋值是可以的。因为常量不应该改变值，所以它们不应该给你的代码引入复杂性。

##### 使用 main() 函数

除了简短、简单的程序外，将程序的主要代码封装到一个名为 `main()` 的函数中是常见做法。该代码通过执行表达式和语句以及调用函数来运行程序的其余部分。将其从全局作用域中移除，使其更易于查找和管理。

你可以在任何地方定义 `main()` 函数，但通常它位于程序的开头或结尾附近。如果你的代码和函数名非常易读，将 `main()` 放在程序的开头可以很好地概括程序的功能。

这是一个使用 `main()` 函数计算一些统计数据的程序。在 Spyder 文本编辑器中输入以下内容并将其保存为 `main_function_example.py`：

```
from random import uniform

def main():
    data = generate_data()
    print(f"data = {data}")
    calc_mean(data)
    calc_max_value(data)
    calc_min_value(data)

def generate_data():
    samples = []
    for _ in range(10):
        sample = round(uniform(0.0, 50.0), 1)
        samples.append(sample)
    return samples

def calc_mean(data):
    print(f"\nMean = {round(sum(data) / len(data), 1)}")

def calc_max_value(data):
    print(f"Max = {max(data)}")

def calc_min_value(data):
    print(f"Min = {min(data)}")

main()
```

在这段代码中，我们首先从 `random` 模块导入 `uniform()` 方法，以便生成随机浮点值作为数据（在现实生活中，你会加载或输入一些数据到程序中）。接下来，我们定义 `main()` 函数。在这种情况下，该函数所做的只是调用其他函数。注意它读起来就像程序功能的摘要。

下一个函数 `generate_data()` 返回一个包含 10 个随机浮点值的列表，这些值来自均匀分布，并四舍五入到一位小数。要使用 `uniform` 方法，请传递你想要使用的范围的起始值和结束值，在本例中为 0.0 和 50.0 ❶。接下来的三个函数将把这个列表作为输入（一个参数），并分别返回平均值、最大值和最小值。

此时，你只定义了函数。如果你想让程序做点什么，你需要在执行前调用 `main()` 函数。

对于如此简单的代码，你可以省略使用 `main()` 函数，并将其内容移动到全局作用域中，位于被调用函数定义的 *下方*。但随着你的代码变得更长、更复杂，`main()` 函数将帮助你保持代码的整洁和有序，并使其易于查找和审查程序的功能。

#### 高级函数主题

至此，你已经对函数有了足够的了解，可以处理大多数（如果不是全部）编码问题。然而，总有更多东西需要学习。本节将简要介绍递归、函数设计、lambda 函数和生成器。递归是一个特别有挑战性的话题，如果你觉得它有趣或有用，我建议你自己阅读更多相关内容。

##### 递归

*递归* 是一种强大的编程技术，其中一个函数调用自身。虽然递归可以使用更高效的 `for` 和 `while` 循环来实现，但这些循环有时会变得复杂和混乱。

对于困难的问题，递归函数可以提供一种更简单、更可读的代码构建方式。你通常会看到递归用于解决阶乘、查找斐波那契数列中的数字以及使用额外数据（如定期付款）计算贷款的复利。

这是一个名为 `beer()` 的递归函数的简单示例。注意 `elif` 和 `else` 语句中包含了对 `beer()` 函数的调用。

```
In [49]: def beer(bottles):
    ...:     if bottles <= 0:
....:         print("No more bottles of beer on the wall!")
....:     elif bottles == 1:
....:         print(f"{bottles} bottle of beer on the wall!")
....:         beer(bottles - 1)
....:     else:
....:         print(f"{bottles} bottles of beer on the wall!")
....:         beer(bottles - 1)
```

```
In [50]: beer(3)
3 bottles of beer on the wall!
2 bottles of beer on the wall!
1 bottle of beer on the wall!
No more bottles of beer on the wall!
```

这个函数的灵感来自著名的“99 Bottles of Beer”歌曲。它接受一个数字（代表啤酒瓶数）作为参数，然后更新剩余的瓶数并再次调用自身，直到数字变为零。中间的 elif 子句仅用于在只剩一瓶时纠正语法。

if 语句 ❶ 不包含对 beer() 的递归调用，因为这是函数的基本条件，或称基本情况。基本情况是指如果条件满足，将结束函数的条件。

你需要一个基本情况，因为递归，就像 while 循环一样，可能会永远进行下去。要查看示例，请在控制台中输入以下内容：

```
In [51]: def keep_on_keeping_on():
....:     print("Somebody stop me!")
....:     keep_on_keeping_on()

In [52]: keep_on_keeping_on()
```

此示例将引发以下异常：

```
RecursionError: maximum recursion depth exceeded while calling a Python object
```

因为 keep_on_keeping_on() 函数不断调用自身，它创建了无限递归，导致堆栈溢出。当你试图向内存块写入超过其容量的数据时，就会发生此错误。包含一个可达的基本情况本可以阻止这种情况发生，但如果它允许过多的递归调用，则不行。

为了防止无限递归，Python 解释器限制了递归深度；即对函数的递归调用次数，默认值为一个特定值。要查看此值，请在控制台中使用系统模块 (sys)，如下所示：

```
In [53]: import sys
```

虽然你可以通过向 `sys.setrecursionlimit()` 函数传递一个整数来增加这个递归限制，但你需要谨慎操作，因为最高可能的限制取决于平台，而且过高的限制仍然可能导致崩溃。更好的选择是重写你的代码，避免使用递归。

> **注意**
>
> *实际的递归限制通常略低于 `sys.getrecursionlimit()` 返回的值。在我的机器上，尽管限制设置为 3,000，但在 2,967 次调用后就会引发 `RecursionError`。*

##### 设计函数

在编写函数时，有一种观点认为函数“应该只做一件事，且只做一件事”。虽然保持函数简短简单是一个好的指导原则，但在许多情况下，更长、更复杂的函数是更好的选择。

较长的函数可以将相关任务整合在一起，同时减少代码的总行数。因此，在函数中增加一点*局部*复杂性可以降低程序的*全局*复杂性。

不过，在编写函数时，牢记“只做一件事”的指导原则仍然是个好主意。这里有一个涉及嵌入式 `print()` 函数的简单示例：

```python
In [55]: def area_of_square(side_length):
    ...:     area = side_length**2
    ...:     print(f"Area is {area}")
    ...:     return area

In [56]: area_of_square(50)
Area is 2500
Out[56]: 2500
```

如果这个函数在程序中用作中间步骤——也就是说，你只是计算面积以便将其传递给另一个函数——你真的想让它把答案打印到屏幕上吗？不必要的打印会增加程序的运行时间，并可能用不需要的信息使你的屏幕变得杂乱。

另一方面，假设你想获取用户的名字，将其转换为小写，然后按字母顺序排序字母，以便在字典中查找该名字的变位词。为了遵守“只做一件事”的指导原则而将这些任务拆分成多个函数，那就太傻了。

在他的著作 *Beyond the Basic Stuff with Python*（No Starch Press，2021）中，作者 Al Sweigart 建议函数应尽可能短，但不能过短。它们不应超过 200 行代码，理想情况下应少于 30 行。

##### Lambda 函数

还记得你如何使用推导式将 `for` 循环简化为单行代码吗？嗯，lambda 函数让你可以对函数做类似的事情。

*Lambda 函数*是一个一次性的、未命名的函数，由单个语句组成。它们有时被称为*匿名*函数，因为它们是用 `lambda` 关键字定义的，而不是用它们自己的名称。语法如下：

```
lambda parameter_1, parameter_2: expression
```

直接跟在 `lambda` 后面的单词和字符被视为参数。表达式跟在冒号后面，返回是自动的，不需要 `return` 关键字。这里有一个将两个数字相乘的示例：

```python
In [57]: multiply = lambda a, b: a * b

In [58]: multiply(6, 7)
Out[58]: 42
```

Lambda 函数的一个好处是你可以动态创建它们，而不需要变量赋值。只需将函数放在括号中，并将参数（也放在括号中）添加到末尾：

```python
In [59]: (lambda a, b: a * b)(6, 7)
Out[59]: 42
```

Lambda 函数通常与内置的 `filter()` 函数结合使用，以从序列中选择特定元素。Lambda 函数定义了过滤约束，然后 `filter()` 函数将其应用于序列。这里有一个示例，我们从列表中返回所有值小于 10 的数字：

```python
In [60]: numbers = [5, 42, 26, 55, 12, 0, 99]

In [61]: filtered = filter(lambda x: x < 10, numbers)

In [62]: print(list(filtered))
[5, 0]
```

请注意，在打印之前，你需要将 `filtered` 对象类型转换为另一种数据类型，如列表或元组。

Lambda 函数在数据分析中非常有用，当你需要将函数作为参数传递给数据转换函数时。它们还可以让你省去编写完整函数定义的麻烦，同时保持代码的可读性。

##### 生成器

*生成器*是一种特殊的例程，用于控制循环的迭代行为。它让你可以*一次一个值*地生成序列，而不是一次性全部生成。与之相比，常规函数必须在内存中创建整个序列，然后才能返回结果，无论序列的大小如何。

生成器使用*惰性*求值，这意味着它们只在被调用时才计算项目的值，而无需先将所有内容加载到内存中。因此，生成器对象比其他可迭代对象（如列表）占用更少的内存。

当处理大到足以占用系统大部分（如果不是全部）RAM 的序列时，生成器非常有用。当你只需要使用一次序列时，它们也是一个不错的选择。

最熟悉的生成器是内置的 `range()` 函数，你以前用过。使用 `range()` 时，无论你将上限设置为十还是一万亿，对系统内存都没有影响，因为每个数字都是在需要时生成的，然后被丢弃。

生成器函数的定义与常规函数类似，只是它们使用 `yield` 语句代替 `return` 语句。这里有一个示例，它生成序列中每个数字的立方：

```python
In [63]: def cubes(my_range):
    ...:     for i in range(1, my_range + 1):
    ...:         yield i**3
```

`return` 语句*结束*并*退出*函数，而 `yield` 语句*暂停*函数的执行并将值发送回调用者。之后，函数可以从暂停的地方恢复执行。当生成器到达末尾时，它就“空了”，不能再次被调用。

如果你尝试像调用常规函数一样调用生成器函数并传递参数，你可能会对结果感到惊讶：

```python
In [65]: cubes(5)
Out[65]: <generator object cubes at 0x0000017FE06834A0>
```

这里的问题是函数返回了一种称为*生成器对象*的迭代器类型。这个对象不会开始执行其代码，直到你*请求*元素，例如，通过在 `for` 循环中使用它或调用内置的 `next()` 函数。

这里有一个示例，它创建一个生成器对象（`cube_gen`），然后使用 `next()` 从中获取下一个值。在幕后，生成器在每次调用 `next()` 函数后暂停，并在函数再次被调用时恢复。这会持续进行，直到生成器对象耗尽并引发 `StopIteration` 异常：

```python
In [66]: cube_gen = cubes(5)

In [67]: next(cube_gen)
Out[67]: 1

In [68]: next(cube_gen)
Out[68]: 8

In [69]: next(cube_gen)
Out[69]: 27

In [70]: next(cube_gen)
Out[70]: 64

In [71]: next(cube_gen)
Out[71]: 125

In [72]: next(cube_gen)
Traceback (most recent call last):
  File "C:\Users\hanna\AppData\Local\Temp\ipykernel_23936\2492540236.py", line 1, in <module>
    next(cube_gen)
StopIteration
```

此时，生成器对象为空，无法再次使用。如果你尝试用 `for` 循环遍历它，你什么也得不到：

```python
In [73]: for i in cube_gen:
    ...:     print(i)
```

你必须重新创建一个生成器才能再次使用它：

```python
In [75]: cube_gen = cubes(5)

In [76]: for i in cube_gen:
    ...:     print(i)
1
8
27
64
125
```

如果你的生成器使用简单的表达式，你可以使用*生成器表达式*更简洁地定义它。生成器表达式看起来很像列表推导式，但不是用方括号，而是用*圆括号*将包含 `for` 循环的表达式括起来：

```python
In [77]: my_gen = (i for i in range(5))

In [78]: my_gen
Out[78]: <generator object <genexpr> at 0x000001C0DC3280B0>
```

由于其高效性，生成器表达式经常在 `min`、`max` 和 `sum` 等函数中代替列表推导式使用：

```python
In [79]: sum(x**2 for x in range(500))
Out[79]: 41541750
```

最后，你可以使用类型转换将生成器转换为列表或元组。在这个例子中，我们将生成器表达式包装在内置的 `list()` 函数中，将结果转换为列表：

```python
In [80]: my_list = list(range(5))

In [81]: my_list
Out[81]: [0, 1, 2, 3, 4]
```

当你使用一个非常大的序列来生成一个内存占用足够小、可以存储在列表中的较小序列时，你可能会执行此操作。在这里，我们使用内置的 `tuple()` 函数将结果转换为元组：

```python
In [82]: my_tuple = tuple(i**2 for i in my_list)

In [83]: my_tuple
Out[83]: (0, 1, 4, 9, 16)
```

同样，当你需要从较大的输入序列中高效地生成一个相对较小的元组时，可以采取此操作。

> 测试你的知识

6. 生成器函数总是包含哪个关键字？
   a. return
   b. main
   c. yield
   d. range

7. 重写第295页“使用main()函数”中的`generate_data()`函数，使其使用列表推导式而不是for循环。

8. 编写一个lambda表达式，打印列表`[3, 10, 16, 25, 88, 75]`中5的倍数。

9. 判断正误：在代码末尾定义`main()`函数的目的是授予其访问任何先前函数的权限。

10. 要运行一个lambda函数而不将其赋值给变量，你必须将其包含在：
    a. 花括号中
    b. 方括号中
    c. 圆括号中
    d. 根本不需要包含它

#### 模块

模块是文件——通常是用Python编写的——包含相关函数的集合。模块可以嵌入Python程序中，用于执行通用和专门的任务。例如，Python的标准库包括`os`模块，它提供了与操作系统相关的广泛实用功能。它还包括更专业的`math`模块，该模块提供基本的数学函数。

与函数一样，模块让你隐藏不想看到其所有细节的代码。事实上，许多模块以及内置函数甚至不是用Python编写的。例如，标准库中熟悉的`len()`函数是用C语言实现的。以下是其部分源代码：

```
static PyObject *
builtin_len(PyObject *module, PyObject *obj)
/*[clinic end generated code: output=fa7a270d314dfb6c input=bc55598da9e9c9b5]*/
{
    Py_ssize_t res;

    res = PyObject_Size(obj);
    if (res < 0) {
        assert(PyErr_Occurred());
        return NULL;
    }
    return PyLong_FromSsize_t(res);
}
```

想象一下，每次你想获取列表或字符串的长度时，都必须在程序中包含这样的代码！

通过封装，模块将复杂的代码简化为单行函数调用。这反过来又帮助你编写更清晰、更易读的代码。而模块本身让你能够将代码分解成更易于访问和维护的功能组。

模块为你节省时间、精力，甚至金钱，因为大多数第三方模块都是开源的。最重要的是，模块让你能够利用某个领域专家经过实战检验的成果。例如，OpenCV计算机视觉模块让你能够识别人脸、跟踪对象、处理图像等等，即使你对该主题知之甚少。如果第三方版本不可用，你也可以编写自己的模块。

##### 导入模块

除了标准库中的一些模块外，你需要在使用前导入模块。按照惯例，你应该将这些导入放在Python程序的顶部，并在最后一个导入后插入一个空行。因此，你可以将导入视为执行流程的“源头”。

在顶部导入模块可以让你轻松看到正在使用哪些模块。这一点很重要，因为很多时候用户需要在运行程序之前安装模块，他们不想在你的代码中进行“模块寻宝”。

让我们看看使用`random`模块的导入过程，该模块让你可以处理伪随机数。导入此模块最简单的方法是使用`import`关键字后跟模块名称：

```
In [84]: import random
```

现在，要使用`random`模块中的函数，你需要使用点表示法，输入模块名称，后跟一个点，然后是函数名称。以下是一个示例，你使用`choice()`函数从列表中随机选择一个项目：

```
In [85]: planets = ['Mars', 'Venus', 'Jupiter']

In [86]: planet = random.choice(planets)

In [87]: planet
Out[87]: 'Venus'
```

你可以使用逗号分隔的值一次导入多个函数，如下所示：

```
In [88]: from random import choice, randint, shuffle
```

为了节省每次输入`random`的精力并使代码行更短，你可以只导入`choice`，在`import`语句中使用`from`关键字：

```
In [89]: from random import choice

In [90]: planet = choice(planets)

In [91]: planet
Out[91]: 'Mars'
```

这更简洁，但可读性稍差，因为你可能会忘记`choice()`来自哪里（尽管你总是可以向上滚动到顶部查看）。

另一种减少输入的方法是使用模块名称的别名：

```
In [92]: import random as ran

In [93]: planet = ran.choice(planets)

In [94]: planet
Out[94]: 'Jupiter'
```

一般来说，我会避免这样做，除非模块的别名被广泛使用，例如seaborn绘图库的`sns`和pandas数据分析库的`pd`等。

同样，永远不要使用`*`通配符来导入模块中的所有函数，如下所示：

```
In [95]: from random import *
```

这基本上是说，“导入`random`模块中所有可用的函数。”你可能会在文献或其他人的代码中遇到这种情况，但这被认为是不良做法。它将模块中的所有函数和类导入到你的命名空间中。因此，模块中的名称可能与你定义的函数名称或你导入的其他库的函数名称冲突。虽然冲突很少发生，但保持命名空间尽可能整洁是一个好习惯，所以避免使用`import *`。

最后，导入多个模块时，最佳实践是在*单独的行*上导入每个模块。这更具可读性，并让你可以按首选顺序对模块进行分组：Python标准库 → 第三方模块 → 用户定义模块。每组之间应有一个空行，并且最后一个`import`语句后也应有一个空行。

如果你担心多个导入的模块可能使用相同的函数名称或名称，请按名称导入模块——或使用名称的短别名——并通过点表示法调用它们。这样，模块名称将与函数名称清晰关联，避免混淆和冲突。

> **注意**

*Python库是包的集合，包是模块的集合。因此，所有三者的导入方式相同：使用由`import`关键字和要导入的库、包或模块的名称组成的`import`语句。*

##### 检查模块

你可以使用内置的`dir()`函数查看模块中可用的函数。让我们看看用于生成随机数的`random`模块。输出很长，所以我在这里截断了它：

```
In [96]: import random

In [97]: dir(random)
Out[97]:
['BPF',
 --snip--
 'betavariate',
 'choice',
 'choices',
 'expovariate',
 'gammavariate',
 'gauss',
 'getrandbits',
 'getstate',
 'lognormvariate',
 'normalvariate',
 'paretovariate',
 'randint',
 'random',
 'randrange',
 'sample',
 'seed',
 'setstate',
 'shuffle',
 'triangular',
 'uniform',
 'vonmisesvariate',
 'weibullvariate']
```

要查看每个函数的源代码，你可以使用`inspect`模块的`getsource()`方法。让我们看看`random`模块的`choice()`函数，它用于从序列中随机选择一个元素。请注意，这些模块是开源的，并且会进行更新和修订，因此你的输出可能看起来不同：

```
In [98]: import inspect

In [99]: print(inspect.getsource(random.choice))
def choice(self, seq):
    """Choose a random element from a non-empty sequence."""
    try:
        i = self._randbelow(len(seq))
    except ValueError:
        raise IndexError('Cannot choose from an empty sequence') from None
    return seq[i]
```

你可以看到`choice()`只是一个像你之前定义的函数。模块真的没有什么神奇之处。

如果你只想查看模块的文档，请使用`getdoc()`方法：

```
In [100]: print(inspect.getdoc(random.choice))
Choose a random element from a non-empty sequence.
```

如前所述，Python标准库中的内置函数是用C编写的，因此无法通过`inspect`访问。要查看它们的源代码，你需要从https://www.python.org/downloads/source/下载。

除了检查模块的功能外，检查源代码还可以帮助你学习如何编写自己的自定义函数，以扩展或修改现有模块的功能。

##### 编写你自己的模块

一个 Python（.py）文件可以作为一个模块。导入后，它就成为一个特殊的模块对象，其函数可以通过点号表示法来调用。

假设你正在处理一个项目，需要反复求解二次方程并计算球体体积。由于这些方程不属于标准数学模块的一部分，你需要自己实现它们。与其在每个需要执行这些任务的程序中都定义这些函数，不如在一个名为 `mymath` 的可重用模块中定义一次，然后在需要的地方导入它。文件名即用作模块名。

接下来，我们需要确定将模块保存在何处。当导入一个模块时，Python 解释器首先会搜索同名的内置模块。如果未找到内置模块，它接着会在 `sys` 模块的内置 `sys.path` 变量给出的目录列表中搜索该文件名。根据文档，此路径从以下位置初始化：

-   包含输入脚本的目录（或未指定文件时的当前目录）。
-   `PYTHONPATH`（一个目录名列表，语法与 shell 变量 `PATH` 相同）。
-   依赖于安装的默认路径（按照惯例包括一个 `site-packages` 目录，由 `site` 模块处理）。

接下来，我们将使用第一种选项，将你的自定义模块存储在项目目录中。对于初学者和非开发人员（如科学家和工程师）来说，这将是最简单、最直接的方法。但是，该模块将仅对从项目目录运行的脚本可用。要在其他项目中使用该模块，你需要将文件复制到那些目录，或使用前面列表中的其他选项之一。最简单的方法是将路径添加到 `PATH` 变量中，如下所示：

```
In [101]: import sys

In [102]: sys.path.append(r'/path/to/my_module')
```

`mymath` 模块将包含用于求解二次方程和计算球体体积的函数。我将把它保存在我们在第 70 页“在现有目录中创建项目”中创建的 `spyder_proj_w_env` 项目中。如果你不想使用此项目，请随时按照第 4 章的说明创建自己的项目文件夹。

首先，通过 Spyder 的顶部工具栏打开项目，然后点击 **Projects ▸ Open Project ▸ spyder_proj_w_env**。你需要看到 Spyder 的文件资源管理器、文本编辑器和 IPython 控制台，如图 4-4 所示。

现在，在文本编辑器中，输入以下代码：

```
import math

def quad(a, b, c):
    x1 = (-b - (b**2 - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b**2 - 4 * a * c)**0.5) / (2 * a)
    return x1, x2

def sphere_vol(r):
    vol = (4 / 3) * math.pi * r**3
    return round(vol, 2)
```

`quad()` 函数接受二次方程的标准系数 `a`、`b` 和 `c` 作为参数。然后它计算并返回方程的两个解。`sphere_vol()` 函数接受一个半径作为参数，并返回该半径的球体体积，四舍五入到两位小数。

> **注意**

`mymath` 模块导入了内置的 `math` 模块。这没问题，但要小心编写和导入多个相互依赖的模块。这会导致循环依赖，变得混乱并可能引发 `ImportError`。

现在，通过点击顶部工具栏上的 **File ▸ Save as**，将程序保存为 `code` 文件夹中的 `mymath.py`。或者，你也可以将其保存在项目文件夹级别（图 11-3），并且仍然可以从 `code` 文件夹中的脚本访问它。就个人而言，我不喜欢用单个文件弄乱项目文件夹，因此决定将其放在 `code` 中。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_400_0.png)

图 11-3：mymath.py 模块可以保存在 code 文件夹或主项目文件夹中。

如果你好奇 Python 解释器当前在哪个文件夹中工作，可以导入操作系统模块（`os`）并使用其 `getcwd()` 函数返回当前工作目录。以下是控制台中的一个示例：

```
In [103]: import os

In [104]: os.getcwd()
Out[104]: 'C:\Users\hanna\spyder_proj_w_env\code'
```

因为当前目录是 `code` 文件夹，所以你不需要指定路径即可导入或以其他方式访问此文件夹中的其他文件。

现在，让我们在控制台中测试该模块：

```
In [105]: import mymath

In [106]: mymath.quad(2, 5, -3)
Out[106]: (-3.0, 0.5)

In [107]: mymath.sphere_vol(100)
Out[107]: 4188790.2
```

如果你想将 `quad()` 函数的结果赋值给一个变量，请记住二次方程有两个解，因此你需要在赋值语句中使用两个变量：

```
In [108]: soln1, soln2 = mymath.quad(2, 5, -3)

In [109]: soln1, soln2
Out[109]: (-3.0, 0.5)
```

就是这样！现在，`code` 文件夹中的任何程序都可以导入和使用 `mymath` 模块，就像使用内置模块一样。

> **注意**

*如果你尝试导入一个已经导入过的模块，什么也不会发生。因此，如果你更改了一个模块并想重新导入它，最好的做法是重启内核，然后再次导入该模块。事实上，每当 Python 表现异常时，你都应该考虑重启内核。正如你的 IT 支持人员喜欢说的：“你试过重启吗？”*

##### 命名模块

命名模块时，最佳实践是使用小写字符，并用下划线分隔单词。名称最好只有一个单词，因为带下划线的名称可能会与变量名混淆。你还应该避免使用特殊符号，如点（.）和问号（?）。由于 Python 查找模块的方式，这些符号可能会引起问题。例如，像 `my.module.py` 这样的文件名会向 Python 表明 `module.py` 文件应该在名为 `my` 的文件夹中找到。

##### 编写可在独立模式下工作的模块

你在第 307 页“编写自己的模块”中编写的 `mymath.py` 程序只定义了两个函数。它作为模块工作得很好，但作为独立程序并不实用，因为没有调用这些函数。因此，让我们将 `mymath.py` 转换为一个既能在独立模式下运行*又*能作为模块工作的程序。

在 Spyder 中，在文本编辑器中打开 `mymath.py`，并使用顶部工具栏的 **File > Save as** 创建一个副本。将新文件命名为 `mymath2.py`。

现在，在 ❶ 和 ❷ 处添加代码块以定义并调用 `main()` 函数：

```
import math

❶ def main():
    a = 2
    b = 5
    c = -3
    r = 100
    soln1, soln2 = quad(a, b, c)
    vol = sphere_vol(r)
    print(f'solution1 = {soln1}')
    print(f'solution2 = {soln2}')
    print(f'sphere volume = {vol}')

def quad(a, b, c):
    x1 = (-b - (b**2 - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b**2 - 4 * a * c)**0.5) / (2 * a)
    return x1, x2

def sphere_vol(r):
    vol = (4 / 3) * math.pi * r**3
    return round(vol, 2)

if __name__ == '__main__':
    main()
```

在 ❶ 处，你定义了一个 `main()` 函数来运行程序，将变量赋值作为模块函数的参数，调用这两个函数，并打印结果。

为了 Python 能够评估程序是以独立模式运行还是作为导入的模块运行，你需要使用特殊的内置 `__name__` 变量 ❷。如果你直接运行程序，`__name__` 被设置为 `__main__`，并且 `main()` 函数被调用。如果程序被导入，`__name__` 被设置为模块的文件名，`main()` 不会被调用，并且程序不会执行，直到你调用其函数之一，如 `quad()` 或 `sphere_vol()`。

保存程序并使用 F5 或运行工具栏上的“播放”图标运行它。你应该在控制台中看到以下输出：

```
In [110]: runfile('C:/Users/hanna/spyder_proj_w_env/code/mymath2.py', wdir='C:/Users/hanna/spyder_proj_w_env/code')
solution1 = -3.0
solution2 = 0.5
sphere volume = 4188790.2
```

程序运行起来就像你只是将 `main()` 作为最后一行调用了一样。

##### 内置模块

Python 自带多个内置模块。涵盖所有这些模块超出了本书的范围，但表 11-2 列出了一些常用的模块及其简要描述。你已经使用过其中几个，包括 `math`、`random`、`logging` 和 `inspect`。我们将在接下来的章节中介绍其他一些模块。

表 11-2：常用的内置 Python 模块

| 模块 | 描述 |
|---|---|

##### 模块参考

| 模块 | 描述 |
|---|---|
| os | 操作系统任务，如目录和文件的创建、删除、识别当前目录等。 |
| sys | 系统操作和运行时环境任务，如退出程序、获取路径、命令行使用等。 |
| shutil | 用于高级文件操作的Shell工具，如复制、移动、删除目录树等。 |
| inspect | 获取有关活动对象信息的函数，例如模块、类、方法、函数、回溯、帧对象和代码对象。 |
| logging | 用于监控程序执行流程的灵活事件日志系统。 |
| math | 基本数学运算和常数。 |
| random | 实现用于各种分布的伪随机数生成器。 |
| statistics | 用于计算数学统计量的函数，如均值、几何均值、中位数、众数、协方差等。 |
| collections | 提供专门的容器数据类型，作为Python通用内置容器（如字典、列表、集合和元组）的替代方案。有用的工具包括`namedtuple()`、`deque`、`defaultdict`和`Counter`。 |
| itertools | 创建用于高效循环的迭代器。包括用于快速打包、计算笛卡尔积、生成排列和组合、循环等的函数。 |
| datetime | 提供获取和操作日期和时间的工具。 |
| re | 用于处理正则表达式的工具，正则表达式指定了一组匹配的字符串。用于搜索和解析文本数据。 |
| http | 收集了多个用于处理超文本传输协议的模块。 |
| json | 用于处理JSON格式数据的方法。 |
| threading | 用于创建、控制和管理线程（最小的程序指令序列），允许程序的不同部分并发运行以提高速度和简化操作。 |
| multiprocessing | 允许在给定机器上高效使用多个处理器。 |

了解内置模块是个好主意，这样你就不会发现自己在重复造轮子，重复已有的模块。你可以在 https://docs.python.org/3/tutorial/modules.xhtml 找到官方文档。但不要认为你需要记住这些模块或它们的内容。只需简单地在线搜索特定任务，通常就能找到相关模块的信息以及完成该任务的实际代码示例。

### 测试你的知识

- 11. 编写一个函数，使用公式 $F = (G * mass1 * mass2) / radius^2$ 计算引力，其中 $G$ 是引力常数（$6.67 \times 10^{-11} \text{ N-m}^2/\text{kg}^2$）。将 $G$ 视为一个*全局*常量。
- 12. 导入 `math` 模块并列出它包含的所有函数。
- 13. 导入模块中*所有*可用函数的首选方式是使用：
    a. `from module import *`
    b. `import module`
    c. `import module as *`
    d. `from module import func1, func2, func3...`
- 14. 当你导入一个模块时，Python首先搜索：
    a. 当前工作目录中具有该名称的模块
    b. *PYTHONPATH*中具有该名称的模块
    c. site-packages目录中具有该名称的模块
    d. 具有该名称的内置模块
- 15. 编写一个函数，该函数接受全局作用域中的一个变量作为参数。然后，重写该函数以使用相同的变量作为全局变量。

### 总结

函数是可调用的代码集合，允许你将程序组织成模块化的逻辑组。如果你发现自己在重复代码，你应该停下来编写一个函数。

递归意味着“往回运行”，递归函数会一遍又一遍地调用自身。递归函数用于解决可以分解为相同类型较小问题的复杂问题，这些问题使用循环实现会很困难。

Lambda函数是一次性的、未命名的函数，由单个语句组成。对于简单任务，它们可以省去你定义完整命名函数的麻烦。

生成器是一个返回可迭代对象的函数，该对象只能迭代一次。生成器不会一次性计算所有值，而是等待被请求，然后*逐个*产生其值。因此，生成器占用的内存很少，这使得它们对于只需要使用一次的大型数据集非常有用。

模块是一个包含相关函数集合的Python文件。模块必须导入到其他Python文件中才能使用。模块让你能够利用他人的专业知识和成果，同时保持代码整洁有序。你也可以为自己的项目编写自定义模块。

# 12
## 文件和文件夹

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_406_0.png)

文件让你能够以持久和可共享的方式存储数据。没有它们，几乎不可能做任何真正的工作。Python提供了许多用于处理文件、文件夹和目录路径的模块和方法。这些模块和方法让你能够读写文本文件；在退出程序后保留复杂数据；创建、移动和删除文件夹；以及执行其他系统级任务。

在本章中，我们将使用内置的操作系统（`os`）、路径库（`pathlib`）和shell工具（`shutil`）模块来处理文件、文件夹和目录路径。然后，我们将使用内置函数来打开、读取、写入和关闭文本文件，并使用内置的`pickle`、`shelve`和`json`模块来保留和存储更复杂的数据类型，如Python列表和字典。最后，我们将探讨在打开文件时处理异常的方法。

#### 创建新的Spyder项目

让我们创建一个新的Spyder项目，用于本章。如果你需要复习Spyder项目，请参阅第68页的“使用项目文件和文件夹”。

首先，启动Spyder（从开始菜单或Anaconda Navigator），然后在顶部工具栏中，点击**项目 ▸ 新建项目**。在打开的“创建新项目”对话框（图12-1）中，确保“位置”框包含你的主目录，将“项目名称”设置为**file_play**，然后点击**创建**按钮。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_407_0.png)

图12-1：Spyder创建新项目对话框

现在你应该能在Spyder的文件资源管理器窗格中看到这个新文件夹。

#### 处理目录路径

在处理文件和文件夹（也称为*目录*）之前，你需要知道如何找到它们以及将它们保存在哪里。为此，你需要一个地址，也就是*目录路径*。

目录路径是用于唯一标识目录结构中某个位置的字符串。路径以根目录开头，在Windows中用字母（如*C:\*）指定，在基于Unix的系统中用正斜杠（/）指定。Windows中的其他驱动器被分配与*C*不同的字母，macOS中的驱动器放在*/volume*下，Unix中的驱动器放在*/mnt*（表示“挂载”）下。

路径名在不同操作系统上看起来不同。Windows使用反斜杠（\）分隔文件夹，而macOS和Unix系统使用正斜杠（/）。Unix中的文件夹和文件名也区分大小写。

这些操作系统之间的差异可能会在你尝试编写可在任何系统上运行的代码时带来问题。如果你在Windows中编写程序并使用反斜杠输入路径名，其他平台将无法识别这些路径。幸运的是，Python提供了标准库模块，如`os`和`pathlib`，来帮助你处理这个问题。

##### 操作系统模块

操作系统（`os`）模块被描述为“系统相关杂物的抽屉”。表12-1总结了该模块中一些最常用的方法。有关方法的完整列表及其使用详情，请访问文档 https://docs.python.org/3/library/os.xhtml。

表12-1：有用的os模块方法

| 方法 | 描述 |
|---|---|
| os.getcwd() | 返回当前工作目录（cwd）的位置 |
| os.chdir() | 将cwd更改为指定路径 |
| os.getsize() | 返回文件的大小（以字节为单位） |
| os.listdir() | 返回指定目录内的文件和文件夹列表（默认为cwd） |
| os.mkdir() | 根据指定路径创建新目录 |
| os.makedirs() | 根据指定路径创建多个嵌套目录 |
| os.rename() | 重命名指定的文件或目录 |
| os.rmdir() | 删除空目录 |
| os.walk() | 生成目录树中的文件名 |
| os.path.join() | 连接路径组件并返回包含连接路径的字符串 |
| os.path.split() | 将路径名拆分为头部和尾部（尾部=最后一个路径名组件） |
| os.path.abspath() | 返回指定路径的规范化绝对版本 |
| os.path.normpath() | 为当前使用的系统更正路径分隔符 |
| os.path.isdir() | 检查指定路径是否对应于现有目录 |
| os.path.isfile() | 检查指定路径是否对应于现有文件 |
| os.path.isabs() | 检查指定路径是否为绝对路径 |
| os.path.exists() | 检查指定路径是否存在 |

这些os方法中有几个对于发现你不知道的路径名很有帮助。例如，要确定你当前工作目录的名称（称为当前工作目录，或cwd），请导入os模块并在控制台中输入以下内容：

```
In [1]: import os

In [2]: os.getcwd()
Out[2]: 'C:\Users\hanna\file_play'
```

在这个示例中，你使用了 `os.getcwd()` 方法来获取当前工作目录的路径（你的路径会有所不同）。这是一个 Windows 示例，因此目录名之间用反斜杠分隔，并且由于这是一个字符串，反斜杠必须用另一个反斜杠进行转义（关于转义序列的复习，请参见第 190 页的“转义序列”）。`os.getcwd()` 方法会为你插入这些反斜杠，但如果你尝试在另一个操作系统中使用此路径，它们会导致问题。

当前工作目录在进程（程序的运行实例）启动时被分配给该*进程*。对于 Python 程序，当前工作目录始终是包含正在运行的程序的文件夹。

你可以使用 `os.chdir()` 从当前工作目录移动到另一个目录，如下所示：

```
In [3]: os.chdir('C:\Users\hanna')

In [4]: os.getcwd()
Out[4]: 'C:\Users\hanna'
```

如你所见，这个新目录成为了当前工作目录。
如果你在 Windows 中工作，并且不想输入双反斜杠，可以在路径名参数字符串前输入一个 `r` 将其转换为原始字符串：

```
In [5]: os.chdir(r'C:\Users\hanna')

In [6]: os.getcwd()
Out[6]: 'C:\Users\hanna'
```

为了使你的程序兼容所有操作系统，请使用 `os.path.join()` 方法，并将文件夹名和文件名作为单独的字符串传递，不带分隔符字符。`os.path` 方法会识别你正在使用的系统并返回适当的分隔符。这允许对文件和文件夹名称进行与平台无关的操作。以下是一个示例：

```
In [13]: path = '/Users/'

In [14]: path2 = os.path.join(path, 'hanna', 'file_play')

In [15]: path2
Out[15]: '/Users/hanna\file_play'

In [16]: os.chdir(path2)

In [17]: os.getcwd()
Out[17]: 'C:\Users\hanna\file_play'
```

在这个代码片段中，你将一个路径名作为字符串赋给了 `path` 变量。注意你如何在 Windows 中安全地使用正斜杠。接下来，你使用 `os.path.join()` 方法创建了一个新的路径变量（path2）。尽管第 `Out[15]` 行的输出看起来很乱，但 `os.path.join()` 方法知道你正在使用的操作系统，并根据需要更正分隔符（第 `In[16]` 行 – `Out[17]` 行）。

你也可以使用 `os.path.normpath()` 将带有错误分隔符的现有路径*规范化*为当前系统使用的格式。以下是一个将 Unix 正斜杠更改为 Windows 反斜杠的示例：

```
In [18]: path = 'C//Users//hanna'

In [19]: os.path.normpath(path)
Out[19]: 'C:\Users\hanna'
```

##### 绝对路径与相对路径

从驱动器到当前文件或文件夹的完整目录路径称为*绝对路径*。你可以使用称为*相对路径*的快捷方式来简化目录操作。

相对路径是从当前工作目录的角度进行解释的。绝对路径以正斜杠或驱动器标签开头，而相对路径则不是。在以下代码片段中，你可以更改目录而无需输入绝对路径，因为 Python 知道当前工作目录内的文件夹：

```
In [20]: import os

In [21]: os.getcwd()
Out[21]: 'C:\Users\hanna'

In [22]: os.chdir('file_play')

In [23]: os.getcwd()
Out[23]: 'C:\Users\hanna\file_play'
```

在幕后，相对路径与指向当前工作目录的路径连接，形成第 `Out[23]` 行所示的完整绝对路径。

在 Windows、macOS 和 Linux 中，你可以使用点（.）和点点（..）来标识文件夹并节省一些输入。例如，在 Windows 中，`.` 指的是当前工作目录，`..` 指的是包含当前工作目录的父目录。你也可以使用点来获取当前工作目录的绝对路径：

```
In [24]: os.path.abspath('.')
Out[24]: 'C:\Users\hanna\file_play'
```

如果你需要访问的文件、文件夹或用户定义模块与你的代码存储在同一文件夹中，你只需在代码中引用该项的名称，而无需路径或“点”快捷方式。以下是一个示例，我们在 `file_play` 文件夹内创建多个嵌套文件夹。因为 `file_play` 是当前工作目录，并且这些文件夹将存在于其中，所以无需包含文件路径：

```
In [25]: os.makedirs(r'test1/test2/test3')
```

在这个示例中，`os.makedirs()` 方法使用原始字符串创建了三个嵌套文件夹（`test1`、`test2` 和 `test3`）。你现在应该在 Spyder 项目的文件资源管理器窗格中看到三个文件夹（图 12-2）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_411_0.png)

图 12-2：Spyder 项目中的三个新文件夹

##### pathlib 模块

`os` 模块被广泛使用，你应该熟悉其方法和语法。但它将路径视为字符串，这可能很繁琐，并且需要你使用来自标准库各处的功能（仅收集和移动文件之间的目录就需要三个模块）。

一个替代方案是使用更小、更专注的 `pathlib` 模块。该模块将路径视为对象而不是字符串，并将必要的路径功能集中在一个地方。它还与操作系统无关，使其对于编写跨平台程序非常有用。

该模块的 `Path` 和 `PurePath` 类不仅可以帮助你处理目录路径，还复制了 `os` 模块中用于以下任务的有用方法：

- 获取当前工作目录：`Path.cwd()`
- 创建目录：`Path.mkdir()`
- 重命名目录：`Path.rename()`
- 删除目录：`Path.rmdir()`

> **注意**

pathlib 中的路径类分为纯路径和具体路径。PurePath 对象的行为类似于字符串，并提供路径处理操作，例如编辑路径、连接路径、查找父路径等，但它们不访问文件系统。具体路径继承自 PurePath，并提供纯路径操作以及对路径对象进行系统调用的新方法。具体路径允许你访问文件系统以搜索目录、删除目录、写入文件等。

表 12-2 总结了 pathlib 模块提供的一些更有用的方法。完整列表请访问文档 https://docs.python.org/3/library/pathlib.xhtml。该文档还包括各种 os 方法与其对应的 Path 和 PurePath 等效项的完整映射。

**表 12-2：** 用于处理路径的有用 Path 和 PurePath 方法

| 方法 | 描述 |
|---|---|
| `Path.cwd()` | 返回当前工作目录的路径对象 |
| `Path.exists()` | 返回布尔值，指示路径是否指向现有文件或文件夹 |
| `Path.home()` | 返回表示用户主目录的路径对象 |
| `PurePath.is_absolute()` | 返回布尔值，指示路径是否为绝对路径 |
| `Path.is_dir()` | 如果给定路径指向目录（或符号链接），则返回 True |
| `Path.iterdir()` | 生成给定目录的内容 |
| `PurePath.joinpath()` | 将给定路径依次与其他每个参数组合 |
| `Path.mkdir()` | 在给定路径创建一个新目录 |
| `Path.readlink()` | 返回给定符号链接的路径 |
| `Path.resolve()` | 使路径绝对化，解析任何符号链接；返回新路径 |
| `Path.rmdir()` | 删除一个空目录 |
| `Path.unlink()` | 删除一个文件或符号链接 |

以下是如何使用 `Path` 创建路径变量。首先从模块中导入该类，如下所示：

```
In [26]: from pathlib import Path

In [27]: a_path = Path('folder1', 'folder2', 'file1.txt')

In [28]: a_path
Out[28]: WindowsPath('folder1/folder2/file1.txt')
```

请注意，`Path` 返回了一个 `WindowsPath` 对象。如果你使用的是 macOS 或 Linux，你应该会看到一个 `PosixPath` 对象。还要注意，尽管 `WindowsPath` 对象显示时使用正斜杠，但在幕后它使用的是正确的 Windows 反斜杠：

```
In [29]: print(a_path)
folder1\folder2\file1.txt
```

`Path` 包含可以使你的代码更具可读性和编写更方便的方法。假设你想将一个路径附加到你的主目录。你不必输入完整路径，只需使用 `home()` 方法即可获取路径：

```
In [30]: home = Path.home()

In [31]: another_path = Path(home, 'folder1', 'folder2', 'file1.txt')

In [32]: print(another_path)
C:\Users\hanna\folder1\folder2\file1.txt
```

或者，你可以在一行中完成所有这些操作，并使用正斜杠而不是逗号来分隔路径组件：

```
In [33]: another_path = Path.home() / 'folder1' / 'folder2' / 'file1.txt'

In [34]: another_path
Out[34]: WindowsPath('C:/Users/hanna/folder1/folder2/file1.txt')
```

如果你使用的是 Windows，不要担心那些正斜杠。如前所述，路径对象知道正在使用的平台，并将返回该系统的正确格式。

每个 `Path` 对象都包含用于处理文件和文件夹的便捷属性。这些属性允许你获取诸如路径的 `stem` 或文件的 `name` 或扩展名（suffix）等信息。例如，`parent` 属性返回给定文件路径的最直接祖先。在以下示例中，我们获取了 `another_path` 变量中文本文件*之前*的路径：

```
In [35]: print(another_path.parent)
C:\Users\hanna\folder1\folder2
```

你可以多次访问此属性，以遍历给定文件的祖先树，如下所示：

```
In [36]: print(another_path.parent.parent.parent)
C:\Users\hanna
```

如前所述，pathlib 为你提供了基本的文件系统操作，如移动、重命名和删除文件与文件夹。这些方法在执行前不会发出警告或等待确认，因此使用时需要格外小心。否则，你可能会轻易删除或覆盖想要保留的数据。

##### Shell 工具模块

内置的 shell 工具模块（`shutil`）提供了用于处理文件和文件夹的高级函数，例如复制、移动和删除。表 12-3 总结了一些最常用的方法。有关所有可用方法的列表及其详细使用说明，请访问文档 https://docs.python.org/3/library/shutil.xhtml。

表 12-3：实用的 shutil 模块方法

| 方法 | 描述 |
|---|---|
| `copy()` | 复制文件（如果包含路径，将复制到新目录） |
| `copy2()` | 与 `copy()` 相同，但保留源文件的所有元数据 |
| `copytree()` | 递归地将整个目录树（以源目录为根）复制到新的目标目录，并返回目标目录路径 |
| `disk_usage()` | 返回文件系统的磁盘使用统计信息，作为包含 `total`、`used` 和 `free` 属性（以字节为单位）的命名元组 |
| `move()` | 将文件或目录移动到另一个位置，并返回目标路径 |
| `rmtree()` | 删除整个目录树（非常危险） |
| `make_archive()` | 创建归档文件（zip 或 tar）并返回其名称 |

下面是一个示例，我使用点号表示绝对路径来获取系统当前的磁盘使用情况：

```
In [37]: import shutil
In [38]: gb = 10**9
In [39]: total, used, free = shutil.disk_usage('.')
In [40]: print(f"Total memory (GB): {total / gb:.2f}")
Total memory (GB): 238.06
In [41]: print(f"Used memory (GB): {used / gb:.2f}")
Used memory (GB): 146.85
In [42]: print(f"Free memory (GB): {free / gb:.2f}")
Free memory (GB): 91.22
```

在下一个示例中，我们将 *test2* 文件夹移动到 *file_play* 文件夹下的新位置。为此，我们将当前路径（当前工作目录用点文件夹表示）和目标路径传递给 `move()` 方法（注意路径是为 Windows 配置的）：

```
In [43]: shutil.move('.\test1\test2', '.\')
Out[43]: '.\test2'
```

你应该能在 Spyder 的文件资源管理器中看到此更新（比较图 12-2 和图 12-3）。子文件夹会随父文件夹一起移动，因此 *test3* 文件夹仍位于 *test2* 下方。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_415_0.png)

图 12-3：test2 文件夹已移动到 file_play 文件夹下方

> **注意**

*使用 shutil 方法时务必小心；不会提供任何警告，可能导致意外行为。`rmtree()` 方法尤其危险，因为它会永久删除文件夹及其内容。你可能会清除系统的大部分内容，丢失与 Python 项目无关的重要文档，甚至损坏你的计算机！*

现在你已经对使用 Python 操作文件和文件夹有了感觉，是时候开始编写和读取文件了。我们将从简单的文本文件开始，然后转向更复杂的数据结构。

### 测试你的知识

1. '.' 文件夹代表：
   a. 当前工作目录
   b. 当前工作目录的父目录
   c. 绝对路径
   d. 当前工作目录的子目录
2. 使用哪个方法时应特别小心？
   a. `shutil.move()`
   b. `shutil.copytree()`
   c. `Path.resolve()`
   d. `shutil.rmtree()`
3. 判断正误：相对目录路径是相对于根目录的。
4. 你可以使用 `os.path.join()` 方法来：
   a. 将目录路径作为对象而非字符串返回
   b. 将目录路径作为列表而非字符串返回
   c. 返回适合你操作系统的正确路径分隔符
   d. 更正你操作系统中现有的路径分隔符
5. pathlib 模块将路径视为 __________。

#### 处理文本文件

纯文本文件由使用某种标准（如 ASCII）编码的人类可读字符组成，除了空格、制表符和换行符外，没有其他格式信息。纯文本文件的一些示例包括文本文件（.txt）、Python 文件（.py）和逗号分隔值文件（.csv）。纯文本文件是跨平台的。你可以使用 Windows 的记事本和 macOS 的 TextEdit 应用程序打开并读取它们。

Python 的标准库包含用于读写文本文件的内置函数。pathlib 模块也包含用于处理文本文件的方法。在接下来的章节中，我们将首先使用内置函数，然后看看 pathlib 的替代方案。

##### 读取文本文件

使用 Python，你可以通过多种方式从文本文件中读取字符串。例如，你可以读取单个字符、整行、整个文件等等。为了演示，请打开系统的文本编辑器并输入以下内容。确保在前两行后按回车键：

```
This is the first line.
This is the second line.
This is the third line.
```

将文件保存在 *file_play* 文件夹中，命名为 *lines.txt*。

> **注意**

你可以在 Spyder 文件资源管理器中双击文本文件来编辑和查看其内容。你也可以使用顶部工具栏的 File ▶ New file 生成文本文件。使用“另存为”命令选择 .txt 扩展名。

现在，在控制台中输入以下内容以打开、读取和关闭文件：

```
In [44]: f = open('lines.txt', 'r')
In [45]: f
Out[45]: <_io.TextIOWrapper name='lines.txt' mode='r' encoding='cp1252'>
```

在第一行中，我们使用了内置的 `open()` 函数来打开文件，并将其内容分配给变量 `f`（“file”的缩写）。`open()` 函数接受两个参数。第一个是文本文件的名称。因为此文件在当前工作目录中，所以你不需要包含路径。对于不在当前工作目录中的文件，你需要传递绝对路径或相对路径。

第二个参数是*访问模式*，它设置了在打开的文件中可能执行的操作类型，例如读取、写入、追加等。`'r'` 告诉 Python 你想以*只读*方式打开文件。这可以保护文件免受修改。虽然只读是默认模式，但显式包含 `'r'` 参数可以使你的意图更清晰。表 12-4 包含一些 Python 中常见的文件访问模式。

**表 12-4：** 部分文本文件访问模式

| 模式 | 描述 |
| :--- | :--- |
| 'r' | 从文本文件读取。如果文件不存在，则引发异常。 |
| 'w' | 写入文本文件。创建新文件，否则覆盖现有文件。 |
| 'x' | 写入文本文件，但如果文件已存在则返回错误。 |
| 'a' | 追加到文本文件。如果文件不存在则创建新文件。 |
| 'r+' | 允许读写模式。 |
| 'b' | 添加到二进制文件的模式（例如 'rb'）。 |

`open()` 函数返回了一个类型为 `_io.TextIOWrapper` 的文件对象。这是一种类似于列表或元组的对象类型。

现在，让我们看看一些用于读取文件的文件对象方法（表 12-5）。这些方法通过点表示法在文件对象上调用。

表 12-5：部分文件对象方法和属性

| 方法 | 描述 |
| :--- | :--- |
| `close()` | 关闭文件。 |
| `closed` | 属性，如果文件已关闭则返回 True。 |
| `read()` | 从文件中读取指定数量的字符并返回一个字符串。 |
| `readline()` | 从文件中读取指定数量的字符并返回一个字符串。默认情况下，返回从当前位置到行尾的所有字符。 |
| `readlines()` | 读取文件中的所有行，并将它们作为列表中的项返回。 |
| `seek()` | 将文件指针的位置更改为文件中的特定位置。 |
| `tell()` | 返回文件读/写指针在文件中的当前位置。 |
| `write()` | 将指定的字符串写入文件。 |
| `writelines()` | 将指定列表中的字符串写入文件。 |

最重要的方法之一是 `close()`。在终止进程之前关闭文件是一个好习惯。如果你不关闭文件，你可能会耗尽文件描述符（在计算机操作系统中唯一标识打开文件的数字）、在 Windows 中锁定文件以防止进一步访问、损坏文件，或者在写入文件时丢失数据。

##### 使用 with 语句关闭文件

由于关闭文件非常重要（且容易被忽视），Python 提供了 `with` 语句，它能在嵌套代码块执行完毕后自动关闭文件。在此示例中，我们使用 `with` 语句和 `open()` 函数加载文本文件，然后使用 `read()` 方法获取文件的完整内容并将其赋值给 `lines` 变量：

```python
In [77]: with open('lines.txt') as f:
   ....:     lines = f.read()
   ....:     print(lines)
This is the first line.
This is the second line.
This is the third line.
```

只要可能，打开文件时请尽量使用 `with` 语句，以确保文件被正确关闭。要检查文件是否已关闭，可以使用其 `closed` 属性，该属性返回 `True` 或 `False`：

```python
In [78]: f = open('lines.txt', 'r')

In [79]: f.closed
Out[79]: False

In [80]: f.close()

In [81]: f.closed
Out[82]: True
```

##### 写入文本文件

你可以使用文件对象的 `write()` 和 `writelines()` 方法（表 12-5）将字符串写入文本文件。让我们用一首本人创作的俳句来试试。

要写入文件，你首先必须使用写入（'w'）文件访问模式（见表 12-4）打开它。在控制台中输入以下内容：

```python
In [83]: f = open('haiku.txt', 'w')
```

以写入模式对文件调用 `open()` 会创建一个具有指定名称的新文件（如果该文件不存在），或者完全覆盖一个同名的现有文件，擦除其内容。在这种情况下，我们只需要输入文件名，因为我们要写入当前工作目录。要写入其他位置，你需要使用 `chdir()` 方法更改目录，或者在文件名中包含目录路径。

现在我们有了一个文件对象，就可以向其中写入字符串了，在需要换行的地方使用换行符：

```python
In [84]: f.write('Faraway cloudbanks\n')
Out[84]: 19

In [85]: f.write('That I let myself pretend\n')
Out[85]: 26

In [86]: f.write('Are distant mountains')
Out[86]: 21

In [87]: f.close()
```

输出表示每个字符串中的字符数，包括换行符。最后关闭文件可以释放系统资源，并防止你意外地向文件写入更多数据。

让我们使用 `read()` 方法检查一下是否成功：

```python
In [88]: with open('haiku.txt', 'r') as f:
   ...:     print(f.read())
Faraway cloudbanks
That I let myself pretend
Are distant mountains
```

记住，当你使用 `with` 语句打开文件时，它会自动关闭。

逐行输入很繁琐。`writelines()` 方法允许你将一个字符串列表*写入*文件，这很像 `readlines()` 方法提供了将文本文件*读入*列表的功能。以下示例创建一个新的俳句列表，覆盖现有的 *haiku.txt* 文件，将列表写入文件，然后读取文件：

```python
In [89]: poem = ['In city fields\n',
   ...:          'Contemplating cherry trees\n',
   ...:          'Strangers are like friends\n']

In [90]: with open('haiku.txt', 'w') as f:
   ...:     f.writelines(poem)

In [91]: with open('haiku.txt', 'r') as f:
   ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
```

哎呀，我们忘了将这首俳句归功于大师一茶。没问题。使用追加（'a'）文件访问模式，你可以向现有文本文件添加字符串，而不会覆盖原始内容：

```python
In [92]: with open('haiku.txt', 'a') as f:
   ...:     f.write('\n-- Issa\n')

In [93]: with open('haiku.txt', 'r') as f:
   ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
-- Issa
```

你也可以使用 `writelines()` 方法将列表的子集写入文件。在以下示例中，我们创建一个名为 *a_random_thought.txt* 的新文件，并仅将 `poem` 列表的第二行写入其中：

```python
In [94]: with open('a_random_thought.txt', 'w') as f:
   ...:     f.writelines([line for line in poem if line.startswith('C')])

In [95]: with open('a_random_thought.txt', 'r') as f:
   ...:     print(f.read())
Contemplating cherry trees
```

在这个例子中，我们过滤了 `poem` 列表，只将以 'C' 开头的行写入新文件。

##### 使用 pathlib 读写文本文件

`pathlib` 模块的 `Path` 类也提供了处理文件和文件夹的方法（表 12-6）。这些方法整合了像 `open()` 这样的内置函数，可以使简单的读写操作更加方便（假设你喜欢使用路径对象）。

表 12-6：用于处理文件和文件夹的一些有用的 Path 方法

| 方法 | 描述 |
| :--- | :--- |
| `Path.glob()` | 为给定模式（例如 `*.py`）生成所有匹配的文件 |
| `Path.is_file()` | 如果给定路径指向一个常规文件（或符号链接），则返回 `True` |
| `Path.open()` | 根据名称或路径 + 名称打开文件 |
| `Path.read_bytes()` | 将给定文件的内容作为字节对象返回 |
| `Path.read_text()` | 将给定文件的内容作为字符串返回，并关闭文件 |
| `Path.rename()` | 重命名文件或目录并返回新路径 |
| `Path.replace()` | 无条件地重命名文件或目录并返回新路径 |
| `Path.touch()` | 在给定路径创建一个文件 |
| `Path.write_text()` | 以文本模式打开指定文件，写入内容，然后关闭文件 |

`Path.read_text()` 方法在后台调用 `open()`，并将文件内容作为字符串返回。它还会自动关闭文件，就像 `with` 语句一样。以下是使用本章前面提到的 `lines.txt` 文件在控制台中的示例：

```python
In [96]: from pathlib import Path

In [97]: p = Path('lines.txt')

In [98]: p.read_text()
Out[98]: 'This is the first line.\nThis is the second line.\nThis is the third line.'
```

请注意，你首先必须创建一个路径对象（`p`）。对于不熟悉 `pathlib` 的用户来说，与前面章节回顾的更传统的文件打开技术相比，这可能会令人困惑。

现在，让我们在 `test1` 文件夹中创建一个文件，并使用 `Path` 写入内容。在控制台中，输入以下内容：

```
In [99]: path = Path(Path.cwd() / 'test1' / 'another_haiku.txt')

In [100]: lines2 = 'Desolate moors fray\nBlack cloudbank, broken, scatters\nIn the pines, the graves'

In [101]: path.write_text(lines2)
Out[101]: 78

In [102]: print(path.read_text())
Desolate moors fray
Black cloudbank, broken, scatters
In the pines, the graves
```

`Path.write_text()` 方法接受一个字符串作为参数。与 `open()` 类似，它会覆盖同名的现有文件。与 `open()` 不同的是，它不允许使用追加模式。不过，它会自动关闭文件。

你可以在 https://docs.python.org/3/library/pathlib.xhtml 上了解更多关于 `pathlib` 的信息。

#### 检验你的知识

- 6. 哪些语句或方法会关闭文本文件？
  a. `with` 语句
  b. `Path.read_text()` 方法
  c. `Path.write_text()` 方法
  d. `close()` 方法
  e. 以上所有

- 7. 将上一节创建的 `another_haiku.txt` 文件重命名为 `haiku_2.txt`。使用 `os` 或 `pathlib` 模块均可。

- 8. 从第 15 个字符开始打印 `haiku.txt` 文件。

- 9. 哪种文件访问模式用于向现有文本文件添加文本？
  a. `w`
  b. `r`
  c. `a`
  d. `b`

- 10. 判断正误：`os.writelines()` 方法将列表写入文件；`Path.write_text()` 方法将字符串写入文件。

#### 处理复杂数据

文本文件方便且流行，但它们远非唯一的选择。我们目前回顾的各种文件写入方法只接受字符串或字符串列表作为输入。但 Python 包含许多不同的数据类型，例如字典，这些是你在日常工作中会用到的，你也需要一种方法来保存它们。

要保存这些其他数据类型，你需要使用*数据序列化*。这个过程将结构化数据（如 Python 字典）转换为可存储和可共享的格式。这种格式保留了在从存储中读取或传输时重建内存中对象所需的信息。这个过程称为*反序列化*。

在本节中，我们将了解像 `pickle` 和 `json` 这样用于序列化和反序列化数据的模块。`pickle` 模块是 Python 的原生序列化模块。它将对象转换为称为*字节流*的有序字节序列（0 和 1）。Pickling 和 unpickling 允许我们轻松地将数据从一个服务器或系统传输到另一个服务器或系统，然后将其存储在文件或数据库中。

`json` 模块将 Python 对象转换为称为 *JavaScript 对象表示法*（简称 *JSON*）的序列化表示，并根据需要进行反序列化。我们在第 9 章中使用 `json` 来漂亮地打印字典。它几乎适用于所有语言。

这两个模块各有优缺点（表 12-7）。Pickling 适用于大多数 Python 对象和数据类型，而 JSON 仅限于某些对象和数据类型。

**表 12-7：用于序列化的 Pickle 与 JSON**

| 特性 | Pickle | JSON |
| :--- | :--- | :--- |
| 存储格式 | 字节流 | 人类可读的字符串对象 |
| Python 对象 | 所有对象 | 仅限于某些对象 |
| Python 数据类型 | 几乎所有数据类型 | 仅限列表、字典、空值、布尔值、数字、字符串、数组和 JSON 对象 |
| 兼容性 | 仅限 Python | 语言无关 |
| 速度 | 相对较慢 | 相对较快 |
| 安全性 | 存在安全问题 | 安全可靠 |

> **注意**

Pickling 的安全性不如使用 JSON。你应该非常小心地处理来自未知来源的 pickle 数据，因为它可能包含恶意数据。Pickling 也适用于相对短期的数据存储，因为模块的修订可能并不总是向后兼容。

##### Pickling 数据

Pickling 某物意味着保存它。`pickle` 模块 (https://docs.python.org/3/library/pickle.xhtml) 将 Python 数据对象 pickle 到二进制文件中。与文本文件不同，人类无法读取二进制文件。

Pickling 很像将字符串写入文件，只是你写入的是 pickled 对象。访问模式相同，只是添加了代表“二进制”的 'b'（表 12-8）。

**表 12-8：选定的二进制文件访问模式**

| 模式 | 描述 |
| :--- | :--- |
| 'rb' | 从二进制文件读取。 |
| 'wb' | 写入二进制文件。根据需要创建或覆盖文件。 |
| 'ab' | 追加到二进制文件。根据需要创建或修改文件。 |

让我们 pickling 一些列表。在控制台中，输入以下内容：

```
In [103]: import pickle

In [104]: dragon_prefix = ['Hungarian', 'Chinese', 'Peruvian']

In [105]: dragon_suffix = ['Horntail', 'Fireball', 'Vipertooth']

In [106]: f = open('dragons.dat', 'wb')

In [107]: pickle.dump(dragon_prefix, f)

In [108]: pickle.dump(dragon_suffix, f)

In [109]: f.close()
```

导入 `pickle` 模块并创建两个龙列表后，我们打开了一个名为 *dragons.dat* 的新二进制文件。接下来，我们使用 `pickle.dump()` 函数将这两个列表存储到该文件中，将列表名称和文件对象名称作为参数传递给它。最后，我们关闭了文件（你应该能在你的 *file_play* 文件夹中看到它）。

`pickle.dump()` 函数将每个列表作为单独的对象写入文件。要检索这些对象，我们再次以二进制模式打开文件，并调用 `pickle.load()` 函数，如下所示：

```
In [110]: f = open('dragons.dat', 'rb')

In [111]: dragon_prefix = pickle.load(f)

In [112]: dragon_suffix = pickle.load(f)

In [113]: print(dragon_prefix)
['Hungarian', 'Chinese', 'Peruvian']

In [114]: print(dragon_suffix)
['Horntail', 'Fireball', 'Vipertooth']

In [115]: f.close()
```

`pickle.load()` 函数接受文件对象作为参数，并返回（或 unpickles）第一个 pickled 对象，将其赋值给变量 `dragon_prefix`。下一次调用 `pickle.load()` 返回下一个 pickled 对象。这里需要注意的一点是，你不需要知道列表的原始名称（如 "dragon_prefix"）来提取数据。你本可以将它们命名为 "poodledoodle" 和 "snickerdoodle"，你仍然会以相同的顺序检索到相同的列表。

但如果你想以其他顺序检索 pickled 对象，例如只检索龙后缀呢？为此，你需要 `shelve` 模块，它将 pickling 更进一步。

##### Shelving Pickled 数据

*数据库*是用于存储数据的特殊文件。大多数数据库类似于 Python 字典，因为它们将键映射到值。然而，与字典不同的是，数据库在程序结束后仍然存在。

Python 自带 `dbm` 模块用于创建和更新数据库文件。不过，这个模块有一个限制，即其键和值必须是字符串或字节。pickle 模块通过将多种数据类型转换为适合在数据库中使用的字符串来帮助克服这一限制。

由于在数据库中存储非字符串对象的需求非常普遍，该功能已被整合到一个名为 `shelve` 的模块中，该模块可帮助你存储和访问文件中的 pickled 对象。它建立在 `pickle` 之上，并实现了一个序列化字典，其中对象与由字符串组成的关联键一起被 pickle。这些键让你可以加载 shelved 数据文件并随机访问由 pickled 对象组成的值。

`shelve` 模块生成一个 `shelf`，这是一个持久的、类似字典的对象。虽然可以直接 pickle 一个字典，但使用 `shelve` 模块更节省内存。

> **注意**

*由于此过程涉及 `pickle` 模块，加载 shelf 可能会执行意外代码，因此从不受信任的来源加载 shelf 是不安全的。*

让我们看看如何使用上一节中的龙数据进行 shelving：

```
In [116]: import shelve

In [117]: s = shelve.open('dragon_shelf', 'c')

In [118]: type(s)
Out[118]: shelve.DbfilenameShelf
```

导入模块后，我们使用 `shelve.open()` 方法在当前工作目录中创建了一个名为 `dragon_shelf` 的新 shelf，将其赋值给变量 `s`，然后获取了 `s` 的数据类型。为了创建 shelf，我们使用了 'c' 访问模式。其他 `shelve` 访问模式列在表 12-9 中。

**表 12-9：Shelve 访问模式**

| 模式 | 描述 |
| :--- | :--- |
| 'c' | 打开一个 shelf 进行读写，如果需要则创建它 |
| 'n' | 创建一个新的、空的 shelf 进行读写，如果需要则覆盖 |
| 'r' | 打开一个现有的 shelf 进行只读 |
| 'w' | 打开一个现有的 shelf 进行读写 |

现在，让我们使用键值组合将龙数据添加到 shelf 中。这将在后台 pickle 数据。虽然我们在这里创建了列表，但我们同样可以使用赋值给列表的变量名，就像我们在之前的 `pickle.dump()` 示例中所做的那样。

```
In [119]: s['prefix'] = ['Hungarian', 'Chinese', 'Peruvian']

In [120]: s['suffix'] = ['Horntail', 'Fireball', 'Vipertooth']

In [121]: s.close()
```

关闭数据存储文件（shelf）通过确保内存缓存或缓冲区中的所有数据都写入磁盘来*同步*数据。然后，它通过清除缓存来释放系统资源。

这里需要注意两点：`shelve`会自动为文件名添加`.dat`扩展名，并且会创建支持该存储文件的附加文件（在图12-4中以灰色高亮显示）。这些附加文件是操作系统特定的。例如，在macOS上，你可能只会看到一个名为*dragon_shelf.db*的文件。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_430_0.png)

图12-4：Windows系统中与*dragon_shelf*相关的文件

> **注意**

*Spyder文件浏览器中的二进制文件图标上包含“01”。文本文件图标则使用两条直线。*

现在，让我们重新打开存储文件并检索一些数据：

```
python
In [122]: s = shelve.open('dragon_shelf', 'r')

In [123]: type(s['prefix'])
Out[123]: list

In [124]: print(f"Dragon suffixes: {s['suffix']}")
Dragon suffixes: ['Horntail', 'Fireball', 'Vipertooth']

In [125]: s.close()
```

以只读模式打开*dragon_shelf*文件后，你可以看到`prefix`键引用的是一个`list`对象。你也可以先打印`suffix`列表，尽管它是第二个加载到存储文件中的列表。与上一节的`pickle.load()`方法相比，后者是按顺序返回序列化的对象。

##### 使用with语句关闭存储文件

存储大量数据可能会占用大量内存，因此在完成操作后关闭存储文件非常重要。由于这一点很容易被忽略，Python允许你在打开存储文件时使用`with`语句，以便在执行某些操作后自动关闭文件。以下是一个示例：

```
In [126]: with shelve.open('dragon_shelf', 'r') as s:
   ...:     print(type(s['prefix']))
<class 'list'>
```

因为`with`语句在其代码块执行后关闭了存储文件，所以后续对`s`的操作将引发`ValueError`：

```
ValueError: invalid operation on closed shelf
```

##### 使用Shelve方法

存储文件对象支持字典支持的大多数方法和操作（表12-10）。这是有意为之的，旨在简化从基于字典的脚本到需要持久化存储的脚本的过渡。
如果你忘记了存储文件中的键名，或者你正在使用一个不是你创建的存储文件，你可以使用`keys()`方法来检索名称。注意，你需要使用`list()`函数将输出转换为列表：

```
In [127]: with shelve.open('dragon_shelf', 'r') as s:
   ...:     print(list(s.keys()))
['prefix', 'suffix']
```

表12-10：Shelve模块方法

| 方法 | 描述 |
| :--- | :--- |
| `close()` | 同步并关闭存储文件对象 |
| `get()` | 返回与键关联的存储文件值 |
| `items()` | 以元组形式返回存储文件的键值对 |
| `keys()` | 返回存储文件键的列表 |
| `pop()` | 移除指定的存储文件键并返回关联的存储文件值 |
| `sync()` | 如果存储文件是以回写模式打开的，则将缓存中的所有条目写回 |
| `update()` | 从另一个字典或可迭代对象更新存储文件 |
| `values()` | 返回存储文件值的列表 |

其他一些方法返回一个可迭代对象，你可以对其进行循环。这里有一个使用`items()`方法的示例，该方法以元组形式返回键值对：

```
In [128]: with shelve.open('dragon_shelf', 'r') as s:
   ...:     print(s.items())
ItemsView(<shelve.DbfilenameShelf object at 0x000001D3956BAF70>)
```

打印输出得到的是一个对象名称，而不是你可能期望的键值对。要获取键值元组，请按如下方式循环输出：

```
In [129]: with shelve.open('dragon_shelf', 'r') as s:
   ...:     for item in s.items():
   ...:         print(item)
('prefix', ['Hungarian', 'Chinese', 'Peruvian'])
('suffix', ['Horntail', 'Fireball', 'Vipertooth'])
```

你可以在 https://docs.python.org/3/library/shelve.xhtml 上阅读更多关于`shelve`及其方法的信息。

##### 使用JSON存储数据

使用`json`模块（https://docs.python.org/3/library/json.xhtml），你可以将数据存储为单个可读的字符串。以下是一个以JSON格式存储的Python字典示例：

`'{"key1": "value1", "key2": "value2", "key3": "value3"}'`

它看起来就像一个普通的Python字典，除了一点：它被单引号包围，使得整个东西成为一个字符串。

与`pickle`和`shelve`相比，`json`模块提供了一种更快、更安全的方式来存储和检索复杂的Python数据类型。然而，它支持的数据类型比`pickle`少，因为它仅限于字典、列表、空值、布尔值、数字（整数和浮点数）、字符串和JSON对象。

JSON还将帮助你访问万维网上的信息。作为一种轻量级的数据交换格式，它易于人类阅读和机器解析，许多网站的应用程序编程接口（API）都使用JSON格式传递数据。

###### 以JSON格式保存数据

为了了解json的工作原理，让我们为三艘著名航天器的乘员容量创建一个Python字典，并将其保存为JSON格式。在控制台中输入以下内容：

```
In [130]: import json

In [131]: crew = dict(Mercury=1, Gemini=2, Apollo=3)

In [132]: crew
Out[132]: {'Mercury': 1, 'Gemini': 2, 'Apollo': 3}

In [133]: capsules_data = json.dumps(crew)

In [134]: capsules_data
Out[134]: '{"Mercury": 1, "Gemini": 2, "Apollo": 3}'

In [135]: with open('capsules_data.json', 'w') as f:
    ...:     f.write(capsules_data)
```

json.dumps()方法将字典转换为JSON字符串。你可以使用open()函数以写入模式将JSON字符串写入持久化文件，就像你之前所做的那样。新的capsules_data.json文件应该会出现在Spyder文件浏览器窗格中（图12-5）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_433_0.png)

注意Spyder如何使用特殊图标来表示该文件。因为它是可读的，所以你可以像打开文本文件一样打开它并阅读其内容。

###### 加载JSON格式的数据

现在，让我们打开、加载并使用JSON文件。我们将在控制台中继续操作，但以下示例也可以轻松地在文本编辑器或Jupyter Notebook中编写的保存程序中完成：

```
In [136]: with open('capsules_data.json', 'r') as f:
   ...:     crew = json.load(f)

In [137]: print(f"The Mercury capsule had {crew['Mercury']} seat.")
The Mercury capsule had 1 seat.

In [138]: print(f"The Apollo capsule had {crew['Apollo']} seats.")
The Apollo capsule had 3 seats.
```

###### 以JSON格式保存元组

JSON格式中没有元组的概念。如果你以JSON格式保存一个元组，你将得到一个列表。在控制台中，输入以下内容查看示例：

```
In [139]: import json

In [140]: t = (1, 2, 3)

In [141]: type(t)
Out[141]: tuple

In [142]: t_json = json.dumps(t)

In [143]: t_json
Out[143]: '[1, 2, 3]'

In [144]: t2 = json.loads(t_json)

In [145]: t2
Out[145]: [1, 2, 3]

In [146]: type(t2)
Out[146]: list
```

在简单的情况下，你可以通过将输出转换回元组来处理这个问题：

```
In [147]: t2 = tuple(t2)

In [148]: t2
Out[148]: (1, 2, 3)

In [149]: type(t2)
Out[149]: tuple
```

对于更复杂的情况，你需要在线搜索如何在JSON中使用元组。

##### 打开文件时捕获异常

读写文件属于用户交互的范畴，正如我们在第10章所看到的，当用户参与时，很多事情都可能出错。对于文件操作，这些问题包括尝试打开不存在的文件或使用不存在的路径、尝试在没有适当权限的情况下打开文件或文件夹、尝试打开文件夹而不是文件等等。

这些问题无法在你的代码中修复，但你可以捕获这些异常并向用户提供一些有用的建议，而不是让程序崩溃并在屏幕上输出乱码。

大多数常见的文件加载错误属于操作系统异常类`OSError`。这些错误包括表12-11中所示的错误。

表12-11：与文件加载相关的常见错误

| 类 | 子类 |
|---|---|
| BlockingIOError | |
| ChildProcessError | |
| ConnectionError | BrokenPipeError |
| ConnectionError | ConnectionAbortedError |
| ConnectionError | ConnectionRefusedError |
| ConnectionError | ConnectionResetError |
| FileExistsError | |
| FileNotFoundError | |
| InterruptedError | |
| IsADirectoryError | |
| NotADirectoryError | |
| PermissionError | |
| ProcessLookupError | |
| TimeoutError | |

以下是一个示例，我们使用`OSError`来捕获由不存在的文件（*fluffybunnyfeet.lol*）引发的异常。关于使用`try`和`except`的复习，请参见第10章。

```
In [150]: try:
    ...:     with open('fluffybunnyfeet.lol', 'r') as f:
    ...:         data = f.read()
    ...: except OSError as e:
    ...:     print(e)
```

...: else:
...:     print('文件加载成功。')
...: finally:
...:     print('文件加载过程已完成。')
[Errno 2] No such file or directory: 'fluffybunnyfeet.lol'
文件加载过程已完成。

`except` 子句打印了一条有用的信息，告知用户文件不存在（因为这是一个 `FileNotFoundError`）。`finally` 子句则让用户知道文件加载过程已经终止。请注意，无论结果如何，`finally` 代码块都会执行，而 `else` 代码块仅在成功时执行。

以下是一个使用我们之前创建的 `haiku.txt` 文件的成功示例：

```
In [151]: try:
    ...:     with open('haiku.txt', 'r') as f:
    ...:         data = f.read()
    ...: except OSError as e:
    ...:     print(e)
    ...: else:
    ...:     print('文件加载成功。')
    ...: finally:
    ...:     print('文件加载过程已完成。')
文件加载成功。
文件加载过程已完成。
```

有关 Python 内置异常的更多信息，请访问文档 https://docs.python.org/3/library/exceptions.xhtml。

##### 其他存储解决方案

如果你的数据足够复杂，可能需要更强大的存储解决方案。*可扩展标记语言（XML）* 旨在存储和传输少量到中等量的数据，广泛用于共享结构化信息。*YAML* 是另一种人类可读的数据序列化语言，用于配置文件以及存储或传输数据的应用程序。与 XML 相比，它的语法更简洁。*SQLite* 是一个轻量级数据库，可以提供零配置的关系数据库管理系统。*分层数据格式（HDF5）* 用于存储大量科学数组数据。涵盖这些存储系统超出了本书的范围，但你可以在网上找到大量相关信息。

#### 检验你的知识

11. 判断正误：`shelve` 模块帮助你将 pickle 对象存储在文件中并访问它们。
12. 在本章讨论的保存和加载复杂数据的方法中，最安全的是：
    a. Pickling
    b. Syncing
    c. JSON 格式
    d. Shelving
13. 重写本章“使用 JSON 存储数据”一节中的船员容量程序，使其根据船员人数自动打印太空舱的名称以及语法正确的“座位”（*seat* 或 *seats*）版本。
14. 使用控制台研究 JSON 如何处理引号。使用列表 ["don't", "do"] 和 ['don\'t', 'do']。
15. 用于打开和关闭文件的内置 Python 异常属于哪个异常类？
    a. IOError
    b. FileNotFoundError
    c. PermissionError
    d. OSError
16. 使用 Python 模块将 *lines.txt* 文件的副本移动到 *test1* 文件夹，然后将其归档为 ZIP 文件。

### 总结

文件让你能够以持久且可共享的方式保存你的工作——包括你在程序中赋值的变量。要处理文件，你需要对计算机文件系统的工作原理、如何操作目录路径以及如何打开、读取和写入文件有基本的了解。

*绝对*目录路径指的是从根目录（如 Windows 上的 *C:\*）开始的完整目录路径。*相对*目录路径是相对于当前工作目录定义的。你可以使用快捷方式，例如“.”表示绝对目录，“.\”表示当前工作目录，以简化目录操作。

Python 的内置 `os`、`pathlib` 和 `shutil` 模块包含用于处理文件和文件夹的有用的高级方法。然而，这些方法执行时不会发出警告，因此在移动、重命名或删除数据时需要小心。

Python 还有其他内置工具用于处理人类可读的文本文件。要读取文件，你首先必须使用 `open()` 函数将其作为文件对象打开。然后可以对该对象调用 `read()` 和 `readlines()` 等方法。要写入文件，你必须以写入模式打开它，然后调用 `write()` 和 `writelines()` 等方法。要向现有文件添加数据而不覆盖其内容，你必须以追加模式打开它。

你应该始终在完成文件操作后关闭文件，以释放系统资源并防止文件被意外覆盖。你可以使用 `close()` 方法手动关闭文件，或者通过使用 `with` 语句打开文件来自动关闭。

更复杂的数据，如 Python 字典和列表，可以使用 `pickle` 模块以二进制格式保存，或者使用 `json` 模块以人类可读的字符串形式保存。`shelve` 模块帮助你将 pickle 对象存储在 *shelf* 文件中，这是一种持久的、类似字典的对象，为每个 pickle 对象分配一个唯一的 *key* 名称。使用 JSON 格式比 pickling 更快、更安全，但并非所有 Python 对象和数据类型都可以用 JSON 存储。

虽然理解使用 Python 进行文件和文件夹管理的基本工具很重要，但如果你的大部分工作涉及存储在磁盘上的数据，你将需要阅读 *Python 数据分析库*，也称为 *pandas*。该库包含用于将数据从磁盘加载到 Python 数据结构中以及反向操作的高级工具。它支持多种文件格式，包括 Excel、CSV、TXT、SQL、HTML、JSON、Pickle 和 HDF5。我们将在第 15 章和第 20 章介绍 pandas。

# 13
## 面向对象编程

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_439_0.png)

到目前为止，在这本入门指南中，你一直在使用围绕执行操作和评估逻辑构建的程序化编程技术编写代码。你已经学习了如何使用函数和模块来组织代码，并使用了内置数据类型来组织数据。在本章中，你将学习如何使用面向对象编程来定义自己的类型，以组织代码和数据。

*面向对象编程（OOP）* 是一种语言模型，它允许你将相关数据与作用于该数据的功能捆绑在一起。数据由*属性*（类似于变量）组成，这些属性由*方法*（类似于函数）操作。这些“捆绑”形成了称为*类*的自定义数据类型。类帮助你将程序分成处理不同信息片段的不同部分，而不是让所有内容混杂成一团无结构的混乱。

类允许你创建具有特定属性和行为的单个*对象*。使用类模板，你可以高效地“批量生产”多个对象，就像一套蓝图让你可以构建同一辆车的多个版本一样。每辆车一开始都具有相同的属性，如颜色和里程数，并且具有相同的方法，如加速和制动，但离开工厂后，这些可能会改变。有些车可能会被重新喷漆，有些可能会失去车轮定位并向左跑偏，它们的里程数会有所不同，等等。

在本章中，你将学习如何定义创建对象的类，为对象编写属性和方法，然后实例化这些对象。你还将编写从其他类继承属性和方法的类，并使用数据类来减少代码冗余。这个主题的介绍应该让你理解 OOP 的基础知识，并欣赏作为程序员如何从中受益。

#### 何时使用 OOP

当你编写大型、复杂的程序时，OOP 更容易被欣赏，因为它帮助你将代码结构化为更小、更容易理解的部分。它还减少了代码重复，使代码更容易维护、更新和重用。因此，大多数商业软件现在都是使用 OOP 构建的。

因为 Python 是一种面向对象编程语言，你已经在使用其他人定义的对象和方法。但与 Java 等语言不同，Python 不强制你在自己的程序中使用 OOP。它提供了使用其他方法（如程序化或函数式编程）来封装和分离抽象层的方式。

拥有这种选择很重要。如果你在小程序中实现 OOP，大多数程序会感觉过度设计。引用计算机科学家乔·阿姆斯特朗的话：“面向对象语言的问题在于它们携带了所有这些隐式环境。你想要一根香蕉，但你得到的却是一只拿着香蕉的大猩猩和整个丛林！”

作为科学家或工程师，你可以不用 OOP 完成很多工作，但这并不意味着你应该忽视它。OOP 使得同时模拟许多对象变得容易，例如一群鸟或一个星系团。当被操作的对象（如 GUI 按钮或窗口）必须在计算机内存中长时间存在时，它也很重要。而且因为你遇到的大多数科学包都是使用 OOP 构建的，所以你会希望不仅仅对这个范式有粗浅的了解。

#### 创建新的 Spyder 项目

让我们创建一个新的 Spyder 项目，用于本章。如果你需要复习 Spyder 项目，请参阅第 68 页的“使用项目文件和文件夹”。

首先从你的 *base*（根）环境启动 Spyder（从开始菜单或 Anaconda Navigator）。在启动窗口中，这可能显示为 Spyder (anaconda3)。如需复习 conda 环境，请参阅第 2 章。

接下来，在顶部工具栏上，点击 **Projects** ▸ **New Project**。在打开的“创建新项目”对话框（图13-1）中，确保“位置”框包含您的主目录，将项目名称设置为 **oop**，然后点击 **Create** 按钮。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_441_0.png)

图13-1：Spyder的“创建新项目”对话框

现在，您应该能在Spyder的文件资源管理器窗格中看到这个新文件夹。

为方便起见，我们将使用位于 *anaconda3* 文件夹内的默认conda环境文件夹来存放第三方库。如果您想使用与此项目关联的环境文件夹，请参阅第37页“指定环境位置”中的说明。

#### 定义护卫舰类

演示面向对象编程（OOP）比谈论它要容易得多，因此让我们构建一些可能用于（非常）简单的战争游戏模拟器的舰船对象。每种独特的舰船类型都需要自己的类，该类可以生成该舰船类型的多个版本。然后，我们可以独立地跟踪和操作这些对象。通过OOP，舰船类、舰船对象以及作用于这些对象的方法之间的关系将是清晰、逻辑严密且紧凑的。

让我们从定义一个类开始，来构建最常见的军舰类型，称为“护卫舰”（图13-2）。护卫舰设计用于快速、机动和多功能，负责护送和保护大型舰船免受空中、水面和水下威胁。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_442_0.png)

图13-2：巴西塔曼达雷级护卫舰

要建造护卫舰，您需要一个虚拟造船厂。因此，在您的 *oop* 项目中，打开Spyder的文本编辑器，创建一个名为 *ships.py* 的新文件。将其保存在您喜欢的任何位置。

作为护卫舰的蓝图，使用 `class` 语句定义一个 `Frigate` 类。在 `class` 关键字之后，输入类名，后跟括号：

```
class Frigate(object):
    ❶ designation = 'USS'

    ❷ def __init__(self, name):
        self.name = name
        self.crew = 200
        self.length_ft = 450
        self.tonnage = 5_000
        self.fuel_gals = 500_000
        self.guns = 2
        ❸ self.ammo = self.guns * 300
        self.heading = 0
        self.max_speed = 24
        self.speed = 0
```

根据PEP 8风格指南，类名应大写。如果需要使用多个单词，请使用 *CapWords* 约定，即每个新单词首字母大写，单词之间没有空格（也称为 *驼峰命名法*）。

`Frigate` 类使用单个参数 `object`。这个 `object` 参数代表Python中所有类型的基类。因为 `object` 是默认参数，所以在定义类时可以省略显式声明。

接下来，将字符串 uss（代表“United States Ship”）赋值给名为 designation ❶ 的属性。这是舰船的名称前缀。您也可以使用HMS（“Her Majesty's Ship”）、INS（“Indian Naval Ship”）或您喜欢的任何前缀。在Python中，属性是与对象关联的任何变量。就像在函数中一样，类为属性创建一个新的局部命名空间。

类也是对象，因此它们可以有自己的属性。*类属性* 对于由该类创建的所有对象都是通用的，其行为有点像全局变量。在这种情况下，您构建的所有护卫舰都将具有“USS”前缀，例如“USS Saratoga”。类属性是高效的，因为它们允许您将共享属性存储在单个位置。

接下来，您定义一个 *初始化* 方法 ❷，用于设置对象的初始属性值。方法只是在类中定义的函数。`__init__()` 方法是一个特殊的内置方法，Python会在创建新对象后立即自动调用它。在这种情况下，它接受两个参数：`self` 和对象的 `name`，后者可以是您想给舰船起的任何名字。

> **注意**

`__init__()` 方法是一个dunder（双下划线）方法，意味着其名称前后都有双下划线。它们也被称为 *魔法* 或 *特殊* 方法，允许您创建行为类似于Python原生数据结构（如列表、元组和集合）的类。它们也是运算符重载和其他函数行为定制背后的魔法。例如，当您调用内置的 `len()` 函数时，幕后会调用一个 `__len__` 方法。

每个类方法（包括 `__init__()`）的第一个参数始终是对当前类实例的引用，按照惯例称为 `self`。（新对象被称为类的 *实例*，设置实例初始值和行为的过程称为 *实例化*。）

您可以将 `self` 视为您将赋予对象的实际名称的占位符。如果您创建一个舰船对象并将其命名为“Intrepid”，`self` 将变为 `Intrepid`。`self.speed` 属性将成为“Intrepid的速度”的引用。如果您实例化另一个名为“Indefatigable”的舰船对象，该对象的 `self` 将变为 `Indefatigable`。这样，`Intrepid` 对象的 `speed` 属性的作用域与 `Indefatigable` 对象的作用域保持分离。

现在是时候列出护卫舰的一些属性了。您需要给每艘舰船一个名称，以便区分不同的舰船。您还需要指定关键作战和战斗特性的值，如燃料、航向和速度。因为这些与类的实例相关联，所以它们被称为 *实例属性*，并在 `__init__()` 方法内赋值（使用诸如 `self.name = name` 的代码）。

其中一些属性，如火炮数量和舰船长度，代表每艘舰船共有的、不应随时间变化的值。然而，最好不要将这些设为 *类* 属性，因为它们 *可能* 会改变。例如，一艘单独的舰船可能配备额外的实验性火炮，或者其直升机甲板可能从船尾延伸出去。其他属性，如航向和速度，代表 *预期* 会改变的占位符。通常，您应该将属性设置为良好的默认值，例如将油箱加满。

> **注意**

*虽然可以使用方法稍后分配新属性；但最好在 `__init__` 方法中初始化所有属性。这样，所有可用的属性都方便地列在一个易于找到的位置。*

花点时间查看一下初始化方法中的属性列表。为简洁起见，我省略了一些在真实模拟中可能需要的属性，例如舰船的当前位置、当前“健康状况”以及倒车速度的最大限制。您甚至可能需要用于建造和运营舰船的“成本”属性，以迫使您保持在预算内。

还要注意，您可以在分配属性时使用表达式，就像使用变量一样。例如，我们假设舰船为其每门主炮携带300发弹药 ❸。

现在让我们定义一些用于驾驶舰船和开火的方法。

#### 定义实例方法

*实例方法* 访问或修改对象的状态。它们必须有一个 `self` 参数来引用当前对象。

让我们定义一个 `helm()` 方法来设置舰船的航向和速度，并将速度限制在最大值。在文本编辑器中，输入以下内容（`def` 语句应相对于类定义缩进四个空格）：

```
def helm(self, heading, speed):
    ❶ self.heading = heading
    self.speed = speed
    if self.speed > self.max_speed:
        self.speed = self.max_speed
    print(f"\n{self.name} heading = {self.heading} degrees")
    print(f"{self.name} speed = {self.speed} knots")
```

除了 `self` 参数外，您还将向该方法传递一个航向（0到359度之间）和一个速度（以节为单位）。

方法定义内的代码使用传递给它的参数值来更新对象的现有属性。要访问和更改属性，请使用点表示法。您之前已经使用过这种语法来调用 `os` 和 `random` 等模块中的方法。要覆盖在 `__init__()` 方法中最初分配的航向和速度属性，只需将它们设置为等于传递给方法的值 ❶。

此时，您需要验证用户输入。确保速度值不超过舰船的最大速度。将 `self.speed` 属性与 `self.max_speed` 属性进行比较。如果前者更大，则将其设置为等于 `self.max_speed` ❷。通过将航向和速度打印到屏幕上来完成该方法。

现在，让我们定义一个名为 `fire_guns()` 的方法，该方法同时发射所有主炮。除了 `self` 之外，您不需要向此方法传递任何参数：

```
def fire_guns(self):
    if self.ammo >= self.guns:
        print("\nBOOM!")
        self.ammo -= self.guns
        print(f"\n{self.name} ammo remaining = {self.ammo} shells")
    else:
        print("\nInsufficient ammunition!")
```

首先，检查弹药是否耗尽 ❸。如果没有，打印“BOOM！”。然后，将 `self.ammo` 属性减少火炮数量（`self.guns`）❹，并显示剩余弹药数量。否则，打印一条弹药不足的消息。

这里需要注意的一点是，我们定义的方法没有返回任何东西。相反，它们就地更改属性值。这种行为与在函数内修改全局变量的不明智技术非常相似（参见第12章）。然而，使这些方法可以接受的是，属性存在于类的保护伞下，而不是在全局命名空间中。因为更改被限制在类的局部命名空间中，所以比使用全局变量更容易跟踪和调试问题。

#### 实例化对象并调用实例方法

我们已经定义了一个Frigate类以及一些用于操作Frigate对象的方法。现在，让我们实例化一艘船并开始使用它。将以下代码（不缩进）添加到ships.py文件中并保存：

```python
garcia = Frigate('garcia')
print(f"\n----------{Frigate.designation} {garcia.name.upper()}----------")
print(f"\nCrew complement = {garcia.crew}")
garcia.fire_guns()
garcia.fire_guns()
garcia.helm(heading=180, speed=30)
```

这段代码首先实例化了一个名为“Garcia”的新Frigate对象，并将其赋值给garcia变量。然后，它打印船的名称，调用内置的upper()方法以大写字符打印。

请注意，这段代码通过使用类名（Frigate.designation）访问designation类属性来打印“USS”标识。你可能已经注意到，直接在这里输入“USS”比访问designation属性更容易。我们使用这个属性是为了演示类属性的工作原理，同时也为了突出类属性的一个常见问题：在许多情况下，你可以找到同样好的替代方案来避免使用它们。

接下来，代码打印船员编制，使用点表示法访问crew属性。最后，它开火两次，然后改变船的方向和速度。

如果你运行这个文件，你应该会得到以下输出：

```
----------USS GARCIA----------

Crew complement = 200

BOOM!

garcia ammo remaining = 598 shells

BOOM!

garcia ammo remaining = 596 shells

garcia heading = 180 degrees
garcia speed = 24 knots
```

使用我们的Frigate类模板，我们可以创建任意数量的船。让我们再创建一艘名为“Boone”的船。在文本编辑器中，输入以下内容并保存：

```python
boone = Frigate('Boone')
print(f"\n----------{Frigate.designation} {boone.name.upper()}----------")
boone.fire_guns()
boone.fire_guns()
boone.helm(heading=270, speed=-1)
```

现在，运行它以查看此输出：

```
----------USS BOONE----------

BOOM!

Boone ammo remaining = 598 shells

BOOM!

Boone ammo remaining = 596 shells

Boone heading = 270 degrees
Boone speed = -1 knots
```

你现在有两艘使用相似代码但具有不同速度和航向的船。通过使用`Frigate`类和面向对象编程（OOP），你可以轻松地创建和跟踪数百艘具有数十个属性的船只。

#### 检验你的知识

1. 面向对象编程通过以下方式使代码更易于阅读、维护和更新：
   a. 消除对函数的需求
   b. 减少代码重复
   c. 使用方法代替函数
   d. 为大猩猩提供香蕉
2. 从类创建的对象的名称是什么：
   a. 子类
   b. 属性
   c. 实例
   d. 方法
3. 判断正误：方法是在类中定义并使用点表示法调用的函数。
4. 在面向对象编程中，你可以将`self`参数视为：
   a. 被调用类名称的占位符
   b. 被调用方法名称的占位符
   c. 被创建对象名称的占位符
   d. 以上所有
5. 编写一个`Parrot`类，包含name、color和age属性，以及用于嘎嘎叫和“鹦鹉学舌”（重复）输入的方法。

#### 使用继承定义导弹护卫舰类

如今，军舰上的火炮在很大程度上已被导弹系统所取代（图13-3）。我们可以通过简单地使用继承技术改装现有的`Frigate`类来轻松构建新的导弹护卫舰。

![图13-3](img/e92e1e0ed0fce5fb2f880d790d8e9b32_448_0.png)

面向对象编程中的一个关键概念是*继承*，它允许你基于现有的父类或祖先类定义一个新的子类。（从技术上讲，原始类称为*基类*或*超类*。新类称为*派生类*或*子类*。）新的子类继承现有超类的所有属性和方法。这使得通过添加特定于子类的新属性和方法来复制和扩展现有基类变得容易。

让我们创建一个新的导弹类`GMFrigate`，它继承并修改我们当前的`Frigate`类。在你的ships.py程序底部输入以下内容：

```python
class GMFrigate(Frigate):
    ❶ designation = Frigate.designation

    def __init__(self, name):
        ❷ Frigate.__init__(Frigate, name)
        ❸ self.missiles = 100
        self.ammo = self.guns * 100

    def fire_missile(self):
        if self.missiles > 0:
            print("\nSSSSSSSSSSStttttt!")
            self.missiles -= 1
            print(f"\n{self.name} missiles remaining = {self.missiles}")
        else:
            print("\nMissiles depleted")
            self.missiles -= 1
```

要创建一个子类，请在`class`语句中传递父类或超类的名称，在本例中是`Frigate`。请记住，当你第一次定义`Frigate`时，你传递了`object`。这意味着`Frigate`继承自`object`类，它是所有Python对象的根类。`object`类提供了所有派生类可能需要的通用方法的默认实现。现在通过传递`Frigate`而不是`object`，你获得了`object`下的属性和方法，以及你添加到`Frigate`类的新属性和方法。

导弹护卫舰将与护卫舰具有相同的“USS”标识，因此将`designation`类属性分配给相同的`Frigate`类属性，使用点表示法引用❶。你可以跳过此操作，只在需要时使用`Frigate.designation`属性，但通过显式重新分配类属性，你可以增加代码的清晰度。

接下来，我们为`GMFrigate`类定义`__init__()`初始化方法，该方法与`Frigate`类一样，具有`self`和`name`参数。紧接着，我们调用`Frigate`类的初始化方法❷，并传递`Frigate`而不是`self`，以及一个`name`参数。传递`Frigate`类使你可以访问`Frigate.__init__()`方法中的所有属性，因此你不需要复制任何代码，例如船员、吨位、火炮等。

如果你没有为子类定义`__init__()`方法，它将使用父类的`__init__()`方法。如果你想覆盖父类中的一些属性值或添加新属性，则需要为子类包含一个`__init__()`方法，正如我们在本例中所做的那样。

我们原来的护卫舰类不允许使用导弹，因此添加一个新的`self.missile`属性❸。将导弹数量设置为100。因为这些导弹占据了空间，所以你用于其他弹药的空间更少，因此通过将`self.ammo`属性设置为火炮数量的100倍（而不是我们之前使用的300倍）来*覆盖*它。请注意，这不会影响直接从原始`Frigate`类实例化的船只的弹药计数；它们将使用超类的弹药设置。

你的船需要一种发射导弹的方法，因此定义一个名为`fire_missile()`的新方法，其行为与你之前定义的`fire_guns()`非常相似，但一次只发射一枚导弹。

#### 实例化新的导弹护卫舰对象

你现在可以实例化一艘新的导弹护卫舰。让我们将其命名为“Ticonderoga”：

```python
ticonderoga = GMFrigate('Ticonderoga')
print(f"\n------{ticonderoga.designation} {ticonderoga.name.upper()}------")
for _ in range(3):
    ticonderoga.fire_guns()
ticonderoga.fire_missile()
ticonderoga.helm(95, 22)
```

此代码生成以下输出：

```
------USS TICONDEROGA------

BOOM!

Ticonderoga ammo remaining = 198 shells

BOOM!

Ticonderoga ammo remaining = 196 shells

BOOM!

Ticonderoga ammo remaining = 194 shells

SSSSSSSSSSSttttt!

Ticonderoga missiles remaining = 99

Ticonderoga heading = 95 degrees
Ticonderoga speed = 22 knots
```

通过让你的新类从`Frigate`类继承属性和方法，你能够遵循软件开发的*DRY*（“不要重复自己”）原则，旨在减少软件模式的重复。然而，你需要小心不要对`Frigate`类进行任何更改，除非你希望这些更改也反映在`GMFrigate`类中。

#### 使用 super() 函数实现继承

`super()` 内置函数消除了在调用基类方法时显式调用基类名称的需要。它适用于单继承和多继承。例如，在 `GMFrigate` 类定义中，你在 `GMFrigate` 类的 `__init__()` 方法内调用了 `Frigate` 类的 `__init__()` 方法，如下所示：

```python
def __init__(self, name):
    Frigate.__init__(Frigate, name)
```

这使得 `GMFrigate` 类能够从 `Frigate` 类继承。或者，你也可以使用 `super()` 函数，它返回一个代理对象，允许访问基类的方法：

```python
def __init__(self, name):
    super().__init__(name)
```

在这种情况下，`super()` 消除了显式调用 `Frigate` 类的需要。在使用单继承时，`super()` 只是引用基类的一种更简洁的方式。它使代码更具可维护性。例如，如果你在所有地方都使用 `super()`，并且想更改基类的名称（例如从 `Frigate` 改为 `Type26Frigate`），你只需在定义基类时更改一次名称即可。

`super()` 的另一个用途是访问在新类中被重写的继承方法。让我们看一个例子，我们定义一个 `Destroyer` 类，它包含在较小的护卫舰（另一种军舰）上发现的火炮，以及一些更大的火炮。在文本编辑器中启动一个新的 `super_destroyer.py` 文件，然后输入以下内容：

```python
class Corvette:
    def fire_guns(self):
        print('boom!')

class Destroyer(Corvette):
    def fire_guns(self):
        super().fire_guns()
        print('BOOM!')
```

首先，我们定义一个 Corvette 类，其中有一个用于发射火炮的方法。因为这些火炮相对较小，所以它们发出小写的“boom”。接下来，我们定义一个从 Corvette 类继承的 Destroyer 类 ❶。它有自己的 fire_guns() 方法，为其大型火炮打印“BOOM!”。

要发射驱逐舰上可用的小型火炮，请使用 super() 函数 ❷。因为“super”指的是基类，所以它调用 Corvette 类的 fire_guns() 方法。

现在，让我们实例化一个 Corvette 和一个 Destroyer 对象，并发射它们的火炮：

```python
print('-----A Corvette-----')
corvette = Corvette()
corvette.fire_guns()

print('\n-----A Destroyer-----')
destroyer = Destroyer()
destroyer.fire_guns()
```

以下是输出。请注意，驱逐舰对象打印了两个版本的“boom”：

```
-----A Corvette-----
boom!

-----A Destroyer-----
boom!
BOOM!
```

> **注意**

super() 的使用有些争议。一方面，它使代码更具可维护性。另一方面，它使代码不够明确，这违反了 Python 之禅中“明确优于隐晦”的格言。

#### 对象中的对象：定义 Fleet 类

回到我们的战争游戏模拟，让我们创建一个 `Fleet` 类来操作我们一直在实例化的所有船舶对象。没错：使用面向对象编程，对象可以控制其他对象。

在编辑器中，将以下代码添加到你的 `ships.py` 文件的底部：

```python
class Fleet():

    def __init__(self, name, list_of_ships):
        self.fleet_name = name
        self.ships = list_of_ships
        self.fleet_heading = 0
        self.fleet_max_speed = 0
        self.fleet_speed = 0
```

这个类的初始化方法看起来很像 `Frigate` 类的初始化方法，只是现在它有一个用于船舶列表的参数。这将是一个列表数据类型，其项目是先前实例化的船舶对象，如 `garcia` 和 `boone`。

现在为该类定义一些方法：

```python
def find_fleet_max_speed(self):
    ❶ max_speeds = [ship.max_speed for ship in self.ships]
    print(f'\nMaximum ship speeds = {max_speeds} knots')
    ❷ self.fleet_max_speed = min(max_speeds)
    print(f'Fleet maximum speed = {self.fleet_max_speed} knots')

def fleet_helm(self, heading, speed):
    self.fleet_heading = heading
    self.fleet_speed = speed
    ❸ if self.fleet_speed > self.fleet_max_speed:
        self.fleet_speed = self.fleet_max_speed
    print(f"\n{self.fleet_name} heading = {self.fleet_heading} degrees")
    print(f"{self.fleet_name} speed = {self.fleet_speed} knots")
    for ship in self.ships:
        ship.heading = self.fleet_heading
        ship.speed = self.fleet_speed
```

舰队的航行速度不能超过其最慢的船只，因此我们定义一个方法来设置舰队的最大速度，就像我们之前为单个船只所做的那样。第一步是使用列表推导式遍历 `self.ships` 列表中的船只，并将其最大速度（在 `ship.max_speed` 属性中找到）附加到一个名为 `max_speeds` 的新列表中 ❶。

当列表完成后，你打印它，然后将 `self.fleet_max_speed` 属性设置为最慢船只的最大速度，这是通过在列表上调用内置的 `min()` 函数找到的 ❷。通过打印舰队的最大速度属性来结束该方法。

接下来，定义一个用于设置舰队航向和速度的方法。同样，这与我们用于设置单个船只这些值的技术相似。和以前一样，我们将速度限制在最大速度限制内，以防用户输入无效的速度 ❸。然后我们打印信息，并遍历 `self.ships` 列表中的每艘船，设置其航向和速度。

让我们通过实例化一个由之前创建的 Garcia、Boone 和 Ticonderoga 船舶对象组成的“第七”舰队来测试 `Fleet` 类。输入以下内容，然后保存并运行程序：

```python
ships = [garcia, boone, ticonderoga]
seventh = Fleet("Seventh", ships)
print(f"\nShips in {seventh.fleet_name} fleet:")
for ship in seventh.ships:
    print(f"\t{ship.name.capitalize()}")

seventh.find_fleet_max_speed()
seventh.fleet_helm(42, 28)
print(f"\ngarcia helm = {garcia.heading, garcia.speed}")
print(f"boone helm = {boone.heading, boone.speed}")
print(f"ticonderoga helm = {ticonderoga.heading, ticonderoga.speed}")
```

这将产生以下输出：

```
Ships in Seventh fleet:
    Garcia
    Boone
    Ticonderoga

Maximum ship speeds = [24, 24, 24] knots
Fleet maximum speed = 24 knots

Seventh heading = 42 degrees
Seventh speed = 24 knots

garcia helm = (42, 24)
boone helm = (42, 24)
ticonderoga helm = (42, 24)
```

由于所有船只都是护卫舰，它们的最大速度没有差异，但如果你有驱逐舰、航空母舰等，你会在 `max_speeds` 列表中看到混合的值。

有了 `Fleet` 类及其 `fleet_helm()` 方法，你可以同时为你的船只分配相同的航向和速度。如果你愿意，你也可以通过调用单个船只的 `self.helm()` 方法来覆盖这些设置，如下所示：

```python
garcia.helm(heading=50, speed=24)
print(f"\ngarcia helm = {garcia.heading, garcia.speed}")
print(f"boone helm = {boone.heading, boone.speed}")
print(f"ticonderoga helm = {ticonderoga.heading, ticonderoga.speed}")
```

现在，Garcia 的航向与舰队其余部分不同：

```
garcia heading = 50 degrees
garcia speed = 24 knots

garcia helm = (50, 24)
boone helm = (42, 24)
ticonderoga helm = (42, 24)
```

#### 使用数据类减少代码冗余

Python 3.7 中引入的内置 `dataclass` 模块提供了一种方便的方法来减少类的冗长。虽然主要设计用于存储数据的类，但数据类的工作方式与常规类一样，并且可以包含与数据交互的方法。一些用例包括银行账户、科学文章内容和员工信息的类。

数据类已经实现了基本的“样板”功能。你可以开箱即用地实例化、打印和比较数据类实例，并且你在类中做的许多常见事情，比如根据传递给类的参数实例化属性，可以简化为几个基本指令。

> **注意**

*代码检查工具通常会在类中使用超过七个左右的实例属性时发出警告。这似乎与数据类的目的（存储数据）相矛盾。此外，这个限制在科学领域可能很难遵守，因为通常需要许多属性。虽然可以忽略检查工具的建议，但你仍应努力限制每个类的实例属性数量以降低复杂性。你可能能够将一些视为类属性，将其他属性移至父类，将一些合并为单个属性，等等。*

#### 使用装饰器

数据类是使用一种有用且强大的 Python 工具实现的，称为*装饰器*。装饰器是一种设计用于包装（封装）另一个函数或类以改变或增强被包装对象行为的函数。它允许你在不永久改变对象的情况下修改其行为。装饰器还允许你在对多个函数运行相同过程时避免代码重复，例如检查内存使用、添加日志记录或测试性能。

##### 装饰器基础

要了解装饰器的工作原理，我们先定义一个对数字求平方的函数。然后，我们将定义一个装饰器函数，对上述函数的结果再次求平方。在控制台中输入以下内容：

```
In [1]: def square_it(x):
    ...:     return x**2

In [2]: def square_it_again(func):
    ...:     def wrapper(*args, **kwargs):
    ...:         result = (func(*args, **kwargs))**2
    ...:         return result
    ...:     return wrapper
```

第一个函数 `square_it()` 接受一个由 `x` 表示的数字，并返回其平方。第二个函数 `square_it_again()` 将作为第一个函数的装饰器，稍微复杂一些。

装饰器函数有一个 `func` 参数，代表一个函数。因为函数是对象，你可以将一个函数作为参数传递给另一个函数，甚至可以在函数内部定义函数。当我们调用这个装饰器函数时，我们将把 `square_it()` 函数作为参数传递给它。

接下来，我们定义一个内部函数，我们称之为 `wrapper()`。因为 `square_it()` 接受一个参数，我们需要设置内部函数来处理参数，使用特殊的位置参数和关键字参数 `*args` 和 `**kwargs`。

在 `wrapper()` 函数内部，我们调用传递给装饰器的函数（`func`），对其输出求平方，将结果数字赋值给 `result` 变量，并返回 `result`。最后，我们返回 `wrapper()` 函数。

要使用 `square_it_again()` 装饰器，调用它，将你想要装饰的函数（`square_it()`）传递给它，并将结果赋值给一个变量（`square`），该变量也代表一个函数：

```
In [3]: square = square_it_again(square_it)

In [4]: type(square)
Out[4]: function
```

现在你可以调用这个新函数并传递一个合适的参数：

```
In [5]: print(square(3))
81
```

在这个例子中，我们手动调用了装饰器函数。这演示了装饰器的工作原理，但有点冗长和绕弯。在下一节中，我们将介绍一种使用装饰器的更便捷方法。

##### 装饰器语法糖

在计算机科学中，*语法糖* 是指清晰、简洁的语法，它简化了语言，使其对人类使用更“甜美”。装饰器的语法糖是 `@` 符号，它必须紧跟装饰器函数的名称。下一行必须是被包装的函数或类的定义语句，如下所示：

```
@decorator_func_name
def new_func():
    do something
```

在这种情况下，`decorator_func_name` 代表装饰器函数，而 `new_func()` 是被包装的函数。类定义可以替代 `def` 语句。

为了看看它是如何工作的，让我们重新创建我们的数字平方示例。使用箭头键在控制台中调出之前定义的 `square_it_again()` 函数。因为我们必须在定义被包装的函数*之前*调用装饰器，所以我们必须以与前一个示例相反的顺序重写代码。

现在，添加装饰器并在下一行定义 `square_it()` 函数。注意，使用 `@` 符号时，你使用装饰器函数名，不带括号：

```
In [7]: @square_it_again
   ...: def square_it(x):
   ...:     return x**2
```

要使用装饰后的函数，只需调用它并传递一个数字：

```
In [8]: square_it(3)
Out[8]: 81
```

注意，使用 `@` 装饰器后，我们不需要像第 `In [3]` 行那样使用 `square` 函数。

如果装饰器让你有点头晕，别担心。如果你能输入 `@dataclass`，你就能使用数据类。这个装饰器修改常规的 Python 类，使你可以使用更短、更简洁的语法来定义它们。

#### 定义 Ship 类

为了了解数据类的好处，让我们先定义一个常规类，然后使用数据类重复这个练习。我们的目标是创建通用的船舶对象，我们可以在模拟网格上跟踪它们。对于每艘船，我们需要提供名称、分类（如“护卫舰”）、注册国和位置。

##### 将 Ship 定义为常规类

要定义一个名为 `Ship` 的常规类，在文本编辑器中输入以下内容，然后将其保存为 `ship_tracker.py`：

```
class Ship:
    def __init__(self, name, classification, registry, location):
        self.name = name
        self.classification = classification
        self.registry = registry
        self.location = location
        self.obj_type = 'ship'
        self.obj_color = 'black'
```

这段代码看起来很像我们之前定义的 `Frigate` 类。然而，这次 `__init__()` 方法包含了更多的参数 ❶。所有这些数据在实例化基于此类的对象时都需要作为参数传递。

注意我们如何被迫重复代码，将每个参数名（如 `classification`）重复三次：一次作为参数，两次在赋值实例属性时。你需要传递给方法的数据越多，这种冗余就越大。

除了传递给初始化方法的参数外，`Ship` 类还包括两个“固定”属性，代表对象类型 ❷ 和颜色。这些使用等号赋值，就像常规类一样。因为这些属性对于给定对象总是相同的，所以不需要将它们作为参数传递。

现在，让我们实例化一个新的船舶对象。输入以下内容，保存文件并运行它：

```
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
print(garcia)
```

这创建了一艘名为 `garcia` 的美国护卫舰，位于网格位置 (20, 15)。但当你打印对象时，输出不是很有帮助：

```
<__main__.Ship object at 0x0000021F5FF501F0>
```

这里的问题是，打印对象信息需要你定义额外的魔术方法，如 `__str__` 和 `__repr__`，它们返回对象的字符串表示，用于信息和调试目的。另一个有用的方法是 `__eq__`，它允许你比较类的实例。Python 中的特殊方法列表很长，但表 13-1 列出了一些基本示例。

表 13-1：基本特殊方法

| 特殊方法 | 描述 |
|---|---|
| `__init__(self)` | 从类初始化对象时调用。 |
| `__del__(self)` | 用于销毁对象时调用。 |
| `__repr__(self)` | 返回一个可打印的字符串，用于调试。 |
| `__str__(self)` | 返回一个用于漂亮打印对象有用信息的字符串。如果未实现，则使用 `__repr__`。 |
| `__eq__(self, other)` | 执行两个对象的相等（==）比较。 |

为你编写的每个类定义这些方法可能成为一种负担，这就是数据类的用武之地。数据类自动处理属性和魔术方法周围的冗余问题。

##### 将 Ship 定义为数据类

现在，让我们将 `ship` 类重新定义为数据类。在一个名为 `ship_tracker_dc.py`（代表“ship tracker dataclass”）的新文件中执行此操作：

```
from math import dist
from dataclasses import dataclass

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'
```

首先导入 `math` 和 `dataclass` 模块。我们将使用 `math` 中的 `dist` 方法来计算船舶之间的距离，并使用 `dataclass` 来装饰我们的 `ship` 类。要使用 `dist`，你需要 Python 3.8 或更高版本。

接下来，在 `dataclass` 前加上 `@` 符号，使其成为装饰器。在下一行定义 `ship` 类，让装饰器知道它正在包装这个类 ❶。

通常，下一步是用 `self` 和其他参数定义 `__init__()` 方法，但数据类不需要这个。初始化在幕后处理，消除了对这段代码的需要。然而，你仍然需要列出属性，但比以前冗余少得多。

对于每个必须作为参数传递的属性，输入属性名，后跟冒号，然后是 *类型提示* ❷。类型提示或类型 *注解* 告诉阅读你的代码的人应该期望什么类型的数据。静态分析工具可以使用类型提示来检查你的代码是否有错误。类型提示在 PEP 484 (https://www.python.org/dev/peps/pep-0484/) 中引入。

带有类型提示的类变量称为 *字段*。`@dataclass` 装饰器检查类以查找字段。没有类型提示，该属性将不会成为数据类中的字段。在这个例子中，`ship` 类中的所有字段都使用字符串数据类型（`str`），除了 `location`，它使用 `tuple`（用于 x, y 坐标对）。有关一些常见数据类型的提醒，请参见第 184 页的表 7-5。

> **注意**

你可以将默认值与类型注解一起使用。例如，`location: tuple = (0, 0)` 将在创建对象时未指定坐标的情况下，将新的 `ship` 对象放置在坐标 x = 0, y = 0。但是，当你使用默认参数时，所有后续参数都必须有默认值。

因为我们在创建新对象时不需要将 `obj_type` 和 `obj_color` 属性作为参数传递，所以我们使用等号而不是冒号来定义它们，并且没有类型提示 ❸。通过像在常规类中那样赋值，每个 `ship` 对象默认将被指定为“ship”，并具有一致的颜色属性用于绘图。

数据类可以有方法，就像常规类一样。让我们定义一个方法来计算两艘船之间的欧几里得距离。`def` 语句应相对于类定义缩进四个空格：def distance_to(self, other):
    distance = round(dist(self.location, other.location), 2)
    return str(distance) + ' ' + 'km'

`distance_to()` 方法接收当前的 ship 对象和另一个 ship 对象作为参数。然后，它使用内置的 `dist` 方法来获取它们之间的距离。该方法返回两点（x 和 y）之间的欧几里得距离，其中 x 和 y 是该点的坐标。距离以字符串形式返回，因此我们可以包含对公里的引用。

现在，在全局作用域中，不缩进，创建三个 ship 对象，并传递以下信息：

```
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))
```

一旦你开始输入 `Ship()` 类的参数，Spyder 文本编辑器中应该会出现一个窗口，提示你正确的输入（图 13-4）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_461_0.png)

因为你创建的类是 Python 中合法的数据类型，所以它们的行为类似于内置数据类型。因此，Spyder 编辑器在创建 ship 对象时会使用类型提示来指导你。在下一章中，我们将探讨如何正确地为类编写文档，以便图 13-4 中的“无可用文档”消息被替换为类的单行摘要，例如“用于在网格上跟踪船舶的对象。”

同样值得注意的是，你不需要为参数使用正确的数据类型。因为 Python 是一种*动态*类型语言（参见第 7 章第 184 页），你可以将整数赋值给 `classification` 参数，程序仍然会运行。下面是一个参数不正确的示例，错误参数以灰色突出显示（不要将其添加到你的代码中）：

```
test = Ship('Test', 42, 'HMS', (15, 15))
```

> 即使 Python 解释器忽略类型提示，你也可以使用第三方静态类型检查工具，如 Mypy (https://mypy.readthedocs.io/)，在程序运行前分析你的代码并检查错误。

@dataclass 装饰器是一个代码生成器，它在底层自动添加方法。这包括 __repr__ 方法。这意味着现在当你调用 print(garcia) 时，你会得到有用的信息：

```
print(garcia)
Ship(name='Garcia', classification='frigate', registry='USA', location=(20, 15))
```

现在，让我们检查一下我们的数据是否正确以及方法是否有效。添加以下几行并重新运行脚本：

```
ships = [garcia, ticonderoga, kobayashi]
for ship in ships:
    print(f"The {ship.classification} {ship.name} is visible.")
    print(f"{ship.name} is a {ship.registry} {ship.obj_type}.")
    print(f"The {ship.name} is currently at grid position {ship.location}\n")

print(f"Garcia is {garcia.distance_to(kobayashi)} from the Kobayashi")
```

通过将 ship 对象放入列表中，我们可以遍历列表，使用点表示法访问属性，并打印结果：

```
The frigate Garcia is visible.
Garcia is a USA ship.
The Garcia is currently at grid position (20, 15)

The destroyer Ticonderoga is visible.
Ticonderoga is a USA ship.
The Ticonderoga is currently at grid position (5, 10)

The maru Kobayashi is visible.
Kobayashi is a Federation ship.
The Kobayashi is currently at grid position (10, 22)

Garcia is 12.21 km from the Kobayashi
```

ship 数据类允许你实例化一个 ship 对象，并将数据（如船名和位置）存储在类型注解的字段中。通过减少冗余并自动生成所需的类方法（如 __init__() 和 __repr__()），@dataclass 装饰器让你能够生成更易于阅读和编写的代码。

@classmethod 和 @staticmethod 装饰器允许你在类命名空间内定义与该类的特定实例无关的方法。这两种方法都不常用，通常可以用普通函数代替。然而，你应该了解它们的存在，因为它们在面向对象编程教程中经常被提及，并且在某些情况下可能很有用。

#### 使用 Ship 数据类进行绘图

为了更好地理解如何使用面向对象编程，让我们将这个项目更进一步，在网格上绘制我们的 ship 对象。为了绘制船舶，我们将使用 Matplotlib 绘图库。（我们将在本书后面更详细地介绍 Matplotlib。）要在你的基础环境中安装该库，请打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中），然后输入以下内容：

```
conda activate base
conda install matplotlib
```

如果提示，输入 y，如果你已经安装了 Matplotlib，请不要担心，因为 Anaconda 只会在需要时更新该包。

> **注意**

如果你在 Spyder 中工作，并且不确定当前激活的是哪个 conda 环境，请在控制台中输入 conda info。这将显示活动环境及其路径。

在文本编辑器中，将你的 ship_tracker_dc.py 文件保存或复制到一个名为 ship_display.py 的新文件中，并按如下方式编辑它：

```
from math import dist
from dataclasses import dataclass
import matplotlib.pyplot as plt

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'

    def distance_to(self, other):
        distance = round(dist(self.location, other.location), 2)
        return str(distance) + ' ' + 'km'
```

```
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))

VISIBLE_SHIPS = [garcia, ticonderoga, kobayashi]

def plot_ship_dist(ship1, ship2):
    sep = ship1.distance_to(ship2)
    for ship in VISIBLE_SHIPS:
        plt.scatter(ship.location[0], ship.location[1],
                    marker='d',
                    color=ship.obj_color)
        plt.text(ship.location[0], ship.location[1], ship.name)
    plt.plot([ship1.location[0], ship2.location[0]],
             [ship1.location[1], ship2.location[1]],
             color='gray',
             linestyle='--')
    plt.text((ship2.location[0]), (ship2.location[1] - 2), sep, c='gray')
    plt.xlim(0, 30)
    plt.ylim([0, 30])
    plt.show()

plot_ship_dist(kobayashi, garcia)
```

首先添加一行以导入 Matplotlib ❶。实例化三个 ship 对象后，从第 ❷ 行开始替换剩余的代码。这一行将三个 ship 对象的列表赋值给变量 `VISIBLE_SHIPS`，它代表你在模拟网格上可以看到的船舶。我们将把它视为一个常量，因此使用全大写格式。

接下来，定义一个函数来计算两艘船（`ship1` 和 `ship2`）之间的距离，并绘制所有可见的船舶 ❸。在两艘船上调用 `ship` 类的 `distance_to()` 方法，将结果赋值给名为 `sep`（代表*分离*）的变量，然后遍历 `VISIBLE_LIST`，在散点图中绘制每艘船 ❹。为此，Matplotlib 需要船舶的 x 和 y 位置、标记样式（'d' 代表菱形）和颜色（`ship.obj_color` 属性）。注意，你可以在每个参数对应的逗号后输入回车，以获得更易读的“堆叠”输入。

现在，使用 Matplotlib 的 `plt.plot()` 方法在用于距离测量的两艘船之间绘制一条虚线 ❺。该方法接收每艘船的 x-y 位置、颜色和线条样式。接着是 `plt.text()` 方法，用于向绘图中添加文本。将位置、`sep` 变量和颜色作为参数传递给它。

通过设置绘图的 x 和 y 限制，然后调用 `plt.show()` 方法来显示绘图，从而完成该函数。回到全局作用域，调用该函数并传递 `kobayashi` 和 `garcia` ship 对象 ⑥。

保存并运行该文件。你应该会看到图 13-5 所示的绘图。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_465_0.png)

将数据和方法捆绑到类中会产生紧凑、直观的对象，你可以批量操作它们。得益于面向对象编程，我们可以轻松地在网格上生成和跟踪数千个 ship 对象。

#### 使用字段和后初始化处理来识别敌友

有时你会想要初始化一个依赖于另一个属性值的属性。因为这个另一个属性必须已经存在，所以你需要在 `__init__` 函数之外初始化第二个属性。幸运的是，Python 内置了 `__post_init__` 函数，专门用于此目的。

让我们看一个基于我们战争游戏模拟的示例。因为联盟会随时间变化，一艘注册到某个国家的船可能会从盟友变为敌人。虽然 `registry` 属性是固定的，但其忠诚度是不确定的，你可能希望在初始化后评估其敌友状态。

为了创建一个满足此需求的 `ship` 数据类版本，在文本编辑器中输入以下内容，然后将其保存为 `ship_allegiance_post_init.py`：

```
from dataclasses import dataclass, field

@dataclass
```

#### 使用 `__slots__` 优化数据类

如果你正在使用数据类来存储大量数据，或者预计要从单个类实例化成千上万甚至数百万个对象，那么你应该考虑使用类变量 `__slots__`。这个特殊属性通过减少内存消耗和属性访问时间来优化类的性能。

常规类将实例属性存储在一个名为 `__dict__` 的内部管理字典中。而 `__slots__` 变量则使用 C 语言实现的高效数组相关数据结构来存储它们。

以下是一个使用名为 `Ship` 的标准数据类的示例，随后是一个使用 `__slots__` 的 `ShipSlots` 数据类。在文本编辑器中输入此代码并将其保存为 `ship_slots.py`：

```python
from dataclasses import dataclass

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple

@dataclass
class ShipSlots:
    __slots__ = 'name', 'classification', 'registry', 'location'
    name: str
    classification: str
    registry: str
    location: tuple
```

这两个类定义之间的唯一区别是将一个属性名元组赋值给了 `__slots__` 变量 ❶。这个变量让你能够明确地声明你的对象预期拥有哪些实例属性。现在，你不再拥有一个*动态*字典（`__dict__`），它允许你在对象创建后向对象添加属性；取而代之的是一个*静态*结构，它为每个使用 `__slots__` 的对象节省了一个字典的开销。由于一次性初始化对象的所有属性被认为是良好的实践，因此无法使用 `__slots__` 动态添加属性并不一定是坏事。

然而，在多重继承中使用 `__slots__` 可能会变得棘手。同样，当通过类属性为实例变量提供默认值时，你也应该避免使用它。你可以在官方文档 https://docs.python.org/3/reference/datamodel.xhtml#slots/ 以及这个 *Stack Overflow* 回答 https://stackoverflow.com/questions/472000/usage-of-slots/ 中找到更多注意事项。

#### 创建类模块

在上一章中，我们使用模块来抽象代码。一个包含一个或多个类语句的程序也可以作为模块，让你无需在当前代码中定义这些类即可使用它们。

让我们通过一个使用你在上一节创建的 *ship_slots.py* 程序的例子来演练。在控制台中，首先导入 *ship_slots.py* 程序：

```python
In [9]: import ship_slots as slots
```

现在你可以像在控制台中定义它们一样使用其类：

```python
In [10]: garcia = slots.Ship('Garcia', 'frigate', 'USS', (10, 20))

In [11]: garcia
Out[11]: Ship(name='Garcia', classification='frigate', registry='USS', location=(10, 20))
```

如果你正在构建一个完整的战争游戏模拟，创建类模块将非常有用。你可以将各种舰船、舰队和显示类转换为模块化的类库，然后在构建各个模拟时导入这些模块。这将让你专注于当前模拟的代码，而不会遇到类语句的“杂乱”。

如果你忘记了类名或每个类接受的参数，只需开始实例化一个新对象。Spyder 将启动一个弹出窗口来提示你这些值（图 13-6 和 13-7）。

![图 13-6：Spyder 弹出窗口列出了 ship_slots 模块中的类](img/e92e1e0ed0fce5fb2f880d790d8e9b32_469_0.png)

```python
garcia = slots.Ship(
```

![图 13-7：Spyder 弹出窗口列出了 Ship 类使用的参数和数据类型](img/e92e1e0ed0fce5fb2f880d790d8e9b32_469_1.png)

如果你使用的是常规类而不是数据类，这些提示将不那么详细。在下一章中，你将学习如何编写类文档，图 13-7 中的文档注释将会很有用。

#### 检验你的知识

6.  `super()` 内置函数消除了以下需求：
    a.  为每个实例属性指定适当的数据类型
    b.  每个类实例共有的类属性
    c.  调用方法时显式调用基类名称
    d.  初始化（`__init__()`）方法

7.  数据类是为以下情况设计的：
    a.  有很多接受大量参数的方法
    b.  一个具有许多属性但方法很少的类
    c.  一个接受大量参数的初始化方法
    d.  a. 和 b.
    e.  b. 和 c.

8.  装饰器的“语法糖”符号是：
    a.  #
    b.  @
    c.  **
    d.  //

9.  判断正误：类型提示指定了你应该用于属性的数据类型。

10. 后初始化处理用于：
    a.  替换类定义中的 `__init__()` 方法
    b.  在 `__init__()` 方法之外初始化属性
    c.  优化大数据集的内存使用
    d.  优化创建许多对象时的处理速度

11. 类变量 `__slots__` 通过以下方式减少内存占用：
    a.  替换通常用于存储实例属性的 `__dict__` 字典
    b.  在幕后实现 C 语言
    c.  使用动态字典而不是静态数据结构
    d.  a. 和 b.
    e.  b. 和 c.

12. 编辑 `ship_display.py` 程序，使其在网格上移动 Garcia 的同时持续更新到 Kobayashi 的距离（提示：你需要一个 for 循环）。

### 总结

*面向对象编程* 帮助你组织代码，同时减少其冗余。*类* 让你将相关数据以及作用于这些数据的函数组合成新的自定义数据类型。

OOP 中的函数称为 *方法*。当你使用类语句定义一个类时，你将相关元素耦合在一起，使得数据与方法之间的关系清晰明了，并且适当的方法与相应的数据一起使用。因此，当你有多种类型的数据、每种数据对应的多个函数，以及一个日益复杂且不断增长的代码库时，你会希望考虑使用类。

类是创建对象的模板或工厂，也称为类的实例。你可以通过函数表示法调用类名来创建对象。与常规函数一样，这种做法会引入一个新的局部名称作用域，类语句中赋值的所有名称都会生成类所有实例共享的对象属性。属性存储数据，每个对象的属性可能会随时间变化，以反映对象状态的改变。

类可以从其他类继承属性和方法，从而实现代码重用。在这种情况下，新类是子类或派生类，而预先存在的类是父类或基类。继承的属性和方法可以在子类中被重写，以修改或增强继承的行为。通过`super()`函数，你可以在子类中调用基类的原始方法，以防这些方法在子类中被修改。由于Python允许类从多个父类继承，这可能导致代码复杂且难以理解。

装饰器是修改另一个函数行为而不永久改变被修改函数的函数。它们还有助于避免代码重复。`@dataclass`装饰器装饰类语句，使其更加简洁。虽然数据类是为主要存储数据的类设计的，但它们仍然可以作为常规类使用。然而，一个缺点是，与常规类相比，使用数据类时多重继承可能更加困难。

`__slots__`类变量优化了内存使用和属性访问速度。然而，它也有一些限制，例如但不限于，初始化后无法动态创建属性，以及使用多重继承时复杂性增加。

你可以将相关的类语句组合起来并保存为Python文件。这些类库随后可以作为模块在其他程序中导入。像Spyder这样的IDE会提示用户正确的类名、参数、方法和文档，从而无需查看所有类定义代码。

面向对象编程的内容远不止我们在此涵盖的；毕竟，它是一整片丛林。如果你认为你的项目会受益于OOP并想进一步探索这个主题，你可以在https://docs.python.org/3/tutorial/classes.xhtml找到关于类的官方Python教程，在https://docs.python.org/3/library/dataclasses.xhtml找到官方数据类文档，以及在https://www.python.org/dev/peps/pep-0557/找到PEP 557数据类增强提案。

### 14 记录你的工作

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_472_0.png)

Python以其代码的可读性而闻名，但这种可读性只能带你走这么远。为了与他人协作，并提醒自己为什么这样做，你需要依靠自然语言来传达信息，使你的意思尽可能清晰，或解释你程序的目的。Python通过注释和文档字符串来实现这一点。

*注释*是计算机程序中不可执行的注解。*文档字符串*，是*documentation string*的缩写，是一个多行字符串，不赋值给任何变量，用于为Python模块、类、方法和函数添加文档。注释和文档字符串共同构成了代码文档。

良好的文档使你的意图清晰，并为未来的用户（包括你自己）节省时间和精力。没有理由去逆向工程部分代码，或浪费时间试图理解晦涩的参数或在没有上下文的情况下应用的数字。

适当的文档也可能包括编程过程中学到的经验教训，并可以标记潜在问题，例如在跨操作系统工作时遇到的问题。这些将使你能够传递宝贵的知识，并使他人免于自己发现和处理这些问题。

鉴于在控制台中生成的代码通常是临时的，你只需要记录*持久*程序，例如在文本编辑器或Jupyter Notebook中生成的程序。这些类型的文件保存到磁盘并重复使用，有时是几个月后，因此记录任何不明显自明的意图和假设非常重要。

#### 注释

*注释*是你添加到代码中的笔记，用以提醒自己你在做什么，解释新代码块的目的，标记待办事项，并临时“关闭”你不想运行的代码。当其他人需要理解和修改你的工作时，它们特别有用。

注释以井号（#）开头，它告诉Python忽略（不执行）同一行上剩余的代码。这里有一个例子：

```
# Step 1: Crop image to 50x50 pixels.
```

在控制台和文本编辑器中，注释显示的颜色与常规代码不同。如果你使用“Spyder”语法高亮主题（参见第64页的“配置Spyder界面”），注释将显示为灰色，文档字符串将显示为绿色。

注释可以出现在单行上，跨越多行，或嵌入在一行代码中。后者称为*内联*注释。

与变量名一样，注释应尽可能简洁，并且需要多次迭代才能正确。如果注释太长或太多，它们会变得分散注意力，用户可能会忽略它们。如果它们太短且晦涩，其目的就会被浪费。如果它们缺失，用户最终可能会浪费时间来破译代码。而那个用户可能就是你！

当然，你总是要避免粗鲁的注释：

```
# Added this to fix Steve's stupid mistake.
```

这样的注释会冒犯他人，对团队合作产生不利影响，并使你显得不专业。

另一个注释错误是违反DRY（不要重复自己）原则，对已经可读且明确的代码进行详细说明。这里有一个冗余注释的例子，它没有增加任何价值并造成了视觉噪音：

```
force = mass * acceleration  # multiply mass variable by acceleration variable.
```

以下注释陈述了显而易见的内容，并使代码混乱，而没有增加太多价值，因为代码本身很容易理解：

```
# As Step 1, enter the mass of the object.
mass = 549
# As Step 2, enter the acceleration of the object.
acceleration = 42
# As Step 3, calculate Force.
force = mass * acceleration
```

下面这个晦涩的内联注释可能本意是作为临时提醒，但编码者忘记删除它，所以现在它增加了困惑而不是清晰：

```
acceleration = 42  # Intermediate for now.
```

同样，与代码矛盾的注释比完全没有注释更糟糕。因此，你应该保持注释是最新的，并处理任何代码更改。这在实践中很难做到，这是一个很好的理由来限制注释的数量，只保留那些严格必要的。

你可以在PEP8 *Python代码风格指南* https://pep8.org/ 中找到关于注释的官方Python指南。本节后续内容将总结其中的大部分内容。

##### 单行注释

注释通常占据单行，并总结其后的某些代码，如下所示：

```
# Use Cartesian product to generate permutations with repetition.
for perm in product([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], repeat=len(combo)):
```

因为用户可能不熟悉内置`itertools`模块中的`product`函数，注释为他们节省了查找的精力。

编写单行注释时，应在井号后插入一个空格，并使用带句号的完整句子。如果注释包含多个句子，每个句号后应跟两个空格。注释应以大写字母开头，除非第一个单词是以小写字母开头的标识符。

此外，所有注释的缩进级别应与其所注释的代码相同。例如，因为物质不能达到或超过光速（c），以下注释解释了将`velocity`变量重新赋值为光速减去0.000001的目的：

```
if velocity >= C:
    # Don't let the ship reach light speed.
    velocity = C - 0.000001
```

因为引用的变量赋值发生在`if`语句块*内部*，所以注释缩进了四个空格。

##### 多行注释

跨越多行的注释称为*多行*注释或*块*注释。Python没有官方的多行注释语法。处理它们的一种方法是将它们视为一系列以井号开头的单行注释，如下所示：

```
# This is a really long-winded comment that probably should be
# shortened or left off or broken up and inserted before various
# bits of code or in a docstring somewhere.
```

这种方法的缺点是它有点难以阅读。另一种方法是使用带三引号的多行字符串。这之所以有效，是因为Python会忽略未赋值给变量的字符串。它也更具可读性：

##### 行内注释

行内注释出现在语句的末尾。一个常见的用途是指定度量单位，如下所示：

```
c = 299_792_458  # Speed of light in a vacuum in meters per second.
```

通过包含注释来指定值的单位，而不是将单位包含在变量名中，我们能够使用更简洁的变量名。

行内注释应与代码至少用两个空格隔开，并且 `#` 后应跟一个空格。如果注释无法与代码放在同一行，请改用语句上方的单行或多行注释。

行内注释会分散注意力，应谨慎使用。它们绝不应陈述显而易见的内容，而应增加清晰度。例如，一些函数和方法带有非直观的参数值，比如内置 `turtle` 模块的 `screen()` 方法，它用于设置绘图窗口。通常，你会传递所需的窗口大小（以像素为单位），例如 `width=800, height=900`，但要使用整个屏幕，只需传递 `1`。行内注释可以清楚地说明这一点：

```
screen.setup(width=1.0, height=1.0)  # For fullscreen view.
```

行内注释也可以为变量赋值提供上下文：

```
apogee = 25_500  # Highest point in the orbit.
```

或者，行内注释可以提供格式化提示：

```
url = https://www.python.org/  # Cut and paste from website address.
```

在这里，注释为用户定义函数中的一个参数增加了清晰度：

```
trajectory = rocket(dx=25, dy=-100)  # Negative y moves down the screen.
```

你会忍不住比实际需要更多地使用行内注释。在大多数情况下，通过使用清晰的对象名称，可以避免或最小化行内注释。

##### 注释掉代码

因为 Python 会忽略注释，所以你可以使用 `#` 符号来阻止某些代码的执行。这可以通过关闭和打开代码的部分来帮助你测试和调试代码。

例如，你可能希望你的程序打印出大量信息，但在开发过程中，这些打印输出会减慢代码速度并模糊你想要看到的其他输出。在编写代码时，你可以通过将这些行转换为注释来*注释掉*它们，如下所示：

```
# print(key_used)
# print(ciphertext)
# print(plaintext)
# print('Program complete.')
```

为了方便，你可以使用键盘快捷键突出显示并注释掉代码块。在 Spyder 中，你可以通过点击顶部工具栏的 **File ▸ Edit** 来查看你系统的快捷键。例如，在 Windows 中，你可以使用 CTRL-1 来切换代码的开启和关闭。要注释掉包含解释性注释的代码块，请使用 CTRL-4 注释掉该块，然后使用 CTRL-1 恢复它。

> ## 测试你的知识

1. 行内注释的井号前应有多少个空格？
   a. 1
   b. 2
   c. 0
   d. 行内注释应使用三引号
2. 判断正误：多行注释如果使用三引号会更具可读性。
3. 在 Python 中，井号（#）表示以下哪项：
   a. 注释
   b. 数字
   c. 不可执行的代码行
   d. 以磅为单位的重量
4. 使用行内注释的一个好的替代方案是：
   a. 多行文档字符串
   b. 单行注释
   c. 良好的命名约定
   d. 谨慎使用常量

#### 文档字符串

文档字符串是一个三引号字符串字面量，作为模块、函数、类或方法定义中的第一条语句出现。由于这种位置和三引号的使用，各种类型的帮助工具可以发现并显示文档字符串。

文档字符串通常由一个摘要行后跟一个更详细的描述组成：

```
"""
A one-line summary.

More info such as:
    function summaries
    method summaries
    attribute summaries
    exceptions raised
    and so on
"""
```

因为摘要行可以被自动索引工具使用，所以它应该适合放在一行上，并与文档字符串的其余部分用空行隔开。摘要行可以与开头引号在同一行，也可以在下一行。除非整个文档字符串适合放在单行上，否则你应该将结束引号放在单独的一行上。文档字符串的缩进级别应与其第一行的引号相同。

当文档字符串设置正确时，你可以通过特殊的 `__doc__` 属性访问它们。要查看我们在第 12 章使用的 `pickle` 模块的示例，请在控制台中输入以下内容：

```
In [1]: import pickle

In [2]: print(pickle.__doc__)
```

这将显示该模块的文档字符串：

```
Create portable serialized representations of Python objects.

See module copyreg for a mechanism for registering custom picklers.
See module pickletools source for extensive comments.

Classes:

    Pickler
    Unpickler

Functions:

    dump(object, file)
    dumps(object) -> string
    load(file) -> object
    loads(string) -> object

Misc variables:

    __version__
    format_version
    compatible_formats
```

你也可以在 Spyder 的帮助窗格中看到这一点，方法是在对象框中输入 **pickle**（图 14-1）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_480_0.png)

对于简单的函数或方法，文档字符串可以完全由单行摘要组成。即使这个摘要不跨越多行，你也应该使用三引号，如下所示：

```
"""Accept number as n and return cube of n."""
```

这几乎是文档字符串所能达到的最简洁程度，但对于简单的函数和你自己定义的函数来说已经足够了。但是，如果你计划处理企业级代码或为开源项目做贡献，你将需要遵循 PEP 257 中的说明，该文档涵盖了文档字符串约定（[https://www.python.org/dev/peps/pep-0257/](https://www.python.org/dev/peps/pep-0257/)）。其中一些情况可能相当复杂，文档字符串可能长达数屏。

在接下来的部分中，我们将探讨适合独自工作或紧密合作的科学家和工程师的文档字符串约定。在这些情况下，用户将比修改代码更频繁地应用代码，简单的文档字符串应该能满足他们的需求。

##### 记录模块

模块的文档字符串应放置在模块顶部，位于任何导入语句之上。第一行应描述模块的目的。文档字符串的其余部分通常应列出模块导出的类、异常、函数以及任何其他对象，并为每个对象提供一行摘要。如果这些摘要比对象自身文档字符串中的摘要行提供的细节少，也是可以的。

以下是 `pickle` 模块在实际代码中的文档字符串：

```
"""Create portable serialized representations of Python objects.

See module copyreg for a mechanism for registering custom picklers.
See module pickletools source for extensive comments.

Classes:

    Pickler
    Unpickler

Functions:

    dump(object, file)
    dumps(object) -> string
    load(file) -> object
    loads(string) -> object

Misc variables:

    __version__
    format_version
    compatible_formats
"""
```

随着模块变得越来越大和越来越复杂，它们的文档字符串可能变得相当技术化。这使得初学者和非开发人员难以编写和阅读。对于为你自己或你的直接团队编写的程序，更简单的摘要可能更合适。以下是我们第 11 章编写的 `mymath.py` 模块的一个友好的模块文档字符串（以粗体显示）：

"""
用于求解二次方程和计算球体体积的函数。

函数：
quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> 四舍五入到两位小数的体积
"""
import math

def quad(a, b, c):
    x1 = (-b - (b**2 - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b**2 - 4 * a * c)**0.5) / (2 * a)
    return x1, x2

def sphere_vol(r):
    vol = (4 / 3) * math.pi * r**3
    return round(vol, 2)

你可以使用 `__doc__` 获取此文档：

```
In [3]: import my_math

In [4]: print(my_math.__doc__)

Functions to solve the quadratic equation and get the volume of a sphere.

Functions:
quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> volume rounded to 2 decimal places
```

同样，内置的 `help()` 函数可以检索此文档字符串，并提供更多信息，包括文件位置：

```
In [5]: help(my_math)
Help on module my_math:

NAME
    my_math - Functions to solve the quadratic equation and get the volume of a sphere.

DESCRIPTION
    Functions:
    quad(a, b, c) -> soln1, soln2
    sphere_vol(radius) -> volume rounded to 2 decimal places

FUNCTIONS
    quad(a, b, c)
    sphere_vol(r)

FILE
    C:\Users\hanna\spyder_proj_w_env\code\my_math.py
```

这个文档字符串为用户提供了 `my_math` 模块的良好概览。不用担心函数的描述有点简略。正如你将在后面章节看到的，函数有自己的文档字符串，你可以在其中详细说明函数的目的、参数、输出等。

##### 为类编写文档

类的文档字符串应遵循与模块级文档字符串相同的模式。它应总结类的行为，并列出公共方法和实例变量。任何子类、构造函数和方法都应有自己的文档字符串。在所有记录类的文档字符串之后，应插入一个空行。

这是一个 `Starship` 类文档字符串的示例：

```
class Starship:
    """
    一个表示星际飞船的类。

    属性
    ----------
    name : str
        飞船的名称
    torpedoes : int
        光子鱼雷的数量
    phasers: int
        相位炮阵列的数量
    crew: int
        船员数量

    方法
    -------
    info():
        打印飞船的属性。

    fire_all():
        返回武器属性的总和（整数）。
    """
```

这个文档字符串很简单，但这没关系，因为文档字符串的主要用途之一是在使用类时提供动态提示（参见图 13-4）。因此，你会希望尽可能简洁地呈现信息。

在这种情况下，我们以一行摘要开始文档字符串，然后是属性列表。此列表包括属性名称、其数据类型和简要描述。接下来，我们列出类方法以及每个方法的单行摘要。

##### 为函数和方法编写文档

函数或方法的文档字符串应总结其行为，并记录其参数、返回值、副作用以及引发的任何异常和调用限制（如果适用）。你应指明可选参数和关键字参数。

通常，如果你的函数或方法不接受参数并返回单个值，一行摘要应提供足够的文档。此摘要应使用*祈使语气*；换句话说，使用“返回”而不是“返回”：

```
def warning():
    """打印结构完整性警告消息。"""
    print("She canna take it Capt'n! She's gonna blow!")
```

这是一个更长的函数文档字符串示例，该函数接受两个单词，如果这两个单词是变位词（由相同字母以不同顺序组成）则返回 `True`，否则返回 `False`。它提供了关于函数参数和返回值的信息：

```
def is_anagram(word1, word2):
    """
    检查两个字符串是否为变位词并返回布尔值。

    参数：
        word1: 字符串
        word2: 字符串

    返回：
        布尔值
    """
    return sorted(word1.lower()) == sorted(word2.lower())

print(is_anagram('forest', 'softer'))
```

这是此代码的输出。因为“softer”是“forest”的变位词，所以比较返回 `True`：

```
In [6]: runfile('C:/Users/hanna/oop/junk.py', wdir='C:/Users/hanna/oop')
True
```

如果函数的参数有默认值，你应该提及它们。这是一个使用 `tax_rate` 参数的示例：

```
def calc_taxes(taxable_income, tax_rate=0.24):
    """
    根据应税收入和税率计算联邦税。

    参数：
        taxable_income: int
            扣除合格扣除额后的收入。
        tax_rate: float
            联邦税率，以小数表示。
            默认为 24% 的税级。

    返回： int
        应缴联邦税。
    """
```

##### 使用 doctest 保持文档字符串最新

更新程序时很容易忘记编辑相关的文档字符串。使用内置的 `doctest` 模块，你可以在文档字符串中嵌入使用示例，以检查代码与其文档之间是否存在差异。

`doctest` 模块搜索看起来像交互式 Python 会话的文本片段，然后执行这些会话以验证它们是否完全按所示工作。让我们看一个简单的函数，它接受一个星际飞船的曲速因子值并调整它，使其落在可接受的操作限制内。粗体突出显示的代码代表嵌入的测试用例：

```
def warp(factor):
    """返回调整到允许值的输入曲速因子。

    参数：
        factor: int
            曲速因子

    返回： int
        调整到操作限制的曲速因子

    引发： ValueError
        factor 值必须是浮点数或整数

    >>> warp(5)
    5
    >>> warp(3.5)
    3
    >>> warp(12)
    10
    >>> warp(-4)
    0
    >>> warp(0)
    0
    >>> warp('ten')
    Traceback (most recent call last):
        ...
    ValueError: factor must be a number
    """
    if isinstance(factor, (int, float)):
        speed = int(factor)
        if speed < 0:
            speed = 0
        elif speed > 10:
            speed = 10
        return speed
    else:
        raise ValueError("factor must be a number")

if __name__ == "__main__":
    import doctest
    doctest.testmod()
```

测试用例检查可接受和不可接受的值。不可接受的值是那些将无法通过比较语句的值，例如 12 和 -4。

你可以通过多种方式运行 doctest。一种方法是通过按 F5 从文本编辑器运行脚本。另一种是打开控制台，导入 doctest 模块和你的自定义模块（不带 .py 扩展名），然后调用 testmod() 方法，如下所示：

```
In [7]: import doctest
In [8]: import set_warp

In [9]: doctest.testmod(set_warp)
Out[9]: TestResults(failed=0, attempted=6)
```

因为没有测试失败，所以你得到了测试结果的简要摘要。如果你回到文档字符串并将 `warp(-4)` 的预期结果从 0 编辑为 4，当你重新运行该方法时（记得先保存你的脚本），你会看到此输出：

```
In [10]: doctest.testmod(set_warp)
****************************************************
File "C:\Users\hanna\file_play\set_warp.py", line 21, in set_warp.warp
Failed example:
warp(-4)
Expected:
4
Got:
0
****************************************************
1 items had failures:
1 of 6 in set_warp.warp
***Test Failed*** 1 failures.
Out[10]: TestResults(failed=1, attempted=6)
```

要打印 doctest 模块尝试的内容、期望的内容和发现的内容的详细日志，请将 `verbose=True` 传递给 `testmod()`。这是无失败情况的结果：

```
In [11]: doctest.testmod(set_warp, verbose=True)
Trying:
    warp(5)
Expecting:
    5
ok
Trying:
    warp(3.5)
Expecting:
    3
ok
Trying:
    warp(12)
Expecting:
    10
ok
Trying:
    warp(-4)
Expecting:
    0
ok
Trying:
    warp(0)
Expecting:
    0
ok
Trying:
    warp('ten')
Expecting:
    Traceback (most recent call last):
        ...
    ValueError: factor must be a number
ok
1 items had no tests:
    set_warp
1 items passed all tests:
   6 tests in set_warp.warp
6 tests in 2 items.
```

6 个通过，0 个失败。
测试通过。

你也可以从 Anaconda Prompt 或终端运行 doctest。只需导航到包含你的 Python 文件的目录，然后使用 `-v` 开关（用于详细模式）运行以下命令：

```
python <your_filename.py> -v
```

省略 `-v` 开关则只显示简单摘要。
除了检查模块的文档字符串是否最新外，你还可以使用 doctest 来验证测试文件或测试对象中的交互式示例是否按预期工作。这被称为*回归测试*，它确保先前开发和测试过的软件在更改后仍然能正常运行。
你还可以使用 doctest 为包编写教程文档，并辅以大量的输入输出示例。要了解更多信息，请访问 https://docs.python.org/3/library/doctest.xhtml。

##### 在 Spyder 代码分析窗格中检查文档字符串

你可以使用 Spyder IDE 来检查你的文档字符串是否符合既定准则。结果显示在代码分析窗格中（该窗格在第 4 章第 85 页介绍过），以及文本编辑器本身中。

##### 设置 Spyder 偏好设置

要设置 Spyder 以检查文档字符串，请在顶部工具栏上单击 **工具 ▸ 偏好设置**。在“偏好设置”窗口中，单击 **补全和代码检查**。然后，选择 **文档字符串风格** 选项卡。你应该会看到如图 14-2 所示的窗口。确保选中了 **启用文档字符串风格检查** 复选框。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_489_0.png)

**选择用于检查文档字符串的约定** 下拉菜单为你提供了三个选择：PEP 257、NumPy 和自定义。如前所述，PEP 257 是 Python 的官方文档字符串指南，因此我们将在此使用它。

除了 PEP 257，科学界的一些成员使用 NumPy 文档字符串标准 (https://numpydoc.readthedocs.io/en/latest/install.xhtml)。你可以在 https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.xhtml 找到这种风格的示例。

你也可以根据在 http://www.pydocstyle.org/en/stable/error_codes.xhtml 找到的错误代码，选择显示或忽略某些错误。

> **注意**

除了 PEP 257 和 NumPy，还有其他你可以遵循的文档字符串格式。Google 有自己的格式和优秀的风格指南 (https://google.github.io/styleguide/pyguide.xhtml)。你可以在 https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.xhtml 看到这种风格的示例。*此外，reStructuredText 是一种流行的格式，主要与名为 Sphinx 的工具结合使用。Sphinx 使用文档字符串以 HTML 和 PDF 等格式为 Python 项目生成文档。如果你曾经阅读过 Python 模块的文档 (https://readthedocs.org/)，你就见过 Sphinx 的实际应用。*

##### 运行分析

为了了解使用 Spyder 检查文档字符串在实践中如何工作，让我们编写一些文档字符串有问题的代码。打开文本编辑器，输入以下内容，并将其保存为 *test_docs.py*（你可以在上一章的 *oop* Spyder 项目中或在其他地方完成此操作）：

```
class Volcano():
    'A volcano object'
    def __init__(self, name, classification, active):
        """sfsds"""
        self.name = name
        self.classification = classification
        self.active = active

    def erupt(self):
        'lsjljl'
        if self.classification == 'stratovolcano' and self.active is True:
            print("\nRUMBLE!\n")

    def pyroclastic_cloud(self):
        if self.classification == 'stratovolcano' and self.active is True:
            print("\nWHOOSH!\n")

mountain = Volcano('Krakatoa', 'stratovolcano', True)
mountain.erupt()
mountain.pyroclastic_cloud()
```

希望你已经注意到了这里的几个文档错误，但如果没有，别担心，Spyder 会为你找到并标记这些错误。首先，在顶部工具栏上，单击 **源代码**。这将产生如图 14-3 所示的菜单。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_491_0.png)

图 14-3：来自 Spyder 顶部工具栏的“源代码”菜单

确保选中了 **显示文档字符串风格警告** 复选框，然后，在菜单底部，单击 **运行代码分析** 选项（或按 F8 快捷键）。代码分析窗格应该会出现（图 14-4）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_492_0.png)

图 14-4：包含与文档字符串相关消息的代码分析窗格

单击 **约定** 标题旁边的向右箭头 (>) 符号，以展开代码和文档字符串的风格消息。在 *test_docs.py* 示例中，我们缺少两个推荐的文档字符串：一个用于整个程序的，称为模块文档字符串，另一个用于 pyroclastic_cloud 方法。

代码分析窗格中的消息来自代码检查工具，缺乏对文档字符串的细粒度检查。要查看具体的文档错误，请将鼠标悬停在文本编辑器中行号左侧的橙色三角形上（图 14-5）。你会看到多个错误代码及其描述。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_493_0.png)

图 14-5：第 1 行的代码分析消息

关于缺少模块文档字符串的消息重复出现，但错误代码与代码分析窗格中的不同。然后，对于 Volcano 类定义，有消息标记缺少空行、引号使用不正确以及文档字符串末尾需要句点。

如果你将鼠标悬停在第 3 行的三角形上（指的是 `__init__()` 方法），你会看到一个包含类似错误的窗口（图 14-6）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_494_0.png)

图 14-6：第 3 行的代码分析消息

请注意，该工具检查的是摘要描述的*存在*，但不会评估描述的*内容*。像 `"""sfsds"""` 这样无意义的摘要也会通过测试。

Spyder 的代码分析工具是确保你的代码及其文档符合 Python 社区标准的好方法。

### 测试你的知识

- 5. 以下哪项可以帮助你访问文档字符串？
   a. `__doc__` 特殊属性
   b. `help()`
   c. Spyder 帮助窗格
   d. 以上所有

- 6. 导入内置的 `itertools` 模块，并获取其 `product()` 方法的帮助信息。

- 7. 哪些 Python 增强提案提供了关于代码文档的指导？
   a. PEP 248
   b. PEP 8
   c. PEP 549
   d. PEP 257

- 8. 以下哪项使文档字符串可被自动帮助工具访问？
   a. 使用三引号
   b. 描述输入和输出数据类型
   c. 紧跟在 `def` 语句之后
   d. 最后的三引号后跟一个空格

- 9. Spyder 的代码分析工具可以检查你的文档字符串是否符合：
   a. PEP 8 约定
   b. PEP 257 和 Google 约定
   c. PEP 8 和 Google 约定
   d. PEP 257 和 NumPy 约定

- 10. 为第 13 章 `ships.py` 程序中定义的 `Frigate` 类编写一个文档字符串。

### 总结

良好的文档可以最大限度地提高代码的可用性以及其长期的可维护性。在 Python 社区中，编写良好的代码与文档完善的代码是同义词。注释和文档字符串允许你向程序添加人类语言，以填补关于其目的、含义和可用性的任何解释空白。

注释代表用于注释代码或临时注释掉行（使其不运行）的非可执行说明。你应该谨慎使用注释来解释你的意图、记录重要的编程经验教训、提供警告、包含法律信息（如许可证和版权数据）、指定单位等。大多数注释占用单行，或内联放置，并以 # 符号开头。多行注释可以使用三引号以提高可读性。

文档字符串是特殊的三引号字符串，出现在模块顶部或紧跟在 `class` 或 `def` 语句之后。它们为用户提供代码功能和使用方法的概述，你可以使用自动帮助工具访问它们。你应该在每个模块、类、方法和函数中使用文档字符串，并且随着代码的更改，这些文档字符串应保持最新。

各种工具可以帮助你检查文档字符串是否最新且格式良好。使用内置的 `doctest` 模块，你可以在文档字符串中嵌入可测试的用例。这些用例让你可以检查代码更新是否改变了预期行为。它们还可以为新用户提供示例用例。Spyder IDE 包含一个工具，用于根据 PEP 257 和 NumPy 准则检查你的文档字符串。结果显示在代码分析窗格中以及文本编辑器的边距中，紧邻问题行。

# 第三部分
ANACONDA 生态系统

Python 科学生态系统是*健壮的*，这意味着它试图以多种方式满足相同的需求。正如本书引言中所讨论的，这可能导致用户需要应对一个令人困惑的、由各种软件包和工具组成的迷宫。通过 conda 和 conda-forge，你可以获得成千上万个 Python 软件包，很容易就会感到不知所措。

幸运的是，只有少数几个软件包被认为是科学工作所必需的。这些库构成了科学研究的基本 Python 生态系统，如图 III-1 所示（其中包含一些重叠的、辅助性的和竞争性的库，例如 PyCharm 和 Spyder 是通过 Anaconda 提供的类似编程工具）。

这个生态系统的核心是 Python。在图 III-1 中，外圈是 Anaconda，它围绕着 Python 和其他库与工具，帮助你高效地使用它们。在 Python 和 Anaconda 之间有几个环或层，旨在传达某些库是建立在其他库之上的。

最外两圈是帮助你编写代码、运行代码和查看输出的工具。这些包括（现在已经熟悉的）*Jupyter Qt console*、*Jupyter Notebook*、*Spyder* 和 *JupyterLab*。

最内三圈是通过 Anaconda 提供的众多科学和绘图库中的一部分。我们将在第三部分快速浏览其中的许多库，以便你能够熟悉它们的功能、为什么需要它们，以及如何在重叠或竞争的版本之间进行选择。在第四部分，我们将更深入地——尽管不是全面地——探讨其中一些更重要的库。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_498_0.png)

图 III-1：科学研究的基本 Python 生态系统（改编自 https://indranilsinharoy.com/，2013）

## 15
科学库

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_499_0.png)

在本章中，我们将概览用于数学、数据分析、机器学习、深度学习、计算机视觉、语言处理、网络爬虫和并行处理的核心 Python 库（表 15-1）。我们还将探讨一些在竞争产品之间进行选择的指导原则。在后续章节中，我们将更深入地探讨其中几个库的功能，然后将它们应用于实际应用中。

表 15-1 将这些库组织成子类别，列出了它们的网站，并提供了每个库的简要描述。由于这些是流行且在许多情况下成熟的库，你应该可以轻松地在网上和书店找到每个库的更多指导。

表 15-1：Python 必备的 Python 科学库

| 任务 | 库 | 描述 | 网站 |
| :--- | :--- | :--- | :--- |
| 数学和数据分析 | NumPy | 用于数组的数值计算工具 | https://numpy.org/ |
| | SciPy Library | 友好且高效的数值例程 | https://www.scipy.org/ |
| | SymPy | 符号数学/计算机代数工具 | https://www.sympy.org/ |
| | Pandas | 数据操作、分析和可视化工具 | http://pandas.pydata.org/ |
| 机器学习和深度学习 | Scikit-learn | 通用机器学习工具包 | https://scikit-learn.org/ |
| | TensorFlow | 用于深度学习神经网络的符号数学库 | https://www.tensorflow.org/ |
| | Keras | TensorFlow 的更友好封装 | https://keras.io/ |
| | PyTorch | 快速高效的人工神经网络 | https://pytorch.org/ |
| 图像处理 | OpenCV | 实时计算机视觉库 | https://opencv.org/ |
| | Scikit-image | 科学图像处理和分析工具 | https://scikit-image.org/ |
| | Pillow | 基本图像处理工具 | https://python-pillow.org/ |
| 语言处理 | NLTK | 符号和统计语言处理库 | http://www.nltk.org/ |
| | spaCy | 快速生产级语言处理库 | https://spacy.io/ |
| 辅助库 | requests | 用于 HTTP 请求的网络爬虫 | https://pypi.org/project/requests/ |
| | BeautifulSoup | 从 HTML 和 XML 文件中提取文本的工具 | https://www.crummy.com/software/BeautifulSoup/ |
| | re | 用于处理正则表达式的库 | https://docs.python.org/3/library/re.html |
| | Dask | 用于 Python 并行计算的库 | https://dask.org/ |
| | Spark | Dask 的“重量级”大数据替代方案 | https://spark.apache.org/ |

### SciPy 栈

SciPy 开源库栈预装在 Anaconda 上，包括 NumPy、SciPy 库、Matplotlib、IPython、SymPy 和 pandas（图 15-1）。这些库被称为“Python 中数值计算和可视化的基石”，是最常用的科学库之一。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_502_0.png)

在接下来的章节中，我们将从高层次审视这些库。然后，在后面的章节中，我们将更深入地探讨 NumPy、Matplotlib 和 pandas。

#### NumPy

*Numerical Python* 的缩写，NumPy 是 Python 用于执行数值计算的专用库。它支持创建大型多维数组和矩阵，并提供大量高级数学函数来操作这些数组。NumPy 被认为是使用 Python 进行科学计算的基础包，但我也称其为*基础性的*，因为许多其他重要的库，如 pandas、Matplotlib、SymPy 和 OpenCV，都是建立在它之上的。

NumPy 包含大多数涉及数值数据的科学应用所需的数据结构、算法和“粘合剂”。NumPy 中的操作比 Python 标准库中竞争性的功能更快、更高效。掌握 NumPy 知识对于能够使用大多数（如果不是全部）科学 Python 包非常重要，因此我们将在第 18 章更仔细地研究它。

#### SciPy

科学库 *SciPy* 专为数学、科学和工程设计，解决了科学计算中的许多标准问题领域。它建立在 NumPy 之上并对其进行补充，提供了许多用户友好且高效的数值例程，例如用于数值积分、插值、优化、线性代数、统计、快速傅里叶变换、信号和图像处理以及求解微分方程的例程。它扩展了 NumPy 提供的线性代数例程和矩阵分解，并提供了对许多物理常数和转换因子的访问。

#### SymPy

*SymPy* 是一个用于符号数学的开源库。其目标是成为一个功能齐全的*计算机代数系统 (CAS)*。

大多数计算机代数系统发明了自己的语言，而 SymPy 是用 Python 编写和执行的。这使得熟悉 Python 的人更容易使用它。它还允许你将其用作库。因此，除了在交互式环境中使用 SymPy 之外，你还可以将其导入到你自己的 Python 应用程序中，在那里你可以自动化或扩展它。

SymPy 使你能够进行各种符号计算。它可以简化表达式；计算导数、积分和极限；求解方程；处理矩阵等等。它包括用于绘图、打印（包括数学公式或 *LaTeX* 的漂亮打印输出）、代码生成、物理、统计、组合学、数论、几何、逻辑等的包。

欣赏 SymPy 的一个简单方法是考虑无理数 √8，使用 Python 的基本 `math` 库计算：

```
In [1]: import math

In [2]: math.sqrt(8)
Out[2]: 2.8284271247461903
```

输出是一个截断的数值答案，因为 √8 不能用有限的数字表示。使用 SymPy，非完全平方数的平方根默认情况下保持未计算状态；因此，符号结果默认情况下会被符号简化（为 2 × √2）：

```
In [2]: import sympy
    ...: sympy.pprint(sympy.sqrt(8))
Out[2]: 2⋅√2
```

如前所述，SymPy 包含许多有用的方法，例如用于求解方程。例如，求解 *x*² – 2 = 0

### pandas

*Python 数据分析*库是数据科学领域最受欢迎的开源库。简称 *pandas*，它包含旨在简化数据提取、清洗、分析和可视化的数据结构和操作工具。它采纳了 NumPy 的重要部分，并与 SciPy、statsmodels、scikit-learn 和 Matplotlib 等其他库配合良好。

此外，pandas 在处理表格数据和常见数据源（如 SQL 关系数据库和 Excel 电子表格）方面非常有用。它特别适合处理时间索引数据，并集成了基于 Python 核心可视化库 Matplotlib 的绘图功能，使数据可视化变得轻松。

pandas 中最常见的数据结构是 *DataFrame*，一种类似于电子表格的表格格式，包含列、行和数据。你可以从多种类型的输入构建 DataFrame，在以下示例中，我们使用 Jupyter Notebook 从一个列表的列表构建：

```python
import pandas as pd
data = [['Carbon', 'C', 6], ['Nitrogen', 'N', 7], ['Oxygen', 'O', 8]]
df = pd.DataFrame(data, columns=['Element', 'Symbol', 'Atomic #'])
df
```

| | Element | Symbol | Atomic # |
|---|---|---|---|
| 0 | Carbon | C | 6 |
| 1 | Nitrogen | N | 7 |
| 2 | Oxygen | O | 8 |

使用 DataFrame，你就拥有了 Python 中等同于 Excel 电子表格或 SQL 表格的工具。然而，DataFrame 往往更快、更易用、更强大，因为它们是 Python 和 NumPy 生态系统不可或缺的一部分。

pandas 库是科学家们最重要的库之一，正如那个老笑话所说，他们花 80% 的时间寻找和准备数据，剩下的 20% 则在抱怨它！因此，掌握 pandas 至关重要，你将在第 20 章获得一个良好的开端，该章涵盖了一些基础知识。

> **注意**

*其他库正开始挑战 pandas，它们在保持其简单性的同时，解决了一些效率问题，例如无法通过使用多核处理、GPU 处理或集群计算来扩展项目。Modin 提供了 pandas 的完整替代方案，让你在使用 pandas 的同时获得更多优化。Vaex (https://vaex.io/) 通过使用高效的惰性求值和巧妙的内存映射，帮助你在普通硬件上探索和可视化大型数据集。Dask (https://dask.org/) 实现了许多与 pandas 相同的方法，并提供比 Modin 或 Vaex 更多的功能。Dask 使用起来更复杂，但能帮助你处理海量数据集并使用计算机集群来提高处理速度。*

### 通用机器学习库：scikit-learn

数据分析的一部分是构建和验证*预测模型*，这些模型使用已知结果来预测未来结果或解释过去行为。这属于*机器学习*的范畴，而机器学习本身是人工智能的一个分支（图 15-2）。机器学习处理数据集中的模式识别方法，使机器学习算法能够通过经验自动改进。这些算法基于训练数据构建*监督*模型，以及*无监督*模型，后者由模型自行“发现”模式。算法可以使用这些模型进行决策，而无需显式编程。

开源的 scikit-learn 库建立在 NumPy、SciPy 和 Matplotlib 之上。它被认为是 Python 程序员的首选通用机器学习工具包，对于使 Python 成为高效的数据科学工具至关重要。scikit-learn 预装在 Anaconda 中，也易于使用，使其成为机器学习的绝佳入门点。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_507_0.png)

图 15-2：人工智能的一些分支

如图 15-3 所示，scikit-learn 库包含用于预测数据分析的包，包括分类（支持向量机、随机森林、最近邻等）、回归、聚类（k-means、谱聚类等）、降维（主成分分析、矩阵分解、特征选择等）、预处理（特征提取和归一化）以及模型选择（评估指标、交叉验证和网格搜索）。监督和无监督方法都有涉及。你可以在第 20 章了解 scikit-learn 的工作原理。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_508_0.png)

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_508_1.png)

在数字数据集（PCA 降维数据）上进行的 k-means 聚类。质心用白色十字标记。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_508_2.png)

图 15-3：使用 scikit-learn 进行回归、分类和聚类分析的示例（由 https://scikit-learn.org/ 提供）

> **注意**

与 scikit-learn 互补的是一个名为 statsmodels (https://www.statsmodels.org/) 的库，它包含用于经典统计学和经济学的算法。scikit-learn 更关注预测，而 statsmodels 则更侧重于统计推断、p 值和不确定性估计。

### 深度学习框架

深度学习是机器学习的一个分支，它超越了 scikit-learn 中包含的方法。深度学习网络不是通过*旨在*学习的结构化训练集来修改固定模型的参数，而是能够从非结构化或未标记的数据中进行*无监督*学习。因此，深度学习系统模仿了人脑在处理数据和创建模式以用于决策时的非线性工作方式。

这些系统中最著名的是*人工神经网络 (ANNs)*。这些网络通常需要非常复杂的数学运算，涉及数百万到数十亿个参数，只有得益于为电子游戏开发的图形处理单元 (GPU) 的速度和效率才成为可能。示例应用包括自动驾驶汽车和谷歌翻译。

为深度学习设计的 Python 库被称为深度学习*框架*。这些接口抽象了底层算法的细节，允许你使用预构建和优化的组件集合快速轻松地定义模型。在众多可用框架中，三个占主导地位：TensorFlow、Keras 和 PyTorch。

尽管这三个系统仍在不断演进，但它们已经拥有良好的文档、训练集、教程和支持，你可以指望它们都能提供强大的深度学习解决方案。

## **TensorFlow**

最古老、最受欢迎的 Python 深度学习框架是一个名为 *TensorFlow* 的开源库。由 Google 创建以支持其大规模应用，TensorFlow 是一个用于多种机器学习任务的端到端平台。凭借其庞大的用户群、良好的文档以及在所有主要操作系统上运行的能力，TensorFlow 在工业界和学术界、跨多个领域都很受欢迎。你可以在网上找到许多文章来帮助你实现复杂问题的解决方案。你也可以在线完成认证课程。

TensorFlow 非常强大，可以通过将计算分布到数百台多 GPU 服务器上来高效处理大型数据集。它提供了大量功能，包括一个名为 *TensorBoard* 的工具，可帮助你创建易于理解且可从中获取有用分析的精美可视化。

## **Keras**

尽管TensorFlow文档完善并配有操作指南，但它仍被认为是最具挑战性的深度学习框架之一，其界面复杂且学习曲线陡峭。幸运的是，谷歌工程师弗朗索瓦·肖莱（François Challet）编写了另一个库*Keras*，它作为TensorFlow的接口层。虽然现在Keras已成为TensorFlow核心应用程序接口（API）的一部分，但你也可以独立使用Keras。

与TensorFlow一样，Keras是开源的，可在所有平台上运行。与TensorFlow不同的是，Keras用Python编写，因此更用户友好。它专为快速原型设计和在较小数据集上进行快速实验而设计，其轻量级、简洁的界面采用极简主义方法，使得构建可与TensorFlow协作的神经网络变得容易。而且由于Keras可以充当封装器，当你需要使用Keras简单接口中未包含的功能时，总可以“降级”到TensorFlow。

Keras可在CPU和GPU上无缝运行。它主要用于分类、语音识别以及文本生成、摘要和标记。通过最小化操作并使模型易于理解，Keras是初学者的绝佳深度学习工具。

#### PyTorch

*PyTorch*由Facebook的AI研究实验室开发，是TensorFlow的直接竞争对手。PyTorch可在所有平台上运行，最近还整合了*Caffe*——一个在伯克利开发、面向图像处理领域的流行深度学习框架。PyTorch预装在Anaconda中。

PyTorch正成为学术研究的首选框架，尽管它在Facebook、Microsoft和Wells Fargo等行业巨头中仍被广泛使用。它擅长原型设计，非常适合非生产环境的实现项目。其优势包括灵活性、调试能力和较短的训练时间。

与TensorFlow不同，PyTorch被描述为更“原生”地支持Python，使得开发和实现机器学习模型变得容易。其语法和应用非常Python化，并与NumPy等核心库无缝集成。尽管Keras在易用性方面似乎占据优势，特别是对于深度学习新手而言，但PyTorch更快、更灵活，并且具有更好的内存优化。

PyTorch的另一个优势是调试。Keras通过封装各种函数隐藏了构建神经网络的许多细节。这意味着你只需几行代码就能构建人工神经网络。而使用PyTorch，你需要在代码中明确指定更多细节；因此，查找错误变得更加简单。更改权重、偏差和网络层并重新运行模型也更为简单。

总体而言，PyTorch被认为比TensorFlow更易用，但比Keras更难用。TensorFlow的可视化能力也受到更高评价。

### 选择深度学习框架

正如马克·吐温所说：“所有概括都是错误的，包括这一条。”许多个人和项目相关因素会影响你选择哪个深度学习框架。不过，如果你在网上搜索足够多，可以找到一些选择深度学习框架的一般准则：

- 如果你是深度学习新手，考虑Keras，其次是PyTorch。
- 如果你是新手且属于研究社区，考虑PyTorch。
- 如果你是经验丰富的研究员，你可能会更喜欢PyTorch。
- 希望快速即插即用框架的开发者会更喜欢Keras。
- 如果你经验丰富并希望从事行业工作，考虑TensorFlow。
- 如果你处理大型数据集并需要速度和性能，选择PyTorch或TensorFlow。
- 如果调试是关注点，使用PyTorch，因为可以使用标准Python调试器（尽管使用Keras时，由于界面简单，很少需要调试）。
- 如果你需要多后端支持，选择Keras或TensorFlow。
- Keras和TensorFlow提供更多部署选项，并简化模型导出到Web；使用PyTorch时，你必须使用Flask或Django作为后端服务器。
- 对于快速原型设计，使用Keras，其次是PyTorch。
- 如果可视化是优先考虑，选择Keras或TensorFlow。
- 如果你已经在使用Keras或TensorFlow，对深度神经网络使用Keras，对机器学习应用使用TensorFlow。

### 计算机视觉库

计算机视觉是人工智能的一个分支，专注于训练计算机以类似于人类视觉的方式查看和处理数字图像和视频。目标是让计算机从图像中获得对世界状态的高级理解，并返回适当的输出。例如，自动驾驶汽车应检测到你何时偏离车道，并发出警告或自动将汽车转向回来。这需要检测、跟踪和分类图像中的特征。除了自动驾驶汽车，常见应用还包括人脸检测与识别、皮肤癌诊断、事件检测和相机自动对焦。

有不少Python库专门用于计算机视觉和图像处理，但OpenCV、scikit-image和Pillow这三个库应该能轻松满足你的大部分需求。让我们在以下部分快速了解一下它们。

#### OpenCV

OpenCV是Open-Source Computer Vision的缩写，是世界上最流行的开源计算机视觉库。其主要关注实时应用，如在流视频中识别人脸，但它可以完成从简单图像编辑到机器学习应用的所有任务。OpenCV用C++编写以提高速度，但有一个Python封装器，可在Windows、Linux、Android和macOS上运行。

OpenCV具有模块化结构，包含数千种优化算法，包括用于简单图像处理、视频分析、2D特征框架、对象检测、对象跟踪、相机标定、3D重建等的算法。OpenCV将图像转换为高效的NumPy数组，并且由于它是用优化的C/C++编写的，可以利用快速的多核处理。

OpenCV已有20多年历史，拥有庞大且支持性的用户群。许多大公司如Google、Yahoo、Microsoft、Intel、IBM、Sony和Honda都在积极使用OpenCV。得益于其成熟度和流行度，你可以找到许多书籍和在线教程来帮助你使用该库。

#### scikit-image

开源的*scikit-image*库是SciPy的图像处理工具箱。其使命是成为Python中科学图像分析的*参考*库。它预装在Anaconda中。

scikit-image库包含许多用于工业、研究和教育的算法和实用程序。它用Python编写，与OpenCV一样，通过转换原始图片使用NumPy数组作为图像对象。尽管它缺乏一些用于实时图像处理的复杂OpenCV算法，但它仍然包含许多对科学家有用的算法，包括特征和斑点检测。它还包含一些OpenCV没有的算法实现。

该库相当易于使用，文档完善，包含大量示例和用例。所有代码都经过同行评审，质量很高。它为许多机器学习模型提供了一致的接口，使得学习新模型相对容易。它还提供许多选项——带有合理的默认值——用于调整模型以获得最佳性能。你可以在https://scikit-image.org/docs/stable/auto_examples/找到示例库。

#### PIL/Pillow

*Pillow*是*Python图像库（PIL）*的“友好”分支，PIL是Python中最古老的核心图像处理库之一。Pillow可在所有主要操作系统上运行，预装在Anaconda中，主要设计用于基本图像处理。

如果你不需要OpenCV或scikit-image的功能，Pillow因其更轻量和易用而被广泛用于Web项目中的图像转换。它支持大量图像文件类型和预定义的图像增强滤镜，用于锐化、模糊、轮廓化等。平滑处理、边缘检测、尺寸调整、像素操作等。它在自动处理大量图像时尤其有用。

### 选择图像处理库

以下是一些选择图像处理库的建议。这里只考虑开源库。

- 如果你的工作或研究涉及*实时*计算机视觉应用，你需要学习 OpenCV。
- 如果你的数据集包含静态图像和流式视频的混合，你应该同时考虑 OpenCV 和 scikit-image。后者的某些方法和工具可以补充 OpenCV。要查看一个简短的两者如何协同工作的示例，请访问 Adrian Rosebrock 关于检测低对比度图像的教程 (https://www.pyimagesearch.com/2021/01/25/detecting-low-contrast-images-with-opencv-scikit-image-and-python/)。
- 如果你主要处理静态图像，scikit-image 或 Pillow 应该就足够了，并且可以省去 OpenCV 的所有“开销”。在这两者之间，如果你经常处理图像并执行相当复杂的分析和操作，scikit-image 会更合适。
- 对于基本的图像操作，如加载图像、裁剪图像或简单过滤，Pillow 应该就足够了。同样，你可以直接在 NumPy 和 SciPy 的 `ndimage` 模块中实现大量简单操作。

### 自然语言处理库

*自然语言处理 (NLP)* 是语言学和人工智能的一个分支，致力于使计算机能够从书面和口语中获取意义。NLP 的一些常见应用包括语音识别；文本到语音转换；机器翻译；聊天机器人；垃圾邮件检测；分词（称为标记化）；情感分析；光学字符识别 (OCR)，即将手写或印刷文本的图像转换为数字文本；当然，还有亚马逊的 Alexa。

更受欢迎的 NLP 库包括 NLTK、spaCy、Gensim、Pattern 和 TextBlob。NLTK 和 spaCy 都是通用的 NLP 库，将在后续章节中更详细地讨论。其他库，如 Gensim，则更专业化，专注于语义分析（检测词语含义）、主题建模（基于词频统计确定文档含义）和文本挖掘等子领域。

#### NLTK

*自然语言工具包*，简称 *NLTK*，是 Python 中最古老、最强大、最受欢迎的 NLP 库之一。NLTK 是开源的，可在 Windows、macOS 和 Linux 上运行。它于 2001 年作为宾夕法尼亚大学计算语言学课程的一部分而创建，在数十位贡献者的帮助下持续发展和扩展。NLTK 预装在 Anaconda 中。

由于它是由学术研究受众设计并为其服务的，NLTK 功能多样，但对于快节奏的生产环境使用来说可能有点慢。它也被认为有点难学，不过其开发者编写的免费且有用的在线教科书《*使用 Python 进行自然语言处理*》(http://www.nltk.org/book/) 在很大程度上缓解了这个问题。

NLTK 的一个优势是它附带了大量的语料库（文本库）和预训练模型。因此，它可以被视为 NLP 学术研究人员的事实标准库。

#### spaCy

*spaCy* 库比 NLTK 年轻，旨在与 scikit-learn、TensorFlow、PyTorch 等机器学习框架以及 Gensim 等其他 NLP 库良好协作。它被宣传为“工业强度”，意味着它可扩展、经过优化，并且对于生产应用来说非常快。与 NLTK 一样，它拥有出色的文档，并预装了有用的语言模型。它的支持社区不如 NLTK 的大，但增长迅速，有朝一日可能在受欢迎程度上超过 NLTK。

### 选择 NLP 库

尽管 NLP 技术栈中有数十个库，但你只需要了解其中几个就能精通该领域。以下是一些选择 NLP 库的指导原则：

- 如果你在学术界或从事其他研究工作，你可能需要花时间学习 NLTK。
- spaCy 库对于将 NLP 与机器学习模型混合使用很有用。
- 如果你需要高度优化的性能，请考虑 spaCy。
- 如果你计划做的只是抓取网站并分析结果，请考虑 *Pattern* (https://github.com/clips/pattern/)，这是一个具有基本 NLP 功能的专业网络挖掘工具。
- 如果你是初学者或计划在工作中轻度使用 NLP，请考虑 *TextBlob* (https://textblob.readthedocs.io/en/dev/)。TextBlob 是 NLTK 和 Pattern 库的用户友好前端，将两者包装在高级、易于使用的接口中。它适合学习和快速原型设计，随着你信心的增强，你可以添加功能来完善你的原型。
- 如果你对主题建模和统计语义学（分析和评分文档的相似性）感兴趣，你可能需要考虑 *Gensim* (https://radimrehurek.com/gensim/)。Gensim 可以通过将文档流式传输到其分析引擎并增量执行无监督学习来处理非常大的文件大小。其内存优化和快速处理速度是通过使用 NumPy 库实现的。Gensim 是一个专业工具，不适用于通用 NLP。
- 如果你想同时对多种语言执行 NLP，请考虑 *Polyglot* (https://polyglot.readthedocs.io/en/latest/index.xhtml)。

### 辅助库

*辅助库*帮助你使用本章讨论的科学库。这里讨论的库帮助你下载数据、准备数据以供使用，并尽可能快地分析数据。

#### Requests

数据整理（或称数据清洗）是指将数据从其“原始”形式转换为更适合分析的格式的过程。这涉及检查、纠正、重新映射等过程。你可以用之前讨论的 pandas 库完成很多这样的工作，但首先你需要获取数据。

鉴于人类知识的绝大部分都在线可用，你可能需要一种从万维网上拉取数据的方法。请注意，我说的不是简单地从在线数据库下载 Excel 电子表格（这很容易），也不是手动从网页复制粘贴文本。我指的是自动提取和处理内容，这个过程称为网页抓取。让我们看看两个帮助完成此任务的开源库：requests 和 Beautiful Soup，以及第三个帮助你清理和纠正数据的库 re。

流行且值得信赖的 requests 库旨在使超文本传输协议 (HTTP) 请求更简单、更人性化。HTTP 是万维网数据通信的基础，其中超文本文档包含指向其他资源的超链接，用户可以通过例如鼠标点击或在网页浏览器中轻点屏幕轻松访问这些资源。requests 库预装在 Anaconda 中。

让我们看一个例子，你使用 Jupyter Notebook 从一个网站 (http://www.analytictech.com/mb021/mlk.htm) 抓取马丁·路德·金博士的《我有一个梦想》演讲：

```python
import requests

url = 'http://www.analytictech.com/mb021/mlk.htm'
page = requests.get(url)
```

导入 requests 后，你提供 url 地址作为字符串。你可以从要提取文本的网站复制粘贴它。requests 库抽象了在 Python 中发出 HTTP 请求的复杂性。get() 方法检索 url 并将输出分配给一个 page 变量，该变量引用网页为该请求返回的 Response 对象。该对象的 text 属性以可读的文本字符串形式保存网页，包括演讲内容。

此时，数据采用超文本标记语言 (HTML) 格式，这是用于创建网页的标准格式：

#### Beautiful Soup

*Beautiful Soup* 是一个开源的 Python 库，用于从 HTML 和 XML 文件中提取可读数据。它已预装在 Anaconda 中。

让我们在上一节中 requests 返回的 HTML 文件上使用 Beautiful Soup（简称 *bs4*）：

```python
import bs4

soup = bs4.BeautifulSoup(page.text, 'html.parser')
p_elems = [element.text for element in soup.find_all('p')]
speech = ' '.join(p_elems)
print(speech)
```

导入 bs4 后，我们调用 `bs4.BeautifulSoup()` 方法，并将包含 HTML 的字符串传递给它。`soup` 变量现在引用一个 BeautifulSoup 对象，这意味着你可以使用 `find_all()` 方法来定位埋藏在 HTML 文档段落标签（`<p>`）之间的演讲内容。这会生成一个列表，你可以通过用空格（' '）连接段落元素，将其转换为连续的文本字符串。以下是（截断的）打印结果：

我很高兴今天能与你们一起参加这个活动，它将作为我国历史上最伟大的自由示威活动而载入史册。一百年前，一位伟大的美国人签署了《解放黑人奴隶宣言》，今天我们就是站在他的象征性身影之下。这项重要的法令犹如一座伟大的希望灯塔，向——节略——

你现在拥有了可以轻松阅读并使用 Python 的众多语言处理工具进行分析的文本。

#### 正则表达式

无论你从哪里获取原始数据，它都可能包含拼写错误、格式问题、缺失值以及其他阻碍你立即使用它的问题。你需要以某种方式处理它，例如重新格式化、替换或删除某些部分，并且你希望*批量*进行。幸运的是，*正则表达式*为你提供了各种各样的工具来解析原始文本并执行这些任务。

正则（或*有理*）表达式，通常简称为 *regex*，是指定*搜索模式*的字符序列。如果你曾经在文本编辑器中使用过“查找”或“查找和替换”操作，你可能对这些模式很熟悉。使用模式匹配，正则表达式可以帮助你从不需要的文本中分离和提取你想要的文本。

正则表达式可以完成那些通常你会委派给助理或技术人员的繁琐但重要的事情。例如，它可以扫描文本以查找与你研究领域相关的信息。如果你是一名对地震感兴趣的地震学家，你可以编写程序来扫描新闻源以获取有关这些事件的报告，抓取数据，格式化它，并将其存储在数据库中。

Python 有一个名为 re 的内置模块，你可以用它来处理正则表达式。让我们看一个例子，你在文本中搜索 10 位数的电话号码。在这个数据库中，人们以多种方式输入电话号码，例如将区号放在括号中、使用破折号、使用空格等，但你希望使用没有空格的 10 个连续数字。以下是 re 和 Python 如何帮助你提取和格式化这些数字：

```python
import re

data = 'My phone number: (601)437-4455, also my number: (601) 437-4455, \n        again my number: 601-437-4455, still my number: 601.437.4455'

nums = re.findall(r'[\(]?[1-9][0-9\ \.-\(\)]{10,}[0-9]', data)

print(nums)
```

导入 re 并输入数据后，你分配一个名为 `nums` 的变量，并调用 `re.findall()` 方法。这个看似复杂的语法看起来像某种代码（双关语），就像任何代码一样，你必须知道关键。不深入细节，你基本上是在告诉 `findall()` 方法以下内容：

- 匹配的文本字符串可能以 ( 符号或数字 1 到 9 开头 `[\(]?[1-9]`。
- 中间可以有数字、空格、句点、破折号或括号 `[0-9\ \.\-\(\)]`。
- 匹配的字符串必须包含至少 10 个字符 `{10,}`。
- 最后，它必须以 0 到 9 之间的数字结尾 `[0-9]`。

这第一次尝试找到了所有输入的号码：

```
['(601)437-4455', '(601) 437-4455', '601-437-4455', '601.437.4455']
```

接下来，你需要使用 `re.sub()` 方法删除非数字字符，该方法用你提供的字符替换目标字符。`^` 告诉方法查找除 0 到 9 之间的数字以外的所有内容，并用空字符串（由 `''` 表示）替换它们：

```python
nums_nospace = re.sub('[^0-9]', '', str(nums))
print(nums_nospace)
```

这会产生一个连续的数字字符串：

```
6014374455601437445560143744556014374455
```

现在你可以使用列表推导式来遍历这个字符串，并提取你想要的 10 位数组合：

```python
phone_list = [nums_nospace[x:x+10] for x in range(0, len(nums_nospace), 10)]
print(phone_list)
```

这会生成一个符合你所需格式的数字（作为字符串）列表：

```
['6014374455', '6014374455', '6014374455', '6014374455']
```

这个简单的例子既展示了正则表达式的强大功能，也展示了其语法的令人生畏之处。事实上，正则表达式可能是 Python 中最不符合 Python 风格的东西。幸运的是，由于几乎每个人都在语法上挣扎，所以有很多工具、教程、书籍和备忘单可以帮助你使用它。

你可以在 https://docs.python.org/3/howto/regex.xhtml 和 https://realpython.com/regex-python/ 找到很好的“如何做”教程。Al Sweigart 的书《Python 编程快速上手——让繁琐工作自动化》第二版（No Starch Press，2019）的第 7 章提供了使用正则表达式进行模式匹配的高级概述，而 Jeffrey Friedl 的《精通正则表达式》（O'Reilly，2006）则深入探讨了它们。你可以在网上很多地方找到带有示例的备忘单，包括 https://learnbyexample.github.io/python-regex-cheatsheet/。其他网站如 https://regexr.com/ 和 https://www.regexpal.com/ 让你可以尝试正则表达式以了解它们的工作原理。

如果你必须处理大量文本，正则表达式将大大减少你需要编写的代码量，为你节省时间和精力。稍加努力，你就能完全掌握你的数据，解决问题，并自动化那些你可能从未意识到可以自动化的事情。

#### Dask

*Dask* 是一个用 Python 编写的开源并行计算库。它的开发是为了将 Python 生态系统库（如 pandas、NumPy、scikit-learn、Matplotlib、Jupyter Notebook 等）从单台计算机扩展到多核机器和分布式集群。Dask 已预装在 Anaconda 上。

为了理解 Dask 提供的好处，让我们先谈谈术语。*线程*是可以由调度器独立管理的最小的可编程指令序列。*并行处理*是指将计算任务的不同部分——线程——分配给两个或更多的处理器，以加速程序执行。

过去，计算机的中央处理单元（CPU）只有一个微处理器，或称*核心*，一次执行一步代码，就像军队单列行军一样。如今，计算机至少配备双核 CPU，由一个包含两个完整微处理器的芯片组成，它们共享一条通往内存和外围设备的路径。高端工作站可以有八个或更多核心。因此，理论上，你的程序不再需要单列行军文件；它们可以并行运行。也就是说，如果存在非依赖线程，它们可以同时运行，从而节省大量时间。

但Python在并行计算方面存在局限性。尽管现在的计算机拥有多个CPU，Python却使用*全局解释器锁（GIL）*来提升单线程性能，其机制是同一时间只允许一个线程执行。这阻碍了利用多个CPU核心进行更快速计算。

借助Dask，你可以使用Python，在多核机器上本地执行并行计算，或在数千台机器上远程执行。Dask还能高效地完成这些任务，因为它同时管理内存。为了保持较低的内存占用，它将大型数据集存储在磁盘上，并复制数据块进行处理。它还会在中间值生成后尽快将其丢弃。因此，Dask允许在笔记本电脑上处理100GB及更大的数据集，在工作站上处理超过1TB的数据集。

Dask由两部分组成：分布式数据结构（其API类似于pandas DataFrame和NumPy数组）和任务图绘制器/调度器（图15-4）。它实现了许多与pandas相同的方法，这意味着在许多情况下它可以完全替代pandas。Dask还提供了NumPy和scikit-learn的替代方案，并且能够扩展*任何*Python代码。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_522_0.png)

图15-4：Dask集合生成由调度器执行的图（由https://dask.org/提供）。

Dask会为你的项目增加额外的复杂性，因此你主要应在拥有海量数据集并需要使用集群计算时才使用它。Dask的文档非常出色，并且网上有许多教程可以帮助你使用这个库。

> 注意

你可能听说过Apache Spark，这是一个比Dask更成熟、“更重量级”的替代方案，它已成为大数据企业领域中占主导地位且备受信赖的工具。它是一个一体化项目，拥有自己的生态系统，主要用Scala编写，并对Python提供部分支持。你可以在https://docs.dask.org/en/latest/spark.xhtml找到这两个库的比较。总的来说，如果你已经在使用Python及相关库（如NumPy和pandas），你可能会更倾向于使用Dask。

### 总结

Python通过其易于使用的核心语言以及构建于其上的众多库来支持科学工作。这些包不仅免费，而且由于庞大而活跃的用户社区，它们还非常健壮、可靠且文档齐全。

你了解了一些最重要和最流行的科学库，包括用于数值和数组计算的NumPy和SciPy；用于数据分析的pandas；用于机器学习的scikit-learn；用于神经网络的Tensorflow、Keras和PyTorch；用于计算机视觉的OpenCV；以及用于语言处理的NLTK。在第16章和第17章，我们将介绍处理地理数据和创建可视化的库。在第18、19、20和21章，我们将深入探讨NumPy、Matplotlib、pandas和scikit-learn。

# 16
## 信息可视化、科学可视化和仪表板库

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_524_0.png)

数据可视化是科学不可或缺的一部分。人类天生是视觉动物，以图形方式查看数据比阅读一长串字符串或数字更高效、更直观。有效的图表有助于你清理、准备和探索数据。你可以用它们来揭示异常值和虚假样本、识别模式以及比较数据集。也许最重要的是，它们帮助你与他人清晰沟通，并以易于理解的方式传达你的想法。难怪图形被称为“沟通的巅峰”。

数据可视化是一个非常广泛的类别，涵盖了从用于数据探索和报告的简单图表，到实时运行的复杂交互式Web应用程序的所有内容。使用Python，你可以轻松覆盖这一范围。事实上，在创建图形方面，Python可以说是“幸福的烦恼”。拥有超过40种不同的绘图库，总有一款适合你。但这也是问题的一部分。

在Python的绘图API中摸索是令人筋疲力尽的。用户可能会被所有选择所淹没，这些选择涵盖了广泛的功能，既有独特的也有重叠的。因此，他们通常更专注于学习API，而不是他们的真正工作：探索数据。事实上，本书的灵感就来源于与其他科学家的交谈，他们正是被这个问题所困扰。

Python绘图库的另一个问题是，绝大多数库都要求你编写代码来创建最简单的可视化。与Tableau或Excel等软件相比，后者只需点击几下鼠标，无需用户费太多脑力，就能生成合理、美观的图表。

幸运的是，许多用户有相似的需求，通过一点前瞻性思考，你可以避免走上次优的道路。通常，这涉及选择一个高级工具，该工具通过提供一个更简单的API（通常基于现有工具构建），简洁而方便地涵盖最常见的任务。

在接下来的章节中，我们将广泛介绍一些Python最受欢迎和最有用的绘图及仪表板库。然后，我们将回顾一些逻辑问题，这些问题应该能帮助你选择最适合你需求的绘图库。

> 注意
本章中的绘图示例旨在演示代码的复杂性和生成的图表类型。你不需要运行这些代码片段，因为讨论的许多库并未随Anaconda预装。但如果你确实想自己测试，可以在产品网页上找到安装说明。我建议你将它们全部安装在一个专用的conda环境（参见第2章）中，而不是将它们全部放入你的基础环境。

### 信息可视化和科学可视化库

我们可以将可视化分为三大类：*信息可视化（InfoVis）*、*科学可视化（SciVis）*和*地理可视化（GeoVis）*（图16-1）。信息可视化（InfoVis）是指数据的二维或简单三维静态或交互式表示。常见的例子是统计图，如饼图和直方图。科学可视化（SciVis）是指对物理位置数据的图形表示。这些可视化旨在提供对数据的洞察，特别是当通过新颖和非常规手段研究数据时。例子包括磁共振成像（MRI）和湍流流体流动的模拟。地理可视化（GeoVis）是指通过静态和交互式可视化分析地理空间（地理位置）数据。例子包括卫星图像和地图创建。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_526_0.png)

图16-1：三大可视化类别及示例

表16-1列出了一些Python中更重要的信息可视化和科学可视化绘图库。在转向仪表板库之前，我们将在接下来的章节中更仔细地研究其中一些库。然后，在第17章，我们将对地理可视化库重复此过程。

表16-1：Python主要的信息可视化和科学可视化库

| 类型 | 库 | 描述 | 网站 |
|---|---|---|---|
| 信息可视化 | Matplotlib | 出版级质量的二维和简单三维图表 | https://matplotlib.org/ |
| | seaborn | Matplotlib的封装，用于更简单、更美观的图表 | https://seaborn.pydata.org/ |
| | pandas | Matplotlib的封装，用于轻松绘制DataFrame | http://pandas.pydata.org/ |
| | Altair | 用于小型数据集的简单易用的二维图表 | https://altair-viz.github.io/ |
| | ggplot | 与pandas配合使用的简单“图形语法”图表 | https://yhat.github.io/ggpy/ |
| | Bokeh | 用于大型或流式数据集的Web交互工具 | https://bokeh.org/ |
| | Chartify | Bokeh的封装，用于更轻松的图表绘制 | https://github.com/spotify/chartify/ |
| | Plotly | 用于Web应用程序的动态、交互式图形 | https://plotly.com/python/ |
| | HoloViews | 可被许多库使用的可视化数据结构 | http://holoviews.org/ |
| | hvPlot | 基于HoloViews/Bokeh构建的简单交互式绘图库 | https://hvplot.holoviz.org/ |

| 类型 | 库名 | 描述 | 网站 |
|---|---|---|---|
| | Datashader | 用于光栅化海量数据集以便于可视化的工具 | https://datashader.org/ |
| | VTK | 用于3D计算机图形的可视化工具包 | https://vtk.org/ |
| 科学可视化 | Mayavi | 具有交互性的3D科学可视化工具 | https://docs.enthought.com/mayavi/ |
| | ParaView | 具有交互性的3D科学可视化工具 | https://www.paraview.org/ |

> **注意**

*如果你好奇我们是如何陷入这种局面的，花几分钟看看James Bednar的博文“Python数据可视化2018：为什么有这么多库？”（https://www.anaconda.com/blog/python-data-visualization-2018-why-so-many-libraries/）。你还应该看看他的电子书《Python数据可视化》以及PyViz网站（https://pyviz.org/），这些资源旨在帮助用户根据自身需求选择最佳的开源Python数据可视化工具，其中包含链接、概述、比较、示例和详尽的工具列表。*

## **Matplotlib**

*Matplotlib*库是一个开源的、全面的库，用于在Python中创建出版物质量的静态、动画和交互式可视化。这些主要是2D图表，如条形图、饼图、散点图等，尽管也可以进行一些3D绘图（图16-2）。Matplotlib已有近20年的历史，旨在为早期版本的Python提供类似MATLAB的熟悉界面。MATLAB是一种专有的科学编程语言，其流行度已被Python取代。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_529_0.png)

Matplotlib的重点是创建用于出版物的静态图像，以及用于数据探索和分析的交互式图形。这些交互式图形使用像Qt这样的GUI工具包，而不是Web应用程序。该库随Anaconda预装。

Matplotlib是Python可视化的王者、元老和巨头。它是一个庞大、全面的库，许多替代产品都构建在它之上，就像其他库构建在NumPy之上（包括Matplotlib）一样。同样，像pandas这样的库的内部可视化工具也利用了Matplotlib的方法。

Matplotlib的座右铭是“让简单的事情变得简单，让困难的事情变得可能”。它适用于所有操作系统，并处理所有常见的图像格式。它功能广泛，允许你构建几乎任何你能想象到的图表，并且由于Matplotlib和IPython社区之间的协作，它与pandas、NumPy和scikit-learn等其他流行的科学库非常兼容。

Matplotlib是一个强大但低级的绘图引擎。这意味着你有很大的灵活性和选项，可以通过逐个组件地组装来精确控制绘图。但这种自由伴随着复杂性。当创建超出简单图表的内容时，你的代码可能会变得丑陋、密集和乏味。

Matplotlib API的不友好性在一定程度上被其流行度和成熟度所抵消。简单的在线搜索就能找到几乎任何你想要制作的图表的示例代码。它最大的资源无疑是Matplotlib *gallery*（https://matplotlib.org/gallery/index.xhtml/），这是一个包含大量图表制作代码食谱的“烹饪书”。

Matplotlib的其他问题在于其图表的外观和“可探索性”。虽然Matplotlib图表具有缩放、平移、保存和显示光标*位置*等交互功能（图16-3），但与更现代的库直接提供的功能相比，它们有些过时。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_530_0.png)

图16-3：外部Qt窗口中的Matplotlib图（左）与Jupyter notebook内联图（右）

默认情况下，Matplotlib的交互性设计为在*外部*窗口中工作，而不是在与代码相同的屏幕上*内联*工作。你可以在Jupyter Notebook和JupyterLab中强制内联交互，但结果可能会出错。例如，“保存”按钮可能只是打开一个空白网页，而不是下载图表。其他库还提供更智能的光标悬停功能，可以显示关于已发布数据的自定义信息。

作为Matplotlib主导地位和实用性的证明，许多外部包扩展或构建在Matplotlib功能之上（参见*https://matplotlib.org/3.2.1/thirdpartypackages/*）。其中两个，*mpldatacursor*和*mplcursors*，允许你仅用几行代码就为图表添加*一些*交互式数据光标功能。

同样，有一些附加可视化工具包在底层依赖于Matplotlib。其中最重要的是*seaborn*，它旨在简化绘图并生成比Matplotlib默认设置更具吸引力的图表。seaborn和pandas都是Matplotlib的包装器，这让你可以用更少的代码访问Matplotlib的一些方法。

## **seaborn**

*seaborn*库是一个免费的、开源的可视化库，构建在Matplotlib之上。它提供了一个更高级（即更易于使用的）接口，用于绘制吸引人且信息丰富的*统计*图形，如条形图、散点图、直方图等。它还内置了密度估计器、置信区间和回归函数。不足为奇的是，它与pandas和NumPy中的数据结构集成得很好。Seaborn随Anaconda预装。

seaborn的目标是通过使用面向数据集的绘图函数，使可视化成为探索和理解数据的核心部分。它使默认图表更具吸引力，并支持构建复杂的可视化。它通过使用高级多图网格和不同的调色板来帮助揭示数据模式（访问*https://seaborn.pydata.org/examples/index.xhtml*查看一些示例）。

seaborn旨在与pandas中流行的DataFrame对象良好协作，你可以轻松地将列名分配给绘图轴。它也被认为比Matplotlib更适合制作多维图表。

在下面的示例中，最后一行代码生成了一个吸引人的散点图，包括一条带有95%置信区间的线性回归线、边际直方图和分布：

```
import seaborn as sns
tips = sns.load_dataset('tips')
sns.jointplot(data=tips, x='total_bill', y='tip', kind='reg');
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_532_0.png)

seaborn最好的功能之一是*pairplot*。这种内置的图表类型让你可以在一个图中探索整个数据集中的成对关系，并可以选择查看直方图、分层核密度估计、散点图等。下面是一个使用Palmer群岛数据集创建的pairplot示例，用于识别企鹅物种。数据作为pandas DataFrame加载（有关pandas库的概述，请参见第15章中的pandas部分）。

```
import seaborn as sns
penguins = sns.load_dataset('penguins')
sns.pairplot(data=penguins, hue='species', markers=['o', 'X', 's']);
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_533_0.png)

另一种内置图表类型*stripplot*，是一个其中一个变量是分类变量的散点图。它非常适合比较企鹅物种之间的喙长：

```
sns.set_theme(style='whitegrid')
strip = sns.stripplot(x='bill_length_mm', y='species', data=penguins);
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_534_0.png)

与Matplotlib不同，seaborn允许你在绘图操作*期间*操作数据。例如，你可以通过在`barplot()`方法内调用内置的长度函数（`len`）来计算企鹅数据集中体重样本的数量：

```
bar = sns.barplot(data=penguins, x='species', y='body_mass_g', estimator=len)
bar.set(xlabel='Penguin Species', ylabel='Number of Samples');
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_534_1.png)

让我们看看使用seaborn自定义图表有多容易。表16-2列出了受COVID-19影响最严重的10个国家（基于（基于病例数量）大致在病毒传播的第一年。致死率列列出了每100例确诊病例中的死亡人数。每10万人死亡数列则根据国家总人口计算死亡人数。

**表 16-2：** COVID-19 统计数据

| 国家 | 地区 | 病例数 | 死亡数 | 每10万人死亡数 | 致死率 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 美国 | 北美 | 31,197,873 | 562,066 | 171.80 | 0.018 |
| 印度 | 亚洲 | 13,527,717 | 170,179 | 12.58 | 0.013 |
| 巴西 | 拉丁美洲 | 13,482,023 | 353,137 | 168.59 | 0.026 |
| 法国 | 欧洲 | 5,119,585 | 98,909 | 147.65 | 0.019 |
| 俄罗斯 | 亚洲 | 4,589,209 | 101,282 | 70.10 | 0.022 |
| 英国 | 欧洲 | 4,384,610 | 127,331 | 191.51 | 0.029 |
| 土耳其 | 中东 | 3,849,011 | 33,939 | 41.23 | 0.009 |
| 意大利 | 欧洲 | 3,769,814 | 114,254 | 189.06 | 0.030 |
| 西班牙 | 欧洲 | 3,347,512 | 76,328 | 163.36 | 0.023 |
| 德国 | 欧洲 | 3,012,158 | 78,500 | 94.66 | 0.026 |

来源：https://coronavirus.jhu.edu/data/mortality

让我们将表 16-2 保存为逗号分隔值（.csv）文件，并使用 seaborn 来查看死亡人数、每10万人死亡数和致死率之间的关系：

```python
import pandas as pd
import seaborn as sns

sns.set_style('whitegrid')
df = pd.read_csv('johns_hopkins_covid_stats_apr_2021.csv')
scatter = sns.scatterplot(data=df,
                          x='Deaths',
                          y='Deaths/100K Popl',
                          hue='Country',
                          style='Country',
                          size='Fatality Rate',
                          sizes=(50, 200))
scatter.legend(loc='center right', bbox_to_anchor=(1.4, 0.5), ncol=1);
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_536_0.png)

导入 pandas 和 seaborn 后，你设置了绘图的样式，使其具有带网格线的白色背景。然后，以 .csv 格式的数据被加载为名为 df 的 pandas DataFrame。创建散点图（scatter）只需一条命令。标记的颜色（hue）和形状（style）基于国家，其大小反映了致死率，大小范围为 50 到 200。最后，你创建了图例并调用了绘图。注意，通过使用表 16-2 中的 DataFrame 列名，代码易于阅读和理解。

尽管 seaborn 是 Matplotlib 之上的一个抽象层，但它提供了对底层 Matplotlib 对象的访问，因此你仍然可以对绘图进行精确控制。当然，你需要在一定程度上了解 Matplotlib，才能以这种方式调整 seaborn 的默认设置。

Seaborn 绘图被认为比 Matplotlib 生成的绘图更具吸引力，因此更适合出版物和演示文稿。如果你想要的是使用更简单代码和更好默认设置制作的静态图像，这是一个不错的选择。

> **注意**

即使你选择使用 Matplotlib 而不是 seaborn 封装器，你仍然可以导入 seaborn 并使用其主题来改善绘图的视觉外观。示例请参见 https://www.python-graph-gallery.com/106-seaborn-style-on-matplotlib-plot 和 https://seaborn.pydata.org/generated/seaborn.set_theme.xhtml?highlight=themes。

#### pandas 绘图 API

上一章讨论的 pandas 库有自己的绘图 API，`Pandas.plot()` (https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.xhtml)。这个 API 已经成为创建二维图表的事实标准，因为它可以使用 Matplotlib 和许多其他库作为其绘图后端。这使得学习一套使用 pandas 的绘图命令，然后将其应用于各种库以创建静态或交互式绘图成为可能。

使用 pandas 绘图可以说是使用 Python 创建可视化最简单的方法。它特别擅长用于数据探索的快速“一次性”绘图。让我们来看一下：

```python
import pandas as pd

female_ht_vs_wt = {'height': [137, 152, 168, 183, 198, 213],
                   'weight': [31.2, 45.2, 58.8, 72.3, 85.5, 108.3]}
df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
df.plot.bar('weight');
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_538_0.png)

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_538_1.png)

导入 pandas 并创建一个包含女性身高与体重测量数据的 Python 字典后，我们将字典转换为 pandas DataFrame。最后两行代码可以立即构建两个绘图！还有什么比这更简单的呢？

这些绘图非常朴素，缺乏任何交互性，但别担心，pandas 可以与其他绘图库很好地协作。只需稍加努力，你就可以切换到替代绘图工具以获得额外功能。通过将 pandas 的绘图后端更改为 HoloViews（我们稍后将讨论的一个库），你可以生成一个交互式绘图，允许你缩放、平移、保存，并将光标悬停在点上以查看其值。以下是代码及其结果的示例：

```python
import pandas as pd

pd.options.plotting.backend = 'holoviews'
female_ht_vs_wt = {'height': [137, 152, 168, 183, 196, 213],
                   'weight': [31.2, 45.2, 58.8, 72.3, 84.5, 108.3]}
df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_539_0.png)

请注意，尽管更改了绘图库，但你不需要更改原始绘图代码中的任何一行。要查看 Pandas .plot() API 的其他一些替代方案，请参见 https://pyviz.org/high-level/index.xhtml#pandas-plot-api/。

#### Altair

Altair 是一个开源的 Python 统计可视化库，与 pandas DataFrame 紧密结合。它在寻求快速可视化小型数据集方法的人群中很受欢迎。

Altair 自动处理许多绘图细节，让你专注于你想做什么，而不是“如何做”的按钮操作部分。就像上一节中女性身高与体重的例子一样，你只需要将数据列链接到编码通道，例如 x 轴和 y 轴，即可创建绘图。但这种易用性也带来了一些缺点。这些绘图不如在 Matplotlib 中制作的绘图可定制，并且没有 3D 绘图功能。

另一方面，所有 Altair 绘图都可以实现交互，这意味着你可以缩放、平移、突出显示绘图区域、使用选定数据更新关联图表、启用*工具提示*（允许你将光标悬停在点上以获取详细信息）等等。Altair 可视化需要 JavaScript 前端来显示图表，因此应与 Jupyter notebooks 或支持 notebook 的集成开发环境（IDE）一起使用。

与 Matplotlib 和其他*命令式*绘图库（它们逐步构建绘图，没有中间阶段）不同，Altair 本质上是*声明式*的，并生成一个 JSON 格式的绘图对象，从中可以重建绘图。JSON 是 JavaScript Object Notation 的缩写，是一种使用人类可读文本存储和传输数据对象的文件和数据交换格式。因此，Altair 生成的不是由像素组成的绘图，而是由数据加可视化规范组成的绘图。

因为声明式绘图对象存储你的数据和相关元数据，所以在绘图渲染命令期间操作数据或将其与其他数据并排或叠加可视化变得很容易。这也可能导致非常大的可视化文件大小或整个数据集存储在你的 Jupyter notebook 中。尽管有一些解决方法可以帮助你管理内存和性能问题，但该库的文档建议绘制不超过 5,000 行数据（参见 *https://altair-viz.github.io/user_guide/faq.xhtml#altair-faq-large-notebook/*）。

使用 **JSON** 的另一个缺点是，如果与不受信任的服务或不受信任的浏览器一起使用，它可能会被篡改。这可能会使托管的 Web 应用程序容易受到各种攻击。

#### Bokeh

*Bokeh* 是一个开源可视化库，支持从非常大或流式数据集创建交互式、Web 就绪的绘图。Bokeh（发音为“BO-kay”）接受使用 Python 定义的绘图，并使用 HTML 自动在 Web 浏览器中渲染它们。

#### Plotly

Plotly 是一个基于 Web 的开源工具包，用于创建交互式、出版级质量的图形。它与 Bokeh 类似，都能构建交互式图表，并从 Python 生成所需的 JavaScript。同时，与 Bokeh 和 Matplotlib 一样，Plotly 是一个核心 Python 库，许多更高级的库都建立在它之上。

Plotly 图表以 JSON 数据格式存储。这使得它们具有可移植性，并且可以使用其他编程语言（如 R、Julia、MATLAB 等）的脚本来读取。其基于 Web 的可视化可以在 Jupyter notebook 中显示，保存为独立的 HTML 文件，或集成到 Web 应用程序中。由于 Plotly 使用 JSON，它面临着与 Altair 类似的内存和安全问题（参见第 429 页的“Altair”）。

与 Matplotlib 和 seaborn 不同，Plotly 专注于在 Python 中创建动态、交互式的图形，以便嵌入到 Web 应用中。你可以创建基本图表，以及更独特的等高线图、树状图和 3D 图表（图 16-5）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_542_0.png)

图 16-6 展示了一个 3D 网格图的示例。你甚至可以在图例和标题中显示 LaTeX 公式。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_543_0.png)

图 16-6：在 Plotly/Dash 中绘制为 3D 网格图的凉鞋

Plotly 还支持滑块、过滤器以及鼠标悬停和点击事件。只需几行代码，你就可以创建吸引人的交互式图表，这在探索数据集时能节省时间，并且易于修改和导出。该工具包还允许多个数据源的复杂可视化，这与 Tableau 等产品形成对比，后者每个图表只接受一个数据表作为输入。

Plotly 是用 JavaScript 编写的，并驱动着 *Dash* (https://dash.plotly.com/introduction)，这是一个用于构建 Web 分析应用程序（称为仪表板）的开源 Python 框架。Dash 构建在 Plotly.js 之上，极大地简化了在 Python 中构建高度定制化仪表板的过程。这些应用程序在 Web 浏览器中渲染，可以部署到服务器并通过 URL 共享。Dash 是跨平台且支持移动设备的。我们将在第 445 页的“仪表板”中进一步介绍 Dash。

Plotly 还附带了一个更高级、更直观的 API，称为 *Plotly Express* (https://plotly.com/python/plotly-express/)，它提供了简写语法，可以一次性创建完整的图表。它有超过 30 个函数用于创建不同类型的图形，每个函数都经过精心设计，尽可能保持一致且易于学习，让你可以在整个数据探索过程中轻松地从散点图切换到条形图，再到旭日图等。因此，Plotly Express 是使用 Plotly 创建常见图表的推荐起点。

Plotly Express 图表易于设置样式，从而实现真正有用的功能。假设你想查看二十年间的月度降雨总量，并比较八月和十月与其他月份的情况。使用 Plotly Express，你可以轻松地突出显示这些月份的线条，使它们脱颖而出。借助交互式工具栏，你可以切换参考线和悬停功能来查询数值（图 16-7）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_544_0.png)

*图 16-7：带有突出显示线条、参考线和悬停框的 Plotly Express 折线图*

Plotly Express 的另一个有用特性是图例是“活的”。单击图例中的某个类别一次，你会暂时将其从图表中移除。双击它，所有其他线条将消失，只留下该类别。图 16-8 中的八月（Aug）类别就是这样处理的。你甚至可以为图表制作动画，以查看事物随时间的变化。这是理清令人困惑的“意大利面条”式图表的好方法！

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_545_0.png)

图 16-8：双击图例类别会移除其他数据，从而隔离该类别。

让我们重新审视 COVID-19 数据集，该数据集记录了病毒传播第一年的死亡率统计数据。你会希望将以下代码和结果与第 427 页的 seaborn 示例进行比较。

```python
import pandas as pd
import plotly.express as px

df = pd.read_csv('johns_hopkins_covid_stats_apr_2021.csv')
fig = px.scatter(data_frame=df,
                 x='Deaths',
                 y='Deaths/100K Popl',
                 color='Country',
                 size='Fatality Rate',
                 text='Country')
fig.update_layout(showlegend=False)
fig.show()
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_546_0.png)

与之前的 seaborn 代码一样，它非常易读且易于理解。同时请注意，Plotly Express 有一个特定的参数 `data_frame`，这让你毫无疑问地知道它是为处理 pandas 而构建的。

这里一个很好的特性是，你可以轻松地将国家名称放置在标记上方，让你可以使用一致的标记形状以便于大小比较。你不会得到像 seaborn 那样的自动“大小”图例，但 Plotly Express 通过自动支持鼠标悬停事件来弥补这一点，如图中英国的数据所示。

Plotly Express 的另一个有用特性是*分面图*，它允许你按地理区域查看之前的散点图：

```python
# --snip--
fig = px.scatter(data_frame=df,
                 x='Deaths',
                 y='Deaths/100K Popl',
                 color='Country',
                 size='Fatality Rate',
                 text='Country',
                 facet_col='Region')
fig.update_layout(showlegend=False)
fig.show()
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_547_0.png)

我们通过向 `px.scatter()` 方法添加一个参数 ❶ 实现了这一点。

Plotly Express 主要为探索性数据分析而设计。你的数据必须采用非常特定的格式（它针对 pandas DataFrame），你自定义图表的总体能力有限，并且你可能难以将可视化放入演示文稿中。为了能够完成你可能想做的一切，你将需要偶尔使用完整的 Plotly API，或者将 Plotly Express 与 Matplotlib 或 seaborn 等其他库结合使用。

还有一个围绕 Plotly 的独立第三方包装库，称为 *cufflinks* (https://github.com/santosjorge/cufflinks/)，它提供了 Plotly 和 pandas 之间的绑定。这有助于你使用 `Pandas.plot()` 接口从 pandas DataFrame 创建图表，但输出为 Plotly 格式。

Plotly 和 Plotly Express 都便于直接从 pandas DataFrame 构建用于 Web 的图表。你在 Jupyter notebook 中创建的图表基本上可以复制并粘贴到 Dash 应用中，以快速实现仪表板。你可以在 https://plotly.com/python/scientific-charts/ 查看一些使用 Plotly 构建的科学图表示例。

#### HoloViews

HoloViews 是一个开源库（请注意，我并未称其为*绘图*库），旨在通过抽象绘图过程来简化可视化。HoloViews 通过提供一组声明式绘图对象，使数据交互式可视化变得更加容易，这些对象存储您的数据及其关联的元数据。其目标是支持科学研究的整个生命周期，从初步探索到发表，再到工作的重现和新的扩展。

HoloViews 允许您将各种容器类型组合成数据结构，以可视化地探索数据。一些示例容器类型包括：*Layout*，用于将元素作为独立子图并排显示；*Overlay*，用于将元素相互叠加显示；以及 *DynamicMap*，用于动态绘图，可自动更新并响应用户交互。要了解 DynamicMap 容器，请查看 https://holoviews.org/user_guide/Streaming_Data.xhtml 和 https://holoviews.org/user_guide/Responding_to_Events.xhtml 以查看动画示例。

HoloViews 使用合适的绘图库（如 Matplotlib、Plotly 或 Bokeh）作为后端来生成最终的绘图。这使您能够专注于数据，而不是浪费时间编写绘图代码。作为绘图的“中间人”，HoloViews 与 seaborn 和 pandas 等库集成良好，特别适用于使用 *Dask* 和 *Datashader* 等库（例如 https://holoviz.org/tutorial/Plotting.xhtml）可视化大型数据集——最多可达数十亿条数据。

Python 绘图未来的一个愿景是使用一组库来简化在 Web 浏览器中处理小型和大型数据集的过程（图 16-9）。这将包括进行探索性分析、制作基于简单小部件的工具或构建功能齐全的仪表板。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_548_0.png)

在这项协调工作中，HoloViews 和 GeoViews 为 Matplotlib、Bokeh、Datashader、Cartopy 和 Plotly 等库提供了一个单一、简洁且高级的 API。Panel 提供了统一的仪表板方法，而 Datashader 允许绘制非常大的数据集。Param 支持声明与用户相关的参数，以便在笔记本上下文内部或外部使用小部件。这种安排使您可以轻松地在后端之间切换，而无需学习每个新绘图库的命令。

认识到一个典型的图形是由许多视觉表示组合而成的对象，HoloViews 使得以两种最常见的方式组合元素变得非常简单：将多个表示连接成单个图形，或在同一组坐标轴内叠加视觉元素。在制作多图图形时，HoloViews 通过自动链接每个图形中的坐标轴和选择来提供帮助。它对于创建动态更新的图表也很有用，特别是那些使用滑块的图表。使用 Bokeh 后端，您可以将各种小部件与缩放和平移工具结合起来，以辅助数据探索。

让我们看一个 Jupyter Notebook 示例，该示例改编自 HoloViews 画廊（https://holoviews.org/gallery/index.xhtml），使用了 HoloViews 和 Panel 来生成绘图。对于数据，我们将再次使用 Palmer 群岛数据集，该数据集量化了三种企鹅物种之间的形态变异。得益于 Panel，您将能够使用下拉菜单在单个绘图内切换和装饰显示的数据。

```python
import seaborn as sns  # For access to penguins dataset.
import holoviews as hv
import panel as pn, panel.widgets as pnw
hv.extension('bokeh')
```

```python
hv.opts.defaults(hv.opts.Points(height=400, width=500,
                                 legend_position='right',
                                 show_grid=True))
```

```python
penguins = sns.load_dataset('penguins')
columns = penguins.columns
discrete = [x for x in columns if penguins[x].dtype == object]
continuous = [x for x in columns if x not in discrete]
```

```python
x = pnw.Select(name='X-Axis', value='bill_length_mm', options=continuous)
y = pnw.Select(name='Y-Axis', value='bill_depth_mm', options=continuous)
size = pnw.Select(name='Size', value='None', options=['None'] + continuous)
color = pnw.Select(name='Color', value='None',
                   options=['None'] + ['species'] + ['island'] + ['sex'])
@pn.depends(x.param.value, y.param.value,
            color.param.value, size.param.value)
```

```python
def create_figure(x, y, color, size):
    opts = dict(cmap='Category10', line_color='black')
    if color != 'None':
        opts['color'] = color
    if size != 'None':
        opts['size'] = hv.dim(size).norm() * 20
    return hv.Points(penguins, [x, y], label="{} vs {}".
                     format(x.title(), y.title())).opts(**opts)

widgets = pn.WidgetBox(x, y, color, size, width=200)
pn.Row(widgets, create_figure).servable('Cross-selector')
```

导入 seaborn（用于数据）、HoloViews 和 Panel 后，您需要告诉 HoloViews 使用哪个绘图库。Bokeh 是默认选项，但您可以轻松地将其更改为 Matplotlib 或 Plotly，只需将行更改为 `hv.extension('matplotlib')` 或 `hv.extension('plotly')`。大多数情况下，更改后端不需要对代码的其余部分进行任何更改。

下一行 ❶ 是可选的，但它展示了 HoloViews 的一个很好的功能：能够为您希望绘图呈现的外观设置自己的默认值。在这种情况下，您设置了图形的大小、图例的位置以及所有散点图使用的背景网格。

接下来，您加载企鹅数据集，该数据集作为 pandas DataFrame 方便地随 seaborn 库一起提供。为了向用户提供菜单选择，请遍历 `penguins` DataFrame 中的列，并将内容分配给名为 `discrete` 的列表或名为 `continuous` 的列表。`discrete` 列表保存对象，例如物种名称、岛屿名称或企鹅的性别。`continuous` 列表用于数值数据，如喙长和喙深。

从 ❷ 开始，您必须指定 Panel 小部件将为 x 轴和 y 轴以及标记大小和颜色显示哪些选择，包括最初显示的默认选项。之后，您定义一个函数来创建图形 ❸ 并返回一个 HoloViews *Points* 元素。最后两行使用菜单小部件创建图形。

此程序的输出如图 16-10 所示。请注意绘图左侧的下拉菜单和右侧的交互式工具栏。由于我们将 `size` 和 `color` 的默认值设置为 'None'，因此所有点看起来都一样。

现在，您可以使用菜单小部件按物种为点着色（图 16-11），这会在绘图的右下角生成一个图例。将大小选项设置为体重，允许您将第三个测量值定性地纳入二维散点图。现在您可以看到，巴布亚企鹅物种明显大于其他两种。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_551_0.png)

图 16-10：三种不同企鹅物种的喙深与喙长对比

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_552_0.png)

图 16-11：喙深与喙长对比，按物种着色并按体重调整大小

在图 16-12 中，我们使用下拉菜单更改了数据和大小参数。如您所见，这是交互式探索和熟悉数据集的好方法，无需生成大量绘图。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_553_0.png)

图 16-12：喙长与体重对比，按物种着色并按鳍长调整大小

这里的一个关键点是，代码引用 DataFrame 来创建 HoloViews *Points* 元素。这个对象基本上是 DataFrame 加上关于 x 轴和 y 轴上放置什么的知识。这使得 DataFrame 可绘图。但与其他库中的绘图对象不同，hv.Points 元素保留了您的原始数据。这使其可在以后的处理管道中使用（有关动态演示，请参阅 HoloViews Showcase，网址为 http://holoviews.org/Tutorials/Showcase.xhtml）。

正如 Plotly 有 Plotly Express 一样，HoloViz 库也有 *hvPlot*，这是一个建立在 HoloViews 之上的更简单的绘图替代方案。这个完全交互式的高级 API 补充了基于 Matplotlib 构建的库（如 pandas 和 GeoPandas）提供的主要静态绘图，这些库需要额外库的支持才能进行交互式基于 Web 的绘图。它专为 PyData 生态系统及其核心数据容器设计，允许用户处理各种数据类型（图 16-13）。

hvPlot库基于交互式Bokeh的API支持平移、缩放、悬停以及可点击/可选择的图例。在以下示例中，hvPlot与pandas结合使用以生成交互式图表：

```python
import hvplot.pandas
from bokeh.sampledata.degrees import data as degrees

degrees.hvplot.line(x='Year', y=['Art and Performance',
                                 'Business', 'Biology',
                                 'Education', 'Computer Science'],
                    value_label='% of Degrees Earned by Women',
                    legend='top')
```

这就像在pandas中绘图一样简单，但请注意图表右侧的工具栏，其中包含用于平移、缩放、保存和悬停的图标。后者允许你使用光标查询图表详情，如计算机科学变量的弹出窗口所示。这些选项在使用原生pandas绘图时不可用。

要了解更多关于这些库的信息，请查看*HoloViz* (https://holoviz.org/)，这是一个协调一致的努力，旨在使基于浏览器的Python数据可视化更易于使用、更易于学习且更加强大。

## **Datashader**

*Datashader*是一个开源库，专为可视化超大规模数据集而设计。它不是将整个数据集从Python服务器传递到浏览器进行渲染，而是将其光栅化（像素化）为一个小得多的热图或图像，然后再传输进行渲染。像Matplotlib这样的流行库在处理仅10万个点时就可能出现性能问题，而Datashader可以处理数亿甚至数十亿个点。例如，图16-14绘制了3亿个数据点。

图16-14：使用Datashader创建的2010年人口普查3亿数据点图（由Datashader提供）

Datashader使得在标准硬件（如你的笔记本电脑）上处理超大规模数据集成为可能。尽管计算密集型的步骤是用Python编写的，但它们通过一个名为*Numba* (https://numba.pydata.org/) 的工具被透明地编译为机器码，并使用Dask分布到多个处理器上。

Datashader文档强调了该工具在绘图预处理阶段的作用。这意味着Datashader通常与其他绘图库结合使用，以处理与大型数据集相关的繁重任务。因此，尽管它比直接生成基本统计图更注重性能和效率，但它可以与其他工具协作，通过处理常见的点过度绘制问题（即分布点的密度被掩盖，如图16-15所示），帮助你绘制大型数据集——例如在散点图中。

图16-15：Datashader（右）很好地处理了过度绘制的点（由https://holoviews.org/提供）。

在另一个例子中，想象你正在使用Bokeh将数据直接复制到浏览器中，以便用户即使在没有实时Python进程运行的情况下也能与数据交互。如果数据集包含数百万或数十亿个样本，你将遇到Web浏览器的限制。但使用Datashader，你可以将这个巨大的数据集预渲染成一个固定大小的光栅图像，该图像捕获了数据的分布。然后，Bokeh的交互式图表可以在缩放和平移时动态地重新渲染这些图像，使得在Web浏览器中处理海量数据集变得更加容易（图16-16）。

图16-16：使用HoloViews + Bokeh生成基于Datashader的交互式图表（由https://datashader.org/提供）

你可以在https://examples.pyviz.org/的“gerrymandering”示例中看到Datashader实际应用的绝佳实例。Datashader与HoloViews和多个绘图库协同工作，生成了一张休斯顿人口地图，按种族进行颜色编码，将绘图提升为精美的艺术，其华丽的水彩风格渲染效果必须亲眼看到才能欣赏。

关于使用Datashader进行统计绘图的优秀示例，请参阅https://holoviews.org/user_guide/Large_Data.xhtml。Datashader的联合创建者Peter Wang在https://www.youtube.com/watch?v=fB3cUrwMVY/提供了一个易于理解的视频概述。

在所有这些示例中，请注意使用Datashader会损失一些交互性。你仍然可以缩放和平移，但鼠标悬停事件等将不再起作用，除非有特殊支持，因为浏览器并没有准备好所有数据点供检查。作为回报，你将能够可视化数百万个数据点，而不会看到你的计算机陷入停滞。

## **Mayavi和ParaView**

一个常见的科学实践是可视化点云，例如你可能在激光雷达扫描中发现的那些。像Matplotlib这样的通用主力库能够在一定程度上执行此任务，但在交互式可视化点云和其他3D图表时，性能会迅速下降。例如，如果你尝试与大量样本进行交互，Matplotlib会变得缓慢，甚至可能导致计算机崩溃。即使3D表示成功渲染，它们看起来也不会很好，而且你可能很难理解所看到的内容。

Datashader可以提供帮助，但对于图形密集型的3D和4D可视化（例如用于物理过程的可视化），你需要像Mayavi（发音为MA-ya-vee）这样的专用库，它能够处理*物理位置*上的规则和不规则网格数据。这在一定程度上将Mayavi与Datashader区分开来，因为后者更侧重于*任意空间*中的信息可视化，而不一定是三维物理世界。

Mayavi2是一个开源、通用、跨平台的3D科学数据可视化工具。它从设计之初就考虑了脚本编写和可扩展性。你可以将Mayavi2导入Python脚本，并像使用Matplotlib这样的简单绘图库一样使用它。它还提供了一个应用程序（图16-17），可以单独使用。

Mayavi2用Python编写，使用强大的可视化工具包（VTK）库，并通过Tkinter提供GUI。它是跨平台的，可以在任何同时支持Python和VTK的平台上运行（几乎任何Unix、macOS或Windows系统）。在有限的范围内，你可以在Jupyter笔记本中使用Mayavi。要查看一些Mayavi2绘图示例，请访问https://docs.enthought.com/mayavi/mayavi/auto/examples.xhtml的图库。

图16-17：用于3D可视化的Mayavi2应用程序。注意右下角的Python控制台。

Mayavi2的一个替代方案是ParaView（图16-18）。虽然设计用于3D，但它也能处理2D，交互性非常强，并且具有Python脚本接口。

图16-18：用于3D可视化的ParaView应用程序。注意左下角的Python控制台。

ParaView由桑迪亚国家实验室开发，而Mayavi是Enthought的产品，其Canopy发行版是Anaconda的直接竞争对手。

## **仪表板**

*仪表板*是一种易于阅读的交互式GUI，通常实时呈现。仪表板通常显示在单个网页上，链接到数据库，这允许显示的信息不断更新。科学仪表板的示例包括气象站、地震监测和航天器跟踪（图16-19）。

图16-19：NASA航天器跟踪仪表板（由https://www.nasa.gov提供）

仪表板确实可以极大地提升数据的可用性和交互性，特别是对于非技术用户。它们还使数据可以从任何地方访问，只要你有互联网连接。这在与外部方协作或向分散的利益相关者提供结果时可能很重要。

仪表板需要执行多项任务，如分析和可视化数据、监听和接受用户请求，以及通过Web服务器返回网页。你可以拼凑不同的库来处理这些任务，或者直接使用专用的仪表板库。

Python通过五个主要库支持更高级别的基于Web的仪表板：Dash、Streamlit、Voilà、Panel和Bokeh（表16-4）。这些库允许你使用纯Python创建仪表板，因此你不必学习底层的支持语言，如JavaScript和HTML。我们之前已经了解了Bokeh，因此这里我们将重点关注其他四个。

表16-4：Python最重要的仪表板库

| 库 | 描述 | 网站 |
|---|---|---|
| | | |

| 库 | 描述 | 网站 |
|---|---|---|
| Plotly Dash | 高级生产级/企业级仪表板 | https://plotly.com/dash/ |
| Streamlit | 使用多种绘图库快速轻松构建 Web 应用 | https://streamlit.io/ |
| Voilà | 将 Jupyter notebook 渲染为独立 Web 应用 | https://voila.readthedocs.io/ |
| Panel | 使用几乎任何库构建交互式 Web 应用 | https://panel.holoviz.org/ |
| Bokeh | 处理大型或流式数据集的 Web 交互性 | https://bokeh.org/ |

在我们快速了解这四种工具之前，请注意，在其他库中也可以实现仪表板的某些方面。绘图领域的常青树 Matplotlib 支持多种 GUI 工具包接口（例如 Qt），可以生成原生应用程序，作为基于 Web 的仪表板的替代方案。虽然有多个库利用 JavaScript 来帮助构建仪表板，但 *Bowtie* (https://bowtie-py.readthedocs.io/) 允许你使用纯 Python 来构建它们。你可以将 *ipywidgets* 与 Jupyter Notebook 结合使用来构建仪表板，但需要使用一个单独的可部署服务器（如 Voilà）来共享它。

如需更多信息，PyViz 主持了一个关于仪表板的页面，其中包含博客文章、比较文章的链接以及替代或支持工具的列表。你可以在 https://pyviz.org/dashboarding/ 找到它。

> **注意**

我们之前看过的 *Bokeh* 包含一个部件和应用库，以及一个用于绘图和仪表板的服务器。它还支持大型数据集的实时流式传输。但是，如果你打算使用 *Bokeh* 开发复杂的数据可视化，你需要具备一些 JavaScript 知识。*Panel* 构建在 *Bokeh* 之上，就像 *seaborn* 构建在 *Matplotlib* 之上一样，并以同样的方式提供了一个更高级别的工具包，使仪表板制作更容易。除了 Bokeh，它还支持多个绘图库。

#### Dash

Dash 是由 Plotly 开发的一个开源 Python 框架，作为部署 Web 分析应用程序的完整解决方案。Dash 构建在 Plotly.js、React.js 和 Flask（一个用于从头开始构建 Web 应用的底层框架）之上。Dash 应用在部署到服务器的 Web 浏览器中渲染，并通过 URL 共享。这使得 Dash 平台无关且支持移动设备。2020 年，Plotly 发布了 JupyterDash (https://github.com/plotly/jupyter-dash/)，这是一个旨在从 Jupyter 环境构建 Dash 应用的新库。

使用 Dash，只需几个小时就可以用纯 Python 构建一个响应式、自定义的界面。顺便说一下，响应式意味着网页可以在各种设备和屏幕上良好渲染。Dash 使用简单的模式抽象了仪表板构建过程的大部分内容，例如生成所需的 JavaScript、React 组件、HTML 和服务器 API。事实上，你基本上可以直接将 Plotly 图表从 Jupyter notebook 复制粘贴到 Dash 应用中。

至于仪表板的外观，Dash 提供了一个开箱即用的、有吸引力的默认样式表，但也允许你轻松添加第三方样式。Dash-bootstrap-components (https://dash-bootstrap-components.opensource.faculty.ai/) 是一个开源库，可以更轻松地构建具有一致样式和复杂响应式布局的应用程序。你也可以使用 Bootswatch 主题 (https://www.bootstrapcdn.com/bootswatch/) 中的任何主题。这些节省时间的附加组件将让你毫不费力地构建外观专业的仪表板。

由于其相对成熟、不断扩大的用户社区以及大型企业组织的采用，Dash 现在拥有一个庞大的专用模块库、众多的存储库以及优秀的文档和教程，以帮助构建定制的仪表板。虽然大多数科学家可能旨在制作简单的单页仪表板，但 Dash 也可以构建多页、可扩展、高性能的仪表板，能够在最终布局中融入组织风格指南。这是 Dash 与 Streamlit 和 Voilà 等更友好工具相比的一个显著特点。

另一方面，Dash 主要为 Plotly 设计，尽管可以使用其他第三方绘图库（参见 https://github.com/plotly/dash-alternative-viz-demo/）。Dash 还要求你使用 HTML 和层叠样式表 (CSS) 语法，而这通常不是 Python 用户想要做的事情。这导致了更简单工具的开发，比如我们接下来要介绍的 Streamlit。

#### Streamlit

Streamlit 是一个相对较新的开源库，用于快速构建有吸引力的仪表板 Web 应用程序。作为一个一体化工具，它既处理 Web 服务，也处理数据分析。

Streamlit 简单的 API 让你专注于数据分析和可视化，而不是前端和后端技术问题。共享和部署快速而简单，其学习曲线可以说是所有 Python 仪表板工具中最短的。因此，Streamlit 的受欢迎程度迅速上升，新功能也在不断添加。

Dash 专注于生产和企业环境，而 Streamlit 则为快速原型设计而生。它让你用更少的代码做更多的事情，并且与主要为与 Plotly 配合使用而设计的 Dash 不同，Streamlit 让你可以轻松混合和匹配来自多个库的图表，包括 Plotly、Altair、Bokeh、seaborn 和 Matplotlib。这为你提供了为特定绘图任务选择最佳工具的选项，并允许团队成员使用他们偏好的绘图库。

对于现有的 Python 脚本，Streamlit 可以说是快速轻松地将它们转换为交互式仪表板的最佳方式。但是，它不支持 Jupyter Notebook，并且在将代码迁移到 Streamlit 时会遇到一些阻力。另一方面，它与 scikit-learn、TensorFlow/Keras、NumPy、OpenCV、PyTorch、pandas 等主要库非常兼容。如果你对 Streamlit 的设计默认值感到满意，并且不需要做大量定制，那么它是快速启动和运行仪表板的绝佳选择。

#### Voilà

*Voilà* 是一个开源库，可以让你快速将 Jupyter notebook 转换为独立的交互式仪表板，并与他人共享。作为构建在 Jupyter 之上的一个薄层，它代表了一个非常具体的用例，而不是一个完整的仪表板解决方案。

Voilà 允许与你项目相关的非技术人员使用你的 Jupyter notebook，而无需了解 Python 或 Jupyter，也无需在他们的计算机上安装它们。如果你已经有一个包含所有所需交互性的 notebook，那么这是将你的工作转换为仪表板的最短路径。

Voilà 主要关于渲染。一种常见的方法是使用像 bqplot、Plotly 或 ipywidgets 这样的 Python 库为 Jupyter notebook 添加交互性（部件），所有这些库都受到 Voilà 的支持。（我们在第 5 章关于 Jupyter Notebook 中介绍了 ipywidgets。）然后你可能需要格式化 notebook 以抑制和隐藏未使用的代码和 markdown。

Voilà 运行 notebook 中的代码，收集输出，并将它们转换为 HTML。默认情况下，notebook 代码单元格是隐藏的。输出按照它们在 notebook 中出现的顺序垂直显示（图 16-20），但你可以使用 *部件布局模板* 来更改单元格输出的位置，例如，通过将它们拖动到水平配置中。然后页面被保存为一个 Web 应用程序，页面上的部件可以访问底层的 Jupyter 内核。

此时，仪表板仅在你的计算机上。要让其他人访问，你需要使用公共云计算平台（如 Binder、Heroku、Amazon Web Services (AWS)、Google Cloud Platform (GCP)、IBM Cloud 或 Microsoft Azure）将仪表板部署到云端。

*Binder* 是一个免费的开源 Web 应用程序，用于管理数字存储库，是部署 Voilà 应用程序最便捷的方式之一。用例包括研讨会、科学工作流以及团队间的简化共享。Heroku (https://www.heroku.com/) 对于技术知识较少和预算有限的人来说也是一个不错的选择。它管理支持硬件和服务器基础设施，让你专注于完善你的应用程序。缺点是，由于网络性能较低，应用程序可能运行缓慢。你可以在 https://voila.readthedocs.io/en/stable/deploy.xhtml 查看更多部署选项。

Voilà 生成的仪表板与 Streamlit 大致相似，假设你已经准备好了一个 Jupyter notebook，使用起来可能更简单。Jupyter 的爱好者也会欣赏 Voilà 共享 Jupyter 的部件库，而 Streamlit 则要求你学习它自己的一套自定义部件。你可以在 https://voila-gallery.org/ 查看一些示例仪表板。

## 2. 受影响最严重的国家

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_568_0.png)

## 3. 查看你所在国家的曲线

输入你国家的名称（首字母大写，例如：Italy）或输入 "World" 查看全球总病例数：

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_568_1.png)

图 16-20：仪表板元素保留了 Jupyter Notebook 的布局（由 https://voila-gallery.org 提供）。

#### Panel

*Panel* 是一个开源 Python 库，它允许你通过将用户定义的小部件连接到绘图、图像、表格或文本，来创建自定义的交互式 Web 应用和仪表板。Panel 由 Anaconda 创建和支持，是 HoloViz 统一绘图工具家族的一部分（参见图 16-9），并使用 Bokeh 服务器。

Panel 有助于支持你的整个工作流程，这样你就不必只承诺一种使用数据和分析的方式，也不需要为了以不同方式使用而重写代码。你可以无缝地从在笔记本中探索数据、创建可复现的步骤和讲述故事，过渡到为目标受众创建仪表板，甚至从仪表板创建笔记本。

Panel 根据 Python 语法自动创建前端，无需你编写 HTML 或使用 CSS 创建样式表。它比 Dash 或 Streamlit 更好地与 Jupyter Notebook 集成。可以说，如果你已经在使用 Jupyter Notebook，并且 Voilà 不够灵活以满足你的需求，那么 Panel 是下一个选择。

与 Streamlit 类似，Panel 可以处理来自多个库的可视化，包括 Bokeh、Matplotlib、HoloViews 等，使它们可以单独查看，也可以与控制它们的交互式小部件结合查看。由于与 HoloViz 家族（包括 GeoViews）集成，Panel 特别擅长处理地理空间数据。

Panel 对象是响应式的，会立即更新以反映其状态的变化。这使得组合可查看对象并将其链接到简单的单次应用中以执行特定的探索任务变得容易。然后，你可以在更复杂的组合中重用相同的对象来构建更强大的应用。你还可以在多个页面之间共享信息，从而构建功能齐全的多页面应用。要查看一些示例仪表板以及 Panel 如何与多个绘图库协作，请访问 *https://panel.holoviz.org/gallery/index.xhtml*。

### 选择绘图库

即使是最简单的 Python 绘图库也需要一些时间和精力来学习，所以你不可能现实地学习所有库。但面对如此多的绘图选择，你该如何选择呢？

一个简单的回答是，这取决于你想要做什么。但事情远不止于此。你需要超越眼前的需求。你明年会做什么？你的团队成员和客户在使用什么？你如何从长远角度定位自己，以减少需要学习的库的数量？

以下部分旨在帮助你选择最适合你的库，或库的组合。它们包括我们到目前为止讨论过的库，并涉及以下标准：

- **数据集大小** 你需要绘制的数据点数量
- **图表类型** 你计划制作的图表类型，从统计图表到复杂的 3D 可视化
- **格式** 你计划呈现数据的方式，例如静态图表、Jupyter 笔记本、交互式仪表板等
- **多功能性** 库的能力范围，例如易用性、制作复杂图表的能力以及仪表板支持
- **成熟度** 库的年龄

对于前四个标准，我们将查看原生的、开箱即用的功能。虽然总是可以通过使用另一个库来扩展给定库的功能（例如，启用交互性），但这里的假设是普通用户希望避免这类复杂情况。

请记住，我们只讨论了最受欢迎的绘图库的一个子集。如果你有高度专业化的需求，你需要在线搜索以找到最合适的可用工具。

#### 数据集大小

选择绘图库时最重要的初始考虑因素是你计划使用的数据集的大小。在当今的大数据世界中，你无法承受可视化过程中的性能不佳或内存问题。虽然有方法可以减少或以其他方式处理大型数据集，使其表现得像较小的数据集一样，但通常你希望尽可能避免这样做。

图 16-21 展示了使用不同库可以实际绘制的数据大小的大致范围。这些更多是*相对*的而非*绝对*的，因为最大限制可能取决于你制作的图表类型、你使用的硬件、浏览器性能、你是否在 Jupyter 笔记本中工作等等。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_571_0.png)

*包括基于 Matplotlib 的库（seaborn、pandas 等）*

图 16-21：InfoVis 和 SciVis 库与数据集大小（以样本数计）的关系

我们讨论过的大多数 InfoVis 库可以绘制大约十万到一百万个数据点。Bokeh 支持基于 Canvas 和 WebGL 的绘图，默认的 Canvas 绘图限制可能在几十万左右。但如果 Bokeh 使用 WebGL JavaScript API (https://get.webgl.org/)，假设它支持特定类型的绘图，那么限制应该与 Matplotlib 和 Plotly 类似。

更大的数据集需要 Datashader，它将绘图渲染为图像。SciVis 库 Mayavi 和 ParaView 可以使用编译的数据库和原生 GUI 应用处理数十亿个样本。由于 HoloViews 可以使用 Matplotlib、Bokeh 或 Plotly 作为其绘图后端，也可以使用 Datashader，因此理论上它可以覆盖图 16-21 所示的整个范围。

#### 图表类型

了解你计划制作的图表类型及其交互程度，将帮助你选择最适合你需求的用户友好工具。图 16-22 展示了绘图库的能力，左侧是简单的统计图表，右侧是复杂的 3D 可视化。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_572_0.png)

*部分支持 3D 曲面和散点图

图 16-22：InfoVis 和 SciVis 库与图表类型的关系

所有的 InfoVis 库都可以处理统计绘图。即使是 SciVis 工具 Mayavi 和 ParaView 在某种程度上也具备此能力，尽管它们远非最佳选择。同样，尽管一些 InfoVis 库可以生成 3D 散点图（图 16-5）和网格（图 16-2 和 16-6），但对于大型复杂 3D 图表（如图 16-17 和 16-18）的高性能可视化，你仍然需要 Mayavi 或 ParaView。在三大主要绘图库中，只有 Bokeh 没有内置的 3D 功能，尽管可以通过安装其他库来扩展。

#### 格式

了解你将如何呈现你的可视化，将帮助你在保持尽可能简单的同时选择一个库。除了像 Mayavi、ParaView 和仪表板工具这样的专业产品外，你可以使用大多数库生成静态图表和图像以供打印或在报告中使用。如果你需要，你需要验证是否可以输出平滑的 SVG 格式，尽管大多数库都支持此选项。图 16-23 展示了更复杂的选项，范围从 Jupyter 笔记本到在浏览器中查看的高度交互式 Web 应用。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_574_0.png)

*包括基于 Matplotlib 的库（seaborn、pandas 等）**存在限制

图 16-23：InfoVis 和 SciVis 库与发布格式的关系

仪表板库的显示方式使得最简单、最不灵活的库位于左侧，而更强大、可定制的库位于右侧。例如，Voilà 仅适用于 Jupyter Notebook，而 Dash 可以生成企业级的可视化。Bokeh 通过 *WebSockets* 运行，这是一个用于维护客户端和服务器之间持久连接的库，允许持续连接的会话，你可以轻松地将其用于多次来回交互。

#### 多功能性

有时是有机发展，有时是设计使然，绘图库会发展成某种“家族”（图 16-24）。例如，Plotly 家族有用于快速简单绘图的 Plotly Express 和用于仪表板的 Dash。类似地，HoloViews 有 hvPlot 和 Panel，而 pandas 和 seaborn 使得使用 Matplotlib 绘图变得尽可能简单。拥有一个真正多功能的工具族，你可以使用简洁的语法快速生成图表，深入核心库添加复杂元素，并将结果无缝地作为仪表板分享到网络上。

尽管在一定程度上可以混合搭配这些工具，但不得不学习多个库的语法并不十分吸引人。Plotly 和 HoloViews 都提供了完整的、从头到尾的内置功能，但这并不意味着你仅限于这两个选择。Matplotlib 家族可以“收养”一个仪表板库，例如 Streamlit、Panel 或 Voilà，而 Chartify、Pandas-Bokeh 和 hvPlot 则可以作为 Bokeh 的“简易”选项。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_575_0.png)

#### 成熟度

图 16-25 展示了这些绘图库的相对年龄。一个库存在的时间越长，它就越可能可靠、文档完善，并拥有一个能产出有用教程、示例库和扩展的成熟用户群。随着时间的推移，用户会遇到 bug，学习使用模式，并分享他们的经验。因此，你将能够在 Stack Overflow (https://stackoverflow.com/) 等帮助网站上找到大多数问题的答案。

Paraview、Matplotlib 和 pandas 已经存在很长时间了，而像 Voilà 和 Panel 这样的库则相对较新。请记住，成熟度是一个相对可伸缩的标准。广受欢迎的库会迅速成熟。一个很好的例子是较新的仪表板库 Dash 和 Streamlit，它们拥有快速增长的用户群，不断添加新功能并补充文档。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_576_0.png)

图 16-25：InfoVis 和 SciVis 库的相对年龄

#### 做出最终选择

尽管最好的绘图库确实可能取决于你的用例以及你的背景和技能水平，但没有人希望在每个新项目中都从一个工具跳到另一个工具。不过，你很可能无法仅靠一个可视化库就应付所有情况，特别是如果你需要做一系列事情，包括可视化复杂的 3D 模拟。

如果你预计会*大量*使用 Python，你应该寻找一个库，例如 Matplotlib、Plotly 或 HoloViz 家族，它在图 16-21 到 16-25 中覆盖的范围尽可能广。这些库可能更难学，但从长远来看是值得的。

学习 Matplotlib 的理由总是很充分，因为它成熟、多功能、与生态系统集成良好，并且许多其他库都建立在它之上。作为默认的绘图工具，它是一个安全的选择，但如果你强烈偏好更简单的库，也并非没有希望。如前所述，图 16-21 到 16-24 假设你使用的是所列库的*原生功能*。它们进一步假设你希望缩放和平移等功能开箱即用。但还有许多其他库存在，只需稍加努力，就可以*扩展*它们的原生功能。之前你已经看到，只需额外一行代码，HoloViews 就能为 pandas 绘图 API 生成的静态图表添加交互性。

使用 Anaconda，可以轻松安装绘图库并在 Jupyter Notebook 中试用它们。你应该花点时间，利用在线教程做一些实验。如果你发现自己更喜欢一个相当简单的库或一个这里没有讨论的库，可以搜索能够添加任何缺失功能的库。你或许能拼凑出一个完全符合你需求的“弗兰肯斯坦”产品。

最后一点：HoloViz 的概念很有趣。它的目标是为 Python 提供一个统一、一致且面向未来的绘图解决方案。这值得认真考虑，特别是如果你还有很长的职业生涯要走。

> **注意**

*在你选择了一个绘图库之后，你仍然需要为你的数据选择一种图表类型。一个很好的起点是 From Data to Viz 网站，网址是 https://www.data-to-viz.com/。在这里，你会找到一个决策树，它将帮助你根据数据集的格式确定最合适的图表。你还会找到一个“注意事项”页面，它将帮助你理解并避免一些最常见的数据呈现错误。*

### 总结

在本章中，我们回顾了用于数据二维或简单三维静态或交互式表示的 InfoVis 库，以及用于物理场景数据图形表示的更复杂的 SciVis 库。由于 InfoVis 库处理的是条形图和散点图等常见显示，因此有许多库可供选择。

最受欢迎的 InfoVis 库是 Matplotlib。由于其成熟度和灵活性，其他绘图库，如 seaborn，“包装”了 Matplotlib，使其更易于使用，并提供额外的主题和样式。较新的绘图库，如 Bokeh、Plotly 和 Holoviews，提供了 Matplotlib 的大部分功能，但也专注于 Web 应用和交互式仪表板的构建。其他工具，如 Datashader，则解决了高效绘制大量数据的需求。

选择一个主力绘图库是个人决定，受到你需要完成的任务和你愿意投入的精力的影响。因为大多数用户会希望专注于学习尽可能少的包，所以最好的解决方案是选择一个绘图“家族”，它能广泛覆盖图表类型、格式、数据集大小等。这需要与成熟（但可能不连贯）的解决方案所带来的大量支持价值，以及那些试图提供无缝、整体方法、经得起时间考验的、较新且文档较少的库进行权衡。

# 17
## GEOVIS 库

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_579_0.png)

*地理空间*数据是指任何包含地理位置引用的数据，例如经纬度、街道地址和邮政编码。它对许多科学领域都很重要，包括地质学、地理学、气象学、气候学、生物学、考古学、人类学、海洋学、经济学和社会学。因此，有许多 Python 库专门用于处理地理空间数据。

地理空间数据包括*矢量*数据和*栅格*数据（图 17-1）。对于矢量数据，空间元素（想想多边形、线和点）由 x 和 y 坐标表示。例子包括道路中心线、国家边界和星巴克门店位置。栅格数据由行和列的矩阵组成，每个单元格都关联着一些信息（想想像素）。例子包括航空照片和卫星图像。这些数据类型可以作为*图层*应用于地图，让你只显示给定任务所需的内容，例如仅使用基于矢量的街道地图进行导航。你还可以使用矢量数据来计算距离和面积。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_580_0.png)

现实世界

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_580_1.png)

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_580_2.png)

矢量数据（道路和河流）

栅格数据（卫星照片）

图 17-1：使用矢量和栅格数据的组合来表示世界

地理信息系统（GIS）、全球定位系统（GPS）和遥感是用于获取、处理和存储地理空间数据的技术示例。Python 的灵活性使其非常适合将这些数据从文件或数据库中整理成可用的形式。大约在 2008 年，主要的 GIS 平台，如 ArcGIS 和 QGIS，采用了 Python 进行脚本编写、工具制作和分析。因此，Python 现在是执行地理空间分析的主导计算机语言。就像统计可视化一样，有数量惊人的 Python 库旨在帮助你可视化地理空间数据。

### 地理空间库

地理空间库的目的是跟踪和使用空间对象类型（如点和多边形）、空间参考系统（用于将地球的曲面投影到平面上）、地理和几何格式（用于精确或快速测量距离和面积）、常见的 GIS 数据格式（用于输入/输出）、空间索引（以加快处理速度）和地图装饰器（如国家边界和海岸线）。大多数库都允许你创建动画，无论是将帧转换为 MP4 还是直接作为实时动画。

表 17-1 列出了一些更重要和更流行的地理空间库，以及一些专业库。我们将在接下来的章节中对其中几个进行高层次的探讨。

**表 17-1：Python 中更重要的地理空间库**

| 库 | 描述 | 网站 |
| :--- | :--- | :--- |
| GeoPandas | GIS 库与“带几何的 pandas”的结合 | https://geopandas.org/ |
| Cartopy | 用于与 Matplotlib 集成的投影感知绘图工具 | https://scitools.org.uk/cartopy/ |
| geoplot | Cartopy 扩展（“地理空间的 seaborn”） | https://residentmario.github.io/geoplot/ |
| Plotly | 简单的交互式地图 | https://plotly.com/python/maps/ |
| folium | 资源占用低的简单交互式地图 | https://python-visualization.github.io/folium/ |

#### GeoPandas

GeoPandas 是 Python 中用于解析地理空间数据最流行的开源库。顾名思义，它扩展了 pandas 使用的数据类型（参见第 403 页的“pandas”），使得处理地理空间矢量数据与处理表格数据类似。它还使得在 Python 中执行原本需要专用空间数据库（如 PostGIS）才能完成的操作成为可能。

GeoPandas 中的 GeoDataFrame 看起来很像 pandas 中的表格 DataFrame，但有一个特殊的“geometry”列用于存储位置数据（图 17-2）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_584_0.png)

图 17-2：geometry 列（框出部分）将 GeoDataFrame 与 DataFrame 区分开来。

这个 geometry 列将几何对象的*类型*（表 17-2）和绘制它所需的*坐标*（经度和纬度）捆绑在一起。

表 17-2：GeoPandas 中使用的几何类型

| 几何类型 | 描述 |
|---|---|
| Point | 一个点 |
| MultiPoint | 一组点 |
| LineString | 一条线段 |
| MultiLineSting | 一系列连接的线段 |
| LinearRing | 一个封闭的线集合（零面积多边形） |
| Polygon | 由一系列点定义的封闭形状 |
| MultiPolygon | 一组多边形 |

GeoPandas 不仅使用 pandas，还依赖其他几个重要的开源库，构建了一个简单便捷的地理空间数据处理框架。它依赖 *Shapely* (https://pypi.org/project/Shapely/) 的能力来处理平面几何形状（如街道中心线或国家边界多边形），依赖 Fiona (https://pypi.org/project/Fiona/) 来读写地理数据文件格式，依赖 pyproj (https://pypi.org/project/pyproj/) 来处理投影，依赖 Matplotlib 进行绘图，以及依赖 descartes (https://pypi.org/project/descartes/) 将 Shapely 几何对象与 Matplotlib 集成。

因此，你只需几行代码就能从 GeoSeries 或 GeoDataFrame 绘制地图：

```
import geopandas as gpd

world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
world.plot();
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_585_0.png)

在这个 Jupyter Notebook 示例中，`world` 变量代表一个由 GeoPandas 内部全球数据集之一创建的 GeoDataFrame。当然，这个简单的图表可以进一步定制。你可以传递给 Matplotlib 的样式选项，特别是那些用于线条的选项，将与 `plot()` 方法一起使用。

这是一个按国家划分人口的分级统计图示例——其中区域根据数据值进行着色：

```
import geopandas as gpd

world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
world = world[(world.name != 'Antarctica')]  # Omit Antarctica.
world.plot(column='pop_est',
           legend=True,
           legend_kwds={'label': "Population by Country in Billions",
                        'orientation': "horizontal"});
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_586_0.png)

将世界数据加载为 GeoDataFrame 后，可以轻松过滤数据并重新绘图。在上一个图中，我们移除了南极洲，因为它没有永久人口。现在，让我们通过更改一行代码来查看所有人口超过 3 亿的国家：

```
world = world[(world.pop_est > 300000000) & (world.name != 'Antarctica')]
```

重新运行代码块，只显示中国、印度和美国：

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_587_0.png)

历史上，GeoPandas 只能绘制静态地图。现在，得益于 Contextily (https://github.com/geopandas/contextily) 提供底图，以及 IPYMPL (https://github.com/matplotlib/ipympl) 在 Jupyter 中提供交互式 Matplotlib 绘图，GeoPandas 现在可以制作交互式地图。同样，基于 HoloViews（参见第 16 章）构建的 hvPlot，使用基于 Bokeh 的交互式绘图 API，为 pandas 和 GeoPandas 输出添加了缩放、平移、查询、滑块和可点击图例（图 17-3）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_587_1.png)

图 17-3：带有工具栏和滑块小部件的交互式 hvPlot（由 holoviz.org 提供）

安装并导入 Contextily 库后，GeoPandas 可以支持*基于瓦片*的地图以及之前展示的基于轮廓的地理地图。瓦片地图（或*网络地图瓦片*）是一种在浏览器中显示的地图，它通过互联网无缝拼接数十个单独请求的图像或矢量数据文件。Google 地图中的街道和地形图层是基于瓦片地图的熟悉示例。Contextily 提供了对 OpenStreetMap 和 Stamen 等流行瓦片源的便捷访问，让你可以添加类似于 Google 地图中的背景（图 17-4）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_588_0.png)

图 17-4：日本东京部分地区的瓦片地图

与 pandas 类似，GeoPandas 在单核上运行，但它也支持*空间索引*，这是一种在查询大型地理空间数据集时可以显著提升性能的技术。GeoPandas 可以生成空间索引，有时是自动生成的，有时是手动的，方法是让你在 GeoDataFrame 上调用 `sindex` 属性。此外，一个新的库 *geofeather* (https://pypi.org/project/geofeather/) 可以显著加快标准空间文件格式（如 *shapefile*）的读写速度。

如果你不打算执行复杂的数据转换或处理数百万条记录，GeoPandas 是一个很好的通用工具。使用此工具绘图需要了解有些晦涩的 Matplotlib 语法，并且需要附加组件来添加交互性。GeoPandas 最适合处理矢量数据，但你也可以使用 *rasterio* (https://rasterio.readthedocs.io/en/latest/) 执行有限的栅格处理。幸运的是，许多其他地理空间库与 GeoPandas 配合良好，因此你可以选择在 GeoPandas 中组织数据，并使用不同的工具进行绘图。

#### Cartopy

*Cartopy* 是一个用于制作地图和执行地理空间分析的开源库。它专为科学家设计，并由一个活跃的开发社区维护。Cartopy 是 Python 标准绘图库 Matplotlib 的扩展，并利用了其他库，包括 NumPy、Shapely 和 PROJ.4。

Cartopy 以其非常“投影感知”而自豪。也就是说，它可以处理大量投影（图 17-5），并在这些投影之间转换点、线、矢量、多边形和图像。它也与 GeoPandas 配合良好，允许你轻松创建制图精确的地图，同时比单独使用 GeoPandas 更容易地使用栅格数据。如果你使用 Matplotlib 进行基本绘图，Cartopy 让你几乎无需额外努力就能将技能扩展到制图领域。

| 库 | 描述 | 网站 |
| :--- | :--- | :--- |
| ipyleaflet | 基于 ipywidgets 的 Jupyter-LeafletJS 桥接 | https://github.com/jupyter-widgets/ipyleaflet/ |
| GeoViews | 使用 HoloViews 和 Cartopy 进行地理绘图。 | http://geoviews.org/ |
| KeplerGL | 在 Jupyter 中可视化大型数据集的工具 | https://docs.kepler.gl/docs/keplergl-jupyter/ |
| pydeck | 为 Jupyter 优化的大规模交互工具 | https://pydeck.gl/ |
| PyGMT | 通用制图工具的 Python 封装 | https://www.pygmt.org/ |
| Bokeh | 包括在 Google 地图上的响应式绘图 | https://docs.bokeh.org/ |
| EarthPy | 处理空间数据的辅助函数 | https://earthpy.readthedocs.io/ |
| gmplot | 类似 Matplotlib 的接口，用于在 Google 地图上绘图 | https://github.com/gmplot/gmplot/ |
| MovingPandas | 跟踪和分析移动数据的工具 | https://anitagraser.github.io/movingpandas/ |
| cuSpatial | 用于常见空间操作的 GPU 加速工具 | https://github.com/rapidsai/cuspatial/ |

> **注意**

本章中的绘图示例旨在演示代码的复杂性和生成的图表类型。不建议你运行这些代码片段，因为讨论的大多数库并未随 Anaconda 预装。如果你想自己测试它们，可以在每节引用的产品网页中找到安装说明。我建议你将它们全部安装在专用的 conda 环境中（参见第 2 章），而不是将它们放入你的基础环境中。

#### Geoplot

Geoplot 是一个相对较新的、高级的开源地理空间绘图库。作为 Cartopy 和 Matplotlib 的扩展，它自称是“地理空间领域的 seaborn”，这意味着它基于底层库构建，使地图绘制变得简单。

Geoplot 旨在与 GeoPandas 输入良好协作，并提供了一系列易于使用的地理空间可视化方法（大概涵盖了你 90% 的需求）。而且由于 geoplot 构建在 Cartopy 之上，它可以利用 Cartopy 广泛的地图投影列表。

geoplot 的一个突出特点是 cartogram（变形地图），这是一种多边形（如省份或州）的主题地图，其地理尺寸被扭曲，以与选定的变量（如人口、国内生产总值或肥胖水平）成比例。在以下来自 geoplot 绘图参考页面的示例中，你使用 geopandas 和 geoplot 的原生数据集之一 `contiguous_usa`，可以轻松生成按州划分的美国人口变形地图：

```python
import geopandas as gpd
import geoplot as gplt
import geoplot.crs as gcrs

contiguous_usa = gpd.read_file(gplt.datasets.get_path('contiguous_usa'))
gplt.cartogram(contiguous_usa, scale='population',
               projection=gcrs.AlbersEqualArea(),
               color='black');
```

在这个变形地图中，人口最多的加利福尼亚州以其真实大小显示。其余各州的大小则根据其人口的相对大小进行缩减。

Geoplot 还允许你生成桑基图。这是一种流程图，其中线条和箭头的宽度与可视化的移动量成比例，例如城市街道上的交通流量（图 17-6）。最著名的桑基图描绘了拿破仑臭名昭著的俄罗斯战役和从莫斯科的撤退。

图 17-6：华盛顿特区按日均交通量划分的街道桑基图（由 geoplot 提供）

与 GeoPandas 类似，geoplot 只生成静态地图。然而，通过一些额外的工作，例如将你的图形写入 HTML 并使用 mplleaflet 库，你可以实现缩放和平移等交互功能。

如果你愿意放弃大量的设计控制权，geoplot 可以让你轻松制作地图。要超越基本功能并制作高度定制的地图，你需要熟悉 Matplotlib。而且，尽管核心文档还不错，但 geoplot 的不成熟意味着你可能难以找到与你的特定用例相匹配的教程或示例。Geoplot 也处于“维护”状态，没有计划添加新功能。

#### Plotly

Plotly 和 Plotly Express（在第 16 章介绍）具有广泛的地理空间数据可视化能力。它们提供多种地图选项，并且 Plotly Express API 易于使用。你可以用一行代码制作动画分级统计图，并使用 Dash 将其部署到网络上。

Plotly 地图对于快速探索数据、识别异常值和识别趋势非常有用。你可以使用 GeoPandas 的便利性，或者如果你的列中有纬度和经度，可以直接从 pandas DataFrame 绘图。以下 Jupyter Notebook 示例使用 Plotly Express，仅用几行代码就将 Plotly 的全球火山数据集转换为高度交互的图形。

```python
import pandas as pd
import plotly.express as px

f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")
fig = px.scatter_geo(data_frame=df,
                     lat='Latitude',
                     lon='Longitude',
                     hover_name='Type',
                     hover_data={'Type':False,
                                 'Country':True,
                                 'Volcano Name':True},
                     symbol='Type',
                     color='Type',
                     projection='orthographic')
fig.show()
```

大部分代码由导入库 ❶ 和加载数据组成，然后才执行实际的绘图 ❷。在这个图中，你可以使用光标抓取并旋转地图，就像它是一个真实的三维地球仪一样。你可以将光标悬停在火山标记上，弹出一个窗口，列出火山类型以及其他信息，如其位置、国家和名称。你还可以选择使标记可点击，这样弹出窗口只会在你有意使用鼠标按钮时出现。

如果你查看此图的右上角，你会看到一个工具栏，允许你截屏、平移、缩放等。这些工具非常有帮助，特别是在你需要解析紧密排列的数据点时，例如冰岛的众多火山（图 17-7）。

图 17-7：Plotly Express 根据缩放级别以适当的尺度重新显示数据。

你还可以使用 Plotly 制作 3D 曲面图，其自动工具栏允许多轴旋转。这是一个针对单个火山的示例：

```python
import pandas as pd
import plotly.graph_objects as go

df = pd.read_csv(
    "https://raw.githubusercontent.com/plotly/datasets/master/volcano.csv")
fig = go.Figure(data=[go.Surface(z=df.values)])
fig.update_layout(title='Volcano',
                  autosize=False,
                  width=600, height=600,
                  margin=dict(l=65, r=50, b=65, t=90))
fig.show()
```

与大多数其他地理空间库一样，Plotly 和 Plotly Express 支持*基于瓦片*的地图（参见图 17-4），用于添加街道、地形、图像等。与 GeoPandas 不同，你可以直接访问这些，而无需像 Contextily 这样的单独库。

如果你想快速构建交互式图表，其中你可以通过将光标悬停在区域上来查询地图，或者将用户输入小部件（如滑块）与地图放在同一屏幕上，Plotly 和 Plotly Express 是可靠的选择。借助 Plotly 的 Dash 库（参见第 446 页的“Dash”），你可以将你的工作无缝转换为仪表板。

## **folium**

开源 *folium* 库允许你使用 *Leaflet.JS*（一个强大的 JavaScript 库，用于在大多数移动和桌面平台上构建交互式网络地图应用程序）来可视化地图。folium 于 2013 年首次发布，非常受欢迎，因此你可以在互联网上找到大量材料来帮助你学习如何使用它并根据你的需求进行定制。

使用 folium，你可以从 OpenStreetMap、Mapbox 和 Stamen 等地图服务的多个*瓦片集*中进行选择。瓦片集是栅格或矢量数据的集合，被分割成均匀的方形瓦片网格，最多有 22 个预设缩放级别。它们让你可以毫不费力地制作漂亮的 leaflet 地图：

```python
import folium

map = folium.Map(location=[29.7, -95.2147])
map
```

此 Jupyter Notebook 示例默认使用 OpenStreetMap 瓦片。地图中心的坐标位于纬度和经度（这可能会让你困惑，因为许多库使用现代的经度-纬度顺序）。你可以使用 *LatLong.net* (https://www.latlong.net/geo-tools) 等工具查找地址的这些值，或者只需在线搜索地理特征的坐标。也可以使用光标查询 folium 地图获取此信息。此地图也是可缩放的；当你放大时，你会获得越来越详细的信息，直到耗尽可用的切片集缩放级别。

folium 的另一个优势是它支持 *标记*。你可能见过这些泪滴形的图标，用于在谷歌地图上标识搜索位置。Folium 附带几个预定义的标记，也允许你使用图像或访问免费图标库来构建自定义标记。你还可以包含一个带有内容的弹出窗口。让我们看一个例子：

```python
import folium

map = folium.Map(location=[37.15, -111.1], tiles='stamen terrain')
folium.Marker(location=[37.1, -111.17],
              popup="Water Sample #2",
              icon=folium.Icon(color="black")).add_to(map)
map
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_600_0.png)

此代码使用“Stamen Terrain”切片，描绘了犹他州鲍威尔湖周围的区域。标记代表水质样本的位置，点击它会显示样本编号。

现在让我们重新审视第 467 页“Plotly”中使用的火山数据集。如果你运行代码，可以从 Free onlinewebfonts.com (https://onlinewebfonts.com/fonts) 或 Iconfinder (https://iconfinder.com/) 等网站下载火山图标。

```python
import pandas as pd
import folium
from folium import plugins

f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")
map = folium.Map(tile='Stamen Terrain', control_scale=True)
for index, row in df.iterrows():
    volcano_icon = folium.features.CustomIcon('volcano_icon.png',
                                              icon_size=(25, 25))
    folium.Marker(location=(row['Latitude'], row['Longitude']),
                  popup=row['Type'],
                  icon=volcano_icon,
                  tooltip=(row['Type'],
                           row['Country'],
                           row['Volcano Name'])
).add_to(map)
mini_map = folium.plugins.MiniMap(toggle_display=True)
map.add_child(mini_map)
map
```

此脚本生成另一个火山位置的世界地图。图 17-8 是此地图放大到冰岛的视图，类似于图 17-7。注意自定义火山图标、地形背景、悬停窗口、右下角的索引地图和左下角的比例尺。所有这些只需几行代码即可实现。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_601_0.png)

因为 folium 嵌入了大量信息，文件大小可能会变得相当大。例如，前面的代码生成了一个 138MB 的笔记本文件。

将 folium 与流行的 GeoPandas 库结合是可视化地理参考数据的好方法。假设你正在研究法国巴黎周围的“热岛”效应。你已经在城市东部记录了数千个温度测量值，并且正在使用 GeoPandas 处理这些数据。使用 folium 热图，测量值会根据地图的缩放级别聚合或分离（图 17-9）。你还可以添加时间序列，使你能够查看一天、一个月、一年等时间内的温度变化。并且使用 folium 的 `MarkerCluster` 插件，你可以将相同的技术应用于单个标记。只是不要尝试添加图例；folium 对此功能的支持仅限于分级统计图。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_602_0.png)

folium 库旨在实现简单性、性能和可用性。通过将 GeoPandas 等 Python 库的数据分析能力与 LeafletJS 的制图优势相结合，folium 让你能够生成具有多层数据表示的地图。包含有用的背景（如街道地图和地形地图）极其容易，并且有许多可用的插件来扩展 folium 的功能（参见 https://python-visualization.github.io/folium/plugins.xhtml#folium-plugins/）。

#### ipyleaflet

*ipyleaflet* 开源交互式小部件库基于 ipywidgets (https://github.com/jupyter-widgets/ipywidgets/)。与 folium 类似，ipyleaflet 封装了 LeafletJS，为 Jupyter Notebook 和 JupyterLab 带来制图能力。虽然 folium 被认为更易于使用，但 ipyleaflet 被认为更具可定制性，并提供了更多交互途径。

ipyleaflet 中的一切，如切片地图和标记，都是交互式的，你可以从 Python 或 Notebook 界面动态更新属性。并且因为 ipyleaflet 建立在 ipywidgets 之上，你可以编写使用小部件捕获用户输入的程序。

假设你正在汇编关于陆地撞击坑的统计数据。在此示例中，你使用测量控制小部件和鼠标交互式地查找乍得共和国 Aorounga 陨石坑的半径和面积：

```python
from ipyleaflet import Map, MeasureControl, basemaps

m = Map(basemap=basemaps.OpenTopoMap,center=(19.0933, 19.2431), zoom=11)
measure = MeasureControl(position='bottomleft',
                        active_color = 'black',
                        primary_length_unit = 'kilometers')
m.add_control(measure)
measure.completed_color = 'red'
m
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_604_0.png)

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_604_1.png)

点击地图上的方形（📐）图标会激活测量距离和面积工具。然后你可以点击两个位置以获取它们之间的线性测量值，或绘制一个多边形以获取面积，如前面的示例所示。你甚至可以自定义单位。

另一个有趣的控制选项是 *SplitMap*，它允许你在同一位置比较不同的图层集。假设你正在研究欧洲的夜景，并且好奇是哪个城市导致了明亮的光簇。只需几行代码，你就可以生成一个双层显示来回答这个问题：

```python
from ipyleaflet import Map, basemaps, basemap_to_tiles, SplitMapControl

m = Map(center=(42.6824, 365.581), zoom=5)
left_layer = basemap_to_tiles(basemaps.Esri.WorldStreetMap)
right_layer = basemap_to_tiles(basemaps.NASAGIBS.ViirsEarthAtNight2012)
control = SplitMapControl(left_layer=left_layer, right_layer=right_layer)
m.add_control(control)
m
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_605_0.png)

前面的代码生成了一个“分割”地图，左侧是城市和街道，右侧是夜间卫星视图。你可以抓住屏幕中央的圆形“|||”标记，并将其拖动到任一侧，以扩展其中一个地图而牺牲另一个地图（图 17-10）。这让你可以窥视夜间地图下方，看到城市和道路，而无需通过将一张地图与另一张地图组合或调整上方地图的透明度来使地图变得杂乱。你还可以放大以查看较小的城市。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_606_0.png)

图 17-10：SplitMap 边界拖动到右侧

*放大镜* 是一个特别有趣的功能，它允许你在不改变地图整体缩放级别的情况下查看细节。当它激活时，你只需将光标移动到地图上的一个圆圈，即可在圆圈内获得放大视图（图 17-11）。它适用于任何缩放级别和所有可用的基础地图。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_606_1.png)

图 17-11：ipyleaflet 中的放大镜选项

大部分功能，以及标记聚类之类的东西，在 folium 中也可用，尽管你可能需要使用插件 (https://python-visualization.github.io/folium/plugins.xhtml#folium-plugins/) 来复制你在 ipyleaflet 中可以做的事情。然而，这种功能重叠不包括将用户交互（如选择）返回到 Python 进行进一步处理的方法，因为 folium 只提供从 Python 到 JavaScript 地图的单向路径。

> 与 ipyleaflet 类似，Jupyter-gmaps (https://github.com/pbugnion/gmaps/) 也建立在 Jupyter 交互式小部件框架之上，但它在 Jupyter 和 Google Maps 之间架起桥梁，而不是 Leaflet.JS。

#### GeoViews：HoloViz 方法

HoloViz 维护的库（在第 16 章讨论，参见图 16-9）为处理地理空间数据提供了一个统一的解决方案。这包括仪表板和其他类型的交互式可视化。在这个开源库集合中，HoloViews 为地理空间数据提供了大量支持，包括执行基本地球科学工作的能力。

对于更高级的工作，特别是涉及地图投影的工作，HoloViz 包含一个名为 GeoViews 的专用地理空间库。GeoViews 建立在 HoloViews 之上，其地理绘图类型基于 Cartopy 库，可以使用 Matplotlib 或 Bokeh 作为绘图后端。

GeoViews 让你处理大型、多维的地理数据集，快速可视化子集或组合，并访问底层原始数据。它旨在与 Iris 和 xarray 库一起工作，并可以接受多种数据格式，包括 NumPy 数组、pandas DataFrames 和 GeoPandas GeoDataFrames。在这些情况下，数据被包装在 HoloViews 或 GeoViews 对象中，该对象提供即时交互式可视化（参见第436页的“HoloViews”）。地理投影使用了功能强大的Cartopy坐标参考系统。

与其他地理空间库一样，GeoViews让你能够访问各种有用的数据库、多边形集（例如用于国家边界的）以及街道和地形的瓦片地图。只需几行代码即可生成图表，正如这个来自官方网页的Jupyter Notebook示例所示：

```
import geoviews as gv
import geoviews.feature as gf
from cartopy import crs

gv.extension('bokeh')
(gf.ocean + gf.land + gf.ocean * gf.land * gf.coastline * gf.borders).opts(
    'Feature', projection=crs.Geostationary(), global_extent=True, height=325).cols(3)
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_608_0.png)

GeoViews对GeoPandas数据结构的支持，使得绘制shapefile文件和分级统计图变得轻而易举。这是一个使用GeoPandas数据集绘制人类人口分级统计图的示例：

```
import geopandas as gpd
import geoviews as gv
from cartopy import crs

gv.extension('bokeh')
gv.Polygons(gpd.read_file(gpd.datasets.get_path('naturalearth_lowres')),
            vdims=['pop_est', ('name', 'Country')]).opts(width=600,
            projection=crs.Robinson())
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_609_0.png)

最后，这是一个带有变化的火山示例。由于GeoViews是HoloViz的一部分，你可以选择使用hvPlot进行绘图，我个人觉得它更容易使用（很像Plotly Express与Plotly的区别）：

```
import pandas as pd
import holoviews as hv
import hvplot.pandas

f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")

# Reassign the dataframe with only 3 volcano types:
df = df[(df['Type'] == 'Cone') |
        (df['Type'] == 'Stratovolcano') |
        (df['Type'] == 'Shield volcano')]
marker = hv.dim('Type').categorize({'Cone': 'triangle',
                                   'Shield volcano': 'circle',
                                   'Stratovolcano': 'square'})

size = hv.dim('Type').categorize({'Cone': 6,
                                 'Shield volcano': 5,
                                 'Stratovolcano': 4})

df.hvplot.points('Longitude', 'Latitude',
                 color='Type',
                 marker=marker,
                 size=size,
                 hover_cols=['Volcano Name'],
                 coastline=True)
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_610_0.png)

在这种情况下，除了盾状火山、层状火山和锥形火山之外的所有火山类型都从DataFrame中被移除了❶。然后，地图被定制为使用独特的形状❷、大小和颜色来绘制这些火山类型。虽然这里没有展示，但你也可以选择分配默认的形状和大小。

请注意右侧的工具栏，上面有平移、缩放、保存等图标，以及可自定义的悬停窗口。遗憾的是，没有像Plotly Express那样可以旋转正交投影地球仪的工具，因为hvPlot只使用Bokeh而不是Plotly作为绘图后端。

GeoViews的一个主要卖点是，它是一个整体的、前瞻性的解决方案的一部分，旨在满足你所有的绘图和地图制作需求。另一方面，与其他库相比，其文档有些有限。

#### KeplerGL

*KeplerGL JupyterLab扩展*是一个先进的开源地理空间库，构建在Mapbox GL (https://www.mapbox.com/) 和 deck.gl (https://deck.gl/) 之上。后者是一个由WebGL（GPU）驱动的框架，用于使用分层方法可视化探索大型数据集。它拥有广泛的图层类型目录，用于位图、图标、点云、网格、等高线、地形等（参见 https://deck.gl/docs/api-reference/layers/）。

Uber开发了KeplerGL (https://kepler.gl/)，作为一个基于Web的工具，旨在让不同经验和技能水平的用户更容易创建有意义的数据可视化。它专为处理大型地理空间数据集而设计，特别是与移动性相关的数据集。它包含令人印象深刻的功能，包括一个GUI（图17-12），允许你拖放数据集、使用内置的时间序列动画、进行3D可视化、处理数百万个数据点、即时执行空间聚合，以及通过调整颜色、更改大小、过滤等来自定义地图。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_611_0.png)

图17-12：KeplerGL用于自定义地图的界面在JupyterLab中运行（由KeplerGL提供）。

通过在Jupyter中运行KeplerGL GUI，你可以完全避开Python。你可以将数据文件拖放到浏览器中，使用不同的地图图层进行可视化，通过过滤和聚合来探索它，最终将最终的可视化导出为静态地图或动画视频。该网站将引导你完成地图制作工作流程（https://docs.kepler.gl/docs/user-guides/b-kepler-gl-workflow/），并展示如何使用GUI的友好菜单（图17-13）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_612_0.png)

图17-13：KeplerGL界面中用于选择地图图层类型的菜单（由KeplerGL提供）

KeplerGL提供了一组Mapbox底图作为背景，包括陆地、水域、道路、建筑物轮廓、3D建筑物和标签。你需要向Mapbox注册，免费计划每月提供50,000次地图下载，足以满足大多数小型应用的需求。你还被限制使用CSV、GeoJSON、pandas DataFrame或GeoPandas GeoDataFrame格式的数据，这排除了实时流传输。

设置和使用KeplerGL比其他地理空间库稍微复杂一些。它在JupyterLab中工作，并且（目前）必须使用Python的标准包管理器（pip）安装，而不是使用conda或conda-forge。

#### pydeck

*pydeck*图形库是一组Python绑定，针对Jupyter Notebook环境进行了优化，用于使用deck.gl进行空间可视化。如上一节所述，deck.gl是一个由WebGL驱动的框架，用于使用分层方法可视化探索大型数据集。

pydeck库让你能够在Python中访问完整的deck.gl图层目录。你可以创建漂亮的deck.gl地图（图17-14），而无需使用大量JavaScript，并且可以将这些地图嵌入Jupyter notebook或导出为独立的HTML文件。该库旨在与流行的JavaScript底图提供商（尤其是Mapbox）协同工作，但其他地图瓦片解决方案（如OpenStreetMap）可能具有不同程度的兼容性。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_613_0.png)

图17-14：英国人身伤害道路事故
(https://pydeck.gl/gallery/hexagon_layer.xhtml)

Pydeck支持大规模更新，例如对数十万个2D和3D可视化数据点进行颜色更改或数据修改。与ipyleaflet类似，它支持双向通信，通过这种方式，在可视化中选择的数据可以传回Jupyter Notebook内核。例如，你可以将从政府来源加载到地图中的几何数据传递到pandas DataFrame中。

让我们再次访问我们的火山数据库。以下代码片段在Jupyter notebook中输入，将数据加载为pandas DataFrame，然后生成一个聚焦于非洲之角的全球地图：

```
import pandas as pd
import pydeck as pdk

f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")

layer = pdk.Layer(
    'ScatterplotLayer',
    df,
    get_position=['Longitude', 'Latitude'],
    auto_highlight=True,
    get_radius=10_000,
    radius_min_pixels=1,
    radius_max_pixels=10_000,
    get_fill_color='[255, 255, 255]',
    pickable=True
)

view_state = pdk.ViewState(
    longitude=42.59,
    latitude=11.82,
    zoom=5,
    min_zoom=1,
    max_zoom=8,
    pitch=0,
    bearing=0
)

r = pdk.Deck(layers=[layer], initial_view_state=view_state)
r.to_html("scatterplot_layer.xhtml")
```

在导入库并将CSV文件读取为DataFrame后，你调用pydeck的`Layer`方法并选择一个`ScatterplotLayer` ❶。在此过程中，你还将点的半径设为10公里，颜色设为白色，并使其“可选取”，这样你就可以将光标悬停在每个点上，查看DataFrame中的相关数据（如地图上“Dama Ali”火山所示）。

接下来，你需要设置`view_state`，它告诉pydeck将地图居中于何处、缩放多远，以及`pitch`和`bearing` ❷。后两者允许你生成倾斜视图，如图17-14所示。最后，你告诉pydeck如何渲染地图并将其保存为HTML文件 ❸。

如果你花几分钟玩一下这个示例，一些问题就会变得明显。要为每种火山分配唯一的颜色，你需要使用以下代码在DataFrame中创建一个新列：

```python
color_lookup = pdk.data_utils.assign_random_colors(df['Type'])
df['color'] = df.apply(lambda row: color_lookup.get(row['Type']), axis=1)
```

同样，如果你想要图例，你需要使用像Matplotlib这样的外部库来制作一个（搜索`matplotlib.pyplot.colorbar`），然后将其渲染在你的pydeck可视化旁边。与Plotly Express和hvPlot示例相比，这两项任务在后者中要么极其直观，要么完全自动。

这些问题部分源于pydeck的不成熟，到你阅读本文时可能已得到解决。然而，目前的要点是，pydeck最好保留用于处理大型数据集的数据分析用例——而这正是它的优势所在。

使用pydeck，你可以用Python访问*Google Earth Engine* (https://earthengine.google.com/)，这是一个用于处理卫星图像和其他地球观测数据的云计算平台。Earth Engine托管了一个多PB级的地理空间数据集和卫星图像目录，其中包括可追溯至40多年前的历史地球图像。它每天摄取图像，将其存储在公共数据档案中，然后供学术、非营利、商业和政府用户免费进行全球规模的数据挖掘。

除了允许访问大型地理空间数据仓库外，Earth Engine还提供了分析大型数据集所需的计算能力、API和其他工具。根据网站介绍，这些工具提供了行星级的分析能力，使科学家、研究人员和开发人员能够检测变化、绘制趋势并量化地球表面的差异。

*pydeck-earthengine-layer*封装器 (https://github.com/UnfoldedInc/earthengine-layers/tree/master/py/) 使用Earth Engine API的deck.gl层将pydeck连接到Google Earth Engine (https://earthengine-layers.com/)。这使得用Python可视化海量地理空间数据集成为可能。该pydeck封装器于2020年发布，可通过conda-forge轻松安装。要使用它，你需要使用启用了Earth Engine的Google帐户进行身份验证（你可以在https://earthengine.google.com/new_signup/注册）。

虽然Earth Engine可视化通常是基于栅格的，但pydeck使你能够混合栅格和矢量图形，从而开辟新的可视化机会。你可以添加交互性，例如基于悬停的工具提示，并且你可以将Earth Engine数据解释为地形高程以3D方式显示它们。你甚至可以使用Earth Engine *platform* (https://earthengine.google.com/platform/) 上传和操作自己的数据集。

为了帮助你入门，Earth Engine附带了许多预打包的数据集 (https://developers.google.com/earth-engine/datasets/) 和示例案例研究 (https://earthengine.google.com/case_studies/)。借助pydeck和Earth Engine，你可以监测降雨和洪水、植被变化、森林火灾和森林砍伐、城市扩张等，而无需将数千张卫星图像下载到你的计算机上。

如果你预计会经常处理“行星级”数据集，pydeck是一个很好的解决方案。它也比KeplerGL更容易安装，因为你可以使用conda-forge。虽然在处理较小数据集以进行快速简单绘图方面，它无法与Plotly Express或hvPlot竞争，但随着产品的成熟，这一差距应该会开始缩小。

#### Bokeh

Bokeh在第16章中介绍过，是Python的主要绘图库之一。与Matplotlib和Plotly库一样，它也自带地理空间功能 (https://docs.bokeh.org/en/latest/docs/user_guide/geo.xhtml)。

Bokeh可以接受来自多种来源的地理空间数据，包括GeoPandas和GeoJSON。它也可以使用采用Web墨卡托投影的XYZ瓦片服务。通过`gmap()`方法，你可以在Google地图上绘制图形，但你必须向该方法传递一个Google API密钥，并且任何使用Bokeh与Google地图的操作都必须在Google的服务条款范围内。

尽管Bokeh让你能够重现其他库中可用的地理空间功能，例如分级统计图、热力图、地图瓦片等，但你可能会发现这个过程更加困难。一个常见的用户抱怨是文档和学习资源有限。初学者也可能在“中层”API上遇到困难，它虽然不算难，但也不算容易。这在一定程度上可以通过使用像hvPlot这样的高级API来缓解，它使用Bokeh作为其绘图后端。

### 选择GeoVis库

至此，你可能已经得出结论：在Python中选择任何类型的可视化库都像购买一辆新车。你永远无法在一个地方获得所有你想要的功能，对于每一个真正有用的功能，都有一个相应的限制迫使你妥协。

然而，希望是存在的。得益于像Contextily、IPYMPL、hvPlot等“桥接”库，地理空间绘图库之间的界限正变得越来越模糊。此外，大多数库都可以与GeoPandas（Python处理地理空间数据的主力）配合使用，而像Datashader这样的库可以帮助绘制大型数据集。

尽管如此，仍然存在一些重要的差异，可以为你选择使用哪个库或哪些库提供参考。如前一章所述，成熟度可能是绘图库之间的一个区分因素。图17-15显示了截至2022年各种GeoVis库的年龄。此图与图16-26的比例相同，如果你比较两者，你会发现即使是最古老的GeoVis库，其年龄也不到最古老的信息可视化和科学可视化库的一半。

图17-15：GeoVis库的相对年龄

尽管如此，围绕GeoPandas、folium和Plotly等成熟且广泛使用的库的大量讨论意味着你会找到大量关于如何使用它们的资料。它们将经过更多实战检验，你不太可能成为第一个遇到令人沮丧的错误或致命限制的人。与此同时，一些较年轻的库具有“老根基”。例如，geoplot构建在Cartopy之上，GeoViews构建在HoloViews和Cartopy之上，后两者的用户数量都是GeoViews本身的10倍。一个库是否成熟且使用广泛，在一定程度上取决于它所构建的库。

为了进一步区分这些库，让我们关注其优势。本书假设大多数科学家希望尽可能抽象掉编程，只学习一个API。为此，图17-16中的阴影单元格表示一个库的开箱即用的区分特征，基于开发者的声明、在线教程和评论以及我个人经验等因素的组合。阴影越深越好，限定条件已注明。缺乏阴影并不一定意味着库缺少某个功能，而是意味着1) 它在竞争库中处于次要地位，或2) 它需要使用额外的库来实现。

| 库 | 年龄 | 易用性 | 交互性 | 地图瓦片 | CRS精度 | 大数据 |
|---|---|---|---|---|---|---|
| GeoPandas | | Matplotlib用户 | | | | |
| Cartopy | | Matplotlib用户 | | | | |
| geoplot | | Matplotlib用户 | | | | |
| Plotly | | Plotly Express | | | | |
| folium/ipyleaflet | | folium | | | | |
| GeoViews | | hvPlot | | | | |
| KeplerGL | | 包含GUI | | | | |
| pydeck | | | | Earth Engine | | |
| Bokeh | | | | | | |

图17-16：重要Python地理空间库的优势（带限定条件的阴影）

例如，Cartopy的主要卖点之一是其强大的投影系统，允许进行高度精确的制图，同时能够在参考系之间执行复杂的数据转换。这并不意味着其他库会将纽约市绘制在大西洋中央，只是意味着在处理投影方面，它们以及构建在其上的库都次于Cartopy。因此，如果此功能对你非常重要，Cartopy、geoplot和GeoViews应该在你的考虑范围内。

folium和ipyleaflet库提供了大量易于访问的地图瓦片。GeoPandas通过Contextily库提供对这些瓦片的访问。虽然这不是一个难以逾越的障碍，但它确实违背了*科学第一，编程第二*的前提。

如果你预计要做大量的遥感工作，pydeck库可以轻松连接到拥有PB级卫星图像的Google Earth Engine。

当谈到易用性时，Plotly Express 和 folium 无出其右。它们代表了绘图的“甜蜜点”，只要不使用超大数据集，就能很好地完成许多任务。要体会这一点，可以尝试用其他库和相同的代码量来复现图 17-7 中的 Plotly Express 地图，如第 467 页所示。

如果你已经是 seaborn 和 Matplotlib 的用户，那么 GeoPandas、Cartopy 和 geoplot 应该会感觉比较直观。GeoViews 的文档有限，但你可以使用同属 HoloViz 家族的 hvPlot，它是一个易于使用的、类似“Plotly Express”的绘图选项（参见第 476 页的“GeoViews：HoloViz 方法”）。

GeoViews 似乎在某种程度上满足了所有要求。它是一个单一的、全能的、从头到尾的库，作为统一的 HoloViz 家族的一部分，可能会让你在未来处于有利地位。GeoViews 于 2016 年首次发布，有时间发展其受欢迎程度，并且希望也能完善其支持文档。

就数据规模而言，大多数库绘制数十万个点都没有问题，但许多库在处理更大的数据集时开始力不从心。这在一定程度上可以通过 Datashader 来缓解。虽然它本身不是一个地理空间库，但对于处理真正大型地理空间数据集的科学家来说，它是一个必备库。它将可视化过程分解为多个步骤并行运行，从而快速为大型数据集创建显示。同样，pydeck 可以帮助你管理通过 Google Earth Engine 等网站获得的海量数据集。

最后，仅仅因为 GeoPandas 没有满足许多要求，并不意味着你不会使用它。它仍然是处理地理空间数据最流行的方式。只是有更好的方法来绘制和探索结果。

### 总结

地理空间数据包括矢量和/或栅格数据，其中包含对地理位置的引用。在本章中，我们回顾了用于绘制此类数据的更重要的 Python 库。

用于解析地理空间数据最流行的开源 Python 库是 GeoPandas，它还内置了基于 Matplotlib 的绘图功能。由于许多其他包可以与 GeoPandas 配合使用，你可能会发现自己使用这个库来准备数据，同时使用不同的工具来绘制结果。

与第 16 章讨论的 InfoVis 库一样，你对地理空间绘图库的个人选择在很大程度上取决于你需要绘制什么——现在和将来——以及你愿意付出多少努力。为了帮助你选择，图 17-16 提供了主要地理空间库开箱即用的区分特征摘要。然而，请记住，始终可以使用“桥接”库来拼凑一套自定义的包，以填补缺失的功能。

# 第四部分
## 核心库

在所有对科学重要的 Python 库中，NumPy、Matplotlib 和 pandas 可以说是最重要的。这三个库构成了一个三联画，每一幅都建立在前一幅的基础上。它们共同构成了 Python 中大多数科学和数据分析工作的巨大画布。

是什么让这些库如此重要？首先，它们成熟、可靠，并被许多学科广泛使用。作为成熟的库，它们拥有庞大的支持网络，包括在线论坛、教程和示例用例，以及许多专门介绍每个库的优秀印刷和电子书。此外，它们构成了其他重要库的基础。要熟练地在大多数科学和工程工作中使用 Python，需要具备一些 NumPy、Matplotlib 和 pandas 的知识。

在接下来的三章中，我们将依次介绍每个包。由于每个库都可以用整本书来介绍，我们将重点介绍库的用途、对新用户来说已被证明困难或令人沮丧的部分，以及开始将这些包应用于你自己项目所需的基本功能。

# 18
## NUMPY：数值 Python

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_624_0.png)

*NumPy* 是 *Numerical Python* 的缩写，是 Python 数值计算的基础库。它扩展了 Python 的数学能力，并构成了许多科学和数学包的基础。因此，你需要理解 NumPy 才能有效地使用 Python 的科学库，如 Matplotlib（用于绘图）和 pandas（用于数据分析）。

NumPy 是开源的，并且随 Anaconda 预装。它增强了 Python 标准库中的内置工具，这些工具对于许多数据分析计算来说可能过于简单。使用 NumPy，你可以执行快速操作，包括数学、逻辑、形状操作、排序、选择、I/O、离散傅里叶变换、基本线性代数、基本统计操作、随机模拟等等。

NumPy 的核心是 *array* 数据结构，它基本上是一个值的网格。通过使用预编译的 C 代码、多维数组以及对数组操作的函数，NumPy 加速了较慢算法的运行，并以高效的方式执行高级数学计算。NumPy 还使得处理具有数百万到数十亿个样本的大型统一数据集变得更加容易。

如果不理解数组，就无法理解 NumPy，因此在本章中，我们将首先关注这些特性，然后介绍该库的一些基本功能。如需进一步学习，请访问官方网站（*https://numpy.org/*），其中包含“快速入门”以及更详细的教程和指南。

### 数组简介

在计算机科学中，数组是一种数据结构，包含一组相同大小和数据类型（在 NumPy 中称为 *dtypes*）的元素（值或变量）。数组可以通过非负整数元组、布尔值、另一个数组或整数进行索引。

这是一个二维整数数组的示例，包含一个两行三列的网格。因为数组使用方括号，所以它们看起来很像 Python 列表：

```
array([[0, 1, 2],
       [3, 4, 5]])
```

要从此数组中选择一个元素，可以使用标准的索引和切片技术。例如，要选择元素 2，你需要先索引行，然后索引列，使用 [0][2]（记住：Python 从 0 开始计数，而不是 1）。

你可能想使用数组有几个原因。通过索引访问单个元素非常高效，使得运行时间与数组大小无关。事实上，数组允许你对整个数据块执行复杂的计算，而无需循环遍历并逐个访问每个元素。因此，基于 NumPy 的算法比原生 Python 中的算法运行速度快几个数量级。

除了更快之外，数组将数据存储在连续的内存块中，与内置的 Python 序列（如列表）相比，内存占用显著更小。例如，列表基本上是一个指向（可能）异构 Python 对象的指针数组，这些对象存储在非连续的块中，使其比 NumPy 数组紧凑得多。因此，数组通常是可靠高效存储数据的首选数据结构。例如，流行的 OpenCV 计算机视觉库将数字图像作为 NumPy 数组进行操作和存储。

### 使用维度和形状描述数组

理解数组需要了解它们的布局。数组中的 *维度* 数量是从数组中选择一个元素所需的索引数量。你可以将维度视为数组的 *轴*。

数组的维度数量，也称为其 *秩*，可用于描述数组。图 18-1 是一维、二维和三维数组的图形示例。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_626_0.png)

数组的 *形状* 是一个整数元组，表示数组沿每个维度的大小，从第一个维度（轴 0）开始。图 18-1 中每个数组下方显示了示例形状元组。这些元组中的整数数量等于数组的秩。

一维数组，也称为 *向量*，只有一个轴。这是最简单的数组形式，相当于 Python 的 *list* 数据类型。以下是图 18-1 中 1D 数组在 Python 中的示例：

```
array([5, 4, 9])
```

具有多个维度的数组基本上是数组中的数组。同时具有行和列的数组称为 2D 数组。图 18-1 中的 2D 数组的形状元组为 (2, 3)，因为其第一个轴（0）的长度为 2，第二个轴（1）的长度为 3。

2D 数组用于表示 *矩阵*。你可能还记得数学课上，矩阵是元素（如数字或代数表达式）的矩形网格，按行和列排列，并用方括号括起来。矩阵以优雅紧凑的方式存储数据，尽管包含许多元素，但每个矩阵被视为一个单元。

以下是图 18-1 中 2D 数组在 Python 中的示例：

```
array([[4.1, 2.0, 6.7],
       [0.3, 9.4, 2.2]])
```

具有三个或更多维度的数组称为 *张量*。如前所述，数组可以有任意数量的维度。以下是图 18-1 中 3D 数组的示例：array([[[1, 0, 1, 1],
        [0, 1, 1, 1],
        [1, 1, 0, 1]],

       [[0, 0, 0, 0],
        [0, 0, 0, 0],
        [1, 1, 0, 1]]])

张量在二维显示中可能难以可视化，但Python会尽力帮助你。请注意，构成这个3D网格的两个堆叠矩阵之间用一个空行分隔。你也可以通过计算输出开头的方括号数量来确定数组的秩。连续三个方括号意味着你正在处理一个3D数组。

### 创建数组

NumPy通过其`ndarray`类来处理数组，该类也以别名`array`为人所知。`ndarray`是*N-dimensional*（N维）的缩写，因为这个类可以处理任意数量的维度。NumPy的`ndarray`在创建时具有固定大小，不能像Python列表或元组那样增长。更改`ndarray`的大小会创建一个新数组并删除原始数组。

> **注意**

你应该知道`numpy.array`与Python标准库中的`array.array`不同。后者只是一个一维数组，与NumPy数组相比功能有限。

NumPy提供了几个用于创建`ndarray`的内置函数。这些函数允许你直接创建数组，或将现有的序列数据类型（如元组和列表）转换为数组。表18-1列出了一些更常见的创建函数。我们将在后续章节中更详细地介绍其中一些。你可以在 https://numpy.org/doc/stable/reference/routines.array-creation.xhtml 找到创建函数的完整列表。

表18-1：数组创建函数

| 函数 | 描述 |
| :--- | :--- |
| `array` | 通过推断或指定`dtype`，将（复制）输入序列转换为`ndarray` |
| `asarray` | 类似于`array`，但选项更少，默认情况下不创建副本 |
| `arange` | 类似于内置的range()函数，但返回的是ndarray而不是列表 |
| `linspace` | 返回在指定区间内均匀间隔的数字 |
| `ones` | 生成一个给定形状和dtype的全1 ndarray |
| `ones_like` | 生成一个与输入数组形状和dtype相同的全1 ndarray |
| `zeros` | 生成一个给定形状和dtype的全0 ndarray |
| `zeros_like` | 生成一个与输入数组形状和dtype相同的全0 ndarray |
| `empty` | 为给定形状的新未填充ndarray分配新内存 |
| `empty_like` | 基于输入数组为新的未填充ndarray分配新内存 |
| `full` | 生成一个给定形状和dtype的ndarray，所有值设置为一个填充值 |
| `full_like` | 接受一个输入数组，并生成一个相同形状和dtype的填充数组 |
| `eye` | 返回一个对角线上为1，其他位置为0的方阵（2D数组） |
| `identity` | 类似于eye，但没有指定对角线索引的选项 |

因为数组必须包含相同类型的数据，所以数组需要知道传递给它的dtype。你可以选择让函数推断最合适的dtype（尽管你需要检查结果），或者显式地将dtype作为额外参数提供。

表18-2列出了一些常用的dtype。代码列列出了你可以传递给函数的简写参数（用单引号括起来），例如dtype='i8'，代替dtype='int64'。有关支持的数据类型的完整列表，请访问 https://numpy.org/doc/stable/user/basics.types.xhtml。

表18-2：常用NumPy数据类型

| 类型 | 代码 | 描述 |
|---|---|---|
| bool | ? | 布尔类型（True和False）。 |
| object | 0 | 任何Python对象类型。 |
| string_ | Sn | 固定长度的ASCII字符串类型，每个字符1字节。n参数表示最长字符串的长度，例如's15'。 |
| unicode_ | Un | 固定长度的Unicode类型，字节数取决于平台。n参数表示最长长度，例如'u12'。 |
| int8, uint8 | i1, u1 | 有符号和无符号8位（1字节）整数类型。 |
| int16, uint16 | i2, u2 | 有符号和无符号16位整数类型。 |
| int32, uint32 | i4, u4 | 有符号和无符号32位整数类型。 |
| int64, uint64 | i8, u8 | 有符号和无符号64位整数类型。 |
| float32 | f4 或 f | 单精度浮点类型。 |
| float64 | f8 或 d | 双精度浮点类型，与Python float兼容。 |
| float128 | f16 或 g | 扩展精度浮点类型。 |
| complex64 | c8 | 由两个32位浮点数表示的复数。 |
| complex128 | c16 | 由两个64位浮点数表示的复数。 |
| complex256 | c32 | 由两个128位浮点数表示的复数。 |

对于字符串和Unicode dtype，必须在dtype参数中包含最长字符串或Unicode对象的长度。例如，如果数据集中的最长字符串有12个字符，则分配的dtype应为's12'。这是必要的，因为所有ndarray元素的大小必须相同。无法创建可变长度字符串，因此你必须确保分配足够的内存来容纳数据集中的每个可能字符串。当使用现有输入时，例如将字符串列表转换为数组时，NumPy可以为你进行此计算。

由于dtype使用的内存量是自动分配的（或可以输入），NumPy在创建ndarray时知道要分配多少内存。表18-2中的选择让你可以很好地控制数据在内存中的存储方式，但不要让这吓到你。大多数时候，你只需要知道你使用的基本数据类型，例如浮点数或整数。

### NUMPY如何分配内存

NumPy的精妙之处在于它如何分配内存。下图显示了存储在3x4二维数组中的信息，该数组包含从0到11的数字，由图底部的“Python视图”图表表示。你已经熟悉dtype、维度和数据等参数，因此让我们专注于内存分配和步幅。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_630_0.png)

ndarray的值作为连续的内存块存储在计算机的RAM中，如图中的“内存块”图表所示。这是高效的，因为处理器更喜欢内存中的项目以块的形式存在，而不是随机分散。当你使用Python数据类型（如列表）存储数据时，会发生后者，这些数据类型跟踪内存中对象的指针，产生“开销”，从而减慢处理速度。

为了帮助NumPy解释内存中的字节，dtype对象存储有关数组布局的附加信息，例如数据大小（以字节为单位）和数据的字节顺序。因为我们在示例中使用int32 dtype，所以每个数字占用4字节内存（32位/8位每字节）。

Ndarray带有一个属性strides，它是一个元组，表示在遍历数组时在每个维度上要步进的字节数。这个元组告知NumPy如何从连续的内存块转换到图中所示的Python视图数组。

在图中，内存块由48字节（12个整数 x 每个4字节）组成，一个接一个地存储。数组步幅表示在内存中必须跳过多少字节才能沿某个轴移动到下一个位置。例如，我们必须跳过4字节（1个整数）才能到达下一列，但跳过16字节（4个整数）才能移动到下一行的相同位置。因此，数组的步幅是(16, 4)。

### 使用array()函数

创建数组最简单的方法是将一个序列（如列表）传递给NumPy的`array()`函数，然后将其转换为`ndarray`。我们现在就这样做来创建一个1D数组。我们将首先使用别名`np`导入NumPy（这是惯例，将减少调用NumPy函数所需的输入量）：

```
In [1]: import numpy as np

In [2]: arr1d = np.array([1, 2, 3, 4])

In [3]: type(arr1d)
Out[3]: numpy.ndarray

In [4]: print(arr1d)
[1 2 3 4]
```

你也可以通过将一个变量传递给`array()`函数来创建`ndarray`，如下所示：

```
In [5]: my_sequence = [1, 2, 3, 4]

In [6]: arr1d = np.array(my_sequence)

In [7]: arr1d
Out[7]: array([1, 2, 3, 4])
```

要创建多维数组，请将嵌套序列传递给`array()`，其中每个嵌套序列的长度相同。这里有一个使用列表的示例

### 使用 `arange()` 函数

要创建包含数字序列的数组，NumPy 提供了 `arange()` 函数，它的工作方式类似于 Python 内置的 `range()` 函数，但返回的是数组而非不可变的数字序列。

`arange()` 函数接受与 `range()` 类似的参数。这里，我们创建一个包含从 0 到 9 的整数的一维数组：

```
In [20]: arr1d = np.arange(10)

In [21]: arr1d
Out[21]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

我们还可以添加起始值、停止值和步长参数，来创建一个包含 0 到 10 之间偶数的数组：

```
In [22]: arr1d_step = np.arange(0, 10, 2)

In [23]: arr1d_step
Out[23]: array([0, 2, 4, 6, 8])
```

接下来，我们将序列的起始值设为 5，停止值设为 9：

```
In [24]: arr1d_start_5 = np.arange(5, 10)

In [25]: arr1d_start_5
Out[25]: array([5, 6, 7, 8, 9])
```

`range()` 总是生成整数序列，而 `arange()` 允许你指定数组中数字的数据类型。这里，我们使用双精度浮点数：

```
In [26]: arr1d_float = np.arange(10, dtype='float64')

In [27]: arr1d_float.dtype
Out[27]: dtype('float64')
```

有趣的是，`arange()` 的步长参数可以接受浮点数：

```
In [28]: arr1d_float_step = np.arange(0, 3, 0.3)

In [29]: arr1d_float_step
Out[29]: array([0. , 0.3, 0.6, 0.9, 1.2, 1.5, 1.8, 2.1, 2.4, 2.7])
```

> **注意**

*当 `arange()` 与浮点数参数一起使用时，由于浮点数精度有限，通常无法预测获得的元素数量。因此，最好使用 NumPy 的 `linspace()` 函数，它接收的是所需元素数量的参数，而不是步长参数。我们稍后会介绍 `linspace()`。*

使用 `arange()` 和 `reshape()` 函数，你可以用一行代码创建一个多维数组——并生成大量数据。`arange()` 函数创建一个一维数组，而 `reshape()` 则根据形状参数将这个线性数组划分为不同的部分。下面是一个使用三维形状元组 `(2, 2, 4)` 的示例：

```
In [30]: arr3d = np.arange(16).reshape(2, 2, 4)
In [31]: print(arr3d)
[[[ 0  1  2  3]
  [ 4  5  6  7]]

 [[ 8  9 10 11]
  [12 13 14 15]]]
```

因为数组需要是对称的，所以形状元组各维度的乘积必须等于数组的大小。在这种情况下，`(8, 2, 1)` 和 `(4, 2, 2)` 是可行的，但 `(2, 3, 4)` 会引发错误，因为生成的数组有 24 个元素，而你指定了 16 个 (`np.arange(16)`)：

```
In [32]: arr3d = np.arange(16).reshape(2, 3, 4)
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp\ipykernel_19556\3404575613.py", line 1, in <module>
    arr3d = np.arange(16).reshape(2, 3, 4)

ValueError: cannot reshape array of size 16 into shape (2,3,4)
```

### 使用 `linspace()` 函数

NumPy 的 `linspace()` 函数在定义的区间内创建一个包含均匀间隔数字的 ndarray。它基本上是 `arange()` 函数的变体，使用 `num`（样本数量）参数而不是步长参数。`num` 参数决定了数组中将有多少个元素，函数会计算中间的数字，使它们之间的间隔相等。

假设你想要一个大小为 6、值在 0 到 20 之间的数组。你只需要向函数传递起始值、停止值和 `num` 值，如下所示，为了清晰起见使用了关键字参数：

```
In [33]: np.linspace(start=0, stop=20, num=6)
Out[33]: array([ 0., 4., 8., 12., 16., 20.])
```

这生成了一个包含六个浮点值的一维数组，所有值都是均匀间隔的。请注意，停止值 (20) 包含在数组中。

你可以通过将布尔参数 `endpoint` 设置为 `False` 来强制函数不包含端点：

```
In [34]: np.linspace(0, 20, 6, endpoint=False)
Out[34]:
array([ 0. , 3.33333333, 6.66666667, 10. , 13.33333333, 16.66666667])
```

如果你想获取值之间的间隔大小，可以将布尔参数 `retstep` 设置为 `True`。这将返回步长值：

```
In [35]: arr1d, step = np.linspace(0, 20, 6, retstep=True)

In [36]: step
Out[36]: 4.0
```

默认情况下，`linspace()` 函数返回 `float64` 类型的 `dtype`。你可以通过传递 `dtype` 参数来覆盖这一点：

```
In [37]: np.linspace(0, 20, 6, dtype='int64')
Out[37]: array([ 0, 4, 8, 12, 16, 20], dtype=int64)
```

然而，更改数据类型时需要小心，因为由于舍入，结果可能不再是线性空间。

与 `arange()` 一样，你可以即时重塑数组。这里，我们使用相同的 `linspace()` 参数生成一个二维数组：

```
In [38]: np.linspace(0, 20, 6).reshape(2, 3)
Out[38]:
array([[ 0., 4., 8.],
       [12., 16., 20.]])
```

> **注意**

包含三个嵌套列表以创建二维数组：

```
In [8]: arr2d = np.array([[0, 1, 2], [3, 4, 5], [6, 7, 8]])

In [9]: print(arr2d)
[[0 1 2]
 [3 4 5]
 [6 7 8]]
```

每个嵌套列表都成为二维数组中的新行。要从元组构建相同的数组，你需要将第 In [8] 行中的所有方括号 `[]` 替换为圆括号 `()`。

> **注意**

*当你打印数组时，NumPy 会按以下布局显示它：最后一个轴从左到右打印，倒数第二个轴从上到下打印，其余轴也从上到下打印，每个切片之间用空行分隔。因此，一维数组按行打印，二维数组按矩阵打印，三维数组按矩阵列表打印。*

现在，让我们检查一些二维数组的属性，例如它的形状：

```
In [10]: arr2d.shape
Out[10]: (3, 3)
```

它的维度数：

```
In [11]: arr2d.ndim
Out[11]: 2
```

以及它的步幅：

```
In [12]: arr2d.strides
Out[12]: (12, 4)
```

尽管数组中的元素必须是相同的数据类型，但这并不意味着你不能将混合的序列类型（如元组和列表）中的元素传递给 `array()` 函数：

```
In [13]: mixed_input = np.array([[0, 1, 2], (3, 4, 5), [6, 7, 8]])

In [14]: mixed_input
Out[14]:
array([[0, 1, 2],
       [3, 4, 5],
       [6, 7, 8]])
```

这之所以有效，是因为 NumPy 读取的是序列中元素的数据类型，而不是序列本身的数据类型。

然而，如果你尝试传递不同长度的嵌套列表，就不会这么幸运了：

```
In [15]: arr2d = np.array([[0, 1, 2], [3, 4, 5], [6, 7]])

C:\Users\hanna\AppData\Local\Temp\ipykernel_19556\570173853.py:1:
VisibleDeprecationWarning: Creating an ndarray from ragged nested sequences
(which is a list-or-tuple of lists-or-tuples-or ndarrays with different
lengths or shapes) is deprecated. If you meant to do this, you must specify
'dtype=object' when creating the ndarray.
    arr2d = np.array([[0, 1, 2], [3, 4, 5], [6, 7]])
```

你可以通过将 `dtype` 更改为 `object` 来避免此警告，如下所示：

```
In [16]: arr2d = np.array([[0, 1, 2], [3, 4, 5], [6, 7]], dtype='object')

In [17]: print(arr2d)
[list([0, 1, 2]) list([3, 4, 5]) list([6, 7])]
```

请注意，你现在得到的是一个包含列表对象的一维数组，而不是你想要的整数二维数组。就像数学矩阵一样，如果你打算将数组用于数学计算，数组需要具有*相同的行数和列数*（这方面有一定的灵活性，但我们将把它留到“广播”部分讨论）。

现在，让我们看看超过两个维度的数组。`array()` 函数将序列的序列转换为二维数组；将序列的序列的序列转换为三维数组；以此类推。因此，要创建一个三维数组，你需要向函数传递多个嵌套序列。下面是一个使用嵌套列表的示例：

```
In [18]: arr3d = np.array([[[0, 0, 0],
    ...:                 [1, 1, 1]],
    ...:                [[2, 2, 2],
    ...:                 [3, 3, 3]]])

In [19]: arr3d
Out[19]:
array([[[0, 0, 0],
        [1, 1, 1]],

       [[2, 2, 2],
        [3, 3, 3]]])
```

在这个例子中，我们传递了一个包含两个嵌套列表的列表，每个嵌套列表又包含两个嵌套列表。注意输出数组中间有一条空行。这在视觉上分隔了函数创建的两个堆叠的二维数组。

在创建高维数组时，跟踪所有这些括号可能很麻烦，而且对视力有害。幸运的是，NumPy 提供了创建数组的其他方法，可能比 `array()` 函数更方便。我们将在接下来的章节中介绍其中一些方法。

可以创建间距不均匀的序列。例如，`np.logspace()` 函数创建一个对数空间，其中的数字在对数尺度上均匀分布。

`linspace()` 函数允许你控制数组中的元素数量，这在使用 `arange()` 时可能具有挑战性。均匀间隔的数字数组在处理连续变量的数学函数时非常有用。同样，当你需要均匀采样一个对象（例如波形）时，线性空间就派上用场了。要查看 `linspace()` 的一些实用示例，请访问 https://realpython.com/np-linspace-numpy/。

与此类似，`meshgrid()` 函数从两个给定的一维数组创建一个矩形网格。生成的索引矩阵在每个单元格中保存二维空间中每个点的 x 和 y 坐标。虽然 `meshgrid()` 在绘制和插值二维数组时很有用，但 `mgrid()` 函数调用 `meshgrid()` 来生成具有多个维度的密集“网格”。

### 创建预填充数组

为了方便起见，NumPy 允许你使用预填充的 1、零、随机值或你自己选择的值来创建 `ndarray`。你甚至可以创建一个没有预定义值的空数组。这些数组通常在你需要一个结构来保存计算结果、训练机器学习应用程序、创建图像掩码、执行线性代数等时使用。

要创建一个填充零的数组，只需将形状元组传递给 `zero()` 函数，如下所示：

```
In [39]: np.zeros((3, 3))
Out[39]:
array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.]])
```

要创建一个填充 1 的数组，请使用 `ones()` 函数重复此过程：

```
In [40]: np.ones((3, 3))
Out[40]:
array([[1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

`np.eye()` 函数创建一个数组，其中除第 *k* 条对角线（其值等于 1）外，所有项都等于零：

```
In [41]: np.eye(N=3, M=3, k=0)
Out[41]:
array([[1., 0., 0.],
       [0., 1., 0.],
       [0., 0., 1.]])

In [42]: np.eye(N=3, M=3, k=1)
Out[42]:
array([[0., 1., 0.],
       [0., 0., 1.],
       [0., 0., 0.]])
```

默认情况下，这些函数返回 float64 值，但你可以使用 dtype 参数覆盖此设置，例如 dtype=int。
要使用自定义值和数据类型填充数组，请使用 `full()` 函数，语法如下：

```
In [43]: np.full((3, 3), fill_value=5, dtype='int64')
Out[43]:
array([[5, 5, 5],
       [5, 5, 5],
       [5, 5, 5]], dtype=int64)
```

`empty()` 函数返回一个给定形状的新 ndarray，并用给定数据类型的未初始化（任意）数据填充：

```
In [44]: np.empty((2, 3, 2))
Out[44]:
array([[[2.20687562e-312, 2.05833592e-312],
        [5.73116149e-322, 0.00000000e+000],
        [2.35541533e-312, 2.07955588e-312]],

       [[2.05833592e-312, 2.44029516e-312],
        [2.35541533e-312, 2.33419537e-312],
        [0.00000000e+000, 0.00000000e+000]]])
```

根据文档，`empty()` 不会将数组值设置为零，因此可能比 `zeros()` 函数稍快。另一方面，它需要用户手动设置数组中的所有值，因此应谨慎使用。
最后，你可以使用 NumPy 生成伪随机数数组。对于 0 到 1 之间的浮点值，只需将形状元组传递给 `random()`：

```
In [45]: np.random.random((3,3))
Out[45]:
array([[0.16666842, 0.54555604, 0.08931106],
       [0.14603673, 0.84008062, 0.67797898],
       [0.17353608, 0.34648653, 0.97878551]])
```

此外，你还可以生成随机整数、从“标准正态”分布中采样值、就地打乱现有数组的内容等等。我们将在本章后面介绍其中一些选项，你可以在 https://numpy.org/doc/stable/reference/random/generator.xhtml 找到官方文档。

### 访问数组属性

作为对象，ndarray 具有可通过点表示法访问的属性。我们已经看过其中一些，你可以在表 18-3 中找到更多。

表 18-3：重要的 ndarray 属性

| 属性 | 描述 |
| :--- | :--- |
| ndim | 数组的轴（维度）数量 |
| shape | 一个整数元组，表示数组在每个维度上的大小 |
| size | 数组中元素的总数 |
| itemsize | 数组中每个元素的大小（以字节为单位） |
| dtype | 一个描述数组中元素数据类型的对象 |
| strides | 一个字节元组，用于在遍历数组时在每个维度上步进 |

例如，要获取 arr1d 对象的形状，请输入以下内容：

```
In [46]: arr1d = np.arange(0, 4)

In [47]: arr1d.shape
Out[47]: (4,)
```

作为一个一维数组，只有一个轴，因此只有一个索引。注意索引后的逗号，它告诉 Python 这是一个元组数据类型，而不仅仅是括号中的一个整数。

数组的大小是它包含的元素总数。这与 shape 返回的元素的乘积相同。要获取数组的大小，请输入以下内容：

```
In [48]: arr1d.size
Out[48]: 4
```

要获取数组的 dtype，请输入：

```
In [49]: arr1d.dtype
Out[49]: dtype('int32')
```

请注意，即使你使用的是 64 位机器，数字的默认 dtype 也可能是 32 位，例如 int32 或 float32。为确保你使用的是 64 位数字，可以在创建数组时指定 dtype，如下所示（对于 int64）：

```
In [50]: test = np.array([5, 4, 9], dtype='int64')

In [51]: test.dtype
Out[51]: dtype('int64')
```

要获取数组的 strides，请使用点表示法访问 strides 属性：

```
In [52]: arr1d.strides
Out[52]: (4,)
```

在数组中使用字符串时，dtype 需要包含最长字符串的长度。NumPy 通常可以自己弄清楚，如下所示：

```
In [53]: arr1d_str = np.array(['wheat', 'soybeans', 'corn'])

In [54]: arr1d_str.dtype
Out[54]: dtype('<U8')
```

注意 unicode (u) dtype 如何包含数字 8，这是最长字符串项 soybeans 的长度。
要查看每个项的数据类型和位数，请在 dtype 上调用 name 属性，如下所示：

```
In [55]: arr1d_str.dtype.name
Out[55]: 'str256'
```

在这种情况下，数组中的每个项都是一个占用 256 位（8 个字符 x 32 位）的字符串。这与 itemsize 属性不同，后者仅显示单个字符的大小（以字节为单位）：

```
In [56]: arr1d_str.itemsize
Out[56]: 32
```

### 测试你的知识

1.  以下哪项不是数组的特征？
    a. 能够以较小的内存占用实现快速计算
    b. 完全由单一数据类型的元素组成
    c. 最多可容纳四个维度
    d. 提供循环的高效替代方案

2.  二维数组也称为：
    a. 线性数组
    b. 张量
    c. 秩
    d. 矩阵

3.  strides 元组告诉 NumPy：
    a. 数组中不同数据类型的数量
    b. 遍历数组时在每个维度上步进的字节数
    c. 采样数组时的步长
    d. 数组的大小（以字节为单位）

4.  你获得了一个各种尺寸的数字图像数据集，并被要求从每个图像中均匀采样 100 个像素强度。你使用哪个 NumPy 函数来选择采样位置？
    a. arange()
    b. empty()
    c. empty_like()
    d. full()
    e. linspace()

5.  编写一个表达式来生成一个 100 个零的方阵。

### 索引和切片数组

可以使用索引和切片访问 ndarray 中的元素。这使你能够提取元素的值，以及使用赋值语句更改值。数组索引使用方括号 []，就像 Python 列表一样。

#### 索引和切片一维数组

一维数组是零索引的，因此第一个索引始终是 0。对于反向索引和切片，第一个值是 -1。图 18-2 描述了数组中五个元素的索引。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_642_0.png)

如果你熟悉列表索引，那么索引一维数组不会有任何问题。让我们看一些使用正索引和负索引选择元素的示例：

```
In [57]: arr1d = np.array([15, 16, 17, 18, 19, 20])

In [58]: arr1d[0]
Out[58]: 15

In [59]: arr1d[-6]
Out[59]: 15

In [60]: arr1d[-1]
Out[60]: 20
```

要访问数组中的每个其他元素，请包含一个步长值 2：

```
In [61]: arr1d[::2]
Out[61]: array([15, 17, 19])
```

要一次访问多个元素，请使用逗号分隔的索引数组，如下所示：

```
In [62]: arr1d[[0, 2, 4]]
Out[62]: array([15, 17, 19])
```

选择这些元素后，你可以为它们分配一个新值并更改底层数组中的值，如下所示：

```
In [63]: arr1d[[0, 2, 4]] = 0

In [64]: arr1d
Out[64]: array([ 0, 16, 0, 18, 0, 20])
```

你还可以使用数组切片为一组数组元素分配新值。在下一个示例中，我们使用切片将前三个元素更改为值 100：

在前面的例子中，值100被传播到了整个切片。这个过程被称为*广播*。因为数组切片是源数组的视图而非副本，所以对视图的任何修改都会改变原始数组。在处理非常大的数组时，这很有优势，因为它避免了NumPy在运行时进行内存密集型的复制操作。

请注意，即使将数组切片赋值给一个变量，这种赋值行为仍然会持续：

```
In [67]: arr1d = np.array([0, 1, 2, 3, 4])

In [68]: a_slice = arr1d[3:]

In [69]: a_slice
Out[69]: array([3, 4])

In [70]: a_slice[0] = 666

In [71]: arr1d
Out[71]: array([ 0, 1, 2, 666, 4])

In [72]: a_slice[:] = 42

In [73]: arr1d
Out[73]: array([ 0, 1, 2, 42, 42])
```

因为切片本身就是一个数组，它有自己的一套索引，与源数组的索引不同。因此，`a_slice[:]`对应的是`arr2d[3:]`。

要创建一个真正的副本而不是视图，请调用`copy()`方法，如下所示：

```
In [74]: a_slice = arr1d[1:3].copy()

In [75]: a_slice[:] = 55

In [76]: a_slice
Out[76]: array([55, 55])

In [77]: arr1d
Out[77]: array([ 0, 1, 2, 42, 42])
```

现在，`a_slice`数组与`arr1d`是分离的，修改其元素不会影响源数组。

或者，你可以先对切片调用`array`函数，然后再修改结果：

```
In [78]: a_slice = np.array(arr1d[:])

In [79]: a_slice[:] = 55

In [80]: arr1d
Out[80]: array([0, 1, 2, 42, 42])
```

修改`a_slice`数组对`arr1d`没有影响，因为这两个数组代表独立的对象。

#### 二维数组的索引和切片

二维数组使用一对值进行索引。这些值对类似于笛卡尔坐标，不同之处在于行索引（axis-0的值）在列索引（axis-1的值）之前，如图18-3所示。这里再次使用方括号。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_644_0.png)

让我们创建图18-3中的二维数组来进一步研究：

```
In [81]: arr2d = np.arange(1, 10).reshape(3, 3)

In [82]: arr2d
Out[82]:
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])
```

在二维数组中，索引对中的每个值引用的是一个一维数组（一整行或一整列），而不是单个元素。例如，指定整数索引1会输出由二维数组第二行组成的一维数组：

```
In [83]: arr2d[1]
Out[83]: array([4, 5, 6])
```

对二维数组的切片也沿着一维数组进行。这里我们对行进行切片，取最后两行：

```
In [84]: arr2d[1:3]
Out[84]:
array([[4, 5, 6],
       [7, 8, 9]])
```

这产生了一个形状为(2, 3)的二维数组。
要获取二维数组中的整个列，请使用以下语法：

```
In [85]: arr2d[:, 1]
Out[85]: array([2, 5, 8])
```

冒号(:)告诉NumPy取所有行；然后1只选择第1列，这样你就得到了来自arr2d中心列的一维数组。
你也可以使用以下语法提取一列，不过在这种情况下，它不会输出包含该列值的一维数组，而是生成一个形状为(3, 1)的二维数组：

```
In [86]: arr2d[:, 1:2]
Out[86]:
array([[2],
       [5],
       [8]])

In [87]: arr2d[:, 1:2].shape
Out[87]: (3, 1)
```

根据经验，如果你使用整数索引和切片的混合方式对二维数组进行切片，你会得到一个一维数组。如果你沿着两个轴都进行切片，你会得到另一个二维数组。作为参考，请参见图18-4，它展示了使用各种表达式对二维数组进行采样的结果。
与一维数组一样，二维切片是数组的视图，你可以用它来修改源数组中的值。在这个例子中，我们选择图18-3中数组的中间列，并将其所有元素更改为42。

```
In [88]: a2_slice = arr2d[:, 1]

In [89]: a2_slice
Out[89]: array([2, 5, 8])

In [90]: a2_slice[:] = 42

In [91]: arr2d
Out[91]:
array([[ 1, 42, 3],
       [ 4, 42, 6],
       [ 7, 42, 9]])
```

| 表达式 | 形状 |
| :--- | :--- |
| arr2d[0] | (3, ) |
| arr2d[0, :] | (3, ) |
| arr2d[:1, :] | (1, 3) |
| arr2d[1, 1:] | (2, ) |
| arr2d[1:2, 1:] | (1, 2) |
| arr2d[1:, :2] | (2, 2) |
| arr2d[:, 1:] | (3, 2) |

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_646_0.png)

要从二维数组中选择单个元素，请指定一对整数作为元素的索引。例如，要获取第二行和第二列交叉处的元素，请输入以下内容：

```
In [92]: arr2d[1, 1]
Out[92]: 42
```

请注意，这种语法是更传统的嵌套列表语法的简化版本，后者中每个索引都用方括号括起来：

```
In [93]: arr2d[1][1]
Out[93]: 42
```

#### 更高维数组的索引和切片

对超过两个维度的数组进行索引和切片的关键是，将它们视为*一系列堆叠的低维数组*。我们将这些堆叠的数组称为*平面*。与二维数组一样，索引三维数组的顺序由它们的形状元组决定。

让我们从一个形状为(2, 3, 4)的三维数组开始。你可以将形状元组中的第一个值视为该三维数组中二维数组的数量。接下来的两个数字被视为这些二维数组的形状元组，分别代表其行和列。下面是一个例子：

```
In [94]: arr3d = np.arange(24).reshape(2, 3, 4)

In [94]: arr3d
Out[94]:
array([[[ 0,  1,  2,  3],
        [ 4,  5,  6,  7],
        [ 8,  9, 10, 11]],

       [[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])
```

当你查看输出时，你应该看到两个独立的形状为(3, 4)的二维数组堆叠在一起。它们在输出中由一个空格以及第二个二维数组周围的一组新的方括号分隔开。

因为数组包含两个矩阵，所以形状元组中的三维分量是2。这个数字排在第一位，所以你可以将形状元组理解为记录平面数、行数和列数。

为了看看这是如何工作的，让我们使用索引来检索数组中的值20。我们可以使用数组的形状元组（平面、行、列）来指导我们：

```
In [95]: arr3d[1, 2, 0]
Out[95]: 20
```

首先，我们必须选择第二个二维数组，其索引为1，因为Python从0开始计数。接下来，我们使用2选择第三行。最后，我们使用0选择第一列。关键在于按照形状元组的顺序进行操作。数组的维度将告诉你需要多少个索引（三维数组需要三个，四维数组需要四个，依此类推）。

切片也遵循形状元组的顺序。例如，要获取arr3d数组下方二维数组的视图，你可以为平面输入1，然后使用冒号简写符号选择其所有行和列：

```
In [96]: arr3d[1, :, :]
Out[96]:
array([[[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])
```

作为参考，图18-5展示了一些通过三维数组的示例切片及其结果形状。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_648_0.png)

一如既往，修改切片中元素的值会改变源数组，除非该切片是一个副本：

```
In [97]: arr3d[0, :, :] = 0

In [98]: arr3d
Out[98]:
array([[[ 0,  0,  0,  0],
        [ 0,  0,  0,  0],
        [ 0,  0,  0,  0]],

       [[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])
```

在继续之前，让我们练习一下对超过三个维度的数组进行索引和切片。例如，看看下面的四维数组：

```
In [99]: arr4d = np.arange(24).reshape(2, 2, 2, 3)

In [100]: arr4d
Out[100]:
array([[[[ 0,  1,  2],
        [ 3,  4,  5]],

       [[ 6,  7,  8],
        [ 9, 10, 11]]],

      [[[12, 13, 14],
        [15, 16, 17]],

       [[18, 19, 20],
        [21, 22, 23]]]])
```

注意数组如何以四个方括号开头，并使用两个空行来分隔两个堆叠的三维数组。因为我们处理的是一个四维数组，要选择元素20，你需要输入四个索引：

```
In [101]: arr4d[1, 1, 0, 2]
Out[101]: 20
```

这里，从左到右，你将一个四维数组索引到一个三维数组；将一个三维数组索引到一个二维数组；将一个二维数组索引到一个一维数组；并将一个一维数组索引到一个单独的元素。这在图18-6中可能更明显，该图演示了按顺序逐步操作的过程。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_649_0.png)

这种排序方式对于任何维度的数组都适用。
最后，对于四维数组，其中第四维代表时间，将数组视为水平排列而非垂直排列（图18-7）可能很有用。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_650_0.png)

图 18-7：每个 4D 切片可以表示在不同时间采样的相同 3D 数组。

在这种情况下，每个单独的 4D 切片将表示在不同时间点测量的相同数据集（3D 数组）。因此，要查看第一组测量值，你可以输入 `arr4d[0, :, :]`，而对于最后一组测量值，你可以输入 `arr4d[-1, :, :]`。

#### 布尔索引

除了使用数值索引和切片，你还可以使用条件和布尔运算符来选择数组中的元素。这使你无需事先知道元素在数组中的位置就能提取它们。例如，你可能在垃圾填埋场周围有数百个监测井，你想找到所有检测到污染物甲苯超过某个阈值的井。使用布尔索引，你不仅可以识别这些井，还可以根据输出创建一个新的数组。

为了说明，以下条件在数组中搜索所有大于或等于四的整数元素：

```python
In [102]: arr1d = np.array([1, 2, 3, 4, 5])

In [103]: print(arr1d >= 4)
[False False False True True]
```

如你所见，Python 将返回一个布尔值数组，其中条件满足的地方包含 `True` 值。请注意，此语法适用于任何维度的 `ndarray`。

NumPy 也可以在后台使用布尔值，允许你根据条件对数组进行切片：

```python
In [104]: a_slice = arr1d[arr1d >= 4]

In [105]: a_slice
Out[105]: array([4, 5])
```

比较两个数组也会产生一个布尔数组。在这个例子中，我们将 arr_2 中所有大于 arr_1 的值标记为 True：

```python
In [106]: arr_1 = np.random.randn(3, 4)

In [107]: arr_2 = np.random.randn(3, 4)

In [108]: arr_2 > arr_1
Out[108]:
array([[ True,  True, False,  True],
       [ True, False,  True, False],
       [False,  True,  True, True]])
```

布尔索引的一个常见用途是将灰度图像分割为前景和背景部分，这个过程称为阈值处理。这会根据一个截止值生成一个二值图像。下面是一个例子，我们创建一个二维图像数组，然后对大于 4 的值进行阈值处理：

```python
In [109]: img = np.array([
           [12, 13, 14,  4, 16,  1, 11, 10,  9],
           [11, 14, 12,  3, 15,  1, 10, 12, 11],
           [10, 12, 12,  1, 14,  3, 10, 12, 12],
           [ 9, 11, 16,  0,  4,  2,  3, 12, 10],
           [12, 11, 16, 14, 10,  2, 16, 12, 13],
           [10, 15, 16, 14, 14,  4, 16, 15, 12],
           [13, 17, 14, 10, 14,  1, 14, 15, 10]])

In [110]: img_thresh = (img > 4).astype(int)
```

记住，True 求值为 1，False 求值为 0。这使我们可以通过附加 `astype()` 函数并传递整数数据类型，将布尔数组转换为数值数组。
阈值处理后，新数组中的 0 值应该形成数字 4：

```python
In [111]: print(img_thresh)
[[1 1 1 0 1 0 1 1 1]
 [1 1 1 0 1 0 1 1 1]
 [1 1 1 0 1 0 1 1 1]
 [1 1 1 0 0 0 0 1 1]
 [1 1 1 1 1 0 1 1 1]
 [1 1 1 1 1 0 1 1 1]
 [1 1 1 1 1 0 1 1 1]]
```

要基于布尔数组赋值，你需要根据条件索引源数组，然后赋值。在这里，我们将数组中所有值小于 5 的元素赋值为 0：

```python
In [112]: img[img < 5] = 0

In [113]: img
Out[113]:
array([[12, 13, 14,  0, 16,  0, 11, 10,  9],
       [11, 14, 12,  0, 15,  0, 10, 12, 11],
       [10, 12, 12,  0, 14,  0, 10, 12, 12],
       [ 9, 11, 16,  0,  0,  0,  0, 12, 10],
       [12, 11, 16, 14, 10,  0, 16, 12, 13],
       [10, 15, 16, 14, 14,  0, 16, 15, 12],
       [13, 17, 14, 10, 14,  0, 14, 15, 10]])
```

同样，你可以使用索引来更改布尔数组中的整行、整列和整个平面。例如，`img[0] = 0` 会将 `img` 数组第一行的所有元素更改为 0。

在数组中使用布尔值涉及一些特殊之处。使用布尔索引从数组中提取元素默认会创建数据的副本，这意味着无需使用 `copy()` 函数。布尔数组的另一个特性是，在编写比较语句时，必须将 `and` 和 `or` 关键字分别替换为 `&` 和 `|` 字符。

### 测试你的知识

6. 创建一个大小为 30、形状为 (5, 6) 的二维 ndarray。然后，切片数组以采样灰色高亮显示的值：

| 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 6 | 7 | 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 | 16 | 17 |
| 18 | 19 | 20 | 21 | 22 | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 |

7. 重新采样第 6 题中的数组以检索灰色高亮显示的元素：

| 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 6 | 7 | 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 | 16 | 17 |
| 18 | 19 | 20 | 21 | 22 | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 |

8. 切片 `ndarray` 会产生：
   a. 一个新的数组对象
   b. 源数组的副本
   c. 源数组的视图
   d. 一个 Python `list` 对象

9. 使用标量索引和另一个切片的组合切片二维数组会产生：
   a. 一个二维数组
   b. 一个一维数组
   d. 一个单一元素（0D 数组）
   e. 以上都不是

10. 这个数组的秩是多少？

    array([[[[ 0,  1,  2,  3],
            [ 4,  5,  6,  7]],

           [[ 8,  9, 10, 11],
            [12, 13, 14, 15]]],

          [[[16, 17, 18, 19],
            [20, 21, 22, 23]],

           [[24, 25, 26, 27],
            [28, 29, 30, 31]]]])

### 操作数组

NumPy 提供了用于处理现有数组的工具。常见的操作包括重塑数组、交换轴以及合并和拆分数组。这些操作在旋转、放大和平移图像以及拟合机器学习模型等任务中非常方便。

#### 重塑和转置

NumPy 提供了改变数组形状、转置数组（交换列和行）以及交换轴的函数。你已经使用过其中一个，即 `reshape()` 函数。

关于 `reshape()` 需要注意的一点是，与所有 NumPy 赋值一样，它创建的是数组的 *视图* 而不是 *副本*。在下面的例子中，重塑 `arr1d` 数组仅对数组产生临时更改：

```python
In [114]: arr1d = np.array([1, 2, 3, 4])

In [115]: arr1d.reshape(2, 2)
Out[115]:
array([[1, 2],
       [3, 4]])

In [116]: arr1d
Out[116]: array([1, 2, 3, 4])
```

当你想临时更改数组的形状以用于计算，而不复制任何数据时，这种行为很有用。

同样，将数组赋值给新变量只是创建了对源数组的另一个引用。在下面的例子中，尽管将重塑后的 `arr1d` 数组赋值给了一个名为 `arr2d` 的新变量，但更改 `arr2d` 中的值也会更改 `arr1d` 中的相应值：

```python
In [117]: arr2d = arr1d.reshape(2, 2)

In [118]: arr2d
Out[118]:
array([[1, 2],
       [3, 4]])

In [119]: arr2d[0] = 42

In [120]: arr2d
Out[120]:
array([[42, 42],
       [ 3,  4]])

In [121]: arr1d
Out[121]: array([42, 42,  3,  4])
```

显然，这种行为可能会让你感到困惑。如前所述，如果你想从现有数组创建一个独立的 ndarray 对象，请使用 `copy()` 函数。

要就地修改数组而不仅仅是创建视图，请使用 `shape()` 函数并传递一个形状元组：

```python
In [122]: arr1d.shape = (2, 2)

In [123]: arr1d
Out[123]:
array([[42, 42],
       [ 3,  4]])
```

将此代码与 In [114] - Out [116] 进行比较。这里，源数组被永久更改了。

#### 展平数组

有时你会希望将一维数组用作某些过程的输入，即使你的数据是更高维度的。例如，标准绘图程序通常期望简单的数据结构，如列表或单个扁平数组。同样，图像数据通常在输入到神经网络的输入层之前被转换为一维数组。

从高维数组到一维数组的过程称为 *展平*。`ravel()` 函数允许你在创建数组 *视图* 的同时执行此操作。下面是一个例子：

```python
In [124]: arr2d = np.arange(8).reshape(2, 4)

In [125]: arr2d
Out[125]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])

In [126]: arr1d = arr2d.ravel()

In [127]: arr1d
Out[127]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

要在展平时创建数组的副本，你可以使用 `ndarray` 对象的 `flatten()` 方法。因为这会产生副本而不是视图，所以它比 `ravel()` 稍慢。语法如下：

```python
In [128]: arr2d.flatten()
Out[128]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

你也可以通过使用 `shape()` 函数并传递数组中的元素数量来就地展平原始数组：

```python
In [129]: arr2d.shape = (8)

In [130]: arr2d
Out[130]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

记住，你可以通过使用点表示法调用其 `size` 属性来获取数组的大小。

#### 交换数组的列和行

在分析数据时，最好从多个角度进行检查。图 18-8 显示了德克萨斯州三个城市的月平均温度数据。你如何呈现数据，是 *按月份* 还是 *按地点*，这取决于你试图回答的问题以及在报告中打印信息可用的空间大小。

| | 威奇托福尔斯 | 阿马里洛 | 奥斯汀 |
|---|---|---|---|
| 一月 | 42 | 37 | 51.1 |
| 二月 | 45.9 | 40.3 | 55 |
| 三月 | 54 | 47.8 | 61.7 |
| 四月 | 62.6 | 56.3 | 69.3 |

| | 一月 | 二月 | 三月 | 四月 |
|---|---|---|---|---|
| 威奇托福尔斯 | 42 | 45.9 | 54 | 62.6 |
| 阿马里洛 | 37 | 40.3 | 47.8 | 56.3 |
| 奥斯汀 | 51.1 | 55 | 61.7 | 69.3 |

图 18-8：三个德克萨斯州城市的月平均气温（°F），按月份和城市显示

正如 Microsoft Excel 让你轻松地转置列和行一样，NumPy 提供了便捷的 `transpose()` 函数来执行此操作：

```
In [131]: arr2d = np.arange(8).reshape(2, 4)

In [132]: arr2d
Out[132]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])

In [133]: arr2d.transpose()
Out[133]:
array([[0, 4],
       [1, 5],
       [2, 6],
       [3, 7]])
```

这仍然是原始数组的一个视图。要创建一个新数组，你可以添加 `copy()` 函数，如下所示：

```
In [134]: arr2d_transposed = arr2d.transpose().copy()
```

对于更高维度的数组，你可以向 `transpose()` 传递一个轴编号的元组，按你期望的顺序排列。让我们转置一个 3D 数组，使轴重新排序，第三轴在前，第一轴在第二位，第二轴保持不变：

```
In [135]: arr3d = np.arange(12).reshape(2, 2, 3)

In [136]: arr3d
Out[136]:
array([[[0, 1, 2],
        [3, 4, 5]],

       [[6, 7, 8],
        [9, 10, 11]]])

In [137]: arr3d.transpose((2, 1, 0))
Out[137]:
array([[[0, 6],
        [3, 9]],

       [[1, 7],
        [4, 10]],

       [[2, 8],
        [5, 11]]])
```

另一种交换轴的方法是 `swapaxes()`。它接受一对轴并重新排列数组，返回数组的一个视图。这里有一个例子：

```
In [138]: arr3d
Out[138]:
array([[[0, 1, 2],
        [3, 4, 5]],

       [[6, 7, 8],
        [9, 10, 11]]])

In [139]: arr3d.swapaxes(0, 1)
Out[139]:
array([[[0, 1, 2],
        [6, 7, 8]],

       [[3, 4, 5],
        [9, 10, 11]]])
```

#### 连接数组

NumPy 提供了几个函数，让你可以将多个现有数组合并或*堆叠*成一个新数组。让我们首先创建两个 2D 数组，第一个由零组成，第二个由一组成：

```
In [140]: zeros = np.zeros((3, 3))

In [141]: ones = np.ones((3, 3))
```

现在让我们使用 `vstack()` 函数垂直堆叠这两个数组。这将把第二个数组作为沿轴 0 的新行添加到第一个数组：

```
In [142]: np.vstack((zeros, ones))
Out[142]:
array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.],
       [1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

`hstack()` 函数将第二个数组作为新列添加到第一个数组：

```
In [143]: np.hstack((zeros, ones))
Out[143]:
array([[0., 0., 0., 1., 1., 1.],
       [0., 0., 0., 1., 1., 1.],
       [0., 0., 0., 1., 1., 1.]])
```

`row_stack()` 和 `column_stack()` 函数将 1D 数组堆叠成新的 2D 数组。例如：

```
In [144]: x = np.array([1, 2, 3])

In [145]: y = np.array([4, 5, 6])

In [146]: z = np.array([7, 8, 9])

In [147]: np.row_stack((x, y, z))
Out[147]:
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])

In [148]: np.column_stack((x, y, z))
Out[148]:
array([[1, 4, 7],
       [2, 5, 8],
       [3, 6, 9]])
```

你也可以使用深度堆叠函数 (`dstack((x, y, z))`) 沿轴 2 进行列堆叠。这个函数类似于 `hstack()`，不同之处在于它首先将 1D 数组转换为 2D 列向量。

#### 分割数组

NumPy 还允许你分割或*拆分*数组。与连接一样，你可以垂直和水平地执行分割。
这里有一个使用 `vsplit()` 函数的例子。首先，让我们创建一个数组：

```
In [149]: source = np.arange(24).reshape((4, 6))

In [150]: source
Out[150]:
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

要垂直（`axis=0`）将 `source` 数组分成两半，请将数组和 2 作为参数传递给 `vsplit()` 函数：

```
In [151]: split1, split2 = np.vsplit(source, 2)

In [152]: split1
Out[152]:
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11]])

In [153]: split2
Out[153]:
array([[12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

要水平（axis=1）将源数组分成两半，请将数组和 2 作为参数传递给 hsplit()：

```
In [154]: split1, split2 = np.hsplit(source, 2)

In [155]: split1
Out[155]:
array([[ 0,  1,  2],
       [ 6,  7,  8],
       [12, 13, 14],
       [18, 19, 20]])

In [156]: split2
Out[156]:
array([[ 3,  4,  5],
       [ 9, 10, 11],
       [15, 16, 17],
       [21, 22, 23]])
```

在前面的例子中，数组分割必须导致*等分*。使用 split() 函数，你可以沿一个轴将数组分割成多个数组。你向函数传递原始数组和要分割部分的索引，以及一个可选的轴编号（默认为轴 0）。例如，要将源数组分成三个分别有两列、三列和一列的数组，你可以输入以下内容：

```
In [157]: a, b, c = np.split(source, [2, 5], axis=1)

In [158]: a
Out[158]:
array([[ 0,  1],
       [ 6,  7],
       [12, 13],
       [18, 19]])

In [159]: b
Out[159]:
array([[ 2,  3,  4],
       [ 8,  9, 10],
       [14, 15, 16],
       [20, 21, 22]])

In [160]: c
Out[160]:
array([[ 5],
       [11],
       [17],
       [23]])
```

索引 [2, 5] 告诉 NumPy 沿轴 1 在哪里分割数组。要在行上重复此操作，只需将轴参数更改为 0。

### 使用数组进行数学运算

既然你知道了如何创建和操作数组，是时候将它们应用于其主要目的：数学运算了。NumPy 使用两种内部实现来高效地对数组执行数学运算：*向量化*和*广播*。向量化支持大小相等的数组之间的操作，而广播将此行为扩展到具有不同形状的数组。

#### 向量化

ndarray 最强大的特性之一，*向量化*让你可以对数据执行批量操作，而无需显式的 for 循环。这意味着你可以一次性对整个数组应用一个操作，而无需从中选择每个单独的元素。

对于大小相等的数组，算术运算是逐元素应用的，如图 18-9 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_660_0.png)

因为循环是在幕后使用 C 语言实现的代码进行的，所以向量化可以带来更快的处理速度。让我们看一个例子，其中我们比较 Python 中的循环和 NumPy 中的向量化。

首先创建两个包含 100,000 个 0 到 500 之间随机整数的数据集：

```
In [161]: data_a = np.random.randint(500, size=100_000)
In [162]: data_b = np.random.randint(500, size=100_000)
```

现在，创建一个空列表，然后遍历这两个数据集，如果 data_a 中的每个项目也出现在 data_b 中，则将其附加到列表中：

```
In [163]: shared_list = []
In [164]: for item in data_a:
    ...:     if item in data_b:
    ...:         shared_list.append(item)
```

请注意，这也可以使用列表推导式写成 `shared_list = [item for item in data_a if item in data_b]`。

根据你的硬件，你可能需要等待大约五秒或更长时间才能完成此循环。

这是列表中的前三个值（你的可能不同，因为这些是随机生成的）：

```
In [165]: shared_list[:3]
Out[165]: [326, 159, 155]
```

让我们使用 NumPy 的 `isin()` 函数重复此练习。这个优化过的函数将目标数组中的每个元素与另一个数组进行比较，并返回一个布尔值。我们可以将其与索引结合使用，以返回值为 `True` 的元素：

```
In [166]: data_a[np.isin(data_a, data_b)]
Out[166]: array([326, 159, 155, ..., 136, 416, 307])
```

与之前的标准 Python 循环相比，此计算几乎瞬间完成。

向量化还允许更简洁、可读的代码，可以类似于数学表达式。例如，要将两个数组相乘，你可以放弃编写嵌套循环，只需声明 `arr1 * arr2`，如下所示：

```
In [167]: arr1 = np.array([[1, 1, 1], [2, 2, 2]])

In [168]: arr1
Out[168]:
array([[1, 1, 1],
       [2, 2, 2]])

In [169]: arr2 = np.array([[3, 3, 3], [4, 4, 4]])

In [170]: arr2
Out[170]:
array([[3, 3, 3],
       [4, 4, 4]])

In [171]: arr1 * arr2
Out[171]:
array([[3, 3, 3],
       [8, 8, 8]])
```

此行为适用于所有基本算术运算，包括加法、减法、乘法和除法。

#### 广播

*广播*技术允许对不同形状的数组进行操作。要理解其工作原理，请参考图18-10，其中展示了一个包含四个元素的一维数组与一个包含单个元素的一维数组相乘的情况。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_662_0.png)

如图所示，较小的数组会在较大的数组上扩展，直到两者形状兼容。形状为`(1,)`的数组会变成形状为`(4,)`的数组，其单个值被重复，以便进行逐元素乘法运算。同样的行为也适用于标量与数组之间的运算。

要使广播生效，两个数组的维度必须兼容。当两个维度相等或其中一个为1时，它们就是兼容的。NumPy通过比较数组形状元组来确定这种兼容性，从尾部（最右侧）维度开始向左比较。例如，要检查不同的24元素三维数组是否可广播，NumPy会比较它们的形状元组，如图18-11所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_662_1.png)

从尾部维度❶开始，NumPy确定两对数组都是兼容的，因为至少有一个维度等于1。在下一次比较❷中，这一点同样成立，但底部那对数组在最后一次比较❸中失败了，因为6和3不相等。因此，我们无法在这两个数组之间执行任何数学运算。

相比之下，在图18-12中，一个二维数组和一个一维数组是兼容的，因此一维数组可以向下广播以填充缺失的行。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_663_0.png)

这允许进行逐元素加法。广播可以根据需要沿行、列或平面进行。有关广播的更多信息，包括一个实际示例，请访问 https://numpy.org/doc/stable/user/basics.broadcasting.xhtml。

#### 矩阵点积

在NumPy中，数组之间的基本乘法是逐元素执行的。换句话说，一个数组中的每个元素都与第二个数组中的对应元素相乘。这包括二维数组（也称为矩阵）的乘法。

然而，你可能还记得数学课上讲过，正确的矩阵乘法涉及对行和列进行操作，而不是对元素进行操作。这就是*矩阵点积*，其中第一个矩阵的水平行与第二个矩阵的垂直列相乘，然后将结果相加，如图18-13中灰色阴影值所示。这个过程不仅不是*逐元素*的，而且还是不可交换的，因为`arr1 * arr2`不等于`arr2 * arr1`。

![](img/e92e1e0ed0cce5fb2f880d790d8e9b32_663_1.png)

要以这种方式计算两个矩阵的乘积，NumPy提供了`dot()`函数。以下是使用图18-13中矩阵的示例：

```
In [172]: arr1 = np.array([[0, 1], [2, 3]])

In [173]: arr2 = np.array([[4, 5], [6, 7]])

In [174]: np.dot(arr1, arr2)
Out[174]:
array([[ 6,  7],
       [26, 31]])
```

你也可以使用替代语法`arr1.dot(arr2)`来计算点积。

除了点积，NumPy还提供了其他用于执行线性代数的函数。要查看完整列表，请访问 https://numpy.org/doc/stable/reference/routines.linalg.xhtml。

#### 数组的递增和递减

你可以使用增强运算符（如`+=`）来更改数组中的值，而无需创建新数组。以下是一些使用一维数组的示例：

```
In [175]: arr1d = np.array([0, 1, 2, 3])

In [176]: arr1d += 10

In [177]: arr1d
Out[177]: array([10, 11, 12, 13])

In [178]: arr1d -= 10

In [179]: arr1d
Out[179]: array([0, 1, 2, 3])

In [180]: arr1d *= 2

In [181]: arr1d
Out[181]: array([0, 2, 4, 6])
```

在这些情况下，标量值会应用于数组中的每个元素。

### 使用NumPy函数

与Python标准`math`模块类似，NumPy也自带一套数学函数。这些函数包括通用函数和聚合函数。*通用*函数（也称为*ufunc*）以逐元素的方式操作，并生成一个与输入大小相同的新数组。*聚合*函数作用于整个数组并产生一个单一值，例如数组中所有元素的和。

#### 通用函数

执行简单逐元素变换（如取对数或对元素求平方）的通用函数被称为*一元*ufunc。要使用它们，请调用函数并传递一个ndarray，如下所示：

```
In [182]: arr1d = np.array([10, 20, 30, 40])

In [183]: np.log10(arr1d)
Out[183]: array([1. , 1.30103 , 1.47712125, 1.60205999])

In [184]: np.square(arr1d)
Out[184]: array([ 100, 400, 900, 1600], dtype=int32)
```

一些更有用的一元ufunc列在表18-4中。你可以在 https://numpy.org/doc/stable/reference/ufuncs.xhtml#ufuncs/ 找到完整列表。

**表18-4：有用的NumPy一元通用函数**

| 函数 | 描述 |
| :--- | :--- |
| abs | 计算每个元素的绝对值 |
| fabs | 计算每个元素的绝对值并返回浮点数 |
| all | 测试沿轴的所有数组元素是否都为True |
| any | 测试沿轴的任何数组元素是否为True |
| ceil | 计算大于或等于每个元素的最小整数 |
| floor | 计算小于或等于每个元素的最大整数 |
| clip | 将数组中的值限制在指定的最小、最大范围内 |
| round | 将数组中的值四舍五入到指定的小数位数 |
| exp | 计算每个元素的指数（ex） |
| log, log10, log2 | 计算每个元素的自然对数、以10为底的对数或以2为底的对数 |
| rint | 将元素四舍五入到最接近的整数，保留数据类型 |
| sign | 计算每个元素的符号（正=1，零=0，负=-1） |
| sqrt | 计算每个元素的平方根 |
| square | 计算每个元素的平方 |
| modf | 将数组的小数部分和整数部分作为新数组返回 |
| isnan | 返回一个布尔数组，指示NaN（非数字）值 |
| degrees | 将表示弧度的元素转换为度 |
| radians | 将表示度的元素转换为弧度 |
| cos, sin, tan | 计算每个元素的余弦、正弦或正切 |
| cosh, sinh, tanh | 计算每个元素的双曲余弦、双曲正弦或双曲正切 |
| arccos, arcsin, arctan | 计算每个元素的反三角函数 |
| arccosh, arcsinh, arctanh | 计算每个元素的反双曲三角函数 |
| sort | `arr.sort()`原地排序；`np.sort()`返回排序后的副本 |

接受两个数组作为输入并返回单个数组的通用函数称为*二元*ufunc。以下二元函数在两个数组中查找最大值和最小值，并将它们返回到新数组中：

```
In [185]: a = np.array([1, 2, 500])

In [186]: b = np.array([0, 2, -1])

In [187]: np.maximum(a, b)
Out[187]: array([ 1, 2, 500])

In [188]: np.minimum(a, b)
Out[188]: array([ 0, 2, -1])
```

其他一些二元函数列在表18-5中。

**表18-5：有用的NumPy二元通用函数**

| 函数 | 描述 |
| :--- | :--- |
| add | 逐元素相加数组 |
| subtract | 从第一个参数数组中逐元素减去第二个参数数组 |
| multiply | 逐元素相乘数组 |
| divide | 逐元素除数组 |
| floor_divide | 除数组并截断余数 |
| power | 将第一个数组中的元素提升到第二个数组中的幂 |
| maximum, fmax | 逐元素返回最大值，fmax忽略NaN值 |
| minimum, fmin | 逐元素返回最小值，fmin忽略NaN值 |
| mod | 逐元素返回模 |
| copysign | 将第二个数组中值的符号复制到第一个数组的值中 |
| greater | 返回一个布尔数组，用于逐元素*大于*比较 |
| greater_equal | 返回一个布尔数组，用于逐元素*大于或等于*比较 |
| less | 返回一个布尔数组，用于逐元素*小于*比较 |
| less_equal | 返回一个布尔数组，用于逐元素*小于或等于*比较 |
| equal | 返回一个布尔数组，用于逐元素*相等*比较 |
| not_equal | 返回一个布尔数组，用于逐元素不相等比较 |

有关通用函数的更多信息，请访问：
https://numpy.org/doc/stable/user/basics.ufuncs.xhtml。

#### 统计方法

NumPy还提供了计算整个数组或沿轴数据的统计信息的方法。将数组中的元素缩减为单个值可以称为*聚合*或*归约*。

让我们使用一个由随机生成的整数组成的二维数组来尝试其中一些方法：

在 [189]: arr = np.random.randint(100, size=(3, 5))

In [190]: arr
Out[190]:
array([[85, 77,  0, 10, 24],
       [16, 39, 94, 11, 21],
       [71, 54,  8, 73, 98]])

要计算此数组中所有元素的平均值，可以使用点号表示法在数组上调用 `mean()` 方法：

In [191]: arr.mean()
Out[191]: 45.4

你也可以将数组传递给 `mean()` 函数，如下所示：

In [192]: np.mean(arr)
Out[192]: 45.4

可选的 `axis` 参数允许你指定计算统计量的轴。例如，指定 `axis=1` 表示计算是*跨列*进行的，生成一个与数组行数相同的一维数组：

In [193]: arr.mean(axis=1)
Out[193]: array([39.2, 36.2, 60.8])

指定 `axis=0` 则告诉函数*沿行*计算。在下面的示例中，这将生成一个包含五个元素的一维数组，其数量等于列数：

In [194]: arr.sum(axis=0)
Out[194]: array([172, 170, 102, 94, 143])

这些函数也可以在不使用 `axis` 关键字的情况下调用：

In [195]: arr.mean(1)
Out[195]: array([39.2, 36.2, 60.8])

表 18-6 列出了一些对数组有用的统计方法。你可以使用整个数组或指定一个轴。

**表 18-6：有用的 NumPy 统计方法**

| 函数 | 描述 |
| :--- | :--- |
| argmin | 最小值元素的索引 |
| argmax | 最大值元素的索引 |
| count_nonzero | 计算数组中非零值的数量 |
| cumprod | 从索引 1 开始的元素累积乘积 |
| cumsum | 从索引 0 开始的元素累积和 |
| mean | 元素的算术平均值 |
| min | 元素的最小值 |
| max | 元素的最大值 |
| std | 元素的标准差 |
| sum | 元素的总和 |
| var | 元素的方差 |

请注意，NumPy 还提供了 `apply_along_axis()` 聚合函数，允许你将统计函数、轴和数组作为参数提供。以下是使用前面数组的示例：

In [196]: np.apply_along_axis(np.mean, axis=1, arr=arr)
Out[196]: array([37.4, 31. , 74.4])

你也可以定义自己的函数并将其传递给 `apply_along_axis()`：

In [197]: def cube(x):
    ...:     return x**3

In [198]: np.apply_along_axis(cube, axis=1, arr=arr)
Out[198]:
array([[614125, 456533,      0,   1000,  13824],
       [  4096,  59319, 830584,   1331,   9261],
       [357911, 157464,    512, 389017, 941192]], dtype=int32)

请注意，在这些示例中，你无需显式遍历每个元素即可处理数组。再次强调，这是 NumPy 的一大优势。

#### 生成伪随机数

NumPy 提供了从不同类型的概率分布创建数组的函数。这些函数对于诸如生成随机数据以测试机器学习模型、创建具有已知形状或分布的数据分布、为蒙特卡洛模拟随机抽取数据等任务非常有用。它们的速度也至少比 Python 内置 `random` 模块中的类似函数快一个数量级。

表 18-7 列出了你可以在 `np.random` 中找到的一些函数。完整列表请访问 https://numpy.org/doc/stable/reference/random/index.xhtml。

**表 18-7：有用的 NumPy 伪随机函数**

| 函数 | 描述 |
| :--- | :--- |
| `beta` | 从 Beta 分布中抽取样本 |
| `binomial` | 从二项分布中抽取样本 |
| `chisquare` | 从卡方分布中抽取样本 |
| `gamma` | 从 Gamma 分布中抽取样本 |
| `normal` | 从正态（高斯）分布中抽取随机样本 |
| `permutation` | 返回一个排列后的范围或序列的随机排列 |
| `power` | 从幂函数分布中抽取样本 |
| `rand` | 创建一个给定形状的数组，其中填充了来自 (0, 1) 上均匀分布的随机样本 |
| `randint` | 返回从低（包含）到高（不包含）的随机整数 |
| `randn` | 返回来自“标准正态”分布的样本（或多个样本） |
| `random` | 返回半开区间 (0.0, 1.0) 内的随机浮点数 |
| `seed` | 更改随机数生成器的种子 |
| `shuffle` | 就地随机排列序列 |
| `uniform` | 从半开区间 (low, high) 上的均匀分布中抽取样本 |

### 读写数组数据

NumPy 可以以二进制和文本格式从磁盘加载数据以及将数据保存到磁盘。支持的文本格式是 `*.txt` 和 `*.csv`。通常，你会希望使用建立在 NumPy 之上的 pandas 库来处理文本或表格数据。我们将在第 20 章介绍 pandas。

对于以二进制格式存储和检索数据，NumPy 提供了 `save()` 和 `load()` 函数。要将数组保存到磁盘，只需将文件名和数组作为参数传递，如下所示：

In [199]: arr = np.arange(8).reshape(2, 4)

In [200]: arr
Out[200]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])

In [201]: np.save('my_array', arr)

这将生成二进制文件 `my_array.npy`（`.npy` 扩展名会自动添加）。

要重新加载此文件，请输入以下内容：

In [202]: np.load('my_array.npy')
Out[202]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])

`np.savez()` 函数允许你将多个数组保存到单个未压缩的 `.npz` 格式文件中。提供关键字参数允许你将它们存储在输出文件中相应的名称下：

In [203]: arr1 = np.arange(5)

In [204]: arr2 = np.arange(4)

In [205]: np.savez('arr_arch.npz', a=arr1, b=arr2)

In [206]: archive = np.load('arr_arch.npz')

In [207]: archive['a']
Out[207]: array([0, 1, 2, 3, 4])

如果数组被指定为*位置*参数（没有关键字），它们的名称将默认为 `arr_0`、`arr_1` 等。

要在归档时压缩数据，请使用 `savez_compressed()` 函数：

In [208]: np.savez_compressed('arr_arch_compressed.npz', a=arr1, b=arr2)

如果你确实想读取文本文件，NumPy 提供了 `genfromtxt()`（从文本生成）函数。例如，要加载 `.csv` 文件，你需要向函数传递文件路径、分隔值的字符（逗号）以及数据列是否有标题，如下所示：

In [209]: arr = np.genfromtxt('my_data.csv', delimiter=',', names=True)

这将生成一个*结构化*数组，其中包含记录而不是单个元素。我们还没有讨论结构化数组，因为它们是底层工具，我们将使用 pandas 来执行诸如加载 .csv 文件等操作。但是，你可以在 https://numpy.org/doc/stable/user/basics.rec.xhtml 上阅读更多关于结构化数组的信息。

#### 检验你的知识

11. 为什么这个输出数组的前两个元素中有这么多空格：([ 0, 2, -10000])？
12. 你会使用哪个函数将高维数组展平为一维数组？
    a. meshgrid()
    b. vsplit()
    c. ravel()
    d. thresh()
13. 对于数组 [[0, 1, 2], [3, 4, 5], [6, 7, 8]]，切片 arr2d[:2, 2] 会产生什么？
    a. array([1])
    b. array([2, 5])
    c. array([6, 7])
    d. array([3, 4, 5])
14. 在 NumPy 中，数组乘法是这样进行的：
    a. 逐行乘以列
    b. 逐列乘以行
    c. 逐元素相乘
    d. 先逐行再逐列
15. 哪个数组可以与形状为 (4, 3, 6, 1) 的数组进行广播？
    a. (4, 6, 6, 1)
    b. (1, 6, 3, 1)
    c. (4, 1, 6, 6)
    d. (6, 3, 1, 6)

### 总结

在处理均匀数据集时，NumPy 的 `ndarray` 代表了比 Python 列表等竞争数据结构更快、更高效的替代方案。无需使用 `for` 循环即可执行复杂的计算，并且 `ndarray` 比其他 Python 数据类型需要显著更少的内存。

本章介绍了许多 NumPy 基础知识，但仍有更多内容需要学习。为了扩展你的 NumPy 知识，我推荐 NumPy 的“Beyond the Basics”页面（[https://numpy.org/doc/stable/user/c-info.beyond-basics.xhtml](https://numpy.org/doc/stable/user/c-info.beyond-basics.xhtml)）和 Wes McKinney 的 *Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython*，第 2 版（O’Reilly，2018）。

在你开始应用 NumPy 之前，你可能需要查看接下来关于 Matplotlib 和 pandas 的两章。这些库建立在 NumPy 之上，并为执行数据分析和绘图提供了更高级的封装。

## 19
### 揭秘 Matplotlib

即使在 Python 众多的绘图包中，Matplotlib 也脱颖而出。它于 2003 年推出，旨在为科学和工程领域提供类似 MATLAB 的图形界面，如今已成为 Python 绘图领域的主导工具。它催生了众多可视化扩展包，如 seaborn，并为 pandas 等流行的分析工具提供底层的绘图功能。掌握了 Matplotlib，你既可以生成快速简单的图表，也可以制作精细复杂的图表，并能控制显示的每一个方面。

Matplotlib 库已预装在 Anaconda 中。得益于其成熟度、流行度和开源状态，它拥有一个庞大的支持社区，随时准备为你提供建议和代码示例。最好的资源是著名的 Matplotlib 图库 (https://matplotlib.org/stable/gallery/index.xhtml)，其中包含了制作几乎任何你能想象到的图表的代码“配方”。

像任何功能强大的软件一样，Matplotlib 可能如一位作者所言，“在语法上很繁琐”。最简单的图表很容易，但难度会迅速增加。尽管像 Matplotlib 图库这样的资源提供了有用的代码示例，但如果你想要的东西与提供的略有不同，你可能会发现自己抓耳挠腮。事实上，许多人使用 Matplotlib 的方式是复制粘贴他人的代码，然后在边缘修修补补，直到得到他们喜欢的东西。正如一位用户曾告诉我的：“无论我使用多少次 Matplotlib，它总是感觉像第一次！”

幸运的是，你可以通过花时间学习该包的一些关键方面来大大减轻这种痛苦。因此，在本章中，我们将学习 Matplotlib 绘图的基础知识，包括其两种绘图接口以及制作多面板、动画和自定义图表的方法。掌握了这些知识，你可能会发现 Matplotlib 是一个值得拥抱的工具，而不是需要回避或勉强使用的工具。

然而，如果你不立志成为绘图高手，可以看看下一章更简单的 seaborn 封装器。如果 seaborn 对你来说过于复杂，还有更简单——尽管灵活性较差——的 pandas 绘图选项。

### 图表剖析

理解 Matplotlib 的第一步是掌握其图表有时略显别扭的命名法。为此，让我们来剖析一个图表及其组成部分。

Matplotlib 中的图表被包含在一个 `Figure` 对象中（图 19-1 左侧）。这是一个空白画布，代表所有图表元素的顶层容器。除了提供绘制图表的画布外，`Figure` 对象还控制诸如图表大小、宽高比、同一画布上绘制的多个图表之间的间距，以及将图表输出为图像的能力。

图 19-1：Matplotlib 图表的 Figure、Axes 和 Axis 组件

图表本身——即你我所认为的*图形*——由 `Axes` 类表示（图 19-1 中间）。该类包含大多数图形*元素*，如线条、多边形、标记（点）、文本、标题等，以及作用于这些元素的*方法*。它还设置坐标系。一个 `Figure` 可以包含多个 `Axes` 对象，但每个 `Axes` 对象只能属于一个 `Figure`。

`Axes` 对象不应与代表图表 x 轴或 y 轴上数值的 `Axis` 元素混淆（图 19-1 右侧）。这包括刻度线、标签和范围。所有这些元素都包含在 `Axes` 类中。

图 19-1 中的每个组件都存在于一个层次结构中（图 19-2）。最底层包括图 19-1 中的元素，如每个坐标轴、坐标轴刻度线和标签，以及曲线（Line2D）。最高层是 `Figure` 对象，它作为其下所有内容的容器。

图 19-2：图 19-1 中图表组件的层次结构

因为一个 `Figure` 对象可以容纳多个 `Axes` 对象，所以你可以让图 19-2 中的多个 `Axes` 对象指向同一个 `Figure`。一个常见的例子是子图，其中一个 `Figure` 画布并排容纳两个或更多不同的图表。

### pyplot 方法和面向对象方法

使用 Matplotlib 绘图有两种主要接口。第一种称为 *pyplot 方法*，你依赖 Matplotlib 内部的 `pyplot` 模块来*自动*创建和管理 `Figure` 和 `Axes` 对象，然后使用 `pyplot` 方法进行绘图操作。`pyplot` 方法主要设计用于处理单个图表，它减少了你需要了解和编写的代码量。它是一个类似 MATLAB 的 API，对于快速、交互式的工作非常方便。

第二种方法称为*面向对象风格*，你*显式*地创建 `Figure` 和 `Axes` 对象，然后在生成的对象上调用方法。这让你在自定义图表和在大型程序中跟踪多个图表时拥有最大的控制权。如果你首先创建一个 `Axes` 对象，也更容易理解与其他库的交互。

在接下来的章节中，我们将探讨这两种方法。然而，根据 Matplotlib 文档，为了保持一致性，你应该*选择一种方法并坚持使用*。他们建议使用面向对象风格，特别是对于复杂的图表以及打算作为大型项目一部分重用的方法和脚本。

当然，可以说初学者觉得 Matplotlib 令人生畏的原因之一是他们在现有代码中看到了这两种方法的混合，例如在 Stack Overflow 等问答网站上。因为这是不可避免的，我建议你通读这两种方法的描述，以便你能为自己做出明智的选择，并在遇到遗留代码或教程中的替代方法时有所了解。

#### 使用 pyplot 方法

要使用 `pyplot` 方法生成一个简单的图表，让我们使用 Jupyter Qt 控制台。要从你的基础环境启动控制台，请打开 Anaconda 提示符（在 Windows 中）或终端（在 macOS 或 Linux 中）。

首先，运行以下命令（如果你的提示符名称中包含“base”，可以忽略此命令）：

```
conda activate base
```

接下来，输入以下内容：

```
jupyter qtconsole
```

现在，将 Matplotlib 的 `pyplot` 模块导入控制台。为了方便和遵循惯例，你应该使用别名 `plt`：

```
In [1]: import matplotlib.pyplot as plt
```

默认情况下，控制台中的图表将*内联*显示（在控制台内）。要启用图表交互功能，如缩放和平移，你可以使用魔术命令 `%matplotlib qt`。随后的图表将在外部 Qt 窗口中渲染，该窗口带有工具栏。要恢复内联绘图，请使用 `%matplotlib inline` 魔术命令。

> **注意**

*在 Jupyter Notebook 中，你也可以使用 `%matplotlib notebook` 来启用单元格内交互。然而，这可能会导致绘制图表时出现一些延迟，因为渲染是在服务器端完成的。*

现在，导入 NumPy 并用它生成一个用于绘图的简单一维数组：

```
In [2]: import numpy as np

In [3]: data = np.arange(5, 10)

In [4]: data
Out[4]: array([5, 6, 7, 8, 9])
```

要绘制数据，请将其传递给恰如其名的 `plot()` 方法：

```
In [5]: plt.plot(data);
```

行末的分号抑制了 `Figure` 对象名称的显示，你不需要看到它。你现在应该在控制台中看到图 19-3。

图 19-3：一个简单的自动生成的折线图

这里有两点值得注意：我们在代码中没有显式引用 `Figure` 或 `Axes` 对象，因为 pyplot 在幕后处理了这些。我们也没有指定图表中要显示哪些元素，包括沿 x 轴和 y 轴显示的刻度和值。相反，Matplotlib 查看了你的数据，并对你想要的图表类型以及如何标注它做出了智能选择。

同样地，`plot()` 方法制作折线图，`scatter()` 制作散点图，`bar()` 制作条形图，`hist()` 制作直方图，`pie()` 制作饼图，等等。我们将在接下来的章节中介绍其中的许多，你也可以访问 https://matplotlib.org/stable/plot_types/index。

这些方法的自动化特性在快速探索数据集时非常有用，但生成的图表通常过于简单，不适合用于演示或报告。一个问题是，像`plt.plot()`这样的方法默认配置假设你希望每个坐标轴的大小与输入数据的范围相匹配（例如，如果数据值在5到8之间，x轴范围就是5到8，而不是0到10）。它还假设你不需要图例、标题或坐标轴标签，并且希望线条和标记以蓝色绘制。情况并非总是如此，因此`pyplot`提供了许多方法来用标题、坐标轴标签、网格等修饰图表。接下来我们将介绍这些方法。

#### 使用 pyplot 方法创建和操作图表

尽管被认为比面向对象的方法更简单，`pyplot`仍然可以生成一些非常精细的图表。为了演示，让我们使用一些`pyplot`方法来创建一个比图19-3所示更复杂的图表。

*悬链线*是链条两端悬挂时形成的形状。它是自然界和建筑中常见的形状，例如受风压的方形帆和密苏里州圣路易斯著名的拱门。你可以在控制台窗口中输入以下代码来生成悬链线，其中`cosh(x)`表示x值的双曲余弦：

```
In [6]: import numpy as np

In [7]: x = np.arange(-5, 5, 0.1)

In [8]: y = np.cosh(x)
```

现在，让我们使用宽度为3的黑色线条绘制悬链线，并添加标题、坐标轴标签、坐标轴值限制和背景网格。请确保在前六行代码后使用CTRL-ENTER，以防止图表过早生成。在最后一行代码后，你可以按ENTER键。

```
In [9]: plt.title('A Catenary')
   ...: plt.xlabel('Horizontal Distance')
   ...: plt.ylabel('Height')
   ...: plt.xlim(-8, 8)
   ...: plt.ylim(0, 60)
   ...: plt.grid()
   ...: plt.plot(x, y, lw=3, color='k');
```

对于线条颜色，'k'是“黑色”的单字符简写。你可以在https://matplotlib.org/stable/tutorials/colors/colors.xhtml查看更多颜色选择，并在https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.xhtml了解更多关于plot()参数的信息。你的输出应类似于图19-4。

在Matplotlib中，渲染在图形画布上的元素，如标题、图例或线条，被称为*Artist*对象。标准图形对象，如矩形、圆形和文本，被称为*primitive* Artists。容纳这些基本对象的对象，如Figure、Axes和Axis对象，被称为*container* Artists。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_681_0.png)

图19-4：悬链线的线形图

一些更常用的用于创建图表和操作Artists的pyplot方法分别列在表19-1和表19-2中。要查看完整列表，请访问https://matplotlib.org/stable/api/pyplot_summary.xhtml。点击此在线列表中的方法名称，将带你进入该方法参数的详细信息以及示例应用。要了解更多关于Artists的一般信息，请访问https://matplotlib.org/stable/tutorials/intermediate/artists.xhtml。

**表19-1：** 用于创建图表的实用 pyplot 方法

| 方法 | 描述 | 示例 |
|---|---|---|
| bar | 创建条形图 | plt.bar(x, height, width=0.8) |
| barh | 创建水平条形图 | plt.barh(x, height) |
| contour | 绘制等高线图 | plt.contour(X, Y, Z) |
| contourf | 绘制填充等高线图 | plt.contourf(X, Y, Z, cmap='Greys') |
| hist | 创建二维直方图 | plt.hist(x, bins) |
| pie | 显示饼图 | plt.pie(x=[8, 80, 9], labels=['A', 'B', 'C']) |
| plot | 将数据绘制为线条/标记 | plt.plot(x, y, 'r+') # 红色十字 |
| polar | 创建极坐标图 | plt.polar(theta, r, 'bo') # 蓝色圆点 |
| scatter | 创建散点图 | plt.scatter(x, y, marker='o') |
| stem | 绘制垂直线到y坐标 | plt.stem(x, y) |

**表19-2：** 用于操作图表的实用 pyplot 方法

| 方法 | 描述 | 示例 |
|---|---|---|
| annotate | 向Axes添加文本、箭头 | plt.annotate('text', (x, y)) |
| axis | 设置坐标轴属性（最小值、最大值） | plt.axis([xmin, xmax, ymin, ymax]) |
| axhline | 添加水平线 | plt.axhline(y_loc, lw=5) |
| axvline | 添加垂直线 | plt.axvline(x_loc, lw=3, c='red') |
| close | 关闭图表 | plt.close() |
| draw | 在交互模式关闭时更新 | plt.draw() |
| figure | 创建或激活一个图形 | plt.figure(figsize=(4.0, 6.0)) |
| grid | 添加网格线 | plt.grid() |
| imshow | 将数据显示为图像 | pic = plt.imread('img.png')<br>plt.imshow(pic, cmap='gray') |
| legend | 在Axes上放置图例 | plt.plot(data, label='Data')<br>plt.legend() |
| loglog | 在每个坐标轴上使用对数缩放 | plt.loglog() |
| minorticks_off | 从坐标轴移除次要刻度 | plt.minorticks_off() |
| minorticks_on | 在坐标轴上显示次要刻度 | plt.minorticks_on() |
| savefig | 保存为.jpg、.png、.pdf等格式 | plt.savefig('filename.jpg') |
| semilogx | 在x轴上使用对数缩放 | plt.semilogx() |
| semilogy | 在y轴上使用对数缩放 | plt.semilogy() |
| set_cmap | 设置颜色映射 | plt.set_cmap('Greens') |
| show | 显示图表（从终端运行或交互模式关闭时） | plt.show() |
| subplot | 在图形上创建子图 | plt.subplot(nrows, ncols, index) |
| text | 向Axes添加文本 | plt.text(x, y, 'text') |
| tight_layout | 调整子图中的间距 | plt.tight_layout(pad=3) |
| title | 向Axes添加标题 | plt.title('text') |
| xkcd | 开启xkcd草图风格* | plt.xkcd() |
| xlabel | 设置x轴标签 | plt.xlabel('text') |
| xlim | 设置x轴范围 | plt.xlim(xmin, xmax) |
| xticks | 设置刻度信息 | plt.xticks([0, 2], rotation=30) |
| ylabel | 设置y轴标签 | plt.ylabel('text') |
| ylim | 设置y轴范围 | plt.ylim(ymin, ymax) |
| yticks | 设置刻度信息 | plt.yticks([0, 2], rotation=30) |

*为获得最佳效果，应安装 Humor Sans 字体。

请注意，表格中的代码示例代表简单情况。大多数方法接受多个参数，允许你根据字体样式和大小、线条宽度和颜色、旋转角度、分解视图等属性来微调图表（参见https://matplotlib.org/stable/api/pyplot_summary.xhtml）。

#### 使用子图

到目前为止，我们一直在处理单个图形，但有时你会想要并排比较两个图表，或者将多个图表打包成一个摘要显示。对于这些场合，Matplotlib提供了`subplot()`方法。

为了了解其工作原理，让我们首先生成两个不同正弦波的数据：

```
In [10]: time = np.arange(-12.5, 12.5, 0.1)

In [11]: amplitude = np.sin(time)

In [12]: amplitude_halved = np.sin(time) / 2
```

比较这些波形的一种方法是在同一个Axes中绘制它们，如下所示：

```
In [13]: plt.plot(time, amplitude, label='sine1')
    ...: plt.plot(time, amplitude_halved, lw=3, ls='--', label='sine2')
    ...: plt.legend();
```

这会产生图19-5中的输出。默认情况下，在Qt控制台中曲线会以不同颜色绘制，但由于这是一本黑白书籍，我们为amplitude_halved数据使用了不同的线宽（lw）和线型（ls），以将其与amplitude数据区分开来。plt.plot()中的label参数也允许使用图例。有关标记和线型可用字符的列表，请访问https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.xhtml。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_685_0.png)

图19-5：在同一Axes对象中绘制的两个正弦波

如果你要比较的曲线超过几条，单个图表可能会变得杂乱且难以阅读。在这些情况下，你会想要使用由subplot()方法创建的独立堆叠图表。图19-6描述了此方法的语法，其中四个子图（Axes）被放置在一个单一的Figure容器中。

#### 理解 subplot() 方法

子图将以网格形式排列，传递给 `subplot()` 方法的前两个参数指定了该网格的维度。第一个参数代表网格的行数，第二个参数代表列数，第三个参数是活动子图的索引（在图中以灰色高亮显示）。

活动子图是指当你调用 `plot()` 或 `scatter()` 等方法时，当前正在绘制的子图。与 Python 中的大多数事物不同，第一个索引是 1，而不是 0。

Matplotlib 使用一个称为“当前图形”的概念来跟踪当前正在操作的 `Axes`。例如，当你调用 `plt.plot()` 时，pyplot 会创建一个新的“当前图形” `Axes` 用于绘图。这就是为什么在控制台中处理绘图时必须按 CTRL-ENTER 的原因。一旦按下 ENTER，绘图就完成了，一个新的“当前图形”就会排队等待。当你处理多个子图时，索引参数会告诉 pyplot 哪个子图代表“当前图形”。

> **注意**

为了方便起见，`subplot()` 的参数不需要使用逗号。例如，`plt.subplot(223)` 的效果与 `plt.subplot(2, 2, 3)` 相同，尽管可读性可能稍差。

现在，让我们将正弦波绘制为两个独立的堆叠图。过程是调用 `subplot()` 方法并更改其活动子图参数以更改当前子图。对于每个当前子图，`plot()` 方法将发布该子图特定的数据，如下所示：

```
In [14]: plt.subplot(2, 1, 1)
   ...: plt.plot(time, amplitude, label='sine1')
   ...: plt.legend(loc='upper right')
   ...:
   ...: plt.subplot(2, 1, 2)
   ...: plt.ylim(-1, 1)
   ...: plt.plot(time, amplitude_halved, label='sine2')
   ...: plt.legend(loc='best');
```

请注意，如果你没有在第二个图上设置 y 轴限制，pyplot 会自动缩放图形，使两个子图看起来相同。因为我们使用 `ylim()` 方法手动设置了比例，所以很明显第二个正弦波的振幅是第一个的一半（图 19-7）。

这些图看起来有点拥挤。让我们通过调用 `tight_layout()` 方法并传递一个 `pad` 值来给它们一些呼吸空间。`pad` 值越大，图之间的空间就越大，尽管可容纳的空间是有限的。还有其他参数可用于微调显示；例如，使用 `h_pad` 和 `w_pad` 来填充相邻子图边缘之间的高度和宽度。

使用箭头键调出之前的代码并添加 `tight_layout()` 方法，如下所示：

```
In [15]: plt.subplot(2, 1, 1)
    ...: plt.plot(time, amplitude, label='sine1')
    ...: plt.legend(loc='upper right')
    ...:
    ...: plt.subplot(2, 1, 2)
    ...: plt.ylim(-1, 1)
    ...: plt.plot(time, amplitude_halved, label='sine2')
    ...: plt.legend(loc='best')
    ...:
    ...: plt.tight_layout(pad=2)
```

这将生成图 19-8 中的绘图。现在可以清楚地看到哪个 x 轴对应哪个子图。

图 19-8：在图形上调用 `tight_layout()` 的结果

你刚刚了解了 `subplot()` 方法如何让你将图形细分为不同的绘图区域，然后将绘图命令集中在单个子图上。为了帮助你管理更复杂的绘图，Matplotlib 提供了 `GridSpec` 类，我们接下来将介绍它。

### 测试你的知识

1. 一个 `Axes` 对象代表：
   a. 绘图的 x、y 和 z 轴
   b. 绘图的各个元素，如标题和图例
   c. 单个图形元素的容器
   d. 一个空白画布
2. 对或错：对于复杂的绘图，以及打算作为更大项目一部分重用的方法和脚本，Matplotlib 文档建议你使用面向对象的风格。
3. 哪段代码生成一个四列宽、三行高，并且第二个子图处于活动状态的子图网格？
   a. `plt.subplot(3, 4, 1)`
   b. `plt.subplots(3, 4, 2)`
   c. `plt.subplot(4, 3, 2)`
   d. `plt.subplot(342)`
4. `%matplotlib qt` 魔术命令用于：
   a. 在控制台中启用图形
   b. 允许在 Jupyter Notebook 中进行交互式图形操作
   c. 打开一个带有交互控件的外部窗口
   d. 在使用外部窗口后恢复内联图形
5. 使用以下数据制作一个火箭高度的 Python 字典：Atlas: 57, Falcon9: 70, Saturn V: 111, Starship: 120。绘制数据的条形图，将 y 轴标记为以米为单位的高度，并将条形宽度设置为 0.3。

#### 使用 GridSpec 构建多面板显示

`matplotlib.gridspec` 模块包含一个 `GridSpec` 类，它允许你将 `Figure` 分割成一个子区域网格。这反过来有助于你创建具有不同宽度和高度的子图。由此产生的*多面板*显示对于在演示文稿和报告中总结信息非常有用。

#### 构建一个火星多面板显示

让我们通过一个例子来说明：假设你正在研究火星上的一个古代湖床。你想总结一些关于赤铁矿、针铁矿和黄钾铁矾的发现，这三种含铁矿物与水环境有关。你已经为汇编图（图 19-9）绘制了一个布局草图，现在你想使用 Matplotlib 来创建它。

图 19-9：火星研究总结图的草图（使用表 19-2 中的 `xkdc()` 方法生成）

> 注意

如果你想保存代码，可以在 Spyder 文本编辑器或 Jupyter Notebook 中创建此项目，而不是在控制台中。你已经在第 4、5 和 6 章中在这些应用程序中使用过 Matplotlib。如果你在 Jupyter Notebook 中工作，所有定义绘图的代码都应包含在同一个单元格中。

首先，如果你还没有这样做，请导入 NumPy 和 Matplotlib：

```
In [16]: import numpy as np
In [17]: import matplotlib.pyplot as plt
```

现在，调用 `GridSpec` 创建一个 3×3 的网格，并将结果对象分配给名为 `gs` 的变量，代表 *grid spec*。在控制台中，在此语句后使用 CTRL-ENTER，因为我们现在将开始定义子图：

```
In [18]: gs = plt.GridSpec(3, 3)
```

前面的代码创建了一个三行三列的网格。要在此网格中放置子图，你需要对 `gs` 对象进行索引。与 `subplot()` 方法不同，索引从 0 开始，而不是 1。

图 19-10 显示了子图位置及其网格索引。要放置左上角的子图（用于容纳直方图，如图 19-9 所示），请使用 `gs[0, :2]`。这引用了第一行 `[0]` 和第一、二列 `[:2]`。因此，该子图跨越第一行的前两列。同样，`gs[:2, 2]` 跨越第三列的前两行，`gs[2, 1]` 将该子图放置在第三行的中心。

图 19-10：图 19-9 草图的子图及其 GridSpec 索引注释

在总结图中构建子图之前，你需要使用图 19-10 中的索引指定其网格位置。让我们现在为直方图执行此操作。由于我们没有任何真实的火星数据，我们将使用从正态分布中抽取的虚拟数据集（使用 NumPy 的 `random.normal()` 方法）：

```
...:
...: plt.subplot(gs[0,:2])
...: plt.title('Goethite Distribution Location 1')
...: plt.hist(np.random.normal(0.22, 0.02, size=500), bins=5)
...:
```

`np.random.normal()` 方法的参数是均值、标准差和从正态分布中抽取的次数。`plt.hist()` 方法接受此输出以及直方图的分箱数量。

这将生成图 19-11 中的图表，但你只有在整个绘图完成后才能看到它。由于直方图数据是随机生成的，你的视图可能看起来略有不同。

#### 调整子图的宽度和高度

在特定范围内，你可以设置 `GridSpec` 生成的行和列的宽度与高度。这可以通过 `width_ratios` 和 `height_ratios` 参数来实现，它们各自接受一个数字列表。只有这些数字之间的*比例*是重要的。例如，要设置我们 3×3 网格中每列的宽度比例，`[1, 2, 4]` 与 `[2, 4, 8]` 是等效的。

为了演示，请输入以下代码来修改我们的火星多面板显示：

```
In [19]: widths = [2, 3, 2]

In [20]: heights = [2, 10, 3]
```

`widths` 列表用于设置列宽，从索引 0 开始。`heights` 列表则重复此过程用于设置行高。

现在，调出上一节的代码（如果在控制台中，使用箭头键），并按如下方式编辑对 `plt.GridSpec` 的调用：

```
In [21]: gs = plt.GridSpec(3, 3, width_ratios=widths, height_ratios=heights)
```

重新运行代码，你应该会看到图 19-15 中的绘图。注意其中的变化，例如更短的直方图和更高的等高线图。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_698_0.png)

要了解更多关于 `GridSpec` 的信息并查看一些使用示例，请访问 https://matplotlib.org/stable/api/_as_gen/matplotlib.gridspec.GridSpec.xhtml。关于 `pyplot` 方法的教程，请参阅 https://matplotlib.org/stable/tutorials/introductory/pyplot.xhtml。

### 使用面向对象风格

面向对象的绘图风格通常比前面描述的 `pyplot` 方法需要更多的代码，但它能让你充分利用 Matplotlib 的功能。通过显式创建 `Figure` 和 `Axes` 对象，你将能够更轻松地控制绘图，更好地理解与其他库的交互，创建具有多个 x 轴和 y 轴的绘图，等等。

> **注意**

*如果你熟悉面向对象编程，你会更欣赏面向对象的风格。这种编程范式在第 13 章中有介绍。*

为了熟悉面向对象的风格，让我们重新创建图 19-3 中的简单绘图。如果你使用的是 Qt 控制台，现在请重启它。

无论采用哪种绘图方法，Matplotlib 的 `import` 语句保持不变：

```
In [22]: import matplotlib.pyplot as plt

In [23]: import numpy as np
```

现在，使用 NumPy 重新生成数据集：

```
In [24]: data = np.arange(5, 10)
```

要开始使用面向对象的风格，请输入以下内容并在控制台中按 CTRL-ENTER：

```
In [25]: fig, ax = plt.subplots()
```

一旦你在程序中看到这行代码，你就知道正在使用面向对象的风格。`plt.subplots()` 方法创建一个 `Figure` 实例和一组子图（一个 `Axes` 对象的 NumPy 数组）。如果没有指定子图数量，默认情况下会返回一个子图。由于返回了两个对象，你需要解包它们。

接下来，我们将在直方图下方构建等高线图。请注意，我们可以按任意顺序构建子图，但遵循逻辑顺序可以让你以后更容易地返回并编辑代码。与往常一样，首先使用 `plt.subplot()` 在网格上定位子图：

```
...: plt.subplot(gs[1, :2])
...: plt.title('Goethite Concentration Location 1')
...: plt.text(1.3, 1.6, ❶ 'o--Sample A')
...: x, y = np.arange(0, 3, 0.1), np.arange(0, 3, 0.1)
...: X, Y = ❷ np.meshgrid(x, y)
...: Z = np.absolute(np.cos(X * 2 + Y) * 2 + np.sin(Y + 3))
...: plt.contourf(X, Y, Z, cmap='Greys')
...: plt.colorbar()
...:
```

为了演示在绘图上放置文本，添加一个注释来标识样本 A 的位置 ❶。用于此目的的 `text()` 方法至少需要一个 x、y 位置和一个文本字符串。字符串中的圆圈和线条部分（o--）代表指向样本位置的指针。`text()` 方法还有许多其他可用参数，包括用于 `fontsize`、`color` 和 `rotation` 的参数。

接下来，使用 NumPy 生成一些虚拟坐标和一个*网格* ❷。`meshgrid()` 方法从两个给定的一维数组创建一个矩形网格，这些数组代表笛卡尔或矩阵索引。从这个网格中，我们可以使用方程生成相应的 z 值。调用 `pyplot contourf()` 方法并传递坐标和灰色颜色映射表，可以生成填充等高线。最后添加颜色条。

此代码将生成如图 19-12 所示的地图。如果你想更花哨，可以使用箭头图形来指向样本位置（参见 https://matplotlib.org/stable/tutorials/text/annotations.xhtml#annotating-with-arrow/）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_694_0.png)

图 19-12：等高线图子图

接下来，我们将生成图 19-9 右上角的散点图。这将绘制位置 1 处赤铁矿与针铁矿的浓度关系。首先分配网格位置，然后添加标题以及 x 轴和 y 轴的标签。

```
...: plt.subplot(gs[:2, 2])
...: plt.title('Loc1 Goe-Hem Ratio')
...: plt.xlabel('Hematite mg')
...: plt.ylabel('Goethite mg')
...: plt.scatter(np.random.normal(3, 1, 30), np.random.uniform(1, 30, 30))
...:
```

要生成散点图，你需要将 x、y 值的序列传递给 `plt.scatter()` 方法。在本例中，我们将使用 NumPy 的正态分布和均匀分布方法分别动态生成这些值。对于正态方法，参数是均值、标准差和抽样次数。对于均匀方法，它们代表最小值、最大值和抽样次数。

这最终将生成图 19-13 中的子图。同样，由于数据是随机生成的，每个散点图看起来都会不同。

**注意**

对于包含数千个以上数据点的数据集，向 `plt.plot()` 传递标记类型可能比使用 `plt.scatter()` 高效得多。这是因为 `plt.plot()` 将点渲染为克隆体，而 `plt.scatter()` 则单独渲染每个点，以便允许更改标记大小以反映数据值或区分数据集。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_695_0.png)

图 19-13：散点图子图

现在，让我们构建三个饼图，记录样本 A、B 和 C 中赤铁矿、针铁矿和黄钾铁矾的百分比。我们将把这些饼图排列在汇总图的底部。

每个饼图将使用相同的楔形标签（代表图表中的类别），因此应在开始时分配这些标签以避免重复代码。此外，我们将使用 `plt.pie()` 方法的 `explode` 参数来分离饼图楔形。为了指定楔形之间的间隙大小，我们将使用一个名为 `explode` 的列表，它通过将黄钾铁矾楔形稍微拉出饼图其余部分来突出显示它：

```
...: labels = 'Goethite', 'Hematite', 'Jarosite'
...: explode = [0.1, 0.1, 0.2]
...:
```

要制作饼图，请将 `labels`（代表图表中的类别）、`sizes`（代表每个类别的百分比）和 `explode` 列表传递给 `plt.pie()` 方法：

```
...: plt.subplot(gs[2, 0])
...: plt.title('Sample A')
...: sizes = [35, 55, 10]
...: plt.pie(sizes, labels=labels, explode=explode)
...:
...: plt.subplot(gs[2, 1])
...: plt.title('Sample B')
...: sizes = [35, 45, 20]
...: plt.pie(sizes, labels=labels, explode=explode)
...:
...: plt.subplot(gs[2, 2])
...: plt.title('Sample C')
...: sizes = [35, 35, 30]
...: plt.pie(sizes, labels=labels, explode=explode)
...:
```

通过调用 `tight_layout()` 方法在子图之间添加一些空间来完成图形。在最后一行之后，如果你在控制台中，请按 ENTER 或 SHIFT-ENTER 生成最终的多面板图，你可以在图 19-14 中看到它。

```
...: plt.tight_layout();
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_697_0.png)

得益于 `GridSpec`，汇总显示包含了跨越多行和多列的子图。

结果被赋值给两个变量，按照惯例分别称为 `fig` 和 `ax`。请记住，使用 `pyplot` 方法时，这两个对象是在后台自动创建的。

要显示绘图，请添加以下行，然后按回车键：

```
...: ax.plot(data);
```

这将生成图 19-16 中的绘图，该图与图 19-3 中的完全相同。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_700_0.png)

图 19-16：使用面向对象风格生成的简单折线图

由于你将绘图赋值给了 `fig` 变量，因此只需在控制台中输入 `fig` 即可重新生成它：

```
In [26]: fig
```

面向对象的绘图风格其实并不神秘。关键在于将 `pyplot` 创建的 `Figure` 和 `Axes` 对象赋值给变量。你将不再获得 `pyplot` 自动化功能的好处，但作为回报，你打开了通往大量用于自定义绘图的对象属性和方法的大门。

#### 使用面向对象风格创建和操作绘图

为了更好地理解面向对象风格，让我们用它来重新创建第 542 页“使用 pyplot 方法创建和操作绘图”中的悬链线示例。为了展示该风格的一些增强功能，我们将强制 y 轴穿过绘图的中心。

如果你使用的是 Qt 控制台，请现在重启内核。然后，导入 NumPy 和 Matplotlib 并重新生成悬链线数据：

```
In [27]: import numpy as np
In [28]: import matplotlib.pyplot as plt
In [29]: x = np.arange(-5, 5, 0.1)
In [30]: y = np.cosh(x)
```

要创建单个绘图，请输入以下内容，然后按 CTRL-ENTER（在控制台中）：

```
In [31]: fig, ax = plt.subplots()
```

接下来，调用 AXES 对象的 `set()` 方法，并为其传递标题、轴标签和轴限制的关键字参数。这是一个便捷方法，允许你一次性设置多个属性，而不是为每个属性调用特定的方法。你可以使用单行换行，或者在每个逗号后按回车键以产生更易读的垂直堆叠，如下所示：

```
...: ax.set(title='A Catenary',
...:         xlabel='Horizontal Distance',
...:         ylabel='Height',
...:         xlim=(-8, 8.1),
...:         ylim=(0, 60))
```

现在，让我们将 y 轴移动到图表的中心，而不是沿着侧面。在 Matplotlib 中，spines 是连接轴刻度线并标出包含绘图数据区域边界的线条。它们的默认位置是围绕绘图，刻度和标签沿着左侧和底部边距（见图 19-16）。但 spines 也可以放置在任意位置。使用面向对象风格，我们可以使用 `Spine` 子类的 `set_position()` 方法来实现这一点。

以下代码首先将左侧（y）轴移动到 x 轴上的 0 值。然后，将线宽设置为 2，以便轴在稍后将使用的背景网格中稍微突出一些：

```
...: ax.spines.left.set_position('zero')
...: ax.spines.left.set_linewidth(2)
```

以下行通过将其颜色设置为 none 来关闭绘图的右边界：

```
...: ax.spines.right.set_color('none')
```

接下来的三行分别对底部轴和顶部轴重复此过程：

```
...: ax.spines.bottom.set_position('zero')
...: ax.spines.bottom.set_linewidth(2)
...: ax.spines.top.set_color('none')
```

要完成绘图，请添加背景网格并调用绘图方法，传递 x 和 y 数据，并将线宽设置为 3，颜色设置为黑色（'k'）：

```
...: ax.grid()
...: ax.plot(x, y, lw=3, color='k');
```

这将生成图 19-17 中的绘图。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_703_0.png)

图 19-17：使用面向对象风格构建的悬链线折线图

如果你省略与 spines 相关的代码，你可以用与 pyplot 方法大致相同的代码量重现图 19-4 中的绘图。因此，面向对象风格的冗长在很大程度上是因为你可以用它做更多的事情，而人们通常会利用这一点。

pyplot 方法中可用的方法在面向对象风格中有等效方法。不幸的是，方法名称通常不同。例如，pyplot 中的 `title()` 变成了 `set_title()`，`xticks()` 变成了 `set_xticks()`。这就是为什么选择一种方法并坚持使用它是一个好主意的原因之一。

一些更常见的用于创建面向对象绘图的方法列在表 19-3 中。你可以在 https://matplotlib.org/stable/plot_types/index.xhtml 和本章前面第 538 页引用的 Matplotlib 图库中找到其他方法，例如用于制作箱线图、小提琴图等。

**表 19-3：** 用于创建绘图的有用面向对象方法

| 方法 | 描述 | 示例 |
|---|---|---|
| bar | 制作条形图 | ax.bar(x, height) |
| barh | 制作水平条形图 | ax.barh(x, height) |
| contour | 绘制等高线图 | ax.contour(X, Y, Z) |
| contourf | 绘制填充等高线图 | ax.contourf(X, Y, Z, cmap='Greys') |
| hist | 制作二维直方图 | ax.hist(x, bins) |
| pie | 显示饼图 | ax.pie(x=[8, 80, 9], labels=['A', 'B', 'C']) |
| plot | 将数据绘制为线条/标记 | ax.plot(x, y, 'r+') # 红色十字 |
| polar | 制作极坐标图 | fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})<br>ax.plot(theta, r, 'bo') # 蓝色圆点 |
| scatter | 制作散点图 | ax.scatter(x, y, marker='o') |
| stem | 绘制垂直线到 y 坐标 | ax.stem(x, y) |

用于处理 Figure 和 Axes 对象的常用方法分别列在表 19-4 和表 19-5 中。在许多情况下，这些方法的工作方式与表 19-2 中的 pyplot 方法类似，尽管方法名称可能不同。

**表 19-4：** 用于处理 Figure 对象的有用面向对象方法

| 方法 | 描述 | 示例 |
|---|---|---|
| add_subplot | 添加或检索 Axes | ax = fig.add_subplot(2, 2, 1) |
| close() | 关闭图形 | plt.close(fig2) |
| colorbar | 向 Axes 添加颜色条 | fig.colorbar(image, ax=ax) |
| constrained_layout | 自动调整子图布局 | fig, ax = plt.subplots(constrained_layout=True) |
| gca | 获取当前图形上的当前 Axes 实例 | fig.gca() |
| savefig | 保存为 .jpg、.png、.pdf 等 | fig.savefig('filename.jpg') |
| set_size_inches | 以英寸为单位设置图形大小 | fig.set_size_inches(6, 4) |
| set_dpi | 设置图形每英寸点数 | fig.set_dpi(200) # 默认值为 100。 |
| show | 从终端运行或交互模式关闭时显示绘图 | plt.show() |
| subplots | 创建带有 Axes 的图形 | fig, ax = plt.subplots(2, 2) |
| suptitle | 向图形添加总标题 | fig.suptitle('text') |
| tight_layout | 自动调整子图布局 | fig.tight_layout() |

**表 19-5：** 用于处理 Axes 对象的有用面向对象方法

| 方法 | 描述 | 示例 |
|---|---|---|
| annotate | 向 Axes 添加文本和箭头 | ax.annotate('text', xy=(5, 2)) |
| axis | 获取或设置轴属性 | ax.axis([xmin, xmax, ymin, ymax]) |
| axhline | 添加水平线 | ax.axhline(y_loc, lw=5) |
| axvline | 添加垂直线 | ax.axvline(x_loc, lw=3, c='red') |
| grid | 添加网格线 | ax.grid() |
| imshow | 将数据显示为图像 | pic = plt.imread('img.png')<br>ax.imshow(pic, cmap='gray')) |
| legend | 在 Axes 上放置图例 | `ax.plot(data, label='Data')`<br>`ax.legend()` |
| loglog | 在每个轴上使用对数缩放 | `ax.loglog()` |
| minorticks_on | 在轴上显示次要刻度 | `ax.yaxis.get_ticklocs(minor=True)`<br>`ax.minorticks_on()` |
| minorticks_off | 从轴上移除次要刻度 | `plt.minorticks_off()` |
| semilogx | 在 x 轴上使用对数缩放 | `ax.semilogx()` |
| semilogy | 在 y 轴上使用对数缩放 | `ax.semilogy()` |
| set | 一次性设置多个属性 | `ax.set(title, ylabel, xlim, alpha)` |
| set_title() | 设置 Axes 标题 | `ax.set_title('text', loc='center')` |
| set_xticks() | 设置 x 轴刻度 | `xticks = np.arange(0, 100, 10)`<br>`ax.set_xticks(xticks)` |
| set_yticks() | 设置 y 轴刻度 | `yticks = np.arange(0, 100, 10)`<br>`ax.set_yticks(yticks)` |
| set_xticklabels | 在调用 set_xticks() 后设置 x 轴标签 | `labels = ['a', 'b', 'c', 'd']`<br>`ax.set_xticklabels(labels)` |
| set_yticklabels | 在调用 set_yticks() 后设置 y 轴标签 | `ax.set_yticklabels([1, 2, 3, 4])` |
| tick_params | 更改刻度、标签和网格 | `ax.tick_params(labelcolor='red')` |
| twinx | 创建共享 x 轴的新 y 轴 | `ax.twinx()` |
| twiny | 创建共享 y 轴的新 x 轴 | `ax.twiny()` |
| set_xlabel() | 设置 x 轴标签 | `ax.set_xlabel('text', loc='left')` |

| 方法 | 描述 | 示例 |
| :--- | :--- | :--- |
| `set_ylabel()` | 设置y轴标签 | `ax.set_ylabel('text', loc='top')` |
| `set_xlim()` | 设置x轴范围 | `ax.set_xlim(-5, 5)` |
| `set_ylim()` | 设置y轴范围 | `ax.set_ylim(0, 10)` |
| `set_xscale()` | 设置x轴刻度 | `ax.set_xscale('log')` |
| `set_yscale()` | 设置y轴刻度 | `ax.set_yscale('linear')` |
| `text` | 向坐标轴添加文本 | `ax.text(x, y, 'text')` |
| `xaxis.grid()` | 添加x轴网格线 | `ax.xaxis.grid(True, which='major')` |
| `yaxis.grid()` | 添加y轴网格线 | `ax.yaxis.grid(True, which='minor')` |

如`pyplot`部分所述，所有这些表格中的代码示例都代表简单情况。大多数方法接受多个参数，允许你根据字体样式和大小、线宽和颜色、旋转角度、爆炸视图等属性来微调你的绘图。要了解更多信息，请访问 Matplotlib 文档：https://matplotlib.org/。

#### 使用子图

与`pyplot`方法类似，面向对象的风格也支持使用子图（参见第545页的“使用子图”）。虽然有多种方法可以将子图分配给`Figure`和`Axes`对象，但`plt.subplots()`方法很方便，并返回一个NumPy数组，允许你使用标准索引或唯一名称（如`axs[0, 0]`或`ax1`）来选择子图。另一个好处是，你可以在绘制任何数据之前预览子图的几何布局。

> **注意**

创建子图的面向对象方法拼写为`subplots`，而`pyplot`方法使用`subplot`。

不带参数调用`plt.subplots()`会生成一个空的单图（图19-18）。从技术上讲，这创建了一个1×1的`AxesSubplot`对象。

```
In [32]: fig, ax = plt.subplots()
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_708_0.png)

生成多个子图类似于`plt.subplot()`方法，只是没有用于活动子图的索引参数。第一个参数表示行数；第二个参数指定列数。按照惯例，多个`Axes`对象使用复数名称`axs`，而不是`axes`，以避免与单个`Axes`实例混淆。

向`plt.subplots()`方法传递两个参数可以让你控制子图的数量及其几何布局。以下代码生成如图19-19所示的2×2子图网格，并将两个`AxesSubplot`对象的列表存储在`axs`变量中：

```
In [33]: fig, axs = plt.subplots(2, 2)
   ...: axs
Out[33]:
array([[<AxesSubplot:>, <AxesSubplot:>],
       [<AxesSubplot:>, <AxesSubplot:>]], dtype=object)
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_709_0.png)

图19-19：2×2排列中的四个子图

要激活一个子图，你可以使用它的索引。在这个例子中，我们在第一行的第二个子图上绘图，生成图19-20：

```
In [34]: fig, axs = plt.subplots(2, 2)
   ...: axs[0, 1].plot([1, 2, 3]);
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_709_1.png)

图19-20：使用子图索引[0, 1]进行绘图

或者，你可以通过使用元组解包为多个Axes单独命名和存储子图。每一行子图都需要放在自己的元组中。然后你可以使用名称而不是可读性较差的索引来选择子图。以下代码重现了图19-20：

```
In [35]: fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2)
   ...: ax2.plot([1, 2, 3]);
```

最后，`subplots()`方法接受额外的关键字参数，包括图形关键字，这些参数允许你执行诸如在绘图之间共享坐标轴、调整图形大小和布局等操作（图19-21）：

```
In [36]: fig, axs = plt.subplots(ncols=2,
   ...:                           nrows=2,
   ...:                           sharex=True,
   ...:                           sharey=True,
   ...:                           figsize=(6, 4),
   ...:                           tight_layout=True)
```

有关这些关键字的更多信息，请参阅该方法的文档：https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.xhtml。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_710_0.png)

#### 使用GridSpec构建多面板显示

`matplotlib.gridspec`模块（在第549页的“使用GridSpec构建多面板显示”中描述）也适用于面向对象的风格。现在让我们用它来重现图19-14中的火星多面板显示。这将让你直接比较`pyplot`和面向对象的方法。

#### 重建火星多面板显示

要重新开始，请在打开的控制台中重启内核（**内核 ▸ 重启当前内核**）或退出并重新打开控制台。如果你正在重启，请使用CTRL-L清除窗口。要在Jupyter Notebook中重启，请使用**内核 ▸ 重启并清除输出**。

现在，导入NumPy和Matplotlib，并使用`GridSpec`设置一个3×3的网格。在控制台中，在`In [39]`行之后按CTRL-ENTER以防止生成绘图（在Notebook中，使用ENTER）：

```
In [37]: import numpy as np

In [38]: import matplotlib.pyplot as plt

In [39]: fig = plt.figure()
   ...: gs = fig.add_gridspec(3, 3)
   ...:
```

接下来，构建直方图子图。将其命名为`ax1`，并使用图19-10中的网格索引定位它：

```
   ...: ax1 = fig.add_subplot(gs[0, :2])
   ...: ax1.set_title(' Goethite Distribution Location 1')
   ...: ax1.hist(np.random.normal(0.22, 0.02, size=500), bins=5)
```

继续在控制台中使用CTRL-ENTER，构建等高线图，如下所示：

```
   ...: ax2 = fig.add_subplot(gs[1, :2])
   ...: ax2.set_title('Goethite Concentration Location 1')
   ...: ax2.annotate('o--Sample A', xy=(1.3, 1.6))
   ...: x, y = np.arange(0, 3, 0.1), np.arange(0, 3, 0.1)
   ...: X, Y = np.meshgrid(x, y)
   ...: Z = np.absolute(np.cos(X * 2 + Y) * 2 + np.sin(Y + 3))
```

```
...: contour_map = ax2.contourf(X, Y, Z, cmap='Greys')
...: fig.colorbar(contour_map)
...:
```

接下来，我们将构建位于显示右上角的散点图：

```
...: ax3 = fig.add_subplot(gs[:2, 2])
...: ax3.set_title('Loc1 Goe-Hem Ratio')
...: ax3.set_xlabel('Hematite mg')
...: ax3.set_ylabel('Goethite mg')
...: ax3.scatter(np.random.normal(3, 1, 30),
...:             np.random.uniform(1, 30, 30))
...:
```

添加饼图楔形标签和楔形之间间隙的代码。这减少了代码重复，因为这些变量对于所有图表都是相同的：

```
...: labels = 'Goethite', 'Hematite', 'Jarosite'
...: explode = [0.1, 0.1, 0.2]
...:
```

完成图表，然后调用Figure对象的`tight_layout()`方法以防止绘图相互拥挤。在控制台中按ENTER或SHIFT-ENTER，在Jupyter Notebook中按CTRL-ENTER来生成显示：

```
...: ax4 = fig.add_subplot(gs[2, 0])
...: ax4.set_title('Sample A')
...: sizes = [35, 55, 10]
...: ax4.pie(sizes, labels=labels, explode=explode)
...:
...: ax5 = fig.add_subplot(gs[2, 1])
...: ax5.set_title('Sample B')
...: sizes = [35, 45, 20]
...: ax5.pie(sizes, labels=labels, explode=explode)
...:
...: ax6 = fig.add_subplot(gs[2, 2])
...: ax6.set_title('Sample C')
...: sizes = [35, 35, 30]
...: ax6.pie(sizes, labels=labels, explode=explode)
...:
...: fig.tight_layout();
```

请注意，与pyplot方法的主要区别在于一些方法名称，例如`set_title()`用于`title()`，以及使用子图名称。生成的显示应与图19-14相同，只是随机生成的数据会有一些变化。

要更改子图的宽度和高度，请参阅第554页的“更改子图的宽度和高度”部分。此任务对于两种绘图方法的工作方式相同。

`matplotlib.gridspec`模块让你对多面板显示中子图的放置有很强的控制力。然而，一如既往，Python有多种方法可以做同一件事，接下来我们将看看其中一种替代方案。

#### GridSpec的高级替代方案

Matplotlib库包含一些使用`GridSpec`的高级替代方案。例如，使用`subplot_mosaic()`方法，你可以使用逻辑名称（如`upper_left`和`right`）来布局你的网格。然后你可以使用这些名称来索引`axs`对象，如下所示：

```
In [40]: fig, axs = plt.subplot_mosaic([['left', 'upper right'],
    ...:                                ['left', 'lower right']],
    ...:                               figsize=(4.5, 3.5),
    ...:                               tight_layout=True)
    ...: axs['upper right'].set_title('upper right');
```

这会产生图19-22中的显示。子图按照它们在`In [40]`行中被分配的顺序进行布局。

#### 插入绘图

*插入*绘图——即在一个绘图中嵌套另一个绘图——对于展示外部绘图中某部分的更详细信息、同一数据的不同处理方式、数据的地理位置等非常有用。插入绘图类似于子图，但它是使用不同的技术构建的。

要创建插入绘图，首先需要创建一个`Figure`对象，然后使用`add_axes()`方法向其添加`Axes`。在控制台或Notebook中输入以下代码；如果你已在当前会话中执行过导入语句，可以忽略它们：

```
In [41]: import numpy as np
In [42]: import matplotlib.pyplot as plt
In [43]: %matplotlib inline
In [44]: x = np.arange(0, 25)
In [45]: y = x**3
```

现在，设置Figure和Axes对象。在这个例子中，ax2代表插入绘图：

```
In [46]: fig = plt.figure()
...: ax1 = fig.add_axes([0, 0, 1.0, 1.0])
...: ax2 = fig.add_axes([0.1, 0.6, 0.4, 0.3])
...:
```

传递给`add_axes()`方法的看似晦涩的列表代表Axes rect参数。这定义了矩形Axes对象的尺寸。这些值的范围从0到1，分别表示矩形的左、下、宽度和高度。

现在创建主绘图和插入绘图：

```
...: # 主绘图
...: ax1.plot(x, y, 'k*-')
...: ax1.set_xlabel('x')
...: ax1.set_ylabel('y')
...:
...: # 插入绘图
...: ax2.plot(x, np.sin(y), 'r*-')
...: ax2.set_xlabel('x')
...: ax2.set_ylabel('y')
...: ax2.set_title('Y的正弦值')
```

你应该会得到一个类似于图19-23所示的绘图。

### 三维绘图

尽管Matplotlib主要为二维绘图设计，但它包含一个支持三维散点图、直方图、曲面图、等高线图等的Axes3D类。以下是一个示例：

```
In [47]: import numpy as np
   ...: import matplotlib.pyplot as plt
   ...:
   ...: z = np.arange(0, 200, 1)
   ...: x = z * np.cos(25 * z)
   ...: y = z * np.sin(25 * z)
   ...:
   ...: ax = plt.figure().add_subplot(projection='3d')
   ...:
   ...: ax.plot(x, y, z, 'black');
```

关键是在创建Axes对象时传递`projection='3d'`关键字。如果你觉得更容易阅读，也可以使用这种替代的两行语法：

```
...: fig = plt.figure()
...: ax = plt.axes(projection='3d')
```

两种方式都会生成图19-24所示的绘图。

要了解更多关于三维绘图的信息，请访问 https://matplotlib.org/stable/tutorials/toolkits/mplot3d.xhtml。

### 动画绘图

科学家们经常研究动态现象，如洋流和驯鹿迁徙。无论是基于实际观察还是模拟行为，在绘图中可视化运动的能力——这个过程称为*动画*——可以带来对现象的洞察和更好的理解。动画还能增强演示效果，帮助你的观众更好地理解你试图传达的观点。

正如你可能预料的那样，Matplotlib提供了多种动画绘图的方式。对于简单的动画，你可以通过在循环中迭代来手动更新和绘制变量。为了方便以及处理更复杂的动画，你可以使用`matplotlib.animation`模块（https://matplotlib.org/stable/api/animation_api.xhtml）。

`animation`模块包含`FuncAnimation`类，它通过重复调用一个函数来为可视化添加动画效果。`ArtistAnimation`类使用一组固定的`Artist`对象（如预先计算好的图像列表）来制作动画。通常，`FuncAnimation`更易于使用且更高效。我们这里不介绍`ArtistAnimation`。

#### 使用for循环为绘图添加动画

为绘图添加动画最简单的方法可能是使用`for`循环。让我们使用第545页“使用子图”中的正弦波示例来尝试一下。在控制台中输入以下代码，在第一行后按CTRL-ENTER，在最后一行后按ENTER：

```
In [48]: import numpy as np
   ...: import matplotlib.pyplot as plt
   ...: import time
   ...: %matplotlib qt
   ...:
   ...: t = np.arange(-12.5, 12.5, 0.1)
   ...: amplitude = np.sin(t)
   ...:
   ...: fig, ax = plt.subplots()
   ...: line, = ax.plot(t, amplitude)
   ...: for i in range(30):
   ...:     updated_amp = np.sin(t + i)
   ...:     line.set_ydata(updated_amp)
   ...:     fig.canvas.draw()
   ...:     fig.canvas.flush_events()
   ...:     time.sleep(0.1)
```

首先像往常一样导入NumPy和Matplotlib，但这次添加标准库的`time`模块。`time.sleep()`方法将让我们稍后控制动画的速度。

我们将在外部Qt窗口中显示动画，因此调用`%matplotlib qt`魔术命令。如果你在Jupyter Notebook中工作，可以使用`%matplotlib notebook`命令在notebook内显示动画。

接下来，重现之前的时间（`t`）和`amplitude`数据，然后分配`fig`和`ax`变量。要使用`for`循环为绘图添加动画，你需要在每次循环迭代之前更新显示的数据。因为我们绘制的是一条线，所以将一个`line`变量分配给绘图。注意`line`后面的逗号，这表明这是一个元组解包过程。

启动一个运行30次的for循环。每次循环，通过使用方程`np.sin(t + i)`将循环编号（i）添加到y数据中，将时间序列移动一秒。将结果分配给`updated_amp`变量。要在绘图前更新线对象，调用其`set_ydata()`方法并传递`updated_amp`变量。

要更新已被修改但未自动重绘的Figure对象，调用`canvas.draw()`。接着调用`canvas.flush_events()`方法，该方法清除绘图，以便下一次迭代可以从空白屏幕开始。

最后调用`time.sleep()`方法并传递0.1。这是程序执行暂停的秒数。你可以随意调整这个数字，看看对动画的影响；数字越大，动画进行得越慢。

要运行动画，在控制台中按ENTER；在Jupyter Notebook中按CTRL-ENTER。要返回到内联绘图，记得使用`%matplotlib inline`魔术命令。

你也可以使用pyplot方法来实现这种实时动画。以下是一个示例，我们通过添加一个用二次方程计算的新点来持续更新散点图。在Qt控制台或Spyder文本编辑器中运行它：

```
In [49]: import numpy as np
    ...: import matplotlib.pyplot as plt
    ...: %matplotlib qt
    ...:
    ...: x = 0
    ...: for i in range(30):
    ...:     x = x + 1
    ...:     y = x**2
    ...:     plt.scatter(x, y)
    ...:     plt.title("二次函数")
    ...:     plt.xlabel("x")
    ...:     plt.ylabel("x的平方")
    ...:     plt.pause(0.1)
```

注意这里使用`plt.pause()`代替了`time.sleep()`。`plt.pause()`方法以秒为参数，并在此时间间隔内运行GUI事件循环。活动图形将在暂停前更新并显示，GUI事件循环（如果有的话）将在暂停期间运行。

随着动画的运行，x轴和y轴会自动调整以适应不断扩大的绘图范围。当动画完成时，你应该会看到一个类似于图19-25所示的绘图。

对于复杂的动画，Matplotlib文档建议使用`matplotlib.animation`模块而不是`for`循环。我们接下来将介绍这种技术。

#### 使用FuncAnimation类为绘图添加动画

`FuncAnimation`类通过重复调用一个函数来制作动画。它比上一节使用的`for`循环过程提供了更正式和灵活的方法。

让我们使用面向对象风格为同一绘图中的两条线添加动画。在控制台或Jupyter Notebook中输入以下内容（如果你使用Notebook，将`%matplotlib qt`魔术替换为`%matplotlib notebook`）：

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
```

```python
%matplotlib qt

x = np.arange(-6, 6, 0.02)
y = np.sin(2 * x) / x
scaler = np.arange(1, 10, 0.1)

fig, ax = plt.subplots()
line1 = ax.plot(x, y, color='k', lw=2)[0]
line2 = ax.plot(x, y, color='r', ls='--')[0]

def animate(frame):
    line1.set_ydata(y / frame)
    line2.set_ydata(y / frame * -0.2)

animated = FuncAnimation(fig, animate, frames=scaler, interval=20)
```

从 `matplotlib.animation` 模块中添加 `FuncAnimation` 到导入列表 ❶。接下来，使用 NumPy 生成一些用于绘图的数据。`scaler` 数组将让你能够修改 `x` 和 `y` 数据，从而在动画运行时打印出新的内容 ❷。

设置 `fig` 和 `ax` 对象，然后为每条线绘制一个图形，将第一条线的颜色设置为黑色，第二条设置为红色。同时将第一条线的线宽设置为 2，第二条线的线型设置为虚线。

对于两条线，都在绘图代码末尾添加一个零索引 `[0]` ❸。绘图命令返回一个线对象序列，而我们只需要序列中的第一个项目。这代表了与上一节中用于动画化正弦波的元组解包方法 `(line, = ax.plot(t, amplitude))` 的一种替代方案。

现在是时候定义一个函数来更新数据以创建动画的每一帧了。我们将这个函数命名为 `animate`，参数名为 `frame`。这个参数的参数值将是 `scaler` 数组，它将由 `FuncAnimation()` 类中的 `frames` 参数传递。

在每条线上使用 `set_ydata()` 方法，并传入 `y` 数据除以 `scaler` 数组的结果。对于第二条线，将 `scaler` 乘以一个负标量，这样 `line2` 看起来就会与 `line1` 不同。

要完成代码，调用 `FuncAnimation()` 并传入它将在其上绘制的 `Figure` 对象（`fig`）、用户定义的函数（`animate`）以及 `frames` 和 `interval` 参数。`frames` 参数代表传递给用户定义函数以生成动画每一帧的数据源。它可以是一个可迭代对象、一个整数、一个生成器函数或 `None`。`interval` 参数设置帧之间的延迟时间（以毫秒为单位）。增加这个数字会减慢动画速度。

> **注意**

你可以将标量 NumPy 数组直接赋值给 `frames` 参数，像这样：`FuncAnimation(fig, animate, frames=np.arange(1, 10, 0.1), interval=20)`。虽然这消除了对 `scaler` 变量的需求，但代码的可读性可能较差。

通过在控制台中按 ENTER 键，或在 Jupyter Notebook 中按 CTRL-ENTER 键来运行代码。你应该会看到两个动画化的线图，如图 19-26 所示。要停止动画，请点击绘图窗口右上角的 **关闭** 按钮。否则，在调用 `FuncAnimation()` 时，设置 `repeat=False` 以在单次运行后停止动画。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_722_0.png)

图 19-26：函数动画的屏幕截图

`FuncAnimation()` 中一个值得一提的可选参数是 `fargs`。它是 *函数参数* 的缩写，当你的用户定义函数接受多个参数时使用。第一个参数始终保留给 `FuncAnimation()` 中的 `frames` 参数，但你可以将后续参数（那些在 `frames` 之后的参数）作为有序的参数元组传递，如下所示：

```python
ani = FuncAnimation(fig, func, frames=param1, fargs=(param2, param3))
```

最后，要将动画保存为 `.gif` 文件，请使用 `save()` 方法，并可选地指定每秒帧数（`fps`）和每英寸点数（`dpi`）参数，如下所示：

```python
animated.save('animation.gif', fps=20, dpi=150)
```

其他支持的文件格式包括 `.avi`、`.mp4`、`.mov`，其他保存选项包括 `to_html5_video()` 和 `to_jshtml()` 方法。要了解更多关于 `FuncAnimation` 的方法和参数，请访问 https://matplotlib.org/stable/api/_as_gen/matplotlib.animation.FuncAnimation.xhtml。

### 样式化绘图

到目前为止，你已经通过在绘图时传递新值来更改了绘图的默认设置，例如线宽或标记颜色。但如果你想*同时*为多个绘图设置这些值，使你所有的线都显示为黑色呢？或者如果你想*循环使用*一组定义好的颜色顺序呢？

嗯，一种方法是在运行时设置参数，使用 `RcParams` 类的一个实例。这个类的名称代表*运行时配置参数*，你可以使用 `pyplot` 方法或面向对象风格从笔记本、脚本或控制台运行它。它将设置存储在 `matplotlib.rcParams` 变量中，这是一个类似字典的对象。

有一个非常长的可配置参数列表，你可以通过多种方式查看。要查看有效参数列表，请访问 https://matplotlib.org/stable/api/matplotlib_configuration_api.xhtml?highlight=rcparams/。要查看有关参数的更多详细信息，请运行 `import matplotlib as mpl`，然后运行 `print(mpl.matplotlib_fname())`。这将显示你计算机上 `matplotlibrc` 文件的路径，然后你可以打开并查看它。

#### 更改运行时配置参数

让我们看一个 `pyplot` 示例，其中我们标准化图形大小，将所有绘制的线设置为黑色，并循环使用两种不同的线型。这意味着绘制的第一条线将始终具有一致的样式，而绘制的第二条线将具有另一种一致的样式。在控制台中，输入以下内容：

```python
In [51]: import numpy as np
         import matplotlib.pyplot as plt
         import matplotlib as mpl
         from cycler import cycler
         %matplotlib inline
```

注意这里我们将 Matplotlib 导入为 `mpl`。以这种方式导入 Matplotlib 使我们能够访问比仅使用 `pyplot` 模块更多的功能。我们还导入了 `cycler`。`cycler` 类将让我们指定在绘制多数据图时要循环使用的颜色和其他样式属性。你可以在 https://matplotlib.org/stable/tutorials/intermediate/color_cycle.xhtml 上阅读相关内容。

要访问 `rcParams` 中的属性，可以像字典键一样处理它。你可以通过输入 `mpl.rcParams.keys()` 或访问上一节中列出的源来找到有效的参数名称。在接下来的三行中，我们设置图形大小、线条颜色和线条样式：

```python
         mpl.rcParams['figure.figsize'] = (5, 4)
         mpl.rcParams['lines.color'] = 'black'
         mpl.rcParams['axes.prop_cycle'] = cycler('linestyle', ['-', ':'])
```

> **注意**

你也可以通过 pyplot 设置参数，使用类似 `plt.rcParams['lines.color'] = 'black'` 的语法。

要循环使用线型，请使用 `axes.prop_cycle` 键，然后将参数（`'linestyle'`）和样式列表（实线和点线）传递给 `cycler` 工厂函数。这些默认值现在已为当前会话中你将进行的所有绘图重置。

最后，生成一些数据并绘制它：

```python
x = np.arange(0, 15, 0.1)
y = np.sin(x)

plt.plot(x, y)
plt.plot(x + 1, y - 2);
```

通常，此代码将生成一个包含两条实线的绘图，一条蓝色，一条橙色。然而，现在你得到两条黑色的线，通过不同的线型进行区分（图 19-27）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_725_0.png)

请注意，如果你在之前的绘图中绘制*三条*线，第三条线将循环回使用实线样式，你将有一条点线和两条实线。如果你想使用三种不同的样式，你需要将额外的样式添加到 cycler 中。

为了方便起见，Matplotlib 提供了函数，可以使用关键字参数同时修改单个组中的多个设置。这是一个示例，使用之前的绘图数据，我们首先重置 Matplotlib 的“出厂默认值”：

```python
In [52]: mpl.rcParams.update(mpl.rcParamsDefault)
```

现在，让我们使用 `rc()` 便捷函数将默认线宽更改为 5，线型更改为点划线：

```python
In [53]: mpl.rc('lines', lw=5, ls='-.')
         plt.plot(x, y);
```

这将生成图 19-28 中的绘图。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_726_0.png)

如果你想仅对特定代码块使用某种样式，样式包提供了一个上下文管理器，用于将你的更改限制在

#### 创建和使用样式文件

你可以将 Matplotlib 默认样式的更改保存到文件中。这使你能够为报告或演示文稿标准化绘图，并在项目团队内共享自定义设置。它还通过让你预设某些绘图参数并将其封装在外部文件中，减少了代码冗余和复杂性。

让我们创建一个简单的样式文件，为绘图设置一些标准，例如图形尺寸和分辨率、背景网格的使用，以及标题、坐标轴标签和刻度标签的字体和字号。在 Spyder 文本编辑器或任何文本编辑器中，输入以下内容：

```
# scientific_style.mplstyle

figure.figsize:    4, 3  # width & height in inches
figure.dpi:        200   # dots per inch
axes.grid:         True
font.family:       Times New Roman
axes.titlesize:    24
axes.labelsize:    20
xtick.labelsize:   16
ytick.labelsize:   16
```

> **注意**

有关创建样式文件的指导，请使用你计算机上的 matplotlibrc 文件（前面已提及）。你也可以在 https://matplotlib.org/stable/tutorials/introductory/customizing.xhtml 找到一份副本。

为了让 Matplotlib 能够轻松找到此文件，你需要将其保存在特定位置。首先，在控制台中输入以下内容以查找 matplotlibrc 文件的位置：

```
In [54]: import matplotlib as mpl

In [55]: mpl.matplotlib_fname()
```

```
Out[55]: 'C:\Users\hanna\anaconda3\lib\site-packages\matplotlib\mpl-data\matplotlibrc'
```

这将显示 *mpl-data* 文件夹的路径，其中包含 *matplotlibrc* 文件和一个名为 *stylelib* 的文件夹等。将你的样式文件保存到 *stylelib* 文件夹中，命名为 *scientific_style.mplstyle*（替换 *.txt* 扩展名）。

> **注意**

*如果 Matplotlib 后来难以找到此文件，你可能需要重启内核。在控制台中，点击 **Kernel** ▸ **Restart Current Kernel**。在 Jupyter Notebook 中，点击 **Kernel** ▸ **Restart**。*

现在，让我们使用此文件创建一个标准化的绘图。导入 pyplot 后，使用其 *style.use()* 方法加载样式文件，*无需*文件扩展名：

```
In [56]: import matplotlib.pyplot as plt

In [57]: plt.style.use('scientific_style')
```

接下来，使用面向对象的方式生成一个空图形。你应该会看到一个类似图 19-29 的绘图。

```
In [58]: fig, ax = plt.subplots()
   ...: ax.set_title('Standardized Title')
   ...: ax.set_xlabel('Standardized X-labels')
   ...: ax.set_ylabel('Standardized Y-labels');
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_729_0.png)

图 19-29：由样式文件生成的空标准化绘图

当你保存样式文件时，你可能注意到 *stylelib* 文件夹中充满了预先存在的 *mplstyle* 文件。这些文件创建了许多不同的绘图格式，你可以浏览它们以获取编写自己的样式文件的线索。在下一节中，我们将使用其中一个文件来覆盖 Matplotlib 的一些默认值。

#### 应用样式表

除了让你自定义自己的绘图外，Matplotlib 还提供了预定义的*样式表*，你可以通过使用 `style.use()` 来导入它们。样式表看起来与 *matplotlibrc* 文件相同，但在一个样式表中，你只能设置与绘图实际样式相关的 `rcParams`。这使得样式表可以在不同的机器之间移植，因为无需担心未安装的依赖项。只有少数 `rcParams` 无法重置，你可以在 https://matplotlib.org/stable/api/style_api.xhtml#matplotlib.style.use/ 查看这些参数的列表。

你可以在 https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.xhtml 查看可用样式表的示例。它们以缩略图条带的形式呈现，如图 19-30 所示。

其中一些样式表模拟了流行的绘图库，如 seaborn 和 ggplot。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_730_0.png)

> **注意**

*一个需要了解的重要样式表是 seaborn-colorblind 表。此样式表使用“色盲安全”颜色，专为 5% 到 10% 患有色盲的人群设计。*

让我们尝试使用 Matplotlib 附带的灰度样式表绘制一个散点图。首先，在控制台或 Jupyter Notebook 中，导入 NumPy 和 Matplotlib，然后调用灰度文件：

```
In [59]: import numpy as np
   ...: import matplotlib.pyplot as plt
   ...:
   ...: plt.style.use('grayscale')
   ...:
```

现在，生成一些虚拟数据以制作两个不同的点云：

```
   ...: x = np.arange(0, 20, 0.1)
   ...: noise = np.random.uniform(0, 10, len(x))
   ...: y = x + (noise * x**2)
   ...: y2 = x + (noise * x**3)
   ...:
```

最后，使用 `pyplot` 方法设置并执行绘图。两个轴都使用对数刻度。

```
   ...: plt.title('Grayscale Style Scatterplot')
   ...: plt.xlabel('Log X')
   ...: plt.ylabel('Log Y')
   ...: plt.loglog()
   ...: plt.scatter(x, y2, alpha=0.4, label='X Cubed')
   ...: plt.scatter(x, y, marker='+', label='X Squared')
   ...: plt.legend(loc=(1.01, 0.7));
```

你应该会看到一个类似于图 19-31 的绘图。由于使用了随机生成的数据，点的位置可能会有所不同。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_731_0.png)

图 19-31：使用灰度样式表制作的散点图

注意在调用 `plt.scatter()` ❶ 时使用了 `alpha` 关键字。`alpha` 属性控制不透明度，让你可以调节线条或标记的透明度。值为 1 表示完全不透明。

使一个数据集略微透明有助于解决*重叠绘制*问题，即一个数据集的标记绘制在另一个数据集的标记之上，遮挡了重叠的标记。半透明标记在相互堆叠时也会变得更暗，让你能够可视化数据密度（例如图 19-31 中更黑的圆圈）。

> **注意**

要控制标记的绘制顺序，请在调用 `plt.scatter()` 时使用 `zorder` 参数（例如 `zorder=2`）。具有较高 `zorder` 值的艺术家将绘制在具有较低值的艺术家之上。

回到我们的样式表：如果你打开 *grayscale.mplstyle*，你会看到它看起来很像我们在“创建和使用样式文件”（第 576 页）中制作的 *scientific_style.mplstyle* 文件。因此，如果现有的样式表不完全符合你的目的，你总是可以复制该文件，编辑它，并将其保存为新的样式表！

### 测试你的知识

- 6. 判断对错：操纵脊柱的能力是 `pyplot` 方法的一个优势。
- 7. 将摘要标题“火星针铁矿、赤铁矿和黄钾铁矾分布”添加到图 19-14 的显示中。使用你喜欢的任何绘图方法。
- 8. 使用以下代码生成三个用于绘图的数据集：`np.random.normal(0, 1, 50).cumsum()`。生成三个并排的子图，并使用 `for` 循环用不同的数据集填充每个子图。为每个子图提供一个唯一的标题，并使用黑色十字标记绘制数据。
- 9. 使用 `np.random.rand(4, 4)` 生成一个包含随机数据的二维 NumPy 数组。然后，使用 `heat = ax.imshow(data)` 绘制热图。使用 `for` 循环和 `range` 为 30 来为热图添加动画。
- 10. 使用方程 `velocity = 9.81 * time` 计算下落物体的速度。让物体下落 15 秒，并在每一秒，在单个绘图中发布其位置和速度，每个使用不同的 y 轴。

### 总结

本章的目标是介绍强大的 Matplotlib 绘图库，并（希望）解决其一些更令人沮丧的方面。一个主要的困惑来源是制作绘图有两个主要接口；为了保持一致性，你应该选择一个并坚持使用它。

`pyplot` 方法使用隐式的、“当前活动的” `Figure` 和 `Axes` 对象，其中 `Figure` 是一个空白画布，`Axes` 包含绘图元素，如线条、图例、标题等。为了简化绘图，`pyplot` 在幕后创建这些对象。

`pyplot` 方法在交互式使用 Matplotlib 和小型脚本中效果很好，但在构建更大的应用程序时，面向对象的方式更受青睐。将 `Figure` 和 `Axes` 对象显式分配给变量将帮助你跟踪多个绘图，并确保生成它们的代码尽可能清晰。你还将对某些绘图元素有更多控制权。

对于比 `pyplot` 方法更简单、更自动化的绘图，你可以使用 seaborn 包，它是 Matplotlib 的一个包装器。此外，pandas 数据分析包也包装了 Matplotlib，使绘图更加容易，尽管功能不那么强大。第 16 章概述了 seaborn 和 pandas 绘图，我们将在下一章再次讨论它们。

要进一步学习并了解高级 Matplotlib 功能，请查看官方网站 (https://matplotlib.org/) 和 Real Python (https://realpython.com/python-matplotlib-guide/) 上的教程和用户指南。你可以在 https://matplotlib.org/cheatsheets/ 找到有用的备忘单。

## 20
### PANDAS、SEABORN 和 SCIKIT-LEARN

科学实践中常见的做法是评估数据并利用其生成预测模型。在本章中，我们将使用 Python 三个最受欢迎的开源库来解决一个动物分类问题。通过这种基于实践、项目驱动的方法，我们将展示这些库的功能与协同作用，并演示使用 Python 进行科学研究所涉及的内容。

对于数据加载、分析和处理，我们将使用 pandas 包（[https://pandas.pydata.org/](https://pandas.pydata.org/)）。pandas 构建于 NumPy 和 Matplotlib 之上，底层使用基于数组的计算，但语法更简洁，使得编码和绘图更快捷、更轻松、更不易出错。与原生 Python 不同，pandas 能智能地读取表格化的文本文件数据，识别列、行、标题等。并且与它所基于的 NumPy 不同，pandas 能够处理异构数据类型，例如文本和数字的混合。

我们还将使用 seaborn 库（[https://seaborn.pydata.org/](https://seaborn.pydata.org/)），它封装了 Matplotlib，以生成更美观、更易用的可视化图表。它在 Matplotlib 高度可定制但冗长的语法与 pandas 极简的风格之间取得了良好的平衡。更棒的是，seaborn 与 pandas 紧密集成，可实现无缝绘图和高效的数据探索。

最后，scikit-learn 库（[https://scikit-learn.org/](https://scikit-learn.org/)）是 Python 主要的通用机器学习工具包。它提供了用于分类、回归、聚类、降维、预处理和模型选择的算法。

在接下来的章节中，你将把这些库应用于一个实际问题，并观察它们如何协同工作。但是，由于它们的规模和范围巨大，我们无法深入研究它们。每一本书都专门讨论过这些库，而 Wes McKinney 的《Python for Data Analysis》第二版中关于 pandas 的概述（尽管并非详尽无遗）也至少需要 270 页！

如果你想获得完整的图景，我在本章末尾的“总结”部分列出了一些额外的资源。你也可以在前面引用的官方网站上找到有用的教程和示例。

### 介绍 pandas Series 和 DataFrame

pandas 库包含专为处理常见数据源（如 Excel 电子表格和 SQL 关系数据库）而设计的数据结构。它的两个主要数据结构是 Series 和 DataFrame。其他库（如 seaborn）旨在与这些数据结构良好集成并提供额外功能，使 pandas 成为任何数据科学项目的绝佳基础。

#### Series 数据结构

*Series* 是一个带标签的一维数组，可以容纳任何类型的数据，例如整数、浮点数、字符串等。由于 pandas 基于 NumPy，Series 对象基本上是两个关联的数组。一个数组包含数据点值，可以是任何 NumPy 数据类型。另一个数组包含每个数据点的标签，称为 *索引*（表 20-1）。

**表 20-1：一个 Series 对象**

| 索引 | 值 |
| :--- | :--- |
| 0 | 42 |
| 1 | 549 |
| 2 | ' Steve |
| 3 | –66.6 |

与 Python 列表项的索引不同，Series 中的索引不需要是整数。在表 20-2 中，索引是元素的名称，值是它们的原子序数。

**表 20-2：具有有意义索引的 Series 对象**

| 索引 | 值 |
| :--- | :--- |
| Silicon | 14 |
| Sodium | 11 |
| Argon | 18 |
| Cobalt | 27 |

Series 的行为非常类似于 Python 字典，因为索引代表键。因此，它可以在许多上下文中替代字典。另一个有用的特性是，即使标签的顺序不同，在对不同的 Series 进行算术运算时，它们也会按索引标签对齐。

与列表或 NumPy 数组一样，你可以通过指定索引来切片 Series 或选择单个元素。你可以通过多种方式操作 Series，例如对其进行过滤、执行数学运算以及将其与其他 Series 合并。要查看 Series 对象可用的众多属性和方法，请访问 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.xhtml。

#### DataFrame 数据结构

*DataFrame* 是一个更复杂的二维结构。它是一个使用表格结构（如电子表格）组织的对象集合，包含列、行和数据（表 20-3）。你可以将其视为一个有序的列集合，带有两个索引数组。每一列代表一个 pandas Series。

**表 20-3：一个 DataFrame 对象**

| 索引 | 国家 | 州 | 县 | 人口 |
| :--- | :--- | :--- | :--- | :--- |
| 0 | USA | Alabama | Autauga | 54,571 |
| 1 | USA | Alabama | Baldwin | 182,265 |
| 2 | USA | Alabama | Barbour | 27,457 |
| 3 | USA | Alabama | Bibb | 22,915 |

第一个索引（用于行）的工作方式与 Series 中的索引数组非常相似。第二个索引用于跟踪标签序列，每个标签代表一个列标题。DataFrame 也类似于字典；列名构成键，每列中的数据序列构成值。与 Series 一样，DataFrame 也附带许多属性和方法。有关更多信息，请参阅 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.xhtml。

通过将索引对象和标签集成到其结构中，你可以轻松地操作 DataFrame。我们将在解决分类问题的过程中探讨其中一些功能。你也可以通过访问 https://pandas.pydata.org/docs/user_guide/10min.xhtml 上的“10 Minutes to pandas”教程来快速掌握基础知识。

### Palmer 企鹅项目

*Palmer 企鹅数据集* 包含了来自 Palmer 群岛三个岛屿的 342 只南极企鹅的观测数据（图 20-1）。该数据集由 *Palmer Station Antarctica LTER*（https://pal.lternet.edu/）提供。

图 20-1：南极 Palmer 群岛 Dream、Torgersen 和 Biscoe 岛的位置

研究中采样了三种不同的企鹅物种。按体型从大到小排列，它们是巴布亚企鹅、帽带企鹅和阿德利企鹅（图 20-2）。

图 20-2：Palmer 企鹅数据集中的三种企鹅物种，由 Charles Joseph Hullmandel 绘制（由 Wikimedia Commons 提供）

本项目的目标是生成一个模型，根据鳍状肢长度和体重等形态特征的组合来预测企鹅的物种。在机器学习中，这被认为是一个 *分类* 问题。我们将使用 pandas 加载、探索、验证和清理数据，使用 seaborn 绘制数据，并使用 scikit-learn 生成预测模型。

#### 项目大纲

像这样的数据科学项目遵循一系列逻辑步骤，如下所列：

1.  定义问题（最重要的一步）。
2.  收集原始数据并设置项目。
3.  处理数据（通过清洗、合并、填充、降维等）。
4.  探索数据。
5.  进行深入分析并开发模型和算法。
6.  应用模型并展示项目结果。

Jupyter Notebook 非常适合这个过程，因为它可以按顺序处理所有步骤，并且基本上是自文档化的。它还可以转换为幻灯片用于演示（如第 5 章所述）。

#### 设置项目

对于这个项目，我们将在一个专用的项目文件夹中使用 Jupyter Notebook。我们将使用简单方法（即直接在项目文件夹内的 conda 环境中）安装 Notebook 以及科学计算和绘图库（参见第 5 章）。通常，当你想使用库或应用程序的 *特定* 和 *持久* 版本时，你会使用简单方法。我们在这里使用它是为了练习，因为我们之前一直专注于模块化方法，即在 *base* 环境中安装 Notebook。

首先，在你的用户目录下创建一个名为 *penguins* 的文件夹。虽然你可以通过 Anaconda Navigator 来完成，但命令行更简洁，因此我们将继续使用它。

要创建项目的目录，请打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中），然后输入以下内容（使用你自己的目录路径）：

```
mkdir C:\Users\hanna\penguins
mkdir C:\Users\hanna\penguins\notebooks
```

这将创建一个 *penguins* 目录，其中包含一个 *notebooks* 子目录。接下来，在项目目录下创建一个名为 *penguins_env* 的 conda 环境，激活它，并安装我们将使用的库（根据需要替换你自己的路径）：

```
conda create --prefix C:\Users\hanna\penguins\penguins_env
conda activate C:\Users\hanna\penguins\penguins_env
conda install python notebook pandas seaborn
conda install -c conda-forge scikit-learn
```

你现在拥有一个用于该项目的 conda 环境，其中包含了 notebook、pandas、python、scikit-learn 和 seaborn 包。请记住第 2 章的内容，这个环境是隔离的，无法“看到”你系统上的其他包，例如 *base* 环境中的包。

此时，你的 *penguins_env* 应该是激活状态，你的项目目录结构应如图 20-3 所示。我们将直接从 seaborn 加载数据集，因此不需要 *data* 文件夹。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_740_0.png)

*图 20-3：企鹅项目的目录结构*

要为该项目创建一个 notebook，首先使用 Anaconda Prompt 或终端导航到 *notebooks* 文件夹：

```
cd C:\Users\hanna\penguins\notebooks
```

要启动 Notebook，请输入以下命令：

```
jupyter notebook
```

你现在应该能在浏览器中看到 Jupyter 仪表板。点击 **New** 按钮并选择 **Python[conda env:penguins_env]** 来创建一个新的 notebook。一个新的 notebook 应该会出现在你的浏览器中。点击 **Untitled**，将其命名为 *penguins_project*，然后点击 **Save** 按钮。你已准备就绪！

> **注意**

*如果你想在未来使用 Anaconda Navigator 打开 notebook；启动 Navigator，使用 Environments 选项卡激活 penguins_env，然后点击 Jupyter Notebook 磁贴上的 Launch 按钮。这将打开仪表板，你可以在其中导航到 notebook 文件夹并启动 penguins_project.ipynb。如果你想在 JupyterLab 中使用 Notebook，请参阅第 6 章中关于安装 JupyterLab 和启动 Notebook 的说明。*

#### 导入包并设置显示

在第一个 notebook 单元格中，导入 Matplotlib、seaborn 和 pandas。输入以下代码并使用 SHIFT-ENTER 执行，这会自动将你移动到一个新的空白单元格：

```
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

# Enable multiple outputs per cell:
%config InteractiveShell.ast_node_interactivity = 'all'

# Set plotting styles
sns.set_style('whitegrid')
sns.set_palette(['black', 'red', 'grey'])
```

> **注意**

通常，我们会在这里执行所有导入，但为了叙述的连贯性，我们将在稍后导入 scikit-learn 组件，以便在应用它们之前进行讨论。

默认情况下，Notebook 每个单元格只显示一个输出。`%config` 魔术命令覆盖了此设置，允许我们在单个输出单元格中看到多个输出，例如一个数据表加上一个条形图。

默认的 seaborn 调色板无疑是美丽的（参见 http://seaborn.pydata.org/tutorial/function_overview.xhtml），但在黑白书籍中它会失去一些魅力。作为折中方案，我们将使用 `whitegrid` 样式表，并将调色板重置为黑色、红色和灰色，分别对应数据集中的三种企鹅物种。

#### 加载数据集

Seaborn 附带了一些练习数据集，这些数据集在安装过程中会自动下载。所有这些都是逗号分隔值（.csv）文件，存储在 https://github.com/mwaskom/seaborn-data/ 的仓库中。如果你需要获取数据集名称，可以通过在 notebook 或控制台中运行 `sns.get_dataset_names()` 来检索（当然，需要先导入 seaborn）。

作为数据分析工具，pandas 可以读写存储在多种介质中的数据，例如文件和数据库（表 20-4）。示例语法为 `df = pd.read_excel('filename.xlsx')` 和 `df.to_excel('filename.xlsx')`，其中 `df` 代表 DataFrame。有关更多选项，请访问 https://pandas.pydata.org/docs/reference/io.xhtml。

除了表 20-4 中的方法外，`read_table()` 方法可以读取表格数据，例如文本（.txt）文件，其中的值由空格或制表符分隔。Python 通常可以检测到使用的分隔符，但你也可以将其作为参数传递，例如，`sep='\t'` 用于制表符。

**表 20-4：有用的 pandas I/O 方法**

| 输入（读取器） | 输出（写入器） |
| :--- | :--- |
| `read_csv()` | `to_csv()` |
| `read_excel()` | `to_excel()` |
| `read_hdf()` | `to_hdf()` |
| `read_sql()` | `to_sql()` |
| `read_json()` | `to_json()` |
| `read_html()` | `to_html()` |
| `read_stata()` | `to_stata()` |
| `read_clipboard()` | `to_clipboard()` |
| `read_pickle()` | `to_pickle()` |

除了加载外部源，你还可以从许多不同类型的输入创建 DataFrame。这些包括二维 ndarray、列表的列表或元组、字典或 series 的列表、现有的 DataFrame 等等。

尽管有所有这些选择，我们将使用 seaborn 的 `load_dataset()` 方法来加载企鹅数据集。这个专用方法从 seaborn 仓库读取 CSV 格式的数据集，并返回一个 pandas DataFrame 对象。在新的单元格中输入以下内容并按 SHIFT-ENTER：

```
# Load penguins dataset:
df = sns.load_dataset('penguins')
```

> **注意**

在这个 notebook 中，我使用简单的注释，例如 `# Load penguins dataset`，作为单元格标题。要创建合适的标题，你可以在每个代码单元格之前添加一个 Markdown 单元格，如第 5 章所述。

在前面的代码中，我们将 DataFrame 赋值给一个名为 `df` 的变量。这很方便，因为名称反映了数据类型。然而，没有理由不能使用另一个名称，例如 `penguins_df`。

#### 显示 DataFrame 并重命名列

加载数据后，你要做的第一件事就是查看它。对于像企鹅这样的大型数据集，pandas 默认会显示 DataFrame 的顶部和底部的一部分。要查看示例，请输入以下内容，然后按 CTRL-ENTER 执行单元格而不离开它：

```
# View dataframe head and tail:
df
```

要在可滚动的输出单元格中查看整个 DataFrame，请将此命令放在单元格顶部并重新运行：`pd.set_option('display.max_rows', None)`。

调用 DataFrame 会显示所有列以及前五行和后五行（图 20-4）。如果可能，列名应该是描述性的且简短。然而，这并不总是可行的，所以让我们练习更改列标题。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | sex |
|---|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 18.7 | 181.0 | 3750.0 | Male |
| 1 | Adelie | Torgersen | 39.5 | 17.4 | 186.0 | 3800.0 | Female |
| 2 | Adelie | Torgersen | 40.3 | 18.0 | 195.0 | 3250.0 | Female |
| 3 | Adelie | Torgersen | NaN | NaN | NaN | NaN | NaN |
| 4 | Adelie | Torgersen | 36.7 | 19.3 | 193.0 | 3450.0 | Female |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 339 | Gentoo | Biscoe | NaN | NaN | NaN | NaN | NaN |
| 340 | Gentoo | Biscoe | 46.8 | 14.3 | 215.0 | 4850.0 | Female |
| 341 | Gentoo | Biscoe | 50.4 | 15.7 | 222.0 | 5750.0 | Male |
| 342 | Gentoo | Biscoe | 45.2 | 14.8 | 212.0 | 5200.0 | Female |
| 343 | Gentoo | Biscoe | 49.9 | 16.1 | 213.0 | 5400.0 | Male |

344 行 × 7 列

*图 20-4：DataFrame 头部和尾部显示*

在同一个单元格中，添加以下代码将 `sex` 标题重命名为 `gender`。`inplace` 参数告诉 pandas 修改当前 DataFrame 而不是返回一个副本。按 CTRL-SHIFT 执行代码并移动到新单元格。

```
# Rename sex column to 'gender' and verify change:
df.rename(columns={'sex': 'gender'}, inplace=True)
df.head()
```

head() 方法显示 DataFrame 的前五行，如图 20-5 所示。要查看更多行，只需将要查看的行数作为参数传递即可。

| species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 18.7 | 181.0 | 3750.0 | Male |
| 1 | Adelie | Torgersen | 39.5 | 17.4 | 186.0 | 3800.0 | Female |
| 2 | Adelie | Torgersen | 40.3 | 18.0 | 195.0 | 3250.0 | Female |
| 3 | Adelie | Torgersen | NaN | NaN | NaN | NaN | NaN |
| 4 | Adelie | Torgersen | 36.7 | 19.3 | 193.0 | 3450.0 | Female |

*图 20-5：将 sex 列标题更改为 gender 后的 DataFrame 头部*

在图 20-4 中，行数和列数包含在输出的底部。你可能立即注意到一个问题：有 344 行，但之前我说过数据集有 342 个观测值。这种差异可能是由于两个常见的数据集问题之一造成的：重复值或缺失值。

#### 检查重复项

数据行意外重复的情况并不少见。这可能发生在数据集的初始创建过程中、后续编辑中，或者在数据传输和转换过程中。你应该在开始分析之前删除这些冗余数据，因为它会占用内存、减慢处理速度，并由于重复值的过度加权而扭曲统计数据。

幸运的是，pandas 附带了 duplicated() 方法来查找重复行。在新的单元格中，输入以下内容，然后按 CTRL-ENTER：

```
# Check for duplicate rows:
duplicate_rows = df[df.duplicated(keep=False)]
print(f'Number of duplicate rows = {len(duplicate_rows)}')
```

你应该得到以下输出，因为没有重复行：

```
Number of duplicate rows = 0
```

如果数据集中存在重复项，我们可以使用 `drop_duplicates()` 方法将其移除，如下所示：

```
df.drop_duplicates(inplace=True)
```

你也可以跨特定列查找重复值。在当前单元格底部输入以下内容，并按 SHIFT-ENTER 执行：

```
# Check for duplicates across specified columns:
df[df.duplicated(['bill_length_mm', 'bill_depth_mm', 'flipper_length_mm', 'body_mass_g'])]
```

请注意，内部方括号定义了一个包含列名的 Python 列表，而外部方括号代表用于从 pandas DataFrame 中选择数据的“选择方括号”。我们指定了七列中的四列，产生了图 20-6 中的输出。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_745_0.png)

正如你稍后将看到的，第 339 行是第 3 行（针对指定的四列）的重复项。但即使这里存在重复值，它们也不是我们需要视为重复的那种。相反，它们代表*缺失值*，我们将在下一节中介绍。

#### 处理缺失值

图 20-6 中的重复值由 *Not a Number* (`NaN`) 值表示。这是一个特殊的浮点值，所有使用标准 IEEE 浮点表示的系统都认可它。为了计算速度和便利性，它被用作 NumPy 和 pandas 的默认缺失值标记。`NaN` 和 Python 内置的 `None` 值本质上可以互换。默认情况下，这些空值不包含在计算中。

##### 查找缺失值

缺失的数据值会降低统计功效，并在估计参数和进行预测时可能导致偏差。要查找企鹅 DataFrame 中的缺失值，请在新单元格中输入以下内容，然后按 SHIFT-RETURN：

```
# Find null values
df.isnull().sum()
df[df.isnull().any(axis=1)]
```

第一个方法对缺失值求和，并将结果显示为表格（图 20-7）。企鹅数据集缺少 11 个性别标签和总共 8 个形态测量值。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_746_0.png)

第二个调用索引 DataFrame，其中*任何*列的值缺失（与*所有*列相对）。请记住，pandas 是建立在 NumPy 之上的，因此 axis 1 指的是列，axis 0 指的是行。你应该得到图 20-8 中描绘的结果。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 3 | Adelie | Torgersen | NaN | NaN | NaN | NaN | NaN |
| 8 | Adelie | Torgersen | 34.1 | 18.1 | 193.0 | 3475.0 | NaN |
| 9 | Adelie | Torgersen | 42.0 | 20.2 | 190.0 | 4250.0 | NaN |
| 10 | Adelie | Torgersen | 37.8 | 17.1 | 186.0 | 3300.0 | NaN |
| 11 | Adelie | Torgersen | 37.8 | 17.3 | 180.0 | 3700.0 | NaN |
| 47 | Adelie | Dream | 37.5 | 18.9 | 179.0 | 2975.0 | NaN |
| 246 | Gentoo | Biscoe | 44.5 | 14.3 | 216.0 | 4100.0 | NaN |
| 286 | Gentoo | Biscoe | 46.2 | 14.4 | 214.0 | 4650.0 | NaN |
| 324 | Gentoo | Biscoe | 47.3 | 13.8 | 216.0 | 4725.0 | NaN |
| 336 | Gentoo | Biscoe | 44.5 | 15.7 | 217.0 | 4875.0 | NaN |
| 339 | Gentoo | Biscoe | NaN | NaN | NaN | NaN | NaN |

图 20-8：所有包含缺失数据的 DataFrame 行

##### 填充和移除缺失值

在尝试从数据集进行分析或构建模型之前，必须处理缺失值。虽然忽略这个问题是一种可能性，但最好是填充缺失值或完全移除（丢弃）它们。执行此操作的方法列在表 20-5 中。

表 20-5：处理缺失数据的有用方法

| 方法 | 描述 |
|---|---|
| dropna | 根据参数，基于任何或所有值是否为空来移除包含缺失数据的行或列。 |
| fillna | 用常量或插值方法填充缺失值。参数包括 ffill 和 bfill 方法。 |
| ffill | “前向填充”，通过将最后一个有效观察值向前传播。 |
| bfill | “后向填充”，通过用下一行或下一列的值替换缺失值（如指定）。 |
| isnull | 返回指示缺失/NA 值的布尔值。 |
| notnull | 否定 isnull。 |

使用 `fillna()` 填充缺失值的选项包括用数据集中的平均值、中位数或最频繁值替换它们，以使整体统计量不会偏斜。例如，要使用列的平均值，你会使用此语法（不要将其添加到你的项目代码中）：

```
df['col1'] = df['col1'].fillna(df['col1'].mean())
```

> **注意**

pandas 库试图模仿 R 编程语言，`fillna()` 方法中的 na 代表 R 中用于缺失数据的 NA（不可用）标记。

当数据集较小且需要考虑每个观察值时，填充缺失数据很重要。而且如果许多列中只有一列缺失值，你可能不想“丢弃”该行中所有其他有用的数据。

因为我们有一个健壮的数据集，并且不容易估算和替换缺失的性别数据，我们将*丢弃*包含缺失数据的行。在新单元格中输入以下内容，然后按 SHIFT-ENTER：

```
# Drop Null Values
df = df.dropna(how='any')
df.isnull().sum()
```

在调用 `dropna()` 时使用赋值语句会导致当前 DataFrame (df) 被覆盖。这允许 DataFrame 随时间演变，但请注意，要擦除更改并将 DataFrame 恢复到之前的状态，你需要运行当前单元格上方的所有单元格。向 `dropna()` 传递 `how` 参数 `any` 意味着任何至少有一个缺失值的行都将被删除。

要检查结果，请重新运行 `isnull()` 方法。你应该得到图 20-9 中的输出。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_748_0.png)

图 20-9：丢弃空值后的空值摘要

DataFrame 不再包含缺失值。

##### 重新索引

*重新索引*是指使数据符合沿特定轴的给定标签集的过程。在标签位置没有数据的地方，将自动插入缺失值标记。

当我们在上一节中丢弃包含空值的行时，我们也删除了它们对应的索引。要查看结果，请在新单元格中运行以下代码并按 SHIFT-ENTER：

```
# Check index values after dropping rows.
df.head()
```

正如你在图 20-10 中看到的，DataFrame 索引（最左列）中存在一个间隙，其中包含空值的第 3 行已被丢弃。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 18.7 | 181.0 | 3750.0 | Male |
| 1 | Adelie | Torgersen | 39.5 | 17.4 | 186.0 | 3800.0 | Female |
| 2 | Adelie | Torgersen | 40.3 | 18.0 | 195.0 | 3250.0 | Female |
| 4 | Adelie | Torgersen | 36.7 | 19.3 | 193.0 | 3450.0 | Female |
| 5 | Adelie | Torgersen | 39.3 | 20.6 | 190.0 | 3650.0 | Male |

图 20-10：丢弃行会导致 DataFrame 索引缺失。

要恢复索引，请运行以下代码，然后使用 SHIFT-ENTER 执行单元格。

```
# After dropping nulls, reindex:
df.reset_index(drop=True, inplace=True)
df.head()
```

在 `reset_index()` 方法中，`drop=True` 表示旧索引不会作为新列保留在 DataFrame 中，因为没有必要保留该信息。`inplace=True` 参数意味着该方法调整当前 DataFrame 而不是返回副本。作为替代方案，你可以简单地重新分配 DataFrame，如下所示：

```
df = df.reset_index(drop=True).
```

调用 `head()` 方法显示索引现在是连续排序的（图 20-11）。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 18.7 | 181.0 | 3750.0 | Male |
| 1 | Adelie | Torgersen | 39.5 | 17.4 | 186.0 | 3800.0 | Female |
| 2 | Adelie | Torgersen | 40.3 | 18.0 | 195.0 | 3250.0 | Female |
| 3 | Adelie | Torgersen | 36.7 | 19.3 | 193.0 | 3450.0 | Female |
| 4 | Adelie | Torgersen | 39.3 | 20.6 | 190.0 | 3650.0 | Male |

图 20-11：重新索引后的 DataFrame 头部

Pandas 还包含其他几个重新索引函数，例如 `reindex()` 和 `reindex_like()`。你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/frame.xhtml 找到这些函数以及其他 DataFrame 函数。关于缺失值的更多信息，请参阅 https://pandas.pydata.org/docs/user_guide/missing_data.xhtml。

#### 探索数据集

至此，你已经通过检查重复项、移除缺失值和重新索引 DataFrame 清洗了数据。当然，可能仍然存在问题，例如不正确的值（例如，企鹅体重为一百万克）。发现并纠正这些问题需要对数据集进行探索，而 pandas 和 seaborn 提供了多种方法来帮助你完成此过程。这些相同的方法将帮助你理解数据集，以便你可以制定解决项目目标的计划。

##### 描述 DataFrame

让我们使用表格和图形的组合来探索 DataFrame。首先，我们将查看涉及的数据类型和整体统计信息。在一个新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
# 显示数据类型和数据统计信息：
df.dtypes
df.describe(include='all')
```

这将产生如图 20-12 所示的输出。

```
species              object
island               object
bill_length_mm       float64
bill_depth_mm        float64
flipper_length_mm    float64
body_mass_g          float64
gender               object
dtype: object
```

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| count | 333 | 333 | 333.000000 | 333.000000 | 333.000000 | 333.000000 | 333 |
| unique | 3 | 3 | NaN | NaN | NaN | NaN | 2 |
| top | Adelie | Biscoe | NaN | NaN | NaN | NaN | Male |
| freq | 146 | 163 | NaN | NaN | NaN | NaN | 168 |
| mean | NaN | NaN | 43.992793 | 17.164865 | 200.966967 | 4207.057057 | NaN |
| std | NaN | NaN | 5.468668 | 1.969235 | 14.015765 | 805.215802 | NaN |
| min | NaN | NaN | 32.100000 | 13.100000 | 172.000000 | 2700.000000 | NaN |
| 25% | NaN | NaN | 39.500000 | 15.600000 | 190.000000 | 3550.000000 | NaN |
| 50% | NaN | NaN | 44.500000 | 17.300000 | 197.000000 | 4050.000000 | NaN |
| 75% | NaN | NaN | 48.600000 | 18.700000 | 213.000000 | 4775.000000 | NaN |
| max | NaN | NaN | 59.600000 | 21.500000 | 231.000000 | 6300.000000 | NaN |

图 20-12：dtypes() 和 describe() 方法的输出

`describe()` 方法返回 DataFrame 的快速统计概览。传入 `all` 会生成*所有*列的统计摘要。如果你省略 `include` 参数，你将只看到*数值*列的摘要。

表格中出现的 `NaN` 值代表*不适用*的值，而不是缺失值。例如，你无法计算像 `species` 这样的分类特征的平均值，因此结果呈现为 `NaN`。

统计表并不能告诉你数据集中的每个值是否有效，但它确实有助于界定情况的好坏程度。如果最小值、最大值和平均值看起来合理，那么数据集可能是可靠的。

##### 使用 countplot 计算观测值

数据表格虽然有用，但可能很密集且难以解释。例如，数据是偏向雄性还是雌性企鹅？信息就在那里，但你必须努力挖掘出来。

在这些情况下，创建数据的可视化是有益的。seaborn 库提供了许多用于数据探索的统计图类型（表 20-6）。你可以在 seaborn 图库 (https://seaborn.pydata.org/examples/index.xhtml) 中看到这些示例，并且可以在 https://seaborn.pydata.org/tutorial.xhtml 找到绘图教程。

表 20-6：有用的 seaborn 绘图方法

| 方法 | 描述 |
|---|---|
| barplot() | 使用条形呈现分类数据，条形的高度或长度与其代表的值成比例。 |
| boxplot() | 通过四分位数对数值数据的局部性、分布和偏度组进行图形表示。 |
| countplot() | 使用条形可视化每个分类箱中的观测计数。 |
| histplot() | 一系列条形，用于将连续数据分箱并以分类形式显示。 |
| jointgrid() | 用于绘制带有边际单变量图的双变量图的网格。 |
| jointplot() | jointgrid() 的包装器，用于使用预设的双变量和单变量图绘制两个变量的 jointgrid()。 |
| lineplot() | 沿数轴显示数据的图形，其中记录在响应上方的标记表示出现次数。 |
| pairgrid() | 用于绘制数据集中成对关系的子图网格。 |
| pairplot() | pairgrid() 的更易于使用的包装器。 |
| relplot() | 用于使用散点图和折线图可视化统计关系的函数 |
| scatterplot() | 使用笛卡尔坐标显示两个变量值的图表。可以通过标记编码（颜色/大小/形状）纳入其他变量。 |
| stripplot() | 一个变量为分类变量的散点图。 |
| swarmplot() | 点不重叠的 stripplot。 |
| violinplot() | boxplot 和核密度估计的组合，显示定量数据在一个（或多个）分类变量的多个级别上的分布。 |

让我们看一个例子，我们绘制企鹅的数量及其性别。在一个新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
# 绘制物种和性别计数：
sns.countplot(data=df, x='species', hue='gender')
plt.xticks(rotation=45)
plt.legend(loc='best');
```

这将产生图 20-13 中的输出。

通过可视化数据，我们可以立即看到帽带企鹅物种的数量有点少，而性别划分接近相等。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_753_0.png)

那么*每个岛屿*的企鹅分布呢？它们是一个快乐的大家庭，还是有些更喜欢某个岛屿？要检查这一点，在一个新单元格中，输入以下代码，然后按 SHIFT-ENTER：

```
# 计算并绘制每个岛屿的企鹅物种：
sns.countplot(data=df, x='island', hue='species')
plt.legend(loc='best');
```

此代码计算每个岛屿的企鹅数量，以条形图呈现结果，并根据物种为条形着色（图 20-14）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_754_0.png)

图 20-14：按物种着色的每个岛屿采样企鹅数量的条形图

根据图 20-14，我们可以看到阿德利企鹅生活在所有岛屿上，但帽带企鹅只在梦幻岛发现，而巴布亚企鹅只在比斯科岛发现（岛屿位置见图 20-1）。因此，如果你有来自托格森岛的测量数据，你就知道你处理的是阿德利企鹅。而对于另外两个岛屿，维度空间减少了，因为你只需要在两个岛屿上选择两个物种之一。

> **注意**

*这里的一个假设是每个岛屿都经过了彻底的采样。我们是说，如果某个企鹅物种在特定岛屿的数据集中不存在，那么该物种就不生活在该岛屿上。在真实的研究中，你需要验证这个假设，因为没有证据并不等于不存在的证据。*

另一种计算每个岛屿每个物种数量的方法是使用 pandas 的 `get_dummies()` 方法结合 `groupby()` 方法。第一个方法将分类变量转换为*虚拟变量*，这些是用于表示分类数据的数值变量。第二个方法用于对大量数据进行分组并计算这些组上的操作。

在这种情况下，我们想要*求和*每个岛屿的企鹅物种，因此我们链接这些方法，并将按 `island` 列分组的 `species` 列传递给它们，然后是 `sum()` 方法。在一个新单元格中，输入以下代码，然后按 SHIFT-ENTER：

```
# 计算每个岛屿每个物种的企鹅数量
count_df = (pd.get_dummies(data=df, columns=['species']).groupby(
    'island', as_index=False).sum())
print(count_df.columns)
count_df[['island', 'species_Adelie', 'species_Gentoo', 'species_Chinstrap']]
```

调用 `print()` 让你可以看到新的“虚拟”列的名称（以粗体突出显示）：

```
Index(['island', 'bill_length_mm', 'bill_depth_mm', 'flipper_length_mm',
       'body_mass_g', 'species_Adelie', 'species_Chinstrap', 'species_Gentoo'],
      dtype='object')
```

代码的最后一行显示 `count_df` DataFrame 中的新列（图 20-15）。

| | island | species_Adelie | species_Gentoo | species_Chinstrap |
|---|---|---|---|---|
| 0 | Biscoe | 44 | 119 | 0 |
| 1 | Dream | 55 | 0 | 68 |
| 2 | Torgersen | 47 | 0 | 0 |

图 20-15：按岛屿和企鹅物种对列求和的 `count_df` DataFrame

检查表格数据的一个优点是，低值与高值一样明显。使用条形图时，由于条形很短，非常低的值可能会被误认为是 0。

你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.get_dummies.xhtml 和 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.xhtml 分别阅读更多关于 `get_dummies()` 和 `groupby()` 方法的信息。

##### 使用 pairplot 获取全局视图

因为可视化对于理解数据非常有效，seaborn 提供了 `pairplot()` 方法来绘制数据集中的成对关系。此方法创建一个轴网格，其中每个变量在单行中共享 y 轴，在单列中共享 x 轴。这让你可以快速发现数据中的模式。

要在新单元格中创建配对图，请输入以下代码，然后按 SHIFT-ENTER：

```
sns.pairplot(df, hue='species', markers=['o', '*', 'd']);
```

这里的参数分别是 DataFrame 的名称、用于为图表着色的列，以及标记类型。你可以在 https://matplotlib.org/stable/api/markers_api.xhtml 找到标记类型的列表。

由于数据集仅包含四个数值列，配对图（图 20-16）非常直观且易于理解。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_756_0.png)

配对图便于查看数据分布和关系。例如，散点图中点聚集成不同组的情况很重要，因为它们表明主成分分析（PCA）和 *k* 近邻等分类策略应该能够区分一个物种与另一个物种。具有线性关系的散点图，如鳍长与体重的关系，表明当已知其中一个特征时，回归技术可以预测另一个特征。

##### 使用散点图深入细节

尽管信息丰富，但即使是配对图也无法讲述全部故事。例如，性别在决定每个物种的体重和喙长方面扮演什么角色？要探索这一点，你需要更详细的图表。在新单元格中，输入以下内容并按 SHIFT-ENTER：

```
# 按物种和性别调查喙长与体重的关系：
sns.scatterplot(data=df,
                x='body_mass_g',
                y='bill_length_mm',
                hue='species',
                style='species',
                size='gender')

plt.legend(bbox_to_anchor=(1.3, 1.0));
```

在调用 `scatterplot()` 时，`hue`、`style` 和 `size` 参数分别控制标记的颜色、形状和大小。前两个基于 `species`，后者基于 `gender`；因此，代表雌性企鹅的数据点大小与同物种的雄性不同。使用 `bbox_to_anchor` 参数调用 `legend()` 可以防止图例覆盖在图表上并遮挡部分数据。你应该会得到图 20-17 中的结果。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_758_0.png)

图 20-17：按物种着色、按性别调整大小的喙长与体重散点图

该图显示，每个物种的雌性往往体型较小，喙较短，体重低于雄性。无论性别如何，阿德利企鹅和巴布亚企鹅的喙长似乎也与体重有更强的相关性。

你可以在 https://seaborn.pydata.org/generated/seaborn.scatterplot.xhtml 了解更多关于散点图的信息。

##### 使用箱线图和条形图调查分类散点

我们可以使用不同类型的图表，如 *箱线图* 和 *条形图*，进一步探索性别关系。要创建箱线图，请在新单元格中输入以下代码，然后按 SHIFT-ENTER：

```
# 按物种和性别绘制体重图：
box = sns.boxplot(x="body_mass_g",
                  y="gender",
                  orient='h',
                  hue='species',
                  data=df)
```

这将生成图 20-18 中的图表。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_759_0.png)

图 20-18：按物种和性别划分的企鹅体重箱线图

箱线图提供了关于数据对称性、分组和偏度的见解。每个箱体包含数据分布的第一至第三四分位数，箱体内的垂直线标记中位数。“须”延伸以显示分布的其余部分，但被视为“异常值”的点除外，这些点用菱形表示。

根据图 20-18 中的箱线图，阿德利企鹅和帽带企鹅体型相似，且小于巴布亚企鹅，并且所有物种的雌性往往体型较小。然而，性别之间存在重叠，这意味着仅凭体重无法明确区分雄性和雌性。

seaborn 条形图显示实际数据点，而不是像箱线图那样对其进行总结。让我们检查两个物种和性别的喙长测量值。在新单元格中，输入以下代码并按 SHIFT-ENTER：

```
# 按物种和性别绘制喙长图：
strip = sns.stripplot(data=df,
                     x='bill_length_mm',
                     y='gender',
                     hue='species',
                     dodge=True)
```

dodge 参数会移动每个物种的点以减少重叠，使图表更易于阅读（图 20-19）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_760_0.png)

图 20-19：按物种和性别划分的企鹅喙长条形图

根据该图，我们可以看到阿德利企鹅的喙明显短于其他两个物种。性别差异不太明显，但所有物种的雌性企鹅平均喙长往往较短。

##### 使用联合图组合视图

企鹅的另一个潜在特征是喙的垂直厚度，称为其 *深度*。你可以在图 20-2 中看到，巴布亚企鹅的喙窄而尖，而其他两个物种的喙更圆。尽管有多种图形化比较方法，但让我们尝试使用 *核密度估计（KDE）* 的联合图。

KDE 图是一种可视化数据集中观测值分布的方法，类似于直方图。但直方图通过计算离散区间中的观测值来近似数据的潜在概率密度，而 KDE 图使用高斯核平滑观测值，产生连续的密度估计。在绘制多个分布时，这会产生更少杂乱且更易于解释的图表。`jointplot()` 方法允许你使用双变量和单变量 KDE 图绘制两个变量。

在新单元格中，输入以下内容并按 SHIFT-ENTER：

```
# 按物种绘制喙深与喙长的关系图：
sns.jointplot(data=df,
              x="bill_length_mm",
              y="bill_depth_mm",
              kind="kde",
              hue="species",
              alpha=0.75);
```

这将生成图 20-20 中的图表。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_761_0.png)

从联合图边缘的高斯曲线可以清楚地看出，阿德利企鹅以其较短的喙长为特征，而巴布亚企鹅则以其较浅的喙深为特征。

你可以通过多种方式自定义联合图。要查看一些示例，请查看 http://seaborn.pydata.org/generated/seaborn.jointplot.xhtml 的文档。

##### 使用 radviz 可视化多维数据

pandas 库自带基于 Matplotlib 的绘图功能。这包括 radviz()（径向可视化）方法，用于以 2D 格式绘制多维数据集（图 20-21）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_762_0.png)

图 20-21：汽车数据集的 radviz 图表示例

在径向可视化中，DataFrame 中的维度（如企鹅的体重或喙长）均匀分布在圆周上。这些数值列中的数据被归一化到 0 到 1 之间的值，以便所有维度具有相等的权重。然后，这些数据被投影到圆形 2D 空间中，就好像有想象的弹簧将它们锚定到圆周上的列标签一样。一个点被绘制在作用于它的“弹簧”力之和等于零的位置。

径向可视化本质上是直观的。具有相似维度值的点将绘制在中心附近，具有相似值但维度在圆上相对的点也是如此。维度值大于其他值的点将被“拉”向圆的那一侧。企鹅数据集只有四个维度，但 `radviz()` 方法可以处理更多维度。

要创建径向可视化，请在新单元格中输入以下内容并按 SHIFT-ENTER：

```
# 创建径向可视化：
sns.set_theme(context='talk')
plt.figure(figsize=(7, 7))
pd.plotting.radviz(df.drop(['island', 'gender'], axis=1),
                     class_column='species',
                     color=['black', 'red', 'grey'],
                     marker='+',
```

##### 使用 corr() 量化相关性

pandas DataFrame 类提供了一个 `corr()` 方法，通过计算列的成对相关性（排除 NA/空值）来量化数据相关性。当你计划使用回归技术进行预测时，这非常有用。

在一个新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```python
correlations = df.corr()
sns.heatmap(correlations, center=1, annot=True);
```

第一行调用 `corr()` 方法，并将结果赋值给 `correlations` 变量。下一行将结果绘制为 seaborn 热力图（图 20-23）。`center` 参数是可选的，它告诉方法在绘制发散数据时，将颜色映射的中心值设置为多少。当值为 1 时，最佳相关性将以黑色绘制。`annot` 参数会开启每个彩色方块内的绘图注释。

热力图证实并量化了我们在配对图（图 20-16）中注意到的相关性。鳍状肢长度和体重的相关性最强，其次是鳍状肢长度和喙长。

有关 `corr()` 方法和 seaborn 热力图的更多信息，请访问 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.corr.xhtml 和 https://seaborn.pydata.org/generated/seaborn.heatmap.xhtml。

#### 检验你的知识

1.  以下哪些是 pandas Series 或 DataFrame 相对于 NumPy 数组的优势？
    a. 能够使用异构数据类型
    b. 能够使用数字*或*标签作为索引
    c. 能够加载 Python 字典
    d. 易于处理表格数据
2.  判断正误：在 DataFrame 中重命名列后，需要重新索引。
3.  将以下字典转换为 DataFrame，并将最后一列重命名为 “whales”：
    ```python
    animals = {'canines': ['husky', 'poodle', 'bulldog'],
               'felines': ['Siamese', 'Persian', 'Maine Coon'],
               'cetaceans': ['humpback', 'sperm', 'right']}
    ```
4.  显示上一题中 `animals` DataFrame 的第一行。
5.  翻转 `animals` DataFrame 的行和列（提示：查阅 pandas 的 `transpose()` 方法）。

### 使用 *k*-近邻算法预测企鹅物种

本项目的目标是开发一个基于 Palmer 群岛数据集对企鹅进行分类的模型。我们的数据探索表明，四个形态特征（喙长和喙深、鳍状肢长度以及体重）在众多图表中形成了独立但重叠的簇。这意味着机器学习分类算法应该能够处理这个问题。

最好从简单开始，如果你做一点研究，就会发现 *k*-近邻（*k*-NN）是机器学习中最基础、最适合初学者但又非常重要的分类算法之一。它使用距离度量来直观地找到一个新、未知数据点的 *k* 个最近邻居，然后利用这些邻居进行预测。

在图 20-24 中，两个类别（A 和 B）的数值数据点被绘制在散点图中。一个新的未标记数据点（★）落在两个簇之间。为了对这个新点进行分类，算法的 $k$ 参数被设置为 7。由于大多数最近的点属于 B 类，新数据点将被分配到 B 类。因为这是一个“投票”算法，$k$ 应始终设置为奇数以避免平局。

除了直观且易于解释外，$k$-NN 运行速度快，适用于小型数据集，对噪声具有鲁棒性，并且可以通过调整以获得更高的准确性。它还具有多功能性，因为它可以应用于分类和回归问题。

然而，该算法需要一个密集的数据集，这样点之间才不会相距太远。你拥有的数据*维度*（如鳍状肢长度和体重）越多，$k$-NN 正常工作所需的数据就越多。

此外，$k$-NN 与其他机器学习算法一样，需要其自己的数据准备流程。因为该算法仅适用于数值数据，你通常需要将分类值转换为整数，并将数值标准化到 0 和 1 之间。标准化是必要的，这样具有较大值的维度才不会扭曲距离计算。

#### 将分类数据转换为数值数据

如前所述，$k$-NN 算法使用*数值*数据。为了利用重要的非数值数据，如来源岛屿和性别，你需要将这些值转换为数字。

让我们首先使用 pandas 的 `get_dummies()` 方法（我们之前在统计每个岛屿的企鹅数量时使用过）来处理 `island` 列。接下来，我们将手动对性别重复此练习，以便你练习 DataFrame 的 `indexing`。在一个新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```python
# Prepare for k-NN.
# Add numerical columns for island and gender labels:
knn_df = pd.get_dummies(data=df, columns=['island'])

knn_df['male'] = 0
knn_df.loc[knn_df['gender'] == 'Male', 'male'] = 1

knn_df['female'] = 0
knn_df.loc[knn_df['gender'] == 'Female', 'female'] = 1

knn_df.iloc[:300:30]
```

要使用 `get_dummies()`，请将 DataFrame 和要转换的列标签传递给它。将结果赋值给一个名为 `knn_df` 的新 DataFrame。该方法将创建三个新列——每个岛屿一列——其值为 0 或 1，具体取决于 `island` 列中的值（Biscoe、Dream 或 Torgersen）。

接下来，为了演示，我们将使用不同的方法将 `gender` 列转换为新的 `male` 和 `female` 列。我们将为每个类别创建一个新列，并用零填充。然后，使用条件语句，我们将找到目标类别所在的行，并将列值更改为 1。例如，雄性企鹅的列将在 `gender` 列中包含雄性标识的行中包含 1；对于所有其他行，该列将包含 0。

首先创建一个名为 `male` 的新列。将该列赋值为 0。接下来，使用 pandas 的 `loc` 索引运算符选择 `knn_df` DataFrame 的一个子集。因为 pandas 可以对行和列使用基于标签和基于整数的索引，所以它提供了两个索引运算符。`loc` 运算符用于严格的基于标签的索引，而 `iloc` 运算符处理标签严格为整数的情况。在我们的例子中，列使用标签（如“species”），而行使用整数。

当前操作将把 `gender` 列中的 `Male` 值转换为 `male` 列中的 1 值。因此，选择性别列（`knn_df['gender']`），然后使用条件语句覆盖我们在上一行中设置的 0 值。

你这里的意思是，“获取 `gender` 列，如果其值为 `Male`，则在 `male` 列中填入 1。”

对 `female` 列重复此代码，然后使用 `iloc` 操作符在整个 DataFrame 中抽样行来检查结果 ②。这类似于列表索引，从开头开始，到索引 300，步长为 30 以选择每第 30 行。

你应该得到图 20-24 所示的输出。注意 DataFrame 右侧的五个新列。分类的 `island` 和 `gender` 列现在可以被 *k*-NN 算法使用，因此你可以利用所有可用的数据。

| | species | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender | island_Biscoe | island_Dream | island_Torgersen | male | female |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Adelie | 39.1 | 18.7 | 181.0 | 3750.0 | Male | 0 | 0 | 1 | 1 | 0 |
| 30 | Adelie | 39.2 | 21.1 | 196.0 | 4150.0 | Male | 0 | 1 | 0 | 1 | 0 |
| 60 | Adelie | 35.5 | 18.2 | 195.0 | 3350.0 | Female | 1 | 0 | 0 | 0 | 1 |
| 90 | Adelie | 38.1 | 18.6 | 190.0 | 3700.0 | Female | 0 | 1 | 0 | 0 | 1 |
| 120 | Adelie | 38.8 | 17.6 | 191.0 | 3275.0 | Female | 0 | 0 | 1 | 0 | 1 |
| 150 | Chinstrap | 52.7 | 19.8 | 197.0 | 3725.0 | Male | 0 | 1 | 0 | 1 | 0 |
| 180 | Chinstrap | 49.7 | 18.6 | 195.0 | 3600.0 | Male | 0 | 1 | 0 | 1 | 0 |
| 210 | Chinstrap | 43.5 | 18.1 | 202.0 | 3400.0 | Female | 0 | 1 | 0 | 0 | 1 |
| 240 | Gentoo | 47.8 | 15.0 | 215.0 | 5650.0 | Male | 1 | 0 | 0 | 1 | 0 |
| 270 | Gentoo | 45.5 | 15.0 | 220.0 | 5000.0 | Male | 1 | 0 | 0 | 1 | 0 |

*图 20-25：新的 `knn_df` DataFrame 的一个样本，其中包含用于岛屿和性别的新数值列*

通过将性别和岛屿数据转换为数字，我们用两个额外的维度补充了形态学数据。

如果你的目标是预测在海上采样的企鹅物种，你会希望删除与岛屿相关的列，因为你无法确定企鹅的来源地。

#### 设置训练和测试数据

*k*-NN 分类器是一种*监督*学习算法。这意味着你需要通过提供一组称为“训练”数据集的示例来向它展示答案*应该*是什么样子。然而，你不能将所有可用数据都用于训练集，因为你将没有客观的方法来测试结果。因此，你需要随机分割出一个较小的子集，用于测试模型的准确性。

作为一种惰性学习算法，$k$-NN 没有实际的训练阶段来“学习”一个判别函数并应用于新数据。相反，它加载或记忆数据，并在预测阶段使用它进行计算。

为方便起见，scikit-learn 在 `sklearn.model_selection` 模块中提供了 `train_test_split()` 方法。在一个新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
# Break out numerical and target data and split off train and test sets:
from sklearn.model_selection import train_test_split

1 X = knn_df.select_dtypes(include='number')  # Use numerical columns.
y = knn_df['species']  # The prediction target.

# Split out training and testing datasets:
2 X_train, X_test, y_train, y_test = train_test_split(X, y,
                                                    test_size=0.25,
                                                    random_state=300)
```

导入模块后，在新的 `knn_df` DataFrame 上调用 pandas 的 `select_dtypes()` 方法 1。此方法返回一个 DataFrame 的子集，根据列的数据类型包含或排除列。我们希望将数值列用于 $k$-NN 算法，因此将 `include` 设置为 'number'，并将结果分配给名为 x 的变量。

接下来，将 `species` 列分配给名为 y 的变量。这代表你试图预测的分类类别。注意，大写“X”、小写“y”的格式遵循 scikit-learn 文档中的约定。

使用 `train_test_split()` 方法分割训练和测试数据 2。你需要解包四个变量，分别用于 x 和 y 的训练和测试。因为我们传递给该方法的是 DataFrame，所以它将返回 DataFrame。

这里的一个关键参数是 `test_size`，表示为完整数据集的比例。默认情况下，这是 0.25，即 25%。因此，对于我们的企鹅数据集，这代表 83 个样本（332 × 0.25）。

为避免偏差，`train_test_split()` 方法在分割前会随机打乱数据。为了在多次函数调用中获得可重现的输出，你可以向 `random_state` 参数传递一个整数。如代码所示，这使你能够生成一组可重复的训练和测试数据。要生成新的随机集，你需要更改 `random_state` 值或完全不使用它。

虽然我们这里不需要它来获得好结果，但 `train_test_split()` 方法带有一个 `stratify` 参数，可确保分割保留原始数据集中观察到的每个目标类别的样本比例。因此，如果原始数据集采样了 25% 的 A 类和 75% 的 B 类，训练集和测试集将反映这一比例。这有助于避免抽样偏差，即样本不能代表真实总体。

要了解更多关于 `train_test_split()` 方法的信息，请访问 https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.xhtml。

#### 规范化数据

训练集和测试集中的每个数值数据列都应规范化为 0 到 1 之间的值。这可以防止具有较大数值的列对 k-NN 距离测量产生偏差。

由于列转换（如规范化）是机器学习中的常见操作，scikit-learn 提供了两个模块 `compose` 和 `preprocessing` 来简化任务。在一个新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
# Normalize numerical columns to 0-1:
from sklearn.compose import make_column_transformer
from sklearn.preprocessing import MinMaxScaler

❶ column_transformer = make_column_transformer((MinMaxScaler(),
                                                ['bill_depth_mm',
                                                 'bill_length_mm',
                                                 'flipper_length_mm',
                                                 'body_mass_g']),
                                               remainder='passthrough')

X_train = column_transformer.fit_transform(X_train)
❷ X_train = pd.DataFrame(data=X_train,
                          columns=column_transformer.get_feature_names_out())

X_train.head()

X_test = column_transformer.fit_transform(X_test)
X_test = pd.DataFrame(data=X_test,
                       columns=column_transformer.get_feature_names_out())

X_test.head()
```

首先导入 `make_column_transformer()` 方法和 `MinMaxScaler()` 方法。第一个方法让我们可以转换列数据；第二个方法指定如何转换。

要规范化数据，需要缩放数据，使最小值和最大值落在 0 到 1 之间。将 `MinMaxScaler()` 方法传递给 `make_column_transformer()` 方法 ❶。接下来，传递你想要转换的列；在本例中，是尚未缩放到 0 和 1 的数值列。默认情况下，转换器会*丢弃*你在前一个参数中未指定的列。为防止这种情况，将 `remainder` 参数设置为 `passthrough`。

现在你需要通过调用转换器的 `fit_transform()` 方法并传递你在上一节中创建的 `x_train` 变量来应用转换器。此方法转换数据并连接结果，返回一个数组。要将此数组转换回 DataFrame，请调用 pandas 的 `DataFrame` 类并传递 `x_train` 数组 ❷。列转换器在转换列的同时也会重命名列，因此对于 `columns` 参数，请在 `column_transformer` 对象上调用 `get_feature_names_out()` 方法。

调用 `x_train.head()` 查看结果，然后对测试集重复此代码。两个 DataFrame 的头部如图 20-26 所示。在两者中，列应具有新名称，所有列应包含数值数据，且值应在 0.0 到 1.0 之间。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_772_0.png)

图 20-26：规范化的 X_train 和 X_test DataFrame 的头部（水平截断显示）

要了解更多关于 scikit-learn 列转换器的信息，请访问 [https://scikit-learn.org/stable/modules/generated/sklearn.compose.make_column_transformer.xhtml](https://scikit-learn.org/stable/modules/generated/sklearn.compose.make_column_transformer.xhtml)。

你现在拥有了仅包含数字的 DataFrame，可用于训练和测试。`x_test` 和 `y_test` DataFrame 让你可以将这些数值 DataFrame 与物种调用关联起来。只有七个维度，这是一个*低维*数据集。而*高维*数据集在机器学习中很常见，可能有超过 100,000 个特征！

#### 运行 k-NN 并检查预测准确性

此时，数据已准备好用于 *k*-NN 分类器。是时候为那只企鹅命名了！

在新单元格中，输入以下代码，然后按 SHIFT-ENTER：

```python
# Run k-NN and check accuracy of prediction:
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score

knn = KNeighborsClassifier(n_neighbors=5, p=2)
knn.fit(X_train, y_train)
predictions = knn.predict(X_test)

accuracy = accuracy_score(y_test, predictions)
print(f"Model accuracy = {accuracy}")
```

要运行 *k*-NN，你需要从 scikit-learn 的 `neighbors` 模块 ([https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.xhtml](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.xhtml)) 导入 `KNeighborsClassifier` 类。要检查结果，需从 `metrics` 模块导入 `accuracy_score()` 方法。

调用 `KNeighborsClassifier` 并传入 *k* 值为 5，*p* 值为 2。*p* 值告诉分类器使用欧几里得距离（即直线距离）进行测量。这对于低维且异常值较少的数据集通常是合适的。

接下来，调用分类器的 `fit()` 方法进行训练，然后在 `X_test` 数据集上运行 `predict()` 方法。这将使用你*保留*用于训练的测量数据来预测物种。

最后，调用 `accuracy_score()` 方法并传入 `y_test` 和 `predictions` 变量。此方法将比较这两个数据集，并将准确性度量存储在 `accuracy` 变量中，然后你将其打印出来（图 20-27）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_773_0.png)

一开始，模型就正确匹配了 `X_test` 数据集中约 99% 的样本。但别太兴奋。它只是匹配了 `penguins` 数据集中*随机选择*的子集中的样本。如果你通过将 `train_test_split()` 方法的 `random_state` 参数从 300 改为 500 并重新运行单元格来生成新的测试集，你将得到 0.9642857142857143 的准确率。虽然这对于真实世界的数据集来说已经相当不错了，但让我们利用这个差异来看看在另一个项目中如何处理更大的不匹配情况。

#### 使用交叉验证优化 k 值

监督机器学习的目标是*超越*我们在训练样本中看到的内容进行泛化，以便我们可以可靠地对新数据进行分类。*k*-NN 分类器使用许多*超参数*，如 k、p 和 weights 来控制学习过程。此外，`train_test_split()` 方法中的 `test_size` 和其他参数可能对模型结果产生很大影响。你可以将这些参数视为可以转动以“调整”或“微调”模型拟合的旋钮。然而，你必须小心，不要将参数调整得*过于*精细。*过拟合*是一个常见问题，它可能潜伏在一个看似准确的模型背后（图 20-28）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_774_0.png)

在图 20-28 中，左侧图表显示了对随机训练数据集的三种拟合（过拟合、欠拟合和最佳拟合）。任何落在这些线右侧的点都将被分类为属于 B 类。

如果左侧图表代表我们将来可能拥有的所有数据，那么过拟合的模型将是最准确的。但看看当我们选择并发布一个新的训练集时会发生什么（图 20-28 右侧）。一些点保持不变，而另一些点发生了变化，过拟合的模型不再能很好地匹配数据。另一方面，欠拟合的模型既不能很好地建模训练数据，也不能充分泛化以匹配新数据。

通常，*k* 值越小，模型对数据的拟合就越“紧密”，过拟合的可能性就越大；*k* 值越大，模型欠拟合的可能性就越大。

在图 20-28 中，更泛化的“最佳拟合”模型在匹配两个数据集方面做得很好。为了实现这种泛化模型，我们需要为重要的超参数找到最佳值。但这在多维空间中工作时无法凭直觉完成。它需要迭代调查，其中参数被多次更改，结果被制表和评分。

在接下来的代码中，我们将使用*交叉验证*（简称 *cv*）来研究一系列 *k* 值。这是一种模型验证技术，用于评估统计分析的结果将如何泛化到新的、未知的数据集。它还有助于标记过拟合等问题。

交叉验证对训练集的不同部分进行重采样以创建测试集。为确保评估整个训练集，它会多次重复此采样。在迭代过程中，它会更改超参数（如 *k*）的值，并根据模型准确性对结果进行评分。当确定了最佳参数后，你将它们输入到 *k*-NN 分类器中，并对测试数据集进行最终评估，该数据集与 cv 过程保持分离（图 20-29）。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_776_0.png)

图 20-29：使用交叉验证构建预测模型（改编自 scikit-learn.org）

要在我们的企鹅数据集模型上使用交叉验证，在新单元格中输入以下内容，然后按 SHIFT-ENTER：

```python
# Run cross-validation on k:
import numpy as np
from sklearn.model_selection import cross_validate

cv_metrics = {'train_score_ave': [],
              'cv_score_ave': []}

num_neighbors = {'k': np.arange(1, 25)}
for k in num_neighbors['k']:
    ❶ knn = KNeighborsClassifier(n_neighbors=k, p=2)
    scores = cross_validate(knn, X_train, y_train, return_train_score=True)
    cv_metrics['cv_score_ave'].append(np.mean(scores['test_score']))
    cv_metrics['train_score_ave'].append(np.mean(scores['train_score']))

❷ cv_metrics_df = pd.DataFrame(cv_metrics)
cv_metrics_df.insert(loc=0, column='k', value=num_neighbors['k'])
cv_metrics_df.head(10)

best_k = cv_metrics_df.loc[cv_metrics_df['cv_score_ave'].idxmax()]
print(f"Best k for current training and testing set: {int(best_k['k'])}")
```

我们将使用 NumPy 来生成一系列 *k* 值进行评估，并对每次 cv 迭代的结果取平均值。`cross_validate()` 方法可在 scikit-learn 的 `model_selection` 模块中找到。

Python 字典非常适合存储测试结果等数据，并且可以轻松转换为 pandas DataFrame。导入后，创建一个名为 `cv_metrics` 的字典，其键用于存储每次迭代的平均训练集分数和交叉验证分数。这些字典键的初始值为空列表。

接下来，创建一个 `num_neighbors` 字典，包含一个键值对：`k` 和一个从 1 到 25 的一维 ndarray。这些代表你将要测试的 `k` 值范围。

遍历 `num_neighbors` 字典，并将当前的 `k` 值传递给 `KNeighborsClassifier` ❶。然后，调用 `cross_validate()` 方法，传入 `knn` 模型和训练数据，并将 `return_train_score` 参数设置为 `True`。通过将分数结果附加到 `cv_metrics` 字典中相应的键来结束每次循环。在此过程中，使用 NumPy 的 `mean()` 方法对每个数据点的分数取平均值。

在循环外部，将 `cv_metrics` 字典转换为 DataFrame ❷，然后将 `num_neighbors` 字典作为新列添加到 DataFrame 的最左侧。通过调用 DataFrame 的 `insert()` 方法并传入第一列位置（`loc=0`）、列名以及通过将 `k` 键传递给 `num_neighbors` 字典获得的值来完成此操作。最后，调用 `head(10)` 显示前 10 行。

与其滚动 DataFrame 寻找具有最佳分数的 `k` 值，不如让 pandas 使用 `idxmax()` 方法来查找它，该方法返回请求轴上最大值首次出现的索引。默认情况下，这是轴 0（行）。当你打印结果时，你应该会看到图 20-30 中的输出。

比较交叉验证分数和训练分数对于了解模型的过拟合和欠拟合情况很有帮助。然而，对于高维数据集，这个过程计算成本很高，并且选择最佳参数并不需要训练分数。

| k | 平均训练得分 | 平均交叉验证得分 |
|---|---|---|
| 0 | 1 | 1.000000 | 0.984 |
| 1 | 2 | 0.996990 | 0.988 |
| 2 | 3 | 0.998995 | 0.988 |
| 3 | 4 | 1.000000 | 0.996 |
| 4 | 5 | 1.000000 | 0.996 |
| 5 | 6 | 0.996990 | 0.996 |
| 6 | 7 | 0.997995 | 0.996 |
| 7 | 8 | 0.996990 | 0.996 |
| 8 | 9 | 0.997995 | 0.996 |
| 9 | 10 | 0.997995 | 0.996 |

当前训练集和测试集的最佳 k 值：4

图 20-30：cv_metrics DataFrame 的前 10 行以及最佳 k 值的交叉验证选择

要绘制交叉验证结果，请在新单元格中输入以下内容，然后按 SHIFT-ENTER：

```
# 绘制交叉验证结果：
sns.set_palette(['black', 'red', 'grey'])
df_melt = cv_metrics_df.melt('k', var_name='cols', value_name='vals')
sns.lineplot(x='k', y='vals', hue='cols', data=df_melt);
```

第一行重置了我们一直使用的 seaborn 调色板，以保持外观一致。下一行准备用于绘图的 DataFrame。在 seaborn 中，要绘制多个列对同一 y 轴的图，需要调用 pandas 的 `melt()` 方法。该方法返回一个新的 DataFrame，其形状被重塑为长表，每列对应一行。要了解宽格式和长格式数据，请参阅 https://seaborn.pydata.org/tutorial/data_structure.xhtml。

使用新的 `df_melt` DataFrame，你可以调用 seaborn 的 `lineplot()` 方法来获得图 20-31 中的图表。顶部的曲线代表平均训练得分。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_779_0.png)

图 20-31：平均训练得分和交叉验证得分随 k 值变化的比较

如果你预计会大量使用 pandas，可以考虑学习其绘图语法。例如，你可以用一行代码重新创建图 20-31：`cv_metrics_df.plot.line(x='k')`。这些图表的可定制性不如 seaborn 或 Matplotlib，但对于数据探索来说已经足够。要了解更多信息，请访问 https://pandas.pydata.org/docs/getting_started/intro_tutorials/04_plotting.xhtml。

欠拟合的模型训练和测试准确率都很低，而过拟合的模型训练准确率高但测试准确率低。在图 20-31 的左侧，当 *k* = 1 时，训练集是完全准确的，因为训练数据点只与自身进行比较。然而，交叉验证结果的准确率较低。这表明存在轻微的过拟合，这在 *k* 值较低时是预料之中的。

在图的右侧，当 *k* 大于 20 时，两条曲线的准确率都下降了。模型试图适应太多的数据点，从而变得欠拟合。

当 *k* = 4 时，交叉验证得分达到其最高平均准确率，两条曲线开始交汇并彼此平行。在这种情况下，*k* 值在 5 到 10 之间只会增加计算负担，而不会提高模型准确率。

如果你更改 `train_test_split()` 方法中的 `random_state` 或 `test_size` 参数并重新运行代码，你会看到最佳 *k* 值的选择有所变化。这是因为模型一开始的准确率就非常高，以至于细微的随机效应会产生很大的相对影响，而几乎没有绝对影响。

#### 使用 GridSearchCV 优化多个超参数

运行交叉验证可能需要时间，因此 scikit-learn 提供了一个名为 `GridSearchCV` 的便捷类。它接受一个参数名称和值的字典，对它们进行交叉验证，并报告结果。你可以在 https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.xhtml 找到文档。

在新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
from sklearn.model_selection import GridSearchCV

params = {'n_neighbors': np.arange(1, 20),
          'weights': ['uniform', 'distance'],
          'p': [1, 2]}

grid = GridSearchCV(estimator=knn,
                    param_grid=params,
                    scoring='accuracy',
                    verbose=1)
grid_results = grid.fit(X_train, y_train)
print(f"最佳参数值：{grid_results.best_params_}")
```

一个名为 `params` 的字典保存了超参数范围。在这个例子中，*k* (`n_neighbors`) 范围是一个 NumPy 数组，而 `weights` 和 `p` 参数使用列表。

`GridSearchCV` 类需要知道你使用的 DataFrame (`knn`)、参数字典的名称 (`params`)、评分标准 (`accuracy`) 以及你希望它报告的详细程度。通过传递 `verbose=1`，我们抑制了大部分无关的输出。

拟合模型后，你可以打印 `best_params_` 属性来查看结果（图 20-32）。

```
Fitting 5 folds for each of 76 candidates, totalling 380 fits
最佳参数值：{'n_neighbors': 4, 'p': 2, 'weights': 'uniform'}
```

图 20-32：运行 GridSearchCV 的结果

接下来，在新单元格中，将网格搜索确定的最佳参数传递给 `KNeighborsClassifier`，拟合模型，对测试数据集进行预测，并评估准确率。这对应于图 20-29 中所示的“重新训练模型”和“最终评估”步骤。

```
knn = KNeighborsClassifier(n_neighbors=4, p=2, weights='uniform')
knn.fit(X_train, y_train)
predictions=knn.predict(X_test)

accuracy = accuracy_score(y_test, predictions)
print(f"模型准确率 = {accuracy}")
```

你应该会得到图 20-33 所示的输出。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_781_0.png)

图 20-33：应用优化超参数后的模型准确率

你可能会注意到这个分数比我们最初使用 k=5 时得到的分数（图 20-27）要差。这是因为最初在*单个*训练-测试数据集上的运行相当于一次幸运的掷骰子。当前使用 k=4 构建的模型已经在*多个*数据集上进行了测试，并且在重复使用时，应该会产生与 k=5 相同的平均准确率（见图 20-31），但计算效率更高。

沿着这个思路，我们只使用了企鹅数据集的 75% 来训练模型。我们怎么知道 80% 不会产生更好的结果呢？要找出答案，你可以使用一个循环来运行 `train_test_split()` 方法的 `test_size` 和 `random_state` 参数的多种组合，并对每种组合进行建模。

需要测试许多参数和数据集组合，加上大量的内存使用，使得 *k*-NN 算法不适合非常大的数据集。除此之外，它有许多优点，包括易于使用、易于理解、训练速度快、用途广泛，并且对底层数据分布的假设无关。

#### 检验你的知识

- 6. 要对数据集进行概览，请调用：
    a. seaborn `relplot()` 方法
    b. pandas `radviz()` 方法
    c. seaborn `pairplot()` 方法
    d. seaborn `jointplot()` 方法

- 7. $k$-NN 算法适用于：
    a. 高维数据集中的分类
    b. 计算机内存有限的项目
    c. 噪声、低维数据集中的分类
    d. 以上所有

- 8. 在 $k$-NN 算法中使用非常低的 $k$ 值可能导致：
    a. 过长的运行时间
    b. 欠拟合模型
    c. 过拟合模型
    d. 泛化模型

- 9. 在机器学习中，超参数是：
    a. 由算法自动选择的参数
    b. 在算法顶层设置的参数
    c. 用于控制学习过程的可调参数
    d. 一个过于敏感的参数

- 10. 交叉验证用于：
    a. 根据独立测试集检查模型的准确性
    b. 从输入的超参数范围中找到最佳超参数
    c. 检查数据集中的重复样本
    d. 了解模型的欠拟合和过拟合情况

### 总结

帕尔默企鹅项目很好地概述了 pandas、seaborn 和 scikit-learn 的工作原理、它们如何协同工作以及你可以用它们完成什么。然而，到目前为止，你只是瞥见了这些包的庞大。为了扩展你的知识，我建议参考本章引言中引用的官方库文档以及以下书籍：*Python数据分析：利用Pandas、NumPy和IPython进行数据清洗*，第2版，作者韦斯·麦金尼（O’Reilly Media，2018），是pandas库创建者编写的不可或缺的指南。

*Python数据科学手册：数据处理必备工具*，作者杰克·范德普拉斯（O’Reilly Media，2016），是关于重要Python数据科学工具（包括pandas）的详尽参考。

*使用Scikit-Learn、Keras和TensorFlow进行机器学习实战：构建智能系统的概念、工具与技术*，第2版，作者奥雷利安·杰龙（O’Reilly Media，2019），为机器学习新手提供了实用指导。

尽管企鹅项目涵盖了很多内容，但它没有涉及科学家使用的最重要的一种结构化数据形式：时间序列数据。在下一章也是最后一章中，我们将探讨在程序和绘图中整合日期和时间的方法。

## 21 使用Python和Pandas管理日期和时间

在数学中，*时间序列*是按时间顺序索引的一系列数据点。它们是科学数据集中常见的组成部分，这些数据集中的观测是在一段时间内进行的。

虽然你我都能识别“11/11/1918”是一个日期，但计算机将这个值视为一个字符串。为了智能地处理日历日期以及小时、分钟、秒等，Python和pandas将它们视为特殊对象。这些对象“知道”公历、六十进制（以60为基数）时间系统、时区、夏令时、闰年等的运作机制。

原生Python通过其`datetime`模块支持时间序列，而pandas则倾向于使用日期数组，例如作为DataFrame的索引或列。除了内置的用于处理固定频率和不规则时间序列的工具和算法外，pandas也使用`datetime`模块。*固定频率*时间序列中的观测是按固定间隔（例如每天一次）记录的。否则，该时间序列被认为是*不规则*的。

我们将在这里介绍Python和pandas的方法，目标是向你介绍时间序列处理的基础知识，并使你能够熟练掌握这一主题。更多详情，你可以访问Python的datetime模块文档 https://docs.python.org/3/library/datetime.xhtml 和pandas工具文档 https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.xhtml。

### Python datetime模块

Python内置的datetime模块包括date、time和组合的datetime类型。通过将时间信息视为特定的数据类型，Python知道如何正确且高效地操作它。这包括处理时区、夏令时（DST）、闰年和不同的国际格式化方法。

在这个简短的介绍中，我们将探讨用时间戳标记时间序列数据（表示特定时间点）；用起始和结束时间戳界定的时间间隔；以及固定周期，例如一年。你也可以跟踪经过的时间，例如相对于实验开始的时间。我们还将探讨将datetime对象转换为字符串以及反向转换。

#### 获取当前日期和时间

datetime.now()方法根据你计算机的时钟返回当前日期和时间。在安装了NumPy、pandas和Matplotlib的环境中，启动Jupyter Qt控制台并输入以下内容（出于显而易见的原因，你会看到不同的日期）：

```
In [1]: from datetime import date, time, datetime

In [2]: now=datetime.now()

In [3]: now
Out[3]: datetime.datetime(2022, 10, 27, 17, 51, 26, 382489)

In [4]: type(now)
Out[4]: datetime.datetime
```

now()方法返回ISO 8601格式（年-月-日）的日期。ISO 8601是数字日期的全球标准格式。

`now`变量代表`datetime`数据类型。其他用于存储日期和时间信息的类型如表21-1所示。

**表21-1：** Python `datetime`模块中的数据类型

| 数据类型 | 描述 |
| :--- | :--- |
| `date` | 公历日期，格式为年、月、日 |
| `datetime` | 组合的`date`和`time`类型 |
| `time` | 二十四小时制（军用时间）的小时、分钟、秒和微秒 |
| `timedelta` | 两个`datetime`对象之间的差值，以天、秒和微秒为单位 |
| `tzinfo` | 时区信息 |

要访问`now`对象或任何其他时间戳中的`date`和`time`数据，请使用其`datetime`属性，通过点表示法调用：

```
In [5]: now.day
Out[5]: 27

In [6]: now.hour
Out[6]: 17

In [7]: now.minute
Out[7]: 51

In [8]: now.microsecond
Out[8]: 382489
```

要提取`date`和`time`*对象*，请调用同名的`datetime`方法：

```
In [9]: now.date()
Out[9]: datetime.date(2022, 10, 27)

In [10]: now.time()
Out[10]: datetime.time(17, 51, 26, 382489)
```

#### 分配时间戳和计算时间差

要将时间戳分配给变量，请以年-月-日-小时-分钟-秒-微秒的格式将日期和时间传递给`datetime()`：

```
In [11]: ts = datetime(1976, 7, 4, 0, 0, 1, 1)
```

要将其视为字符串，请将变量传递给Python内置的`str()`函数：

```
In [12]: str(ts)
Out[12]: '1976-07-04 00:00:01.000001'
```

如果你对时间数据不感兴趣，只需将日期传递给`datetime()`：

```
In [13]: ts = datetime(1976, 7, 4)

In [14]: str(ts)
Out[14]: '1976-07-04 00:00:00'
```

`timedelta`对象表示一个*持续时间*，或两个日期或时间之间的差值。减去两个`datetime`对象会得到经过的时间。为了演示，让我们计算Python创建者吉多·范罗苏姆在2022年10月28日的年龄：

```
In [15]: delta = datetime(2022, 10, 28) - datetime(1956, 1, 31)

In [16]: delta
Out[16]: datetime.timedelta(days=24377)

In [17]: age = delta.days / 365.2425

In [18]: int(age)
Out[18]: 66
```

如果你同时包含日期和时间信息，`timedelta`对象将显示天、秒和微秒，这是内部存储的唯一单位：

```
In [19]: dt1 = datetime(2022, 10, 28, 10, 36, 59, 3)

In [20]: dt2 = datetime(1956, 1, 31, 0, 0, 0, 0)

In [21]: delta = dt1 - dt2

In [22]: delta
Out[22]: datetime.timedelta(days=24377, seconds=38219, microseconds=3)
```

`timedelta`对象支持算术运算，如加法、减法、乘法、除法、取模等。要查看支持的完整操作列表，请访问 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Timedelta.xhtml。

#### 格式化日期和时间

正如你所看到的，datetime输出对人类不太友好。使用`str()`函数将其转换为字符串有所帮助，但使用`datetime.strftime()`方法可以实现更多功能。

`strftime()`方法使用C编程语言（ISO C89）兼容的规范，或称为*指令*，前面带有%符号。一些最有用的指令列在表21-2中。

**表21-2：** 选定的日期时间格式规范

| 指令 | 描述 | 示例 |
| :--- | :--- | :--- |
| %a | 星期几的缩写名称 | Sun, So, Mon, Mo, Sat, Sa |
| %A | 星期几的全名 | Sunday, Sonntag |
| %d | 两位数的日期 | 01, 02, . . ., 05 |
| %b | 月份的缩写名称 | Jan, Feb, Dec, Dez |
| %B | 月份的全名 | February, Februar |
| %m | 两位数的月份 | 01, 02, . . ., 31 |
| %y | 两位数的年份 | 00, 01, . . ., 99 |
| %Y | 带世纪的年份，十进制数字 | 0001, . . . 2022, . . . 9999 |
| %H | 二十四小时制的小时 | 01, 02, . . ., 23 |
| %I | 十二小时制的小时 | 01, 02, . . ., 12 |
| %p | AM或PM | AM, am, PM, pm |
| %M | 两位数的分钟 | 01, 02, . . ., 59 |
| %S | 两位数的秒（60, 61用于闰秒） | 01, 02, . . ., 59 |
| %f | 微秒，十进制数字（补零六位） | 000000, 000001, . . ., 999999 |
| %w | 整数星期几，0代表星期日 | 0, 1, . . ., 6 |
| %W | 年中的周数（星期一 = 一周的第一天；第一个星期一之前的天数为第0周） | 00, 01, . . . 53 |
| %U | 年中的周数（星期日 = 一周的第一天；第一个星期日之前的天数为第0周） | 00, 01, . . . 53 |
| %Z | 时区名称（空表示naive对象） | (empty), UTC, GMT |
| %c | 适合区域设置的日期和时间表示 | Wed Mar 30 09:14:12 2022 |
| %x | 适合区域设置的日期表示 | 07/31/1984, 31.07.1984 |
| %X | 适合区域设置的时间表示 | 13:30:15 |
| %F | %Y-%m-%d格式的快捷方式 | 2022-03-30 |
| %D | %m/%d/%y格式的快捷方式 | 03/30/22 |

粗体 = 区域特定的日期格式

在控制台中，输入以下内容以查看一些示例格式：

```
In [23]: now = datetime.now()

In [24]: now.strftime('%m/%d/%y %H:%M')
Out[24]: '10/30/22 09:14'

In [25]: now.strftime('%x')
Out[25]: '10/30/22'

In [26]: now.strftime('%A, %B %d, %Y')
```

#### 将字符串转换为日期和时间

有时，你可能需要从文件中导入日期和时间信息，而不是自己创建。如果输入数据是字符串格式，你需要将字符串转换为日期。这基本上与我们在上一节执行的操作相反，你可以使用 `dateutil.parser.parse()` 方法或 `datetime.strptime()` 方法来完成。第三方 `dateutil` 日期工具包扩展了 `datetime` 模块，并随 pandas 一起自动安装。

对于常见的 `datetime` 格式，使用 `parse()` 方法更为方便。在控制台中，输入以下内容：

```
In [28]: from dateutil.parser import parse
```

`parse()` 方法可以处理大多数日期表示形式。如果你像在美国那样先输入月份再输入日期，它将在 `datetime` 对象中遵循此约定：

```
In [29]: parse('Oct 31, 2022, 11:59 PM')
Out[29]: datetime.datetime(2022, 10, 31, 23, 59)
```

对于日期在月份之前的地区，请将 `dayfirst` 参数设置为 `True`：

```
In [30]: parse('2/10/2022', dayfirst=True)
Out[30]: datetime.datetime(2022, 10, 2, 0, 0)
```

让我们看一个实际例子。假设你按日期记录了在追踪相机中捕获的动物类型。你已将数据加载为列表，并希望将字符串格式的日期替换为 `datetime` 对象：

```
In [31]: data = ['2022/10/31', 'bobcat',
            '2022/11/1', 'fox',
            '2022/11/2', ['bobcat', 'opposum']]

In [32]: data_dt = data.copy()
In [33]: for i, date in enumerate(data):
    ...:     if i % 2 == 0:
    ...:         data_dt[i] = parse(date)

In [34]: data_dt
Out[34]:
[datetime.datetime(2022, 10, 31, 0, 0),
'bobcat',
datetime.datetime(2022, 11, 1, 0, 0),
'fox',
datetime.datetime(2022, 11, 2, 0, 0),
['bobcat', 'opposum']]
```

在这个例子中，我们创建了初始数据列表的副本 (`data_dt`)，然后使用内置的 `enumerate()` 函数遍历 `data` 列表，以获取列表中的项及其索引。如果索引是偶数（对应于日期的位置），我们就解析 `data_dt` 列表中该位置的日期。现在我们有了原始数据以及一个日期为 `datetime` 对象的版本。

虽然 `parse()` 对于常见的、已知的日期格式很有用，但它无法处理所有情况。对于边缘情况，你需要使用 `datetime` 模块的 `strptime()` 方法，并传递正确的格式规范。例如，假设你的实验室助理输入了一堆用下划线分隔日期组件的日期：

```
In [35]: date = '2022_10_31'
```

`parse()` 方法无法识别此格式，并会引发错误 (`ParserError: Unknown string format: 2022_10_31`)。要处理这种非标准格式，请使用 `strptime()` 并参考表 21-2 中的指令。确保将下划线放在相同的相对位置：

```
In [36]: datetime.strptime(date, '%Y_%m_%d')
Out[36]: datetime.datetime(2022, 10, 31, 0, 0)
```

与 `parse()` 一样，你可以使用 `strptime()` 转换一系列日期。这里有一个使用列表推导式代替 `for` 循环的示例：

```
In [37]: dates = ('8/11/84', '9/11/84', '10/11/84')

In [38]: dates_dt = [datetime.strptime(date, '%m/%d/%y') for date in dates]

In [39]: dates_dt
Out[39]:
[datetime.datetime(1984, 8, 11, 0, 0),
 datetime.datetime(1984, 9, 11, 0, 0),
 datetime.datetime(1984, 10, 11, 0, 0)]
```

有关 `dateutil` 包的更多信息，请访问 https://pypi.org/project/python-dateutil。

#### 使用 datetime 对象绘图

绘制日期可能会很混乱，因为较长的日期标签容易重叠。此外，标准绘图默认值在显示刻度时没有考虑适当的时间间隔。要查看使用 Matplotlib 的示例，请在控制台中输入以下内容：

```
In [40]: import datetime as dt
   ...: import numpy as np
   ...: import matplotlib.pyplot as plt

In [41]: dates = [dt.date(2022, 1, 31),
   ...:          dt.date(2022, 2, 28),
   ...:          dt.date(2022, 3, 31),
   ...:          dt.date(2022, 4, 30)]

In [42]: obs = [5, 12, 25, 42]

In [43]: plt.plot(dates, obs);
```

这将产生图 21-1 中难以阅读的结果。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_793_0.png)

图 21-1：x 轴上重叠的日期标签

要在绘图时处理日期，你必须通过导入 `matplotlib.dates` 模块来告知 Matplotlib 它正在处理 `datetime` 对象。这个专门的模块建立在 `datetime` 和第三方 `dateutil` 模块之上。在其复杂的绘图功能中，它帮助你使用 `locator` 方法定义时间尺度，这些方法可以识别和理解你使用的日期类型，例如月份和年份。

让我们使用 `matplotlib.dates` 重新构建之前的绘图。在输入第 In [48] 行的代码时，请记住使用 CTRL-ENTER 以防止过早执行：

```
In [44]: import matplotlib.dates as mdates

In [45]: months = mdates.MonthLocator()

In [46]: days = mdates.DayLocator()

In [47]: date_fmt = mdates.DateFormatter('%Y-%m')

In [48]: fig, ax = plt.subplots()
    ...: plt.plot(dates, obs)
    ...: ax.xaxis.set_major_locator(months)
    ...: ax.xaxis.set_major_formatter(date_fmt)
    ...: ax.xaxis.set_minor_locator(days)
```

这将产生图 21-2 中的结果。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_794_0.png)

图 21-2：格式正确的日期绘图

日期标签现在可读了，如果你的视力足够好，你将能够数出每个月每天的正确刻度数。定位器函数也适用于其他单位，如小时、分钟、秒和工作日。要了解更多信息，请访问模块文档 https://matplotlib.org/stable/api/dates_api.xhtml。

#### 创建朴素与感知对象

Python `datetime` 对象可以根据是否包含时区信息分为 *朴素* 或 *感知*。朴素对象不包含时区信息，无法相对于其他 `datetime` 对象定位自身。感知对象具有时区和夏令时等元数据信息，代表一个特定且明确的时间点，可以相对于其他感知对象进行定位。

要生成感知对象，`datetime` 和 `time` 对象有一个可选的时区属性 `tzinfo`，用于捕获关于与 *协调世界时* (UTC) 的偏移量、时区名称以及夏令时是否生效的信息。

UTC 是格林威治标准时间 (GMT) 的继承者，是世界校准时钟和时间的主要时间标准。精度通常在毫秒级，但使用卫星信号时可以达到亚微秒级精度。UTC 不随季节变化，也不受夏令时影响。通过使用 UTC，你可以自信地分享你的工作，并消除对繁琐的时区和类似修正的需要。

虽然 `tzinfo` 属性可以保存详细的、特定国家的时区信息，但 `datetime` 模块的 `timezone` 类只能表示与 UTC 有固定偏移的简单时区，例如 UTC 本身或北美 EST 和 EDT 时区。

要访问更详细的时区信息，你可以使用第三方 `pytz` 库 (https://pypi.org/project/pytz/)，pandas 对其进行了封装。要创建一个感知时间戳，请导入 `pytz` 并将 `pytz` 库的时区名称传递给 `datetime` 方法。你可以使用 `common_timezones` 属性找到这些名称，这里显示的是列表中的最后 10 项：

```
In [49]: import pytz

In [50]: pytz.common_timezones[-10:]
Out[50]:
['Pacific/Wake',
 'Pacific/Wallis',
 'US/Alaska',
 'US/Arizona',
 'US/Central',
 'US/Eastern',
 'US/Hawaii',
 'US/Mountain',
 'US/Pacific',
 'UTC']
```

首先，让我们在 UTC 中创建一个 *感知* 时间戳：

```
In [51]: aware = datetime(2022, 11, 2, 21, 15, 19, 426910, pytz.UTC)

In [52]: aware
Out[52]: datetime.datetime(2022, 11, 2, 21, 15, 19, 426910, tzinfo=<UTC>)
```

请注意，`aware` 时间戳具有时区元数据 (`tzinfo=<UTC>`)。

要将现有的无时区感知时间戳转换为有时区感知的时间戳，请在 `pytz` 时区对象上调用 `localize()` 方法，并将 `datetime` 对象作为参数传递给该方法，如下所示：

```
In [53]: unaware = datetime(2022, 11, 3, 0, 0, 0)

In [54]: aware = pytz.timezone('Europe/London').localize(unaware)

In [55]: aware
Out[55]: datetime.datetime(2022, 11, 3, 0, 0, tzinfo=<DstTzInfo 'Europe/London' GMT0:00:00 STD>)
```

要将时间从一个时区转换到另一个时区，可以使用 `astimezone()` 方法：

```
In [56]: here = datetime(2022, 11, 3, 14, 51, 3,
                     tzinfo=pytz.timezone('US/Central'))

In [57]: there = here.astimezone(pytz.timezone('Europe/London'))
In [58]: there
Out[58]: datetime.datetime(2022, 11, 3, 20, 42, 3, tzinfo=<DstTzInfo 'Europe/London' GMT0:00:00 STD>)
```

`pytz` 库在进行转换时会考虑你所在地区的特殊性，例如夏令时。

> **注意**

由于许多 `datetime` 方法将无时区感知的 `datetime` 对象视为本地时间，因此最好使用有时区感知的 datetime 对象来表示 UTC 时间。因此，推荐的创建表示当前 UTC 时间对象的方法是调用 `datetime.now(timezone.utc)`。

#### 检验你的知识

1. 哪个日期是按照全球标准数字日期格式书写的？
   a. 23-2-2021
   b. 2021-2-23
   c. 2-23-2021
   d. 23/2/21

2. 哪些方法可以将日期的字符串表示形式转换为 datetime 对象？
   a. strftime()
   b. str()
   c. strptime()
   d. parse()

3. 哪个指令可以生成 '03/30/2022 21:09' 这种格式？
   a. '%m/%d/%y %H:%M'
   b. '%M/%D/%Y %H:%m'
   c. '%m/%d/%Y %H:%M'
   d. '%m/%d/%y %H:%M'

4. 全球时间标准是什么？
   a. pytz
   b. US/Eastern
   c. UTC
   d. GMT

5. 哪个方法可以让你将无时区感知的 datetime 对象转换到新的时区？
   a. mdates()
   b. parse()
   c. timedelta()
   d. localize()

### pandas 的时间序列和日期功能

正如你可能预料的那样，pandas 具有处理时间序列的强大功能。此功能基于 NumPy 的 `datetime64` 和 `timedelta64` 数据类型，具有纳秒级的分辨率。此外，许多其他 Python 库的功能已被整合进来，并且开发了新的功能。使用 pandas，你可以加载时间序列；将数据转换为正确的 datetime 格式；生成 datetime 范围；索引、合并和重采样固定频率和不规则频率的数据；等等。

pandas 库使用四种通用的时间相关概念。它们是日期时间、时间差、时间跨度和日期偏移量（表 21-3）。除了日期偏移量外，每个时间概念都有一个用于单个观测值的标量类，以及一个用作索引结构的关联数组类。

表 21-3：pandas 中的时间相关概念

| 概念 | 标量类 | 数组类 | 数据类型 | 创建方法 |
| :--- | :--- | :--- | :--- | :--- |
| 日期时间 | Timestamp | DatetimeIndex | datetime64[ns] datetime64[ns, tz] | to_datetime 或 date_range |
| 时间差 | Timedelta | TimedeltaIndex | timedelta64[ns] | to_timedelta 或 timedelta_range |
| 时间跨度 | Period | PeriodIndex | period[freq] | Period 或 period_range |
| 日期偏移量 | DateOffset | None | None | Dateoffset |

日期时间表示一个特定的日期和时间，并支持时区。它类似于 Python 标准库中的 `datetime.datetime`。时间差是一个绝对的时间持续量，类似于标准库中的 `datetime.timedelta`。时间跨度是由一个时间点及其关联频率（每日、每月等）定义的时期。日期偏移量表示一个遵循日历算术的相对时间持续量。

在接下来的章节中，我们将探讨这些不同的概念以及用于创建它们的方法。更多详细信息，你可以访问官方文档：https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.xhtml。

#### 解析时间序列信息

要创建一个表示特定事件时间的时间戳，请使用 `Timestamp` 类：

```
In [59]: import pandas as pd
In [60]: ts = pd.Timestamp('2021, 2, 23 00:00:00')

In [61]: ts
Out[61]: Timestamp('2021-02-23 00:00:00')
```

同样，要创建一个 `DatetimeIndex` 对象，请使用 `DatetimeIndex` 类：

```
In [62]: dti = pd.DatetimeIndex(['2022-03-31 14:39:00',
                             '2022-04-01 00:00:00'])

In [63]: dti
Out[63]: DatetimeIndex(['2022-03-31 14:39:00', '2022-04-01 00:00:00'],
              dtype='datetime64[ns]', freq=None)
```

对于现有数据，pandas 的 `to_datetime()` 方法可以将标量、类数组、类字典以及 pandas Series 或 DataFrame 对象转换为 pandas 的 `datetime64[ns]` 对象。这使你可以轻松地从各种来源和格式解析时间序列信息。

为了说明我在说什么，请在控制台中输入以下内容：

```
In [64]: import numpy as np
   ...: from datetime import datetime
   ...: import pandas as pd

In [65]: dti = pd.to_datetime(["2/23/2021",
   ...:                      np.datetime64("2021-02-23"),
   ...:                      datetime(2022, 2, 23)])

In [66]: dti
Out[66]: DatetimeIndex(['2021-02-23', '2021-02-23', '2022-02-23'],
              dtype='datetime64[ns]', freq=None)
```

在这个例子中，我们向 `to_datetime()` 方法传递了一个包含三种不同格式日期的列表。这些格式包括一个字符串、一个 NumPy `datetime64` 对象和一个 Python `datetime` 对象。该方法返回了一个 pandas `DatetimeIndex` 对象，它将日期统一存储为 ISO 8601 格式（年-月-日）的 `datetime64[ns]` 对象。

该方法也可以处理时间：

```
In [67]: dates = ['2022-3-31 14:39:00',
    ...:            '2022-4-1 00:00:00',
    ...:            '2022-4-2 00:00:20',
    ...:            '']

In [68]: dti = pd.to_datetime(dates)

In [69]: dti
Out[69]:
DatetimeIndex(['2022-03-31 14:39:00', '2022-04-01 00:00:00',
               '2022-04-02 00:00:20', 'NaT'],
              dtype='datetime64[ns]', freq=None)
```

在这个例子中，我们传递了一个包含日期和时间的列表，它们都被正确地转换了。注意我们在列表末尾包含了一个空项（''）。`to_datetime()` 方法将此条目转换为 `NaT`（Not a Time）值，这是 pandas `NaN`（Not a Number）值的时间戳等价物，你在上一章已经学过。

`to_datetime()` 方法也适用于 pandas DataFrame。让我们看一个例子，假设你记录了（在 Microsoft Excel 中）一台追踪相机拍摄到动物图像的日期和时间。你已经将电子表格导出为 `.csv` 文件，现在想使用 pandas 加载并解析它。

要创建 `.csv` 文件，请在文本编辑器（如 Notepad 或 TextEdit）中输入以下内容，然后将其保存为 `camera_1.csv`：

```
Date,Obs
3/30/22 11:43 PM,deer
3/31/22 1:05 AM,fox
4/1/22 2:54 AM,cougar
```

回到控制台，输入以下内容将文件读取为 DataFrame（请替换为你 `.csv` 文件的路径）：

```
In [70]: csv_df = pd.read_csv('C:/Users/hanna/camera_1.csv')
```

```
In [71]: csv_df
Out[71]:
          Date    Obs
0  3/30/22 11:43 PM  deer
1   3/31/22 1:05 AM   fox
2   4/1/22 2:54 AM cougar
```

要将 Date 列转换为 ISO 8601 格式，请输入以下内容：

```
In [72]: csv_df['Date'] = pd.to_datetime(csv_df['Date'])
```

```
In [73]: csv_df
Out[73]:
                 Date    Obs
0  2022-03-30 23:43:00  deer
1  2022-03-31 01:05:00   fox
2  2022-04-01 02:54:00 cougar
```

这些 datetime 是在美国东部时区记录的，但该信息并未编码。要使 datetime 具有时区感知性，首先进行以下导入：

```
In [74]: import pytz
```

接下来，将一个变量赋值给一个 pytz tzfile 对象，然后将该变量传递给 `localize()` 方法：

```
In [75]: my_tz = pytz.timezone('US/Eastern')
In [76]: csv_df['Date'] = csv_df['Date'].dt.tz_localize(my_tz)
```

你可以在一行中完成所有这些操作，但使用 `my_tz` 变量使代码更具可读性，并且更不容易换行。要检查结果，请打印 Date 列：

```
In [77]: print(csv_df['Date'])
0 2022-03-30 23:43:00-04:00
1 2022-03-31 01:05:00-04:00
2 2022-04-01 02:54:00-04:00
Name: Date, dtype: datetime64[ns, US/Eastern]
```

尽管在 UTC 中工作是个好主意，但拥有*有意义的*时间数据也很重要。例如，你可能想研究这些动物在*本地*时间何时出没，因此你会想要保留美国东部时间记录的时间。在这种情况下，你需要基于 `Date` 列创建一个新的“UTC感知”列，以便两全其美。因为 `Date` 列现在已知其时区，你必须使用 `tz_convert()` 而不是 `tz_localize()`：

```
In [78]: csv_df['Date_UTC'] = csv_df['Date'].dt.tz_convert(pytz.utc)
```

打印列以验证转换：

```
In [79]: print(csv_df[['Date', 'Date_UTC']])
         Date                Date_UTC
0 2022-03-30 23:43:00-04:00 2022-03-31 03:43:00+00:00
1 2022-03-31 01:05:00-04:00 2022-03-31 05:05:00+00:00
2 2022-04-01 02:54:00-04:00 2022-04-01 06:54:00+00:00
```

> **注意**

要从日期时间中移除时区信息使其变为“naive”，请向 `tz_convert()` 方法传递 `None`，如下所示：`csv_df['Date'] = csv_df['Date'].dt.tz_convert(None)`。

最后，如果你查看之前打印的 `csv_df` DataFrame，你会看到索引值范围从 0 到 2。这是默认设置，但没有理由不能使用 `datetime` 值作为索引。事实上，`datetime` 索引在绘图等操作时可能很有帮助。因此，让我们将 `Date_UTC` 列设置为 DataFrame 的索引。在控制台中，输入以下内容：

```
In [80]: csv_df = csv_df.set_index('Date_UTC')
Out[80]:
                          Date  Obs
Date_UTC
2022-03-31 03:43:00+00:00 2022-03-31 03:43:00  deer
2022-03-31 05:05:00+00:00 2022-03-31 05:05:00   fox
2022-04-01 06:54:00+00:00 2022-04-01 06:54:00 cougar
```

要了解更多关于 `to_datetime()` 方法的信息，请访问 [https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.xhtml](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.xhtml)。你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_localize.xhtml 和 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_convert.xhtml 分别找到 `dt.tz_localize()` 和 `dt.tz_convert()` 的文档。

#### 创建日期范围

具有*固定*频率的时间序列在科学领域经常出现，其应用范围广泛，从信号处理中的波形采样、心理学中的目标行为观察、经济学中的股市波动记录，到交通工程中的交通流量记录。毫不奇怪，pandas 附带了许多标准化的频率以及生成、重采样和推断这些频率的工具。

pandas 的 `date_range()` 方法返回一个具有固定频率的 `DatetimeIndex` 对象。要生成一个由天组成的索引，请为其传递一个开始和结束日期，如下所示：

```
In [81]: day_index = pd.date_range(start='2/23/21', end='3/1/21')

In [82]: day_index
Out[82]:
DatetimeIndex(['2021-02-23', '2021-02-24', '2021-02-25', '2021-02-26',
               '2021-02-27', '2021-02-28', '2021-03-01'],
              dtype='datetime64[ns]', freq='D')
```

你也可以只传递开始日期或结束日期，以及要生成的周期数（例如天数）。在下面的示例中，我们从某个观察的时间戳开始，并请求六个周期：

```
In [83]: day_index = pd.date_range(start='2/23/21 12:59:59', periods=6)

In [84]: day_index
Out[84]:
DatetimeIndex(['2021-02-23 12:59:59', '2021-02-24 12:59:59',
               '2021-02-25 12:59:59', '2021-02-26 12:59:59',
               '2021-02-27 12:59:59', '2021-02-28 12:59:59'],
              dtype='datetime64[ns]', freq='D')
```

请注意，这六个日期时间代表从 12:59:59 开始的天。通常，你希望天从午夜开始，因此，pandas 提供了一个方便的 `normalize` 参数来进行此调整：

```
In [85]: day_index_normal = pd.date_range(start='2/23/21 12:59:59',
                periods=6,
                normalize=True)

In [86]: day_index_normal
Out[86]:
DatetimeIndex(['2021-02-23', '2021-02-24', '2021-02-25', '2021-02-26',
               '2021-02-27', '2021-02-28'],
              dtype='datetime64[ns]', freq='D')
```

在将它们规范化为天之后，输出的 datetime64 对象不再包含时间部分。
默认情况下，`date_range()` 方法假设你想要每日频率。然而，也提供了其他频率，其中许多是为商业应用设计的（例如，商业月结束、商业年结束等）。
表 21-4 列出了一些与科学更相关的时间序列频率。有关完整列表，包括金融频率，请参阅 https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.xhtml 中的“DateOffset 对象”。

表 21-4：有用的时间序列频率

| 频率字符串 | 偏移类型 | 描述 |
| :--- | :--- | :--- |
| N | 纳秒 | 按纳秒 |
| U | 微秒 | 按微秒 |
| L 或 ms | 毫秒 | 按毫秒 |
| S | 秒 | 按秒 |
| T 或 min | 分钟 | 按分钟 |
| H | 小时 | 按小时 |
| D | 天 | 按日历日 |
| W-MON, W-TUE, . . . | 周 | 按周，可选锚定在一周的某一天 |
| MS | 月初 | 按月的第一个日历日 |
| M | 月末 | 按月的最后一个日历日 |
| Q | 季度 | 按季度 |
| AS-JAN, AS-FEB, ... | 年初 | 按年，锚定在给定月份的第一个日历日 |
| A-JAN, A-FEB, ... | 年末 | 按年，锚定在给定月份的最后一个日历日 |

要指定偏移类型，请将表 21-4 中的频率字符串别名作为 `freq` 参数传递。你也可以使用 `tz` 参数指定时区。以下是如何创建一个引用 UTC 的小时频率：

```
In [87]: hour_index = pd.date_range(start='2/23/21',
   ...:                     periods=6,
   ...:                     freq='H',
   ...:                     tz='UTC')

In [88]: hour_index
Out[88]: 
DatetimeIndex(['2021-02-23 00:00:00+00:00', '2021-02-23 01:00:00+00:00',
               '2021-02-23 02:00:00+00:00', '2021-02-23 03:00:00+00:00',
               '2021-02-23 04:00:00+00:00', '2021-02-23 05:00:00+00:00'],
              dtype='datetime64[ns, UTC]', freq='H')
```

对于现有时间序列，你可以使用 `freq` 属性检索其频率，如下所示：

```
In [89]: hour_index.freq
Out[89]: <Hour>
```

表 21-4 中显示的频率代表*基础*频率。可以将这些视为替代频率（如每两小时）的构建块。要创建这个新频率，只需在 `freq` 参数中的 `H` 前放置整数 2，如下所示：

```
In [90]: bi_hour_index = pd.date_range(start='2/23/21', periods=6, freq='2H')

In [91]: bi_hour_index
Out[91]: 
DatetimeIndex(['2021-02-23 00:00:00', '2021-02-23 02:00:00',
               '2021-02-23 04:00:00', '2021-02-23 06:00:00',
               '2021-02-23 08:00:00', '2021-02-23 10:00:00'],
              dtype='datetime64[ns]', freq='2H')
```

你也可以通过传递像 '2H30min' 这样的频率字符串来组合偏移，如下所示：

```
In [92]: pd.date_range(start='2/23/21', periods=6, freq='2H30min')
Out[92]:
DatetimeIndex(['2021-02-23 00:00:00', '2021-02-23 02:30:00',
               '2021-02-23 05:00:00', '2021-02-23 07:30:00',
               '2021-02-23 10:00:00', '2021-02-23 12:30:00'],
              dtype='datetime64[ns]', freq='150T')
```

#### 创建周期

时间戳将数据与时间点关联起来。然而，有时数据在某个*时间段*（如一个月）内保持不变，你希望将数据与该时间段关联起来。

在 pandas 中，像天、月、年等规则的时间间隔由 `Period` 对象表示。使用 `period_range()` 方法，可以将 `Period` 对象收集到一个序列中以形成 `PeriodIndex`。你可以使用表 21-4 中的频率别名通过 `freq` 关键字指定周期的时间跨度。

假设你想跟踪 2022 年 9 月的每日观察。首先，使用 `period_range()` 方法创建一个频率为天的时间跨度：

```
In [93]: p_index = pd.period_range(start='2022-9-1',
                                end='2022-9-30',
                                freq='D')
```

接下来，创建一个 pandas 系列，并使用 NumPy 的 `random.randn()` 方法动态生成一些假数据。请注意，数据点的数量必须等于索引中的天数：

```
In [94]: ts = pd.Series(np.random.randn(30), index=p_index)

In [95]: ts
Out[95]:
2022-09-01    0.412853
2022-09-02    0.350678
2022-09-03    0.086216
```

你现在拥有一个按天组织的九月时间序列。
要按其自身频率移动一个周期，只需加减一个整数。以下是一个使用年度时间跨度的示例：

```python
In [96]: year_index = pd.period_range(2001, 2006, freq='A-DEC')

In [97]: year_index
Out[97]: PeriodIndex(['2001', '2002', '2003', '2004', '2005', '2006'],
              dtype='period[A-DEC]')

In [98]: year_index + 10
Out[98]: PeriodIndex(['2011', '2012', '2013', '2014', '2015', '2016'],
              dtype='period[A-DEC]')
```

使用频率 'A-DEC' 意味着每年代表从1月1日到12月31日。加10将周期向前移动了10年。你只能在具有*相同*频率的 Period 对象之间执行此类算术运算。
以下是一个创建月度周期的示例：

```python
In [99]: month_index = pd.period_range('2022-01-01', '2022-12-31', freq='M')

In [100]: month_index
Out[100]:
PeriodIndex(['2022-01', '2022-02', '2022-03', '2022-04', '2022-05', '2022-06',
            '2022-07', '2022-08', '2022-09', '2022-10', '2022-11', '2022-12'],
           dtype='period[M]')
```

使用 `asfreq()` 方法，你可以将现有周期转换为另一种频率。以下示例中，我们将 `month_index` 变量的周期转换为小时，并锚定在每个月的第一个小时：

```python
In [101]: hour_index = month_index.asfreq('H', how='start')

In [102]: hour_index
Out[102]:
PeriodIndex(['2022-01-01 00:00', '2022-02-01 00:00', '2022-03-01 00:00',
            '2022-04-01 00:00', '2022-05-01 00:00', '2022-06-01 00:00',
            '2022-07-01 00:00', '2022-08-01 00:00', '2022-09-01 00:00',
            '2022-10-01 00:00', '2022-11-01 00:00', '2022-12-01 00:00'],
           dtype='period[H]')
```

要了解更多关于 pandas Period 类和 asfreq() 方法的信息，请分别访问 https://pandas.pydata.org/docs/reference/api/pandas.Period.xhtml 和 https://pandas.pydata.org/docs/reference/api/pandas.Period.asfreq.xhtml。

#### 创建时间增量

`timedelta_range()` 方法创建 TimedeltaIndex 对象。它的行为类似于 `date_range()` 和 `period_range()`：

```python
In [103]: pd.timedelta_range(start='1 day', periods=5)
Out[103]: TimedeltaIndex(['1 days', '2 days', '3 days', '4 days', '5 days'],
              dtype='timedelta64[ns]', freq='D')
```

在电视剧《迷失》中，一个角色必须每108分钟输入一个代码并按下按钮，以避免某种未知的灾难。使用 `timedelta_range()` 方法和一个频率参数，他可以围绕这个要求安排他的一天。假设他上次按下按钮是在午夜，他将无法获得多少不间断的睡眠：

```python
In [104]: pd.timedelta_range(start="1 day", end="2 day", freq="108min")
Out[104]:
TimedeltaIndex(['1 days 00:00:00', '1 days 01:48:00', '1 days 03:36:00',
               '1 days 05:24:00', '1 days 07:12:00', '1 days 09:00:00',
               '1 days 10:48:00', '1 days 12:36:00', '1 days 14:24:00',
               '1 days 16:12:00', '1 days 18:00:00', '1 days 19:48:00',
               '1 days 21:36:00', '1 days 23:24:00'],
              dtype='timedelta64[ns]', freq='108T')
```

#### 使用偏移量移动日期

除了处理频率外，你还可以导入偏移量并使用它们来移动 Timestamp 和 DatetimeIndex 对象。以下示例中，我们导入 Day 类并用它来移动一个著名的日期：

```python
In [105]: from pandas.tseries.offsets import Day

In [106]: apollo_11_moon_landing = pd.to_datetime('1969, 7, 20')

In [107]: apollo_11_splashdown = apollo_11_moon_landing + 4 * Day()
In [108]: print(f"{apollo_11_splashdown.month}/{apollo_11_splashdown.day}")
7/24
```

你也可以导入 `DateOffset` 类，然后将时间跨度作为参数传递给它：

```python
In [109]: from pandas.tseries.offsets import DateOffset

In [110]: ts = pd.Timestamp('2021-02-23 09:10:11')

In [111]: ts + DateOffset(months=4)
Out[111]: Timestamp('2021-06-23 09:10:11')
```

`DateOffset` 对象的一个优点是它们会考虑夏令时转换。你只需从 `pandas.tseries.offsets` 导入适当的类即可。以下示例展示了在美国中部时区春季夏令时转换期间移动一小时：

```python
In [112]: from pandas.tseries.offsets import Hour

In [113]: pre_dst_date = pd.Timestamp('2022-03-13 1:00:00', tz='US/Central')

In [114]: pre_dst_date
Out[114]: Timestamp('2022-03-13 01:00:00-0600', tz='US/Central')

In [115]: post_dst_date = pre_dst_date + Hour()

In [116]: post_dst_date
Out[116]: Timestamp('2022-03-13 03:00:00-0500', tz='US/Central')
```

请注意，最终的日期时间（03:00:00）比开始的日期时间（01:00:00）晚了*两个小时*，即使你只移动了*一个小时*。这是由于跨越了夏令时转换。

沿着这个思路，即使两个时间序列处于不同时区，你也可以将它们组合起来。结果将以 UTC 表示，因为 pandas 会自动跟踪每个时间序列的等效 UTC 时间戳。

要查看可用偏移量的完整列表，请访问 [https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.tseries.offsets.DateOffset.xhtml](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.tseries.offsets.DateOffset.xhtml)。

#### 时间序列的索引和切片

处理时间序列数据时，通常使用时间分量作为序列或 DataFrame 的索引，以便可以针对时间元素执行操作。这里，我们创建一个序列，其索引代表时间序列，数据是整数0到9：

```python
In [117]: ts = pd.Series(range(10), index=pd.date_range('2022',
                  freq='D',
                  periods=10))

In [118]: ts
Out[118]:
2022-01-01 0
2022-01-02 1
2022-01-03 2
2022-01-04 3
2022-01-05 4
2022-01-06 5
2022-01-07 6
2022-01-08 7
2022-01-09 8
2022-01-10 9
Freq: D, dtype: int64
```

即使索引现在是日期，你也可以像使用整数索引一样对序列进行切片和切块。例如，要选择每隔一行，请输入以下内容：

```python
In [119]: ts[::2]
Out[119]:
2022-01-01 0
2022-01-03 2
2022-01-05 4
2022-01-07 6
2022-01-09 8
Freq: 2D, dtype: int64
```

要选择与1月5日相关的数据，请使用该日期对序列进行索引：

```python
In [120]: ts['2022-01-05']
Out[120]: 4
```

方便的是，你不需要以与输入相同的格式输入日期。任何可解释为日期的字符串都可以：

```python
In [121]: ts['1/5/2022']
Out[121]: 4

In [122]: ts['January 5, 2022']
Out[122]: 4
```

重复的日期将产生一个序列切片，显示与该日期相关的所有值。同样，你将看到 DataFrame 中所有使用相同日期索引的行，语法为：`dataframe.loc['datetime_index']`。

此外，如果你有一个包含多年的时间序列，你可以基于年份进行索引，并检索包含该年份的所有索引和数据。这也适用于其他时间跨度，例如月份。

切片的工作方式相同。你可以使用时间序列中未明确包含的时间戳，例如 2021-12-31：

```python
In [123]: ts['2021-12-31':'2022-1-2']
Out[123]:
2022-01-01 0
2022-01-02 1
Freq: D, dtype: int64
```

在这种情况下，我们从2021年12月31日开始索引，这早于时间序列中的日期。

> 注意
请记住，pandas 基于 NumPy，因此切片创建的是视图而不是副本。你在视图上执行的任何操作都会更改源序列或 DataFrame。

如果你希望日期时间分量是数据而不是索引，请在创建序列时省略索引参数：

```python
In [124]: pd.Series(pd.date_range('2022', freq='D', periods=3))
Out[124]:
0 2022-01-01
1 2022-01-02
2 2022-01-03
dtype: datetime64[ns]
```

结果是一个具有整数索引的 pandas 序列，日期被视为数据。

#### 时间序列的重采样

将时间序列的频率转换为不同频率的过程称为*重采样*。这可能涉及*降采样*，即你将数据聚合到较低的频率，可能是为了减少内存需求或查看数据中的趋势；*升采样*，即你移动到较高的频率，可能是为了允许两个具有不同分辨率的数据集之间进行数学运算；或者简单的重采样，即你保持相同的频率但更改锚点，例如从年初（AS-JAN）更改为年末（A-JAN）。

在 pandas 中，重采样是通过使用点表示法在 pandas 对象上调用 `resample()` 方法来完成的。其一些常用参数列于表 21-5 中。要查看完整列表，请访问 *https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.resample.xhtml*。序列和数据框对象使用相同的参数。

表 21-5：pandas resample() 方法的有用参数

| 参数 | 描述 |
| :--- | :--- |
| freq | DateOffset 或 Timedelta 对象，或字符串，指示重采样频率（例如 'D'、'Q'、'10min'）。 |
| axis | 要重采样的轴（0 或 'index'，1 或 'columns'）。默认为 0。 |
| closed | 降采样时，指示哪个区间端点是包含的，'right' 或 'left'。默认值取决于 freq 类型。 |
| label | 降采样时，使用哪个箱边来标记结果，'right' 或 'left'。默认值取决于 freq 类型。 |

##### 参数描述

| 参数 | 描述 |
| :--- | :--- |
| convention | 仅适用于 PeriodIndex，控制在将频率从低频转换为高频时，是使用频率的开始还是结束。默认为 'start'。 |
| kind | 传入 'timestamp' 可将结果索引转换为 DateTimeIndex，或传入 'period' 可将其转换为 PeriodIndex。默认情况下，保留输入的表示形式。 |
| on | 对于 DataFrame，指定用于重采样而非索引的列。该列必须是类日期时间格式。 |

##### 上采样

上采样是指重采样到*更短*的时间跨度，例如从每日到每小时。这会创建包含 NaN 值的区间，必须进行填充；例如，使用前向填充和后向填充方法 `ffill()` 和 `bfill()`。这个两步过程可以通过链接调用重采样和填充方法来完成。

为了说明，让我们创建一个包含年度值的示例数据集，并将其扩展为季度值。这可能是必要的，例如，当生产目标每年都在提高，但必须根据季度生产来跟踪进度时。在控制台中，输入以下内容：

```
In [125]: import pandas as pd

In [126]: dti = pd.period_range('2021-02-23', freq='Y', periods=3)

In [127]: df = pd.DataFrame({'value': [10, 20, 30]}, index=dti)

In [128]: df.resample('Q').ffill()
```

导入 pandas 后，建立一个名为 `dti` 的年度 PeriodIndex。接下来，创建 DataFrame 并传入一个包含列表形式值的字典。然后，将 `index` 参数设置为 `dti` 对象。调用 `resample()` 方法并传入 `Q`（代表季度），然后链接调用 `ffill()` 方法。

此代码的结果在图 21-3 中分解显示，从左到右依次显示了原始 DataFrame、重采样结果和填充结果。原始年度值以粗体显示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_814_0.png)

`resample()` 方法构建新的季度索引，并用 NaN 值填充新行。调用 `ffill()` 会“向前”填充空行。这里的意思是，“每年第一季度（Q1）的值用于该年的所有季度。”

后向填充则相反，它假设每个新年（Q1）开始时的值应应用于前一年的季度，*不包括*前一年的第一个季度：

```
In [129]: df.resample('Q').bfill()
```

此代码的执行由图 21-4 描述。同样，原始年度值以粗体显示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_815_0.png)

图 21-4：使用 resample() 后跟 bfill() 将具有年度范围的 DataFrame 重采样为季度范围

在这种情况下，与第一季度相关的值被“后向填充”到前三个季度。但是，必须小心，因为可能会出现“剩余”的 NaN。你可以在图 21-4 右侧 DataFrame 的 value 列末尾看到这些。最后三个值保持不变，因为没有 2024Q1 数据可用于设置值。

为了填充缺失数据，让我们假设值每个季度持续增加 10，并使用链接在末尾的 `fillna()` 方法重新运行代码。传入 40 以填充剩余的空洞：

```
In [130]: df.resample('Q').bfill().fillna(40)
Out[130]:
          value
2021Q1    10.0
2021Q2    20.0
2021Q3    20.0
2021Q4    20.0
2022Q1    20.0
2022Q2    30.0
2022Q3    30.0
2022Q4    30.0
2023Q1    30.0
2023Q2    40.0
2023Q3    40.0
2023Q4    40.0
```

`bfill()` 和 `ffill()` 都是 `fillna()` 方法的同义词。你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.fillna.xhtml 阅读更多关于它的信息。

##### 下采样

下采样是指从较高频率重采样到较低频率，例如从分钟到小时。因为必须将多个样本合并为一个，所以 `resample()` 方法通常链接到一个用于*聚合*数据的方法（见表 21-6）。

表 21-6：pandas 中有用的聚合方法

| 方法 | 描述 |
| :--- | :--- |
| `count()` | 返回非空值的数量 |
| `max()` | 返回最大值 |
| `mean()` | 返回值的算术平均值 |
| `median()` | 返回值的中位数 |
| `min()` | 返回最小值 |
| `std()` | 返回值的标准差 |
| `sum()` | 返回值的总和 |
| `var()` | 返回值的方差 |

为了练习下采样，让我们使用来自 *The Atlantic* 的 "The COVID Tracking Project" 的真实数据集。该数据集包含从 2020 年 3 月 3 日到 2021 年 3 月 7 日的 COVID-19 统计数据。

为了减小数据集的大小，我们将只下载德克萨斯州的数据。导航到 https://covidtracking.com/data/download/，向下滚动，然后点击 **Texas** 的链接。为方便起见，我建议将此文件移动到你启动 Jupyter Qt 控制台的同一文件夹中；这样在加载数据时就不需要文件路径了。

首先，将数据加载为 pandas DataFrame。输入文件有许多我们不需要的数据列，因此我们只选择 `date` 和 `deathIncrease` 列。后一列是当天的 COVID 相关死亡人数。

```
In [131]: df = pd.read_csv("texas-history.csv",
       ...:                usecols=['date','deathIncrease'])

In [132]: df.head()
Out[132]:
         date  deathIncrease
0  2021-03-07             84
1  2021-03-06            233
2  2021-03-05            256
3  2021-03-04            315
4  2021-03-03            297
```

通过调用 DataFrame 的 `head()` 方法（默认返回前五行）来密切关注数据的变化是很好的。在这里，我们看到日期是按*降序*排列的，但我们通常按*升序*使用和绘制日期时间数据。因此，调用 pandas 的 `sort_values()` 方法，传入列名，并将 `ascending` 参数设置为 `True`：

```
In [133]: df = df.sort_values('date', ascending=True)

In [134]: df.head()
Out[134]:
         date  deathIncrease
369  2020-03-03              0
368  2020-03-04              0
367  2020-03-05              0
366  2020-03-06              0
365  2020-03-07              0
```

接下来，日期看起来像日期，但它们真的是吗？检查 DataFrame 的 `dtypes` 属性以确认：

```
In [135]: df.dtypes
Out[135]:
date              object
deathIncrease      int64
dtype: object
```

它们不是。这很重要，因为 `resample()` 方法仅适用于具有类日期时间索引的对象，例如 `DatetimeIndex`、`PeriodIndex` 或 `TimedeltaIndex`。我们需要更改它们的类型并将其设置为 DataFrame 的索引，替换当前的整数值。我们还将删除 `date` 列，因为不再需要它：

```
In [136]: df = df.set_index(pd.DatetimeIndex(df['date'])).drop('date',
         ...:                                       axis=1)
In [137]: df.head()
Out[137]:
            deathIncrease
date
2020-03-03             0
2020-03-04             0
2020-03-05             0
2020-03-06             0
2020-03-07             0
```

此时，我们已经整理了数据，使我们的 DataFrame 使用了一个日期按升序排列的 `DatetimeIndex`。让我们通过使用 pandas 绘图快速绘制图表来看看它的样子，这对于数据探索来说既快速又简单：

```
In [138]: df.plot();
```

这将返回图 21-5 所示的图表。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_819_0.png)

图 21-5：2020 年 3 月 3 日至 2021 年 3 月 7 日期间德克萨斯州 COVID-19 相关的每日死亡人数

图 21-5 中真正引人注目的是 2020 年 8 月初附近的数值峰值。由于这显然是一个*最大值*，你可以轻松地使用 `max()` 和 `idxmax()` 方法分别检索该值及其日期索引：

```
In [139]: print(df.max(), df.idxmax())
deathIncrease 675
dtype: int64 deathIncrease 2020-07-27
dtype: datetime64[ns]
```

这很可能是一个异常值，特别是考虑到 CDC 在此日期仅记录了 239 人死亡，这与相邻数据更为一致（参见 https://covid.cdc.gov/covid-data-tracker/#trends_dailydeaths/）。让我们继续使用 CDC 的值。要更改 DataFrame，请应用 `.loc` 索引器，传入日期（索引）和列名，如下所示：

```
In [140]: df.loc['2020-7-27', 'deathIncrease'] = 239
```

在 [141]: df.plot();

尖峰现在消失了，图表看起来更合理了，如图 21-6 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_820_0.png)

图 21-6：移除异常尖峰后的德克萨斯州 COVID-19 相关每日死亡人数

另一个值得注意的是曲线的“锯齿”特性，这是由死亡人数的周期性振荡引起的。这些振荡频率很高，疾病是否以这种方式发展值得怀疑。

为了调查这一异常现象，创建一个新的 DataFrame，其中包含星期几的列：

```
In [142]: df_weekdays = df.copy()
In [143]: df_weekdays['weekdays'] = df.index.day_name()
```

现在，使用 pandas 的 iloc[] 索引打印出多周的数据：

```
In [144]: print(df_weekdays.iloc[90:115])
```

| date | deathIncrease | weekdays |
|---|---|---|
| 2020-06-01 | 6 | Monday |
| 2020-06-02 | 20 | Tuesday |
| 2020-06-03 | 36 | Wednesday |
| 2020-06-04 | 33 | Thursday |
| 2020-06-05 | 21 | Friday |
| 2020-06-06 | 31 | Saturday |
| 2020-06-07 | 11 | Sunday |
| 2020-06-08 | 0 | Monday |
| 2020-06-09 | 23 | Tuesday |
| 2020-06-10 | 32 | Wednesday |
| 2020-06-11 | 35 | Thursday |
| 2020-06-12 | 19 | Friday |
| 2020-06-13 | 18 | Saturday |
| 2020-06-14 | 19 | Sunday |
| 2020-06-15 | 7 | Monday |
| 2020-06-16 | 46 | Tuesday |
| 2020-06-17 | 33 | Wednesday |
| 2020-06-18 | 43 | Thursday |
| 2020-06-19 | 35 | Friday |
| 2020-06-20 | 25 | Saturday |
| 2020-06-21 | 17 | Sunday |
| 2020-06-22 | 10 | Monday |
| 2020-06-23 | 28 | Tuesday |
| 2020-06-24 | 29 | Wednesday |
| 2020-06-25 | 47 | Thursday |

正如我在灰色中突出显示的那样，报告的最低死亡人数始终出现在星期一，星期日的结果似乎也受到了抑制。这表明周末存在报告问题，有一天的时滞。你可以在 https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7363007/ 阅读更多关于这种报告现象的信息。

> 注意

如果你在疫情期间使用社交媒体，你可能注意到人们根据图 21-5 这样的图表质疑 COVID 数据的真实性。这是一个很好的例子，说明通过简单地应用数据科学，你可以轻松解开谜团并迅速平息阴谋论。

由于振荡每周发生一次，从每日降采样到每周应该会合并低报告和高报告，并使曲线平滑。输入以下内容来测试假设：

```
In [145]: df.resample('W').sum().plot();
```

这将生成图 21-7 中的图表。高频振荡消失了。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_822_0.png)

图 21-7：2020 年 3 月 3 日至 2021 年 3 月 7 日期间德克萨斯州 COVID-19 相关每周死亡人数

现在，让我们降采样到月度周期：

```
In [146]: df.resample('m').sum().plot();
```

这将生成图 21-8 中更平滑的图表。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_823_0.png)

图 21-8：2020 年 3 月 3 日至 2021 年 3 月 7 日期间德克萨斯州 COVID-19 相关每月死亡人数

请注意，你也可以降采样到自定义周期，例如 '4D'，表示每四天。

##### 在重采样时更改起始日期

到目前为止，我们在聚合区间时使用了*默认*原点（起始日期），但这可能导致不想要的结果。这里有一个例子：

```
In [147]: raw_dict = {'2022-02-23 09:00:00': 100,
    ...:             '2022-02-23 10:00:00': 200,
    ...:             '2022-02-23 11:00:00': 100,
    ...:             '2022-02-23 12:00:00': 300}

In [148]: ts = pd.Series(raw_dict)

In [149]: ts.index = pd.to_datetime(ts.index)

In [150]: ts.resample('2H').sum()
Out[150]:
2022-02-23 08:00:00 100
2022-02-23 10:00:00 300
2022-02-23 12:00:00 300
Freq: 2H, dtype: int64
```

尽管第一个数据点是在*上午 9 点*记录的，但重采样后的总和却*从*上午 8 点*开始*。这是因为聚合区间的默认值为 0，导致两小时（'2H'）频率的时间戳为 00:00:00、...、08:00:00、10:00:00 等，跳过了 09:00:00。

为了强制输出范围从 09:00:00 开始，请将方法的 `origin` 参数传递为 `'start'`。现在它应该使用时间序列的实际起始时间：

```
In [151]: ts.resample('2H', origin='start').sum()
Out[151]:
2022-02-23 09:00:00 300
2022-02-23 11:00:00 400
Freq: 2H, dtype: int64
```

聚合从上午 9 点开始，符合预期。

##### 使用插值对不规则时间序列进行重采样

科学观测本质上通常是不规则的。毕竟，角马不会按照固定的时间表出现在水坑里。幸运的是，无论时间序列是不规则的还是固定频率的，重采样都以相同的方式工作。

与上采样一样，*正则化*时间序列将生成带有空值的新时间戳。之前，我们使用后向填充和前向填充来填充这些空白值。在下一个示例中，我们将使用 pandas 的 `interpolate()` 方法。

让我们首先生成一个以秒为分辨率的不规则间隔日期时间列表：

```
In [152]: raw = ['2021-02-23 09:46:48',
     ...:         '2021-02-23 09:46:51',
     ...:         '2021-02-23 09:46:53',
     ...:         '2021-02-23 09:46:55',
     ...:         '2021-02-23 09:47:00']
```

接下来，用一行代码创建一个 pandas series 对象，其中索引是转换为 DatetimeIndex 的日期时间字符串：

```
In [153]: ts = pd.Series(np.arange(5), index=pd.to_datetime(raw))

In [154]: ts
Out[154]:
2021-02-23 09:46:48 0
2021-02-23 09:46:51 1
2021-02-23 09:46:53 2
2021-02-23 09:46:55 3
2021-02-23 09:47:00 4
dtype: int32
```

现在，以相同的分辨率（'s'）重采样此时间序列，并使用 'linear' 作为 method 参数调用 interpolate()：

```
In [155]: ts_regular = ts.resample('s').interpolate(method='linear')

In [156]: ts_regular
Out[156]:
2021-02-23 09:46:48 0.000000
2021-02-23 09:46:49 0.333333
2021-02-23 09:46:50 0.666667
2021-02-23 09:46:51 1.000000
2021-02-23 09:46:52 1.500000
2021-02-23 09:46:53 2.000000
2021-02-23 09:46:54 2.500000
2021-02-23 09:46:55 3.000000
2021-02-23 09:46:56 3.200000
2021-02-23 09:46:57 3.400000
2021-02-23 09:46:58 3.600000
2021-02-23 09:46:59 3.800000
2021-02-23 09:47:00 4.000000
Freq: S, dtype: float64
```

你现在有了每秒的时间戳，并且在原始数据点之间插值了新值。method 参数还有其他选项，包括 nearest、pad、zero、spline 等。你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.interpolate.xhtml 阅读它们。

##### 重采样和分析不规则时间序列：一个二进制示例

让我们看一个处理不规则时间序列的实际示例。想象一下，你将一个传感器连接到制冷装置的压缩机上，以查看它在一天中开启（1）和关闭（0）的频率。

要构建这个玩具数据集，请在控制台中输入以下内容：

```
In [157]: import pandas as pd

In [158]: raw_dict = {'2021-2-23, 06:00:00': 0,
    ...:             '2021-2-23, 08:05:09': 1,
    ...:             '2021-2-23, 08:49:13': 0,
    ...:             '2021-2-23, 11:23:21': 1,
    ...:             '2021-2-23, 11:28:14': 0}

In [159]: ts = pd.Series(raw_dict)

In [160]: ts.index = pd.to_datetime(ts.index)

In [161]: ts.plot();
```

这将生成图 21-9 中的图表。请注意，它没有反映数据的二进制（0 或 1）特性。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_826_0.png)

图 21-9：压缩机开关数据的不规则时间序列图

在其原始、不规则的形式下，数据难以可视化和处理。例如，如果你尝试检查上午 11 点压缩机的状态，你会得到一个错误：

```
In [162]: ts['2021-02-23 11:00:00']
KeyError --snip--
```

问题在于 series 索引不会即时插值。我们需要首先将数据重采样到“工作分辨率”，在本例中为秒：

```
In [163]: ts_secs = ts.resample('s').ffill()

In [164]: ts_secs
Out[164]:
2021-02-23 06:00:00 0
2021-02-23 06:00:01 0
2021-02-23 06:00:02 0
2021-02-23 06:00:03 0
2021-02-23 06:00:04 0
..
2021-02-23 11:28:10 1
2021-02-23 11:28:11 1
2021-02-23 11:28:12 1
2021-02-23 11:28:13 1
2021-02-23 11:28:14 0
Freq: S, Length: 19695, dtype: int64

In [165]: ts_secs.plot();
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_827_0.png)

现在图表反映了数据的二进制“开关”特性，你可以提取上午 11 点的状态：

要确定压缩机在给定时间段内关闭和开启的秒数，可以对序列调用 `value_counts()` 方法：

```
In [167]: ts_secs.value_counts()
Out[167]:
0 16758
1 2937
dtype: int64
```

要确定压缩机开启时间占一天的比例，只需将 `value_counts()` 输出中索引为 1 的值除以一天的秒数：

```
In [168]: num_secs_per_day = 60 * 60 * 24

In [169]: print(f"On = {ts_secs.value_counts()[1] / num_secs_per_day}")
On = 0.033993055555555554
```

压缩机仅运行了当天的百分之三。这说明保温效果相当好！

#### 滑动窗口函数

pandas 库提供了使用*滑动窗口*或指数衰减权重来转换时间序列的函数。这些函数可以平滑原始数据点，使长期趋势更加明显。

*移动平均*是一种常用的时间序列技术，用于平滑噪声和空缺，并揭示潜在的数据趋势。著名的例子是用于分析股市数据的 50 日和 200 日移动平均线。

要计算移动平均，需要使用指定长度的“窗口”对 DataFrame 列中的行进行平均。窗口从最早的日期开始，每次向下滑动一个时间单位，然后重复此过程。以下是三天移动平均的示例，平均值以粗体显示：

| 日期 | 值 | | |
|---|---|---|---|
| 2020-06-01 | 6 | | |
| 2020-06-02 | 20 | | |
| 2020-06-03 | 36 | | --> (6 + 20 + 36)/3 = **20.67** |
| 2020-06-04 | 33 | --> (20 + 36 + 33)/3 = **29.67** | |
| 2020-06-05 | 21 | --> (36 + 33 + 21)/3 = **30.0** | |

为了对第 650 页“降采样”一节中的 COVID 数据制作“月度”30 天移动平均，我们首先将其重新导入为名为 `df_roll` 的新 DataFrame，并替换异常值。（如果数据仍在内存中，可以使用 `df_roll = df.copy()` 代替接下来的五行）：

```
In [170]: df_roll = pd.read_csv("texas-history.csv",
     ...:                 usecols = ['date','deathIncrease'])

In [171]: df_roll = df_roll.sort_values('date', ascending=True)

In [172]: df_roll = df_roll.set_index(pd.DatetimeIndex(df_roll['date']))

In [173]: df_roll = df_roll.drop('date', axis=1)

In [174]: df_roll.loc['2020-7-27', 'deathIncrease'] = 239
```

接下来，为此 DataFrame 创建一个 `30_day_ma` 列，并通过调用 `deathIncrease` 列的 `rolling()` 方法（传入 30）并附加 `mean()` 方法来计算值。最后调用 `plot()`：

```
In [175]: df_roll['30_day_ma'] = df_roll.deathIncrease.rolling(30).mean()

In [176]: df_roll.plot();
```

如图 21-11 所示，移动平均曲线比月度重采样（图 21-8）产生的曲线更平滑，但仍保留了一些周期性波动。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_830_0.png)

图 21-11：德克萨斯州 COVID 相关死亡人数及 30 天移动平均曲线

默认情况下，平均值发布在窗口的*末尾*，这使得平均曲线相对于每日数据看起来有偏移。要发布在窗口的*中心*，请向 `rolling()` 方法的 `center` 参数传递 `True`：

```
In [177]: df_roll['30_day_ma'] = df_roll.deathIncrease.rolling(30,
            center=True).mean()

In [178]: df_roll.plot();
```

现在，平均曲线中的峰值和谷值与原始数据更好地对齐，如图 21-12 所示。

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_831_0.png)

图 21-12：德克萨斯州 COVID 相关死亡人数及 30 天移动平均曲线（发布在窗口区间中心）

你可以使用 `rolling()` 调用表 21-6 中的其他聚合方法。这里，我们在相同的 30 天滑动窗口上调用标准差方法，并将新列与其他列一起显示（图 21-13）：

```
In [179]: df_roll['30_std'] = df_roll.deathIncrease.rolling(30,
                  center=True).std()
In [180]: df_roll.plot();
```

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_832_0.png)

图 21-13：德克萨斯州 COVID 相关每日死亡人数的 30 天滑动窗口标准差和移动平均

除了固定大小窗口的滚动平均外，pandas 还提供了使用扩展窗口（`expanding()`）、二元移动窗口（`corr()`）、指数加权函数（`ewm()`）和用户定义移动窗口函数（`apply()`）的方法。你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/frame.xhtml 了解 DataFrame 的相关方法，在 https://pandas.pydata.org/pandas-docs/stable/reference/series.xhtml 了解 Series 的相关方法。

#### 检验你的知识

6. 与 pandas `Timestamp` 类关联的索引结构是什么？

- a. datetime64
- b. datetime64[ns]
- c. TimedeltaIndex
- d. DatetimeIndex

7. 将 '2021-2-23 00:00:00' 转换为 pandas Timestamp。

8. 将上一个时间戳本地化到 Europe/Warsaw 时区。

9. 为 2021 年 5 月 1 日的每个小时创建一个 PeriodIndex。

10. 以下哪些是降采样的例子？
    - a. 分钟到秒
    - b. 分钟到小时
    - c. 年到周
    - d. 天到月

### 总结

时间序列代表了以时间为索引的数据。原生 Python 和 pandas 都提供了特殊的“时间感知”数据类型和工具。这些工具让你能够轻松处理六十进制运算、时区转换、夏令时、闰年、日期时间绘图等问题。通过操作时间序列的能力，你可以深入了解数据并解决原本难以解决的问题。

好了，*科学家的 Python工具*这本书就到这里。本书有一个简单的目标：让你作为一名科学家能够快速上手并使用 Python。

如果你已经读完了这本书，你已经学会了如何使用 Anaconda 发行版设置计算机以进行科学计算，使用 conda 环境和专用项目文件夹组织项目，并熟悉了 Jupyter Qt 控制台、Spyder、Jupyter Notebook 和 JupyterLab 等编码工具。如果你是 Python 新手，你现在应该已经掌握了这门语言的基础知识。你了解了许多重要的科学和可视化包，并且应该对如何在它们之间进行选择有了一些想法。最后，你已经获得了一些关键库（如 NumPy、Matplotlib、pandas、seaborn 和 scikit-learn）的实践经验。

展望未来，提升编程知识和技能的绝对最佳方式是*做项目*，无论是为了报酬还是为了娱乐。项目让你能够将庞大的 Python 宇宙缩减为可管理的块，迫使你将全部注意力集中在选定的一组任务上，并增强你的信心。它们会引出你从未意识到的问题，而寻找答案将帮助你进一步提升自己的教育水平。前进吧！

# 附录

## “检验你的知识”挑战的答案

![](img/e92e1e0ed0fce5fb2f880d790d8e9b32_835_0.png)

### 第 7 章

1. 错误
2. c
3. c

```
4.
In [22]: (42**0.5)**4
Out[22]: 1764.0000000000002
```

```
5.
In [1]: 42 **= 2
File "C:\Users\hanna\Local\Temp/ipykernel_24188/3589881457.py", line 1
    42 **= 2
    ^
SyntaxError: cannot assign to literal
```

6. a

```
7.
In [1]: import math
In [2]: round(math.pi, 5)
Out[2]: 3.14159
```

8.

```
In [1]: type((1, 2, 3))
Out[1]: tuple
```

9. 错误

10. 字符串

11. a

12.

```
print ("""
    ^-------^
    | >   < |
    |   v   |
    \       /
     \-----/
    Hooty Hoot!
    """)
```

13.

```
In [35]: secs = 1824
In [36]: minutes, seconds = ((int(secs / 60)), (int(secs % 60)))
In [37]: print(f'{secs} seconds = {minutes} minutes, {seconds} seconds')
1824 seconds = 30 minutes, 24 seconds
```

14. b（据说是英语中最长的连续辅音串）

15. d

16. c

17.

```
In [1]: from string import punctuation
In [2]: punc = punctuation.replace('-','')
In [3]: caesar_said = 'Tee-hee, Brutus.'
In [4]: hyph_only = caesar_said.translate(str.maketrans('', '',punc))
In [5]: hyph_only
Out[5]: 'Tee-hee Brutus'
```

18.

```
In [1]: 'impractical python projects'.title()
Out[1]: 'Impractical Python Projects'
```

### 第8章

1.  a, b, d
2.  b
3.  c
4.  更改其名称

```
In [1]: x = 42
In [2]: del x
```

6.  False

```
In [1]: print(input("Enter your first name: ")[::-1])

Enter your first name: Lee
eeL
```

```
In [1]: john == 'Harry'
Traceback (most recent call last):

File "<ipython-input-112-97bd679db026>", line 1, in <module>
    john == 'Harry'

NameError: name 'john' is not defined
```

```
In [1]: a = 'Alice'

In [2]: b = 42

In [3]: c = a / b
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp/ipykernel_24188/2258966649.py",
line 1, in <module>
    c = a / b

TypeError: unsupported operand type(s) for /: 'int' and 'str'
```

10. a

### 第9章

1.  IndexError: tuple index out of range

2.  '!'

3.

```
In [1]: tup = ('Rust', 'R', 'Go', 'Julia'), ('Python')
In [2]: tup[1][1]
Out[2]: 'y'
```

4.  a, b, c

5.

```
In [1]: field_trip = 'pith helmet',
   ...:             'rock hammer',
   ...:             'hand lens',
   ...:             'hiking boots',
   ...:             'sunglasses'
In [2]: field_trip
Out[2]: ('pith helmet', 'rock hammer', 'hand lens', 'hiking boots',
'sunglasses')
In [3]: field_trip = field_trip[1:]
In [4]: field_trip
Out[4]: ('rock hammer', 'hand lens', 'hiking boots', 'sunglasses')
```

6.

```
In [1]: patroni = []
In [2]: patroni.extend(['tiger', 'shark', 'weasel'])
In [3]: patroni
Out[3]: ['tiger', 'shark', 'weasel']
```

7.

```
In [1]: patroni.clear()
In [2]: patroni
Out[2]: []
```

8.  c

9.  c

10. c

11. 集合会移除数据集中的重复值；每个唯一的值只会出现一次。

12. c

13. True

14. c

15. a

16. b

17.

```
In [1]: jokes = {"Did you hear about the kidnapping?":
    ...:             "He slept for 4 hours!",
    ...:             "You shot your dog? Was he mad?":
    ...:             "He wasn't too happy about it!"}

In [2]: jokes["Did you hear about the kidnapping?"]
Out[2]: 'He slept for 4 hours!'
```

18. c

### 第10章

1.  四个空格
2.  False

3.

```
In [1]: while True:
    ...:     print('Heeelllllpppppp!!!!')
```

4.  a, b

5.

```
print('English to Pig Latin Translator')

VOWELS = 'aeiouy'

while True:
    word = input("Enter a word else enter '0' to stop: ")
    if word == '0':
        break
    if word[0] in VOWELS:
        pig_latin = word + 'way'
    else:
        pig_latin = word[1:] + word[0] + 'ay'
    print(f'\n{pig_latin}')
```

6.

```
In [1]: while True:
    ...:     name = input('Enter your username: ')
    ...:     if name != 'Alice':
    ...:         continue
    ...:     while True:
    ...:         pwd = input('Enter your password: ')
    ...:         if pwd == 'Star Lord':
    ...:             break
    ...:         else:
    ...:     print('That password is incorrect')
    ...:     break
```

7.

```
In [1]: count = 0

In [2]: while count < 5:
    ...:     print('Python')
    ...:     count += 1
Python
Python
Python
Python
Python
```

8.

```
In [1]: print([i for i in range(1, 10) if i % 2 == 0])
[2, 4, 6, 8]
```

9.

```
In [1]: for i in range(10, -1, -1):
    ...:     print(i)
    ...:
10
9
8
7
6
5
4
3
2
1
0
```

10.

```
In [1]: words = ['age', 'moody', 'knock', 'adder', 'project', 'stoop',
'blubber']

In [2]: for word in words:
    ...:     middle = int(len(word) / 2)
    ...:     print(word[middle])

g
o
o
d
j
o
b
```

11.

```
import random

answer = random.randint(1, 100)
guess = int(input('Guess a number between 1 and 100: '))
attempts = 1

while guess != answer:
    if guess > answer:
        print('You guessed too high.')
    else:
        print('You guessed too low.')
    guess = int(input('Guess again: '))
    attempts += 1

print('\nYou got it!')
print(f'It only took you {attempts} tries.')
```

12.

```
import random

fortunes = ['Dogogone it, people LIKE you!',
            'You will learn a new coding skill today.',
            'You are a quick learner!',
            'Your wisdom makes you superior to others.']

misfortunes = ['Your eyes are like pools. Cesspools.',
               'Your ears are like flowers. Cauliflowers.',
               'Your breath would kill a thousand camels.',
               'Run up an alley and holler fish!']

print("""
0 - Quit
1 - A fortune cookie
2 - A misfortune cookie
""")

while True:
    choice = input('Choose a number from the menu: ')
    if choice.isdigit():
        choice = int(choice)
        if choice == 0:
            print('Thanks for playing!')
            break
        if choice == 1:
            print(random.choice(fortunes))
        elif choice == 2:
            print(random.choice(misfortunes))
    else:
        print('Choose from the menu options.')
```

### 第11章

1.  c

2.  c

3.  b

4.

```
In [1]: def vowel_voider():
    ...:     name = input("Enter your last name: ")
    ...:     new_name = ''
    ...:     vowels = 'aeiouy'
    ...:     for char in name:
    ...:         if char not in vowels:
    ...:             new_name += char
    ...:         else:
    ...:             continue
    ...:     return new_name
```

5.

```
In [1]: def calc_momentum(*, mass, velocity):
    ...:     return mass * velocity

In [2]: calc_momentum(mass=10, velocity=50)
Out[2]: 500
```

6.  c

7.

```
In [1]: from random import uniform

In [2]: samples = [round(uniform(0, 50), 1) for x in range(10)]
In [3]: samples
Out[3]: [42.7, 37.8, 30.2, 35.0, 0.4, 35.1, 22.4, 9.8, 23.4, 30.0]
```

8.

```
In [1]: nums = [3, 10, 16, 25, 88, 75]
In [2]: filtered = filter(lambda x: x % 5 == 0, nums)
In [3]: print(list(filtered))
[10, 25, 75]
```

9.  False。在末尾调用 `main()` 可以授予其访问权限。

10. c

11.

```
In [1]: G = 0.0000000000667
In [2]: def calc_force_gravity(mass1, mass2, radius):
    ...:     global G
    ...:     f = (G * mass1 * mass2) / radius**2
    ...:     return f
```

> **注意**

你也可以使用 `G = 6.67e-11`。

12.

```
In [1]: import math

In [2]: dir(math)
```

13. b
14. d

15.

```
In [1]: x = 25

In [2]: def use_x(x):
    ...:     print(x**2)

In [3]: use_x(x)
625

In [4]: def use_x():
    ...:     global x
    ...:     print(x**2)

In [5]: use_x()
625
```

### 第12章

1.  c
2.  d
3.  False
4.  c
5.  对象
6.  e

7.

```
In [1]: from pathlib import Path

In [2]: p = Path('.\test1\another_haiku.txt')
In [3]: p.rename('.\test1\haiku_2.txt')
Out[3]: WindowsPath('test1/haiku_2.txt')
```

8.  请记住，Python 从 0 开始计数：

```
In [93]: with open('haiku.txt') as f:
   ...:     f.seek(14)
   ...:     print(f.read())

Contemplating cherry trees
Strangers are like friends
                --Issa
```

9.  c

10. True

11. True

12. c

13.

```
In [1]: import json

In [2]: crew = dict(Mercury=1, Gemini=2, Apollo=3)
In [3]: capsules_data = json.dumps(crew)

In [4]: with open('capsules_data.json', 'w') as f:
   ...:     f.write(capsules_data)

In [5]: with open('capsules_data.json', 'r') as f:
   ...:     crew = json.load(f)

In [6]: for key in crew:
   ...:     if crew[key] == 1:
   ...:         seat = 'seat'
   ...:     else:
   ...:         seat = 'seats'
   ...:     print(f"The {key} capsule had {crew[key]} {seat}.")
The Mercury capsule had 1 seat.
The Gemini capsule had 2 seats.
The Apollo capsule had 3 seats.
```

14.

```
In [1]: test = ["don't", "do"]
In [2]: test_json = json.dumps(test)
In [3]: test_json
Out[3]: '["don\'t", "do"]'

In [4]: test = ['don\'t', 'do']
In [5]: test
Out[5]: ["don't", 'do']
In [6]: test_json = json.dumps(test)
In [7]: test_json
Out[7]: '["don\'t", "do"]'
```

15. d

16. 假设当前工作目录是 `file_play`：

```
In [1]: import shutil

In [2]: shutil.move('lines.txt', 'test1')
Out[2]: 'test1\lines.txt'
In [3]: shutil.make_archive('.\test1\lines.txt', 'zip')
Out[3]: '.\test1\lines.txt.zip'
```

### 第13章

1.  b

2.  c

3.  True

4.  c

5.

```
class Parrot():
    def __init__(self, name, color, age):
        self.name = name
        self.color = color
        self.age = age

    def squawk(self):
        print("\nSQUAWK!\n")

    def parroting(self):
        phrase = input("Enter something for parrot to repeat: ")
        print(f"\nSquawk! {phrase} Squawk!")

polly = Parrot('Polly', 'green', 80)
polly.squawk()
polly.parroting()
```

输出：

SQUAWK!

Enter something for parrot to repeat: Polly wants a cracker!

Squawk! Polly wants a cracker! Squawk!

6.  c

7.  e

8.  b

### 第14章

- 1. b
- 2. 正确
- 3. a, c
- 4. c
- 5. d
- 6.

```
In [1]: import itertools
In [2]: help(itertools.product)
```

- 7. b, d
- 8. a, c
- 9. d
- 10.

```
class Frigate():
    """A frigate class warship for use in a war game simulation.

    Attributes
        name (str): Name of the ship without a designation/registry.
        crew (int): Number of crew members.
        length_ft(int): Length of the ship in feet.
        tonnage (int): Weight of the ship in short tons (US).
        fuel_gals(int): Fuel tank capacity in US gallons.
        guns (int): Number of big guns.
        ammo (int): Number of rounds of ammo available.
        heading (int): The compass direction in which the bow is pointed.
        max_speed (float): Maximum speed of ship in knots.
        speed (float): Current speed of ship in knots.

    Methods defined here:
        __init__(self, name)
            Constructs all the necessary attributes for the ship object.

            Parameters
                name (str):
                    Name of the ship without a designation/registry.

        helm(self, heading, speed)
            Sets and displays ship's current heading and speed.

            Parameters
                heading (int):
                    The compass direction the bow is pointed.
                speed (float):
                    The current speed of the ship in knots.

            Returns
                None

        fire_guns(self)
            Prints "BOOM!" and decrements and prints remaining ammo.

            Parameters
                None

            Returns
                None
    """
```

### 第18章

- 1. c（数组可以容纳任意数量的维度）
- 2. d
- 3. b
- 4. e

```
In [1]: import numpy as np

In [2]: np.zeros((10, 10))
```

```
In [1]: import numpy as np

In [2]: arr2d = np.arange(30).reshape(5, 6)

In [3]: arr2d[::2]
```

```
In [4]: arr2d[1::2, 1::2]
In [5]: # also:
In [6]: arr2d[1:5:2, 1:6:2]
```

- 8. c
- 9. b
- 10. 4
- 11. 因为每个元素的字节大小由最大的元素（-10000）决定
- 12. c
- 13. b
- 14. c
- 15. c

### 第19章

- 1. c
- 2. 正确
- 3. d
- 4. c
- 5. 注意：此解决方案使用 `pyplot` 方法。

```
In [1]: rockets = {'Atlas': 57, 'Falcon9': 70, 'SaturnV': 111, 'Starship': 120}

In [2]: plt.ylabel('Height (m)')
    ...: plt.bar(rockets.keys(), rockets.values(), width=0.3);
```

- 6. 错误
- 7. 对于 `pyplot` 方法，使用 `suptitle()` 方法，如下所示：

```
plt.suptitle('Martian Goethite, Hematite, and Jarosite Distributions')
```

对于面向对象的风格，如下所示：

```
fig.suptitle('Martian Goethite, Hematite, and Jarosite Distributions')
```

- 8. 此解决方案使用面向对象的风格：

```
In [64]: # Create dummy datasets:
    ...: x = np.random.normal(0, 1, 50).cumsum()
    ...: y = np.random.normal(0, 1, 50).cumsum()
    ...: z = np.random.normal(0, 1, 50).cumsum()
    ...:
    ...: # Make list of datasets and titles:
    ...: data = [x, y, z]
    ...: titles = ['Data X', 'Data Y', 'Data Z']
    ...:
    ...: # Create subplots:
    ...: fig, axs = plt.subplots(1, 3)
    ...: fig.tight_layout()
```

```
...:
...: # Loop through subplots and plot data using black crosses:
...: for i, ax in enumerate(axs):
...:     ax.set_title(titles[i])
...:     ax.plot(data[i], 'k+')
```

> **注意**

你的图表看起来会不同，因为数据是随机生成的。

- 9. 此解决方案使用面向对象的风格：

```
import numpy as np
import matplotlib.pyplot as plt
%matplotlib notebook

fig, ax = plt.subplots()

for _ in range(30):
    data = np.random.rand(4, 4)
    heat = ax.imshow(data)
    fig.canvas.draw()
    fig.canvas.flush_events()
```

> **注意**

你的图表看起来会不同，因为数据是随机生成的。

- 10. 此解决方案使用面向对象的风格：

```
import matplotlib.pyplot as plt
%matplotlib inline

def calc_data(t, pos, vel, dt):
    """Return time, position, and velocity of object falling in a vacuum."""
    time = []  # seconds
    position = []  # meters
    velocity = []  # meters per second
    for _ in range(15):  # Duration of fall in seconds.
        pos = pos + vel * dt
        vel = vel + -9.81 * dt  # 9.81 m/s**2 for Earth gravity.
        t += dt
        position.append(pos)
        velocity.append(abs(vel))  # Convert to absolute value.
        time.append(t)
    return time, position, velocity

time, position, velocity = calc_data(t=0, pos=0, vel=0, dt=1)

# Set up plot:
fig, ax1 = plt.subplots()
ax2 = ax1.twinx()  # Share the x-axis with ax.
ax1.set_xlabel('Time (sec)')
ax1.set_ylabel('Distance (m)', color='green')
```

```
ax2.set_ylabel('Velocity (m/s)', color='red')
ax2.invert_yaxis()  # So larger numbers plot toward bottom.

# Plot data:
ax1.plot(time, position, 'go', label='Position')
ax1.legend()
ax2.plot(time, velocity, 'red', label='Velocity')
ax2.legend(loc='lower left');
```

### 第20章

- 1. a, b, d
- 2. 错误
- 3.

```
import pandas as pd

animals = {'canines': ['husky', 'poodle', 'bulldog'],
           'felines': ['Siamese', 'Persian', 'Maine Coon'],
           'cetaceans': ['humpback', 'sperm', 'right']}

df = pd.DataFrame(animals)
df.rename(columns={'cetaceans': 'whales'}, inplace=True)
df.head()
```

| | canines | felines | whales |
|---|---|---|---|
| 0 | husky | Siamese | humpback |
| 1 | poodle | Persian | sperm |
| 2 | bulldog | Maine Coon | right |

- 4.

```
df.head(1)
```

| | canines | felines | whales |
|---|---|---|---|
| 0 | husky | Siamese | humpback |

- 5.

```
df_t = df.T
df_t
```

| | 0 | 1 | 2 |
|---|---|---|---|
| canines | husky | poodle | bulldog |
| felines | Siamese | Persian | Maine Coon |
| whales | humpback | sperm | right |

- 6. b 和 c
- 7. c
- 8. c
- 9. c
- 10. b 和 d

### 第21章

- 1. b
- 2. c 和 d
- 3. c
- 4. c
- 5. d
- 6. d

7.

```
In [1]: import pandas as pd

In [2]: date = '2021-2-23 00:00:00'

In [3]: dt = pd.to_datetime(date)

In [4]: dt
Out[4]: Timestamp('2021-02-23 00:00:00')
```

8.

```
In [1]: import pandas as pd
In [2]: dt_warsaw = dt.tz_localize('Europe/Warsaw')
In [3]: dt_warsaw
Out[3]: Timestamp('2021-02-23 00:00:00+0100', tz='Europe/Warsaw')
```

9.

```
In [1]: import pandas as pd

In [2]: hours = pd.period_range(start='2021-5-1',
    ...:                       periods=24,
    ...:                       freq='H')

In [3]: hours
Out[3]:
PeriodIndex(['2021-05-01 00:00', '2021-05-01 01:00', '2021-05-01 02:00',
             '2021-05-01 03:00', '2021-05-01 04:00', '2021-05-01 05:00',
             '2021-05-01 06:00', '2021-05-01 07:00', '2021-05-01 08:00',
             '2021-05-01 09:00', '2021-05-01 10:00', '2021-05-01 11:00',
             '2021-05-01 12:00', '2021-05-01 13:00', '2021-05-01 14:00',
             '2021-05-01 15:00', '2021-05-01 16:00', '2021-05-01 17:00',
             '2021-05-01 18:00', '2021-05-01 19:00', '2021-05-01 20:00',
             '2021-05-01 21:00', '2021-05-01 22:00', '2021-05-01 23:00'],
            dtype='period[H]')
```

10. b 和 d

## 索引

### 符号

- + = (赋值) 运算符, 177
- \ (反斜杠转义字符), 190–191
- () (调用运算符), 284
- ** (合并字典) 运算符, 252
- / (除法) 运算符, 176
- // (整除) 运算符, 176
- # (井号) 符号, 378
- \ (续行符), 189
- % (取模) 运算符, 176
- + (加号)
    - 加法运算符, 176
    - 字符串连接运算符, 192
- ** (幂) 运算符, 177
- * (解包) 运算符, 226, 228
- * (字符串重复) 运算符, 192
- - (减法) 运算符, 176
- @ (语法糖) 符号, 363–364

### A

- 绝对路径, 319–320
- 抽象, 283
- 访问
    - 数组属性, 504–506
    - 数据类型, 185
- 访问模式, 325–326
    - 二进制文件, 335
    - shelves, 337
- *k*-NN 中的预测准确度, 615–616
- accuracy_score() 方法, 615
- add_axes() 方法, 567
- 添加
    - JupyterLab 中的控制台, 152–153
    - 笔记本中的图像, 107–109
    - 键值对, 251
    - 列表项, 231–232
    - 笔记本中的文本, 102–104
- 加法运算符 (+), 176
- NumPy 中的聚合函数, 529, 531–533
- pandas 中的聚合方法, 650
- NumPy 中的内存分配, 496
- Altair, 429–456
- Anaconda
    - 组件, 7–9
    - 生态系统, 397–398
    - 安装
        - 在 Linux 上, 12–13
        - 在 macOS 上, 11–12
        - 空间要求, 9
        - 在 Windows 上, 9–11
- Anaconda, Inc., 9
- Anaconda Navigator
    - Community 选项卡, 17–18
    - conda 环境, 24–34
        - 备份, 33
        - 创建, 25–26
        - 复制, 33
        - 包管理, 27–33
        - 移除, 34
    - Environments 选项卡, 15–17
    - File 菜单, 18–19
    - Home 选项卡, 13–14
    - JupyterLab，安装和启动, 140–142
    - Jupyter Notebook，安装和启动, 95
    - Jupyter Qt console，安装和启动, 51–52
    - 启动, 13, 25
    - Learning 选项卡, 17
    - 用途, 13
    - Spyder，安装和启动, 62–63
- Anaconda.org, 9
- Anaconda Prompt. *参见* CLI
- 绘图动画, 569–573
- ANNs (人工神经网络), 406
- 匿名函数. *参见* lambda 函数
- Apache Spark, 418
- append() 方法, 231–232
- apply_along_axis() 函数, 532
- 应用样式表, 578–580
- arange() 函数, 499–501
- 参数
    - 异常中的, 276
    - 函数的, 285–286
    - 位置参数和关键字参数, 286–287
- Armstrong, Joe, 348
- array() 函数, 497
- 数组, 491–492
    - 访问属性, 504–506
    - 广播, 526–527
    - 创建, 494–504
        - arange() 函数, 499–501
        - array() 函数, 497
        - 创建函数, 494
        - linspace() 函数, 501–502
        - 预填充, 502–504
    - 用维度和形状描述, 492–494
    - 展平, 519–520
    - 递增和递减, 528
    - 索引和切片
        - 布尔索引, 515–517
        - 多维数组, 511–514
        - 一维数组, 507–509
        - 二维数组, 509–511
    - 连接, 521–522
    - 矩阵点积, 527–528
    - 打印, 497
    - 用途, 492
    - 读写数据, 533–535
    - 重塑, 518–519
    - 分割, 522–524
    - 转置, 520–521
    - 向量化, 524–526
- 人工智能，分支, 405
- 人工神经网络, 406
- Artist 对象 (Matplotlib), 542
- asfreq() 方法, 644
- 变量赋值, 177, 203–206
- 赋值运算符 (=), 177
- astimezone() 方法, 634
- 属性, 347
    - 数组的，访问, 504–506
    - 定义类, 350–352
- 增强赋值运算符, 178
- Editor 窗格 (Spyder) 中的自动补全, 84
- `datetime` 模块中的感知对象, 633–636
- `Axes` 对象 (Matplotlib), 538–539, 560–561

### B

- 在 Anaconda Navigator 中备份 conda 环境, 33
- 反斜杠转义字符 (\), 190–191
- 基类, 355
- 基本条件, 297
- 基础环境, 23
- Beautiful Soup, 414
- Bednar, James, 93, 422
- 最佳实践，变量命名, 209–211
- `bfill()` 方法, 649
- 二进制文件，访问模式, 335
- NumPy 中的二元通用函数, 530–531
- Binder, 129–130, 448
- 绑定. *参见* 变量赋值
- 块注释, 380
- 代码块, 259–260
- Bokeh, 430–456
    - 仪表板, 446
    - 地理空间数据, 484
- 布尔数据类型, 215
- 布尔索引, 515–517
- 布尔运算符, 263–264
- Bowtie, 446
- boxplot() 方法, 603–604
- 分支, 258
- break 语句, 270
- 广播, 508, 526–527
- 内置数据类型, 184–185
- 内置函数, 290–292
- 内置模块, 311–313

### C

- 调用
    - 函数, 284
    - 实例方法, 353–355
- 调用运算符 (), 284
- 分级统计图, 465
- Cartopy, 464–465
- 变量的大小写敏感性, 209
- 打开文件时捕获异常, 342–343
- 分类数据，转换为数值数据, 610–612
- 悬链线, 542
- 单元格. *参见特定类型的单元格（代码、Markdown、输出等）*
- 链式赋值, 205–206
- 更改
    - 运行时配置参数, 574–576
    - 开始日期, 656
- 频道，定义, 16
- 笔记本中的检查点, 109
- 选择
    - 深度学习框架, 408
    - 地理空间库, 484–487
    - 图像处理库, 410
    - 自然语言处理库, 412
    - 绘图库, 450–456
    - Jupyter Qt console 中的语法风格, 53–54
- 循环依赖, 309
- 类属性, 350
- 类, 347–348
    - 数据类, 361–362
        - 装饰器, 362–364
        - 定义, 365–368
        - 优化, 372–373
        - 绘图, 368–370
        - 初始化后处理, 370–372
    - 定义, 349–352, 364–365
    - 文档字符串, 386–387
    - 继承, 355–359
    - 实例方法
        - 调用, 353–355
        - 定义, 352–353
    - 实例化对象, 353–355, 357–358
    - 对象控制, 359–361
- 分类问题, 587. *另见* Palmer Penguins 项目
- 类模块，创建, 373–375
- 清理包缓存, 48
- 清除
    - IPython 控制台 (Spyder) 中的命名空间, 76–77
    - JupyterLab 中的工作区, 157
- CLI
    - conda 环境, 34–48
        - 清理包缓存, 48
        - 创建, 36–37
        - 复制和共享, 44–46
        - 命令列表, 35
        - 包管理, 39–44
        - 移除, 47
        - 恢复, 46–47
        - 存储位置, 37–39
    - 扩展，安装, 169–170
    - JupyterLab，安装和启动, 142
    - Jupyter Notebook，安装和启动, 96
    - Jupyter Qt console，安装和启动, 52–53
    - 启动, 34
    - Spyder，安装和启动, 63–64
- 克隆. *参见* 复制 conda 环境
- close() 方法, 326
- 关闭
    - 文件, 326, 329–330
    - 笔记本, 109
    - shelves, 338
    - 工作区，在 JupyterLab 中, 157
- Code Analysis 窗格 (Spyder), 85–86, 391–395
- 代码块, 259–260
- 代码单元格, 101
    - 在 Editor 窗格 (Spyder) 中, 81–83
    - 在 JupyterLab 中, 150–152
    - 在 Jupyter Notebook 中, 104–106
- 代码仓库，共享笔记本, 125–128
- Colab, 131
- 集合控制循环, 264
- 色盲, 578
- 列，在 pandas 中重命名, 590–591
- column_stack() 函数, 522
- 合并
    - 字典, 252
    - 序列到字典, 248–249
    - 集合, 244
- 命令行界面. *参见* CLI
- Jupyter Notebook 中的命令模式快捷键, 110–111
- Jupyter Notebook 中的命令面板, 112
- 命令 (conda)
    - 环境管理, 35
    - 包管理, 39
- 命令 shell，定义, 2
- 注释, 210, 377, 378–382
    - 注释掉代码, 381
    - 行内注释, 380–381
    - 多行注释, 380
    - 单行注释, 379
- Community 选项卡 (Anaconda Navigator), 17–18
- 比较运算符, 214–217
- 推导式, 271–274
- 计算机视觉库, 409
- 具体路径, 320
- conda, 8–9
    - pip 和, 24
    - 提示符，更改, 38–39
- conda 配置文件, 38
- conda 环境管理器，用途, 22
- conda 环境
    - 在 Anaconda Navigator 中, 15–17, 24–34

### C

- 备份，33
- 创建，25–26
- 复制，33
- 包管理，27–33
- 移除，34

基础环境，23

使用 CLI，34–48

- 清理包缓存，48
- 创建，36–37
- 复制与共享，44–46
- 命令列表，35
- 使用 CLI 进行包管理，39–44
- 移除，47
- 恢复，46–47
- 存储位置，37–39

定义，9

安装 JupyterLab，140–143

安装 Jupyter Notebook，94–97

组织结构，22–23

Palmer Penguins 项目设置，587–588

目的，21

安装 Spyder，66–68

`conda info` 命令，23

`conda` 包管理器，目的，23

条件控制循环，264

流程控制语句中的条件，259

配置 Spyder 界面，64–66

在 JupyterLab 中添加控制台，152–153

常量，209，295

容器数据类型

- 字典，246–256
- 列表，220
- 列表，229–238
- 集合，239–246
- 元组，220–229

Contextily，462–463

`continue` 语句，270

控制语句。*参见* 流程控制语句

将字符串转换为日期和时间，630–631

协调世界时，633

复制

- 在 JupyterLab 中的笔记本之间复制单元格，158–159
- 列表，235–237

`copy()` 方法，236

`copy` 模块，237

量化相关性，608–609

`corr()` 方法，608–609

在 DataFrame 中计数，600–601

`count()` 方法，196

`countplot()` 方法，597–601

`cross_validate()` 方法，618

交叉验证，616–620

cufflinks，435

检索当前日期和时间，626–627

Matplotlib 中的当前图形，546

当前工作目录，317–319

在 JupyterLab 中创建自定义扩展，171

自定义小部件，121–122

### D

- Dash，433，446–447
- 仪表板，445–450
    - Dash，446–447
    - Panel，449–450
    - Streamlit，447–448
    - Voilà，448–449
- Dask，404，416–418，441
- 数据
    - 加载 JSON 格式数据，341
    - 请求数据，413–418
    - 保存为 JSON 格式，340
- 数据库，336
- 数据类，361–362
    - 装饰器，362–364
    - 定义，365–368
    - 优化，372–373
    - 使用数据类绘图，368–370
    - 初始化后处理，370–372
- `dataclasses` 模块，361–362
- DataFrame，403，585–586
    - 将分类数据转换为数值数据，610–612
    - 计数，600–601
    - 描述，596–597
    - 显示，590–591
    - 重复项，592
    - 缺失值，592–596
    - 量化相关性，608–609
    - 重新索引，595–596
- 使用 scikit-learn 进行数据归一化，613–615
- 数据序列化
    - 使用 `json` 模块，339–342
    - 使用 `pickle` 模块，334–336
    - pickle 与 JSON 对比，334

数据集。*另见* DataFrame；Palmer Penguins 项目

- 探索，596–609
- 加载，589–590
- 在 seaborn 中，589
- 大小，451
- 用于训练算法，612–613

Datashader，441–443

数据结构。*参见* 数组

数据类型

- 访问，185
- 布尔型，215
- 内置类型，184–185
- 容器类型列表，219–220
- `datetime` 模块中的类型，627
- 字典，246–256
- 浮点数，186–189
- 整数，185–186
- 列表，229–238
- NumPy 中的类型，495
- 集合，239–246
- 字符串，189–200
- 元组，220–229
- 类型转换，186–187

数据可视化

- 仪表板，445–450
    - Dash，446–456
    - Panel，449–450
    - Streamlit，447–448
    - Voilà，448–449
- 地理空间库
    - Bokeh，484
    - Cartopy，464–465
    - 选择，484–487
    - folium，470–473
    - GeoPandas，460–464
    - Geoplot，465–467
    - GeoViews，476–479
    - ipyleaflet，473–476
    - KeplerGL，479–481
    - 列表，459
    - Plotly，467–469
    - 目的，458
    - pydeck，481–484
- 绘图库，419–420
    - Altair，429–430
    - Bokeh，430–456
    - 选择，450–456
    - Datashader，441–443
    - HoloViews，436–441
    - 用于信息可视化，421
    - Matplotlib，422–456，537–538
    - Mayavi，443–445
    - pandas 绘图 API，428–456
    - Plotly，431–436
    - seaborn，424–456
- 径向可视化，605–608
- 类型，420–445

数据整理，413

日期偏移（pandas），636，645

`date_range()` 方法，640–642

pandas 中的日期范围，640–642

`DatetimeIndex` 类（pandas），637

`datetime()` 方法，627–628

`datetime` 模块，626

- 将字符串转换为日期和时间，630–631
- 当前日期和时间，626–627
- 数据类型，627
- 持续时间，627–628
- 格式化日期和时间，628–630
- 使用 `datetime` 模块绘图，632–633
- 时间戳，627–628
- 时区，633–636

日期时间（pandas），636

`dbm` 模块，336

调试器窗格（Spyder），90

调试，定义，3，90

`decimal` 模块，186

装饰器，362–364

递减数组，528

`deepcopy()` 方法，237

深度学习框架，406–407

创建默认键值，252–253

默认参数，287–288

定义

- 类，349–352，364–365
- 代码单元格
    - 在编辑器窗格（Spyder）中，81–83
    - 在 JupyterLab 中，150–152
    - 在 Jupyter Notebook 中，104–106
- 数据类，365–368
- 函数，284–285
- 实例方法，352–353

`def` 关键字，284

删除。*参见* 移除

`split()` 方法中的分隔符，198

依赖项

- 循环依赖，309
- 定义，8，23

递归深度，298

派生类，355

`describe()` 方法，597

描述 DataFrame，596–597

反序列化，334

设计函数，298–299

`dict()` 函数，248

字典，246–256

- 合并，252
- 将序列组合成字典，248–249
- 创建，247–248
- 创建空字典，249
- 函数和方法，249–250
- 键值对
    - 添加，251
    - 移除，252
- 键值
    - 创建默认值，252–253
    - 检索，251
- 打印，254–255
- 检索内容，250–251
- 反向查找，253–254
- 排序，254
- 字典推导式，273–274

`difference()` 方法，243

查找集合间的差异，243

数组的维度，492–494

目录

- 当前工作目录，317–319
- Jupyter 笔记本目录，98–100，144–145
- Spyder 项目文件目录，69–72

目录路径

- 绝对路径和相对路径，319–320
- 命名，316
- 规范化，319
- `os` 模块，317–319
- `pathlib` 模块，320–322
- `shutil` 模块，322–324

`dir()` 函数，306

禁用日志记录，280

显示

- DataFrame，590–591
- 在 JupyterLab 中显示图像文件，153–154

除法运算符（`/`），176

文档字符串，74，377，382–395

- 用于类，386–387
- 格式，392
- 用于函数和方法，387–388
- 用于模块，384–386
- 在 Spyder 代码分析窗格中，391–395
- 更新，388–391

`doctest` 模块，388–391

文档，377–378

- 注释，378–382
- 文档字符串，382–395
- 使用 JupyterLab 文本编辑器，164–165

`dot()` 函数，528

点表示法，180

矩阵的点积，527–528

下载笔记本，123–125

在 pandas 中降采样时间序列，650–656

`drop_duplicates()` 方法，592

`dropna()` 方法，594

`dstack()` 函数，522

数据类型。*参见* 数据类型

双下划线（dunder）方法，351，365

`duplicated()` 方法，592

重复项

- 在数据集中，592
- 查找，243–244

复制 conda 环境

- 在 Anaconda Navigator 中，33
- 使用 CLI，44–46

`datetime` 模块中的持续时间，627–628

动态类型，184，211

### E

- Earth Engine，483–484
- Jupyter Notebook 中的编辑模式键盘快捷键，111–112
- 编辑器窗格（Spyder），78–84
    - 自动补全文本，84
    - 定义代码单元格，81–83
    - 设置运行配置，83–84
    - 使用编辑器编写程序，78–81
- `elif` 子句，260–262
- `else` 子句，259，260–262
- 嵌入小部件，122
- 创建空字典，249
- `empty()` 函数，503
- 在 Jupyter Notebook 中启用扩展，113–115
- 行尾（EOL）标记，329
- `enumerate()` 函数，269
- 创建环境文件，44–46
- 环境。*参见* conda 环境
- 环境选项卡（Anaconda Navigator），15–17
- 错误消息，182–183
- 忽略错误，277–278
- 转义序列，190–191
- 使用小部件处理事件，120–121
- 异常
    - 打开文件时捕获异常，342–343
    - 处理异常，274–278
        - 忽略错误，277–278
        - `try` 和 `except` 语句，274–276
    - 抛出异常，182–183，274，276–277
- `except` 语句，274–276
- 探索
    - 数据集，596–609
    - 在 JupyterLab 中探索模拟，154–155
- 指数运算符（`**`），177
- 表达式
    - 赋值变量，204
    - 定义，176
    - 生成器表达式，302

### F

分面图，435

ffill() 方法，648

Figure 对象（Matplotlib），538–539
- 其方法，559–560

文件菜单（Anaconda Navigator），18–19

文件。*另见* 文本文件
- 二进制文件，访问，335
- 关闭，326，329–330
- 打开，捕获异常，342–343

填充数据集中的缺失值，594–595

fillna() 方法，594，650

filter() 函数，300

查找
- 集合间的差异，243
- 集合中的重复项，243–244
- 列表索引，233–234
- 数据集中的缺失值，593
- 包
    - 在 Anaconda Navigator 中，27–30
    - 使用 CLI，40–42

展平数组，519–520

flatten() 方法，519

float() 函数，187

浮点数，186–189
- 与整数相互转换，186–187
- 四舍五入，187–189

地板除法运算符（//），176

流程控制语句，258
- if 语句，258–264
- 循环，264–274

执行流程，258
- 函数与，292–297
- 追踪，278–281

文件夹。*参见* 目录

folium，470–473

文档字符串格式，392

格式化
- 日期和时间，628–630
- 字符串，192–194，206

for 语句，267–269

时间序列的频率，641

From Data to Viz 网站，456

fromkeys() 方法，253

frozenset() 函数，245–246

创建 frozenset，245–246

有返回值的函数，285

f-字符串，192–194，206

full() 函数，503

FuncAnimation 类（Matplotlib），569，571–573

函数，283。*另见* 方法
- 赋值变量，204–205
- 基本条件，297
- 内置函数，290–292
- 调用，284
- 创建，253
- 创建数组
    - arange() 函数，499–501
    - array() 函数，497
    - linspace() 函数，501–502
    - 函数列表，494
    - 预填充，502–504
- 默认参数，287–288
- 定义，284–285
- 设计，298–299
- 字典的函数，249–250
- 文档字符串，387–388
- 执行流程，292–297
- 生成器，300–303
- 全局变量，294–295
- lambda 函数，299–300
- 列表的函数，230–231
- main()，295–297
- math 模块，179–181
- 命名空间和作用域，293–294
- 命名，290
- NumPy 中的函数
    - 聚合函数，531–533
    - 伪随机数，533
    - 通用函数，529–531
- 参数和实参，285–286
- 位置参数和关键字参数，286–287
- 递归，297–298
- 返回值，289
- 集合的函数，241–242
- 元组的函数，222

### G

垃圾回收，203

生成器表达式，302

生成器，300–303

Gensim，412

GeoPandas，460–464

Geoplot，465–467

地理空间数据，457–458

地理空间库
- Bokeh，484
- Cartopy，464–465
- 选择，484–487
- folium，470–473
- GeoPandas，460–464
- Geoplot，465–467
- GeoViews，476–479
- ipyleaflet，473–476
- KeplerGL，479–481
- 库列表，459
- Plotly，467–469
- 用途，458
- pydeck，481–484

GeoViews，476–479

GeoVis，420

getcwd() 函数，309

get_dummies() 方法，600，611

get() 方法，251

Gist，共享笔记本，125–128

GitHub，共享笔记本，125–128

全局作用域，293–294

global 语句，295

全局变量，294–295

球状星团，144

Google Earth Engine，483–484

GridSearchCV 类（scikit-learn），620–622

GridSpec 类，创建多面板显示，549–555，564–567

groupby() 方法，600

### H

处理
- 使用小部件处理事件，120–121
- 异常，274–278
    - 忽略错误，277–278
    - try 和 except 语句，274–276

hash() 函数，240

井号（#），378

哈希表，239

HDF5（分层数据格式），343

head() 方法，591，596，651

seaborn 中的热力图，608–609

辅助库，413–418

帮助菜单（Jupyter Notebook），109–110

帮助窗格（Spyder），72–74

Heroku，448

分层数据格式（HDF5），343

IPython 控制台中的历史记录窗格（Spyder），77

HoloViews，436–441

HoloViz，441

home() 方法，322

主页选项卡（Anaconda Navigator），13–14

hsplit() 函数，523

hstack() 函数，522

HTML（超文本标记语言），413

HTTP（超文本传输协议），413

hvPlot，440–441，462

超参数，616，620–622

### I

变量标识，202–203

IDE（集成开发环境），定义，2，3

idxmax() 方法，618，653

if 语句，258–264
- 布尔运算符，263–264
- 代码块，259–260
- elif 子句，260–262
- else 子句，259，260–262
- 三元表达式，262

忽略错误，277–278

在 JupyterLab 中显示图像文件，153–154

图像处理库，409

在笔记本中添加图像，107–109

字符串的不可变性，197

导入
- 模块，179，304–306
- 包，589

递增数组，528

索引
- 列表项的索引，查找，233–234
- 序列中的索引，584–585

索引
- 数组
    - 布尔索引，515–517
    - 多维数组，511–514
    - 一维数组，507–509
    - 二维数组，509–511
- pandas 中的时间序列，646–647

index() 方法，233–234

信息可视化绘图库，420
- Altair，429–430
- Bokeh，430–431
- Datashader，441–443
- HoloViews，436–441
- 库列表，421
- Matplotlib，422–423
- pandas 绘图 API，428–429
- Plotly，431–436
- seaborn，424–428

继承，355–359

初始化方法，351

__init__() 方法，351

内联注释，380–381

in 运算符，196

input() 函数，213–214

插入列表项，232

insert() 方法，232

插入绘图，567–568

不重要的变量，212

检查模块，306–307

安装
- Anaconda
    - 在 Linux 上，12–13
    - 在 macOS 上，11–12
    - 空间要求，9
    - 在 Windows 上，9–11
- 扩展
    - 使用 CLI，169–170
    - 使用扩展管理器，166–169
    - 在 Jupyter Notebook 中，113
- ipywidgets，115–116，170–171
- JupyterLab，140–143
    - 使用 Anaconda Navigator，140–142
    - 使用 CLI，142
- Jupyter Notebook，94–97
    - 使用 Anaconda Navigator，95
    - 使用 CLI，96
- Jupyter Qt 控制台
    - 使用 Anaconda Navigator，51–52
    - 使用 CLI，52–53
- 包
    - 在 Anaconda Navigator 中，27–30
    - 使用 CLI，40–42
    - 使用 conda 和 pip，24
- RISE 扩展，132–133
- seaborn，50
- Spyder
    - 使用 Anaconda Navigator，62–63
    - 使用 CLI，63–64
    - 用于 conda 环境和包，66–68

实例属性，351

实例方法
- 调用，353–355
- 定义，352–353

实例化对象，353–355，357–358

实例化，351

整数，185–186
- 与浮点数相互转换，186–187

集成开发环境（IDE），定义，2，3

interact 类，创建小部件，116–118

interactive 类，创建小部件，118–119

交互式 Python（IPython），2

Matplotlib 的接口，539–540
- 面向对象，555–557
- pyplot，539–541

字符串驻留，205–206

interpolate() 方法，656–657

pandas 中的插值，656–660

intersection() 方法，243–244

int() 函数，187

自省，定义，4

调用，对象，284

ipyleaflet，473–476

IPython 控制台（Spyder），74–77
- 清除命名空间，76–77
- 历史记录窗格，77
- 内核，76
- 输出和绘图，75

IPython（交互式 Python），2

IPython 笔记本。*参见* 笔记本

ipywidgets，安装，115–116，170–171

pandas 中的不规则时间序列，656–660

isinstance() 函数，185

isnull() 方法，595

issubset() 方法，245

issuperset() 函数，245

items() 方法，250–251，339

可迭代对象，220

### J

连接数组，521–522

join() 方法，228

jointplot() 方法，604–605

Jovian，131

JSON（JavaScript 对象表示法），334
- 数据
    - 加载，341
    - 保存，340
- 元组，保存，341–342

json.dumps() 方法，254，340

json 模块，339–342
- 与 pickle 对比，334

Jupyter，3

JupyterDash，446

Jupyter-gmaps，476

JupyterHub，2，131

JupyterLab，94
- 代码单元格，定义，150–152
- 控制台，添加，152–153
- 定义，2
- 扩展，3
    - 创建自定义扩展，171
    - 使用 CLI 安装和管理，169–170
    - 使用扩展管理器安装和管理，166–169
    - 扩展列表，165–166
- 图像文件，显示，153–154
- 安装，140–143
    - 使用 Anaconda Navigator，140–142
    - 使用 CLI，142
- 与 Jupyter Notebook 对比，140
- 左侧边栏，147–148
- Markdown 单元格，149–150
- 菜单栏，146–147
- 导航，145–146
- 笔记本
    - 在笔记本间复制单元格，158–159
    - 创建，148
    - 命名，149
    - 打开多个，156
    - 共享，171
- 项目文件夹，创建，144–145
- 用途，139
- 模拟，探索，154–155
- 单文档模式，160
- 同步视图，创建，158

## Jupyter Notebook

- 命令面板，112
- 定义，2
- 扩展，113–115
- 帮助菜单，109–110
- 安装，94–97
    - 使用 Anaconda Navigator，95
    - 使用 CLI，96
- 与 JupyterLab 对比，140
- 键盘快捷键，110–112
- 导航，100–101
- Palmer Penguins 项目设置，587–588
- 用途，93–94
- 小部件，115
    - 手动创建，119–120
    - 使用 `interact` 类创建，116–118
    - 使用 `interactive` 类创建，118–119
    - 自定义，121–122
    - 嵌入，122
    - 处理事件，120–121
    - 安装 ipywidgets，115–116

Jupyter Notebook Viewer，共享笔记本，128–129

## Jupyter Qt console

- 定义，2
- 安装和启动
    - 使用 Anaconda Navigator，51–52
    - 使用 CLI，52–53
- 作为交互式，53
- 键盘快捷键，54–55
- 多行编辑，58–59
- 打印和保存，56–58
- 用途，49
- 语法高亮，53
- 语法样式，选择，53–54
- 制表符和内核选项，55

### K

KeplerGL，479–481

Keras，407–418

核密度估计 (KDE)，604

内核菜单 (Jupyter Notebook)，检查和运行笔记本，123

## 内核

- 定义，4
- 在 IPython 控制台 (Spyder) 中，76
- 在 Jupyter Qt console 中，55
- 重启，310

##### 键盘快捷键

- 在 Jupyter Notebook 中，110–112
- 在 Jupyter Qt console 中，54–55

keys() 方法，250–251, 338

## 键值对

- 添加，251
- 创建默认，252–253
- 移除，252
- 检索，251

关键字参数，286–287

*k*-近邻 (*k*-NN)，609–622

- 将分类数据转换为数值数据，610–612
- 数据归一化，613–615
- 优化
    - 使用交叉验证，616–620
    - 使用 GridSearchCV 类，620–622
- 预测准确率，615–616
- 运行，615–616
- 训练数据集，612–613

### L

lambda 函数，299–300

## 启动

- Anaconda Navigator，13, 25
- CLI，34
- JupyterLab
    - 使用 Anaconda Navigator，140–142
    - 使用 CLI，142
- Jupyter Notebook
    - 使用 Anaconda Navigator，95
    - 使用 CLI，96
- Jupyter Qt console
    - 使用 Anaconda Navigator，51–52
    - 使用 CLI，52–53
- Spyder
    - 使用 Anaconda Navigator，62–63
    - 使用 CLI，63–64
- 从开始菜单，64

惰性求值，300

学习选项卡 (Anaconda Navigator)，17

左侧边栏 (JupyterLab)，147–148

len() 函数，223–224

元组的长度，223–224

## 库

- Beautiful Soup，414
- 用于计算机视觉（图像处理），409
- 仪表板
    - Dash，446–447
    - 列表，446
    - Panel，449–450
    - Streamlit，447–448
    - Voilà，448–449
- Dask，416–418
- 深度学习框架，406–407
- 定义，8
- 地理空间库
    - Bokeh，484
    - Cartopy，464–465
    - 选择，484–487
    - folium，470–473
    - GeoPandas，460–464
    - Geoplot，465–467
    - GeoViews，476–479
    - ipyleaflet，473–476
    - KeplerGL，479–481
    - 列表，459
    - Plotly，467–469
    - 用途，458
    - pydeck，481–484
- 辅助库，413–418
- Keras，407
- 列表，400
- 用于机器学习，404–406
- 用于自然语言处理，411–412
- NLTK，411–412
- NumPy，401–418
- OpenCV，409–410
- pandas，403–404
- Pillow，410
- 绘图库，419–420
    - Altair，429–456
    - Bokeh，430–456
    - 选择，450–456
    - Datashader，441–443
    - HoloViews，436–441
    - Matplotlib，422–456, 537–538
    - Mayavi，443–445
    - pandas 绘图 API，428–456
    - Plotly，431–436
    - seaborn，424–456
- PyTorch，408
- 用于正则表达式，415–416
- requests，413–414
- scikit-image，410
- scikit-learn，404–407
- SciPy，401
- spaCy，412
- statsmodels，406
- SymPy，402–403
- TensorFlow，407

行续字符 (\)，189

lineplot() 方法，619

linspace() 函数，501–502

Linux，Anaconda 安装，12–13

列表推导式，272–273

list() 函数，230, 251

## 列表，229–238

- 添加项目，231–232
- 更改项目值，233
- 检查成员资格，237–238
- 将数据类型转换为列表，230
- 复制，235–237
- 创建，230
- 查找项目索引，233–234
- 函数和方法，230–231
- 插入项目，232
- 移除项目，232–233
- 排序，234–235

load_dataset() 方法，590

load() 函数，534

## 加载

- JSON 格式的数据，341
- 数据集，589–590

localize() 方法，634

局部作用域，293–294

logging.disable() 函数，280

日志级别，279

logging 模块，278–281

循环控制语句，269–271

## 循环，264–274

- 动画绘图，569–571
- break 语句，270
- continue 语句，270
- for 语句，267–269
- pass 语句，271
- 用推导式替换，271–274
- while 语句，265–267

### M

## 机器学习，404

- 使用 k-NN，609–622
- 库，404–406

macOS，Anaconda 安装，11–12

## 魔术命令

- 定义，57
- 列表，58

魔术方法，351, 365

main() 函数，295–297

make_column_transformer() 方法，614

maketrans() 方法，199

手动创建小部件，119–120

地图。参见地理空间库

## Markdown 单元格

- 在其中添加图像，107–109
- 使用其添加文本，102–104
- 在 JupyterLab 中，149–150

标记，470

#### 数学表达式

- 赋值运算符，177
- 增强赋值运算符，178
- 定义，176
- 数学运算符，176–177
- math 模块，179–181
- 优先级，178–179

math 模块，179–181

## Matplotlib，422–456, 537–538

- 与 datetime 模块一起使用，632–633
- 接口，539–540
    - 面向对象，555–557
    - pyplot，539–541
- 多面板显示，使用 GridSpec 类创建，549–555, 564–567
- 绘图
    - 3D 绘图，568–569
    - 动画，569–573
    - 使用面向对象方法创建，557–561
    - 使用 pyplot 创建，542–545
    - 插入，567–568
    - 样式设置，573–580
    - 子图，545–549, 561–564
    - 术语，538–539

矩阵，493

矩阵点积，527–528

max() 函数，224–225

元组的最大值，224–225

max() 方法，653

Mayavi，443–445

mean() 函数，531

melt() 方法，619

成员运算符，196

NumPy 中的内存分配，496

## 菜单栏 (JupyterLab)，146–147

meshgrid() 函数，502

meshgrid() 方法，552

方法解析顺序，358

## 方法，347。另见函数

- 字典的方法，249–250
- 方法的文档字符串，387–388
- 文件对象的方法，326
- 初始化方法，351
- 实例方法，352–355, 353–355
- 列表的方法，230–231
- 面向对象
    - Axes 对象的方法，560–561
    - 创建绘图，559
    - Figure 对象的方法，559–560
- os 模块中的方法，317
- pandas 中的方法
    - 聚合方法，650
    - 处理缺失值，594
    - I/O 方法，590
- pathlib 模块中的方法，321, 332
- pyplot 中的方法
    - 创建绘图，543
    - 操作绘图，544
- seaborn 中的方法
    - boxplot()，603–604
    - countplot()，597–601
    - jointplot()，604–605
    - 列表，598
    - pairplot()，601–602
    - scatterplot()，602–603
    - stripplot()，603–604
- 集合的方法，241–242
- shelve 模块中的方法，338–339
- shutil 模块中的方法，323
- 字符串方法，196–200
- 元组的方法，222

mgrid() 函数，502

Microsoft Azure Notebooks，131

min() 函数，224–225

Miniconda，9

元组的最小值，224–225

MinMaxScaler() 方法，614

数据集中的缺失值，592–596

Modin，404

## 模块化安装方法

- JupyterLab，142–143
- Jupyter Notebook，96–97
- Spyder，66–68

## 模块，283

- 内置模块，311–313
- 类模块，创建，373–375
- copy，237
- dataclass，361–362
- datetime，626–636
- dbm，336
- decimal，186
- 定义，8
- 模块的文档字符串，384–386
- doctest，388–391
- 导入，179, 304–306
- 检查，306–307

+   json, 334, 339–342
    logging, 278–281
    math, 179–181
    命名, 310
    os, 317–319
    pathlib, 320–322, 332–333
    pickle, 334–336
    用途, 303–304
    re, 415–416
    shelve, 336–339
    shutil, 322–324
    独立模式, 310–311
    string, 199
    编写, 307–310

取模运算符 (%), 176

移动平均线, 660–663

MRO (方法解析顺序), 358

多维数组, 493

+   索引和切片, 511–514

多行注释, 380

Jupyter Qt 控制台中的多行编辑, 58–59

多面板显示，使用 GridSpec 类创建, 549–555, 564–567

多重继承, 358

在 JupyterLab 中打开多个笔记本, 156

可变性, 220

+   哈希性与, 240
    元组与, 227

### N

安装的朴素方法

JupyterLab, 140–142
Jupyter Notebook, 94–96
Spyder, 66

`datetime` 模块中的朴素对象, 633–636

命名空间

在 IPython 控制台 (Spyder) 中清除, 76–77
在函数中, 293–294

命名

目录路径, 316
函数, 290
模块, 310
笔记本

在 JupyterLab 中, 149
在 Jupyter Notebook 中, 101–102

变量, 206–213

自然语言处理, 411–412

自然语言工具包, 411–412

导航

JupyterLab, 145–146
Jupyter Notebook, 100–101

Navigator. *参见* Anaconda Navigator

nbextensions. *参见* 扩展

nbviewer, 共享笔记本, 128–129

`ndarray` 类, 494. *另请参见* 数组

嵌套代码块, 260

NLP (自然语言处理), 411–412

NLTK (自然语言工具包), 411–412

规范化

路径名, 319
使用 scikit-learn 规范化数据, 613–615

笔记本. *另请参见* Jupyter Notebook

- 关闭, 109
- 代码单元格，定义, 104–106
- 控制台，添加, 152–153
- 在 JupyterLab 中复制单元格, 158–159
- 创建
    - 在 Jupyter Notebook 中, 100–101
    - 在 JupyterLab 中, 148
- 图像，添加, 107–109
- Markdown 单元格
    - 添加图像, 107–109
    - 添加文本, 102–104
- 命名
    - 在 JupyterLab 中, 149
    - 在 Jupyter Notebook 中, 101–102
- 在 JupyterLab 中打开多个, 156
- 输出单元格, 106–107
- 项目文件夹，创建, 98–100, 144–145
- 用途, 93–94
- 在其中运行脚本, 163–164
- 保存, 109
- 共享, 122
    - 通过 Binder, 129–130
    - 从内核菜单检查和运行, 123
    - 使用 Colab, 131
    - 下载, 123–125
    - 通过 GitHub 和 Gist, 125–128
    - 使用 Jovian, 131
    - 使用 JupyterHub, 131
    - 在 JupyterLab 中, 171
    - 通过 Jupyter Notebook Viewer, 128–129
    - 使用 Microsoft Azure Notebooks, 131
- 信任, 131–132
- 作为幻灯片
    - 创建, 133–136
    - 安装 RISE 扩展, 132–133
    - 演讲者备注, 136
- 同步视图，创建, 158
- 文本，添加, 102–104

not in 运算符, 196

now() 方法, 626–627

np.eye() 函数, 503

np.savez() 函数, 534

Numba, 441

数值数据，将分类数据转换为, 610–612

NumPy (数值 Python), 401

- 数组
    - 访问属性, 504–506
    - 广播, 526–527
    - 创建, 494–504
    - 用维度和形状描述, 492–494
    - 展平, 519–520
    - 递增和递减, 528
    - 索引和切片, 506–517
    - 连接, 521–522
    - 矩阵点积, 527–528
    - 打印, 497
    - 用途, 492
    - 读写数据, 533–535
    - 重塑, 518–519
    - 分割, 522–524
    - 转置, 520–521
    - 向量化, 524–526
- 数据类型, 495
- 函数
    - 聚合, 531–533
    - 伪随机数, 533
    - 通用, 529–531
- 内存分配, 496
- 用途, 491–492

### O

- 面向对象方法 (Matplotlib), 555–557
    - 多面板显示, 564–567
    - 绘图, 557–561
- 对象, 348
    - 使用对象控制, 359–361
    - 作为实例, 351
    - 实例化, 353–355, 357–358
    - 调用, 284
    - 变量与, 202
- 一维数组, 493, 507–509
- ones() 函数, 502
- OOP (面向对象编程), 347
    - 类
        - 定义, 349–352, 364–365
        - 文档字符串, 386–387
        - 继承, 355–359
        - 实例方法, 352–353
        - 实例化对象, 353–355, 357–358
    - 类模块，创建, 373–375
    - 数据类, 361–362
        - 装饰器, 362–364
        - 定义, 365–368
        - 优化, 372–373
    - 使用其绘图, 368–370
    - 初始化后处理, 370–372
- 对象控制, 359–361
- 何时使用, 348

OpenCV, 409–410

open() 函数, 325

- 打开
    - 文件，捕获异常, 342–343
    - 在 JupyterLab 中打开多个笔记本, 156

- 运算符
    - 赋值, 177
    - 增强赋值, 178
    - 布尔, 263–264
    - 比较, 214–217
    - 数学, 176–177
    - 成员, 196
    - 重载
        - 在字符串中, 191–192
        - 在元组中, 227
        - 在变量赋值中, 204
    - 优先级, 178–179

- 优化
    - 数据类, 372–373
    - k-NN
        - 使用交叉验证, 616–620
        - 使用 GridSearchCV 类, 620–622

os.chdir() 方法, 318

os.getcwd() 方法, 317

os 模块, 317–319

os.path.normpath() 方法, 319

- os.path.join() 方法, 318
- 笔记本中的输出单元格, 106–107
- IPython 控制台 (Spyder) 中的输出, 75
- 过拟合, 616
- 重载运算符
    - 在字符串中, 191–192
    - 在元组中, 227
    - 在变量赋值中, 204

### P

- 包缓存, 23
    - 清理, 48
- 包
    - 在 Anaconda Navigator 中, 15–17
    - conda 包管理器，用途, 23
    - 定义, 8
    - 依赖项，定义, 23
    - 查找
        - 在 Anaconda Navigator 中, 27–30
        - 使用 CLI, 40–42
    - 导入, 589
    - 安装
        - 在 Anaconda Navigator 中, 27–30
        - 使用 CLI, 40–42
        - 使用 conda 和 pip, 24
    - 管理
        - 在 Anaconda Navigator 中, 27–33
        - 使用 CLI, 39–44
    - 移除
        - 在 Anaconda Navigator 中, 30–33
        - 使用 CLI, 42–44
    - Spyder，安装, 66–68
    - 更新
        - 在 Anaconda Navigator 中, 30–33
        - 使用 CLI, 42–44
- pairplot() 方法, 601–602
- 散点图矩阵, 424
- Palmer Penguins 项目
    - 显示 DataFrame, 590–591
    - 重复项, 592
    - 探索数据集, 596–609
    - 导入包, 589
    - 加载数据集, 589–590
    - 缺失值, 592–596
    - 预测, 609–622
    - 用途, 586–587
    - 重命名列, 590–591
    - 设置, 587–588
    - 步骤, 587
- pandas, 403–404, 583
    - 聚合方法, 650
    - 替代方案, 404
    - DataFrame, 585–586
        - 将分类数据转换为数值数据, 610–612
        - 计数, 600–601
        - 描述, 596–597
        - 显示, 590–591
        - 重复项, 592
        - 缺失值, 592–596
        - 量化相关性, 608–609
        - 重新索引, 595–596
    - 数据集，加载, 589–590
    - 绘图 API, 428–456
    - 绘图语法, 620
    - 径向可视化, 605–608
    - 信息资源, 623
    - Series, 584–585
    - 时间序列, 636–637
        - 更改开始日期, 656
        - 日期偏移, 645
        - 日期范围, 640–642
        - 降采样, 650–656
        - 索引和切片, 646–647
        - 插值, 656–660
        - 解析数据, 637–640
        - 重采样, 647–663
        - 滑动窗口函数, 660–663
        - 时间增量, 644
        - 时间跨度, 642–644
        - 升采样, 648–650
- Pandas-Bokeh, 431
- Panel, 449–450
- 并行处理, 417
- 参数
    - 默认, 287–288
    - 函数的, 285–286
- ParaView, 444
- `parse()` 方法, 630
- 在 pandas 中解析时间序列数据, 637–640
- `pass` 语句, 271
- `pathlib` 模块, 320–322
    - 读写文本文件, 332–333
- 路径名, 316
    - 绝对和相对, 319–320
    - 规范化, 319
    - os 模块, 317–319
    - pathlib 模块, 320–322
    - shutil 模块, 322–324

Pattern, 412

period_range() 方法, 643

周期 (pandas), 创建, 642–644

pickle 数据，存入 shelve, 336–338

pickle.dump() 函数, 335

pickle.load() 函数, 335

pickle 模块, 334–336

饼图, 553

PIL (Python 图像库), 410

Pillow 库, 410

pip, conda 和, 24

纯文本文件, 325. *另请参见* 文本文件

Plotly, 431–436, 467–469

Plotly Express, 433–436, 467–469

- 绘图
    - 使用 datetime 模块, 632–633
    - 在 Matplotlib 中
        - 动画, 569–573
        - 使用面向对象方法创建, 557–561
        - 使用 pyplot 创建, 542–545
        - 插入, 567–568
        - pyplot 方法, 539–541
        - 样式, 573–580
        - 子图, 545–549, 561–564
        - 术语, 538–539

## 3D 绘图，568–569
- 类型，452

## 绘图
- 使用数据类，368–370
- 在 IPython 控制台 (Spyder) 中，75

## 绘图库，419–420。*另见* 地理空间库
- Altair，429–456
- Bokeh，430–456
- 选择，450–456
- Datashader，441–443
- HoloViews，436–441
- 用于信息可视化和科学可视化，421
- Matplotlib，422–456，537–538
- Mayavi，443–445
- pandas 绘图 API，428–456
- Plotly，431–436
- seaborn，424–456

## `plt.pie()` 方法，553

## 加号 (+)
- 加法运算符，176
- 字符串连接运算符，192

## Polyglot，412

## `pop()` 方法，232–233，252

## 位置参数，286–287

## postBuild 文件，130

## `__post_init__` 函数，370–372

## 数据类中的后初始化处理，370–372

## 幂运算符 (**)，177

## 优先级，178–179

## 使用 k-NN 进行预测，609–622

## predict() 方法，615

## 创建预填充数组，502–504

## print() 函数，278

## 打印
- 数组，497
- 字典，254–255
- 在 Jupyter Qt 控制台中，56–58
- 元组，228–229

## 进程，318

## 分析器窗格 (Spyder)，89–90

## 性能分析，定义，4

## Spyder 中的项目文件，68–72

## 创建项目文件夹
- 在 JupyterLab 中，144–145
- 在 Jupyter Notebook 中，98–100

## 项目窗格 (Spyder)，72

## 在 Spyder 中创建项目，316，348–349。*另见* Palmer Penguins 项目

## 更改提示符 (conda)，38–39

## NumPy 中的伪随机数，533

## 纯路径，320

## pydeck，481–484

## PyPI (Python 包索引)，24

## pyplot，539–541
- 多面板显示，549–555
- 绘图，542–545
- 子图，545–549

## Python。*另见* 流程控制语句；函数；库；模块；变量
- 注释，210
- 数据类型，184–200

## datetime 模块，626
- 将字符串转换为日期和时间，630–631
- 当前日期和时间，626–627
- 数据类型，627
- 持续时间，627–628
- 格式化日期和时间，628–630
- 使用其进行绘图，632–633
- 时间戳，627–628
- 时区，633–636

## 字典，246–256

## 文档，377–378
- 注释，378–382
- 文档字符串，382–395

## 错误消息，182–183

## 异常处理，274–278

## 列表，229–238

## 数学表达式，176–181

## 对象，202

## 保留关键字，207–209

## 信息资源，174

## 科学生态系统，397–398

## 集合，239–246

## 标准库，303

## 元组，220–229

## Python 数据分析库。*见* pandas

## Python 图像库，410

## Python 包索引，24

## Python 包管理系统。*见* pip

## PyTorch，408

## pytz 库，634

### Q

## Qt 控制台。*见* Jupyter Qt 控制台

## Qt，定义，4

## 量化相关性，608–609

## 字符串的引号，189–190

### R

## 径向可视化，605–608

## `radviz()` 方法，605–608

## `raise` 关键字，276–277

## 引发异常，182–183，274，276–277

## `random()` 函数，504

## NumPy 中的随机数，533

## `range()` 函数，300

## 数组的秩，492

## 栅格数据，457

## `ravel()` 函数，519

## 原始字符串，191

## RcParams 类 (Matplotlib)，574

## 读取
- 数组数据，533–535
- 文本文件，325–329
  - 使用 pathlib，332–333

## `readline()` 方法，328

## `readlines()` 方法，328

## `read()` 方法，327

## 递归，297–298

## 正则表达式 (regex)，415–416

## 重新索引 DataFrame，595–596

## 关系运算符。*见* 比较运算符

## 相对路径，319–320

## re 模块，415–416

## remove() 方法，233

## 移除
- conda 环境
  - 在 Anaconda Navigator 中，34
  - 使用 CLI，47
- 键值对，252
- 列表项，232–233
- 数据集中的缺失值，594–595
- 包
  - 在 Anaconda Navigator 中，30–33
  - 使用 CLI，42–44

## 在 pandas 中重命名列，590–591

## replace() 方法，198

## 用推导式替换循环，271–274

## 请求数据，413–414

## requests 库，413–414

## resample() 方法，647–650

## 在 pandas 中重采样时间序列，647–663

## 保留关键字，207–209

## reset_index() 方法，595

## reshape() 函数，518

## 重塑数组，518–519

## 调整多面板显示的大小，554–555

## Python 信息资源，174

## 重启内核，310

## 使用 CLI 恢复 conda 环境，46–47

## 检索当前日期和时间，626–627

## 函数的返回地址，286

## 返回函数值，289

## return 关键字，286

## 反向查找，253–254

## 安装 RISE 扩展，132–133

## rmtree() 方法，324

## rolling() 方法，661

## round() 函数，187–189

## 四舍五入浮点数，187–189

## row_stack() 函数，522

## rstrip() 方法，329

## 运行配置，在编辑器窗格 (Spyder) 中设置，83–84

## 运行
- k-NN，615–616
- 脚本
  - 在笔记本中，163–164
  - 在终端中，162–163

## 更改运行时配置参数，574–576

### S

## 桑基图，466

## save() 函数，534

## savez_compressed() 函数，534

## 保存
- JSON 格式的数据，340
- 在 Jupyter Qt 控制台中，56–58
- 笔记本，109
- JSON 格式的元组，341–342
- JupyterLab 中的工作区，156–157

## scatterplot() 方法，602–603

## 散点图，552

## 科学库。*见* 库

## 科学 Python 开发 IDE。*见* Spyder

## scikit-image，410

## scikit-learn，404–407，584
- 交叉验证，616–620
- GridSearchCV 类，620–622
- *k*-NN，609–622
- 数据归一化，613–615
- 预测准确率，615–616
- 信息资源，623
- 训练数据集，612–613

## SciPy，401

## SciPy 栈，400

## SciVis 绘图库，420
- Mayavi，443–445

## 函数中的作用域，293–294

## 脚本
- 运行
  - 在笔记本中，163–164
  - 在终端中，162–163
- 在 JupyterLab 文本编辑器中编写，161–162

## seaborn，424–456，584
- 数据集
  - 加载，590
  - 练习数据集，589
- 热力图，608–609
- 安装，50
- 方法
  - boxplot()，603–604
  - countplot()，597–601
  - jointplot()，604–605
  - 列表，598
  - pairplot()，601–602
  - scatterplot()，602–603
  - stripplot()，603–604
- 信息资源，623
- 宽格式和长格式数据，619

## seek() 方法，327

## select_dtypes() 方法，612

## 序列，220，248–249

## 序列化
- 使用 json 模块，339–342
- 使用 pickle 模块，334–336
- pickle 与 JSON 对比，334

## 系列，584–585

## 集合推导式，274

## setdefault() 方法，252–253

## set() 函数，240

## 集合，239–246
- 组合，244
- 创建，239–241
- 差集，243
- 重复项，243–244
- 冻结集合，245–246
- 函数和方法，241–242
- 超集，245

## shape() 函数，519，520

## 数组的形状，492–494

## 塑造数组，518–519

## 共享包缓存，23

#### 共享
- conda 环境
  - 使用 CLI，44–46
- 笔记本，122
  - 通过 Binder，129–130
  - 从内核菜单检查和运行，123
  - 与 Colab，131
  - 下载，123–125
  - 通过 GitHub 和 Gist，125–128
  - 与 Jovian，131
  - 与 JupyterHub，131
  - 在 JupyterLab 中，171
  - 通过 Jupyter Notebook Viewer，128–129
  - 与 Microsoft Azure Notebooks，131
  - 信任，131–132

## shell 实用工具 (shutil) 模块，322–324

## shelve 模块，336–339

## shelve.open() 方法，336

## 关闭 shelves，338

## 存储 pickle 数据，336–338

## shutil 模块，322–324

## 侧边栏 (JupyterLab)，147–148

## 在 JupyterLab 中探索模拟，154–155

## 单文档模式 (JupyterLab)，160

## 单行注释，379

## 数据集的大小，451

## 切片
- 数组
  - 多维数组，511–514
  - 一维数组，507–509
  - 二维数组，509–511
- 字符串，194–196

## pandas 中的时间序列，646–647

## 将笔记本用作幻灯片
- 创建，133–136
- 安装 RISE 扩展，132–133
- 演讲者备注，136

## 滑动窗口函数，660–663

## `__slots__` 类变量，372–373

## sorted() 函数，254

## 排序
- 字典，254
- 列表，234–235

## sort() 方法，234–235

## spaCy，412

## 空间索引，463

## 幻灯片的演讲者备注，136

## Spyder 中的特殊控制台，77

## 特殊方法，351，365

## 创建规范文件，46

## 轴脊，557

## 解包 (*) 运算符，226，228

## split() 函数，523

## SplitMap，474

## split() 方法，198

## 分割数组，522–524

## Spyder
- 代码分析窗格，85–86，391–395
- 配置界面，64–66
- 调试器窗格，90
- 定义，2
- 编辑器窗格，78–84

### U

- NumPy中的一元通用函数，529–530
- Unicode，190
- union()方法，244
- NumPy中的通用函数，529–531
- 解包元组，225–227
- update()方法，251
- 更新
    - 文档字符串，388–391
    - 包
        - 在Anaconda Navigator中，30–33
        - 使用CLI，42–44
- pandas中时间序列的上采样，648–650
- 用户输入，213–214
- UTC（协调世界时），633

### V

- Vaex，404
- value_counts()方法，659
- values()方法，250–251
- 变量资源管理器窗格（Spyder），86–89
- 变量，201
    - 赋值，177，203–206
    - 比较运算符，214–217
    - 全局变量，294–295
    - 标识性，202–203
    - 不显著变量，212
    - 命名，206–213
    - 用于用户输入，213–214
- 矢量数据，457
- 向量化，524–526
- 向量，493
- 数据可视化
    - 仪表板，445–450
        - Dash，446–447
        - Panel，449–450
        - Streamlit，447–448
        - Voilà，448–449
    - 地理空间库
        - Bokeh，484
        - Cartopy，464–465
        - 选择，484–487
        - folium，470–473
        - GeoPandas，460–464
        - Geoplot，465–467
        - GeoViews，476–479
        - ipyleaflet，473–476
        - KeplerGL，479–481
        - 列表，459
        - Plotly，467–469
        - 用途，458
        - pydeck，481–484
    - 绘图库，419–420
        - Altair，429–430
        - Bokeh，430–431
        - 选择，450–456
        - Datashader，441–443
        - HoloViews，436–441
        - 用于信息可视化，421
        - Matplotlib，422–456，537–538
        - Mayavi，443–445
        - pandas绘图API，428–456
        - Plotly，431–436
        - seaborn，424–456
    - 径向可视化，605–608
    - 可视化类型，420–445
- 空函数，285
- Voilà，448–449
- vsplit()函数，523
- vstack()函数，522

### W

- 王，Peter，443
- 网页抓取，413
- while语句，265–267
- 数学表达式中的空白，179
- 小部件，115
    - 创建
        - 使用interact类，116–118
        - 使用interactive类，118–119
        - 手动创建，119–120
    - 自定义，121–122
    - 嵌入，122
    - 处理事件，120–121
    - 安装ipywidgets，115–116
    - 在JupyterLab中，170–171
- Windows，Anaconda安装，9–11
- with语句
    - 关闭文件，329–330
    - 关闭shelf文件，338
- 工作区（JupyterLab）
    - 清除，157
    - 关闭，157
    - 保存，156–157
- writelines()方法，331
- write()方法，330
- 写入
    - 数组数据，533–535
    - 使用编辑器窗格（Spyder），78–81
    - 模块，307–310
    - 在JupyterLab文本编辑器中编写脚本，161–162
    - 写入文本文件，330–331
        - 使用pathlib，332–333

### X

- XML（可扩展标记语言），343

### Y

- YAML，44，343
- yield语句，301

### Z

- zero()函数，502
- zip()函数，248