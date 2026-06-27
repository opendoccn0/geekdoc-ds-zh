# Dask 扩展 Python 实战指南


![](img/cover.png)









# 前言

我们为熟悉 Python 和 pandas 的数据科学家和数据工程师编写了本书，旨在帮助他们处理超出当前工具能力范围的更大规模问题。现有的 PySpark 用户可能会发现本书部分内容与他们已有的 PySpark 知识重叠，但我们希望他们仍然觉得本书有帮助，而不仅仅是为了摆脱 JVM。

如果您不熟悉 Python，一些优秀的 O’Reilly 书籍包括 [`Learning Python`](https://learning.oreilly.com/library/view/learning-python-5th/9781449355722) 和 [`Python for Data Analysis`](https://learning.oreilly.com/library/view/python-for-data/9781098104023)。如果您和您的团队更倾向于 JVM 语言（如 Java 或 Scala），虽然我们有些偏见，但我们鼓励您查看 Apache Spark 以及 [`Learning Spark`](https://learning.oreilly.com/library/view/learning-spark-2nd/9781492050032)（O’Reilly）和 [`High Performance Spark`](https://learning.oreilly.com/library/view/high-performance-spark/9781098145842)（O’Reilly）。

本书主要关注数据科学及相关任务，因为在我们看来，这是 Dask 最擅长的领域。如果您遇到更通用的问题，而 Dask 似乎不太适合，我们（再次带点偏见）鼓励您查看 [`Scaling Python with Ray`](https://learning.oreilly.com/library/view/scaling-python-with/9781098118792)（O’Reilly），它对数据科学的关注较少。

# 关于责任的说明

俗话说，能力越大，责任越大。Dask 及其类似工具使您能够处理更多数据并构建更复杂的模型。重要的是不要过于兴奋，仅仅为了收集数据而收集数据，并停下来问问自己，在模型中加入新字段是否可能带来一些意想不到的现实世界影响。您无需费力寻找就能发现，一些出于善意的工程师和数据科学家意外构建了造成毁灭性影响的模型或工具，例如对少数群体的审计增加、基于性别的歧视性招聘算法，或更微妙的词嵌入偏见。请在运用您新获得的力量时牢记这一点，因为没有人愿意因为错误的原因出现在教科书中。

# 本书中使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

###### 提示

此元素表示提示或建议。

###### 注意

此元素表示一般性说明。

###### 警告

此元素表示警告或注意事项。

# 许可证

本书在印刷出版后，排除 O’Reilly 独特的设计元素（即封面艺术、设计格式、“外观和感觉”）或 O’Reilly 的商标、服务标志和商品名称，可在知识共享署名-非商业性使用-禁止演绎 4.0 国际公共许可下使用。我们感谢 O’Reilly 允许我们在知识共享许可下提供本书，并希望您选择通过购买多本本书来支持本书（以及我们）（它对于即将到来的任何节日季节都是极好的礼物）。

# 使用代码示例

[`Scaling Python ML Github`](https://github.com/scalingpythonml/scalingpythonml) 包含本书中的大部分示例。它们主要位于 *dask* 目录下，但更专业的部分（如跨平台 CUDA 容器）位于单独的顶级目录中。

如果您对使用代码示例有技术问题或遇到问题，请发送电子邮件至 `support@oreilly.com`。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制大部分代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O’Reilly 图书中的示例需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量示例代码纳入产品文档需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和 ISBN。例如：“*使用 Dask 扩展 Python*，作者 Holden Karau 和 Mika Kimmins（O’Reilly）。版权所有 2023 Holden Karau 和 Mika Kimmins，978-1-098-11987-4。”

如果您觉得您对代码示例的使用超出合理使用范围或上述许可范围，请随时通过 `permissions@oreilly.com` 联系我们。

# O’Reilly 在线学习

###### 注意

40 多年来，[`O’Reilly Media`](https://oreilly.com) 一直提供技术和商业培训、知识和见解，以帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O’Reilly 的在线学习平台为您提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自 O’Reilly 和 200 多家其他出版商的大量文本和视频。更多信息，请访问 [`https://oreilly.com`](https://oreilly.com)。

# 如何联系我们



请将有关本书的评论和问题发送至出版商：

*   O’Reilly Media, Inc.
*   1005 Gravenstein Highway North
*   Sebastopol, CA 95472
*   800-889-8969（美国或加拿大境内）
*   707-829-7019（国际或本地）
*   707-829-0104（传真）
*   support@oreilly.com
*   [`www.oreilly.com/about/contact.html`](https://www.oreilly.com/about/contact.html)

我们为本书设有一个网页，其中列出了勘误、示例以及任何其他信息。您可以通过 [`oreil.ly/scaling-python-dask`](https://oreil.ly/scaling-python-dask) 访问此页面。

有关我们图书和课程的新闻和信息，请访问 [`oreilly.com`](https://oreilly.com)。

在 LinkedIn 上找到我们：[`linkedin.com/company/oreilly-media`](https://linkedin.com/company/oreilly-media)

在 Twitter 上关注我们：[`twitter.com/oreillymedia`](https://twitter.com/oreillymedia)

在 YouTube 上观看我们：[`youtube.com/oreillymedia`](https://youtube.com/oreillymedia)

# 致谢

这是一本由两位跨性别移民在美国撰写的书，在这个时代，围墙有时会让人感觉正在合拢。我们选择将本书献给那些以任何方式、无论多么微小，为更公正世界而奋斗的人们，谢谢你们。致所有我们失去或未能相遇的人，我们想念你们。致那些我们尚未相遇的人，我们期待与你们相遇。

如果没有它所建立的社区，这本书就不会存在。从 Dask 社区到 PyData 社区，谢谢你们。感谢所有早期读者和审阅者的贡献和指导。这些审阅者包括 Ruben Berenguel、Tom Drabas、Adam Breindel、Kevin Kho、John Iannone、Joseph Gnanaprakasam、Jess Males 等等。特别感谢 Ann Spencer 审阅了最终成为本书和《Scaling Python with Ray》的早期提案。任何剩余的错误完全是我们自己的责任，有时甚至违背了审阅者的建议。^(1)

Holden 还要感谢她的妻子和伴侣们忍受她长时间在浴缸里的写作时光。特别感谢 Timbit 看守房子，并通常给 Holden 一个起床的理由（尽管常常比她喜欢的要早一点）。

![spwd 00in01](img/spwd_00in01.png)

Mika 还要感谢 Holden 的指导和帮助，并向她在哈佛数据科学系的同事们致敬，感谢他们提供无限的免费咖啡。

^(1) 我们有时固执得近乎错误。

# 第 1 章。什么是 Dask？

Dask 是一个用于 Python 并行计算的框架，可从单台机器上的多个内核扩展到拥有数千台机器的数据中心。它既有低级任务 API，也有更高级的、以数据为中心的 API。低级任务 API 支持 Dask 与各种 Python 库的集成。拥有公共 API 使得围绕 Dask 的工具生态系统得以发展，以适应各种用例。

Continuum Analytics（现称 Anaconda Inc）启动了开源的、由 DARPA 资助的 [BLAZE 项目](https://blaze.readthedocs.io/en/latest/index.html)，该项目已演变为 Dask。Continuum 参与开发了许多 Python 数据分析领域的基础库，甚至会议。Dask 仍然是一个开源项目，其大部分开发现在由 [Coiled](https://coiled.io/) 支持。

Dask 在分布式计算生态系统中独树一帜，因为它集成了流行的数据科学、并行和科学计算库。Dask 对不同库的集成允许开发者大规模地重用他们现有的许多知识。您还可以经常以最小的更改重用一些代码。

# 为什么需要 Dask？

Dask 简化了用 Python 编写的分析、ML 和其他代码的扩展，^(1) 使您能够处理更大、更复杂的数据和问题。Dask 旨在填补现有工具（如 pandas DataFrames 或您的 sci-kit 机器学习管道）开始变得太慢（或无法成功）的空白。虽然“大数据”这个词现在可能不如几年前流行，但问题的数据规模并未变小，计算和模型的复杂性也并未变得简单。Dask 允许您主要使用您习惯的现有接口（如 pandas 和 multiprocessing），同时超越单个内核甚至单台机器的规模。

> **注意**
> 另一方面，如果您的所有数据都能放入笔记本电脑的内存中，并且您能在有机会冲泡一杯您喜欢的温热饮品之前完成分析，那么您可能还不需要 Dask。

# Dask 在生态系统中的位置是什么？

Dask 为多个传统上不同的工具提供了可扩展性。它最常用于扩展 Python 数据库，如 pandas 和 NumPy。Dask 扩展了现有的可扩展工具，如 multiprocessing，使它们能够超越单台机器的当前限制，扩展到多核和多机。以下提供了生态系统演进的快速概览：

*   早期“大数据”查询：Apache Hadoop 和 Apache Hive
*   后期“大数据”查询：Apache Flink 和 Apache Spark
*   以 DataFrame 为中心的分布式工具：Koalas、Ray 和 Dask

从抽象的角度来看，Dask 位于机器和集群管理工具之上，使您能够专注于 Python 代码，而不是机器间通信的复杂性：

*   可扩展的数据和 ML 工具：Hadoop、Hive、Flink、Spark、TensorFlow、Koalas、Ray、Dask 等。
*   计算资源：Apache Hadoop YARN、Kubernetes、Amazon Web Services、Slurm Workload Manager 等。

如果限制因素不是数据量，而是我们对数据所做的工作，我们称该问题为“计算”受限。内存受限问题是指计算不是限制因素，而是将所有数据存储在内存中的能力是限制因素。有些问题可能同时表现出“计算”和“内存”受限，大型深度学习问题通常就是这种情况。

多核（想想多线程）处理可以帮助解决“计算”问题（最多达到机器内核数量的限制）。通常，多核处理无法帮助解决内存受限问题，因为所有 CPU 对内存的访问方式相似。^(2)

加速处理，如专用指令集或专用硬件（如张量处理单元或图形处理单元），通常仅对计算受限问题有用。有时使用加速处理可能会引入内存受限问题，因为可用于加速计算的内存可能少于“主”系统内存。

多机处理对于这两类问题都很重要，即“计算”受限和“内存”受限问题。由于一台机器中可获得的内核数量（可负担的）是有限的，即使一个问题“仅仅”是计算受限，在某些规模下您也需要考虑多机处理。更常见的是，内存受限问题非常适合多机扩展，因为 Dask 通常可以将数据分割到不同的机器上。

Dask 同时支持多核和多机扩展，使您能够根据自己的最佳判断扩展 Python 代码。

Dask 的大部分功能来自于构建在其之上的工具和库，这些工具和库适应了数据处理生态系统的各个部分（例如 BlazingSQL）。您的背景和兴趣自然会塑造您最初看待 Dask 的方式，因此在以下小节中，我将简要讨论如何将 Dask 用于不同类型的问题，以及它与一些现有工具的比较。

## 大数据



Dask 在 Python 库集成方面优于许多替代方案，且任务开销更低。Apache Spark（及其 Python 伴侣 PySpark）是大数据领域最受欢迎的工具之一。现有的大数据工具（如 PySpark）拥有更多数据源和优化器（如谓词下推），但每个任务的开销更高。Dask 开销较低的主要原因是，其余的 Python 大数据生态系统主要构建在 Java 虚拟机（JVM）之上。这些工具具有查询优化器等高级功能，但代价是在 JVM 和 Python 之间复制数据。

与许多其他传统大数据工具（如 Spark、Hadoop 等）不同，Dask 将本地模式视为一等公民。传统大数据生态系统侧重于使用本地模式进行测试，而 Dask 则专注于在单节点上运行时的良好性能。

另一个显著的文化差异体现在打包方式上，许多“大数据”项目将所有内容捆绑在一起（例如，Spark SQL、Spark Kubernetes 等是一起发布的）。Dask 采取了更模块化的方法，其组件遵循各自的开发和发布节奏。Dask 的方法可以更快地迭代，但代价是库之间偶尔会出现不兼容。

## 数据科学

数据科学生态系统中最受欢迎的 Python 库之一是 `pandas`。Apache Spark（及其 Python 伴侣 PySpark）也是分布式数据科学领域最受欢迎的工具之一。它支持 Python 和 JVM 语言。Spark 首次尝试的 DataFrames 更接近 SQL，而非你可能想象中的 DataFrames。虽然 Spark 已开始通过 [Koalas 项目](https://koalas.readthedocs.io/en/latest/) 集成 pandas 支持，但在我看来，Dask 对数据科学库 API 的支持是最佳的之一。^(3) 除了 pandas API，Dask 还支持扩展 NumPy、scikit-learn 和其他数据科学工具。

> **注意**
> Dask 可以扩展以支持 NumPy 和 pandas 之外的数据类型，这正是通过 [cuDF](https://github.com/rapidsai/cudf) 实现 GPU 支持的方式。

## 从并行到分布式 Python

并行 Python 涵盖了从多进程到 Celery 的各种工具。^(4) Dask 使你能够指定任意的依赖关系图并并行执行它们。在底层，这种执行可以由单台机器（使用线程或进程）支持，也可以分布在多个工作节点上。

> **注意**
> 许多大数据工具具有类似的底层任务 API，但它们是内部的，不对外暴露供我们使用，也不防止故障。

## Dask 社区库

Dask 的真正威力来自于围绕它构建的生态系统。不同的库构建在 Dask 之上，使你能够在同一框架中使用多种工具。这些社区库之所以如此强大，部分原因在于底层和高层 API 的结合，这些 API 不仅用于第一方开发。

### 加速 Python

你可以通过几种不同的方式加速 Python，范围从代码生成（如 `Numba`）到针对特殊硬件的库，例如 NVidia 的 `CUDA`（以及像 `cuDF` 这样的封装器）、AMD 的 ROCm 和 Intel 的 `MKL` 库。

Dask 本身不是加速 Python 的库，但你可以将其与加速 Python 工具结合使用。为了方便使用，一些社区项目将加速工具与 Dask 集成，例如 `cuDF` 和 `dask-cuda`。在使用加速 Python 工具与 Dask 时，你需要小心构建代码以避免序列化错误（参见 “序列化与 Pickling”）。

### SQL 引擎

Dask 本身没有 SQL 引擎；然而，[FugueSQL](https://fugue-tutorials.readthedocs.io/tutorials/fugue_sql/index.html)、[dask-sql](https://dask-sql.readthedocs.io/en/latest/) 和 [BlazingSQL](https://github.com/BlazingDB/blazingsql) 使用 Dask 来提供分布式 SQL 引擎。^(5) `dask-sql` 使用流行的 Apache Calcite 项目，该项目为许多其他 SQL 引擎提供支持。BlazingSQL 将 Dask DataFrame 扩展为支持 GPU 操作的 DataFrame。`cuDF` DataFrame 的表示略有不同。Apache Arrow 使得在 Dask DataFrame 和 `cuDF` 之间转换变得简单直接。

> **提示**
> `dask-sql` 可以从 Dask 无法读取的 Hadoop 生态系统部分（例如 Hive）读取数据。

### 工作流调度

如上所述，你可以在 Dask 中指定任意图，如果你选择，你可以使用 Dask 本身编写工作流。你可以调用系统命令并解析其结果，但仅仅因为你能做某事并不意味着它会有趣或简单。

大数据生态系统中工作流调度的家喻户晓的名字^(6) 是 Apache Airflow。虽然 Airflow 拥有出色的运算符集合，使得轻松表达复杂任务类型变得容易，但它以难以扩展而闻名。^(7) Dask 可用于运行 [Airflow 任务](https://airflow.apache.org/docs/apache-airflow/1.10.1/howto/executor/use-dask.html)。或者，它可以用作其他任务调度系统（如 [Prefect](https://github.com/prefecthq/prefect)）的后端。Prefect 旨在将类似 Airflow 的功能带到 Dask，并提供一个大型预定义任务库。由于 Prefect 从一开始就使用 Dask 作为执行后端，因此它与 Airflow 在 Dask 上的集成更紧密，开销更低。

> **注意**
> 很少有工具涵盖所有相同领域，最相似的工具是 Ray。Dask 和 Ray 都公开 Python API，并在需要时提供底层扩展。有一个 [GitHub 问题](https://github.com/ray-project/ray/issues/642)，两个系统的创建者比较了它们的异同。从系统角度来看，Ray 和 Dask 之间最大的区别在于状态处理、容错以及集中式与去中心化调度。Ray 在 C++ 中实现了更多逻辑，这可能带来性能优势，但也更难阅读。从用户角度来看，Dask 更侧重于数据科学，而 Ray 强调分布式状态和 Actor 支持。Dask 可以使用 Ray 作为调度后端。^(8)

# Dask 不是什么

虽然 Dask 功能众多，但它不是你挥舞在代码上使其变快的魔杖。有些地方 Dask 提供了基本兼容的即用 API，但误用它们可能导致执行变慢。Dask 不是代码重写或 JIT 工具，相反，Dask 允许你扩展这些工具以在集群上运行。Dask 专注于 Python，可能不是扩展与 Python 紧密集成的语言（如 Go）的合适工具。Dask 没有内置的目录支持（例如 Hive 或 Iceberg），因此从使用它们存储的表中读取和写入数据可能构成挑战。

# 结论

Dask 是扩展分析 Python 代码的可能选项之一。它涵盖了各种部署选项（从单台计算机上的多个核心到数据中心）。与许多类似领域的其他工具相比，Dask 采取模块化方法，这意味着花时间理解其周围的生态系统和库至关重要。扩展软件的正确选择取决于你的代码、生态系统、数据消费者和项目来源。我希望我已经说服你值得花时间尝试一下 Dask，你将在下一章中这样做。

^(1) 然而，并非*所有* Python 代码；例如，Dask 不是扩展 Web 服务器的好选择（从 WebSocket 需求来看，它非常有状态）。

^(2) 非统一内存访问（NUMA）系统除外。



^(3) 当然，观点各异。例如，可参阅["单节点处理 — Spark, Dask, Pandas, Modin, Koalas 第一卷"](https://tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c)、["基准测试：Koalas (PySpark) 与 Dask"](https://databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.html)以及["Spark vs. Dask vs. Ray"](https://coiled.io/blog/dask-as-a-spark-replacement/)。

^(4) Celery 常用于后台作业管理，它是一个异步任务队列，也能拆分和分配工作，但其抽象层级低于 Dask，不具备 Dask 那样的高级便捷性。

^(5) Blazing SQL 已不再维护，尽管其理念有趣，或许会在其他项目中得以延续。

^(6) 假设这是一个相当技术宅的家庭。

^(7) 每小时处理一千个任务需要大量的调优和人工考量；参见["将 Airflow 扩展至每小时 1000 个任务"](https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec)。

^(8) 或者换个角度看，Ray 能够利用 Dask 来提供数据科学功能。

# 第 2 章. Dask 入门

我们非常高兴您决定通过实际尝试来探索 Dask 是否适合您的系统。在本章中，我们将重点介绍如何在本地模式下开始使用 Dask。我们将利用它来探索一些更直接的并行计算任务（包括大家最喜欢的 wordcount :p）。

# 在本地安装 Dask

在本地安装 Dask 相当简单。如果您计划在多台机器上运行，从 conda 环境（或 virtualenv）开始通常会更容易。这能让您通过运行 `pip freeze` 来确定依赖的包，以便在需要扩展时确保它们存在于所有工作节点上。

虽然您可以直接 `pip install -U dask`，但我更喜欢使用 conda 环境，因为它更容易将 Python 版本与集群上的版本匹配，这使我能够将本地机器直接连接到集群。^(1) 如果您的机器上没有 conda，[Miniforge](https://github.com/conda-forge/miniforge/releases) 是一个在多个平台上快速安装 conda 的好方法。示例 2-1 展示了如何在新的 conda 环境中安装 Dask。

##### 示例 2-1. 在新的 conda 环境中安装 Dask

```
conda create -n dask python=3.8.6  mamba -y
conda activate dask
mamba install --yes python==3.8.6 cytoolz dask==2021.7.0 numpy pandas==1.3.0 beautifulsoup4 requests
```

这里我们安装的是特定版本的 Dask，而不仅仅是“最新版”。如果您计划稍后连接到集群，选择与集群上安装的相同版本的 Dask 会很有用。

###### 注意

您不必在本地安装 Dask，尽管您可能希望这样做。有一个包含 Dask 的 [binderhub 示例](https://mybinder.org/v2/gh/dask/dask-examples/main?urlpath=lab)，以及分布式选项，包括 [Dask 创建者提供的一个](https://cloud.coiled.io/)，您可以使用它来运行 Dask，还有其他提供商如 [Saturncloud](https://saturncloud.io/)。话虽如此，我建议即使您最终使用这些服务，也要在本地安装 Dask。

# Hello World

现在您已经在本地安装了 Dask，是时候尝试通过其各种 API 提供的“Hello World”版本了。启动 Dask 有许多不同的选择。目前，您应该使用 `LocalCluster`，如 示例 2-2 所示。

##### 示例 2-2. 使用 `LocalCluster` 启动 Dask

```
import dask
from dask.distributed import Client
client = Client() # Here we could specify a cluster, defaults to local mode
```

## 任务 Hello World

Dask 的核心构建块之一是 `dask.delayed`，它允许您并行运行函数，并可选择分布式执行。当您用 `dask.delayed` 包装一个函数并调用它时，您会得到一个代表所需计算的“延迟”对象。当您创建一个延迟对象时，Dask 只是记录下您可能希望它执行的操作。就像一个懒散的青少年，您需要明确指示。您可以使用 `dask.submit` 强制 Dask 开始计算值，这会产生一个“future”。您可以使用 `dask.compute` 来启动延迟对象和 future 的计算并返回它们的值。^(2)

### 休眠任务

虽然这是人为设计的，但观察性能差异的一个简单方法是编写一个故意缓慢的函数，比如调用 sleep 的 `slow_task`。然后，您可以通过在有和没有 `dask.delayed` 的情况下，将函数映射到几个元素上，来比较 Dask 与“普通” Python 的性能，如下所示：

```
import timeit

def slow_task(x):
    import time
    time.sleep(2) # Do something sciency/business
    return x

things = range(10)

very_slow_result = map(slow_task, things)
slowish_result = map(dask.delayed(slow_task), things)

slow_time = timeit.timeit(lambda: list(very_slow_result), number=1)
fast_time = timeit.timeit(lambda: list(dask.compute(*slowish_result)), number=1)
print("In sequence {}, in parallel {}".format(slow_time, fast_time))
```

当我运行上面的示例时，我得到 `In sequence 20.01662155520171, in parallel 6.259156636893749`，这表明 Dask 可以并行运行一些任务，但不是全部。^(3)

### 嵌套任务

`dask.delayed` 的一个巧妙之处在于，您可以在其他任务内部启动任务。^(4) 一个直接的现实世界例子是网络爬虫，当您访问一个网页时，您希望获取该页面上的所有链接：

```
@dask.delayed
def crawl(url, depth=0, maxdepth=1, maxlinks=4):
    links = []
    link_futures = []
    try:
        import requests
        from bs4 import BeautifulSoup
        f = requests.get(url)
        links += [(url, f.text)]
        if (depth > maxdepth):
            return links # base case
        soup = BeautifulSoup(f.text, 'html.parser')
        c = 0
        for link in soup.find_all('a'):
            if "href" in link:
                c = c + 1
                link_futures += crawl(link["href"], depth=(depth+1), maxdepth=maxdepth)
                # Don't branch too much were still in local mode and the web is big
                if c > maxlinks:
                    break
        for r in dask.compute(link_futures):
            links += r
        return links
    except requests.exceptions.InvalidSchema:
        return [] # Skip non-web links

dask.compute(crawl("http://holdenkarau.com/"))
```

###### 注意

实际上，幕后仍然涉及一些中心协调（包括调度器），但能够以这种嵌套方式编写代码是非常强大的。

我们在"任务依赖"中介绍了其他类型的任务依赖。

## 分布式集合

除了底层的任务 API，Dask 还提供分布式集合。这些集合使您能够处理单台机器无法容纳的大型数据，并自然地在数据上分配工作，这被称为“数据并行”。Dask 有一个名为“bag”的无序集合和一个名为“array”的有序集合。Dask array 旨在实现部分 `ndarray` 接口，而 bag 更侧重于函数式编程（例如，像 `map` 和 `filter` 这样的操作）。您可以从文件加载 Dask 集合，获取本地集合并将其分布式，或者获取 `dask.delayed` 任务的结果并将其转换为集合。



在分布式集合中，Dask 使用分区来分割数据。分区用于降低调度成本，相比于逐行操作，这在"分区/分块集合"中有更详细的介绍。

## Dask 数组

Dask 数组允许你突破单台计算机内存甚至磁盘的限制。许多标准的 numpy 操作开箱即用，包括平均值和标准差等聚合操作。Dask 数组中的 `from_array` 函数将本地的类数组集合转换为分布式集合。示例 2-3 展示了如何从本地数组创建分布式数组并计算平均值。

##### 示例 2-3. 创建分布式数组并计算平均值

```python
import dask.array as da
distributed_array = da.from_array(list(range(0, 1000)))
avg = dask.compute(da.average(distributed_array))
```

与所有分布式集合一样，在 Dask 数组上代价高昂的操作与在本地数组上代价高昂的操作并不相同。在下一章中，你将了解更多关于 Dask 数组如何实现的内容，并希望能更好地理解其性能特点。

从本地集合创建分布式集合有一个限制，即初始集合必须能够放入单台计算机的内存中。你可能会问自己“何必麻烦呢？”，但实际上仍有几个好处。其中一些是并行操作，另一个是将较小的集合与较大的集合连接，以及从小变大的集合，比如网络爬虫。我将在后面的章节中介绍如何将更大的集合加载到 Dask 中。

### Dask Bag 和词频统计

Dask Bag 实现了比 Dask 数组更多的函数式编程接口。大数据的“hello world”是词频统计，使用函数式编程接口更容易实现。既然你已经编写了一个爬虫函数，你可以使用 示例 2-4 中的 `from_delayed` 函数将其输出转换为 Dask bag。

##### 示例 2-4. 将爬虫函数的输出转换为 Dask bag

```python
import dask.bag as db
githubs = ["https://github.com/scalingpythonml/scalingpythonml", "https://github.com/dask/distributed"]
initial_bag = db.from_delayed(map(crawl, githubs))
```

现在你有了一个 Dask bag 集合，你可以在此基础上构建大家最喜欢的“词频统计”示例。第一步是将你的文本 bag 转换为单词 bag，你可以通过使用 `map` 来实现（示例 2-5）。一旦你有了单词 bag，你可以使用 Dask 内置的 `frequency` 方法（示例 2-6）或者使用函数式变换编写自己的 `frequency` 方法（示例 2-7）。

##### 示例 2-5. 将文本 bag 转换为单词 bag

```python
words_bag = initial_bag.map(lambda url_contents: url_contents[1].split(" ")).flatten()
```

##### 示例 2-6. Dask 内置的 `frequency` 方法

```python
dask.compute(words_bag.frequencies())
```

##### 示例 2-7. 使用函数式变换编写自定义 `frequency` 方法

```python
def make_word_tuple(w):
    return (w, 1)

def get_word(word_count):
    return word_count[0]

def sum_word_counts(wc1, wc2):
    return (wc1[0], wc1[1] + wc2[1])

word_count = words_bag.map(make_word_tuple).foldby(get_word, sum_word_counts)
```

在 Dask bag 上，`foldby`、`frequency` 和许多其他归约操作返回一个单分区 bag，这意味着归约后的数据需要能够放入单台计算机的内存中。Dask DataFrame 处理归约的方式不同，没有这个限制。

## Dask DataFrame（Pandas/人们期望大数据应有的样子）

Pandas 是最受欢迎的 Python 数据库之一，Dask 有一个 DataFrame 库，实现了 pandas API 的大部分功能。得益于 Python 的鸭子类型，你通常可以使用 Dask 的分布式 DataFrame 库来替代 pandas。并非所有 API 都能完全相同地工作，有些部分尚未实现，因此请确保你有良好的测试覆盖。

###### 警告

你对 pandas 中哪些操作慢、哪些操作快的直觉在这里不适用。我们将在 "Dask DataFrames" 中更深入地探讨这一点。

为了说明如何使用 Dask DataFrame，我们将重新编写上一节的词频统计示例，使用 Dask 的 DataFrame。与 Dask 的其他集合一样，你可以从本地集合、future 或分布式文件创建 Dask DataFrame。既然你已经编写了一个爬虫函数，你可以像之前一样，使用 示例 2-4 中的 `from_delayed` 函数将其输出转换为 Dask bag。不过，你可以使用 pandas API 如 `explode` 和 `value_counts`，如 示例 2-8 所示，而不是使用 `map` 和 `foldby`。

##### 示例 2-8. DataFrame 词频统计

```python
import dask.dataframe as dd

@dask.delayed
def crawl_to_df(url, depth=0, maxdepth=1, maxlinks=4):
    import pandas as pd
    crawled = crawl(url, depth=depth, maxdepth=maxdepth, maxlinks=maxlinks)
    return pd.DataFrame(crawled.compute(), columns=["url", "text"]).set_index("url")

delayed_dfs = map(crawl_to_df, githubs)
initial_df = dd.from_delayed(delayed_dfs)
wc_df = initial_df.text.str.split().explode().value_counts()

dask.compute(wc_df)
```

# 结论

在本章中，你已经在本地机器上运行了 Dask，并且了解了 Dask 大多数不同内置库的“hello world”（或入门）示例。后续章节将更详细地介绍这些不同的工具。

既然你已经在本地机器上运行了 Dask，如果你愿意，可以跳转到[待添加链接]查看不同的部署机制。在大多数情况下，你可以在本地模式下运行示例，尽管有时速度稍慢或规模较小。然而，下一章将探讨 Dask 的核心概念，其中一个（可选的）即将出现的示例既强调了 Dask 在多台机器上运行的好处，也通常更容易在集群上进行探索。如果你没有可用的集群，你可能希望使用像 [MicroK8s](https://microk8s.io/) 这样的工具来设置一个模拟集群。

^(1) 以这种方式部署 Dask 应用程序有缺点，如[待添加链接]中所讨论的，但它可以是一种出色的调试技术。

^(2) 前提是它们能放入内存中。

^(3) 当我在集群上运行时，性能更差，因为将任务分发到远程计算机有开销，而本地延迟很小。

^(4) 如果你来自 Apache Spark，这非常不同，因为只有驱动程序/主节点可以启动任务。

# 第 3 章. 充分理解 Dask 的工作原理

既然你已经用 Dask 运行了最初的几个任务，是时候了解一下幕后发生了什么。根据你是本地使用 Dask 还是以分布式方式使用，行为可能会有些不同。虽然 Dask 很好地抽象了在多个线程或服务器上运行的许多细节，但扎实掌握 Dask 的工作原理将帮助你更好地决定如何以及何时使用它。

# 执行后端

Dask 有许多不同的执行后端，然而，我发现最容易将它们分为两组来思考：本地和分布式。使用本地后端时，你的规模受限于单台计算机的处理能力。本地后端也有优势，比如避免网络开销、更简单的库管理以及成本更低。^(1) Dask 的分布式后端有许多部署选项，包括集群管理器（Kubernetes 等）到作业队列系统。

## 本地后端



Dask 的三种本地后端分别是单进程、多线程和多进程。单进程后端没有并行性，主要用于验证问题是否由并发引起。多线程和多进程后端适用于数据量较小，或复制数据的成本高于计算时间的问题。

> **提示**
>
> 如果未配置特定的本地后端，Dask 将根据你使用的库来选择后端。

本地多线程调度器能够避免数据序列化和进程间通信的开销。多线程后端适用于大部分计算在 Python 外部的原生代码中执行的任务。许多数值库（如`pandas`和`numpy`）都属于这种情况。如果你的情况也是如此，可以配置 Dask 使用多线程，如示例 3-1 所示。

##### 示例 3-1. 配置 Dask 使用多线程

```python
dask.config.set(scheduler='threads')
```

本地多进程后端比多线程后端有一些额外的开销，尽管在 Unix 和类 Unix 系统上可以减少这些开销。^(2) 多进程后端通过启动独立进程来避免 Python 的全局解释器锁。启动新进程比启动新线程的开销更大，Dask 需要序列化在进程间传输的数据。^(3)

##### 示例 3-2. 配置 Dask 使用多进程后端

```python
dask.config.set(scheduler='processes')
```

如果你在 Unix 系统上运行，可以使用`forkserver`，这将[减少启动每个 Python 解释器的开销](https://docs.python.org/3/library/multiprocessing.html#contexts-and-start-methods)。使用`forkserver`不会减少通信开销。

##### 示例 3-3. 配置 Dask 使用多进程 forkserver

```python
dask.config.set({"multiprocessing.context": "forkserver", "scheduler": "processes"})
```

Dask 的本地后端是为性能而设计的，而不是为了测试你的代码是否能在分布式调度器上运行。要测试你的代码是否能在远程运行，你应该使用 Dask 的分布式调度器配合"LocalCluster"。

## 分布式（Dask 客户端和调度器）

Dask 有一个分布式调度器后端，可以与多种不同类型的集群通信，包括"LocalCluster"。每种类型的集群都有自己的支持库，该库调度调度器^(4)，然后 Dask 客户端连接到该调度器。Dask 分布式部署比不同的本地后端更相似。

Dask 客户端是你进入 Dask 分布式调度器的入口。在[待补充链接]中，我们将使用 Dask 与 Kubernetes 集群，如果你有其他类型的集群或需要详细信息，请参阅[待补充链接]。

### 自动扩展

Dask 的一些集群后端（包括 Kubernetes）支持自动扩展，Dask 称之为"自适应部署"。自动扩展主要在共享集群资源的情况下，或在云提供商上运行时（底层资源按小时付费）非常有用。

### Dask 客户端的重要限制

Dask 的客户端不是"容错的"，因此虽然 Dask 可以处理其工作节点的故障，但如果客户端和调度器之间的连接中断，你的应用程序将会失败。一个常见的解决方法是将客户端和调度器调度在同一环境中，尽管这在一定程度上降低了将客户端和调度器作为独立组件的有用性。

### 分布式集群中的库和依赖项

Dask 如此强大的部分原因在于它所处的 Python 生态系统。虽然 Dask 会 pickle 或序列化（参见"序列化和 Pickling"）并将我们的代码发送给工作节点，但这不包括我们使用的库。^(5) 要利用该生态系统，你需要能够使用额外的库。在探索阶段，通常会在运行时安装包，因为你会发现自己需要它们。

`PipInstall`工作节点插件接受一个包列表，并在所有工作节点上运行时安装它们。回顾爬虫示例，要安装`bs4`，你可以调用`distributed.diagnostics.plugin.PipInstall(["bs4"])`。Dask 启动的任何新工作节点都需要等待包安装完成。`PipInstall`插件非常适合在发现需要哪些包时进行快速原型设计。你可以将`PipInstall`视为在 notebook 中替代`!pip install`的方式，而不是使用虚拟环境。

为了避免每次启动新工作节点时都必须安装包的缓慢过程，你应该尝试预安装你的库。每个集群管理器（例如 YARN、Kubernetes、Coiled、Saturn 等）都有自己管理依赖项的方式。这可以是运行时或设置时预安装包。不同集群管理器的具体细节将在[待补充链接]中介绍。

例如，对于 Kubernetes，默认启动脚本会检查一些关键环境变量（`EXTRA_APT_PACKAGES`、`EXTRA_CONDA_PACKAGES`和`EXTRA_PIP_PACKAGES`）的存在，这些变量与自定义的工作节点规范结合使用，可以在运行时添加依赖项。其中一些，如 Coiled 和 Kubernetes，允许在为工作节点构建镜像时添加依赖项。其他如 YARN，则使用预分配的 conda/虚拟环境包。

> **警告**
>
> 在所有工作节点和你的客户端上安装相同版本的 Python 和库非常重要。不同版本的库可能导致完全失败或更微妙的数据正确性问题。

# Dask 的诊断用户界面

理解你的程序在做什么时，你的第一个停留点应该是 Dask 的诊断 UI。该 UI 允许你查看 Dask 正在执行什么、工作节点线程/进程/计算机的数量、内存使用情况等。如果你在本地运行 Dask，你可能会在`http://localhost:8787`找到该 UI。

如果你使用 Dask 客户端连接到集群，UI 将在调度器节点上运行。你可以从`client.dashboard_link`获取仪表板的链接。

> **提示**
>
> 对于远程 notebook 用户，调度器节点的主机名可能无法直接从你的计算机访问。一个选项是使用 jupyter 代理，例如我访问`https://jupyter.pigscanfly.ca/user/holdenk/proxy/dask-jovyan-4c81d51e-3.jhub:8787/status`来访问端点`dask-jovyan-4c81d51e-3.jhub:8787/status`。

本章示例运行期间的 Dask UI 如图 3-1 所示。

![spwd 0301](img/spwd_0301.png)

> **图 3-1. Dask UI**

该 UI 允许你查看 Dask 正在做什么、工作节点上存储了什么，并探索执行图。我们将在"可视化"中更详细地讨论执行图。

# 序列化和 Pickling

分布式和并行系统依赖于序列化（在 Python 中有时称为 pickling）来在进程之间共享数据和函数/代码。Dask 使用混合的序列化技术来匹配用例，并提供钩子以便在默认设置不满足需求时按类进行扩展。

`Cloudpickle`序列化 Dask 中的函数和通用 Python 类型。大多数 Python 代码不依赖于序列化函数，但集群计算通常需要。`Cloudpickle`是一个为集群计算设计的项目，能够序列化和反序列化比 Python 内置`pickle`更多的函数。

> **警告**



Dask 具备扩展序列化的能力，但其注册方法不会自动发送给工作节点，且并非总是被使用。^(6)

Dask 内置了对 numpy 数组、稀疏矩阵和 cupy 的特殊处理。这些序列化方式通常比默认序列化器更节省空间。当你创建一个包含这些类型之一且无需任何特殊初始化的类时，应从 `dask.distributed.protocol` 调用 `register_generic(YourClass)` 以利用 Dask 的特殊处理。

如果你有一个不可序列化的类，如 示例 3-4 所示，你可以对其进行包装以添加序列化函数，如 示例 3-5 所示。

##### 示例 3-4. Dask 序列化失败

```
class ConnectionClass:
    def __init__(self, host, port):
        import socket
        self.socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.socket.connect((host, port))

@dask.delayed
def bad_fun(x):
    return ConnectionClass("www.scalingpythonml.com", 80)

# 序列化失败
if False:
    dask.compute(bad_fun(1))
```

##### 示例 3-5. 自定义序列化

```
class SerConnectionClass:
    def __init__(self, conn):
        import socket
        self.conn = conn

    def __getstate__(self):
        state_dict = {"host": self.conn.socket.getpeername()[0], "port": self.conn.socket.getpeername()[1]}
        return state_dict

    def __setsate__(self, state):
        self.conn = ConnectionClass(state["host"], state["port"])
```

如果你控制原始类，也可以直接添加 `getstate` / `setstate` 方法，而不是像上面那样进行包装。

###### 注意

Dask 会自动尝试压缩序列化数据，这通常能提升性能。你可以通过将 `distributed.comm.compression` 设置为 `None` 来禁用此功能。

# 集合的分区/分块

分区使你能够控制处理数据所使用的任务数量。如果你有数十亿行数据，为每一行使用一个任务，调度任务所花费的时间将超过工作本身。理解分区是高效利用 Dask 的关键。

Dask 在其每个集合中对分区的术语略有不同。在 Dask 中，分区影响数据在集群上的位置，针对你的问题选择合适的分区可以带来数量级的性能提升。分区有几个不同的方面，例如每个分区的大小、分区数量，以及可选的属性，如分区键和排序与非排序。

分区的数量和大小密切相关，并影响最大并行度。分区过小或分区过多，意味着 Dask 调度任务的时间将超过运行任务的时间。分区大小的通用“最佳点”大约在 100MB 到 1GB 之间，但如果你对每个元素的计算开销非常大，较小的分区大小可能表现更好。

理想情况下，你的分区大小应相似，以避免出现“拖后腿”的情况。当分区大小不同时，称为“数据倾斜”。数据倾斜有多种来源，从输入文件大小到键倾斜（当使用键时）。当数据倾斜过于严重时，你需要重新分区数据。

###### 提示

Dask UI 是查看是否可能存在“拖后腿”情况的好地方。

## Dask 数组

Dask 数组的分区称为“块”，表示元素的数量。Dask 并不总是知道每个块的大小，尽管它总是知道块的数量，但当你应用过滤器或加载数据时，Dask 不知道每个块的大小。对 Dask 数组进行索引或切片要求 Dask 知道每个块的大小，以便 Dask 能够找到包含所需元素的块。根据你的 Dask 数组的创建方式，Dask 可能知道也可能不知道每个块的大小。我们将在 Dask 集合章节中更详细地讨论这一点。如果你想对 Dask 不知道块大小的数组进行索引，你需要先在数组上调用 `compute_chunk_sizes()`。从本地集合创建 Dask 数组时，你可以指定目标块大小，如 示例 3-6 所示。

##### 示例 3-6. 自定义数组块大小

```
distributed_array = da.from_array(list(range(0, 10000)), chunks=10)
```

分区/分块不必是静态的，`rechunk` 函数允许你更改 Dask 数组的块大小。

## Dask 包

Dask 包的分区称为分区。与 Dask 数组不同，由于 Dask 包不支持索引，Dask 不跟踪每个分区中的元素数量。当你使用 scatter 时，Dask 会尝试尽可能好地分区数据，但后续迭代可能会改变每个分区内的元素数量。与 Dask 数组类似，从本地集合创建时，你可以指定包的分区数量，只是参数名为 `npartitions` 而不是 `chunks`。

你可以通过调用 `repartition` 并指定 `npartitions`（用于固定分区数量）或 `partition_size`（用于指定每个分区的目标大小）来更改包中的分区数量。指定 `partition_size` 的开销更大，因为 Dask 需要进行一些额外计算来确定匹配的分区数量。

你可以将数据视为“键控”的，当存在索引时，或者数据可以通过值进行查找——就像在哈希表中一样。虽然包实现了“键控”操作，如 `groupBy`，其中相同键的值会被合并，但其分区对键没有任何概念，因此键控操作始终在所有分区上进行。^(7)

## Dask 数据框

数据框在分区方面拥有最多的选项。数据框可以有不同大小的分区，以及已知或未知的分区。对于未知分区，数据已分布，但 Dask 无法确定哪个分区包含特定的键。未知分区经常发生，因为任何可能改变键值的操作都会导致未知分区。数据框上的 `known_divisions` 属性允许你查看 Dask 是否知道分区情况，而 `index` 属性显示使用的分割和列。

如果数据框具有正确的分区，像 `groupBy` 这样通常涉及大量节点间通信的操作可以以更少的通信执行。通过 id 访问行要求数据框在该键上进行了分区。如果你想更改数据框分区的列，可以调用 `set_index` 来更改索引。设置索引，就像所有重新分区操作一样，涉及在工作节点之间复制数据，这称为 shuffle。

###### 提示

数据集的“正确”分区器不仅取决于数据，还取决于你的操作。

## Shuffle

Shuffle 指的是在不同工作节点之间传输数据以重新分区数据。Shuffle 可能是显式操作的结果，例如调用 `repartition`，也可能是隐式的，例如按键分组数据或执行聚合。Shuffle 往往相对昂贵，因此尽量减少其发生频率并减少移动的数据量是有用的。

理解 shuffle 最直接的情况是你明确要求 Dask 重新分区数据时。在这些情况下，你通常会看到多对多的工作节点通信，大部分数据需要通过网络传输。这自然比数据能够在本地处理的情况更昂贵，因为网络速度比 RAM 慢得多。



另一种触发洗牌的重要方式是通过**归约/聚合**隐式实现。在这些情况下，如果归约或聚合的部分操作可以在数据移动之前执行，Dask 就能通过网络传输更少的数据，从而加快洗牌速度。

> **提示**
>
> 有时你会看到“map-side”和“reduce-side”这样的术语，这实际上指的是洗牌之前和之后。

我们将在接下来的两章中探讨如何最小化洗牌的影响，届时会介绍聚合操作。

## 加载时的分区

到目前为止，你已经了解了如何在从本地集合创建时控制分区，以及如何更改现有分布式集合的分区。从延迟任务创建集合时，分区通常是 1:1 的，每个延迟任务对应一个分区。从文件加载数据时，分区会变得稍微复杂一些，比如文件布局和压缩。一般来说，最佳实践是通过调用`npartitions`（用于 bags）、`chunks`（用于数组）或`index`（用于数据框）来查看已加载数据的分区情况。

# 任务、图与惰性求值

任务是 Dask 用来实现`dask.delayed`、futures 以及 Dask 集合操作的基本构建块。每个任务代表一小块 Dask 无法进一步分解的计算。任务通常是细粒度的，在计算结果时，Dask 会尝试将多个任务合并为单个执行。

## 惰性求值

除了 Dask futures 之外，Dask 的大部分操作都是惰性求值的。惰性求值将组合计算的责任从你转移到了调度器。这意味着 Dask 会在合适的时候合并多个函数调用。不仅如此，有时如果只需要结构的一部分，Dask 有时可以通过仅评估相关部分（如`head`或`tail`调用）来进行优化。^(8) 实现惰性求值需要 Dask 构建一个任务图。这个任务图也用于容错。

与 Dask 的其他部分不同，futures 是立即求值的，这限制了将它们链接在一起时可用的优化，因为调度器在开始执行第一个 future 时对全局情况的了解较少。Futures 仍然会创建任务图，你可以在下一节中通过可视化来验证这一点。

## 任务依赖

除了“嵌套任务”中的嵌套任务外，你还可以将 Dask Delayed 对象用作另一个延迟计算的输入，Dask 的`submit`/`compute`函数会为你构建一个任务图。

### 示例 3-7. 任务依赖示例

```python
@dask.delayed()
def string_magic(x, y):
    lower_x = x.lower()
    lower_y = y.lower()
    return (lower_x in lower_y) or (lower_y in lower_x)

@dask.delayed()
def gen(x):
    return x

f = gen("farts")
compute = string_magic(f, f)
```

> **注意**
>
> 你不需要传递“真实”值，例如，如果一个函数更新了数据库，你想在之后运行另一个函数，即使你实际上不需要它的 Python 返回值，也可以将其作为参数传递。

## 可视化

可视化任务图是你在学习任务图和未来调试时可以使用的绝佳工具。`visualize`函数在 dask 库和所有 Dask 对象上都有定义。与其在多个对象上分别调用`.visualize`，不如调用`dask.visualize`并传入你计划计算的对象列表，以查看 Dask 如何组合任务图。

你现在应该尝试一下，可视化上一章中每个人都喜欢的单词计数示例。当你对`words_bag.frequencies()`调用`dask.visualize`时，你应该会得到一个类似图 3-2 的结果。

![spwd 0302](img/spwd_0302.png)

> **图 3-2. 可视化的单词计数任务图**

> **提示**
>
> Dask UI 也会显示任务图的可视化表示，无需修改你的代码。

## 中间任务结果

中间任务结果通常在依赖任务开始执行后就会被移除。当我们需要对同一数据执行多次计算时，这可能不是最优的。一个解决方案是将所有执行合并到一次`dask.compute`调用中，这样 Dask 就能根据需要保留数据。这在交互式情况下（我们事先不知道计算内容）和迭代情况下会失效。在这些情况下，某种形式的缓存或持久化会很有益。你将在本章后面学习如何应用缓存。

## 任务规模

Dask 使用集中式调度器，这是许多系统的常用技术。然而，这意味着虽然一般任务调度开销是 1 毫秒，但随着系统中任务数量的增加，调度器可能成为瓶颈，开销也会增长。反直觉的是，这意味着随着系统规模扩大，我们可能从更大、更粗粒度的任务中受益。

## 过大的任务图

有时任务图本身可能变得过大，Dask 无法处理。这可能表现为客户端或调度器上的内存不足异常，或者更常见的是作业随着迭代而变慢。最常见的情况发生在递归算法中。一个常见的例子是分布式交替最小二乘法，其中图可能变得过于昂贵而无法保留。

遇到任务图过大的情况时，第一步是看看是否可以通过使用更大的工作块或切换算法来减少并行性。例如，如果我们考虑用递归计算斐波那契数，更好的选择是使用动态规划或记忆化解决方案，而不是试图用 Dask 分发计算任务。

如果你有一个迭代算法，并且没有更好的方法来实现你的目标，你可以通过定期写出中间工作并重新加载它来帮助 Dask。^(9) 这样做，Dask 就不必跟踪创建数据所涉及的所有步骤，而只需要记住数据的位置。接下来的两章将探讨如何高效地写入和加载数据，以实现这些和其他目的。

> **提示**
>
> 在 Spark 中，等效的概念被称为“检查点”。

## 组合计算

为了充分利用 Dask 的图优化，以更大的批次提交工作非常重要。首先，当你使用`dask.compute`阻塞结果时，小批次会限制并行性。如果你有一个共享父节点，比如同一数据上的两个结果，一起提交计算允许 Dask 共享底层数据的计算。你可以通过调用任务列表的`visualize`来验证 Dask 是否能够共享一个公共节点，例如，如果你采用[待补充链接]中的示例并将两个任务一起可视化，你会在[待补充链接]中看到共享节点。

有时你无法一起提交计算，但你仍然知道你想重用一些数据。在这些情况下，你应该探索持久化。

## 持久化、缓存与记忆化

持久化允许你将指定的 Dask 集合保留在集群的内存中。要持久化一个集合以供将来重用，只需在该集合上调用`dask.persist`。如果你选择持久化，你将负责告诉 Dask 何时完成使用分布式集合。与 Spark 不同，Dask 没有简单的`unpersist`等效方法，相反，你需要释放每个分区的底层 futures，如示例 3-8 所示。

### 示例 3-8. 使用 Dask 进行手动持久化和内存管理



```
df.persist
# 你在 DF 上执行一系列操作

# 我完成了！
from distributed.client import futures_of
list(map(lambda x: x.release(), futures_of(df)))
```

###### 警告

一个常见的错误是持久化和缓存那些只使用一次或计算成本不高的数据。

Dask 的本地模式有一个基于 `cachey` 的尽力缓存系统。由于这仅在本地模式下有效，我不会深入细节，但如果你在本地模式下运行，可以查看[本地缓存文档](https://docs.dask.org/en/stable/caching.html)。

###### 警告

当你尝试以分布式方式使用 Dask 缓存时，Dask 不会引发错误，它只是不起作用。因此，当从本地模式迁移到分布式模式时，请确保检查是否使用了 Dask 的本地缓存。

# 容错性

Dask 的任务图用于提供其容错性，类似于 Spark。随着你使用的计算机数量增加，容错性变得越来越重要。当你在单台计算机上使用 Dask 时，容错性的概念不太重要，因为如果你的唯一计算机发生故障，就没有什么可以恢复的。然而，当你有数百台机器时，其中任何一台机器发生故障的概率就会增加。分布式系统中存在许多不同类型的故障，但幸运的是，其中许多可以以相同的方式处理。

Dask 会自动重试调度器与工作节点失去连接的任务。这种重试是通过使用 Dask 用于惰性求值的相同计算图来完成的。

###### 警告

`dask` 客户端对连接到调度器的网络问题**不**具备容错性。你可以使用的一种缓解技术是在与调度器相同的网络中运行你的客户端。

机器故障是分布式系统中的一个现实问题。当工作节点发生故障时，Dask 会将其视为网络故障，重试任何必要的任务。然而，Dask 无法从调度器或客户端代码的故障中恢复。^(10) 这使得在共享环境中运行时，以高优先级运行客户端和调度器节点以避免被抢占变得非常重要。

Dask 会自动重试导致工作节点退出或崩溃的软件故障。与机器故障类似，从 Dask 的角度来看，工作节点退出和网络故障看起来是一样的。

`IOErrors` 和 `OSErrors` 异常是 Dask 将重试的仅有的两类异常。如果你的工作进程引发这些错误之一，它们会被序列化并传输到调度器。Dask 的调度器随后会重试该任务。如果你的代码遇到不应重试的 `IOError`（例如，一个不存在的网页），你需要将其包装在另一个异常中，以防止 Dask 重试它。

由于 Dask 会重试失败的计算，因此对副作用或更改值要格外小心。例如，如果你有一个 Dask Bag 交易记录，并在 `map` 过程中更新数据库，Dask 可能会多次重新执行该 Bag 上的某些操作，导致数据库更新多次。如果我们考虑从 ATM 取款，我们可以看到这将导致一些不愉快的客户和不正确的数据。相反，如果你需要修改少量数据，可以将其带回本地集合。

如果你的程序遇到任何其他异常，Dask 会将异常返回给你的主线程。^(11)

# 结论

在本章之后，你应该很好地理解了 Dask 如何能够扩展你的 Python 代码。你现在应该了解分区的基础知识、为什么这很重要、任务大小调整以及 Dask 的容错方法。这将为你决定何时应用 Dask 以及接下来几章深入探讨 Dask 的集合库打下良好的基础。在下一章中，我们将重点介绍 Dask 的 DataFrame，因为它们是 Dask 分布式集合中功能最全面的。

^(1) 除非你在云提供商工作，并且计算机几乎免费。如果你确实在云提供商工作，请给我们发送云积分。

^(2) 包括 OSX 和 Linux。

^(3) 这还涉及存储驱动线程中任何对象的第二份副本，然后在工作节点中使用。由于 Dask 对其集合进行分片，这通常不会像“普通”多处理那样迅速导致内存爆炸。

^(4) 快速说五遍这个

^(5) 自动获取和传输库将非常困难且缓慢，尽管在某些情况下可以做到。

^(6) 参见 `dask-distributed` GitHub 问题 [5561](https://github.com/dask/distributed/issues/5561) 和 [2953](https://github.com/dask/distributed/issues/2953)。

^(7) 来自数据库背景的人，可以将其视为 Spark 中的 `groupBy` 的“全扫描”或“全混洗”。

^(8) Dask 何时能优化求值比较复杂，但请记住，任务是计算的基本单位，Dask 无法在任务内部进一步分解计算。因此，由许多单独任务创建的 DataFrame，如果你对其调用 `head`，是 Dask 优化的绝佳候选者，但单个任务创建的大 DataFrame，Dask 无法在“内部”分解。

^(9) 如果数据集足够小，你也可以使用 `collect` 和 `scatter`。

^(10) 这对于大多数类似系统来说很常见。Spark 确实具有从主节点故障中恢复的有限能力，但有许多限制且不常使用。

^(11) 对于从 Spark 迁移过来的用户，这种重试行为有所不同。Spark 会重试大多数异常，而 Dask 只会重试导致工作节点退出的错误，或 `IOError` 或 `OSError`。

# 第 4 章. Dask DataFrame

Pandas DataFrame 虽然流行，但随着数据规模的增长，由于将整个数据存储在内存中，很快就会遇到内存限制。Pandas DataFrame 拥有用于各种数据操作的健壮 API，通常是许多分析和机器学习项目的起点。虽然 pandas 本身没有内置机器学习功能，但数据科学家经常在新项目的探索阶段将其用作数据和特征准备的一部分。因此，扩展 Pandas DataFrame 以能够处理大型数据集对许多数据科学家至关重要。大多数数据科学家已经熟悉 pandas 库，而 Dask 的 DataFrame 实现了 pandas API 的大部分功能，同时增加了扩展能力。

Dask 是最早实现 pandas API 可用子集的项目之一，其他项目如 Spark 也添加了它们自己的方法。本章假设你对 pandas DataFrame API 有很好的理解；如果没有，你应该查看 Wes McKinney 的 *Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython*。

得益于鸭子类型，你通常可以对 Dask DataFrame 进行微小的更改，将其用作 Pandas DataFrame 的替代品。然而，这可能会带来性能上的缺点，并且某些功能不存在。这些缺点源于 Dask 的分布式并行特性，这为某些类型的操作增加了通信成本。在本章中，你将学习如何最小化这些性能缺点并解决任何缺失的功能。



Dask DataFrame 要求你的数据和计算方式都适合使用 Pandas DataFrame。Dask 为非结构化数据提供了 bag，为数组结构化数据提供了 array，为任意函数提供了 delayed，为有状态操作提供了 actor。即使在小规模场景下，如果你认为 pandas 不适合解决你的问题，那么 Dask DataFrame 可能也不是正确的解决方案。

# Dask DataFrame 的构建方式

Dask DataFrame 构建在 Pandas DataFrame 之上。每个分区都存储为一个 pandas DataFrame。^(1) 使用 pandas DataFrame 作为分区简化了许多 API 的实现。这对于基于行的操作尤其如此，Dask 会将函数调用传递给每个 pandas DataFrame。

Dask DataFrame 的大部分分布式组件都使用三个核心构建块：`map_partitions`、`reduction` 和 `rolling`。你通常不需要直接调用这些函数，而是使用更高级的 API，但理解它们及其工作方式对于理解 Dask 的工作原理至关重要。`shuffle` 是分布式 DataFrame 重新组织数据的关键构建块。与其他构建块不同，你可能更频繁地直接使用它，因为 Dask 无法完全抽象掉分区操作。

# 加载与写入

数据分析的价值取决于其可访问的数据，而我们的洞察力只有在能促成行动时才有帮助。由于并非所有数据都在 Dask 中，因此从外部世界读取和写入数据至关重要。到目前为止，本书中的示例主要使用本地集合，但你还有更多选择。

Dask 支持读取和写入多种标准文件格式和文件系统。这些格式包括 CSV、HDF、定宽格式、Parquet 和 ORC。Dask 支持许多标准分布式文件系统，从 HDFS 到 S3，以及从“常规”文件系统读取。

> **提示**
> 在 Dask 中从“常规”“本地”文件读取可能很复杂，因为文件需要存在于所有工作节点上。如果文件仅存在于主节点上，请考虑将其复制到分布式文件系统（如 S3 或 NFS），或者如果文件足够小，可以本地加载并使用 Dask 的 `client.scatter` 函数来分发数据。文件足够小*可能*表明你还不需要 Dask，除非对它们的处理很复杂/缓慢。

## 格式

Dask 的 DataFrame 加载和写入函数以 `to_` 或 `read_` 作为前缀。每种格式都有自己的配置，但通常第一个位置参数是要读取的数据位置。该位置可以是文件的通配符路径（例如，`s3://test-bucket/magic/*`）、文件列表或常规文件位置。

> **注意**
> 通配符路径仅适用于支持目录列表的文件系统。例如，它们不适用于 HTTP。

加载数据时，拥有正确数量的分区将加速所有操作。有时无法以正确的分区数量加载数据，在这种情况下，你可以在加载后重新分区数据。如前所述，更多的分区允许更高的并行性，但也有非零的开销。不同的格式有略微不同的控制方式。HDF 接受 `chunksize`，表示每个分区的行数。Parquet 也接受 `split_row_groups`，它接受一个整数，表示希望从 parquet 文件中分出的逻辑分区数，Dask 会将整个集合分成这些块或更少。如果未给出，默认行为是每个分区对应一个 parquet 文件。基于文本的格式（CSV、定宽格式等）接受一个 `blocksize` 参数，其含义与 Parquet 的 `chunksize` 相同，但最大值为 64MB。你可以通过加载数据集并查看任务和分区数量随目标大小减小而增加来验证这一点，如 示例 4-1 所示。

### 示例 4-1. Dask DataFrame 以 1KB 块加载 CSV

```python
many_chunks = dd.read_csv(url, blocksize="1kb")
many_chunks.index
```

加载 CSV 和 JSON 文件可能比 Parquet 和其他自描述数据类型更复杂，因为它们没有编码任何模式信息。Dask DataFrame 需要知道不同列的类型才能正确序列化数据。默认情况下，Dask 会自动查看前“几条”记录并猜测每列的数据类型。这个过程被称为模式推断，可能相当缓慢。

### 示例 4-2. Dask DataFrame 完全依赖推断加载 CSV

```python
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021")
```

不幸的是，模式推断并不总是有效。例如，如果你尝试从 `https://gender-pay-gap.service.gov.uk/viewing/download-data/2021` 加载英国的性别薪酬差距数据，当你尝试访问数据时，如 示例 4-2 所示，你会得到一个“在 `pd.read_csv`/`pd.read_table` 中发现不匹配的数据类型”的错误。当 Dask 的列类型推断不正确时，你可以通过指定 `dtype` 参数来覆盖它（按列），如 示例 4-3 所示。

### 示例 4-3. Dask DataFrame 加载 CSV 并指定数据类型

```python
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    dtype={'CompanyNumber': 'str', 'DiffMeanHourlyPercent': 'float64'})
```

> **注意**
> 理论上，你可以通过指定 `sample` 参数来让 Dask 采样更多记录，但这目前并不能解决问题。^(2)

即使模式推断没有返回错误，依赖它也有许多缺点。模式推断涉及采样数据，因此其结果既是概率性的也是缓慢的。如果可能，你应该使用自描述格式或以其他方式避免模式推断，这样你的数据加载会更快、更可靠。你可能遇到的一些常见自描述格式包括 Parquet、Avro 和 ORC。

从新文件格式读取和写入是大量的工作，特别是如果没有现有的 Python 库。如果有现有的库，你可能会发现将原始数据读入 bag 并使用 map 函数解析它更容易，我们将在下一章中进一步探讨这一点。

> **提示**
> Dask 在加载时不会检测已排序的数据。相反，如果你有预排序的数据，在设置索引时添加 `sorted=true` 参数以利用这一点，你将在下一节中了解这一点。如果在数据未排序时指定此参数，可能会导致静默的数据损坏。

你还可以将 Dask 连接到数据库或微服务。关系数据库是一个极好的工具，在简单的读写操作上通常性能很高。通常关系数据库支持分布式部署，数据被分割到多个节点上，这主要用于大型数据集。它们擅长处理大规模事务，但在同一节点上运行分析功能可能会遇到问题。Dask 可用于高效地读取和计算此 SQL 数据库。

你可以使用 Dask 内置的支持，通过 SQLAlchemy 加载 SQL 数据库。为了让 Dask 在多台机器上分割查询，你需要给 Dask 一个 `index` 键。通常 SQL 数据库会有一个主键或数字索引键，你可以用于此目的。例如，`read_sql_table("customers", index_col="customer_id")`。

更高级的数据库或微服务连接最好使用 bag 接口并编写自定义加载代码，你将在下一章中了解更多。

### 示例 4-4. 使用 Dask DataFrame 从 SQL 读取和写入



```
from sqlite3 import connect
from sqlalchemy import sql
import dask.dataframe as dd

#sqlite 连接
db_conn = "sqlite://fake_school.sql"
db = connect(db_conn)

col_student_num = sql.column("student_number")
col_grade = sql.column("grade")
tbl_transcript = sql.table("transcripts")

select_statement = sql.select([col_student_num,
                              col_grade]
                             ).select_from(tbl_transcript)

#从 SQL 数据库读取
ddf = dd.read_sql_query(select_stmt,
                       npartitions=4,
                       index_col=col_student_num,
                       con=db_conn)

#或者，读取整个表
ddf = dd.read_sql_table("transcripts",
                       db_conn,
                       index_col="student_number",
                       npartitions=4
                       )

#执行一些 ETL 操作...

#保存到数据库
ddf.to_sql("transcript_analytics",
          uri=db_conn,
          if_exists='replace',
          schema=None,
          index=False
          )
```

## 文件系统

加载数据可能是一项繁重的工作，并且可能成为瓶颈，因此 Dask 像处理大多数其他任务一样，将此过程分布式化。如果你使用 Dask 分布式，每个工作节点都必须能够访问文件以实现并行加载。网络文件系统允许所有节点访问文件，而不是将文件复制到每个工作节点。Dask 的文件访问层使用`FSSPEC`库（来自 intake 项目）来访问不同的文件系统。由于`FSSPEC`支持如此多的文件系统，它不会安装每个受支持文件系统的依赖项。你可以通过运行以下命令查看支持哪些文件系统以及哪些需要额外的包：

##### 示例 4-5\. `FSSPEC` 列出支持的文件系统

```
from fsspec.registry import known_implementations
known_implementations
```

许多文件系统需要某种配置，无论是端点还是凭证。通常，新的文件系统（如 MINIO）提供 S3 兼容的 API，但会重载端点，并且需要一些额外的配置才能正常工作。使用 Dask 时，你可以通过`storage_options`向读/写函数指定配置参数。每个人的配置在这里可能都会有所不同。^(4) Dask 会将你的`storage_options`字典作为关键字参数传递给底层的`FSSPEC`实现。例如，我的 minio 的`storage_options`如示例 4-6 所示。

##### 示例 4-6\. Dask 配置 MINIO

```
minio_storage_options = {
    "key": "YOURACCESSKEY",
    "secret": "YOURSECRETKEY",
    "client_kwargs": {
        "endpoint_url": "http://minio-1602984784.minio.svc.cluster.local:9000",
        "region_name": 'us-east-1'
    },
    "config_kwargs": {"s3": {"signature_version": 's3v4'}},
}
```

# 索引

对 DataFrame 进行索引是 pandas 的强大功能之一，但在像 Dask 这样的分布式系统中会有一些限制。由于 Dask 不跟踪每个分区的大小，因此不支持按行进行位置索引。你可以对列使用位置索引，以及对列或行使用标签索引。

索引常用于过滤数据，只保留你需要的组件。我在旧金山新冠疫情数据中就是这样做的，只查看所有疫苗接种状态人群的病例率，如示例 4-7 所示。

##### 示例 4-7\. Dask DataFrame 索引

```
mini_sf_covid_df = (sf_covid_df
                    [sf_covid_df['vaccination_status'] == 'All']
                    [['specimen_collection_date', 'new_cases']])
```

如果你确实需要按行进行位置索引，你可以通过计算每个分区的大小并使用它来选择所需的分区子集来实现自己的索引。这非常低效，因此 Dask 避免直接实现，以便你在执行此操作前做出有意识的选择。

# 洗牌

如前一章所述，洗牌的开销很大。洗牌开销大的主要原因是进程间移动数据的序列化开销，以及网络相对于从内存读取数据的相对缓慢。这些成本随着被洗牌数据量的增加而增加，因此 Dask 有技术来减少被洗牌的数据量。这些技术依赖于某些数据属性或正在执行的操作。

## 滚动窗口和 `map_overlap`

一种可能触发洗牌需求的情况是滚动窗口，在分区的边缘，你的函数需要来自其邻居的一些记录。Dask DataFrame 有一个特殊的`map_overlap`函数，你可以在其中指定要传输的行的`look-after`窗口（也称为前瞻窗口）和`look-before`窗口（也称为回溯窗口）（可以是整数或时间增量）。利用这一点的最简单例子是滚动平均值，如示例 4-8 所示。

##### 示例 4-8\. Dask DataFrame 滚动平均值

```
def process_overlap_window(df):
    return df.rolling('5D').mean()

rolling_avg = partitioned_df.map_overlap(
    process_overlap_window,
    pd.Timedelta('5D'),
    0)
```

使用`map_overlap`允许 Dask 只传输所需的数据。为了使此实现正常工作，你的最小分区大小需要大于最大的窗口。

###### 警告

Dask 的滚动窗口不会跨越多个分区。如果你的 DataFrame 分区使得`look-after`或`look-back`大于邻居分区的长度，结果将失败或不正确。Dask 会验证时间增量的`look-after`，但不会对`look-backs`或整数`look-after`执行此类检查。

一种有效但开销较大的技术是`repartition`你的 Dask DataFrame，以解决 Dask 的单分区前瞻/回溯限制。

## 聚合

聚合是另一种可以减少需要通过网络传输的数据量的特殊情况。聚合是合并记录的函数。如果你来自 map/reduce 或 Spark 背景，`reduceByKey`是经典的聚合。聚合可以是“按键”聚合，也可以是整个 DataFrame 的全局聚合。

要按键聚合，你首先需要调用`groupby`，并传入表示键的列，或用于聚合的键函数。例如，调用`df.groupby("PostCode")`按邮政编码对 DataFrame 进行分组，或调用`df.groupby(["PostCode", "SicCodes"])`使用列的组合进行分组。在功能方面，许多相同的 pandas 聚合函数都可用，但 Dask 中聚合的性能与本地 pandas DataFrame 非常不同。

###### 提示

如果你按键分区聚合，Dask 可以在不需要洗牌的情况下计算聚合。

加速聚合的第一种方法是减少你聚合的列，因为处理最快的数据是没有数据。最后，在可能的情况下，同时进行多个聚合可以减少相同数据需要洗牌的次数。因此，如果你需要计算平均值和最大值，你应该同时计算两者（示例 4-9）。

### 示例 4-9\. Dask DataFrame 同时计算最大值和平均值

```
dask.compute(
    raw_grouped[["new_cases"]].max(),
    raw_grouped[["new_cases"]].mean())
```

对于像 Dask 这样的分布式系统，如果一个聚合可以部分求值然后合并，你可以在洗牌前潜在地合并一些记录。并非所有的部分聚合都是平等的。部分聚合重要的是，在合并具有相同键的值时，与原始多个值相比，数据量减少了多少。
```



最高效的聚合操作无论记录数量多少，都只占用次线性空间。其中一些操作可以占用恒定空间，例如 `sum`、`count`、`first`、`minimum`、`maximum`、`mean` 和 `standard deviation`。更复杂的任务，如分位数和去重计数，也有次线性近似选项。这些近似选项非常有用，因为精确答案可能需要线性增长的存储空间。^(5)

有些聚合函数的增长不是次线性的，但“倾向于”或“可能”不会增长过快。去重计数就属于这一类，但如果你的所有值都是唯一的，则无法节省空间。

要利用高效聚合，你需要使用 Dask 的内置聚合，或者使用 Dask 的聚合类编写自己的聚合。只要可能，请使用内置聚合。内置聚合不仅更省力，而且通常更快。并非所有 pandas 聚合都直接支持 Dask，因此有时你唯一的选择是编写自己的聚合。

如果你选择编写自己的聚合，需要定义三个函数：`chunk` 用于处理每个分组分区/块，`agg` 用于合并分区之间 `chunk` 的结果，以及（可选的）`finalize` 用于获取 `agg` 的结果并生成最终值。

理解如何使用部分聚合的最快方法是查看一个使用所有三个函数的示例。使用示例 4-10 中的加权平均，可以帮助你思考每个函数需要什么。第一个函数需要计算加权值和权重。`agg` 函数通过对元组的每一部分求和来合并这些值。最后，`finalize` 函数将总和除以权重。

### 示例 4-10\. Dask 自定义聚合

```python
# 编写自定义加权平均，我们为每个块获取一个具有多列的 DataFrameGroupBy 
# 或 SeriesGroupBy
def process_chunk(chunk):
    def weighted_func(df):
        return (df["EmployerSize"] * df["DiffMeanHourlyPercent"]).sum()
    return (chunk.apply(weighted_func), chunk.sum()["EmployerSize"])

def agg(total, weights):
    return (total.sum(), weights.sum())

def finalize(total, weights):
    return total / weights

weighted_mean = dd.Aggregation(
    name='weighted_mean',
    chunk=process_chunk,
    agg=agg,
    finalize=finalize)

aggregated = (df_diff_with_emp_size.groupby("PostCode")
              ["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean))
```

在某些情况下，例如纯求和，你不需要对 `agg` 的输出进行任何后处理；因此你可以跳过 `finalize` 函数。

并非所有聚合都必须按键进行；你也可以跨所有行计算聚合。然而，Dask 的自定义聚合接口仅通过按键操作暴露。

Dask 的内置完整 DataFrame 聚合使用一个名为 `apply_contact_apply` 的更低级接口进行部分聚合。与其学习两个不同的部分聚合 API，我更喜欢通过提供一个常量分组函数来进行静态 `groupby`。这样，我们只需要知道一个聚合接口。你可以使用它来查找整个 DataFrame 的聚合 COVID-19 数字，如示例 4-11 所示。

### 示例 4-11\. 聚合整个 DataFrame

```python
raw_grouped = sf_covid_df.groupby(lambda x: 0)
```

当存在内置聚合时，它们可能比你或我编写的聚合更好。有时部分聚合是部分实现的，例如 Dask 的 HyperLogLog：它仅针对完整 DataFrame 实现。你通常可以通过复制 `chunk` 函数、使用 `agg` 的 `combine` 参数以及使用 `finalize` 的 `aggregate` 参数，将简单聚合从 `apply_contact_apply` 或 `aca` 转换过来。这通过移植 Dask 的 HyperLogLog 实现在示例 4-12 中展示。

### 示例 4-12\. 将 Dask 的 HyperLogLog 包装在 `dd.Aggregation` 中

```python
# 将 Dask 的 hyperloglog 包装在 dd.Aggregation 中

from dask.dataframe import hyperloglog

approx_unique = dd.Aggregation(
    name='aprox_unique',
    chunk=hyperloglog.compute_hll_array,
    agg=hyperloglog.reduce_state,
    finalize=hyperloglog.estimate_count)

aggregated = (df_diff_with_emp_size.groupby("PostCode")
              ["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean))
```

慢/低效的聚合（或那些极有可能导致内存不足异常的聚合）使用的存储与被聚合的记录成比例。这个慢组中的例子包括制作列表和简单计算精确分位数。^(6) 对于这些慢聚合，使用 Dask 的聚合类相比 `apply` API 没有优势，你可能为了简单起见希望使用后者。例如，如果你只是想按邮政编码获取雇主 ID 列表，而不是编写三个函数，你可以使用像 `df.groupby("PostCode")["EmployerId"].apply(lambda g: list(g))` 这样的单行代码。Dask 将 `apply` 函数实现为“完全洗牌”，这将在下一节中介绍。

###### 警告

当你使用 `apply` 函数时，Dask 无法应用部分聚合。

## 完全洗牌和分区

如果某个操作在 Dask 中似乎比你在本地 DataFrame 中预期的要慢，可能是因为它需要完全洗牌。一个例子是排序，这在分布式系统中本质上是昂贵的，因为它通常需要洗牌。完全洗牌有时是 Dask 工作中不可避免的一部分。反直觉的是，虽然完全洗牌本身很慢，但你可以使用它们来加速未来在相同分组键上发生的所有操作。如聚合部分所述，触发完全洗牌的方式之一是在分区未对齐时使用 `apply` 方法。

### 分区

你最常使用完全洗牌来重新分区数据。在处理聚合、滚动窗口或查找/索引时，拥有正确的分区非常重要。如滚动窗口部分所述，Dask 无法进行超过一个分区的向前或向后查看，因此需要正确的分区才能获得正确的结果。对于大多数其他操作，不正确的分区会减慢你的作业速度。

Dask 有三种主要方法来控制 DataFrame 的分区：`set_index`、`repartition` 和 `shuffle`。当你将分区更改为新的键/索引时使用 `set_index`。`repartition` 保持相同的键/索引但更改分割。`repartition` 和 `set_index` 接受类似的参数，其中 `repartition` 不接受索引键名。通常，如果你不更改用于索引的列，应该使用 `repartition`。`shuffle` 有点不同，因为它不会产生一个“已知”的分区方案，而像 `groupby` 这样的操作可以利用该方案。

| 方法 | 更改索引键 | 设置分区数 | 产生“已知”分区方案 | 理想用例 |
| --- | --- | --- | --- | --- |
| `set_index` | 是 | 是 | 是 | 更改索引键 |
| `repartition` | 否 | 是 | 是 | 增加/减少分区数 |
| `shuffle` | 否 | 是 | 否 | 键的倾斜分布^(a) |

^(a) 对键进行哈希以进行分布，如果键是唯一的（但聚集的），这有助于随机分布倾斜数据。



为 DataFrame 选择正确分区的第一步是决定是否需要索引。索引在按索引值过滤数据、索引操作、分组以及几乎所有其他“按键”类型操作时非常有用。其中一种按键操作是`groupby`，此时被分组的列可以作为键的良好候选。如果对某一列使用滚动窗口，该列必须作为键，这使得键的选择相对简单。一旦确定了索引，你可以使用索引列名调用`set_index`（例如`set_index("PostCode")`）。在大多数情况下，这会导致数据重新洗牌，因此这是调整分区大小的好时机。

###### 提示

如果不确定当前用于分区的键是什么，可以检查`index`属性来查看分区键。

选定键后，下一个问题是如何确定分区大小。["分区/分块集合"](https://example.com/ch03.html_basic_partitioning)中的建议通常适用：目标是创建足够多的分区以保持每台机器忙碌，但请记住 100MB 到 1GB 的一般最佳范围。如果你给出目标分区数，Dask 通常会计算出相当均匀的分割。^([7](https://example.com/ch04.html_idm46176630667264))值得庆幸的是，`set_index`也接受`npartitions`参数。要按邮政编码重新分区数据，设置 10 个分区，你可以添加`set_index("PostCode", npartitions=10)`，否则 Dask 将默认使用输入分区的数量。

如果计划使用滚动窗口，你可能需要确保每个分区覆盖正确的大小（就键范围而言）。要在`set_index`中完成此操作，你需要计算自己的分割点，以确保每个分区包含正确范围的记录。分割点指定为一个列表，从第一个分区的最小值开始，到最后一个分区的最大值结束。中间的每个值都是构成 Dask DataFrame 的 pandas DataFrame 之间的“切割”点。要创建分区为`[0, 100) [100, 200), [200, 300), [300, 500)`的 DataFrame，你可以编写`df.set_index("NumEmployees", divisions=[0, 100, 200, 300, 500])`。类似地，对于日期范围，要支持最长 7 天的滚动窗口，从疫情开始到撰写本文时的示例如[示例 4-13](https://example.com/ch04.html_set_index_with_rolling_window)所示。

##### 示例 4-13. 使用 set_index 的 Dask DataFrame 滚动窗口

```
divisions = pd.date_range(
    start="2021-01-01",
    end=datetime.today(),
    freq='7D').tolist()
partitioned_df_as_part_of_set_index = mini_sf_covid_df.set_index(
    'specimen_collection_date', divisions=divisions)
```

###### 警告

Dask（包括滚动时间窗口）假设你的分区索引是单调递增的。^([8](https://example.com/ch04.html_idm46176630607872))

到目前为止，你必须指定分区数量或特定的分割点，但你可能想知道 Dask 是否能自己弄清楚。值得庆幸的是，Dask 的`repartition`函数能够为给定的目标大小选择分割点。然而，这样做并非没有代价，因为 Dask 必须评估 DataFrame 以及重新分区本身。

##### 示例 4-14. Dask DataFrame 自动分区

```
reparted = indexed.repartition(partition_size="20kb")
```

###### 警告

Dask 的`set_index`有一个类似的`partition_size`参数，但截至撰写本文时，[仅适用于减少分区数量](https://github.com/dask/dask/issues/7110)。

正如你在本章开头所看到的，写入 DataFrame 时，每个分区都有自己的文件，但有时这会导致文件过大或过小。某些工具只能接受一个文件作为输入，因此你需要将所有内容重新分区为单个分区。其他时候，数据存储系统针对特定文件大小进行了优化，例如 HDFS 的默认块大小为 128MB。好消息是，`repartition`或`set_index`等方法技术可以为你解决这些问题。

# 尴尬并行操作

Dask 的`map_partitions`函数将一个函数应用于底层 pandas DataFrame 的每个分区，结果也是一个 pandas DataFrame。使用`map_partitions`实现的函数是尴尬并行的，因为它们不需要任何工作节点之间的数据传输。^([9](https://example.com/ch04.html_idm46176630568880)) Dask 使用`map_partitions`实现`map`，以及许多逐行操作。如果你想使用一个发现缺失的逐行操作，你可以自己实现它，如[示例 4-15](https://example.com/ch04.html_filna_ex)所示。

##### 示例 4-15. Dask DataFrame `fillna`

```
def fillna(df):
    return df.fillna(value={"PostCode": "UNKNOWN"}).fillna(value=0)

new_df = df.map_partitions(fillna)
# 由于索引中可能存在 NA，清除分区/分割信息
new_df.clear_divisions()
```

你不仅限于调用上述 pandas 的内置函数。只要你的函数接受并返回一个 DataFrame，你几乎可以在`map_partitions`内部做任何你想做的事情。

完整的 pandas API 太长，无法在本章中涵盖，但如果一个函数可以逐行操作，而无需了解前后的行，它可能已经使用`map_partitions`在 Dask DataFrame 中实现了。

在 DataFrame 上使用`map_partitions`时，你可以更改每一行的任何内容，包括它所分区的键。如果你**正在**更改分区键中的值，你**必须**要么使用`clear_divisions()`清除结果 DataFrame 上的分区信息，要么使用`set_index`指定正确的索引，你将在下一节中了解更多。

###### 警告

不正确的分区信息可能导致不正确的结果，而不仅仅是异常，因为 Dask 可能会错过相关数据。

# 处理多个 DataFrame

Pandas 和 Dask 有四个用于组合 DataFrame 的常用函数。其根源是`concat`函数，它允许在任何轴上连接 DataFrame。在 Dask 中连接 DataFrame 通常较慢，因为它涉及工作节点间的通信。其他三个函数是`join`、`merge`和`append`，它们都在`concat`之上实现了常见情况的特殊案例，并且具有略微不同的性能考虑。拥有良好的分割/分区（就键选择和分区数量而言）在处理多个 DataFrame 时会产生巨大差异。

Dask 的`join`和`merge`函数接受大多数标准 pandas 参数，以及一个额外的可选参数`npartitions`。`npartitions`指定目标输出分区数，但仅用于基于哈希的连接（你将在连接类型部分了解）。如果需要，两者都会自动重新分区你的输入 DataFrame。这很棒，因为你可能不知道分区情况，但由于重新分区可能很慢，当你不期望需要任何分区更改时，显式使用底层的`concat`函数可以帮助及早发现性能问题。Dask 的`join`只有在执行“左”或“外”连接类型时才能一次接受两个以上的 DataFrame。

###### 提示

Dask 有特殊逻辑来加速多 DataFrame 连接，因此在大多数情况下，与其执行`a.join(b).join(c).join(d).join(e)`，不如执行`a.join([b, c, d, e])`会更有益。但是，如果你正在对一个小数据集执行左连接，那么第一种语法可能更高效。



当你按行合并或 `concat` DataFrames 时，^(10) 性能取决于被合并的 DataFrames 的分区是否“有序排列”。我们称一系列 DataFrames 的分区是有序排列的，如果所有分区都是已知的，并且前一个 DataFrame 的最高分区低于下一个 DataFrame 的最低分区。如果任何输入具有未知分区，Dask 将生成一个没有已知分区的输出。当所有分区都已知时，Dask 将基于行的连接视为仅元数据更改，并且不会执行任何混洗操作。这要求分区之间没有重叠。还有一个额外的 `interleave_partitions` 参数，它将基于行的组合的连接类型更改为没有输入分区限制的类型，并产生一个已知的分区器。具有已知分区器的 Dask DataFrame 可以支持更快的按键查找和操作。

Dask 基于列的 `concat`（类似于 SQL JOIN）也对其正在组合的 DataFrames 的分区/分区器有限制。Dask 版本的 concat 仅支持“内连接”或完全“外连接”，不支持“左连接”或“右连接”。基于列的连接要求所有输入都具有已知的分区器，并且也会产生一个具有已知分区的 DataFrame。拥有已知的分区器对于后续连接很有用。

> **警告**
>
> 不要在对具有未知分区的 DataFrame 进行按行操作时使用 Dask 的 `concat`，因为它很可能会返回不正确的结果。^(11)

## 多 DataFrame 内部机制

Dask 使用四种技术——哈希、广播、分区和 `stack_partitions`——来组合 DataFrames，每种技术的性能差异很大。这四种函数并不与你选择的连接函数一一对应。相反，Dask 根据索引、分区和请求的连接类型（例如外连接/左连接/内连接）来选择技术。三种基于列的连接技术是哈希连接、广播连接和分区连接。当进行基于行的组合（例如 `append`）时，Dask 有一种特殊的技术叫做 `stack_partitions`，它特别快。理解每种技术的性能以及导致 Dask 选择哪种方法的条件非常重要。

*哈希连接*是 Dask 在没有其他连接技术适用时使用的默认方式。哈希连接会混洗所有输入 DataFrame 的数据，以便按目标键进行分区。哈希连接使用键的哈希值，这会导致生成的 DataFrame 不是任何特定顺序。因此，哈希连接的结果没有任何已知的分区。

*广播连接*非常适合将大型 DataFrame 与小型 DataFrame 连接。在广播连接中，Dask 获取较小的 DataFrame 并将其分发给所有工作节点。这意味着较小的 DataFrame 必须能够放入内存中。要告诉 Dask 某个 DataFrame 是广播的良好候选者，你可以确保它全部存储在一个分区中，例如调用 `repartition(npartitions=1)`。

*分区连接*发生在沿索引组合所有 DataFrame 的分区/分区器都已知的 DataFrame 时。由于输入分区是已知的，Dask 能够对齐 DataFrame 之间的分区，涉及更少的数据传输，因为每个输出分区具有比完整输入集更小的子集。

由于分区连接和广播连接更快，做一些工作来帮助 Dask 是值得的。例如，连接几个具有已知且对齐的分区/分区器的 DataFrame，以及一个未对齐的 DataFrame，将导致昂贵的哈希连接。相反，尝试对剩余的 DataFrame 设置索引和分区，或者先连接较便宜的 DataFrame，然后再执行昂贵的连接。

第四种技术 `stack_partitions` 与所有其他选项都不同，因为它不涉及任何数据移动。相反，生成的 DataFrame 分区列表是输入 DataFrame 上游分区的并集。Dask 对大多数基于行的组合使用 `stack_partitions`，除非所有输入 DataFrame 的分区都是已知的且不是有序排列的，并且你要求 Dask 使用 `interleave_partitions`。`stack_partitions` 技术仅在输入分区已知且有序排列时才能在其输出中提供已知分区。如果所有分区都是已知的但不是有序排列的，并且你设置了 `interleave_partitions`，Dask 将改用分区连接。虽然这种方法相对开销较小，但并非没有成本，并且可能导致分区数量过多，以至于你仍然需要重新分区。

## 缺失的功能

并非所有的多 DataFrame 操作都已实现，例如 `compare`，这引出了下一节关于 Dask DataFrame 限制的内容。

# 不可用的功能

Dask 的 DataFrame 实现了 pandas DataFrame API 的大部分，但不是全部。由于开发时间的原因，pandas API 的某些部分在 Dask 中未实现。其他部分未被使用，以避免暴露意外缓慢的 API。

有时 API 只是缺少一些小部分，因为 pandas 和 Dask 都在积极开发中。一个例子是 示例 2-8 中的 `split` 函数。在本地 pandas 中，除了执行 `split().explode()`，你本可以调用 `split(expand=true)`。如果你有兴趣，其中一些可能是你可以参与并为 [Dask 项目做出贡献](https://github.com/dask/dask/contribute) 的绝佳机会。

一些库的并行化效果不如其他库。在这些情况下，一种常见的方法是尝试过滤或聚合数据，使其足够小以便可以在本地表示，然后将本地库应用于数据。例如，对于绘图，通常会预先聚合计数或随机抽样，然后绘制结果。

虽然 pandas DataFrame API 的大部分功能都可以工作，但在切换到 Dask DataFrame 之前，确保你有良好的测试覆盖以捕获其不适用的情况非常重要。

# 性能较慢的情况

通常，使用 Dask DataFrame 会提高性能，但并非总是如此。一般来说，较小的数据集在本地 pandas 中性能更好。如前所述，任何涉及混洗的操作在分布式系统中通常比在本地系统中慢。迭代算法也可能产生大型操作图，与传统的贪婪评估相比，在 Dask 中评估速度较慢。

某些问题通常不适合数据并行计算。例如，写入具有单个锁的数据存储，如果有更多并行写入者，会增加锁争用，并可能使其比单线程写入更慢。在这些情况下，你有时可以重新分区数据或写入单个分区以避免锁争用。

# 处理递归算法

Dask 的惰性评估由其谱系图驱动，通常是有益的，允许它自动组合步骤。然而，当图变得太大时，Dask 可能难以管理它，这通常表现为驱动程序进程或笔记本运行缓慢，有时甚至出现内存不足异常。幸运的是，你可以通过写出你的 DataFrame 并重新读取来解决这个问题。通常，Parquet 是执行此操作的最佳格式，因为它空间效率高且自描述，因此不需要模式推断。

# 重新计算的数据

惰性评估的另一个挑战是如果你想多次重用一个元素。例如，如果你加载几个 DataFrame，然后计算一些不同的多条信息。你可以通过运行 `client.persist(collection)` 要求 Dask 将集合（包括 DataFrame、Series 等）保留在内存中。并非所有重新计算的数据都需要避免，例如，如果加载 DataFrame 足够快，那可能没问题。

> **警告**




与 Dask 中的其他函数一样，`persist()` 不会修改 DataFrame —— 如果你在其上调用函数，数据仍会被重新计算。这一点与 Apache Spark 有显著不同。

# 其他函数有何不同

出于性能考虑，Dask DataFrame 的某些部分行为与本地 DataFrame 略有不同：

`reset_index`

索引将在每个分区从零开始重新计数。

`kurtosis`

不过滤 NaN 值，使用 scipy 的默认设置。

`concat`

不会强制转换类别类型，而是将每个类别类型扩展为与其连接的所有类别的并集。

`sort_values`

Dask 仅支持单列排序。

连接多个 DataFrame

同时连接两个以上的 DataFrame 时，连接类型必须是 `outer` 或 `left` 之一。

我们认为，在将代码移植到使用 Dask DataFrame 时，使用这些函数中的任何一个都需要格外小心，因为它们可能导致难以追踪的正确性问题。

在将现有的 pandas 代码移植到 Dask 时，建议使用本地单机版本生成测试数据集，以便与结果进行比较，确保所有更改都是有意为之。

# 使用 Dask DataFrame 进行数据科学：综合应用

Dask DataFrame 已经证明是大数据应用中流行的框架，因此我们想强调一个常见的用例和注意事项。这里，我们使用一个经典的数据科学挑战数据集——纽约市黄色出租车，并介绍处理此数据集的数据工程师可能会考虑的问题。在后续涵盖 ML 工作负载的章节中，我们将使用许多 DataFrame 工具作为基础。

## 决定使用 Dask

如前所述，Dask 在数据并行任务中表现出色。特别适合的是可能已经以列式格式（如 Parquet）存在的数据集。我们还会评估数据存储位置，例如 S3 或其他远程存储选项。许多数据科学家和工程师可能拥有无法容纳在单台机器上的数据集，或者由于合规性约束无法本地存储。Dask 的设计非常适合这些用例。

我们的纽约市出租车数据符合所有这些条件：它们由 nyc.gov 以 parquet 格式存储在 S3 中，并且由于按日期分区，可以轻松地进行扩展和缩减。此外，我们评估数据已经是结构化的，因此可以使用 Dask DataFrame。由于 Dask DataFrame 和 pandas DataFrame 非常相似，我们也可以使用许多现有的 pandas 工作流程。我们可以采样其中一些，在较小的开发环境中进行探索性数据分析，然后使用相同的代码将其扩展到完整数据集。请注意，对于此示例，我们使用行组来指定分块行为。

##### 示例 4-16. Dask DataFrame 加载多个 parquet 文件

```
filename = './nyc_taxi/*.parquet'
df_x = dd.read_parquet(
    filename,
    split_row_groups = 2
)
```

## 使用 Dask 进行探索性数据分析

探索性数据分析（通常缩写为 EDA）通常是数据科学的第一步，即理解数据集并绘制其形态。这里，我们使用 Dask DataFrame 来介绍这一过程，以及由于 Pandas DataFrame 和 Dask DataFrame 之间的细微差异而产生的常见故障排除问题。

## 加载数据

首次将数据加载到开发环境中时，可能会遇到块大小问题或模式问题。虽然 Dask 会尝试推断两者，但有时无法做到。对于块大小问题，通常在对简单代码调用 `.compute()` 时出现，并看到某个工作进程达到内存上限。在这种情况下，需要一些手动工作来确定合适的块大小。对于模式问题，会在读取数据时显示为错误或警告，或者以更微妙的方式稍后出现，例如 float32 和 float64 不匹配。如果你已经知道模式，最好在读取时通过指定 dtypes 来强制执行。

在进一步探索数据集时，可能会遇到默认打印的数据格式不符合你的要求，例如科学计数法。对此的控制是通过 pandas 而非 Dask 本身。Dask 隐式调用 pandas，因此你需要使用 pandas 显式设置首选格式。

数据的汇总统计与 pandas 的 `.describe()` 类似，包括指定的百分位数或 `.quantile()`。如果运行多个此类操作，请记住将多个 compute 链接在一起，这将节省来回计算的时间。

##### 示例 4-17. Dask DataFrame describe 百分位数并美化格式

```
import pandas as pd
pd.set_option('display.float_format', lambda x: '%.5f' % x)
df.describe(percentiles = [.25, .5, .75]).compute()
```

## 绘制数据

绘制数据通常是了解数据集的重要一步。绘制大数据是一个棘手的问题。我们数据工程师通常通过首先处理较小的采样数据来解决这个问题。为此，Dask 可以与 matplotlib 和 seaborn 等 Python 绘图库一起工作，就像 Pandas 一样。Dask DataFrame 的优势在于，如果需要，我们现在可以绘制整个数据集。我们可以将绘图框架与 Dask 一起使用来绘制整个数据集。这里，Dask 在分布式工作进程上进行过滤和聚合，只收集并传递给客户端，由 matplotlib 等库进行渲染。

###### 提示

请注意，如果你习惯于 Numpy 逻辑，在绘图时需要考虑 Dask DataFrame 层。例如，Numpy 用户熟悉使用 `df[col].values` 语法来定义绘图变量。`.values` 在 Dask 中意味着不同的操作；我们应该传递 `df[col]`。

##### 示例 4-18. Dask DataFrame 绘制行程距离

```
import matplotlib.pyplot as plt
import seaborn as sns 
import numpy as np

get_ipython().run_line_magic('matplotlib', 'inline')
sns.set(style="white", palette="muted", color_codes=True)
f, axes = plt.subplots(1, 1, figsize=(11, 7), sharex=True)
sns.despine(left=True)
sns.distplot(np.log(df['trip_distance'].values+1), axlabel = 'Log(trip_distance)', label = 'log(trip_distance)', bins = 50, color="r")
plt.setp(axes, yticks=[])
plt.tight_layout()
plt.show()
```

## 检查数据

Pandas DataFrame 用户熟悉使用 `.loc()` 和 `.iloc()` 来检查特定行或列的数据。此逻辑适用于 Dask DataFrame，但 `.iloc()` 的行为有重要差异。

由于 Dask DataFrame 可能跨越多个 Pandas DataFrame，`.iloc()` —— 一种通过索引访问位置的方式 —— 在 Dask 中的工作方式并不完全相同，因为每个较小的 DataFrame 都有自己的 `iloc()` 值，而 Dask 不跟踪每个较小 DataFrame 的大小。这意味着，全局索引值对 Dask 来说很难确定，因为 Dask 必须迭代地遍历每个 DataFrame 才能到达某个索引。用户应该对其 DataFrame 上的 `.iloc()` 进行健全性检查，确保索引返回正确的值。

###### 提示

请注意，调用 `.reset_index()` 等方法可能会重置每个较小 DataFrame 中的索引，当用户调用 `.iloc()` 时可能返回多个值。

# 结论

在本章中，你学习了如何理解 Dask 中哪些操作可能比预期慢。你还掌握了许多处理 pandas DataFrame 和 Dask DataFrame 之间性能差异的技术。通过理解 Dask DataFrame 性能可能无法满足需求的情况，你也了解了哪些问题不适合使用 Dask。为了将所有内容整合起来，你还学习了 Dask DataFrame 的 IO 选项。接下来，你将学习更多关于 Dask 其他集合的知识，然后是如何超越集合。




在本章中，你已经了解了可能导致你的 Dask DataFrame 表现异常或比预期更慢的原因。对 Dask DataFrame 实现方式的这种理解，同样可以帮助你判断分布式 DataFrame 是否适合你的问题。你还看到了如何将超出单台机器处理能力的数据集加载到 Dask DataFrame 中，以及如何从中导出数据。

^(1) 关于分区的回顾，请参阅“分区/分块集合”。

^(2) 当前的采样代码并未严格遵循请求的字节数。

^(3) 你也可以使用元存储，我们稍后会讨论。

^(4) [FSSPEC 文档](https://filesystem-spec.readthedocs.io/en/latest/api.html#built-in-implementations)包含了配置每个后端的具体说明。

^(5) 这可能导致在执行聚合时出现内存不足异常。存储的线性增长要求（在常数因子内）整个数据必须能够放入单个进程中，这限制了 Dask 的有效性。

^(6) 精确分位数的替代算法依赖于更多的洗牌操作来减少空间开销。

^(7) 键偏斜可能使已知分区器无法实现这一点。

^(8) 严格递增且无重复值（例如，1,4,7 是单调递增的，但 1,4,4,7 不是）。

^(9) [易并行问题](https://en.wikipedia.org/wiki/Embarrassingly_parallel)是指分布式计算和通信开销较低的问题。

^(10) 类似于 SQL 的 UNION。

^(11) 当没有索引存在时，Dask 假设索引是对齐的。

# 第 5 章 Dask 的集合

到目前为止，你已经了解了 Dask 的构建基础，以及 Dask 如何利用这些构建模块来支持使用 DataFrame 进行数据科学工作。相对于 DataFrame，本章探讨了 Dask 的 bag 和 array 接口在哪些场景下更为合适，这一点常常被忽视。正如在“Hello Worlds”部分所提到的，Dask bag 实现了常见的函数式 API，而 Dask Array 实现了 numpy 数组的一个子集。

> **提示**
>
> 要理解集合，理解分区很重要。如果你跳过了“分区/分块集合”，现在是回头看看的好时机。

# Dask Array

Dask Array 实现了 numpy ndarray 接口的一个子集，使其非常适合将使用 numpy 的代码移植到 Dask 上运行。你在上一章对 DataFrame 的大部分理解同样适用于 Dask Array，你对 ndarray 的大部分理解也是如此。

## 常见用例

Dask Array 的一些常见用例包括：

*   大规模成像与天文数据

*   气象数据

*   多维数据

与 Dask DataFrame 和 pandas 类似，如果在较小规模的问题上你不会使用 nparray，那么 Dask Array 可能也不是正确的解决方案。

## 不使用 Dask Array 的场景

如果你的数据可以放入单台计算机的内存中，使用 Dask Array *不太可能*比 nparray 带来太多好处，尤其是与像 Numba 这样的本地加速器相比。Numba 非常适合向量化和并行化本地任务，无论是否使用 GPU。你可以将 Numba 与 Dask 一起使用，也可以单独使用，我们将在 Dask GPU 章节中探讨如何使用 Numba 与 Dask 一起进一步加速 Dask Array。

Dask Array 与其本地对应物一样，要求所有数据类型相同。这意味着它们不能用于半结构化或混合类型（例如字符串和整数）的数据。

## 加载/保存

与 Dask DataFrame 一样，加载和写入函数以 `to_` 或 `read_` 作为前缀。每种格式都有自己的配置，但通常第一个位置参数是要读取的数据的位置。该位置可以是文件的通配符路径（例如，“s3://test-bucket/magic/*”）、文件列表或常规文件位置。

Dask Array 支持读取以下格式：

*   zarr

*   npy 堆栈（仅限本地磁盘）

以及读写：

*   hdf5

*   zarr

*   tiledb

*   npy 堆栈（仅限本地磁盘）

此外，除了文件格式，你还可以在 Dask bag 和 DataFrame 之间转换 Dask Array（前提是类型兼容）。你可能已经注意到，Dask 支持读取数组的格式不如你想象的那么多，这可能是 bag 的一个绝佳用例（将在下一节介绍）。

## 缺失的功能

虽然 Dask Array 实现了大量 ndarray API，但这并非完整的集合。与 Dask DataFrame 一样，其中一些是有意为之的（例如，排序、大部分线性代数等），因为这些操作会很慢，而其他部分只是因为还没有人有时间实现它们。

## 特殊的 Dask 函数

由于 Dask Array 与分布式 DataFrame 一样具有分区特性，其性能表现有所不同，因此存在一些在 `numpy.linalg` 中找不到的独特的 Dask Array 函数：

`map_overlap`

你可以将其用于数据的任何窗口视图，就像在 Dask DataFrame 上使用 `map_overlap` 一样。

`map_blocks`

这类似于 Dask DataFrame 的 `map_partitions`，你可以用它来实现 Dask 尚未提供的易并行操作，包括 numpy 中新的逐元素函数。

`topk`

返回数组的前 k 个元素，而不是完全排序（后者代价要高得多）。^(1)

`compute_chunk_sizes`

Dask 需要知道块大小以支持索引，如果数组具有未知的块大小，你可以调用此函数。

# Dask Bag

为了继续与 Python 的内部数据结构进行类比，你可以将 bag 视为略有不同的列表或集合。你可以将 bag 视为列表，但没有顺序的概念（因此没有索引操作）。或者，如果你将 bag 视为集合，区别在于 bag 允许重复项。Dask 的 bag 对其包含的内容限制最少，同样具有最小的 API。事实上，“Hello Worlds” 中的 wordcount 示例涵盖了 bag API 的大部分核心内容。

> **提示**
>
> 对于来自 Apache Spark 的用户，Dask bag 与 Spark 的 RDDs 最为相似。

## 常见用例

当数据的结构未知或不一致时，bag 是一个绝佳的选择。一些常见用例如下：

*   将一堆 `dask.delayed` 调用组合在一起，例如用于加载“杂乱”或非结构化（或不支持）的数据

*   “清理”（或添加结构）非结构化数据（如 JSON）

*   在固定范围内并行化一组任务：例如，你想调用 API 100 次，但对细节不挑剔。

*   万能选择：如果它不适合任何其他集合类型，bag 就是你的朋友。

我们相信，你会发现 Dask bag 最常见的用例是加载“杂乱”数据或 Dask 没有内置支持的数据。

## 加载和保存 Dask Bag

Dask Bag 内置了用于文本文件的读取器 `read_text` 和用于 avro 文件的读取器 `read_avro`。类似地，你可以将 Dask bag 写入文本文件和 avro 文件，尽管结果必须是可序列化的。当 Dask 的内置数据读取工具不够用时，bag 通常会被使用，因此下一节将深入探讨如何超越这两种内置格式。

## 使用 Dask Bag 加载杂乱数据



通常，加载杂乱数据的目标是将其转换为结构化格式以便进一步处理，或者至少提取出你感兴趣的组件。虽然你的数据格式可能略有不同，但本节将探讨如何加载一些“杂乱”的 JSON 数据，然后提取相关字段。别担心，我们会指出不同格式或来源可能需要不同技术的地方。

对于杂乱的文本数据（这在 JSON 中很常见），你可以通过使用 bag 的`read_text`函数来节省一些时间。`read_text`函数默认按行分割记录；然而，许多格式无法按行处理。为了将每个完整文件作为一个完整记录获取，而不是分割开，你可以将`linedelimiter`参数设置为一个不存在的值。通常 REST API 会将结果作为子组件返回，因此在示例 5-1 中，我们加载[美国食品药品监督管理局（FDA）召回数据集](https://datadashboard.fda.gov/ora/cd/recalls.htm)并提取出我们关心的部分。FDA 召回数据集是嵌套数据集的一个绝佳“现实世界”示例，这类数据集在 JSON 数据中很常见，直接在 DataFrame 中处理可能很困难。

##### 示例 5-1. 预处理 JSON

```
def make_url(idx):
    page_size = 100
    start = idx * page_size
    return f"https://api.fda.gov/food/enforcement.json?limit={page_size}&skip={start}"
urls = list(map(make_url, range(0, 10)))
# 由于它们是多行 JSON，我们不能使用默认的\n 行分隔符
raw_json = bag.read_text(urls, linedelimiter="NODELIM")
def clean_records(raw_records):
    import json
    # 我们不需要 meta 字段，只需要 results 字段
    return json.loads(raw_records)["results"]
cleaned_records = raw_json.map(clean_records).flatten()
# 现在我们可以将其转换为 DataFrame
df = bag.Bag.to_dataframe(cleaned_records)
```

如果你需要从不支持的源（如自定义存储系统）或二进制格式（如协议缓冲区或灵活图像传输系统）加载数据，你将需要使用更底层的 API。对于仍然存储在 fsspec 支持的文件系统（如 S3）中的二进制文件，你可以尝试示例 5-2 中的模式。

##### 示例 5-2. 从 fsspec 支持的文件系统加载 PDF

```
def discover_files(path: str):
    (fs, fspath) = fsspec.core.url_to_fs(path)
    return (fs, fs.expand_path(fspath, recursive="true"))
def load_file(fs, file):
    """加载（并初步处理）数据。"""
    from PyPDF2 import PdfReader
    try:
        file_contents = fs.open(file)
        pdf = PdfReader(file_contents)
        return (file, pdf.pages[0].extract_text())
    except Exception as e:
        return (file, e)
def load_data(path: str):
    (fs, files) = discover_files(path)
    bag_filenames = bag.from_sequence(files)
    contents = bag_filenames.map(lambda f:load_file(fs, f))
    return contents
```

如果你没有使用 fsspec 支持的文件系统，你仍然可以如示例 5-3 所示加载数据。

##### 示例 5-3. 使用纯自定义函数加载数据

```
def special_load_function(x):
    ## 在此函数中执行你的特殊加载逻辑，例如读取数据库
    return ["Timbit", "Is", "Awesome"][0: x % 4]

partitions = bag.from_sequence(range(20), npartitions=5)
raw_data = partitions.map(special_load_function).flatten()
```

###### 注意

以这种方式加载数据要求每个文件都能放入一个 worker/executor 中。如果情况并非如此，事情会变得复杂得多。实现可分割的数据读取器超出了本书的范围，但你可以查看 Dask 的内部 IO 库（文本是最简单的）以获取一些灵感。

有时，对于嵌套的目录结构，创建文件列表可能需要很长时间。在这种情况下，也值得并行化文件列表的生成。有多种不同的技术可以并行化文件列表，但为了简单起见，我们在示例 5-4 中展示了并行递归列表。

##### 示例 5-4. 并行（递归）列出文件

```
def parallel_recursive_list(path: str, fs = None) -> List[str]:
    print(f"Listing {path}")
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    infos = fs.ls(path, detail=True)
    # 上面可能会抛出 PermissionError，但如果我们无法列出目录，那可能是错误的，所以让它冒泡上升
    files = []
    dirs = []
    for i in infos:
        if i["type"] == "directory":
            # 你可以通过使用 futures 来加速，这在“高级调度”中有所介绍
            dir_list = dask.delayed(parallel_recursive_list)(i["name"], fs=fs)
            dirs += dir_list
        else:
            files.append(i["name"])
    for sub_files in dask.compute(dirs):
        files.extend(sub_files)
    return files
```

###### 提示

你不必总是自己进行目录列表。值得检查是否存在元存储（如 hive 或 iceberg），它可以为你提供文件列表，而无需所有这些缓慢的 API 调用。

这种方法有一些缺点；即，所有文件名都返回到一个点，但这很少是问题。然而，即使你的文件列表太大而无法放入内存，你也需要尝试使用递归算法进行目录发现，然后使用迭代算法进行文件列表，将文件名保留在 bag 中。^(2) 代码变得有点复杂，如示例 5-5 所示，因此很少使用。

##### 示例 5-5. 并行列出文件而不收集到驱动程序

```
def parallel_list_directories_recursive(path: str, fs = None) -> List[str]:
    """
    递归查找所有子目录。
    """
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    # 理想情况下，我们可以在这里过滤目录，但 fsspec 目前缺乏此功能
    infos = fs.ls(path, detail=True)
    # 上面可能会抛出 PermissionError，但如果我们无法列出目录，那可能是错误的，所以让它冒泡上升
    dirs = []
    result = []
    for i in infos:
        if i["type"] == "directory":
            # 你可以通过使用 futures 来加速，这在“高级调度”中有所介绍
            result.append(i["name"])
            dir_list = dask.delayed(parallel_list_directories_recursive)(i["name"], fs=fs)
            dirs += dir_list
    for sub_dirs in dask.compute(dirs):
        result.extend(sub_dirs)
    return result

def list_files(path: str, fs = None) -> List[str]:
    """在给定深度列出文件，不递归。"""
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    # 理想情况下，我们可以在这里过滤目录，但 fsspec 目前缺乏此功能
    return map(lambda i: i["name"], filter(lambda i: i["type"] == "directory", fs.ls(path, detail=True)))

def parallel_list_large(path: str, npartitions = None, fs = None) -> bag:
    """
    查找所有文件（可能太大而无法放入头节点）。
    """
    directories = parallel_list_directories_recursive(path, fs = fs)
    dir_bag = dask.bag.from_sequence(directories, npartitions = npartitions)
    return dir_bag.map(lambda dir: list_files(dir, fs = fs)).flatten()
```

使用 fsspec 的完全迭代算法不会比简单列表更快，因为 fsspec 不支持查询“仅”目录。

### 局限性



Dask bags 不太适合大多数归约或洗牌操作，因为其核心 `reduction` 函数会将结果归约到单个分区，这要求所有数据必须能放入单台机器。你可以合理地使用纯常数空间的聚合操作，例如 `mean`、`min` 和 `max`。然而，大多数时候，当你发现自己试图聚合数据时，应考虑使用 `bag.Bag.to_dataframe` 将 bag 转换为 DataFrame。

# 结论

虽然 Dask DataFrames 使用最广泛，但 Dask arrays 和 bags 也有其用武之地。你可以使用 Dask arrays 来加速和并行化大型多维数组处理。Dask bags 允许你处理那些不适合放入 DataFrame 的数据，例如 PDF 文件或多维嵌套数据。这些集合得到的关注和积极开发远少于 Dask DataFrames，但可能在你的工作流中仍有一席之地。在下一章中，你将看到如何为你的 Dask 程序添加状态，包括对 Dask 集合的操作。

^(1) [`topk`](https://docs.dask.org/en/stable/generated/dask.array.topk.html) 提取每个分区的前 k 个元素，然后只需洗牌每个分区中的 k 个元素。

^(2) 迭代算法涉及使用类似 "while" 或 "for" 的结构，而不是递归调用同一函数。

## 第六章 高级任务调度：Futures 及其相关概念

到目前为止，在 Dask 中你主要看到的是惰性操作，即 Dask 在计算被“强制”执行之前不会进行实际工作。这种模式有许多好处，包括允许 Dask 的优化器在合适时合并步骤。然而，并非所有任务都适合惰性求值。一种不适合惰性求值的常见模式是“即发即忘”，即我们调用一个函数是为了其副作用^(1)，而不一定关心其输出。试图用惰性求值（例如 `dask.delayed`）来表达这一点会导致不必要的阻塞以强制计算。当惰性求值不是你需要的，你可以探索 Dask 的 futures。Futures 的用途远不止“即发即忘”，你还可以从中获取结果。本章将探讨 futures 的一些常见用例。

###### 注意

你可能已经从 Python 中熟悉了 futures。Dask 的 futures 是 Python `concurrent.futures` 库的扩展，允许你将其用作替代。类似于使用 Dask DataFrames 替代 Pandas DataFrames，行为可能略有不同（尽管这里的差异较小）。

Dask futures 是 Dask 分布式客户端库的一部分，因此你将通过 `from dask.distributed import Client` 导入它来开始使用。

###### 提示

尽管名称如此，你可以在本地使用 Dask 的分布式客户端。

## 重新审视惰性求值与即时求值

即时求值是编程中最常见的求值形式，包括在 Python 中。虽然大多数即时求值是阻塞的，即程序在结果完成之前不会执行下一条语句，但你仍然可以有异步/非阻塞的即时求值。Futures 是表示非阻塞即时计算的一种方式。

与惰性求值相比，非阻塞即时求值仍然存在一些潜在缺点。其中一些挑战包括：

*   无法合并相邻阶段（有时称为流水线化）

*   不必要的计算

    *   Dask 的优化器无法检测到重复的子图

    *   即使没有其他操作依赖于 future 的结果，它也可能被计算^(2)

*   当 futures 启动并阻塞在其他 futures 上时，可能出现过度阻塞

*   需要更仔细的内存管理

并非所有其他 Python 代码都是即时求值的。在 Python 3 中，一些内置函数使用惰性求值，例如 `map` 等运算符返回迭代器，仅在请求时才计算元素。

## Futures 的用例

通过谨慎应用 futures，许多常见用例可以变得更快：

与其他异步服务器（如 Tornado）集成

虽然我们通常认为大多数情况下 Dask 不是“热路径”的正确解决方案，但也有例外，例如动态计算的分析仪表板。

请求/响应模式

调用远程服务并（稍后）阻塞在其结果上。这可以包括查询数据库等服务、远程过程调用，甚至网站。

IO

输入/输出可能很慢，但你知道你希望它们尽快开始发生。

超时

有时你只关心在特定时间段内能获得的结果。例如，考虑一个提升的机器学习模型，你需要在特定时间范围内做出决策，快速收集所有可用模型的分数，然后跳过任何耗时过长的模型。

即发即忘

有时你可能不关心函数调用的结果，但你确实想确保它被调用。Futures 允许你确保计算发生，而无需阻塞在结果上。

Actors

我们将在上一章中介绍这些，调用 actors 的结果就是 futures。

## 启动 Futures

启动 dask futures 的语法与 dask delayed 略有不同。Dask futures 从 Dask 分布式客户端启动，使用 `submit` 启动单个 futures 或使用 `map` 启动多个 futures，如 示例 6-1 所示。

### 示例 6-1. 启动 futures

```python
from dask.distributed import Client
client = Client()

def slow(x):
    time.sleep(3*x)
    return 3*x

slow_future = client.submit(slow, 1)
slow_futures = client.map(slow, range(1, 5))
```

与 Dask delayed 不同，一旦 future 被启动，Dask 就开始计算值。

###### 注意

虽然这个 `map` 与 Dask bags 上的 `map` 有些相似，但每个项目都会产生一个单独的任务，而 bags 能够将任务分组到分区中以减少开销（尽管它们是惰性求值的）。

## Future 生命周期

除了即时计算之外，Futures 的生命周期与 `dask.delayed` 不同。使用 `dask.delayed` 时，中间计算会自动清理，然而 Dask futures 的结果会一直存储，直到 future 被显式取消或其在 Python 中的引用被垃圾回收。如果你不再需要 future 的值，你可以通过调用 `.cancel` 来取消它并释放任何存储空间或使用的内核。Future 生命周期在 示例 6-2 中进行了说明。

### 示例 6-2. Future 生命周期

```python
myfuture = client.submit(slow, 5) # 开始运行
myfuture = None # future 可能被垃圾回收，然后停止，因为没有其他引用

myfuture = client.submit(slow, 5) # 开始运行
del myfuture # future 可能被垃圾回收，然后停止，因为没有其他引用

myfuture = client.submit(slow, 5) # 开始运行
myfuture.cancel() # Future 停止运行，任何其他引用都指向已取消的 future
```

取消 future 的行为与删除或依赖垃圾回收不同。如果存在对 future 的其他引用，那么删除或将单个引用设置为 None 不会取消 future。这意味着结果将保留在 Dask 中。另一方面，取消 future 的缺点是，如果你判断错误且 future 的值被需要，这将导致错误。

###### 警告

在 Jupyter notebook 中使用 Dask 时，notebook 可能会“保留”任何先前单元格的结果，因此即使 future 未命名，它也会保留在 Dask 中。感兴趣的读者可以参考 [Discourse 上的讨论](https://dask.discourse.group/t/why-is-distributed-leading-memory-from-unused-futures/959?u=mvashishtha) 了解更多背景。

## 即发即忘



有时你不再需要一个 future，但你也不希望它被取消。这种模式被称为“发射后不管”。这对于写入数据、更新数据库或其他“副作用”等操作最为有用。如果对某个 future 的所有引用都丢失了，垃圾回收可能会导致它被取消。为了解决这个问题，Dask 提供了恰如其分命名的 `fire_and_forget` 方法，它允许你利用这种模式，如 示例 6-3 所示，而无需保留引用。

##### 示例 6-3\. 发射后不管

```
from dask.distributed import fire_and_forget

def do_some_io(data):
    """
    Do some io we don't need to block on :)
    """
    import requests
    return requests.get('https://httpbin.org/get', params=data)

def business_logic():
    # Make a future, but we don't really care about it's result, just that it happens
    future = client.submit(do_some_io, {"timbit": "awesome"})
    fire_and_forget(future)

business_logic()
```

# 获取结果

更常见的是，最终你会想知道 future 计算出了什么（或者它是否遇到了错误）。对于那些不仅仅是副作用的 future，你最终会想要获取 future 的返回值（或错误）。Future 有一个阻塞方法 `result`，如 示例 6-4 所示，它会返回 future 中计算的值，或者抛出 future 中的异常。

##### 示例 6-4\. 获取结果

```
future = client.submit(do_some_io, {"timbit": "awesome"})
future.result()
```

你可以将其扩展到多个 future，如 示例 6-5 所示，但有更快的方法可以做到这一点。

##### 示例 6-5\. 获取结果列表

```
for f in futures:
    time.sleep(2) # Business numbers logic
    print(f.result())
```

如果你有多个 future，比如你是用 `map` 创建的，你可以在它们可用时获取结果（示例 6-6）。如果你可以乱序处理结果，这可以大大提高你的处理时间。

##### 示例 6-6\. 在结果可用时获取结果列表

```
from dask.distributed import as_completed

for f in as_completed(futures):
    time.sleep(2) # Business numbers logic
    print(f.result())
```

在前面的示例中，通过在 future 完成时处理它们，你可以让主线程在每个元素可用时执行其“业务逻辑”（类似于聚合的合并步骤）。如果 future 在不同时间完成，这可以带来巨大的速度提升。

如果你有截止时间，比如为广告投放^(3) 评分模型或对股票市场做些花哨操作，你可能不想等待所有的 future。相反，`wait` 函数允许你在超时的情况下获取结果，如 示例 6-7 所示。

##### 示例 6-7\. 获取第一个 future（在时间限制内）

```
from dask.distributed import wait
from dask.distributed.client import FIRST_COMPLETED

# Will throw an exception if no future completes in time
# If it does not throw the result has two lists:
# The done list may return between one and all futures.
# The not_done list may contain zero or more futures.
finished = wait(futures, 1, return_when=FIRST_COMPLETED)

# Process the returned futures
for f in finished.done:
    print(f.result())

# Cancel the futures we don't need
for f in finished.not_done:
    f.cancel()
```

这个时间限制可以应用于整个集合，也可以一次一个。如果你希望所有 future 在给定时间内完成，那么你需要做更多工作，如 示例 6-8 所示。

##### 示例 6-8\. 获取在时间限制内完成的任何 future

```
max_wait = 10
start = time.time()

while len(futures) > 0 and time.time() - start < max_wait:
    try:
        finished = wait(futures, 1, return_when=FIRST_COMPLETED)
        for f in finished.done:
            print(f.result())
        futures = finished.not_done
    except TimeoutError:
        True # No future finished in this cycle

# Cancel any remaining futures
for f in futures:  
    f.cancel()
```

现在你可以从 future 中获取结果，你可以比较 Dask delayed 与 Dask futures 的执行时间，如 示例 6-9 所示。

##### 示例 6-9\. futures 如何更快的快速示例

```
slow_future = client.submit(slow, 1)
slow_delayed = dask.delayed(slow)(1)
# Pretend we do some other work here
time.sleep(1)
future_time = timeit.timeit(lambda: slow_future.result(), number=1)
delayed_time = timeit.timeit(lambda: dask.compute(slow_delayed), number=1)
print(f"So as you can see by the future time {future_time} v.s. {delayed_time} the future starts running right away.")
```

在这个（尽管是人为构造的）示例中，你可以看到通过尽快开始工作，future 在你获取结果时已经完成，而 `dask.delayed` 只有在你获取结果时才开始。

# 嵌套 Futures

与 `dask.delayed` 一样，你也可以从 future 内部启动 future。语法有点不同，因为你需要获取 `client` 对象的实例，该对象不可序列化，所以 `dask.distributed` 有一个特殊函数 `get_client` 用于在分布式函数内部获取客户端。一旦你有了客户端，你就可以像平常一样启动 future，如 示例 6-10 所示。

##### 示例 6-10\. 启动嵌套 future

```
from dask.distributed import get_client

def nested(x):
    client = get_client() # The client is serializable so we use get_client
    futures = client.map(slow, range(0, x))
    r = 0
    for f in as_completed(futures):
        r = r + f.result()
    return r

f = client.submit(nested, 3)
f.result()
```

但请注意，由于 Dask 使用集中式调度器，客户端正在与该集中式调度器通信以确定将 future 放置在何处。

# 用于调度的分布式数据结构

Dask 还有一系列数据结构来简化任务协调。这些数据结构包括队列、锁/信号量、事件以及发布/订阅主题。这些分布式数据结构旨在表现得类似于其本地对应物，但重要的是要记住，Dask 的分布式特性增加了协调和远程过程调用的开销。

例如，Dask 的分布式变量称为 `Variable`，它实现了 `get`、`set` 和 `delete`。`get` 函数接受一个 `timeout`，这应该提醒你这些操作本质上是分布式的，因此比更新本地变量慢。与多线程全局变量一样，当不同的 worker 更新同一个本地变量时，可能会发生竞态条件。

###### 提示

你可以在构造 Dask 的分布式数据结构时为其命名，即使两个资源是分开构造的，同名的资源也会被解析为同一个对象。

# 结论

虽然 Dask 的主要构建块是 `dask.delayed`，但它不是唯一的选择。你可以通过使用 Dask 的 futures 来控制更多的执行流程。Future 非常适合 I/O、模型推理和对截止时间敏感的应用程序。作为这种额外控制的交换，你需要负责管理你的 future 及其产生的数据的生命周期，这是使用 `dask.delayed` 时不需要的。Dask 还有许多分布式数据结构，包括队列、变量和锁。虽然这些分布式数据结构比其本地对应物更昂贵，但它们也为你提供了另一层灵活性来控制任务调度。

^(1) 例如将文件写入磁盘或更新数据库记录。




^(2) 不过，如果对它的唯一引用被垃圾回收了，它可能就不会了。

^(3) 我们相信这是 Dask 有更多增长空间的领域之一，如果你确实想为时间关键型事件实现一个微服务，你可能需要考虑将 Dask 与 Ray 等其他系统结合使用。

# 第 7 章. 使用 Dask Actors 添加可变状态

Dask 专注于扩展分析用例，但你也可以用它来扩展许多其他类型的问题。到目前为止，你在 Dask 中使用的大多数工具都是函数式的。函数式编程意味着之前的调用不会影响未来的调用。无状态函数在像 Dask 这样的分布式系统中很常见，因为它们可以在失败时安全地多次重新执行。在训练过程中更新模型权重是数据科学中常见的状态示例。在分布式系统中处理状态的最常见方式之一是使用 Actor 模型。本章将介绍通用的 Actor 模型以及 Dask 的具体实现。

Dask Futures 提供了不可变的分布式状态，其中值存储在工作节点上。然而，这对于你想要更新状态的情况（例如更改银行账户余额中的值，如 示例 7-1 所示，或在训练期间更新机器学习模型权重）效果不佳。

###### 提示

Dask Actors 有许多限制，我们相信在许多情况下，正确的做法是将可变状态保持在 Dask *之外*（例如在数据库中）。

当然，你不必使用分布式可变状态。在某些情况下，你可能选择不使用分布式状态，而是将其全部放在你的“主”程序中。这可能会迅速导致负责你“主”程序的节点出现瓶颈。其他选项包括将你的状态存储在 Dask 之外，例如在数据库中，这也有其自身的权衡。虽然本章重点介绍如何使用 Actor 模型，但我们最后会讨论何时不使用 Dask actors 以及处理状态的替代方案，这同样重要。

###### 提示

Dask 还有分布式可变对象，在 “用于调度的分布式数据结构” 中有介绍。

# 什么是 Actor 模型？

在 Actor 模型中，Actor 执行以下操作：

*   存储数据

*   接收并响应消息，包括来自其他 Actor 和外部的消息

*   传递消息

*   创建新的 Actor

Actor 模型是一种在并行和分布式系统中处理状态的技术，它避免了锁。虽然适当的锁可以确保只有一段代码修改给定的值，但它可能非常昂贵且难以正确实现。锁的一个常见问题是死锁——这是指资源以错误的顺序获取/释放，导致程序可能永远阻塞。锁的缓慢和困难在分布式系统中只会增加。^(1) Actor 模型于 1973 年提出，此后已在大多数编程语言中实现，^(2) 一些流行的现代实现包括 Scala 中的 Akka 和 .NET 语言。

从概念上讲，将 Actor 视为在每个 Actor 内部存储状态，并且每个 Actor 是唯一允许读取或更新状态的东西，这会很有帮助。每当代码的另一部分想要访问或修改状态时，它必须请求 Actor 来执行此操作。

从概念上讲，这与面向对象编程中的类非常相似。然而，与通用类不同，Actor 一次处理一个请求，以确保 Actor 的状态一致性。为了提高吞吐量，人们通常会创建一个 Actor 池（假设他们可以分片或复制 Actor 的状态）。我们将在下一节中介绍一个示例。

Actor 模型非常适合许多分布式系统场景。以下是 Actor 模型可能具有优势的一些典型用例：

*   你需要处理难以在调用之间同步的大型分布式状态。

    *   机器学习模型权重

    *   计数器

    *   等等。

*   你希望使用不需要外部组件大量交互的单线程对象。这对于尚未完全理解的遗留代码特别有用。^(3)

现在你已经了解了 Actor 模型的概况，是时候学习 Dask 如何实现它及其权衡了。

# Dask Actors

Dask Actors 是 Actor 的一种实现，Dask 与其他系统之间的一些属性有所不同。与 Dask 的其他部分不同，Dask Actors 不具备故障恢复能力。如果运行 Actor 的节点或进程失败，Actor 内部的数据将丢失，Dask 无法从中恢复。

## 你的第一个 Actor（一个银行账户）

在 Dask 中创建一个 Actor 相对简单。首先，你创建一个普通的 Python 类，其中包含你将调用的函数。这些函数负责接收和响应 Actor 模型中的“消息”。一旦你有了类，你就将其 `submit` 给 Dask，并附带标志 `actor=True`，Dask 会返回一个表示 Actor 引用的 future。当你获取这个 future 的 `result` 时，Dask 会创建并返回一个“代理”对象，该对象将任何函数调用作为消息传递给 Actor。

###### 注意

请注意，这实际上是一个面向对象的银行账户实现，只是我们没有任何锁，因为我们始终只有一个线程在更改值。

让我们看看如何为银行账户实现一个常见的示例 Actor。在 示例 7-1 中，我们定义了三个方法：`balance`、`deposit` 和 `withdrawal`，这些将是你与 Actor 交互的方式。定义好 Actor 后，我们请求 Dask 调度该 Actor，以便我们可以调用它。

### 示例 7-1. 创建一个银行账户 Actor

```
class BankAccount:
    """ A bank account actor (similar to counter but with + and -)"""

    # 42 is a good start
    def __init__(self, balance=42.0):
        self._balance = balance

    def deposit(self, amount):
        if amount < 0:
            raise Exception("Can not deposit negative amount")
        self._balance += amount
        return self._balance

    def withdrawl(self, amount):
        if amount > self._balance:
            raise Exception("Please deposit more money first.")
        self._balance -= amount
        return self._balance

    def balance(self):
        return self._balance

account_future = client.submit(BankAccount, actor=True)  # Create a BankAccount on a worker
account = account_future.result()
```

当你在生成的代理对象上调用方法时（参见 示例 7-2），Dask 会分派一个远程过程调用并立即返回一个特殊的 `ActorFuture`。这允许你以非阻塞的方式使用 Actor。与通用的 `@dask.delayed` 调用不同，这些调用都被路由到同一个进程，即 Dask 调度 Actor 的那个进程。

### 示例 7-2. 使用银行账户 Actor

```
# Non-blocking
balance_future = account.balance()
# Blocks
balance = balance_future.result()
try:
    f = account.withdrawl(100)
    f.result() # throws an exception
except Exception as e:
    print(e)
```

`ActorFuture` *不可序列化*，因此如果你需要传输调用 Actor 的结果，你需要阻塞并获取其值，如 示例 7-3 所示。

### 示例 7-3. ActorFutures 不可序列化




```
def inc(x):
    import time
    time.sleep(x)
    f = counter.add(x)
    # 注意：actor（本例中为 `counter`）是可序列化的，但从中获取的 future 不是
    # 这很可能是因为 future 包含了到 actor 的网络连接，因此需要在此处获取其具体值。
    # 如果不需要该值，你可以避免阻塞，它仍会执行。
    return f.result()
```

虽然为每个银行账户分配一个 actor 能很好地避免瓶颈（因为每个账户的交易队列可能不会太长），但由于存在非零的 actor 开销，这种方式效率略低。一种解决方案是扩展我们的银行账户 actor，通过使用键和哈希映射来支持多个账户，但如果所有账户都在一个 actor 内，这可能导致扩展性问题。

## 扩展 Dask Actors

本章前面描述的 actor 模型通常假设 actor 是轻量级的，即它们只包含单一状态，且不需要扩展/并行化。在 Dask 及类似系统（包括 Akka）中，actor 常用于更粗粒度的实现，并且可能需要扩展。^(4)

与 `dask.delayed` 类似，你可以通过创建多个 actor 来水平扩展（跨进程/机器），或者通过分配更多资源来垂直扩展。水平扩展 actor 并不像简单地添加更多机器或 worker 那样简单，Dask 无法将单个 actor 拆分到多个进程中。

要水平扩展 actor，你需要自行拆分状态，以便多个 actor 可以处理它。一种常用的技术是 *actor 池*（参见 图 7-1），这些池可以具有静态映射（例如，用户 → actor），或者在 actor 共享数据库的情况下，可以使用轮询或其他非确定性负载均衡。

![spwd 0701](img/spwd_0701.png)

###### 图 7-1\. AU：添加说明

我们将银行账户示例扩展为一个“银行”，其中一个 actor 可能负责多个账户（但不是银行中的所有账户）。然后，我们可以使用带有哈希的 actor 池将请求路由到正确的“分行”或 actor，如 示例 7-4 所示。

### 示例 7-4\. 银行的哈希 actor 池示例

```
class SketchyBank:
    """ 一个不靠谱的银行（在一个 actor 中处理多个账户）。"""

    # 42 是个不错的开始
    def __init__(self, accounts = {} ):
        self._accounts = accounts

    def create_account(self, key):
        if key in self._accounts:
            raise Exception(f"{key} is already an account.")
        self._accounts[key] = 0.0

    def deposit(self, key, amount):
        if amount < 0:
            raise Exception("Can not deposit negative amount")
        if key not in self._accounts:
            raise Exception(f"Could not find account {key}")
        self._accounts[key] += amount
        return self._accounts[key]

    def withdrawl(self, key, amount):
        if key not in self._accounts:
            raise Exception(f"Could not find account {key}")
        if amount > self._accounts[key]:
            raise Exception("Please deposit more money first.")
        self._accounts[key] -= amount
        return self._accounts[key]

    def balance(self, key):
        if key not in self._accounts:
            raise Exception(f"Could not find account {key}")
        return self._accounts[key]

class HashActorPool:
    """一个基本的确定性 actor 池。"""

    def __init__(self, actorClass, num):
        self._num = num
        # 创建指定数量的 actor
        self._actors = list(
            map(lambda x: client.submit(SketchyBank, actor=True).result(),
                range(0, num)))

    def actor_for_key(self, key):
        return self._actors[ hash(key) % self._num ]

holdens_questionable_bank = HashActorPool(SketchyBank, 10)
holdens_questionable_bank.actor_for_key("timbit").create_account("timbit")
holdens_questionable_bank.actor_for_key("timbit").deposit("timbit", 42.0).result()
```

### 局限性

如前所述，Dask Actors 无法抵御机器或进程故障。这是 Dask 的一个设计决策，并非所有 actor 系统都如此。许多（但非全部）actor 系统提供了不同的选项，用于在故障期间持久化和恢复 actor。例如，Ray 具有可恢复 actor 的概念（在工作流中自动管理或手动管理）。

###### 警告

对 `dask.delayed` 函数的调用在失败时可能会重试，如果它们调用了 actor 上的函数，那么这些函数调用将会被重复执行。如果你不能让函数重放，那么你需要确保它只从其他 actor 内部调用。

Dask 的 Actor 模型不如 Ray 的 actor 模型功能全面，就像 Ray 的 DataFrame 不如 Dask 的功能全面一样。你可能希望考虑在 Ray 上运行 Dask，以兼得两者之长。虽然 Holden 有偏见，但她建议如果你对 Ray 感兴趣，可以查看她的另一本书《Scaling Python with Ray》。

# 何时使用 Dask Actors

行业中的一个常见问题是，没有意识到我们酷炫的新工具并不适合当前任务。正如俗话所说，“手里拿着锤子，看什么都像钉子。”*如果你不修改状态，你可能不需要 actor，应该坚持使用任务。* 你需要记住，还有其他处理状态的选项，如下表所示：

表 7-1\. 管理可变状态的技术比较

|  | 本地状态（例如，驱动程序） | Dask actors | 外部分布式状态（例如，Zookeeper 或 Ray，或 AKKA） |
| --- | --- | --- | --- |
| **可扩展** | 否，所有状态必须适合单台机器 | 每个 actor 内的状态必须适合一台机器，但 actor 是分布式的。 | 是^(a) |
| **弹性** | 半弹性，但不会增加弹性成本（例如，驱动程序丢失已经是灾难性的） | 否，任何包含 actor 的 worker 丢失都会成为灾难。 | 是，整个集群丢失也可以恢复 |
| **性能开销** | 到驱动程序的 RPC | 与 `dask.delayed` 相同 | 到外部系统的 RPC + 外部系统开销 |
| **代码复杂度** | 低 | 中 | 高（需要学习和集成新库），需要额外逻辑避免重复执行 |
| **部署复杂度** | 低 | 低 | 高（需要维护新系统） |
| ^(a) Ray actor 仍然要求 actor 内的状态必须适合单台机器。Ray 有额外的工具来“分片”或创建 actor “池”。 |

与生活中的大多数事情一样，选择正确的技术是针对你试图解决的问题的一种权衡。我们相信，在许多情况下，两种本地（例如，驱动程序）状态之一，或者将 Ray Actors 与 Dask 结合使用以利用其分析能力，可以处理大多数需要可变状态的情况。

# 结论

在本章中，你学习了 actor 模型如何工作的基础知识，以及 Dask 如何实现它。你还学习了在分布式系统中处理状态的一些替代方案，以及如何在它们之间进行选择。Dask actors 是 Dask 中相对较新的部分，不具备与 delayed 函数相同的弹性特性。包含 actor 的 worker 失败无法恢复。许多其他 actor 系统提供了一些从故障中恢复的能力，如果你发现自己严重依赖 actor，你可能希望探索替代方案。

^(1) 参阅 [ZooKeeper 文档](https://zookeeper.apache.org/doc/r3.7.0/zookeeperOver.html#zkPerfRW) 以了解 ZooKeeper 的分布式性能。




^(2) Actor 模型在 1985 年被扩展用于并发计算；参见 Gul Abdulnabi Agha 所著的["Actors: A Model of Concurrent Computation in Distributed Systems"](https://dspace.mit.edu/handle/1721.1/6952)。

^(3) 想象一下 COBOL，作者离职了，文档也丢失了，但当你试图关闭它时，会计部门真的会跑过来。

^(4) 一个*粗粒度*的 actor 意味着单个 actor 可能包含多个状态片段，而不是细粒度的，即每个状态片段都表示为一个单独的 actor。这类似于[粗粒度锁](https://www.martinfowler.com/eaaCatalog/coarseGrainedLock.html)的概念。

# 第 8 章 如何评估 Dask 的组件和库

用不可靠的组件构建可靠的系统是困难的，尽管并非不可能。^(1) Dask 是一个主要由社区驱动的开源项目，其组件以不同的速度演进。并非 Dask 的所有部分都同样成熟；即使是我们本书中涵盖的组件，其支持和开发程度也各不相同。虽然 Dask 的核心部分得到了良好的维护和测试，但有些部分缺乏同等水平的维护。

理解你正在考虑使用的组件的状态至关重要。如果你需要使用 Dask 中维护或开发较少的部分，[防御性编程](https://en.wikipedia.org/wiki/Defensive_programming#:~:text=Defensive%20programming%20is%20a%20form,of%20software%20under%20unforeseen%20circumstances.)，包括彻底的代码测试，将变得更加关键。在 Dask 生态系统中不太成熟的部分工作，也可能是一个令人兴奋的机会，可以更深入地参与并贡献修复或文档。

###### 注意

这并不是说闭源软件没有同样的挑战（例如，未经测试的组件），但我们在使用开源软件时，处于一个更好的位置来评估和做出明智的选择。

当然，并非我们所有的项目都需要可维护，但正如俗话所说，“没有什么比临时修复更永久的了。”如果某个项目确实是一次性使用的，你可能可以跳过这里的大部分分析，直接尝试这些库，看看它们是否适合你。

Dask 正处于快速发展中，任何关于哪些组件已准备好投入生产的静态表格，在阅读时可能已经过时了。因此，本章的目的不是分享我们对 Dask 哪些组件目前开发良好的看法，而是为你提供评估你可能正在考虑的库的工具。在本章中，我们将你可以具体衡量的指标与更模糊的定性指标区分开来。也许有些反直觉，但我们认为“更模糊的”定性指标是评估组件和项目的更好框架。

在此过程中，我们将研究一些项目以及如何衡量它们，但请记住，这些具体的观察结果在你阅读时可能已经过时，你应该使用这里提供的工具进行自己的评估。

###### 提示

虽然我们在本章中专注于 Dask 生态系统，但你可以将这些技术中的大部分应用于整个软件工具的选择过程。

# 项目评估的定性考量

我们首先关注定性工具，因为我们相信这些工具最适合确定一个项目是否适合你的项目。

## 项目优先级

有些项目优先考虑基准测试或性能数据；其他项目可能优先考虑正确性和清晰度，而另一些项目可能优先考虑完整性。项目的 README 或主页通常能很好地反映其优先级。在 Apache Spark 创建初期，其主页专注于性能基准测试，而现在它展示的是一个更倾向于完整性的工具生态系统。Dask Kubernetes 的 Github README 展示了一系列指示代码状态的徽章，没有太多其他内容，显示出强烈的开发者导向。

虽然关于是否专注于基准测试有很多争论，但正确性几乎永远不应被牺牲。^(2) 这并不意味着库永远不会出错；而是说，项目应该认真对待正确性问题的报告，并将其优先级置于其他问题之上。一个判断项目是否重视正确性的好方法是查看关于正确性的问题报告，并观察核心开发者的响应方式。

许多 Dask 生态系统项目使用 GitHub 内置的问题跟踪器，但如果你没有看到任何活动，请查看 README 和开发者指南，看看项目是否使用了不同的问题跟踪器。例如，许多 ASF 项目使用 JIRA。了解人们如何响应问题，可以让你很好地了解他们认为哪些问题重要。你不需要查看所有问题，但 10 个左右的小样本通常就能给你一个很好的了解（查看已开启但未修复的，以及已关闭且已修复的）。

## 社区（以及，无论好坏，公司和大学）

正如 ASF 的一句非官方格言所说：“社区高于代码。”^(3) [Apache Way 网站](https://theapacheway.com/community-over-code/)将其描述为“最成功的长期项目重视广泛协作的社区，而非代码本身的细节。”这句格言与我们的经验相符，技术改进更容易从其他项目复制，但社区则更难转移。衡量社区具有挑战性，很容易只看开发者或用户的数量，但我们认为超越这一点至关重要。

找到与特定项目相关的社区可能很棘手。花时间查看问题跟踪器、源代码、论坛（如 Discourse）和邮件列表。例如，Dask 的[Discourse 小组](https://dask.discourse.group/)非常活跃。有些项目使用 IRC、Slack 或 Discord 作为其“互动”交流方式——在我们看来，其中一些最好的项目会努力使这些对话出现在搜索索引中。有时社区的部分成员可能存在于外部社交媒体网站上，这对社区标准构成了一系列独特的挑战。

开源软件项目有多种类型的社区。用户社区是使用该软件构建东西的人。开发者社区是致力于改进库的群体。有些项目在这两个社区之间有很大的交集，但通常用户社区比开发者社区大得多。我们倾向于评估开发者社区，但确保两者都健康很重要。没有足够开发者的软件项目进展会很慢，而没有用户的项目通常除了开发者之外，其他人很难使用。

在许多情况下，一个拥有足够多混蛋（或一个混蛋领导）的大型社区，可能比一个由友善的人组成的小社区更不令人愉快。如果你不享受你的工作，你就不太可能高效。可悲的是，判断某人是否是混蛋或一个社区中是否有混蛋是一个复杂的问题。如果人们在邮件列表或问题跟踪器中普遍粗鲁，这可能表明该社区对新成员不够友好。^(4)

###### 注意

一些项目，包括 Holden 的一个项目，曾尝试使用[情感分析结合随机抽样](https://www.youtube.com/watch?v=TXYXsa7NpG8)来量化其中一些指标，但这是一个耗时的过程，在大多数情况下你可能可以跳过。




即使是最友善的人，贡献者所属的机构也可能产生影响。例如，如果主要贡献者都是同一研究实验室的研究生或同一家公司的员工，软件被弃用的风险就会增加。这并不是说单公司甚至单人开源项目不好，^(5) 但你应该调整预期以匹配现实。

> **注意**
>
> 如果你担心某个项目不符合你当前的成熟度要求，并且你有预算，这可能是支持关键开源项目的绝佳机会。联系维护者，了解他们的需求，有时，这就像为新硬件开具支票或聘请他们为你的公司提供培训一样简单。

除了社区中的人是否友善之外，如果其他人使用该项目的方式与你计划使用的方式相似，这可能是一个积极的信号。例如，如果你是第一个将 `Dask` DataFrame 应用于新领域的人，虽然 `Dask` DataFrame 本身非常成熟，但与同一应用领域的其他人已经在使用 `Dask` 的情况相比，你更有可能发现缺失的组件。

## Dask 特定的最佳实践

当涉及到 `Dask` 库时，有许多 `Dask` 特定的最佳实践值得关注。通常，库不应该在客户端节点上执行太多工作，而应尽可能将工作委托给工作节点。有时文档会略过哪些部分在哪里执行，根据我们的经验，最快的判断方法是简单地运行示例代码，查看哪些任务被调度到工作节点上。同样，库应该尽可能只返回最小的数据量。这些最佳实践与编写自己的 `Dask` 代码时略有不同，因为你可以预先知道数据大小，并确定何时本地计算是最佳路径。

## 最新的依赖项

如果一个项目将依赖项固定在特定版本，重要的是固定版本不要与你想使用的其他包冲突，更重要的是，不要有固定的不安全依赖项。什么构成“最新”是一个见仁见智的问题，如果你是那种喜欢使用最新版本所有东西的开发者，你可能会对（主要）提供最低但不最高版本的库感到最满意。然而，这可能会产生误导，特别是在 Python 生态系统中，许多库不使用[语义化版本控制](https://semver.org/)——包括 `Dask`，它[使用 CalVer](https://docs.dask.org/en/stable/changelog.html)——仅仅因为一个项目没有排除新版本并不意味着它实际上能与之兼容。

> **注意**
>
> 有些人会称之为定量，但在以 CalVer 为重点的生态系统中，我们认为这更像是定性。

在考虑将新库添加到现有环境时，一个好的检查方法是尝试在你计划使用的同一虚拟环境（或等效配置的环境）中运行新库的测试套件。

## 文档

虽然不是每个工具都需要一本书，尽管我们确实希望你觉得书有用，但很少有库是真正“不言自明”的。对于简单的库，几个示例或编写良好的测试可以作为正式文档的替代品。完整的文档是项目整体成熟度的一个好迹象。并非所有文档都是平等的，正如俗话所说，文档通常在完成时（甚至之前）就已经过时了。在深入使用新库之前，一个好的练习是打开文档并尝试运行示例。如果入门示例无法运行（并且你无法弄清楚如何修复它们），你可能会面临一段艰难的旅程。

## 开放贡献（代码及其他）

如果你发现这个库很有前途，但尚未完全成熟，能够将你的改进贡献回库是很重要的。这对社区有好处，而且自私地说，如果你不能将你的改进“上游化”，升级到新版本将更具挑战性。^(6) 许多项目现在都有“贡献指南”，可以让你了解他们喜欢的工作方式，但没有什么比真正的测试贡献更好的了。开始参与一个项目的绝佳方式是以新人的视角修复其文档，特别是上一节提到的入门示例。在快速发展的项目中，文档经常变得不同步，如果你发现很难让你的文档更改被接受，这是一个强烈的信号，表明以后贡献更复杂的改进将有多困难。

需要注意的是问题报告的体验如何。由于几乎没有软件完全没有错误，你可能会遇到问题。无论你是否有精力或技能修复该错误，分享你的经验都至关重要，以便问题能够得到修复。分享错误可以帮助下一个遇到同样挑战的人感到不孤单，即使问题尚未解决。

> **注意**
>
> 注意你尝试报告问题的体验。大多数拥有活跃社区的大型项目都会提供一些指导，帮助你提交问题并确保它不是重复之前的问题。如果缺乏这一点，这可能会更具挑战性（或者社区更小）。

如果你没有时间进行自己的测试贡献，你总是可以查看项目的拉取请求（或等效项），看看响应是积极的还是敌对的。

## 可扩展性

并非所有对库的更改都必须能够上游化。如果库结构合理，你可以在不更改底层代码的情况下添加额外的功能。例如，`Dask` 如此强大的部分原因在于其可扩展性。例如，添加用户定义的函数和聚合使得 `Dask` 可以被许多人使用。

# 开源项目评估的定量指标

作为软件开发人员和数据科学家，我们经常尝试使用定量指标来做出决策。软件（无论是开源还是闭源）的定量指标是一个活跃的研究领域，因此我们无法涵盖所有定量指标。所有开源项目定量指标的一个巨大挑战是，特别是当涉及金钱时，指标可能会受到影响。相反，我们建议关注定性因素，虽然更难衡量，但也更难被操纵。

这里我们介绍一些人们通常尝试使用的常见指标，还有许多其他框架用于评估开源项目的使用，包括 [OSSM](https://www.timreview.ca/article/145)、[OpenSSF 安全指标](https://metrics.openssf.org/) 和[更多](https://scholar.google.com/scholar?hl=en&as_sdt=0%2C23&q=evaluating+open+source&btnG=)。其中一些框架表面上产生自动化分数（如 OpenSSF），但根据我们的经验，不仅收集的指标可以被操纵，而且经常被错误收集。^(7)

## 发布历史

频繁发布可以是库健康的一个好迹象。如果一个项目长时间没有发布，你更有可能遇到与其他库的冲突。对于构建在 `Dask` 等工具之上的库，一种方法是查看在最新版本的 `Dask` 之上发布其库的新版本需要多少个月（或天）。一些库不进行传统发布，而是建议直接从源代码仓库安装。这通常表明项目处于开发阶段的早期，并且作为依赖项可能更具挑战性。^(8)



发布历史是最容易被操纵的指标之一，因为它只需要开发者进行一次发布。某些开发风格会在每次成功提交后自动创建发布，在我们看来，这是一种反模式，^(9) 因为你通常希望在正式发布前进行额外的人工测试或检查。

## 提交频率（和数量）

人们考虑的另一个流行指标是提交频率或数量。这个指标并不合适，因为频率和数量会因编码风格而有很大差异，而这些风格与软件质量没有关联。例如，倾向于压缩提交的开发者可能提交数量较少，而主要使用变基的开发者则会有更高的提交数量。

另一方面，近期完全没有提交可能是一个项目已被“放弃”的迹象，如果你决定使用它，最终将不得不维护一个分支。

## 库使用情况

检查人们是否在使用某个包的最简单指标之一是查看安装量。你可以在 [pypistats](https://pypistats.org/)（参见 图 8-1）或 [Google 的 BigQuery](https://cloud.google.com/blog/topics/developers-practitioners/analyzing-python-package-downloads-bigquery) 上查看 PyPi 包安装统计数据，对于 conda 安装，可以使用 [condastats 库](https://www.anaconda.com/blog/get-python-package-download-statistics-with-condastats)。

![spwd 0801](img/spwd_0801.png)

###### 图 8-1\. 来自 PyPi Stats 的 Dask Kubernetes 安装统计数据

不幸的是，安装计数是一个噪声很大的指标，因为 PyPi 下载可能来自 CI 流水线，甚至来自某人启动了一个安装了该库但从未使用的新集群。这个指标不仅无意中带有噪声，而且相同的技术也可以被用来人为地增加数字。

我们不倾向于严重依赖包安装数量，而是喜欢看看能否找到人们使用这些库的示例——例如，在 GitHub 或 [SourceGraph](https://sourcegraph.com/search?_ga=2.173011680.253080747.1666049881-235947563.1666049881) 上搜索导入。例如，我们可以通过在 SourceGraph 上搜索 [`(file:requirements.txt OR file:setup.py) cudf AND dask`](https://oreil.ly/gQWZY) 和 [`(file:requirements.txt OR file:setup.py) streamz AND dask`](https://oreil.ly/tYIJu) 来尝试获取使用 streamz 或 cuDF 与 Dask 的大致人数，结果分别为 72 和 33。这只捕捉到了一小部分，但当我们将其与对 dask 的相同查询（结果为 500+）进行比较时，表明 streamz 在 dask 生态系统中的使用率低于 cudf。

寻找人们使用库的示例有其局限性，尤其是在数据处理方面。由于数据和机器学习流水线并不经常开源，对于用于这些目的的库，找到示例可能更难。

另一个可以查看的使用情况代理指标是问题或邮件列表帖子的频率。如果项目托管在 GitHub 之类的地方，星标也可以是衡量使用情况的一种有趣方式——但由于人们现在可以像购买 Instagram 点赞一样购买 GitHub 星标（如 图 8-2 所示）——不要过分看重这个指标。^(10)

![spwd 0802](img/spwd_0802.png)

###### 图 8-2\. 有人出售 GitHub 星标的示例

即使抛开人们购买星标不谈，什么构成一个值得“加星”的项目也因人而异。有些项目虽然不购买星标，但会在演讲中要求个人为他们的项目“加星”，这可能会迅速夸大这个指标。^(11)

## 代码和最佳实践

软件测试对许多软件工程师来说是第二天性，但有时项目是在没有测试的情况下仓促创建的。如果一个项目没有测试，或者测试大部分都不通过，那么就很难对项目的行为方式有信心。即使在最专业的项目中，有时在测试方面也会偷工减料，为项目添加更多测试可以是确保其继续按你需要的方式运行的好方法。一个好问题是测试是否覆盖了对你重要的部分。如果项目确实有相关的测试，下一个自然的问题是它们是否被使用。如果运行测试太困难，人性往往会占上风，测试可能就不会运行。所以一个好的步骤是看看你是否能在项目中运行测试。

###### 注意

测试覆盖率数字可能特别有信息量，但不幸的是，对于建立在 Dask 等系统之上的项目，^(12) 获取准确的测试覆盖率信息是一个挑战。相反，这里通常需要一种更定性的方法。在非分布式系统中，测试覆盖率可以是一个优秀的自动计算的定量指标。

我们相信大多数优秀的库都会有某种形式的持续集成（CI）或自动化测试，包括对提议的更改（或当创建拉取请求时）。你可以通过查看拉取请求选项卡来检查 GitHub 项目是否有持续集成。CI 对于整体减少错误非常有帮助，尤其是回归错误。^(13) 历史上，CI 的使用在某种程度上是项目偏好的问题，但随着免费工具（包括 GitHub actions）的创建，许多多人软件项目现在都有某种形式的 CI。这是一种常见的软件工程实践，我们认为对于依赖的库来说是必不可少的。

静态类型通常被认为是编程最佳实践，但也有一些反对者。虽然关于数据流水线内部静态类型的争论很复杂，但我们认为在库级别有*一些*类型是人们应该期望的。

# 结论

在 Dask 上构建数据（或其他）应用程序时，你可能需要生态系统中的许多不同工具。生态系统以不同的速度发展，其中一些部分需要你投入更多精力才能有效使用。选择正确的工具，进而选择正确的人，是项目成功的关键，根据我们的经验，也是工作是否愉快的关键。重要的是要记住，这些决定并非一成不变，但更换库往往在你使用它的时间越长后变得越困难。在本章中，你已经学习了如何评估生态系统中不同组件的项目成熟度。你可以用此来决定何时使用库与自己编写所需功能。

^(1) 尽管在许多方面这正是分布式系统的全部意义所在，从 Hadoop Map/Reduce 到 Dask，容错性（因为计算机不可靠）是我们工作的重要组成部分。

^(2) 牺牲正确性意味着产生不正确的结果。一个“正确性”问题的例子是 Dask-On-Ray 中的 `set_index` 导致行消失；这花了大约一个月才修复，在我们看来，考虑到[重现它的挑战](https://github.com/ray-project/ray/issues/20108)，这是相当合理的。有时正确性修复，如安全修复，可能导致处理速度变慢，例如 MongoDB 的默认设置非常快但可能丢失数据。

^(3) 我们不确定这句话的确切出处；它出现在 ASF 主任的立场声明以及 Apache Way 文档中。

^(4) Linux 内核是一个[更具挑战性的社区](https://www.zdnet.com/article/linux-developer-who-took-on-linus-torvalds-over-abuse-quits-toxic-kernel-community/)的经典例子。

^(5) 一个小型社区开发非常流行和成功项目的例子是 homebrew。



^(6) 无法回馈上游开源项目的变更，意味着每次升级时你都需要重新应用这些变更。虽然像`git`这样的现代工具在操作上简化了一些，但这仍可能是一个耗时的过程。

^(7) 例如，OpenSSF 报告称 Apache Spark 的发布未签名，但实际上所有发布都是签名的。像`log4j`这样高度关键的项目被错误地评为低关键性分数，这说明了这些指标的一些局限性。

^(8) 在这些情况下，最好选择一个标签或提交来安装，这样你就不会遇到版本不匹配的问题。

^(9) 快照工件是可以的。

^(10) 有一些工具可以帮助你更深入地挖掘星标数据，包括[`ghrr`](https://github.com/schosterbarak/ghrr)，但我们仍然认为最好不要在星标上花费太多时间或权重。

^(11) 例如，我们可能会要求你为我们的[示例仓库](https://github.com/scalingpythonml/scalingpythonml)加星，通过这样做，我们（希望）增加了*的数量，而实际上并不需要提高我们的质量。

^(12) 这是因为大多数检查代码覆盖率的 Python 工具都假设只有一个 Python 虚拟机需要连接并查看代码的哪些部分被执行。然而，在分布式系统中，情况不再如此，许多这些自动化工具无法工作。

^(13) 某些在旧版本中正常工作的功能在新版本中停止工作。

# 第 9 章 迁移现有分析工程

许多用户已经拥有当前部署的分析工作，他们希望将其迁移到 Dask。本章将讨论用户进行切换时的考虑因素、挑战和经验。本章探讨的主要迁移路径是将现有的大数据工程从另一个分布式框架（如 Spark）迁移到 Dask。

# 为什么选择 Dask？

以下是一些考虑是否应该从现有的 Pandas 或分布式库（如 Pyspark）实现的任务迁移到 Dask 的原因：

- **Python 和 PyData 技术栈**：开发者更喜欢使用 Python 原生技术栈，代码风格可以保持一致的 Python 风格。
- **更丰富的 Dask API 机器学习集成**：Futures、delayed 和机器学习集成需要开发者维护的胶水代码更少，并且 Dask 提供的更灵活的任务图管理带来了性能改进。
- **细粒度任务管理**：Dask 的任务图在运行时实时生成和维护，用户可以同步访问任务字典。
- **调试开销**：一些开发团队更喜欢 Python 中的调试体验，而不是混合 python 和 java/scala 的堆栈跟踪。
- **开发开销**：Dask 中的开发步骤可以轻松地在开发者的笔记本电脑上本地完成，而不需要连接到强大的云机器进行实验。
- **管理用户体验**：Dask 的可视化工具往往更美观直观，任务图使用原生 graphviz 渲染。

重要的是要记住，Dask 的这些好处伴随着一些重要的权衡，我们接下来将讨论。

# Dask 的局限性

Dask 仍处于起步阶段，使用 Python 数据技术栈执行大规模提取、转换、加载操作还相当新。Dask 存在一些局限性，这主要源于 PyData 技术栈传统上并未用于执行大规模数据工作负载。在撰写本文时，系统存在一些限制。然而，开发者正在解决这些问题，许多缺陷将被填补。你应该考虑的一些细粒度因素如下：

- **Parquet 规模限制**：如果 parquet 数据超过 10TB 规模，在`fastparquet`和`pyarrow`层面会出现问题，导致 Dask 变慢，元数据管理开销不堪重负。
- **包含变更（如追加和更新）的 10TB 规模及以上的 Parquet 文件 ETL 工作负载会遇到一致性问题。**
- **弱数据湖集成**：PyData 技术栈传统上在大数据领域参与较少，数据湖管理（如 Apache Iceberg）的集成缺失。
- **高级查询优化**：Spark 用户会熟悉 Catalyst 优化器，它通过下推谓词来优化执行器上的物理工作。目前 Dask 缺少这个优化层。Spark 早期也没有编写 Catalyst 引擎，目前正在为 Dask 构建这方面的工作。

对于像 Dask 这样快速发展的项目，任何局限性列表在你阅读时可能已经过时，因此如果其中任何一项是迁移的障碍，请务必查看 Dask 的状态跟踪器。

# 迁移路线图

虽然没有工程工作是线性进行的，但心中有一个路线图总是一个好主意。我们列出了一个迁移步骤示例，作为团队在规划迁移时可能需要考虑的非详尽列表：

- 我们希望在什么样的机器和容器化框架上部署 Dask，它们的优缺点是什么？
- 我们是否有测试来确保迁移的正确性并实现我们期望的目标？
- Dask 能够摄取什么类型的数据，规模如何，这与其他平台有何不同？
- Dask 的计算框架是什么，我们如何以 Dask 和 Pythonic 的方式思考来完成任务？
- 我们将如何监控和故障排除？

我们将首先查看集群类型，这与部署框架相关，因为它通常是需要与其他团队或组织协作的问题之一。

## 集群类型

如果你正在考虑迁移分析工程任务，你可能有一个由组织为你配置的系统。Dask 在许多常用的部署和开发环境中都受到支持，其中一些允许在扩展、依赖管理和异构工作节点类型支持方面提供更大的灵活性。我们已经在学术环境、商用云和直接在虚拟机/容器上使用过 Dask；我们在附录 A 中详细介绍了优缺点以及一些常用且受支持的环境。

根据集群的不同，你的工作节点可能比其他类型更临时，当它们再次启动时，其 IP 地址可能不是静态的。你应该确保为你的集群设置部署了工作节点-调度器服务发现方法。它可以简单到一个它们读取的共享文件，或者一个更具弹性的代理。如果没有给出额外参数，Dask 工作节点将使用`DASK_SCHEDULER_ADDRESS`环境变量进行连接。

### 示例 9-1. 使用 Dask-Yarn 和 skein 在 Yarn 上部署 Dask

```python
from dask_yarn import YarnCluster
from dask.distributed import Client

# Create a cluster where each worker has two cores and eight GiB of memory
cluster = YarnCluster(
    environment='your_environment.tar.gz',
    worker_vcores=2,
    worker_memory="4GiB")

# Scale out to num_workers such workers
cluster.scale(num_workers)

# Connect to the cluster
client = Client(cluster)
```

对于使用作业队列系统（如 PBS、Slurm、MOAB、SGE、LSF 和 HTCondor）的高性能计算部署，你应该使用`dask-jobqueue`，如示例 9-2 所示。

### 示例 9-2. 使用作业队列在 Slurm 上部署 Dask



```
from dask_jobqueue import SLURMCluster
from dask.distributed import Client

cluster = SLURMCluster(
    queue='regular',
    account="slurm_caccount",
    cores=24,
    memory="500 GB"
)
cluster.scale(jobs=SLURM_JOB_COUNT)  # 向 SLURM 请求 N 个作业

client = Client(cluster)

cluster.adapt(minimum_jobs=10, maximum_jobs=100)  # 在 10 到 100 个作业之间自动伸缩
cluster.adapt(maximum_memory="10 TB")  # 或使用核心/内存限制
```

### 数据源

您很可能已经由组织管理员设置好了共享文件系统。企业用户可能已经习惯于使用健壮的分布式数据源，例如运行在 HDFS 或 S3 等对象存储上的数据源，Dask 可以无缝地与之协作。Dask 也能很好地集成网络文件系统和对象存储（参见示例 9-3）。

我们发现一个出奇有用的用例是直接连接到 NFS 或 FTP 等网络存储。当处理一个庞大且笨重的学术数据集（例如由另一个组织直接托管的神经影像数据集）时，我们可以直接连接到源文件系统。以这种方式使用 Dask 时，您应该测试并考虑网络超时设置。同时请注意，截至本文撰写时，Dask 尚无连接器支持 Iceberg 等数据湖。

### 示例 9-3\. 使用 Minio 读写对象存储

```
import s3fs
import pyarrow as pa
import pyarrow.parquet as pq

minio_storage_options = {
    "key": MINIO_KEY,
    "secret": MINIO_SECRET,
    "client_kwargs": {
        "endpoint_url": "http://ENDPOINT_URL",
        "region_name": 'us-east-1'
    },
    "config_kwargs": {"s3": {"signature_version": 's3v4'}},
}

df.to_parquet(f's3://s3_destination/{filename}',
              compression="gzip",
              storage_options=minio_storage_options,
              engine = "fastparquet")

df = dd.read_parquet(
    f's3://s3_source/', 
    storage_options=minio_storage_options, 
    engine="pyarrow"
)
```

## 开发：注意事项

将现有逻辑迁移到 Dask 是一个相当直观的过程。如果您来自 R、pandas 和 Spark 等库，以下是一些注意事项，以及 Dask 可能存在的差异，特别是在分布式环境下的读取、访问、修改和执行方面，以及与其他 Python 库的结合使用。关于每种结构的详细讨论，请务必参考之前介绍每种 Dask 数据结构的章节。

### DataFrame 性能

如果您有一个已经在其他平台上运行的任务，您很可能已经在使用列式存储格式（如 parquet），并在运行时读取。从 parquet 到 Python 数据类型的映射本质上是不精确的。在运行时读取任何数据时，检查数据类型是一个好习惯，对于 DataFrame 也同样适用。如果类型推断失败，一列数据将默认为 Object 类型。一旦您检查并确定类型推断不精确，指定数据类型可以显著加快任务速度。此外，始终对字符串、浮点数、日期时间和数组进行合理性检查是一个好习惯。如果出现类型错误，记住上游数据源及其数据类型是一个好的开始。例如，如果 parquet 文件是由 protobuf 生成的，根据所使用的编码和解码引擎，该技术栈中会引入空值检查、浮点数、双精度数、混合精度类型等方面的差异。

从云存储读取大文件到 DataFrame 时，在 DataFrame 读取阶段提前选择列可能会很有用。来自 Spark 等其他平台的用户会熟悉谓词下推，即使您没有完全指定所需的列，它也会进行优化，只读取计算所需的列。Dask 目前还不提供这种优化。

在 DataFrame 转换的早期阶段，在复杂查询之前设置智能索引，可以加快速度。请注意，Dask 尚不支持多级索引。对于来自其他平台的多级索引 DataFrame，一个常见的解决方法是将其映射为一个连接的单列。例如，当从非 Dask 列式数据集（如具有两个列作为索引的 Pandas `pd.MultiIndex`，假设为`col1`和`col2`）迁移时，一个简单的解决方法是在 Dask DataFrame 中引入一个新列`col1_col2`。

在转换阶段，调用`.compute()`会将一个大型分布式 Dask DataFrame 合并为一个应该能放入内存的分区。如果放不下，您可能会遇到问题。另一方面，如果您已经将 100GB 的输入数据过滤到 10GB（假设您的内存是 15GB），那么在过滤操作后通过调用`.compute()`来降低并行度可能是个好主意。您可以通过调用`df.memory_usage(deep=True).sum()`来检查 DataFrame 的内存使用情况，以确定这是否是正确的做法。如果在过滤操作后您有一个复杂且昂贵的混洗操作，例如与一个新的更大数据集进行`.join()`，这样做会特别有用。

###### 提示

Dask DataFrame 不像 Pandas DataFrame 用户可能熟悉的那样支持值的可变性。由于无法在内存中修改特定值，更改值的唯一方法是对整个 DataFrame 的整列进行映射操作。如果必须经常进行内存中的值更改，最好使用外部数据库。

## 将 SQL 移植到 Dask

Dask 本身不提供 SQL 引擎，但它确实提供了从 SQL 数据库读取的原生选项。您可以使用许多不同的库与现有的 SQL 数据库进行交互，并将 Dask DataFrame 视为 SQL 表，直接运行 SQL 查询（示例 9-4）。有些库甚至允许您使用类似于 Google BigQuery ML 的 SQL ML 语法来构建和提供机器学习模型服务。在第 13 章中，我们将展示使用 Dask 原生的`read_sql()`函数，以及使用 dask-sql 运行 SQL ML。

### 示例 9-4\. 从 Postgres 数据库读取

```
df = dd.read_sql_table('accounts', 'sqlite:///path/to/your.db',
                 npartitions=10, index_col='id') 
```

Fugue-sql 为 Pydata 技术栈（包括 Dask）提供了 SQL 兼容性。该项目尚处于起步阶段，但前景看好。Fugue-sql 的主要优势在于代码可以在 Pandas、Dask 和 Spark 之间移植，提供了更多的互操作性。Fugue 可以使用 DaskExecutionEngine 运行其 SQL 查询，或者您可以在已经使用的 Dask DataFrame 上运行 fugue 查询。或者，您也可以在笔记本中对 Dask DataFrame 运行快速的 SQL 查询。示例 9-5 展示了在笔记本中使用 fugue 的示例。Fugue 的缺点是它需要 ANTLR 库，而 ANTLR 需要 Java 运行时。

### 示例 9-5\. 使用 Fugue SQL 在 Dask DataFrame 上运行 SQL

```
from fugue_notebook import setup
setup (is_lab=True)
ur = 'https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2018-01.parquet'
df = dd.read_parquet(url)

%%fsql dask
tempdf = SELECT VendorID, AVG (total_amount) AS average_fare FROM df GROUP BY VendorID

SELECT *
FROM tempdf
ORDER BY average fare DESC
LIMIT 5
PRINT
```

|  | VendorID | average_fare |

| --- | --- | --- |

| **0** | 1 | 15.127384 |

| **1** | 2 | 15.775723 |

```
schema: VendorID:long, average_fare:double
```

另一种方法是使用 Dask-SQL 库。这个包使用 Apache Calcite 提供 SQL 解析前端，用于查询 Dask DataFrame。使用该库，您可以将大多数基于 SQL 的操作传递给 dask_sql 上下文，它将被处理。该引擎处理标准 SQL 输入，如`SELECT`、`CREATE TABLE`，也处理机器学习模型创建，使用`CREATE MODEL`语法。

# 部署监控



与许多其他分布式库一样，Dask 提供了日志功能，您可以配置 Dask 日志发送到存储系统。具体方法会因部署环境以及是否涉及 Jupyter 而异。

Dask 客户端公开了 `get_worker_logs()` 和 `get_scheduler_logs()` 方法，如果需要，可以在运行时访问。此外，与其他分布式系统日志记录类似，您可以按主题记录事件，从而轻松按事件类型进行访问。

示例 9-6 是一个关于向客户端添加自定义日志事件的简单示例。

### 示例 9-6\. 按主题记录日志的基本示例

```
from dask.distributed import Client

client = Client()
client.log_event(topic = "custom_events", msg = "hello world")
client.get_events("custom_events")
```

示例 9-7 基于前一个示例，但将执行上下文切换到分布式集群设置，以处理可能更复杂的自定义结构化事件。Dask 客户端监听并累积这些事件，我们可以检查它们。我们从一个 Dask DataFrame 开始，然后运行一些计算密集型任务。此示例使用 softmax 函数，这是许多机器学习用例中的常见计算。一个常见的机器学习困境是，为了准确性，是使用更复杂的激活函数或损失函数而牺牲性能（从而运行更少的训练轮次但获得更稳定的梯度），还是反之。为了弄清楚这一点，我们插入一段代码来记录自定义结构化事件，以计时该特定函数的计算开销。

### 示例 9-7\. 在工作节点上进行结构化日志记录

```
from dask.distributed import Client, LocalCluster

client = Client(cluster)  # Connect to distributed cluster and override default

d = {'x': [3.0, 1.0, 0.2], 'y': [2.0, 0.5, 0.1], 'z': [1.0, 0.2, 0.4]}
scores_df = dd.from_pandas(pd.DataFrame(data=d), npartitions=1)

def compute_softmax(partition, axis = 0):
    """ computes the softmax of the logits
    :param logits: the vector to compute the softmax over
    :param axis: the axis we are summing over
    :return: the softmax of the vector
    """
    if partition.empty:
        return
    import timeit
    x = partition[['x', 'y', 'z']].values.tolist()
    start = timeit.default_timer()
    axis = 0
    e = np.exp(x - np.max(x))
    ret = e / np.sum(e, axis=axis)
    stop = timeit.default_timer()
    # partition.log_event("softmax", {"start": start, "x": x, "stop": stop})
    dask.distributed.get_worker().log_event("softmax", {"start": start, "input": x, "stop": stop})
    return ret

scores_df.apply(compute_softmax, axis=1, meta=object).compute()
client.get_events("softmax")
```

# 总结

在本章中，您回顾了在迁移现有分析工程工作时可能需要考虑的一些重大问题和考量。您还了解了 Dask 与 Spark、R 和 Pandas 相比的一些功能差异。有些功能 Dask 尚未实现，有些功能 Dask 实现得更健壮，还有一些则是将计算从单机迁移到分布式集群时固有的转换差异。由于大规模数据工程往往在许多库中使用相似的术语和名称，因此很容易忽略那些可能导致更大性能或正确性问题的细微差别。记住这些差异将有助于您开始 Dask 的探索之旅。

# 第 10 章\. Dask 与 GPU 及其他特殊资源

有时，解决扩展问题的答案不是投入更多的计算机，而是投入不同类型的资源。一个例子可能是，一万只猴子试图重现莎士比亚的作品， versus 一个莎士比亚。^(1) 尽管性能各异，但一些基准测试显示，使用 GPU 比使用 CPU 可以[将模型训练时间缩短高达 85%](https://datamadness.github.io/TensorFlow2-CPU-vs-GPU#:~:text=While%20setting%20up%20the%20GPU,required%20training%20time%20by%2085%25)。延续其模块化传统，Dask 的 GPU 逻辑存在于其周围的库和生态系统中。这些库可以在一组 GPU 工作节点上运行，也可以在单个主机的不同 GPU 上并行化工作。

我们在计算机上做的大部分工作都是在“中央处理单元”（CPU）上完成的。图形处理单元（GPU）最初是为显示视频而创建的，但涉及执行大量向量化浮点（例如非整数）运算。通过向量化运算，相同的操作可以并行应用于大量数据，类似于 `map`。张量处理单元（TPU）与 GPU 类似，只是不用于图形处理。

就我们的目的而言，在 Dask 中，我们可以将 GPU 和 TPU 视为专门用于卸载大型向量化计算，但还存在许多其他类型的加速器。虽然本章大部分内容集中在 GPU 上，但相同的一般技术（尽管使用不同的库）通常也适用于其他加速器。其他类型的专业资源包括 NVMe 驱动器、更快（或更大）的 RAM、TCP/IP 卸载、JBOD 扩展端口以及 Intel 的 Optane 内存。特殊资源/加速器可以改善从网络延迟到将大文件写入磁盘等所有方面的性能。所有这些资源的共同点是，Dask 本身并不理解这些资源，需要您向 Dask 调度器提供这些信息并加以利用。

本章将探讨 Python 加速分析的现状，以及如何将这些工具与 Dask 结合使用。在本章中，您将了解哪些问题适合 GPU 加速，了解其他类型的加速器，以及如何将其应用于您的问题。

###### 警告

能够访问 GPU 的云账户和机器尤其受到互联网上不那么友善的人士的关注，因为相对容易挖掘加密货币。对于那些习惯于仅处理公共数据和宽松安全控制的人来说，请借此机会审查您的安全流程，并将运行时访问权限限制在仅需要的人。否则，请准备好面对一张非常大的云账单。

# 透明与非透明加速器

加速器主要分为两类：透明（无需代码或更改）和非透明优化器。加速器是否透明在很大程度上取决于我们下方技术栈中的某人是否使其对我们透明。

TCP/IP 卸载在用户空间级别通常是透明的，这意味着操作系统会为我们处理它。NVMe 驱动器通常也是透明的，通常与旋转磁盘外观相同，只是速度更快。让 Dask 了解透明优化器仍然很重要，例如，磁盘密集型工作负载应调度在具有更快磁盘的机器上。

非透明加速器包括 GPU、Optane、QAT 等。使用这些需要更改我们的代码才能利用它们。有时这可能像换用不同的库一样简单，但并非总是如此。许多非透明加速器需要复制我们的数据或特殊格式才能进行操作。这意味着，如果一个操作相对较快，切换到优化器可能会使其变慢。

# 了解 GPU 或 TPU 是否能提供帮助

并非每个问题都适合 GPU 加速。GPU 特别擅长同时对大量数据点执行相同的计算。如果一个问题非常适合向量化计算，那么 GPU 可能非常适合它。

一些受益于 GPU 加速的常见问题包括：

*   机器学习

*   线性代数

*   物理模拟

*   图形（这并不奇怪）



GPU 并不适合分支密集型的非向量化工作流，或者数据复制成本与计算成本相当甚至更高的工作流。

# 让 Dask 感知资源

如果你已经确定你的问题非常适合使用专用资源，下一步就是[让调度器知道哪些机器和进程拥有该资源](https://distributed.dask.org/en/latest/resources.html)。你可以通过在启动工作进程时添加环境变量或命令行标志来实现（例如 `--resources "GPU=2"` 或 `DASK_DISTRIBUTED__WORKER__RESOURCES__GPU=2`）。

对于 NVIDIA 用户，`dask-cuda` 包可以为每个 GPU 启动一个工作进程，并将 GPU 和线程绑定在一起以提高性能。例如，在我们拥有 GPU 资源的 Kubernetes 集群上，我们配置工作进程使用 `dask-cuda-worker` 启动器，如 示例 10-1 所示。

### 示例 10-1\. 在 Dask Kubernetes 模板中使用 `dask-cuda-worker` 包

```
worker_template = make_pod_spec(image='holdenk/dask:latest',
                         memory_limit='8G', memory_request='8G',
                         cpu_limit=1, cpu_request=1)
worker_template.spec.containers[0].resources.limits["gpu"] = 1
worker_template.spec.containers[0].resources.requests["gpu"] = 1
worker_template.spec.containers[0].args[0] = "dask-cuda-worker --resources 'GPU=1'"
worker_template.spec.containers[0].env.append("NVIDIA_VISIBLE_DEVICES=ALL")
# Or append --resources "GPU=2"
```

这里我们仍然添加了 `--resources` 标志，以便在混合环境中我们可以只选择 GPU 工作进程。

如果你使用 Dask 在单台计算机的多个 GPU 上调度工作，例如使用 CUDA 的 Dask 本地模式，同样的 `dask-cuda` 包提供了一个 `LocalCUDACluster`。与 `dask-cuda-worker` 一样，你仍然需要手动添加资源标签，如 示例 10-2 所示，但它会启动正确的工作进程并将它们绑定到线程。

### 示例 10-2\. 带资源标签的本地 `CUDACluster`

```
from dask_cuda import LocalCUDACluster
from dask.distributed import Client
#NOTE: The resources= flag is important, by default the LocalCUDACluster *does not* label any resources which can make
# porting your code to a cluster where some workers have GPUs and some not painful.
cluster = LocalCUDACluster(resources={"GPU": 1})
client = Client(cluster)
```

###### 注意

对于同构集群，避免标记这些资源可能看起来很诱人，但除非你总是有 1:1 的工作进程/线程与加速器的映射（或者加速器可以被所有工作进程同时使用），否则标记这些资源仍然是有益的。这对于不可共享（或难以共享）的资源（如 GPU/TPU）很重要，因为 Dask 可能会调度两个任务试图访问同一个 GPU。但对于可共享的资源，如 NVMe 驱动器或 TCP/IP 卸载，如果它存在于集群中的每个节点上并且始终可用，你可能可以跳过它。

重要的是要注意，Dask 不管理自定义资源（包括 GPU）。如果另一个进程未经 Dask 请求就使用了所有 GPU 核心，则对此没有保护。在某些方面，这让人想起早期的计算，那时我们有“协作式”多任务处理，我们依赖于邻居行为良好。

###### 警告

Dask 依赖于行为良好的 Python 代码，这些代码不会使用它未请求的资源，并在完成后释放资源。这最常发生在内存泄漏（包括加速和非加速）中，通常与 CUDA 等在 Python 之外分配内存的专用库有关。这些库通常有特殊的步骤，你需要在完成任务后调用，以便为其他任务释放资源。

# 安装库

现在 Dask 已经感知到集群上的特殊资源，是时候确保你的代码能够利用它们了。通常（但并非总是），这些加速器需要安装某种特殊的库，这可能涉及较长的编译时间。如果可能，从 conda 安装加速库并在工作进程中预安装（在容器或主机上）可以帮助最小化这种开销。

对于 Kubernetes（或其他 Docker 容器用户），你可以通过创建一个预装了加速库的自定义容器来实现，如 示例 10-3 所示。

### 示例 10-3\. 预安装 `cudf`

```
# Use the Dask base image, for arm64 though we have to use custom built
# FROM ghcr.io/dask/dask
FROM holdenk/dask:latest

# arm64 channel
RUN conda config --add channels rpi
# numba and conda-forge channels
RUN conda config --add channels numba
RUN conda config --add channels conda-forge
# some CUDA specific stuff
RUN conda config --add channels rapidsai
# Accelerator libraries often involve a lot of native code so it's
# faster to install with conda.
RUN conda install numba -y
# GPU support (NV)
RUN conda install cudatoolkit -y
# GPU support (AMD)
RUN conda install roctools -y || echo "No roc tools on $(uname -a)"
# A lot of GPU acceleration libraries are in the rapidsai channel
# these are not installable with pip
RUN conda install cudf -y
```

然后要构建这个，我们运行 示例 10-4 中显示的脚本。

### 示例 10-4\. 构建自定义镜像

```
#/bin/bash
set -ex

docker buildx build -t holdenk/dask-extended  --platform linux/arm64,linux/amd64 --push . -f Dockerfile
docker buildx build -t holdenk/dask-extended-notebook  --platform linux/arm64,linux/amd64 --push . -f NotebookDockerfile
```

# 在 Dask 任务中使用自定义资源

确保需要加速器的任务在具有可用加速器的工作进程上运行非常重要。你可以在使用 Dask 调度任务时请求特殊资源，可以在 `client.submit` 中显式请求，如 示例 10-5 所示，或者通过向现有代码添加注解，如 示例 10-6 所示。

### 示例 10-5\. 提交一个请求 GPU 的任务

```
future = client.submit(how_many_gpus, 1, resources={'GPU': 1})
```

### 示例 10-6\. 将一组操作注解为需要 GPU

```
with dask.annotate(resources={'GPU': 1}):
    future = client.submit(how_many_gpus, 1)
```

如果你从具有 GPU 资源的集群迁移到没有 GPU 资源的集群，此代码将无限期挂起。后面介绍的“CPU 回退”设计模式可以缓解这个问题。

## 装饰器（包括 Numba）

Numba 是一个流行的 Python 高性能 JIT（即时）编译库，它也支持各种加速器。大多数 JIT 代码和许多装饰器函数通常不能直接序列化，因此尝试用 `dask.submit` 直接处理 numba 函数是行不通的，如 示例 10-7 所示。相反，正确的方法是包装函数，如 示例 10-8 所示。

### 示例 10-7\. 装饰器的困难

```
# Works in local mode, but not distributed
@dask.delayed
@guvectorize(['void(float64[:], intp[:], float64[:])'],
             '(n),()->(n)')
def delayed_move_mean(a, window_arr, out):
    window_width = window_arr[0]
    asum = 0.0
    count = 0
    for i in range(window_width):
        asum += a[i]
        count += 1
        out[i] = asum / count
    for i in range(window_width, len(a)):
        asum += a[i] - a[i - window_width]
        out[i] = asum / count

arr = np.arange(20, dtype=np.float64).reshape(2, 10)
print(arr)
print(dask.compute(delayed_move_mean(arr, 3)))
```

### 示例 10-8\. 装饰器技巧



```
@guvectorize(['void(float64[:], intp[:], float64[:])'],
             '(n),()->(n)')
def move_mean(a, window_arr, out):
    window_width = window_arr[0]
    asum = 0.0
    count = 0
    for i in range(window_width):
        asum += a[i]
        count += 1
        out[i] = asum / count
    for i in range(window_width, len(a)):
        asum += a[i] - a[i - window_width]
        out[i] = asum / count

arr = np.arange(20, dtype=np.float64).reshape(2, 10)
print(arr)
print(move_mean(arr, 3))

def wrapped_move_mean(*args):
    return move_mean(*args)

a = dask.delayed(wrapped_move_mean)(arr, 3)
```

###### 注意

示例 10-7 在本地模式下可以运行——但当你需要扩展规模时就不行了。

## GPU

与 Python 中的大多数任务一样，有许多不同的库可用于 GPU 操作。其中许多库支持 NVIDIA 的统一计算设备架构（CUDA），并对 AMD 新的“开放”HIP/ Radeon 开放计算模块（ROCm）接口提供实验性支持。NVIDIA 和 CUDA 是先行者，其采用率远高于 AMD 的 Radeon 开放计算模块。以至于 ROCm 的一个重点就是支持将 CUDA 软件移植到 ROCm 平台。

我们不会深入探讨 Python GPU 库的世界，但你可能想了解一下 [numba for GPUs](https://numba.readthedocs.io/en/stable/user/5minguide.html#gpu-targets)、[tensorflow GPUs support](https://www.tensorflow.org/guide/gpu) 和 [PyTorch’s GPU support](https://pytorch.org/docs/stable/notes/cuda.html)。

大多数具有某种形式 GPU 支持的库都需要编译大量非 Python 代码。因此，通常最好使用 conda 安装这些库，conda 通常提供更完整的二进制包，让你可以跳过编译步骤。

# 基于 Dask 构建的 GPU 加速

扩展 Dask 的三个主要 CUDA 库是 cudf（以前称为 dask-cudf）、BlazingSQL 和 cuML。^(2) 目前这些库专注于 NVIDIA GPU。

###### 注意

Dask 目前没有任何库支持与 OpenCL 或 HIP 的集成。但这并不妨碍你使用支持它们的库（如 Tensorflow）来使用 GPU，如前所述。

### cuDF

[cuDF](https://docs.rapids.ai/api/cudf) 是 Dask DataFrame 库的 GPU 加速版本。一些[基准测试显示性能提升了 7 倍至 50 倍](https://arshovon.com/blog/cudf-vs-df/)。并非所有 DataFrame 操作都会有相同的加速效果。例如，如果你是逐行操作而不是进行向量化类型操作，使用 cuDF 可能会比使用 Dask 的 DataFrame 库性能更慢。cuDF 支持大多数你可能使用的常见数据类型，但并非全部。

###### 注意

在底层，cuDF 经常将工作委托给 cuPY 库，但由于它是由 NVIDIA 员工创建的，并且他们的重点是支持 NVIDIA 硬件，因此 cuDF 不直接支持 ROCm。

## BlazingSQL

BlazingSQL 使用 GPU 加速来提供超快的 SQL 查询。Blazing SQL 运行在 cuDF 之上。

###### 注意

虽然 BlazingSQL 是一个很棒的工具，但它的大部分文档都已损坏。例如，在撰写本文时，主 README 中链接的示例都无法正确解析，并且文档站点已完全离线。

## cuML

另一个用于“在 GPU 上流式处理”的 GPU 加速库是“cuStreamz”，它基本上是 Dask 流式处理和 cuDF 的组合，我们将在[待补充链接]中进一步介绍。

# 释放加速器资源

在 GPU 上分配内存往往很慢，因此许多库会保留这些资源。在大多数情况下，如果 Python 虚拟机退出，资源将被清理。最后的手段是使用 `client.restart` 重启所有工作进程。如果可能，最好手动管理资源——这取决于具体的库。例如，cuPY 用户——你可以通过调用 `free_all_blocks()` 来释放之前使用的块，参见[内存管理文档](https://docs.cupy.dev/en/stable/user_guide/memory.html)。

# 设计模式：CPU 回退

CPU 回退是指尝试使用加速器（如 GPU 或 TPU），如果加速器不可用，则“回退”到“常规”CPU 代码路径。在大多数情况下，这是一个很好的设计模式，因为加速器（如 GPU）可能很昂贵，并且并非总是可用。然而，在某些情况下，CPU 和 GPU 性能之间的差异如此之大，以至于回退到 CPU 在实际时间内不太可能成功——这最常发生在深度学习算法中。

面向对象和鸭子类型在某种程度上非常适合这种情况，因为只要两个类实现了你正在使用的接口的相同部分，你就可以互换它们。然而，就像在 Dask DataFrames 和 Pandas DataFrames 之间切换一样，这并不完美，尤其是在性能方面。

###### 警告

在一个更理想的世界里，我们可以提交一个请求 GPU 资源的任务，如果该任务没有被调度，我们可以切换回仅 CPU 资源。不幸的是，Dask 的资源调度更接近于“尽力而为”，^(3) 因此我们可能会被调度到没有我们所请求资源的节点上。

# 结论

专用加速器（如 GPU）可以对你的工作流程产生巨大影响。为你的工作流程选择合适的加速器很重要，有些工作流程并不适合加速。Dask 不会自动使用任何加速器，但有各种库可用于 GPU 计算。其中许多库在创建时并未考虑到共享计算，因此重要的是要警惕意外的资源泄漏，尤其是因为 GPU 资源往往更昂贵。

^(1) 假设莎士比亚还活着，但他已经不在了。

^(2) BlazingSQL 可能已停止维护；已经很长时间没有提交更新了，网站也只是一个像 1990 年代 geocities 网站那样的硬帽。

^(3) 这在[文档](https://distributed.dask.org/en/stable/resources.html)中没有明确说明，因此未来可能会改变。

# 第 11 章\. 使用 Dask 进行机器学习

既然你已经了解了 Dask 的多种数据类型、计算模式、部署选项以及 dask 库的使用，我们就可以开始学习机器学习了。你会很快发现，使用 Dask 进行机器学习非常直观，因为它与其他许多流行的机器学习库运行在相同的 Python 环境中。大部分繁重的工作由 Dask 的内置数据类型和 Dask 的分布式调度器完成，这使得编写代码对用户来说是一种愉快的体验。^(1)

本章将主要使用 Dask-ML 库，这是 Dask 开源项目中一个得到强力支持的机器学习库，但也会介绍其他库，如 XGBoost 和 Scikit-learn。Dask-ML 库设计为既可以在集群中运行，也可以在本地运行。^(2) Dask-ML 通过扩展许多常见的机器学习库来提供熟悉的接口。机器学习与迄今为止讨论的许多任务不同，因为它要求框架（这里是 Dask-ML）更紧密地协调工作。本章将展示一些你可以在自己的程序中使用它的方法，并提供一些建议。



由于机器学习是一个如此广泛且多样化的学科，我们只能涵盖 Dask-ML 适用的部分场景。本章将从实践者快速上手 Dask 的角度，讨论一些常见的工作模式，例如探索性数据分析、随机分割、特征工程、回归以及深度学习推理。如果你没有看到你特定的库或用例被提及，仍然有可能使用 Dask 进行加速，你应该查阅 Dask-ML 的 [API 指南](https://ml.dask.org/modules/api.html)。然而，机器学习并非 Dask 的主要关注点，因此你可能会发现需要使用其他工具，例如 Ray。

# 并行化机器学习

许多机器学习工作负载在两个维度上面临扩展挑战：模型大小和数据大小。训练具有大型特征或组件的模型，例如许多深度学习模型，通常会成为计算瓶颈，导致训练、预测和评估模型变得缓慢且更难管理。另一方面，许多机器学习模型，即使是看似简单的回归模型，也常常因为训练数据集过大而无法放入单台机器，从而在扩展挑战中遇到内存瓶颈。

对于内存瓶颈型工作负载，我们之前介绍过的 Dask 高级集合（如 Dask Array、Dataframe 和 Bag）与 dask-ml 库结合，提供了原生的扩展能力。对于计算瓶颈型工作负载，Dask 通过 Dask-ML 和 Dask-joblib 等集成来并行化训练。以 Scikit 为例，Dask 可以使用 joblib 来管理集群范围的工作分配。你可能会注意到每个工作流需要不同的库，这是因为每个机器学习工具都使用自己的并行化方法，而 Dask 对其进行了扩展。

你可以将 Dask 与许多流行的机器学习库结合使用，包括 scikit-learn 和 XGBoost。你可能已经熟悉你最喜欢的机器学习库中的单机并行性。Dask 将这些单机框架（如 joblib）扩展到通过网络连接的多台机器上。

# 何时使用 dask-ml

Dask 擅长处理具有有限分布式可变状态（如大型模型权重）的并行任务。Dask 通常用于机器学习模型的推理/预测，这比训练更简单。另一方面，训练模型通常需要更多的工作者间通信，形式为模型权重更新和重复循环，有时每个训练周期的计算量是可变的。你可以将 Dask 用于这两种用例，但训练的采用和工具支持并不像推理那样广泛。

Dask 与常见数据准备工具（包括 pandas、numpy、pytorch 和 tensorflow）的集成，使得构建推理管道更加容易。在基于 JVM 的工具（如 Spark）中，使用这些库的开销更高。

Dask 的另一个绝佳用例是在训练前进行特征工程和绘制大型数据集。Dask 的预处理函数通常使用与 Scikit-learn 相同的签名和功能，但它将工作分布到多台机器上。同样，在绘图和可视化方面，Dask 能够生成超出 matplotlib / seaborn 通常限制的大型数据集的精美图表。

对于更复杂的机器学习和深度学习工作，一些用户选择单独生成 Pytorch 或 Tensorflow 模型，然后使用 Dask 进行推理工作负载。这使得 Dask 端的工作负载保持“令人尴尬地并行”。或者，一些用户选择使用 Delayed 模式将训练数据写入 Dask dataframe，然后将其输入 Keras 或 Torch。请注意，这样做需要中等程度的努力。

正如前面章节所讨论的，Dask 项目仍处于其生命周期的早期阶段，其中一些库仍在开发中，并附有免责声明。我们格外谨慎地验证了 Dask-ml 库中使用的大多数数值方法，以确保逻辑和数学是健全的，并按预期工作。然而，一些依赖库附有警告，表明其尚未准备好用于生产环境，特别是与 GPU 感知工作负载和大规模分布式工作负载相关的工作负载。我们预计随着社区的发展和用户反馈的贡献，这些问题将得到解决。

# dask-ml 库和 XGBoost for Dask 入门

Dask-ml 是 Dask 官方支持的机器学习库。在这里，我们将介绍 dask-ml api 提供的功能，以及它如何将 Dask、Pandas 和 Scikit 连接到其函数中，以及 Dask 版本与其 Scikit 等效版本之间的一些差异。此外，我们将介绍一些 XGBoost、梯度提升集成。我们将主要使用之前使用过的纽约市黄色出租车数据来演示示例。你可以直接从 [纽约市网站](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) 访问该数据集。

## 特征工程

与任何良好的数据科学工作流程一样，我们从清理、应用缩放器和转换开始。Dask-ml 为 scikit-learn 的大多数预处理 API 提供了直接替换，包括 `StandardScaler`、`PolynomialFeatures`、`MinMaxScaler` 等。

你可以将多个列传递给转换器，每一列都将被归一化，生成一个延迟的 Dask Dataframe，你应该对其调用 compute。

在 示例 11-1 中，我们将行程距离（以英里为单位）和总金额（以美元为单位）缩放为各自的缩放变量。这是我们在 第 4 章 中对纽约市黄色出租车数据进行的探索性数据分析的延续。

### 示例 11-1\. 使用 StandardScaler 进行 Dask DataFrame 预处理

```python
from dask_ml.preprocessing import StandardScaler
import dask.array as da
import numpy as np

df = dd.read_parquet(url)
trip_dist_df = df[["trip_distance", "total_amount"]]
scaler = StandardScaler()

scaler.fit(trip_dist_df)
trip_dist_df_scaled = scaler.transform(trip_dist_df)
trip_dist_df_scaled.head()
```

对于分类变量，虽然 Dask-ml 中有 `OneHotEncoder`，但它不如其 Scikit 等效版本高效和一对一替换。此时我们建议使用 `Categorizer` 来编码分类数据类型。^(3)

示例 11-2 展示了如何在保留现有 dataframe 的同时对特定列进行分类。我们选择 `payment_type`，它最初编码为整数，但实际上是一个四类分类变量。我们调用 dask-ml 的 `Categorizer`，同时使用 Pandas 的 `CategoricalDtype` 来提供类型提示。虽然 Dask 确实具有类型推断（例如，它可以自动推断类型），但在程序中明确指定总是更好的。

### 示例 11-2\. 使用 dask-ml 将 Dask DataFrame 预处理为分类变量

```python
from dask_ml.preprocessing import Categorizer
from pandas.api.types import CategoricalDtype
payment_type_amt_df = df[["payment_type","total_amount"]]

cat = Categorizer(categories={"payment_type": CategoricalDtype([1,2,3,4])})
categorized_df = cat.fit_transform(payment_type_amt_df)
categorized_df.dtypes
payment_type_amt_df.head()
```



或者，你可以选择使用 Dask DataFrame 内置的分类器。虽然 pandas 对基于对象或字符串的列类型较为宽容，但 Dask 会拒绝这些列，除非它们最初被读取为分类变量。有两种方法可以实现这一点：在读取数据时将列声明为分类类型，使用 `dtype={col: categorical}`，或者在调用 `get_dummies` 之前，使用 `df.categorize("col1")` 进行转换。这里的原因在于 Dask 是惰性求值的，它无法在没有完整唯一值列表的情况下为某一列创建虚拟变量。调用 `.categorize()` 很方便，并允许动态处理额外的类别，但请记住，它确实需要先扫描整列以获取类别，然后再进行一次完整的扫描来转换该列。因此，如果你已经知道类别且不会改变，你应该直接调用 `DummyEncoder`。

示例 11-3 一次性对多列进行分类。在调用 `execute` 之前，没有任何数据会被具体化，因此你可以将许多这样的预处理步骤链接在一起。

### 示例 11-3. 使用 dask dataframe 内置功能将 Dask DataFrame 预处理为分类变量

```
train = train.categorize("VendorID")
train = train.categorize("passenger_count")
train = train.categorize("store_and_fwd_flag")

test = test.categorize("VendorID")
test = test.categorize("passenger_count")
test = test.categorize("store_and_fwd_flag")
```

`DummyEncoder` 是 dask-ml 中与 sklearn `OneHotEncoder` 等效的工具，它会将变量转换为 `uint8`（八位无符号整数），这更节省内存。

同样，Dask DataFrame 也有一个函数可以给你类似的结果。示例 11-4 在分类列上演示了这一点，而示例 11-5 则对日期时间进行了预处理。日期时间处理起来可能比较棘手。在这种情况下，Python 会原生地反序列化日期时间。请务必始终检查日期时间转换，并事先应用必要的转换。

### 示例 11-4. 使用 dask dataframe 内置功能将 Dask DataFrame 预处理为虚拟变量

```
from dask_ml.preprocessing import DummyEncoder

dummy = DummyEncoder()
dummified_df = dummy.fit_transform(categorized_df)
dummified_df.dtypes
dummified_df.head()
```

### 示例 11-5. 使用 dask dataframe 内置功能将 Dask DataFrame 日期时间预处理为虚拟变量

```
train['Hour'] = train['tpep_pickup_datetime'].dt.hour
test['Hour'] = test['tpep_pickup_datetime'].dt.hour

train['dayofweek'] = train['tpep_pickup_datetime'].dt.dayofweek
test['dayofweek'] = test['tpep_pickup_datetime'].dt.dayofweek

train = train.categorize("dayofweek")
test = test.categorize("dayofweek")

dom_train = dd.get_dummies(train, columns = ['dayofweek'], prefix='dom', prefix_sep='_')
dom_test = dd.get_dummies(test, columns=['dayofweek'], prefix='dom', prefix_sep='_')

hour_train = dd.get_dummies(train, columns = ['dayofweek'], prefix='h', prefix_sep='_')
hour_test = dd.get_dummies(test, columns=['dayofweek'], prefix='h', prefix_sep='_')

dow_train = dd.get_dummies(train, columns = ['dayofweek'], prefix='dow', prefix_sep='_')
dow_test = dd.get_dummies(test, columns=['dayofweek'], prefix='dow', prefix_sep='_')
```

Dask-ml 的 `train-test-split` 方法比 Dask DataFrame 版本更灵活。两者都是分区感知的，我们使用它们而不是 Scikit 的等效方法。Scikit 的 `train-test-split` 可以在这里调用，但它不是分区感知的，可能导致工作节点之间大量数据移动，而 Dask 的实现会在每个分区上划分训练集和测试集，从而避免了数据混洗（示例 11-6）。

### 示例 11-6. Dask DataFrame 伪随机划分

```
from dask_ml.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(df['trip_distance'], df['total_amount'])
```

作为每个分区块发生随机划分的一个副作用，随机行为在整个 DataFrame 上并非均匀保证。如果你怀疑某些分区可能存在偏差，你应该先计算、重新分配，然后进行混洗划分。

## 模型选择与训练

Scikit 的许多与模型选择相关的函数，包括交叉验证、超参数搜索、聚类、回归、插补和评分方法，都被移植到了 Dask 中，可以直接替换使用。有几个值得注意的改进使得这些函数比简单的并行计算架构运行得更高效，这得益于 Dask 的任务图视图。

大多数基于回归的模型都已为 Dask 实现，可以作为 Scikit 的替代品（请参阅脚注了解一个重要注意事项）。^(4) 许多 Scikit 用户会熟悉 pandas 的 `.reshape()` 任务，需要将 Pandas DataFrame 转换为二维数组才能让 Scikit-learn 工作。对于一些 dask-ml 函数，你仍然需要调用 `ddf.to_dask_array()` 将 DataFrame 转换为数组，然后才能进行训练。最近，一些 dask-ml 已经改进为可以直接在 Dask DataFrame 上工作，但并非所有库都如此。

示例 11-7 使用 dask-ml 运行了一个简单的多元线性回归。假设你想在两个预测列和一个输出列上构建一个回归模型。你需要应用 `.to_array()` 将数据类型转换为 Dask Arrays，然后传递给 Dask-ml 实现的 `LinearRegression`。注意我们需要将转换具体化为数组，并给出了明确的块大小。这是因为 Dask-ml 底层的线性模型实现还不能完全从之前的步骤推断出块大小。我们还特意使用了 sklearn 的评分库，而不是 dask-ml。我们注意到 dask-ml 的实现存在问题，与块大小配合得不太好。^(5) 值得庆幸的是，在这一点上，这个计算是一个归约步骤，无需任何 Dask 特定逻辑即可工作。^(6)

### 示例 11-7. 使用 dask-ml 进行线性回归

```
from dask_ml.linear_model import LinearRegression
from dask_ml.model_selection import train_test_split

regr_df = df[['trip_distance', 'total_amount']].dropna()
regr_X = regr_df[['trip_distance']]
regr_y = regr_df[['total_amount']]

X_train, X_test, y_train, y_test = train_test_split(
    regr_X, regr_y)

X_train = X_train.to_dask_array(lengths = [100]).compute()
X_test = X_test.to_dask_array(lengths = [100]).compute()
y_train = y_train.to_dask_array(lengths = [100]).compute()
y_test = y_test.to_dask_array(lengths = [100]).compute()

reg = LinearRegression()
reg.fit(X_train, y_train)
y_pred = reg.predict(X_test)

from sklearn.metrics import r2_score
r2_score(y_test, y_pred)
```

请注意，Scikit 和 Dask-ml 的模型函数参数是相同的，但目前并非所有参数都受支持。例如，`LogisticRegression` 在 Dask-ml 中可用，但不支持多类求解器，这意味着 dask-ml 中尚未实现与多类求解器完全等效的功能。因此，如果你想使用多项式损失求解器 `newton-cg` 或 `newton-cholesky`，它可能无法工作。对于大多数 `LogisticRegression` 的使用，默认的 `liblinear` 求解器就能解决问题。在实践中，这种限制只涉及更小众和高级的用例。

对于超参数搜索，Dask-ml 拥有与 Scikit 等效的 `GridSearchCV`（用于对参数值进行穷举搜索）和 `RandomizedSearchCV`（用于从列表中随机尝试超参数）。如果数据和生成的模型不需要太多缩放，这些可以直接运行，类似于其 scikit 变体。



交叉验证和超参数调优即使在较小的数据集上也常常是一个代价高昂的过程，任何运行过`scikit cross-validate`的人都会认同这一点。当处理使用 Dask 的更大规模数据集时，如果运行相同的穷举搜索，计算量呈指数级增长，所需时间很容易变得更长。作为替代方案，`dask-ml`实现了几种额外的自适应算法和基于 Hyperband 的方法，这些方法基于稳健的数学基础，能更快地逼近调优参数。^(7) `HyperbandSearchCV`方法的作者确实要求使用者引用该方法。^(8)

## 当没有 dask-ml 等效实现时

如果 Scikit 或其他数据科学库中存在某个函数，但`dask-ml`中没有，你可以编写所需代码的分布式版本。毕竟，`dask-ml`可以被视为`scikit-learn`的一个便捷封装。

示例 11-8 使用了 Scikit 的学习函数`SGDRegressor`和`LinearRegression`，并使用`dask delayed`将延迟功能包装在该方法周围。你可以对任何想要并行化的代码片段执行此操作。

### 示例 11-8\. 使用 dask-ml 进行线性回归

```
from sklearn.linear_model import LinearRegression as ScikitLinearRegression
from sklearn.linear_model import SGDRegressor as ScikitSGDRegressor
estimators = [ScikitLinearRegression(), ScikitSGDRegressor()]
run_tasks = [dask.delayed(estimator.fit)(X_train, y_train) for estimator in estimators]
run_tasks
```

## 与 Dask 的 Joblib 一起使用

或者，你可以将`scikit-learn`与`joblib`（参见示例 11-9）一起使用，这是一个可以将任何 Python 函数作为管道步骤在单台机器上计算的包。`Joblib`在许多相互独立的并行计算中表现良好。在这种情况下，单台机器上拥有数百个核心会很有帮助。虽然典型的笔记本电脑没有数百个核心，但使用其拥有的约 4 个核心仍然有益。使用 Dask 版本的`Joblib`，你可以使用来自多台机器的核心。这对于在单台机器上计算密集型的机器学习工作负载是可行的。

### 示例 11-9\. 使用 joblib 并行化计算

```
from dask.distributed import Client
from joblib import parallel_backend

client = Client('127.0.0.1:8786')

X, y = load_my_data()
net = get_that_net()

gs = GridSearchCV(
    net,
    param_grid={'lr': [0.01, 0.03]},
    scoring='accuracy',
    )

XGBClassifier()

with parallel_backend('dask'):
    gs.fit(X, y)
print(gs.cv_results_)
```

## Dask 与 XGBoost

`XGBoost`是一个流行的 Python 梯度提升库，用于并行树提升。著名的梯度提升方法包括自助聚合（bagging）。各种梯度提升方法已在大型强子对撞机的高能物理数据分析中使用，用于训练深度神经网络以确认希格斯玻色子的发现。梯度提升方法目前应用于地质或气候研究等科学领域。鉴于其重要性，我们发现`dask-ml`上的`XGBoost`是一个实现良好的库，可供用户使用。

`dask-ml`内置了对`XGBoost`与 Dask 数组和数据框协同工作的支持。通过在`dask_ml`中使用`XGBClassifiers`，你将设置`XGBoost`为分布式模式，与你的 dask 集群协同工作。当你这样做时，`XGBoost`的主进程位于 Dask 调度器中，而`XGBoost`的工作进程位于 Dask 的工作进程上。数据分布使用 Dask 数据框处理，分割成 Pandas 数据框，在同一台机器上的 Dask 工作进程和`XGBoost`工作进程之间进行通信。

`XGBoost`使用`DMatrix`（数据矩阵）作为其工作的标准数据格式。`XGBoost`有一个内置的 dask 兼容`DMatrix`，它接受 Dask 数组和 Dask 数据框。一旦 dask 环境设置完毕，梯度提升器的使用就如你所预期的那样。像往常一样指定学习率、线程数、目标函数。示例 11-10 使用 Dask CUDA 集群，并运行标准的梯度提升器训练。

### 示例 11-10\. 使用 DaskML 进行梯度提升树

```
import xgboost as xgb
from dask_cuda import LocalCUDACluster
from dask.distributed import Client

n_workers = 4
cluster = LocalCUDACluster(n_workers)
client = Client(cluster)

dtrain = xgb.dask.DaskDMatrix(client, X_train, y_train)

booster = xgb.dask.train(
    client,
    {"booster": "gbtree","verbosity": 2, "nthread": 4, "eta":0.01, gamma = 0,
     "max_depth":5, "tree_method": "auto", "objective": "reg:squarederror"},
    dtrain,
    num_boost_round=4,
    evals=[(dtrain, "train")])
```

在示例 11-11 中，我们运行一个简单的训练并绘制特征重要性。注意，当我们定义`DMatrix`时，我们明确指定了标签，并且标签名称从 dask 数据框中获取到`DMatrix`中。

### 示例 11-11\. 使用 XGBoost 库的 Dask ML

```
import xgboost as xgb

dtrain = xgb.DMatrix(X_train, label=y_train, feature_names=X_train.columns)
dvalid = xgb.DMatrix(X_test, label=y_test,  feature_names=X_test.columns)
watchlist = [(dtrain, 'train'), (dvalid, 'valid')]
xgb_pars = {'min_child_weight': 1, 'eta': 0.5, 'colsample_bytree': 0.9, 
            'max_depth': 6,
'subsample': 0.9, 'lambda': 1., 'nthread': -1, 'booster' : 'gbtree', 'silent': 1,
'eval_metric': 'rmse', 'objective': 'reg:linear'}
model = xgb.train(xgb_pars, dtrain, 10, watchlist, early_stopping_rounds=2,
      maximize=False, verbose_eval=1)
print('Modeling RMSLE %.5f' % model.best_score)

xgb.plot_importance(model, max_num_features=28, height=0.7)

pred = model.predict(dtest)
pred = np.exp(pred) - 1
```

将前面的示例组合起来，你现在可以编写一个函数，该函数可以拟合模型、提供提前停止参数，并使用`XGBoost`为 Dask 定义预测（示例 11-12）。这些将在你的主客户端代码中被调用。

### 示例 11-12\. 使用 Dask XGBoost 库进行梯度提升树训练和推理

```
import xgboost as xgb
from dask_cuda import LocalCUDACluster
from dask.distributed import Client

n_workers = 4
cluster = LocalCUDACluster(n_workers)
client = Client(cluster)

def fit_model(client, X, y, X_valid, y_valid, early_stopping_rounds=5) -> xgb.Booster:
    Xy_valid = dxgb.DaskDMatrix(client, X_valid, y_valid)
    # train the model
    booster = xgb.dask.train(
    client,
    {"booster": "gbtree","verbosity": 2, "nthread": 4, "eta":0.01, gamma = 0,
     "max_depth":5, "tree_method": "gpu_hist", "objective": "reg:squarederror"},
    dtrain,
    num_boost_round=500,
    early_stopping_rounds=early_stopping_rounds,
    evals=[(dtrain, "train")])["booster"]
    return booster

def predict(client, model, X):
    predictions = xgb.predict(client, model, X)
    assert isinstance(predictions, dd.Series)
    return predictions
```

# 使用 Dask-SQL 的机器学习模型

一个更新的补充是另一个库`Dask-SQL`，它为简单的机器学习模型训练工作负载提供了一个便捷的封装。示例 11-13 将相同的黄色出租车数据加载为 dask 数据框，然后将视图注册到`dask-sql`上下文中。

### 示例 11-13\. 将数据集注册到 dask-sql

```
import dask.dataframe as dd
import dask.datasets
from dask_sql import Context

# read dataset
taxi_df = dd.read_csv('./data/taxi_train_subset.csv')
taxi_test = dd.read_csv('./data/taxi_test.csv')

# create a context to register tables
c = Context()
c.create_table("taxi_test", taxi_test)
c.create_table("taxicab", taxi_df)
```

`Dask-Sql`实现了类似于 BigQuery ML 的机器学习 SQL 语言，允许你简单地定义模型，将训练数据定义为 SQL select 语句，然后在不同的 select 语句上运行推理。



你可以使用我们讨论过的大多数 ML 模型来定义模型，这些模型在后台运行 scikit-learn 的机器学习模型。在示例 11-14 中，我们使用 Dask-SQL 来训练之前训练过的`LinearRegression`模型。我们首先定义模型，告知它将使用 scikit-learn 的`LinearRegression`，以及目标列。然后，我们提供包含所需列的训练数据。你可以使用`DESCRIBE`语句检查训练好的模型，然后在`FROM PREDICT`语句中看到如何使用该模型对另一个 SQL 定义的数据集运行推理。

### 示例 11-14. 在 dask-sql 上定义、训练和预测线性回归

```python
# define model
c.sql(
"""
CREATE MODEL fare_linreg_model WITH (
    model_class = 'LinearRegression',
    wrap_predict = True,
    target_column = 'fare_amount'
) AS (
    SELECT passenger_count, fare_amount
    FROM taxicab
    LIMIT 1000
)
"""
)

# describe model
c.sql(
    """ 
DESCRIBE MODEL fare_linreg_model
    """
).compute()

# run inference
c.sql(
    """ 
SELECT
    *
FROM PREDICT(MODEL fare_linreg_model,
    SELECT * FROM taxi_test
)
    """
).compute()
```

类似地，如示例 11-15 所示，你可以运行分类模型，类似于我们之前使用 dask-ml 库讨论过的 XGBoost 模型。

### 示例 11-15. 使用 dask-sql 定义、训练和预测基于 XGBoost 构建的分类器

```python
# define model
c.sql(
"""
CREATE MODEL classify_faretype WITH (
    model_class = 'XGBClassifier',
    target_column = 'fare_type'
) AS (
    SELECT airport_surcharge, passenger_count, fare_type
    FROM taxicab
    LIMIT 1000
)
"""
)

# describe model
c.sql(
    """ 
DESCRIBE MODEL classify_faretype
    """
).compute()

# run inference
c.sql(
    """ 
SELECT
    *
FROM PREDICT(MODEL classify_faretype,
    SELECT airport_surcharge, passenger_count, FROM taxi_test
)
    """
).compute()
```

# 推理与部署

无论你选择使用哪些库来训练和验证模型（可能使用一些 Dask-ml 库，或者完全不使用 Dask 进行训练），在使用 Dask 进行模型推理部署时，以下是一些需要考虑的事项。

## 手动分发数据和模型

当将数据和预训练模型加载到 Dask 工作节点时，`dask.delayed`是主要工具（参见示例 11-16）。在分发数据时，你应该选择使用 Dask 的集合：`Array`和`DataFrame`。正如你在第 4 章中回忆的那样，每个 Dask `DataFrame`都由 Pandas `DataFrame`组成。这很有用，因为你可以编写一个方法，该方法接收每个较小的`DataFrame`，并返回计算输出。自定义函数和任务也可以使用 Dask `DataFrame`的`map_partitions`函数按分区分配。

如果你正在读取大型数据集，请记住使用延迟表示法，以延迟物化并避免过早读取不必要的数据。

###### 提示

`.map_partitions`传递的是逐行操作，这些操作需要适合序列化代码，以便编组到工作节点。你可以定义一个自定义类来处理推理调用，但它需要是一个静态方法，而不是依赖于实例的方法。我们在第 4 章中对此有更多介绍。

### 示例 11-16. 在 Dask 工作节点上加载模型

```python
@dask.delayed
def load_model(path):
    with fs.open(path, 'rb') as f:
        img = Image.open(f)
        return img
```

## 使用 Dask 进行大规模推理

当使用 Dask 进行大规模推理时，你会将训练好的模型分发到每个工作节点，然后将 Dask 集合（`DataFrame`或`Array`）分发到这些分区上，一次处理集合的一部分，从而并行化工作流程。这种策略在直接的推理部署中效果良好。我们将介绍实现这一点的一种方式：使用`map_partition`手动定义工作流程，然后将现有函数与 PyTorch 或 Keras/Tensorflow 模型包装起来。对于基于 PyTorch 的模型，你可以使用 Skorch 包装模型，使其能够与 Dask-ml API 一起使用。对于 Tensorflow 模型，你需要使用 SciKeras 创建一个 Scikit-learn 兼容的模型，以便将其用于 Dask-ml。对于 Pytorch，来自 saturncloud 的`dask-pytorch-ddp`库是目前使用最广泛的。至于 Keras 和 Tensorflow，请注意虽然可行，但 Tensorflow 存在一些问题，因为它不喜欢将其一些线程移动到其他工作节点。

部署推理最通用的方式是使用 Dask `DataFrame`的`map_partitions`（参见示例 11-17）。你可以获取你的自定义推理函数，该函数将在每一行上运行，数据按分区映射到每个工作节点。

### 示例 11-17. 使用 Dask DataFrame 进行分布式推理

```python
import dask.dataframe as dd
import dask.bag as db

def rowwise_operation(row, arg*):
    #row-wise compute
    return result
def partition_operation(df):
    #partition wise logic
    result = df[col1].apply(rowwise_operation)
    return result

ddf = dd.read_csv("metadata_of_files")
results = ddf.map_partitions(partition_operation)
results.compute()

#An alternate way, but note the .apply() here becomes a pandas apply, not Dask .apply(), and you must define axis = 1
ddf.map_partitions(lambda partition : partition.apply(lambda row: rowwise_operation(row), axis=1), meta=('ddf', object))
```

Dask 提供的一个比其他可扩展库更有趣的方式是并行行为的灵活性。在前面的示例中，我们定义了一个逐行工作的函数，然后将该函数交给一个分区逻辑，该逻辑将由每个分区在整个数据帧上运行。我们可以将其作为模板来定义更细粒度的批处理函数（参见示例 11-18）。请记住，你在逐行函数中定义的行为应该是无副作用的，也就是说，你应该避免修改函数的输入，这是 Dask 分布式延迟计算的一般最佳实践。此外，如前面示例中的注释所说，如果你在分区 lambda 中执行`.apply`，这将调用 pandas 的`.apply()`。Pandas 的`.apply()`默认为`axis = 0`，所以如果你想要其他行为，应该记住指定`axis = 1`。

### 示例 11-18. 使用 Dask DataFrame 进行分布式推理

```python
def handle_batch(batch, conn, nlp_model):
    #run_inference_here.
    conn.commit()

def handle_partition(df):
    worker = get_worker()
    conn = connect_to_db()
    try:
        nlp_model = worker.roberta_model
    except:
        nlp_model = load_model()
        worker.nlp_model = nlp_model
    result, batch = [], []
    for _, row in part.iterrows():
        if len(batch) % batch_size == 0 and len(batch) > 0:
            batch_results = handle_batch(batch, conn, nlp_model)
            result.append(batch_results)
            batch = []
        batch.append((row.doc_id, row.sent_id, row.utterance))
    if len(batch) > 0:
        batch_results = handle_batch(batch, conn, nlp_model)
        result.append(batch_results)
    conn.close()
    return result

ddf = dd.read_csv("metadata.csv")
results = ddf.map_partitions(handle_partition)
results.compute()
```

# 结论

在本章中，你学习了如何使用 Dask 的构建块来编写数据科学和机器学习工作流程，将核心 Dask 库与你可能熟悉的其他机器学习库结合起来以完成你期望的任务，并且你学习了如何使用 Dask 来扩展计算密集型和内存密集型的机器学习工作负载。



Dask-ML 提供了一个与 Scikit-learn 功能几乎等效的库，它通常调用 Scikit-learn，同时具备 Dask 带来的任务和数据并行感知能力。Dask-ML 正由社区积极开发，并将不断演进以增加更多用例和示例。请查阅 Dask 文档以获取最新更新。

此外，你已经学习了如何通过使用 `joblib` 处理计算密集型工作负载，以及通过批处理操作处理数据密集型工作负载，来并行化使用 Scikit-learn 库模型的机器学习训练，从而能够自行编写任何自定义实现。

最后，你已经了解了 `dask-sql` 及其 SQL 机器学习语句在为模型创建、超参数调优和推理提供高级抽象方面的用例。

由于机器学习可能非常消耗计算和内存资源，因此将你的机器学习工作部署在正确配置的集群上，并密切监控进度和输出非常重要。我们将在下一章介绍部署、性能分析和故障排除。

^(1) 对于那些认为编写数据工程代码很“有趣”的人。

^(2) 这对于非批处理推理尤其重要，因为能够使用相同的代码会带来巨大好处。

^(3) 出于性能考虑。在撰写本文时，Dask 的 `OneHotEncoder` 调用的是 Pandas 的 `get_dummies` 方法，这是一个比 scikit-learn 的 `OneHotEncoder` 更慢的实现。另一方面，`Categorizer` 使用 dask dataframe 聚合方法来高效扫描类别。

^(4) Dask-ml 中的大多数线性模型使用的是为 Dask 实现的广义线性模型库的基础实现。我们已经验证了代码的数学正确性，但该库的作者尚未认可将其 GLM 库用于生产环境。

^(5) Dask-ml 版本 2023.3.24，其中一些使用的广义线性模型依赖于 `dask-glm` 0.1.0。

^(6) 简单的归约操作，因此我们不需要保留先前步骤的分块。

^(7) Dask-ml 自己的文档提供了更多关于已实现的自适应和近似 CV 方法及其用例的信息。

^(8) 他们在文档中注明，如果使用此方法，请引用以下论文：S. Sievert, T. Augspurger, and M. Rocklin, "Better and Faster Hyperparameter Optimization with Dask," *Proceedings of the 18th Python in Science Conference* (2019), [`doi.org/10.25080/Majora-7ddc1dd1-011`](https://doi.org/10.25080/Majora-7ddc1dd1-011)。

# 第 12 章. Dask 生产化：笔记本、部署、调优和监控

我们已将我们认为对你从笔记本电脑迁移到生产环境至关重要的大部分内容整合到本章中。笔记本和部署相辅相成，因为 Dask 的 Notebook 界面极大地简化了使用其分布式部署的许多方面。虽然你不需要使用笔记本才能访问 Dask，并且在许多情况下，[笔记本存在严重缺点](https://towardsdatascience.com/5-reasons-why-jupyter-notebooks-suck-4dc201e27086)，但对于交互式用例，其权衡往往难以被超越。交互式/探索性工作往往会演变成永久性的关键任务工作流，我们将介绍将探索性工作转变为生产部署所需的步骤。

你可以以多种方式部署 Dask，从运行在其他分布式计算引擎（如 Ray）之上，到部署在 YARN 或原始机器集合上。一旦你的 Dask 作业部署完成，你可能需要对其进行调优，以免一个作业就用掉你公司所有的 AWS 预算。最后，在你可以离开一个作业之前，你需要设置监控——这样你才知道它何时出故障。

###### 注意

如果你只是来学习如何在笔记本中使用 Dask，请随时跳到该部分。如果你想了解更多关于部署 Dask 的信息，恭喜并同情你已经超出了单台计算机可以处理的规模。

在本章中，我们将介绍 Dask 的一些（但不是全部）部署选项及其权衡。你将学习如何将笔记本集成到最常见的部署环境中。你将看到如何使用这些笔记本来跟踪 Dask 任务的进度，并在远程运行时访问 Dask UI。我们将最后介绍一些部署计划任务的选项，这样你就可以去度假，而无需安排某人每天在你的笔记本上按运行键。

###### 注意

本章涵盖 Dask 的分布式部署，但如果你的 Dask 程序在本地模式下运行良好，则无需仅为部署而部署集群。^(1)

# 选择部署方案时需考虑的因素

当你选择如何部署 Dask 时，有许多不同的因素需要考虑，但通常最大的因素是你的组织已经在使用哪些工具。大多数部署选项对应于不同类型的集群管理器（CM）。CM 管理一组计算机，并在用户和作业之间提供某种隔离。隔离可能极其重要，例如，如果一个用户吃掉了所有的糖果（或 CPU），那么另一个用户将没有任何糖果。大多数集群管理器提供 CPU 和内存隔离，有些还隔离其他资源（如磁盘和 GPU）。大多数云（AWS、GCP 等）都提供 Kubernetes 和 YARN 集群管理器，可以动态扩展和缩减节点数量。Dask 不需要 CM 即可运行，但没有集群管理器，自动扩展和其他重要功能将不可用。

在选择部署机制时，无论是否使用 CM，一些需要考虑的重要因素包括扩展能力、多租户、依赖管理，或者是否支持异构工作节点。

扩展能力（或动态扩展）在许多情况下都很重要，因为计算机会产生成本。异构或混合工作节点类型对于利用加速器（如 GPU）的工作负载很重要，这样非加速工作就可以调度在成本较低的节点上。对异构工作节点的支持与动态扩展相得益彰，因为工作节点可以被替换。

多租户可以减少无法扩展的系统中浪费的计算资源。

依赖管理允许你在运行时或提前控制工作节点上安装了哪些软件。这在 Dask 中至关重要；因为如果工作节点和客户端没有相同的库，你的代码可能无法运行。此外，一些库在运行时安装可能很慢，因此能够预安装或共享环境对某些用例（尤其是深度学习）可能有益。

表 12-1 比较了 Dask 中的一些部署选项。

表 12-1. 部署选项比较

| 部署方法 | 动态扩展 | 推荐用例^(a) | 依赖管理 | 笔记本内部署^(b) | 混合工作节点类型 |
| --- | --- | --- | --- | --- | --- |
| `localhost` | 否 | 测试、单人开发、仅 GPU 加速 | 是（运行时或预安装） | 是 | 否 |
| `ssh` | 否 | 单人实验室、测试，但通常不推荐（改用 k8s） | 仅运行时 | 是 | 是（手动） |
| `Slurm + GW` | 是 | 现有高性能计算/slurm 环境 | 是（运行时或预安装） | 独立项目 | 视情况而定 |
| `Dask "Cloud"` | 是 | 不推荐，使用云提供商上的 Dask + K8s 或 YARN | 仅运行时 | 中等努力^(c) | 否* |



| Dask + K8s | 是 | 云环境，现有 K8s 部署 | 运行时或预安装（但更费力） | 独立项目，中等工作量 | 是 |

| Dask + YARN | 是 | 现有大数据部署 | 运行时或预安装（但更费力） | 自 2019 年起未更新的独立项目 | 是* |

| Dask + Ray + [CM] | 取决于 CM | 现有 Ray 部署、多工具（TF 等）或 Actor 系统。 | 取决于 CM（至少总是运行时） | 取决于 CM | 是 |

| coiled | 是 | 新云部署 | 是，包括神奇的“自动同步” | 否 | 是 |

| ^(a) 这主要基于我们的经验，可能偏向于大公司和学术环境。请自行判断。^(b) 有[一些解决方法](https://blog.dask.org/2019/09/13/jupyter-on-dask)。^(c) 一些大型商用云提供商比其他更容易。Mika 的个人经验将 Google Cloud 排在最易用，Amazon 居中，Azure 最难用。Google Cloud 有一份关于在 Google Cloud 上使用 Dask 和 RAPIDS Nvidia 架构的良好工作指南，以及文档齐全的工作流程。Amazon Web Services 同样有在多个 Amazon Elastic Container Service (EC2) 上运行 Dask workers 的良好文档，以及关于附加 S3 存储桶的指南。Azure 需要一些工作才能使 worker 配置良好运行，主要是因为其环境和用户配置工作流程与 AWS 或 GCP 有些不同。 |

# 在 Kubernetes 上构建 Dask 部署

在 Kubernetes 上部署 Dask 有两种主要方式，^(2) “KubeCluster” 和 “HelmCluster”。Helm 是管理 Kubernetes 上部署的流行工具，部署在 helm charts 中指定。由于 Helm 是管理 Kubernetes 上部署的“更新的”推荐方式，我们将在此介绍它。

[helm 文档](https://helm.sh/docs/intro/install/) 提供了关于不同安装 Helm 方式的绝佳起点，但对于那些赶时间的人。`curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash` 将为您安装 Helm。^(3)

###### 注意

Dask on Kubernetes Helm chart 部署的是所谓的“operator”。目前，安装 operator 需要能够安装自定义资源定义 (CRDs)，并且可能需要管理员权限。如果您无法获得权限（或拥有权限的人），您仍然可以使用[“原生”或“经典”部署模式](https://kubernetes.dask.org/en/latest/kubecluster.html)。

由于 GPU 资源成本高昂，通常希望只分配所需的数量。一些集群管理器接口，包括 Dask 的 Kubernetes 插件，允许您配置多种类型的 workers，以便仅在需要时分配 GPU workers。在我们的 Kubernetes 集群上，我们按照 Example 12-1 部署 Dask operator。

### Example 12-1\. 使用 Helm 部署 Dask operator

```
# Add the repo
helm repo add dask https://helm.dask.org
helm repo update
# Install the operator, you will use this to create clusters
helm install --create-namespace -n \
     dask-operator --generate-name dask/dask-kubernetes-operator
```

现在您可以使用 dask operator，可以通过创建 yaml 文件（可能不是您最喜欢的）或使用 `KubeCluster` API，如 Example 12-2 所示，我们创建一个集群然后添加额外的 worker 类型，允许 Dask 创建两种不同类型的 workers。^(4)

### Example 12-2\. 使用 Dask operator

```
from dask_kubernetes.operator import KubeCluster

cluster = KubeCluster(name='simple',
                      n_workers=1,
                      resources={
                          "requests": {"memory": "16Gi"},
                          "limits": {"memory": "16Gi"}
                      })

cluster.add_worker_group(name="highmem",
                         n_workers=0,
                         resources={
                             "requests": {"memory": "64Gi"},
                             "limits": {"memory": "64Gi"}
                         })

cluster.add_worker_group(name="gpu",
                         n_workers=0,
                         resources={
                             "requests": {"nvidia.com/gpu": "1"},
                             "limits": {"nvidia.com/gpu": "1"}
                         })
# Now you can scale these worker groups up and down as needed
cluster.scale("gpu", 5, worker_group="gpu")
# Fancy machine learning logic
cluster.scale("gpu", , worker_group="gpu")
# Or just auto-scale
cluster.adapt(minimum=1, maximum=10)
```

2020 年，Dask 添加了一个 [“DaskHub” helm chart](https://blog.dask.org/2020/08/31/helm_daskhub)，它将 JupyterHub 的部署与 Dask Gateway 结合起来。

### Dask on Ray

在 Ray 上部署 Dask 与所有其他选项略有不同，因为它不仅改变了 Dask workers 和任务的调度方式，还改变了 [Dask 对象的存储方式](https://docs.ray.io/en/latest/ray-core/scheduling/memory-management.html#memory)。这可以减少需要存储的相同对象的副本数量，使您能够更高效地使用集群内存。

如果您有可用的 Ray 部署，启用 Dask 可以非常简单，如 Example 12-3 所示。

### Example 12-3\. Dask on Ray

```
import dask

enable_dask_on_ray()
ddf_students = ray.data.dataset.Dataset.to_dask(ray_dataset) 
ddf_students.head()
disable_dask_on_ray()
```

但是，如果您没有现有的 Ray 集群，您仍然需要在某个地方部署 Ray，考虑因素与 Dask 相同。部署 Ray 超出了本书的范围。Ray 的 [production guide](https://docs.ray.io/en/latest/serve/production-guide/index.html) 详细介绍了在 Ray 上的部署，*Scaling Python with Ray* 也是如此。

### Dask on YARN

YARN 是大数据领域流行的集群管理器，以开源以及商业本地部署（Cloudera 等）和云上（例如 Elastic Map Reduce）形式提供。

根据集群的不同，您的 workers 可能比其他类型更短暂，并且当它们再次启动时，其 IP 地址可能不是静态的。您应该确保为您的集群设置实施 Worker - Scheduler 服务发现方法。它可以简单到一个它们读取的共享文件，或者一个更具弹性的 broker。如果没有给出额外参数，Dask workers 将使用 `DASK_SCHEDULER_ADDRESS` 环境变量进行连接。

### Example 12-4\. 使用 Dask-Yarn 和 skein 在 Yarn 上部署 Dask

```
from dask_yarn import YarnCluster
from dask.distributed import Client

# Create a cluster where each worker has two cores and eight GiB of memory
cluster = YarnCluster(
    environment='your_environment.tar.gz',
    worker_vcores=2,
    worker_memory="4GiB")

# Scale out to num_workers such workers
cluster.scale(num_workers)

# Connect to the cluster
client = Client(cluster)
```

### Dask on High-Performance Computing

Dask 获得了庞大的学术和科学用户群，部分原因在于您可以将现有的高性能计算 (HPC) 集群与 Dask 结合使用，无需重写所有代码即可获得易于使用的可扩展科学计算。^(5)

您可以将您的 HPC 账户转变为高性能 Dask 环境，然后从本地机器上的 Jupyter 连接到它。Dask 使用其 `Dask Jobqueue` 库来支持多种 HPC 集群类型，包括：`HTCondor`、`LSF`、`Moab`、`OAR`、`PBS`、`SGE`、`TORQUE`、`DRMAA` 和 `SLURM`。一个单独的库 `Dask-MPI` 支持 MPI 集群。Example 12-5 展示了如何在 `SLURM` 上使用 Dask 的示例。



### 示例 12-5. 使用 job-queue 在 Slurm 上部署 Dask

```
from dask_jobqueue import SLURMCluster
from dask.distributed import Client

cluster = SLURMCluster(
    queue='regular',
    account="slurm_caccount",
    cores=24,
    memory="500 GB"
)
cluster.scale(jobs=SLURM_JOB_COUNT)  # 向 SLURM 请求 N 个作业

client = Client(cluster)

cluster.adapt(minimum_jobs=10, maximum_jobs=100)  # 在 10 到 100 个作业之间自动伸缩
cluster.adapt(maximum_memory="10 TB")  # 或者使用核心/内存限制
```

## 在远程集群中设置 Dask

在集群上使用 Dask 的第一步是在集群中设置你自己的 Python 和 iPython 环境。具体方法因集群管理员的偏好而异。通常，用户经常使用 [virtualenv](https://docs.python.org/3/library/venv.html) 或 [miniconda](https://docs.conda.io/en/latest/miniconda.html) 在用户级别安装相关库。Miniconda 不仅让你更容易使用自己的库，还能让你使用自己版本的 Python。完成后，通过运行 `which python` 或安装并导入一个系统 Python 中没有的库，确保你的 `python` 命令指向用户空间中的 Python 二进制文件。

`dask-jobqueue` 库将你的 Dask 设置和配置转换为提交给 HPC 集群的作业脚本。以下示例启动了一个带有 SLURM 工作节点的集群，其语义与其他 HPC API 类似。`dask-mpi` 使用略有不同的模式，因此请务必参考其文档了解详情。`job_directives_skip` 是一个可选参数，用于在自动生成的作业脚本插入了你的特定集群无法识别的某些命令时忽略错误。`job_script_prologue` 也是一个可选参数，用于指定在每个工作节点启动时运行的 shell 命令。这是确保正确设置 Python 环境或运行集群特定设置脚本的好地方。

###### 提示

确保 HPC 集群规范中工作节点的内存和核心在 `resource_spec` 参数中正确匹配，这些参数是提供给 HPC 系统本身以请求工作节点的。前者用于 Dask 调度器设置其内部参数，后者用于你在 HPC 中请求资源。

HPC 系统通常利用标准以太网网络之上的高性能网络接口，这已成为加速数据移动的关键方式。你可以传递一个可选的 `interface` 参数，如示例所示，以指示 Dask 使用更高带宽的网络。如果你不确定哪些接口可用，请在终端输入 `ifconfig`，它将显示 infiniband（通常是 `ib0`）作为可用网络接口之一。

最后，`cores` 和 `memory` 描述的是每个工作节点的资源，而 `n_workers` 指定你最初要排队多少个作业。你可以在事后伸缩并添加更多工作节点，正如我们在示例中使用 `cluster.scale()` 命令所做的那样。

###### 提示

一些 HPC 系统在表示 1024 进制单位时使用 GB。`dask-jobqueue` 坚持使用正确的 GiB 表示法。1 GB 是 1000³ 字节，而 1 GiB 是 1024³ 字节。学术环境通常使用二进制度量，而商业环境通常选择 SI 单位，因此存在差异。

在新环境中运行 Dask 之前，你应该检查 `dask-jobqueue` 自动生成的作业脚本中是否有不支持的命令。虽然 Dask 的 `JobQueue` 库试图与许多 HPC 系统配合工作，但它可能无法涵盖你机构设置的所有特殊之处。如果你熟悉集群功能，可以通过调用 `print(cluster.job_script())` 发现不支持的命令。你也可以尝试先用有限数量的工作节点运行一个小版本的作业，看看它们在哪里失败。如果发现脚本有任何问题，你应该使用 `job_directives_skip` 参数跳过不支持的组件，如 示例 12-6 所述。

### 示例 12-6. 手动在 HPC 集群上部署

```
from dask_jobqueue import SLURMCluster
from dask.distributed import Client

def create_slurm_clusters(cores, processes, workers, memory="16GB", queue='regular', account="slurm_account", username="mkimmins"):
    cluster = SLURMCluster(
        #确保 walltime 请求在你的特定集群内是合理的
        walltime="04:00:00",
        queue=queue,
        account=account,        
        cores=cores,
        processes=processes,
        memory=memory,
        worker_extra_args=["--resources GPU=1"],
        job_extra=['--gres=gpu:1'],
        job_directives_skip=['--mem', 'another-string'],
        job_script_prologue = ['/your_path/pre_run_script.sh', 'source venv/bin/activate'],
        interface='ib0',
        log_directory='dask_slurm_logs',
        python=f'srun -n 1 -c {processes} python',
        local_directory=f'/dev/{username}',
        death_timeout=300
    )
    cluster.start_workers(workers)
    return cluster

cluster = create_slurm_clusters(cores=4, processes=1, workers=4)
cluster.scale(10)
client = Client(cluster)
```

在更高级的层面，你可以通过更新 Dask JobQueues 的 YAML 文件来控制集群配置，该文件在首次运行时生成并存储在 `/.config/dask/jobqueue.yaml`。`jobqueue` 配置文件包含（已注释掉）许多不同类型集群的默认配置。要开始编辑它，请取消注释你正在使用的集群类型（例如 SLURM），然后你可以更改值以满足你的特定需求。`jobqueue` 配置文件允许你配置通过 Python 构造函数无法使用的额外参数。

如果 Dask 开始内存不足，默认情况下，它会开始将数据写入磁盘（称为溢出到磁盘）。这通常很好，因为我们往往拥有比内存更多的磁盘空间，虽然速度较慢，但不会慢太多。然而，在 HPC 环境中，Dask 可能写入的默认位置可能是网络存储驱动器，其速度将与网络传输数据一样慢。你应该确保 Dask 写入本地存储，你可以询问集群管理员本地临时目录，或使用 `df -h` 查看不同存储设备的映射位置。如果没有本地存储可用，或者太小，你也可以关闭溢出到磁盘功能。在集群上禁用或更改溢出到磁盘的位置都可以在 `~/.config/dask/distributed.yaml` 文件（同样在首次运行时创建）中进行配置。

Dask 还使用文件进行锁定，这在使用共享网络驱动器（在 HPC 集群中很常见）时可能会导致问题。如果有多个工作节点同时工作，它会使用一种锁定机制（阻止另一个进程访问此文件）来协调自身。HPC 上的一些问题可能源于不完整的锁定事务，或由于管理限制无法在磁盘上写入文件。工作节点配置可以切换以禁用此行为。

对于 HPC 用户，你启动的大多数进程都有一个“walltime”，即作业被允许运行的有限时间，之后就会被终止。你可以错开创建工作节点的时间，这样你将始终至少有一个工作节点在运行，形成一个“无限”工作节点循环。或者，你也可以错开工作节点的创建和结束时间，以避免所有工作节点同时结束。示例 12-7 向你展示了如何操作。

### 示例 12-7. 通过自适应伸缩管理 Dask 工作节点



```
from dask_jobqueue import SLURMCluster
from dask import delayed
from dask.distributed import Client

#我们为集群启动设置 4 小时的运行时限
#每个 Dask worker 被告知其运行时间比该时限少 5 分钟，以便 Dask 进行管理
#我们让 worker 在 5 分钟的随机间隔内错开启动和关闭
#部分 worker 可能会终止，但其他 worker 会错开存活，从而避免任务丢失

cluster = SLURMCluster(    
    walltime="04:00:00",
    cores=24,
    processes=6
    memory="8gb",
    #直接传递给 worker 的参数
    worker_extra_args=["--lifetime", "235m", "--lifetime-stagger", "5m"],
    #用于运行批处理提交脚本的解释器路径
    shebang='#!/usr/bin/env zsh',
    #如果使用独立 Python 运行时，可指定其路径
    python='~/miniconda/bin/python'
)

client = Client(cluster)
```
###### 提示

不同的 worker 可能有不同的启动时间，并且包含的数据量也不同，这会影响故障恢复的成本。

虽然 Dask 提供了良好的工具来监控自身行为，但有时 Dask 与你的 HPC 集群（或其他集群）之间的集成可能会中断。如果你怀疑 jobqueue 没有为你的特定集群发送正确的 worker 命令，你可以直接检查`/.config/dask/jobqueue.yaml`文件，或在运行时或 Jupyter 笔记本中通过运行`config.get('jobqueue.yaml')`动态检查。

## 将本地机器与 HPC 集群连接

远程运行 Dask 的一部分是能够连接到服务器以执行任务。如果你想将客户端连接到远程集群、远程运行 Jupyter，或只是访问集群上的 UI，你需要能够连接到远程机器上的某些端口。

###### 警告

另一种选择是让 Dask 绑定到公共 IP 地址，但如果没有严格的防火墙规则，这意味着任何人都可以访问你的 Dask 集群，这很可能不是你的本意。

在 HPC 环境中，你通常已经通过 SSH 连接，因此使用 SSH 端口转发通常是最简单的连接方式。SSH 端口转发允许你将另一台计算机上的端口映射到本地计算机上的端口。^(6) 默认的 Dask 监控端口是 8787，但如果该端口被占用（或你配置了不同的端口），Dask 可能会绑定到不同的端口。Dask 服务器在启动时会打印出它绑定到的端口。要将远程机器上的端口 8787 转发到本地相同的端口，你可以运行`ssh -L localhost:8787:my-awesome-hpc-node.hpc.fake:8787`。你可以使用相同的技术（但使用不同的端口号）来远程运行 Jupyter Lab，或将 Dask 客户端连接到远程调度器。

###### 提示

如果你想让一个进程在远程持续运行（如 jupyterlab），`screen`命令可以是一个很好的方式，让进程在单个会话结束后继续存在。

随着笔记本的广泛普及，一些 HPC 集群提供了特殊工具，使得启动 Jupyter 笔记本更加容易。我们建议查阅你集群管理员的文档，了解如何启动 Jupyter 笔记本，因为操作不当可能会意外造成安全问题。

# Dask JupyterLab 扩展与魔法命令

你可以在 Jupyter 中像使用任何其他库一样运行 Dask，但 Dask 的 JupyterLab 扩展使得在 Dask 作业运行时更容易理解其状态。

## 安装 JupyterLab 扩展

Dask 的 Lab 扩展需要`nodejs`，可以通过`conda install -c conda-forge nodejs`安装。如果你不使用 conda，也可以在 Apple 上使用`brew install node`或在 Ubuntu 上使用`sudo apt install nodejs`安装。

Dask 的 Lab 扩展包名为`dask-labextension`。

安装 Lab 扩展后，它将显示在左侧边栏，带有 Dask 标志，如图 12-1 所示。

![spwd 1201](img/spwd_1201.png)

###### 图 12-1\. 在 jupyterlab 上成功部署的 Dask 实例截图

## 启动集群

从那里你可以启动你的集群。默认情况下，扩展启动一个本地集群，但你可以通过编辑`~/.config/dask`来配置它使用不同的部署选项，包括 Kubernetes。

## 用户界面

如果你使用 Dask 的 Jupyter Lab 扩展（参见图 12-2），它会提供一个指向集群 UI 的链接，并允许你将单个组件拖入 Jupyter 界面。

![spwd 1202](img/spwd_1202.png)

###### 图 12-2\. 使用 jupyter-lab-extension 在 jupyterhub 内显示的 Dask Web UI

jupyter-lab-extension 链接到 Dask Web UI，你也可以通过集群的 repr 获取链接。如果集群链接不起作用/无法访问，你可以尝试安装`jupyter-server-proxy`扩展，以便你可以使用笔记本主机作为[“跳板”主机](https://en.wikipedia.org/wiki/Jump_server)。

## 监控进度

Dask 作业往往需要较长时间运行，否则我们就不必费力去并行化它们。你可以使用`dask.distributed`中的`progress`函数在笔记本内部跟踪你的 futures 的进度（参见图 12-3）。

![spwd 1203](img/spwd_1203.png)

###### 图 12-3\. 在 jupyterhub 中实时监控 Dask 进度

# 理解 Dask 性能

调整你的 Dask 程序涉及理解多个组件的交叉点。你需要理解代码的行为，以及它如何与给定的数据和机器交互。你可以使用 Dask 指标来深入了解其中的大部分内容，但特别是如果你不是代码的创建者，查看程序本身也很重要。

## 分布式计算中的指标

分布式计算需要不断做出决策，并权衡分布式工作负载与本地运行工作的成本和收益的优化。大部分底层决策委托给 Dask 的内部机制。用户仍应监控运行时特性，并在需要时修改代码和配置。

Dask 会自动跟踪相关的计算和运行时指标。你可以利用这些信息来帮助决定如何存储数据，以及指导你将时间重点放在优化代码的哪些方面。

当然，计算的成本不仅仅是计算时间。用户还应考虑通过网络传输数据所花费的时间、worker 内的内存占用、GPU/CPU 利用率以及磁盘 I/O 成本。这些反过来让你理解数据移动和计算流程的更高层次洞察，例如 worker 中有多少内存用于存储尚未传递给下一个计算的先前计算，或者哪个特定函数占用了最多的时间。监控这些可以帮助调整集群和代码，还可以帮助识别你可以改变的新兴计算模式或逻辑瓶颈。

Dask 仪表板提供了许多统计信息和图表来回答这些问题。在这里，我们将介绍几种从性能指标中获取洞察并相应调整 Dask 以获得更好结果的方法。这是一个与你的 Dask 集群在运行时关联的网页。你可以通过本章前面讨论的方法，从本地机器或运行它的远程机器访问它。

## Dask 仪表板

Dask 的仪表板包含许多不同的页面，每个页面都可以帮助理解程序的不同部分。

### 任务流
```



任务流仪表盘提供了每个工作进程及其行为的概览。具体调用的方法以颜色编码显示，你可以通过缩放来检查它们。每一行代表一个工作进程。自定义颜色的条形图表示用户引发的任务，而三种预设的主色则用于指示常见的工作进程任务：工作进程间的数据传输、磁盘读写、序列化与反序列化时间，以及失败的任务。图 12-4 展示了一个计算负载分布在十个工作进程上且负载均衡的示例，没有哪个工作进程完成得特别晚，计算时间分布均匀，网络 IO 开销最小。

![spwd 1204](img/spwd_1204.png)

###### 图 12-4\. 一个工作进程负载均衡的任务流示例

另一方面，图 12-5 展示了计算不均衡的情况。你可以看到计算之间存在大量空白，这意味着工作进程在此期间被阻塞，并未实际进行计算。此外，你还会看到一些工作进程启动较早，而另一些完成较晚，这暗示着任务分配存在一些问题。这可能是由于代码本身存在固有依赖，或者是调优不够优化。更改数据框或数组的分块大小可能会减少这种碎片化。你确实可以看到，当任务在每个工作进程上启动时，它们承担的工作量大致相同，这意味着工作本身仍然分配得相当均衡，分配工作负载带来了良好的回报。这是一个相当刻意设计的示例，因此这个任务只用了几秒钟，但同样的原理也适用于更长、更庞大的工作负载。

![spwd 1205](img/spwd_1205.png)

###### 图 12-5\. 一个包含过多小数据块的任务流示例

### 内存

你可以在“已存储字节”部分监控每个工作进程的内存使用情况，有时也称为“内存压力”^(7)（参见图 12-6）。这些默认以颜色编码，以表示内存压力处于限制内、接近限制、已溢出到磁盘。即使内存使用在限制内，当其接近超过 60~70% 时，你很可能会遇到性能下降。原因是随着内存使用率上升，Python 和 Dask 的内部机制将在后台运行更耗资源的垃圾回收和内存优化任务，以防止其继续上升。

![spwd 1206](img/spwd_1206.png)

###### 图 12-6\. 监控界面中按工作进程显示的内存使用情况

### 任务进度

你可以在图 12-7 的进度条中看到任务完成的汇总视图。执行顺序是从上到下，尽管这并不总是意味着完全顺序执行。条形图的颜色对于调优尤其信息丰富。图 12-7 中 `sum()` 和 `random_sample()` 条形图最右侧的实心灰色表示任务已准备就绪，依赖数据已就绪，但尚未分配给工作进程。加粗的非灰色表示任务已完成，结果数据正等待下一批任务来处理。较浅的非灰色块表示任务已完成，结果数据已移交，并已从内存中清除。你的目标是将实心色块保持在可管理的范围内，以确保充分利用分配的内存。

![spwd 1207](img/spwd_1207.png)

###### 图 12-7\. 按任务汇总的进度监控，涵盖所有工作进程

### 任务图

类似的信息也可以在任务图中查看（参见图 12-8），从单个任务的视角呈现。许多人会熟悉这类类似 MapReduce 的有向无环图。计算顺序从左到右显示，你的任务源自多个并行工作负载，分布在你的工作进程中，最终产生一个结果，在本例中分布在十个工作进程中。此图也是任务依赖关系的精确底层描述。颜色编码也突出了每个工作和数据在计算生命周期中所处的位置。通过观察此图，你可以了解哪些任务是瓶颈，并可能找到优化代码的切入点。

![spwd 1208](img/spwd_1208.png)

###### 图 12-8\. 一个任务图示例，显示了每个任务的颜色编码状态、其前置和后续任务

“工作进程”选项卡允许你查看实时 CPU、内存、磁盘 IO 等信息（参见图 12-9）。如果你怀疑工作进程内存或磁盘空间不足，监控此选项卡会很有用。一些解决方法包括为工作进程分配更多内存，或为数据选择不同的分块大小或方法。

![spwd 1209](img/spwd_1209.png)

###### 图 12-9\. 一个包含 10 个工作进程的 Dask 集群的工作进程监控选项卡

图 12-10 展示了工作进程事件监控。Dask 的分布式调度器运行在一个称为事件循环的循环上，该循环管理所有待调度的任务以及工作进程，管理计算的执行、通信和状态。`event_loop_interval` 指标衡量的是每个工作进程此循环迭代之间的平均时间。时间越短，意味着调度器为该工作进程执行管理任务所花的时间越少。如果此值变高，可能意味着多种情况，包括网络配置不佳、资源争用、通信开销过高。如果此值持续偏高，你可能需要检查是否有足够的计算资源，并考虑为每个工作进程分配更大的资源，或将数据重新分块为更小的部分。

![spwd 1210](img/spwd_1210.png)

###### 图 12-10\. 一个 Dask 集群的工作进程事件监控选项卡

“系统”选项卡允许你跟踪 CPU、内存、网络带宽和文件描述符。CPU 和内存易于理解。如果你的任务需要大量数据传输，高性能计算用户会密切关注网络带宽。这里的文件描述符跟踪系统同时打开的输入和输出资源数量。这包括实际打开用于读/写的文件，也包括用于机器间通信的网络套接字。系统可以同时打开的描述符数量是有限的，因此一个非常复杂的任务或一个打开大量连接、卡住且不关闭的泄漏型工作负载可能会造成麻烦。类似于内存泄漏，随着时间的推移，这可能导致性能问题。

“分析”选项卡允许你在聚合级别查看执行代码所花费的时间，精确到具体的函数调用。这有助于识别造成瓶颈的任务。图 12-11 展示了一个任务持续时间直方图，它提供了每个任务及其所需所有子例程的细粒度视图及其运行时间。这可以帮助快速识别出持续时间比其他任务长的任务。

![spwd 1211](img/spwd_1211.png)

###### 图 12-11\. 一个 Dask 任务的任务持续时间直方图

###### 提示

你可以通过 `dask` 客户端配置中的 `distributed.client.scheduler-info-interval` 参数来更改日志记录间隔。

## 保存和共享 Dask 指标/性能日志

你可以通过仪表盘实时监控 Dask，但一旦关闭集群，它就会消失。你可以保存 HTML 页面，也可以将指标导出为数据框本身，并编写自定义代码来处理指标（参见示例 12-8）。



你可以为任何计算块手动生成性能报告，而无需保存整个运行时报告，只需使用以下代码块。任何在 `performance_report("filename")` 中传递的计算都将保存到该文件中。请注意，这需要在底层安装 Bokeh。

对于更繁重的使用场景，你可以将 Dask 与 Prometheus（流行的 Python 指标和告警工具）结合使用。这要求你已部署 Prometheus。然后通过 Prometheus，你可以连接其他工具，如 Grafana 用于可视化，或 Pagerduty 用于告警。

### 示例 12-8. 生成并保存 Dask 仪表板到文件

```python
from dask.distributed import performance_report

with performance_report(filename="computation_report.html"):
    gnarl = da.random.beta(1,2, size=(10000, 10000, 10), chunks=(1000,1000,5))
    x = da.random.random((10000, 10000, 10), chunks=(1000, 1000, 5))
    y = (da.arccos(x)*gnarl).sum(axis=(1,2))
    y.compute()
```

Dask 的分布式调度器以任务流对象的形式提供指标信息，而无需使用 UI 本身。你可以直接从 Dask 访问任务流 UI 选项卡中的信息，甚至可以细化到你希望进行性能分析的代码行级别。示例 12-9 演示了如何使用任务流，然后从中提取一些统计数据到一个小型 pandas DataFrame 中，以便进一步分析和共享。

### 示例 12-9. 使用任务流生成和计算 Dask 的运行时统计信息

```python
from dask.distributed import get_task_stream

with get_task_stream() as ts:
    gnarl = da.random.beta(1,2, size=(100, 100, 10), chunks=(100,100,5))
    x = da.random.random((100, 100, 10), chunks=(100, 100, 5))
    y = (da.arccos(x)*gnarl).sum(axis=(1,2))
    y.compute()
history = ts.data

#display the task stream data as dataframe
history_frame = pd.DataFrame(history, columns = ['worker','status','nbytes', 'thread', 'type', 'typename', 'metadata', 'startstops', 'key'])

#plot task stream
ts.figure
```

## 高级诊断

你可以使用 `dask.distributed.diagnostics` 类插入自定义指标。其中一个函数是 `MemorySampler` 上下文管理器。当你在 `ms.sample()` 中运行 Dask 代码时，它会记录集群上的详细内存使用情况。示例 12-10 虽然有些刻意，但展示了如何在两种不同的集群配置上运行相同的计算，然后绘图比较这两种不同的环境配置。

### 示例 12-10. 为你的代码插入内存采样器

```python
from distributed.diagnostics import MemorySampler
from dask_kubernetes import KubeCluster
from distributed import Client

cluster = KubeCluster()
client = Client(cluster)

ms = MemorySampler()

#some gnarly compute
gnarl = da.random.beta(1,2, size=(100, 100, 10), chunks=(100,100,5))
x = da.random.random((100, 100, 10), chunks=(100, 100, 5))
y = (da.arccos(x)*gnarl).sum(axis=(1,2))

with ms.sample("memory without adaptive clusters"):
    y.compute()

#enable adaptive scaling
cluster.adapt(minimum=0, maximum=100) 

with ms.sample("memory with adaptive clusters"):
    y.compute()

#plot the differences
ms.plot(align=True, grid=True)
```

# 扩展与调试最佳实践

在此，我们讨论在分布式集群环境中运行代码时，一些常见且容易被忽视的问题和注意事项。

## 手动扩展

如果你的集群管理器支持，你可以通过调用 `scale` 并指定所需的 worker 数量来增加或减少 worker 数量。你也可以指定 Dask 调度器等待，直到分配了请求的 worker 数量，然后使用 `client.wait_for_workers(n_workers)` 命令继续计算。这对于训练某些机器学习模型可能很有用。

## 自适应/自动扩展

我们在前面的章节中简要介绍了自适应扩展。你可以通过在 Dask 客户端上调用 `adapt()` 来启用集群的自动/自适应扩展。调度器会分析计算，并调用 scale 命令来添加或移除 worker。Dask 的每种集群类型，如 `KubeCluster`、`PBSCluster`、`LocalClusters` 等，都是处理实际请求、扩展和缩减 worker 的集群类。如果你在自适应扩展时遇到问题，其中一个检查点是确保你的 Dask 正确地从集群管理器请求资源。当然，要使 Dask 的自动扩展工作，你必须能够在运行作业的集群（无论是 HPC、托管云等）内扩展自己的资源分配。我们已经在前面的内存采样器示例中介绍了自适应扩展。请参考该示例获取代码片段。

## 持久化和删除高成本数据

一些中间结果可能在代码执行的后续部分中使用，但不是在紧接其后。在这些情况下，Dask 可能会删除数据，而没有意识到后续还需要它，最终导致你需要进行另一轮高成本的计算。如果你识别出这种模式，可以使用 `.persist()` 命令。使用此命令时，你还应该使用 Python 内置的 `del` 命令，以确保在不再需要时将其移除。

## Dask Nanny

Dask Nanny 是一个管理 worker 的进程。它的职责是防止 worker 超出其资源限制，导致不可恢复的机器状态。它持续监控 worker 的 CPU 和内存使用情况，并触发内存清理、压缩。如果 worker 进入不良状态，它会自动重启 worker 并尝试恢复之前的状态。

如果一个包含计算密集型任务和大量数据的 worker 因某种原因丢失，可能会出现复杂情况。Nanny 会重启 worker，并尝试重新执行导致该点的工作。在此期间，其他 worker 也会保留其正在处理的其他数据，导致内存使用量激增。补救策略各不相同，包括禁用 nanny、修改分块大小、worker 大小等。如果这种情况经常发生，你应该考虑持久化或将该数据写入磁盘。^8

如果你看到诸如“Worker exceeded 95% memory budget. Restarting”之类的错误消息，很可能就是由此引起的。它是负责启动、监控、终止和重启 worker 的类。这个内存比例以及溢出位置可以在 `distributed.yaml` 配置文件中设置。HPC 用户可以关闭 Nanny 的内存监控，如果系统本身有自己的内存管理策略。如果系统也会重启被终止的作业，你可以使用“--no-nanny”选项关闭 nanny。

## Worker 内存管理

默认行为是当 worker 的内存使用率达到约 60% 时，它开始将一些数据发送到磁盘。超过 80% 时，它停止分配新数据。达到 95% 时，worker 会被预先终止，以避免 OOM（内存不足）。这意味着在你的 worker 内存使用超过 60% 后，性能会下降，通常最佳实践是保持较低的内存压力。

高级用户可以使用 Active Memory Manager，这是一个守护进程，它从集群的整体视角优化 worker 的内存使用。你给这个管理器一个特定的优化目标，例如减少集群内相同数据的复制，或者 `retire_workers`（一个特殊的高级用例，当 worker 被退役时，将内存从一个 worker 转移到另一个），或其他自定义策略。在某些情况下，对于相同的任务，它显示出高达 20% 的内存使用量减少。^9

## 集群规模调整

自动/自适应扩展解决了“多少个”worker 的问题，但没有解决每个 worker 应该“多大”的问题。话虽如此，以下是一些通用的经验法则：

*   调试时使用较小的 worker 大小，除非你预期 bug 是由于 worker 数量过多导致的。




*   根据输入数据大小和使用的 worker 数量来评估 worker 内存分配。

*   数据中的 chunk 数量应大致与 worker 数量匹配。worker 数量少于 chunk 数量会导致部分 chunk 在第一轮计算完成前无法被处理，从而增加中间数据的内存占用。反之，worker 数量多于 chunk 数量则会导致 worker 空闲。

*   如果可以选择更高的 worker 数量和更小的单个 worker 内存（与更少的 worker 数量和更大的单个 worker 内存相比），请分析数据的 chunk 大小。该 chunk 必须能放入一个 worker 中并留有计算空间，这决定了 worker 所需的最小内存。

调整机器规模可能成为一项永无止境的任务，因此了解对你的目的而言什么是“足够好”非常重要。

## 重新审视分块

我们在前面的章节中简要介绍了 chunk 和 chunk 大小。现在我们将其扩展到集群规模。Chunk 大小和 worker 大小是 Dask 功能的核心，因为它在其基于任务图的执行模型中使用了块级视图来处理计算和数据。这是决定分布式计算如何工作的关键参数。在使用 Dask 和其他分布式系统时，我们发现这是在调整此类大型机器的旋钮和拨盘时需要牢记的基本理念之一。

对于给定的 worker 硬件配置和你正在进行的计算，chunk 大小会有一个最佳点，而用户的任务就是设置这个大小。找到确切的数字可能没有用，但大致了解哪种配置可能给你带来最佳结果，可以产生巨大的差异。

分块的关键思想是在通信开销的代价下平衡计算和存储。在一个极端，你有单机数据工程，数据在一个 Pandas dataframe 中，或者你有一个没有分区的单个 Dask dataframe。通信成本不高，因为所有通信都发生在你的 RAM 和 GPU 或 CPU 之间，数据通过单个计算机的主板移动。随着数据大小的增长，这种整体块将不再适用，你会遇到内存不足错误，丢失所有先前的内存计算。因此，你会使用像 Dask 这样的分布式系统。

在另一个极端，一个非常分散的数据集，具有小的 chunk 大小，分布在通过以太网电缆连接的多台机器上，由于通信开销增长，协同工作会变慢，甚至可能超出调度器处理通信、收集和协调的能力。保持两种极端之间的平衡，了解哪个问题需要哪个工具，是现代分布式数据工程的一项基本工作。

## 避免重新分块

当将多个数据流管道化到一个作业中时，你可能有两个数据集，具有两个不同的 chunk 大小，即使它们的数据维度匹配。在运行时，Dask 将不得不重新分块其中一个数据以匹配另一个数据的 chunk 大小。在运行时这样做可能代价高昂且内存效率低下。如果发现这一点，你可以考虑在将数据摄入你的作业之前，使用一个单独的作业进行重新分块。

# 计划作业

有许多不同的系统可以让你的作业按计划运行。这个计划可以是周期性和基于时间的，也可以由上游事件（如数据可用）触发。流行的作业调度工具包括 Apache Airflow、Flyte、Argo、GitHub Actions 和 Kubeflow。^(10) Airflow 和 Flyte 都内置了对 Dask 的支持，这可以简化计划任务的运行，因此我们认为它们都是计划 Dask 作业的绝佳选择。内置的运算符使跟踪故障更容易，这很重要，因为对过时数据采取行动可能与对错误数据采取行动一样糟糕。

我们也经常看到人们使用 unix crontabs 和 schtasks，但我们不建议这样做，因为它们在单台机器上运行，并且需要大量的额外工作。

###### 提示

对于在 Kubernetes 上的计划作业，你也可以让你的调度器创建一个 [DaskJob 资源](https://kubernetes.dask.org/en/latest/operator_resources.html#daskjob)，它将在集群内运行你的 Dask 程序。

在 附录 A 中，你将了解测试和验证的详细信息，这对于计划和自动化作业尤其重要，因为没有时间进行手动检查。

# 部署监控

与许多其他分布式库一样，Dask 提供日志，你可以配置 Dask 日志发送到存储系统。方法因部署环境而异，如果你使用 Jupyter。

一种通用方法是通过 Dask 客户端上的 `get_worker_logs()` 和 `get_scheduler_logs()` 获取 worker 和调度器日志。你可以指定特定的主题，并仅记录/读取相关主题。示例 12-11 展示了如何记录和读取自定义主题。

### 示例 12-11\. 按主题记录日志的基本示例

```
from dask.distributed import Client

client = Client()
client.log_event(topic = "custom_events", msg = "hello world")
client.get_events("custom_events")
```

你不仅限于记录字符串，你还可以记录结构化事件。这对于性能分析或任何日志消息可能被可视化而不是由人类单独查看的情况特别有用。在 示例 12-12 中，我们使用一个分布式 softmax 函数来实现这一点，记录事件，并在客户端检索它们。

### 示例 12-12\. 在 worker 上进行结构化日志记录

```
from dask.distributed import Client, LocalCluster

client = Client(cluster)  # Connect to distributed cluster and override default

d = {'x': [3.0, 1.0, 0.2], 'y': [2.0, 0.5, 0.1], 'z': [1.0, 0.2, 0.4]}
scores_df = dd.from_pandas(pd.DataFrame(data=d), npartitions=1)

def compute_softmax(partition, axis = 0):
    """ computes the softmax of the logits
    :param logits: the vector to compute the softmax over
    :param axis: the axis we are summing over
    :return: the softmax of the vector
    """
    if partition.empty:
        return
    import timeit
    x = partition[['x', 'y', 'z']].values.tolist()
    start = timeit.default_timer()
    axis = 0
    e = np.exp(x - np.max(x))
    ret = e / np.sum(e, axis=axis)
    stop = timeit.default_timer()
    # partition.log_event("softmax", {"start": start, "x": x, "stop": stop})
    dask.distributed.get_worker().log_event("softmax", {"start": start, "input": x, "stop": stop})
    return ret

scores_df.apply(compute_softmax, axis=1, meta=object).compute()
client.get_events("softmax")
```

# 结论

在本章中，你已经了解了 Dask Distributed 的各种部署选项，从商品云到高性能计算基础设施。你还了解了 Jupyter magics，以简化对远程部署信息的访问。根据我们的经验，Kubernetes 上的 Dask 和 Kubernetes 上的 Ray 上的 Dask 提供了我们所需的灵活性。你关于如何部署 Dask 的决定可能不同，特别是如果你在一个拥有现有集群部署的大型机构中工作。大多数部署选项在 [“部署 Dask 指南”](https://docs.dask.org/en/stable/deploying.html) 中有详细介绍，但 Dask on Ray 除外，它在 [Ray 文档](https://docs.ray.io/en/latest/data/dask-on-ray.html) 中有介绍。




你还学习了运行分布式工作时的运行时考量和需要跟踪的指标，以及 Dask 仪表板中用于实现此目的的各种工具，这些工具通过更高级的用户自定义指标生成得到了扩展。利用这些指标，你学习了调优 Dask 分布式集群、故障排除的概念基础，以及它与 Dask 和分布式计算基本设计原理的关系。

^(1) 我们（目前）不为云提供商工作，所以如果它能在你的笔记本电脑上运行，那就再好不过了。只是记得使用版本控制。不过如果可能的话，将其放在服务器上可以是一个有用的练习，用于捕获依赖项并确保你的生产环境能够承受笔记本电脑丢失的风险。

^(2) PEP20 保持乐观

^(3) 注意这会安装 "Helm 3.X"。与 Python3 类似，Helm 3 相比 Helm2 有[大量破坏性变更](https://helm.sh/docs/topics/v2_v3_migration/)，因此当你阅读文档（或安装软件包）时，请确保它引用的是当前的主要版本。

^(4) 混合工作节点类型；参见 Dask 文档中的 ["Worker Resources"](https://distributed.dask.org/en/stable/resources.html) 和博客文章 ["How to Run Different Worker Types with the Dask Helm Chart"](https://www.dask.org/blog/how-to-run-different-worker-types-with-the-dask-helm-chart)。

^(5) 在某些方面，HPC 和集群管理器是同一事物的不同名称，集群管理器源于工业界，而 HPC 源于研究领域。HPC 集群倾向于拥有并使用共享网络存储，这在工业界并不常见。

^(6) 你也可以运行一个 SSH socks 代理，这使得访问 HPC 集群内的其他服务器变得容易，但需要更改你的浏览器配置（并且不适用于 Dask 客户端）。

^(7) 你可以将内存想象成一个我们正在充气的气球，随着压力增大，出现问题的可能性也更高。我们承认这个比喻有点牵强。

^(8) 有一个旋钮可以用来控制前置任务完成的速度。有时运行所有简单任务太快，最终可能会导致大量中间数据堆积，供后续步骤处理，从而导致不理想的高内存饱和度。有关更多信息，请查看与 `distributed.scheduler.worker-saturation` 相关的文档。

^(9) 你可以在 Dask 的[文档](https://distributed.dask.org/en/latest/active_memory_manager.html)中找到更多相关信息。

^(10) Holden 是 [*Kubeflow for Machine Learning*](https://learning.oreilly.com/library/view/kubeflow-for-machine/9781492050117/) (O’Reilly) 的合著者，因此她在这里有偏见。

# 附录 A. Dask 用户的关键系统概念

我们在本书中根据需要简要介绍了一些分布式系统概念，但当你准备独立开展工作时，回顾一下 Dask 所基于的一些核心概念是个好主意。在本附录中，你将了解更多关于 Dask 中使用的关键原理，以及它们如何影响你在 Dask 之上编写的代码。

# 测试

测试是数据科学和数据工程中经常被忽视的部分。我们的一些工具，如 SQL 和 Jupyter notebooks，并不鼓励或使测试变得容易——但这并不能免除我们测试代码的责任。数据隐私问题可能增加另一层挑战，我们不想存储用户数据用于测试，这要求我们努力创建“假”数据进行测试，或者将代码分解成不需要用户数据的可测试组件。

## 手动测试

我们在编写软件或数据工具时通常会执行某种形式的手动测试。这可以包括简单地运行工具并“目测”结果，看看它们是否“看起来”合理。手动测试耗时且无法自动重复，因此虽然在开发期间很有用，但对于长期项目来说是不够的。

## 单元测试

单元测试是指测试代码的单个“单元”，而不是整个系统。这要求你的代码被组织成不同的单元，比如模块或函数。虽然这在 notebooks 中不太常见，但我们认为为了可测试性而构建代码是一个值得遵循的好习惯。

为 notebooks 编写单元测试可能具有挑战性，doctests 稍微容易一些，可以内联在 notebook 中。如果你想使用传统的单元测试库，[ipython-unittest magics](https://github.com/JoaoFelipe/ipython-unittest) 允许你将单元测试内联在 notebook 中。

## 集成测试

集成测试是指测试系统的不同部分如何协同工作。集成测试通常更接近代码的“真实”使用场景，但可能更复杂，因为它涉及设置其他系统进行测试。你可以（在一定程度上）使用一些相同的库进行集成测试，但这些测试往往涉及更多的设置和拆卸工作。^(1) 集成测试也更容易出现“不稳定”的情况，因为在开始测试之前确保软件所需的所有不同组件都存在于测试环境中可能具有挑战性。

## 测试驱动开发

测试驱动开发涉及获取代码的需求或期望，编写测试，然后编写代码。对于数据科学管道，这通常可以通过创建一个样本输入（有时称为黄金集）并写出你期望的输出来完成。测试驱动开发可能很复杂，尤其是在集成多个数据源时。

虽然你不需要使用测试驱动开发，但我们认为在开发数据管道的同时编写测试很重要。虽然在开发后添加的测试比没有测试要好，但根据我们的经验，你在开发期间拥有的上下文有助于你创建更好的测试（并尽早验证你的假设）。

## 属性测试

属性测试是解决测试数据挑战的一个潜在好方案，这些挑战涉及创建能覆盖代码可能出错的所有边缘情况的数据。你不是编写传统的“对于输入 A，期望结果 B”，而是指定属性，例如“如果我们有 0 个客户，我们应该有 0 笔销售”或“对于所有（有效的）客户，在此管道之后他们应该有一个欺诈评分”。

Python 中最流行的属性测试库是 [Hypothesis](https://hypothesis.readthedocs.io/en/latest/)。

## 使用 Notebooks

测试 notebooks 是痛苦的，考虑到它们的巨大流行度，这很不幸。通常，你可以将测试放在 notebook 之外，这允许你使用现有的 Python 测试库，或者尝试将其放在 notebook 内部。

## Notebook 外部测试

“传统”选项（除了忽略它之外）是将你想要测试的代码部分重构为单独的“常规”python 文件，并使用“常规”测试库进行测试。虽然部分重构可能很痛苦，但重写为更可测试的组件也可以为调试带来好处。




[testbook 项目](https://testbook.readthedocs.io/en/latest/)是重构的一种替代方案，它采用了一种有趣的方法，允许你在笔记本之外编写测试，并且不要求你放弃使用笔记本。相反，你使用库的装饰器来注解测试，例如 `@testbook('untitled_7.ipynb', execute=True)`，这将在执行测试之前导入并执行笔记本。你还可以控制笔记本的哪些部分被执行，但这种部分执行可能很脆弱，容易在更新时出错。

## 在笔记本中测试：内联断言

有些人喜欢在他们的笔记本中使用内联断言作为一种测试形式。在这种情况下，如果某些内容失败（例如，断言应该有一些客户），笔记本的其余部分将不会运行。虽然我们认为拥有内联断言很棒，但我们不认为它是传统测试的替代品。

# 数据和输出验证

虽然良好的测试可以捕获许多问题，但有时现实世界比我们所能想象的更具创造性，我们的代码仍然会失败。在许多情况下，最坏的情况是我们的程序失败并产生不正确的输出，而我们不知道它是不正确的，然后我们（或其他人）根据其结果采取行动。验证试图在我们的工作失败时通知我们，以便我们可以在其他人采取行动之前采取行动。在许多方面，这就像在提交学期论文之前运行拼写检查——如果有几个错误还可以，但如果一切都是红色的，那么最好仔细检查一下。根据你的工作内容，如何验证它会有所不同。

有许多不同的工具可以用来验证你的 Dask 作业的输出，当然也包括 Dask 本身。一些工具，如 [TFX 的数据验证](https://www.tensorflow.org/tfx/data_validation/get_started)，试图比较先前版本的统计相似性和模式变化。^(2) [Pydantic](https://docs.pydantic.dev/) 相对较新，但具有 Dask 集成，并且在类型和模式验证方面表现出色。你还可以使用其 Hypothesis 组件（与 Python 的 Hypothesis 不同）进行更复杂的统计断言。

机器学习模型在不影响用户的情况下可能更难验证，但统计技术仍然可以提供帮助（以及增量部署）。由于机器学习模型是从数据中产生的，一个良好的（部分）步骤可以是验证数据。

思考你的管道失败可能带来的影响是有用的，例如，你可能希望花更多时间验证一个确定临床试验中药物剂量的管道，而不是一个预测你的广告哪个版本最成功的作业。^(3)

# 对等网络与集中式分布式

即使在分布式系统内部，也存在不同层次的“分布式”。^(4) Dask 是一个“集中式”分布式系统，其中有一个静态的领导者节点负责各种任务和工人之间的协调。在更分布式的系统中，没有静态的领导者节点，如果头节点消失，其余的对等节点可以选举一个新的头节点，就像 Zookeeper 一样。在更加分布式的系统中，头节点和集群中的所有节点之间没有区别，所有节点在功能上都是平等的（从软件角度来看，硬件可能不同）。

集中式分布式系统往往更快，但在扩展性和集中式组件故障方面的挑战会更早遇到限制。

# 并行方法

有许多不同的方法来分割我们的工作，在本书中，我们主要研究了任务并行和数据并行。

## 任务并行

Dask delayed 和 Python 的 multiprocessing 都代表了任务并行。使用任务并行，你不受限于执行相同的代码。任务并行提供了最大的灵活性，但需要对你的代码进行更多更改才能利用它。

## 数据并行

数据并行指的是将相同的操作并行运行在数据的不同块（或分区）上。这是对数据帧和数组进行操作的一种美妙技术。数据并行依赖于分区来分割工作。我们在数据帧章节中详细介绍了分区。

### 洗牌与窄变换与宽变换

窄变换（或没有任何聚合或洗牌的数据并行）通常比涉及洗牌或聚合的“宽”变换快得多。虽然这个术语借鉴自 Spark 社区，但这种区别（以及对容错的影响）也适用于 Dask 的数据并行操作。

### 局限性

数据并行不太适合许多不同类型的工作。即使在处理数据问题时；它也不太适合做许多不同的事情（非均匀计算）。数据并行通常不太适合对少量数据进行计算，例如模型服务，你可能需要一次评估单个请求。

## 负载均衡

负载均衡是看待并行性的另一种方式，其中系统（或系统）将请求（或任务）路由到不同的服务器。负载均衡可以从基本的，如轮询，到“智能”的，利用关于工人/服务器的相对负载、资源和数据的信息来调度任务。负载均衡越复杂，负载均衡器需要做的工作就越多。在 Dask 中，所有这些负载均衡都是集中处理的，这要求头节点对大多数工人的状态有相对完整的视图，以便智能地分配任务。

在另一个极端，“简单”的负载均衡，一些系统如基于 DNS 轮询的负载均衡（在 Dask 中未使用）没有任何关于系统负载的信息，只是选择“下一个”节点。当任务（或请求）的复杂性大致相等时，基于轮询的负载均衡可以很好地工作。这种技术最常用于处理 Web 请求或外部 API 请求，你对发出请求的客户端没有太多控制权。你最有可能在模型服务中看到这一点，例如翻译文本或预测欺诈交易。

# 网络容错和 CAP 定理

如果你搜索“分布式计算概念”，你很可能会遇到 CAP 定理。CAP 定理与分布式数据存储最相关，但无论怎样理解它都很有用。CAP 定理指出，我们无法构建一个既一致、可用又分区容错的分布式系统。分区可能由硬件故障引起，或者更常见的是网络链路过载。

Dask 本身已经做出了不进行分区容错的权衡；网络分区的哪一边拥有“领导者”，哪一边就继续运行，而另一边则无法继续。

理解这如何应用于你从 Dask 访问的资源很重要。例如，你可能会发现自己处于网络分区导致 Dask 无法写入其输出的情况。或者，在我们看来更糟糕的是，它可能导致你从 Dask 存储的数据被丢弃的情况。^(5)

Kyle Kingsbury 的 [Jepsen 项目](https://jepsen.io/) 是我们所知的测试分布式存储和查询系统的最佳项目之一。

# 递归（尾递归和其他）

递归指的是调用自身（直接或间接）的函数。当它是间接的，它被称为*协同递归*，而返回最终值的递归函数被称为*尾递归*。^(6) 尾递归函数类似于循环，有时语言可以将尾递归调用转换为循环或映射。




在无法优化递归的语言中，递归函数有时会被避免使用，因为调用函数存在开销。因此，用户会尝试使用循环来表达递归逻辑。

过度的非优化递归可能导致堆栈溢出错误。在 C、Java、C++等语言中，栈内存与主内存（也称为堆内存）是分开分配的。在 Python 中，递归深度由`setrecursionlimit`控制。Python 提供了一个[尾递归注解](https://chrispenner.ca/posts/python-tail-recursion)，你可以用它来帮助优化这些递归调用。

在 Dask 中，虽然递归调用没有完全相同的栈问题，但过度的递归可能是导致“头”节点负载的原因之一。这是因为调度递归调用必须经过头节点，而过多的递归函数会在遇到任何栈大小问题之前，就导致 Dask 的调度器变慢。

# 版本控制与分支：代码与数据

版本控制是一个重要的计算机科学概念，它可以应用于代码和数据。理想情况下，版本控制使得撤销错误、回退到早期版本或同时探索多个方向变得容易。我们生产的许多项目都是代码和数据的组合，为了真正实现快速回滚和支持实验的目标，你需要对代码和数据都进行版本控制。

源代码的版本控制工具已经存在很长时间了。对于代码，[Git](https://git-scm.com/)已成为使用最广泛的开源版本控制系统，超越了 Subversion、并发版本系统等工具。

虽然彻底理解 Git 可能非常复杂，^(7) 但对于常见用途，有几个[核心命令](https://git-scm.com/docs/giteveryday)通常足以应对大多数使用场景。教授 Git 超出了本附录的范围，但有许多资源，包括 Raju Gandhi（O'Reilly）的[*Head First Git*](https://learning.oreilly.com/library/view/head-first-git/9781492092506/)和 Julia Evans 的*Oh Shit Git*，以及免费的在线资源。

不幸的是，软件版本控制工具目前与 Notebook 的集成体验并不理想，通常需要像[ReviewNB](https://www.reviewnb.com/)这样的额外工具才能使更改易于理解。

现在一个自然的问题是，你能用与软件相同的工具来对数据进行版本控制吗？有时可以，前提是你的数据足够小且不包含任何个人信息，使用源代码控制来管理数据可能是可以的。然而，软件通常以文本形式存储，并且通常比你的数据小得多，许多源代码控制工具在文件开始超过几 10MB 时就无法正常工作。

相反，像[LakeFS](https://lakefs.io/)这样的工具在现有的外部数据存储（例如 S3、HDFS、Iceberg、Delta）之上添加了类似 Git 的版本控制语义。^(8) 另一个选择是手动复制你的表，但我们发现这会导致命名 notebook 和 word 文档时出现熟悉的“-final2-真的最终版”问题。

# 隔离与嘈杂的邻居

到目前为止，我们讨论了在能够拥有自己的 Python 包的上下文中的隔离，但还有更多种类的隔离。其他一些隔离级别包括 CPU、GPU、内存和网络。^(9) 许多集群管理器不提供完全的隔离——这意味着如果你的任务被调度到“错误”的节点上，它们可能会有糟糕的性能。一个常见的解决方案是请求与整个节点资源量相当的资源，以避免其他作业与你的作业一起被调度。

严格的隔离也可能有缺点，特别是如果它们不支持“突发”。没有突发的严格隔离可能导致资源“浪费”，但对于关键任务的工作流来说，这通常是权衡的结果。

# 机器容错性

容错性是分布式计算中的一个关键概念，因为你添加的计算机越多，任何给定计算机发生故障的概率就越高。在一些较小的 Dask 部署中，机器容错性不那么重要，所以如果你只在本地模式下运行 Dask，或者在你放在桌子下的大约 3 台计算机上运行，你可能可以跳过这一节。^(10)

Dask 的核心容错方法是“重新计算”丢失的数据。这是许多现代数据并行系统选择的方法，因为故障并不常见，所以让没有故障的情况快速运行是优先事项。^(11)

重要的是要考虑 Dask 的容错性，以及 Dask 所连接的组件中可能出现的故障情况。虽然重新计算是分布式计算的一种好方法，但分布式存储有不同的权衡。

Dask 在故障时重新计算的方法意味着 Dask 用于计算的数据仍然存在，以便在需要时重新加载。在大多数系统中，情况会是这样，但在一些流式系统中，你可能需要配置更长的 TTL 或在之上设置缓冲区，以提供 Dask 所需的可靠性。另外，如果你部署自己的存储层，例如 minio，重要的是以最小化数据丢失的方式进行部署。

Dask 的容错性不扩展到“领导者”节点。对此的一个部分解决方案通常称为高可用性，即 Dask 外部的一个系统监控并重启你的 Dask 领导者节点。

容错技术通常也用于缩减规模时，因为两者都涉及节点的丢失。

# 可扩展性（向上和向下）

可扩展性是指分布式系统扩展以处理更大问题的能力，以及有时被忽视的在需求减少时缩减规模的能力（例如研究生们睡觉之后）。在计算机科学中，我们通常将可扩展性分为“水平”或“垂直”。水平扩展是指添加更多计算机，而垂直扩展是指使用更大的计算机。

另一个重要的考虑是“自动”与“手动”扩展。在自动扩展中，执行引擎（在我们的例子中是 Dask）将为我们扩展资源。Dask 的自动扩展器将在需要时通过添加工作节点来水平扩展（前提是部署支持）。要垂直扩展，你可以向 Dask 的自动扩展器添加更大的实例类型，并在作业中请求这些资源。

###### 注意

在某种程度上，Dask 的任务“窃取”可以被视为一种自动垂直扩展的形式。如果一个节点无法处理（或特别慢）一个任务，那么另一个 Dask 工作节点可以“窃取”该任务。实际上，除非你调度一个请求这些资源的任务，否则自动扩展器不会分配更高资源的节点。

# 缓存、内存、磁盘和网络：性能如何变化

Dask 作业通常是数据密集型的，将数据传输到 CPU（或 GPU）的成本可能对性能产生很大影响。CPU 缓存通常比从内存读取快一个数量级以上。从 SSD 读取数据大约比内存慢 4 倍，在数据中心内发送数据可能慢约 10 倍。^(12) CPU 缓存通常只能包含少量元素。

从 RAM（甚至更糟的磁盘/网络）传输数据可能导致 CPU“停顿”或无法执行任何有用的工作。这使得“链式”操作尤为重要。

[Computers Are Fast 网站](https://computers-are-fast.github.io/)通过实际代码很好地说明了这些性能影响。

# 哈希



哈希不仅是 Dask 的重要组成部分，也是计算机科学中的重要技术。Dask 使用哈希将复杂数据类型转换为整数，从而将数据分配到正确的分区。哈希通常是一种“单向”操作，它将较大的键空间嵌入到较小的键空间中。对于许多操作（如将数据分配到正确的分区），你需要哈希算法足够快。然而，对于假名化和密码等任务，你会故意选择较慢的哈希算法，并经常增加迭代次数以增加破解难度。选择正确的哈希算法以匹配你的目的非常重要，因为不同的行为在一个用例中可能是特性，在另一个用例中则可能是缺陷。

# 数据局部性

对于简单计算，数据传输成本可能很快超过数据计算成本。在可能的情况下，在已有数据的节点上调度任务通常要快得多，因为任务必须被调度到某个地方（例如，无论如何你都要支付复制任务的网络成本），但如果你将任务放在正确的位置，就可以避免移动数据。网络复制通常也比磁盘复制慢。

Dask 允许你在`client.submit`中使用`workers=`指定所需的工作者。此外，如果你的数据需要在各处访问，你可以通过添加`broadcast=True`来广播它，而不是进行常规的 scatter 操作，这样所有工作者都会拥有集合的完整副本。

# 精确一次与至少一次

在大多数软件开发中，“精确一次”的概念是如此理所当然，以至于我们甚至不认为它是一个要求。例如，对银行账户的重复借记或贷记可能是灾难性的。Dask 中的精确一次执行需要使用外部系统，因为 Dask 的容错方法。一种常见的方法是使用数据库（分布式或非分布式）以及事务来确保精确一次执行。

并非所有分布式系统都面临这一挑战。输入和输出受控且通过冗余写入实现容错的系统在精确一次执行方面更容易。一些使用故障时重新计算的系统仍然能够通过集成分布式锁来提供精确一次执行。

# 结论

分布式系统很有趣，但正如你从分布式系统概念中看到的，它们增加了大量的开销。如果你不需要分布式系统，那么使用 Dask 的本地模式和本地数据存储可以大大简化你的工作。无论你选择本地模式还是分布式模式，理解通用系统概念都将帮助你构建更好的 Dask 管道。

^(1) 这可能包括创建数据库、填充数据、启动集群服务等。

^(2) 我们不建议在新环境中使用 TFX，因为它可能难以运行。

^(3) 我们承认社会通常并非如此构建。

^(4) 注意：本节的另一个标题可能是“Dask 与 BitTorrent 有何不同”。

^(5) 这不是数据库最常见的容错方式，但某些常见数据库的默认配置可能导致这种情况。

^(6) 这里的*间接*是指中间有另一个函数；例如，A 调用 B，B 调用 A，就是相互递归的一个例子。

^(7) 一个经典的[xkcd 漫画](https://xkcd.com/1597/)出人意料地接近我们早期使用 Git 的体验。

^(8) 利益冲突披露：我喜欢 LakeFS 团队，我从他们那里收到过一件 T 恤。一些替代方案包括 nessie 项目（专注于 Iceberg 表）。

^(9) 例如，同一节点上的两个机器学习任务可能都试图使用所有 CPU 资源。

^(10) 我们这里选择三个，因为没有驱动程序的工作者节点故障的概率只是驱动程序（我们无法从中恢复）的 2 倍，并且随着添加更多机器，这个概率线性增长。

^(11) 你可以缓存中间步骤以减少重新计算的成本，但这仅在缓存位置未故障时有效，并且需要你清理任何缓存。

^(12) 确切的性能数字取决于你的硬件。

# 附录 B. 可扩展数据帧：比较与历史

我们认为，Dask 的分布式类 Pandas 数据帧是其关键特性之一。存在各种不同的方法来提供可扩展的类数据帧功能。Dask 数据帧脱颖而出的一个重要原因是对 Pandas API 的高度支持，其他项目正在努力追赶。本附录比较了一些当前和历史上的数据帧库。

为了理解差异，我们将考察几个关键因素，其中一些与我们在[待添加链接]中建议的技术相似。第一个是 API 的“外观”，以及你使用 pandas 的现有技能和代码有多少可以转移。然后我们将考察有多少工作被迫在单个线程、驱动程序/头节点上发生，然后是单个工作节点。

可扩展数据帧不一定意味着分布式，尽管分布式扩展通常允许以比单机选项更经济的方式处理更大的数据集，并且在真正大规模的情况下，是唯一实用的选项。

# 工具

你会在许多工具中看到的一个常见依赖是它们建立在 ASF Arrow 之上。虽然 Arrow 是一个很棒的项目，我们希望看到它的持续采用，但它有一些[类型差异](https://arrow.apache.org/docs/python/pandas.html)，特别是在空值方面。^(1) 这些差异意味着大多数使用 Arrow 构建的系统共享一些常见的限制。

开放多处理（OpenMP）和开放消息传递接口（OpenMPI）是许多这些工具依赖的另外两个常见依赖。尽管缩写相似，你最常看到它们被这样引用，但它们在并行化方面采取了根本不同的方法。OpenMP 是一个专注于共享内存（可能具有非均匀访问）的单机工具。OpenMPI 支持多台机器，并使用消息传递（在概念上类似于 Dask 的 actor 系统）进行并行化，而不是共享内存。

## 仅单机

单机可扩展数据帧专注于并行化计算或允许数据不全部同时驻留在内存中（例如，一些可以驻留在磁盘上）。在某种程度上，这种“数据可以驻留在磁盘上”可以在操作系统级别通过“交换文件”来解决，但在实践中，让库智能地进行元素的分页进出有其优势。

### Pandas



在讨论扩展数据框的章节中提及`pandas`可能显得有些多余，但记住我们所比较的“基准”是什么很有用。`Pandas`通常是单线程的，并且要求所有数据都必须装入单台机器的内存中。你可以使用各种“技巧”在`pandas`中处理更大的数据集，例如创建巨大的交换文件，或串行处理较小的数据块。值得注意的是，许多此类技术已被整合到扩展`pandas`的工具中，因此如果你需要这样做，可能是时候开始探索扩展方案了。另一方面，如果一切在`pandas`中运行良好，使用`Pandas`本身可以获得 100%的`pandas` API 兼容性，这是其他任何选项都无法保证的。此外，[pandas 是比任何可扩展 pandas 工具更直接的依赖项。](https://sourcegraph.com/search?q=context:global+pandas+file:requirements.txt&patternType=standard&sm=1&groupBy=repo)

## H2O 的 DataTable

`DataTable`是一个单机、类似数据框的尝试，旨在将处理能力扩展到 100GB（尽管项目作者将其描述为“大数据”，但我们认为它更接近中等规模数据）。`DataTable`虽然是为 Python 设计的，但其目标不是复制`pandas` API，而是继承 R 语言`data.table`的大部分 API。这使得它对于来自 R 团队的成员来说可能是一个很好的选择，但对于专注的`pandas`用户来说可能吸引力较小。`DataTable`也是一个“单一公司”的开源项目，隶属于 H2O 的 GitHub，而非独立基金会或组织。在撰写本文时，其[开发者活动地点相对集中](https://github.com/h2oai/datatable/graphs/contributors)。它拥有活跃的 CI（在传入的 PR 上运行），我们认为这表明软件质量更高。`DataTable`可以使用 OpenMP 在单机上并行化计算，但它并不强制要求 OpenMP。

## Polars

`Polars`是另一个单机可扩展数据框，但它采用的方法是用 Rust 编写核心功能，而不是 C/C++或 Fortran。与许多分布式数据框工具类似，`polars`使用 ASF 的 Arrow 项目来存储数据框。同样，`polars`使用惰性求值来启用操作流水线，并在内部对数据框进行分区/分块，因此（大多数时候）它只需要将数据的一个子集保留在内存中。`polars`拥有[单机可扩展数据框中最大的开发者社区之一](https://www.pola.rs/benchmarks.html)。`Polars`在其主页上链接了基准测试，显示其速度比许多分布式工具快得多——但这种比较只有在分布式工具被限制在单机上时才有意义，而这不太可能。`Polars`通过使用单机中的所有核心来实现并行性。`Polars`拥有[详尽的文档](https://pola-rs.github.io/polars-book/user-guide/introduction.html)，并且还有一个专门的部分说明从“常规”`pandas`迁移过来时可以期待什么。它不仅有 CI，还将基准测试集成到每个 PR 中，并针对多个 Python 版本和环境进行测试。

## 分布式

大多数用于扩展数据框的工具本质上都是分布式的，因为在某个节点上，单机上的所有花招都只能让你走到这一步。

### ASF Spark DataFrame

`Spark`最初推出了他们所谓的“弹性分布式数据集”（RDD），然后迅速添加了一个更像数据框的 API，称为 DataFrames。这引起了极大的兴奋，但许多人将其解释为“类似 pandas”，而 Spark（最初的）DataFrames 更类似于“类 SQL”数据框。`Spark`主要用 Scala 和 Java 编写，两者都在 Java 虚拟机（JVM）上运行。虽然`Spark`有一个 Python API，但它涉及 JVM 和 Python 之间的大量数据传输，这可能很慢并增加内存需求。`Spark` DataFrames 是在 ASF Arrow 之前创建的，因此它们有自己的内存存储格式，但此后已添加了对使用 Arrow 在 Java 虚拟机（JVM）和 Python 之间进行通信的支持。

`PySpark`的错误尤其难以调试，因为当任何问题发生时，你会同时得到一个 Java 异常和一个 Python 异常。

### Sparkling Pandas

`Sparkling Pandas`是我们可以自信地说不要使用的库（因为 Holden 合著了它），而不用担心人们会生气。^(2) `Sparkling Pandas`构建在 ASF Spark 的 RDD 和 DataFrame API 之上，提供了（部分的）更像 Python 的 API，但正如其标志是一只熊猫在便利贴上吃竹子一样，你可以看出我们并没有“完全做到”。`Sparkling Pandas`确实展示了通过重用`pandas`本身的部分功能来提供类似`pandas`体验的可能性。

对于“令人尴尬的并行”类型的操作，通过使用`map`将 Python 代码委托到每个数据框上，添加`pandas` API 中的每个函数都非常快。一些操作，如`dtypes`，仅在第一个数据框上进行评估。分组和窗口操作则更为复杂。

由于最初的合著者在其他领域有日常工作，该项目未能超越概念验证阶段。

### Spark Koalas/Spark Pandas DataFrames

`Koalas`项目（已集成到 Spark 3.2 中）最初来自 DataBricks。`Koalas`遵循类似的方法，将`pandas`数据框分块，但这些数据框表示为`Spark`数据框，而不是 Arrow 数据框。与大多数系统一样，数据框是惰性求值的，以允许流水线操作。Arrow 用于在 JVM 和 Python 之间传输数据，因此你仍然有 Arrow 的所有类型限制。该项目受益于成为大型社区的一部分，并与许多传统“大数据”技术栈互操作。这源于它是 JVM 和 Hadoop 生态系统的一部分，这也带来了一些性能方面的缺点。目前，在 JVM 和 Python 之间移动数据会增加开销，而且通常`Spark`专注于支持更重量级的任务。

`Spark Koalas` / `Spark Pandas`数据框上的分组操作尚不支持部分聚合。这意味着一个键的所有数据必须适合放在一个节点上。

### Cylon

`Cylon`的主页非常专注于“基准测试”，但他们选择的基准测试（在单机上比较`Cylon`和`Spark`）是一个很容易获胜的比较，因为`Spark`是为分布式使用而非单机使用而设计的。`Cylon`使用`PyArrow`进行存储，并使用`OpenMPI`来管理其任务并行性。`Cylon`还有一个名为`GClyon`的 GPU 后端。`PyClon`的文档有很大的改进空间，其 API 文档的链接目前是断开的。

他们的社区似乎每年只有约 30 条消息，试图找到任何使用该数据框库的开源用户[一无所获](https://oreil.ly/uroxr)。[贡献者文件](https://github.com/cylondata/cylon/blob/4c867b16b5b65301835f86caee3412bde2ed2860/docs/docs/contributors.md?plain=1#L4)和 LinkedIn 显示，大多数贡献者都来自同一所大学。

该项目遵循一些软件工程最佳实践，例如启用了 CI。话虽如此，相对较小的（可见活跃的）社区和缺乏清晰的文档意味着，在我们看来，依赖`Cylon`会比其他一些选项更复杂。

### Ibis



这个 Ibis 项目承诺提供“兼具 Python 分析的灵活性与现代 SQL 的规模和性能”。它将你编写的、类似于 pandas 的代码（尽可能地）编译成 SQL。这非常方便，因为不仅许多大数据系统（如 Hive、Spark、BigQuery 等）支持 SQL，它也是绝大多数数据库的事实查询语言。不幸的是，SQL 的实现并不统一，因此在不同后端引擎之间切换可能会导致问题，但他们很好地[追踪了哪些 API 适用于哪些后端](https://ibis-project.org/backends/support_matrix/#ibis.expr.types.geospatial.GeoSpatialValue)。当然，这种设计将你限制在 SQL 能够表达的表达式类型内。

### Modin

与 Ibis 类似，Modin 与许多其他工具略有不同，因为它拥有多个分布式后端，包括 Ray、Dask 和 OpenMPI。Modin 的明确目标是处理“从 1mb 到 1tb+”的数据，这是一个试图覆盖的广泛范围。Modin 的主页还声称“只需更改一行代码即可扩展你的 pandas 工作流”，虽然这很吸引人，但在我们看来，它在 API 兼容性以及利用并行和分布式系统所需的知识方面承诺过高。^(3) 在我们看来，Modin 非常令人兴奋，因为让每个分布式计算引擎都重新实现 Pandas API 似乎很愚蠢。Modin 拥有一个非常活跃的开发者社区，核心开发者来自多家公司和不同背景。另一方面，我们觉得目前的文档在帮助用户理解 Modin 的局限性方面做得不够好。值得庆幸的是，你围绕 Dask DataFrames 建立的许多直觉仍然适用于 Modin。我们认为 Modin 非常适合需要在不同计算引擎之间切换的个人。

###### 警告

与其他系统不同，Modin 是即时求值的，这意味着它无法利用计算的自动流水线化。

### 原生 Dask DataFrame

我们在这里可能有偏见，但我们认为 Dask 的 DataFrame 库在易于上手和清晰说明其局限性之间取得了出色的平衡。Dask 的 DataFrames 拥有来自多家不同公司的大量贡献者。Dask DataFrames 具有相对较高的并行度，包括分组操作，这是许多其他系统所不具备的。

### cuDF

cuDF 扩展了 Dask DataFrame 以增加对 GPU 的支持。然而，它主要是一个来自 NVIDIA 的单一公司项目。这很合理，因为 NVIDIA 希望向你销售更多 GPU，但这确实也意味着它不太可能很快（比如）添加对 AMD GPU 的支持。如果 NVIDIA 继续看到通过类似 pandas 的接口销售更多 GPU 用于数据分析的未来，这个项目很可能会得到维护。

cuDF 不仅有 CI，它还有强大的代码审查文化，并按领域划分职责。

# 结论

在理想的世界里，会有一个明确的赢家，但正如你所看到的，不同的可扩展 DataFrame 库服务于不同的目的，除了那些已经被放弃的，它们都有潜在的用武之地。我们认为所有这些库都有其适用之处，具体取决于你的实际需求。

^(1) Arrow 允许所有数据类型为 Null。Pandas 不允许整数列包含空值。当将 Arrow 文件作为 Pandas 读取时，如果一个 Int 列不包含空值，它将在 Pandas DataFrame 中被读取为 Int，但如果在运行时遇到 Null，整个列将被读取为 Float。

^(2) 除了我们自己，如果你正在阅读这篇文章，你可能已经帮助 Holden 买了一杯咖啡，这就足够了 :)

^(3) 例如，参见围绕 groupBy + apply 限制的困惑，除了一个 [GitHub issue](https://github.com/modin-project/modin/issues/895) 之外，这没有其他文档记录。

# 附录 C. 调试 Dask

根据你的调试技术，迁移到分布式系统可能需要一套新的技术。虽然你可以使用远程模式的调试器，但这通常需要更多的设置工作。你也可以在许多其他情况下本地运行 Dask 以使用你现有的调试工具，不过，听我们说，有相当多难以调试的错误在本地模式下不会出现。Dask 有一种特殊的混合方法。一些错误发生在 Python 之外，使它们更难调试，例如容器内存不足（OOM）错误、段错误和其他原生错误。

###### 注意

这些建议中的一些在分布式系统中是通用的，包括 Ray 和 Apache Spark。因此，本章的一些内容与《High Performance Spark》第二版和《Scaling Python with Ray》（O'Reilly）共享。

# 使用调试器

在 Dask 中使用调试器有几种不同的选择。PyCharm 和 PDB 都支持连接到远程调试器进程，但找出你的任务在哪里运行以及设置远程调试器可能是一个挑战。有关 PyCharm 远程调试的详细信息，请参见 JetBrains 文章["使用 PyCharm 进行远程调试"](https://www.jetbrains.com/help/pycharm/remote-debugging-with-product.html)。一个选择是使用 epdb，并在 actor 内部运行 `import epdb; epdb.serve()`。最简单的选择（虽然不完美）是让 Dask 在本地重新运行失败的任务，方法是在失败的 future 上运行 `client.recreate_error_locally`。

# 使用 Dask 的通用调试技巧

你可能有自己的标准调试技术来处理 Python 代码，本文无意取代它。一些对 Dask 有帮助的通用技术包括：

*   将失败的函数分解成更小的函数；更小的函数更容易隔离问题。

*   小心从函数外部引用变量，这可能导致意外的作用域捕获，序列化比预期更多的数据和对象。

*   采样数据并尝试在本地重现（本地调试通常更容易）。

*   使用 [mypy](https://mypy-lang.org/) 进行类型检查，虽然我们为了节省空间在许多示例中没有包含类型，但在生产代码中广泛使用类型可以捕获棘手的错误。

*   难以追踪任务被调度到哪里？Dask Actors 无法移动，因此可以使用 actor 将所有调用保留在一台机器上以便调试。

*   当问题出现时，无论是否并行化，在本地单线程模式下调试你的代码，这样更容易理解发生了什么。

有了这些技巧，你（通常）将能够找到一个足够熟悉的环境来使用你传统的调试工具，但某些类型的错误会稍微复杂一些。

# 原生错误

原生错误和核心转储可能具有挑战性，原因与容器错误相同。由于这些类型的错误通常导致容器退出，访问调试信息可能会变得具有挑战性。根据你的部署，可能有一个集中的日志聚合器收集来自容器的所有日志，尽管有时这些日志可能会错过最后几部分（你可能最关心的部分）。对此的一个“快速”解决方案是在启动脚本（失败时）添加一个“sleep”，这样你就可以连接到容器（例如 `[dasklaunchcommand] || sleep 100000`）并使用原生调试工具。



然而，访问容器内部说起来容易做起来难。出于安全考虑，在许多生产环境中，你可能无法获得远程访问权限（例如在 Kubernetes 上使用 `kubectly exec`）。如果是这种情况，你可以（有时）在容器规范中添加一个关闭脚本，将核心文件复制到容器关闭后仍能持久化的位置（例如 `s3` 或 `HDFS` 或 `NFS`）。你的集群管理员也可能有推荐的工具来帮助调试（如果没有，他们或许能帮你为你的组织创建一个推荐的路径）。

# 关于处理错误记录的官方建议说明

Dask 的[官方调试指南](https://docs.dask.org/en/stable/how-to/debug.html#remove-failed-futures-manually)建议手动移除失败的 futures。当加载的数据可以按比整个分区更小的块进行处理时，返回包含成功和失败数据的元组是更好的选择，因为移除整个分区不利于确定根本原因。

### 示例 C-1\. AU：添加示例标题

```
# 处理一些潜在的坏数据，这里假设是逐行处理
raw_chunks = bag.read_text(urls, files_per_partition = 1, linedelimiter="FAAAAAAAAAAAAAAAARTS")
def maybe_load_data(data):
    try:
        # 将你的处理代码放在这里
        return (pandas.read_csv(StringIO(data)), None)
    except Exception as e:
        return (None, (e, data))
data = raw_chunks.map(maybe_load_data)
data.persist()
bad_data = data.filter(lambda x: x[0] is None)
good_data = data.filter(lambda x: x[1] is None)
```

###### 注意

这里的坏记录不仅仅指加载或解析失败的记录；它们也可能是导致你的代码失败的记录。遵循这种模式，你可以提取有问题的记录进行更深入的调查，并用它来改进你的代码。

# Dask 诊断

Dask 为[分布式](https://docs.dask.org/en/stable/diagnostics-distributed.html)和[本地](https://docs.dask.org/en/stable/diagnostics-local.html)调度器都内置了诊断工具。本地诊断功能更丰富，这与调试的几乎所有部分一样。这些诊断对于调试性能随时间缓慢下降的情况尤其有用。

###### 注意

在创建 Dask 客户端时，很容易意外地使用了 Dask 的分布式本地后端，因此，如果你没有看到预期的诊断信息，请确保你明确指定了正在运行的后端。

# 结论

在使用 Dask 的调试工具时，你需要多做一些准备工作，并且在可能的情况下，Dask 的本地模式为远程调试提供了一个很好的替代方案。并非所有错误都是平等的，有些错误，比如原生代码中的段错误，调试起来尤其具有挑战性。祝你好运，找到那个（些）bug；我们相信你。

# 附录 D. 使用 StreamZ 和 Dask 进行流处理

本书重点介绍了如何使用 Dask 构建批处理应用程序，即收集或由用户提供数据，然后用于计算。另一类重要的用例是需要你在数据可用时立即处理数据的情况。^(1) 在数据可用时立即处理数据被称为流处理。

随着人们对数据驱动产品的期望越来越高，流处理数据管道和分析正变得越来越受欢迎。想想看，当一笔银行交易可能需要数周才能结算时，你作何感想——这似乎慢得过时了。或者，当你在社交媒体上屏蔽某人时，你期望屏蔽立即生效。虽然 Dask 在交互式分析方面表现出色，但我们认为它（目前）在响应用户查询的交互性方面并不出色。^(2)

流处理作业与批处理作业在许多重要方面有所不同。它们往往有更快的处理时间要求，而且作业本身通常没有明确的终点（除了公司或服务关闭的时候）。一个“小型”批处理作业可能无法胜任的情况包括动态广告（10 到 100 毫秒）。许多其他数据问题可能介于两者之间，例如推荐系统，你希望根据用户交互来更新它们，但几分钟的延迟可能是（大部分）可以接受的。

正如[待补充链接]中所讨论的，Dask 的流处理组件似乎比其他组件使用得更少。Dask 中的流处理在某种程度上是事后添加的，^(3) 在某些地方和时间你可能会注意到这一点。这在加载和写入数据时最为明显——所有数据都必须通过主客户端程序，然后被分散或收集。

###### 警告

StreamZ 目前无法处理每批数据量超过客户端计算机内存容量的情况。

在本附录中，你将学习 Dask 流处理设计的基础知识、其局限性，以及它与其他一些流处理系统的比较。

###### 注意

在撰写本文时，StreamZ 在许多地方未实现 `ipython_display`，这可能导致 Jupyter 中出现类似错误的消息。你可以忽略这些（它会回退到 repr）。

# 在 Dask 上开始使用 StreamZ

StreamZ 安装起来很简单。它可以从 PyPi 获取，你可以直接使用 `pip` 安装，但与所有库一样，你必须确保它在所有工作节点上都可用。安装 StreamZ 后，你只需创建一个 Dask 客户端（即使在本地模式下）并导入它，如示例 D-1 所示。

### 示例 D-1\. 开始使用 Streamz

```
import dask
import dask.dataframe as dd
from streamz import Stream
from dask.distributed import Client

client = Client()
```

###### 注意

当存在多个客户端时，StreamZ 使用最近创建的 Dask 客户端。

# 流处理数据源和接收器

到目前为止，在本书中，我们要么从本地集合加载数据，要么从分布式文件系统加载数据。虽然这些当然可以作为流处理数据的来源（有一些限制），但在流处理世界中还存在一些额外的数据源。流处理数据源的独特之处在于它们没有明确的终点，因此行为上更像生成器而不是列表。流处理接收器在概念上类似于生成器的消费者。

###### 注意

StreamZ 对接收器（或写入目标）的支持有限，这意味着在许多情况下，你需要用自己的函数以流式方式将数据写回。

一些流处理数据源具有“重放”或“回溯”已发布消息的能力（最多可配置的时间段），这对于基于重计算的容错方法特别有用。两个流行的分布式数据源（和接收器）是 Apache Kafka 和 Apache Pulsar，它们都具有回溯先前消息的能力。一个缺乏此能力的流处理系统示例是 RabbitMQ。

StreamZ 的 API 文档涵盖了支持哪些[源](https://streamz.readthedocs.io/en/latest/api.html#sources)；为简单起见，我们将在此重点介绍 Apache Kafka 和本地可迭代源。StreamZ 在头进程中执行所有加载操作，然后你必须“分散”结果。加载流处理数据应该看起来很熟悉，加载本地集合如示例 D-2 所示，加载 Kafka 如示例 D-3 所示。

### 示例 D-2\. 加载本地迭代器

```
local_stream = Stream.from_iterable(
    ["Fight",
     "Flight",
     "Freeze",
     "Fawn"])
dask_stream = local_stream.scatter()
```

### 示例 D-3\. 从 Kafka 加载



```
batched_kafka_stream = Stream.from_kafka_batched(
    topic="quickstart-events",
    dask=True, # StreamZ will call scatter internally for us
    max_batch_size = 2, # We want this to run quickly so small batches.
    consumer_params={
        'bootstrap.servers': 'localhost:9092',
        'auto.offset.reset': 'earliest', #Start from the start
        'group.id': 'my_special_streaming_app12'}, # Consumer group id, Kafka will only deliver messages once* per consumer group.
         poll_interval=0.01) #Note some sources take a string and some take a float :/
```

在这两个示例中，StreamZ 都将从最新消息开始读取。如果你希望 StreamZ 回溯到存储消息的起始位置，你需要添加 ``。

###### 警告

随着规模扩大，StreamZ 仅在单个头进程上读取很可能成为你遇到瓶颈的地方。

与本书其余部分一样，我们假设你正在使用现有的数据源——如果情况并非如此，我们建议你查阅 Apache Kafka 或 Apache Pulsar 文档（以及 Kafka 适配器），以及 Confluent 提供的云服务。

# 词频统计

没有词频统计的流处理部分是不完整的，但需要注意的是，我们在示例 D-4 中的流式词频统计——除了数据加载的限制外——无法以分布式方式执行聚合。

### 示例 D-4\. 流式词频统计示例

```
local_wc_stream = (batched_kafka_stream
                   .map(lambda batch: map(lambda b: b.decode("utf-8"), batch)) # .map gives us a per batch view, starmap per elem
                   .map(lambda batch: map(lambda e: e.split(" "), batch))
                   .map(list)
                   .gather()
                   .flatten().flatten() # We need to flatten twice.
                    .frequencies()
                  ) #ideally we'd call flatten frequencies before the gather, but they don't work on DaskStream
local_wc_stream.sink(lambda x: print(f"WC {x}"))
batched_kafka_stream.start() # Start processing the stream now that we've defined our sinks.
```

在前面的示例中，你可以看到 StreamZ 当前的一些局限性，以及一些熟悉的概念（如 map）。如果你想了解更多，请参阅 [StreamZ API 文档](https://streamz.readthedocs.io/en/latest/api.html)；但请注意，根据我们的经验，某些组件在非本地流上可能会随机失效。

# Dask 流处理上的 GPU 管道

如果你正在使用 GPU，[cuStreamz 项目](https://anaconda.org/rapidsai/custreamz) 简化了 cuDF 与 Streamz 的集成。cuStreamz 使用了许多自定义组件以提高性能，例如将数据从 Kafka 直接加载到 GPU，而不是先落地到 Dask DataFrame 再进行转换。cuStreamz 还实现了自定义版本的检查点机制，比默认的 Streamz 项目更灵活。该项目背后的开发者（主要受雇于希望向你销售更多 GPU 的公司）[声称速度提升高达 11 倍](https://medium.com/rapids-ai/detecting-malicious-iot-network-traffic-using-rapids-forest-inference-library-and-custreamz-7d953f215588)。

# 局限性、挑战与变通方法

大多数流处理系统都有某种形式的状态检查点机制，允许流处理应用在“主”控制程序失败时从上一个检查点重启。StreamZ 的检查点技术仅限于不丢失任何未处理的记录，但累积的状态可能会丢失。如果你在随时间推移构建状态，你需要自行构建状态检查点/恢复机制。这一点尤其重要，因为在足够长的时间窗口内遇到单点故障的概率约为 100%，而流处理应用通常需要无限期运行。

这种无限期的运行时间带来了许多其他挑战。小的内存泄漏会随时间累积，但你可以通过让工作进程定期重启来缓解。

执行聚合的流处理程序经常遇到“迟到数据”的问题。这意味着，虽然你可以按需定义窗口，但可能会有一些记录*本应*属于该窗口，却未能及时到达处理流程。StreamZ 没有内置的迟到数据解决方案。你的选择是：在流程内部手动跟踪状态（并将其持久化到某处）、忽略迟到数据，或者使用另一个支持迟到数据的流处理系统（包括 kSQL、Spark 或 Flink）。

在某些流处理应用中，消息需要被“精确一次”处理（例如银行账户示例）。Dask 通常不太适合这种情况，因为它在故障时会重新计算。这同样适用于 Dask 上的 StreamZ，其唯一选项是“至少一次”执行。你可以通过维护进程外状态（如数据库）来记录已处理的消息，从而避免重复消息，以此作为变通方法。

# 结论

我们认为，StreamZ 与 Dask 的结合在支持 Dask 内部流处理数据方面开了一个有趣的头。其当前的局限性使其最适合处理少量流入的流数据。话虽如此——在许多情况下，流数据量远小于批处理数据量，能够在同一个系统中处理两者可以避免重复的代码或逻辑。如果 StreamZ 不能满足你的需求，还有许多其他 Python 流处理系统可供选择。你可能想了解的一些 Python 流处理系统包括 Ray streaming、Faust 或 PySpark。根据我们的经验，Apache Beam 的 Python API 比 StreamZ 有更大的成长空间。

^(1) 尽管通常会有一些（希望是很小的）延迟。

^(2) 虽然两者都是“交互式”的，但用户访问你的网站并下单与数据科学家尝试提出新的广告活动的预期是非常不同的。

^(3) Spark Streaming 也是如此，但 Dask 的流处理甚至比 Spark 的流处理集成度更低。

# 关于作者

**Holden Karau** 是一位酷儿跨性别加拿大人，Apache Spark 提交者，Apache 软件基金会成员，以及活跃的开源贡献者。作为一名软件工程师，她曾在 Apple、Google、IBM、Alpine、Databricks、Foursquare 和 Amazon 从事各种分布式计算、搜索和分类问题的工作。她毕业于滑铁卢大学，获得计算机科学数学学士学位。在软件之外，她喜欢玩火、焊接、骑踏板车、吃肉汁奶酪薯条和跳舞。

**Mika Kimmins** 是一位数据工程师、分布式系统研究员和机器学习顾问。她曾在 Apple 担任 Siri 数据工程师、学术界以及非营利工程领域，从事各种自然语言处理、语言建模、强化学习和大规模机器学习管道工作。她拥有哈佛大学工程科学硕士和工商管理硕士学位，以及多伦多大学计算机科学和数学学士学位。作为一名韩裔加拿大裔美国跨性别女性，Mika 积极参与以数据为驱动的酷儿医疗保健倡导，为本科生计算机科学学生提供指导，并努力保持其志愿急救课程的更新。她的爱好包括花样滑冰、空中艺术和缝纫。

# 版权页

*Scaling Python with Dask* 封面上的动物是眼镜凯门鳄（*Caiman crocodilus*），也被称为白凯门鳄或普通凯门鳄。



尽管其物种学名（`crocodilus`）意为“鳄鱼”，但这种中小型鳄类与表型相似的短吻鳄（属于`Alligatoridae`科）的亲缘关系，实际上比与真鳄（`Crocodylidae`科）更近，因此常被误认为是前者。其通用名源于双眼之间突出的骨质脊，形似一副眼镜的鼻梁。

眼镜凯门鳄是全球分布最广的凯门鳄，也是新大陆分布最广的鳄类，其原生栖息地遍及中美洲和南美洲大部分地区。种群也被引入至美国、波多黎各和古巴。尽管不耐寒冷气候，但凯门鳄适应性很强，栖息于多种环境，包括森林、内陆湿地和河流。

气候和温度在凯门鳄的筑巢习性中扮演着尤为重要的角色。卵通常仅在夏季产下，凯门鳄利用植被孵化巢穴：植被腐烂时会产生热量，使卵保持温暖。巢穴温度最终决定了发育中凯门鳄的性别（约 90°F 或更高温度会产生雌性后代）。

20 世纪 80 年代，由于商业狩猎导致的种群数量下降，眼镜凯门鳄被国际自然保护联盟（IUCN）列为受威胁物种。目前许多国家已实施该物种的保护计划，凭借其庞大的全球种群和分布范围，该物种现已被列为无危物种。许多出现在 O'Reilly 书籍封面上的动物都濒临灭绝；它们对世界都至关重要。

封面插图由 Karen Montgomery 绘制，基于 Georges Cuvier 的古董线刻版画。封面字体为 Gilroy Semibold 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。
