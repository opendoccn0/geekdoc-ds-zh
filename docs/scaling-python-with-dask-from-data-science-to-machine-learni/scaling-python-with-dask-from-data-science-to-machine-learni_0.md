 
 ![](img/cover.png)

![](img/cover.png)

# 使用 Dask 扩展 Python

作者：Holden Karau 和 Mika Kimmins

版权所有 © 2023 Holden Karau 和 Mika Kimmins。保留所有权利。

在美国印刷出版。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数图书还提供在线版本（[*https://oreilly.com*](https://oreilly.com)）。更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 *corporate@oreilly.com*。

* 策划编辑：Nicole Butterfield
* 开发编辑：Virginia Wilson
* 生产编辑：Gregory Hyman
* 文字编辑：JM Olejarz
* 校对：Arthur Johnson
* 索引编制：nSight, Inc.
* 内页设计：David Futato
* 封面设计：Karen Montgomery
* 插图：Kate Dullea
* 2023 年 7 月：第一版

## 第一版修订历史

* 2023-07-19：首次发布

详情请参见 [*https://oreilly.com/catalog/errata.csp?isbn=9781098119874*](https://oreilly.com/catalog/errata.csp?isbn=9781098119874)。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Scaling Python with Dask*、封面图片以及相关商业外观均为 O'Reilly Media, Inc. 的商标。

本作品中表达的观点仅代表作者个人观点，不代表出版商观点。尽管出版商和作者已本着善意努力确保本作品中的信息和说明准确无误，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本作品而导致的损害责任。使用本作品中的信息和说明的风险由您自行承担。如果本作品包含或描述的任何代码示例或其他技术受开源许可证或他人的知识产权约束，您有责任确保您的使用符合此类许可证和/或权利。

978-1-098-11987-4

[LSI]

## 前言

我们为熟悉 Python 和 pandas 的数据科学家和数据工程师撰写了本书，帮助他们处理超出当前工具能力范围的更大规模问题。现有的 PySpark 用户会发现部分内容与他们已有的 PySpark 知识重叠，但我们希望他们仍然能从中获益，而不仅仅是为了摆脱 Java 虚拟机（`JVM`）。
如果您不熟悉 Python，一些优秀的 O'Reilly 图书包括 [*Learning Python*](https://learning.oreilly.com/library/view/learning-python-5th/9781449355722) 和 [*Python for Data Analysis*](https://learning.oreilly.com/library/view/python-for-data/9781098104023)。如果您和您的团队更常使用 JVM 语言（如 Java 或 Scala），尽管我们有些偏见，但我们鼓励您了解 Apache Spark，以及 [*Learning Spark*](https://learning.oreilly.com/library/view/learning-spark-2nd/9781492050032)（O'Reilly）和 [*High Performance Spark*](https://learning.oreilly.com/library/view/high-performance-spark/9781098145842)（O'Reilly）。
本书主要聚焦于数据科学及相关任务，因为在我们的观点中，这是 Dask 最擅长的领域。如果您遇到更通用的问题，而 Dask 似乎不太适合，我们（再次带着一点偏见）鼓励您查看 [*Scaling Python with Ray*](https://learning.oreilly.com/library/view/scaling-python-with/9781098118792)（O'Reilly），该书的重点较少放在数据科学上。

## 关于责任的说明

俗话说，能力越大，责任越大。Dask 及类似工具使您能够处理**更多**数据并构建更复杂的模型。重要的是不要仅仅为了收集数据而收集数据，要停下来问问自己，在模型中加入一个新字段是否可能带来一些无意的现实世界影响。您不必费力搜索就能找到这样的故事：善意的工程师和数据科学家意外构建了具有毁灭性影响的模型或工具，例如增加对少数群体的审计、基于性别的歧视，或更微妙的事情如 [词嵌入](https://oreil.ly/tqjth)（一种将词义表示为向量的方法）中的偏见。请在运用您新获得的能力时牢记这些潜在后果，因为没有人愿意因为错误的原因而出现在教科书中。

## 本书使用的排版约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

#### 提示

此元素表示提示或建议。

## 注意

此元素表示一般性说明。

## 警告

此元素表示警告或注意事项。

## 在线图例

印刷版读者可以在 [*https://oreil.ly/SPWD-figures*](https://oreil.ly/SPWD-figures) 找到部分图例的更大、彩色版本。每个图例的链接也出现在其标题中。

## 许可

一旦以印刷形式出版，并排除 O'Reilly 的独特设计元素（即封面艺术、设计格式、"外观和感觉"）或 O'Reilly 的商标、服务标记和商品名称，本书根据知识共享署名-非商业性使用-禁止演绎 4.0 国际公共许可证提供。我们要感谢 O'Reilly 允许我们在知识共享许可下提供本书，并希望您选择通过购买多本副本（对于即将到来的任何节日来说，这都是一份极好的礼物）来支持本书（和我们）。

## 使用代码示例

[Scaling Python Machine Learning GitHub 仓库](https://oreil.ly/scaling-python-dask-code) 包含本书中的大部分示例。它们主要在 `dask` 目录下，更专业的部分（如跨平台 CUDA 容器）则在单独的顶层目录中。

如果您有技术问题或在使用代码示例时遇到问题，请 reach out to *support@oreilly.com*。

本书旨在帮助您完成工作。一般来说，如果本书提供了示例代码，您可以在您的程序和文档中使用它。除非您要复制大量代码，否则无需联系我们申请许可。例如，编写一个使用本书中多个代码片段的程序不需要许可。销售或分发 O'Reilly 图书中的示例需要许可。通过引用本书并引用示例代码来回答问题不需要许可。将本书中的大量示例代码纳入您产品的文档需要许可。

我们感谢署名，但通常不要求。署名通常包括书名、作者、出版商和 ISBN。例如：" *Scaling Python with Dask* by Holden Karau and Mika Kimmins (O'Reilly). Copyright 2023 Holden Karau and Mika Kimmins, 978-1-098-11987-4."

如果您认为您对代码示例的使用超出了合理使用或上述许可范围，请随时通过 *permissions@oreilly.com* 联系我们。

## O'Reilly 在线学习

## 注意

40 多年来，[*O'Reilly Media*](https://oreilly.com) 一直提供技术和商业培训、知识和见解，帮助企业取得成功。


 
我们独特的专家和创新者网络通过书籍、文章以及我们的在线学习平台分享他们的知识和专业技能。O'Reilly 的在线学习平台为您提供对直播培训课程、深度学习路径、交互式编码环境以及来自 O'Reilly 和其他 200 多家出版商的海量文本和视频资源的按需访问。如需更多信息，请访问 [`oreilly.com`](https://oreilly.com)。

## 如何联系我们

请将有关本书的评论和问题发送给出版商：

* O'Reilly Media, Inc.
* 1005 Gravenstein Highway North
* Sebastopol, CA 95472
* 800-889-8969（美国或加拿大境内）
* 707-829-7019（国际或本地）
* 707-829-0104（传真）
* support@oreilly.com
* [`www.oreilly.com/about/contact.html`](https://www.oreilly.com/about/contact.html)

我们为本书建立了一个网页，上面列出了勘误、示例以及任何其他附加信息。您可以通过 [`oreil.ly/scaling-python-dask`](https://oreil.ly/scaling-python-dask) 访问该页面。

有关我们的图书和课程的新闻与信息，请访问 [`oreilly.com`](https://oreilly.com)。

在 LinkedIn 上找到我们：[`linkedin.com/company/oreilly-media`](https://linkedin.com/company/oreilly-media)

在 Twitter 上关注我们：[`twitter.com/oreillymedia`](https://twitter.com/oreillymedia)

在 YouTube 上观看我们：[`youtube.com/oreillymedia`](https://youtube.com/oreillymedia)

## 致谢

这本书由两位生活在美国的跨性别移民撰写，在这个时代，墙壁似乎正在向我们逼近。我们选择将这本书献给那些以各种方式、无论大小为更公正的世界而奋斗的人们——谢谢你们。对于所有我们失去或未能遇见的人，我们想念你们。对于尚未遇见的人，我们期待与你们相见。

如果没有它所依托的社区，这本书将不会存在。从 Dask 社区到 PyData 社区，谢谢你们。感谢所有早期读者和审稿人的贡献和指导。这些审稿人包括 Ruben Berenguel、Adam Breindel、Tom Drabas、Joseph Gnanaprakasam、John Iannone、Kevin Kho、Jess Males 等等。特别感谢 Ann Spencer 审阅了最终成为本书和*《Scaling Python with Ray》*的早期提案。任何遗留的错误完全是我们自己的责任，有时我们甚至违背了审稿人的建议。¹

Holden 还要感谢她的妻子和伴侣们，容忍她长时间在浴缸里写作。特别感谢 Timbit 守护这个家，并且总体上给了 Holden 起床的理由（尽管对她来说往往有点太早了）。

![spwd 00in01](img/spwd_00in01.png)

Mika 还要额外感谢 Holden 的指导和帮助，并向她在哈佛数据科学系的同事们致敬，感谢他们为她提供无限量的免费咖啡。

¹ 我们有时固执得有些过分。

# 第 1 章. Dask 是什么？

Dask 是一个用于 Python 并行计算计算的框架，可从单台机器上的多核扩展到拥有数千台机器的数据中心。它既有底层任务 API，也有更高层级的面向数据的 API。底层任务 API 驱动着 Dask 与各种 Python 库的集成。拥有公开 API 使得围绕 Dask 的各种用例工具生态系统得以发展。

Continuum Analytics，现称为 Anaconda Inc，发起了开源、DARPA 资助的 [Blaze 项目](https://oreil.ly/FyqwQ)，该项目已演变为 Dask。Continuum 参与开发了许多 Python 数据分析领域的重要库甚至会议。Dask 仍然是一个开源项目，其大部分开发工作现在由 [Coiled](https://oreil.ly/BMLuP) 支持。

Dask 在分布式计算生态系统中是独一无二的，因为它集成了流行的数据科学、并行和科学计算库。Dask 对不同库的集成使开发者能够在规模上重用他们现有的大部分知识。他们还可以经常以最小的改动重用部分代码。

## 为什么你需要 Dask？

Dask 简化了用 Python 编写的分析、机器学习和其他代码的扩展，¹ 使你能够处理更大、更复杂的数据和问题。Dask 旨在填补你现有工具（如 `pandas` `DataFrames` 或 `scikit-learn` 机器学习管道）开始变得太慢（或无法成功）的空间。虽然"大数据"这个词现在可能不如几年前流行，但问题的数据规模并没有变小，计算和模型的复杂性也没有变得更简单。Dask 让你主要使用你习惯的现有接口（如 `pandas` 和多进程），同时超越单核甚至单台机器的规模。

> **注意**
> 
> 另一方面，如果你的所有数据都能放入笔记本电脑的内存中，而且你能在泡一杯最喜欢的热饮之前完成分析，那么你可能还不需要 Dask。

## Dask 在生态系统中处于什么位置？

Dask 为多个传统上独立的工具提供了可扩展性。它最常用于扩展 Python 数据库，如 `pandas` 和 `NumPy`。Dask 扩展了现有的扩展工具，如多进程，使它们能够超越当前单台机器的限制，扩展到多核和多机器。以下简要介绍了生态系统的演变：

早期"大数据"查询

: `Apache Hadoop` 和 `Apache Hive`

后期"大数据"查询

: `Apache Flink` 和 `Apache Spark`

面向 DataFrame 的分布式工具

: embali`Koalas`、`Ray` 和 `Dask`

从抽象的角度来看，Dask 位于机器和集群管理工具之上，让你能够专注于 Python 代码，而不是机器间通信的复杂性：

可扩展的数据和机器学习工具

: `Hadoop`、`Hive`、`Flink`、`Spark`、`TensorFlow`、`Koalas`、`Ray`、`Dask` 等。

计算资源

: `Apache Hadoop YARN`、`Kubernetes`、`Amazon Web Services`、`Slurm Workload Manager` 等。

如果限制因素不是数据量而是我们对数据进行的处理，我们就说一个问题是*计算受限*的。*内存受限*的问题是指计算不是限制因素的问题；相反，将所有数据存储在内存中的能力才是限制因素。有些问题可能同时是计算受限和内存受限的，大型深度学习问题通常就是这种情况。

多核（想想多线程）处理可以帮助解决计算受限的问题（直到机器核心数量的上限）。一般来说，多核处理无法帮助解决内存受限的问题，因为所有中央处理器（`CPU`）对内存的访问是相似的。²

加速处理，包括使用专用指令集或张量处理单元或图形处理单元等专用硬件，通常只对计算受限的问题有用。有时使用加速处理会引入内存受限的问题，因为加速计算可用的内存量可能小于"主"系统内存。

多机器处理对两类问题都很重要。由于机器中能够负担得起的核心数量是有限的，即使一个问题在某些规模上"只是"计算受限的，你也需要考虑多机器处理。更常见的是，内存受限的问题非常适合多机器扩展，因为 Dask 通常可以将数据拆分到不同的机器之间。

Dask 同时具备多核和多机器扩展能力，让你可以根据需要扩展你的 Python 代码。


 
Dask 的许多强大之处来自于构建在其之上的工具和库，它们融入了数据处理生态系统的各个部分（例如 BlazingSQL）。你的背景和兴趣自然会塑造你对 Dask 的最初看法，因此在接下来的小节中，我们将简要讨论如何使用 Dask 解决不同类型的问题，以及它与一些现有工具的对比。

## 大数据

与许多替代方案相比，Dask 具有更好的 Python 库集成和更低的任务开销。Apache Spark（及其 Python 配套工具 PySpark）是最受欢迎的大数据工具之一。现有的大数据工具（如 PySpark）拥有更多的数据源和优化器（如谓词下推），但每个任务的开销更高。Dask 的低开销主要是因为 Python 大数据生态系统的其余部分主要构建在 JVM 之上。这些工具具有查询优化器等高级功能，但代价是在 JVM 和 Python 之间复制数据。

与许多其他传统大数据工具（如 Spark 和 Hadoop）不同，Dask 将本地模式视为一等公民。传统大数据生态系统侧重于使用本地模式进行测试，而 Dask 则专注于在单节点上运行时具有良好的性能。

另一个显著的文化差异来自打包方式，大数据领域的许多项目将所有内容打包在一起（例如，Spark SQL、Spark Kubernetes 等一起发布）。Dask 采取更模块化的方法，其组件遵循各自的开发和发布节奏。Dask 的方法可以更快地迭代，代价是库之间偶尔会出现不兼容。

## 数据科学

数据科学生态系统中最受欢迎的 Python 库之一是 pandas。Apache Spark（及其 Python 配套工具 PySpark）也是最受欢迎的分布式数据科学工具之一。它同时支持 Python 和 JVM 语言。Spark 首次尝试的 DataFrame 更接近 SQL，而不是你可能认为的 DataFrame。虽然 Spark 已经开始通过 [Koalas 项目](https://oreil.ly/VmU6O) 集成 pandas 支持，但我们认为 Dask 对数据科学库 API 的支持是同类最佳的。除了 pandas API 之外，Dask 还支持扩展 NumPy、scikit-learn 和其他数据科学工具。

> **Note**
>
> Dask 可以扩展以支持 NumPy 和 pandas 之外的数据类型，GPU 支持就是通过 [cuDF](https://oreil.ly/m-K8W) 实现的。

## 并行到分布式 Python

`Parallel computing`（并行计算）指的是同时运行多个操作，而 `distributed computing`（分布式计算）则将其扩展到多台机器上的多个操作。并行 Python 涵盖了从多进程到 Celery 的广泛工具。Dask 使你能够指定任意的依赖关系图并并行执行它们。在底层，这种执行可以由单台机器支持（使用线程或进程），也可以分布在多个工作节点上。

> **Note**
>
> 许多大数据工具都有类似的底层任务 API，但它们是内部的，不会暴露给我们使用，也没有针对故障进行保护。

## Dask 社区库

Dask 的真正威力来自于围绕它构建的生态系统。不同的库构建在 Dask 之上，使你能够在同一框架中使用多种工具。这些社区库之所以强大，部分原因在于低层和高层 API 的结合，这些 API 不仅限于第一方开发。

### 加速 Python

你可以通过几种不同的方式加速 Python，从代码生成（如 Numba）到针对特殊硬件的库，如 NVidia 的 CUDA（以及 cuDF 等包装器）、AMD 的 ROCm 和 Intel 的 MKL。

Dask 本身不是用于加速 Python 的库，但你可以将其与加速 Python 工具结合使用。为了方便使用，一些社区项目将加速工具（如 cuDF 和 dask-cuda）与 Dask 集成。在使用加速 Python 工具与 Dask 时，你需要小心构建代码以避免序列化错误（参见 "Serialization and Pickling"）。

> **Note**
>
> 加速 Python 库倾向于使用更多的"原生"内存结构，这些结构不容易被 pickle 处理。

### SQL 引擎

Dask 本身没有 SQL 引擎；然而，[FugueSQL](https://oreil.ly/sBLQM)、[Dask-SQL](https://oreil.ly/ZMVD1) 和 [BlazingSQL](https://oreil.ly/4gHru) 使用 Dask 提供分布式 SQL 引擎。Dask-SQL 使用流行的 Apache Calcite 项目，该项目为许多其他 SQL 引擎提供支持。BlazingSQL 扩展了 Dask DataFrame 以支持 GPU 操作。cuDF DataFrame 具有稍有不同的表示形式。Apache Arrow 使得 Dask DataFrame 与 cuDF 之间的转换变得简单直接。

Dask 使这些不同 SQL 引擎能够在内存和计算方面进行扩展，处理比单台计算机内存更大的数据量，并在多台计算机上处理行。Dask 还为重要的聚合步骤提供支持，将来自不同机器的结果组合成数据的统一视图。

> **Tip**
>
> Dask-SQL 可以从 Dask 无法读取的 Hadoop 生态系统部分读取数据（例如 Hive）。

### 工作流调度

大多数组织都需要某种形式的计划工作，从在特定时间运行的程序（如计算日终或月末财务数据的程序）到响应事件的程序。这些事件可以是数据变得可用（如每日财务数据运行后）、新邮件到达，或者由用户触发。在最简单的情况下，计划工作可以是单个程序，但通常比这更复杂。

如前所述，你可以在 Dask 中指定任意图，如果你愿意，可以使用 Dask 本身来编写工作流。你可以调用系统命令并解析其结果，但仅仅因为你能做某事并不意味着它会有趣或简单。

大数据生态系统中工作流调度的家喻户晓的名字是 Apache Airflow。虽然 Airflow 拥有出色的操作符集合，可以轻松表达复杂的任务类型，但它以难以扩展而臭名昭著。Dask 可以用于运行 [Airflow 任务](https://oreil.ly/Vw54J)。或者，它可以用作其他任务调度系统（如 [Prefect](https://oreil.ly/9Xmvo)）的后端。Prefect 旨在为 Dask 带来类似 Airflow 的功能，并配备大型预定义任务库。由于 Prefect 从一开始就使用 Dask 作为执行后端，它比 Dask 上的 Airflow 具有更紧密的集成和更低的开销。

> **Note**
>
> 很少有工具涵盖所有相同的领域，最相似的工具是 Ray。Dask 和 Ray 都暴露 Python API，并在需要时提供底层扩展。有一个 [GitHub issue](https://oreil.ly/cPJpW)，两个系统的创建者在其中比较了它们的异同。从系统的角度来看，Ray 和 Dask 之间最大的区别是状态处理、容错以及集中式与分布式调度。Ray 在 C++ 中实现了更多的逻辑，这可以带来性能优势，但也更难阅读。从用户的角度来看，Dask 更侧重于数据科学，而 Ray 强调分布式状态和 actor 支持。Dask 可以使用 Ray 作为调度后端。

## Dask 不是什么


 
虽然 Dask 功能丰富，但它并不是一根魔杖，挥一挥就能让你的代码变快。在某些地方，Dask 提供了高度兼容的即插即用 API，但误用它们可能导致执行速度更慢。Dask 不是代码重写或即时编译（JIT）工具；相反，Dask 允许你将这些工具扩展到集群上运行。Dask 专注于 Python，可能不适合扩展与 Python 集成不紧密的语言（如 Go）。Dask 没有内置的目录支持（例如 Hive 或 Iceberg），因此从使用目录存储的表中读取和写入数据可能会带来挑战。

## 结论

Dask 是扩展分析型 Python 代码的可选方案之一。它涵盖了多种部署选项，从单台计算机的多核到数据中心。与许多类似领域的工具相比，Dask 采用模块化方法，这意味着花时间了解其周围的生态系统和库至关重要。扩展软件的正确选择取决于你的代码，以及项目的生态系统、数据消费者和数据源。我们希望我们已经说服你值得花点时间尝试一下 Dask，这将在下一章中进行。

^(1) 但并非*所有* Python 代码；例如，Dask 不适合扩展 Web 服务器（由于 WebSocket 需求而具有大量状态）。

^(2) 非均匀内存访问（NUMA）系统除外。

^(3) 当然，观点因人而异。例如，参见["单节点处理 — Spark、Dask、Pandas、Modin、Koalas 第 1 卷"](https://oreil.ly/HBExc)、["基准测试：Koalas（PySpark）与 Dask"](https://oreil.ly/PNZPm) 和 ["Spark 与 Dask 与 Ray 对比"](https://oreil.ly/eA28o)。

^(4) Celery 常用于后台作业管理，是一个异步任务队列，也可以拆分和分发工作。但它的层次低于 Dask，不具备 Dask 那样的高级便利性。

^(5) BlazingSQL 已不再维护，尽管其概念很有趣，可能会在其他项目中找到新的生命。

^(6) 假设是一个相当极客的家庭。

^(7) 每小时一千个任务需要大量的调优和手动考虑；参见["将 Airflow 扩展到每小时 1000 个任务"](https://oreil.ly/tVbSf)。

^(8) 或者换个角度说，Ray 能够使用 Dask 来提供数据科学功能。

# 第 2 章 Dask 入门

我们很高兴你决定通过尝试来探索 Dask 是否适合你。在本章中，我们将重点介绍如何在本地模式下开始使用 Dask。借此，我们将探索一些更直接的并行计算任务（包括大家最喜欢的词频统计）。^(1)

## 本地安装 Dask

本地安装 Dask 相当简单。如果你想开始在多台机器上运行，从 conda 环境（或 virtualenv）开始通常会更容易。这样可以让你通过运行 `pip freeze` 来弄清楚依赖哪些包，以便在扩展时确保它们都在所有工作节点上。

虽然你可以直接运行 `pip install -U dask`，但我们更喜欢使用 conda 环境，因为这样可以更容易地将 Python 版本与集群上的版本匹配，从而允许我们将本地机器直接连接到集群。^(2) 如果你的机器上还没有 conda，[Miniforge](https://oreil.ly/qVDa7) 是在多个平台上快速安装 conda 的好方法。在新的 conda 环境中安装 Dask 如示例 2-1 所示。

#### 示例 2-1. 在新的 conda 环境中安装 Dask

```
conda create -n dask python=3.8.6  mamba -y
conda activate dask
mamba install --yes python==3.8.6 cytoolz dask==2021.7.0 numpy \
      pandas==1.3.0 beautifulsoup4 requests
```

这里我们安装特定版本的 Dask，而不是最新的版本。如果你计划稍后连接到集群，选择与集群上安装的相同版本的 Dask 会很有用。

## 注意

你不一定需要在本地安装 Dask。有一个[带有 Dask 的 BinderHub 示例](https://oreil.ly/EK5n5)和分布式选项，包括[来自 Dask 创建者的一个](https://oreil.ly/3UEq-)，你可以用来运行 Dask，以及其他提供商如[SaturnCloud](https://oreil.ly/_6SyV)。话虽如此，我们建议你即使最终使用这些服务之一，也要在本地安装 Dask。

## Hello World

现在你已经本地安装了 Dask，是时候尝试通过各种 API 提供的"Hello World"版本了。启动 Dask 有许多不同的选项。目前，你应该使用 `LocalCluster`，如示例 2-2 所示。

##### 示例 2-2. 使用 LocalCluster 启动 Dask

```
import dask
from dask.distributed import Client
client = Client() # 这里可以指定集群，默认为本地模式
```

### 任务 Hello World

Dask 的核心构建块之一是 `ounced`，它允许你并行运行函数。如果你在多台机器上运行 Dask，这些函数也可以分布（或分散）在不同的机器上。当你用 `dask.delayed` 包装一个函数并调用它时，你会得到一个"延迟"对象，代表期望的计算。当你创建延迟对象时，Dask 只是记下你可能想要它做什么。就像懒惰的青少年一样，你需要明确指示。你可以用 `dask.submit` 强制 Dask 开始计算值，它会产生一个"future"。你可以使用 `dask.compute` 来开始计算延迟对象和 future，并返回它们的值。^(3)

#### 睡眠任务

查看性能差异的一个简单方法是编写一个故意放慢的函数，如 `slow_task`，它调用 `sleep`。然后你可以比较 Dask 与"普通" Python 的性能，通过将函数映射到几个元素上，分别使用和不使用 `dask.delayed`，如示例 2-3 所示。

##### 示例 2-3. 睡眠任务

```
import timeit

def slow_task(x):
    import time
    time.sleep(2) # 做一些科学/业务相关的事情
    return x

things = range(10)

very_slow_result = map(slow_task, things)
slowish_result = map(dask.delayed(slow_task), things)

slow_time = timeit.timeit(lambda: list(very_slow_result), number=1)
fast_time = timeit.timeit(
    lambda: list(
        dask.compute(
            *slowish_result)),
    number=1)
print("In sequence {}, in parallel {}".format(slow_time, fast_time))
```

当我们运行这个示例时，得到 `In sequence 20.01662155520171, in parallel 6.259156636893749`，这表明 Dask 可以并行运行一些任务，但不是全部。^(4)

#### 嵌套任务

`dask.delayed` 的一个巧妙之处是，你可以在其他任务内部启动任务。^(5) 一个简单真实的例子是网络爬虫，当你访问一个网页时，你想获取该页面上的所有链接，如示例 2-1 所示。

##### 示例 2-4. 网络爬虫


 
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
                link_futures += crawl(link["href"],
                                      depth=(depth + 1),
                                      maxdepth=maxdepth)
                # Don't branch too much; we're still in local mode and the web is
                # big
                if c > maxlinks:
                    break
        for r in dask.compute(link_futures):
            links += r
        return links
    except requests.exceptions.InvalidSchema:
        return [] # Skip non-web links

dask.compute(crawl("http://holdenkarau.com/"))
```

## 注意

实际上，后台仍然涉及一些中心协调（包括调度器），但能够以这种嵌套方式编写代码的自由度是相当强大的。

我们在"任务依赖"中介绍了其他类型的任务依赖。

## 分布式集合

除了底层任务 API 之外，Dask 还有分布式集合。这些集合使你能够处理太大而无法放入单台机器的数据，并自然地在其上分布工作，这称为*数据并行性*。Dask 有一个无序集合称为*bag*（包），以及一个有序集合称为*array*（数组）。Dask 数组旨在实现部分 `ndarray` 接口，而 bag 更侧重于函数式编程（例如 `map` 和 `filter` 等操作）。你可以从文件加载 Dask 集合，获取本地集合并将其分发，或者获取 `dask.delayed` 任务的结果并将其转换为集合。

在分布式集合中，Dask 使用分区来分割 eb 分割数据。分区用于降低与逐行操作相比的调度成本，这在"分区/分块集合"中有更详细的介绍。

### Dask 数组

Dask 数组使你能够超越单台计算机上内存甚至磁盘的限制。许多标准 NumPy 操作都是开箱即用的，包括 `average` 和 `standard deviation` 等聚合操作。Dask 数组中的 `from_array` 函数将本地类数组集合转换为分布式集合。示例 2-5 展示了如何从本地数组创建分布式数组，然后计算平均值。

##### 示例 2-5. 创建分布式数组并计算平均值

```
import dask.array as da
distributed_array = da.from_array(list(range(0, 1000)))
avg = dask.compute(da.average(distributed_array))
```

与所有分布式集合一样，Dask 数组中昂贵的操作与本地数组中昂贵的操作不同。在下一章中，你将了解更多关于 Dask 数组的实现方式，并有望对它们的性能有更好的直觉。

从本地集合创建分布式集合使用了分布式计算的两个基本构建块，称为*scatter-gather 模式*。虽然原始数据集必须来自本地计算机，适合单台机器，但这已经扩展了你可以使用的处理器数量，以及可以利用的中间内存，使你能够更好地利用现代云基础设施并进行扩展。一个实际的用例是分布式网络爬虫，其中要爬取的种子 URL 列表可能是一个小数据集，但爬取时需要的内存可能要大一个数量级，这就需要分布式计算。

### Dask bag 和词频统计

Dask bag 比 Dask 数组实现了更多的函数式编程接口。大数据的"Hello World"是词频统计，这用函数式编程接口更容易实现。既然你已经创建了爬虫函数，你可以使用 示例 2-6 中的 `from_delayed` 函数将其输出转换为 Dask bag。

##### 示例 2-6. 将爬虫函数的输出转换为 Dask bag

```
import dask.bag as db
githubs = [
    "https://github.com/scalingpythonml/scalingpythonml",
    "https://github.com/dask/distributed"]
initial_bag = db.from_delayed(map(crawl, githubs))
```

现在你已经有了一个 Dask bag 集合，你可以在其上构建每个人都喜欢的词频统计示例。第一步是将你的文本 bag 转换为单词 bag，你可以通过使用 `map` 来实现（参见 示例 2-7）。一旦有了单词 bag，你可以使用 Dask 内置的 `frequency` 方法（参见 示例 2-8），或者使用函数式转换编写自己的 `frequency` 方法（参见 示例 2-9）。

##### 示例 2-7. 将文本 bag 转换为单词 bag

```
words_bag = initial_bag.map(
    lambda url_contents: url_contents[1].split(" ")).flatten()
```

##### 示例 2-8. 使用 Dask 内置的 `frequency` 方法

```
dask.compute(words_bag.frequencies())
```

##### 示例 2-9. 使用函数式转换编写自定义的 `frequency` 方法

```
def make_word_tuple(w):
    return (w, 1)

def get_word(word_count):
    return word_count[0]

def sum_word_counts(wc1, wc2):
    return (wc1[0], wc1[1] + wc2[1])

word_count = words_bag.map(make_word_tuple).foldby(get_word, sum_word_counts)
```

在 Dask bag 上，`foldby`、`frequency` 和许多其他归约操作返回单分区的 bag，这意味着归约后的数据需要适合单台计算机。Dask DataFrame 以不同方式处理归约，没有同样的限制。

## Dask DataFrame（Pandas/人们希望大数据成为的样子）

Pandas 是最流行的 Python 数据库之一，Dask 有一个 DataFrame 库实现了大部分 pandas API。得益于 Python 的鸭子类型，你通常可以用 Dask 的分布式 DataFrame 库替代 pandas。并非所有 API 都能完全以相同方式工作，有些部分尚未实现，因此请确保你有良好的测试覆盖。

## 警告

你对 pandas 中什么是慢什么是快的直觉并不能直接套用。我们将在"Dask DataFrames"中进一步探讨这一点。

为了说明如何使用 Dask DataFrame，我们将重新设计 示例 2-6 到 2-8 来使用它。与 Dask 的其他集合一样，你可以从本地集合、future 或分布式文件创建 DataFrame。既然你已经创建了爬虫函数，你可以使用 示例 2-6 中的 `from_delayed` 函数将其输出转换为 Dask bag。你可以使用 pandas API 如 `explode` 和 `value_counts`，而不是使用 `map` 和 `foldby`，如 示例 2-10 所示。

#### 示例 2-10. DataFrame 词频统计

```
import dask.dataframe as dd

@dask.delayed
def crawl_to_df(url, depth=0, maxdepth=1, maxlinks=4):
    import pandas as pd
    crawled = crawl(url, depth=depth, maxdepth=maxdepth, maxlinks=maxlinks)
    return pd.DataFrame(crawled.compute(), columns=[
                        "url", "text"]).set_index("url")

delayed_dfs = map(crawl_to_df, githubs)
initial_df = dd.from_delayed(delayed_dfs)
wc_df = initial_df.text.str.split().explode().value_counts()

dask.compute(wc_df)
```

# 总结

在本章中，你在本地机器上运行了 Dask，并浏览了 Dask 不同内置库的大多数"Hello World"（或入门）示例。后续章节将更详细地深入介绍这些不同工具。
```


 
既然你已经在本地机器上运行了 Dask，你可能会想跳到第 12 章，了解不同的部署机制。在大多数情况下，你可以在本地模式下运行示例，尽管有时会稍慢一些或规模较小。然而，下一章将探讨 Dask 的核心概念，其中一个即将介绍的示例强调了在多台机器上运行 Dask 的好处，而且在集群上通常更容易探索。如果你没有可用的集群，你可能希望使用 [MicroK8s](https://microk8s.io) 之类的工具来设置一个模拟集群。

^(1) 字数统计可能是一个有些老套的例子，但它是一个重要的例子，因为它既涵盖了可以用最少协调完成的工作（将文本拆分成单词），也涵盖了需要计算机之间协调的工作（对单词求和）。

^(2) 以这种方式部署 Dask 应用程序存在一些缺点，如第 12 章所述，但这可以是一种出色的调试技术。

^(3) 前提是它们能装入内存。

^(4) 当我们在集群上运行此操作时，性能会更差，因为与较小的延迟相比，将任务分发到远程计算机会产生开销。

^(5) 这与 Apache Spark 非常不同，在 Apache Spark 中只有驱动节点/头节点可以启动任务。

# 第 3 章 Dask 的工作原理：基础

既然你已经用 Dask 运行了前几个任务，现在是时候了解一下幕后发生的事情了。根据你是在本地使用 Dask 还是以分布式方式使用，行为可能会有所不同。虽然 Dask 在抽象化多线程或多服务器运行的许多细节方面做得很好，但扎实掌握 Dask 的工作方式将帮助你更好地决定如何使用它以及何时使用它。

要熟悉 Dask，你需要了解：

* Dask 能够运行的部署框架及其优缺点
* Dask 能够读取的数据类型，以及如何在 Dask 中与这些数据类型交互
* Dask 的计算模式，以及如何将你的想法转化为 Dask 代码
* 如何监控和故障排查

在本章中，我们将介绍这些概念中的每一个，并在本书的其余部分对它们进行更深入的阐述。

## 执行后端

Dask 有许多不同的执行后端，但我们发现将它们分为两组来思考最为容易：本地和分布式。使用本地后端时，你的规模受限于单台计算机的处理能力。本地后端还具有避免网络开销、更简单的库管理以及更低的资金成本等优势。^(1) Dask 的分布式后端有许多部署选项，从 Kubernetes 等集群管理器到类作业队列系统。

### 本地后端

Dask 的三个本地后端是单进程、多线程和多进程。单进程后端没有并行性，主要用于验证问题是否由并发引起。多线程和多进程后端适用于数据量较小或复制数据的成本高于计算时间的问题。

> **提示**
>
> 如果你没有配置特定的本地后端，Dask 会根据你正在使用的库来选择后端。

本地多线程调度器能够避免序列化数据和进程间通信成本。多线程后端适用于大部分计算发生在原生代码中、Python 之外的场景。许多数值库都是如此，例如 `pandas` 和 `NumPy`。如果这适用于你的情况，你可以配置 Dask 使用多线程，如示例 3-1 所示。

##### 示例 3-1 配置 Dask 使用多线程

```
dask.config.set(scheduler='threads')
```

如示例 3-2 所示，本地多进程后端比多线程有一些额外的开销，尽管在 Unix 和类 Unix  machine 系统上可以减少。^(2) 多进程后端通过启动单独的进程来避免 Python 的全局解释器锁。启动新进程比启动新线程更昂贵，而且 Dask 需要序列化在进程之间移动的数据。^(3)

##### 示例 3-2 配置 Dask 使用多进程后端

```
dask.config.set(scheduler='processes')
```

如果你在 Unix 系统上运行，可以使用 `forkserver`，如示例 3-3 所示，这将[减少启动每个 Python 解释器的开销](https://oreil.ly/U9voe)。使用 `forkserver` 不会减少通信开销。

##### 示例 3-3 配置 Dask 使用多进程 forkserver

```
dask.config.set({"multiprocessing.context": "forkserver",
                "scheduler": "processes"})
```

这种优化通常在 Windows 上不可用。

Dask 的本地后端是为性能而设计的，而不是为了测试你的代码是否能在分布式调度器上工作。要测试你的代码是否能在远程运行，你应该使用 Dask 的分布式调度器配合 `LocalCluster`。

## 分布式（Dask 客户端和调度器）

虽然 Dask 在本地可以很好地工作，但它的真正威力在于分布式调度器，有了它你可以将问题扩展到多台机器。由于单台机器的算力、存储和内存存在物理和财务限制，使用多台机器通常是最具成本效益的解决方案（有时也是唯一的解决方案）。分布式计算并非没有缺点；正如 Leslie Lamport 的名言所说："分布式系统是这样的系统：你甚至不知道其存在的一台计算机的故障，就可能导致你自己的计算机无法使用。"虽然 Dask 做了很多工作来限制这些故障（参见"容错"），但当你转向分布式系统时，你会接受一定程度的复杂性增加。

Dask 有一个分布式调度器后端，它可以与许多不同类型的集群通信，包括 `LocalCluster`。每种集群类型都在其自己的库中得到支持，该库调度 Dask 客户端随后连接的调度器。^(4) 使用分布式抽象 `dask.distributed` 可以在你当前使用的任何类型的集群之间提供可移植性，包括本地。如果你不使用 `dask.distributed`，Dask 仍然可以在本地计算机上完美运行，在这种情况下，你使用的是 Dask 库中提供的默认单机调度器。

Dask 客户端是你进入 Dask 分布式调度器的入口点。在本章中，我们将使用 Kubernetes 集群运行 Dask；如果你有其他类型的集群或想要了解更多细节，请参阅第 12 章。

### 自动扩缩容

通过自动扩缩容，Dask 可以根据你要求它运行的任务来增加或减少正在使用的计算机/资源。^(5) 例如，如果你有一个程序，使用许多计算机计算复杂的聚合，但随后主要对聚合后的数据进行操作，那么在聚合之后你需要的计算机数量可能会大幅减少。许多工作负载，包括机器学习，在整个运行期间并不需要相同数量的资源/计算机。


 
Dask 的一些集群后端（包括 Kubernetes）支持自动扩缩容，Dask 称之为`adaptive deployments`（自适应部署）。自动扩缩容主要适用于共享集群资源的场景，或者在按小时付费的云提供商上运行时。

## Dask 客户端的重要限制

Dask 的客户端不具备容错能力，因此虽然 Dask 可以处理其工作节点的故障，但如果客户端与调度器之间的连接中断，你的应用将会失败。常见的解决方法是将客户端与调度器部署在同一环境中，尽管这在一定程度上降低了将客户端和调度器作为独立组件的实用性。

## 分布式集群中的库和依赖

Dask 之所以强大，部分原因在于其所处的 Python 生态系统。虽然 Dask 会对我们的代码进行 pickle 或序列化（参见"序列化与 Pickling"），并发送到工作节点，但这并不包括我们所使用的库。要充分利用该生态系统，你需要能够使用额外的库。在探索阶段，通常会在运行时安装软件包，以便在需要时发现它们。

`PipInstall` 工作节点插件接受一个软件包列表，并在所有工作节点的运行时安装它们。回顾 示例 2-4，要安装 `bs4`，你可以调用 `distributed.diagnostics.plugin.PipInstall(["bs4"])`。Dask 启动的任何新工作节点都需要等待该软件包安装完成。`PipInstall` 插件非常适合快速原型设计，当你正在探索需要哪些软件包时。你可以将 `PipInstall` 视为笔记本中 `!pip install` 的替代方案，而不是使用虚拟环境。

为了避免每次启动新工作节点时安装软件包的延迟，你应该尝试预先安装库。每个集群管理器（例如 YARN、Kubernetes、Coiled、Saturn 等）都有自己的依赖管理方法。这可以在运行时或设置时完成，即预先安装软件包。不同集群管理器的具体细节在第 12 章](#ch12.xhtml_ch12)中介绍。

以 Kubernetes 为例，默认的启动脚本会检查一些关键环境变量（`EXTRA_APT_PACKAGES`、`EXTRA_CONDA_PACKAGES` 和 `EXTRA_PIP_PACKAGES`）是否存在，结合自定义的工作节点规格，可以在运行时添加依赖。其中一些（如 Coiled 和 Kubernetes）允许在构建工作节点镜像时添加依赖。另一些（如 YARN）则使用预分配的 conda/虚拟环境打包。

**警告**

在所有工作节点和客户端上安装相同版本的 Python 和库非常重要。不同版本的库可能导致完全失败，或者更隐蔽的数据正确性问题。

## Dask 的诊断用户界面

了解程序正在做什么时，你首先应该查看的应该是 Dask 的诊断 UI。该 UI 允许你查看 Dask 正在执行的内容、工作线程/进程/计算机的数量、内存利用率信息等。如果你在本地运行 Dask，通常可以在 `http://localhost:8787` 找到该 UI。

如果你使用 Dask 客户端连接到集群，UI 将在调度器节点上运行。你可以从 `client.dashboard_link` 获取仪表板的链接。

**提示**

对于远程笔记本用户，调度器节点的主机名可能无法直接从你的计算机访问。一种选择是使用 Jupyter 代理；例如，可以访问 `http://jupyter.example.com/user/username/proxy/dask-head-4c81d51e-3.jhub:8787/status` 来访问端点 `dask-head-4c81d51e-3.jhub:8787/status`。

图 3-1 展示了本章示例运行期间的 Dask UI。

![spwd 0301](img/spwd_0301.png)

**图 3-1.** Dask UI（[数字彩色版本](https://oreil.ly/PuWRN)）

该 UI 允许你查看 Dask 正在做什么、工作节点上存储了什么，以及探索执行图。我们将在"visualize"中再次讨论执行图。

## 序列化与 Pickling

分布式和并行系统依赖序列化（在 Python 中有时称为 `pickling`）来在进程之间共享数据和函数/代码。Dask 使用多种序列化技术来匹配用例，并在默认设置无法满足需求时提供按类扩展的钩子。

**警告**

我们通常在序列化失败时才会想到它（出现错误时），但同样重要的是，我们最终序列化的数据超过了需要——或者需要传输的数据量如此之大，以至于分发工作不再有益。

Cloudpickle 在 Dask 中序列化函数和通用 Python 类型。大多数 Python 代码不依赖于序列化函数，但集群计算通常需要。Cloudpickle 是一个为集群计算设计的项目，能够序列化和反序列化比 Python 内置 pickle 更多的函数。

**警告**

Dask 有自己的扩展序列化能力，但注册方法不会自动发送到工作节点，而且并不总是使用。

Dask 对 NumPy 数组、sparse 和 `cuPY` 有内置的特殊处理。这些序列化通常比默认序列化器更节省空间。当你创建一个包含这些类型之一且不需要任何特殊初始化的类时，应该从 `dask.distributed.protocol` 调用 `register_generic(YourClass)` 以利用 Dask 的特殊处理。

如果你有一个不可序列化的类，如 示例 3-4 所示，你可以对其进行包装以添加序列化函数，如 示例 3-5 所示。

### 示例 3-4. Dask 序列化失败

```
class ConnectionClass:
    def __init__(self, host, port):
        import socket
        self.socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.socket.connect((host, port))

@dask.delayed
def bad_fun(x):
    return ConnectionClass("www.scalingpythonml.com", 80)

## 序列化失败
if False:
    dask.compute(bad_fun(1))
```

### 示例 3-5. 自定义序列化

```
class SerConnectionClass:
    def __init__(self, conn):
        import socket
        self.conn = conn

    def __getstate__(self):
        state_dict = {
            "host": self.conn.socket.getpeername()[0],
            "port": self.conn.socket.getpeername()[1]}
        return state_dict

    def __setsate__(self, state):
        self.conn = ConnectionClass(state["host"], state["port"])
```

如果你控制原始类，也可以直接添加 `getstate`/`setstate` 方法，而不需要包装它。

**注意**

Dask 自动尝试压缩序列化数据，这通常会提高性能。你可以通过将 `distributed.comm.compression` 设置为 `None` 来禁用此功能。

## 分区/分块集合

分区使你能够控制用于处理数据的任务数量。如果你有数十亿行数据，为每一行使用一个任务意味着你在调度任务上花费的时间比实际工作本身还多。理解分区是充分利用 Dask 的关键。

Dask 对其不同集合的分区使用了略有不同的术语。在 Dask 中，分区影响数据在集群上的分布方式，适合问题的分区可以带来数量级的性能提升。分区有几个不同的方面，如每个分区的大小、分区数量，以及可选属性如分区键和排序与非排序。


 
分区的数量和大小密切相关，并影响最大并行度。分区过小或数量过多意味着 Dask 会花费更多时间在调度任务上，而不是执行任务。一般来说，最佳的分区大小在 100 MB 到 1 GB 左右，但如果每个元素的计算成本很高，较小的分区大小可能表现更好。

理想情况下，你的分区大小应该相近，以避免出现拖后腿的节点。当你拥有不同大小的分区时，这种情况被称为*倾斜*。导致倾斜的原因有很多，从输入文件大小到键倾斜（当有键时）不等。当数据过于倾斜时，你需要对数据进行重新分区。

#### 提示

Dask UI 是一个很好的地方，可以查看是否可能存在拖后腿的节点。

### Dask 数组

Dask 数组的分区被称为*块*，代表元素的数量。虽然 Dask 始终知道块的数量，但当你应用过滤器或加载数据时，Dask 并不知道每个块的大小。对 Dask 数组 *数组进行索引或切片需要 Dask 知道块的大小，以便找到包含所需元素的块。根据 Dask 数组的创建方式，Dask 可能知道也可能不知道每个块的大小。我们在第五章中会详细讨论这个问题。如果你想在 Dask 不知道块大小的情况下对数组进行索引，你需要先对数组调用 `compute_chunk_sizes()`。从本地集合创建 Dask 数组时，你可以指定目标块大小，如示例 3-6 所示。

##### 示例 3-6. 自定义数组块大小

```
distributed_array = da.from_array(list(range(0, 10000)), chunks=10)
```

分区/分块不必是静态的，`rechunk` 函数允许你更改 Dask 数组的块大小。

## Dask 袋

Dask 袋的分区被称为*分区*。与 Dask 数组不同，由于 Dask 袋不支持索引，Dask 不会跟踪每个分区中的元素数量。当你使用 `scatter` 时，Dask 会尽可能合理地对数据进行分区，但后续的迭代可能会改变每个分区内的元素数量。与 Dask 数组类似，从本地集合创建时，你可以指定袋的分区数量，只是参数名为 `npartitions` 而不是 `chunks`。

你可以通过调用 `repartition` 来更改袋中的分区数量，可以指定 `npartitions`（固定分区数）或 `partition_size`（每个分区的目标大小）。指定 `partition_size` 开销更大，因为 Dask 需要做一些额外的计算来确定匹配的分区数量。

你可以将数据视为有键的，当存在索引或数据可以通过某个值查找时，例如在哈希表中。虽然袋实现了 `groupBy` 等键控操作，将相同键的值组合在一起，但它们的分区对键没有任何概念，因此键控操作总是在所有分区上执行。^(8)

## Dask DataFrame

DataFrame 的分区选项最多。DataFrame 可以有不同大小的分区，以及已知或未知的分区。在未知分区的情况下，数据是分布式的，但 Dask 无法确定哪个分区持有特定的键。未知分区经常发生，因为任何可能改变键值的操作都会导致未知分区。DataFrame 上的 `known_divisions` 属性允许你查看 Dask 是否知道分区，`index` 属性则显示使用的分割和列。

如果 DataFrame 具有正确的分区，像 `groupBy` 这样的操作（通常涉及大量的节点间通信）可以用更少的通信来执行。按 ID 访问行要求 DataFrame 按该键分区。如果你想更改 DataFrame 分区的列，可以调用 `set_index` 来更改索引。设置索引与所有重新分区操作一样，涉及在工作人员之间复制数据，这被称为*洗牌*。

#### 提示

数据集的"正确"分区器不仅取决于数据，还取决于你的操作。

## 洗牌

洗牌是指在不同工作人员之间传输数据以重新分区。洗牌可能是显式操作的结果，如调用 `repartition`，也可能是隐式操作的结果，如按键分组数据或执行聚合。洗牌往往相对昂贵，因此减少洗牌次数和减少移动的数据量是有用的。

理解洗牌最直接的情况是你明确要求 Dask 重新分区数据。在这些情况下，你通常会看到多对多的工作人员通信，大部分数据需要通过网络移动。这自然比数据能够在本地处理的情况更昂贵，因为网络比 RAM 慢得多。

触发洗牌的另一个重要方式是隐式地通过归约/聚合。在这种情况下，如果归约或聚合的部分可以在移动数据之前应用，Dask 能够通过网络传输更少的数据，从而实现更快的洗牌。

#### 提示

有时你会看到被称为*map-side*和*reduce-side*的东西；这只是指洗牌之前和之后。

我们将在接下来的两章中探讨更多关于如何最小化洗牌影响的内容，届时我们会介绍聚合。

## 加载时的分区

到目前为止，你已经了解了如何从本地集合创建时控制分区，以及如何更改现有分布式集合的分区。从延迟任务创建集合时的分区通常是 1:1 的，每个延迟任务都是自己的分区。从文件加载数据时，分区变得更加复杂，涉及文件布局和压缩。一般来说，查看已加载数据的分区是一个好的做法，可以通过调用袋的 `npartitions`、数组的 `chunks` 或 DataFrame 的 `index` 来实现。

## 任务、图和惰性求值

任务是 Dask 用于实现 `dask.delayed`、future 和 Dask 集合操作的基本构建块。每个任务代表 Dask 无法进一步分解的一小块计算。任务通常是细粒度的，在计算结果时 Dask 会尝试将多个任务合并为单个执行。

## 惰性求值

Dask 的大部分都是惰性求值的，除了 Dask future 之外。惰性求值将组合计算的责任从你转移到调度器。这意味着 Dask 会在有意义时合并多个函数调用。不仅如此，如果只需要结构的某些部分，Dask 有时能够通过仅评估相关部分来优化（如 `head` 或 `tail` 调用）。^(9) 实现惰性求值需要 Dask 构建任务图。这个任务图也用于容错。

与 Dask 的大部分不同，future 是即时求值的，这限制了将它们链接在一起时的优化，因为调度器在开始执行第一个 future 时对全局的了解不够完整。Future 仍然会创建任务图，你可以在下一节中通过可视化来验证这一点。

与 Dask 的其他部分不同，future 是即时求值的，这限制了将它们链接在一起时的优化，因为调度器在开始执行第一个 future 时对全局的了解不够完整。Future 仍然创建任务图，你可以通过可视化来验证这一点，我们将在下一节中看到。

## 任务依赖


 
除了嵌套任务（如"嵌套任务"中所示），你还可以将`dask.delayed`对象作为另一个延迟计算的输入（参见示例 3-7），Dask 的`submit`/`compute`函数会为你构建任务图。

##### 示例 3-7. 任务依赖

```
@dask.delayed()
def string_magic(x, y):
    lower_x = x.lower()
    lower_y = y.lower()
    return (lower_x in lower_y) or (lower_y in lower_x)

@dask.delay️ed()
def gen(x):
    return x

f = gen("hello world")
compute = string_magic(f, f)
```

现在当你计算最终的组合值时，Dask 会使用其隐式任务图计算最终函数所需的所有其他值。

## 注意

你不需要传递真实值。例如，如果一个函数更新数据库，而你希望在其后运行另一个函数，你可以将其作为参数使用，即使你实际上并不需要它的 Python 返回值。

通过将延迟对象传递给其他延迟函数调用，你可以让 Dask 重用任务图中的共享节点，从而潜在地减少网络开销。

## 可视化

可视化任务图是学习任务图和未来调试的绝佳工具。`visualize`函数既在 Dask 库中定义，也在所有 Dask 对象上定义。与其在多个对象上分别调用`.visualize`，不如调用`dask.visualize`并传入你计划计算的对象列表，以查看 Dask 如何组合任务图。

你现在应该尝试可视化示例 2-6 到 2-9。当你在`words_bag.frequencies()`上调用`dask.visualize`时，你应该会得到类似于图 3-2 的结果。

![spwd 0302](img/spwd_0302.png)

###### 图 3-2. 可视化的词频统计任务图（重绘输出）

#### 提示

Dask UI 也会显示任务图的可视化表示，无需修改你的代码。

## 中间任务结果

中间任务结果通常会在依赖任务开始执行后立即被移除。当我们需要对同一块数据执行多次计算时，这可能不是最优的。一种解决方案是将所有执行合并到一次`dask.compute`调用中，这样 Dask 就能根据需要保留数据。这在交互式场景（我们无法预先知道计算内容）和迭代场景中都会失效。在这些情况下，某种形式的缓存或持久化可能会有所帮助。你将在本章后面学习如何应用缓存。

## 任务粒度

Dask 使用集中式调度器，这是许多系统的常见技术。然而，这意味着虽然一般任务调度开销为 1 毫秒，但随着系统中任务数量的增加，调度器可能成为瓶颈，开销也会增加。反直觉的是，这意味着随着系统规模的增长，我们可能会从更大、更粗粒度的任务中受益。

## 当任务图过大时

有时任务图本身可能变得过于庞大，Dask 难以处理。这个问题可能表现为客户端或调度器上的内存不足异常，或者更常见的是，作业随着迭代而变慢。这种情况最常出现在递归算法中。一个常见的例子是分布式交替最小二乘法，此时图可能变得过于昂贵而难以维护。

当遇到任务图过大的情况时，第一步是看看是否可以通过使用更大的工作块或切换算法来减少并行度。例如，如果我们考虑用递归计算的斐波那契数列，更好的选择是使用动态规划或记忆化解决方案，而不是试图用 Dask 分布式计算任务。

如果你有迭代算法，并且没有更好的方法来实现你的目标，你可以通过定期写出中间工作并重新加载来帮助 Dask。¹⁰ 通过这样做，Dask 不必跟踪创建数据所涉及的所有步骤，而只需要记住数据在哪里。接下来的两章将探讨如何为这些目的和其他目的高效地写入和加载数据。

#### 提示

在 Spark 中，等效的概念表示为`checkpointing`。

## 组合计算

要充分利用 Dask 的图优化，重要的是以更大的批次提交工作。首先，当你用`dask.compute`阻塞等待结果时，小批次会限制并行度。如果你有一个共享父节点——比如，同一数据上的两个结果——一起提交计算可以让 Dask 共享底层数据的计算。你可以通过在任务列表上调用`visualize`来验证 Dask 是否能够共享公共节点（例如，如果你取示例 2-8 和 2-9，并将两个任务一起可视化，你会在图 3-2 中看到共享节点）。

有时你无法一起提交计算，但你仍然知道你想重用某些数据。在这些情况下，你应该探索持久化。

## 持久化、缓存和记忆化

持久化允许你将指定的 Dask 集合保留在集群内存中。要持久化集合以供将来重用，只需在集合上调用`dask.persist`。如果你选择持久化，你将负责告诉 Dask 何时完成分布式集合的使用。与 Spark 不同，Dask 没有简单的`unpersist`等效功能；相反，你需要释放每个分区的底层 future，如示例 3-8 所示。

##### 示例 3-8. 使用 Dask 进行手动持久化和内存管理

```
df.persist
## 你对 DF 做一堆操作

## 我完成了！
from distributed.client import futures_of
list(map(lambda x: x.release(), futures_of(df)))
```

## 警告

一个常见的错误是持久化和缓存那些只使用一次或计算成本低廉的东西。

Dask 的本地模式有一个基于`cachey`的尽力而为缓存系统。由于这仅在本地模式下工作，我们不会详细介绍，但如果你在本地模式下运行，可以查看[本地缓存文档](https://oreil.ly/VFSVQ)。

## 警告

当你尝试以分布式方式使用 Dask 缓存时，Dask 不会报错；它只是不会工作。因此，当从本地迁移到分布式时，请务必检查 Dask 本地缓存的使用情况。

## 容错

在 Dask 等分布式系统中，`容错`通常指系统如何处理计算机、网络或程序故障。使用的计算机越多，容错就越重要。当你在单台计算机上使用 Dask 时，容错的概念不太重要，因为如果你的计算机故障了，就没有什么可恢复的。然而，当你有数百台机器时，机器故障的概率就会上升。Dask 的任务图用于提供其容错能力。¹¹ 分布式系统中有许多不同类型的故障，但幸运的是，其中许多都可以用相同的方式处理。

当调度器与工作者失去连接时，Dask 会自动重试任务。这个重试是通过使用 Dask 用于惰性计算的相同计算图来完成的。

## 警告

Dask 客户端对与调度器之间的网络问题**不**具备容错能力。你可以使用的一种缓解技术是在与调度器相同的网络中运行你的客户端。


 
机器故障是分布式系统中不可避免的事实。当工作节点发生故障时，Dask 会将其视为网络故障来处理，重试所有必要的任务。然而，Dask 无法从调度器或客户端代码的故障中恢复。因此，当你在共享环境中运行时，确保以高优先级运行客户端和调度器节点以避免抢占就显得尤为重要。

Dask 会自动重试导致工作节点退出或崩溃的软件故障。与机器故障类似，从 Dask 的角度来看，工作节点退出和网络故障看起来是一样的。

`IOError` 和 `OSError` 异常是 Dask 会重试的仅有的两类异常。如果工作进程引发了其中一种错误，该异常会被序列化并传输到调度器。Dask 的调度器随后会重试该任务。如果你的代码遇到了不应重试的 `IOError`（例如，网页不存在），你需要将其包装在另一个异常中，以防止 Dask 重试它。

由于 Dask 会重试失败的计算，因此需要特别注意副作用或修改值的情况。例如，如果你有一个 Dask bag 的交易记录，并在 `map` 操作中更新数据库，Dask 可能会多次重新执行该 bag 上的某些操作，导致数据库更新发生多次。如果我们考虑从 ATM 取款的情况，就可以看出这将导致一些不满意的客户和不正确的数据。相反，如果你需要修改少量数据，可以将它们带回本地集合。

如果你的程序遇到任何其他异常，Dask 会将异常返回到你的主线程。

## 结论

读完本章后，你应该已经对 Dask 如何扩展 Python 代码有了很好的理解。你现在应该了解分区的基础知识、为什么这很重要、任务大小以及 Dask 的容错方法。希望这能为你决定何时应用 Dask 做好准备，也为接下来几章深入探讨 Dask 的集合库打下基础。在下一章中，我们将重点介绍 Dask 的 DataFrame，因为它是 Dask 分布式集合中功能最完善的。

# 第 4 章 Dask DataFrame

Pandas DataFrame 虽然流行，但随着数据规模的增长，很快就会遇到内存限制，因为它们将所有数据都存储在内存中。Pandas DataFrame 拥有用于各种数据操作的强大 API，并且经常是许多分析和机器学习项目的起点。虽然 pandas 本身没有内置机器学习功能，但数据科学家经常在项目的探索阶段将其用于数据和特征准备。因此，扩展 pandas DataFrame 以处理大型数据集对许多数据科学家来说至关重要。大多数数据科学家已经熟悉 pandas 库，而 Dask 的 DataFrame 实现了 pandas API 的大部分功能，同时增加了扩展能力。

Dask 是首批实现 pandas API 可用子集的项目之一，但其他项目如 Spark 也添加了它们的方法。本章假设你已经对 pandas DataFrame API 有很好的理解；如果没有，你应该查看 *Python for Data Analysis*。

得益于鸭子类型，你通常可以用 Dask DataFrame 替代 pandas DataFrame，只需进行少量修改。然而，这种方法可能存在性能缺陷，并且某些功能并不存在。这些缺陷源于 Dask 的分布式并行特性，这会增加某些类型操作的通信成本。在本章中，你将学习如何最小化这些性能缺陷并解决任何缺失的功能。

Dask DataFrame 要求你的数据和计算都适合使用 pandas DataFrame。Dask 有用于非结构化数据的 bag、用于数组结构数据的 array、用于任意函数的 Dask delayed 接口，以及用于有状态操作的 actor。即使在小规模情况下，如果你不会考虑使用 pandas 来解决你的问题，Dask DataFrame 可能也不是正确的解决方案。

## Dask DataFrame 的构建方式

Dask DataFrame 建立在 pandas DataFrame 之上。每个分区都存储为一个 pandas DataFrame。使用 pandas DataFrame 作为分区简化了许多 API 的实现。这对于基于行的操作尤其如此，Dask 会将函数调用传递给每个 pandas DataFrame。

Dask DataFrame 的大多数分布式组件使用三个核心构建块：`map_partitions`、`reduction` 和 `rolling`。你通常不需要直接调用这些函数；你会使用更高级别的 API。但理解这些函数及其工作原理对于理解 Dask 的工作方式很重要。`shuffle` 是分布式 DataFrame 用于重新组织数据的关键构建块。与其他构建块不同，打仗你可能会更频繁地直接使用它，因为 Dask 无法抽象掉分区。

## 加载和写入

数据分析的价值取决于它能够访问的数据，而我们的洞察只有在转化为行动时才有帮助。由于并非所有数据都在 Dask 中，因此从外部世界读取和写入数据至关重要。到目前为止，本书中的示例主要使用了本地集合，但你还有更多选择。

Dask 支持读取和写入许多标准文件格式和文件系统。这些格式包括 CSV、HDF、固定宽度、Parquet 和 ORC。Dask 支持许多标准分布式文件系统，从 HDFS 到 S3，以及从常规文件系统读取。


 
对于 Dask 来说，最重要的是分布式文件系统允许多台计算机读取和写入同一组文件。分布式文件系统通常将数据存储在多台计算机上，从而可以存储比单台计算机所能容纳的更多的数据。通常（但并非总是），分布式文件系统还具有容错能力（通过复制实现）。分布式文件系统可能与您习惯使用的文件系统存在重要的性能差异，因此浏览您所使用的文件系统的用户文档非常重要。需要注意的一些事项包括块大小（通常不希望写入比这更小的文件，因为其余部分都是浪费的空间）、延迟和一致性保证。

#### 提示

在 Dask 中读取常规本地文件可能会比较复杂，因为文件需要存在于所有工作节点上。如果文件仅存在于头节点上，请考虑将其复制到 S3 或 NFS 等分布式文件系统，或者在本地加载并使用 Dask 的 `client.scatter` 函数来分发数据（如果数据足够小）。文件足够小`可能`表明您尚未需要 Dask，除非对它们的处理复杂或缓慢。

## 格式

Dask 的 DataFrame 加载和写入函数以 `to_` 或 `read_` 为前缀。每种格式都有自己的配置，但一般来说，第一个位置参数是要读取的数据的位置。该位置可以是文件通配路径（例如，`s3://test-bucket/magic/*`）、文件列表或常规文件位置。

## 注意

通配路径仅支持支持目录列表的文件系统。例如，它们在 HTTP 上不起作用。

加载数据时，拥有正确数量的分区将加快所有操作的速度。有时无法以正确数量的分区加载数据，在这种情况下，您可以在加载后对数据进行重新分区。如前所述，更多的分区允许更多的并行性，但会带来非零的开销。不同的格式控制这一点的方式略有不同。HDF 采用 `chunksize`，表示每个分区的行数。Parquet 也采用 `split_row_groups`，它接受一个整数，表示 Parquet 文件中所需的逻辑分区数，Dask 会将整个集合分割成这些块或更少的块。如果未指定，默认行为是每个分区对应一个 Parquet 文件。基于文本的格式（CSV、固定宽度等）采用 `blocksize` 参数，其含义与 Parquet 的 `chunksize` 相同，但最大值为 64 MB。您可以通过加载数据集并查看任务和分区数量随更小的目标大小而增加来验证这一点，如示例 4-1 所示。

##### 示例 4-1. 使用 1 KB 块加载 CSV 的 Dask DataFrame

```
many_chunks = dd.read_csv(url, blocksize="1kb")
many_chunks.index
```

加载 CSV 和 JSON 文件可能比 Parquet 更复杂，而且其他自描述数据类型没有任何编码的模式信息。Dask DataFrame 需要知道不同列的类型才能正确序列化数据。默认情况下，Dask 会自动查看前几行记录并猜测每列的数据类型。这个过程称为模式推断，它可能相当慢。

不幸的是，模式推断并不总是有效。例如，如果您尝试从 `https://gender-pay-gap.service.gov.uk/viewing/download-data/2021` 加载英国的性别薪酬差距数据，当您访问数据时，如示例 4-2 所示，您将收到 "Mismatched dtypes found in `pd.read_csv`/`pd.read_table`" 的错误。当 Dask 的列类型推断不正确时，您可以通过指定 `dtype` 参数来覆盖它（按列），如示例 4-3 所示。

##### 示例 4-2. 完全依赖推断加载 CSV 的 Dask DataFrame

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021")
```

##### 示例 4-3. 加载 CSV 并指定数据类型的 Dask DataFrame

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    dtype={'CompanyNumber': 'str', 'DiffMeanHourlyPercent': 'float64'})
```

## 注意

理论上，您可以通过 `sample` 参数指定更多字节来让 Dask 采样更多记录，但这目前无法解决问题。当前的采样代码并不严格遵守请求的字节数。

即使模式推断没有返回错误，依赖它也存在一些缺点。模式推断涉及采样数据，因此其结果既是概率性的又很慢。如果可以的话，您应该使用自描述格式或以其他方式避免模式推断；您的数据加载将更快更可靠。您可能遇到的一些常见自描述格式包括 Parquet、Avro 和 ORC。

读写新的文件格式是一项很大的工作，尤其是如果没有现有的 Python 库的话。如果有现有库，您可能会发现将原始数据读取到 bag 中并用 `map` 函数解析它会更容易，我们将在下一章进一步探讨。

#### 提示

Dask 在加载时不会检测已排序的数据。相反，如果您有预先排序的数据，在设置索引时添加 `sorted=true` 参数以利用您已经排序的数据，这是您将在下一节中学习的步骤。但是，如果在数据未排序时指定此参数，可能会导致静默数据损坏。

您还可以将 Dask 连接到数据库或微服务。关系数据库是一种出色的工具，通常在简单读写方面都相当高性能。关系数据库通常支持分布式部署，即数据在多个节点上分割，这主要用于大型数据集。关系数据库往往擅长大规模处理事务，但在同一节点上运行分析功能可能会遇到问题。Dask 可用于高效地读取和计算 SQL 数据库。

您可以使用 Dask 对 SQLAlchemy 的内置支持来加载 SQL 数据库。为了让 Dask 在多台机器上分割查询，您需要给它一个索引键。通常 SQL 数据库会有一个主键或数字索引键可用于此目的（例如，`read_sql_table("customers", index_col="customer_id")`）。示例 4-4 展示了这一点。

##### 示例 4-4. 使用 Dask DataFrame 从 SQL 读取和写入

```
from sqlite3 import connect
from sqlalchemy import sql
import dask.dataframe as dd

#sqlite connection
db_conn = "sqlite://fake_school.sql"
db = connect(db_conn)

col_student_num = sql.column("student_number")
col_grade = sql.column("grade")
tbl_transcript = sql.table("transcripts")

select_statement = sql.select([col_student_num,
                              col_grade]
                              ).select_from(tbl_transcript)

#read from sql db
ddf = dd.read_sql_query(select_stmt,
                        npartitions=4,
                        index_col=col_student_num,
                        con=db_conn)

#alternatively, read whole table
ddf = dd.read_sql_table("transcripts",
                        db_conn,
                        index_col="student_number",
                        npartitions=4
                        )

#do_some_ETL...

#save to db
ddf.to_sql("transcript_analytics",
           uri=db_conn,
           if_exists='replace',
           schema=None,
           index=False
           )
```

更高级的数据库或微服务连接最好使用 bag 接口并编写自定义加载代码来实现，您将在下一章中了解更多相关内容。

## 文件系统


 
加载数据可能是一项相当繁重的工作，并且会成为瓶颈，因此 Dask 像处理大多数其他任务一样将其分布式化。如果你使用的是 Dask distributed，每个工作节点都必须能够访问文件才能实现并行加载。与其将文件复制到每个工作节点，不如使用网络文件系统让所有人都能访问这些文件。Dask 的文件访问层使用 FSSPEC 库（来自 intake 项目）来访问不同的文件系统。由于 FSSPEC 支持多种文件系统，它不会为每个支持的文件系统都安装所需的依赖。使用 示例 4-5 中的代码可以查看哪些文件系统受支持，哪些需要额外的包。

##### 示例 4-5. 获取 FSSPEC 支持的文件系统列表

```
from fsspec.registry import known_implementations
known_implementations
```

许多文件系统需要某种配置、终端节点或凭证。通常，像 MinIO 这样的新文件系统会提供与 S3 兼容的 API，但会重载终端节点，需要一些额外的配置才能正常工作。在 Dask 中，你可以通过 `storage_options` 向读写函数指定配置参数。每个人的配置可能都会有所不同。Dask 会将你的 `storage_options` 字典作为关键字参数传递给底层的 FSSPEC 实现。例如，我的 MinIO `storage_options` 配置如 示例 4-6 所示。

##### 示例 4-6. 配置 Dask 与 MinIO 通信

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

## 索引

对 DataFrame 进行索引是 pandas 的强大功能之一，但在迁移到 Dask 这样的分布式系统时会受到一些限制。由于 Dask 不跟踪每个分区的大小，因此不支持按行进行位置索引。你可以对列使用位置索引，也可以对列或行使用标签索引。

索引通常用于过滤数据，只保留你需要的部分。我们在处理旧金山 COVID-19 数据时就使用了索引，只查看所有疫苗接种状态人群的病例率，如 示例 4-7 所示。

##### 示例 4-7. Dask DataFrame 索引

```
mini_sf_covid_df = (sf_covid_df
                    [sf_covid_df['vaccination_status'] == 'All']
                    [['specimen_collection_date', 'new_cases']])
```

如果你确实需要按行进行位置索引，可以通过计算每个分区的大小并据此选择所需的分区子集来实现。这种方式非常低效，因此 Dask 避免直接实现它；在这样做之前，请慎重考虑。

## 洗牌

如前一章所述，洗牌操作代价高昂。洗牌之所以昂贵，主要原因是数据在进程间移动的序列化开销，以及相对于从内存读取数据而言网络速度较慢。这些成本会随着被洗牌数据量的增加而增加，因此 Dask 有一些技术来减少需要洗牌的数据量。这些技术依赖于特定的数据属性或正在执行的操作。

## 滑动窗口和 map_overlap

一种可能触发洗牌需求的情况是滑动窗口，即在分区的边缘，你的函数需要从相邻分区获取一些记录。Dask DataFrame 有一个特殊的 `map_overlap` 函数，你可以在其中指定要传输的行的*向前看*窗口（也称为*前瞻*窗口）和*向后看*窗口（也称为*回顾*窗口）（可以是整数或时间差）。利用这一点的最简单例子是滚动平均，如 示例 4-8 所示。

##### 示例 4-8. Dask DataFrame 滚动平均

```
def process_overlap_window(df):
    return df.rolling('5D').mean()

rolling_avg = partitioned_df.map_overlap(
    process_overlap_window,
    pd.Timedelta('5D'),
    0)
```

使用 `map_overlap` 可以让 Dask 只传输所需的数据。要使此实现正确工作，你的最小分区大小必须大于最大的窗口。

## 警告

Dask 的滑动窗口不会跨多个分区。如果你的 partitioned_df 分区方式使得向前看或向后看的范围大于相邻分区的长度，结果将会失败或不正确。Dask 会对时间差向前看进行验证，但不会对向后看或整数向前看进行此类检查。

解决 Dask 单分区向前看/向后看限制的一种有效但昂贵的技术是对 Dask DataFrame 进行 `repartition`。

## 聚合

聚合是另一种可以减少需要通过网络传输的数据量的特殊情况。聚合是组合 EFA 组合记录的函数。如果你来自 map/reduce 或 Spark 背景，`reduceByKey` 就是经典的聚合。聚合可以是"按键"的，也可以是在整个 DataFrame 上全局进行的。

要按键聚合，你首先需要使用代表键的列或用于聚合的键函数调用 `groupby`。例如，调用 `df.groupby("PostCode")` 会按邮政编码对 DataFrame 进行分组，调用 `df.groupby(["PostCode", "SicCodes"])` 则使用列的组合进行分组。就函数而言，许多与 pandas 相同的聚合函数都可用，但 Dask 中聚合的性能与本地 pandas DataFrame 有很大不同。

#### 提示

如果你按分区键进行聚合，Dask 可以在不需要洗牌的情况下计算聚合。

加速聚合的第一种方法是减少你正在聚合的列，因为最快的数据处理就是不处理数据。最后，在可能的情况下，同时进行多个聚合可以减少相同数据需要被洗牌的的次数。因此，如果你需要计算平均值和最大值，你应该同时计算两者（见 示例 4-9）。

##### 示例 4-9. Dask DataFrame 最大值和平均值

```
dask.compute(
    raw_grouped[["new_cases"]].max(),
    raw_grouped[["new_cases"]].mean())
```

对于 Dask 这样的分布式系统，如果聚合可以部分求值然后合并，你就可以在洗牌前预先合并一些记录。并非所有部分聚合都是平等的。部分聚合的关键在于，与原始多个值相比，合并相同键的值时数据量是否减少。

最高效的聚合无论记录数量多少都只占用次线性空间。其中一些，如 `sum`、`count`、`first`、`minimum`、`maximum`、`mean` 和 `standard deviation`，可以占用恒定空间。更复杂的任务，如分位数和不同值计数，也有次线性近似选项。这些近似选项可能很有用，因为精确答案可能需要线性增长的存储空间。

有些聚合函数的增长不是次线性的，但往往或可能不会增长得太快。计算不同值的数量就属于这一类，但如果你的所有值都是唯一的，就没有空间节省。

要利用高效的聚合，你需要使用 Dask 的内置聚合，或者使用 Dask 的聚合类编写自己的聚合。只要可能，就使用内置聚合。内置聚合不仅所需工作量更少，而且通常更快。并非所有 pandas 聚合都在 Dask 中直接支持，因此有时你唯一的选择就是编写自己的聚合。


 
如果你选择编写自己的聚合函数，需要定义三个函数：`chunk` 用于处理每个分组/分区/数据块，`agg` 用于在分区之间合并 `chunk` 的结果，以及（可选的）`finalize` 用于获取 `agg` 的结果并生成最终值。

理解如何使用部分聚合的最快方法是查看一个使用了全部三个函数的示例。使用 示例 4-10 中的加权平均值可以帮助你思考每个函数需要什么。第一个函数需要计算加权值和权重。`agg` 函数通过将元组的每一侧相加来合并这些值。最后，`finalize` 函数用总和除以权重。

##### 示例 4-10. Dask 自定义聚合

```
## 编写自定义加权平均值，我们得到的是 DataFrameGroupBy
## 包含多列，或者每个数据块的 SeriesGroupBy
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

在某些情况下，例如纯求和，你不需要对 `agg` 的输出进行任何后处理，因此可以跳过 `finalize` 函数。

并非所有聚合都必须按键进行；你也可以跨所有行计算聚合。然而，Dask 的自定义聚合接口仅通过按键操作暴露。

Dask 内置的完整 DataFrame 聚合使用一个名为 `apply_contact_apply` 的底层接口来进行部分聚合。与其学习两个不同的部分聚合 API，我们更倾向于通过提供一个常量分组函数来进行静态 `groupby`。这样，我们只需要了解一种聚合接口。你可以用它来计算整个 DataFrame 的 COVID-19 汇总数据，如 示例 4-11 所示。

##### 示例 4-11. 跨整个 DataFrame 进行聚合

```
raw_grouped = sf_covid_df.groupby(lambda x: 0)
```

当内置聚合存在时，它很可能比我们编写的任何代码都要好。有时部分聚合只是部分实现，例如 Dask 的 HyperLogLog：它仅针对完整 DataFrame 实现。你通常可以通过复制 `chunk` 函数、使用 `combine` 参数作为 `agg`、使用 `aggregate` 参数作为 `finalize`，来使用 `apply_contact_apply` 或 `aca` 转换简单聚合。这在 示例 4-12 中通过移植 Dask 的 HyperLogLog 实现来展示。

##### 示例 4-12. 在 `dd.Aggregation` 中包装 Dask 的 HyperLogLog

```
## 在 dd.Aggregation 中包装 Dask 的 hyperloglog

from dask.dataframe import hyperloglog

approx_unique = dd.Aggregation(
    name='approx_unique',
    chunk=hyperloglog.compute_hll_array,
    agg=hyperloglog.reduce_state,
    finalize=hyperloglog.estimate_count)

aggregated = (df_diff_with_emp_size.groupby("PostCode")
              ["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean))
```

缓慢/低效的聚合（或那些很可能导致内存不足异常的聚合）使用的存储空间与被聚合的记录数成正比。这个缓慢类别中的例子包括生成列表和朴素地计算精确分位数。^( 4) 对于这些缓慢聚合，使用 Dask 的聚合类相比 `apply` API 没有任何优势，你可能希望为了简洁而使用 `apply` API。例如，如果你只是想要按邮政代码列出的雇主 ID 列表，与其编写三个函数，不如使用像 `df.groupby("PostCode")["EmployerId"].apply(lambda g: list(g))` 这样的单行代码。Dask 将 `apply` 函数实现为完整 shuffle，这将在下一节中介绍。

## 警告

当你使用 `apply` 函数时，Dask 无法应用部分聚合。

## 完整 Shuffle 和分区

如果某个操作在 Dask 中似乎比在使用本地 DataFrame 时更慢，可能是因为它需要完整 shuffle。一个例子是排序，这在分布式系统中本质上开销很大，因为它通常需要 shuffle。完整 shuffle 有时是在 Dask 中工作不可避免的一部分。反直觉的是，虽然完整 shuffle 本身很慢，但你可以利用它们来加速将来发生在相同分组键上的所有操作。正如在聚合部分提到的，触发完整 shuffle 的一种方式是在分区未对齐时使用 `apply` 方法。

### 分区

你最常使用完整 shuffle 来重新分区数据。在处理聚合、滚动窗口或查找/索引时，拥有正确的分区非常重要。正如在滚动窗口部分讨论的，Dask 无法进行超过一个分区的前瞻或后顾，因此拥有正确的分区对于获得正确结果是必需的。对于大多数其他操作，不正确的分区会减慢你的作业速度。

Dask 有三种主要方法来控制 DataFrame 的分区：`set_index`、`repartition` 和 `shuffle`（参见 表 4-1）。当更改分区到新的键/索引时使用 `set_index`。`repartition` 保持相同的键/索引但更改分割点。`repartition` 和 `set_index` 接受类似的参数，`repartition` 不接收索引键名。一般来说，如果你不更改用于索引的列，应该使用 `repartition`。`shuffle` 略有不同，因为它不会产生 `groupby` 等操作可以利用的已知分区方案。

表 4-1. 控制分区的函数

| 方法 | 更改索引键 | 设置分区数量 | 产生已知的分区方案 | 理想使用场景 |
| --- | --- | --- | --- | --- |
| `set_index` | 是 | 是 | 是 | 更改索引键 |
| `repartition` | 否 | 是 | 是 | 增加/减少分区数量 |
| `shuffle` | 否 | 是 | 否 | 键的分布倾斜^(a) |

^(a) 对键进行哈希分布，如果键是唯一的（但聚集的），可以帮助随机分布倾斜的数据。

为 DataFrame 获取正确分区的第一步是决定是否需要索引。索引在按索引值过滤数据、索引、分组以及几乎所有其他按键操作时都很有用。一个这样的按键操作是 `groupby`，其中被分组的列可能是键的良好候选。如果你在某一列上使用滚动窗口，该列必须是键，这使得选择键相对容易。一旦决定了索引，你可以用索引的有序对调用 `set_index`（例如，`set_index("PostCode")`）。这在大多数情况下会导致 shuffle，所以这是调整分区大小的好时机。

#### 提示

如果你不确定当前用于分区的键是什么，可以检查 `index` 属性来查看分区键。


 
 选定键之后，下一个问题是如何确定分区的大小。"分区/分块集合"中的建议通常也适用于此：分区数量要足够让每个机器都保持忙碌，但要记住 100 MB 到 1 GB 这个一般最佳范围。如果给定目标分区数，Dask 通常会计算相当均匀的拆分。^5 幸运的是，`set_index` 也接受 `npartitions` 参数。要按邮政编码重新分区数据，分为 10 个分区，你可以添加 `set_index("PostCode", npartitions=10)`；否则 Dask 将默认使用输入分区的数量。

如果你计划使用滚动窗口，你可能需要确保每个分区覆盖正确的大小（就键范围而言）。要在 `set_index` 中完成这一点，你需要计算自己的分区边界（divisions），以确保每个分区包含正确范围的记录。分区边界指定为一个列表，从第一个分区的最小值开始，到最后一个分区的最大值结束。中间的每个值都是构成 Dask DataFrame 的各个 pandas DataFrame 之间的"切分"点。要创建一个分区为 `[0, 100) [100, 200), [200, 300), [300, 500)` 的 DataFrame，你可以 `df.set_index("NumEmployees", divisions=[0, 100, 200, 300, 500])`。类似地，对于日期范围以支持从 COVID-19 疫情大约开始到今天的最多七天滚动窗口，参见示例 4-13。

##### 示例 4-13. 使用 `set_index` 实现 Dask DataFrame 滚动窗口

```
divisions = pd.date_range(
    start="2021-01-01",
    end=datetime.today(),
    freq='7D').tolist()
partitioned_df_as_part_of_set_index = mini_sf_covid_df.set_index(
    'specimen_collection_date', divisions=divisions)
```

## 警告

对于滚动时间窗口，Dask 假设你的分区索引是单调递增的。^6

到目前为止，你必须指定分区数量或具体的分区边界，但你可能想知道 Dask 是否能自己解决这个问题。幸运的是，Dask 的 repartition 函数能够根据给定的目标大小自动选择分区边界，如示例 4-14 所示。然而，这样做有不可忽视的代价，因为 Dask 必须评估 DataFrame 以及重新分区本身。

##### 示例 4-14. Dask DataFrame 自动分区

```
reparted = indexed.repartition(partition_size="20kb")
```

## 警告

Dask 的 `set_index` 有类似的 `partition_size` 参数，但截至本文撰写时，[仅用于减少分区数量](https://oreil.ly/3I9Gm)。

正如你在本章开头看到的，写入 DataFrame 时，每个分区会被分配到自己的文件中，但有时这可能导致文件过大或过小。有些工具只能接受一个文件作为输入，因此你需要将所有数据重新分区为单个分区。在其他时候，数据存储系统针对特定文件大小进行了优化，比如 HDFS 的默认块大小为 128 MB。好消息是，`repartition` 和 `set_index` 等技术可以为你解决这些问题。

## 易并行操作

Dask 的 `map_partitions` 函数将函数应用于底层 pandas DataFrame 的每个分区，结果也是一个 pandas DataFrame。使用 `map_partitions` 实现的函数是*易并行*的，因为它们不需要任何工作人员之间的数据传输。^7 Dask 使用 `map_partitions` 实现 `map`，以及许多逐行操作。如果你想使用某个缺失的逐行操作，可以自己实现，如示例 4-15 所示。

##### 示例 4-15. Dask DataFrame `fillna`

```
def fillna(df):
    return df.fillna(value={"PostCode": "UNKNOWN"}).fillna(value=0)

new_df = df.map_partitions(fillna)
# 由于索引中可能存在 NA，清除分区/分区边界信息
new_df.clear_divisions()
```

你不限于调用 pandas 内置函数。只要你的函数接受并返回 DataFrame，你就可以在 `map_partitions` 中做任何你想做的事情。

完整的 pandas API 太长，无法在本章中全部涵盖，但如果一个函数可以逐行操作，而无需了解前面或后面的行，那么它可能已经在 Dask DataFrame 中使用 `map_partitions` 实现了。

在 DataFrame 上使用 `map_partitions` 时，你可以更改每行的任何内容，包括用于分区的键。如果你*确实*更改了分区键中的值，你*必须*么使用 `clear_divisions()` 清除结果 DataFrame 上的分区信息，*要么*使用 `set_index` 指定正确的索引，这将在下一节中了解更多。

## 警告

错误的分区信息可能导致错误的结果，而不仅仅是异常，因为 Dask 可能会遗漏相关数据。

## 处理多个 DataFrame

Pandas 和 Dask 有四个用于组合 DataFrame 的常用函数。最基础的是 `concat` 函数，它允许你在任何轴上连接 DataFrame。在 Dask 中连接 DataFrame 通常较慢，因为它涉及工作人员之间的通信。其他三个函数是 `join`、`merge` 和 `append`，它们都在 `concat` Comprehensive 上实现了常见情况的特殊用例，并有略微不同的性能考量。拥有良好的分区/分区（就键选择和分区数量而言）在处理多个 DataFrame 时会产生巨大影响。

Dask 的 `join` 和 `merge` 函数接受大多数标准 pandas 参数，以及一个额外的可选参数 `npartitions`。`npartitions` 指定目标输出分区数，但仅用于哈希连接（你将在"多 DataFrame 内部原理"中了解）。两个函数都会在需要时自动重新分区输入 DataFrame。这很好，因为你可能不知道分区情况，但由于重新分区可能很慢，当你不期望需要任何分区更改时，显式使用较低级别的 `concat` 函数可以帮助及早发现性能问题。Dask 的 `join` 仅在进行*左*连接或*外*连接类型时才能一次接受两个以上的 DataFrame。

#### 提示

Dask 有特殊逻辑来加速多 DataFrame 连接，因此在大多数情况下，与其执行 `a.join(b).join(c).join(d).join(e)`，不如执行 `a.join([b, c, d, e])` 更有利。然而，如果你正在用一个小数据集执行左连接，那么第一种语法可能更高效。

当你按行组合或 `concat` DataFrame 时（类似于 SQL 的 UNION），性能取决于被组合 DataFrame 的分区是否*良好有序*。如果所有分区都已知，且前一个 DataFrame 的最大分区低于后一个 DataFrame 的最小分区，我们称一系列 DataFrame 的分区是良好有序的。如果任何输入的分区未知，Dask 将产生没有已知分区的输出。在所有分区都已知的情况下，Dask 将基于行的连接视为仅元数据更改，不会执行任何洗牌。这要求分区之间没有重叠。还有一个额外的 `interleave_partitions` 参数，它会将基于行的组合的连接类型更改为没有输入分区限制的类型，并产生一个已知的分区器。具有已知分区器的 Dask DataFrame 可以支持更快的按键查找和操作。


 
Dask 基于列的 `concat`（类似于 SQL JOIN）对其合并的 DataFrame 的分区/划分也有限制。Dask 版本的 `concat` 仅支持内连接或完全外连接，不支持左连接或右连接。基于列的连接要求所有输入都具有已知的分区器，并且结果 DataFrame 也具有已知的分区。拥有已知的分区器对于后续的连接操作非常有用。

## 警告

当在具有未知分区的 DataFrame 上按行操作时，不要使用 Dask 的 `concat`，因为它很可能会返回错误的结果。^(8)

## 多 DataFrame 内部机制

Dask 使用四种技术——哈希（hash）、广播（broadcast）、分区（partitioned）和 `stack_partitions`——来合并 DataFrame，每种技术的性能差异很大。这四个函数与你选择的连接函数并非一一对应。相反，Dask 会根据索引、分区和请求的连接类型（例如，外连接/左连接/内连接）来选择技术。三种基于列的连接技术是哈希连接、广播连接和分区连接。在进行基于行的组合（例如，`append`）时，Dask 有一种称为 `stack_partitions` 的特殊技术，速度极快。重要的是你要了解每种技术的性能以及导致 Dask 选择每种方法的条件：

### 哈希连接

当没有其他连接技术适用时，Dask 使用的默认方法。哈希连接会对所有输入 DataFrame 的数据进行洗牌，以在目标键上进行分区。它们使用键的哈希值，这会导致 DataFrame 不处于任何特定顺序。因此，哈希连接的结果没有任何已知的分区。

### 广播连接

适用于将大型 DataFrame 与小型 DataFrame 进行连接。在广播连接中，Dask 将较小的 DataFrame 分发到所有工作节点。这意味着较小的 DataFrame 必须能够放入内存中。要告诉 Dask 某个 DataFrame 是广播的良好候选者，你需要确保它全部存储在一个分区中，例如通过调用 `repartition(npartitions=1)`。

### 分区连接

当沿着索引组合 DataFrame 时发生，此时所有 DataFrame 的分区/划分都是已知的。由于输入分区是已知的，Dask 能够在 DataFrame 之间对齐分区，从而减少数据传输，因为每个输出分区拥有的输入少于完整的一组。

由于分区连接和广播连接更快，做一些工作来帮助 Dask 是值得的。例如，将几个具有已知且对齐的分区/划分的 DataFrame 与一个未对齐的 DataFrame 连接，将导致昂贵的哈希连接。相反，尝试在剩余的 DataFrame 上设置索引和分区，或者先连接成本较低的 DataFrame，然后再执行昂贵的连接。

第四种技术 `stack_partitions` 与其他选项不同，因为它不涉及任何数据移动。相反，结果 DataFrame 的分区列表是输入 DataFrame 的上游分区的并集。Dask 将 `stack_partitions` 用于大多数基于行的组合，除非所有输入 DataFrame 的分区都是已知的、它们排序不良，并且你要求 Dask 进行 `interleave_partitions`。只有当输入分区已知且排序良好时，`stack_partitions` 技术才能在其输出中提供已知的分区。如果所有分区都是已知的但排序不良，并且你设置了 `interleave_partitions`，Dask 将改用分区连接。虽然这种方法相对便宜，但它并非没有代价，而且可能导致分区数量过多，需要你重新分区。

## 缺失的功能

并非所有多 DataFrame 操作都已实现，例如 `compare`，这引出了下一节关于 Dask DataFrame 局限性的内容。

## 不适用的场景

Dask 的 DataFrame 实现了大部分但并非全部的 pandas DataFrame API。部分 pandas API 未在 Dask 中实现是因为开发时间的问题。其他部分未使用是为了避免暴露可能会出乎意料地慢的 API。

有时 API 只是缺少一些小部分，因为 pandas 和 Dask 都在积极开发中。一个例子是来自 Example 2-10 的 `split` 函数。在本地 pandas 中，你可以不执行 `split().explode()`，而是调用 `split(expand=true)`。如果你有兴趣，其中一些缺失的部分可以成为你参与并[为 Dask 项目做出贡献](https://oreil.ly/Txd_R)的绝佳机会。

有些库的并行化效果不如其他库。在这些情况下，常见的方法是尝试将数据过滤或聚合到足以在本地表示的程度，然后将本地库应用于数据。例如，对于绘图，通常预先聚合计数或随机抽样并绘制结果。

虽然大部分 pandas DataFrame API 都能工作，但在替换为 Dask DataFrame 之前，确保你有良好的测试覆盖来捕获不适用的场景是很重要的。

## 更慢的情况

通常，使用 Dask DataFrame 会提升性能，但并非总是如此。一般来说，较小的数据集在本地 pandas 中表现更好。如前所述，涉及洗牌的任何操作在分布式系统中通常都比在本地慢。迭代算法也可能产生大型操作图，与传统的贪婪求值相比，在 Dask 中求值较慢。

有些问题通常不适合数据并行计算。例如，写入具有单个锁的数据存储时，更多的并行写入者会增加锁争用，可能比单线程写入更慢。在这些情况下，你有时可以重新分区数据或将各个分区单独写入以避免锁争用。

## 处理递归算法

Dask 的惰性求值由其血缘图驱动，通常是有益的，允许它自动组合步骤。然而，当图变得太大时，Dask 可能难以管理它，这通常表现为驱动进程或笔记本变慢，有时表现为内存不足异常。幸运的是，你可以通过将 DataFrame 写出并重新读入来解决这个问题。通常，Parquet 是执行此操作的最佳格式，因为它空间高效且自描述，因此不需要模式推断。

## 重复计算的数据

惰性求值的另一个挑战是，如果你想多次重用某个元素。例如，假设你想加载几个 DataFrame，然后计算多条信息。你可以通过运行 `client.persist(collection)` 让 Dask 将集合（包括 DataFrame、series 等）保留在内存中。并非所有重复计算的数据都需要避免；例如，如果加载 DataFrame 足够快，不持久化它们也可能是可以接受的。

## 警告

与 Dask 中的其他函数一样，`persist()` 不会修改 DataFrame——如果你在其上调用函数，你的数据仍将被重新计算。这与 Apache Spark 明显不同。

## 其他函数的差异

出于性能原因，Dask DataFrame 的各个部分的行为与本地 DataFrame 略有不同：

`reset_index`

索引将在每个分区从零重新开始。

`kurtosis`

此函数不会过滤掉 NaN，并使用 SciPy 默认值。

`concat`

不强制转换类别类型，而是将每个类别类型扩展为与其连接的所有类别的并集。

`sort_values`

Dask 仅支持单列排序。

Joining multiple DataFrames

当同时连接两个以上的 DataFrame 时，连接理论上的连接类型必须是外连接或左连接。


 
将代码迁移到使用 D DataFrame 时，每当使用这些函数时都应特别小心，因为它们可能无法完全按照您预期的轴工作。先从小规模开始，并测试数字的正确性，因为问题往往难以追踪。

将现有的 pandas 代码迁移到 D 时，可以考虑使用本地单机版本生成测试数据集来对比结果，以确保所有更改都是有意为之。

## 使用 D DataFrame 进行数据科学：综合运用

D DataFrame 已被证明是大数据应用中的流行框架，因此我们想重点介绍一个常见用例及其注意事项。在这里，我们使用一个经典的数据科学挑战数据集——纽约市黄色出租车数据，并介绍处理该数据集的数据工程师可能会考虑的问题。在后续介绍机器学习工作负载的章节中，我们将使用许多 DataFrame 工具来进一步构建。

## 决定使用 D

如前所述，D 在数据并行任务方面表现出色。特别适合的是已经以列式格式（如 Parquet）提供的数据集。我们还会评估数据的存储位置，例如 S3 或其他远程存储选项。许多数据科学家和工程师可能拥有无法容纳在单台机器上或由于合规性限制而无法本地存储的数据集。D 的设计非常适合这些用例。

我们的纽约出租车数据符合所有这些标准：数据由纽约市以 Parquet 格式存储在 S3 中，并且由于按日期分区，可以轻松地进行上下扩展。此外，我们评估认为数据已经是结构化的，因此可以使用 D DataFrame。由于 D DataFrame 和 pandas DataFrame 相似，我们还可以使用许多现有的 pandas 工作流程。我们可以对这些进行采样，在较小的开发环境中进行探索性数据分析，然后扩展到完整数据集，全部使用相同的代码。请注意，在示例 4-16 中，我们使用行组来指定分块行为。

### 示例 4-16. D DataFrame 加载多个 Parquet 文件

```
filename = './nyc_taxi/*.parquet'
df_x = dd.read_parquet(
    filename,
    split_row_groups=2
)
```

## 使用 D 进行探索性数据分析

数据科学的第一步通常包括探索性数据分析（EDA），即理解数据集并绘制其形状。在这里，我们使用 D DataFrame 来介绍该过程，并检查由于 pandas DataFrame 和 D DataFrame 之间的细微差异而产生的常见故障排除问题。

## 加载数据

第一次将数据加载到开发环境时，您可能会遇到块大小问题或模式问题。虽然 D 尝试推断两者，但有时无法做到。块大小问题通常会在您对简单代码调用 `.compute()` 时显现，看到一个工作人员达到内存上限。在这种情况下，需要一些手动工作来确定合适的块大小。模式问题会在读取数据时显示为错误或警告，或者以后以微妙的方式出现，例如 `float32` 和 `float64` 不匹配。如果您已经知道模式，最好在读取时通过指定 `dtypes` 来强制执行。

当您进一步探索数据集时，可能会遇到默认以您不喜欢的格式打印的数据，例如科学记数法。控制这一点的是通过 pandas，而不是 D 本身。D 隐式调用 pandas，因此您取您想使用 pandas 显式设置您喜欢的格式。

数据的汇总统计工作与 pandas 的 `.describe()` 相同，以及指定的百分位数或 `.quantile()`。如果您运行多个这样的操作，请记住将它们多个计算链接在一起，这将节省来回计算的时间。使用 D DataFrame 的 `describe` 如示例 4-17 所示。

### 示例 4-17. D DataFrame 描述具有美观格式的百分位数

```
import pandas as pd

pd.set_option('display.float_format', lambda x: '%.5f' % x)
df.describe(percentiles=[.25, .5, .75]).compute()
```

## 绘制数据

绘制数据通常是了解数据集的重要步骤。绘制大数据是一个棘手的问题。作为数据工程师，我们通常通过首先处理较小的采样数据集来解决这个问题。为此，D 将与 Python 绘图库（如 matplotlib 或 seaborn）一起工作，就像 pandas 一样。D DataFrame 的优势在于，我们现在能够根据需要绘制整个数据集。我们可以将绘图框架与 D 结合使用来绘制整个数据集。在这里，D 进行过滤，在分布式工作器上进行聚合，然后收集到一个工作器，交给 matplotlib 等非分布式库进行渲染。绘制 D DataFrame 如示例 4-18 所示。

### 示例 4-18. D DataFrame 绘制行程距离

```
import matplotlib.pyplot as plt
import seaborn as sns arduous
import numpy as np

get_ipython().run_line_magic('matplotlib', 'inline')
sns.set(style="white", palette="muted", color_codes=True)
f, axes = plt.subplots(1, 1, figsize=(11, 7), sharex=True)
sns.despine(left=True)
sns.distplot(
    np.log(
        df['trip_distance'].values +
        1),
    axlabel='Log(trip_distance)',
    label='log(trip_distance)',
    bins=50,
    color="r")
plt.setp(axes, yticks=[])
plt.tight_layout()
plt.show()
```

> **提示**
> 
> 请注意，如果您习惯于 NumPy 的逻辑，在绘图时需要考虑 D DataFrame 层。例如，NumPy 用户会熟悉使用 `df[col].values` 语法来定义绘图变量。`.values` 在 D 中意味着不同的操作；我们应该传递 `df[col]` 代替。

## 检查数据

Pandas DataFrame 用户会熟悉使用 `.loc()` 和 `.iloc()` 来检查特定行或列的数据。这种逻辑也适用于 D DataFrame，但 `.iloc()` 的行为存在重要差异。

足够大的 D DataFrame 将包含多个 pandas DataFrame。这改变了我们对编号和索引寻址的思考方式。例如，`.iloc()`（一种按位置访问索引的方式）对于 D 来说并不完全相同，因为每个较小的 DataFrame 都有自己的 `.iloc()` 值，而 D 不跟踪每个较小 DataFrame 的大小。换句话说，全局索引值对 D 来说难以确定，因为 D 必须迭代地遍历每个 DataFrame 才能到达某个索引。用户应该检查其 DataFrame 上的 `.iloc()`，确保索引返回正确的值。

> **提示**
> 
> 请注意，调用 `.reset_index()` 等方法可能会重置每个较小 DataFrame 中的索引，当用户调用 `.iloc()` 时可能会返回多个值。

## 结论

在本章中，您已经学会了如何理解哪些操作在 D 中可能比您预期的要慢。您还掌握了许多处理 pandas DataFrame 和 D DataFrame 之间性能差异的技术。通过了解 D DataFrame 性能可能无法满足您需求的情况，您也了解了哪些问题不适合 D。为了将所有这些综合运用，您还了解了 D DataFrame 的 IO 选项。从这里开始，您将继续学习 D 的其他集合，以及如何超越集合。

在本章中，您已经了解了可能导致 D DataFrame 行为不同或比您预期更慢的原因。这种对 D DataFrame 实现方式的理解也可以帮助您决定分布式 Data 四面体是否适合您的问题。您还看到了如何将单台机器无法处理的数据集导入和导出 D 的 DataFrame。


 
 ^(1) 请参阅"分区/分块集合"以回顾分区相关内容。

^(2) [FSSPEC 文档](https://oreil.ly/ZfcRv)包含了配置每个后端的具体细节。

^(3) 这可能导致在执行聚合时出现内存不足异常。存储的线性增长要求（在常数因子范围内）所有数据必须能够容纳在单个进程中，这限制了 Dask 的有效性。

^(4) 精确分位数的替代算法依赖于更多的混洗来减少空间开销。

^(5) 对于已知的分区器，键偏斜可能使这成为不可能。

^(6) 严格递增且没有重复值（例如，1, 4, 7 是单调递增的，但 1, 4, 4, 7 不是）。

^(7) [易并行问题](https://oreil.ly/30938)是指分布式计算和通信开销较低的问题。

^(8) 当不存在索引时，Dask 假设索引是对齐的。

# 第 5 章 Dask 的集合

到目前为止，你已经了解了 Dask 的基本构建方式，以及 Dask 如何使用这些构建块来支持 DataFrame 的数据科学工作。本章将探讨 Dask 的 bag 和 array 接口在哪些方面更为合适——相对于 DataFrame 而言，它们常常被忽视。正如"Hello Worlds"中提到的，Dask bag 实现了常见的函数式 API，而 Dask array 实现了 NumPy 数组的一个子集。

> **提示**
>
> 理解分区对于理解集合至关重要。如果你跳过了"分区/分块集合"，现在是时候回去看看了。

### Dask 数组

Dask 数组实现了 NumPy `ndarray` 接口的一个子集，使其非常适合将使用 NumPy 的代码移植到 Dask 上运行。你对上一章 DataFrame 的大部分理解都可以迁移到 Dask 数组，同时你对 `ndarray` 的大部分理解也同样适用。

### 常见用例

Dask 数组的一些常见用例包括：

* 大规模成像和天文数据
* 气象数据
* 多维数据

与 Dask DataFrame 和 pandas 类似，如果在较小规模的问题上你不会使用 `nparray`，那么 Dask 数组可能也不是正确的解决方案。

### 何时不使用 Dask 数组

如果你的数据能够放入单台计算机的内存中，使用 Dask 数组相比 `nparray` 不太可能带来太多好处，尤其是与 Numba 等本地加速器相比。Numba 非常适合对本地任务进行向量化和并行化，无论是否使用图形处理单元（GPU）。你可以在有或没有 Dask 的情况下使用 Numba，我们将在第 10 章中介绍如何进一步使用 Numba 加速 Dask 数组。

Dask 数组与其本地对应物一样，要求数据必须是同一类型。这意味着它们不能用于半结构化或混合类型数据（例如字符串和整数）。

### 加载/保存

与 Dask DataFrame 一样，加载和写入函数以 `to_` 或 `read_` 作为前缀。每种格式都有自己的配置，但一般来说，第一个位置参数是要读取的数据位置。该位置可以是文件的通配符路径（例如，`s3://test-bucket/magic/*`）、文件列表或常规文件位置。

Dask 数组支持读取以下格式：

* zarr
* npy 堆栈（仅限本地磁盘）

以及读取和写入：

* hdf5
* zarr
* tiledb
* npy 堆栈（仅限本地磁盘）

此外，你可以将 Dask 数组转换为 Dask bag 和 DataFrame（前提是类型兼容）。正如你可能注意到的，Dask 支持的数组读取格式没有你预期的那么多，这为 bag 的绝佳用途提供了机会（在下一节中介绍）。

## 缺失的功能

虽然 Dask 数组实现了大量的 `ndarray` API，但尚未完全覆盖。与 Dask DataFrame 一样，有些遗漏是故意的（例如，`sort`、大部分 `linalg` 等，这些会很慢），而其他部分只是因为还没有人有时间实现。

### Dask 特有函数

由于 Dask 数组的分区特性（与分布式 DataFrame 一样）使性能表现有所不同，因此有一些 Dask 数组特有的函数在 `numpy.linalg` 中找不到：

`map_overlap`

你可以将其用于数据的任何窗口视图，与 Dask DataFrame 上的 `map_overlap` 类似。

`map_blocks`

这类似于 Dask DataFrame 的 `map_partitions`，你可以用它来实现标准 Dask 库尚未实现的易并行操作，包括 NumPy 中的新元素级函数。

`topk`

这返回数组的前 k 个元素，而不是完全排序（这要昂贵得多）。^(1)

`compute_chunk_sizes`

Dask 需要知道块大小以支持索引；如果数组的块大小未知，你可以调用此函数。

这些特殊函数在底层常规集合中不存在，因为它们在非并行/非分布式环境中无法提供相同的性能优势。

## Dask Bag

继续与 Python 内部数据结构进行类比，你可以将 bag 视为略有不同的列表或集合。Bag 类似于列表，但没有顺序的概念（因此没有索引操作）。或者，如果你将 bag 视为集合，它们之间的区别在于 bag 允许重复。Dask 的 bag 对其包含的内容限制最少，相应地 API 也最少。事实上，示例 2-6 到 2-9 已经涵盖了 bag 的大部分核心 API。

> **提示**
>
> 对于来自 Apache Spark 的用户，Dask bag 与 Spark 的 RDD 最为接近。

### 常见用例

当数据结构未知或不一致时，bag 是一个绝佳的选择。一些常见的用例如下：

* 将一组 `dask.delayed` 调用组合在一起——例如，用于加载"杂乱"或非结构化（或不受支持）的数据。
* "清洗"（或添加结构到）非结构化数据（如 JSON）。
* 在固定范围内并行化一组任务——例如，如果你想调用 API 100 次，但你对细节不太挑剔。
* 兜底：如果数据不适合任何其他集合类型，bag 就是你的朋友。

我们认为 Dask bag 最常见的用例是加载杂乱数据或 Dask 没有内置支持的数据。

### Dask Bag 的加载和保存

Dask bag 内置了文本文件的读取器 `read_text` 和 avro 文件的读取器 `read_avro`。同样，你可以将 Dask bag 写入文本文件和 avro 文件，但结果必须是可序列化的。当 Dask 的内置数据读取工具不够用时，通常会使用 bag，因此下一节将深入探讨如何超越这两种内置格式。

### 使用 Dask Bag 加载杂乱数据

通常，加载杂乱数据的目标是将其转换为结构化格式以进行进一步处理，或者至少提取你感兴趣的组件。虽然你的数据格式可能会有所不同，但本节将介绍加载一些杂乱的 JSON 然后提取一些相关字段的过程。别担心——我们会在不同格式或来源可能需要不同技术的地方指出来。


 
对于杂乱的文本数据，这在 JSON 中很常见，你可以通过使用 bags 的 `read_text` 函数来加载数据，从而节省一些时间。`read_text` 函数默认按行分割记录；然而，许多格式无法按行处理。如果你想让每个完整的文件作为一个完整的记录，而不是被分割，可以将 `linedelimiter` 参数设置为一个不存在的值。通常 REST API 会将结果作为子组件返回，因此在示例 5-1 中，我们加载了[美国食品药品监督管理局（FDA）召回数据集](https://oreil.ly/3Xmd_)，并将其精简到我们关心的部分。FDA 召回数据集是一个极好的真实世界嵌套数据集示例，常见于 JSON 数据中，直接在 DataFrame 中处理可能会很困难。

##### 示例 5-1. 预处理 JSON

```
def make_url(idx):
    page_size = 100
    start = idx * page_size
    u = f"https://api.fda.gov/food/enforcement.json?limit={page_size}&skip={start}"
    return u

urls = list(map(make_url, range(0, 10)))
# Since they are multi-line json we can't use the default \n line delim
raw_json = bag.read_text(urls, linedelimiter="NODELIM")

def clean_records(raw_records):
    import json
    # We don't need the meta field just the results field
    return json.loads(raw_records)["results"]

cleaned_records = raw_json.map(clean_records).flatten()
# And now we can convert it to a DataFrame
df = bag.Bag.to_dataframe(cleaned_records)
```

如果你需要从不受支持的来源（如自定义存储系统）或二进制格式（如 protocol buffers 或 Flexible Image Transport System）加载数据，你需要使用更低级别的 API。对于仍然存储在 FSSPEC 支持的文件系统（如 S3）中的二进制文件，你可以尝试示例 5-2 中的模式。

##### 示例 5-2. 从 FSSPEC 支持的文件系统加载 PDF

```
def discover_files(path: str):
    (fs, fspath) = fsspec.core.url_to_fs(path)
    return (fs, fs.expand_path(fspath, recursive="true"))

def load_file(fs, file):
    """Load (and initially process) the data."""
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
    contents = bag_filenames.map(lambda f: load_file(fs, f))
    return contents
```

如果你没有使用 FSSPEC 支持的文件系统，你仍然可以加载数据，如示例 5-3 所示。

##### 示例 5-3. 使用纯自定义函数加载数据

```
def special_load_function(x):
    ## Do your special loading logic in this function, like reading a database
    return ["Timbit", "Is", "Awesome"][0: x % 4]

partitions = bag.from_sequence(range(20), npartitions=5)
raw_data = partitions.map(special_load_function).flatten()
```

## 注意

以这种方式加载数据要求每个文件能够放入一个工作节点/执行器中。如果无法满足这一点，事情会变得更加复杂。实现可分割的数据读取器超出了本书的范围，但你可以查看 Dask 的内部 IO 库（文本是最简单的）来获取一些灵感。

有时，对于嵌套的目录结构，创建文件列表可能需要很长时间。在这种情况下，并行化文件列表的生成也是值得的。有多种不同的技术可以并行化文件列表，但为了简单起见，我们在示例 5-4 中展示了并行递归列表。

##### 示例 5-4. 并行（递归）列出文件

```
def parallel_recursive_list(path: str, fs=None) -> List[str]:
    print(f"Listing {path}")
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    infos = fs.ls(path, detail=True)
    # Above could throw PermissionError, but if we can't list the dir it's
    # probably wrong so let it bubble up
    files = []
    dirs = []
    for i in infos:
        if i["type"] == "directory":
            # You can speed this up by using futures; covered in Chapter 6
            dir_list = dask.delayed(parallel_recursive_list)(i["name"], fs=fs)
            dirs += dir_list
        else:
            files.append(i["name"])
    for sub_files in dask.compute(dirs):
        files.extend(sub_files)
    return files
```

#### 提示

你不一定非要自己进行目录列表。值得检查一下是否有元数据存储，如 Hive 或 Iceberg，它们可以给你文件列表，而无需所有这些缓慢的 API 调用。

这种方法有一些缺点： namely，所有文件名都会返回到一个单点——但这很少是问题。然而，如果仅仅是你的文件列表就太大而无法放入内存，你会想要尝试一种递归算法用于目录发现，然后使用一种迭代算法用于文件列表，将文件名保留在 bag 中。^2 代码会变得更加复杂，如示例 5-5 所示，所以最后这种方法很少被使用。

##### 示例 5-5. 并行列出文件而不收集到驱动程序

```
def parallel_list_directories_recursive(path: str, fs=None) -> List[str]:
    """
    Recursively find all the sub-directories.
    """
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    # Ideally, we could filter for directories here, but fsspec lacks that (for
    # now)
    infos = fs.ls(path, detail=True)
    # Above could throw PermissionError, but if we can't list the dir, it's
    # probably wrong, so let it bubble up
    dirs = []
    result = []
    for i in infos:
        if i["type"] == "directory":
            # You can speed this up by using futures; covered in Chapter 6
            result.append(i["name"])
            dir_list = dask.delayed(
                parallel_list_directories_recursive)(i["name"], fs=fs)
            dirs += dir_list
    for sub_dirs in dask.compute(dirs):
        result.extend(sub_dirs)
    return result

def list_files(path: str, fs=None) -> List[str]:
    """List files at a given depth with no recursion."""
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    # Ideally, we could filter for directories here, but fsspec lacks that (for
    # now)
    return map(lambda i: i["name"], filter(
        lambda i: i["type"] == "directory", fs.ls(path, detail=True)))

def parallel_list_large(path: str, npartitions=None, fs=None) -> bag:
    """
    Find all of the files (potentially too large to fit on the head node).
    """
    directories = parallel_list_directories_recursive(path, fs=fs)
    dir_bag = dask.bag.from_sequence(directories, npartitions=npartitions)
    return dir_bag.map(lambda dir: list_files(dir, fs=fs)).flatten()
```

使用 FSSPEC 的完全迭代算法不会比简单的列表更快，因为 FSSPEC 不支持仅查询目录。

## 局限性

Dask bags 不太适合大多数归约或洗牌操作，因为其核心的 `reduction` 函数会将结果归约到一个分区，要求所有数据都能**在一台机器上**容纳。你可以合理地使用纯常数空间的聚合，如 `mean`、`min` 和 `max`。然而，大多数时候当你发现自己试图聚合数据时，应该考虑使用 `bag.Bag.to_dataframe` 将 bag 转换为 DataFrame。

#### 提示


 
三种 Dask 数据类型（`bag`、`array` 和 `DataFrame`）都有转换为其他数据类型的方法。不过，某些转换需要特别注意。例如，将 Dask `DataFrame` 转换为 Dask `array` 时，如果查看生成的形状，结果数组会包含 `NaN`。这是因为 Dask `DataFrame` 不会跟踪每个 `DataFrame` 块中的行数。

## 结论

虽然 Dask `DataFrames` 使用最为广泛，但 Dask `arrays` 和 `bags` 也有其用武之地。你可以使用 Dask `arrays` 来加速和并行化大型多维数组处理。Dask `bags` 允许你处理无法很好地放入 `DataFrame` 的数据，例如 PDF 或多维嵌套数据。与 Dask `DataFrames` 相比，这些集合受到的关注和积极开发要少得多，但在你的工作流中仍可能占有一席之地。在下一章中，你将了解如何为 Dask 程序添加状态，包括对 Dask 集合执行操作。

^(1) [`topk`](https://oreil.ly/vUjgv) 提取每个分区的前 k 个元素，然后只需从每个分区中洗牌 k 个元素。

^(2) 迭代算法涉及使用 `while` 或 `for` 等结构，而不是对同一函数进行递归调用。

# 第 6 章 高级任务调度：Futures 及其相关功能

Dask 的计算流程遵循以下四个主要逻辑步骤，这些步骤可以针对每个任务并发地、递归地执行：

1. 收集并读取输入数据。
2. 定义并构建计算图，表示需要对数据执行的一组计算。
3. 运行计算（当你运行 `.compute()` 时发生）。
4. 将结果作为数据传递给下一步。

现在我们来介绍使用 futures 控制此流程的更多方法。到目前为止，你在 Dask 中看到的主要是惰性操作，即 Dask 直到有东西强制计算时才会执行工作。这种模式有许多好处，包括允许 Dask 的优化器在合理时合并步骤。然而，并非所有任务都适合惰性求值。一个不适合惰性求值的常见模式是*即发即忘*（fire-and-forget），即我们调用一个函数是为了其副作用^(1)，而不关心其输出。尝试用惰性求值（例如 `dask.delayed`）来表达这一点会导致不必要的阻塞以强制计算。当你不需要惰性求值时，可以探索 Dask 的 futures。Futures 的用途远不止即发即忘，你可以从中获取结果。本章将探讨 futures 的一些常见用例。

> **注意**
>
> 你可能已经从 Python 中熟悉了 futures。Dask 的 futures 是 Python `concurrent.futures` 库的扩展，允许你在其位置使用它们。类似于使用 Dask `DataFrames` 替代 pandas `DataFrames`，行为可能会有所不同（尽管这里的差异较小）。

Dask futures 是 Dask 分布式客户端库的一部分，因此你需要通过 `from dask.distributed import Client` 导入它来开始使用。

> **提示**
>
> 尽管名称如此，你可以在本地使用 Dask 的分布式客户端。有关不同的本地部署类型，请参阅"分布式（Dask 客户端和调度器）"。

## 再谈惰性求值与及早求值

及早求值是编程中最常见的求值形式，包括在 Python 中。虽然大多数及早求值是阻塞式的——即程序在结果完成之前不会执行到下一条语句——但你仍然可以有异步/非阻塞的及早求值。Futures 是表示非阻塞及早计算的一种方式。

与惰性求值相比，非阻塞及早求值仍有一些潜在的缺点。其中一些挑战包括：

- 无法合并相邻阶段（有时称为流水线化）
- 不必要的计算：
  - Dask 的优化器无法检测重复的子图。
  - 即使没有任何东西依赖于 future 的结果，它也可能会被计算。^(2)
- Future 启动并阻塞其他 futures 时可能产生过度的阻塞
- 需要更仔细的内存管理

并非所有 Python 代码都是及早求值的。在 Python 3 中，一些内置函数使用惰性求值，例如 `map` 等运算符返回迭代器，仅在请求时才求值元素。

## Futures 的用例

许多常见用例都可以通过谨慎使用 futures 来加速：

**与其他异步服务器集成（如 Tornado）**

虽然我们通常认为大多数时候 Dask 不是"热路径"的正确解决方案，但也有例外，例如动态计算的分析仪表板。

**请求/响应模式**

调用远程服务并（稍后）阻塞其结果。这可以包括查询数据库、远程过程调用，甚至网站等服务。

**IO**

输入/输出通常可能很慢，但你知道你希望它们尽快开始发生。

**超时**

有时你只关心是否能在一定时间内获得结果。例如，考虑一个增强型 ML 模型，你需要在一定时间范围内做出决策，快速收集所有可用模型的分数，并直觉地跳过任何耗时太长的模型。

**即发即忘**

有时你可能不关心函数调用的结果，但你确实希望确保它被调用。Futures 允许你确保计算发生，而无需阻塞结果。

**Actors**

调用 actors 的结果是 futures。我们在下一章介绍 actors。

在 Dask 中启动 futures 是非阻塞的，而计算任务是阻塞的。这意味着当你向 Dask 提交 future 时，虽然它立即开始工作，但它不会阻止（或阻塞）你的程序继续执行。

## 启动 Futures

启动 Dask futures 的语法与 `dask.delayed` 略有不同。Dask futures 从 Dask 分布式客户端启动，使用 `submit` 启动单个 future，或使用 `map` 启动多个 future，如示例 6-1 所示。

##### 示例 6-1 启动 futures

```
from dask.distributed import Client
client = Client()

def slow(x):
    time.sleep(3 * x)
    return 3 * x

slow_future = client.submit(slow, 1)
slow_futures = client.map(slow, range(1, 5))
```

与 `dask.delayed` 不同，future 一旦启动，Dask 就开始计算其值。

> **注意**
>
> 虽然此 `map` 与 Dask `bags` 上的 `map` 有些相似，但每个项目都会产生一个独立的任务，而 `bags` 能够将任务分组到分区中以减少开销（尽管它们是惰性求值的）。

Dask 中的一些操作，如对 Dask 集合的 `persist()`，在底层使用 futures。你可以通过调用 `futures_of` 来获取持久化集合的 futures。这些 futures 遵循与你自行启动的 futures 相同的生命周期。

## Future 生命周期

Futures 的生命周期与 `dask.delayed` 不同，除了及早计算之外。使用 `dask.delayed` 时，中间计算会自动清理；然而，Dask futures 的结果会一直存储，直到 future 被显式取消或其在 Python 中的引用被垃圾回收。如果你不再需要 future 的值，可以通过调用 `.cancel` 来取消它，并释放其占用的任何存储空间或核心。Future 生命周期如示例 6-2 所示。

##### 示例 6-2 Future 生命周期


 
 ```
myfuture = client.submit(slow, 5) # 开始运行
myfuture = None sold # future 可能被垃圾回收，然后停止，因为没有其他引用

myfuture = client.submit(slow, 5) # 开始运行
del myfuture # future 可能被垃圾回收，然后停止，因为没有其他引用

myfuture = client.submit(slow, 5) # 开始运行
# Future 停止运行，任何其他引用指向已取消的 future
myfuture.cancel()
```

取消 future 的行为与删除或依赖垃圾回收不同。如果存在对 future 的另一个引用，那么删除或将单个引用设置为 `None` 不会取消该 future。这意味着结果将保留在 Dask 中。另一方面，取消 future 的缺点是，如果你判断错误且 future 的值是必需的，这将导致错误。

## 警告

在 Jupyter notebook 中使用 Dask 时，notebook 可能会"保留"任何先前单元格的结果，因此即使 future 未命名，它也会保留在 Dask 中。对于那些感兴趣的人，[Discourse 上有一个讨论](https://oreil.ly/zyy2H)提供了更多背景信息。

future 的字符串表示将显示其生命周期中的状态（例如，`Future: slow status: cancelled,`）。

## 即发即弃

有时你不再需要某个 future，但你也不想取消它。这种模式称为即发即弃。这对于写入数据、更新数据库或其他副作用等操作最为有用。如果丢失了对 future 的所有引用，垃圾回收可能会导致 future 被取消。为了解决这个问题，Dask 有一个恰如其名的 `fire_and_forget` 方法，允许你利用这种模式，如示例 6-3 所示，而无需保留引用。

## 示例 6-3. 即发即弃

```
from dask.distributed import fire_and_forget

def do_some_io(data):
    """
    做一些我们不需要阻塞的 IO :)
    """
    import requests
    return requests.get('https://httpbin.org/get', params=data)

def business_logic():
    # 创建一个 future，但我们并不真正关心它的结果，只关心它发生
    future = client.submit(do_some_io, {"timbit": "awesome"})
    fire_and_forget(future)

business_logic()
```

## 获取结果

更常见的情况是，你最终会想知道 future 计算了什么（或者只是想知道它是否遇到了错误）。对于那些不仅仅是副作用的 future，你最终会想要获取 future 的返回值（或错误）。Future 有阻塞方法 `result`，如示例 6-4 所示，它会返回 future 中计算的值，或者抛出 future 中的异常。

## 示例 6-4. 获取结果

```
future = client.submit(do_some_io, {"timbit": "awesome"})
future.result()
```

你可以将其扩展到多个 future，如示例 6-5 所示，但有更快的方法。

## 示例 6-5. 获取结果列表

```
for f in futures:
    time.sleep(2) # 业务数字逻辑
    print(f.result())
```

如果你有多个 future 在一起——比如说，你用 `map` 创建了它们——你可以在它们可用时获取结果（参见示例 6-6）。如果你可以无序处理结果，这可以大大缩短处理时间。

## 示例 6-6. 在结果可用时获取结果列表

```
from dask.distributed import as_completed

for f in as_completed(futures):
    time.sleep(2) # 业务数字逻辑
    print(f.result())
```

在前面的示例中，通过在 future 完成时处理它们，你可以让主线程对每个元素执行其"业务逻辑"（类似于聚合的 `combine` 步骤），因为它变得可用。如果 future 在不同时间完成，这可以大大提高速度。

如果你有一个截止时间，比如为广告服务评分模型^(3) 或对股票市场做一些花哨的操作，你可能不想等待所有的 future。相反，`wait` 函数允许你以超时方式获取结果，如示例 6-7 所示。

## 示例 6-7. 获取第一个 future（在限定时间内）

```
from dask.distributed import wait
from dask.distributed.client import FIRST_COMPLETED

# 如果没有 future 在规定时间内完成，将抛出异常。
# 如果没有抛出异常，结果包含两个列表：
# done 列表可能返回一个到所有 future。
# not_done 列表可能包含零个或多个 future。
finished = wait(futures, 1, return_when=FIRST_COMPLETED)

## 处理返回的 future
for f in finished.done:
    print(f.result())

## 取消不需要的 future
for f in finished.not_done:
    f.cancel()
```

这个时间限制可以应用于整个集合或一次一个 future。如果你想让所有功能在给定时间内完成，那么你需要做更多的工作，如示例 6-8 所示。

## 示例 6-8. 获取在规定时间内完成的任何 future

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
        True # 此周期内没有 future 完成

# 取消任何剩余的 future
for f in futures:
    f.cancel()
```

现在你可以从 future 获取结果了，你可以比较 `dask.delayed` 与 Dask future 的执行时间，如示例 6-9 所示。

## 示例 6-9. 看到 future 可以更快

```
slow_future = client.submit(slow, 1)
slow_delayed = dask.delayed(slow)(1)
# 假装我们在这里做了一些其他工作
time.sleep(1)
future_time = timeit.timeit(lambda: slow_future.result(), number=1)
delayed_time = timeit.timeit(lambda: dask.compute(slow_delayed), number=1)
print(
    f"""所以正如你所看到的，future 时间 {future_time} 对比 {delayed_time}
    future 立即开始运行。"""
)
```

在这个（虽然是人为设计的）示例中，你可以看到，通过尽早开始工作，future 在你获取结果时已经完成，而 `dask.delayed` 只有在你到达时才开始。

## 嵌套 Future

与 `dask.delayed` 一样，你也可以在 future 内部启动 future。语法略有不同，因为你需要获取 `client` 对象的实例，它是不可序列化的，所以 `dask.distributed` 有特殊函数 `get_client` 来在分布式函数内部获取客户端。一旦你有了客户端，你就可以像平常一样启动 future，如示例 6-10 所示。

## 示例 6-10. 启动嵌套 future

```
from dask.distributed import get_client

def nested(x):
    client = get_client() # 客户端是可序列化的，所以我们使用 get_client
    futures = client.map(slow, range(0, x))
    r = 0
    for f in as_completed(futures):
        r = r + f.result()
    return r

f = client.submit(nested, 3)
f.result()
```

请注意，由于 Dask 使用集中式调度器，客户端正在与该集中式调度器通信，以确定将 future 放置在哪里。

## 结论


 
虽然 Dask 的主要构建块是 `dask.delayed`，但它并非唯一的选择。你可以通过使用 Dask 的 futures 来更多地控制执行流程。Futures 非常适合 I/O、模型 except 和 deadline-sensitive 应用。作为这种额外控制的代价，你需要负责管理 futures 及其产生的数据的生命周期，而这在使用 `dask.delayed` 时是不需要的。Dask 还拥有多种分布式数据结构，包括队列、变量和锁。虽然这些分布式数据结构比其本地对应物更昂贵，但它们为你提供了另一层控制任务调度的灵活性。

^(1) 比如将文件写入磁盘或更新数据库记录。

^(2) 虽然如果指向它的唯一引用被垃圾回收了，它可能不会。

^(3) 我们相信这是 Dask 有更大增长空间的领域之一，如果你确实想为 deadline-critical 事件实现微服务，你可能需要探索将 Dask 与其他系统（如 Ray）结合使用。

# 第 7 章 使用 Dask Actors 添加可变更/可变状态

Dask 专注于扩展分析用例，但你也可以用它来扩展许多其他类型的问题。到目前为止，你在 Dask 中使用的大多数工具都是函数式的。函数式编程意味着先前的调用不会影响未来的调用。无状态函数在 Dask 等分布式系统中很常见，因为它们可以安全地在失败时重新执行多次。训练期间更新模型权重就是数据科学中状态的一个例子。在分布式系统中处理状态的最常见方式之一是使用 actor 模型。本章将介绍通用的 actor 模型以及 Dask 的具体实现。

Dask futures 提供了一种不可变的分布式状态，值存储在 worker 上。然而，这对于你想要更新状态的情况并不适用，比如更改银行账户余额（替代解决方案见示例 7-1），或在训练期间更新机器学习模型权重。

#### 提示

Dask actors 有诸多限制， applica 我们相信在许多情况下，正确的做法是将可变状态保留在 Dask *之外*（比如在数据库中）。

当然，你不必使用分布式可变状态。在某些情况下，你可以选择不使用分布式状态，而是将其全部放在主程序中。这很快会导致负责主程序的节点出现瓶颈。其他选项包括将状态存储在 Dask 之外，比如在数据库中，这有其自身的权衡。虽然本章重点介绍如何使用 actor 模型，但我们最后也会讨论何时不使用 Dask actors 以及处理状态的替代方案，这同样重要。

#### 提示

Dask 也有分布式可变对象，在"用于调度的分布式数据结构"中有介绍。

## 什么是 Actor 模型？

在 actor 模型中，actor 执行以下操作：

* 存储数据
* 接收和响应消息，包括来自其他 actor 和外部的消息
* 传递消息
* 创建新的 actor

Actor 模型是一种在并行和分布式系统中处理状态的技术，可以避免使用锁。虽然适当的锁确保只有一段代码修改给定值，但它可能非常昂贵且难以正确使用。锁的一个常见问题被称为死锁——即资源以错误的顺序获取/释放，导致程序永远阻塞。锁的缓慢和困难在分布式系统中只会增加。^(1) Actor 模型于 1973 年提出，此后已在大多数编程语言中实现，^(2) 一些流行的现代实现包括 Scala 中的 Akka 和 .NET 语言。

将每个 actor 想象成一个持有关于其状态便条的人，而那个人是唯一被允许读取或更新该便条的人，这会有所帮助。每当代码的另一部分想要访问或修改状态时，它必须请求 actor 来执行此操作。

从概念上讲，这与面向对象编程中的类非常相似。 \& 然而，与通用类不同，actor 一次处理一个请求，以确保 actor 的状态一致性。为了提高吞吐量，人们通常会创建一组 actor（假设它们可以对 actor 的状态进行分片或复制）。我们将在下一节中介绍一个示例。

Actor 模型适用于许多分布式系统场景。以下是 actor 模型可能具有优势的一些典型用例：

* 你需要处理难以在调用之间同步的大型分布式状态（例如，ML 模型权重、计数器等）。
* 你希望使用不需要外部组件大量交互的单线程对象。这对于尚未完全理解的遗留代码尤其有用。^(3)

现在你已经对 actor 模型有了一般的了解，是时候了解 Dask 的具体实现及其权衡了。

## Dask Actors

Dask actors 是 actor 的一种实现，Dask 与其他系统之间的一些属性有所不同。与 Dask 的其他部分不同，**Dask actors 对失败不具有弹性**。如果运行 actor 的节点或进程失败，actor 内部的数据将丢失，Dask 无法从中恢复。

### 你的第一个 Actor（它是一个银行账户）

在 Dask 中创建 actor 相对简单。首先，你创建一个普通的 Python 类，其中包含你将调用的函数。这些函数负责接收和响应 actor 模型中的消息。一旦你有了类，就可以将其 `submit` 给 Dask，同时带上标志 `actor=True`，Dask 会返回一个代表 actor 引用的 future。当你获取这个 future 的 `result` 时，Dask 会创建并返回给你一个代理对象，该对象将任何函数调用作为消息传递给 actor。

## 注意

注意这实际上是一个面向对象的银行账户实现，只是我们没有任何锁，因为我们只有单个线程在更改值。

让我们看看如何实现一个常见的银行账户 actor 示例。在示例 7-1 中，我们定义了三个方法——`balance`、`deposit` 和 `withdrawal`——可用于与 actor 交互。一旦 actor 被定义，我们请求 Dask 调度 actor 以便我们可以调用它。

##### 示例 7-1. 创建银行账户 actor

```python
class BankAccount:
    """ A bank account actor (similar to counter but with + and -)"""

    # 42 is a good start
    def __init__(self, balance=42.0):
        self._balance = balance

    def deposit(self, amount):
        if amount < 0:
            raise Exception("Cannot deposit negative amount")
        self._balance += amount
        return self._balance

    def withdrawal(self, amount):
        if amount > self._balance:
            raise Exception("Please deposit more money first.")
        self._balance -= amount
        return self._balance

    def balance(self):
        return self._balance

# Create a BankAccount on a worker
account_future = client.submit(BankAccount, actor=True)
account = account_future.result()
```

当你在生成的代理对象上调用方法时（见示例 7-2），Dask 会分派一个远程过程调用并立即返回一个特殊的 `ActorFuture`。这允许你以非阻塞方式使用 actors。与通用的 `@dask.delayed` 调用不同，这些调用都被路由到同一个进程，即 Dask 调度 actor 的那个进程。

##### 示例 7-2. 使用银行账户 actor


 
 ```
# 非阻塞
balance_future = account.balance()
# 阻塞
balance = balance_future.result()
try:
    f = account.withdrawal(100)
    f.result() # 抛出异常
except Exception as e:
    print(e)
```

`ActorFuture`**不可序列化**，因此如果你需要传递调用 actor 的结果，就必须阻塞并获取其值，如示例 7-3 所示。

##### 示例 7-3. ActorFuture 不可序列化

```
def inc(x):
    import time
    time.sleep(x)
    f = counter.add(x)
    # 注意：actor（在本例中为 `counter`）是可序列化的；
    # 然而，我们从它那里获得的 future 却不可序列化。
    # 这可能是因为 future 包含了指向该 actor 的网络连接，
    # 因此需要在此处获取其具体值。如果我们不
    # 需要该值，就可以避免阻塞，它仍然会会被执行。
    return f.result()
```

虽然每个银行账户使用一个 actor 能够很好地避免瓶颈，因为每个银行账户可能不会有太多交易排队，但这略有低效，因为存在非零的 actor 开销。一种解决方案是通过使用键和哈希映射来扩展我们的银行账户 actor 以支持多个账户，但如果所有账户都在一个 actor 内部，这可能会导致扩展问题。

## 扩展 Dask Actor

本章前面描述的 actor 模型通常假设 actor 是轻量级的，意味着它们包含单一的状态，并且不需要扩展/并行化。在 Dask 和类似的系统（包括 Akka）中，actor 通常用于更粗粒度的实现，并且可能需要扩展。^4^

与 `dask.delayed` 类似，你可以通过创建多个 actor 来水平扩展（跨进程/机器），或通过分配更多资源来垂直扩展。水平扩展 actor 并不像简单地增加更多机器或工作节点那么简单，因为 Dask 无法将单个 actor 拆分到多个进程中。

在水平扩展 actor 时，你需要将状态进行拆分，以便让多个 actor 来处理它。一种技术是使用 *actor 池*（参见图 7-1）。这些池可以有静态的映射，例如 用户 → actor，或者在 actor 共享数据库的情况下，可以使用轮询或其他非确定性的负载均衡方式。

![spwd 0701](img/spwd_0701.png)

###### 图 7-1. 使用一致性哈希的扩展 actor 模型

我们将银行账户示例扩展为一个"银行"，其中一个 actor 可能负责多个账户（但不是银行中的所有账户）。然后我们可以使用带有哈希...
```

```
哈希的 actor 池来将请求路由到正确的"分行"或 actor，如示例 7-4 所示。

##### 示例 7-4. 银行的哈希 actor 池示例

```
class SketchyBank:
    """ 一个草率的银行（在一个 actor 中处理多个账户）。"""

    # 42 是个不错的开始
    def __init__(self, accounts={}):
        self._accounts = accounts

    def create_account(self, key):
        if key in self._accounts:
            raise Exception(f"{key} 已经是一个账户。")
        self._accounts[key] = 0.0

    def deposit(self, key, amount):
        if amount < 0:
            raise Exception("不能存入负数金额")
        if key not in self._accounts:
            raise Exception(f"找不到账户 {key}")
        self._accounts[key] += amount
        return self._accounts[key]

    def withdrawal(self, key, amount):
        if key not in self._accounts:
            raise Exception(f"找不到账户 {key}")
        if amount > self._accounts[key]:
            raise Exception("请先存入更多资金。")
        self._accounts[key] -= amount
        return self._accounts[key]

    def balance(self, key):
        if key not in self._accounts:
           ECC
```

```
            raise Exception(f"找不到账户 {key}")
        return self._accounts[key]

class HashActorPool:
    """一个基本的确定性 actor 池。"""

    def __init__(self, actorClass, num):
        self._num = num
        # 创建请求数量的 actor
        self._actors = list(
            map(lambda x: client.submit(SketchyBank, actor=True).result(),
                range(0, num)))

    def actor_for_key(self, key):
        return self._actors[hash(key) % self._num]

holdens_questionable_bank = HashActorPool(SketchyBank, 10)
holdens_questionable_bank.actor_for_key("timbit").create_account("timbit")
holdens_questionable_bank.actor_for_key(
    "timbit").deposit("timbit", 42.0).result()
```

## 局限性

如前所述，Dask actor 无法抵御机器或进程故障。这是 Dask 中的一个设计决策，并非所有 actor 系统都是如此。许多（但不是全部）actor 系统为 actor 在故障期间的持久性和恢复提供了不同的选项。例如，Ray 具有可恢复 actor 的概念（在工作流中自动管理或手动管理）。

## 警告

对 `dask.delayed` 函数的调用在失败时可能会重试，如果它们调用了 actor 上的函数，那么这些函数调用就会被重复执行。如果你不能让某个函数被重放执行，那么你需要确保它只从其他 actor 内部调用。

Dask 的 actor 模型不如 Ray 的 actor 模型功能丰富，正如 Ray 的 DataFrame 不如 Dask 的功能丰富一样。你可以考虑在 Ray 上运行 Dask，以兼顾两者的优势。虽然 Holden 有偏见，但如果你对 Ray 感兴趣，她建议你查看她的著作 *Scaling Python with Ray*。

## 何时使用 Dask Actor

行业中一个常见的问题是，没有意识到我们酷炫的新工具并不适合某项工作。俗话说："当你有一把锤子时，整个世界看起来都像钉子。" *如果你不需要修改状态，那么你可能不需要 actor，应该坚持使用任务。* 重要的是要记住，还有其他处理状态的选项，如表 7-1 所示。

表 7-1. 管理可变状态的技术比较

|  | 本地状态（例如，驱动程序） | Dask actor | 外部分布式状态（例如，ZooKeeper、Ray 或 AKKA） |
| --- | --- | --- | --- |
| **可扩展性** | 否，所有状态必须容纳在单台机器上。 | 每个 actor 内的状态必须容纳在单台机器上，但 actor 是分散的。 | 是^a^ |
| **弹性** | 中等，但弹性成本不会增加（例如，驱动程序丢失已经是灾难性的） |」
```

```
| 否，任何带有 actor 的工作节点丢失都会变成灾难性的。 | 是，即使整个集群丢失也可以恢复。 |
| **性能开销** | 对驱动程序的 RPC | 与 `dask.delayed` 相同 | 对外部系统的 RPC + 外部系统开销 |
| **代码复杂度** | 低 | 中 | 高（需要学习并集成新库），避免重复执行的额外逻辑 |
| **部署复杂度** | 低 | 低 | 高（需要维护新系统） |
| ^a Ray actor 仍然要求 actor 内的状态必须容纳在单台机器上。Ray 有额外的工具来对 actor 进行分片或创建 actor 池。 |

与生活中大多数事情一样，选择正确的技术是针对你要解决的问题的一种折中。我们相信，两种本地状态（例如，驱动程序）之一，或者将 Ray actor 与 Dask 结合使用以发挥 Dask 的分析能力，可以处理大多数你需要可变状态的情况。

## 结论


 
在本章中，你学习了 Actor 模型的工作原理以及 Dask 如何实现它的基础知识。你还了解了一些在分布式系统中处理状态的替代方案，以及如何在它们之间进行选择。Dask Actor 是 Dask 中相对较新的部分，不具备与延迟函数相同的弹性属性。包含 Actor 的 Worker 发生故障时无法恢复。许多其他 Actor 系统提供了一定的故障恢复能力，如果你发现自己严重依赖 Actor，可能需要探索替代方案。

^(1) 请参阅 [ZooKeeper 文档](https://oreil.ly/btzJK)，了解 ZooKeeper 的分布式性能。

^(2) Actor 模型于 1985 年扩展用于并发计算；参见 Gul Abdulnabi Agha 的["Actors: A Model of Concurrent Computation in Distributed Systems"](https://oreil.ly/uPCfx)。

^(3) 想想 COBOL，作者离职了，文档也丢失了，但当你试图关闭它时，会计部门的人 literally 跑着过来了。

^(4) `coarse-grained` Actor 是指可能包含多个状态片段的 Actor；`fine-grained` Actor 是指每个状态片段都表示为单独 Actor 的情况。这类似于[粗粒度锁](https://oreil.ly/7RMkS)的概念。

# 第 8 章 如何评估 Dask 的组件和库

用不可靠的组件构建可靠的系统虽然困难，但却是可能的。^([1) Dask 是一个主要由社区驱动的开源项目，其组件以不同的速度演进。并非 Dask 的所有部分都同样成熟；即使是我们在这本书中介绍的组件，也有不同程度的支持和开发水平。虽然 Dask 的核心部分维护良好且经过充分测试，但有些部分缺乏同等的维护水平。

尽管如此 grasping the rest of the content and continuing with proper translation:

尽管如此，目前已经有数十个专门为 Dask 开发的流行库，开源 Dask 社区正围绕它们不断壮大。这让我们有理由相信，这些库中的许多将会长期存在。表 8-1 列出了一些常用的基础库及其与 Dask 核心项目的关系。这是为用户提供的参考路线图，并非对个别项目的背书。虽然我们没有尝试涵盖此处展示的所有项目，但在整本书中我们对一些个别项目进行了评估。

表 8-1. 常与 Dask 配合使用的库

| **类别** | **子类别** | **库** |
| --- | --- | --- |
| Dask 项目 |  | `maintaining the table structure and translating the content properly:

| Dask 项目 |  | `Dask`、`Distributed`、`dask-ml` |
| **数据结构**：扩展 Dask 内置数据结构的功能、特定科学数据处理或部署硬件选项 | 功能与便利 | `xarray`：为 Dask 数组添加轴标签；`sparse`：稀疏数组和矩阵的高效实现，常见于机器学习和深度学习；`pint`：科学单位转换；`dask-geopandas`：geopandas 的并行化 |
| | 硬件 | `RAPIDS project`：NVIDIA 主导的扩展 CUDA 数据结构的项目；`dask-cuda`：^([a) 提供 CUDA 集群，是 Dask 集群的扩展，更好地管理支持 CUDA 的 Dask 工作者；`cuPY`：^([a) 支持 GPU 的数组；`cuDF`：^([a) 作为 Dask DataFrame 分区的 CUDA DataFrame |
| **部署**：扩展与 Dask 分布式配合使用的部署选项 | 容器 | `dask-kubernetes`：^([a) 在 k8s 上运行 Dask；`dask-helm`：^([a) 在 k8s 上运行 Dask 和 jupyterhub 的替代方案 |
| | 云 | `dask-cloudprovider`：通用云 API；`dask-gateway`；`Dask-Yarn`：^([a) 用于 YARN/Hadoop |
| | GPU | `dask-cuda`：为 GPU 优化的 Dask 集群 |
| | HPC | `Dask-jobqueue`：^([a) 用于 PBS、Slurm、MOAB、SGE、LSF 和 HTCondor 的部署；`dask-mpi`：^([a) 用于 MPI 的部署 |
| **机器学习和分析**：用 Dask 扩展机器学习库和计算 | | `dask-ml`：^([a) scikit-learn 等的分布式实现；`xgboost`：^([a) 原生支持 Dask 的梯度提升；`light-gbm`：^([a) 另一种原生支持 Dask 的基于树的学习算法；`Dask-SQL`：^([a) 用于 Dask 的基于 CPU 的 SQL 引擎（ETL/计算逻辑可以在 SQL 上下文中运行；与 SparkSQL 类似）；`BlazingSQL`：^([a) 在 cuDF 和 Dask 上的 SQL 查询；`FugueSQL`：^([a) 使用相同 SQL 代码在 pandas、Dask 和 Spark 之间实现可移植性（缺点：需要 ANTLR，一种基于 JVM 的工具）；`Dask-on-Ray`：^([a) Dask 的分布式数据结构和任务图，在 Ray 调度器上运行 |

^([a) 本书中涵盖。

了解你正在考虑使用的组件的状态至关重要。如果你需要使用 Dask 中维护较少或开发较少的部分，[防御性编程](https://oreil.ly/IDXVs)，包括彻底的代码测试，将变得更加关键。在 Dask 生态系统中较不成熟的领域工作，也可能是一个令人兴奋的机会，可以让你更深入参与并贡献修复或文档。

> **注意**
> 这并不是说闭源软件不会面临同样的挑战（例如，未经测试的组件），但有了开源软件，我们能够更好地评估并做出明智的选择。

当然，并非所有项目都需要可维护，但俗话说，"没有什么比临时修复更永久的了。"如果某个项目确实是一次性使用的，你很可能可以跳过这里的大部分分析，直接尝试这些库，看看它们是否适合你。

Dask 正在快速开发中，任何关于哪些组件已可用于生产的静态表格，到你阅读时就已经过时了。因此，与其分享我们对 Dask 哪些组件目前开发良好的看法，本章旨在为你提供评估可能正在考虑的库的工具。在本章中，我们将你可以具体衡量的指标与更模糊的定性指标分开。也许有些反直觉的是，我们认为"更模糊的"定性指标是评估组件和项目的更好框架。

在此过程中，我们会看一些项目及其衡量方式，但请记住，这些具体观察可能到你阅读时已经过时，你应该用这里提供的工具进行自己的评估。

> **提示**
> 虽然我们在本章中关注 Dask 生态系统，但你可以将这些技术中的大部分应用于软件工具选择的全过程。

## 项目评估的定性考量

我们从定性工具开始，因为我们相信这些工具是确定特定库是否适合你的项目的最佳方式。

## 项目优先级


 
有些项目优先考虑基准测试或性能数据，而其他项目可能优先考虑正确性和清晰度，还有一些项目可能优先考虑完整性。项目的 README 或主页通常能很好地表明该项目的优先方向。Apache Spark 在创建初期，其主页侧重于展示性能基准测试，而现在则展示了一个工具生态系统，更倾向于完整性。Dask Kubernetes 的 GitHub README 展示了一系列表明代码状态的徽章，除此之外内容不多，显示出强烈的开发者导向。

虽然关于是否专注于基准测试存在诸多争论，但正确性几乎永远不应被牺牲。² 这并不意味着库永远不会出现 bug；相反，项目应该认真对待关于正确性问题的报告，并将其置于比其他问题更高的优先级。判断一个项目是否重视正确性的一个绝佳方法是查找正确性相关的报告，并观察核心开发者如何回应。

许多 Dask 生态系统项目使用 GitHub 内置的问题跟踪器，但如果你看不到任何活动，请查看 README 和开发者指南，确认该项目是否使用了其他问题跟踪器。例如，许多 ASF 项目使用 JIRA。观察人们如何回应问题能让你很好地了解他们认为哪些问题重要。你不需要查看所有问题，但少量抽取 10 个样本通常就能让你有个清晰的认识（同时查看未解决的开放问题和已关闭的已修复问题）。

## 社区

正如 ASF 的非官方格言所说："社区重于代码。"³ [Apache Way 网站](https://oreil.ly/CcJZ1) 将此描述为"最成功的长期项目重视广泛协作的社区，而非代码本身的细节"。这句话与我们的经验相符，我们发现技术改进更容易从其他项目复制，但社区却难以迁移。衡量社区具有挑战性，人们很容易倾向于查看开发者或用户的数量，但我们认为必须超越这一点。

找到与特定项目相关的社区可能比较棘手。花时间四处查看问题跟踪器、源代码、论坛（如 Discourse）和邮件列表。例如，Dask 的 [Discourse 群组](https:// tasted highly active. Some projects use IRC, Slack, or Discord, or their "interactive" communication—and in our opinion, some of the best projects put in the effort to make the conversations from these communication channels appear in search indexes. Sometimes parts of the community may exist on external social media sites, and these pose a unique set of challenges to community standards.

开源软件项目存在多种类型的社区。用户社区是使用该软件构建产品的人群。开发者社区是致力于改进库的群体。有些项目中这两个社区有很大交集，但通常用户社区比开发者社区大得多。我们倾向于评估开发者社区，但确保两者都健康很重要。开发者不足的项目进展会很缓慢，而没有用户的项目往往除了开发者之外，其他人很难使用。

在许多情况下，一个拥有足够多"混蛋"（或一个首席混蛋）的大社区，可能远不如一个由友善人士组成的小社区令人愉快。如果你不能享受工作，你就不太可能高效产出。遗憾的是，判断某人是否是混蛋，或者某个社区是否有混蛋，是一个复杂的问题。如果人们在邮件列表或问题跟踪器中普遍表现粗鲁，这可能是该社区对新成员不够友好的信号。⁴

> **Note**
>
> 有些项目，包括 Holden 的某个项目，曾尝试使用[结合随机抽样的情感分析](https://oreil.ly/ZLJ63)来量化其中一些指标，但这是一个耗时的过程，在大多数情况下你可能可以跳过。

即使遇到最友善的人，贡献者所属的机构也可能很重要。例如，如果顶级贡献者都是同一研究实验室的研究生或在同一家公司工作，软件被弃用的风险就会增加。这并不是说单一公司甚至单个人的开源项目不好，⁵ 但你应该相应调整预期。

> **Note**
>
> 如果你担心某个项目不符合你当前的成熟度要求，并且你有预算，这可以是支持关键开源项目的绝佳机会。联系维护者，了解他们需要什么；有时，这很简单，比如给他们开一张支票购买新硬件，或雇佣他们为你的公司提供培训。

除了社区中的人是否友善之外，如果人们使用项目的方式与你考虑使用的方式相似，这也是一个积极信号。例如，如果你是第一个将 Dask DataFrames 应用于新领域的人，Barely 即使 Dask DataFrames 本身非常成熟，你比同一应用领域的其他人已经在使用 Dask 的情况更可能发现缺失的组件。

## Dask 特定最佳实践

对于 Dask 库而言，有许多 Dask 特定的最佳实践需要注意。一般来说，库不应该在客户端节点上有太多工作，应尽可能将工作委托给工作者。有时文档会模糊哪些部分在哪里执行，根据我们的经验，最快的判断方法是直接运行示例代码，查看哪些任务被调度到工作者上。相关地，库应尽可能只返回最少量的数据。这些最佳实践与你编写自己的 Dask 代码时略有不同，因为你可以事先知道自己的数据大小，并确定何时本地计算是最佳路径。

## 最新的依赖

如果某个项目将依赖固定到特定版本，重要的是该固定版本不能与你想要使用的其他包产生冲突，更重要的是，不能固定了不安全的依赖。什么构成"最新"是一个见仁见智的问题。如果你是那种喜欢使用最新版本一切的开发者，你可能会对（大多提供）最低版本但不限制最高版本的库最满意。然而，这可能具有误导性，因为尤其在 Python 生态系统中，许多库不使用[语义化版本控制](https://oreil.ly/RVVI7)——包括 Dask，它[使用 `CalVer`](https://oreil.ly/fTTXZ)——而且仅仅因为某个项目没有排除新版本，并不意味着它实际上能与新版本兼容。

> **Note**
>
> 有些人会认为这是定量的，但在以 `CalVer` 为重点的生态系统中，我们认为这更多是定性的。

在考虑将新库添加到现有环境时，一个好的检查方法是尝试在你计划使用的虚拟环境（或配置等效的环境）中运行新库的测试套件。

## 文档


 
虽然不是每个工具都需要一本书（尽管我们确实希望你觉得书籍有用），但很少有库是真正不言自明的。对于简单的库，最低限度下，几个示例或编写良好的测试可以充当适当的文档。完整的文档是项目整体成熟度的一个良好标志。并非所有文档都是同等创建的，正如俗语所说，文档通常在完成之时（甚至之前）就已经过时了。在完全深入一个新库之前，一个好的练习是打开文档并尝试运行示例。如果入门示例无法运行（而且你无法弄清楚如何修复它们），那么你很可能会经历一段艰难的旅程。

有时，好的文档存在但与项目分离（例如，在书籍中），这可能需要进行一些研究。如果你发现某个项目有良好但不够直观的文档，可以考虑尝试提高文档的可见性。

## 对贡献的开放程度

如果你发现某个库很有前景但尚未完全成熟，能够将自己的改进回馈给库是很重要的。这对社区有益，而且除此之外，如果你无法向上游提交改进，升级到新版本将会更具挑战性。如今许多项目都有贡献指南，可以让你了解他们的工作方式，但没有什么比得上真正的测试贡献。对于一个项目来说，一个很好的起点是以新手的视角修复其文档，尤其是上一节中提到的那些入门示例。在快速迭代的项目中，文档经常会变得不同步，如果你发现很难让自己的文档更改被接受，这强烈预示了日后贡献更复杂的改进将会有多困难。

需要注意的一点是问题报告的体验如何。由于几乎没有软件是完全无 bug 的，你可能会遇到问题。无论你是否有精力或技能来修复 bug，分享你的体验都至关重要，这样它才能被修复。分享 bug 可以帮助下一个遇到相同挑战的人感到不孤单，即使该问题尚未解决。

> **注意**
>
> 注意你在尝试报告问题时的体验。大多数拥有活跃社区的大型项目都会有一些指导来帮助你提交问题，并确保它不会与之前的问题重复。如果缺乏这种指导（或者如果项目的社区较小），报告问题可能会更具挑战性。

如果你没有时间进行自己的测试贡献，你总是可以查看项目的拉取请求（或等效物），看看回应是积极的还是对抗性的。

## 可扩展性

并非所有对库的更改都必须能够上游化。如果一个库的结构设计得当，你可以在不更改底层代码的情况下添加额外的功能。Dask 如此强大的部分原因在于其可扩展性。例如，添加用户定义的函数和聚合使 Dask 能够被许多人使用。

# 开源项目评估的定量指标

作为软件开发者和数据科学家，我们经常尝试使用定量指标来做出决策。无论是开源还是闭源，软件的定量指标都是一个活跃的研究领域，因此我们无法涵盖所有的定量指标。所有开源项目的定量指标都面临一个很大的挑战，那就是一旦涉及资金，指标就可能受到影响。相反，我们建议关注定性因素，虽然它们更难衡量，但也更难被操纵。

这里我们涵盖了一些人们通常尝试使用的常见指标，还有许多其他用于评估开源项目适用性的框架，包括 [OSSM](https://oreil.ly/4lvK6)、[OpenSSF 安全指标](https://oreil.ly/Pcioq)和[更多](https://oreil.ly/6mmHu)。其中一些框架表面上会产生自动化评分（如 OpenSSF），但根据我们的经验，不仅收集的指标可以被操纵，而且它们经常被错误地收集。

## 发布历史

频繁的发布可以是库健康状况的一个标志。如果一个项目很长时间没有发布，你更有可能与其他库发生冲突。对于构建在 Dask 等工具之上的库，一个需要检查的细节是，在 Dask 最新版本之上发布库的新版本需要多少个月（或天）。有些库不进行传统的发布，而是建议直接从源代码仓库安装。这通常是项目处于早期开发阶段的标志，将其作为依赖可能会更具挑战性。

发布历史是最容易操纵的指标之一，因为它只需要开发者进行发布。某些开发风格会在每次成功的签入后自动创建发布，在我们看来这是一种反模式，因为你通常希望在完整发布之前有一定程度的人工测试或检查。

## 提交频率（和数量）

另一个人们常考虑的流行指标是提交频率或数量。这个指标远非完美，因为频率和数量可能因编码风格而有很大差异，而这与软件质量缺乏相关性。例如，倾向于压缩提交的开发者可能有较低的提交数量，而主要使用变基的开发者则会有较高的提交数量。

另一方面，完全缺乏近期提交可能是项目已被放弃的标志，如果你决定使用它，最终将不得不维护一个分支。

## 库的使用情况

最简单的检查指标之一是看是否有人在使用某个包，你可以通过查看安装量来了解。你可以在 [PyPI Stats 网站](https://oreil.ly/1HHL8)（参见 图 8-1）或 [Google 的 BigQuery](https://oreil.ly/83RIO) 上查看 PyPI 包的安装统计，并使用 [condastats 库](https://oreil.ly/4STsP)查看 conda 安装量。

不幸的是，安装数量是一个嘈杂的指标，因为 PyPI 下载可能来自任何东西，从 CI 流水线到甚至某人启动了一个安装了该库但从未使用的新集群。这个指标不仅是无意的嘈杂，而且相同的技术也可以用来人为地增加数字。

与其严重依赖包安装数量，我们喜欢看看能否找到人们使用这些库的示例——例如通过在 GitHub 或 [Sourcegraph](https://oreil.ly/FrPTE) 上搜索导入。例如，我们可以尝试通过搜索 [`(file:requirements.txt OR file:setup.py) cudf AND dask`](https://oreil.ly/gQWZY) 和 [`(file:requirements.txt OR file:setup.py) streamz AND dask`](https://oreil.ly/tYIJu) 来大致了解使用 Streamz 或 cuDF 与 Dask 的人数，Sourcegraph 分别返回 72 和 33。这仅捕获了一小部分，但当我们将其与 Dask 的相同查询（返回 500+）进行比较时，这表明在 Dask 生态系统中，Streamz 的使用量低于 cuDF。

![spwd 0801](img/spwd_0801.png)

###### 图 8-1. PyPI Stats 上的 Dask Kubernetes 安装统计

寻找人们使用库的示例有其局限性，尤其是在数据处理方面。由于数据和机器学习流水线不像其他项目那样频繁开源，因此对于用于这些目的的库，找到示例可能会更加困难。


 
 另一个可以衡量使用情况的指标是问题（issue）或邮件列表帖子的频率。如果项目托管在 GitHub 之类的平台上，star 数也可以作为衡量使用情况的有趣方式——但由于人们现在可以像购买 Instagram 点赞一样购买 GitHub star（如图 8-2 所示），你不应过分看重这一指标。^(10)

即使抛开购买 star 的情况不谈，什么样的项目值得 star 因人而异。有些项目虽然不购买 star，但会请求许多人给他们的项目点 star，这也会迅速膨胀这一指标。^(11)

![spwd 0802](img/spwd_0802.png)

###### 图 8-2\. 有人在出售 GitHub star

## 代码与最佳实践

软件测试对许多软件工程师来说是第二天性，但有时项目创建仓促，没有测试。如果一个项目没有测试，或者测试大多无法通过，那么就很难对项目的表现有信心。即使在最专业的项目中，测试有时也会打折扣，为项目增加更多测试可以很好地确保它继续以你需要的方式运行。一个好的问题是：测试是否覆盖了对重要的部分？如果一个项目确实有相关的测试，接下来自然要问的是它们是否被实际使用。如果运行测试太困难，人性往往会占上风，测试可能就不会被执行。所以，一个好的步骤是看看你是否能在项目中运行测试。

## 注意

测试覆盖率数字可能特别有价值，但不幸的是，对于构建在 Dask 等系统之上的项目，^(12)获取准确的测试覆盖率信息是一项挑战。因此，这里通常需要更具定性的方法。在单机系统中，测试覆盖率可以是一个优秀的自动计算的定量指标。

我们相信大多数好的库都会有某种形式的持续集成（CI）或自动化测试，包括针对提议的更改（或创建拉取请求时）。你可以通过查看拉取请求选项卡来检查 GitHub 项目是否有持续集成。CI 对于整体减少错误非常有帮助，尤其是回归问题。^(13)从历史上看，使用 CI 在某种程度上是项目偏好的问题，但随着免费工具的创建，包括 GitHub Actions，许多多人参与的软件项目现在都有某种形式的 CI。这是一种常见的软件工程实践，我们认为它对于我们依赖的库来说是必不可少的。

静态类型经常被认为是一种编程最佳实践，尽管也有一些反对者。虽然数据管道内部静态类型的优缺点争论复杂，但我们认为在库层面有*一些*类型检查是人们应该期待的。

## 结论

在 Dask 上构建数据（或其他）应用程序时，你可能需要生态系统中的许多不同工具。生态系统的各个部分以不同的速度发展，有些部分需要自己投入更多才能有效使用。选择正确的工具，并由此选择正确的人，是你的项目能否成功的关键，根据我们的经验，也决定了你的工作有多愉快。重要的是要记住，这些决定不是一成不变的，但你在项目中使用某个库的时间越长，更换它往往就越困难。在本章中，你学习了如何评估生态系统不同组件的项目成熟度。你可以利用这些知识来决定何时使用库，何时自己编写所需的功能。

^(1) 尽管，在许多方面，分布式系统已经发展到能够克服其不可靠的组件。例如，容错性是单机无法实现的，但分布式系统可以通过复制来实现。

^(2) 牺牲 Uncorrectness 意味着产生不正确的结果。一个正确性问题的例子是 Dask-on-Ray 中的 `set_index` 导致行消失；这个问题花了大约一个月才修复，在我们看来，考虑到[复现它的挑战](https://oreil.ly/P1L1W)，这是相当合理的。有时正确性修复，就像安全修复一样，可能导致处理速度变慢；例如，MongoDB 的默认设置非常快，但可能会丢失数据。

^(3) 我们不确定这句话的确切来源或出处；它曾出现在 ASF 主任的职位声明以及 Apache Way 文档中。

^(4) Linux 内核是一个[更具挑战性的社区](https://oreil.ly/tXjhn)的经典例子。

^(5) 一个小社区开发非常流行和成功的项目的一个例子是 homebrew。

^(6) 来自上游开源的更改，如果你无法回馈，意味着每次升级时都需要重新应用这些更改。虽然像 Git 这样的现代工具稍微简化了这个过程的机械操作，但这可能是一个耗时的过程。

^(7) 例如，OpenSSF 报告称 Apache Spark 有未签名的发布版本，但所有发布版本都是签名的。像 log4j 这样高度关键的项目，关键性评分却错误地偏低，说明了这些指标的一些局限性。

^(8) 在这些情况下，最好选择一个标签或提交来安装，这样你就不会最终得到不匹配的版本。

^(9) 快照工件是可以的。

^(10) 有一些工具可以帮助你更深入地挖掘 star 数据，包括 [ghrr](https://oreil.ly/eKBdi)，但我们仍然认为最好不要花太多时间或给予 star 太多权重。

^(11) 例如，我们可能会请你给我们的[示例仓库](https://oreil.ly/u6S0H)点 star，通过这样做，我们（希望）增加了 star 数量，而实际上并不需要提高我们的质量。

^(12) 这是因为大多数检查代码覆盖率的 Python 工具假设只需要附加到一个 Python 虚拟机，并查看代码的哪些部分被执行。然而，在分布式系统中，情况不再如此，许多这些自动化工具无法工作。

^(13) 指某些曾经工作的东西在新版本中停止工作。

# 第 9 章\. 迁移现有分析工程

许多用户已经有当前部署的分析工作，他们希望将其迁移到 Dask。本章将讨论用户进行转换时的考虑因素、挑战和经验。本章探讨的主要迁移路径是将现有的大数据工程作业（如 Spark）迁移到 Dask。

## 为什么选择 Dask？

以下是一些考虑从现有 pandas 实现或 PySpark 等分布式库迁移到 Dask 的原因：

- **Python 和 PyData 技术栈**：许多数据科学家和开发者更喜欢使用原生 Python 技术栈，这样他们就不必在语言和风格之间切换。

- **与 Dask API 更丰富的 ML 集成**：`Futures`、`delayed` 和 ML 集成需要开发者维护的胶水代码更少，而且 Dask 提供的更灵活的任务图管理也带来了性能提升。

- **细粒度的任务管理**：Dask 的任务图在运行时实时生成和维护，用户可以同步访问任务字典。

- **调试开销**：一些开发团队更喜欢 Python 中的调试体验，而不是混合 Python 和 Java/Scala 的堆栈跟踪。

- **开发开销**


 
Dask 的开发步骤可以在开发者的笔记本电脑上轻松完成，而无需连接到功能强大的云机器来进行实验。

## 管理用户体验

Dask 的可视化工具通常更具视觉吸引力，且更直观易懂，原生支持任务图的 graphviz 渲染。

这些并非全部优势，但如果其中任何一点引起了你的共鸣，那么投入时间考虑将工作负载迁移到 Dask 可能是值得的。迁移总是涉及权衡取舍，因此下一节将介绍一些局限性，随后提供一个路线图，让你了解迁移到 Dask 所需的工作量规模。

## Dask 的局限性

Dask 相对较新，使用 Python 数据栈执行大规模提取、转换、加载操作也相当新颖。Dask 存在一些局限性，主要源于 PyData 栈传统上并未用于执行大规模数据工作负载。在撰写本文时，该系统仍存在一些限制。然而，开发人员正在积极解决这些问题，许多不足之处将会得到弥补。你需要考虑的一些细粒度问题如下：

### Parquet 规模限制

如果 Parquet 数据规模超过 10 TB，`fastparquet` 和 `PyArrow` 层面会出现问题，导致 Dask 运行变慢，且元数据管理开销可能变得难以承受。

规模达到 10 TB 及以上的 Parquet 文件 ETL 工作负载，如果包含追加、更新等变更操作，则会遇到一致性问题。

### 数据湖集成薄弱

PyData 栈传统上并未深度参与大数据领域，因此在数据湖管理（如 Apache Iceberg）方面的集成尚付阙如。

### 高级查询优化

Spark 用户可能熟悉 Catalyst 优化器，它能够下推谓词以优化执行器上的物理工作。Dask 目前缺少这一优化层。Spark 在早期也没有 Catalyst 引擎，而 Dask 目前正在构建这一功能。

对于 Dask 这样快速发展的项目，任何局限性列表在你阅读时可能都已过时，因此如果其中任何一点成为你迁移的阻碍，请务必查看 Dask 的状态跟踪器。

## 迁移路线图

尽管没有任何工程工作是线性推进的，但心中有一个路线图总是好的。我们列出了一个迁移步骤的示例，作为团队在规划迁移时可能需要考虑的非详尽事项列表：

* 我们希望在什么样的机器和容器化框架上部署 Dask，它们的优缺点是什么？
* 我们是否有测试来确保迁移的正确性和预期目标？
* Dask 能够摄取何种类型的数据，规模如何，这与其他平台有何不同？
* Dask 的计算框架是什么，我们如何以 Dask 和 Pythonic 的方式思考来完成任务？
* 我们如何在运行时监控和排查代码问题？

我们将从集群类型开始，这与部署框架相关，因为这通常是需要与其他团队或组织协作的问题之一。

## 集群类型

如果你正在考虑迁移分析工程作业，你可能已经有一个由组织提供给你的系统。Dask 支持许多常用的部署和开发环境，其中一些在扩展性、依赖管理和异构工作节点类型支持方面提供了更大的灵活性。我们已在学术环境、商品云以及直接通过虚拟机/容器上使用 Dask；我们在附录 A 中详细列出了优缺点，以及一些常用且受支持的环境。

示例 9-1 展示了 YARN 部署的示例。更多示例和深入讨论可在第 12 章中找到。

#### 示例 9-1. 使用 Dask-Yarn 和 skein 在 YARN 上部署 Dask

```
from dask_yarn import YarnCluster
from dask.distributed import Client

# Create a cluster where each worker has two cores and 8 GiB of memory
cluster = YarnCluster(
    environment='your_environment.tar.gz',
    worker_vcores=2,
    worker_memory="4GiB")

# Scale out to num_workers such workers
cluster.scale(num_workers)

# Connect to the cluster
client = Client(cluster)
```

如果你的组织有多个受支持的集群，选择一个可以自助管理依赖的集群（如 Kubernetes）是有益的。

对于使用 PBS、Slurm、MOAB、SGE、LSF 和 HTCondor 等作业队列系统的高性能计算部署，你应该使用 Dask-jobqueue，如示例 9-2 所示。

#### 示例 9-2. 使用 jobqueue 通过 Slurm 部署 Dask

```
from dask_jobqueue import SLURMCluster
from dask.distributed import Client

cluster = SLURMCluster(
    queue='regular',
    account="slurm_caccount",
    cores=24,
    memory="500 GB"
)
cluster.scale(jobs=SLURM_JOB_COUNT)  # Ask for N jobs from Slurm

client = Client(cluster)

# Auto-scale between 10 and 100 jobs
cluster.adapt(minimum_jobs=10, maximum_jobs=100)
cluster.adapt(maximum_memory="10 TB")  # Or use core/memory limits
```

你可能已经拥有组织管理员设置好的共享文件系统。企业用户可能已习惯于使用稳健配置的分布式数据源，运行在 HDFS 或 S3 等 blob 存储上，Dask 可以与之无缝协作（见示例 9-3）。Dask 也能很好地与网络文件系统集成。

#### 示例 9-3. 使用 MinIO 读写 blob 存储

```
import s3fs
import pyarrow as pa
import pyarrow.parquet as pq

minio_storage_options = {
    {
    "key": MINIO_KEY,
    "secret": MINIO_SECRET,
    " confidential  "client_kwargs": {
        "endpoint_url": "http://ENDPOINT_URL",
        "region_name": 'us-east-1'
    },
    "config_kwargs": {"s3": {"signature_version": 's3v4'}},
}

df.to_parquet(f's3://s3_destination/{filename}',
              compression="gzip",
              storage_options=minio_storage_options,
              engine="fastparquet")

df = dd.read_parquet(
    f's3://s3_source/',
    storage_options=minio_storage_options,
    engine="pyarrow"
)
```

我们发现一个 surprisingly useful 的用例是直接连接到 NFS 或 FTP 等网络存储。当处理庞大且笨重的学术数据集时（如由其他组织直接托管的神经影像数据集），我们可以直接连接到源文件系统。以这种方式使用 Dask 时，你应该测试并考虑网络超时设置。另外请注意，截至本文撰写时，Dask 尚未有连接到 Iceberg 等数据湖的连接器。

## 开发：注意事项

将现有逻辑转换为 Dask 是一个相当直观的过程。以下各节介绍了如果你来自 R、pandas 和 Spark 等库，需要考虑的一些事项，以及 Dask 与它们的不同之处。其中一些差异源于从不同的底层实现（如 Java）迁移而来，另一些则源于从单机代码迁移到规模化实现（如从 pandas 迁移而来）。

### DataFrame 性能


 
如果你已经在其他平台上运行着作业，那么很可能已经在使用列式存储格式（如 Parquet）并在运行时读取数据。从 Parquet 到 Python 的数据类型映射本质上是不精确的。在运行时读取任何数据时检查数据类型都是一个好习惯，对于 `DataFrame` 也是如此。如果类型推断失败，列将默认变为 `object`。一旦检查并确定类型推断不精确，指定数据类型可以显著加快作业速度。此外，始终建议检查字符串、浮点数、`datetime` 和数组。如果出现类型错误，牢记上游数据源及其数据类型是一个好的起点。例如，如果 Parquet 是从 protocol buffers 生成的，根据使用的编码和解码引擎不同，在栈中会引入空值检查、`float`、`doubles` 以及混合精度类型等方面的差异。

当从云存储读取大文件到 `DataFrame` 时，在 `DataFrame` 读取阶段提前选择列可能会很有用。来自 Spark 等其他平台的用户对谓词下推很熟悉，即使你没有明确指定所需列，平台也会进行优化，只读取计算所需的列。Dask 目前尚未提供这种优化。

在 `DataFrame` 转换的早期设置智能索引，在复杂查询之前，可以加速处理。请注意，Dask 目前尚不支持多级索引。对于来自其他平台的多级索引 `DataFrame`，常见的变通方法是将其映射为单个拼接列。例如，当从非 Dask 的列式数据集（如 pandas 的 `pd.MultiIndex`，其索引有两列——假设为 `col1` 和 `col2`）迁移时，一个简单的变通方法是在 Dask `DataFrame` 中引入一个新列 `col1_col2` 作为 Dask 的索引。

在转换阶段，调用 `.compute()` 会将大型分布式 Dask `DataFrame` 合并为单个分区，该分区应能放入 RAM。如果无法放入，可能会遇到问题。另一方面，如果你已将 100 GB 的输入数据过滤到 10 GB（假设你的 RAM 为 15 GB），那么在过滤操作后通过调用 `.compute()` 来降低并行度可能是个好主意。你可以通过调用 `df.memory_usage(deep=True).sum()` 来检查 `DataFrame` 的内存使用情况，以确定是否适合这样做。如果在过滤操作后有一个复杂且昂贵的 shuffle 操作（例如与新的更大数据集进行 `.join()`），这样做尤其有用。

#### 提示

Dask `DataFrame` 不像 pandas `DataFrame` 用户可能熟悉的那样支持值可变。由于无法对特定值进行内存中修改，更改值的唯一方式是对整个 `DataFrame` 的整列进行 map 操作。如果内存中值更改是你经常需要做的操作，最好使用外部数据库。

## 将 SQL 移植到 Dask

Dask 本身不提供 SQL 引擎，但确实原生支持从 SQL 数据库读取数据的选项。有许多不同的库可用于与现有 SQL 数据库交互，并将 Dask `DataFrame` 视为 SQL 表直接运行 SQL 查询（参见 示例 9-4）。有些甚至允许你直接使用类似 Google BigQuery ML 的 SQL ML 语法构建和提供 ML 模型。在 示例 11-14 和 示例 11-15 中，我们将展示 Dask 原生 `read_sql()` 函数的使用，以及使用 Dask-SQL 运行 SQL ML。

##### 示例 9-4. 从 Postgres 数据库读取

```
df = dd.read_sql_table('accounts', 'sqlite:///path/to/your.db',
                       npartitions=10, index_col='id')
```

FugueSQL 为 PyData 技术栈（包括 Dask）提供 SQL 兼容性。该项目尚处于早期阶段，但前景看好。FugueSQL 的主要优势在于代码可在 pandas、Dask 和 Spark 之间移植，提供了更强的互操作性。FugueSQL 可以使用 `DaskExecutionEngine` 运行其 SQL 查询，或者在你已经使用的 Dask `DataFrame` 上运行 FugueSQL 查询。此外，你也可以在笔记本中对 Dask `DataFrame` 快速运行 SQL query。示例 9-5 展示了在笔记本中使用 FugueSQL 的示例。FugueSQL 的缺点是需要 ANTLR 库，而 ANTLR 库又需要 Java 运行时。

##### 示例 9-5. 使用 FugueSQL 在 Dask DataFrame 上运行 SQL

```
from fugue_notebook import setup
setup (is_lab=True)
ur = ('https://d37ci6vzurychx.cloudfront.net/trip-data/'
      'yellow_tripdata_2018-01.parquet')
df = dd.read_parquet(url)

%%fsql dask
tempdf = SELECT VendorID, AVG (total_amount) AS average_fare FROM df
GROUP BY VendorID

SELECT *
FROM tempdf
ORDER BY average fare DESC
LIMIT 5
PRINT
```

|  | VendorID | average_fare |
| --- | --- | --- |
| `0` | 1 | 15.127384 |
| `1` | 2 | 15.775723 |

```
schema: VendorID:long, average_fare:double
```

另一种方法是使用 Dask-SQL 库。该包使用 Apache Calcite 提供 SQL 解析前端，用于查询 Dask `DataFrame`。借助该库，你可以将大多数基于 SQL 的操作传递给 Dask-SQL 上下文，它会被自动处理。该引擎处理标准 SQL 输入如 `SELECT`、`CREATE TABLE`，还支持使用 `CREATE MODEL` 语法创建 ML 模型。

## 部署监控

与许多其他分布式库一样，Dask 提供日志功能，你可以配置 Dask 日志发送到存储系统。具体方法因部署环境以及是否涉及 Jupyter 而异。

Dask 客户端公开了 `get_worker_logs()` 和 `get_scheduler_logs()` 方法，如需在运行时访问可以调用。此外，类似于其他分布式系统日志，你可以按主题记录事件，使其按事件类型轻松访问。

示例 9-6 是一个向客户端添加自定义日志事件的简单示例。

##### 示例 9-6. 按主题记录基本日志

```
from dask.distributed import Client

client = Client()
client.log_event(topic="custom_events", msg="hello world")
client.get_events("custom_events")
```

示例 9-7 在前一个示例基础上构建，但将执行上下文切换到分布式集群设置，用于可能更复杂的自定义结构化事件。Dask 客户端监听并累积这些事件，我们可以检查它们。我们从 Dask `DataFrame` 开始，然后运行一些计算密集型任务。此示例使用 `softmax` 函数，这是许多机器学习应用中常见的计算。一个常见的机器学习困境是：为了精度使用更复杂的激活或损失函数，牺牲性能（从而减少训练轮次但获得更稳定的梯度），还是反之。为了弄清楚这一点，我们插入代码来记录自定义结构化事件，以计时该特定函数的计算开销。

##### 示例 9-7. 在工作者上进行结构化日志记录


 
 ```python
from dask.distributed import Client, LocalCluster

client = Client(cluster)  # Connect to distributed cluster and override default

d = {'x': [3.0, 1.0, 0.2], 'y': [2.0, 0.5, 0.1], 'z': [1.0, 0.2, 0.4]}
scores_df = dd.from_pandas(pd.DataFrame(data=d), npartitions=1)

def compute_softmax(partition, axis=0):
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
    partition.log_event("softmax", {"start": start, "x": x, "stop": stop})
    dask.distributed.get_worker().log_event(
        "softmax", {"start": start, "input": x, "stop": stop})
    return ret

scores_df.apply(compute_softmax, axis=1, meta=object).compute()
client.get_events("softmax")
```

## 结论

在本章中，你回顾了迁移现有分析工程工作时的重大问题和考量。你还了解了 Dask 与 Spark、R 和 pandas 相比的一些功能差异。有些功能 Dask 尚未实现，有些功能 Dask 实现得更加稳健，还有一些则是将计算从单机迁移到分布式集群时固有的转换差异。由于大规模数据工程往往在许多库中使用相似的术语和名称，因此很容易忽视那些导致更大性能或正确性问题的细微差别。牢记这些差异将有助于你开启 Dask 之旅。

# 第 10 章 Dask 与 GPU 及其他特殊资源

有时，解决扩展问题的答案不是投入更多计算机，而是投入不同类型的资源。一个例子可能是：一万只猴子试图复现莎士比亚的作品， versus 一个莎士比亚。虽然性能各有不同，但一些基准测试表明，使用 GPU 相比 CPU 在模型训练时间上[最高可提升 85%](https://oreil.ly/Iw3Sv)。延续其模块化传统，Dask 的 GPU 逻辑存在于其周围的库和生态系统中。这些库可以在一组 GPU 工作节点上运行，也可以在一台主机的不同 GPU 上并行化工作。

我们在计算机上完成的大部分工作都是在 CPU 上进行的。GPU 最初是为显示视频而创建的，但涉及执行大量向量化浮点（例如非整数）运算。在向量化运算中，相同的操作会并行应用于大量数据集，就像 `map` 一样。张量处理单元（TPU）与 GPU 类似，但不用于图形处理。

就我们的目的而言，在 Dask 中，我们可以将 GPU 和 TPU 视为专门用于卸载大型向量化计算的加速器，但还有许多其他类型的加速器。虽然本章大部分内容聚焦于 GPU，但相同的一般技术——尽管使用不同的库——通常也适用于其他加速器。其他类型的特殊资源包括 NVMe 驱动器、更快（或更大）的 RAM、TCP/IP 卸载、Just-a-Bunch-of-Disks 扩展端口以及英特尔的 OPTAIN 内存。特殊资源/加速器可以改善从网络延迟到大型文件磁盘写入的方方面面。这些资源的共同点是，Dask 对它们没有内置的理解，你需要自己向 Dask 调度器提供这些信息并加以利用。

本章将探讨 Python 中加速分析的现状，以及如何将这些工具与 Dask 结合使用。你将了解哪些问题适合 GPU 加速、一些关于其他类型加速器的知识，以及如何将这些知识应用到你的问题中。

> **警告**
>
> 云账户和可访问 GPU 的机器对互联网上那些不太正派的人特别有吸引力，因为挖掘加密货币相对容易。如果你习惯于仅处理公共数据和宽松的安全控制，请借此机会审查你的安全流程，并将运行时访问权限限制为仅需要的人。否则，请准备好面对一笔巨大的云账单。

## 透明加速器与非透明加速器

加速器大致分为两类：透明的（无需代码或更改）和非透明的优化器。加速器是否透明很大程度上取决于我们技术栈中更底层的人是否已将其对我们透明化。

TCP/IP 卸载在用户空间层面通常是透明的，这意味着操作系统会为我们处理它。NVMe 驱动器通常也是透明的，通常看起来与旋转磁盘相同，只是速度更快。让 Dask 了解透明优化器仍然很重要；例如，磁盘密集型工作负载应该调度到具有更快磁盘的机器上。

非透明加速器包括 GPU、Optane、QAT 等。使用这些需要更改我们的代码才能利用它们。有时这可以简单到替换不同的库，但并非总是如此。许多非透明加速器需要复制我们的数据或特殊格式才能操作。这意味着如果某个操作相对较快，迁移到优化器反而可能使其变慢。

## 了解 GPU 或 TPU 是否能提供帮助

并非每个问题都适合 GPU 加速。GPU 特别擅长同时对大量数据点执行相同的计算。如果一个问题适合向量化计算，那么 GPU 很可能也适合它。

一些从 GPU 加速中受益的常见问题包括：

- 机器学习
- 线性代数
- 物理模拟
- 图形处理（这并不意外）

GPU 不适合分支繁多的非向量化工作流，或者数据复制成本与计算成本相当或更高的工作流。

## 让 Dask 感知资源

如果你已确定你的问题适合使用特殊资源，下一步就是[让调度器了解哪些机器和进程拥有该资源](https://oreil.ly/EHFTr)。你可以通过在工作节点启动时添加环境变量或命令行标志来实现（例如，`--resources "GPU=2"` 或 `DASK_DISTRIBUTED__WORKER__RESOURCES__GPU=2`）。

对于 NVIDIA 用户，`dask-cuda` 包可以为每个 GPU 启动一个工作节点，将 GPU 和线程绑定在一起以提升性能。例如，在我们的 GPU 资源 Kubernetes 集群上，我们将工作节点配置为使用 `dask-cuda-worker` 启动器，如示例 10-1 所示。

##### 示例 10-1. 在 Dask Kubernetes 模板中使用 `dask-cuda-worker` 包

```python
worker_template = make_pod_spec(image='holdenk/dask:latest',
                                memory_limit='8G', memory_request='8G',
                                cpu_limit=1, cpu_request=1)
worker_template.spec.containers[0].resources.limits["gpu"] = 1
worker_template.spec.containers[0].resources.requests["gpu"] = 1
worker_template.spec.containers[0].args[0] = "dask-cuda-worker --resources 'GPU=1'"
worker_template.spec.containers[0].env.append("NVIDIA_VISIBLE_DEVICES=ALL")
# Or append --resources "GPU=2"
```

这里你看到我们仍然添加了 `--resources` 标志，以便在混合环境中我们可以只选择 GPU 工作节点。


 
如果你使用 Dask 在单台计算机上的多个 GPU 之间调度工作（例如，使用 Dask 本地模式配合 CUDA），同一个 `dask-cuda` 包提供了 `LocalCUDACluster`。与 `dask-cuda-worker` 一样，你仍然需要手动添加资源标签，如示例 10-2 所示，但 `LocalCUDACluster` 会启动正确的工作进程并将它们绑定到线程。

##### 示例 10-2. 带有资源标签的 `LocalCUDACluster`

```
from dask_cuda import LocalCUDACluster
from dask.distributed import Client
# 注意：resources= 标志很重要；默认情况下
# LocalCUDACluster *不会* 标记任何资源，这可能导致
# 将代码移植到某些工作进程有 GPU 而某些没有的集群时
# 出现问题。
cluster = LocalCUDACluster(resources={"GPU": 1})
client = Client(cluster)
```

## 注意

对于同构集群，你可能觉得避免标记这些资源很诱人，但除非工进程/线程与加速器之间始终是 1:1 映射（或者加速器可以被所有工作进程同时使用），标记这些资源仍然是有益的。这对于 GPU/TPU 等不可共享（或难以共享）的资源尤为重要，因为 Dask 可能会调度两个试图访问 GPU 的任务。但对于 NVMe 驱动器或 TCP/IP 卸载等可共享资源，如果它存在于集群的每个节点上且始终如此，你可能可以跳过标记。

需要注意的是，Dask 不管理自定义资源（包括 GPU）。如果另一个进程在未请求 Dask 的情况下使用了所有 GPU 核心，对此没有任何保护措施。从某些方面来说，这让人联想到早期计算时代的"协作式"多任务处理；我们依赖于邻居的良好行为。

## 警告

Dask 依赖于行为良好的 Python 代码，即不使用未请求的资源，并在完成后释放资源。最常见的情况是内存泄漏（包括加速和非加速的），通常发生在 CUDA 等在外部分配内存的专用库中。这些库通常有特殊步骤需要你在完成请求的任务时调用，以便将资源释放给其他人使用。

## 安装库

既然 Dask 已经知道你集群上的特殊资源，现在是时候确保你的代码能够利用它们了。通常（但并非总是），这些加速器需要安装某种特殊库，这可能涉及漫长的编译时间。在可能的情况下，从 conda 安装加速器库并预先安装在工作进程上（在容器中或主机上）可以帮助减少这种开销。

对于 Kubernetes（或其他 Docker 容器用户），你可以通过制作带有预装加速器库的自定义容器来实现，如示例 10-3 所示。

##### 示例 10-3. 预安装 cuDF

```
# 使用 Dask 基础镜像；但对于 arm64，我们必须使用自定义构建的
# FROM ghcr.io/dask/dask
FROM holdenk/dask:latest

# arm64 通道
RUN conda config --add channels rpi
# Numba 和 conda-forge 通道
RUN conda config --add channels numba
RUN conda config --add channels conda-forge
# 一些 CUDA 特定内容
RUN conda config --add channels rapidsai
# 加速器库通常涉及大量原生代码，所以用 conda
# 安装更快
RUN conda install numba -y
# GPU 支持（NV）
RUN conda install cudatoolkit -y
# GPU 支持 AMD
RUN conda install roctools -y || echo "No roc tools on $(uname -a)"
# 许多 GPU 加速库在 rapidsai 通道中
# 这些无法通过 pip 安装
RUN conda install cudf -y
```

然后，要构建这个，我们运行示例 10-4 所示的脚本。

##### 示例 10-4. 构建自定义 Dask Docker 容器

```
#/bin/bash
set -ex

docker buildx build -t holdenk/dask-extended  --platform \
  linux/arm64,linux/amd64 --push . -f Dockerfile
docker buildx build -t holdenk/dask-extended-notebook  --platform \
  linux/arm64,linux/amd64 --push . -f NotebookDockerfile
```

## 在 Dask 任务中使用自定义资源

重要的是，你要确保需要加速器的任务在有可用加速器 workstations 的工作进程上运行。你可以在 Dask 中调度任务时请求特殊资源，要么在 `client.submit` 中显式指定，如示例 10-5 所示，要么通过为现有代码添加注解，如示例 10-6 所示。

##### 示例 10-5. 提交请求 GPU 的任务

```
future = client.submit(how_many_gpus, 1, resources={'GPU': 1})
```

##### 示例 10-6. 将一组操作注解为需要 GPU

```
with dask.annotate(resources={'GPU': 1}):
    future = client.submit(how_many_gpus, 1)
```

如果你从有 GPU 资源的集群迁移到没有的集群，这段代码将无限期挂起。后面介绍的 CPU 回退设计模式可以缓解这个问题。

## 装饰器（包括 Numba）

Numba 是一个流行的高性能 Python JIT 编译库，它也支持各种加速器。大多数 JIT 代码以及许多装饰器函数通常不能直接序列化，因此尝试直接用 `dask.submit` 处理 Numba，anus 如示例 10-7 所示，是行不通的。相反，正确的方式是包装函数，如示例 10-8 所示。

##### 示例 10-7. 装饰器难题

```
# 在本地模式下有效，但在分布式模式下无效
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

##### 示例 10-8. 装饰器变通方法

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

## 注意

示例 10-7 在本地模式下有效——但在扩展时无效。

## GPU

与 Python 中的大多数任务一样，有许多不同的库可用于 GPU 编程。许多库支持 NVIDIA 的 CUDA（计算统一设备架构），并对 AMD 新的开放 HIP/Radeon Open Compute 模块（ROCm）接口提供实验性支持。NVIDIA 和 CUDA 率先进入市场，采用率远高于 AMD 的 Radeon Open Compute 模块——以至于 ROCm 非常注重支持将 CUDA 软件移植到 ROCm 平台。

我们不会深入探讨 Python GPU 库的世界，但你可能想查看 [Numba for GPUs](https://oreil.ly/i-FVO)、[TensorFlow GPU 支持](https://oreil.ly/vChSG)和 [PyTorch 的 GPU 支持](https://oreil.ly/sdLjo)。

大多数具有某种 GPU 支持的库都需要编译大量非 Python 代码。因此，通常最好使用 conda 安装这些库，因为 conda 通常具有更完整的二进制包，让你可以跳过编译步骤。

## 基于 Dask 构建的 GPU 加速


 
扩展 Dask 的三个主要 CUDA 库是 `cuDF`（以前称为 `dask-cudf`）、`BlazingSQL` 和 `cuML`。目前这些库专注于 NVIDIA GPU。

> **注意**
>
> Dask 目前没有支持 OpenCL 或 HIP 集成的库。但这并不妨碍你使用支持 GPU 的库（如 TensorFlow）来使用 GPU，正如前面所展示的那样。

### cuDF

[cuDF](https://oreil.ly/BZ9x2) 是 Dask DataFrame 库的 GPU 加速版本。一些[基准测试显示性能提升可达 7 倍~50 倍](https://oreil.ly/unpvl)。但并非所有 DataFrame 操作都能获得同样的加速。例如，如果你进行逐行操作而非向量化类型操作，使用 `cuDF` 可能会比使用 Dask 的 DataFrame 库更慢。`cuDF` 支持大多数你可能常用的数据类型，但并非全部。

> **注意**
>
> 在底层，`cuDF` 经常将工作委托给 `cuPY` 库，但由于它是由 NVIDIA 员工创建的，其重点是支持 NVIDIA 硬件，因此 `cuDF` 不直接支持 ROCm。

### BlazingSQL

`BlazingSQL` 利用 GPU 加速提供超快速的 SQL 查询。`BlazingSQL` 运行在 `cuDF` 之上。

> **注意**
>
> 虽然 `BlazingSQL` 是一个很棒的工具，但它的很多文档都有问题。例如，在撰写本文时，主 README 中链接的示例没有一个能正常访问，而且文档站点完全离线。

### cuStreamz

另一个用于 GPU 流处理的 GPU 加速库是 `cuStreamz`，它基本上是 Dask streaming 和 `cuDF` 的结合；我们在附录 D 中会详细介绍。

## 释放加速器资源

在 GPU 上分配内存往往很慢，因此许多库会保留这些资源。在大多数情况下，如果 Python 虚拟机退出，资源就会被清理。最后的手段是使用 `client.restart` 重启所有工作进程。如果可能的话，最好手动管理资源——这取决于具体的库。例如，`cuPY` 用户可以通过调用 `free_all_blocks()` 来释放已使用的内存块，具体参见[内存管理文档](https://oreil.ly/hpxkg)。

## 设计模式：CPU 回退

CPU 回退是指尝试使用加速器（如 GPU 或 TPU），如果加速器不可用，则回退到常规的 CPU 代码路径。在大多数情况下，这是一个好的设计模式，因为加速器（如 GPU）可能很昂贵，而且不一定总是可用。然而，在某些情况下，CPU 和 GPU 之间的性能差距如此之大，以至于回退到 CPU 不太可能在实际可行的时间内完成；这种情况最常出现在深度学习算法中。

面向对象编程和鸭子类型在某种程度上很适合这种设计模式，因为只要两个类实现了你正在使用的接口的相同部分，你就可以互换使用它们。然而，就像用 Dask DataFrame 替换 pandas DataFrame 一样，这并不完美，尤其是在性能方面。

> **警告**
>
> 在一个更好的世界里，我们可以提交请求 GPU 资源的任务，如果无法调度，就可以切换回仅 CPU 资源。不幸的是，Dask 的资源调度更接近"尽力而为"，因此我们可能会被调度到没有请求资源的节点上。

## 结论

专用加速器（如 GPU）可以为你的工作流带来巨大的差异。为你的工作流选择合适的加速器很重要，有些工作流并不适合加速。Dask 不会自动使用任何加速器，但有各种库可以用于 GPU 计算。这些库中的许多在创建时并没有考虑到共享计算，因此要注意意外的资源泄漏，尤其是 GPU 资源往往更昂贵。

---

# 第 11 章 使用 Dask 进行机器学习

既然你已经了解了 Dask 的各种不同数据类型、计算模式、部署选项和库，我们就可以着手解决机器学习了。你会很快发现，使用 Dask 进行机器学习非常直观，因为它与许多其他流行的 ML 库运行在相同的 Python 环境中。大部分繁重的工作由 Dask 的内置数据类型和 Dask 的分布式调度器完成，使用户能够享受愉快的编码体验。

本章将主要使用 `Dask-ML` 库，这是来自 Dask 开源项目的一个得到有力支持的 ML 库，但我们也会重点介绍其他库，如 `XGBoost` 和 `scikit-learn`。`Dask-ML` 库设计为既可以在集群中运行，也可以在本地运行。`Dask-ML` 通过扩展许多常见的 ML 库来提供熟悉的接口。ML 与到目前为止讨论的许多任务不同，因为它需要框架（这里是 `Dask-ML`）更紧密地协调工作。在本章中，我们将展示一些你可以在自己的程序中使用它的方式，并提供一些技巧。

由于 ML 是一个如此广泛而多样的学科，我们只能涵盖 `Dask-ML` 有用武之地的部分情况。本章将从实践者的角度讨论一些常见的工作模式，如探索性数据分析、随机拆分、特征化、回归和深度学习推理，帮助你快速上手 Dask。如果你没有看到特定的库或用例，仍然有可能通过 Dask 进行加速，你应该查看 [Dask-ML 的 API 指南](https://oreil.ly/eJGHU)。然而，ML 不是 Dask 的主要关注点，因此你可能会发现需要使用其他工具，如 `Ray`。

## 并行化 ML

许多 ML 工作负载在两个维度上面临扩展挑战：模型大小和数据大小。训练具有大型特征或组件的模型（如许多深度学习模型）往往会变成计算密集型，训练、预测和评估模型变得缓慢且难以管理。另一方面，许多 ML 模型，即使是看似简单的回归模型，在面对无法放入单台机器的大量训练数据集时，也常常被拉伸到极限，在扩展挑战中变成内存密集型。

对于内存密集型工作负载，我们介绍过的 Dask 高级集合（如 Dask array、DataFrame 和 bag）与 `Dask-ML` 库结合，提供原生扩展能力。对于计算密集型工作负载，Dask 通过 `Dask-ML` 和 `Dask-joblib` 等集成来并行化训练。对于 `scikit-learn`，Dask 可以使用 `Dask-joblib` 管理集群范围的工作分配。你可能会注意到每个工作流需要不同的库；这是因为每个 ML 工具使用自己的并行化方法，而 Dask 对其进行了扩展。

你可以将 Dask 与许多流行的机器学习库一起使用，包括 `scikit-learn` 和 `XGBoost`。你可能已经熟悉了你最喜欢的 ML 库中的单机并行性。Dask 将这些单机框架（如 `Dask-joblib`）扩展到通过网络连接的机器上。

## 何时使用 Dask-ML


 
Dask 在并行任务中表现出色，尤其适用于分布式可变状态有限的情况（如大型模型权重）。Dask 通常用于机器学习模型的推理/预测，这比训练要简单。而模型训练则往往需要更多形式的 worker 间通信，例如模型权重更新和重复循环，且每个训练周期的计算量有时会有所不同。你可以将 Dask 用于这两种场景，但其在训练方面的采用率和工具普及度尚不广泛。

Dask 与常见数据准备工具的集成——包括 `pandas`、`NumPy`、`PyTorch` 和 `TensorFlow`——使得构建推理流水线更加容易。在基于 JVM 的工具（如 Spark）中，使用这些库会带来更高的开销。

Dask 的另一个绝佳应用场景是训练前的特征工程和大规模数据集的绘图可视化。Dask 的预处理函数通常使用与 `scikit-learn` 相同的签名，并以相同的方式工作，同时将工作分布到多台机器上。同样，在绘图和可视化方面，Dask 能够生成大规模数据集的美观图表，超越了 `matplotlib`/`seaborn` 的常规限制。

对于更复杂的机器学习和深度学习工作，一些用户选择单独生成 `PyTorch` 或 `TensorFlow` 模型，然后使用生成的模型通过 Dask 进行推理工作负载。这使得 Dask 端的工作负载变得极其简单并行。另一种选择是，一些用户选择使用延迟模式将训练数据写入 Dask `DataFrame`，然后将其输入到 `Keras` 或 `Torch` 中。需要注意的是，这样做需要中等程度的工作量。

正如前几章所讨论的，Dask 项目仍处于早期阶段，其中一些库仍在开发中，并附带免责声明。我们对 `Dask-ML` 库中使用的大多数数值方法进行了额外验证，以确保逻辑和数学正确且按预期工作。然而，一些依赖库附带警告，表明它们尚未准备好用于生产环境，尤其是与 GPU 感知工作负载和大规模分布式工作负载相关的情况。我们预计随着社区的发展以及用户贡献反馈，这些问题将得到解决。

## Dask-ML 和 XGBoost 入门

`Dask-ML` 是 Dask 官方支持的机器学习库。在这里，我们将介绍 `Dask-ML` API 提供的功能；它如何将 Dask、`pandas` 和 `scikit-learn` 集成到其函数中；以及 Dask 与其 `scikit-learn` 等价物之间的一些差异。此外，我们还将介绍一些 `XGBoost` 梯度提升集成。我们将主要使用之前用过的纽约市黄色出租车数据来演示示例。你可以直接从[纽约市网站](https://oreil.ly/lbU5V)访问该数据集。

## 特征工程

与任何良好的数据科学工作流一样，我们从清理开始，应用缩放器和变换。`Dask-ML` 提供了 `scikit-learn` 中大多数预处理 API 的即插即用替代品，包括 `StandardScaler`、`PolynomialFeatures`、`MinMaxScaler` 等。

你可以将多个列传递给转换器，每个列都会被归一化，结果是一个延迟的 Dask `DataFrame`，你需要对其调用 `compute`。

在示例 11-1 中，我们将行程距离（单位为英里）和总金额（单位为美元）缩放到它们各自的缩放变量。这是我们在第 4 章中进行的探索性数据分析的延续。

### 示例 11-1. 使用 `StandardScaler` 进行 Dask DataFrame 预处理

```
from dask_ml.preprocessing import StandardScaler
import dask.array as da
import numpy as np

df = dd.read_PARQUET(url)
trip_dist_df = df[["trip_distance", "total_amount"]]
scaler = StandardScaler()

scaler.fit(trip_dist_df)
trip_dist_df_scaled = scaler.transform(trip_dist_df)
trip_dist_df_scaled.head()
```

对于分类变量，虽然 `Dask-ML` 中有 `OneHotEncoder`，但它的效率不如其 `scikit-learn` 等价物，也无法一对一替换。在这一点上，我们建议使用 `Categorizer` 来编码分类数据类型。^(([3)])

示例 11-2 展示了如何在保留现有 `DataFrame` 的同时对特定列进行分类。我们选择 `payment_type`，它原本编码为整数，但实际上是一个四分类的分类变量。我们调用 `Dask-ML` 的 `Categorizer`，同时使用 `pandas` 的 `CategoricalDtype` 来提供类型提示。虽然 Dask 确实具有类型推断功能（例如，它可以自动推断类型），但在程序中明确总是更好的。

### 示例 11-2. 使用 Dask-ML 将 Dask DataFrame 预处理为分类变量

```
from dask_ml.preprocessing import Categorizer
from pandas.api.types import CategoricalDtype

payment_type_amt_df = df[["payment_type", "total_amount"]]

cat = Categorizer(categories={"payment_type": CategoricalDtype([1, 2, 3, 4])})
categorized_df = cat.fit_transform(payment_type_amt_df)
categorized_df.dtypes
payment_type_amt_df.head()
```

或者，你可以选择使用 Dask `DataFrame` 内置的分类器。虽然 `pandas` 对 `Object` 和 `String` 作为分类数据类型较为宽松，但 Dask 会拒绝这些列，除非它们首先被读取为分类变量。有两种方法可以做到这一点：在读取数据时将列声明为分类变量，使用 `dtype={col: categorical}`，或者在调用 `get_dummies` 之前进行转换，使用 `df.categorize("col1")`。这里的原理是 Dask 采用惰性求值，无法在没有看到完整唯一值列表的情况下从列中创建虚拟变量。调用 `.categorize()` 很方便，并允许动态处理额外的类别，但请记住，它确实需要先扫描整列以获取类别，然后再进行一次完整扫描来转换该列。因此，如果你已经知道类别且它们不会变化，你应该直接调用 `DummyEncoder`。

示例 11-3 一次性对多个列进行分类。在调用 `execute` 之前不会具体化任何内容，因此你可以一次性链式调用多个预处理操作。

### 示例 11-3. 使用 Dask DataFrame 内置功能将 Dask DataFrame 预处理为分类变量

```
train = train.categorize("VendorID")
train = train.categorize("passenger_count")
train = train.categorize("store_and_fwd_flag")

test = test.categorize("VendorID")
test = test.categorize("passenger_count")
test = test.categorize("store_and_fwd_flag")
```

`DummyEncoder` 是 `Dask-ML` 中等价于 `scikit-learn` 的 `OneHotEncoder`，它将变量转换为 `uint8`，即八位无符号整数，这样更加节省内存。

同样，Dask `DataFrame` 函数也能提供类似的结果。示例 11-4 在分类列上演示了这一点，示例 11-5 则对日期时间进行了预处理。日期时间处理起来可能比较棘手。在这种情况下，Python 原生地反序列化日期时间。请记住始终检查日期时间转换，并事先应用必要的变换。

### 示例 11-4. 使用 Dask DataFrame 内置功能将 Dask DataFrame 预处理为虚拟变量

```
from dask_ml.preprocessing import DummyEncoder

dummy = DummyEncoder()
dummified_df = dummy.fit_transform(categorized_df)
dummified_df.dtypes
dummified_df.head()
```

### 示例 11-5. 使用 Dask DataFrame 内置功能将日期时间预处理为虚拟变量


 
 ```
train['Hour'] = train['tpep_pickup_datetime'].dt.hour
test['Hour'] = test['tpep_pickup_datetime'].dt.hour

train['dayofweek'] = train['tpep_pickup_datetime'].dt.dayofweek
test['dayofweek'] = test['tpep_pickup_datetime'].dt.dayofweek

train = train.categorize("dayofweek")
test = test.categorize("dayofweek")

dom_train = dd.get_dummies(
    train,
    columns=['dayofweek'],
    prefix='dom',
    prefix_sep='_')
dom_test = dd.get_dummies(
    test,
    columns=['dayofweek'],
    prefix='dom',
    prefix_sep='_')

hour_train = dd.get_dummies(
    train,
    columns=['dayofweek'],
    prefix='h',
    prefix_sep='_')
hour_test = dd.get_dummies(
    test,
    columns=['dayofweek'],
    prefix='h',
    prefix_sep='_')

dow_train = dd.get_dummies(
    train,
    columns=['dayofweek'],
    prefix='dow',
    prefix_sep='_')
dow_test = dd.get_dummies(
    test,
    columns=['dayofweek'],
    prefix='dow',
    prefix_sep='_')
```

Dask-ML 的 `train_test_split` 方法比 Dask DataFrames 的版本更加灵活。两者都是分区感知的，我们使用它们而不是 scikit-learn 的等效方法。scikit-learn 的 `train_test_split` 也可以在这里调用，但它不是分区感知的，可能会导致工作人员之间的大量数据移动，而 Dask 的实现会在每个分区上分割训练集和测试集，避免了洗牌操作（参见示例 11-ower）。

##### 示例 11-6. Dask DataFrame 伪随机分割

```
from dask_ml.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    df['trip_distance'], df['total_amount'])
```

由于随机分割是按每个分区块进行的，随机行为在整个 DataFrame 上并不能保证均匀分布。如果你怀疑某些分区可能存在偏斜，应该先计算、重新分配，然后再进行洗牌分割。

## 模型选择与训练

许多与 scikit-learn 模型选择相关的函数，包括交叉验证、超参数搜索、聚类、回归、插补和评分方法，都已移植到 Dask 中作为即插即用的替代品。通过使用 Dask 的任务图视图，有一些值得注意的改进使这些函数比简单的并行计算架构运行得更高效。

大多数基于回归的模型都已为 Dask 实现，可以用作 scikit-learn 的替代品。^4^ 许多 scikit-learn 用户都熟悉 pandas 的 `.reshape()` 任务，需要他们将 pandas DataFrame 转换为二维数组，以便 scikit-learn 能够工作。对于某些 Dask-ML 函数，你仍然需要调用 `ddf.to_dask_array()` 来将 DataFrame 转换为数组，然后再进行训练。最近，一些 Dask-ML 已经改进为可以直接在 Dask DataFrames 上工作，但并非所有库都支持。

示例 11-7 演示了使用 Dask-ML 进行直接的多变量线性回归。假设你想在两个预测列和一个输出列上构建回归模型。你需要应用 `.to_array()` 将数据类型转换为 Dask 数组，然后将其传递给 Dask-ML 的 `LinearRegression` 实现。注意我们需要将转换具体化为数组，并给出了明确的块大小。这是因为 Dask-ML 的底层线性模型实现还不能完全从之前的步骤中推断出块大小。 yourselves 我们还特意使用了 scikit-learn 的评分库，而不是 Dask-ML。我们注意到 Dask-ML 与块大小存在实现上的问题。^5^ 好在此时，这个计算是一个归约步骤，可以在没有任何 Dask 特定逻辑的情况下工作。^6^

##### 示例 11-7. 使用 Dask-ML 进行线性回归

```
from dask_ml.linear_model import LinearRegression
from dask_ml.model_selection import train_test_split

regr_df = df[['trip_distance', 'total_amount']].dropna()
regr_X = regr_df[['trip_distance']]
regr_y = regr_df[['total_amount']]

X_train, X_test, y_train, y_test = train_test_split(
    regr_X, regr_y)

X_train = X_train.to_dask_array(lengths=[100]).compute()
X_test = X_test.to_dask_array(lengths=[100]).compute()
y_train = y_train.to_dask_array(lengths=[100]).compute()
y_test = y_test.to_dask_array(lengths=[100]).compute()

reg = LinearRegression()
reg.fit(X_train, y_train)
y_pred = reg.predict(X_test)

r2_score(y_test, y_pred)
```

请注意，scikit-learn 和 Dask-ML 的模型函数参数是相同的，但目前有些参数不受支持。例如，`LogisticRegression` 在 Dask-ML 中可用，但不支持多类求解器，这意味着目前还没有在 Dask-ML 中实现多类求解器的精确等效方法。因此，如果你想使用多项损失求解器 `newton-cg` 或 `newton-cholesky`，可能无法工作。对于大多数 `LogisticRegression` 的使用，默认的 `liblinear` 求解器就能满足需求。实际上，这个限制只适用于更小众和高级的用例。

对于超参数搜索，Dask-ML 有 scikit-learn 等效的 `GridSearchCV` 用于对参数值进行穷举搜索，以及 `RandomizedSearchCV` 用于从列表中随机尝试超参数。如果数据和结果模型不需要太多扩展，这些可以直接运行，类似于 scikit-learn 的变体。

交叉验证和超参数调优即使对于较小的数据集来说也是一个代价高昂的过程，任何运行过 scikit-learn 交叉验证的人都会证实这一点。Dask 用户经常处理的数据集大到使用穷举搜索算法都不可行。作为替代方案，Dask-ML 实现了几种额外的自适应算法和基于 hyperband 的方法，这些方法以坚实的数学基础更快地接近调优参数。^7^ `HyperbandSearchCV` 方法的作者要求使用时引用该文献。^8^

## 当没有 Dask-ML 等效方法时

如果某个函数存在于 scikit-learn 或其他数据科学库中，但不在 Dask-ML 中，你可以编写所需代码的分布式版本。毕竟，Dask-ML 可以被认为是 scikit-learn 的一个便捷包装器。

示例 11-8 使用了 scikit-learn 的学习函数 `SGDRegressor` 和 `LinearRegression`，并使用 `dask.delayed` 将延迟功能包装在方法周围。你可以对任何想要并行化的代码片段执行此操作。

##### 示例 11-8. 使用 Dask-ML 进行线性回归

```
from sklearn.linear_model import LinearRegression as ScikitLinearRegression
from sklearn.linear_model import SGDRegressor as ScikitSGDRegressor

estimators = [ScikitLinearRegression(), ScikitSGDRegressor()]
run_tasks = [dask.delayed(estimator.fit)(X_train, y_train)
             for estimator in estimators]
run_tasks
```

## 与 Dask 的 joblib 一起使用

或者，你可以将 scikit-learn 与 joblib 一起使用（参见示例 11-9），这是一个可以将任何 Python 函数作为流水线步骤在单台机器上计算的包。Joblib 非常适用于许多相互独立的并行计算。在这种情况下，拥有数百个核心的单台机器会很有帮助。虽然典型的笔记本电脑没有数百个核心，但使用它拥有的四个左右核心仍然是有益的。使用 Dask 版本的 joblib，你可以使用多台机器的核心。这对于在单台机器上计算受限的 ML 工作负载来说可能很有用。

##### 示例 11-9. 使用 joblib 并行化计算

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

## 使用 Dask 的 XGBoost
```


 
XGBoost 是一个流行的 Python 梯度提升库，用于并行树提升。著名的梯度提升方法包括自助聚合（bootstrap aggregation，简称 bagging）。各种梯度提升方法已应用于大型强子对撞机的高能物理数据分析中，用于训练深度神经网络以确认希格斯玻色子的发现。梯度提升方法目前被应用于地质或气候研究等科学领域。鉴于其重要性，我们认为 Dask-ML 上的 XGBoost 是一个实现良好的库，可供用户直接使用。

Dask-ML 内置支持 XGBoost 与 Dask 数组和 DataFrame 协同工作。通过在 Dask-ML 中使用 `XGBClassifiers`，你将设置 XGBoost 以分布式模式运行，这与你的 Dask 集群协同工作。当你这样做时，XGBoost 的主进程位于 Dask 调度器中，而 XGBoost 的工作进程则运行在 Dask 的工作进程上。数据分布通过 Dask DataFrame 处理，被拆分为 pandas DataFrame，并在同一台机器上的 Dask 工作进程和 XGBoost 工作进程之间进行通信。

XGBoost 使用 `DMatrix`（数据矩阵）作为其标准数据格式。XGBoost 内置了兼容 Dask 的 `DMatrix`，它接受 Dask 数组和 Dask DataFrame。一旦 Dask 环境设置完成，梯度提升器的使用就如你所预期的那样。像往常一样指定学习率、线程数和目标函数。示例 11-10 使用 Dask CUDA 集群并运行标准的梯度提升器训练。

##### 示例 11-10. 使用 Dask-ML 的梯度提升树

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
    {"booster": "gbtree", "verbosity": 2, "nthread": 4, "eta": 0.01, gamma=0,
     "max_depth": 5, "tree_method": "auto", "objective": "reg:squarederror"},
    dtrain,
    num_boost_round=4,
    evals=[(dtrain, "train")])
```

在 示例 11-11 中，我们运行一个简单的训练并绘制特征重要性。注意，当我们定义 `DMatrix` 时，我们显式指定了标签，标签名称从 Dask DataFrame 传入 `DMatrix`。

##### 示例 11-11. Dask-ML 使用 XGBoost 库

```
import xgboost as xgb

dtrain = xgb.DMatrix(X_train, label=y_train, feature_names=X_train.columns)
dvalid = xgb.DMatrix(X_test, label=y_test, feature_names=X_test.columns)
watchlist = [(dtrain, 'train'), (dvalid, 'valid')]
xgb_pars = {
    'min_child_weight': 1,
    'eta': 0.5,
    'colsample_bytree': 0.9,
    'max_depth': 6,
    'subsample': 0.9,
    'lambda': 1.,
    'nthread': -1,
    'booster': 'gbtree',
    'silent': 1,
    'eval_metric': 'rmse',
    'objective': 'reg:linear'}
model = xgb.train(xgb_pars, dtrain, 10, watchlist, early_stopping_rounds=2,
                  maximize=False, verbose_eval=1)
print('Modeling RMSLE %.5f' % model.best_score)

xgb.plot_importance(model, max_num_features=28, height=0.7)

pred = model.predict(dtest)
pred = np.exp(pred) - 1
```

将前面的示例结合起来，你现在可以编写一个函数来拟合模型、提供早停参数，并使用 XGBoost for Dask 定义预测（参见 示例 11-12）。这些将在你的主客户端代码中被调用。

##### 示例 11-12. 使用 Dask XGBoost 库进行梯度提升树训练和推理

```
import xgboost as xgb
from dask_cuda import LocalCUDACluster
from dask.distributed import Client

n_workers = 4
cluster = LocalCUDACluster(n_workers)
client = Client(cluster)

def fit_model(client, X, y, X_valid, y_valid,
              early_stopping_rounds=5) -> xgb.Booster:
    Xy_valid = dxgb.DaskDMatrix(client, X_valid, y_valid)
    # train the model
    booster = xgb.dask.train(
        client,
        {"booster": "gbtree", "verbosity": 2, "nthread": 4, "eta": 0.01, gamma=0,
         "max_depth": 5, "tree_method": "gpu_hist", "objective": "reg:squarederror"},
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

## 使用 Dask-SQL 的机器学习模型

另一个较新的补充是 Dask-SQL 库，它为简单的机器学习模型训练工作负载提供了便捷的封装。示例 11-13 将相同的 NYC 黄色出租车数据加载为 Dask DataFrame，然后将视图注册到 Dask-SQL 上下文。

##### 示例 11-13. 将数据集注册到 Dask-SQL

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

Dask-SQL 实现了与 BigQuery ML 类似的机器学习 SQL 语言，允许你简单地定义模型、将训练数据定义为 SQL 选择语句，然后对另一个选择语句运行推理。

你可以使用我们讨论过的大多数机器学习模型来定义模型，这将在后台运行 scikit-learn 机器学习模型。在 示例 11-14 中，我们使用 Dask-SQL 训练了之前训练过的 `LinearRegression` 模型。我们首先定义模型，告诉它使用 scikit-learn 的 `LinearRegression` 和目标列。然后我们输入包含必要列的训练数据。你可以使用 `DESCRIBE` 语句检查训练好的模型；然后在 `FROM PREDICT` 语句中，你可以看到模型如何用于对另一个 SQL 定义的数据集运行推理。

##### 示例 11-14. 在 Dask-SQL 上定义、训练和预测线性回归

```
import dask.dataframe as dd
import dask.datasets
from dask_sql import Context

c = Context()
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

类似地，如 示例 11-15 所示，你可以运行分类模型，类似于我们之前使用 Dask-ML 库讨论的 XGBoost 模型。

##### 示例 11-15. 使用 Dask-SQL 定义、训练和预测基于 XGBoost 构建的分类器

```
import dask.dataframe as dd
import dask.datasets
from dask_sql import Context

c = Context()
# define model
c.sql(
    """
CREATE MODEL classify_faretype WITH (
    model_class = 'XGBClassifier',
    target_column = 'ipt_surcharge', 'passenger_count', 'fare_type'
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

## 推理与部署

无论选择哪些库来训练和验证你的模型（可能是使用某些 Dask-ML 库，或者完全不使用 Dask 进行训练），在使用 Dask 进行 ethering model inference deployment 时，以下是一些需要牢记的注意事项。

### 手动分发数据和模型


 
将数据和预训练模型加载到 Dask 工作节点时，`dask.delayed` 是主要工具（参见示例 11-16）。分发数据时，应选择使用 Dask 的集合：`array` 和 `DataFrame`。正如你在第 4 章中回忆的那样，每个 Dask `DataFrame` 都由一个 pandas `DataFrame` 组成。这很有用，因为你可以编写一个方法，接收每个较小的 `DataFrame` 并返回计算输出。自定义函数和任务也可以通过 Dask `DataFrame` 的 `map_partitions` 函数按分区进行分配。

如果要读取大型数据集，请记得使用延迟表示法，以延迟具体化并避免过早进行不必要的读取。

#### 提示

`map_partitions` 传入的是一个逐行操作，该操作旨在适配到可序列化的代码中，并被编组到工作节点。你可以定义一个处理推理的自定义类来调用，但需要调用的是静态方法，而非依赖于实例的方法。我们在第 4 章中对此进行了更详细的介绍。

##### 示例 11-16. 在 Dask 工作节点上加载大文件

```
from skimage.io import imread
from skimage.io.collection import alphanumeric_key
from dask import delayed
import dask.array as da
import os

root, dirs, filenames = os.walk(dataset_dir)
# sample first file
imread(filenames[0])

@dask.delayed
def lazy_reader(file):
    return imread(file)

# we have a bunch of delayed readers attached to the files
lazy_arrays = [lazy_reader(file) for file in filenames]

# read individual files from reader into a dask array
# particularly useful if each image is a large file like DICOM radiographs
# mammography dicom tends to be extremely large
dask_arrays = [
    da.from_delayed(delayed_reader, shape=(4608, 5200,), dtype=np.float32)
    for delayed_reader in lazy_arrays
]
```

## 使用 Dask 进行大规模推理

使用 Dask 进行大规模推理时，你需要将训练好的模型分发到每个工作节点，然后将 Dask 集合（`DataFrame` 或 `array`）分发到这些分区上，每次处理集合的一部分，从而实现工作流的并行化。这种策略在简单的推理部署中效果很好。我们将介绍其中一种实现方式：使用 `map_partitions` 手动定义工作流，然后用 PyTorch 或 Keras/TensorFlow 模型包装现有函数。对于基于 PyTorch 的模型，你可以用 Skorch 包装模型，使其能够与 Dask-ML API 一起使用。对于 TensorFlow 模型，你需要使用 SciKeras 创建一个兼容 scikit-learn 的模型，以便用于 Dask-ML。对于 PyTorch，SaturnCloud 的 `dask-pytorch-ddp` 库目前使用最广泛。至于 Keras 和 TensorFlow，需要注意的是，虽然这是可行的，但 TensorFlow 存在一些问题，它不喜欢自己的某些线程被移动到其他工作节点。

部署推理的最通用方式是使用 Dask `DataFrame` 的 `map_partitions`（参见示例 11-17）。你可以使用自定义推理函数，该函数将在每一行上运行，数据通过分区映射到每个工作节点。

##### 示例 11-17. 使用 Dask DataFrame 进行分布式推理

```
import dask.dataframe as dd
import dask.bag as db

def rowwise_operation(row, arg *):
    # row-wise compute
    return result

def partition_operation(df):
    # partition wise logic
    result = df[col1].apply(rowwise_operation)
    return result

ddf = dd.read_csv("metadata_of_files")
results = ddf.map_partitions(partition_operation)
results.compute()

# An alternate way, but note the .apply() here becomes a pandas apply, not
# Dask .apply(), and you must define axis = 1
ddf.map_partitions(
    lambda partition: partition.apply(
        lambda row: rowwise_operation(row), axis=1), meta=(
            'ddf', object))
```

Dask 比其他可扩展库更有趣的一个方面是其并行行为的灵活性。在前面的示例中，我们定义了一个逐行工作的函数，然后将该函数交给一个分区级逻辑，该逻辑将由每个分区在整个 `DataFrame` 上运行。我们可以将其作为模板来定义更细粒度的批处理函数（参见示例 11-18）。请记住，你在逐行函数中定义的行为应该没有副作用，也就是说，你应该避免修改函数的输入，这是 Dask 分布式延迟计算的一般最佳实践。此外，正如前面示例中的注释所说，如果你在分区级 lambda 中使用 `.apply`，这会调用 pandas 的 `.apply()`。在 Pandas 中，`.apply()` 默认使用 `axis = 0`，所以如果你想逐行处理，应该记得指定 `axis = 1`。

##### 示例 11-18. 使用 Dask DataFrame 进行分布式推理

```
def handle_batch(batch, conn, nlp_model):
    # run_inference_here.
    conn.commit()

def handle_partition(df):
    worker = get_worker()
    conn = connect_to_db()
    try:
        nlp_model = worker.roberta_model
    except BaseException:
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
results = ddf.map_partitions_handle_partition)
results.compute()
```

## 结论

在本章中，你学习了如何使用 Dask 的构建模块来编写数据科学和机器学习工作流，将核心 Dask 库与你可能熟悉的其他机器学习库相结合，以完成所需任务。你还学习了如何使用 Dask 来扩展计算密集型和内存密集型的机器学习工作负载。

Dask-ML 提供了一个功能上几乎等同于 scikit-learn 的库，通常调用 scikit-learn，并额外具备 Dask 带来的任务并行和数据并行意识。Dask-ML 正在由社区积极开发，并将不断演进以添加更多用例和示例。请查看 Dask 文档以获取最新更新。

此外，你还学习了通过使用 `joblib` 对计算密集型工作负载进行并行化，以及对数据密集型工作负载进行批处理操作，从而使用 scikit-learn 库中的模型进行机器学习训练的并行化方法，这样你就可以自己编写任何自定义实现。

最后，你了解了 Dask-SQL 及其 SQL ML 语句的用例，它们在模型创建、超参数调优和推理方面提供了高级抽象。

由于机器学习可能非常耗费计算和内存资源，因此在正确配置的集群上部署机器学习工作并密切监控进度和输出非常重要。我们将在下一章中介绍部署、性能分析和故障排除。

^(1) 对于那些认为编写数据工程代码很"有趣"的人来说。

^(2) 这对于非批量推理尤为重要，因为能够使用相同的代码会带来很大好处。

^(3) 出于性能原因——在撰写本文时，Dask 的 `OneHotEncoder` 调用了 pandas 的 `get_dummies` 方法，其实现比 scikit-learn 的 `OneHotEncoder` 更慢。另一方面，`Categorizer` 使用 Dask `DataFrame` 聚合方法来高效扫描类别。


 
 ^(4) Dask-ML 中的大多数线性模型都使用为 Dask 实现的广义线性模型（Generalized Linear Model）库作为基础实现。我们已经验证了代码的数学正确性，但该库的作者尚未认可将其 GLM 库用于生产环境。

^(5) Dask-ML 版本 2023.3.24；部分使用的广义线性模型依赖于 dask-glm 0.1.0。

^(6) 由于这是一个简单的 reduce 操作，我们不需要保留之前步骤的块划分。

^(7) Dask-ML 的官方文档提供了更多关于自适应和近似交叉验证方法及其实现和使用案例的信息。

^(8) 他们在文档中指出，如果使用此方法，应引用以下论文：S. Sievert、T. Augspurger 和 M. Rocklin，"Better and Faster Hyperparameter Optimization with Dask," *Proceedings of the 18th Python in Science Conference* (2019)，*[*https://doi.org/10.25080/Majora-7ddc1dd1-011*](https://doi.org/10.25080/Majora-7ddc1dd1-011)*。

# 第 12 章 Dask 生产化：笔记本、部署、调优和监控

我们将大多数我们认为对你从笔记本电脑迁移到生产环境至关重要的内容都汇集到了本章。笔记本和部署是相辅相成的，因为 Dask 的笔记本界面大大简化了其分布式部署的许多方面。虽然你不需要使用笔记本来访问 Dask，而且在很多情况下[笔记本存在严重的局限性](https://oreil.ly/oi09S)，但对于交互式用例来说，往往很难找到更好的替代方案。交互式/探索性工作往往会变成永久性的关键任务工作流，我们将介绍将探索性工作转化为生产部署所需的步骤。

你可以通过多种方式部署 Dask，从在其他分布式计算引擎（如 Ray）之上运行，到在 YARN 或原始机器集群上部署。一旦部署好 Dask 作业，你可能需要对其进行调优，以免将公司的整个 AWS 预算都花在一个作业上。最后，在你能够离开一个作业之前，你需要设置监控——这样你才能知道它什么时候出了问题。

> **注意**
>
> 如果你只是来了解如何在笔记本中使用 Dask，可以直接跳到该部分。如果你想了解更多关于部署 Dask 的内容，恭喜你并慰问你，因为你已经超出了单台计算机能够处理的规模。

在本章中，我们将介绍 Dask 的部分（但不是全部）部署选项及其权衡。你将学习如何将笔记本集成到最常见的部署环境中。你将看到如何使用这些笔记本来跟踪 Dask 任务的进度，以及在远程运行时访问 Dask UI。最后，我们将介绍一些部署计划任务的选项，这样你就可以去度假了，而不需要每天找人帮你按运行按钮。

> **注意**
>
> 本章涵盖 Dask 的分布式部署，但如果你的 Dask 程序在本地模式下运行良好，不要为了部署而部署集群。^(1)

## 部署选项中需要考虑的因素

在选择如何部署 Dask 时，有许多不同的因素需要考虑，但通常最大的因素是你的组织已经在使用什么工具。大多数部署选项对应不同类型的集群管理器（Cluster Manager，CM）。集群管理器管理计算机集群，并在用户和作业之间提供某种隔离。隔离可能非常重要——例如，如果一个用户吃光了所有糖果（或 CPU），那么另一个用户就没有糖果了。大多数集群管理器提供 CPU 和内存隔离，有些还隔离其他资源（如磁盘和 GPU）。大多数云（AWS、GCP 等）都提供 Kubernetes 和 YARN 集群管理器，可以动态地向上和向下扩展节点数量。Dask 不需要集群管理器也能运行，但如果没有集群管理器，自动扩展和其他重要功能将不可用。

在选择部署机制时，无论是否使用集群管理器，一些重要的考虑因素包括：能否向上和向下扩展、多租户、依赖管理，以及该部署方法是否支持异构工作节点。

能够向上和向下扩展（或*动态扩展*）在很多情况下都很重要，因为计算机是要花钱的。异构或混合工作节点类型对于利用加速器（如 GPU）的工作负载很重要，这样非加速工作可以调度到成本较低的节点上。对异构工作节点的支持与动态扩展配合得很好，因为工作节点可以被替换。

多租户可以减少无法动态扩展的系统的计算资源浪费。

依赖管理允许你在运行时或提前控制工作节点上的软件。这在 Dask 中至关重要；如果工作节点和客户端的库不一致，你的代码可能无法运行。此外，有些库在运行时安装可能很慢，因此能够预安装或共享环境对某些用例（尤其是深度学习）是有益的。

表 12-1 比较了 Dask 的一些部署选项。

表 12-1. 部署选项比较

| 部署方法 | 动态扩展 | 推荐用例^(a) | 依赖管理 | 内部部署笔记本^(b) | 混合工作节点类型 |
| --- | --- | --- | --- | --- | --- |
| localhost | 否 | 测试、单人开发、仅 GPU 加速 | 是（运行时或预安装） | 是 | 否 |
| ssh | 否 | 单人实验室、测试，但通常不推荐（改用 k8s） | 仅运行时 | 是 | 是（手动） |
| Slurm + GW | 是 | 现有高性能计算/Slurm 环境 | 是（运行时或预安装） | 单独项目 | 因情况而异 |
| Dask "Cloud" | 是 | 不推荐；使用云提供商的 Dask + K8s 或 YARN | 仅运行时 | 中等工作量^(c) | 否 |
| Dask + K8s | 是 | 云环境、现有 K8s 部署 | 运行时或预安装（但工作量更大） | 单独项目，中等工作量 | 是 |
| Dask + YARN | 是 | 现有大数据部署 | 运行时或预安装（但工作量更大） | 自 2019 年以来未更新的单独项目 | 是 |
| Dask + Ray + [CM] | 取决于 CM | 现有 Ray 部署、多工具（TF 等）或 actor 系统 | 取决于 CM（至少运行时） | 取决于 CM | 是 |
| Coiled | 是 | 新的云部署 | 是，包括神奇的"自动同步" | 否 | 是 |

^(a) 这主要基于我们的经验，可能偏向于大型公司和学术环境。请自行判断。

^(b) 有一些[变通方法](https://oreil.ly/TqhBb)。

^(c) 一些大型商品云提供商比其他提供商更容易使用。Mika 的个人经验将 Google Cloud 评为最容易，Amazon 为中等，Azure 为最难使用。Google Cloud 有一个关于将 Dask 与 RAPIDS NVIDIA 架构配合使用的良好工作指南，以及文档完善的工作流。Amazon Web Services 同样有在多个 Amazon Elastic Compute Cloud (EC2) 实例上运行 Dask 工作节点的良好文档，以及关于挂载 S3 存储桶的指南。Azure 需要一些工作才能使工作节点配置良好，主要是由于其环境和用户配置工作流与 AWS 或 GCP 略有不同。

## 在 Kubernetes 部署上构建 Dask

在 Kubernetes 上部署 Dask 主要有两种方式：^(2) `KubeCluster` 和 `HelmCluster`。Helm 是 Kubernetes 上管理部署的流行工具，部署在 Helm chart 中指定。由于 Helm 是 Kubernetes 上管理部署的较新推荐方式，我们将在这里介绍这一种。


 
[Helm 文档](https://oreil.ly/EBzBm)提供了安装 Helm 的多种方式的绝佳起点，但对于赶时间的用户，`curl https://raw.githubuser​con⁠tent.com/helm/helm/main/scripts/get-helm-3 | bash` 就能帮你搞定。^(3)

> **注意**
>
> Kubernetes 上的 Dask Helm chart 部署的是所谓的*operator*（运算符）。目前，安装 operator 需要具备安装自定义资源定义（CRD）的能力，并且可能需要管理员权限。如果你无法获得权限（或找到有权限的人），你仍然可以使用["vanilla"或"classic"部署模式](https://oreil.ly/-MLRk)。

由于 GPU 资源成本高昂，通常希望只分配所需数量的 GPU。一些集群管理器接口，包括 Dask 的 Kubernetes 插件，允许你配置多种类型的工作人员，以便 Dask 仅在需要时才分配 GPU 工作人员。在我们的 Kubernetes 集群上，我们如示例 12-1 所示部署 Dask operator。

##### 示例 12-1. 使用 Helm 部署 Dask operator

```
# 添加仓库
helm repo add dask https://helm.dask.org
helm repo update
# 安装 operator；你将使用它来创建集群
helm install --create-namespace -n \
     dask-operator --generate-name dask/dask-kubernetes-operator
```

现在你可以通过创建 YAML 文件（可能不是你的最爱）或使用 `KubeCluster` API 来使用 Dask operator，如示例 12-2 所示，我们创建一个集群，然后添加额外的工作人员类型，允许 Dask 创建两种不同类型的工作人员。^(4)

##### 示例 12-2. 使用 Dask operator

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
# 现在你可以根据需要扩展或缩减这些工作人员组
cluster.scale("gpu", 5, worker_group="gpu")
# 炫酷的机器学习逻辑
cluster.scale("gpu", , worker_group="gpu")
# 或者只是自动扩展
cluster.adapt(minimum=1, maximum=10)
```

2020 年，Dask 添加了 [DaskHub Helm chart](https://oreil.ly/otOQX)，它将 JupyterHub 的部署与 Dask Gateway 结合在一起。

## Dask on Ray

部署 Dask on Ray 与其他所有选项略有不同，因为它不仅改变了 Dask 工作人员和任务的调度方式，还改变了[Dask 对象的存储方式](https://oreil.ly/PIwuX)。这可以减少需要注册存储的同一对象的副本数量，让你更高效地使用集群内存。

如果你已有可用的 Ray 部署，启用 Dask 可以非常简单，如示例 12-3 所示。

##### 示例 12-3. 在 Ray 上运行 Dask

```
import dask

enable_dask_on_ray()
ddf_students = ray.data.dataset.Dataset.to_dask(ray_dataset)
ddf_students.head()

disable_dask_on_ray()
```

然而，如果你没有现有的 Ray 集群，你仍然需要在某处部署 Ray，并考虑与 Dask 相同的因素。部署 Ray 超出了本书的范围。Ray 的[生产指南](https://oreil.ly/PNb0_)详细介绍了如何在 Ray 上部署，*Scaling Python with Ray* 一书也有相关内容。

## Dask on YARN

YARN 是来自大数据领域的流行集群管理器，有开源版本以及商业本地部署（例如 Cloudera）和云部署（例如 Elastic Map Reduce）版本。在 YARN 集群上运行 Dask 有两种方式：一种是使用 Dask-Yarn，另一种是使用 Dask-Gateway。虽然这两种方法相似，但 Dask-Gateway 可能稍微复杂一些，因为它添加了一个集中管理的服务器来管理 Dask 集群，但它具有更细粒度的安全和行政控制。

根据集群的不同，你的工作人员可能比其他类型更短暂，并且它们重新启动时 IP 地址可能不是静态的。你应该确保为自己的集群设置 put in place 工作人员/调度器服务发现方法。这可以简单到只是一个它们读取的共享文件，或者一个更具弹性的代理。如果没有提供额外的参数，Dask 工作人员将使用 `DASK_SCHEDULER_ADDRESS` 环境变量来连接。

示例 12-4 在示例 9-1 的基础上扩展了自定义 conda 环境和日志框架。

##### 示例 12-4. 使用自定义 conda 环境在 YARN 上部署 Dask

```
from dask_yarn import YarnCluster
from dask.distributed import Client
import logging
import os
import sys
import time

logger = logging.getLogger(__name__)

WORKER_ENV = {
    "HADOOP_CONF_DIR": "/data/app/spark-yarn/hadoop-conf",
    "JAVA_HOME": "/usr/lib/jvm/java"}

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s")

logger.info("Initializing YarnCluster")
cluster_start_time = time.time()

# 假设你期望的工作人员 conda 环境位于
# /home/mkimmins/anaconda/bin/python
# venv 和 python 可执行文件使用类似的语法
cluster = YarnCluster(
    environment='conda:///home/mkimmins/anaconda/bin/python',
    worker_vcores=2,
    worker_memory="4GiB")

logger.info(
    "Initializing YarnCluster: done in %.4f",
    time.time() -
    cluster_start_time)

logger.info("Initializing Client")
client = Client(cluster)
logger.info(
    "Initializing Client: done in %.4f",
    time.time() -
    client_start_time)

# 重要且常见的配置错误是节点上的版本不匹配
versions = dask_client.get_versions(check=True)
```

或者，你可以使用 Dask-Yarn 提供的 CLI 接口来运行集群。你首先需要在选择的 shell 脚本中部署 YARN；然后 shell 脚本调用你想要运行的 Python 文件。在 Python 文件中，你引用已部署的 YARN 集群，如示例 12-5 所示。这可能是链接你的作业以及检查和拉取日志的更简单方式。请注意，CLI 仅在高于 2.7.6 的 Python 版本中受支持。

##### 示例 12-5. 使用 CLI 接口在 YARN 上部署 Dask

```
get_ipython().system('dask-yarn submit')

'''
--environment home/username/anaconda/bin/python --worker-count 20 \
--worker-vcores 2 --worker-memory 4GiB your_python_script.py
'''

# 由于我们已经部署并运行了 YARN 集群，
# 我们将 YarnCluster(...) 替换为 from_current() 来引用它
cluster = YarnCluster.from_current()

# 这将为你提供 YARN 应用程序 ID
# application_1516806604516_0019
# 检查状态、终止、查看应用程序日志
get_ipython().system('dask-yarn status application_1516806604516_0019')
get_ipython().system('dask-yarn kill application_1516806604516_0019')
get_ipython().system('yarn logs -applicationId application_1516806604516_0019')
```

## Dask on 高性能计算

Dask 已经获得了大量的学术和科学用户群。这部分得益于你可以将现有的高性能计算（HPC）集群与 Dask 结合使用，从而实现随时可用的可扩展科学计算，而无需重写所有代码。^(5)


 
你可以将 HPC 账户转换为一个高性能的 Dask 环境，并从本地机器上的 Jupyter 连接到该环境。Dask 使用其 `Dask-jobqueue` 库来支持多种 HPC 集群类型，包括 HTCondor、LSF、Moab、OAR、PBS、SGE、TORQUE、DRMAA 和 Slurm。\@w{0.2cm}另一个独立的库 `Dask-MPI` 则支持 MPI 集群。在示例 9-2 中，我们展示了如何在 Slurm 上使用 Dask 的示例，在接下来的章节中，我们将在该示例的基础上进一步展开。

## 在远程集群中设置 Dask

在集群上使用 Dask 的第一步是在集群中设置你自己的 Python 和 `iPython` 环境。具体做法会因集群管理员偏好而异。通常，用户经常使用 [virtualenv](https://oreil.ly/mLAOj) 或 [miniconda](https://oreil.ly/zXsTP) 在用户级别安装相关库。`Miniconda` 不仅能让你更方便地使用自己的库，还能使用你自己的 Python 版本。完成设置后，通过运行 `which python` 或安装并导入系统 Python 中不可用的库，确保你的 `python` 命令指向用户空间中的 Python 二进制文件。

`Dask-jobqueue` 库将你的 Dask 设置和配置转换为提交给 HPC 集群的作业脚本。以下示例启动了带有 Slurm 工作节点的集群，其他 HPC API 的语义与此类似。`Dask-MPI` 使用略有不同的模式，因此请务必参考其文档了解详情。`job_directives_skip` 是一个可选参数，用于在自动生成的作业脚本插入了你的特定集群无法识别的命令时忽略错误。`job_script_prologue` 也是一个可选参数，用于指定在每个工作节点启动时运行的 shell 命令。这是确保正确设置 Python 环境或运行集群特定设置脚本的好地方。

> **提示**
>
> 确保 HPC 集群中工作节点的内存和核心数规格与 `resource_spec` 参数正确匹配，这些参数会传递给你的 HPC 系统本身以请求工作节点。前者供 Dask 调度器设置其内部参数；后者供你在 HPC 内请求资源。

HPC 系统通常会在标准以太网之上利用高性能网络接口，这已成为加速数据传输的关键方式。你可以传递一个可选的 interface 参数，如示例 12-6 所示，以指示 Dask 使用更高带宽的网络。如果你不确定有哪些接口可用，请在终端中输入 `ifconfig`，它会显示 infiniband，通常是 `ib0`，作为可用的网络接口之一。

最后，核心数和内存描述是每工作节点的资源，`n_workers` 指定了你最初想要排队多少作业。你可以在之后扩展并添加更多工作节点，正如我们在示例 12-6 中使用 `cluster.scale()` 命令所做的那样。

> **提示**
>
> 某些 HPC 系统在表示基于 1,024 的单位时使用 GB。`Dask-jobqueue` 坚持使用正确的 GiB 表示法。1 GB 是 1,000³ 字节，而 1 GiB 是 1,024³ 字节。学术环境通常使用二进制计量单位，而商业环境通常选择国际单位制，因此存在差异。

在新的环境中运行 Dask 之前，你应该检查 `Dask-jobqueue` 自动生成的作业脚本中是否有不支持的命令。虽然 Dask 的 jobqueue 库试图与许多 HPC 系统兼容，但它可能无法涵盖你所在机构设置的所有特殊之处。如果你熟悉集群的功能，可以通过调用 `print(cluster.job_script())` 来发现不支持的命令。你也可以先用有限数量的工作节点运行一个小型版本的作业，看看它们在哪里失败。如果发现脚本有任何问题，你应该使用 `job_directives_skip` 参数跳过不支持的组件，如示例 12-6 中所述。

### 示例 12-6. 手动在 HPC 集群上部署 Dask

```python
from dask_jobqueue import SLURMCluster
from dask.distributed import Client

def create_slurm_clusters(cores, processes, workers, memory="16GB",
                          queue='regular', account="account", username="user"):
    cluster = SLURMCluster(
        #ensure walltime request is reasonable within your specific cluster
        walltime="04:00:00",
        queue=queue,
        account=account,
        cores=cores,
        processes=processes,
        memory=memory,
        worker_extra_args=["--resources GPU=1"],
        job_extra=['--gres=gpu:1'],
        job_directives_skip=['--mem', 'another-string'],
        job_script_prologue=[
            '/your_path/pre_run_script.sh',
            'source venv/bin/activate'],
        interface='ib0',
        log_directory='dask_slurm_logs',
        python=f'srun -n 1 -c {processes} python',
        local_directory=f'/dev/{username}',
        death_timeout=300
    )
    cluster.start_workers(workers)
    return cluster

cluster = create Distributed Computing with Python, 2nd Edition
cluster.scale(10)
client = Client(cluster)
```

在示例 12-7 中，我们将前面介绍的许多概念整合在一起。这里我们使用 `Dask delayed` 在一些异步任务上运行延迟执行，该任务部署在 Slurm 集群上。该示例还结合了我们提到的几种日志策略，例如展示底层部署的 HPC 作业脚本，以及为用户提供进度条以便在笔记本或他们选择的 CLI 中跟踪。

### 示例 12-7. 使用 jobqueue 通过 Slurm 部署 Dask，并使用 Dask futures

```python
import time
from dask import delayed
from dask.distributed import Client, LocalCluster
# Note we introduce progress bar for future execution in a distributed
# context here
from dask.distributed import progress
from dask_jobqueue import SLURMCluster
import numpy as np
import logging

logger = logging.getLogger(__name__)
logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s")

def visit_url(i):
    return "Some fancy operation happened. Trust me."

@delayed
def crawl(url, depth=0, maxdepth=1, maxlinks=4):
    # some complicated and async job
    # refer to Chapter 2 for full implementation of crawl
    time.sleep(1)
    some_output = visit_url(url)
    return some_output

def main_event(client):
    njobs = 100
    outputs = []
    for i in range(njobs):
        # assume we have a queue of work to do
        url = work_queue.deque()
        output = crawl(url)
        outputs.append(output)

    results = client.persist(outputs)
    logger.info(f"Running main loop...")
    progress(results)

def cli():
    cluster = create_slurm_clusters(cores=10, processes=10, workers=2)
    logger.info(f"Submitting SLURM job with jobscript: {cluster.job_script()}")
    client = Client(cluster)
    main_event(client)

if __name__ == "__main__":
    logger.info("Initializing SLURM Cluster")
    cli()
```

> **提示**
>
> 始终确保你的 walltime 请求不会违反 HPC 资源管理器的规定。例如，Slurm 有一个回填调度器，它会应用自己的逻辑，如果你请求的 walltime 太长，你的计算资源请求可能会卡在队列中，无法及时启动。在这种情况下，Dask 客户端可能会以一个非描述性的错误信息报错，例如"Failed to start worker process. Restarting."。在撰写本文时，如果没有用户端的一些日志代码，没有太多方法可以呈现具体的部署问题。


 
在更高级的用法中，你可以通过更新 Dask-jobqueue 的 YAML 文件来控制集群配置，该文件在首次运行时生成并存储在 `~/.config/dask/jobqueue.yaml`。jobqueue 配置文件中包含许多不同类型集群的默认配置（已注释掉）。要开始编辑文件，请取消注释你正在使用的集群类型（例如 Slurm），然后你可以更改值以满足你的特定需求。jobqueue 配置文件允许你配置通过 Python 构造函数无法使用的其他参数。

如果 Dask 开始耗尽内存，默认情况下它会开始将数据写入磁盘（称为 spill-to-disk）。这通常很好，因为我们往往拥有比内存更多的磁盘空间，虽然速度较慢，但也不会慢太多。然而，在 HPC 环境中，Dask 可能写入的默认位置可能是网络存储驱动器，其速度将与通过网络传输数据一样慢。你应该确保 Dask 写入本地存储。你可以向集群管理员询问本地暂存目录，或使用 `df -h` 查看不同存储设备的映射位置。如果你没有可用的本地存储，或者本地存储太小，你也可以关闭 spill-to-disk。在集群上禁用和更改 spill-to-disk 的位置都可以在 `~/.config/dask/distributed.yaml` 文件中配置（同样在首次运行时创建）。

#### 提示

`自适应扩展`（Adaptive scaling）是在应用程序运行时动态增减作业规模的好方法，尤其是在 HPC 系统等繁忙的共享机器上。然而，每个 HPC 系统都是独特的，有时 Dask-jobqueue 处理自适应扩展的方式会产生问题。我们在 Slurm 上使用 jobqueue 运行 Dask 自适应扩展时曾遇到过这样的问题，但经过一番努力后能够正确配置它。

Dask 还使用文件进行锁定，这在 HPC 集群常见的共享网络驱动器上使用时可能会导致问题。如果有多个工作人员同时工作，它会使用锁定机制来协调自身，该机制会阻止另一个进程访问此文件。HPC 上的一些问题可能源于不完整的锁定事务，或由于管理限制而无法在磁盘上写入文件。可以切换工作线程配置来禁用此行为。

#### 提示

集群参数（如内存分配以及作业、工作线程、进程和每个任务的 CPU 数量）对用户输入非常敏感，一开始可能难以理解。例如，如果你启动一个具有多个进程的 HPC 集群，每个进程将占用总分配内存的一部分。十个进程使用 30 GB 内存意味着每个进程获得 3 GB 内存。如果你的工作流在峰值时超过进程内存的 95%（在我们的例子中为 2.85 GB），你的进程将被暂停，甚至因内存溢出风险而提前终止，可能导致任务失败。有关内存管理的更多信息，请参阅"工作线程内存管理"。

对于 HPC 用户，你启动的大多数进程都将有有限的 walltime，即作业允许停留的时间。你可以错开工作线程的创建方式，使你始终至少有一个工作线程在运行，从而创建一个无限的工作线程循环。或者，你也可以错开工作线程的创建和结束时间，以避免所有工作线程同时结束。示例 12-8 展示了如何操作。

##### 示例 12-8. 通过自适应扩展进行 Dask 工作线程管理

```
from dask_jobqueue import SLURMCluster
from dask import delayed
from dask.distributed import Client

# 我们给集群生成 4 小时的 walltime
# 每个 Dask 工作线程被告知他们比这少 5 分钟，以便 Dask 管理
# 我们告诉工作线程在 5 分钟的随机间隔内错开启动和关闭
# 一些工作线程会死亡，但其他工作线程会错开保持活跃，避免
# 作业丢失

cluster = SLURMCluster(
    walltime="04:00:00",
    cores=24,
    processes=6
    memory="8gb",
    # 直接传递给工作线程的参数
    worker_extra_args=["--lifetime", "235m", "--lifetime-stagger", "5m"],
    # 你想要运行批处理提交脚本的解释器路径
    shebang='#!/usr/bin/env zsh',
    # 如果你有单独的运行时，指向所需 python 的路径
    python='~/miniconda/bin/python'
)

client = Client(cluster)
```

#### 提示

不同的工作线程可以有不同的启动时间，以及包含不同数量的数据，这会影响故障恢复的成本。

虽然 Dask 有很好的工具来监控自己的行为，但有时 Dask 与你的 HPC 集群（或其他集群）之间的集成可能会中断。如果你怀疑 jobqueue 没有为你的特定集群发送正确的工作线程命令，你可以直接检查 `~/.config/dask/jobqueue.yaml` 文件，或在运行时动态检查，或在 Jupyter notebook 中运行 `config.get('jobqueue.yaml')`。

## 将本地机器连接到 HPC 集群

远程运行 Dask 的一部分是能够连接到服务器来运行你的任务。如果你想将客户端连接到远程集群、远程运行 Jupyter，或者只是访问集群上的 UI，你需要能够连接到远程机器上的某些端口。

## 警告

另一个选项是让 Dask 绑定到公共 IP 地址，但如果没有仔细的防火墙规则，这意味着任何人都可以访问你的 Dask 集群，这可能不是你的本意。

在 HPC 环境中，你通常已经使用 SSH 连接，因此使用 SSH 端口转发通常是最简单的连接方式。SSH 端口转发允许你将另一台计算机上的端口映射到你本地计算机上的端口。^(6) 默认的 Dask 监控端口是 8787，但如果该端口繁忙（或者你配置了不同的端口），Dask 可能会绑定到其他端口。Dask 服务器在启动时会打印出它绑定到哪些端口。要将远程机器上的 8787 端口转发到相同的本地端口，你可以运行 `ssh -L localhost:8787:my-awesome-hpc-node.hpc.fake:8787`。你可以使用相同的技术（但使用不同的端口号）来远程使用 JupyterLab，或将 Dask 客户端连接到远程调度器。

#### 提示

如果你想让进程远程持续运行（如 JupyterLab），`screen` 命令是一个很好的方式，可以让进程超越单个会话持续运行。

随着笔记本的极大普及，一些 HPC 集群有特殊的工具，使启动 Jupyter 笔记本变得更加容易。我们建议查看集群管理员的文档，了解如何启动 Jupyter 笔记本，因为如果你操作不当，可能会意外创建安全问题。

## Dask JupyterLab 扩展和魔法命令

你可以在 Jupyter 中像运行任何其他库一样运行 Dask，但 Dask 的 JupyterLab 扩展使你更容易在 Dask 作业运行时了解其状态。

## 安装 JupyterLab 扩展

Dask 的 lab 扩展需要 `nodejs`，可以使用 `conda install -c conda-forge nodejs` 安装。如果你不使用 conda，也可以在 Apple 上使用 `brew install node` 或在 Ubuntu 上使用 `sudo apt install nodejs` 安装。

Dask 的 lab 扩展包以 `dask-labextension` 的形式提供。

安装 lab 扩展后，它会显示在左侧的 Dask 标志处，如图 12-1 所示。

![spwd 1201](img/spwd_1201.png)

###### 图 12-1. JupyterLab 上成功部署的 Dask 实例（[数字彩色版本](https://oreil.ly/TlOSc)）

## 启动集群

从那里你可以启动你的集群。默认情况下，扩展会启动本地集群，但你可以通过编辑 `~/.config/dask` 将其配置为使用不同的部署选项，包括 Kubernetes。

## UI


 
如果你正在使用 Dask 的 JupyterLab 扩展（参见图 12-2），它提供了指向集群 UI 的链接，以及将各个组件拖入 Jupyter 界面的能力。

![spwd 1202](img/spwd_1202.png)

###### 图 12-2. 使用 JupyterLab 扩展在 JupyterHub 内部的 Dask Web UI（[数字彩色版本](https://oreil.ly/5UOHI)）

JupyterLab 扩展链接到 Dask Web UI，你也可以通过集群的 `repr` 获取链接。如果集群链接无法工作或无法访问，你可以尝试安装 `jupyter-server-proxy` 扩展，这样你就可以使用 notebook 主机作为[跳板主机](https://oreil.ly/0eIhP)。

## 监控进度

Dask 作业往往需要很长时间才能运行；否则我们也不会费心去并行化它们。你可以使用 `dask.distributed` 中的 `progress` 函数，在 notebook 内部跟踪你的 futures 的进度（参见图 12-3）。

![spwd 1203](img/spwd_1203.png)

###### 图 12-3. JupyterHub 中的实时 Dask 进度监控（[数字彩色版本](https://oreil.ly/amaBq)）

## 理解 Dask 性能

调优 Dask 程序需要理解多个组件的交集。你需要理解代码的行为，以及它如何与给定的数据和机器交互。你可以使用 Dask 指标来深入了解这些，但尤其是如果你不是自己创建的代码，查看程序本身也很重要。

## 分布式计算中的指标

分布式计算需要不断做出决策，权衡将工作负载分布出去与在本地运行工作的成本和收益。大多数低层次的决策都委托给了 Dask 的内部机制。用户仍然应该监控运行时特征，并在需要时对代码和配置进行修改。

Dask 自动跟踪相关的计算和运行时指标。你可以利用这些来帮助你决定如何存储数据，以及告知你应该把优化时间花在哪里。

当然，计算的成本不仅仅是计算时间。用户还应该考虑通过网络传输数据所花费的时间、工作节点内的内存占用、GPU/CPU 利用率以及磁盘 I/O 成本。这些反过来让你理解更高层次的数据移动和计算流洞察，例如工作节点中有多少内存被用于存储尚未传递给下一个计算的先前计算结果，或者哪个特定函数占用了最多的时间。监控这些可以帮助调优集群和代码，但也可以帮助识别你可以改变的涌现计算模式或逻辑瓶颈。

Dask 的仪表板提供了大量统计数据和图表来回答这些问题。仪表板是一个在运行时与你的 Dask 集群绑定的网页。你可以通过本地机器或运行它的远程机器访问它，方法我们在本章前面讨论过。在这里，我们将介绍几种从性能指标中获取洞察并相应地调优 Dask 以获得更好结果的方法。

## Dask 仪表板

Dask 的仪表板包含许多不同的页面，每个页面都可以帮助理解程序的不同部分。

### 任务流

任务流仪表板提供了每个工作节点及其行为的高级视图。调用的确切方法用颜色编码，你可以通过缩放来检查它们。每一行代表一个工作节点。自定义颜色的条形表示用户引发的任务，还有四种预设颜色来表示常见的工作节点任务：工作节点之间的数据传输、磁盘读写、序列化和反序列化时间，以及失败的任务。图 12-4 显示了一个分布在 10 个工作节点上的计算工作负载，并且平衡良好，没有工作节点延迟完成，计算时间均匀分布，网络 IO 开销最小。

![spwd 1204](img/spwd_1204.png)

###### 图 12-4. 工作节点平衡良好的任务流（[数字彩色版本](https://oreil.ly/VbpGF)）

另一方面，图 12-5 显示了计算不均匀的情况。你可以看到计算之间有很多空白，意味着工作节点被阻塞，在那段时间内实际上没有进行计算。此外，你看到有些工作节点较早开始，有些较晚完成，暗示工作分配存在一些问题。这可能是由于代码的固有关联性或者调优不佳。更改 `DataFrame` 或数组的块大小可能会减少这些碎片化。你确实看到当每个工作节点上的作业开始时，它们承担的工作量大致相同，意味着工作本身仍然相当平衡，分配工作负载给你带来了良好的回报。这是一个相当做作的说明性示例，所以这个任务只花了几秒钟，但同样的想法也适用于更长、更繁重的工作负载。

![spwd 1205](img/spwd_1205.png)

###### 图 12-5. 小块数据过多的任务流（[数字彩色版本](https://oreil.ly/oI2ab)）

### 内存

你可以监控内存使用情况，有时称为*内存压力*，^(7)，在"字节存储"部分（参见图 12-6）。这些默认用颜色编码来表示内存压力在限制内、接近限制和溢出到磁盘。即使内存使用在限制内，当它超过 60% 到 70% 时，你很可能会遇到性能下降。由于内存使用在上升，Python 和 Dask 的内部将在后台运行更昂贵的垃圾回收和内存优化任务，以防止其继续上升。

![spwd 1206](img/spwd_1206.png)

###### 图 12-6. 监控 UI 中的工作节点内存使用情况（[数字彩色版本](https://oreil.ly/9GfNp)）

### 任务进度

你可以在图 12-7 的进度条中看到任务完成情况的聚合视图。执行顺序是从上到下，尽管这并不总是意味着完全顺序执行。条形图的颜色对于调优特别信息丰富。图 12-7 中最右侧 `sum()` 和 `random_sample()` 的纯灰色表示已准备好运行的任务，依赖数据已准备好但尚未分配给工作节点。粗体的非灰色表示任务已完成，结果数据正在等待下一序列任务来获取。较淡的非灰色色块表示任务已完成，结果数据已移交并从内存中清除。你的目标是保持纯色色块在可管理的大小内，以确保你充分利用大部分分配的内存。

![spwd 1207 Figures/spwd_1207.png)

###### 图 12-7. 按任务监控的进度，对所有工作节点求和（[数字彩色版本](https://oreil.ly/v8XoP)）

### 任务图


 
类似的信息也可以在任务图（Task Graph）上找到（参见图 12-8），从单个任务的视角展示。你可能熟悉这类类似 MapReduce 的有向无环图。计算顺序从左到右显示，你的任务起源于许多并行工作负载，分布在各个工作节点之间，最终产生一个分布在这 10 个工作节点上的结果。这张图也是任务依赖关系的精确底层描述。颜色编码还突出了每个工作和数据当前处于计算生命周期的哪个阶段。通过查看此图，你可以了解哪些任务是瓶颈，从而找到潜在优化代码的切入点。

![spwd data-uuid="d9a5c6d6f0a94c4f8b0c2d4e6f8a0b2c" data-file="spwd_1208.png"](img/spwd_1208.png)

###### 图 12-8. 显示每个任务及其前后任务颜色编码状态的任务图（[数字彩色版](https://oreil.ly/RSBiv)）

"Workers" 标签页允许你查看实时 CPU、内存和磁盘 IO 等信息（参见图 12-9）。如果你怀疑工作节点内存或磁盘空间不足，监控此标签页会很有用。一些补救措施包括为工作节点分配更多内存，或选择不同的数据分块大小或方法。

图 12-10 展示了工作节点事件监控。Dask 的分布式调度器运行在一个称为事件循环（event loop）的循环中，它管理所有待调度的任务和工作节点，管理计算的执行、通信和状态。`event_loop_interval` 指标衡量的是每个工作节点该循环迭代之间的平均时间。时间越短，意味着调度器为该工作节点执行管理任务所需的时间越少。如果该值升高，可能意味着多种情况，包括网络配置不佳、资源争用或高通信开销。如果该值持续偏高，你可能需要检查计算资源是否充足，并考虑为每个工作节点分配更大资源，或将数据重新分块为更小的部分。

![spwd data-uuid="e1b6d7e8f2a84d5e9c1d3f5a7b9c2d4e" data-file="spwd_1209.png"](img/spwd_1209.png)

###### 图 12-9. 包含 10 个工作节点的 Dask 集群的工作节点监控（[数字彩色版](https://oreil.ly/QlDQE)）

![spwd data-uuid="f2c8e9f0a3b95e6f0d2e4f6a8c0d3e5f" data-file="spwd_1210.png"](img/spwd_1210.png)

###### 图 12-10. Dask 集群的工作节点事件监控（数字彩色版）

"System" 标签页允许你跟踪 CPU、内存、网络带宽和文件描述符。CPU 和内存很容易理解。HPC 用户如果其作业需要大量数据移动，会特别关注网络带宽。这里的文件描述符跟踪系统同时打开的输入和输出资源数量。这包括实际打开用于读写的文件，也包括机器之间通信的网络套接字。系统同时打开的描述符数量是有限制的，因此非常复杂的作业或打开大量连接、卡住且未关闭的泄漏工作负载可能会造成麻烦。类似于内存泄漏，随着时间的推移，这可能导致性能问题。

"Profile" 标签页允许你在聚合级别查看执行代码所花费的时间，精确到具体的函数调用。这有助于识别造成瓶颈的任务。图 12-11 展示了任务持续时间直方图，它提供了每个任务以及调用该任务所需的所有子程序的精细视图，以及它们的运行时间。这有助于快速识别始终比其他任务更长的任务。

![spwd data-uuid="a3d4f5e6b7c98f0a1e3f5a7c9e1f2a3b" data-file="spwd_1211.png"](img/spwd_1211.png)

###### 图 12-11. Dask 作业的任务持续时间直方图（[数字彩色版](https://oreil.ly/dIq2o)）

#### 提示

你可以在 Dask 客户端配置中使用 `distributed.client.scheduler-info-interval` 参数来更改日志记录间隔。

## 保存和共享 Dask 指标/性能日志

你可以通过仪表板实时监控 Dask，但一旦关闭集群，仪表板就会消失。你可以保存 HTML 页面，也可以将指标导出为 DataFrame，并编写自定义代码来获取指标（参见示例 12-9）。

##### 示例 12-9. 生成并保存 Dask 仪表板到文件

```python
from dask.distributed import performance_report

with performance_report(filename="computation_report.html"):
    gnarl = da.random.beta(
        1, 2, size=(
            10000, 10000, 10), chunks=(
            1000, 1000, 5))
    x = da.random.random((10000, 10000, 10), chunks=(1000, 1000, 5))
    y = (da.arccos(x) * gnarl).sum(axis=(1, 2))
    y.compute()
```

你可以使用示例 12-9 中的代码为任何计算块手动生成性能报告，而无需保存整个运行时报告。任何你传入 `performance_report("filename")` 的计算都会保存到该文件中。请注意，底层这需要安装 Bokeh。

对于更重量级的使用场景，你可以将 Dask 与 Prometheus 结合使用，这是流行的 Python 指标和告警工具。这需要你部署 Prometheus。然后通过 Prometheus，你可以连接其他工具，如用于可视化的 Grafana 或用于告警的 PagerDuty。

Dask 的分布式调度器在不使用 UI 本身的情况下，将指标信息作为任务流对象提供。你可以直接从 Dask 的任务流 UI 标签页访问这些信息，精确到你希望进行性能分析的代码行级别。示例 12-10 演示了如何使用任务流，然后从中提取一些统计数据到小型 pandas DataFrame 中，以便进一步分析和共享。

##### 示例 12-10. 使用任务流生成和计算 Dask 的运行时统计信息

```python
from dask.distributed Fluent import get_task_stream

with get_task_stream() as ts:
    gnarl = da.random.beta(1, 2, size=(100, 100, 10), chunks=(100, 100, 5))
    x = da.random.random((100, 100, 10), chunks=(100, 100, 5))
    y = (da.arccos(x) * gnarl).sum(axis=(1, 2))
    y.compute()
history = ts.data

#display the task stream data as dataframe
history_frame = pd.DataFrame(
    history,
    columns=[
        'worker',
        'status',
        'nbytes',
        'thread',
        'type',
        'typename',
        'metadata',
        'startstops',
        'key'])

#plot task stream
ts.figure
```

## 高级诊断

你可以使用 `dask.distributed.diagnostics` 类插入自定义指标。其中一个功能是 `MemorySampler` 上下文管理器。当你在 `ms.sample()` 中运行 Dask 代码时，它会记录集群上的详细内存使用情况。示例 12-11 虽然是人为构造的，但展示了如何在两种不同的集群配置下运行相同的计算，然后绘图比较两种不同的环境配置。

##### 示例 12-11. 为你的代码插入内存采样器

```python
from distributed.diagnostics import MemorySampler
from dask_kubernetes import KubeCluster
from distributed import Client

cluster = KubeCluster()
client = Client(cluster)

 MEMORY_Sampler = MemorySampler()

#some gnarly compute
gnarl = da.random.beta(1, 2, size=(100, 100, 10), chunks=(100, 100, 5))
x = da.random.random((100, 100, 10), chunks=(100, 100, 5))
y = (da.arccos(x) * gnarl).sum(axis=(1, 2))

with ms.sample("memory without adaptive clusters"):
    y.compute()

#enable adaptive scaling
cluster.adapt(minimum=0, maximum=100)

with ms.sample("memory with adaptive clusters"):
    y.compute()

#plot the differences
ms.plot(align=True, grid=True)
```

## 扩展和调试最佳实践


 [CONTENT]
在这里，我们讨论在分布式集群环境中运行代码时一些常见的问题和容易被忽视的注意事项。

## 手动扩缩容

如果你的集群管理器支持，你可以通过调用 `scale` 并指定所需的工作者数量来增减工作者数量。你也可以使用 `client.wait_for_workers(n_workers)` 命令让 Dask 调度器等待，直到分配了请求数量的工作者，然后再继续计算。这对于训练某些机器学习模型很有用。

## 自适应/自动扩缩容

我们在前面的章节中简要介绍了自适应扩缩容。你可以在 Dask 客户端上调用 `adapt()` 来启用自动/自适应扩缩容。调度器会分析计算任务，并调用 `scale` 命令来添加或移除工作者。Dask 的集群类型——`KubeCluster`、`PBSCluster`、`LocalClusters` 等——是处理实际请求和工作者扩缩容的集群类。如果你遇到自适应扩缩容的问题，请确保 Dask 正确地向集群管理器请求资源。当然，Dask 的自动扩缩容要正常工作，你必须能够在运行作业的集群内自行扩缩容资源分配，无论是 HPC、托管云等。我们已经在示例 12-11 中介绍了自适应扩缩容；请参考该示例获取代码片段。

## 持久化和删除昂贵的数据

某些中间结果可能在代码执行的更下游使用，但不是紧接其后。在这种情况下，Dask 可能会删除数据，没有意识到后续还会用到，最终导致你需要再进行一轮昂贵的计算。如果你识别出这种模式，可以使用 `.persist()` 命令。使用此命令时，你还应该使用 Python 内置的 `del` 命令，以确保数据在不再需要时被移除。

## Dask Nanny

Dask Nanny 是一个用于管理工作者进程的守护进程。它的作用是防止工作者超出资源限制，导致机器进入不可恢复的状态。它会持续监控工作者的 CPU 和内存使用情况，并触发内存清理和压缩。如果工作者进入不良状态，它会自动重启工作者并尝试恢复之前的状态。

如果某个包含计算昂贵且数据量大的分块的工作者因某种原因丢失 etting 丢失，可能会出现复杂情况。Nanny 会重启工作者并尝试重做导致该状态的工作。在此期间，其他工作者也会继续持有它们正在处理的数据，导致内存使用量激增。解决此问题的策略各不相同，从禁用 Nanny 到修改分块大小、工作者大小等。如果这种情况经常发生，你应该考虑持久化数据，或将数据写入磁盘。^(8)

如果你看到诸如"工作者超出 95% 内存预算。正在重启"之类的错误消息，很可能来自 Nanny。它是负责启动工作者、监控、终止和重启工作者的类。这个内存比例以及溢出位置可以在 `distributed.yaml` 配置文件中设置。HPC 用户如果系统本身有自己的内存管理策略，可以关闭 Nanny 的内存监控。如果系统也会重启被终止的作业，你可以使用 `--no-nanny` 选项关闭 Nanny。

## 工作者内存管理

默认情况下，当工作者内存使用约 60% 时，它会开始将部分数据写入磁盘。超过 80% 时，它会停止分配新数据。达到 95% 时，工作者会被抢先终止，以避免内存耗尽。这意味着在工作者内存使用超过 60% 后，性能会下降，通常最佳实践是保持较低的内存压力。

高级用户可以使用主动内存管理器（Active Memory Manager），这是一个守护进程，从集群的整体视角优化工作者的内存使用。你可以给这个管理器设定特定的优化目标，例如减少集群内相同数据的重复副本，或 `retire_workers`——一种特殊的高级用例，在工作者退役时将内存从一个工作者转移到另一个工作者，或其他自定义策略。在某些情况下，主动内存管理器已被证明可以将相同任务的内存使用量减少多达 20%。^(9)

## 集群规模

自动/自适应扩缩容解决了"多少"工作者的问题，但没有解决每个工作者应该"多大"的问题。不过，以下是一些经验法则：

- 调试时使用较小的工作者规模，除非你认为 bug 是由于给定的工作者数量过多导致的。
- 根据输入数据大小和使用的工作者数量来调整工作者的内存分配。
- 数据中的分块数量应大致与工作者数量匹配。工作者少于分块数量会导致一些分块在第一轮计算完成前无法被处理，导致中间数据的内存占用更大。相反，工作者多于分块数量会导致工作者空闲。
- 如果你可以选择更多的工作者数量和较小的单个工作者内存（与较少的工作者数量和较大的单个工作者内存相比），请分析数据的分块大小。该分块必须能放入一个工作者中，并留有一些计算空间，这设定了工作者所需的最小内存。

微调机器规模可能成为一项永无止境的工作，因此了解对你的目的来说什么是"足够好"的很重要。

## 分块，再探

我们在前面的章节中简要介绍了分块和分块大小。现在我们将其扩展到集群规模。分块大小和工作者规模是 Dask 运作方式的核心，因为它在其基于任务图的执行模型中使用块级计算和数据视图。这是决定分布式计算如何工作的关键参数。在使用 Dask 和其他分布式系统时，我们发现这是我们在调节此类大型机器的旋钮和拨盘时需要牢记的基本概念之一。

对于任何给定的工作者硬件配置和正在进行的计算，都会有一个分块大小的最佳点，用户的工作就是设置这个大小。找到确切的数字可能没有用处，但找到大致哪种配置可能给你带来最佳结果可以产生巨大的影响。

分块的核心思想是在计算和存储之间进行负载均衡，代价是通信开销。在一个极端，你有单机数据工程，数据在一个 pandas DataFrame 中，或一个没有分区的 Dask DataFrame。通信成本不高，因为所有通信发生在你的 RAM 和 GPU 或 CPU 之间，数据通过单台计算机的主板传输。随着数据量增长，这种单体块将无法工作，你会遇到内存不足错误，丢失所有之前的内存中计算。因此，你会使用像 Dask 这样的分布式系统。

在另一个极端，一个非常碎片化的数据集，分块较小，分布在通过以太网连接的多台机器上，由于通信开销增加，协同工作会更慢，甚至可能超出调度器处理通信、收集和协调的能力。在这两个极端之间保持平衡，并知道哪种问题需要哪种工具，是现代分布式数据工程的一项基本工作。

## 避免重新分块

当将多个数据流管道化到一个作业中时，你可能有两个数据集，具有两种不同的分块大小，即使它们的数据维度匹配。在运行时，Dask 将不得不对其中一个数据集进行重新分块以匹配另一个的分块大小。在运行时这样做可能会非常昂贵且内存效率低下。如果发现这种情况，可以考虑在将数据输入作业之前，用一个单独的作业进行重新分块。

## 定时作业
[/CONTENT]

 
有多种不同的系统可以让你的作业按计划运行。这种调度可以是周期性和基于时间的，也可以由上游事件触发（例如数据可用时）。流行的作业调度工具包括 Apache Airflow、Flyte、Argo、GitHub Actions 和 Kubeflow。Airflow 和 Flyte 内置了对 Dask 的支持，这可以简化定时任务的运行，因此我们认为它们都是用于调度 Dask 作业的优秀选择。内置的运算符使跟踪故障变得更加容易，这一点很重要，因为对陈旧数据采取行动与对错误数据采取行动一样糟糕。

我们也经常看到人们使用 Unix `crontabs` 和 `schtasks`，但我们不建议这样做，因为它们在单台机器上运行，并且需要大量额外的工作。

> **提示**
>
> 对于 Kubernetes 上的定时作业，你还可以让调度器创建一个 [DaskJob 资源](https://oreil.ly/Uw5Rp)，它将在集群内部运行你的 Dask 程序。

在附录 A 中，你将了解有关测试和验证的详细信息，这对于定时和自动化作业尤为重要，因为这些作业没有时间进行手动检查。

## 部署监控

与许多其他分布式库一样，Dask 提供了日志功能，你可以配置 Dask 日志以发送到存储系统。具体方法会因部署环境以及是否使用 Jupyter 而有所不同。

获取工作节点和调度器日志的一种通用方式是通过 Dask 客户端上的 `get_worker_logs()` 和 `get_scheduler_logs()`。你可以指定特定的主题，并仅记录/读取相关主题。更多信息请参阅示例 9-6。

你不限于记录字符串，还可以记录结构化事件。这对于性能分析或任何日志消息可能被可视化而非由人工单独查看的场景特别有用。在示例 12-12 中，我们通过分布式 `softmax` 函数实现了这一点，并记录事件后在客户端检索它们。

##### 示例 12-12. 工作节点上的结构化日志记录

```
from dask.distributed import Client, LocalCluster

import dask.dataframe as dd
import pandas as pd
import numpy as np
import dask.distributed

client = Client(cluster)  # 连接到分布式集群并覆盖默认设置

d = {'x': [3.0, 1.0, 0.2], 'y': [2.0, 0.5, 0.1], 'z': [1.0, 0.2, 0.4]}
scores_df = dd.from_pandas(pd.DataFrame(data=d), npartitions=1)

def compute_softmax(partition, axis=0):
    """ 计算 logits 的 softmax
    :param logits: 要计算 softmax 的向量
    :param axis: 我们进行自适应求和的轴
    :return: 向量的 softmax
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
    partition.log_event("softmax", {"start": start, "x": x, "stop": stop})
    dask.distributed.get_worker().log_event(
        "softmax", {"start": start, "input": x, "stop": stop})
    return ret

scores_df.apply(compute_softmax, axis=1, meta=object).compute probabilistic
client.get_events("softmax")
```

## 结论

在本章中，你学习了 Dask 分布式部署的各种选项，从商品云到 HPC 基础设施。你还学习了 Jupyter 魔法命令，以简化对远程部署信息的访问。根据我们的经验，Kubernetes 上的 Dask 和 Kubernetes 上的 Dask on Ray 提供了我们所需的灵活性。你自己关于如何部署 Dask 的决定可能会有所不同，特别是如果你在拥有现有集群部署的大型机构中工作。大多数部署选项在["部署 Dask 集群"指南](https://oreil.ly/j8ueU)中有详细介绍，但 Dask on Ray 除外，它在 [Ray 文档](https://oreil.ly/hN3Tk)中有介绍。

你还学习了运行分布式工作负载时的运行时考虑因素和跟踪指标，以及 Dask 仪表板中用于实现这一目标的各种工具，并扩展了更高级的用户自定义指标生成功能。利用这些指标，你学习了调优 Dask 分布式集群、故障排除的概念基础，以及这与 Dask 和分布式计算的基本设计原则的关系。

# 附录 A. Dask 用户的关键系统概念

我们在本书中根据需要简要介绍了一些分布式系统概念，但当你准备独立工作时，回顾一下 Dask 所基于的一些核心概念是个好主意。在本附录中，你将了解更多关于 Dask 中使用的关键原则，以及它们如何影响你在 Dask 之上编写的代码。

## 测试

测试是数据科学和数据工程中经常被忽视的部分。我们的一些工具，如 SQL 和 Jupyter 笔记本，并不鼓励测试或使测试变得容易——但这并不能免除我们测试代码的责任。数据隐私问题可能会增加另一层挑战，我们不想存储用户数据用于测试，这就要求我们努力创建"假"数据用于测试，或将代码分解为不需要用户数据的可测试组件。

### 手动测试


 
我们在编写软件或数据工具时，经常会进行一些手动测试。这可能包括简单地运行工具并肉眼检查结果是否合理。手动测试耗时且无法自动重复，因此虽然它在开发阶段很有用，但对于长期项目来说是不足够的。

## 单元测试

单元测试指的是测试单独的代码单元，而不是将整个系统一起测试。这要求你的代码由不同的单元组成，比如模块或函数。虽然这在笔记本中不太常见，但我们认为为了可测试性而构建代码结构是一个好的实践。

为笔记本编写单元测试可能具有挑战性；文档测试（doctests）在笔记本中内联会稍微容易一些。如果你想使用传统的单元测试库，[ipython-unittest magics](https://oreil.ly/yUxXy) 可以让你在笔记本中内联单元测试。

## 集成测试

集成测试指的是测试系统的不同部分如何协同工作。它通常更接近代码的实际使用方式，但也可能更复杂，因为它需要设置其他系统来进行测试。你可以（在一定程度上）使用一些相同的库进行集成测试，但这些测试往往涉及更多的设置和清理工作。¹ 集成测试也更可能是"不稳定的"，因为在开始测试之前，确保软件所需的所有不同组件都存在于测试环境中可能具有挑战性。

## 测试驱动开发

测试驱动开发是指获取代码的需求或期望，先编写测试，然后再编写代码。对于数据科学管道，这通常可以通过创建样本输入（有时称为黄金集）并写出你期望的输出来实现。测试驱动开发可能很复杂，尤其是在集成多个数据源时。

虽然你不必使用测试驱动开发，但我们认为在数据管道开发的同时编写测试是很重要的。开发后添加的测试总比没有测试好，但根据我们的经验，开发期间你所拥有的上下文有助于你创建更好的测试（并尽早验证你的假设）。

## 属性测试

属性测试可能是解决测试数据覆盖所有边缘情况这一挑战的绝佳方案，你的代码可能会在这些边缘情况上出错。与其编写传统的"对于输入 A，期望结果 B"，你指定属性，比如"如果我们有 0 个客户，我们应该有 0 笔销售"或"所有（有效的）客户在此管道 Pipe 之后应该有一个欺诈分数"。

[Hypothesis](https://oreil.ly/zQhnh) 是 Python 中最流行的属性测试库。

## 使用笔记本进行测试

测试笔记本是痛苦的，考虑到它们的巨大流行度，这令人遗憾。一般来说，你可以将测试放在笔记本外部，这样可以使用现有的 Python 测试库，或者尝试将其放在笔记本内部。

## 笔记本外测试

传统的选择（除了忽略测试）是将你想要测试的代码部分重构到单独的常规 Python 文件中，并使用正常的测试库进行测试。虽然部分重构可能很痛苦，但重写为更可测试的组件也可以为调试带来好处。

[testbook 项目](https://oreil.ly/3_YsK) 是重构的一种替代方案，它采用了一种有趣的方法，允许你在笔记本外部编写测试，而不需要你放弃笔记本。相反，你使用库的装饰器来注解测试——例如，`@testbook('untitled_7.ipynb', execute=True)` 将在执行测试之前导入并执行笔记本。你还可以控制笔记本的哪些部分被执行，但这种部分执行可能很脆弱，容易在更新时损坏。

## 笔记本内测试：内联断言

有些人喜欢在笔记本中使用内联断言作为测试的一种形式。在这种情况下，如果某些内容失败（例如，应该有一些客户的断言），笔记本的其余部分将不会运行。虽然我们认为拥有内联断言很好，但我们不认为它能替代传统测试。

## 数据和输出验证

虽然良好的测试可以发现许多问题，但有时现实世界比我们想象的更有创造性，我们的代码仍然会失败。在许多情况下，最糟糕的情况是我们的程序失败并产生不正确的输出，而我们不知道它是不正确的，然后我们（或其他人）根据其结果采取行动。验证试图在我们的作业失败时通知我们，以便我们能在其他人之前采取行动。在许多方面，这就像在提交学期论文之前运行拼写检查——如果有几个错误，没关系，但如果所有内容都是红色的，那可能最好再检查一下。根据你的作业做什么，验证它会有所不同。

有许多不同的工具可以用来验证 Dask 作业的输出，当然包括 Dask 本身。一些工具，如 [TFX 的数据验证](https://oreil.ly/Vfb1Z)，试图比较以前的版本以进行统计相似性和模式变更。² [Pydantic](https://oreil.ly/RN8aI) 相对较新，但它具有 Dask 集成，并且能很好地进行类型和模式验证。你还可以使用其 Hypothesis 组件进行更复杂的统计断言（这与 Python 的 Hypothesis 不同）。

ML 模型可能更难在不影哃用户的情况下进行验证，但统计技术仍然可以提供帮助（增量部署也可以）。由于 ML 模型是从数据产生的，一个好的（部分）步骤是验证数据。

思考管道失败可能带来的后果是有用的。例如，与预测哪个版本的广告最成功的作业相比，你可能想要花更多时间来验证确定临床试验中药剂量的管道。³

## 点对点与集中式分布式

即使在分布式系统内部，也有各种级别的"分布式"。Dask 是一个集中式分布式系统，其中有一个静态的领导节点负责各种任务和工作者之间的协调。在更分布式的系统中，没有静态的领导节点，如果头节点消失，其余的对等节点可以选举新的头节点，就像 ZooKeeper 那样。在更分布式的系统中，没有头节点的区别，集群中的所有节点在软件能力上都是平等的（从软件角度来看；硬件可能不同）。

集中式分布式系统往往更快，但在扩展方面更早遇到限制，并且围绕集中式组件的故障存在挑战。

## 并行方法

有许多不同的方式来拆分我们的工作，在本书中，我们主要研究了任务并行和数据并行。

## 任务并行

`dask.delayed` 和 Python 的多进程都代表任务并行。使用任务并行，你不限于执行相同的代码。任务并行提供了最大的灵活性，但需要对你的代码进行更多更改才能利用它。

## 数据并行

数据并行指的是将相同的操作并行运行在不同的数据块（或分区）上。这是对 DataFrame 和数组进行操作的绝佳技术。数据并行依赖于分区来拆分工作。我们在 第 4 章 中详细介绍了分区。

### 洗牌与窄变换和宽变换


 
*窄*变换（或不涉及任何聚合或混洗的纯数据并行）通常比涉及混洗或聚合的*宽*变换快得多。虽然这个术语借自 Spark 社区，但这种区分（以及对容错性的影响）同样适用于 Dask 的数据并行操作。

### 局限性

数据并行并不适用于许多不同类型的工作。即使在处理数据问题时，它也不太适合执行许多不同的操作（非均匀计算）。数据并行通常不太适合处理少量数据的计算——例如，模型服务中可能需要一次评估单个请求的场景。

## 负载均衡

负载均衡是看待并行性的另一种方式，即一个（或多个）系统将请求（或任务）路由到不同的服务器。负载均衡可以从简单的轮询到"智能"的，后者利用关于工作人员/服务器的相对负载、资源和数据的信息来调度任务。负载均衡越复杂，负载均衡器需要做的工作就越多。在 Dask 中，所有这些负载均衡都是集中处理的，这要求头节点对大多数工作人员的状态有相对完整的了解，以便智能地分配任务。

另一个极端是"简单"负载均衡，某些系统（如基于 DNS 轮询的负载均衡，Dask 中未使用）没有任何关于系统负载的信息，只是选择"下一个"节点。当任务（或请求）的复杂度大致相等时，基于轮询的负载均衡可以很好地工作。这种技术最常用于处理 Web 请求或外部 API 请求，在这些情况下你对发出请求的客户端没有太多控制权。你最有可能在模型服务中看到这种情况，比如翻译文本或预测欺诈交易。

## 网络容错性与 CAP 定理

如果你搜索"分布式计算概念"，你很可能会遇到 CAP 定理。CAP 定理与分布式数据存储最为相关，但无论如何理解它都是有用的。该定理指出，我们无法构建一个同时满足一致性、可用性和分区容错性的分布式系统。分区可能由硬件故障引起，或者更常见地，由网络链路过载引起。

Dask 本身已经做出了不保证分区容错性的权衡；网络分区的哪一侧拥有"领导者"，哪一侧就继续运行，而另一侧则无法继续。

理解这一点如何适用于你从 Dask 访问的资源非常重要。例如，你可能会遇到这样的情况：网络分区意味着 Dask 无法写入其输出。或者——在我们看来更糟的是——它可能导致你存储的数据被丢弃的情况。⁴

[Kyle Kingsbury 的 Jepsen 项目](https://jepsen.io)是我们所知道的测试分布式存储和查询系统的最佳项目之一。

## 递归（尾递归及其他）

递归指的是调用自身的函数（直接或间接）。如果是间接的，称为*共递归*；返回最终值的递归函数称为*尾递归*。⁵ 尾递归函数类似于循环，有时语言可以将尾递归调用转换为循环或映射。

在无法优化递归的语言中，递归函数有时会被避免，因为调用函数存在开销。相反，用户会尝试使用循环来表达递归逻辑。

非优化的递归可能导致栈溢出错误。在 C、Java、C++等语言中，栈内存与主内存（也称为堆内存）分开分配。在 Python 中，递归量由`setrecursionlimit`控制。Python 提供了[尾递归注解](https://oreil.ly/QTHYz)，可用于帮助优化这些递归调用。

在 Dask 中，虽然递归调用没有完全相同的栈问题，但过度递归可能是头节点负载过高的原因之一。这是因为调度递归调用必须经过头节点，而大量的递归函数会导致 Dask 的调度器在出现任何栈大小问题之前就先慢下来。

## 版本控制与分支：代码与数据

版本控制是计算机科学中的一个重要概念，它可以应用于代码和数据。理想情况下，版本控制使撤销错误和回退到早期版本或同时探索多个方向变得容易。我们产生的许多项目都是代码和数据的组合；要真正满足能够快速回滚和支持实验的目标，你需要同时对你的代码和数据进行版本控制。

源代码的版本控制工具已经存在很长时间了。对于代码，[Git](https://git-scm.com)已成为使用最广泛的开源版本控制系统，超越了 Subversion、Concurrent Version Systems 等工具。

虽然彻底理解 Git 可能非常复杂，⁶ 但对于常见用法，有一些[核心命令](https://oreil.ly/ZYBJM)通常就能满足需求。教授 Git 超出了本附录的范围，但有很多资源可供参考，包括 Raju Gandhi 的[*Head First Git*](https://learning.oreilly.com/library/view/head-first-git/9781492092506/)（O'Reilly）和 Julia Evans 的*Oh Shit, Git!*，以及免费的在线资源。

不幸的是，软件版本控制工具目前对笔记本的集成体验还不是最好的，通常需要[ReviewNB](https://www.reviewnb.com)等额外工具才能使变更易于理解。

现在，一个自然的问题是，你能用与软件相同的工具来管理数据的版本吗？有时 INET 有时可以——如果你的数据足够小且不包含任何个人信息，对数据使用源代码控制可能是可以的。然而，软件通常以文本形式存储，且通常比你的数据小得多，许多源代码控制工具在文件开始超过几十 MB 时就无法正常工作了。

相反，[LakeFS](https://lakefs.io)等工具在现有外部数据存储（如 S3、HDFS、Iceberg、Delta）之上添加了类似 Git 的版本控制语义。⁷ 另一种选择是手动复制你的表，但我们发现这会导致命名笔记本和 Word 文档时熟悉的"-final2-really-final"问题。

## 隔离性与嘈杂邻居

到目前为止，我们已经在能够拥有你的 Python 包的语境下讨论了隔离性，但还有更多种类的隔离。其他一些隔离级别包括 CPU、GPU、内存和网络。⁸ 许多集群管理器不提供完全隔离——这意味着如果你的任务被调度到错误的节点上，它们可能会有很差的性能。对此的一个常见解决方案是请求与完整节点相当的资源量，以避免其他作业与你的作业一起被调度。

严格的隔离也有缺点，特别是如果隔离框架不支持突发（bursting）的话。没有突发能力的严格隔离可能导致资源浪费，但对于关键任务工作流来说，这通常是可接受的权衡。

## 机器容错性

容错性是分布式计算中的一个关键概念，因为你添加的计算机越多，任何给定计算机发生故障的概率就越高。在一些较小规模的 Dask 部署中，机器容错性不是那么重要，所以如果你只在本地模式或两三台放在你桌下的计算机上运行 Dask，你可能可以跳过这一节。⁹
 codes: 0.001

 
Dask 的核心容错机制是重新计算丢失的数据。这是许多现代数据并行系统所采用的方法，因为故障并不十分常见，所以让无故障情况下的运行速度更快是优先考虑的。^(10)

在考虑 Dask 的容错性时，重要的是要考虑 Dask 所连接的组件中可能出现的故障情况。虽然重新计算对于分布式计算来说是一种不错的方法，但分布式存储有着不同的权衡取舍。

Dask 的故障重算方法意味着 Dask 用于计算的数据在需要重新加载时仍然保持可用。在大多数系统中，情况正是如此，但在某些流式系统中，你可能需要配置更长的 TTL，或者在上方设置缓冲区，以提供 Dask 所需的可靠性。此外，如果你正在部署自己的存储层（例如，`MinIO`），以最小化数据丢失的方式部署它非常重要。

Dask 的容错性不涵盖 leader 节点。对此的一个部分解决方案通常称为高可用性，即 Dask 外部的系统监控并持续重启你的 Dask leader 节点。

容错技术通常也在缩容时使用，因为容错和缩容都涉及节点的丢失。

## 可扩展性（扩容与缩容）

可扩展性指的是分布式系统处理更大问题的能力，以及有时被忽视的、在需求减少时缩小的能力（比如说，研究生们去睡觉之后）。在计算机科学中，我们通常将可扩展性分为*水平*或*垂直*两类。水平扩展指的是添加更多计算机，而垂直扩展指的是使用更强大的计算机。

另一个重要的考虑因素是*自动*扩展与*手动*扩展 elasticity。在自动扩展中，执行引擎（在我们的例子中是 Dask）会为我们扩展资源。Dask 的自动扩展器会在需要时通过添加工作节点来进行水平扩展（前提是部署支持）。要进行垂直扩展，你可以将更大的实例类型添加到 Dask 的自动扩展器中，并在作业中请求这些资源。

> **注意**
>
> 在某种程度上，Dask 的任务"窃取"可以被视为一种自动垂直扩展的形式。如果某个节点无法（或特别慢地）处理某个任务，那么另一个 Dask 工作节点可以"窃取"该任务。实际上，自动扩展器不会分配更高资源的节点，除非你调度一个请求这些资源的任务。

## 缓存、内存、磁盘和网络：性能如何变化

Dask 作业通常是数据密集型的，将数据传输到 CPU（或 GPU）的成本可能对性能产生很大影响。CPU 缓存通常比从内存读取快一个数量级以上。从 SSD 读取数据大约比内存慢 4 倍，而在数据中心内发送数据可能慢约 10 倍。^(11) CPU 缓存通常只能容纳少量元素。

从 RAM（或更糟的是，从磁盘/网络）传输数据可能导致 CPU 停滞或无法执行任何有用的工作。这使得链式操作尤为重要。

[Computers Are Fast 网站](https://oreil.ly/Iyzds)通过真实代码出色地展示了这些性能影响。

## 哈希

哈希不仅是 Dask 的重要组成部分，也是计算机科学的重要组成部分。Dask 使用哈希将复杂的数据类型转换为整数，以将数据分配到正确的分区。哈希通常是一种"单向"操作，将较大的键空间嵌入到较小的键空间中。对于许多操作，如将数据分配到正确的分区，你希望哈希速度快。然而，对于假名化和密码等任务，你有 intentionally 选择较慢的哈希算法，并经常添加更多迭代以使其更难逆向。选择适合您目的的哈希算法很重要，因为不同的行为在一个用例中可能是特性，而在另一个用例中可能是缺陷。

## 数据局部性

对于简单计算，数据传输成本可能迅速超过数据计算成本。在可能的情况下，将任务调度到已经拥有数据的节点上通常要快得多，因为任务必须被调度到某个地方（例如，无论如何你都要支付复制任务的网络成本），但如果你把任务放在正确的位置，就可以避免移动数据。网络复制通常也比磁盘慢。

Dask 允许你在 `client.submit` 中通过 `workers=` 指定所需的工作节点。此外，如果你有要在各处访问的批量数据，而不是进行常规 scatter，你可以通过添加 `broadcast=True` 进行广播，使所有工作节点都拥有该集合的完整副本。

## 恰好一次与至少一次

在大多数软件开发中，*恰好一次*的概念是如此理所当然，以至于我们甚至不将其视为一项要求。例如，对银行账户的双重借记或贷记可能是灾难性的。由于 Dask 的容错方法，Dask 中的恰好一次执行需要使用外部系统。一种常见的方法是使用数据库（分布式或非分布式）以及事务来确保恰好一次执行。

并非所有分布式系统都有这个挑战。输入和输出受控、通过冗余写入实现容错的系统更容易实现恰好一次执行。一些使用故障重算的系统仍然能够通过集成分布式锁来提供恰好一次执行。

## 结论

分布式系统很有趣，但正如你从分布式系统概念中看到的，它们增加了大量的开销。如果你不需要分布式系统，那么以本地模式使用 Dask 并使用本地数据存储可以大大简化你的生活。无论你决定使用本地模式还是分布式模式，对一般系统概念的理解都将帮助你构建更好的 Dask 流水线。

^(1) 这可能包括创建数据库、填充数据、启动集群服务等。

^(2) 我们不建议在新环境中使用 TFX，因为它可能难以运行。

^(3) 我们承认社会通常不是这样构建的。

^(4) 这不是数据库最常见的容错方式，但一些常见数据库的默认配置可能导致这种情况。

^(5) *间接*这里意味着中间有另一个函数；例如，"A 调用 B，B 调用 A"是共递归的一个例子。

^(6) 一篇经典的 [XKCD 漫画](https://oreil.ly/9zAmg)惊人地接近捕捉了我们早期使用 Git 的经历。

^(7) 利益冲突披露：Holden 从 LakeFS 项目收到了一件 T 恤和贴纸。一些替代方案包括 Project Nessie（专注于 Iceberg 表）。

^(8) 例如，同一节点上的两个 ML 任务可能都试图使用所有 CPU 资源。

^(9) 我们选择三个，因为工作节点（不包括驱动程序）的故障概率仅为驱动程序（我们无法从中恢复）的 2 倍，并且随着你添加更多机器，这呈线性扩展。

^(10) 你可以缓存中间步骤以减少重新计算的成本，但这仅在缓存位置未发生故障时才有效，并且需要你清理任何缓存。

^(11) 确切的性能数字取决于你的硬件。

# 附录 B. 可扩展 DataFrame：比较与一些历史


 
Dask 的分布式类 pandas DataFrame 在我们看来是其核心特性之一。目前存在多种实现可扩展类 DataFrame 功能的方法。Dask DataFrame 脱颖而出的关键因素之一是其对 pandas API 的高度支持，其他项目正在迅速追赶。本附录将对比一些不同的当前和历史 DataFrame 库。

为了理解这些差异，我们将考察几个关键因素，其中一些与我们在第 8 章中建议的技术类似。首先是 API 的外观，以及您现有的 pandas 使用技能和代码有多少可以迁移。然后我们将查看有多少工作被迫在单线程、驱动/头节点以及单个工作节点上执行。

可扩展 DataFrame 并不意味着必须是分布式的，尽管分布式扩展通常能够以比单机方案更经济的方式处理更大的数据集——而且在真正大规模的场景下，这是唯一可行的选择。

## 工具

您会注意到许多工具的一个共同依赖是它们都构建在 ASF Arrow 之上。Arrow 是一个优秀的项目，我们希望看到它持续被采用，但它存在一些[类型差异](https://oreil.ly/VPyAL)，特别是在可空性方面。^(1) 这些差异意味着大多数基于 Arrow 构建的系统都有一些共同的限制。

开放多处理（`OpenMP`）和开放消息传递接口（`OpenMPI`）是这些工具依赖的另外两个常见依赖项。尽管它们的缩写相似，这也是最常见的称呼方式，但它们实现并行的方法根本不同。`OpenMP` 是专注于共享内存（可能具有非统一访问）的单机工具。`OpenMPI` 支持多台机器，不使用共享内存，而是使用消息传递（概念上类似于 Dask 的 actor 系统）来实现并行化。

### 仅单机

单机可扩展 DataFrame 的重点在于并行化计算或允许数据不必全部同时驻留在内存中（例如，部分可以驻留在磁盘上）。从某种程度上说，这种"数据可以驻留在磁盘上"的方法可以通过操作系统层面的交换文件来解决，但在实践中，由库来智能地进行元素的分页进出有其优势。

#### Pandas

在关于扩展 DataFrame 的章节中提到 pandas 可能看起来有些奇怪，但记住我们比较的基准是什么是有用的。Pandas 通常是单线程的，并且要求所有数据都能装入单台机器的内存。您可以采用各种技巧在 pandas 中处理更大的数据集，例如创建巨大的交换文件或串行处理较小的数据块。值得注意的是，这些技术中的许多都被纳入了扩展 pandas 的工具中，所以如果您需要这样做，可能是时候开始探索扩展选项了。另一方面，如果 pandas 中一切运行正常，您使用 pandas 本身就能获得 100% 的 pandas API 兼容性，这是其他选项都无法保证的。此外，[pandas 作为直接依赖项的需求比任何可扩展 pandas 工具都更广泛](https://oreil.ly/IzYDb)。

#### H2O 的 DataTable

`DataTable` 是一种单机类 DataFrame 方案，试图将处理能力扩展到 100 GB（虽然项目作者将其描述为"大数据"，但我们认为它更像是中等规模数据）。尽管用于 Python，`DataTable` 并没有复制 pandas API，而是旨在继承大量 R 语言的 `data.table` API。这使其成为从 R 迁移过来的团队的绝佳选择，但对于忠实的 pandas 用户来说可能吸引力较低。`DataTable` 也是单一公司的开源项目，位于 H2O 的 GitHub 下，而非基金会或独立组织 ASCII 中。在撰写本文时，它的[开发者活动相对集中](https://oreil.ly/8vgA5)。它有活跃的 CI（在传入的 PR 上运行），我们认为这表明软件质量较高。`DataTable` 可以使用 `OpenMP` 在单机上并行化计算，但它并不强制要求 `OpenMP`。

#### Polars

`Polars` 是另一种单机可扩展 DataFrame，但它采用的核心功能开发语言是 Rust 而非 C/C++ 或 Fortran。与许多分布式 DataFrame 工具一样，`polars` 使用 ASF 的 Arrow 项目来存储 DataFrame。类似地，`polars` 使用惰性求值来流水线化操作，并在内部对 DataFrame 进行分区/分块，因此（大多数情况下）它在任何时刻只需要将部分数据保留在内存中。`Polars` 拥有[所有单机可扩展 DataFrame 中最大的开发者社区之一](https://oreil.ly/zxoFJ)。`Polars` 在其主页上链接了基准测试，显示它比许多分布式工具快得多——但这种比较只有在分布式工具被限制在单机上时才有意义，而这不太可能。它通过使用单机上的所有核心来实现并行化。`Polars` 有[丰富的文档](https://oreil.ly/QW5s2)，并且还有一个专门介绍从常规 pandas 迁移时可以期待什么的章节。它不仅拥有 CI，还将基准测试集成到每个 PR 中，并针对多个 Python 版本和环境进行测试。

### 分布式

大多数用于扩展 DataFrame 的工具本质上是分布式的，因为单机上的所有花哨技巧也只能做到这个程度。

#### ASF Ced Spark DataFrame

Spark 最初推出了所谓的弹性分布式数据集（`RDD`），然后迅速添加了更具 DataFrame 风格的 API，称为 DataFrames。这引起了很大轰动，但许多人将其理解为"类 pandas"，而 Spark 的（初始）DataFrames 更像是"类 SQL"的 DataFrame。Spark 主要用 Scala 和 Java 编写，两者都在 Java 虚拟机（`JVM`）上运行。虽然 Spark 有 Python API，但它涉及 `JVM` 和 Python 之间大量的数据传输，这可能很慢并增加内存需求。Spark DataFrames 在 ASF Arrow 之前创建，因此它有自己的内存存储格式，但此后已添加了对使用 Arrow 进行 `JVM` 和 Python 之间通信的支持。

PySpark 的错误尤其难以调试，因为当任何出错时，您会同时收到 Java 异常和 Python 异常。

#### SparklingPandas

由于 Holden 参与合著了 `SparklingPandas`，这是我们唯一可以自信地说不要使用而不用担心有人不高兴的库。^(2) `SparklingPandas` 构建在 ASF Spark 的 `RDD` 和 DataFrame API 之上，以提供更类似 Python 的 API，但从标志是一只熊猫在便利贴上吃竹子就可以看出，我们并没有完全实现目标。`SparklingPandas` 确实过通过重用 pandas 本身的部分功能来提供类 pandas 体验。

对于 embarrassingly parallel 类型的操作，通过使用 `map` 将每个函数从 pandas API 委托到每个 DataFrame 上的 Python 代码是非常快速的。一些操作，如 `dtypes`，仅在第一个 DataFrame 上进行求值。分组和窗口操作则更为复杂。

由于最初的合著者有其他关注领域的日常工作，该项目未能超越概念验证阶段。

#### Spark Koalas/Spark pandas DataFrames


 
 Koalas 项目已集成到 Spark 3.2 中，最初由 Databricks 推出。Koalas 采用了类似的分块处理 pandas DataFrame 的方法，但这些 DataFrame 是以 Spark DataFrame 而非 Arrow DataFrame 的形式表示的。与大多数系统一样，DataFrame 采用惰性求值以实现流水线处理。Arrow 用于在 JVM 和 Python 之间传输数据，因此你仍然受到 Arrow 的所有类型限制。该项目受益于其庞大的社区规模，以及与传统大数据栈的互操作性。这是因为它属于 JVM sembilan Hadoop 生态系统的一部分，但这也带来了性能方面的劣势。目前，在 JVM 和 Python 之间移动数据会增加开销，而且总体而言，Spark 更侧重于支持重量级任务。

在 Spark Koalas/Spark pandas DataFrame 上的分组操作目前尚不支持部分聚合。这意味着单个键的所有数据必须能容纳在一个节点上。

### Cylon

Cylon 的主页非常注重基准测试，但它选择的基准测试（在单机上将 Cylon 与 Spark 进行比较）很容易达到，因为 Spark 是为分布式使用而非单机使用而设计的。Cylon 使用 PyArrow 进行存储，并使用 OpenMPI 管理其任务并行性。Cylon 还有一个名为 GCylon 的 GPU 后端。PyCylon 的文档还有很大的成长空间，而且其 API 文档的链接目前已损坏。

Cylon 社区似乎每年约有 30 条消息，而且试图寻找该 DataFrame 库的任何开源用户[一无所获](https://oreil.ly/uroxr)。[贡献者文件](https://oreil.ly/dWC16)和 LinkedIn 显示大多数贡献者都来自同一所大学。

该项目遵循了多项软件工程最佳实践，例如启用了 CI。话虽如此，相对较小（ visibly active ）的社区和缺乏清晰的文档意味着，在我们看来，依赖 Cylon 会比其他一些选项更加复杂。

### Ibis

Ibis 项目[承诺](https://oreil.ly/9OL2f)"Python 分析的灵活性与现代 SQL 的规模和性能"。它将你类似 pandas 的代码（尽可能）编译成 SQL。这很方便，因为不仅许多大数据系统（如 Hive、Spark、BigQuery 等）支持 SQL，而且 SQL 也是绝大多数数据库的事实上的查询语言。不幸的是，SQL 的实现并不统一，因此在不同后端引擎之间切换可能会导致中断，但 Ibis 在[跟踪哪些 API 适用于哪些后端](https://oreil.ly/g2E_W)方面做得很好。当然，这种设计限制了你只能使用可以在 SQL 中表达的表达式类型。

### Modin

与 Ibis 类似，Modin 与许多其他工具略有不同，因为它有多个分布式后端，包括 Ray、Dask 和 OpenMPI。Modin 的既定目标是处理从 1 MB 到 1+ TB 的数据，这是一个试图覆盖的广泛范围。[Modin 的主页](https://modin.org)还声称"通过更改一行代码即可扩展你的 pandas 工作流"，这虽然朗朗上口，但我们认为它在 API 兼容性和利用并行及分布式系统所需的知识方面过度承诺了。^(3) 在我们看来，Modin 非常令人兴奋，因为每个分布式计算引擎都有自己的 pandas API 重新实现似乎是愚蠢的。Modin 拥有一个非常活跃的开发社区，核心开发者来自多家公司和不同背景。另一方面，我们认为当前的文档在帮助用户理解 Modin 的局限性方面做得还不够好。幸运的是，你在 Dask DataFrame 方面积累的大部分直觉仍然适用于 Modin。我们认为 Modin 适合需要在不同计算引擎之间切换的个人。

**警告**

与其他系统不同，Modin 采用即时求值，这意味着它无法利用计算的自动流水线化。

### 原生 Dask DataFrame

我们在这里有偏见，但我们认为 Dask 的 DataFrame 库在易于上手和清晰说明其局限性之间取得了很好的平衡。Dask 的 DataFrame 有大量来自不同公司的贡献者。Dask DataFrame 还具有相对较高的并行度，包括分组操作，这在许多其他系统中是找不到的。

### cuDF

`cuDF` 扩展了 Dask DataFrame 以添加对 GPU 的支持。然而，它主要是一个单公司项目，来自 NVIDIA。这很合理，因为 NVIDIA 想向你销售更多 GPU，但这也意味着它不太可能，比如说，在短期内添加对 AMD GPU 的支持。如果 NVIDIA 继续看好通过类 pandas 接口为数据分析销售更多 GPU 的前景，这个项目很可能会继续得到维护。

`cuDF` 不仅有 CI，而且还有浓厚的代码审查文化，并设有按领域划分的职责。

## 结论

在理想世界中，会有一个明确的赢家，但正如你所见，不同的可扩展 DataFrame 库服务于不同的目的，除了那些已经被放弃的，所有库都有潜在的用途。我们认为所有这些库都有其用武之地，取决于你的确切需求。

^(1) Arrow 允许所有数据类型为 null。Pandas 不允许整数列包含 null。将 Arrow 文件读取为 pandas 时，如果 Int 列不包含 null，它将在 pandas DataFrame 中读取为 Int，但如果在运行时遇到 null，整个列将被读取为 float。

^(2) 除了我们自己，而且如果你正在阅读这篇文章，你可能已经帮 Holden 买了一杯咖啡，这就够了。:)

^(3) 例如，请参阅关于 `groupBy` + `apply` 限制的困惑，这除了在 [GitHub issue](https://oreil.ly/rIeam) 中有记录外，没有其他文档说明。

# 附录 C. 调试 Dask

根据你的调试技术，迁移到分布式系统可能需要一套新的技术。虽然你可以在远程模式下使用调试器，但这通常需要更多的设置工作。在许多其他情况下 cto 情况下，你也可以在本地运行 Dask 以使用现有的调试工具，不过——听我们一句劝——有相当数量难以调试的错误在本地模式下不会出现。Dask 有一种特殊的混合方法。有些错误发生在 Python 之外，使它们更难调试，如容器内存不足（OOM）错误、段错误和其他原生错误。

**注意**

其中一些建议适用于分布式系统，包括 Ray 和 Apache Spark。因此，本章的某些元素与 *High Performance Spark* 第二版和 *Scaling Python with Ray* 共享。

## 使用调试器

在 Dask 中使用调试器有几种不同的选择。PyCharm 和 PDB 都支持连接到远程调试器进程，但 figuring out where your task is running and also setting up the remote debugger can be a challenge. 有关 PyCharm 远程调试的详细信息，请参阅 JetBrains 文章["Remote Debugging with PyCharm"](https://oreil.ly/HGl90)。一种选择是使用 `epdb` 并在 actor 内部运行 `import epdb; epdb.serve()`。最简单的选择（并不完美）是让 Dask 通过在未来上运行 `client.recreate_error_locally` 来在本地重新运行失败的任务。

## Dask 通用调试技巧

你可能有自己的标准调试技术来用于 Python 代码，这些技巧并非要取代它们。一些对 Dask 有帮助的通用技术包括：

- 将失败的函数拆分为更小的函数；较小的函数更容易隔离问题。


 
 *   注意引用函数外部的变量，这可能导致非预期的作用域捕获，序列化比预期更多的数据和对象。

*   采样数据并尝试在本地复现（本地调试通常更容易）。

*   使用 `mypy` 进行类型检查。虽然我们在许多示例中为了节省篇幅没有包含类型，但在生产代码中大量使用类型可以捕获棘手的错误。

*   难以追踪任务是在哪里被调度的？Dask actor 无法移动，因此可以使用 actor 将所有调用保留在一台机器上进行调试。

*   当问题出现时，无论是否并行化，在本地单线程模式下调试代码都可以让你更容易理解发生了什么。

有了这些技巧，你（通常）能够让自己处于一个足够熟悉的环境中，使用传统的调试工具，但某些类型的错误会稍微复杂一些。

## 原生错误

原生错误和核心转储的调试难度与容器错误相同。由于这些类型的错误通常会导致容器退出，访问调试信息可能变得困难。根据你的部署情况，可能有一个集中式日志聚合器来收集所有容器的日志，尽管有时这些日志聚合器可能会遗漏日志的最后几部分（而这正是你最关心的）。一个快速的解决方案是在启动脚本中添加一个 `sleep`（在失败时），这样你就可以连接到容器（例如，`[dasklaunchcommand] || sleep 100000`）并使用原生调试工具。

然而，访问容器的内部说起来容易做起来难。在许多生产环境中，出于安全原因，你可能无法获得远程访问权限（例如，在 Kubernetes 上使用 `kubectly exec`）。如果是这种情况，你（有时）可以在容器规范中添加一个关闭脚本，将核心文件复制到容器关闭后仍然持久存在的位置（例如 `s3`、`HDFS` 或 `NFS`）。你的集群管理员可能也有推荐的调试工具（如果没有，他们可能能够帮助你为组织创建一条推荐的路径）。

## 关于处理不良记录的官方建议的一些说明

Dask 的[官方调试指南](https://oreil.ly/I9wDw)建议手动移除失败的 future。当加载可以按较小块而不是整个分区处理的数据时，返回包含成功和失败数据的元组会更好，因为移除整个分区不利于确定根本原因。这种技术在示例 C-1 中进行了演示。

### 示例 C-1. 处理不良数据的替代方法

```
# Handling some potentially bad data; this assumes line-by-line
raw_chunks = bag.read_text(
    urls,
    files_per_partition=1,
    linedelimiter="helloworld")

def maybe_load_data(data):
    try:
        # Put your processing code here
        return (pandas.read_csv(StringIO(data)), None)
    except Exception as e:
        return (None, (e, data))

data = raw_chunks.map(maybe_load_data)
data.persist()
bad_data = data.filter(lambda x: x[0] is None)
good_data = data.filter(lambda x: x[1] is None)
```

**注意**

此处的不良记录不仅指无法加载或解析的记录；它们也可能是导致代码失败的记录。通过遵循这种模式，你可以提取有问题的记录进行更深入的调查，并利用这一点来改进你的代码。

## Dask 诊断

Dask 为[distributed](https://oreil.ly/Uin87)和[local](https://oreil.ly/JO4qR)调度器都内置了诊断工具。本地诊断功能更丰富，几乎涵盖了调试的每个方面。这些诊断工具对于调试性能随时间缓慢下降的情况特别有用。

**注意**

在创建 Dask 客户端时，很容易意外地使用 Dask 的分布式本地后端，因此如果你没有看到预期的诊断信息，请确保明确指定你正在运行的后端。

## 结论

在 Dask 中使用调试工具需要更多的准备工作，如果可能的话，Dask 的本地模式是远程调试的一个很好的替代方案。并非所有错误都是平等的，有些错误，比如原生代码中的段错误，尤其难以调试。祝你好运，找到 bug；我们相信你。

# 附录 D. 使用 Streamz 和 Dask 进行流式处理

本书一直专注于使用 Dask 构建批处理应用程序，即从用户那里收集或用户提供数据，然后用于计算。另一组重要的用例是需要在数据可用时立即处理数据的情况。^1^)^ 在数据可用时立即处理数据称为流式处理。

流式数据管道和分析正变得越来越流行，因为人们对数据驱动的产品有更高的期望。想想如果银行交易需要几周才能结算，你会有什么感受；这似乎慢得离谱。或者如果你在社交媒体上屏蔽某人，你希望该屏蔽立即生效。虽然 Dask 擅长交互式分析，但我们认为它（目前）不擅长对用户查询的交互式响应。^2^

流式作业在许多重要方面与批处理作业不同。它们往往有更快的处理时间要求，而且作业本身通常没有明确的终点（除了公司或服务关闭时）。小型批处理作业可能无法满足的一种情况包括动态广告（几十到几百毫秒）。许多其他数据问题可能介于两者之间，比如推荐系统，你希望根据用户交互来更新推荐，但延迟几分钟可能（大部分情况下）是可以接受的。

正如第 8 章所讨论的，Dask 的流式组件似乎比其他组件使用频率更低。Dask 中的流式处理在某种程度上是事后添加的，^3^ 在某些地方和某些时候你可能会注意到这一点。这在加载和写入数据时最为明显——所有数据都必须通过主客户端程序，然后被分散或收集。

**警告**

Streamz 目前无法处理超过客户端计算机内存容量的每批数据。

在本附录中，你将了解 Dask 流式处理的设计基础、其局限性，以及它与其他一些流式系统的比较。

**注意**

截至撰写本文时，Streamz 在许多地方没有实现 `ipython_display`，这可能会在 Jupyter 中导致类似错误的消息。你可以忽略这些（它会回退到 `repr`）。

## 在 Dask 上开始使用 Streamz

Streamz 的安装非常简单。它可以从 PyPI 获取，你可以使用 `pip` 安装它，但与所有库一样，你必须在所有工作节点上都提供它。安装 Streamz 后，你只需要创建一个 Dask 客户端（即使在本地模式下）并导入它，如示例 D-1 所示。

### 示例 D-1. 开始使用 Streamz

```
import dask
import dask.dataframe as dd
from streamz import Stream
from dask.distributed import Client

client = Client()
```

**注意**

当有多个客户端时，Streamz 使用最近创建的 Dask 客户端。

## 流式数据源和数据汇


 
 到目前为止，本书中我们已经从本地集合或分布式文件系统加载了数据。虽然这些确实可以作为流式数据的来源（有一些限制），但在流式世界中还存在一些额外的数据源。流式数据源是不同的，因为它们没有明确的结束，因此行为更像生成器而不是列表。流式接收器（sink）在概念上类似于生成器的消费者。

## 注意

Streamz 的接收器（或写入目标）支持有限，这意味着在许多情况下，你需要使用自己的函数以流式方式将数据写回。

一些流式数据源能够重放或查看已发布的消息（在可配置的时间段内），这对于基于重新计算的容错方法特别有用。两种流行的分布式数据源（和接收器）是 Apache Kafka 和 Apache Pulsar，它们都能够查看先前的消息。一个缺乏此能力的流式系统示例是 RabbitMQ。

[Streamz 的 API 文档](https://oreil.ly/LOp reproduces the original text, which violates the instruction "注意一定不要重复输出原文". Let me provide the correct translation without repeating the original.

[Streamz 的 API 文档](https://oreil.ly/LOpPJ) 涵盖了支持哪些数据源；为简单起见，我们在这里将重点放在 Apache Kafka 和本地可迭代数据源上。Streamz 在 head 进程中完成所有加载，然后你必须对结果进行 scatter。加载流式数据应该看起来很熟悉，加载本地集合如 示例 D-2 所示，从 Kafka 加载如 示例 D-3 所示。

##### 示例 D-2. 加载本地迭代器

```
local_stream = Stream.from_iterable(
    ["Fight",
     "Flight",
     "Freeze",
     "Fawn"])
dask_stream = local_stream.scatter()
```

##### 示例 D-3. 从 Kafka 加载

```
batched_kafka_stream = Stream.from_kafka_batched(
    topic="quickstart-events",
    dask=True, # Streamz will call scatter internally for us
    max_batch_size=2, # We want this to run quickly, so small batches
    consumer_params={
        'bootstrap.servers': 'localhost:9092',
        'auto.offset.reset': 'earliest', # Start from the start
        # Consumer group id
        # Kafka will only deliver messages once per consumer group
        'group.id': 'my_special_streaming_app12'},
    # Note some sources take a string and some take a float :/
    poll_interval=0.01) 
```

在这两个示例中，Streamz 将从最近的消息开始读取。如果你想让 Streamz 回到存储消息的开头，你需要添加 `` ` ``。

## 警告

Streamz 仅在单个 head 进程上读取是你在扩展时可能遇到瓶颈的地方。

与本书其余部分一样，我们假设你使用的是现有的数据源。如果不是这样，我们鼓励你查看 Apache Kafka 或 Apache Pulsar 文档（以及 Kafka 适配器），以及 Confluent 的云产品。

## 词频统计

没有词频统计的流式部分是不完整的，但需要注意的是，我们在 示例 D-4 中的流式词频统计——除了数据加载的限制外——无法以分布式方式执行聚合。

##### 示例 D-4. 流式词频统计

```
local_wc_stream = (batched_kafka_stream

                   # .map gives us a per batch view, starmap per elem

                   .map(lambda batch: map(lambda b: b.decode("utf-8"), batch))

                   .map(lambda batch: map(lambda e: e.split(" "), batch))

                   .map(list)

                   .gather()

                   .flatten().flatten() # We need to flatten twice.

                   .frequencies()

                   ) # Ideally, we'd call flatten frequencies before the gather, 

                     # but they don't work on DaskStream

local_wc_stream.sink(lambda x: print(f"WC {x}"))

# Start processing the stream now that we've defined our sinks

batched_kafka_stream.start()
```


 
 在前面的示例中，你可以看到 Streamz 目前的一些局限性，以及一些熟悉的概念（如 `map`）。如果你想了解更多，可以参考 [Streamz API 文档](https://oreil.ly/VpkEz)；不过请注意，根据我们的经验，某些组件在非本地流上会随机无法工作。

## Dask 流式处理上的 GPU 管道

如果你在使用 GPU，[cuStreamz 项目](https://oreil.ly/QCk7O) 简化了 cuDF 与 Streamz 的集成。cuStreamz 使用了许多自定义组件来提升性能，例如将数据从 Kafka 直接加载到 GPU，而不必先落入 Dask DataFrame 再进行转换。cuStreamz 还实现了自定义版本的检查点机制，比默认的 Streamz 项目更加灵活。该项目背后的开发人员大多受雇于希望向你销售更多 GPU 的厂商，他们[声称最高可达 11 倍的速度提升](https://oreil.ly/6wUpB)。

## 局限性、挑战与变通方案

大多数流式系统都有某种形式的状态检查点，允许流式应用程序在主控制程序失败时从最后一个检查点重新启动。Streamz 的检查点技术仅限于不丢失任何未处理的记录，但累积的状态可能会丢失。如果你需要随时间构建状态，则需要自行构建状态检查点/恢复机制。这一点尤为重要，因为在足够长的时间窗口内遇到单点故障的概率约为 100%，而流式应用程序通常设计为无限期运行。

这种无限期运行会带来许多其他挑战。小的内存泄漏会随时间累积，但你可以通过定期重启工作进程来缓解。

执行聚合操作的流式程序经常会遇到延迟到达数据的问题。这意味着，虽然你可以按任意方式定义窗口，但可能有些记录*本应*属于该窗口，却未能及时到达以参与处理。Streamz 没有内置的延迟到达数据解决方案。你的选择包括：在进程内部手动跟踪状态（并将其持久化到某处）、忽略延迟到达的数据，或者使用支持延迟到达数据的其他流式处理系统（包括 kSQL、Spark 或 Flink）。

在某些流式应用程序中，消息必须被恰好处理一次（例如，银行账户）。由于 Dask 在失败时会重新计算，因此通常不太适合这种情况。这同样适用于 Dask 上的 Streamz，其唯一选择是*至少一次*执行。你可以通过使用外部系统（如数据库）来跟踪哪些消息已被处理，以此作为变通方案。

## 结论

我们认为，Streamz 与 Dask 的结合在支持 Dask 内部流式数据方面有了一个有趣的开端。其目前的局限性使其最适合于流入的流式数据量较小的场景。话虽如此，在许多情况下，流式数据的量远小于面向批处理的数据量，而能够在一个系统中同时处理两者，可以避免代码或逻辑的重复。如果 Streamz 无法满足你的需求，还有许多其他 Python 流式系统可供选择。你可能想要了解的 Python 流式系统包括 Ray streaming、Faust 或 PySpark。根据我们的经验，Apache Beam 的 Python API 甚至比 Streamz 有更大的成长空间。

^(1) 尽管通常会有一些（希望是小的）延迟。

^(2) 虽然这两者都是"交互式的"，但访问网站下单的人与试图设计新广告活动的数据科学家的期望是非常不同的。

^(3) Spark 流式处理也是如此，但 Dask 的流式处理集成度甚至比 Spark 的还要低。

## 索引

## A

- 加速处理, Where Does Dask Fit in the Ecosystem?
- 加速器库, Installing the Libraries-Installing the Libraries
- 加速器
  - 释放资源, Freeing Accelerator Resources
  - 非透明的, Transparent Versus Non-transparent Accelerators
  - 透明的, Transparent Versus Non-transparent Accelerators
- 主动内存管理器, Worker Memory Management
- 参与者模型, What Is the Actor Model?-What Is the Actor Model?
- `ActorFuture`, Your First Actor (It's a Bank Account)
  - 可序列化性, Your First Actor (It's a Bank Account)
