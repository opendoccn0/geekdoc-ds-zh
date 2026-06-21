
![](img/cover.png)

# Python Polars：权威指南

作者：Jeroen Janssens 与 Thijs Nieuwdorp

版权所有 © 2025 Jeroen Janssens 与 Thijs Nieuwdorp。保留所有权利。

印刷于美国。

由 O’Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly 图书可用于教育、商业或销售推广用途。大多数图书也提供在线版本（[`oreilly.com`](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 `corporate@oreilly.com`。

*   组稿编辑：Aaron Black
*   开发编辑：Sarah Grey
*   制作编辑：Jonathon Owen
*   内页设计师：David Futato
*   封面设计师：Karen Montgomery
*   插画师：Kate Dullea
*   2024 年 11 月：第一版

## 早期发布版本修订历史

*   2023-11-21：首次发布
*   2024-01-30：第二次发布
*   2024-03-29：第三次发布
*   2024-05-23：第四次发布
*   2024-07-15：第五次发布
*   2024-08-01：第六次发布
*   2024-09-25：第七次发布
*   2024-12-03：第八次发布

发布详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098156084`](http://oreilly.com/catalog/errata.csp?isbn=9781098156084)。

O’Reilly 标志是 O’Reilly Media, Inc. 的注册商标。*Python Polars：权威指南*、封面图片及相关商业外观是 O’Reilly Media, Inc. 的商标。

本书所表达的观点均为作者个人观点，不代表出版商的观点。虽然出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的任何损害。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-15608-4

[LSI]

## 前言

事情从未预料到会如此严肃。

2019 年 12 月，我成为了一名父亲，随后封锁令接踵而至。这让我感到茫然；既要照顾新生儿，又要努力保持“自我”的感觉。在初为人父的睡眠不足中，我突发奇想决定开始一个新项目。说实话，这最初不过是个爱好。

在工作中，我需要用 Rust 编程连接两个 CSV 文件，这感觉比应有的麻烦要多得多。我在想，除了设置 SQLite，是否有更简单的方法来完成这件事。于是，就像软件开发中常做的那样，我决定尝试创建自己的连接算法。

那时，我对 Rust 还很陌生，对性能优化也知之甚少。所以，作为我第一个连接算法的自豪作者，我发现我的实现比 pandas 慢得多。这个不尽如人意的结果，埋下了后来成为 Polars 的种子。

这引导我走上了一条研究数据库引擎、学习 Rust 以及在接下来的一年半里不断试错的道路。随着我对数据库、算法、性能、内存、unsafe 代码等了解的深入，我的目标发生了转变。从只想做一个比 pandas 更快的连接，到为 Rust 构建一个 DataFrame 库，最终，构建一个能与 Python 领域最先进技术相媲美的高性能查询引擎。

我从 pandas 的优缺点、SQL 和 PySpark 的声明式方法、函数式编程原则以及 Rust 类型系统的严谨性中汲取灵感。起初，我甚至想过直接基于 pandas API 来建模。但我很快意识到，这样限制自己会损害我的创造力，并且只会导致一个效率较低的工具。当我决定放弃这个约束，将惰性（lazy）和急切（eager） API 合并为一个基于表达式的 API 时，这个项目开始塑造成人们如今可能认出的 Polars 形态。

2021 年 3 月 15 日，我将其作为研究项目发布在 PyPI 上。我得以将这个个人项目发展成一个名为 Polars 的成熟 DataFrame 处理包。最终，Polars 的成功使我获得了资金支持，并创立了自己的公司 Polars Inc。

如今，Polars 已成为一家独立的公司——这让我感到自豪——它也是我持续不断的能量源泉。终于，我的许多想法可以得以实现（并非全部，但嘿，我很有抱负）。通过 Polars，我的希望是创建一个通用的 DataFrame API，无论你处理的是小数据还是大数据，都能在同一个技术栈上工作。

与 Polars Inc. 的一个专注团队以及一个不断壮大的、热情的贡献者社区一起，我们正在攻克许多有趣的技术挑战。每个规模都有其独特的挑战，为这些棘手的问题找到解决方案，让数百万用户获得更好的体验，这非常有成就感。其中一个挑战涉及准确处理时区。这听起来可能微不足道，但处理时区转换并确保跨不同系统的一致性是出了名的困难。我们目前面临的一个重大技术挑战是将 DataFrame API 转换为完整的流式模型。这一转变需要重新思考操作——例如计算平均值或访问最后一行——在流式上下文中如何工作，而不是在内存批处理中。我相信我们能够应对这些挑战。

随着时间的推移，Polars 的发展超出了我最初的预期。看到它被用于令人惊讶的场景，例如涉及 1500 次连接的有限元模拟，这非常有成就感。用户还将 Polars 用于元编程任务，生成手工编写不切实际的复杂查询 DAG。

展望未来，Polars 的前景令人兴奋。我们专注于扩展其流式处理能力，让你能在自己的笔记本电脑上处理海量数据集。我们还在努力创建一个分布式云环境，以在海量数据集上进行快速分布式计算。另一个关键目标是支持扩展类型，为例如地理空间数据类型铺平道路。这些发展旨在使 Polars 成为数据处理的首选工具——从适合内存的小型数据集到需要分布式计算的海量数据集。除此之外，我们还将继续通过改进用户体验进行投资，例如提供错误消息，提前告知查询最终会失败。

我非常高兴你手中拿着 Jeroen Janssens 和 Thijs Nieuwdorp 所著的《Python Polars：权威指南》。我与 Jeroen 和 Thijs 在 Xomnia 共事时就非常熟悉，我们一起参加过许多培训、公司旅行、聚会、交流想法——各种活动。当 Jeroen 最初建议我写一本书时，我不得不感谢他——我的精力都投入到了 Polars 中——但我全力支持他。后来，在一次去约旦的公司旅行中，他和 Thijs 都坚持让我兑现承诺，结果我在巴士上花了好几个小时解释——有时甚至为我的 Polars 设计选择辩护。

Jeroen 和 Thijs 做得非常出色——不仅教你 Polars 的方方面面，还帮助你“忘掉”来自 pandas 等其他工具的习惯。他们真正展现了表达式的力量，这是有效使用 Polars 的关键，引导你走向更声明式、函数式的数据处理方法。当你阅读本书时，我相信你会对 Polars 有深入的理解，并发现处理数据的新方法。

享受阅读，跟随示例操作，将你的数据分析技能提升到新的水平。

Ritchie Vink，Polars 创始人

阿姆斯特丹，2024 年 11 月

## 前言



### 本书适合谁阅读

TODO

### 本书使用的约定

本书使用了以下排版约定：

*斜体*

表示新术语、URL、目录名和文件名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**`等宽粗体`**

表示用户应按原样输入的命令或其他文本。

*`等宽斜体`*

表示应替换为用户提供的值或由上下文确定的值的文本。

此元素表示提示或建议。

此元素表示一般性说明。

此元素表示警告或注意事项。

### O'Reilly 在线学习

40 多年来，[*O'Reilly Media*](https://oreilly.com) 一直提供技术和业务培训、知识和见解，帮助企业取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O'Reilly 的在线学习平台为您提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频资源。欲了解更多信息，请访问 [*https://oreilly.com*](https://oreilly.com)。

### 如何联系我们

请将有关本书的意见和问题发送给出版商：

*   O'Reilly Media, Inc.

*   1005 Gravenstein Highway North

*   Sebastopol, CA 95472

*   800-889-8969（美国或加拿大）

*   707-827-7019（国际或本地）

*   707-829-0104（传真）

*   *support@oreilly.com*

*   [*https://oreilly.com/about/contact.xhtml*](https://oreilly.com/about/contact.xhtml)

我们为本书设有一个网页，其中列出了勘误、示例和任何其他信息。您可以通过 [*https://oreil.ly/python-polars*](https://oreil.ly/python-polars) 访问此页面。

有关我们书籍和课程的新闻和信息，请访问 [*https://oreilly.com*](https://oreilly.com)。

在 LinkedIn 上找到我们：[*https://linkedin.com/company/oreilly-media*](https://linkedin.com/company/oreilly-media)

在 YouTube 上观看我们：[*https://youtube.com/oreillymedia*](https://youtube.com/oreillymedia)

### 致谢

撰写 *Python Polars: The Definitive Guide* 是一段不可思议的旅程，没有许多人的支持和鼓励，这是不可能完成的。

衷心感谢 Polars 的创建者 Ritchie Vink，感谢他的支持，以及在撰写本书期间通过多次交流与我们分享他的愿景。他在 Polars 上的创新工作一直是灵感的源泉，他愿意就设计选择进行深入讨论，极大地加深了我们的理解。

我们非常感谢 O'Reilly 的编辑 Sarah Grey，她的指导和反馈非常宝贵。您对细节的细致关注、富有洞察力的建议以及友好的督促，极大地提高了本书的质量。

特别感谢我们的技术审阅者——Polars 团队的 Stijn de Gooijer、David Langerveld、Bram Timmers、James Males 和 Christine Stinger——感谢他们详尽的分析和建设性的反馈。他们的专业知识帮助我们完善了工作并确保了其准确性。

感谢我们在 Xomnia 的同事和朋友，感谢你们营造了一个学习和协作的环境。这里是 Ritchie 开始开发 Polars 的地方，是 Jeroen、Thijs 和 Ritchie 相遇的地方，也是本书创意诞生的地方。

我们还要感谢充满活力的 Polars 社区。你们的热情、贡献和反馈不仅推动了 Polars 的发展，也激励并帮助我们更深入地探索其功能。

个人而言，我们要感谢家人和朋友在整个写作过程中坚定不移的支持和理解。Esther、Florien、Olivier……感谢 Paula，她的爱是每一页背后无声的力量。感谢您无数杯温暖我心灵的茶，以及耐心倾听我关于 Polars 无休止的抱怨和狂热。您坚定不移的支持将深夜变成了珍贵的时刻。

最后，感谢您，本书的读者。感谢您对 Polars 的兴趣。本书因您而存在，也为您而存在。我们希望本指南能提升您的数据处理技能，并为您的工作开辟新的可能性。

## 第一部分. 入门

### 第 1 章. Polars 简介

2022 年，我们发现自己正处于一个充满挑战的客户项目中。他们的数据管道正逐渐失控。代码库是 Python 和 R 的混合体，其中 Python 部分严重依赖 Pandas 包进行数据处理。随着时间的推移，出现了三个主要问题：代码变得越来越难以维护，性能下降到爬行速度，内存消耗飙升至超过 500 GB。这些问题正在扼杀生产力并挑战基础设施的极限。

当时，Polars 还相对不为人知，但我们已经尝试过它并看到了一些有希望的结果。说服团队其他成员将 pandas 和 R 代码迁移到 Polars 并不容易，但一旦完成切换，效果立竿见影。新的数据管道快得多，内存占用量缩减到仅 40 GB——只是原来的一小部分。

得益于这次成功，我们完全相信 Polars 的强大。这就是我们撰写本书 *Python Polars: The Definitive Guide* 的原因，与您分享我们所学到的，并帮助您在数据工作流中释放同样的潜力。

在本章中，您将学习：

*   Polars 的主要特性

*   为什么 Polars 既快速又受欢迎

*   Polars 与其他数据处理包的比较

*   为什么应该使用 Polars

*   本书的组织结构

*   为什么我们专注于 Python Polars

此外，我们将通过一个用例来展示 Polars 的功能，演示 Polars 如何转换、分析和可视化与纽约市自行车出行相关的数据。

#### 什么是 Polars？

Polars 是一个高性能数据处理包，旨在高效处理大规模数据集。它最初是 Ritchie Vink 为了学习 Rust 和更好地理解数据处理而开发的一个副项目，如今已发展成为一个受欢迎的包。数据科学家、数据工程师和软件开发人员使用它来执行数据分析、创建数据可视化以及构建用于生产环境的数据密集型应用程序。

##### 特性

以下是 Polars 的一些关键特性：

快速高效

Polars 用 Rust 编写，并利用了数十年的数据库研究，专为速度和性能而设计。得益于并行处理和内存优化技术，它处理大型数据集的速度明显快于其他数据处理包，对于常见操作，通常快 10 到 100 倍。

DataFrame 结构

Polars 使用 DataFrame 作为其核心数据结构。*DataFrame* 是由行和列组成的二维数据结构，类似于电子表格或数据库表。Polars DataFrame 是不可变的，这促进了函数式风格的操作并确保了线程安全。

表达式 API

Polars 为数据处理任务提供了直观简洁的语法，使其易于学习、使用和维护。

##### 关键概念

您将在本书中熟悉的关键概念包括：

惰性求值

Polars 采用“惰性”求值，其中计算被构建到优化的执行计划中，并且仅在需要时才执行。这种方法最大限度地减少了不必要的工作，并可以带来显著的性能提升。

表达式



Polars 使用表达式来定义对 DataFrame 的操作。这些表达式是可组合的，允许用户创建复杂的数据管道，而无需中间结果。

#### 查询优化

该包会根据表达式和数据特性，自动优化执行计划，以实现高效的资源利用。

##### 优势

以下是 Polars 主要优势的快速概览：

##### 性能

得益于其高效的算法、并行执行引擎以及对单指令多数据（SIMD）向量化的利用，Polars 旨在充分利用现代硬件。它还可以选择利用 NVIDIA GPU 来进一步提升性能（我们在附录中对 GPU 带来的差异进行了基准测试）。

###### 内存效率

Polars 执行操作所需的内存比其他数据处理包更少。

###### 互操作性

Polars 构建于 Apache Arrow 之上，这是一种用于扁平和分层数据的标准化列式内存格式，因此它与其他数据处理工具和包具有出色的互操作性。它可以直接在 Rust 中使用，并提供了 Python、R、SQL、JavaScript 和 Julia 的语言绑定。稍后我们将解释为什么本书特别关注 Python。

###### 流处理能力

Polars 可以分块处理数据，从而允许对无法完全放入内存的数据集进行核外计算。

总而言之，Polars 是一个强大的数据分析任务包，特别适用于性能和效率至关重要的大规模操作。

#### 为什么你应该使用 Polars

“为速度而来，为 API 而留。”是 Polars 社区内的一句流行语。它很好地概括了选择 Polars 的两个主要原因：性能和易用性。让我们深入探讨这两个原因。之后，我们还将讨论 Polars 的流行度。

##### 性能

首先，你应该使用 Polars 是因为它出色的性能。图 1-1 展示了多个数据处理包运行各种查询所需的时间（以秒为单位）。这些查询来自一套标准化的基准测试，并包括从磁盘读取数据的时间。

![ppdg 0101](img/ppdg_0101.png)

###### 图 1-1. Polars 速度极快

Polars 始终优于其他包：Apache Spark、Pandas、Dask、DuckDB 和 Vaex。

##### 易用性

虽然性能可能是最初的吸引力，但许多用户发现他们留下来是因为 Polars 设计精良的 API。Polars API 的特点是：

###### 一致性

操作在不同数据类型和结构之间表现可预测，并且基于你已经熟悉的数据处理语法。

###### 表达力

Polars 提供了自己的表达式系统，允许你以简洁可读的方式创建复杂的数据转换。

###### 函数式方法

API 鼓励函数式编程风格，这与数据处理非常契合，并使你的代码易于阅读、编写和维护。

###### 即时执行和惰性执行 API

你可以根据需要，在用于快速、临时结果的即时执行和用于优化性能的惰性求值之间进行选择和轻松切换。你将在本章末尾的案例研究中预览这两种 API。

性能和易用性的结合使得 Polars 以快速的步伐获得普及，我们接下来将讨论这一点。

##### 流行度

你绝不应该仅仅因为某个软件流行就选择它。这可能会让你错过可能更适合你需求的选项，因为流行并不总是意味着它是最佳选择。另一方面，选择一个不知名或维护不善的软件可能会导致诸如社区支持有限、安全风险和缺乏更新等问题，从长远来看使其成为一个不太可靠的选择。

幸运的是，Polars 得到了非常积极的维护（在 GitHub 上几乎每周都有新版本发布^(1)），并且其社区正在迅速增长（其 Discord 服务器^(2) 目前拥有超过 4500 名成员）。根据我们自己的经验，可以说 bug 得到了快速修复，问题也得到了友善而迅速的解答。

对于开源项目的流行度，没有完美的衡量标准。然而，GitHub 星标数是衡量项目知名度和社区兴趣的一个良好指标。它反映了有多少人认为它值得注意或潜在有用。图 1-2 展示了各种 Python 数据处理包的 GitHub 星标数。

![ppdg 0102](img/ppdg_0102.png)

###### 图 1-2. 各种 Python 数据处理包的流行度，以 GitHub 星标数表示

Pandas 和 Apache Spark 这两个已经存在超过 10 年的项目拥有最高的 GitHub 星标数。Polars 作为最年轻的项目之一，位列第三。如果这三个项目保持当前的发展轨迹，那么 Polars 有望在未来几年内超越 Pandas 和 Apache Spark。简而言之，Polars 将长期存在，值得投入时间学习。

##### 可持续性

由于 Polars 的设计方式，它能够高效地计算查询。根据 [Felix Nahrstedt 等人 (2024) 的研究](https://dl.acm.org/doi/abs/10.1145/3661167.3661203)，在 TPC-H 基准测试中，Polars 消耗的能量仅为 Pandas 所需能量的 63%，并且在合成数据上使用的能量比 Pandas 少八倍。在需要处理的数据越来越多的时代，可持续地进行处理变得越来越重要。Polars 为低碳足迹的数据处理树立了榜样。

#### Polars 与其他数据处理包的比较

Polars 当然不是唯一的数据处理包。在本节中，我们概述了 Polars 与其他流行的 Python 数据处理包的比较。我们强调了每个包的优缺点，帮助你理解 Polars 在数据处理工具领域中的定位。

##### Pandas

Pandas 是 Python 中使用最广泛的数据处理包。它提供了 DataFrame 和 Series 等数据结构，以及用于数据分析、清洗和转换的丰富函数集。

与 Pandas 相比，Polars 提供了显著更好的性能，尤其是在处理大型数据集时。Polars 构建于 Rust 之上，并使用 Apache Arrow 进行内存管理，使其处理数据的速度比 Pandas 快得多。虽然 Pandas 默认使用即时执行，但 Polars 提供了即时执行和惰性执行两种选项，从而实现了查询优化。然而，Pandas 仍然拥有更大的生态系统和与其他数据科学包更好的集成。

##### Dask

Dask 是一个用于 Python 并行计算的灵活包。它扩展了 NumPy、Pandas 和 Scikit-learn 的功能，使其能够应用于分布式计算系统。Dask 对于处理无法完全放入内存的大型数据集特别有用。

与 Dask 类似，Polars 支持并行处理，并且可以处理大型数据集。然而，Polars 专为单机使用而设计，而 Dask 则专注于分布式计算。对于可以放入内存的操作，Polars 通常提供更好的性能，而 Dask 则擅长在多台机器上处理真正海量的数据集。

##### DuckDB

DuckDB 是一个进程内 SQL OLAP 数据库管理系统。它旨在为结构化数据的分析查询提供快速高效的性能。DuckDB 可以直接嵌入到应用程序中，并支持 SQL 查询。

Polars 和 DuckDB 都针对分析工作负载进行了优化，并提供了出色的性能。Polars 提供了更 Pythonic 的 API，而 DuckDB 使用 SQL 进行查询。

##### PySpark

PySpark 是 Apache Spark 的 Python API，Apache Spark 是一个专为大数据处理设计的分布式计算系统。它提供了广泛的功能，包括 SQL 查询、机器学习和图处理。PySpark 对于在计算机集群上处理非常大的数据集特别有用。




虽然 PySpark 专为分布式计算而设计，但 Polars 则专注于单机性能。对于能够放入单台机器内存的数据集，Polars 通常能提供更快的性能。然而，对于需要跨多个节点进行分布式处理的真正海量数据集，PySpark 更为合适。Polars 比更复杂的 PySpark 生态系统更容易设置和使用。

##### Vaex

Vaex 是一个高性能的 Python 包，用于惰性核外 DataFrame。它旨在高效处理大于内存的数据集。Vaex 使用内存映射和惰性求值来快速处理大型数据集。

与 Vaex 相比，Polars 提供了更全面的操作集以及与 Python 生态系统更好的集成。虽然这两个包都针对大型数据集进行了优化，但 Polars 通常提供更快的内存中处理速度。当处理的数据集远大于可用 RAM 时，Vaex 可能具有优势。

#### 为什么我们专注于 Python Polars

由于 Polars 是用 Rust 构建的，并且提供了 Python、R、SQL、JavaScript 和 Julia 的语言绑定，你可能会好奇为什么我们专注于它的 Python API。

根据 2024 年 Stack Overflow 开发者调查^(3)，Python 在正在学习编程的受访者中最受欢迎，在专业开发者中排名第四。这并不奇怪，因为 Python 以其简洁性、可读性和多功能性而闻名，并广泛应用于数据科学、机器学习、Web 开发等领域。

这种流行度在 Polars 社区中得到了体现，其中 Python API 是最完整、使用最广泛且更新最频繁的 API。此外，Python 被广泛认为是数据分析和数据处理的首选语言，大多数数据科学家和数据工程师都熟悉它。

#### 本书的组织结构

本书包含 18 章，分为五个部分。每一部分都以简要介绍我们将讨论的内容开始，并以关键要点结束。

##### 第一部分，“入门”

第一部分 *入门* 包含本书的前三章。这些章节旨在向你介绍 Polars，帮助你快速上手，并开始自己使用它。

第 1 章（即本章）讨论了 Polars 是什么，解释了为什么你应该使用它，并通过一个案例展示其功能。第 2 章涵盖了开始使用 Polars 所需的一切，包括如何安装 Polars 以及如何获取本书中使用的代码和数据。如果你有任何使用 Pandas 的经验，那么第 3 章将通过解释和展示两者之间的差异，帮助你过渡到 Polars。

##### 第二部分，“形态”

第二部分 *形态* 的名称有两层含义，因为它既涉及数据结构和数据类型的 *形态*，也涉及从某个来源 *形成* DataFrame。换句话说，你将学习如何读写数据，以及这些数据在 Polars 中是如何存储和处理的。

第 4 章概述了 Polars 支持的数据结构和数据类型，以及如何处理缺失数据。第 5 章解释了用于快速获取结果的即时 API 和用于优化性能的惰性 API 之间的区别。第 6 章展示了如何从各种文件格式（如 CSV、Parquet 和 Arrow）读写数据。

##### 第三部分，“表达”

表达式在 Polars 中扮演着核心角色，因此第三部分 *表达* 放在本书中间是恰如其分的。

第 7 章从表达式的使用示例开始，提供了表达式的正式定义，并解释了如何创建它们。第 8 章列举了许多继续表达式的方法，包括数学运算、处理缺失值、应用平滑处理和汇总。第 9 章展示了如何使用算术和布尔逻辑等组合多个表达式。

##### 第四部分，“转换”

一旦你理解了表达式，就可以将它们整合到函数和方法中来转换数据，这正是第四部分 *转换* 的核心内容。

第 10 章解释了如何选择和创建列，以及如何使用列名和选择器。第 11 章展示了过滤和排序行的不同方法。第 12 章涵盖了如何处理文本、时间和嵌套数据类型。第 13 章深入探讨了数据的分组、聚合和汇总。第 14 章解释了如何使用连接和拼接来组合不同的 DataFrame。第 15 章展示了如何通过（逆）透视、堆叠和扩展来重塑数据。

##### 第五部分，“进阶”

本书的最后一部分 *进阶* 包含了各种更高级的主题。

第 16 章解释了如何使用多种可视化包（包括 Altair、hvplot 和 Plotnine）来可视化数据。第 17 章展示了如何使用自定义 Python 函数和你自己的 Rust 插件来扩展 Polars。第 18 章深入探讨了 Polars 的内部机制，解释了它的构建方式、底层工作原理以及为何如此之快。

本书以一个附录结束，介绍了如何利用 GPU 的强大功能来加速 Polars，为最大化性能提供了见解。

#### 一个 ETL 案例

既然你已经了解了 Polars 的起源及其将如何使你受益，现在是时候看看它的实际应用了。我们准备了一个抽取-转换-加载（ETL）案例，我们将通过转换、分析和可视化与纽约市自行车出行相关的数据来展示 Polars 的功能。

严格来说，ETL 涉及抽取、转换和加载数据，但我们额外添加了两个数据可视化的“彩蛋”。

这个案例的概要如下。首先，我们导入所需的包。其次，我们下载原始数据。第三，我们清理这些原始数据并添加新列以丰富它。最后，我们将数据写入 Parquet 文件，以便在后续章节中重用。

#### 不必担心语法

这个案例的目的是让你初步了解 Polars 的样子。会有很多你还不熟悉的新语法和概念。不必担心；本书后续内容会解释一切。你不必自己运行这些代码片段。只需阅读并享受这个过程即可。

让我们开始吧。

##### 抽取

这个 ETL 案例的第一步是 *抽取* 数据。我们将使用两个不同的数据源：一个是关于自行车出行本身的，另一个是关于纽约市社区和行政区的。然而，我们首先需要导入将用于此案例的包。

###### 导入包

显然，我们需要 Polars 本身。对于本案例中的地理操作，我们制作了一个自定义插件，你可以将其作为 `polars_geo` 导入。我们将在第 17 章中解释如何编译和安装此插件。我们还需要 Plotnine 包，我们将用它来创建几个数据可视化。




我们将从编译 `polars-geo` 插件开始。请注意，这可能需要一些时间。

```
! cd plugins/polars_geo && maturin develop --release
```

```
###### 重置内核以使新插件可用
from IPython.display import display, Javascript

display(Javascript("Jupyter.notebook.kernel.restart()"))
```

现在插件已编译并安装完毕，我们准备好导入所需的包：

```
import polars as pl  
import polars_geo
from plotnine import * 
```

![1](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO1-1)

通常，我们会将 Polars 导入为别名 `pl`。

![2](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO1-2)

在 Python 脚本中，不建议将包的所有函数都导入到全局命名空间中。然而，在临时笔记本和本示例中，这样做是可以的，因为它允许我们直接使用绘图包中的函数，而无需输入包名，这方便得多。

让我们继续下一步，即下载并提取自行车出行数据。

###### 下载并提取 Citi Bike 出行数据

我们将使用的数据来自纽约市的公共自行车租赁系统 Citi Bike。该系统提供自行车供您短途租用，时长可达 30 或 45 分钟，具体取决于您是否为会员。数据可从其网站免费获取^(4)。

以下命令下载 ZIP 文件，解压 CSV 文件，并删除 ZIP 文件（因为它不再需要）。

```
! curl -sO https://s3.amazonaws.com/tripdata/202403-citibike-tripdata.csv.zip
! unzip -o 202403-citibike-tripdata.csv.zip "*.csv" -x "*/*" -d data/citibike/
! rm -f 202403-citibike-tripdata.csv.zip
```

###### Shell 命令

这些 shell 命令不是 Python 代码。在 Jupyter 中，感叹号 (`!`) 会使这些命令由 shell 执行，而不是由 Python 解释器执行。如果您使用的是 Windows，或者不习惯运行此类命令，可以手动下载并解压数据：

1.  访问 [Citi Bike 网站](https://citibikenyc.com/system-data)

2.  点击链接 “downloadable files of Citi Bike trip data”

3.  下载 ZIP 文件 *202403-citibike-tripdata.csv.zip*

4.  解压 ZIP 文件

5.  将 CSV 文件移动到 *data/citibike* 子目录

让我们继续下一步，即将此 CSV 文件加载到 Polars DataFrame 中。

###### 将 Citi Bike 出行数据读入 Polars DataFrame

在将任何原始数据读入 Polars DataFrame 之前，我们总是喜欢先检查一下。我们将使用 `wc` 统计此 CSV 文件的行数，并使用 `head` 打印前六行：

```
! wc -l data/citibike/202403-citibike-tripdata.csv
! head -n 6 data/citibike/202403-citibike-tripdata.csv
```

```
2663296 data/citibike/202403-citibike-tripdata.csv
"ride_id","rideable_type","started_at","ended_at","start_station_name","start_s…
"62021B31AF42943E","electric_bike","2024-03-13 15:57:41.800","2024-03-13 16:07:…
"EC7BE9D296FFD072","electric_bike","2024-03-16 10:25:46.114","2024-03-16 10:30:…
"EC85C0EEC95157BB","classic_bike","2024-03-20 19:20:49.818","2024-03-20 19:28:0…
"9DDE9AF5606B4E0F","classic_bike","2024-03-13 20:31:12.599","2024-03-13 20:40:3…
"E4446F457328C5FE","electric_bike","2024-03-16 10:50:11.535","2024-03-16 10:53:…
```

看起来我们有超过 260 万行数据，每一行代表一次自行车出行。CSV 文件格式似乎很规范，有标题行，并以逗号作为分隔符。

当我们第一次尝试将此 CSV 文件读入 Polars 时，发现了两个有问题的列。`start_station_id` 和 `end_station_id` 列中存储的值实际上是字符串，但 Polars 假设它们是数字，因为在前几行中它们看起来像数字。手动指定这两列的类型可以解决这个问题。让我们将 CSV 文件读入名为 `trips` 的 DataFrame 并打印行数：

```
trips = pl.read_csv(  
    "data/citibike/202403-citibike-tripdata.csv",
    try_parse_dates=True,
    schema_overrides={
        "start_station_id": pl.String,
        "end_station_id": pl.String,
    },
).sort(  
    "started_at"
)

trips.height
```

```
2663295
```

![1](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO2-1)

您将在第 6 章中学习关于读取数据的内容。

![2](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO2-2)

您将在第 11 章中学习关于排序行的内容。

以下是 DataFrame 的样子。由于它太宽，无法在页面上舒适地显示，我们使用 `print()` 三次来显示所有列：

```
print(trips[:, :4])
print(trips[:, 4:8])
print(trips[:, 8:])
```

```
shape: (2_663_295, 4)
┌──────────────────┬───────────────┬───────────────────┬───────────────────┐
│ ride_id          │ rideable_type │ started_at        │ ended_at          │
│ ---              │ ---           │ ---               │ ---               │
│ str              │ str           │ datetime[μs]      │ datetime[μs]      │
╞══════════════════╪═══════════════╪═══════════════════╪═══════════════════╡
│ 9EC2AD5F3F8C8B57 │ classic_bike  │ 2024-02-29 00:20… │ 2024-03-01 01:20… │
│ C76D82D96516BDC2 │ classic_bike  │ 2024-02-29 07:54… │ 2024-03-01 08:54… │
│ …                │ …             │ …                 │ …                 │
│ D8B20517A4AB7D60 │ classic_bike  │ 2024-03-31 23:56… │ 2024-03-31 23:57… │
│ 6BC5FAFEAC948FB1 │ electric_bike │ 2024-03-31 23:57… │ 2024-03-31 23:59… │
└──────────────────┴───────────────┴───────────────────┴───────────────────┘
shape: (2_663_295, 4)
┌───────────────────┬──────────────────┬───────────────────┬────────────────┐
│ start_station_na… │ start_station_id │ end_station_name  │ end_station_id │
│ ---               │ ---              │ ---               │ ---            │
│ str               │ str              │ str               │ str            │
╞═══════════════════╪══════════════════╪═══════════════════╪════════════════╡
│ 61 St & 39 Ave    │ 6307.07          │ null              │ null           │
│ E 54 St & 1 Ave   │ 6608.09          │ null              │ null           │
│ …                 │ …                │ …                 │ …              │
│ Division St & Bo… │ 5270.08          │ Division St & Bo… │ 5270.08        │
│ Montrose Ave & B… │ 5068.02          │ Humboldt St & Va… │ 4956.02        │
└───────────────────┴──────────────────┴───────────────────┴────────────────┘
shape: (2_663_295, 5)
┌───────────┬────────────┬───────────┬────────────┬───────────────┐
│ start_lat │ start_lng  │ end_lat   │ end_lng    │ member_casual │
│ ---       │ ---        │ ---       │ ---        │ ---           │
│ f64       │ f64        │ f64       │ f64        │ str           │
╞═══════════╪════════════╪═══════════╪════════════╪═══════════════╡
│ 40.7471   │ -73.9028   │ null      │ null       │ member        │
│ 40.756265 │ -73.964179 │ null      │ null       │ member        │
│ …         │ …          │ …         │ …          │ …             │
│ 40.714193 │ -73.996732 │ 40.714193 │ -73.996732 │ member        │
│ 40.707678 │ -73.940297 │ 40.703172 │ -73.940636 │ member        │
└───────────┴────────────┴───────────┴────────────┴───────────────┘
```

不错的开始。DataFrame `trips` 包含多种列，包括时间戳、类别、名称和坐标。这将使我们能够进行大量有趣的数据分析和可视化。

###### 从 GeoJSON 读取社区数据

纽约市地域辽阔，五个行政区（布朗克斯、布鲁克林、曼哈顿、斯塔滕岛和皇后区）分布着许多社区。我们的 `trips` DataFrame 缺少这些信息。如果我们能添加每次出行的起始和结束社区及行政区，我们就能比较各个行政区，或者回答诸如“曼哈顿最繁忙的社区是哪个？”之类的问题。



为了添加这些信息，我们将读取一个包含纽约市所有行政区和社区的 GeoJSON 文件。原始数据位于[GitHub](https://github.com/HodgesWardElliott/custom-nyc-neighborhoods/)，其结构如下^(5)：

```
! python -m json.tool data/citibike/nyc-neighborhoods.geojson
```

```
{
    "type": "FeatureCollection",
    "crs": {
        "type": "name",
        "properties": {
            "name": "urn:ogc:def:crs:OGC:1.3:CRS84"
        }
    },
    "features": [
        {
            "type": "Feature",
            "properties": {
                "neighborhood": "Allerton",
                "boroughCode": "2",
                "borough": "Bronx",
                "X.id": "http://nyc.pediacities.com/Resource/Neighborhood/Aller…
            },
            "geometry": {
                "type": "Polygon",
                "coordinates": [
                    [
                        [
                            -73.84859700000018,
                            40.871670000000115
                        ],
                        [
                            -73.84582253683678,
                            40.870239076236174
                        ],
… 还有 134239 行
```

这个深度嵌套的结构包含了我们需要的所有信息。区域以多边形形式存储，即一系列坐标。我们将这个深度嵌套的结构转换为矩形形式：即一个 DataFrame。

```
neighborhoods = (
    pl.read_json("data/citibike/nyc-neighborhoods.geojson")
    .select("features")
    .explode("features")  
    .unnest("features")
    .unnest("properties")
    .select("neighborhood", "borough", "geometry")
    .unnest("geometry")
    .with_columns(polygon=pl.col("coordinates").list.first())
    .select("neighborhood", "borough", "polygon")
    .filter(pl.col("borough") != "Staten Island")  
    .sort("neighborhood")
)

neighborhoods
```

![1](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO3-1)

你将在第 15 章学习如何重塑嵌套数据结构。

![2](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO3-2)

史坦顿岛没有任何 Citi Bike 站点。

```
shape: (258, 3)
┌─────────────────┬──────────┬─────────────────────────────────────────────────┐
│ neighborhood    │ borough  │ polygon                                         │
│ ---             │ ---      │ ---                                             │
│ str             │ str      │ list[list[f64]]                                 │
╞═════════════════╪══════════╪═════════════════════════════════════════════════╡
│ Allerton        │ Bronx    │ [[-73.848597, 40.87167], [-73.845823, 40.87023… │
│ Alley Pond Park │ Queens   │ [[-73.743333, 40.738883], [-73.743714, 40.7394… │
│ Arverne         │ Queens   │ [[-73.789535, 40.599972], [-73.789541, 40.5999… │
│ Astoria         │ Queens   │ [[-73.901603, 40.76777], [-73.902696, 40.76688… │
│ Bath Beach      │ Brooklyn │ [[-73.99381, 40.60195], [-73.99962, 40.596469]… │
│ …               │ …        │ …                                               │
│ Williamsburg    │ Brooklyn │ [[-73.957572, 40.725097], [-73.952998, 40.7222… │
│ Windsor Terrace │ Brooklyn │ [[-73.980061, 40.660753], [-73.979878, 40.6607… │
│ Woodhaven       │ Queens   │ [[-73.86233, 40.695962], [-73.856544, 40.69707… │
│ Woodlawn        │ Bronx    │ [[-73.859468, 40.900517], [-73.85926, 40.90033… │
│ Woodside        │ Queens   │ [[-73.900866, 40.757674], [-73.90014, 40.75615… │
└─────────────────┴──────────┴─────────────────────────────────────────────────┘
```

我们现在有了一个干净的 DataFrame，包含 258 个社区、它们所在的行政区以及它们的多边形。如果一个社区由多个独立区域（即多个多边形）组成，它将在此 DataFrame 中出现多次。在我们使用这个`neighborhoods` DataFrame 为`trips` DataFrame 添加信息之前，我们首先想对其进行可视化，以便获得一些背景信息。

##### 附加内容：可视化社区与站点

为了可视化纽约市的社区和所有 Citi Bike 站点，我们将使用[Plotnine 包](https://plotnine.org/)。Plotnine 期望 DataFrame 采用长格式——即每个坐标一行——因此我们需要进行一些数据整理：

```
neighborhoods_coords = (
    neighborhoods.with_row_index("id")
    .explode("polygon")
    .with_columns(
        lon=pl.col("polygon").list.first(),
        lat=pl.col("polygon").list.last(),
    )
    .drop("polygon")
)

neighborhoods_coords
```

```
shape: (27_569, 5)
┌─────┬──────────────┬─────────┬────────────┬───────────┐
│ id  │ neighborhood │ borough │ lon        │ lat       │
│ --- │ ---          │ ---     │ ---        │ ---       │
│ u32 │ str          │ str     │ f64        │ f64       │
╞═════╪══════════════╪═════════╪════════════╪═══════════╡
│ 0   │ Allerton     │ Bronx   │ -73.848597 │ 40.87167  │
│ 0   │ Allerton     │ Bronx   │ -73.845823 │ 40.870239 │
│ 0   │ Allerton     │ Bronx   │ -73.854559 │ 40.859954 │
│ 0   │ Allerton     │ Bronx   │ -73.854665 │ 40.859586 │
│ 0   │ Allerton     │ Bronx   │ -73.856389 │ 40.857594 │
│ …   │ …            │ …       │ …          │ …         │
│ 257 │ Woodside     │ Queens  │ -73.910618 │ 40.755476 │
│ 257 │ Woodside     │ Queens  │ -73.90907  │ 40.757565 │
│ 257 │ Woodside     │ Queens  │ -73.907828 │ 40.756999 │
│ 257 │ Woodside     │ Queens  │ -73.90737  │ 40.756988 │
│ 257 │ Woodside     │ Queens  │ -73.900866 │ 40.757674 │
└─────┴──────────────┴─────────┴────────────┴───────────┘
```

为了获取站点的坐标，我们计算每个站点每次自行车行程起始位置的中位数坐标：

```
stations = (
    trips.group_by(station=pl.col("start_station_name"))
    .agg(  
        lon=pl.col("start_lng").median(),
        lat=pl.col("start_lat").median(),
    )
    .sort("station")
    .drop_nulls()
)
stations
```

![1](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO4-1)

你将在第 13 章学习聚合操作。

```
shape: (2_143, 3)
┌──────────────────────────────┬────────────┬───────────┐
│ station                      │ lon        │ lat       │
│ ---                          │ ---        │ ---       │
│ str                          │ f64        │ f64       │
╞══════════════════════════════╪════════════╪═══════════╡
│ 1 Ave & E 110 St             │ -73.938203 │ 40.792327 │
│ 1 Ave & E 16 St              │ -73.981656 │ 40.732219 │
│ 1 Ave & E 18 St              │ -73.980544 │ 40.733876 │
│ 1 Ave & E 30 St              │ -73.975361 │ 40.741457 │
│ 1 Ave & E 38 St              │ -73.971822 │ 40.746202 │
│ …                            │ …          │ …         │
│ Wyckoff Ave & Stanhope St    │ -73.917914 │ 40.703545 │
│ Wyckoff St & 3 Ave           │ -73.982586 │ 40.682755 │
│ Wythe Ave & Metropolitan Ave │ -73.963198 │ 40.716887 │
│ Wythe Ave & N 13 St          │ -73.957099 │ 40.722741 │
│ Yankee Ferry Terminal        │ -74.016756 │ 40.687066 │
└──────────────────────────────┴────────────┴───────────┘
```

以下代码片段包含用于生成图 1-3 的 Plotnine 代码。每个点代表一个自行车站点。四种颜色代表不同的行政区。社区的阴影仅用于在视觉上区分它们；它没有实际意义。



##### 转换

没有完美的数据集，我们的也不例外。这就是为什么这个 ETL 展示的第二步是*转换*数据。我们将从列开始，然后清理行。在此过程中，我们还将添加一些新列。

###### 清理列

下面的代码片段通过以下方式清理了我们的 `trips` DataFrame 的列：

*   它移除了 `ride_id`、`start_station_id` 和 `end_station_id` 列，因为我们不需要它们。

*   它缩短了列名，使其更易于使用。

*   它将 `bike_type` 和 `rider_type` 转换为分类类型，这更好地反映了这些列的数据类型。

*   它添加了一个名为 `duration` 的新列，该列基于自行车行程的开始和结束时间。

```python
trips = trips.select(
    bike_type=pl.col("rideable_type")
    .str.split("_")
    .list.get(0)
    .cast(pl.Categorical),  
    rider_type=pl.col("member_casual").cast(pl.Categorical),
    datetime_start=pl.col("started_at"),
    datetime_end=pl.col("ended_at"),
    station_start=pl.col("start_station_name"),
    station_end=pl.col("end_station_name"),
    lon_start=pl.col("start_lng"),
    lat_start=pl.col("start_lat"),
    lon_end=pl.col("end_lng"),
    lat_end=pl.col("end_lat"),
).with_columns(  
    duration=(pl.col("datetime_end") - pl.col("datetime_start"))
)

trips.columns
```

![1](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO5-1)

你将在第 7 章中学习表达式。

![2](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO5-2)

你将在第 10 章中学习选择和创建列。

```
['bike_type',
 'rider_type',
 'datetime_start',
 'datetime_end',
 'station_start',
 'station_end',
 'lon_start',
 'lat_start',
 'lon_end',
 'lat_end',
 'duration']
```

让我们继续处理 `trips` DataFrame 的行。

###### 清理行

你可能已经注意到一些行缺少值。因为我们反正有大量数据，所以删除这些行并无大碍。如果你的数据很少，那么你可能需要使用不同的策略，例如用平均值或最常见值来填充缺失值。

有一些自行车行程始于二月，终于三月。如果我们移除这些行程，我们的分析和可视化将更加清晰。最后，让我们也移除所有在同一自行车站开始和结束且持续时间少于五分钟的自行车骑行，因为这些实际上不是行程：

```python
from datetime import date

trips = (
    trips.drop_nulls()
    .filter(  
        (pl.col("datetime_start") >= date(2024, 3, 1))
        & (pl.col("datetime_end") < date(2024, 4, 1))
    )
    .filter(
        ~(
            (pl.col("station_start") == pl.col("station_end"))
            & (pl.col("duration").dt.total_seconds() < 5 * 60)
        )
    )
)

trips.height
```

![1](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO6-1)

你将在第 11 章中学习过滤行。

```
2639170
```

完成这些操作后，DataFrame `trips` 仍然有超过 260 万行，这已经足够多了。

###### 添加行程距离

自行车行程的距离会很有趣，因为我们可以将其与持续时间等进行关联。我们无法获得实际的自行车路线，因此我们能做的最好的就是获取起始和结束坐标，然后计算所谓的*Haversine 距离*。^(6)

Haversine 距离可以使用 Polars 提供的方法来计算，但我们希望使用一个名为 `geo` 的现有包。只有一点：这个包是用 Rust 创建的，而不是 Python。因此，我们专门为本书创建了一个自定义插件，将 `geo` 包转换为 Polars 插件。这允许我们像使用 Polars 方法一样计算 Haversine 距离。

方法 `Expr.geo.haversine_distance()` 期望一个坐标，即经度—纬度对：

```python
trips = trips.with_columns(
    distance=pl.concat_list("lon_start", "lat_start").geo.haversine_distance(
        pl.concat_list("lon_end", "lat_end")
    )
    / 1000  
)

trips.select(
    "lon_start",
    "lon_end",
    "lat_start",
    "lat_end",
    "distance",
    "duration",
)
```

![1](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO7-1)

`geo` Haversine 方法的结果以米为单位报告。然后我们除以一千得到公里。你将在第 17 章中了解更多关于我们的自定义插件的信息。

```
shape: (2_639_170, 6)
┌────────────┬────────────┬───────────┬───────────┬──────────┬───────────────┐
│ lon_start  │ lon_end    │ lat_start │ lat_end   │ distance │ duration      │
│ ---        │ ---        │ ---       │ ---       │ ---      │ ---           │
│ f64        │ f64        │ f64       │ f64       │ f64      │ duration[μs]  │
╞════════════╪════════════╪═══════════╪═══════════╪══════════╪═══════════════╡
│ -73.995071 │ -74.007319 │ 40.749614 │ 40.707065 │ 4.842569 │ 27m 36s 805ms │
│ -73.896576 │ -73.927311 │ 40.816459 │ 40.810893 │ 2.659582 │ 9m 25s 264ms  │
│ -73.988559 │ -73.989186 │ 40.746424 │ 40.742869 │ 0.398795 │ 3m 29s 483ms  │
│ -73.995208 │ -74.013219 │ 40.749653 │ 40.705945 │ 5.09153  │ 30m 56s 960ms │
│ -73.957559 │ -73.979881 │ 40.69067  │ 40.668663 │ 3.08728  │ 11m 32s 483ms │
│ …          │ …          │ …         │ …         │ …        │ …             │
│ -73.974552 │ -73.977724 │ 40.729848 │ 40.729387 │ 0.272175 │ 1m 41s 374ms  │
│ -73.971092 │ -73.965269 │ 40.763505 │ 40.763126 │ 0.492269 │ 3m 30s 363ms  │
│ -73.959621 │ -73.955151 │ 40.808625 │ 40.81     │ 0.406138 │ 1m 46s 248ms  │
│ -73.965971 │ -73.962644 │ 40.712996 │ 40.712605 │ 0.283781 │ 1m 43s 906ms  │
│ -73.940297 │ -73.940636 │ 40.707678 │ 40.703172 │ 0.501835 │ 2m 6s 109ms   │
└────────────┴────────────┴───────────┴───────────┴──────────┴───────────────┘
```

请记住，Haversine 距离是“直线距离”，而不是骑行者的实际路线距离。尽管如此，这为我们提供了行程距离的合理近似值。

###### 添加行政区和社区

之前，我们获取了站点的坐标和社区的多边形。为了确定每个站点位于哪个社区，我们需要测试每个坐标是否在每个多边形内。这种方法并不完美。有些站点不匹配；有些匹配多次。这与社区的边界有关。

同样，我们可以为此使用我们的自定义插件，因为它也有一个名为 `Expr.geo.point_in_polygon()` 的方法：



```
stations = (
    stations.with_columns(point=pl.concat_list("lon", "lat"))
    .join(neighborhoods, how="cross")
    .with_columns(
        in_neighborhood=pl.col("point").geo.point_in_polygon(pl.col("polygon"))
    )
    .filter(pl.col("in_neighborhood"))
    .unique("station")
    .select(
        "station",
        "borough",
        "neighborhood",
    )
)

stations
```

```
shape: (2_133, 3)
┌──────────────────────────────┬───────────┬──────────────────┐
│ station                      │ borough   │ neighborhood     │
│ ---                          │ ---       │ ---              │
│ str                          │ str       │ str              │
╞══════════════════════════════╪═══════════╪══════════════════╡
│ 1 Ave & E 110 St             │ Manhattan │ East Harlem      │
│ 1 Ave & E 16 St              │ Manhattan │ Stuyvesant Town  │
│ 1 Ave & E 18 St              │ Manhattan │ Stuyvesant Town  │
│ 1 Ave & E 30 St              │ Manhattan │ Kips Bay         │
│ 1 Ave & E 38 St              │ Manhattan │ Murray Hill      │
│ …                            │ …         │ …                │
│ Wyckoff Ave & Stanhope St    │ Brooklyn  │ Bushwick         │
│ Wyckoff St & 3 Ave           │ Brooklyn  │ Gowanus          │
│ Wythe Ave & Metropolitan Ave │ Brooklyn  │ Williamsburg     │
│ Wythe Ave & N 13 St          │ Brooklyn  │ Williamsburg     │
│ Yankee Ferry Terminal        │ Manhattan │ Governors Island │
└──────────────────────────────┴───────────┴──────────────────┘
```

我们可以通过两次连接`station`列，将此信息添加到`trips`数据框中：一次与`station_start`连接，一次与`station_end`连接：

```
trips = (
    trips.join(
        stations.select(pl.all().name.suffix("_start")), on="station_start"
    )
    .join(stations.select(pl.all().name.suffix("_end")), on="station_end")
    .select(
        "bike_type",
        "rider_type",
        "datetime_start",
        "datetime_end",
        "duration",
        "station_start",
        "station_end",
        "neighborhood_start",
        "neighborhood_end",
        "borough_start",
        "borough_end",
        "lat_start",
        "lon_start",
        "lat_end",
        "lon_end",
        "distance",
    )
)
```

最终数据框如下所示：

```
print(trips[:, :4])
print(trips[:, 4:7])
print(trips[:, 7:11])
print(trips[:, 11:])
```

```
shape: (2_638_971, 4)
┌───────────┬────────────┬─────────────────────────┬─────────────────────────┐
│ bike_type │ rider_type │ datetime_start          │ datetime_end            │
│ ---       │ ---        │ ---                     │ ---                     │
│ cat       │ cat        │ datetime[μs]            │ datetime[μs]            │
╞═══════════╪════════════╪═════════════════════════╪═════════════════════════╡
│ electric  │ member     │ 2024-03-01 00:00:02.490 │ 2024-03-01 00:27:39.295 │
│ electric  │ member     │ 2024-03-01 00:00:04.120 │ 2024-03-01 00:09:29.384 │
│ …         │ …          │ …                       │ …                       │
│ electric  │ member     │ 2024-03-31 23:55:41.173 │ 2024-03-31 23:57:25.079 │
│ electric  │ member     │ 2024-03-31 23:57:16.025 │ 2024-03-31 23:59:22.134 │
└───────────┴────────────┴─────────────────────────┴─────────────────────────┘
shape: (2_638_971, 3)
┌───────────────┬──────────────────────────────┬────────────────────────┐
│ duration      │ station_start                │ station_end            │
│ ---           │ ---                          │ ---                    │
│ duration[μs]  │ str                          │ str                    │
╞═══════════════╪══════════════════════════════╪════════════════════════╡
│ 27m 36s 805ms │ W 30 St & 8 Ave              │ Maiden Ln & Pearl St   │
│ 9m 25s 264ms  │ Longwood Ave & Southern Blvd │ Lincoln Ave & E 138 St │
│ …             │ …                            │ …                      │
│ 1m 43s 906ms  │ S 4 St & Wythe Ave           │ S 3 St & Bedford Ave   │
│ 2m 6s 109ms   │ Montrose Ave & Bushwick Ave  │ Humboldt St & Varet St │
└───────────────┴──────────────────────────────┴────────────────────────┘
shape: (2_638_971, 4)
┌────────────────────┬────────────────────┬───────────────┬─────────────┐
│ neighborhood_start │ neighborhood_end   │ borough_start │ borough_end │
│ ---                │ ---                │ ---           │ ---         │
│ str                │ str                │ str           │ str         │
╞════════════════════╪════════════════════╪═══════════════╪═════════════╡
│ Chelsea            │ Financial District │ Manhattan     │ Manhattan   │
│ Longwood           │ Mott Haven         │ Bronx         │ Bronx       │
│ …                  │ …                  │ …             │ …           │
│ Williamsburg       │ Williamsburg       │ Brooklyn      │ Brooklyn    │
│ Williamsburg       │ Williamsburg       │ Brooklyn      │ Brooklyn    │
└────────────────────┴────────────────────┴───────────────┴─────────────┘
shape: (2_638_971, 5)
┌───────────┬────────────┬───────────┬────────────┬──────────┐
│ lat_start │ lon_start  │ lat_end   │ lon_end    │ distance │
│ ---       │ ---        │ ---       │ ---        │ ---      │
│ f64       │ f64        │ f64       │ f64        │ f64      │
╞═══════════╪════════════╪═══════════╪════════════╪══════════╡
│ 40.749614 │ -73.995071 │ 40.707065 │ -74.007319 │ 4.842569 │
│ 40.816459 │ -73.896576 │ 40.810893 │ -73.927311 │ 2.659582 │
│ …         │ …          │ …         │ …          │ …        │
│ 40.712996 │ -73.965971 │ 40.712605 │ -73.962644 │ 0.283781 │
│ 40.707678 │ -73.940297 │ 40.703172 │ -73.940636 │ 0.501835 │
└───────────┴────────────┴───────────┴────────────┴──────────┘
```

在我们继续进行 ETL 展示的第三步也是最后一步之前，我们想再分享一个数据可视化。

###### 附加内容：可视化每个行政区的每日行程

既然我们有了这些信息，我们就可以分析和可视化各种有趣的事情，例如每个行政区每天的行程数量：

```
trips_per_hour = trips.group_by_dynamic(
    "datetime_start", group_by="borough_start", every="1d"
).agg(num_trips=pl.len())

trips_per_hour
```

```
shape: (124, 3)
┌───────────────┬─────────────────────┬───────────┐
│ borough_start │ datetime_start      │ num_trips │
│ ---           │ ---                 │ ---       │
│ str           │ datetime[μs]        │ u32       │
╞═══════════════╪═════════════════════╪═══════════╡
│ Manhattan     │ 2024-03-01 00:00:00 │ 56434     │
│ Manhattan     │ 2024-03-02 00:00:00 │ 17450     │
│ Manhattan     │ 2024-03-03 00:00:00 │ 69195     │
│ Manhattan     │ 2024-03-04 00:00:00 │ 63734     │
│ Manhattan     │ 2024-03-05 00:00:00 │ 33309     │
│ …             │ …                   │ …         │
│ Queens        │ 2024-03-27 00:00:00 │ 6232      │
│ Queens        │ 2024-03-28 00:00:00 │ 3770      │
│ Queens        │ 2024-03-29 00:00:00 │ 6637      │
│ Queens        │ 2024-03-30 00:00:00 │ 6583      │
│ Queens        │ 2024-03-31 00:00:00 │ 6237      │
└───────────────┴─────────────────────┴───────────┘
```

同样，我们将使用 Plotnine 来创建可视化（参见图 1-4）。



##### 加载

这个 ETL 展示的第三步，也是最后一步，是加载数据。换句话说，我们要将数据写回磁盘。

###### 写入分区

我们不写回 CSV 文件，而是使用 Parquet 文件格式。与 CSV 相比，Parquet 具有几个优势：

*   它包含每列的数据类型，即 *schema*。

*   它使用列式存储而非行式存储，从而实现更快、更优化的读取。

*   数据被组织成带有嵌入式统计信息的块，允许高效跳过不必要的数据。

*   它应用压缩，减少整体存储占用空间。

我们不写入单个 Parquet 文件，而是为每一天写入一个文件。这样，每个文件都足够小，可以托管在 GitHub 上，这对于轻松与您共享数据是必要的。

每个文件名以字符串 `trips` 开头，后跟一个破折号 (`-`) 和日期。

```python
trips_parts = (
    trips.sort("datetime_start")
    .with_columns(date=pl.col("datetime_start").dt.date().cast(pl.String))
    .partition_by(["date"], as_dict=True, include_key=False)
)

for key, df in trips_parts.items():
    df.write_parquet(f"data/citibike/trips-{key[0]}.parquet")
```

##### 验证

让我们使用 `ls` 验证之前的代码片段是否生成了 31 个 Parquet 文件：

```bash
! ls -1 data/citibike/*.parquet
```

```
data/citibike/trips-2024-03-01.parquet
data/citibike/trips-2024-03-02.parquet
data/citibike/trips-2024-03-03.parquet
data/citibike/trips-2024-03-04.parquet
data/citibike/trips-2024-03-05.parquet
… with 26 more lines
```

使用 *通配符匹配*，^(7) 我们可以轻松地将所有 Parquet 文件读取到单个 DataFrame 中：

```python
pl.read_parquet("data/citibike/*.parquet").height
```

```
2638971
```

很好。我们将在 第 16 章 中使用这些数据来创建许多令人兴奋的数据可视化。既然数据已经 *加载*，我们可以结束这个 ETL 展示了。但是，我们还有一个额外的技巧想与您分享，它可以使整个 ETL 展示变得更快。

###### 额外技巧：通过惰性求值变得更快

到目前为止，我们一直在使用 Polars 所谓的 *eager* API。在这种上下文中，eager 意味着命令会立即执行。相对于其竞争对手，Polars 已经很快了。如果我们使用 Polars 的 lazy API，我们的计算有时甚至可以更快。

使用 lazy API，我们不是直接操作 DataFrame。相反，我们正在构建一个指令配方。当我们准备好时，我们告诉 Polars 执行它。在 Polars 实际执行之前，它会先优化这个配方。

对于我们的展示来说，完全惰性求值比 eager 求值效率稍低。这是因为某些部分需要计算两次，因为 Polars 不知道如何缓存结果。下面的代码片段通过在某些部分使用惰性执行，然后将它们转换为 DataFrame 来修复此问题，以便这些结果被正确缓存。这是上面所有的代码，只做了一些小的改动：

```python
trips = (
    pl.scan_csv(
        "data/citibike/202403-citibike-tripdata.csv",  
        try_parse_dates=True,
        schema_overrides={
            "start_station_id": pl.String,
            "end_station_id": pl.String,
        },
    )
    .select(
        bike_type=pl.col("rideable_type").str.split("_").list.get(0),
        rider_type=pl.col("member_casual"),
        datetime_start=pl.col("started_at"),
        datetime_end=pl.col("ended_at"),
        station_start=pl.col("start_station_name"),
        station_end=pl.col("end_station_name"),
        lon_start=pl.col("start_lng"),
        lat_start=pl.col("start_lat"),
        lon_end=pl.col("end_lng"),
        lat_end=pl.col("end_lat"),
    )
    .with_columns(duration=(pl.col("datetime_end") - pl.col("datetime_start")))
    .drop_nulls()
    .filter(
        ~(
            (pl.col("station_start") == pl.col("station_end"))
            & (pl.col("duration").dt.total_seconds() < 5 * 60)
        )
    )
    .with_columns(
        distance=pl.concat_list(
            "lon_start", "lat_start"
        ).geo.haversine_distance(pl.concat_list("lon_end", "lat_end"))
        / 1000
    )
).collect()  

neighborhoods = (
    pl.read_json("data/citibike/nyc-neighborhoods.geojson")
    .lazy()  
    .select("features")
    .explode("features")
    .unnest("features")
    .unnest("properties")
    .select("neighborhood", "borough", "geometry")
    .unnest("geometry")
    .with_columns(polygon=pl.col("coordinates").list.first())
    .select("neighborhood", "borough", "polygon")
    .sort("neighborhood")
    .filter(pl.col("borough") != "Staten Island")
)

stations = (
    trips.lazy()
    .group_by(station=pl.col("station_start"))
    .agg(
        lat=pl.col("lat_start").median(),
        lon=pl.col("lon_start").median(),
    )
    .with_columns(point=pl.concat_list("lon", "lat"))
    .drop_nulls()
    .join(neighborhoods, how="cross")
    .with_columns(
        in_neighborhood=pl.col("point").geo.point_in_polygon(pl.col("polygon"))
    )
    .filter(pl.col("in_neighborhood"))
    .unique("station")
    .select(
        pl.col("station"),
        pl.col("borough"),
        pl.col("neighborhood"),
    )
).collect()

trips = (
    trips.join(
        stations.select(pl.all().name.suffix("_start")), on="station_start"
    )
    .join(stations.select(pl.all().name.suffix("_end")), on="station_end")
    .select(
        "bike_type",
        "rider_type",
        "datetime_start",
        "datetime_end",
        "duration",
        "station_start",
        "station_end",
        "neighborhood_start",
        "neighborhood_end",
        "borough_start",
        "borough_end",
        "lat_start",
        "lon_start",
        "lat_end",
        "lon_end",
        "distance",
    )
)

trips.height
```

```
2639179
```

![1](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO8-1)

函数 `pl.scan_csv()` 返回一个 LazyFrame，使所有后续方法都变为惰性。

![2](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO8-2)

方法 `lf.collect()` 将 LazyFrame 转换为 DataFrame。

![3](img/#ch01.xhtml_co_python_polars__the_definitive_guide_CO8-3)

方法 `df.lazy()` 将 DataFrame 转换为 LazyFrame。

对于单月的自行车行程，Polars 并没有加速太多，因为点在多边形内的测试主导了计时。然而，当我们处理一年的自行车行程时，惰性方法比 eager 方法快 33%。对于仅仅几行代码的改动，这是一个显著的加速。

您将在 第 5 章 中了解更多关于 eager 和 lazy API 的信息。

#### 要点

*   Polars 是一个速度极快的 DataFrame 包，专注于性能和通过直观 API 实现的易用性。

*   Polars 用 Rust 编写，并提供 Python、R、JavaScript 和 Julia 的绑定。



*   Python 版本是 Polars 最成熟且使用最广泛的版本。

*   Polars 是一个非常受欢迎的 Python 包，这可以从其 GitHub 星标数量看出。

*   在许多情况下，Polars 比其竞争对手更快。

*   使用惰性 API 时，Polars 可以更快。

*   Polars 非常适合转换、分析和可视化数据。

在下一章中，我们将展示如何安装 Polars 以及如何开始使用它。此外，我们还将讨论如何跟随本书中的代码示例进行学习。

^(1) 参见 [*https://github.com/pola-rs/polars/releases*](https://github.com/pola-rs/polars/releases)。

^(2) 你可以通过 [*https://discord.gg/4qf7UVDZmd*](https://discord.gg/4qf7UVDZmd) 加入 Discord 服务器。

^(3) 完整报告请参见 [*https://survey.stackoverflow.co/2024/*](https://survey.stackoverflow.co/2024/)。

^(4) [*https://citibikenyc.com/system-data*](https://citibikenyc.com/system-data)

^(5) 原始文件名为 *custom-pedia-cities-nyc-Mar2018.geojson*。

^(6) Haversine 距离是球面上两点之间的最短距离。

^(7) *Globbing* 是一种模式匹配技术，用于根据通配符（如 `*` 和 `?`）选择文件名。

### 第 2 章. 入门

要探索 Polars 提供的所有令人兴奋的功能，你首先需要让它运行起来。

在本章中，你将：

*   设置你的工作环境。

*   使用 `uv` 安装跟随本书示例所需的所有必要依赖项，并将它们安装到虚拟环境中。

*   学习如何启动和使用 JupyterLab，这是你将在本书中运行代码示例的环境。

*   学习如何为你自己的项目安装 Polars 及其可选依赖项。

*   学习如何根据你的喜好配置 Polars。

*   了解如何从源代码编译 Polars，以及在处理非常大的数据集或缺乏 AVX 支持的处理器时，在边缘情况下该怎么做。

建议你跟随本书中的代码示例进行学习。当你动手实践所学内容时，学习新包的效果往往比仅仅阅读可能性要好得多。

#### 设置你的环境

要跟随本书学习，你需要设置一个环境。我们将首先下载项目文件。之后，我们将安装 `uv`，这是启动和运行所需的工具。`uv` 是一个用 Rust 编写的极快的 Python 包和项目管理器。使用 `uv`，你将安装跟随本书示例所需的项目依赖项。

##### 下载项目

有两种方式可以下载项目文件。第一种是通过安装 `git`。第二种是将项目文件作为 zip 文件下载。

*   使用 `git` 安装。

    为了轻松同步可能发生的任何更改，我们建议使用 `git`。你可以按照[此页面](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)上的说明安装 `git`。

    安装并运行后，你可以运行：

    ```
    $ git clone https://github.com/jeroenjanssens/python-polars-the-definitive-guide
    ```

*   通过 zip 文件安装。

    在 GitHub 仓库中，你可以通过点击屏幕中间的绿色 `<> Code` 按钮下载所有文件作为 zip。

    点击后，底部有一个 `Download ZIP` 按钮，你可以用它来下载文件，如图 2-1 所示。

    ![ppdg 0201](img/ppdg_0201.png)

    ###### 图 2-1. Github 上的 “Download ZIP” 按钮

    下载 zip 文件后，你可以将其解压到你选择的目录中。

现在项目文件已经在你的系统上了，我们可以设置环境了。为此，我们使用 `uv`。

##### 安装 `uv`

你可以在[此页面](https://docs.astral.sh/uv/getting-started/installation/)上找到有关如何安装 `uv` 的最新信息。

推荐的方式是使用独立安装程序，可以按照以下方式安装。

*   对于 Linux 和 macOS，你可以通过在你喜欢的命令行界面中运行以下命令来安装它：

    ```
    $ curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

*   如果你使用 Windows，你可以通过在 PowerShell 中运行以下命令来安装它：

    ```
    PS C:\Users\You> powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```

###### 美元符号、PS、感叹号和百分号

在一些代码示例中，你会看到命令前面有美元符号（`$`）。其他时候，你会看到 `PS` 和目录一起出现在命令前面。这些不是命令的一部分，而是用来指示该命令应在终端或 PowerShell 中运行，其中界面将分别显示美元符号或 `PS`。

这些不应被复制并在终端上执行。

如果你看到命令前面有感叹号（`!`），这意味着该命令应在 Jupyter notebook 单元格中运行。如果你看到命令前面有百分号（`%`），这意味着该命令是一个 *magic* 命令，这是 IPython shell 的一个特殊功能。我们将在本章后面介绍这两种情况。

这些应被复制并在 Jupyter 单元格中执行。

##### 安装项目

安装了 `uv` 后，我们可以使用以下命令快速启动并运行我们的项目：

```
$ uv sync
```

##### 使用虚拟环境

`uv` 会为你创建一个 *虚拟环境*，并安装运行本书代码示例所需的所有依赖项。虚拟环境是一个自包含的目录，包含特定版本的 Python 安装以及许多额外的包。这样你就可以在多个具有不同依赖项的项目上工作，而不会相互干扰。有两种方式可以使用虚拟环境：

*   推荐的方式是在你的命令前加上 `uv run`，例如 `uv run jupyter lab` 以使用你的虚拟环境启动 Jupyter。这适用于所有操作系统。

*   另一种方式是激活虚拟环境，如下所示，然后正常运行所有后续命令。

    *   你可以通过运行以下命令在 macOS 和 Linux 中激活虚拟环境：

        ```
        $ source .venv/bin/activate
        ```

    *   你可以通过运行以下命令在 Windows 中激活它：

        ```
        PS C:\Users\You> .venv\Scripts\activate
        ```

每次你回来处理这个项目时，你都需要运行上面显示的命令来重新启动你的环境。

##### 验证你的安装

在整本书中，我们使用 Polars 版本 1.13.1。在新的 notebook 中运行以下代码，以检查你正在使用的 Polars 版本：

```
import polars as pl

pl.show_versions()
```

```
--------Version info---------
Polars:              1.13.1
Index type:          UInt32
Platform:            Linux-5.15.153.1-microsoft-standard-WSL2-x86_64-with-glibc2.39
Python:              3.12.7 (main, Oct 16 2024, 04:37:19) [Clang 18.1.8 ]
LTS CPU:             False

----Optional dependencies----
adbc_driver_manager  1.3.0
altair               5.4.1
cloudpickle          3.1.0
connectorx           0.4.0
deltalake            0.21.0
fastexcel            0.12.0
fsspec               2024.10.0
gevent               24.11.1
great_tables         0.14.0
matplotlib           3.9.2
nest_asyncio         1.6.0
numpy                1.26.4
openpyxl             3.1.5
pandas               2.2.3
pyarrow              18.0.0
pydantic             2.9.2
pyiceberg            0.7.1
sqlalchemy           2.0.36
torch                <not installed>
xlsx2csv             0.8.3
xlsxwriter           3.2.0
```

#### JupyterLab 速成课



要运行本书中的代码示例，你需要使用 Jupyter。Jupyter 是一个基于 Web 的交互式开发环境，用于处理笔记本、代码和数据。要开始使用 Polars，你可以打开左侧菜单中的任何章节笔记本，或者通过点击启动器中的 `Python 3 Notebook` 按钮创建自己的笔记本。

要启动 Jupyter，你可以在终端中运行以下命令：

```
$ uv run jupyter lab
```

这将在浏览器中打开一个带有 Jupyter 界面的窗口。如果没有自动弹出，你需要复制将在终端中打印的 URL。它看起来会像 `http://127.0.0.1:8888/lab?token=...`。点击它，或者复制并粘贴到浏览器窗口中，以连接到容器内的 Jupyter 服务器。这将在你的浏览器中打开 JupyterLab，你就可以开始工作了。

要在 Jupyter 笔记本中工作，你需要了解一些基础知识。Jupyter 内容加载在单元格中。这些单元格可以标记为不同的编程语言，也可以标记为 Markdown。在本书中，你将主要使用 Python 代码单元格。

要导航和编辑这些单元格，Jupyter 有两种模式：`命令模式` 和 `编辑模式`。

`命令模式` 是打开笔记本时的默认模式，或者在单元格中按 `Esc` 时激活。激活时，选中的单元格有一个蓝色边框，内部没有光标。命令模式用于整体编辑笔记本，或在笔记本中添加、删除或编辑单元格类型。

`编辑模式` 可以通过在选中的单元格上按 `Enter` 来激活。在此模式下，选中的单元格会有一个绿色边框。编辑模式用于在单元格中写入内容。

##### 键盘快捷键

你应该知道的一些重要快捷键如下所列。表 2-1 列出了可以在任何模式下运行的快捷键，表 2-2 列出了可以在命令模式下运行的快捷键，表 2-3 列出了可以在编辑模式下运行的快捷键。

###### 任何模式

表 2-1 中的快捷键无论你处于何种模式都可以运行。

表 2-1. 可在任何模式下使用的快捷键

| 快捷键 | 效果 |
| --- | --- |
| `Shift + Enter` | 运行选中的单元格，并选择下方的单元格 |
| `Ctrl + Enter` | 运行选中的单元格，并且不移动选择 |
| `Alt + Enter` | 运行选中的单元格，并在其下方插入一个新单元格 |
| `Ctrl + S` | 保存笔记本 |

###### 命令模式

表 2-2 中的快捷键可以在你处于命令模式时运行。

表 2-2. 可在命令模式下使用的快捷键

| 快捷键 | 操作 |
| --- | --- |
| `Enter` | 切换到编辑模式 |
| `Up / K` | 选择上方的单元格 |
| `Down / J` | 选择下方的单元格 |
| `A` | 在当前单元格上方插入一个新单元格 |
| `B` | 在当前单元格下方插入一个新单元格 |
| `D, D`（按两次键） | 删除选中的单元格 |
| `Z` | 撤销单元格删除 |
| `M` | 将单元格类型更改为 Markdown |
| `Y` | 将单元格类型更改为代码 |

###### 编辑模式

表 2-3 中的快捷键可以在你处于编辑模式时运行。

表 2-3. 可在编辑模式下使用的快捷键

| 快捷键 | 操作 |
| --- | --- |
| `Esc` | 切换到命令模式 |
| `Ctrl + Shift + -` | 在光标处分割当前单元格 |

将这些快捷键放在手边，你很快就能在任何 Jupyter 笔记本中熟练操作。

此外，Jupyter 有一些特殊标记可以在代码单元格中使用。命令前的感叹号（`!`）告诉 Jupyter 内核在 bash 会话中运行其后的命令，而不是将其解释为 Python。例如，你可以使用 `!` 标记列出当前目录的内容：

```
!ls
```

另一个可以使用的特殊标记是百分号（`%`）。百分号是 IPython 内核的一个特殊功能，称为 *魔法命令*。魔法命令是内置命令，旨在解决各种常见问题。它们不是 Python 语言的一部分，而是 IPython shell 的功能。魔法命令有两种：

1.  行魔法命令：这些以单个 `%` 开头，其工作方式与 shell 命令非常相似。在这种情况下，我们使用 `%pip` 魔法命令，通过它可以在 IPython shell 运行的虚拟环境中安装一个包。
2.  单元格魔法命令：这些以双 `%%` 开头。例如 `%%time`，它计时该单元格中的代码运行所需的时间，以及我们稍后将用于一次性执行多个 bash 命令的 `%%bash`。

要查看 IPython shell 提供的所有其他命令，你可以运行 `%lsmagic`。

##### Jupyter Notebook 与 JupyterLab

JupyterLab 是最新的基于 Web 的交互式开发环境，用于处理笔记本、代码和数据。最初 Jupyter 只是笔记本文件，但此后在其之上创建了一个名为 JupyterLab 的层。它允许你从一个基于浏览器的界面处理文档和活动，例如 Jupyter 笔记本、文本编辑器、终端和自定义组件。在本书中，我们将使用 JupyterLab 来运行代码示例。

##### 在其他项目中安装 Polars

虽然我们已经设置了环境，但了解为自己的项目安装 Polars 的一般方法仍然很有好处。关于如何安装 Polars 的最新信息始终可以在 [GitHub 页面](https://github.com/pola-rs/polars) 和 [用户指南](https://docs.pola.rs/user-guide/installation) 上找到。以下部分基于撰写时的这些说明。

Polars 通过可选依赖项支持不同的用例。Polars 支持许多可选依赖项。这些可选依赖项被组织成组，我们将在下面讨论。

###### 所有可选依赖项

所有可选依赖项可以使用以下括号表示法与 Polars 一起安装。要安装具有所有依赖项的最新 Polars 版本，你可以在 Jupyter 单元格中运行以下命令：

```
%pip install 'polars[all]'
```

###### 使用 uv 进行极速安装

所有 pip install 命令都可以使用 uv 来加速。只需在它前面加上 uv，你就可以快速地将其安装到你的环境中。通过运行以下命令在你的新环境中安装所有 Polars 依赖项：

```
$ uv pip install 'polars[all]'
```

###### 用于互操作性的可选依赖项

为了与其他 DataFrame 库一起工作，表 2-4 中的依赖项可以与 Polars 一起安装。

表 2-4. 用于与其他 DataFrame 库互操作的可选 Polars 依赖项

| 标签 | 描述 |
| --- | --- |
| `pandas` | 在 Pandas DataFrames/Series 之间转换数据。 |
| `numpy` | 在 NumPy Arrays 之间转换数据。 |
| `pyarrow` | 在 PyArrow Tables/Arrays 之间转换数据。 |
| `pydantic` | 将数据从 Pydantic 模型转换为 Polars。 |

###### 用于处理电子表格的可选依赖项

表 2-5 中的依赖项允许处理 Excel 或其他电子表格格式。你可以使用 `excel` 标签安装它们全部。

表 2-5. 用于处理电子表格文件的可选 Polars 依赖项

| 标签 | 描述 |
| --- | --- |
| `excel` | 安装**所有**支持的 Excel 引擎。 |
| `calamine` | 使用 calamine 引擎读取 Excel 文件。 |
| `openpyxl` | 使用 openpyxl 引擎读取 Excel 文件。 |
| `xlsx2csv` | 使用 xlsx2csv 引擎读取 Excel 文件。 |
| `xlsxwriter` | 使用 XlsxWriter 引擎写入 Excel 文件。 |

###### 用于处理数据库的可选依赖项

在 表 2-6 中，你可以找到允许你与数据库无缝连接并从中加载数据的依赖项。你可以使用 `database` 标签安装它们全部。

表 2-6. 用于连接数据库的可选 Polars 依赖项

| 标签 | 描述 |
| --- | --- |



###### 用于处理远程文件系统的可选依赖项

如果你想连接到远程文件系统，Polars 允许你通过使用 `fsspec` 包来实现。

表 2-7\. 用于连接云平台的可选 Polars 依赖项

| 标签 | 描述 |
| --- | --- |
| `fsspec` | 从远程文件系统读取数据并写入数据。 |

###### 用于其他 I/O 格式的可选依赖项

在这个 I/O 格式比你想象中还要多的世界里，Polars 使用一些依赖项来读取这些格式的数据，详见 表 2-8。

表 2-8\. 用于处理更多 I/O 格式的可选 Polars 依赖项

| 标签 | 描述 |
| --- | --- |
| `deltalake` | 从 Delta 表读取数据并写入数据。 |
| `iceberg` | 从 Apache Iceberg 表读取数据。 |

###### 用于额外功能的可选依赖项

除了用于从不同来源加载数据的依赖项外，Polars 还提供了一组用于非标准功能的可选依赖项。这些可以在 表 2-9 中找到。

表 2-9\. 用于附加功能的可选 Polars 依赖项

| 标签 | 描述 |
| --- | --- |
| `async` | 异步收集 LazyFrames。 |
| `cloudpickle` | 扩展 pickle 功能以序列化用户定义函数。 |
| `graph` | 将 LazyFrames 可视化为图形。 |
| `plot` | 通过 plot 命名空间绘制 DataFrame。 |
| `style` | 通过 style 命名空间设置 DataFrame 样式。 |
| `timezone` | 时区支持。^(a) |

^(a) 仅当你在 Windows 上使用 Python < 3.9 时才需要时区支持。

##### 安装可选依赖项

如果你想安装依赖项的子集，可以按以下方式安装：

```
%pip install 'polars[pandas,numpy]'
```

如果你只想安装基础包，安装最新版本 Polars 的最佳方式是使用 `pip`：

```
%pip install polars
```

或者，有些人使用 `conda` 来管理包：

```
! conda install -c conda-forge polars
```

###### Polars 推荐使用 Pip

使用 `pip` 安装 Polars 是 Polars 开发团队推荐的方式。

#### 配置 Polars

通常情况下，Polars 开箱即用，具有合理的默认设置。这使得使用配置设置成为一个更高级的话题。然而，了解如何根据自己的喜好配置 Polars 可能会很有用。

Polars 提供了许多配置设置。这些选项允许你启用 alpha 功能、更改打印表格的格式、设置日志级别以及设置流式处理块大小。在 `polars.Config` 类中，你可以找到以下设置，以及一些我们不会涵盖的其他设置。完整的概述可以在 [Polars 在线文档](https://pola-rs.github.io/polars/py-polars/html/reference/config.xhtml) 中找到。以下部分摘自该文档。

最重要的配置设置显示在 表 2-10 中。

表 2-10\. 一些值得注意的 Polars 配置设置

| 方法 | 描述 |
| --- | --- |
| `pl.Config.set_decimal_separator(…)` | 设置小数分隔符字符。 |
| `pl.Config.set_float_precision(…)` | 控制浮点值显示的小数位数。 |
| `pl.Config.set_fmt_str_lengths(…)` | 设置用于显示字符串值的字符数。 |
| `pl.Config.set_tbl_cols(…)` | 设置显示表格时可见的列数。 |
| `pl.Config.set_tbl_formatting(…)` | 设置表格格式化样式。 |
| `pl.Config.set_tbl_rows(…)` | 设置绘制表格（包括 DataFrame 和 Series）时使用的最大行数。 |
| `pl.Config.set_tbl_width_chars(…)` | 设置表格的最大字符宽度。 |
| `pl.Config.set_thousands_separator(…)` | 设置千位分组分隔符字符。 |
| `pl.Config.set_verbose(…)` | 启用额外的详细/调试日志记录。 |

这些配置选项可以使用 `pl.Config.load()`、`pl.Config.load_from_file()`、`pl.Config.save()` 和 `pl.Config.save_to_file()` 函数进行更改、保存和加载为 JSON 字符串或文件。要查看当前状态，可以调用 `pl.Config.state()`。要将所有设置恢复为默认值，可以调用 `pl.Config.restore_defaults()`。

##### 使用上下文管理器进行临时配置

要使用不同的配置运行特定范围的代码，你可以使用上下文管理器。上下文管理器是 Python 中的一种构造，允许精确地创建和删除资源。资源定义的范围通过使用 `with` 关键字调用上下文管理器并缩进应受其影响的代码范围来指示。在 Polars 的情况下，只有上下文管理器范围内的代码将以给定的配置执行，之后它会返回到之前的设置。

```
with pl.Config() as cfg:
    cfg.set_verbose(True)
    # 你想要查看详细日志的 Polars 操作

###### 范围外的代码不受影响
```

一种更简洁的方法是将选项直接作为参数传递给 `Config()` 构造函数。如果你使用这种方法，可以省略选项的 `set_` 部分。

```
with pl.Config(verbose=True):
    # 你想要查看详细日志的 Polars 操作
    pass
```

为了展示一些格式化配置设置，你将生成你的第一个 DataFrame。DataFrame 是一种二维数据结构，将数据表示为带有行和列的表格。这是 Polars 中使用的主要数据结构之一。在本书的后面部分，我们将更深入地向你介绍所有结构。

在下面的代码中，我们编写了一个简短的函数，该函数能够生成一个长度可设置的随机字符串。然后我们创建一个字典，其键为 "column_1" 到 "column_20"，值为 5 行长度为 50 个字符的随机生成字符串。

```
import random
import string

def generate_random_string(length: int) -> str:
    return "".join(random.choice(string.ascii_letters) for i in range(length))

data = {}
for i in range(1, 11):
    data[f"column_{i}"] = [generate_random_string(50) for _ in range(5)]  

df = pl.DataFrame(data)
```

![1](img/#ch02.xhtml_co_python_polars__the_definitive_guide_CO9-1)

我们在这里使用 *f-string* 来动态创建列名。F-string 是将变量编织到字符串中的首选方式，自 Python 3.6 版本起可用。

让我们看看运行代码后这个 DataFrame 的样子：

```
df
```



```
形状: (5, 10)
┌────────────┬────────────┬────────────┬───┬───────────┬───────────┬───────────┐
│ column_1   │ column_2   │ column_3   │ … │ column_8  │ column_9  │ column_10 │
│ ---        │ ---        │ ---        │   │ ---       │ ---       │ ---       │
│ str        │ str        │ str        │   │ str       │ str       │ str       │
╞════════════╪════════════╪════════════╪═══╪═══════════╪═══════════╪═══════════╡
│ NITxKLUkXv │ vrLgRRjGXL │ ErZIZfRrEq │ … │ beymgYVfd │ bIghJrUqO │ HGdFNGSPa │
│ yOYxtzSnWQ │ QPcPJFsbjj │ jUgWnjTSkj │   │ LsnHFrZmS │ JqRwQUErd │ BmfvCdhzj │
│ …          │ …          │ …          │   │ Vg…       │ Zq…       │ vl…       │
│ MqZmJeOHNK │ ubSBwYOgYk │ HQdUpgsJus │ … │ eCkqtkOlh │ WAXfTTOBr │ vMRyUWIKs │
│ XceAPNdRbO │ fTatOQmkRm │ uscqAuvSfP │   │ sGftkqIII │ PsfVWUnPQ │ NxGcuadnN │
│ …          │ …          │ …          │   │ ox…       │ Fu…       │ Iq…       │
│ HlXQdVFTVL │ ybaZRpdIJh │ VtnYHFRNNA │ … │ LPZvTIIwV │ SkjhgiCfk │ WFNCaqjtg │
│ DbZHFIWPUw │ PzrHJsjSaA │ KCTLizyVyl │   │ UqtjLJOoU │ eDxeEcShL │ aEadCeEDR │
│ …          │ …          │ …          │   │ jW…       │ Rg…       │ Aw…       │
│ dODwyenwQR │ BmfJOHYZkA │ JbXtfyUyNG │ … │ NOtdYhuJy │ dbjtoFjvZ │ yQFKPBjQV │
│ PMqTnmiEzN │ oMfoGlBbBH │ DXbgdKpXjo │   │ yTiStIGcI │ NZlgFFPGW │ vjgyHvJrC │
│ …          │ …          │ …          │   │ jZ…       │ EW…       │ jA…       │
│ IuXzwotCLy │ cZzaPcRNBU │ vTlcINzgBB │ … │ kLtrJblaW │ ZxIcqHlie │ WpcBNWzeo │
│ OyjNrWVpyT │ DfuMHNCJGn │ zoCWOeoaTT │   │ xtcSpyOnC │ MgqgEqCXh │ OXJFltrfa │
│ …          │ …          │ …          │   │ ow…       │ DU…       │ uf…       │
└────────────┴────────────┴────────────┴───┴───────────┴───────────┴───────────┘
```

遗憾的是，标准的 DataFrame 输出无法完全放入本书中。假设你希望它能放进去，但同时又想通过缩小显示的文本长度来尽可能多地看到列。在这种情况下，你可以将显示的列数设置为负一（以打印所有列），并将显示的字符串长度降低到四个字符。

```python
with pl.Config(tbl_cols=-1, fmt_str_lengths=4):
    print(df)
```

```
形状: (5, 10)
┌─────┬───────┬───────┬───────┬───────┬───────┬───────┬───────┬───────┬───────┐
│ col │ colu… │ colu… │ colu… │ colu… │ colu… │ colu… │ colu… │ colu… │ colu… │
│ u…  │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │
│ --- │ str   │ str   │ str   │ str   │ str   │ str   │ str   │ str   │ str   │
│ str │       │       │       │       │       │       │       │       │       │
╞═════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╡
│ NIT │ vrLg… │ ErZI… │ aXoG… │ zQXd… │ BqAF… │ PrRN… │ beym… │ bIgh… │ HGdF… │
│ x…  │       │       │       │       │       │       │       │       │       │
│ MqZ │ ubSB… │ HQdU… │ jvRg… │ zcDr… │ Pees… │ Zqsj… │ eCkq… │ WAXf… │ vMRy… │
│ m…  │       │       │       │       │       │       │       │       │       │
│ HlX │ ybaZ… │ VtnY… │ JFHN… │ EXzX… │ aBdy… │ QkOA… │ LPZv… │ Skjh… │ WFNC… │
│ Q…  │       │       │       │       │       │       │       │       │       │
│ dOD │ BmfJ… │ JbXt… │ rHAq… │ pwJO… │ oRCW… │ OgCG… │ NOtd… │ dbjt… │ yQFK… │
│ w…  │       │       │       │       │       │       │       │       │       │
│ IuX │ cZza… │ vTlc… │ JNjW… │ OEuZ… │ AXWe… │ eQTy… │ kLtr… │ ZxIc… │ WpcB… │
│ z…  │       │       │       │       │       │       │       │       │       │
└─────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┘
```

紧凑，但显示了所有列。完美。

上下文管理器在底层包含两个关键方法。它们由一个 `__enter__` 和一个 `__exit__` 组成，分别在运行指定上下文内的代码之前和之后被调用。一个小例子如下：

```python
class YourContextManager:
    def __enter__(self):
        print("Entering context")

    def __exit__(self, type, value, traceback):
        print("Exiting context")

with YourContextManager():
    print("Your code")
```

```
Entering context
Your code
Exiting context
```

上下文管理器的一个流行用途是读取文件，可以这样做：

```python
with open("data/fruit.csv", "r") as file:
    print(file.readline())
```

##### 使用装饰器进行本地配置

如果你想在特定函数调用期间更改配置设置，可以用 `pl.Config()` 装饰器装饰该函数。就像在上下文管理器中一样，你可以省略选项的 `set_` 部分。

```python
@pl.Config(ascii_tables=True)
def write_ascii_frame_to_stdout(df: pl.DataFrame) -> None:
    print(str(df))

@pl.Config(verbose=True)
def function_that_im_debugging(df: pl.DataFrame) -> None:
    # 你想要查看详细日志的 Polars 操作
    pass
```

#### 从源代码编译 Polars

从源代码编译 Polars 有几个优点。虽然对于 Polars 来说这不太可能，因为它发布频繁，但从源代码编译可以立即访问最新的更改。从源代码编译允许你对源代码进行更改，自己重新编译，并利用你自己的自定义功能。（如果这是一个对大家都有用的补充，请务必将其贡献给项目。）如果你在非标准架构上工作，有时甚至需要自己编译代码，因为可能没有预编译版本可用。如果你真的知道自己在做什么，那么在编译自己的代码时可以调整编译器优化，从而可能为你的用例带来更高效或更快的软件。

从源代码编译 Polars 所需的步骤如下：

1.  按照[下载页面](https://www.rust-lang.org/tools/install)上的说明安装 Rust 编译器。

2.  安装 maturin，这是一个零配置的包，有助于构建和发布带有 Python 绑定的 Rust crate。你可以在命令行中运行以下命令来安装它：

    ```
    $ python -m pip install maturin
    ```

    或者你可以在 Jupyter 中运行以下命令来安装它：

    ```
    %pip install maturin
    ```

    重要的是将其安装到你正在处理的项目的虚拟环境中。

3.  编译二进制文件。有两种编译二进制文件的方法：

    *   如果你优先考虑运行时性能而不是构建时间长度（例如，构建一次包，然后以最大性能运行它）

        ```
        $ maturin develop --release -m py-polars/Cargo.toml -- -C target-cpu=native
        ```

    *   如果你优先考虑更快的构建时间而不是快速性能（例如，在开发和测试更改的情况下）：

        ```
        $ maturin develop --release -m py-polars/Cargo.toml -- -C codegen-units=16 -C lto=thin -C target-cpu=native
        ```

##### Crate、包和模块名称

实现 Python 绑定的 Rust *crate* 被称为 `py-polars`，以区别于被包装的 Rust crate Polars。然而，由于 Python *包* 和 Python *模块* 都命名为 `polars`，所以你可以方便地运行 `%pip install polars` 和 `import polars`。

###### 边缘情况：非常大的数据集

如果你要处理超过 42 亿行的非常大的数据集，你需要以不同的方式安装 Polars。在内部，Polars 使用 32 位整数表示来跟踪数据。如果数据集增长超过这个大小，Polars 必须使用 `bigidx` 特性标志进行编译，以便内部表示能够反映这一点。此外，可以使用 `pip install polars-u64-idx` 进行安装。如果你实际上不需要支持如此大的数据集，这可能会导致性能损失。

###### 边缘情况：缺乏 AVX 支持的处理器



*高级向量扩展*（AVX）是指对 x86 指令集架构进行的一项扩展。这些扩展允许在 CPU 层面执行更复杂、更高效的计算操作。这套功能首次在 2011 年出货的英特尔和 AMD 的 CPU 上实现。不幸的是，在此之前的处理器上无法使用这些功能。如果你使用的芯片组不支持 AVX，你需要安装`polars-lts-cpu`。这个包也可以在 PyPI 上找到，可以通过`pip install polars-lts-cpu`进行安装。

#### 不要同时安装两者

同时安装`polars`和`polars-lts-cpu`会导致在导入和使用`polars`时出现奇怪的错误。

### 要点总结

在本章中，你学习了如何：

*   使用 uv 和 git 设置你的环境。

*   在 JupyterLab 中运行代码示例。

*   安装 Polars 及其可选依赖项。

*   调整 Polars 的配置以使其恰到好处。

*   从源代码编译 Polars，以及在什么情况下你可能需要这样做。

这将使你能够自己运行 Polars，并开始探索它带来的机遇。在下一章中，你可以通过更仔细地研究 Polars 与流行的 DataFrame 库 Pandas 的相似之处和不同之处，直接深入其中。

### 第 3 章 从 Pandas 迁移到 Polars

很有可能你已经具备使用 Pandas 的经验^(1)。如果没有，你可以放心地跳过本章。如果有，我们鼓励你阅读本章；这将使本书的其余部分更容易理解。

在本章中，我们希望通过强调这两个包之间的相似之处，更重要的是，它们之间的差异，来确保你从 Pandas 到 Polars 的过渡尽可能顺利。

自从 Polars 兴起以来，它就一直被拿来与 Pandas 比较。虽然这种比较通常对 Polars 有利，但并非每个人都对此同样尊重。我们不能容忍这一点。原因是数据科学家实际上欠 Pandas 很多。没有 Pandas，可能就不会有 Polars。我们甚至认为可以安全地说，没有 Pandas，Python 就不会成为如此流行的数据处理语言。我们将尽可能客观地关注这两个包的相似之处和不同之处。

在本章中，你将学到：

*   Pandas 和 Polars 的共同点

*   两个库的语法和输出在外观上有何不同

*   你需要摒弃哪些 Pandas 概念

*   两个包中如何执行常见操作

我们将关注用户体验，而不是底层机制，并且在本章中不会比较 Pandas 和 Polars 的性能。

#### 动物数据

在本章中，我们使用一个名为*data/animals.csv*的 CSV 文件，其中包含十种动物及其一些属性，如栖息地、寿命和体重。它很小，但对于本章的目的来说已经足够大了。原始数据如下所示：

```
%cat data/animals.csv
```

```
animal,class,habitat,diet,lifespan,status,features,weight
dolphin,mammal,oceans/rivers,carnivore,40,least concern,high intelligence,150
duck,bird,wetlands,omnivore,8,least concern,waterproof feathers,3
elephant,mammal,savannah,herbivore,60,endangered,large ears and trunk,8000
ibis,bird,wetlands,omnivore,16,least concern,"long, curved bill",1
impala,mammal,savannah,herbivore,12,least concern,"long, curved horns",70
kudu,mammal,savannah,herbivore,15,least concern,spiral horns,250
narwhal,mammal,arctic ocean,carnivore,40,near threatened,"long, spiral tusk",
panda,mammal,forests,herbivore,20,vulnerable,black and white coloration,100
polar bear,mammal,arctic,carnivore,25,vulnerable,thick fur and blubber,720
ray,fish,oceans,carnivore,20,"","flat, disc-shaped body",90
```

原始数据很重要，因为两个包读取它的方式会略有不同。注意，我们缺少独角鲸的体重（该行以逗号结尾），而对于鳐鱼，它的状态值为空（准确地说，是两个双引号）。你能猜到 Pandas 如何处理这两个值吗？你很快就会知道。但首先，让我们考虑一下 Pandas 和 Polars 的共同点。

#### 需要认识的相似之处

从高层次来看，Pandas 和 Polars 有很多共同点。两者都是：

*   用于操作结构化数据的 Python 库。^(2)

*   提供 DataFrame 作为其主要数据结构。

*   将 DataFrame 定义为由（可能多个）Series 组成，其中每个 Series 必须具有相同数量的值，并且 Series 内的值必须具有相同的数据类型。

*   支持多种数据类型，例如布尔值、整数、浮点数、字符串、分类数据、日期、时间和持续时间。

*   拥有非常庞大的 API（即许多函数和方法），用于对 DataFrame 和 Series 执行操作。

*   可以从多种文件格式和数据库读取数据，也可以向其写入数据。

*   可以在 Jupyter Notebooks 中使用，并提供 HTML 表示。

*   都以字母“P”开头。

#### 名字的由来？

“Pandas”这个名字与动物无关——它源自“Panel Data”，即三维 DataFrame。自 2017 年 5 月发布的 Pandas 0.20.0 版本以来，Panel 数据结构已被弃用；这个名字显然保留了下来。如今，Pandas 中的两个主要数据结构是 Series 和 DataFrame，与 Polars 类似。

其创建者 Ritchie Vink 选择“Polars”这个名字有两个原因：首先，因为北极熊比熊猫更强壮。其次，因为它以“rs”结尾，这是对 Rust 编程语言的致敬，Polars 就是用 Rust 实现的。

这些要点应该为你从 Pandas 到 Polars 的过渡奠定了相当坚实的基础。毕竟，这些是你不需要从头学习的相当多的概念。

现在是时候考虑 Pandas 和 Polars 之间的差异了。我们将从头开始：它们的外观。

#### 值得欣赏的外观差异

就像生活中每一次初次相遇一样，你的初步印象将基于外观。因为你熟悉 Pandas，Polars 一开始可能看起来很奇怪。让我们直接面对这个问题。

按照以下方式导入 Pandas 和 Polars：

```
import pandas as pd
import polars as pl
```

没错：你将不得不习惯使用`pl`，而不是使用`pd`作为起点。现在你准备好从代码和输出的角度来检查 Polars 的样子，并将其与 Pandas 进行比较。

##### 代码差异

让我们读取 CSV 文件*data/animals.csv*，并创建一个名为`animals_pd`的 Pandas DataFrame 和一个名为`animals_pl`的 Polars DataFrame：

```
animals_pd = pd.read_csv("data/animals.csv", sep=",", header=0)
animals_pl = pl.read_csv("data/animals.csv", separator=",", has_header=True)

print(f"{type(animals_pd) = }")
print(f"{type(animals_pl) = }")
```

```
type(animals_pd) = <class 'pandas.core.frame.DataFrame'>
type(animals_pl) = <class 'polars.dataframe.frame.DataFrame'>
```

尽管这些函数名称相同，都是`read_csv()`，但它们接受不同的参数（例如，`sep`与`seperator`）并产生不同的类型。

###### 你能行的

在许多其他情况下，你也会遇到这些小差异，它们一开始可能会使你向 Polars 的过渡更具挑战性。意识到这一点是好的。同时，请相信我们，一切都会好起来的。你能行的。

让我们看看 Pandas 和 Polars 如何显示它们的 DataFrame 和 Series。

###### 显示差异

当你在 Jupyter Notebook 中工作时，DataFrame 会使用一些 HTML 和 CSS 漂亮地显示出来。图 3-1 和图 3-2 展示了 Pandas 和 Polars DataFrame 在 Jupyter Notebook 中的显示方式截图。

![ppdg 0301](img/ppdg_0301.png)



###### 图 3-1. Jupyter Notebook 中 Pandas DataFrame 的截图

![ppdg 0302](img/ppdg_0302.png)

###### 图 3-2. Jupyter Notebook 中 Polars DataFrame 的截图

请注意以下两个截图之间的差异：

*   Pandas 显示值，而 Polars 还显示 DataFrame 的形状，即行数和列数。

*   Pandas 在左侧打印索引，即从零到九的数字，而 Polars 则不打印。

*   Pandas 显示列名，而 Polars 还显示列的数据类型。

*   Pandas 将两个缺失值显示为“NaN”，而 Polars 将缺失的 `weight` 显示为“null”，将缺失的 `status` 显示为两个双引号。

*   Pandas 原样显示字符串，而 Polars 则在字符串周围显示双引号。

当你在终端中使用 Python 时，你会看到文本表示而不是 HTML 表示。本书也是如此。以下是 Pandas 和 Polars 中的文本表示形式：

```
animals_pd
```

```
 animal   class        habitat       diet  lifespan           status  \
0     dolphin  mammal  oceans/rivers  carnivore        40    least concern
1        duck    bird       wetlands   omnivore         8    least concern
2    elephant  mammal       savannah  herbivore        60       endangered
3        ibis    bird       wetlands   omnivore        16    least concern
4      impala  mammal       savannah  herbivore        12    least concern
5        kudu  mammal       savannah  herbivore        15    least concern
6     narwhal  mammal   arctic ocean  carnivore        40  near threatened
7       panda  mammal        forests  herbivore        20       vulnerable
8  polar bear  mammal         arctic  carnivore        25       vulnerable
9         ray    fish         oceans  carnivore        20              NaN

                     features  weight
0           high intelligence   150.0
1         waterproof feathers     3.0
2        large ears and trunk  8000.0
3           long, curved bill     1.0
4          long, curved horns    70.0
5                spiral horns   250.0
6           long, spiral tusk     NaN
7  black and white coloration   100.0
8       thick fur and blubber   720.0
9      flat, disc-shaped body    90.0
```

```
animals_pl
```

```
shape: (10, 8)
┌──────────┬────────┬─────────┬─────────┬─────────┬─────────┬─────────┬────────┐
│ animal   │ class  │ habitat │ diet    │ lifespa │ status  │ feature │ weight │
│ ---      │ ---    │ ---     │ ---     │ n       │ ---     │ s       │ ---    │
│ str      │ str    │ str     │ str     │ ---     │ str     │ ---     │ i64    │
│          │        │         │         │ i64     │         │ str     │        │
╞══════════╪════════╪═════════╪═════════╪═════════╪═════════╪═════════╪════════╡
│ dolphin  │ mammal │ oceans/ │ carnivo │ 40      │ least   │ high    │ 150    │
│          │        │ rivers  │ re      │         │ concern │ intelli │        │
│          │        │         │         │         │         │ gence   │        │
│ duck     │ bird   │ wetland │ omnivor │ 8       │ least   │ waterpr │ 3      │
│          │        │ s       │ e       │         │ concern │ oof fea │        │
│          │        │         │         │         │         │ thers   │        │
│ elephant │ mammal │ savanna │ herbivo │ 60      │ endange │ large   │ 8000   │
│          │        │ h       │ re      │         │ red     │ ears    │        │
│          │        │         │         │         │         │ and     │        │
│          │        │         │         │         │         │ trunk   │        │
│ ibis     │ bird   │ wetland │ omnivor │ 16      │ least   │ long,   │ 1      │
│          │        │ s       │ e       │         │ concern │ curved  │        │
│          │        │         │         │         │         │ bill    │        │
│ impala   │ mammal │ savanna │ herbivo │ 12      │ least   │ long,   │ 70     │
│          │        │ h       │ re      │         │ concern │ curved  │        │
│          │        │         │         │         │         │ horns   │        │
│ kudu     │ mammal │ savanna │ herbivo │ 15      │ least   │ spiral  │ 250    │
│          │        │ h       │ re      │         │ concern │ horns   │        │
│ narwhal  │ mammal │ arctic  │ carnivo │ 40      │ near    │ long,   │ null   │
│          │        │ ocean   │ re      │         │ threate │ spiral  │        │
│          │        │         │         │         │ ned     │ tusk    │        │
│ panda    │ mammal │ forests │ herbivo │ 20      │ vulnera │ black   │ 100    │
│          │        │         │ re      │         │ ble     │ and     │        │
│          │        │         │         │         │         │ white   │        │
│          │        │         │         │         │         │ colo…   │        │
│ polar    │ mammal │ arctic  │ carnivo │ 25      │ vulnera │ thick   │ 720    │
│ bear     │        │         │ re      │         │ ble     │ fur and │        │
│          │        │         │         │         │         │ blubbe… │        │
│ ray      │ fish   │ oceans  │ carnivo │ 20      │         │ flat,   │ 90     │
│          │        │         │ re      │         │         │ disc-sh │        │
│          │        │         │         │         │         │ aped    │        │
│          │        │         │         │         │         │ bo…     │        │
└──────────┴────────┴─────────┴─────────┴─────────┴─────────┴─────────┴────────┘
```

显然，这两个 DataFrame 太宽了，无法舒适地显示在一个屏幕上。每个包使用不同的策略来处理这个问题。Pandas 首先打印尽可能多的列，然后在下方继续打印。请注意，索引被打印了两次。Polars 将所有列并排打印，但会将每列中的文本换行，使得每行占据多行。`features` 列中的一些长值被截断了。同样，Polars 打印了 DataFrame 的形状和每列的数据类型。默认情况下，Polars 会添加边框。在文本表示中（与 HTML 表示相反），Polars 不会用双引号包围字符串。

为了完整起见，让我们看看如果我们提取单列作为 Series，Pandas Series 和 Polars Series 的样子：

```
animals_pd["animal"]
```

```
0       dolphin
1          duck
2      elephant
3          ibis
4        impala
5          kudu
6       narwhal
7         panda
8    polar bear
9           ray
Name: animal, dtype: object
```

```
animals_pl.get_column("animal")
```

```
shape: (10,)
Series: 'animal' [str]
[
	"dolphin"
	"duck"
	"elephant"
	"ibis"
	"impala"
	"kudu"
	"narwhal"
	"panda"
	"polar bear"
	"ray"
]
```

我们再次看到 Pandas 打印了索引。我们现在还看到了 Pandas 分配给此 Series 的数据类型，即“object”。

Pandas 没有 Series 的 HTML 表示，而 Polars 有。这意味着 Pandas Series 看起来像上面的文本表示，而 Polars Series 看起来像 DataFrame 的 HTML 表示，如 图 3-2 所示。

在本章的剩余部分——以及本书的剩余部分——我们将使用 DataFrame 的文本表示。为了使 `animals_pd` 和 `animals_pl` DataFrame 更舒适地显示在页面上，我们将删除三列：

```
animals_pd = animals_pd.drop(columns=["habitat", "diet", "features"])
animals_pd
```



#### 需要摒弃的概念

从 Pandas 过渡到 Polars，最困难的方面或许就是摒弃一些固有概念。这些概念影响着你对 DataFrame 操作方式的理解，并定义了可用的 API。

如果你不花时间去适应，那么与从零开始学习的人相比，你将处于劣势。在接下来的五个部分中，我们将探讨以下概念：索引、轴、索引与切片、急切执行与惰性执行。

## 索引

首先可以忘掉的是索引。Pandas 的 DataFrame 总是有一个索引，有时甚至是一个多级索引。许多 DataFrame 只有一个范围索引，包括我们的 `animals_pd` DataFrame：

```
animals_pd.index
```

```
RangeIndex(start=0, stop=10, step=1)
```

某些方法，包括聚合操作，会改变索引：

```
animals_agg_pd = animals_pd.groupby(["class", "status"])[["weight"]].mean()
animals_agg_pd
```

```
 weight
class  status
bird   least concern       2.000000
mammal endangered       8000.000000
       least concern     156.666667
       near threatened          NaN
       vulnerable        410.000000
```

你可以验证，前面的代码片段创建了一个基于 `class` 和 `status` 列的多级索引：

```
animals_agg_pd.index
```

```
MultiIndex([(  'bird',   'least concern'),
            ('mammal',      'endangered'),
            ('mammal',   'least concern'),
            ('mammal', 'near threatened'),
            ('mammal',      'vulnerable')],
           names=['class', 'status'])
```

因为许多用户觉得索引难以处理，所以他们想摆脱它。你可以向 `df.groupby()` 传递 `as_index=False` 来避免这种行为，但你可能已经不止一次使用 `df.reset_index()` 方法将索引或多级索引转换为列：

```
animals_agg_pd.reset_index()
```

```
 class           status       weight
0    bird    least concern     2.000000
1  mammal       endangered  8000.000000
2  mammal    least concern   156.666667
3  mammal  near threatened          NaN
4  mammal       vulnerable   410.000000
```

Polars 的 DataFrame 没有索引，更不用说多级索引——只有列。以下是 Polars 中相同聚合操作的输出（暂时不用担心语法）：

```
animals_pl.group_by(["class", "status"]).agg(pl.col("weight").mean())
```

```
shape: (6, 3)
┌────────┬─────────────────┬────────────┐
│ class  │ status          │ weight     │
│ ---    │ ---             │ ---        │
│ str    │ str             │ f64        │
╞════════╪═════════════════╪════════════╡
│ mammal │ least concern   │ 156.666667 │
│ bird   │ least concern   │ 2.0        │
│ mammal │ endangered      │ 8000.0     │
│ mammal │ near threatened │ null       │
│ mammal │ vulnerable      │ 410.0      │
│ fish   │                 │ 90.0       │
└────────┴─────────────────┴────────────┘
```

注意，Polars 包含了 `fish` 类的一行，而 Pandas 没有。我们稍后会回到这一点。

没有索引意味着以下 Pandas DataFrame 方法在 Polars 中没有等价物：`df.align()`、`df.droplevel()`、`df.reindex()`、`df.rename_axis()`、`df.reset_index()`、`df.set_axis()`、`df.set_index()`、`df.sort_index()`、`df.stack()`、`df.swapaxis()`、`df.swaplevel()` 和 `df.unstack()`。

##### 轴

第二个可以忘掉的概念是轴。Pandas 的 DataFrame 有两个轴：行和列。

许多 Pandas DataFrame 方法可以在行或列上操作，包括 `df.drop()`、`df.dropna()`、`df.filter()`、`df.rename()`、`df.shift()`、`df.sort_index()` 和 `df.sort_values()`。这些方法接受 `axis` 参数，其默认值为“0”或“行”。忘记指定轴的情况并不少见，这可能导致错误，例如尝试删除 `weight` 列时：

```
animals_pd.drop("weight")
```

```
KeyError: "['weight'] not found in axis"
```

Pandas 假设你想删除索引值为“weight”的行。要操作列，你需要指定 `axis=1` 或 `axis="columns"`。或者，你有时可以使用关键字参数 `columns`（就像我们在本章开头删除三列时所做的那样）。因此，要实际删除 `weight` 列，你可以这样做：

```
animals_pd.drop("weight", axis=1)
```

```
 animal   class  lifespan           status
0     dolphin  mammal        40    least concern
1        duck    bird         8    least concern
2    elephant  mammal        60       endangered
3        ibis    bird        16    least concern
4      impala  mammal        12    least concern
5        kudu  mammal        15    least concern
6     narwhal  mammal        40  near threatened
7       panda  mammal        20       vulnerable
8  polar bear  mammal        25       vulnerable
9         ray    fish        20              NaN
```

当然，Polars 的 DataFrame 也有行和列，只是你不必担心指定要在哪个轴上操作。Polars 的方法总是操作列（如 `df.drop()` 和 `df.rename()`）或行（如 `df.filter()`、`df.sort()` 和 `df.drop_nulls()`）。

##### 索引与切片

Pandas 代码通常包含许多 `df[]` 形式的方括号。这些方括号允许你对行和列进行索引和切片。它们用于选择列、切片行、过滤行、创建新列、更新现有列以及提取值。

例如，选择 `animal` 和 `class` 列：

```
animals_pd[["animal", "class"]]
```

```
 animal   class
0     dolphin  mammal
1        duck    bird
2    elephant  mammal
3        ibis    bird
4      impala  mammal
5        kudu  mammal
6     narwhal  mammal
7       panda  mammal
8  polar bear  mammal
9         ray    fish
```

或者只保留濒危的动物：

```
animals_pd[animals_pd["status"] == "endangered"]
```

```
 animal   class  lifespan      status  weight
2  elephant  mammal        60  endangered  8000.0
```



或者显示 DataFrame 的前三行：

```
animals_pd[:3]
```

```
 animal   class  lifespan         status  weight
0   dolphin  mammal        40  least concern   150.0
1      duck    bird         8  least concern     3.0
2  elephant  mammal        60     endangered  8000.0
```

或者更新现有列：

```
animals_pd["weight"] = animals_pd["weight"] * 1000
```

在 Pandas 中，方括号前也可以加上属性：

*   使用 `df.at[]` 通过标签访问行/列对的单个值。

*   使用 `df.iat[]` 通过整数位置访问行/列对的单个值。

*   使用 `df.loc[]` 通过标签访问一组行和列。

*   使用 `df.iloc[]` 通过整数位置访问一组行和列。

除了这些不同形式的方括号，Pandas 还有 `df.xs()`、`df.get()` 和 `df.filter()` 等方法。访问行和列的方式之多，加上其灵活性和功能重叠，可能会让人不知所措。

Polars 则完全没有这些。嗯，它确实支持基本形式的方括号，主要是为了兼容性。在 Polars 中的一般规则是：不要使用方括号。Polars 提供了特定的方法来完成同样的事情。这不仅使你的代码更具可读性，还允许 Polars 在你使用惰性模式时优化你的计算（你将在第 5 章中了解这一点）。

###### 别用那些方括号

如前所述，Polars 中的一般规则是避免使用方括号。这个规则的例外情况是，当你想对某些行或列进行一次性检查时，方括号很有用。

例如，在第 16 章中，我们使用切片来方便地打印宽 DataFrame 的所有列：

```
print(trips[:, :4])
print(trips[:, 4:7])
print(trips[:, 7:11])
print(trips[:, 11:])
```

除此之外，在你的 Polars 代码中没有理由使用方括号。

索引的另一个影响是，在 Pandas 中，列赋值会根据 DataFrame 的现有索引自动对齐。例如，以下列：

```
animals_pd["weight"]
```

```
0     150.0
1       3.0
2    8000.0
3       1.0
4      70.0
5     250.0
6       NaN
7     100.0
8     720.0
9      90.0
Name: weight, dtype: float64
```

现在，如果你想对这个列的值进行排序并放回原始 DataFrame，你可以这样做：

```
animals_pd["weight"] = animals_pd["weight"].sort_values()
```

然而，因为这些新值是根据现有索引对齐的，即使运行了昂贵的排序操作，原始 DataFrame 也不会改变：

```
animals_pd["weight"]
```

```
0     150.0
1       3.0
2    8000.0
3       1.0
4      70.0
5     250.0
6       NaN
7     100.0
8     720.0
9      90.0
Name: weight, dtype: float64
```

这是索引的一个意想不到的副作用。

##### 即时性

使用 Pandas 时，每个操作都是即时的，并且许多操作是原地进行的。*即时*意味着每个操作都会立即执行。*原地*意味着操作不会返回一个新的 DataFrame，而是修改现有的 DataFrame。你之前已经看到了一个例子，当时我们更新了 `weight` 列。

在 Polars 中，默认情况下没有操作是原地进行的。^(3)

除了即时模式，Polars 还支持惰性查询。使用惰性查询，你从一个 `LazyFrame`（而不是 `DataFrame`）开始，指定你想要执行的所有操作，然后以 `lf.collect()` 调用结束。Polars 随后会优化查询并执行它。

这里有一个例子，我们指定一个惰性查询，读取 CSV 文件 *data/animals.csv*，计算每个类别的平均体重，然后只保留类别等于“哺乳动物”的行：

```
lazy_query = (
    pl.scan_csv("data/animals.csv")
    .group_by("class")
    .agg(pl.col("weight").mean())
    .filter(pl.col("class") == "mammal")
)
```

`pl.scan_csv()` 函数不会立即读取文件。

你可以通过显示*查询计划*来了解底层发生了什么。查询计划包含执行查询时将运行的计算步骤。它是从下往上读的。我们将在第 18 章中详细解释查询计划，因为它需要更多关于 Polars 工作原理的知识。与此同时，我们将展示 Polars 的一个巨大优势：它的优化器。

这是未优化的（朴素的）查询计划：

```
lazy_query.show_graph(optimized=False)
```

![ppdg 0303](img/ppdg_0303.png)

###### 图 3-3. 朴素查询计划

这是优化后的查询计划：

```
lazy_query.show_graph()
```

![ppdg 0304](img/ppdg_0304.png)

###### 图 3-4. 优化后的查询计划

Polars 识别出在聚合之前进行过滤更快。读取文件的步骤已经包含了过滤。这节省了时间，原因有二。首先，它只读取必要的数据。其次，后续步骤只需要处理你实际需要的数据。使用 `lf.collect()` 方法，我们实例化 DataFrame：

```
lazy_query.collect()
```

```
shape: (1, 2)
┌────────┬─────────────┐
│ class  │ weight      │
│ ---    │ ---         │
│ str    │ f64         │
╞════════╪═════════════╡
│ mammal │ 1548.333333 │
└────────┴─────────────┘
```

你将在第 5 章中了解更多关于惰性 API 的知识。在如此小的数据集上使用惰性 API 并不能充分体现其优势，但它传达了要点。即使你不使用惰性 API，你的 Polars 代码也会看起来很相似，有许多方法，并且（希望）没有方括号。

##### 宽松性

你需要忘记的最后一个概念是 Pandas 的宽松性。换句话说，要习惯 Polars 的严格性。

这与其说是一个单一的概念，不如说是各种属性的集合。以下是一个不完整的列表：

*   Pandas 允许你在处理日期和时间时使用日期字符串。在 Polars 中，你必须使用 Python 的 `datetime` 数据类型，或 Polars 自己的 Date 或 Datetime 数据类型。你将在第 12 章中全面了解这些数据类型。

*   Pandas 允许列名是字符串以外的其他数据类型。在 Polars 中，只允许使用字符串名称。

*   Pandas 有许多显示或处理缺失值的方法：`None`、`NaN`、`NA`、`<NA>`、`NaT` 和 `np.nan`，这也取决于数据类型。Polars 区分缺失值（`null`）和无效数字（`NaN`，代表“非数字”），并且无论数据类型如何，这些都以相同的方式适用。

*   因此，当引入缺失值时，Pandas 会将整数列转换为浮点数（尽管新的 Arrow 数据类型不会发生这种情况）。这是因为整数数据类型不能包含缺失值。Polars 不会这样做，因为它支持所有数据类型中的缺失值。

*   在聚合时，Pandas 会静默地丢弃包含缺失值的行（参见上面的聚合示例）。Polars 会保留所有组。

*   在 Pandas 中，即使列实际上是字符串和浮点数，列也可能回退到 Object 数据类型。Polars 永远不会回退到通用的 Python 对象。

*   在 Pandas 中，你可以将布尔 Series 与整数进行比较。在 Polars 中，你只能将布尔 Series 与布尔值（和布尔 Series）进行比较。

*   在 Pandas 中，你可以有多个同名的列。在 Polars 中，列名必须是唯一的。

*   在 Pandas 中，当只传递一个值时，`df.loc[]` 等方法和属性返回的是 Series 而不是 DataFrame（除非有多个同名的列，这种情况下它*确实*返回 DataFrame）。Polars 返回一个包含一行的 DataFrame。

*   在 Pandas 中，`df.sum(axis=0)` 返回一个 Series。在 Polars 中，相同的操作返回一个包含一行的 DataFrame。



正如你将在本书中学到的，这种严格性会为你带来很多回报，例如快速反馈查询是否会失败、保证结果正确以及许多优化。简而言之：我们认为，Polars 更严格是一个特性，而非缺陷。

#### 需要忘记的语法

一旦你成功忘掉了这些概念，剩下的就是一些小事，比如函数、方法和参数的不同命名。忘记 Pandas 语法（在必要时）可能相当恼人，但通常文档足以快速解决这类问题。

#### 翻译中的迷失

你可能会想通过逐行检查，将现有的 Pandas 代码翻译成 Polars。这就像将荷兰语表达逐字翻译成英语，这*于事无补*。^(4) 换句话说，这通常不是一个好主意。原因是你最终得到的代码可能不地道，或者更糟，性能不佳。

##### 常见操作对比

在接下来的几节中，我们将探讨常见的 DataFrame 操作，并比较它们在 Pandas 和 Polars 中的实现方式。这个列表并不完整，但它应该能让你了解这两个包处理事情的不同方式。我们还将突出显示输出中的任何差异。

###### 移除重复值

让我们移除行，使 `class` 列只包含唯一值。使用 Pandas：

```
animals_pd.drop_duplicates(subset="class")
```

```
 animal   class  lifespan         status  weight
0  dolphin  mammal        40  least concern   150.0
1     duck    bird         8  least concern     3.0
9      ray    fish        20            NaN    90.0
```

使用 Polars：

```
animals_pl.unique(subset="class")
```

```
shape: (3, 5)
┌─────────┬────────┬──────────┬───────────────┬────────┐
│ animal  │ class  │ lifespan │ status        │ weight │
│ ---     │ ---    │ ---      │ ---           │ ---    │
│ str     │ str    │ i64      │ str           │ i64    │
╞═════════╪════════╪══════════╪═══════════════╪════════╡
│ dolphin │ mammal │ 40       │ least concern │ 150    │
│ duck    │ bird   │ 8        │ least concern │ 3      │
│ ray     │ fish   │ 20       │               │ 90     │
└─────────┴────────┴──────────┴───────────────┴────────┘
```

注意方法名的不同：Pandas 使用 `df.drop_duplicates()`，而 Polars 使用 `df.unique()`。

还要注意 Polars 不保持行的顺序（`ray` 出现在 `duck` 之前）。这是因为 Polars 并行运行查询，由于执行时间的原因可能会重新排序。你可以通过指定 `maintain_order=True` 来改变这一点，但这运行起来开销更大。

###### 移除缺失值

让我们移除 `weight` 缺失的任何行。使用 Pandas：

```
animals_pd.dropna(subset="weight")
```

```
 animal   class  lifespan         status  weight
0     dolphin  mammal        40  least concern   150.0
1        duck    bird         8  least concern     3.0
2    elephant  mammal        60     endangered  8000.0
3        ibis    bird        16  least concern     1.0
4      impala  mammal        12  least concern    70.0
5        kudu  mammal        15  least concern   250.0
7       panda  mammal        20     vulnerable   100.0
8  polar bear  mammal        25     vulnerable   720.0
9         ray    fish        20            NaN    90.0
```

使用 Polars：

```
animals_pl.drop_nulls(subset="weight")
```

```
shape: (9, 5)
┌────────────┬────────┬──────────┬───────────────┬────────┐
│ animal     │ class  │ lifespan │ status        │ weight │
│ ---        │ ---    │ ---      │ ---           │ ---    │
│ str        │ str    │ i64      │ str           │ i64    │
╞════════════╪════════╪══════════╪═══════════════╪════════╡
│ dolphin    │ mammal │ 40       │ least concern │ 150    │
│ duck       │ bird   │ 8        │ least concern │ 3      │
│ elephant   │ mammal │ 60       │ endangered    │ 8000   │
│ ibis       │ bird   │ 16       │ least concern │ 1      │
│ impala     │ mammal │ 12       │ least concern │ 70     │
│ kudu       │ mammal │ 15       │ least concern │ 250    │
│ panda      │ mammal │ 20       │ vulnerable    │ 100    │
│ polar bear │ mammal │ 25       │ vulnerable    │ 720    │
│ ray        │ fish   │ 20       │               │ 90     │
└────────────┴────────┴──────────┴───────────────┴────────┘
```

注意方法名的不同：`pd.df.dropna()` 与 `pl.df.drop_nulls()`。

###### 排序行

让我们根据 `weight` 列按降序（最重的动物在前）对 DataFrame 进行排序。在 Pandas 中：

```
animals_pd.sort_values("weight", ascending=False)
```

```
 animal   class  lifespan           status  weight
2    elephant  mammal        60       endangered  8000.0
8  polar bear  mammal        25       vulnerable   720.0
5        kudu  mammal        15    least concern   250.0
0     dolphin  mammal        40    least concern   150.0
7       panda  mammal        20       vulnerable   100.0
9         ray    fish        20              NaN    90.0
4      impala  mammal        12    least concern    70.0
1        duck    bird         8    least concern     3.0
3        ibis    bird        16    least concern     1.0
6     narwhal  mammal        40  near threatened     NaN
```

在 Polars 中：

```
animals_pl.sort("weight", descending=True)
```

```
shape: (10, 5)
┌────────────┬────────┬──────────┬─────────────────┬────────┐
│ animal     │ class  │ lifespan │ status          │ weight │
│ ---        │ ---    │ ---      │ ---             │ ---    │
│ str        │ str    │ i64      │ str             │ i64    │
╞════════════╪════════╪══════════╪═════════════════╪════════╡
│ narwhal    │ mammal │ 40       │ near threatened │ null   │
│ elephant   │ mammal │ 60       │ endangered      │ 8000   │
│ polar bear │ mammal │ 25       │ vulnerable      │ 720    │
│ kudu       │ mammal │ 15       │ least concern   │ 250    │
│ dolphin    │ mammal │ 40       │ least concern   │ 150    │
│ panda      │ mammal │ 20       │ vulnerable      │ 100    │
│ ray        │ fish   │ 20       │                 │ 90     │
│ impala     │ mammal │ 12       │ least concern   │ 70     │
│ duck       │ bird   │ 8        │ least concern   │ 3      │
│ ibis       │ bird   │ 16       │ least concern   │ 1      │
└────────────┴────────┴──────────┴─────────────────┴────────┘
```

注意方法名的不同，`df.sort_values()` 与 `df.sort()`，以及用于反转排序顺序的参数：`ascending=False` 与 `descending=True`。此外，Pandas 将缺失值放在最后，而 Polars 将它们放在最前。这可以通过指定 `nulls_last=True` 来改变。

###### 转换现有列

让我们将 `lifespan` 列的数据类型从整数转换为浮点数。使用 Pandas：

```
animals_pd.assign(lifespan=animals_pd["lifespan"].astype(float))
```

```
 animal   class  lifespan           status  weight
0     dolphin  mammal      40.0    least concern   150.0
1        duck    bird       8.0    least concern     3.0
2    elephant  mammal      60.0       endangered  8000.0
3        ibis    bird      16.0    least concern     1.0
4      impala  mammal      12.0    least concern    70.0
5        kudu  mammal      15.0    least concern   250.0
6     narwhal  mammal      40.0  near threatened     NaN
7       panda  mammal      20.0       vulnerable   100.0
8  polar bear  mammal      25.0       vulnerable   720.0
9         ray    fish      20.0              NaN    90.0
```

实际上，大多数 Pandas 代码通过赋值（`=`）直接更改列，而不是使用 `df.assign()` 方法。

使用 Polars：

```
animals_pl.with_columns(pl.col("lifespan").cast(pl.Float64))
```



```
shape: (10, 5)
┌────────────┬────────┬──────────┬─────────────────┬────────┐
│ animal     │ class  │ lifespan │ status          │ weight │
│ ---        │ ---    │ ---      │ ---             │ ---    │
│ str        │ str    │ f64      │ str             │ i64    │
╞════════════╪════════╪══════════╪═════════════════╪════════╡
│ dolphin    │ mammal │ 40.0     │ least concern   │ 150    │
│ duck       │ bird   │ 8.0      │ least concern   │ 3      │
│ elephant   │ mammal │ 60.0     │ endangered      │ 8000   │
│ ibis       │ bird   │ 16.0     │ least concern   │ 1      │
│ impala     │ mammal │ 12.0     │ least concern   │ 70     │
│ kudu       │ mammal │ 15.0     │ least concern   │ 250    │
│ narwhal    │ mammal │ 40.0     │ near threatened │ null   │
│ panda      │ mammal │ 20.0     │ vulnerable      │ 100    │
│ polar bear │ mammal │ 25.0     │ vulnerable      │ 720    │
│ ray        │ fish   │ 20.0     │                 │ 90     │
└────────────┴────────┴──────────┴─────────────────┴────────┘
```

Polars 使用 `pl.col()` 函数来创建表达式。表达式是 Polars 中的一个重要主题，你将在第三部分，“表达式”中全面学习它们。

###### 聚合行

让我们按 `class` 和 `status` 列对行进行聚合，然后计算每组的平均体重。你已经见过这个例子了，但值得重复一遍。使用 Pandas：

```python
animals_pd.groupby(["class", "status"])[["weight"]].mean()
```

```
 weight
class  status
bird   least concern       2.000000
mammal endangered       8000.000000
       least concern     156.666667
       near threatened          NaN
       vulnerable        410.000000
```

而使用 Polars：

```python
animals_pl.group_by("class", "status").agg(pl.col("weight").mean())
```

```
shape: (6, 3)
┌────────┬─────────────────┬────────────┐
│ class  │ status          │ weight     │
│ ---    │ ---             │ ---        │
│ str    │ str             │ f64        │
╞════════╪═════════════════╪════════════╡
│ mammal │ least concern   │ 156.666667 │
│ bird   │ least concern   │ 2.0        │
│ mammal │ endangered      │ 8000.0     │
│ mammal │ near threatened │ null       │
│ mammal │ vulnerable      │ 410.0      │
│ fish   │                 │ 90.0       │
└────────┴─────────────────┴────────────┘
```

方法名略有不同：Pandas 使用 `df.groupby()`，而 Polars 使用 `df.group_by()`（注意下划线）。Pandas 基于 `class` 和 `status` 列创建 MultiIndex，而 Polars 则将它们保留为普通列。同样，Polars 在 `df.GroupBy.agg()` 方法内部使用表达式。这恰好允许你构建自己的复杂聚合，而 Pandas 则限于一组预定义的聚合函数：（`min`、`max`、`first`、`mean`、`std` 以及其他少数几个）。你将在第 13 章中全面学习 Polars 中的聚合。

#### 与 Pandas 互转

幸运的是，在 Pandas 和 Polars 之间切换非常容易。探索 Polars 能否为你的用例带来价值的最简单方法，是用 Polars 替换数据处理流程中的一部分，并对其可能带来的性能差异进行基准测试。当你从 Pandas DataFrame 转向 Polars 时，操作如下：

```python
animals_pl = pl.DataFrame(animals_pd)

animals_pl
```

```
shape: (10, 5)
┌────────────┬────────┬──────────┬─────────────────┬────────┐
│ animal     │ class  │ lifespan │ status          │ weight │
│ ---        │ ---    │ ---      │ ---             │ ---    │
│ str        │ str    │ i64      │ str             │ f64    │
╞════════════╪════════╪══════════╪═════════════════╪════════╡
│ dolphin    │ mammal │ 40       │ least concern   │ 150.0  │
│ duck       │ bird   │ 8        │ least concern   │ 3.0    │
│ elephant   │ mammal │ 60       │ endangered      │ 8000.0 │
│ ibis       │ bird   │ 16       │ least concern   │ 1.0    │
│ impala     │ mammal │ 12       │ least concern   │ 70.0   │
│ kudu       │ mammal │ 15       │ least concern   │ 250.0  │
│ narwhal    │ mammal │ 40       │ near threatened │ null   │
│ panda      │ mammal │ 20       │ vulnerable      │ 100.0  │
│ polar bear │ mammal │ 25       │ vulnerable      │ 720.0  │
│ ray        │ fish   │ 20       │ null            │ 90.0   │
└────────────┴────────┴──────────┴─────────────────┴────────┘
```

这使你能够开始使用 Polars 处理 DataFrame。当你想转回 Pandas 时，可以运行以下代码：

```python
there_and_back_again_df = animals_pl.to_pandas()

there_and_back_again_df
```

```
 animal   class  lifespan           status  weight
0     dolphin  mammal        40    least concern   150.0
1        duck    bird         8    least concern     3.0
2    elephant  mammal        60       endangered  8000.0
3        ibis    bird        16    least concern     1.0
4      impala  mammal        12    least concern    70.0
5        kudu  mammal        15    least concern   250.0
6     narwhal  mammal        40  near threatened     NaN
7       panda  mammal        20       vulnerable   100.0
8  polar bear  mammal        25       vulnerable   720.0
9         ray    fish        20             None    90.0
```

这使你能够随时轻松地在 DataFrame 包之间切换。

### 要点总结

在本章中，我们探讨了 Pandas 和 Polars 之间的异同。关键要点如下：

*   没有 Pandas，可能就不会有 Polars。

*   从高层次来看，Pandas 和 Polars 有一些共同点。

*   从外观上看，Polars DataFrame 与 Pandas DataFrame 非常相似，但包含了诸如形状和列数据类型等有用信息。

*   你可以忘记一些 Pandas 特有的概念，例如索引、轴、索引、切片、急切执行和惰性执行。

*   许多方法和参数的名称不同，这可能会令人困惑甚至沮丧。

*   对于某些操作，输出也可能略有不同。

*   在 Pandas DataFrame 和 Polars DataFrame 之间切换很容易。

我们意识到，要求你忘记关于 Pandas 的知识是一个大胆的请求。我们将在本书的剩余部分通过展示 Polars 的易用性和优雅性来弥补这一点。

^(1) Pandas 通常被风格化为“pandas”，使用小写的“p”。然而，在本书中，我们使用大写的“P”来书写它，以使其与 Polars 区分开来。

^(2) 正如本书标题所示，我们专注于 Python Polars。从技术上讲，Polars 是用 Rust 编写的，并为 Python、R、JavaScript 和 Julia 提供了绑定。

^(3) 在 Polars 中，只有少数操作是原地执行的，例如 `Series.extend()`，或者如果你指定 `in_place=True`，`df.hstack()` 和 `df.shrink_to_fit()`。

^(4) *That puts no sods on the on the dike* 是荷兰语表达式 “Dat zet geen zoden aan de dijk.” 的直译。这意味着某事不够充分或无助于解决问题。

## 第二部分. 形式

### 第 4 章. 数据结构与数据类型

既然你已经得到了正式的介绍，现在是时候专注于 Polars 的工作原理了。

数据有各种各样的形状和大小，所有这些都需要存储在适当的结构中才能进行处理。为了容纳你将要处理的所有数据，Polars 实现了 Arrow 内存规范，该规范提供了大量的数据类型。

在本章中，你将学习：

*   Polars 用于存储数据的结构

*   可用的不同数据类型

*   一些不那么直接的数据类型

让我们开始学习 Polars 的美妙旅程吧。

#### Series、DataFrame 和 LazyFrame

Polars 将其所有数据存储在 *Series* 或 *DataFrame* 中。



Series（序列）是一种一维数据结构，用于保存一系列值。Series 中的所有值都具有相同的数据类型，例如整数、浮点数或字符串。Series *可以*独立存在，但它们最常被用作 DataFrame 中的列。

以下是一个 Series 的示例：

```
sales_series = pl.Series("sales", [150.00, 300.00, 250.00])

sales_series
```

```
shape: (3,)
Series: 'sales' [f64]
[
	150.0
	300.0
	250.0
]
```

DataFrame（数据框）是一种二维数据结构，以表格形式组织数据，包含行和列。在内部，它被表示为一组 Series 的集合，每个 Series 具有相同的长度。要深入了解 Series 和 DataFrame 的内部工作原理，请参阅第 18 章。

以下是一个 DataFrame 的示例，其中包含了你刚刚创建的 Series：

```
sales_df = pl.DataFrame(
    {
        "sales": sales_series,
        "customer_id": [24, 25, 26],
    }
)

sales_df
```

```
shape: (3, 2)
┌───────┬─────────────┐
│ sales │ customer_id │
│ ---   │ ---         │
│ f64   │ i64         │
╞═══════╪═════════════╡
│ 150.0 │ 24          │
│ 300.0 │ 25          │
│ 250.0 │ 26          │
└───────┴─────────────┘
```

*LazyFrame*（惰性数据框）类似于 DataFrame，但不保存数据^(1)。DataFrame 直接将数据存储在内存中，而 LazyFrame 只包含读取和处理数据的指令。对 LazyFrame 应用的任何读取操作或转换都不会立即执行；相反，它们会被延迟到需要时才执行，因此得名“惰性”求值。在求值之前，LazyFrame 始终是生成 DataFrame 的蓝图——一个表示计算步骤的查询图。这个查询图使优化器能够改进和优化计划的计算，确保在最终求值时高效执行。

以下是一个 LazyFrame 的示例：

```
lazy_df = pl.scan_csv("data/fruit.csv").with_columns(
    is_heavy=pl.col("weight") > 200
)

lazy_df.show_graph()
```

![ppdg 0401](img/ppdg_0401.png)

##### 图 4-1\. LazyFrame 查询图

一旦你使用`lf.collect()`之类的方法执行它，这个蓝图就会变成一个 DataFrame。

我们将在第 5 章中深入探讨这两种即时 API 和惰性 API 的用法。

#### 数据类型

为了高效地存储数据，Polars 实现了 Apache Arrow 内存规范。在第 18 章中，你可以阅读更多关于 Arrow 是什么以及它如何工作的内容。简而言之，Arrow 是一种用于扁平和分层数据的列式内存格式，其组织方式旨在支持在现代硬件（如 CPU 和 GPU）上进行高效的分析操作。这意味着 Polars 以一种允许在处理数据时获得最佳性能的方式来存储你的数据。

Polars 实现了表 4-1 中所示的数据类型。其中大部分基于 Arrow 规范定义的数据类型。^(2) 一些数据类型以不同的位大小多次出现。这允许你使用更小的内存占用空间来存储适合其范围内的数据。

表 4-1\. Polars 中可用的数据类型

| 分组 | 类型 | 详情 | 范围 |
| --- | --- | --- | --- |
|  | DataType | 所有 Polars 数据类型的基类。 |  |
| 数值型 | Decimal | 带有可选精度和非负标度的 128 位十进制类型。 | 可以精确表示 38 位有效数字 |
|  | Float32 | 32 位浮点类型。 | -3.4e+38 到 3.4e+38 |
|  | Float64 | 64 位浮点类型。 | -1.7e+308 到 1.7e+308 |
|  | Int8 | 8 位有符号整数类型。 | -128 到 128 |
|  | Int16 | 16 位有符号整数类型。 | -32,768 到 32,767 |
|  | Int32 | 32 位有符号整数类型。 | -2,147,483,648 到 2,147,483,647 |
|  | Int64 | 64 位有符号整数类型。 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
|  | UInt8 | 8 位无符号整数类型。 | 0 到 255 |
|  | UInt16 | 16 位无符号整数类型。 | 0 到 65,535 |
|  | UInt32 | 32 位无符号整数类型。 | 0 到 4,294,967,295 |
|  | UInt64 | 64 位无符号整数类型。 | 0 到 1.8446744e+19 |
| 时间型 | Date | 日历日期类型。使用 Arrow 的 date32 数据类型，它表示自 UNIX 纪元 1970-01-01 以来的天数，类型为 int32。 | -5877641-06-24 到 5879610-09-09 |
|  | Datetime | 日历日期和时间类型。使用 int64 编码的精确时间戳，自 UNIX 纪元起。默认单位为微秒。 |  |
|  | Duration | 时间持续时间/增量类型。 |  |
|  | Time | 一天中的时间类型。 |  |
| 嵌套型 | Array | 固定长度列表类型。 |  |
|  | List | 可变长度列表类型。 |  |
|  | Struct | 结构体类型。 |  |
| 字符串型 | String | 可变长度的 UTF-8 编码字符串类型。 |  |
|  | Categorical | 一组字符串的分类编码。如果 Series 包含少量唯一字符串，可以实现更高效的内存使用。 |  |
|  | Enum | 一组固定字符串的分类编码。类别必须事先已知并定义。 |  |
| 其他 | Boolean | 占用 1 位空间的布尔类型。 | True 或 False |
|  | Binary | 具有可变长度字节的二进制类型。 |  |
|  | Null | 表示 Null / None 值的类型。 |  |
|  | Object | 用于包装任意 Python 对象的类型。 |  |
|  | Unknown^(a) | 表示无法静态确定的数据类型值的类型。 |  |
| ^(a) 文档列出了 Unknown 数据类型。此数据类型仅在内部用作占位符，不应在你的代码中使用。 |  |  |  |

#### 对象“偷渡者”

有时你需要将任意 Python 对象添加到 DataFrame 中。例如，你想在一列中存储多个机器学习模型。在这种情况下，你可以使用 Object 数据类型。

缺点是这些数据无法使用常规函数进行处理。此外，由于 Polars 不会使用 Python 来查看数据代表什么，因此不会使用任何优化。结果，Object 列可以被视为 DataFrame 中的“乘客”，它在连接操作等过程中被传递，但不参与优化计算。

当数据可以由另一种数据类型表示时，通常不鼓励使用 Object，但它可能存在一些用例。

##### 嵌套数据类型

Polars 有三种嵌套数据类型：Array、List 和 Struct。这些数据类型使 Polars 能够在 DataFrame 内高效地管理复杂的数据结构。Array 类型表示固定大小的集合，其中每个元素保存相同的数据类型，通常用于紧凑存储和可预测的索引。List 类型更灵活，允许每行内有可变长度的集合。最后，Struct 类型允许用户将相关字段作为单个实体进行存储和访问，在一列中封装多个命名字段。

Array 是相同数据类型元素的集合。在 Series 中，每个 Array 必须具有相同的形状。形状可以是任何维度。例如，要存储大小为 640x480 的 RGB 图像的像素，你需要使用三个维度。你可以如下指定 Array 数据的内部数据类型和形状：

```
coordinates = pl.DataFrame(
    [
        pl.Series("point_2d", [[1, 3], [2, 5]]),
        pl.Series("point_3d", [[1, 7, 3], [8, 1, 0]]),
    ],
    schema={
        "point_2d": pl.Array(shape=2, inner=pl.Int64),
        "point_3d": pl.Array(shape=3, inner=pl.Int64),
    },
)

coordinates
```

```
shape: (2, 2)
┌───────────────┬───────────────┐
│ point_2d      │ point_3d      │
│ ---           │ ---           │
│ array[i64, 2] │ array[i64, 3] │
╞═══════════════╪═══════════════╡
│ [1, 3]        │ [1, 7, 3]     │
│ [2, 5]        │ [8, 1, 0]     │
└───────────────┴───────────────┘
```



`List`（列表）与`Array`（数组）类似，都是相同数据类型的元素集合。但与`Array`不同的是，`List`的每一行长度可以不同。请注意，它与 Python 的`list`不同，后者可以包含多种数据类型。通过将数据类型设为`Object`，可以在`Series`中存储 Python 列表。`List`接受的唯一参数是其包含的数据类型。

以下是如何创建一个包含两个`List`列的`DataFrame`。由于我们没有像前一个示例那样指定模式，内部数据类型是从数据中推断出来的：

```
weather_readings = pl.DataFrame(
    {
        "temperature": [[72.5, 75.0, 77.3], [68.0, 70.2]],
        "wind_speed": [[15, 20], [10, 12, 14, 16]],
    }
)

weather_readings
```

```
shape: (2, 2)
┌────────────────────┬────────────────┐
│ temperature        │ wind_speed     │
│ ---                │ ---            │
│ list[f64]          │ list[i64]      │
╞════════════════════╪════════════════╡
│ [72.5, 75.0, 77.3] │ [15, 20]       │
│ [68.0, 70.2]       │ [10, 12, … 16] │
└────────────────────┴────────────────┘
```

最后是`Struct`（结构体）数据类型。`Struct`通常用于同时处理多个`Series`。以下示例展示了如何使用 Python 字典创建`Struct`：

```
rating_series = pl.Series(
    "ratings",
    [
        {"Movie": "Cars", "Theatre": "NE", "Avg_Rating": 4.5},
        {"Movie": "Toy Story", "Theatre": "ME", "Avg_Rating": 4.9},
    ],
)
rating_series
```

```
shape: (2,)
Series: 'ratings' [struct[3]]
[
	{"Cars","NE",4.5}
	{"Toy Story","ME",4.9}
]
```

我们将在第 12 章中更详细地讨论如何使用`List`、`Array`和`Struct`数据类型。

##### 缺失值

在 Polars 中，缺失数据始终表示为`null`。这适用于*所有*数据类型，包括数值类型。^(3) 关于缺失值的信息存储在`Series`的元数据中。

此外，一个值是否缺失存储在其*有效性位图*中，这是一个位，如果值存在则设置为 1，如果缺失则设置为 0。这使你可以使用`df.null_count()`和`Expr.is_null()`等方法低成本地检查`Series`中有多少值缺失。

为了演示这一点，我们将创建一个包含一些缺失值的`DataFrame`：

```
missing_df = pl.DataFrame(
    {
        "value": [None, 2, 3, 4, None, None, 7, 8, 9, None],
    },
)
missing_df
```

```
shape: (10, 1)
┌───────┐
│ value │
│ ---   │
│ i64   │
╞═══════╡
│ null  │
│ 2     │
│ 3     │
│ 4     │
│ null  │
│ null  │
│ 7     │
│ 8     │
│ 9     │
│ null  │
└───────┘
```

你可以使用`Expr.fill_null()`方法填充缺失数据，该方法有四种调用方式：

1.  使用单个值

2.  使用填充策略

3.  使用表达式

4.  使用插值

##### 非数字但也不缺失

`NaN`（意为“非数字”）值在 Polars 中不被视为缺失数据。这些值用于`Float`数据类型，以表示运算结果不是数字。

因此，`NaN`值在`df.null_count()`或`Expr.fill_null()`等方法中不被计为`null`值。作为替代，使用`Expr.is_nan()`和`Expr.fill_nan()`来处理这些值。

以下示例展示了如何用单个值填充：

```
missing_df.with_columns(filled_with_single=pl.col("value").fill_null(-1))
```

```
shape: (10, 2)
┌───────┬────────────────────┐
│ value │ filled_with_single │
│ ---   │ ---                │
│ i64   │ i64                │
╞═══════╪════════════════════╡
│ null  │ -1                 │
│ 2     │ 2                  │
│ 3     │ 3                  │
│ 4     │ 4                  │
│ null  │ -1                 │
│ null  │ -1                 │
│ 7     │ 7                  │
│ 8     │ 8                  │
│ 9     │ 9                  │
│ null  │ -1                 │
└───────┴────────────────────┘
```

第二种方式是使用填充策略。*填充策略*允许你从以下列表中选择一种插补策略：

*   `forward`：用前一个非空值填充。

*   `backward`：用下一个非空值填充。

*   `min`：用`Series`的最小值填充。

*   `max`：用`Series`的最大值填充。

*   `mean`：用`Series`的平均值填充。请注意，此`mean`会被转换为`Series`的数据类型，对于整数，这意味着小数点后的部分会被截断。

*   `zero`：用 0 填充。

*   `one`：用 1 填充。

在下面的示例中，你将看到所有这些策略并列展示：

```
missing_df.with_columns(
    forward=pl.col("value").fill_null(strategy="forward"),
    backward=pl.col("value").fill_null(strategy="backward"),
    min=pl.col("value").fill_null(strategy="min"),
    max=pl.col("value").fill_null(strategy="max"),
    mean=pl.col("value").fill_null(strategy="mean"),
    zero=pl.col("value").fill_null(strategy="zero"),
    one=pl.col("value").fill_null(strategy="one"),
)
```

```
shape: (10, 8)
┌───────┬─────────┬──────────┬─────┬─────┬──────┬──────┬─────┐
│ value │ forward │ backward │ min │ max │ mean │ zero │ one │
│ ---   │ ---     │ ---      │ --- │ --- │ ---  │ ---  │ --- │
│ i64   │ i64     │ i64      │ i64 │ i64 │ i64  │ i64  │ i64 │
╞═══════╪═════════╪══════════╪═════╪═════╪══════╪══════╪═════╡
│ null  │ null    │ 2        │ 2   │ 9   │ 5    │ 0    │ 1   │
│ 2     │ 2       │ 2        │ 2   │ 2   │ 2    │ 2    │ 2   │
│ 3     │ 3       │ 3        │ 3   │ 3   │ 3    │ 3    │ 3   │
│ 4     │ 4       │ 4        │ 4   │ 4   │ 4    │ 4    │ 4   │
│ null  │ 4       │ 7        │ 2   │ 9   │ 5    │ 0    │ 1   │
│ null  │ 4       │ 7        │ 2   │ 9   │ 5    │ 0    │ 1   │
│ 7     │ 7       │ 7        │ 7   │ 7   │ 7    │ 7    │ 7   │
│ 8     │ 8       │ 8        │ 8   │ 8   │ 8    │ 8    │ 8   │
│ 9     │ 9       │ 9        │ 9   │ 9   │ 9    │ 9    │ 9   │
│ null  │ 9       │ null     │ 2   │ 9   │ 5    │ 0    │ 1   │
└───────┴─────────┴──────────┴─────┴─────┴──────┴──────┴─────┘
```

填充空值的第三种方式是使用表达式，如`pl.col("value").mean()`。表达式将在第 7 章中详细解释，但我们想至少展示一个示例，说明其工作原理：

```
missing_df.with_columns(
    expression_mean=pl.col("value").fill_null(pl.col("value").mean())
)
```

```
shape: (10, 2)
┌───────┬─────────────────┐
│ value │ expression_mean │
│ ---   │ ---             │
│ i64   │ f64             │
╞═══════╪═════════════════╡
│ null  │ 5.5             │
│ 2     │ 2.0             │
│ 3     │ 3.0             │
│ 4     │ 4.0             │
│ null  │ 5.5             │
│ null  │ 5.5             │
│ 7     │ 7.0             │
│ 8     │ 8.0             │
│ 9     │ 9.0             │
│ null  │ 5.5             │
└───────┴─────────────────┘
```

我们将在第 8 章中展示更多使用表达式填充空值的方法。填充空值的第四种也是最后一种方式是使用插值方法，如`df.interpolate()`：

```
missing_df.interpolate()
```

```
shape: (10, 1)
┌───────┐
│ value │
│ ---   │
│ f64   │
╞═══════╡
│ null  │
│ 2.0   │
│ 3.0   │
│ 4.0   │
│ 5.0   │
│ 6.0   │
│ 7.0   │
│ 8.0   │
│ 9.0   │
│ null  │
└───────┘
```

##### 数据类型转换

在某些情况下，你需要更改列或`Series`的数据类型。例如，你刚刚读取了一个 CSV 文件，其中有一列被错误地推断为`String`，而它应该是数值型。

为此，你可以使用`Expr.cast()`或`df.cast()`方法。

`Expr.cast()`方法将一列（技术上是一个表达式）的数据类型更改为作为参数提供的类型。以下示例展示了为什么拥有正确的数据类型很重要。




#### 数据类型与转换

```
string_df = pl.DataFrame({"id": ["10000", "20000", "30000"]})
print(string_df)
print(f"Estimated size: {string_df.estimated_size('b')} bytes")
```

```
shape: (3, 1)
┌───────┐
│ id    │
│ ---   │
│ str   │
╞═══════╡
│ 10000 │
│ 20000 │
│ 30000 │
└───────┘
Estimated size: 15 bytes
```

然而，你知道该列只包含数字数据类型，可以更高效地存储。更改数据类型如下所示：

```
int_df = string_df.select(pl.col("id").cast(pl.UInt16))
print(int_df)
print(f"Estimated size: {int_df.estimated_size('b')} bytes")
```

```
shape: (3, 1)
┌───────┐
│ id    │
│ ---   │
│ u16   │
╞═══════╡
│ 10000 │
│ 20000 │
│ 30000 │
└───────┘
Estimated size: 6 bytes
```

我们刚刚将内存使用量减少了 60%以上。使用最优的数据类型可以提供许多性能优势。

表 Table 4-1 显示了每种数据类型的范围（如果适用）。可以通过转换为仍适合数据的最小数据类型大小来优化内存使用。

在上面的示例中，你使用了表达式的 `Expr.cast()` 方法。你也可以在 DataFrame 上使用 `df.cast()` 方法。在这种情况下，你可以通过指定单个数据类型或列-类型对的字典来一次性转换多个 Series。键可以是列名或列选择器。以下是使用 `df.cast()` 方法的方式，首先将所有内容转换为一种数据类型：

```
data_types_df = pl.DataFrame(
    {
        "id": [10000, 20000, 30000],
        "value": [1.0, 2.0, 3.0],
        "value2": ["1", "2", "3"],
    }
)

data_types_df.cast(pl.UInt16)
```

```
shape: (3, 3)
┌───────┬───────┬────────┐
│ id    │ value │ value2 │
│ ---   │ ---   │ ---    │
│ u16   │ u16   │ u16    │
╞═══════╪═══════╪════════╡
│ 10000 │ 1     │ 1      │
│ 20000 │ 2     │ 2      │
│ 30000 │ 3     │ 3      │
└───────┴───────┴────────┘
```

或者使用字典，以不同方式转换某些 Series：

```
data_types_df.cast({"id": pl.UInt16, "value": pl.Float32, "value2": pl.UInt8})
```

```
shape: (3, 3)
┌───────┬───────┬────────┐
│ id    │ value │ value2 │
│ ---   │ ---   │ ---    │
│ u16   │ f32   │ u8     │
╞═══════╪═══════╪════════╡
│ 10000 │ 1.0   │ 1      │
│ 20000 │ 2.0   │ 2      │
│ 30000 │ 3.0   │ 3      │
└───────┴───────┴────────┘
```

你也可以将特定数据类型转换为其他类型。让我们将所有 `Float64` 值转换为 `Float32`，将所有 `String` 值转换为 `UInt8`：

```
data_types_df.cast({pl.Float64: pl.Float32, pl.String: pl.UInt8})
```

```
shape: (3, 3)
┌───────┬───────┬────────┐
│ id    │ value │ value2 │
│ ---   │ ---   │ ---    │
│ i64   │ f32   │ u8     │
╞═══════╪═══════╪════════╡
│ 10000 │ 1.0   │ 1      │
│ 20000 │ 2.0   │ 2      │
│ 30000 │ 3.0   │ 3      │
└───────┴───────┴────────┘
```

最后，你可以使用列选择器：

```
import polars.selectors as cs

data_types_df.cast({cs.numeric(): pl.UInt16})
```

```
shape: (3, 3)
┌───────┬───────┬────────┐
│ id    │ value │ value2 │
│ ---   │ ---   │ ---    │
│ u16   │ u16   │ str    │
╞═══════╪═══════╪════════╡
│ 10000 │ 1     │ 1      │
│ 20000 │ 2     │ 2      │
│ 30000 │ 3     │ 3      │
└───────┴───────┴────────┘
```

我们将在 Chapter 10 中更详细地探讨列选择器。

基本转换并不总是能神奇地工作。在某些情况下，需要使用特殊方法，因为没有额外知识就无法解析数据。其中一个例子是从字符串解析 `Datetime`。在 Chapter 12 中，你将了解允许进行这种更高级转换的方法。

#### 本章要点

在本章中，你学习了：

*   Polars 提供的用于处理数据的结构：`Series`、`DataFrame` 和 `LazyFrames`。

*   Polars 提供的不同数据类型用于数据存储。

*   某些数据类型提供其自身的特殊操作，例如文本、嵌套和时间数据类型。我们将在 Chapter 12 中更深入地探讨这些具体内容。

*   Polars 中处理缺失数据的方式。

*   使用 `Expr.cast()` 和 `df.cast()` 方法更改数据类型。

这些知识可用于填充我们的 `DataFrame`。在下一章中，你将深入了解 Polars 提供的不同 API 以处理这些数据。

^(1) 当你使用 `df.lazy()` 将 `DataFrame` 转换为惰性模式时，`LazyFrame` 可以保存数据。在这种情况下，源 `DataFrame` 存储在 `LazyFrame` 本身中。除此之外，`LazyFrame` 可以包含有关源数据的元数据，以允许优化器执行其魔法。

^(2) Polars 有时会偏离 Arrow 规范。例如，Polars 实现了自己的 `String` 数据类型以获得额外的性能提升。Arrow 也没有 `Object` 和 `Unknown` 数据类型。参见 [*https://arrow.apache.org/docs/python/api/datatypes.xhtml*](https://arrow.apache.org/docs/python/api/datatypes.xhtml)。

^(3) 除了 `Null` 数据类型本身，它不能是缺失的。

### 第 5 章. 即时与惰性 API

现在你已经了解了 Polars 中可用的数据结构和数据类型，我们来看看与这些数据交互的两种不同的*应用程序编程接口*（API）：即时 API 和惰性 API。每种 API 针对特定的用例，并具有独特的性能特征。了解这些 API 对于有效使用 Polars 的数据处理和分析能力至关重要。

在本章中，你将学习：

*   即时 API 使用立即执行模型，非常适合数据探索和迭代任务。

*   惰性 API 将数据转换的执行推迟到必要时，这允许全面优化查询并提高性能，尤其是在大规模和性能敏感的场景中。

*   哪种 API 适合哪种用例，以及如何根据你的需求选择正确的 API。

#### 即时 API：DataFrame

Polars 中的即时 API 在立即执行模型上运行，其中每个函数在数据集上按顺序逐行执行。这种方法对于数据探索和迭代分析特别有效，因为它允许在每一步直接与数据交互。你可以在中间结果上执行函数，提供即时反馈和见解，这对于对后续查询做出明智决策非常有价值。这种执行风格与 Pandas 等包提供的体验非常相似，使其成为从 Pandas 工作流过渡或习惯于该工作流的用户的熟悉且直观的选择。

在这个示例中，我们将通过一个实际应用来探索 Polars 的即时 API。我们有一个出租车行程的数据集，我们的目标是分析数据以得出按每行驶距离收入计算的前三大供应商。让我们逐步分解这个过程，以了解即时 API 如何促进此分析。注意，我们使用 `%%time` 单元格魔法来计时并打印代码执行所需的时间。

```
%%time
trips = pl.read_parquet("data/taxi/yellow_tripdata_*.parquet")  
sum_per_vendor = trips.group_by("VendorID").sum()  

income_per_distance_per_vendor = sum_per_vendor.select(
    "VendorID",
    income_per_distance=pl.col("total_amount") / pl.col("trip_distance"),
)

top_three = income_per_distance_per_vendor.sort(  
    by="income_per_distance", descending=True
).head(3)

top_three
```

![1](img/#ch05.xhtml_co_python_polars__the_definitive_guide_CO10-1)




此函数读取所有匹配 glob 模式的 Parquet 文件。*glob 模式*是一种字符串定义，用于通过匹配模式来指定文件名组。我们将在第 6 章关于读写数据的部分深入探讨这一点。目前，只需知道该数据集由多个文件组成，Polars 会一次性将它们读入 DataFrame。函数`pl.read_parquet()`返回一个 DataFrame，该 DataFrame 使用即时 API 执行。

![2](img/#ch05.xhtml_co_python_polars__the_definitive_guide_CO10-2)

所有 Series 都按 VendorID 求和，因此你可以计算总金额。

![3](img/#ch05.xhtml_co_python_polars__the_definitive_guide_CO10-3)

根据这些总和，你可以计算每个供应商所有行程的每行驶距离平均收入。

```
CPU times: user 9.45 s, sys: 8.7 s, total: 18.1 s
Wall time: 8.52 s
shape: (3, 2)
┌──────────┬─────────────────────┐
│ VendorID │ income_per_distance │
│ ---      │ ---                 │
│ i64      │ f64                 │
╞══════════╪═════════════════════╡
│ 1        │ 6.434789            │
│ 6        │ 5.296493            │
│ 5        │ 4.731557            │
└──────────┴─────────────────────┘
```

数据排序后，你可以选择前三名，回答我们之前的问题：“按每行驶距离收入计算，前三名供应商是谁？”

进行此类分析时，通常最好将主要问题分解为更小的部分来处理。这样，你可以在每一步查看数据，这有助于你为后续步骤做出更好的选择。

#### 惰性 API：LazyFrame

*惰性 API*会推迟执行所有选择、过滤和操作，直到实际需要时才执行。这为查询引擎提供了更多关于实际需要哪些数据和转换的信息，并允许进行一系列优化，从而大幅提升性能。惰性 API 的最佳用例包括大型复杂数据集和对速度要求极高的性能关键型应用。

惰性 API 应用各种优化来提高数据处理性能。这些优化主要集中在减少需要处理的数据量以及最小化实现所需结果所需的操作数量。减少正在处理的数据量是通过首先甚至不从源读取数据来实现的，这发生在扫描级别。这主要通过三种方式完成：

1.  只读取所需的列。

2.  过滤掉不需要的行。

3.  只读取查询所需的列的部分数据。

这些优化都由查询规划器和优化器在幕后应用。有关惰性 API 应用的优化的更多详细信息，请参阅第 18 章。惰性 API 的主要要点是它工作得更聪明，而不是更费力。

此外，惰性 API 可以在处理数据之前捕获数据类型错误。（这些也称为 SchemaError。）查询计划包含关于每一步需要发生什么以及结果应该是什么样子的知识。

看下一个例子。你将创建一个包含三个人姓名和年龄的 LazyFrame。如果你获取包含 Int64 数据类型的`age` Series，并将其视为 String，你会在任何计算完成之前立即得到一个错误。

```
names_lf = pl.LazyFrame({"name": ["Alice", "Bob", "Charlie"], "age": [25, 30, 35]})

erroneous_query = names_lf.with_columns(
    sliced_age=pl.col("age").str.slice(1, 3)
)

result_df = erroneous_query.collect()
```

```
SchemaError: invalid series dtype: expected `String`, got `i64`
```

这使得查询能够快速失败并提供简短的反馈循环，从而提高编程效率。如果你正在处理大型数据集和长时间运行的查询，可能需要数小时才能遇到这个错误。

#### 性能差异

我们建议你尝试使用惰性和即时 API 执行相同的查询。这是了解深刻优化效益的好方法。让我们检查一下我们之前在存储为 Parquet 格式的出租车行程记录数据集上运行的即时查询：

```
%%time
trips = pl.scan_parquet("data/taxi/yellow_tripdata_*.parquet")
sum_per_vendor = trips.group_by("VendorID").sum()

income_per_distance_per_vendor = sum_per_vendor.select(
    "VendorID",
    income_per_distance=pl.col("total_amount") / pl.col("trip_distance"),
)

top_three = income_per_distance_per_vendor.sort(
    by="income_per_distance", descending=True
).head(3)

top_three.collect()
```

```
CPU times: user 2.01 s, sys: 301 ms, total: 2.31 s
Wall time: 592 ms
shape: (3, 2)
┌──────────┬─────────────────────┐
│ VendorID │ income_per_distance │
│ ---      │ ---                 │
│ i64      │ f64                 │
╞══════════╪═════════════════════╡
│ 1        │ 6.434789            │
│ 6        │ 5.296493            │
│ 5        │ 4.731557            │
└──────────┴─────────────────────┘
```

这返回了相同的 DataFrame，但惰性 API 比即时 API 快约 10 倍。这就是我们所说的极速。

在 Polars 中，LazyFrame 只有在调用`lf.collect()`方法时才会被评估并转换为 DataFrame。虽然这种惰性评估提供了效率提升，但至关重要的是要注意，后续调用`lf.collect()`将从头开始重新计算 LazyFrame。这意味着相同的计算将运行多次，这是你需要避免的。

我们将创建一个包含两列三行 Series 的小型 LazyFrame，并假装它是一个计算时间很长的大型数据集。

```
lf = pl.LazyFrame({"col1": [1, 2, 3], "col2": [4, 5, 6]})

#### ... Some heavy computation ...

print(lf.collect())

print(lf.with_columns(pl.col("col1") + 1).collect()) 
```

![1](img/#ch05.xhtml_co_python_polars__the_definitive_guide_CO11-1)

这一行从头开始重新计算 LazyFrame。

```
shape: (3, 2)
┌──────┬──────┐
│ col1 │ col2 │
│ ---  │ ---  │
│ i64  │ i64  │
╞══════╪══════╡
│ 1    │ 4    │
│ 2    │ 5    │
│ 3    │ 6    │
└──────┴──────┘
shape: (3, 2)
┌──────┬──────┐
│ col1 │ col2 │
│ ---  │ ---  │
│ i64  │ i64  │
╞══════╪══════╡
│ 2    │ 4    │
│ 3    │ 5    │
│ 4    │ 6    │
└──────┴──────┘
```

在本章末尾，我们将给你一个技巧，通过“缓存”中间结果来防止重新计算。

#### 功能差异

LazyFrame 和 DataFrame 之间的主要区别在于，在 LazyFrame 中，数据在收集之前不可用。这意味着某些功能将不可用。我们将在下一节中介绍不同类型的操作并指出差异。

##### 属性

在 DataFrame 可用的所有*属性*中，LazyFrame 缺少`shape`、`height`和`flags`，如表 5-1 所示。前两个描述 DataFrame 拥有的 Series 数量和行数，这些只能在数据可用后给出。`flags`是一个字典，包含诸如 Series 是否已排序之类的指示器，这些指示器在内部用于优化。

表 5-1\. DataFrame 与 LazyFrame 的属性

| 属性 | DataFrame | LazyFrame |

| --- | --- | --- |

| `.columns` | ✓ | ✓ |

| `.dtypes` | ✓ | ✓ |

| `.flags` | ✓ |  |

| `.height` | ✓ |  |

| `.schema` | ✓ | ✓ |

| `.shape` | ✓ |  |

| `.width` | ✓ | ✓ |

##### 聚合方法

表 5-2 列出了*垂直聚合*方法和*水平聚合*方法。后者以`_horizontal`结尾。

所有垂直聚合方法，例如`df.max()`，都可以应用于 DataFrame 和 LazyFrame。这些方法不需要查询优化器预先了解数据，并将被添加到查询计划中，在数据收集时执行。



水平聚合方法，例如 `df.sum_horizontal()`，是按行应用于 Series 的。这些方法确实需要查询优化器预先了解数据。因此，水平聚合方法仅适用于 DataFrame。

表 5-2. DataFrame 与 LazyFrame 的聚合方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.count()` | ✓ | ✓ |
| `.max()` | ✓ | ✓ |
| `.max_horizontal()` | ✓ |  |
| `.mean()` | ✓ | ✓ |
| `.mean_horizontal(…)` | ✓ |  |
| `.median()` | ✓ | ✓ |
| `.min()` | ✓ | ✓ |
| `.min_horizontal()` | ✓ |  |
| `.product()` | ✓ |  |
| `.quantile(…)` | ✓ | ✓ |
| `.std(…)` | ✓ | ✓ |
| `.sum()` | ✓ | ✓ |
| `.sum_horizontal(…)` | ✓ |  |
| `.var(…)` | ✓ | ✓ |

此外，`df.product()` 方法也仅适用于 DataFrame。

##### 计算方法

DataFrame 拥有 *计算* 方法 `df.fold()` 和 `df.hash_rows()`，而 LazyFrame 则完全没有计算方法。这两种计算都是行级归约。`df.fold()` 允许你提供一个将两个 Series 归约为一个的方法，而 `df.hash_rows()` 则是将一行的所有信息哈希为一个 UInt64 值。

##### 描述性方法

LazyFrame 唯一的 *描述性* 方法是 `lf.explain()` 和 `lf.show_graph()`，用于展示查询计划，如 表 5-3 所示。DataFrame 则有许多方法来展示数据的具体信息，例如 `df.describe()` 和 `df.estimated_size()`。

表 5-3. DataFrame 与 LazyFrame 的描述性方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.approx_n_unique()` | ✓ |  |
| `.describe(…)` | ✓ | ^(a) |
| `.estimated_size(…)` | ✓ |  |
| `.explain(…)` |  | ✓ |
| `.glimpse()` | ✓ |  |
| `.is_duplicated()` | ✓ |  |
| `.is_empty()` | ✓ |  |
| `.is_unique()` | ✓ |  |
| `.n_chunks()` | ✓ |  |
| `.n_unique(…)` | ✓ |  |
| `.null_count()` | ✓ | ✓ |
| `.show_graph(…)` |  | ✓ |
| ^(a) LazyFrame 技术上拥有 `lf.describe()` 操作，但这会收集结果以进行汇总。 |

##### 分组方法

在 GroupBy 上下文中，你可以应用于 *分组* 的所有方法在两者中是相同的，不同之处在于 DataFrame 允许你迭代分组，如 表 5-4 所示。

表 5-4. DataFrame 与 LazyFrame 的 GroupBy 方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.__iter__()` | ✓ |  |
| `.agg(…)` | ✓ | ✓ |
| `.all()` | ✓ | ✓ |
| `.count()` | ✓ | ✓ |
| `.first()` | ✓ | ✓ |
| `.head(…)` | ✓ | ✓ |
| `.last()` | ✓ | ✓ |
| `.len()` | ✓ | ✓ |
| `.map_groups(…)` | ✓ | ✓ |
| `.max()` | ✓ | ✓ |
| `.mean()` | ✓ | ✓ |
| `.median()` | ✓ | ✓ |
| `.min()` | ✓ | ✓ |
| `.n_unique()` | ✓ | ✓ |
| `.quantile(…)` | ✓ | ✓ |
| `.sum()` | ✓ | ✓ |
| `.tail(…)` | ✓ | ✓ |

##### 导出方法

DataFrame 有多种选项可以将数据导出为不同格式。由于 LazyFrame 没有任何数据，因此无法进行导出。

表 5-5. DataFrame 的导出方法

| 方法 | 描述 |
| --- | --- |
| `df.to_arrow(…)` | 将底层的 Arrow 数组收集到一个 Arrow 表中。 |
| `df.to_dict(…)` | 将 DataFrame 转换为一个将 Series 名称映射到值的字典。 |
| `df.to_dicts()` | 将每一行转换为一个包含 Python 原生值的字典。 |
| `df.to_init_repr(…)` | 将 DataFrame 转换为可实例化的字符串表示形式。 |
| `df.to_jax(…)` | 将 DataFrame 转换为一个 Jax 数组，或 Jax 数组的字典。 |
| `df.to_numpy(…)` | 将此 DataFrame 转换为 NumPy ndarray。 |
| `df.to_pandas(…)` | 将此 DataFrame 转换为 Pandas DataFrame。 |
| `df.to_struct(…)` | 将 DataFrame 转换为 Struct 类型的 Series。 |
| `df.to_torch(…)` | 将 DataFrame 转换为 PyTorch 张量、数据集或张量字典。 |

DataFrame 和 LazyFrame 也有一个 `.serialize()` 方法，可以被视为一种数据导出方式。

##### 操作与选择方法

*操作* 和 *选择* 方法是最重要的。它们包含了数据操作的核心功能。表 5-6 展示了两者 API 之间的许多差异。

表 5-6. DataFrame 与 LazyFrame 的操作方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.bottom_k(…)` | ✓ | ✓ |
| `.cast(…)` | ✓ | ✓ |
| `.clear(…)` | ✓ | ✓ |
| `.clone()` | ✓ | ✓ |
| `.drop(…)` | ✓ | ✓ |
| `.drop_in_place(…)` | ✓ |  |
| `.drop_nulls(…)` | ✓ | ✓ |
| `.explode(…)` | ✓ | ✓ |
| `.extend(…)` | ✓ |  |
| `.fill_nan(…)` | ✓ | ✓ |
| `.fill_null(…)` | ✓ | ✓ |
| `.filter(…)` | ✓ | ✓ |
| `.first()` |  | ✓ |
| `.gather_every(…)` | ✓ | ✓ |
| `.get_column(…)` | ✓ |  |
| `.get_column_index(…)` | ✓ |  |
| `.get_columns()` | ✓ |  |
| `.group_by(…)` | ✓ | ✓ |
| `.group_by_dynamic(…)` | ✓ | ✓ |
| `.head(…)` | ✓ | ✓ |
| `.hstack(…)` | ✓ |  |
| `.insert_column(…)` | ✓ |  |
| `.inspect(…)` |  | ✓ |
| `.interpolate()` | ✓ | ✓ |
| `.item(…)` | ✓ |  |
| `.iter_columns()` | ✓ |  |
| `.iter_rows()` | ✓ |  |
| `.iter_slices(…)` | ✓ |  |
| `.join(…)` | ✓ | ✓ |
| `.join_asof(…)` | ✓ | ✓ |
| `.join_where(…)` | ✓ | ✓ |
| `.last()` |  | ✓ |
| `.limit(…)` | ✓ | ✓ |
| `.melt(…)` | ✓ | ✓ |
| `.merge_sorted(…)` | ✓ | ✓ |
| `.partition_by()` | ✓ |  |
| `.pipe(…)` | ✓ |  |
| `.pivot(…)` | ✓ |  |
| `.rechunk()` | ✓ |  |
| `.rename(…)` | ✓ | ✓ |
| `.replace_column(…)` | ✓ |  |
| `.reverse()` | ✓ | ✓ |
| `.rolling(…)` | ✓ | ✓ |
| `.row(…)` | ✓ |  |
| `.rows(…)` | ✓ |  |
| `.rows_by_key(…)` | ✓ |  |
| `.sample(…)` | ✓ |  |
| `.select(…)` | ✓ | ✓ |
| `.select_seq(…)` | ✓ | ✓ |
| `.set_sorted(…)` | ✓ | ✓ |
| `.shift(…)` | ✓ | ✓ |
| `.shrink_to_fit(…)` | ✓ |  |
| `.slice(…)` | ✓ | ✓ |
| `.sort(…)` | ✓ | ✓ |
| `.sql(…)` | ✓ | ✓ |
| `.tail(…)` | ✓ | ✓ |
| `.to_dummies(…)` | ✓ |  |
| `.to_series(…)` | ✓ |  |
| `.top_k(…)` | ✓ | ✓ |
| `.transpose(…)` | ✓ |  |
| `.unique(…)` | ✓ | ✓ |
| `.unnest(…)` | ✓ | ✓ |
| `.unpivot(…)` | ✓ | ✓ |
| `.unstack(…)` | ✓ |  |
| `.update(…)` | ✓ | ✓ |
| `.upsample(…)` | ✓ |  |
| `.vstack(…)` | ✓ |  |
| `.with_columns(…)` | ✓ | ✓ |
| `.with_columns_seq(…)` | ✓ | ✓ |
| `.with_context(…)` |  | ✓ |
| `.with_row_count(…)` | ✓ | ✓ |
| `.with_row_index(…)` | ✓ | ✓ |

##### 杂项方法

*杂项* 方法是那些不属于任何其他类别的方法。这些方法如 表 5-7 所示。

表 5-7. DataFrame 与 LazyFrame 的杂项方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.cache()` |  | ✓ |
| `.collect(…)` |  | ✓ |
| `.collect_async()` |  | ✓ |
| `.collect_schema()` | ✓ | ✓ |
| `.corr(…)` | ✓ |  |
| `.equals(…)` | ✓ |  |
| `.lazy()` | ✓ | ✓ |
| `.map_batches(…)` |  | ✓ |
| `.map_rows(…)` | ✓ |  |
| `.pipe(…)` |  | ✓ |
| `.profile(…)` |  | ✓ |

#### 不稳定的核外计算

惰性 API 提供了一种特殊的模式来进行 *核外* 计算：即通过处理数据 *块* 来处理那些大到无法放入内存的数据。支持核外计算的惊人之处在于，它将处理数据的障碍从你的内存大小转移到了你的硬盘大小，这可能是数量级的差异！你可以通过向 `lf.collect()` 方法传递 `streaming=True` 来触发此模式，将最终结果收集到内存中，或者你可以使用 `lf.sink_csv()`、`lf.sink_ipc()`、`lf.sink_parquet()` 或 `lf.sink_ndjson()` 将结果写入磁盘。如果你使用 `lf.collect(streaming=True)`，最终结果必须能放入内存。

在流式模式下，API 按行块读取数据。这个块的大小由 Polars 根据你的硬件和你正在处理的数据集来确定。这个 API 的使用方式与惰性 API 完全相同，但底层的执行模型是不同的。



在撰写本文时，此模式仍处于实验阶段，本书后续内容将不再深入探讨。

#### 技巧与窍门

本节将介绍一些技巧与窍门。其中大部分在你日常使用 Polars 时都非常实用。这类信息通常不会出现在官方文档中，却能让你的工作轻松许多。

##### LazyFrame 与 DataFrame 的相互转换

![ppdg 0501](img/ppdg_0501.png)

###### 图 5-1\. 两种 API 之间的切换方法

你可以通过一条命令在两种 API 之间切换，如图 5-1 所示。

要从即时 API 切换到惰性 API，只需在 DataFrame 或返回 DataFrame 的方法后添加 `df.lazy()`。这不会触发任何计算，而是告诉查询规划器将内存中的数据作为新查询计划的起点。

要从惰性 API 切换到即时 API，只需对 LazyFrame 或返回 LazyFrame 的函数调用 `lf.collect()`。这将执行为该 LazyFrame 构建的查询计划，触发计算。之后，结果将存储在 RAM 中。如果你使用流式模式，不调用 `lf.collect()` 而是调用 `lf.sink_parquet()`，结果将被写入磁盘，从而避免内存不足错误。

##### 将 DataFrame 与 LazyFrame 进行连接

在 Polars 中执行连接操作时，涉及的数据结构*必须是相同类型*。具体来说，你不能直接将 DataFrame 与 LazyFrame 进行连接。例如，当你有一个包含元数据的小 DataFrame，想要与一个存储在 LazyFrame 中的大数据集进行连接时，可能会遇到这种情况。

以下代码片段会导致错误：

```python
big_sales_data = pl.LazyFrame(
    {"sale_id": [101, 102, 103], "amount": [250, 150, 300]}
)

sales_metadata = pl.DataFrame(
    {"sale_id": [101, 102, 103], "category": ["A", "B", "A"]}
)

big_sales_data.join(sales_metadata, on="sale_id").collect()
```

```
TypeError: expected `other` join table to be a LazyFrame, not a 'DataFrame'
```

幸运的是，解决这个问题很简单。你可以通过添加 `df.lazy()` 将 DataFrame 转换为惰性形式，或者使用 `lf.collect()` 将 LazyFrame 具体化。我们建议坚持使用惰性 API 以获得更好的性能和效率。

以下是通过将 DataFrame 转换为惰性形式来成功执行连接的方法：

```python
big_sales_data = pl.LazyFrame(
    {"sale_id": [101, 102, 103], "amount": [250, 150, 300]}
)

sales_metadata = pl.DataFrame(
    {"sale_id": [101, 102, 103], "category": ["A", "B", "A"]}
)

big_sales_data.join(sales_metadata.lazy(), on="sale_id").collect()
```

```
shape: (3, 3)
┌─────────┬────────┬──────────┐
│ sale_id │ amount │ category │
│ ---     │ ---    │ ---      │
│ i64     │ i64    │ str      │
╞═════════╪════════╪══════════╡
│ 101     │ 250    │ A        │
│ 102     │ 150    │ B        │
│ 103     │ 300    │ A        │
└─────────┴────────┴──────────┘
```

在第一次输出中你得到了错误，而现在你得到了一个有效的 LazyFrame。

##### 缓存中间结果

LazyFrame 很智能，但并非万能。如果它被计算过一次，而你没有将其保存到磁盘或内存中的变量，那么下次调用时它将需要重新计算。为了避免不必要的重新计算，你可以*缓存* LazyFrame。缓存的方法是在进行大量计算后调用 `lf.collect().lazy()`，并将结果保存到一个变量中。这将对 LazyFrame 进行求值，将其保留在内存中，并返回一个新的 LazyFrame，该 LazyFrame 指向存储在 RAM 中的具体化数据。

以下是如何优化上述示例的方法。（我们这里不太关心实际的计时，更关注的是步骤需要被重新计算这一概念。）

```python
lf = pl.LazyFrame({"col1": [1, 2, 3], "col2": [4, 5, 6]})

###### ... 一些繁重的计算 ...

lf = lf.collect().lazy()  
print(lf.collect())

print(lf.with_columns(pl.col("col1") + 1).collect()) 
```

![1](img/#ch05.xhtml_co_python_polars__the_definitive_guide_CO12-1)

缓存 LazyFrame

![2](img/#ch05.xhtml_co_python_polars__the_definitive_guide_CO12-2)

此行利用了缓存的 LazyFrame

```
shape: (3, 2)
┌──────┬──────┐
│ col1 │ col2 │
│ ---  │ ---  │
│ i64  │ i64  │
╞══════╪══════╡
│ 1    │ 4    │
│ 2    │ 5    │
│ 3    │ 6    │
└──────┴──────┘
shape: (3, 2)
┌──────┬──────┐
│ col1 │ col2 │
│ ---  │ ---  │
│ i64  │ i64  │
╞══════╪══════╡
│ 2    │ 4    │
│ 3    │ 5    │
│ 4    │ 6    │
└──────┴──────┘
```

如果你没有缓存 LazyFrame，第二次 `lf.collect()` 调用将从头开始重新计算 LazyFrame。在处理资源密集型计算时，这种模式可以成为救星，因为它使你能够利用惰性求值的优势，同时减轻其计算上的缺点。

### 要点总结

在本章中，我们介绍了 Polars 中的即时 API 和惰性 API。除此之外，你还学到了：

*   即时 API，它立即执行查询，并通过 DataFrame API 访问。

    *   这使其最适合迭代计算和数据探索。

*   惰性 API，它延迟执行以优化所需的工作，并通过 LazyFrame API 访问。

    *   这使其最适合当你需要计算获得最佳性能，且不需要中间结果时。

*   LazyFrame 不包含数据，而 DataFrame 包含数据，以及由于这种差异导致的功能上的一些不同。

*   惰性 API 的流式模式，它允许你使用超出内存大小的数据集进行核外计算。

*   一些实用技巧，例如如何使用缓存来避免多次计算同一个 LazyFrame，以及如何连接 DataFrame 和 LazyFrame。

有了这些知识，你就可以确定哪种 API 最适合你的用例。现在是时候学习如何将文件中的数据加载到我们在本章讨论的结构中了。下一章将介绍如何读写不同文件格式的数据。

### 第 6 章\. 读写数据

既然你已经了解了一些基本概念，如数据类型和不同的 API，你已经准备好学习如何处理外部数据源了。这包括从文件和数据库中将数据读入 Polars。我们还将介绍如何将结果写入文件和数据库。在本章结束时，你将能够开始处理自己的数据。我们鼓励你尽快开始使用自己的数据，因为这将使学习 Polars 不仅更有趣，而且更有效。

外部数据可以来自各种地方，以各种形式呈现。因此，Polars 提供了超过 30 个与读取数据相关的函数，这些函数接受许多参数。在本章中涵盖每个函数和每个参数将是具有挑战性的，更重要的是，极其枯燥。这就是[官方 API 文档](https://pola-rs.github.io/polars/py-polars/html/reference/)的用途。我们将快速概述 Polars 支持的格式以及处理它们的相关方法。在本章的其余部分，我们将重点介绍你最可能遇到的格式和情况。

在本章中，你将学习如何：

*   读写多种格式的数据，包括 CSV、Excel 和 Parquet

*   使用通配符高效处理多个文件

*   正确读取缺失值

*   处理字符编码

*   以即时和惰性方式读取数据

你将使用几个额外的包：

*   `xlsx2csv` 用于读取 Excel 电子表格

*   `chardet` 用于确定文件的字符编码

*   `connectorx` 用于连接数据库

*   `pyarrow` 用于读取 PyArrow 数据集

第 2 章提供了如何安装这些包的说明。



为了演示如何处理各种数据格式，本章使用了大量数据集。获取相应文件的说明在第 2 章中。我们假设你已将文件放在`data`子目录中。

#### 格式概览

Polars 支持多种格式。你可以在表 6-1 中找到这些格式及其对应的读取函数和写入方法的概览。为简洁起见，我们在表格中省略了`pl.`和`df.`前缀。以`read_`和`scan_`开头的名称是顶层函数。以`write_`和`sink_`开头的名称是`DataFrame`和`LazyFrame`的方法。并非所有数据格式都支持所有的读写选项。

表 6-1. Polars 支持的 I/O 格式及对应的读取函数和写入方法

| 格式 | 读取 (`pl.`) | 惰性读取 (`pl.`) | 写入 (`df.`) | 流式写入 (`df.`) |
| --- | --- | --- | --- | --- |
| Avro | `read_avro()` |  | `write_avro()` |  |
| 剪贴板 | `read_clipboard()` |  | `write_clipboard()` |  |
| CSV | `read_csv()` `read_csv_batched()` | `scan_csv()` | `write_csv()` | `sink_csv()` |
| 数据库 | `read_database()` `read_database_uri()` |  | `write_database()` |  |
| Delta Lake | `read_delta()` | `scan_delta()` | `write_delta()` |  |
| Excel/ODS | `read_excel()` `read_ods()` |  | `write_excel()` |  |
| Feather/IPC | `read_ipc()` `read_ipc_schema()` `read_ipc_stream()` | `scan_ipc()` | `write_ipc()` `write_ipc_stream()` | `sink_ipc()` |
| Iceberg |  | `scan_iceberg()` |  |  |
| JSON | `read_json()` `read_ndjson()` | `scan_ndjson()` | `write_json()` `write_ndjson()` | `sink_ndjson()` |
| Parquet | `read_parquet()` `read_parquet_schema()` | `scan_parquet()` | `write_parquet()` | `sink_parquet()` |
| PyArrow Dataset^(a) |  | `scan_pyarrow_dataset(…)` |  |  |

^(a) 这不是一个实际的数据格式。相反，Polars 可以使用 PyArrow 读取器来解析对应于`pyarrow`可以读取的格式的数据集。

#### 读取 CSV 文件

我们将从逗号分隔值（CSV）开始，这可能是编程、数据分析和科学研究中最普遍的文件格式。尽管如此普遍，它并非没有缺陷。当你拿到一个扩展名为`.csv`的文件时，你无法知道里面是什么：

*   分隔符是逗号、制表符、分号还是其他什么？

*   字符编码是 UTF-8、ASCII 还是其他什么？

*   是否有包含列名的表头？它有多少行？

*   缺失值是如何表示的？

*   值是否被正确引用？

Polars 可以处理所有这些情况，但可能需要一些试错。

想象一下，你有一个简单的 CSV 文件，比如`data/penguins.csv`。在你立即将此数据加载到 Polars 之前，让我们使用命令行工具`cat`查看文件的原始内容：^(1)

```
!cat data/penguins.csv
```

```
"rowid","species","island","bill_length_mm","bill_depth_mm","flipper_length_mm"…
"1","Adelie","Torgersen",39.1,18.7,181,3750,"male",2007
"2","Adelie","Torgersen",39.5,17.4,186,3800,"female",2007
"3","Adelie","Torgersen",40.3,18,195,3250,"female",2007
"4","Adelie","Torgersen",NA,NA,NA,NA,NA,2007
"5","Adelie","Torgersen",36.7,19.3,193,3450,"female",2007
"6","Adelie","Torgersen",39.3,20.6,190,3650,"male",2007
"7","Adelie","Torgersen",38.9,17.8,181,3625,"female",2007
"8","Adelie","Torgersen",39.2,19.6,195,4675,"male",2007
"9","Adelie","Torgersen",34.1,18.1,193,3475,NA,2007
… with 335 more lines
```

乍一看，这个 CSV 文件似乎确实很简单。第一行是表头，分隔符是逗号，这与 Polars 的默认设置相符。此外，字符编码与 UTF-8 兼容。（稍后会详细介绍。）这让我们有足够的信心将数据集读入 Polars `DataFrame`：

```
penguins = pl.read_csv("data/penguins.csv")
penguins
```

```
shape: (344, 9)
┌───────┬───────────┬───────────┬───┬─────────────┬────────┬──────┐
│ rowid │ species   │ island    │ … │ body_mass_g │ sex    │ year │
│ ---   │ ---       │ ---       │   │ ---         │ ---    │ ---  │
│ i64   │ str       │ str       │   │ str         │ str    │ i64  │
╞═══════╪═══════════╪═══════════╪═══╪═════════════╪════════╪══════╡
│ 1     │ Adelie    │ Torgersen │ … │ 3750        │ male   │ 2007 │
│ 2     │ Adelie    │ Torgersen │ … │ 3800        │ female │ 2007 │
│ 3     │ Adelie    │ Torgersen │ … │ 3250        │ female │ 2007 │
│ 4     │ Adelie    │ Torgersen │ … │ NA          │ NA     │ 2007 │
│ 5     │ Adelie    │ Torgersen │ … │ 3450        │ female │ 2007 │
│ …     │ …         │ …         │ … │ …           │ …      │ …    │
│ 340   │ Chinstrap │ Dream     │ … │ 4000        │ male   │ 2009 │
│ 341   │ Chinstrap │ Dream     │ … │ 3400        │ female │ 2009 │
│ 342   │ Chinstrap │ Dream     │ … │ 3775        │ male   │ 2009 │
│ 343   │ Chinstrap │ Dream     │ … │ 4100        │ male   │ 2009 │
│ 344   │ Chinstrap │ Dream     │ … │ 3775        │ female │ 2009 │
└───────┴───────────┴───────────┴───┴─────────────┴────────┴──────┘
```

看起来这个 CSV 文件已被正确读取，除了一件事：“NA”值没有被解释为缺失值，正如你在`body_mass_g`列第 4 行所看到的。你将在下一节中修复这个问题。

如果你的 CSV 文件不同，那么表 6-2 中列出的参数可能会有所帮助。

表 6-2. 函数`pl.read_csv()`的常用参数

| 参数 | 描述 |
| --- | --- |
| `source` | 文件路径或类文件对象。 |
| `has_header` | 指示数据集的第一行是否为表头。 |
| `columns` | 要选择的列。接受列索引列表（从零开始）或列名列表。 |
| `separator` | 用作文件中分隔符的单字节字符。 |
| `skip_rows` | 在跳过一定行数后开始读取。 |
| `null_values` | 要解释为空值的值。 |
| `encoding` | 默认：`utf8`。`utf8-lossy`表示无效的 UTF-8 值将被替换为`�`字符。当使用`utf8`或`utf8-lossy`以外的编码时，输入首先在内存中用 Python 解码。 |

#### 正确解析缺失值

数据集中有缺失值是很常见的。不幸的是，对于 CSV 等纯文本格式，没有标准的方式来表示这些值。我们在实践中见过的表示方式包括`NULL`、`Nil`、`None`、`NA`、`N/A`、`NaN`、`999999`和空字符串。

默认情况下，Polars 只将空字符串解释为缺失值。任何其他表示方式都需要作为字符串（或字符串列表）显式传递给`null_values`参数。所以让我们修复`data/penguins.csv`中的那些缺失值：

```
penguins = pl.read_csv("data/penguins.csv", null_values="NA")
penguins
```



```
shape: (344, 9)
┌───────┬───────────┬───────────┬───┬─────────────┬────────┬──────┐
│ rowid │ species   │ island    │ … │ body_mass_g │ sex    │ year │
│ ---   │ ---       │ ---       │   │ ---         │ ---    │ ---  │
│ i64   │ str       │ str       │   │ i64         │ str    │ i64  │
╞═══════╪═══════════╪═══════════╪═══╪═════════════╪════════╪══════╡
│ 1     │ Adelie    │ Torgersen │ … │ 3750        │ male   │ 2007 │
│ 2     │ Adelie    │ Torgersen │ … │ 3800        │ female │ 2007 │
│ 3     │ Adelie    │ Torgersen │ … │ 3250        │ female │ 2007 │
│ 4     │ Adelie    │ Torgersen │ … │ null        │ null   │ 2007 │
│ 5     │ Adelie    │ Torgersen │ … │ 3450        │ female │ 2007 │
│ …     │ …         │ …         │ … │ …           │ …      │ …    │
│ 340   │ Chinstrap │ Dream     │ … │ 4000        │ male   │ 2009 │
│ 341   │ Chinstrap │ Dream     │ … │ 3400        │ female │ 2009 │
│ 342   │ Chinstrap │ Dream     │ … │ 3775        │ male   │ 2009 │
│ 343   │ Chinstrap │ Dream     │ … │ 4100        │ male   │ 2009 │
│ 344   │ Chinstrap │ Dream     │ … │ 3775        │ female │ 2009 │
└───────┴───────────┴───────────┴───┴─────────────┴────────┴──────┘
```

#### 本书中的 DataFrame 与 Jupyter Notebook 中的 DataFrame

当 DataFrame 以 ASCII 形式呈现时，例如在本书中，所有字符串均不带引号显示。这意味着你无法通过视觉检查来确认缺失值是否被正确解析。

在 Jupyter Notebook 中使用时，你会得到如图 3-2 所示的 HTML 渲染结果。此处，缺失值显示为不带引号的 `null`，而常规字符串则带引号显示。

如果你不确定所有缺失值是否已被正确解析，可以使用 `df.null_count()` 方法以编程方式统计它们：

```
penguins.null_count().transpose(  
    include_header=True, column_names=["null_count"]
)
```

![1](img/#ch06.xhtml_co_python_polars__the_definitive_guide_CO13-1)

你转置输出结果，以便更好地概览所有计数。

```
shape: (9, 2)
┌───────────────────┬────────────┐
│ column            │ null_count │
│ ---               │ ---        │
│ str               │ u32        │
╞═══════════════════╪════════════╡
│ rowid             │ 0          │
│ species           │ 0          │
│ island            │ 0          │
│ bill_length_mm    │ 2          │
│ bill_depth_mm     │ 2          │
│ flipper_length_mm │ 2          │
│ body_mass_g       │ 2          │
│ sex               │ 11         │
│ year              │ 0          │
└───────────────────┴────────────┘
```

在第 4 章中，我们将讨论处理缺失值的各种策略。

#### 读取非 UTF-8 编码的文件

每个文本文件都有特定的*字符编码*。字符编码是一种为字符集中的每个字符分配唯一代码的系统，使计算机能够表示和处理这些字符。

Polars 假设 CSV 文件采用 UTF-8 编码，这是一种广泛使用的编码。UTF-8 可以表示 Unicode 标准中的任何字符，该标准涵盖了来自多种语言（包括现代和历史语言）的大量字符，以及各种符号。

如果你尝试读取一个编码不是 UTF-8 的 CSV 文件，理想情况下^(2)会得到一个错误，就像我们使用 `data/directors.csv` 时遇到的情况一样：

```
pl.read_csv("data/directors.csv")
```

```
ComputeError: invalid utf-8 sequence
```

显然，`data/directors.csv` 不是 UTF-8 编码的。

如果你开始猜测编码，最终可能会使用一个不会让 Polars 报错的编码，但文件中的字节仍可能被错误解释。如果你不熟悉该语言，就很难发现问题。

现在，假设有人告诉你文件包含导演的名字，包括一些亚洲名字。你最好的猜测是尝试一种常用于中文字符的编码：

```
pl.read_csv("data/directors.csv", encoding="EUC-CN")
```

```
shape: (4, 3)
┌───────────┬──────┬──────────┐
│ name      │ born │ country  │
│ ---       │ ---  │ ---      │
│ str       │ i64  │ str      │
╞═══════════╪══════╪══════════╡
│ 考侯      │ 1930 │ 泣塑     │
│ Verhoeven │ 1938 │ オランダ │
│ 弟宏      │ 1942 │ 泣塑     │
│ Tarantino │ 1963 │ 势柜     │
└───────────┴──────┴──────────┘
```

这成功了。但真的成功了吗？当你通过翻译（例如使用你最喜欢的搜索引擎）将第一个国家从中文翻译成英文时，它显示为“Weeping plastic”（哭泣的塑料）。什么？我们从未听说过这样的国家！

与其猜测编码，不如让 `chardet` 包来检测它。下面的函数返回给定文件名的编码。让我们将此函数应用于我们的 CSV 文件：

```
import chardet

def detect_encoding(filename: str) -> str:
    """Return the most probable character encoding for a file."""

    with open(filename, "rb") as f:
        raw_data = f.read()
        result = chardet.detect(raw_data)
        return result["encoding"]

detect_encoding("data/directors.csv")
```

```
'EUC-JP'
```

因此，`chardet` 检测到了不同的编码——一种常用于日文字符的编码。让我们尝试使用 Polars 的“EUC-JP”编码：

```
pl.read_csv("data/directors.csv", encoding="EUC-JP")
```

```
shape: (4, 3)
┌───────────┬──────┬──────────┐
│ name      │ born │ country  │
│ ---       │ ---  │ ---      │
│ str       │ i64  │ str      │
╞═══════════╪══════╪══════════╡
│ 深作      │ 1930 │ 日本     │
│ Verhoeven │ 1938 │ オランダ │
│ 宮崎      │ 1942 │ 日本     │
│ Tarantino │ 1963 │ 米国     │
└───────────┴──────┴──────────┘
```

现在这是正确的。相信我们，我们已经验证过了。

结论：你最好不要猜测文件的编码。这不仅适用于 CSV 文件，也适用于所有基于文本的文件，包括 JSON、XML 和 HTML。

#### 读取 Excel 电子表格

虽然 CSV 在数据密集型、程序化和分析场景中很常见，但 Excel 电子表格在商业场景中很常见，这些场景通常涉及手动数据检查、数据录入和基本分析。

它们可能包含复杂的数据、标记、公式和图表。尽管这些功能对商业应用很有用，但它们可能会妨碍将电子表格读入 Polars。理想情况下，电子表格应仅包含矩形形状的数据，就像 CSV 文件一样。

要将 Excel 电子表格读入 DataFrame，Polars 可以使用 `calamine`、`xlsx2csv` 或 `openpyxl` 包。（有关如何安装这些包的说明，请参阅第 2 章。）`calamine` 包是默认选项，它是一个基于 Rust 的包，能够以惊人的速度序列化和反序列化电子表格。`xlsx2csv` 包使用 Polars 的 `pl.read_csv()` 功能将 Excel 文件转换为内存中的 CSV 文件。`openpyxl` 包比其他两个包慢得多，但支持自动类型推断，这使其在其他包无法成功读取 Excel 文件的某些边缘情况下很有用。在我们的示例中，你将使用默认的 `calamine`。

让我们读取 `data/top-2000-2023.xlsx`，这是一个来自 Top2000 的电子表格，Top2000 是一个荷兰年度广播节目。它包含了 2023 年由该电台听众投票选出的 2000 首最受欢迎的歌曲。

```
songs = pl.read_excel("data/top2000-2023.xlsx")  
songs
```

![1](img/#ch06.xhtml_co_python_polars__the_definitive_guide_CO14-1)

荷兰语列名翻译为排名、标题、艺术家和年份。（有趣的事实：荷兰语是继弗里斯语之后与英语最接近的亲属语言。）




```
shape: (2_000, 4)
┌─────────┬───────────────────────┬────────────────┬──────┐
│ positie │ titel                 │ artiest        │ jaar │
│ ---     │ ---                   │ ---            │ ---  │
│ i64     │ str                   │ str            │ i64  │
╞═════════╪═══════════════════════╪════════════════╪══════╡
│ 1       │ Bohemian Rhapsody     │ Queen          │ 1975 │
│ 2       │ Roller Coaster        │ Danny Vera     │ 2019 │
│ 3       │ Hotel California      │ Eagles         │ 1977 │
│ 4       │ Piano Man             │ Billy Joel     │ 1974 │
│ 5       │ Fix You               │ Coldplay       │ 2005 │
│ …       │ …                     │ …              │ …    │
│ 1996    │ Charlie Brown         │ Coldplay       │ 2011 │
│ 1997    │ Beast Of Burden       │ Bette Midler   │ 1984 │
│ 1998    │ It Was A Very Good Y… │ Frank Sinatra  │ 1968 │
│ 1999    │ Hou Van Mij           │ 3JS            │ 2008 │
│ 2000    │ Drivers License       │ Olivia Rodrigo │ 2021 │
└─────────┴───────────────────────┴────────────────┴──────┘
```

表 6-3 列出了一些常用参数。

表 6-3. 函数 `pl.read_excel()` 的常用参数

| 参数 | 描述 |
| --- | --- |
| `source` | 文件路径或类文件对象。 |
| `sheet_id` | 要转换的工作表编号（0 表示所有工作表）。如果未指定此参数和 `sheet_name`，则默认为 1。如果选择了多个工作表，该函数将返回一个字典，其中键是工作表名称，值是 Dataframe。 |
| `sheet_name` | 要转换的工作表名称。不能与 `sheet_id` 同时使用。 |
| `engine` | 用于处理 Excel 文件的包。可以是 `calamine`、`xlsx2csv` 或 `openpyxl`。 |
| `engine_options` | 传递给引擎构造函数的附加选项。（对 `calamine` 无效。） |
| `read_options` | 传递给引擎读取文件函数的附加选项。（对 `openpyxl` 无效。） |
| `has_header` | 文件是否使用表头。 |

如果你发现 `pl.read_excel()` 无法直接处理你的电子表格文件，我们建议你尝试使用 `openpyxl` 或 `xlsx2csv` 引擎，并根据需要调整 `engine_options`。你可以参考[文档](https://docs.pola.rs/api/python/dev/reference/api/polars.read_excel.xhtml)了解高级选项。

#### 处理多个文件

如果你的数据分布在多个文件中，并且这些文件都具有相同的格式和模式，你或许可以一次性读取它们。

例如，让我们考虑三家公司的每日股票信息：ASML Holding N.V. (ASML)、NVIDIA Corporation (NVDA) 和 Taiwan Semiconductor Manufacturing Company Limited (TSM)。数据被分割成多个 CSV 文件，即每家公司每年一个文件。文件按照 `data/stock/<symbol>/<year>.csv` 的模式命名。例如：`data/stock/nvda/2010.csv` 和 `data/stock/asml/2022.csv`。

由于这些文件具有相同的格式和模式，你可以使用 *globbing 模式*。Globbing 模式可以包含充当通配符的特殊字符，例如：

*   星号（`*`），匹配字符串中的零个或多个字符。例如，模式 `*.csv` 将匹配任何以 `.csv` 结尾的文件名。

*   问号（`?`），精确匹配一个字符。例如，模式 `file?.csv` 将匹配像 `file1.csv` 或 `fileA.csv` 这样的文件，但不会匹配 `file12.csv`。

*   方括号（`[]`），匹配某个集合或范围内的一个字符。例如，`file-[ab].csv` 匹配 `file-a.csv` 和 `file-b.csv`。模式 `file-[0-9].csv` 匹配 `file-0.csv`、`file-1.csv`、`file-2.csv` 直到 `file-9.csv`。

要读取 2010 年至 2019 年的 NVIDIA 股票数据，请使用以下模式：

```
pl.read_csv("data/stock/nvda/201?.csv")
```

```
shape: (2_516, 8)
┌────────┬────────────┬───────────┬───┬───────────┬───────────┬──────────┐
│ symbol │ date       │ open      │ … │ close     │ adj close │ volume   │
│ ---    │ ---        │ ---       │   │ ---       │ ---       │ ---      │
│ str    │ str        │ f64       │   │ f64       │ f64       │ i64      │
╞════════╪════════════╪═══════════╪═══╪═══════════╪═══════════╪══════════╡
│ NVDA   │ 2010-01-04 │ 4.6275    │ … │ 4.6225    │ 4.240429  │ 80020400 │
│ NVDA   │ 2010-01-05 │ 4.605     │ … │ 4.69      │ 4.30235   │ 72864800 │
│ NVDA   │ 2010-01-06 │ 4.6875    │ … │ 4.72      │ 4.32987   │ 64916800 │
│ NVDA   │ 2010-01-07 │ 4.695     │ … │ 4.6275    │ 4.245015  │ 54779200 │
│ NVDA   │ 2010-01-08 │ 4.59      │ … │ 4.6375    │ 4.254189  │ 47816800 │
│ …      │ …          │ …         │ … │ …         │ …         │ …        │
│ NVDA   │ 2019-12-24 │ 59.549999 │ … │ 59.654999 │ 59.422798 │ 13886400 │
│ NVDA   │ 2019-12-26 │ 59.689999 │ … │ 59.797501 │ 59.564739 │ 18285200 │
│ NVDA   │ 2019-12-27 │ 59.950001 │ … │ 59.217499 │ 58.987    │ 25464400 │
│ NVDA   │ 2019-12-30 │ 58.997501 │ … │ 58.080002 │ 57.853928 │ 25805600 │
│ NVDA   │ 2019-12-31 │ 57.724998 │ … │ 58.825001 │ 58.596027 │ 23100400 │
└────────┴────────────┴───────────┴───┴───────────┴───────────┴──────────┘
```

要读取 `data/stock` 目录中的所有 CSV 文件，请使用两个星号，因为它们位于不同的子目录中：

```
all_stocks = pl.read_csv("data/stock/**/*.csv")
all_stocks
```

```
shape: (18_476, 8)
┌────────┬────────────┬────────────┬───┬────────────┬────────────┬──────────┐
│ symbol │ date       │ open       │ … │ close      │ adj close  │ volume   │
│ ---    │ ---        │ ---        │   │ ---        │ ---        │ ---      │
│ str    │ str        │ f64        │   │ f64        │ f64        │ i64      │
╞════════╪════════════╪════════════╪═══╪════════════╪════════════╪══════════╡
│ ASML   │ 1999-01-04 │ 11.765625  │ … │ 12.140625  │ 7.522523   │ 1801867  │
│ ASML   │ 1999-01-05 │ 11.859375  │ … │ 13.96875   │ 8.655257   │ 8241600  │
│ ASML   │ 1999-01-06 │ 14.25      │ … │ 16.875     │ 10.456018  │ 16400267 │
│ ASML   │ 1999-01-07 │ 14.742188  │ … │ 16.851563  │ 10.441495  │ 17722133 │
│ ASML   │ 1999-01-08 │ 16.078125  │ … │ 15.796875  │ 9.787995   │ 10696000 │
│ …      │ …          │ …          │ … │ …          │ …          │ …        │
│ TSM    │ 2023-06-26 │ 102.019997 │ … │ 100.110001 │ 99.125954  │ 8560000  │
│ TSM    │ 2023-06-27 │ 101.150002 │ … │ 102.080002 │ 101.076591 │ 9732000  │
│ TSM    │ 2023-06-28 │ 100.5      │ … │ 100.919998 │ 99.927986  │ 8160900  │
│ TSM    │ 2023-06-29 │ 101.339996 │ … │ 100.639999 │ 99.650742  │ 7383900  │
│ TSM    │ 2023-06-30 │ 101.400002 │ … │ 100.919998 │ 99.927986  │ 11701700 │
└────────┴────────────┴────────────┴───┴────────────┴────────────┴──────────┘
```

如果你无法通过 globbing 模式表达要读取的文件，那么你可以使用手动方法：

1.  构建要读取的文件名列表。

2.  使用适当的 Polars 函数（例如 `pl.read_csv()`）读取这些文件。

3.  使用 `pl.concat()` 函数合并 Polars DataFrames。

这是一个读取所有闰年 ASML 股票数据的示例：

```
import calendar

filenames = [
    f"data/stock/asml/{year}.csv"
    for year in range(1999, 2024)
    if calendar.isleap(year)
]

filenames
```

```
['data/stock/asml/2000.csv',
 'data/stock/asml/2004.csv',
 'data/stock/asml/2008.csv',
 'data/stock/asml/2012.csv',
 'data/stock/asml/2016.csv',
 'data/stock/asml/2020.csv']
```

```
pl.concat(pl.read_csv(f) for f in filenames)
```




#### 读取 Parquet

Parquet 格式是一种列式存储文件格式，专为在 Apache Spark、DuckDB 以及 Polars 等大数据处理框架中使用而优化。虽然 Parquet 旨在实现高效的磁盘存储，但它通过具有可比的列式数据表示，与 Polars 所基于的 Apache Arrow 内存格式相辅相成，从而允许在磁盘和内存之间无缝过渡，我们将在第 18 章中讨论这一点。

与 CSV 和 Excel 等基于行的格式相比，Parquet 在读写大型数据集时效率更高，尤其是在查询特定列时。此外，Parquet 支持复杂的嵌套数据结构，而 CSV 和 Excel 通常是扁平的，这使得 Parquet 成为处理复杂数据集的更通用选择。Parquet 文件还包含数据的模式，从而消除了读取 CSV 文件时可能出现的错误。

以下是使用纽约市黄色出租车行程数据的示例：

```
%time
trips = pl.read_parquet("data/taxi/yellow_tripdata_*.parquet")
trips
```

```
CPU times: user 2 μs, sys: 0 ns, total: 2 μs
Wall time: 4.05 μs
shape: (39_656_098, 19)
┌──────────┬──────────────────────┬───┬──────────────────────┬─────────────┐
│ VendorID │ tpep_pickup_datetime │ … │ congestion_surcharge │ airport_fee │
│ ---      │ ---                  │   │ ---                  │ ---         │
│ i64      │ datetime[ns]         │   │ f64                  │ f64         │
╞══════════╪══════════════════════╪═══╪══════════════════════╪═════════════╡
│ 1        │ 2022-01-01 00:35:40  │ … │ 2.5                  │ 0.0         │
│ 1        │ 2022-01-01 00:33:43  │ … │ 0.0                  │ 0.0         │
│ 2        │ 2022-01-01 00:53:21  │ … │ 0.0                  │ 0.0         │
│ 2        │ 2022-01-01 00:25:21  │ … │ 2.5                  │ 0.0         │
│ 2        │ 2022-01-01 00:36:48  │ … │ 2.5                  │ 0.0         │
│ …        │ …                    │ … │ …                    │ …           │
│ 2        │ 2022-12-31 23:46:00  │ … │ null                 │ null        │
│ 2        │ 2022-12-31 23:13:24  │ … │ null                 │ null        │
│ 2        │ 2022-12-31 23:00:49  │ … │ null                 │ null        │
│ 1        │ 2022-12-31 23:02:50  │ … │ null                 │ null        │
│ 2        │ 2022-12-31 23:00:15  │ … │ null                 │ null        │
└──────────┴──────────────────────┴───┴──────────────────────┴─────────────┘
```

#### 对速度的需求

在我们普通的笔记本电脑上，使用 `pl.read_parquet()` 读取近 4000 万行数据仅需几微秒。你可以使用 Jupyter 的 `%time` 魔术命令来测量在你的机器上所需的时间。

表 6-4 列出了一些用于读取 Parquet 文件的常用参数。

表 6-4. 函数 `pl.read_parquet()` 的常用参数

| 参数 | 描述 |
| --- | --- |
| `source` | 文件路径或类文件对象。如果路径是目录，则将读取该目录中的所有文件。 |
| `columns` | 要选择的列。接受列索引列表（从零开始）或列名列表。 |
| `n_rows` | 读取 `n_rows` 行后停止从 Parquet 文件读取。仅在 `use_pyarrow=False` 时有效。 |
| `use_pyarrow` | 使用 pyarrow 而不是 Rust 原生的 Parquet 读取器。pyarrow 读取器更稳定（默认：`False`）。 |

Parquet 的速度和健壮性使其成为处理 DataFrame 时的最佳文件格式，恕我们直言。在本书的其余部分，你将看到更多关于它的内容。

#### 读取 JSON 和 NDJSON

在本节中，我们将讨论如何读取 JavaScript 对象表示法（JSON）及其近亲换行符分隔 JSON（NDJSON）。

##### JSON

JSON 是一种易于人类读写、也易于机器解析和生成的文本格式。与 CSV 和 Excel 不同，JSON 可以包含嵌套数据结构。这种灵活性使其成为 API、NoSQL 数据库和配置文件的热门选择。

让我们看看 `data/pokedex.json` 的原始内容：

```
!cat data/pokedex.json
```

```
{
  "pokemon": [{
    "id": 1,
    "num": "001",
    "name": "Bulbasaur",
    "img": "http://www.serebii.net/pokemongo/pokemon/001.png",
    "type": [
      "Grass",
      "Poison"
    ],
    "height": "0.71 m",
    "weight": "6.9 kg",
    "candy": "Bulbasaur Candy",
    "candy_count": 25,
    "egg": "2 km",
    "spawn_chance": 0.69,
    "avg_spawns": 69,
    "spawn_time": "20:00",
    "multipliers": [1.58],
    "weaknesses": [
      "Fire",
      "Ice",
      "Flying",
      "Psychic"
    ],
    "next_evolution": [{
      "num": "002",
      "name": "Ivysaur"
    }, {
      "num": "003",
      "name": "Venusaur"
    }]
  }, {
… with 4053 more lines
```

这个 JSON 文件以左花括号开始，以右花括号结束，这意味着整个文件是一个 JSON 对象。正是这些花括号使得 JSON 能够高度嵌套。

该对象有一个键 `pokemon`，其值是一个对象列表。前 33 行也显示了第一个宝可梦对象，即 `Bulbasaur`。这个对象本身又有一些包含其他对象的键。同样，这种灵活性有许多优点，但正如你接下来将看到的，在使用 Polars 读取它时也会带来一些挑战。

那么，让我们看看将这个 JSON 文件读入 Polars DataFrame 时会发生什么：

```
pokedex = pl.read_json("data/pokedex.json")
pokedex
```

```
shape: (1, 1)
┌──────────────────────────────────────────────────────────────────────────────┐
│ pokemon                                                                      │
│ ---                                                                          │
│ list[struct[17]]                                                             │
╞══════════════════════════════════════════════════════════════════════════════╡
│ [{1,"001","Bulbasaur","http://www.serebii.net/pokemongo/pokemon/001.png",["G │
│ rass", "Poison"],"0.71 m","6.9 kg","Bulbasaur Candy","2 km",0.69,69.0,"20:0… │
└──────────────────────────────────────────────────────────────────────────────┘
```

注意到所有内容都被读取为单个值了吗？这是因为 JSON 对象只有一个名为 `pokemon` 的键，其值是一个对象列表。Polars 不会对如何将嵌套结构展平为矩形形状做任何假设。



幸运的是，Polars 提供了两种手动展平数据的方法：`df.explode()` 用于将列表中的每个元素转换为新行，`df.unnest()` 用于将对象的每个键转换为新列。我们将在第 12 章中更详细地讨论这两种方法。现在，让我们将宝可梦图鉴数据展平到一定程度：

```python
(
    pokedex.explode("pokemon")
    .unnest("pokemon")
    .select("id", "name", "type", "height", "weight")
)
```

```
shape: (151, 5)
┌─────┬────────────┬──────────────────────┬────────┬──────────┐
│ id  │ name       │ type                 │ height │ weight   │
│ --- │ ---        │ ---                  │ ---    │ ---      │
│ i64 │ str        │ list[str]            │ str    │ str      │
╞═════╪════════════╪══════════════════════╪════════╪══════════╡
│ 1   │ Bulbasaur  │ ["Grass", "Poison"]  │ 0.71 m │ 6.9 kg   │
│ 2   │ Ivysaur    │ ["Grass", "Poison"]  │ 0.99 m │ 13.0 kg  │
│ 3   │ Venusaur   │ ["Grass", "Poison"]  │ 2.01 m │ 100.0 kg │
│ 4   │ Charmander │ ["Fire"]             │ 0.61 m │ 8.5 kg   │
│ 5   │ Charmeleon │ ["Fire"]             │ 1.09 m │ 19.0 kg  │
│ …   │ …          │ …                    │ …      │ …        │
│ 147 │ Dratini    │ ["Dragon"]           │ 1.80 m │ 3.3 kg   │
│ 148 │ Dragonair  │ ["Dragon"]           │ 3.99 m │ 16.5 kg  │
│ 149 │ Dragonite  │ ["Dragon", "Flying"] │ 2.21 m │ 210.0 kg │
│ 150 │ Mewtwo     │ ["Psychic"]          │ 2.01 m │ 122.0 kg │
│ 151 │ Mew        │ ["Psychic"]          │ 0.41 m │ 4.0 kg   │
└─────┴────────────┴──────────────────────┴────────┴──────────┘
```

表 6-5 列出了一些用于读取 JSON 和 NDJSON 的常用参数，我们接下来将介绍这些内容。

表 6-5. `pl.read_json()` 和 `pl.read_ndjson()` 函数的常用参数

| 参数 | 描述 |
| --- | --- |
| `source` | 文件路径或类文件对象。 |
| `schema` | DataFrame 的模式可以通过多种方式声明：(1) 作为 `{name: type}` 对的字典；如果类型为 None，则会自动推断。(2) 作为列名列表；在这种情况下，类型会自动推断。(3) 作为 `(name, type)` 对的列表；这等同于字典形式。 |
| `schema_overrides` | 支持类型规范或覆盖一个或多个列。请注意，从 `schema` 参数推断出的任何类型都将被覆盖。对于底层数据，这里给出的名称将覆盖它们。 |

##### NDJSON

NDJSON 是一种方便的格式，用于存储或流式传输结构化数据，以便逐条记录进行处理。它本质上是一个 JSON 对象的集合，由换行符分隔。

NDJSON 数据集中的每一行都是一个有效的 JSON 对象，但整个文件不是一个有效的 JSON 数组，因为换行符不是 JSON 语法的一部分。这种格式的好处在于，它允许你轻松地向数据集添加数据，并且可以高效地逐行读取数据，这在流式处理场景或处理无法一次性全部加载到内存中的大型数据集时特别有用。NDJSON 被应用于从日志文件到 RESTful API 的各种场景。

我们通过监听 Wikimedia API 的流并稍加清理，准备了 `data/wikimedia.ndjson` 文件。以下是该文件的前五行：

```bash
!cat data/wikimedia.ndjson
```

```
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
… 还有 95 行
```

同样，每一行都是一个单独的 JSON 对象。让我们仔细看看第一个：

```python
from json import loads
from pprint import pprint

with open("data/wikimedia.ndjson") as f:
    pprint(loads(f.readline()))
```

```
{'$schema': '/mediawiki/recentchange/1.0.0',
 'bot': False,
 'comment': '/* League champions, runners-up and play-off finalists */',
 'id': 1659529639,
 'length': {'new': 91166, 'old': 91108},
 'meta': {'domain': 'en.wikipedia.org',
          'dt': '2023-07-29T07:51:39Z',
          'id': '0416300b-980c-45bb-b0a2-c9d7a9e2b7eb',
          'offset': 4820784717,
          'partition': 0,
          'request_id': 'ea0541fb-4e72-4fc3-82f0-6c26651b2043',
          'stream': 'mediawiki.recentchange',
          'topic': 'eqiad.mediawiki.recentchange',
          'uri': 'https://en.wikipedia.org/wiki/EFL_Championship'},
 'minor': False,
 'namespace': 0,
 'notify_url': 'https://en.wikipedia.org/w/index.php?diff=1167689309&oldid=1166…',
 'parsedcomment': '<span dir="auto"><span class="autocomment"><a '
                  'href="/wiki/EFL_Championship#League_champions,_runners-up_an…'
                  'title="EFL_Championship">→\u200eLeague champions, '
                  'runners-up and play-off finalists</a></span></span>',
 'revision': {'new': 1167689309, 'old': 1166824248},
 'server_name': 'en.wikipedia.org',
 'server_script_path': '/w',
 'server_url': 'https://en.wikipedia.org',
 'timestamp': 1690617099,
 'title': 'EFL Championship',
 'title_url': 'https://en.wikipedia.org/wiki/EFL_Championship',
 'type': 'edit',
 'user': '87.12.215.232',
 'wiki': 'enwiki'}
```

请注意，这个 JSON 对象是轻微嵌套的。三个键，即 `length`、`meta` 和 `revision`，包含多个键值对。让我们看看 Polars 如何使用 `pl.read_ndjson()` 函数加载这些数据：

```python
wikimedia = pl.read_ndjson("data/wikimedia.ndjson")
wikimedia
```

```
shape: (100, 20)
┌─────────────────────┬─────────────────────┬───┬────────┬─────────────────────┐
│ $schema             │ meta                │ … │ wiki   │ parsedcomment       │
│ ---                 │ ---                 │   │ ---    │ ---                 │
│ str                 │ struct[9]           │   │ str    │ str                 │
╞═════════════════════╪═════════════════════╪═══╪════════╪═════════════════════╡
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ <span dir="auto"><… │
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │                     │
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ <span dir="auto"><… │
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ Nominated for dele… │
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ Rescuing 1 sources… │
│ …                   │ …                   │ … │ …      │ …                   │
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ <span dir="auto"><… │
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ Ce                  │
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │                     │
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │                     │
│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ <span dir="auto"><… │
└─────────────────────┴─────────────────────┴───┴────────┴─────────────────────┘
```

就像处理宝可梦图鉴数据一样，你可以使用 `df.unnest()` 方法将键转换为新列。

```python
(
    wikimedia.rename({"id": "edit_id"})
    .unnest("meta")
    .select("timestamp", "title", "user", "comment")
)
```



```
shape: (100, 4)
┌────────────┬────────────────────┬────────────────────┬────────────────────┐
│ 时间戳     │ 标题               │ 用户               │ 评论               │
│ ---        │ ---                │ ---                │ ---                │
│ i64        │ str                │ str                │ str                │
╞════════════╪════════════════════╪════════════════════╪════════════════════╡
│ 1690617099 │ 英格兰足球冠军联赛 │ 87.12.215.232      │ /* 联赛冠军…       │
│ 1690617102 │ 林相俊             │ Preferwiki         │                    │
│ 1690617104 │ 更高               │ Ss112              │ /* 专辑 */ 添加    │
│ 1690617104 │ 国际宝可梦…        │ Piotrus            │ 被提名删除…        │
│ 1690617105 │ 阿卜杜勒·哈米德…  │ InternetArchiveBo… │ 拯救 1 个来源…     │
│ …          │ …                  │ …                  │ …                  │
│ 1690617238 │ 哈弗林居民…        │ MRSC               │ /* 2018 年选举…    │
│ 1690617235 │ 奥尔哈·哈尔兰      │ 2603:7000:2101:AA… │ Ce                 │
│ 1690617238 │ 武吉巴都县         │ Pangalau           │                    │
│ 1690617239 │ 用户:IDK1213safas… │ 94.101.29.27       │                    │
│ 1690617234 │ 公交线路列表…      │ Pedroperezhumbert… │ /* 非伦敦交通局…   │
└────────────┴────────────────────┴────────────────────┴────────────────────┘
```

请注意，你需要将 `id` 列重命名为 `edit_id`，否则 `df.unnest()` 会因列名重复而失败。Polars 要求所有列名唯一，以便更高效地应用表达式。这有时需要在列最终出现在你的 DataFrame 中两次之前对其进行重命名。在这种情况下，包含 `id` 字段的 `meta` 结构体被转换为一个列，而此时已经存在一个名为 `id` 的列。

#### 其他文件格式

Polars 还支持 Arrow IPC（Feather 版本 2）、Apache Avro、Delta Lake 表和 PyArrow 数据集等格式。对于这些格式，请分别使用 `pl.read_ipc()`、`pl.read_avro()`、`pl.read_delta` 和 `pl.scan_pyarrow_dataset()` 函数。

如果你有一个 Polars 不支持的文件，那么 Pandas 或许能帮上忙。Pandas 已经存在超过 14 年，因此它支持更多格式也就不足为奇了。你可以使用 `pl.from_pandas()` 将 Pandas DataFrame 转换为 Polars DataFrame。以下是从 HTML 页面读取表格的示例：

```python
import pandas as pd

url = "https://en.wikipedia.org/wiki/List_of_Latin_abbreviations"
pl.from_pandas(pd.read_html(url)[0])
```

![1](img/#ch06.xhtml_co_python_polars__the_definitive_guide_CO15-1)

由于页面包含多个表格，你需要选择正确的那一个。

```
shape: (63, 4)
┌──────────────┬───────────────┬────────────────────┬────────────────────┐
│ 缩写         │ 拉丁语        │ 翻译               │ 用法和备注         │
│ ---          │ ---           │ ---                │ ---                │
│ str          │ str           │ str                │ str                │
╞══════════════╪═══════════════╪════════════════════╪════════════════════╡
│ AD           │ anno Domini   │ "公元…             │ 用于标记或…        │
│ a.i.         │ ad interim    │ "暂时"             │ 用于商业…          │
│ a.m.         │ ante meridiem │ "午前"[1…          │ 用于十二小时…      │
│ ca. c.       │ circa         │ "大约"，"约"…      │ 与日期一起使用…    │
│ Cap.         │ capitulus     │ "章节"             │ 用于章节前…        │
│ …            │ …             │ …                  │ …                  │
│ SOS          │ si opus sit   │ "如有需要"         │ 处方中常用…        │
│ sic          │ sic           │ "如此"             │ 引用时使用…        │
│ stat.        │ statim        │ "立即"             │ 常用于医学…        │
│ viz.         │ videlicet     │ "即"，"就是"…      │ 与…形成对比…       │
│ vs. v.       │ versus        │ "对抗"             │ 有时不…            │
└──────────────┴───────────────┴────────────────────┴────────────────────┘
```

除了 HTML，Pandas（而非 Polars）还支持读取固定宽度文本文件、HDF5、ORC、SAS、SPSS、Stata、XML 和其他格式。其中一些格式需要安装额外的包。例如，上面的 HTML 示例需要 `lxml` 包。更多信息请参阅 [Pandas 用户指南中的 IO 工具部分](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.xhtml)。

#### 查询数据库

Polars 提供了一种便捷的方式来与关系型数据库交互，使用 `pl.read_database()` 函数。此函数允许你直接执行 SQL 查询并将结果作为 DataFrame 检索。Polars 支持从各种关系型数据库检索数据，包括 Postgres、MsSQL、MySQL、Oracle、SQLite 和 BigQuery。

`pl.read_database()` 函数需要一个 SQL 查询和一个连接字符串。连接字符串允许你指定数据库的类型、位置，以及（如果需要）你的凭据。例如，连接到 Postgres 数据库的连接字符串遵循以下模式：`postgres://username:password@server:port/database`。

数据库通常运行在其他地方（或至少在单独的进程中），并且通常需要凭据。然而，SQLite 数据库只是一个单独的本地文件。因此，为了方便起见，我们将使用 SQLite 数据库来演示 Polars 如何查询数据库。对于其他类型的数据库，过程是相同的，只是你需要指定不同的连接字符串，并且可能使用不同的 SQL 方言。

你将使用 Sakila 数据库，这是一个最初由 MySQL 开发团队开发的示例数据库，后来由 Bradley Grant [移植到 SQLite](https://github.com/bradleygrant/sakila-sqlite3)。以下查询选择了 10 个虚构的电影标题，以及每个电影的类别、评级和长度：

```python
pl.read_database_uri(
    query="""
    SELECT
        f.film_id,
        f.title,
        c.name AS category,
        f.rating,
        f.length / 60.0 AS length
    FROM
        film AS f,
        film_category AS fc,
        category AS c
    WHERE
        fc.film_id = f.film_id
        AND fc.category_id = c.category_id
    LIMIT 10
    """,
    uri="sqlite:::data/sakila.db",
)
```

```
shape: (10, 5)
┌─────────┬──────────────────┬─────────────┬────────┬──────────┐
│ film_id │ 标题             │ 类别        │ 评级   │ 长度     │
│ ---     │ ---              │ ---         │ ---    │ ---      │
│ i64     │ str              │ str         │ str    │ f64      │
╞═════════╪══════════════════╪═════════════╪════════╪══════════╡
│ 1       │ ACADEMY DINOSAUR │ 纪录片      │ PG     │ 1.433333 │
│ 2       │ ACE GOLDFINGER   │ 恐怖片      │ G      │ 0.8      │
│ 3       │ ADAPTATION HOLES │ 纪录片      │ NC-17  │ 0.833333 │
│ 4       │ AFFAIR PREJUDICE │ 恐怖片      │ G      │ 1.95     │
│ 5       │ AFRICAN EGG      │ 家庭片      │ G      │ 2.166667 │
│ 6       │ AGENT TRUMAN     │ 外语片      │ PG     │ 2.816667 │
│ 7       │ AIRPLANE SIERRA  │ 喜剧片      │ PG-13  │ 1.033333 │
│ 8       │ AIRPORT POLLOCK  │ 恐怖片      │ R      │ 0.9      │
│ 9       │ ALABAMA DEVIL    │ 恐怖片      │ PG-13  │ 1.9      │
│ 10      │ ALADDIN CALENDAR │ 运动片      │ NC-17  │ 1.05     │
└─────────┴──────────────────┴─────────────┴────────┴──────────┘
```

如果 SQL 不是你的菜，但你仍然需要从数据库读取数据，你可以使用一个或多个 `SELECT * FROM table` 查询来选择所有内容，然后在 Polars 中继续处理。以下三个 SQL 查询和 Polars 代码产生的结果与上面的单个 SQL 查询相同：



```
db = "sqlite:::data/sakila.db"
films = pl.read_database_uri("SELECT * FROM film", db)
film_categories = pl.read_database_uri("SELECT * FROM film_category", db)
categories = pl.read_database_uri("SELECT * FROM category", db)

(
    films.join(film_categories, on="film_id", suffix="_fc")
    .join(categories, on="category_id", suffix="_c")
    .select(
        "film_id",
        "title",
        pl.col("name").alias("category"),
        "rating",
        pl.col("length") / 60,
    )
    .limit(10)
)
```

```
shape: (10, 5)
┌─────────┬──────────────────┬─────────────┬────────┬──────────┐
│ film_id │ title            │ category    │ rating │ length   │
│ ---     │ ---              │ ---         │ ---    │ ---      │
│ i64     │ str              │ str         │ str    │ f64      │
╞═════════╪══════════════════╪═════════════╪════════╪══════════╡
│ 1       │ ACADEMY DINOSAUR │ Documentary │ PG     │ 1.433333 │
│ 2       │ ACE GOLDFINGER   │ Horror      │ G      │ 0.8      │
│ 3       │ ADAPTATION HOLES │ Documentary │ NC-17  │ 0.833333 │
│ 4       │ AFFAIR PREJUDICE │ Horror      │ G      │ 1.95     │
│ 5       │ AFRICAN EGG      │ Family      │ G      │ 2.166667 │
│ 6       │ AGENT TRUMAN     │ Foreign     │ PG     │ 2.816667 │
│ 7       │ AIRPLANE SIERRA  │ Comedy      │ PG-13  │ 1.033333 │
│ 8       │ AIRPORT POLLOCK  │ Horror      │ R      │ 0.9      │
│ 9       │ ALABAMA DEVIL    │ Horror      │ PG-13  │ 1.9      │
│ 10      │ ALADDIN CALENDAR │ Sports      │ NC-17  │ 1.05     │
└─────────┴──────────────────┴─────────────┴────────┴──────────┘
```

当你采用这种方法时，需要考虑将传输多少数据。为了获得更好的性能，通常最好让数据库尽可能多地完成工作，并且只选择你需要的列。

#### 写入数据

Python Polars 在将数据写入文件时提供了多种方法。理解每种格式的细微差别有助于你根据特定的数据需求做出明智的选择。

##### CSV 格式

写入数据最受欢迎的选择之一是 CSV 格式。CSV 因其普遍的认可度和与大量软件及工具的兼容性而脱颖而出。要将 DataFrame 保存为此格式，你可以使用 `df.write_csv()` 方法：

```
all_stocks.write_csv("data/all_stocks.csv")
```

表 6-6 列出了一些用于写入 CSV 文件的常用参数。

表 6-6\. `df.write_csv()` 方法的常用参数

| 参数 | 描述 |
| --- | --- |
| `file` | 要将 DataFrame 写入的文件路径。如果设置为 `None`（默认值），则输出将作为字符串返回。 |
| `include_header` | 是否包含表头（默认：`True`）。 |
| `separator` | 用于分隔 CSV 字段的字符（默认：`,`）。 |
| `quote` | 用于引用值的字符（默认：“`）。 |
| `null_value` | 表示缺失值的字符串（默认：空字符串）。 |

由于 CSV 是基于文本的格式，因此人类易于阅读。然而，正如你所看到的，它确实存在一些与编码、缺失数据和模式推断相关的挑战。

##### Excel 格式

如果你想以许多业务用户熟悉的格式写入数据，Excel 格式是一个最佳选择。`df.write_excel("filename.xlsx")` 方法可以实现这一点：

```
all_stocks.write_excel("data/all_stocks.xlsx")
```

表 6-7 列出了一些用于写入 Excel 文件的常用参数。

表 6-7\. `df.write_excel()` 方法的常用参数

| 参数 | 描述 |
| --- | --- |
| `worksheet` | 目标工作表的名称（默认：`Sheet1`）。 |
| `position` | Excel 表示法中的表格位置（例如：“A1”），或一个 (行,列) 整数元组。 |
| `table_style` | 命名的 Excel 表格样式，例如 “Table Style Medium 4”，或一个包含一个或多个以下键的 `{"key":value}` 选项字典：“style”、“first_column”、“last_column”、“banded_columns”、“banded_rows”。 |
| `column_widths` | 一个 `{colname:int}` 字典或单个整数，用于设置（或在自动调整时覆盖）表格列宽（以整数像素为单位）。如果给定为一个整数，则所有表格列都使用相同的值。 |

Excel 的主要优势在于其支持多工作表工作簿，并且能够直接将样式和公式合并到数据中。然而，它是一种二进制格式，这意味着直接的人类可读性受到了影响。此外，对于非常大的数据集，它并不是最佳选择，因为性能可能成为问题。

##### Parquet 格式

如果你的 DataFrame 很大，并且你需要高效的读/写机制，那么 Parquet 格式是理想的选择。使用 `df.write_parquet("filename.parquet")` 方法，你可以将数据保存在这种列式存储格式中：

```
all_stocks.write_parquet("data/all_stocks.parquet")
```

表 6-8 列出了一些用于写入 Parquet 文件的常用参数。

表 6-8\. `df.write_parquet()` 方法的常用参数

| 参数 | 描述 |
| --- | --- |
| `file` | 应将 DataFrame 写入的文件路径。 |
| `compression` | 选择 `zstd` 以获得良好的压缩性能。选择 `lz4` 以实现快速压缩和解压缩。选择 `snappy` 以在处理较旧的 Parquet 读取器时提供更好的向后兼容性保证。 |
| `compression_level` | 要使用的压缩级别。更高的压缩意味着磁盘上的文件更小。每种算法通常都有自己的选择范围。如果你想使用此功能，请务必查看文档。 |

Parquet 旨在提高效率；它压缩数据以实现最佳存储，并支持复杂的嵌套数据结构。此外，它保留了模式信息，允许一致的数据检索。然而，Parquet 不像 CSV 或 Excel 那样被普遍认可，因此你可能需要特定的工具或包来读取数据。

##### 其他考虑因素

Polars 还支持写入其他格式，如 Avro 和 JSON。在确定合适的格式时，必须权衡诸如数据的预期用途、与其他软件的兼容性、数据集的大小以及所需数据结构的复杂性等因素。

### 要点总结

在本章中，你学到了：

*   Polars 提供了广泛的功能来读取和写入各种格式的数据（例如 CSV、Excel、Parquet、JSON）。

*   Polars 如何支持高效的读/写、延迟加载以及复杂数据结构（例如嵌套 JSON、Parquet）的处理。

*   像 `calamine`、`chardet` 和 `connectorx` 这样的包有助于完成特定任务，如 Excel 读取、编码检测和数据库连接。

*   如何使用 Polars 中的定制选项来处理缺失值、字符编码和文件格式特定问题（例如 CSV 中的分隔符）。

*   如何使用通配符来读取匹配模式的多个文件，以及 explode 和 unnest 函数如何帮助管理嵌套数据。

*   对于大型数据集，Parquet 在性能方面优于 CSV 和 Excel。

掌握了这些功能，你应该能够轻松地将接下来的主题和代码示例应用到你自己的数据中。

^(1) 如果你在 Windows 上并且 `cat` 似乎不起作用，你可以改用 `type`。

^(2) 我们说“理想情况下”，因为这样就很清楚你没有指定正确的编码。

## 第三部分. 表达式

### 第七章. 表达式入门

本章的目标是介绍表达式，正是表达式使得 Polars API 如此强大和优雅。本章构成了第三部分，“表达式”其余章节的基础，我们将更详细地介绍特定表达式及其使用方法。

#### Polars 表达式与正则表达式




Polars 表达式不应与正则表达式混淆。*正则表达式*，或称 *regex*，是一串用于匹配文本的字符。例如，正则表达式 `Ppar?s` 可以匹配 `pandas` 和 `Polars`，但无法匹配 `panda` 或 `polaris`。Polars 的一些方法确实接受正则表达式，例如用于选择列的 `pl.col()` 和用于替换值的 `Expr.str.replace()`。Grant Skinner 的交互式网站 [RegExr](https://regexr.com) 和 Michael FitzGerald 的书籍 *Introducing Regular Expressions*（O'Reilly, 2012, 978-1449392680）是学习更多关于正则表达式知识的有用资源。

在 Polars 中，*表达式*是可复用的构建块，使你能够执行许多数据整理任务，包括选择现有列、创建新列、按条件筛选行以及计算聚合。简而言之，它们无处不在。

表达式功能如此丰富，我们已将其分为三章，如 图 7-1 所示。在 第 13 章 中，我们将介绍可通过所谓命名空间（在下一节解释）访问的各种方法。

![ppdg 0701](img/ppdg_0701.png)

##### 图 7-1. 众多的表达式方法被组织成三章

在本章中，你将学习：

*   什么是表达式

*   表达式可以在哪里使用

*   如何从现有列创建表达式

*   如何从字面值创建表达式

*   如何从范围创建表达式

*   如何重命名表达式

*   为什么表达式是使用 Polars 的推荐方式

#### 先看示例，再谈定义

没有上下文，很难理解表达式这个抽象概念。这就是为什么在深入定义和进一步解释之前，我们将先展示一些示例，以便你了解其工作原理。之后，我们将探讨其精确定义，并将其分解为不同的组成部分。

随后，在 第 8 章 和 第 9 章 中，你将分别学习如何扩展表达式以及如何组合它们。

#### 方法与命名空间

代表 Polars 表达式的 `pl.Expr` 类在撰写本文时拥有大约 350 个方法（！）。超过一百个表达式方法可通过 *命名空间* 访问：每个命名空间都处理特定的数据类型。

例如，`Expr.str` 命名空间包含处理字符串的方法，`Expr.dt` 命名空间包含处理时间值的方法，而 `Expr.cat` 命名空间包含处理分类的方法。这些类型及其相关方法在 第 12 章 中介绍。在本章中，我们将重点介绍表达式的基础知识和更通用的方法。

#### 通过示例理解表达式

表达式在应用时才真正大放异彩。这听起来可能显而易见，但表达式本身并不做任何事情。它们是惰性的，就像 LazyFrames 一样。在实践中，表达式通过作为参数传递给某些 DataFrame 或 LazyFrame 方法来应用。

在深入探讨表达式的细节之前，我们将通过一些示例来演示表达式：

*   使用 `df.select()` 方法选择列

*   使用 `df.with_columns()` 方法创建新列

*   使用 `df.filter()` 方法筛选行

*   使用 `df.group_by()` 方法进行聚合

*   使用 `df.sort()` 方法对行进行排序

在浏览这些示例时，请记住最重要的不是方法，而是表达式。每个方法将在其各自的章节中更详细地介绍。

我们将使用以下关于来自世界各地的 10 种美味水果^(1) 的 DataFrame：

```
fruit = pl.read_csv("data/fruit.csv")
fruit
```

```
shape: (10, 5)
┌────────────┬────────┬────────┬──────────┬───────────────┐
│ name       │ weight │ color  │ is_round │ origin        │
│ ---        │ ---    │ ---    │ ---      │ ---           │
│ str        │ i64    │ str    │ bool     │ str           │
╞════════════╪════════╪════════╪══════════╪═══════════════╡
│ Avocado    │ 200    │ green  │ false    │ South America │
│ Banana     │ 120    │ yellow │ false    │ Asia          │
│ Blueberry  │ 1      │ blue   │ false    │ North America │
│ Cantaloupe │ 2500   │ orange │ true     │ Africa        │
│ Cranberry  │ 2      │ red    │ false    │ North America │
│ Elderberry │ 1      │ black  │ false    │ Europe        │
│ Orange     │ 130    │ orange │ true     │ Asia          │
│ Papaya     │ 1000   │ orange │ false    │ South America │
│ Peach      │ 150    │ orange │ true     │ Asia          │
│ Watermelon │ 5000   │ green  │ true     │ Africa        │
└────────────┴────────┴────────┴──────────┴───────────────┘
```

我们下面演示的方法也适用于 LazyFrames，但由于我们只处理 10 行数据，使用 DataFrame 就足够了。而且由于我们不必使用 `lf.collect()` 方法来物化结果，这使得示例更简短。

##### 使用表达式选择列

你可以使用 `df.select()` 方法从 DataFrame 中选择一个或多个现有列。表达式中未提及的任何列将从输出中删除。此外，`df.select()` 方法中任何产生新列的表达式都将在结果帧中创建一个新列。以下代码片段选择水果的 `name`、`color`、`origin`、`weight`（以千克为单位）和 `is_round`：

```
fruit.select(
    pl.col("name"),  
    pl.col("^.*or.*$"),  
    pl.col("weight") / 1000,  
    "is_round",  
)
```

```
shape: (10, 5)
┌────────────┬────────┬───────────────┬────────┬──────────┐
│ name       │ color  │ origin        │ weight │ is_round │
│ ---        │ ---    │ ---           │ ---    │ ---      │
│ str        │ str    │ str           │ f64    │ bool     │
╞════════════╪════════╪═══════════════╪════════╪══════════╡
│ Avocado    │ green  │ South America │ 0.2    │ false    │
│ Banana     │ yellow │ Asia          │ 0.12   │ false    │
│ Blueberry  │ blue   │ North America │ 0.001  │ false    │
│ Cantaloupe │ orange │ Africa        │ 2.5    │ true     │
│ Cranberry  │ red    │ North America │ 0.002  │ false    │
│ Elderberry │ black  │ Europe        │ 0.001  │ false    │
│ Orange     │ orange │ Asia          │ 0.13   │ true     │
│ Papaya     │ orange │ South America │ 1.0    │ false    │
│ Peach      │ orange │ Asia          │ 0.15   │ true     │
│ Watermelon │ green  │ Africa        │ 5.0    │ true     │
└────────────┴────────┴───────────────┴────────┴──────────┘
```

![1](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO16-1)

函数 `pl.col()` 是启动表达式最常用的方式。其参数是一个引用现有列的字符串——在本例中是 `name`。

![2](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO16-2)

`pl.col()` 也接受正则表达式作为参数。这个正则表达式匹配 `color` 和 `origin` 两列，因为它们的名称都包含字符串 "or"。

![3](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO16-3)

你可以使用已经熟悉的运算符对表达式执行算术运算（加法、减法、乘法和除法）。（我们将在 第 9 章 中进一步讨论执行算术运算。）注意 Polars 如何自动将 `weight` 列从整数（`i64`）转换为浮点数（`f64`）以允许小数权重。

![4](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO16-4)




方法 `df.select()` 也接受字符串来引用现有列。这可能很方便，因为你可以少打一些字。然而，由于字符串不是表达式，你无法对其应用任何算术或其他操作。

##### 使用表达式创建新列

通过方法 `df.with_columns()`，你可以基于现有列或从头开始创建一个或多个列，并将它们添加到现有数据框中。在这个例子中，我们向 `fruit` 数据框添加了两列：一列指示某个水果是否是水果（这显然总是 `True`），另一列指示某个水果是否是浆果（基于其名称）：

```
fruit.with_columns(
    pl.lit(True).alias("is_fruit"),  
    is_berry=pl.col("name").str.ends_with("berry"),  
)
```

```
shape: (10, 7)
┌────────────┬────────┬────────┬──────────┬─────────────┬──────────┬──────────┐
│ name       │ weight │ color  │ is_round │ origin      │ is_fruit │ is_berry │
│ ---        │ ---    │ ---    │ ---      │ ---         │ ---      │ ---      │
│ str        │ i64    │ str    │ bool     │ str         │ bool     │ bool     │
╞════════════╪════════╪════════╪══════════╪═════════════╪══════════╪══════════╡
│ Avocado    │ 200    │ green  │ false    │ South Amer… │ true     │ false    │
│ Banana     │ 120    │ yellow │ false    │ Asia        │ true     │ false    │
│ Blueberry  │ 1      │ blue   │ false    │ North Amer… │ true     │ true     │
│ Cantaloupe │ 2500   │ orange │ true     │ Africa      │ true     │ false    │
│ Cranberry  │ 2      │ red    │ false    │ North Amer… │ true     │ true     │
│ Elderberry │ 1      │ black  │ false    │ Europe      │ true     │ true     │
│ Orange     │ 130    │ orange │ true     │ Asia        │ true     │ false    │
│ Papaya     │ 1000   │ orange │ false    │ South Amer… │ true     │ false    │
│ Peach      │ 150    │ orange │ true     │ Asia        │ true     │ false    │
│ Watermelon │ 5000   │ green  │ true     │ Africa      │ true     │ false    │
└────────────┴────────┴────────┴──────────┴─────────────┴──────────┴──────────┘
```

![1](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO17-1)

通过函数 `pl.lit()`，你可以基于一个字面值（如 `True`）开始一个表达式。方法 `Expr.alias()` 允许你为新列命名并重命名现有列。

![2](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO17-2)

`Expr.str.ends_with()` 方法是 `str` 命名空间中众多字符串方法之一。如前所述，这些将在第 12 章中介绍。这里我们使用关键字语法，而不是 `Expr.alias()` 方法，来指定列名 `is_berry`。

##### 命名列

在前面的例子中，我们使用了两种方式来指定列名。

首先，我们使用 `Expr.alias()` 方法重命名表达式，这反过来决定了列的名称。在这种情况下，名称与表达式本身相关联，无论它在哪里使用。

其次，我们使用关键字语法直接指定新列的名称。在这种情况下，名称仅限于使用该表达式的上下文。

有些情况下关键字语法是不可行的。当你开始使用一个关键字时，所有后续的参数（表达式）也必须是关键字参数。关键字必须是有效的 Python 名称，这意味着它不能以数字开头，只能包含字母数字字符和下划线，并且不能是 Python 中的保留关键字，如 `class` 和 `except`。

当两种方式都使用时，关键字优先于表达式的名称。我们通常更喜欢关键字语法，因为它清晰且简洁。

##### 使用表达式过滤行

要基于表达式过滤行，请使用方法 `df.filter()`。只有表达式求值为 `True` 的行才会被保留。这个例子只保留重量超过 1000 克*并且*是圆形的水果：

```
fruit.filter(
    (pl.col("weight") > 1000)  
    & pl.col("is_round")  
)
```

```
shape: (2, 5)
┌────────────┬────────┬────────┬──────────┬────────┐
│ name       │ weight │ color  │ is_round │ origin │
│ ---        │ ---    │ ---    │ ---      │ ---    │
│ str        │ i64    │ str    │ bool     │ str    │
╞════════════╪════════╪════════╪══════════╪════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa │
│ Watermelon │ 5000   │ green  │ true     │ Africa │
└────────────┴────────┴────────┴──────────┴────────┘
```

![1](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO18-1)

现有列可以使用比较运算符（如大于 (`>`) 运算符）转换为布尔列。

![2](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO18-2)

这里我们使用逻辑与 (`&`) 运算符组合两个表达式。当且仅当两个表达式都为 `True` 时，输出才为 `True`。（我们将在第 9 章讨论逻辑运算符。）

##### 使用表达式进行聚合

*聚合*通常涉及创建行组，然后将每个组汇总为一行。这个例子基于 `origin` 列的最后部分创建组，然后计算每组的水果数量及其平均重量。注意它在两个不同的地方使用了表达式：在确定组时，以及在汇总组时：

```
fruit.group_by(pl.col("origin").str.split(" ").list.last()).agg(  
    pl.len(),  
    average_weight=pl.col("weight").mean()  
)
```

```
shape: (4, 3)
┌─────────┬─────┬────────────────┐
│ origin  │ len │ average_weight │
│ ---     │ --- │ ---            │
│ str     │ u32 │ f64            │
╞═════════╪═════╪════════════════╡
│ America │ 4   │ 300.75         │
│ Asia    │ 3   │ 133.333333     │
│ Africa  │ 2   │ 3750.0         │
│ Europe  │ 1   │ 1.0            │
└─────────┴─────┴────────────────┘
```

![1](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO19-1)

该表达式（`origin` 列的最后部分）的每个唯一值都会产生一个组。

![2](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO19-2)

由函数 `pl.len()` 创建的表达式返回组中的行数。

![3](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO19-3)

方法 `Expr.mean()` 是众多汇总数据的方法之一——将多个值转换为一个值。

我们不想说得太超前，但我们非常兴奋地告诉你，多个表达式是并行执行的——聚合和选择示例都是如此。这是 Polars 如此之快的原因之一。

##### 使用表达式对行排序

要基于一个或多个列重新排列数据框，请使用方法 `df.sort()`。这个例子根据水果名称的长度对水果进行排序：

```
fruit.sort(
    pl.col("name").str.len_bytes(),   
    descending=True,  
)
```



```
shape: (10, 5)
┌────────────┬────────┬────────┬──────────┬───────────────┐
│ name       │ weight │ color  │ is_round │ origin        │
│ ---        │ ---    │ ---    │ ---      │ ---           │
│ str        │ i64    │ str    │ bool     │ str           │
╞════════════╪════════╪════════╪══════════╪═══════════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa        │
│ Elderberry │ 1      │ black  │ false    │ Europe        │
│ Watermelon │ 5000   │ green  │ true     │ Africa        │
│ Blueberry  │ 1      │ blue   │ false    │ North America │
│ Cranberry  │ 2      │ red    │ false    │ North America │
│ Avocado    │ 200    │ green  │ false    │ South America │
│ Banana     │ 120    │ yellow │ false    │ Asia          │
│ Orange     │ 130    │ orange │ true     │ Asia          │
│ Papaya     │ 1000   │ orange │ false    │ South America │
│ Peach      │ 150    │ orange │ true     │ Asia          │
└────────────┴────────┴────────┴──────────┴───────────────┘
```

![1](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO20-1)

`str`命名空间没有`len()`方法，因为有两种确定长度的方式：`len_bytes()`或`len_chars()`。我们将在第 12 章中解释它们的区别。

![2](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO20-2)

你可以对一个实际上并不在`fruits` DataFrame 中的表达式进行排序。（虽然名称存在，但它们的*长度*并不存在。）如果你只想将新列用于排序，则无需显式添加它。

![3](img/#ch07.xhtml_co_python_polars__the_definitive_guide_CO20-3)

对于升序（默认），移除此参数或将其设置为`False`。

#### 表达式的定义

既然你已经看到了一些具体的表达式示例以及它们如何被应用，现在是时候定义表达式到底是什么了。

让我们将这个定义分解为五个部分：

Series

回顾第 4 章，Series 是具有相同数据类型的值数组，例如 64 位浮点数的`pl.Float64`或字符串的`pl.String`。你可以将 Series 视为 DataFrame 中的一列，但请记住，Series 可以独立存在，因此并不*总是*DataFrame 的一部分。

操作树

一个表达式可以由以下部分组成：单个操作、线性序列中的多个操作，以及组织成树状结构的多个操作。

图 7-2 展示了三个示例表达式。如果执行这些表达式，它们将分别生成值为 7、12 和 6 的三列。请注意，图 7-2 中的第三个图表确实是树状的。

![ppdg 0702](img/ppdg_0702.png)

##### 图 7-2。表达式是一个操作树

一般来说，所有表达式都是树状的，但它们不一定有分支或父节点。

描述

表达式只是一个描述；它本身不构造任何 Series，也没有执行自己的方法。表达式只有在作为参数传递给函数（如`pl.select()`）和方法（如`df.group_by()`）时才会被执行。然后会构造一个或多个 Series。

如果你将表达式视为一个食谱，那么操作就是步骤，而函数和方法就像厨师。

构造

你并不总是看到正在构造的 Series。构造的 Series 是否成为（或成为）DataFrame 的一部分，取决于执行表达式的函数或方法。一个例子是函数`pl.filter()`。构造的 Series 仅用于确定应保留 DataFrame 的哪些行；它不会成为新列。*构造*这个词也应该谨慎对待：如果表达式仅由引用 DataFrame 中现有列的单个操作组成，那么实际上并没有构造 Series。

一个或多个

单个表达式可以描述多个 Series 的构造。例如，函数`pl.all()`引用 DataFrame 中的所有 Series。表达式`pl.all().mul(10).name.suffix("_times_10")`将所有现有 Series 的值乘以 10，并在它们的名称后添加"_times_10"：

```
(
    pl.DataFrame({"a": [1, 2, 3], "b": [0.4, 0.5, 0.6]}).with_columns(
        pl.all().mul(10).name.suffix("_times_10")
    )
)
```

```
shape: (3, 4)
┌─────┬─────┬────────────┬────────────┐
│ a   │ b   │ a_times_10 │ b_times_10 │
│ --- │ --- │ ---        │ ---        │
│ i64 │ f64 │ i64        │ f64        │
╞═════╪═════╪════════════╪════════════╡
│ 1   │ 0.4 │ 10         │ 4.0        │
│ 2   │ 0.5 │ 20         │ 5.0        │
│ 3   │ 0.6 │ 30         │ 6.0        │
└─────┴─────┴────────────┴────────────┘
```

通过方法`Expr.meta.has_multiple_outputs()`，你可以检查一个表达式是否描述了多个 Series 的潜在构造：

```
pl.all().mul(10).name.suffix("_times_10").meta.has_multiple_outputs()
```

```
True
```

是否实际构造多个 Series 取决于它所应用的 DataFrame。如果 DataFrame 最初只有一个 Series，`pl.all()`将只构造一个 Series。

##### 表达式的属性

了解表达式的定义是一回事；理解它们在实践中如何工作是另一回事。以下是表达式值得提及的几个属性：

惰性

表达式是惰性的：它们本身什么都不做。也许惰性是它们最重要的属性，因为没有它，它们就不会拥有我们即将提到的另外四个属性。

函数和数据依赖性

表达式既依赖于执行它们的函数，也依赖于它们所应用的 DataFrame（或 LazyFrame）。函数决定了正在构造的 Series 会发生什么；DataFrame 决定了 Series 的类型和长度。

为了演示，让我们将相同的表达式（`is_orange`）传递给三个不同的函数（方法），并展示它们的输出：

```
is_orange = (pl.col("color") == "orange").alias("is_orange")

fruit.with_columns(is_orange)
```

```
shape: (10, 6)
┌────────────┬────────┬────────┬──────────┬───────────────┬───────────┐
│ name       │ weight │ color  │ is_round │ origin        │ is_orange │
│ ---        │ ---    │ ---    │ ---      │ ---           │ ---       │
│ str        │ i64    │ str    │ bool     │ str           │ bool      │
╞════════════╪════════╪════════╪══════════╪═══════════════╪═══════════╡
│ Avocado    │ 200    │ green  │ false    │ South America │ false     │
│ Banana     │ 120    │ yellow │ false    │ Asia          │ false     │
│ Blueberry  │ 1      │ blue   │ false    │ North America │ false     │
│ Cantaloupe │ 2500   │ orange │ true     │ Africa        │ true      │
│ Cranberry  │ 2      │ red    │ false    │ North America │ false     │
│ Elderberry │ 1      │ black  │ false    │ Europe        │ false     │
│ Orange     │ 130    │ orange │ true     │ Asia          │ true      │
│ Papaya     │ 1000   │ orange │ false    │ South America │ true      │
│ Peach      │ 150    │ orange │ true     │ Asia          │ true      │
│ Watermelon │ 5000   │ green  │ true     │ Africa        │ false     │
└────────────┴────────┴────────┴──────────┴───────────────┴───────────┘
```

```
fruit.filter(is_orange)
```



```
shape: (4, 5)
┌────────────┬────────┬────────┬──────────┬───────────────┐
│ name       │ weight │ color  │ is_round │ origin        │
│ ---        │ ---    │ ---    │ ---      │ ---           │
│ str        │ i64    │ str    │ bool     │ str           │
╞════════════╪════════╪════════╪══════════╪═══════════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa        │
│ Orange     │ 130    │ orange │ true     │ Asia          │
│ Papaya     │ 1000   │ orange │ false    │ South America │
│ Peach      │ 150    │ orange │ true     │ Asia          │
└────────────┴────────┴────────┴──────────┴───────────────┘
```

```
fruit.group_by(is_orange).len()
```

```
shape: (2, 2)
┌───────────┬─────┐
│ is_orange │ len │
│ ---       │ --- │
│ bool      │ u32 │
╞═══════════╪═════╡
│ false     │ 6   │
│ true      │ 4   │
└───────────┴─────┘
```

关键要点在于，你将使用相同的语法来完成不同的任务。这与表达式的下一个特性紧密相关：可复用性。

##### 可复用

表达式是 Python 对象。在前面的例子中，我们创建了表达式对象 `is_orange`，并通过将其传递给 `fruit` DataFrame 的不同方法来复用它。更进一步，我们完全可以在一个完全不同的 DataFrame 上使用相同的表达式：

```
flowers = pl.DataFrame(
    {
        "name": ["Tiger lily", "Blue flag", "African marigold"],
        "latin": ["Lilium columbianum", "Iris versicolor", "Tagetes erecta"],
        "color": ["orange", "purple", "orange"],
    }
)

flowers.filter(is_orange)
```

```
shape: (2, 3)
┌──────────────────┬────────────────────┬────────┐
│ name             │ latin              │ color  │
│ ---              │ ---                │ ---    │
│ str              │ str                │ str    │
╞══════════════════╪════════════════════╪════════╡
│ Tiger lily       │ Lilium columbianum │ orange │
│ African marigold │ Tagetes erecta     │ orange │
└──────────────────┴────────────────────┴────────┘
```

##### 表达力强

表达式确实具有很强的表达力，原因有二。首先，单个表达式可以同时操作多个 Series（列），从而实现跨不同列的简洁、强大的转换，无需重复代码。其次，表达式灵活，使得算术运算、字符串操作和过滤等复杂操作能够以可读、紧凑的形式轻松组合和链接。这种表达力使你能够有效地表达你的数据转换。

##### 高效

因为表达式是惰性求值的，你可以在执行它们之前对其进行优化。Polars 会通过分析表达式中的操作来最小化构建 Series 所需的计算次数。此外，当一个函数被赋予多个表达式时，它们会并行执行。

总而言之，表达式具有许多优良特性。让我们继续探讨如何创建表达式。

#### 创建表达式

每个表达式都始于第一个操作。一般来说，新的表达式是通过使用一个不依赖于另一个表达式的函数来创建的。一旦你有了一个表达式，你就可以继续用许多方法来构建它，并使用内联运算符（在接下来的两章中讨论）将其与其他表达式组合。让我们从现有列开始，看看创建表达式的各种方式。

##### 从现有列

创建表达式最常见的方式是引用 DataFrame 中的一个或多个现有列。毕竟，大多数时候你想转换的是你已有的数据。这可以通过函数 `pl.col()` 来完成，它接受列名、正则表达式和数据类型。这里有几个例子。

为了演示，我们使用 `df.select()` 方法执行表达式，并通过 `df.columns` 属性获取列名列表。你可以通过传递列名来引用特定列：

```
fruit.select(pl.col("color")).columns
```

```
['color']
```

如果 DataFrame 中没有具有该特定名称的列，Polars 将引发异常：

```
fruit.select(pl.col("is_smelly")).columns
```

```
ColumnNotFoundError: is_smelly

Resolved plan until failure:

	---> FAILED HERE RESOLVING 'select' <---
DF ["name", "weight", "color", "is_round"]; PROJECT */5 COLUMNS; SELECTION: None
```

正则表达式对于引用具有共同模式的多个列名特别有用。为此，正则表达式必须以脱字符（`^`）开头，并以美元符号（`$`）结尾：

```
fruit.select(pl.col("^.*or.*$")).columns
```

```
['color', 'origin']
```

使用 `pl.col("*")` 或便捷的别名 `pl.all()`，你可以引用所有列：

```
fruit.select(pl.all()).columns
```

```
['name', 'weight', 'color', 'is_round', 'origin']
```

你可以引用所有具有特定数据类型的列（例如，字符串类型为 `pl.String`）：

```
fruit.select(pl.col(pl.String)).columns
```

```
['name', 'color', 'origin']
```

你可以给 `pl.col()` 传递多个列名或数据类型：

```
fruit.select(pl.col(pl.Boolean, pl.Int64)).columns
```

```
['weight', 'is_round']
```

或者，如果更方便，你可以将它们作为列表传递：

```
fruit.select(pl.col(["name", "color"])).columns
```

```
['name', 'color']
```

###### 列选择器

在 Polars 中，你可以用来开始表达式的另一个特性是列选择器。这是基于列的属性（例如选择所有数值列，或特定数据类型的列等）选择列的推荐方式。我们将在第 10 章深入探讨它们的工作原理。

##### 从字面值

要基于某个其他 Python 值创建新的表达式，你可以使用函数 `pl.lit()`。*Lit* 是 "literal"（字面值）的缩写。接下来的几个例子使用 `pl.select()` 函数执行表达式，该函数从一个新的、空的 DataFrame 开始：

```
pl.select(pl.lit(42))
```

```
shape: (1, 1)
┌─────────┐
│ literal │
│ ---     │
│ i32     │
╞═════════╡
│ 42      │
└─────────┘
```

注意，列名确实是 `literal`。你可以使用 `Expr.alias()` 方法给这个列一个更好的名字：

```
pl.select(pl.lit(42).alias("answer"))
```

```
shape: (1, 1)
┌────────┐
│ answer │
│ ---    │
│ i32    │
╞════════╡
│ 42     │
└────────┘
```

或者，你可以使用以下关键字语法指定不同的列名：

```
pl.select(answer=pl.lit(42))
```

当你使用函数 `pl.select()` 执行这些表达式时，构建的 Series 只有一个值。然而，当你将相同的表达式执行到一个非空 DataFrame 时，Series 的长度将等于行数，因为 Polars DataFrame 中的所有列必须具有相同的长度：

```
fruit.with_columns(planet=pl.lit("Earth"))
```

```
shape: (10, 6)
┌────────────┬────────┬────────┬──────────┬───────────────┬────────┐
│ name       │ weight │ color  │ is_round │ origin        │ planet │
│ ---        │ ---    │ ---    │ ---      │ ---           │ ---    │
│ str        │ i64    │ str    │ bool     │ str           │ str    │
╞════════════╪════════╪════════╪══════════╪═══════════════╪════════╡
│ Avocado    │ 200    │ green  │ false    │ South America │ Earth  │
│ Banana     │ 120    │ yellow │ false    │ Asia          │ Earth  │
│ Blueberry  │ 1      │ blue   │ false    │ North America │ Earth  │
│ Cantaloupe │ 2500   │ orange │ true     │ Africa        │ Earth  │
│ Cranberry  │ 2      │ red    │ false    │ North America │ Earth  │
│ Elderberry │ 1      │ black  │ false    │ Europe        │ Earth  │
│ Orange     │ 130    │ orange │ true     │ Asia          │ Earth  │
│ Papaya     │ 1000   │ orange │ false    │ South America │ Earth  │
│ Peach      │ 150    │ orange │ true     │ Asia          │ Earth  │
│ Watermelon │ 5000   │ green  │ true     │ Africa        │ Earth  │
└────────────┴────────┴────────┴──────────┴───────────────┴────────┘
```



如你所见，值 `Earth` 被重复，使得 Series `planet` 的长度等于 DataFrame 的行数。只有当你向函数 `pl.lit()` 传递单个值时，值才会自动重复。当你传递的值多于一个，但少于行数时，你会得到一个错误：

```
fruit.with_columns(pl.lit(pl.Series([False, True])).alias("row_is_even"))
```

```
ShapeError: unable to add a column of length 2 to a DataFrame of height 10
```

此外，值列表 `[False, True]` 首先使用 `pl.Series()` 构造函数转换为 Series。否则，Polars 将创建一个列表列，其中每一行都包含这两个值：

```
fruit.with_columns(row_is_even=pl.lit([False, True]))
```

```
shape: (10, 6)
┌────────────┬────────┬────────┬──────────┬───────────────┬───────────────┐
│ name       │ weight │ color  │ is_round │ origin        │ row_is_even   │
│ ---        │ ---    │ ---    │ ---      │ ---           │ ---           │
│ str        │ i64    │ str    │ bool     │ str           │ list[bool]    │
╞════════════╪════════╪════════╪══════════╪═══════════════╪═══════════════╡
│ Avocado    │ 200    │ green  │ false    │ South America │ [false, true] │
│ Banana     │ 120    │ yellow │ false    │ Asia          │ [false, true] │
│ …          │ …      │ …      │ …        │ …             │ …             │
│ Peach      │ 150    │ orange │ true     │ Asia          │ [false, true] │
│ Watermelon │ 5000   │ green  │ true     │ Africa        │ [false, true] │
└────────────┴────────┴────────┴──────────┴───────────────┴───────────────┘
```

要显式重复值，指定重复次数，你可以使用函数 `pl.repeat()`。函数 `pl.zeros()` 和 `pl.ones()` 分别是 `pl.repeat(0.0)` 和 `pl.repeat(1.0)` 的别名：

```
pl.select(pl.repeat("Ella", 3).alias("umbrella"), pl.zeros(3), pl.ones(3))
```

```
shape: (3, 3)
┌──────────┬───────┬──────┐
│ umbrella │ zeros │ ones │
│ ---      │ ---   │ ---  │
│ str      │ f64   │ f64  │
╞══════════╪═══════╪══════╡
│ Ella     │ 0.0   │ 1.0  │
│ Ella     │ 0.0   │ 1.0  │
│ Ella     │ 0.0   │ 1.0  │
└──────────┴───────┴──────┘
```

请记住，每个 Series 的长度必须相同；否则你会得到一个错误：

```
fruit.with_columns(planet=pl.repeat("Earth", 9))
```

```
ShapeError: unable to add a column of length 9 to a DataFrame of height 10
```

##### 从范围创建

Polars 提供了一些便捷函数，用于创建整数、日期、时间和日期时间的范围。它们列在 表 7-1 中。

表 7-1. 创建范围的函数

| 函数 | 描述 |
| --- | --- |
| `pl.arange(…)` | 整数范围（`pl.int_range(…)` 的别名） |
| `pl.date_range(…)` | 日期范围 |
| `pl.date_ranges(…)` | 每个元素都是一个日期范围 |
| `pl.datetime_range(…)` | 日期时间范围 |
| `pl.datetime_ranges(…)` | 每个元素都是一个日期时间范围 |
| `pl.int_range(…)` | 整数范围 |
| `pl.int_ranges(…)` | 每个元素都是一个整数范围 |
| `pl.time_range(…)` | 时间范围 |
| `pl.time_ranges(…)` | 每个元素都是一个时间范围 |

以下示例演示了函数 `pl.int_range()`、其别名 `pl.arange()` 和 `pl.int_ranges()`。它还包括对方法 `Expr.list.len()` 的简要介绍，该方法计算 `int_range` 列中每个列表的元素数量：

```
pl.select(
    start=pl.int_range(0, 5), end=pl.arange(0, 10, 2).pow(2)
).with_columns(int_range=pl.int_ranges("start", "end")).with_columns(
    range_length=pl.col("int_range").list.len()
)
```

```
shape: (5, 4)
┌───────┬─────┬──────────────┬──────────────┐
│ start │ end │ int_range    │ range_length │
│ ---   │ --- │ ---          │ ---          │
│ i64   │ i64 │ list[i64]    │ u32          │
╞═══════╪═════╪══════════════╪══════════════╡
│ 0     │ 0   │ []           │ 0            │
│ 1     │ 4   │ [1, 2, 3]    │ 3            │
│ 2     │ 16  │ [2, 3, … 15] │ 14           │
│ 3     │ 36  │ [3, 4, … 35] │ 33           │
│ 4     │ 64  │ [4, 5, … 63] │ 60           │
└───────┴─────┴──────────────┴──────────────┘
```

请注意，函数 `pl.int_ranges()` 生成一个 Series，其中每个元素都是一个整数列表。函数 `pl.date_ranges`、`pl.datetime_ranges` 和 `pl.time_ranges()` 的工作方式类似，但分别用于日期、日期时间和时间：

```
from datetime import date

pl.select(
    start=pl.date_range(date(1985, 10, 21), date(1985, 10, 26)),
    end=pl.repeat(date(2021, 10, 21), 6),
).with_columns(range=pl.datetime_ranges("start", "end", interval="1h"))
```

```
shape: (6, 3)
┌────────────┬────────────┬──────────────────────────────────────────────┐
│ start      │ end        │ range                                        │
│ ---        │ ---        │ ---                                          │
│ date       │ date       │ list[datetime[μs]]                           │
╞════════════╪════════════╪══════════════════════════════════════════════╡
│ 1985-10-21 │ 2021-10-21 │ 1985-10-21 00:00:00, 1985-10-21 01:00:00, … │
│ 1985-10-22 │ 2021-10-21 │ [1985-10-22 00:00:00, 1985-10-22 01:00:00, … │
│ 1985-10-23 │ 2021-10-21 │ [1985-10-23 00:00:00, 1985-10-23 01:00:00, … │
│ 1985-10-24 │ 2021-10-21 │ [1985-10-24 00:00:00, 1985-10-24 01:00:00, … │
│ 1985-10-25 │ 2021-10-21 │ [1985-10-25 00:00:00, 1985-10-25 01:00:00, … │
│ 1985-10-26 │ 2021-10-21 │ [1985-10-26 00:00:00, 1985-10-26 01:00:00, … │
└────────────┴────────────┴──────────────────────────────────────────────┘
```

在 [第 12 章 中，我们将更详细地介绍处理时间数据（如日期和时间）。

##### 其他创建表达式的函数

有许多函数可以创建表达式。遗憾的是，我们无法在本章中涵盖所有函数。但是，为了让你了解可能性，我们将简要提及几个函数、它们的功能以及我们将在何处更详细地介绍它们。

首先，函数 `pl.len()` 顾名思义，用于计算列的长度。它最常用于使用 `df.group_by()` 方法进行聚合时。这将在 第 13 章 中介绍。

其次，函数 `pl.element()` 表示列表中的单个元素。它与方法 `Expr.list.eval()` 结合使用，以对列表中的每个元素应用表达式。我们将在 第 12 章 中更详细地解释这一点。

最后，如果你想使用 SQL 创建表达式，函数 `pl.sql_expr()` 会很方便。

##### 重命名表达式

重命名表达式——这最终决定了将要构建的 Series 的名称——非常常见。你想重命名表达式的原因有很多，包括：

*   为了更好地表达列的内容
*   为了避免重复的列名
*   为了清理列名
*   为了更改默认列名

##### 好的名称

拥有好的表达式名称与拥有好的变量名称一样重要。它们会极大地影响代码的质量。我们个人建议使用全小写的列名，并使用下划线分隔单词。这也被称为 *snake_case*。

更改表达式名称的最常用方法是 `Expr.alias()`。与表达式名称相关的其他方法可在 `Expr.name` 命名空间中找到（参见 表 7-2）。方法 `Expr.name.map_fields()`、`Expr.name.prefix_fields()` 和 `Expr.name.suffix_fields()` 只能在表达式的数据类型为 `pl.Struct` 时使用。

表 7-2. 重命名表达式的方法

| 方法 | 描述 |
| --- | --- |
| `Expr.alias(…)` | 重命名表达式。 |
| `Expr.name.keep()` | 保留表达式的原始根名称。 |




#### `Expr.name` 方法

| 方法 | 描述 |
| --- | --- |
| `Expr.name.map(…)` | 通过映射函数到根名称来重命名表达式。 |
| `Expr.name.prefix(…)` | 为表达式的根列名添加前缀。 |
| `Expr.name.suffix(…)` | 为表达式的根列名添加后缀。 |
| `Expr.name.to_lowercase()` | 将根列名转换为小写。 |
| `Expr.name.to_uppercase()` | 将根列名转换为大写。 |
| `Expr.name.map_fields(…)` | 通过映射函数到字段名来重命名结构体的字段。 |
| `Expr.name.prefix_fields(…)` | 为结构体的所有字段名添加前缀。 |
| `Expr.name.suffix_fields(…)` | 为结构体的所有字段名添加后缀。 |

为了说明，考虑这个具有一些任意列名的小型 DataFrame：

```
df = pl.DataFrame({"text": "value", "An integer": 5040, "BOOLEAN": True})
df
```

```
shape: (1, 3)
┌───────┬────────────┬─────────┐
│ text  │ An integer │ BOOLEAN │
│ ---   │ ---        │ ---     │
│ str   │ i64        │ bool    │
╞═══════╪════════════╪═════════╡
│ value │ 5040       │ true    │
└───────┴────────────┴─────────┘
```

我们可以使用各种方法来更改这些列名：

```
df.select(
    pl.col("text").name.to_uppercase(),
    pl.col("An integer").alias("int"),
    pl.col("BOOLEAN").name.to_lowercase(),
)
```

```
shape: (1, 3)
┌───────┬──────┬─────────┐
│ TEXT  │ int  │ boolean │
│ ---   │ ---  │ ---     │
│ str   │ i64  │ bool    │
╞═══════╪══════╪═════════╡
│ value │ 5040 │ true    │
└───────┴──────┴─────────┘
```

#### 链式命名操作

在撰写本文时，Polars 只允许每个表达式进行一次命名操作。因此，以下操作是不允许的：

```
df.select(pl.all().name.to_lowercase().name.map(lambda s: s.replace(" ", "_")))
```

```
PanicException: no `rename_alias` expected at this point
```

一个解决方案是将所有操作组合成一个（匿名）函数，然后使用 `Expr.name.map()` 方法应用它：

```
df.select(pl.all().name.map(lambda s: s.lower().replace(" ", "_")))
```

```
shape: (1, 3)
┌───────┬────────────┬─────────┐
│ text  │ an_integer │ boolean │
│ ---   │ ---        │ ---     │
│ str   │ i64        │ bool    │
╞═══════╪════════════╪═════════╡
│ value │ 5040       │ true    │
└───────┴────────────┴─────────┘
```

此限制可能会在 Polars 的未来版本中解除。

#### 表达式是惯用的

你已经知道表达式是惰性的，并且需要执行才能有用。我们理解这可能需要时间来适应，特别是如果你习惯于使用 Pandas 等包的非惰性（急切）工作方式。

所以这里有一个警告。所有表达式方法和内联操作也适用于 Series。例如，之前使用表达式的过滤行示例可以重写为直接使用 Series：

```
fruit.filter((fruit["weight"] > 1000) & fruit["is_round"])
```

```
shape: (2, 5)
┌────────────┬────────┬────────┬──────────┬────────┐
│ name       │ weight │ color  │ is_round │ origin │
│ ---        │ ---    │ ---    │ ---      │ ---    │
│ str        │ i64    │ str    │ bool     │ str    │
╞════════════╪════════╪════════╪══════════╪════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa │
│ Watermelon │ 5000   │ green  │ true     │ Africa │
└────────────┴────────┴────────┴──────────┴────────┘
```

如果你有使用 Pandas 的经验，那么这种语法看起来会很熟悉，你可能会在使用 Polars 时倾向于这样写。

虽然上面的代码与原始示例产生相同的结果，但它的运行效率较低。条件在 `df.filter()` 方法应用之前就被求值。因为它不是表达式，所以优化器无法进行优化。此外，两个组件是串行执行而不是并行执行。

当你将多个方法应用于 LazyFrame 时，这一点变得更加清晰。这是一个使用表达式的示例：

```
(
    fruit.lazy()
    .filter((pl.col("weight") > 1000) & pl.col("is_round"))
    .with_columns(is_berry=pl.col("name").str.ends_with("berry"))
    .collect()
)
```

```
shape: (2, 6)
┌────────────┬────────┬────────┬──────────┬────────┬──────────┐
│ name       │ weight │ color  │ is_round │ origin │ is_berry │
│ ---        │ ---    │ ---    │ ---      │ ---    │ ---      │
│ str        │ i64    │ str    │ bool     │ str    │ bool     │
╞════════════╪════════╪════════╪══════════╪════════╪══════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa │ false    │
│ Watermelon │ 5000   │ green  │ true     │ Africa │ false    │
└────────────┴────────┴────────┴──────────┴────────┴──────────┘
```

现在是一个不使用表达式的示例：

```
(
    fruit.lazy()
    .filter((fruit["weight"] > 1000) & fruit["is_round"])
    .with_columns(is_berry=fruit["name"].str.ends_with("berry"))
    .collect()
)
```

```
ShapeError: unable to add a column of length 10 to a DataFrame of height 2
```

没错：Polars 无法优化执行计划，而且**现在**你还必须小心以正确的顺序应用方法以避免错误。（错误的原因是 `df.filter()` 方法将 DataFrame 减少到两行，而变量 `fruit` 仍然引用一个具有 10 行的 DataFrame。）

因此，我们始终鼓励你使用表达式。在 Polars 中，惰性是有回报的。

#### 要点

在本章中，我们介绍了 Polars 中的表达式及其核心用途。你已经了解到：

*   Polars 中的表达式是可重用的、惰性的构建块，允许进行高效的数据操作，包括选择、过滤和创建新列。

*   表达式是灵活的，支持算术、比较和字符串操作等复杂操作，使其具有高度的通用性。

*   你可以从现有列、字面值或范围创建表达式，为转换和管理数据提供了强大的方法。

*   Polars 优化表达式，并行执行它们，从而实现更快、更高效的数据处理。

*   重命名表达式对于清晰性和避免重复列名至关重要，可以使用 `Expr.alias()` 方法或关键字语法轻松完成。

*   建议使用表达式而不是直接的 Series 操作，以获得更好的性能和并行执行。

在下一章中，我们将探讨如何通过组合表达式来进行更高级的数据操作。

^(1) 是的，牛油果实际上是一种水果——准确地说，是一种大型单籽浆果。

### 第 8 章. 继续表达式

在上一章中，你学习了如何从头开始*创建*一个表达式。一个裸表达式只能让你走到这一步。在本章中，你将学习如何通过添加额外的操作（或方法）来*继续*一个表达式。

更具体地说，你将学习如何：

*   执行数学变换

*   处理缺失值

*   对值应用平滑处理

*   选择特定值

*   使用统计信息汇总值

#### 大量的方法

本章讨论了超过 138 种方法。不可能完整详细地解释和演示每一种方法。有关更多详细信息和示例，请参阅 [Polars API 参考](https://docs.pola.rs/py-polars/html/reference/)。

对于本章中的一些代码片段，我们使用 `math` 和 `numpy` 模块来访问某些常量（如 `math.pi`）和生成随机值：

```
import math
import numpy as np

print(f"{math.pi=}")
rng = np.random.default_rng(1729)
print(f"{rng.random()=}")
```

```
math.pi=3.141592653589793
rng.random()=0.03074202960516803
```

让我们开始了解本章的结构。

#### 操作类型




与其将 138 种方法作为一个长列表呈现，我们根据它们使用的输入和输出的形状，将它们组织成五个部分。在这五个部分中，我们在适用的情况下将方法分组到不同的类别中。不属于任何类别的方法被放置在“其他”中。图 8-1 展示了延续表达式的操作类型。

![ppdg 0801](img/ppdg_0801.png)

##### 图 8-1. 延续表达式的操作类型

#### 相关方法，不同部分

虽然我们相信这种组织方式是有用的，但它确实导致某些相关的方法出现在不同的部分。例如，`Expr.unique()`和`Expr.is_unique()`都与唯一值有关，但因为前者可能会减少 Series 的长度而后者不会，所以它们被放在不同的部分。

以下是四个示例，用以说明我们所说的各种操作类型。

##### 示例 A：逐元素操作

在第一个示例中，我们将使用两种方法来创建两个额外的列：`Expr.sqrt()`和`Expr.exp()`。这两种方法都是*逐元素*操作（即，它们一次考虑一个元素），并保持 Series 的长度不变。

```
penguins = pl.read_csv("data/penguins.csv", null_values="NA").select(
    "species",
    "island",
    "sex",
    "year",
    mass=pl.col("body_mass_g") / 1000,
)
penguins.with_columns(
    mass_sqrt=pl.col("mass").sqrt(),  
    mass_exp=pl.col("mass").exp(),
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO21-1)

`Expr.sqrt()`方法计算`mass`列的平方根。注意空值如何保持为空。

```
shape: (344, 7)
┌───────────┬───────────┬────────┬──────┬───────┬───────────┬───────────┐
│ species   │ island    │ sex    │ year │ mass  │ mass_sqrt │ mass_exp  │
│ ---       │ ---       │ ---    │ ---  │ ---   │ ---       │ ---       │
│ str       │ str       │ str    │ i64  │ f64   │ f64       │ f64       │
╞═══════════╪═══════════╪════════╪══════╪═══════╪═══════════╪═══════════╡
│ Adelie    │ Torgersen │ male   │ 2007 │ 3.75  │ 1.936492  │ 42.521082 │
│ Adelie    │ Torgersen │ female │ 2007 │ 3.8   │ 1.949359  │ 44.701184 │
│ Adelie    │ Torgersen │ female │ 2007 │ 3.25  │ 1.802776  │ 25.79034  │
│ Adelie    │ Torgersen │ null   │ 2007 │ null  │ null      │ null      │
│ Adelie    │ Torgersen │ female │ 2007 │ 3.45  │ 1.857418  │ 31.500392 │
│ …         │ …         │ …      │ …    │ …     │ …         │ …         │
│ Chinstrap │ Dream     │ male   │ 2009 │ 4.0   │ 2.0       │ 54.59815  │
│ Chinstrap │ Dream     │ female │ 2009 │ 3.4   │ 1.843909  │ 29.9641   │
│ Chinstrap │ Dream     │ male   │ 2009 │ 3.775 │ 1.942936  │ 43.597508 │
│ Chinstrap │ Dream     │ male   │ 2009 │ 4.1   │ 2.024846  │ 60.340288 │
│ Chinstrap │ Dream     │ female │ 2009 │ 3.775 │ 1.942936  │ 43.597508 │
└───────────┴───────────┴────────┴──────┴───────┴───────────┴───────────┘
```

现在让我们继续看那些从多行汇总到一行的操作。

##### 示例 B：汇总到一行的操作

在第二个示例中，我们应用两种将 Series 汇总为单个值的方法：

```
penguins.select(pl.col("mass").mean(), pl.col("island").first())
```

```
shape: (1, 2)
┌──────────┬───────────┐
│ mass     │ island    │
│ ---      │ ---       │
│ f64      │ str       │
╞══════════╪═══════════╡
│ 4.201754 │ Torgersen │
└──────────┴───────────┘
```

看过这个示例后，让我们看看那些汇总，但不是汇总到一行，而是汇总到多行的表达式。

##### 示例 C：汇总到一行或多行的操作

在第三个示例中，我们使用`Expr.unique()`方法获取 Series 中的唯一值。这是一种汇总到一行或多行的操作类型。

```
penguins.select(pl.col("island").unique())
```

```
shape: (3, 1)
┌───────────┐
│ island    │
│ ---       │
│ str       │
╞═══════════╡
│ Torgersen │
│ Biscoe    │
│ Dream     │
└───────────┘
```

既然我们已经涵盖了所有使结果变小的操作，让我们看看使结果变大的操作。

##### 示例 D：扩展操作

在第四个示例中，我们使用`Expr.extend_constant()`方法将一个特定值附加到 Series 的末尾。这种操作类型使用较少。这个示例可能有点刻意，但它确实说明了如果你添加额外的方法，表达式可以变得多么强大：

```
penguins.select(
    pl.col("species")
    .unique()  
    .repeat_by(3000)  
    .explode()  
    .extend_constant("Saiyan", n=1)  
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO22-1)

获取 Series 的三个唯一值。

![2](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO22-2)

将每个值重复 3,000 次。这会产生一个包含三个长列表的 Series。

![3](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO22-3)

使用 explode 方法得到一个包含 9,000 个值的长 Series。

![4](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO22-4)

在 Series 末尾再添加一个值。结果是一个长度略超过 9,000 的 Series。

```
shape: (9_001, 1)
┌───────────┐
│ species   │
│ ---       │
│ str       │
╞═══════════╡
│ Adelie    │
│ Adelie    │
│ Adelie    │
│ Adelie    │
│ Adelie    │
│ …         │
│ Chinstrap │
│ Chinstrap │
│ Chinstrap │
│ Chinstrap │
│ Saiyan    │
└───────────┘
```

通过这四个示例，你应该对我们可用于延续表达式的操作类型有了概念。

#### 逐元素操作

本节讨论的是那些一次考虑一个元素的操作。每个元素都是独立计算的，它们出现的顺序无关紧要。示例包括用于计算每个值平方根的`Expr.sqrt()`方法和用于舍入值的`Expr.round()`方法。

在接下来的五个小节中，我们将探讨用于执行数学变换、与三角函数相关、用于舍入和分箱、涉及缺失值或无穷值以及其他方面的逐元素操作。

##### 执行数学变换的操作

数学变换，如计算对数或平方根，构成了任何数据相关任务的基础。表 8-1 中列出的方法都执行某种数学变换。两个表达式之间的算术运算（如加法和乘法）将在下一章讨论，因为那主要是关于*组合*表达式。

表 8-1. 执行基本数学变换的逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.abs()` | 计算绝对值。 |
| `Expr.cbrt()` | 计算元素的立方根。 |
| `Expr.exp()` | 逐元素计算指数。 |
| `Expr.log(…)` | 计算以给定底数为底的对数。 |
| `Expr.log10()` | 逐元素计算输入数组的以 10 为底的对数。 |
| `Expr.log1p()` | 计算每个元素加一后的自然对数。 |
| `Expr.sign()` | 逐元素计算符号指示。 |
| `Expr.sqrt()` | 计算元素的平方根。 |

方法`Expr.abs()`、`Expr.exp()`、`Expr.log()`、`Expr.log10()`、`Expr.log1p()`、`Expr.sign()`、`Expr.sqrt()`在以下代码片段中针对各种数值进行了演示。方法`Expr.cbrt()`的用法类似。

```
(
    pl.DataFrame({"x": [-2.0, 0.0, 0.5, 1.0, math.e, 1000.0]}).with_columns(
        abs=pl.col("x").abs(),
        exp=pl.col("x").exp(),
        log2=pl.col("x").log(2),  
        log10=pl.col("x").log10(),
        log1p=pl.col("x").log1p(),
        sign=pl.col("x").sign(),
        sqrt=pl.col("x").sqrt(),
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO23-1)

方法`Expr.log()`是这里唯一需要参数的方法，即对数的底数。



```
shape: (6, 8)
┌──────────┬──────────┬────────┬────────┬────────┬───────┬────────┬────────┐
│ x        │ abs      │ exp    │ log2   │ log10  │ log1p │ sign   │ sqrt   │
│ ---      │ ---      │ ---    │ ---    │ ---    │ ---   │ ---    │ ---    │
│ f64      │ f64      │ f64    │ f64    │ f64    │ f64   │ f64    │ f64    │
╞══════════╪══════════╪════════╪════════╪════════╪═══════╪════════╪════════╡
│ -2.000   │ 2.000    │ 0.135  │ NaN    │ NaN    │ NaN   │ -1.000 │ NaN    │
│ 0.000    │ 0.000    │ 1.000  │ -inf   │ -inf   │ 0.000 │ 0.000  │ 0.000  │
│ 0.500    │ 0.500    │ 1.649  │ -1.000 │ -0.301 │ 0.405 │ 1.000  │ 0.707  │
│ 1.000    │ 1.000    │ 2.718  │ 0.000  │ 0.000  │ 0.693 │ 1.000  │ 1.000  │
│ 2.718    │ 2.718    │ 15.154 │ 1.443  │ 0.434  │ 1.313 │ 1.000  │ 1.649  │
│ 1000.000 │ 1000.000 │ inf    │ 9.966  │ 3.000  │ 6.909 │ 1.000  │ 31.623 │
└──────────┴──────────┴────────┴────────┴────────┴───────┴────────┴────────┘
```

##### 与三角函数相关的操作

三角函数是数学的一个分支，研究三角形中角与边之间的关系。它在数据科学的各个方面都扮演着至关重要的角色，包括信号处理、空间数据分析和特征工程。表 8-2 列出了 Polars 支持的所有与三角函数相关的方法。

表 8-2. 与三角函数相关的逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arccos()` | 计算反余弦的逐元素值。 |
| `Expr.arccosh()` | 计算反双曲余弦的逐元素值。 |
| `Expr.arcsin()` | 计算反正弦的逐元素值。 |
| `Expr.arcsinh()` | 计算反双曲正弦的逐元素值。 |
| `Expr.arctan()` | 计算反正切的逐元素值。 |
| `Expr.arctanh()` | 计算反双曲正切的逐元素值。 |
| `Expr.cos()` | 计算余弦的逐元素值。 |
| `Expr.cosh()` | 计算双曲余弦的逐元素值。 |
| `Expr.degrees()` | 将弧度转换为角度。 |
| `Expr.radians()` | 将角度转换为弧度。 |
| `Expr.sin()` | 计算正弦的逐元素值。 |
| `Expr.sinh()` | 计算双曲正弦的逐元素值。 |
| `Expr.tan()` | 计算正切的逐元素值。 |
| `Expr.tanh()` | 计算双曲正切的逐元素值。 |

在下面的代码片段中，我们将方法 `Expr.arccos()`、`Expr.cos()`、`Expr.degrees()`、`Expr.radians()` 和 `Expr.sin()` 应用于一系列数值。其余方法，即 `Expr.arccosh()`、`Expr.arcsin()`、`Expr.arcsinh()`、`Expr.arctan()`、`Expr.arctanh()`、`Expr.cosh()`、`Expr.sinh()`、`Expr.tan()` 和 `Expr.tanh()` 可以类似地使用。这些方法都不需要参数。

```python
(
    pl.DataFrame(
        {"x": [-math.pi, 0.0, 1.0, math.pi, 2 * math.pi, 90.0, 180.0, 360.0]}
    ).with_columns(
        arccos=pl.col("x").arccos(),  
        cos=pl.col("x").cos(),
        degrees=pl.col("x").degrees(),
        radians=pl.col("x").radians(),
        sin=pl.col("x").sin(),
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO24-1)

使用逐元素操作时，当某个操作结果为 `NaN` 时，其他值不会受到影响。

```
shape: (8, 6)
┌───────────┬──────────┬───────────┬──────────────┬───────────┬─────────────┐
│ x         │ arccos   │ cos       │ degrees      │ radians   │ sin         │
│ ---       │ ---      │ ---       │ ---          │ ---       │ ---         │
│ f64       │ f64      │ f64       │ f64          │ f64       │ f64         │
╞═══════════╪══════════╪═══════════╪══════════════╪═══════════╪═════════════╡
│ -3.141593 │ NaN      │ -1.0      │ -180.0       │ -0.054831 │ -1.2246e-16 │
│ 0.0       │ 1.570796 │ 1.0       │ 0.0          │ 0.0       │ 0.0         │
│ 1.0       │ 0.0      │ 0.540302  │ 57.29578     │ 0.017453  │ 0.841471    │
│ 3.141593  │ NaN      │ -1.0      │ 180.0        │ 0.054831  │ 1.2246e-16  │
│ 6.283185  │ NaN      │ 1.0       │ 360.0        │ 0.109662  │ -2.4493e-16 │
│ 90.0      │ NaN      │ -0.448074 │ 5156.620156  │ 1.570796  │ 0.893997    │
│ 180.0     │ NaN      │ -0.59846  │ 10313.240312 │ 3.141593  │ -0.801153   │
│ 360.0     │ NaN      │ -0.283691 │ 20626.480625 │ 6.283185  │ 0.958916    │
└───────────┴──────────┴───────────┴──────────────┴───────────┴─────────────┘
```

##### 用于舍入和分类的操作

有时你的数据包含过多的精度或过多的不同值。在这些情况下，将它们舍入或切割成离散类别可能很有用。表 8-3 列出了 Polars 为此提供的方法^(1)。

表 8-3. 用于舍入和分箱的逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.ceil()` | 向上舍入到最接近的整数值。 |
| `Expr.clip(…)` | 将数组中的值裁剪（限制）到最小和最大边界。 |
| `Expr.cut(…)` | 将连续值切割成离散类别。 |
| `Expr.floor()` | 向下舍入到最接近的整数值。 |
| `Expr.qcut(…)` | 根据分位数将连续值切割成离散类别。 |
| `Expr.round(…)` | 按小数位数舍入底层浮点数据。 |

下面，我们演示了这些方法（以及两次 `Expr.round()`）对一系列数字的应用。

```python
(
    pl.DataFrame(
        {"x": [-6.0, -0.5, 0.0, 0.5, math.pi, 9.9, 9.99, 9.999]}
    ).with_columns(
        ceil=pl.col("x").ceil(),
        clip=pl.col("x").clip(-1, 1),
        cut=pl.col("x").cut([-1, 1], labels=["bad", "neutral", "good"]),  
        floor=pl.col("x").floor(),
        qcut=pl.col("x").qcut([0.5], labels=["below median", "above median"]),
        round2=pl.col("x").round(2),
        round0=pl.col("x").round(0),  
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO25-1)

方法 `Expr.cut()` 和 `Expr.qcut()` 构造一个分类序列。如果你希望它是整数，你可以在表达式中添加，例如 `Expr.cast(pl.Int64)`。

![2](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO25-2)

即使使用 `Expr.round(0)`（或使用 `Expr.ceil()` 或 `Expr.floor()`）舍入到零位小数，类型仍然是浮点数。

```
shape: (8, 8)
┌──────────┬──────┬──────┬─────────┬───────┬──────────────┬────────┬────────┐
│ x        │ ceil │ clip │ cut     │ floor │ qcut         │ round2 │ round0 │
│ ---      │ ---  │ ---  │ ---     │ ---   │ ---          │ ---    │ ---    │
│ f64      │ f64  │ f64  │ cat     │ f64   │ cat          │ f64    │ f64    │
╞══════════╪══════╪══════╪═════════╪═══════╪══════════════╪════════╪════════╡
│ -6.0     │ -6.0 │ -1.0 │ bad     │ -6.0  │ below median │ -6.0   │ -6.0   │
│ -0.5     │ -0.0 │ -0.5 │ neutral │ -1.0  │ below median │ -0.5   │ -1.0   │
│ 0.0      │ 0.0  │ 0.0  │ neutral │ 0.0   │ below median │ 0.0    │ 0.0    │
│ 0.5      │ 1.0  │ 0.5  │ neutral │ 0.0   │ below median │ 0.5    │ 1.0    │
│ 3.141593 │ 4.0  │ 1.0  │ good    │ 3.0   │ above median │ 3.14   │ 3.0    │
│ 9.9      │ 10.0 │ 1.0  │ good    │ 9.0   │ above median │ 9.9    │ 10.0   │
│ 9.99     │ 10.0 │ 1.0  │ good    │ 9.0   │ above median │ 9.99   │ 10.0   │
│ 9.999    │ 10.0 │ 1.0  │ good    │ 9.0   │ above median │ 10.0   │ 10.0   │
└──────────┴──────┴──────┴─────────┴───────┴──────────────┴────────┴────────┘
```

##### 用于缺失值或无穷值的操作



当你的数据基于现实世界时，难免会有一些缺失值。`NaN`值或无穷值通常是某些无效转换的结果。如果你需要处理这些情况，Polars 提供了一些便捷的方法（参见表 8-4）。本章后面还有一些用于以 Series 为单位处理缺失值的方法。

###### 表 8-4. 与缺失值或无穷值相关的逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.fill_nan(…)` | 用填充值填充浮点数 NaN 值。 |
| `Expr.fill_null(…)` | 使用指定的值或策略填充空值。 |
| `Expr.is_finite()` | 返回一个布尔 Series，指示哪些值是有限的。 |
| `Expr.is_infinite()` | 返回一个布尔 Series，指示哪些值是无穷的。 |
| `Expr.is_nan()` | 返回一个布尔 Series，指示哪些值是 NaN。 |
| `Expr.is_not_nan()` | 返回一个布尔 Series，指示哪些值不是 NaN。 |
| `Expr.is_not_null()` | 返回一个布尔 Series，指示哪些值不是 null。 |
| `Expr.is_null()` | 返回一个布尔 Series，指示哪些值是 null。 |

下面的代码片段将方法 `Expr.fill_nan()`、`Expr.fill_null()`、`Expr.is_finite()`、`Expr.is_infinite()`、`Expr.is_nan()` 和 `Expr.is_null()` 应用于一些数值，其中一些是无穷值或缺失值。方法 `Expr.is_not_nan()` 和 `Expr.is_not_null()` 分别产生 `Expr.is_nan()` 和 `Expr.is_null()` 的逆结果。

```python
x = [42.0, math.nan, None, math.inf, -math.inf]
(
    pl.DataFrame({"x": x}).with_columns(
        fill_nan=pl.col("x").fill_nan(999),
        fill_null=pl.col("x").fill_null(0),  
        is_finite=pl.col("x").is_finite(),
        is_infinite=pl.col("x").is_infinite(),
        is_nan=pl.col("x").is_nan(),
        is_null=pl.col("x").is_null(),
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO26-1)

方法 `Expr.fill_null()` 有一个关键字参数 `strategy`，允许更高级的用法。这可以使其依赖于其周围行中的其他值。我们之前在第 4 章中讨论过它。

```
shape: (5, 7)
┌──────┬──────────┬───────────┬───────────┬─────────────┬────────┬─────────┐
│ x    │ fill_nan │ fill_null │ is_finite │ is_infinite │ is_nan │ is_null │
│ ---  │ ---      │ ---       │ ---       │ ---         │ ---    │ ---     │
│ f64  │ f64      │ f64       │ bool      │ bool        │ bool   │ bool    │
╞══════╪══════════╪═══════════╪═══════════╪═════════════╪════════╪═════════╡
│ 42.0 │ 42.0     │ 42.0      │ true      │ false       │ false  │ false   │
│ NaN  │ 999.0    │ NaN       │ false     │ false       │ true   │ false   │
│ null │ null     │ 0.0       │ null      │ null        │ null   │ true    │
│ inf  │ inf      │ inf       │ false     │ true        │ false  │ false   │
│ -inf │ -inf     │ -inf      │ false     │ true        │ false  │ false   │
└──────┴──────────┴───────────┴───────────┴─────────────┴────────┴─────────┘
```

##### NaN 与 Null

这是一个很好的提醒，`NaN` 和 `null` 不是同一类型。如果你需要在 Series 中填充这两种类型，你可以在表达式中添加 `Expr.fill_nan()` 和 `Expr.fill_null()`。如果你需要知道一个值是 `NaN` 还是 `null`，你可以将 `Expr.is_nan()` 和 `Expr.is_null()` 与布尔 OR 运算符（`|`）组合使用：

```python
(
    pl.DataFrame({"x": x}).with_columns(
        fill_both=pl.col("x").fill_nan(0).fill_null(0),
        is_either=(pl.col("x").is_nan() | pl.col("x").is_null()),
    )
)
```

```
shape: (5, 3)
┌──────┬───────────┬───────────┐
│ x    │ fill_both │ is_either │
│ ---  │ ---       │ ---       │
│ f64  │ f64       │ bool      │
╞══════╪═══════════╪═══════════╡
│ 42.0 │ 42.0      │ false     │
│ NaN  │ 0.0       │ true      │
│ null │ 0.0       │ true      │
│ inf  │ inf       │ false     │
│ -inf │ -inf      │ false     │
└──────┴───────────┴───────────┘
```

你将在下一章了解更多关于布尔运算符的知识。你是否真的*想要*以相同的方式处理 `NaN` 和 `null` 取决于手头的任务。

##### 其他操作

有三个逐元素运算符不属于上述任何类别（参见表 8-5）。

###### 表 8-5. 杂项逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.hash(…)` | 对选择中的元素进行哈希处理。 |
| `Expr.repeat_by(…)` | 按照给定表达式中的指定重复此 Series 中的元素。 |
| `Expr.replace(…)` | 根据重映射字典替换列中的值。 |

以下代码片段演示了这三个方法：

```python
(
    pl.DataFrame({"x": ["here", "there", "their", "they're"]}).with_columns(
        hash=pl.col("x").hash(seed=1337),  
        repeat_by=pl.col("x").repeat_by(3),
        replace=pl.col("x").replace(
            {
                "here": "there",
                "they're": "they are",
            }
        ),
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO27-1)

使用方法 `Expr.hash()` 时，不同的计算机或具有不同版本 Polars 的计算机会生成不同的哈希值。更多信息可以在 [AHash 网站](https://docs.rs/ahash/latest/ahash/)上找到。

```
shape: (4, 4)
┌─────────┬──────────────────────┬─────────────────────────────────┬──────────┐
│ x       │ hash                 │ repeat_by                       │ replace  │
│ ---     │ ---                  │ ---                             │ ---      │
│ str     │ u64                  │ list[str]                       │ str      │
╞═════════╪══════════════════════╪═════════════════════════════════╪══════════╡
│ here    │ 12695211751326448172 │ ["here", "here", "here"]        │ there    │
│ there   │ 17329794691236705436 │ ["there", "there", "there"]     │ there    │
│ their   │ 2663095961041830581  │ ["their", "their", "their"]     │ their    │
│ they're │ 6743063676290245144  │ "they're", "they're", "they'r… │ they are │
└─────────┴──────────────────────┴─────────────────────────────────┴──────────┘
```

##### 非归约的 Series 级操作

在接下来的几节中，我们不再关注逐元素操作，而是关注 *Series 级操作*。这意味着 Series 作为一个整体被转换，其值本身（有时也包括它们的顺序）相互依赖。例子包括用于计算累积和的 `Expr.cum_sum()` 方法和用于填充缺失值的 `Expr.forward_fill()` 方法。

在接下来的六个小节中，我们将研究不改变 Series 长度的操作，这包括累积、填充、移位、计算滚动统计量、排序等操作。

###### 累积操作

累积操作遍历 Series 并维护，例如，总和或最大值。Polars 提供的所有累积方法请参见[表 8-6。

###### 表 8-6. 累积的 Series 级操作

| 方法 | 描述 |
| --- | --- |
| `Expr.cum_count(…)` | 获取一个数组，其中包含在每个元素处计算的累积计数。 |
| `Expr.cum_max(…)` | 获取一个数组，其中包含在每个元素处计算的累积最大值。 |
| `Expr.cum_min(…)` | 获取一个数组，其中包含在每个元素处计算的累积最小值。 |
| `Expr.cum_prod(…)` | 获取一个数组，其中包含在每个元素处计算的累积乘积。 |
| `Expr.cum_sum(…)` | 获取一个数组，其中包含在每个元素处计算的累积和。 |
| `Expr.diff(…)` | 计算第 n 个离散差分。 |
| `Expr.pct_change(…)` | 计算值之间的百分比变化。 |



所有这些方法都接受一个参数 `reverse`，它指示是否应先反转 Series，即在应用操作之前。下面的代码片段将所有方法应用于各种数值，包括一个缺失值和一个 `NaN`：

```python
(
    pl.DataFrame(
        {"x": [0.0, 1.0, 2.0, None, 2.0, np.nan, -1.0, 2.0]}
    ).with_columns(
        cum_count=pl.col("x").cum_count(),  
        cum_max=pl.col("x").cum_max(),
        cum_min=pl.col("x").cum_min(),
        cum_prod=pl.col("x").cum_prod(reverse=True),  
        cum_sum=pl.col("x").cum_sum(),
        diff=pl.col("x").diff(),
        pct_change=pl.col("x").pct_change(),
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO28-1)

方法 `Expr.cum_count()` 不计算缺失值。

![2](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO28-2)

如果我们没有反转此操作，那么整个列将充满零。

```
shape: (8, 8)
┌──────┬───────────┬─────────┬─────────┬──────────┬─────────┬──────┬────────────┐
│ x    │ cum_count │ cum_max │ cum_min │ cum_prod │ cum_sum │ diff │ pct_change │
│ ---  │ ---       │ ---     │ ---     │ ---      │ ---     │ ---  │ ---        │
│ f64  │ u32       │ f64     │ f64     │ f64      │ f64     │ f64  │ f64        │
╞══════╪═══════════╪═════════╪═════════╪══════════╪═════════╪══════╪════════════╡
│ 0.0  │ 1         │ 0.0     │ 0.0     │ NaN      │ 0.0     │ null │ null       │
│ 1.0  │ 2         │ 1.0     │ 0.0     │ NaN      │ 1.0     │ 1.0  │ inf        │
│ 2.0  │ 3         │ 2.0     │ 0.0     │ NaN      │ 3.0     │ 1.0  │ 1.0        │
│ null │ 3         │ null    │ null    │ null     │ null    │ null │ 0.0        │
│ 2.0  │ 4         │ 2.0     │ 0.0     │ NaN      │ 5.0     │ null │ 0.0        │
│ NaN  │ 5         │ 2.0     │ 0.0     │ NaN      │ NaN     │ NaN  │ NaN        │
│ -1.0 │ 6         │ 2.0     │ -1.0    │ -2.0     │ NaN     │ NaN  │ NaN        │
│ 2.0  │ 7         │ 2.0     │ -1.0    │ 2.0      │ NaN     │ 3.0  │ -3.0       │
└──────┴───────────┴─────────┴─────────┴──────────┴─────────┴──────┴────────────┘
```

#### 传染性 NaN

`NaN` 可能会影响 Series 级操作的输出。在此示例中：

*   `Expr.cum_count()`、`Expr.cum_max()` 和 `Expr.cum_min()` 的输出完全不受影响。

*   一旦遇到 `NaN`，`Expr.cum_prod()` 和 `Expr.cum_sum()` 的输出就会持续受到影响。

*   `Expr.diff()` 和 `Expr.pct_change()` 的输出仅对每个 `NaN` 影响两个值。

##### 填充和移位操作

有时，使用周围行的数据来处理行数据很有用。例如：将数据移动 x 行，或根据前一行或后一行填充空值。这就是以下表达式派上用场的地方。

表 8-7 列出了用于填充和移位的非归约 Series 级方法。

表 8-7\. 用于填充和移位的 Series 级操作

| 方法 | 描述 |
| --- | --- |
| `Expr.backward_fill(…)` | 用下一个要看到的值填充缺失值。 |
| `Expr.forward_fill(…)` | 用最近看到的值填充缺失值。 |
| `Expr.interpolate(…)` | 使用插值填充缺失值。 |
| `Expr.shift(…)` | 将值移动给定的周期。 |

让我们将方法 `Expr.backward_fill()`、`Expr.forward_fill()`、`Expr.interpolate()`（两次）和 `Expr.shift()`（两次）应用于一些值，包括缺失值：

```python
(
    pl.DataFrame(
        {"x": [-1.0, 0.0, 1.0, None, None, 3.0, 4.0, math.nan, 6.0]}
    ).with_columns(
        backward_fill=pl.col("x").backward_fill(),  
        forward_fill=pl.col("x").forward_fill(limit=1),
        interp1=pl.col("x").interpolate(method="linear"),  
        interp2=pl.col("x").interpolate(method="nearest"),
        shift1=pl.col("x").shift(1),
        shift2=pl.col("x").shift(-2),
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO29-1)

`NaN` 不会被填充或插值。

![2](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO29-2)

注意两种插值方法 `linear` 和 `nearest` 之间的区别。前者在 Series 中前一个和下一个非缺失值之间进行插值，而后者使用实际最近的非缺失值。

```
shape: (9, 7)
┌──────┬───────────────┬──────────────┬──────────┬─────────┬────────┬────────┐
│ x    │ backward_fill │ forward_fill │ interp1  │ interp2 │ shift1 │ shift2 │
│ ---  │ ---           │ ---          │ ---      │ ---     │ ---    │ ---    │
│ f64  │ f64           │ f64          │ f64      │ f64     │ f64    │ f64    │
╞══════╪═══════════════╪══════════════╪══════════╪═════════╪════════╪════════╡
│ -1.0 │ -1.0          │ -1.0         │ -1.0     │ -1.0    │ null   │ 1.0    │
│ 0.0  │ 0.0           │ 0.0          │ 0.0      │ 0.0     │ -1.0   │ null   │
│ 1.0  │ 1.0           │ 1.0          │ 1.0      │ 1.0     │ 0.0    │ null   │
│ null │ 3.0           │ 1.0          │ 1.666667 │ 1.0     │ 1.0    │ 3.0    │
│ null │ 3.0           │ null         │ 2.333333 │ 3.0     │ null   │ 4.0    │
│ 3.0  │ 3.0           │ 3.0          │ 3.0      │ 3.0     │ null   │ NaN    │
│ 4.0  │ 4.0           │ 4.0          │ 4.0      │ 4.0     │ 3.0    │ 6.0    │
│ NaN  │ NaN           │ NaN          │ NaN      │ NaN     │ 4.0    │ null   │
│ 6.0  │ 6.0           │ 6.0          │ 6.0      │ 6.0     │ NaN    │ null   │
└──────┴───────────────┴──────────────┴──────────┴─────────┴────────┴────────┘
```

##### 与重复值相关的操作

有四个非归约 Series 级方法与唯一值和重复值有关（参见 表 8-8）。还有其他与此相关的方法，但由于它们会缩短 Series 的长度，因此将在本章后面讨论。

表 8-8\. 返回布尔 Series 的 Series 级操作

| 方法 | 描述 |
| --- | --- |
| `Expr.is_duplicated()` | 获取一个布尔 Series，指示哪些值是重复的。 |
| `Expr.is_first_distinct()` | 获取一个布尔 Series，指示哪些值是第一个唯一值。 |
| `Expr.is_last_distinct()` | 获取一个布尔 Series，指示哪些值是最后一个唯一值。 |
| `Expr.is_unique()` | 获取一个布尔 Series，指示哪些值是唯一的。 |

下面，我们将这四个方法应用于几个字符串：

```python
(
    pl.DataFrame({"x": ["A", "C", "D", "C"]}).with_columns(  
        is_duplicated=pl.col("x").is_duplicated(),
        is_first_distinct=pl.col("x").is_first_distinct(),
        is_last_distinct=pl.col("x").is_last_distinct(),
        is_unique=pl.col("x").is_unique(),
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO30-1)

请记住，这些方法中的许多也可以应用于其他数据类型。

```
shape: (4, 5)
┌─────┬───────────────┬───────────────────┬──────────────────┬───────────┐
│ x   │ is_duplicated │ is_first_distinct │ is_last_distinct │ is_unique │
│ --- │ ---           │ ---               │ ---              │ ---       │
│ str │ bool          │ bool              │ bool             │ bool      │
╞═════╪═══════════════╪═══════════════════╪══════════════════╪═══════════╡
│ A   │ false         │ true              │ true             │ true      │
│ C   │ true          │ true              │ false            │ false     │
│ D   │ false         │ true              │ true             │ true      │
│ C   │ true          │ false             │ true             │ false     │
└─────┴───────────────┴───────────────────┴──────────────────┴───────────┘
```

##### 计算滚动统计的操作

为了使您的数据分析更加稳健，滚动统计可以提供一种结果。在下一节中，我们将介绍这些内容，并展示一个平滑股票价格的示例，这些操作在其中非常有用。



#### 滚动统计

滚动统计用于平滑序列的值（参见表 8-9）。

表 8-9. 序列级滚动统计操作

| 方法 | 描述 |
| --- | --- |
| `Expr.ewm_mean(…)` | 指数加权移动平均。 |
| `Expr.ewm_std(…)` | 指数加权移动标准差。 |
| `Expr.ewm_var(…)` | 指数加权移动方差。 |
| `Expr.rolling_apply(…)` | 应用自定义滚动窗口函数。 |
| `Expr.rolling_map(…)` | 计算自定义滚动窗口函数。 |
| `Expr.rolling_max(…)` | 对数组中的值应用滚动最大值（移动最大值）。 |
| `Expr.rolling_mean(…)` | 对数组中的值应用滚动平均值（移动平均值）。 |
| `Expr.rolling_median(…)` | 计算滚动中位数。 |
| `Expr.rolling_min(…)` | 对数组中的值应用滚动最小值（移动最小值）。 |
| `Expr.rolling_quantile(…)` | 计算滚动分位数。 |
| `Expr.rolling_skew(…)` | 计算滚动偏度。 |
| `Expr.rolling_std(…)` | 计算滚动标准差。 |
| `Expr.rolling_sum(…)` | 对数组中的值应用滚动求和（移动求和）。 |
| `Expr.rolling_var(…)` | 计算滚动方差。 |

以下代码片段将 `Expr.ewm_mean()`、`Expr.rolling_mean()` 和 `Expr.rolling_min()` 应用于某些股票数据的 `close` 列。其余方法的工作方式类似：

```python
stock = (
    pl.read_csv("data/stock/nvda/2023.csv", try_parse_dates=True)
    .select("date", "close")
    .with_columns(
        ewm_mean=pl.col("close").ewm_mean(com=7, ignore_nulls=True),  
        rolling_mean=pl.col("close").rolling_mean(window_size=7),
        rolling_min=pl.col("close").rolling_min(window_size=7),
    )
)

stock
```

```
shape: (124, 5)
┌────────────┬────────────┬────────────┬──────────────┬─────────────┐
│ date       │ close      │ ewm_mean   │ rolling_mean │ rolling_min │
│ ---        │ ---        │ ---        │ ---          │ ---         │
│ date       │ f64        │ f64        │ f64          │ f64         │
╞════════════╪════════════╪════════════╪══════════════╪═════════════╡
│ 2023-01-03 │ 143.149994 │ 143.149994 │ null         │ null        │
│ 2023-01-04 │ 147.490005 │ 145.464667 │ null         │ null        │
│ 2023-01-05 │ 142.649994 │ 144.398755 │ null         │ null        │
│ 2023-01-06 │ 148.589996 │ 145.664782 │ null         │ null        │
│ 2023-01-09 │ 156.279999 │ 148.388917 │ null         │ null        │
│ …          │ …          │ …          │ …            │ …           │
│ 2023-06-26 │ 406.320007 │ 407.54911  │ 425.805716   │ 406.320007  │
│ 2023-06-27 │ 418.76001  │ 408.950473 │ 424.695718   │ 406.320007  │
│ 2023-06-28 │ 411.170013 │ 409.227915 │ 422.445718   │ 406.320007  │
│ 2023-06-29 │ 408.220001 │ 409.101926 │ 418.180006   │ 406.320007  │
│ 2023-06-30 │ 423.019989 │ 410.841684 │ 417.118574   │ 406.320007  │
└────────────┴────────────┴────────────┴──────────────┴─────────────┘
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO31-1)

`ignore_nulls=True` 用于更平滑地处理缺失的股票价格数据（如果有的话），确保加权平均是基于实际可用数据计算的，而不是受到空值存在与否的影响。

由于在表格中很难看出这些方法之间的差异，让我们使用 Plotnine 包进行可视化（参见图 8-2）。

```python
from plotnine import *

(
    ggplot(stock.unpivot(index="date"), aes("date", "value", color="variable"))
    + geom_line(size=1)
    + theme_tufte(base_family="Guardian Sans", base_size=14)
    + theme(figure_size=(8, 5), dpi=200)
)
```

![ppdg 0802](img/ppdg_0802.png)

##### 图 8-2. 应用于股票数据的几种滚动统计操作

在第 16 章中，你将学习更多关于使用 Polars 创建数据可视化的知识。

##### 排序操作

数据在列内排序错误了吗？或者数据已排序，但应该打乱顺序？这些表达式可以派上用场！

表 8-10 列出了 Polars 提供的用于排序表达式的方法。

表 8-10. 排序的序列级操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arg_sort(…)` | 获取将对此列进行排序的索引值。 |
| `Expr.shuffle(…)` | 打乱此表达式的内容。 |
| `Expr.sort(…)` | 对此列进行排序。 |
| `Expr.sort_by(…)` | 根据其他列的顺序对此列进行排序。 |
| `Expr.reverse()` | 反转选择。 |
| `Expr.rank(…)` | 为数据分配排名，并适当处理并列情况。 |

#### 对表达式排序并不常见

在现实世界的数据集中，一行通常代表一个观察结果或事件。因此，你很可能希望对整个行进行排序，以便每个观察结果或事件的测量值保持在一起。然而，本节中的方法仅处理单个表达式或列。用于排序的 DataFrame 方法，如 `df.sort()`，将在第 11 章中介绍。

让我们在几个数字上应用这六种方法。我们还添加了一列 `y` 来演示 `Expr.sort_by()` 方法。

```python
(
    pl.DataFrame(
        {
            "x": [1, 3, None, 3, 7],
            "y": ["D", "I", "S", "C", "O"],
        }
    ).with_columns(
        arg_sort=pl.col("x").arg_sort(),
        shuffle=pl.col("x").shuffle(seed=7),
        sort=pl.col("x").sort(nulls_last=True),
        sort_by=pl.col("x").sort_by("y"),
        reverse=pl.col("x").reverse(),
        rank=pl.col("x").rank(),
    )
)
```

```
shape: (5, 8)
┌──────┬─────┬──────────┬─────────┬──────┬─────────┬─────────┬──────┐
│ x    │ y   │ arg_sort │ shuffle │ sort │ sort_by │ reverse │ rank │
│ ---  │ --- │ ---      │ ---     │ ---  │ ---     │ ---     │ ---  │
│ i64  │ str │ u32      │ i64     │ i64  │ i64     │ i64     │ f64  │
╞══════╪═════╪══════════╪═════════╪══════╪═════════╪═════════╪══════╡
│ 1    │ D   │ 2        │ 1       │ 1    │ 3       │ 7       │ 1.0  │
│ 3    │ I   │ 0        │ null    │ 3    │ 1       │ 3       │ 2.5  │
│ null │ S   │ 1        │ 3       │ 3    │ 3       │ null    │ null │
│ 3    │ C   │ 3        │ 7       │ 7    │ 7       │ 3       │ 2.5  │
│ 7    │ O   │ 4        │ 3       │ null │ null    │ 1       │ 4.0  │
└──────┴─────┴──────────┴─────────┴──────┴─────────┴─────────┴──────┘
```

##### 其他操作

有一个非归约的序列级运算符不属于上述任何类别（参见表 8-11）。

表 8-11. 另一个序列级操作

| 方法 | 描述 |
| --- | --- |
| `Expr.rle_id()` | 获取每个相同值运行的唯一整数 ID。ID 从 0 开始，每当列的值发生变化时增加 1。 |

让我们将 `Expr.rle_id()` 应用于一个数值序列：

```python
(
    pl.DataFrame({"x": [33, 33, 27, 33, 60, 60, 60, 33, 60]}).with_columns(
        rle_id=pl.col("x").rle_id(),
    )
)
```

```
shape: (9, 2)
┌─────┬────────┐
│ x   │ rle_id │
│ --- │ ---    │
│ i64 │ u32    │
╞═════╪════════╡
│ 33  │ 0      │
│ 33  │ 0      │
│ 27  │ 1      │
│ 33  │ 2      │
│ 60  │ 3      │
│ 60  │ 3      │
│ 60  │ 3      │
│ 33  │ 4      │
│ 60  │ 5      │
└─────┴────────┘
```

现在让我们继续介绍汇总到一行的表达式。

#### 汇总到一行的序列级操作

我们继续讨论序列级操作，但在本节中，我们将研究将序列中的所有值汇总为一个值的操作。示例包括用于计算平均值的 `Expr.mean()` 方法和用于计算缺失值数量的 `Expr.null_count()` 方法。

在接下来的四个小节中，我们将探讨使用量词、通过计算统计量、通过计数以及其他方式汇总到一行的操作。

##### 量词操作



使用量词可以将多个布尔值汇总为一个。Polars 通过 `Expr.all()` 和 `Expr.any()` 支持全称量词和存在量词（参见 表 8-12）。

表 8-12. 使用量词汇总为单个值的逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.all(…)` | 返回列中所有值是否均为 True。 |
| `Expr.any(…)` | 返回列中是否有任意值为 True。 |

这两个方法都接受一个参数 `ignore_nulls`，用于指示是否应忽略缺失值。以下代码片段对三个布尔列 `x`、`y` 和 `z` 应用了 `Expr.all()` 和 `Expr.any()`：

```python
df = pl.DataFrame(
    {
        "x": [True, False, False],
        "y": [True, True, True],
        "z": [False, False, False],
    }
)
print(df)
print(
    df.select(
        pl.all().all().name.suffix("_all"),
        pl.all().any().name.suffix("_any"),
    ),
)
```

```
shape: (3, 3)
┌───────┬──────┬───────┐
│ x     │ y    │ z     │
│ ---   │ ---  │ ---   │
│ bool  │ bool │ bool  │
╞═══════╪══════╪═══════╡
│ true  │ true │ false │
│ false │ true │ false │
│ false │ true │ false │
└───────┴──────┴───────┘
shape: (1, 6)
┌───────┬───────┬───────┬───────┬───────┬───────┐
│ x_all │ y_all │ z_all │ x_any │ y_any │ z_any │
│ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │
│ bool  │ bool  │ bool  │ bool  │ bool  │ bool  │
╞═══════╪═══════╪═══════╪═══════╪═══════╪═══════╡
│ false │ true  │ false │ true  │ true  │ false │
└───────┴───────┴───────┴───────┴───────┴───────┘
```

##### 计算统计量的操作

Polars 支持多种方法来计算数值 Series 的各种统计量（参见 表 8-13）。

表 8-13. 通过计算统计量汇总为单个元素的逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.entropy(…)` | 计算熵。 |
| `Expr.kurtosis(…)` | 计算数据集的峰度（Fisher 或 Pearson）。 |
| `Expr.max()` | 获取最大值。 |
| `Expr.mean()` | 获取平均值。 |
| `Expr.median()` | 使用线性插值获取中位数。 |
| `Expr.min()` | 获取最小值。 |
| `Expr.nan_max()` | 获取最大值，但传播/处理遇到的 NaN 值。 |
| `Expr.nan_min()` | 获取最小值，但传播/处理遇到的 NaN 值。 |
| `Expr.product()` | 计算表达式的乘积。 |
| `Expr.quantile(…)` | 获取分位数值。 |
| `Expr.skew(…)` | 计算数据集的样本偏度。 |
| `Expr.std(…)` | 获取标准差。 |
| `Expr.sum()` | 获取总和。 |
| `Expr.var(…)` | 获取方差。 |

在以下代码片段中，我们对一百万个值应用了 `Expr.max()`、`Expr.mean()`、`Expr.quantile()`、`Expr.skew()`、`Expr.std()`、`Expr.sum()` 和 `Expr.var()` 方法。这些值是从均值为 5、标准差为 3 的正态分布中采样得到的。

```python
samples = rng.normal(loc=5, scale=3, size=1_000_000)

(
    pl.DataFrame({"x": samples}).select(
        max=pl.col("x").max(),
        mean=pl.col("x").mean(),
        quantile=pl.col("x").quantile(quantile=0.95),
        skew=pl.col("x").skew(),
        std=pl.col("x").std(),
        sum=pl.col("x").sum(),
        var=pl.col("x").var(),
    )
)
```

```
shape: (1, 7)
┌───────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│ max       │ mean     │ quantile │ skew     │ std      │ sum      │ var      │
│ ---       │ ---      │ ---      │ ---      │ ---      │ ---      │ ---      │
│ f64       │ f64      │ f64      │ f64      │ f64      │ f64      │ f64      │
╞═══════════╪══════════╪══════════╪══════════╪══════════╪══════════╪══════════╡
│ 20.752443 │ 4.994978 │ 9.931565 │ 0.003245 │ 2.999926 │ 4.9950e6 │ 8.999558 │
└───────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
```

其他方法 `Expr.entropy()`、`Expr.kurtosis()`、`Expr.median()`、`Expr.min()`、`Expr.nan_max()`、`Expr.nan_min()` 和 `Expr.product()` 的工作方式类似。

##### 计数操作

Polars 提供了多种方法用于计数特定内容（参见 表 8-14）。

表 8-14. 通过计数汇总为单个元素的逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.approx_n_unique()` | 唯一值的近似计数。 |
| `Expr.count()` | 计算此表达式中的值数量。 |
| `Expr.len()` | 计算此表达式中的值数量。 |
| `Expr.n_unique()` | 计算唯一值数量。 |
| `Expr.null_count()` | 计算空值数量。 |

为了演示这些方法，让我们生成 1,729 个介于 0 到 10,000 之间的随机整数，并将一个值设为缺失：

```python
samples = pl.Series(rng.integers(low=0, high=10_000, size=1_729))
samples[403] = None  
df_ints = pl.DataFrame({"x": samples}).with_row_index()  
df_ints.slice(400, 6) 
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO32-1)

第 403 个元素被设为缺失。

![2](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO32-2)

DataFrame 方法 `df.with_row_index()` 添加一个行索引作为第一列。

![3](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO32-3)

我们使用 DataFrame 方法 `df.slice()` 来显示行的子集。

```
shape: (6, 2)
┌───────┬──────┐
│ index │ x    │
│ ---   │ ---  │
│ u32   │ i64  │
╞═══════╪══════╡
│ 400   │ 807  │
│ 401   │ 8634 │
│ 402   │ 2109 │
│ 403   │ null │
│ 404   │ 1740 │
│ 405   │ 3333 │
└───────┴──────┘
```

让我们将这五个方法应用于列 `x`：

```python
df_ints.select(
    approx_n_unique=pl.col("x").approx_n_unique(),
    count=pl.col("x").count(),
    len=pl.col("x").len(),
    n_unique=pl.col("x").n_unique(),
    null_count=pl.col("x").null_count(),
)
```

```
shape: (1, 5)
┌─────────────────┬───────┬──────┬──────────┬────────────┐
│ approx_n_unique │ count │ len  │ n_unique │ null_count │
│ ---             │ ---   │ ---  │ ---      │ ---        │
│ u32             │ u32   │ u32  │ u32      │ u32        │
╞═════════════════╪═══════╪══════╪══════════╪════════════╡
│ 1572            │ 1728  │ 1729 │ 1575     │ 1          │
└─────────────────┴───────┴──────┴──────────┴────────────┘
```

你可能会好奇，与 `Expr.n_unique()` 并列比较时，`Expr.approx_n_unique()` 方法的用例是什么。

这里你看不到的是，这个方法比 `Expr.n_unique()` 快得多，因此在性能比精确数字更重要的情况下，这可能是完美的解决方案。让我们创建一个大型 DataFrame 来展示它：

```python
large_df_ints = pl.DataFrame(
    {"x": rng.integers(low=0, high=10_000, size=10_000_000)}
)
```

让我们计时 `Expr.n_unique()` 方法的运行时间：

```python
%%time
large_df_ints.select(pl.col("x").n_unique())
```

```
CPU times: user 633 ms, sys: 86.8 ms, total: 720 ms
Wall time: 340 ms
shape: (1, 1)
┌───────┐
│ x     │
│ ---   │
│ u32   │
╞═══════╡
│ 10000 │
└───────┘
```

并与 `Expr.approx_n_unique()` 进行比较：

```python
%%time
large_df_ints.select(pl.col("x").approx_n_unique())
```

```
CPU times: user 113 ms, sys: 6.35 ms, total: 120 ms
Wall time: 143 ms
shape: (1, 1)
┌───────┐
│ x     │
│ ---   │
│ u32   │
╞═══════╡
│ 10013 │
└───────┘
```

尽管数值偏差约 0.1%，但获取该信息仅需 40% 的时间。

##### 其他操作

有八个逐列操作符可以汇总为单个值，但不属于上述任何类别（参见 表 8-15）。

表 8-15. 几个汇总为单个元素的杂项逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arg_max()` | 获取最大值的索引。 |
| `Expr.arg_min()` | 获取最小值的索引。 |
| `Expr.first()` | 获取第一个值。 |
| `Expr.get(…)` | 通过索引返回单个值。 |



| `Expr.implode()` | 将值聚合为一个列表。 |
| `Expr.last()` | 获取最后一个值。 |
| `Expr.lower_bound()` | 计算下界。 |
| `Expr.upper_bound()` | 计算上界。 |

下面我们对与上一节相同的值应用方法 `Expr.arg_min()`、`Expr.first()`、`Expr.get()`、`Expr.implode()`、`Expr.last()` 和 `Expr.upper_bound()`。方法 `Expr.arg_max()` 与 `Expr.arg_min()` 类似，`Expr.lower_bound()` 与 `Expr.upper_bound()` 类似。

```python
df_ints.select(
    arg_min=pl.col("x").arg_min(),
    first=pl.col("x").first(),
    get=pl.col("x").get(403),  
    implode=pl.col("x").implode(),
    last=pl.col("x").last(),
    upper_bound=pl.col("x").upper_bound(),
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO33-1)

结果为 `null`，因为在上一节中，我们将第 403 个元素设为了缺失值。

```
shape: (1, 6)
┌─────────┬───────┬──────┬───────────────────┬──────┬─────────────────────┐
│ arg_min │ first │ get  │ implode           │ last │ upper_bound         │
│ ---     │ ---   │ ---  │ ---               │ ---  │ ---                 │
│ u32     │ i64   │ i64  │ list[i64]         │ i64  │ i64                 │
╞═════════╪═══════╪══════╪═══════════════════╪══════╪═════════════════════╡
│ 0       │ 0     │ null │ [0, 7245, … 3723] │ 3723 │ 9223372036854775807 │
└─────────┴───────┴──────┴───────────────────┴──────┴─────────────────────┘
```

#### 汇总为一个或多个结果的逐系列操作

除了汇总为一个结果的逐系列操作外，还有一些操作会汇总为一个或多个结果。输出系列的实际长度取决于具体的值。

在接下来的四个小节中，我们将介绍基于唯一值、通过选择、通过丢弃缺失值以及其他方式汇总为一个或多个结果的逐系列操作。

##### 与唯一值相关的操作

我们每个人都是独一无二的。数据也是如此。以下表达式有助于展示数据的独特性。

表 8-16 列出了四种与唯一值相关的方法。

表 8-16\. 几种基于唯一值汇总为一个或多个元素的逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arg_unique()` | 获取第一个唯一值的索引。 |
| `Expr.unique(…)` | 获取此表达式的唯一值。 |
| `Expr.unique_counts()` | 按出现顺序返回唯一值的计数。 |
| `Expr.value_counts(…)` | 统计唯一值的出现次数。 |

让我们将这四种方法应用于一个字符串系列：

```python
(
    pl.DataFrame({"x": ["A", "C", "D", "C"]}).select(
        arg_unique=pl.col("x").arg_unique(),
        unique=pl.col("x").unique(maintain_order=True),  
        unique_counts=pl.col("x").unique_counts(),
        value_counts=pl.col("x").value_counts(sort=True),  
    )
)
```

```
shape: (3, 4)
┌────────────┬────────┬───────────────┬──────────────┐
│ arg_unique │ unique │ unique_counts │ value_counts │
│ ---        │ ---    │ ---           │ ---          │
│ u32        │ str    │ u32           │ struct[2]    │
╞════════════╪════════╪═══════════════╪══════════════╡
│ 0          │ A      │ 1             │ {"C",2}      │
│ 1          │ C      │ 2             │ {"A",1}      │
│ 2          │ D      │ 1             │ {"D",1}      │
└────────────┴────────┴───────────────┴──────────────┘
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO34-1)

保持值的顺序在计算上更为密集。

![2](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO34-2)

`Expr.value_counts()` 的结果数据类型为 `pl.Struct`；它是 `Expr.unique()` 和 `Expr.unique_counts()` 的组合，但顺序不一定相同。^(2)

##### 选择操作

有时你必须伸手去抓取。这些表达式允许你从 DataFrame 中精确地抓取你想要的内容。

表 8-17 列出了几种根据位置或值选择特定元素的方法。

表 8-17\. 几种通过选择汇总为一个或多个元素的逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.bottom_k(…)` | 返回最小的 k 个元素。 |
| `Expr.head(…)` | 获取前 n 行。 |
| `Expr.limit(…)` | 获取前 n 行（`Expr.head()` 的别名）。 |
| `Expr.sample(…)` | 从该表达式中采样。 |
| `Expr.slice(…)` | 获取该表达式的切片。 |
| `Expr.tail(…)` | 获取最后 n 行。 |
| `Expr.gather(…)` | 按索引取值。 |
| `Expr.gather_every(…)` | 取系列中每第 n 个值，并作为新系列返回。 |
| `Expr.top_k(…)` | 返回最大的 k 个元素。 |

以下代码片段将方法 `Expr.bottom_k()`、`Expr.head()`、`Expr.sample()`、`Expr.slice()`、`Expr.gather()`、`Expr.gather_every()` 和 `Expr.top_k()` 应用于之前生成的样本。

方法 `Expr.limit()` 是 `Expr.head()` 的别名。方法 `Expr.tail()` 的工作方式与 `Expr.head()` 类似，只是它从底部开始。

```python
df_ints.select(
    bottom_k=pl.col("x").bottom_k(7),  
    head=pl.col("x").head(7),
    sample=pl.col("x").sample(7),
    slice=pl.col("x").slice(400, 7),
    gather=pl.col("x").gather([1, 1, 2, 3, 5, 8, 13]),
    gather_every=pl.col("x").gather_every(247),  
    top_k=pl.col("x").top_k(7),
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO35-1)

请注意，空值排在最前面。

![2](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO35-2)

高度必须匹配为 7，否则你会收到长度不匹配的错误。在此示例中，从长度为 1,729 的系列中每 247 个值取一个，得到 7 个值。

```
shape: (7, 7)
┌──────────┬──────┬────────┬───────┬────────┬──────────────┬───────┐
│ bottom_k │ head │ sample │ slice │ gather │ gather_every │ top_k │
│ ---      │ ---  │ ---    │ ---   │ ---    │ ---          │ ---   │
│ i64      │ i64  │ i64    │ i64   │ i64    │ i64          │ i64   │
╞══════════╪══════╪════════╪═══════╪════════╪══════════════╪═══════╡
│ 0        │ 0    │ 6871   │ 807   │ 7245   │ 0            │ 9998  │
│ 1        │ 7245 │ 2202   │ 8634  │ 7245   │ 8680         │ 9988  │
│ 6        │ 5227 │ 7328   │ 2109  │ 5227   │ 8483         │ 9988  │
│ 7        │ 2747 │ 1648   │ null  │ 2747   │ 8358         │ 9986  │
│ 10       │ 9816 │ 5761   │ 1740  │ 2657   │ 1805         │ 9985  │
│ 21       │ 2657 │ 9315   │ 3333  │ 5393   │ 3638         │ 9979  │
│ 29       │ 4578 │ 8370   │ 788   │ 8203   │ 5843         │ 9975  │
└──────────┴──────┴────────┴───────┴────────┴──────────────┴───────┘
```

##### 丢弃缺失值的操作

空值通常与工作不太相关。使用这些表达式，你可以像丢弃烫手山芋一样丢弃它们。

表 8-18 列出了两种丢弃缺失值的方法：`Expr.drop_nans()` 和 `Expr.drop_nulls()`。

表 8-18\. 几种通过丢弃缺失值汇总为一个或多个元素的逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.drop_nans()` | 丢弃浮点数 NaN 值。 |
| `Expr.drop_nulls()` | 丢弃所有空值。 |

以下是应用这两种方法的方式：

```python
x = [None, 1.0, 2.0, 3.0, np.nan]
(
    pl.DataFrame({"x": x}).select(
        drop_nans=pl.col("x").drop_nans(), drop_nulls=pl.col("x").drop_nulls()
    )
)
```

```
shape: (4, 2)
┌───────────┬────────────┐
│ drop_nans │ drop_nulls │
│ ---       │ ---        │
│ f64       │ f64        │
╞═══════════╪════════════╡
│ null      │ 1.0        │
│ 1.0       │ 2.0        │
│ 2.0       │ 3.0        │
│ 3.0       │ NaN        │
└───────────┴────────────┘
```

##### 其他操作



有六种逐系列（Series-wise）运算符，它们可以汇总为一个或多个不属于上述任何类别的结果（参见表 8-19）。

表 8-19\. 汇总为一个或多个元素的杂项逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arg_true()` | 返回表达式求值为 True 的索引。 |
| `Expr.flatten()` | 展平列表或字符串列。 |
| `Expr.mode()` | 计算出现次数最多的值。 |
| `Expr.reshape(…)` | 将此表达式重塑为扁平的 Series 或列表 Series。 |
| `Expr.rle()` | 获取相同值连续段的长度。 |
| `Expr.search_sorted(…)` | 查找应插入元素以保持顺序的索引。 |

下面我们对一个未排序的整数 Series 应用 `Expr.arg_true()`、`Expr.mode()`、`Expr.reshape()`、`Expr.rle()` 和 `Expr.search_sorted()` 方法。我们分别演示这些方法，因为它们构造的 Series 长度不同。

首先，`Expr.arg_true()` 方法可以如下应用：

```python
numbers = [33, 33, 27, 33, 60, 60, 60, 33, 60]

(
    pl.DataFrame({"x": numbers}).select(
        arg_true=(pl.col("x") >= 60).arg_true(),  
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO36-1)

我们首先使用大于运算符（`>=`）获取一个布尔 Series。你将在下一章中了解更多关于此运算符和其他比较运算符的信息。

```
shape: (4, 1)
┌──────────┐
│ arg_true │
│ ---      │
│ u32      │
╞══════════╡
│ 4        │
│ 5        │
│ 6        │
│ 8        │
└──────────┘
```

其次，`Expr.mode()` 方法可以如下应用：

```python
(
    pl.DataFrame({"x": numbers}).select(
        mode=pl.col("x").mode().sort(),
    )
)
```

```
shape: (2, 1)
┌──────┐
│ mode │
│ ---  │
│ i64  │
╞══════╡
│ 33   │
│ 60   │
└──────┘
```

第三，`Expr.reshape()` 方法可以如下应用：

```python
(
    pl.DataFrame({"x": numbers}).select(
        reshape=pl.col("x").reshape((3, 3)),  
    )
)
```

```
shape: (3, 1)
┌───────────────┐
│ reshape       │
│ ---           │
│ array[i64, 3] │
╞═══════════════╡
│ [33, 33, 27]  │
│ [33, 60, 60]  │
│ [60, 33, 60]  │
└───────────────┘
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO37-1)

元素总数需要保持不变。例如，无法将其重塑为 5 行，其中最后一行是一个包含一个元素的 `pl.List`。

第四，`Expr.rle()` 方法可以如下应用：

```python
(
    pl.DataFrame({"x": numbers}).select(
        rle=pl.col("x").rle(),  
    )
)
```

```
shape: (6, 1)
┌───────────┐
│ rle       │
│ ---       │
│ struct[2] │
╞═══════════╡
│ {2,33}    │
│ {1,27}    │
│ {1,33}    │
│ {3,60}    │
│ {1,33}    │
│ {1,60}    │
└───────────┘
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO38-1)

与本章前面讨论的 `Expr.rle_id()` 进行比较。

最后，`Expr.search_sorted()` 方法可以如下应用：

```python
(
    pl.DataFrame({"x": numbers}).select(
        rle=pl.col("x").sort().search_sorted(42),  
    )
)
```

![1](img/#ch08.xhtml_co_python_polars__the_definitive_guide_CO39-1)

`Expr.search_sorted()` 方法可能在已排序的 Series 上最有用。

```
shape: (1, 1)
┌─────┐
│ rle │
│ --- │
│ u32 │
╞═════╡
│ 5   │
└─────┘
```

你将在第 12 章中了解更多关于 `Expr.flatten()` 的信息，因为它是 `Expr.list.explode()` 的别名。

#### 扩展的逐系列操作

只有两种操作可以扩展 Series 的长度（参见表 8-20）。

表 8-20\. 两种扩展的逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.explode()` | 展开列表表达式。 |
| `Expr.extend_constant(…)` | 用常量值扩展 Series。 |

下面，我们使用 `Expr.explode()` 方法将列表 Series 转换为常规的扁平 Series：

```python
(
    pl.DataFrame(
        {
            "x": [["a", "b"], ["c", "d"]],
        }
    ).select(explode=pl.col("x").explode())
)
```

```
shape: (4, 1)
┌─────────┐
│ explode │
│ ---     │
│ str     │
╞═════════╡
│ a       │
│ b       │
│ c       │
│ d       │
└─────────┘
```

我们在本章开头演示了 `Expr.extend_constant()` 方法。

### 要点总结

在本章中，我们探讨了 Polars 提供的各种表达式。你已经了解到：

*   Polars 中的表达式可以通过数学变换、处理缺失值和应用统计摘要等操作进行扩展。

*   不同类型的操作包括逐元素、逐系列以及那些减少、扩展或汇总 Series 的操作。

*   逐元素操作独立应用于每个值，包括 `Expr.sqrt()`、`Expr.log()` 和 `Expr.sin()` 等方法，而逐系列操作考虑整个 Series，例如 `Expr.cum_sum()` 或 `Expr.rolling_mean()`。

*   像 `Expr.unique()`、`Expr.mean()` 和 `Expr.is_null()` 这样的方法有助于将 Series 汇总为单个或多个值。

*   缺失值可以使用 `Expr.fill_nan()` 和 `Expr.fill_null()` 等方法处理，而重复值可以使用 `Expr.is_duplicated()` 和 `Expr.is_unique()` 来处理。

*   滚动统计，例如 `Expr.rolling_mean()` 和 `Expr.rolling_sum()`，对于在值窗口上平滑数据很有用。

*   排序方法，包括 `Expr.sort()`、`Expr.reverse()` 和 `Expr.rank()`，允许进行高级数据操作。

*   扩展 Series 的方法，例如 `Expr.extend_constant()` 或 `Expr.explode()`，可以增加 Series 的长度。

在下一章中，你将学习如何组合表达式。

^(1) 从技术上讲，`Expr.qcut()` 方法不是逐元素操作，因为分位数基于整个 Series。在这种情况下，我们认为最好将其与其近亲 `Expr.cut()` 放在一起。

^(2) 由于 Polars 高度并行化的特性，可以并行完成的工作不是确定性的，因为工作完成时间存在细微差异。

### 第 9 章\. 组合表达式

既然你已经理解了表达式的基础知识，并知道各种扩展它们的方法，现在是时候学习如何组合它们了。

只要你要构建的 Series 基于多个值或列，就需要组合表达式。这种情况发生的频率可能比你想象的要高：例如，当你想计算两个浮点列之间的比率、基于多个条件过滤行，或者将多个字符串列连接成一个时。

事实上，你在前面的章节中已经多次组合过表达式。让我们看一个来自第 7 章的例子来回顾一下：

```python
fruit = pl.read_csv("data/fruit.csv")
fruit.filter(pl.col("is_round") & (pl.col("weight") > 1000))
```

```
shape: (2, 5)
┌────────────┬────────┬────────┬──────────┬────────┐
│ name       │ weight │ color  │ is_round │ origin │
│ ---        │ ---    │ ---    │ ---      │ ---    │
│ str        │ i64    │ str    │ bool     │ str    │
╞════════════╪════════╪════════╪══════════╪════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa │
│ Watermelon │ 5000   │ green  │ true     │ Africa │
└────────────┴────────┴────────┴──────────┴────────┘
```

这段代码分两步将两个现有列（`is_round` 和 `weight`）和一个值（`1000`）组合成一个表达式。然后 `df.filter()` 方法使用此表达式来过滤行。



由于括号的组织方式，大于比较运算符（`>`）将`weight`列与值`1000`组合。当值更大时，它会产生布尔值`True`。其次，布尔 AND 运算符（`&`）将`is_round`列与第一步构建的 Series 组合。只有当两者都为`True`时，输出才为`True`。`df.filter()`方法将`True`解释为“保留此行”。

#### 运算符优先级

运算符遵循 Python 中的标准优先级。显示其优先级的表格可以在此处找到[here](https://docs.python.org/3/reference/expressions.xhtml#operator-precedence)。

在 Polars 中组合表达式时，这仅仅是冰山一角。在本章中，你将学习：

*   内联运算符与方法链之间的区别

*   如何组合表达式：

    *   通过算术运算，如加法和乘法

    *   通过比较，如大于和等于

    *   使用布尔代数，如合取和否定

    *   通过位运算，如 AND 和 XOR

    *   使用各种模块级函数

#### 内联运算符与方法

在前两章中，你使用方法链来延续表达式。要组合表达式，你通常可以使用内联运算符而不是方法链。两种方法产生相同的结果，如图 9-1 所示。

虽然每个内联运算符都有一个对应的`Expr`方法，但并非每个用于组合表达式的方法（或函数）都有对应的内联运算符。例如方法`Expr.dot()`和函数`pl.concat_list()`。

![ppdg 0901](img/ppdg_0901.png)

##### 图 9-1\. 使用内联运算符或方法链组合表达式产生相同的结果

为了在代码中说明这一点，以下代码片段使用两种方法将两列`i`和`j`相乘：

```
(
    pl.DataFrame({"i": [6.0, 0, 2, 2.5], "j": [7.0, 1, 2, 3]}).with_columns(
        (pl.col("i") * pl.col("j")).alias("*"),
        pl.col("i").mul(pl.col("j")).alias("Expr.mul()"),
    )
)
```

```
shape: (4, 4)
┌─────┬─────┬──────┬────────────┐
│ i   │ j   │ *    │ Expr.mul() │
│ --- │ --- │ ---  │ ---        │
│ f64 │ f64 │ f64  │ f64        │
╞═════╪═════╪══════╪════════════╡
│ 6.0 │ 7.0 │ 42.0 │ 42.0       │
│ 0.0 │ 1.0 │ 0.0  │ 0.0        │
│ 2.0 │ 2.0 │ 4.0  │ 4.0        │
│ 2.5 │ 3.0 │ 7.5  │ 7.5        │
└─────┴─────┴──────┴────────────┘
```

正如预期的那样，两种方法产生相同的结果。我们认为内联运算符周围的空格清楚地表明你正在将两个表达式组合成一个新的表达式。因此，我们通常建议你使用相应的内联运算符（如果存在的话）。但是，请注意，使用内联运算符方法时，你需要将组合的表达式括在括号中，以便继续使用其他方法，正如我们在将`Expr.alias()`应用于新表达式时所看到的那样。

关于表达式的乘法就到这里。现在让我们看看一些其他的算术运算。

#### 算术运算

算术是任何数据相关任务的基石。你可以使用表达式和 Python 值进行算术运算。

这里有一个关于水果的例子，将`weight`列（一个表达式）除以`1000`（一个 Python 整数）：

```
fruit.select(pl.col("name"), (pl.col("weight") / 1000))
```

```
shape: (10, 2)
┌────────────┬────────┐
│ name       │ weight │
│ ---        │ ---    │
│ str        │ f64    │
╞════════════╪════════╡
│ Avocado    │ 0.2    │
│ Banana     │ 0.12   │
│ Blueberry  │ 0.001  │
│ Cantaloupe │ 2.5    │
│ Cranberry  │ 0.002  │
│ Elderberry │ 0.001  │
│ Orange     │ 0.13   │
│ Papaya     │ 1.0    │
│ Peach      │ 0.15   │
│ Watermelon │ 5.0    │
└────────────┴────────┘
```

表 9-1 列出了在 Polars 中执行算术运算的所有内联运算符和方法。

表 9-1\. 用于执行算术运算的内联运算符及其对应的方法

| 内联运算符 | 方法 | 描述 |

| --- | --- | --- |

| `+` | `Expr.add(…)` | 加法 |

| `-` | `Expr.sub(…)` | 减法 |

| `*` | `Expr.mul(…)` | 乘法 |

| `/` | `Expr.truediv(…)` | 除法 |

| `//` | `Expr.floordiv(…)` | 整除 |

| `**` | `Expr.pow(…)` | 幂运算 |

| `%` | `Expr.mod(…)` | 取模 |

| N/A | `Expr.dot(…)` | 点积 |

以下代码片段演示了如何在两个整数列（`i`和`j`）上使用这些内联运算符。Polars 在需要时会自动创建浮点列。由于方法`Expr.dot()`没有对应的内联运算符，我们使用该方法代替。

```
pl.Config(float_precision=2, tbl_cell_numeric_alignment="RIGHT")  

(
    pl.DataFrame(
        {"i": [0.0, 2, 2, -2, -2], "j": [1, 2, 3, 4, -5]}
    ).with_columns(
        (pl.col("i") + pl.col("j")).alias("i + j"),
        (pl.col("i") - pl.col("j")).alias("i - j"),
        (pl.col("i") * pl.col("j")).alias("i * j"),
        (pl.col("i") / pl.col("j")).alias("i / j"),
        (pl.col("i") // pl.col("j")).alias("i // j"),
        (pl.col("i") ** pl.col("j")).alias("i ** j"),
        (pl.col("j") % 2).alias("j % 2"),  
        pl.col("i").dot(pl.col("j")).alias("i ⋅ j"),  
    )
)
```

![1](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO40-1)

我们暂时更改这两个显示设置，以便将这个宽 DataFrame 放在页面上。

![2](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO40-2)

取模运算符（`%`）接受第二个表达式，就像其他算术运算一样。

![3](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO40-3)

由于没有专门的内联运算符用于点积，我们在列名中使用点字符（`⋅`）来表示它。点积是一种数学运算，它将两个向量中的对应元素相乘，然后对结果求和。在这种情况下，它作用于整个数据列，而不是单个元素。

```
shape: (5, 10)
┌───────┬─────┬───────┬───────┬───────┬───────┬────────┬───────┬───────┬───────┐
│     i │   j │ i + j │ i - j │ i * j │ i / j │ i // j │  i ** │ j % 2 │ i ⋅ j │
│   --- │ --- │   --- │   --- │   --- │   --- │    --- │     j │   --- │   --- │
│   f64 │ i64 │   f64 │   f64 │   f64 │   f64 │    f64 │   --- │   i64 │   f64 │
│       │     │       │       │       │       │        │   f64 │       │       │
╞═══════╪═════╪═══════╪═══════╪═══════╪═══════╪════════╪═══════╪═══════╪═══════╡
│  0.00 │   1 │  1.00 │ -1.00 │  0.00 │  0.00 │   0.00 │  0.00 │     1 │ 12.00 │
│  2.00 │   2 │  4.00 │  0.00 │  4.00 │  1.00 │   1.00 │  4.00 │     0 │ 12.00 │
│  2.00 │   3 │  5.00 │ -1.00 │  6.00 │  0.67 │   0.00 │  8.00 │     1 │ 12.00 │
│ -2.00 │   4 │  2.00 │ -6.00 │ -8.00 │ -0.50 │  -1.00 │ 16.00 │     0 │ 12.00 │
│ -2.00 │  -5 │ -7.00 │  3.00 │ 10.00 │  0.40 │   0.00 │ -0.03 │     1 │ 12.00 │
└───────┴─────┴───────┴───────┴───────┴───────┴────────┴───────┴───────┴───────┘
```

这就是为什么最后一列包含重复五次的相同值（12.0）——将点积应用于整个列的结果。

#### 比较运算

*   *“这些实验中哪些产生了显著结果？”*

*   *“90 年代发行的哪些电影 IMDB 评分为 8.7 或更高？”*

*   *“这些电压在允许范围内吗？”*

这些都是涉及比较值的数据相关问题。

在 Polars 中比较值与在 Python 中非常相似，只是它们不能被链接（如下所述）。

```
pl.select(pl.lit("a") > pl.lit("b"))
```

```
shape: (1, 1)
┌─────────┐
│ literal │
│ ---     │
│ bool    │
╞═════════╡
│ false   │
└─────────┘
```

你很可能会比较两个数值列（例如`pl.Int8`和`pl.Float64`）。你也可以比较字符串和时间数据类型（包括`pl.Date`、`pl.Datetime`、`pl.Duration`和`pl.Time`）。



比较操作总会构建一个布尔序列。这个序列可以作为一列添加到 DataFrame 中，但更常用于过滤行，使用`df.filter()`，或在条件表达式中使用`pl.when()`。

以下是一个使用 DataFrame `fruit` 的示例，它使用大于或等于运算符（`>=`）将列 `weight` 与值 `1000` 进行比较。构建的布尔序列用于过滤行。

```python
(
    fruit.select(
        pl.col("name"),
        pl.col("weight"),
    ).filter(pl.col("weight") >= 1000)
)
```

```
shape: (3, 2)
┌────────────┬────────┐
│ name       │ weight │
│ ---        │ ---    │
│ str        │ i64    │
╞════════════╪════════╡
│ Cantaloupe │ 2500   │
│ Papaya     │ 1000   │
│ Watermelon │ 5000   │
└────────────┴────────┘
```

表 9-2 列出了在 Polars 中执行比较的所有内联运算符和方法。

表 9-2. 执行比较的内联运算符及其方法

| 内联运算符 | 方法 | 描述 |
| --- | --- | --- |
| `<` | `Expr.lt(…)` | 小于 |
| `<=` | `Expr.le(…)` | 小于或等于 |
| `==` | `Expr.eq(…)` | 等于 |
| `>=` | `Expr.ge(…)` | 大于或等于 |
| `>` | `Expr.gt(…)` | 大于 |
| `!=` | `Expr.ne(…)` | 不等于 |

让我们对两个数值列 `a` 和 `b` 应用几个比较运算符：

```python
(
    pl.DataFrame(
        {"a": [-273.15, 0, 42, 100], "b": [1.4142, 2.7183, 42, 3.1415]}
    ).with_columns(
        (pl.col("a") == pl.col("b")).alias("a == b"),
        (pl.col("a") <= pl.col("b")).alias("a <= b"),
        (pl.all() > 0).name.suffix(" > 0"),
        ((pl.col("b") - pl.lit(2).sqrt()).abs() < 1e-3).alias("b ≈ √2"),  
        ((1 < pl.col("b")) & (pl.col("b") < 3)).alias("1 < b < 3"),
    )
)
```

![1](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO41-1)

这里我们同时使用了算术和比较来组合表达式。

```
shape: (4, 8)
┌─────────┬────────┬────────┬────────┬───────┬───────┬────────┬───────────┐
│ a       │ b      │ a == b │ a <= b │ a > 0 │ b > 0 │ b ≈ √2 │ 1 < b < 3 │
│ ---     │ ---    │ ---    │ ---    │ ---   │ ---   │ ---    │ ---       │
│ f64     │ f64    │ bool   │ bool   │ bool  │ bool  │ bool   │ bool      │
╞═════════╪════════╪════════╪════════╪═══════╪═══════╪════════╪═══════════╡
│ -273.15 │ 1.4142 │ false  │ true   │ false │ true  │ true   │ true      │
│ 0.0     │ 2.7183 │ false  │ true   │ false │ true  │ false  │ true      │
│ 42.0    │ 42.0   │ true   │ true   │ true  │ true  │ false  │ false     │
│ 100.0   │ 3.1415 │ false  │ false  │ true  │ true  │ false  │ false     │
└─────────┴────────┴────────┴────────┴───────┴───────┴────────┴───────────┘
```

以下代码片段展示了更多不同数据类型之间的比较。其中两种是不允许的：字符串与数字的比较，以及日期时间与时间的比较。

```python
pl.select(
    bool_num=pl.lit(True) > 0,
    time_time=pl.time(23, 58) > pl.time(0, 0),
    datetime_date=pl.datetime(1969, 7, 21, 2, 56) < pl.date(1976, 7, 20),
    str_num=pl.lit("5") < pl.lit(3).cast(pl.String),  
    datetime_time=pl.datetime(1999, 1, 1).dt.time() != pl.time(0, 0),  
).transpose(  
    include_header=True, header_name="comparison", column_names=["allowed"]
)
```

![1](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO42-1)

你不能比较字符串和数字。一个解决方案是先使用 `Expr.cast(pl.String)` 将数字转换为字符串。

![2](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO42-2)

你也不能比较日期时间和时间。一个解决方案是先使用方法 `Expr.dt.time()` 从日期时间中提取时间部分。

![3](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO42-3)

我们转置 DataFrame 以便更容易比较不同比较的结果。

```
shape: (5, 2)
┌───────────────┬─────────┐
│ comparison    │ allowed │
│ ---           │ ---     │
│ str           │ bool    │
╞═══════════════╪═════════╡
│ bool_num      │ true    │
│ time_time     │ true    │
│ datetime_date │ true    │
│ str_num       │ false   │
│ datetime_time │ false   │
└───────────────┴─────────┘
```

#### 布尔代数运算

在上一节中，我们组合了两个比较表达式来检查 `x` 的值是否在两个值之间。让我们再次使用那个例子，但将 `x` 的值设置为 `7`。我们还将两个比较表达式赋值给两个变量 `p` 和 `q`。

```python
x = 7
p = pl.lit(3) < pl.lit(x)  # True
q = pl.lit(x) < pl.lit(5)  # False
pl.select(p & q).item()
```

```
False
```

我们使用布尔运算符 AND (`&`) 组合表达式 `p` 和 `q`，当且仅当 `p` 和 `q` 都为 `True` 时，结果才为 `True`。由于在此例中 `q` 为 `False`，因此结果为 `False`。这种布尔运算称为*合取*。

合取是布尔代数的三种基本运算之一：*合取* (`&`)、*析取* (`|`) 和*否定* (`~`)。^(1) 使用这三种基本运算，你可以创建任何*次级*布尔运算。

Polars 提供了一种次级运算：“异或” (`^`)。表 9-3 列出了四种布尔运算及其内联运算符和方法。

表 9-3. 执行布尔运算的内联运算符及其对应方法

| 运算 | 内联运算符 | 方法 | 描述 |
| --- | --- | --- | --- |
| 合取 | `&` | `Expr.and_(…)` | 逻辑与 |
| 析取 | `&#124;` | `Expr.or_(…)` | 逻辑或 |
| 否定 | `~` | `Expr.not_()` | 逻辑非 |
| 异或 | `^` | `Expr.xor(…)` | 逻辑异或 |

#### 不美观的下划线

在 Python 本身中，`and`、`or` 和 `not` 是保留关键字。这意味着它们不能用作方法或变量名，因此 Polars 不能将它们用作方法名。这就是为什么表 9-3 中列出的前三个方法末尾带有下划线 (`_`)。它们看起来不美观，但你很可能无论如何都会使用相应的内联运算符 (`&`、`|` 和 `~`)。

合取运算仅在两个表达式都为 `True` 时才产生 `True`。以下代码片段对 `p` 和 `q` 的所有可能组合应用了六种布尔运算：表 9-3 中列出的四种以及两种额外的运算：*与非* 和 *或非*。这里与非代表“NOT AND”，或非代表“NOT OR”。输出被称为*真值表*。

```python
(
    pl.DataFrame(
        {"p": [True, True, False, False], "q": [True, False, True, False]}
    ).with_columns(
        (pl.col("p") & pl.col("q")).alias("p & q"),
        (pl.col("p") | pl.col("q")).alias("p | q"),
        (~pl.col("p")).alias("~p"),
        (pl.col("p") ^ pl.col("q")).alias("p ^ q"),
        (~(pl.col("p") & pl.col("q"))).alias("p ↑ q"),  
        ((pl.col("p").or_(pl.col("q"))).not_()).alias("p ↓ q"),  
    )
)
```

![1](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO43-1)

与非 (NOT AND) 运算符不是 Polars 的一部分，但可以通过组合非 (`~`) 和与 (`&`) 运算符来模拟。

![2](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO43-2)

或非 (NOT OR) 运算符也是如此。这里我们使用了一种替代语法，使用方法而不是内联运算符。



#### 位运算

你也可以将与（`&`）、或（`|`）、异或（`^`）和非（`~`）运算符应用于整数。在这种情况下，这些运算符执行的是位运算。^(2)

下面是一个示例，将按位或运算符（`|`）应用于值 `10` 和 `34`，从逻辑上^(3)得到结果 `42`：

```
pl.select(pl.lit(10) | pl.lit(34)).item()
```

```
42
```

在底层，Polars 将或运算符应用于构成数字 10 和 34 的每一对位。当至少一个输入位为 `1` 时，输出位就是 `1`：

```
 00001010 (十进制 10)
OR 00100010 (十进制 34)
=  00101010 (十进制 42)
```

所以 `10 | 34` 的结果是 `42`，因为在 10 或 34 中，从右数第二、第四和第六位都是 `1`。你可以将这些位视为一系列布尔值——逻辑是相同的。

表 9-4 列出了四种位运算及其内联运算符和方法。

表 9-4\. 执行位运算的内联运算符及其方法

| 内联运算符 | 方法 | 描述 |
| --- | --- | --- |
| `&` | `Expr.and_(…)` | 按位与 |
| `&#124;` | `Expr.or_(…)` | 按位或 |
| `~` | `Expr.not_(…)` | 按位非 |
| `^` | `Expr.xor(…)` | 按位异或 |

以下代码片段将表 9-4 中列出的位运算应用于几个整数：

```
bits = pl.DataFrame(
    {"x": [1, 1, 0, 0, 7, 10], "y": [1, 0, 1, 0, 2, 34]},
    schema={"x": pl.UInt8, "y": pl.UInt8},
).with_columns(  
    (pl.col("x") & pl.col("y")).alias("x & y"),
    (pl.col("x") | pl.col("y")).alias("x | y"),
    (~pl.col("x")).alias("~x"),
    (pl.col("x") ^ pl.col("y")).alias("x ^ y"),
)
bits
```

![1](img/#ch09.xhtml_co_python_polars__the_definitive_guide_CO44-1)

我们使用 8 位无符号整数（`pl.UInt8`），以便于在位级别上推理运算。你可以将位运算符应用于任何整数类型。

```
shape: (6, 6)
┌─────┬─────┬───────┬───────┬─────┬───────┐
│ x   │ y   │ x & y │ x | y │ ~x  │ x ^ y │
│ --- │ --- │ ---   │ ---   │ --- │ ---   │
│ u8  │ u8  │ u8    │ u8    │ u8  │ u8    │
╞═════╪═════╪═══════╪═══════╪═════╪═══════╡
│ 1   │ 1   │ 1     │ 1     │ 254 │ 0     │
│ 1   │ 0   │ 0     │ 1     │ 254 │ 1     │
│ 0   │ 1   │ 0     │ 1     │ 255 │ 1     │
│ 0   │ 0   │ 0     │ 0     │ 255 │ 0     │
│ 7   │ 2   │ 2     │ 7     │ 248 │ 5     │
│ 10  │ 34  │ 2     │ 42    │ 245 │ 40    │
└─────┴─────┴───────┴───────┴─────┴───────┘
```

让我们看看这些整数的二进制字符串表示，以理解每个运算符的工作原理：

```
bits.select(pl.all().map_elements("{0:08b}".format, return_dtype=pl.String))
```

```
shape: (6, 6)
┌──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│ x        │ y        │ x & y    │ x | y    │ ~x       │ x ^ y    │
│ ---      │ ---      │ ---      │ ---      │ ---      │ ---      │
│ str      │ str      │ str      │ str      │ str      │ str      │
╞══════════╪══════════╪══════════╪══════════╪══════════╪══════════╡
│ 00000001 │ 00000001 │ 00000001 │ 00000001 │ 11111110 │ 00000000 │
│ 00000001 │ 00000000 │ 00000000 │ 00000001 │ 11111110 │ 00000001 │
│ 00000000 │ 00000001 │ 00000000 │ 00000001 │ 11111111 │ 00000001 │
│ 00000000 │ 00000000 │ 00000000 │ 00000000 │ 11111111 │ 00000000 │
│ 00000111 │ 00000010 │ 00000010 │ 00000111 │ 11111000 │ 00000101 │
│ 00001010 │ 00100010 │ 00000010 │ 00101010 │ 11110101 │ 00101000 │
└──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
```

#### 一和零

当你使用一和零来表示布尔值时，这些运算符的结果与它们作为布尔值时相同，除了非运算符。`True` 的反是 `False`，而 `1` 的反是 `254`（而不是 `0`），因为最左边的 7 位加起来是 254（128 + 64 + 32 + 16 + 8 + 4 + 2 = 254）。

此外，布尔值比整数更节省内存。布尔值只占用 1 位内存，而整数占用 8 位。

我们建议在表达式或列只能取两个值时使用布尔值。

#### 使用函数

表 9-5 列出了所有将现有表达式组合成单个表达式的模块级函数。

表 9-5\. 组合表达式的模块级函数

| 函数 | 描述 |
| --- | --- |
| `pl.all_horizontal(…)` | 水平计算跨列的按位与。 |
| `pl.any_horizontal(…)` | 水平计算跨列的按位或。 |
| `pl.arctan2(…)` | 计算双参数反正切（弧度）。 |
| `pl.arctan2d(…)` | 计算双参数反正切（度）。 |
| `pl.arg_sort_by(…)` | 返回将对列进行排序的行索引。 |
| `pl.arg_where(…)` | 返回条件评估为 True 的索引。 |
| `pl.coalesce(…)` | 从左到右折叠列，保留第一个非空值。 |
| `pl.concat_list(…)` | 水平连接列到单个列表列。 |
| `pl.concat_str(…)` | 水平连接列到单个字符串列。 |
| `pl.corr(…)` | 计算两列之间的皮尔逊或斯皮尔曼等级相关性。 |
| `pl.cov(…)` | 计算两列/表达式之间的协方差。 |
| `pl.cum_fold(…)` | 使用左折叠水平累积折叠跨列。 |
| `pl.cum_reduce(…)` | 使用左折叠水平累积归约跨列。 |
| `pl.cum_sum_horizontal(…)` | 水平累积求和所有值跨列。 |
| `pl.fold(…)` | 使用左折叠水平/按行累积多个列。 |
| `pl.format(…)` | 将表达式格式化为字符串。 |
| `pl.map_batches(…)` | 在多个列/表达式上映射自定义函数。 |
| `pl.max_horizontal(…)` | 水平获取跨列的最大值。 |
| `pl.min_horizontal(…)` | 水平获取跨列的最小值。 |
| `pl.reduce(…)` | 使用左折叠水平/按行累积多个列。 |
| `pl.rolling_corr(…)` | 计算两列/表达式之间的滚动相关性。 |
| `pl.rolling_cov(…)` | 计算两列/表达式之间的滚动协方差。 |
| `pl.struct(…)` | 将列收集到结构列中。 |
| `pl.sum_horizontal(…)` | 水平求和所有值跨列。 |
| `pl.when(…)` | 开始一个 when-then-otherwise 表达式。 |

我们无法详细讨论所有函数，但这里有几个值得注意的例子。

首先是两个将多个表达式的值组合成一个结构的函数。函数 `pl.concat_list()` 和 `pl.struct()` 分别创建一个列表和一个结构。我们将在第 12 章更详细地介绍列表和结构。你可以在下面的示例中看到如何使用这些方法：



```
scientists = pl.DataFrame(
    {
        "first_name": ["George", "Grace", "John", "Kurt", "Ada"],
        "last_name": ["Boole", "Hopper", "Tukey", "Gödel", "Lovelace"],
        "country": [
            "England",
            "United States",
            "United States",
            "Austria-Hungary",
            "England",
        ],
    }
)
scientists
```

```
shape: (5, 3)
┌────────────┬───────────┬─────────────────┐
│ first_name │ last_name │ country         │
│ ---        │ ---       │ ---             │
│ str        │ str       │ str             │
╞════════════╪═══════════╪═════════════════╡
│ George     │ Boole     │ England         │
│ Grace      │ Hopper    │ United States   │
│ John       │ Tukey     │ United States   │
│ Kurt       │ Gödel     │ Austria-Hungary │
│ Ada        │ Lovelace  │ England         │
└────────────┴───────────┴─────────────────┘
```

```
scientists.select(
    concat_list=pl.concat_list(pl.col("^*_name$")),
    struct=pl.struct(pl.all()),
)
```

```
shape: (5, 2)
┌─────────────────────┬────────────────────────────────────┐
│ concat_list         │ struct                             │
│ ---                 │ ---                                │
│ list[str]           │ struct[3]                          │
╞═════════════════════╪════════════════════════════════════╡
│ ["George", "Boole"] │ {"George","Boole","England"}       │
│ ["Grace", "Hopper"] │ {"Grace","Hopper","United States"} │
│ ["John", "Tukey"]   │ {"John","Tukey","United States"}   │
│ ["Kurt", "Gödel"]   │ {"Kurt","Gödel","Austria-Hungary"} │
│ ["Ada", "Lovelace"] │ {"Ada","Lovelace","England"}       │
└─────────────────────┴────────────────────────────────────┘
```

其次，函数 `pl.concat_str()` 和 `pl.format()` 基于多个表达式创建一个字符串。后者在字符串的组合方式上提供了更大的灵活性。以下是一个示例：

```
scientists.select(
    concat_str=pl.concat_str(pl.all(), separator=" "),
    format=pl.format("{}, {} from {}", "last_name", "first_name", "country"),
)
```

```
shape: (5, 2)
┌────────────────────────────┬──────────────────────────────────┐
│ concat_str                 │ format                           │
│ ---                        │ ---                              │
│ str                        │ str                              │
╞════════════════════════════╪══════════════════════════════════╡
│ George Boole England       │ Boole, George from England       │
│ Grace Hopper United States │ Hopper, Grace from United States │
│ John Tukey United States   │ Tukey, John from United States   │
│ Kurt Gödel Austria-Hungary │ Gödel, Kurt from Austria-Hungary │
│ Ada Lovelace England       │ Lovelace, Ada from England       │
└────────────────────────────┴──────────────────────────────────┘
```

函数 `pl.all_horizontal()` 和 `pl.any_horizontal()` 类似于对多列使用 AND (`&`) 和 OR (`|`) 运算符。当你有许多列需要组合，而不想把它们全部写出来时，这尤其有用。例如：

```
prefs = pl.DataFrame(
    {
        "id": [1, 7, 42, 101, 999],
        "has_pet": [True, False, True, False, True],
        "likes_travel": [False, False, False, False, True],
        "likes_movies": [True, False, True, False, True],
        "likes_books": [False, False, True, True, True],
    }
).with_columns(
    all=pl.all_horizontal(pl.exclude("id")),
    any=pl.any_horizontal(pl.exclude("id")),
)
prefs
```

```
shape: (5, 7)
┌─────┬─────────┬──────────────┬──────────────┬─────────────┬───────┬───────┐
│ id  │ has_pet │ likes_travel │ likes_movies │ likes_books │ all   │ any   │
│ --- │ ---     │ ---          │ ---          │ ---         │ ---   │ ---   │
│ i64 │ bool    │ bool         │ bool         │ bool        │ bool  │ bool  │
╞═════╪═════════╪══════════════╪══════════════╪═════════════╪═══════╪═══════╡
│ 1   │ true    │ false        │ true         │ false       │ false │ true  │
│ 7   │ false   │ false        │ false        │ false       │ false │ false │
│ 42  │ true    │ false        │ true         │ true        │ false │ true  │
│ 101 │ false   │ false        │ false        │ true        │ false │ true  │
│ 999 │ true    │ true         │ true         │ true        │ true  │ true  │
└─────┴─────────┴──────────────┴──────────────┴─────────────┴───────┴───────┘
```

相关的函数还有 `pl.sum_horizontal()`、`pl.max_horizontal()` 和 `pl.min_horizontal()`，它们分别计算跨列的总和、最大值和最小值。它们适用于布尔列和数值列：

```
prefs.select(
    sum=pl.sum_horizontal(pl.all()),
    max=pl.max_horizontal(pl.all()),
    min=pl.min_horizontal(pl.all()),
)
```

```
shape: (5, 3)
┌──────┬─────┬─────┐
│ sum  │ max │ min │
│ ---  │ --- │ --- │
│ i64  │ i64 │ i64 │
╞══════╪═════╪═════╡
│ 4    │ 1   │ 0   │
│ 7    │ 7   │ 0   │
│ 46   │ 42  │ 0   │
│ 103  │ 101 │ 0   │
│ 1005 │ 999 │ 1   │
└──────┴─────┴─────┘
```

##### When, Then, Otherwise

一个值得特别提及的函数是 `pl.when()`。它创建一个条件表达式。可以把它想象成一个向量化的 `if` 语句。以下是一个示例：

```
prefs.select(
    pl.col("id"),
    likes_what=pl.when(pl.all_horizontal(pl.col("^likes_.*$")))
    .then(pl.lit("Likes everything"))
    .when(pl.any_horizontal(pl.col("^likes_.*$")))
    .then(pl.lit("Likes something"))
    .otherwise(pl.lit("Likes nothing")),
)
```

```
shape: (5, 2)
┌─────┬──────────────────┐
│ id  │ likes_what       │
│ --- │ ---              │
│ i64 │ str              │
╞═════╪══════════════════╡
│ 1   │ Likes something  │
│ 7   │ Likes nothing    │
│ 42  │ Likes something  │
│ 101 │ Likes something  │
│ 999 │ Likes everything │
└─────┴──────────────────┘
```

函数 `pl.when()` 功能非常强大。它允许你在单个语句中创建复杂的条件表达式。在这个例子中，我们检查一个人是否喜欢 `likes_travel`、`likes_movies` 和 `likes_books` 列中列出的所有、部分或全部都不喜欢。单个 `pl.when()` 的使用就足以组合所有这些情况。

它的求值方式类似于 Python 的 `if`、`elif`、`else` 块。这意味着第一个求值为 `True` 的条件将被选中，其后的条件将不再被求值。如果没有任何条件为 `True`，并且链中添加了 `pl.otherwise()`，则会选择它；否则，结果值为 `null`。

#### 还有什么？

如果链中没有添加 `pl.otherwise()`，则将返回 `null`。在下一个例子中，我们构建一个包含支付数据的小型 DataFrame。如果订单金额超过 1000，则需要标记以进行进一步验证。

```
orders = pl.DataFrame(
    {
        "order_amount": [500, 750, 1200, 800, 1100],
        "status": [
            "Approved",
            "Processing",
            "Processing",
            "Declined",
            "Processing",
        ],
    }
)
orders.with_columns(
    status=pl.when(pl.col("order_amount") > 1000).then(pl.lit("Flagged"))
)
```

```
shape: (5, 2)
┌──────────────┬─────────┐
│ order_amount │ status  │
│ ---          │ ---     │
│ i64          │ str     │
╞══════════════╪═════════╡
│ 500          │ null    │
│ 750          │ null    │
│ 1200         │ Flagged │
│ 800          │ null    │
│ 1100         │ Flagged │
└──────────────┴─────────┘
```

这里的问题是，原始状态被 `null` 覆盖了。这可能对某些人来说违反直觉，因为在 Python 中不添加 `else` 语句会保持状态不变。如果你希望返回原始值而不是 `null`，可以使用原始列作为参数调用 `pl.otherwise()`：

```
orders.with_columns(
    status=pl.when(pl.col("order_amount") > 1000)
    .then(pl.lit("Flagged"))
    .otherwise(pl.col("status"))
)
```



```
shape: (5, 2)
┌──────────────┬────────────┐
│ order_amount │ status     │
│ ---          │ ---        │
│ i64          │ str        │
╞══════════════╪════════════╡
│ 500          │ Approved   │
│ 750          │ Processing │
│ 1200         │ Flagged    │
│ 800          │ Declined   │
│ 1100         │ Flagged    │
└──────────────┴────────────┘
```
这样看起来更像样了。

关于其他函数，请参阅在线文档。

### 要点总结

在本章中，你学到了：

*   在 Polars 中组合表达式，可以基于多个值或列创建复杂的数据操作。

*   你可以使用内联运算符（如 `+`、`-`、`*`、`/`、`&`、`|` 等）或方法链来组合表达式。两种方式产生相同的结果。

*   算术运算可以使用内联运算符或相应的方法执行，从而实现表达式之间的加法、减法、乘法、除法等操作。

*   Polars 中的比较运算不能像 Python 中那样链式调用；相反，你需要使用布尔运算符（如 `&`（与）和 `|`（或））来组合多个比较。

*   布尔代数运算——包括合取（`&`）、析取（`|`）、取反（`~`）和异或（`^`）——可用于组合布尔表达式。

*   位运算可以应用于整数表达式，使用与布尔运算相同的运算符，在位级别进行操作。

*   Polars 提供了多种模块级函数来组合表达式，例如 `pl.concat_list()`、`pl.concat_str()`、`pl.format()`、`pl.all_horizontal()`、`pl.any_horizontal()`、`pl.sum_horizontal()` 和 `pl.when()`，允许进行高级数据操作。

至此，第三部分“表达式” 的第三章也是最后一章结束了。你现在掌握了在 Polars 中开始、继续和组合表达式的知识。

^(1) 因为取反（`~`）作用于单个表达式，它并非组合表达式，但我们仍在此讨论它。这很合乎逻辑。

^(2) 位运算可能有点小众，但这毕竟是*权威指南*。

^(3) 请参阅道格拉斯·亚当斯的《银河系漫游指南》以获得全面解释。

## 第四部分. 转换

### 第 10 章. 选择和创建列

既然你已经扎实理解了表达式的工作原理，让我们来看看如何使用它们。在本章中，我们将介绍与 DataFrame 的列相关的操作。^(1) 我们将重点介绍选择现有列和创建新列，这可能是处理数据时最常见的操作。

首先，我们将回顾如何使用我们已经在第 7 章中见过的 `df.select()` 方法来选择列。然后，我们将向你介绍一种更灵活的选择列的方式：使用所谓的*列选择器*。选择器提供了多种基于列名、数据类型和位置来指定列的方式。它们也可以以不同的方式组合。接下来，我们将介绍如何创建新列并重新排列它们。最后，我们将简要讨论相关的列操作，例如重命名和删除列，以及合并两个 DataFrame 的列。

你将使用一个关于《星球大战》宇宙中我们最喜欢的反叛军的 DataFrame：

```
starwars = pl.read_parquet("data/starwars.parquet")
rebels = starwars.drop("films").filter(
    pl.col("name").is_in(["Luke Skywalker", "Leia Organa", "Han Solo"])
)

print(rebels[:, :6])  
print(rebels[:, 6:11])
print(rebels[:, 11:])
```

![1](img/#ch10.xhtml_co_python_polars__the_definitive_guide_CO45-1)

这里我们按列将 DataFrame 切分成几块，以便在本书中展示。可折叠页面通常保留给不同类型的文学作品。

```
shape: (3, 6)
┌────────────────┬────────┬──────┬────────────┬────────────┬───────────┐
│ name           │ height │ mass │ hair_color │ skin_color │ eye_color │
│ ---            │ ---    │ ---  │ ---        │ ---        │ ---       │
│ str            │ u16    │ f64  │ str        │ str        │ str       │
╞════════════════╪════════╪══════╪════════════╪════════════╪═══════════╡
│ Han Solo       │ 180    │ 80.0 │ brown      │ fair       │ brown     │
│ Leia Organa    │ 150    │ 49.0 │ brown      │ light      │ brown     │
│ Luke Skywalker │ 172    │ 77.0 │ blond      │ fair       │ blue      │
└────────────────┴────────┴──────┴────────────┴────────────┴───────────┘
shape: (3, 5)
┌────────────┬────────┬───────────┬───────────┬─────────┐
│ birth_year │ sex    │ gender    │ homeworld │ species │
│ ---        │ ---    │ ---       │ ---       │ ---     │
│ f64        │ cat    │ cat       │ str       │ str     │
╞════════════╪════════╪═══════════╪═══════════╪═════════╡
│ 29.0       │ male   │ masculine │ Corellia  │ Human   │
│ 19.0       │ female │ feminine  │ Alderaan  │ Human   │
│ 19.0       │ male   │ masculine │ Tatooine  │ Human   │
└────────────┴────────┴───────────┴───────────┴─────────┘
shape: (3, 4)
┌───────────────────────┬───────────────────────┬────────────┬──────────────┐
│ vehicles              │ starships             │ birth_date │ screen_time  │
│ ---                   │ ---                   │ ---        │ ---          │
│ list[str]             │ list[str]             │ date       │ duration[μs] │
╞═══════════════════════╪═══════════════════════╪════════════╪══════════════╡
│ null                  │ "Millennium Falcon"… │ 1948-06-01 │ 1h 12m 37s   │
│ ["Imperial Speeder B… │ null                  │ 1958-05-30 │ 1h 3m 40s    │
│ ["Snowspeeder", "Imp… │ ["X-wing", "Imperial… │ 1958-05-30 │ 1h 58m 44s   │
└───────────────────────┴───────────────────────┴────────────┴──────────────┘
```

`rebels` DataFrame 有三行和十五列，包含多种数据类型，这正是我们演示各种列操作所需要的。这个 DataFrame 来自 R 包 `dplyr`。我们添加了两列：`birth_date` 和 `screen_time`。^([2)

#### 选择列

DataFrame 的列可以通过 `df.select()` 方法选择。你可以选择一列、多列或所有列，顺序任意。你可以多次选择同一列，只要确保它们没有相同的名称。（列名必须唯一。）你甚至可以，正如我们稍后将看到的，使用此方法创建新列。图 10-1 从概念上说明了此操作。

![ppdg 1001](img/ppdg_1001.png)

##### 图 10-1. 选择操作根据列名、数据类型或位置保留列

当你有太多列，并且知道某些列不再需要时，选择列特别有用。

要选择列，你需要指定要保留哪些列。在第 7 章中，你看到了两种方法：使用列名作为字符串和使用 `pl.col()` 方法。前者的优势在于输入更短。后者的优势在于它是一个表达式，提供了自定义列的能力。这里有一个演示来刷新你的记忆：

```
rebels.select(
    "name",
    pl.col("homeworld"),
    pl.col("^.*_color$"),
    (pl.col("height") / 100).alias("height_m"),
)
```



```
shape: (3, 6)
┌────────────────┬───────────┬────────────┬────────────┬───────────┬──────────┐
│ name           │ homeworld │ hair_color │ skin_color │ eye_color │ height_m │
│ ---            │ ---       │ ---        │ ---        │ ---       │ ---      │
│ str            │ str       │ str        │ str        │ str       │ f64      │
╞════════════════╪═══════════╪════════════╪════════════╪═══════════╪══════════╡
│ Han Solo       │ Corellia  │ brown      │ fair       │ brown     │ 1.8      │
│ Leia Organa    │ Alderaan  │ brown      │ light      │ brown     │ 1.5      │
│ Luke Skywalker │ Tatooine  │ blond      │ fair       │ blue      │ 1.72     │
└────────────────┴───────────┴────────────┴────────────┴───────────┴──────────┘
```
注意列的顺序与你指定的顺序一致。

在下一节中，我们将介绍指定所需列的第三种方式：使用选择器。

##### 引入选择器

解释选择器的最佳方式是进行演示。要使用选择器，你首先需要导入 `polars.selectors` 子模块：

```python
import polars.selectors as cs
```

通常将其导入为 `cs`，它代表 *列选择器*。在这个子模块中，有超过 30 个函数可用于指定列。

##### 选择器无处不在

选择器不仅可以与 `df.select()` 方法一起使用，还可以在任何可以指定列的地方使用，包括 `df.filter()` 和 `df.group_by()`。

与 `pl.col()` 函数最相似的函数是 `cs.by_name()` 函数。事实上，选择器在底层是表达式，因此你可以像使用表达式一样使用它们。所以，我们之前的例子可以重写为：

```python
rebels.select(
    "name",
    cs.by_name("homeworld"),
    cs.by_name("^.*_color$"),
    (cs.by_name("height") / 100).alias("height_m"),
)
```

```
shape: (3, 6)
┌────────────────┬───────────┬────────────┬────────────┬───────────┬──────────┐
│ name           │ homeworld │ hair_color │ skin_color │ eye_color │ height_m │
│ ---            │ ---       │ ---        │ ---        │ ---       │ ---      │
│ str            │ str       │ str        │ str        │ str       │ f64      │
╞════════════════╪═══════════╪════════════╪════════════╪═══════════╪══════════╡
│ Han Solo       │ Corellia  │ brown      │ fair       │ brown     │ 1.8      │
│ Leia Organa    │ Alderaan  │ brown      │ light      │ brown     │ 1.5      │
│ Luke Skywalker │ Tatooine  │ blond      │ fair       │ blue      │ 1.72     │
└────────────────┴───────────┴────────────┴────────────┴───────────┴──────────┘
```

这个函数本身并不能真正体现选择器的优势。（它甚至比 `pl.col()` 打字更长。）当我们使用其他函数并使用集合操作组合它们时，选择器的灵活性就变得清晰了。

在接下来的三节中，我们将介绍三种类型的选择器：基于列名、列数据类型和位置进行指定。

##### 基于名称选择

除了 `cs.by_name()` 函数外，还有其他几个函数允许你根据列名指定列。这些函数列在 表 10-1 中。

表 10-1\. 按名称选择列的函数

| 函数 | 描述 |
| --- | --- |
| `cs.alpha(…)` | 选择所有名称为字母的列（例如，仅字母）。 |
| `cs.alphanumeric(…)` | 选择所有名称为字母数字的列（例如：仅字母和数字 0-9）。 |
| `cs.by_name(…)` | 选择所有与给定名称匹配的列。 |
| `cs.contains(…)` | 选择名称包含给定字面子串的列。 |
| `cs.digit(…)` | 选择所有名称仅由数字组成的列。 |
| `cs.ends_with(…)` | 选择以给定子串结尾的列。 |
| `cs.matches(…)` | 选择所有与给定正则表达式模式匹配的列。 |
| `cs.starts_with(…)` | 选择以给定子串开头的列。 |

这里有几个例子。要选择所有名称以 `birth_` 开头的列，请使用 `cs.starts_with()` 函数：

```python
rebels.select(cs.starts_with("birth_"))
```

```
shape: (3, 2)
┌────────────┬────────────┐
│ birth_year │ birth_date │
│ ---        │ ---        │
│ f64        │ date       │
╞════════════╪════════════╡
│ 29.0       │ 1948-06-01 │
│ 19.0       │ 1958-05-30 │
│ 19.0       │ 1958-05-30 │
└────────────┴────────────┘
```

要选择所有名称以 `_color` 结尾的列，请使用 `cs.ends_with()` 函数：

```python
rebels.select(cs.ends_with("_color"))
```

```
shape: (3, 3)
┌────────────┬────────────┬───────────┐
│ hair_color │ skin_color │ eye_color │
│ ---        │ ---        │ ---       │
│ str        │ str        │ str       │
╞════════════╪════════════╪═══════════╡
│ brown      │ fair       │ brown     │
│ brown      │ light      │ brown     │
│ blond      │ fair       │ blue      │
└────────────┴────────────┴───────────┘
```

要匹配名称中的子串，请使用 `cs.contains()` 函数：

```python
rebels.select(cs.contains("_"))
```

```
shape: (3, 6)
┌────────────┬────────────┬───────────┬────────────┬────────────┬──────────────┐
│ hair_color │ skin_color │ eye_color │ birth_year │ birth_date │ screen_time  │
│ ---        │ ---        │ ---       │ ---        │ ---        │ ---          │
│ str        │ str        │ str       │ f64        │ date       │ duration[μs] │
╞════════════╪════════════╪═══════════╪════════════╪════════════╪══════════════╡
│ brown      │ fair       │ brown     │ 29.0       │ 1948-06-01 │ 1h 12m 37s   │
│ brown      │ light      │ brown     │ 19.0       │ 1958-05-30 │ 1h 3m 40s    │
│ blond      │ fair       │ blue      │ 19.0       │ 1958-05-30 │ 1h 58m 44s   │
└────────────┴────────────┴───────────┴────────────┴────────────┴──────────────┘
```

`cs.matches()` 函数允许你使用正则表达式指定列。例如，要选择名称仅由四个小写字母组成的列：

```python
rebels.select(cs.matches("^[a-z]{4}$"))
```

```
shape: (3, 2)
┌────────────────┬──────┐
│ name           │ mass │
│ ---            │ ---  │
│ str            │ f64  │
╞════════════════╪══════╡
│ Han Solo       │ 80.0 │
│ Leia Organa    │ 49.0 │
│ Luke Skywalker │ 77.0 │
└────────────────┴──────┘
```

让我们继续介绍允许你根据列数据类型指定列的选择器。

##### 基于数据类型选择

第二种类型的选择器使用列的数据类型。在某些情况下，你更关心列的数据类型而不是实际名称。例如，当你想通过计算平均值来汇总 DataFrame 中的所有数值列时：

```python
rebels.group_by("hair_color").agg(cs.numeric().mean())
```

```
shape: (2, 4)
┌────────────┬────────┬──────┬────────────┐
│ hair_color │ height │ mass │ birth_year │
│ ---        │ ---    │ ---  │ ---        │
│ str        │ f64    │ f64  │ f64        │
╞════════════╪════════╪══════╪════════════╡
│ brown      │ 165.0  │ 64.5 │ 24.0       │
│ blond      │ 172.0  │ 77.0 │ 19.0       │
└────────────┴────────┴──────┴────────────┘
```

函数 `cs.numeric()` 选择所有无符号整数、有符号整数和浮点数。同样，函数 `cs.temporal()` 选择所有日期、时间、日期时间和持续时间列。非常方便。表 10-2 列出了所有与数据类型相关的选择器函数。

表 10-2\. 按类型选择列的函数

| 函数 | 描述 |
| --- | --- |
| `cs.binary()` | 选择所有二进制列。 |
| `cs.boolean()` | 选择所有布尔列。 |
| `cs.by_dtype(…)` | 选择所有与给定数据类型匹配的列。 |
| `cs.categorical()` | 选择所有分类列。 |
| `cs.date()` | 选择所有日期列。 |
| `cs.datetime(…)` | 选择所有日期时间列，可选地按时间单位/时区过滤。 |
| `cs.decimal()` | 选择所有小数列。 |
| `cs.duration(…)` | 选择所有持续时间列，可选地按时间单位过滤。 |



##### 基于位置的选择

第三种选择器类型利用列的位置进行选择。表 10-3 列出了与位置相关的三个选择器函数。

表 10-3. 按位置选择列的函数

| 函数 | 描述 |
| --- | --- |
| `cs.by_index(…)` | 选择所有匹配给定索引（或范围对象）的列。 |
| `cs.first()` | 选择当前作用域中的第一列。 |
| `cs.last()` | 选择当前作用域中的最后一列。 |

你很少会需要使用这种方式。一个例子是，当你有一个包含许多遵循某种模式的列的 DataFrame，且列名不够具体以区分时。在这种情况下，你可以说，使用 `cs.by_index()` 函数和一个 `range` 对象来选择每隔一列。在我们的 `rebels` DataFrame 中，没有任何东西将每隔一列联系在一起，但如果我们想选择每隔一列，那么可以这样做：

```
rebels.select(cs.by_index(range(0, 999, 3))) 
```

```
shape: (3, 5)
┌────────────────┬────────────┬────────────┬───────────┬───────────────────────┐
│ name           │ hair_color │ birth_year │ homeworld │ starships             │
│ ---            │ ---        │ ---        │ ---       │ ---                   │
│ str            │ str        │ f64        │ str       │ list[str]             │
╞════════════════╪════════════╪════════════╪═══════════╪═══════════════════════╡
│ Han Solo       │ brown      │ 29.0       │ Corellia  │ "Millennium Falcon"… │
│ Leia Organa    │ brown      │ 19.0       │ Alderaan  │ null                  │
│ Luke Skywalker │ blond      │ 19.0       │ Tatooine  │ ["X-wing", "Imperial… │
└────────────────┴────────────┴────────────┴───────────┴───────────────────────┘
```

[![1](img/#ch10.xhtml_co_python_polars__the_definitive_guide_CO46-1)

范围的结束值并不重要，只要它大于列数即可。

另一个例子：假设你刚刚使用 `df.with_columns()` 方法（将在下一节介绍）创建了两个新列，并且你想选择这些列以及 `name` 列。知道这些列被添加到了 DataFrame 的右侧，你可以这样做：

```
rebels.select("name", cs.by_index(range(-2, 0)))
```

```
shape: (3, 3)
┌────────────────┬────────────┬──────────────┐
│ name           │ birth_date │ screen_time  │
│ ---            │ ---        │ ---          │
│ str            │ date       │ duration[μs] │
╞════════════════╪════════════╪══════════════╡
│ Han Solo       │ 1948-06-01 │ 1h 12m 37s   │
│ Leia Organa    │ 1958-05-30 │ 1h 3m 40s    │
│ Luke Skywalker │ 1958-05-30 │ 1h 58m 44s   │
└────────────────┴────────────┴──────────────┘
```

如果是单列，你也可以使用函数 `cs.last()`。

#### 越界

如果你向 `cs.index()` 传递一个越界的索引，你会得到一个错误：

```
rebels.select(cs.by_index(20))
```

```
ColumnNotFoundError: nth

Resolved plan until failure:

	---> FAILED HERE RESOLVING 'select' <---
DF ["name", "height", "mass", "hair_color"]; PROJECT */15 COLUMNS; SELECTION: No
ne
```

然而，如果你传递一个越界的 `range` 对象（例如 `range(20, 22)`），你不会得到错误；你只会得到一个空的 DataFrame：

```
rebels.select(cs.by_index(range(20, 22)))
```

```
shape: (0, 0)
┌┐
╞╡
└┘
```

##### 组合选择器

选择器可以组合以产生复杂的选择。这正是它们灵活性的体现：它们允许你以以前不可能的方式指定列。

例如，在第 7 章中，我们演示了无法同时按名称和数据类型指定列。使用选择器，这是可能的。选择，比如说，名为 `hair_color` 的列和所有具有数值数据类型的列，看起来像这样：

```
rebels.select(cs.by_name("hair_color") | cs.numeric())
```

```
shape: (3, 4)
┌────────┬──────┬────────────┬────────────┐
│ height │ mass │ hair_color │ birth_year │
│ ---    │ ---  │ ---        │ ---        │
│ u16    │ f64  │ str        │ f64        │
╞════════╪══════╪════════════╪════════════╡
│ 180    │ 80.0 │ brown      │ 29.0       │
│ 150    │ 49.0 │ brown      │ 19.0       │
│ 172    │ 77.0 │ blond      │ 19.0       │
└────────┴──────┴────────────┴────────────┘
```

字符 `|` 是 `OR` 运算符，是选择器支持的五种集合运算符之一，在表 10-4 中列出并附有描述。

表 10-4. 用于组合选择器的集合运算符

| 操作 | 内联运算符 | 描述 |
| --- | --- | --- |
| 并集 | `&#124;` | `x`，或 `y`，或两者 |
| 交集 | `&` | 同时包含 `x` 和 `y` |
| 差集 | `-` | 包含 `x` 但不包含 `y` |
| 对称差集 | `^` | 包含 `x` 或 `y`，但不同时包含两者 |
| 补集 | `~` | 不包含在 `x` 中 |

以下代码片段演示了这五种集合运算符，应用于两个选择器 `x` 和 `y`，作用于一个示例 DataFrame `df`：

```
df = pl.DataFrame({"d": 1, "i": True, "s": True, "c": True, "o": 1.0})

print(df)

x = cs.by_name("d", "i", "s")
y = cs.boolean()

print("\nselector => columns")

for s in ["x", "y", "x | y", "x & y", "x - y", "x ^ y", "~x", "x - x"]:
    print(f"{s:8} => {cs.expand_selector(df, eval(s))}")
```



```
shape: (1, 5)
┌─────┬──────┬──────┬──────┬─────┐
│ d   │ i    │ s    │ c    │ o   │
│ --- │ ---  │ ---  │ ---  │ --- │
│ i64 │ bool │ bool │ bool │ f64 │
╞═════╪══════╪══════╪══════╪═════╡
│ 1   │ true │ true │ true │ 1.0 │
└─────┴──────┴──────┴──────┴─────┘

selector => columns
x        => ('d', 'i', 's')
y        => ('i', 's', 'c')
x | y    => ('d', 'i', 's', 'c')
x & y    => ('i', 's')
x - y    => ('d',)
x ^ y    => ('d', 'c')
~x       => ('c', 'o')
x - x    => ()
```

尽管我们称它们为集合运算符，但结果实际上是元组。这是一件好事，因为使用这些运算符时，列的顺序会被保留。

选择器 `x - x` 表明你可能会得到没有列的结果，如果将其应用于 DataFrame，则会产生一个空的 DataFrame：

```
df.select(x - x)
```

```
shape: (0, 0)
┌┐
╞╡
└┘
```

#### 将列前置

这是一个巧妙的代码片段，可以轻松地将特定列移到前面，这得益于 Python 3.8 引入的 [海象运算符](https://docs.python.org/3/whatsnew/3.8.xhtml#assignment-expressions) (`:=`)。海象运算符允许你在第一个参数中将选择器赋值给变量 `first`，然后在第二个参数中重用和修改它。以下示例将两个特定列 `c` 和 `i` 移到前面：

```
print(df.select(first := cs.by_name("c", "i"), ~first))
print(f"first: {first}, ~first: {~first}")
```

```
shape: (1, 5)
┌──────┬──────┬─────┬──────┬─────┐
│ c    │ i    │ d   │ s    │ o   │
│ ---  │ ---  │ --- │ ---  │ --- │
│ bool │ bool │ i64 │ bool │ f64 │
╞══════╪══════╪═════╪══════╪═════╡
│ true │ true │ 1   │ true │ 1.0 │
└──────┴──────┴─────┴──────┴─────┘
first: cols(["c", "i"]), ~first: selector
```

下一个示例将最后一列（`o`）移到前面。这在创建新列后特别有用，这也是下一节的主题。

```
print(df.select(first := cs.last(), ~first))
print(f"first: {first}, ~first: {~first}")
```

```
shape: (1, 5)
┌─────┬─────┬──────┬──────┬──────┐
│ o   │ d   │ i    │ s    │ c    │
│ --- │ --- │ ---  │ ---  │ ---  │
│ f64 │ i64 │ bool │ bool │ bool │
╞═════╪═════╪══════╪══════╪══════╡
│ 1.0 │ 1   │ true │ true │ true │
└─────┴─────┴──────┴──────┴──────┘
first: nth(-1), ~first: selector
```

#### 创建列

你可以使用 `df.with_columns()` 方法创建一个或多个新列。这些新列会被添加到 DataFrame 的最右侧。图 10-2 从概念上说明了这个操作。

![ppdg 1002](img/ppdg_1002.png)

##### 图 10-2\. 创建新列，新列被添加到右侧

例如，使用 `mass` 和 `height` 列，我们可以计算每个叛军的体重指数（BMI）：

```
rebels.with_columns(bmi=pl.col("mass") / ((pl.col("height") / 100) ** 2))
```

```
shape: (3, 16)
┌────────────────┬────────┬──────┬───┬────────────┬──────────────┬───────────┐
│ name           │ height │ mass │ … │ birth_date │ screen_time  │ bmi       │
│ ---            │ ---    │ ---  │   │ ---        │ ---          │ ---       │
│ str            │ u16    │ f64  │   │ date       │ duration[μs] │ f64       │
╞════════════════╪════════╪══════╪═══╪════════════╪══════════════╪═══════════╡
│ Han Solo       │ 180    │ 80.0 │ … │ 1948-06-01 │ 1h 12m 37s   │ 24.691358 │
│ Leia Organa    │ 150    │ 49.0 │ … │ 1958-05-30 │ 1h 3m 40s    │ 21.777778 │
│ Luke Skywalker │ 172    │ 77.0 │ … │ 1958-05-30 │ 1h 58m 44s   │ 26.027582 │
└────────────────┴────────┴──────┴───┴────────────┴──────────────┴───────────┘
```

这里，所有原始列都被包含在内，新列被添加到末尾。

#### 列可以被覆盖！

如果你创建的新列与现有列同名，现有列将被覆盖。这是一个常见的陷阱，因此在创建新列时要小心。

```
df = pl.DataFrame({"a": [1, 2, 3]})
df.with_columns(pl.col("a") * 2)
```

```
shape: (3, 1)
┌─────┐
│ a   │
│ --- │
│ i64 │
╞═════╡
│ 2   │
│ 4   │
│ 6   │
└─────┘
```

在这个例子中，原始列 `a` 被新列 `a` 覆盖了。

如果你想保留原始列，可以重命名新列：

```
df.with_columns(a2=pl.col("a") * 2)
```

```
shape: (3, 2)
┌─────┬─────┐
│ a   │ a2  │
│ --- │ --- │
│ i64 │ i64 │
╞═════╪═════╡
│ 1   │ 2   │
│ 2   │ 4   │
│ 3   │ 6   │
└─────┴─────┘
```

在这个例子中，新列被命名为 `a2`，因此原始列 `a` 得以保留。

你可以使用单个 `df.with_columns()` 调用创建多个新列。我们还可以计算叛军们在死星^(3)主反应堆被摧毁时的年龄：

```
from datetime import datetime

rebels.with_columns(
    bmi=pl.col("mass") / ((pl.col("height") / 100) ** 2),
    age_destroy=(
        (datetime(1983, 5, 25) - pl.col("birth_date")).dt.total_days() / 365
    ).cast(pl.UInt8),
)
```

```
shape: (3, 17)
┌────────────────┬────────┬──────┬───┬──────────────┬───────────┬─────────────┐
│ name           │ height │ mass │ … │ screen_time  │ bmi       │ age_destroy │
│ ---            │ ---    │ ---  │   │ ---          │ ---       │ ---         │
│ str            │ u16    │ f64  │   │ duration[μs] │ f64       │ u8          │
╞════════════════╪════════╪══════╪═══╪══════════════╪═══════════╪═════════════╡
│ Han Solo       │ 180    │ 80.0 │ … │ 1h 12m 37s   │ 24.691358 │ 35          │
│ Leia Organa    │ 150    │ 49.0 │ … │ 1h 3m 40s    │ 21.777778 │ 25          │
│ Luke Skywalker │ 172    │ 77.0 │ … │ 1h 58m 44s   │ 26.027582 │ 25          │
└────────────────┴────────┴──────┴───┴──────────────┴───────────┴─────────────┘
```

表达式不能相互依赖，因为它们是并行执行的。这意味着如果你想创建两个新列，第二个不能依赖于第一个。如果它们相互依赖，你就必须使用单独的 `df.with_columns()` 调用。

以下代码片段中，我们想添加 BMI 类别，但会产生一个错误，提示找不到 `bmi` 列：

```
rebels.with_columns(
    bmi=pl.col("mass") / ((pl.col("height") / 100) ** 2),
    bmi_cat=pl.col("bmi").cut(
        [18.5, 25], labels=["Underweight", "Normal", "Overweight"]
    ),
)
```

```
ColumnNotFoundError: bmi

Resolved plan until failure:

	---> FAILED HERE RESOLVING 'with_columns' <---
DF ["name", "height", "mass", "hair_color"]; PROJECT */15 COLUMNS; SELECTION: No
ne
```

解决方案是多次使用 `df.with_columns()` 方法：

```
(
    rebels.with_columns(
        bmi=pl.col("mass") / ((pl.col("height") / 100) ** 2)
    ).with_columns(
        bmi_cat=pl.col("bmi").cut(
            [18.5, 25], labels=["Underweight", "Normal", "Overweight"]
        )
    )
)
```

```
shape: (3, 17)
┌────────────────┬────────┬──────┬───┬──────────────┬───────────┬────────────┐
│ name           │ height │ mass │ … │ screen_time  │ bmi       │ bmi_cat    │
│ ---            │ ---    │ ---  │   │ ---          │ ---       │ ---        │
│ str            │ u16    │ f64  │   │ duration[μs] │ f64       │ cat        │
╞════════════════╪════════╪══════╪═══╪══════════════╪═══════════╪════════════╡
│ Han Solo       │ 180    │ 80.0 │ … │ 1h 12m 37s   │ 24.691358 │ Normal     │
│ Leia Organa    │ 150    │ 49.0 │ … │ 1h 3m 40s    │ 21.777778 │ Normal     │
│ Luke Skywalker │ 172    │ 77.0 │ … │ 1h 58m 44s   │ 26.027582 │ Overweight │
└────────────────┴────────┴──────┴───┴──────────────┴───────────┴────────────┘
```

你也可以使用 `df.select()` 方法来创建新列。这允许你选择列的子集，同时创建新列。

实际上，`df.with_columns(<new_columns>)` 与 `df.select(pl.all(), <new_columns>)` 执行的操作相同，但前者更清晰简洁。




请记住，在 Python 中关键字参数必须出现在最后，因此，如果你想让新列出现在中间某个位置，请务必使用 `Expr.alias()` 方法来命名，而不是使用关键字方法来命名新列。

如果你尝试使用关键字方法在 DataFrame 中间添加新列，你会得到一个 `SyntaxError`：

```
starwars.select(
    "name",
    bmi=(pl.col("mass") / ((pl.col("height") / 100) ** 2)),
    "species",
)
```

```
SyntaxError: positional argument follows keyword argument (1904324014.py, line 6
)
```

让我们用正确的方法来做，看看哪些《星球大战》角色的 BMI 最高：

```
(
    starwars.select(
        "name",
        (pl.col("mass") / ((pl.col("height") / 100) ** 2)).alias("bmi"),  
        "species",
    )
    .drop_nulls()
    .top_k(5, by="bmi")  
)
```

```
shape: (5, 3)
┌───────────────────────┬────────────┬────────────────┐
│ name                  │ bmi        │ species        │
│ ---                   │ ---        │ ---            │
│ str                   │ f64        │ str            │
╞═══════════════════════╪════════════╪════════════════╡
│ Jabba Desilijic Tiure │ 443.428571 │ Hutt           │
│ Dud Bolt              │ 50.928022  │ Vulptereen     │
│ Yoda                  │ 39.02663   │ Yoda's species │
│ Owen Lars             │ 37.874006  │ Human          │
│ IG-88                 │ 35.0       │ Droid          │
└───────────────────────┴────────────┴────────────────┘
```

![1](img/#ch10.xhtml_co_python_polars__the_definitive_guide_CO47-1)

请注意，`mass` 和 `height` 列本身不需要被选中。

![2](img/#ch10.xhtml_co_python_polars__the_definitive_guide_CO47-2)

你将在下一章中了解更多关于 `Expr.drop_nulls()` 和 `Expr.top_k()` 方法的内容。

#### 创建新列

实际上，`df.with_columns()` 是 `df.select()` 的一个便捷方法，它是语法糖，除了选择所有现有列外，还会选择放入 `df.with_columns()` 方法中的表达式。举例说明：

```
df.with_columns(pl.lit(1).alias("ones"))
```

等同于：

```
df.select(pl.all(), pl.lit(1).alias("ones"))
```

#### 相关列操作

除了选择和创建，还有一些相关的列操作值得了解，即：删除、重命名和堆叠。

##### 删除

有时，指定你*不*想保留的列比指定所有你*想*保留的列更方便。为此，有 `df.drop()` 方法：

```
rebels.drop("name", "films", "screen_time", strict=False) 
```

![1](img/#ch10.xhtml_co_python_polars__the_definitive_guide_CO48-1)

将关键字参数 `strict` 设置为 `False` 允许你指定 DataFrame 中不存在的列而不会出错。

```
shape: (3, 13)
┌────────┬──────┬────────────┬───┬───────────┬───────────┬───────────┐
│ height │ mass │ hair_color │ … │ vehicles  │ starships │ birth_dat │
│ ---    │ ---  │ ---        │   │ ---       │ ---       │ e         │
│ u16    │ f64  │ str        │   │ list[str] │ list[str] │ ---       │
│        │      │            │   │           │           │ date      │
╞════════╪══════╪════════════╪═══╪═══════════╪═══════════╪═══════════╡
│ 180    │ 80.0 │ brown      │ … │ null      │ "Millenn │ 1948-06-0 │
│        │      │            │   │           │ ium       │ 1         │
│        │      │            │   │           │ Falcon"…  │           │
│ 150    │ 49.0 │ brown      │ … │ ["Imperia │ null      │ 1958-05-3 │
│        │      │            │   │ l Speeder │           │ 0         │
│        │      │            │   │ B…        │           │           │
│ 172    │ 77.0 │ blond      │ … │ ["Snowspe │ ["X-wing" │ 1958-05-3 │
│        │      │            │   │ eder",    │ , "Imperi │ 0         │
│        │      │            │   │ "Imp…     │ al…       │           │
└────────┴──────┴────────────┴───┴───────────┴───────────┴───────────┘
```

`df.drop()` 方法可以说比使用以下方法更简单、更明确：

```
rebels.select(~cs.by_name("name", "films", "screen_time"))
```

或者：

```
rebels.select(cs.exclude("name", "films", "screen_time"))
```

##### 重命名

从技术上讲，你可以使用 `df.select()` 方法重命名列，但这不是很方便，因为你必须指定所有你想重命名和保留的列。最好使用 `df.rename()` 方法，它接受一个字典或一个函数。以下代码片段演示了这两种方式：

```
(
    rebels.rename({"homeworld": "planet", "mass": "weight"})
    .rename(lambda s: s.removesuffix("_color"))
    .select("name", "planet", "weight", "hair", "skin", "eye")  
)
```

```
shape: (3, 6)
┌────────────────┬──────────┬────────┬───────┬───────┬───────┐
│ name           │ planet   │ weight │ hair  │ skin  │ eye   │
│ ---            │ ---      │ ---    │ ---   │ ---   │ ---   │
│ str            │ str      │ f64    │ str   │ str   │ str   │
╞════════════════╪══════════╪════════╪═══════╪═══════╪═══════╡
│ Han Solo       │ Corellia │ 80.0   │ brown │ fair  │ brown │
│ Leia Organa    │ Alderaan │ 49.0   │ brown │ light │ brown │
│ Luke Skywalker │ Tatooine │ 77.0   │ blond │ fair  │ blue  │
└────────────────┴──────────┴────────┴───────┴───────┴───────┘
```

[![1](img/#ch10.xhtml_co_python_polars__the_definitive_guide_CO49-1)

这里的 `df.select()` 仅用于让新列名彼此相邻显示。

##### 堆叠

如果你有第二个 DataFrame 或一个或多个与第一个 DataFrame 长度相同的 Series，那么你可以使用 `df.hstack()` 方法通过水平堆叠来组合它们。让我们创建两个小的 DataFrame 和一个包含引语的新 Series，并将它们组合起来：

```
rebel_names = rebels.select("name")
rebel_colors = rebels.select(cs.ends_with("_color"))
rebel_quotes = pl.Series(
    "quote",
    [
        "You know, sometimes I amaze myself.",
        "That doesn't sound too hard.",
        "I have a bad feeling about this.",
    ],
)

(rebel_names.hstack(rebel_colors).hstack([rebel_quotes])) 
```

```
shape: (3, 5)
┌────────────────┬────────────┬────────────┬───────────┬──────────────────┐
│ name           │ hair_color │ skin_color │ eye_color │ quote            │
│ ---            │ ---        │ ---        │ ---       │ ---              │
│ str            │ str        │ str        │ str       │ str              │
╞════════════════╪════════════╪════════════╪═══════════╪══════════════════╡
│ Han Solo       │ brown      │ fair       │ brown     │ You know,        │
│                │            │            │           │ sometimes I      │
│                │            │            │           │ amaze myself.    │
│ Leia Organa    │ brown      │ light      │ brown     │ That doesn't     │
│                │            │            │           │ sound too hard.  │
│ Luke Skywalker │ blond      │ fair       │ blue      │ I have a bad     │
│                │            │            │           │ feeling about    │
│                │            │            │           │ this.            │
└────────────────┴────────────┴────────────┴───────────┴──────────────────┘
```

![1](img/#ch10.xhtml_co_python_polars__the_definitive_guide_CO50-1)

请确保你传递的是一个 Series 列表。

以这种方式组合 DataFrame 或 Series 时，你必须确保它们正确对齐；否则你会得到错误的结果。我们将在第 14 章中讨论堆叠，以及有时可能更合适的连接。

##### 添加行索引

如果你想添加一个包含递增整数的列，可以使用 `df.with_row_index()` 方法。此方法接受两个可选参数 `name` 和 `offset`，默认值分别为 "index" 和 0：

```
rebels.with_row_index(name="rebel_id", offset=1)
```




```
shape: (3, 16)
┌──────────┬────────────────┬────────┬───┬────────────┬──────────────┐
│ rebel_id │ name           │ height │ … │ birth_date │ screen_time  │
│ ---      │ ---            │ ---    │   │ ---        │ ---          │
│ u32      │ str            │ u16    │   │ date       │ duration[μs] │
╞══════════╪════════════════╪════════╪═══╪════════════╪══════════════╡
│ 1        │ Han Solo       │ 180    │ … │ 1948-06-01 │ 1h 12m 37s   │
│ 2        │ Leia Organa    │ 150    │ … │ 1958-05-30 │ 1h 3m 40s    │
│ 3        │ Luke Skywalker │ 172    │ … │ 1958-05-30 │ 1h 58m 44s   │
└──────────┴────────────────┴────────┴───┴────────────┴──────────────┘
```

#### 本章要点

在本章中，我们探讨了如何选择和创建列，以及一些相关操作。关键要点如下：

*   你可以通过多种方式选择列。

*   在许多情况下，使用 `pl.col()` 就足以指定列。

*   选择器允许你根据列名、数据类型和位置来指定列。

*   基于位置进行选择很少是个好主意。

*   选择器提供了更大的灵活性，因为它们可以使用集合操作进行组合。

*   你可以使用 `df.select()` 或 `df.with_columns()` 来创建新列。

*   当创建多个相互依赖的新列时，请使用多个 `df.with_columns()` 调用。

*   有许多相关的列操作，包括重命名和堆叠。

在下一章中，我们将探讨如何过滤和排序行。

^(1) 本章介绍的方法也可应用于 LazyFrames。

^(2) `birth_year` 列中的年份以银河标准历的*雅文战役前*（BBY）表示，这意味着卢克和莱娅在雅文战役发生时都是 19 岁。`birth_date` 列中的日期以公历的公元纪年表示，假设 0 BBY 始于公元 1977 年 5 月 25 日，即《星球大战：第四集：新希望》在美国上映的日期。`screen_time` 列中的时间是该[角色在原三部曲三部电影中出现在屏幕上的总时长](https://www.screentimecentral.com/star-wars-characters)。换句话说，我们为这个 DataFrame 设计额外的时序列时玩得太开心了。

^(3) 当然是《绝地归来》中的第二个。

### 第 11 章 过滤和排序行

上一章是关于列的，而本章则完全关于 DataFrame 中的行^(1)。我们将主要探讨你可以对行执行的两种操作：

*   使用 `df.filter()` 方法过滤行

*   使用 `df.sort()` 方法排序行

通过过滤，你可以根据行的值选择行的子集。通过排序，你可以根据行的值重新排列行；行的数量保持不变。除此之外，我们还将讨论与过滤和排序相关的各种其他方法。

你将使用一个关于电动工具的小型 DataFrame，这些工具通常可以在业余木工的车库中找到。对于每种工具，我们都有其类型、产品代码、品牌、是否为无线工具、价格以及 RPM（每分钟转速）。以下是 `tools` DataFrame 的样子：

```
tools = pl.read_csv("data/tools.csv")
tools
```

```
shape: (10, 6)
┌───────────────────────┬──────────────┬────────┬──────────┬───────┬───────┐
│ tool                  │ product      │ brand  │ cordless │ price │ rpm   │
│ ---                   │ ---          │ ---    │ ---      │ ---   │ ---   │
│ str                   │ str          │ str    │ bool     │ i64   │ i64   │
╞═══════════════════════╪══════════════╪════════╪══════════╪═══════╪═══════╡
│ Rotary Hammer         │ HR2230       │ Makita │ false    │ 199   │ 1050  │
│ Miter Saw             │ GCM 8 SJL    │ Bosch  │ false    │ 391   │ 5500  │
│ Plunge Cut Saw        │ DSP600ZJ     │ Makita │ true     │ 459   │ 6300  │
│ Impact Driver         │ DTD157Z      │ Makita │ true     │ 156   │ 3000  │
│ Jigsaw                │ PST 900 PEL  │ Bosch  │ false    │ 79    │ 3100  │
│ Angle Grinder         │ DGA504ZJ     │ Makita │ true     │ 229   │ 8500  │
│ Nail Gun              │ DPSB2IN1-XJ  │ DeWalt │ true     │ 129   │ null  │
│ Router                │ POF 1400 ACE │ Bosch  │ false    │ 185   │ 28000 │
│ Random Orbital Sander │ DBO180ZJ     │ Makita │ true     │ 199   │ 11000 │
│ Table Saw             │ DWE7485      │ DeWalt │ false    │ 516   │ 5800  │
└───────────────────────┴──────────────┴────────┴──────────┴───────┴───────┘
```

让我们开始过滤。

#### 过滤行

DataFrame 的行可以使用 `df.filter()` 方法进行过滤。过滤使我们能够回答涉及“至少是”或“等于”等短语的问题。例如，哪些工具是牧田（Makita）的？或者：哪些工具是无线的？图 11-1 从概念上说明了此操作。

![ppdg 1101](img/ppdg_1101.png)

##### 图 11-1. 过滤根据一列或多列或表达式的值保留行

要过滤行，你需要指定要保留哪些行。这可以使用表达式、列名和约束来完成。我们将首先讨论表达式，因为它们是三者中最灵活的。

##### 基于表达式进行过滤

过滤行的第一种方法是使用表达式。你已经在第 7 章中看到过它们的实际应用。它们是三种过滤方式中最灵活的，因为你可以使用所有类型的比较（如等于和大于），并使用布尔代数（如或和与）将它们组合起来。如果你需要复习，可以参考第 9 章中关于比较和布尔代数操作的讨论。

表达式允许你构思各种过滤器。只需确保表达式计算结果为布尔 Series。`True` 表示相应的行将被保留，`False` 表示将被丢弃。

让我们过滤 `tools` DataFrame，以保留我们最喜欢的工具，即牧田的无线工具：

```
tools.filter(pl.col("cordless") & (pl.col("brand") == "Makita")) 
```

![1](img/#ch11.xhtml_co_python_polars__the_definitive_guide_CO51-1)

你不需要写 `pl.col("cordless") == True`，因为 `cordless` 列的数据类型已经是布尔型。

```
shape: (4, 6)
┌───────────────────────┬──────────┬────────┬──────────┬───────┬───────┐
│ tool                  │ product  │ brand  │ cordless │ price │ rpm   │
│ ---                   │ ---      │ ---    │ ---      │ ---   │ ---   │
│ str                   │ str      │ str    │ bool     │ i64   │ i64   │
╞═══════════════════════╪══════════╪════════╪══════════╪═══════╪═══════╡
│ Plunge Cut Saw        │ DSP600ZJ │ Makita │ true     │ 459   │ 6300  │
│ Impact Driver         │ DTD157Z  │ Makita │ true     │ 156   │ 3000  │
│ Angle Grinder         │ DGA504ZJ │ Makita │ true     │ 229   │ 8500  │
│ Random Orbital Sander │ DBO180ZJ │ Makita │ true     │ 199   │ 11000 │
└───────────────────────┴──────────┴────────┴──────────┴───────┴───────┘
```

#### 使用逗号代替与号

如果你的表达式由多个部分组成，并使用与运算符（`&`）组合，那么你也可以将这些部分作为单独的参数传递给 `df.filter()` 方法。这意味着上面的代码片段可以重写为：

```
tools.filter(pl.col("cordless"), pl.col("brand") == "Makita")
```

根据你的偏好，这可能会提高过滤器的可读性。请记住，这不适用于或运算符（`|`）。

##### 基于列名进行过滤



使用`df.filter()`的第二种方式是指定列名。如果某一列是布尔类型，例如`tools` DataFrame 中的`cordless`列，你可以直接使用列名，而无需自己将其转换为表达式。例如，要选择所有无线工具（而不仅仅是牧田品牌的），你可以使用：

```
tools.filter("cordless")
```

```
shape: (5, 6)
┌───────────────────────┬─────────────┬────────┬──────────┬───────┬───────┐
│ tool                  │ product     │ brand  │ cordless │ price │ rpm   │
│ ---                   │ ---         │ ---    │ ---      │ ---   │ ---   │
│ str                   │ str         │ str    │ bool     │ i64   │ i64   │
╞═══════════════════════╪═════════════╪════════╪══════════╪═══════╪═══════╡
│ Plunge Cut Saw        │ DSP600ZJ    │ Makita │ true     │ 459   │ 6300  │
│ Impact Driver         │ DTD157Z     │ Makita │ true     │ 156   │ 3000  │
│ Angle Grinder         │ DGA504ZJ    │ Makita │ true     │ 229   │ 8500  │
│ Nail Gun              │ DPSB2IN1-XJ │ DeWalt │ true     │ 129   │ null  │
│ Random Orbital Sander │ DBO180ZJ    │ Makita │ true     │ 199   │ 11000 │
└───────────────────────┴─────────────┴────────┴──────────┴───────┴───────┘
```

你可以指定多个列名，但请记住，它们都必须是布尔类型。

#### Polars 无法处理真值

在 Python 语言中，有 *真值* 和 *假值* 的概念。一个值是真值还是假值，取决于它在转换为布尔值时会变成 `True` 还是 `False`。假值包括 `False` 本身、数字零以及空的序列、集合和字符串。其他所有值都是真值。这意味着像 `(my_name != "") and (len(my_list) > 0)` 这样的 Python 代码可以重写为 `my_name and my_list`。

由于这种语言特性，你可能认为 Python Polars 在过滤时会允许非布尔列和表达式。然而，Polars 是用 Rust 构建的，因此比 Python 更严格：只有布尔列和构造布尔 Series 的表达式才能用于过滤。

你可以通过使用比较将非布尔表达式转换为布尔表达式。例如，要测试非空字符串和非空列表，你可以分别使用 `pl.col("my_name") != ""` 和 `pl.col("my_list").list.len() > 0`。

##### 基于约束条件进行过滤

使用`df.filter()`的第三种方式是指定约束条件。一个*约束条件*由一个列名和一个值组成。^(2) 使用约束条件再次过滤无线牧田工具如下所示：

```
tools.filter(cordless=True, brand="Makita")
```

```
shape: (4, 6)
┌───────────────────────┬──────────┬────────┬──────────┬───────┬───────┐
│ tool                  │ product  │ brand  │ cordless │ price │ rpm   │
│ ---                   │ ---      │ ---    │ ---      │ ---   │ ---   │
│ str                   │ str      │ str    │ bool     │ i64   │ i64   │
╞═══════════════════════╪══════════╪════════╪══════════╪═══════╪═══════╡
│ Plunge Cut Saw        │ DSP600ZJ │ Makita │ true     │ 459   │ 6300  │
│ Impact Driver         │ DTD157Z  │ Makita │ true     │ 156   │ 3000  │
│ Angle Grinder         │ DGA504ZJ │ Makita │ true     │ 229   │ 8500  │
│ Random Orbital Sander │ DBO180ZJ │ Makita │ true     │ 199   │ 11000 │
└───────────────────────┴──────────┴────────┴──────────┴───────┴───────┘
```

实际上，列名被指定为关键字参数。由于 Python 语言的工作方式，这有几个限制：

*   列名只能包含字母（`a-z`、`A-Z`）、数字（`0-9`）和下划线（`_`），不能以数字开头，也不能是 Python 中的保留关键字（例如 `if`、`class`、`global`）。

*   如果你将约束条件与其他两种方式（表达式和列名）结合使用，约束条件必须出现在最后。

*   值必须始终指定，包括 `True`。

*   仅支持相等比较，并且必须使用一个等号（`=`）而不是两个来编写。此外，[Python 风格指南](https://peps.python.org/pep-0008/#other-recommendations)指出，等号周围不应有任何空格。

#### 不要自我设限

由于其局限性，我们建议不要使用约束条件。我们的建议是使用表达式进行过滤。它们更冗长，但至少你不会限制自己的表达能力。

#### 对行进行排序

通过排序，你可以根据一列或多列中的值来改变行的顺序。行数保持不变。排序使我们能够回答涉及“最多”或“最低”等短语的问题。例如，我们拥有哪个品牌的工具最多？或者：价格最低的工具是什么？图 11-2 从概念上说明了此操作。

![ppdg 1102](img/ppdg_1102.png)

##### 图 11-2\. 排序根据一列或多列或表达式中的值重新排列行

最常见的是对数字进行排序，但你也可以对字符串（按字母顺序）、日期（按时间顺序）和时间（也按时间顺序）进行排序。你还可以对容器数据类型（如结构体和列表）进行排序，我们将在后面向你展示。在接下来的几节中，我们将探讨基于单列、多列和表达式的排序。

##### 基于单列进行排序

要排序，你可以使用`df.sort()`方法。调用此方法最简单的方式是指定一个列名：

```
tools.sort("price")
```

```
shape: (10, 6)
┌────────────────┬─────────────┬────────┬──────────┬───────┬──────┐
│ tool           │ product     │ brand  │ cordless │ price │ rpm  │
│ ---            │ ---         │ ---    │ ---      │ ---   │ ---  │
│ str            │ str         │ str    │ bool     │ i64   │ i64  │
╞════════════════╪═════════════╪════════╪══════════╪═══════╪══════╡
│ Jigsaw         │ PST 900 PEL │ Bosch  │ false    │ 79    │ 3100 │
│ Nail Gun       │ DPSB2IN1-XJ │ DeWalt │ true     │ 129   │ null │
│ …              │ …           │ …      │ …        │ …     │ …    │
│ Plunge Cut Saw │ DSP600ZJ    │ Makita │ true     │ 459   │ 6300 │
│ Table Saw      │ DWE7485     │ DeWalt │ false    │ 516   │ 5800 │
└────────────────┴─────────────┴────────┴──────────┴───────┴──────┘
```

如你所见，默认情况下值按升序排序。表 11-1 列出了`df.sort()`方法接受的其他参数。

表 11-1\. `df.sort()`方法的常用参数

| 参数 | 描述 |

| --- | --- |

| `descending` | 按降序排序。当按多列排序时，可以通过传递一个布尔值序列来为每列指定。默认为 `False`。 |

| `nulls_last` | 将空值放在最后。默认为 `False`。 |

| `multithreaded` | 使用多线程进行排序。默认为 `True`。^(a) |

| `maintain_order` | 当元素相等时是否应保持顺序。默认为 `False`。 |

| ^(a) 仅当你的 Polars 代码是已经是多线程的应用程序的一部分时，才将此设置为 `False`。 |

##### 反向排序

你可以通过将`descending`关键字设置为`True`来改变默认顺序：

```
tools.sort("price", descending=True)
```



#### 升序还是降序？

请确保使用 `descending` 关键字，而不是 `ascending`，否则会出错：

```python
tools.sort("price", ascending=False)
```

```
TypeError: DataFrame.sort() got an unexpected keyword argument 'ascending'
```

这一点很容易忘记，特别是如果你习惯了 Pandas，在那里你可以使用 `ascending=False` 来反转顺序。

##### 基于多列排序

要基于多列排序，你可以将多个列名作为单独的参数指定：

```python
tools.sort("brand", "price")
```

```
shape: (10, 6)
┌────────────────┬──────────────┬────────┬──────────┬───────┬───────┐
│ tool           │ product      │ brand  │ cordless │ price │ rpm   │
│ ---            │ ---          │ ---    │ ---      │ ---   │ ---   │
│ str            │ str          │ str    │ bool     │ i64   │ i64   │
╞════════════════╪══════════════╪════════╪══════════╪═══════╪═══════╡
│ Jigsaw         │ PST 900 PEL  │ Bosch  │ false    │ 79    │ 3100  │
│ Router         │ POF 1400 ACE │ Bosch  │ false    │ 185   │ 28000 │
│ …              │ …            │ …      │ …        │ …     │ …     │
│ Angle Grinder  │ DGA504ZJ     │ Makita │ true     │ 229   │ 8500  │
│ Plunge Cut Saw │ DSP600ZJ     │ Makita │ true     │ 459   │ 6300  │
└────────────────┴──────────────┴────────┴──────────┴───────┴───────┘
```

同样，默认情况下，所有指定的列都按升序排序。将 `descending` 设置为 `True` 将应用于所有列。如果你想为每列设置不同的排序方向，可以向 `descending` 传递一个布尔值列表：

```python
tools.sort("brand", "price", descending=[False, True])
```

```
shape: (10, 6)
┌───────────────────────┬──────────────┬────────┬──────────┬───────┬───────┐
│ tool                  │ product      │ brand  │ cordless │ price │ rpm   │
│ ---                   │ ---          │ ---    │ ---      │ ---   │ ---   │
│ str                   │ str          │ str    │ bool     │ i64   │ i64   │
╞═══════════════════════╪══════════════╪════════╪══════════╪═══════╪═══════╡
│ Miter Saw             │ GCM 8 SJL    │ Bosch  │ false    │ 391   │ 5500  │
│ Router                │ POF 1400 ACE │ Bosch  │ false    │ 185   │ 28000 │
│ …                     │ …            │ …      │ …        │ …     │ …     │
│ Random Orbital Sander │ DBO180ZJ     │ Makita │ true     │ 199   │ 11000 │
│ Impact Driver         │ DTD157Z      │ Makita │ true     │ 156   │ 3000  │
└───────────────────────┴──────────────┴────────┴──────────┴───────┴───────┘
```

请确保布尔值的数量等于你正在排序的列数。

##### 基于表达式排序

`df.sort()` 方法也接受一个或多个表达式：

```python
tools.sort(pl.col("rpm") / pl.col("price"))
```

```
shape: (10, 6)
┌───────────────────────┬──────────────┬────────┬──────────┬───────┬───────┐
│ tool                  │ product      │ brand  │ cordless │ price │ rpm   │
│ ---                   │ ---          │ ---    │ ---      │ ---   │ ---   │
│ str                   │ str          │ str    │ bool     │ i64   │ i64   │
╞═══════════════════════╪══════════════╪════════╪══════════╪═══════╪═══════╡
│ Nail Gun              │ DPSB2IN1-XJ  │ DeWalt │ true     │ 129   │ null  │
│ Rotary Hammer         │ HR2230       │ Makita │ false    │ 199   │ 1050  │
│ …                     │ …            │ …      │ …        │ …     │ …     │
│ Random Orbital Sander │ DBO180ZJ     │ Makita │ true     │ 199   │ 11000 │
│ Router                │ POF 1400 ACE │ Bosch  │ false    │ 185   │ 28000 │
└───────────────────────┴──────────────┴────────┴──────────┴───────┴───────┘
```

会创建一个临时的 Series 来对 DataFrame 进行排序。请注意，此列不会出现在结果 DataFrame 中。

正如过滤一样，表达式将为你提供最大的灵活性。然而，根据我们的经验，你最常对 DataFrame 中已存在的列进行排序。

##### 排序嵌套数据类型

你不能直接对嵌套数据类型（如结构体、列表和数组）进行排序。（我们将在第 12 章中更详细地介绍这些内容）。你首先需要提取或创建一个可排序的值。为了演示这一点，让我们创建一个新的 DataFrame `tools_collection`，它将所有工具按品牌分组到一个结构体列表中：

```python
tools_collection = tools.group_by("brand").agg(collection=pl.struct(pl.all()))
tools_collection
```

```
shape: (3, 2)
┌────────┬───────────────────────────────────────────────────────────────┐
│ brand  │ collection                                                    │
│ ---    │ ---                                                           │
│ str    │ list[struct[6]]                                               │
╞════════╪═══════════════════════════════════════════════════════════════╡
│ Makita │ [{"Rotary Hammer","HR2230","Makita",false,199,1050}, {"Plung… │
│ Bosch  │ [{"Miter Saw","GCM 8 SJL","Bosch",false,391,5500}, {"Jigsaw"… │
│ DeWalt │ [{"Nail Gun","DPSB2IN1-XJ","DeWalt",true,129,null}, {"Table … │
└────────┴───────────────────────────────────────────────────────────────┘
```

如果你尝试直接对 `collection` 列进行排序，你会得到一个错误：

```python
tools_collection.sort("collection")
```

```
thread '<unnamed>' panicked at crates/polars-core/src/series/series_trait.rs:421
:9:
`arg_sort` operation not supported for dtype `list[struct[6]]`
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
PanicException: `arg_sort` operation not supported for dtype `list[struct[6]]`
```

然而，你*可以*按列表的长度对它们进行排序，因为长度是一个可以排序的整数：

```python
tools_collection.sort(pl.col("collection").list.len(), descending=True)
```

```
shape: (3, 2)
┌────────┬───────────────────────────────────────────────────────────────┐
│ brand  │ collection                                                    │
│ ---    │ ---                                                           │
│ str    │ list[struct[6]]                                               │
╞════════╪═══════════════════════════════════════════════════════════════╡
│ Makita │ [{"Rotary Hammer","HR2230","Makita",false,199,1050}, {"Plung… │
│ Bosch  │ [{"Miter Saw","GCM 8 SJL","Bosch",false,391,5500}, {"Jigsaw"… │
│ DeWalt │ [{"Nail Gun","DPSB2IN1-XJ","DeWalt",true,129,null}, {"Table … │
└────────┴───────────────────────────────────────────────────────────────┘
```

另一个例子是按每个品牌的平均价格进行排序：

```python
tools_collection.sort(
    pl.col("collection")
    .list.eval(pl.element().struct.field("price"))
    .list.mean()
)
```



#### 先物化，后排序

有时，就像上一个代码片段那样，事情可能会变得有点复杂，让你怀疑自己是否正确排序。在这种情况下，先使用 `df.with_columns()` 方法构建一个新列来检查排序所依据的值会很有帮助：

```
tools_collection.with_columns(
    mean_price=pl.col("collection")
    .list.eval(pl.element().struct.field("price"))
    .list.mean()
).sort("mean_price")
```

```
shape: (3, 3)
┌────────┬──────────────────────────────────────┬────────────┐
│ brand  │ collection                           │ mean_price │
│ ---    │ ---                                  │ ---        │
│ str    │ list[struct[6]]                      │ f64        │
╞════════╪══════════════════════════════════════╪════════════╡
│ Bosch  │ [{"Miter Saw","GCM 8 SJL","Bosch",f… │ 218.333333 │
│ Makita │ [{"Rotary Hammer","HR2230","Makita"… │ 248.4      │
│ DeWalt │ [{"Nail Gun","DPSB2IN1-XJ","DeWalt"… │ 322.5      │
└────────┴──────────────────────────────────────┴────────────┘
```

结果证明我们排序的值是正确的。现在我们可以放心地将 `df.with_columns()` 改回 `df.sort()`。

#### 相关的行操作

除了过滤和排序，还有一些相关的行操作值得了解：

##### 过滤缺失值

有时，你的分析或机器学习算法无法处理缺失值。`df.drop_nulls()` 方法只保留没有缺失值的行。你可以指定应考虑哪些列。例如：

```
tools.drop_nulls("rpm").height
```

```
9
```

默认情况下会考虑所有列，这实际上等同于：

```
tools.filter(pl.all_horizontal(pl.all().is_not_null())).height
```

```
9
```

##### 切片

有时你想根据行在 DataFrame 中的位置来保留行，而不考虑它们包含的值。这通常被称为 *切片*，有几种方法可以实现：

*   使用 `df.head()` 和 `df.tail()` 分别保留前几行或后几行。例如：使用 `df.head(5)` 保留前五行。

*   使用 `df.slice()` 保留一个范围内的行。例如，从第三行到第七行：`df.slice(3, 7)`。

*   使用 `df.gather()` 保留特定的行。例如，第一、第二和第五行：`df.gather([0, 1, 4])`。

*   使用 `df.gather_every()` 每隔几行保留一行。例如，每隔一行：`df.gather_every(2)`。

    你当然可以组合这些方法来创建复杂的切片。例如，从每隔一个观测值的数据框中获取前三行：

    ```
    (tools.with_row_index().gather_every(2).head(3))
    ```

    ```
    shape: (3, 7)
    ┌───────┬────────────────┬─────────────┬───┬──────────┬───────┬──────┐
    │ index │ tool           │ product     │ … │ cordless │ price │ rpm  │
    │ ---   │ ---            │ ---         │   │ ---      │ ---   │ ---  │
    │ u32   │ str            │ str         │   │ bool     │ i64   │ i64  │
    ╞═══════╪════════════════╪═════════════╪═══╪══════════╪═══════╪══════╡
    │ 0     │ Rotary Hammer  │ HR2230      │ … │ false    │ 199   │ 1050 │
    │ 2     │ Plunge Cut Saw │ DSP600ZJ    │ … │ true     │ 459   │ 6300 │
    │ 4     │ Jigsaw         │ PST 900 PEL │ … │ false    │ 79    │ 3100 │
    └───────┴────────────────┴─────────────┴───┴──────────┴───────┴──────┘
    ```

    这里使用 `df.with_row_index()` 方法是为了明确保留了哪些行位置。

#### 顺序，顺序！

请注意，使用上述函数时，行出现的顺序很重要。

通常，在 Polars 中依赖 DataFrame 中数据的精确位置被认为是一种反模式，因为它通常意味着你知道一些 Polars 不知道的数据信息。这样 Polars 就无法利用这些信息进行进一步优化，并且会与 Polars 的声明式特性相冲突，即你基于数据条件而不是位置来定义操作。此外，由于 Polars 的并行特性，精确的数据位置在不同的运行中可能会发生不同的偏移。

##### 前 k 个和后 k 个

使用 `df.top_k()` 和 `df.bottom_k()` 方法，你可以保留具有最大或最小值的 *k* 行。例如，保留最贵的三个工具：

```
tools.top_k(3, by="price")
```

```
shape: (3, 6)
┌────────────────┬───────────┬────────┬──────────┬───────┬──────┐
│ tool           │ product   │ brand  │ cordless │ price │ rpm  │
│ ---            │ ---       │ ---    │ ---      │ ---   │ ---  │
│ str            │ str       │ str    │ bool     │ i64   │ i64  │
╞════════════════╪═══════════╪════════╪══════════╪═══════╪══════╡
│ Table Saw      │ DWE7485   │ DeWalt │ false    │ 516   │ 5800 │
│ Plunge Cut Saw │ DSP600ZJ  │ Makita │ true     │ 459   │ 6300 │
│ Miter Saw      │ GCM 8 SJL │ Bosch  │ false    │ 391   │ 5500 │
└────────────────┴───────────┴────────┴──────────┴───────┴──────┘
```

#### 无保证

请注意，结果值 *没有* 排序，可能处于任何特定顺序。如果你想对它们排序，必须在之后调用 `df.sort()`。

##### 抽样

`df.sample()` 方法根据随机性过滤行。例如，只保留 20% 的行：

```
tools.sample(fraction=0.2)
```

```
shape: (2, 6)
┌───────────────┬──────────────┬────────┬──────────┬───────┬───────┐
│ tool          │ product      │ brand  │ cordless │ price │ rpm   │
│ ---           │ ---          │ ---    │ ---      │ ---   │ ---   │
│ str           │ str          │ str    │ bool     │ i64   │ i64   │
╞═══════════════╪══════════════╪════════╪══════════╪═══════╪═══════╡
│ Rotary Hammer │ HR2230       │ Makita │ false    │ 199   │ 1050  │
│ Router        │ POF 1400 ACE │ Bosch  │ false    │ 185   │ 28000 │
└───────────────┴──────────────┴────────┴──────────┴───────┴───────┘
```

请注意，`df.sample()` 仅适用于 DataFrame，因为它需要在抽样前知道数据总量。

##### 半连接

另一种过滤方式是与另一个 DataFrame 进行半连接。例如，假设你有一个包含各种锯子的 DataFrame `saws`。你可以用它来只保留 `tools` DataFrame 中的锯子：

```
saws = pl.DataFrame(
    {
        "tool": [
            "Table Saw",
            "Plunge Cut Saw",
            "Miter Saw",
            "Jigsaw",
            "Bandsaw",
            "Chainsaw",
            "Seesaw",
        ]
    }
)
tools.join(saws, how="semi", on="tool")
```

```
shape: (4, 6)
┌────────────────┬─────────────┬────────┬──────────┬───────┬──────┐
│ tool           │ product     │ brand  │ cordless │ price │ rpm  │
│ ---            │ ---         │ ---    │ ---      │ ---   │ ---  │
│ str            │ str         │ str    │ bool     │ i64   │ i64  │
╞════════════════╪═════════════╪════════╪══════════╪═══════╪══════╡
│ Miter Saw      │ GCM 8 SJL   │ Bosch  │ false    │ 391   │ 5500 │
│ Plunge Cut Saw │ DSP600ZJ    │ Makita │ true     │ 459   │ 6300 │
│ Jigsaw         │ PST 900 PEL │ Bosch  │ false    │ 79    │ 3100 │
│ Table Saw      │ DWE7485     │ DeWalt │ false    │ 516   │ 5800 │
└────────────────┴─────────────┴────────┴──────────┴───────┴──────┘
```



你将在第 14 章中更深入地了解连接操作。

#### 本章要点

本章我们探讨了行的筛选与排序，以及一些相关操作。关键要点如下：

*   基于表达式的筛选提供了最大的灵活性。

*   使用筛选时，表达式必须计算为布尔型 Series。

*   基于约束条件的筛选存在许多限制。

*   由逗号分隔的表达式、列名和约束条件，在底层通过 AND 运算符（`&`）组合。

*   基于单列的排序通常已足够，但也支持多列排序。

*   使用`descending=True`可以反转默认的排序顺序。

*   要对嵌套数据类型排序，首先需要从中创建或提取一个可排序的值。

*   还有许多相关的行操作，包括切片和采样。

在下一章中，我们将探讨如何处理特殊数据类型，如字符串、分类数据和时间数据。

^(1) 本章介绍的方法同样适用于 LazyFrame。

^(2) 在底层，Polars 会将这些约束条件转换为类似`pl.col(<column name>).eq(<value>)`的表达式。

### 第 12 章 处理文本、时间和嵌套数据类型

在第 4 章中，我们介绍了 Polars 提供的基本数据类型以及它们如何用于在 Series 中存储数据。某些数据类型值得特别关注，因为它们要么具有特殊方法，要么针对特定用例进行了优化。

这些数据类型可以分为文本、时间和嵌套数据类型。三种文本数据类型是 String、Categorical 和 Enum。四种时间数据类型是 Date、Datetime、Time 和 Duration。三种嵌套数据类型是 List、Array 和 Struct。

除了 Enum 之外，所有这些数据类型都有自己的*命名空间*。命名空间将多个方法分组到一个访问器下。例如，`Expr.str`命名空间包含所有 String 的方法，而`Expr.dt`命名空间包含所有时间数据类型的方法。

在本章中，你将学习如何：

*   创建具有文本、时间和嵌套数据类型 Series

*   使用 String 数据类型处理文本

*   使用 Categorical 和 Enum 高效处理文本数据

*   使用 Date 和 Datetime 处理时间数据

*   使用 List、Array 和 Struct 存储序列和嵌套数据

#### String

String 是一种用于表示文本的数据类型，由字符、数字或符号的序列组成。这带来了一系列可以在 String 上执行的独特操作，例如搜索模式、分割成部分以及转换为其他数据类型。因此，String 数据类型在 Polars 中有自己的命名空间，称为`Expr.str`。

有关 String 数据类型在内存中如何存储的更深入信息，请参阅第 18 章。

##### String 方法

String 的方法可以分为三类：转换、描述和操作。

###### 用于转换的 String 方法

表 12-1 中列出的方法允许你在 String 与不同数据类型或格式之间进行转换。

表 12-1. String 数据类型的转换方法

| 方法 | 描述 |
| --- | --- |
| `Expr.str.decode(…)` | 使用提供的编码解码值。 |
| `Expr.str.encode(…)` | 使用提供的编码对值进行编码。 |
| `Expr.str.json_decode(…)` | 将 String 值解析为 JSON。 |
| `Expr.str.json_path_match(…)` | 使用提供的 JSONPath 表达式提取 JSON String 的第一个匹配项。 |
| `Expr.str.strptime(…)` | 将 String 列转换为 Date、Datetime 或 Time 列。 |
| `Expr.str.to_date(…)` | 将 String 列转换为 Date 列。 |
| `Expr.str.to_datetime(…)` | 将 String 列转换为 Datetime 列。 |
| `Expr.str.to_decimal(…)` | 将 String 列转换为 Decimal 列。 |
| `Expr.str.to_integer(…)` | 将 String 列转换为具有基数^(a)的 Int64 列。 |
| `Expr.str.to_time(…)` | 将 String 列转换为 Time 列。 |

^(a) *基数*指的是一个数字系统的基数，它指定了该系统使用多少个数字。在将 String 转换为整数的上下文中，基数决定了如何解释 String 中的符号。不知道基数，转换可能会产生歧义。例如，“101”根据它是十进制（101）、二进制（5）还是十六进制（272）可以表示不同的值。默认基数是十进制（10）。

###### 用于描述和查询的 String 方法

表 12-2 中列出的方法可以返回 String 的属性或允许你查询特定模式。

表 12-2. String 数据类型的描述方法

| 方法 | 描述 |
| --- | --- |
| `Expr.str.contains(…)` | 检查 String 是否包含与模式匹配的子字符串。 |
| `Expr.str.contains_any(…)` | 使用 Aho-Corasick^(a)算法查找匹配项。 |
| `Expr.str.count_matches(…)` | 计算所有连续的、不重叠的正则表达式匹配。 |
| `Expr.str.ends_with(…)` | 检查 String 值是否以某个子字符串结尾。 |
| `Expr.str.find(…)` | 返回第一个与模式匹配的子字符串的索引位置。 |
| `Expr.str.len_bytes()` | 返回每个 String 的长度（以字节为单位）。 |
| `Expr.str.len_chars()` | 返回每个 String 的长度（以字符数为单位）。 |
| `Expr.str.starts_with(…)` | 检查 String 值是否以某个子字符串开头。 |

^(a) Aho-Corasick 算法通过将单词组织成一棵树（Trie）并使用“失败链接”在单词部分不匹配时跳过，从而在文本中快速查找多个单词。这使得它能够在一次遍历文本的过程中检查所有单词。

###### 用于操作的 String 方法

表 12-3 中列出的方法允许你操作 Series 中的 String 值。

表 12-3. String 数据类型的操作方法

| 方法 | 描述 |
| --- | --- |
| `Expr.str.concat(…)` | 将列中的 String 值垂直连接成单个 String 值。 |
| `Expr.str.escape_regex()` | 返回所有正则表达式元字符都被转义的 String 值。 |
| `Expr.str.explode()` | 返回一个列，其中每个 String 字符占单独一行。 |
| `Expr.str.extract(…)` | 从提供的模式中提取目标捕获组。 |
| `Expr.str.extract_all(…)` | 提取给定正则表达式模式的所有匹配项。 |
| `Expr.str.extract_groups(…)` | 提取给定正则表达式模式的所有捕获组。 |
| `Expr.str.extract_many(…)` | 使用 Aho-Corasick 算法提取多个匹配项。 |
| `Expr.str.head(…)` | 返回 String Series 中每个 String 的前 n 个字符。 |
| `Expr.str.join(…)` | 将列中的 String 值垂直连接成单个 String 值。 |
| `Expr.str.pad_end(…)` | 在 String 末尾填充，直到达到给定长度。 |
| `Expr.str.pad_start(…)` | 在 String 开头填充，直到达到给定长度。 |
| `Expr.str.replace(…)` | 将第一个匹配的正则表达式/字面子字符串替换为新的 String 值。 |
| `Expr.str.replace_all(…)` | 将所有匹配的正则表达式/字面子字符串替换为新的 String 值。 |
| `Expr.str.replace_many(…)` | 使用 Aho-Corasick 算法替换多个匹配项。 |
| `Expr.str.reverse()` | 返回顺序反转的 String 值。 |
| `Expr.str.slice(…)` | 从每个 String 值中提取一个子字符串。 |
| `Expr.str.split(…)` | 按子字符串分割 String。 |
| `Expr.str.split_exact(…)` | 使用 n 次分割按子字符串分割 String。 |




| `Expr.str.splitn(…)` | 按子字符串分割字符串，限制返回最多 n 个项目。 |
| `Expr.str.strip_chars(…)` | 移除开头和结尾的字符。 |
| `Expr.str.strip_chars_end(…)` | 移除结尾的字符。 |
| `Expr.str.strip_chars_start(…)` | 移除开头的字符。 |
| `Expr.str.strip_prefix(…)` | 移除前缀。 |
| `Expr.str.strip_suffix(…)` | 移除后缀。 |
| `Expr.str.tail(…)` | 返回字符串系列中每个字符串的最后 n 个字符。 |
| `Expr.str.to_lowercase()` | 将字符串修改为其小写等效形式。 |
| `Expr.str.to_titlecase()` | 将字符串修改为其首字母大写等效形式。 |
| `Expr.str.to_uppercase()` | 将字符串修改为其大写等效形式。 |
| `Expr.str.zfill(…)` | 在字符串开头填充零，直到达到给定长度。 |

##### 字符串示例

让我们深入看一些示例。首先，你将创建一个包含一些示例数据的 DataFrame：

```python
corpus = pl.DataFrame(
    {
        "raw_text": [
            "  Data Science is amazing ",
            "Data_analysis > Data entry",
            " Python&Polars; Fast",
        ]
    }
)

corpus
```

```
shape: (3, 1)
┌────────────────────────────┐
│ raw_text                   │
│ ---                        │
│ str                        │
╞════════════════════════════╡
│   Data Science is amazing  │
│ Data_analysis > Data entry │
│  Python&Polars; Fast       │
└────────────────────────────┘
```

这个示例 DataFrame 展示了 Polars 中一些可用的字符串方法。让我们从清理字符串开始：

```python
corpus = corpus.with_columns(
    processed_text=pl.col("raw_text")  
    .str.strip_chars()  
    .str.to_lowercase()  
    .str.replace_all("_", " ")  
)
corpus
```

![1](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO52-1)

创建一个包含处理后文本的新列，并为其命名。

![2](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO52-2)

`Expr.str.strip_chars()` 方法移除字符串开头和结尾的字符。由于你没有提供要移除的任何字符，它默认移除空白字符。

![3](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO52-3)

将所有内容转换为小写可以使处理更容易，因为大小写匹配的问题就不存在了。

![4](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO52-4)

在处理文件名或 URL 时，你可能希望将所有下划线替换为空格。

```
shape: (3, 2)
┌────────────────────────────┬────────────────────────────┐
│ raw_text                   │ processed_text             │
│ ---                        │ ---                        │
│ str                        │ str                        │
╞════════════════════════════╪════════════════════════════╡
│   Data Science is amazing  │ data science is amazing    │
│ Data_analysis > Data entry │ data analysis > data entry │
│  Python&Polars; Fast       │ python&polars; fast        │
└────────────────────────────┴────────────────────────────┘
```

现在你有了干净的数据可以处理，让我们开始操作和选择它。常见的操作是切片和分割字符串：

```python
corpus.with_columns(
    first_5_chars=pl.col("processed_text").str.slice(0, 5),  
    first_word=pl.col("processed_text")
    .str.split(" ")  
    .list.get(0),  
    second_word=pl.col("processed_text").str.split(" ").list.get(1),  
)
```

![1](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO53-1)

从 `processed_text` 列的字符串值中，你切片前 5 个字符并将其保存在 `first_5_chars` 列中。

![2](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO53-2)

你按空格分割 `processed_text` 列中的字符串值。这会创建一个字符串列表，其长度为字符串中空格数量 + 1。我们将在本章后面介绍列表。

![3](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO53-3)

你从该字符串列表中获取第一个元素，它将是第一个单词。

![4](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO53-4)

你从该字符串列表中获取第二个元素。

```
shape: (3, 5)
┌────────────────┬───────────────┬───────────────┬───────────────┬─────────────┐
│ raw_text       │ processed_tex │ first_5_chars │ first_word    │ second_word │
│ ---            │ t             │ ---           │ ---           │ ---         │
│ str            │ ---           │ str           │ str           │ str         │
│                │ str           │               │               │             │
╞════════════════╪═══════════════╪═══════════════╪═══════════════╪═════════════╡
│ Data Science   │ data science  │ data          │ data          │ science     │
│ is am…         │ is amaz…      │               │               │             │
│ Data_analysis  │ data analysis │ data          │ data          │ analysis    │
│ > Data…        │ > data…       │               │               │             │
│ Python&Polars; │ python&polars │ pytho         │ python&polars │ fast        │
│ Fast           │ ; fast        │               │ ;             │             │
└────────────────┴───────────────┴───────────────┴───────────────┴─────────────┘
```

你也可以查询字符串以获取一些信息，如下所示：

```python
corpus.with_columns(
    len_chars=pl.col("processed_text").str.len_chars(),  
    len_bytes=pl.col("processed_text").str.len_bytes(),  
    count_a=pl.col("processed_text").str.count_matches("a"),  
)
```

![1](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO54-1)

计算字符串中的字符数。

![2](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO54-2)

计算字符串在内存中占用的字节数。

![3](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO54-3)

统计字母 "a" 在字符串中出现的次数。

```
shape: (3, 5)
┌──────────────────────┬─────────────────────┬───────────┬───────────┬─────────┐
│ raw_text             │ processed_text      │ len_chars │ len_bytes │ count_a │
│ ---                  │ ---                 │ ---       │ ---       │ ---     │
│ str                  │ str                 │ u32       │ u32       │ u32     │
╞══════════════════════╪═════════════════════╪═══════════╪═══════════╪═════════╡
│ Data Science is      │ data science is     │ 23        │ 23        │ 4       │
│ amazing              │ amazing             │           │           │         │
│ Data_analysis > Data │ data analysis >     │ 26        │ 26        │ 6       │
│ entry                │ data entry          │           │           │         │
│  Python&Polars; Fast │ python&polars; fast │ 19        │ 19        │ 2       │
└──────────────────────┴─────────────────────┴───────────┴───────────┴─────────┘
```

##### 字符串的长度与性能

Polars 将字符串编码为 UTF-8，这是一种变长编码。这意味着它使用不同数量的字节来表示不同的字符。UTF-8 可以使用 1 到 4 个字节来编码单个字符，具体取决于字符的 Unicode 值。

在上面的示例中，两种方法返回的数字是相同的，因为你只使用了 ASCII 范围内的字符，这包括常见的英文字母、数字和基本符号。当使用非 ASCII 字符（如亚洲字符或表情符号）时，字节长度与字符长度可能不同。在这种情况下，你可能需要使用 `Expr.str.len_chars()` 而不是 `Expr.str.len_bytes()`。




请记住，`Expr.str.len_bytes()` 方法的性能远高于 `Expr.str.len_chars()` 方法。执行 `Expr.str.len_bytes()` 的时间是恒定的，与字符串的大小无关。另一方面，执行 `Expr.str.len_chars()` 的时间与字符串的大小成线性比例。因此，字符串越长，该方法所需的时间就越长。

下面的示例代码使用正则表达式查找字符串中的所有标签：

```
posts = pl.DataFrame(
    {"post": ["Loving #python and #polars!", "A boomer post without a hashtag"]}
)

hashtag_regex = r"#(\w+)"  

posts.with_columns(
    hashtags=pl.col("post").str.extract_all(hashtag_regex)  
)
```

![1](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO55-1)

你定义了一个匹配标签后跟一个单词的正则表达式模式。这里的 `\w` 匹配任何单词字符。*单词字符*是包含在 `a-z`、`A-Z` 或 `0-9` 范围内的字符，或者是下划线（`_`）。加号（`+`）表示前面的字符可以出现一次或多次，从而捕获整个单词而不仅仅是第一个字符。

![2](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO55-2)

你从 `post` 列中提取所有匹配的正则表达式模式，并将它们保存在 `hashtags` 列中。

```
shape: (2, 2)
┌─────────────────────────────────┬────────────────────────┐
│ post                            │ hashtags               │
│ ---                             │ ---                    │
│ str                             │ list[str]              │
╞═════════════════════════════════╪════════════════════════╡
│ Loving #python and #polars!     │ ["#python", "#polars"] │
│ A boomer post without a hashtag │ []                     │
└─────────────────────────────────┴────────────────────────┘
```

#### 分类类型

分类数据类型可以高效地编码字符串值的序列。使用字符串数据类型时，即使值相同，所有值也会在物理内存中单独存储。

分类数据类型使用*字符串缓存*。字符串缓存是一个后台字典，它存储唯一的字符串值以及该序列中所有唯一字符串的伴随整数（确切地说是 `UInt32` 数据类型）表示。它不是为序列中的所有值存储字符串，而是使用更小的整数表示以实现高效存储。这个整数被称为*物理表示*，而字符串被称为*词法表示*。

如果一个序列包含许多重复的字符串值，这允许更高效的存储和更快的操作（因为字符串比较代价高昂）。分类类型存储在两部分：一个字典和索引。

让我们探索分类数据类型及其方法。首先，你将创建一个包含分类列的 DataFrame。此外，你还将创建一个包含其物理表示的列：

```
cats = pl.DataFrame(
    {"name": ["Persian cat", "Siamese Cat", "Lynx", "Lynx"]},
    schema={"name": pl.Categorical},
)

cats.with_columns(name_physical=pl.col("name").to_physical())
```

```
shape: (4, 2)
┌─────────────┬───────────────┐
│ name        │ name_physical │
│ ---         │ ---           │
│ cat         │ u32           │
╞═════════════╪═══════════════╡
│ Persian cat │ 0             │
│ Siamese Cat │ 1             │
│ Lynx        │ 2             │
│ Lynx        │ 2             │
└─────────────┴───────────────┘
```

##### 分类方法

分类数据类型只有一个方法（参见 表 12-4）：

表 12-4\. 分类数据类型的方法

| 方法 | 描述 |
| --- | --- |
| `Expr.cat.get_categories()` | 获取存储在此数据类型中的类别。 |

##### 分类示例

列中字符串的顺序决定了分类和字典的外观。即使另一个 DataFrame 的列包含相同的唯一字符串，如果顺序不同，分类也会不同。这是因为字典的顺序，从而其物理表示（整数）也不同：

```
more_cats = pl.DataFrame(
    {"name": ["Maine Coon Cat", "Lynx", "Lynx", "Siamese Cat"]},
    schema={"name": pl.Categorical},
)

more_cats.with_columns(name_physical=pl.col("name").to_physical())
```

```
shape: (4, 2)
┌────────────────┬───────────────┐
│ name           │ name_physical │
│ ---            │ ---           │
│ cat            │ u32           │
╞════════════════╪═══════════════╡
│ Maine Coon Cat │ 0             │
│ Lynx           │ 1             │
│ Lynx           │ 1             │
│ Siamese Cat    │ 2             │
└────────────────┴───────────────┘
```

因此，尝试组合两个不同的分类类型将导致 `CategoricalRemappingWarning`：

```
cats.join(more_cats, on="name")
```

```
CategoricalRemappingWarning: Local categoricals have different encodings, expens
ive re-encoding is done to perform this merge operation. Consider using a String
Cache or an Enum type if the categories are known in advance
shape: (5, 1)
┌─────────────┐
│ name        │
│ ---         │
│ cat         │
╞═════════════╡
│ Lynx        │
│ Lynx        │
│ Lynx        │
│ Lynx        │
│ Siamese Cat │
└─────────────┘
```

为了以高性能的方式组合两个分类序列，你可以通过在同一个字符串缓存下创建它们来使它们的字符串缓存匹配。你可以使用*全局字符串缓存*来实现这一点。*全局字符串缓存*是一个在所有分类类型之间共享的字符串缓存。这样，所有分类类型都使用同一个字符串缓存，从而防止任何不匹配。全局字符串缓存默认是关闭的，因为对所有分类类型使用同一个字符串缓存会带来性能损失。因为字符串缓存是一个全局对象，在访问时需要加锁，这会导致线程相互等待，从而导致更长的处理时间。

下面的示例展示了如何使用 `StringCache` 上下文管理器在同一个字符串缓存下创建分类类型：

```
with pl.StringCache():
    left = pl.DataFrame(
        {
            "categorical_column": ["value3", "value2", "value1"],
            "other": ["a", "b", "c"],
        },
        schema={"categorical_column": pl.Categorical, "other": pl.String},
    )
    right = pl.DataFrame(
        {
            "categorical_column": ["value2", "value3", "value4"],
            "other": ["d", "e", "f"],
        },
        schema={"categorical_column": pl.Categorical, "other": pl.String},
    )
```

即使在上下文管理器之外，你现在也可以连接包含分类列的两个 DataFrame。

```
left.join(right, on="categorical_column")
```

```
shape: (2, 3)
┌────────────────────┬───────┬─────────────┐
│ categorical_column │ other │ other_right │
│ ---                │ ---   │ ---         │
│ cat                │ str   │ str         │
╞════════════════════╪═══════╪═════════════╡
│ value2             │ b     │ d           │
│ value3             │ a     │ e           │
└────────────────────┴───────┴─────────────┘
```

你也可以使用以下方式启用全局字符串缓存：

```
pl.enable_string_cache()
```

但请注意，这意味着全局字符串缓存将*始终*被使用，与使用上下文管理器相比，这可能是一个次优的解决方案。这样更慢的原因是，全局字符串缓存是一个全局对象，在访问时需要加锁。这意味着当一个线程访问它时，其他线程需要等待，从而导致更长的处理时间。

要检索分类列包含的唯一类别，请使用 `Expr.cat.get_categories()` 方法：

```
right.select(pl.col("categorical_column").cat.get_categories())
```



```
shape: (3, 1)
┌────────────────────┐
│ categorical_column │
│ ---                │
│ str                │
╞════════════════════╡
│ value2             │
│ value3             │
│ value4             │
└────────────────────┘
```

最后一个相关属性是列在排序时的排序方式。有两个选项：

*   物理排序（默认）：使用物理（整数）表示进行排序。

*   字典排序：使用字符串值进行排序。

你可以在创建 Categorical 数据类型时设置这些选项。也可以通过将 Categorical 转换为另一种变体来切换。

首先，准备一个 DataFrame：

```python
sorting_comparison_df = cats.select(cat_lexical=pl.col("name")).with_columns(
    cat_physical=pl.col("cat_lexical").to_physical()
)

sorting_comparison_df
```

```
shape: (4, 2)
┌─────────────┬──────────────┐
│ cat_lexical │ cat_physical │
│ ---         │ ---          │
│ cat         │ u32          │
╞═════════════╪══════════════╡
│ Persian cat │ 0            │
│ Siamese Cat │ 1            │
│ Lynx        │ 2            │
│ Lynx        │ 2            │
└─────────────┴──────────────┘
```

下面，`cat_lexical` 列按物理表示排序，这可以从 `cat_physical` 列中看出：

```python
sorting_comparison_df.with_columns(
    pl.col("cat_lexical").cast(pl.Categorical("physical"))
).sort(by="cat_lexical")
```

```
shape: (4, 2)
┌─────────────┬──────────────┐
│ cat_lexical │ cat_physical │
│ ---         │ ---          │
│ cat         │ u32          │
╞═════════════╪══════════════╡
│ Persian cat │ 0            │
│ Siamese Cat │ 1            │
│ Lynx        │ 2            │
│ Lynx        │ 2            │
└─────────────┴──────────────┘
```

#### 让我们使用字典排序

Categorical 的默认排序方式是“物理排序”。另一个可能的值是“字典排序”。

这里，DataFrame 按字典表示排序，这可以从 `cat_lexical` 列中看出：

```python
sorting_comparison_df.with_columns(
    pl.col("cat_lexical").cast(pl.Categorical("lexical"))
).sort(by="cat_lexical")
```

```
shape: (4, 2)
┌─────────────┬──────────────┐
│ cat_lexical │ cat_physical │
│ ---         │ ---          │
│ cat         │ u32          │
╞═════════════╪══════════════╡
│ Lynx        │ 2            │
│ Lynx        │ 2            │
│ Persian cat │ 0            │
│ Siamese Cat │ 1            │
└─────────────┴──────────────┘
```

#### 枚举

如果你提前知道一个 Series 的类别，可以使用 Enum 数据类型。此数据类型目前在底层使用 Categorical 数据类型，但未来可能会有自己的实现。以下示例演示了如何创建一个名为 `bear_enum_dtype` 的新 Enum 数据类型，以及如何基于该新 Enum 实例化一个 Series：

```python
bear_enum_dtype = pl.Enum(["Polar", "Panda", "Brown"])

bear_enum_series = pl.Series(
    ["Polar", "Panda", "Brown", "Brown", "Polar"], dtype=bear_enum_dtype
)

bear_cat_series = pl.Series(
    ["Polar", "Panda", "Brown", "Brown", "Polar"], dtype=pl.Categorical
)
```

Enum 是 Polars 中的一种新数据类型，在撰写本文时还没有自己的命名空间。

#### 时间类型

时间数据类型是用于处理基于时间的信息的专用格式，例如时间点和时间间隔。这些数据类型允许进行比较、算术运算和其他特定于时间的操作。

表 12-5 列出了 Polars 提供的用于存储时间数据的四种数据类型。

表 12-5. 时间数据类型

| 数据类型 | 描述 | 示例 | 存储 |
| --- | --- | --- | --- |
| Date | 表示不带一天中时间的日历日期。 | 生日 | Int32，表示自 UNIX 纪元（1970-01-01）以来的天数。 |
| Datetime | 表示日历日期以及该日期的一天中的时间。 | 日志中的时间戳 | Int64，自 Unix 纪元以来，可以有不同的单位，如 ns、us、ms。 |
| Duration | 表示时间间隔，即两个时间点之间的差值。它类似于 Python 中的 `timedelta`。 | 两个事件之间经过的时间 | Int64，在减去 Date/Datetime 时创建。 |
| Time | 仅关注一天中的时间。 | 每日任务的调度。 | Int64，表示自午夜以来的纳秒数。 |

##### 时间方法

`Expr.dt` 命名空间有多种方法用于转换、描述和操作时间数据类型。

###### 用于转换的时间方法

以下方法允许你将时间数据与其他数据类型或格式相互转换。

表 12-6. 转换时间数据类型的方法

| 方法 | 描述 |
| --- | --- |
| `Expr.dt.cast_time_unit(…)` | 将底层数据转换为另一个时间单位。 |
| `Expr.dt.strftime(…)` | 使用给定格式将 Date/Time/Datetime 列转换为 String 列。 |
| `Expr.dt.to_string(…)` | 使用给定格式将 Date/Time/Datetime 列转换为 String 列。 |

###### 用于描述和查询的时间方法

以下方法返回时间数据的属性。

表 12-7. 描述时间数据类型的方法

| 方法 | 描述 |
| --- | --- |
| `Expr.dt.base_utc_offset()` | 与 UTC 的基本偏移量。 |
| `Expr.dt.century()` | 从底层表示中提取世纪。 |
| `Expr.dt.date()` | 从日期（时间）中提取日期。 |
| `Expr.dt.datetime()` | 返回 Datetime。 |
| `Expr.dt.day()` | 从底层 Date 表示中提取日。 |
| `Expr.dt.dst_offset()` | 当前生效的额外偏移量（通常由于夏令时）。 |
| `Expr.dt.epoch(…)` | 获取自 Unix 纪元以来经过的时间，以给定的时间单位表示。 |
| `Expr.dt.hour()` | 从底层 Datetime 表示中提取小时。 |
| `Expr.dt.is_leap_year()` | 确定底层日期的年份是否为闰年。 |
| `Expr.dt.iso_year()` | 从底层 Date 表示中提取 ISO 年份。 |
| `Expr.dt.microsecond()` | 从底层 Datetime 表示中提取微秒。 |
| `Expr.dt.millennium()` | 从底层表示中提取千年。 |
| `Expr.dt.millisecond()` | 从底层 Datetime 表示中提取毫秒。 |
| `Expr.dt.minute()` | 从底层 Datetime 表示中提取分钟。 |
| `Expr.dt.month()` | 从底层 Date 表示中提取月份。 |
| `Expr.dt.nanosecond()` | 从底层 Datetime 表示中提取纳秒。 |
| `Expr.dt.ordinal_day()` | 从底层 Date 表示中提取一年中的第几天。 |
| `Expr.dt.quarter()` | 从底层 Date 表示中提取季度。 |
| `Expr.dt.second(…)` | 从底层 Datetime 表示中提取秒。 |
| `Expr.dt.time()` | 提取时间。 |
| `Expr.dt.timestamp(…)` | 返回以给定时间单位表示的时间戳。 |
| `Expr.dt.total_days()` | 从 Duration 数据类型中提取总天数。 |
| `Expr.dt.total_hours()` | 从 Duration 数据类型中提取总小时数。 |
| `Expr.dt.total_microseconds()` | 从 Duration 数据类型中提取总微秒数。 |
| `Expr.dt.total_milliseconds()` | 从 Duration 数据类型中提取总毫秒数。 |
| `Expr.dt.total_minutes()` | 从 Duration 数据类型中提取总分钟数。 |
| `Expr.dt.total_nanoseconds()` | 从 Duration 数据类型中提取总纳秒数。 |
| `Expr.dt.total_seconds()` | 从 Duration 数据类型中提取总秒数。 |
| `Expr.dt.year()` | 从底层 Date 表示中提取年份。 |

###### 用于操作的时间方法

以下方法允许你操作时间数据。

表 12-8. 操作时间数据类型的方法

| 方法 | 描述 |
| --- | --- |
| `Expr.dt.add_business_days(…)` | 偏移 n 个工作日。 |
| `Expr.dt.replace_time_zone(…)` | 替换 Datetime 数据类型表达式的时区。 |
| `Expr.dt.combine(…)` | 从现有的 Date/Datetime 表达式和 Time 创建一个朴素的 Datetime。 |



| `Expr.dt.month_start()` | 回滚到当月的第一天。 |
| `Expr.dt.month_end()` | 前滚到当月的最后一天。 |
| `Expr.dt.offset_by(…)` | 按相对时间偏移量偏移此日期。 |
| `Expr.dt.round(…)` | 将日期/日期时间范围划分为多个区间。 |
| `Expr.dt.truncate(…)` | 将日期/日期时间范围划分为多个区间。 |
| `Expr.dt.week()` | 从底层日期表示中提取周数。 |
| `Expr.dt.weekday()` | 从底层日期表示中提取星期几。 |
| `Expr.dt.with_time_unit(…)` | 设置数据类型为日期时间或持续时间的表达式的时间单位。 |
| `Expr.dt.convert_time_zone(…)` | 将数据类型为日期时间的表达式转换为给定时区。 |

##### 时间序列示例

时间序列分析领域博大精深，我们无法涵盖全部内容。但是，我们可以介绍一些在时间序列分析中更常用的操作，并说明它们在 Polars 中是如何处理的。在接下来的示例中，你将主要处理日期数据，但我们即将展示的方法也应适用于其他时间数据类型。

###### 从 CSV 加载数据

要在 Polars 中开始处理时间数据，首先需要加载一些数据。你可以从 CSV 文件加载时间数据。使用 `pl.read_csv()` 函数，并将 `try_parse_dates` 参数设置为 `True`：

```python
pl.read_csv("data/all_stocks.csv", try_parse_dates=True)
```

```
shape: (18_476, 8)
┌────────┬────────────┬────────────┬───┬────────────┬────────────┬──────────┐
│ symbol │ date       │ open       │ … │ close      │ adj close  │ volume   │
│ ---    │ ---        │ ---        │   │ ---        │ ---        │ ---      │
│ str    │ date       │ f64        │   │ f64        │ f64        │ i64      │
╞════════╪════════════╪════════════╪═══╪════════════╪════════════╪══════════╡
│ ASML   │ 1999-01-04 │ 11.765625  │ … │ 12.140625  │ 7.522523   │ 1801867  │
│ ASML   │ 1999-01-05 │ 11.859375  │ … │ 13.96875   │ 8.655257   │ 8241600  │
│ ASML   │ 1999-01-06 │ 14.25      │ … │ 16.875     │ 10.456018  │ 16400267 │
│ ASML   │ 1999-01-07 │ 14.742188  │ … │ 16.851563  │ 10.441495  │ 17722133 │
│ ASML   │ 1999-01-08 │ 16.078125  │ … │ 15.796875  │ 9.787995   │ 10696000 │
│ …      │ …          │ …          │ … │ …          │ …          │ …        │
│ TSM    │ 2023-06-26 │ 102.019997 │ … │ 100.110001 │ 99.125954  │ 8560000  │
│ TSM    │ 2023-06-27 │ 101.150002 │ … │ 102.080002 │ 101.076591 │ 9732000  │
│ TSM    │ 2023-06-28 │ 100.5      │ … │ 100.919998 │ 99.927986  │ 8160900  │
│ TSM    │ 2023-06-29 │ 101.339996 │ … │ 100.639999 │ 99.650742  │ 7383900  │
│ TSM    │ 2023-06-30 │ 101.400002 │ … │ 100.919998 │ 99.927986  │ 11701700 │
└────────┴────────────┴────────────┴───┴────────────┴────────────┴──────────┘
```

在这里，你可以通过列标题中的数据类型看到 `date` 列已被正确格式读取。

###### 与字符串相互转换

或者，要从字符串解析日期，你可以这样做：

```python
dates = pl.DataFrame({"date_str": ["2023-12-31", "2024-02-29"]}).with_columns(
    date=pl.col("date_str").str.to_date("%Y-%m-%d")
)

dates
```

```
shape: (2, 2)
┌────────────┬────────────┐
│ date_str   │ date       │
│ ---        │ ---        │
│ str        │ date       │
╞════════════╪════════════╡
│ 2023-12-31 │ 2023-12-31 │
│ 2024-02-29 │ 2024-02-29 │
└────────────┴────────────┘
```

如果你想将日期以特定格式写入字符串，你可以这样做：

```python
dates.with_columns(formatted_date=pl.col("date").dt.to_string("%d-%m-%Y"))
```

```
shape: (2, 3)
┌────────────┬────────────┬────────────────┐
│ date_str   │ date       │ formatted_date │
│ ---        │ ---        │ ---            │
│ str        │ date       │ str            │
╞════════════╪════════════╪════════════════╡
│ 2023-12-31 │ 2023-12-31 │ 31-12-2023     │
│ 2024-02-29 │ 2024-02-29 │ 29-02-2024     │
└────────────┴────────────┴────────────────┘
```

在这里，你提供给 `Expr.dt.to_string()` 方法的格式是 `%d-%m-%Y`，这意味着日、月、年之间用连字符分隔。格式化选项在 [chrono strftime 文档](https://docs.rs/chrono/latest/chrono/format/strftime/index.xhtml) 中定义，Polars 使用的就是这个库。

###### 生成日期范围

除了从其他来源加载数据，也可以在 Polars 中直接生成日期范围和日期时间范围：

```python
from datetime import date

pl.DataFrame(
    {
        "monday": pl.date_range(
            start=date(2024, 10, 28),  
            end=date(2024, 12, 1),
            interval="1w",  
            eager=True,  
        ),
    }
)
```

![1](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO56-1)

对于 `start` 和 `end` 参数，你可以使用 Python 标准库中的 `datetime.date` 类型。

![2](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO56-2)

`interval` 参数可以设置为一个表示间隔的字符串：例如，“1w”表示一周，“1d”表示一天，“1h”表示一小时，依此类推。

![3](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO56-3)

将 `eager` 参数设置为 `True` 以将范围作为 Series 对象返回，或设置为 `False` 以返回一个表达式。由于你在这里使用的是 DataFrame 构造函数，因此不能使用表达式，因为这会导致 `TypeError: passing Expr objects to the DataFrame constructor is not supported`。

```
shape: (5, 1)
┌────────────┐
│ monday     │
│ ---        │
│ date       │
╞════════════╡
│ 2024-10-28 │
│ 2024-11-04 │
│ 2024-11-11 │
│ 2024-11-18 │
│ 2024-11-25 │
└────────────┘
```

###### 时区

处理时间数据最令人头疼的事情之一就是时区。尤其是夏令时，可能非常麻烦。因此，在时间序列分析中经常使用协调世界时（UTC），因为它是一个通用的固定时区。从那里，你可以转换到任何你想要的时区。

在下一个示例中，你有一个 UTC 时区的数据集，你想将其转换为阿姆斯特丹的时区：中欧夏令时（CEST）。

```python
pl.DataFrame(  
    {
        "utc_mixed_offset": [
            "2021-03-27T00:00:00+0100",
            "2021-03-28T00:00:00+0100",
            "2021-03-29T00:00:00+0200",
            "2021-03-30T00:00:00+0200",
        ]
    }
).with_columns(
    parsed=pl.col("utc_mixed_offset").str.to_datetime(
        "%Y-%m-%dT%H:%M:%S%z"
    )  
).with_columns(
    converted=pl.col("parsed").dt.convert_time_zone("Europe/Amsterdam")  
)
```

![1](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO57-1)

你创建了一个 DataFrame，其中包含一个从字符串解析的、具有混合偏移量的日期列。

![2](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO57-2)

你使用 `Expr.str.to_datetime()` 方法将字符串解析为日期时间。格式字符串中的 `%z` 用于解析时区偏移量。

![3](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO57-3)

你使用 `Expr.dt.convert_time_zone()` 方法将解析后的日期时间转换为阿姆斯特丹时区。



```
shape: (4, 3)
┌──────────────────────────┬─────────────────────────┬──────────────────────────┐
│ utc_mixed_offset         │ parsed                  │ converted                │
│ ---                      │ ---                     │ ---                      │
│ str                      │ datetime[μs, UTC]       │ datetime[μs,             │
│                          │                         │ Europe/Amsterdam]        │
╞══════════════════════════╪═════════════════════════╪══════════════════════════╡
│ 2021-03-27T00:00:00+0100 │ 2021-03-26 23:00:00 UTC │ 2021-03-27 00:00:00 CET  │
│ 2021-03-28T00:00:00+0100 │ 2021-03-27 23:00:00 UTC │ 2021-03-28 00:00:00 CET  │
│ 2021-03-29T00:00:00+0200 │ 2021-03-28 22:00:00 UTC │ 2021-03-29 00:00:00 CEST │
│ 2021-03-30T00:00:00+0200 │ 2021-03-29 22:00:00 UTC │ 2021-03-30 00:00:00 CEST │
└──────────────────────────┴─────────────────────────┴──────────────────────────┘
```

在生成的 DataFrame 中，你可以看到日期已被转换为阿姆斯特丹时区。偏移量是根据中欧时间（CET）和中欧夏令时间（CEST）进行解析的。

在第 13 章中，我们将向你展示如何使用窗口函数、动态分组操作等来汇总和聚合时间数据！

#### 列表

有三种方法可以将数据点集合存储在单个列中：使用数组、列表或结构体。

列表数据类型可以包含长度不同但值的数据类型相同的列表。

#### 两个列表的故事

Polars 列表仅存储*相同*数据类型的值，这与 Python 内置的列表类型不同，后者可以包含*不同*数据类型的值。

在 Polars 中，可以通过使用 Object 类型来存储 Python 列表以实现相同的效果，但不建议这样做，因为内容将是序列化 Python 数据的二进制对象。使用 Object 时，没有特殊的列表操作，无法应用通常可应用于 Polars 数据类型的优化，并且在其上执行的所有操作都必须在 Python 中完成，这比在 Rust 中运行要慢。

列表数据类型在内存中实现为 Arrow 的*可变大小列表布局*。我们在第 18 章中提供了更多关于 Arrow 内存布局的信息。与字符串数据类型类似，它有一个连续的数据缓冲区和一个偏移缓冲区，指向数据缓冲区中值的内存位置。

##### 列表方法

表 12-9. 列表数据类型的方法

| 方法 | 描述 |
| --- | --- |
| `Expr.list.all()` | 评估列表中的所有布尔值是否为真。 |
| `Expr.list.any()` | 评估列表中的任何布尔值是否为真。 |
| `Expr.list.arg_max()` | 检索每个子列表中最大值的索引。 |
| `Expr.list.arg_min()` | 检索每个子列表中最小值的索引。 |
| `Expr.list.concat(…)` | 在线性时间内连接 Series dtype List 中的数组。 |
| `Expr.list.contains(…)` | 检查子列表是否包含给定项。 |
| `Expr.list.count_matches(…)` | 计算元素产生的值出现的次数。 |
| `Expr.list.diff(…)` | 计算每个子列表中移位项之间的第一个离散差分。 |
| `Expr.list.drop_nulls()` | 删除列表中的所有空值。 |
| `Expr.list.eval(…)` | 对列表元素运行任何 polars 表达式。 |
| `Expr.list.explode()` | 返回一个列，其中每个列表元素占单独一行。 |
| `Expr.list.first()` | 获取子列表的第一个值。 |
| `Expr.list.gather(…)` | 通过多个索引获取子列表。 |
| `Expr.list.gather_every(…)` | 从偏移量开始，获取子列表中每第 n 个值。 |
| `Expr.list.get(…)` | 通过索引获取子列表中的值。 |
| `Expr.list.head(…)` | 切片每个子列表的前 n 个值。 |
| `Expr.list.join(…)` | 连接子列表中的所有字符串项，并在它们之间放置分隔符。 |
| `Expr.list.last()` | 获取子列表的最后一个值。 |
| `Expr.list.len()` | 返回每个列表中的元素数量。 |
| `Expr.list.max()` | 计算数组中列表的最大值。 |
| `Expr.list.mean()` | 计算数组中列表的平均值。 |
| `Expr.list.median()` | 计算数组中列表的中位数。 |
| `Expr.list.min()` | 计算数组中列表的最小值。 |
| `Expr.list.n_unique()` | 计算每个子列表中唯一值的数量。 |
| `Expr.list.reverse()` | 反转列表中的数组。 |
| `Expr.list.sample(…)` | 从此列表中采样。 |
| `Expr.list.set_difference(…)` | 计算此列表中的元素与其他元素之间的集合差集。 |
| `Expr.list.set_intersection(…)` | 计算此列表中的元素与其他元素之间的集合交集。 |
| `Expr.list.set_symmetric_difference(…)` | 计算此列表中的元素与其他元素之间的集合对称差集。 |
| `Expr.list.set_union(…)` | 计算此列表中的元素与其他元素之间的集合并集。 |
| `Expr.list.shift(…)` | 按给定索引数移位列表值。 |
| `Expr.list.slice(…)` | 切片每个子列表。 |
| `Expr.list.sort(…)` | 对此列中的列表进行排序。 |
| `Expr.list.std(…)` | 计算数组中列表的标准差值。 |
| `Expr.list.sum()` | 对数组中的所有列表求和。 |
| `Expr.list.tail(…)` | 切片每个子列表的最后 n 个值。 |
| `Expr.list.to_array(…)` | 将列表列转换为具有相同内部数据类型的数组列。 |
| `Expr.list.to_struct(…)` | 将数据类型为 List 的 Series 转换为数据类型为 Struct 的 Series。 |
| `Expr.list.unique(…)` | 获取列表中的唯一/不重复值。 |
| `Expr.list.var(…)` | 计算数组中列表的方差值。 |

##### 列表示例

让我们向你展示一些可以与列表数据类型一起使用的方法。

你可以使用 `Expr.list.all()` 和 `Expr.list.any()` 方法来评估列表中的所有或任何布尔值是否为真：

```python
bools = pl.DataFrame({"values": [[True, True], [False, False, True], [False]]})

bools.with_columns(
    all_true=pl.col("values").list.all(),
    any_true=pl.col("values").list.any(),
)
```

```
shape: (3, 3)
┌──────────────────────┬──────────┬──────────┐
│ values               │ all_true │ any_true │
│ ---                  │ ---      │ ---      │
│ list[bool]           │ bool     │ bool     │
╞══════════════════════╪══════════╪══════════╡
│ [true, true]         │ true     │ true     │
│ [false, false, true] │ false    │ true     │
│ [false]              │ false    │ false    │
└──────────────────────┴──────────┴──────────┘
```

一个与 `Expr.list.any()` 和 `Expr.list.all()` 结合使用非常强大的方法是 `Expr.list.eval()` 方法。此方法允许你对列表元素运行任何 Polars 表达式。在下面的示例中，你将使用 `Expr.list.eval()` 方法来检查列表元素中的年龄是否大于 40：

```python
groups = pl.DataFrame({"ages": [[18, 21], [30, 40, 50], [42, 69]]})

groups.with_columns(
    over_forty=pl.col("ages").list.eval(
        pl.element() > 40,  
        parallel=True,  
    )
).with_columns(  
    all_over_forty=pl.col("over_forty").list.all()  
)
```

![1](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO58-1)

`pl.element()` 函数用于访问列表的元素。

![2](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO58-2)

因为 `parallel` 参数设置为 `True`，所以 `eval()` 方法将并行运行表达式。默认情况下这是关闭的，但如果你运行的表达式允许并行，它可以显著加快你的计算速度。

![3](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO58-3)



为确保在 `df.with_columns()` 内进行并行处理，对新创建列的任何进一步修改都需要单独调用后续的 `df.with_columns()`。

![4](img/#ch12.xhtml_co_python_polars__the_definitive_guide_CO58-4)

`Expr.list.all()` 方法用于评估列表中的所有布尔值是否均为真。

```
shape: (3, 3)
┌──────────────┬──────────────────────┬────────────────┐
│ ages         │ over_forty           │ all_over_forty │
│ ---          │ ---                  │ ---            │
│ list[i64]    │ list[bool]           │ bool           │
╞══════════════╪══════════════════════╪════════════════╡
│ [18, 21]     │ [false, false]       │ false          │
│ [30, 40, 50] │ [false, false, true] │ false          │
│ [42, 69]     │ [true, true]         │ true           │
└──────────────┴──────────────────────┴────────────────┘
```

你可以使用 `df.explode()` 方法将列表解包为独立的行：

```
groups.explode("ages")
```

```
shape: (7, 1)
┌──────┐
│ ages │
│ ---  │
│ i64  │
╞══════╡
│ 18   │
│ 21   │
│ 30   │
│ 40   │
│ 50   │
│ 42   │
│ 69   │
└──────┘
```

或者，你可以使用 `Expr.list.explode()`，或其别名 `Expr.flatten()`，这可以通过表达式来应用：

```
groups.select(ages=pl.col("ages").list.explode())
```

```
shape: (7, 1)
┌──────┐
│ ages │
│ ---  │
│ i64  │
╞══════╡
│ 18   │
│ 21   │
│ 30   │
│ 40   │
│ 50   │
│ 42   │
│ 69   │
└──────┘
```

我们将在第 15 章进一步讨论 `df.explode()`。

#### Array

Array 数据类型可以容纳具有相同数据类型值的固定长度序列。它类似于 Numpy 的 `ndarray` 数据类型。

#### Array 比 List 性能更优

Array 数据类型在内存中由 Arrow 的 *Fixed Size List Layout* 实现。对于这种数据类型，数据缓冲区也是连续的，就像 List 一样，但不需要偏移缓冲区，因为长度是恒定的。这使得 Array 数据类型在内存使用上更高效，性能也更好，因为加载相关数据所需的查找次数更少。

##### Array 方法

Array 数据类型有多种用于转换、描述和操作数据的方法。

表 12-10\. Array 数据类型的方法

| 方法 | 描述 |
| --- | --- |
| `Expr.arr.all()` | 评估每个子数组中的所有布尔值是否均为真。 |
| `Expr.arr.any()` | 评估每个子数组中是否有任何布尔值为真。 |
| `Expr.arr.arg_max()` | 检索每个子数组中最大值的索引。 |
| `Expr.arr.arg_min()` | 检索每个子数组中最小值的索引。 |
| `Expr.arr.contains(…)` | 检查子数组是否包含给定项。 |
| `Expr.arr.count_matches(…)` | 计算元素产生的值出现的次数。 |
| `Expr.arr.explode()` | 返回一个列，其中每个数组元素占一行。 |
| `Expr.arr.first()` | 获取子数组的第一个值。 |
| `Expr.arr.get(…)` | 通过索引获取子数组中的值。 |
| `Expr.arr.join(…)` | 连接子数组中的所有字符串项，并在它们之间放置分隔符。 |
| `Expr.arr.last()` | 获取子数组的最后一个值。 |
| `Expr.arr.max()` | 计算子数组的最大值。 |
| `Expr.arr.median()` | 计算子数组值的中位数。 |
| `Expr.arr.min()` | 计算子数组的最小值。 |
| `Expr.arr.n_unique()` | 计算每个子数组中唯一值的数量。 |
| `Expr.arr.reverse()` | 反转此列中的数组。 |
| `Expr.arr.shift(…)` | 将数组值按给定的索引数进行移位。 |
| `Expr.arr.sort(…)` | 对此列中的数组进行排序。 |
| `Expr.arr.std(…)` | 计算子数组值的标准差。 |
| `Expr.arr.sum()` | 计算子数组的总和值。 |
| `Expr.arr.to_list()` | 将 Array 列转换为具有相同内部数据类型的 List 列。 |
| `Expr.arr.to_struct(…)` | 将数据类型为 Array 的 Series 转换为数据类型为 Struct 的 Series。 |
| `Expr.arr.unique(…)` | 获取数组中的唯一/不重复值。 |
| `Expr.arr.var(…)` | 计算子数组值的方差。 |

##### Array 示例

为了展示 Array 数据类型，我们创建一个包含 Array 列的 DataFrame。在下面的示例中，你将创建一个包含 Array 列的 DataFrame，该列包含表示不同地点温度的整数序列：

```
events = pl.DataFrame(
    [
        pl.Series(
            "location", ["Paris", "Amsterdam", "Barcelona"], dtype=pl.String
        ),
        pl.Series(
            "temperatures",
            [
                [23, 27, 21, 22, 24, 23, 22],
                [17, 19, 15, 22, 18, 20, 21],
                [30, 32, 28, 29, 34, 33, 31],
            ],
            dtype=pl.Array(pl.Int64, shape=7),
        ),
    ]
)

events
```

```
shape: (3, 2)
┌───────────┬────────────────┐
│ location  │ temperatures   │
│ ---       │ ---            │
│ str       │ array[i64, 7]  │
╞═══════════╪════════════════╡
│ Paris     │ [23, 27, … 22] │
│ Amsterdam │ [17, 19, … 21] │
│ Barcelona │ [30, 32, … 31] │
└───────────┴────────────────┘
```

Array 数据类型可用的一些方法包括 `Expr.arr.median()`、`Expr.arr.max()` 和 `Expr.arr.arg_max()`：

```
events.with_columns(
    median=pl.col("temperatures").arr.median(),
    max=pl.col("temperatures").arr.max(),
    warmest_dow=pl.col("temperatures").arr.arg_max(),
)
```

```
shape: (3, 5)
┌───────────┬────────────────┬────────┬─────┬─────────────┐
│ location  │ temperatures   │ median │ max │ warmest_dow │
│ ---       │ ---            │ ---    │ --- │ ---         │
│ str       │ array[i64, 7]  │ f64    │ i64 │ u32         │
╞═══════════╪════════════════╪════════╪═════╪═════════════╡
│ Paris     │ [23, 27, … 22] │ 23.0   │ 27  │ 1           │
│ Amsterdam │ [17, 19, … 21] │ 19.0   │ 22  │ 3           │
│ Barcelona │ [30, 32, … 31] │ 31.0   │ 34  │ 4           │
└───────────┴────────────────┴────────┴─────┴─────────────┘
```

在生成的 DataFrame 中，你可以看到 `median` 列包含每个地点的中位数温度，`max` 列包含每个地点的最高温度，而 `warmest_dow` 列包含每个地点最温暖工作日的索引。

#### Struct

*Struct* 是一种嵌套数据类型，用于在单个 Series 中存储多个 Series。在行级别上，这可以解释为一个具有键和值的 Python 字典。键是 Series 名称，称为 *fields*，值是该行字段的值。字段还关联着特定的数据类型，该类型决定了值的数据类型。Struct 数据类型是在 Polars 中处理多个 Series 的惯用方式。其外观示意图可在图 12-1 中找到。

![ppdg 1201](img/ppdg_1201.png)

##### 图 12-1\. Struct 在 DataFrame 中的表示方式

通过将多个 Series 封装在 Struct 中，你仍然可以进行多列操作，同时保持表达式范式不变。通常，表达式将一个 Series 映射到一个新的 Series，因此创建 Struct 是为了允许同时处理多个 Series。将多个 Series 转换为 Struct 不会复制数据，而是允许新的 Struct 数据类型指向内存中现有的数据缓冲区，从而确保高效的内存使用。

##### Struct 方法

Struct 数据类型具有以下方法：

表 12-11\. Struct 数据类型的方法

| 方法 | 描述 |
| --- | --- |
| `Expr.struct.field(…)` | 将 Struct 字段作为新 Series 检索。 |
| `Expr.struct.unnest()` | 将 Struct 展开为其各个字段。 |
| `Expr.struct.json_encode()` | 将此 Struct 转换为包含 JSON 值的 String 列。 |
| `Expr.struct.rename_fields(…)` | 重命名 Struct 的字段。 |
| `Expr.struct.with_fields(…)` | 添加或覆盖此 Struct 的字段。 |



##### 结构体示例

要使用结构体，首先需要创建它们。有多种方法可以返回结构体，或者你可以通过使用字典构建 `DataFrame` 来创建它们：

```python
from datetime import date

orders = pl.DataFrame(
    {
        "customer_id": [2781, 6139, 5392],
        "order_details": [
            {"amount": 250.00, "date": date(2024, 1, 3), "items": 5},
            {"amount": 150.00, "date": date(2024, 1, 5), "items": 1},
            {"amount": 100.00, "date": date(2024, 1, 2), "items": 3},
        ],
    },
)

orders
```

```
shape: (3, 2)
┌─────────────┬──────────────────────┐
│ customer_id │ order_details        │
│ ---         │ ---                  │
│ i64         │ struct[3]            │
╞═════════════╪══════════════════════╡
│ 2781        │ {250.0,2024-01-03,5} │
│ 6139        │ {150.0,2024-01-05,1} │
│ 5392        │ {100.0,2024-01-02,3} │
└─────────────┴──────────────────────┘
```

##### 一个结构体存储所有内容

如上例所示，结构体是通过提供一个 Python 字典列表来创建的。然而，由于 Polars 的列式存储，结构体是以字典列表的形式存储的。（图 12-1 也说明了这一点）。

你可以使用 `Expr.struct.field()` 方法从结构体中检索值：

```python
orders.select(pl.col("order_details").struct.field("amount"))
```

```
shape: (3, 1)
┌────────┐
│ amount │
│ ---    │
│ f64    │
╞════════╡
│ 250.0  │
│ 150.0  │
│ 100.0  │
└────────┘
```

要返回多个列，你可以对 `DataFrame` 使用 `df.unnest()` 方法，或者对列表达式使用 `Expr.struct.unnest()`。

```python
order_details_df = orders.unnest("order_details")

order_details_df
```

```
shape: (3, 4)
┌─────────────┬────────┬────────────┬───────┐
│ customer_id │ amount │ date       │ items │
│ ---         │ ---    │ ---        │ ---   │
│ i64         │ f64    │ date       │ i64   │
╞═════════════╪════════╪════════════╪═══════╡
│ 2781        │ 250.0  │ 2024-01-03 │ 5     │
│ 6139        │ 150.0  │ 2024-01-05 │ 1     │
│ 5392        │ 100.0  │ 2024-01-02 │ 3     │
└─────────────┴────────┴────────────┴───────┘
```

##### 展平与字段

`Expr.struct.unnest()` 实际上等同于 `Expr.struct.field("*")`。

如果你想做相反的操作，将多个列组合成一个结构体：

```python
order_details_df.select(
    "amount",
    "date",
    "items",
    order_details=pl.struct(pl.col("amount"), pl.col("date"), pl.col("items")),
)
```

```
shape: (3, 4)
┌────────┬────────────┬───────┬──────────────────────┐
│ amount │ date       │ items │ order_details        │
│ ---    │ ---        │ ---   │ ---                  │
│ f64    │ date       │ i64   │ struct[3]            │
╞════════╪════════════╪═══════╪══════════════════════╡
│ 250.0  │ 2024-01-03 │ 5     │ {250.0,2024-01-03,5} │
│ 150.0  │ 2024-01-05 │ 1     │ {150.0,2024-01-05,1} │
│ 100.0  │ 2024-01-02 │ 3     │ {100.0,2024-01-02,3} │
└────────┴────────────┴───────┴──────────────────────┘
```

一个返回结构体的常用方法是 `Expr.value_counts()`。此方法用于计算 `Series` 中唯一值的出现次数。`Expr.value_counts()` 方法返回一个包含两个字段的结构体列：被计数的原始列名和 `count`。

首先，创建一个包含结构体列的 `DataFrame`：

```python
basket = pl.DataFrame(
    {
        "fruit": ["cherry", "apple", "banana", "banana", "apple", "banana"],
    }
)

basket
```

```
shape: (6, 1)
┌────────┐
│ fruit  │
│ ---    │
│ str    │
╞════════╡
│ cherry │
│ apple  │
│ banana │
│ banana │
│ apple  │
│ banana │
└────────┘
```

你可以使用 `Expr.value_counts()` 方法计算 `fruit` 列中每个唯一元素的出现次数：

```python
basket.select(pl.col("fruit").value_counts(sort=True))
```

```
shape: (3, 1)
┌──────────────┐
│ fruit        │
│ ---          │
│ struct[2]    │
╞══════════════╡
│ {"banana",3} │
│ {"apple",2}  │
│ {"cherry",1} │
└──────────────┘
```

在结果 `DataFrame` 中，你可以看到 `Expr.value_counts()` 方法调用时将 `sort` 参数设置为 `True`。这意味着值按其计数降序排列。

然后，你可以通过应用 `Expr.struct.unnest()` 直接展平此结构体：

```python
basket.select(pl.col("fruit").value_counts(sort=True).struct.unnest())
```

```
shape: (3, 2)
┌────────┬───────┐
│ fruit  │ count │
│ ---    │ ---   │
│ str    │ u32   │
╞════════╪═══════╡
│ banana │ 3     │
│ apple  │ 2     │
│ cherry │ 1     │
└────────┴───────┘
```

在结果 `DataFrame` 中，你可以看到 `Expr.value_counts()` 方法返回的 `Series` 已被展平为单独的列。

### 要点总结

本章涵盖了 Polars 中具有自己命名空间的数据类型以及如何使用它们。你学习了：

*   字符串，重点是使用优化的内存布局来优化可变长度字符串

*   分类和枚举处理重复字符串的内存高效方式

*   时间数据类型 `Date`、`Datetime`、`Time` 和 `Duration` 如何解决处理基于时间信息的挑战

*   嵌套数据类型 `List`、`Array` 和 `Struct` 如何允许你在单个列中存储序列和嵌套数据

使用这些数据类型，你可以利用 Polars 提供的丰富方法来处理各种各样的数据。在下一章中，你将学习如何汇总和聚合数据。

### 第 13 章. 汇总与聚合

汇总和聚合数据是将原始数据集转化为有意义见解的关键步骤。无论你处理的是销售数据、客户信息还是传感器读数，分组和聚合数据的能力都能让你回答重要问题，并识别出可能隐藏的趋势。

你经常会发现自己提出这样的问题：

*   “每家商店的平均销售收入是多少？”

*   “每位客户购买了多少种不同的产品？”

*   “每个产品类别每月的总支出是多少？”

这些正是聚合可以帮助你回答的问题类型。通过根据一列或多列对数据进行分组，然后执行计算——例如求和、平均值或计数——你可以更清晰地理解数据集中的潜在模式。

Polars 通过 `df.group_by()` 方法使这个过程变得简单高效，该方法允许你按一列或多列以及表达式对 `DataFrame` 进行分组。一旦你对数据进行了分组，就可以应用各种聚合函数来汇总结果。例如，你可以计算每个组的总和、平均值或中位数，或者计算每个组的行数。

在本章中，你将学习：

*   GroupBy 上下文及其可用方法，以及如何使用它们来分析数据

*   使用 `df.group_by_dynamic()`、`df.rolling()` 和 `Expr.over()` 方法基于时间值对数据进行分组

*   可用于提高性能的优化技巧

获取本章所用数据集的说明可以在 第 2 章 中找到。

#### 分割、应用与合并

分组和聚合的核心概念是 *分割-应用-合并*。这是对数据组执行操作的强大策略。其工作原理如下：

**分割**

首先，根据你要分组的列将数据分割成组。

**应用**

然后，对每个组应用聚合函数（如求和、平均值或计数）。

**合并**

最后，将聚合的结果合并成一个新的 `DataFrame`。

这个过程使你能够高效地对大型数据集执行操作，并从中获得有意义的摘要。

在下一节中，我们将深入探讨如何在 Polars 中使用 `df.group_by()` 方法执行这些操作，并提供实际示例。

#### GroupBy 上下文



`df.group_by()` 方法决定了 DataFrame 如何被分割成组。请看以下示例：

```
fruit = pl.read_csv("data/fruit.csv")
fruit_grouped = fruit.group_by("is_round")
fruit_grouped
```

```
<polars.dataframe.group_by.GroupBy at 0x13811f230>
```

如你所见，DataFrame 实际上尚未被分割。对象 `fruit_grouped` 是一个所谓的 *GroupBy 上下文*。它本质上是对如何分割 DataFrame 的描述，并且接受 表 13-1 中列出的方法之一。当调用这些方法之一时，计算会按组进行，然后合并成一个 DataFrame。例如，要统计圆形和非圆形水果的数量：

```
fruit_grouped.len()
```

```
shape: (2, 2)
┌──────────┬─────┐
│ is_round │ len │
│ ---      │ --- │
│ bool     │ u32 │
╞══════════╪═════╡
│ false    │ 6   │
│ true     │ 4   │
└──────────┴─────┘
```

结果是一个包含两行的 DataFrame，因为 `is_round` 列中有两个唯一值。

表 13-1\. GroupBy 上下文中可用的方法

| 方法 | 描述 |
| --- | --- |
| `GroupBy.__iter__()` | 允许迭代 group_by 操作的组（子 DataFrame）。 |
| `GroupBy.agg(…)` | 计算 group_by 操作中每个组（子 DataFrame）的聚合值。 |
| `GroupBy.all()` | 将各组聚合成 Series。 |
| `GroupBy.count()` | 返回每个组的行数。 |
| `GroupBy.first()` | 聚合组中的第一个值。 |
| `GroupBy.head(…)` | 获取每个组的前 n 行。 |
| `GroupBy.last()` | 聚合组中的最后一个值。 |
| `GroupBy.len(…)` | 返回每个组的行数。 |
| `GroupBy.map_groups(…)` | 对组应用自定义/用户定义函数（UDF），组作为子 DataFrame 传入。 |
| `GroupBy.max()` | 将各组缩减为最大值。 |
| `GroupBy.mean()` | 将各组缩减为平均值。 |
| `GroupBy.median()` | 返回每个组的中位数。 |
| `GroupBy.min()` | 将各组缩减为最小值。 |
| `GroupBy.n_unique()` | 统计每个组的唯一值数量。 |
| `GroupBy.quantile(…)` | 计算每个组的分位数。 |
| `GroupBy.sum()` | 将各组缩减为总和。 |
| `GroupBy.tail(…)` | 获取每个组的最后 n 行。 |

为了进一步展示 `df.group_by()` 方法，我们首先加载你在 第 6 章 中遇到的 Top2000 数据集。提醒一下，该数据集包含 2023 年荷兰人评选的有史以来最热门的 2000 首歌曲的信息，包括它们在 Top2000 中的排名、艺术家、歌曲标题和发行年份。

```
top2000 = pl.read_excel(
    "data/top2000-2023.xlsx", read_options={"skip_rows": 1}
).set_sorted("positie")
```

##### 不要保守你的秘密

这里我们使用 `df.set_sorted()` 方法让 Polars 知道 `positie` 列已经排序。这是我们知道但 Polars 不知道的信息。通过告诉 Polars 这一点，它可以利用一些只有在知道数据已排序时才可能的快速路径优化。*快速路径优化* 是一种通过利用关于数据的一些特殊知识来使程序运行更快的方法。

重要的是要知道，如果设置错误，Polars 可能会对数据做出错误假设并给出不正确的结果。

你可以通过将组转换为列表来展示 `df.group_by()` 聚合方法所应用的值，你可以通过运行以下代码来实现：

```
(
    top2000.group_by("jaar")
    .agg(  
        songs=pl.concat_str(
            pl.col("artiest"), pl.lit(" - "), pl.col("titel")
        ),  
    )
    .sort("jaar", descending=True)
)
```

![1](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO59-1)

`GroupBy.agg()` 方法允许你列出想要应用于组数据的聚合操作。我们将在介绍完标准的 `df.group_by()` 聚合后回到这一点。

![2](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO59-2)

你通过连接艺术家字符串、分隔破折号和标题来创建歌曲标题列表。

```
shape: (67, 2)
┌──────┬─────────────────────────────────────────────────────┐
│ jaar │ songs                                               │
│ ---  │ ---                                                 │
│ i64  │ list[str]                                           │
╞══════╪═════════════════════════════════════════════════════╡
│ 2022 │ ["Son Mieux - Multicolor", "Bankzitters - Je Blik … │
│ 2021 │ ["Goldband - Noodgeval", "Bankzitters - Stapelgek"… │
│ 2020 │ ["DI-RECT - Soldier On", "Miss Montreal - Door De … │
│ 2019 │ ["Danny Vera - Roller Coaster", "Floor Jansen & He… │
│ 2018 │ ["Lady Gaga & Bradley Cooper - Shallow", "White Li… │
│ …    │ …                                                   │
│ 1960 │ ["Etta James - At Last", "Shadows - Apache"]        │
│ 1959 │ "Jacques Brel - Ne Me Quitte Pas", "Elvis Presley… │
│ 1958 │ ["Chuck Berry - Johnny B. Goode", "Ella Fitzgerald… │
│ 1957 │ ["Johnny Cash - I Walk The Line", "Elvis Presley -… │
│ 1956 │ ["Elvis Presley - Love Me Tender", "Elvis Presley … │
└──────┴─────────────────────────────────────────────────────┘
```

这里，使用 `df.group_by()` 我们可以将歌曲按发行年份分组到一个列表中。

#### 描述性统计

在以下示例中，你将使用 `GroupBy.head()` 方法获取最近 3 个发行年份中每年的前 3 首歌曲。

```
(
    top2000.group_by("jaar", maintain_order=True)  
    .head(3)  
    .sort("jaar", descending=True)
    .head(9)  
)
```

[![1](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO60-1)

Top2000 数据集按排名排序，由于你使用了这个排序顺序，你希望保持它。通过将 `maintain_order` 参数设置为 `True`，你可以确保保留该顺序。当设置为 `False`（其默认值）时，由于组的并行处理，此顺序可能会丢失。

![2](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO60-2)

你想获取每个发行年份的前 3 首歌曲，因此使用 `GroupBy.head()` 方法。这个 `GroupBy.head(3)` 方法应用于 GroupBy 上下文，这意味着它将返回每个组的前 3 首歌曲。

![3](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO60-3)

你再次使用 `df.head(9)` 方法，但这次是为了获取最近 3 个发行年份中每年的前 3 首歌曲，因为它是一个 DataFrame 方法，而不是 GroupBy 上下文方法。

```
shape: (9, 4)
┌──────┬─────────┬───────────────────────┬─────────────────────┐
│ jaar │ positie │ titel                 │ artiest             │
│ ---  │ ---     │ ---                   │ ---                 │
│ i64  │ i64     │ str                   │ str                 │
╞══════╪═════════╪═══════════════════════╪═════════════════════╡
│ 2022 │ 179     │ Multicolor            │ Son Mieux           │
│ 2022 │ 370     │ Je Blik Richting Mij  │ Bankzitters         │
│ 2022 │ 395     │ L'enfer               │ Stromae             │
│ 2021 │ 55      │ Noodgeval             │ Goldband            │
│ 2021 │ 149     │ Stapelgek             │ Bankzitters         │
│ 2021 │ 210     │ Dat Heb Jij Gedaan    │ Meau                │
│ 2020 │ 19      │ Soldier On            │ DI-RECT             │
│ 2020 │ 38      │ Door De Wind          │ Miss Montreal       │
│ 2020 │ 77      │ Impossible (Orchestr… │ Nothing But Thieves │
└──────┴─────────┴───────────────────────┴─────────────────────┘
```

同样，你可以使用 `GroupBy.tail()` 方法获取最近 3 个发行年份中每年的最低 3 个排名。

```
(
    top2000.group_by("jaar", maintain_order=True)
    .tail(3)
    .sort("jaar", descending=True)
    .head(9)
)
```



```
shape: (9, 4)
┌──────┬─────────┬─────────────────┬───────────────────────┐
│ 年份 │ 排名    │ 歌曲            │ 艺术家                │
│ ---  │ ---     │ ---             │ ---                   │
│ i64  │ i64     │ str             │ str                   │
╞══════╪═════════╪═════════════════╪═══════════════════════╡
│ 2022 │ 1391    │ De Diepte       │ S10                   │
│ 2022 │ 1688    │ Zeit            │ Rammstein             │
│ 2022 │ 1716    │ THE LONELIEST   │ Måneskin              │
│ 2021 │ 1865    │ Bon Gepakt      │ Donnie & Rene Froger  │
│ 2021 │ 1978    │ Hold On         │ Armin van Buuren ft.… │
│ 2021 │ 2000    │ Drivers License │ Olivia Rodrigo        │
│ 2020 │ 1824    │ Smoorverliefd   │ Snelle                │
│ 2020 │ 1879    │ The Business    │ Tiësto                │
│ 2020 │ 1902    │ Levitating      │ Dua Lipa ft. DaBaby   │
└──────┴─────────┴─────────────────┴───────────────────────┘
```

##### 正面还是反面

`GroupBy.first()` 方法与 `GroupBy.head(1)` 方法相同，但更明确且易于阅读。`GroupBy.last()` 方法也与 `GroupBy.tail(1)` 方法相同。

现在，假设你想根据歌曲在 Top2000 中的数量来了解前 10 名的艺术家。你可以通过按艺术家对数据进行分组，然后使用 `GroupBy.len()` 方法获取组的长度来实现这一点。

```
(top2000.group_by("artiest").len().sort("len", descending=True).head(10))
```

```
shape: (10, 2)
┌────────────────────┬─────┐
│ 艺术家             │ 数量│
│ ---                │ --- │
│ str                │ u32 │
╞════════════════════╪═════╡
│ Queen              │ 34  │
│ The Beatles        │ 31  │
│ ABBA               │ 25  │
│ Bruce Springsteen  │ 22  │
│ The Rolling Stones │ 22  │
│ Coldplay           │ 20  │
│ Fleetwood Mac      │ 20  │
│ Michael Jackson    │ 20  │
│ David Bowie        │ 18  │
│ U2                 │ 18  │
└────────────────────┴─────┘
```

看起来荷兰人真的很喜欢 Queen、The Beatles 和 ABBA。

接下来的方法最好用一个不同的数据集来解释。这个数据集包含销售数据，使我们能够展示各种分析。

```
sales = pl.read_csv("data/sales.csv")
sales.columns
```

```
['Date',
 'Day',
 'Month',
 'Year',
 'Customer_Age',
 'Age_Group',
 'Customer_Gender',
 'Country',
 'State',
 'Product_Category',
 'Sub_Category',
 'Product',
 'Order_Quantity',
 'Unit_Cost',
 'Unit_Price',
 'Profit',
 'Cost',
 'Revenue']
```

让我们开始演示 `GroupBy.min()` 和 `GroupBy.max()` 方法。假设你想知道最昂贵的类别和子类别。你可以通过按产品类别和子类别对数据进行分组，然后使用 `GroupBy.max()` 方法获取最大单价来实现这一点。

```
(
    sales.select("Product_Category", "Sub_Category", "Unit_Price")  
    .group_by("Product_Category", "Sub_Category")  
    .max()
    .sort("Unit_Price", descending=True)  
    .head(10)
)
```

![1](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO61-1)

你选择相关的列，以便专注于所需的数据。

![2](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO61-2)

你按产品类别和子类别对数据进行分组。与之前的示例不同，你按两列分组。这意味着 `GroupBy.max()` 方法将返回每个产品类别和子类别组合的最大单价。

![3](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO61-3)

你按单价降序对数据进行排序，并获取前 10 个最昂贵的子类别。

```
shape: (10, 3)
┌──────────────────┬─────────────────┬────────────┐
│ 产品类别         │ 子类别          │ 单价       │
│ ---              │ ---             │ ---        │
│ str              │ str             │ i64        │
╞══════════════════╪═════════════════╪════════════╡
│ Bikes            │ Road Bikes      │ 3578       │
│ Bikes            │ Mountain Bikes  │ 3400       │
│ Bikes            │ Touring Bikes   │ 2384       │
│ Clothing         │ Vests           │ 2384       │
│ Accessories      │ Bike Stands     │ 159        │
│ Accessories      │ Bike Racks      │ 120        │
│ Clothing         │ Shorts          │ 70         │
│ Clothing         │ Socks           │ 70         │
│ Accessories      │ Hydration Packs │ 55         │
│ Clothing         │ Jerseys         │ 54         │
└──────────────────┴─────────────────┴────────────┘
```

现在，假设你想知道每个国家的总利润。你可以通过按国家对数据进行分组，然后使用 `GroupBy.sum()` 方法获取利润总和来实现这一点。

```
(
    sales.select("Country", "Profit")
    .group_by("Country")
    .sum()
    .sort("Profit", descending=True)
)
```

```
shape: (6, 2)
┌────────────────┬──────────┐
│ 国家           │ 利润     │
│ ---            │ ---      │
│ str            │ i64      │
╞════════════════╪══════════╡
│ United States  │ 11073644 │
│ Australia      │ 6776030  │
│ United Kingdom │ 4413853  │
│ Canada         │ 3717296  │
│ Germany        │ 3359995  │
│ France         │ 2880282  │
└────────────────┴──────────┘
```

那么拥有最多独特产品的子类别呢？你可以通过按子类别对数据进行分组，然后使用 `GroupBy.n_unique()` 方法获取独特产品的数量来实现这一点。

```
(
    sales.select("Sub_Category", "Product")
    .group_by("Sub_Category")
    .n_unique()
    .sort("Product", descending=True)
    .head(10)
)
```

```
shape: (10, 2)
┌───────────────────┬─────────┐
│ 子类别            │ 产品数量│
│ ---               │ ---     │
│ str               │ u32     │
╞═══════════════════╪═════════╡
│ Road Bikes        │ 38      │
│ Mountain Bikes    │ 28      │
│ Touring Bikes     │ 22      │
│ Tires and Tubes   │ 11      │
│ Jerseys           │ 8       │
│ Gloves            │ 4       │
│ Vests             │ 4       │
│ Bottles and Cages │ 3       │
│ Helmets           │ 3       │
│ Shorts            │ 3       │
└───────────────────┴─────────┘
```

假设你想知道每个年龄组的平均订单数量。你可以通过按年龄组对数据进行分组，然后使用 `GroupBy.mean()` 方法获取订单数量的平均值来实现这一点。

```
(
    sales.select("Age_Group", "Order_Quantity")
    .group_by("Age_Group")
    .mean()
    .sort("Order_Quantity", descending=True)
)
```

```
shape: (4, 2)
┌──────────────────────┬────────────────┐
│ 年龄组               │ 平均订单数量   │
│ ---                  │ ---            │
│ str                  │ f64            │
╞══════════════════════╪════════════════╡
│ Seniors (64+)        │ 13.530137      │
│ Youth (<25)          │ 12.124018      │
│ Adults (35-64)       │ 12.045303      │
│ Young Adults (25-34) │ 11.560899      │
└──────────────────────┴────────────────┘
```

此外，你可以使用 `GroupBy.quantile()` 方法来获取每个年龄组订单数量的特定百分位数。

```
(
    sales.select("Age_Group", "Revenue")
    .group_by("Age_Group")
    .quantile(0.9)
    .sort("Revenue", descending=True)
)
```

```
shape: (4, 2)
┌──────────────────────┬─────────┐
│ 年龄组               │ 收入    │
│ ---                  │ ---     │
│ str                  │ f64     │
╞══════════════════════╪═════════╡
│ Young Adults (25-34) │ 2227.0  │
│ Adults (35-64)       │ 2217.0  │
│ Youth (<25)          │ 1997.0  │
│ Seniors (64+)        │ 943.0   │
└──────────────────────┴─────────┘
```

看起来年轻的都市专业人士又在消费了。在荷兰，年轻的都市专业人士，被称为 *“Yuppies”*，通常与高收入和高消费联系在一起。显然，Yuppies 在订单上花费很多，他们的订单数量的第 90 百分位数是 2,227。

另一个方法是 `GroupBy.median()` 方法，它是 `GroupBy.quantile(0.5)` 的别名。



既然我们已经了解了 GroupBy 上下文中可用的基本聚合操作，现在是时候深入探索更高级的内容了。

#### 高级功能

我们目前讨论的所有方法都非常适合简单的聚合。然而，有时你可能需要进行更复杂的聚合、同时执行多个聚合，甚至应用自定义的聚合函数。这时，功能强大的 `GroupBy.agg()` 方法就派上用场了，它允许你：

*   将每组的列元素聚合到一个列表中。

*   控制结果列的名称。

*   使用表达式同时对多个列应用多个聚合函数。

*   通过表达式应用自定义的聚合函数。

让我们逐一介绍这些功能。

##### 将值聚合到列表中

首先，`GroupBy.agg()` 允许你将每组的列元素聚合到一个列表中。这可以通过向 `GroupBy.agg()` 方法传递一个列选择器来实现。让我们看看如何按国家聚合利润和收入：

```python
(
    sales.select("Country", "Profit", "Revenue")
    .group_by("Country")
    .agg(
        pl.col("Profit"),
        pl.col("Revenue"),
    )
)
```

```
shape: (6, 3)
┌────────────────┬─────────────────────┬──────────────────────┐
│ Country        │ Profit              │ Revenue              │
│ ---            │ ---                 │ ---                  │
│ str            │ list[i64]           │ list[i64]            │
╞════════════════╪═════════════════════╪══════════════════════╡
│ Canada         │ [590, 590, … 630]   │ [950, 950, … 1014]   │
│ Australia      │ [1366, 1188, … 655] │ [2401, 2088, … 1183] │
│ United States  │ [524, 407, … 542]   │ [929, 722, … 878]    │
│ Germany        │ [160, 53, … 746]    │ [295, 98, … 1250]    │
│ France         │ [427, 427, … 655]   │ [787, 787, … 1207]   │
│ United Kingdom │ [1053, 1053, … 112] │ [1728, 1728, … 184]  │
└────────────────┴─────────────────────┴──────────────────────┘
```

像这样收集结果是聚合过程的第一步，通常接下来会对这些值应用一个函数。

##### 重命名聚合列

使用 `GroupBy.agg()` 方法可以做的第二件事是为结果列命名。这可以通过 `Expr.alias()` 方法、关键字语法或 `name` 命名空间来完成。有关 `name` 命名空间的更多信息，你可以参考第 7 章中的表 7-2。

```python
(
    sales.group_by("Country").agg(
        pl.col("Profit").alias("All Profits Per Transactions"),
        pl.col("Revenue").name.prefix("All "),
        Cost=pl.col("Revenue") - pl.col("Profit"),
    )
)
```

```
shape: (6, 4)
┌────────────────┬────────────────────┬────────────────────┬───────────────────┐
│ Country        │ All Profits Per    │ All Revenue        │ Cost              │
│ ---            │ Tran…              │ ---                │ ---               │
│ str            │ ---                │ list[i64]          │ list[i64]         │
│                │ list[i64]          │                    │                   │
╞════════════════╪════════════════════╪════════════════════╪═══════════════════╡
│ Canada         │ [590, 590, … 630]  │ [950, 950, … 1014] │ [360, 360, … 384] │
│ Australia      │ [1366, 1188, …     │ [2401, 2088, …     │ [1035, 900, …     │
│                │ 655]               │ 1183]              │ 528]              │
│ United States  │ [524, 407, … 542]  │ [929, 722, … 878]  │ [405, 315, … 336] │
│ Germany        │ [160, 53, … 746]   │ [295, 98, … 1250]  │ [135, 45, … 504]  │
│ France         │ [427, 427, … 655]  │ [787, 787, … 1207] │ [360, 360, … 552] │
│ United Kingdom │ [1053, 1053, …     │ [1728, 1728, …     │ [675, 675, … 72]  │
│                │ 112]               │ 184]               │                   │
└────────────────┴────────────────────┴────────────────────┴───────────────────┘
```

##### 同时应用多个聚合

第三，`GroupBy.agg()` 允许你同时应用多个聚合函数，包括对多个列进行聚合。你可以通过向 `GroupBy.agg()` 方法传递一个表达式列表来实现这一点。

```python
(
    sales.select("Country", "Profit", "Revenue")
    .group_by("Country")
    .agg(
        pl.col("Profit").sum().name.prefix("Total "),
        pl.col("Profit").mean().alias("Average Profit per Transaction"),
        pl.col("Revenue").sum().name.prefix("Total "),
        pl.col("Revenue").mean().alias("Average Revenue per Transaction"),
    )
)
```

```
shape: (6, 5)
┌───────────────┬──────────────┬───────────────┬───────────────┬───────────────┐
│ Country       │ Total Profit │ Average       │ Total Revenue │ Average       │
│ ---           │ ---          │ Profit per T… │ ---           │ Revenue per … │
│ str           │ i64          │ ---           │ i64           │ ---           │
│               │              │ f64           │               │ f64           │
╞═══════════════╪══════════════╪═══════════════╪═══════════════╪═══════════════╡
│ Canada        │ 3717296      │ 262.187615    │ 7935738       │ 559.721964    │
│ Australia     │ 6776030      │ 283.089489    │ 21302059      │ 889.959016    │
│ United States │ 11073644     │ 282.447687    │ 27975547      │ 713.552696    │
│ Germany       │ 3359995      │ 302.756803    │ 8978596       │ 809.028293    │
│ France        │ 2880282      │ 261.891435    │ 8432872       │ 766.764139    │
│ United        │ 4413853      │ 324.071439    │ 10646196      │ 781.659031    │
│ Kingdom       │              │               │               │               │
└───────────────┴──────────────┴───────────────┴───────────────┴───────────────┘
```

或者，你可以将列选择器与这些表达式结合使用，在单个表达式中同时对多个列应用聚合函数。

```python
(
    sales.select("Country", "Profit", "Revenue")
    .group_by("Country")
    .agg(
        pl.all().sum().name.prefix("Total "),
        pl.all().mean().name.prefix("Average "),
    )
)
```

```
shape: (6, 5)
┌────────────────┬──────────────┬───────────────┬────────────┬────────────┐
│ Country        │ Total Profit │ Total Revenue │ Average    │ Average    │
│ ---            │ ---          │ ---           │ Profit     │ Revenue    │
│ str            │ i64          │ i64           │ ---        │ ---        │
│                │              │               │ f64        │ f64        │
╞════════════════╪══════════════╪═══════════════╪════════════╪════════════╡
│ Canada         │ 3717296      │ 7935738       │ 262.187615 │ 559.721964 │
│ Australia      │ 6776030      │ 21302059      │ 283.089489 │ 889.959016 │
│ United States  │ 11073644     │ 27975547      │ 282.447687 │ 713.552696 │
│ Germany        │ 3359995      │ 8978596       │ 302.756803 │ 809.028293 │
│ France         │ 2880282      │ 8432872       │ 261.891435 │ 766.764139 │
│ United Kingdom │ 4413853      │ 10646196      │ 324.071439 │ 781.659031 │
└────────────────┴──────────────┴───────────────┴────────────┴────────────┘
```

当你使用表达式时，甚至可以处理比较操作。比较操作会返回一个布尔序列，将满足比较条件的行标记为 `True`，不满足的标记为 `False`。一个常见的技巧是使用 `GroupBy.sum()` 方法对布尔序列求和。这是可行的，因为 `True` 被解释为 `1`，`False` 被解释为 `0`。本质上，你是在计算满足比较条件的行数。

例如，我们可以通过运行下面的示例来找出按国家分组的高利润交易数量。为了展示表达式的布尔序列是什么样子，你只能使用该表达式进行聚合。这会创建一个布尔值列表。



#### 行级聚合

Polars 开箱即提供了许多标准的水平聚合功能。这些表达式在表 9-5 中列出。在 Polars API 中构建更复杂水平聚合的两种方法是 `Expr.reduce()` 和 `Expr.fold()` 方法。这些方法同时处理整个 Series，通常以向量化的方式进行，从而保持高性能。

以下是 `Expr.reduce()` 和 `Expr.fold()` 的工作原理：首先，它们创建一个名为*累加器*的新列。这个累加器是一个带有初始值的新列，聚合操作将应用于其上。另一个输入是正在聚合的表达式产生的值。累加器会通过一个函数进行更新，该函数接收累加器和该值作为输入。

`Expr.reduce()` 和 `Expr.fold()` 都接受以下参数：

`function`

应用于累加器和被折叠值的函数。

`exprs`

要聚合的表达式。

此外，虽然 `Expr.reduce()` 使用它遇到的第一个值作为累加器，但 `Expr.fold()` 方法允许你通过以下参数为累加器设置初始值：

`acc`

累加器的初始值。

让我们看一个例子来理解 `Expr.fold()` 的工作原理：

```python
fold_example = pl.DataFrame({"col1": [2], "col2": [3], "col3": [4]})

fold_example.with_columns(
    sum=pl.fold(
        acc=pl.lit(0),  
        function=lambda acc, x: acc + x,  
        exprs=pl.col("*"),  
    )
)
```

![1](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO63-1)

因为你正在对列的值求和，所以你将累加器的初始值设置为 0。使用 `Expr.reduce()` 方法会将累加器设置为列中的第一个值。

![2](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO63-2)

这个 lambda 函数执行求和操作。累加器列中的值会与你正在聚合的下一列中的值相加。

![3](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO63-3)

由于 `pl.col("*")` 作为通配符代表任何列，因此你正在聚合 DataFrame 中的所有列，而不会以任何方式更改它们。

```
shape: (1, 4)
┌──────┬──────┬──────┬─────┐
│ col1 │ col2 │ col3 │ sum │
│ ---  │ ---  │ ---  │ --- │
│ i64  │ i64  │ i64  │ i64 │
╞══════╪══════╪══════╪═════╡
│ 2    │ 3    │ 4    │ 9   │
└──────┴──────┴──────┴─────┘
```

执行过程如下所示：

![ppdg 1301](img/ppdg_1301.png)

##### 图 13-1\. fold 函数的执行方式

`Expr.fold()` 的一个可能用例是当你想按列进行加权求和时。例如，你有一个包含不同产品销售数据的 DataFrame，并且你想计算销售额的加权总和：

```python
products = pl.DataFrame(
    {
        "product_A": [10, 20, 30],
        "product_B": [20, 30, 40],
        "product_C": [30, 40, 50],
    }
)

weights = {"product_A": 0.5, "product_B": 1.5, "product_C": 2.0}  

weighted_exprs = [  
    (pl.col(product) * weight).alias(product)
    for product, weight in weights.items()
]

products_with_weighted_sum = products.with_columns(
    weighted_sum=pl.fold(  
        acc=pl.lit(0),  
        function=lambda acc, x: acc + x,  
        exprs=weighted_exprs,  
    )
)

products_with_weighted_sum
```

![1](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO64-1)

为每个产品定义权重。

![2](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO64-2)

创建一个 Polars 表达式，将每列乘以其对应的权重。

![3](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO64-3)

应用 fold 函数计算加权总和。

##### 在 `GroupBy.agg()` 中使用 Python 函数

由于你可以在 `GroupBy.agg()` 方法中使用表达式，因此你也可以放入返回表达式的 Python 函数。虽然通常你应该只在绝对必要时才结合使用 Polars 和 Python，但这是一个例外。这是因为 Python 函数在 Polars 执行之前运行，并返回一个 Polars 表达式，然后 Polars 在 Rust 中运行该表达式。

在下面的示例中，你定义了一个 Python 函数，该函数创建一个表达式，该表达式产生两个表达式。它创建一个表达式，显示由输入构建的条件：一个指定的列和一个用于评估该列的阈值。之后，它创建另一个表达式，对满足条件的销售额交易进行求和。

```python
def sum_transactions_above_threshold(
    col: pl.Expr, threshold: float
) -> tuple[pl.Expr, pl.Expr]:
    """Sums the Transactions where the given col is greater than the given threshold"""
    original_column_name = col.meta.root_names()[0]  
    condition_column = (col > threshold).alias(
        f"{original_column_name} > {threshold}"
    )
    new_column = (
        (col > threshold)
        .sum()
        .alias(f"Transactions with {original_column_name} > {threshold}")
    )
    return condition_column, new_column

sales.select("Country", "Profit").group_by("Country").agg(
    sum_transactions_above_threshold(pl.col("Profit"), 999)
)
```

![1](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO62-1)

`meta.root_names()` 方法返回表达式来源的列名。

```
shape: (6, 3)
┌────────────────┬─────────────────────────┬────────────────────────────────┐
│ Country        │ Profit > 999            │ Transactions with Profit > 999 │
│ ---            │ ---                     │ ---                            │
│ str            │ list[bool]              │ u32                            │
╞════════════════╪═════════════════════════╪════════════════════════════════╡
│ Canada         │ [false, false, … false] │ 868                            │
│ Australia      │ [true, true, … false]   │ 1233                           │
│ United States  │ [false, false, … false] │ 2623                           │
│ Germany        │ [false, false, … false] │ 659                            │
│ France         │ [false, false, … false] │ 482                            │
│ United Kingdom │ [true, true, … false]   │ 788                            │
└────────────────┴─────────────────────────┴────────────────────────────────┘
```

允许像这样插入表达式展示了 `GroupBy.agg()` 方法的多功能性，这也是真正将 Polars 与其他包区分开来的地方。

还有其他方法可以将 Python 函数应用于你的数据。由于这是一个更高级的功能，我们将在第 17 章中深入探讨。




![4](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO64-4)

为累加器设置一个初始值 0。

![5](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO64-5)

再次使用求和函数。

![6](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO64-6)

将加权表达式应用到 `fold` 函数。

```
shape: (3, 4)
┌───────────┬───────────┬───────────┬──────────────┐
│ product_A │ product_B │ product_C │ weighted_sum │
│ ---       │ ---       │ ---       │ ---          │
│ i64       │ i64       │ i64       │ f64          │
╞═══════════╪═══════════╪═══════════╪══════════════╡
│ 10        │ 20        │ 30        │ 95.0         │
│ 20        │ 30        │ 40        │ 135.0        │
│ 30        │ 40        │ 50        │ 175.0        │
└───────────┴───────────┴───────────┴──────────────┘
```

#### 选择上下文中的窗口函数

有时，你不想将数据聚合到组中，而是想向数据框添加信息。这就是 `Expr.over()` 的用武之地。`Expr.over()` 函数允许你在选择上下文中对组执行聚合！此外，它还允许你将结果映射回原始数据框，保持其原始维度。当你需要单行的上下文，并希望用组的信息来丰富它时，这非常实用。`Expr.over()` 函数有以下参数：

`expr` 和 `*more_exprs`

用于分组的列。接受表达式和字符串，字符串将被解析为列名。

`mapping_strategy`

*   `group_to_rows`（默认）：将结果映射回它们来源的行。结果的大小与原始数据框相同。

*   `join`：将结果聚合到一个列表中，然后连接回原始数据框。

*   `explode`：为结果列表中的每个元素创建一个新行。这会改变数据框的大小。

让我们回到本章开头的 Top2000 数据集。如果你想向数据框添加信息，而不是为分析聚合结果，你可以使用 `Expr.over()` 函数。例如，让我们尝试计算一首歌曲在其发行年份的排名。

```
(
    top2000.select(
        "jaar",
        "artiest",
        "titel",
        "positie",
        year_rank=pl.col("positie").rank().over("jaar"),
    ).sample(10, seed=42)
)
```

```
shape: (10, 5)
┌──────┬───────────────────────┬───────────────────────┬─────────┬───────────┐
│ jaar │ artiest               │ titel                 │ positie │ year_rank │
│ ---  │ ---                   │ ---                   │ ---     │ ---       │
│ i64  │ str                   │ str                   │ i64     │ f64       │
╞══════╪═══════════════════════╪═══════════════════════╪═════════╪═══════════╡
│ 2013 │ Stromae               │ Papaoutai             │ 318     │ 6.0       │
│ 1969 │ John Denver           │ Leaving On A Jet Pla… │ 607     │ 16.0      │
│ 1971 │ Led Zeppelin          │ Immigrant Song        │ 590     │ 19.0      │
│ 2009 │ Anouk                 │ For Bitter Or Worse   │ 1453    │ 23.0      │
│ 2015 │ Snollebollekes        │ Links Rechts          │ 1076    │ 14.0      │
│ 1984 │ Alphaville            │ Forever Young         │ 302     │ 11.0      │
│ 1977 │ ABBA                  │ Take A Chance On Me   │ 636     │ 23.0      │
│ 1975 │ Rod Stewart           │ Sailing               │ 918     │ 20.0      │
│ 1986 │ Metallica             │ Master Of Puppets     │ 29      │ 1.0       │
│ 2005 │ Alderliefste & Ramse… │ Laat Me/Vivre         │ 463     │ 5.0       │
└──────┴───────────────────────┴───────────────────────┴─────────┴───────────┘
```

这里我们可以看到，Stromae 的 "Papaoutai" 在 Top2000 投票者中被评为 2013 年第 6 好的歌曲，而它的总排名是第 318 位。

#### 动态分组

当你处理时间数据时，基于时间窗口创建分组可能很实用。这就是 `df.group_by_dynamic()` 方法的用武之地。该方法计算一个固定步长和长度的时间窗口，并将数据框中的行分配到该窗口。这与普通的 `df.group_by()` 不同，因为行可能出现在多个时间窗口中，具体取决于窗口步长和长度。这对于计算年度或季度销售数据非常有用，你希望将数据划分为特定的时间段。表 13-2 列出了 `df.group_by_dynamic()` 方法的参数。

表 13-2\. `df.group_by_dynamic()` 函数的参数

| 参数 | 描述 |

| --- | --- |

| `every` | 窗口开始的间隔。 |

| `period` | 时间窗口的长度。如果未指定，则与 `every` 匹配，产生相邻、不重叠的组。但是，如果你想创建重叠的窗口，可以将 `period` 设置为大于 `every` 的值。 |

| `offset` | 用于移动窗口的开始。例如，如果你想每天从上午 9 点开始时间窗口以与营业时间对齐，可以设置 `every=1d` 和 `offset=9h`。 |

| `start_by` | 设置确定第一个窗口开始的策略，允许你将开始与最早的数据点对齐、与特定星期几对齐，或者通过调整到最早的时间戳然后根据你指定的 `every` 间隔应用偏移量。 |

`every`、`period` 和 `offset` 参数可以使用以下字符串指定：

表 13-3\. 时间字符串及其含义

| 时间字符串 | 描述 |

| --- | --- |

| 1ns | 1 纳秒 |

| 1us | 1 微秒 |

| 1ms | 1 毫秒 |

| 1s | 1 秒 |

| 1m | 1 分钟 |

| 1h | 1 小时 |

| 1d | 1 个日历日 |

| 1w | 1 个日历周 |

| 1mo | 1 个日历月 |

| 1q | 1 个日历季度 |

| 1y | 1 个日历年 |

| 1i | 1 个索引计数 |

这些也可以组合使用。例如：`"1y6m1w5d"` 表示 1 年、6 个月、1 周和 5 天。使用这些设置，你可以创建规则的时间窗口并将数据分组到其中。你可以创建三种类型的窗口配置，如 图 13-2 所示。

![ppdg 1302](img/ppdg_1302.png)

##### 图 13-2\. 不同类型的窗口

此外，`closed` 参数决定是否包含或排除恰好等于下限或上限的值。提供的选项如 表 13-4 所示。

表 13-4\. 闭区间选项

| 参数 | 描述 | 区间 | 包含 `a` | 包含 `b` |

| --- | --- | --- | --- | --- |

| `left` | 下限包含，上限排除。 | [a, b) | ✓ | ✗ |

| `right` | 下限排除，上限包含。 | (a, b] | ✗ | ✓ |

| `both` | 下限和上限都包含。 | [a, b] | ✓ | ✓ |

| `none` | 下限和上限都排除。 | (a, b) | ✗ | ✗ |

#### 滚动聚合

`df.group_by_dynamic()` 创建固定大小和长度的时间窗口，而 `df.rolling()` 方法创建围绕数据框本身值量身定制的窗口。当你想计算滚动聚合（如移动平均值或累积和）时，这非常有用。`df.rolling()` 函数有以下参数：

`index_column`

包含将用作窗口锚点的值的列。

`period`

窗口的大小。

`offset`

将窗口向后或向前移动。

`closed`

定义如何处理边界值。其工作原理与前面在 `df.group_by_dynamic()` 中解释的完全相同。

`group_by`

在应用滚动聚合之前，按指定的列对数据进行分组。




对于带有时间戳的数据集，`rolling`操作会为每个时间戳创建一个向后延伸指定`period`的窗口。如果设置了`offset`，则会将整个窗口向前或向后移动，从而提供一种调整分析焦点的方法。这在图 13-3 中进行了说明。

![ppdg 1303](img/ppdg_1303.png)

##### 图 13-3. 如何使用`rolling`方法确定时间窗口

`group_by`参数允许你在数据分组内执行滚动聚合。

假设你正在分析一个连锁零售商店的数据集。你拥有来自多个门店的销售数据，并希望了解每个门店过去 7 天的滚动平均销售额。这将帮助我们识别趋势，例如哪些门店持续表现良好，哪些门店可能正在经历销售下滑或波动。

让我们创建一个包含一些随机销售数字的小型 DataFrame。该 DataFrame 将包含两家仅在工作日营业的门店为期两周的销售数据。你将计算每家门店过去一周的滚动销售总和：

```python
from datetime import date

dates = pl.date_range(  
    start=date(2024, 4, 1),
    end=date(2024, 4, 26),
    interval="2d",
    eager=True,  
)
dates = dates.filter(dates.dt.weekday() < 6)  
dates_repeated = pl.concat([dates, dates]).sort()  

small_sales_df = (
    pl.DataFrame(
        {
            "date": dates_repeated,
            "store": ["Store A", "Store B"] * dates.len(),
            "sales": [
                200, 150, 220, 160, 250, 180, 270, 190, 280, 210,
                210, 170, 220, 180, 240, 190, 250, 200, 260, 210,
            ],
        }
    )
    .set_sorted("date")  
    .set_sorted("store")
)
```

![1](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO65-1)

创建从 4 月 1 日到 4 月 14 日的日期范围。

![2](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO65-2)

将`eager`参数设置为`True`以立即创建日期范围。

![3](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO65-3)

过滤掉周末。

![4](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO65-4)

重复两周的日期并进行排序。

![5](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO65-5)

指明`date`和`store`列已排序。

现在你有了一个不错的数据集，可以计算每家门店过去 7 天的滚动销售总和。

```python
result = small_sales_df.rolling(  
    index_column="date",
    period="7d",
    group_by="store",
).agg(  
    sum_of_last_7_days_sales=pl.sum("sales")
)

final_df = small_sales_df.join(result, on=["date", "store"])  

final_df
```

![1](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO66-1)

`df.rolling()`方法创建包含当前行以及当前行之前 7 天内行的窗口。

![2](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO66-2)

使用`df.rolling()`方法计算创建的时间窗口的总和。

![3](img/#ch13.xhtml_co_python_polars__the_definitive_guide_CO66-3)

将滚动结果连接回原始 DataFrame。

```
shape: (20, 4)
┌────────────┬─────────┬───────┬──────────────────────────┐
│ date       │ store   │ sales │ sum_of_last_7_days_sales │
│ ---        │ ---     │ ---   │ ---                      │
│ date       │ str     │ i64   │ i64                      │
╞════════════╪═════════╪═══════╪══════════════════════════╡
│ 2024-04-01 │ Store A │ 200   │ 200                      │
│ 2024-04-03 │ Store A │ 220   │ 420                      │
│ 2024-04-05 │ Store A │ 250   │ 670                      │
│ 2024-04-09 │ Store A │ 270   │ 740                      │
│ 2024-04-11 │ Store A │ 280   │ 800                      │
│ 2024-04-15 │ Store A │ 210   │ 760                      │
│ 2024-04-17 │ Store A │ 220   │ 710                      │
│ 2024-04-19 │ Store A │ 240   │ 670                      │
│ 2024-04-23 │ Store A │ 250   │ 710                      │
│ 2024-04-25 │ Store A │ 260   │ 750                      │
│ 2024-04-01 │ Store B │ 150   │ 150                      │
│ 2024-04-03 │ Store B │ 160   │ 310                      │
│ 2024-04-05 │ Store B │ 180   │ 490                      │
│ 2024-04-09 │ Store B │ 190   │ 530                      │
│ 2024-04-11 │ Store B │ 210   │ 580                      │
│ 2024-04-15 │ Store B │ 170   │ 570                      │
│ 2024-04-17 │ Store B │ 180   │ 560                      │
│ 2024-04-19 │ Store B │ 190   │ 540                      │
│ 2024-04-23 │ Store B │ 200   │ 570                      │
│ 2024-04-25 │ Store B │ 210   │ 600                      │
└────────────┴─────────┴───────┴──────────────────────────┘
```

这里你可以看到，每家门店都计算了过去 7 天的滚动总和。前 7 天的滚动总和仅包含数据集中之前可用的天数，因为窗口中没有更多天数可以包含。这种滚动聚合使你能够看到每家门店的销售随时间的发展情况。

#### 上采样

与时间数据聚合相反的操作是`df.upsample()`。如果你数据的时间分辨率太粗，可以使用它来创建更多条目。上采样接受以下参数：

*   `time_column`:

*   `every`:

*   `group_by`:

*   `maintain_order`:

我们之前的`small_sales_df`每隔一天才有数据。我们可以将其上采样为每日数据，如下所示：

```python
upsampled_small_sales_df = small_sales_df.upsample(
    time_column="date", every="1d", group_by="store", maintain_order=True
)

upsampled_small_sales_df
```

```
shape: (50, 3)
┌────────────┬─────────┬───────┐
│ date       │ store   │ sales │
│ ---        │ ---     │ ---   │
│ date       │ str     │ i64   │
╞════════════╪═════════╪═══════╡
│ 2024-04-01 │ Store A │ 200   │
│ 2024-04-02 │ null    │ null  │
│ 2024-04-03 │ Store A │ 220   │
│ 2024-04-04 │ null    │ null  │
│ 2024-04-05 │ Store A │ 250   │
│ 2024-04-06 │ null    │ null  │
│ 2024-04-07 │ null    │ null  │
│ 2024-04-08 │ null    │ null  │
│ 2024-04-09 │ Store A │ 270   │
│ 2024-04-10 │ null    │ null  │
│ …          │ …       │ …     │
│ 2024-04-16 │ null    │ null  │
│ 2024-04-17 │ Store B │ 180   │
│ 2024-04-18 │ null    │ null  │
│ 2024-04-19 │ Store B │ 190   │
│ 2024-04-20 │ null    │ null  │
│ 2024-04-21 │ null    │ null  │
│ 2024-04-22 │ null    │ null  │
│ 2024-04-23 │ Store B │ 200   │
│ 2024-04-24 │ null    │ null  │
│ 2024-04-25 │ Store B │ 210   │
└────────────┴─────────┴───────┘
```

这会创建新行，但它们仍然包含缺失值。这些缺失值需要通过数据填充来补全。我们将在第 8 章中详细介绍如何操作。在本例中，我们将对门店进行前向填充，并对销售额进行插值。

```python
upsampled_small_sales_df.select(
    "date", pl.col("store").forward_fill(), pl.col("sales").interpolate()
)
```

```
shape: (50, 3)
┌────────────┬─────────┬───────┐
│ date       │ store   │ sales │
│ ---        │ ---     │ ---   │
│ date       │ str     │ f64   │
╞════════════╪═════════╪═══════╡
│ 2024-04-01 │ Store A │ 200.0 │
│ 2024-04-02 │ Store A │ 210.0 │
│ 2024-04-03 │ Store A │ 220.0 │
│ 2024-04-04 │ Store A │ 235.0 │
│ 2024-04-05 │ Store A │ 250.0 │
│ 2024-04-06 │ Store A │ 255.0 │
│ 2024-04-07 │ Store A │ 260.0 │
│ 2024-04-08 │ Store A │ 265.0 │
│ 2024-04-09 │ Store A │ 270.0 │
│ 2024-04-10 │ Store A │ 275.0 │
│ …          │ …       │ …     │
│ 2024-04-16 │ Store B │ 175.0 │
│ 2024-04-17 │ Store B │ 180.0 │
│ 2024-04-18 │ Store B │ 185.0 │
│ 2024-04-19 │ Store B │ 190.0 │
│ 2024-04-20 │ Store B │ 192.5 │
│ 2024-04-21 │ Store B │ 195.0 │
│ 2024-04-22 │ Store B │ 197.5 │
│ 2024-04-23 │ Store B │ 200.0 │
│ 2024-04-24 │ Store B │ 205.0 │
│ 2024-04-25 │ Store B │ 210.0 │
└────────────┴─────────┴───────┘
```



通过这种方式，你可以有效地对时间数据进行上采样，并填补缺失值，从而创建一个更细粒度的数据集。

### 要点总结

在本章中，你学习了如何对数据执行聚合操作。你了解了：

*   `GroupBy` 上下文中可用的基本聚合函数，例如 `sum()`、`mean()`、`quantile()` 和 `median()`。

*   `GroupBy.agg()` 方法中可用的高级聚合功能，它允许你将每组的列元素聚合到一个列表中，控制结果列的名称，并同时应用多个聚合函数。

*   使用 `df.over()` 表达式在 `Select` 上下文中对分组执行聚合。

*   使用 `df.group_by_dynamic()` 函数基于时间窗口创建分组。

*   使用 `df.rolling()` 函数围绕 DataFrame 中的值创建滚动聚合。

*   Polars 非常希望知道数据是否已排序，你可以使用 `df.set_sorted()` 方法来实现这一点。

*   如何使用 `df.upsample()` 方法对数据进行上采样。

在下一章中，你将学习如何使用连接和并集来组合多个 DataFrame。

### 第 14 章 连接与拼接

数据通常来自多个来源，你需要以有意义的方式将它们连接和组合起来。有多种组合 DataFrame 的方法，我们将在本章中进行介绍。

有趣的是，这正是 Polars 最初的起点。面对在 Rust 中组合两个 CSV 文件的需求，Ritchie Vink 开启了他的旅程，最终引领我们走到了今天。这给本章中的操作赋予了一种特殊的情感。

在本章中，你将学习：

*   你可以使用 `df.join()` 根据 DataFrame 中的值以及此处概述的策略来组合 DataFrame。

*   `df.join_asof()` 是一种特殊的连接，它基于另一个 DataFrame 中的最近值来连接 DataFrame。

*   如何使用 `pl.concat()`、`df.vstack()`、`df.hstack()` 和 `df.extend()` 来组合 DataFrame。

*   如何使用 `series.append()` 组合 Series。

*   所有这些方法之间的区别以及何时使用它们。

#### 连接

为了组合不同的 DataFrame，Polars 提供了 `df.join()` 方法。它接受以下参数：

`other`

要连接的 DataFrame。

`on`

当左右帧中的名称相同时，用于连接的 Series。

`left_on` 和 `right_on`

如果左右帧中的名称不同，则用于连接的 Series。

`how`

要使用的连接策略。

`suffix`

将附加到两个帧中都出现的 Series 的后缀。

`validate`

验证连接是否属于某种特定类型。

`join_nulls`

连接空值。默认情况下，空值不会被连接。

##### 连接策略

连接可以根据不同的策略进行。根据你的情况，你需要以不同的方式组合两个数据集。Polars 支持的策略有：

*   `inner`（默认）：仅保留两个 DataFrame 中都有匹配的行。

*   `left`：保留左侧 DataFrame 的所有行，以及右侧 DataFrame 中有匹配的行。

*   `right`：保留右侧 DataFrame 的所有行，以及左侧 DataFrame 中有匹配的行。

*   `full`：保留两个 DataFrame 的所有行。

*   `cross`：创建两个 DataFrame 的*笛卡尔积*。笛卡尔积来自集合论，表示两个集合元素所有可能组合的集合。你将在本节后面看到一个例子。

*   `semi`：保留左侧 DataFrame 中在右侧 DataFrame 中有匹配的所有行。

*   `anti`：保留左侧 DataFrame 中在右侧 DataFrame 中没有匹配的所有行。

在本节中，你将使用以下 DataFrame 来演示不同的连接策略：

```python
df_left = pl.DataFrame({"key": ["A", "B", "C", "D"], "value": [1, 2, 3, 4]})

df_right = pl.DataFrame({"key": ["B", "C", "D", "E"], "value": [5, 6, 7, 8]})
```

###### Inner

Polars 中的默认连接策略是 `inner` 连接。此连接策略仅保留两个 DataFrame 中都有匹配的行，丢弃任何不匹配的行。在下面的示例中，你将看到左侧帧中键为 `A` 的行以及右侧帧中键为 `E` 的行都不在结果 DataFrame 中。所有其他行都在，因为它们在两个 DataFrame 中都有匹配。

```python
df_left.join(df_right, on="key", how="inner")
```

```
shape: (3, 3)
┌─────┬───────┬─────────────┐
│ key │ value │ value_right │
│ --- │ ---   │ ---         │
│ str │ i64   │ i64         │
╞═════╪═══════╪═════════════╡
│ B   │ 2     │ 5           │
│ C   │ 3     │ 6           │
│ D   │ 4     │ 7           │
└─────┴───────┴─────────────┘
```

###### Full

`full` 连接策略保留两个 DataFrame 的所有行，并用空值填充缺失值。此外，你可以更改右侧 DataFrame 中重复名称的 Series 的默认后缀。在下面的示例中，我们将后缀更改为 `_other`。

```python
df_left.join(df_right, on="key", how="full", suffix="_other")
```

```
shape: (5, 4)
┌──────┬───────┬───────────┬─────────────┐
│ key  │ value │ key_other │ value_other │
│ ---  │ ---   │ ---       │ ---         │
│ str  │ i64   │ str       │ i64         │
╞══════╪═══════╪═══════════╪═════════════╡
│ B    │ 2     │ B         │ 5           │
│ C    │ 3     │ C         │ 6           │
│ D    │ 4     │ D         │ 7           │
│ null │ null  │ E         │ 8           │
│ A    │ 1     │ null      │ null        │
└──────┴───────┴───────────┴─────────────┘
```

###### Left

`left` 连接策略保留左侧 DataFrame 的所有行，以及右侧 DataFrame 中有匹配的行，并用空值填充缺失值。

```python
df_left.join(df_right, on="key", how="left")
```

```
shape: (4, 3)
┌─────┬───────┬─────────────┐
│ key │ value │ value_right │
│ --- │ ---   │ ---         │
│ str │ i64   │ i64         │
╞═════╪═══════╪═════════════╡
│ A   │ 1     │ null        │
│ B   │ 2     │ 5           │
│ C   │ 3     │ 6           │
│ D   │ 4     │ 7           │
└─────┴───────┴─────────────┘
```

###### Left 连接保留顺序

Left 连接保留左侧 DataFrame 的行顺序。

###### Right

`right` 连接策略是 `left` 连接的反向操作。它保留右侧 DataFrame 中的所有行，并将左侧 DataFrame 中的行与之匹配。

```python
df_left.join(df_right, on="key", how="right")
```

```
shape: (4, 3)
┌───────┬─────┬─────────────┐
│ value │ key │ value_right │
│ ---   │ --- │ ---         │
│ i64   │ str │ i64         │
╞═══════╪═════╪═════════════╡
│ 2     │ B   │ 5           │
│ 3     │ C   │ 6           │
│ 4     │ D   │ 7           │
│ null  │ E   │ 8           │
└───────┴─────┴─────────────┘
```

###### Cross

`cross` 连接策略创建两个 DataFrame 的笛卡尔积。这意味着结果 DataFrame 的长度将等于左侧 DataFrame 的长度乘以右侧 DataFrame 的长度，从而可能产生巨大的 DataFrame！此连接不需要 `on` 参数，因为所有行都将彼此连接。

```python
df_left.join(df_right, how="cross")
```

```
shape: (16, 4)
┌─────┬───────┬───────────┬─────────────┐
│ key │ value │ key_right │ value_right │
│ --- │ ---   │ ---       │ ---         │
│ str │ i64   │ str       │ i64         │
╞═════╪═══════╪═══════════╪═════════════╡
│ A   │ 1     │ B         │ 5           │
│ A   │ 1     │ C         │ 6           │
│ A   │ 1     │ D         │ 7           │
│ A   │ 1     │ E         │ 8           │
│ B   │ 2     │ B         │ 5           │
│ …   │ …     │ …         │ …           │
│ C   │ 3     │ E         │ 8           │
│ D   │ 4     │ B         │ 5           │
│ D   │ 4     │ C         │ 6           │
│ D   │ 4     │ D         │ 7           │
│ D   │ 4     │ E         │ 8           │
└─────┴───────┴───────────┴─────────────┘
```

###### Semi



`semi` 连接是一种特殊的连接方式，它不会将右侧 DataFrame 的任何数据添加到结果 DataFrame 中。相反，它只保留左侧 DataFrame 中在右侧 DataFrame 中有匹配项的行。这使得 semi 连接成为筛选左侧 DataFrame 的一种额外方式。

```
df_left.join(df_right, on="key", how="semi")
```

```
shape: (3, 2)
┌─────┬───────┐
│ key │ value │
│ --- │ ---   │
│ str │ i64   │
╞═════╪═══════╡
│ B   │ 2     │
│ C   │ 3     │
│ D   │ 4     │
└─────┴───────┘
```

###### Anti

`anti` 连接策略与 `semi` 连接相反。它只保留左侧 DataFrame 中在右侧 DataFrame 中没有匹配项的行。

```
df_left.join(df_right, on="key", how="anti")
```

```
shape: (1, 2)
┌─────┬───────┐
│ key │ value │
│ --- │ ---   │
│ str │ i64   │
╞═════╪═══════╡
│ A   │ 1     │
└─────┴───────┘
```

##### 基于多列进行连接

你可以通过向 `on` 参数传递一个 Series 名称列表，在多个 Series 上连接 DataFrame。这将基于列表中的所有 Series 进行连接。

要尝试此操作，你需要两个包含更多 Series 的 DataFrame。在此示例中，你将使用以下示例 DataFrame。在这些 DataFrame 中，你将基于 `name` 和 `city` Series 进行连接。

```
residences_left = pl.DataFrame(
    {
        "name": ["Alice", "Bob", "Charlie", "Dave"],
        "city": ["NY", "LA", "NY", "SF"],
        "age": [25, 30, 35, 40],
    }
)

departments_right = pl.DataFrame(
    {
        "name": ["Alice", "Bob", "Charlie", "Dave"],
        "city": ["NY", "LA", "NY", "Chicago"],
        "department": ["Finance", "Marketing", "Engineering", "Operations"],
    }
)

residences_left.join(departments_right, on=["name", "city"], how="inner")
```

```
shape: (3, 4)
┌─────────┬──────┬─────┬─────────────┐
│ name    │ city │ age │ department  │
│ ---     │ ---  │ --- │ ---         │
│ str     │ str  │ i64 │ str         │
╞═════════╪══════╪═════╪═════════════╡
│ Alice   │ NY   │ 25  │ Finance     │
│ Bob     │ LA   │ 30  │ Marketing   │
│ Charlie │ NY   │ 35  │ Engineering │
└─────────┴──────┴─────┴─────────────┘
```

##### 验证

连接数据后，你可以验证连接是否具有特定的*基数*。这涉及检查连接表之间关系的性质，以确保它们按照预期的关系进行连接。可以验证以下关系：

###### 多对多

*多对多连接*（`m:m`）是指左侧 DataFrame 中的多行与右侧 DataFrame 中的多行匹配。一个例子是将员工表与项目表连接。每个员工可以参与多个项目，而项目通常有多个员工参与。在 Polars 中，这是默认选项，不会进行检查。

###### 一对多

*一对多连接*（`1:m`）是指左侧 DataFrame 中的单行与右侧 DataFrame 中的多行匹配。这种关系的一个例子是将部门列表与员工列表连接。每个部门有多个员工，但每个员工只属于一个部门。Polars 会验证连接键在左侧 DataFrame 中是否唯一。

###### 多对一

*多对一连接*（`m:1`）是指左侧 DataFrame 中的多行与右侧 DataFrame 中的单行匹配。一个例子是将员工表与他们居住的城市表连接。每个员工只能居住在一个城市，但一个城市可以包含多个员工。Polars 会验证连接键在右侧 DataFrame 中是否唯一。

###### 一对一

*一对一连接*（`1:1`）是指左侧 DataFrame 中的单行与右侧 DataFrame 中的单行匹配。一个例子是将员工表与员工 ID 表连接。Polars 会验证连接键在两个 DataFrame 中是否都唯一。

要验证连接，你可以向 `join` 方法传递 `validate` 参数。该参数接受一个字符串，指定你想要验证的关系。

在下面的示例中，你将创建两个 DataFrame，包含一组员工和一组部门，并以多对一的方式连接它们。每个员工只属于一个部门，但每个部门可以有多个员工：

```
employees = pl.DataFrame(
    {
        "employee_id": [1, 2, 3, 4],
        "name": ["Alice", "Bob", "Charlie", "Dave"],
        "department_id": [10, 10, 30, 10],
    }
)

departments = pl.DataFrame(
    {
        "department_id": [10, 20, 30],
        "department_name": [
            "Information Technology",
            "Finance",
            "Human Resources",
        ],
    }
)

employees.join(departments, on="department_id", how="left", validate="m:1")
```

```
shape: (4, 4)
┌─────────────┬─────────┬───────────────┬───────────────────────┐
│ employee_id │ name    │ department_id │ department_name       │
│ ---         │ ---     │ ---           │ ---                   │
│ i64         │ str     │ i64           │ str                   │
╞═════════════╪═════════╪═══════════════╪═══════════════════════╡
│ 1           │ Alice   │ 10            │ Information Technolo… │
│ 2           │ Bob     │ 10            │ Information Technolo… │
│ 3           │ Charlie │ 30            │ Human Resources       │
│ 4           │ Dave    │ 10            │ Information Technolo… │
└─────────────┴─────────┴───────────────┴───────────────────────┘
```

一旦有多个部门共享相同的 ID，验证就会失败：

```
departments = pl.DataFrame(
    {
        "department_id": [10, 20, 10],
        "department_name": [
            "Information Technology",
            "Finance",
            "Human Resources",
        ],
    }
)

employees.join(departments, on="department_id", how="left", validate="m:1")
```

```
ComputeError: join keys did not fulfill m:1 validation
```

##### 非精确连接

连接 DataFrame 时，你可能希望基于彼此接近但不完全相同的值来连接两个数据集。一个例子是连接来自不同来源的销售数据集，其中一个系统在将销售记录写入数据库时记录时间戳，而另一个系统在付款时记录时间戳。这会导致时间戳之间存在不一致的差异，可以通过基于最接近的值连接 DataFrame 来解决。你可以使用 Polars 的 `df.join_asof()` 函数来实现这一点。

`df.join_asof()` 接受以下参数：

`other`

要连接的 DataFrame。

`on`

当左右帧中的名称相同时，用于连接的 Series。`left_on`：和 `right_on`：当左右帧中的名称不同时，用于连接的 Series。

`by`

在执行 `df.join_asof()` 之前用于连接的列。`by_left`：和 `by_right`：当左右帧中的名称不同时，在执行 `df.join_asof()` 之前用于连接的列。

`strategy`

连接时使用的策略。

`suffix`

用于在两个 DataFrame 中同名 Series 的后缀。

`tolerance`

考虑匹配的最大值差异。

`allow_parallel`

允许 Polars 并行计算到连接点的 DataFrame。默认为 `True`。

`force_parallel`

强制在连接前并行计算 DataFrame。默认为 `False`。

在深入探讨一些示例之前，你需要知道 `df.join_asof()` 仅在两个 DataFrame 都按你想要连接的 Series 排序时才有效。

让我们创建两个 DataFrame 来演示这一点：

```
df_left = pl.DataFrame({"int_id": [10, 5], "value": ["b", "a"]})

df_right = pl.DataFrame({"int_id": [4, 7, 12], "value": [1, 2, 3]})
```

如果 DataFrame 未排序，你将收到错误：

```
df_left.join_asof(df_right, on="int_id", tolerance=3)
```

```
InvalidOperationError: argument in operation 'asof_join' is not sorted, please s
ort the 'expr/series/column' first
```



在这种情况下，你可以通过调用 `sort("int_id")` 方法对 DataFrame 进行排序，使其能够运行。

```
df_left = df_left.sort("int_id")
df_right = df_right

df_left.join_asof(df_right, on="int_id")
```

```
shape: (2, 3)
┌────────┬───────┬─────────────┐
│ int_id │ value │ value_right │
│ ---    │ ---   │ ---         │
│ i64    │ str   │ i64         │
╞════════╪═══════╪═════════════╡
│ 5      │ a     │ 1           │
│ 10     │ b     │ 2           │
└────────┴───────┴─────────────┘
```

请注意，如果右侧连接的 Series 具有相同的名称，此操作也会将其丢弃。如果这不是你想要的结果，可以将 `coalesce` 设置为 `False`：

```
df_left.join_asof(
    df_right,
    on="int_id",
    coalesce=False,
)
```

```
shape: (2, 4)
┌────────┬───────┬──────────────┬─────────────┐
│ int_id │ value │ int_id_right │ value_right │
│ ---    │ ---   │ ---          │ ---         │
│ i64    │ str   │ i64          │ i64         │
╞════════╪═══════╪══════════════╪═════════════╡
│ 5      │ a     │ 4            │ 1           │
│ 10     │ b     │ 7            │ 2           │
└────────┴───────┴──────────────┴─────────────┘
```

如果 Series 一开始就不具有相同的名称，你可以使用 `left_on` 和 `right_on` 来选择两个 DataFrame 中要连接的 Series：

```
df_left.join_asof(
    df_right.rename({"int_id": "int_id_right"}),
    left_on="int_id",
    right_on="int_id_right",
)
```

```
shape: (2, 4)
┌────────┬───────┬──────────────┬─────────────┐
│ int_id │ value │ int_id_right │ value_right │
│ ---    │ ---   │ ---          │ ---         │
│ i64    │ str   │ i64          │ i64         │
╞════════╪═══════╪══════════════╪═════════════╡
│ 5      │ a     │ 4            │ 1           │
│ 10     │ b     │ 7            │ 2           │
└────────┴───────┴──────────────┴─────────────┘
```

##### 非精确连接策略

`df.join_asof()` 方法有三种连接 DataFrame 的策略：

*   `backward`（默认）：与最后一个值相等或更小的行进行连接。

*   `forward`：与第一个值相等或更大的行进行连接。

*   `nearest`：与值最接近的行进行连接。

让我们回顾一下我们的 DataFrame，以便轻松理解这些策略的行为：

```
print(df_left)
print(df_right)
```

```
shape: (2, 2)
┌────────┬───────┐
│ int_id │ value │
│ ---    │ ---   │
│ i64    │ str   │
╞════════╪═══════╡
│ 5      │ a     │
│ 10     │ b     │
└────────┴───────┘
shape: (3, 2)
┌────────┬───────┐
│ int_id │ value │
│ ---    │ ---   │
│ i64    │ i64   │
╞════════╪═══════╡
│ 4      │ 1     │
│ 7      │ 2     │
│ 12     │ 3     │
└────────┴───────┘
```

默认策略是 `backward` 策略。此策略将左侧 DataFrame 中的值与另一个 DataFrame 连接 Series 中第一个相等或更小的值进行连接，同时仍在 `tolerance` 定义的范围内。

```
df_left.join_asof(
    df_right,
    on="int_id",
    tolerance=3,
    strategy="backward",
)
```

```
shape: (2, 3)
┌────────┬───────┬─────────────┐
│ int_id │ value │ value_right │
│ ---    │ ---   │ ---         │
│ i64    │ str   │ i64         │
╞════════╪═══════╪═════════════╡
│ 5      │ a     │ 1           │
│ 10     │ b     │ 2           │
└────────┴───────┴─────────────┘
```

`forward` 策略在另一个 DataFrame 的连接 Series 中查找第一个相等或大于左侧 DataFrame 中值的值。

```
df_left.join_asof(
    df_right,
    on="int_id",
    tolerance=3,
    strategy="forward",
)
```

```
shape: (2, 3)
┌────────┬───────┬─────────────┐
│ int_id │ value │ value_right │
│ ---    │ ---   │ ---         │
│ i64    │ str   │ i64         │
╞════════╪═══════╪═════════════╡
│ 5      │ a     │ 2           │
│ 10     │ b     │ 3           │
└────────┴───────┴─────────────┘
```

最后，`nearest` 策略与值最接近的行进行连接：

```
df_left.join_asof(
    df_right,
    on="int_id",
    tolerance=3,
    strategy="nearest",
)
```

```
shape: (2, 3)
┌────────┬───────┬─────────────┐
│ int_id │ value │ value_right │
│ ---    │ ---   │ ---         │
│ i64    │ str   │ i64         │
╞════════╪═══════╪═════════════╡
│ 5      │ a     │ 1           │
│ 10     │ b     │ 3           │
└────────┴───────┴─────────────┘
```

##### 附加微调

当你设置 `tolerance` 参数时，只有当最近的匹配值落在特定范围内时，行才会被连接。你可以为数值和时间数据类型设置容差。对于时间数据类型，使用 `datetime.timedelta` 或持续时间字符串（正如我们之前在 表 13-3 中讨论的那样），例如 `"7d12h30m"`。

如果你想确保行首先只与另一个 DataFrame 中的精确匹配项连接，而不是与任何最近的匹配项连接，可以使用 `by` 关键字。同样，如果 Series 的名称不匹配，请使用 `by_left` 和 `by_right` 的组合。

现在，让我们在用例中好好利用这些参数。

##### 用例：营销活动归因

想象一下：你的任务是找出公司营销活动的效果。你收集了两个数据集：一个包含销售数据，另一个包含过去一年的营销活动：

```
campaigns = pl.scan_csv("data/campaigns.csv")
campaigns.head(1).collect()
```

```
shape: (1, 3)
┌───────────────┬─────────────────────┬──────────────┐
│ Campaign Name │ Campaign Date       │ Product Type │
│ ---           │ ---                 │ ---          │
│ str           │ str                 │ str          │
╞═══════════════╪═════════════════════╪══════════════╡
│ Launch        │ 2023-01-01 20:00:00 │ Electronics  │
└───────────────┴─────────────────────┴──────────────┘
```

```
campaigns.select(pl.col("Product Type").unique()).collect()
```

```
shape: (4, 1)
┌──────────────┐
│ Product Type │
│ ---          │
│ str          │
╞══════════════╡
│ Electronics  │
│ Furniture    │
│ Clothing     │
│ Books        │
└──────────────┘
```

```
transactions = pl.scan_csv("data/transactions.csv")
transactions.head(1).collect()
```

```
shape: (1, 3)
┌───────────────────────┬──────────────┬──────────┐
│ Sale Date             │ Product Type │ Quantity │
│ ---                   │ ---          │ ---      │
│ str                   │ str          │ i64      │
╞═══════════════════════╪══════════════╪══════════╡
│ 2023-01-01 02:00:00.… │ Books        │ 7        │
└───────────────────────┴──────────────┴──────────┘
```

你可以看到时间戳仍然是字符串数据类型。要处理此数据，你需要先将其格式化为匹配的时间数据类型。此外，由于日期不完全匹配，请使用 `join_asof` 函数连接两个 DataFrame。另外，将活动与相同产品类别的销售数据匹配，你可以通过相应设置 `by` 参数来实现。最后，活动不会永远有效。在此示例中，你可以假设一个活动有效期为 2 个月，因此将 `tolerance` 设置为 2 个月。

```
transactions = transactions.with_columns(
    pl.col("Sale Date")
    .str.to_datetime("%Y-%m-%d %H:%M:%S%.f")
    .cast(pl.Datetime("us")),
)
campaigns = campaigns.with_columns(
    pl.col("Campaign Date").str.to_datetime("%Y-%m-%d %H:%M:%S"),
)

sales_with_campaign_df = (
    transactions.sort("Sale Date")
    .join_asof(
        campaigns.sort("Campaign Date"),
        left_on="Sale Date",
        right_on="Campaign Date",
        by="Product Type",
        strategy="backward",
        tolerance="60d",
    )
    .collect()
)
sales_with_campaign_df
```



```
形状: (20_000, 5)
┌──────────────┬──────────────┬──────────┬───────────────┬───────────────┐
│ 销售日期     │ 产品类型     │ 数量     │ 活动名称      │ 活动日期      │
│ ---          │ ---          │ ---      │ ---           │ ---           │
│ datetime[μs] │ str          │ i64      │ str           │ datetime[μs]  │
╞══════════════╪══════════════╪══════════╪═══════════════╪═══════════════╡
│ 2023-01-01   │ 电子产品     │ 2        │ null          │ null          │
│ 01:26:12.…   │              │          │               │               │
│ 2023-01-01   │ 图书         │ 7        │ null          │ null          │
│ 02:00:00     │              │          │               │               │
│ 2023-01-01   │ 玩具         │ 9        │ null          │ null          │
│ 06:14:30.…   │              │          │               │               │
│ 2023-01-01   │ 服装         │ 9        │ null          │ null          │
│ 06:52:25.…   │              │          │               │               │
│ 2023-01-01   │ 图书         │ 7        │ null          │ null          │
│ 07:44:50.…   │              │          │               │               │
│ …            │ …            │ …        │ …             │ …             │
│ 2023-12-31   │ 服装         │ 10       │ null          │ null          │
│ 15:45:29.…   │              │          │               │               │
│ 2023-12-31   │ 玩具         │ 4        │ null          │ null          │
│ 18:15:09.…   │              │          │               │               │
│ 2023-12-31   │ 电子产品     │ 7        │ null          │ null          │
│ 18:33:47.…   │              │          │               │               │
│ 2023-12-31   │ 图书         │ 6        │ null          │ null          │
│ 18:37:54.…   │              │          │               │               │
│ 2023-12-31   │ 家具         │ 4        │ null          │ null          │
│ 19:41:22.…   │              │          │               │               │
└──────────────┴──────────────┴──────────┴───────────────┴───────────────┘
```

现在，如果你想了解活动是否带来了更高的平均销售数量，你可以按`产品类型`和`活动名称`对数据进行分组。这样你就可以比较有活动和无活动时销售的产品，并计算平均数量，就像在第 13 章中讨论的那样。

```python
(
    sales_with_campaign_df.group_by("Product Type", "Campaign Name")
    .agg(pl.col("Quantity").mean())
    .sort("Product Type", "Campaign Name")
)
```

```
形状: (9, 3)
┌──────────────┬───────────────┬──────────┐
│ 产品类型     │ 活动名称      │ 数量     │
│ ---          │ ---           │ ---      │
│ str          │ str           │ f64      │
╞══════════════╪═══════════════╪══════════╡
│ 图书         │ null          │ 5.527716 │
│ 服装         │ null          │ 5.433385 │
│ 服装         │ 新品上市      │ 8.200581 │
│ 电子产品     │ null          │ 5.486832 │
│ 电子产品     │ 新品发布      │ 8.080775 │
│ 电子产品     │ 季节性促销    │ 8.471406 │
│ 家具         │ null          │ 5.430222 │
│ 家具         │ 折扣活动      │ 8.191888 │
│ 玩具         │ null          │ 5.50318  │
└──────────────┴───────────────┴──────────┘
```

从这个结果我们可以看到，活动通常会带来更高的销售数量，但图书和玩具类别是例外。玩具类别从未开展过活动，这可以解释，但图书类别呢？

```python
campaigns.filter(pl.col("Product Type") == "Books").collect()
```

```
形状: (1, 3)
┌───────────────┬─────────────────────┬──────────────┐
│ 活动名称      │ 活动日期            │ 产品类型     │
│ ---           │ ---                 │ ---          │
│ str           │ datetime[μs]        │ str          │
╞═══════════════╪═════════════════════╪══════════════╡
│ 清仓促销      │ 2023-12-31 21:00:00 │ 图书         │
└───────────────┴─────────────────────┴──────────────┘
```

看起来图书类别只开展了一次活动：一次跨年夜清仓促销。让我们看看在那之后是否有任何销售：

```python
(
    transactions.filter(
        (pl.col("Product Type") == "Books")
        & (
            pl.col("Sale Date")
            > pl.lit("2023-12-31 21:00:00").str.to_datetime()
        )
    ).collect()
)
```

```
形状: (0, 3)
┌──────────────┬──────────────┬──────────┐
│ 销售日期     │ 产品类型     │ 数量     │
│ ---          │ ---          │ ---      │
│ datetime[μs] │ str          │ i64      │
╞══════════════╪══════════════╪══════════╡
└──────────────┴──────────────┴──────────┘
```

看起来在清仓促销开始后，就没有图书销售了。由于我们的`df.join_asof()`策略是`backward`（向后匹配），这个活动没有与任何值关联，这就解释了为什么它在结果中缺失。这意味着它可能带来的销售不在数据集中，使其看起来无效。

#### 不稳定的非等值连接

在撰写本文时，Polars 支持所谓的*非等值连接*。这些连接用于基于相等性以外的条件连接数据框，可以通过使用`df.join_where()`来访问。由于这些连接仍处于实验阶段，本书不会涵盖它们，但了解它们的存在是有益的。

#### 垂直和水平拼接

`df.join()`函数基于数据框中的值来组合数据框，但有时你只想将数据框相加而不考虑它们的值。通常数据框存储在内存中的不同位置。当你想组合它们时，可以做三件事：

*   通过将数据复制到新位置来在新数据框中组合数据。

*   让新数据框指向数据存储的位置。

*   将第二个数据框的数据复制到第一个数据框的数据后面。

第一种方法是将数据复制到新位置。这是`pl.concat()`的默认行为。此函数接受一个数据框、惰性数据框或序列的列表，并可以垂直、水平或对角线拼接它们。组合帧后，它会重新分块结果数据框，将数据复制到新位置并合并为一个块。这保证了后续查询的最佳性能。

如第 18 章所述，*重新分块*将数据复制到内存中的新位置，使其再次连续。这提高了查询性能，并且在结果数据框被多次查询时特别有用。

`pl.concat()`有以下关键字参数：

`items`

要拼接的数据框、惰性数据框或序列的列表。

`how`

组合这些项目的策略。

`rechunk`

是否重新分块结果数据框。默认为`True`。

`parallel`

确定惰性数据框是否应并行计算。默认为`True`。

你可以选择以下拼接策略：

*   `vertical`（默认）：垂直拼接项目。这应用多个`df.vstack()`操作。如果数据框的序列不匹配（包括数据类型），它将失败。

*   `vertical_relaxed`：垂直拼接项目，并且如果类型不匹配，还会将序列强制转换为*超类型*。如果数据框的序列名称不匹配，它将失败，并且忽略其数据类型。

*   `horizontal`：水平拼接项目。如果长度不匹配，则用`null`填充。

*   `diagonal`：通过创建其序列的并集来组合项目。用`null`填充缺失值。

*   `diagonal_relaxed`：与`diagonal`相同，并且如果类型不匹配，还会将序列强制转换为*超类型*。

*   `align`：以智能方式水平组合帧。它基于两个数据框中都可用的序列中的值对齐行。缺失值用`null`填充。

##### 垂直



###### 数据帧连接策略

###### 垂直连接

第一种策略是*`vertical`连接*。这是`pl.concat()`的默认策略。它将数据帧垂直组合，即数据帧的行相互堆叠。其工作原理如图 14-1 所示。

![ppdg 1401](img/ppdg_1401.png)

###### 图 14-1\. 垂直连接

```python
df1 = pl.DataFrame(
    {
        "id": [1, 2, 3],
        "value": ["a", "b", "c"],
    }
)
df2 = pl.DataFrame(
    {
        "id": [4, 5],
        "value": ["d", "e"],
    }
)
pl.concat([df1, df2], how="vertical")
```

```
shape: (5, 2)
┌─────┬───────┐
│ id  │ value │
│ --- │ ---   │
│ i64 │ str   │
╞═════╪═══════╡
│ 1   │ a     │
│ 2   │ b     │
│ 3   │ c     │
│ 4   │ d     │
│ 5   │ e     │
└─────┴───────┘
```

##### 水平连接

第二种策略是*`horizontal`连接*。此策略将数据帧水平组合，即数据帧的序列相互并排堆叠。当数据帧的长度不匹配时，结果数据帧将用`null`值填充。列名不能相同，如果相同，操作将失败。你可以通过在连接前重命名序列来规避此问题。其工作原理如图 14-2 所示。

![ppdg 1402](img/ppdg_1402.png)

###### 图 14-2\. 水平连接

```python
df1 = pl.DataFrame(
    {
        "id": [1, 2, 3],
        "value": ["a", "b", "c"],
    }
)
df2 = pl.DataFrame(
    {
        "value2": ["x", "y"],
    }
)
pl.concat([df1, df2], how="horizontal")
```

```
shape: (3, 3)
┌─────┬───────┬────────┐
│ id  │ value │ value2 │
│ --- │ ---   │ ---    │
│ i64 │ str   │ str    │
╞═════╪═══════╪════════╡
│ 1   │ a     │ x      │
│ 2   │ b     │ y      │
│ 3   │ c     │ null   │
└─────┴───────┴────────┘
```

##### 对角线连接

第三种策略是*`diagonal`连接*。此策略通过创建序列的并集来组合数据帧。数据帧中缺失的任何序列值将用`null`值填充。其工作原理如图 14-3 所示。

![ppdg 1403](img/ppdg_1403.png)

###### 图 14-3\. 对角线连接

```python
df1 = pl.DataFrame(
    {
        "id": [1, 2, 3],
        "value": ["a", "b", "c"],
    }
)
df2 = pl.DataFrame(
    {
        "value": ["d", "e"],
        "value2": ["x", "y"],
    }
)
pl.concat([df1, df2], how="diagonal")
```

```
shape: (5, 3)
┌──────┬───────┬────────┐
│ id   │ value │ value2 │
│ ---  │ ---   │ ---    │
│ i64  │ str   │ str    │
╞══════╪═══════╪════════╡
│ 1    │ a     │ null   │
│ 2    │ b     │ null   │
│ 3    │ c     │ null   │
│ null │ d     │ x      │
│ null │ e     │ y      │
└──────┴───────┴────────┘
```

##### 对齐连接

第四种也是最后一种策略是*`align`连接*。此策略并非简单地将行或序列拼接在一起。相反，它在两个数据帧都可用的序列中查找匹配值，并根据这些值对齐行，如图 14-4 所示。

![ppdg 1404](img/ppdg_1404.png)

###### 图 14-4\. 对齐连接

```python
df1 = pl.DataFrame(
    {
        "id": [1, 2, 3],
        "value": ["a", "b", "c"],
    }
)
df2 = pl.DataFrame(
    {
        "value": ["a", "c", "d"],
        "value2": ["x", "y", "z"],
    }
)
pl.concat([df1, df2], how="align")
```

```
shape: (4, 3)
┌──────┬───────┬────────┐
│ id   │ value │ value2 │
│ ---  │ ---   │ ---    │
│ i64  │ str   │ str    │
╞══════╪═══════╪════════╡
│ 1    │ a     │ x      │
│ 2    │ b     │ null   │
│ 3    │ c     │ y      │
│ null │ d     │ z      │
└──────┴───────┴────────┘
```

对齐策略基于`pl.align_frames()`函数。此函数允许你选择一个序列，并根据该序列中的值对齐一组数据帧的行。如果某个值在其中一个数据帧中缺失，结果数据帧在该行将有一个`null`值。如果值出现多次，将创建行的笛卡尔积。函数返回相同的数据帧，但它们的行已相互对齐。

`pl.align_frames()`的关键字如下：

`*frames`

你想要相互对齐的数据帧。

`*on`

用于对齐数据帧的序列。

`how`

用于确定结果值的连接策略。默认值为`full`。

`select`

从结果数据帧中选择的列及其顺序。

`descending`

是否按降序对结果数据帧排序。这也可以是一个与`on`中提供的序列长度匹配的布尔值列表。

```python
df1 = pl.DataFrame(
    {
        "id": [1, 2, 2],
        "value": ["a", "c", "b"],
    }
)
df2 = pl.DataFrame(
    {
        "id": [2, 2],
        "value": ["x", "y"],
    }
)
pl.align_frames(df1, df2, on="id")
```

```
[shape: (5, 2)
 ┌─────┬───────┐
 │ id  │ value │
 │ --- │ ---   │
 │ i64 │ str   │
 ╞═════╪═══════╡
 │ 1   │ a     │
 │ 2   │ c     │
 │ 2   │ c     │
 │ 2   │ b     │
 │ 2   │ b     │
 └─────┴───────┘,
 shape: (5, 2)
 ┌─────┬───────┐
 │ id  │ value │
 │ --- │ ---   │
 │ i64 │ str   │
 ╞═════╪═══════╡
 │ 1   │ null  │
 │ 2   │ x     │
 │ 2   │ y     │
 │ 2   │ x     │
 │ 2   │ y     │
 └─────┴───────┘]
```

请注意，在缺少 ID“1”的第二个数据帧中，该值被填充为`null`。此外，由于两个数据帧都有两次 ID“2”，结果数据帧将包含具有该值的行的笛卡尔积。

##### 宽松模式

此外，`vertical`、`horizontal`和`diagonal`策略各自都有一个`relaxed`版本。这意味着如果两个数据帧中同名序列的类型不匹配，序列将被强制转换为*超类型*。例如，包含整数和浮点数的序列将被强制转换为浮点数序列，包含整数和字符串的序列将被强制转换为字符串序列。当你想要连接具有相同序列但不同数据类型的数据帧时，这很有用。

下面的示例显示了当你尝试连接两个具有相同序列但不同数据类型的数据帧时会发生什么：

```python
df1 = pl.DataFrame(
    {
        "id": [1, 2, 3],
        "value": ["a", "b", "c"],
    }
)
df2 = pl.DataFrame(
    {
        "id": [4.0, 5.0],
        "value": [1, 2],
    }
)
pl.concat([df1, df2], how="vertical")
```

```
SchemaError: type Float64 is incompatible with expected type Int64
```

没错，你会得到一个错误。当你使用`vertical_relaxed`策略时，连接将成功：

```python
pl.concat([df1, df2], how="vertical_relaxed")
```

```
shape: (5, 2)
┌─────┬───────┐
│ id  │ value │
│ --- │ ---   │
│ f64 │ str   │
╞═════╪═══════╡
│ 1.0 │ a     │
│ 2.0 │ b     │
│ 3.0 │ c     │
│ 4.0 │ 1     │
│ 5.0 │ 2     │
└─────┴───────┘
```

##### 堆叠操作

`df.vstack()`和`df.hstack()`函数使用组合数据帧的第二种方式。（序列有一个类似的函数，称为`Series.append()`。）它们组合两个数据帧，而不移动内存中的数据。相反，它们创建一个新的数据帧或序列，其中包含多个可能位于内存不同部分的块。这使得堆叠操作很快，但缺点是查询可能较慢，因为必须从内存中的多个位置读取数据。`pl.concat()`的`vertical`策略使用`df.vstack()`操作，但也可以单独调用它。`pl.concat()`允许你重新分块结果数据帧以防止这种性能损失，而`df.vstack()`则不允许。

当你一个接一个地附加多个数据帧时，这些是首选方法。请注意，堆叠操作仅适用于数据帧，不适用于惰性数据帧，因为它们需要组合现有块。

`df.vstack()`要求宽度、序列名称及其数据类型匹配。



```
df1 = pl.DataFrame(
    {
        "id": [1, 2],
        "value": ["a", "b"],
    }
)
df2 = pl.DataFrame(
    {
        "id": [3, 4],
        "value": ["c", "d"],
    }
)
df1.vstack(df2)
```

```
shape: (4, 2)
┌─────┬───────┐
│ id  │ value │
│ --- │ ---   │
│ i64 │ str   │
╞═════╪═══════╡
│ 1   │ a     │
│ 2   │ b     │
│ 3   │ c     │
│ 4   │ d     │
└─────┴───────┘
```

与 `df.vstack()` 类似，`df.hstack()` 用于水平组合数据框。此操作要求数据框的高度必须匹配。

```
df1 = pl.DataFrame(
    {
        "id": [1, 2],
        "value": ["a", "b"],
    }
)
df2 = pl.DataFrame(
    {
        "value2": ["x", "y"],
    }
)
df1.hstack(df2)
```

```
shape: (2, 3)
┌─────┬───────┬────────┐
│ id  │ value │ value2 │
│ --- │ ---   │ ---    │
│ i64 │ str   │ str    │
╞═════╪═══════╪════════╡
│ 1   │ a     │ x      │
│ 2   │ b     │ y      │
└─────┴───────┴────────┘
```

##### 追加

对于序列，你可以使用 `series.append()`。这会保留第一个序列的名称。

```
s1 = pl.Series("a", [1, 2])
s2 = pl.Series("b", [3, 4])
s1.append(s2)
```

```
shape: (4,)
Series: 'a' [i64]
[
	1
	2
	3
	4
]
```

##### 扩展

组合数据框的第三种方式是 `df.extend()`。当原始数据框后面有足够的可用内存空间时，`df.extend()` 会将第二个数据框的数据复制到第一个数据框的后面。这消除了将数据复制到新位置的需要，因此可能更快，并且仍然保持数据在内存中连续。当你想将一个较小的数据框添加到一个较大的数据框时，这种方法效果最佳。

```
df1 = pl.DataFrame(
    {
        "id": [1, 2],
        "value": ["a", "b"],
    }
)
df2 = pl.DataFrame(
    {
        "id": [3, 4],
        "value": ["c", "d"],
    }
)
df1.extend(df2)
```

```
shape: (4, 2)
┌─────┬───────┐
│ id  │ value │
│ --- │ ---   │
│ i64 │ str   │
╞═════╪═══════╡
│ 1   │ a     │
│ 2   │ b     │
│ 3   │ c     │
│ 4   │ d     │
└─────┴───────┘
```

##### 你确定吗？

请注意，`df.extend()` 会就地修改数据框！这是 Polars 中少数几个就地操作之一。它确实也会返回结果数据框，但这只是为了方便。

### 要点总结

在本章中，你学习了如何组合数据框。你已经学会了如何：

*   使用 `df.join()` 组合键序列完全匹配的数据框。你可以通过 `tolerance` 和 `by` 参数以及选择合适的策略来微调连接。

*   使用 `df.join_asof()` 按最近值组合数据框中的数值或时间序列。

*   如果数据框具有匹配的序列，使用 `pl.concat()` 或 `df.vstack()` 垂直追加数据框。

*   使用 `pl.concat()` 和 `df.hstack()` 组合行数匹配的数据框。

*   使用 `df.extend()` 高效地就地追加数据框的行。

*   使用 `series.append()` 追加序列。

在下一章中，我们将探讨重塑数据框，当你想改变数据的结构时，这非常有用。

### 第 15 章. 重塑

在上一章中，我们专注于聚合数据以创建信息丰富的摘要。然而，如果数据形状不适合执行这些聚合，你应该怎么办？重塑数据是数据分析过程中的一个关键步骤。

在本章中，你将学习：

*   如何重塑数据以使其更适合分析。

*   如何改变数据的维度以使其更适合分析、提高计算性能或为可视化做准备。

*   如何使用 Polars 提供的各种方法，例如 `df.pivot()`、`df.unpivot()`、`df.transpose()`、`df.explode()` 和 `df.partition_by()`。

#### 宽格式与长格式数据框

宽格式数据框有许多列和很少的行。其思想是每一行包含一个标识符列，数据分布在许多列上。当每个观测有多个测量值时，通常使用这种格式。宽格式数据的一个例子如下：

```
grades_wide = pl.DataFrame(
    {
        "student": ["Jeroen", "Thijs", "Ritchie"],
        "math": [85, 78, 92],
        "science": [90, 82, 85],
        "history": [88, 80, 87],
    }
)

grades_wide
```

```
shape: (3, 4)
┌─────────┬──────┬─────────┬─────────┐
│ student │ math │ science │ history │
│ ---     │ ---  │ ---     │ ---     │
│ str     │ i64  │ i64     │ i64     │
╞═════════╪══════╪═════════╪═════════╡
│ Jeroen  │ 85   │ 90      │ 88      │
│ Thijs   │ 78   │ 82      │ 80      │
│ Ritchie │ 92   │ 85      │ 87      │
└─────────┴──────┴─────────┴─────────┘
```

这个数据框有三列，科目作为列名。

宽格式数据框有许多列，而长格式数据框则列少行多。长格式数据框不是每行有多个值和变量，而是有多行，每行包含一个变量及其对应的值。上述示例的长格式如下所示：

```
grades_long = pl.DataFrame(
    {
        "student": [
            "Jeroen",
            "Jeroen",
            "Jeroen",
            "Thijs",
            "Thijs",
            "Thijs",
            "Ritchie",
            "Ritchie",
            "Ritchie",
        ],
        "subject": [
            "Math",
            "Science",
            "History",
            "Math",
            "Science",
            "History",
            "Math",
            "Science",
            "History",
        ],
        "grade": [85, 90, 88, 78, 82, 80, 92, 85, 87],
    }
)

grades_long
```

```
shape: (9, 3)
┌─────────┬─────────┬───────┐
│ student │ subject │ grade │
│ ---     │ ---     │ ---   │
│ str     │ str     │ i64   │
╞═════════╪═════════╪═══════╡
│ Jeroen  │ Math    │ 85    │
│ Jeroen  │ Science │ 90    │
│ Jeroen  │ History │ 88    │
│ Thijs   │ Math    │ 78    │
│ Thijs   │ Science │ 82    │
│ Thijs   │ History │ 80    │
│ Ritchie │ Math    │ 92    │
│ Ritchie │ Science │ 85    │
│ Ritchie │ History │ 87    │
└─────────┴─────────┴───────┘
```

这种格式使得数据框的每一行只包含一个观测值。

所使用的格式对内存使用和计算性能的影响是显著的。由于 Polars 使用列式存储格式，长格式数据框在内存使用和计算效率方面往往更高效。

#### 整洁数据

Hadley Wickham 在他 2014 年的论文《整洁数据》中描述了数据的不同格式。他是一位统计学家，以其在 R 编程语言和“tidyverse”方面的工作而闻名，后者是 R 中用于处理和可视化数据的一套流行包。与此相关，他在 2014 年写了一篇题为《整洁数据》的论文，其中介绍了宽格式和长格式数据框的概念。这些概念至今仍在数据科学界广泛用于描述数据框的形状，我们在本章中也使用了它们。

除了数据的形状，Wickham 还引入了 *整洁数据* 这个术语。

有三条相互关联的规则使数据集变得整洁：

1.  每个变量必须有自己的列。

2.  每个观测必须有自己的行。

3.  每个值必须有自己的单元格。

图 15-1 直观地展示了这些规则。

![ppdg 1501](img/ppdg_1501.png)

##### 图 15-1. 遵循这三条规则的数据集示例，使其成为整洁数据

在关于成绩的示例中，宽格式示例被认为是不整洁的，因为每个科目都有自己的列，而实际上 `science`、`history` 和 `math` 是变量“subject”的值。长格式示例的不同之处在于它符合第一条规则。这就是为什么长格式示例被认为是“整洁”的。

#### 透视为宽格式数据框

如果你想从长格式转换为宽格式数据框，可以使用 `df.pivot()` 方法。`df.pivot()` 方法接受如 表 15-1 所示的参数。

表 15-1. `df.pivot()` 方法的参数

| 参数 | 描述 |

| --- | --- |



##### 透视

| `index` | 用作行标识符的列。 |
| `columns` | 包含将成为列名内容的列。 |
| `values` | 包含最终将出现在单元格中的值的列。 |
| `aggregate_function` | 如果单个单元格有多个值，则用于聚合值的函数。如果留空，当单个单元格有多个值时，该函数将抛出错误。 |
| `maintain_order` | 对分组键进行排序，以使结果可预测。 |
| `sort_columns` | 按名称对 `columns` 的转置值（也是转置后的列）进行排序。默认按其在 DataFrame 中出现的顺序排序。 |
| `separator` | 在生成的列名中用作分隔符的字符串。 |

让我们通过一个例子来分解说明。你需要存储一组学生的成绩。随着成绩逐一录入，你将它们存储在一个长格式的 DataFrame 中：

```python
grades = pl.DataFrame(
    {
        "student": [
            "Jeroen",
            "Jeroen",
            "Jeroen",
            "Thijs",
            "Thijs",
            "Thijs",
            "Ritchie",
            "Ritchie",
            "Ritchie",
        ],
        "subject": [
            "Math",
            "Science",
            "History",
            "Math",
            "Science",
            "History",
            "Math",
            "Science",
            "History",
        ],
        "grade": [85, 90, 88, 78, 82, 80, 92, 85, 87],
    }
)

grades
```

```
shape: (9, 3)
┌─────────┬─────────┬───────┐
│ student │ subject │ grade │
│ ---     │ ---     │ ---   │
│ str     │ str     │ i64   │
╞═════════╪═════════╪═══════╡
│ Jeroen  │ Math    │ 85    │
│ Jeroen  │ Science │ 90    │
│ Jeroen  │ History │ 88    │
│ Thijs   │ Math    │ 78    │
│ Thijs   │ Science │ 82    │
│ Thijs   │ History │ 80    │
│ Ritchie │ Math    │ 92    │
│ Ritchie │ Science │ 85    │
│ Ritchie │ History │ 87    │
└─────────┴─────────┴───────┘
```

很整洁。现在，在发放学生成绩单时，你希望为每个学生创建一行。你可以通过对 `subject` 列进行透视来实现：

```python
grades.pivot(index="student", on="subject", values="grade")
```

```
shape: (3, 4)
┌─────────┬──────┬─────────┬─────────┐
│ student │ Math │ Science │ History │
│ ---     │ ---  │ ---     │ ---     │
│ str     │ i64  │ i64     │ i64     │
╞═════════╪══════╪═════════╪═════════╡
│ Jeroen  │ 85   │ 90      │ 88      │
│ Thijs   │ 78   │ 82      │ 80      │
│ Ritchie │ 92   │ 85      │ 87      │
└─────────┴──────┴─────────┴─────────┘
```

你可以看到，你如何将数据转换为一个宽格式的 DataFrame，其中学生姓名作为索引，科目作为列。

实际上，学生不止获得一个成绩，而是多个成绩。这意味着你需要聚合成绩。幸运的是，`df.pivot()` 方法可以为我们处理这个问题。^(1)

默认情况下，`df.pivot()` 方法不会聚合，并且在存在多个值时会抛出错误。在我们的例子中没有发生这种情况，因为所有值都是唯一的。你可以通过传递 `aggregate_function` 参数并指定所需聚合函数的名称（作为字符串）来更改此行为。你可以从以下聚合函数中选择：`min`、`max`、`first`、`last`、`sum`、`mean`、`median` 和 `len`。在我们的例子中，要计算平均成绩，你可以使用 `mean` 聚合函数。首先，让我们创建一个每个学生有多个成绩的 DataFrame：

```python
multiple_grades = pl.DataFrame(
    {
        "student": [
            "Jeroen",
            "Jeroen",
            "Jeroen",
            "Jeroen",
            "Jeroen",
            "Jeroen",
            "Thijs",
            "Thijs",
            "Thijs",
            "Thijs",
            "Thijs",
            "Thijs",
        ],
        "subject": [
            "Math",
            "Math",
            "Math",
            "Science",
            "Science",
            "Science",
            "Math",
            "Math",
            "Math",
            "Science",
            "Science",
            "Science",
        ],
        "grade": [85, 88, 85, 60, 66, 63, 51, 79, 62, 82, 85, 82],
    }
)

multiple_grades
```

```
shape: (9, 3)
┌─────────┬─────────┬───────┐
│ student │ subject │ grade │
│ ---     │ ---     │ ---   │
│ str     │ str     │ i64   │
╞═════════╪═════════╪═══════╡
│ Jeroen  │ Math    │ 85    │
│ Jeroen  │ Science │ 90    │
│ Jeroen  │ History │ 88    │
│ Thijs   │ Math    │ 78    │
│ Thijs   │ Science │ 82    │
│ Thijs   │ History │ 80    │
│ Ritchie │ Math    │ 92    │
│ Ritchie │ Science │ 85    │
│ Ritchie │ History │ 87    │
└─────────┴─────────┴───────┘
```

现在你可以透视 DataFrame 来计算每个学生的平均成绩：

```python
multiple_grades.pivot(
    index="student", on="subject", values="grade", aggregate_function="mean"
)
```

```
shape: (2, 3)
┌─────────┬──────┬─────────┐
│ student │ Math │ Science │
│ ---     │ ---  │ ---     │
│ str     │ f64  │ f64     │
╞═════════╪══════╪═════════╡
│ Jeroen  │ 86.0 │ 63.0    │
│ Thijs   │ 64.0 │ 83.0    │
└─────────┴──────┴─────────┘
```

除了这个标准聚合函数列表之外，你还可以通过表达式传递自定义聚合函数。通过创建一个可以对列表元素运行的表达式，例如 `pl.col(…).list.eval(<your_expression>)`，你可以利用扩展的灵活性。例如，你可以计算最高分和最低分之间的差值，以显示学生成绩的稳定性：

```python
multiple_grades.pivot(
    index="student",
    on="subject",
    values="grade",
    aggregate_function=pl.element().max() - pl.element().min(),
)
```

```
shape: (2, 3)
┌─────────┬──────┬─────────┐
│ student │ Math │ Science │
│ ---     │ ---  │ ---     │
│ str     │ i64  │ i64     │
╞═════════╪══════╪═════════╡
│ Jeroen  │ 3    │ 6       │
│ Thijs   │ 28   │ 3       │
└─────────┴──────┴─────────┘
```

在这里你可以看到，Thijs 在数学上的最高分和最低分之间的差异比 Jeroen 大得多。在我们的用例中，你可以用这个结果去联系 Thijs 的导师，确保 Thijs 没事，因为他似乎在某次考试中失手了。

##### 惰性透视

在执行透视操作时，Polars 需要知道 DataFrame 中有哪些值，以便将它们透视成列。这意味着在 LazyFrame 中，由于数据尚未加载，你无法使用透视操作。

然而，有一个变通方法。如果你提前知道 LazyFrame 中将存在哪些列，你可以像这样透视 LazyFrame：

```python
lf = pl.LazyFrame(
    {
        "col1": ["a", "a", "a", "b", "b", "b"],
        "col2": ["x", "x", "x", "x", "y", "y"],
        "col3": [6, 7, 3, 2, 5, 7],
    }
)

index = pl.col("col1")
on = pl.col("col2")
values = pl.col("col3")
unique_column_values = ["x", "y"]
aggregate_function = lambda col: col.tanh().mean()

lf.group_by(index).agg(
    aggregate_function(values.filter(on == value)).alias(value)
    for value in unique_column_values
).collect()
```

```
shape: (2, 3)
┌──────┬──────────┬──────────┐
│ col1 │ x        │ y        │
│ ---  │ ---      │ ---      │
│ str  │ f64      │ f64      │
╞══════╪══════════╪══════════╡
│ a    │ 0.998347 │ null     │
│ b    │ 0.964028 │ 0.999954 │
└──────┴──────────┴──────────┘
```

#### 逆透视为长格式 DataFrame

如果你想从宽格式转换为长格式的 DataFrame，可以使用 `df.unpivot()` 函数。`df.unpivot()` 函数接受 表 15-2 中所示的参数。

表 15-2\. `df.unpivot()` 函数的参数

| `id_vars` | 用作行标识符的列。这些列将在结果帧中保留为列。 |
| --- | --- |
| `value_vars` | 要逆透视的列。如果未指定，则使用未在 `id_vars` 中设置的所有列。 |
| `variable_name` | 结果列的名称，该列将包含被逆透视的列的名称。 |



##### 逆透视

| `value_name` | 结果列的名称，该列包含被逆透视的列的值。 |

当同时提供了 `id_vars` 和 `value_vars` 时，不属于这两者中的任何一列的列将从结果中移除。

让我们用一个例子来说明。我们采用上一节示例中的宽格式成绩单设置。每个学生都有一行，包含他们的数学、科学和历史成绩。

```
grades_wide = pl.DataFrame(
    {
        "student": ["Jeroen", "Thijs", "Ritchie"],
        "math": [85, 78, 92],
        "science": [90, 82, 85],
        "history": [88, 80, 87],
    }
)

grades_wide
```

```
shape: (3, 4)
┌─────────┬──────┬─────────┬─────────┐
│ student │ math │ science │ history │
│ ---     │ ---  │ ---     │ ---     │
│ str     │ i64  │ i64     │ i64     │
╞═════════╪══════╪═════════╪═════════╡
│ Jeroen  │ 85   │ 90      │ 88      │
│ Thijs   │ 78   │ 82      │ 80      │
│ Ritchie │ 92   │ 85      │ 87      │
└─────────┴──────┴─────────┴─────────┘
```

你可以逆透视这个 DataFrame，得到一个长格式的 DataFrame，每个学生每个科目一行：

```
grades_wide.unpivot(
    index=["student"],
    on=["math", "science", "history"],
    variable_name="subject",
    value_name="grade",
)
```

```
shape: (9, 3)
┌─────────┬─────────┬───────┐
│ student │ subject │ grade │
│ ---     │ ---     │ ---   │
│ str     │ str     │ i64   │
╞═════════╪═════════╪═══════╡
│ Jeroen  │ math    │ 85    │
│ Thijs   │ math    │ 78    │
│ Ritchie │ math    │ 92    │
│ Jeroen  │ science │ 90    │
│ Thijs   │ science │ 82    │
│ Ritchie │ science │ 85    │
│ Jeroen  │ history │ 88    │
│ Thijs   │ history │ 80    │
│ Ritchie │ history │ 87    │
└─────────┴─────────┴───────┘
```

这里，我们通过 `student` 列来标识结果框中的行，该列包含学生姓名。所有包含将成为返回框中值的列是包含科目的列（数学、科学和历史）。我们将包含这些科目的列称为 `variable_name` 列，我们将其命名为 `subject`，而 `value_name` 将存储在 `grade` 列中。

```
df = pl.DataFrame(
    {
        "student": ["Jeroen", "Thijs", "Ritchie", "Jeroen", "Thijs", "Ritchie"],
        "class": [
            "Math101",
            "Math101",
            "Math101",
            "Math102",
            "Math102",
            "Math102",
        ],
        "age": [20, 21, 22, 20, 21, 22],
        "semester": ["Fall", "Fall", "Fall", "Spring", "Spring", "Spring"],
        "math": [85, 78, 92, 88, 79, 95],
        "science": [90, 82, 85, 92, 81, 87],
        "history": [88, 80, 87, 85, 82, 89],
    }
)
df
```

```
shape: (6, 7)
┌─────────┬─────────┬─────┬──────────┬──────┬─────────┬─────────┐
│ student │ class   │ age │ semester │ math │ science │ history │
│ ---     │ ---     │ --- │ ---      │ ---  │ ---     │ ---     │
│ str     │ str     │ i64 │ str      │ i64  │ i64     │ i64     │
╞═════════╪═════════╪═════╪══════════╪══════╪═════════╪═════════╡
│ Jeroen  │ Math101 │ 20  │ Fall     │ 85   │ 90      │ 88      │
│ Thijs   │ Math101 │ 21  │ Fall     │ 78   │ 82      │ 80      │
│ Ritchie │ Math101 │ 22  │ Fall     │ 92   │ 85      │ 87      │
│ Jeroen  │ Math102 │ 20  │ Spring   │ 88   │ 92      │ 85      │
│ Thijs   │ Math102 │ 21  │ Spring   │ 79   │ 81      │ 82      │
│ Ritchie │ Math102 │ 22  │ Spring   │ 95   │ 87      │ 89      │
└─────────┴─────────┴─────┴──────────┴──────┴─────────┴─────────┘
```

```
df.unpivot(
    index=["student", "class", "age", "semester"],
    on=["math", "science", "history"],
    variable_name="subject",
    value_name="grade",
)
```

```
shape: (18, 6)
┌─────────┬─────────┬─────┬──────────┬─────────┬───────┐
│ student │ class   │ age │ semester │ subject │ grade │
│ ---     │ ---     │ --- │ ---      │ ---     │ ---   │
│ str     │ str     │ i64 │ str      │ str     │ i64   │
╞═════════╪═════════╪═════╪══════════╪═════════╪═══════╡
│ Jeroen  │ Math101 │ 20  │ Fall     │ math    │ 85    │
│ Thijs   │ Math101 │ 21  │ Fall     │ math    │ 78    │
│ Ritchie │ Math101 │ 22  │ Fall     │ math    │ 92    │
│ Jeroen  │ Math102 │ 20  │ Spring   │ math    │ 88    │
│ Thijs   │ Math102 │ 21  │ Spring   │ math    │ 79    │
│ Ritchie │ Math102 │ 22  │ Spring   │ math    │ 95    │
│ Jeroen  │ Math101 │ 20  │ Fall     │ science │ 90    │
│ Thijs   │ Math101 │ 21  │ Fall     │ science │ 82    │
│ Ritchie │ Math101 │ 22  │ Fall     │ science │ 85    │
│ Jeroen  │ Math102 │ 20  │ Spring   │ science │ 92    │
│ Thijs   │ Math102 │ 21  │ Spring   │ science │ 81    │
│ Ritchie │ Math102 │ 22  │ Spring   │ science │ 87    │
│ Jeroen  │ Math101 │ 20  │ Fall     │ history │ 88    │
│ Thijs   │ Math101 │ 21  │ Fall     │ history │ 80    │
│ Ritchie │ Math101 │ 22  │ Fall     │ history │ 87    │
│ Jeroen  │ Math102 │ 20  │ Spring   │ history │ 85    │
│ Thijs   │ Math102 │ 21  │ Spring   │ history │ 82    │
│ Ritchie │ Math102 │ 22  │ Spring   │ history │ 89    │
└─────────┴─────────┴─────┴──────────┴─────────┴───────┘
```

#### 转置

如果你想将所有列对角线翻转成行，而不保留某些列作为标识符，可以使用 `df.transpose()` 方法。`df.transpose()` 方法仅适用于 DataFrame，并接受 表 15-3 中所示的参数。

表 15-3\. `df.transpose()` 方法的参数

| `include_header` | 是否将列名设置为结果 DataFrame 中的第一列。 |

| --- | --- |

| `header_name` | 如果 `include_header` 设置为 `True`，这将是包含原始列名的列的名称。默认为 `column`。 |

| `column_names` | 你可以传递一个列名列表（或其他可迭代对象），这些列名将用作结果 DataFrame 中的列名。 |

是时候举个例子了。我们采用上一节的宽格式 DataFrame：

```
grades_wide = pl.DataFrame(
    {
        "student": ["Jeroen", "Thijs", "Ritchie"],
        "math": [85, 78, 92],
        "science": [90, 82, 85],
        "history": [88, 80, 87],
    }
)

grades_wide
```

```
shape: (3, 4)
┌─────────┬──────┬─────────┬─────────┐
│ student │ math │ science │ history │
│ ---     │ ---  │ ---     │ ---     │
│ str     │ i64  │ i64     │ i64     │
╞═════════╪══════╪═════════╪═════════╡
│ Jeroen  │ 85   │ 90      │ 88      │
│ Thijs   │ 78   │ 82      │ 80      │
│ Ritchie │ 92   │ 85      │ 87      │
└─────────┴──────┴─────────┴─────────┘
```

现在让我们对角线翻转这个框：

```
report_columns = (f"report_{i + 1}" for i, _ in enumerate(df.columns))  

grades_wide.transpose(
    include_header=True,
    header_name="original_headers",
    column_names=report_columns,
)
```

![1](img/#ch15.xhtml_co_python_polars__the_definitive_guide_CO67-1)

由于列不能有相同的名称，我们生成一个列名列表，以索引号作为后缀。

```
shape: (4, 4)
┌──────────────────┬──────────┬──────────┬──────────┐
│ original_headers │ report_1 │ report_2 │ report_3 │
│ ---              │ ---      │ ---      │ ---      │
│ str              │ str      │ str      │ str      │
╞══════════════════╪══════════╪══════════╪══════════╡
│ student          │ Jeroen   │ Thijs    │ Ritchie  │
│ math             │ 85       │ 78       │ 92       │
│ science          │ 90       │ 82       │ 85       │
│ history          │ 88       │ 80       │ 87       │
└──────────────────┴──────────┴──────────┴──────────┘
```

所有列现在都变成了行，原始列名存储在 `original_headers` 列中！

#### 展开



当你的列中包含`List`或`Array`时，它既不是我们之前讨论过的宽格式，也不是长格式。如果你想将这些嵌套值解包成长格式，可以使用`df.explode()`方法。这个方法并非真的“炸开”数据，而是安全地为嵌套列中的每个值创建一行，并复制其他列的值。`df.explode()`接受的唯一参数是需要解包成独立行的列。我们继续使用学生示例，列出某一科目的分数。

```python
grades_nested = pl.DataFrame(
    {
        "student": ["Jeroen", "Thijs", "Ritchie"],
        "math": [[85, 90, 88], [78, 82, 80], [92, 85, 87]],
    }
)

grades_nested
```

```
shape: (3, 2)
┌─────────┬──────────────┐
│ student │ math         │
│ ---     │ ---          │
│ str     │ list[i64]    │
╞═════════╪══════════════╡
│ Jeroen  │ [85, 90, 88] │
│ Thijs   │ [78, 82, 80] │
│ Ritchie │ [92, 85, 87] │
└─────────┴──────────────┘
```

为了将此数据框转换为长格式，我们可以对`math`列应用`df.explode()`：

```python
grades_nested.explode("math")
```

```
shape: (9, 2)
┌─────────┬──────┐
│ student │ math │
│ ---     │ ---  │
│ str     │ i64  │
╞═════════╪══════╡
│ Jeroen  │ 85   │
│ Jeroen  │ 90   │
│ Jeroen  │ 88   │
│ Thijs   │ 78   │
│ Thijs   │ 82   │
│ Thijs   │ 80   │
│ Ritchie │ 92   │
│ Ritchie │ 85   │
│ Ritchie │ 87   │
└─────────┴──────┘
```

对于多列的情况：

```python
grades_nested = pl.DataFrame(
    {
        "student": ["Jeroen", "Thijs", "Ritchie"],
        "math": [[85, 90, 88], [78, 82, 80], [92, 85, 87]],
        "science": [[85, 90, 88], [78, 82], [92, 85, 87]],
        "history": [[85, 90, 88], [78, 82], [92, 85, 87]],
    }
)

grades_nested
```

```
shape: (3, 4)
┌─────────┬──────────────┬──────────────┬──────────────┐
│ student │ math         │ science      │ history      │
│ ---     │ ---          │ ---          │ ---          │
│ str     │ list[i64]    │ list[i64]    │ list[i64]    │
╞═════════╪══════════════╪══════════════╪══════════════╡
│ Jeroen  │ [85, 90, 88] │ [85, 90, 88] │ [85, 90, 88] │
│ Thijs   │ [78, 82, 80] │ [78, 82]     │ [78, 82]     │
│ Ritchie │ [92, 85, 87] │ [92, 85, 87] │ [92, 85, 87] │
└─────────┴──────────────┴──────────────┴──────────────┘
```

为了将此数据框转换为长格式，我们可以对`math`列应用`df.explode()`。但由于 Thijs 没有参加所有考试（经典的 Thijs），我们不能一次性完成。被解包的列必须产生相同数量的结果行，否则你会得到错误：

```python
grades_nested.explode("math", "science", "history")
```

```
ShapeError: exploded columns must have matching element counts
```

因此，首先我们需要使用`df.unpivot()`将此数据框重塑为长格式：

```python
grades_nested_long = grades_nested.unpivot(
    index="student", variable_name="subject", value_name="grade"
)

grades_nested_long
```

```
shape: (9, 3)
┌─────────┬─────────┬──────────────┐
│ student │ subject │ grade        │
│ ---     │ ---     │ ---          │
│ str     │ str     │ list[i64]    │
╞═════════╪═════════╪══════════════╡
│ Jeroen  │ math    │ [85, 90, 88] │
│ Thijs   │ math    │ [78, 82, 80] │
│ Ritchie │ math    │ [92, 85, 87] │
│ Jeroen  │ science │ [85, 90, 88] │
│ Thijs   │ science │ [78, 82]     │
│ Ritchie │ science │ [92, 85, 87] │
│ Jeroen  │ history │ [85, 90, 88] │
│ Thijs   │ history │ [78, 82]     │
│ Ritchie │ history │ [92, 85, 87] │
└─────────┴─────────┴──────────────┘
```

之后，我们终于可以使用`df.explode()`解包所有列表：

```python
grades_nested_long.explode("grade")
```

```
shape: (25, 3)
┌─────────┬─────────┬───────┐
│ student │ subject │ grade │
│ ---     │ ---     │ ---   │
│ str     │ str     │ i64   │
╞═════════╪═════════╪═══════╡
│ Jeroen  │ math    │ 85    │
│ Jeroen  │ math    │ 90    │
│ Jeroen  │ math    │ 88    │
│ Thijs   │ math    │ 78    │
│ Thijs   │ math    │ 82    │
│ …       │ …       │ …     │
│ Thijs   │ history │ 78    │
│ Thijs   │ history │ 82    │
│ Ritchie │ history │ 92    │
│ Ritchie │ history │ 85    │
│ Ritchie │ history │ 87    │
└─────────┴─────────┴───────┘
```

请注意，在同时解包多列的情况下，列表中值的顺序很重要！对齐的项目最终会出现在结果的同一行中。我们已经在第 11 章讨论过列表的排序。

`df.explode()`甚至可以处理嵌套列表：

```python
nested_lists = pl.DataFrame(
    {
        "id": [1, 2],
        "nested_value": [[["a", "b"]], [["c"], ["d", "e"]]],
    },
    strict=False,
)
nested_lists
```

```
shape: (2, 2)
┌─────┬─────────────────────┐
│ id  │ nested_value        │
│ --- │ ---                 │
│ i64 │ list[list[str]]     │
╞═════╪═════════════════════╡
│ 1   │ [["a", "b"]]        │
│ 2   │ [["c"], ["d", "e"]] │
└─────┴─────────────────────┘
```

请注意，对于嵌套结构，它一次只会解包一层^(2)：

```python
nested_lists.explode("nested_value")
```

```
shape: (3, 2)
┌─────┬──────────────┐
│ id  │ nested_value │
│ --- │ ---          │
│ i64 │ list[str]    │
╞═════╪══════════════╡
│ 1   │ ["a", "b"]   │
│ 2   │ ["c"]        │
│ 2   │ ["d", "e"]   │
└─────┴──────────────┘
```

如果你想获取字符串值，需要调用两次：

```python
nested_lists.explode("nested_value").explode("nested_value")
```

```
shape: (5, 2)
┌─────┬──────────────┐
│ id  │ nested_value │
│ --- │ ---          │
│ i64 │ str          │
╞═════╪══════════════╡
│ 1   │ a            │
│ 1   │ b            │
│ 2   │ c            │
│ 2   │ d            │
│ 2   │ e            │
└─────┴──────────────┘
```

#### 分割成多个数据框

之前我们在第 13 章讨论了`df.group_by()`操作。你可以使用类似的功能将数据框分割成多个分区。通过使用`df.partition_by()`，你可以按给定的列对数据框进行分组，并将各组作为独立的数据框返回：`df.partition_by()`接受以下参数：

表 15-4\. `df.partition_by()`方法的参数

| `by` 和 `*more_by` | 用于分组的列。 |
| --- | --- |
| `maintain_order` | 确保组的顺序是确定性的。 |
| `include_key` | 返回一个元组列表（包含分组键和数据框），而不是数据框列表。 |
| `as_dict` | 以字典形式返回按分组键分组的结果。 |

让我们用一些虚构的区域销售数据创建一个示例：

```python
sales = pl.DataFrame(
    {
        "OrderID": [1, 2, 3, 4, 5, 6],
        "Product": ["A", "B", "A", "C", "B", "A"],
        "Quantity": [10, 5, 8, 7, 3, 12],
        "Region": ["North", "South", "North", "West", "South", "West"],
    }
)
```

现在你可以按`Region`列分割数据框：

```python
sales.partition_by("Region")
```




## 第五部分 高级篇

### 第 16 章 数据可视化

前几章已经为你提供了将原始数据转换为精炼 DataFrame 所需的所有工具。但如何将这样的 DataFrame 转化为有洞察力的内容呢？

一种方法是通过数据可视化，而 Python 为此提供了丰富的工具包。这些工具包包括用于底层绘图的 Matplotlib、用于快速可视化的 hvPlot、用于交互式图形的 Bokeh、用于在 Python 中运用图形语法的 Plotnine，以及用于利用 Polars 内置绘图功能的 Altair。图 16-1 展示了 Python 复杂的数据可视化生态。

![ppdg 1601](img/ppdg_1601.png)

##### 图 16-1. Python 的数据可视化生态。经原作者 Jake VanderPlas 许可改编。

这既是福音也是挑战，因为很可能存在一个适合你需求的工具包，但选择正确的工具包却颇具挑战。此外，每个工具包都有其独特的功能、假设和潜在问题。

数据可视化不仅仅是制作漂亮的图片；它是数据科学的基础组成部分。通过将 DataFrame 转换为图形形式，你可以提升理解趋势、发现异常值以及讲述能够影响决策的故事的能力。有效的数据可视化能阐明模糊之处，简化复杂内容，使你的数据更易于理解。

#### 几点说明

数据可视化是一个广泛且多方面的领域，这里我们仅用一章来涵盖使用 Polars 时所需的基础知识。鉴于可用的可视化工具包种类繁多，我们选择专注于几个工具包，以保持内容的清晰和实用。我们无法详尽涵盖每个工具包，也不会对它们进行比较。

虽然我们的目标是为你提供在 Polars 中进行数据可视化的基础知识，但有效的数据可视化通常需要理解哪种图表类型最能传达你数据的故事。关于图表类型及其用途的更全面探讨，我们推荐 Claus Wilke 的《数据可视化基础》，特别是第 5 章“可视化目录”。

在本章中，你将学习如何：

*   使用基于 Altair 的 Polars 内置绘图功能，快速创建条形图、散点图、密度图和直方图

*   组合和叠加多个图表

*   创建交互式可视化

*   在地图上绘制数百万个点

*   使用替代可视化工具包，如 hvPlot 和 Plotnine

*   使用 Great Tables 包创建带有纳米图的精美表格

在本章结束时，你将对 Altair、hvPlot、Plotnine 和 Great Tables 这些工具包的功能、何时使用哪个以及如何将它们与 Polars 结合使用有一个清晰的认识。但首先，我们需要回顾一下我们将要使用的数据集。

#### 纽约自行车出行数据

如果你想删除用于分区的列，可以将`include_key`设置为`False`：

```python
sales.partition_by("Region", include_key=False)
```

最后，如果你想以字典形式获取结果，其中元组的组键作为键，DataFrame 作为值，可以将`as_dict`参数设置为`True`：

```python
sales_dict = sales.partition_by(["Region"], as_dict=True)

sales_dict
```

然后，你可以通过访问字典中所需的键来获取 DataFrame：

```python
sales_dict[("North",)]
```

这就是如何将你的 DataFrame 分割成多个 DataFrame 的方法！

### 要点总结

在本章中，你学习了如何重塑数据。

*   我们讨论了数据的宽格式和长格式

*   要将数据从长格式重塑为宽格式，请使用`df.pivot()`

*   要将数据从宽格式重塑为长格式，请使用`df.unpivot()`

*   要对角线翻转你的 DataFrame，请使用`df.transpose()`

*   要将嵌套值逐层解包为长格式，请使用`df.explode()`

*   要将你的 DataFrame 分割成（一个包含多个 DataFrame 的字典），请使用`df.partition_by()`

现在你已经准备好像专业人士一样重塑数据，接下来可以为可视化准备数据，我们将在下一章讨论！

^(1) 正如 Ross 在电视剧《老友记》中出名的那句“Pivot!”（转！），在 DataFrame 上执行这个操作比搬动一张需要搬上楼的沙发要容易得多。

^(2) 嵌套列表很像洋葱；它们有层次。




在本章中，我们将使用一个数据集，即我们在第 1 章中准备的自行车出行数据集。为了唤起你的记忆，以下是数据的样子。^(1)

```
trips = pl.read_parquet("data/citibike/*.parquet")

print(trips[:, :4])
print(trips[:, 4:7])
print(trips[:, 7:11])
print(trips[:, 11:])
```

```
shape: (2_638_971, 4)
┌───────────┬────────────┬─────────────────────────┬─────────────────────────┐
│ bike_type │ rider_type │ datetime_start          │ datetime_end            │
│ ---       │ ---        │ ---                     │ ---                     │
│ cat       │ cat        │ datetime[μs]            │ datetime[μs]            │
╞═══════════╪════════════╪═════════════════════════╪═════════════════════════╡
│ electric  │ member     │ 2024-03-01 00:00:02.490 │ 2024-03-01 00:27:39.295 │
│ electric  │ member     │ 2024-03-01 00:00:04.120 │ 2024-03-01 00:09:29.384 │
│ …         │ …          │ …                       │ …                       │
│ electric  │ member     │ 2024-03-31 23:55:41.173 │ 2024-03-31 23:57:25.079 │
│ electric  │ member     │ 2024-03-31 23:57:16.025 │ 2024-03-31 23:59:22.134 │
└───────────┴────────────┴─────────────────────────┴─────────────────────────┘
shape: (2_638_971, 3)
┌───────────────┬──────────────────────────────┬────────────────────────┐
│ duration      │ station_start                │ station_end            │
│ ---           │ ---                          │ ---                    │
│ duration[μs]  │ str                          │ str                    │
╞═══════════════╪══════════════════════════════╪════════════════════════╡
│ 27m 36s 805ms │ W 30 St & 8 Ave              │ Maiden Ln & Pearl St   │
│ 9m 25s 264ms  │ Longwood Ave & Southern Blvd │ Lincoln Ave & E 138 St │
│ …             │ …                            │ …                      │
│ 1m 43s 906ms  │ S 4 St & Wythe Ave           │ S 3 St & Bedford Ave   │
│ 2m 6s 109ms   │ Montrose Ave & Bushwick Ave  │ Humboldt St & Varet St │
└───────────────┴──────────────────────────────┴────────────────────────┘
shape: (2_638_971, 4)
┌────────────────────┬────────────────────┬───────────────┬─────────────┐
│ neighborhood_start │ neighborhood_end   │ borough_start │ borough_end │
│ ---                │ ---                │ ---           │ ---         │
│ str                │ str                │ str           │ str         │
╞════════════════════╪════════════════════╪═══════════════╪═════════════╡
│ Chelsea            │ Financial District │ Manhattan     │ Manhattan   │
│ Longwood           │ Mott Haven         │ Bronx         │ Bronx       │
│ …                  │ …                  │ …             │ …           │
│ Williamsburg       │ Williamsburg       │ Brooklyn      │ Brooklyn    │
│ Williamsburg       │ Williamsburg       │ Brooklyn      │ Brooklyn    │
└────────────────────┴────────────────────┴───────────────┴─────────────┘
shape: (2_638_971, 5)
┌───────────┬────────────┬───────────┬────────────┬──────────┐
│ lat_start │ lon_start  │ lat_end   │ lon_end    │ distance │
│ ---       │ ---        │ ---       │ ---        │ ---      │
│ f64       │ f64        │ f64       │ f64        │ f64      │
╞═══════════╪════════════╪═══════════╪════════════╪══════════╡
│ 40.749614 │ -73.995071 │ 40.707065 │ -74.007319 │ 4.842569 │
│ 40.816459 │ -73.896576 │ 40.810893 │ -73.927311 │ 2.659582 │
│ …         │ …          │ …         │ …          │ …        │
│ 40.712996 │ -73.965971 │ 40.712605 │ -73.962644 │ 0.283781 │
│ 40.707678 │ -73.940297 │ 40.703172 │ -73.940636 │ 0.501835 │
└───────────┴────────────┴───────────┴────────────┴──────────┘
```

2024 年 3 月，纽约市四个行政区——布朗克斯、布鲁克林、曼哈顿和皇后区——共进行了超过 260 万次 Citi Bike 骑行。（第五个行政区斯塔滕岛没有任何 Citi Bike 站点。）每个行政区都有许多社区。

`bike_type`（自行车类型）为“electric”（电动）或“classic”（经典），`rider_type`（骑行者类型）为“member”（会员）或“casual”（临时）。`duration`（时长）是`datetime_start`（开始时间）和`datetime_end`（结束时间）之间的差值。

`lat_start`（起始纬度）、`lon_start`（起始经度）、`lat_end`（结束纬度）和`lon_end`（结束经度）这四列分别是起始和结束的 GPS 坐标。`distance`（距离）是以公里为单位的直线距离（鸟瞰距离），而非实际行驶距离。

DataFrame `trips` 包含多种列，包括时间戳、类别、名称和坐标。这将使我们能够制作大量有趣的数据可视化。

好了，让我们通过制作一些数据可视化来弄清楚人们何时骑行、骑行了多远，以及哪些站点最受欢迎。

#### 使用 Altair 进行内置绘图

将 DataFrame 转换为数据可视化最快的方法是使用 Polars 提供的内置方法。这些方法可通过`df.plot`命名空间和`series.plot`命名空间使用，例如：`df.plot.scatter()`和`series.plot.kde()`。在底层，这些方法被转发到另一个名为 Altair 的包。

##### 绘图转折

在撰写本文时，Polars 中的内置绘图方法被标记为不稳定，这意味着它们可能随时更改。事实上，当绘图功能首次引入时，Polars 使用 hvPlot 作为后端。几个月后，这转变为 Altair。如果将来后端再次更改，你始终可以直接依赖 Altair 进行数据可视化。请记住，内置绘图函数仅为了方便而提供，不提供 Altair 功能之外的任何独特功能。

###### 介绍 Altair

[Altair](https://altair-viz.github.io/) 是一个用于 Python 的声明式统计可视化包，旨在用最少的代码创建交互式可视化。它由 Jake VanderPlas 创建，建立在 Vega-Lite 之上，Vega-Lite 是一种交互式图形的高级语法。Altair 旨在提供一个易于使用但功能强大的接口，用于创建各种可视化，使你能够专注于数据而非可视化过程的复杂性。

如果你使用`all`或`plot`关键字安装了带有附加依赖项的 Polars，那么你已经安装了 Altair（有关如何操作的说明，请参见第 2 章）。或者，你可以从 PyPI 安装 Altair，如下所示：

```
%pip install altair
```

如果你使用内置方法，那么通常不需要显式导入 Altair 包。但是，当你需要时，可以按如下方式导入：

```
import altair as alt
```

Altair 的设计理念围绕声明式可视化的原则。这意味着你描述*想要*可视化什么，而不是*如何*可视化。关键概念包括：

数据驱动

Altair 专注于数据，允许你直接指定数据转换和编码。

声明式语法

你指定视觉属性（如颜色、形状和大小）以及它们与数据的关系，而无需管理渲染细节。

交互性

Altair 支持交互功能，如工具提示、选择和动态更新，增强与可视化的互动。

与 Polars 集成

得益于 Narwhals 包，Altair 可以与 Polars DataFrame 无缝协作，无需依赖 Pandas。

###### 绘图命名空间中的方法

要查看两个绘图命名空间中有哪些方法可用，你可以使用 Tab 补全（即在`df.plot.`后按 TAB 键）：

```
trips.plot.<TAB>
```

`df.plot`命名空间中的可用方法有：

`df.plot.bar()`

绘制可以堆叠或分组的条形图。

`df.plot.line()`

绘制折线图（例如用于时间序列）。

`df.plot.point()`

绘制比较两个变量的散点图。

`df.plot.scatter()`

`df.plot.scatter()`的别名。

Tab 补全可能仅在你将 Series 分配给新变量时才能正常工作：



```
bike_type = trips.get_column("bike_type")
bike_type.plot<TAB>
```

`series.plot` 命名空间中可用的方法有：

`series.plot.hist()`

绘制一个或多个直方图，以一组分箱的形式展示分布。

`series.plot.density()`

绘制一个或多个变量的核密度估计图。

`series.plot.line()`

绘制折线图（例如用于时间序列）。

让我们尝试其中一些方法。

###### 绘制 DataFrame

让我们从一个散点图开始，展示经典自行车和电动自行车的行程距离与行程时长之间的相关程度。

```
trips_speed = trips.select(
    pl.col("distance"),
    pl.col("duration").dt.total_seconds() / 3600,  
    pl.col("bike_type"),
).with_columns(speed=pl.col("distance") / pl.col("duration"))

trips_speed
```

![1](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO68-1)

`duration` 列的单位是小时。确实有 `Expr.dt.total_hours()` 方法，但它只返回整小时数。

```
shape: (2_638_971, 4)
┌──────────┬──────────┬───────────┬───────────┐
│ distance │ duration │ bike_type │ speed     │
│ ---      │ ---      │ ---       │ ---       │
│ f64      │ f64      │ cat       │ f64       │
╞══════════╪══════════╪═══════════╪═══════════╡
│ 4.842569 │ 0.46     │ electric  │ 10.527324 │
│ 2.659582 │ 0.156944 │ electric  │ 16.94601  │
│ …        │ …        │ …         │ …         │
│ 0.283781 │ 0.028611 │ electric  │ 9.918543  │
│ 0.501835 │ 0.035    │ electric  │ 14.338131 │
└──────────┴──────────┴───────────┴───────────┘
```

你可以使用 `df.plot.scatter()` 方法创建 Altair 散点图：

```
trips_speed.plot.scatter(
    x="distance",
    y="duration",
    color="bike_type:N",
)
```

```
MaxRowsError: The number of rows in your dataset is greater than the maximum all
owed (5000).

Try enabling the VegaFusion data transformer which raises this limit by pre-eval
uating data
transformations in Python.
    >> import altair as alt
    >> alt.data_transformers.enable("vegafusion")

Or, see https://altair-viz.github.io/user_guide/large_datasets.xhtml for addition
al information
on how to plot large datasets.
alt.Chart(...)
```

哎呀，没错，Altair 不喜欢太大的 DataFrame。在下一节中，我们将分享一些应对这一限制的策略。现在，让我们通过筛选从某个特定站点出发的行程来准备一个较小的 DataFrame：

```
trips_speed = (
    trips.filter(pl.col("station_start") == "W 70 St & Amsterdam Ave")
    .select(
        pl.col("distance"),
        pl.col("duration").dt.total_seconds() / 3600,
        pl.col("bike_type"),
    )
    .with_columns(speed=pl.col("distance") / pl.col("duration"))
)

trips_speed
```

```
shape: (4_963, 4)
┌──────────┬──────────┬───────────┬───────────┐
│ distance │ duration │ bike_type │ speed     │
│ ---      │ ---      │ ---       │ ---       │
│ f64      │ f64      │ cat       │ f64       │
╞══════════╪══════════╪═══════════╪═══════════╡
│ 0.596344 │ 0.039167 │ electric  │ 15.225797 │
│ 1.134568 │ 0.153611 │ classic   │ 7.385977  │
│ …        │ …        │ …         │ …         │
│ 6.784337 │ 0.358611 │ electric  │ 18.918368 │
│ 2.077397 │ 0.1375   │ electric  │ 15.108345 │
└──────────┴──────────┴───────────┴───────────┘
```

现在我们有了少于 5,000 行的数据。让我们再次尝试创建散点图：

```
trips_speed.plot.scatter(
    x="distance",
    y="duration",
    color="bike_type:N",  
)
```

![1](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO69-1)

列名 `bike_type` 后的 `:N` 部分让 Altair 将其解释为名义值，这确保了两个组被适当地着色。

![ppdg 1602](img/ppdg_1602.png)

###### 图 16-2. 使用 Altair 制作的散点图

###### 数据量过大难以处理

Altair 默认限制为 5,000 行，这是为了防止在浏览器中处理大型数据集时出现性能问题而设置的保护措施。此限制由底层的 Vega-Lite 渲染器施加，而非 Altair 本身。但是，如果需要，你可以覆盖此限制。要增加行数限制，你可以像这样调整 `max_rows` 设置：

```
import altair as alt

alt.data_transformers.disable_max_rows()
```

此命令禁用了限制，允许 Altair 处理更大的数据集。执行此操作时请谨慎，因为渲染非常大的数据集可能会影响性能，尤其是在浏览器环境中。

解决此问题的一个更好策略是使用 VegaFusion。VegaFusion 是一个外部项目，它使用高效的 Rust 实现来执行数据转换，例如分箱和聚合，这显著减少了 DataFrame 的大小。它还会自动删除未使用的列，进一步优化 DataFrame。启用后，VegaFusion 会在图表显示、保存或转换为字典或 JSON 时预评估转换。

你可以按如下方式安装 VegaFusion：

```
%pip install "vegafusion[embed]"
```

并使用以下命令激活它：

```
alt.data_transformers.enable("vegafusion")
```

一旦激活 VegaFusion 数据转换器，图表可以处理多达 100,000 行的数据集。行数限制在所有支持的数据转换处理完毕后应用，因此像直方图这样的图表不太可能达到此限制。

处理过多行数的另一个策略是自己聚合数据。例如，当你想要创建一个（堆叠）条形图时，你只需要少数几行数据，而不是所有单独的行：

```
trips_type_counts = trips.group_by("rider_type", "bike_type").len()
trips_type_counts
```

```
shape: (4, 3)
┌────────────┬───────────┬─────────┐
│ rider_type │ bike_type │ len     │
│ ---        │ ---       │ ---     │
│ cat        │ cat       │ u32     │
╞════════════╪═══════════╪═════════╡
│ member     │ electric  │ 1412598 │
│ casual     │ electric  │ 294679  │
│ member     │ classic   │ 811168  │
│ casual     │ classic   │ 120526  │
└────────────┴───────────┴─────────┘
```

这样，Altair 就可以毫无问题地生成堆叠条形图：

```
trips_type_counts.plot.bar(
    x="rider_type", y="len", fill="bike_type:N"
).properties(
    width=300,
)
```

![ppdg 1603](img/ppdg_1603.png)

###### 图 16-3. 使用 Altair 创建的条形图

如果这些策略都不适合你的情况，你可以尝试使用不同的数据可视化包，例如 hvPlot 或 Plotnine。

###### 绘制 Series

如前所述，某些类型的数据可视化只能从 `series.plot` 命名空间中获得。以下是基于 `distance` 列的密度图示例：

```
trips_speed["distance"].plot.kde()
```

![ppdg 1604](img/ppdg_1604.png)

###### 图 16-4. 使用 Altair 制作的密度图

直方图的创建同样简单：

```
trips_speed["distance"].plot.hist()
```

![ppdg 1605](img/ppdg_1605.png)

###### 图 16-5. 使用 Altair 制作的直方图

让我们也创建一个折线图作为补充。以下代码片段准备了一个 DataFrame，包含三月份每小时的行程数量和平均速度：

```
trips_hour_num_speed = (
    trips.sort("datetime_start")
    .group_by_dynamic("datetime_start", every="1h")
    .agg(
        num_trips=pl.len(),
        speed=(
            pl.col("distance") / (pl.col("duration").dt.total_seconds() / 3600)
        ).median(),
    )
    .filter(pl.col("datetime_start") > pl.date(2024, 3, 26))
)

trips_hour_num_speed
```




```
shape: (143, 3)
┌─────────────────────┬───────────┬───────────┐
│ datetime_start      │ num_trips │ speed     │
│ ---                 │ ---       │ ---       │
│ datetime[μs]        │ u32       │ f64       │
╞═════════════════════╪═══════════╪═══════════╡
│ 2024-03-26 01:00:00 │ 295       │ 13.813106 │
│ 2024-03-26 02:00:00 │ 181       │ 14.317642 │
│ 2024-03-26 03:00:00 │ 119       │ 13.150871 │
│ 2024-03-26 04:00:00 │ 222       │ 14.239003 │
│ 2024-03-26 05:00:00 │ 878       │ 13.966456 │
│ …                   │ …         │ …         │
│ 2024-03-31 19:00:00 │ 5170      │ 10.692934 │
│ 2024-03-31 20:00:00 │ 3640      │ 11.057322 │
│ 2024-03-31 21:00:00 │ 2813      │ 11.429875 │
│ 2024-03-31 22:00:00 │ 2333      │ 11.432521 │
│ 2024-03-31 23:00:00 │ 1333      │ 12.046345 │
└─────────────────────┴───────────┴───────────┘
```

然后，使用 Altair，我们可以轻松地通过 `df.plot.line()` 方法创建一个折线图：

```
trips_hour_num_speed.plot.line(x="datetime_start", y="num_trips")
```

![ppdg 1606](img/ppdg_1606.png)

###### 图 16-6. 使用 Altair 创建的折线图

这些示例展示了如何使用 Polars 内置的绘图方法来生成基于 Altair 的数据可视化。使用这些内置方法对于快速、临时的数据可视化特别有用。Altair 还有一些更强大的功能。例如，你可以：

*   创建具有多层的图表

*   连接和链接图表

*   添加工具提示和其他类型的交互性

这些功能超出了本章的范围。请参阅 [Altair 的文档](https://altair-viz.github.io/) 以了解更多信息。

#### 使用 hvPlot 进行类 Pandas 绘图

hvPlot 与大多数数据可视化包不同，因为它本身并不执行任何可视化。相反，它提供了一个统一的接口，用于连接其他三个数据可视化包（Bokeh、Matplotlib 和 Plotly），而不会将你锁定在其中。其 API 灵感来源于 Pandas 的绘图 API。

##### 介绍 hvPlot

图 16-7 展示了 hvPlot 架构的概览。让我们逐步了解这个架构。

![ppdg 1607](img/ppdg_1607.png)

###### 图 16-7. hvPlot 为 Bokeh、Matplotlib 和 Plotly 提供了统一的接口

首先，hvPlot 的绘图方法接受 Polars、Pandas 以及 PyData 生态系统中的许多其他数据结构。其次，hvPlot 使用 HoloViews 包构建一个中间的、与包无关的可视化表示。你可以将此表示视为创建图表的描述。

它会在需要时选择性地使用 Datashader 包，例如在地图上绘制数百万个点，我们稍后会这样做。第三，hvPlot 将中间表示转换为 Bokeh、Matplotlib 或 Plotly 的规范。此时，你可以使用特定于包的语法来定制图表。最后，输出包渲染图表，这意味着它将原始数据转换为像素。

你可以从 PyPI 安装 hvPlot：

```
%pip install hvplot
```

并按如下方式导入：

```
import hvplot.polars
```

导入后，hvPlot 会添加 `df.hvplot` 命名空间，因此所有绘图方法都可以直接从 DataFrame 本身调用。

##### 第一个图表

让我们从一个散点图开始，这是可视化两个连续值之间关系的好方法。我们将重用上一节中创建的一些 DataFrame。

下面的代码片段使用 `df.plot.scatter()` 方法构建了一个散点图：

```
trips_speed.hvplot.scatter(
    x="distance",
    y="duration",
    color="bike_type",  
    xlabel="distance (km)",
    ylabel="duration (h)",  
    ylim=(0, 2),  
)
```

![1](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO70-1)

这三个参数是最重要的，因为它们决定了每个点的位置和颜色使用哪些列。

![2](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO70-2)

添加或更改标签不是必需的，但可以澄清轴所代表的含义。

![3](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO70-3)

我们手动限制了 y 轴的范围，因为有一些行程时间长得多，会影响可视化，使得较小的值更难看清。你也可以通过对 DataFrame 应用过滤器来解决这类问题。

![ppdg 1608](img/ppdg_1608.png)

###### 图 16-8. 按自行车类型划分的距离与行程时间的关系

图 16-8 显示，一般来说，电动自行车比经典自行车更快，行驶距离也更远。

##### hvPlot 命名空间中的方法

`df.hvplot.scatter()` 方法只是 `df.hvplot` 命名空间中众多方法之一。要查看有哪些方法可用，你可以使用 Tab 补全：

```
trips.hvplot.<TAB>
```

可用的方法包括：

`df.hvplot.area()`

绘制一个面积图，类似于折线图，但填充了曲线下方的区域，并可选择堆叠。

`df.hvplot.bar()`

绘制一个条形图，可以堆叠或分组。

`df.hvplot.bivariate()`

绘制一组点的二维密度图。

`df.hvplot.box()`

绘制一个箱线图，比较一个或多个变量的分布。

`df.hvplot.density()`

绘制一个或多个变量的核密度估计图。

`df.hvplot.heatmap()`

绘制一个热力图，用于可视化一个变量在两个独立维度上的分布。

`df.hvplot.hexbins()`

绘制六边形分箱图。

`df.hvplot.hist()`

绘制一个或多个直方图的分布，表示为一组分箱。

`df.hvplot.line()`

绘制一个折线图（例如用于时间序列）。

`df.hvplot.scatter()`

绘制一个散点图，比较两个变量。

`df.hvplot.violin()`

绘制一个小提琴图，使用核密度估计比较一个或多个变量的分布。

##### Pandas 作为后备

在底层，hvPlot 首先将 Polars DataFrame 转换为 Pandas DataFrame。它只复制绘图所需的列。这在大多数情况下都有效，但并非总是如此。

这里有一个我们想要创建热力图的例子。我们首先按一天中的小时和月份中的日期对 DataFrame 进行分组，然后计算每小时的行程数：

```
trips_per_day_hour = (
    trips.sort("datetime_start")
    .group_by_dynamic("datetime_start", every="1h")
    .agg(pl.len())
)
```

hvPlot 的文档提到了特殊的 `.hour` 和 `.day` 修饰符，分别用于提取 Datetime 的小时和日期。不幸的是，这（目前）还不支持 Polars DataFrame，因此以下代码会产生错误：

```
trips_per_day_hour.hvplot.heatmap(
    x="datetime_start.hour", y="datetime_start.day", C="len", cmap="reds"
)
```

```
ValueError: 'datetime_start.day' is not in list
```

我们得到一个错误，因为 hvPlot 尝试复制 `datetime_start.day` 列，而该列在我们的 DataFrame 中不存在。别担心；我们总是可以通过使用 `df.to_pandas()` 方法回退到 Pandas：

```
import hvplot.pandas

trips_per_day_hour.to_pandas().hvplot.heatmap(
    x="datetime_start.hour", y="datetime_start.day", C="len", cmap="reds"
)
```

![ppdg 1609](img/ppdg_1609.png)

###### 图 16-9. 在 Polars 尚未支持的情况下，Pandas 是一个很好的后备选择

##### 手动转换

让我们尝试另一个图表，条形图。条形图对于显示不同组的计数特别有用。hvPlot 期望你提供的 DataFrame 包含要使用的实际值；它不会为你做任何转换。

我们可以重用之前创建的 `trips_type_count` DataFrame 来生成一个堆叠条形图，如下所示：

```
trips_type_counts.hvplot.bar(
    x="rider_type",
    y="len",
    by="bike_type",
    ylabel="count",
    stacked=True,
    color=["orange", "green"],
)
```

![ppdg 1610](img/ppdg_1610.png)




###### 图 16-10. 使用 hvPlot 制作的堆叠条形图，显示了每种自行车类型和骑行者类型的出行次数

图 16-10 显示，大多数自行车出行由 Citi Bike 会员完成，并且他们主要使用电动自行车。

##### 更改绘图后端

hvPlot 的默认绘图后端是 Bokeh。在大多数情况下这已经足够，但在某些情况下，将后端更改为 Plotly 或 Matplotlib 会很有用。例如，当不需要交互式可视化时，Matplotlib 就很有用。或者，你可能需要匹配报告中其他可视化的风格。

可以通过使用 `hvplot.extension()` 方法并传递 `"matplotlib"` 或 `"plotly"` 来更改后端。为此，你首先需要显式导入 `hvplot` 包：

```python
import hvplot

hvplot.extension("matplotlib")
```

让我们创建与上一节相同的条形图，但这次使用 Matplotlib 作为后端：

```python
trips_type_counts.hvplot.bar(
    x="rider_type",
    y="len",
    by="bike_type",
    ylabel="count",
    stacked=True,
    color=["orange", "green"],
)
```

![ppdg 1611](img/ppdg_1611.png)

###### 图 16-11. 与之前相同的条形图，但这次由 Matplotlib 后端创建

图 16-11 显示，除了视觉上的一些细微差异外，相同的未修改代码可以生成 Matplotlib 图像。

为了本章的目的，让我们将绘图后端重置为 Bokeh：

```python
hvplot.extension("bokeh")
```

##### 在地图上绘制点

我们还没有真正使用过 DataFrame 中的坐标。让我们通过创建一个地图来改变这一点。为了可视化坐标，我们使用 `df.hvplot.points()` 方法，并将 `geo` 参数设置为 `True`。这确保了坐标被正确地投影到合适的地图上：

```python
trips.hvplot.points(
    x="lon_start",
    y="lat_start",
    datashade=True,
    geo=True,
    tiles="CartoLight",
    width=800,
    height=600,
)
```

![ppdg 1612](img/ppdg_1612.png)

###### 图 16-12. 一个交互式地理图

在书中很难传达，但图 16-12 中静态显示的地图实际上是一个交互式可视化。你可以平移和缩放。由于我们将 `datashade` 参数设置为 `True`，因此只使用必要的数据，从而最大化效率。

##### 组合绘图

有时单个绘图是不够的。使用 hvPlot，你可以将多个绘图组合成一个。组合有两种类型：堆叠和分层。

我们将使用 `trips_hour_num_speed` DataFrame 来绘制折线图。

在第一个代码片段中，我们使用加号（`+`）运算符组合两个绘图，这会将两个绘图并排放置：

```python
(
    trips_hour_num_speed.hvplot.line(x="datetime_start", y="num_trips")
    + trips_hour_num_speed.hvplot.line(x="datetime_start", y="speed")
).cols(  
    1
)
```

![1](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO71-1)

通过 `.cols()` 方法，我们确保两个绘图上下排列。

![ppdg 1613](img/ppdg_1613.png)

###### 图 16-13. 两个绘图可以并排放置

在第二个代码片段中，我们使用乘号（`*`）运算符将两个绘图组合成一个：

```python
(
    trips_hour_num_speed.hvplot.line(x="datetime_start", y="num_trips")
    * trips_hour_num_speed.filter(pl.col("num_trips") > 9000).hvplot.scatter(
        x="datetime_start", y="num_trips", c="red", s=50
    )
)
```

![ppdg 1614](img/ppdg_1614.png)

###### 图 16-14. 两个绘图可以叠加放置

请注意，我们使用了两个不同的 DataFrame（第二个是第一个的子集）和两种不同的绘图类型（折线图和散点图）。

##### 添加交互式小部件

Bokeh 后端已经提供了交互性：你可以放大和缩小，平移以移动到绘图的不同部分，以及将鼠标悬停在元素上以获取更多信息。

使用 `groupby` 关键字参数，你可以添加一个或多个小部件。传递给此参数的列名会将数据切分成多个子集。通过小部件，你可以选择用于绘图的数据子集。

这是一个按日期分组的示例。小部件类型基于列的类型。如图 16-15 所示，用于选择日期的小部件是一个滑块。

```python
trips_per_hour = (
    trips.sort("datetime_start")
    .group_by_dynamic("datetime_start", group_by="borough_start", every="1h")
    .agg(pl.len())
    .with_columns(date=pl.col("datetime_start").dt.date())
)
trips_per_hour
```

```
shape: (2_972, 4)
┌───────────────┬─────────────────────┬─────┬────────────┐
│ borough_start │ datetime_start      │ len │ date       │
│ ---           │ ---                 │ --- │ ---        │
│ str           │ datetime[μs]        │ u32 │ date       │
╞═══════════════╪═════════════════════╪═════╪════════════╡
│ Manhattan     │ 2024-03-01 00:00:00 │ 480 │ 2024-03-01 │
│ Manhattan     │ 2024-03-01 01:00:00 │ 294 │ 2024-03-01 │
│ …             │ …                   │ …   │ …          │
│ Queens        │ 2024-03-31 22:00:00 │ 173 │ 2024-03-31 │
│ Queens        │ 2024-03-31 23:00:00 │ 126 │ 2024-03-31 │
└───────────────┴─────────────────────┴─────┴────────────┘
```

```python
trips_per_hour.hvplot.line(
    x="datetime_start",
    by="borough_start",
    groupby="date",
    widget_location="left_top",
)
```

![ppdg 1615](img/ppdg_1615.png)

###### 图 16-15. 使用 groupby 关键字参数可以轻松添加交互式小部件

你也可以将列名列表传递给 `groupby` 关键字参数，以创建多个小部件。

#### 使用 Plotnine 制作出版级图形

[Plotnine](https://plotnine.org/) 是由 Hassan Kibirige 创建的数据可视化包。它的 API 类似于 ggplot2，这是由 Hadley Wickham 等人开发的一个非常成功的 R 包。

Plotnine 是我们个人的最爱。事实上，我们使用 Plotnine 来创建本书中的数据可视化，尤其是在第 1 章和附录 A 中。

##### 介绍 Plotnine

Plotnine 基于图形的分层语法。^(2) 该语法附带一个一致的 API，允许你快速、迭代地创建各种精美的数据可视化，而很少需要查阅文档。

你可以通过以下方式从 PyPI 安装 Plotnine 包：

```
%pip install plotnine[all]
```

并按如下方式导入：

```python
from plotnine import *
```

###### 导入所有内容

虽然通常认为将所有内容导入全局命名空间是不好的做法，但我们认为在像 notebook 这样的临时环境中这样做是可以的，因为它使得使用 Plotnine 的众多函数更加方便。

如果你不想弄乱全局命名空间，我们建议你使用 `import plotnine as p9` 并在每个函数前加上 `p9.` 前缀。

##### 用于探索的绘图

Plotnine 允许你用相对较少的代码创建临时数据可视化。让我们从一个散点图开始：

```python
(
    ggplot(trips_speed, aes(x="distance", y="duration", color="bike_type"))
    + geom_point()  
)
```

![1](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO72-1)

在 Plotnine 中，创建数据可视化所需的函数使用加号（`+`）运算符组合。使用 Plotnine 创建的散点图

![ppdg 16in01](img/ppdg_16in01.png)

这个例子捕捉到了我们认为的 Plotnine 的精髓。`aes()` 函数将 DataFrame 中的列映射到可视化中的美学属性。美学属性代表绘制几何图形的属性，例如本例中的点，这要归功于 `geom_point()` 函数。



某些几何对象首先会执行统计转换。例如，以下代码片段中的 `geom_hist()` 函数，会为距离值的范围创建若干个桶，然后统计落入每个桶的行程数量。这些计数被用于 `y` 美学映射：

```
ggplot(trips_speed, aes(x="distance")) + geom_histogram()
```

![ppdg 1616](img/ppdg_1616.png)

###### 图 16-16. 使用 Plotnine 创建的直方图

用于创建条形图的 `geom_bar()` 函数，同样会执行统计转换。由于我们指定了填充颜色，Plotnine 会自动生成一个*堆叠*条形图（参见图 16-17）：

```
ggplot(trips, aes(x="rider_type", fill="bike_type")) + geom_bar()
```

![ppdg 1617](img/ppdg_1617.png)

###### 图 16-17. 使用 Plotnine 创建的条形图

美学映射也可以是静态值。在这种情况下，参数不应放在 `aes()` 函数内部：

```
ggplot(trips_speed, aes(x="distance", fill="bike_type")) + geom_density(
    alpha=0.7, color="none"
)
```

![ppdg 1618](img/ppdg_1618.png)

###### 图 16-18. 使用 Plotnine 创建的密度图

每个几何函数都会添加一个新图层，而 Plotnine 支持多图层——毕竟，它是基于*分层*图形语法构建的。现在，让我们用 Plotnine 重新创建之前用 hvPlot 创建的折线图：

```
(
    ggplot(trips_hour_num_speed, aes(x="datetime_start", y="num_trips"))
    + geom_line(size=1, color="steelblue")
    + geom_point(
        data=trips_hour_num_speed.filter(pl.col("num_trips") > 9000),
        color="red",
        size=4,
    )
)
```

![ppdg 1619](img/ppdg_1619.png)

###### 图 16-19. 使用 Plotnine 创建的多图层折线图

请注意，我们只需指定一次美学映射，所有图层都会使用这个默认映射。值得注意的是，映射和数据框都可以针对每个图层进行调整。

##### 用于交流的图表

上一节中的数据可视化是用最少的代码创建的，这是探索性数据分析的典型做法。虽然它们可能看起来不够精致，但对于初步探索来说这没问题。接下来，我们将通过优化颜色、添加标题和标签、调整字体等元素，来改进图表以用于交流。

我们将使用 Plotnine 创建一个带有变化的散点图。首先，我们将添加一个额外的图层。然后，我们将把散点图转换成一个包含四个面板的图表。

以下代码片段准备了一个数据框，用于探索距离和时长之间的关系。这次，我们将分析自行车站点，使用每个站点的中位数距离和时长。目标是确定距离和时长之间的相关性，仅关注同一行政区内的自行车行程。

```
trips_speed = (
    trips.group_by("neighborhood_start", "neighborhood_end")
    .agg(
        pl.col("duration").dt.total_seconds().median() / 60,
        pl.col("distance").median(),
        pl.col("borough_start").first(),
        pl.col("borough_end").first(),
        pl.len(),
    )
    .filter(
        (pl.col("len") > 30)
        & (pl.col("distance") > 0.2)
        & (pl.col("neighborhood_start") != pl.col("neighborhood_end")),
    )
    .with_columns(speed=pl.col("distance") / pl.col("duration"))
    .sort("borough_start")
)
trips_speed
```

```
shape: (2_962, 8)
┌───────────────┬──────────────┬───────────┬───┬─────────────┬──────┬──────────┐
│ neighborhood_ │ neighborhood │ duration  │ … │ borough_end │ len  │ speed    │
│ start         │ _end         │ ---       │   │ ---         │ ---  │ ---      │
│ ---           │ ---          │ f64       │   │ str         │ u32  │ f64      │
│ str           │ str          │           │   │             │      │          │
╞═══════════════╪══════════════╪═══════════╪═══╪═════════════╪══════╪══════════╡
│ Longwood      │ Mott Haven   │ 6.35      │ … │ Bronx       │ 1317 │ 0.17757  │
│ Highbridge    │ Claremont    │ 8.483333  │ … │ Bronx       │ 163  │ 0.155674 │
│               │ Village      │           │   │             │      │          │
│ …             │ …            │ …         │ … │ …           │ …    │ …        │
│ Astoria       │ Corona       │ 21.233333 │ … │ Queens      │ 51   │ 0.233306 │
│ Elmhurst      │ Williamsburg │ 27.133333 │ … │ Brooklyn    │ 42   │ 0.24442  │
└───────────────┴──────────────┴───────────┴───┴─────────────┴──────┴──────────┘
```

以下是创建第一个散点图所需的 Plotnine 代码。每一行（以及图 16-20 中的每个点）都是一对位于同一行政区内的起始和结束站点。

```
(
    ggplot(
        data=trips_speed.filter(
            pl.col("borough_start") == pl.col("borough_end")
        ),
        mapping=aes(x="distance", y="duration", color="borough_end"),
    )
    + geom_point(size=0.25, alpha=0.5)
    + geom_smooth(method="lowess", size=2, se=False, alpha=0.8)  
    + xlim(0, 15)  
    + ylim(0, 60)
    + scale_color_brewer(type="qualitative", palette="Set1")  
    + labs(
        title="Trip distance and duration within each borough",
        x="Distance (km)",
        y="Duration (min)",
        color="Borough",
    )
    + theme_tufte(base_family="Guardian Sans", base_size=14)  
    + theme(
        figure_size=(8, 6),
        dpi=300,
        plot_background=element_rect(color="#ffffff"),
    )
)
```

![1](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO73-1)

添加一条回归线。

![2](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO73-2)

更改点和线的颜色调色板。

![3](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO73-4)

使用受 Edward Tufte 数据可视化最佳实践启发的主题。

```
(
    ggplot(
        data=trips_speed.filter(
            pl.col("borough_start") == pl.col("borough_end")
        ),
        mapping=aes(x="distance", y="duration", color="borough_end"),
    )
    + geom_point(size=0.25, alpha=0.5)
    + geom_smooth(method="lowess", size=2, se=False, alpha=0.8)
    + xlim(0, 15)  
    + ylim(0, 60)
    + scale_color_brewer(type="qualitative", palette="Set1")
    + labs(
        title="Trip distance and duration within each borough",
        x="Distance (km)",
        y="Duration (min)",
        color="Borough",
    )
    + theme_tufte(base_size=14)
    + theme(
        figure_size=(8, 6),
        plot_background=element_rect(color="#ffffff"),
    )
)
```

![ppdg 1620](img/ppdg_1620.png)

###### 图 16-20. 同一行政区内的行程距离和时长

如你所见，这段代码片段比上一节的示例要长得多。这是因为我们正在更改 Plotnine 使用的许多（合理的）默认设置。根据经验，你想调整的内容越多，需要的代码就越多。

通过反转过滤条件，我们可以研究跨行政区行程的距离和时长之间的关系。由于我们有四个不同的起始行政区，创建四个散点图是合理的。我们使用 `facet_wrap()` 函数来创建四个面板，每个行政区一个。



```
(
    ggplot(
        data=trips_speed.filter(
            pl.col("borough_start") != pl.col("borough_end")
        ).with_columns(
            ("From " + pl.col("borough_start")).alias("borough_start")
        ),
        mapping=aes(x="distance", y="duration", color="borough_end"),
    )
    + geom_point(size=0.25, alpha=0.5)
    + geom_smooth(method="lowess", size=2, se=False, alpha=0.8)
    + xlim(0, 15)
    + ylim(0, 60)
    + scale_color_brewer(type="qualitative", palette="Set1")
    + facet_wrap("borough_start")
    + labs(
        title="跨行政区的行程距离与耗时",
        x="距离 (公里)",
        y="耗时 (分钟)",
        color="到达行政区",
    )
    + theme_linedraw(base_family="Guardian Sans", base_size=14)
    + theme(figure_size=(8, 6), dpi=300)
)
```

```
(
    ggplot(
        data=trips_speed.filter(
            pl.col("borough_start") != pl.col("borough_end")
        ).with_columns(
            ("From " + pl.col("borough_start")).alias("borough_start")
        ),
        mapping=aes(x="distance", y="duration", color="borough_end"),
    )
    + geom_point(size=0.25, alpha=0.5)
    + geom_smooth(method="lowess", size=2, se=False, alpha=0.8)
    + xlim(0, 15)
    + ylim(0, 60)
    + scale_color_brewer(type="qualitative", palette="Set1")
    + facet_wrap("borough_start")
    + labs(
        title="跨行政区的行程距离与耗时",
        x="距离 (公里)",
        y="耗时 (分钟)",
        color="到达行政区",
    )
    + theme_linedraw(base_size=14)
    + theme(figure_size=(8, 6))
)
```

![ppdg 1621](img/ppdg_1621.png)

###### 图 16-21\. 跨行政区的行程距离与耗时

如果你比较上面的两个代码片段，会发现它们共享大量代码。我们只更改了 `ggplot()` 函数的 `data` 参数，在第二个片段中添加了 `facet_wrap` 以创建四个面板，并更新了部分标签。这得益于 Plotnine 的可组合 API。它通过链式调用方法来创建绘图，而不是向一个方法添加关键字参数。

有关 Plotnine 的更多信息，请参阅[其网站](https://plotnine.org)或 [Jeroen 的博客文章：Plotnine：Python 的图形语法](https://jeroenjanssens.com/plotnine)。

#### 使用 Great Tables 美化数据框

到目前为止，我们已经看到了两种表示数据的方式。一方面，是显示原始数据的数据框。另一方面，是显示彩色像素的数据可视化。

还有第三种介于这两个极端之间的数据表示方式。我们指的是表格。Rich Iannone 和 Michael Chow 的 [Great Tables](https://posit-dev.github.io/great-tables/articles/intro.xhtml) 包使你能够创建，嗯，*很棒的*表格。

当表格以清晰、结构化的方式呈现数据时，它就是很棒的。这可能包括：

*   可读的列名

*   格式正确的数值

*   行分组

*   突出重要值的样式

*   标题、标签和脚注等注释

Great Tables 的底层哲学基于一套连贯的表格组件（参见图 16-22）。以数据框作为输入，你可以迭代地链式调用方法来添加元素并应用格式。

![ppdg 1622](img/ppdg_1622.png)

##### 图 16-22\. Great Tables 的组件（经 Great Tables 作者许可转载）

Great Tables 包可以通过 PyPI 安装：

```
%pip install great_tables
```

让我们为一个外观精美的表格准备一个数据框。下面的代码片段计算了每个行政区最繁忙的三个站点：

```
import polars.selectors as cs

busiest_stations = (
    trips.group_by(  
        station=pl.col("station_start"), date=pl.col("datetime_start").dt.date()
    )
    .agg(
        borough=pl.col("borough_start").first(),
        neighborhood=pl.col("neighborhood_start").first(),
        num_rides=pl.len(),
        percent_member=(pl.col("rider_type") == "member").mean(),
        percent_electric=(pl.col("bike_type") == "electric").mean(),
    )
    .sort("date")
    .group_by("station")
    .agg(
        cs.string().first(),
        cs.numeric().mean(),
        pl.col("num_rides").alias("rides_per_day"),  
    )
    .sort("num_rides", descending=True)
    .group_by("borough", maintain_order=True)
    .head(3)
)

busiest_stations
```

```
shape: (12, 7)
┌───────────┬───────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│ borough   │ station   │ neighbor │ num_ride │ percent_ │ percent_ │ rides_pe │
│ ---       │ ---       │ hood     │ s        │ member   │ electric │ r_day    │
│ str       │ str       │ ---      │ ---      │ ---      │ ---      │ ---      │
│           │           │ str      │ f64      │ f64      │ f64      │ list[u32 │
│           │           │          │          │          │          │ ]        │
╞═══════════╪═══════════╪══════════╪══════════╪══════════╪══════════╪══════════╡
│ Manhattan │ W 21 St & │ Chelsea  │ 354.1612 │ 0.913765 │ 0.583606 │ [325,    │
│           │ 6 Ave     │          │ 9        │          │          │ 88, …    │
│           │           │          │          │          │          │ 306]     │
│ …         │ …         │ …        │ …        │ …        │ …        │ …        │
│ Bronx     │ Plaza Dr  │ Mount    │ 31.70967 │ 0.837427 │ 0.948925 │ [30, 19, │
│           │ & W 170   │ Eden     │ 7        │          │          │ … 33]    │
│           │ St        │          │          │          │          │          │
└───────────┴───────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
```

![1](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO74-2)

需要进行这第一次聚合，因为我们希望使用纳米图（我们稍后会介绍）来显示每个站点每天的计数。

![2](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO74-1)

一旦我们使用这些值来创建纳米图，这一列中的值就会变得有意义。

有两种方法可以开始将数据框样式化为 Great Table。首先，使用 Polars 内置的 `df.style` 属性：

```
df.style
```

其次，使用 Great Tables 包中的 `GT()` 函数。为此，需要先导入该函数。

```
from great_tables import GT

GT(df)
```

两种方法都返回一个 `GT` 对象，然后你可以用它来优化表格的外观。在撰写本文时，`df.style` 被 Polars 开发者标记为不稳定，因此我们将第二种方法应用于我们的 `busiest_stations` 数据框。结果如图 16-23 所示。

```
GT(busiest_stations)
```

![ppdg 1623](img/ppdg_1623.png)

##### 图 16-23\. 由 Great Tables 创建的表格

诚然，这个数据框开箱即用看起来并不太好，主要是因为最后一列非常宽。但是，我们现在有了可以迭代优化的基础。下面的代码片段通过各种方法添加了额外的结构和样式：

```
from great_tables import style, md

(
    GT(busiest_stations)
    .tab_stub(rowname_col="station", groupname_col="borough")  
    .cols_label(  
        neighborhood="社区",
        num_rides="日均骑行次数",
        percent_member="会员占比",
        percent_electric="电动自行车占比",
        rides_per_day="每日骑行次数",
    )
    .tab_header(
        title="纽约市最繁忙的自行车站点",
        subtitle="2024 年 3 月，按行政区划分",
    )
    .tab_stubhead(label="站点")
    .fmt_number(columns="num_rides", decimals=1)
    .fmt_percent(columns=cs.starts_with("percent_"), decimals=0)  
    .fmt_nanoplot(columns="rides_per_day", reference_line="mean")
    .data_color(columns="num_rides", palette="Blues")
    .tab_options(row_group_font_weight="bold")
    .tab_source_note(
        source_note=md(
            "数据来源：[NYC Citi Bike](https://citibikenyc.com/system-data)"
        )
    )
)
```



![1](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO75-1)

站点按行政区进行分组，以增加结构层次。

![2](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO75-2)

我们可以为表格列赋予合适的名称，而无需更改底层的 DataFrame。

![3](img/#ch16.xhtml_co_python_polars__the_definitive_guide_CO75-3)

Great Tables 接受列选择器，使我们的代码更加紧凑。

![ppdg 1624](img/ppdg_1624.png)

##### 图 16-24\. 一个显示每个行政区最繁忙的三个站点信息的表格

输出的表格如图 16-24 所示。最右列中的折线图被称为 *nanoplots*。它们可视化了每个站点的每日乘车次数。

将这些方法作为构建模块的一个好处是，你可以快速创建一个初始表格，然后对其进行迭代改进。

### 要点总结

在本章中，我们探讨了几种将 DataFrame 转换为图形和表格的方法。关键要点如下：

*   有许多数据可视化包

*   Polars 具有内置的绘图功能，底层使用 Altair

*   hvPlot 使用 Bokeh、Matplotlib 或 Plotly 来生成图表

*   如果某个数据可视化包尚未完全支持 Polars，你总是可以使用 Pandas

*   Plotnine 是一个基于图形语法的精美数据可视化包，它允许你创建用于探索的临时数据可视化，以及用于交流的高质量图形。

*   表格可以是图表的一个有价值的替代方案，而 Great Tables 可以帮助你制作出外观精美的表格

在下一章中，我们将探讨如何扩展 Polars。

^(1) 我们分部分打印 DataFrame，因为它有 16 列，太宽了。如果你从我们的[公共仓库](https://github.com/jeroenjanssens/python-polars-the-definitive-guide:)打开本章的笔记本，那么当你执行 `trips` 时，你将能够看到完整的 DataFrame。

^(2) 参见 Hadley Wickham 的 [A Layered Grammar of Graphics](http://vita.had.co.nz/papers/layered-grammar.pdf)。

### 第 17 章\. 扩展 Polars

正如你在前面章节中所看到的，Polars 的 API 已经相当广泛，涵盖了广泛的功能。然而，在某些情况下，你可能希望使用自己的自定义功能来扩展 Polars。这可能是因为你有一个特定的用例，而内置函数并未涵盖，或者是因为你想优化代码的性能。

在本章中，你将学习如何：

*   将自定义 Python 函数应用于 Polars 数据

*   注册一个 Polars 命名空间

*   编写 Rust 插件并在 Polars 引擎上运行它们以获得最佳性能

*   在这些插件中使用 Rust crate

#### Python 中的用户定义函数

Polars 拥有一套丰富的表达式，允许你执行各种操作。然而，有时你需要执行的操作未被可用表达式涵盖，或者是由外部包执行的。为了给你这个选项，Polars 允许使用 *用户定义函数* (UDF)。允许你这样做的 Polars 方法有：

*   `Expr.map_elements()`：将 Python 函数应用于 Series 的每个元素

*   `Expr.map_batches()`：将 Python 函数应用于 Series 或 Series 序列

*   `Expr.map_groups()`：将 Python 函数应用于 GroupBy 上下文中的每个组

*   `Expr.pipe()`：将 Python 函数应用于表达式

*   `df.pipe()`：将 Python 函数应用于整个 DataFrame（和 LazyFrame）

让我们深入了解如何使用这些方法将你自己的自定义 Python 函数应用于你的数据。

##### 将函数应用于元素

`Expr.map_elements()` 方法允许你将 Python 函数应用于 Series 中的每个元素，前提是你不需要了解 Series 中其他元素的任何信息。

此示例对包含评论的 DataFrame 文本执行情感分析：

```python
from textblob import TextBlob

def analyze_sentiment(review):
    return TextBlob(review).sentiment.polarity

reviews = pl.DataFrame(
    {
        "reviews": [
            "This product is great!",
            "Terrible service.",
            "Okay, but not what I expected.",
            "Excellent! I love it.",
        ]
    }
)

reviews.with_columns(
    sentiment_score=pl.col("reviews").map_elements(
        analyze_sentiment, return_dtype=pl.Float64
    )
)
```

```
shape: (4, 2)
┌────────────────────────────────┬─────────────────┐
│ reviews                        │ sentiment_score │
│ ---                            │ ---             │
│ str                            │ f64             │
╞════════════════════════════════╪═════════════════╡
│ This product is great!         │ 1.0             │
│ Terrible service.              │ -1.0            │
│ Okay, but not what I expected. │ 0.2             │
│ Excellent! I love it.          │ 0.75            │
└────────────────────────────────┴─────────────────┘
```

在这个例子中，我们使用 `Expr.map_elements()` 方法将 `analyze_sentiment()` 函数应用于 "reviews" Series 中的每个元素。结果值范围从 -1.0（非常负面）到 1.0（非常正面），其中 0.0 表示中性。

##### 将函数应用于 Series

`Expr.map_batches()` 方法允许你将 Python 函数应用于 Series 或 Series 序列。当你需要了解 Series 中其他元素的信息，或者需要同时将函数应用于多个 Series 时，这非常有用。`Expr.map_batches()` 具有以下参数：

*function*

要应用于 Series 的函数。

*return_dtype*

函数返回的 Series 的数据类型。

*is_elementwise*

函数是否可以逐元素应用。（如果可以，它可以在流式引擎中运行，但在 GroupBy 上下文中可能会返回不正确的结果。）

*agg_list*

在 GroupBy 上下文中应用函数之前，将表达式的值聚合到一个列表中。该函数将仅在组列表上调用一次，而不是每个组调用一次。

在下面的示例中，我们将通过将 NumPy 包中的 softmax 归一化函数应用于 Series "feature1" 和 "feature2" 来演示 `Expr.map_batches()` 方法。softmax 归一化函数将数字列表转换为总和为 1 的概率。

```python
import polars.selectors as cs
from scipy.special import softmax

ml_dataset = pl.DataFrame(
    {
        "feature1": [0.3, 0.2, 0.4, 0.1, 0.2, 0.3, 0.5],
        "feature2": [32, 50, 70, 65, 0, 10, 15],
        "label": [1, 0, 1, 0, 1, 0, 0],
    }
)

ml_dataset.select(
    "label",
    cs.starts_with("feature").map_batches(
        lambda x: softmax(x.to_numpy()),
    ),
)
```

```
shape: (7, 3)
┌───────┬──────────┬────────────┐
│ label │ feature1 │ feature2   │
│ ---   │ ---      │ ---        │
│ i64   │ f64      │ f64        │
╞═══════╪══════════╪════════════╡
│ 1     │ 0.143782 │ 3.1181e-17 │
│ 0     │ 0.130099 │ 2.0474e-9  │
│ 1     │ 0.158904 │ 0.993307   │
│ 0     │ 0.117719 │ 0.006693   │
│ 1     │ 0.130099 │ 3.9488e-31 │
│ 0     │ 0.143782 │ 8.6979e-27 │
│ 0     │ 0.175616 │ 1.2909e-24 │
└───────┴──────────┴────────────┘
```

##### 将函数应用于组

`Expr.map_groups()` 方法允许你将 Python 函数应用于 GroupBy 上下文中的每个组。

假设你有一个包含在不同地点测量的温度的 DataFrame，其中美国地点的温度是华氏度，欧洲地点的温度是摄氏度。如果只有温度的变化与你的分析相关，你可以缩放每个组内的特征以使它们具有可比性。为此，我们可以在每个组上使用 Scikit-learn 的 StandardScaler：



#### `@lru_cache`

`@lru_cache` 装饰器来自 Python 的 `functools` 模块，是优化计算密集型函数的便捷工具。通过缓存函数调用的结果，它可以显著减少执行时间，尤其是在函数被重复调用且参数相同时。这在将函数映射到包含重复值的 DataFrame 列时特别有用。`@lru_cache` 存储函数调用的结果。当使用相同参数再次调用函数时，它会从缓存中检索结果，而不是重新计算。

你可以为 `@lru_cache` 装饰器提供一个 `maxsize` 参数，它决定了缓存的结果数量。默认情况下，这被设置为 `128` 个缓存条目，但你可以根据数据大小将其设置得更高以防止缓存未命中，代价是使用更多内存。当缓存满时，`@lru_cache` 会丢弃最近最少使用的条目。如果你想存储所有结果，可以将 `maxsize` 设置为 `None`，但请注意，这样 RAM 可能会很快填满。当不再需要缓存时，你可以使用 `cache_clear()` 函数清除它。

以下是将其应用于之前进行的情感分析的示例：

```python
from functools import lru_cache

from textblob import TextBlob

@lru_cache(maxsize=256)
def analyze_sentiment(review):
    return TextBlob(review).sentiment.polarity

reviews = pl.DataFrame(
    {
        "reviews": [
            "This product is great!",
            "Terrible service.",
            "Okay, but not what I expected.",
            "Excellent! I love it.",
        ]
    }
)

reviews.with_columns(
    sentiment_score=pl.col("reviews").map_elements(
        analyze_sentiment, return_dtype=pl.Float64
    )
)
```

```
shape: (4, 2)
┌───────────────────────┬─────────────────┐
│ reviews               │ sentiment_score │
│ ---                   │ ---             │
│ str                   │ f64             │
╞═══════════════════════╪═════════════════╡
│ This product is grea… │ 1.0             │
│ Terrible service.     │ -1.0            │
│ Okay, but not what I… │ 0.2             │
│ Excellent! I love it… │ 0.75            │
└───────────────────────┴─────────────────┘
```

请注意，在这个最小示例中，它并没有加速执行，因为输入都是唯一的。

##### 将函数应用于表达式

`Expr.pipe()` 提供了一种结构化的方式来将 Python UDF 应用于表达式。Python 函数接收的第一个参数是应用它的表达式，并且期望返回另一个表达式。

一个小例子：

```python
addresses = pl.DataFrame(
    {
        "address": [
            "Nieuwezijds Voorburgwal 147",
            "Museumstraat 1",
            "Oosterdok 2",
        ]
    }
)

def extract_house_number(input_expr: pl.Expr) -> pl.Expr:
    """Extract the house number from an address String"""
    return input_expr.str.extract(r"\d+", 0).cast(pl.Int64)

addresses.with_columns(
    house_numbers=pl.col("address").pipe(extract_house_number)
)
```

```
shape: (3, 2)
┌───────────────────────┬───────────────┐
│ address               │ house_numbers │
│ ---                   │ ---           │
│ str                   │ i64           │
╞═══════════════════════╪═══════════════╡
│ Nieuwezijds Voorburg… │ 147           │
│ Museumstraat 1        │ 1             │
│ Oosterdok 2           │ 2             │
└───────────────────────┴───────────────┘
```

##### 将函数应用于 DataFrame 或 LazyFrame

`df.pipe()` 提供了一种结构化的方式来将 Python 函数应用于整个 DataFrame 或 LazyFrame。两者中，LazyFrame 是推荐的工作方式，因为可以应用优化。提供的函数接收 DataFrame 作为第一个参数。

```python
small_numbers = pl.DataFrame({"ints": [2, 4, 6], "floats": [10.0, 20.0, 30.0]})

def scale_the_input(
    df: pl.DataFrame | pl.LazyFrame, scale_factor: int
) -> pl.DataFrame | pl.LazyFrame:
    """Scales the input by the input factor"""
    return df * scale_factor

small_numbers.pipe(scale_the_input, 5)
```

```
shape: (3, 2)
┌──────┬────────┐
│ ints │ floats │
│ ---  │ ---    │
│ f64  │ f64    │
╞══════╪════════╡
│ 10.0 │ 50.0   │
│ 20.0 │ 100.0  │
│ 30.0 │ 150.0  │
└──────┴────────┘
```

总之，Polars 提供了通过 `Expr.map_elements()`、`Expr.map_batches()`、`Expr.map_groups()`、`Expr.pipe()` 和 `df.pipe()` 将自定义 Python 函数应用于数据的函数。虽然这些用户定义函数允许广泛的自定义，但与原生 Polars 表达式相比，考虑性能缺点很重要。如果你仍然需要使用 Python 函数，但输入通常是相同的，`@lru_cache` 装饰器可以帮助优化重复计算。通过理解和利用这些工具，你可以定制数据转换以满足特定需求，同时保持最佳性能。

#### 注册你自己的命名空间

Polars 已经有许多内置命名空间，例如 `pl.col(…).str.…()` 中的 `str` 表达式命名空间，但你也可以注册自己的自定义命名空间。然后，你可以将自定义函数和表达式注册到该新命名空间。这允许你为用户创建更直观、更友好的 API。

为了创建自定义命名空间，你需要创建一个 Python 类，该类用装饰器装饰，装饰器的级别取决于你想要注册命名空间的级别。这些级别是：

| 上下文 | 装饰器 | 使用示例 |
| --- | --- | --- |
| --- | --- | --- |



#### 自定义命名空间与插件

##### 注册自定义命名空间

| 表达式 | `@pl.api.register_expr_namespace("…")` | `pl.col(…).<namespace>.<function>` |
| --- | --- | --- |
| DataFrame | `@pl.api.register_dataframe_namespace("…")` | `df.<namespace>.<function>` |
| LazyFrame | `@pl.api.register_lazy_frame_namespace("…")` | `lf.<namespace>.<function>` |
| Series | `@pl.api.register_series_namespace("…")` | `col.<namespace>.<function>` |

注册自定义命名空间的方式在所有层级上都是相同的。你需要创建一个类，并使用相应的装饰器进行装饰，然后在该类中定义要注册的函数。

以以下代码片段为例，它为表达式 `pl.col(…).celsius.…()` 注册了一个名为 `celsius` 的自定义命名空间：

```python
@pl.api.register_expr_namespace("celsius")
class Celsius:
    def __init__(self, expr: pl.Expr):
        self._expr = expr

    def to_fahrenheit(self) -> pl.Expr:
        return (self._expr * 9 / 5) + 32

    def to_kelvin(self) -> pl.Expr:
        return self._expr + 273.15
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO76-1)

此行使用名称 `celsius` 注册了自定义表达式命名空间。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO76-2)

类的构造函数接受一个表达式作为输入。这允许你在自定义函数中使用传递给自定义命名空间的表达式。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO76-3)

`Celsius.to_fahrenheit()` 方法接受传递给自定义命名空间的表达式，并返回一个将温度转换为华氏度的新表达式。

然后，你可以在代码中这样使用这个自定义命名空间：

```python
temperatures = pl.DataFrame({"celsius": [0, 10, 20, 30, 40]})

temperatures.with_columns(fahrenheit=pl.col("celsius").celsius.to_fahrenheit())
```

```
shape: (5, 2)
┌─────────┬────────────┐
│ celsius │ fahrenheit │
│ ---     │ ---        │
│ i64     │ f64        │
╞═════════╪════════════╡
│ 0       │ 32.0       │
│ 10      │ 50.0       │
│ 20      │ 68.0       │
│ 30      │ 86.0       │
│ 40      │ 104.0      │
└─────────┴────────────┘
```

此代码片段创建了一个包含 `celsius` 列的 DataFrame，并使用自定义命名空间 `celsius` 将该列中的值转换为华氏度。

##### 自动补全的局限性

由于自定义命名空间不是 Polars 包的一部分，且是在运行时创建的，因此它们不会被类型提示和自动补全识别。这意味着在使用自定义命名空间时，你在笔记本和 IDE 中不会得到任何建议或类型提示。

##### 使用 Rust 编写 Polars 插件

如果你想从 Polars 中榨取最大性能，可以用 Rust 编写自定义插件。这允许 Polars 引擎在运行时*动态链接*你的自定义函数和表达式。动态链接使 Polars 能够将外部代码无缝集成到其包中，而无需重新编译主包。这样，插件就可以利用 Rust 带来的优化、并行性和性能，其运行速度与 Polars 自身的原生函数和表达式一样快，只有最小的开销！这使我们更倾向于使用这种方式来扩展 Polars 的新功能。

为了探索其工作原理，我们将创建一个基本的自定义函数，该函数将 Series 中的所有值替换为 "Hello, world!"。

###### 前提条件

由于你将用 Rust 编写表达式，因此必须先安装 Rust。你可以按照 [Rust 官网](https://www.rust-lang.org/tools/install) 上的说明安装 Rust。要检查是否安装正确，可以运行以下命令：

```bash
! rustc --version
```

如果你看到版本号，就说明一切就绪。

###### 插件项目的结构

一个自定义表达式由一个单独的项目文件夹组成，其中包含几个关键文件：

```
/
├── src
│   ├── expressions.rs
│   └── lib.rs
├── plugin_name
│   └── __init__.py
├── Cargo.toml
```

*   `src/expressions.rs` 包含自定义表达式的 Rust 代码。
*   `src/lib.rs` 包含将自定义表达式定义为库的 Rust 代码。
*   `plugin_name/__init__.py` 包含将函数注册到 Polars 引擎的 Python 代码。
*   `Cargo.toml` 包含 Rust 项目的元数据，例如名称、版本和依赖项。

###### 插件实现

让我们逐步了解这些文件对于一个将 Series 中所有值替换为 "Hello, world!" 的函数会是什么样子。第一个文件包含自定义表达式的 Rust 代码：

`src/expressions.rs`

```rust
use polars::prelude::*;
use pyo3_polars::derive::polars_expr;

#[polars_expr(output_type=String)]
fn hello_world(inputs: &[Series]) -> PolarsResult<Series> {
    // 此函数接受一个 Series 作为输入，并返回一个相同长度的新 Series，
    // 其中所有值都设置为 "Hello, world!"
    let length = inputs[0].len();
    let result: Vec<String> = vec!["Hello, world!".to_string(); length];
    Ok(Series::new("hello_world".into(), result))
}
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO77-1)

这些行导入了 Polars 和 PyO3 Polars Rust 库。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO77-2)

此行的作用类似于 Python 装饰器，允许将 Rust 函数注册为返回 String 数据类型的 Polars 函数，从而使 Polars 引擎能够针对此输出进行优化。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO77-3)

此函数的输入是一个 Series 切片，它返回一个 `PolarsResult<Series>`。`PolarsResult` 是一种可以包含值或错误的类型。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO77-4)

此行获取传入 Series 的长度。

![5](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO77-5)

此行创建一个指定长度的向量，其中每个元素都设置为 "Hello, world!"。

![6](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO77-6)

此行返回一个名为 "hello_world" 的新 Series 和该字符串向量。

接下来是将自定义表达式定义为库的文件：

`src/lib.rs`

```rust
mod expressions;

use pyo3::types::PyModule;
use pyo3::{pymodule, Bound, PyResult};

#[pymodule]
fn hello_world_func(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add("__version__", env!("CARGO_PKG_VERSION"))?;
    Ok(())
}
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO78-1)

此行告诉 Rust 将 `expressions.rs` 文件包含在模块中。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO78-2)

允许 PyO3 在 Python 和 Rust 之间构建接口的导入。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO78-3)

一个 Rust 宏，将后续函数标记为 Python 初始化函数。此代码在初始化模块时被调用。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO78-4)

作为初始化器的函数。

![5](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO78-5)

基于 Cargo 包版本向模块添加版本标签。

![6](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO78-6)

表示函数成功完成。

`plugin_name/__init__.py`

```python
from pathlib import Path

import polars as pl
from polars.plugins import register_plugin_function
from polars.type_aliases import IntoExpr

PLUGIN_PATH = Path(__file__).parent

def hello_world(expr: IntoExpr) -> pl.Expr:
    return register_plugin_function(
        plugin_path=PLUGIN_PATH,
        function_name="hello_world",
        args=expr,
        is_elementwise=True,
    )
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO79-1)



接收一个传递给 Rust 插件的 `IntoExpr` 类型变量，并返回在 Polars 中注册的表达式。`IntoExpr` 代表一个本身就是或可以转换为 Polars 表达式的类型。例如，字符串值可以转换为 `pl.col("column_name")` 表达式。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO79-2)

将插件注册为 Polars 的一个函数。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO79-3)

Rust 插件所在的文件路径。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO79-4)

要注册的 Rust 函数的名称。

![5](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO79-5)

将表达式传递给 Rust 插件。它还允许你向 Rust 插件传递多个参数。

![6](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO79-6)

指定该函数是*逐元素*的，这意味着它独立地对 Series 的每个元素进行操作。这一知识使 Polars 能够触发快速路径算法和优化。

最后是包含 Rust 项目元数据的文件：

`Cargo.toml`

```
[package]
name = "hello_world_plugin"
version = "1.0.0"
edition = "2021"

[lib]
name = "hello_world_func"
crate-type = ["cdylib"]

[dependencies]
polars = { version = "*" }
pyo3 = { version = "*", features = ["extension-module"] }
pyo3-polars = { version = "*", features = ["derive"] }
serde = { version = "*", features = ["derive"] }
```

此文件包含 Rust 项目的元数据。它指定了项目的名称、版本、版本和依赖项。它还指定了库的名称和类型。`[lib]` 部分中的 `name` 字段应与 Rust 项目文件夹的名称匹配（本例中为 `hello_world_func`）。

##### 编译插件

为了使这个基本插件在你的 Python 代码中可用，请运行以下命令编译 Rust 代码：

```
! cd plugins/hello_world_plugin && maturin develop --release
```

```
###### 重置内核以使新插件可用
from IPython.display import display, Javascript

display(Javascript("Jupyter.notebook.kernel.restart()"))
```

###### Release 标志

`--release` 标志会优化编译后的代码以提高性能，但会使编译时间变长。当你对插件进行基准测试时，请始终使用 `--release` 标志。如果你正在开发并希望快速编译代码，可以省略该标志。

###### 性能基准测试

代码编译完成后，你可以粗略地对自定义表达式的性能进行基准测试，以了解其带来的差异，运行以下 Python 代码：

```
import polars as pl
from hello_world_func import hello_world  
import time

lots_of_strings = pl.DataFrame(
    {
        "a": ["1", "2", "3", "4"] * 100_000,
    }
)

times = []
for i in range(10):
    t0 = time.time()
    out = lots_of_strings.with_columns(
        pl.col("a").str.replace_all(r".*", "Hello, world!")
    )
    t1 = time.time()
    times.append(t1 - t0)
print(
    f"Polars native string replace:        {sum(times) / len(times):.5f}"
)  

times = []
for i in range(10):
    t0 = time.time()
    out = lots_of_strings.with_columns(hello_world("a"))  
    t1 = time.time()
    times.append(t1 - t0)
print(f"Our custom made Hello world replace: {sum(times) / len(times):.5f}")
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO80-1)

此行导入自定义函数。导入函数的模块应与 Rust `[lib]` 的 `name` 相同。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO80-2)

我们使用格式说明符来限制 f-string 中结果双精度浮点数小数点后的位数。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO80-3)

此行使用自定义函数将 “a” 列中的所有值替换为 “Hello, world!”

```
Polars native string replace:        0.05415
Our custom made Hello world replace: 0.02429
```

如你所见，自定义表达式比 Polars 原生表达式快约两倍！

###### 注册参数

现在你已经对如何创建自定义表达式有了基本的了解，让我们深入了解使用它们的不同方式。

###### 处理多个输入参数

你可以向 Rust 插件传递多个参数，以创建同时操作多个 Series 的自定义函数。你可以通过在 `register_plugin_function()` 函数的 `args` 参数中传递一个列表来实现这一点。

```
def args_func(arg1: IntoExpr, arg2: IntoExpr) -> pl.Expr:
    return register_plugin_function(
        plugin_path=PLUGIN_PATH,
        function_name="args_func",
        args=[arg1, arg2],
    )
```

此外，你可以通过在 `register_plugin_function()` 函数的 `kwargs` 参数中传递一个字典来向 Rust 插件传递关键字参数，如下所示：

```
def kwargs_func(
    expr: IntoExpr,
    float_arg: float,
    integer_arg: int,
    string_arg: str,
    boolean_arg: bool,
) -> pl.Expr:
    return register_plugin_function(
        plugin_path=PLUGIN_PATH,
        function_name="kwargs_func",
        args=expr,
        kwargs={
            "float_arg": float_arg,
            "integer_arg": integer_arg,
            "string_arg": string_arg,
            "boolean_arg": boolean_arg,
        },
    )
```

确保在 Rust 端标记预期的参数。在那里，你必须定义一个包含预期参数的 Rust `struct`，并使用 `serde` crate 的 `Deserialize` trait 为其添加 Rust 装饰器 `derive`。*crate* 是 Rust 中的一个包，类似于 Python 中的 *package* 或其他语言中的 *library*。

```
// 提供你自己的 kwargs 结构体，具有正确的模式，并在你的插件表达式中接受该类型。
#[derive(Deserialize)]
pub struct MyKwargs {
    float_arg: f64,
    integer_arg: i64,
    string_arg: String,
    boolean_arg: bool,
}

// 如果你想接受 `kwargs`，请在插件的第二个位置定义一个 `kwargs` 参数。
// 你可以提供任何可通过 pickle 协议（在 Rust 端）反序列化的自定义结构体。
#[polars_expr(output_type=String)]
fn append_kwargs(input: &[Series], kwargs: MyKwargs) -> PolarsResult<Series> {
    let input = &input[0];
    let input = input.cast(&DataType::String)?;
    let ca = input.str().unwrap();

    Ok(ca
        .apply_into_string_amortized(|val, buf| {
            write!(
                buf,
                "{}-{}-{}-{}-{}",
                val,
                kwargs.float_arg,
                kwargs.integer_arg,
                kwargs.string_arg,
                kwargs.boolean_arg
            )
                .unwrap()
        })
        .into_series())
}
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO81-1)

*pickle 协议* 描述了用于序列化和反序列化 Python 对象结构的二进制协议。这意味着 Rust 端可以反序列化 Python 对象结构并在 Rust 代码中使用它。*反序列化* 意味着将序列化的数据转换回可用格式。

###### 其他注册参数

你可以提供额外的信息，使 Polars 能够根据插件的运行方式进行优化。例如：

`is_elementwise`

使用自定义表达式最基本的方法是将其逐元素地应用于 Series。这允许高度并行化和快速路径算法，是使用自定义表达式最有效的方式。Python 代码中的 `is_elementwise=True` 标志指定该函数是逐元素的。

###### 适当使用标志



当你没有正确使用 `is_elementwise` 标志时，Polars 不会抛出任何错误，但函数的行为将变得不可预测。这在分组和窗口操作中尤为明显。如果函数不是逐元素的，但被标记为逐元素，函数可能会忽略分组和窗口操作并返回错误的结果。反之，如果函数是逐元素的但未被标记为逐元素，结果同样会出错。

`changes_length`

指示插件是否更改了 Series 的长度。例如，当应用 `df.unique()`、`df.filter()` 和 `df.explode()` 等操作时，结果的长度与输入不同。如果函数更改了 Series 的长度，你应该设置 `changes_length=True`。默认情况下，它被设置为 `False`。

`returns_scalar`

如果函数返回一个包含单个元素的列表，设置 `returns_scalar=True` 将*展开*或解包该列表并返回单个元素。例如，如果你有一个 `sum()` 函数对列表 `[1,2,3]` 中的元素求和，通常它会返回 `[6]`。如果你设置 `returns_scalar=True`，它将返回 `6` 而不带列表。

`cast_to_supertype`

如果你的插件接受多个可以是混合类型的输入参数，你可以设置 `cast_to_supertype=True` 将所有输入转换为相同的类型。这有助于防止类型错误并确保你的函数正确运行。例如，如果函数接受一个 Int64 和一个 Float64 作为输入，设置 `cast_to_supertype=True` 将在运行函数之前将 Int64 转换为 Float64。

`input_wildcard_expansion`

某些表达式代表多个 Series（例如 `pl.col(*)`）。如果你设置 `input_wildcard_expansion=True`，表达式将被展开为输入 Series 的列表。

`pass_name_to_apply`

如果设置为 `True`，在分组操作中传递给函数的 Series 将设置其名称。如果你的自定义插件需要 Series 名称，你可以设置 `pass_name_to_apply=True`。默认情况下这是关闭的，因为它需要为每个组进行额外的堆分配。

###### 使用 Rust Crate

Rust 插件的强大之处之一是，你可以在自定义表达式中使用任何 Rust crate。这允许你在自定义表达式中使用任何 Rust 库，只要它与 Polars 引擎兼容。为了展示这一点，你将创建 `geo` 命名空间，以在以下用例中计算一个点是否落在由点列表构成的多边形内。

###### 用例：Geo

为了总结所有这些知识，你将创建一个自定义的 `geo` 命名空间，其中包含两个函数。一个允许你使用 Rust 插件计算一个点是否落在多边形内，另一个计算两点之间的 haversine 距离。这些是地理空间分析中的常见用例，并展示了如何在自定义表达式中使用 `geo` Rust crate。首先，你将把 `geo` crate 添加到 `Cargo.toml` 文件中。之后，你可以开始编写 Rust 代码来计算一个点是否落在多边形内，以及两点之间的 haversine 距离。之后，你可以使此代码对 Python 可用，然后创建一个自定义命名空间来放置此功能。

###### 添加 Geo Crate

要将 `geo` crate 添加到 Rust 项目，请将其添加到 `Cargo.toml` 文件的 `[dependencies]` 部分：

```
[package]
name = "polars_geo"
version = "1.0.0"
edition = "2021"

[lib]
name = "polars_geo"
crate-type = ["cdylib"]

[dependencies]
geo = "*"
polars = { version = "*" }
pyo3 = { version = "*", features = ["extension-module", "abi3-py38"] }
pyo3-polars = { version = "*", features = ["derive"] }
```

这里你创建了一个名为 `polars_geo` 的新包，并将 `geo` crate 添加到依赖项中。它指向 `polars_geo` 库并指定它是一个 cdylib 库。因为你已将 `geo` crate 添加到依赖项中，它将在构建代码时被下载和编译。现在你可以在 Rust 代码中使用这个添加的 crate。

###### Rust 代码

Rust 代码需要做几件事：获取输入并将其解析为点和多边形，检查点是否落在多边形内，并返回一个布尔值。请系好安全带，因为如果你以前没有使用过 Rust，它可能看起来有点令人生畏。别担心，我们会一步步引导你。让我们从展示 `expressions.rs` 文件开始：

```
use geo::{coord, Contains, Distance, Haversine, Point, Polygon};
use polars::prelude::*;
use polars::series::amortized_iter::AmortSeries;
use pyo3_polars::derive::polars_expr;

fn extract_point(point_opt: Option<AmortSeries>) -> Option<Point> {
    point_opt.and_then(|point| {
        let ca = point.as_ref().f64().ok()?;
        Some(Point::new(ca.get(0)?, ca.get(1)?))
    })
}

fn extract_polygon(polygon_opt: Option<AmortSeries>) -> Option<Polygon> {
    polygon_opt.and_then(|polygon| {
        let lst = polygon.as_ref().list().ok()?;
        let coords: Option<Vec<_>> = lst
            .amortized_iter()
            .map(|coord| {
                let coord_binding = coord?;
                let ca = coord_binding.as_ref().f64().ok()?;
                Some(coord! { x: ca.get(0)?, y: ca.get(1)? })
            })
            .collect();
        coords.map(|c| Polygon::new(c.into(), vec![]))
    })
}

fn geo_point_in_polygon(
    point_opt: Option<AmortSeries>,
    polygon_opt: Option<AmortSeries>,
) -> Option<bool> {
    let point = extract_point(point_opt);
    let polygon = extract_polygon(polygon_opt);
    match (point, polygon) {
        (Some(p), Some(poly)) => Some(poly.contains(&p)),
        _ => None, // Return None if point or polygon extraction fails
    }
}

#[polars_expr(output_type=Boolean)]
fn point_in_polygon(inputs: &[Series]) -> PolarsResult<Series> {
    let point_series = inputs[0].list()?;
    let polygon_series = inputs[1].list()?;

    let out: BooleanChunked = point_series
        .amortized_iter()
        .zip(polygon_series.amortized_iter())
        .map(|(point_opt, polygon_opt)| match (point_opt, polygon_opt) {
            (Some(point), Some(polygon)) => geo_point_in_polygon(Some(point), Some(polygon)),
            _ => None,
        })
        .collect();

    Ok(out.into_series())
}

fn geo_haversine_distance(
    from_opt: Option<AmortSeries>,
    to_opt: Option<AmortSeries>,
) -> Option<f64> {
    let from_point = extract_point(from_opt);
    let to_point = extract_point(to_opt);
    match (from_point, to_point) {
        (Some(from_point), Some(to_point)) => Some(Haversine::distance(from_point, to_point)),
        _ => None, // Return None if point extraction fails
    }
}

#[polars_expr(output_type=Float64)]
fn haversine_distance(inputs: &[Series]) -> PolarsResult<Series> {
    let from_series = inputs[0].list()?;
    let to_series = inputs[1].list()?;

    let out: Float64Chunked = from_series
        .amortized_iter()
        .zip(to_series.amortized_iter())
        .map(|(from_opt, to_opt)| match (from_opt, to_opt) {
            (Some(from_point), Some(to_point)) => {
                geo_haversine_distance(Some(from_point), Some(to_point))
            }
            _ => None,
        })
        .collect();

    Ok(out.into_series())
}
```

这里，`point_in_polygon()` 函数可供 Polars 用作插件。它利用了 3 个辅助函数从输入中提取值，然后使用 `geo` 方法 `contains()` 来查看点是否落在多边形内。

让我们逐步讲解这段代码：

```
use geo::{coord, Contains, Distance, Haversine, Point, Polygon}; 
use polars::prelude::*; 
use polars::series::amortized_iter::AmortSeries; 
use pyo3_polars::derive::polars_expr; 
```

这些是导入，在 Rust 中称为 *use 声明*。

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO82-1)

从 `geo` crate 导入必要的组件，以计算点是否在多边形内。




![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO82-2)

从 Polars 库导入常用项，例如 `Series` 和 `PolarsResult`。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO82-3)

从 Polars 库导入 `AmortSeries` 结构体，以便更高效地遍历 Series。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO82-4)

从 PyO3 Polars 库导入 `polars_expr` 宏，用于定义带有 Python 绑定的自定义表达式。

下一段代码定义了从 Series 中提取点的辅助函数：

```rust
fn extract_point(point_opt: Option<AmortSeries>) -> Option<Point> { 
    point_opt.and_then(|point| { 
        let ca = point.as_ref().f64().ok()?; 
        Some(Point::new(ca.get(0)?, ca.get(1)?)) 
    })
}
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO83-1)

此函数接受一个可能包含点的 Series 作为输入。它返回一个 `Point` 结构体，该结构体在 `geo` crate 中定义。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO83-2)

该函数使用 `and_then()` 方法来解包 `Option` 并对值应用一个闭包。*闭包*是一个可以从其定义环境中捕获变量的函数。你可以将其视为 Python 中的 lambda 函数。`Option` 是一种可以拥有值或没有值（此时为 `None`）的类型。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO83-3)

该函数尝试将 Series 转换为 `f64` 类型，并返回一个 `f64` 类型的 `Option`。如果转换失败，则返回 `None`。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO83-4)

如果能成功检索到 x 和 y 坐标，该函数将使用它们创建一个新的 Point 结构体。

下一段代码定义了从 Series 中提取多边形的辅助函数：

```rust
fn extract_polygon(polygon_opt: Option<AmortSeries>) -> Option<Polygon> {
    polygon_opt.and_then(|polygon| {
        let lst = polygon.as_ref().list().ok()?; 
        let coords: Option<Vec<_>> = lst
            .amortized_iter() 
            .map(|coord| {
                let coord_binding = coord?;
                let ca = coord_binding.as_ref().f64().ok()?; 
                Some(coord! { x: ca.get(0)?, y: ca.get(1)? })
            })
            .collect();
        coords.map(|c| Polygon::new(c.into(), vec![])) 
    })
}
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO84-1)

该函数不是将列表输入解析为浮点数，而是将其解析为列表，因为此输入是一个坐标列表（`list[list[f64]]`）。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO84-2)

使用 `amortized_iter()` 方法以高效方式遍历列表。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO84-3)

读取坐标并将其转换为 Float64 的 Series。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO84-4)

当所有坐标都成功解析后，将使用这些坐标创建一个新的 Polygon 结构体。

既然你可以创建点和多边形了，现在是时候检查点是否落在多边形内了。这通过以下辅助函数完成：

```rust
fn geo_point_in_polygon(
    point_opt: Option<AmortSeries>,
    polygon_opt: Option<AmortSeries>,
) -> Option<bool> {
    let point = extract_point(point_opt); 
    let polygon = extract_polygon(polygon_opt); 
    match (point, polygon) { 
        (Some(p), Some(poly)) => Some(poly.contains(&p)), 
        _ => None, 
    }
}
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO85-1)

从输入中提取点。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO85-2)

从输入中提取多边形。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO85-3)

`match` 语句是一种控制流结构，它将一个值与一系列模式进行比较，然后根据匹配的模式执行代码。在这种情况下，它检查点和多边形是否都已成功提取。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO85-4)

如果是这样，它将返回点是否落在多边形内。

![5](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO85-5)

如果不是，则返回 `None`。

最后一步是创建使用这些辅助函数来检查点是否落在多边形内的自定义表达式：

```rust
#[polars_expr(output_type=Boolean)] 
fn point_in_polygon(inputs: &[Series]) -> PolarsResult<Series> { 
    let point_series = inputs[0].list()?; 
    let polygon_series = inputs[1].list()?;

    let out: BooleanChunked = point_series 
        .amortized_iter() 
        .zip(polygon_series.amortized_iter()) 
        .map(|(point_opt, polygon_opt)| match (point_opt, polygon_opt) {
            (Some(point), Some(polygon)) => geo_point_in_polygon(Some(point), Some(polygon)), 
            _ => None, 
        })
        .collect();

    Ok(out.into_series()) 
}
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO86-1)

`polars_expr` 宏用于定义带有 Python 绑定的自定义表达式。它指定表达式的输出类型为 Boolean。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO86-2)

该函数接受一个 Series 切片作为输入，并返回一个 `PolarsResult<Series>`。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO86-3)

尝试将输入转换为列表。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO86-4)

创建一个新的 `BooleanChunked` 来存储结果。

![5](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO86-5)

高效地遍历点 Series。

![6](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO86-6)

将点和多边形 Series 拉链式组合在一起，以便可以对每一对应用 `geo_point_in_polygon()` 函数。

![7](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO86-7)

如果点和多边形都已成功提取，则对每一对点和多边形应用 `geo_point_in_polygon()` 函数。

![8](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO86-8)

如果点或多边形提取失败，则返回 `None`。

![9](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO86-9)

使用 `Ok` 类型返回结果，表示操作成功。

完成点在多边形内的检查后，我们可以转向 Haversine 距离。Haversine 公式根据给定的经度和纬度计算球面上两点之间的大圆距离。`geo` crate 也支持这种距离度量，因此我们将使用该实现。

```rust
fn geo_haversine_distance(
    from_opt: Option<AmortSeries>,
    to_opt: Option<AmortSeries>,
) -> Option<f64> {
    let from_point = extract_point(from_opt); 
    let to_point = extract_point(to_opt);
    match (from_point, to_point) { 
        (Some(from_point), Some(to_point)) => Some(Haversine::distance(from_point, to_point)),  
        _ => None, // 如果点提取失败则返回 None
    }
}
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO87-1)

使用 `extract_point` 辅助函数将“起点”提取为 `Point<f64>`。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO87-2)

匹配可选点的元组，以处理提取可能失败的情况。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO87-3)




如果两个点都成功提取，则使用 `geo` crate 中的 `haversine_distance` 方法计算它们之间的 Haversine 距离，并将结果包装在 `Some(f64)` 中返回。

```rust
#[polars_expr(output_type=Float64)] 
fn haversine_distance(inputs: &[Series]) -> PolarsResult<Series> { 
    let from_series = inputs[0].list()?; 
    let to_series = inputs[1].list()?;

    let out: Float64Chunked = from_series
        .amortized_iter() 
        .zip(to_series.amortized_iter()) 
        .map(|(from_opt, to_opt)| match (from_opt, to_opt) { 
            (Some(from_point), Some(to_point)) => { 
                geo_haversine_distance(Some(from_point), Some(to_point))
            }
            _ => None, 
        })
        .collect();

    Ok(out.into_series()) 
}
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO88-1)

装饰器，表明该函数是一个 Polars 表达式，且其输出类型为 `Float64`。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO88-2)

定义将被注册为 Polars 表达式的主函数。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO88-3)

获取输入系列并确保其为列表类型。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO88-4)

高效地遍历点 `Series`。

![5](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO88-5)

将“起点”和“终点”迭代器配对，以一起处理对应的元素。

![6](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO88-6)

遍历每一对可选点，匹配它们的选项。

![7](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO88-7)

如果两个点都是 `Some`，则调用 `geo_haversine_distance` 函数来计算距离。

![8](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO88-8)

如果任一点为 `None`，则为该元素返回 `None`。

![9](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO88-9)

将生成的 `Float64Chunked` 转换为 `Series` 并包装在 `PolarsResult` 中。

这段 Rust 代码现在已准备好编译并在 Python 中使用。

当你在 Rust 项目文件夹中运行 `maturin develop` 时，代码会被编译并可供 Python 使用。如果你想优化性能，可以运行 `maturin develop --release` 来启用所有优化——代价是更长的构建时间。由于我们将在下一节中使用该插件，我们将构建一个 release 版本以获得优化的速度。

```bash
! cd plugins/polars_geo && maturin develop --release
```

```python
###### 并重置内核以使新插件可用
from IPython.display import display, Javascript

display(Javascript("Jupyter.notebook.kernel.restart()"))
```

###### Python 代码

既然 Rust 代码已准备就绪，你可以创建一个 Python 文件，将自定义表达式注册到 Polars。为此，你需要在 `polars_geo` 文件夹中放置一个文件，并将其命名为 `__init__.py`。

```python
from pathlib import Path

import polars as pl
from polars.plugins import register_plugin_function
from polars.type_aliases import IntoExpr

PLUGIN_PATH = Path(__file__).parent

def point_in_polygon(point: IntoExpr, polygon: IntoExpr) -> pl.Expr:
    return register_plugin_function(
        plugin_path=PLUGIN_PATH,
        args=[point, polygon],
        function_name="point_in_polygon",
        is_elementwise=True,
    )

def haversine_distance(from_point: IntoExpr, to_point: IntoExpr) -> pl.Expr:
    return register_plugin_function(
        plugin_path=PLUGIN_PATH,
        args=[from_point, to_point],
        function_name="haversine_distance",
        is_elementwise=True,
    )
```

就像之前的“hello world”示例一样，这个文件将自定义表达式注册到 Polars。这里的区别在于它们都接受两个参数，这就是为什么函数接受两个 `IntoExpr` 参数。`args` 关键字是这些参数的列表，它们被传递给 Rust 插件。然而，该文件包含的内容不止上面所示。它还包含将其注册到自定义命名空间的代码。这并非插件特有，可用于任何代码。让我们向你展示如何操作。

###### 创建自定义命名空间

既然你已经有了可用的 Rust 插件，你可以将其包装在一个自定义命名空间中。这样，你就可以像 Polars 内部那样组织和分组相关的方法，例如用于字符串的 `pl.col(…).str.<method>`。在这种情况下，你将创建 `geo` 命名空间，其中将包含一个使用你的 Rust 插件的函数。首先，注册这个自定义命名空间：

```python
import polars as pl
import coordinates_plugin_py as coord

@pl.api.register_expr_namespace("geo")  
class Geo:
    def __init__(self, input_expression: pl.Expr):  
        self._input_expression = input_expression

    def point_in_polygon(
        self, polygon: list[list[pl.Float64]]
    ) -> pl.Expr:  
        return point_in_polygon(self._input_expression, polygon)

    def haversine_distance(self, to_point: list[pl.Float64]) -> pl.Expr:  
        return haversine_distance(self._input_expression, to_point)
```

![1](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO89-1)

使用 `geo` 关键字将类注册为命名空间。

![2](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO89-2)

`__init__` 存储表达式将接收的输入。在这种情况下，该函数旨在对包含点的 `Series` 进行调用。这意味着包含点的表达式将作为输入接收，而生成多边形的表达式将是后续函数的输入。

![3](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO89-3)

你的 `geo` 命名空间中的这个函数将调用你的 Rust 代码，以检查它是否位于由函数输入构建的多边形内。

![4](img/#ch17.xhtml_co_python_polars__the_definitive_guide_CO89-4)

而这个函数将调用 Rust 代码来计算两点之间的 Haversine 距离。

通过一个小的测试脚本，你可以检查插件是否按预期工作。让我们从一个 `DataFrame` 开始，其中包含一个应为 `true` 的案例、一个应为 `false` 的案例，以及一个应为 `null` 的无效案例。

```python
points_and_polygons = pl.DataFrame(
    {
        "point": [[5.0, 5.0], [20.0, 20.0], [20.0, 20.0]],
        "polygon": [
            [[0.0, 0.0], [10.0, 0.0], [10.0, 10.0], [0.0, 10.0]],
            [
                [0.0, 0.0],
                [10.0, 0.0],
                [10.0, 10.0],
            ],
            [[0.0, None], [10.0, 0.0], [10.0, 10.0], [0.0, 10.0], [0.0, 0.0]],
        ],
    }
)
```

现在唯一剩下的就是在你的命名空间中调用该函数。鼓声响起…​

```python
from plugins.polars_geo import polars_geo

###### 应用 point_in_polygon 函数
points_and_polygons.with_columns(
    pl.col("point").geo.point_in_polygon(pl.col("polygon")).alias("in_polygon")
)
```

```
shape: (3, 3)
┌──────────────┬───────────────────────┬────────────┐
│ point        │ polygon               │ in_polygon │
│ ---          │ ---                   │ ---        │
│ list[f64]    │ list[list[f64]]       │ bool       │
╞══════════════╪═══════════════════════╪════════════╡
│ [5.0, 5.0]   │ [[0.0, 0.0], [10.0, … │ true       │
│ [20.0, 20.0] │ [[0.0, 0.0], [10.0, … │ false      │
│ [20.0, 20.0] │ [[0.0, null], 10.0,… │ null       │
└──────────────┴───────────────────────┴────────────┘
```

如果一切正常，这个输出应该会从函数调用中产生。这就是你如何在不牺牲性能的情况下，用特殊功能扩展 Polars。这可能是一次冒险，但绝对值得。

我们在[第 1 章的案例研究中使用了 Haversine 距离。



如果你想深入了解如何创建这类自定义功能，我们推荐 [Marco Gorelli 的插件教程](https://marcogorelli.github.io/polars-plugins-tutorial/)。

##### 面向专业人士的字符串技巧

如果你想开始开发处理字符串的插件，`apply_to_buffer()` 是一个辅助方法，它会创建一个可重复使用的缓冲区来写入字符串，从而节省堆内存分配并显著提升性能。

##### 要点回顾

在本章中，你学习了如何用自定义功能扩展 Polars 的标准功能。关键要点如下：

*   你可以通过 `Expr.map_elements()`、`Expr.map_batches()`、`Expr.map_groups()`、`Expr.pipe()` 和 `df.pipe()` 将自定义 Python 函数应用于你的数据。

*   可以在 Python 中注册自定义的 Polars 命名空间。

*   为了获得最佳性能，你可以创建 Rust 插件并在 Python 中使用它们。

*   甚至可以在你的自定义插件中使用 Rust crate。

*   有一些技巧可以优化你的自定义插件以提升性能。

下一章将深入探讨 Polars 的内部原理，解释其底层工作机制，以便你编写出永远不会拖慢速度的代码。

^(1) 较新版本的 Python 将拥有无 GIL 的解释器，但这并不意味着 Python 会自动利用多核优势。

### 第 18 章\. Polars 内部原理

在本章中，我们将深入探讨 Polars 的内部工作原理，揭示使其成为如此强大高效的数据处理包的机制。在整本书中，你已经多次遇到对本章的引用，以更全面地理解 Polars 的功能。

在本章中，你将了解到：

*   Polars 的架构

*   底层的一些技术

*   使 Polars 实现高性能的一些优化

*   用于分析和测试代码的工具，确保你能最大限度地优化数据处理任务

本章中使用的数据集可以根据 第 2 章 中的说明进行设置。

在本章结束时，你将更深入地理解使 Polars 快速高效的工程设计，并掌握如何利用这些内部机制来处理自己的数据处理任务的实用知识。

#### Polars 的架构

一切始于你的代码。你输入的代码使用的是 Polars 的*领域特定语言*（或 DSL）。这种 DSL 允许你以声明式的方式定义**应该做什么**。

然后，DSL 被转换为*中间表示*（IR），这是对需要完成的工作的更抽象的表示。你可以通过调用 `lf.explain()` 来查看其字符串表示形式，或者使用 `lf.show_graph()` 来可视化它。IR 被表示为一个*有向无环图*（DAG），其中每个节点代表一个计算，边代表数据流。除了定义计算之外，IR 还包含了关于数据类型和形状的信息，以支持优化器。这还允许 Polars 在执行代码之前确定操作是否会导致错误并返回错误信息，从而减少调试时间。

然后，IR 被传递给*优化器*。优化器对 IR 应用一组规则来简化计算。它可以移除不必要的计算、重新排序，甚至用更高效的计算替换它们。有关应用何种优化的更多信息，你可以查看下面的 “查询优化” 部分。

优化器完成工作后，优化后的 IR 被传递给*引擎*。引擎负责**如何**执行计算。Polars 有几种引擎可供选择。目前可用的是 CPU 上的全批处理内存引擎和流式引擎，以及 GPU 全批处理引擎。CPU 内存引擎是默认引擎，在未指定其他引擎时使用。当数据太大无法放入内存时，可以使用流式引擎。当数据足够小可以放入 GPU 的显存且操作适合 GPU 加速时，可以使用 GPU 引擎。我们将在 附录 A 中更详细地讨论 GPU 引擎。

然后，引擎执行计算并返回结果。该结果默认保存在 RAM 中，但也可以写入磁盘。

你可以在 图 18-1 中看到一个图表，展示了这些层次及其相互连接。

![ppdg 1801](img/ppdg_1801.png)

##### 图 18-1\. Polars 架构的概念层次

这种架构使 Polars 能够尽可能快地执行查询。这与数据在内存中的存储方式是相辅相成的。

#### Arrow

Polars 高效的核心在于其内存管理系统，该系统建立在 Apache Arrow 项目之上。

Arrow [自我描述](https://arrow.apache.org/)为“一个用于内存分析的跨语言开发平台”。它定义了一种“与语言无关的列式内存格式，用于扁平和分层数据，组织方式旨在支持在现代硬件（如 CPU 和 GPU）上进行高效的分析操作。”Arrow 开箱即带来了一些优势。

首先，它使用列式格式。列式格式支持顺序访问或扫描的数据邻接性，优化了在连续块中读取大量数据的过程。这样，你可以以大的、连续的块来存储和读取数据。

除此之外，这种连续的列式布局对向量化友好。它还允许你使用现代的单指令多数据（SIMD）操作，这些操作可以同时对多个数据点执行相同的操作。

为了详细阐述这些优势，我们将引入一个文件柜的比喻，如 图 18-2 所示。

![ppdg 1802](img/ppdg_1802.png)

##### 图 18-2\. Arrow 内存缓冲区及其对计算的优势

想象一个文件柜，你把销售档案存放在里面。在基于行的格式中，文件柜的每个抽屉都包含关于单次销售的所有数据：销售对象、销售的商品、销售价格以及销售时间。如果你总是想挖掘每次销售的所有信息，将所有信息捆绑在一起是实用的。

然而，在分析查询中，更常见的是查找销售档案的特定部分。例如，你可能想要一份关于你前五大客户的报告。这样你就知道应该对哪些客户投入额外精力并加以优待。如果你按照基于行的方式整理文件柜，每个抽屉包含一个客户的文件，那么你将不得不打开每一个抽屉来查看客户和每次销售的总价。

当你按照基于列的方式整理文件柜时，每个抽屉包含一个单一的数据类别。这意味着其中一个抽屉将包含所有客户，另一个抽屉将包含所有销售价格。

顺序读取意味着你可以从抽屉中的第一个文件开始，一直读到下一个，直到抽屉末尾。这加快了速度，因为你不必关闭抽屉，去另一个抽屉，打开它，然后寻找相关文件。从价格抽屉中，你可以确定最大客户的档案 ID。为了知道客户是谁，你去名字抽屉，浏览文件，直到找到与档案 ID 匹配的五个名字。这意味着你只需要打开两个抽屉，而不是所有抽屉，为你节省了大量的麻烦和时间。



正是由于这种列式存储格式，Arrow 提供了 O(1) 或 *常数时间* 的随机访问。这意味着无论数据集变得多大，访问任何单个数据点所需的时间都保持不变。在我们的文件柜类比中，这就好比我们确切知道每条信息存储的位置：不仅是哪个抽屉，还包括抽屉里的具体位置。这意味着你不必翻遍抽屉去寻找相关数据。对于需要在大型数据集中访问特定数据点的操作来说，这是一个显著的性能优势。

Arrow 支持多种流行语言的实现。在撰写本文时，这些语言包括 C/GLib、C++、C#、Go、Java、JavaScript、Julia、MATLAB、Python、R、Ruby 和 Rust。不同语言的实现程度可能有所不同：例如，`Float16` 数据类型并非在所有语言中都已实现。

多种语言的实现让你能够使用共享的可变数据集，而无需进行序列化或反序列化。通常，不同语言在内存中表示数据的方式不同。这意味着为了在两种语言之间匹配数据，你首先必须从一种格式反序列化数据，然后将其序列化为另一种格式。这个转换步骤需要时间。Arrow 通过允许所有支持的实现和语言以统一的方式与同一数据集通信来避免这一点。共享可变数据集被称为 *进程间通信* (IPC)。Arrow 支持在同一进程内进行零拷贝数据读取，无需序列化/反序列化开销。你可以在 Polars 中读取一个文件，并将其传递给其他支持 Arrow 的库，例如 Great Tables、hvPlot 或 Altair，而无需将其转换为不同的格式。

#### 多线程计算与 SIMD 操作

Polars 从设计之初就旨在利用现代硬件的优势，例如具有多个核心、可以运行多个线程的 CPU，以及可以并行运行数千个基本任务的 GPU。这开启了同时运行多个计算的可能性。

Python 有一个 *全局解释器锁* (GIL)，它阻止多个线程同时执行 Python 代码。^(1) 这样做的好处是简化了实现并使单线程运行更快。然而，它阻止了 Python 充分利用多个核心。如果你有一个进行大量计算的 Python 程序，它将只使用 CPU 的一个核心。为了解决这个问题，Polars 的核心是用 Rust 编写的，Rust 没有这个问题（除了其他性能优势，例如更快的字节码）。Polars 可以并行运行多个计算，因此你可以利用所有可用的核心。

Polars 利用多核的一种方式是使用 SIMD 操作。通过将数据在内存中排列整齐，或对其进行 *向量化*，具有多个计算核心的计算机可以同时对多个数据点执行相同的指令。它的起源可以追溯到图形处理的早期，当时经常需要对大量像素同时执行相同的操作。例如，屏幕闪烁会导致所有图片同时增加亮度。如今，SIMD 操作也可以应用于数据，Polars 利用这一点来加速其计算。

#### 内存中的字符串数据类型

在 第 4 章 中，我们介绍了字符串数据类型。字符串的挑战之一是其可变长度。例如，整数是固定长度的：你可以通过将整数的大小加到当前内存地址来计算下一个整数的内存地址。字符串则不然。字符串的长度无法预先知道，因此无法仅从数据缓冲区预测下一个字符串的内存地址。这意味着字符串必须以不同于整数的方式存储：连续地存储在数据缓冲区中。*连续内存* 是一个长内存块，所有值都连续存储。

视图布局存储了字符串值的几个属性：

*   字节 0 到 3 存储字符串的长度。

*   字节 4 到 7 存储字符串前四个字节的副本。这允许进行“快速路径”或优化，因为这四个字节通常包含进行快速比较所需的信息。

*   字节 8 到 11 存储字符串所在数据缓冲区的索引。

*   字节 12 到 15 存储 *偏移量*：字符串在该数据缓冲区中的起始位置。

有了所有这些信息，你无需在内存中搜索即可从数据缓冲区中检索字符串！

Polars 对于长度小于 12 字节的字符串还有另一种优化。在这种情况下，字符串直接存储在视图布局本身中，而不是存储在数据缓冲区中。这被称为 *内联*。当长度最多为 12 字节时，字符串可以存储在长度之后的 12 个字节中。这避免了 Polars 分配内存和在数据缓冲区中搜索的开销，这两者都是代价高昂的操作。

图 18-3 使用 Polars 开发者喜欢的乐队来说明这种存储方式的工作原理。“Aerosmith” 适合内联存储，因此不在数据缓冲区中。“Toots and the Maytals” 存储在数据缓冲区中，起始于 “The Velvet UnderGround” 之后的第 22 个位置（第一个位置为 0）。

![ppdg 1803](img/ppdg_1803.png)

##### 图 18-3\. 短字符串和长字符串在内存中的存储方式

#### Series 中的 ChunkedArray

在 第 4 章 中，我们介绍了 Series 数据结构。然而，这还不是 Polars 中最低级别的数据结构。每个 Series（以及 DataFrame 中的每一列）在内部都表示为一个 *ChunkedArray*。

ChunkedArray 是一个数据数组序列的容器类。使用分块数组而不是包含所有数据的单个数组可以实现多种优化，包括优化的内存管理。当你向分块数组添加数据时，数据被添加到现有对象中。这样 Polars 就不必将数据复制到新对象或对旧对象进行垃圾回收，从而节省时间。此外，Polars 允许将数据分成可以单独和并行操作的块，以最大化性能。每个块可以由不同的 CPU 核心处理，从而显著加快计算速度。

#### 分块数据

管理分块优化了 Polars 处理数据的方式。*重新分块* 是更改 ChunkedArray 分块大小的过程。在 Polars 中，重新分块通常指将所有数据放入单个块中。在每个块内，数据在内存中保持连续。在即时模式下，读取数据后，数据会自动重新分块。Polars 假设在即时模式下用户希望对数据进行分析。通常，同一个数据框会被查询多次，因此重新分块所花费的额外时间是值得的。使用惰性求值时，优化器决定何时重新分块。

通常，除了在进行基准测试时，你不需要考虑这一点。在这种情况下，了解当你在操作中将 `rechunk` 参数设置为 `True` 时，实际上发生了两个操作，这很有帮助。

#### 查询优化

在 第 5 章 中，我们讨论了惰性 API 如何优化查询，但没有详细说明其工作原理。

在撰写本文时，下表概述了 Polars 应用的大多数优化：

| 优化 | 解释 |
| --- | --- |
| 谓词下推 | 尽早应用过滤器，在 *扫描级别*。 |
| 投影下推 | 在 *扫描级别* 仅选择所需的列。 |



| 切片下推 | 仅从`扫描层`加载所需的`切片`。不物化切片输出（例如 `lf.head(10)`）。 |

| 公共子计划消除 | 缓存查询计划中被多个子树使用的子树或文件扫描。 |

| 表达式简化 | 各种优化，例如常量折叠和用更快的替代方案替换昂贵的操作。 |

| 连接排序 | 估算应首先执行的连接分支，以减少内存压力。 |

| 类型强制转换 | 强制转换类型，使操作成功并在最小所需内存上运行。 |

| 基数估算 | 估算基数，以确定最优的分组策略。 |

让我们更详细地探讨其中一些优化。

##### LazyFrame 扫描层优化

第一组优化考虑了扫描层的数据加载。`扫描层`是 Polars 从其源读取数据的执行层。这些优化专注于完全避免读取不会被使用的数据。

`投影下推`意味着通过将列选择尽可能向上游移动来优化查询。这可以防止未使用的列被读入内存。

在这个例子中，我们将探索本书其他地方使用的出租车数据集。我们仍然试图找出按每行驶距离收入计算的前三大供应商。不过，这次我们将使用惰性 API：

```
taxis = pl.scan_parquet("data/taxi/yellow_tripdata_*.parquet")  
taxis.select(pl.col("trip_distance")).show_graph() 
```

![1](img/#ch18.xhtml_co_python_polars__the_definitive_guide_CO90-1)

`pl.scan_parquet()` 不会立即从磁盘读取文件。相反，它返回一个 `LazyFrame`，只扫描相关的元数据，例如模式以及行数和列数。`LazyFrame` 暴露了 Polars 的惰性 API。可用的方法实际上相同，区别在于它只在调用 `lf.collect()` 时才执行。

![2](img/#ch18.xhtml_co_python_polars__the_definitive_guide_CO90-2)

这仅选择 `trip_distance` 列，然后使用 `lf.show_graph()` 打印查询计划，以便您可以看到查询引擎中发生了什么。您可以看到在 `π` 后面，19 列中只有 1 列会被读入内存。

![ppdg 1804](img/ppdg_1804.png)

###### 图 18-4. 扫描出租车数据集并选择单列时生成的查询计划

此图显示了`查询计划`。查询计划是一个树结构，显示了为获取结果将执行的步骤。它需要一些解释：

*   执行的第一步是底部的步骤，因此请从下到上阅读查询计划。

*   每个框对应查询计划中的一个阶段。在这种情况下，我们只有一个步骤，即扫描 parquet 文件。在后面的示例中，您将看到更多步骤。

*   `σ` 代表 `selection`，表示任何行过滤条件。

*   `π` 代表 `projection`，表示选择列的子集。

在图 18-4 中，您可以看到 `π` 包含从 19 个可用列中选择 1 列。在图 18-5 中，您可以看到 `σ` 包含对 `trip_distance` 列的过滤。

接下来是下一个优化，`谓词下推`类似于投影下推，但它专注于过滤行而不是选择列。这有助于避免读取不需要的行。

```
taxis.filter(pl.col("trip_distance") > 10).show_graph()
```

![ppdg 1805](img/ppdg_1805.png)

###### 图 18-5. 过滤 trip_distance 列中的值时生成的查询计划

上面的代码过滤 `trip_distance` 列中大于 10 的值。在图图 18-5 中，您可以看到 `σ` 后面的过滤器。此过滤器将逐行应用。

最后一个优化是`切片下推`，它仅从扫描层（数据被读入内存的地方）加载所需的数据切片。与谓词下推类似，它防止读取未使用的行，但不是基于过滤器读取行，而是基于它们是否属于特定数据块来读取行，使用此命令：

```
taxis.head(2).collect()
```

```
shape: (2, 19)
┌──────────┬────────────┬────────────┬───┬────────────┬────────────┬───────────┐
│ VendorID │ tpep_picku │ tpep_dropo │ … │ total_amou │ congestion │ airport_f │
│ ---      │ p_datetime │ ff_datetim │   │ nt         │ _surcharge │ ee        │
│ i64      │ ---        │ …          │   │ ---        │ ---        │ ---       │
│          │ datetime[n │ ---        │   │ f64        │ f64        │ f64       │
│          │ s]         │ datetime[n │   │            │            │           │
│          │            │ s]         │   │            │            │           │
╞══════════╪════════════╪════════════╪═══╪════════════╪════════════╪═══════════╡
│ 1        │ 2022-01-01 │ 2022-01-01 │ … │ 21.95      │ 2.5        │ 0.0       │
│          │ 00:35:40   │ 00:53:29   │   │            │            │           │
│ 1        │ 2022-01-01 │ 2022-01-01 │ … │ 13.3       │ 0.0        │ 0.0       │
│          │ 00:33:43   │ 00:42:07   │   │            │            │           │
└──────────┴────────────┴────────────┴───┴────────────┴────────────┴───────────┘
```

此操作仅在扫描层获取数据的前两行，并收集帧，该帧作为 `DataFrame` 返回。

这些下推完全防止了在实现最终结果不需要的数据上执行后续应用的转换。

##### 其他优化

其他优化更侧重于高效计算。其中一个优化是`公共子计划消除`。`子计划`或`子树`是查询计划中的一组步骤。当某些操作或文件扫描被查询计划中的多个子树使用时，Polars 会缓存结果以便轻松重用。让我们从一个使用相同底层帧的查询开始。如果没有优化，它将为每个操作树单独计算相同的集合：

```
values = pl.LazyFrame({"value": [10, 20, 30, 40, 50, 60]})

common_subplan = values.with_columns(pl.col("value") * 2)

branch1 = common_subplan.select(value2=pl.col("value") / 2)
branch2 = common_subplan.select(value3=pl.col("value") * 2)

combined = pl.concat([branch1, branch2])

combined.show_graph(optimized=False)
```

![ppdg 1806](img/ppdg_1806.png)

###### 图 18-6. 未优化的查询计划

但当我们开启优化时，Polars 只计算一次重复的树，并缓存结果供不同的后续操作重用现有结果：

```
combined.show_graph()
```

![ppdg 1807](img/ppdg_1807.png)

###### 图 18-7. 优化后的查询计划

这节省了从磁盘读取的时间，并可以防止重复工作！

##### 暗中惰性

在许多情况下，惰性 API 实际上在底层调用惰性 API 并立即收集结果。这样做的好处是优化器仍然可以在查询本身内进行优化。此外，对于维护者来说更容易，因为惰性 API 的方法是惰性 API 的薄包装器，消除了代码重复。

另一个优化是`聚类 with_columns`。当您连续使用多个 `lf.with_columns()` 调用时，Polars 将尝试减少调用次数并移除那些从未使用的调用。每个单独的 `lf.with_columns()` 调用必须顺序发生，如果它们可以并行完成，这可能成为性能瓶颈。

让我们创建一个包含一些 BMI 数据的小型示例 `DataFrame`：

```
bmi = pl.LazyFrame(
    {"weight_kg": [70, 80, 60, 90], "length_cm": [175, 180, 160, 190]}
)
```

我们可以开始在 `lf.with_columns()` 中应用一些语句，如下所示：



```
bmi = (
    bmi.with_columns(weight_per_cm=pl.col("weight_kg") / pl.col("length_cm"))
    .with_columns(weight_kg_average=pl.lit(0))
    .with_columns(length_m=pl.col("length_cm") / 100)
    .with_columns(weight_kg_average=pl.col("weight_kg").mean())
)
```

上述查询经过优化后，简化为以下形式：

```
bmi = bmi.with_columns(
    weight_per_cm=pl.col("weight_kg") / pl.col("length_cm"),
    weight_kg_average=pl.col("weight_kg").mean(),
    length_m=pl.col("length_cm") / 100,
)
```

请注意，`height_mean` 列不再被重复添加，并且 `lf.with_columns()` 调用被合并为一个，这可以实现并行化！通过这种方式，Polars 会为你优化性能，而无需你手动优化代码。

#### 检查你的表达式

为了将你的表达式提升到新的层次，你可以使用其高级功能之一：`meta` 命名空间。你可以在表达式中使用它，为 Polars 表达式提供自省和操作能力。让我们先从这个命名空间的概述开始。

##### Meta 命名空间概述

下表列出了 `polars.Expr.meta` 命名空间下所有可用的方法及其简要描述。

表 18-1\. 用于……的几种方法

| 函数或方法 | 描述 |
| --- | --- |
| `Expr.meta.eq(…)` | 指示此表达式是否与另一个表达式相同。 |
| `Expr.meta.has_multiple_outputs()` | 指示此表达式是否扩展为多个表达式。 |
| `Expr.meta.is_column()` | 指示此表达式是否为一个基本的（非正则表达式）未别名列。 |
| `Expr.meta.is_column_selection(…)` | 指示此表达式是否仅选择列（可选地带有别名）。 |
| `Expr.meta.is_literal(…)` | 指示此表达式是否为一个字面值（可选地带有别名）。 |
| `Expr.meta.is_regex_projection()` | 指示此表达式是否扩展为匹配正则表达式模式的列。 |
| `Expr.meta.ne(…)` | 指示此表达式是否与另一个表达式不同。 |
| `Expr.meta.output_name(…)` | 获取此表达式将产生的列名。 |
| `Expr.meta.pop()` | 弹出最新的表达式并返回被弹出表达式的输入。 |
| `Expr.meta.root_names()` | 获取包含根列名的列表。 |
| `Expr.meta.serialize(…)` | 将此表达式序列化为 JSON 格式的文件或字符串。 |
| `Expr.meta.show_graph(…)` | 将表达式格式化为 Graphviz 图。 |
| `Expr.meta.tree_format(…)` | 将表达式格式化为树形结构。 |
| `Expr.meta.undo_aliases()` | 撤销任何重命名操作，如 alias 或 name.keep。 |
| `Expr.meta.write_json(…)` | 将表达式写入 json。 |

##### Meta 命名空间示例

让我们探索 `meta` 命名空间中一些最有用的方法，说明它们如何在实际场景中应用。

`Expr.meta.is_column()` 方法检查一个表达式是否代表一个基本的、未别名的列。当你想在更大的计算中过滤或验证表达式时，这特别有用。

```
expr1 = pl.col("name")
expr2 = pl.lit("constant")

print(f"Is {expr1} a column: {expr1.meta.is_column()}")
print(f"Is {expr2} a column: {expr2.meta.is_column()}")
```

```
Is col("name") a column: True
Is String(constant) a column: False
```

使用 `Expr.meta.is_literal()` 来确定一个表达式是否为字面值。这有助于区分表达式中的动态列引用和静态值。

```
print(f"Is {expr1} a literal: {expr1.meta.is_literal()}")
print(f"Is {expr2} a literal: {expr2.meta.is_literal()}")
```

```
Is col("name") a literal: False
Is String(constant) a literal: True
```

`Expr.meta.output_name()` 方法检索表达式将产生的列名。这对于动态处理列名非常有用，尤其是在应用转换或别名之后。

```
expr1 = pl.col("age") * 2
expr2 = pl.col("name").alias("username")

#### 获取输出名称
print(f"{expr1} output name: {expr1.meta.output_name()}")
print(f"{expr2} output name: {expr2.meta.output_name()}")
```

```
[(col("age")) * (dyn int: 2)] output name: age
col("name").alias("username") output name: username
```

你可以使用 Graphviz 可视化表达式的结构。`Expr.meta.show_graph()` 方法生成图形表示，这对于理解复杂的表达式树非常宝贵。

```
expr = (pl.col("age") * 2).alias("double_age")

expr.meta.show_graph()
```

此代码创建了 图 18-8 中所示的图形。

![ppdg 1808](img/ppdg_1808.png)

##### 图 18-8\. 显示表达式所代表的操作树的图。

如果你已经为列设置了别名，并需要恢复其原始名称，`Expr.meta.undo_aliases()` 就是你要使用的方法。这在准备需要原始列名的操作的表达式时很有帮助。我们可以再次使用 `Expr.meta.output_name()` 来验证：

```
expr = pl.col("original_name").alias("new_name")

original_expr = expr.meta.undo_aliases()

original_expr.meta.output_name()
```

```
'original_name'
```

我们要看的最后一个例子是 `Expr.meta.root_names()` 方法，它显示表达式的来源：

```
expr = pl.col("origin").alias("destination")

expr.meta.root_names()
```

```
['origin']
```

Polars 表达式中的 `meta` 命名空间提供了一套强大的工具，用于自省和操作表达式。这些方法让你在表达式层面拥有更多控制权，并允许更好的元编程。

#### 分析 Polars

Polars 的惰性 API 内置了分析工具。在优化 Polars 查询的性能时，虽然你可以在急切 API 中计时每个查询步骤的耗时，但在惰性 API 中无法做到这一点。这是因为惰性 API 在你对 LazyFrame 调用 `lf.collect()` 之前不会实际执行查询，然后所有步骤会一次性执行。为了比较惰性 API 上构成查询的不同操作的性能，你可以使用 `lf.profile()` 方法。

让我们测试一下这个方法，并对一个大数据集应用一些转换，以创建一个包含多个节点的查询计划。为此，你可以使用纽约市的黄色出租车行程数据。

```
long_distance_taxis_per_vendor_sorted = (
    pl.scan_parquet("data/taxi/yellow_tripdata_*.parquet")
    .filter(pl.col("trip_distance") > 10)
    .select(pl.col("VendorID"), pl.col("trip_distance"), pl.col("total_amount"))
    .group_by("VendorID")
    .agg(
        total_distance=pl.col("trip_distance").sum(),
        total_amount=pl.col("total_amount").sum(),
    )
    .sort("total_distance", descending=True)
)

long_distance_taxis_per_vendor_sorted.show_graph()
```

![ppdg 1809](img/ppdg_1809.png)

##### 图 18-9\. 出租车数据集的查询计划

现在你有了一个查询计划，如 图 18-9 所示，你可以对其进行分析：

```
long_distance_taxis_per_vendor_sorted.profile()
```



#### Polars 中的测试

Polars 内置了测试函数，可用于测试你的代码库。这些函数有些隐蔽，因为它们默认不被导入，以保持包的高性能。

##### 比较 DataFrame 和 Series

你可以这样导入四个基本函数：

```python
from polars.testing import (
    assert_series_equal,
    assert_frame_equal,
    assert_series_not_equal,
    assert_frame_not_equal,
)
```

这些函数比较两个 `Series` 或 `DataFrame`，如果它们相等（或不相等，取决于函数）则会引发错误。

让我们创建两个包含浮点数的 `DataFrame`，然后进行比较。

```python
floats = pl.DataFrame({"a": [1.0, 2.0, 3.0, 4.0]})

different_floats = pl.DataFrame({"a": [1.001, 2.0, 3.0, 4.0]})
```

我们可以这样比较这两个 `DataFrame`：

```python
assert_frame_equal(floats, different_floats)
```

```
AssertionError: DataFrames are different (value mismatch for column 'a')
[left]:  [1.0, 2.0, 3.0, 4.0]
[right]: [1.001, 2.0, 3.0, 4.0]
```

像这样的精确检查并不总是你所需要的。有时，足够接近的结果就足够好了。为此，你可以在这些方法中调整许多参数，如表 18-2 所述。

**表 18-2. 使用测试参数**

| 参数 | 默认值 | 描述 |
| --- | --- | --- |
| `check_row_order` | `True` | 要求行顺序完全匹配。 |
| `check_column_order` | `True` | 要求列顺序完全匹配。 |
| `check_dtypes` | `True` | 要求数据类型完全匹配。 |
| `check_exact` | `True` | 要求浮点数值完全匹配。如果设置为 `False`，则当值在彼此容差范围内时视为相等（参见 `rtol` 和 `atol`）。这仅影响具有浮点数据类型的列。 |
| `rtol` | `1e-5` | 非精确检查的相对容差。仅在 `check_exact` 为 `False` 时应用。 |
| `atol` | `1e-8` | 非精确检查的绝对容差。仅在 `check_exact` 为 `False` 时应用。 |
| `categorical_as_str` | `False` | 在比较前将分类列转换为 `String`。启用此选项有助于比较不共享相同字符串缓存的列，因为物理编码可能不匹配。 |

虽然 `check_*` 参数不言自明，但容差阈值需要进一步解释。`rtol` 和 `atol` 参数用于确定两个浮点数必须多接近才能被视为相等。

`rtol` 参数是*相对容差*，意味着它取决于被比较值的大小，并表示两个值之间允许的最大差异作为第二个值的分数。分解成公式如下：

*abs(a - b) <= rtol * abs(b)*

`atol` 参数是*绝对容差*，一个固定值，设置两个值之间的差异。分解成公式如下：

*abs(a - b) <= atol*

现在让我们看看这在本节开头使用的帧上如何工作，这些帧有 0.001 的轻微不等。

```python
assert_frame_equal(floats, different_floats, rtol=0.01)
print("The frames are equal.")
```

```
The frames are equal.
```

这不会引发错误，因为这些值在 0.01 的相对容差范围内。当你在处理浮点数时，这尤其有用，因为浮点数的近似性质可能导致小的舍入误差。

#### Repr 的妙用

为了使单元测试中的帧初始化更具可读性，你可以使用 `pl.from_repr()` 函数，它代表“从（字符串）表示”。此方法接受 `DataFrame` 的字符串表示并将其转换为 `DataFrame`。这为你提供了一种以更具可读性的方式在代码中保存预期 `DataFrame` 的方法，使你更容易看到正在测试的内容。

你可以粘贴字符串表示（可选地不带 `shape(x,y)` 行），`pl.from_repr()` 函数会将其转换为 `DataFrame`，如下所示：

```python
result = pl.DataFrame({"a": [1, 3], "b": [2, 4]}).cast(
    pl.Schema({"a": pl.Int8, "b": pl.Int8})
)

expected = pl.from_repr(
    """
┌─────┬─────┐
│ a   ┆ b   │
│ --- ┆ --- │
│ i8  ┆ i8  │
╞═════╪═════╡
│ 1   ┆ 2   │
│ 3   ┆ 4   │
└─────┴─────┘
    """
)

assert_frame_equal(result, expected)
print("Frames are equal!")
```

```
Frames are equal!
```

对于较大的帧，不建议这样做，因为它会降低代码的可读性，但对于较小的帧，它可能是一个很大的帮助。

#### 常见反模式



Polars 的设计旨在处理*如何*执行任务，让你能专注于*想做什么*。这意味着它会为你运行最优的查询计划，你无需担心内存管理或并行化等实现细节。然而，仍有一些操作可能会拖慢查询速度或降低效率。本节将介绍使用 Polars 时应避免的一些常见反模式。

##### 使用方括号选择列

尽管 Polars 支持使用方括号表示法进行切片和索引（`df[…]`），但这主要是为了与其他库兼容。我们不建议使用这种语法，因为它比使用 `pl.col()` 方法效率更低。如果你使用 `pl.col()` 并将其转换为表达式，Polars 优化器就能对其进行处理、并行化和优化（尤其是在使用惰性 API 时）。请参考第 10 章以了解如何用其他方法替代方括号表示法。

通常，如果你在考虑 DataFrame 中列的位置，而不是使用 API 来定义要处理的列，那么你的思路可能就走偏了。

##### 误用 Collect

惰性 API 的设计目标是尽可能高效：它收集你想要执行的所有操作，利用尽可能多的数据信息来优化查询计划，然后执行查询。当你调用 `lf.collect()` 时，它会执行查询计划并从磁盘读取数据。然而，如果你多次重用同一个 LazyFrame，通过避免每次使用数据时都调用 `lf.collect()`，可以节省大量时间，因为每次调用都会从头开始读取和执行数据。例如，如果你想获取数据的两个不同子集，比如机器学习模型中的训练集和测试集，或者像下面这样将其分成两个不同的供应商：

```
%%time
taxis = pl.scan_parquet("data/taxi/yellow_tripdata_*.parquet")
vendor0 = taxis.filter(pl.col("VendorID") == 0).collect()
vendor1 = taxis.filter(pl.col("VendorID") == 1).collect()
```

```
CPU times: user 4.46 s, sys: 3.87 s, total: 8.33 s
Wall time: 2.08 s
```

这段代码会从磁盘读取两次数据：一次用于第一个子集，另一次用于第二个。然而，更有效的方法是先物化数据一次，然后过滤两次：

```
%%time
taxis = pl.scan_parquet("data/taxi/yellow_tripdata_*.parquet")
vendors = taxis.filter(pl.col("VendorID").is_in([0, 1])).collect()
vendor0 = vendors.filter(pl.col("VendorID") == 0)
vendor1 = vendors.filter(pl.col("VendorID") == 1)
```

```
CPU times: user 4.67 s, sys: 2.1 s, total: 6.77 s
Wall time: 1.65 s
```

这使得运行时间减少了 31%。这个简单示例主要是 I/O 密集型的，但在更复杂的问题中，这种优化可能会带来更大的速度提升。

然而，另一个极端是过度使用 `lf.collect()`。当你不断对 LazyFrame 调用 `lf.collect()` 时，你就失去了惰性 API 的所有优势：它执行了过多的工作，因为优化无法应用。在这种情况下，你还不如直接使用急切 API。

请注意调用 `lf.collect()` 的时机，只在确实需要将数据加载到内存中时才这样做。

##### 在 Polars 查询中使用 Python 代码

Polars 的设计目标是尽可能多地在 Rust 中运行，Rust 是一种编译型语言，旨在安全地并行运行，因此比 Python 快得多。当你在 Polars 查询中使用 Python 代码时，你迫使 Polars 切换到 Python，从而拖慢了查询速度。

尽管 `GroupBy.agg()` 和 `GroupBy.map_*()` 方法是为与 Python 代码一起使用而设计的，但你仍需谨慎使用它们。务必查阅 API 文档，看看是否有可以串联使用的方法来达到相同的结果，而无需使用 Python 代码。此外，你随时可以在 Polars Discord 服务器上向 Polars 社区寻求帮助。如果在 API 中找不到所需的功能，你可以用 Rust 编写自己的 UDF，这将比 Python 代码快得多。如果实在无法避免（例如，你正在使用其他库中的 Python 函数），你仍然可以使用 Python 代码，但这应该是最后的手段。

### 要点总结

在最后一章中，你学到了：

*   Polars 由不同的层次组成：用于指定查询的领域特定语言、包含带元数据查询计划的中间表示、调整计划的优化器以及执行该计划的引擎。

*   Polars 构建在 Apache Arrow 之上，后者提供了一种针对现代硬件分析优化的列式内存格式。

*   多线程计算和 SIMD 操作使 Polars 能够充分利用现代硬件。

*   Polars 中的字符串数据类型针对性能进行了优化，使用视图布局和短字符串内联。

*   Polars 采用各种查询优化技术，包括投影下推、谓词下推和切片下推。

*   Polars 提供内置的性能分析工具，以帮助识别查询中的性能瓶颈。

*   该包包含用于比较 DataFrame 和 Series 的测试函数，支持精确和近似比较选项。

*   你应该避免常见的反模式，包括使用方括号选择列、误用 `lf.collect()` 以及在 Polars 查询中过度使用 Python 代码。

本书到此结束！你现在已具备充分利用 Polars 处理所有数据需求的知识。如果你仍有疑问，或想分享你构建的精彩项目，随时可以通过 Stack Overflow、Polars GitHub 仓库和 Polars Discord 服务器联系 Polars 社区。

有了 Polars，你的数据潜力仅受限于你愿意构建的东西。所以，去构建下一代数据解决方案吧。

^(1) 较新版本的 Python 将拥有无 GIL 的解释器，但这并不意味着 Python 会自动利用多核。

## 附录 A. 使用 GPU 加速 Polars

Polars 的核心理念之一是充分利用机器上*所有*可用的处理能力。这包括利用中央处理器（CPU）的所有核心，但我们一直忽略了另一种核心：显卡中的核心。

例如，NVIDIA 显卡使用*统一计算设备架构*（CUDA）核心。CUDA 是一种专有的并行计算平台，利用图形处理单元（GPU）进行加速的通用计算。与通常只有 2 到 20 个核心的 CPU 不同，现代 GPU 可以拥有超过 15,000 个核心。

虽然每个单独的 GPU 核心不如 CPU 核心强大，并且设计用于更简单的计算，但真正的优势在于它们并行处理任务的能力。如果你能将复杂的数据处理步骤分解为可以并发执行的更简单的指令，GPU 就能提供显著的性能提升。

在本附录中，我们讨论如何使用 GPU 加速 Polars。具体来说，我们涵盖：

*   如何安装和使用 GPU 引擎

*   支持和不支持的功能

*   使用 GPU 引擎进行的基准测试

*   GPU 引擎能带来最大收益的场景建议

*   Polars 在 GPU 上的未来

### NVIDIA RAPIDS



NVIDIA [将 RAPIDS 项目描述为](https://rapids.ai/learn-more/)一系列开源软件库和 API，使你能够使用熟悉的 PyData API，完全在 NVIDIA GPU 上执行端到端的数据科学和分析流程。其中一个库是 cuDF，一个具有类似 Pandas API 的 Python GPU DataFrame 库。Pandas 用户可以通过将导入语句从 `import pandas as pd` 更改为 `import cudf.pandas as pd` 来加速他们的代码。通过这一更改，其余代码可以保持不变，而 Pandas 操作将在 GPU 上执行，而不是在 CPU 上。

令人兴奋的消息是：类似的功能现在也可以在 Polars 中实现。

正如你所了解的，Polars 之所以快，不仅是因为它是用 Rust 实现的，还因为它的查询优化器。优化器决定了需要执行哪些操作、以何种顺序执行，以及——更重要的是——哪些操作可以完全跳过。

然而，与 Pandas 不同，由于查询优化器的作用，简单地将 Polars 的导入替换为另一个包并不可行。为了解决这个问题，Polars 和 NVIDIA 团队合作开发了一个 GPU 引擎，该引擎无缝集成到 Polars 包中，提供了两全其美的解决方案。

其工作原理如下：GPU 引擎由 Polars 和 RAPIDS 团队构建，基于 `libcudf` 库，这也是 cuDF 使用的基础库。由于它直接集成到 Polars 中，GPU 引擎从 Polars 优化器接收优化后的查询计划（参见第 18 章），并可以在 GPU 上执行它。这使得 Polars 能够同时受益于通过 `libcudf` 提供的 GPU 强大功能和查询优化器的高效性。

当某些操作不被 GPU 引擎支持时，它会自动回退到 CPU 引擎，确保仍然返回有效的结果。（你可以更改此行为；我们将在本章稍后设置好所有内容后介绍此配置选项和其他选项。）你需要对代码进行的唯一更改是在从 `LazyFrame` 收集结果时选择引擎。例如，如果你有一个名为 `lf` 的 `LazyFrame`，将：

```
lf.collect()
```

更改为：

```
lf.collect(engine="gpu")
```

### 安装 GPU 引擎

要使用 GPU 加速运行 Polars，你的系统必须满足以下要求：

*   基于 Volta 架构或更高版本的 NVIDIA 显卡

*   CUDA 版本 11 或 12

*   Linux 或 Windows Subsystem for Linux 版本 2 (WSL2)

除了这些硬件和软件先决条件外，你还需要安装必要的依赖项。本节将分六个步骤概述安装过程。

步骤 1 和 2 仅在你使用 Windows 时才需要。因此，如果你运行的是 Linux，可以跳到步骤 3。不幸的是，Polars 的 GPU 加速在 macOS 上不受支持。

说明假设使用 Ubuntu 24.04 和 CUDA 版本 12，但可以通过遵循每个部分提供的相关链接来适应其他 Linux 发行版。

#### 步骤 1：在 Windows 上安装 WSL2

在 Windows 上，你可以通过使用 Windows Subsystem for Linux 版本 2 (WSL2) 在 GPU 上运行 Polars。WSL2 允许 Windows 运行完整的 Linux 内核，使你能够直接在 Windows 机器上执行 Linux 命令和应用程序。首先，我们将引导你完成如何安装 WSL2。然后，在步骤 2 中，我们将解释如何在其上安装 Ubuntu Linux。

Windows 11 预装了 WSL2。要检查你是否已安装，请按照以下步骤操作：

1.  按 Windows 键 (`⊞`)。

2.  输入 `PowerShell`。

3.  右键单击 PowerShell 应用程序并选择 `以管理员身份运行`。

PowerShell 打开后，输入以下命令：

```
PS> wsl --version
```

```
WSL version: 2.2.4.0
Kernel version: 5.15.153.1-2
WSLg version: 1.0.61
MSRDC version: 1.2.5326
Direct3D version: 1.611.1-81528511
DXCore version: 10.0.26091.1-240325-1447.ge-release
Windows version: 10.0.26100.2033
```

##### 不要输入提示符

上面代码片段的第一部分 (`PS>`) 被称为提示符。你只需输入命令，即提示符*之后*的部分，然后按 Enter 键。提示符的目的是指示应在哪个应用程序中输入命令。其他提示符也是如此，例如 Bash 提示符 (`$`)。

如果显示 WSL 版本的第一行以“2”开头，那么你就准备好了。但是，确保使用最新版本总是一个好主意。要更新，请运行以下命令：

```
PS> wsl --update
```

如果它不是以“2”开头，而是以“1”开头，你需要将 WSL 从版本 1 更新到版本 2，请参阅[官方 Microsoft 文档](https://docs.microsoft.com/en-us/windows/wsl/install)。

#### 步骤 2：在 WSL2 上安装 Ubuntu Linux

安装 WSL2 后，你可以安装一个 Linux 发行版。我们推荐的默认选项是 `Ubuntu 24.04`。

1.  你可以通过在 PowerShell 窗口中运行以下命令来安装它：

    ```
    PS> wsl --install
    ```

2.  完成后，你应该重新启动系统以完成安装。

重新启动后，开始菜单中的 WSL 应用程序将作为 `Ubuntu` 可用。这将打开一个终端，可用于运行下一节中的 Linux 命令。

##### 将你的 IDE 连接到 WSL2

现代 IDE，如 VS Code 和 IntelliJ IDEA，可以连接到 WSL2 以提供无缝的开发体验。要将 VS Code 连接到 WSL2，请遵循[官方 Microsoft 文档](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode)上的说明。要将 IntelliJ IDEA 连接到 WSL2，请遵循[官方 JetBrains 文档](https://www.jetbrains.com/help/idea/how-to-use-wsl-development-environment-in-product.xhtml)上的说明。

设置好开发环境并安装 WSL2 后，你可以按照下面的 Linux 安装说明进行操作。你可以直接启动 WSL2 应用程序，或者将你的 IDE 连接到 WSL2 并从那里继续。

#### 步骤 3：安装先决条件 Ubuntu Linux 包

在继续安装 GPU 包之前，你需要安装一些先决条件包。这些是构建和运行必要组件所必需的。首先，更新包索引以确保你拥有有关可用包的最新信息：

```
$ sudo apt update
```

请注意，提示符是美元符号 (`$`)，这意味着这些命令需要在 Linux 终端中输入，而不是在 PowerShell 中。接下来，将所有已安装的包升级到最新版本：

```
$ sudo apt upgrade -y
```

最后，安装 `build-essential` 包，它包括构建软件所需的编译器和其他工具：

```
$ sudo apt install build-essential -y
```

#### 步骤 4：安装 CUDA 工具包

CUDA 工具包是 NVIDIA 创建的软件开发工具包 (SDK)，用于构建和运行利用 CUDA 技术的应用程序，包括 Polars 的 GPU 引擎。要安装 CUDA 工具包，你首先需要确定系统上当前安装的 CUDA 版本。这将帮助你安装正确的依赖项。

请按照以下步骤操作：

运行以下命令以检查已安装的 CUDA 版本：

```
$ nvidia-smi | grep "CUDA Version"
```

这将返回 `11.X` 或 `12.X`，具体取决于安装的版本。如前所述，这些说明假设使用 CUDA 版本 12。如果你运行的是 CUDA 版本 11（Polars 确实支持），你可以遵循[这些说明](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.xhtml)。

目前，我们将遵循[此处](https://developer.nvidia.com/cuda-downloads)显示的下载说明。

在 Linux 终端中运行以下命令（请注意，`wget` 后的 URL 应在一行内）：



```
$ wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
$ sudo dpkg -i cuda-keyring_1.1-1_all.deb
$ sudo apt update
$ sudo apt -y install cuda-toolkit-12-6
```

这将下载并安装 CUDA 密钥环包，更新你的软件包列表，并安装 CUDA 工具包。

#### 第 5 步：安装 Python 依赖项

现在先决条件已安装，你可以安装 Python 依赖项。在撰写本文时，依赖项适用于最高 3.12 版本的 Python。你可以查看 [Rapids AI 文档](https://docs.rapids.ai/install/) 以获取最新信息。

通过在 Linux 终端中运行以下两个命令来安装所需的依赖项。

```
$ pip install polars[gpu] --extra-index-url=https://pypi.nvidia.com
```

#### 第 6 步：测试你的安装

运行下面的代码片段来测试安装是否成功。你可以在 Linux 终端中通过运行 `python` 在 Python 解释器中运行，也可以在 Jupyter Notebook 中运行。

```
import polars as pl

pl.LazyFrame({"x": [1, 2, 3]}).collect(engine=pl.GPUEngine(raise_on_fail=True))
```

```
shape: (3, 1)
┌─────┐
│ x   │
│ --- │
│ i64 │
╞═════╡
│ 1   │
│ 2   │
│ 3   │
└─────┘
```

在此命令中，你将 `pl.GPUEngine()` 传递给 `lf.collect()` 方法，并将 `raise_on_fail` 参数设置为 `True`。这意味着如果 GPU 引擎无法执行查询，它将引发错误，而不是静默地回退到 CPU 引擎。通过这样做，你可以透明地了解 GPU 引擎何时无法执行查询，这正是你在此处想要验证的。我们将在下一节中介绍 GPU 引擎的配置。

如果你得到与上面相同的输出，则安装成功。如果出现错误，请查看 [RAPIDS 文档](https://docs.rapids.ai/install/#troubleshooting) 以解决任何问题。

### 使用 Polars GPU 引擎

一旦一切设置完毕，使用 GPU 引擎就很简单了。任何 `lf.collect()` 调用都可以通过指定引擎轻松更改为使用 GPU。要在 GPU 上运行查询，请使用 `lf.collect(engine="gpu")`。就是这样；你的查询现在将在 GPU 上执行。

#### 配置

如果你想控制 GPU 引擎的配置，可以通过调用 `pl.GPUEngine()` 函数来指定引擎配置。此函数接受以下三个参数：

`device`

如果你的系统上有多个显卡，你可以指定使用哪一个。此参数是一个整数，表示运行查询的设备的 ID。你可以通过在 Linux 终端中运行 `nvidia-smi` 来找到设备的 ID。

`raise_on_fail`

默认行为是，如果 GPU 引擎无法执行查询，它会静默地回退到 CPU 引擎。当此参数设置为 `True` 时，它将引发错误，从而停止执行。

`memory_resource`

此参数允许你配置使用 Rapids 内存管理器 (RMM) 分配内存的方式。我们不会在此处详细讨论这个高级用例，但如果你感兴趣，可以查阅 [RMM 文档](https://github.com/rapidsai/rmm?tab=readme-ov-file#memoryresource-objects)。

##### 告诉我为什么

当你通过配置 `pl.Config().set_verbose(True)` 以详细模式运行 Polars 时，会发出一个 `PerformanceWarning`，显示 Polars 回退到 CPU，并显示原因。

例如，在撰写本文时，GPU 引擎不支持不等连接。当你尝试在 GPU 引擎上运行带有不等连接的查询时，你会收到以下警告：

```
PerformanceWarning: Query execution with GPU not supported,
reason: <class 'NotImplementedError'>: IEJoin
```

#### 不支持的功能

正如我们在本书中所展示的，Polars API 非常广泛。支持每个函数和方法具有挑战性。

首先，不支持任何急切操作；你必须使用惰性 API。除此之外，在撰写本文时，以下功能不受支持：

*   从 JSON、Excel 和数据库读取数据

*   对分类、结构体和列表数据类型的操作

*   使用用户定义函数 (UDF)

*   滚动聚合和窗口函数

*   时间序列重采样和时区

*   折叠和水平聚合

### Polars GPU 引擎基准测试

我们已经介绍了引擎的设置、使用方法以及用途。在本节中，我们将比较 GPU 引擎与其他 Polars 引擎，以及与其他 DataFrame 包（包括 GPU 加速和标准 CPU 版本）在不同数据集大小下的性能。

#### 解决方案

表 A-1. 基准测试解决方案及其版本

| 解决方案 | 版本 |
| --- | --- |
| cuDF | 24.08.03 |
| Dask | 2024.9.1 |
| DuckDB | 1.1.1 |
| Pandas | 2.2.2 |
| Polars | 1.9.0 |
| Polars on GPU | 1.9.0 |
| PySpark | 3.5.3 |

#### 查询和数据

基准测试很难。为了尽可能使基准测试公平，Polars 团队基于 TPC-H 基准测试创建了自己的 Polars 决策支持 (PDS) 基准测试仓库。TPC-H 基准测试是一个决策支持基准测试，包含一系列面向业务的即席查询和并发数据修改。你可以在 [TPC 网站](https://www.tpc.org/tpch/) 上了解更多关于 TPC-H 基准测试的信息。我们 fork 了该仓库，以便在我们的测试环境中进行微小修改后运行它，并且我们已经为 pandas 实现了所有查询。你可以在这里找到它 [here](https://github.com/TNieuwdorp/polars-benchmark)。

基准测试包括在数据集上运行的 22 个查询。数据集由基准测试本身生成，并存储在 parquet 文件中。此外，此基准测试在不同的比例因子上运行，这些因子决定了数据集的大小。计时仅测量查询本身，包括从磁盘读取数据的时间。导入库不计入计时。

为了让你了解查询的样子，这是查询 15：

```
%%time
lineitem = pl.scan_parquet("data/benchmark/lineitem.parquet")  
supplier = pl.scan_parquet("data/benchmark/supplier.parquet")

var1 = pl.date(1996, 1, 1)
var2 = pl.date(1996, 4, 1)

revenue = (
    lineitem.filter(pl.col("l_shipdate").is_between(var1, var2, closed="left"))
    .group_by("l_suppkey")
    .agg(
        (pl.col("l_extendedprice") * (1 - pl.col("l_discount")))
        .sum()
        .alias("total_revenue")
    )
    .select(pl.col("l_suppkey").alias("supplier_no"), pl.col("total_revenue"))
)

query_15 = (
    supplier.join(revenue, left_on="s_suppkey", right_on="supplier_no")
    .filter(pl.col("total_revenue") == pl.col("total_revenue").max())
    .with_columns(pl.col("total_revenue").round(2))
    .select("s_suppkey", "s_name", "s_address", "s_phone", "total_revenue")
    .sort("s_suppkey")
)

query_15.collect(engine="cpu") 
```

![1](img/#app01.xhtml_co_python_polars__the_definitive_guide_CO91-1)

读取文件 *包含* 在计时中。

![2](img/#app01.xhtml_co_python_polars__the_definitive_guide_CO91-2)

默认引擎是 `cpu`。将其更改为 `gpu` 以使用 GPU 引擎。

```
CPU times: user 17.7 ms, sys: 16.5 ms, total: 34.2 ms
Wall time: 10.9 ms
shape: (1, 5)
┌───────────┬────────────────┬────────────────┬────────────────┬───────────────┐
│ s_suppkey │ s_name         │ s_address      │ s_phone        │ total_revenue │
│ ---       │ ---            │ ---            │ ---            │ ---           │
│ i64       │ str            │ str            │ str            │ f64           │
╞═══════════╪════════════════╪════════════════╪════════════════╪═══════════════╡
│ 677       │ Supplier#00000 │ 8mhrffG7D2WJBS │ 23-290-639-331 │ 1.6144e6      │
│           │ 0677           │ QbOGst…        │ 5              │               │
└───────────┴────────────────┴────────────────┴────────────────┴───────────────┘
```

#### 方法
```



基准系统的规格列于表 A-2。

##### 站在巨人的肩膀上

我们非常幸运地得到了 NVIDIA 和 Dell 在基准测试工作中的支持。他们慷慨地提供了运行这些测试所需的硬件。有关我们合作关系的更多详情，请参阅致谢部分。

表 A-2. 基准系统规格

| 属性 | 值 |
| --- | --- |
| **名称** | Dell Precision 5680 Tower |
| **处理器** | Intel Xeon w7-2495X 2.50 GHz |
| **内存** | 128 GB (8 x 16GB), 4800MT/s DIMM, DDR5 |
| **操作系统** | Windows 11 Pro for Workstations |
| **版本** | Version 24H2, OS build 26100.2033, Feature Experience Pack 1000.26100.23.0 |

该系统中的显卡经过更换，以便对不同能力进行基准测试。我们测试的显卡列于表 A-3。其中一款显卡（A1000）基于 Ampere 架构，其他显卡基于 Ada Lovelace 架构。在撰写本文时，Ampere 架构是上一代产品，而 Ada Lovelace 架构是当前一代产品。列出的性能是单精度性能。

表 A-3. 测试显卡的规格

|  | A1000 | 2000 Ada | 4000 Ada | 5000 Ada | 6000 Ada |
| --- | --- | --- | --- | --- | --- |
| **架构** | Ampere | Ada Lovelace | Ada Lovelace | Ada Lovelace | Ada Lovelace |
| **CUDA 核心** | 2,304 | 2,816 | 6,144 | 12,800 | 18,176 |
| **性能 (TFLOPS)** | 6.7 | 12.0 | 26.7 | 65.3 | 91.1 |
| **显存 (GB)** | 8 | 16 | 20 | 32 | 48 |

用于对库进行基准测试的代码存储在[我们 fork 的 Polars 基准测试仓库](https://github.com/TNieuwdorp/polars-benchmark)中，该仓库基于 TPC-H 基准测试。

每组基准测试都在规模因子 0.1、1.0、5.0、10.0、20.0、35.0 和 50.0 上运行。如果文件格式是 CSV，这实际上就是以 GB 为单位的数据集大小。但由于数据存储为 parquet 文件，实际大小更小。当加载到内存中时，大小会扩展，但本次基准测试并未测量确切大小。每个规模因子的基准测试重复运行了 5 次，以确保结果一致。为了防止异常值影响结果，我们移除了最小值和最大值，并取中间三个值的平均时间作为最终结果。

#### 结果与讨论

在初步探索中，使用 Ray 后端运行 Modin 的基准测试导致了过度的磁盘溢出——高达 1TB——这耗尽了测试环境的存储容量。因此，我们将其从基准测试中移除。

由于时间限制，在高规模因子下，我们只运行了性能最高的库：`polars`、`duckdb` 和 `cudf`。

在基准测试过程中，我们发现我们测试的特定版本不支持两个查询。查询 11 和 22 使用了 GPU 引擎不支持的不等连接实现。

这个基准测试使我们能够回答一系列独特的问题，我们将逐一探讨。我们将逐步分析结果并讨论这些发现的意义。

##### Polars GPU 引擎 vs. CPU 引擎

首先，GPU 引擎与 CPU 引擎相比性能如何？

![ppdg aa01](img/ppdg_aa01.png)

###### 图 A-1. 在 NVIDIA 6000 Ada Lovelace 显卡上，不同数据集大小下 Polars CPU 和 GPU 引擎的平均总基准测试时间比较

如图 A-1 所示，对于大多数查询，GPU 引擎比 CPU 引擎更快。但请注意，对于小数据集（规模因子 0.1），CPU 引擎更快。这是因为将数据移动到 GPU 的开销高于其从更快计算时间中获得的提升。然而，随着数据集大小的增加，GPU 引擎变得更快，这可以从其余规模因子中看出。

![ppdg aa02](img/ppdg_aa02.png)

###### 图 A-2. 在 NVIDIA 6000 Ada Lovelace 显卡上，Polars GPU 引擎相对于 CPU 引擎的相对基准测试时间

如图 A-2 所示，与 Polars CPU 引擎相比，对于从 5 GB 到最大测试数据集 50 GB 的 TPC-H 基准测试，GPU 引擎的速度超过 2 倍。这表明 GPU 引擎是大型数据集的良好选择。

##### 不同硬件上的性能

以上结果来自我们使用强大的 RTX 6000 Ada GPU 运行的基准测试。

在不同硬件上的性能如何扩展？

![ppdg aa03](img/ppdg_aa03.png)

###### 图 A-3. 不同 GPU 之间每个规模因子的平均总基准测试运行时间比较

如图 A-3 所示，总基准测试时间受显卡类型的影响很大。

然而更有趣的是每万亿次浮点运算的性能，如图 A-4 所示。

![ppdg aa04](img/ppdg_aa04.png)

###### 图 A-4. 每万亿次浮点运算的平均总基准测试运行时间比较

这表明，随着计算能力的增加，获得的额外性能会减少。这种收益递减现象值得注意，因为它表明 GPU 引擎的性能提升与 GPU 的计算能力并非线性关系。

![ppdg aa05](img/ppdg_aa05.png)

###### 图 A-5. 每张显卡与 CPU 引擎的运行时间比较

对于我们测试的每张显卡，即使是上一代的 A1000，从大约 5GB 开始，GPU 引擎都比 CPU 引擎更快，如图 A-5 所示。

##### Polars GPU 引擎 vs. 其他软件包

既然我们已经将 Polars 与其自身进行了比较，现在是时候将其与类似的软件包进行比较了。

![ppdg aa06](img/ppdg_aa06.png)

###### 图 A-6. 不同规模因子下 Polars CPU 内存引擎与 GPU 引擎以及 pandas 和 cuDF 的平均总基准测试运行时间比较

如果我们将 GPU 引擎与 `pandas` 和 `cuDF` 进行比较，我们会看到两个 GPU 软件包都比其 CPU 对应物更快，如图 A-6 所示。对于 `cuDF`，我们也看到性能增益随着数据集大小的增加而增长。

![ppdg aa07](img/ppdg_aa07.png)

###### 图 A-7. 不同规模因子下 Polars CPU 内存引擎与 GPU 引擎以及 pandas 和 cuDF 的平均总基准测试运行时间比较，缩放至 Polars CPU 内存引擎

当我们将结果缩放到 Polars CPU 引擎时，我们可以看到 `cuDF` 也存在将数据移动到 GPU 的开销惩罚，对于较小的数据集，这种惩罚超过了性能增益，如图 A-7 所示。

##### Polars 优化器的效果

我们可以回答的另一个独特问题是 Polars 优化器带来了什么效果。因为 `cudf` 和 Polars 的 GPU 引擎都建立在相同的 `libcudf` 库之上，唯一的重大区别就是优化器。优化器会剔除或重写工作，以便引擎可以更高效地执行，或者更好的是，完全不执行。

![ppdg aa08](img/ppdg_aa08.png)

###### 图 A-8. Polars 优化器对 GPU 引擎与 cuDF 相比的效果

如图 A-8 所示，Polars 优化器对 GPU 引擎的性能有显著影响。与 `cuDF` 相比，Polars 优化器始终提供 4 倍的加速，是 GPU 引擎性能的关键组成部分。

#### 结论



根据我们的基准测试，当您的查询是计算密集型时，您将看到性能的最大提升。这意味着像 `lf.join()`、`lf.group_by()` 和 `GroupBy.agg()` 这样的操作将从 GPU 引擎中获益最多。I/O 密集型查询，例如 `pl.scan_parquet()`，其性能受限于磁盘读取速度，在 GPU 和 CPU 上的表现将相似，在最坏的情况下，由于将数据移动到 GPU 的开销，在 GPU 上甚至可能更慢。根据我们的测试，从 5GB 开始的数据集就已经能从 GPU 引擎中受益，并且可以比 CPU 引擎快 2 倍以上。然而，性能增益与 GPU 的计算能力并非线性关系，随着计算能力的增加，额外获得的性能增益会减少。

需要记住的一点是，GPU 的内存通常比 CPU 更有限，因此非常大的数据集可能会因内存不足错误而失败。

尽管具体情况始终取决于您的用例，但我们发现，对于 TPC-H 基准测试，从 5GB 及以上的数据集都可以从 GPU 引擎中受益。只要数据能放入 GPU 的显存中，性能增益就可能非常显著。通常，它比 Polars CPU 引擎快 2 倍以上，比大多数其他包快数倍。

### Polars 在 GPU 上的未来

目前，一个查询要么完全在 GPU 上执行，要么完全在 CPU 上执行。

未来的计划包括在多个 GPU 上执行查询、同时在 GPU 和 CPU 上执行子查询以增强性能，以及使流式引擎能够利用 GPU。这将允许处理大到无法放入 GPU 内存的数据。

特别是后一项改进，可以消除 GPU 引擎的内存限制，显著增强其能力。

### 要点总结

在本附录中，我们涵盖了：

*   Polars 中 GPU 引擎背后的原理

*   GPU 引擎的安装过程

*   如何使用 GPU 引擎

*   GPU 引擎不支持的功能

*   我们在 GPU 引擎上运行的基准测试

*   基准测试的结果和意义

*   Polars 在 GPU 上的未来

我们希望本附录能让您很好地理解 Polars 中的 GPU 引擎以及如何充分发挥其潜力。

## 索引

## 关于作者

Jeroen Janssens 是阿姆斯特丹 Xomnia 的高级机器学习工程师，他每天都在使用 Polars。他喜欢处理数据、实现机器学习模型，以及使用 Python、R、JavaScript 和 Bash 构建解决方案。此前，他经营过 Data Science Workshops，一家培训和辅导公司。Jeroen 是《Data Science at the Command Line》（O'Reilly，2021）一书的作者。他曾担任 Jheronimus 数据科学学院的助理教授，以及纽约市多家初创公司的数据科学家。Jeroen 拥有蒂尔堡大学机器学习博士学位和马斯特里赫特大学人工智能硕士学位。他与妻子和两个孩子住在荷兰鹿特丹。

Thijs Nieuwdorp 是阿姆斯特丹 Xomnia 的首席数据科学家。他对人机交互的兴趣引导他在拉德堡德大学学习人工智能，之后他直接投身于数据科学领域。在 Xomnia，他见证了 Polars 的诞生，因为 Ritchie Vink 在那里工作时开始开发它，此后他一直在自己的项目中使用它。他喜欢解决复杂的数据问题、优化现有解决方案，并通过将它们实施到业务流程中来好好利用它们。工作之余，Thijs 喜欢通过徒步和旅行来探索我们的世界，通过书籍、游戏和电影来探索其他世界。他与伴侣住在阿姆斯特丹。

## 版权页

*FILL IN TITLE* 封面上的动物是 *FILL IN DESCRIPTION*。

O'Reilly 封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由 Karen Montgomery 制作，基于 *FILL IN CREDITS* 的黑白版画。封面字体是 Gilroy Semibold 和 Guardian Sans。正文字体是 Adobe Minion Pro；标题字体是 Adobe Myriad Condensed；代码字体是 Dalton Maag 的 Ubuntu Mono。
