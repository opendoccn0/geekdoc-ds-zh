# Python Spark 实战









# 前言

对我，Athul Dev而言，创作这本书是一段激动人心的个人旅程，探索了Apache Spark在当今大数据分析和机器学习中的应用。因为在当今时代，我们拥有丰富的是数据本身，而在未来，毫无疑问数据只会继续增长，并且这种增长将是指数级的。因此，当我们拥有来自各种来源的如此丰富的数据时，我们可以获得可能对社会产生重大影响的重要见解。

在处理数据时，比如医疗数据，如果我们能够发现哪怕一个小小的见解，都可能意味着某人生命中的一线希望。这就是它如此特别且具有意义的原因。好的，现在为了从数据中寻找见解或学习某些东西，我们需要一些工具，这时Apache Spark就来拯救我们了。有很多工具可以满足我们的需求，但由于Spark能够轻松处理大量数据，我们将学习它。

本书主要侧重于从零开始使用Python进行Spark的实践实现。我们将学习和理解Spark和机器学习的基本概念，还将详细介绍在我们的机器上设置Spark的步骤，并在此过程中温习我们的Python脚本技能。为了更好地理解概念，大部分章节都包含示例代码片段及其输出，展示了相应代码片段的实际结果，便于比较和代码映射。我真诚地希望您享受学习和发现Spark令人兴奋的可能性的过程，并像我写这本书时一样乐在其中。

为了理解和阐明我们的代码片段，我采用了一些颜色编码约定。Python编程语言的组件，如关键字和数字，被标记为绿色，变量为黑色，字符串为橙色，注释为浅蓝色。

```
#代码颜色表示示例
text = "Welcome to the World of Possibilities"
print(text)
```

此外，为了方便访问本书中使用的代码片段的源代码和数据，提供了一个彩色图标及相应链接，访问或点击后会重定向到这些文件，您可以稍后下载并使用，这无疑将帮助您更快地实现，并让您了解数据的实际样子，以便与代码关联。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_2_0.png)

为了方便，我已将本书中所有代码片段示例的源代码文件及其相应数据放在GitHub上。您可以从这里访问这些材料。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_2_1.png)

[www.github.com/athul-dev/spark-with-python](www.github.com/athul-dev/spark-with-python)

# 关于本书

如今，互联网是我们生活中不可或缺的一部分，从醒来的那一刻起，我们就沉浸在互联网的世界中，比如创建Facebook帖子、观看YouTube视频等，在这个过程中我们倾向于创建数据。想象一下，整个人类每天、每分钟、每秒都在参与这个创建数据的过程，那将是大量的数据。好的，存储是一个问题，但更大的问题是管理这些数据，处理这些数据并从中获取见解以改善用户体验，并通过提供他们所需的精确信息来服务社会，这将是困难且令人困惑的。但问题是我们如何处理这些数据或如何从这些数据中获取见解？

在回答这个问题之前，让我们虚拟地参观一家医院，在那里我们看到患者排着长队，支付大笔费用以获得各种医疗服务，鉴于我们拥有的大量医疗历史数据，我们如何处理这些数据并从中获取见解，从而反过来帮助需要这些服务的患者更快地获得服务并以更低的成本使用它。我们可以通过使医生的诊断更容易或使医疗设备运行得更好等方式来实现这一点，所有这些都可以通过处理相应的医疗数据并找到一些见解来完成。以类似的方式，我们可以为社会中的各种问题寻找见解，并解决航空、运输和汽车等各个行业的问题。

现在我们理解了数据的重要性以及处理和处理它的必要性。因此，为了处理和处理它，我们需要一些工具来帮助我们对数据执行各种操作，而Apache Spark就是这样一个强大的工具，可以帮助我们完成这个过程。因此，在本书中，我们将学习Apache Spark，如何使用Spark的DataFrames处理数据，以及如何使用Spark的机器学习获取见解和进行预测。

本书的设计方式是从基础开始，理解基本概念，然后逐步进行Spark的安装过程，温习我们的Python技能以用于Spark，在Spark中处理数据，最后进入使用Spark的机器学习部分。

本书可以轻松地被任何有或没有编程背景的人遵循，但在完成本书后，我相信我的读者将有信心使用Python语言编写程序，并且也能够使用Python和Spark编写机器学习脚本。由于每个概念或主题都使用代码片段及其输出进行演示，因此遵循和执行起来将非常容易。

# 第一章

## 将 Spark 引入我们的生活

我承认引言部分相当枯燥，但当我们观察到数据的体量、多样性和速度增长如此之快时，处理这些数据就让我们陷入了困境，最终我们只能感叹“这太无聊了”。为了避免这种情况，让我们将 Spark 引入我们的生活，帮助我们轻松地处理和分析这些数据。

不多说，让我们直接进入“数据分析”和“机器学习”领域。哦，对了，如果数据太大，无法放入我们的硬盘，那就称之为“大数据分析”吧。正如标题所说，我们将学习最强大、最活跃、最流行、最友好、而且比闪电还快的那个——它不是别人，正是我们的 Apache Spark，它非常适合处理我们所拥有的大数据。

因此，在我们开始动手使用 Apache Spark 之前，让我们先理解一些基本概念。这些概念对于展示和应用我们的技能来解决现实问题非常重要，而且我们不能出现这样的情况：我们编写了高效的 Spark 脚本来处理一些大数据问题，但当有人问我们到底什么是大数据以及 Spark 比 Hadoop 好在哪里时，我们却开始谈论彗星和星星。相反，我们应该能够清晰、毫不费力地解释清楚。

因此，为了获得清晰的理解，我们将快速浏览几个重要主题，并对基本概念有一个概览。

### 1.1 什么是“大数据”？

大数据，大数据，大数据——这只是在工作环境中回荡、在数据工程师脑海中嗡嗡作响的一个术语。事实上，这只是一个可爱的短语，它的意思是——任何数量的数据，如果无法放入本地计算机的内存（RAM）中进行任何处理，就是大数据。例如，我们有一个 1TB 的硬盘和 16GB 的内存，而我们的数据集大约是 1-15GB，这不是一个大数据问题，因为数据可以完全放入内存中进行快速处理。如果我们把这种情况当作大数据问题，那本身就会造成大问题。而如果我们有 1TB 的数据，而不是 1-15GB，那么相对于我们拥有的数据集体量来说，这就是一个大数据问题。而这时，我们的冠军 Apache Spark 就该登场了。

通常，大数据这个术语与三个 V 相关，即我们处理的数据的“体量（Volume）- 多样性（Variety）- 速度（Velocity）”。简单来说，体量是指你拥有的数据量，以 GB、TB、PB 等为单位；多样性是指我们处理的数据类型，是像 Excel 中那样的结构化数据库，还是像图片、推文或社交网络数据这样的非结构化数据。第三个 V——速度，是基于数据的频率或动量，是指数据是已经作为批处理存在于磁盘上，还是实时流数据。

无论如何，当我们拥有这些无法放入本地系统进行处理的大量数据时，我们不应该忽视它并停止解决问题，而是可以使用分布式系统的概念来处理这个数据量问题。让我们快速理解一下分布式系统的真正含义。

### 1.2 本地系统 vs. 分布式系统

本地系统可能是我们习惯使用或当前正在使用的系统。它只是一台独立的计算机，共享相同的内存和硬盘。本地系统总是受限于该系统可用的核心数，处理也是基于这些可用核心进行的。这里的关键点是，本地进程使用的是单台机器的计算资源。

分布式系统可以看作是一个主从概念，其中有一台主计算机（主节点），数据和处理任务分布在其他计算机（从节点）上，这些从节点通常比主节点性能弱。在这种设置下，我们可以利用从节点的处理能力和存储，使其比单台强大的本地系统设置更高效。而我们的 Spark 正是设置和处理这种架构的专家。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_8_0.png)

让我们看看为什么 Spark 会考虑这种设置：

分布式处理可以访问通过网络连接的多台机器的计算资源。

此外，在某个节点之后，我们可能拥有如此多的数据，以至于需要向网络中添加更多机器来处理它。在这种设置下，扩展到许多低 CPU 机器比在本地系统设置中尝试升级单台高 CPU 机器更容易。

分布式系统还考虑了容错性，当一个系统发生故障时，整个网络仍然可以继续运行；但在本地设置中，如果发生任何错误，整个系统就会崩溃。有人可能会想，这怎么可能，因为每个节点都会有一些数据，如果一个节点宕机，它将无法计算或处理存储在该故障节点中的数据，我们将得到错误的结果。但幸运的是，有一个数据复制的概念，每个节点的数据将被复制到另外两个节点，当一个节点发生故障时，它会执行故障节点数据的计算或处理。因此，让我们看看一个使用 Hadoop 等框架的典型分布式架构格式。

### 1.3 Hadoop - 概述

Hadoop 是大数据领域的大玩家，它是一个促进存储、分发、处理和分析大数据整个过程的框架。它是一种将非常大的文件或大数据分布到多台机器或商用硬件上，形成集群式设置的方法。下面讨论 Hadoop 框架的一些最重要的组成部分。

Hadoop 使用 Hadoop 分布式文件系统（HDFS），它允许我们处理这些大型数据集。HDFS 是 Hadoop 应用程序使用的主要数据存储系统。HDFS 还为容错性复制数据块，还记得一台机器宕机但我们仍然得到正确结果的例子吗？没错，就是那个技术。

Hadoop 还使用 MapReduce，这是一种适合处理大型（大）数据的编程模型，这些程序本质上是并行的，因此它们对于使用集群中的多台机器执行大规模数据分析非常有用。

简而言之，HDFS 是一种将大型数据集分布到多台机器上的方式，然后我们有了 MapReduce 的概念，它允许在分布式数据集上进行计算。

#### 1.3.1 Hadoop分布式文件系统 – HDFS – 分布式存储

HDFS非常推崇主从概念，毫不意外，它采用了主从架构。其中，主节点被称为**Name Node**，它拥有自己的CPU和RAM，主要负责将存储和计算任务分发给被称为**Data Node**的从节点。这些承担了大部分繁重工作的从节点，也拥有各自的CPU和RAM。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_10_0.png)

图1.2：HDFS架构概览

HDFS的工作原理是：它默认使用大小为128MB的数据块（或数据片段），每个数据块会被复制3次。这些数据块的分布方式旨在实现容错机制。因此，即使某台机器宕机，我们的数据依然安全。此外，这些较小的数据块在处理过程中能实现更高的并行度，而一个数据块的多个副本可以防止因节点故障导致的数据丢失。

#### 1.3.2 Hadoop的MapReduce

MapReduce是一种将计算任务分发到分布式文件集（如Hadoop分布式文件系统）的方法，它包含一个作业跟踪器和多个任务跟踪器。

Spark也借鉴了跟踪器的概念。

就MapReduce而言，作业跟踪器将代码发送到任务跟踪器上运行，然后任务跟踪器为这些工作节点上的任务分配CPU和内存，并监控任务执行。我们可以将其可视化为：作业跟踪器是经理，任务跟踪器是团队负责人，而工作节点则是实际执行任务的工程师。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_11_0.png)

MapReduce架构

图1.3：MapReduce架构概览

简而言之，我们所涵盖的内容可以看作两个不同的步骤：第一步是分发大型数据集，第二步是使用MapReduce将计算任务分发到分布式数据集上。

那么，让我们直接深入了解这个领域最有趣、最新的技术——**SPARK**。Spark改进了执行分布式计算的概念。我们将深入理解Spark，并了解如何利用Spark相对于MapReduce的优势。我们将学习Spark弹性分布式数据集（RDDs），这是Spark的一种数据结构，并详细理解如何使用Spark DataFrames。所有这些Spark概念使我们能够快速、轻松地处理大数据和机器学习问题。

### 1.4 Spark

现在介绍大家期待已久的主题——Spark。Spark是Apache上的一个开源项目，这意味着我们可以访问所有源代码，这难道不是一大福利吗？它最初于2013年2月发布，因其易用性和速度而人气飙升。可以将Spark视为MapReduce的一种灵活替代方案。如果我们觉得MapReduce困难，或者在编写MapReduce程序时遇到任何挑战，那么无需再寻找其他工具，Spark就是MapReduce的最佳替代品。我们不应将其视为Hadoop与Spark的竞争，而应看作MapReduce与Spark的对比。Spark还可以处理多种格式存储的数据，例如Cassandra、AWS S3、HDFS等。

#### 1.4.1 Spark 与 MapReduce 对比

MapReduce和Hadoop通常紧密相连，因此它要求文件以HDFS格式存储，而Spark没有这个限制条件，它可以处理包括HDFS在内的多种数据格式。

我们在网上搜索Spark时，最常看到也是最重要的一点是：Spark执行操作的速度比MapReduce快100倍，“快100倍”。这是Spark的主要卖点之一。让我们看看Spark是如何实现这种速度的。性能提升100倍是一个巨大的飞跃。

当我们查看MapReduce的数据存储功能时，会发现它在每次map和reduce操作后，会将大部分数据写入磁盘，这非常耗费资源。而另一方面，Spark在每次转换后，会将大部分数据保留在内存中，并且当内存满时，它也有能力将数据溢出到磁盘。

#### 1.4.2 Spark RDDs

现在让我们特别关注Spark。Spark的核心是RDD（弹性分布式数据集）的概念。

RDD有4个主要特性：
-   数据的分布式集合
-   容错性
-   并行操作
-   能够使用多种数据源

RDD是不可变的，并且是惰性求值的，这意味着执行不会开始，直到触发一个操作。这带来了多种优势，例如：通过允许用户自由地将Spark程序组织成更小的操作，从而增加可管理性并降低复杂性；通过分组操作减少对数据的遍历次数；通过节省计算开销来保存计算过程并提高速度，因为值在被使用或引用之前无需计算。只计算必要的值。它节省了驱动程序和集群之间的往返，从而加快了处理过程。

Spark操作基本上有两种类型：
-   转换（Transformations）
-   动作（Actions）

转换是通用的指令或需要遵循的配方，而动作则实际执行配方所述的操作，并将美味的结果作为其返回值。

这种行为也体现在编码语法中。大多数时候我们编写一个方法调用，但在调用动作之前，不会看到任何结果。

在大数据的背景下，这是合理的，因为对于这些大型数据集，我们不想在确定需要执行所有转换之前就计算它们。

在我们学习Spark及其语法的过程中，我们将看到Spark的RDD与DataFrame语法。随着Spark 2.0的发布，Spark正朝着基于DataFrame的语法发展。需要记住的一点是，文件物理分布的方式仍然可以看作RDD，只是写出的语法发生了变化。

#### 1.4.3 Spark DataFrames

数据集（Dataset）是数据的分布式集合，而数据框（DataFrame）是组织成命名列的数据集。它在概念上等同于关系数据库中的表或Python中的pandas DataFrame，但在底层进行了更丰富的优化。

Spark DataFrame被视为一个分布式数据集合，它组织在命名列下，并提供操作来过滤、分组、处理和聚合可用数据。Spark DataFrames也是使用Spark机器学习功能的标准方式，我们将在后续章节中处理这些内容。

DataFrame被设计为多功能的。我们需要DataFrame来促进：
-   多种数据源
-   多种编程语言
-   处理结构化和半结构化数据
-   对数据进行切片和切块

好了，概述和理论就到这里，现在让我们立即开始设置和磨练我们的工具，以构建和提升我们的Spark能力。

# 第2章

## 设置我们的工具

在本章中，我们将探索设置工作环境以支持Spark的各种方法。我们将主要关注两种选项或方式来让一切运作起来。你可以浏览这两种选项，并选择更适合你、对你最有效的那一种。

这两种安装选项都适用于任何操作系统，这是因为我们将要么使用VirtualBox在本地设置一个基于Linux的系统，要么将在线连接到一个基于Linux的系统。我们在这里关注Linux的原因是，从现实角度来看，Spark通常不会在单台机器上运行，这正是Spark的全部意义所在，因为数据量会非常大，以至于无法容纳在单台机器上，我们需要它在集群或像AWS或Google云这样的服务上运行。而这些集群服务几乎总是基于Linux的系统。

我们将要探索的两种方法是：
-   在VirtualBox上设置Ubuntu、Python和Spark
    在这种方法中，我们将在本地计算机上设置一个VirtualBox（无论是什么操作系统），并在此虚拟机上本地安装Ubuntu、Python和Spark。
-   设置Databricks Notebook系统以运行Spark
    在这种方法中，我们将设置一个免费托管的Databricks Notebook（类似于Jupyter Notebook），并在线运行我们的Spark。

### 2.1 在Ubuntu VirtualBox上运行Spark – 本地设置

在本节设置Spark时，我们将首先了解下载和设置VirtualBox软件的步骤，该软件允许我们在当前安装的操作系统（如Windows或Mac）上运行另一个操作系统（在我们的例子中是Ubuntu）。如果我们的系统已经在运行Ubuntu，那么我们可以跳过这个VirtualBox设置步骤，直接进入Ubuntu的Python和Spark设置部分。

