 
 ![](img/cover.png)

![](img/cover.png)

# 使用 Dask 扩展 Python

作者：Holden Karau 和 Mika Kimmins

版权所有 © 2023 Holden Karau 和 Mika Kimmins。保留所有权利。

在美国印刷出版。

由 O'Reilly Media, Inc. 出版，地址 Sebastopol, CA 95472，Gravenstein Highway North 1005 号。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数图书也提供在线版本（[*http://oreilly.com*](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 *corporate@oreilly.com*。

* 策划编辑：Nicole Butterfield
* 开发编辑：Virginia Wilson
* 生产编辑：Gregory Hyman
* 内页设计：David Futato
* 封面设计：Karen Montgomery
* 插图：Kate Dullea
* 2023 年 7 月：第一版

## 早期版本修订历史

* 2022-03-09：第一版发布
* 2022-08-18：第二版发布
* 2022-10-06：第三版发布
* 2022-11-22：第四版发布
* 2023-01-23：第五版发布
* 2023-03-27：第六版发布
* 2023-06-09：第七版发布

有关发布详情，请参见 [*http://oreilly.com/catalog/errata.csp?isbn=9781098119874*](http://oreilly.com/catalog/errata.csp?isbn=9781098119874)。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Scaling Python with Dask*、封面图片以及相关商业外观均为 O'Reilly Media, Inc. 的商标。

本作品中表达的观点属于作者，不代表出版商的观点。尽管出版商和作者已本着善意努力确保本作品中包含的信息和说明准确无误，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本作品而造成的损害责任。使用本作品中包含的信息和说明的风险由您自行承担。如果本作品包含或描述的任何代码示例或其他技术受开源许可证或他人的知识产权约束，您有责任确保您的使用符合此类许可证和/或权利。

978-1-098-11987-4

[LSI]

## 前言

我们为熟悉 Python 和 `pandas` 的数据科学家和数据工程师编写了本书，帮助他们处理超出当前工具能力范围的大规模问题。当前的 `PySpark` 用户会发现部分内容与他们现有的 `PySpark` 知识有所重叠，但我们希望他们仍然能从中获益，而不仅仅是为了摆脱 JVM。

如果您不熟悉 Python，O'Reilly 有一些优秀的图书可供参考，包括 [*Learning Python*](https://learning.oreilly.com/library/view/learning-python-5th/9781449355722) 和 [*Python for Data Analysis*](https://learning.oreilly.com/library/view/python-for-data/9781098104023)。如果您和您的团队更倾向于使用 JVM 语言（如 Java 或 Scala），尽管我们有些偏见，但我们仍鼓励您了解 Apache Spark，以及 [*Learning Spark*](https://learning.oreilly.com/library/view/learning-spark-2nd/9781492050032)（O'Reilly）和 [*High Performance Spark*](https://learning.oreilly.com/library/view/high-performance-spark/9781098145842)（O'Reilly）。

本书主要聚焦于数据科学及相关任务，因为在我们的观点中，这是 `Dask` 最擅长的领域。如果您遇到更通用的问题，而 `Dask` 似乎不太适合，我们（再次带着一点偏见）鼓励您查看 [*Scaling Python with Ray*](https://learning.oreilly.com/library/view/scaling-python-with/9781098118792)（O'Reilly），该书对数据科学的关注较少。

## 关于责任的说明

俗话说，能力越大，责任越大。`Dask` 及类似工具使您能够处理更多数据并构建更复杂的模型。重要的是不要过于兴奋，不要为了收集数据而收集数据，停下来问问自己，在模型中加入一个新字段是否可能带来一些无意的现实世界影响。您不必费力搜索就能找到善意工程师和数据科学家意外构建出造成破坏性影响的模型或工具的故事，例如增加对少数群体的审计、基于性别歧视的招聘算法，或者更微妙的事情如词嵌入中的偏见。请牢记这一点来使用您新获得的能力，因为没有人想因为错误的原因出现在教科书中。

## 本书使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

###### 提示

此元素表示提示或建议。

###### 注意

此元素表示一般性注释。

## 警告

此元素表示警告或注意事项。

## 许可

一旦以印刷形式出版，并排除 O'Reilly 的独特设计元素（即封面艺术、设计格式、"外观和感觉"）或 O'Reilly 的商标、服务标记和商号，本书可在知识共享署名-非商业性使用-禁止演绎 4.0 国际公共许可证下使用。我们要感谢 O'Reilly 允许我们在知识共享许可下提供本书，并希望您选择通过购买本书的多本副本（作为即将到来的任何节日的绝佳礼物）来支持本书（和我们）。

## 使用代码示例

[Scaling Python ML Github](https://github.com/scalingpythonml/scalingpythonml) 包含本书的大部分示例。它们主要在 `dask` 目录下，但更专业的部分（如跨平台 CUDA 容器）在单独的顶级目录中。

如果您有技术问题或在使用代码示例时遇到问题，请发送电子邮件至 *support@oreilly.com*。

本书旨在帮助您完成工作。一般来说，如果本书提供了示例代码，您可以在您的程序和文档中使用它。除非您要复制大量代码，否则无需联系我们获取许可。例如，编写一个使用本书中几个代码片段的程序不需要许可。销售或分发 O'Reilly 图书中的示例需要许可。通过引用本书并引用示例代码来回答问题不需要许可。将本书中的大量示例代码纳入您产品的文档需要许可。

我们感谢署名，但通常不要求。署名通常包括书名、作者、出版商和 ISBN。例如："*Scaling Python with Dask* by Holden Karau and Mika Kimmins (O'Reilly). Copyright 2023 Holden Karau and Mika Kimmins, 978-1-098-11987-4."

如果您认为您对代码示例的使用超出了合理使用或上述许可范围，请随时通过 *permissions@oreilly.com* 联系我们。

## O'Reilly 在线学习

###### 注意

40 多年来，[*O'Reilly Media*](https://oreilly.com) 一直提供技术和商业培训、知识和见解，帮助公司取得成功。

我们独特的专家和创新者网络通过图书、文章和我们的在线学习平台分享他们的知识和专业技能。O'Reilly 的在线学习平台让您按需访问实时培训课程、深入学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频。如需更多信息，请访问 [*https://oreilly.com*](https://oreilly.com)。

## 如何联系我们


 
请将关于本书的评论和问题发送给出版商：

*   O'Reilly Media, Inc.
*   1005 Gravenstein Highway North
*   Sebastopol, CA 95472
*   800-889-8969（美国或加拿大境内）
*   707-829-7019（国际或本地）
*   707-829-0104（传真）
*   support@oreilly.com
*   [`www.oreilly.com/about/contact.html`](https://www.oreilly.com/about/contact.html)

我们为本书建立了一个网页，上面列出了勘误、示例以及任何附加信息。你可以通过以下链接访问该页面：[`oreil.ly/scaling-python-dask`](https://oreil.ly/scaling-python-dask)。

关于我们书籍和课程的新闻与信息，请访问 [`oreilly.com`](https://oreilly.com)。

在 LinkedIn 上找到我们：[`linkedin.com/company/oreilly-media`](https://linkedin.com/company/oreilly-media)

在 Twitter 上关注我们：[`twitter.com/oreillymedia`](https://twitter.com/oreillymedia)

在 YouTube 上观看我们：[`youtube.com/oreillymedia`](https://youtube.com/oreillymedia)

## 致谢

这本书由两位生活在美国的跨性别移民撰写，在这个四面楚歌的时代。我们选择将这本书献给那些以各种方式、无论大小为更公正的世界而奋斗的人们，谢谢你们。对所有我们失去或未能遇见的人，我们想念你们。对那些我们尚未遇见的人，我们期待与你们相遇。

如果没有它所依托的社区，这本书将不会存在。从 Dask 社区到 PyData 社区，谢谢你们。感谢所有早期读者和审阅者的贡献和指导。这些审阅者包括 Ruben Berenguel、Tom Drabas、Adam Breindel、Kevin Kho、John Iannone、Joseph Gnanaprakasam、Jess Males 等等。特别感谢 Ann Spencer 审阅了最终成为本书和《Scaling Python with Ray》的早期提案。任何遗留的错误完全是我们自己的责任，有时甚至是违背审阅者建议的。¹

Holden 还要感谢她的妻子和伴侣们包容她长时间泡在浴缸里写作。特别感谢 Timbit 守护这个家，并且总体上给了 Holden 起床的理由（尽管对她来说往往有点太早了）。

![spwd 00in01](img/spwd_00in01.png)

Mika 还要额外感谢 Holden 的指导和帮助，并向她在哈佛数据科学系的同事们致敬，感谢他们为她提供无限量的免费咖啡。

¹ 我们有时固执得无可救药。

# 第 1 章. 什么是 Dask？

Dask 是一个用于 Python 并行计算计算的框架，规模可从单台机器的多核扩展到数千台机器的数据中心。它既有底层任务 API，也有更高级别的面向数据的 API。底层任务 API 为 Dask 与各种 Python 库的集成提供动力。拥有公开 API 使得围绕 Dask 的各种用例的工具生态系统得以成长。

Continuum Analytics，现称为 Anaconda Inc，发起了开源、DARPA 资助的 [BLAZE 项目](https://blaze.readthedocs.io/en/latest/index.html)，该项目已演变为 Dask。Continuum 参与开发了许多 Python 数据分析领域的重要库，甚至会议。Dask 仍然是一个开源项目，其大部分开发现在由 [Coiled](https://coiled.io/) 支持。

Dask 在分布式计算生态系统中是独一无二的，它集成了流行的数据科学、并行和科学计算库。Dask 对不同库的集成使开发者能够在规模上重用他们现有的大部分知识。你还可以经常以最小的改动重用部分代码。

## 为什么你需要 Dask？

Dask 简化了用 Python 编写的分析、机器学习和其他代码的扩展，¹ 使你能够处理更大、更复杂的数据和问题。Dask 旨在填补现有工具（如 `pandas` DataFrame 或 sci-kit 机器学习流水线）开始变得太慢（或无法成功 increasingly slow）的空间。虽然"大数据"这个词现在可能不如几年前流行，但问题的数据规模并没有变小，计算和模型的复杂性也没有降低。Dask 让你主要使用你已经习惯的现有接口（如 `pandas` 和 `multiprocessing`），同时超越单核甚至单台机器的规模。

> **注意**
> 
> 另一方面，如果你所有的数据都能放入笔记本电脑的内存中，并且你能在泡一杯你最喜欢的热饮之前完成分析，那么你可能还不需要 Dask。

## Dask 在生态系统中处于什么位置？

Dask 为多个传统上独立的工具提供可扩展性。它最常用于扩展 Python 数据库，如 `pandas` 和 `NumPy`。Dask extend 了现有的扩展工具，如 `multiprocessing`，使它们能够超越单台机器的当前限制，扩展到多核和多机器。以下简要介绍了生态系统的演变：

早期"大数据"查询
: `Apache Hadoop` 和 `Apache Hive`

后期"大数据"查询
: `Apache Flink` 和 `Apache Spark`

面向 DataFrame 的分布式工具
: `Koalas`、`Ray` 和 `Dask`

从抽象的角度来看，Dask 位于机器和集群管理工具之上，让你能够专注于 Python 代码，而不是机器间通信的复杂性：

可扩展的数据和机器学习工具
: `Hadoop`、`Hive`、`Flink`、`Spark`、`TensorFlow`、`Koalas`、`Ray`、`Dask` 等。

计算资源
: `Apache Hadoop YARN`、`Kubernetes`、`Amazon Web Services`、`Slurm Workload Manager` 等。

我们说一个问题是"计算密集型"的，如果限制因素不是数据量，而是我们对数据所做的工作。内存密集型问题是指计算不是限制因素，而是将所有数据存储在内存中的能力才是限制因素的问题。有些问题可能同时表现出"计算"和"内存"密集型的特征，大型深度学习问题通常就是这种情况。

多核（想想多线程）处理可以帮助解决"计算密集型"问题（直到机器核心数量的上限）。一般来说，多核处理无法帮助解决内存密集型问题，因为所有 CPU 对内存的访问是相似的。²

加速处理，如专用指令集或专用硬件如张量处理单元或图形处理单元，通常只对计算密集型问题有用。有时使用加速处理会引入内存密集型问题，因为加速计算可用的内存量可能小于"主"系统内存。

多机器处理对这两类问题都很重要，即"计算密集型"和"内存密集型"问题。由于机器中可获得的（负担得起的）核心数量是有限的， even if a problem is "only" compute bound at certain scales you will need to consider multi-machine processing. 更常见的是，内存密集型问题非常适合多机器扩展，因为 Dask 通常可以将数据拆分到不同的机器上。

Dask 同时具备多核和多机器扩展能力，让你能够按照最适合的方式扩展你的 Python 代码。

Dask 的大部分威力来自于构建在其上的工具和库，它们融入数据处理生态系统的各个部分（如 `BlazingSQL`）。你的背景和兴趣自然会塑造你最初如何看待 Dask，因此在以下小节中，我将简要讨论如何将 Dask 用于不同类型的问题，以及它与一些现有工具的比较。

### 大数据


 
与许多替代方案相比，Dask 具有更好的 Python 库集成和更低的任务开销。Apache Spark（及其 Python 伴侣 PySpark）是最受欢迎的大数据工具之一。现有的大数据工具（如 PySpark）拥有更多的数据源和优化器（如谓词下推），但每个任务的开销更高。Dask 的低开销主要是因为 Python 大数据生态系统的其余部分主要构建在 Java 虚拟机（JVM) 之上。这些工具具有查询优化器等高级功能，但代价是在 JVM 和 Python 之间复制数据。

与许多其他传统大数据工具（如 Spark、Hadoop 等）不同，Dask 将本地模式视为一等公民。传统的大数据生态系统侧重于将本地模式用于测试，而 Dask 则专注于在单节点上运行时具有良好的性能。

另一个显著的文化差异来自打包方式，许多"大数据"项目将所有内容打包在一起（例如，Spark SQL、Spark Kubernetes 等一起发布）。Dask 采取更模块化的方法，其组件遵循各自的开发和发布节奏。Dask 的方法可以更快地迭代，代价是库之间偶尔会出现不兼容。

### 数据科学

数据科学生态系统中最受欢迎的 Python 库之一是 `pandas`。Apache Spark（及其 Python 伴侣 PySpark）也是最受欢迎的分布式数据科学工具之一。它支持 Python 和 JVM 语言。Spark 对 DataFrame 的首次尝试更接近 SQL，而不是你可能认为的 DataFrame。虽然 Spark 已经开始通过 [Koalas 项目](https://koalas.readthedocs.io/en/latest/)集成 pandas 支持，但在我看来，Dask 对数据科学库 API 的支持是最好的之一。^(3) 除了 `pandas` 的 API 之外，Dask 还支持扩展 `NumPy`、`scikit-learn` 和其他数据科学工具。

> **Note**
>
> Dask 可以扩展以支持 `NumPy` 和 `pandas` 之外的数据类型，这就是通过 [cuDF](https://github.com/rapidsai/cudf) 实现 GPU 支持的方式。

### 并行到分布式 Python

并行 Python 涵盖了从 `multiprocessing` 到 `Celery` 的广泛工具。^(4) Dask 使您能够指定任意的依赖关系图并并行执行它们。在底层，这种执行可以由单台机器（使用线程或进程）支持，也可以分布在多个工作节点上。

> **Note**
>
> 许多大数据工具都有类似的低级任务 API，但它们是内部的，不对外暴露供我们使用，也没有针对故障进行保护。

### Dask 社区库

Dask 的真正威力来自于围绕它构建的生态系统。不同的库构建在 Dask 之上，使您能够在同一框架中使用多种工具。这些社区库之所以强大，部分原因在于低级和高级 API 的组合，这些 API 不仅仅适用于第一方开发。

#### 加速 Python

您可以通过几种不同的方式加速 Python，从代码生成（如 `Numba`）到用于特殊硬件的库，如 NVidia 的 `CUDA`（以及 `cuDF` 等包装器）、AMD 的 ROCm 和 Intel 的 `MKL` 库。

Dask 本身不是用于加速 Python 的库，但您可以将其与加速 Python 工具结合使用。为了便于使用，一些社区项目将加速工具与 Dask 集成，如 `cuDF` 和 `dask-cuda`。在使用加速 Python 工具与 Dask 时，您需要小心构建代码结构以避免序列化错误（参见 "Serialization and Pickling"）。

#### SQL 引擎

Dask 本身没有 SQL 引擎；然而，[FugueSQL](https://fugue-tutorials.readthedocs.io/tutorials/fugue_sql/index.html)、[dask-sql](https://dask-sql.readthedocs.io/en/latest/) 和 [BlazingSQL](https://github.com/BlazingDB/blazingsql) 使用 Dask 提供分布式 SQL 引擎。^(5) `dask-sql` 使用流行的 Apache Calcite 项目，该项目为许多其他 SQL 引擎提供支持。`BlazingSQL` 将 Dask DataFrame 扩展为支持 GPU 操作的 DataFrame。`cuDF` DataFrame 具有稍有不同的表示形式。Apache Arrow 使得将 Dask DataFrame 转换为 `cuDF` 以及反向转换变得简单直接 WY。

> **Tip**
>
> `dask-sql` 可以从 Dask 无法读取的 Hadoop 生态系统部分读取数据（例如 Hive）。

#### 工作流调度

如上所述，您可以在 Dask 中指定任意图，如果您愿意，可以使用 Dask 本身编写工作流。您可以调用系统命令并解析其结果 Kris 结果，但仅仅因为您能做某事并不意味着它会有趣或简单。

大数据生态系统中工作流调度的家喻户晓的名字^(6) 是 Apache Airflow。虽然 Airflow 拥有出色的操作符集合，可以轻松表达复杂的任务类型，但它以难以扩展而臭名昭著。^(7) Dask 可用于运行 [Airflow 任务](https://airflow.apache.org/docs/apache-airflow/1.10.1/howto/executor/use-dask.html)。或者，它可以用作其他任务调度系统（如 [Prefect](https://github.com/prefecthq/prefect)）的后端。Prefect 旨在将类似 Airflow 的功能引入 Dask，并带有大型预定义任务库。由于 `prefect` 从一开始就使用 Dask 作为执行后端，因此它比 Dask 上的 Airflow 具有更紧密的集成和更低的开销。

> **Note**
>
> 很少有工具涵盖所有相同的领域，最相似的工具是 `Ray`。Dask 和 `Ray` 都暴露 Python API，并在需要时提供底层扩展。有一个 [GitHub issue](https://github.com/ray-project/ray/issues/642)，两个系统的创建者在其中比较了它们的相似之处和不同之处。从系统的角度来看，`Ray` 和 Dask 之间最大的区别是状态处理、容错以及集中式与分布式调度。`Ray` 将其更多逻辑实现在 C++ 中，这可以带来性能优势，但也更难阅读。从用户的角度来看，Dask 更注重数据科学，而 `Ray` 强调分布式状态和 actor 支持。Dask 可以使用 `Ray` 作为调度后端。^(8)

## Dask 不是什么

虽然 Dask 功能众多，但它不是一根魔杖，您不能挥一挥就让代码变快。在某些地方，Dask 具有高度兼容的即插即用 API，但误用它们可能导致执行速度变慢。Dask 不是代码重写或 JIT 工具，相反，Dask 允许您扩展这些工具以在集群上运行。Dask 专注于 Python，可能不是扩展与 Python 集成不紧密的语言（如 Go）的合适工具。Dask 没有内置的目录支持（例如 Hive 或 Iceberg），因此从存储在其中的表读取和写入数据可能会带来挑战。

## 结论

Dask 是扩展分析 Python 代码的可能选择之一。它涵盖了各种部署选项（从单台计算机上的多个核心到数据中心）。与类似领域的许多其他工具相比，Dask 采取模块化的方法，这意味着花时间了解其周围的生态系统和库至关重要。扩展软件的正确选择取决于您的代码、生态系统、数据消费者和项目的数据源。我希望我已经说服您值得花点时间尝试一下 Dask，这将在下一章中进行。

^(1) 并非 `所有` Python 代码；例如，Dask 不是扩展 Web 服务器的好选择（从 Web 套接字需求来看，它非常有状态）。

^(2) 非统一内存访问 (NUMA) 系统除外。


 
 ^(3) 当然，观点因人而异。参见例如[《单节点处理 — Spark、Dask、Pandas、Modin、Koalas 第一卷》](https://tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c)、[《基准测试：Koalas (PySpark) 与 Dask》](https://databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.html)以及[《Spark 与 Dask 与 Ray》](https://coiled.io/blog/dask-as-a-spark-replacement/)。

^(4) `Celery` 常用于后台作业管理，它是一个异步任务队列，也可以拆分和分发工作/交付，但它比 Dask 更底层，不具备 Dask 那样的高级便利性。

^(5) `Blazing SQL` 不再是 Flintstone，尽管其概念很有趣，并可能在其他项目中找到生机。

^(6) 假设是一个相当极客的家庭。

^(7) 每小时一千个任务需要大量的调优和人工考量；参见[《将 Airflow 扩展到每小时 1000 个任务》](https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec)。

^(8) 或者换个角度，`Ray` 能够使用 `Dask` 来提供数据科学功能。

# 第 2 章 Dask 入门

我们很高兴你决定通过尝试来探索 Dask 是否适合你。在本章中，我们将重点介绍如何在本地模式下开始使用 Dask。利用这一点，我们将探索一些更直接的并行计算任务（包括大家最喜欢的，词频统计 :p）。

## 本地安装 Dask

本地安装 Dask 相当简单。如果你想开始在多台机器上运行，通常从 `conda` 环境（或 `virtualenv`）开始会更容易。这让你可以通过运行 `pip freeze` 来弄清楚你依赖哪些包，以便在需要扩展时确保它们都在所有工作节点上。

虽然你可以直接 `pip install -U dask`，但我更喜欢使用 `conda` 环境，因为这样可以更容易地将 Python 版本与集群上的版本匹配，从而让我可以直接将本地机器连接到集群。^(1) 如果你的机器上没有 `conda`，[Miniforge](https://github.com/conda-forge/miniforge/releases) 是在多个平台上快速安装 `conda` 的好方法。在新的 `conda` 环境中安装 Dask 如示例 2-1 所示。

### 示例 2-1. 在新的 conda 环境中安装 Dask

```
conda create -n dask python=3.8.6  mamba -y
conda activate dask
mamba install --yes python==3.8.6 cytoolz dask==2021.7.0 numpy pandas==1.3.0 beautifulsoup4 requests
```

这里我们安装特定版本的 Dask，而不是"仅仅"最新的。如果你计划稍后连接到集群，选择与集群上安装的相同版本的 Dask 会很有用。

###### 注意

你不必在本地安装 Dask，尽管你可能会想要这样做。有一个[带有 dask 的 binderhub 示例](https://mybinder.org/v2/gh/dask/dask-examples/main?urlpath=lab)，以及分布式选项，包括[来自 Dask 创建者的一个](https://cloud.coiled.io/) *(译者注：原文如此)*，你可以用来运行 Dask，还有其他提供商如 [Saturncloud](https://saturncloud.io/)。尽管如此，我还是建议即使最终使用这些服务，也要在本地安装 Dask。

## Hello Worlds

现在你已经本地安装了 Dask，是时候尝试通过各种 API 提供的"Hello World"版本了。启动 Dask 有许多不同的选项。目前，你应该使用 `LocalCluster`，如示例 2-2 所示。

### 示例 2-2. 使用 LocalCluster 启动 Dask

```
import dask
from dask.distributed import Client
client = Client() # 这里我们可以指定一个集群，默认为本地模式
```

#### 任务 Hello World

Dask 的核心构建块之一是 `dask.delayed`，它允许你以并行且可选分布式的方式运行函数。当你用 `dask.delayed` 包装一个函数并调用它时，你会得到一个"延迟"对象，代表期望的计算。当你创建延迟对象时，Dask 只是在记录你可能想要它做什么。就像一个懒惰的青少年，你需要明确指示。你可以用 `dask.submit` 强制 Dask 开始计算值，这会生成一个"future"。你可以使用 `dask.compute` 来同时开始计算延迟对象和 future，并返回它们的值。^(2)

##### 睡眠任务

虽然是人为的，但一个简单的方法来观察性能差异是编写一个故意放慢的函数，比如调用 `sleep` 的 `slow_task`。然后你可以通过在有和没有 `dask.delayed` 的情况下将该函数映射到几个元素上来比较 Dask 与"普通" Python 的性能，如下所示：

```
import timeit

def slow_task(x):
    import time
    time.sleep(2) # 做一些科学/业务的事情
    return x

things = range(10)

very_slow_result = map(slow_task, things)
slowish_result = map(dask.delayed(slow_task), things)

slow_time = timeit.timeit(lambda: list(very_slow_result), number=1)
fast_time = timeit.timeit(lambda: list(dask.compute(*slowish_result)), number=1)
print("In sequence {}, in parallel {}".format(slow_time, fast_time))
```

当我运行上面的示例时，我得到 `In sequence 20.01662155520171, in parallel 6.259156636893749`，这表明 Dask 可以并行运行一些任务，但不是全部。^(3)

##### 嵌套任务

`dask.delayed` 的一个巧妙之处在于，你可以在其他任务内部启动任务。^(4) 一个直接的真实世界例子是网络爬虫，当你访问一个网页时，你想获取该页面上的所有链接：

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
            return links # 基本情况
        soup = BeautifulSoup(f.text, 'html.parser')
        c = 0
        for link in soup.find_all('a'):
            if "href" in link:
                c = c + 1
                link_futures += crawl(link["href"], depth=(depth+1), maxdepth=maxdepth)
                # 不要分支太多，我们还在本地模式，而且网络很大
                if c > maxlinks:
                    break
        for r in dask.compute(link_futures):
            links += r
        return links
    except requests.exceptions.InvalidSchema:
        return [] # 跳过非网页链接

dask.compute(crawl("http://holdenkarau.com/"))
```

###### 注意

实际上，在幕后仍然涉及一些中央协调（包括调度器），但能够以这种嵌套方式编写代码的自由是相当强大的。

我们在"任务依赖"中介绍了其他类型的任务依赖。

#### 分布式集合

除了底层任务 API 之外，Dask 还有分布式集合。这些集合使你能够处理太大而无法放入单台机器的数据，并自然地在其上分布工作，这被称为"数据并行"。Dask 有一个称为"bag"的无序集合，以及一个称为"array"的有序集合。Dask array 旨在实现部分 `ndarray` 接口，而 bag 更侧重于函数式编程（例如 `map` 和 `filter` 之类的东西）。你可以从文件加载 Dask 集合，获取本地集合并分发它们，或者获取 `dask.delayed` 任务的结果并将它们转换为集合。


 
在分布式集合中，Dask 使用分区（partitions）来分割数据。分区用于降低调度成本，相比对单个行进行操作而言，这在"分区/分块集合"中有更详细的介绍。

## Dask 数组

Dask 数组允许你处理超出单台计算机内存甚至磁盘容量的数据。许多标准的 numpy 操作都开箱即用，包括平均值和标准差等聚合操作。Dask 数组中的 `from_array` 函数将本地类数组集合转换为分布式集合。示例 2-3 展示了如何从本地数组创建分布式数组，然后计算平均值。

#### 示例 2-3. 创建分布式数组并计算平均值

```
import dask.array as da
distributed_array = da.from_array(list(range(0, 1000)))
avg = dask.compute(da.average(distributed_array))
```

与所有分布式集合一样，在 Dask 数组中昂贵的操作与在本地数组中昂贵的操作并不相同。在下一章中，你将了解更多关于 Dask 数组的实现方式，并希望能更好地理解它们的性能。

从本地集合创建分布式集合有一个限制，即初始集合必须能够放入单台计算机中。你可能会问自己"何必多此一举？"，但这仍然有几个好处。其中一些是并行操作，另一个是与较小的集合进行连接 ffcddff1-9f9c-4e9b-8f1d-8e9f1d8e9f1d
与较大的集合，以及从小变大的集合，比如网络爬虫。我将在后面的章节中介绍如何将更大的集合加载到 Dask 中。

### Dask Bag 和词频统计

Dask Bag 实现了比 Dask 数组更多的函数式编程接口。大数据的"Hello World"是词频统计，这用函数式编程接口更容易实现。由于你已经创建了爬虫函数，你可以使用 示例 2-4 中的 `from_delayed` 函数将其输出转换为 Dask bag。

#### 示例 2-4. 将爬虫函数的输出转换为 Dask bag

```
import dask.bag as db
githubs = ["https://github.com/scalingpythonml/scalingpythonml", "https://github.com/dask/distributed"]
initial_bag = db.from_delayed(map(crawl, githubs))
```

现在你已经有了一个 Dask bag 集合，你可以在其基础上构建大家最喜欢的"词频统计"示例。第一步是将文本 bag 转换为单词 bag，你可以使用 `map` 来实现（示例 2-5）。一旦有了单词 bag，你可以使用 Dask 内置的 `frequency` 方法（示例 2-6），或者使用函数式转换编写自己的 `frequency` 方法（示例 2-7）。

#### 示例 2-5. 将文本 bag 转换为单词 bag

```
words_bag = initial_bag.map(lambda url_contents: url_contents[1].split(" ")).flatten()
```

#### 示例 2-6. Dask 内置的 `frequency` 方法

```
dask.compute(words_bag.frequencies())
```

#### 示例 2-7. 使用函数式转换编写自定义的 `frequency` 方法

```
def make_word_tuple(w):
    return (w, 1)

def get_word(word_count):
    return word_count[0]

def sum_word_counts(wc1, wc2):
    return (wc1[0], wc1[1] + wc2[1])

word_count = words_bag.map(make_word_tuple).foldby(get_word, sum_word_counts)
```

在 Dask bag 上，`foldby`、`frequency` 和许多其他归约操作返回单分区的 bag，这意味着归约后的数据需要能放入单台计算机中。Dask DataFrame 以不同的方式处理归约操作，没有同样的限制。

### Dask DataFrame（Pandas/人们对大数据的期望）

Pandas 是最受欢迎的 Python 数据库之一，Dask 有一个 DataFrame 库实现了大部分 pandas API。得益于 Python 的鸭子类型，你通常可以用 Dask 的分布式 DataFrame 库替代 pandas。并非所有 API 都能完全以相同的方式工作，有些部分尚未实现，因此请确保你有良好的测试覆盖。

**警告**

你对 pandas 中什么慢什么快的直觉并不能直接套用。我们将在"Dask DataFrames"中进一步探讨这一点。

为了说明如何使用 Dask DataFrame，我们将重新制作上一节的词频统计示例，使用 Dask 的 DataFrame。与 Dask 的其他集合一样，你可以从本地集合、future 或分布式文件创建 Dask DataFrame。由于你已经创建了爬虫函数，你可以使用 示例 2-4 中的 `from_delayed` 函数将其输出转换为 Dask bag，就像我们之前做的那样。你可以使用 pandas API 如 `explode` 和 `value_counts`，而不是使用 `map` 和 `foldby`，如 示例 2-8 所示。

#### 示例 2-8. DataFrame 词频统计

```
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

## 总结

在本章中，你在本地机器上运行了 Dask，并浏览了 Dask 不同内置库的大多数"Hello World"（或入门）示例。后续章节将更详细地深入介绍这些不同的工具。

既然你已经在本地机器上运行了 Dask，如果你愿意，可以跳到 [Link to Come] 查看不同的部署机制。在大多数情况下，你可以在本地模式下运行示例，尽管有时会稍慢一些或规模较小。然而，下一章将探讨 Dask 的核心概念，其中一个（可选的）即将到来的示例既强调了 Dask 在多台机器上运行的优势，通常在集群上也更容易探索。如果你没有可用的集群，你可能希望使用 [MicroK8s](https://microk8s.io/) 等工具设置一个模拟集群。

^(1) 以这种方式部署 Dask 应用程序也有缺点，如 [Link to Come] 中所讨论的，但它可以是一种出色的调试技术。

^(2) 前提是它们能放入内存。

^(3) 当我在集群上运行此操作时，我得到更差的性能，因为与较小的延迟相比，将任务分发到远程计算机会产生开销。

^(4) 如果你来自 Apache Spark，这非常不同，因为只有驱动/头节点可以启动任务。

# 第 3 章. 了解 Dask 工作原理的足够知识

既然你已经用 Dask 运行了前几个任务，现在是时候了解一下幕后发生的事情了。根据你是在本地使用 Dask 还是以分布式方式使用，行为可能会有所不同。虽然 Dask 很好地抽象了在多个线程或服务器上运行的许多细节，但扎实掌握 Dask 的工作原理将帮助你更好地决定何时以及如何使用它。

## 执行后端

Dask 有许多不同的执行后端，但我认为最容易将它们分为两组：本地和分布式。使用本地后端时，你的规模受限于单台计算机的处理能力。本地后端还具有避免网络开销、更简单的库管理和美元成本等优势。^(1) Dask 的分布式后端有许多部署选项，包括集群管理器（Kubernetes 等）到类作业队列系统。

### 本地后端


 
Dask 的三种本地后端分别是单进程、多线程和多进程。单进程后端没有并行能力，主要用于验证问题是否由并发引起。多线程和多进程后端适用于数据量较小，或者复制数据的成本高于计算时间的问题。

###### 提示

如果你没有配置特定的本地后端，Dask 会根据你正在使用的库来选择后端。

本地多线程调度器能够避免序列化数据和进程间通信的开销。多线程后端适用于大部分计算发生在 Python 外部的原生代码中的任务。许多数值计算库都是如此，例如 `pandas` 和 `numpy`。如果你属于这种情况，可以将 Dask 配置为使用多线程，如示例 3-1 所示。

#### 示例 3-1. 配置 Dask 使用多线程

```
dask.config.set(scheduler='threads')
```

本地多进程后端比多线程有一些额外的开销，不过在 Unix 和类 Unix 系统上可以降低。多进程后端通过启动独立的进程来规避 Python 的全局解释器锁。启动新进程比启动新线程开销更大，而且 Dask 需要对在进程间移动的数据进行序列化。

#### 示例 3-2. 配置 Dask 使用多进程后端

```
dask.config.set(scheduler='processes')
```

如果你在 Unix 系统上运行，可以使用 `forkserver`，这将[降低启动每个 Python 解释器的开销](https://docs.python.org/3/library/multiprocessing.html#contexts-and-start-methods)。使用 forkserver 不会降低通信开销。

#### 示例 3-3. 配置 Dask 使用多进程 forkserver

```
dask.config.set({"multiprocessing.context": "forkserver", "scheduler": "processes"})
```

Dask 的本地后端是为性能而设计的，而不是用来测试你的代码是否能在分布式调度器上运行。要测试你的代码能否远程运行，你应该使用 Dask 的分布式调度器配合 `LocalCluster`。

### 分布式（Dask 客户端和调度器）

Dask 有一个分布式调度器后端，可以与多种不同类型的集群通信，包括 `LocalCluster`。每种集群类型都在其独立的库中支持，该库调度 Dask 客户端随后连接的调度器。Dask 分布式部署的不同类型之间的相似度高于不同的本地后端。

Dask `Client` 是你进入 Dask 分布式调度器的入口点。在[链接待补充]中，我们将使用 Dask 配合 Kubernetes 集群，如果你有其他类型的集群或想要了解更多细节，请参阅[链接待补充]。

#### 自动扩缩容

Dask 的一些集群后端（包括 Kubernetes）支持自动扩缩容，Dask 称之为"自适应部署"。自动扩缩容主要适用于共享集群资源的场景，或者在云提供商上运行时，底层资源按小时计费的情况。

#### Dask 客户端的重要限制

Dask 的客户端不是"容错"的，因此虽然 Dask 可以处理其工作节点的故障，但如果客户端与调度器之间的连接中断，你的应用将会失败。一种常见的解决方法是在与调度器相同的环境中调度客户端，尽管这确实在一定程度上降低了将客户端和调度器作为独立组件的优势。

#### 分布式集群中的库和依赖

Dask 之所以强大，部分原因在于其所处的 Python 生态系统。虽然 Dask 会对我们的代码进行 pickle 或序列化（参见"序列化和 Pickling"），并发送到工作节点，但这不包括我们所使用的库。要充分利用该生态系统，你需要能够使用额外的库。在探索阶段，随着需求的发现，在运行时安装包是很常见的。

`PipInstall` 工作节点插件接受一个包列表，并在所有工作节点的运行时安装它们。回顾之前的爬虫示例，要安装 `bs4`，你可以调用 `distributed.diagnostics.plugin.PipInstall(["bs4"])`。Dask 启动的任何新工作节点都需要等待该包安装完成。`PipInstall` 插件非常适合快速原型设计，当你正在发现需要哪些包时。你可以将 `PipInstall` 视为在笔记本中替代 `!pip install` 的方案，而不是使用虚拟环境。

为了避免每次启动新工作节点时安装包的缓慢，你应该尝试预先安装库。每个集群管理器（例如 YARN、Kubernetes、Coiled、Saturn 等）都有自己的依赖管理方式。这可以是运行时或设置时预先安装包。不同集群管理器的具体细节在[链接待补充]中介绍。

例如，在 Kubernetes 中，默认的启动脚本会摈查一些关键环境变量（`EXTRA_APT_PACKAGES`、`EXTRA_CONDA_PACKAGES` 和 `EXTRA_PIP_PACKAGES`）的存在，结合自定义的工作节点规格，可以在运行时添加依赖。其中一些（如 Coiled 和 Kubernetes）允许在构建工作节点镜像时添加依赖。另一些（如 YARN）则使用预分配的 conda/虚拟环境打包。

## 警告

在所有工作节点和客户端上安装相同版本的 Python 和库非常重要。库的不同版本可能导致完全失败或更微妙的数据正确性问题。

## Dask 的诊断用户界面

了解你的程序正在做什么时，首先应该查看的之一就是 Dask 的诊断 UI。该 UI 允许你查看 Dask 正在执行什么、工作线程/进程/计算机的数量、内存利用率信息等。如果你在本地运行 Dask，通常可以在 `http://localhost:8787` 找到该 UI。

如果你使用 Dask 客户端连接到集群，UI 将运行在调度器节点上。你可以从 `client.dashboard_link` 获取仪表盘的链接。

###### 提示

对于远程笔记本用户，调度器节点的主机名可能无法直接从你的计算机访问。一种选择是使用 jupyter 代理，例如我通过访问 `https://jupyter.pigscanfly.ca/user/holdenk/proxy/dask-jovyan-4c81d51e-3.jhub:8787/status` 来访问端点 `dask-jovyan-4c81d51e-3.jhub:8787/status`。

本章示例运行期间 Dask UI 的展示见图 3-1。

![spwd 0301](img/spwd_0301.png)

###### 图 3-1. Dask UI

该 UI 允许你查看 Dask 正在做什么、工作节点上存储了什么，以及探索执行图。我们将在"可视化"中更多地 revisit 执行图。

## 序列化和 Pickling

分布式和并行系统依赖序列化（在 Python 中有时称为 pickling）来在进程之间共享数据和函数/代码。Dask 使用多种序列化技术来匹配用例，并在默认方案无法满足需求时提供按类扩展的钩子。

`Cloudpickle` 在 Dask 中序列化函数和通用 Python 类型。大多数 Python 代码不依赖序列化函数，但集群计算通常需要。`Cloudpickle` 是一个为集群计算设计的项目，能够比 Python 内置的 `pickle` 序列化和反序列化更多的函数。

## 警告


 
Dask 拥有扩展序列化的固有能力，但注册表方法不会自动发送到工作节点，而且也并非总是被使用。^(6)

Dask 对 `numpy` 数组、`sparse` 和 `cupy` 有内置的特殊处理。这些序列化方式通常比默认序列化器更节省空间。当你创建一个包含上述类型之一且不需要任何特殊初始化的类时，应当从 `dask.distributed.protocol` 调用 `register_generic(YourClass)`，以利用 Dask 的特殊处理。

如果你有一个无法序列化的类，如示例 3-4 所示，你可以对其进行包装以添加序列化函数，如示例 3-5 所示。

#### 示例 3-4. Dask 序列化失败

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

#### 示例 3-5. 自定义序列化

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

如果你控制原始类，也可以直接添加 `getstate` / `setstate` 方法，而不必像上面那样进行包装。

###### 注意

Dask 会自动尝试压缩序列化后的数据，这通常能提升性能。你可以通过将 `distributed.comm.compression` 设置为 `None` 来禁用此功能。

## 分区/分块集合

分区让你能够控制用于处理数据的任务数量。如果你有数十亿行数据，为每一行使用一个任务会导致调度任务的时间超过实际工作本身。理解分区是充分利用 Dask 的关键。

Dask 对其不同集合的分区使用了略有不同的术语。在 Dask 中，分区影响数据在集群上的分布方式，而针对你的问题选择合适的分区可以带来数量级的性能提升。分区有几个不同的方面，如每个分区的大小、分区数量，以及可选属性如分区键、有序与无序等。

分区数量和大小密切相关，并影响最大并行度。分区太小或分区数量过多，意味着 Dask 会花费更多时间调度任务而非运行任务。一般来说，分区大小的"最佳点"约为 `100mb~1Gb`，但如果每个元素的计算非常昂贵，较小的分区大小可能表现更好。

理想情况下，你的分区大小应该相近，以避免出现拖后腿的任务。当你有大小不同的分区时，这被称为"倾斜"。倾斜有多种不同的来源，从输入文件大小到键倾斜（当有键时）。当数据过于倾斜时，你需要重新分区。

###### 提示

Dask UI 是查看是否可能存在拖后腿任务的好地方。

## Dask 数组

Dask 数组的分区称为"块"（chunk），表示元素数量。Dask 并不总是知道每个块的大小，尽管它总是知道块的数量，但当你应用过滤器或加载数据时，Dask 不知道每个块的大小。对 Dask 数组进行索引或切片需要 Dask 知道每个块的大小，以便 Dask 能找到包含所需元素的块。根据 Dask 数组的创建方式，Dask 可能知道也可能不知道每个块的大小。我们在 Dask 集合章节中会详细讨论这一点。如果你想对 Dask 不知道块大小的数组进行索引，你需要先在数组上调用 `compute_chunk_sizes()`。从本地集合创建 Dask 数组时，你可以指定目标块大小，如示例 3-6 所示。

#### 示例 3-6. 自定义数组块大小

```
distributed_array = da.from_array(list(range(0, 10000)), chunks=10)
```

分区/分块不必是静态的，`rechunk` 函数允许你更改 Dask 数组的块大小。

### Dask 袋

Dask 袋的分区称为分区（partition）。与 Dask 数组不同，由于 Dask 袋不支持索引，Dask 不会跟踪每个分区中的元素数量。当你使用 `scatter` 时，Dask 会尽可能合理地对数据进行分区，但后续迭代可能会改变每个分区内的元素数量。与 Dask 数组类似，从本地集合创建时你可以指定袋的分区数量，只是参数名为 `npartitions` 而非 `chunks`。

你可以通过调用 `repartition` 来更改袋中的分区数量，可以指定 `npartitions`（固定分区数）或 `partition_size`（每个分区的目标大小）。指定 `partition_size` 开销更大，因为 Dask 需要做一些额外计算来确定匹配的分区数量。

你可以将数据视为有键的，当存在索引或数据可以通过某个值查找时——就像在哈希表中一样。虽然袋实现了 `groupBy` 等"有键"操作，将相同键的值组合在一起，但它的分区并不知道键的概念，因此有键操作总是在所有分区上执行。^(7)

### Dask 数据框

数据框的分区选项最多。数据框可以有不同大小的分区，以及已知或未知的分区。在未知分区中，数据是分布式的，但 Dask 无法确定哪个分区持有特定的键。未知分区经常发生，因为任何可能改变键值的操作都会导致未知分区。数据框上的 `known_divisions` 属性允许你查看 Dask 是否知道分区，`index` 属性显示使用的分割点和列。

如果数据框具有合适的分区，像 `groupBy` 这样通常涉及大量节点间通信的操作可以用更少的通信来执行。按 id 访问行要求数据框按该键分区。如果你想更改数据框分区的列，可以调用 `set_index` 来更改索引。设置索引与所有重新分区操作一样，涉及在工作节点之间复制数据，称为洗牌（shuffle）。

###### 提示

数据集的"正确"分区器不仅取决于数据，还取决于你的操作。

## 洗牌

洗牌是指在不同工作节点之间传输数据以重新分区。洗牌可能是显式操作的结果，如调用 `repartition`，也可能是隐式的，如按键分组数据或执行聚合。洗牌往往相对昂贵，因此尽量减少洗牌次数并减少它们移动的数据量是很有用的。

理解洗牌最直接的情况是你明确要求 Dask 重新分区数据时。在这些情况下，你通常会看到多对多的工作节点通信，大部分数据需要通过网络移动。这自然比数据能够在本地处理的情况更昂贵，因为网络比 RAM 慢得多。


 
 另一种触发 shuffle 的重要方式是通过归约/聚合隐式触发。在这些情况下，如果部分归约或聚合操作可以在数据移动之前应用，Dask 就能够减少通过网络传输的数据量，从而实现更快的 shuffle。

###### 提示

有时你会看到被称为"map-side"和"reduce-side"的术语，这其实就是指 shuffle 之前和之后。

我们将在接下来的两章中介绍聚合时，进一步探讨如何最小化 shuffle 的影响。

## 加载时的分区

到目前为止，你已经了解了如何在从本地集合创建时控制分区，以及如何更改现有分布式集合的分区。从延迟任务创建集合时的分区通常来说是 1:1 的，每个延迟任务自成一分区。从文件加载数据时，分区会变得更加复杂，比如文件布局和压缩等因素。通常来说，调用 `npartitions`（用于 bag）、`chunks`（用于 array）或 `index`（用于 dataframe）来查看已加载数据的分区情况是一种良好的实践。

## 任务、图与惰性求值

任务是 Dask 用于实现 `dask.delayed`、futures 以及对 Dask 集合进行操作的构建块。每个任务代表一小段 Dask 无法进一步分解的计算。任务通常是细粒度的，在计算结果时 Dask 会尝试将多个任务合并为单次执行。

### 惰性求值

Dask 的大部分内容都是惰性求值的，Dask futures 除外。惰性求值将组合计算的责任从你转移到了调度器。这意味着 Dask 会在适当时机合并多个函数调用。不仅如此，有时如果只需要结构的一部分，Dask 有时能够通过仅求值相关部分来优化（如 `head` 或 `tail` 调用）。^(8) 实现惰性求值需要 Dask 构建任务图。该任务图也被复用于容错机制。

与 Dask 的其他部分不同，futures 是即时求值的，这在将它们链式组合时限制了可用的优化，因为调度器在开始执行第一个 future 时对全局的视图不够完整。Futures 仍然会创建任务图，你可以在下一节中通过可视化来验证这一点。

### 任务依赖

除了 "嵌套任务" 中的嵌套任务外，你还可以将 Dask Delayed 对象作为输入传递给另一个延迟计算，Dask 的 `submit`/`compute` 函数会为你构建任务图。

#### 示例 3-7. 任务依赖示例

```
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

###### 注意

你不需要传递"真实"的值，例如，如果一个函数更新数据库，而你希望在其后运行另一个函数，你可以将其作为参数使用，即使你实际上并不需要它的 Python 返回值。

### 可视化

可视化任务图是学习任务图和未来调试时的绝佳工具。`visualize` 函数既在 dask 库中定义，也在所有 Dask 对象上定义。与其在多个对象上分别调用 `.visualize`，不如调用 `dask.visualize` 并传入你计划计算的对象列表，以查看 Dask 如何组合任务图。

你现在应该尝试可视化上一章中大家最喜欢的词频统计示例。当你对 `words_bag.frequencies()` 调用 `dask.visualize` 时，你应该会得到类似 图 3-2 的结果。

![spwd 0302](img/spwd_0302.png)

###### 图 3-2. 可视化的词频统计任务图

###### 提示

Dask UI 也会显示任务图的可视化表示，无需修改你的代码。

### 中间任务结果

中间任务结果通常在依赖任务开始执行后立即被移除。当我们需要对同一块数据进行多次计算时，这可能不是最优的。一种解决方案是将所有执行合并为一次 `dask.compute` 调用，这样 Dask 就能够根据需要保留数据。这在交互式场景（我们无法预先知道计算内容）和迭代场景中都会失效。在这些情况下，某种形式的缓存或持久化可能会带来益处。你将在本章后面学习如何应用缓存。

### 任务粒度

Dask 使用集中式调度器，这是许多系统的常见技术。然而，这意味着虽然一般任务调度开销为 1ms，但随着系统中任务数量的增加，调度器可能成为瓶颈，开销也会增长。反直觉的是，这意味着 vastly 我们的系统增长时，我们可能从更大、更粗粒度的任务中受益。

### 过大的任务图

有时任务图本身可能变得过于庞大，Dask 难以处理。这可能表现为客户端或调度器上的内存不足异常，或者更常见的是随迭代变慢的作业。这种情况最频繁地出现在递归算法中。一个常见的例子是分布式交替最小二乘法，此时图可能变得过于昂贵而无法保留。

遇到任务图过大的情况时，第一步是看看是否可以通过使用更大的工作块或切换算法来减少并行度。例如，如果考虑用递归计算斐波那契数列，更好的选择是使用动态规划或记忆化方案，而不是试图用 Dask 分布式计算任务。

如果你有迭代算法，并且没有更好的方法来实现你的目标， collect 你可以通过定期写出中间工作并重新加载来帮助 Dask。^(9) 这样做 Dask 就不必跟踪创建数据所涉及的所有步骤，而只需要记住数据的位置。接下来的两章将探讨如何为这些目的以及其他目的高效地写入和加载数据。

###### 提示

在 Spark 中，等价的概念被称为"checkpointing"。

### 合并计算

要充分利用 Dask 的图优化，以更大的批次提交工作非常重要。首先，当你用 `dask.compute` 阻塞等待结果时，小批次会限制并行度。如果你有共享的父节点，比如同一数据上的两个结果，一起提交计算可以让 Dask 共享底层数据的计算。你可以通过对任务列表调用 `visualize` 来验证 Dask 是否能够共享公共节点，例如，如果你采用示例 [Link to Come] 并将两个任务一起可视化，你就会在 [Link to Come] 中看到共享的节点。

有时你无法一起提交计算，但你仍然知道想要复用一些数据。在这些情况下，你应该探索持久化。

卒


 
 ```
df.persist
# You do a bunch of things on DF

# I'm done!
from distributed.client import futures_of
list(map(lambda x: x.release(), futures_of(df)))
```

## 警告

一个常见的错误是持久化和缓存那些使用不超过一次的东西，或者计算成本不高的东西。

Dask 的本地模式有一个基于 `cachey` 的尽力而为缓存系统。由于这仅在本地模式下有效，我不会详细介绍，但如果你在本地模式下运行，可以查看[本地缓存文档](https://docs.dask.org/en/stable/caching.html)。

## 警告

当你尝试以分布式方式使用 Dask 缓存时，Dask 不会报错，但它不会起作用。因此，当将代码从本地迁移到分布式时，请务必检查 Dask 本地缓存的使用情况。

## 容错性

Dask 的任务图用于提供其容错性，就像 Spark 一样。容错性在你使用的计算机越多时变得越来越重要。当你在单台计算机上使用 Dask 时，容错性的概念不那么重要，因为如果你的单台计算机出现故障，就没有什么可恢复的。然而，当你有数百台机器时，其中任何一台机器出现故障的概率都会增加。分布式系统中存在许多不同类型的故障，但幸运的是，其中许多都可以用相同的方式处理。

Dask 会自动重试调度器与工作者失去连接的任务。这种重试是通过使用 Dask 用于惰性评估的相同计算图来完成的。

## 警告

Dask 客户端对于连接到调度器的网络问题**不**具备容错性。你可以使用的一种缓解技术是在与调度器相同的网络中运行你的客户端。

机器故障是分布式系统中不可避免的事实。当工作者失败时，Dask 会将其视为网络故障一样处理，重试任何必要的任务。然而，Dask 无法从调度器或你的客户端代码的故障中恢复。^(10) 这使得在共享环境中运行时，以高优先级运行 unpickled 运行你的客户端和调度器节点以避免抢占变得很重要。

Dask 会自动重试导致工作者退出或崩溃的软件故障。从 Dask 的角度来看，工作者退出和网络故障看起来是一样的。

`IOError` 和 `OSError` 异常是 Dask 会重试的仅有的两类异常。如果你的工作者进程引发这些错误之一，它们会被 pickle 并传输到调度器。然后 Dask 的调度器会重试该任务。如果你的代码遇到不应重试的 `IOError`（例如，一个不存在的网页），你需要将其包装在另一个异常中，以防止 Dask 重试它。

由于 Dask 会重试失败的计算，因此务必小心副作用或更改值。例如，如果你有一个 Dask Bag 的交易记录，并在 `map` 中更新数据库，Dask 可能会多次重新执行该 bag 上的某些操作，导致数据库更新发生多次。如果我们考虑从 ATM 取款，我们可以看到这将导致一些不满意的客户和不正确的数据。相反，如果你需要修改少量数据，可以将其带回本地集合。

如果你的程序遇到任何其他异常，Dask 会将异常返回到你的主线程。^(11)

## 结论

在本章之后，你应该对 Dask 如何扩展你的 Python 代码有了很好的理解。你现在应该了解分区的基本知识、为什么这很重要、任务大小以及 Dask 的容错方法。希望这能为你决定何时应用 Dask 以及接下来几章中我们对 Dask 的集合库进行更深入探讨做好准备。在下一章中，我们将重点介绍 Dask 的 DataFrame，因为它们是 Dask 分布式集合中功能最完善的。

^(1) 除非你在云提供商工作，计算机几乎免费。如果你在云提供商工作，请给我们发送云积分。

^(2) 包括 OSX 和 Linux。

^(3) 这还涉及必须存储驱动线程中任何对象的第二个副本，然后在工作者中使用。由于 Dask 对其集合进行分片，这通常不会像"正常"多进程那样快地爆炸。

^(4) 快速说五遍

^(5) 自动提取和运送库会非常困难且缓慢，尽管在某些情况下可以做到。

^(6) 参见 dask-distributed GitHub 问题 [5561](https://github.com/dask/distributed/issues/5561) 和 [2953](https://github.com/dask/distributed/issues/2953)。

^(7) 来自数据库，你可以将其视为"全扫描"或 Spark 人员的"全洗牌"与 groupBy。

^(8) Dask 何时可以优化评估这里很复杂，但请记住，任务是计算的基本单位，Dask 无法在任务内部进一步分解计算。因此，从许多单独任务创建的 DataFrame 上调用 head 是 Dask 优化的绝佳候选，但创建大型 DataFrame 的单个任务 Dask 无法"内部"分解。

^(9) 如果数据集足够小，你也可以收集和分散。

^(10) 这对于大多数此类系统来说很常见。Spark 确实具有从主节点故障中恢复的有限能力，但有许多限制且不经常使用。

^(11) 对于从 Spark 迁移过来的人，这种重试行为是不同的。Spark 会重试大多数异常，而 Dask 只会重试导致工作者退出的错误，或 `IOError` 或 `OSError`。

# 第 4 章. Dask DataFrame

Pandas DataFrame 虽然流行，但随着数据规模的增长，由于它们将整个数据存储在内存中，很快就会遇到内存限制。Pandas DataFrame 具有用于各种数据操作的强大 API，并且经常是许多分析和机器学习项目的起点。虽然 pandas 本身没有内置机器学习，但数据科学家经常在新的探索阶段将其用作数据和特征准备的一部分。因此，扩展 Pandas DataFrame 以能够处理大型数据集对许多数据科学家来说至关重要。大多数数据科学家已经熟悉 pandas 库，而 Dask 的 DataFrame 实现了大部分 pandas API，同时增加了扩展能力。

Dask 是首批实现 pandas API 可用子集的之一，其他项目如 Spark 也添加了他们的方法。本章假设你对 pandas DataFrame API 有很好的理解；如果没有，你应该查看 Wes McKinney 的 `Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython`。

由于鸭子类型，你通常可以用 Dask DataFrame 替代 Pandas DataFrame，只需进行少量更改。然而，这可能会带来性能缺陷，并且某些功能不存在。这些缺陷来自 Dask 的分布式并行特性，这增加了某些类型操作的通信成本。在本章中，你将学习如何最小化这些性能缺陷并解决任何缺失的功能。


 
Dask DataFrame 要求您的数据和计算都适合使用 Pandas DataFrame。Dask 提供了 bag 用于非结构化数据，array 用于数组结构化数据，delayed 用于任意函数，以及 actor 用于有状态操作。即使在小规模情况下，如果您都不会考虑使用 pandas 来解决您的问题，那么 Dask DataFrame 可能不是正确的解决方案。

## Dask DataFrame 的构建方式

Dask DataFrame 构建于 Pandas DataFrame 之上。每个分区都存储为一个 pandas DataFrame。使用 pandas DataFrame 作为分区简化了许多 API 的实现。这对于基于行的操作尤其如此，因为 Dask 会将函数调用传递给每个 pandas DataFrame。

Dask DataFrame 的大多数分布式组件使用三个核心构建块：`map_partitions`、`reduction` 和 `rolling`。您通常不需要直接调用这些函数，而是使用更高级别的 API，但理解它们及其工作原理对于理解 Dask 的工作方式非常重要。`shuffle` 是分布式 DataFrame 的关键构建块，用于重新组织您的数据。与其他构建块不同，您可能会更频繁地直接使用它，因为 Dask 无法将分区抽象化。

## 加载与写入

数据分析的价值仅取决于它们所能访问的数据，而我们的洞察只有在转化为行动时才有帮助。由于并非所有数据都在 Dask 中，因此从外部世界读取和写入数据至关重要。到目前为止，本书中的示例主要使用了本地集合，但您还有更多选择。

Dask 支持读取和写入许多标准文件格式和文件系统。这些格式包括 CSV、HDF、固定宽度、Parquet 和 ORC。Dask 支持许多标准分布式文件系统，从 HDFS 到 S3，以及从"常规"文件系统读取。

> **提示**
>
> 在 Dask 中从"常规""本地"文件读取可能会比较复杂，因为文件需要存在于所有工作节点上。如果文件仅存在于头节点，请考虑将其复制到 S3 或 NFS 等分布式文件系统，或者在本地加载并使用 Dask 的 `client.scatter` 函数来分发数据（如果数据足够小）。足够小的文件`可能`表明您尚未需要 Dask，除非对它们的处理复杂/缓慢。

### 格式

Dask 的 DataFrame 加载和写入函数以 `to_` 或 `read_` 作为前缀。每种格式都有自己的配置，但通常情况下，第一个位置参数是要读取的数据位置。该位置可以是文件的通配符路径（例如，`s3://test-bucket/magic/*`）、文件列表或常规文件位置。

> **注意**
>
> 通配符路径仅适用于支持目录列表的文件系统。例如，它们在 HTTP 上不起作用。

加载数据时，拥有正确数量的分区将加快所有操作的速度。有时无法以正确数量的分区加载数据，在这些情况下，您可以在加载后重新分区您的数据。如前所述，更多的分区允许更多的并行性，但会带来非零的开销。不同的格式有稍微不同的控制方式。HDF 接受 `chunksize`，表示每个分区的行数。Parquet 也接受 `split_row_groups`，它接受一个整数，表示从 parquet 文件中期望的逻辑分区数，Dask 将整个集合分割成这些块，或更少。如果未给出，默认行为是每个分区对应一个 parquet 文件。基于文本的格式（CSV、固定宽度等）接受 `blocksize` 参数，含义与 Parquet 的 `chunksize` 相同，但最大值为 64MB。您可以通过加载数据集并查看任务和分区数量随较小目标大小而增加来验证这一点，如示例 4-1 所示。

#### 示例 4-1. 使用 1KB 块加载 CSV 的 Dask DataFrame

```
many_chunks = dd.read_csv(url, blocksize="1kb")
many_chunks.index
```

加载 CSV 和 JSON 文件可能比 Parquet 和其他自描述数据类型更复杂，它们没有任何编码的模式信息。Dask DataFrame 需要知道不同列的类型才能正确序列化数据。默认情况下，Dask 会自动查看前"少数"记录并猜测每列的数据类型。这个过程称为模式推断，可能相当缓慢。

#### 示例 4-2. 完全依赖推断加载 CSV 的 Dask DataFrame

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021")
```

不幸的是，模式推断并不总是有效。例如，如果您尝试从 `https://gender-pay-gap.service.gov.uk/viewing，当您尝试访问数据时，如示例 4-2 所示，您将收到 "Mismatched dtypes found in `pd.read_csv`/`pd.read_table`" 的错误。当 Dask 的列类型推断不正确时，您可以通过指定 `dtype` 参数来按列覆盖它，如示例 4-3 所示。

#### 示例 4-3. 加载 CSV 并指定数据类型的 Dask DataFrame

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    dtype={'CompanyNumber': 'str', 'DiffMeanHourlyPercent': 'float64'})
```

> **注意**
>
> 理论上，您可以通过使用 `sample` 参数指定更多字节来让 Dask 采样更多记录，但目前这并不能解决问题。

即使模式推断没有返回错误，依赖它也有许多缺点。模式推断涉及采样数据，因此其结果既是概率性的又很慢。当您能够时，应该使用自描述格式或避免模式推断，您的数据加载将会更快更可靠。您可能遇到的一些常见自描述格式包括 Parquet、Avro 和 ORC。

读取和写入新的文件格式是一项大量工作，尤其是如果没有现有的 Python 库。如果有现有库，您可能会发现将原始数据读入 bag 并用 map 函数解析它更容易，我们将在下一章中更多探讨。

> **提示**
>
> Dask 在加载时不会检测已排序的数据。相反，如果您有预排序的数据，在设置索引时添加 `sorted=true` 参数以利用这一点，您将在下一节中了解。如果您在数据未排序时指定此参数，可能会导致静默数据损坏。

您还可以将 Dask 连接到数据库或微服务。关系数据库是一种出色的工具，通常在简单读取和写入方面都表现良好。关系数据库通常支持分布式部署，其中数据分布在多个节点上，这主要用于大型数据集。它们往往擅长大规模处理事务，但在同一节点上运行分析功能可能会遇到问题。Dask 可用于高效地读取和计算此 SQL 数据库。

您可以使用 Dask 对 SQLAlchemy 的内置支持来加载 SQL 数据库。为了让 Dask 在多台机器上分割查询，您需要给 Dask 一个"索引"键。SQL 数据库通常会有一个主键或数字索引键，您可以用于此目的。例如 `read_sql_table("customers", index_col="customer_id")`。

与数据库或微服务的更高级连接最好使用 bag 接口并编写您的自定义加载代码来完成，您将在下一章中了解更多。

#### 示例 4-4. 使用 Dask DataFrame 从 SQL 读取和写入


 
 ```python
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
                             ).select_from(tbl_transcript #read from sql db
ddf = dd.read_sql_query(select_stmt,
                       npartitions=4,
                       index_col=col_student_num,
                       con=db_conn)

#alternatively, read whole table
ddf = dd.read_sql_table("transcripts sworn",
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

### 文件系统

加载数据可能是一项大量的工作，并且会成为瓶颈，因此 Dask 像处理大多数其他任务一样将其分布式化。如果你使用的是 Dask distributed，每个工作节点都必须能够访问文件以实现并行加载。与其将文件复制到每个工作节点，不如使用网络文件系统让所有人都能访问这些文件。Dask 的文件访问层使用 `FSSPEC` 库（来自 intake 项目）来访问不同的文件系统。由于 `FSSPEC` 支持的文件系统范围如此之广，它并不会为每个支持的文件系统都安装所需的依赖。你可以通过运行以下命令查看支持哪些文件系统以及哪些需要额外的包：

#### 示例 4-5. FSSPEC 列出支持的文件系统

```
from fsspec.registry import known_implementations
known_implementations
```

许多文件系统需要某种配置，无论是端点还是凭证。通常像 `MINIO` 这样的新文件系统提供兼容 S3 的 API，但会重载端点，需要一些额外的配置才能正常工作。在 Dask 中，你可以通过 `storage_options` 向读写函数指定配置参数。每个人在这里的配置可能会有所不同。Dask 会将你的 `storage_options` 字典作为底层 `FSSPEC` 实现的关键字参数。例如，我的 minio `storage_options` 如示例 4-6 所示。

#### 示例 4-6. Dask 配置 MINIO

```
minio_storage_options = {
    "key": "YOUR access KEY",
    "secret": "YOURSECRETKEY",
    "client_kwargs": {
        "endpoint_url": "http://minio-1602984784.minio.svc.cluster.local:9000",
        "region_name": 'us-east-1'
    },
    "config_kwargs": {"s3": {"signature_version": 's3v4'}},
}
```

## 索引

对 DataFrame 进行索引是 pandas 的强大功能之一，但在迁移到 Dask 这样的分布式系统时会受到 agate 一些限制。由于 Dask 不跟踪每个分区的大小，因此不支持按行进行位置索引。你可以对列使用位置索引，也可以对列或行使用标签索引。

索引经常用于过滤数据，只保留你需要的部分。我在处理旧金山新冠数据时就使用了索引，只查看所有疫苗接种状态人群的病例率，如示例 4-7 所示。

#### 示例 4-7. Dask DataFrame 索引

```
mini_sf_covid_df = (sf_covid_df
                    [sf_covid_df['vaccination_status'] == 'All']
                    [['specimen_collection_date', 'new_cases']])
```

如果你确实需要按行进行位置索引，你可以通过计算每个分区的大小来实现，并使用它来选择所需的分区子集。这种方式非常低效，因此 Dask 避免直接实现，以便让你在执行此操作之前做出有意识的选择。

## 洗牌（Shuffles）

正如上一章提到的，洗牌操作代价高昂。洗牌操作昂贵的主要原因是数据在进程间移动的序列化开销，以及相对于从内存读取数据而言网络速度较慢。这些成本随着被洗牌数据量的增加而增加，因此 Dask 有一些技术来减少需要洗牌的数据量。这些技术依赖于特定的数据属性或正在执行的操作。

### 滑动窗口与 map_overlap

一种可能触发洗牌需求的情况是滑动窗口，即在分区的边缘，你的函数需要来自相邻分区的一些记录。Dask DataFrame 有一个特殊的 `map_overlap` 函数，你可以在其中指定 `look-after` 窗口（也称为 look-ahead 窗口）和 `look-before` 窗口（也称为 look-back 窗口）来传输行（可以是整数或时间差）。利用这一点的最简单例子是滑动平均，如示例 4-8 所示。

#### 示例 4-8. Dask DataFrame 滑动平均

```
def process_overlap_window(df):
    return df.rolling('5D').mean()

rolling_avg = partitioned_df.map_overlap(
    process_overlap_window,
    pd.Timedelta('5D'),
    0)
```

使用 `map_overlap` 可以让 Dask 只传输所需的数据。要使此实现正确工作，你的最小分区大小必须大于你的最大窗口。

## 警告

Dask 的滑动窗口不会跨越多个分区。如果你的 DataFrame 分区方式导致 look-after 或 look-back 大于相邻分区的长度，结果将会失败或不正确。Dask 会对 timedelta 类型的 look-after 进行验证，但不会对 look-back 或整数类型的 look-after 执行此类检查。

一种有效但昂贵的解决 Dask 单分区 look-ahead / look-behind 限制的技术是 `repartition` 你的 Dask DataFrame。

### 聚合

聚合是另一种可以减少需要通过网络传输的数据量的特殊情况。聚合是组合记录的函数。如果你来自 map/reduce 或 Spark 背景，`reduceByKey` 就是经典的聚合。聚合可以是"按键"的，也可以是在整个 DataFrame 上全局进行的。

要按键聚合，你首先需要使用代表键的列或键函数调用 `groupby`。例如，调用 `df.groupby("PostCode")` 按邮政编码对 DataFrame 进行分组，或调用 `df.groupby(["PostCode", "SicCodes"])` 使用列的组合进行分组。就函数而言，许多与 pandas 相同的聚合函数都可用，但 Dask 中聚合的性能与本地 pandas DataFrame 非常不同。

###### 提示

如果你按分区键进行聚合，Dask 可以在不需要洗牌的情况下计算聚合。

加速聚合的第一种方法是减少你正在聚合的列，因为最快的数据就是不需要处理的数据。最后，在可能的情况下，同时执行多个聚合可以减少相同数据需要被洗牌的次数。因此，如果你需要计算平均值和最大值，你应该同时计算两者（示例 4-9）。

#### 示例 4-9. Dask DataFrame 同时计算最大值和平均值

```
dask.compute(
    raw_grouped[["new_cases"]].max(),
    raw_grouped[["new_cases"]].mean())
```

对于像 Dask 这样的分布式系统，如果聚合可以部分求值然后合并，你就可以在洗牌前预先合并一些记录。并非所有部分聚合都是平等的。部分聚合的关键在于，与具有相同键的原始多个值相比，合并值时数据量减少的程度。


 
 最高效的聚合操作无论记录数量多少，都只占用**次线性**空间。其中一些操作可以占用恒定空间，例如 `sum`、`count`、`first`、`minimum`、`maximum`、`mean` 和 `standard deviation`。更复杂的任务，如分位数和不同值计数，也有次线性的近似选项。这些近似选项可能非常实用，因为精确答案可能需要存储空间的线性增长。^(5)

某些聚合函数的增长并非次线性，但"倾向于"或"可能"不会增长得太快。不同值计数就属于这一类，但如果所有值都是唯一的，则无法节省空间。

要利用高效的聚合操作，你需要使用 Dask 的内置聚合，或者使用 Dask 的聚合类编写自己的聚合。只要可能，就使用内置聚合。内置聚合不仅所需工作量更少，而且通常更快。并非所有 pandas 聚合都在 Dask 中直接支持，因此有时你唯一的选择就是编写自己的聚合。

如果你选择编写自己的聚合，需要定义三个函数：`chunk` 用于处理每个分组-分区/块，`agg` 用于在分区之间组合 `chunk` 的结果，以及（可选的）`finalize` 用于获取 `agg` 的结果并生成最终值。

理解如何使用部分聚合的最快方法是查看一个使用全部三个函数的示例。在示例 4-10 中使用加权平均可以帮助你思考每个函数需要什么。第一个函数需要计算加权值和权重。`agg` 函数通过将元组的每一部分相加来组合这些值。最后，`finalize` 函数将总和除以权重。

##### 示例 4-10\. Dask 自定义聚合

```
# 编写自定义加权均值，我们为每个块获取一个多列的 DataFrameGroupBy 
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

在某些情况下，比如纯求和，你不需要对 `agg` 的输出进行任何后处理；因此可以跳过 `finalize` 函数。

并非所有聚合都必须按键进行；你也可以跨所有行计算聚合。然而，Dask 的自定义聚合接口仅在按键操作中暴露。

Dask 的内置完整 DataFrame 聚合使用一个名为 `apply_contact_apply` 的底层接口来进行部分聚合。与其学习两个不同的部分聚合 API，我更倾向于通过提供一个恒定的分组函数来进行静态 `groupby`。这样，我们只需要了解一种聚合接口。你可以用它来找遍整个 DataFrame 的 COVID-19 汇总数字，如示例 4-11 所示。

##### 示例 4-11\. 聚合整个 DataFrame

```
raw_grouped = sf_covid_df.groupby(lambda x: 0)
```

当内置聚合存在时，它们很可能比你或我写的更好。有时部分聚合只是部分实现，例如 Dask 的 HyperLogLog：它仅针对完整 DataFrame 实现。你通常可以通过复制 `chunk` 函数、使用 `combine` 参数作为 `agg`、使用 `aggregate` 参数作为 `finalize`，来使用 `apply_contact_apply` 或 `aca` 转换简单聚合。这在移植 Dask 的 HyperLogLog 实现时有所展示，见示例 4-12。

##### 示例 4-12\. 在 dd.Aggregation 中包装 Dask 的 HyperLogLog

```
# 在 dd.Aggregation 中包装 Dask 的 hyperloglog

from dask.dataframe import hyperloglog

approx_unique = dd.Aggregation(
    name='aprox_unique',
    chunk=hyperloglog.compute_hll_array,
    agg=hyperloglog.reduce_state,
    finalize=hyperloglog.estimate_count)

aggregated = (df_diff_with_emp_size.groupby("PostCode")
              ["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean))
```

缓慢/低效的聚合（或那些很可能导致内存不足异常的聚合）使用的存储空间与被聚合的记录数成正比。这个缓慢组中的例子包括生成列表和朴素地计算精确分位数。^(6) 对于这些缓慢聚合，使用 Dask 的聚合类相比 `apply` API 没有任何优势，你可能为了简洁而希望使用后者。例如，如果你只是想要按邮政代码列出的雇主 ID 列表，而不是必须编写三个函数，你可以使用一行代码如 `df.groupby("PostCode")["EmployerId"].apply(lambda g: list(g))`。Dask 将 `apply` 函数实现为"完全洗牌"，这将在下一节中介绍。

## 警告

当你使用 `apply` 函数时，Dask 无法应用部分聚合。

## 完全洗牌和分区

如果某个操作在 Dask 中似乎比你在本地 DataFrame 中工作时预期的要慢，这可能是因为它需要完全洗牌。一个例子是排序，这在分布式系统中本质上很昂贵，因为它通常需要洗牌。完全洗牌有时是在 Dask 工作中不可避免的一部分。反直觉的是，虽然完全洗牌本身很慢，但你可以用它们来加速将来所有发生在相同分组键上的操作。如聚合部分所述，触发完全洗牌的一种方式是在分区未对齐时使用 `apply` 方法。

### 分区

你最常使用完全洗牌来重新分区数据。在处理聚合、滚动窗口或查找/索引时，拥有正确的分区非常重要。如滚动窗口部分所述，Dask 无法进行超过一个分区的前瞻或后顾，因此需要正确的分区才能获得正确结果。对于大多数其他操作，不正确的分区会减慢作业速度。

Dask 有三种主要方法来控制 DataFrame 的分区：`set_index`、`repartition` 和 `shuffle`。你在将分区更改为新的键/索引时使用 `set_index`。`repartition` 保持相同的键/索引但更改分割。`repartition` 和 `set_index` 接受相似的参数，`repartition` 不接收索引键名。一般来说，如果你不更改用于索引的列，应该使用 `repartition`。`shuffle` 略有不同，因为它不会产生 `groupby` 等操作可以利用的"已知"分区方案。

| 方法 | 更改索引键 | 设置分区数量 | 产生" Bod"分区方案 | 理想用例 |
| --- | --- | | --- | --- |
| `set_index` | 是 | 是 | 是 | 更改索引键 |
| `repartition` | 否 | 是 | 是 | 增加/减少分区数量 |
| `shuffle` | 否 | 是 | 否 | 键的偏斜分布^(a) |

^(a) 对键进行哈希分布，如果键是唯一的（但聚集的），可以帮助随机分布偏斜数据。


 
为 DataFrame 获取正确分区的第一步是确定是否需要索引。当按索引值过滤数据、建立索引、分组以及几乎任何其他"按键"类型操作时，索引非常有用。其中一个按键操作是`groupby`，那么被分组的列可能是键的良好候选。如果你在某一列上使用滚动窗口，该列必须是键，这使得选择键相对容易。一旦确定了索引，你可以调用`set_index`并指定索引的列名（例如`set_index("PostCode")`）。在大多数情况下，这将导致一次洗牌操作，所以这是调整分区大小的好时机。

###### 提示

如果你不确定当前用于分区的键是什么，可以检查`index`属性来查看分区键。

一旦选择了键，下一个问题是如何确定分区大小。"分区/分块集合"中的建议通常适用于此处：目标是有足够的分区来让每台机器保持忙碌，但要记住 100MB 到 1GB 的一般最佳范围。outer">。Dask 通常会在你给定目标分区数时计算相当均匀的分割。^7 值得庆幸的是，`set_index`也接受`npartitions`参数。要按邮政编码重新分区数据，分为 10 个分区，你可以添加`set_index("PostCode", npartitions=10)`，否则 Dask 将默认使用输入分区的数量。

如果你计划使用滚动窗口，你可能需要确保每个分区覆盖正确的大小（就键范围而言）。要在`set_index`中完成此操作，你需要计算自己的分区边界，以确保每个分区包含正确范围的记录。分区边界指定为一个列表，从第一个分区的最小值 up to the maximum value of the last partition. Each value in between is a "cut" point for between the pandas DataFrames that make up the Dask DataFrame. To make a DataFrame with partitions `[0, 100) [100, 200), [200, 300), [300, 500)` you would write `df.set_index("NumEmployees", divisions=[0, 100, 200, 300, 500])`. Similarly for the date range, to support a rolling window of up to 7 days, from the start of the pandemic to this writing is shown in Example 4-13.

##### Example 4-13. Dask DataFrame rolling window with set_index

```
divisions = pd.date_range(
    start="2021-01-01",
    end=datetime.today(),
    freq='7D').tolist()
partitioned_df_as_part_of_set_index = mini_sf_covid_df.set_index(
    'specimen_collection_date', divisions=divisions)
```

###### Warning

Dask, including for rolling time windows, assumes that your partition index is monotonically increasing.^8

So far, you've had to specify the number of partitions, or the specific divisions, but you might be wondering if Dask can just figure this out itself. Thankfully, Dask's repartition function has the ability to pick divisions for a given target size. However, doing this is a non-trivial cost as Dask must evaluate the DataFrame as well as the repartition itself.

##### Example 4-14. Dask DataFrame automatic partitioning

```
reparted = indexed.repartition(partition_size="20kb")
```

###### Warning

Dask's set_index has a similar `partition_size` parameter, but as of this writing, [only works to reduce the number of partitions](https://github.com/dask/dask/issues/7110).

As you've seen at the start of this chapter, when writing DataFrame, each partition is given its own file, but sometimes this can result in files that are too big or too small. Some tools can only accept one file as input, so you need to repartition everything into a single partition. Other times, the data storage system is optimized for a certain file size, like HDFS' default block size of 128mb. The good news is the methods techniques, such as `repartition` or `set_index` solves these problems for you.

## Embarrassingly Parallel Operations

Dask's `map_partitions` function applies a function to each of the partitions underlying pandas DataFrames, and the result is also a pandas DataFrame. Functions implemented with `map_partitions` are embarrassingly parallel since they don't require any inter-worker transfer of data.^9 Dask implements `map` with `map_partitions`, as well as many row-wise operations. If you want to use a row-wise operation that you find missing, you can implement it yourself, as shown in Example 4-15.

##### Example 4-15. Dask DataFrame `fillna`

```
def fillna(df):
    return df.fillna(value={"PostCode": "UNKNOWN"}).fillna(value=0)

new_df = df.map_partitions(fillna)
# Since there could be an NA in the index clear the partition / division information
new_df.clear_divisions()
```

You aren't limited to calling pandas' built-ins as above. Provided that your function takes and returns a DataFrame, you can do pretty much anything you want inside `map_partitions`.

The full pandas API is too long to cover in this chapter, but if a function can operate on a row-by-row basis without any knowledge of the rows before or after, it may already be implemented in Dask Dataframes using `map_partitions`.

When using `map_partitions` on a DataFrame, you can change anything about each row, including the key that it is partitioned on. If you `are` changing the values in the partition key, you `must` either clear the partitioning information on the resulting DataFrame with `clear_divisions()` `or` specify the correct indexing with `set_index` which you'll learn more about in the next section.

###### Warning

Incorrect partitioning information can result in incorrect results, not just exceptions, as Dask may miss relevant data.

## Working with Multiple DataFrames

Pandas and Dask have four common functions for combining DataFrames. At the root is the `concat` function, which allows joining DataFrames on any axis. Concatenating DataFrames is generally slower in Dask since it involves interworker communication. The other three functions are `join`, `merge`, and `append`, which all implement special cases for common situations on top of `concat`, and have slightly different performance considerations. Having good divisions/partitioning, in terms of key selection and number of partitions, makes a huge difference when working on multiple DataFrames.

Dask's `join` and `merge` functions take most of the standard pandas arguments along with an extra, optional, `npartitions`. `npartitions` specifies a target number of output partitions, but is used for only hash based joins (which you'll learn about in the join type section). Both automatically repartition your input DataFrames if needed. This is great, as you might not know the partitioning, but since repartitioning can be slow, explicitly using the lower level `concat` function when you don't expect any partitioning changes to be needed can help catch performance problems early. Dask's `join` can take more than two DataFrames at a time only when doing a "left" or "outer" join type.

###### Tip

Dask has special logic to speed up multi-DataFrame joins, so in most cases, rather than do `a.join(b).join(c).join(d).join(e)`, you will benefit from doing `a.join([b, c, d, e])`. However, if you are performing a left join with a a small dataset, then the first syntax may be more efficient.


 
当你按行合并或`concat` DataFrame 时，性能取决于被合并 DataFrame 的分区（divisions）是否"有序"。我们称一系列 DataFrame 的分区是有序的，如果所有分区都是已知的，且前一个 DataFrame 的最大分区小于后一个 DataFrame 的最小分区。如果任何输入的分区未知，Dask 将生成一个分区未知的输出。在所有分区已知的情况下，Dask 将基于行的连接视为仅元数据变更，不会执行任何 shuffle 操作。这要求分区之间没有重叠。还有一个额外的`interleave_partitions`参数，它会将基于行的合并的连接类型更改为不受输入分区限制的类型，并生成一个分区已知的输出。具有已知分区器的 Dask DataFrame 可以通过键支持更快的查找和操作。

Dask 基于列的`concat`（类似于 SQL JOIN）对其合并的 DataFrame 的分区/分区也有限制。Dask 版本的 concat 仅支持"inner"或完整的"outer"连接，不支持"left"或"right"。基于列的连接要求所有输入都具有已知的分区器，并且结果 DataFrame 也具有已知的分区。具有已知的分区器对于后续连接可能很有用。

## 警告

不要在具有未知分区的 DataFrame 上按行使用 Dask 的 concat，因为它很可能返回错误的结果。

### 多 DataFrame 内部机制

Dask 使用四种技术——哈希、广播、分区和`stack_partitions`——来合并 DataFrame，每种技术的性能差异很大。这四个函数与你选择的连接函数不是一一对应的。相反，Dask 根据索引、分区和请求的连接类型（例如 outer/left/inner）来选择技术。三种基于列的连接技术是哈希连接、广播连接和分区连接。在进行基于行的组合（例如`append`）时，Dask 有一种称为`stack_partitions`的特殊技术，速度极快。重要的是你要了解每种技术的性能以及导致 Dask 选择哪种方法的条件。

*哈希连接*是 Dask 在没有其他连接技术适用时使用的默认方法。哈希连接会对所有输入 DataFrame 的数据进行 shuffle，以便在目标键上进行分区。哈希连接使用键的哈希值，这会导致 DataFrame 不处于任何特定顺序。因此，哈希连接的结果没有任何已知的分区。

*广播连接*非常适合将大型 DataFrame 与小型 DataFrameJOIN。在广播连接中，Dask 将较小的 DataFrame 分发到所有工作节点。这意味着较小的 DataFrame 必须能够放入内存中。要告诉 Dask 某个 DataFrame 适合广播，你需要确保它全部存储在一个分区中，例如调用`repartition(npartitions=1)`。

*分区连接*发生在沿索引合并 DataFrame 时，所有 DataFrame 的分区/分区都是已知的。由于输入分区是已知的，Dask 能够对齐 DataFrame 之间的分区，减少数据传输，因为每个输出分区拥有的输入比完整输入集更小。

由于分区和广播连接更快，做一些工作来帮助 Dask 是值得的。例如，将几个具有已知且对齐分区/分区的 DataFrame 与一个未对齐的 DataFrame 连接，将导致昂贵的哈希连接 instead。相反，尝试在剩余的 DataFrame 上设置索引和分区，或者先连接成本较低的 DataFrame，然后再执行昂贵的连接。

第四种技术`stack_partitions`与其他所有选项不同，因为它不涉及任何数据移动。相反，结果 DataFrame 的分区列表是输入 DataFrame 的上游分区的并集。Dask 对大多数基于行的组合使用`stack_partitions`，除非所有输入 DataFrame 的分区都是已知的且它们不是有序的，并且你要求 Dask 进行`interleave_partitions`。`stack_partitions`技术仅当输入分区已知且有序时才能在其输出中提供已知的分区。如果所有分区都是已知的但不是有序的，并且你设置了`interleave_partitions`，Dask 将使用分区连接 instead。虽然这种方法相对便宜，但并非没有代价，可能会导致分区数量过多，需要你重新分区。

### 缺失功能

并非所有多 DataFrame 操作都已实现，例如`compare`，这引出了下一节关于 Dask DataFrame 局限性的内容。

## 不适用的场景

Dask 的 DataFrame 实现了大部分但并非全部的 pandas DataFrame API。部分 pandas API 未在 Dask 中实现是因为开发时间的问题。其他部分未使用是为了避免暴露可能意外缓慢的 API。

有时 API 只是缺少小部分功能，因为 pandas 和 Dask 都在积极开发中 Cran。一个例子是示例 2-8 中的`split`函数。在本地 pandas 中，你可以调用`split(expand=true)`而不是执行`split().explode()`。如果你感兴趣，其中一些可能是你可以参与并为 Dask 项目做出贡献的绝佳机会。

有些库的并行化效果不如其他库。在这些情况下，常见的方法是尝试将数据过滤或聚合到足以在本地表示的程度，然后将本地库应用于数据。例如，对于绘图，通常预先聚合计数或随机抽样并绘制结果。

虽然大部分 pandas DataFrame API 都可以工作，但在替换为 Dask DataFrame 之前，确保你有良好的测试覆盖以捕获不适用的场景是很重要的。

## 更慢的情况

通常，使用 Dask DataFrame 会提高性能，但并非总是如此。一般来说，较小的数据集在本地 pandas 中表现更好。如前所述，涉及 shuffle 的任何操作在分布式系统中通常比在本地系统中慢。迭代算法也可能产生大型操作图，与传统贪婪评估相比，在 Dask 中评估速度较慢。

有些问题通常不适合数据并行计算。例如，写入具有单个锁的数据存储时，更多的并行写入者会增加锁争用，可能比单线程写入更慢。在这些情况下，你有时可以重新分区数据或将各个分区写入以避免锁争用。

## 处理递归算法

Dask 的惰性求值由其谱系图驱动，通常是有益的，允许它自动组合步骤。然而，当图变得过大时，Dask 可能难以管理，这通常表现为驱动进程或笔记本运行缓慢，有时还会出现内存不足异常。幸运的是，你可以通过将 DataFrame 写出并重新读入来解决这个问题。通常，Parquet 是执行此操作的最佳格式，因为它空间高效且自描述，因此不需要模式推断。

## 重复计算的数据

惰性求值的另一个挑战是，如果你想多次重用某个元素。例如，如果你加载几个 DataFrame 然后计算多个不同的信息片段。你可以通过运行`client.persist(collection)`要求 Dask 将集合（包括 DataFrame、Series 等）保留在内存中。并非所有重复计算的数据都需要避免，例如，如果加载 DataFrame 足够快，那可能没问题。

## 警告


 
与其他 Dask 函数一样，`persist()` 不会修改 DataFrame——如果你对其调用函数，数据仍会被重新计算。这与 Apache Spark 有着**显著不同**。

## 其他哪些函数有所不同

出于性能考虑，Dask DataFrame 的各个部分与本地 DataFrame 相比行为略有不同：

`reset_index`

索引将在每个分区从零重新开始。

`kurtosis`

使用时不会过滤掉 NaN，采用 scipy 默认值。

`sicat`

不会强制转换类别类型，而是将每个类别类型扩展为与其连接的所有类别的并集。

`sort_values`

Dask 仅支持单列排序。

Join 暴露多个 DataFrame

当同时连接两个以上 DataFrame 时，连接类型必须是 `outer` 或 `left` 之一。

在我们看来，将代码移植为使用 Dask DataFrame 时，使用上述任何函数都需要**特别小心**，这些函数可能导致难以追踪的正确性问题。

将现有 pandas 代码移植到 Dask 时，可以考虑使用本地单机版本生成测试数据集，与结果进行比较，以确保所有更改都是有意为之。

## 使用 Dask DataFrame 进行数据科学：综合运用

Dask DataFrame 已被证明是大数据应用的流行框架，因此我们想重点介绍一个常见用例和注意事项。这里，我们使用一个经典的数据科学挑战数据集——纽约市黄色出租车数据，并介绍处理该数据集的数据工程师可能需要考虑的问题。在后续关于机器学习工作负载的章节中，我们将使用许多 DataFrame 工具作为基础。

### 决定使用 Dask

如前所述，Dask 在数据并行任务方面表现出色。特别适合的是已经以列式格式（如 Parquet）提供的数据集。我们还会评估数据存储位置，如 S3 或其他远程存储选项。许多数据科学家和工程师可能拥有无法容纳在单台机器上的数据集，或由于合规性限制无法本地存储的数据。Dask 的设计非常适合这些用例。

我们的纽约出租车数据符合所有这些条件：它们由 nyc.gov 以 parquet 格式存储在 S3 中，由于按日期分区，可以轻松上下扩展。此外，我们评估数据已经是结构化的，因此可以使用 Dask DataFrame。由于 Dask DataFrame 与 pandas DataFrame 非常接近，我们还可以使用许多现有的 pandas 工作流程。我们可以对这些数据进行采样，在较小的开发环境中进行探索性数据分析，然后扩展到完整数据集，全部使用相同的代码。请注意，在此示例中，我们使用行组来指定分块行为。

#### intensifies 示例 4-16. Dask DataFrame 加载多个 parquet 文件

```
filename = './nyc_taxi/*.parquet'
df_x = dd.read_parquet(
    filename,
    split_row_groups = 2
)
```

### 使用 Dask 进行探索性数据分析

探索性数据分析（通常缩写为 EDA）通常是数据科学的第一步，了解数据集并绘制其形状。这里，我们使用 Dask DataFrame 来介绍该过程以及由于 Pandas DataFrame 和 Dask DataFrame 之间的细微差异而产生的常见故障排除问题。

### 加载数据

首次将数据加载到开发环境时，你可能会遇到块大小问题或模式问题。虽然 Dask 尝试推断两者，但有时无法做到。对于块大小问题，通常会在对简单代码调用 `.compute()` 时出现，看到一个工作线程达到内存上限。在这种情况下，需要一些手动工作来确定合适的块大小。对于模式问题，它会在读取数据时显示为错误或警告，或在以后以微妙的方式出现，例如 `float32` 和 `float64` 不匹配。如果你已经知道模式，最好在读取时通过指定 `dtypes` 来强制执行。

当你进一步探索数据集时，可能会遇到默认以你不喜欢的格式打印的数据，例如科学计数法。控制这一点的是通过 pandas，而不是 Dask 本身。Dask 隐式调用 pandas，因此你想使用 pandas 显式设置你喜欢的格式。

数据的汇总统计与 pandas 的 `.describe()` 一样工作，以及指定的百分位数或 `.quantile()`。如果你正在运行多个这样的操作，请记住将它们多个计算链接在一起，这将节省来回计算时间。

#### 示例 4-17. Dask DataFrame 描述百分位数并美化格式

```
import pandas as pd
pd.set_option('display.float_format', lambda x: '%.5f' % x)
df.describe(percentiles = [.25, .5, .75]).compute()
```

### 绘制数据

绘制数据通常是了解数据集的重要步骤。绘制大数据是一个棘手的问题。我们作为数据工程师通常通过首先处理较小的采样数据来解决这个问题。为此，Dask 将与 matplotlib 和 seaborn 等 Python 绘图库一起工作，就像 Pandas 一样。Dask DataFrame 的优势在于，如果需要，我们现在能够绘制整个数据集。我们可以使用绘图框架与 Dask 一起绘制整个数据集。这里，Dask 在分布式工作线程上进行过滤、聚合，只收集并交给带有 matplotlib 等库的客户端进行渲染。

###### 提示

请注意，如果你习惯 Numpy 逻辑，在绘图时需要考虑 Dask DataFrame 层。例如，Numpy 用户会熟悉用于定义绘图变量的 `df[col].values` 语法。`.values` 在 Dask 中意味着不同的操作；我们传递的是 `df[col]`。

#### 示例 4-18. Dask DataFrame 绘制行程距离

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

### 检查数据

Pandas DataFrame 用户会熟悉 `.loc()` 和 `.iloc()` 用于检查特定行或列的数据。此逻辑适用于 Dask DataFrame，但 `.iloc()` 行为存在重要差异。

由于 Dask DataFrame 可能跨越多个 Pandas DataFrame，`.iloc()`——即通过其索引访问位置的方式——对 Dask 来说不完全相同，因为每个较小的 DataFrame 会有自己的 `.iloc()` 值，而 Dask 不跟踪每个较小 DataFrame 的大小。这意味着，全局索引值对 Dask 来说难以确定，因为 Dask 必须迭代计算每个 DataFrame 才能到达某个索引。用户应该对其 DataFrame 上的 `.iloc()` 进行合理性检查，并确保索引返回正确的值。

###### 提示

请注意，调用 `.reset_index()` 等方法可能会重置每个较小 DataFrame 中的索引，当用户调用 `.iloc()` 时可能返回多个值。

## 结论

在本章中，你学会了如何理解哪些操作在 Dask 中可能比预期慢。你还获得了许多处理 pandas DataFrame 和 Dask DataFrame 之间性能差异的技术。通过了解 Dask DataFrame 性能可能无法满足你需求的情况，你也了解了哪些问题不太适合 Dask。为了将所有这些综合运用，你还学习了 Dask DataFrame IO 选项。从这里开始，你将继续学习 Dask 的其他集合，然后如何超越集合。


 
在本章中，你了解了哪些因素可能导致 Dask DataFrame 的行为或速度与你预期不同。这种对 Dask DataFrame 实现方式的理解，同样可以帮助你判断分布式 DataFrame 是否适合你的问题。你还学习了如何将单台机器无法容纳的数据集导入和导出 Dask DataFrame。

^(1) 参见"分区/分块集合"以回顾分区相关内容。

^(2) 当前的采样代码并不严格遵循请求的字节数。

^(3) 你也可以使用元存储，我们将在后面讨论。

^(4) [FSSPEC 文档](https://filesystem-spec.readthedocs.io/en/latest/api.html#built-in-implementations)包含了配置各个后端的具体说明。

^(5) 这可能导致在执行聚合时出现内存不足异常。存储的线性增长要求（在常数因子范围内）整个数据必须能够容纳在单个进程中，这限制了 Dask 的有效性。

^(6) 精确分位数的替代算法依赖于更多的混洗操作来减少空间开销。

^(7) 对于已知的分区器，键偏斜可能使这成为不可能。

^(8) 严格递增且没有重复值（例如，1,4,7 是单调递增的，但 1,4,4,7 不是）。

^(9) [易并行问题](https://en.wikipedia.org/wiki/Embarrassingly_parallel)是指分布式计算和通信开销较低的问题。

^(10) 类似于 SQL 的 UNION。

^(11) 当没有索引存在时，Dask 假设索引是对齐的。

# 第 5 章 orem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolororem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor

## Dask 数组

Dask 数组实现了 numpy ndarray 接口的一个子集，这使其非常适合将使用 numpy 的代码移植到 Dask 上运行。你对上一章中 DataFrame 的大部分理解都可以迁移到 Dask 数组，同时你对 ndarray 的大部分理解也同样适用。

### 常见使用场景

Dask 数组的一些常见使用场景包括：

* 大规模成像与天文学数据
* 气象数据
* 多维数据

与 Dask DataFrame 和 pandas 类似，如果在较小规模的问题中你不会使用 `nparray`，那么 Dask 数组可能也不是正确的解决方案。

### 不宜使用 Dask 数组的情况

如果你的数据能够放入单台计算机的内存中，使用 Dask 数组相比 `nparray` 来说*不太可能*带来太多优势，尤其是与 Numba 等本地加速器相比。Numba 非常适合对本地任务进行向量化和并行化，无论是否使用 GPU。你可以在有或没有 Dask 的情况下使用 Numba，我们将在 Dask GPU 章节中介绍如何在使用 Dask 时利用 Numba 进一步加速 Dask 数组。

Dask 数组与其本地对应物一样，要求数据必须是同一类型。 这意味着它们不能用于半结构化或混合类型（如字符串和整数）的数据。

### 加载/保存

与 Dask DataFrame 类似，加载和写入函数以 `to_` 或 `read_` 作为前缀。每种格式都有自己的配置，但通常情况下，第一个位置参数是要读取的数据位置。该位置可以是文件的通配符路径（例如，`"s3://test-bucket/magic/*"`）、文件列表或常规文件位置。

Dask 数组支持读取以下格式：

* zarr
* npy 堆栈（仅限本地磁盘）

以及读取和写入：

* hdf5
* zarr
* tiledb
* npy 堆栈（仅限本地磁盘）

此外，除了文件格式之外，你还可以将 Dask 数组与 Dask 包和 DataFrame 相互转换（前提是类型兼容）。正如你可能已经注意到的，Dask 支持的数组读取格式并不像你想象的那么多，这可以是使用包的一个绝佳场景（将在下一节中介绍）。

### 缺失的功能

虽然 Dask 数组实现了大量的 ndarray API，但这并不是完整的集合。与 Dask DataFrame 类似，有些缺失是故意的（例如，大部分线性代数相关的排序等），因为这些操作会很慢；而其他部分则只是因为还没有人花时间实现。

### Dask 特有函数

由于 Dask 数组的分区特性（与分布式 DataFrame 一样），其性能表现有所不同，因此存在一些 `numpy.linalg` 中没有的独特 Dask 数组函数：

`map_overlap`

你可以将其用于数据的任何窗口视图，与 Dask DataFrame 上的 `map_overlap` 类似。

`map_blocks`

这与 Dask 的 DataFrame `map_partitions` 类似，你可以用它来实现 Dask 尚未实现的易并行操作，包括 numpy 中的新元素级函数。

`topk`

返回数组中前 k 个元素，而不是完全排序（后者的开销要大得多）。^(1)

`compute_chunk_sizes`

Dask 需要知道块大小以支持索引，如果数组的块大小未知，你可以调用此函数。

## Dask 包

继续类比 Python 的内部数据结构，你可以将包视为略有不同的列表或集合。你可以将包视为列表，但没有顺序的概念（因此没有索引操作）。或者，如果你将包视为集合，区别在于包允许重复。Dask 的包对其包含的内容限制最少，相应地 API 也最少。事实上，"Hello Worlds"中的字数统计示例已经涵盖了包 API 的大部分核心内容。

> **提示**
>
> 对于来自 Apache Spark 的用户，Dask 包与 Spark 的 RDD 最为接近。

### 常见使用场景

当数据结构未知或不一致时，包是一个绝佳的选择。一些常见的使用场景如下：

* 将一组 `dask.delayed` 调用组合在一起，例如加载"杂乱"或非结构化（或不支持的）数据
* "清理"（或添加结构）非结构化数据（如 JSON）
* 在固定范围内并行化一组任务：例如，你想调用 API 100 次，但你对细节不太挑剔
* 兜底：如果它不适合任何其他集合类型，包就是你的朋友

我们认为你最常遇到的 Dask 包使用场景是加载"杂乱"的数据或 Dask 套件内置支持的数据。

### 加载和保存 Dask 包

Dask 包内置了文本文件的读取器 `read_text`，以及 avro 文件的读取器 `read_avro`。类似地，你可以将 Dask 包写入文本文件和 avro 文件，但结果必须是可序列化的。当 Dask 内置的数据读取工具不够用时，包通常会被使用，因此下一节将深入介绍如何超越这两种内置格式。

### 使用 Dask 包加载杂乱数据


 
通常，加载杂乱数据的目标是将其转换为结构化格式以便进一步处理，或者至少提取出你感兴趣的组成部分。虽然你的数据格式可能会有所不同，但本节将介绍如何加载一些"杂乱"的 JSON 数据，然后提取一些相关字段。别担心，我们会在不同格式或来源可能需要不同技术的地方特别指出。

对于杂乱的文本数据（在 JSON 中很常见），你可以使用 bag 的 `read_text` 函数来加载数据，从而节省一些时间。`read_text` 函数默认按行分割记录；然而，许多格式无法按行处理。为了将每个完整文件作为一个完整记录获取，而不是分割后的片段，你可以将 `linedelimiter` 参数设置为一个不会出现的值。通常 REST API 会将结果作为子组件返回，因此在示例 5-1 中，我们加载了[美国食品药品监督管理局（FDA）召回数据集](https://datadashboard.fda.gov/ora/cd/recalls.htm)，并将其精简到我们关心的部分。FDA 召回数据集是 JSON 数据中常见的嵌套数据集的一个很好的"真实世界"示例，这类数据在 DataFrame 拟中直接处理起来可能很困难。

#### 示例 5-1. 预处理 JSON

```
def make_url(idx):
    page_size = 100
    start = idx * page_size
    return f"https://api.fda.gov/food/enforcement.json?limit={page_size}&skip={start}"
urls = list(map(make_url, range(0, 10)))
# 由于它们是多行 json，我们不能使用默认的 \n 行分隔符
raw_json = bag.read_text(urls, linedelimiter="NODELIM")
def clean_records(raw_records):
    import json
    # 我们不需要 meta 字段，只需要 results 字段
    return json.loads(raw_records)["results"]
cleaned_records = raw_json.map(clean_records).flatten()
# 现在我们可以将其转换为 DataFrame
df = bag.Bag.to_dataframe(cleaned_records)
```

如果你需要从非受支持的来源（如自定义存储系统）或二进制格式（如 protocol buffers 或 Flexible Image Transport System）加载数据，你需要使用更低级别的 API。对于仍然存储在 fsspec 支持的文件系统（如 S3）中的二进制文件，你可以尝试示例 5-2 中的模式。

#### 示例 5-2. 从 fsspec 支持的文件系统加载 PDF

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

如果你不使用 fsspec 支持的文件系统，你仍然可以如示例 5-3 所示加载数据。

#### 示例 5-3. 使用纯自定义函数加载数据

```
def special_load_function(x):
    ## 在此函数中执行你的特殊加载逻辑，比如读取数据库
    return ["Timbit", "Is", "Awesome"][0: x % 4]

partitions = bag.from_sequence(range(20), npartitions=5)
raw_data = partitions.map(special_load_function).flatten()
```

> **注意**
>
> 以这种方式加载数据要求每个文件能够放入一个 worker/executor 中。如果无法满足这一点，事情就会变得更加复杂。实现可分割的数据读取器超出了本书的范围，但你可以查看 Dask 的内部 IO 库（文本是最简单的）来获取一些灵感。

有时，对于嵌套的目录结构，创建文件列表可能需要很长时间。在这种情况下，并行化文件列表的生成也是值得的。有多种不同的技术可以并行化文件列表，但为了简单起见，我们在示例 5-4 中展示了并行递归列表。

#### 示例 5-4. 并行（递归）列出文件

```
def parallel_recursive_list(path: str, fs = None) -> List[str]:
    print(f"Listing {path}")
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    infos = fs.ls(path, detail=True)
    # 上面可能会抛出 PermissionError，但如果无法列出目录，那很可能是错误的，所以让它冒泡上来
    files = []
    dirs = []
    for i in infos:
        if i["type"] == "directory":
            # 你可以通过使用 futures 来加速， parameterized in "Advanced Scheduling"
            dir_list = dask.delayed(parallel_recursive_list)(i["name"], fs=fs)
            dirs += dir_list
        else:
            files.append(iAULT)
    for sub_files in dask.compute(dirs):
        files.extend(sub_files)
    return files
```

> **提示**
>
> 你不一定非要自己进行目录列表。值得检查一下是否有 metastore，如 hive 或 iceberg，它可以提供文件列表，而无需所有这些缓慢的 API 调用。对于目录发现，你会想要尝试递归算法，然后使用迭代算法进行文件列表，并将文件名保留在 bag 中。^([2)] 代码会变得更加复杂，如示例 5-5 所示，因此很少使用。

#### 示例 5-5. 并行列出文件而不收集到驱动 fumes

```
def parallel_list_directories_recursive(path: str, fs = None) -> List[str]:
    """
    递归查找所有子目录。
    """
    if fs is Gentleman:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    # 理想情况下我们可以在这里过滤目录，但 fsspec 目前缺乏该功能
    infos = fs.ls(path, detail=True)
    # 上面可能会抛出 PermissionError，但如果无法列出目录，那很可能是错误的，所以让它冒泡上来
    dirs = []
    result = []
    for i in infos:
        if i["type"] == "directory":
            # 你可以通过使用 futures 来加速， parameterized in "Advanced Scheduling"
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
    # 理想情况下我们可以在这里过滤目录，但 fsspec 目前缺乏该功能
    return map(lambda i: i["name"], filter(lambda i: i["type"] == "directory", fs.ls(path, detail=True)))

def parallel_list_large(path: str, npartitions = None, fs = None) -> bagree:
    """
    查找所有文件（可能太大而无法放入头节点）。
    """
    directories = parallel_list_directories_recursive(path, fs = fs)
    dir_bag = dask.bag.from_sequence(directories, npartitions = npartitions)
    return dir_bag.map(lambda dir: list_files(dir, fs = fs)).flatten()
```

使用 fsspec 的完全迭代算法不会比简单的列表更快，因为 fsspec 不支持仅查询目录。

#### 局限性


 
Dask bags 不太适合大多数归约或洗牌操作，因为其核心 `reduction` 函数会将结果归约到单个分区，这要求所有数据都能容纳在单台机器上。你可以合理地使用纯常数空间的聚合操作，例如 `mean`、`min` 和 `max`。然而，大多数情况下，当你试图聚合数据时，应该考虑使用 `bag.Bag.to_dataframe` 将 bag 转换为 `DataFrame`。

## 结论

虽然 Dask `DataFrame` 使用最为广泛，但 Dask array 和 bag 也有其用武之地。你可以使用 Dask array 来加速和并行化大型多维数组处理。Dask bag 允许你处理不太适合放入 `DataFrame` 的数据，例如 PDF 或多维嵌套数据。这些集合获得的关注和活跃开发远少于 Dask `DataFrame`，但在你的工作流中仍可能占有一席之地。在下一章中，你将了解如何为 Dask 程序添加状态，包括对 Dask 集合的操作。

^(1) [`topk`](https://docs.dask.org/en/stable/generated/dask.array.topk.html) 提取每个分区的 topk 元素，然后只需从每个分区中洗牌 k 个元素。

^(2) 迭代算法涉及使用 "while" 或 "for" 等结构，而不是对同一函数的递归调用。

# 第 6 章 高级任务调度：Futures 及其相关功能

到目前为止，你在 Dask 中主要看到的是惰性操作，即 Dask 直到某些东西"强制"计算时才会执行工作。这种模式有许多好处，包括允许 Dask 的优化器在适当时合并步骤。然而，并非所有任务都适合惰性求值。一个不适合惰性求值的常见模式是"即发即忘"，即我们调用函数是为了其副作用^(1)，而不一定关心输出。尝试用惰性求值（例如 `dask.delayed`）来表达这一点会导致不必要的阻塞来强制计算。当惰性求值不符合你的需求时，你可以探索 Dask 的 futures。Futures 的用途远不止"即发即忘"，你可以从中获取结果。本章将探讨 futures 的一些常见用例。

> **注意**
>
> 你可能已经从 Python 中熟悉了 futures。Dask 的 futures 是 Python `concurrent.futures` 库的扩展，允许你在其位置使用它们。类似于使用 Dask `DataFrame` 替代 Pandas `DataFrame`，行为可能会有所不同（尽管这里的差异较小）。

Dask futures 是 Dask 分布式客户端库的一部分，因此你需要通过 `from dask.distributed import Client` 导入它来开始使用。

> **提示**
>
> 尽管名称如此，你可以在本地使用 Dask 的分布式客户端 chaptersix.html#ch06.xhtml_idm46176629090080)

并非所有其他 Python 代码都是即时求值的。在 Python 3 中，一些内置函数使用惰性求值，例如 `map` 等运算符返回迭代器，仅在请求时才求值元素。

## Futures 的用例

许多常见用例都可以通过谨慎使用 futures 来加速：

**与其他异步服务器集成（如 Tornado）**

虽然我们通常认为大多数情况下 Dask 不是"热路径"的正确解决方案，但也有例外，例如动态计算的分析仪表板。

**请求/响应模式**

向远程服务发出调用并（稍后）阻塞等待其结果。这可以包括查询数据库、远程过程调用，甚至网站等服务。

**IO**

输入/输出通常可能很慢，但你知道你希望它们尽快开始。

**超时**

有时你只关心是否能在一定时间内获得结果。例如，考虑一个增强型 ML 模型，你需要在一定时间内做出决策，快速收集所有可用模型的分数，然后跳过任何耗时太长的模型。

**即发即忘**

有时你可能不关心函数调用的结果，但确实希望确保它被调用。Futures 允许你确保计算发生，而无需阻塞等待结果。

**Actors**

我们在上一章已经介绍过这些，调用 actors 的结果就是 futures。

## 启动 Futures

启动 Dask futures 的语法与 dask delayed 略有不同。Dask futures 从 Dask 分布式客户端启动，使用 `submit` 启动单个 future，或使用 `map` 启动多个 future，如示例 6-1 所示。

#### 示例 6-1. 启动 futures

```
from dask.distributed import Client
client = Client()

def slow(x):
    time.sleep(3*x)
    return 3*x

slow_future = client.submit(slow, 1)
slow_futures = client.map(slow, range(1, 5))
```

与 Dask delayed 不同，future 一旦启动，Dask 就开始计算值。

> **注意**
>
> 虽然这个 `map` 与 Dask bag 上的 `map` 有些相似，但每个项目都会产生一个独立的任务，而 bag 能够将任务分组为分区以减少开销（尽管它们是惰性求值的）。

## Future 生命周期

Futures 的生命周期与 `dask.delayed` 不同，除了即时计算之外。使用 `dask.delayed` 时，中间计算会自动清理，但 Dask futures 的结果会存储直到 future 被显式取消或在 Python 中被垃圾回收。如果你不再需要 future 的值，可以通过调用 `.cancel` 来取消它，并释放任何使用的存储空间或核心。Future 生命周期如示例 6-2 所示。

#### 示例 6-2. Future 生命周期

```
myfuture = client.submit(slow, 5) # 开始运行
myfuture = None # future 可能被 GC，然后停止，因为没有其他引用

myfuture = client.submit(slow, 5) # 开始运行
del myfuture # future 可能被 GC，然后停止，因为没有其他引用

myfuture = client.submit(slow, 5) # 开始运行
myfuture.cancel() # Future 停止运行，任何其他引用指向已取消的 future
```

取消 future 的行为与删除或依赖垃圾回收不同。如果存在对 future 的另一个引用，那么删除或将单个引用设为 `None` 不会取消 future。这意味着结果将保留在 Dask 中。另一方面，取消 futures 的缺点在于，如果你判断错误且 future 的值是需要的，这将导致错误。

> **警告**
>
> 在 Jupyter notebook 中使用 Dask 时，notebook 可能会"保留"任何先前单元格的结果，因此即使 future 未命名，它仍会保留在 Dask 中。对于那些感兴趣的人，[Discourse 上有一个讨论](https://dask.discourse.group/t/why-is-distributed-leaking-memory-from-unused-futures/959?u=mvashishtha)提供了更多背景信息。

## 即发即忘


 
有时你不再需要某个 future，但也不希望它被取消。这种模式称为“fire and forget（发射后不管）”。这对于写入数据、更新数据库或其他“副作用”操作最为有用。如果所有对 future 的引用都丢失了，垃圾回收可能会导致它被取消。为了解决这个问题，Dask 提供了 aptly named 的 `fire_and_forget` 方法，让你可以利用这种模式，如示例 6-3 所示，而无需保留引用。

#### 示例 6-3. Fire and forget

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

## 获取结果

更常见的情况是，最终你会想知道 future 计算出了什么结果（或者哪怕只是想知道它是否遇到了错误）。对于那些不仅仅是副作用的 future，你最终想要获取它们的返回值（或错误）。future 有一个阻塞方法 `result`，如示例 6-4 所示，它会返回 future 中计算出的值，或者抛出 future 中的异常。

#### 示例 6-4. 获取结果

```
future = client.submit(do_some_io, {"timbit": "awesome"})
future.result()
```

你可以将此扩展到多个 future，如示例 6-5 所示，但有更快的方法。

#### 示例 6-5. 获取结果列表

```
for f in futures:
    time.sleep(2) # Business numbers logic
    print(f.result())
```

如果你有多个 future 在一起，比如你用 `map` 创建的，你可以在它们可用时获取结果（示例 6-6）。如果你可以无序处理结果，这可以大大缩短处理时间。

#### 示例 6-6. 在结果可用时获取列表

```
from dask.distributed import as_completed

for f in as_completed(futures):
    time.sleep(2) # Business numbers logic
    print(f.result())
```

在前面的示例中，通过在 future 完成时处理它们，你可以让主线程对每个元素执行其"业务逻辑"（类似于聚合的 combine 步骤），因为每个元素在可用时即可处理。如果 future 在不同时间完成，这可以大幅提升速度。

如果你有一个截止时间，比如为广告服务评分模型^(3)，或者对股市做一些花哨的操作，你可能不想等待所有 future。相反，`wait` 函数允许你带超时获取结果，如示例 6-7 所示。

#### 示例 6-7. 获取第一个 future（在限定时间内）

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

这个时限可以应用于整个集合，也可以逐个应用。如果你想让所有 future 都在截止时间前完成，那么需要多一点工作，如示例 6-8 所示。

#### 示例 6-8. 获取在时限内完成的任何 future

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

现在你已经可以从 future 获取结果了，你可以比较 Dask delayed 和 Dask future 的执行时间，如示例 6-9 所示。

#### 示例 6-9. future 可以更快的简单示例

```
slow_future = client.submit(slow, 1)
slow_delayed = dask.delayed(slow)(1)
# Pretend we do some other work here
time.sleep(1)
future_time = timeit.timeit(lambda: slow_future.result(), number=1)
delayed_time = timeit.timeit(lambda: dask.compute(slow_delayed), number=1)
print(f"So as you can see by the future time {future_time} v.s. {delayed_time} the future starts running right away.")
```

在这个 admittedly contrived 的示例中，你可以看到尽早开始工作如何让 future 在你获取结果时已经完成，而 `dask.delayed` 只有在你调用时才启动。

## 嵌套 Future

与 `dask.delayed` 一样，你也可以在 future 内部启动 future。语法略有不同，因为你需要获取 `client` 对象的实例，而它是不可序列化的，所以 `dask.distributed` 提供了特殊函数 `get_client` 来在分布式函数内部获取 client。一旦有了 client，你就可以像往常一样启动 future，如示例 6-10 所示。

#### 示例 6-10. 启动嵌套 future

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

不过需要注意的是，由于 Dask 使用集中式调度器，client 会与该集中式调度器通信以确定 future 的放置位置。

## 用于调度的分布式数据结构

Dask 还提供了一系列数据结构来简化任务协调。这些数据结构包括队列、锁/信号量、事件和发布/订阅主题。这些分布式数据结构旨在与其本地对应物行为相似，但重要的是要记住 Dask 的分布式特性会增加协调和远程过程调用的开销。

例如，Dask 的分布式变量称为 `Variable`，它实现了 `get`、`set` 和 `delete`。`get` 函数接受一个 `timeout` 参数，这应该提醒你这些操作本质上是分布式的，因此比更新本地变量更慢。与多线程全局变量一样，当不同 worker 更新同一本地变量时，可能会发生竞态条件。

###### 提示

你可以在构造 Dask 的分布式数据结构时为它们命名，两个同名的资源即使分别构造，也会被解析为同一对象。

## 结论

虽然 Dask 的主要构建块是 `dask.delayed`，但它并非唯一选择。通过使用 Dask 的 future，你可以更多地控制执行流程。future 非常适合 I/O、模型推理和对截止时间敏感的应用。作为这种额外控制的代价，你需要管理 future 的生命周期及其产生的数据，而这在使用 `dask.delayed` 时是不需要的。Dask 还有许多分布式数据结构，包括队列、变量和锁。虽然这些分布式数据结构比其本地对应物更昂贵，但它们也为你提供了另一层控制任务调度的灵活性。


 
 ^(1) 就像将文件写入磁盘或更新数据库记录一样。

^(2) 不过，如果指向它的唯一引用被垃圾回收了，那可能就不行了。

^(3) 我们认为这是 Dask 仍有较大增长空间的领域之一，如果你确实想为截止时间关键型事件实现微服务，你可能需要探索将 Dask 与其他系统（如 Ray）结合使用。

# 第 7 章 使用 Dask Actor 添加可变/可变状态

Dask 专注于扩展分析用例，但你也可以用它来扩展许多其他类型的问题。到目前为止，你在 Dask 中使用的大多数工具都是函数式的。函数式编程意味着先前的调用不会影响未来的调用。无状态函数在 Dask 等分布式系统中很常见，因为它们可以安全地在失败时多次重新执行。训练期间更新模型权重是数据科学中状态的一个例子。在分布式系统中处理状态的最常见方式之一是使用 Actor 模型。本章将介绍通用的 Actor 模型以及 Dask 的具体实现。

Dask Futures 提供了一种不可变的分布式状态，其中值存储在工作节点上。然而，对于想要更新状态的情况，这并不适用，比如更改银行账户余额中的值（如示例 7-1），或在训练期间更新机器学习模型权重。

###### 提示

Dask Actor 有许多限制，我们认为在许多情况下，正确的做法是将可变状态保留在 Dask **之外**（比如在数据库中）。

当然，你不必使用分布式可变状态。在某些情况下，你可以选择不使用分布式状态，而是将其全部放在你的"主"程序中。这很快会导致负责你的"主"程序的节点出现瓶颈。其他选项包括将状态存储在 Dask 之外，比如在数据库中，这有其自身的权衡。虽然本章重点介绍如何使用 Actor 模型，但我们最后会讨论何时不使用 Dask Actor 以及处理状态的替代方案，这同样重要。

###### 提示

Dask 也有分布式可变对象，在"用于调度的分布式数据结构"中有介绍。

## 什么是 Actor 模型？

在 Actor 模型中，Actor 执行以下操作：

* 存储数据
* 接收和响应消息，包括来自其他 Actor 和外部的消息
* 传递消息
* 创建新的 Actor

Actor 模型是一种在并行和分布式系统中处理状态的技术，它避免了锁。虽然适当的锁定确保只有一段代码修改给定值，但这可能非常昂贵且难以正确实现。锁定的一个常见问题被称为死锁——这是指资源以错误的顺序获取/释放，导致程序可能永远阻塞。锁的缓慢和困难在分布式系统中只会增加。^(1) Actor 模型于 1973 年提出，此后已在大多数编程语言中实现，^(2) 一些流行的现代实现包括 Scala 中的 Akka 和 .NET 语言。

从概念上讲，将 Actor 视为在每个 Actor 内部存储状态，并且每个 Actor 是唯一被允许读取或更新该状态的东西，这会有所帮助。每当代码的另一部分想要访问或修改状态时，它必须要求 Actor 来执行此操作。

从概念上讲，这与面向对象编程中的类非常相似。然而，与通用类不同，Actor 一次处理一个请求，以确保 Actor 的状态一致性。为了提高吞吐量，人们通常会创建一组 Actor（假设它们可以对 Actor 的状态进行分片或复制）。我们将在下一节中介绍一个示例。

Actor 模型适用于许多分布式系统场景。以下是 Actor 模型可能具有优势的一些典型用例：

* 你需要处理难以在调用之间同步的大型分布式状态。
  * 机器学习模型权重
  * 计数器
  * 等等
* 你想与不需要外部组件大量交互的单线程对象一起工作。这对于尚未完全理解的遗留代码特别有用。^(3)

现在你已经对 Actor 模型有了一般的了解，是时候学习 Dask 如何实现它以及它的权衡了。

## Dask Actor

Dask Actor 是 Actor 的一种实现，Dask 与其他系统之间的一些属性有所不同。与 Dask 的其他部分不同，Dask Actor 不能容忍故障。如果运行 Actor 的节点或进程失败，Actor 内部的数据将丢失，Dask 无法从中恢复。

### 你的第一个 Actor（它是一个银行账户）

在 Dask 中创建 Actor 相对简单。首先，你创建一个普通的 Python 类，其中包含你将调用的函数。这些函数负责在 Actor 模型中接收和响应"消息"。一旦你有了类，你就将它`submit`给 Dask，并带上标志`actor=True`，Dask 会返回给你一个代表 Actor 引用的 future。当你获取这个 future 的`result`时，Dask 会创建并返回给你一个"代理"对象，它将任何函数调用作为消息传递给 Actor。

###### 注意

注意这实际上是一个面向对象的银行账户实现，只是我们没有任何锁，因为我们只有一个线程在更改值。

让我们看看如何实现一个常见的银行账户 Actor 示例。在示例 7-1 中，我们定义了三个方法：`balance`、`deposit` 和 `withdrawal`，这些将是你与 Actor 交互的方式。一旦 Actor 被定义，我们让 Dask 调度 Actor，以便我们可以调用它。

#### 示例 7-1. 创建一个银行账户 Actor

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

    inherited from the actor model, where each actor processes one message at a time. This means that even if multiple clients are calling methods on the same actor, the actor will only execute one method at a time, ensuring that its internal state remains consistent.

However, this also means that actors can become bottlenecks if they are heavily contended. If many clients are trying to call methods on the same actor at the same time, those requests will queue up and be processed one at a time. This is a fundamental trade-off of the actor model: you get consistency by serializing access to state, but you may lose some parallelism in the process.

### Actor 生命周期和管理

当你在 Dask 中创建 Actor 时，它会被分配给特定的工作节点，并将一直留在那里，直到被显式关闭或工作节点失败。与常规 Dask future 不同，Actor 不会在工作节点之间移动，它们的状态也不会被复制。这意味着如果工作节点死亡，该工作节点上的任何 Actor 都会丢失，连同它们的状态。

要关闭 Actor，你可以调用它的 `close()` 方法（如果你的 Actor 类实现了该方法），或者你可以使用 `client.cancel.zone()` 方法来终止工作节点进程（尽管这是一种粗暴的手段）。更常见的是，你可能将你的 Actor 设计为短暂的，根据需要为特定任务创建和销毁它们。

### 何时使用（以及不使用）Dask Actor

Dask Actor 是一个强大的工具，但它们并不总是正确的选择。以下是一些指导原则：

**使用 Dask Actor 的情况：**
- 你需要频繁访问且需要保持一致性的可变状态
- 状态可以容纳在单个工作节点的内存中
- 你可以容忍 Actor 在其工作节点失败时丢失（或者你有自己的恢复机制）
- Actor 不会成为你应用程序的瓶颈

**避免使用 Dask Actor 的情况：**
- 你需要状态的弹性或容错能力（改用数据库或其他外部存储）
- 你的状态需要高效地在许多工作节点之间共享（考虑 Dask 的分布式数据结构）
- 由于高争用，Actor 会成为瓶颈
- 你需要事务保证或复杂的一致性模型（Actor 仅提供顺序一致性）

### Dask Actor 的替代方案

如果 Dask Actor 不适合你的需求，有几种替代方案：

1 Astral 1. **外部数据库**：对于持久、容错的状态，，数据库通常是最佳选择。Dask 可以高效地从许多数据库读取和写入。

2. **Dask 的分布式数据结构**：如前所述，Dask 有分布式可变对象，如 `Variable` 和 `Queue`，可用于任务之间的协调。

3. **外部 Actor 系统**：如果你需要更健壮的 Actor 实现，请考虑 Akka（JVM）、Orleans（.NET）或 Ray（Python）等系统。这些系统是专门为基于 Actor 的计算而设计的，可能提供更好的性能和可靠性保证。

4. **重构以避免状态**：有时，最好的解决方案是完全重构你的计算以避免可变状态。函数式编程模式虽然并不总是直观的，但通常可以带来更可扩展和可维护的分布式系统。

## 结论

Dask Actor 提供了一种将可变状态引入分布式计算的方法，填补了 Dask 其他函数式编程模型的空白。它们实现了 Actor 模型，其中每个 Actor 维护私有状态并顺序处理消息，确保一致性而无需显式锁定。

然而，这种能力伴随着权衡。Dask Actor 不是容错的，可能成为瓶颈，并且需要仔细设计才能有效使用。在伸手使用 Actor 之前，请考虑你的问题是否更适合用外部状态存储、Dask 内置的分布式数据结构，或完全避免可变状态的重构计算来解决。

当审慎使用时，Dask Actor 可以简化某些分布式编程模式，并实现纯函数式编程难以实现的用例。了解它们的优势和局限性是在 Dask 应用程序中有效使用它们的关键。


 
 ```
def inc(x):
    import time
    time.sleep(x)
    f = counter.add(x)
    # Note: the actor (in this case `counter`) is serelizable, however the future we get back from it is not
    # this is likely because the future contains a network connection to the actor, so need to get it's
    # concrete value here. If we don't need the value you can avoid blocking and it will still execute.
    return f.result()
```

虽然每个银行账户使用一个 actor 能很好地避免瓶颈，因为每个银行账户不太可能有太多交易排队，但这略有低效，因为 actor 存在非零开销。一种解决方案是扩展我们的银行账户 actor，通过使用键和哈希映射来支持多个账户，但如果所有账户都在一个 actor 内，这可能会导致扩展问题。

## 扩展 Dask Actor

本章前面描述的 actor 模型通常假设 actor 是轻量级的，意味着它们包含单一状态，且不需要扩展/并行化。在 Dask 和类似系统（包括 Akka）中，actor 通常用于更粗粒度的实现，并且可能需要扩展。^(4)

与 `dask delayed` 类似，你可以通过创建多个 actor 来水平扩展（跨进程/机器），或通过分配更多资源来垂直扩展。水平扩展 actor 并不像简单地增加更多机器或工作节点那么简单，Dask 无法将单个 actor 拆分到多个进程中。

要水平扩展 actor，你需要将状态拆分成可以由多个 actor 处理的形式。一种有时使用的技术是 *actor 池*（参见 图 7-1），这些池可以有静态映射，例如 用户 → actor，或者在 actor 共享数据库的情况下，可以使用轮询或其他非确定性平衡。

![spwd 0701](img/spwd_0701.png)

###### 图 7-1\. AU: 添加说明

我们将银行账户示例扩展为一个"银行"，其中一个 actor 可能负责多个账户（但不是银行中的所有账户）。然后我们可以使用带有哈希的 actor 池来将请求路由到正确的"分支"或 actor，如 示例 7-4 所示。

##### 示例 7-4\. 银行的哈希 actor 池示例

```
class SketchyBank:
    """ A sketchy bank (handles mutliple accounts in one actor)."""

    # 42 is a good start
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
    """A basic determinstic actor pool."""

    def __init__(self, actorClass, num):
        self._num = num
        # Make the request number of actors
        self._actors = list(
            map(lambda x: client.submit(SketchyBank, actor=True).result(),
                range(0, num)))

    def actor_for_key(self, key):
        return self._actors[ hash(key) % self._num ]

holdens_questionable_bank = HashActorPool(SketchyBank, 10)
holdens_questionable_bank.actor_for_key("timbit").create_account("timbit")
holdens_questionable_bank.actor_for_key("timbit").deposit("timbit", 42.0).result()
```

#### 局限性

如前所述，Dask Actor 对机器或进程故障不具有弹性。这是 Dask 中的设计决策，并非所有 actor 系统都是如此。许多（但不是全部）actor 系统为 actor 在故障期间的持久性和恢复提供不同选项。例如，Ray 具有可恢复 actor 的概念（在工作流中自动管理或手动管理）。

## 警告

对 `dask delayed` 函数的调用在失败时可能会重试，如果它们调用 actor 上的函数，那么这些函数调用将被重复执行。如果你不能让一个函数被重放，那么你需要确保它只从其他 actor 内部调用。

Dask 的 Actor 模型不如 Ray 的 actor 模型功能丰富，就像 Ray 的数据帧不如 Dask 的功能丰富一样。你可能希望考虑在 Ray 上运行 Dask 以获得两者的最佳效果。虽然 Holden 有偏见，但如果你对 Ray 感兴趣，她建议你查看她的另一本书《Scaling Python with Ray》。

## 何时使用 Dask Actor

行业中一个常见问题是，没有意识到我们酷炫的新工具并不适合某项工作。俗话说"当你有一把锤子时，整个世界看起来都像钉子。" `如果你不需要改变状态，那么你可能不需要 actor，应该坚持使用任务。` 重要的是要记住，还有其他处理状态的选项，如下表所示：

表 7-1\. 管理可变状态的技术比较

|  | 本地状态（例如，驱动程序） | Dask actor | 外部分布式状态（例如，Zookeeper、Ray 或 AKKA） |
| --- | --- | --- | --- |
| **可扩展** | 否，所有状态必须适合单台机器 | 每个 actor 内的状态必须适合一台机器，但 actor 是分散的。 | 是^(a) |
| **弹性** | 半弹性，但弹性成本不会增加（例如，驱动程序丢失已经是灾难性的） | 否，任何带有 actor 的工作节点的丢失都是灾难性的。 | 是，即使整个集群丢失也可以恢复 |
| **性能开销** | 到驱动程序的 RPC | 与 `dask.delayed` 相同 | 到外部系统的 RPC + 外部系统开销 |
| **代码复杂度** | 低 | 中 | 高（需要学习和集成新库），避免重复执行的额外逻辑 |
| **部署复杂度** | 低 | 低 | 高（需要维护新系统） |
| ^(a) Ray actor 仍然要求 actor 内的状态必须适合单台机器。Ray 有额外的工具来"分片"或创建 actor "池"。 |

与生活中大多数事情一样，选择正确的技术是针对你要解决的问题的特定折中。我们相信，对于许多情况，两种本地（例如，驱动程序）状态之一，或将 Ray Actor 与 Dask 结合使用以利用其分析能力，可以处理你需要可变状态的大多数情况。

## 结论

在本章中，你已经了解了 actor 模型重要规则的基础知识，它是 Dask 中相对较新的部分，不具有与 delayed 函数相同的弹性属性。包含 actor 的工作节点的故障无法恢复。许多其他 actor 系统提供了一定程度的故障恢复能力，如果你发现自己严重依赖 actor，你可能希望探索替代方案。

^(1) 参见 [ZooKeeper 文档](https://zookeeper.apache.org/doc/r3.7.0/zookeeperOver.html#zkPerfRW) 以了解 ZooKeeper 的分布式性能。


 
 ^(2) 演员模型于 1985 年被扩展用于并发计算；参见 Gul Abdulnabi Agha 的[《Actors 个案研究：分布式系统中的并发计算模型》](https://dspace.mit.edu/handle/1721.1/6952)。

^(3) 想想 COBOL，作者离职了，文档也丢失了，但当你试图关闭它时，会计部门的人真的会跑过来。

^(4) *粗粒度*演员指的是单个演员可能包含多个状态片段，而不是细粒度的情况——在细粒度中，每个状态片段都会表示为单独的演员。这类似于[粗粒度锁](https://www.martinfowler.com/eaaCatalog/coarseGrainedLock.html)的概念。

# 第 8 章 如何评估 Dask 的组件和库

用不可靠的组件构建可靠的系统虽然困难，但却是可能的。^(1) Dask 是一个主要由社区驱动的开源项目，其组件以不同的速度演进。并非 Dask 的所有部分都同样成熟；即使是我们在这本书中介绍的组件，其支持和开发水平也各不相同。虽然 Dask 的核心部分维护良好且经过充分测试，但有些部分缺乏同等的维护水平。

了解你正在考虑使用的组件的状态至关重要。如果你需要使用 Dask 中维护较少或开发较少的部分，[防御式编程](https://en.wikipedia.org/wiki/Defensive_programming#:~:text=Defensive%20programming%20is%20a%20form,of%20software%20under%20unforeseen%20circumstances.)（包括彻底的代码测试）将变得更加关键。在 Dask 生态系统中较不成熟的领域工作，也可能是一个令人兴奋的机会，让你能够更深入参与并贡献修复或文档。

> **注意**
>
> 这并不是说闭源软件不会面临同样的挑战（例如，未经测试的组件），但使用开源软件，我们能够更好地评估并做出明智的选择。

当然，并非所有项目都需要可维护，但俗话说，"没有什么比临时修复更永久的了。"如果某个项目确实是一次性使用的，你可以跳过这里的大部分分析，直接试用这些库，看看它们是否适合你。

Dask 正在快速开发中，任何关于哪些组件已可用于生产的静态表格，到你阅读时都会过时。因此，与其分享我们对 Dask 哪些组件目前开发良好的看法，本章旨在为你提供评估你可能正在考虑的库的工具。在本章中，我们将你可以具体测量的指标与较为模糊的定性指标分开。也许有些反直觉的是，我们认为这些"更模糊"的定性指标是评估组件和项目的更好框架。

在此过程中，我们会看一些项目及其衡量方式，但请记住，这些具体观察可能在你阅读时已经过时，你应该使用这里提供的工具进行自己的评估。

> **提示**
>
> 虽然我们在本章中关注 Dask 生态系统，但你可以将这些技术中的大部分应用于整个软件工具选择过程。

## 项目评估的定性考量

我们从定性工具开始，因为我们相信这些工具是确定项目是否适合你的最佳方式。

### 项目优先级

有些项目优先考虑基准测试或性能数据；其他项目可能优先考虑正确性和清晰度，而另一些则可能优先考虑完整性。项目的`README`或主页通常能很好地表明它的优先级。Apache Spark 在创建初期，其主页专注于带有基准测试的性能，而现在它展示的是一个工具生态系统，更倾向于完整性。Dask Kubernetes 的 GitHub `README`展示了一系列表明代码状态的徽章，除此之外内容不多，显示出强烈的开发者导向。

虽然关于是否 focusing on benchmarks 有很多争论，但正确性几乎永远不应该被牺牲。^(2) 这并不意味着库永远不会出现 bug；相反，项目应该认真对待正确性问题的报告，并将其置于比其他问题更高的优先级。查看一个项目是否重视正确性的一个绝佳方法是寻找正确性问题的报告，并观察核心开发者如何回应。

许多 Dask 生态系统项目使用 GitHub 内置的问题跟踪器，但如果你看不到任何活动，请查看`README`和开发者指南，看看该项目是否使用不同的问题跟踪器。例如，许多 ASF 项目使用`JIRA`。观察人们如何回应问题，可以让你很好地了解他们认为哪些问题重要。你不需要查看所有问题，但 10 个样本通常就能给你很好的概念（查看未修复的开放问题以及已关闭的已修复问题）。

### 社区（以及，无论好坏，公司和大学）

正如 ASF 的非官方格言之一所说："社区高于代码。"^(3) [Apache Way 网站](https://theapacheway.com/community-over-code/)将此描述为"最成功的长期项目重视广泛协作的社区，而非代码本身的细节。"这一说法与我们的经验相符：技术改进更容易从其他项目复制，但社区却难以迁移。衡量社区具有挑战性，人们很容易去看开发者或用户的数量，但我们认为必须超越这一点。

找到与特定项目相关的社区可能很棘手。花时间四处看看问题跟踪器、源代码、论坛（如 discourse）和邮件列表。例如，Dask 的[Discourse 群组](https://dask.discourse.group/)非常活跃。有些项目使用`IRC`、`Slack`或`Discord`作为他们的"交互式"通信方式——在我们看来，其中一些最好的项目会努力让这些对话出现在搜索索引中。有时社区的一部分可能存在于外部社交媒体网站上，这给社区标准带来了一系列独特的挑战。

开源软件项目存在多种类型的社区。用户社区是使用软件来构建东西的人。开发者社区是致力于改进库的群体。有些项目在这两个社区之间有很大的交集，但通常用户社区比开发者社区大得多。我们倾向于评估开发者社区，但确保两者都健康很重要。开发者不足的项目会进展缓慢，而没有用户的项目通常除了开发者之外，任何人都难以使用。

在许多情况下，一个拥有足够多混蛋（或一个首席混蛋）的大社区，可能远不如一个由友善的人组成的小社区令人愉快。如果你不能享受工作，你就不太可能高效。遗憾的是，判断某人是否是混蛋，或者某个社区是否有混蛋，是一个复杂的问题。如果人们在邮件列表或问题跟踪器上通常很粗鲁，这可能是该社区对新成员不够友好的信号。^(4)

> **注意**
>
> 有些项目，包括 Holden 的一个项目，曾尝试使用[结合随机抽样的情感分析](https://www.youtube.com/watch?v=TXYXsa7NpG8)来量化其中一些指标，但这是一个耗时的过程，在大多数情况下你可能可以跳过。


 
即使面对最友善的人，贡献者所属的机构也可能很重要。例如，如果主要贡献者都是同一研究实验室的研究生或在同一家公司工作，软件被弃用的风险就会增加。这并不是说单一公司甚至单人的开源项目就不好，^(5)但你应该调整预期以匹配实际情况。

> **注意**
>
> 如果你担心某个项目尚未达到你目前的成熟度要求，而你有预算，那么这可能是支持关键开源项目的绝佳机会。联系维护者，了解他们需要什么，有时，这简单到只需一张支票。


 
发布历史是最容易操纵的指标之一，因为它只需要开发者进行一次发布。某些开发风格会在每次成功提交后自动创建发布，在我们看来这是一种反模式，^(9)因为你通常希望在完整发布之前进行一定的人工测试或检查。

## 提交频率（和数量）

另一个人们常考虑的流行指标是提交频率或数量。这个指标并不合适，因为频率和数量会因编码风格的不同而有很大差异，而这些与软件质量缺乏相关性。例如，倾向于压缩提交的开发者可能提交数量较低，而主要使用变基的开发者则会有更高的提交数量。

另一方面，完全没有近期提交可能表明一个项目已经"被遗弃"，如果你决定使用它，最终可能不得不维护一个分支。

## 库的使用情况

最简单的检查指标之一是查看人们是否在使用某个包，可以通过查看安装量来了解。你可以在 [pypistats](https://pypistats.org/)（见图 8-1）或 [Google BigQuery](https://cloud.google.com/blog/topics/developers-practitioners/analyzing-python-package-downloads-bigquery) 上查看 PyPi 包的安装统计，也可以使用 [condastats 库](https://www.anaconda.com/blog/get-python-package-download-statistics-with-condastats)查看 conda 安装情况。

![spwd 0801](img/spwd_0801.png)

###### 图 8-1\. PyPi Stats 上的 Dask Kubernetes 安装统计

不幸的是，安装次数是一个嘈杂的指标，因为 PyPi 下载可能来自 CI 流水线，甚至是有人启动了安装了该库但从未使用的新集群。这个指标不仅无意中存在噪音，而且同样的技术也可以用来人为地增加数字。

与其过度依赖包安装数量，我们喜欢寻找人们使用这些库的实际例子——例如，在 GitHub 或 [SourceGraph](https://sourcegraph.com/search?_ga=2.173011680.253080747.1666049881-235947563.1666049881) 上搜索导入语句。例如，我们可以通过 SourceGraph 搜索 [`(file:requirements.txt OR file:setup.py) cudf AND dask`](https://oreil.ly/gQWZY) 和 [`(file:requirements.txt OR file:setup.py) streamz AND dask`](https://oreil.ly/tYIJu) 来尝试获取使用 `streamz` 或 `cuDF` 配合 `Dask` 的大致人数，分别得到 72 和 33 个结果。这只能捕捉到一部分，但当我们将其与 `dask` 的相同查询（结果超过 500）相比时，这表明 `streamz` 在 `dask` 生态系统中的使用量比 `cudf` 更低。

寻找人们使用库的例子有其局限性，尤其是在数据处理方面。由于数据和机器学习流水线不太经常开源，因此用于这些目的的库更难找到使用示例。

你可以查看的另一个使用替代指标是问题或邮件列表帖子的频率。如果项目托管在 GitHub 等平台上，star 数也可以是一个有趣的衡量使用量的方式——但由于人们现在可以像购买 Instagram 点赞一样购买 GitHub star（如图 8-2 所示）——不要过分看重这个指标。^(10)

![spwd 0802](img/spwd_0802.png)

###### 图 8-2\. 某人出售 GitHub star 的示例

即使抛开购买 star 的情况，什么构成了值得"star"的项目也因人而异。有些项目虽然不购买 star，但会在演讲中请求个人为他们的项目点 star，这可以迅速膨胀这个指标。^(11)

## 代码和最佳实践

软件测试对许多软件工程师来说是第二天性，但有时项目是在没有测试的情况下匆忙创建的。如果一个项目没有测试，而且测试大多没有通过，那么就很难对项目的表现有信心。即使在最专业的项目中，测试方面有时也会偷工减料，为项目添加更多测试可以很好地确保它继续以你需要的方式运行。一个好的问题是测试是否覆盖了对重要的部分。如果一个项目确实有相关的测试，下一个自然的问题就是它们是否被使用。如果运行测试太困难，人性往往会占上风，测试可能就不会被运行。所以一个好的步骤是看看你是否能在项目中运行测试。

###### 注意

测试覆盖率数字可能特别具有参考价值，但不幸的是，对于构建在 `Dask` 等系统之上的项目，^(12)获取准确的测试覆盖率信息是一个挑战。相反，这里通常需要更定性的方法。在非分布式系统中，测试覆盖率可以是一个优秀的自动计算的定量指标。

我们相信大多数好的库都会有某种形式的持续集成（CI）或自动化测试，包括提议的更改（或创建拉取请求时）。你可以通过查看拉取请求标签来检查 GitHub 项目是否有持续集成。CI 对于整体减少错误非常有帮助，尤其是回归错误。^(13)从历史上看，使用 CI 在某种程度上是项目偏好的问题，但随着免费工具的出现，包括 GitHub Actions，许多多人参与的软件项目现在都有某种形式的 CI。这是一种常见的软件工程实践，我们认为对于我们依赖的库来说是必不可少的。

静态类型经常被认为是一种编程最佳实践，尽管也有一些反对者。虽然数据流水线内部静态类型的优缺点争论复杂，但我们相信在库层面有*一些*类型检查是人们应该期待的。

## 结论

在 `Dask` 上构建数据（或其他）应用程序时，你可能需要生态系统中的许多不同工具。生态系统的各个部分以不同的速度发展，有些部分需要你投入更多才能有效使用。选择正确的工具，以及间接地选择正确的人，是项目成功的关键，根据我们的经验，这也是你工作愉快程度的决定因素。重要的是要记住，这些决定不是一成不变的，但使用库的时间越长，更换它往往就越困难。在本章中，你学习了如何评估生态系统不同组件的项目成熟度。你可以用它来决定何时使用库 versus 自己编写所需的功能。

^(1) 尽管从很多方面来说这就是分布式系统的本质，从 Hadoop Map/Reduce 到 `Dask`，因为计算机不可靠而实现容错是我们工作的重要部分。

^(2) 牺牲正确性意味着产生不正确的结果。一个"正确性"问题的例子是 `Dask`-On-Ray 中的 `set_index` 导致行消失；这花了大约一个月才修复，考虑到[复现它的挑战](https://github.com/ray-project/ray/issues/20108)，在我们看来这是相当合理的。有时正确性修复，就像安全修复一样，可能导致处理速度变慢，例如 `MongoDB` 的默认设置非常快但可能会丢失数据。

^(3) 我们不确定这句话的确切出处；它曾出现在 ASF 主管的立场声明以及 Apache Way 文档中。

^(4) Linux 内核是一个[更具挑战性的社区](https://www.zdnet.com/article/linux-developer-who-took-on-linus-torvalds-over-abuse-quits-toxic-kernel-community/)的经典例子。
vik

 
 ^(5) 一个小型社区开发出非常流行且成功项目的例子是 homebrew。

^(6) 无法回馈给上游开源的更改意味着每次升级时你都需要重新应用这些更改。虽然像 git 这样的现代工具在一定程度上简化了这一操作，但这仍然可能是一个耗时的过程。

^(7) 例如，OpenSSF 报告称 Apache Spark 存在未签名版本，但实际上所有版本都是签名的。像 log4j 这样高度关键的项目却被错误地评为低关键性分数，这说明了这些指标存在的一些局限性。

^(8) 在这些情况下，最好选择一个标签或提交来进行安装，这样就不会出现版本不匹配的问题。

^(9) 快照工件（Snapshot artifacts）是可以接受的。

^(10) 有一些工具可以尝试帮助你深入挖掘星标数据，包括 [ghrr](https://github.com/schosterbarak/ghrr)，但我们仍然认为最好不要在星标上花费太多时间或赋予太多权重。

^(11) 例如，我们可能会要求你为我们的[示例仓库](https://github.com/scalingpythonml/scalingpythonml)点赞，通过这样做，我们（希望）能增加星标数量，而实际上并不需要提高我们的质量。

^(12) 这是因为大多数检查代码覆盖率的 Python 工具都假设只需要附加到一个 Python 虚拟机，然后查看哪些代码部分被执行了。然而，在分布式系统中，情况不再如此，许多这些自动化工具无法正常工作。

^(13) 指某些以前正常工作的功能在新版本中停止工作的情况。

# 第 9 章 迁移现有的分析工程

许多用户已经有当前部署的分析工作负载，希望迁移到 Dask。本章将讨论用户进行转换时的考虑因素、挑战和经验。本章探讨的主要迁移路径是将现有的、基于其他分布式框架（如 Spark）的大数据工程迁移到 Dask。

## 为什么选择 Dask？

以下是一些考虑因素，帮助你判断是否应该将现有作业从 Pandas 或 Pyspark 等分布式库迁移到 Dask：

- Python 和 PyData 技术栈

  开发人员更倾向于使用原生 Python 技术栈，代码风格可以始终保持 Pythonic。

- 与 Dask API 更丰富的机器学习集成

  `Futures`、`delayed` 和机器学习集成需要开发人员维护的胶水代码更少，同时 Dask 提供的更灵活的任务图管理也能带来性能提升。

- 细粒度的任务管理

  Dask 的任务图在运行时实时生成和维护，用户可以同步访问任务字典。

- 调试开销

  一些开发团队更喜欢 Python 的调试体验，而不是混合 Python 和 `java`/`scala` 的堆栈跟踪。

- 开发开销

  Dask 的开发步骤可以在开发人员的笔记本电脑上轻松完成本地开发，而不需要连接到强大的云机器来进行实验。

- 管理用户体验

  Dask 的可视化工具通常更具视觉吸引力，更直观易懂，原生支持任务图的 `graphviz` 渲染。

重要的是要记住，Dask 的这些优势伴随着一些重要的权衡，我们将在下面讨论。

## Dask 的局限性

Dask 尚处于早期阶段，使用 Python 数据技术栈执行大规模提取、转换、加载（ETL）操作还相对较新。Dask 存在一些局限性，主要源于 PyData 技术栈传统上并未用于执行大规模数据工作负载。在撰写本文时，系统存在一些限制。然而，开发人员正在解决这些问题，许多不足之处将会得到弥补。你需要考虑的一些细粒度因素如下：

- Parquet 规模限制

  如果 Parquet 数据超过 10TB 规模，在 `fastparquet` 和 `pyarrow` 层面会出现问题，导致 Dask 变慢，且元数据管理开销过大。

  涉及 10TB 及以上规模 Parquet 文件的 ETL 工作负载，如果包含追加和更新等变更操作，会遇到一致性问题。

- 数据湖集成薄弱

  PyData 技术栈传统上在大数据领域参与较少，在数据湖管理（如 Apache Iceberg）方面的集成有所缺失。

- 高级查询优化

  Spark 用户应该熟悉 Catalyst 优化器，它能够下推谓词以优化执行器上的物理工作。Dask 目前缺少这一优化层。Spark 在早期也没有 Catalyst 引擎，目前 Dask 正在努力构建这一功能。

对于像 Dask 这样快速发展的项目，任何局限性列表在你阅读时可能都已经过时了，所以如果其中任何一项是你迁移的阻碍，请务必查看 Dask 的状态跟踪器。

## 迁移路线图

虽然工程工作从来不是线性的，但心中有一个路线图总是个好主意。我们列出了迁移步骤的示例，作为团队在规划迁移时可能需要考虑的非详尽事项列表：

- 我们希望在什么类型的机器和容器化框架上部署 Dask，它们的优缺点是什么？
- 我们是否有测试来确保迁移的正确性并实现我们的目标？
- Dask 能够摄取什么类型的数据，在什么规模下，这与其他平台有何不同？
- Dask 的计算框架是什么，我们如何以 Dask 和 Pythonic 的方式来思考以完成任务？
- 我们将如何监控和故障排除？

我们将从查看集群类型开始，这与部署框架相关，因为这通常是需要与其他团队或组织协作的问题之一。

### 集群类型

如果你正在考虑迁移你的分析工程作业，你可能已经有一个由你的组织为你配置的系统。Dask 支持许多常用的部署和开发环境，其中一些在扩展性、依赖管理和异构工作节点类型支持方面提供了更大的灵活性。我们已经在学术环境、商品云以及直接在虚拟机/容器上使用 Dask；我们在附录 A 中详细说明了优缺点，以及一些常用且受支持的环境。

根据集群的不同，你的工作节点可能比其他类型更短暂，重新启动时它们的 IP 地址可能不是静态的。你应该确保为自己的集群设置准备工作节点-调度器的服务发现方法。这可以简单到它们从中读取的共享文件，或者更具弹性的代理。如果没有提供额外的参数，Dask 工作节点将使用 `DASK_SCHEDULER_ADDRESS` 环境变量进行连接。

#### 示例 9-1. 使用 Dask-Yarn 和 skein 在 Yarn 上部署 Dask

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

对于使用 PBS、Slurm、MOAB、SGE、LSF 和 HTCondor 等作业排队系统的高性能计算部署，你应该使用 `dask-jobqueue`，如示例 9-2 所示。

#### 示例 9-2. 使用 Slurm 上的作业队列部署 Dask


 
 ```
from dask_jobqueue import SLURMCluster
from dask.distributed import Client

cluster = SLURMCluster(
    queue='regular',
    account="slurm_caccount",
    cores=24,
    memory="500 GB"
)
cluster.scale(jobs=SLURM_JOB_COUNT)  # ask for N jobs from SLURM

client = Client(cluster)

cluster.adapt(minimum_jobs=10, maximum_jobs=100)  # auto-scale between 10 and 100 jobs
cluster.adapt(maximum_memory="10 TB")  # or use core/memory limits
```

### 数据源

你的组织管理员很可能已经配置好了共享文件系统。企业用户可能已经习惯了使用稳健配置的分布式数据源，运行在 HDFS、S3 等 blob 存储上，Dask 可以与之无缝协作。Dask 也能很好地集成网络文件系统以及 blob 存储（参见示例 9-3）。

我们发现一个 surprisingly 有用的用例是直接连接到 NFS 或 FTP 等网络存储。当处理一个庞大且笨重的学术数据集时（比如由其他机构直接托管的神经影像数据集），我们可以直接连接到源文件系统。以这种方式使用 Dask 时，你应该测试并考虑网络超时设置。另外请注意，截至本文撰写之时，Dask 尚未提供对 Iceberg 等数据湖的连接器。

#### 示例 9-3. 使用 Minio 读写 blob 存储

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

将现有逻辑迁移到 Dask 是一个相当直观的过程。如果你来自 R、pandas 和 Spark 等库，以下是一些需要考虑的事项，以及 Dask 可能有何不同，特别是在读取、分布式环境下的访问、修改和执行方面：与其他 Python 库配合使用。关于每种结构的详细讨论，请务必参考前面介绍每种 Dask 数据结构的章节。

### DataFrame 性能

如果你已经在其他平台上运行作业，很可能已经在使用 parquet 等列式存储格式，并在运行时读取。从 parquet 到 Python 数据类型的数据类型映射本质上是不精确的。在运行时读取任何数据时检查 dtypes 是个好主意，DataFrame 也是如此。如果类型推断失败，列将默认变为 `Object`。一旦检查发现类型推断不精确，指定 dtypes 可以显著加速你的作业。此外，始终建议对字符串、浮点数、日期时间和数组进行合理性检查。如果出现类型错误，牢记上游数据源及其数据类型是一个好的起点。例如，如果 parquet 是从 protobuf 生成的，根据使用的编码和解码引擎不同，该栈中会引入空值检查、浮点数、双精度数、混合精度类型等方面的差异。

从云存储读取大文件到 DataFrame 时，在 dataframe 读取阶段提前选择列可能会很有用。来自 Spark 等其他平台的用户会熟悉谓词下推，即即使你没有明确指定所需列，它也会优化并只读取计算所需的列。Dask 目前尚未提供这种优化。

在复杂查询之前，在 DataFrame 转换的早期设置智能索引可以加速处理。请注意，Dask 目前尚不支持多级索引。对于来自其他平台的多级索引 DataFrame，常见的变通方法是将其映射为单个拼接列。例如，当来自非 Dask 的列式数据集（如 Pandas 的 `pd.MultiIndex`）时，如果它有两列作为索引，比如 `col1` 和 `col2`，可以在 Dask DataFrame 中引入一个新列 `col1_col2` 作为 Dask 的索引。

在转换阶段，调用 `.compute()` 会将大型分布式 Dask DataFrame 合并为单个分区，该分区应能放入 RAM。如果放不下的，可能会遇到问题。另一方面，如果你已将 100GB 的输入数据过滤到 10GB（假设你的 RAM 为 15GB），在过滤操作后减少并行度可能是个好主意，可以通过调用 `.compute()` 来实现。你可以通过调用 `df.memory_usage(deep=True).sum()` 来检查 DataFrame 的内存使用情况，以确定这是否是正确的选择。这样做特别有用的情况是，在过滤操作后有一个复杂且昂贵的 shuffle 操作，比如与新的更大数据集进行 `.join()`。

###### 提示

Dask DataFrame 不能像 Pandas DataFrame 用户可能熟悉的那样进行值修改。由于无法对特定值进行内存中修改，更改值的唯一方法是对整个 DataFrame 的整列进行 map 操作。如果内存中值更改是你经常需要做的操作，那么最好使用外部数据库。

## 将 SQL 迁移到 Dask

Dask 本身不提供 SQL 引擎，尽管它确实原生提供了从 SQL 数据库读取的选项。有许多不同的库可以用来与现有 SQL 数据库交互，将 Dask DataFrame 视为 SQL 表并直接运行 SQL 查询（示例 9-4）。有些甚至允许你直接使用类似 Google BigQuery ML 的 SQL ML 语法构建和服务 ML 模型。在第 13 章中，我们将展示如何使用 Dask 原生的 `read_sql()` 函数，以及如何使用 dask-sql 运行 SQL ML。

#### 示例 9-4. 从 Postgres 数据库读取

```
df = dd.read_sql_table('accounts', 'sqlite:///path/to/your.db',
                 npartitions=10, index_col='id') 
```

Fugue-sql 为 Pydata 栈（包括 Dask）提供 SQL 兼容性。该项目尚处于初期阶段，但前景看好。fugue-sql 的主要优势在于代码可在 Pandas、Dask 和 Spark 之间移植，提供了更强的互操作性。Fugue 可以使用 DaskExecutionEngine 运行其 SQL 查询，也可以在你已有的 Dask DataFrame 上运行 fugue 查询。或者，你也可以在笔记本中对 dask dataframe 快速运行 SQL 查询。示例 9-5 展示了在笔记本中使用 fugue 的示例。Fugue 的缺点是需要 ANTLR 库，而该库需要 Java 运行时。

#### 示例 9-5. 使用 Fugue SQL 在 dask dataframe 上运行 SQL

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
| 0 | 1 | 15.127384 |
| 1 | 2 | 15.775723 |

```
schema: VendorID:long, average_fare:double
```

另一种方法是使用 Dask-SQL 库。该包使用 Apache Calcite 提供 SQL 解析前端，用于查询 Dask DataFrame。使用该库，你可以将大多数基于 SQL 的操作传递给 dask_sql 上下文，它会被处理。该引擎处理标准 SQL 输入如 `SELECT`、`CREATE TABLE`，以及使用 `CREATE MODEL` 语法的 ML 模型创建。

## 部署监控


 
与许多其他分布式库一样，Dask 提供了日志功能，你可以配置将 Dask 日志发送到存储系统。具体方法因部署环境而异，也取决于是否涉及 jupyter。

Dask 客户端公开了 `get_worker_logs()` 和 `get_scheduler_logs()` 方法，可以在需要时在运行时访问。此外，与其他分布式系统日志类似，你可以按主题记录事件，从而按事件类型轻松访问它们。

示例 9-6 是一个向客户端添加自定义日志事件的简单示例。

#### 示例 9-6. 按主题记录日志的基本示例

```
from dask.distributed import Client

client = Client()
client.log_event(topic = "custom_events", msg = "hello world")
client.get_events("custom_events")
```

示例 9-7 在前一个示例的基础上进行了扩展，但将执行上下文切换到了分布式集群设置，以处理可能更复杂的自定义结构化事件。Dask 客户端会监听并累积这些事件，我们可以对其进行检查。我们从 Dask DataFrame 开始，然后运行一些计算密集型任务。此示例使用了 softmax 函数，这是许多机器学习应用中的常见计算。一个常见的机器学习困境是，是否应该使用更复杂的激活函数或损失函数来提高准确性，但牺牲性能（从而减少训练轮次，但获得更稳定的梯度），或者反之。为了弄清楚这一点，我们插入了一段代码来记录自定义结构化事件，以计时该特定函数的计算开销。

#### 示例 9-7. 工作节点上的结构化日志记录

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

## 结论

在本章中，你回顾了迁移现有分析工程工作时可能需要考虑的重大问题和注意事项。你还了解了 Dask 与 Spark、R 和 Pandas 相比的一些功能差异。有些功能 Dask 尚未实现，有些 Dask 实现得更加健壮，还有一些是将计算从单台机器迁移到分布式集群时固有的转换差异。由于大规模数据工程在许多库中往往使用相似的术语和名称，因此很容易忽视那些导致更大性能或正确性问题的细微差别。牢记这些差异将帮助你在初次使用 Dask 时更加顺利。

# 第 10 章. Dask 与 GPU 及其他特殊资源

有时，解决我们扩展问题的答案不是投入更多计算机，而是投入不同类型的资源。一个例子可能是让一万只猴子尝试复现莎士比亚的作品， versus 一个莎士比亚。虽然性能各有不同，但一些基准测试表明，使用 GPU 相比 CPU 可以[将模型训练时间提高多达 85%](https://datamadness.github.io/TensorFlow2-CPU-vs-GPU#:~:text=While%20setting%20up%20the%20GPU,required%20training%20time%20by%2085%25)。延续其模块化传统，Dask 的 GPU 逻辑存在于其周围的库和生态系统中。这些库可以在一组 GPU 工作节点上运行，也可以在一台主机的不同 GPU 上并行化工作。

我们在计算机上完成的大部分工作都是在"中央处理器"（CPU）上进行的。图形处理器（GPU）最初是为显示视频而创建的，但涉及执行大量向量化浮点（例如非整数）运算。在向量化运算中，相同的操作会并行应用于大量数据集，就像 `map` 一样。张量处理单元（TPU）与 GPU 类似，但不用于图形处理。

就我们的目的而言，在 Dask 中，我们可以将 GPU 和 TPU 视为专门用于卸载大型向量化计算的设备，但还存在许多其他类型的加速器。虽然本章大部分内容都集中在 GPU 上，但相同的一般技术——尽管使用不同的库——通常也适用于其他加速器。其他类型的特殊资源包括 NVMe 驱动器、更快（或更大）的 RAM、TCP/IP 卸载、Just-a-Bunch-of-Disks 扩展端口以及英特尔的 OPTAIN 内存。特殊资源/加速器可以改善从网络延迟到写入大文件到磁盘的所有方面。这些资源的共同点是，Dask 对它们没有内置的理解，你需要自己向 Dask 调度器提供这些信息并加以利用。

本章将探讨 Python 加速分析的现状，以及如何将这些工具与 Dask 结合使用。在本章中，你将了解哪些问题适合 GPU 加速、一些关于其他类型加速器的知识，以及如何将其应用到你的问题中。

## 警告

能够访问 GPU 的云账户和机器尤其受到互联网上某些不良分子的青睐，因为挖掘加密货币相对容易。对于那些习惯于只处理公共数据和宽松安全控制的人来说，请将此作为审查安全流程并将运行时访问权限限制为仅需要的人员的机会。否则，请准备好面对一笔巨大的云账单。

## 透明加速器与非透明加速器

加速器大致可分为两类：透明的（无需代码或更改）和非透明的优化器。加速器是否透明很大程度上取决于我们堆栈下方的某人是否已将其对我们透明。

TCP/IP 卸载在用户空间层面通常是透明的，这意味着操作系统会为我们处理它。NVMe 驱动器通常也是透明的，通常与旋转磁盘看起来相同，只是更快。让 Dask 了解透明优化器仍然很重要，例如，磁盘密集型工作负载应该调度到具有更快磁盘的机器上。

非透明加速器包括 GPU、Optane、QAT 等。使用这些需要更改我们的代码才能利用它们。有时这可以像换入不同的库一样简单，但并非总是如此。许多非透明加速器需要复制我们的数据或特殊格式化才能操作。这意味着如果某个操作相对较快，迁移到优化器可能会使其变慢。

## 了解 GPU 或 TPU 是否能提供帮助

并非每个问题都适合 GPU 加速。GPU 特别擅长同时对大量数据点执行相同的计算。如果一个问题适合向量化计算，那么 GPU 很可能适合它。

一些从 GPU 加速中受益的常见问题包括：

* 机器学习
* 线性代数
* 物理模拟
* 图形（毫不奇怪）


 
GPU 不太适合分支密集的非向量化工作流，或者数据拷贝成本与计算成本相当甚至更高的工作流。

## 让 Dask 感知资源

如果你已经确定你的问题非常适合使用某种专用资源，下一步就是[让调度器知道哪些机器和进程拥有该资源](https://distributed.dask.org/en/latest/resources.html)。你可以通过在启动 worker 时添加环境变量或命令行标志来实现这一点（例如 `--resources "GPU=2"` 或 `DASK_DISTRIBUTED__WORKER__RESOURCES__GPU=2`）。

对于 NVIDIA 用户，`dask-cuda` 包可以为每个 GPU 启动一个 worker，将 GPU 和线程绑定在一起以提升性能。例如，在我们配备 GPU 资源的 Kubernetes 集群上，我们配置 worker 使用 `dask-cuda-worker` 启动器，如示例 10-1 所示。

### 示例 10-1. 在 Dask Kubernetes 模板中使用 dask-cuda-worker 包

```
worker_template = make_pod_spec(image='holdenk/dask:latest',
                         memory_limit='8G', memory_request='8G',
                         cpu_limit=1, cpu_request=1)
worker_template.spec.containers[0].resources.limits["gpu"] = 1
worker_template.spec.containers[0].resources.requests["gpu"] = 1
worker_template.spec.containers[0].args[0] = "dask-cuda-worker --resources 'GPU=1'"
worker_template.spec.containers[0].env.append("NVIDIA_VISIBLE_DEVICES=ALL")
# 或者追加 --resources "GPU=2"
```

这里你仍然可以看到我们添加了 `--resources` 标志，这样在混合环境中我们就可以只选择 GPU worker。

如果你使用 Dask 在单台计算机上的多个 GPU 中调度工作，例如使用 CUDA 的 Dask 本地模式，同样的 `dask-cuda` 包提供了 `LocalCUDACluster`，与 `dask-cuda-worker` 一样，你仍然需要手动添加资源标签，如示例 10-2 所示，但它会启动正确的 worker 并将它们绑定到线程。

### 示例 10-2. 带有资源标签的 Local CUDACluster

```
from dask_cuda import LocalCUDACluster
from dask.distributed import Client
# 注意：resources= 标志很重要，默认情况下 LocalCUDACluster *不会* 标记任何资源，
# 这可能会让你在将代码移植到某些 worker 有 GPU 而某些没有的集群时非常痛苦。
cluster = LocalCUDACluster(resources={"GPU": 1})
client = Client(cluster)
```

###### 注意

对于同质集群，你可能会觉得避免标记这些资源很诱人，但除非 worker 进程/线程与加速器之间始终是 1:1 映射（或者所有 worker 可以同时使用该加速器），标记这些资源仍然是有益的。这对于 GPU/TPU 等不可共享（或难以共享）的资源尤为重要，因为 Dask 可能会调度两个试图访问 GPU 的任务。但对于 NVMe 驱动器或 TCP/IP 卸载等可共享资源，如果集群中的每个节点都有且永远都有，那你可能可以跳过标记。

需要注意的是，Dask 不会管理自定义资源（包括 GPU）。如果另一个进程在没有请求 Dask 的情况下使用了所有 GPU 核心，对此没有任何保护措施。从某些方面来说，这让人联想到早期的计算时代，那时我们有"协作式"多任务处理，我们依赖于我们的邻居表现良好。

## 警告

Dask 依赖于表现良好的 Python 代码，即不使用未请求的资源，并在完成后释放资源。这最常见于内存泄漏（包括加速和非加速的），通常出现在 CUDA 等专用库中，这些库在 Python 之外分配内存。这些库通常有特殊的步骤需要你在完成请求的任务时调用，以便将资源释放给其他人使用。值得注意的是，Dask 不会管理自定义资源（包括 GPU）。如果另一个进程在没有请求 Dask 的情况下使用了所有 GPU 核心，对此没有任何保护措施。从某些方面来说，这让人联想到早期的计算时代，那时我们有"协作式"多任务处理，我们依赖于我们的邻居表现良好。

## 警告

Dask 依赖于表现良好的 Python 代码，即不使用未请求的资源，并在完成后释放资源。这最常见于内存泄漏（包括加速和非加速的），通常出现在 CUDA 等专用库中，这些库在 Python 之外分配内存。这些库通常有特殊的步骤需要你在完成请求的任务时调用，以便将资源释放给其他人使用。

## 安装库

既然 Dask 已经知道你集群上的特殊资源，现在是时候确保你的代码能够利用它们了。通常（但并非总是如此），这些加速器需要安装某种特殊库，这可能涉及长时间的无人值守编译。在可能的情况下，从 conda 安装加速库并预先安装在 worker 上（在容器中或主机上）可以帮助减少这种开销。

对于 Kubernetes（或其他 Docker 容器用户），你可以通过制作一个预装了加速库的自定义容器来实现，如示例 10-3 所示。

### 示例 10-3. 预安装 cudf

```
# 使用 Dask 基础镜像，对于 arm64 我们必须使用自定义构建的
# FROM ghcr.io/dask/dask
FROM holdenk/dask:latest

# arm64 频道
RUN conda config --add channels rpi
# numba 和 conda-forge 频道
RUN conda config --add channels numba
RUN conda config --add channels conda-forge
# 一些 CUDA 特定的东西
RUN conda config --add channels rapidsai
# 加速库通常涉及大量原生代码，所以用 conda 安装更快。
RUN conda install numba -y
# GPU 支持 (NV)
RUN conda install cudatoolkit -y
# GPU 支持 (AMD)
RUN conda install roctools -y || echo "No roc tools on $(uname -a)"
# 很多 GPU 加速库在 rapidsai 频道中
# 这些无法用 pip 安装
RUN conda install cudf -y
```

然后要构建这个，我们运行示例 10-4 所示的脚本。

### 示例 10-4. 构建自定义

```
#/bin/bash
set -ex

docker buildx build -t holdenk/dask-extended  --platform linux/arm64,linux/amd64 --push . -f Dockerfile
docker buildx build -t holdenk/dask-extended-notebook  --platform linux/arm64,linux/amd64 --push . -f NotebookDockerfile
```

## 在 Dask 任务中使用自定义资源

重要的是，你要确保需要加速器的任务在有可用加速器的 worker 进程上运行。你可以在调度任务时向 Dask 请求特殊资源，要么在 `client.submit` 中显式指定，如示例 10-5 所示，要么为现有代码添加注解，如示例 10-6 所示。

### 示例 10-5. 提交请求 GPU 的任务

```
future = client.submit(how_many_gpus, 1, resources={'GPU': 1})
```

### 示例 10-6. 将一组操作注解为需要 GPU

```
with dask.annotate(resources={'GPU': 1}):
    future = client.submit(how_many_gpus, 1)
```

如果你从有 GPU 资源的集群迁移到没有 GPU 资源的集群，这段代码将无限期挂起。后面介绍的"CPU 回退"设计模式可以缓解这个问题。

## 装饰器（包括 Numba）

Numba 是一个流行的高性能 JIT（即时）编译库，也支持各种加速器。大多数 JIT 代码和许多装饰器函数通常不能直接序列化，因此尝试直接用 `dask.submit` 进行 numba 化是行不通的，如示例 10-7 所示。相反，正确的方法是包装函数，如示例 10-8 所示。

### 示例 10-7. 装饰器难题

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

### 示例 10-8. 装饰器技巧


 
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

示例 10-7 在本地模式下可以运行——但在扩展时就不行了。

## GPU

与 Python 中的大多数任务一样，有许多不同的库可用于 GPU 编程。这些库中的许多都支持 NVIDIA 的 CUDA（计算统一设备架构），并对 AMD 新的"开放"HIP/Radeon Open Compute 模块（ROCm）接口提供实验性支持。NVIDIA 和 CUDA 率先进入市场，其采用率远高于 AMD 的 Radeon Open Compute 模块。以至于 ROCm 非常注重支持将 CUDA 软件移植到 ROCm 平台。

我们不会深入探讨 Python GPU 库的世界，但你可能想了解一下[numba for GPUs](https://numba.readthedocs.io/en/stable/user/5minguide.html#gpu-targets)、[tensorflow GPU 支持](https://www.tensorflow.org/guide/gpu)和[PyTorch 的 GPU 支持](https://pytorch.org/docs/stable/notes/cuda.html)。

大多数具有一定 GPU 支持的库都需要编译大量非 Python 代码。因此，通常最好使用 conda 安装这些库，因为 conda 通常具有更完整的二进制包，可以让你跳过编译步骤。

## 基于 Dask 构建的 GPU 加速

扩展 Dask 的三个主要 CUDA 库是`cudf`（以前称为 dask-cudf）、BlazingSQL 和`cuML`。^(2)目前这些库主要专注于 NVIDIA GPU。

###### Witness

Dask 目前没有支持 OpenCL 或 HIP 集成的库。但这并不妨碍你使用支持这些技术的库（如 TensorFlow）来使用 GPU，如前所述。

## cuDF

[cuDF](https://docs.rapids.ai/api/cudf)是 Dask DataFrame 库的 GPU 加速版本。一些[基准测试显示性能提升了 7 倍到 50 倍](https://arshovon.com/blog/cudf-vs-df/)。并非所有 DataFrame 操作都会有相同的加速效果。例如，如果你进行逐行操作而不是向量化类型操作，使用 cuDF 可能会比使用 Dask 的 DataFrame 库性能更慢。cuDF 支持大多数你可能常用的数据类型，但并非全部。

######Backing

在底层，cuDF 经常将工作委托给`cuPY`库，但由于它是由 NVIDIA 员工创建的，且他们的重点是支持 NVIDIA 硬件，因此 cuDF 不直接支持 ROCm。

### BlazingSQL

BlazingSQL 使用 GPU 加速来提供超快速的 SQL 查询。BlazingSQL 在 cuDF 之上运行。

###### 注意

虽然 BlazingSQL 是一个很棒的工具，但它的许多文档都有问题。例如，在撰写本文时，主 README 中列出的示例没有一个能正确解析，而且文档网站完全离线。

### cuML

另一个用于"GPU 流式处理"的 GPU 加速库是"cuStreamz"，它基本上是 Dask 流式处理和 cuDF 的组合，我们在[Link to Come]中有更多介绍。

## 释放加速器资源

在 GPU 上分配内存往往很慢，因此许多库会保留这些资源。在大多数情况下，如果 Python 虚拟机退出，资源将被清理。最后的手段是使用`client.restart`重启所有工作进程。如果可能的话，最好手动管理资源——这取决于具体的库。例如，`cuPY`用户可以通过调用`free_all_blocks()`来释放已使用的块，具体参见[内存管理文档](https://docs.cupy.dev/en/stable/user_guide/memory.html)。

## 设计模式：CPU 回退

CPU 回退指的是尝试使用加速器（如 GPU 或 TPU），如果加速器不可用，则"回退"到"常规"CPU 代码路径。在大多数情况下，这是一个好的设计模式，因为加速器（如 GPU）可能很昂贵，而且不一定总是可用。然而，在某些情况下，CPU 和 GPU 之间的性能差异如此之大，以至于回退到 CPU 不太可能在实际可行的时间内完成——这种情况最常出现在深度学习算法中。

面向对象和鸭子类型在某种程度上很适合这种情况，因为只要两个类实现了你正在使用的接口的相同部分，你就可以互换使用它们。然而，就像用 Dask DataFrame 替换 Pandas DataFrame 一样，这并不完美，尤其是在性能方面。

## 警告

在更好的情况下，我们可以提交一个请求 GPU 资源的任务，如果该任务没有被调度，我们可以切换回仅 CPU 资源。不幸的是，Dask 的资源调度更接近"尽力而为"，^(3)因此我们可能会被调度到没有我们请求资源的节点上。

## 结论

专用加速器（如 GPU）可以为你的工作流带来巨大的差异。为你的工作流选择合适的加速器很重要，而且有些工作流并不适合加速。Dask 不会自动使用任何加速器，但有各种库可以用于 GPU 计算。这些库中的许多在创建时并没有考虑到共享计算，因此要注意意外的资源泄漏，尤其是因为 GPU 资源往往更昂贵。

^(1)假设莎士比亚还活着，但他已经不在了。

^(2) BlazingSQL 可能已经停止维护；很长一段时间没有提交记录，而且网站就像一个 1990 年代 GeoCities 网站上的安全帽一样。

^（3)这一点没有很好的[文档记录](https://distributed.dask.org/en/stable/resources.html)，因此未来可能会改变。

# 第 11 章 使用 Dask 进行机器学习

既然你已经了解了 Dask 的许多不同数据类型、计算模式、部署选项和 Dask 库的使用，我们就可以着手处理机器学习了。你很快会发现，使用 Dask 进行机器学习非常直观，因为它与其他许多流行的 ML 库运行在相同的 Python 环境中。大部分繁重的工作由 Dask 的内置数据类型和 Dask 的分布式调度器完成，使用户能够享受愉快的编码体验。^(1)

本章将主要使用 Dask-ML 库，这是 Dask 开源项目中一个得到有力支持的 ML 库，但也会重点介绍其他库，如 XGBoost 和 Scikit-learn。Dask-ML 库设计为可在集群和本地运行。^(2) Dask-ML 通过扩展许多常见的 ML 库来提供熟悉的接口。ML 与到目前为止讨论的许多任务不同，因为它需要框架（这里是 Dask-ML）更紧密地协调工作。本章将展示一些你可以在自己的程序中使用它的方式，并提供一些技巧。
```


  FAT32 文件系统不支持符号链接（symbolic link），因此无法创建符号链接。如果你需要在 Windows 上创建类似符号链接的功能，可以考虑使用 NTFS 文件系统，它支持符号链接、硬链接和目录联接（junction point）。

如果你必须使用 FAT32，以下是一些替代方案：

## 替代方案

### 1. 使用快捷方式（Shortcut）
创建 `.lnk` 文件，这是 Windows 的快捷方式，但这不是真正的符号链接：
```powershell
$WshShell = New-Object -comObject WScript.Shell
$Shortcut = $WshShell.CreateShortcut("目标路径.lnk")
$Shortcut.TargetPath = "原始文件路径"
$Shortcut.Save()
```

### 2. 使用 NTFS 分区
如果可能，将 FAT32 转换为 NTFS（注意：此操作不可逆，且会清除数据，请先备份）：
```cmd
convert X: /fs:ntfs
```

### 3. 使用目录联接（Junction Point）- 仅 NTFS
虽然这不适用于 FAT32，但在 NTFS 上可以使用：
```cmd
mklink /J "目标目录" "源目录"
```

### 4. 复制文件
如果以上都不可行，只能复制文件：
```powershell
Copy-Item "源文件" "目标路径"
```

## 检查文件系统类型

```powershell
Get-Volume -DriveLetter X | Select-Object FileSystem
```

或者：
```cmd
fsutil fsinfo volumeInfo X:
```

## 总结

| 功能 | FAT32 | NTFS |
|------|-------|------|
| 符号链接（文件） | ❌ 不支持 | ✅ 支持 |
| 符号链接（目录） | ❌ 不支持 | ✅ 支持 |
| 硬链接 | ❌ 不支持 | ✅ 支持 |
| 目录联接（Junction） | ❌ 不支持 | ✅ 支持 |
| 快捷方式（.lnk） | ✅ 支持 | ✅ 支持 |

**建议**：如果需要在 Windows 上使用符号链接功能，请将驱动器格式化为 NTFS。

 
或者，你也可以选择使用 Dask DataFrame 内置的分类器。虽然 pandas 对基于 `Object` 或 `String` 的列类型较为宽松，但 Dask 会拒绝这些列，除非在读取时先将其作为分类变量处理。有两种方法可以实现这一点：在读取数据时用 `dtype={col: categorical}` 声明某列为分类变量，或者在调用 `get_dummies` 之前通过 `df.categorize("col1")` 进行转换。其背后的原因是，Dask 采用惰性求值，无法在没有完整唯一值列表的情况下为某一列创建虚拟变量。调用 `.categorize()` 很方便，且能动态处理新增的类别，但要注意它需要**先扫描整列以获取类别，然后再进行一次完整扫描来转换该列**，因此如果你已经知道类别且不会变化，直接调用 `DummyEncoder` 即可。

示例 11-3 一次性对多列进行分类。在调用 `execute` 之前不会物化任何内容，因此你可以一次性链式调用多个预处理步骤。

#### 示例 11-3. 使用 Dask DataFrame 内置功能将预处理变量设为分类变量

```
train = train.categorize("VendorID")
train = train.categorize("passenger_count")
train = train.categorize("store_and_fwd_flag")

test = test.categorize("VendorID")
test = test.categorize("passenger_count")
test = test.categorize("store_and_fwd_flag")
```

`DummyEncoder` 是 dask-ml 中与 sklearn `OneHotEncoder` 等价的工具，它会将变量转换为 `uint8`（八位无符号整数），这样更节省内存。

同样，Dask DataFrame 也提供了类似功能的函数。示例 11-4 展示了在分类列上的应用，示例 11-5 则对日期时间进行预处理。日期时间处理起来可能比较棘手。在本例中，Python 原生地反序列化了日期时间。记得始终检查日期时间转换，并提前应用必要的变换。

#### 示例 11-4. 使用 Dask DataFrame 内置功能将预处理变量设为虚拟变量

```
from dask_ml.preprocessing import DummyEncoder

dummy = DummyEncoder()
dummified_df = dummy.fit_transform(categorized_df)
dummified_df.dtypes
dummified_df.head()
```

#### 示例 11-5. 使用 Dask DataFrame 内置功能将日期时间预处理为虚拟变量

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

Dask-ml 的 train-test-split 方法比 Dask DataFrame 的版本更加灵活。两者都是分区感知的，我们使用它们而非 Scikit-learn 的等效方法。虽然也可以在这里调用 Scikit-learn 的 train-test-split，但它不具备分区感知能力，可能导致工作节点之间的大量数据移动，而 Dask 的实现会在每个分区上分别划分训练集和测试集，从而避免数据混洗（示例 11-6）。

#### 示例 11-6. Dask DataFrame 伪随机拆分

```
from dask_ml.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(df['trip_distance'], df['total_amount'])
```

由于随机拆分是按每个分区块进行的，随机行为在整个 DataFrame 上并不能保证完全均匀。如果你怀疑某些分区可能存在偏斜，应该先计算、重新分配，然后再进行混洗拆分。

## 模型选择与训练

许多 Scikit-learn 的模型选择相关函数，包括交叉验证、超参数搜索、聚类、回归、插补和评分方法，都已移植到 Dask 中作为即插即用的替代方案。通过利用 Dask 的任务图视图，这些函数在运行效率上有一些值得注意的改进，比简单的并行计算架构更高效。

大多数基于回归的模型都已为 Dask 实现，并可用作 Scikit-learn 的替代方案（参见脚注中的重要注意事项）。^(4) 许多 Scikit-learn 用户都熟悉对 pandas 使用 `.reshape()` 的任务，需要将 Pandas DataFrame 转换为二维数组以便 Scikit-learn 使用。对于某些 dask-ml 函数，你仍然需要调用 `ddf.to_dask_array()` 来在训练前将 DataFrame 转换为数组。最近，一些 dask-ml 函数已改进为可以直接在 Dask DataFrame 上工作，但并非所有库都支持。

示例 11-7 展示了使用 dask-ml 进行简单的多元线性回归。假设你想基于两个预测列和一个输出列构建回归模型。你需要应用 `.to_array()` 将数据类型转换为 Dask Array，然后传入 Dask-ml 的 `LinearRegression` 实现。注意我们需要将转换物化为数组，并显式指定了分块大小。这是因为 Dask-ml 的底层线性模型实现尚不能完全从前面的步骤推断出分块大小。我们还特意使用了 sklearn 的评分库，而非 dask-ml。我们发现 dask-ml 的实现与分块大小存在兼容性问题。^(5) 好在此时该计算是一个归约步骤，无需任何 Dask 特定逻辑即可工作。^(6)

#### 示例 11-7. 使用 dask-ml 进行线性回归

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

请注意，Scikit-learn 和 Dask-ml 的模型函数参数是相同的，但目前有些参数尚不支持。例如，`LogisticRegression` 在 Dask-ml 中可用，但**多分类求解器不受支持**，这意味着 dask-ml 中尚未实现多分类求解器的精确等效功能。因此，如果你想使用多项损失求解器 `newton-cg` 或 `newton-cholesky`，可能无法使用。对于大多数 `LogisticRegression` 的用例，默认的 `liblinear` 求解器就能满足需求。实际上，这一限制仅适用于更小众和高级的使用场景。


 
交叉验证和超参数调优往往是一个代价高昂的过程，即使数据集较小也是如此，任何运行过 scikit 交叉验证的人都会同意这一点。处理使用 Dask 的更大数据集时，如果运行相同的穷举搜索，计算量会呈指数级增长，耗时可能更长。作为替代方案，Dask-ml 实现了几种额外的自适应算法和基于 Hyperband 的方法，这些方法能够更快地逼近调优参数，并具有扎实的数学基础。^(7) `HyperbandSearchCV` 方法的作者要求在使用时进行引用。^(8)

## 当不存在 dask-ml 等价实现时

如果某个函数存在于 Scikit 或其他数据科学库中，但 dask-ml 中没有 中没有没有提供，你可以编写所需代码的分布式版本。毕竟，dask-ml 可以被视为 scikit-learn 的一个便捷封装。

示例 11-8 使用了 Scikit 的学习函数 `SGDRegressor` 和 `LinearRegression`，并使用 dask delayed 将延迟功能包装在这些方法周围。你可以对任何想要并行化的代码片段执行此操作。

### 示例 11-8. 使用 dask-ml 进行线性回归

```
from sklearn.linear_model import LinearRegression as ScikitLinearRegression
from sklearn.linear_model import SGDRegressor as ScikitSGDRegressor
estimators = [ScikitLinearRegression(), ScikitSGDRegressor()]
run_tasks = [dask.delayed(estimator.fit)(X_train, y_train) for estimator in estimators]
run_tasks
```

## 与 Dask 的 Joblib 配合使用

或者，你可以将 scikit-learn 与 joblib 一起使用（参见 示例 11-9），这是一个可以将任何 Python 函数作为流水线步骤在单台机器上计算的包。Joblib 非常适用于大量相互独立的并行计算。在这种情况下，拥有数百个核心的单台机器会很有帮助。虽然典型的笔记本电脑没有数百个核心，但使用它拥有的约 4 个核心仍然可以带来好处。使用 Dask 版本的 Joblib，你可以使用多台机器的核心。这对于在单台机器上受计算限制的机器学习工作负载非常有效。

### 示例 11-9. 使用 joblib 并行化计算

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

## 与 Dask 配合使用的 XGBoost

`XGBoost` 是一个流行的 Python 梯度提升库，用于并行树提升。众所周知的梯度提升方法包括自助聚合（bagging）。各种梯度提升方法已用于大型强子对撞机的高能物理数据分析，用于训练深度神经网络以确认希格斯玻色子的发现。梯度提升方法目前用于地质或气候研究等科学领域。鉴于其重要性，我们发现 Dask-ml 上的 `XGBoost` 是一个实现良好的库，可供用户使用。

Dask-ml 内置支持 `XGBoost` 与 Dask Array 和 Dataframe 协同工作。通过在 `dask_ml` 中使用 `XGBClassifiers`，你将设置 `XGBoost` 以分布式模式运行，与你的 dask 集群协同工作。当你这样做时，`XGBoost` 的主进程驻留在 Dask 调度器中，`XGBoost` 的工作进程则位于 Dask 的工作进程上。数据分布使用 Dask Dataframe 处理，拆分为 Pandas DataFrame，在同一台机器上的 Dask 工作进程和 `XGBoost` 工作进程之间进行通信。

`XGBoost` 使用 `DMatrix`（数据矩阵）作为其标准数据格式。`XGBoost` 有一个内置的与 dask 兼容的 `DMatrix`，它接受 Dask Array 和 Dask Dataframe。一旦 dask 环境设置完成，梯度提升器的使用就如你所预期的那样。像往常一样指定学习率、线程数、目标函数。示例 11-10 使用 Dask CUDA  集群，运行标准的梯度提升器训练。

### 示例 11-10. 使用 DaskML 进行梯度提升树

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

在 示例 11-11 中，我们运行简单的训练并绘制特征重要性。注意，当我们定义 `DMatrix` 时，我们显式指定了标签，标签名称从 dask dataframe 获取并传入 `DMatrix`。

### 示例 11-11. 使用 XGBoost 库的 Dask ML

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

将前面的示例组合起来，你现在可以编写一个函数，能够拟合模型、提供早停参数，并使用 `XGBoost` 为 Dask 定义预测（示例 11-12）。这些将在你的主客户端代码中被调用。

### 示例 11-12. 使用 Dask XGBoost 库进行梯度提升树训练和推理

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

## 使用 Dask-SQL 的机器学习模型

一个更新的补充是另一个库 Dask-SQL，它为简单的机器学习模型训练工作负载提供了便捷的封装。示例 11-13 将相同的 yellowcab 出租车数据加载为 dask dataframe，然后将视图注册到 dask-sql 上下文。

 Pend。

### 示例 11-13. 将数据集注册到 dask-sql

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

Dask-Sql 实现了与 BigQuery ML 类似的机器学习 SQL 语言，允许你简单地定义模型，将训练数据定义为 SQL select 语句，然后也可以对不同的 select 语句运行推理。


 
你可以使用我们讨论过的大多数 ML 模型来定义模型，这些模型在后台运行 scikit-learn 的 ml 模型。在示例 11-14 中，我们使用 Dask-SQL 训练之前训练过的 `LinearRegression` 模型。我们首先定义模型，告诉它将使用 scikit-learn 的 `LinearRegression`，以及目标列。然后我们输入包含必要列的训练数据。你可以使用 `DESCRIBE` 语句检查训练好的模型，然后在 `FROM PREDICT` 语句中可以看到模型如何用于对另一个 sql 定义的数据集进行推理。

### 示例 11-14. 在 dask-sql 上定义、训练和预测线性回归

```
# define model
c.sql(
"""
CREATE MODEL fare_linreg_model WITH (
    model_class = 'LinearRegression',
    wrap_predict = True,
    liberal_column = 'fare_amount'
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

类似地，如示例 11-15 所示，你可以运行分类模型，类似于我们之前使用 dask-ml 库讨论的 XGBoost 模型。

### 示例 11-15. 使用 dask-sql 定义、训练和预测基于 XGBoost 构建的分类器

```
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

## 推理与部署

无论选择哪些库来训练和验证你的模型（可能是使用某些 Dask-ml 库，或者完全不使用 Dask 进行训练），在使用 Dask 进行模型推理部署时，以下是一些需要记住的注意事项。

### 手动分发数据和模型

当将数据和预训练模型加载到 Dask 工作节点时，`dask.delayed` 是主要工具（参见示例 11-16）。分发数据时，你应该选择使用 Dask 的集合：`Array` 和 `DataFrame`。正如你在第 4 章中回忆的那样，每个 Dask `DataFrame` 都由 Pandas `DataFrame` 组成。这很有用，因为你可以编写一个方法，该方法接收每个较小的 `DataFrame`，返回计算输出。自定义函数和任务也可以使用 Dask `DataFrame` 的 `map_partitions` 函数按分区分配。

请记住，如果你正在读取大型数据集，要使用延迟表示法，以延迟物化并避免过早读取。

###### 提示

`.map_partitions` 传递的是逐行操作，这些操作旨在适合可序列化的代码，并被编组到工作节点。你可以定义一个处理推理的自定义类来调用，但它需要是一个静态方法，而不是依赖于实例的方法。我们在第 4 章中对此有更多介绍。

#### 示例 11-16. 在 Dask 工作节点上加载模型

```
@dask.delayed
def load_model(path):
    with fs.open(path, 'rb') as f:
        img = Image.open(f)
        return img
```

## 使用 Dask 进行大规模推理

当使用 Dask 进行大规模推理时，你会将训练好的模型分发到每个工作节点，然后将 Dask 集合（`Dataframe` 或 `Array`）分发到这些分区上，每次处理集合的一部分，从而并行化工作流。这种策略在简单的推理部署中会很好地工作。我们将介绍实现这一点的其中一种方法：使用 `map_partition` 手动定义工作流，然后用 PyTorch 或 Keras/Tensorflow 模型包装现有函数。对于基于 PyTorch 的模型，你可以用 Skorch 包装模型，使其能够与 Dask-ml API 一起使用。对于 Tensorflow 模型，你会使用 SciKeras 创建一个与 Scikit-learn 兼容的模型，从而使其能够用于 Dask-ml。对于 Pytorch，来自 saturncloud 的 `dask-pytorch-ddp` 库目前使用最广泛。至于 Keras 和 Tensorflow，请注意，虽然这是可行的，但 Tensorflow 不喜欢其某些线程被移动到其他工作节点，这存在一些问题。

部署推理最通用的方法是使用 dask dataframe 的 `map_partitions`（参见示例 11-17）。你可以采用自定义推理函数，该函数将在每一行上运行，数据按分区映射到每个工作节点。

#### 示例 11-17. 使用 Dask DataFrame 进行分布式推理

```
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

Dask 比其他可扩展库提供的一个有趣之处是并行行为的灵活性。在前面的示例中，我们定义了一个逐行工作的函数，然后将该函数交给一个分区级逻辑，该逻辑将由每个分区在整个 dataframe 上运行。我们可以将其作为模板来定义更细粒度的批处理函数（`参见`示例 11-18）。请记住，你在逐行函数中定义的行为应该是无副作用的，也就是说，你应该避免修改函数的输入，这是 Dask 分布式延迟计算中的一般最佳实践。此外，正如前面示例中的注释所说，如果你在分区级 lambda 中使用 `.apply`，这会调用 pandas 的 `.apply()`。Pandas 的 `.apply()` 默认为 `axis = 0`，所以如果你想使用其他方式，应该记住指定 `axis = 1`。

#### 示例 11-18. 使用 Dask DataFrame 进行分布式推理

```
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

## 结论

在本章中，你学习了如何使用 Dask 的构建块来编写数据科学和 ML 工作流，将核心 Dask 库与你可能熟悉的其他 ML 库结合起来完成所需任务，并且你学习了如何使用 Dask 来扩展计算密集型和内存密集型的 ML 工作负载。


 
Dask-ML 提供了一个与 `Scikit-learn` 功能几乎等效的库，通常会调用 `Scikit-learn`，并额外具备 `Dask` 带来的任务并行和数据并行能力。`Dask-ML` 正在由社区积极开发，并将不断演进以添加更多用例和示例。请查阅 `dask` 文档以获取最新更新。

此外，你已经学习了通过使用 `joblib` 对计算密集型工作负载进行并行化，以及对数据密集型工作负载进行批处理操作，从而使用 `Scikit-learn` 库中的模型来并行化机器学习训练的方法，这样你就可以自己编写任何自定义实现。

最后，你了解了 `Dask-sql` 的用例及其 SQL ML 语句，它们在模型创建、超参数调优和推理方面提供了高级抽象。

由于机器学习可能非常消耗计算资源和内存，因此将你的机器学习工作部署到配置正确的集群上，并密切监控其进度和输出非常重要。我们将在下一章介绍部署、性能分析和故障排除。

^(1) 对于那些认为编写数据工程代码是"乐趣"的人。

^(2) 这对于非批量推理尤为重要，因为能够使用相同的代码会带来很大好处。

^(3) 出于性能考虑。在撰写本文时，Dask 的 `OneHotEncoder` 调用了 `Pandas` 的 `get_dummies` 方法，这是一个比 scikit-learn 的 `OneHotEncoder` 更慢的实现。而 `Categorizer` 则使用 dask dataframe 聚合方法来高效扫描类别。

^(4) `Dask-ml` 中的大多数线性模型使用为 `Dask` 实现的广义线性模型库的基础实现。我们已经验证了代码的数学正确性，但该库的编写者尚未认可将其 GLM 库用于生产环境。

^(5) `Dask-ml` 版本 2023.3.24，部分使用的广义线性模型依赖于 `dask-glm` 0.1.0。

^(6) 简单的归约操作，因此我们不需要保留前面步骤的分块。

^(7) `Dask-ml` 的文档中有更多关于自适应和近似 CV 方法的实现及其用例的信息。

^(8) 他们在文档中指出，如果使用此方法，请引用以下论文：S. Sievert, T. Augspurger, and M. Rocklin, "Better and Faster Hyperparameter Optimization with Dask," *Proceedings of the 18th Python in Science Conference* (2019), [`doi.org/10.25080/Majora-7ddc1dd1-011`](https://doi.org/10.25080/Majora-7ddc1dd1-011)。

# 第 12 章. Dask 生产化：笔记本、部署、调优和监控

我们将大多数我们认为对你从笔记本电脑迁移到生产环境至关重要的内容都汇集到了本章中。笔记本和部署是相辅相成的，因为 `Dask` 的笔记本界面大大简化了使用其分布式部署的许多方面。虽然你不需要使用笔记本来访问 `Dask`，而且在很多情况下，[笔记本有严重的缺点](https://towardsdatascience.com/5-reasons-why-jupyter-notebooks-suck-4dc201e27086)，但对于交互式用例来说，往往很难在权衡中找到更好的选择。交互式/探索性工作往往会变成永久性的关键任务工作流，我们介绍了将探索性工作转化为生产部署所需的步骤。

你可以通过多种方式部署 `Dask`，从在其他分布式计算引擎（如 `Ray`）上运行，到部署在 `YARN` 或原始机器集合上。一旦部署了 `Dask` 作业，你可能需要对其进行调优，以免将整个公司的 `AWS` 预算都花在一个作业上。然后，最后，在你能够离开一个作业之前，你需要设置监控——这样你才能知道它什么时候出了问题。

> **注意**
>
> 如果你只是来学习如何使用 `Dask` 配合笔记本的，请随意跳到该部分。如果你想了解更多关于部署 `Dask` 的内容，恭喜你并慰问你，因为你已经超出了单台计算机能够处理的规模。

在本章中，我们将介绍 `Dask` 的一些（但不是全部）部署选项及其权衡。你将学习如何将笔记本集成到最常见的部署环境中。你将看到如何使用这些笔记本来跟踪 `Dask` 任务的进度，并在远程运行时访问 `Dask` UI。我们还将介绍一些部署计划任务的选项，这样你就可以去度假了，而不需要安排某人每天按运行按钮。

> **注意**
>
> 本章涵盖 `Dask` 的分布式部署，但如果你的 `Dask` 程序在本地模式下运行良好，不要为了部署而部署集群。^(1)

## 部署选项中需要考虑的因素

当你选择如何部署 `Dask` 时，有许多不同的因素需要考虑，但通常最大的因素是你的组织已经在使用什么工具。大多数部署选项对应不同类型的集群管理器（CM）。CM 管理计算机集合，并在用户和作业之间提供一定的隔离。隔离可能非常重要，例如，如果一个用户吃光了所有糖果（或 CPU），那么另一个用户就没有糖果了。大多数集群管理器提供 CPU 和内存隔离，有些还隔离其他资源（如磁盘和 GPU）。大多数云（`AWS`、`GCP` 等）都提供可以动态扩展和缩减节点数量的 `Kubernetes` 和 `YARN` 集群管理器。`Dask` 不需要 CM 即可运行，但没有集群管理器，自动扩展和其他重要功能将不可用。

在选择部署机制时，无论是否使用 CM，一些重要的考虑因素包括扩展能力、多租户、依赖管理，或者是否支持异构工作节点。

扩展能力（或动态扩展）在很多情况下都很重要，因为计算机是要花钱的。异构或混合工作节点类型对于利用加速器（如 GPU）的工作负载很重要，这样非加速工作可以调度到成本较低的节点上。对异构工作节点的支持与动态扩展很好地配合，因为工作节点可以被替换。

多租户可以减少无法扩展的系统的计算资源浪费。

依赖管理允许你在运行时或提前控制工作节点上的软件。这在 `Dask` 中至关重要；如果工作节点和客户端没有相同的库，你的代码可能无法运行。此外，有些库在运行时安装可能很慢，因此能够预安装或共享环境对某些用例有益，尤其是深度学习方面的用例。

表 12-1 比较了 `Dask` 中的一些部署选项。

**表 12-1. 部署选项比较**

| 部署方式 | 动态扩展 | 推荐用例^(a) | 依赖管理 | 内部部署笔记本^(b) | 混合工作节点类型 |
| --- | --- | --- | --- | --- | --- |
| localhost | 否 | 测试、单人开发、仅 GPU 加速 | 是（运行时或预安装） | 是 | 否 |
| ssh | 否 | 单人实验室、测试，但通常不建议（改用 k8s） | 仅运行时 | 是 | 是（手动） |
| Slurm + GW | 是 | 现有高性能计算/Slurm 环境 | 是（运行时或预安装） | 单独项目 | 因情况而异 |
| Dask "Cloud" | 是 | 不推荐，使用云提供商上的 Dask + K8s 或 YARN | 仅运行时 | 中等工作量^(c) | 否* |


 
 | Dask + K8s | 是 | 云环境、现有 K8s 部署 | 运行时或预安装（但工作量更大） | 独立项目，中等工作量 | 是 |

| Dask + YARN | 是 | 现有大数据部署 | 运行时或预安装（但工作量更大） | 自 2019 年以来未更新的独立项目 | 是* |

| Dask + Ray + [CM] | 取决于 CM | 现有 Ray 部署、多工具（TF 等）或 actor 系统 | 取决于 CM（至少总是运行时） | 取决于 CM | 是 |

| coiled | 是 | 新云部署 | 是，包括神奇的"自动同步" | 否 | 是 |

^(a) 这主要基于我们的经验，可能偏向大型公司和学术环境。请自行判断。^(b) 有一些[变通方法](https://blog.dask.org/2019/09/13/jupyter-on-dask)。^(c) 一些大型商品云提供商比其他提供商更容易使用。Mika 的个人经验将 Google Cloud 排名为最容易，Amazon 居中，Azure 最难使用。Google Cloud 有一份关于在 Google Cloud 上使用 Dask 配合 RAPIDS Nvidia 架构的良好工作指南，以及文档完善的工作流。Amazon Web Services 同样有在多个 Amazon Elastic Container 服务（EC2）上运行 Dask 工作节点的良好文档，以及挂载 S3 存储桶的指南。Azure 需要一些工作才能使工作节点配置良好运行，主要是由于其环境和用户配置工作流与 AWS 或 GCP 略有不同。 |

## 在 Kubernetes 上构建 Dask 部署

在 Kubernetes 上部署 Dask 有两种主要方式，^(2) "KubeCluster" 和 "HelmCluster"。Helm 是 Kubernetes 上管理部署的流行工具，部署通过 helm chart 进行指定。由于 Helm 是 Kubernetes 上管理部署的"较新"推荐方式，我们将在这里介绍它。

[Helm 文档](https://helm.sh/docs/intro/install/)提供了安装 Helm 的不同方式的绝佳起点，但对于赶时间的人来说，`curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash` 将为你安装 Helm。^(3)

###### 注意

Dask on Kubernetes Helm chart 部署的是所谓的"operator"。目前，安装 operator 需要能够安装自定义资源定义（CRDs），并且可能需要管理员权限。如果你无法获得权限（或找到有权限的人），你仍然可以使用["vanilla"或"classic"部署模式](https://kubernetes.dask.org/en/latest/kubecluster.html)。

由于 GPU 资源成本高昂，通常只希望按需分配尽可能多的 GPU。一些集群管理器接口，包括 Dask 的 Kubernetes 插件，允许你配置多种类型的工作节点，以便仅在需要时分配 GPU 工作节点。在我们的 Kubernetes 集群上，我们按照示例 12-1 部署 Dask operator。

### 示例 12-1. 使用 Helm 部署 Dask operator

```
# 添加仓库
helm repo add dask https://helm.dask.org
helm repo update
# 安装 operator，你将使用它来创建集群
helm install --create-namespace -n \
     dask-operator --generate-name dask/dask-kubernetes-operator
```

现在你可以通过创建 yaml 文件（可能不是你的最爱）或使用 `KubeCluster` API 来使用 dask operator，如示例 12-2 所示，我们创建一个集群，然后添加额外的工作节点类型，允许 Dask 创建两种不同类型的工作节点。^(4)

### 示例 12-2. 使用 Dask operator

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
# 现在你可以根据需要扩展或缩减这些工作节点组
cluster.scale("gpu", 5, worker_group="gpu")
# 花哨的机器学习逻辑
cluster.scale("gpu", , worker_group="gpu")
# 或者只是自动扩展
cluster.adapt(minimum=1, maximum=10)
```

2020 年，Dask 添加了一个["DaskHub" helm chart](https://blog.dask.org/2020/08/31/helm_daskhub)，它将 JupyterHub 的部署与 Dask Gateway 相结合。

## Dask on Ray

部署 Dask on Ray 与其他所有选项略有不同，因为它不仅改变了 Dask 工作节点和任务的调度方式，还改变了[Dask 对象的存储方式](https://docs.ray.io/en/latest/ray-core/scheduling/memory-management.html#memory)。这可以减少需要存储的同一对象的副本数量，让你更高效地使用集群内存。

如果你有一个可用的 Ray 部署，启用 Dask 可以非常简单，如示例 12-3 所示。

### 示例 12-3. Dask on Ray

```
import dask

enable_dask_on_ray()
ddf_students = ray.data.dataset.Dataset.to_dask(ray_dataset) 
ddf_students.head()
disable_dask_on_ray()
```

然而，如果你没有现有的 Ray 集群，你仍然需要在某处部署 Ray，并考虑与 Dask 相同的因素。部署 Ray 超出了本书的范围。Ray 的[生产指南](https://docs.ray.io/en/latest/serve/production-guide/index.html)详细介绍了如何在 Ray 上部署，*Scaling Python with Ray* 一书也有相关内容。

## Dask on YARN

YARN 是来自大数据世界的流行集群管理器，在开源以及商业本地部署（Cloudera 等）和云中（例如 Elastic Map Reduce）都有提供。

根据集群的不同，你的工作节点可能比其他类型更短暂，并且在重新启动时它们的 IP 地址可能不是静态的。你应该确保为自己的集群设置准备工作节点 - 调度器的服务发现方法。它可以简单到它们从中读取的共享文件，或者更具弹性的代理。如果没有提供额外的参数，Dask 工作节点将使用 `DASK_SCHEDULER_ADDRESS` 环境变量进行连接。

### 示例 12-4. 使用 Dask-Yarn 和 skein 在 Yarn 上部署 Dask

```
from dask_yarn import YarnCluster
from dask.distributed import Client

# 创建一个每个工作节点有两个核心和 8 GiB 内存的集群
cluster = YarnCluster(
    environment='your_environment.tar.gz',
    worker_vcores=2,
    worker_memory="4GiB")

# 扩展到 num_workers 个这样的工作节点
cluster.scale(num_workers)

# 连接到集群
client = Client(cluster)
```

## Dask on 高性能计算

Dask 已经获得了大量的学术和科学用户群，部分原因在于你可以使用现有的高性能计算（HPC）集群与 Dask 配合，实现无需重写所有代码即可随时可用的可扩展科学计算。^(5)

你可以将你的 HPC 账户转变为高性能 Dask 环境，从本地机器上的 Jupyter 连接到它。Dask 使用其 Dask Jobqueue 库来支持多种 HPC 集群类型，包括：HTCondor、LSF、Moab、OAR、PBS、SGE、TORQUE、DRMAA 和 SLURM。一个单独的库 Dask-MPI 支持 MPI 集群。示例 12-5 展示了如何在 SLURM 上使用 Dask 的示例。


 
 ##### 示例 12-5. 使用基于 Slurm 的作业队列部署 Dask

```
from dask_jobqueue import SLURMCluster
from dask.distributed import Client

cluster = SLURMCluster(
    queue='regular',
    account="slurm_caccount",
    cores=24,
    memory="500 GB"
)
cluster.scale(jobs=SLURM_JOB_COUNT)  # ask for N jobs from SLURM

client = Client(cluster)

cluster.adapt(minimum_jobs=10, maximum_jobs=100)  # auto-scale between 10 and 100 jobs
cluster.adapt(maximum_memory="10 TB")  # or use core/memory limits
```

### 在远程集群中设置 Dask

在集群上使用 Dask 的第一步是在集群中设置你自己的 Python 和 iPython 环境。具体做法会因集群管理员偏好而异。通常，用户经常使用 [virtualenv](https://docs.python.org/3/library/venv.html) 或 [miniconda](https://docs.conda.io/en/latest/miniconda.html) 在用户级别安装相关库。Miniconda 不仅让你更容易使用自己的库，还能使用自己的 Python 版本。完成后，通过运行 `which python` 或安装并导入系统 Python 中不可用的库，确保你的 `python` 命令指向用户空间中的 Python 二进制文件。

Dask-Jobqueue 库将你的 Dask 设置和配置转换为提交给 HPC 集群的作业脚本。以下示例启动一个带有 SLURM 工作节点的集群，其语义与其他 HPC API 类似。`Dask-MPI` 使用略有不同的模式，因此请务必参考其文档了解详情。`job_directives_skip` 是一个可选参数，用于在自动生成的作业脚本插入了你的特定集群无法识别的命令时忽略错误。`job_script_prologue` 也是一个可选参数，用于指定在每个工作节点启动时运行的 shell 命令。这是确保正确设置 Python 环境或集群特定设置脚本的好地方。

###### 提示

确保 `HPCCluster` 中工作节点的内存和核心数规格与 `resource_spec` 参数正确匹配，这些参数会传递给你的 HPC 系统本身以请求工作节点。前者供 Dask 调度器设置其内部使用，后者供你在 HPC 内请求资源。

HPC 系统通常利用标准以太网之上的高性能网络接口，这已成为加速数据传输的关键方式。你可以传递一个可选的 `interface` 参数来指示 Dask 使用更高带宽的网络。如果你不确定有哪些接口可用，在终端中输入 `ifconfig`，它会显示 infiniband，通常是 `ib0`，作为可用的网络接口之一。

最后快速说明：`cores` 和 `memory` 描述的是每个工作节点的资源，`n_workers` 指定你最初想要排队多少作业。你可以在之后扩展并添加更多工作节点，如我们在示例中所做的，使用 `cluster.scale()` 命令。

###### 提示

某些 HPC 系统使用 `GB` 时表示基于 1024 的单位。Dask-jobqueue 坚持使用正确的 `GiB` 表示法。1 `GB` 是 `1000³` 字节，1 `GiB` 是 `1024³` 字节。学术环境通常使用二进制计量，而商业环境通常选择国际单位制，因此存在差异。

在新的环境中运行 Dask 之前，你应该检查 dask-jobqueue 自动生成的作业脚本中是否有不支持的命令。虽然 Dask 的 `JobQueue` 库试图与许多 HPC 系统兼容，但可能无法涵盖你所在机构设置的所有特殊情况。如果你熟悉集群功能，可以通过调用 `print(cluster.job_script())` 发现不支持的命令。你也可以先尝试用有限数量的工作节点运行一个小型版本的作业，看看它们在哪里失败。如果发现脚本有任何问题，应该使用 `job_directives_skip` 参数跳过不支持的组件，如示例 12-6 中所述。

#### 示例 12-6. 手动部署到 HPC 集群

```
from dask_jobqueue import SLURMCluster
from dask.distributed import Client

def create_slurm_clusters(cores, processes, workers, memory="16GB", queue='regular', account="slurm_account", username="mkimmins"):
    cluster = SLURMCluster(
        #ensure walltime request is reasonable within your specific cluster    
        walltime="04:00:00",
        queue=queue,
        account=account,        
        cores=cores,
        processes=processes,
 Lifetime=memory,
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

在更高级的一端，你可以通过更新 Dask `JobQueue` 的 YAML 文件来控制集群配置，该文件在首次运行时生成并存储在 `/.config/dask/jobqueue.yaml`。作业队列配置文件包含许多不同类型集群的默认配置（已注释掉）。要开始编辑，请取消注释你正在使用的集群类型（例如 `SLURM`），然后你可以更改值以满足你的特定需求。作业队列配置文件允许你配置通过 Python 构造函数无法使用的其他参数。

如果 Dask 开始耗尽内存，默认情况下，它会开始将数据写入磁盘（称为溢出到磁盘）。这通常很好，因为我们往往拥有比内存更多的磁盘空间，虽然速度较慢，但也不会 ditch 慢太多。然而，在 HPC 环境中，Dask 可能写入的默认位置可能是网络存储驱动器，其速度实际上与通过网络传输数据一样慢。你应该确保 Dask 写入本地存储，你可以向集群管理员询问本地暂存目录，或使用 `df -h` 查看不同存储设备映射到哪里。如果没有可用的本地存储，或者太小，你也可以关闭溢出到磁盘功能。在集群上禁用或更改溢出到磁盘的位置都可以在 `~/.config/dask/distributed.yaml` 文件中配置（也在首次运行时创建）。

Dask 还使用文件进行锁定，这在 HPC 集群中常见的共享网络驱动器上使用时可能会导致问题。如果有多个工作节点同时工作，它会使用锁定机制来排除另一个进程访问该文件，以协调自身。HPC 上的一些问题可能源于不完整的锁定事务，或由于管理限制而无法在磁盘上写入文件。可以切换工作节点配置来禁用此行为。

对于 HPC 用户，你启动的大多数进程都有"walltime"，即作业允许运行的有限时间，之后会被终止。你可以错开工作节点的创建方式，使至少有一个工作节点始终运行，创建一个"无限"的工作节点循环。或者，你也可以错开工作节点的创建和结束时间，以避免所有工作节点同时结束。示例 12-7 展示了如何操作。

#### 示例 12-7. 通过自适应扩展进行 Dask 工作节点管理


 
 ```python
from dask_jobqueue import SLURMCluster
from dask import delayed
from dask.distributed import Client

#we give walltime of 4 hours to the cluster spawn
#each Dask workers are told they have 5 min less than that for Dask to manage
#we tell workers to stagger their start and close in a random interval of 5min
#some workers will die, but others will be staggered alive, avoiding loss of job

cluster = SLURMCluster(    
    walltime="04:00:00",
    cores=24,
    processes=6
    memory="8gb",
    #args passed directly to worker
    worker_extra_args=["--lifetime", "235m", "--lifetime-stagger", "5m"],
    #path to the interpreter that you want to run the batch submission script
    shebang='#!/usr/bin/env zsh',
    #path to desired python runtime if you have a separate one
    python='~/miniconda/bin/python'
)

client = Client(cluster)
```

> **提示**
>
> 不同的工作进程可能有不同的启动时间，同时包含的数据量也不同，这会影响故障恢复的代价。

虽然 Dask 有很好的工具来监控自身的行为，但有时 Dask 与 HPC 集群（或其他集群）之间的集成可能会出现问题。如果你怀疑 jobqueue 没有为你的特定集群发送正确的工作进程命令，你可以直接检查 `/.config/dask/jobqueue.yaml` 文件，或者在运行时以及 Jupyter notebook 中通过运行 `config.get('jobqueue.yaml')` 动态查看。

## 将本地机器与 HPC 集群连接

远程运行 Dask 的一部分是能够连接到服务器来执行你的任务。如果你想将客户端连接到远程集群、远程运行 Jupyter，或者只是访问集群上的 UI，你需要能够连接到远程机器上的某些端口。

> **警告**
>
> 另一种选择是让 Dask 绑定到公共 IP 地址，但如果没有仔细的防火墙规则，这意味着任何人都可以访问你的 Dask 集群，这很可能不是你的本意。

在 HPC 环境中，你通常已经使用 SSH 进行连接，因此使用 SSH 端口转发通常是最简单的连接方式。SSH 端口转发允许你将另一台计算机上的端口映射到本地计算机上的端口。^([6)] Dask 默认的监控端口是 `8787`，但如果该端口被占用（或者你配置了不同的端口），Dask 可能会绑定到其他端口。Dask 服务器在启动时会打印出它绑定到哪些端口。要将远程机器上的端口 `8787` 转发到相同的本地端口，你可以运行 `ssh -L localhost:8787:my-awesome-hpc-node.hpc.fake:8787`。你可以使用相同的技术（但使用不同的端口号）来远程使用 Jupyter Lab，或将 Dask 客户端连接到远程调度器。

> **提示**
>
> 如果你想让某个进程在远程持续运行（比如 JupyterLab），`screen` 命令是一个很好的方式，可以让进程超越单个会话持续运行。

随着笔记本的极大普及，一些 HPC 集群有专门的工具来让启动 Jupyter 笔记本变得更加容易。我们建议查看集群管理员关于如何启动 Jupyter 笔记本的文档，因为操作不当可能会意外产生安全问题。

## Dask JupyterLab 扩展和魔法命令

你可以像任何其他库一样在 Jupyter 中运行 Dask，但 Dask 的 JupyterLab 扩展让你更容易了解 Dask 作业运行时的状态。

### 安装 JupyterLab 扩展

Dask 的 lab 扩展需要 `nodejs`，可以通过 `conda install -c conda-forge nodejs` 安装。如果你不使用 conda，也可以在 Apple 上用 `brew install node` 或在 Ubuntu 上用 `sudo apt install nodejs` 安装。

Dask 的 lab 扩展包以 `dask-labextension` 的形式提供。

安装 lab 扩展后，它会显示在左侧的 Dask 标志处，如图 12-1 所示。

![spwd 1201](img/spwd_1201.png)

> **图 12-1.** JupyterLab 上成功部署的 Dask 实例截图

### 启动集群

从那里你可以启动你的集群。默认情况下，扩展会启动本地集群，但你可以通过编辑 `~/.config/dask` 将其配置为使用不同的部署选项，包括 Kubernetes。

### UI

如果你正在使用 Dask 的 Jupyter Lab 扩展（参见图 12-2），它提供了集群 UI 的链接，以及将各个组件拖入 Jupyter 界面的能力。

![spwd 1202](img/spwd_1202.png)

> **图 12-2.** 使用 jupyter-lab-extension 在 jupyterhub 中的 Dask Web UI

jupyter-lab-extension 链接到 Dask Web UI，你也可以通过集群的 repr 获取链接。如果集群链接无法使用或无法访问，你可以尝试安装 `jupyter-server-proxy` 扩展，这样你就可以使用 notebook 主机作为["跳板"主机](https://en.wikipedia.org/wiki/Jump_server)。

### 监控进度

Dask 作业往往需要很长时间才能运行，否则我们就不会费力去并行化它们。你可以使用 `dask.distributed` 中的 `progress` 函数来在笔记本内部跟踪你的 futures 的进度（参见图 12-3）。

![spwd 1203](img/spwd_1203.png)

> **图 12-3.** jupyterhub 中的 Dask 实时进度监控

## 理解 Dask 性能

调优 Dask 程序需要理解多个组件的交集。你需要理解代码的行为，以及它与给定数据和机器的交互方式。你可以使用 Dask 指标来深入了解这些，但特别是如果你不是创建者，查看 ***REDACTED*** 程序也很重要。

### 分布式计算中的指标

分布式计算需要不断做出决策，权衡将工作负载分布运行与本地运行的成本和收益。大多数低层次的决策制定都委托给了 Dask 的内部机制。用户仍应监控运行时特性，并在需要时对代码和配置进行修改。

Dask 自动跟踪相关的计算和运行时指标。你可以利用这些来帮助你决定如何存储数据，以及告知你应该把时间花在优化代码的哪个方面。

当然，计算的成本不仅仅是计算时间。用户还应考虑通过网络传输数据所花费的时间、工作进程内的内存占用、GPU/CPU 利用率以及磁盘 I/O 成本。这些反过来让你理解数据移动和计算流的更高层次洞察，例如工作进程中多少内存被用于存储尚未传递给下一个计算的先前计算结果，或者哪个特定函数占用了最多的时间。监控这些可以帮助调优你的集群和代码，还可以帮助识别你可以改变的涌现计算模式或逻辑瓶颈。

Dask 仪表板提供了大量统计数据和图表来回答这些问题。在这里，我们将介绍几种从性能指标中获取洞察的方法，并相应地调优 Dask 以获得更好的结果。这是一个在运行时与你的 Dask 集群绑定的网页。你可以通过本地机器或运行它的远程机器访问它，方法我们在本章前面讨论过。

### Dask 仪表板

Dask 的仪表板包含许多不同的页面，每个页面都可以帮助理解程序的不同部分。

#### 任务流


 
任务流（Task Stream）仪表板提供了每个工作节点及其行为的高级视图。被调用的确切方法以颜色编码，你可以通过缩放来查看它们。每一行代表一个工作节点。自定义颜色的条形表示用户触发的任务，同时有三种预设的主色来表示常见的工作节点任务：工作节点之间的数据传输、磁盘读写、序列化和反序列化时间，以及失败的任务。图 12-4 展示了一个分布在十个工作节点上的计算工作负载，并且负载均衡良好，没有工作节点延迟完成，计算时间均匀分布，网络 IO 开销最小。

![spwd 1204](img/spwd_1204.png)

###### 图 12-4\. 工作节点负载均衡的任务流示例

另一方面，图 12-5 展示了计算不均匀的情况。你可以看到计算之间有很多空白，这意味着工作节点被阻塞，在那段时间内实际上没有进行计算。此外，你可以看到一些工作节点较早开始，一些较晚完成，这暗示着任务分配存在一些问题。这可能是由于代码固有的依赖性，或者是调优不佳。更改数据框或数组的块大小可能会减少这些碎片化。你确实可以看到，当每个工作节点上的作业开始时，它们承担的工作量大致相同，这意味着工作本身仍然相当均衡，分配工作负载带来了良好的回报。这是一个相当做作的说明性示例，因此这个任务只花了几秒钟，但同样的理念也适用于更长、更繁重的工作负载。

![spwd 1205](img/spwd_1205.png)

###### 图 12-5\. 数据块过小的任务流示例

#### 内存

你可以在"字节存储"部分监控每个工作节点的内存使用情况，有时也称为"内存压力"^(7)（参见图 12-6）。这些默认以颜色编码，表示内存压力在限制范围内、接近限制、溢出到磁盘。即使内存使用在限制范围内，当它接近 60~70% 以上时，你很可能会遇到性能下降。原因是由于内存使用量上升，Python 和 Dask 的内部机制将在后台运行成本更高的垃圾回收和内存优化任务，以防止其继续上升。

![spwd 1206](img/spwd_1206.png)

###### 图 12-6\. 监控界面中的工作节点内存使用情况

#### 任务进度

你可以在图 12-7 的进度条中看到任务完成情况的聚合视图。执行顺序是从上到下，尽管这并不总是意味着完全顺序执行。条形图的颜色对于调优特别信息丰富。图 12-7 中最右侧`sum()`和`random_sample()`的纯灰色表示任务已准备好运行，依赖数据已就绪，但尚未分配给工作节点。粗体的非灰色表示任务已完成，结果数据正在等待下一序列任务来获取。较淡的非灰色色块表示任务已完成，结果数据已移交，并从内存中清除。你的目标是保持纯色块在可管理的范围内，以确保充分利用分配的内存。

![spwd 1207](img/spwd_1207.png)

###### 图 12-7\. 按任务监控进度，汇总所有工作节点

#### 任务图

类似的信息也可以在任务图（Task Graph）上找到（参见图 12-8），从单个任务的角度展示。许多人会熟悉这类类 mapreduce 的 DAG。计算顺序从左到右显示，你的任务源自许多并行工作负载，分布在工作节点之间，最终得到一个分布在十个工作节点上的结果，在本例中。该图也是任务依赖关系的准确低级描述。颜色编码还突出了每个工作和数据当前处于计算生命周期的哪个阶段。通过查看此图，你可以了解哪些任务是瓶颈，以及可能是一个开始优化代码的好地方。

![spwd 1208](img/spwd_1208.png)

###### 图 12-8\. 任务图示例，显示每个任务的颜色编码状态，以及它们的前置和后续任务

工作节点选项卡允许你查看实时 CPU、内存、磁盘 IO 等（参见图 12-9）。如果你怀疑工作节点内存或磁盘空间不足，监控此选项卡会很有用。一些补救措施包括为工作节点分配更多内存，或选择不同的数据块大小或方法。

![spwd 1209](img/spwd_1209.png)

###### 图 12-9\. 10 个工作节点的 Dask 集群的工作节点监控选项卡

图 12-10 展示了工作节点事件监控。Dask 的分布式调度器运行在一个称为事件循环（event loop）的循环上，它管理所有待调度的任务和工作节点，管理计算的执行、通信和状态。`event_loop_interval`指标是衡量每个工作节点此循环迭代之间平均时间的度量。时间越短意味着调度器为该工作节点执行管理任务所需的时间越少。如果这个值升高，可能意味着多种情况，包括网络配置不佳、资源争用、高通信开销。如果这持续保持高位，你可能需要调查是否有足够的计算资源，并考虑为每个工作节点分配更大的资源，或将数据重新分块为更小的部分。

![spwd 1210](img/spwd_1210.png)

###### 图 12-10\. Dask 集群的工作节点事件监控选项卡

系统选项卡允许你跟踪 CPU、内存、网络带宽和文件描述符。CPU 和内存很容易理解。如果你的作业需要大量数据移动，HPC 用户会热衷于跟踪网络带宽。此处的文件描述符跟踪系统同时打开的输入和输出资源数量。这包括为读写打开的实际文件，也包括机器之间通信的网络套接字。系统同时打开的描述符数量是有限制的，因此非常复杂的作业或打开大量连接、卡住且不关闭的泄漏工作负载可能会造成麻烦。类似于内存泄漏，这可能会随着时间的推移导致性能问题。

性能分析选项卡允许你在聚合级别上查看执行代码所花费的时间，精确到具体的函数调用。这有助于识别造成瓶颈的任务。图 12-11 展示了任务持续时间直方图，它提供了每个任务以及该任务所需调用的所有子程序的精细视图，以及它们的运行时间。这有助于快速识别持续时间长于其他任务的任务。

![spwd 1211](img/spwd_1211.png)

###### 图 12-11\. Dask 作业的任务持续时间直方图

###### 提示

你可以在 Dask 客户端配置中使用`distributed.client.scheduler-info-interval`参数来更改日志记录间隔。

### 保存和共享 Dask 指标/性能日志

你可以通过仪表板实时监控 Dask，但一旦关闭集群，它就会消失。你可以保存 HTML 页面，也可以将指标导出为数据框本身，并编写自定义代码来获取指标（参见示例 12-8）。


 
你可以使用以下代码块为任何计算块手动生成性能报告，而无需保存整个运行时报告。任何在`performance_report("filename")`中传递的计算都将保存在该文件下。请注意，在底层，这需要安装 Bokeh。

对于更重量级的使用，你可以将 Dask 与 **Promethus** 结合使用，这是流行的 Python 指标和告警工具。这需要你部署`prometheus`。然后通过 Promethus，你可以连接其他工具，如用于可视化的 Grafana，或用于告警的 Pagerduty。

#### 示例 12-8. 生成并将 Dask 仪表板保存到文件

```
from dask.distributed import performance_report

with performance_report(filename="computation_report.html"):
    gnarl = da.random.beta(1,2, size=(10000, 10000, 10), chunks=(1000,1000,5))
    x = da.random.random((10000, 10000, 10), chunks=(1000, 1000, 5))
    y = (da.arccos(x)*gnarl).sum(axis=(1,2))
    y.compute()
```

Dask 的分布式调度器提供指标信息作为任务流对象，而无需使用 UI 本身。你可以直接从 Dask 访问任务流 UI 标签页中的信息，精确到你希望进行性能分析的代码行级别。示例 12-9 演示了如何使用任务流，然后从中提取一些统计数据到小型 pandas DataFrame 中，以便进一步分析和共享。

#### 示例 12-9. 使用任务流生成和计算 Dask 的运行时统计信息

```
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

### 高级诊断

你可以使用`dask.distributed.diagnostics`类插入自定义指标。这里的其中一个函数是`MemorySampler`上下文管理器。当你在`ms.sample()`中运行 Dask 代码时，它会记录集群上的详细内存使用情况。示例 12-10 虽然有点刻意，但展示了如何在两种不同的集群配置下运行相同的计算，然后绘制图表来比较两种不同的环境配置。

#### 示例 12-10. 为你的代码插入内存采样器

```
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

## 扩展和调试最佳实践

在这里，我们讨论在分布式集群设置中运行代码时一些常见的问题和被忽视的考虑因素。

### 手动扩展

如果你的集群管理器支持，你可以通过调用`scale`并指定所需的工作者数量来向上或向下扩展。你还可以指定 Dask 调度器等待直到分配了请求数量的工作者，然后使用`client.wait_for_workers(n_workers)`命令继续计算。这对于训练某些机器学习模型很有用。

### 自适应/自动扩展

我们在前面的章节中简要介绍了自适应扩展。你可以通过在 Dask 客户端上调用`adapt()`来启用集群的自动/自适应扩展。调度器分析计算，并调用扩展命令来添加或移除工作者。每种 Dask 集群类型，`KubeCluster`、`PBSCluster`、`LocalClusters`等都是处理实际请求、扩展和缩减工作者的集群类。如果你看到自适应扩展的问题，其中一个需要检查的地方是确保你的 Dask 正确地向集群管理器请求资源。当然，要在 Dask 中实现自动扩展，你必须能够在运行作业的集群内扩展自己的资源分配，无论是 HPC、托管云等。我们在前面的内存采样器示例中已经介绍了自适应扩展。请参考该示例获取代码片段。

### 持久化和删除昂贵的数据

某些中间结果可以在代码执行的更下游使用，但不是立即使用。在这些情况下，Dask 可能会删除数据，没有意识到在更下游还需要它，最终你将需要另一轮昂贵的计算。如果你识别出这种模式，可以使用`.persist()`命令。使用此命令时，你还应该使用 Python 内置的`del`命令，以确保在不再需要时将其移除。

### Dask Nanny

Dask Nanny 是一个用于管理工作者进程。其工作是防止工作者超出其资源限制，导致不可恢复的机器状态。它持续监控工作者的 CPU 和内存使用情况，并触发内存清理、压缩。如果工作者达到不良状态，它会自动重启工作者并尝试恢复之前的状态。

如果由于某种原因，包含计算昂贵且大数据块的工作者丢失，可能会出现复杂情况，nanny 将重启工作者，并尝试重做导致该点的工作。在此期间，其他工作者也会保留它们正在处理的其他数据，导致内存使用量激增。补救策略各不相同，从禁用 nanny、修改分块大小、工作者大小等。如果这种情况经常发生，你应该考虑持久化或将该数据写入磁盘。^(8)

如果你看到诸如"Worker exceeded 95% memory budget. Restarting"之类的错误消息，这很可能就是来源。它是负责启动工作者、监控、终止和重启工作者的类。这个内存比例以及溢出位置可以在`distributed.yaml`配置文件中设置。HPC 用户可以关闭 Nanny 的内存监控，如果系统本身有自己的内存管理策略。如果系统也会重启被终止的作业，你可以使用`--no-nanny`选项关闭 nanny。

### 工作者内存管理

默认行为是当工作者的内存达到约 60% 满时，它开始将一些数据发送到磁盘。超过 80% 时，它停止分配新数据。达到 95% 时，工作者被抢先终止，以避免 OOM。这意味着在你的工作者内存超过 60% 满后，会出现性能下降，通常最佳实践是保持较低的内存压力。

高级用户可以使用**主动内存管理器**（Active Memory Manager），这是一个守护进程，从集群的整体视图优化工作者的内存使用。你可以给这个管理器一个特定的优化目标，例如减少集群内相同数据的复制，或`retire_workers`，这是一个特殊的高级用例，当工作者被退役时将内存从一个工作者转移到另一个工作者，或其他自定义策略。在某些情况下，它已显示出对于相同任务可减少高达 20% 的内存使用量。^(9)

### 集群规模

自动/自适应扩展解决了"多少"的问题，但没有解决每个工作者应该"多大"的问题。也就是说，以下是一些经验法则：

*   调试时使用较小的工作者规模，除非你认为 bug 是由于给定的工作者数量过多导致的。


 
 *   根据输入数据大小和使用的 worker 数量来评估 worker 内存分配。

*   数据中的分块数量应与 worker 数量大致匹配。worker 数量少于分块数会导致部分分块在首轮计算结束前无法被处理，从而导致中间数据的内存占用更大 Trim 增大。反之，worker 数量多于分块数则会导致部分 worker 空闲。

*   如果可以选择增加 worker 数量并减少单个 worker 内存（与减少 worker 数量并增加单个 worker 内存相比），请分析数据的分块大小。该分块必须能容纳在一个 worker 中，并留有一定空间用于计算，这就确定了 worker 所需的内存。

对机器大小进行微调可能是一项永无止境的工作，因此了解对你的用途来说什么是"足够好"非常重要。

### 分块再探

我们在前面的章节中简要介绍了分块和分块大小。现在我们将此扩展到集群规模。分块大小和 worker 大小是 Dask 运作方式的核心，因为它在基于任务图的执行模型中对计算和数据采用块级视图。这是决定分布式计算如何工作的关键参数。在使用 Dask 和其他分布式系统时，我们发现这是我们在调节这类大型机器的旋钮和拨盘时需要牢记的基本概念之一。

对于给定的 worker 硬件配置和正在进行的计算，分块大小会有一个最佳平衡点，而用户的工作就是设置这个大小。找到精确的数字可能并不实用，但找到大致能给你带来最佳结果的配置类型却能产生巨大的影响。

分块的核心思想是以通信开销为代价，平衡计算和存储的负载。在一个极端，你有单机数据工程，数据在一个 Pandas dataframe 中，或者如果你有一个未分区的 Dask dataframe。通信成本不高，因为所有通信都发生在 RAM 与 GPU 或 CPU 之间，数据通过单台计算机的主板传输。随着数据量增长，这种整体块将无法工作，你会遇到内存不足错误，丢失之前所有的内存中计算。因此，你会使用像 Dask 这样的分布式系统。

在另一个极端，多台机器通过以太网电缆连接的、分块很小的非常碎片化的数据集，由于通信开销增大，协同工作会更慢，甚至可能超出调度器处理通信、收集和协调的能力。在这两个极端之间保持平衡，了解哪些问题需要哪些工具，是现代分布式数据工程的一项重要工作。

### 避免重新分块

当将多个数据流管道化到一个作业中时，你可能有两个数据集，它们的分块大小不同，即使数据维度匹配。在运行时，Dask 将不得不对其中一个数据进行重新分块以匹配另一个的分块大小。在运行时这样做可能会代价高昂且内存效率低下。如果发现这种情况，可以考虑设置一个单独的作业，在数据摄入你的作业之前进行重新分块。

## 定时作业

有许多不同的系统可以让你的作业按计划运行。这个计划可以是周期性和基于时间的，也可以由上游事件触发（如数据可用）。流行的作业调度工具包括 Apache Airflow、Flyte、Argo、GitHub Actions 和 Kubeflow。Airflow 和 Flyte 都内置了对 Dask 的支持，这可以简化定时任务的运行，因此我们认为它们都是定时 Dask 作业的绝佳选择。内置的运算符使跟踪失败变得更加容易，这一点很重要，因为对陈旧数据采取行动可能与对错误数据采取行动一样糟糕。

我们也经常看到人们使用 Unix `crontabs` 和 `schtasks`，但我们不建议这样做，因为它们在单台机器上运行，需要大量额外工作。

> **提示**
>
> 对于 Kubernetes 上的定时作业，你也可以让调度器创建一个 [DaskJob 资源](https://kubernetes.dask.org/en/latest/operator_resources.html#daskjob)，它将在集群内部运行你的 Dask 程序。

在附录 XXX 中，你将了解测试和验证的详细信息，这对定时和自动化作业尤为重要，因为没有时间进行手动检查。

## 部署监控

与许多其他分布式库一样，Dask 提供日志，你可以配置 Dask 日志发送到存储系统。具体方法因部署环境而异，如果你正在使用 Jupyter 也是如此。

一种通用的方式是通过 Dask 客户端上的 `get_worker_logs()` 和 `get_scheduler_logs()` 获取 worker 和调度器日志。你可以指定特定主题，并仅记录/读取相关主题。示例 XXX 展示了如何按主题记录和读取日志。

#### 示例 12-11. 按主题记录日志的基本示例

```
from dask.distributed import Client

client = Client()
client.log_event(topic = "custom_events", msg = "hello world")
client.get_events("custom_events")
```

你不限于记录字符串，还可以记录结构化事件。这对于性能分析或日志消息可能被可视化而非由人工单独查看的情况特别有用。在示例 XXX 中，我们通过分布式 softmax 函数实现这一点，记录事件并在客户端检索它们。

#### 示例 12-12. worker 上的结构化日志记录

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

## 结论

在本章中，你了解了 Dask Distributed 的各种部署选项，从商品术语云到高性能计算基础设施。你还学习了 Jupyter 魔法命令，以简化对远程部署信息的访问。根据我们的经验，Kubernetes 上的 Dask 和 Kubernetes 上的 Ray 上的 Dask 提供了我们所需的灵活性。你自己关于如何部署 Dask 的决定可能有所不同，特别是如果你在拥有现有集群部署的较大机构中工作。大多数部署选项在 ["Deploying Dask Guide"](https://docs.dask.org/en/stable/deploying.html) 中有详细介绍，Dask on Ray 是一个显著的例外，它在 [Ray 文档](https://docs.ray.io/en/latest/data/dask-on-ray.html) 中有介绍。


 
你还了解了运行分布式工作负载时需要考虑的运行时因素和跟踪指标，以及 Dask 仪表板中用于实现这一目标的各种工具，并扩展了更高级的用户自定义指标生成功能。利用这些指标，你学习了调优 Dask 分布式集群的概念基础、故障排查方法，以及它与 Dask 和分布式计算的基本设计原则之间的关系。

^(1) 我们（目前）不为云提供商工作，所以如果你的笔记本电脑能跑，那当然更好。只是记得使用源代码管理。不过如果可能的话，将其部署到服务器上也是一个有用的练习，可以捕获依赖关系并确保你的生产环境能够在笔记本电脑丢失的情况下存活。

^(2) PEP20 保持乐观

^(3) 注意这会安装 "Helm 3.X"。与 Python3 类似，Helm 3 相比 Helm 2 有[大量破坏性变更](https://helm.sh/docs/topics/v2_v3_migration/)，所以当你阅读文档（或安装软件包）时，请确保它引用的是当前的主要版本。

^(4) 混合工作节点类型；参见 Dask 文档中的["工作节点资源"](https://distributed.dask.org/en/stable/resources.html)以及博客文章["如何使用 Dask Helm Chart 运行不同的工作节点类型"](https://www.dask.org/blog/how-to-run-different-worker-types-with-the-dask-helm-chart)。

^(5) 在某些方面，HPC 和集群管理器是同一事物的不同名称，集群管理器来自工业界，而 HPC 来自研究机构。HPC 集群往往拥有并使用共享网络存储，这在工业界并不常见。

^(6) 你也可以运行 SSH socks 代理，这样可以轻松访问 HPC 集群内的其他服务器，但需要更改浏览器配置（而且对 Dask 客户端无效）。

^(7) 你可以将内存想象成一个气球，我们不断往里面充气，随着压力增大，越有可能出现问题。我们承认这个比喻有点牵强。

^(8) 有一个旋钮可以用来控制前置任务完成的速度。有时过快地运行所有简单任务可能会导致大量中间数据堆积，等待后续步骤处理，从而导致不期望的高内存饱和度。查看与 `distributed.scheduler.worker-saturation` 相关的文档以获取更多信息。

^(9) 你可以在 Dask 的[文档](https://distributed.dask.org/en/latest/active_memory_manager.html)中了解更多信息。

^(10) Holden 是[*Kubeflow for Machine Learning*](https://learning.oreilly.com/library/view/kubeflow-for-machine/9781492050117/)（O'Reilly 出版）的合著者，所以她在这里有偏向性。

# 附录 A. Dask 用户需要了解的关键系统概念

我们在本书中根据需要简要介绍了一些分布式系统概念，但当你准备独立前行时，回顾一些 Dask 所基于的核心概念是个好主意。在本附录中，你将了解更多 Dask 中使用的关键原则，以及它们如何影响你在 Dask 之上编写的代码。

## 测试

测试是数据科学和数据工程中经常被忽视的部分。我们的一些工具，如 SQL 和 Jupyter 笔记本，并不鼓励或不便进行测试——但这并不能免除我们测试代码的责任。数据隐私问题可能增加另一层挑战，我们不想存储用户数据用于测试，这就要求我们努力创建"假"数据用于测试，或将代码拆分为可测试的组件，以便在不需要用户数据的情况下进行测试。

### 手动测试

我们在编写软件或数据工具时经常会进行某种形式的手动测试。这可能包括简单地运行工具并"目测"结果，看看它们是否"看起来"合理。手动测试耗时且无法自动重复，所以虽然它在开发过程中很有用，但对于长期项目来说是不够的。

### 单元测试

单元测试指的是测试单独的代码"单元"，而不是整个系统一起测试。这要求你的代码由不同的单元组成，如模块或函数。虽然这在笔记本中较少见，但我们认为为可测试性而组织代码是一个好的实践。

为笔记本编写单元测试可能具有挑战性，doctest 稍微容易一些，可以直接内联在笔记本中。如果你想使用传统的单元测试库，[ipython-unittest magics](https://github.com/JoaoFelipe/ipython-unittest) 可以让你在笔记本中内联单元测试。

### 集成测试

集成测试指的是测试系统的不同部分如何协同工作。集成测试通常更接近代码的"真实"使用方式，但可能更复杂，因为它涉及设置其他系统来进行测试。你可以（在一定程度上）使用一些相同的库进行集成测试，但这些测试往往涉及更多的设置和清理工作。^(1) 集成测试也更可能"不稳定"，因为在开始测试之前确保软件所需的所有不同组件都存在于测试环境中可能具有挑战性。

### 测试驱动开发

测试驱动开发包括获取代码的需求或期望，先编写测试，然后再编写代码。对于数据科学流水线，这通常可以通过创建样本输入（有时称为黄金数据集）并写出你期望的输出来实现。测试驱动开发可能很复杂，尤其是在集成多个数据源时。

虽然你不需要使用测试驱动开发，但我们认为在数据流水线开发的同时编写测试是很重要的。虽然开发后添加的测试总比没有测试好，但根据我们的经验，开发过程中你所拥有的上下文能帮助你创建更好的测试（并尽早验证你的假设）。

### 属性测试

属性测试可能是解决生成覆盖所有边缘情况的测试数据这一挑战的绝佳方案。与其编写传统的"对于输入 A 期望结果 B"，你指定的是属性，比如"如果我们有 0 个客户，我们应该有 0 笔销售"或"对于所有（有效的）客户，他们在此流水线之后应该有一个欺诈分数"。

Python 中最流行的属性测试库是 [Hypothesis](https://hypothesis.readthedocs.io/en/latest/)。

### 使用笔记本

测试笔记本很痛苦，这很遗憾，因为笔记本非常流行。一般来说，你可以将测试放在笔记本外部，这样可以使用现有的 Python 测试库，或者尝试将其放在笔记本内部。

#### 笔记本外部测试

"传统"的选择（除了忽略它）是将你想要测试的代码部分重构到单独的"常规" Python 文件中，并使用"正常"的测试库进行测试。虽然部分重构可能很痛苦，但重写为更可测试的组件也能给调试带来好处。


 
[testbook project](https://testbook.readthedocs.io/en/latest/)是重构的替代方案，它采用了一种有趣的方法，允许你在笔记本外部编写测试，并且不需要你放弃使用笔记本。相反，你可以使用库的装饰器来标注测试，例如`@testbook('untitled_7.ipynb', execute=True)`，它会在执行测试之前导入并执行该笔记本。你还可以控制笔记本的哪些部分被执行，但这种部分执行可能比较脆弱，容易在更新时出现问题。

## 笔记本内测试：内联断言

有些人喜欢在笔记本中使用内联断言作为测试的一种形式。在这种情况下，如果某些内容失败（例如，应该有一些客户的断言），笔记本的其余部分将不会运行。虽然我们认为拥有内联断言很好，但我们不认为它能替代传统测试。

## 数据与输出验证

虽然良好的测试可以发现许多问题，但有时现实世界比我们想象的更有创造性，我们的代码仍然会失败。在许多情况下，最糟糕的情况是我们的程序失败并产生一个我们不知道是错误的不正确输出，然后我们（或其他人）根据其结果采取行动。验证试图在我们的作业失败时通知我们，以便我们可以在其他人之前采取行动。在许多方面，这就像在提交学期论文之前运行拼写检查——如果有几个错误还好，但如果所有内容都是红色的，那可能最好再仔细检查一遍。根据你的作业内容，验证方式会有所不同。

你可以使用许多不同的工具来验证 Dask 作业的输出，当然包括 Dask 本身。一些工具，如 [TFX 的数据验证](https://www.tensorflow.org/tfx/data_validation/get_started)，尝试比较先前版本的统计相似性和模式变化。^(2) [Pydantic](https://docs.pydantic.dev/) 相对较新，但具有 Dask 集成，并且能很好地进行类型和模式验证。你还可以使用其 Hypothesis 组件（不同于 Python 的 Hypothesis）进行更复杂的统计断言。

ML 模型可能更难在不影響用户的情况下进行验证，但统计技术仍然有帮助（以及增量部署）。由于 ML 模型是从数据产生的，一个好的（部分）步骤可以是验证数据。

思考管道失败可能带来的后果是有用的，例如，你可能希望花更多时间验证一个确定临床试验药物剂量的管道，相比之下，一个预测哪个版本广告最成功的作业。^(3)

## 点对点与集中式分布式

即使在分布式系统内部，也存在各种级别的"分布式"。^(4) Dask 是一个"集中式"分布式系统，其中有一个静态的领导节点负责各种任务和工作人员之间的协调。在更分布式的系统中，没有静态的领导节点，如果头节点消失，其余的对等节点可以选举新的头节点，如 Zookeeper。在更分布式的系统中，头节点和其他节点之间没有区别，集群中的所有节点在软件角度来看都是同等能力的（硬件可能不同）。

集中式分布式系统往往更快，但在扩展方面更早遇到限制，并且围绕集中式组件的故障存在挑战。

## 并行方法

有许多不同的方式来拆分我们的工作，在本书中，我们主要研究了任务并行和数据并行。

### 任务并行

Dask delayed 和 Python 的多进程都代表任务并行。使用任务并行，你不限于执行相同的代码。任务并行提供了最大的灵活性，但需要对代码进行更多更改才能利用。

### 数据并行

数据并行是指将相同的操作并行运行在不同的数据块（或分区）上。这是对数据框和数组进行操作的一种绝佳技术。数据并行依赖于分区来拆分工作。我们在数据框章节中详细介绍了分区。

#### 洗牌与窄变换 vs 宽变换

窄变换（或没有任何聚合或洗牌的数据并行）通常比涉及洗牌或聚合的"宽"变换快得多。虽然这个术语借自 Spark 社区，但这种区别（以及对容错性的影响）同样适用于 Dask 的数据并行操作。

#### 局限性

数据并行并不适合许多不同类型的工作。即使在处理数据问题时；它也不太适合执行许多不同的事情（非均匀计算）。数据并行通常不太适合少量数据的计算，例如模型服务，在那里你可能需要一次评估单个请求。

### 负载均衡

负载均衡是看待并行的另一种方式，其中系统（或多个系统）将请求（或任务）路由到不同的服务器。负载均衡可以从基本的轮询到"智能"的，利用关于工作人员/服务器的相对负载、资源和数据的信息来调度任务。负载均衡越复杂，负载均衡器需要做的工作就越多。在 Dask 中，所有这些负载均衡都是集中处理的，这要求头节点对大多数工作人员的状态有相对完整的了解，以便智能地分配任务。

在另一个极端的"简单"负载均衡中，一些系统如基于 DNS 轮询的负载均衡（Dask 中未使用）没有任何关于系统负载的信息，只是选择"下一个"节点。当任务（或请求）的复杂程度大致相等时，基于轮询的负载均衡可以很好地工作。这种技术最常用于处理 Web 请求或外部 API 请求，在那里你对发出请求的客户端没有太多控制权。你最有可能在模型服务中看到这种情况，如翻译文本或预测欺诈交易。

## 网络容错与 CAP 定理

如果你搜索"分布式计算概念"，你很可能会遇到 CAP 定理。CAP 定理最适用于分布式数据存储，但无论如何理解它都是有用的。CAP 定理指出，我们无法构建一个同时满足一致性、可用性和分区容忍性的分布式系统。分区可能由硬件故障引起，或者更常见的是由网络链路过载引起。

Dask 本身已经做出了不具分区容忍性的权衡；网络分区中拥有"领导者"的那一方会继续运行，而另一方则无法继续。

理解这如何适用于你从 Dask 访问的资源很重要。例如，你可能会遇到网络分区意味着 Dask 无法写入其输出的情况。或者，在我们看来更糟的是，它可能导致 Dask 存储的数据被丢弃的情况。^(5)

由 Kyle Kingsbury 创建的 [Jepsen 项目](https://jepsen.io/)是我们所知道的用于测试分布式存储和查询系统的最佳项目之一。

## 递归（尾递归及其他）

递归是指调用自身的函数（直接或间接）。当它是间接的时候，称为`co-recursion`，返回最终值的递归函数称为`tail-recursive`。^(6) 尾递归函数类似于循环，有时语言可以将尾递归调用转换为循环或映射。


 
递归函数有时会在无法对其进行优化的语言中被避免使用，因为调用函数存在开销。相反，用户会尝试使用循环来表达递归逻辑。

过度的非优化递归可能导致栈溢出错误。在 C、Java、C++ 等语言中，栈内存与主内存（也称为堆内存）分开分配。在 Python 中，递归的数量由 `setrecursionlimit` 控制。Python 提供了[尾递归注解](https://chrispenner.ca/posts/python-tail-recursion)，可用于帮助优化这些递归调用。

在 Dask 中，虽然递归调用没有完全相同的栈问题，但过度递归可能是"头"节点负载过高的原因之一。这是因为调度递归调用必须经过头节点，而且大量的递归函数会导致 Dask 的调度器在出现任何栈大小问题之前就先慢下来。

## 版本控制与分支：代码与数据

版本控制是计算机科学中的一个重要概念，它可以应用于代码和数据。理想情况下，版本控制可以轻松撤销错误并回退到早期版本，或同时探索多个方向。我们产生的许多项目都是代码和数据的组合，要真正实现快速回滚和支持实验的目标，你需要同时对你的代码和数据进行版本控制。

源代码的版本控制工具已经存在很长时间了。对于代码，[Git](https://git-scm.com/) 已成为使用最广泛的开源版本控制系统，超越了 Subversion、并发版本系统（CVS）等工具。

虽然彻底理解 Git 可能非常复杂，^(7) 但在日常使用中，有一些[核心命令](https://git-scm.com/docs/giteveryday)通常足以应对大部分使用场景。教授 Git 超出了本附录的范围，但有很多资源可供参考，包括 Raju Gandhi（O'Reilly）所著的[*Head First Git*](https://learning.oreilly.com/library/view/head-first-git/9781492092506/) 和 Julia Evans 所著的 *Oh Shit Git*，以及免费的在线资源。

不幸的是，软件版本控制工具目前在 Notebook 集成方面的体验还不是最好的，通常需要 [ReviewNB](https://www.reviewnb.com/) 等额外工具才能使变更易于理解。

现在一个自然的问题是，你能用与软件版本控制相同的工具来管理数据版本吗？有时可以，前提是数据足够小且不包含任何个人信息，对数据使用源代码控制是可以接受的。然而，软件通常以文本形式存储，且通常比数据小得多，许多源代码控制工具在文件大小开始超过几十 MB 时就无法正常工作了。

相反，[LakeFS](https://lakefs.io/) 等工具在现有外部数据存储（如 S3、HDFS、Iceberg、Delta）之上添加了类 Git 的版本控制语义。^(8) 另一个选择是手动复制表格，但我们发现这会导致命名笔记本和 Word 文档时熟悉的"-final2-really-final"问题。

## 隔离与嘈杂邻居

到目前为止，我们讨论的是能够拥有自己 Python 包的隔离，但还有更多种类的隔离。其他一些隔离级别包括 CPU、GPU、内存和网络。^(9) 许多集群管理器不提供完全隔离——这意味着如果你的任务被调度到"错误"的节点上，它们可能会有很差的性能。常见的解决方案是按完整节点的资源量来请求资源，以避免其他作业与你的作业一起被调度。

严格的隔离也可能有缺点，特别是如果它们不支持"突发"（bursting）的话。没有突发能力的严格隔离可能导致资源"浪费"，但对于关键任务工作流来说，这通常是权衡之选。

## 机器容错

容错是分布式计算中的一个关键概念，因为你添加的计算机越多，任何给定计算机发生故障的概率就越高。在一些较小规模的 Dask 部署中，机器容错不是那么重要，所以如果你只在本地模式或在桌下保管的约 3 台计算机上运行 Dask，你可以跳过本节。^(10)

Dask 的核心容错方法是"重新计算"丢失的数据。这是许多现代数据并行系统选择的方法，因为故障并不十分常见，所以让无故障情况下的性能优先是首要任务。^(11)

重要的是要考虑，在 Dask 的容错方面，Dask 连接的组件中可能的故障条件是什么。虽然重新计算对于分布式计算来说是一个不错的方法，但分布式存储有不同的权衡。

Dask 的故障重新计算方法意味着 Dask 用于计算的数据在需要时仍然可供 Dask 重新加载。在大多数系统中，情况会是这样，但在某些流式系统中，你可能需要配置更长的 TTL，或者在顶层设置缓冲区，以提供 Dask 所需的可靠性。此外，如果你正在部署自己的存储层，例如 `minio`，重要的是要以最小化数据丢失的方式进行部署。

Dask 的容错不延伸到"领导者"节点。对此的部分解决方案通常称为高可用性，即 Dask 外部的系统监控并重启你的 Dask 领导者节点。

容错技术通常也在缩减规模时使用，因为它们都涉及节点的丢失。

## 可扩展性（向上和向下）

可扩展性是指分布式系统处理更大问题的能力，以及有时被忽视的、在需求减少时缩小的能力（比如研究生去睡觉之后）。在计算机科学中，我们通常将可扩展性分为"水平"或"垂直"两种。水平扩展是指添加更多计算机，而垂直扩展是指使用更大的计算机。

另一个重要考虑因素是"自动"与"手动"扩展。在自动扩展中，执行引擎（在我们的例子中是 Dask）会为我们扩展资源。Dask 的自动扩展器会在需要时通过添加工作节点来进行水平扩展（前提是部署支持）。要进行垂直扩展，你可以将更大的实例类型添加到 Dask 的自动扩展器中，并在作业中请求这些资源。

> **注意**
>
> 在某种程度上，Dask 的任务"窃取"可以被视为一种自动垂直扩展。如果一个节点无法（或特别慢地）处理任务，那么另一个 Dask 工作节点可以"窃取"该任务。实际上，自动扩展器不会分配更高资源的节点，除非你调度了请求这些资源的任务。

## 缓存、内存、磁盘和网络：性能如何变化

Dask 作业通常是数据密集型的，将数据传输到 CPU（或 GPU）的成本可能对性能产生很大影响。CPU 缓存通常比从内存读取快一个数量级以上。从 SSD 读取数据大约比内存慢 4 倍，而在数据中心内发送数据可能慢约 10 倍。^(12) CPU 缓存通常只能容纳少量元素。

从 RAM（甚至更糟的磁盘/网络）传输数据可能导致 CPU"停滞"或无法进行任何有用的工作。这使得"链式"操作尤为重要。

[Computers Are Fast 网站](https://computers-are-fast.github.io/) 用真实代码很好地说明了这些性能影响。

## 哈希


 
哈希不仅是 Dask 的重要组成部分，也是计算机科学中的通用技术。Dask 使用哈希将复杂的数据类型转换为整数，以便将数据分配到正确的分区。哈希通常是一种"单向"操作，将较大的键空间嵌入到较小的键空间中。对于许多操作（如将数据分配到正确分区），你希望哈希计算速度快。然而，对于伪匿名化和密码等任务，你会故意选择较慢的哈希算法，并经常增加迭代次数，以增加逆向破解的难度。选择适合目的的哈希算法非常重要，因为不同的行为在一种用例中可能是特性，而在另一种用例中却可能是缺陷。

## 数据局部性

对于简单计算，数据传输成本可能很快超过数据计算成本。在可能的情况下，将任务调度到已经拥有数据的节点上通常会快得多，因为任务总归要调度到某个地方（例如，无论如何你都要承担复制任务的网络成本），但如果将任务放在正确的位置，就可以避免移动数据。网络复制通常也比磁盘慢。

Dask 允许你在 `client.submit` 中通过 `workers=` 参数指定目标工作节点。此外，如果你有需要在各处访问的数据，与其进行常规的分发（scatter），不如通过添加 `broadcast=True` 进行广播，这样所有工作节点都能拥有该集合的完整副本。

## 恰好一次与至少一次

在大多数软件开发中，"恰好一次"的概念是如此理所当然，以至于我们甚至不会将其视为一项需求。例如，银行账户的双重借记或贷记可能是灾难性的。由于 Dask 的容错机制，在 Dask 中实现恰好一次执行需要使用外部系统。常见的方法是使用数据库（分布式或非分布式）并结合事务来确保恰好一次执行。

并非所有分布式系统都面临这一挑战。对于输入和输出可控、通过冗余写入实现容错的系统，恰好一次执行更容易实现。一些使用故障重算的系统，仍然可以通过集成分布式锁来提供恰好一次执行。

## 结论

分布式系统很有趣，但正如你从分布式系统概念中看到的，它们增加了大量的开销。如果你不需要分布式系统，那么使用本地模式的 Dask 和本地数据存储可以大大简化你的工作。无论你选择本地模式还是分布式模式，对通用系统概念的理解都将帮助你构建更好的 Dask 流水线。

^(1) 这可能包括创建数据库、填充数据、启动集群服务等。

^(2) 我们不建议在新环境中使用 TFX，因为它可能难以运行。

^(3) 我们承认社会通常并非如此构建。

^(4) 注意：本节的一个替代标题可能是"Dask 与 BitTorrent 的不同之处"。

^(5) 这不是数据库最常见的容错方式，但一些常见数据库的默认配置可能导致这种情况。

^(6) 此处的 `Indirect` 表示中间有另一个函数；例如，A 调用 B，B 调用 A，就是协同递归的一个例子。

^(7) 一篇经典的 [xkcd 漫画](https://xkcd.com/1597/) 出奇地贴近我们早期使用 Git 的经历。

^(8) 利益冲突披露：我喜欢 LakeFS 团队的人，并且从他们那里收到过一件 T 恤。一些替代方案包括 project nessie（专注于 Iceberg 表）。

^(9) 例如，同一节点上的两个机器学习任务可能都试图使用所有 CPU 资源。

^(10) 我们选择三，因为工作节点（不含驱动节点）故障的概率仅为驱动节点（我们无法从中恢复）的两倍，而且随着机器数量的增加，这一比例线性增长。

^(11) 你可以缓存中间步骤以减少重新计算的成本，但这仅在缓存位置未发生故障时有效，而且需要你清理任何缓存。

^(12) 确切的性能数据取决于你的硬件。

# 附录 B. 可扩展数据框：比较与一些历史

Dask 的分布式类 pandas 数据框是我们认为的关键特性之一。存在各种不同的方法来提供可扩展的类数据框功能。Dask 数据框脱颖而出的重要因素之一是对 Pandas API 的高度支持，其他项目正在迅速追赶。本附录比较了一些不同的当前和历史数据框库。

为了理解差异，我们将查看几个关键因素，其中一些与我们在 [Link to Come] 中建议的技术相似。第一个是 API 的"样貌"如何，以及你使用 pandas 的现有技能和代码有多少可以迁移。然后我们将查看有多少工作被迫在单线程、驱动节点/头节点、以及单个工作节点上执行。

可扩展数据框不一定意味着分布式，尽管分布式扩展通常能够以可承受的方式处理比单机选项更大的数据集，而且在真正大规模的场景下，它是唯一 唯一实用的选择。

## 工具

你会在许多工具中看到的常见依赖之一是它们都构建在 ASF Arrow 之上。虽然 Arrow 是一个出色的项目，我们希望看到它继续被采用，但它存在一些 [类型差异](https://arrow.apache.org/docs/python/pandas.html)，尤其是在可空性方面。^(1) 这些差异意味着大多数使用 Arrow 构建的系统共享一些共同的限制。

Open Multi-Processing (OpenMP) 和 Open Message Passing Interface (OpenMPI) 是许多这些工具依赖的另外两个常见依赖。尽管缩写相似（这也是最常见的称呼方式），但它们采用了根本不同的并行化方法。OpenMP 是一个专注于共享内存（可能具有非统一访问）的单机工具。OpenMPI 支持多台机器，不使用共享内存，而是使用消息传递（概念上类似于 Dask 的 actor 系统）进行并行化。

### 仅单机

单机可扩展数据框专注于并行化计算或允许数据不必全部同时驻留在内存中（例如，部分可以驻留在磁盘上）。从某种程度上说，这种"数据可以驻留在磁盘上"可以通过操作系统层面的"交换文件"来解决，但在实践中，由库来智能地进行元素换入换出有其优势。

#### Pandas


 
在“扩展数据框”一节中提到 pandas 可能看似有些奇怪，但记住我们正在与之比较的“基准线”是什么是很有用的。`pandas`通常是单线程的，并且要求所有数据都能放入单台机器的内存中。你可以使用各种“技巧”在`pandas`中处理更大的数据集，例如创建巨大的交换文件，或者串行处理较小的数据块。值得注意的是，这些技术中的许多已经被纳入了扩展`pandas`的工具中，所以如果你需要这样做，那可能是时候开始探索扩展选项了。另一方面，如果一切在`pandas`中运行良好，那么使用`pandas`本身就能获得 100% 的`pandas` API 兼容性，这是其他选项都无法保证的。此外，[pandas 作为直接需求的程度超过了任何可扩展的 pandas 工具。](https://sourcegraph.com/search?q=context:global+pandas+file:requirements.txt&patternType=standard&sm=1&groupBy=repo)

## H2O 的 DataTable

`DataTable`是一种单机的类`DataFrame`尝试，旨在将处理能力扩展到 100GB（虽然项目作者将其描述为“大数据”，但我们认为它更像是中等规模的数据）。`DataTable`虽然用于 Python，但并未复制`pandas`的 API，而是旨在继承 R 的`data.table` API 的大部分内容。这使其成为从 R 转来的团队的绝佳选择，但对于忠实的`pandas`用户来说可能不太有吸引力。`DataTable`也是一个“单一公司”的开源项目，隶属于 H2O 的 GitHub，而非基金会或独立组织。在撰写本文时，它的[开发者活动相对集中](https://github.com/h2oai/datatable/graphs/contributors)。它有活跃的 CI（在传入的 PR 上运行），我们认为这表明软件质量较高。`DataTable`可以使用`OpenMP`在单机上并行计算，但它并不要求使用`OpenMP`。

## Polars

`Polars`是另一个单机可扩展的`DataFrame`，但它采用的核心功能编写语言是 Rust，而非 C/C++ 或 Fortran。与许多分布式数据框工具一样，`polars`使用 ASF 的 Arrow 项目来存储`DataFrame`。类似地，`polars`使用惰性求值来使`polars`能够流水线化操作，并在内部对`DataFrame`进行分区/分块，因此（大多数情况下）它一次只需要将部分数据保留在内存中。`polars`拥有[单机可扩展数据框中最大的开发者社区之一](https://www.pola.rs/benchmarks.html)。`Polars`在其主页上链接了基准测试，显示它比许多分布式工具快得多——但这种比较只有在分布式工具被限制在单机上时才有意义，而这种情况不太可能。`Polars`通过使用单机中的所有核心来实现并行。`Polars`有[详尽的文档](https://pola-rs.github.io/polars-book/user-guide/introduction.html)，并且还有一个专门介绍从“常规”`pandas`迁移时可以期待什么的章节。它不仅拥有 CI，还将基准测试集成到了每个 PR 中，并针对多个 Python 版本和环境进行测试。

## 分布式

扩展`DataFrame`的大多数工具本质都是分布式的，因为在某一点上，单机上的所有花哨技巧也只能帮你走到这一步。

## ASF Spark DataFrame

Spark 最初推出的是自己所谓的“弹性分布式数据集”（`RDD`），然后迅速添加了更像`DataFrame`的 API，称为`DataFrame`。这引起了很多兴奋，但许多人将其理解为“类`pandas`”，而 Spark 的（初始）`DataFrame`更像是“类 SQL”的`DataFrame`。Spark 主要用 Scala 和 Java 编写，这两种语言都在 Java 虚拟机（`JVM`）上运行。虽然 Spark 有 Python API，但它涉及`JVM`和 Python 之间大量的数据传输，这可能很慢并增加内存需求。Spark `DataFrame`是在 ASF Arrow 之前创建的，因此它们有自己的内存存储格式，但此后已添加了对使用 Arrow 在 Java 虚拟机（`JVM`）和 Python 之间进行通信的支持。

`PySpark`错误尤其难以调试，因为当任何出错时，你会同时收到 Java 异常和 Python 异常。

## Sparkling Pandas

Sparkling Pandas 是我们唯一可以自信地说不要使用的库（因为 Holden 共同编写了它），而不必担心人们会不高兴。^(2) Sparkling Pandas 构建在 ASF Spark 的`RDD`和`DataFrame` API 之上，以提供（部分）更像 Python 的 API，但正如其标志是一只熊猫在便利贴上吃竹子，你可以看到我们并没有“完全做到”。Sparkling Pandas 确实证明了通过重用`pandas`本身的部分功能，可以提供类似`pandas`的体验。

对于“易并行”类型的操作，通过使用`map`将 Python 代码委托给每个`DataFrame`，从`pandas` API 添加每个函数都非常快。一些操作，如`dtypes`，仅在第一个`DataFrame`上进行评估。分组和窗口操作则更为复杂。

由于最初的共同作者们有其他关注领域的日常工作，该项目未能超越概念验证阶段。

## Spark Koalas/Spark Pandas DataFrames

Koalas 项目最初来自 DataBricks，已被集成到 Spark 3.2 中。Koalas 遵循类似的分块`pandas` `DataFrame`的方法，但这些`DataFrame`被表示为 Spark `DataFrame`而非 Arrow `DataFrame`。与大多数系统一样，`DataFrame`是惰性求值的，以允许流水线化。Arrow 用于在`JVM`和 Python 之间传输数据，因此你仍然拥有 Arrow 的所有类型限制。该项目受益于成为大型社区的一部分，并与许多传统的“大数据”技术栈互操作。这来自于它是`JVM`和 Hadoop 生态系统的一部分，这也带来了一些性能上的缺点。目前，在`JVM`和 Python 之间移动数据会增加开销，而且一般来说，Spark 专注于支持重量级的任务。

Spark Koalas / Spark Pandas Data Frames 上的分组操作目前尚不支持部分聚合。这意味着一个键的所有数据必须能放入一个节点。

## Cylon

Cylon 的主页非常关注“基准测试”，但他们选择的基准测试（在单机上将 Cylon 与 Spark 进行比较）是一个容易获胜的比较，因为 Spark 是为分布式使用而非单机使用而设计的。Cylon 使用`PyArrow`进行存储，并使用`OpenMPI`管理其任务并行性。Cylon 还有一个名为`GClyon`的 GPU 后端。`PyClon`的文档还有很大的增长空间，而且其 API 文档的链接目前已损坏。

他们的社区似乎每年约有 30 条消息，而且试图找到该`DataFrame`库的任何开源用户[都一无所获](https://oreil.ly/uroxr)。[贡献者文件](https://github.com/cylondata/cylon/blob/4c867b16b5b65301835f86caee3412bde2ed2860/docs/docs/contributors.md?plain=1#L4)和 LinkedIn 显示大多数贡献者都来自同一所大学。

该项目遵循了一些软件工程最佳实践，如启用 CI。话虽如此，相对较小（ visibly active）的社区和缺乏清晰的文档意味着，在我们看来，依赖 Cylon 会比其他一些选项更加复杂。

## Ibis


 
这个 Ibis 项目承诺"Python 分析的灵活性与现代 SQL 的规模和性能"。它将你类似 pandas 的代码（尽可能）编译成 SQL。这很方便，因为不仅许多大数据系统（如 Hive、Spark、BigQuery 等）支持 SQL，而且 SQL 也是绝大多数数据库的事实上的查询语言。不幸的是，SQL 的实现并不统一，因此在不同后端引擎之间切换可能会导致问题，但他们在[跟踪哪些 API 适用于哪些后端](https://ibis-project.org/backends/support_matrix/#ibis.expr.types.geospatial.GeoSpatialValue)方面做得很好。当然，这种设计将你限制在可以用 SQL 表达的那类表达式中。

## Modin

与 Ibis 类似，Modin 与许多其他工具略有不同，因为它有多个分布式后端，包括 Ray、Dask 和 OpenMPI。Modin 的既定目标是处理从"1MB 到 1TB+"的数据，这是一个试图覆盖的广泛范围。Modin 的主页还声称"只需更改一行代码即可扩展你的 pandas 工作流"，虽然这句话很 catchy，但我们认为它在 API 兼容性和利用并行与分布式系统所需的知识方面过度承诺了。在我们看来，Modin 非常令人兴奋，因为每个分布式计算引擎都有自己的 Pandas API 重新实现似乎是愚蠢的。Modin 拥有一个非常活跃的开发社区，核心开发者来自多家公司和不同背景。另一方面，我们认为当前的文档在帮助用户理解 Modin 的局限性方面做得还不够好。值得庆幸的是，你在 Dask DataFrame 上积累的大部分直觉仍然适用于 Modin。我们认为 Modin 非常适合需要在不同计算引擎之间切换的个人。

> **Warning**
>
> 与其他系统不同，Modin 是即时求值的，这意味着它无法利用计算的自动流水线化。

## Vanilla Dask DataFrame

我们在这里有偏见，但我们认为 Dask 的 DataFrame 库在易于上手和明确其局限性之间取得了出色的平衡。Dask 的 DataFrame 有大量来自不同公司的贡献者。Dask DataFrame 具有相对较高的并行度，包括分组操作，这在许多其他系统中是找不到的。

## cuDF

`cuDF` 扩展了 Dask DataFrame 以添加对 GPU 的支持。然而，它主要是一个单公司项目，来自 NVIDIA。这很合理，因为 NVIDIA 想向你销售更多 GPU，但这也意味着它不太可能，比如说，在短期内添加对 AMD GPU 的支持。如果 NVIDIA 继续看好销售更多用于数据分析的 GPU，而这类分析最好通过类 pandas 接口来实现，那么这个项目可能会继续得到维护。

`cuDF` 不仅有 CI，还有浓厚的代码审查文化，并设有按区域划分的职责。

## Conclusion

在理想世界中，会有一个明确的赢家，但正如你所见，不同的可扩展 DataFrame 库服务于不同的目的，除了那些已经被放弃的项目，其他都有潜在的用武之地。我们认为所有这些库都有其存在的 place，具体取决于你的确切需求。

# Appendix C. Debugging Dask

根据你的调试技术，迁移到分布式系统可能需要一套新的技术。虽然你可以在远程模式下使用调试器，但通常需要更多的设置工作。在许多其他情况下，你也可以在本地运行 Dask 以使用现有的调试工具，不过请相信我们，有相当数量难以调试的错误不会在本地模式下出现。Dask 有一种特殊的混合方法。有些错误发生在 Python 之外，使它们更难调试，如容器内存不足（OOM）错误、段错误和其他原生错误。

> **Note**
>
> 其中一些建议适用于分布式系统，包括 Ray 和 Apache Spark。因此，本章的一些内容与 *High Performance Spark* 第二版和 *Scaling Python with Ray*（O'Reilly）共享。

## Using Debuggers

在 Dask 中使用调试器有几种不同的选择。PyCharm 和 PDB 都支持连接到远程调试器进程，但 figuring out 你的任务在哪里运行以及设置远程调试器可能是一个挑战。有关 PyCharm 远程调试的详细信息，请参阅 JetBrains *** 文章 ["Remote Debugging with PyCharm"](https://www.jetbrains.com/help/pycharm/remote-debugging-with-product.html)。一种选择是使用 `epdb`，通过在 actor 内部运行 `import epdb; epdb.serve()` 来实现。最简单的方法（虽然不完美）是让 Dask 通过在失败的 future 上运行 `client.recreate_error_locally` 来在本地重新运行失败的任务。

## General Debugging Tips with Dask

你可能有自己的标准调试技术来处理 Python 代码，这并不是要取代它。一些对 Dask 有帮助的通用技术包括：

* 将失败的函数拆分成更小的函数；更小的函数更容易隔离问题。
* 小心引用函数外部的变量，这可能导致非预期的作用域捕获，序列化比预期更多的数据和对象。
* 采样数据并尝试在本地复现（本地调试通常更容易）。
* 使用 [mypy](https://mypy-lang.org/) 进行类型检查，虽然我们为了节省空间在许多示例中没有包含类型，但在生产代码中大量使用类型可以捕获棘手的错误。
* 难以追踪任务被调度到哪里？Dask Actor 无法移动，因此使用 actor 将所有调用保持在同一台机器上以便调试。
* 当问题出现时，无论是否并行，在本地单线程模式下调试你的代码，这样可以更容易理解发生了什么。

有了这些技巧，你（通常）能够让自己处于一个足够熟悉的环境中，使用传统的调试工具，但有些类型的错误稍微复杂一些。

## Native Errors

原生错误和核心转储可能具有挑战性，原因与容器错误相同。由于这些类型的错误通常导致容器退出，访问调试信息可能变得困难。根据你的部署情况，可能有一个集中式日志聚合器来收集来自所有容器的日志，尽管有时这些聚合器可能会遗漏日志的最后几部分（而这正是你最关心的）。对此的一个"快速"解决方案是在启动脚本中添加一个"sleep"（在失败时），这样你就可以连接到容器（例如 `[dasklaunchcommand] || sleep 100000`）并使用原生调试工具。


 
然而，访问容器的内部结构往往说起来容易做起来难。在许多生产环境中，出于安全考虑，你可能无法获得远程访问权限（例如 Kubernetes 上的 `kubectly exec`）。如果是这种情况，你可以（有时）在容器规范中添加一个关闭脚本，将核心文件复制到容器关闭后仍然持久存在的位置（例如 `s3`、`HDFS` 或 `NFS`）。你的集群管理员也可能有推荐的调试工具（如果没有，也许可以帮助你为你的组织创建一条推荐路径）。

## 关于处理不良记录的官方建议的一些说明

Dask 的[官方调试指南](https://docs.dask.org/en/stable/how-to/debug.html#remove-failed-futures-manually)建议手动移除失败的 future。当加载的数据可以以小于整个分区的块进行处理时，返回包含成功和失败数据的元组会更好，因为移除整个分区不利于确定根本原因。

### 示例 C-1. AU：添加示例标题

```
# Handling some potentially bad data, this assume line-by-line 
raw_chunks = bag.read_text(url ...
```


 
 ```python
batched_kafka_stream = Stream.from_kafka_batched(
    topic="quickstart-events",
    dask=True, # StreamZ will call scatter internally for us
    max_batch_size = 2, # We want this to run quickly so small batches.
    consumer_params={
        'bootstrap.servers': 'localhost:9092',
        'auto.offset.reset': 'earliest Welch', #Start from the start
        'group.id': 'my_special_streaming_app12'}, # Consumer group id, Kafka will only deliver messages once* per consumer group.
         poll_interval=0.01) #Note some sources take a string and some take a float :/
```

在这两个示例中，`StreamZ` 将从最新的消息开始读取。如果你想让 `StreamZ` 回到存储消息的起始位置，你需要添加 ``。

## 警告

`StreamZ` 在单个 head 进程上进行独占式读取，这可能是你在扩展时遇到瓶颈的一个常见位置。

与本书其余部分一样，我们假设你使用的是现有的数据源——如果不是这样，我们鼓励你查看 Apache Kafka 或 Apache Pulsar 的文档（以及 Kafka 适配器），以及 Confluent 的云服务。

漏斗

没有 wordcount 的流式处理章节是不完整的，但需要注意的是，我们在示例 D-4 中的流式 wordcount——除了数据加载的限制外——无法以分布式方式执行聚合。

### 示例 D-4. 流式 wordcount 示例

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

在前面的示例中，你可以看到 `StreamZ` 目前的一些局限性，以及一些熟悉的概念（如 `map`）。如果你想了解更多，请参考 [StreamZ API 文档](https://streamz.readthedocs.io/en/latest/api.html)；不过请注意，根据我们的经验，某些组件在非本地流上会随机无法工作。

## Dask 流式处理上的 GPU 管道

如果你在使用 GPU，[cuStreamz 项目](https://anaconda.org/rapidsai/custreamz)简化了 `cuDF` 与 `Streamz` 的集成。`cuStreamz` 使用了许多自定义组件来提升性能，例如将数据从 Kafka 直接加载到 GPU，而不必先落入 Dask DataFrame 再进行转换。`cuStreamz` 还实现了自定义版本的检查点机制，比默认的 `StreamZ` 项目更加灵活。该项目背后的开发人员——主要是受雇于希望向你销售更多 GPU 的公司——[声称最高可达 11 倍的速度提升](https://medium.com/rapids-ai/detecting-malicious-iot-network-traffic-using-rapids-forest-inference-library-and-custreamz-7d953f215588)。

## 局限性、挑战和变通方法

大多数流式处理系统都有某种形式的状态检查点机制，允许流式应用程序在"主"控制程序失败时从最后一个检查点重新启动。`StreamZ` 的检查点技术仅限于不丢失任何未处理的记录，但累积的状态可能会丢失。如果你正在逐步构建状态，你需要自己构建状态检查点/恢复机制。这一点尤为重要，因为在足够长的时间窗口内遇到单点故障的概率约为 100%，而流式应用程序通常设计为无限期运行。

这种无限期运行时间带来了许多其他挑战。小的内存泄漏可能随时间累积，但你可以通过让工作进程定期重启来缓解。

执行聚合的流式程序经常会遇到"延迟到达数据"的问题。这意味着，虽然你可以按自己的意愿定义窗口，但可能有一些*本应*属于该窗口的记录，却未能及时到达处理。`StreamZ` 没有内置的延迟到达数据解决方案。你的选择是在进程内部手动跟踪状态（并将其持久化到某处）、忽略延迟到达的数据，或者使用支持延迟到达数据的其他流式处理系统（包括 kSQL、Spark 或 Flink）。

在某些流式应用程序中，消息被"恰好一次"处理是很重要的（例如银行账户示例）。由于失败时会重新计算，Dask 通常不太适合这种情况。这同样适用于 Dask 上的 `StreamZ`，其唯一选择是"至少一次"执行。你可以通过维护进程外的状态（如数据库）来记录已处理的消息，并避免重复消息，来解决这个问题。

## 结论

在我们看来，`StreamZ` 与 Dask 的结合在支持 Dask 内部流式数据处理方面有了一个有趣的开端。其目前的局限性使其最适合于少量流式数据传入的场景。话虽如此——在许多情况下，流式数据的数量远小于面向批处理的数据，能够在一个系统中同时处理两者可以避免代码或逻辑的重复。如果 `StreamZ` 不能满足你的需求，还有许多其他 Python 流式处理系统可供选择。你可能想要了解的 Python 流式处理系统包括 Ray streaming、Faust 或 PySpark。根据我们的经验，Apache Beam 的 Python API 比 `StreamZ` 有更大的成长空间。

^(1) 尽管通常会有一些（希望很小的）延迟

^(2) 虽然这两者都是"交互式的"，但有人访问你的网站下订单与数据科学家试图想出一个新的广告活动，期望是非常不同的。

^(3) Spark Streaming 也是如此，但 Dask 的流式处理比 Spark 的流式处理集成度更低。

## 关于作者

`Holden Karau` 是一位酷儿跨性别加拿大人，Apache Spark 提交者，Apache 软件基金会成员，活跃的开源贡献者。作为一名软件工程师，她曾在 Apple、Google、IBM、Alpine、Databricks、Foursquare 和 Amazon 从事各种分布式计算、搜索和分类问题。她毕业于滑铁卢大学，获得计算机科学数学学士学位。在软件之外，她喜欢玩火、焊接、骑滑板车、吃肉汁奶酪薯条和跳舞。

`Mika Kimmins` 是一位数据工程师、分布式系统研究员和机器学习顾问。她曾在 Apple 担任 Siri 数据工程师，以及在学术和非营利工程职位上从事各种 NLP、语言建模、强化学习和大规模机器学习管道工作。她拥有哈佛大学工程科学硕士学位和工商管理硕士学位，以及多伦多大学计算机科学和数学学士学位。作为一位韩裔加拿大裔美国跨性别女性，Mika 积极参与基于数据的酷儿医疗保健倡导，为计算机科学本科生提供建议，并努力保持她的志愿 EMT 课程最新。她的爱好包括花样滑冰、空中艺术和缝纫。

## 出版说明

*Scaling Python with Dask* 封面上的动物是眼镜凯门鳄（*Caiman crocodilus*），也称为白凯门鳄或普通凯门鳄。


 
尽管其物种名称为`crocodilus`，但这种中小型鳄类与形态相似的**短吻鳄**（属于`Alligatoridae`科）的亲缘关系比**鳄鱼**（`Crocodylidae`科）更近，而且经常被误认为是前者。它的俗名源于两眼之间突出的骨质脊，这让人联想到一副眼镜的鼻梁。

眼镜凯门鳄是全球分布最广的凯门鳄，也是新大陆分布最广的鳄类，其原生范围遍及中美洲和南美洲的大部分地区。种群还被引入美国、波多黎各和古巴。虽然眼镜凯门鳄不耐寒，但除此之外适应性很强，生活在多种栖息地中，包括森林、内陆湿地和河流。

气候和温度在凯门鳄的筑巢习性中扮演着尤为重要的角色。卵通常只在夏季产下，凯门鳄利用植被来孵化巢穴：随着植被腐烂，会产生热量，从而保持卵的温度。巢穴温度最终决定了发育中凯门鳄的性别（约`90°F`或更高温度会产生雌性后代）。

20 世纪 80 年代，由于商业捕猎导致种群数量下降，眼镜凯门鳄被世界自然保护联盟（IUCN）列为受威胁物种。目前许多国家已实施该物种的保护计划，由于其全球种群数量众多且分布范围广，该物种现被列为无危。O'Reilly 封面上的许多动物都处于濒危状态；它们对世界都很重要。

封面插图由 Karen Montgomery 绘制，基于 Georges Cuvier 的古董线雕。封面字体为 Gilroy Semibold 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。