安装视频链接 – [https://youtu.be/N8-3kCscjrU](https://youtu.be/N8-3kCscjrU)

#### 2.1.1 在VirtualBox上设置Ubuntu

首先，我们需要从互联网上下载VirtualBox软件和Ubuntu操作系统。

VirtualBox软件可以从[www.virtualbox.org](http://www.virtualbox.org)网站的下载部分下载。下载可执行文件后，我们可以通过安装程序使用默认设置进行安装。

同样，要获取Ubuntu操作系统，我们可以访问[www.ubuntu.com](http://www.ubuntu.com)网站的下载部分，获取Ubuntu桌面版。

好的，一旦我们安装好 VirtualBox 并下载了 Ubuntu 操作系统镜像文件，我们就可以进行下一步，即将 Ubuntu 安装到这个 VirtualBox 中。

##### 在 VirtualBox 上安装 Ubuntu 操作系统的步骤：

1.  首先，我们必须打开已安装的 VirtualBox 软件。这将打开 VirtualBox 管理器窗口。
2.  然后，我们需要在 VirtualBox 管理器窗口中点击“新建”选项。
3.  会出现一个新窗口，询问要安装的操作系统的名称和类型。在这里，我们可以给操作系统起一个名称以便识别。类型应选择为 Linux，版本必须选择 Ubuntu。
4.  填写完名称和类型的详细信息后，我们点击下一步。点击下一步后，会出现一个窗口，我们需要为操作系统/虚拟机分配内存大小或 RAM。RAM 的分配取决于我们机器已安装 RAM 的可用性。建议为这个虚拟机提供 CPU RAM 的一半，以获得更好的性能。
5.  分配 RAM 并点击下一步后，系统会提示我们为新的操作系统设置硬盘。我们可以通过选择“立即创建虚拟硬盘”选项来完成此操作，这将创建一个占用我们已安装存储空间约 8.00 GB 的硬盘。然后点击下一步，在下一个窗口中，我们选择 VDI（VirtualBox 磁盘映像）作为硬盘文件类型，以成功为新的操作系统设置硬盘。
6.  在硬盘文件类型选择窗口点击下一步后，我们必须选择物理硬盘上的存储分配类型，我们有两个选项 - 动态分配的硬盘文件或固定大小的硬盘文件。建议选择固定大小选项，因为动态分配选项往往会降低输入输出速度。
7.  最后，在选择硬盘文件类型后点击下一步，我们必须分配新操作系统想要拥有的存储空间量。理想情况下，提供大约 20-30 GB 的存储空间用于存储一些文件并考虑操作系统本身。
8.  然后我们点击创建按钮，这将需要几分钟来设置虚拟机。
9.  设置好虚拟机后，我们必须将 Ubuntu 操作系统安装到这个虚拟机上。为此，我们可以点击启动选项，或者在 VirtualBox 管理器窗口中双击我们在上述步骤中配置的虚拟机。
10. 首次启动虚拟机时，会出现一个选择启动磁盘的窗口，它会要求我们提供一个虚拟光盘文件或镜像文件。这时，我们之前下载的 Ubuntu 操作系统 ISO 文件就派上用场了。如果下拉菜单中存在该 ISO 文件，我们可以选择它，否则我们可以浏览并选择这个 Ubuntu ISO 文件。然后我们可以点击启动按钮，这将把 Ubuntu 安装到我们的虚拟机上。

以下几点可以帮助我们在将 Ubuntu 安装到虚拟机时避免任何混淆：

- 当安装要求我们从“试用 Ubuntu”或“安装 Ubuntu”中选择时，我们可以选择“安装 Ubuntu”。
- 我们可以在安装 Ubuntu 时选择“在安装 Ubuntu 时下载更新”，以便在安装后立即开始使用。
- 当它询问我们是否要“擦除磁盘并安装 Ubuntu”时，我们可以选择此选项。需要注意的是，它不会删除我们计算机上存在的任何文件，而只会擦除或删除虚拟机范围内的文件。

最后，我们的 Ubuntu 操作系统现在已准备就绪。接下来，我们将配置操作系统以便在其上运行 Spark。为此，我们将在 Ubuntu 上安装 Python、Jupyter Notebook 和 Spark 本身。

### 2.1.2 在 Ubuntu 上安装 Python、Jupyter Notebook 和 Spark

让我们先从 Python 开始，通常，Ubuntu 自带预装的 Python。为了检查它是否已安装，我们可以打开 Ubuntu 终端并在终端中输入命令 **python3**，如果已经安装，终端会显示其版本等详细信息。为了学习，我们使用 python3 版本。所以一旦我们得到这个信息，就可以确定 Python 已安装，我们可以继续了。

接下来，让我们安装 Jupyter Notebook 以便更轻松地工作。为此，我们需要遵循以下步骤：

1.  安装用于 Python 3 的 pip，它用于为 Python 安装各种工具或服务。可以使用以下命令完成 -
   **sudo apt install python3-pip**
2.  接下来，我们可以通过给出以下命令来安装 jupyter -
   **pip3 install jupyter**
3.  下载和安装完成后，我们需要将其添加到路径中，以便轻松启动 jupyter notebook。
   **export PATH=$PATH:~/.local/bin**
4.  导出路径后，我们可以通过给出以下命令来检查是否已正确安装 -
   **jupyter notebook**

到目前为止，我们的 Jupyter Notebook 和 Python 安装一切正常。接下来我们要做的就是下载 Spark 并将其与 Python 连接。所以让我们继续完成这个任务。

可以执行以下步骤将 Spark 与 Python 连接并使其一起运行。

1.  我们需要首先在我们的机器上安装 Java。为此，我们可以在终端中给出以下命令。
   **sudo apt-get update**
   **sudo apt-get install default-jre**
   然后我们可以通过给出以下命令来检查 Java 是否已正确安装 -
   **java -version**
2.  Java 成功安装后，我们继续安装 Scala。我们可以通过给出以下命令来完成 -
   **sudo apt-get install scala**
   然后我们可以通过给出以下命令来检查 Scala 是否已正确安装 -
   **scala -version**
3.  我们需要做的下一件事是安装一个名为 py4j 的库，它将 Java 和 Scala 与 Python 连接起来。我们可以给出以下命令来安装 py4j -
   **pip3 install py4j**
4.  最后，我们准备好安装 Spark 和 Hadoop。为此，我们可以访问 Spark 网站 [https://spark.apache.org/](https://spark.apache.org/) 并点击下载部分。在这个下载页面，我们可以选择一个稳定的 Spark 发布版本，包类型选择为“Pre-built for Apache Hadoop 2.7”，并将其下载到我们的计算机。
5.  Spark 和 Hadoop 包下载到我们的计算机后，我们可以将其移动到主文件夹以便轻松访问。接下来，我们将解压缩存档或 tgz 文件。我们可以通过提供以下命令来完成 -
   **sudo tar -zxvf downloaded_spark_filename**
   **示例 - sudo tar -zxvf spark-2.4.5-bin-hadoop2.7.tgz**
   这将解压缩 Spark 文件并提供我们需要使用的文件夹。
6.  接下来，我们必须将 Python 与 Spark 连接起来。为此，我们将提供以下命令 -
   **export SPARK_HOME='home/ubuntu/spark-2.4.5-bin-hadoop2.7'**
   注意：Spark 文件名可能会根据我们下载的版本而变化。请确保提供正确的文件名。我们在此处提供的文件名是上一步骤 5 中提取的文件夹名称。
   **export PATH=$SPARK_HOME:$PATH**
   注意：这基本上是告诉系统在哪里找到 Spark Home 并将其设置到路径中。
   **export PYTHONPATH=$SPARK_HOME/python:$PYTHONPATH**
7.  最后，为了连接并使用 jupyter notebook 进行 Spark 工作。我们必须提供一些额外的命令，如下所示 -
   **export PYSPARK_DRIVER_PYTHON="jupyter"**
   **export PYSPARK_DRIVER_PYTHON_OPTS="notebook"**
   **export PYSPARK_PYTHON=python3**

瞧！我们的安装过程全部完成了。

注意：通常 Spark 文件夹会被锁定，我们可能会遇到一些权限问题，因此为了修复在使用 jupyter notebook 进行 Spark 工作时可能出现的任何权限问题。为此，我们将更改这些文件夹的访问权限，我们可以通过给出以下命令来完成 -

1.  **sudo chmod 777 spark-2.4.5-bin-hadoop2.7**
    语法 – sudo chmod 777 file_name_of_permissionChangeItem。确保文件名与我们安装的 Spark 版本一致。
2.  **cd spark-2.4.5-bin-hadoop2.7/**
    **sudo chmod 777 python**
    **cd python/**
    **sudo chmod 777 pyspark**

现在，让我们通过导航到 Spark 安装文件夹下的 python 目录并打开 jupyter notebook，然后在那里导入 pyspark 来进行最终的成功检查。

为此，我们可以这样做 -

1.  打开终端，导航到 Spark 文件夹下的 python 目录。
    **cd spark-2.4.5-bin-hadoop2.7/python**
2.  然后通过给出以下命令打开 jupyter notebook -
    **jupyter notebook**
3.  jupyter notebook 打开后，在 jupyter 主页中点击“新建”并创建一个新的 Python 3 notebook。
4.  然后在单元格中，输入以下命令并执行它。
    **import pyspark**

**一旦 pyspark 成功导入，我们的安装就完成了。就是这样，我们做到了。我们已经成功安装了 Spark，准备好开始使用 Spark 进行工作了。**

注意：将来任何时候安装后，如果我们想使用 pyspark 和 jupyter，我们只需遵循上面显示的 4 个简单步骤即可。

目前，我们能够通过导航到 Spark 安装文件夹下的 python 文件夹，然后从该位置启动终端并从这里打开 jupyter notebook 来导入 pyspark。但这是一个繁琐的方法，所以让我们简化它，使其能够从任何地方导入 pyspark，无论我们处于哪个目录。为此，我们必须执行以下几个步骤 -

1.  为了更容易找到我们的 Spark，我们必须安装一个名为 findspark 的库，可以使用以下命令完成 -
    **pip3 install findspark**
2.  接下来，我们使用 findspark 连接到我们已安装的 Spark。为此，我们需要获取 Spark 安装的完整路径。我们可以使用以下命令完成 -
    **cd spark-2.4.5-bin-hadoop2.7/**
    要获取完整路径，我们可以使用以下命令 -
    **pwd**
    执行此命令后，我们可以获得完整路径，它看起来像‘home/your_username/ spark-2.4.5-bin-hadoop2.7’。我们必须复制这个完整路径。
3.  接下来，让我们通过给出以下命令导航回主目录 -
    **cd**

### 2.2 Spark on Databricks Notebook 系统

Databricks 提供了运行在 Amazon Web Services 之上的集群。

它是一个基于 Web 的平台，用于处理 Spark，并提供了已经设置好的 Notebook 系统的便利性，该系统能够快速添加文件，无论是来自我们的本地存储还是 Amazon S3 等。

我们将用于学习的 Databricks 版本是 Databricks 社区版。这个社区版提供了 6GB 的集群大小，足以满足我们的学习需求，并且后续可以根据我们的需要进行扩展。

Databricks 的设置是设置和开始使用 Spark 的最快、最简单的方式。此外，由于它是一个基于 Web 的平台，可以随时随地访问。

现在让我们看看如何设置 Databricks 账户，以及如何设置我们的 pyspark 和如何上传数据以便在我们的集群中访问它。

#### 2.2.1 设置我们的 Databricks 账户

- 1. 首先，我们必须注册 Databricks 以访问社区版，这可以通过访问网站 [https://databricks.com/try-databricks](https://databricks.com/try-databricks) 并提供一些基本信息来完成，例如我们的姓名、电子邮件 ID 等，这些信息稍后将用于登录 Databricks 平台。
- 2. 一旦我们点击注册按钮，我们将收到一封确认邮件，用于使用 Databricks，该邮件将发送到注册时提供的电子邮件 ID。在这封确认邮件中，会有一个超链接，用于确认我们的电子邮件或身份，并将我们带到 Databricks 平台。
- 3. 就这样，我们已经准备好使用 Databricks 了。此外，下次我们想要登录时，只需访问 Databricks 登录页面，输入我们的凭据即可继续我们的工作。

#### 2.2.2 设置 Spark 并将一些数据上传到 Databricks 中的集群

- 1. 一旦我们登录到 Databricks 并位于主页，我们将能够查看一些精选的 Notebook 和一些文档，我们可以浏览这些内容。但目前，为了设置和使用我们的 Spark，我们需要首先创建一个集群。
- 2. 为了创建一个集群，我们需要转到“新建”部分并点击“集群”选项。将加载一个新的网页，我们需要在其中填写一些详细信息，例如我们想要标识集群的集群名称，以及我们想要使用的 Apache Spark 版本。其余的可以保持不变，然后我们可以点击“创建集群”按钮。我们的集群将被创建。
- 3. 一旦我们创建了集群，大约需要一分钟左右的时间才能使其进入运行状态。一旦它获得运行状态，我们可以转到 Databricks 主页，并从“新建”部分点击“Notebook”选项。这将提示我们为新的 Notebook 命名，并选择我们偏好的语言，对于语言，我们可以选择 python，因为我们将使用 python 进行工作。它还会询问我们想要使用的集群，在这里我们可以选择我们在上一步中创建的集群。最后，点击“创建”按钮。
- 4. 点击创建后，它将为我们创建一个 Notebook，并将我们重定向到我们的 Notebook。为了检查我们是否正确设置了所有内容，并查看一切是否正常工作并准备就绪，我们尝试在这里导入我们的 pyspark，为此，我们可以在 Notebook 单元格中输入命令 – ‘import pyspark’，然后通过按 Shift+Enter 或点击该单元格对应的播放按钮来执行它。
- 5. 一旦我们的 pyspark 成功导入，我们就可以继续了，我们的设置也就成功了。
- 6. 为了使用 Spark，我们需要在 Databricks 平台中有一些数据，因此让我们快速尝试导入一些数据并在我们的 Notebook 中使用它，为此，我们可以点击菜单栏中的“表”选项，然后点击“创建表”。“创建表”将提示我们选择数据源，我们需要从中获取或上传数据，选项可能包括文件、S3 等。由于我们想从本地机器加载数据，我们选择“文件”选项，浏览本地的数据文件，然后点击上传。
- 7. 上传完成后，我们有一个预览数据/表的选项，点击“预览表”后，我们需要为其提供一个表名，选择文件类型，然后点击“创建表”按钮。
- 8. 由于我们的表已创建，现在让我们在 Notebook 中访问这些数据。为此，我们可以打开我们创建的 Notebook，并在其单元格中提供以下脚本并执行它，以使用创建的表数据创建一个 DataFrame。

```
our_dataframe=sqlContext.sql("SELECT * FROM created_tablename")
```

然后我们可以通过输入脚本并执行它来查看数据：

```
our_dataframe.show()
```

是的，我们已经完成了所有的安装方法。我们可以选择其中任何一种，它们在我们的 Spark 之旅中都能正常工作。第一种方法有点长，但我们将所有内容都放在本地，并且数据或集群大小不受限制，这种方法非常有用，因为我们可以从头开始学习设置我们的工作环境。

而 Databricks 方法设置起来超级简单快捷，我们无需担心安装各种库等，因为它已经存在，它也可以随时随地访问，因为它提供了一个 Web 界面，但由于我们使用的是社区版，数据大小或集群大小是有限的。

现在，我们已经准备好了工作环境。在下一章中，我们将通过快速浏览 Python 基础知识来完善我们的 Python 知识，这将帮助我们提升和加速 Spark 的学习。

# 第三章

## Spark 的 Python 基础知识

由于我们将使用 Python 学习 Spark，我们将快速复习我们的 Python 知识，并学习一些 Spark 所需的 Python 基础知识。本章更像是一个 Python 速成课程。本章将有助于提高我们学习 Spark 的速度，我们将能够非常轻松地掌握接下来的主题。

对于本章学习 Python，我们可以使用 Jupyter Notebook 或者我们计算机上已经安装的任何其他 IDE。但由于我们在上一章已经在我们的 Ubuntu 虚拟机上安装了 Jupyter Notebook，我们可以使用它。

### 3.1 Python 基础

在本节中，我们将快速浏览一些 Python 的基本概念，这些概念在我们的学习旅程中处理各种脚本时会派上用场。

#### 3.1.1 Python 中的数字、字符串和类型转换

在 Python 中，对于数值，主要有 3 种数据类型，它们是 ‘int’、‘float’ 和 ‘complex’。其中 ‘int’ 数据类型用于存储整数值，‘float’ 用于存储小数值，‘complex’ 用于存储复数值。

我们主要在脚本中使用 ‘int’ 和 ‘float’ 数据类型。所有的数值运算，如加法、乘法等都保持不变。它还执行隐式转换，即当尝试将一个 int 与一个 float 相加时，它会隐式地将值转换为 float。

在编写复杂脚本并处理多个对象或变量时，在某些时候我们需要知道该变量的类型，以便执行某些操作。为此，我们可以使用 type 函数。

- type() – 这个方法给我们变量的类型，无论是整数、浮点数等。

让我们快速查看一个脚本，其中我们生成一个随机整数，检查其数据类型，并与一个小数执行加法操作，同时也检查其类型。

#### 3.1.2 Python中的列表与字典

Python中的**列表**与其他编程语言中的数组大同小异，它是一个包含各种对象的有序且不可变的集合。列表使用方括号创建或书写。

示例：myfirstlist = ["Spark","is number",1]

列表中的元素可以通过从0开始的索引号来访问。它还支持负索引，以便轻松访问列表末尾的元素。

示例：print(myfirstlist[0]) #输出为 Spark
print(myfirstlist[-1]) #输出为 1

列表中的元素值可以通过赋值操作轻松修改。这可以通过引用索引号并提供新值来完成。

列表提供了多种非常有用的方法。以下列举了其中几种：

- len() – 确定列表包含多少个项目。
- append() – 用于在列表末尾添加一个项目。
- insert() – 用于在指定索引处添加一个项目。
- remove() – 用于移除一个指定的项目。
- pop() – 用于通过指定项目索引来移除项目。

为了理解上述方法的使用并熟悉列表，我们可以查看下面的代码片段。

```python
#代码片段 5
ourFirstList = [1,5.5,"Apache",["Spark",7]]
print(ourFirstList)
ourFirstList[1] = ourFirstList[1]+2
print(ourFirstList)
ourFirstList.append("Appended To Our List")
print(ourFirstList)
ourFirstList.insert(1,"I like to skip the queue")
print(ourFirstList)
print(len(ourFirstList)) #打印当前列表的长度
ourFirstList.remove(1) #这会移除值为1的项目，而不是索引为1的项目
print(ourFirstList)
print(len(ourFirstList)) #打印当前列表的长度
ourFirstList.pop(1) #这会移除索引为1的项目，即7.5
print(ourFirstList)
print(ourFirstList[2][0]) #访问我们列表中的列表值
for x in ourFirstList:
    print(x) #遍历我们的列表
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%205.ipynb

上述代码片段的输出为：

```
[1, 5.5, 'Apache', ['Spark', 7]]
[1, 7.5, 'Apache', ['Spark', 7]]
[1, 7.5, 'Apache', ['Spark', 7], 'Appended To Our List']
[1, 'I like to skip the queue', 7.5, 'Apache', ['Spark', 7], 'Appended To Our List']
6
['I like to skip the queue', 7.5, 'Apache', ['Spark', 7], 'Appended To Our List']
5
['I like to skip the queue', 'Apache', ['Spark', 7], 'Appended To Our List']
Spark
I like to skip the queue
Apache
['Spark', 7]
Appended To Our List
```

这无疑会让我们对Python中的列表有很好的理解和牢固的掌握。

接下来，我们将看到另一种相当著名、广泛使用且功能非常强大的数据类型，那就是Python字典。

**字典**是一个键值对的集合，它是无序的、可变的，并且是索引的。它们通常使用花括号表示。

语法 – dictionary_name = { key:value }

示例：myFirstDictionary = { “Google”:”Chrome”, “Mozilla”:”Firefox”}

我们可以通过在方括号内引用其键名，或者使用get()方法（两者结果相同）来轻松访问字典的元素。

```python
示例：value_from_reference = myFirstDictionary[“Google”]
        value_from_get = myFirstDictionary.get(“Google”)
```

两者都将为我们获取值，在本例中是Chrome。

我们也可以通过引用其键名来更改或修改任何值，如下所示。

现在，让我们快速浏览一下字符串数据类型、其方法和用途。Python中的字符串被单引号或双引号包围。Python中的字符串是数组，其字符可以通过方括号并传递要访问的元素的索引来访问。

由于字符串是基于数组的，我们可以通过提供以起始索引和结束索引形式表示的范围（用冒号分隔）来轻松执行字符串切片，以返回子字符串或字符串的一部分。

对字符串执行的一些重要方法包括：

- len() – 返回特定字符串的长度。
- split() – 如果找到作为参数传递给split方法的分隔符或定界符的实例，则将字符串分割成子字符串。
- replace() – 用另一个字符串替换一个字符串，其中要替换的字符串和替换它的字符串作为参数传递给该方法。

现在让我们看一个使用这些方法的示例脚本，以便我们理解如何使用它们。

```python
#代码片段 2
text = "Apache Spark is Awesome"
sliced_text = text[7:12]
print(sliced_text)
length_text=len(text)
print(length_text)
replaced_text = text.replace("Awesome","Fast and Easy")
print(replaced_text)
split_text = text.split("is")
print(split_text)
string_present = "Spark" in text
print(string_present)
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%202.ipynb

```
Spark
23
Apache Spark is Fast and Easy
['Apache Spark ', ' Awesome']
True
```

split方法的输出给我们一个列表，我们将在下一节学习，但列表的值可以通过索引访问并赋值给变量。此外，“in”运算符对于检查子字符串是否存在于字符串中非常有用，并根据子字符串的存在返回true或false。

最后，在字符串的上下文中，我们将介绍一个重要的函数或方法，称为format方法。format方法接受给定的参数，对其进行格式化，并将它们放置在字符串中指定占位符{}的位置。

下面的代码片段将帮助我们更好地理解字符串格式化。

```python
#代码片段 3
text = "Apache {} is {}"
formatted_text = text.format("Spark","Super")
print(formatted_text)
new_text = "{y} is {x}"
new_formatted_text = new_text.format(x="Fun", y="Learning")
print(new_formatted_text)
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%203.ipynb

```
Apache Spark is Super
Learning is Fun
```

我们可以注意到，在第一次使用中，我们只是使用了format而没有指定特定顺序，在第二次使用中，我们将其赋值给变量，然后按照变量的顺序提供占位符。当格式参数是变量时，我们也可以在占位符内使用从索引0开始的数字。示例 – text = “Apache {0} is {1}”.format(x,y)

值得注意的是，我们可以通过将变量或值本身包含在数据类型中来显式地将一种数据类型转换为另一种数据类型。下面的示例代码片段展示了这一点：

```python
#代码片段 4
float_to_integer = int(2.8) #将浮点值2.8转换为整数
print(type(float_to_integer)) #检查更新后的类型
string_to_float = float("4.2") #将字符串值“4.2”转换为浮点数
print(type(string_to_float)) #检查更新后的类型
integer_to_string = str(5) #将整数值5转换为字符串
print(type(integer_to_string)) #检查更新后的类型
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%204.ipynb

```
<class 'int'>
<class 'float'>
<class 'str'>
```

现在我们对如何处理数字、字符串和变量，以及如何使用各种方法等有了很好的了解。接下来我们将学习Python中的列表。

```python
#代码片段 1
import random #导入random库以生成随机数
x = random.randrange(1,10) #生成1到10之间的随机数
print(x) #打印生成的值
print(type(x)) #打印生成值的类型
y = x + 2.5 #将生成的值与小数值相加
print(y) #打印和值
print(type(y)) #打印和值的类型
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%201.ipynb

```
5
<class 'int'>
7.5
<class 'float'>
```

#### 3.1.3 Python中的元组与集合

**元组**是一个由有序且不可更改的元素或项目组成的集合。元组用圆括号表示和书写，其中的元素用逗号分隔。

元组元素的访问方式与列表类似。也就是说，我们可以通过在方括号内引用索引号来访问元组项目。

示例：`myFirstTuple = ("Apache", "Spark", "Hadoop", "ML")`

`print(myFirstTuple[1])`

输出结果为：Spark。

由于元组是不可更改或不可变的，我们无法直接向其中添加或删除元素或项目。因此，要向元组中添加或删除元素，我们需要先将其显式转换为列表，进行所需的更改，然后再将其转换回元组。下面的代码片段展示了这种转换的一个例子。

此外，元组有两个内置方法可以使用。

- `index()` – 它在元组中搜索指定的值，并返回该值在元组中被找到的位置。
- `count()` – 它返回指定值在元组中出现的次数。
- `len()` – 它返回元组的长度或元组中的项目数。

我们将通过下面的代码片段来更好地理解如何使用元组。

```python
#Code Snippet 7
myFirstTuple = ("Apache","Spark","Hadoop","ML")
print(myFirstTuple)
print(myFirstTuple[1])
#Adding a value to the tuple using list
temporary_list = list(myFirstTuple)
temporary_list.append("Spark")
modified_tuple = tuple(temporary_list)
print(modified_tuple)
print(len(modified_tuple)) #returns the number of elements in the tuple
print(modified_tuple.index("ML")) #returns the index of ML in the tuple
print(modified_tuple.count("Spark")) #returns the number of times the element Spark is present in the tuple
```

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%207.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%207.ipynb)

```
('Apache', 'Spark', 'Hadoop', 'ML')
Spark
('Apache', 'Spark', 'Hadoop', 'ML', 'Spark')
5
3
2
```

有了这些知识，我们将能够理解并轻松地使用元组。

接下来，我们将快速了解如何在Python中使用集合。

Python中的**集合**是一个由无序且无索引的元素组成的集合。它们用花括号表示和书写。

示例：`myFirstset = {1, 3, 5, 7}`

由于集合是无序的，因此没有确定的索引，我们无法通过索引直接访问集合的元素。

但是，我们可以通过使用‘for’循环遍历集合，并使用“in”运算符检查元素是否在集合中，来检查一个元素是否存在于集合中。下面的代码片段展示了这一点。

此外，一旦创建，我们就无法更改或修改集合的任何项目或元素，但可以向现有集合添加值。

要向集合中添加项目或元素，我们可以使用`add()`方法或`update()`方法。`add()`方法允许我们只向集合中添加一个元素，而`update()`方法允许我们向集合中添加多个项目。

在集合上下文中使用的一些重要方法是：

- `add()` –
- `update()` –
- `len()` –
- `discard()` –

下面的代码片段演示了这些方法在集合上的使用：

```python
#Python Snippet 8
myFirstSet = {1,3,5,7}
print(myFirstSet)
myFirstSet.add(9) #adding a single item
print(myFirstSet)
myFirstSet.update([11,13,15]) #adding a multiple items
print(myFirstSet)
myFirstSet.discard(15) #discarding a specific item
print(myFirstSet)
print(len(myFirstSet)) #returning the length of the set
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%208.ipynb

```
{1, 3, 5, 7}
{1, 3, 5, 7, 9}
{1, 3, 5, 7, 9, 11, 13, 15}
{1, 3, 5, 7, 9, 11, 13}
7
```

这让我们对集合有了更好的理解和基本用法。

### 3.2 控制Python中的执行流程

在本节中，我们将了解如何使用Python中各种内置的流程控制语句（如“if else”语句、“while”和“for”）来重定向Python脚本中的控制流。根据某些条件，流程会以各种方式进行改变。

我们还将了解Python中可用的各种运算符，以便对值和变量执行复杂操作。

#### 3.2.1 Python中的运算符

Python为我们提供了多种运算符，这些运算符在对变量执行操作和编写复杂逻辑时非常有用。

Python中一些重要的运算符是：

- **算术运算符** –
  算术运算符基本上用于对变量的数值执行一些数学运算。它将根据所使用的运算符计算变量的值。
  一些算术运算符是：
  - `+` - 加法
  - `-` - 减法
  - `*` - 乘法
  - `/` - 除法
  - `%` - 取模（用于获取余数）
  - `**` - 指数（用于获取幂值）
  - `//` - 整除（用于获取四舍五入到最接近整数的结果）

- **赋值运算符**
  赋值运算符用于为变量赋值。
  主要的赋值运算符是“=”运算符，它用于为变量赋值。
  将值7赋给x的示例，我们写成`x=7`。
  赋值运算符“=”可以与其他运算符（如算术运算符和位运算符）一起使用。也就是说，如果对同一个变量执行任何涉及算术运算符或位运算符的赋值操作，我们可以使用赋值运算符的简写形式来执行相同的操作。
  例如，如果我们想执行`x = x + 3`，我们可以简单地写成`x += 3`，这等同于写`x = x + 3`。
  下面展示了一些相同的例子，其中`x=7`：
  - `*=` `x=x*5` (结果 = 35) `x*=5` (结果 = 35)
  - `%=` `x=x%5` (结果 = 2) `x%=5` (结果 = 2)
  - `/=` `x=x/5` (结果 = 1.4) `x/=5` (结果 = 1.4)
  - `//=` `x=x//5` (结果 = 1) `x//=5` (结果 = 1)
  - `**=` `x=x**5` (结果 = 16807) `x**=5` (结果 = 16807)
  - `&=` `x=x&5` (结果 = 5) `x&=5` (结果 = 5)
  - `|=` `x=x|5` (结果 = 7) `x|=5` (结果 = 7)
  - `^=` `x=x^5` (结果 = 2) `x^=5` (结果 = 2)

- **比较或关系运算符**
  比较运算符，顾名思义，用于比较两个值，并在根据我们使用的比较运算符类型比较或检查值后，产生一个True或False条件。
  各种类型的比较运算符是：
  - `==` - 等于 (`x==y`) 检查x和y是否相等
  - `!=` - 不等于 (`x!=y`) 检查x和y是否不相等
  - `>` - 大于 (`x>y`) 检查x是否大于y
  - `<` - 小于 (`x<y`) 检查x是否小于y
  - `>=` - 大于或等于 (`x>=y`) 检查x是否大于或等于y。
  - `<=` - 小于或等于 (`x<=y`) 检查x是否小于或等于y。

- **逻辑运算符**
  逻辑运算符通常用于组合条件语句。它们根据所使用的逻辑运算符，通过检查两个或多个表达式的逻辑正确性来产生true或false。简单来说，它检查两个表达式是否满足逻辑条件。

## 3.2.1 Python 中的逻辑运算符

Python 中的逻辑运算符如下：

- **and** –
  如果两个语句或表达式都为真，则返回 True。例如，`(5>2) and (7==7)`，这是一个包含“and”运算符的表达式，由于两个条件都满足，即`(5>2)`和`(7==7)`都为真，因此结果为 True。
- **or** –
  如果至少一个语句或表达式为真，则返回 True。例如，`(10>100) or (2>1)`，结果为 True，因为至少有一个语句`(2>1)`为真，即使`(10>100)`的结果为 False。
- **not** –
  返回表达式计算结果的相反值。即“not”用于直接反转结果。
  例如，`not((5>2) and (7==7))`，如前所述，表达式`(5>2) and (7==7)`的结果为 True，但将其与 not 运算符一起使用时，最终输出结果为 False，因为“not”运算符将结果反转为 False。

##### 位运算符

位运算符用于比较或对二进制格式的值执行操作。
例如，`x= 7` 和 `y =5`，那么在执行位运算符时，x 的值被视为 111，y 的值被视为 101，这正是它们的二进制表示。
一些重要的位运算符如下：

- **& (按位与)** –
  如果两个位都为 1，则计算结果为 1。
  例如，当 `x = 7` 和 `y =5` 时，`z=x&y`。这里 z 的结果为 5，其背后的逻辑是，它将 7 视为 111，5 视为 101，执行按位与操作，结果位为 101，即 5。
- **| (按位或)** –
  如果至少一个位等于 1，则计算结果为 1。
  例如，当 `x = 7` 和 `y =5` 时，`z=x|y`。这里 z 的结果为 7，其背后的逻辑是，它将 7 视为 111，5 视为 101，执行按位或操作，结果位为 111，即 7。
- **^ (按位异或)** –
  如果两个位中只有一个为 1，则计算结果为 1。
  例如，当 `x = 7` 和 `y =5` 时，`z=x^y`。这里 z 的结果为 2，其背后的逻辑是，它将 7 视为 111，5 视为 101，执行按位异或操作，结果位为 010，即 2。

##### 成员运算符

成员运算符用于检查序列中的成员资格，例如字符串、列表或元组。
如果找到指定的成员，则结果为 True，否则返回 False。
成员运算符的类型：

- **in** –
  如果在序列中找到指定的变量，则返回 True。
- **not in** –
  如果在序列中未找到指定的变量，则返回 True。

例如，考虑一个列表 `prime_numbers=[1,3,5,7]` 和变量 `x = 7`，我们可以使用成员运算符“in”来检查 7 是否存在于列表中。我们可以如下使用“in”运算符：

```python
z = x in prime_numbers
```

这将导致 z 的值为 True，因为值 x 存在于 prime_numbers 列表中。

#### 3.2.2 if、if else 和 elif

if 语句通常用于根据比较和逻辑运算符检查条件，执行流程将根据这些 True 或 False 条件的结果进行切换。

通常，if 语句包含一些逻辑或指令，用于在条件为 True 或 False 时执行，因此它基本上根据条件本身来确定或决定是否执行某些指令集。

if 语句有几种变体，它们是：

- **if (简单 if)** –
  用于在单个条件检查时执行一组指令，因此如果条件满足，则执行指令，否则它将跳过“if”语句块并执行下一条语句。
- **if else** –
  用于在单个条件检查时执行一组指令，如果条件结果为 True，则执行写在 if 块中的一组语句，如果条件结果为 false，则执行写在 else 块中的语句。它基本上是“如果不是这个，那么就是那个”类型的行为。
- **elif** –
  用于在多个条件检查时执行一组指令，可以在“elif”中指定多个条件，流程会一直进行直到条件满足，一旦条件满足，就执行该 elif 块中的一组指令，然后控制从整个 elif 梯子返回。如果没有条件满足，则执行默认的 else 块。
- **嵌套 if** –
  我们可以在另一个 if 语句中包含一个或多个 if 语句，这种类型的语句称为嵌套 if 语句。

```python
#Code Snippet 9
x = 50
y = 70
if x < y:  #Simple if
    print("Simple if Executed")
if x > y: #if else
    print("if block in if-else Not Executed")
else:
    print("else block in if-else Executed")
if x > y: #elif ladder
    print("if block in elif Not Executed")
elif x > 20 and y==70:
    print("first elif Executed")
elif x == 50 and y >50:
    print("second elif is Not reached")
else:
    print("if no elif condition true then Executed")
if y > x: #nested if
    print("I am in the first if")
    if x!= 70 and (y+10)==80:
        print("I am in the second if")
        if (x+y) == 120:
            print("Am I nested?, Oh Yes I am!")
        else:
            print("Nested if-else")
    else:
        print("Where am I?")
else:
    print("I am not here")
```

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%209.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%209.ipynb)

输出：
```
Simple if Executed
else block in if-else Executed
first elif Executed
I am in the first if
I am in the second if
Am I nested?, Oh Yes I am!
```

#### 3.2.3 使用 While 循环

While 循环用于在指定条件为 True 时执行一组语句。

当我们需要一遍又一遍地执行同一组语句，并且我们有一个明确的停止条件时，那么我们可以毫无疑问地使用 while 循环。

我们还可以使用 break、continue 和 else 等方法来改变 while 循环的流程。

Break 语句用于突然停止迭代并将控制移出循环，然后执行下一行语句。

Continue 语句用于跳过当前迭代，但控制仍在循环中保持活动，直到条件满足。

Else 语句用于在条件不再为真时执行一组语句。

```python
#Code Snippet 10
print("--Use of Break in While-")
value = 1
while value < 5:
    print(value)
    if value == 2:
        break
    value += 1
print("--Use of Continue and Else in While-")
i = 0
while i < 6:
    i += 1
    if i in [1,2,5,6]:
        continue
    print(i)
else:
    print("While loop successfully executed")
```

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2010.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2010.ipynb)

输出：
```
--Use of Break in While-
1
2
--Use of Continue and Else in While-
3
4
While loop successfully executed
```

#### 3.2.4 使用 For 循环

For 循环通常用于遍历序列，如列表、字典、字符串等。

使用“for”循环，我们可以编写对序列中每个元素执行的语句或指令。

假设我们没有现成的序列，在这种情况下，我们可以使用 range() 函数快速生成一个序列并执行一些“for”循环操作。

range() 函数返回一个数字序列，默认从 0 开始，到指定的数字（停止值）结束。它还将值递增 1。需要注意的是，指定的结束数字（停止值）不会被包含在内，因为它从 0 开始。

range() 函数也可以从指定的数字（开始）开始，到指定的数字（停止）结束，并且我们还可以通过将数字作为第三个参数来递增序列中的元素。

##### 语法 – range(start, stop, increment_value)

示例：`range(3)` 结果为 – `[0,1,2]`
`range(2,7,2)` 结果为 – `[2,4,6]`

正如我们在 while 循环部分看到的 break、continue 和 else 语句的用法，我们也可以在“for”循环的上下文中使用它们。

另一个方便的语句是 pass 语句。pass 语句实际上什么都不做，但它可以作为平滑过渡的桥梁，并且也有助于提高脚本的可读性。pass 语句的一个主要用途是在“for”循环的上下文中，“for”循环的主体不能为空，否则会抛出错误，因此在这里使用 pass 语句可以避免此类错误。需要注意的是，pass 语句也可以与“if”和“while”迭代一起使用，以解决上述问题。

```python
#Code Snippet 11
out=[]
for me in range(5,15,2): #using the range function
    out.append(me)
    print("---")
    for values in out: #nesting the for loop
        pass #Will do nothing
    else:
        print(out) #Will execute always after the for loop
```

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2011.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2011.ipynb)

输出：
```
---
[5]
---
[5, 7]
---
[5, 7, 9]
---
[5, 7, 9, 11]
---
[5, 7, 9, 11, 13]
```

现在我们已经熟悉了使用各种构造和方法来控制和决定执行流程。

接下来，我们将了解如何使用 Python 编写用户定义的函数，以便我们可以重用代码、提高代码可读性，并为我们的程序带来模块化。调试代码也会变得更容易，并提升我们的代码编写技能和效率。在下一节中，我们还将了解如何使用 Lambda 函数、迭代器和一些列表推导式。

### 3.3 Python中的函数、Map、Filter、Reduce与列表推导式

本节我们将了解最重要且非常常用的用户自定义函数，并学习如何在脚本中使用Map、Filter、Reduce操作以及列表推导式。

#### 3.3.1 用户自定义函数

函数就像一段执行特定操作或动作的代码块。我们可以在需要时随时调用它，并且可以根据需要调用任意多次。这使得函数具有可复用性，我们无需一遍又一遍地编写相同的指令集，从而避免了代码冗长、调试困难以及程序模块化程度降低的问题。

我们还可以向函数传递参数、实参或数据。通过传递参数并让函数返回值，我们可以使函数更加动态并提高其效率。

我们可以使用“def”关键字来创建函数。即“def”关键字后跟函数名、其参数和函数体。

示例：def myFirstFunction():
    print(“First Function”)

我们编写的函数可以通过在脚本中直接写出函数名（如myFirstFunction()）来轻松调用。

我们还可以向函数传递实参，实参在函数名后、括号内指定。我们可以通过用逗号分隔来添加任意数量的实参。默认情况下，函数必须使用正确数量的实参调用，即如果我们在函数定义中指定了2个参数，那么在调用函数时就必须传递2个实参。

假设我们不知道会传递多少个实参给我们的函数，在这种情况下，我们可以在函数定义中的参数名前使用*或**。通过向参数传递*或**，函数将分别接收一个实参元组或一个实参字典，并可以相应地访问其中的项目。

此外，还可以使用默认参数，即当我们调用函数时不传递实参，它不会报错，而是会采用我们在函数定义中提供的默认参数值。

下面的代码片段将帮助我们更好地理解函数的工作原理。

```
#Code Snippet 12
#Simple function with default parameter
def myFirstFunction(name="Master"):
    '''Doc Strings can be passing using the triple quotes'''
    print("Welcome "+name)
myFirstFunction("Thanos")
myFirstFunction()
```

```
#Functions with Unknown number of Keywords using * and **
def unknownParameters_1(*args): #args in the form of list
    print("First Car {} and Last Car {}".format(args[0], args[-1])) #negative indexing to fetch last element of list
unknownParameters_1("Pajero","Cayenne","Aventador")

def unknownParameters_2(**args): #args in the form of dictionary
    print("Manufacturer Name is {} and Car Name is {}".format(args["manufacturer"],args["car"]))
unknownParameters_2(manufacturer="Porsche",car="Cayenne",seating_capacity=5)
```

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2012.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2012.ipynb)

Welcome Thanos
Welcome Master
First Car Pajero and Last Car Aventador
Manufacturer Name is Porsche and Car Name is Cayenne

#### 3.3.2 Lambda函数

Lambda函数类似于普通函数，但没有名称，它更像一个匿名函数。它可以接受任意数量的参数，但只能有一个表达式。

Lambda函数的**语法** – **lambda arguments: expression**

Lambda函数非常高效，其卖点在于它可以轻松地在另一个函数内部使用。所以它基本上就像在函数内部拥有一个匿名函数。

我们可以通过下面的代码片段来更好地理解Lambda函数的使用。

```
#Code Snippet 13
#Simple Lambda Function
multiply = lambda a, b : a * b
print(multiply(5, 7))
#Lambda Function within a normal function
def myAdditionFunctionWithLambda(add):
    return lambda val: val+add
square_result=myAdditionFunctionWithLambda(2)
print(square_result(5))
```

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2013.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2013.ipynb)

35
7

#### 3.3.3 map()、filter()和reduce()

**map()函数** – Map函数用于将一个序列应用到一个函数上。也就是说，它接受一个函数作为其第一个参数，并接受一个序列（如列表）作为其第二个参数，然后将定义的函数应用于序列的每个元素。

我们也可以利用lambda函数来执行map()操作。

**语法** - resulting_map = map(function , sequence)

map()函数也可以同时应用于多个列表或元组。但为了做到这一点，所有列表或元组必须具有相同数量的元素。

下面的代码片段展示了map()函数的使用：

```
#Code Snippet 14
#converting Celsius to Fahrenheit
Celsius = [40, 33.2, 35.3, 41.8, 30.1]
Fahrenheit = map(lambda x: (float(9)/5)*x + 32, Celsius)
print(list(Fahrenheit))

#mapping multiple lists
list_1 = [5,10,15,20]
list_2 = [1,3,5,7]
list_3 = [2,4,6,8]
print(list(map(lambda x,y:x*y,list_1,list_2)))
print(list(map(lambda x,y,z:(x+z)*y,list_1,list_2,list_3)))
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2014.ipynb

```
[104.0, 91.76, 95.53999999999999, 107.24, 86.18]
[5, 30, 75, 140]
[7, 42, 105, 196]
```

**filter()函数** – Filter函数顾名思义，用于从列表中过滤出所有函数返回True的元素。

**语法** – filter(function,list)

函数filter(F,L)需要一个函数F作为其第一个参数。函数F返回一个布尔值，即True或False。此函数将应用于列表L的每个元素，并且只有当函数F返回True时，该列表元素才会被包含在结果列表中。

我们可以通过下面的代码来理解filter()的使用：

```
#Python Snippet 15
numbers = [0,0,1,2,3,5,6,9,11,23,34,45,50,77]
#obtaining the odd numbers from the numbers list
odd_numbers = filter(lambda x: x % 2, numbers)
print(list(odd_numbers))
#obtaining the even numbers from the numbers list
even_numbers = filter(lambda x: x % 2 == 0, numbers)
print(list(even_numbers))
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2015.ipynb

[1, 3, 5, 9, 11, 23, 45, 77]
[0, 0, 2, 6, 34, 50]

**reduce()函数** – reduce()函数用于将一个函数逻辑连续地应用于列表的元素。

**语法 – reduce(function,list)**

reduce()函数最初接受列表的前两个元素，对这两个元素执行函数逻辑，然后将这两个元素的结果与列表的第三个元素一起再次执行函数逻辑，如此继续，直到处理完列表的最后一个元素。

假设我们有一个列表，L=[L1,L2,L3, ...... ,Ln]，reduce(F,L)的工作方式如下：

- 首先，列表L的前两个元素将被应用于函数F，即F(L1,L2)。在此阶段，reduce()所操作的列表可以看作是：[ F(L1, L2), L3, ..., Ln ]
- 在下一步中，F将应用于前一步的结果和列表的第三个元素，即F(F(L1, L2),L3)。现在，列表可以看作是：[ F(F(L1, L2),L3), ..., Ln ]
- 类似地，这个过程持续进行，直到列表中的所有元素都被处理完毕，并返回函数‘F’的最终值作为reduce()的结果。

我们可以通过下面的代码来理解reduce()函数的工作原理和使用：

```
#Code Snippet 16
from functools import reduce #importing the reduce library
counting=reduce(lambda x, y: x+y, range(1,50))
print("Sum of numbers 1 to 50 is {}".format(counting))
multiplying=reduce(lambda x,y: x*y, [1,5,10])
print("Multiplied list result is {}".format(multiplying))
largest_in_list = lambda a,b: a if (a > b) else b
largest=reduce(largest_in_list, [100,101,155,122,210])
print("Largest element of list is {}".format(largest))
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2016.ipynb

Sum of numbers 1 to 50 is 1225
Multiplied list result is 50
Largest element of list is 210

#### 3.3.4 列表推导式

列表推导式帮助我们轻松创建列表。它由包含表达式的方括号组成，后跟一个“for”子句，然后是零个或多个“for或if”子句。表达式可以是任何东西，这意味着你可以在列表中放入任何类型的对象。

结果将是一个新列表，该列表是在后续的“for和if”子句上下文中对表达式求值的结果。

语法 – [expression for element in list if condition]

上述语法可以在不使用列表推导式的情况下实现，如下所示：

```
for element in list:
    if conditional:
        expression
```

如我们所见，上述形式相当冗长，我们必须先定义一个列表，然后将结果元素显式地追加到列表中。而通过使用列表推导式，我们可以直接将单行的列表推导式代码赋值给一个变量，它隐式地成为结果列表，因为列表推导式默认返回一个列表。现在，让我们通过下面的代码片段来看看如何在我们的脚本中使用列表推导式。

```
#Code Snippet 17
#Get the squares of elements in a list
#using the typical method
squares = []
for sq in range(5):
    squares.append(sq**2)
print(squares)

#using the List comprehensions
print("Squares using List Comprehensions - {}".format([sq**2 for sq in range(5)]))
```

Code – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2017.ipynb

```
[0, 1, 4, 9, 16]
Squares using List Comprehensions - [0, 1, 4, 9, 16]
```

至此，我们完成了Python基础知识的学习。我们现在将能够轻松理解和编写相当复杂的Python脚本。凭借这些Python知识，甚至足以理解和编写机器学习代码片段。

我们已经学习了大多数重要且常用的对象和方法。

接下来，我们将深入Spark的世界。在下一章中，我们将学习Spark的基础知识并进行一些Spark实践操作。

# 第四章
Spark之旅开始

终于，我们到了这里，我们已经为启动我们的Spark学习之旅做好了所有准备工作。我们已经了解了如何设置工作环境以支持Spark，并且也复习了Python技能，以便快速掌握脚本并轻松理解Spark主题。

在本章中，我们将熟悉各种Spark概念和特性，并主要关注Spark DataFrames的工作原理。

我们将广泛使用Spark DataFrames，以了解如何处理、组织和处理数据。同时，我们还将看到使用Spark DataFrames时可用的各种特性和操作。

## 4.1 Spark DataFrames基础

Spark DataFrames基本上用于存储一些数据。它确实以行和列的形式保存数据。每一列代表一个特征或变量，每一行代表一个单独的数据点。

Spark DataFrames能够处理各种数据源，这意味着它可以从多种来源（如csv、json等）输入和输出数据。我们还可以对数据执行各种转换，并收集结果以进行可视化、记录或其他处理。

为了开始使用Spark DataFrames，我们必须创建一个Spark会话。Spark会话就像是Spark应用程序的统一入口点，它提供了一种与各种Spark功能交互的方式。那么，让我们看看如何创建一个。

```
#Importing the Spark Session
from pyspark.sql import SparkSession

#Creating the Spark Session
spark = SparkSession.builder.appName('myFirstSparkSession').getOrCreate()
```

通过这种方式，我们可以创建一个Spark会话。并在我们的脚本中使用会话变量‘spark’。

接下来，让我们处理一些真实数据。为此，我们需要先读取一个数据集。为此，我们可以使用spark上下文中的read方法。我们还可以选择需要加载的数据集文件类型，为此，read方法提供了多种选项，如csv、json等。

我们可以加载计算机中存在的数据集文件，如下所示：

```
dataFrame_name = spark_session_variable.read.csv('filename')
```

示例：我们想加载一个名为employees.csv的csv文件，我们的会话变量是**spark**。那么，为了导入这个与我们的Jupyter笔记本或IDE位于同一目录的数据文件，我们写：

```
df = spark.read.csv('employee.csv')
```

可以使用read.csv()方法传递额外的参数，例如header和inferSchema。**header参数**接受True或False作为其值，如果给定True，它将把数据集的第一行视为其列标题或表头；如果给定False，它将不将其视为表头，而是将其视为其余数据。类似地，**inferSchema参数**也接受True或False值，如果给定True，它将根据数据集的列值识别并为DataFrame的列分配正确的数据类型；如果不给定，它通常会将所有DataFrame列视为字符串数据类型。

**示例：df = spark.read.csv('employee.csv',header=True,inferSchema=True)**

如果要导入的文件位于我们启动Jupyter笔记本或IDE的目录之外的其他位置，那么我们必须提供完整的文件名或文件的绝对路径。

我们还可以通过使用**show()**方法来查看我们创建的DataFrame内容以及数据的样子。我们可以在DataFrame名称后使用show()来了解DataFrame的内容。

示例：**df.show()**

假设我们想知道数据集中存在哪些特征或列，我们可以通过执行**df.columns**轻松获取列列表，我们也可以使用**df.printSchema()**来获取列数据及其数据类型，其中‘df’是我们创建的DataFrame。

我们可以查看下面的代码片段来理解这一点。代码片段的输出将使我们理解并关联上述提到的方法。

```
#Code Snippet 18

from pyspark.sql import SparkSession #importing SparkSession

spark = SparkSession.builder.appName("MyFirstSparkSession").getOrCreate() #creating a Spark Session
```

```
df = spark.read.csv("employee.csv",header=True) #reading the data without inferSchema parameter
df.show() #displaying the dataframe data
df.printSchema() #printing the schema of the datatype without inferSchema
df = spark.read.csv("employee.csv",header=True,inferSchema=True) #reading the data with inferSchema parameter
df.printSchema() #printing the schema of the datatype with inferSchema
df.columns #getting the list of columns
```

Code – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2018.ipynb](https://www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2018.ipynb)
Data – [www.github.com/athul-dev/spark-with-python/blob/master/employee.csv](https://www.github.com/athul-dev/spark-with-python/blob/master/employee.csv)

```
+------------+---------------+----+-----------+-----+
|employee_id |employee_name  |age | location  |hours|
+------------+---------------+----+-----------+-----+
|        G001|          Pichai|  47|California |   14|
|        M002|           Bill|  64|Washington |   10|
|        A003|           Jeff|  56|Washington |   11|
|        A004|           Cook|  59|California |   12|
+------------+---------------+----+-----------+-----+

root
 |-- employee_id: string (nullable = true)
 |-- employee_name: string (nullable = true)
 |-- age: string (nullable = true)
 |-- location: string (nullable = true)
 |-- hours: string (nullable = true)

root
 |-- employee_id: string (nullable = true)
 |-- employee_name: string (nullable = true)
 |-- age: integer (nullable = true)
 |-- location: string (nullable = true)
 |-- hours: integer (nullable = true)

['employee_id', 'employee_name', 'age', 'location', 'hours']
```

## 4.2 在Spark DataFrame中处理行和列

在本节中，我们将熟悉Spark DataFrame中的行和列。我们将尝试获取行和列的数据，并对它们执行一些操作。

让我们考虑之前使用的包含员工数据的DataFrame。

### 4.2.1 在Spark中处理列

获取列及其内容。

### 4.2.2 在Spark中处理行

获取行及其内容。

我们可以使用多种方法从DataFrame中获取行数据。其中一种快速方法是使用`head()`函数。

我们可以使用`head()`函数以列表形式获取最顶部的记录或行。`head()`函数接受一个参数，该参数决定了应从顶部选择或获取多少条记录。

语法 – `df.head(number_of_records_required)`

示例 – `df.head(3)`

在这种情况下，前三条或最顶部的三条记录被选中并以列表形式返回。

了解数据集的统计详情

如果我们的数据集中有一些数值特征，我们可以快速获取其统计报告或摘要，这可以通过使用`describe`方法轻松实现，即`df.describe().show()`。

```python
#Code Snippet 19
from pyspark.sql import SparkSession #importing SparkSession
spark = SparkSession.builder.appName("Rows&Columns").getOrCreate()
#creating a Spark Session
df = spark.read.csv("employee.csv",header=True,inferSchema=True)
#reading csv data
df.show() #displaying the data
df["age"] #accessing the column object age via dataframe
print("Single Column Data")
df.select("age").show() #accessing single column using select, returns a dataframe
print("Multiple Column Data")
df.select(["employee_name","age"]).show() #accessing multiple column using select, returns a dataframe
df_new = df.withColumn("productive_hours",df["hours"]-3)
#Adding a new column from existing one with some operation
df_renamed = df_new.withColumnRenamed("hours","working_hours")
#Renamed hours to working_hours
df_final = df_renamed.drop("location") #dropping the column location
print("Data with the new column productive_hours, hours Column Renamed to working_hours and dropped the location column")
df_final.show()
print("First three Data points\n")
print(df_final.head(3)) #Fetching the list of the first 3 values in the dataframe
print("\nSummary of Age, Working hours and Productive hours")
summary_data = df_final.select(["age","working_hours","productive_hours"])
summary_data.describe().show()
```

代码 - [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2019.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2019.ipynb)
数据 - [www.github.com/athul-dev/spark-with-python/blob/master/employee.csv](www.github.com/athul-dev/spark-with-python/blob/master/employee.csv)

```
+-------------+---------------+----+-----------+------+
|employee_id|employee_name|age|  location|hours|
+-------------+---------------+----+-----------+------+
|         G001|         Pichai|  47|California|    14|
|         M002|           Bill|  64|Washington|    10|
|         A003|           Jeff|  56|Washington|    11|
|         A004|           Cook|  59|California|    12|
+-------------+---------------+----+-----------+------+
```

```
Single Column Data
+----+
|age|
+----+
|  47|
|  64|
|  56|
|  59|
+----+
```

```
Multiple Column Data
+---------------+----+
|employee_name|age|
+---------------+----+
|         Pichai|  47|
|           Bill|  64|
|           Jeff|  56|
|           Cook|  59|
+---------------+----+
```

```
Data with the new column productive_hours, hours Column Renamed to working_hours and dropped the location column
+-------------+---------------+----+--------------+----------------+
|employee_id|employee_name|age|working_hours|productive_hours|
+-------------+---------------+----+--------------+----------------+
|         G001|         Pichai|  47|            14|             11|
|         M002|           Bill|  64|            10|              7|
|         A003|           Jeff|  56|            11|              8|
|         A004|           Cook|  59|            12|              9|
+-------------+---------------+----+--------------+----------------+
```

前三个数据点

```
[Row(employee_id='G001', employee_name='Pichai', age=47, working_hours=14, productive_hours=11),
Row(employee_id='M002', employee_name='Bill', age=64, working_hours=10, productive_hours=7),
Row(employee_id='A003', employee_name='Jeff', age=56, working_hours=11, productive_hours=8)]
```

年龄、工作时间和有效工作时间摘要

```
+----------+------+---------------+----------------+
|  summary |  age | working_hours | productive_hours|
+----------+------+---------------+----------------+
|     count|     4|              4|               4|
|      mean| 56.5 |          11.75|            8.75|
|   stddev |7.14142842854285|1.707825127659933|1.707825127659933|
|       min|    47|             10|               7|
|       max|    64|             14|              11|
+----------+------+---------------+----------------+
```

## 4.3 在Spark DataFrame中使用SQL

Spark DataFrame为我们提供了使用SQL查询直接操作和交互DataFrame的选项。

如果我们熟悉SQL，就可以使用SQL查询轻松地处理数据。为此，我们首先需要将DataFrame注册为一个SQL临时视图。我们可以通过使用`createOrReplaceTempView()`方法并将新的首选表名作为参数传递给该方法来实现，如下所示。

示例：`df.createOrReplaceTempView('associates')`

执行此语句后，我们已成功将DataFrame注册为SQL临时视图，现在我们可以在新注册的视图上直接使用SQL查询。我们可以通过在创建的Spark会话中使用`sql()`方法来实现。

语法：`variable = spark_session_variable.sql('SQL QUERY')`

示例：`sql_result = spark.sql('SELECT * FROM associates')`

通过这种方式，我们可以使用复杂的SQL查询从数据集中获取数据。因此，这种方法的最大优点是，如果我们已经熟悉SQL查询，就可以直接使用Spark的SQL功能来获取所需数据，而无需使用DataFrame操作本身。

## 4.4 Spark DataFrame 的操作与函数

一旦我们拥有了数据，可能不会将整个数据集用于某些特定需求，而是需要从整个数据集中筛选出部分数据，使其符合我们的要求。因此，为了实现这一点，我们可以在 Spark DataFrame 上使用各种操作，本节将对此进行详细讨论。

### 4.4.1 Filter 函数

顾名思义，Filter 函数允许我们根据某些条件从数据集中筛选出部分数据。

为了理解 Filter 函数在 DataFrame 操作中的工作原理，让我们考虑一个购买物品的数据集。该数据集包含日期列（告诉我们物品何时被购买）、物品名称、物品价格、数量、总金额以及该物品的税费。

为了对数据应用筛选，我们只需在 DataFrame 上使用 `filter()` 方法。我们可以以多种方式使用 `filter()` 方法。

- 使用直接 SQL 类型语法的 `filter()` 方法
  我们可以直接在 filter 方法中作为参数输入类似 SQL 的条件，它会为我们进行数据筛选。
  示例：假设我们想获取所有总金额大于 1000 的物品，我们可以直接以如下格式传入此条件：
  `df.filter("total_amount > 1000").show()`

- 使用 DataFrame 对象的 `filter()` 方法
  我们可以使用 DataFrame 对象代替类似 SQL 的语法，执行与上述示例中 filter() 类似的操作。也就是说，我们可以使用 DataFrame 获取列，并使用 Python 中可用的比较运算符来获得相同的结果。
  `df.filter(df["total_amount"] > 1000).show()`

- 基于多个条件的 `filter()` 方法
  我们也可以基于多个条件执行筛选操作。为此，我们需要使用与运算符（`&`）分隔多个条件，每个条件都包含在一对括号内。
  示例：假设我们想查看所有物品价格大于 250 且税费小于 25 的物品，我们可以在 filter 方法中包含这些类型的多个条件，如下所示。
  `df.filter((df[item_price]>250) & (df[tax_amount]<25)).show()`

到目前为止，我们一直在对数据应用一些筛选，并仅显示结果或将其存储到不同的 DataFrame 中。但现在让我们看看如何筛选出特定的数据点或特定的行，并将其转换为字典，然后访问其值。

为此，我们可以再次使用 filter 方法并传入一些条件以获取单个数据点，其中一种方法是使用 filter 方法的相等操作。假设我们想获取总金额等于 777 的数据点，我们可以执行 filter 方法，并且不使用 `show()` 方法，而是使用 `collect()` 方法。

`collect()` 方法用于将结果存储到变量中。然后我们可以稍后使用此变量来选择特定值，并在我们的逻辑或脚本中使用它们。

示例：`resulting_row = df.filter(df["total_amount"] == 777).collect()`

现在，由于我们有了名为 resulting_row 的变量或列表形式的数据点，我们可以使用列表特性来获取数据。

假设我们想获取结果物品的日期，我们可以通过以下方式轻松获取：

`resulting_date = resulting_row[0]["date"]`

此外，我们可以轻松地将其转换为字典并获取日期，如下所示：

`(resulting_row[0]).asDict() → resulting_date_from_dict = (resulting_row[0]).asDict("date")`

```python
#Code Snippet 21
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("SparkFilters").getOrCreate()
df = spark.read.csv("items_bought.csv",header=True,inferSchema=True)
df.show(4)
print("Result after filtering total_amount greater than 1500")
df.filter("total_amount>1500").show() #filtering based on SQL type syntax
print("Result after filtering based on item_price and tax_amount")
df.filter((df["item_price"]>1000)&(df["tax_amount"]>500)).show() #filtering based on multiple column conditions
result_data = df.filter((df["total_amount"]==1924.74)).collect() #collecting the record based on a condition
resulting_date = result_data[0]["date"] #fetching data from the collected result
print("The collected data point's date value is "+resulting_date)
result_data[0].asDict() #converting the result to a dictionary
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2021.ipynb

数据 – www.github.com/athul-dev/spark-with-python/blob/master/items_bought.csv

| date | item_name | item_price | quantity | tax_amount | total_amount |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 11-10-2018 | Beer | 110.5 | 2 | 53.04 | 163.54 |
| 14-02-2018 | Whisky | 1250.0 | 1 | 300.0 | 1550.0 |
| 23-03-2020 | Whisky | 1300.5 | 2 | 624.24 | 1924.74 |
| 05-10-2018 | Rum | 550.0 | 2 | 264.0 | 814.0 |

仅显示前 4 行

筛选总金额大于 1500 后的结果

| date | item_name | item_price | quantity | tax_amount | total_amount |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 14-02-2018 | Whisky | 1250.0 | 1 | 300.0 | 1550.0 |
| 23-03-2020 | Whisky | 1300.5 | 2 | 624.24 | 1924.74 |

基于 item_price 和 tax_amount 筛选后的结果

| date | item_name | item_price | quantity | tax_amount | total_amount |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 23-03-2020 | Whisky | 1300.5 | 2 | 624.24 | 1924.74 |

收集的数据点的日期值是 23-03-2020

{'date': '23-03-2020',
 'item_name': 'Whisky',
 'item_price': 1300.5,
 'quantity': 2,
 'tax_amount': 624.24,
 'total_amount': 1924.74}

### 4.4.2 groupBy 函数

GroupBy 允许我们根据某些共同值将行分组在一起。通常，如果有一列是重复的，我们可以对该列应用 groupBy，我们可以将每个重复的值作为一个独立的分组获取，并且我们可以基于这些特定分组应用我们的逻辑或需求。

假设我们有包含公司名称、产品和销售额等列的收入或销售数据，在这种情况下，我们可以按重复的公司名称列进行分组，以获取该特定公司产品和销售额的概览。

从上述销售或收入数据中，让我们对公司名称列使用 groupBy，并使用 sum 函数获取每个独立公司的总销售额或收入。为此，我们可以编写以下语句：

```python
df.groupBy("company_name").sum().show()
```

除了上述方法，我们还可以使用 `groupBy` 函数配合多种其他方法，它们包括：

-   `count()` – 返回每个分组的行数。
-   `mean()` – 返回每个分组的值的平均值。
-   `max()` – 返回每个分组的值的最大值。
-   `min()` – 返回每个分组的值的最小值。
-   `sum()` – 返回每个分组的值的总和。
-   `avg()` – 返回每个分组的值的平均值。
-   `agg()` – 可用于一次计算多个聚合值。我们将在下一个关于聚合函数的主题中更详细地了解 `agg()` 函数，并学习如何将其与 `groupBy` 函数结合使用。

### 4.4.3 聚合函数

聚合函数，顾名思义，用于对一组列值执行某些聚合操作，如求和、求平均值等，并输出一个合并的或单值的结果。

聚合函数可用于对整个 DataFrame 的所有行进行聚合，也可以与 `groupBy` 函数结合使用，对每个分组内的行进行聚合。

一个需要注意的重要点是，聚合函数接受一个字典作为其参数。也就是说，我们可以将字典的键和值分别指定为列名和操作名称（如 `sum`、`mean` 等）。

现在，让我们先在整个 DataFrame 上使用聚合函数，然后再看看如何调整它以与 `groupBy` 函数配合工作。

假设我们想要数据集中所有公司的总收入或销售额，并且还想知道所有公司中最高的收入或销售额，我们可以通过在 DataFrame 上使用 `agg()` 函数来实现，如下所示：

```
df.agg({"revenue_sales":"sum"}).show()  → 总收入
df.agg({"revenue_sales":"max"}).show()  → 最高收入
```

现在，让我们看看如何将 `agg()` 函数与 `groupBy()` 函数结合使用。

假设我们想要 DataFrame 中每个公司的总收入或销售额。为了实现这一点，我们可以先使用 `company_name` 列对 `groupBy` 公司，然后对其应用聚合函数。

```
df.groupBy("company_name").agg({"revenue_sales":"sum"}).show()
```

### 4.4.4 orderBy 函数

`orderBy` 函数允许我们对 DataFrame 中的数据进行排序。当我们需要快速分析和可视化数据时，它非常有用。

它可以应用于 DataFrame 的列，并对整个列起到升序或降序过滤器的作用。

假设我们想要将 `revenue_sales` 列的数据按升序排列，我们可以通过在 DataFrame 上使用 `orderBy()` 函数并将要排序的列名作为参数传递给该函数来轻松实现。

示例：`df.orderBy(“revenue_sales”).show()` → 升序排序

我们也可以通过传递列对象本身，并使用该列对象的内置 `desc()` 函数，将列按降序排序。

`df.orderBy(df[revenue_sales].desc()).show()` → 降序排序

```
#代码片段 22
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('SparkGroupBy&Agg').getOrCreate()

df = spark.read.csv("company_product_revenue.csv",header=True,inferSchema=True)

df.show(4)

print("每个公司的总销售额")
df.groupBy("company_name").sum().show()

print("整个数据的总销售额")
df.agg({"revenue_sales":"sum"}).show()

print("每个公司的最高销售额")
df.groupBy("company_name").agg({"revenue_sales":"max"}).show()

print("按销售额升序排列数据")
df.orderBy("revenue_sales").show(5)

print("按销售额降序排列数据")
df.orderBy(df["revenue_sales"].desc()).show(5)
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%202022.ipynb

数据 – www.github.com/athul-dev/spark-with-python/blob/master/company_product_revenue.csv

```
+--------------+--------------+---------------+
| company_name | product_name | revenue_sales |
+--------------+--------------+---------------+
|          Audi|            A4|            450|
| Mercedes Benz|       G Class|           1200|
|           BMW|             X1|            425|
|      Mahindra|      XUV 500|            850|
+--------------+--------------+---------------+
仅显示前 4 行
```

每个公司的总销售额

```
+--------------+-------------------+
| company_name | sum(revenue_sales) |
+--------------+-------------------+
|           Kia|               1140|
|          Audi|               2275|
|      Mahindra|               1640|
|           BMW|               1975|
| Mercedes Benz|               2570|
+--------------+-------------------+
```

整个数据的总销售额

```
+-------------------+
| sum(revenue_sales) |
+-------------------+
|               9600|
+-------------------+
```

每个公司的最高销售额

```
+--------------+--------------------+
| company_name | max(revenue_sales) |
+--------------+--------------------+
|           Kia|                 690|
|          Audi|                 725|
|      Mahindra|                 850|
|           BMW|                 850|
| Mercedes Benz|                1200|
+--------------+--------------------+
```

按销售额升序排列数据

```
+--------------+--------------+---------------+
| company_name | product_name | revenue_sales |
+--------------+--------------+---------------+
|           BMW|             X1|            425|
|          Audi|            A4|            450|
|           Kia|       Carnival|            450|
| Mercedes Benz|        C Class|            470|
|          Audi|             Q7|            500|
+--------------+--------------+---------------+
仅显示前 5 行
```

按销售额降序排列数据

```
+--------------+--------------+---------------+
| company_name | product_name | revenue_sales |
+--------------+--------------+---------------+
| Mercedes Benz|       G Class|           1200|
| Mercedes Benz|           GLS|            900|
|      Mahindra|      XUV 500|            850|
|           BMW|             X5|            850|
|      Mahindra|      XUV 300|            790|
+--------------+--------------+---------------+
仅显示前 5 行
```

### 4.4.5 在操作中使用标准函数

在我们的逻辑构建和脚本编写中，有各种标准函数非常有用，它们能帮助我们轻松地操作和处理数据。

有各种标准函数和复杂函数，如相关性、标准差等，我们可以轻松使用。为此，我们需要从 `pyspark.sql.functions` 中导入我们想要使用的标准函数，可以通过以下命令完成：

```
from pyspark.sql.functions import function_name
```

示例：`from pyspark.sql.functions import stddev,avg, format_number`

假设我们想要从之前的数据集中获取收入或销售额列的平均值，并将结果列的名称设置为我们想要的名称。我们可以使用已导入的标准平均函数，并使用 `alias` 函数设置首选的列名，如下所示：

```
df.select(avg("revenue_sales").alias("Average")).show()
```

通过为函数使用别名，我们可以定义列的标题名称，这使得结果更有意义且更容易理解。

我们还可以执行标准差计算，并查看如何根据需求格式化结果。为此，我们可以使用标准函数 `stddev` 来计算标准差，使用 `format_number` 函数来格式化结果。让我们看看如何将它们组合在下面的语句中。

```
std_dev_result=df.select(stddev("revenue_sales").alias("std"))
std_dev_result.select(format_number("std",3)).show()
```

这里的 `format_number()` 函数接受两个参数，第一个参数是列名（在我们的例子中是计算出的标准差结果，它存在于 `std_dev_result` DataFrame 中），第二个参数是要考虑的小数点位数。

```
#代码片段 23
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("SparkInbuiltFunctions").getOrCreate()
```

## 4.5 处理 Spark DataFrame 中的缺失数据

在实际场景中，我们处理的数据可能包含一些空值或缺失值，这些通常被称为 null 值。为了获得有意义且准确的结果，必须妥善处理数据中的 null 值。特别是当处理基于关键和敏感数据（如医疗数据、医疗设备数据等）的任务时。

处理缺失数据有多种方法。我们可以丢弃包含缺失数据的数据点，也可以用计算值或默认值填充。建议提供计算结果或默认值来替换缺失值，而不是丢弃数据点，以保留数据。

现在，让我们详细学习处理缺失数据的各种方法。为了更好地理解，我们将使用一些包含少量 null 或缺失值的真实数据。我们将读取一个名为 `product_description` 的 CSV 文件，其中包含产品名称、产品制造商和产品价格等特征或列。

### 4.5.1 丢弃包含 null 值的行或数据点

我们可以使用 DataFrame 中与 "na" 方法关联的 `drop()` 方法从 DataFrame 中丢弃缺失值。

`drop()` 函数返回一个新的 DataFrame，省略所有包含 null 值的行。

示例：`df.na.drop().show()`

这会丢弃 'df' DataFrame 中所有存在 null 值的列。

`drop()` 函数有 3 个重要参数，它们是：

- **how** –
  `how` 参数有两个主要选项 'any' 和 'all'。默认情况下 `how` 等于 'any'，这意味着如果任何行值具有 null 值，则丢弃所有这些行。与 `how` 相关的第二个选项是 'all'，它定义丢弃所有行值均为 null 的行。
  示例：`df.na.drop(how=’all’).show()`
  这会返回一个 DataFrame，其中包含列中有一个或多个 null 值的行，但丢弃所有列中所有值均为 null 的行。
- **thresh** –
  `thresh` 可以被赋予一个自然数，并根据该值考虑所有非 null 值等于或大于我们指定的 `thresh` 数字的行。
  示例：`df.na.drop(thresh=2).show()`
  它只丢弃那些非 null 值（即具有除 null 以外的值的行）少于指定 `thresh` 值的行。默认情况下，`thresh` 设置为 None，因此它会丢弃所有至少有一个 null 值的行，而不管非 null 值的数量如何。
- **subset** –
  `subset` 参数可用于指定我们想要检查或验证 null 值的列。
  示例：`df.na.drop(subset=[column_name(s)]).show()`
  这将丢弃那些在 `subset` 参数中提到的特定列上应用了 'any' 条件的行。它仍然会显示其他列中存在的 null 值。

### 4.5.2 用另一个值填充 null 值

到目前为止，我们只是丢弃了包含 null 值的行。与其丢弃包含缺失值的行，让我们看看如何填充缺失值并保留行或数据点。

我们可以使用 DataFrame 中与 "na" 方法关联的 `fill()` 方法，用另一个值替换 DataFrame 中的 null 或缺失值。

语法：`dataframe.na.fill(value, subset=None)`

通常，`fill()` 函数通过匹配列值的数据类型和作为参数传递给 `fill()` 函数的值来替换 null 值。

示例：`df.na.fill(‘Filling String Value’).show()`

如果我们以上述方式应用 `fill()` 函数，它将把具有字符串数据类型且包含 null 的列值替换为作为 `fill()` 函数的 `value` 参数给出的值 'Filling String Value'。类似地，如果它遇到整数或 double 值作为 `value` 参数，它将以类似的方式运行，替换那些数据类型为整数或 double 的列中的 null 值。

实际上，我们可能不会简单地输入值并让 Spark 推断哪一列有缺失值并填充它们，而是会指定要填充的值，并指定我们要在哪些列中填充这些值以替换其缺失或 null 值。我们可以使用在 `drop()` 函数中看到的 `subset` 参数来选择我们想要填充的列。

假设我们想要填充一个字符串类型列中的缺失值，并且我们的值也是一个字符串，我们可以按照下面语句所示进行操作：

`dataframe.na.fill(“New Value”, subset=[column_name]).show()`

还要注意，如果我们为字符串类型列输入非字符串值作为 `value` 参数，它将被简单忽略，即缺失值将不会被填充。

### 4.5.3 用计算值填充缺失或 null 值

我们已经看到了如何用随机值填充 DataFrame 中的缺失或 null 值，但大多数情况下，从数据完整性和正确性的角度来看，填充随机值可能不是一个非常可靠的方法。相反，我们可以对现有的 DataFrame 执行一些计算，并推导出一个有意义且符合数据正确性的值。

例如，如果 DataFrame 中有一些 null 值，我们可以执行一些操作、自定义操作或标准操作（如均值、相关性等），然后可以用这个结果替换 DataFrame 中的 null 值。

现在，让我们看看如何使用像 `mean` 这样的标准函数来计算存在缺失数据的列的均值，并将这个计算出的均值分配给 DataFrame 中列或特征的缺失值。

为此，我们需要从 `pyspark.sql.functions` 导入标准的 `mean` 函数，并使用此函数计算存在一些 null 值的列的均值。获得结果后，我们可以将这个计算出的均值结果填充到该列中存在的 null 值中。

我们可以查看代码片段 24 来了解这是如何工作的。

### 4.5.4 用另一个值替换 DataFrame 中的特定值

顾名思义，`replace` 用于用我们定义的另一个值替换 DataFrame 中的值。它可以用于一次更改或修改 DataFrame 中的一个或多个值。

我们可以使用如下所示的 `replace()` 函数：

语法：`replace(to_replace, value, subset=None)`

`replace` 函数接受三个参数，第一个是要替换的值，第二个是要作为替换填充的值，最后一个参数是 `subset`，它指定替换应发生在哪些列。

假设我们想要在 `product_name` 列中将产品名称 x 替换为 y，我们可以通过执行以下语句来实现。

示例：`df.na.replace("x", "y", product_name).show()`

还要注意，要替换的值和要填充的值可以接受 'int'、'long'、'float'、'string' 或 'list' 数据类型。

```python
#Code Snippet 24

from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("SparkMisingData").getOrCreate()

df = spark.read.csv("employee_data.csv", header=True, inferSchema=True)

df.show()

print("Data after dropping the rows having null values")
df.na.drop().show()

print("Data after dropping the rows having atleast 4 non-null values")
df.na.drop(thresh=4).show()

print("Data after dropping the rows having null values in hours column")
df.na.drop(subset="hours").show()

print("Data after filling the rows having null values in hours column")
```

```python
from pyspark.sql.functions import mean, avg, format_number  # importing the inbuilt functions

df = spark.read.csv("company_product_revenue.csv", header=True, inferSchema=True)

df.select(mean("revenue_sales").alias("Mean Revenue Sales")).show()  # using mean function

result_avg = df.select(avg("revenue_sales").alias("Average Revenue Sales"))  # using average function

print("Average Revenue Sales value is {0}".format(result_avg.head()[0]))

result_avg.select(format_number("Average revenue Sales", 2).alias("Formatted Average")).show()  # formatting number to 2 decimal values
```

Code – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2023.ipynb
Data – www.github.com/athul-dev/spark-with-python/blob/master/company_product_revenue.csv

```
+-------------------+
|Mean Revenue Sales|
+-------------------+
| 685.7142857142857|
+-------------------+

Average Revenue Sales value is 685.7142857142857
+-------------------+
|Formatted Average|
+-------------------+
|           685.71|
+-------------------+
```

## 4.6 在 Spark DataFrame 中处理日期与时间

理解如何使用 Spark DataFrame 处理日期和时间非常重要。大多数数据集在其模式中可能包含基于日期时间的特征或列。并且一些需求也会基于日期时间标准。

为了处理此类日期时间场景，让我们了解一些 pyspark 库为我们提供的内置函数。

我们可以使用在 `filter()` 函数部分见过的已购买物品数据集来理解日期函数，因为该数据集包含日期列，告诉我们物品何时被购买，同时也包含物品名称、物品价格、数量、总金额以及该物品的税费。

现在让我们看看如何从这个日期列中提取数据，并使用这些数据执行一些用例。为了实现这一点，我们可以利用 pyspark 为我们提供的内置函数。有相当多的日期时间函数可供我们使用，我们将学习最常用的函数。

一些最常用的日期时间函数：

-   dayofmonth() – 用于从给定日期中提取月份中的天数。
-   month() – 用于从给定日期中提取月份。
-   year() – 用于从给定日期中提取年份。
-   weekofyear() – 用于从给定日期中提取年份中的周数。
-   date_format(date, format) – 用于将日期、时间戳或字符串转换为由第二个参数指定的日期格式的字符串值。

我们可以查看下面的代码片段，以更好地理解这些函数的使用，我们还将进行一个用例，尝试获取该特定年份购买物品的总金额。

我们还将看到如何将具有字符串数据类型的日期列转换为日期数据类型，以便对其进行日期时间操作。

```python
#Code Snippet 25

from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("SparkDateTime").getOrCreate()

df = spark.read.csv("items_bought.csv",header=True,inferSchema=True)

df.show(3)

print("Schema with date as string datatype")

df.printSchema()

from pyspark.sql.functions import unix_timestamp, from_unixtime, to_date #importing necessary functions to convert date string to date type

updated_df = df.withColumn('formatted_date',to_date(unix_timestamp(df['date'],'dd-MM-yyyy').cast('timestamp')))

print("Schema with date column string datatype converted to date datatype")

updated_df.printSchema()

print("Data after dropping the date column which was of string type")

updated_df=updated_df.drop("date") #dropping the date column with string type

updated_df.show(2)

from pyspark.sql.functions import weekofyear, dayofmonth,month,year,date_format #extracting data from dates

print("Data Extraction from dates")

final_df = updated_df.select(updated_df["item_name"],
weekofyear(updated_df["formatted_date"]).alias("week_number"),
dayofmonth(updated_df["formatted_date"]).alias("day_number"),
month(updated_df["formatted_date"]).alias("month"),
year(updated_df["formatted_date"]).alias("year"))

final_df.show(3)

date_string_value =
updated_df.select(df["item_name"],date_format(updated_df["formatted_date"],'MM/dd/yyyy')) #converting date type to a different date format string

date_string_value.show(2)

print("Usecase - Total amount of items purchased in that particular year")

final_format=final_df.groupBy("year").sum().select(["year","sum(year)"])

final_format.withColumnRenamed("sum(year)","Total Expenditure").show()
```

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2025.ipynb](https://www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2025.ipynb)
数据 – [www.github.com/athul-dev/spark-with-python/blob/master/items_bought.csv](https://www.github.com/athul-dev/spark-with-python/blob/master/items_bought.csv)

```
+----------+---------+----------+--------+----------+------------+
|      date|item_name|item_price|quantity|tax_amount|total_amount|
+----------+---------+----------+--------+----------+------------+
|11-10-2018|     Beer|     110.5|       2|     53.04|      163.54|
|14-02-2018|   Whisky|    1250.0|       1|     300.0|      1550.0|
|23-03-2020|   Whisky|    1300.5|       2|     624.24|     1924.74|
+----------+---------+----------+--------+----------+------------+
only showing top 3 rows

Schema with date as string datatype
root
 |-- date: string (nullable = true)
 |-- item_name: string (nullable = true)
 |-- item_price: double (nullable = true)
 |-- quantity: integer (nullable = true)
 |-- tax_amount: double (nullable = true)
 |-- total_amount: double (nullable = true)

Schema with date column string datatype converted to date datatype
root
```

# 第五章

## 使用 Spark 进行机器学习

在本章中，我们将探讨各种有趣的话题，包括机器学习的概念以及 Spark 的 MLlib 库如何用于机器学习。

首先，在深入探讨其技术细节之前，让我们先对机器学习有一个概览性的理解。我们每天都会多次接触到机器学习，甚至没有意识到它的存在。比如说，每次我们在 Google、DuckDuckGo 或 Bing 上进行网络搜索时，它都运行得非常出色，而且大多数时候我们第一次搜索结果就能得到想要的信息，但它是如何工作的呢？这是因为它们的机器学习软件已经弄清楚如何根据我们的搜索关键词对网页进行排名。同样，当 Google 图片应用或我们手机的相册软件识别出我们照片中的朋友或家人时，这也是机器学习。如果没有机器学习，我们的电子邮件收件箱里会堆满大量邮件，其中只有大约 5% 是我们真正想读的，其余都是垃圾邮件。我们邮件引擎中的垃圾邮件过滤服务正是利用机器学习为我们进行这种有用的过滤。它基本上是一门让计算机在没有明确编程的情况下进行学习的科学。

机器学习（ML）的概念早已存在，但在那个时期，能够通过 ML 概念解决的问题并未得到足够重视。此外，所需的硬件、处理能力，尤其是数据，都尚未准备好用于相关工作。后来，随着时间的推移，支持技术呈指数级增长，从而催生了 ML。因此，ML 作为一种新的计算机能力发展起来，如今它已渗透到工业和基础科学的许多领域。现在，机器学习可以处理的问题非常多。

一些可以通过机器学习解决的重要问题包括：

-   网络搜索结果
-   网页和移动界面上的实时广告
-   设备故障预测
-   欺诈检测
-   推荐引擎
-   电子邮件垃圾过滤
-   信用评分
-   医疗诊断
-   文本情感分析

Arthur Samuel 提出的传统定义是：“机器学习是这样一个研究领域，它赋予计算机在没有被明确编程的情况下进行学习的能力”。

Arthur Samuel 的主张是在 1950 年提出的，当时他编写了一个跳棋程序，他必须编程让程序与自己对弈，通过观察哪些棋盘局面会导致胜利，哪些会导致失败，跳棋程序随着时间的推移学会了哪些是好的棋盘局面，哪些是坏的棋盘局面。最终，它学会了比 Arthur Samuel 更好地下跳棋。这是因为计算机有耐心与自己进行数万局对弈，而人类没有耐心下那么多局。通过这样做，计算机获得了如此多的跳棋对弈经验，以至于最终成为了比 Arthur 本人更好的跳棋手。

Arthur Samuel 的定义相当古老，而 Tom Mitchell 最近的一个定义是：“如果一个计算机程序在某类任务 T 上，根据性能度量 P，其性能随着经验 E 的提升而改善，那么我们就说该程序从经验 E 中学习。”

当我们将其与 Arthur Samuel 场景中的跳棋游戏联系起来时，经验 E 就是程序自己进行数万局对弈的经验。任务 T 就是下跳棋的任务，而性能度量 P 则是它在下一局对弈中战胜某个新对手的概率。

机器学习流程：

![机器学习流程](img/43b52e794eab0c5c50b5a5d99cd3ced3_67_0.png)

图 5.1：机器学习流程

机器学习流程涉及的基本步骤：

1.  **数据收集或数据获取**
    机器学习的基本要素是数据本身。为了执行各种 ML 算法，我们需要数据来应用它们。数据收集过程是项目或任务特定的。数据集可以从各种来源收集，例如文件、数据库、传感器以及许多其他此类来源，但收集到的数据不能直接用于执行任何机器学习过程，因为可能存在大量缺失数据、垃圾值等。因此，为了解决这个问题，需要进行数据预处理或数据清洗。

2.  **数据预处理或数据清洗**
    数据预处理是清洗原始数据的过程，将从现实世界收集的数据转换为干净的数据集。数据预处理是机器学习过程中最重要的步骤之一。如果我们给模型输入垃圾数据，我们也会得到垃圾输出，即训练后的模型会提供错误或不正确的预测。这一步主要负责构建准确的机器学习模型。

3.  **划分训练和测试数据**
    在这一步中，我们将清洗或预处理后的数据随机划分为两个主要部分，即我们把数据划分为所谓的训练集和测试集。训练集用于构建我们的机器学习模型，一旦模型训练完成，我们就使用测试集来测试模型。如果我们不划分数据，而是在相同的数据上进行模型的训练和测试，那么当我们提供新的或真实数据时，可能无法获得准确的预测，因为学习和预测的范围将被限制在这未划分的数据上。因此，分离数据并使用测试集数据作为新数据，从训练好的模型中获得准确的反馈，以进一步评估和修正我们的模型，是非常必要且高度推荐的。

4.  **算法/模型选择与模型训练**
    在我们将数据划分为训练数据集之后，我们需要考虑一个最适合我们问题的算法。有多种算法可用于训练模型，每种算法都有其特定用途。我们将在接下来的章节中详细学习一些最常见的算法。在确定了算法或技术后，我们就进入模型训练过程，为此我们将数据传递或拟合给这些算法，算法随后会给我们一个训练好的模型对象。

5.  **测试和评估训练好的模型**
    上一步训练好的模型用于在测试数据集上执行一些预测和评估。也就是说，为了评估我们的模型表现如何，我们将它与测试数据进行比较，然后我们迭代执行这个过程，直到我们为 ML 模型找到最佳参数。
    模型评估是模型开发过程中不可或缺的一部分。它帮助我们找到最能代表我们数据的模型，以及所选模型在未来的工作效果如何。

6.  **模型部署并使用真实数据生成洞察或预测**
    最后，在成功训练并评估了我们的模型之后。下一步是将这个模型投入使用，将其与真实数据结合，以根据我们的问题获得各种洞察和预测。

Spark 的 MLlib 库主要为两大类机器学习技术设计，即监督学习和无监督学习技术。

---

```
|-- date: string (nullable = true)
|-- item_name: string (nullable = true)
|-- item_price: double (nullable = true)
|-- quantity: integer (nullable = true)
|-- tax_amount: double (nullable = true)
|-- total_amount: double (nullable = true)
|-- formatted_date: date (nullable = true)
```

删除字符串类型的日期列后的数据：

| item_name | item_price | quantity | tax_amount | total_amount | formatted_date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Beer | 110.5 | 2 | 53.04 | 163.54 | 2018-10-11 |
| Whisky | 1250.0 | 1 | 300.0 | 1550.0 | 2018-02-14 |

仅显示前 2 行

从日期中提取数据：

| item_name | week_number | day_number | month | year |
| :--- | :--- | :--- | :--- | :--- |
| Beer | 41 | 11 | 10 | 2018 |
| Whisky | 7 | 14 | 2 | 2018 |
| Whisky | 13 | 23 | 3 | 2020 |

仅显示前 3 行

| item_name | date_format(formatted_date, MM/dd/yyyy) |
| :--- | :--- |
| Beer | 10/11/2018 |
| Whisky | 02/14/2018 |

仅显示前 2 行

用例 - 特定年份购买物品的总金额：

| year | Total Expenditure |
| :--- | :--- |
| 2018 | 6054 |
| 2019 | 4038 |
| 2020 | 8080 |

我们现在熟悉了 Spark Dataframes 的工作原理，能够操作数据并对其有直观感受，执行各种操作并格式化结果等等。

这些关于数据和数据框操作的知识在执行复杂计算时会派上用场，也有助于从数据中提取各种洞察。

接下来，我们将了解如何使用 Spark 在我们的数据上执行机器学习技术，以进行预测并从数据中获得深入的洞察。

## 5.1 监督学习

监督学习可能是最常见的机器学习问题，让我们来看一个监督学习的应用场景，以预测房价为例。我们收集并绘制了数据，展示了特定社区内房屋的平方英尺面积及其售价，如图5.2所示。我们可以绘制相同的图表以便更好地可视化数据，如图5.3所示，其中横轴表示不同房屋的面积（平方英尺），纵轴表示不同房屋的价格（千美元）。那么，给定这些数据，假设我们的一位朋友在这个社区拥有一套750平方英尺的房子，他想出售这套房子，并想知道能卖多少钱。

| 房屋面积（平方英尺） | 价格（万） |
|---|---|
| 1490 | 60 |
| 2500 | 95 |
| 1200 | 55 |
| 900 | 45 |

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_69_0.png)

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_69_1.png)

机器学习算法如何帮助他呢？学习算法可以做的一件事是尝试用一条直线拟合这些数据。根据这条线，看起来他的房子大约能卖4万美元，如图5.4所示。所以，这是一个监督学习算法的例子。术语“监督学习”指的是我们向算法提供了一个数据集，其中给出了所谓的“正确答案”。也就是说，我们给了它一个房屋数据集，对于数据集中的每个样本，我们都告诉了它房屋的实际售价，而算法的任务就是生成更多这样的正确答案，以便我们确定朋友出售房屋的最佳价格。再定义一些术语，这也被称为回归问题。回归问题意味着我们试图预测一个连续值的输出，即本例中的价格。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_69_2.png)

另一个例子是预测设备是否会故障，其中我们的数据集包含基于机器的各种参数或特征，以及一个标签，说明它是否发生了故障。这类问题也被视为监督问题，因为它有一个标签给出了“正确答案”。这是监督学习背景下处理的另一类问题，称为分类问题，因为与回归试图预测连续值不同，这里我们试图预测一个离散值的输出，比如0或1，即设备是否会故障。

监督学习算法使用带标签的示例进行训练，例如一个输入，其中期望的输出是已知的，如上例所示。
监督学习算法接收一组输入以及相应的正确输出，算法通过将其预测输出与数据中的实际输出进行比较来学习，以发现错误，然后相应地纠正或修改模型。
通过回归和分类等多种方法，监督学习使用模式来预测额外未标记数据上的标签值。它通常用于历史数据预测未来可能事件或新数据标签的应用中。

## 5.2 无监督学习

机器学习问题的第二大类型称为无监督学习。之前在监督学习中，我们被明确告知所谓的正确答案是什么。与监督学习技术不同，在无监督学习中，我们处理的是没有任何标签或历史标签数据的数据。模型没有被告知“正确答案”是什么，但目标是探索数据并发现其中的一些结构。

因此，我们被给予一个数据集，但没有被告知该用它做什么或每个数据点是什么。相反，我们只是被告知，这是数据集。你能发现数据中的一些结构吗？给定这个数据集，无监督学习算法必须找出一些模式，并可能决定数据是否存在于多个簇中。这是一种在使用无监督学习时常见的聚类技术。

这种聚类技术的一个用例场景见于电信行业，例如，电信行业希望为其客户提供优质服务，为此他们打算在用户遇到网络问题的地点建立基站。为了解决这个问题，电信提供商获取了一个包含用户投诉日志的数据集，该投诉日志数据集包含用户详细信息、投诉信息，更重要的是遇到网络问题的用户的位置。然后，可以绘制一个图表，将数据点作为位置，并将其输入聚类算法（如k-means算法），该算法将对位置进行聚类并提供这些位置的质心。电信行业可以将基站放置在这些质心上，从而使整个区域或簇摆脱任何网络问题。

另一个这样的例子是谷歌新闻，他们所做的就是寻找数以万计的新闻报道，并自动将它们聚类在一起。因此，所有关于同一主题的新闻报道会被一起显示。事实证明，聚类算法和无监督学习算法也用于许多其他问题。

市场细分。许多公司拥有庞大的客户信息数据库。因此，他们所做的就是查看这个客户数据集，自动发现市场细分，并自动将客户分组到不同的市场细分中，以便他们可以自动且更有效地销售或营销他们的产品。同样，这是一个无监督学习，因为我们拥有所有这些客户数据，但我们事先不知道市场细分是什么，对于数据集中的客户，我们事先不知道谁在市场细分一，谁在市场细分二，等等。但我们必须让算法仅从数据中发现所有这些。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_71_0.png)

现在让我们看看Spark的MLlib在监督学习和无监督学习类型的算法和各种机器学习技术方面能为我们提供什么。

## 5.3 Spark MLlib

Spark拥有自己的MLlib库，专门用于机器学习。MLlib库主要利用我们在上一章中看到的Spark Dataframe语法。

处理MLlib时要记住的一件重要事情是，我们必须以这样的方式格式化我们的数据：最终只有一列或两列，也就是说，如果我们执行监督学习，我们应该只有两列，无论特征数量多少，这意味着即使我们有很多可用的特征，我们也必须将其压缩到只有两列，一列是特征列，另一列是标签列。同样，对于无监督学习，我们应该将数据格式化为只有一列包含所有可用特征，因为无监督学习没有标签，它处理这个单一的聚合特征列。

**监督学习 – 特征和标签** 和 **无监督学习 – 特征**

我们将在下一章详细讨论如何将数据集中存在的多个特征或列聚合或压缩成一个单一的特征列表示，这是Spark所接受的。

Spark的MLlib库目前支持的各种算法是-

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_72_0.png)

这些是Spark的MLlib库上下文中可用的一些算法，我们将学习这个结构中大多数常用且高效的算法，以理解使用Spark进行机器学习的工作原理。

在介绍了机器学习之后，在下一章中，让我们详细学习算法，了解这些算法是如何工作的，更重要的是，我们如何使用Spark的MLlib库来实现它们。

# 第六章
使用 Spark 进行监督学习

本章我们将详细学习监督学习算法。我们将探讨回归和分类的算法。为了更容易理解如何使用 Spark 的 MLLib 实现这些算法，最好先对这些算法有理论上的理解。我们将学习并使用 MLLib 实现的两个主要监督学习算法是线性回归和逻辑回归算法。

线性回归算法主要用于解决基于回归的问题，而逻辑回归算法，尽管其名称中带有“回归”，却用于解决基于分类的问题。我们将在接下来的章节中讨论这种异常现象以及这些算法的整体概念。

## 6.1 使用 Spark 进行线性回归

回归是建立机器学习直觉的重要主题。在本节中，我们将主要处理线性回归，以便为回归打下坚实的基础。同时，我们的重点将放在线性回归的实际实现上，这将对我们的学习曲线产生更大的影响。

### 6.1.1 单变量线性回归

线性回归基于输入值预测一个实数值输出。
线性回归主要用于寻找变量之间的线性关系——一个目标变量和一个或多个支持变量的预测因子。
我们将首先处理单变量线性回归的场景，即我们试图根据房屋的大小及其价格来预测房价。
图 6.1 展示了房价数据集的一个片段，其中房屋大小以平方英尺为单位，价格以拉克（lakhs）为单位。

| 房屋大小（平方英尺） | 价格（拉克） |
|---|---|
| 1490 | 60 |
| 2500 | 95 |
| 1200 | 55 |
| 900 | 45 |

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_73_0.png)

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_73_1.png)

通过绘制如图 6.2 所示的散点图，并拟合一条确保通过大多数数据点的直线，我们可以预测给定任意房屋大小的房价。

假设我们拟合一条通过大多数数据点的直线，那么根据这条直线的图表，我们可以说给定房屋大小，房子会花费多少。例如，如果我们想根据房屋大小确定房价，假设房屋大小为 2000 平方英尺，通过观察图表，我们可以说它大约是 80 拉克。

因此，当我们计算回归时，我们试图做的就是拟合一条尽可能接近每个数据点的直线。

我们使用线性回归的目标是最小化所有数据点与我们拟合的直线之间的垂直距离。因此，在确定最佳直线的过程中，我们试图最小化所有数据点与它们到我们直线的距离。

此外，有很多不同的方法可以最小化这条线，比如误差平方和、绝对误差和等等，但所有这些方法都有一个共同的目标，即最小化这个距离。其中最受欢迎的方法之一是最小二乘法。

让我们通过考虑下面散点图（图 6.3）中所示的点来看看最小二乘法是如何工作的。我们尝试使用最小二乘法拟合一条直线。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_74_0.png)

图 6.3：带有残差表示的回归线

最小二乘法通过最小化残差平方和来拟合直线。数据点的残差是数据点与拟合直线之间的差值。残差可以看作是上面图 6.3 中显示的橙色线。

### 6.1.2 线性回归背后的数学原理

让我们快速了解一下线性回归背后的数学原理，以便我们能够透彻理解线性回归以及一般机器学习的工作原理。

为了使我们的机器学习学习变得简单，让我们引入一些符号，这些符号将在整个过程中用于引用各种元素。

我们将使用以下符号：
**m** 表示训练集中的训练样本数量。
**x** 表示输入变量或特征。
**y** 表示输出变量或目标变量。
**(x,y)** 表示单个训练样本，即数据集中的一行记录。

$(x^{(i)}, y^{(i)})$ 表示数据集中的第 $i^{th}$ 个训练样本。
让我们使用我们的房价样本数据集来更好地理解这些符号。

| 房屋大小（平方英尺）[x] | 价格（拉克）[y] |
|---|---|
| 1490 | 60 |
| 2500 | 95 |
| 1200 | 55 |
| 900 | 45 |

图 6.4：房价和房屋大小数据集

这里，m 将是 4，因为我们有四个训练样本，x 将指代房屋大小，因为它是我们的输入变量或特征变量，y 将指代价格，因为它是我们的输出变量或我们试图预测的目标变量。为了引用训练集中的单个训练样本或记录，使用 $(x^{(i)}, y^{(i)})$，例如，要引用第三行的房屋大小，我们使用 $(x^{(3)})$，它等于 1200，第四行的房价为 $(y^{(4)})$，它等于 45，依此类推。
现在让我们看看监督学习算法如何根据我们的房价预测场景工作。我们将房价训练集输入给我们的学习算法，学习算法的任务是输出一个函数，这个函数被称为假设函数，按照惯例用 h 表示。假设函数的任务是接受一个输入，这里是我们想要购买的新房屋的大小，所以它接受 x 的值，并尝试输出相应房屋的 y 的估计值。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_75_0.png)

图 6.5：关于房价预测场景的监督学习流程

在设计学习算法时，我们需要决定的下一件事是如何表示这个假设函数。在这种情况下，假设函数是拟合一条直线，可以表示为：

```
$h_{\theta}(x) = \theta_0 + \theta_1x$
```

这个模型被称为线性回归或单变量线性回归，其中变量 x 是预测所有价格作为单个变量 x 的函数。这个模型的另一个名称是单变量线性回归，这只是单个变量的一种花哨说法。
现在我们将着手实现这个模型，为此我们需要了解一个叫做代价函数的东西，我们将在接下来讨论。

**代价函数** 用于将最佳可能的直线拟合到我们的数据，以给我们最准确的预测。
正如我们所看到的，可以拟合到我们训练数据的直线可以有任意多条，但我们正在寻找最佳拟合线，这条线将通过我们的大多数数据点，以便预测更加准确。
将直线投射到数据点上完全取决于我们之前看到的假设函数。

$$h_{\theta}(x) = \theta_0 + \theta_1x$$

在这个假设函数中，我们看到有一个 $\theta$（theta）项，它不过是与直线拟合准确度直接相关的参数。根据不同的 $\theta$ 值，可以绘制出不同的直线，如下所示。它们不过是线性回归直线的系数。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_76_0.png)

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_76_1.png)

当 $\theta_0 = 0$ 且 $\theta_1 = 0.5$ 时。

当 $\theta_0 = 10$ 且 $\theta_1 = 0.5$ 时。

因此，为了确定最佳拟合线，我们必须确定 $\theta_0$ 和 $\theta_1$ 的值。
其思想是选择 $\theta_0$ 和 $\theta_1$，使得我们的 $h_{\theta}(x)$（即我们对输入 x 的预测值）接近 y，对于我们训练样本 (x,y)。

让我们用数学形式来表示这个，因为我们这里处理的是基础，我们不会推导这个公式的完整过程，而是理解这个公式的含义以及如何使用它。在这里，我们确定 $\theta_0$ 和 $\theta_1$ 的值，使得 1 除以 2m 乘以训练集上我们的预测值与训练集上房屋实际值之间的平方误差和的平均值最小化。所以这是我们线性回归的总体目标函数。

$$J(\theta_0, \theta_1) = \frac{1}{2m} \sum_{i=1}^{m} (h_{\theta}(x^{(i)}) - y^{(i)})^2$$

这个代价函数也被称为平方误差函数。虽然存在多种代价函数，但观察发现，平方误差代价函数通常用于线性回归问题。我们将在后续章节中学习和理解其他几种代价函数。

为了对这个代价函数 J(θ₀, θ₁) 有一个概览，我们可以绘制 J(θ₀, θ₁) 在不同 θ₀ 和 θ₁ 值下的图形或图表，得到如图所示的图形。这里我们可以观察到，图形呈弓形，其最低点对应于平方误差最小的 θ₀ 和 θ₁ 值。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_77_0.png)

现在，我们真正需要的是一个高效的算法，能够自动找到使代价函数 J 最小化的 θ₀ 和 θ₁ 值。因此，帮助我们完成这一过程的算法被称为梯度下降算法。

### 6.1.3 梯度下降算法初探

梯度下降算法通过自动找到使代价函数 J 最小的 θ₀ 和 θ₁ 值，帮助我们最小化代价函数 J。
梯度下降算法是一种通用算法，不仅用于线性回归，而且在整个机器学习领域都扮演着重要角色。
让我们首先看看梯度下降算法如何应用于任意函数 J(θ₀, θ₁)，其中我们希望最小化 J(θ₀, θ₁) 关于 θ₀ 和 θ₁ 的值。
该算法遵循的思路或步骤如下：

-   从随机的 θ₀, θ₁ 开始
-   不断改变 θ₀, θ₁ 以减小 J(θ₀, θ₁)，直到达到最小值

梯度下降的定义可以通过下面的数学表示来理解。

#### 重复直至收敛

$$\left\{\theta_{j}=\theta_{j}-\alpha \frac{\partial}{\partial \theta_{j}} J\left(\theta_{0}, \theta_{1}\right) \quad(f o r j=0 \text { and } j=1)\right\}$$

这里我们试图通过从 $\theta_j$ 中减去 $\alpha$ 乘以偏导数项来重复更新参数 $\theta_j$。这里的符号 =（等于）表示赋值运算符，公式中的 $\alpha$ 称为学习率，它是一个数字，告诉我们为了收敛应该采取多大的步长。
现在，使用这个公式，我们必须在每次循环后同时更新 $\theta_j$ 的值，因为更新后的 $\theta_j$ 值将在下一次循环中使用。同时更新应按如下所示的方式进行：

$$\begin{aligned} \text { Temp\_0 } & =\theta_{0}-\alpha \frac{\partial}{\partial \theta_{0}} J\left(\theta_{0}, \theta_{1}\right) \\ \text { Temp\_1 } & =\theta_{1}-\alpha \frac{\partial}{\partial \theta_{1}} J\left(\theta_{0}, \theta_{1}\right) \\ \theta_{0} & =\text { Temp\_0 } \\ \theta_{1} & =\text { Temp\_1 } \end{aligned}$$

在公式中我们看到了一个偏导数项，现在让我们理解这个项的意义。这个偏导数项给出了函数切线的斜率。也就是说，例如，为了更好地理解，让我们考虑一个只有一个参数的函数。因此，我们的函数是 $J(\theta_1)$，该函数在图中表示如下。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_78_0.png)

这些图形为我们理解公式中导数部分和学习率的意义提供了基础。
正如我们之前提到的，导数部分给出了斜率的值，在图1中我们可以看到，计算函数 $J(\theta_1)$ 的导数部分得到一个正斜率，在计算更新后的 $\theta_1$ 值时，我们得到一个比之前更小的 $\theta_1$ 值，因为正斜率值导致减去其斜率乘以学习率。

而在图2中，我们可以看到得到的斜率值是负的，将这个负斜率应用于公式，由于负负得正，该值将被加上，$\theta_1$ 的值将增加，从而更接近最小值。
这里的学习率 $\alpha$ 是一个正值，用于确定算法为确定最小值应采取的跳跃程度。假设学习率 $\alpha$ 很小，那么算法将采取小步走向收敛或最小值，这将花费很多时间，但如果将 $\alpha$ 的值增加到较高程度，算法将采取更大的步长，有时甚至不会收敛或找到最小值。
所以，是的。这就是梯度下降算法，我们可以用它来最小化任何代价函数 J。现在，让我们将梯度下降算法应用于我们之前处理过的线性回归代价函数。

### 6.1.4 我们的线性回归的梯度下降

我们现在熟悉了梯度下降算法，所以让我们采用这个梯度下降算法并将其应用于最小化线性回归的代价函数。

线性回归的代价函数：

$$J(\theta_0, \theta_1) = \frac{1}{2m} \sum_{i=1}^{m} (h_\theta(x^{(i)}) - y^{(i)})^2$$

为了应用梯度下降算法，我们需要计算偏导数项。通过进行微积分计算，我们得到导数项为：

$$j = 0 : \alpha \frac{\partial}{\partial \theta_0} J(\theta_0, \theta_1) = \frac{1}{m} \sum_{i=1}^{m} (h_\theta(x^{(i)}) - y^{(i)})$$

$$j = 1 : \alpha \frac{\partial}{\partial \theta_1} J(\theta_0, \theta_1) = \frac{1}{m} \sum_{i=1}^{m} (h_\theta(x^{(i)}) - y^{(i)}) . x^{(i)}$$

现在我们有了导数项的值，所以将这个值代入梯度下降算法，我们得到：

重复直至收敛
$$\begin{cases} \theta_0 = \theta_0 - \alpha \frac{1}{m} \sum_{i=1}^{m} (h_\theta(x^{(i)}) - y^{(i)}) \\ \theta_1 = \theta_1 - \alpha \frac{1}{m} \sum_{i=1}^{m} (h_\theta(x^{(i)}) - y^{(i)}) . x^{(i)} \end{cases}$$

梯度下降算法容易陷入局部最小值或局部最优，这意味着在最小化代价函数时，根据我们开始或初始化 $\theta_0$ 和 $\theta_1$ 值的位置，它可能会给出多个 $\theta_0$ 和 $\theta_1$ 值。
但有趣的是，线性回归的代价函数始终是一个弓形函数，如图6.7所示。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_80_0.png)

该函数在技术上被称为凸函数。这个函数除了一个全局最优解外，没有任何局部最优解。因此，在对这种函数执行梯度下降时，它总是会收敛到全局最优解。
所以，是的。我们已经成功学习了我们的第一个机器学习模型，即线性回归模型。

### 6.1.5 线性回归的评估指标

一旦我们训练了模型，检查模型在新的未标记数据上的表现如何总是很重要的。为了衡量或理解我们模型的可信度，我们可以使用各种评估指标。
让我们讨论一些常用于回归问题或一般用于预测连续值的常见评估指标。

-   平均绝对误差
    它基本上就是平均误差。即误差绝对值的平均值。
    也就是实际值与预测值之差的绝对值的平均值。
    $$Mean\ Absolute\ Error\ (MAE) = \frac{1}{m} \sum_{i=1}^{m} |(y^{(i)} - h_{\theta}(x^{(i)})|$$

-   均方误差
    它基本上是平方误差的平均值。在均方误差中，由于我们对误差项进行平方，与平均绝对误差相比，我们可以更关注较大的误差，并且异常值很容易被检测到。
    均方误差 (MSE) = $\frac{1}{m} \sum_{i=1}^{m} (y^{(i)} - h_{\theta}(x^{(i)}))^2$

-   均方根误差
    由于应用均方误差评估时，预测值的单位将被平方，为了保留预测值的单位，我们取均方误差的平方根以获得均方根误差。它基本上是平方误差平均值的平方根。
    均方根误差 = $\sqrt{MSE} = \sqrt{\frac{1}{m} \sum_{i=1}^{m} (y^{(i)} - h_{\theta}(x^{(i)}))^2}$

-   R平方值
    R平方值基本上是我们回归模型的统计度量。它也被称为决定系数。它衡量我们的模型解释了多少方差，范围在0到1之间。

现在让我们看看如何使用我们的 pyspark 实现单变量线性回归。

我们将以预测房价为例进行实现，我们将使用单个变量或特征（即房屋大小）来训练我们的模型，并且我们还将看到如何将 csv 数据格式化为 spark 接受的格式。

实现步骤-

-   步骤 1 – 导入数据和初始库
-   步骤 2 – 数据预处理并将数据转换为 spark 接受的格式
-   步骤 3 – 使用单变量训练我们的线性回归模型
-   步骤 4 – 评估我们训练好的模型
-   步骤 5 – 使用新数据进行预测

```
#代码片段 26

#步骤 1 - 导入数据和必要的库
from pyspark.sql import SparkSession
```

### 6.1.6 多变量线性回归

正如我们在引言中已经看到的线性回归示例，其中我们只有一个变量或特征 x，即房屋的面积，我们想要预测房屋的价格。对于这个问题，我们的假设函数是：

$$h_{\theta}(x) = \theta_0 + \theta_1x$$

但让我们想象一下，我们不仅将房屋面积作为预测房价的一个特征，而且我们还知道卧室数量、楼层数、房屋的年龄（以年为单位）以及房屋的面积/位置。这似乎能为我们提供更多信息，从而更好地预测房屋价格。

为了借助数学来理解这一点，让我们引入一些符号，以便我们理解任何事物和所有事物指的是什么。

由于我们有房屋面积、卧室数量、楼层数、房屋年龄以及房屋的面积/位置，我们有5个特征或变量来支持我们预测房屋价格。

因此，这些特征可以用 x 表示，由于我们有5个特征，每个特征可以说 x₁ – 房屋面积，x₂ – 卧室数量，x₃ – 楼层数，x₄ – 房屋年龄，x₅ – 房屋面积。在这种情况下，我们有四个特征，因此特征的数量可以用 n 表示，要预测的值用 y 表示。

| house_size | bedrooms | floors | house_age | area | price_sold |
|---|---|---|---|---|---|
| 1490 | 2 | 2 | 10 | Ave Avenue | 60 |
| 2500 | 3 | 2 | 20 | Ave Avenue | 95 |
| 1200 | 2 | 1 | 5 | MG Road | 55 |
| 900 | 2 | 2 | 15 | MG Road | 45 |

图 6.8：房价数据集详情

符号简述：
n = 特征数量。
这些是用于预测 y 的特征或支持变量（x）的数量。
m = 记录数量。
这些是数据集中的记录或行数。
x⁽ⁱ⁾ = 第 i 个训练样本的数据记录（整行数据）。
这是为了获取特定训练样本或索引的记录，例如，如果值是 x⁽³⁾，则引用第3个索引对应的数据。
Xⱼ⁽ⁱ⁾ = 第 i 个训练样本中特征 j 的特定值。
这是为了获取数据集中某个特征的特定值，例如，如果符号是 x₄⁽¹⁾，则它对应的值是10 – 第1行第4列。

因此，我们现在关于多个特征的新假设可以表示为：

$$h_{\theta}(x) = \theta_0 + \theta_1x_1 + \theta_2x_2 + \cdots + \theta_nx_n$$

其中，$\theta_0, \theta_1 \dots \theta_n$ 是参数值，$x_1, x_2 \dots x_n$ 是特征值。

这就是当我们有多个特征时使用的假设形式。而且，为了给它另一个名字，这也被称为多元线性回归。术语“多元”可能只是一个花哨的说法，表示我们有多个特征，或者多个变量或特征，我们用它们来尝试预测值 y 或 $h_{\theta}(x)$。

现在是时候为这个多元线性回归定义代价函数了。多元线性回归的代价函数公式与线性回归的代价函数公式相似，只是在线性回归中是两个参数，而在多元线性回归中是 n 个参数 $\theta$。

$$J(\theta_0, \theta_1, \dots, \theta_n) = \frac{1}{2m} \sum_{i=1}^{m} (h_{\theta}(x^{(i)}) - y^{(i)})^2$$

既然我们已经有了代价函数，让我们应用梯度下降算法来确定从 $\theta_0$ 到 $\theta_n$ 的参数的最佳值，以最小化多元线性回归的代价函数。

多元线性回归的梯度下降算法如下所示：

**重复直到收敛**

$$\left\{ \begin{aligned} \theta_j &= \theta_j - \alpha \frac{1}{m} \sum_{i=1}^{m} \left( h_{\theta}(x^{(i)}) - y^{(i)} \right) \cdot x_j^{(i)} \end{aligned} \right\}$$

（同时更新 $\theta_j$，其中 $j = 0, \dots, n$）

因此，多个特征的参数将使用此公式计算，直到收敛到全局最优。

现在让我们看看如何用 Spark 实现这个多元线性回归，它与我们为单变量线性回归所做的类似，但主要区别在于，对于基于多元回归的模型，我们向模型传递多个列，而不是单个变量。

我们还将看到如何将字符串数据类型的特征转换为 Spark 接受的特征。通常线性回归适用于数值数据，但假设我们有一个字符串数据类型，它会对我们的预测产生影响，我们不能直接忽略它，而是应该

```python
spark = SparkSession.builder.appName('SingleVariableLinearReg').getOrCreate()

from pyspark.ml.regression import LinearRegression

data = spark.read.csv('single_variable_regression.csv',header=True,inferSchema=True)

print("Initial Data")
data.show(3)

#importing the VectorAssembler to convert the features into spark accepted format

from pyspark.ml.linalg import Vectors
from pyspark.ml.feature import VectorAssembler

#Step 2 - Data pre-processing and converting the data to spark accepted format

#converting the feature(s) into spark accepted data format

assembler_object = VectorAssembler(inputCols=['house_size'],outputCol='house_size_feature')

feature_vector_dataframe = assembler_object.transform(data)

print("Data after adding house_size column as a spark accepted feature")

feature_vector_dataframe.show(2)
feature_vector_dataframe.printSchema()

formatted_data = feature_vector_dataframe.select('house_size_feature','price_sold')

print("Consolidated Data with accepted features and labels")
formatted_data.show(3)

#Step 3 - Training our Linear Regression model with single variable

##### Splitting the data into 70 and 30 percent
train_data, test_data = formatted_data.randomSplit([0.7,0.3])

#Defining our Linear Regression
lireg = LinearRegression(featuresCol='house_size_feature',labelCol='price_sold')

#Training our model with training data
lireg_model = lireg.fit(train_data)

#Step 4 - Evaluating of Trained Model
#Evaluating our model with testing data
test_results = lireg_model.evaluate(test_data)
print("Residuals info - distance between data points and fitted regression line")
test_results.residuals.show(4)
print("Root Mean Square Error {}".format(test_results.rootMeanSquaredError))
print("R square value {}".format(test_results.r2))

#Step 5 - Performing Predictions with novel data
#Creating unlabeled data from test data by removing the label in order to get predictions
unlabeled_data = test_data.select('house_size_feature')
predictions = lireg_model.transform(unlabeled_data)
print("\nPredictions for Novel Data")
predictions.show(4)

#Checking our model with new value manually
house_size_coeff=lireg_model.coefficients[0]
intercept = lireg_model.intercept
print("Coeffecient is {}".format(house_size_coeff))
print("Intercept is {}".format(intercept))
new_house_size = 950

#Mimicking the hypothesis function to get a prediction
price = (intercept) + (house_size_coeff)*new_house_size
print("\nPredicted house price for house size {} is {}".format(new_house_size,price))
```

代码 - www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%26.ipynb
数据 - www.github.com/athul-dev/spark-with-python/blob/master/single_variable_regression.csv

```
Initial Data
+-----------+-----------+
|house_size|price_sold|
+-----------+-----------+
|       1490|         60|
|       2500|         95|
|       1200|         55|
+-----------+-----------+
only showing top 3 rows
```

```
Data after adding house_size column as a spark accepted feature
+-----------+-----------+-------------------+
|house_size|price_sold|house_size_feature|
+-----------+-----------+-------------------+
|       1490|         60|          [1490.0]|
|       2500|         95|          [2500.0]|
+-----------+-----------+-------------------+
only showing top 2 rows
```

```
root
 |-- house_size: integer (nullable = true)
 |-- price_sold: integer (nullable = true)
 |-- house_size_feature: vector (nullable = true)
```

```
Consolidated Data with accepted features and labels
+-------------------+-----------+
|house_size_feature|price_sold|
+-------------------+-----------+
|          [1490.0]|         60|
|          [2500.0]|         95|
|          [1200.0]|         55|
+-------------------+-----------+
only showing top 3 rows
```

```
Residuals info - distance between data points and fitted regression line
+-------------------+
|          residuals|
+-------------------+
| -0.695754716981213|
|-1.8378537735848823|
|0.16332547169830036|
|-0.5501179245279957|
+-------------------+
only showing top 4 rows
```

Root Mean Square Error 0.4910271657220829
R square value 0.9903556929009175

```
Predictions for Novel Data
+-------------------+-------------------+
|house_size_feature|         prediction|
+-------------------+-------------------+
|          [850.0]|43.69575471698121|
|         [1300.0]|57.83785377358488|
|         [2000.0]| 79.8366745283017|
|         [2500.0]|  95.550117924528|
+-------------------+-------------------+
only showing top 4 rows
```

Coeffecient is 0.03146443431048867
Intercept is 16.559206221560643
Predicted house price for house size 950 is 46.642681929681125

## 6.2 使用Spark进行逻辑回归

现在，让我们讨论一些分类问题，其中我们想要预测的变量y是一个离散值。并非所有标签都是连续的，有时我们也需要预测类别，这被称为分类。首先，我们将学习和使用一种称为逻辑回归算法的算法，这是当今最流行和广泛使用的算法之一。

这类问题的一个例子是根据肿瘤大小将肿瘤分类为恶性或良性。在这种情况下，我们试图预测的变量y可以被认为取两个可能的值，即零（0）或一（1），对应于我们的例子中的恶性或良性。

y ∈ {0, 1}, [ 其中 0 = 负类 & 1 = 正类 ]

我们将首先研究具有两个类别的分类问题，即正类和负类，然后随着学习的深入，我们将处理多类别问题，其中变量y将取三到四个值，例如零、一、二和三。这被称为多类别分类问题。正如我们已经看到了回归问题的训练集是什么样子，现在让我们看看分类问题的训练集是什么样子。我们将以肿瘤——恶性或良性为例来表示训练集。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_91_0.png)

为了理解字符串索引器的重要性，让我们以预测房价为例，但我们可以看到新的房价数据集有一个名为“区域”的新特征。我们知道，根据房屋所在的区域或地段，房价会有所不同。因此，我们也需要将这个区域特征纳入我们的模型，但由于它是一个地段名称的字符串，我们必须将其转换为Spark可接受的格式，我们使用字符串索引器来完成此操作，它用一个数字表示每个地段，然后该数字被接受并传递给我们的模型。

```python
#代码片段 27

#步骤 1 - 导入数据和必要的库

from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('MultiVariableLinearReg').getOrCreate()

from pyspark.ml.regression import LinearRegression

data = spark.read.csv('multi_variable_regression.csv',header=True,inferSchema=True)

print("初始数据")
data.show(3)

#导入VectorAssembler将特征转换为Spark可接受的格式

from pyspark.ml.linalg import Vectors
from pyspark.ml.feature import VectorAssembler

#步骤 2 - 数据预处理，将任何字符串数据转换为Spark可接受的格式

#导入StringIndexer将区域特征转换为Spark可接受的格式

from pyspark.ml.feature import StringIndexer

#将字符串类型的区域特征转换为Spark可接受的数据格式

string_index_object = StringIndexer(inputCol='area',outputCol='area_feature')
string_indexed_df_object = string_index_object.fit(data)
final_data = string_indexed_df_object.transform(data)

print("将字符串列区域转换为Spark可接受的特征后的数据")
final_data.show(3)

print("我们数据中存在的列和一行示例值\n")
print(final_data.columns)

#步骤 3 - 数据预处理，将数值数据转换为Spark可接受的格式

#将特征转换为Spark可接受的数据格式
#传递多个列作为输入列
assembler_object = VectorAssembler(inputCols=['house_size', 'bedrooms', 'floors','house_age', 'area_feature'],
                                  outputCol='house_features')
feature_vector_dataframe = assembler_object.transform(final_data)

print(feature_vector_dataframe.head(1))
feature_vector_dataframe.printSchema()

formatted_data = feature_vector_dataframe.select('house_features','price_sold')
print("包含可接受特征和标签的整合数据")
formatted_data.show(3)

#步骤 4 - 使用多变量训练我们的线性回归模型

#### 将数据按60%和40%的比例分割
train_data, test_data = formatted_data.randomSplit([0.6,0.4])

#定义我们的线性回归
lireg = LinearRegression(featuresCol='house_features',labelCol='price_sold')

#使用训练数据训练我们的模型
lireg_model = lireg.fit(train_data)

#步骤 5 - 评估训练好的模型

#使用测试数据评估我们的模型
test_results = lireg_model.evaluate(test_data)

print("残差信息 - 数据点与拟合回归线之间的距离")
test_results.residuals.show(4)

print("均方根误差 {}".format(test_results.rootMeanSquaredError))

print("R平方值 {}".format(test_results.r2))

#步骤 6 - 使用新数据进行预测

#通过移除标签从测试数据创建未标记数据
#以便获得预测结果

unlabeled_data = test_data.select('house_features')

predictions = lireg_model.transform(unlabeled_data)

print("\n新数据的预测结果")

predictions.show(4)

#用新值手动检查我们的模型

print("系数为 {}".format(lireg_model.coefficients))

print("\n截距为 {}".format(lireg_model.intercept))

new_house_size = 1750

new_house_number_of_bedrooms = 3

new_house_number_of_floors = 2

new_house_age = 5

#模拟假设函数以获得预测值

new_price = ((lireg_model.intercept) +
(lireg_model.coefficients[0])*new_house_size +
(lireg_model.coefficients[1])*new_house_number_of_bedrooms +
(lireg_model.coefficients[2])*new_house_number_of_floors +
(lireg_model.coefficients[3])*new_house_age)

print("\n对于面积为{}，拥有{}间卧室，{}层楼，房龄为{}年的房屋，预测价格为{}".format(new_house_size,new_house_number_of_bedrooms,new_house_number_of_floors,new_house_age,new_price))
```

代码 – www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%27.ipynb
数据 – www.github.com/athul-dev/spark-with-python/blob/master/multi_variable_regression.csv

```
初始数据
+----------+---------+------+----------+-----------+-----------+
|house_size|bedrooms|floors|house_age|       area|price_sold|
+----------+---------+------+----------+-----------+-----------+
|      1490|        2|     2|        10|Ave Avenue|         60|
|      2500|        3|     2|        20|Ave Avenue|         95|
|      1200|        2|     1|         5|   MG Road|         55|
+----------+---------+------+----------+-----------+-----------+
仅显示前3行
```

```
将字符串列区域转换为Spark可接受的特征后的数据
+------------+----------+-------+-----------+-------------+-----------+--------------+
|house_size  |bedrooms  |floors |house_age  |         area|price_sold |area_feature  |
+------------+----------+-------+-----------+-------------+-----------+--------------+
|        1490|         2|      2|         10|Ave Avenue   |         60|           0.0|
|        2500|         3|      2|         20|Ave Avenue   |         95|           0.0|
|        1200|         2|      1|          5| MG Road     |         55|           1.0|
+------------+----------+-------+-----------+-------------+-----------+--------------+
仅显示前3行
```

我们数据中存在的列和一行示例值

```
['house_size', 'bedrooms', 'floors', 'house_age', 'area', 'price_sold', 'area_feature']
[Row(house_size=1490, bedrooms=2, floors=2, house_age=10, area='Ave Avenue', price_sold=60, area_feature=0.0, house_features=DenseVector([1490.0, 2.0, 2.0, 10.0, 0.0]))]
root
 |-- house_size: integer (nullable = true)
 |-- bedrooms: integer (nullable = true)
 |-- floors: integer (nullable = true)
 |-- house_age: integer (nullable = true)
 |-- area: string (nullable = true)
 |-- price_sold: integer (nullable = true)
 |-- area_feature: double (nullable = false)
 |-- house_features: vector (nullable = true)
```

包含可接受特征和标签的整合数据

```
+-------------------+-----------+
|      house_features|price_sold|
+-------------------+-----------+
|[1490.0,2.0,2.0,1...|         60|
|[2500.0,3.0,2.0,2...|         95|
|[1200.0,2.0,1.0,5...|         55|
+-------------------+-----------+
仅显示前3行
```

残差信息 - 数据点与拟合回归线之间的距离

```
+-------------------+
|          residuals|
+-------------------+
|-2.4620166382101445|
|-1.4706555019066911|
| -7.487567406537167|
|  3.192339375914486|
+-------------------+
仅显示前4行
```

均方根误差 1.1993400384070633
R平方值 0.9949473806252802

新数据的预测结果

```
+-------------------+-------------------+
|      house_features|          prediction|
+-------------------+-------------------+
|[850.0,1.0,1.0,5....|42.462016638210144|
|[900.0,2.0,2.0,15...| 46.47065550190669|
|[1350.0,2.0,2.0,5...| 72.48756740653717|
|[2000.0,3.0,1.0,2... | 81.80766062408551|
+-------------------+-------------------+
仅显示前4行
```

系数为 [0.024579877560926094,10.731076623455326,-1.1354105600235256,-0.14480761315512228,3.1145479300740484]

截距为 4.819476940173717

对于面积为1750，拥有3间卧室，2层楼，房龄为5年的房屋，预测价格为77.0326333563377

如果我们分析这个训练集，并尝试应用我们现在已精通的线性回归算法，可能会得到一条直线，该直线会在数据点的中间位置创建一个阈值，如下图6.10所示。

这里，考虑阈值分类器输出 h_θ(x) 为0.5，如果 h_θ(x) >= 0.5，我们预测为1（恶性）；如果 h_θ(x) < 0.5，我们预测为0（良性）。

在图6.10中，线性回归确实表现出色，它拟合了一条直线，其阈值能以正确的方式分割数据点。因此，从黑色点线发出的绿色左向箭头将该区域内的所有点预测为良性，而蓝色右向箭头则表示该区域内的所有点为恶性。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_92_0.png)

然而，当添加一个肿瘤尺寸更大且为恶性的数据点（如图6.11所示）时，线性回归算法虽然拟合了一条直线，但这里的阈值向右移动了，以适应新遇到的数据点。当这种情况发生时，原本为恶性的数据点也被当作良性处理，如图6.11所示，这导致了不准确的结果。因此，将线性回归应用于分类问题通常不是一个好主意。在第一个例子中，在我们添加这个额外的训练样本之前，线性回归只是运气好，它为我们提供了一个对该特定样本效果良好的假设。但通常，将线性回归应用于数据集时，我们可能运气好，但这通常不是一个好主意。

而且我们还看到，线性回归的假设值 h_θ(x) 可能远大于1，也可能远低于0。这很奇怪，因为我们处理的是标签为0和1的二元分类问题。因此，我们使用逻辑回归算法，它的一个特性是逻辑回归的输出预测值始终在0和1之间，永远不会大于1或小于0。

有人可能会想，为什么叫逻辑回归，“回归”却是一种分类算法？我们不要被这个名字搞混了，这只是在很久以前，像监督学习这样的术语出现之前给它起的名字。逻辑回归实际上是一种分类算法，我们将其应用于标签 y 是离散值（0或1）的场景。

### 6.2.1 逻辑回归的假设表示

在本节中，我们将看到用于表示假设的函数，当我们遇到分类问题时会用到它。

正如我们之前看到的，我们希望逻辑回归分类器输出0到1之间的值，即：0 ≤ h_θ(x) ≤ 1

当我们使用线性回归时，我们得到的假设是：h_θ(x) = θ_0 + θ_1x

让我们修改线性回归的假设函数，并为我们的逻辑回归制定一个假设。对于逻辑回归，我们使用一个函数 g，如下所示：

$$h_{\theta}(x) = g(\theta_0 + \theta_1x)$$

当 $x_0 = 1$ 时，数学上可以写成 $h_{\theta}(x) = g(\theta^T x)$

这里我们将定义函数 $g$ 为：

$$g(z) = \frac{1}{1+e^{-z}}$$

这个函数 g 被称为 sigmoid 函数或逻辑函数。现在应用这个 sigmoid 函数，我们得到下面的表示：

$$h_{\theta}(x) = \frac{1}{1+e^{-(\theta_0 + \theta_1x)}} \quad \text{或} \quad h_{\theta}(x) = \frac{1}{1+e^{-(\theta^T x)}}$$

为了更好地理解，我们可以看下面的图6.12，了解 sigmoid 函数的样子，以及它为什么适合与逻辑回归一起使用。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_93_0.png)

观察上面的图6.12，我们可以看到它从接近0开始，然后上升并超过0.5，接着再次趋于平缓，接近1。所以，这是 sigmoid 函数的图形表示。

这里我们注意到函数在1和0处有渐近线，也就是说，根据上面的图6.12，当 t 趋近于正无穷时，g(t) 趋近于1；同样，如果 t 趋近于负无穷，g(t) 趋近于0。这是因为 g(t) 输出的值在0和1之间，而且我们还有一个初始条件，即 h_θ(x) 必须在0和1之间。

现在我们的假设表示已经准备好了，接下来，我们将理解什么是决策边界，然后将参数 θ 拟合到我们的数据。因此，给定一个训练集，我们需要为参数 theta 选择一个值，然后这个假设将让我们进行预测。

### 6.2.2 决策边界

既然我们已经有了逻辑回归的假设表示，也看到了 sigmoid 函数的样子，让我们试着理解这个假设将如何以及何时预测 y 是0还是1。

正如我们之前看到的，$h_{\theta}(x) = g(\theta^T x)$ 且 $g(t) = \frac{1}{1+e^{-t}}$

假设我们想在 $h_{\theta}(x) \geq 0.5$ 时预测“y=1”，在 $h_{\theta}(x) < 0.5$ 时预测“y=0”。

在图6.13中，我们可以看到当 $t \geq 0$ 时，$g(t) \geq 0.5$。也就是说，当 t 为正时，$g(t)$（sigmoid 函数）等于或大于0.5。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_94_0.png)

因此，假设函数 $h_{\theta}(x) = g(\theta^T x) \geq 0.5$，当 $\theta^T x \geq 0$ 时成立，因为这里 $\theta^T x$ 类似于 t。所以我们看到的是，只要 $\theta^T x \geq 0$，就有“y=1”。

现在让我们考虑另一种情况，当 $h_{\theta}(x) < 0.5$ 时，假设将预测“y=0”。从图6.13中，我们观察到当 t 的值小于0或为负时，$g(t) < 0.5$。类似地，我们可以说，当 $\theta^T x < 0$ 时，$h_{\theta}(x) = g(\theta^T x) < 0.5$。

让我们用这个来加深对逻辑回归假设如何做出这些预测的理解。为此，让我们考虑下面图6.14所示的训练集。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_94_1.png)

我们的假设是 h_θ(x) = g(θ_0+θ_1x_1+θ_2x_2)，我们还没有看到如何拟合这个模型的参数，我们将在下一节中进行。但为了理解这个例子，我们将假设参数 θ、θ_1 和 θ_2 的值分别为 -3、1 和 1。那么对于这些参数值，让我们现在看看假设最终会在哪里预测“y=1 和 y=0”。

使用我们在本节讨论的公式，我们可以说当 θ^Tx ≥ 0 时，假设将预测“y=1”，即：-3 + x_1 + x_2 ≥ 0。这意味着对于任何满足此方程的样本，我们的假设会认为“y=1”的可能性更大，并预测 y=1。重新整理这个方程，我们得到：x_1 + x_2 ≥ 3，现在也可以理解为，只要 x_1 和 x_2 的和等于或大于3，我们的假设就会预测“y=1”。

在图6.14中描绘同样的内容，方程 x_1 + x_2 = 3，因为它类似于一条直线的方程，所以它给出了一条直线，该直线分别穿过 x_1 和 x_2 轴上的点3和3。从图6.14可以清楚地看到，该直线以上的任何点都满足条件 x_1 + x_2 ≥ 3，该区域内的任何点都被预测为“y=1”；相反，该直线以下的点不满足条件 x_1 + x_2 ≥ 3，将被预测为“y=0”。

因此，我们用来分割或帮助区分预测值的这条线被称为决策边界，因为它在正类和负类之间划定了一个边界。

决策边界是假设函数的一个属性，而不是训练集的属性，即它独立于数据点或训练集。我们将看到如何将参数拟合到假设中，届时我们将需要使用训练集来确定参数的值。一旦我们有了这些参数值，就可以用它来定义决策边界。

现在我们知道 h(x) 可以表示什么，接下来我们将学习如何自动选择参数 θ，以便给定一个训练集，我们可以自动将参数拟合到我们的数据。

### 6.2.3 代价函数

现在让我们看看逻辑回归代价函数的定义和工作原理。我们知道，在对 m 个训练样本 – {(x^{(1)},y^{(1)}),(x^{(2)},y^{(2)}),...(x^{(m)},y^{(m)})} 应用基本逻辑回归时，由于它是一种分类技术，我们得到的预测或输出是0或1，即 y ∈ {0,1}。

假设函数为 h_θ(x) = \frac{1}{1+e^{-(θ_0+θ_1x)}} = \frac{1}{1+e^{-(θ^Tx)}}

我们现在必须确定如何选择能完美拟合参数 θ 的值。

假设我们尝试使用与线性回归相同的代价函数，但假设函数 h_θ(x) 是逻辑回归的 h_θ(x)，即 –

J(θ) = \frac{1}{2m} \sum_{i=1}^{m} (h_θ(x^{(i)}) - y^{(i)})^2 , 其中 h_θ(x) = \frac{1}{1+e^{-(θ_0+θ_1x)}} = \frac{1}{1+e^{-(θ^Tx)}}

我们得到的是一个非凸函数，如下图所示。这类非凸函数的问题在于它会有多个局部最小值，而不是只有一个全局最小值。如果一个函数有许多局部最小值，它就不会收敛到全局最小值，在这个过程中，代价无法被最小化或准确计算。因此，我们总是倾向于使用凸函数。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_96_0.png)

所以，我们需要做的是，提出一个不同的、凸的代价函数，这样我们就可以应用梯度下降算法，并确信我们最终会得到全局最小值。

$$CostFunction(h_{(\theta)},y) = \begin{cases} -\log(h_{\theta}(x)) & \text{当 } y = 1 \\ -\log(1 - h_{\theta}(x)) & \text{当 } y = 0 \end{cases}$$

也就是说，如果算法输出一个值，而标记或实际值 y 为 1，那么它必须支付的代价或惩罚是 $-\log(h_{\theta}(x))$。类似地，如果 y 的值为 0，它必须支付的代价是 $-\log(1 - h_{\theta}(x))$。

为了更好地理解这一点，让我们绘制这些函数。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_96_1.png)

场景 1 – 当 y=1 且 $h_{\theta}(x) = 1$ 时，意味着我们的预测是准确的，与实际或标签值一致，在这种情况下，代价将等于 0。相反，如果我们的预测是错误的，比如 $h_{\theta}(x)=0$ 但实际值 y=1，那么代价值将受到很大程度的惩罚，代价将趋向于无穷大。

场景 2 – 类似地，当 y=0 且 $h_{\theta}(x) = 0$ 时，由于我们的预测是准确的，我们的代价也将等于 0，但当 y=0 且 $h_{\theta}(x) = 1$ 时，我们的代价将趋向于无穷大或一个很大的值，这意味着对于这类预测错误的情况，它受到了非常严厉的惩罚。

### 6.2.4 逻辑回归的简化代价函数

我们已经看到了逻辑回归的代价函数，即：

$$CostFunction(h_{(\theta)},y) = \begin{cases} -\log(h_{\theta}(x)) & \text{当 } y = 1 \\ -\log(1 - h_{\theta}(x)) & \text{当 } y = 0 \end{cases}$$

我们也知道，对于二元分类，即我们的输出变量 y 只能是 0 或 1。我们可以简化我们的代价函数，并将上面写的代价函数用一行来表示。

$$CostFunction(h_{(\theta)},y) = -y \log(h_{\theta}(x)) - (1 - y) \log(1 - h_{\theta}(x))$$

现在让我们看看，这个代价函数表示与我们最初写的代价函数有何相似之处。我们知道 y 总是等于 0 或 1，记住这一点，我们可以应用 y 为 0 和 y 为 1 的条件，并将这些 y 值代入我们新的代价函数表示中，观察我们得到什么。

场景 1 – 当 y=1 时，将 y 的值代入 CostFunction 方程，我们得到：

$$CostFunction(h_{(\theta)},y) = -(1) \log(h_{\theta}(x)) - (1 - 1) \log(1 - h_{\theta}(x))$$

因此，当 y=1 时，$CostFunction(h_{(\theta)},y) = - \log(h_{\theta}(x))$

场景 2 – 当 y=0 时，将 y 的值代入 CostFunction 方程，我们得到：

$$CostFunction(h_{(\theta)},y) = -(0) \log(h_{\theta}(x)) - (1 - 0) \log(1 - h_{\theta}(x))$$

因此，当 y=0 时，$CostFunction(h_{(\theta)},y) = - \log(1 - h_{\theta}(x))$

从这些场景中我们可以观察到，在这两种情况下代价函数是相同的。所以，现在让我们使用我们简化的代价函数，并将其代入我们的梯度下降算法，以最小化代价并获得正确的 θ 值或适合我们模型的正确系数。

经过简化，我们最终的代价函数将如下所示：

$$J(\theta) = \frac{1}{m} \left[ \sum_{i=1}^{m} -y^{(i)} \log(h_{\theta}(x^{(i)})) - (1 - y^{(i)}) \log(1 - h_{\theta}(x^{(i)})) \right]$$

给定这个代价函数，为了拟合参数，我们接下来要做的是，尝试找到使 J(θ) 最小化的参数 θ。所以如果我们尝试最小化这个，它将给我们一组参数 θ。最后，如果我们得到一个具有某些特征集 x 的新样本，我们就可以使用我们用来拟合训练集的 θ 来输出我们的预测。

### 6.2.5 逻辑回归的梯度下降

为了最小化代价函数 J(θ)，我们可以使用梯度下降技术。梯度下降技术定义为：

Repeat {

$$\theta_j = \theta_j - \alpha \frac{\partial}{\partial \theta_j} J(\theta)$$

} (同时更新所有 $\theta_j$)

将偏导数计算应用于我们的代价函数 J(θ)，并将此值应用于我们的梯度下降算法，我们得到：

Repeat {

$$\theta_j = \theta_j - \alpha \sum_{i=1}^{m} (h_{\theta}(x^{(i)} - y^{(i)})) x_j^{(i)}$$

} (同时更新所有 $\theta_j$)

我们注意到，梯度下降算法的表示对于逻辑回归和线性回归看起来是相同的。它可能看起来相同，但由于假设函数 $h_{\theta}(x)$ 的定义对于两者是不同的，计算或最终结果可能会有所不同。

### 6.2.6 评估逻辑回归

我们可以使用混淆矩阵来评估逻辑回归，或者任何分类算法或技术。

混淆矩阵基本上是预测条件（或我们预测的标签值）与真实条件（或实际标签值）之间的度量检查。

| | | 真实条件 | |
|---|---|---|---|
| | | 条件为正 | 条件为负 |
| **预测条件** | 预测条件为正 | 真正例 (TP) | 假正例 (FP) 第一类错误 |
| | 预测条件为负 | 假负例 (FN) 第二类错误 | 真负例 (TN) |

图 6.17：混淆矩阵

现在，让我们借助上面预测一个人是否患有癌症（基于判断肿瘤是恶性还是良性）的例子，来理解混淆矩阵中使用的术语。主要有四种结果类型：

- 真正例 (TP)
  我们的模型预测为正，实际标签也为正。
  例如 – 我们的模型预测肿瘤是恶性的，而这个人确实患有癌症。
- 真负例 (TN)
  我们的模型预测为负，实际标签也为负。
  例如 – 我们的模型预测肿瘤是良性的，而这个人没有患癌症。
- 假正例 (FP)
  我们的模型预测为正，但实际标签为负。
  例如 – 我们的模型预测肿瘤是恶性的，但这个人没有患癌症。
- 假负例 (FN)
  我们的模型预测为负，但实际标签为正。
  例如 – 我们的模型预测肿瘤是良性的，但这个人患有癌症。

使用真正例 (TP)、真负例 (TN)、假正例 (FP) 和假负例 (FN) 的值，我们可以推导和计算各种评估指标。

一些最常见的评估指标是：

- 准确率 –
  准确率告诉我们模型预测正确的频率，值越高越好。它计算为真正例和真负例之和除以总人口。这意味着在总人口中我们预测正确了多少。
  $$Accuracy = \frac{\sum TP + \sum TN}{\sum Total Population}$$
- 召回率 或 灵敏度 或 真正例率 (TPR) –
  在所有实际为正的类别中，我们正确预测了多少，即预测为正。它应该尽可能高。召回率计算为总正例除以条件正例，或真正例和假负例之和。
  $$Recall \text{ or } TPR = \frac{\sum TP}{\sum condition positive} = \frac{\sum TP}{\sum TP + \sum FN}$$
- 精确率 –
  在我们预测为正的所有类别中，有多少实际上是正的。精确率计算为总正例除以预测条件正例，或真正例和假正例之和。
  $$Precision = \frac{\sum TP}{\sum condition positive} = \frac{\sum TP}{\sum TP + \sum FP}$$
- 特异度 –
  在所有实际为负的类别中，我们正确预测了多少，即预测为负。特异度计算为总负例除以条件负例，或假正例和真负例之和。
  $$Specificity = \frac{\sum TN}{\sum condition negative} = \frac{\sum TN}{\sum TN + \sum FP}$$

### 6.2.7 基于ROC曲线的二元分类评估

-   假阳性率（FPR）——
    其计算方式为：总假阳性数除以条件阴性数，或除以假阳性与真阴性之和。
    $$FPR = \frac{\sum FP}{\sum \text{condition negative}} = \frac{\sum FP}{\sum TN + \sum FP}$$

所有这些评估指标都是将我们的预测值与真实值进行比较的基本方法。

ROC（受试者工作特征曲线）是一种可用于二元分类的评估指标。它本质上是混淆矩阵衍生指标的可视化。

ROC曲线基本上是灵敏度对1减去特异度的绘图，即真阳性率对假阳性率的绘图，如图6.18所示。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_100_0.png)

图6.18：ROC曲线

为了理解如何评估和解释ROC曲线，我们可以参考图6.19所示的绘图。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_100_1.png)

图6.19：ROC绘图

我们可以注意到一条穿过ROC空间中心的红色对角线，这条线就是随机猜测，它基本上代表了50%的正确概率。如果我们的评估结果位于该线之上，比如该线之上的所有值，如点x、y或z，这意味着我们的模型表现优于随机猜测。相反，如果我们位于该线之下，比如值a、b或c，则意味着我们的模型表现劣于随机猜测。假设我们有绝对完美的分类，那么我们的模型将达到1。因此，ROC值越好，因为它越接近1。

我们现在了解了什么是逻辑回归，为什么使用它，以及如何在执行逻辑回归后评估结果。接下来，我们将使用Spark MLlib来实现逻辑回归技术，并学习评估器的概念以及如何使用它们。

在代码示例中，我们还将看到如何通过使用String Indexers将分类值或字符串值转换为数值分类数据，然后使用One Hot Encoders根据该列中存在的类别数量将包含数值分类数据的列拆分为多个列，从而更好地处理分类值。每一列包含“0”或“1”，对应于它被放置的列。

```python
#Code Snippet 28

#Step 1 - Importing the data and essential libraries
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('SparkLogReg').getOrCreate()

data = spark.read.csv('brain_tumor_dataset.csv',header=True,inferSchema=True)

print("Initial Data")
data.show(3)

#Step 2 - Data pre-processing and converting any categorical data to spark accepted format
from pyspark.ml.feature import VectorAssembler,VectorIndexer,StringIndexer,OneHotEncoder

#Formatting the categorical column - sex
#Creating a String Indexer - To convert every string into a unique number
sex_string_indexer_direct = StringIndexer(inputCol='sex',outputCol='sexIndexer')
indexed_data = sex_string_indexer_direct.fit(data)
final_string_indexed_data = indexed_data.transform(data)
#### Male - 1 and Female 0 or vice versa
#Performing OneHotEncoding - convert this value into an array form
sex_encoder_direct = OneHotEncoder(inputCol='sexIndexer',outputCol='sexVector')
encoded_data = sex_encoder_direct.transform(final_string_indexed_data)
#### Male - [1,0] and Female - [0,1] or vice versa
print("Data after OneHotEncoding")
encoded_data.show(4)
assembler_direct = VectorAssembler(inputCols=['age','sexVector','tumor_size'],outputCol='features')
assembler_data = assembler_direct.transform(encoded_data)
final_data_direct = assembler_data.select('features','cancerous')
print("Consolidated Data with accepted features and labels")
final_data_direct.show(3)
#Step 3 - Training our Logistic Regression model
from pyspark.ml.classification import LogisticRegression
logreg_direct = LogisticRegression(featuresCol='features',labelCol='cancerous')
train_data_direct,test_data_direct = final_data_direct.randomSplit([0.6,0.4])
logreg_model_direct = logreg_direct.fit(train_data_direct)
#Step 4 - Evaluating and performing Predictions on our model
#Evaluating our model with testing data
#Direct Evaluation using Trivial method
predictions_labels = logreg_model_direct.evaluate(test_data_direct)
print("Prediction Data")
predictions_labels.predictions.select(['features','cancerous','prediction']).show(3)
#Evaluation using BinaryClassificationEvaluator
from pyspark.ml.evaluation import BinaryClassificationEvaluator
direct_evaluation = BinaryClassificationEvaluator(rawPredictionCol='prediction',labelCol='cancerous')
AUC_direct = direct_evaluation.evaluate(predictions_labels.predictions)
print("Area Under the Curve value is {}".format(AUC_direct))
print("\nCoefficients are {}".format(logreg_model_direct.coefficients))
print("\nIntercept is {}".format(logreg_model_direct.intercept))
```

代码 - [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%208.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%208.ipynb)
数据 - [www.github.com/athul-dev/spark-with-python/blob/master/brain_tumor_dataset.csv](www.github.com/athul-dev/spark-with-python/blob/master/brain_tumor_dataset.csv)

```
Initial Data
+-------+---+------+-----------+----------+
|   name|age|   sex|tumor_size|cancerous|
+-------+---+------+-----------+----------+
| Roland| 58|  Male|        7.0|         1|
|  Adolf| 65|  Male|        9.0|         1|
|  Klaus| 50|  Male|        3.0|         0|
+-------+---+------+-----------+----------+
only showing top 3 rows

Data after OneHotEncoding
+-------+---+------+-----------+----------+----------+--------------------+
|   name|age|   sex|tumor_size|cancerous|sexIndexer|            sexVector|
+-------+---+------+-----------+----------+----------+--------------------+
| Roland| 58|  Male|        7.0|         1|       0.0|       (1,[0],[1.0])|
|  Adolf| 65|  Male|        9.0|         1|       0.0|       (1,[0],[1.0])|
|  Klaus| 50|  Male|        3.0|         0|       0.0|       (1,[0],[1.0])|
|   Rosh| 26|Female|        2.0|         0|       1.0|           (1,[],[])|
+-------+---+------+-----------+----------+----------+--------------------+
only showing top 4 rows

Consolidated Data with accepted features and labels
+-------------------+----------+
|           features|cancerous|
+-------------------+----------+
| [58.0,1.0,7.0]|         1|
| [65.0,1.0,9.0]|         1|
| [50.0,1.0,3.0]|         0|
+-------------------+----------+
only showing top 3 rows

Prediction Data
+-------------------+----------+----------+
|           features|cancerous|prediction|
+-------------------+----------+----------+
+-------------------+------+------+
| [27.0,0.0,7.2]|    1|    1.0|
|[33.0,1.0,10.5]|    1|    1.0|
| [39.0,0.0,9.0]|    1|    1.0|
+-------------------+------+------+
only showing top 3 rows

Area Under the Curve value is 1.0

Coefficients are [0.3045633881179126,-22.41096777736326,13.723184957381948]

Intercept is -55.70055467873474
```

### 6.2.8 管道

让我们看看管道的用法和实现，以便设置阶段并构建可以轻松重用的模型。Spark管道被指定为一系列阶段，每个阶段要么是一个转换器，要么是一个评估器。这些阶段按顺序运行，输入数据框在通过每个阶段时被转换。

```python
#Code Snippet 29

from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('SparkLogReg').getOrCreate()

data = spark.read.csv('brain_tumor_dataset.csv',header=True,inferSchema=True)

print("Initial Data")

data.show(3)

from pyspark.ml.feature import VectorAssembler,VectorIndexer,StringIndexer,OneHotEncoder

#Stage 1
sex_string_indexer = StringIndexer(inputCol='sex',outputCol='sexIndexer')

#Stage 2
sex_encoder = OneHotEncoder(inputCol='sexIndexer',outputCol='sexVector')

#Stage 3
assembler = VectorAssembler(inputCols=['age','sexVector','tumor_size'],outputCol='features')

from pyspark.ml.classification import LogisticRegression
```

from pyspark.ml import Pipeline

#### 第4阶段

logreg = LogisticRegression(featuresCol='features', labelCol='cancerous')

#### 将4个阶段直接传入Pipeline对象

pipeline_object = Pipeline(stages=[sex_string_indexer, sex_encoder, assembler, logreg])

train_data, test_data = data.randomSplit([0.6, 0.4])

logreg_model = pipeline_object.fit(train_data)

model_results = logreg_model.transform(test_data)

print("预测数据")

model_results.select('cancerous', 'prediction').show(3)

from pyspark.ml.evaluation import BinaryClassificationEvaluator

evaluation_object = BinaryClassificationEvaluator(rawPredictionCol='prediction', labelCol='cancerous')

AUC = evaluation_object.evaluate(model_results)

print("曲线下面积值为 {}".format(AUC))

代码 - [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2029.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2029.ipynb)
数据 - [www.github.com/athul-dev/spark-with-python/blob/master/brain_tumor_dataset.csv](www.github.com/athul-dev/spark-with-python/blob/master/brain_tumor_dataset.csv)

```
初始数据
+------+---+----+-----------+----------+
|  name|age| sex|tumor_size|cancerous|
+------+---+----+-----------+----------+
|Roland| 58|Male|        7.0|         1|
| Adolf| 65|Male|        9.0|         1|
| Klaus| 50|Male|        3.0|         0|
+------+---+----+-----------+----------+
仅显示前3行

预测数据
+----------+----------+
|cancerous|prediction|
+----------+----------+
|         1|       1.0|
|         0|       0.0|
|         1|       1.0|
+----------+----------+
仅显示前3行

曲线下面积值为 1.0
```

# 第7章

## Spark中的树方法

在本章中，我们将学习并实现基于树的方法，使用Spark执行回归和分类。在基于树的方法中，我们会看到预测流程会根据数据中存在的各种特征进行分裂。

通常，在基于树的方法中，一个或多个特征会影响另一个特征，以促进基于组合决策流程的预测。

在学习Spark树方法的背景下，我们将快速理解决策树、随机森林和梯度提升树的基础知识，并主要关注使用Spark实现这些树方法。

### 7.1 决策树

决策树是一种流程图，类似于树结构，其中每个内部节点表示对属性或特征的测试或条件，每个分支代表测试的结果，每个叶节点（终端节点）持有一个类别标签。决策树通过一种算法方法构建，该方法识别基于不同条件分割数据集的方式。

为了更好地理解决策树及其术语，让我们通过一个例子来说明，我们尝试根据过去一年各种天气条件以及我们是否进行了比赛的经验，来预测我们的足球队友是否会参加周日的比赛。也就是说，我们记录了天气条件以及队友在过去一年的周日是否实际出席。

| 天气 | 温度 | 湿度(%) | 风力 | 是否比赛 |
|---|---|---|---|---|
| 阴天 | 热 | 72 | 弱 | 是 |
| 阴天 | 温和 | 77 | 强 | 是 |
| 晴天 | 热 | 82 | 强 | 否 |
| 晴天 | 温和 | 71 | 弱 | 是 |
| 雨天 | 温和 | 76 | 强 | 否 |
| 雨天 | 凉爽 | 71 | 强 | 否 |
| 雨天 | 凉爽 | 72 | 弱 | 是 |
| 阴天 | 热 | 79 | 弱 | 是 |
| 阴天 | 凉爽 | 70 | 强 | 是 |
| 雨天 | 温和 | 70 | 弱 | 是 |
| 晴天 | 温和 | 70 | 弱 | 是 |
| 晴天 | 热 | 77 | 强 | 否 |
| 晴天 | 温和 | 67 | 强 | 是 |
| 雨天 | 温和 | 79 | 弱 | 是 |

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_106_0.png)

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_106_1.png)

对于这种标签（是否比赛）依赖于各种因素或特征的数据，而这些特征又相互依赖，并且可以通过一组条件很好地分裂或区分，对于这种情况，我们可以轻松使用决策树技术来获得更好的结果。

在我们为上述场景生成的决策树中，我们有节点、边、根和叶。

- 节点 – 节点是参与分裂过程的特征。
  例如 – 湿度、风力等。
- 边 – 从一个分裂到下一个节点的结果。
  例如 – 天气分裂 -> 湿度 和 天气分裂 -> 风力
- 根节点 – 执行初始分裂的节点。
  例如 - 天气
- 叶节点 – 预测结果的终端节点。
  例如 – 是否比赛 -> 是 或 否

#### 7.1.1 分裂过程

人们可能会想知道我们根据什么进行分裂，或者我们如何决定在哪些特征上分裂以及基于什么顺序。例如，在上述场景中，我们如何确定根节点是天气，即我们如何弄清楚首先在天气特征上分裂比在湿度特征上分裂更有意义。

我们可以通过一个简单的场景来更好地理解这一点，我们决定最佳分裂。为此，让我们考虑一个简单的数据集，包含三个特征A、B和C，以及两个可能的标签类别X或Y，如下所示-

| A | B | C | 类别标签 |
|---|---|---|-------------|
| 1 | 1 | 1 | X           |
| 1 | 1 | 0 | X           |
| 0 | 0 | 1 | Y           |
| 1 | 0 | 0 | Y           |

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_107_0.png)

在这个例子中，我们显然可以看到，如果我们在特征B上分裂，我们可以得到适当的分裂。也就是说，特征B根据其值清楚地分离了类别标签。因此，首先在这个B特征上分裂将是一个好主意。

假设我们尝试用其他特征进行第一次分裂，我们将得到如下图所示的结果-

##### 第一次分裂直觉

| A | B | C | 标签 | A=0 | A=1 | B=0 | B=1 | C=0 | C=1 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | X | | X | | X | | X |
| 1 | 1 | 0 | X | | X | | X | Y | |
| 0 | 0 | 1 | Y | Y | | Y | | | X |
| 1 | 0 | 0 | Y | | X | Y | | Y | |

图7.4：第一次分裂直觉和可能性

很明显，特征B在第一次分裂时给出了适当的分类。但我们实际需要的是找出一种技术或方法来决定在哪些特征上分裂以及如何分裂。

幸运的是，我们有一些数学方法，如熵和信息增益，用于选择最佳分裂。

#### 7.1.2 熵和信息增益

熵控制决策树如何决定分裂数据。它实际上影响决策树如何绘制其边界。

熵仅仅是无序的度量，我们也可以将其视为纯度的度量。

熵的数学公式是-

$$E(S) = \sum_{i=1}^{c} -p_i log_2 p_i$$

其中'$p_i$'只是数据中标签或类别'i'的频率概率。假设我们只有两个类别，如我们之前的例子，一个正类(X)和一个负类(Y)。因此，这里的'i'可以是+或(-)。所以，如果我们的数据集中总共有100个数据点，其中30个属于正类，70个属于负类，那么'p+'将是3/10，'p-'将是7/10。现在，如果我们尝试计算这种情况下的熵，我们将得到-

$$Entropy = -\frac{3}{10} * log_2\left(\frac{3}{10}\right) - \frac{7}{10} * log_2\left(\frac{7}{10}\right) = 0.88$$

这里的熵大约是0.88。这被认为是高熵，即高度无序，这意味着低纯度。熵的度量范围在0到1之间。

现在我们知道如何度量无序性了。接下来，我们需要一个度量来衡量在给定关于类别标签或目标变量的额外信息（如特征或自变量）时，这种无序性的减少程度。这就是信息增益的作用。它可以用数学表示为 –

信息增益(Y,X) = 熵(Y) – 熵(Y|X)

我们简单地从Y的单独熵中减去给定X时Y的熵，以计算给定关于Y的额外信息X时Y的不确定性的减少。这被称为信息增益。这种不确定性的减少越大，从X中获得的关于Y的信息就越多。

为了保持简单并更好地理解计算，我们可以将信息增益表示如下 -

信息增益 = 父节点的熵 – [加权平均]*子节点的熵

**我们在具有最高信息增益的特征上进行分裂**，让我们用之前的例子来计算和理解决策树如何使用信息增益进行分裂。

| A | B | C | 类别标签 |
|---|---|---|---|
| 1 | 1 | 1 | X |
| 1 | 1 | 0 | X |
| 0 | 0 | 1 | Y |
| 1 | 0 | 0 | Y |

图7.5：简单数据集

在这个数据集中，我们总共有4条记录或观测值，“A”、“B”和“C”是特征，“类别标签”是标签。

让我们逐一计算所有特征的信息增益，并确定哪个特征具有最高的信息增益。

首先，让我们计算父节点的熵，为此我们将所有标签视为父节点，即“类别标签”作为父节点。

为了计算父节点的熵，我们需要找出父节点中存在的示例比例。父节点中存在2种类型（X和Y）的示例，父节点总共包含4个示例。

$p_X$ = 父节点中X示例的数量 / 示例总数

$p_X = \frac{2}{4} = 0.5$

$p_Y$ = 父节点中Y示例的数量 / 示例总数

$p_Y = \frac{2}{4} = 0.5$

接着，父节点的熵将计算为 –

entropy(parent) = - Σ p_X log_2 p_X + p_Y log_2 p_Y
= - [0.5*log_2(0.5) + 0.5*log_2(0.5)] = -[ -0.5 + (-0.5)]
= 1

因此，父节点的熵为1。

现在让我们处理特征，首先检查父节点是否可以被特征‘A’分割。

如果特征‘A’的信息增益大于所有其他特征，那么父节点就可以被特征‘A’分割。

为了找出Grade特征的信息增益，让我们虚拟地用特征‘A’分割父节点。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_110_0.png)

现在，我们需要找出这两个子节点的熵。

右侧子节点(Y)的熵为0，因为该节点中的所有示例都属于同一类别。

让我们找出左侧节点XXY的熵：

在节点XXY中存在两种类型的示例，因此我们需要分别找出该节点中X和Y示例的比例。

p_X = 2/3 = 0.667
p_Y = 1/3 = 0.334

所以，XXY的熵为-

entropy(XXY) = - Σ p_X log_2 p_X + p_Y log_2 p_Y
= - [0.667*log_2(0.667) + 0.334*log_2(0.334)] = -[ -0.38 + (-0.52)]
= 0.9

现在，我们需要用加权平均找出熵（子节点）。

加权平均熵（子节点）的公式-

[加权平均]entropy(children) = $\frac{\text{左侧子节点中的示例数}}{\text{父节点中的总示例数}}$ * 左侧节点的熵 + $\frac{\text{右侧子节点中的示例数}}{\text{父节点中的总示例数}}$ * 右侧节点的熵

父节点中的总示例数：4
左侧子节点中的总示例数：3
子节点中的总示例数：1

[加权平均]entropy(children) = $\frac{3}{4} * 0.9 + \frac{1}{4} * 0 = \mathbf{0.675}$

现在将值代入我们的信息增益公式，我们得到 –
信息增益 = 熵（父节点） – [加权平均]*熵（子节点）
信息增益(A) = 1 – 0.675 = 0.325
特征‘A’的信息增益为 **0.325**

决策树算法选择最高的信息增益来分割/构建决策树。因此，我们需要检查所有特征以分割树。

特征‘C’的信息增益-

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_111_0.png)

左右子节点的熵相同，因为它们包含相同的类别。
节点‘C’的entropy(XY)和entropy(YX)都等于1。
所以，‘C’的加权平均熵（子节点）为：

[加权平均]entropy(children) = $\frac{2}{4} * 1 + \frac{2}{4} * 1 = \mathbf{1}$

因此，信息增益 –
信息增益(C) = 1 – 1 = **0**

最后，让我们计算我们最后一个剩余特征‘B’的信息增益-

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_112_0.png)

在这种情况下，左右子节点的熵将为0，因为该节点中的所有示例都属于同一类别。

因此，‘B’的加权平均熵（子节点）为 –

[加权平均]entropy(children) = $\frac{2}{4} * 0 + \frac{2}{4} * 0 = \mathbf{0}$

因此，特征‘B’的信息增益为-

信息增益(B) = $1 - 0 = \mathbf{1}$

由于我们已经计算了所有特征的信息增益，让我们看看哪个特征具有最高的信息增益，

**信息增益(A) = 0.325**
**信息增益(B) = 1**
**信息增益(C) = 0**

我们知道决策树算法选择具有最高信息增益的特征进行分割以构建决策树。因此，在我们的案例中，我们可以看到特征‘B’具有最高的信息增益。因此，我们的第一次分割将基于这个特征‘B’。最终，我们的决策树将如下所示进行分割 –

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_112_1.png)

当我们使用决策树或任何类似的树方法时，所有这些过程和计算都由Spark处理。

现在让我们学习如何使用我们的Spark实现决策树。

我们将了解决策树的分类和回归实现。

##### 决策树分类器

为了执行决策树分类，让我们考虑乳腺癌数据集，其中包含诸如肿块厚度、细胞大小和细胞形状等特征，目标标签或类别标签为良性或恶性，其中良性和恶性在数据集中分别对应值2和4。

我们还将使用featureImportance方法查看哪个特征主要负责确定类别标签属于良性（2）还是恶性（4）。

```python
#代码片段 30

#步骤1 - 导入数据和必要的库
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('SparkTrees').getOrCreate()

data = spark.read.csv('breast-cancer.csv',header=True,inferSchema=True)

print("初始数据")
data.show(3)

#步骤2 - 数据预处理并将数据转换为Spark接受的格式
from pyspark.ml.feature import VectorAssembler

assembler = VectorAssembler(inputCols=['thickness','cell_size','cell_shape'],outputCol='features')
assembler_data = assembler.transform(data)
final_data = assembler_data.select('features','label')

print("包含特征和标签的整合数据")
final_data.show(3)

#步骤3 - 训练我们的决策模型
##### 将数据按80%和20%的比例分割
train_data,test_data = final_data.randomSplit([0.8,0.2])

from pyspark.ml.classification import DecisionTreeClassifier
dt = DecisionTreeClassifier(labelCol='label',featuresCol='features')
dt_model = dt.fit(train_data)

dt_predictions = dt_model.transform(test_data)

#步骤4 - 评估我们训练好的模型

from pyspark.ml.evaluation import BinaryClassificationEvaluator,MulticlassClassificationEvaluator

eval_obj = BinaryClassificationEvaluator(labelCol='label')

print("曲线下面积值为 {}".format(eval_obj.evaluate(dt_predictions)))

mul_eval_obj = MulticlassClassificationEvaluator(labelCol='label',metricName='accuracy')

print("\n决策树的准确率为 {}".format(mul_eval_obj.evaluate(dt_predictions)))

print("\n预测数据")

dt_predictions.show(3)

print("\n确定哪个特征在决策中起主要作用\n")

print(dt_model.featureImportances)
```

代码 - [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2030.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2030.ipynb)
数据 - [www.github.com/athul-dev/spark-with-python/blob/master/breast-cancer.csv](www.github.com/athul-dev/spark-with-python/blob/master/breast-cancer.csv)

```
初始数据
+----------+----------+-----------+------+
|thickness |cell_size |cell_shape |label |
+----------+----------+-----------+------+
|         5|         1|          1|     2|
|         5|         4|          4|     2|
|         3|         1|          1|     2|
+----------+----------+-----------+------+
仅显示前3行

包含特征和标签的整合数据
+----------------+------+
|        features|label |
+----------------+------+
|[5.0,1.0,1.0]|     2|
|[5.0,4.0,4.0]|     2|
|[3.0,1.0,1.0]|     2|
+----------------+------+
仅显示前3行

曲线下面积值为 1.0

决策树的准确率为 0.9647887323943662

预测数据
+------------------+-----+----------------------------------+----------------------------------+----------+
|          features|label|                      rawPrediction|                         probability|prediction|
+------------------+-----+----------------------------------+----------------------------------+----------+
|      [1.0,1.0,1.0]|    2|[0.0,0.0,334.0,0....|[0.0,0.0,0.985250...|       2.0|
|      [1.0,1.0,1.0]|    2|[0.0,0.0,334.0,0....|[0.0,0.0,0.985250...|       2.0|
|      [1.0,1.0,1.0]|    2|[0.0,0.0,334.0,0....|[0.0,0.0,0.985250...|       2.0|
+------------------+-----+----------------------------------+----------------------------------+----------+
仅显示前3行

确定哪个特征在决策中起主要作用

(3,[0,1,2],[0.06362893724973079,0.857071363800069,0.07929969895020007])
```

这里我们可以看到‘featureImportance’方法给出的结果是 - (3,[0,1,2],[0.06362893724973079,0.857071363800069,0.07929969895020007])，这可以解释为第一个元素，即3是存在的特征数量，第二个元素[0,1,2]是这些特征的索引，最后一个元素就是该特征的重要性值。

它可以被读取和理解为 –

重要性 – [0.06362893724973079,0.857071363800069,0.07929969895020007]

| 重要性值 | 对应索引 | 我们的数据/整合数据中的列名 |
| :--- | :--- | :--- |
| 0.06362893724973079 | 0 (第1列) | thickness |
| 0.857071363800069 | 1 (第2列) | cell size |
| 0.07929969895020007 | 2 (第3列) | cell shape |

具有最高重要性值的特征在决策中起主要作用，在我们的案例中，我们可以看到cell size特征具有最高的重要性，主要负责确定目标值和对我们的模型进行分类。

##### 决策树回归器

为了执行决策树回归，让我们考虑汽车价格数据集，其中包含汽车的尺寸特征，如轴距、高度、长度、宽度，目标标签或类别标签是汽车的价格。

在这里，我们尝试确定哪个尺寸特征主要负责汽车的价格，并了解回归评估器来评估我们的模型。

```python
#代码片段 31

#步骤1 - 导入数据和必要的库

from pyspark.sql import SparkSession
```

spark = SparkSession.builder.appName('SparkDTRegression').getOrCreate()

data = spark.read.csv('car-dimension-price.csv', header=True, inferSchema=True)
print("初始数据")
data.show(3)

##### 步骤 2 - 数据预处理并转换为 Spark 可接受的格式
data.columns
data = data.na.drop()
from pyspark.ml.feature import VectorAssembler
assembler = VectorAssembler(inputCols=['wheel-base', 'length', 'width', 'height'], outputCol='features')
assembler_data = assembler.transform(data)
final_data = assembler_data.select('features', 'price')
print("整合后的特征与标签数据")
final_data.show(3)

##### 步骤 3 - 训练我们的决策模型
##### 将数据按 80% 和 20% 的比例分割
train_data, test_data = final_data.randomSplit([0.8, 0.2])
from pyspark.ml.regression import DecisionTreeRegressor
dt = DecisionTreeRegressor(labelCol='price', featuresCol='features')
dt_model = dt.fit(train_data)
dt_predictions = dt_model.transform(test_data)

##### 步骤 4 - 评估我们训练好的模型
from pyspark.ml.evaluation import RegressionEvaluator
regression_evaluator_r2 = RegressionEvaluator(predictionCol='prediction', labelCol='price', metricName="r2")
R2 = regression_evaluator_r2.evaluate(dt_predictions)
print("R 平方值为 {}".format(R2))

print("\n确定哪个特征在决策中起主要作用")
print(dt_model.featureImportances)

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2031.ipynb](https://www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2031.ipynb)
数据 – [www.github.com/athul-dev/spark-with-python/blob/master/car-dimension-price.csv](https://www.github.com/athul-dev/spark-with-python/blob/master/car-dimension-price.csv)

```
初始数据
+----------+--------+-------+--------+------+
|wheel-base|length  |width  |height  |price |
+----------+--------+-------+--------+------+
|      88.6|  168.8 |  64.1 |   48.8 | 13495|
|      88.6|  168.8 |  64.1 |   48.8 | 16500|
|      94.5|  171.2 |  65.5 |   52.4 | 16500|
+----------+--------+-------+--------+------+
only showing top 3 rows

整合后的特征与标签数据
+-------------------------+------+
|                 features|price|
+-------------------------+------+
|[88.6,168.8,64.1,...| 13495|
|[88.6,168.8,64.1,...| 16500|
|[94.5,171.2,65.5,...| 16500|
+-------------------------+------+
only showing top 3 rows

R 平方值为 0.935772634356986

确定哪个特征在决策中起主要作用
(4,[0,1,2,3],[0.2672879528217998,0.17794220087295273,0.5480700152167093,0.006699831088538142]))
```

重要性 – [0.2672879528217998, 0.17794220087295273, 0.5480700152167093, 0.006699831088538142]

| 重要性值 | 对应索引 | 我们的数据 / 组装后数据中的列名 |
| :--- | :--- | :--- |
| 0.2672879528217998 | 0 (第 1<sup>列</sup>) | 轴距 |
| 0.17794220087295273 | 1 (第 2<sup>列</sup>) | 长度 |
| 0.5480700152167093 | 2 (第 3<sup>列</sup>) | 宽度 |
| 0.006699831088538142 | 3 (第 4<sup>列</sup>) | 高度 |

在这种情况下，我们可以看到宽度特征具有最高的重要性，在决定汽车价格方面起着主要作用。

### 7.2 随机森林

随机森林，顾名思义，由大量作为集成运行的单个决策树组成，它基本上使用许多树，并随机选择特征子集作为分裂点。

在每个分裂点，为每棵树选择一个新的随机特征子集。

它可用于分类和回归问题，其中随机森林中的每棵树输出一个类别预测，得票最多的类别成为我们模型的预测（如果是分类问题）；类似地，如果是回归问题，它取预测值的平均值并将其设置为预测的连续标签。

人们可能会想知道为什么需要在每个分裂点为每棵树选择一个新的随机特征子集。答案是为了避免高度相关的树。假设数据集中有一个非常强大的特征，在这种情况下，大多数树都会将该特征作为其第一个分裂或顶部的分裂，这会导致一组或集成高度相关的树。而对这些高度相关的树进行平均时，方差不会显著降低。因此，通过在每个分裂点为每棵树随机选择特征子集，随机森林使树之间去相关，从而在平均过程中降低了模型的方差。

让我们来实现一个随机森林回归器，它将根据汽车的性能和油耗来预测其价格。我们的数据集包含诸如马力、峰值转速、城市油耗、高速公路油耗等特征，目标标签是汽车本身的价格。我们还将看到哪个性能特征是导致汽车价格的主要因素。

```
##### 代码片段 32

##### 步骤 1 - 导入数据和必要的库
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('SparkRFRegression').getOrCreate()

data = spark.read.csv('car-performance-price.csv', header=True, inferSchema=True)

print("初始数据")
data.show(3)

##### 步骤 2 - 数据预处理并转换为 Spark 可接受的格式
data = data.na.drop()

from pyspark.ml.feature import VectorAssembler
assembler = VectorAssembler(inputCols=['horsepower', 'peak-rpm', 'city-mileage', 'highway-mileage'], outputCol='features')
assembler_data = assembler.transform(data)
final_data = assembler_data.select('features', 'price')
print("整合后的特征与标签数据")
final_data.show(3)

##### 步骤 3 - 训练我们的决策模型

##### 将数据按 80% 和 20% 的比例分割
train_data, test_data = final_data.randomSplit([0.8, 0.2])
from pyspark.ml.regression import RandomForestRegressor

rf = RandomForestRegressor(labelCol='price', featuresCol='features', numTrees=120)
rf_model = rf.fit(train_data)
rf_predictions = rf_model.transform(test_data)

##### 步骤 4 - 评估我们训练好的模型
from pyspark.ml.evaluation import RegressionEvaluator

regression_evaluator_r2 = RegressionEvaluator(predictionCol='prediction', labelCol='price', metricName="r2")
R2 = regression_evaluator_r2.evaluate(rf_predictions)
print("R 平方值为 {}".format(R2))
print("\n确定哪个特征在决策中起主要作用")
print(rf_model.featureImportances)
```

代码 - [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2032.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2032.ipynb)
数据 - [www.github.com/athul-dev/spark-with-python/blob/master/car-performance-price.csv](www.github.com/athul-dev/spark-with-python/blob/master/car-performance-price.csv)

```
初始数据
+-----------+---------+-------------+----------------+-----+
|horsepower|peak-rpm|city-mileage|highway-mileage|price|
+-----------+---------+-------------+----------------+-----+
|        111|     5000|           21|              27|13495|
|        111|     5000|           21|              27|16500|
|        154|     5000|           19|              26|16500|
+-----------+---------+-------------+----------------+-----+
only showing top 3 rows

整合后的特征与标签数据
+-------------------+------+
|           features|price|
+-------------------+------+
|[111.0,5000.0,21...|13495|
|[111.0,5000.0,21...|16500|
|[154.0,5000.0,19...|16500|
+-------------------+------+
only showing top 3 rows

R 平方值为 0.9419320689071943

确定哪个特征在决策中起主要作用
(4,[0,1,2,3],[0.3985693584462228,0.06836379609827922,0.24938467044208645,0.28368217501341153])
```

重要性 – [0.3985693584462228, 0.06836379609827922, 0.24938467044208645, 0.28368217501341153]

| 重要性值 | 对应索引 | 我们的数据 / 组装后数据中的列名 |
| :--- | :--- | :--- |
| 0.3985693584462228 | 0 (第 1<sup>列</sup>) | 马力 |
| 0.06836379609827922 | 1 (第 2<sup>列</sup>) | 峰值转速 |
| 0.24938467044208645 | 2 (第 3<sup>列</sup>) | 城市油耗 |
| 0.28368217501341153 | 3 (第 4<sup>列</sup>) | 高速公路油耗 |

从这个特征重要性信息来看，很明显马力特征是导致汽车价格的主要因素，因为与其他特征相比，它具有最高的特征重要性值。

### 7.3 梯度提升树

术语 Boosting 是一种将弱学习器转换为强学习器的方法。在这里，我们打算对树进行提升。

梯度提升树涉及三个主要实体 –

- 一个需要优化的代价/损失函数
  代价函数量化了预测值与期望值之间的误差，并以单个实数的形式呈现。它基本上用于确定我们的预测与实际标签或目标值相差多远。
- 一个用于进行预测的弱学习器
  弱学习器可以是分类器、预测器等，其表现优于平均水平，其准确率高于随机猜测。无论训练数据上的分布如何，当它尝试标记数据时，它总是会比随机猜测做得更好。比随机猜测做得更好意味着我们的错误率将始终小于 0.5。

##### 决策树在梯度提升中被用作弱学习器。我们也可以对弱学习器的各个组件进行约束，例如其节点、最大层数、分裂点或叶节点。

- 一种通过添加弱学习器来最小化代价/损失函数的加性模型。
  在我们的梯度提升树加性模型中，树是逐棵添加的，模型中已有的树保持不变。随后，在添加树的过程中，会使用梯度下降程序来最小化代价函数。

#### 梯度提升树的一个通用简化流程

1.  首先，我们根据某种权重分布抽取数据样本来训练一个弱模型，其中每个样本都关联一个权重。
2.  接下来，我们增加被模型错误分类的样本的权重（本质上是在错误上惩罚它），并减少被模型正确分类的样本的权重。
3.  最后，根据更新后的权重分布抽取样本来训练下一个弱模型。

根据这个流程，算法总是使用在上一轮中难以学习的数据样本来训练模型，这将导致集成模型擅长学习训练数据的不同部分。本质上就是“提升”那些预测为错误值或错误结果的样本的权重。

现在，让我们来实现一个梯度提升树技术，并基于准确率对梯度提升树、随机森林和决策树进行比较。

我们将使用乳腺癌数据集，该数据集包含诸如 id_number、clump thickness、cell size、cell shape 等特征，以及目标标签类别——良性 (2) 或恶性 (4)。对于本次实现，我们将了解如何导入和使用 'libsvm' 格式的数据集。我们将使用的乳腺癌数据集是 libsvm 格式的，该数据集已经过预处理，属于可直接使用的数据集。

```python
#Code Snippet 33

#Step 1 - Importing the data and all the necessary libraries

from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('SparkTreeComparisions').getOrCreate()

data = spark.read.format('libsvm').load('libsvm-breast-cancer.txt')

print("Libsvm format Data - Fully formatted and ready to use data")

data.show(3)
```

```python
#Step 2 - Training our Tree models
##### Splitting the data into 70 and 30 percent
train_data,test_data = data.randomSplit([0.7,0.3])
from pyspark.ml.classification import GBTClassifier,DecisionTreeClassifier,RandomForestClassifier
gbt = GBTClassifier() #Gradient Boosted Trees
rf = RandomForestClassifier(numTrees=150) #Random Forest with 150 Trees
dt = DecisionTreeClassifier() #Decision Trees
gbt_model = gbt.fit(train_data)
rf_model = rf.fit(train_data)
dt_model = dt.fit(train_data)
gbt_predictions = gbt_model.transform(test_data)
rf_predictions = rf_model.transform(test_data)
dt_predictions = dt_model.transform(test_data)
print("Gradient Boosted Tree Predictions")
gbt_predictions.show(3)
#Step 3 - Evaluating our Trained Model
from pyspark.ml.evaluation import MulticlassClassificationEvaluator
mul_eval_obj = MulticlassClassificationEvaluator(metricName='accuracy')
print("Accuracy of Decision Tree is {}".format(mul_eval_obj.evaluate(dt_predictions)))
print("Feature Importances of Decision Tree {}\n".format(dt_model.featureImportances))
print("Accuracy of Random Forest is {}".format(mul_eval_obj.evaluate(rf_predictions)))
print("Feature Importances of Random Forest {}\n".format(rf_model.featureImportances))
print("Accuracy of GBT is {}".format(mul_eval_obj.evaluate(gbt_predictions)))
print("Feature Importances of GBT {}\n".format(gbt_model.featureImportances))
```

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2033.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2033.ipynb)
数据 – [www.github.com/athul-dev/spark-with-python/blob/master/libsvm-breast-cancer](www.github.com/athul-dev/spark-with-python/blob/master/libsvm-breast-cancer)

```
Libsvm format Data - Fully formatted and ready to use data
+-----+-------------------+
|label|           features|
+-----+-------------------+
|  2.0|(10,[0,1,2,3,4,5,...|
|  2.0|(10,[0,1,2,3,4,5,...|
|  2.0|(10,[0,1,2,3,4,5,...|
+-----+-------------------+
only showing top 3 rows

Gradient Boosted Tree Predictions
+-----+-------------------+----------+
|label|           features|prediction|
+-----+-------------------+----------+
|  2.0|(10,[0,1,2,3,4,5,...|       2.0|
|  2.0|(10,[0,1,2,3,4,5,...|       2.0|
|  2.0|(10,[0,1,2,3,4,5,...|       2.0|
+-----+-------------------+----------+
only showing top 3 rows

Accuracy of Decision Tree is 0.9541284403669725
Feature Importances of Decision Tree
(10,[0,1,2,3,4,5,6,8],[0.013364966827984295,0.02968777933807465,0.8030579970505796,0.05718773576076717,0.0013226687818967816,0.019695740588608433,0.024668402607831135,0.05101470904425795])

Accuracy of Random Forest is 0.9766355140186916
Feature Importances of Random Forest
(10,[0,1,2,3,4,5,6,7,8,9],[0.01260954816747222,0.03839613477742716,0.2772709823778001,0.2750452698251106,0.020164117502362154,0.1104786462665907,0.08420655421869473,0.10672561382201107,0.07220891408617425,0.0028942189563570513])

Accuracy of GBT is 0.9846153846153847
Feature Importances of GBT
(10,[0,1,2,3,4,5,6,7,8,9],[0.01295218934061106,0.06400770689578573,0.29296863490871017,0.240072249179513,0.020182305762243048,0.04971570054470118,0.1316500601037912,0.12225750694073848,0.06088058194502535,0.005313064378880777])
```

从上面的输出我们可以观察到，梯度提升树的准确率最高，其次是随机森林，然后是决策树（基于我们的乳腺癌数据集）。

此外，如果我们查看所有三种树的特征重要性输出，我们可以看到第2个索引的值最高，这个第2个索引对应于数据集中的第3列，即细胞大小特征。

我们现在能够轻松地解释、处理和实现监督学习模型。我们也能够评估我们的训练模型并进行预测。因此，我们可以自豪地说，我们是 Spark 中监督学习方面的专家，但这还不够，因此在下一章中，我们还将学习 Spark 中的无监督学习技术。

# 第 8 章

## Spark 中的无监督学习

到目前为止，我们一直在处理监督机器学习模型，其中我们的数据具有一些特征和相应的标签或目标值。由于这种设置，我们能够训练模型或从这些特征加标签的数据中学习，并对新数据进行预测，即向我们训练好的模型提供一组特征，它会为我们预测给定特征集对应的目标标签。

假设在实际场景中，我们可能没有带有任何标签或目标值的数据，它可能只有一组特征，我们需要从这些数据中找出一些模式或见解。那么现在，这就是我们的无监督学习发挥作用的时候了。

在无监督学习技术中，我们通常试图从数据中发现和创建模式或分组，而不是试图基于特征和目标值进行预测或分类，因为数据本身可能不包含任何目标值。因此，为了解决这个问题，我们应用一种称为聚类的技术，我们可以将其视为创建标签的一种尝试。我们输入一些未标记的数据，我们的无监督算法会返回该数据的可能聚类。也就是说，我们只有特征的数据，我们想看看数据中是否存在任何模式，这些模式可以让我们创建一些组或聚类。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_124_0.png)

在进行无监督学习时需要注意的一点是，与监督学习不同（在监督学习中，我们可以通过将模型的预测与实际标签进行比较来计算模型的正确性或性能），我们将无法轻易确定无监督模型的正确性，因为由于数据中缺少目标或实际标签，我们无法将预测与任何参考进行比较。

我们通常基于领域知识和对问题的深入理解来判断模型的正确性。假设我们正在处理一个没有标签列的乳腺癌数据集，凭借我们的领域专业知识和手头的数据，我们知道只有两种可能的类型——良性和恶性。了解这一点后，我们可以预期该模型会产生两个聚类。现在应用无监督学习技术，我们的模型可能会将数据分成两个聚类，即良性和恶性，这也正是我们所期望的。因此，这种方法可以被视为衡量我们模型正确性的有效手段之一。

让我们来学习最常见且非常有效的基于无监督学习的聚类技术——K-均值聚类。

## 8.1 K-均值聚类算法

K均值算法是一种迭代算法，它试图将数据集划分为‘k’个预定义的、互不重叠的簇或子组，其中每个数据点仅属于一个组。它试图使簇间的数据点尽可能相似，同时使簇本身尽可能不同或尽可能远离。它将数据点分配给某个簇，使得数据点与该簇质心（属于该簇的所有数据点的算术平均值）之间的距离平方和最小。簇内变化越小，同一簇内的数据点就越同质（相似）。

让我们通过一些可视化快速了解K-均值聚类算法的工作原理。

假设我们有一个如图8.2所示的数据集，并尝试将其聚类为两个簇。因此，第一步是随机初始化两个点，称为簇质心，在图8.3中用两个叉号表示——

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_125_0.png)

我们知道K-均值是一种迭代算法，执行两个主要操作。第一个是簇分配操作，第二个是移动质心操作。

K-均值循环中的第一步是簇分配。也就是说，它遍历所有数据点，换句话说，遍历图中显示的每一个绿点，并根据它更接近红色簇质心还是蓝色簇质心，将每个数据点分配给两个簇质心之一，如图8.4所示。

K-均值循环中的第二步是移动质心。也就是说，我们将取这两个簇质心中的每一个，并将它们移动到同色点的平均位置。在我们的例子中，我们取所有红色数据点的平均值，即所有红点位置的平均值，并将红色簇质心（红色叉号）移动到该位置，然后对蓝色数据点进行类似的计算，并相应地移动蓝色质心。此步骤如图8.5所示。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_126_0.png)

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_126_1.png)

由于这是一个循环，我们再次执行簇分配操作，再次遍历数据点，并根据它更接近红色还是蓝色簇质心，将其分配给两个簇质心（红色或蓝色）之一，如图8.6所示。

然后我们进行第二步，即根据红色和蓝色数据点的平均位置移动质心，如图8.7所示。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_126_2.png)

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_126_3.png)

让我们再进行一次迭代。在执行另一次簇分配和移动质心操作后，我们得到如图8.8和图8.9所示的结果。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_127_0.png)

因此，最终我们成功地使用K-均值聚类技术将数据点聚类为两个不同的簇。假设我们从这一点开始继续运行额外的K-均值迭代，簇质心和点的颜色（簇分配）将不再改变。因此，我们可以确认，在这一点上，K-均值已经收敛，并且在寻找我们的簇方面做得相当好。

### 8.1.1 K-均值聚类算法的简化数学表示

K-均值算法接受两个输入。第一个是参数K，即我们希望在数据中找到的簇的数量（我们将在下一节学习如何选择K值）。第二个参数是未标记的数据本身。

K-均值算法

给定训练数据 – { x⁽¹⁾, x⁽²⁾, x⁽³⁾,……,x⁽ᵐ⁾ }

m – 训练样本总数

K – 簇的总数

k – 介于1到K之间的簇索引值

随机初始化K个簇质心 μ₁, μ₂, μ₃,……, μₖ

```
Repeat {
    for i=1 to m (簇分配操作)
        c⁽ⁱ⁾ = 与 x⁽ⁱ⁾ 最近的簇质心的索引（从1到K）
    for k=1 to K (移动质心操作)
        μₖ = 分配给簇k的点的平均值（均值）
}
```

在第一步，即簇分配操作中，我们试图找到簇质心与数据点之间的最近距离，并将该质心索引值分配给 $c^{(i)}$，我们可以通过找到使簇质心与数据点之间距离最小化的k值来实现这一点。

$$c^{(i)} = \min_k ||x^{(i)} - \mu_k||^2$$

即选择与我们的训练样本具有最小平方距离的簇质心。

第二步，移动质心操作。我们所做的是，对于从1到K（簇总数）的每个簇质心，$\mu_k$ 被设置为分配给簇k的数据点的平均值。

例如——假设我们想要计算 $\mu_2$ 的更新质心，在这种情况下，假设数据点 $x^{(1)}, x^{(2)}, x^{(5)}, x^{(7)}, x^{(15)}$ 属于 $\mu_2$。

这也意味着，
$c^{(1)} = 2, c^{(2)} = 2, c^{(5)} = 2, c^{(7)} = 2, c^{(15)} = 2$

那么，$\mu_2 = \frac{1}{5}[x^{(1)} + x^{(2)} + x^{(5)} + x^{(7)} + x^{(15)}]$

因此，这负责将簇质心移动到新位置，该位置是属于该特定质心的数据点位置的平均值。

### 8.1.2 确定用于K-均值算法的簇数量

首先，我们计算k值的误差平方和。误差平方和定义为簇中每个成员与其质心之间距离的总和。

我们也可以将其视为我们的代价函数——

让我们考虑——

K = 簇的数量

$c^{(i)}$ = 样本 $x^{(i)}$ 当前被分配到的簇的索引（1,2....,K）

$\mu_k$ = 簇质心k

$\mu_{c^{(i)}}$ = 样本 $x^{(i)}$ 被分配到的簇质心

例如：如果 $x^{(i)}=7, c^{(i)}=7, \mu_{c^{(i)}} = \mu_7$

代价函数= $J(c^{(1)}, .. c^{(m)}, \mu_1, ... \mu_m) = \frac{1}{m} \sum_{i=1}^m ||x^{(i)} - \mu_{c^{(i)}}||^2$

我们可以看到，代价函数的形式是我们在前一章见过的误差平方和函数。可以观察到，代价函数计算的是簇中每个成员与其质心之间距离的总和。

现在，为了选择用于K-均值算法的簇数量，我们可以使用一种称为肘部法则的常用方法。

### 8.1.3 用于确定正确簇数量的肘部法则

在肘部法则中，我们将K值与代价函数或误差平方和进行绘图，我们注意到误差随着k值的增大而减小，这是因为随着簇数量的增加，由于有更多簇可用于容纳数据点，数据点与质心之间的距离减小了。

肘部法则的目标是选择代价函数或误差平方和急剧下降的K值。这在图中产生一个“肘部”效应，如下图8.10所示，因此得名。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_129_0.png)

从上图我们可以看到，代价函数有一个急剧下降，这个下降发生在对应的簇数量等于3时，因此在使用K-均值算法时，我们可以选择3作为我们的簇数量。

### 8.1.4 用于确定正确簇数量的轮廓系数

轮廓系数是决定从数据中形成多少个簇的更好度量。它为每个数据点计算，其数学表示为——

轮廓系数（轮廓值） = $\frac{(x-y)}{\max(x,y)}$

$y$ -到同一簇中其他数据点的平均距离（平均簇内距离）。

$x$ –到最近邻簇数据点的平均距离（最近簇距离的平均值）

该系数在-1到1之间变化。当值接近1时，表明该实例接近其所属簇，并且属于正确的簇。

反之，如果值接近-1，则意味着该值被分配到了错误的簇。

例如，如果我们参考图8.11所示的图表，其中轮廓系数（Silhouette Score）是针对簇数K绘制的。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_130_0.png)

从上图我们可以推断，当k等于3时，我们的模型达到了局部最优，而为了达到全局最优并获得更好的结果，簇数k本应选择5。这种方法更有效，因为它使得关于最优簇数的决策更有意义且更清晰。我们可以使用Spark内置的聚类评估器（Clustering Evaluator）来计算轮廓系数。

### 8.1.5 K-Means算法的数据缩放

实际上，数据集包含的特征在量级、单位和范围上差异很大。当特征的尺度不相关或具有误导性时，建议对数据集执行归一化；当尺度有意义时，则可以忽略。

使用欧几里得距离度量的算法对量级敏感。这里，特征缩放有助于对所有特征进行等权重处理。

也就是说，如果数据集中的某个特征与其他特征相比尺度很大，那么在那些测量欧几里得距离的算法中，这些大尺度特征会占据主导地位，需要进行归一化。

由于我们的K-Means在簇分配操作中使用欧几里得距离来测量数据点与簇质心之间的距离，因此使用特征缩放是合理且重要的。我们可以使用Spark内置的StandardScaler函数非常快速轻松地执行特征缩放。此外，Spark的StandardScaler函数还提供了使用均值或标准差进行缩放的选项。

让我们开始使用Spark实现K-means聚类算法。为了理解K-means的重要性和可能用途，我们将采用一个实际场景，即帮助电信或移动服务提供商高效地设置其网络基站，以便通过提供更好的连接性来服务其客户。

假设一家移动服务提供商，比如Airtel，联系我们说他们引入了一个名为“Open Network”的新应用程序，公司要求用户在遇到移动网络问题时，通过该应用提交请求，对所在区域的基站进行投诉。公司已经收集了提交投诉的用户数据集。公司提供的数据集包含了遇到这些网络问题的客户的位置详情。也就是说，假设客户X遇到网络问题，他/她通过Open Network应用提交投诉，而提交此投诉时，客户遇到的网络问题很可能是因为该区域或地点的网络覆盖较弱。因此，公司在收到投诉时记录了位置详情，即纬度和经度。我们的任务是处理这些位置数据，并向公司建议几个地点，在这些地点建立新基站或将现有基站移动到该位置，将增加覆盖范围，并为所有提交投诉的用户提供便利。

```python
#Code Snippet 34

#Step 1 - Importing the Data and Required Libraries
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('K-MeansClustering').getOrCreate()

data = spark.read.csv('latitude_longitude.csv',header=True,inferSchema=True)

print("Initial Data")
data.show(4)

from pyspark.ml.clustering import KMeans
from pyspark.ml.feature import VectorAssembler

assembler = VectorAssembler(inputCols=['latitude','longitude'],outputCol='features')

final_assembled_data = assembler.transform(data)
```

```python
print("Consolidated Data with features")
final_assembled_data.show(4)
#Step 3 - Training our K-Means Model
#Since our Initial Data is well scaled, we can pass it
directly to our K-Means
kmeans = KMeans(featuresCol='features',k=3)
kmeans_model = kmeans.fit(final_assembled_data)
#Step 4 - Displaying the predictions
predictions = kmeans_model.transform(final_assembled_data)
print("Prediction Data")
predictions.show(4)
centres = kmeans_model.clusterCenters() #Determining the
centroids of the cluster
print("The company can setup 3 of their towers at these
locations- latitudes and longitudes for optimal network
coverage")
cluster_list=[]
i=1
for centre in centres:
    cluster_list.append(centre)
    print("{} - {}".format(i,centre))
    i=i+1
print("\nDetermining the number of users that belongs to each
clusters")
predictions.groupBy('prediction').count().show()
#Step 4 -Evaluating our model
from pyspark.ml.evaluation import ClusteringEvaluator
evaluator_object =
ClusteringEvaluator(predictionCol='prediction',featuresCol='features')
Silhouette_Score = evaluator_object.evaluate(predictions)
print("The Silhouette Score when k=3 is
{}".format(Silhouette_Score))
```

```python
print("\nWithin set Sum of Square Error {}\n".format(kmeans_model.computeCost(final_assembled_data)))
print("-"*50)

#Additional Info Step - Performing K-Means with Scaled Features

#### Example of Scaling the Data and performing K-Means

from pyspark.ml.feature import StandardScaler

scalar_object = StandardScaler(inputCol='features',outputCol='ScaledFeatures')

scalar_model = scalar_object.fit(final_assembled_data)

final_scaled_data = scalar_model.transform(final_assembled_data)

print("\nConsolidated Data with Scaled Features")
final_scaled_data.show(4)

scaled_kmeans = KMeans(featuresCol='features',k=5)
scaled_kmeans_model = scaled_kmeans.fit(final_scaled_data)

scaled_predictions = scaled_kmeans_model.transform(final_scaled_data)

print("Prediction Data")
scaled_predictions.select('latitude','longitude','ScaledFeatures','prediction').show(4)

scaled_centres = scaled_kmeans_model.clusterCenters()

print("Scaled Tower Locations {}".format(scaled_centres))

Scaled_Silhouette_Score = evaluator_object.evaluate(scaled_predictions)

print("\nThe Silhouette Score when k=5 is {}".format(Scaled_Silhouette_Score))

print("\nWithin set Sum of Square Error {}".format(scaled_kmeans_model.computeCost(final_scaled_data)))

print("\nDetermining the number of users that belongs to each clusters")

scaled_predictions.groupBy('prediction').count().show()
```

代码 - [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2034.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2034.ipynb)
数据 - [www.github.com/athul-dev/spark-with-python/blob/master/latitude_longitude.csv](www.github.com/athul-dev/spark-with-python/blob/master/latitude_longitude.csv)

```
Initial Data
+-------------+---------------+
|     latitude|      longitude|
+-------------+---------------+
|          0.0|            0.0|
|32.8247811394|-116.870394352|
| 45.326414382|-117.807811103|
|39.4708861702|-119.659926097|
+-------------+---------------+
only showing top 4 rows
```

```
Consolidated Data with features
+-------------+---------------+-----------------------------------+
|     latitude|      longitude|                          features|
+-------------+---------------+-----------------------------------+
|          0.0|            0.0|                          (2,[],[])|
|32.8247811394|-116.870394352|[32.8247811394,-1...|
| 45.326414382|-117.807811103|[45.326414382,-11...|
|39.4708861702|-119.659926097|[39.4708861702,-1...|
+-------------+---------------+-----------------------------------+
only showing top 4 rows
```

```
Prediction Data
+-------------+---------------+-----------------------------------+------------+
|     latitude|      longitude|                          features|  prediction|
+-------------+---------------+-----------------------------------+------------+
|          0.0|            0.0|                          (2,[],[])|           1|
|32.8247811394|-116.870394352|[32.8247811394,-1...|           2|
| 45.326414382|-117.807811103|[45.326414382,-11...|           0|
|39.4708861702|-119.659926097|[39.4708861702,-1...|           0|
+-------------+---------------+-----------------------------------+------------+
only showing top 4 rows
```

公司可以在这些位置（纬度和经度）建立3个基站以获得最佳网络覆盖
1 - [ 39.5739463 -121.24864999]
2 - [0. 0.]
3 - [ 34.52887063 -116.34533272]

```
Determining the number of users that belongs to each clusters
+------------+-------+
|  prediction|  count|
+------------+-------+
|           1|  27683|
|           2| 233916|
|           0| 197941|
+------------+-------+
```

当k=3时的轮廓系数为0.7182721127396141

簇内平方误差和为4020452.566094318

```
Consolidated Data with Scaled Features
+-------------+---------------+-----------------------------------+-----------------------------------+
|     latitude|      longitude|                          features|                    ScaledFeatures|
+-------------+---------------+-----------------------------------+-----------------------------------+
|          0.0|            0.0|                          (2,[],[])|                          (2,[],[])|
|32.8247811394|-116.870394352|[32.8247811394,-1...|[3.52019771373825...|
| 45.326414382|-117.807811103|[45.326414382,-11...|[4.86089883133903...|
```

# 第9章

## 使用Spark进行自然语言处理

到目前为止，我们处理的数据集大多是定量的数值度量或某种结构化的数据。但是，如果我们的机器学习模型能够从文本、句子、段落、对话等中生成一些洞察，那将是有趣且令人兴奋的。这个从人类语言中阅读、理解和提取意义的过程被称为自然语言处理。

自然语言处理是机器学习中一个非常庞大的领域，拥有自己的一套算法和特征。在本章中，我们将介绍自然语言处理的基础知识，并主要关注如何使用Spark实现自然语言处理。

自然语言处理的一些主要用途和应用包括——语音识别、新闻文章聚类、反馈分析、聊天机器人、垃圾邮件检测等。

自然语言处理的基本具体步骤或流程是——

-   创建语料库——即收集所有文档或文本
-   将单词转换为数字或某种矩阵
-   使用数字数据或矩阵比较文档的特征

将这些包含单词和文本的文档或语料库转换为我们的机器学习模型能够理解的东西的一种通用方法是，由于大多数这些算法接受纯数值输入，我们必须将这些单词转换为充满数字的矩阵。我们可以通过“TF-IDF”方法来实现这一点。TD-IDF代表词频-逆文档频率。

让我们考虑一个场景，我们有两个文档——“早期人类”和“现代人类”。为了将单词转换为数字表示，我们可以快速对它们进行单词计数。在这种情况下，我们可以如下表示：

“早期人类” – (早期, 现代, 人类) – (1,0,1)
“现代人类” – (早期, 现代, 人类) – (0,1,1)

这种方法被称为词袋模型方法，其中我们首先尝试找出文档语料库中存在的所有可能单词，在我们的例子中，我们最终得到早期、现代和人类。然后，我们针对这些可能存在的单词对每个文档执行简单的单词计数，以获得每个文档中存在的单词的向量表示。因此，通过这种方式，我们可以将文档中的单词转换为数字向量。

现在我们有了词袋，它不过是文档中存在的单词表示为单词计数的向量。由于这些是N维空间中的向量，我们也可以使用余弦相似度来比较这些向量。

$$similarity(X,Y) = cos(\theta) = \frac{X \cdot Y}{||X|| ||Y||}$$

我们现在可以根据实际的单词计数来比较这些文档的相似程度。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_137_0.png)

词袋模型存在一些挑战，例如缺乏语义意义和上下文、会为我们的分析增加噪音的停用词，以及对某些单词的不当加权等。我们可以通过根据单词在语料库中的频率调整单词计数来改进词袋模型，即通过单词在所有文档中出现的频率来重新缩放单词的频率，使得像“the”、“a”（停用词）这样在其他文档中也频繁出现的单词的得分受到惩罚。这种方法被称为“**词频-逆文档频率**”。(TF-IDF)

TF-IDF是一种统计度量，用于评估一个单词在语料库（文档集合）中对一个文档的相关性。这是通过乘以两个指标来完成的：一个单词在文档中出现的次数，以及该单词在一组文档中的逆文档频率。

词频 – 词频是一个单词在文档中出现的次数。它基本上决定了该术语在该文档中的重要性。

$$tf_{x,y} = \text{x在y中的频率，即术语x在文档y中出现的次数}$$

逆文档频率 - 逆文档频率是一个单词在文档语料库中出现的次数。它基本上决定了该术语在语料库中的重要性。这意味着一个单词在整个文档集合中是常见还是罕见。它越接近0，单词就越常见。这个指标可以通过取文档总数，除以包含该单词的文档数量，并计算对数来得到。

将这两个数字相乘就得到了一个单词在文档中的TF-IDF分数。分数越高，该单词在该特定文档中就越相关。

idf(术语) = 文档总数的对数除以包含该术语的文档数

术语x在文档y中的TF-IDF的数学表示——

$$w_{x,y} = t_{x,y} * log \left( \frac{N}{df_x} \right)$$

其中，

$$t_{x,y} = \text{x在y中的频率}$$

$df_x$ = 包含x的文档数

N = 文档总数

我们可以将这种TF-IDF方法总结为使用单词计数机制，并考虑该术语在该文档中出现的频率，并使用逆文档频率通过确定该术语在语料库中出现的次数来基本确定该术语的重要性。

## 9.1 自然语言处理（NLP）中正则表达式的基本理解

正则表达式是一种模式或特殊的文本字符串，用于描述搜索模式或一定数量的文本。

正则表达式用于对文本执行模式匹配和“搜索与替换”功能。由于我们正在处理自然语言处理，我们可能需要经常执行此类操作，这时我们对正则表达式的理解就会派上用场。

由于我们使用Python进行实现，让我们借助Python的正则表达式（re）库快速理解正则表达式，即Python有一个名为`re`的内置包，可用于处理正则表达式。

Python的正则表达式库（re）有几个重要函数，例如——

-   search – 如果字符串中存在匹配的术语，则返回一个对象
    search函数在字符串或文本中搜索匹配项，如果找到匹配项，则返回一个匹配对象，我们可以使用匹配对象本身调用和使用各种方法。如果有多个匹配项，则只返回第一个匹配项。我们能够使用各种元字符和特殊序列作为搜索项。
    示例 – text = “Spark is Awesome”
    match_object = re.search("\s",text) -> 返回一个匹配对象，该对象在第一个空白字符处分割
    x.start() -> 返回第一个分割（第一个空白字符）的位置，在我们的例子中是5。
    匹配对象的一些方法是——
        -   string – 返回传递给search()函数的字符串
        -   span() – 返回一个包含匹配的开始和结束位置的元组
        -   group() – 返回匹配的完整字符串部分
-   split – 返回一个列表，其中字符串在每个匹配项处被分割
    split函数顾名思义，在遇到匹配项时将文本分割成单词列表。
    示例 – text = “Spark is Awesome”

从代码片段的输出中，我们可以说，对于公司来说，将3个塔台放置在位置(39.5739463, -121.24864999)、(0.0, 0.0)和(34.52887063 -116.34533272)是理想的，以便为提出投诉的用户解决网络问题。

我们还可以看到属于某些聚类的用户数量。

从输出中，我们还可以验证轮廓系数以选择正确的聚类数量，即对于该问题和给定的数据集，要使用的正确聚类数量是3，因为k=3时的轮廓系数高于选择k=5时。但这又取决于领域知识和需求本身，假设公司只准备设置或安装3个塔台，那么在这种情况下，无论其他任何k值的轮廓系数有多高，我们都应该使用聚类数量为3。

最后，我们学习了Spark中各种类型的机器学习技术，并且在此过程中还了解了各种用例和对不同类型数据的预测。接下来，让我们运用我们的机器学习知识，使用Spark进行一些自然语言处理。

| 纬度 | 经度 | 缩放特征 | 预测 |
|---|---|---|---|
| 0.0 | 0.0 | (2,[],[]) | 1 |
| 32.8247811394 | -116.870394352 | [3.52019771373825... | 2 |
| 45.326414382 | -117.807811103 | [4.86089883133903... | 4 |
| 39.4708861702 | -119.659926097 | [4.23293982267510... | 0 |

仅显示前4行

缩放后的塔台位置 [array([  37.90174966, -121.11197126]), array([0.,
0.]), array([  34.30144762, -116.23467335]), array([  40.41046393,
-116.42511872]), array([  44.2344904 , -121.80042939])]

当k=5时的轮廓系数为0.6839381225555261

组内平方误差和 2404274.6532758037

确定属于每个聚类的用户数量

| 预测 | 计数 |
|---|---|
| 1 | 27683 |
| 3 | 14087 |
| 4 | 44817 |
| 2 | 215852 |
| 0 | 157101 |

`re.split("\s",text)` -> 这里我们根据空格来分割文本，因此得到一个列表，对应为 – ["Spark","is","Awesome"]

-   findall – 返回包含所有匹配项的列表
`findall`函数顾名思义，用于查找字符串或文本中某个术语的所有出现位置。
示例 – text = “Apache Spark”
`re.findall(“pa”,text)` -> 结果为列表 [“pa”,”pa”]
如果没有匹配项，则返回一个空列表。

-   sub – 用一个字符串替换一个或多个匹配项
`sub`函数用于将匹配的术语替换为我们选择的文本。
示例 – text = “ideal filename format”
`re.sub("\s","_",text)` -> 这里我们尝试用下划线替换所有空格，因此该函数的输出是一个字符串 – ideal_filename_format

### 9.1.1 元字符和特殊序列

正则表达式中的元字符是具有特殊含义的字符。它们通常被认为是正则表达式的构建块。

下面展示了一些最常见和最重要的元字符，同时让我们使用一个示例文本= “Apache Spark is for all”

| 字符 | 描述 | 实现示例 |
| :--- | :--- | :--- |
| . (点号) | 用于替换一个或多个字符 | `re.findall("Sp.k",text)`<br>返回 -> [‘Spark’] |
| [] | 定义一个字符集 | #查找文本中所有<br>#从a到f的小写字符<br>`re.findall("[a-f]",text)`<br>返回 -> [‘a’,’c’,’e’,’a’,’f’,’a’] |
| ^ | 从句子中选择那些文本或单词，并确定搜索词是否出现在句子的开头。 | `re.findall("^Spark",text)`<br>返回 -> []<br>`re.findall("^Apache",text)`<br>返回 -> [‘Apache’] |
| $ | 从句子中选择那些文本或单词，并确定搜索词是否出现在句子的末尾。 | `re.findall("all$",text)`<br>返回 -> [‘all’]<br>`re.findall("Apache$",text)`<br>返回 -> [] |
| * | 从句子中选择那些文本或单词，如果搜索词包含其最后一个字符的0次或多次出现。 | `re.findall("ac*",text)`<br>返回 -> [‘ac’,’a’,’a’] |
| + | 从句子中选择那些文本或单词，如果搜索词包含其最后一个字符的1次或多次出现。 | `re.findall("ac+",text)`<br>返回 -> [‘ac’] |
| {} | 从句子中选择那些文本或单词，如果搜索词在其最后一个字符的花括号内包含指定的出现次数。 | `re.findall("a{2}",text)`<br>返回 -> ['all'] |
| \| | 基本上像一个OR运算符，如果句子中存在“\|”运算符内定义的搜索词，则选择句子中存在的那些文本或单词。 | `re.findall("Apache\|Spark",text)`<br>返回 -> ['Apache','Spark'] |

### 9.1.2 特殊序列

特殊序列是一个‘\’后跟下表中的一个字符，具有特殊的含义和功能。

text = “Apache Spark 2 _is_ the $best”

| 字符 | 描述 | 实现示例 |
|---|---|---|
| \s | 返回文本中所有空格的列表。 | `re.findall("\s",text)`<br>返回 -> [' ',' ',' ',' ',' '] |
| \S | 返回字符串中除空格外所有字符的列表。 | `re.findall("\S",text)`<br>返回 -> ['A', 'p', 'a', 'c', 'h', 'e', 'S', 'p', 'a', 'r', 'k', '2', '_', 'i', 's', '_', 't', 'h', 'e', '$', 'b', 'e', 's', 't'] |
| \d | 返回文本中0-9数字的列表。 | `re.findall("\d",text)`<br>返回 -> ['2'] |
| \D | 返回文本中除0-9数字外所有字符的列表。 | `re.findall("\D",text)`<br>返回 -> ['A', 'p', 'a', 'c', 'h', 'e', ' ', 'S', 'p', 'a', 'r', 'k', ' ', '_', 'i', 's', '_', ' ', 't', 'h', 'e', ' ', '$', 'b', 'e', 's', 't'] |
| \w | 返回字母字符（字母）、数字和‘_’（下划线字符）的字母数字字符列表。 | `re.findall("\w",text)`<br>返回 -> ['A', 'p', 'a', 'c', 'h', 'e', 'S', 'p', 'a', 'r', 'k', '2', '_', 'i', 's', '_', 't', 'h', 'e', 'b', 'e', 's', 't'] |
| \W | 返回不包含任何字母数字字符（如字母、数字和‘_’（下划线字符））的字符列表。 | `re.findall("\W",text)`<br>返回 -> [' ', ' ', ' ', ' ', '$'] |
| \b | 如果搜索词出现在字符串的开头或结尾，则返回该字符或搜索词的列表。 | #检查“park”是否出现在<br>#字符串文本中单词的<br>#开头<br>`re.findall(r"\bpark",text)`<br>返回 -> []<br>#检查“park”是否出现在<br>#字符串文本中单词的<br>#结尾<br>`re.findall(r"park\b",text)`<br>返回 -> ['park'] |
| \B | 如果搜索词未出现在字符串的开头或结尾，则返回该字符或搜索词的列表。 | #检查“park”未出现在<br>#字符串文本中单词的<br>#开头<br>`re.findall(r"\Bpark",text)`<br>返回 -> [‘park’]<br>#检查“park”未出现在<br>#字符串文本中单词的<br>#结尾<br>`re.findall(r"park\B",text)`<br>返回 -> [] |
| \A | 如果搜索词出现在字符串的开头，则返回该字符或搜索词的列表。 | `re.findall("\AApac",text)`<br>返回 -> [‘Apac’] |
| \Z | 如果搜索词出现在字符串的结尾，则返回该字符或搜索词的列表。 | `re.findall("st\Z",text)`<br>返回 -> [‘st’] |

### 9.1.3 集合

集合是一组字符在方括号[]内的集合，具有特殊含义。我们可以在方括号内单独或以范围形式输入文本、数字或任何字符，并且根据我们输入的字符，集合从文本或文档中选择这些字符并返回一个列表。

text = “Apache Spark _v24”

| 集合定义 | 描述 | 实现示例 |
|---|---|---|
| [abc] | 返回文本字符串中所有与方括号内指定的字母字符匹配的字符列表。 | `re.findall(“[abc]”,text)` 返回 -> [‘a’,’c’,’a’] |
| [a-f] | 返回文本字符串中与方括号内提到的a到f之间的字母字符匹配的小写字符列表。 | `re.findall(“[a-f]”,text)` 返回 -> [‘a’,’c’,’e’,’a’] |
| [^abcd] | 返回文本字符串中所有与方括号内指定的字母字符不匹配的字符列表。 | `re.findall(“[^abcd]”,text)` 返回 -> [‘A’, ‘p’, ‘h’, ‘e’, ‘ ‘, ‘S’, ‘p’, ‘r’, ‘k’, ‘ ‘, ‘_’, ‘v’, ‘2’, ‘4’] |
| [123] | 返回文本字符串中所有与方括号内指定的数字字符匹配的字符列表。 | `re.findall(“[123]”,text)` 返回 -> [‘2’] |
| [0-9] | 返回文本字符串中与方括号内提到的0到9之间的数字字符匹配的字符数字列表。 | `re.findall(“[0-9]”,text)` 返回 -> [‘2’,’4’] |
| [0-9][0-9] | 返回文本字符串中与方括号内提到的每个数字的0到9之间的数字字符匹配的两位数字列表。 | `re.findall(“[0-9][0-9]”,text)` 返回 -> [‘24’] |
| [a-zA-Z] | 返回文本字符串中与方括号内提到的a到z和A到Z之间的字母字符匹配的小写和大写字符列表。 | `re.findall("[a-zA-Z]",text)` 返回 -> ['A', 'p', 'a', 'c', 'h', 'e', 'S', 'p', 'a', 'r', 'k', 'v'] |
| [$] 或 [_] 或 [特殊字符] | 基本上接受任何字符或任何特殊字符，如果方括号内提到的字符存在于文本字符串中，则返回一个列表。 | `re.findall("[_]",text)` 返回 -> ['_'] |

## 9.2 Spark用于自然语言处理的工具

Spark内置了多种函数和方法来处理文本数据。为了高效地使用NLP模型，学习和理解这些工具对我们来说很重要。

### 9.2.1 分词

分词是将文本分割成单个单词的过程，换句话说，它接收一个文本或文档，然后将该文本或文档中的每个单词分离成称为标记的独立片段。

示例 – “Apache Spark is Awesome” ->> 分词器 ->> [‘Apache’, ‘Spark’, ‘is’, ‘Awesome’]

Spark为我们提供了两种类型的分词器，一种是简单分词器类，默认情况下根据空格来分割单词。

第二种是正则表达式分词器或RegexTokenizer，它帮助我们根据我们上面讨论过的元字符、特殊序列和集合的各种模式来分割单词。

让我们来理解和实现Spark中简单分词器和正则表达式分词器的工作原理。为此，我们将导入一个包含一些句子或文本的简单DataFrame，并将我们的分词器类应用于DataFrame中存在的文本内容。

```
#代码片段 35

from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('Tokenizer').getOrCreate()

from pyspark.ml.feature import Tokenizer,RegexTokenizer

data = spark.read.csv('to_tokenize.csv',header=True,inferSchema=True)

print("Initial Data")
```

### 9.2.2 停用词移除

停用词是指那些在语料库中频繁出现、但本身不携带任何实际意义的填充词和语言虚词，因此我们需要将它们移除。这些词可以在不影响我们NLP模型性能的前提下被安全地移除。移除停用词后，我们的数据集规模会减小，这能在模型训练时带来性能提升。此外，像TF-IDF这样的技术会给罕见词赋予比高频重复词元更高的权重。因此，在训练NLP模型之前执行停用词移除是一个良好的惯例。

Spark内置了`StopWordsRemover`类，它还支持从多种语言中移除停用词。

让我们快速实现一个`StopWordsRemover`类，并了解如何使用它。

```python
#Code Snippet 36

from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('StopWordsRemover').getOrCreate()

from pyspark.ml.feature import StopWordsRemover, Tokenizer

data = spark.read.csv('stopwords.csv',header=True,inferSchema=True)

print("Initial Data")
data.show(truncate=False)

#Applying Tokenizer prior to StopWordsRemover as StopWords takes tokens as its input
simple_tokenizer = Tokenizer(inputCol='text_content',outputCol='tokens_words')
simple_tokens = simple_tokenizer.transform(data)

print("Tokenizer Output - Splitting text on Whitespaces")
simple_tokens.show(truncate=False)

#Applying StopWordsRemover class
stopWords = StopWordsRemover(inputCol='tokens_words',outputCol='stopWordsRemoved')
stopWords_tokens = stopWords.transform(simple_tokens)

print("Data after Stop Words Removal")
stopWords_tokens.select('tokens_words','stopWordsRemoved').show(truncate=False)
```

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2036.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2036.ipynb)
数据 – [www.github.com/athul-dev/spark-with-python/blob/master/stopwords.csv](www.github.com/athul-dev/spark-with-python/blob/master/stopwords.csv)

```
Initial Data
+-----------------------+
|text_content           |
+-----------------------+
|Spark is the best      |
|Oops an error          |
|The everest is just awesome|
+-----------------------+

Tokenizer Output - Splitting text on Whitespaces
+-----------------------+-----------------------------------+
|text_content           |tokens_words                       |
+-----------------------+-----------------------------------+
|Spark is the best      |[spark, is, the, best]             |
|Oops an error          |[oops, an, error]                  |
|The everest is just awesome|[the, everest, is, just, awesome]|
+-----------------------+-----------------------------------+

Data after Stop Words Removal
+-----------------------------------+-----------------------+
|tokens_words                       |stopWordsRemoved       |
+-----------------------------------+-----------------------+
|[spark, is, the, best]             |[spark, best]          |
|[oops, an, error]                  |[oops, error]          |
|[the, everest, is, just, awesome]  |[everest, awesome]     |
+-----------------------------------+-----------------------+
```

### 9.2.3 TF-IDF（词频-逆文档频率）

正如我们之前所见和理解的，TF-IDF用于确定一个词项在语料库中对某个文档的重要性。

Spark内置了诸如`HashingTF`、`CountVectorizer`和`IDF`等类，它们将帮助我们执行TF-IDF方法。

使用`HashingTF`转换器执行TF-IDF

`HashingTF` – `HashingTF`是一个转换器，它接收词项集合并将这些集合转换为固定长度的特征向量。通过`HashingTF`生成的向量大小固定为2¹¹，即默认特征维度为262,144。词项通过哈希函数映射到索引。词频是根据映射后的索引计算的。

`IDF` - `IDF`是一个估计器，它在数据集上进行拟合并生成一个`IDFModel`。`IDFModel`接收特征向量（通常由`HashingTF`或`CountVectorizer`创建）并对每个特征进行缩放。它直观地降低了在语料库中频繁出现的特征的权重。

让我们看看如何在Spark中使用`HashingTF`和`IDF`方法来实现TF-IDF。

```python
#Code Snippet 37
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('TF-IDF_HashTF').getOrCreate()

from pyspark.ml.feature import Tokenizer,HashingTF,IDF

data = spark.read.csv('reviews_tf-idf.csv',header=True,inferSchema=True)

print("Initial Data")
data.show(truncate=False)

#Applying Tokenizer class which splits text on whitespaces
simple_tokenizer = Tokenizer(inputCol='reviews',outputCol='review_tokens')
simple_tokens = simple_tokenizer.transform(data)

print("Tokenizer Output - Splitting text on Whitespaces")
simple_tokens.show(truncate=False)

#Applying HashingTF
hashingtf_vectors = HashingTF(inputCol='review_tokens',outputCol='hashVec')
HashingTF_featurized_data = hashingtf_vectors.transform(simple_tokens)

print("HashingTF Data")
HashingTF_featurized_data.select('review_tokens','hashVec').show(truncate=40)

#Applying IDF on vectors of token count output from HashingTF
idf = IDF(inputCol='hashVec',outputCol='features')
idf_model = idf.fit(HashingTF_featurized_data)
final_data = idf_model.transform(HashingTF_featurized_data)

print("Final Spark accepted Data - NLP Formatted Data ready to pass into any Machine Learning Model")
final_data.select('label','features').show(truncate=60)
```

代码 - [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2037.ipynb](https://www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2037.ipynb)
数据 - [www.github.com/athul-dev/spark-with-python/blob/master/reviews_tf-idf.csv](https://www.github.com/athul-dev/spark-with-python/blob/master/reviews_tf-idf.csv)

```
Initial Data
+---------------------+-----+
|reviews              |label|
+---------------------+-----+
|It was just wonderful|1    |
|not so good          |0    |
+---------------------+-----+
```

### 9.2.4 使用 CountVectorizer 转换器执行 TF-IDF

CountVectorizer

CountVectorizer 和 CountVectorizerModel 旨在帮助将文本文档集合转换为词频计数向量。CountVectorizer 可用作估计器来提取词汇表。在拟合过程中，CountVectorizer 将根据整个语料库中的词频选择前 `vocabSize` 个词。一个可选参数 `minDF` 也会影响拟合过程，它指定了一个词必须出现在多少篇文档中（如果小于 1.0 则为比例）才能被包含在词汇表中。

通过 CountVectorizer 生成的向量大小取决于训练语料库和文档。

让我们通过使用 Spark 实现相同的例子来理解 CountVectorizer 的用法和解释。

#代码片段 38

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('TF-IDF_CountVec').getOrCreate()

from pyspark.ml.feature import Tokenizer,CountVectorizer,IDF

data = spark.read.csv('reviews_tf-idf.csv',header=True,inferSchema=True)

print("Initial Data")
data.show(truncate=False)

#Applying Tokenizer class which splits text on whitespaces

simple_tokenizer = Tokenizer(inputCol='reviews',outputCol='review_tokens')
simple_tokens = simple_tokenizer.transform(data)

print("Tokenizer Output - Splitting text on Whitespaces")
simple_tokens.show(truncate=False)

#Applying CountVectorizer to convert tokens to vectors of token count

count_vectors = CountVectorizer(inputCol='review_tokens',outputCol='countVec')
count_vectors_model = count_vectors.fit(simple_tokens)
countVector_featurized_data = count_vectors_model.transform(simple_tokens)

print("CountVectorizer Data")
countVector_featurized_data.select('review_tokens','countVec').show(truncate=False)

#Applying IDF after CountVectorizer

idf = IDF(inputCol='countVec',outputCol='features')
idf_model = idf.fit(countVector_featurized_data)
final_data = idf_model.transform(countVector_featurized_data)

print("Final Spark accepted Data - NLP Formatted Data ready to pass into any Machine Learning Model")
final_data.select('label','features').show(truncate=60)
```

代码 - [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2038.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2038.ipynb)
数据 - [www.github.com/athul-dev/spark-with-python/blob/master/reviews_tf-idf.csv](www.github.com/athul-dev/spark-with-python/blob/master/reviews_tf-idf.csv)

初始数据
| reviews | label |
|---|---|
| It was just wonderful | 1 |
| not so good | 0 |
| very very negative | 0 |
| super super duper | 1 |
| average quality | 0 |

分词器输出 - 按空格分割文本
| reviews | label | review_tokens |
|---|---|---|
| It was just wonderful | 1 | [it, was, just, wonderful] |
| not so good | 0 | [not, so, good] |
| very very negative | 0 | [very, very, negative] |
| super super duper | 1 | [super, super, duper] |
| average quality | 0 | [average, quality] |

CountVectorizer 数据
| review_tokens | countVec |
|---|---|
| [it, was, just, wonderful] | (13,[3,4,8,10],[1.0,1.0,1.0,1.0]) |
| [not, so, good] | (13,[2,7,9],[1.0,1.0,1.0]) |
| [very, very, negative] | (13,[1,6],[2.0,1.0]) |
| [super, super, duper] | (13,[0,11],[2.0,1.0]) |
| [average, quality] | (13,[5,12],[1.0,1.0]) |

最终 Spark 接受的数据 - 准备传入任何机器学习模型的 NLP 格式数据
| label | features |
|---|---|
| 1 | (13,[3,4,8,10],[1.0986122886681098,1.0986122886681098,1.0... |
| 0 | (13,[2,7,9],[1.0986122886681098,1.0986122886681098,1.0986... |
| 0 | (13,[1,6],[2.1972245773362196,1.0986122886681098)) |
| 1 | (13,[0,11],[2.1972245773362196,1.0986122886681098)) |
| 0 | (13,[5,12],[1.0986122886681098,1.0986122886681098)) |

利用 Spark 中所有这些可用的自然语言处理工具，让我们看看如何实现一个 NLP 模型来预测一条消息是垃圾邮件（SPAM）还是正常邮件（HAM）。

对于这个实现，我们将使用一个包含两个特征的数据集：一个是类别，即消息是垃圾邮件还是正常邮件；另一个是消息本身的内容。我们将读取内容，从内容中学习，当传入新的消息时，我们的模型将检测它是否是垃圾邮件。

使用 Spark 实现 NLP 的一般步骤 –

1.  如果标签或目标特征是字符串，则使用 StringIndexer 将其转换为数值数据。
2.  使用 Spark 中的 Tokenizer 类对文本或内容特征进行分词。
3.  使用 StopWordsRemover 类从分词后的词元中移除停用词。
4.  使用 Spark 中的 CountVectorizer 或 HashingTF 将词元转换为词元向量（数值格式）。
5.  将这些向量传入 Spark 中的逆文档频率（IDF）类以执行 TF-IDF 方法。
6.  将机器学习算法应用于从前一个 IDF 操作获得的合并数据。
7.  执行预测并评估我们训练好的模型。

#代码片段 39

```python
#Step 1 - Importing data and necessary libraries
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('SpamHamNLP').getOrCreate()

data = spark.read.csv('spam_ham_nlp.csv',header=True,inferSchema=True,sep='\t')

print("Initial Data")
data.show(5)

#Step 2 - Data pre-processing
from pyspark.ml.feature import (StringIndexer,Tokenizer,StopWordsRemover,CountVectorizer,IDF,VectorAssembler)

#Converting our category into a numeric
category_to_numeric = StringIndexer(inputCol='category',outputCol='label')

#Tokenizing our content
tokenizer = Tokenizer(inputCol='content',outputCol='tokens')

#Removing the stop words
stopWords_removed = StopWordsRemover(inputCol='tokens',outputCol='stpWrd_tokens')

#Converting tokens to vectors of token count
count_vectors = CountVectorizer(inputCol='stpWrd_tokens',outputCol='countVec')
```

##### 执行 IDF
idf = IDF(inputCol='countVec', outputCol='tf-idf')

##### 整合特征
consolidated_data = VectorAssembler(inputCols=['tf-idf'], outputCol='features')

##### 转换并最终将数据格式化为 Spark 可接受的格式
from pyspark.ml import Pipeline
pipeline_object = Pipeline(stages=[category_to_numeric, tokenizer, stopWords_removed, count_vectors, idf, consolidated_data])
pipeline_data_model = pipeline_object.fit(data)
final_data = pipeline_data_model.transform(data)
final_data.head(1)
final_data = final_data.select('features', 'label')
print('Final Data')
final_data.show(5)

##### 步骤 3 - 将机器学习算法应用于我们的数据
###### 使用逻辑回归分类器作为我们的机器学习算法
from pyspark.ml.classification import LogisticRegression
log_reg = LogisticRegression()

##### 将数据按 70% 和 30% 的比例分割
train_data, test_data = final_data.randomSplit([0.7, 0.3])
spam_detector = log_reg.fit(train_data)
predictions = spam_detector.transform(test_data)
print("Predictions")
predictions.show(5)

##### 步骤 4 - 评估我们的模型
from pyspark.ml.evaluation import MulticlassClassificationEvaluator
eval_object = MulticlassClassificationEvaluator()
accuracy = eval_object.evaluate(predictions)
print("The Accuracy is {}".format(accuracy))

代码 – [www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2039.ipynb](www.github.com/athul-dev/spark-with-python/blob/master/Code%20Snippet%2039.ipynb)
数据 – [www.github.com/athul-dev/spark-with-python/blob/master/spam_ham_nlp.csv](www.github.com/athul-dev/spark-with-python/blob/master/spam_ham_nlp.csv)

```
初始数据
+------------------+------------------+
|category|         content|
+------------------+------------------+
|     ham|Meet me at Willys...|
|     ham|Let us go to the ...|
|     spam|Free entry in 2 a...|
|     ham|I have sent you t...|
|     ham|Lets meet at 7pm ...|
+------------------+------------------+
only showing top 5 rows

最终数据
+------------------+------+
|         features|label|
+------------------+------+
|(13497,[73,82,940...|   0.0|
|(13497,[7,85,127,...|   0.0|
|(13497,[2,13,19,2...|   1.0|
|(13497,[95,472,75...|   0.0|
|(13497,[73,491,34...|   0.0|
+------------------+------+
only showing top 5 rows

预测结果
+------------------+------+------------------+------------------+----------+
|         features|label|     rawPrediction|       probability|prediction|
+------------------+------+------------------+------------------+----------+
|(13497,[0,1,...|   1.0|[-15.4281980...|[1.993511019...|       1.0|
|(13497,[0,1,...|   1.0|[-20.1022387...|[1.860838234...|       1.0|
|(13497,[0,1,...|   1.0|[-11.9238161...|[6.630550049...|       1.0|
|(13497,[0,1,...|   1.0|[-14.8251888...|[3.643360358...|       1.0|
|(13497,[0,1,...|   1.0|[-11.6761333...|[8.494073493...|       1.0|
|(13497,[0,1,...|   0.0|[15.97658587...|[0.999999884...|       0.0|
|(13497,[0,1,...|   0.0|[30.57065447...|[0.999999999...|       0.0|
|(13497,[0,1,...|   0.0|[38.59121111...|[1.0,1.73800...|       0.0|
|(13497,[0,1,...|   0.0|[35.10498436...|[0.999999999...|       0.0|
|(13497,[0,1,...|   1.0|[-19.9670737...|[2.130149238...|       1.0|
+------------------+------+------------------+------------------+----------+
only showing top 10 rows

准确率为 0.9715081861143268
```

我们的垃圾邮件检测模型以 97% 的准确率预测一条消息是否为垃圾邮件，这真是太棒了。我们现在能够轻松地使用 Spark 来处理现实世界中的自然语言处理或任何机器学习问题。

最后，我们通过这本书结束了我们的 Spark 学习之旅，但我们的学习并未止步于此。我们仍然可以练习并解决我们社会中存在的各种问题。假设我们没有数据可用，我们总是可以去 UCI 机器学习库下载数据集并使用它们。此外，我们可以经常查阅 Apache Spark 的文档和编程指南，以获取有关 Spark 中最新更新、增强功能和组件的更多信息。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_152_0.png)

# 感谢

您可以通过 LinkedIn 与我联系：

![](img/43b52e794ab0c5c50b5a5d99cd3ced3_153_0.png)

LinkedIn - [www.linkedin.com/in/athul-dev/](https://www.linkedin.com/in/athul-dev/)

请提供您的宝贵反馈，这对我意义重大。

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_153_1.png)

- [www.amazon.com](https://www.amazon.com)

![](img/43b52e794eab0c5c50b5a5d99cd3ced3_153_2.png)

- athuldev.nair@gmail.com