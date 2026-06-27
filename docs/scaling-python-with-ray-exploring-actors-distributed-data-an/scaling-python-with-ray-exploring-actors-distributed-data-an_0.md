# Python 扩展实战：探索无服务器与云环境中的 Actor、分布式数据及伙伴

# 前言

在本书中，Holden Karau 和 Boris Lublinksy 探讨了当今计算领域最大的趋势：对可扩展计算日益增长的需求。这一趋势在很大程度上是由机器学习（ML）在众多行业的普及以及实践中进行 ML 所需计算资源的不断增长所驱动的。

过去十年，计算的性质发生了显著变化。2012 年，当我刚开始从事 ML 工作时，大部分工作是在单台笔记本电脑或服务器上管理的，许多从业者使用 Matlab。那一年是一个转折点，深度学习以惊人的优势赢得了 ImageNet 竞赛，引起了轰动。这导致了一个持续多年的趋势：在越来越多的数据上进行越来越多的计算，从而带来更好的结果。这一趋势尚未显示出放缓的迹象，近年来随着大型语言模型的出现，甚至有所加速。

这种转变——从小模型、小数据到大模型、大数据——改变了 ML 的实践方式。软件工程现在在 ML 中扮演着核心角色，成功利用 ML 的团队和组织通常会建立大型内部基础设施团队，以支持在数百或数千台机器上扩展 ML 应用程序所需的分布式系统。

因此，随着 ML 能力的增长并变得与各种业务更加相关，由于进行 ML 所需的大量基础设施投资，它也变得越来越困难。

为了达到每个企业都能利用 ML 并从中获取价值的状态，我们必须使其在实践中更容易应用。这意味着需要消除开发者成为分布式系统和基础设施专家的需求。

这个目标——使可扩展计算和可扩展 ML 变得容易实现——正是 Ray 的目的，也是我们最初创建 Ray 的原因。这是计算发展历程的自然延续。回顾几十年前，开发者必须使用汇编语言和其他低级机器语言来构建应用程序，因此最好的开发者是那些能够执行低级内存优化和其他操作的人。这使得软件开发变得困难，并限制了能够构建应用程序的人数。如今，很少有开发者考虑汇编语言。它不再是应用程序开发的关键路径，因此，今天有更多的人可以开发应用程序并构建出色的产品。

基础设施也将经历同样的过程。今天，为扩展 Python 应用程序和 ML 应用程序而构建和管理基础设施是进行 ML 以及构建可扩展应用程序和产品的关键路径。然而，基础设施将走上汇编语言的道路。当这种情况发生时，它将打开大门，让更多的人构建这类应用程序。

*使用 Ray 扩展 Python* 可以作为任何希望在实践中进行 ML 或希望构建下一代可扩展产品和应用程序的人的入门指南。它涵盖了广泛的主题，从扩展各种重要的 ML 模式（从深度学习到超参数调优再到强化学习），到扩展数据摄取和预处理的最佳实践。它涵盖了构建可扩展应用程序的基础知识。重要的是，它探讨了 Ray 如何融入更广泛的 ML 和计算生态系统。

希望您喜欢阅读本书！它将帮助您理解计算领域最大的趋势，并为您提供工具，以便在您寻求将 ML 应用于业务或构建下一个伟大产品和应用程序时，驾驭并利用这一趋势。

Robert Nishihara

Ray 联合创始人；Anyscale 联合创始人兼首席执行官

旧金山，2022 年 11 月

# 前言

我们为希望构建和扩展 Python 应用程序而无需成为系统管理员的开发者和数据科学家撰写了本书。我们预计本书对处理日益增长的问题复杂性和规模（从单线程解决方案到多线程，再到分布式计算）的个人和团队最为有益。

虽然您可以从 Java 使用 Ray，但本书使用 Python，我们假设您对 Python 生态系统有基本的了解。如果您不熟悉 Python，O’Reilly 出版的优秀图书包括 Mark Lutz 的 [`Learning Python`](https://oreil.ly/uPun0) 和 Wes McKinney 的 [`Python for Data Analysis`](https://oreil.ly/F1xgP)。

*无服务器*（Serverless）有点流行词，尽管名字如此，无服务器模型实际上涉及相当多的服务器，但其理念是您不必显式管理它们。对于许多开发者和数据科学家来说，无需担心服务器细节就能让应用自动扩展的承诺非常有吸引力。另一方面，如果您喜欢深入研究服务器的细节、部署机制和负载均衡器，这本书可能不适合您——但希望您会向同事推荐它。

# 您将学到什么

通过阅读本书，您将学习如何利用现有的 Python 技能，使程序能够扩展到单台机器之外。您将了解分布式计算的技术，从远程过程调用到 Actor，再到分布式数据集和机器学习。我们在附录 A 中以一个“接近真实”的示例结束本书，该示例使用了许多这些技术来构建可扩展的后端，同时与基于 Python 的 Web 应用程序集成并在 Kubernetes 上部署。

# 关于责任的说明



常言道，能力越大，责任越大。Ray 及其相关工具使你能够构建更复杂的系统，处理更多的数据和用户。重要的是，不要因为解决问题很有趣就过于兴奋和沉迷其中，而要停下来思考你的决策可能带来的影响。

你无需费力寻找，就能发现许多善意的工程师和数据科学家意外构建了造成毁灭性影响的模型或工具的故事，例如破坏了美国退伍军人事务部的新支付系统，或者开发出基于性别歧视的招聘算法。我们请求你在运用新获得的能力时牢记这一点，因为没有人愿意因为错误的原因被写进教科书。

# 本书使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

*`等宽斜体`*

显示应替换为用户提供的值或由上下文确定的值的文本。

## 提示

此元素表示提示或建议。

## 注意

此元素表示一般性说明。

## 警告

此元素表示警告或注意事项。

# 许可证

本书以印刷形式出版后，除 O’Reilly 独特的设计元素（即封面艺术、设计格式、“外观和感觉”）或 O’Reilly 的商标、服务标志和商品名称外，可在 [Creative Commons Attribution-Noncommercial-NoDerivatives 4.0 International Public License](https://oreil.ly/z976G) 下获取。我们感谢 O’Reilly 允许我们在 Creative Commons 许可下提供本书。我们希望你会选择通过公司费用账户购买多本以支持本书（以及作者）（这是即将到来的任何节日季的绝佳礼物）。

# 使用代码示例

[Scaling Python Machine Learning GitHub 仓库](https://oreil.ly/scaling-python-with-ray-code) 包含本书的大部分示例。本书中的大多数示例位于 *ray_examples* 目录中。与 Dask on Ray 相关的示例位于 *dask* 目录中，而使用 Spark on Ray 的示例位于 *spark* 目录中。

如果你在使用代码示例时遇到技术问题或问题，请发送电子邮件至 *bookquestions@oreilly.com*。

本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在程序和文档中使用它。除非你复制了大量代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O’Reilly 书籍中的示例则需要许可。通过引用本书并引用示例代码来回答问题不需要许可。将本书中大量示例代码纳入产品文档则需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和 ISBN。例如：“*Scaling Python with Ray* by Holden Karau and Boris Lublinsky (O’Reilly). Copyright 2023 Holden Karau and Boris Lublinsky, 978-1-098-11880-8。”

如果你觉得你对代码示例的使用超出了合理使用或上述许可范围，请随时通过 *permissions@oreilly.com* 联系我们。

# O’Reilly 在线学习

## 注意

40 多年来，[*O’Reilly Media*](https://oreilly.com) 一直提供技术和商业培训、知识和见解，以帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O’Reilly 的在线学习平台为你提供按需访问实时培训课程、深入学习路径、交互式编码环境以及来自 O’Reilly 和 200 多家其他出版商的大量文本和视频。更多信息，请访问 [*https://oreilly.com*](https://oreilly.com)。

# 如何联系我们

请将有关本书的评论和问题寄给出版商：

*   O’Reilly Media, Inc.

*   1005 Gravenstein Highway North

*   Sebastopol, CA 95472

*   800-998-9938（美国或加拿大）

*   707-829-0515（国际或本地）

*   707-829-0104（传真）

我们为本书设有一个网页，其中列出了勘误、示例和任何其他信息。你可以通过 [*https://oreil.ly/scaling-python-ray*](https://oreil.ly/scaling-python-ray) 访问此页面。

通过电子邮件 *bookquestions@oreilly.com* 对本书发表评论或提出技术问题。

有关我们书籍和课程的新闻和信息，请访问 [*https://oreilly.com*](https://oreilly.com)。

在 LinkedIn 上找到我们：[*https://linkedin.com/company/oreilly-media*](https://linkedin.com/company/oreilly-media)。

在 Twitter 上关注我们：[*https://twitter.com/oreillymedia*](https://twitter.com/oreillymedia)。

在 YouTube 上观看我们：[*https://youtube.com/oreillymedia*](https://youtube.com/oreillymedia)。

# 致谢

我们要感谢 Carlos Andrade Costa 的贡献，他与我们共同撰写了第 8 章。如果没有它所构建的社区，这本书就不会存在。感谢 Ray/Berkeley 社区和 PyData 社区。感谢所有早期读者和审稿人的贡献和指导。这些审稿人包括 Dean Wampler、Jonathan Dinu、Adam Breindel、Bill Chambers、Trevor Grant、Ruben Berenguel、Michael Behrendt 等等。特别感谢 Ann Spencer 审阅了最终成为本书和 [*Scaling Python with Dask*](https://oreil.ly/fm857)（O’Reilly）的早期提案，后者由 Holden 与 Mika Kimmins 合著。非常感谢 O’Reilly 的编辑和制作团队，特别是 Virginia Wilson 和 Gregory Hyman，帮助我们完善写作，并与我们不知疲倦地合作以最大限度地减少错误、拼写错误等。任何剩余的错误都是作者的责任，有时违背了我们的审稿人和编辑的建议。

## 来自 Holden

我还要感谢我的妻子和合作伙伴忍受我在浴缸里长时间的写作。特别感谢 Timbit 看守房子，并通常给我一个起床的理由（尽管通常对我来说有点太早了）。

## 来自 Boris

我还要感谢我的妻子 Marina 忍受长时间的写作，有时连续几个小时忽视她，以及我在 IBM 的同事们，他们进行了许多富有成效的讨论，帮助我更好地理解了 Ray 的强大功能。

# 第 1 章。什么是 Ray，它适合什么位置？

*Ray* 主要是一个用于快速简单分布式计算的 Python 工具。Ray 由加州大学伯克利分校的 [RISELab](https://oreil.ly/aGtp8) 创建。该实验室的早期迭代创建了最终成为 Apache Spark 的初始软件。RISELab 的研究人员创立了 Anyscale 公司，以继续开发并围绕 Ray 提供产品和服务。

## 注意

你也可以从 Java 使用 Ray。与许多 Python 应用程序一样，Ray 在底层使用了大量的 C++ 和一些 Fortran。Ray 流处理也有一些 Java 组件。

Ray 的目标是解决比其前身更广泛的问题，支持各种可扩展的编程模型，从 Actor 到机器学习（ML）再到数据并行。它的远程函数和 Actor 模型使其成为一个真正通用的开发环境，而不仅仅是大数据。



Ray 能够根据需求自动扩展计算资源，让你专注于代码本身，而无需管理服务器。除了传统的水平扩展（例如增加更多机器）之外，Ray 还可以调度任务以利用不同规格的机器和加速器，例如图形处理单元（GPU）。

自 Amazon Web Services (AWS) Lambda 推出以来，*无服务器计算*的兴趣激增。在这种云计算模型中，云提供商按需分配机器资源，并代表客户管理服务器。Ray 通过提供以下功能，为通用无服务器平台提供了[坚实的基础](https://oreil.ly/BfxqQ)：

*   它隐藏了服务器。Ray 的自动扩缩容功能会根据应用需求透明地管理服务器。

*   通过支持 Actor，Ray 不仅实现了无状态编程模型（这是大多数无服务器实现的典型特征），还实现了有状态模型。

*   它允许你指定资源，包括执行无服务器函数所需的硬件加速器。

*   它支持任务之间的直接通信，从而不仅为简单函数提供支持，也为复杂的分布式应用提供支持。

Ray 提供了丰富的库，简化了能够充分利用 Ray 无服务器能力的应用程序的创建。通常，从数据处理到工作流管理，你需要为所有事情使用不同的工具。通过为你的应用程序的大部分内容使用单一工具，你不仅简化了开发，也简化了运维管理。

在本章中，我们将探讨 Ray 在生态系统中的位置，并帮助你判断它是否适合你的项目。

# 为什么需要 Ray？

当问题变得太大，无法在单个进程中处理时，我们通常需要像 Ray 这样的工具。根据问题的规模，这可能意味着从多核扩展到多机，而 Ray 支持所有这些。如果你发现自己想知道如何应对下个月用户、数据或复杂性的增长，我们希望你能看看 Ray。Ray 的存在是因为扩展软件很难，而且随着时间的推移，这类问题往往会变得更难而不是更简单。

Ray 不仅可以扩展到多台计算机，而且无需你直接管理服务器。计算机科学家 Leslie Lamport [曾说过](https://oreil.ly/QHxmt)，“分布式系统就是这样一种系统：一台你甚至不知道存在的计算机的故障，可能会导致你自己的计算机无法使用。”虽然这种故障仍然可能发生，但 Ray 能够从许多类型的故障中自动恢复。

Ray 可以在你的笔记本电脑上干净地运行，也可以使用相同的 API 进行大规模部署。这为使用 Ray 提供了一个简单的入门选项，无需你上云即可开始实验。一旦你熟悉了 API 和应用程序结构，你只需将代码移动到云端以获得更好的可扩展性，而无需修改代码。这填补了分布式系统和单线程应用程序之间的需求空白。Ray 能够使用与分布式计算相同的抽象来管理多个线程和 GPU。

# 可以在哪里运行 Ray？

Ray 可以部署在各种环境中，从你的笔记本电脑到云端，再到像 Kubernetes 或 Yarn 这样的集群管理器，甚至到你桌子底下隐藏的六个树莓派。^(1) 在本地模式下，入门可以像 `pip install` 和调用 `ray.init` 一样简单。现代 Ray 的大部分功能会在没有上下文时自动初始化一个上下文，让你甚至可以跳过这一步。

Ray 包含的 `ray up` 命令允许你创建集群，并将执行以下操作：

*   使用提供商的软件开发工具包（SDK）配置新的实例/机器（如果在云端或集群管理器上运行），或访问机器（如果直接在物理机上运行）

*   执行 shell 命令以使用所需选项设置 Ray

*   运行任何自定义的、用户定义的设置命令（例如，设置环境变量和安装包）

*   初始化 Ray 集群

*   如果需要，部署自动扩缩容器

除了 `ray up`，如果在 Kubernetes 上运行，你可以使用 Ray Kubernetes operator。虽然 `ray up` 和 Kubernetes operator 是创建 Ray 集群的首选方式，但如果你有一组现有的机器——无论是物理机还是虚拟机（VM），你也可以手动设置 Ray 集群。

根据部署选项，相同的 Ray 代码将可以工作，但速度会有很大差异。例如，当你的代码需要特定的库或硬件时，情况可能会变得更复杂。我们将在下一章更详细地探讨在本地模式下运行 Ray，如果你想进一步扩展，我们将在附录 B 中介绍部署到云端和资源管理器。

# 使用 Ray 运行你的代码

Ray 不仅仅是一个你导入的库；它也是一个集群管理工具。除了导入库，你还需要*连接*到一个 Ray 集群。你有三种方式将你的代码连接到 Ray 集群：

调用不带参数的 `ray.init`

这将启动一个嵌入式的、单节点的 Ray 实例，该实例立即可供应用程序使用。

使用 [Ray Client `ray.init("ray://`*`<head_node_host>`*`:10001")`](https://oreil.ly/7your)

默认情况下，每个 Ray 集群启动时都会在头节点上运行一个 Ray 客户端服务器，该服务器可以接收远程客户端连接。但请注意，当客户端位于远程时，由于广域网（WAN）延迟，直接从客户端运行的某些操作可能会变慢。Ray 对头节点和客户端之间的网络故障不具备弹性。

使用 Ray 命令行 API

你可以使用 `ray submit` 命令在集群上执行 Python 脚本。这将把指定的文件复制到头节点集群，并使用给定的参数执行它。如果你传递参数，你的代码应该使用 Python 的 `sys` 模块，该模块通过 `sys.argv` 提供对任何命令行参数的访问。这消除了使用 Ray Client 时潜在的网络故障点。

# 它在生态系统中的位置是什么？

Ray 处于问题空间的独特交叉点。

Ray 解决的第一个问题是通过管理资源（无论是服务器、线程还是 GPU）来扩展你的 Python 代码。Ray 的核心构建块是一个调度器、分布式数据存储和一个 Actor 系统。Ray 使用的强大调度器足够通用，可以实现简单的工作流，以及处理传统的扩展问题。Ray 的 Actor 系统为你提供了一种处理弹性分布式执行状态的简单方法。因此，Ray 能够充当一个*响应式系统*，其多个组件可以对其周围环境做出反应。

除了可扩展的构建块，Ray 还有更高层次的库，如 Serve、Datasets、Tune、RLlib、Train 和 Workflows，它们存在于机器学习问题领域。这些库是为那些具有更多数据科学背景而非分布式系统背景的人设计的。

总体而言，Ray 生态系统如图 1-2 所示。

![spwr 0102](img/spwr_0102.png)

## 图 1-2\. Ray 生态系统

让我们看看其中一些问题领域，看看 Ray 如何融入并与现有工具进行比较。以下列表改编自 Ray 团队的 [“Ray 1.x 架构”文档](https://oreil.ly/VJFlK)，将 Ray 与几个相关的系统类别进行了比较：

集群编排器

像 [Kubernetes](https://oreil.ly/OpVAA)、[Slurm](https://oreil.ly/GAn27) 和 Yarn 这样的集群编排器负责调度容器。Ray 可以利用这些来分配集群节点。

并行化框架




# Ray 与其他框架的比较

与 Python 并行化框架（如 [multiprocessing](https://oreil.ly/kij8j) 或 [Celery](https://oreil.ly/xwEYN)）相比，Ray 提供了更通用、更高性能的 API。此外，Ray 的分布式对象支持跨并行执行器的数据共享。

## 数据处理框架

与现有的数据处理框架（如 [Spark](https://oreil.ly/7DSc3)、[Mars](https://oreil.ly/ejcw4) 或 [Dask](https://oreil.ly/Ol4SQ)）相比，Ray 的底层 API 更灵活，更适合作为“分布式粘合剂”框架。虽然 Ray 本身不理解数据模式、关系表或流式数据流，但它支持运行许多此类数据处理框架——例如 [Modin](https://oreil.ly/SZKkm)、[Dask on Ray](https://oreil.ly/9O2RK)、[Mars on Ray](https://oreil.ly/GjawU) 和 [Spark on Ray (RayDP)](https://oreil.ly/cSE1V)。

## Actor 框架

与专门的 actor 框架（如 [Erlang](https://oreil.ly/uRUun)、[Akka](https://oreil.ly/Y4O4S) 和 [Orleans](https://oreil.ly/7WOhb)）不同，Ray 将 actor 框架直接集成到编程语言中。此外，Ray 的分布式对象支持跨 actor 的数据共享。

## 工作流

当大多数人谈论工作流时，他们指的是 UI 或脚本驱动的低代码开发。虽然这种方法对非技术用户可能有用，但它经常给软件工程师带来更多痛苦而非价值。Ray 使用编程式工作流实现，类似于 [Cadence](https://oreil.ly/w6pjl)。这种实现结合了 Ray 动态任务图的灵活性和强大的持久性保证。Ray Workflows 提供亚秒级的任务启动开销，并支持包含数十万步骤的工作流。它还利用 Ray 对象存储在步骤之间传递分布式数据集。

## HPC 系统

与暴露任务和 actor API 的 Ray 不同，大多数高性能计算（HPC）系统暴露更底层的消息 API，提供更大的应用灵活性。此外，许多 HPC 实现提供优化的集体通信原语。Ray 提供了一个集体通信库，实现了其中的许多功能。

## 大数据 / 可扩展 DataFrame

Ray 提供了几个用于可扩展 DataFrame 的 API，这是大数据生态系统的基石。Ray 构建在 Apache Arrow 项目之上，提供了一个（有限的）分布式 DataFrame API，称为 `ray.data.Dataset`。这主要用于最简单的转换以及从云或分布式存储读取。除此之外，Ray 还通过 Dask on Ray 提供了更类似 pandas 的体验，它利用了 Dask 接口构建在 Ray 之上。

我们将在第 9 章中介绍可扩展 DataFrame。

> **警告**
>
> 除了前面提到的库之外，您可能会发现对 Mars on Ray 或 Ray（已弃用）内置 pandas 支持的引用。这些库不支持分布式模式，因此可能会限制您的可扩展性。这是一个快速发展的领域，是未来值得关注的方向。

## 机器学习

Ray 有多个 ML 库，在大多数情况下，它们的作用是将 ML 的许多复杂部分委托给现有工具（如 PyTorch、scikit-learn 和 TensorFlow），同时使用 Ray 的分布式计算设施进行扩展。*Ray Tune* 实现超参数调优，利用 Ray 在分布式机器集上并行训练许多本地 Python 模型的能力。*Ray Train* 使用 PyTorch 或 TensorFlow 实现分布式训练。Ray 的 *RLlib* 接口提供具有核心算法的强化学习。

使 Ray 从纯数据并行 ML 系统中脱颖而出的部分原因是其 actor 模型，它允许更容易地跟踪状态（包括参数）和 worker 间通信。您可以使用此模型实现自己的自定义算法，这些算法不属于 Ray Core。

我们将在第 10 章中更详细地介绍 ML。

## 工作流调度

工作流调度是乍一看可能非常简单的领域之一。工作流“只是”需要完成的工作图。然而，所有程序都可以表示为“只是”需要完成的工作图。Ray 2.0 中的新功能是 Workflows 库，用于简化表达传统业务逻辑工作流和大规模（例如 ML 训练）工作流。

Ray 在工作流调度方面是独特的，因为它允许任务调度其他任务，而无需回调中央节点。这提供了更大的灵活性和吞吐量。

如果您觉得 Ray 的工作流引擎太底层，可以使用 Ray 来运行 Apache Airflow。Airflow 是大数据领域中较流行的工作流调度引擎之一。[Apache Airflow Provider for Ray](https://oreil.ly/sxMC8) 允许您将 Ray 集群用作 Airflow 的 worker 池。

我们将在第 8 章中介绍工作流调度。

## 流处理

流处理通常被认为是处理“实时”数据或“到达时”数据。流处理增加了另一层复杂性，尤其是当您尝试接近实时时，并非所有数据总是按顺序或按时到达。Ray 提供标准的流处理原语，并可以使用 Kafka 作为流数据源和接收器。Ray 使用其 actor 模型 API 与流数据交互。

Ray 流处理，就像许多在批处理系统上附加的流处理系统一样，有一些有趣的怪癖。值得注意的是，Ray 流处理在 Java 中实现了更多的逻辑，这与 Ray 的其余部分不同。这可能使调试流处理应用程序比 Ray 中的其他组件更具挑战性。

我们将在第 6 章中介绍如何使用 Ray 构建流处理应用程序。

## 交互式

并非所有“实时”应用程序都一定是流处理应用程序。一个常见的例子是交互式探索数据集。类似地，与用户输入交互（例如，服务模型）可以被认为是交互式而非批处理过程，但它与 Ray Serve 的流处理库分开处理。

# Ray 不是什么

虽然 Ray 是一个通用的分布式系统，但重要的是要注意 Ray 不是什么（至少，不付出大量努力就不是）：

*   结构化查询语言（SQL）或分析引擎

*   数据存储系统

*   适合运行核反应堆

*   完全语言无关

Ray 可以用来做所有这些事情中的一点，但您可能更适合使用更专业的工具。例如，虽然 Ray 确实有一个键/值存储，但它不是为在主节点丢失后生存而设计的。这并不意味着如果您发现自己正在处理需要一点 SQL 或一些非 Python 库的问题，Ray 无法满足您的需求——您可能只需要引入额外的工具。

# 结论

Ray 有潜力极大地简化您对中大规模问题的开发和运营开销。它通过提供跨各种传统上独立问题的统一 API，同时提供无服务器可扩展性来实现这一点。如果您遇到的问题跨越 Ray 服务的领域，或者只是厌倦了管理自己的集群的运营开销，我们希望您能加入我们学习 Ray 的旅程。

在下一章中，我们将向您展示如何在本地模式下将 Ray 安装到您的机器上。我们还将查看 Ray 支持的一些生态系统（包括 actor 和大数据）的一些 Hello World 示例。

^(1) ARM 支持（包括 Raspberry PI）目前需要手动构建。

# 第 2 章. Ray 入门（本地）




正如我们所讨论的，Ray 适用于从单台计算机到集群的资源管理。从本地安装开始更为简单，它利用了多核/多 CPU 机器的并行性。即使部署到集群，你也需要在本地安装 Ray 以进行开发。安装 Ray 后，我们将向你展示如何创建和调用你的第一个异步并行化函数，并在 actor 中存储状态。

> **提示**
>
> 如果你时间紧迫，也可以使用[书籍 GitHub 仓库上的 Gitpod](https://oreil.ly/7YUbX) 来获取包含示例的 Web 环境，或者查看 [Anyscale 的托管 Ray](https://oreil.ly/UacuZ)。

# 安装

安装 Ray，即使在单台机器上，也可能从相对简单到相当复杂。Ray 按照正常的发布周期以及每夜构建版本向 Python 包索引 (PyPI) 发布 wheel 包。这些 wheel 包目前仅适用于 x86 用户，因此 ARM 用户大多需要从源代码构建 Ray。^(1)

> **提示**
>
> macOS 上的 M1 ARM 用户可以使用 Rosetta 运行 x86 包。虽然会有一些性能下降，但设置要简单得多。要使用 x86 包，请为 macOS 安装 Anaconda。

## 为 x86 和 M1 ARM 安装

大多数用户可以运行 `pip install -U ray` 从 PyPI 自动安装 Ray。当你需要在多台机器上分发计算时，通常在 Conda 环境中工作会更容易，这样你可以匹配集群的 Python 版本并了解你的包依赖关系。示例 2-1 中的命令设置了一个全新的 Conda 环境，包含 Python 并安装了具有最小依赖项的 Ray。

### 示例 2-1\. [在 Conda 环境中安装 Ray](https://oreil.ly/rxdEC)

```
conda create -n ray python=3.7  mamba -y
conda activate ray
# In a Conda env this won't be auto-installed with Ray, so add them
pip install jinja2 python-dateutil cloudpickle packaging pygments \
    psutil nbconvert ray
```

## 为 ARM 安装（从源代码）

对于 ARM 用户或任何系统架构没有预构建 wheel 包的用户，你需要从源代码构建 Ray。在我们的 ARM Ubuntu 系统上，我们需要安装额外的包，如示例 2-2 所示。

### 示例 2-2\. [从源代码安装 Ray](https://oreil.ly/k97Lt)

```
sudo apt-get install -y git tzdata bash libhdf5-dev curl pkg-config wget \
  cmake build-essential zlib1g-dev zlib1g openssh-client gnupg unzip libunwind8 \
  libunwind-dev openjdk-11-jdk git
# Depending on Debian version
sudo apt-get install -y libhdf5-100 || sudo apt-get install -y libhdf5-103
# Install bazelisk to install bazel (needed for Ray's CPP code)
# See https://github.com/bazelbuild/bazelisk/releases
# On Linux ARM
BAZEL=bazelisk-linux-arm64
# On Mac ARM
# BAZEL=bazelisk-darwin-arm64
wget -q https://github.com/bazelbuild/bazelisk/releases/download/v1.10.1/${BAZEL} \
  -O /tmp/bazel
chmod a+x /tmp/bazel
sudo mv /tmp/bazel /usr/bin/bazel
# Install node, needed for the UI
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo bash -
sudo apt-get install -y nodejs
```

如果你是不想使用 Rosetta 的 M1 Mac 用户，你需要安装一些依赖项。你可以使用 Homebrew 和 `pip` 来安装它们，如示例 2-3 所示。

### 示例 2-3\. [安装 M1 上所需的额外依赖项](https://oreil.ly/4KDxL)

```
brew install bazelisk wget python@3.8 npm
# Make sure Homebrew Python is used before system Python
export PATH=$(brew --prefix)/opt/python@3.8/bin/:$PATH
echo "export PATH=$(brew --prefix)/opt/python@3.8/bin/:$PATH" >> ~/.zshrc
echo "export PATH=$(brew --prefix)/opt/python@3.8/bin/:$PATH" >> ~/.bashrc
# Install some libraries vendored incorrectly by Ray for ARM
pip3 install --user psutil cython colorama
```

你需要单独构建一些 Ray 组件，因为它们是用不同的语言编写的。这确实使安装更加复杂，但你可以按照示例 2-4 中的步骤操作。

### 示例 2-4\. [安装 Ray 原生构建工具链的构建工具](https://oreil.ly/k97Lt)

```
git clone https://github.com/ray-project/ray.git
cd ray
# Build the Ray UI
pushd python/ray/new_dashboard/client; npm install && npm ci && npm run build; popd
# Specify a specific bazel version as newer ones sometimes break.
export USE_BAZEL_VERSION=4.2.1
cd python
# Mac ARM USERS ONLY: clean up the vendored files
rm -rf ./thirdparty_files
# Install in edit mode or build a wheel
pip install -e .
# python setup.py bdist_wheel
```

> **提示**
>
> 构建中最慢的部分是编译 C++ 代码，即使在现代机器上也可能轻松花费长达一个小时。如果你有一个包含大量 ARM 机器的集群，构建一次 wheel 包并在集群上重复使用通常是值得的。

# Hello World

现在你已经安装了 Ray，是时候了解一些 Ray API 了。我们将在后面更详细地介绍这些 API，所以现在不要太纠结于细节。

## Ray Remote (Task/Futures) Hello World

Ray 的核心构建块之一是远程函数，它返回 futures。这里的术语 *remote* 表示 *相对于我们的主进程是远程的*，可以在同一台或不同的机器上。

为了更好地理解这一点，你可以编写一个返回其运行位置的函数。Ray 将工作分配给多个进程，在分布式模式下，分配给多个主机。示例 2-5 显示了此函数的本地（非 Ray）版本。

### 示例 2-5\. [一个本地（常规）函数](https://oreil.ly/perip)

```
def hi():
    import os
    import socket
    return f"Running on {socket.gethostname()} in pid {os.getpid()}"
```

你可以使用 `ray.remote` 装饰器来创建远程函数。调用远程函数与调用本地函数有点不同，它是通过调用函数上的 `.remote` 来完成的。当你调用远程函数时，Ray 会立即返回一个 future，而不是阻塞等待结果。你可以使用 `ray.get` 来获取这些 future 中返回的值。要将示例 2-5 转换为远程函数，你只需要使用 `ray.remote` 装饰器，如示例 2-6 所示。

### 示例 2-6\. [将前面的函数转换为远程函数](https://oreil.ly/perip)

```
@ray.remote
def remote_hi():
    import os
    import socket
    return f"Running on {socket.gethostname()} in pid {os.getpid()}"
future = remote_hi.remote()
ray.get(future)
```

当你运行这两个示例时，你会看到第一个在同一个进程中执行，而 Ray 将第二个调度到另一个进程中。当我们运行这两个示例时，我们分别得到 `Running on jupyter-holdenk in pid 33` 和 `Running on jupyter-holdenk in pid 173`。

## Sleepy task

理解远程 futures 如何提供帮助的一个简单（尽管是人为的）方法是创建一个故意缓慢的函数（在我们的例子中是 `slow_task`），并让 Python 在常规函数调用和 Ray 远程调用中进行计算。参见示例 2-7。

### 示例 2-7\. [使用 Ray 并行化一个故意缓慢的函数](https://oreil.ly/perip)

```
import timeit

def slow_task(x):
    import time
    time.sleep(2) # Do something sciency/business
    return x

@ray.remote
def remote_task(x):
    return slow_task(x)

things = range(10)

very_slow_result = map(slow_task, things)
slowish_result = map(lambda x: remote_task.remote(x), things)

slow_time = timeit.timeit(lambda: list(very_slow_result), number=1)
fast_time = timeit.timeit(lambda: list(ray.get(list(slowish_result))), number=1)
print(f"In sequence {slow_time}, in parallel {fast_time}")
```



当你运行这段代码时，你会看到通过使用 Ray 远程函数，你的代码能够同时执行多个远程函数。虽然你可以通过使用 `multiprocessing` 在没有 Ray 的情况下实现这一点，但 Ray 会为你处理所有细节，并且最终还能扩展到多台机器。

## 嵌套和链式任务

Ray 在分布式处理领域的一个显著特点是允许嵌套和链式任务。在其他任务内部启动更多任务可以使某些类型的递归算法更容易实现。

使用嵌套任务的一个更直接的例子是网络爬虫。在网络爬虫中，我们访问的每个页面都可以启动对该页面上链接的多次额外访问，如 示例 2-8 所示。

### 示例 2-8\. [使用嵌套任务的网络爬虫](https://oreil.ly/perip)

```python
@ray.remote
def crawl(url, depth=0, maxdepth=1, maxlinks=4):
    links = []
    link_futures = []
    import requests
    from bs4 import BeautifulSoup
    try:
        f = requests.get(url)
        links += [(url, f.text)]
        if (depth > maxdepth):
            return links # base case
        soup = BeautifulSoup(f.text, 'html.parser')
        c = 0
        for link in soup.find_all('a'):
            try:
                c = c + 1
                link_futures += [crawl.remote(link["href"], depth=(depth+1),
                                   maxdepth=maxdepth)]
                # Don't branch too much; we're still in local mode and the web is big
                if c > maxlinks:
                    break
            except:
                pass
        for r in ray.get(link_futures):
            links += r
        return links
    except requests.exceptions.InvalidSchema:
        return [] # Skip nonweb links
    except requests.exceptions.MissingSchema:
        return [] # Skip nonweb links

ray.get(crawl.remote("http://holdenkarau.com/"))
```

许多其他系统要求所有任务都在中央协调节点上启动。即使是那些支持以嵌套方式启动任务的系统，通常也依赖于中央调度器。

## 数据 Hello World

Ray 有一个功能相对有限的数据集 API，用于处理结构化数据。Apache Arrow 为 Ray 的 Datasets API 提供支持。Arrow 是一种面向列、与语言无关的格式，具有一些流行的操作。许多流行工具支持 Arrow，允许在它们之间轻松传输（例如 Spark、Ray、Dask 和 TensorFlow）。

Ray 最近在 1.9 版本中添加了对数据集的按键聚合功能。最流行的分布式数据示例是词频统计，它需要聚合操作。我们可以通过构建一个网页数据集来执行易于并行化的任务，例如 map 转换，如 示例 2-9 所示。

### 示例 2-9\. [构建网页数据集](https://oreil.ly/perip)

```python
# Create a dataset of URL objects. We could also load this from a text file
# with ray.data.read_text()
urls = ray.data.from_items([
    "https://github.com/scalingpythonml/scalingpythonml",
    "https://github.com/ray-project/ray"])

def fetch_page(url):
    import requests
    f = requests.get(url)
    return f.text

pages = urls.map(fetch_page)
# Look at a page to make sure it worked
pages.take(1)
```

Ray 1.9 添加了 `GroupedDataset` 以支持各种聚合操作。通过使用列名或返回键的函数调用 `groupby`，你会得到一个 `GroupedDataset`。`GroupedDataset` 内置支持 `count`、`max`、`min` 和其他常见聚合。你可以使用 `GroupedDataset` 将 示例 2-9 扩展为词频统计示例，如 示例 2-10 所示。

### 示例 2-10\. [将网页数据集转换为单词](https://oreil.ly/perip)

```python
words = pages.flat_map(lambda x: x.split(" ")).map(lambda w: (w, 1))
grouped_words = words.groupby(lambda wc: wc[0])
```

当你需要超越内置操作时，Ray 支持自定义聚合，前提是你实现其接口。我们将在 第 9 章 中更详细地介绍数据集，包括聚合函数。

## 注意

Ray 对其 Dataset API 使用 *阻塞求值*。当你在 Ray 数据集上调用一个函数时，它会等待完成结果，而不是返回一个 future。Ray Core API 的其余部分使用 future。

如果你想要一个功能齐全的 DataFrame API，你可以将你的 Ray 数据集转换为 Dask。第 9 章 介绍了如何使用 Dask 进行更复杂的操作。如果你有兴趣了解更多关于 Dask 的信息，请查看 [*Scaling Python with Dask*](https://oreil.ly/LKMlO)（O’Reilly），这是 Holden 与 Mika Kimmins 合著的。

## Actor Hello World

Ray 的独特之处之一在于它对 actor 的强调。actor 为你提供了管理执行状态的工具，这是扩展系统时更具挑战性的部分之一。actor 发送和接收消息，并相应地更新其状态。这些消息可以来自其他 actor、程序或你的主执行线程（通过 Ray 客户端）。

对于每个 actor，Ray 都会启动一个专用进程。每个 actor 都有一个等待处理的消息邮箱。当你调用一个 actor 时，Ray 会向相应的邮箱添加一条消息，这允许 Ray 序列化消息处理，从而避免昂贵的分布式锁。actor 可以返回值以响应消息，因此当你向 actor 发送消息时，Ray 会立即返回一个 future，以便你可以在 actor 完成处理你的消息后获取该值。

Ray actor 的创建和调用方式与远程函数类似，但使用 Python 类，这为 actor 提供了一个存储状态的地方。你可以通过修改经典的“Hello World”示例来按顺序向你问好，从而看到这一点，如 示例 2-11 所示。

### 示例 2-11\. [Actor Hello World](https://oreil.ly/perip)

```python
@ray.remote
class HelloWorld(object):
    def __init__(self):
        self.value = 0
    def greet(self):
        self.value += 1
        return f"Hi user #{self.value}"

# Make an instance of the actor
hello_actor = HelloWorld.remote()

# Call the actor
print(ray.get(hello_actor.greet.remote()))
print(ray.get(hello_actor.greet.remote()))
```

这个例子相当基础；它缺乏任何容错性或每个 actor 内部的并发性。我们将在 第 4 章 中更深入地探讨这些内容。

# 结论

在本章中，你在本地机器上安装了 Ray 并使用了它的许多核心 API。在大多数情况下，你可以继续在本地模式下运行我们为本书挑选的示例。当然，本地模式可能会限制你的规模或需要更长的运行时间。

在下一章中，我们将探讨 Ray 背后的一些核心概念。其中一个概念（容错性）用集群或云来说明会更容易。因此，如果你有云账户或集群的访问权限，现在是跳转到 附录 B 查看部署选项的绝佳时机。

^(1) 随着 ARM 的日益普及，Ray 更有可能添加 ARM 轮子，因此这希望是暂时的。

^(2) Actor 仍然比无锁远程函数更昂贵，后者可以水平扩展。例如，许多 worker 调用同一个 actor 来更新模型权重，仍然会比易于并行化的操作慢。

# 第 3 章\. 远程函数

在构建大规模现代应用程序时，你通常需要某种形式的分布式或并行计算。许多 Python 开发者是通过 [multiprocessing 模块](https://oreil.ly/qj72E) 接触到并行计算的。Multiprocessing 在处理现代应用程序的需求方面能力有限。这些需求包括：

*   在多个核心或机器上运行相同的代码

*   使用工具来处理机器和处理故障



高效处理大型参数

轻松在进程间传递信息

与多进程不同，Ray 的远程函数满足这些要求。需要注意的是，尽管名为 *remote*，但它并不一定指代另一台计算机；该函数可能在同一台机器上运行。Ray 提供的是将函数调用映射到正确进程的服务。Ray 接管了对该函数的调用分发，而不是在同一个进程中运行。调用远程函数时，你实际上是在多个核心或不同机器上异步运行，而无需关心如何或在哪里运行。

## Note

*异步* 是一种花哨的说法，指的是同时运行多个任务而无需相互等待。

在本章中，你将学习如何创建远程函数、等待其完成以及获取结果。掌握基础知识后，你将学习如何将远程函数组合在一起以创建更复杂的操作。在深入之前，让我们先理解上一章中略过的一些内容。

# Ray 远程函数基础

在 示例 2-7 中，你学习了如何创建一个基本的 Ray 远程函数。

当你调用远程函数时，它会立即返回一个 `ObjectRef`（一个 future），这是对远程对象的引用。Ray 在后台的独立工作进程上创建并执行任务，并在完成后将结果写入原始引用。然后你可以对 `ObjectRef` 调用 `ray.get` 来获取值。请注意，`ray.get` 是一个阻塞方法，它会等待任务执行完成后再返回结果。

示例 2-7 中的一些细节值得理解。该示例在将迭代器传递给 `ray.get` 之前将其转换为列表。当 `ray.get` 接收一个 future 列表或单个 future 时，你需要这样做。^(1) 该函数会等待所有对象就绪，以便按顺序返回列表。

## Tip

与常规 Ray 远程函数一样，考虑每次远程调用中完成的工作量非常重要。例如，使用 `ray.remote` 递归计算阶乘会比在本地计算慢，因为每个函数内部的工作量很小，即使整体工作量可能很大。确切的时间取决于集群的繁忙程度，但作为一般规则，任何在几秒内执行且不需要特殊资源的任务都不值得远程调度。

在我们目前的示例中，使用 `ray.get` 是可以的，因为所有 future 的执行时间相同。如果执行时间不同，例如在不同大小的数据批次上训练模型，并且你不需要同时获取所有结果，这可能会非常浪费。你应该使用 `ray.wait`，而不是直接调用 `ray.get`，它会返回指定数量的已完成 future。要查看性能差异，你需要修改远程函数以具有可变的睡眠时间，如 示例 3-1 所示。

### 示例 3-1\. [具有不同执行时间的远程函数](https://oreil.ly/UdVmt)

```
@ray.remote
def remote_task(x):
    time.sleep(x)
    return x
```

如你所回忆的，示例远程函数根据输入参数休眠。由于范围是升序的，对其调用远程函数将导致 future 按顺序完成。为确保 future 不会按顺序完成，你需要修改列表。一种方法是在将远程函数映射到 `things` 之前调用 `things.sort(reverse=True)`。

要查看使用 `ray.get` 和 `ray.wait` 之间的差异，你可以编写一个函数，从 future 中收集值，并在每个对象上添加一些时间延迟以模拟业务逻辑。

第一个选项不使用 `ray.wait`，更简单易读，如 示例 3-2 所示，但不建议在生产环境中使用。

### 示例 3-2\. [不使用等待的 `ray.get`](https://oreil.ly/UdVmt)

```
# 按顺序处理
def in_order():
    # 创建 future
    futures = list(map(lambda x: remote_task.remote(x), things))
    values = ray.get(futures)
    for v in values:
        print(f" Completed {v}")
        time.sleep(1) # 业务逻辑在此处
```

第二个选项更复杂，如 示例 3-3 所示。它通过调用 `ray.wait` 来查找下一个可用的 future，并迭代直到所有 future 完成。`ray.wait` 返回两个列表：一个是已完成任务的对象引用列表（大小为请求的数量，默认为 1），另一个是其余对象引用的列表。

### 示例 3-3\. [使用 `ray.wait`](https://oreil.ly/UdVmt)

```
# 当结果可用时处理
def as_available():
    # 创建 future
    futures = list(map(lambda x: remote_task.remote(x), things))
    # 当仍有待处理的 future 时
    while len(futures) > 0:
        ready_futures, rest_futures = ray.wait(futures)
        print(f"Ready {len(ready_futures)} rest {len(rest_futures)}")
        for id in ready_futures:
            print(f'completed value {id}, result {ray.get(id)}')
            time.sleep(1) # 业务逻辑在此处
        # 我们只需要等待那些尚未可用的
        futures = rest_futures
```

使用 `timeit.time` 并行运行这些函数，你可以看到性能差异。需要注意的是，这种性能改进取决于非并行化业务逻辑（循环中的逻辑）所需的时间。如果你只是对结果求和，直接使用 `ray.get` 可能没问题，但如果你执行更复杂的操作，你应该使用 `ray.wait`。当我们运行时，我们看到 `ray.wait` 的性能大约快两倍。你可以尝试改变睡眠时间，看看效果如何。

你可能希望为 `ray.wait` 指定几个可选参数之一：

`num_returns`

Ray 在返回前等待完成的 `ObjectRef` 对象数量。你应该将 `num_returns` 设置为小于或等于输入 `ObjectRef` 对象列表的长度；否则，函数将抛出异常。^(2) 默认值为 1。

`timeout`

返回前等待的最大时间（以秒为单位）。默认为 -1（视为无限）。

`fetch_local`

如果你只关心确保 future 已完成，可以通过将此设置为 `false` 来禁用结果获取。

## Tip

`timeout` 参数在 `ray.get` 和 `ray.wait` 中都极其重要。如果未指定此参数，并且你的某个远程函数行为异常（永不完成），`ray.get` 或 `ray.wait` 将永远不会返回，你的程序将永远阻塞。^(3) 因此，对于任何生产代码，我们建议你在两者中都使用 `timeout` 参数以避免死锁。

Ray 的 `get` 和 `wait` 函数处理超时的方式略有不同。当超时发生时，Ray 不会在 `ray.wait` 上引发异常；相反，它只是返回比 `num_returns` 更少的就绪 future。但是，如果 `ray.get` 遇到超时，Ray 将引发 `GetTimeoutError`。请注意，`wait`/`get` 函数的返回并不意味着你的远程函数将被终止；它仍将在专用进程中运行。如果你想释放资源，可以显式终止你的 future（参见以下提示）。

## Tip



由于 `ray.wait` 可能以任意顺序返回结果，因此**绝对不能**依赖结果的顺序。如果你需要对不同的记录进行不同的处理（例如，测试 A 组和 B 组的混合数据），你应该将这种信息编码到结果中（通常使用类型）。

如果某个任务在合理时间内未能完成（例如，出现“掉队者”），你可以使用与 `wait`/`get` 相同的 `ObjectRef`，通过 `ray.cancel` 来取消该任务。你可以修改之前的 `ray.wait` 示例，添加超时并取消任何“有问题”的任务，最终得到类似 示例 3-4 的代码。

### 示例 3-4\. [使用带超时和取消功能的 `ray.wait`](https://oreil.ly/UdVmt)

```
futures = list(map(lambda x: remote_task.remote(x), [1, threading.TIMEOUT_MAX]))
# 当仍有待处理的 future 时
while len(futures) > 0:
    # 实际上，10 秒对于大多数情况来说太短了
    ready_futures, rest_futures = ray.wait(futures, timeout=10, num_returns=1)
    # 如果返回的数量少于 num_returns
    if len(ready_futures) < 1:
        print(f"Timed out on {rest_futures}")
        # 对于长时间运行且不需要的任务，取消是个好主意
        ray.cancel(*rest_futures)
        # 由于已超过超时时间，你应该中断循环
        break
    for id in ready_futures:
        print(f'completed value {id}, result {ray.get(id)}')
        futures = rest_futures
```

## 警告

取消任务不应成为你正常程序流程的一部分。如果你发现自己需要频繁取消任务，你应该调查一下原因。对已取消任务的任何后续 `wait` 或 `get` 调用，其行为是未定义的，可能会引发异常或返回错误结果。

我们在上一章跳过了另一个小点：虽然到目前为止的示例只返回单个值，但 Ray 远程函数可以像普通 Python 函数一样返回多个值。

对于在分布式环境中运行的程序，容错性是一个重要的考虑因素。假设执行任务的 worker 意外死亡（因为进程崩溃或机器故障）。Ray 会（在延迟后）重新运行该任务，直到任务成功或超过最大重试次数。我们将在 第 5 章 中更详细地介绍容错性。

# Ray 远程函数的组合

你可以通过组合来使你的远程函数更加强大。在 Ray 中，远程函数组合的两种最常见方法是**流水线**和**嵌套并行**。你可以使用嵌套并行来组合函数，以表达递归函数。Ray 还允许你表达顺序依赖关系，而无需在驱动程序中阻塞或收集结果，这被称为*流水线*。

你可以通过使用来自先前 `ray.remote` 的 `ObjectRef` 对象作为新远程函数调用的参数来构建流水线函数。Ray 会自动获取 `ObjectRef` 对象，并将底层对象传递给你的函数。这种方法允许在函数调用之间轻松协调。此外，这种方法最大限度地减少了数据传输；结果将直接发送到执行第二个远程函数的节点。一个简单的顺序计算示例如 示例 3-5 所示。

### 示例 3-5\. [Ray 流水线/带任务依赖的顺序远程执行](https://oreil.ly/UdVmt)

```
@ray.remote
def generate_number(s: int, limit: int, sl: float) -> int :
   random.seed(s)
   time.sleep(sl)
   return random.randint(0, limit)

@ray.remote
def sum_values(v1: int, v2: int, v3: int) -> int :
   return v1+v2+v3

# 获取结果
print(ray.get(sum_values.remote(generate_number.remote(1, 10, .1),
       generate_number.remote(5, 20, .2), generate_number.remote(7, 15, .3))))
```

这段代码定义了两个远程函数，然后启动了第一个函数的三个实例。这三个实例的 `ObjectRef` 对象随后被用作第二个函数的输入。在这种情况下，Ray 会等待所有三个实例完成，然后才开始执行 `sum_values`。你不仅可以使用这种方法传递数据，还可以表达基本的工作流风格依赖关系。你可以传递的 `ObjectRef` 对象数量没有限制，同时也可以传递“普通”的 Python 对象。

你*不能*使用包含 `ObjectRef` 的 Python 结构（例如，列表、字典或类）来代替直接使用 `ObjectRef`。Ray 只等待并解析直接传递给函数的 `ObjectRef` 对象。如果你尝试传递一个结构，你将不得不在函数内部自己执行 `ray.wait` 和 `ray.get`。示例 3-6 是 示例 3-5 的一个变体，但它无法工作。

### 示例 3-6\. [无法工作的带任务依赖的顺序远程函数执行](https://oreil.ly/UdVmt)

```
@ray.remote
def generate_number(s: int, limit: int, sl: float) -> int :
   random.seed(s)
   time.sleep(sl)
   return random.randint(0, limit)

@ray.remote
def sum_values(values: []) -> int :
   return sum(values)

# 获取结果
print(ray.get(sum_values.remote([generate_number.remote(1, 10, .1),
       generate_number.remote(5, 20, .2), generate_number.remote(7, 15, .3)])))
```

示例 3-6 从 示例 3-5 修改而来，它接受一个 `ObjectRef` 对象列表作为参数，而不是 `ObjectRef` 对象本身。Ray 不会“查看”传入的任何结构内部。因此，该函数将立即被调用，并且由于类型不匹配，函数将因错误 `TypeError: unsupported operand type(s) for +: 'int' and 'ray._raylet.ObjectRef'` 而失败。你可以通过使用 `ray.wait` 和 `ray.get` 来修复此错误，但这仍然会过早地启动函数，导致不必要的阻塞。

在另一种组合方法，即*嵌套并行*中，你的远程函数会启动额外的远程函数。这在许多情况下都很有用，包括实现递归算法以及将超参数调优与并行模型训练相结合。^(4) 让我们看看实现嵌套并行的两种方式（示例 3-7）。

### 示例 3-7\. [实现嵌套并行](https://oreil.ly/UdVmt)

```
@ray.remote
def generate_number(s: int, limit: int) -> int :
   random.seed(s)
   time.sleep(.1)
   return randint(0, limit)

@ray.remote
def remote_objrefs():
   results = []
   for n in range(4):
       results.append(generate_number.remote(n, 4*n))
   return results

@ray.remote
def remote_values():
   results = []
   for n in range(4):
       results.append(generate_number.remote(n, 4*n))
   return ray.get(results)

print(ray.get(remote_values.remote()))
futures = ray.get(remote_objrefs.remote())
while len(futures) > 0:
    ready_futures, rest_futures = ray.wait(futures, timeout=600, num_returns=1)
    # 如果返回的数量少于 num_returns，则发生了超时
    if len(ready_futures) < 1:
        ray.cancel(*rest_futures)
        break
    for id in ready_futures:
        print(f'completed result {ray.get(id)}')
        futures = rest_futures
```

这段代码定义了三个远程函数：

`generate_numbers`
一个生成随机数的简单函数。

`remote_objrefs`
调用多个远程函数并返回结果 `ObjectRef` 对象。

`remote_values`
调用多个远程函数，等待它们完成，并返回结果值。



正如你从这个例子中看到的，嵌套并行性允许两种方法。在第一种情况（`remote_objrefs`）中，你将所有`ObjectRef`对象返回给聚合函数的调用者。调用代码负责等待所有远程函数的完成并处理结果。在第二种情况（`remote_values`）中，聚合函数等待所有远程函数的执行完成，并返回实际的执行结果。

返回所有`ObjectRef`对象允许在非顺序消费方面具有更大的灵活性，正如在`ray.await`中描述的那样，但它不适用于许多递归算法。对于许多递归算法（例如，快速排序、阶乘等），我们需要执行多个级别的组合步骤，这要求在每个递归级别上组合结果。

# Ray 远程函数最佳实践

当你使用远程函数时，请记住不要让它们变得太小。如果任务非常小，使用 Ray 可能比不使用 Ray 的 Python 花费更长的时间。原因是每次任务调用都有相当大的开销——例如，调度、数据传递、进程间通信（IPC）和更新系统状态。为了从并行执行中获得真正的优势，你需要确保这个开销与函数本身的执行时间相比可以忽略不计。^(5)

正如本章所述，Ray `remote`最强大的功能之一是能够并行化函数的执行。一旦你调用远程函数，对远程对象（future）的句柄会立即返回，调用者可以继续在本地执行或使用额外的远程函数。如果此时你调用`ray.get`，你的代码将阻塞，等待远程函数完成，因此你将没有并行性。为了确保代码的并行化，你应该只在绝对需要数据来继续主线程执行时才调用`ray.get`。此外，正如我们所描述的，建议使用`ray.wait`而不是直接使用`ray.get`。另外，如果一个远程函数的结果是执行另一个远程函数所必需的，请考虑使用流水线（如前所述）来利用 Ray 的任务协调。

当你向远程函数提交参数时，Ray 不会直接将它们提交给远程函数，而是将参数复制到对象存储中，然后将`ObjectRef`作为参数传递。因此，如果你将相同的参数发送给多个远程函数，你会因为多次将相同的数据存储到对象存储中而付出（性能）代价。数据越大，代价越大。为了避免这种情况，如果你需要将相同的数据传递给多个远程函数，更好的选择是首先将共享数据放入对象存储中，并使用生成的`ObjectRef`作为函数的参数。我们在“Ray 对象”中说明了如何做到这一点。

正如我们将在第 5 章中展示的，远程函数调用由 Raylet 组件完成。如果你从单个客户端调用大量远程函数，所有这些调用都由单个 Raylet 完成。因此，给定的 Raylet 处理这些请求需要一定的时间，这可能导致启动所有函数的延迟。更好的方法，如[“Ray 设计模式”文档](https://oreil.ly/PTZOI)中所述，是使用调用树——如前一节所述的嵌套函数调用。基本上，客户端创建几个远程函数，每个函数又创建更多的远程函数，依此类推。在这种方法中，调用分布在多个 Raylet 上，允许调度更快地发生。

每次你使用`@ray.remote`装饰器定义远程函数时，Ray 都会将这些定义导出到所有 Ray 工作节点，这需要时间（特别是如果你有很多节点）。为了减少函数导出的数量，一个好的做法是在顶层定义尽可能多的远程任务，而不是在循环和使用它们的局部函数中定义。

# 通过一个示例将它们整合在一起

由其他模型组成的 ML 模型（例如，集成模型）非常适合使用 Ray 进行评估。示例 3-8 展示了使用 Ray 的函数组合为一个假设的网页链接垃圾邮件模型是什么样子。

### 示例 3-8\. [集成模型](https://oreil.ly/UdVmt)

```python
import random

@ray.remote
def fetch(url: str) -> Tuple[str, str]:
    import urllib.request
    with urllib.request.urlopen(url) as response:
       return (url, response.read())

@ray.remote
def has_spam(site_text: Tuple[str, str]) -> bool:
    # Open the list of spammers or download it
    spammers_url = (
        "https://raw.githubusercontent.com/matomo-org/" + 
        "referrer-spam-list/master/spammers.txt"
    )
    import urllib.request
    with urllib.request.urlopen(spammers_url) as response:
            spammers = response.readlines()
            for spammer in spammers:
                if spammer in site_text[1]:
                    return True
    return False

@ray.remote
def fake_spam1(us: Tuple[str, str]) -> bool:
    # You should do something fancy here with TF or even just NLTK
    time.sleep(10)
    if random.randrange(10) == 1:
        return True
    else:
        return False

@ray.remote
def fake_spam2(us: Tuple[str, str]) -> bool:
    # You should do something fancy here with TF or even just NLTK
    time.sleep(5)
    if random.randrange(10) > 4:
        return True
    else:
        return False

@ray.remote
def combine_is_spam(us: Tuple[str, str], model1: bool, model2: bool, model3: bool) -> 
Tuple[str, str, bool]:
    # Questionable fake ensemble
    score = model1 * 0.2 + model2 * 0.4 + model3 * 0.4
    if score > 0.2:
        return True
    else:
        return False
```

通过使用 Ray，你不需要等待所有模型评估时间的总和，而是只需要等待最慢的模型，所有其他更快完成的模型都是“免费的”。例如，如果模型运行时间相等，不使用 Ray 串行评估这些模型将花费几乎三倍的时间。

# 结论

在本章中，你了解了 Ray 的一个基本功能——远程函数的调用及其在跨多个核心和机器创建 Python 并行异步执行中的使用。你还学习了等待远程函数完成执行的多种方法，以及如何使用`ray.wait`来防止代码中的死锁。

最后，你了解了远程函数组合以及如何将其用于基本的执行控制（迷你工作流）。你还学会了实现嵌套并行性，使你能够并行调用多个函数，而这些函数又依次调用更多的并行函数。在下一章中，你将学习如何使用参与者在 Ray 中管理状态。

^(1) Ray 不会“深入”类或结构体来解析 future，所以如果你有一个包含 future 的列表的列表或一个包含 future 的类，Ray 不会解析“内部”的 future。

^(2) 目前，如果传入的`ObjectRef`对象列表为空，Ray 会将其视为特殊情况，并立即返回，无论`num_returns`的值如何。

^(3) 如果你在交互式环境中工作，你可以通过`SIGINT`或 Jupyter 中的停止按钮来修复这个问题。

^(4) 然后你可以并行训练多个模型，并使用数据并行梯度计算来训练每个模型，从而实现嵌套并行性。




^(5) 作为练习，你可以从示例 2-7 的函数中移除`sleep`，然后你会看到在 Ray 上执行远程函数比常规函数调用慢好几倍。开销不是恒定的，而是取决于你的网络、调用参数的大小等。例如，如果你只有少量数据要传输，开销会比传输整个维基百科文本作为参数时要低。

# 第 4 章 远程 Actor

在上一章中，你了解了 Ray 远程函数，它们对于无状态函数的并行执行非常有用。但如果你需要在调用之间维护状态呢？这种情况的例子从简单的计数器到训练中的神经网络，再到模拟器环境都有。

在这些情况下维护状态的一个选项是将状态与结果一起返回，并将其传递给下一次调用。虽然从技术上讲这可行，但这并不是最佳解决方案，因为必须传递大量数据（尤其是随着状态大小开始增长时）。Ray 使用 actor（我们将在本章介绍）来管理状态。

## 注意

就像 Ray 的远程函数一样，所有 Ray actor 都是远程 actor，即使在同一台机器上运行。

简而言之，*actor*是一个具有地址（句柄）的计算机进程。这意味着 actor 也可以在其进程私有的内存中存储东西。在深入探讨实现和扩展 Ray actor 的细节之前，让我们先看看它们背后的概念。Actor 来自 actor 模型设计模式。理解 actor 模型是有效管理状态和并发的关键。

# 理解 Actor 模型

[actor 模型](https://oreil.ly/aTwGY)由 Carl Hewitt 于 1973 年引入，用于处理并发计算。这个概念模型的核心是 actor，一个具有自身状态的并发计算通用原语。

Actor 有一个简单的工作：

*   存储数据

*   接收来自其他 actor 的消息

*   向其他 actor 传递消息

*   创建额外的子 actor

Actor 存储的数据是 actor 私有的，外部不可见；只能由 actor 本身访问和修改。要改变 actor 的状态，需要向 actor 发送将修改状态的消息。（将其与面向对象编程中的方法调用进行比较。）

为了确保 actor 状态的一致性，actor 一次处理一个请求。对于给定的 actor，所有 actor 方法调用都是全局序列化的。为了提高吞吐量，人们通常创建一个 actor 池（假设他们可以分片或复制 actor 的状态）。

actor 模型非常适合许多分布式系统场景。以下是 actor 模型可能具有优势的一些典型用例：

*   你需要处理难以在调用之间同步的大型分布式状态。

*   你希望使用不需要外部组件大量交互的单线程对象。

在这两种情况下，你都将在 actor 内实现工作的独立部分。你可以将每个独立状态放在自己的 actor 中，然后任何状态更改都通过 actor 进行。大多数 actor 系统实现通过仅使用单线程 actor 来避免并发问题。

现在你了解了 actor 模型的一般原理，让我们更仔细地看看 Ray 的远程 actor。

# 创建基本的 Ray 远程 actor

Ray 将远程 actor 实现为有状态的工作进程。当你创建一个新的远程 actor 时，Ray 会创建一个新的工作进程，并在该工作进程上调度 actor 的方法。

actor 的一个常见例子是银行账户。让我们看看如何使用 Ray 远程 actor 实现一个账户。创建 Ray 远程 actor 就像用`@ray.remote`装饰器装饰一个 Python 类一样简单（示例 4-1）。

### 示例 4-1\. [实现一个 Ray 远程 actor](https://oreil.ly/Dpskz)

```
@ray.remote
class Account:
    def __init__(self, balance: float, minimal_balance: float):
        self.minimal = minimal_balance
        if balance < minimal_balance:
            raise Exception("Starting balance is less than minimal balance")
        self.balance = balance

    def balance(self) -> float:
        return self.balance

    def deposit(self, amount: float) -> float:
        if amount < 0:
            raise Exception("Cannot deposit negative amount")
        self.balance = self.balance + amount
        return self.balance

    def withdraw(self, amount: float) -> float:
        if amount < 0:
            raise Exception("Cannot withdraw negative amount")
        balance = self.balance - amount
        if balance < self.minimal:
            raise Exception("Withdrawal is not supported by current balance")
        self.balance = balance
        return balance
```

`Account` actor 类本身相当简单，有四个方法：

构造函数

根据起始余额和最低余额创建一个账户。它还确保当前余额大于最低余额，否则抛出异常。

`balance`

返回账户的当前余额。因为 actor 的状态是 actor 私有的，所以只能通过 actor 的方法访问它。

`deposit`

向账户存入金额并返回新余额。

`withdraw`

从账户中取出金额并返回新余额。它还确保剩余余额大于预定义的最低余额，否则抛出异常。

现在你已经定义了类，你需要使用`.remote`来创建这个 actor 的实例（示例 4-2）。

### 示例 4-2\. [创建你的 Ray 远程 actor 的实例](https://oreil.ly/Dpskz)

```
account_actor = Account.remote(balance = 100.,minimal_balance=20.)
```

这里，`account_actor`代表一个 actor 句柄。这些句柄在 actor 的生命周期中扮演着重要角色。当初始 actor 句柄在 Python 中超出作用域时，actor 进程会自动终止（注意在这种情况下，actor 的状态会丢失）。

## 提示

你可以从同一个类创建多个不同的 actor。每个 actor 都将拥有自己独立的状态。

与`ObjectRef`一样，你可以将 actor 句柄作为参数传递给另一个 actor 或 Ray 远程函数或 Python 代码。

请注意，示例 4-1 使用`@ray.remote`注解将普通 Python 类定义为 Ray 远程 actor。或者，你可以使用示例 4-3 将 Python 类转换为远程 actor，而不是使用注解。

### 示例 4-3\. [不使用装饰器创建 Ray 远程 actor 的实例](https://oreil.ly/Dpskz)

```
Account = ray.remote(Account)
account_actor = Account.remote(balance = 100.,minimal_balance=20.)
```

一旦你有了远程 actor，你就可以使用示例 4-4 来调用它。

### 示例 4-4\. [调用远程 actor](https://oreil.ly/Dpskz)

```
print(f"Current balance {ray.get(account_actor.balance.remote())}")
print(f"New balance {ray.get(account_actor.withdraw.remote(40.))}")
print(f"New balance {ray.get(account_actor.deposit.remote(30.))}")
```

## 提示

处理异常很重要，在示例中，异常可能发生在存款和取款方法的代码中。要处理异常，你应该用`try`/`except`子句来增强示例 4-4：

```
try:
  result = ray.get(account_actor.withdraw.remote(-40.))
except Exception as e:
  print(f"Oops! \{e} occurred.")
```

这确保了代码将拦截 actor 代码抛出的所有异常并实施所有必要的操作。




你也可以通过示例 4-5 来创建命名 actor。

### 示例 4-5\. [创建命名 actor](https://oreil.ly/Dpskz)

```
account_actor = Account.options(name='Account')\
    .remote(balance = 100.,minimal_balance=20.)
```

一旦 actor 有了名称，你就可以在代码的任何地方使用它来获取该 actor 的句柄：

```
ray.get_actor('Account')
```

如前所述，默认情况下 actor 的生命周期与其句柄的作用域相关联。

actor 的生命周期可以与其句柄的作用域解耦，允许 actor 在驱动进程退出后仍然存在。你可以通过将 `lifetime` 参数指定为 `detached` 来创建一个分离的 actor（示例 4-6）。

### 示例 4-6\. [创建分离的 actor](https://oreil.ly/Dpskz)

```
account_actor = Account.options(name='Account', lifetime='detached')\
    .remote(balance = 100.,minimal_balance=20.)
```

理论上，你可以不指定名称就创建一个分离的 actor，但由于 `ray.get_actor` 是按名称操作的，因此分离的 actor 最好有一个名称。你应该为你的分离 actor 命名，这样即使 actor 的句柄超出作用域，你仍然可以访问它们。分离的 actor 本身可以拥有任何其他任务和对象。

此外，你可以从 actor 内部手动删除 actor，使用 `ray.actor.exit_actor`，或者使用 actor 的句柄 `ray.kill(account_actor)`。如果你知道不再需要特定的 actor 并希望回收资源，这会很有用。

如上所示，创建一个基本的 Ray actor 并管理其生命周期相当容易，但如果运行该 actor 的 Ray 节点因某种原因宕机了怎么办？^(1) `@ray.remote` 注解允许你指定两个[参数](https://oreil.ly/VAHBm)来控制这种情况下的行为：

`max_restarts`

指定 actor 在意外死亡时应重启的最大次数。最小有效值为 `0`（默认值），表示 actor 不需要重启。值为 `-1` 表示 actor 应无限期重启。

`max_task_retries`

指定如果 actor 的任务因系统错误而失败时，应重试该任务的次数。如果设置为 `-1`，系统将重试失败的任务，直到任务成功或 actor 达到其 `max_restarts` 限制。如果设置为 `n > 0`，系统将重试失败的任务最多 *n* 次，之后任务将在调用 [`ray.get`](https://oreil.ly/li5RX) 时抛出 `RayActorError` 异常。

如下一章和 [Ray 容错文档](https://oreil.ly/S64hX)中进一步解释的那样，当 actor 重启时，Ray 将通过重新运行其构造函数来重新创建其状态。因此，如果在 actor 执行期间状态发生了更改，该状态将会丢失。为了保留这样的状态，actor 必须实现其自定义持久化。

在我们的示例中，由于我们没有使用 actor 持久化，因此 actor 的状态在失败时会丢失。这对于某些用例可能是可以接受的，但对于其他用例则不可接受——另请参阅 [Ray 设计模式文档](https://oreil.ly/tezP2)。在下一节中，你将学习如何以编程方式实现自定义 actor 持久化。

# 实现 Actor 的持久化

在此实现中，状态被整体保存，如果状态的大小相对较小且状态更改相对较少，这种方法效果很好。此外，为了使我们的示例简单，我们使用本地磁盘持久化。实际上，对于分布式 Ray 场景，你应该考虑使用网络文件系统 (NFS)、Amazon 简单存储服务 (S3) 或数据库，以便从 Ray 集群中的任何节点访问 actor 的数据。

示例 4-7 展示了一个持久化的 `Account` actor。^(2)

### 示例 4-7\. [定义持久化 actor，使用文件系统持久化](https://oreil.ly/qHSfR)

```
@ray.remote
class Account:
    def __init__(self, balance: float, minimal_balance: float, account_key: str,
        basedir: str = '.'):
        self.basedir = basedir
        self.key = account_key
        if not self.restorestate():
            if balance < minimal_balance:
                raise Exception("Starting balance is less than minimal balance")
            self.balance = balance
            self.minimal = minimal_balance
            self.storestate()

    def balance(self) -> float:
        return self.balance

    def deposit(self, amount: float) -> float:
        if amount < 0:
            raise Exception("Cannot deposit negative amount")
        self.balance = self.balance + amount
        self.storestate()
        return self.balance

    def withdraw(self, amount: float) -> float:
        if amount < 0:
            raise Exception("Cannot withdraw negative amount")
        balance = self.balance - amount
        if balance < self.minimal:
            raise Exception("Withdrawal is not supported by current balance")
        self.balance = balance
        self.storestate()
        return balance

    def restorestate(self) -> bool:
        if exists(self.basedir + '/' + self.key):
            with open(self.basedir + '/' + self.key, "rb") as f:
                bytes = f.read()
            state = ray.cloudpickle.loads(bytes)
            self.balance = state['balance']
            self.minimal = state['minimal']
            return True
        else:
            return False

    def storestate(self):
        bytes = ray.cloudpickle.dumps(
            {'balance' : self.balance, 'minimal' : self.minimal})
        with open(self.basedir + '/' + self.key, "wb") as f:
            f.write(bytes)
```

如果我们将此实现与示例 4-1 中的原始实现进行比较，我们会注意到几个重要的变化：

*   这里构造函数有两个额外的参数：`account_key` 和 `basedir`。账户密钥是账户的唯一标识符，也用作持久化文件的名称。`basedir` 参数指示用于存储持久化文件的基础目录。当构造函数被调用时，我们首先检查是否为此账户保存了持久化状态，如果有，我们将忽略传入的余额和最低余额，并从持久化状态中恢复它们。

*   类中添加了两个额外的方法：`store_state` 和 `restore_state`。`store_states` 是一个将 actor 状态存储到文件中的方法。状态信息表示为一个字典，键是状态元素的名称，值是状态元素的值。我们使用 Ray 的 cloud pickling 实现将此字典转换为字节字符串，然后将此字节字符串写入由账户密钥和基础目录定义的文件中。（第 5 章详细讨论了 cloud pickling。）`restore_states` 方法从由账户密钥和基础目录定义的文件中恢复状态。该方法从文件中读取二进制字符串，并使用 Ray 的 cloud pickling 实现将其转换为字典。然后它使用字典的内容来填充状态。

*   最后，`deposit` 和 `withdraw` 这两个改变状态的方法都使用 `store_state` 方法来更新持久化。

示例 4-7 中展示的实现工作正常，但我们的账户 actor 实现现在包含了太多持久化特定的代码，并且与文件持久化紧密耦合。一个更好的解决方案是将持久化特定的代码分离到一个单独的类中。

我们首先创建一个抽象类，定义任何持久化类都必须实现的方法（示例 4-8）。

### 示例 4-8\. [定义基础持久化类](https://oreil.ly/sI7Me)



```
class BasePersitence:
    def exists(self, key:str) -> bool:
        pass
    def save(self, key: str, data: dict):
        pass
    def restore(self, key:str) -> dict:
        pass
```

这个类定义了所有具体持久化实现必须实现的方法。有了这个基础，一个实现基础持久化的文件持久化类可以如示例 4-9 所示进行定义。

### 示例 4-9\. [定义一个文件持久化类](https://oreil.ly/sI7Me)

```
class FilePersistence(BasePersitence):
    def __init__(self, basedir: str = '.'):
        self.basedir = basedir

    def exists(self, key:str) -> bool:
        return exists(self.basedir + '/' + key)

    def save(self, key: str, data: dict):
        bytes = ray.cloudpickle.dumps(data)
        with open(self.basedir + '/' + key, "wb") as f:
            f.write(bytes)

    def restore(self, key:str) -> dict:
        if not self.exists(key):
            return None
        else:
            with open(self.basedir + '/' + key, "rb") as f:
                bytes = f.read()
            return ray.cloudpickle.loads(bytes)
```

这个实现将大部分持久化特定的代码从我们在示例 4-7 中的原始实现中分离了出来。现在可以简化和泛化账户实现；参见示例 4-10。

### 示例 4-10\. [使用可插拔持久化实现一个持久化 Actor](https://oreil.ly/sI7Me)

```
@ray.remote
class Account:
    def __init__(self, balance: float, minimal_balance: float, account_key: str,
                 persistence: BasePersitence):
        self.persistence = persistence
        self.key = account_key
        if not self.restorestate():
            if balance < minimal_balance:
                raise Exception("Starting balance is less than minimal balance")
            self.balance = balance
            self.minimal = minimal_balance
            self.storestate()

    def balance(self) -> float:
        return self.balance

    def deposit(self, amount: float) -> float:
        if amount < 0:
            raise Exception("Cannot deposit negative amount")
        self.balance = self.balance + amount
        self.storestate()
        return self.balance

    def withdraw(self, amount: float) -> float:
        if amount < 0:
            raise Exception("Cannot withdraw negative amount")
        balance = self.balance - amount
        if balance < self.minimal:
            raise Exception("Withdrawal is not supported by current balance")
        self.balance = balance
        self.storestate()
        return balance

    def restorestate(self) -> bool:
        state = self.persistence.restore(self.key)
        if state != None:
            self.balance = state['balance']
            self.minimal = state['minimal']
            return True
        else:
            return False

    def storestate(self):
        self.persistence.save(self.key,
                    {'balance' : self.balance, 'minimal' : self.minimal})
```

这里只展示了与我们原始持久化 Actor 实现（示例 4-7）相比的代码变更。注意，构造函数现在接收 `BasePersitence` 类，这允许在不更改 Actor 代码的情况下轻松更改持久化实现。此外，`restore_state` 和 `savestate` 方法被泛化，将所有持久化特定的代码移至持久化类中。

这个实现足够灵活，可以支持不同的持久化实现，但如果一个持久化实现需要与持久化源（例如，数据库连接）建立永久连接，同时维护太多连接可能会导致其无法扩展。在这种情况下，我们可以将持久化实现为一个[额外的 Actor](https://oreil.ly/gz7wp)。但这需要对该 Actor 进行扩展。让我们看看 Ray 提供的用于扩展 Actor 的选项。

# 扩展 Ray 远程 Actor

本章前面描述的原始 Actor 模型通常假设 Actor 是轻量级的（例如，只包含单个状态片段），并且不需要扩展或并行化。在 Ray 和类似系统（包括 Akka）中，Actor 通常用于更粗粒度的实现，并且可能需要扩展。^(3)

与 Ray 远程函数一样，你可以通过 Actor 池*水平*（跨进程/机器）扩展 Actor，或者*垂直*（提供更多资源）扩展 Actor。"资源 / 垂直扩展" 介绍了如何请求更多资源，但现在，让我们专注于水平扩展。

你可以通过 Ray 的 Actor 池（由 `ray.util` 模块提供）添加更多进程来进行水平扩展。这个类类似于多进程池，允许你在一组固定的 Actor 上调度任务。

Actor 池有效地使用一组固定的 Actor 作为单个实体，并管理池中哪个 Actor 接收下一个请求。请注意，池中的 Actor 仍然是独立的 Actor，它们的状态不会合并。因此，这种扩展选项仅在 Actor 的状态在构造函数中创建且在 Actor 执行期间不发生变化时有效。

让我们看看如何通过在示例 4-11 中添加一个 [Actor 池](https://oreil.ly/hSXsd)来使用 Actor 池提高我们账户类的可扩展性。

### 示例 4-11\. [使用 Actor 池实现持久化](https://oreil.ly/UsjXG)

```
pool = ActorPool([
    FilePersistence.remote(), FilePersistence.remote(), FilePersistence.remote()])

@ray.remote
class Account:
    def __init__(self, balance: float, minimal_balance: float,
            account_key: str, persistence: ActorPool):
        self.persistence = persistence
        self.key = account_key
        if not self.restorestate():
            if balance < minimal_balance:
                raise Exception("Starting balance is less than minimal balance")
            self.balance = balance
            self.minimal = minimal_balance
            self.storestate()

    def balance(self) -> float:
        return self.balance

    def deposit(self, amount: float) -> float:
        if amount < 0:
            raise Exception("Cannot deposit negative amount")
        self.balance = self.balance + amount
        self.storestate()
        return self.balance

    def withdraw(self, amount: float) -> float:
        if amount < 0:
            raise Exception("Cannot withdraw negative amount")
        balance = self.balance - amount
        if balance < self.minimal:
            raise Exception("Withdrawal is not supported by current balance")
        self.balance = balance
        self.storestate()
        return balance

    def restorestate(self) -> bool:
        while(self.persistence.has_next()):
            self.persistence.get_next()
        self.persistence.submit(lambda a, v: a.restore.remote(v), self.key)
        state = self.persistence.get_next()
        if state != None:
            print(f'Restoring state {state}')
            self.balance = state['balance']
            self.minimal = state['minimal']
            return True
        else:
            return False

    def storestate(self):
        self.persistence.submit(
            lambda a, v: a.save.remote(v),
            (self.key,
             {'balance' : self.balance, 'minimal' : self.minimal}))

account_actor = Account.options(name='Account').remote(
    balance=100.,minimal_balance=20.,
    account_key='1234567', persistence=pool)
```

这里只展示了与我们原始实现相比的代码变更。代码首先创建一个包含三个相同文件持久化 Actor 的池，然后将这个池传递给一个账户实现。



基于池的执行语法是一个 lambda 函数，它接受两个参数：一个 actor 引用和一个要提交给函数的值。这里的限制是值必须是单个对象。对于需要多个参数的函数，一种解决方案是使用可以包含任意数量组件的元组。函数本身被定义为所需 actor 方法上的远程函数。

池上的执行是异步的（它在内部将请求路由到某个远程 actor）。这允许更快地执行 `store_state` 方法，该方法不需要数据存储的结果。这里的实现不会等待结果的状态存储完成；它只是启动执行。另一方面，`restore_state` 方法需要池调用的结果才能继续。池的实现在内部管理等待执行结果就绪的过程，并通过 `get_next` 函数暴露此功能（请注意，这是一个阻塞调用）。池的实现管理一个执行结果队列（与请求顺序相同）。因此，每当我们需要从池中获取结果时，必须首先清空池结果队列，以确保获得正确的结果。

除了 actor 池提供的基于多进程的扩展外，Ray 还支持通过并发来扩展 actor 的执行。Ray 在 actor 内提供两种类型的并发：线程执行和异步执行。

在 actor 内部使用并发时，请记住 Python 的[全局解释器锁 (GIL)](https://oreil.ly/l7Ytt) 一次只允许一个 Python 代码线程运行。纯 Python 不会提供真正的并行性。另一方面，如果你调用 NumPy、Cython、TensorFlow 或 PyTorch 代码，这些库在调用 C/C++ 函数时会释放 GIL。通过重叠等待 I/O 或在原生库中工作的时间，线程执行和异步 actor 执行都可以实现一定程度的并行性。

[asyncio 库](https://oreil.ly/PXo8G)可以被视为协作式多任务处理：你的代码或库需要明确发出信号表明它正在等待结果，Python 可以通过显式切换执行上下文来继续执行另一个任务。asyncio 通过让单个进程运行事件循环并在任务 yield/await 时更改其正在执行的任务来工作。asyncio 通常比多线程执行开销更低，并且可能更容易理解。Ray actor（但不是远程函数）与 asyncio 集成，允许你编写异步 actor 方法。

当你的代码花费大量时间阻塞但不通过调用 `await` 来让出控制权时，你应该使用线程执行。线程由操作系统管理，由操作系统决定何时运行哪个线程。使用线程执行可能涉及更少的代码更改，因为你不需要显式指示代码在哪里让出。这也可能使线程执行更难以理解。

在使用线程和 asyncio 访问或修改对象时，你需要小心并有选择地使用锁。在这两种方法中，你的对象共享相同的内存。通过使用锁，你可以确保只有一个线程或任务可以访问特定的内存。锁有一些开销（随着更多进程或线程等待锁而增加）。因此，actor 的并发性主要适用于状态在构造函数中填充且永不改变的用例。

要创建一个使用 asyncio 的 actor，你需要定义至少一个 async 方法。在这种情况下，Ray 将创建一个 asyncio 事件循环来执行 actor 的方法。从调用者的角度来看，向这些 actor 提交任务与向常规 actor 提交任务相同。唯一的区别是，当任务在 actor 上运行时，它被发布到在后台线程或线程池中运行的 asyncio 事件循环，而不是直接在主线程上运行。（请注意，在异步 actor 方法中不允许使用阻塞的 `ray.get` 或 `ray.wait` 调用，因为它们会阻塞事件循环的执行。）

示例 4-12 展示了一个简单异步 actor 的示例。

### 示例 4-12\. [创建一个简单的异步 actor](https://oreil.ly/q3WFs)

```python
@ray.remote
class AsyncActor:
    async def computation(self, num):
        print(f'Actor waiting for {num} sec')
        for x in range(num):
            await asyncio.sleep(1)
            print(f'Actor slept for {x+1} sec')
        return num
```

因为方法 `computation` 被定义为 `async`，Ray 将创建一个异步 actor。请注意，与需要 `await` 来调用的普通 `async` 方法不同，使用 Ray 异步 actor 不需要任何特殊的调用语义。此外，Ray 允许你在创建 actor 时指定异步 actor 执行的最大并发数：

```python
actor = AsyncActor.options(max_concurrency=5).remote()
```

要创建一个线程 actor，你需要在创建 actor 时指定 `max_concurrency`（示例 4-13）。

### 示例 4-13\. [创建一个简单的线程 actor](https://oreil.ly/EjTM4)

```python
@ray.remote
class ThreadedActor:
  def computation(self, num):
    print(f'Actor waiting for \{num} sec')
    for x in range(num):
      sleep(1)
      print(f'Actor slept for \{x+1} sec')
    return num

actor = ThreadedActor.options(max_concurrency=3).remote()
```

## 提示

因为异步和线程 actor 都使用 `max_concurrency`，所以创建的 actor 类型可能有点令人困惑。需要记住的是，如果使用了 `max_concurrency`，actor 可以是异步的或线程的。如果 actor 的至少一个方法是异步的，则该 actor 是异步的；否则，它是线程的。

那么，我们的实现应该使用哪种扩展方法？雷茂的[“Python 中的多进程 vs. 线程 vs. AsyncIO”](https://oreil.ly/UF26H)很好地总结了各种方法的特性（表 4-1）。

表 4-1\. 比较 actor 的扩展方法

| 扩展方法 | 特性 | 使用标准 |
| --- | --- | --- |
| Actor 池 | 多进程，高 CPU 利用率 | CPU 密集型 |
| 异步 actor | 单进程，单线程，协作式多任务，任务协作决定切换 | 慢 I/O 密集型 |
| 线程 actor | 单进程，多线程，抢占式多任务，操作系统决定任务切换 | 快 I/O 密集型和你无法控制的非异步库 |

# Ray 远程 Actor 最佳实践

因为 Ray 远程 actor 实际上是远程函数，所以前一章描述的所有 Ray 远程最佳实践都适用。此外，Ray 还有一些特定于 actor 的最佳实践。

如前所述，Ray 提供了对 actor 容错的支持。具体来说，对于 actor，你可以指定 `max_restarts` 来自动启用 Ray actor 的重启。当你的 actor 或托管该 actor 的节点崩溃时，actor 将自动重建。但是，这不提供恢复 actor 中应用程序级状态的方法。请考虑本章描述的 actor 持久化方法，以确保执行级状态的恢复。

如果你的应用程序有必须更改的全局变量，请不要在远程函数中更改它们。相反，使用 actor 来封装它们，并通过 actor 的方法访问它们。这是因为远程函数在不同的进程中运行，并且不共享相同的地址空间。因此，这些更改不会在 Ray 驱动程序和远程函数之间反映出来。



一个常见的应用场景是针对不同数据集多次执行相同的远程函数。直接使用远程函数可能会因为为函数创建新进程而导致延迟。这种方法还可能因大量进程而使 Ray 集群不堪重负。一个更可控的选项是使用 Actor 池。在这种情况下，池提供了一组可控的、随时可用（无进程创建延迟）的工作者用于执行。由于池维护着其请求队列，此选项的编程模型与启动独立远程函数相同，但提供了更可控的执行环境。

# 结论

在本章中，你学习了如何使用 Ray 远程 Actor 在 Ray 中实现有状态执行。你了解了 Actor 模型以及如何实现 Ray 远程 Actor。请注意，Ray 内部严重依赖使用 Actor——例如，用于[多节点同步](https://oreil.ly/vYdTi)、流处理（参见第 6 章）和微服务实现（参见第 7 章）。它也广泛用于机器学习实现；例如，参见使用 Actor 实现[参数服务器](https://oreil.ly/q33OW)。

你还学习了如何通过实现 Actor 的持久性来提高其可靠性，并看到了一个简单的持久性实现示例。

最后，你了解了 Ray 提供的用于扩展 Actor 的选项、其实现方式以及权衡取舍。

在下一章中，我们将讨论更多 Ray 的设计细节。

^(1) Python 异常不被视为系统错误，不会触发重启。相反，异常将作为调用结果保存，Actor 将继续正常运行。

^(2) 在此实现中，我们使用的是文件系统持久性，但你可以对其他类型的持久性（如 S3 或数据库）使用相同的方法。

^(3) *粗粒度* Actor 是一个可能包含多个状态片段的单一 Actor。相比之下，在细粒度方法中，每个状态片段将表示为一个单独的 Actor。这类似于[粗粒度锁](https://oreil.ly/WwBrd)的概念。

# 第 5 章. Ray 设计细节

既然你已经创建并使用了远程函数和 Actor，现在是时候了解幕后发生的事情了。在本章中，你将学习重要的分布式系统概念，如容错、Ray 的资源管理以及加速远程函数和 Actor 的方法。其中许多细节在以分布式方式使用 Ray 时最为重要，但即使是本地用户也能受益。扎实掌握 Ray 的工作原理将帮助你决定如何以及何时使用它。

# 容错

*容错*是指系统如何处理从用户代码到框架本身或其运行机器的故障。Ray 为每个系统量身定制了不同的容错机制。与许多系统一样，Ray 无法从头节点故障中恢复。^(1)

## 警告

Ray 中存在一些不可恢复的错误，你目前无法通过配置来避免。如果头节点、GCS 或你的应用程序与头节点之间的连接失败，你的应用程序将失败，并且无法由 Ray 恢复。如果你需要针对这些情况的容错能力，你将不得不自己实现高可用性，可能使用 ZooKeeper 或类似的底层工具。

总体而言，Ray 的[架构](https://oreil.ly/eHV9H)（参见图 5-1）由应用层和系统层组成，两者都可以处理故障。

![spwr 0501](img/spwr_0501.png)

## 图 5-1. Ray 整体架构

*系统层*由三个主要组件组成：GCS、分布式调度器和分布式对象存储。除 GCS 外，所有组件都可水平扩展且具有容错性。

Ray 架构的核心是 GCS，它维护着整个系统的控制状态。在内部，GCS 是一个具有发布/订阅功能的键值存储。^(2) 目前，GCS 是一个单点故障，运行在头节点上。

使用集中维护 Ray 状态的 GCS，通过使系统层的其余组件无状态，显著简化了整体架构。这种设计对于容错至关重要（即，在故障时，组件只需重启并从 GCS 读取谱系），并且使得独立扩展分布式对象存储和调度器变得容易，因为所有组件都通过 GCS 共享所需的状态。

由于远程函数不包含任何持久状态，从其故障中恢复相对简单。Ray 会重试直到成功或达到最大重试次数。如前一章所述，你可以通过 `@ray.remote` 注解中的 `max_retries` 参数控制重试次数。要尝试并更好地理解 Ray 的容错性，请编写一个在一定百分比时间内失败的不稳定远程函数，如示例 5-1 所示。

### 示例 5-1. [自动重试远程函数](https://oreil.ly/ytqOu)

```
@ray.remote
def flaky_remote_fun(x):
    import random
    import sys
    if random.randint(0, 2) == 1:
        sys.exit(0)
    return x

r = flaky_remote_fun.remote(1)
```

如果你的不稳定函数失败，你将在 stderr 看到 `WARNING worker.py:1215 -- A worker died or was killed while executing a task by an unexpected system error.` 输出。当你执行 `ray.get` 时，你仍然会得到正确的值，这证明了 Ray 的容错性。

## 提示

或者，要查看容错的实际效果，如果你正在运行分布式 Ray 集群，你可以通过返回主机名找到运行远程函数的节点，然后在运行请求时关闭该节点。

远程 Actor 是容错的一个复杂情况，因为它们内部包含状态。这就是为什么在第 4 章中你探索了持久化和恢复该状态的选项。Actor 可能在任何阶段发生故障：设置、消息处理或消息之间。

与远程函数不同，如果 Actor 在处理消息时失败，Ray 不会自动重试它。即使你设置了 `max_restarts` 也是如此。Ray 将重启你的 Actor 以处理下一条消息。发生错误时，你将收到一个 `RayActorError` 异常。

## 提示

Ray Actor 是延迟初始化的，因此在初始化阶段的失败与在第一条消息上失败相同。

当 Actor 在消息之间失败时，Ray 会在下次被调用时自动尝试恢复该 Actor，最多重试 `max_retries` 次。如果你的状态恢复代码编写得当，消息之间的故障通常是不可见的，除了处理时间稍慢。如果你没有状态恢复，每次重启都会将 Actor 重置为初始值。

如果你的应用程序失败，其使用的几乎所有资源最终都会被垃圾回收。一个例外是分离资源，例如分离的 Actor 或分离的放置组。只要集群没有失败，Ray 将按照配置在当前程序生命周期之外重启这些资源。这可能会阻止你的集群缩减规模，因为 Ray 不会释放资源。

Ray 不会在对象首次存储后自动尝试重新创建丢失的对象。你可以配置 Ray 在访问时尝试重新创建丢失的对象。在下一节中，你将了解更多关于 Ray 对象以及如何配置该弹性的信息。

# Ray 对象



*Ray 对象*可以包含任何可序列化的内容（将在下一节介绍），包括对其他 Ray 对象的引用，这些引用被称为 `ObjectRef`。`ObjectRef` 本质上是一个唯一 ID，用于引用远程对象，其概念类似于 futures。Ray 对象会自动为任务结果、以及 Actor 和远程函数的大型参数创建。你也可以通过调用 `ray.put` 手动创建对象，该函数会返回一个立即可用的 `ObjectRef`——例如，`o = ray.put(1)`。

## 提示

通常，小型对象最初存储在其所有者的进程内存储中，而 Ray 会将大型对象存储在生成它们的 worker 上。这使得 Ray 能够平衡每个对象的内存占用和解析时间。

对象的所有者是通过提交创建任务或调用 `ray.put` 创建初始 `ObjectRef` 的 worker。所有者通过引用计数来管理对象的生命周期。

## 提示

引用计数使得在定义对象时，当你使用完毕后将其设置为 `None` 或确保其超出作用域变得尤为重要。Ray 的引用计数容易受到循环引用的影响，即对象相互引用。通过运行 `ray memory --group-by STACK_TRACE` 打印集群中存储的对象，是查找 Ray 无法进行垃圾回收的对象的好方法。

Ray 对象是不可变的；它们不能被修改。需要注意的是，如果你修改了从 Ray 读取（例如，使用 `ray.get`）或存储在 Ray 中（例如，使用 `ray.put`）的对象，该更改不会反映在对象存储中。参见 示例 5-2。

### 示例 5-2\. [不可变的 Ray 对象](https://oreil.ly/ytqOu)

```
remote_array = ray.put([1])
v = ray.get(remote_array)
v.append(2)
print(v)
print(ray.get(remote_array))
```

运行此代码时，你可以看到虽然你可以修改一个值，但该更改不会传播到对象存储中。

如果一个参数或返回值很大且使用多次，或者中等大小且频繁使用，将其显式存储为对象可能是值得的。然后你可以使用 `ObjectRef` 代替常规参数，Ray 会自动将 `ObjectRef` 转换为 Python 类型，如 示例 5-3 所示。

### 示例 5-3\. [使用 `ray.put`](https://oreil.ly/ytqOu)

```
import numpy as np
@ray.remote
def sup(x):
    import random
    import sys
    return len(x)

p = ray.put(np.array(range(0, 1000)))
ray.get([sup.remote(p), sup.remote(p), sup.remote(p)])
```

当另一个节点需要一个对象时，它会询问所有者谁拥有该对象的任何副本，然后获取并创建该对象的本地副本。因此，同一个对象的多个副本可以存在于不同节点的对象存储中。Ray 不会主动复制对象，因此 Ray 也可能只有一个对象的副本。

默认情况下，当你尝试获取一个丢失的对象时，Ray 会引发 `ObjectLostError`。你可以通过向 `ray.init` 提供 `enable_object_reconstruction=True` 或向 `ray start` 添加 `--enable-object-reconstruction` 来启用重新计算。这种重新计算（使用 GCS 中的信息）仅在需要对象时发生（重建在解析时是延迟的）。

我们可能以两种方式丢失对象。由于所有者负责引用计数，如果所有者丢失，无论是否存在其他副本，对象都会丢失。如果对象没有剩余副本（例如，存储它的所有节点都宕机），Ray 也会丢失该对象。（这种情况是不同的，因为对象可能只存储在与所有者不同的节点上。）

## 提示

Ray 在重建过程中将遵循之前讨论的 `max_retries` 限制。

Ray 的对象存储使用引用计数垃圾回收来清理你的程序不再需要的对象。^(3) 对象存储跟踪直接和间接引用。^(4)

即使有垃圾回收，对象存储也可能被对象填满。当对象存储满时，Ray 首先执行垃圾回收，移除没有引用的对象。如果内存压力仍然存在，对象存储将尝试溢出到磁盘。*溢出到磁盘* 将对象从内存复制到磁盘，由于它发生在内存使用溢出时，因此被称为 `spilling`。

## 注意

早期版本的 Ray 具有通过设置 `object_store_memory` 限制按 Actor 驱逐对象的能力。

你可能想要微调对象存储设置。根据你的用例，你可能需要更多或更少的对象存储内存。你通过 `_system_config` 设置配置对象存储。两个重要的配置选项包括溢出到磁盘的最小聚合大小 `min_spilling_size`，以及分配给对象存储的总内存 `object_store_memory_mb`。你可以在调用 `ray.init` 时设置这些，如 示例 5-4 所示。

如果你有快速和慢速磁盘的混合——例如，固态硬盘（SSD）、硬盘驱动器（HDD）和网络——你应该考虑使用更快的存储来存放溢出的对象。与其他存储配置不同，你使用嵌套 JavaScript 对象表示法（JSON）块来配置溢出对象存储位置。与其他对象存储设置一样，`object_spilling_config` 存储在 `_system_config` 下。这有点违反直觉，但如果你的机器在 */tmp/fast* 有快速临时存储，你可以如 示例 5-4 所示配置 Ray 使用它。

### 示例 5-4\. [Ray 对象存储配置](https://oreil.ly/ytqOu)

```
ray.init(num_cpus=20,
         _system_config={
            "min_spilling_size": 1024 * 1024,  # 至少溢出 1 MB
            "object_store_memory_mb": 500,
            "object_spilling_config": json.dumps(
                {"type": "filesystem", "params": {"directory_path": "/tmp/fast"}},
                )
             })
```

像 Ray 这样的框架使用序列化在 worker 之间传递数据和函数。在 Ray 可以将对象传输到对象存储之前，它必须序列化该对象。

# 序列化/Pickling

Ray 及其类似系统依赖于序列化，以便能够在进程之间存储和移动数据（和函数）。（这些进程可以在相同或不同的节点上。）并非所有对象都是可序列化的，因此无法在 worker 之间移动。除了对象存储和 IPC，容错也依赖于序列化，因此适用相同的限制。

序列化有很多种，从多语言仅数据工具（如 JSON 和 Arrow）到 Python 内部的 pickle。使用 pickle 进行序列化称为 *pickling*。Pickling 可以处理比 JSON 更广泛的类型，但只能在 Python 进程之间使用。Pickling 并非适用于所有对象——在大多数情况下，没有好的序列化方法（如网络连接），而在其他情况下，这是因为没有人有时间实现一个。

除了在进程之间通信，Ray 还有一个共享的内存对象存储。这个对象存储允许同一台计算机上的多个进程共享对象。

Ray 根据用例使用几种序列化技术。除了一些例外，Ray 的 Python 库通常使用 cloudpickle 的一个分支，这是一个改进的 pickle。对于数据集，Ray 尝试使用 Arrow，当 Arrow 不工作时会回退到 cloudpickle。Ray 的 Java 库使用各种序列化器，包括 Fast Serialization 和 MessagePack。在内部，Ray 在 worker 之间使用 Google Protocol Buffers。作为 Ray Python 开发者，深入理解 cloudpickle 和 Arrow 序列化工具将使你受益最多。

## cloudpickle



`cloudpickle`工具用于序列化 Ray 中的函数、actor 以及大部分数据。大多数非分布式 Python 代码并不依赖于函数序列化。然而，集群计算通常确实需要序列化函数。`cloudpickle`项目专为集群设计，能够序列化和反序列化比 Python 内置`pickle`更多的函数。

## 提示

如果你不确定某些数据为何无法序列化，可以尝试查看堆栈跟踪信息，或使用 Ray 函数`ray.util.inspect_serializability`。

在序列化类时，`cloudpickle`仍然使用与`pickle`相同的扩展机制（`__getnewargs__`、`__getstate__`、`__setstate__`等）。如果你的类包含不可序列化的组件（例如数据库连接），可以编写自定义序列化器。虽然这无法让你直接序列化数据库连接等对象，但你可以序列化创建类似对象所需的信息。示例 5-5 采用了这种方法，序列化了一个包含线程池的类。

### 示例 5-5. [自定义序列化器](https://oreil.ly/ytqOu)

```python
import ray.cloudpickle as pickle
from multiprocessing import Pool
pickle

class BadClass:
    def __init__(self, threadCount, friends):
        self.friends = friends
        self.p = Pool(threadCount) # not serializable

i = BadClass(5, ["boo", "boris"])
# This will fail with a "NotImplementedError: pool objects cannot be passed between 
# processes or pickled"
# pickle.dumps(i)

class LessBadClass:
    def __init__(self, threadCount, friends):
        self.friends = friends
        self.p = Pool(threadCount)
    def __getstate__(self):
        state_dict = self.__dict__.copy()
        # We can't move the threads but we can move the info to make a pool 
        # of the same size
        state_dict["p"] = len(self.p._pool)
        return state_dict
    def __setsate__(self):
        self.__dict__.update(state)
        self.p = Pool(self.p)
k = LessBadClass(5, ["boo", "boris"])
pickle.loads(pickle.dumps(k))
```

或者，Ray 允许你为类注册序列化器。这种方法允许你更改非自身类的序列化方式，如示例 5-6 所示。

### 示例 5-6. [自定义序列化器，外部类](https://oreil.ly/ytqOu)

```python
def custom_serializer(bad):
    return {"threads": len(bad.p._pool), "friends": bad.friends}

def custom_deserializer(params):
    return BadClass(params["threads"], params["friends"])

# Register serializer and deserializer the BadClass:
ray.util.register_serializer(
  BadClass, serializer=custom_serializer, deserializer=custom_deserializer)
ray.get(ray.put(i))
```

否则，你需要对类进行子类化和扩展，这在使用外部库时可能会使你的代码难以阅读。

## 注意

`cloudpickle`要求加载和读取的 Python 版本必须完全相同。这一要求延续下来，意味着 Ray 的所有 worker 必须使用相同的 Python 版本。

## Apache Arrow

如前所述，Ray 在可能的情况下使用 Apache Arrow 来序列化数据集。Ray DataFrame 可能包含 Arrow 不支持的类型。在底层，Ray 在将数据加载到数据集中时会执行模式推断或转换。如果 Arrow 无法表示某种类型，Ray 会通过`cloudpickle`使用列表来序列化数据集。

Arrow 可与多种数据处理和机器学习工具配合使用，包括`pandas`、PySpark、TensorFlow 和 Dask。Arrow 是一种列式格式，具有强类型模式。它通常比 pickle 更节省空间，并且不仅可以在不同版本的 Python 之间使用，还可以在不同编程语言之间使用——例如 Rust、C、Java、Python 和计算统一设备架构（CUDA）。

## 注意

并非所有使用 Arrow 的工具都支持相同的数据类型。例如，Arrow 支持嵌套列，而`pandas`则不支持。

## 资源 / 垂直扩展

默认情况下，Ray 假设所有函数和 actor 具有相同的资源需求（例如，一个 CPU）。对于具有不同资源需求的 actor 或函数，你可以指定所需的资源。调度器将尝试找到具有这些可用资源的节点，如果没有，接下来介绍的自动扩缩器将尝试分配满足这些需求的节点。

`ray.remote`装饰器接受`num_cpus`、`num_gpus`和`memory`作为参数，以指示 actor 或远程函数将消耗的资源量。默认值为一个 CPU 和零个 GPU。

## 提示

当未指定 CPU 需求时，远程函数和 actor 的资源分配行为是不同的。对于远程函数，分配和运行都需要一个 CPU。而对于 actor，如果未指定 CPU 资源，Ray 在调度时使用一个 CPU，在运行时使用零个 CPU。这意味着 actor 无法被调度到零 CPU 节点上，但可以在任何非零 CPU 节点上运行无限数量。另一方面，如果明确指定了资源，则调度和运行都需要这些资源。我们建议始终明确指定 CPU 资源需求，而不是依赖默认值。

要覆盖默认资源值，请在`@ray.remote`注解中指定所需资源。例如，使用注解`@ray.remote(num_cpus=4, num_gpus=2)`将为函数执行请求四个 CPU 和两个 GPU。

## 提示

Ray 中的大多数资源请求是*软性*的，这意味着 Ray 不会强制执行或保证限制，但会尽力尝试满足它们。

如果你知道任务或 actor 所需的内存量，可以在其`ray.remote`注解的资源需求中指定它，以启用内存感知调度。^(5) 例如，`@ray.remote(memory=500 * 1024 * 1024)`将为此任务请求 500 MiB 的内存。

Ray 还可以使用与内存和 CPU 资源相同的机制来跟踪和分配自定义资源。当 worker 进程启动时，它需要知道所有存在的资源。对于手动启动的 worker，你可以使用`--resources`参数指定自定义资源。例如，在混合架构集群中，你可能希望在 x86 节点上添加`--resources=\{"x86": "1"}`，在 ARM 节点上添加`--resources\{"arm64":"1"}`。有关如何使用你的部署机制配置资源，请参见附录 B。

## 提示

这些资源不必局限于硬件。如果你由于许可原因只有某些节点上可用某些库或数据集，可以使用相同的技术。

到目前为止，我们主要关注水平扩展，但你也可以使用 Ray 为每个进程获取更多资源。通过使用具有更多资源的机器进行扩展称为*垂直扩展*。你可以为你的任务和 actor 向 Ray 请求不同数量的内存、CPU 核心甚至 GPU。默认的 Ray 配置仅支持相同大小的机器，但如附录 B 所述，你可以创建多种节点类型。如果你创建不同大小的节点或容器类型，这些可以用于垂直扩展。

## 自动扩缩器

Ray 的重要组件之一是*自动扩缩器*，它负责管理 worker。更具体地说，自动扩缩器负责以下三个功能：

- 启动新 worker（基于需求）
  - 包括上传用户定义的文件或目录，并在启动的 worker 上运行初始化/设置/启动命令
- 终止 worker 节点
  - 发生在节点空闲、节点启动/初始化失败或节点配置更改时
- 重启 worker
  - 发生在运行 worker 的 Raylet 崩溃或 worker 的设置/启动/文件挂载更改时

自动扩缩器响应以下事件创建新节点：



# 使用 `min-nodes` 配置创建集群

在这种情况下，自动扩缩器会创建所需数量的节点。

## 资源需求

对于有资源需求的远程函数，自动扩缩器会检查集群是否能满足额外的资源需求，如果不能，则会创建一个或多个新的工作节点。

## 放置组

与资源需求类似，对于新的放置组，自动扩缩器会检查集群是否有足够的资源，如果没有，则会创建新的工作节点。

[SDK 的 `request_resources` 函数调用](https://oreil.ly/S9wHA)类似于集群创建请求，但这些资源在集群的整个生命周期内都不会被释放。

Ray 的自动扩缩器支持不同的节点/计算机类型，这些类型可以映射到不同的物理实例类型（例如，不同的 AWS 节点类型）或加速器（例如，GPU）。

有关自动扩缩器的更多信息，请参阅 Ameer Haj-Ali 的视频 [“A Glimpse into the Ray Autoscaler”](https://oreil.ly/CB5Gl)。有关为不同平台创建工作节点的更多信息，请参阅 Ray 的 [云虚拟机文档](https://oreil.ly/u7h4m)。

# 放置组：组织你的任务和 Actor

Ray 应用程序使用*放置组*来组织任务以及预分配资源。组织任务对于重用资源和提高数据局部性有时很重要。

> **提示**
> Ray 使用基于节点的数据存储，因此在同一节点上运行多个具有大量数据交换的函数可以实现数据局部性，从而通常能提高整体执行性能。

*数据局部性*可以减少需要传输的数据量，其基于这样一个理念：序列化一个函数通常比序列化你的数据更快。^(6) 另一方面，数据局部性也可用于通过确保工作分布在多台计算机上来最小化硬件故障的影响。预分配资源可以通过允许自动扩缩器在需要之前请求多台机器来加速你的工作。

当你启动一个远程函数或 Actor 时，Ray 可能需要启动一个额外的节点来满足资源需求，这会延迟函数/Actor 的创建。如果你尝试连续创建几个大型函数/Actor，Ray 会按顺序创建工作节点，这会进一步减慢你的作业速度。你可以使用 Ray 的放置组来强制并行分配，这通常可以减少资源的等待时间。

> **提示**
> Ray 以原子方式创建放置组，因此如果你的任务在运行前需要最少数量的资源，你也可以使用放置组来实现这一效果。但请注意，放置组可能会经历部分重启。

你可以将放置组用于以下几个目的：

*   预分配资源

*   [Gang 调度](https://oreil.ly/d6wxR)，以确保所有任务和 Actor 都将被调度并同时启动

*   在集群内组织你的任务和 Actor，以支持以下任一策略：

    最大化数据局部性
    确保所有任务和 Actor 都放置在靠近数据的地方，以避免对象传输开销

    负载均衡
    通过尽可能将你的 Actor 或任务放置在不同的物理机器上，来提高应用程序的可用性

放置组由每个工作节点的所需资源以及放置策略组成。

由于一个放置组可以跨越多个工作节点，你必须为每个工作节点指定所需的资源（或资源束）。每个工作节点的一组资源被称为一个*资源束*，并且必须能够放入单台机器中。否则，自动扩缩器将无法创建节点类型，放置组将永远不会被调度。

放置组是资源束的集合，其中资源束是资源（CPU、GPU 等）的集合。你使用相同的参数定义资源束。每个资源束必须能放入单台机器。

你通过设置放置策略来控制 Ray 调度资源组的方式。你的放置策略可以尝试减少节点数量（提高局部性）或者更分散地分配工作（提高可靠性和负载均衡）。你有几种核心策略的变体可供选择：

`STRICT_PACK`

所有资源束必须放置在集群中的单个节点上。

`PACK`

所有提供的资源束都尽最大努力打包到单个节点上。如果严格打包不可行，资源束可以放置到其他节点上。这是默认的放置组策略。

`STRICT_SPREAD`

每个资源束必须调度到单独的节点上。

`SPREAD`

每个资源束将尽最大努力分散到单独的节点上。如果严格分散不可行，一些资源束可以共置在节点上。

> **提示**
> 多个远程函数或 Actor 可以在同一个资源束中。任何使用相同资源束的函数或 Actor 将始终位于同一节点上。

放置组的生命周期包含以下阶段：

## 创建

放置组创建请求被发送到 GCS，GCS 计算如何分配资源束，并向所有节点发送资源预留请求。Ray 保证放置组是*原子性*放置的。

## 分配

放置组处于待创建状态。如果现有的 Ray 节点可以满足给定策略的资源需求，则放置组被分配并返回成功。否则，结果取决于 Ray 是否能够添加节点。如果自动扩缩器不存在或达到节点限制，放置组分配失败并返回错误。否则，自动扩缩器会扩展集群以确保待处理的组可以被分配。

## 节点故障

当包含放置组某些资源束的工作节点死亡时，所有资源束将由 GCS 重新调度到不同的节点上。^(7) 放置组创建的*原子性*仅适用于初始放置创建。一旦放置组创建完成，它可能会因为节点故障而变得不完整。

## 清理

当创建放置组的作业完成时，Ray 会自动移除放置组。如果你想让放置组独立于创建它的作业而保持存活，你应该在创建放置组时指定 `lifetime="detached"`。你也可以随时通过调用 `remove_placement_group` 来显式释放一个放置组。

要创建一个放置组，你需要一些额外的导入，如 示例 5-7 所示。如果你在本地模式下使用 Ray，由于只有一个节点，观察放置组的效果会更困难。你仍然可以将仅限 CPU 的资源束一起创建为一个放置组。创建放置组后，你可以使用 `options` 在特定的资源束中运行函数或 Actor，如 示例 5-8 所示。

### 示例 5-7\. [放置组导入](https://oreil.ly/ytqOu)

```python
from ray.util.placement_group import (
    placement_group,
    placement_group_table,
    remove_placement_group
)
```

### 示例 5-8\. [仅限 CPU 的放置组](https://oreil.ly/ytqOu)

```python
# 创建一个放置组。
cpu_bundle = {"CPU": 3}
mini_cpu_bundle = {"CPU": 1}
pg = placement_group([cpu_bundle, mini_cpu_bundle])
ray.get(pg.ready())
print(placement_group_table(pg))
print(ray.available_resources())
# 在 cpu_bundle 中运行 remote_fun
handle = remote_fun.options(placement_group=pg, 
placement_group_bundle_index=0).remote(1)
```

如果你在集群上运行 Ray，你可以创建更复杂的资源组。如果你的集群中有一些 GPU 节点，你可以创建更复杂的放置组。当我们在测试集群上运行 示例 5-9 时，自动扩缩器会分配一个带有 GPU 的节点。完成放置组的使用后，你可以使用 `remove_placement_group(pg)` 来删除它。



### 示例 5-9\. [混合 CPU 和 GPU 放置组](https://oreil.ly/Wxxdo)

```
# 创建一个放置组。
cpu_bundle = {"CPU": 1}
gpu_bundle = {"GPU": 1}
pg = placement_group([cpu_bundle, gpu_bundle])
ray.get(pg.ready())
print(placement_group_table(pg))
print(ray.available_resources())
```

你可以为放置组指定名称。这可以通过在创建放置组时指定参数 `name="desired_name"` 来实现。这样，你就可以通过名称从 Ray 集群中的任何作业中检索和使用该放置组，而无需传递放置组句柄。

# 命名空间

*命名空间* 是作业和 Actor 的逻辑分组，提供有限的隔离。默认情况下，每个 Ray 程序都在其自己的匿名命名空间中运行。匿名命名空间无法从另一个 Ray 程序访问。要在你的 Ray 应用程序之间共享 Actor，你需要将两个程序放在同一个命名空间中。在使用 `ray.init` 构造 Ray 上下文时，只需添加 `namespace` 命名参数——例如，`ray.init(namespace="timbit")`。

## 注意

命名空间并非旨在提供安全隔离。

你可以通过调用 `ray.get_runtime_context().namespace` 来获取当前命名空间。

# 使用运行时环境管理依赖

Python 的一大吸引力在于其可用的惊人工具生态系统。Ray 支持使用 Conda 和 Virtualenv 管理依赖。Ray 会根据需要在你的大型容器内动态创建这些虚拟环境，并使用匹配的环境启动 Worker。

向运行时上下文添加少量包的最快方法是指定来自 [PyPI](https://oreil.ly/IS5mx) 的所需包列表。回顾 第 2 章 中的网络爬虫示例，你使用了 Beautiful Soup 库，你可以通过创建一个包含该包的执行上下文来确保该包在分布式环境中可用，如 示例 5-10 所示。

### 示例 5-10\. [pip 包列表](https://oreil.ly/ytqOu)

```
runtime_env = {"pip": ["bs4"]}
```

这对于少量依赖项效果很好，但如果你有一个像 Holden 的 [print-the-world 项目](https://oreil.ly/xBDkK) 那样的 *requirements.txt* 文件，你也可以直接将其指向你本地的 *requirements.txt*，如 示例 5-11 所示。

### 示例 5-11\. [pip 包需求文件](https://oreil.ly/ytqOu)

```
runtime_env = {"pip": "requirements.txt"}
```

## 提示

如果你使用 Conda 进行更复杂的设置，你可以通过传递 Conda 环境文件或包列表的路径（使用 `conda=` 而不是 `pip=`）来创建运行时上下文。

创建运行时上下文后，你可以在创建 Ray 客户端时全局指定它，如 示例 5-12 所示，或者在 `ray.remote` 装饰器内部指定，如 示例 5-13 所示。

### 示例 5-12\. [为整个程序使用运行时环境](https://oreil.ly/ytqOu)

```
ray.init(num_cpus=20, runtime_env=runtime_env)
```

### 示例 5-13\. [为特定函数使用运行时环境](https://oreil.ly/ytqOu)

```
@ray.remote(runtime_env=runtime_env)
def sup(x):
    from bs4 import BeautifulSoup
```

## 警告

并非所有依赖项都适合动态创建的执行上下文。任何涉及大型原生代码编译且没有预构建 wheel 的操作都会耗时过长（例如，ARM 上的 TensorFlow）。

将某些包添加到运行时执行上下文可能会导致启动和扩展变慢。例如，想想在没有 wheel 的情况下安装 TensorFlow 需要多长时间。如果 Ray 每次启动另一个 Worker 都必须这样做，那将慢得多。你可以通过在集群或容器中创建 Conda 环境来解决这个问题。我们将在 附录 B 中讨论如何操作。

# 使用 Ray Job API 部署 Ray 应用程序

除了使用 `ray.init` 将你的作业连接到现有集群外，Ray 还提供了一个作业 API。作业 API 提供了一种轻量级的机制来提交作业，无需担心库不匹配，并避免了远程集群和头节点之间网络不稳定的问题。你将使用的作业 API 的三个主要方法执行以下操作：

*   向集群提交一个新作业，返回一个作业 ID

*   根据执行 ID 获取作业状态，返回已提交作业的状态

*   根据作业的执行 ID 获取执行日志

一个作业请求包含以下内容：

*   一个包含定义应用程序的文件和配置集合的目录

*   一个用于执行的入口点

*   一个运行时环境，包含任何所需的文件、Python 库和环境变量

示例 5-14 向你展示了如何使用作业 API 在 Ray 集群上运行你的代码。这是我们想要提交到集群的 Ray 代码。

### 示例 5-14\. [作业提交](https://oreil.ly/qptxx)

```
class ParseKwargs(argparse.Action):
   def __call__(self, parser, namespace, values, option_string=None):
       setattr(namespace, self.dest, dict())
       for value in values:
           key, value = value.split('=')
           getattr(namespace, self.dest)[key] = value

parser = argparse.ArgumentParser()
parser.add_argument('-k', '--kwargs', nargs='*', action=ParseKwargs)
args = parser.parse_args()

numberOfIterations = int(args.kwargs["iterations"])
print(f"Requested number of iterations is: {numberOfIterations}")

print(f'Environment variable MY_VARIABLE has a value " +
f"of {os.getenv("MY_VARIABLE")}')

ray.init()

@ray.remote
class Counter:
   def __init__(self):
       self.counter = 0

   def inc(self):
       self.counter += 1

   def get_counter(self):
       return self.counter

counter = Counter.remote()

for _ in range(numberOfIterations):
   ray.get(counter.inc.remote())
   print(ray.get(counter.get_counter.remote()))

print("Requests", requests.__version__)
print("Qiskit", qiskit.__version__)
```

除了 Ray 代码本身，此示例还展示了其他几件事：

*   获取可在作业提交期间使用的变量

*   访问可在作业提交期间设置的环境变量

*   获取在作业提交期间安装的库的版本

有了这些，你现在可以[如下](https://oreil.ly/LMiEB)将作业提交到 Ray 集群：

```
client = JobSubmissionClient("<your Ray URL>")

job_id = client.submit_job(
   # 要执行的入口点 shell 命令
   entrypoint="python script_with_parameters.py --kwargs iterations=7",
   # 工作目录
   runtime_env={
       "working_dir": ".",
       "pip": ["requests==2.26.0", "qiskit==0.34.2"],
       "env_vars": {"MY_VARIABLE": "foo"}
   }
)

print(f"Submitted job with ID : {job_id}")

while True:
   status = client.get_job_status(job_id)
   print(f"status: {status}")
   if status in {JobStatus.SUCCEEDED, JobStatus.STOPPED, JobStatus.FAILED}:
       break
   time.sleep(5)

logs = client.get_job_logs(job_id)
print(f"logs: {logs}")
```

# 结论

在本章中，你对 Ray 的工作方式有了更深入的了解。你对序列化的了解将帮助你理解哪些工作应该分发，哪些应该保持在同一进程中。你现在知道了你的选项以及如何选择正确的扩展技术。你掌握了几种在 Ray 集群上管理 Python 依赖项（甚至是冲突的依赖项）的技术。你已经为学习本书下一部分涵盖的更高级构建块做好了准备。



^(1) 一些分布式系统能够承受主节点的故障；例如 `Apache ZooKeeper` 这样的系统以及 `Paxos` 或 `Raft` 这样的算法，它们使用多台计算机通过投票系统来监控和重启作业。如果你需要处理主节点故障，你可以编写自己的恢复逻辑，但这很难做对。相反，像 `Spark` 这样集成了作业重启功能的系统，可能是一个更好的选择。

^(2) 发布/订阅系统允许进程按类别订阅更新。

^(3) 此过程使用与 `Python` 相同的算法。

^(4) 这与 `Python` 存在相同的循环问题。

^(5) 指定内存需求*不会*对内存使用施加任何限制。这些需求仅用于调度期间的准入控制（类似于 `Ray` 中 CPU 调度的工作方式）。任务本身需要确保其内存使用量不超过它所请求的量。

^(6) 在 `Ray` 之前的系统，如 `Apache Spark` 和 `Hadoop`，利用了数据局部性。

^(7) `Ray` 的主节点是一个单点故障，因此如果它发生故障，整个集群将会失败，正如 “容错” 中提到的那样。

# 第六章 实现流式应用

到目前为止，在本书中，我们一直在使用 `Ray` 来实现无服务器批处理应用。在这种情况下，数据被收集或由用户提供，然后用于计算。另一类重要的用例是需要实时处理数据的场景。我们使用“实时”这个被过度使用的术语，意指在数据到达时，在一定的延迟约束内处理数据。这种类型的数据处理被称为*流式处理*。

在本书中，我们将*流式处理*定义为在数据创建后不久，对一系列数据采取行动。

一些常见的流式[用例](https://oreil.ly/QQnmm)包括：

日志分析

一种深入了解硬件和软件状态的方法。它通常通过在日志流产生时进行分布式处理来实现。

欺诈检测

实时监控金融交易，观察表示欺诈的异常情况，并阻止欺诈交易。

网络安全

监控与系统的交互以检测异常，从而实时识别安全问题以隔离威胁。

流式物流

实时监控汽车、卡车、车队和货物，以优化路线。

物联网数据处理

一个例子是收集有关发动机的数据，以获取洞察力，从而在故障情况演变成重大问题之前检测到它。

推荐引擎

用于根据在线行为理解用户兴趣，以投放广告、推荐产品和服务等。

当涉及到在 `Ray` 中实现流式应用时，你目前有两个主要选择：

*   `Ray` 的生态系统提供了许多底层组件（如前几章所述），可用于流式应用的自定义实现。

*   外部库和工具可以与 `Ray` 一起使用来实现流式处理。

`Ray` 并非作为一个流式系统而构建。它是一个生态系统，使公司能够在这些底层原语之上构建流式系统。你可以找到许多大小公司用户在 `Ray` 之上构建流式应用的案例。

话虽如此，在 `Ray` 上构建一个小型流式应用将为你提供一个完美的示例，展示如何思考 `Ray` 应用以及如何有效使用 `Ray`，并让你了解流式应用的基础知识以及如何利用 `Ray` 的能力来实现它。即使你决定使用外部库，这些材料也将帮助你更好地决定是否以及如何使用这些库。

实现流式应用最流行的方法之一是使用 [Apache Kafka](https://oreil.ly/kMiQC) 将数据生产者与实现数据处理的消费者连接起来。在深入探讨 `Ray` 的流式实现之前，让我们先快速介绍一下 `Kafka`。

# Apache Kafka

这里我们只描述与我们讨论相关的 `Kafka` 特性。有关深入信息，请参阅 [Kafka 文档](https://oreil.ly/E9Inp)。

## Kafka 基本概念

尽管许多人认为 `Kafka` 是一种消息系统——类似于例如 [RabbitMQ](https://oreil.ly/UD8ov)——但它是非常不同的东西。`Kafka` 是一个[分布式日志](https://oreil.ly/zXwQs)，按顺序存储记录（参见 图 6-1）。^(1)

![spwr 0601](img/spwr_0601.png)

### 图 6-1. 分布式日志

`Kafka` 记录是键/值对。（键和值都是可选的，空值可用于标记现有值为墓碑。）键和值在 `Kafka` 中都表示为字节数组，对 `Kafka` 本身是不透明的。生产者总是写入日志的末尾，而消费者可以选择他们想要读取的位置（偏移量）。

像 `Kafka` 这样的日志导向系统与像 `RabbitMQ` 这样的消息系统之间的主要区别如下：

*   队列系统中的消息是短暂的；它们只在系统中保留直到被传递。另一方面，基于日志的系统中的消息是持久的。因此，你可以在基于日志的系统中重放消息，这在传统消息传递中是不可能的。^(2)

*   传统的消息代理管理消费者及其偏移量，而在日志系统中，消费者负责管理自己的偏移量。这使得基于日志的系统能够支持更多的消费者。

与消息系统类似，`Kafka` 将数据组织成*主题*。与消息系统不同，`Kafka` 中的主题纯粹是逻辑构造，由多个分区组成（图 6-2）。

![spwr 0602](img/spwr_0602.png)

### 图 6-2. 主题的结构

分区中的数据是顺序的，并且可以跨多个代理进行复制。分区是一种至关重要的可扩展性机制，允许单个消费者并行读取专用分区，并允许 `Kafka` 分别存储分区。

在写入主题时，`Kafka` 在写入操作期间支持两种主要的分区机制：如果未定义键，则使用轮询分区，将主题的消息均匀地分配到各个分区；如果定义了键，则由键决定写入哪个分区。默认情况下，`Kafka` 使用键哈希进行分区。你也可以使用 `Kafka` 实现自定义的分区机制。消息排序仅发生在分区内，因此任何需要按顺序处理的消息必须位于同一分区中。

你以集群的形式部署 `Kafka`，该集群由多个（1 到 *n*）代理（服务器）组成，以维持负载均衡。^(3) 根据配置的复制因子，每个分区可以存在于一个或多个代理上，这可以提高 `Kafka` 的吞吐量。`Kafka` 客户端可以连接到任何代理，代理会将请求透明地路由到正确的代理之一。

要理解应用程序如何随 `Kafka` 扩展，你需要了解 `Kafka` 的消费者组是如何工作的（图 6-3）。

![spwr 0603](img/spwr_0603.png)

### 图 6-3. Kafka 消费者组

你可以将读取相同主题集的消费者分配到一个*消费者组*。然后 `Kafka` 会给组中的每个消费者分配一部分分区。



例如，假设你有一个包含 10 个分区的主题，并且消费者组中只有一个消费者，那么这个消费者将读取该主题的所有分区。对于同一个主题，如果你改为在组中设置 5 个消费者，每个消费者将从该主题读取两个分区。如果你有 11 个消费者，其中 10 个将各自读取一个分区，而第 11 个消费者将不会读取任何数据。

如你所见，扩展 Kafka 读取能力的两个主要因素是分区数量和消费者组中的消费者数量。向消费者组中添加更多消费者比添加新分区更容易，因此过度配置分区数量是一种最佳实践。

## Kafka API

根据[Kafka 文档](https://oreil.ly/1Edbr)的定义，Kafka 有五个核心 API 组：

Producer API

允许应用程序向 Kafka 集群中的主题发送数据流

Consumer API

允许应用程序从 Kafka 集群中的主题读取数据流

AdminClient API

允许管理和检查主题、代理以及其他 Kafka 对象

Streams API

允许将数据流从输入主题转换到输出主题

Connect API

允许实现连接器，持续从源系统或应用程序拉取数据到 Kafka，或从 Kafka 推送到目标系统或应用程序

这些 API 以多种[语言](https://oreil.ly/gPVs8)实现，包括 Java、C/C++、Go、C#和 Python。我们将使用 Kafka 的[Python API](https://oreil.ly/c7g3l)与 Ray 集成，实现前三个 API 组，这足以满足我们的目的。有关使用 Python Kafka API 的简单示例，请参阅本书的[GitHub 仓库](https://oreil.ly/0VJ3D)。

与其他消息系统不同，Kafka 不保证消息不重复。相反，每个 Kafka 消费者负责确保消息只被处理一次。

## 注意

如果你有兴趣了解更多，Confluent 的["Kafka Python Client"文档](https://oreil.ly/QOfMd)提供了有关提交选项及其对交付保证影响的更多信息。默认情况下，Python 客户端使用自动提交，这也是我们在示例中使用的。对于实际实现，请考虑你需要提供的交付保证（精确一次、至少一次等），并使用适当的提交方法。

# 将 Kafka 与 Ray 结合使用

现在你已经了解了 Kafka 及其基本 API，让我们看看将 Kafka 与 Ray 集成的选项。我们将把 Kafka 消费者和生产者都实现为 Ray actor。^(4) 你可以从以下原因中受益于将 Ray actor 与 Kafka 结合使用：

*   Kafka 消费者在无限循环中运行，等待新记录到达，并需要跟踪已消费的消息。作为一个有状态的服务，Ray actor 为实现 Kafka 消费者提供了理想的范式。

*   通过将你的 Kafka 生产者放入 actor 中，你可以异步地将记录写入任何 Kafka 主题，而无需创建单独的生产者。

Kafka 生产者 actor 的简单实现如示例 6-1 所示。

### 示例 6-1\. [Kafka 生产者 actor](https://oreil.ly/5Ycum)

```python
@ray.remote
class KafkaProducer:
   def __init__(self, broker: str = 'localhost:9092'):
       from confluent_kafka import Producer
       conf = {'bootstrap.servers': broker}
       self.producer = Producer(**conf)

   def produce(self, data: dict, key: str = None, topic: str = 'test'):

       def delivery_callback(err, msg):
           if err:
               print('Message failed delivery: ', err)
           else:
               print(f"Message delivered to topic {msg.topic()} " +
               f"partition {msg.partition()} offset {msg.offset()}')

       binary_key = None
       if key is not None:
           binary_key = key.encode('UTF8')
       self.producer.produce(topic=topic, value=json.dumps(data).encode('UTF8'),
       key=binary_key, callback=delivery_callback)
       self.producer.poll(0)

   def destroy(self):
       self.producer.flush(30)
```

此示例中的 actor 实现包含以下方法：

构造函数

此方法根据 Kafka 集群的位置初始化 Kafka 生产者。

`produce`

这是你将调用来发送数据的方法。它接受要写入 Kafka 的数据（作为 Python 字典）、一个可选的键（作为字符串）以及要写入的 Kafka 主题。这里我们选择使用字典作为数据，因为它是一种相当通用的数据表示方式，并且可以轻松地序列化/反序列化为 JSON。为了调试，我们添加了一个内部`delivery_callback`方法，用于在消息写入或发生错误时打印信息。

`destroy`

Ray 在退出应用程序之前调用此方法。我们的`destroy`方法最多等待 30 秒，以等待任何未完成的消息被传递以及交付报告回调被触发。

示例 6-2 展示了一个简单的 Kafka 消费者 actor 实现。

### 示例 6-2\. [Kafka 消费者 actor](https://oreil.ly/5Ycum)

```python
@ray.remote
class KafkaConsumer:
   def __init__(self, callback, group: str = 'ray', broker: str = 'localhost:9092',
       topic: str = 'test', restart: str = 'latest'):
       from confluent_kafka import Consumer
       from uuid import uuid4
       # Configuration
       consumer_conf = {'bootstrap.servers': broker,   # Bootstrap server
                'group.id': group,                      # Group ID
                'session.timeout.ms': 6000,      # Session tmout
                'auto.offset.reset': restart}         # Restart

       # Create Consumer instance
       self.consumer = Consumer(consumer_conf)
       self.topic = topic
       self.id = str(uuid4())
       self.callback = callback

   def start(self):
       self.run = True
       def print_assignment(consumer, partitions):
           print(f'Consumer {self.id}')
           print(f'Assignment: {partitions}')

       # Subscribe to topics
       self.consumer.subscribe([self.topic], on_assign = print_assignment)
       while self.run:
           msg = self.consumer.poll(timeout=1.0)
           if msg is None:
               continue
           if msg.error():
               print(f"Consumer error: {msg.error()}")
           else:
               # Proper message
               self.callback(self.id, msg)
   def stop(self):
       self.run = False

   def destroy(self):
       self.consumer.close()
```

此示例中的消费者 actor 具有以下方法：

构造函数

初始化 Kafka 消费者。与生产者相比，这里我们有更多的参数。除了代理位置外，你还需要指定以下内容：

*   主题名称

*   消费者组名称（用于并行运行）

*   重启策略，它配置客户端在没有偏移量或当前偏移量在服务器上不再存在时的行为^(5)

*   回调函数，它是指向用于处理消息的客户函数的指针

`start`

运行一个无限循环来轮询记录。在我们的示例中，新记录只是被打印出来。为了调试，我们还打印了消费者的分配情况（它正在消费哪些分区）。

`stop`

更新类属性以停止无限循环。

`destroy`

由 Ray 在退出应用程序之前调用，以终止消费者。

除了这两个 actor 之外，我们还需要设置 Kafka 主题。虽然 Kafka 在使用时会自动创建新主题，但分区数量和[副本因子](https://oreil.ly/ew9Oc)的默认参数可能不符合你的需求。我们在示例 6-3 中使用我们首选的设置创建主题。

### 示例 6-3\. [主题设置函数](https://oreil.ly/cKafn)



```
def setup_topics(broker: str = 'localhost:9092', topics: [] = ['test'],
                partitions: int = 10, replication: int = 1):
   # 重新创建主题
   # 等待操作完成的方法
   def wait_for_operation_completion(futures: dict, success: str, failure: str):
       for topic, f in futures.items():
           try:
               f.result()  # 结果本身为 None
               print(f"主题 {topic} {success}")
           except Exception as e:
               print(f"{failure} {topic} 错误 {e}")

   admin = AdminClient({'bootstrap.servers': broker})

   # 删除主题
   fs = admin.delete_topics(topics)

   # 等待每个操作完成。
   wait_for_operation_completion(fs, " 已删除", "删除主题失败 ")

   # 等待以确保主题已被删除
   sleep(3)
   # 调用 create_topics 异步创建主题。
   new_topics = [NewTopic(topic, num_partitions=partitions,
                          replication_factor=replication) for topic in topics]
   fs = admin.create_topics(new_topics)

   # 等待每个操作完成。
   wait_for_operation_completion(fs, " 已创建", "创建主题失败 ")
```
因为主题可能已经存在，代码首先删除它们。一旦删除完成，代码会等待一小段时间以确保删除已在集群上生效，然后使用目标分区数和复制因子重新创建主题。

有了这三个组件，你现在可以创建一个 Ray 应用程序来发布和读取 Kafka。你可以在本地或集群上运行此应用程序。Ray 应用程序本身如示例 6-4 所示。

### 示例 6-4\. [整合所有内容](https://oreil.ly/97nue)

```
# 简单的回调函数，用于打印主题
def print_message(consumer_id: str, msg):
    print(f"消费者 {consumer_id} 新消息: topic={msg.topic()}  "
          f"partition= {msg.partition()}  offset={msg.offset()} "
          f"key={msg.key().decode('UTF8')}")
    print(json.loads(msg.value().decode('UTF8')))
# 设置主题
setup_topics()
# 设置随机数生成器
seed(1)
# 启动 Ray
ray.init()
# 启动消费者和生产者
n_consumers = 1     # 消费者数量
consumers = [KafkaConsumer.remote(print_message) for _ in range(n_consumers)]
producer = KafkaProducer.remote()
refs = [c.start.remote() for c in consumers]
# 发布消息
user_name = 'john'
user_favorite_color = 'blue'
# 无限循环，向 Kafka 发布消息
try:
   while True:
       user = {
           'name': user_name,
           'favorite_color': user_favorite_color,
           'favorite_number': randint(0, 1000)
       }
       producer.produce.remote(user, str(randint(0, 100)))
       sleep(1)

# 优雅地结束
except KeyboardInterrupt:
   for c in consumers:
       c.stop.remote()
finally:
   for c in consumers:
       c.destroy.remote()
   producer.destroy.remote()
   ray.kill(producer)
```

此代码执行以下操作：

1.  定义一个简单的 Kafka 消费者回调函数，仅打印消息。

2.  初始化 Ray。

3.  创建所需的主题。

4.  启动生产者和消费者（代码允许我们指定要使用的消费者数量）。

5.  在所有创建的消费者上调用 `start` 方法。

6.  一旦所有消费者创建完毕，生产者开始每秒发送 Kafka 请求。

此外，该代码实现了优雅终止，确保在作业中断时清理所有资源。

代码运行后，会产生如示例 6-5 所示的输出。

### 示例 6-5\. 单个消费者的执行结果

```
主题  test  已删除
主题  test  已创建
2021-08-23 17:00:57,951	INFO services.py:1264 -- 在 http://... 查看 Ray 仪表板
(pid=19981) 消费者  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d
(pid=19981) 分配: TopicPartition{topic=test,partition=0,offset=-1001,error=...
…………………………………………………………………………………………..
(pid=19981) 消费者  ... 新消息: topic= test  partition= 8  offset= 0  key= 57
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 779}
(pid=19981) 消费者  ... 新消息: topic= test  partition= 2  offset= 0  key= 63
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 120}
(pid=19981) 消费者  ... 新消息: topic= test  partition= 8  offset= 1  key= 83
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 483}
(pid=19977) 消息已投递到主题  test  分区  8  偏移量 0
(pid=19977) 消息已投递到主题  test  分区  2  偏移量 0
(pid=19977) 消息已投递到主题  test  分区  8  偏移量 1
(pid=19981) 消费者  ... 新消息: topic= test  partition= 8  offset= 2  key= 100
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 388}
(pid=19981) 消费者  ... 新消息: topic= test  partition= 5  offset= 0  key= 12
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 214}
(pid=19977) 消息已投递到主题  test  分区  8  偏移量 2
(pid=19981) 消费者  ... 新消息: topic= test  partition= 1  offset= 0  key= 3
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 499}
(pid=19977) 消息已投递到主题  test  分区  5  偏移量 0
(pid=19981) 消费者  ... 新消息: topic= test  partition= 6  offset= 0  key= 49
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 914}
(pid=19977) 消息已投递到主题  test  分区  1  偏移量 0
(pid=19977) 消息已投递到主题  test  分区  6  偏移量 0
(pid=19981) 消费者  ... 新消息: topic= test  partition= 8  offset= 3  key= 77
…………………………...
```

从结果可以看出，执行过程如下：

1.  删除并重新创建主题 `test`。

2.  创建一个监听主题所有分区的消费者（此处我们运行的是单个消费者）。

3.  处理消息。请注意，生产者的消息被发送到不同的分区，但总是由单个消费者接收和处理。

# 扩展我们的实现

现在一切正常，让我们看看如何扩展我们的实现。正如本章前面讨论的，扩展从 Kafka 读取的应用程序的基本方法是增加 Kafka 消费者的数量（假设主题有足够的分区）。幸运的是，代码（[示例 6-4）已经支持这一点，因此我们可以通过设置 `n_consumer=5` 来轻松增加消费者数量。完成此更新后，重新运行代码将产生如示例 6-6 所示的输出。

### 示例 6-6\. 五个消费者的执行结果



```
Topic  test  已删除
Topic  test  已创建
2021-08-23 17:15:12,353	INFO services.py:1264 -- 在 http://... 查看 Ray 仪表板
(pid=20100) 消息已投递到 topic  test  分区  8  偏移量 0
(pid=20100) 消息已投递到 topic  test  分区  2  偏移量 0
(pid=20103) 消费者  9e2773d4-f006-4d4d-aac3-fe75ed27f44b
(pid=20103) 分配: TopicPartition{topic=test,partition=0,offset=-1001,error=...
(pid=20107) 消费者  bdedddd9-db16-4c24-a7ef-338e91b4e100
(pid=20107) 分配: [TopicPartition{topic=test,partition=4,offset=-1001,error=...
(pid=20101) 消费者  d76b7fad-0b98-4e03-92e3-510aac2fcb11
(pid=20101) 分配: [TopicPartition{topic=test,partition=6,offset=-1001,error=...
(pid=20106) 消费者  e3d181af-d095-4b7f-b3d6-830299c207a8
……………………………………………………………………………………..
(pid=20100) 消息已投递到 topic  test  分区  8  偏移量 1
(pid=20104) 消费者 ... 新消息: topic= test  分区= 8  偏移量= 2  键= 100
(pid=20104) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 388}
(pid=20100) 消息已投递到 topic  test  分区  8  偏移量 2
(pid=20107) 消费者 ... 新消息: topic= test  分区= 5  偏移量= 0  键= 12
(pid=20107) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 214}
(pid=20100) 消息已投递到 topic  test  分区  5  偏移量 0
(pid=20103) 消费者 ... 新消息: topic= test  分区= 1  偏移量= 0  键= 3
(pid=20103) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 499}
(pid=20100) 消息已投递到 topic  test  分区  1  偏移量 0
(pid=20101) 消费者 ... 新消息: topic= test  分区= 6  偏移量= 0  键= 49
(pid=20101) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 914}
(pid=20100) 消息已投递到 topic  test  分区  6  偏移量 0
(pid=20104) 消费者 ... 新消息: topic= test  分区= 8  偏移量= 3  键= 77
(pid=20104) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 443}
(pid=20100) 消息已投递到 topic  test  分区  8  偏移量 3
(pid=20103) 消费者 ... 新消息: topic= test  分区= 1  偏移量= 1  键= 98
(pid=20103) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 780}
……………………………………………………….
```

这里，与[示例 6-5 不同，五个 Kafka 消费者中的每一个都开始监听 2 个分区（请记住，我们的主题使用 10 个分区）。你还可以看到，随着消息在不同分区上投递，它们正由不同的消费者实例处理。因此，我们可以手动扩展 Kafka 应用程序，但自动扩展呢？

与原生 Kubernetes 自动扩展器（例如，[KEDA](https://oreil.ly/zJ3yw)，它基于[队列深度](https://oreil.ly/u7uEE)来扩展消费者）不同，Ray 使用了一种[不同的方法](https://oreil.ly/4cgo2)。Ray 不是启动和关闭 Kafka 消费者，而是使用固定数量的消费者并将它们分布在节点上（如果需要则添加节点）。这为每个消费者提供了更好的性能，但在分区不足时仍然会遇到问题。

既然你知道了如何将 Ray 与 Kafka 集成，让我们讨论如何使用此技术构建流处理应用程序。

# 使用 Ray 构建流处理应用程序

流处理有两个重要的类别：

**无状态流处理**

每个事件的处理完全独立于任何先前的事件或可变的共享状态。给定一个事件，流处理器每次都会以完全相同的方式处理它，无论之前到达了什么数据或执行的状态如何。

**有状态流处理**

状态在事件之间共享，并且可以影响当前事件的处理方式。在这种情况下，状态可以是先前事件的结果，也可以由外部系统产生，从而控制流处理。

无状态流处理实现通常简单直接。它们需要扩展 Kafka 消费者的 `start` 方法（示例 6-2）来实现对传入消息的任何所需转换。这些转换的结果可以发送到不同的 Kafka 主题，也可以发送到代码的任何其他部分。Javier Redondo 的 ["Serverless Kafka Stream Processing with Ray"](https://oreil.ly/S51JF) 描述了一个无状态流处理应用的示例。

实现有状态流处理通常更为复杂。让我们看看基于[动态控制流](https://oreil.ly/AliOW)实现有状态流处理的选项。

我们的示例实现使用了一个加热器控制器示例，具有以下特点：^(6)

*   消息生产者提供来自传感器的恒定温度测量流。

*   恒温器设置定义为期望温度 `Td` 和 `∆t`。

*   恒温器设置可以在任何时间点到达。

*   当温度降至 `Td – ∆t` 以下时，实现会向加热器发送启动信号。

*   当温度升至 `Td + ∆t` 以上时，会向加热器发送停止信号。

*   这里使用了一个非常简单的加热器模型，当加热器开启时，温度每 *N*（可配置）分钟增加 1 度；当关闭时，每 *M*（可配置）分钟减少 1 度。

以下是我们对原始示例所做的简化：

*   我们没有使用 Protobuf 编组，而是使用 JSON 编组（与前面的示例相同），这允许我们通用地编组/解组 Python 字典消息。

*   为了简化我们的实现，我们没有像原始示例中那样使用两个队列，而是使用一个包含控制消息和传感器消息的单一队列，在接收时区分这两种消息。虽然它在我们的玩具示例中有效，但在具有大量消息的真实实现中可能不是一个好的解决方案，因为它可能会减慢传感器消息的处理速度。

在这些简化的基础上，我们现在将演示两种使用 Ray 实现有状态流处理的方法：一种基于键的方法和一种与键无关的方法。

## 基于键的方法

许多有状态流处理应用依赖于 Kafka 消息键。请记住，Kafka 分区使用键哈希来确定消息写入哪个分区。这意味着 Kafka 保证所有具有相同键的消息总是由同一个消费者接收。在这种情况下，可以在接收它们的 Kafka 消费者上本地实现有状态流处理。因为消费者是作为 Ray actor 实现的，Ray 会跟踪 actor 内部的数据。^(7)

对于这个实现，我们创建了一个小型加热器模拟器程序，你可以在[随附的 GitHub 项目](https://oreil.ly/A6iTb)中找到它，它基于加热器 ID 发布和获取数据。^(8) 有了这个，你就可以像示例 6-7 那样实现温度控制器。

### 示例 6-7\. [温度控制器的实现](https://oreil.ly/VoVAk)



```
from enum import Enum
class Action(Enum):
    NONE = -1
    OFF = 0
    ON = 1

class BaseTemperatureController:
    def __init__(self, id: str):
        self.current_setting = None
        self.previous_command = -1
        self.id = id

    # 处理新消息
    def process_new_message(self, message: dict):
        if 'measurement' in message:    # 测量请求
            self.process_sensor_data(message)
        else:                           # 温度设置请求
            self.set_temperature(message)

    # 设置新温度
    def set_temperature(self, setting: dict):
        desired = setting['temperature']
        updelta = setting['up_delta']
        downdelta = setting['down_delta']
        print(f'Controller {self.id} new temperature setting {desired} up '
              f'delta {updelta} down delta {downdelta}')
        self.current_setting = desired
        self.up_delta = updelta
        self.down_delta = down_delta

    # 处理新的测量数据
    def process_sensor_data(self, sensor: dict) ->bool:
        # 如果设置了目标温度，否则忽略
        if self.current_setting is not None:           
            # 计算期望的动作
            measurement = sensor['measurement']
            action = Action.NONE
            if measurement > (self.current_setting + self.up_delta):
                action = Action.ON
            if measurement < (self.current_setting - self.down_delta):
                action = Action.OFF
            # 新动作
            if action != Action.NONE and self.previous_command != action:  
                self.previous_command = action
                # 将新动作发布到 Kafka
                return True
            else:
                return False
        else:
            return False
```

该实现是一个 Python 类，包含以下方法：

构造函数，接收一个 Kafka 生产者 actor（示例 6-1）

本类使用该生产者将控制数据写入 Kafka，以及一个温度控制器的 ID（该 ID 与加热器设备 ID 相同）。

`process_new_message`

接收消息，并根据其内容调用 `set_temperature` 或 `process_sensordata`。

`set_temperature`

处理来自恒温器的新温度设置方法。此消息包含新的期望温度以及额外的加热器特定参数（控制被忽略的温度区间）。

`process_sensordata`

处理温度控制。如果设置了目标温度，此方法会将当前温度与目标温度进行比较，并计算出期望的控制操作（加热器开/关）。为避免重复发送相同的控制指令，此方法还会将计算出的控制值与当前（缓存的）值进行比较，仅在值发生变化时才提交新的控制值。

由于 Kafka 基于键的哈希值来计算分区，同一个分区可以服务多个键。为了管理每个分区的多个键，我们引入了一个 `TemperatureControllerManager` 类，其目的是管理各个温度控制器（示例 6-8）。

### 示例 6-8\. [温度控制器管理器的实现](https://oreil.ly/sQbyW)

```
class TemperatureControllerManager:
   def __init__(self, producer: KafkaProducer):
       self.controllers = {}
       self.producer = producer

   def process_controller_message(self, key: str,  request: dict):
       if not key in self.controllers:   # 创建一个新的控制器
           print(f'Creating a new controller {controller_id}')
           controller = TemperatureController(producer=self.producer, id=key)
           self.controllers[key] = controller
       self.controllers[key].process_new_message(request)
```

此实现基于一个字典，用于根据 ID 跟踪温度控制器。该类提供两个方法：

构造函数，接收一个 Kafka 生产者 actor（示例 6-1）

创建一个新的空字典，用于存储各个温度控制器。

`process_controller_message` 函数

接收*本地* Kafka 消费者收到的每条新消息，并根据键来判断所需的温度控制器是否存在。如果不存在，则创建一个新的温度控制器并存储其引用。找到或创建控制器后，它会将消息传递给该控制器进行处理。

为了将此实现与 Kafka 消费者连接起来，我们需要对 Kafka 消费者（示例 6-2）进行一些小的修改（示例 6-9）。

### 示例 6-9\. [将 Kafka 消费者与温度控制器管理器集成](https://oreil.ly/5Ycum)

```
@ray.remote
class KafkaConsumer:
   def __init__(self, producer: KafkaProducer, group: str = 'ray',
broker: str = 'localhost:9092', topic: str = 'sensor', restart: str = 'earliest'):
       from confluent_kafka import Consumer
       import logging
       # 配置
       consumer_conf = {'bootstrap.servers': broker,   # 引导服务器
                'group.id': group,                      # 组 ID
                'session.timeout.ms': 6000,            # 会话超时
                'auto.offset.reset': restart}          # 重启策略

       # 创建消费者实例
       self.consumer = Consumer(consumer_conf)
       self.topic = topic
       self.callback = TemperatureControllerManager(producer).
process_controller_message

   def start(self):
       self.run = True
       def print_assignment(consumer, partitions):
       	print(f'Assignment: {partitions}')

       # 订阅主题
       self.consumer.subscribe([self.topic], on_assign = print_assignment)
       while self.run:
       	msg = self.consumer.poll(timeout=1.0)
       	if msg is None:
                 continue
       	If msg.error():
                  print(f'Consumer error: {msg.error()}')
                continue
       	else:
                # 正常消息
                print(f"New message: topic={msg.topic()} " +
                f"partition= {msg.partition()} offset={msg.offset()}")
                key = None
                if msg.key() != None:
                    key = msg.key().decode("UTF8")
                print(f'key={key}')
                value = json.loads(msg.value().decode("UTF8"))
                print(f'value = {value}')
                self.callback(key, value)

   def stop(self):
       self.run = False

   def destroy(self):
       self.consumer.close()
```

与原始实现相比，存在几个显著差异：

*   构造函数接收一个额外的参数——Kafka 生产者，该生产者在 actor 初始化时用于内部创建一个*温度控制器管理器*。

*   对于每条传入的消息，除了打印出来，我们还会调用温度*控制器管理器*来处理它。

有了这些更改，你就可以实现[主程序](https://oreil.ly/e9Lm0)，类似于（示例 6-4），并开始执行。部分执行结果（在示例 6-10 中）显示了处理输出。

### 示例 6-10\. 控制器执行结果



```
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 18
(pid=29041) 键  1234  值  {'measurement': 45.0}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 19
(pid=29041) 键  1234  值  {'measurement': 45.2}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 20
(pid=29041) 键  1234  值  {'measurement': 45.3}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 21
(pid=29041) 键  1234  值  {'measurement': 45.5}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 22
(pid=29041) 键  1234  值  {'measurement': 45.7}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 23
(pid=29041) 键  1234  值  {'measurement': 45.9}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 24
(pid=29041) 键  1234  值  {'measurement': 46.0}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 25
(pid=29041) 键  1234  值  {'measurement': 46.2}
(pid=29040) 消息已投递到主题  heatercontrol  分区  9  偏移量 0
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 26
(pid=29041) 键  1234  值  {'measurement': 46.1}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 27
(pid=29041) 键  1234  值  {'measurement': 46.0}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 28
(pid=29041) 键  1234  值  {'measurement': 46.0}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 29
(pid=29041) 键  1234  值  {'measurement': 45.9}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 30
(pid=29041) 键  1234  值  {'measurement': 45.7}
```

此列表展示了控制器在温度接近目标值（45 度）时的行为。正如预期的那样，温度持续上升，直到超过 46 度（为避免控制器频繁开关，当目标温度与实际温度的差值小于 1 度时不执行任何操作）。当测量值为 46.2 时，新的消息被发送到加热器以关闭加热，温度开始下降。同样查看此列表，我们可以看到请求总是被投递到同一个分区（它们具有相同的键）。

基于键的方法是许多实际实现的良好选择。这种方法的优点是所有数据处理都在本地完成，位于同一个 Kafka 消费者 actor 内部。

这种实现存在两个潜在的陷阱：

*   随着键数量的增长，有必要确保键在 Kafka 主题分区之间均匀分布。确保这种键分布有时可能需要额外的键设计过程，但默认的哈希通常就足够了。

*   当执行是 CPU 和内存密集型时，执行局部性可能成为一个问题。因为所有执行都是 Kafka 消费者 actor 的一部分，其扩展性可能不足以跟上高流量。

其中一些缺点可以在与键无关的方法中得到纠正。

## 与键无关的方法

与前一种方法相比，这种方法的不同之处在于，温度控制器（示例 6-8）和温度控制器管理器（示例 6-9）都从 Python 对象转换为[Ray actors](https://oreil.ly/b7hSK)。通过这样做，两者都变得可独立寻址，并且可以位于任何地方。这种方法失去了执行局部性（这可能导致执行时间略有增加），但可以提高解决方案的整体可扩展性（每个 actor 可以在单独的节点上运行）。如果需要，你可以通过利用 actor 池（在第 4 章中描述）来进一步提高可扩展性，从而允许 Ray 将执行分配到更多节点。

# 超越 Kafka

在本章中，你学习了如何使用 Ray 的原生能力，通过直接将 Ray 与 Kafka 集成来实现流处理。但是，如果你需要使用不同的消息基础设施怎么办？如果你喜欢的通信骨干网提供 Python API，你可以将其与 Ray 集成，类似于前面描述的 Kafka 集成。

另一种选择，正如本章开头提到的，是使用外部库——例如，项目[Rayvens](https://oreil.ly/xv2xB)，它内部利用[Apache Camel](https://oreil.ly/HT77R)（一个通用集成框架），使得可以使用广泛的消息骨干网。你可以在 Gheorghe-Teodor Bercea 和 Olivier Tardieu 的["Accessing Hundreds of Event Sources and Sinks with Rayvens"](https://oreil.ly/y4kYx)中找到支持的消息骨干网的描述及其使用示例。

与我们描述的 Kafka 集成类似，在底层，Rayvens 被实现为一组 Ray actors。Rayvens 基类`Stream`是一个无状态的、可序列化的`Stream` Ray actor 类的包装器，该类负责跟踪当前的 Rayvens 状态（有关使用 actors 管理全局变量，请参见第 4 章），包括当前定义的源和汇及其连接性。`Stream`类隐藏了`Stream` actor 的远程特性，并实现了包装器，这些包装器内部实现了与底层远程 actor 的所有通信。如果你想要更多控制（在执行时间方面），你可以直接在`Stream` actor 上调用方法。当原始流句柄超出作用域时，`Stream` actor 将被回收。

由于 Rayvens 基于 Camel，因此需要设置 Camel 才能使其工作。Rayvens 支持 Camel 使用的两种主要选项：

本地模式

Camel 源或汇与使用 Camel 客户端的`Stream` actor 在相同的执行上下文中运行：相同的容器、相同的虚拟机或物理机。

操作员模式

Camel 源或汇在 Kubernetes 集群内运行，依赖 Camel 操作员来管理专用的 Camel pod。

# 结论

在本章中，你学习了使用 Ray 实现流处理的一种选择。你首先学习了 Kafka 的基础知识——当今最流行的流应用骨干网——以及将其与 Ray 集成的方法。然后你学习了如何使用 Ray 扩展基于 Kafka 的应用程序。我们还概述了使用 Ray 实现无状态和有状态流应用程序的方法，你可以将其作为自定义实现的基础。

最后，我们简要讨论了使用 Kafka 作为传输的替代方案。Rayvens 是一个基于 Apache Camel 的通用集成框架，可用于集成各种流骨干网。你可以使用此讨论来决定如何实现你的特定传输。

在下一章中，我们将介绍 Ray 的微服务框架以及如何将其用于模型服务。

^(1) 分布式日志实现的其他示例包括[Apache BookKeeper](https://oreil.ly/4Km4h)、[Apache Pulsar](https://oreil.ly/ChJdY)和[Pravega](https://oreil.ly/getrt)。

^(2) 虽然我们倾向于考虑无限日志，但实际上 Kafka 日志受限于相应 Kafka 服务器可用的磁盘空间。Kafka 引入了[日志保留和清理策略](https://oreil.ly/0wudH)，以防止日志无限增长并导致 Kafka 服务器崩溃。因此，当我们谈论生产系统中的日志重放时，我们指的是在保留窗口内的重放。

^(3) 有关更多详细信息，请参阅 Jason Bell 的["Capacity Planning Your Kafka Cluster"](https://oreil.ly/rC2RY)。Kafka 也可作为无服务器产品从 Confluent Cloud 等供应商处获得。



^(4) 关于同一方法的另一个示例，请参阅 Javier Redondo 撰写的["Serverless Kafka Stream Processing with Ray"](https://oreil.ly/iRxWq)。

^(5) `reset`的允许值为`earliest`（自动将偏移量重置到日志开头）和`latest`（自动将偏移量重置到消费者组处理的最新偏移量）。

^(6) 此示例在 Boris 的博文["How to Serve Machine Learning Models with Dynamically Controlled Streams"](https://oreil.ly/jekKs)中有进一步描述。

^(7) 如第 4 章所述，Ray 的 actor 不是持久化的。因此，在节点故障的情况下，actor 状态将会丢失。我们可以按照第 4 章中描述的方法在此处实现持久化来克服这个问题。

^(8) 注意这里使用了线程来确保 Kafka 消费者在不干扰测量计算的情况下永远运行。同样，这是我们在玩具示例中做的简化；在实际实现中，对温度控制器的每个请求都应包含一个`replyTo`主题，从而确保任何回复都能到达加热器的正确实例。

# 第 7 章 实现微服务

最初，Ray 是作为实现[强化学习](https://oreil.ly/xRIXk)的框架而创建的，但逐渐演变成了一个成熟的无服务器平台。同样，[Ray Serve](https://oreil.ly/970jH)最初是作为一种[服务 ML 模型的更好方式](https://oreil.ly/tFneS)引入的，最近也发展成为一个成熟的微服务框架。在本章中，你将学习如何使用 Ray Serve 实现通用微服务框架，以及如何使用该框架进行模型服务。

本章所有示例的完整代码可在本书 GitHub 仓库的[`/ray_examples/serving`](https://oreil.ly/truUQ)文件夹中找到。

## 理解 Ray 中的微服务架构

Ray 微服务架构（Ray Serve）是基于 Ray 实现的，利用了[Ray actors](https://oreil.ly/12pG5)。创建了三种类型的 actor 来构成一个 Serve 实例：

**控制器**

每个 Serve 实例独有的全局 actor，管理控制平面。它负责创建、更新和销毁其他 actor。所有 Serve API 调用（例如，创建或获取部署）都使用控制器来执行。

**路由器**

每个节点有一个路由器。每个路由器都是一个[Uvicorn HTTP 服务器](https://oreil.ly/IexLX)，它接受传入的请求，将它们转发给副本，并在完成后进行响应。

**工作副本**

工作副本执行用户定义的代码以响应请求。每个副本处理来自路由器的单个请求。

用户定义的代码使用 Ray [deployment](https://oreil.ly/6UnLe)实现，这是 Ray actor 的扩展，具有额外的功能。我们将从检查部署本身开始。

# 部署

Ray Serve 中的核心概念是部署，它定义了处理传入请求的业务逻辑以及该逻辑通过 HTTP 或 Python 暴露的方式。让我们从一个实现温度控制器的简单部署开始（示例 7-1）。

#### 示例 7-1. [温度控制器部署](https://oreil.ly/8pbXQ)

```python
@serve.deployment
class Converter:
    def __call__(self, request):
        if request.query_params["type"] == 'CF' :
            return {"Fahrenheit temperature":
                        9.0/5.0 * float(request.query_params["temp"]) + 32.0}
        elif request.query_params["type"] == 'FC' :
            return {"Celsius temperature":
                        (float(request.query_params["temp"]) - 32.0) * 5.0/9.0 }
        else:
            return {"Unknown conversion code" : request.query_params["type"]}

Converter.deploy()
```

该实现使用`@serve.deployment`注解进行装饰，告诉 Ray 这是一个部署。此部署实现了一个名为`call`的方法，该方法在部署中具有特殊含义：它通过 HTTP 调用。它是一个类方法，接受一个[`starlette`请求](https://oreil.ly/F76fs)，为传入的 HTTP 请求提供了便捷的接口。在温度控制器的情况下，请求包含两个参数：温度和转换类型。

定义部署后，你需要使用`Converter.deploy`来部署它，类似于部署 actor 时的`.remote`。然后你可以立即通过 HTTP 接口访问它（示例 7-2）。

#### 示例 7-2. [通过 HTTP 访问转换器](https://oreil.ly/8pbXQ)

```python
print(requests.get("http://127.0.0.1:8000/Converter?temp=100.0&type=CF").text)
print(requests.get("http://127.0.0.1:8000/Converter?temp=100.0&type=FC").text)
print(requests.get("http://127.0.0.1:8000/Converter?temp=100.0&type=CC").text)
```

注意这里我们使用 URL 参数（查询字符串）来指定参数。此外，由于服务通过 HTTP 对外暴露，请求者可以在任何地方运行，包括在 Ray 外部运行的代码中。

示例 7-3 显示了此调用的结果。

#### 示例 7-3. 部署的 HTTP 调用结果

```json
{
  "Fahrenheit temperature": 212.0
}
{
  "Celsius temperature": 37.77777777777778
}
{
  "Unknown conversion code": "CC"
}
```

除了可以通过 HTTP 调用部署外，你还可以直接使用 Python 调用它。为此，你需要获取部署的*句柄*，然后使用它进行调用，如示例 7-4 所示。

#### 示例 7-4. [通过句柄调用部署](https://oreil.ly/8pbXQ)

```python
from starlette.requests import Request
handle = serve.get_deployment('Converter').get_handle()

print(ray.get(handle.remote(Request(
{"type": "http", "query_string": b"temp=100.0&type=CF"}))))
print(ray.get(handle.remote(Request(
{"type": "http", "query_string": b"temp=100.0&type=FC"}))))
print(ray.get(handle.remote(Request(
{"type": "http", "query_string": b"temp=100.0&type=CC"}))))
```

注意，在这段代码中，我们通过指定请求类型和查询字符串手动创建`starlette`请求。

执行后，此代码返回与示例 7-3 相同的结果。此示例对 HTTP 和 Python 请求使用相同的`call`方法。虽然这可行，但[最佳实践](https://oreil.ly/LqkPK)是为 Python 调用实现额外的方法，以避免在 Python 调用中使用`Request`对象。在我们的示例中，我们可以通过在示例 7-5 中为 Python 调用添加额外方法来扩展示例 7-1 中的初始部署。

#### 示例 7-5. [为 Python 调用实现额外方法](https://oreil.ly/8pbXQ)

```python
@serve.deployment
class Converter:
    def __call__(self, request):
        if request.query_params["type"] == 'CF' :
            return {"Fahrenheit temperature":
                        9.0/5.0 * float(request.query_params["temp"]) + 32.0}
        elif request.query_params["type"] == 'FC' :
            return {"Celsius temperature":
                        (float(request.query_params["temp"]) - 32.0) * 5.0/9.0 }
        else:
            return {"Unknown conversion code" : request.query_params["type"]}
    def celcius_fahrenheit(self, temp):
        return 9.0/5.0 * temp + 32.0

    def fahrenheit_celcius(self, temp):
        return (temp - 32.0) * 5.0/9.0

Converter.deploy()
# list current deploymente
print(serve.list_deployments())
```

有了这些额外的方法，Python 调用可以大大简化（示例 7-6）。



### 示例 7-6\. [使用附加方法进行基于句柄的调用](https://oreil.ly/8pbXQ)

```
print(ray.get(handle.celcius_fahrenheit.remote(100.0)))
print(ray.get(handle.fahrenheit_celcius.remote(100.0)))
```

与使用默认 `call` 方法的示例 7-4 不同，这些调用方法是显式指定的（请求类型不是放在请求本身中，而是隐式的——它是一个方法名）。

Ray 提供同步和异步句柄。可以使用 `sync` 标志 `Deployment.get_handle(…, sync=True|False)` 来指定句柄类型：

*   默认句柄是同步的。在这种情况下，调用 `handle.remote` 会返回一个 Ray `ObjectRef`。

*   要创建异步句柄，请设置 `sync=False`。顾名思义，异步句柄调用是异步的，你将需要使用 `await` 来获取 Ray `ObjectRef`。要使用 `await`，你必须在 Python `asyncio` 事件循环中运行 `deployment.get_handle` 和 `handle.remote`。

我们将在本章后面演示异步句柄的使用。

最后，可以通过简单地修改代码或配置选项并再次调用 `deploy` 来更新部署。除了此处描述的 HTTP 和直接 Python 调用外，你还可以使用 Python API 通过 Kafka 调用部署（有关 Kafka 集成方法，请参见第 6 章）。

既然你已经了解了部署的基础知识，让我们来看看部署可用的附加功能。

## 附加部署功能

附加部署功能通过三种方式提供：

*   向注解添加参数

*   使用 FastAPI HTTP 部署

*   使用部署组合

当然，你可以结合所有这三种方式来实现你的目标。让我们仔细看看每种方法提供的选项。

### 向注解添加参数

`@serve.deployment` 注解可以接受多个[参数](https://oreil.ly/mcUML)。最常用的是副本数量和资源需求。

### 通过资源副本提高可扩展性

默认情况下，`deployment.deploy` 会创建一个部署实例。通过在 `@serve.deployment` 中指定副本数量，你可以将部署扩展到多个进程。当请求发送到这样的复制部署时，Ray 使用轮询调度来调用各个副本。你可以修改示例 7-1 以添加多个副本和各个实例的 ID（示例 7-7）。

#### 示例 7-7\. [扩展部署](https://oreil.ly/zImkU)

```
@serve.deployment(num_replicas=3)
class Converter:
    def __init__(self):
        from uuid import uuid4
        self.id = str(uuid4())
    def __call__(self, request):
        if request.query_params["type"] == 'CF' :
            return {"Deployment": self.id, "Fahrenheit temperature":
                9.0/5.0 * float(request.query_params["temp"]) + 32.0}
        elif request.query_params["type"] == 'FC' :
            return {"Deployment": self.id, "Celsius temperature":
                (float(request.query_params["temp"]) - 32.0) * 5.0/9.0 }
        else:
            return {"Deployment": self.id, "Unknown conversion code":
                request.query_params["type"]}
    def celcius_fahrenheit(self, temp):
        return 9.0/5.0 * temp + 32.0

    def fahrenheit_celcius(self, temp):
        return (temp - 32.0) * 5.0/9.0

Converter.deploy()
# list current deployments
print(serve.list_deployments())
```

现在，使用 HTTP 或基于句柄的调用都会产生示例 7-8 中的结果。

#### 示例 7-8\. 调用扩展部署

```
{'Deployment': '1d...0d', 'Fahrenheit temperature': 212.0}
{'Deployment': '4d...b9', 'Celsius temperature': 37.8}
{'Deployment': '00...aa', 'Unknown conversion code': 'CC'}
```

查看此结果，你可以看到每个请求都由不同的部署实例（不同的 ID）处理。

这是部署的手动扩展。那么自动扩展呢？类似于 Kafka 监听器的自动扩展（在第 6 章中讨论），Ray 的自动扩展方法与 Kubernetes 原生采用的方法不同——例如，参见 [Knative](https://oreil.ly/2Tj0l)。Ray 的自动扩展方法不是创建新实例，而是创建更多 Ray 节点并适当地重新分配部署。

如果你的部署开始超过每秒约三千个请求，你还应该扩展到 Ray 的 HTTP 入口。默认情况下，入口 HTTP 服务器仅在头节点上启动，但你也可以通过使用 `serve.start(http_options={"location": "EveryNode"})` 在每个节点上启动 HTTP 服务器。如果你扩展了 HTTP 入口的数量，你还需要部署一个负载均衡器，可以从云提供商处获得或在本地安装。

### 部署的资源需求

你可以在 `@serve.deployment` 中请求特定的资源需求。例如，两个 CPU 和一个 GPU 将表示如下：

```
@serve.deployment(ray_actor_options={"num_cpus": 2, "num_gpus": 1})
```

`@serve.deployment` 的另一个有用参数是 `route_prefix`。正如你在示例 7-2 中看到的，默认前缀是此部署中使用的 Python 类的名称。使用 `route_prefix`，例如，允许你显式指定 HTTP 请求使用的前缀：

```
@serve.deployment(route_prefix="/converter")
```

有关其他配置参数的描述，请参阅 [“Ray Core API” 文档](https://oreil.ly/3NWgQ)。

### 使用 FastAPI 实现请求路由

尽管示例 7-1 中温度转换器部署的初始示例工作正常，但使用起来并不方便。你需要在每个请求中指定转换类型。更好的方法是为 API 设置两个独立的端点（URL）——一个用于摄氏度到华氏度的转换，一个用于华氏度到摄氏度的转换。你可以通过利用 [Serve](https://oreil.ly/ue4Mz) 与 [FastAPI](https://oreil.ly/h8QKh) 的集成来实现这一点。这样，你可以将示例 7-1 重写为示例 7-9 所示。

#### 示例 7-9\. [在部署中实现多个 HTTP API](https://oreil.ly/OuurE)

```
@serve.deployment(route_prefix="/converter")
@serve.ingress(app)
class Converter:
    @app.get("/cf")
    def celcius_fahrenheit(self, temp):
        return {"Fahrenheit temperature": 9.0/5.0 * float(temp) + 32.0}

    @app.get("/fc")
    def fahrenheit_celcius(self, temp):
        return {"Celsius temperature": (float(temp) - 32.0) * 5.0/9.0}
```

请注意，这里我们引入了两个具有不同 URL 的 HTTP 可访问 API（实际上将第二个查询字符串参数转换为一组 URL）——每个转换类型一个。（我们还利用了前面描述的 `route_prefix` 参数。）这可以简化 HTTP 访问；将示例 7-10 与示例 7-2 中的原始示例进行比较。

#### 示例 7-10\. [使用多个 HTTP 端点调用部署](https://oreil.ly/OuurE)

```
print(requests.get("http://127.0.0.1:8000/converter/cf?temp=100.0&").text)
print(requests.get("http://127.0.0.1:8000/converter/fc?temp=100.0").text)
```

通过 FastAPI 实现提供的附加功能包括可变路由、自动类型验证、依赖注入（例如，用于数据库连接）、[安全支持](https://oreil.ly/atwGv)等。有关如何使用这些功能，请参阅 [FastAPI 文档](https://oreil.ly/3pw0k)。

## 部署组合

部署可以构建为其他部署的组合。这允许构建强大的部署管道。



让我们来看一个具体的例子：[金丝雀部署](https://oreil.ly/YT27x)。在这种部署策略中，你会以有限的方式部署代码或模型的新版本，以观察其行为。你可以通过使用部署组合轻松构建这种类型的部署。我们将从定义和部署两个简单的部署开始，如示例 7-11 所示。

#### 示例 7-11\. [两个基本部署](https://oreil.ly/EaD6e)

```python
@serve.deployment
def version_one(data):
    return {"result": "version1"}

version_one.deploy()

@serve.deployment
def version_two(data):
    return {"result": "version2"}

version_two.deploy()
```

这些部署接受任何数据并返回一个字符串：部署 1 返回`"result": "version1"`，部署 2 返回`"result": "version2"`。你可以通过实现一个金丝雀部署来组合这两个部署（示例 7-12）。

#### 示例 7-12\. [金丝雀部署](https://oreil.ly/EaD6e)

```python
@serve.deployment(route_prefix="/versioned")
class Canary:
    def __init__(self, canary_percent):
        from random import random
        self.version_one = version_one.get_handle()
        self.version_two = version_two.get_handle()
        self.canary_percent = canary_percent

    # 此方法可以被并发调用！
    async def __call__(self, request):
        data = await request.body()
        if(random() < self.canary_percent):
            return await self.version_one.remote(data=data)
        else:
            return await self.version_two.remote(data=data)
```

这个部署说明了几点。首先，它展示了一个带参数的构造函数，这对部署很有用，允许使用不同的参数部署单个定义。其次，我们将`__call__`函数定义为`async`，以并发处理查询。`__call__`函数的实现很简单：生成一个新的随机数，根据其值和`canary_percent`的值，你将调用版本 1 或版本 2 的部署。

一旦`Canary`类被部署（通过使用`Canary.deploy(.3)`），你就可以使用 HTTP 调用它。调用金丝雀部署 10 次的结果如示例 7-13 所示。

#### 示例 7-13\. 金丝雀部署调用结果

```python
{'result': 'version2'}
{'result': 'version2'}
{'result': 'version1'}
{'result': 'version2'}
{'result': 'version1'}
{'result': 'version2'}
{'result': 'version2'}
{'result': 'version1'}
{'result': 'version2'}
{'result': 'version2'}
```

正如你在这里看到的，金丝雀模型运行得相当好，并且完全符合你的需求。现在你知道了如何构建和使用基于 Ray 的微服务，让我们看看如何将它们用于模型服务。

# 使用 Ray Serve 进行模型服务

简而言之，服务一个模型与调用任何其他微服务没有区别（我们将在本章后面讨论特定的模型服务要求）。只要你能以某种与 Ray 运行时兼容的形式获得机器学习生成的模型——例如，以[pickle 格式](https://oreil.ly/DWVE7)、纯 Python 代码，或二进制格式及其处理所需的 Python 库——你就可以使用这个模型来处理推理请求。让我们从一个简单的模型服务示例开始。

## 简单模型服务示例

一个流行的模型学习应用是基于[Kaggle 红酒质量数据集](https://oreil.ly/yvPRp)预测红酒的质量。许多博客文章使用这个数据集来构建机器学习实现的酒质量预测——例如，参见[Mayur Badole](https://oreil.ly/9yLZ9)和[Dexter Nguyen](https://oreil.ly/JWwgO)的文章。对于我们的示例，我们基于 Terence Shin 的[“使用多种分类技术预测葡萄酒质量”](https://oreil.ly/M6lc4)为红酒质量数据集构建了几个分类模型；实际代码可以在本书的[GitHub 仓库](https://oreil.ly/ChZtD)中找到。该代码使用了多种技术来构建红酒质量的分类模型，包括以下几种：

*   [决策树](https://oreil.ly/Qnx8W)

*   [随机森林](https://oreil.ly/yXqZz)

*   [AdaBoost](https://oreil.ly/gerOD)

*   [梯度提升](https://oreil.ly/bTNNZ)

*   [XGBoost](https://oreil.ly/csAzq)

所有实现都利用了`scikit-learn` Python 库，该库允许你生成模型并使用`pickle`导出。在验证模型时，我们发现随机森林、梯度提升和 XGBoost 分类的结果最好，因此我们只在本地保存了这些模型——生成的模型可在本书的[GitHub 仓库](https://oreil.ly/VY9NE)中找到。有了模型，你可以使用一个简单的部署来服务使用随机森林分类的红酒质量模型（示例 7-14）。

#### 示例 7-14\. [使用随机森林分类实现模型服务](https://oreil.ly/52qR4)

```python
@serve.deployment(route_prefix="/randomforest")
class RandomForestModel:
    def __init__(self, path):
        with open(path, "rb") as f:
            self.model = pickle.load(f)
    async def __call__(self, request):
        payload = await request.json()
        return self.serve(payload)

    def serve(self, request):
        input_vector = [
            request["fixed acidity"],
            request["volatile acidity"],
            request["citric acid"],
            request["residual sugar"],
            request["chlorides"],
            request["free sulfur dioxide"],
            request["total sulfur dioxide"],
            request["density"],
            request["pH"],
            request["sulphates"],
            request["alcohol"],
        ]
        prediction = self.model.predict([input_vector])[0]
        return {"result": str(prediction)}
```

这个部署有三个方法：

构造函数

加载模型并将其存储在本地。我们使用模型位置作为参数，以便在模型更改时可以重新部署此部署。

`__call__`

由 HTTP 请求调用，此方法检索特征（作为字典）并调用`serve`方法进行实际处理。通过将其定义为`async`，它可以同时处理多个请求。

`serve`

可用于通过句柄调用部署。它将传入的字典转换为向量，并调用底层模型进行推理。

一旦实现被部署，它就可以用于模型服务。如果通过 HTTP 调用，它接受一个 JSON 字符串作为负载；对于直接调用，请求以字典形式存在。[XGBoost](https://oreil.ly/Kc2oH)和[梯度提升](https://oreil.ly/UbrD7)的实现看起来非常相似，只是在这些情况下生成的模型接受一个二维数组而不是向量，因此你需要在调用模型之前进行此转换。

此外，你可以查看 Ray 的文档，了解[服务其他类型的模型](https://oreil.ly/qouwp)，包括 TensorFlow 和 PyTorch。

现在你知道了如何构建一个简单的模型服务实现，问题是基于 Ray 的微服务是否是模型服务的良好平台。

## 模型服务实现的考虑因素

当涉及到模型服务时，一些特定的要求很重要。关于模型服务特定要求的明确定义可以在 Trevor Grant 等人的[*Kubeflow for Machine Learning*](https://oreil.ly/sikPG)（O’Reilly）中找到。这些要求如下：

1.  实现必须是灵活的。它应该允许你的训练与实现无关（即，TensorFlow 与 PyTorch，与 scikit-learn）。对于推理服务调用，底层模型是使用 PyTorch、`scikit-learn`还是 TensorFlow 训练的应该无关紧要：服务接口应该是共享的，以便用户的 API 保持一致。




## 2. 批处理请求

有时，能够在各种环境中批量处理请求以实现更好的吞吐量是有利的。实现应使支持模型服务请求的批处理变得简单。

## 3. 硬件优化器

实现应提供利用与算法需求相匹配的硬件优化器的能力。有时在评估阶段，你会受益于像 GPU 这样的硬件优化器来推断模型。

## 4. 推理图

实现应能够无缝地包含[推理图](https://oreil.ly/9Gr2X)的附加组件。推理图可以包括特征转换器、预测器、解释器和漂移检测器。

## 5. 扩展性

实现应允许扩展服务实例，无论是显式使用还是使用自动扩展器，无论底层硬件如何。

## 6. 协议支持

应能够通过不同的协议（包括 HTTP 和 Kafka）暴露模型服务功能。

## 7. 模型重部署

传统上，ML 模型在训练数据分布之外的外推效果不佳。因此，如果发生数据漂移，模型性能可能会下降，需要重新训练和重新部署。实现应支持模型的轻松重新部署。

## 8. 灵活的部署策略

需要灵活的部署策略实现（包括金丝雀部署、蓝绿部署和 A/B 测试），以确保新版本的模型不会比现有模型表现更差。

让我们看看 Ray 的微服务框架如何满足这些要求：

1.  Ray 的部署将部署 API 与模型 API 清晰地分离。因此，Ray “标准化”了部署 API，并提供了将传入数据转换为模型所需格式的支持。参见示例 7-14。

2.  Ray 的部署使实现请求批处理变得容易。有关如何实现和部署接受批处理的 Ray Serve 部署、配置批处理大小以及在 Python 中查询模型的详细信息，请参阅 Ray 的[“批处理教程”指南](https://oreil.ly/K3up4)。

3.  如本章前面所述，部署支持允许指定其执行所需硬件资源（CPU/GPU）的配置。

4.  本章前面描述的部署组合允许轻松创建模型服务图，混合和匹配纯 Python 代码和现有部署。我们将在本章后面介绍部署组合的另一个示例。

5.  如本章前面所述，部署支持设置副本数量，从而轻松扩展部署。结合 Ray 的自动扩展和定义 HTTP 服务器数量的能力，微服务框架允许非常高效地扩展模型服务。

6.  正如我们所描述的，部署可以通过 HTTP 或直接 Python 暴露。后一种选项允许与任何所需的传输集成。

7.  如本章前面所述，部署的简单重新部署允许您更新模型，而无需重启 Ray 集群并中断利用模型服务的应用程序。

8.  如示例 7-12 所示，使用部署组合可以轻松实现任何部署策略。

正如我们在此所示，Ray 微服务框架是模型服务的坚实基础，满足了模型服务的所有主要要求。

你将在本章中学到的最后一件事是使用 Ray 微服务框架实现一种高级模型服务技术——[推测性模型服务](https://oreil.ly/KH8EZ)。

## 使用 Ray 微服务框架的推测性模型服务

推测性模型服务是[推测执行](https://oreil.ly/RRvzK)的一种应用。在这种优化技术中，计算机系统执行一项可能不需要的任务。工作是在知道是否实际需要之前完成的。这允许提前获得结果，因此如果确实需要它们，它们将没有延迟地可用。推测执行在模型服务中很重要，因为它为机器服务应用程序提供了以下功能：

**保证执行时间**

假设你有几个模型，其中最快的一个提供固定的执行时间，只要该时间大于最简单模型的执行时间，就可以为模型服务实现提供固定的执行时间上限。

**基于共识的模型服务**

假设你有几个模型，你可以以这样的方式实现模型服务：预测是大多数模型返回的那个。

**基于质量的模型服务**

假设你有一个允许你评估模型服务质量的指标，这种方法允许你选择质量最好的结果。

在这里，你将学习如何使用 Ray 的微服务框架实现基于共识的模型服务。

你在本章前面学习了如何使用三个模型实现红葡萄酒的质量评分：随机森林、梯度提升和 XGBoost。现在让我们尝试实现一个返回至少两个模型同意的结果的实现。基本实现如示例 7-15 所示。

#### 示例 7-15\. [基于共识的模型服务](https://oreil.ly/2RyYu)

```python
@serve.deployment(route_prefix="/speculative")
class Speculative:
    def __init__(self):
        self.rfhandle = RandomForestModel.get_handle(sync=False)
        self.xgboosthandle = XGBoostModel.get_handle(sync=False)
        self.grboosthandle = GRBoostModel.get_handle(sync=False)
    async def __call__(self, request):
        payload = await request.json()
        f1, f2, f3 = await asyncio.gather(self.rfhandle.serve.remote(payload),
                self.xgboosthandle.serve.remote(payload), 
                self.grboosthandle.serve.remote(payload))

        rfresurlt = ray.get(f1)['result']
        xgresurlt = ray.get(f2)['result']
        grresult = ray.get(f3)['result']
        ones = []
        zeros = []
        if rfresurlt == "1":
            ones.append("Random forest")
        else:
            zeros.append("Random forest")
        if xgresurlt == "1":
            ones.append("XGBoost")
        else:
            zeros.append("XGBoost")
        if grresult == "1":
            ones.append("Gradient boost")
        else:
            zeros.append("Gradient boost")
        if len(ones) >= 2:
            return {"result": "1", "methods": ones}
        else:
            return {"result": "0", "methods": zeros}
```

此部署的构造函数为实现各个模型的所有部署创建句柄。请注意，我们在这里创建的是异步句柄，允许每个部署并行执行。

`__call__` 方法获取负载并开始并行执行所有三个模型，然后等待所有模型完成——有关使用 `asyncio` 执行多个协程并并发运行它们的信息，请参阅 Hynek Schlawack 的[“在 asyncio 中等待”](https://oreil.ly/pKovE)。一旦你有了所有结果，你就实现共识计算并返回结果（以及投票给它的方法）。^(1)

# 结论




在本章中，你学习了 Ray 对微服务框架的实现，以及该框架如何用于模型服务。我们首先描述了基本的微服务部署及其扩展，这些扩展允许对部署的执行进行更好的控制、扩展和延伸。接着，我们展示了如何使用该框架实现模型服务的示例，分析了典型的模型服务需求，并展示了 Ray 如何满足这些需求。最后，你学习了如何实现一个高级模型服务示例——基于共识的模型服务，这使你能够提升单个模型服务方法的质量。蔡腾伟等人的文章《[在蚂蚁集团基于 Ray 构建高可用、可扩展的在线应用](https://oreil.ly/y9BuV)》展示了如何将此处描述的基本构建块整合到更复杂的实现中。

在下一章中，你将学习 Ray 中的工作流实现，以及如何使用工作流来自动化你的应用程序执行。

^(1) 你也可以为等待模型执行实现不同的策略。例如，你可以通过 `asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)` 使用至少一个模型的结果，或者通过 `asyncio.wait(tasks, interval)` 仅等待给定的时间间隔。

# 第 8 章 Ray 工作流

由 Carlos Andrade Costa 贡献

现实世界和现代应用在广泛领域中通常是多个相互依赖步骤的组合。例如，在 AI/ML 工作流中，训练工作负载需要多个步骤进行数据清洗、平衡和增强，而模型服务通常包括许多子任务以及与长期运行的业务流程的集成。工作流中的不同步骤可能依赖于多个上游，有时需要不同的扩展工具。

用于工作流管理的计算机库已有超过 25 年的历史，新的专注于 AI/ML 的工具不断涌现。工作流规范范围从图形用户界面到自定义格式、YAML（YAML Ain't Markup Language）和 XML（Extensible Markup Language），以及成熟编程语言中的库。在代码中指定工作流允许你使用通用编程工具，例如用于版本控制和协作的源代码管理。

在本章中，你将学习 Ray 工作流实现的基础知识以及一些简单的使用示例。

# 什么是 Ray 工作流？

*Ray 工作流*通过添加工作流原语扩展了 Ray Core，为与任务和参与者共享接口的程序化工作流执行提供支持。这允许你将 Ray 的核心原语用作工作流步骤的一部分。Ray 工作流旨在支持传统的 ML 和数据工作流（例如，数据预处理和训练）以及长期运行的业务工作流，包括模型服务集成。它利用 Ray 任务进行执行，以提供可扩展性和可靠性。Ray 的工作流原语大大减轻了将工作流逻辑嵌入应用程序步骤的负担。

# 它与其他解决方案有何不同？

与其他流行的工作流框架——例如 [Apache Airflow](https://oreil.ly/ZKymk)、[Kubeflow Pipelines](https://oreil.ly/dgEk7) 等——专注于工具集成和部署编排不同，Ray 工作流专注于支持程序化工作流的底层工作流原语。^(1) 这种程序化方法可以被视为比其他实现更低级别；这种低级别方法允许独特的工作流管理功能。

## 注意

Ray 工作流专注于将核心工作流原语嵌入 Ray Core 以启用丰富的程序化工作流，而不是支持工具集成和部署编排。

# Ray 工作流功能

在本节中，我们将介绍 Ray 工作流的主要功能，回顾核心原语，并查看它们在简单示例中的使用方式。

## 主要功能是什么？

Ray 工作流提供的主要功能包括以下内容：

持久性

通过添加虚拟参与者（参见 "虚拟参与者"），Ray 工作流为使用 Ray 动态任务图执行的步骤添加了持久性保证。

依赖管理

Ray 工作流利用 Ray 的运行时环境功能来快照工作流的代码依赖项。这使得随着代码的升级，能够管理工作流和虚拟参与者。

低延迟和可扩展性

通过利用 Ray 与 Plasma（共享内存存储）的零拷贝开销，Ray 工作流在启动任务时提供亚秒级开销。Ray 的可扩展性扩展到工作流，允许你创建包含数千个步骤的工作流。

## 注意

Ray 工作流使用任何 Ray 分布式库提供工作流步骤的持久执行，具有低延迟和动态依赖管理。

## 工作流原语

Ray 工作流提供核心原语来构建包含步骤和*虚拟参与者*的工作流。以下列表总结了 Ray 工作流中的核心原语和基本概念：

步骤

使用 `@workflow.step` 装饰器注解的函数。步骤在成功完成时执行一次，在失败时重试。步骤可用作其他步骤未来对象的参数。为确保可恢复性，步骤不支持 `ray.get` 和 `ray.wait` 调用。

对象

存储在 Ray 对象存储中的数据对象，对这些对象的引用被传入和返回自步骤。当最初从步骤返回时，对象会被检查点，并且可以通过 Ray 对象存储与其他工作流步骤共享。

工作流

使用 `@Workflow.run` 和 `Workflow.run_async` 创建的执行图。工作流执行启动后，会被记录到存储中以实现持久性，并且可以在任何有权访问存储的 Ray 集群上从故障中恢复。

工作流也可以是动态的，在运行时在子工作流中生成新步骤。工作流支持动态循环、嵌套和递归。你甚至可以通过从工作流步骤返回更多工作流步骤来动态地向你的工作流有向无环图（DAG）添加新步骤。

虚拟参与者

虚拟参与者类似于常规的 Ray 参与者，可以持有成员状态。主要区别在于虚拟参与者由持久存储支持，而不仅仅是进程内内存，后者在集群重启或工作节点故障时无法存活。

虚拟参与者管理长期运行的业务工作流。它们将状态保存到外部存储以实现持久性。它们还支持从方法调用启动子工作流，并接收外部触发的事件。

你可以使用虚拟参与者为原本无状态的工作流添加状态。

事件

工作流可以通过可插拔的事件监听器由计时器和外部事件触发。事件也可以用作步骤的参数，使步骤执行等待直到接收到事件。

# 使用基本工作流概念

工作流由各种原语构建，你将从学习如何使用步骤和对象开始。

## 工作流、步骤和对象

示例 8-1 展示了一个简单的 Hello World 工作流示例，演示了步骤、对象和工作流原语在简单情况下的工作方式。

### 示例 8-1. [Hello World 工作流](https://oreil.ly/4G4VW)



```
import ray
from ray import workflow
from typing import List

# 创建一个任意的 Ray 远程函数
@ray.remote
def hello():
    return "hello"

# 定义一个工作流步骤，将一个对象放入对象存储
@workflow.step
def words() -> List[ray.ObjectRef]:
    return [hello.remote(), ray.put("world")]

# 定义一个接收对象的步骤
@workflow.step
def concat(words: List[ray.ObjectRef]) -> str:
    return " ".join([ray.get(w) for w in words])

# 创建工作流
workflow.init("tmp/workflow_data")
output: "Workflow[int]" = concat.step(words.step())

# 运行工作流
assert output.run(workflow_id="workflow_1") == "hello world"
assert workflow.get_status("workflow_1") == workflow.WorkflowStatus.SUCCESSFUL
assert workflow.get_output("workflow_1") == "hello world"
```

与 Ray 任务和 Actor（在第 3 章和第 4 章中描述）类似，你可以使用与核心 Ray 相同的参数（`num_cpus`、`num_gpus` 和 `resources`）为步骤显式分配计算资源（例如，CPU 核心、GPU）。参见示例 8-2。

### 示例 8-2\. 为步骤添加资源

```
from ray import workflow
@workflow.step(num_gpus=1)
def train_model() -> Model:
    pass  # 此步骤被 Ray 分配了一个 GPU。

train_model.step().run()
```

## 动态工作流

除了具有预定义 DAG 的工作流外，Ray 还允许你根据工作流执行的当前状态以编程方式创建步骤：*动态工作流*。你可以使用这种类型的工作流，例如，来实现递归和更复杂的执行流程。一个简单的递归可以用递归阶乘程序来说明。示例 8-3 展示了如何在工作流中使用递归（请注意，这仅用于说明目的，存在其他性能更好的实现方式，无需使用 Ray Workflows）。

### 示例 8-3\. [动态创建工作流步骤](https://oreil.ly/3vtT5)

```
from ray import workflow

@workflow.step
def factorial(n: int) -> int:
    if n == 1:
        return 1
    else:
        return mult.step(n, factorial.step(n - 1))

@workflow.step
def mult(a: int, b: int) -> int:
    return a * b

# 通过创建 5 个步骤的递归来计算 5 的阶乘
factorial_workflow = factorial.step(5).run()
assert factorial_workflow.run() == 120
```

## 虚拟 Actor

*虚拟 Actor* 是由持久存储而非内存支持的 Ray Actor（参见第 4 章）；它们使用装饰器 `@virtual_actor` 创建。示例 8-4 展示了如何使用持久虚拟 Actor 来实现一个计数器。

### 示例 8-4\. [虚拟 Actor](https://oreil.ly/1lV4k)

```
from ray import workflow

@workflow.virtual_actor
class counter:
    def __init__(self):
        self.count = 0

    def incr(self):
        self.count += 1
        return self.count

workflow.init(storage="/tmp/workflows")

workflow1 = counter.get_or_create("counter_workflw")
assert c1.incr.run() == 1
assert c1.incr.run() == 2
```

> **警告**
>
> 因为虚拟 Actor 在每次执行步骤之前和之后都会检索和存储其状态，所以其状态必须是 JSON 可序列化的（以状态字典的形式），或者应该提供 `getstate` 和 `setstate` 方法，用于将 Actor 的状态转换为 JSON 可序列化的字典以及从 JSON 可序列化的字典转换回来。

# 现实世界中的工作流

让我们看看使用 Ray Workflows 创建和管理参考用例实现的常见步骤。

## 构建工作流

如前所述，你从实现单个工作流步骤开始，并使用 `@workflow.step` 注解声明它们。与 Ray 任务类似，步骤可以接收一个或多个输入，其中每个输入可以是一个特定值或一个 future——执行一个或多个先前工作流步骤的结果。工作流的返回类型是 `Workflow[T]`，是一个 future，其值在工作流执行完成后可用。示例 8-5 说明了这个过程。在这种情况下，步骤 `get_value1` 和 `get_value2` 返回的 future 被传递给 `sum` 步骤函数。

### 示例 8-5\. [实现工作流步骤](https://oreil.ly/Sl5bx)

```
from ray import workflow

@workflow.step
def sum(x: int, y: int, z: int) -> int:
    return x + y + z

@workflow.step
def get_value1() -> int:
    return 100

@workflow.step
def get_value2(x: int) -> int:
    return 10*x

sum_workflow = sum.step(get_val1.step(), get_val2.step(10), 100)

assert sum_workflow.run("sum_example") == 300
```

为了简化访问步骤执行结果和在步骤之间传递数据，Ray Workflows 允许你显式命名步骤。例如，你可以通过调用 `workflow.get_output(workflow_id, name="step_name")` 来检索步骤执行的结果，这将返回一个 `ObjectRef[T]`。如果你没有显式命名步骤，Ray 将自动生成一个格式为 `<`*`WORK⁠FLOW_ID`*`>​.<`*`MOD⁠ULE_NAME`*`>.<`*`FUNC_NAME`*`>` 的名称。

请注意，你可以对返回的引用调用 `ray.get`，这将阻塞直到工作流完成。例如，`ray.get(workflow.get_output("sum​_exam⁠ple")) == 100`。

步骤可以通过两种方式命名：

*   使用 `.options(name="step_name")`

*   使用装饰器 `@workflows.step(name=”step_name”)`

## 管理工作流

Ray Workflows 中的每个工作流都有一个唯一的 `workflow_id`。你可以在工作流启动时显式设置工作流 ID，使用 `.run(workflow_id="workflow_id")`。此选项同样适用于 `.run_async`。如果在调用 `.run` 和 `run_async` 时未提供 ID，则会生成一个随机 ID。

一旦创建，工作流可以处于以下状态：

运行中

当前正在集群中运行。

失败

因应用程序错误而失败。可以从失败的步骤恢复。

可恢复

因系统错误而失败，可以从失败的步骤恢复的工作流。

已取消

工作流已被取消。无法恢复，结果不可用。

成功

工作流已成功完成。

表 8-1 显示了管理 API 的摘要以及如何使用它们来单独或批量管理工作流。

### 表 8-1\. 工作流管理 API

| 单个工作流 | 操作 | 批量工作流 | 操作 |
| --- | --- | --- | --- |
| `.get_status(​work⁠flow_id=<>)` | 获取工作流的状态（运行中、可恢复、失败、已取消、成功） | `.list_all(​<`*`work⁠flow_state1`*`,` *`work⁠flow_state2`*`, …>)` | 列出处于所列状态的所有工作流 |
| `.resume(​work⁠flow_id=<>)` | 恢复一个工作流 | `.resume_all` | 恢复所有可恢复的工作流 |
| `.cancel(​work⁠flow_id=<>)` | 取消一个工作流 |  |  |
| `.delete(​work⁠flow_id=<>)` | 删除一个工作流 |  |  |

Ray Workflows 将工作流信息存储在你配置的存储位置。你可以在使用装饰器 `workflow.init(storage=<`*`path`*`>)` 创建工作流时配置位置，或者通过设置环境变量 `RAY_WORKFLOW_STORAGE`。

你可以使用常规/本地存储或使用兼容 S3 的 API 的分布式存储：

本地文件系统

可以是单节点（仅用于测试目的），也可以是通过集群中节点间的共享文件系统（例如，NFS 挂载）。位置作为绝对路径传递。

S3 后端

启用将工作流数据写入基于 S3 的后端，以便在生产环境中使用。

如果你未指定路径，Workflows 将使用默认位置：*/tmp/ray/work​flow_data*。

> **警告**
>
> 如果未指定存储数据位置，工作流数据将保存在本地，并且仅适用于单节点 Ray 集群。



Ray Workflows 的依赖项正在积极开发中。一旦该功能可用，它将允许 Ray 在工作流提交时，将完整的运行时环境记录到存储中。通过跟踪此信息，Ray 可以确保工作流能够在不同的集群上运行。

## 构建动态工作流

如前所述，你可以通过基于给定步骤的当前状态创建步骤来动态创建工作流。当创建这样的步骤时，它会被插入到原始工作流 DAG 中。示例 8-6 展示了如何使用动态工作流来计算斐波那契数列。

### 示例 8-6\. [动态工作流](https://oreil.ly/zaIwk)

```python
from ray import workflow

@workflow.step
def add(a: int, b: int) -> int:
    return a + b

@workflow.step
def fib(n: int) -> int:
    if n <= 1:
        return n
    return add.step(fib.step(n - 1), fib.step(n - 2))

assert fib.step(10).run() == 55
```

## 构建带条件步骤的工作流

带条件步骤的工作流是许多用例的核心。示例 8-7 展示了一个实现行程预订的工作流的简化场景。

### 示例 8-7\. [行程预订示例](https://oreil.ly/i7jro)

```python
from ray import workflow

@workflow.step
def book_flight(...) -> Flight: ...

@workflow.step
def book_hotel(...) -> Hotel: ...

@workflow.step
def finalize_or_cancel(
    flights: List[Flight],
    hotels: List[Hotel]) -> Receipt: ...

@workflow.step
def book_trip(origin: str, dest: str, dates) ->
        "Workflow[Receipt]":
    # 注意，工作流引擎在父步骤返回之前不会开始执行子工作流。
    # 这避免了步骤重叠并确保了可恢复性。
    f1: Workflow = book_flight.step(origin, dest, dates[0])
    f2: Workflow = book_flight.step(dest, origin, dates[1])
    hotel: Workflow = book_hotel.step(dest, dates)
    return finalize_or_cancel.step([f1, f2], [hotel])

fut = book_trip.step("OAK", "SAN", ["6/12", "7/5"])
fut.run()  # 返回 Receipt(...)
```

## 处理异常

你可以选择让 Ray 以两种方式之一处理异常：

*   自动重试，直到达到最大重试次数

*   捕获并处理异常

你可以在步骤装饰器中或通过 `.options` 进行配置。你分别指定这两种技术的设置，如下所示：

`max_retries`

步骤失败时会重试，直到达到 `max_retries`。`max_retries` 默认值为 `3`。

`catch_exceptions`

当设置为 `True` 时，此选项会将函数的返回值转换为 `Tuple[Optional[T], Optional[Exception]]`。

你也可以将这些传递给 `workflow.step` 装饰器。

示例 8-8 说明了使用这些选项进行异常处理。

### 示例 8-8\. [异常处理](https://oreil.ly/Itn5V)

```python
from ray import workflow
@workflow.step
def random_failure() -> str:
    if random.random() > 0.95:
        raise RuntimeError("Found failure")
    return "OK"

# 运行 5 次后放弃
s1 = faulty_function.options(max_retries=5).step()
s1.run()

@workflow.step
def handle_errors(result: Tuple[str, Exception]):
    # 成功时将异常字段设置为 NONE
    err = result[1]
    if err:
        return "There was an error: {}".format(err)
    else:
        return "OK"

# `handle_errors` 接收一个 (result, exception) 元组。
s2 = faulty_function.options(catch_exceptions=True).step()
handle_errors.step(s2).run()
```

## 处理持久性保证

Ray Workflows 确保一旦步骤成功，它将永远不会被重新执行。为了强制执行此保证，Ray Workflows 将步骤结果记录到持久存储中，确保先前成功步骤的结果在后续步骤中使用时不会改变。

Ray 的工作流超越了在集群或单个应用程序内重试的持久性。工作流实现了一个基于两种状态的故障模型：

集群故障

如果集群发生故障，任何在该集群上运行的工作流都会被设置为 `RESUMABLE` 状态。处于 `RESUMABLE` 状态的工作流可以在不同的集群上恢复。这可以通过 `ray.workflow.resume.all` 完成，它将恢复所有可恢复的工作流作业。

驱动程序故障

工作流将转换为失败状态，一旦问题解决，它可以从失败的步骤恢复。

## 警告

在撰写本文时，工作流可恢复性是一个 Beta API，在稳定之前可能会发生变化。

你可以使用持久性保证来创建包含具有副作用的步骤的幂等工作流。这是必要的，因为一个步骤可能在输出被记录之前失败。示例 8-9 展示了如何使用持久性保证使工作流幂等。

### 示例 8-9\. [幂等工作流](https://oreil.ly/wmmp1)

```python
from ray import workflow

@workflow.step
def generate_id() -> str:
   # 生成一个唯一的幂等性令牌。
   return uuid.uuid4().hex

@workflow.step
def book_flight_idempotent(request_id: str) -> FlightTicket:
   if service.has_ticket(request_id):
       # 检索先前创建的票。
       return service.get_ticket(request_id)
   return service.book_flight(request_id)

# 安全：book_flight 被编写为幂等的
request_id = generate_id.step()
book_flight_idempotent.step(request_id).run()
```

## 使用虚拟 actor 扩展动态工作流

如前所述的虚拟 actor 也允许从其每个方法调用子工作流。

当你创建一个虚拟 actor 时，Ray 会将其初始状态和类定义存储在持久存储中。由于工作流名称在 actor 的定义中使用，Ray 会将其存储在持久存储中。当 actor 的方法创建新步骤时，它们会动态附加到工作流并执行。在这种情况下，步骤定义及其结果都存储在 actor 的状态中。要检索 actor，你可以使用装饰器 `.get_actor(workflow_id="workflow_id")`。

你也可以将工作流定义为只读的。因为它们不需要记录，所以开销更小。此外，由于它们不会与 actor 中的变更方法产生冲突问题，Ray 可以并发执行它们。

示例 8-10 展示了如何使用虚拟 actor 来管理工作流中的状态。

### 示例 8-10\. [使用虚拟 actor 管理工作流](https://oreil.ly/zTWOk)

```python
from ray import workflow
import ray

@workflow.virtual_actor
class Counter:
    def __init__(self, init_val):
        self._val = init_val

    def incr(self, val=1):
        self._val += val
        print(self._val)

    @workflow.virtual_actor.readonly
    def value(self):
        return self._val

workflow.init()

# 初始化一个 id="my_counter" 的 Counter actor。
counter = Counter.get_or_create("my_counter", 0)

# 与工作流步骤类似，actor 方法支持：
# - `run()`，将返回值
# - `run_async()`，将返回一个 ObjectRef
counter.incr.run(10)
assert counter.value.run() == 10

# 非阻塞执行。
counter.incr.run_async(10)
counter.incr.run(10)
assert 30 == ray.get(counter.value.run_async())
```

虚拟 actor 也可以创建涉及虚拟 actor 中其他方法或在 actor 类外部定义的步骤的子工作流。这意味着可以在方法内部启动工作流或将其传递给另一个方法。参见 示例 8-11。

### 示例 8-11\. [使用子工作流](https://oreil.ly/exFyJ)



# Ray Workflows 虚拟 Actor 与集成

## 虚拟 Actor 示例

```python
from ray import workflow
import ray

@workflow.step
def double(s):
    return 2 * s

@workflow.virtual_actor
class Actor:
    def __init__(self):
        self.val = 1

    def double(self, update):
        step = double.step(self.val)
        if not update:
            # Inside the method, a workflow can be launched
            return step
        else:
            # Workflow can also be passed to another method
            return self.update.step(step)

    def update(self, v):
        self.val = v
        return self.val

handler = Actor.get_or_create("actor")
assert handler.double.run(False) == 2
assert handler.double.run(False) == 2
assert handler.double.run(True) == 2
assert handler.double.run(True) == 4
```

虚拟 Actor 也可用于在多个工作流（甚至运行在不同 Ray 集群上）之间共享数据。例如，虚拟 Actor 可用于存储机器学习模型（如 Python scikit-learn 管道）中的拟合参数。示例 8-12 展示了一个简单的两阶段管道，由一个标准缩放器后接一个决策树分类器组成。每个阶段都实现为一个工作流步骤，直接调用在类 `estimator_virtual_actor` 中定义的虚拟 Actor 实例。其成员估计器使用 `getstate` 和 `setstate` 方法将其状态转换为 JSON 可序列化的字典，以及从该字典转换回来。当输入元组的第三个输入参数指定为 `'fit'` 时，管道被训练；当该参数指定为 `'predict'` 时，管道用于预测。

要训练管道，工作流执行将 `training_tuple` 提交给标准缩放器，其输出随后通过分类模型进行训练：

```python
training_tuple = (X_train, y_train, 'fit')
classification.step(scaling.step(training_tuple, 'standardscalar'),
                    'decisiontree').run('training_pipeline')
```

要使用训练好的管道进行预测，工作流执行将 `predict_tuple` 提交给相同的步骤链，尽管其 `'predict'` 参数会调用虚拟 Actor 中的 `predict` 函数。预测结果作为另一个元组返回，其中包含在 `pred_y` 中找到的标签：

```python
predict_tuple = (X_test, y_test, 'predict')
(X, pred_y, mode) = classification.step(scaling.step(predict_tuple,
  'standardscalar'),'decisiontree').run('prediction_pipeline')
```

工作流虚拟 Actor 的强大之处在于使训练好的模型可供另一个 Ray 集群使用。此外，由虚拟 Actor 支持的机器学习工作流可以增量更新其状态，例如重新计算时间序列特征。这使得实现有状态的时间序列分析（包括预测、预报和异常检测）变得更加容易。

### 示例 8-12. [机器学习工作流](https://oreil.ly/mQBVn)

```python
import ray
from ray import workflow

import pandas as pd
import numpy as np
from sklearn import base
from sklearn.base import BaseEstimator
from sklearn.preprocessing import StandardScaler
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split

ray.init(address='auto')
workflow.init()

@ray.workflow.virtual_actor
class estimator_virtual_actor():
    def __init__(self, estimator: BaseEstimator):
        if estimator is not None:
            self.estimator = estimator

    def fit(self, inputtuple):
        (X, y, mode)= inputtuple
        if base.is_classifier(self.estimator) or base.is_regressor(self.estimator):
            self.estimator.fit(X, y)
            return X, y, mode
        else:
            X = self.estimator.fit_transform(X)
            return X, y, mode

    @workflow.virtual_actor.readonly
    def predict(self, inputtuple):
        (X, y, mode) = inputtuple
        if base.is_classifier(self.estimator) or base.is_regressor(self.estimator):
            pred_y = self.estimator.predict(X)
            return X, pred_y, mode
        else:
            X = self.estimator.transform(X)
            return X, y, mode

    def run_workflow_step(self, inputtuple):
        (X, y, mode) = inputtuple
        if mode == 'fit':
            return self.fit(inputtuple)
        elif mode == 'predict':
            return self.predict(inputtuple)

    def __getstate__(self):
        return self.estimator

    def __setstate__(self, estimator):
        self.estimator = estimator

## Prepare the data
X = pd.DataFrame(np.random.randint(0,100,size=(10000, 4)), columns=list('ABCD'))
y = pd.DataFrame(np.random.randint(0,2,size=(10000, 1)), columns=['Label'])

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

@workflow.step
def scaling(inputtuple, name):
    va = estimator_virtual_actor.get_or_create(name, StandardScaler())
    outputtuple = va.run_workflow_step.run_async(inputtuple)
    return outputtuple

@workflow.step
def classification(inputtuple, name):
    va = estimator_virtual_actor.get_or_create(name,
                                               DecisionTreeClassifier(max_depth=3))
    outputtuple = va.run_workflow_step.run_async(inputtuple)
    return outputtuple

training_tuple = (X_train, y_train, 'fit')
classification.step(scaling.step(training_tuple, 'standardscalar'), 'decisiontree').
                    run('training_pipeline')

predict_tuple = (X_test, y_test, 'predict')
(X, pred_y, mode) = classification.step(scaling.step(predict_tuple,
  'standardscalar'),'decisiontree').run('prediction_pipeline')
assert pred_y.shape[0] == 2000
```

长时间运行的工作流在用作子工作流时需要特别注意，因为子工作流在运行时会阻塞未来的 Actor 调用。为了正确处理长时间运行的工作流，建议使用 Workflows API 来监控执行，并使用确定性名称运行单独的工作流。这种方法可以防止在发生故障时启动重复的工作流。

> **警告**
>
> 子工作流会阻塞未来的 Actor 方法调用。不建议将长时间运行的工作流作为虚拟 Actor 的子工作流运行。

示例 8-13 展示了如何运行长时间运行的工作流而不阻塞。

### 示例 8-13. [非阻塞工作流](https://oreil.ly/eRs6K)

```python
from ray import workflow
import ray

@workflow.virtual_actor
class ShoppingCart:
    ...
    # Check status via ``self.shipment_workflow_id`` for avoid blocking
    def do_checkout():
        # Deterministically generate a workflow ID for idempotency.
        self.shipment_workflow_id = "ship_{}".format(self.order_id)
        # Run shipping workflow as a separate async workflow.
        ship_items.step(self.items).run_async(
            workflow_id=self.shipment_workflow_id)
```

## 将工作流与其他 Ray 原语集成

Ray 工作流可以与 Ray 的核心原语一起使用。这里我们将描述一些常见场景，其中 Workflows API 与常见的 Ray 程序集成。将工作流与任务和 Actor 集成时，主要有两种场景：

*   从 Ray 任务或 Actor 内部运行工作流

*   在工作流步骤中使用 Ray 任务或 Actor

另一个常见情况是在工作流的步骤之间传递对象引用。Ray 对象引用可以作为参数传递，并从任何工作流步骤返回，如示例 8-14 所示。

### 示例 8-14. [使用对象引用](https://oreil.ly/NaZs2)

```python
from ray import workflow

@ray.remote
def do_add(a, b):
    return a + b

@workflow.step
def add(a, b):
    return do_add.remote(a, b)

add.step(ray.put(10), ray.put(20)).run() == 30
```

为了确保可恢复性，Ray Workflows 会将内容记录到持久存储中。值得庆幸的是，当传递给多个步骤时，Ray 不会对对象进行多次检查点。

> **警告**
>
> Ray Actor 句柄不能在步骤之间传递。



在将参与者和任务与工作流集成时，另一个需要考虑的问题是处理嵌套参数。如前所述，工作流输出在传递给步骤时会被完全解析，这是一种保证在执行当前步骤之前，其所有祖先步骤都已执行的机制。示例 8-15 展示了这一行为。

### 示例 8-15\. [使用输出参数](https://oreil.ly/RiOl3)

```python
import ray
from ray import workflow
from typing import List

@workflow.step
def add(values: List[int]) -> int:
    return sum(values)

@workflow.step
def get_val() -> int:
    return 10

ret = add.step([get_val.step() for _ in range(3)])
assert ret.run() == 30
```

## 触发工作流（连接到事件）

工作流拥有一个可插拔的事件系统，允许外部事件触发工作流。该框架提供了一个高效的内置等待机制，并保证事件传递的精确一次语义。这意味着用户无需基于正在运行的工作流步骤来实现触发机制以响应事件。与工作流的其他部分一样，为了容错，事件在发生时会被检查点记录。

工作流*事件*可以被视为一种工作流步骤，仅在事件发生时才完成。装饰器 `.wait_for_event` 用于创建事件步骤。

示例 8-16 展示了一个在 90 秒后完成并触发外部工作流执行的工作流步骤。

### 示例 8-16\. [使用事件](https://oreil.ly/7hwaG)

```python
from ray import workflow
import time

# 创建一个在 60 秒后完成的事件。
event1_step = workflow.wait_for_event(
    workflow.event_listener.TimerListener, time.time() + 60)

# 创建另一个在 30 秒后完成的事件。
event2_step = workflow.wait_for_event(
    workflow.event_listener.TimerListener, time.time() + 30)

@workflow.step
def gather(*args):
    return args;

# gather 将在 60 秒后运行，此时 event1 和 event2 都已完成。
gather.step(event1_step, event2_step).run()
```

事件也支持通过继承 `EventListener` 接口来创建自定义监听器，如示例 8-17 所示。

### 示例 8-17\. [自定义事件监听器](https://oreil.ly/3j532)

```python
from ray import workflow
class EventListener:
    def __init__(self):
        """可选的构造函数。只有无参数的构造函数会被调用。"""
        pass

    async def poll_for_event(self, *args, **kwargs) -> Event:
        """应仅在接收到事件时返回。"""
        raise NotImplementedError

    async def event_checkpointed(self, event: Event) -> None:
        """可选。在事件被检查点记录且可以安全提交事务后调用。"""
        pass
```

## 使用工作流元数据

工作流执行的一个重要需求是可观测性。通常，你不仅希望看到工作流执行结果，还希望获取有关内部状态的信息（例如，执行所采取的路径、其性能以及变量的值）。Ray 的[工作流元数据](https://oreil.ly/kgiX2)为一些标准和用户定义的元数据选项提供了支持。标准元数据分为工作流级别元数据：

`status`

工作流状态，可以是 `RUNNING`、`FAILED`、`RESUMABLE`、`CANCELED` 或 `SUCCESSFUL` 之一

`user_metadata`

用户通过 `workflow.run` 提供的自定义元数据的 Python 字典

`stats`

工作流运行统计信息，包括工作流开始时间和结束时间

以及步骤级别元数据：

`name`

步骤的名称，由用户通过 `step.options` 提供或由系统生成

`step_options`

步骤的选项，由用户通过 `step.options` 提供或使用系统默认值

`user_metadata`

用户通过 `step.options` 提供的自定义元数据的 Python 字典

`stats`

步骤的运行统计信息，包括步骤开始时间和结束时间

Ray Workflows 提供了一个简单的 API 来获取标准元数据：

```python
workflow.get_metadata(workflow_id)
```

你也可以获取有关工作流和特定步骤的元数据：

```python
workflow.get_metadata(workflow_id, name=<step name>)
```

这两个版本的 API 都返回一个字典，其中包含工作流本身或单个步骤的所有元数据。

除了标准元数据，你还可以添加自定义元数据，以捕获工作流或特定步骤中感兴趣的参数：

*   工作流级别元数据可以通过 `.run(metadata=metadata)` 添加。

*   步骤级别元数据可以通过 `.options(metadata=metadata)` 或在装饰器 `@workflow.step(metadata=metadata)` 中添加。

最后，你可以从虚拟参与者执行中公开元数据，也可以检索工作流/步骤元数据以控制执行。

## 提示

你添加到 Ray 指标中的指标会作为 Prometheus 指标公开，就像 Ray 的内置指标一样。

请注意，`get_metadata` 在调用时返回一个即时结果，这意味着结果中并非所有字段都可能可用。

# 总结

在本章中，你学习了 Ray Workflows 如何为 Ray 添加工作流原语，允许你创建具有丰富工作流管理支持的动态管道。Ray Workflows 允许你创建涉及多个步骤的常见管道，例如数据预处理、训练和长时间运行的业务工作流。借助 Ray，通过与 Ray 任务和参与者共享接口，可编程的工作流执行引擎成为可能。此功能可以大大减轻编排工作流并将工作流逻辑嵌入应用程序步骤的负担。

话虽如此，请注意 Ray 远程函数（参见第 3 章）提供了基于参数可用性的基本执行排序和分叉/合并能力。因此，对于一些简单的用例，使用 Ray Workflows 可能显得有些大材小用，但如果你需要执行可靠性、可重启性、可编程控制和元数据管理（你通常需要这些），Ray Workflows 是首选的实现方法。

^(1) 该方法最初由 [Cadence 工作流](https://oreil.ly/UNfII)引入。Cadence 包含一个编程框架（或客户端库），它提供了其文档所称的“故障无关”有状态编程模型，允许开发者以编写普通代码的方式创建工作流。

# 第 9 章\. Ray 的高级数据处理

尽管数据生态系统发展迅速，或者也许正因为如此，你最终可能需要使用多种工具作为数据管道的一部分。Ray Datasets 允许在数据和 ML 生态系统中的工具之间共享数据。这使你无需复制或移动数据即可切换工具。Ray Datasets 支持 Spark、Modin、Dask 和 Mars，也可以与 TensorFlow 等 ML 工具一起使用。你还可以将 Arrow 与 Ray 一起使用，以允许更多工具在 Datasets 之上工作，例如 R 甚至 MATLAB。Ray Datasets 作为你 ML 管道所有步骤的通用格式，简化了遗留管道。

归根结底是：你可以在多个工具中使用相同的数据集，而无需担心细节。在内部，许多这些工具都有自己的格式，但 Ray 和 Arrow 透明地管理转换。

除了简化你对不同工具的使用外，Ray 还为 Datasets 提供了不断增长的内置操作集合。这些内置操作正在积极开发中，其功能完整性并非旨在与构建在 Ray 之上的数据工具相媲美。

## 提示

如“Ray 对象”中所述，Ray Datasets 的默认行为可能与你预期的不同。你可以通过在 `ray.init` 中设置 `enable_object_reconstruction=True` 来启用对象恢复，以使 Ray Datasets 更具弹性。



Ray 数据集仍是一个活跃发展的领域，包括在次要版本之间进行大量功能添加，并且在您阅读本章时可能会添加更多功能。无论如何，分区和多工具互操作性的基本原则将保持不变。

# 创建和保存 Ray 数据集

正如您在示例 2-9 中所见，您可以通过调用 `ray.data.from_items` 从本地集合创建数据集。然而，本地集合自然限制了您可以处理的数据范围，因此 Ray 支持许多其他选项。

Ray 使用 [Arrow](https://oreil.ly/GY0at) 将外部数据加载到数据集中，这些数据集支持多种文件格式和文件系统。目前支持的格式包括 CSV、JSON、Parquet、NumPy、文本和原始二进制文件。加载数据的函数遵循 `read_[format]` 模式，并位于 `ray.data` 模块中，如示例 9-1 所示。

### 示例 9-1\. [加载本地数据](https://oreil.ly/HP05n)

```
ds = ray.data.read_csv(
    "2021",
    partition_filter=None # Since the file doesn't end in .csv
)
```

加载时，您可以指定目标 `parallelism`，但 Ray 可能会受到正在加载的文件数量的限制。为您的目标并行度选择一个合适的值很复杂，取决于许多因素。您需要确保您的数据可以轻松放入内存，并利用集群中的所有机器，同时不要选择一个过高的数字，以至于启动单个任务的开销超过了收益。通常，并行度导致分片大小在数百兆字节到数十吉字节之间通常被认为是最佳点。

## 提示

如果您希望自定义 Arrow 加载数据的方式，可以通过 `arrow_open_stream_args` 参数向 Arrow 传递额外的参数，例如 `compression` 或 `buffer_size`。

Arrow 内置了对 S3、HDFS 和常规文件系统的原生（快速）支持。Ray 会根据路径自动选择正确的内置文件系统驱动程序。

## 警告

从本地文件系统加载时，在分布式模式下运行时，您需要确保文件在所有工作节点上都可用。

Arrow，以及扩展的 Ray，也使用 [`fsspec`](https://oreil.ly/Tz32F)，它支持更广泛的文件系统，包括 HTTPS（当安装了 aiohttp 时）。与“内置”文件系统不同，您需要手动指定文件系统，如示例 9-2 所示。

### 示例 9-2\. [通过 HTTPS 加载数据](https://oreil.ly/HP05n)

```
fs = fsspec.filesystem('https')
ds = ray.data.read_csv(
    "https://https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    filesystem=fs,
    partition_filter=None # Since the file doesn't end in .csv
)
```

## 警告

目前，协议被错误地剥离了，因此您需要将其输入两次。例如，从 HTTPS 网站加载数据时，您需要从 `https://https://[someurlhere].com` 加载。

Ray 能够以它能读取的所有格式写入数据。写入函数与读取函数类似，遵循 `write_[format]` 模式。读取路径和写入路径之间存在一些细微差别。写入路径不接受 `parallelism` 参数，而是始终以输入数据集的并行度进行写入：

```
word_count.write_csv("s3://ray-demo/wc")
```

如果 Ray 对您所需的格式或文件系统没有 I/O 支持，您应该检查 Ray 支持的其他工具中是否有支持的。然后，如下一节所述，您可以在所需工具之间转换数据集。

# 将 Ray 数据集与不同工具一起使用

Ray 内置了工具，用于在运行在 Ray 上的各种数据工具之间共享数据。这些工具中的大多数都有自己内部的数据表示，但 Ray 会根据需要处理数据的转换。在您首次将数据集与 Spark 或 Dask 一起使用之前，您需要运行一些设置代码，以便它们将执行委托给 Ray，如示例 9-3 和 9-4 所示。

### 示例 9-3\. [在 Ray 上设置 Dask](https://oreil.ly/HP05n)

```
from ray.util.dask import enable_dask_on_ray, disable_dask_on_ray
enable_dask_on_ray() # Routes all Dask calls through the Ray scheduler
```

### 示例 9-4\. [在 Spark 上设置 Dask](https://oreil.ly/HP05n)

```
import raydp
spark = raydp.init_spark(
    app_name = "sleepy",
    num_executors = 2,
    executor_cores = 1,
    executor_memory = "2GB"
)
```

与读取和加载数据集的函数类似，转换到 Ray 的函数定义在 `ray.data` 模块上，并遵循 `from_[x]` 模式，其中 `[x]` 是工具名称。与写入数据类似，我们使用定义在数据集上的 `to_[x]` 函数将数据集转换为工具，其中 `[x]` 是工具名称。示例 9-5 展示了如何使用此模式将 Ray 数据集转换为 Dask DataFrame。

## 注意

数据集不使用 Ray 的运行时环境来处理依赖项，因此您必须在工作节点镜像中安装所需的工具；请参阅附录 B。对于 Spark 来说这更复杂，因为它需要 Java 虚拟机 (JVM) 和其他非 Python 组件。

### 示例 9-5\. [Dask 中的 Ray 数据集](https://oreil.ly/HP05n)

```
dask_df = ds.to_dask()
```

您不仅限于 Ray 内置的工具。如果您有一个支持 Arrow 的新工具，并且您正在使用 [Arrow 支持的类型](https://oreil.ly/qNbFA)，`to_arrow_refs` 会为您提供数据集的零拷贝 Arrow 表示。然后，您可以将此 Ray Arrow 对象列表传递给您的工具，无论是用于模型训练还是任何其他目的。您将在“使用内置 Ray 数据集操作”中了解更多相关信息。

许多工具和语言都可以通过 Arrow 和 Ray 连接，包括：

*   [Apache Spark](https://oreil.ly/o2m4s)

*   [Dask](https://oreil.ly/tqbJY)

*   [Apache Parquet](https://oreil.ly/Mj0N8)

*   [Modin](https://oreil.ly/uSMt5)

*   [pandas](https://oreil.ly/oX5FO)

*   [TensorFlow](https://oreil.ly/7sweI)

*   [R](https://oreil.ly/41btG)

*   [JSON](https://oreil.ly/shYH5)

*   [MATLAB](https://oreil.ly/tqqR2)

## 提示

Dask 和 Spark 都有非 DataFrame 集合——bags、数组和弹性分布式数据集 (RDD)——这些无法通过这些 API 进行转换。

# 在 Ray 数据集上使用工具

本节假设您对将与 Ray 一起使用的数据处理工具有很好的理解——无论是 pandas 还是 Spark。Pandas 非常适合扩展 Python 分析的用户，而 Spark 非常适合连接大数据工具的用户。如果您不熟悉 pandas API，您应该查看 Wes McKinney (O'Reilly) 的 [*Python for Data Analysis*](https://oreil.ly/IoSNu)。新的 Spark 用户应该查看 Jules Damji 等人 (O'Reilly) 的 [*Learning Spark*](https://oreil.ly/wmypt)。如果您想深入了解，Holden 推荐 Holden 和 Rachel Warren (O'Reilly) 的 [*High Performance Spark*](https://oreil.ly/lyZ99)。^(1)

## 使用 Dask 实现类似 pandas 的 DataFrame

Ray 上的 [Dask](https://oreil.ly/ylNqR) 是为机器学习准备数据或扩展现有 pandas 代码的绝佳选择。许多最初的 Dask 开发人员也参与过 pandas 的开发，从而形成了一个相对可靠的分布式 pandas 接口。

## 注意

本节部分内容基于 [*Scaling Python with Dask*](https://oreil.ly/Fk0I6) 中的 DataFrame 章节。



Dask on Ray 利用了 Ray 的节点/容器共享内存存储来存放数据，这在执行广播连接等操作时尤为重要；在 Dask 中，相同的数据需要在每个工作进程中存储一份。^(2) 然而，在 Ray 中，数据只需在每个节点或容器中存储一次。

> **警告**
>
> 与 Ray 不同，Dask 通常是惰性求值的，这意味着它不会在被迫之前计算数据。这可能会使调试变得困难，因为错误可能出现在距离其根本原因好几行之外的地方。

Dask DataFrame 的大部分分布式组件使用三个核心构建块：`map_partitions`、`reduction` 和 `rolling`。你通常不需要直接调用这些函数；相反，你会使用更高级的 API，但理解它们及其工作方式对于理解 Dask 的工作原理至关重要。`shuffle` 是分布式 DataFrame 用于重组数据的关键构建块。与其他构建块不同，你可能更频繁地直接使用它，因为 Dask 无法抽象掉分区。

# 索引

对 DataFrame 进行索引是 pandas 的强大功能之一，但在像 Dask 这样的分布式系统中会有一些限制。由于 Dask 默认不跟踪每个分区的大小，因此不支持按行进行位置索引。你可以使用按列的位置索引，以及按列或行的标签索引。

索引常用于过滤数据，只保留你需要的组件。我们在旧金山 COVID-19 数据中就是这样做的，只查看所有疫苗接种状态人群的病例率，如 示例 9-6 所示。

### 示例 9-6\. [Dask DataFrame 索引](https://oreil.ly/IJaQ2)

```python
mini_sf_covid_df = sf_covid_df[ sf_covid_df['vaccination_status'] == 
  'All'][['specimen_collection_date', 'new_cases']]
```

如果你确实需要按行进行位置索引，你可以通过计算每个分区的大小并使用它来选择所需的分区子集来实现自己的索引。这非常低效，因此 Dask 避免直接实现，以便你在执行此操作前做出有意识的选择。

## Shuffle

如前一章所述，shuffle 的开销很大。其开销大的主要原因是网络速度相对较慢（与从内存读取数据相比）以及序列化开销。这些成本随着被 shuffle 的数据量增加而增加，因此 Dask 有技术来减少被 shuffle 的数据量。这些技术依赖于某些数据属性或正在执行的操作。

> **注意**
>
> 虽然理解 shuffle 对性能很重要，但如果你的代码运行良好，可以随意跳过本节。

### 滚动窗口和 `map_overlap`

一种可能触发 shuffle 需求的情况是滚动窗口，在分区的边缘，你的函数需要来自其邻居的一些记录。Dask DataFrame 有一个特殊的 `map_overlap` 函数，你可以在其中指定一个 *向后看* 窗口（也称为 *前瞻* 窗口）和一个 *向前看* 窗口（也称为 *回溯* 窗口）的行数来传输（可以是整数或时间增量）。利用这一点的最简单例子是滚动平均值，如 示例 9-7 所示。

#### 示例 9-7\. [Dask DataFrame 滚动平均值](https://oreil.ly/IJaQ2)

```python
def process_overlapped(df):
     df.rolling('5D').mean()
rolling_avg = partitioned_df.map_overlap(process_overlapped, pd.Timedelta('5D'), 0)
```

使用 `map_overlap` 允许 Dask 只传输所需的数据。为了使此实现正确工作，你的最小分区大小需要大于最大的窗口。

> **警告**
>
> Dask 的滚动窗口不会跨越多个分区。如果你的 DataFrame 的分区方式使得向后看或向前看的窗口大于邻居分区的长度，结果要么会失败，要么会不正确。Dask 会验证时间增量的向后看窗口，但不会对回溯或整数的向后看窗口进行此类检查。

### 聚合

聚合是另一种可以减少需要通过网络传输的数据量的特殊情况。聚合是合并记录的函数。如果你来自 map/reduce 或 Spark 背景，`reduceByKey` 是经典的聚合。聚合可以是 *按键* 聚合，也可以是整个 DataFrame 的全局聚合。

要按键聚合，你首先需要使用代表键的列或用于聚合的键函数调用 `groupby`。例如，调用 `df.groupby("PostCode")` 按邮政编码对 DataFrame 进行分组，或者调用 `df.groupby(["PostCode", "SicCodes"])` 使用列的组合进行分组。在功能上，许多相同的 pandas 聚合函数都可用，但 Dask 中聚合的性能与本地 pandas DataFrame 非常不同。

> **提示**
>
> 如果你按分区键进行聚合，Dask 可以在不需要 shuffle 的情况下计算聚合。

加速聚合的第一种方法是减少你正在聚合的列，因为处理最快的数据是没有数据。最后，在可能的情况下，同时执行多个聚合可以减少相同数据需要被 shuffle 的次数。因此，如果你需要计算平均值和最大值，你应该同时计算两者，如 示例 9-8 所示。

#### 示例 9-8\. [同时计算 Dask DataFrame 的最大值和平均值](https://oreil.ly/IJaQ2)

```python
dask.compute(
    raw_grouped[["new_cases"]].max(),
    raw_grouped[["new_cases"]].mean())
```

对于像 Dask 这样的分布式系统，如果一个聚合可以部分计算然后合并，你可能可以在 shuffle 之前合并一些记录。并非所有的部分聚合都是平等的。部分聚合重要的是在合并具有相同键的值时减少的数据量，与原始多个值所使用的存储空间相比。

最有效的聚合无论记录数量多少，都占用次线性空间。其中一些可以占用常数空间，例如 `sum`、`count`、`first`、`minimum`、`maximum`、`mean` 和 `standard deviation`。更复杂的任务，如分位数和不同计数，也有次线性近似选项。这些近似选项可能很棒，因为精确答案可能需要线性增长的存储空间。

一些聚合函数在增长上不是次线性的，但“倾向于”或“可能”不会增长太快。计算不同值就属于这一类，但如果你的所有值都是唯一的，则没有节省空间。

要利用高效的聚合，你需要使用 Dask 的内置聚合，或者使用 Dask 的聚合类编写自己的聚合。只要可能，就使用内置的。内置的不仅需要更少的努力，而且通常更快。并非所有的 pandas 聚合都在 Dask 中直接支持，因此有时你唯一的选择是编写自己的聚合。

如果你选择编写自己的聚合，你需要定义三个函数：`chunk` 用于处理每个组-分区/块，`agg` 用于合并分区之间 `chunk` 的结果，以及（可选的）`finalize` 用于获取 `agg` 的结果并产生最终值。

理解如何使用部分聚合的最快方法是查看一个使用所有三个函数的示例。使用 示例 9-9 中的加权平均值可以帮助你思考每个函数需要什么。第一个函数需要计算加权值和权重。`agg` 函数通过对元组的每一部分求和来合并这些值。最后，`finalize` 函数将总和除以权重。

#### 示例 9-9\. [Dask 自定义聚合](https://oreil.ly/IJaQ2)



# 编写自定义加权平均值，我们得到的是一个包含多列的 DataFrameGroupBy 或每个分块的 SeriesGroupBy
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

aggregated = df_diff_with_emp_size.groupby("PostCode")
    ["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean)
```

在某些情况下，比如纯求和，你不需要对 `agg` 的输出进行任何后处理，因此可以跳过 `finalize` 函数。

并非所有聚合都必须按键进行；你也可以跨所有行计算聚合。然而，Dask 的自定义聚合接口仅通过按键操作暴露。

Dask 内置的完整 DataFrame 聚合使用一个名为 `apply_contact_apply` 的更低级接口进行部分聚合。我们更倾向于通过提供一个常量分组函数来进行静态 `groupby`，而不是学习两个不同的部分聚合 API。这样，我们只需要知道一个聚合接口。你可以使用此方法在整个 DataFrame 中查找聚合的 COVID-19 数据，如 示例 9-10 所示。

### 示例 9-10\. [聚合整个 DataFrame](https://oreil.ly/IJaQ2)

```
raw_grouped = sf_covid_df.groupby(lambda x: 0)
```

如果存在内置聚合，它们可能比我们能编写的任何聚合都更好。有时部分聚合是部分实现的，例如 Dask 的 HyperLogLog：它仅针对完整 DataFrame 实现。你通常可以通过使用 `apply_contact_apply` 或 `aca` 来转换简单的聚合，方法是复制 `chunk` 函数，为 `agg` 使用 `combine` 参数，并为 `finalize` 使用 `aggregate` 参数。这通过移植 Dask 的 HyperLogLog 实现在 示例 9-11 中展示。

### 示例 9-11\. [将 Dask 的 HyperLogLog 封装在 `dd.Aggregation` 中](https://oreil.ly/IJaQ2)

```
# 将 Dask 的 hyperloglog 封装在 dd.Aggregation 中

from dask.dataframe import hyperloglog

approx_unique = dd.Aggregation(
    name='aprox_unique',
    chunk=hyperloglog.compute_hll_array,
    agg=hyperloglog.reduce_state,
    finalize=hyperloglog.estimate_count)

aggregated = df_diff_with_emp_size.groupby("PostCode")
    ["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean)
```

缓慢/低效的聚合（或可能导致内存不足异常的聚合）使用与被聚合记录成比例的存储。来自这个慢速组的示例包括制作列表和朴素地计算精确分位数。^(3) 对于这些慢速聚合，使用 Dask 的聚合类相比 `apply` API 没有优势，你可能为了简单起见希望使用后者。例如，如果你只是想按邮政编码获取雇主 ID 列表，而不是编写三个函数，你可以使用像 `df.groupby("PostCode")["EmployerId"].apply(lambda g: list(g))` 这样的单行代码。Dask 将 `apply` 函数实现为完全混洗，这将在下一节中介绍。

## 警告

当你使用 `apply` 函数时，Dask 无法应用部分聚合。

### 完全混洗和分区

排序在分布式系统中本质上是昂贵的，因为它通常需要*完全混洗*。完全混洗有时是在 Dask 中工作不可避免的一部分。反直觉的是，虽然完全混洗本身很慢，但你可以使用它们来加速未来在相同分组键上发生的所有操作。如聚合部分所述，触发完全混洗的方式之一是在分区未对齐时使用 `apply` 方法。

### 分区

你最常使用完全混洗来重新分区数据。在处理聚合、滚动窗口或查找/索引时，拥有正确的分区非常重要。如 “滚动窗口和 map_overlap” 中所讨论的，Dask 无法进行超过一个分区的向前或向后查看，因此需要正确的分区才能获得正确的结果。对于大多数其他操作，不正确的分区会减慢你的作业速度。

Dask 有三种主要方法来控制 DataFrame 的分区：`set_index`、`repartition` 和 `shuffle`。当分区更改为新的键/索引时，你使用 `set_index`。`repartition` 保持相同的键/索引但更改分割。`repartition` 和 `set_index` 接受类似的参数，其中 `repartition` 不接受索引键名。`shuffle` 有点不同，因为它不会产生像 `groupby` 这样的操作可以利用的“已知”分区方案。

为 DataFrame 获取正确分区的第一步是决定你是否想要一个索引。索引对于几乎所有按键类型的操作都很有用，包括过滤数据、分组，当然还有索引。一种这样的按键操作是 `groupby`；被分组的列可以作为键的良好候选。如果你对一列使用滚动窗口，该列必须是键，这使得选择键相对容易。一旦你决定了索引，你可以使用索引的列名调用 `set_index`（例如，`set_index("PostCode")`）。在大多数情况下，这将导致混洗，因此是调整分区大小的好时机。

## 提示

如果你不确定当前用于分区的键，你可以检查 `index` 属性以查看分区键。

一旦你选择了键，下一个问题是如何调整分区大小。“分区” 中的建议通常适用：目标是足够的分区以保持每台机器繁忙，但请记住 100 MB 到 1 GB 的一般最佳点。如果你给 Dask 一个目标分区数，它通常会计算出相当均匀的分割。^(4) 值得庆幸的是，`set_index` 也接受 `npartitions`。要按邮政编码重新分区数据，使用 10 个分区，你可以添加 `set_index("PostCode", npartitions=10)`；否则，Dask 将默认使用输入分区的数量。

如果你计划使用滚动窗口，你可能需要确保每个分区覆盖正确的大小（就键范围而言）。要在 `set_index` 中完成此操作，你需要计算自己的分割点，以确保每个分区具有正确的记录范围。分割点指定为一个列表，从第一个分区的最小值开始，到最后一个分区的最大值结束。每个中间值是构成 Dask DataFrame 的 pandas DataFrame 之间的“切割”点。要创建一个包含 `[0, 100) [100, 200), (300, 500]` 的 DataFrame，你可以编写 `df.set_index("Num​Employees", divisions=[0, 100, 200, 300, 500])`。类似地，对于日期范围，要支持从大流行开始到撰写本文时的最多七天的滚动窗口，如 示例 9-12 所示。

### 示例 9-12\. [使用 `set_index` 的 Dask DataFrame 滚动窗口](https://oreil.ly/IJaQ2)

```
divisions = pd.date_range(
    start="2021-01-01", end=datetime.today(), freq='7D').tolist()
partitioned_df_as_part_of_set_index = mini_sf_covid_df.set_index(
    'specimen_collection_date', divisions=divisions)
```

## 警告

Dask，包括滚动时间窗口，假设你的分区索引是*单调递增的*——严格递增且没有重复值（例如，1, 4, 7 是单调递增的，但 1, 4, 4, 7 不是）。



到目前为止，你必须指定分区数或具体划分，但你可能想知道 Dask 是否能自行解决这个问题。值得庆幸的是，Dask 的 `repartition` 函数能够根据目标大小选择划分。然而，这样做并非没有代价，因为 Dask 必须评估 DataFrame 以及重新分区本身。示例 9-13 展示了如何让 Dask 根据所需的分区大小（以字节为单位）计算划分。

### 示例 9-13\. [Dask DataFrame 自动分区](https://oreil.ly/IJaQ2)

```
reparted = indexed.repartition(partition_size="20kb")
```

## 警告

Dask 的 `set_index` 有一个类似的 `partition_size` 参数，但截至撰写本文时，它尚不起作用。

正如你在本章开头写入 DataFrame 时所见，每个分区都会被赋予自己的文件，但有时这会导致文件过大或过小。某些工具只能接受单个文件作为输入，因此你需要将所有内容重新分区到单个分区中。其他时候，数据存储系统针对特定文件大小进行了优化，例如 Hadoop 分布式文件系统（HDFS）的默认块大小为 128 MB。好消息是，你可以使用 `repartition` 或 `set_index` 来获得所需的输出结构。

## 尴尬并行操作

Dask 的 `map_partitions` 函数将一个函数应用于底层 pandas DataFrame 的每个分区，结果也是一个 pandas DataFrame。使用 `map_partitions` 实现的函数是尴尬并行的，因为它们不需要任何工作节点之间的数据传输。在[尴尬并行问题](https://oreil.ly/NFYHB)中，分布式计算和通信的开销很低。

`map_partitions` 实现了 `map` 以及许多逐行操作。如果你想使用一个发现缺失的逐行操作，你可以自己实现它，如示例 9-14 所示。

### 示例 9-14\. [Dask DataFrame `fillna`](https://oreil.ly/IJaQ2)

```
def fillna(df):
    return df.fillna(value={"PostCode": "UNKNOWN"}).fillna(value=0)

new_df = df.map_partitions(fillna)
# 由于索引中可能存在 NA，因此清除分区/划分信息
new_df.clear_divisions()
```

你并不局限于像本示例中那样调用 pandas 内置函数。只要你的函数接收并返回一个 DataFrame，你几乎可以在 `map_partitions` 内部做任何你想做的事情。

完整的 pandas API 太长，无法在本章中涵盖，但如果一个函数可以逐行操作，而无需了解之前或之后的行，那么它可能已经使用 `map_partitions` 在 Dask DataFrame 中实现了。如果没有，你也可以使用示例 9-14 中的模式自己实现它。

在 DataFrame 上使用 `map_partitions` 时，你可以更改每一行的任何内容，包括它所分区的键。如果你*确实*更改了分区键中的值，你*必须*要么使用 `clear_divisions` 清除结果 DataFrame 上的分区信息，要么使用 `set_index` 指定正确的索引，你将在下一节中了解更多相关信息。

## 警告

不正确的分区信息可能导致不正确的结果，而不仅仅是异常，因为 Dask 可能会错过相关数据。

## 处理多个 DataFrame

pandas 和 Dask 有四个用于组合 DataFrame 的常用函数。其基础是 `concat` 函数，它允许在任何轴上连接 DataFrame。在 Dask 中连接 DataFrame 通常较慢，因为它涉及工作节点之间的通信。其他三个函数是 `join`、`merge` 和 `append`，它们都在 `concat` 之上实现了常见情况的特例，并且具有略微不同的性能考虑。在处理多个 DataFrame 时，拥有良好的划分/分区（就键选择和分区数量而言）会产生巨大的差异。

Dask 的 `join` 和 `merge` 函数接受大多数标准 pandas 参数，以及一个额外的可选参数。`npartitions` 指定目标输出分区数，但仅用于基于哈希的连接（你将在“多 DataFrame 内部机制”中了解）。`join` 和 `merge` 都会在需要时自动重新分区你的输入 DataFrame。这很棒，因为你可能不知道分区情况，但由于重新分区可能很慢，当你不期望需要任何分区更改时，显式使用底层的 `concat` 函数可以帮助及早发现性能问题。Dask 的 `join` 仅在执行左连接或外连接类型时一次接受两个以上的 DataFrame。

## 提示

Dask 有特殊的逻辑来加速多 DataFrame 连接，因此在大多数情况下，与其执行 `a.join(b).join(c).join(d).join(e)`，不如执行 `a.join([b, c, d, e])` 会更有益。但是，如果你正在对一个小数据集执行左连接，第一种语法可能更高效。

当你通过行（类似于 SQL UNION）组合（通过 `concat`）DataFrame 时，性能取决于被组合的 DataFrame 的划分是否有序。如果所有划分都是已知的，并且前一个 DataFrame 的最高划分低于下一个 DataFrame 的最低划分，我们称一系列 DataFrame 的划分为*有序*。如果任何输入具有未知的划分，Dask 将生成一个没有已知分区的输出。在所有分区都已知的情况下，Dask 将基于行的连接视为仅元数据更改，并且不会执行任何混洗。这要求划分之间不存在重叠。此外，一个额外的 `interleave_partitions` 参数会将基于行的组合的连接类型更改为没有输入分区限制的类型，并将导致一个已知的分区器。

Dask 的基于列的 `concat`（类似于 SQL JOIN）对其组合的 DataFrame 的划分/分区也有限制。Dask 版本的 concat 仅支持内连接或完全外连接，不支持左连接或右连接。基于列的连接要求所有输入都具有已知的分区器，并且也会生成一个具有已知分区的 DataFrame。拥有已知的分区器对于后续连接很有用。

## 警告

不要在具有未知划分的 DataFrame 上按行操作时使用 Dask 的 `concat`，因为它可能会返回不正确的结果。Dask 假设索引是对齐的，即使没有索引存在。

### 多 DataFrame 内部机制

Dask 使用四种技术——哈希、广播、分区和 `stack_partitions`——来组合 DataFrame，每种技术都会产生非常不同的性能。Dask 根据索引、划分和请求的连接类型（例如，外连接/左连接/内连接）选择技术。三种基于列的连接技术是哈希连接、广播和分区连接。当进行基于行的组合（例如 `append`）时，Dask 有一种特殊的技术叫做 `stack_partitions`，它特别快。理解每种技术的性能以及导致 Dask 选择哪种方法的条件非常重要。

*哈希*连接是 Dask 在没有其他连接技术适用时使用的默认方式。哈希连接会混洗所有输入 DataFrame 的数据，以按目标键进行分区。哈希连接使用键的哈希值，这会导致生成的 DataFrame 不是任何特定顺序。因此，哈希连接的结果没有任何已知的划分。

*广播*连接非常适合将大型 DataFrame 与小型 DataFrame 连接。在广播连接中，Dask 获取较小的 DataFrame 并将其分发给所有工作节点。这意味着较小的 DataFrame 必须能够放入内存中。为了告诉 Dask 某个 DataFrame 是广播的良好候选者，你可以确保它全部存储在一个分区中——例如，调用 `repartition(npartitions=1)`。



*分区*连接发生在沿索引合并 DataFrame 时，此时所有 DataFrame 的分区都是已知的。由于输入分区是已知的，Dask 能够对齐 DataFrame 之间的分区，从而减少数据传输量，因为每个输出分区的输入数据集都比完整集合要小。

由于分区连接和广播连接速度更快，花些功夫帮助 Dask 可能是值得的。例如，将几个具有已知且对齐分区的 DataFrame 与一个未对齐的 DataFrame 连接，将导致昂贵的哈希连接。相反，尝试在剩余的 DataFrame 上设置索引和分区，或者先连接开销较小的 DataFrame，然后再执行开销较大的连接。

使用 `stack_partitions` 与所有其他选项不同，因为它不涉及任何数据移动。相反，生成的 DataFrame 分区列表是输入 DataFrame 上游分区的并集。Dask 对大多数基于行的组合使用 `stack_partitions`，除非所有输入 DataFrame 的分区边界都是已知的、且未排序良好，并且你要求 Dask 使用 `interleave_partitions`。当输入分区边界已知且排序良好时，`stack_partitions` 函数能够在输出中提供仅已知的分区。如果所有分区边界都是已知的但未排序良好，并且你设置了 `interleave_partitions`，Dask 将改用分区连接。虽然这种方法相对开销较小，但并非免费，并且可能导致分区数量过多，以至于你无论如何都需要重新分区。

### 缺失的功能

并非所有多 DataFrame 操作都已实现；`compare` 就是这样一个操作，这引出了下一节关于 Dask DataFrame 限制的内容。

## 不起作用的功能

Dask 的 DataFrame 实现了 pandas DataFrame API 的大部分，但不是全部。由于开发时间的限制，部分 pandas API 未在 Dask 中实现。其他部分未实现是为了避免暴露可能意外缓慢的 API。

有时 API 只是缺少一些小部分，因为 pandas 和 Dask 都在积极开发中。一个例子是 `split` 函数。在本地 pandas 中，除了执行 `split().explode`，你本可以调用 `split(expand=true)`。如果你有兴趣，其中一些可能是参与并[为 Dask 项目做贡献](https://oreil.ly/OHPqQ)的绝佳机会。

一些库的并行化效果不如其他库。在这些情况下，一种常见的方法是尝试过滤或聚合数据，使其足够小以便可以在本地表示，然后将本地库应用于数据。例如，对于绘图，通常会预先聚合计数或随机抽样，然后绘制结果。

虽然大部分 pandas DataFrame API 可以开箱即用，但在切换到 Dask DataFrame 之前，确保你有良好的测试覆盖以捕获其不适用的情况非常重要。

## 什么情况下更慢

通常，使用 Dask DataFrame 会提高性能，但并非总是如此。一般来说，较小的数据集在本地 pandas 中性能更好。如前所述，任何涉及洗牌的操作在分布式系统中通常比在本地系统中慢。迭代算法也可能产生大型操作图，与传统的贪婪评估相比，在 Dask 中评估这些图速度较慢。

某些问题通常不适合数据并行计算。例如，写入具有单个锁的数据存储，如果有更多并行写入者，会增加锁争用，可能使其比单线程写入更慢。在这些情况下，你有时可以重新分区数据或写入单个分区以避免锁争用。

## 处理递归算法

Dask 的惰性评估由其谱系图驱动，通常是有益的，允许它自动组合步骤。然而，当图变得太大时，Dask 可能难以管理它，这通常表现为驱动程序进程或笔记本运行缓慢，有时甚至出现内存不足异常。幸运的是，你可以通过写出 DataFrame 并重新读入来解决这个问题。通常，Parquet 是执行此操作的最佳格式，因为它空间效率高且自描述，因此不需要模式推断。

## 其他函数有何不同

出于性能原因，Dask DataFrame 的某些部分行为与本地 DataFrame 略有不同：

`reset_index`

索引将在每个分区上从零开始重新计数。

`kurtosis`

不过滤非数字（NaN）值，并使用 SciPy 默认值。

`concat`

不是强制转换类别类型，而是将每个类别类型扩展为其连接的所有类别的并集。

`sort_values`

Dask 仅支持单列排序。

连接

同时连接两个以上的 DataFrame 时，连接类型必须是外连接或左连接。

## 提示

如果你有兴趣深入了解 Dask，有几本专注于 Dask 的书籍正在积极开发中。本章的大部分内容基于[*使用 Dask 扩展 Python*](https://oreil.ly/Fk0I6)。

## 使用 Modin 实现类似 pandas 的 DataFrame

[Modin](https://oreil.ly/KR1wT) 与 Dask DataFrame 类似，旨在很大程度上作为 pandas DataFrame 的插件替代品。Modin DataFrame 的总体性能与 Dask DataFrame 相似，但有一些注意事项。Modin 对内部结构的控制较少，这可能会限制某些应用程序的性能。由于 Modin 和 Dask DataFrame 足够相似，我们在此不再赘述，只是说明如果 Dask 不能满足你的需求，它是另一个选择。

## 注意

*Modin* 是一个新库，旨在通过自动将计算分布到系统所有可用的 CPU 核心上来加速 pandas。Modin 声称能够对任何大小的 pandas DataFrame 实现接近 CPU 核心数量的线性加速。

由于 Ray 上的 Modin 与 Dask DataFrame 非常相似，我们决定跳过重复 Ray 上的 Dask 示例，因为它们不会有实质性变化。

## 警告

当你并排查看 Dask 和 Modin 的文档时，你可能会觉得 Dask 处于其开发周期的较早阶段。在我们看来，情况并非如此；相反，Dask 文档在将功能标记为就绪时采取了更保守的方法。

## 使用 Spark 处理大数据

如果你正在使用现有的大数据基础设施（如 Apache Hive、Iceberg 或 HBase），Spark 是一个绝佳的选择。Spark 具有过滤器下推等优化功能，可以显著提高性能。Spark 拥有更传统的大数据 DataFrame 接口。

Spark 的优势在于其所属的数据生态系统。作为一个基于 Java 的工具，带有 Python API，Spark 可以接入许多传统的大数据生态系统。Spark 支持最广泛的格式和文件系统，使其成为许多管道初始阶段的绝佳选择。

虽然 Spark 继续添加更多类似 pandas 的功能，但其 DataFrame 起初更多是受 SQL 启发的设计。你有多种选择来学习 Spark，包括一些 O'Reilly 书籍：Jules Damji 的[*学习 Spark*](https://oreil.ly/LearningSpark2)、Holden 和 Rachel Warren 的[*高性能 Spark*](https://oreil.ly/highperfSpark)，以及 Bill Chambers 和 Matei Zaharia 的[*Spark：权威指南*](https://oreil.ly/sparkTDG)。

## 警告

与 Ray 不同，Spark 通常是惰性的，这意味着它在被迫之前不会评估数据。这可能使调试变得具有挑战性，因为错误可能出现在距离其根本原因几行之外的地方。

## 使用本地工具



有些工具不太适合分布式操作。幸运的是，只要你的数据集经过过滤足够小，你就可以将其转换为多种本地进程内格式。如果整个数据集能放入内存，`to_pandas` 和 `to_arrow` 是将数据集转换为本地对象的最简单方法。对于较大的对象，每个分区可能适合放入内存但整个数据集可能不适合，`iter_batches` 会给你一个生成器/迭代器，让你一次处理一个分区。`iter_batches` 函数接受一个 `batch_format` 参数，用于在 `pandas` 或 `pyarrow` 之间切换。如果可能，`pyarrow` 通常比 `pandas` 更高效。

# 使用内置的 Ray 数据集操作

除了允许你在各种工具之间移动数据外，Ray 还有一些内置操作。Ray Datasets 并不试图匹配任何特定的现有 API，而是暴露基本构建块，你可以在现有库无法满足需求时使用它们。

Ray Datasets 支持基本的数据操作。Ray Datasets 并不旨在暴露类似 pandas 的 API；相反，它专注于提供可在此基础上构建的基本原语。Dataset API 在功能上受到启发，并包含面向分区的函数。Ray 最近还添加了 `groupBy` 和聚合操作。

大多数数据集操作的核心构建块是 `map_batches`。默认情况下，`map_batches` 在构成数据集的块或批次上执行你提供的函数，并使用结果创建一个新数据集。`map_batches` 函数用于实现 `filter`、`flat_map` 和 `map`。你可以通过查看重写为直接使用 `map_batches` 并删除任何只出现一次的单词的单词计数示例来了解 `map_batches` 的灵活性，如 示例 9-15 所示。

### 示例 9-15\. [使用 `map_batches` 的 Ray 单词计数](https://oreil.ly/HP05n)

```
def tokenize_batch(batch):
    nested_tokens = map(lambda s: s.split(" "), batch)
    # Flatten the result
    nr = []
    for r in nested_tokens:
        nr.extend(r)
    return nr

def pair_batch(batch):
    return list(map(lambda w: (w, 1), batch))

def filter_for_interesting(batch):
    return list(filter(lambda wc: wc[1] > 1, batch))

words = pages.map_batches(tokenize_batch).map_batches(pair_batch)
# The one part we can't rewrite with map_batches since it involves a shuffle
grouped_words = words.groupby(lambda wc: wc[0]) 
interesting_words = groupd_words.map_batches(filter_for_interesting)
```

`map_batches` 函数接受参数以自定义其行为。对于有状态操作，你可以将 `compute` 策略从其默认的 `tasks` 更改为 `actors`。前面的示例使用默认格式，即 Ray 的内部格式，但你也可以将数据转换为 `pandas` 或 `pyarrow`。你可以在 示例 9-16 中看到这一点，其中 Ray 为我们转换数据为 pandas。

### 示例 9-16\. [使用 Ray `map_batches` 和 pandas 更新列](https://oreil.ly/HP05n)

```
# Kind of hacky string munging to get a median-ish to weight our values.
def update_empsize_to_median(df):
    def to_median(value):
        if " to " in value:
            f , t = value.replace(",", "").split(" to ")
            return (int(f) + int(t)) / 2.0
        elif "Less than" in value:
            return 100
        else:
            return 10000
    df["EmployerSize"] = df["EmployerSize"].apply(to_median)
    return df

ds_with_median = ds.map_batches(update_empsize_to_median, batch_format="pandas")
```

## 提示

你返回的结果必须是列表、`pandas` 或 `pyarrow`，并且不需要与你接收的类型匹配。

Ray Datasets 没有内置的方式来指定要安装的额外库。你可以使用 `map_batches` 和一个任务来完成此操作，如 示例 9-17 所示，该示例安装了额外的库来解析 HTML。

### 示例 9-17\. [使用 Ray `map_batches` 和额外库](https://oreil.ly/HP05n)

```
def extract_text_for_batch(sites):
    text_futures = map(lambda s: extract_text.remote(s), sites)
    result = ray.get(list(text_futures))
    # ray.get returns None on an empty input, but map_batches requires lists
    if result is None:
        return []
    return result

def tokenize_batch(texts):
    token_futures = map(lambda s: tokenize.remote(s), texts)
    result = ray.get(list(token_futures))
    if result is None:
        return []
    # Flatten the result
    nr = []
    for r in result:
        nr.extend(r)
    return nr

# Exercise for the reader: generalize the preceding patterns - 
# note the flatten magic difference

urls = ray.data.from_items(["http://www.holdenkarau.com", "http://www.google.com"])

pages = urls.map(fetch)

page_text = pages.map_batches(extract_text_for_batch)
words = page_text.map_batches(tokenize_batch)
word_count = words.groupby(lambda x: x).count()
word_count.show()
```

对于需要洗牌的操作，Ray 有 `GroupedDataset`，其行为略有不同。与 Datasets API 的其余部分不同，`groupby` 在 Ray 中是惰性求值的。`groupby` 函数接受一个列名或函数，其中具有相同值的记录将被聚合在一起。一旦你有了 `GroupedDataset`，你就可以将多个聚合传递给 `aggregate` 函数。Ray 的 `AggregateFn` 类在概念上类似于 Dask 的 `Aggregation` 类，不同之处在于它按行操作。由于它按行操作，你需要为发现新键值时提供一个 `init` 函数。你不是为每个新块提供 `chunk`，而是提供 `accumulate` 来添加每个新元素。你仍然提供一种组合聚合器的方法，称为 `merge` 而不是 `agg`，两者都有相同的可选 `finalize`。为了理解差异，我们在 示例 9-18 中将 Dask 加权平均示例重写为 Ray。

### 示例 9-18\. [Ray 加权平均聚合](https://oreil.ly/HP05n)

```
def init_func(key):
    # First elem is weighted total, second is weights
    return [0, 0]

def accumulate_func(accumulated, row):
    return [
        accumulated[0] + 
        (float(row["EmployerSize"]) * float(row["DiffMeanHourlyPercent"])),
        accumulated[1] + row["DiffMeanHourlyPercent"]]

def combine_aggs(agg1, agg2):
    return (agg1[0] + agg2[0], agg1[1] + agg2[1])

def finalize(agg):
    if agg[1] != 0:
        return agg[0] / agg[1]
    else:
        return 0

weighted_mean = ray.data.aggregate.AggregateFn(
    name='weighted_mean',
    init=init_func,
    merge=combine_aggs,
    accumulate_row=accumulate_func, # Used to be accumulate
    # There is a higher performance option called accumulate_block for vectorized op
    finalize=finalize)
aggregated = ds_with_median.groupby("PostCode").aggregate(weighted_mean)
```

## 注意

完整数据集聚合使用 `None` 实现，因为所有记录都具有相同的键。

Ray 的并行控制没有 Dask 中的索引或 Spark 中的分区那样的灵活性。你可以控制目标分区数量——但不能控制数据的分布方式。

## 注意

Ray 目前没有利用已知分区的概念来最小化洗牌。

# 实现 Ray Datasets

Ray 数据集是使用你在前面章节中一直在使用的工具构建的。Ray 将每个数据集拆分为许多更小的组件。这些更小的组件在 Ray 代码内部被称为 *块* 和 *分区*。每个分区包含一个 Arrow 数据集，表示整个 Ray 数据集的一个切片。由于 Arrow 不支持 Ray 的所有类型，如果你有不支持的类型，每个分区还包含一个不支持类型的列表。



每个数据集中的数据都存储在标准的 Ray 对象存储中。每个分区都作为一个独立的对象存储，因为 Ray 无法拆分单个对象。这也意味着你可以将底层的 Ray 对象用作 Ray 远程函数和 Actor 的参数。数据集包含对这些对象的引用以及模式信息。

## 提示

由于数据集包含模式信息，加载数据集时会阻塞在第一个分区，以便确定模式信息。其余分区会以非阻塞方式（与 Ray 的其他操作一样）被积极加载。

与 Ray 的其他部分保持一致，数据集是不可变的。当你想对数据集执行操作时，你需要应用一个转换，如`filter`、`join`或`map`，然后 Ray 会返回一个包含结果的新数据集。

Ray 数据集可以使用任务（即远程函数）或 Actor 来处理转换。一些构建在 Ray 数据集之上的库，如 Modin，依赖于使用 Actor 处理，以便它们可以实现涉及状态的某些机器学习任务。

# 结论

Ray 在工具之间透明地处理数据移动，与传统技术（其中工具之间的通信障碍要高得多）相比，使其成为构建端到端机器学习管道的绝佳选择。两个独立的框架，Modin 和 Dask，都在 Ray 数据集之上提供了类似 pandas 的体验，使得扩展现有的数据科学工作流程变得容易。Ray 上的 Spark（称为*RayDP*）为那些在拥有现有大数据工具的组织中工作的人提供了一条简单的集成路径。

在本章中，你学习了如何使用 Ray 有效地处理数据，以支持你的机器学习和其他需求。在下一章中，你将学习如何使用 Ray 来驱动机器学习。

^(1) 这就像福特经销商推荐福特一样，所以请对这个建议持保留态度。

^(2) 在 Dask 中，原生代码中的操作可以通过使用多线程来避免这个问题，但细节超出了本书的范围。

^(3) 精确分位数的替代算法依赖于更多的洗牌来减少空间开销。

^(4) 键偏斜可能使已知分区器无法实现这一点。

# 第 10 章 Ray 如何驱动机器学习

你现在对 Ray 中准备数据以训练机器学习模型所需的一切都有了扎实的掌握。在本章中，你将学习如何使用流行的 Ray 库：[scikit-learn](https://oreil.ly/2a56M)、[XGBoost](https://oreil.ly/TAofd)和[PyTorch](https://oreil.ly/ziXhR)。本章并非旨在介绍这些库，因此如果你对其中任何一个不熟悉，你应该先选择一个（我们建议 scikit-learn）来阅读。即使对这些库熟悉的人，通过查阅你最喜欢的工具的文档来刷新记忆也会有益。本章是关于如何使用 Ray 来驱动机器学习，而不是机器学习教程。

## 注意

如果你有兴趣使用 Ray 深入学习机器学习，Max Pumperla 等人的[*Learning Ray*](https://oreil.ly/k5ItW)（O'Reilly）是一本专注于使用 Ray 进行机器学习的完整书籍，可以扩展你的机器学习技能。

Ray 有两个内置的机器学习库。你将学习如何使用 Ray 的强化学习库[RLlib](https://oreil.ly/3Rv0B)与 TensorFlow，以及如何通过[Tune](https://oreil.ly/9ISlc)进行通用超参数调优，后者可以与任何机器学习库一起使用。

# 在 Ray 中使用 scikit-learn

scikit-learn 是机器学习社区中使用最广泛的工具之一，提供了数十种易于使用的机器学习算法。它最初由 David Cournapeau 于 2007 年作为 Google Summer of Code 项目开发。它通过一致的接口提供了广泛的监督和无监督学习算法。

scikit-learn 机器学习算法包括以下内容：

聚类

用于对未标记数据进行分组，例如 k-means

监督模型

包括广义线性模型、判别分析、朴素贝叶斯、惰性方法、神经网络、支持向量机和决策树

集成方法

用于组合多个监督模型的预测

scikit-learn 还包含支持机器学习的重要工具：

交叉验证

用于估计监督模型在未见数据上的性能

数据集

用于测试数据集和生成具有特定属性的数据集以研究模型行为

降维

用于减少数据中的属性数量，以便进行摘要、可视化和特征选择，例如主成分分析

特征提取

用于定义图像和文本数据中的属性

特征选择

用于识别有意义的属性以创建监督模型

参数调优

用于充分利用监督模型

流形学习

用于总结和描绘复杂的多维数据

虽然你可以直接将大多数 scikit-learn API 与 Ray 一起使用来调整模型的超参数，但当你想要并行化执行时，事情会变得稍微复杂一些。

如果我们采用第 7 章中用于创建模型的基本代码，并尝试优化决策树的参数，我们的代码将如示例 10-1 所示。

### 示例 10-1\. [使用 scikit-learn 构建我们的葡萄酒质量模型](https://oreil.ly/z1KPe)

```
# Get data
df = pd.read_csv("winequality-red.csv", delimiter=";")
print(f"Rows, columns: {str(df.shape)}")
print(df.head)
print(df.isna().sum())

# Create Classification version of target variable
df['goodquality'] = [1 if x >= 6 else 0 for x in df['quality']]
X = df.drop(['quality','goodquality'], axis = 1)
y = df['goodquality']
print(df['goodquality'].value_counts())

# Normalize feature variables
X_features = X
X = StandardScaler().fit_transform(X)
# Splitting the data
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=.25, random_state=0)

param_model = {'max_depth':range(10, 20),
                'max_features': range(3,11)}

start = time.time()
model = GridSearchCV(DecisionTreeClassifier(random_state=1),
                     param_grid=param_model,
                     scoring='accuracy',
                     n_jobs=-1)

model = model.fit(X_train, y_train)
print(f"executed in {time.time() - start}, "
      f"nodes {model.best_estimator_.tree_.node_count}, "
      f"max_depth {model.best_estimator_.tree_.max_depth}")

y_pred = model.predict(X_test)
print(classification_report(y_test, y_pred))
```

注意这里，在`GridSearchCV`中，我们使用了参数`n_jobs=-1`，它指示实现使用所有可用的处理器并行运行模型评估。^(1) 即使在单台机器上并行运行模型评估，也可以带来数量级的性能提升。

不幸的是，这在 Ray 集群中无法开箱即用。`GridSearchCV`使用[Joblib](https://oreil.ly/s9x0Y)进行并行执行（许多其他 scikit-learn 算法也是如此）。Joblib 与 Ray 不能开箱即用。

Ray[为 Joblib 实现了一个后端](https://oreil.ly/80Dwb)，使用 Ray Actor 池（参见第 4 章）而不是本地进程。这允许你只需更改 Joblib 后端，即可将 scikit-learn 从使用本地进程切换到使用 Ray。

具体来说，要使示例 10-1 使用 Ray 运行，你需要为 Joblib 注册 Ray 后端，并将其用于`GridSearchCV`执行，如示例 10-2 所示。

### 示例 10-2\. [使用 Ray Joblib 后端与 scikit-learn 构建葡萄酒质量模型](https://oreil.ly/cqR34)



# 获取数据
```python
df = pd.read_csv("winequality-red.csv", delimiter=";")
print(f"行数, 列数: {str(df.shape)}")
print(df.head)
print(df.isna().sum())

# 创建目标变量的分类版本
df['goodquality'] = [1 if x >= 6 else 0 for x in df['quality']]
X = df.drop(['quality','goodquality'], axis = 1)
y = df['goodquality']
print(df['goodquality'].value_counts())

# 标准化特征变量
X_features = X
X = StandardScaler().fit_transform(X)
# 划分数据集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=.25, 
                                                    random_state=0)

param_model = {'max_depth':range(10, 20),
               'max_features': range(3,11)}

start = time.time()

mode = GridSearchCV(DecisionTreeClassifier(random_state=1),
                     param_grid=param_model,
                     scoring='accuracy',
                     n_jobs=-1)

register_ray()
with joblib.parallel_backend('ray'):
    model = mode.fit(X_train, y_train)

model = model.fit(X_train, y_train)
print(f"执行耗时 {time.time() - start}, "
      f"节点数 {model.best_estimator_.tree_.node_count}, "
      f"最大深度 {model.best_estimator_.tree_.max_depth}")

y_pred = model.predict(X_test)
print(classification_report(y_test, y_pred))
```

# 使用 Ray 的 Boosting 算法

Boosting 算法非常适合并行计算，因为它们会训练多个模型。你可以独立训练每个子模型，然后再训练另一个模型来学习如何组合结果。以下是当今最流行的两个 Boosting 库：

## XGBoost

一个优化的分布式梯度提升库，旨在实现高效、灵活和可移植。它在[梯度提升框架](https://oreil.ly/ceOze)下实现了机器学习算法。XGBoost 提供了并行树提升——也称为梯度提升决策树（GBDT）和梯度提升机（GBM）——能够快速准确地解决许多数据科学问题。相同的代码可以在许多分布式环境中运行——包括 Hadoop、Sun Grid Engine（SGE）和消息传递接口（MPI）——并且可以解决超过数十亿个样本的问题。

## LightGBM

一个快速、分布式、高性能的[梯度提升框架](https://oreil.ly/XZdQD)，基于决策树算法，用于排序、分类和许多其他机器学习任务。

我们将比较 Ray 如何并行化 XGBoost 和 LightGBM 的训练，但比较这些库的细节超出了本书的范围。如果你对库之间的差异感兴趣，可以在 Sumit Saha 的文章["XGBoost vs. LighGBM: How Are They Different"](https://oreil.ly/yk800)中找到很好的比较。

## 使用 XGBoost

继续我们的葡萄酒质量示例，我们使用 XGBoost 构建一个模型，相关代码见示例 10-3。

### 示例 10-3\. 使用 XGBoost 构建我们的葡萄酒质量模型

```python
# 获取数据
df = pd.read_csv("winequality-red.csv", delimiter=";")
print(f"行数, 列数: {str(df.shape)}")
print(df.head)
print(df.isna().sum())

# 创建目标变量的分类版本
df['goodquality'] = [1 if x >= 6 else 0 for x in df['quality']]
X = df.drop(['quality','goodquality'], axis = 1)
y = df['goodquality']
print(df['goodquality'].value_counts())

# 标准化特征变量
X_features = X
X = StandardScaler().fit_transform(X)
# 划分数据集
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=.25, random_state=0)

start = time.time()
model = xgb.XGBClassifier(random_state=1)
model.fit(X_train, y_train)
print(f"XGBoost 执行耗时 {time.time() - start}")
y_pred = model.predict(X_test)
print(classification_report(y_test, y_pred))
```

XGBoost 性能如此出色的原因之一是它使用 [OpenMP](https://oreil.ly/saVa9) 来独立创建树分支，而这并不直接支持 Ray。Ray 通过提供一个 `xgboost-ray` 库来与 XGBoost 集成，该库用 Ray actor 池替换了 OpenMP。你可以将此库与 XGBoost 或 scikit-learn API 一起使用。在后一种情况下，该库为以下估计器提供了直接替换：

*   `RayXGBClassifier`

*   `RayXGRegressor`

*   `RayXGBRFClassifier`

*   `RayXGBRFRegressor`

*   `RayXGBRanker`

它还提供了 `RayParams`，允许你显式定义 Ray 的执行参数。使用这个库，我们可以修改示例 10-3 使其与 Ray 一起工作，如示例 10-4 所示。

### 示例 10-4\. 使用 XGBoost Ray 库构建我们的葡萄酒质量模型

```python
start = time.time()
model = RayXGBClassifier(
    n_jobs=10,  # 在 XGBoost-Ray 中，n_jobs 设置 actor 的数量
    random_state=1
)

model.fit(X=X_train, y=y_train, ray_params=RayParams(num_actors=3))
print(f"XGBoost 执行耗时 {time.time() - start}")
```

这里我们使用了 `RayParams` 来指定用于并行化的 Ray actor 池的大小。或者，你也可以使用 `RayXGBClassifier` 中的 `n_jobs` 参数来达到相同的效果。

## 使用 LightGBM

使用 LightGBM 构建我们的葡萄酒质量模型见示例 10-5。

### 示例 10-5\. 使用 LightGBM 构建我们的葡萄酒质量模型

```python
# 获取数据
df = pd.read_csv("winequality-red.csv", delimiter=";")
print(f"行数, 列数: {str(df.shape)}")
print(df.head)
print(df.isna().sum())

# 创建目标变量的分类版本
df['goodquality'] = [1 if x >= 6 else 0 for x in df['quality']]
X = df.drop(['quality','goodquality'], axis = 1)
y = df['goodquality']
print(df['goodquality'].value_counts())

# 标准化特征变量
X_features = X
X = StandardScaler().fit_transform(X)
# 划分数据集
X_train, X_test, y_train, y_test = \
    train_test_split(X, y, test_size=.25, random_state=0)

train_data = lgb.Dataset(X_train,label=y_train)
param = {'num_leaves':150, 'objective':'binary','learning_rate':.05,'max_bin':200}
param['metric'] = ['auc', 'binary_logloss']

start = time.time()
model = lgb.train(param,train_data,100)
print(f"LightGBM 执行耗时 {time.time() - start}")
y_pred = model.predict(X_test)

# 将概率转换为 0 或 1

for i in range(len(y_pred)):
    if y_pred[i] >= .5:       # 设置阈值为 .5
        y_pred[i] = 1
    else:
        y_pred[i] = 0
print(classification_report(y_test, y_pred))
```

与 XGBoost 类似，LightGBM 使用 OpenMP 进行并行化。因此，Ray 提供了 [Distributed LightGBM on Ray 库](https://oreil.ly/l6wuQ)，该库使用 Ray 的 actor 池实现并行化。与 `xgboost-ray` 库类似，该库支持原生 API 和 scikit-learn API。在后一种情况下，该库实现了以下估计器：

*   `RayLGBMClassifier`

*   `RayLGBMRegressor`

与 XGBoost 一样，也提供了 `RayParams`，允许你定义 Ray 的执行参数。使用这个库，我们可以修改示例 10-5 使其与 Ray 一起工作，如示例 10-6 所示。

### 示例 10-6\. 使用 LightGBM Ray 库构建我们的葡萄酒质量模型

```python
model = RayLGBMClassifier(
    random_state=42)

start = time.time()
model.fit(X=X_train, y=y_train, ray_params=RayParams(num_actors=3))
print(f"LightGBM 执行耗时 {time.time() - start}")
```

这里我们使用了 `RayParams` 来指定用于并行化的 Ray actor 池的大小。或者，你也可以使用 `RayLGBMClassifier` 中的 `n_jobs` 参数来达到相同的效果。

# 在 Ray 中使用 PyTorch



另一个非常流行的机器学习框架是 [PyTorch](https://oreil.ly/fMTL8)，这是一个由 Facebook 开发和维护的开源 Python 深度学习库。PyTorch 简单灵活，使其成为许多学者和研究人员在开发新深度学习模型和应用时的首选。

PyTorch 已经为特定应用（如文本、计算机视觉和音频数据）实现了许多扩展。还有大量预训练模型可以直接使用。如果你不熟悉 PyTorch，可以看看 Jason Brownlee 的 [PyTorch 教程](https://oreil.ly/zzXb6)，了解其结构、功能以及解决各种问题的用法。

我们将继续使用葡萄酒质量问题，并展示如何使用 PyTorch 构建一个多层感知机（MLP）模型来预测葡萄酒质量。为此，你需要从创建一个自定义的 PyTorch [Dataset 类](https://oreil.ly/E1MGh)开始，该类可以扩展和定制以加载你的数据集。对于我们的葡萄酒质量示例，自定义数据集类如 示例 10-7 所示。

### 示例 10-7\. [用于加载葡萄酒质量数据的 PyTorch 数据集类](https://oreil.ly/hkLLE)

```python
# dataset
class WineQualityDataset(Dataset):
    # load the dataset
    def __init__(self, path):
        # load the csv file as a dataframe
        df = pd.read_csv(path, delimiter=";")
        print(f"Rows, columns: {str(df.shape)}")
        print(df.head)
        # create Classification version of target variable
        df['goodquality'] = [1 if x >= 6 else 0 for x in df['quality']]
        df = df.drop(['quality'], axis = 1)
        print(df['goodquality'].value_counts())
        # store the inputs and outputs
        self.X = StandardScaler().fit_transform(df.values[:, :-1])
        self.y = df.values[:, -1]
        # ensure input data is floats
        self.X = self.X.astype('float32')
        self.y = self.y.astype('float32')
        self.y = self.y.reshape((len(self.y), 1))

    # number of rows in the dataset
    def __len__(self):
        return len(self.X)

    # get a row at an index
    def __getitem__(self, idx):
        return [self.X[idx], self.y[idx]]

    # get indexes for train and test rows
    def get_splits(self, n_test=0.33):
        # determine sizes
        test_size = round(n_test * len(self.X))
        train_size = len(self.X) - test_size
        # calculate the split
        return random_split(self, [train_size, test_size])
```

请注意，这里除了最低要求外，我们还实现了 `get_splits` 方法，该方法将原始数据集分为两部分：一部分用于训练，一部分用于测试。

一旦定义了数据类，就可以使用 PyTorch 来构建模型。要在 PyTorch 中定义模型，你需要扩展基础的 PyTorch [Module 类](https://oreil.ly/ShyFD)。我们用于此目的的模型类如 示例 10-8 所示。

### 示例 10-8\. [用于葡萄酒质量的 PyTorch 模型类](https://oreil.ly/CZX2A)

```python
# model definition
class WineQualityModel(Module):
    # define model elements
    def __init__(self, n_inputs):
        super(WineQualityModel, self).__init__()
        # input to first hidden layer
        self.hidden1 = Linear(n_inputs, 10)
        kaiming_uniform_(self.hidden1.weight, nonlinearity='relu')
        self.act1 = ReLU()
        # second hidden layer
        self.hidden2 = Linear(10, 8)
        kaiming_uniform_(self.hidden2.weight, nonlinearity='relu')
        self.act2 = ReLU()
        # third hidden layer and output
        self.hidden3 = Linear(8, 1)
        xavier_uniform_(self.hidden3.weight)
        self.act3 = Sigmoid()

    # forward-propagate input
    def forward(self, X):
        # input to first hidden layer
        X = self.hidden1(X)
        X = self.act1(X)
        # second hidden layer
        X = self.hidden2(X)
        X = self.act2(X)
        # third hidden layer and output
        X = self.hidden3(X)
        X = self.act3(X)
        return X
```

这个类构造函数通过定义其层及其连接方式来构建模型。`forward` 方法定义了如何通过模型前向传播输入。有了这两个类，整体代码如 示例 10-9 所示。

### 示例 10-9\. [葡萄酒质量模型构建的 PyTorch 实现](https://oreil.ly/6TIHG)

```python
# ensure reproducibility
torch.manual_seed(42)
# load the dataset
dataset = WineQualityDataset("winequality-red.csv")

# calculate split
train, test = dataset.get_splits()
# prepare data loaders
train_dl = DataLoader(train, batch_size=32, shuffle=True)
test_dl = DataLoader(test, batch_size=32, shuffle=False)

# train the model
model = WineQualityModel(11)
# define the optimization
criterion = BCELoss()
optimizer = SGD(model.parameters(), lr=0.01, momentum=0.9)
start = time.time()
# enumerate epochs
for epoch in range(500):
    # enumerate mini batches
    for i, (inputs, targets) in enumerate(train_dl):
        # clear the gradients
        optimizer.zero_grad()
        # compute the model output
        yhat = model(inputs)
        # calculate loss
        loss = criterion(yhat, targets)
        # credit assignment
        loss.backward()
        # update model weights
        optimizer.step()
print(f"Build model in {time.time() - start}")
print(model)
# evaluate a model
predictions, actuals = list(), list()
for i, (inputs, targets) in enumerate(test_dl):
    # evaluate the model on the test set
    yhat = model(inputs)
    # retrieve numpy array
    yhat = yhat.detach().numpy()
    actual = targets.numpy()
    actual = actual.reshape((len(actual), 1))
    # round to class values
    yhat = yhat.round()
    # store
    predictions.append(yhat)
    actuals.append(actual)
predictions, actuals = vstack(predictions), vstack(actuals)
# calculate accuracy
acc = accuracy_score(actuals, predictions)
print("Model accuracy", acc)
```

示例 10-9 可以工作，但 Ray 是与 [Lightning](https://oreil.ly/SCakx)（以前称为 PyTorch Lightning）集成的，而不是 PyTorch。Lightning 构建你的 PyTorch 代码，以便可以抽象训练的细节。这使得 AI 研究可扩展且能快速迭代。

要将 示例 10-9 转换为 Lightning，我们首先需要修改 示例 10-8。在 Lightning 中，它需要从 [`lightning_module`](https://oreil.ly/sFSCd) 派生，而不是 `module`，这意味着我们需要向模型添加两个方法（示例 10-10）。

### 示例 10-10\. [Lightning 模型用于葡萄酒质量的附加函数](https://oreil.ly/1eTnI)

```python
 # training step
    def training_step(self, batch, batch_idx):
        x, y = batch
        y_hat = self(x)
        loss = self.bce(y_hat, y)
        return loss
    # optimizer
    def configure_optimizers(self):
        return Adam(self.parameters(), lr=0.02)
```

这里的 `training_step` 方法定义了一个步骤，而 `configure_optimized` 定义了使用哪个优化器。当你将其与 示例 10-8 比较时，你会注意到该示例中的一些代码被移到了这两个方法中（这里我们使用 `Adam` 优化器，而不是 `BCELoss` 优化器）。使用这个更新的模型类，模型训练如 示例 10-11 所示。

### 示例 10-11\. [葡萄酒质量模型构建的 Lightning 实现](https://oreil.ly/T7xza)

```python
# train
trainer = Trainer(max_steps=1000)
trainer.fit(model, train_dl)
```

请注意，与 示例 10-9 中以编程方式实现训练不同，Lightning 引入了一个 trainer 类，它在内部实现了一个训练循环。这种方法允许所有必需的优化都在训练循环中进行。



PyTorch 和 Lightning 都使用 Joblib 通过内置的 [`ddp_cpu` 后端](https://oreil.ly/RNLuq) 或更通用的 [Horovod](https://oreil.ly/x8Ba2) 来分发训练。与其他库类似，为了在 Ray 上实现分布式 Lightning，Ray 提供了一个库 [Distributed PyTorch Lightning Training](https://oreil.ly/Ii51T)，该库为使用 Ray 进行分布式训练添加了新的 Lightning 插件。这些插件允许你快速轻松地并行化训练，同时仍能获得 Lightning 的所有优势，并使用你期望的训练协议，无论是 `ddp_cpu` 还是 Horovod。

一旦你将这些插件添加到你的 Lightning 训练器中，你就可以配置它们，将训练并行化到笔记本电脑的所有核心上，或者跨大规模的多节点、多 GPU 集群，而无需额外的代码更改。该库还集成了 [Ray Tune](https://oreil.ly/ZJDeP)，因此你可以执行分布式超参数调优实验。

`RayPlugin` 类在 Ray 集群上提供分布式数据并行（DDP）训练。PyTorch DDP 被 PyTorch 用作分布式训练协议，而 Ray 在此情况下用于启动和管理训练工作进程。使用此插件的基础代码如 示例 10-12 所示。

### 示例 10-12\. [启用我们葡萄酒质量模型构建的 Lightning 实现以在 Ray 上运行](https://oreil.ly/oF44p)

```
# train
plugin = RayPlugin(num_workers=6)
trainer = Trainer(max_steps=1000, plugins=[plugin])
trainer.fit(model, train_dl)
print(f"Build model in {time.time() - start}")
print(model)
```

该库中包含的另外两个插件如下：

`HorovodRayPlugin`

与 Horovod 集成作为分布式训练协议。

`RayShardedPlugin`

与 [FairScale](https://oreil.ly/drOkZ) 集成，在 Ray 集群上提供分片 DDP 训练。通过分片训练，你可以利用数据并行训练的可扩展性，同时在训练大型模型时显著减少内存使用。

# 使用 Ray 进行强化学习

Ray 最初是作为 *强化学习*（RL）平台创建的，这是现代人工智能领域最热门的研究课题之一，其受欢迎程度还在不断增长。RL 是一种机器学习技术，它使智能体能够在交互式环境中通过试错进行学习，利用其自身行动和经验的反馈；参见 图 10-1。

![spwr 1001](img/spwr_1001.png)

## 图 10-1\. 机器学习的类型

监督学习和强化学习都在输入和输出之间创建映射。但监督学习使用一组已知的输入和输出进行训练，而强化学习则使用奖励和惩罚作为正面和负面行为的信号。无监督学习和强化学习都利用实验数据，但它们的目标不同。在无监督学习中，我们寻找数据点之间的相似性和差异性，而在强化学习中，我们试图找到一个合适的动作模型，以最大化总累积奖励并改进模型。

强化学习实现的关键组成部分如下，并在 图 10-2 中描绘：

环境

智能体运行的物理世界

状态

智能体的当前状态

奖励

环境对智能体的反馈

策略

将智能体状态映射到动作的方法

价值

智能体在特定状态下采取行动将获得的未来奖励

![spwr 1002](img/spwr_1002.png)

## 图 10-2\. 强化模型实现

RL 是一个庞大的主题，其细节超出了本书的范围（我们只是试图通过一个简单的例子来解释如何开始使用该库），但如果你有兴趣了解更多，Shweta Bhatt 的 [“Reinforcement Learning 101”](https://oreil.ly/YvgzA) 是一个极好的起点。

Ray 的 RLlib 是一个用于 RL 的库，它允许进行生产级、高度分布式的工作负载，同时为不同行业的各种应用提供统一且简单的 API。它支持 [无模型](https://oreil.ly/tA22j) 和 [基于模型](https://oreil.ly/n7mB9) 的强化学习。

如 图 10-3 所示，RLlib 构建在 Ray 之上，提供现成的、高度分布式的算法、策略、损失函数和默认模型。

![spwr 1003](img/spwr_1003.png)

## 图 10-3\. RLlib 组件

*策略* 封装了 RL 算法的核心数值组件。它包括一个根据环境变化确定动作的策略模型，以及一个根据后处理环境定义动作结果的损失函数。根据环境的不同，RL 可以有一个智能体和属性、一个用于多个智能体的单一策略，或者多个策略，每个策略控制一个或多个智能体。

智能体交互的一切都称为 *环境*。环境是外部世界，包含智能体之外的一切。

给定一个环境和策略，策略评估由 *工作器* 完成。RLlib 提供了一个 [`RolloutWorker` 类](https://oreil.ly/WgnmE)，该类在大多数 RLlib 算法中使用。

从高层次来看，RLlib 提供 [训练器类](https://oreil.ly/JRjMw)，其中包含用于环境交互的策略。通过训练器接口，可以训练策略、保存检查点或计算动作。在多智能体训练中，训练器同时管理多个策略的查询和优化。训练器类协调运行 rollout 和优化策略的分布式工作流。它们通过利用 Ray [并行迭代器](https://oreil.ly/2TTeo) 来实现这一点。

除了在 Python 中定义的环境外，Ray 还通过 *输入读取器* 支持在 [离线数据集](https://oreil.ly/u88nx) 上进行批量训练。这是 RL 的一个重要用例，当无法在物理环境（如化工厂或装配线）中运行传统训练和 rollout，并且没有合适的模拟器时。在这种方法中，使用过去活动的数据来训练策略。

从单个进程到大型集群，RLlib 中的所有数据交换都使用 [样本批次](https://oreil.ly/kP0sH)。样本批次编码一个或多个数据片段。通常，RLlib 从 rollout 工作器收集大小为 `rollout_fragment_length` 的批次，并将一个或多个这样的批次连接成大小为 `train_batch_size` 的批次，作为随机梯度下降（SGD）的输入。

RLlib 的主要特点如下：

*   支持最流行的深度学习框架，包括 PyTorch 和 TensorFlow。

*   实现高度分布式学习，RLlib 算法——[`PPO`](https://oreil.ly/5oJU8) 或 [`IMPALA`](https://oreil.ly/dkaNw)——允许你设置 `num_workers` 配置参数，使你的工作负载可以在数百个 CPU 或节点上运行，从而并行化并加速学习。

*   支持 [多智能体 RL](https://oreil.ly/wc9dO)，允许训练你的智能体支持以下任何策略：

    *   使用 [共享](https://oreil.ly/XZDTC) 或 [独立](https://oreil.ly/ofB4R) 策值函数和/或价值函数的协作

    *   使用 [自我对弈](https://oreil.ly/c7hyz) 和 [基于联盟的训练](https://oreil.ly/wBnHl) 的对抗场景

    *   中立/共存智能体的 [独立学习](https://oreil.ly/2RRS2)

*   支持外部可插拔模拟器环境的 API，该环境附带一个可插拔的、现成的 [客户端](https://oreil.ly/aaQ6s) ∕ [服务器](https://oreil.ly/eMn1j) 设置，允许你在“外部”运行数百个独立的模拟器，连接到一个中央 RLlib 策略服务器，该服务器进行学习并提供动作。



此外，RLlib 提供了简单的 API 来自定义训练和实验工作流的所有方面。例如，你可以使用 [OpenAI 的 Gym](https://oreil.ly/ECLhC) 或 [DeepMind 的 OpenSpiel](https://oreil.ly/eI9y9) 在 Python 中编写自己的[环境](https://oreil.ly/15Cx0)，提供自定义的 [TensorFlow/Keras](https://oreil.ly/EQUpK) 或 [PyTorch](https://oreil.ly/nE4r3) 模型，并编写自己的[策略和损失定义](https://oreil.ly/pbPyT)或定义自定义的[探索行为](https://oreil.ly/QUtq7)。

示例 10-13 展示了实现强化学习训练以解决倒立摆——即 [CartPole](https://oreil.ly/lJIDX)——问题（该环境存在于 OpenAI 的 Gym 中）的简单代码。

### 示例 10-13\. [CartPole 强化学习](https://oreil.ly/d6tHJ)

```
ray.init()
config = {
    # 环境（RLlib 理解 OpenAI Gym 注册的字符串）。
    'env': 'CartPole-v0',
    # 使用 4 个环境工作者（也称为“rollout workers”），它们并行地
    # 从各自的环境克隆中收集样本。
    "num_workers": 4,
    'framework': 'tf2',
    'eager_tracing': True,
    # 这只是我们的模型架构，选择正确的架构超出了本书的范围。
    'model': {
        'fcnet_hiddens': [64, 64],
        'fcnet_activation': 'relu',
    },
    # 为训练后的 `trainer.evaluate()` 调用设置一个单独的评估工作者集。
    'evaluation_num_workers': 1,
    # 仅用于评估运行，渲染环境。
    'evaluation_config': {
        "render_env": True,
    },
    'gamma': 0.9,
    'lr': 1e-2,
    'train_batch_size': 256,
}

# 创建 RLlib Trainer。
trainer = agents.ppo.PPOTrainer(config=config)

# 运行 n 次训练迭代。一次训练迭代包括
# 环境工作者并行收集样本，以及
# 在收集的批次上进行损失计算和模型更新。
for i in range(5):
    print(f"Iteration {i}, training results {trainer.train()}")

# 评估训练好的 Trainer（并将每个时间步渲染到 shell 的输出）。
trainer.evaluate()
```

示例 10-13 首先为训练器创建一个配置。该配置定义了一个环境、^(3) 工作者数量（我们使用四个）、框架（我们使用 TensorFlow 2）、模型、训练批次大小以及额外的执行参数。此配置用于创建训练器。然后我们执行几次训练迭代并显示结果。实现简单的强化学习仅需如此。

你可以通过创建特定的[环境](https://oreil.ly/APjBE)或引入自己的[算法](https://oreil.ly/OFzk0)来轻松扩展这个简单的示例。

Michael Galarnyk 在 [“Ray Summit 2021 最佳强化学习演讲”](https://oreil.ly/4I1Dv) 中描述了许多 Ray RLlIB 使用示例。

# 使用 Ray 进行超参数调优

在创建机器学习模型时，你通常面临多种选择，从模型类型到特征选择技术。机器学习的一个自然延伸是使用类似的技术来为构建模型中的选择找到正确的值（或参数）。定义模型架构的参数称为*超参数*，而搜索理想模型架构的过程称为*超参数调优*。与指定如何将输入数据转换为所需输出的模型参数不同，超参数定义了如何构建模型。

与提升算法一样，超参数调优特别适合并行化，因为它涉及训练和比较许多模型。根据搜索技术，训练这些独立模型可能是一个“令人尴尬的并行”问题，因为它们之间几乎不需要通信。

以下是一些超参数的示例：

*   应用于线性模型的多项式特征的度数

*   决策树允许的最大深度

*   决策树中叶节点所需的最小样本数

*   神经网络层的神经元数量

*   神经网络的层数

*   梯度下降的学习率

[Ray Tune](https://oreil.ly/PzkxQ) 是基于 Ray 的用于超参数调优的原生库。Tune 的主要特点如下：

*   它利用 Ray 开箱即用地提供分布式、异步优化。

*   相同的代码可以从单机扩展到大型分布式集群。

*   它提供最先进的算法，包括（但不限于）[ASHA](https://oreil.ly/lY6nX)、[BOHB](https://oreil.ly/iAiK9) 和 [基于种群的训练](https://oreil.ly/PrsmS)。

*   它与 [TensorBoard](https://oreil.ly/FM7uR) 或 [MLflow](https://oreil.ly/pzYA6) 集成以可视化调优结果。

*   它与许多优化库集成，例如 [Ax/Botorch](https://oreil.ly/25sEx)、[Hyperopt](https://oreil.ly/gCJ2I) 和 [贝叶斯优化](https://oreil.ly/xA9nC)，并使其能够透明地扩展。

*   它支持许多机器学习框架，包括 PyTorch、TensorFlow、XGBoost、LightGBM 和 Keras。

以下是 Tune 的主要组件：

可训练对象

一个带有目标函数的训练函数。Tune 为可训练对象提供两种接口 API：函数式和类式。

搜索空间

超参数的有效值，你可以指定如何采样这些值（例如，从均匀分布或正态分布中采样）。Tune 提供各种函数来定义搜索空间和采样方法。

搜索算法

用于优化超参数的算法。Tune 拥有与许多流行优化库集成的搜索算法，例如 [Nevergrad](https://oreil.ly/x5oaM) 和 [Hyperopt](https://oreil.ly/G2bGl)。Tune 会自动将提供的搜索空间转换为搜索算法/底层库所期望的搜索空间。

试验

单个超参数配置的逻辑表示的执行或运行。每个试验都与一个可训练对象的实例相关联。一组试验构成一个实验。Tune 使用 Ray actors 作为工作节点的进程来并行运行多个试验。

实验分析

一个由 Tune 返回的对象，其具有可用于分析训练的方法。它可以与 TensorBoard 和 MLflow 集成以进行结果可视化。

为了展示如何使用 Tune，让我们优化我们的 PyTorch 实现的葡萄酒质量模型构建（示例 10-8）。我们将尝试优化用于构建模型的优化器的两个参数：`lr` 和 `momentum`。

首先，我们重构代码（示例 10-9）以引入三个额外的函数（示例 10-14）。

### 示例 10-14\. [为我们的 PyTorch 葡萄酒质量模型实现支持函数](https://oreil.ly/dEMDF)



# 训练函数
```python
def model_train(model, optimizer, criterion, train_loader):
    # for every mini batch
    for i, (inputs, targets) in enumerate(train_loader):
        # clear the gradients
        optimizer.zero_grad()
        # compute the model output
        yhat = model(inputs)
        # calculate loss
        loss = criterion(yhat, targets)
        # credit assignment
        loss.backward()
        # update model weights
        optimizer.step()
```

# 测试模型
```python
def model_test(model, test_loader):
    predictions, actuals = list(), list()
    for i, (inputs, targets) in enumerate(test_loader):
        # evaluate the model on the test set
        yhat = model(inputs)
        # retrieve numpy array
        yhat = yhat.detach().numpy()
        actual = targets.numpy()
        actual = actual.reshape((len(actual), 1))
        # round to class values
        yhat = yhat.round()
        # store
        predictions.append(yhat)
        actuals.append(actual)
    predictions, actuals = vstack(predictions), vstack(actuals)
    # calculate accuracy
    return accuracy_score(actuals, predictions)
```

# 训练葡萄酒质量模型
```python
def train_winequality(config):

    # calculate split
    train, test = dataset.get_splits()
    train_dl = DataLoader(train, batch_size=32, shuffle=True)
    test_dl = DataLoader(test, batch_size=32, shuffle=False)

    # model
    model = WineQualityModel(11)
    # define the optimization
    criterion = BCELoss()
    optimizer = SGD(
        model.parameters(), lr=config["lr"], momentum=config["momentum"])
    for i in range(50):
        model_train(model, optimizer, criterion, train_dl)
        acc = model_test(model, test_dl)

        # send the current training result back to Tune
        tune.report(mean_accuracy=acc)

        if i % 5 == 0:
            # this saves the model to the trial directory
            torch.save(model.state_dict(), "./model.pth")
```

在这段代码中，我们引入了三个辅助函数：

`model_train`

封装了模型训练过程。

`model_test`

封装了模型质量评估过程。

`train_winequality`

实现了模型训练的所有步骤，并将结果报告给 Tune。这使得 Tune 能够在训练过程中做出决策。

有了这三个函数，与 Tune 的集成就非常直接了（示例 10-15）。

### 示例 10-15\. [将模型构建与 Tune 集成](https://oreil.ly/1zhR6)

```python
# load the dataset
dataset = WineQualityDataset("winequality-red.csv")

search_space = {
    "lr": tune.sample_from(lambda spec: 10**(-10 * np.random.rand())),
    "momentum": tune.uniform(0.1, 0.9)
}

analysis = tune.run(
    train_winequality,
    num_samples=100,
    scheduler=ASHAScheduler(metric="mean_accuracy", mode="max"),
    config=search_space
)
```

加载数据集后，代码定义了一个搜索空间——一个可能的超参数空间——并使用 `tune.run` 方法调用调优。这里的参数如下：

Callable

定义一个训练函数（在我们的例子中是 `train_winequality`）。

`num_samples`

表示 Tune 的最大运行次数。

`scheduler`

这里我们使用 [ASHA](https://oreil.ly/frU6p)，这是一个用于[有原则的早停](https://oreil.ly/ASVYC)的可扩展算法。为了使优化过程更高效，ASHA 调度器会终止那些前景不佳的试验，并将更多时间和资源分配给更有希望的试验。

`config`

包含算法的搜索空间。

运行前面的代码会产生如示例 10-16 所示的结果。

### 示例 10-16\. 调优模型结果

```
+-------------------------------+------------+-----------------+------------- ...

| Trial name | status | loc | lr | momentum | acc | iter | total time (s) |

|-------------------------------+------------+-----------------+------------- ...

| ...00000 | TERMINATED | ... | 2.84411e-07 | 0.170684 | 0.513258 | 50 | 4.6005 |

| ...00001 | TERMINATED | ... | 4.39914e-10 | 0.562412 | 0.530303 | 1 | 0.0829589 |

| ...00002 | TERMINATED | ... | 5.72621e-06 | 0.734167 | 0.587121 | 16 | 1.2244 |

| ...00003 | TERMINATED | ... | 0.104523 | 0.316632 | 0.729167 | 50 | 3.83347 |

……………………………..

| ...00037 | TERMINATED | ... | 5.87006e-09 | 0.566372 | 0.625 | 4 | 2.41358 |

|| ...00043 | TERMINATED | ... | 0.000225694 | 0.567915 | 0.50947 | 1 | 0.130516 |

| ...00044 | TERMINATED | ... | 2.01545e-07 | 0.525888 | 0.405303 | 1 | 0.208055 |

| ...00045 | TERMINATED | ... | 1.84873e-07 | 0.150054 | 0.583333 | 4 | 2.47224 |

| ...00046 | TERMINATED | ... | 0.136969 | 0.567186 | 0.742424 | 50 | 4.52821 |

| ...00047 | TERMINATED | ... | 1.29718e-07 | 0.659875 | 0.443182 | 1 | 0.0634422 |

| ...00048 | TERMINATED | ... | 0.00295002 | 0.349696 | 0.564394 | 1 | 0.107348 |

| ...00049 | TERMINATED | ... | 0.363802 | 0.290659 | 0.725379 | 4 | 0.227807 |

+-------------------------------+------------+-----------------+------------- ...
```

如你所见，尽管我们为模型搜索定义了 50 次迭代，但使用 ASHA 显著提高了性能，因为它平均使用的运行次数要少得多（在这个例子中，超过 50% 的试验只使用了一次迭代）。

# 结论

在本章中，你学习了如何利用 Ray 构建来扩展不同机器学习库（scikit-learn、XGBoost、LightGBM 和 Lightning）的执行，充分利用多机 Ray 集群的全部能力。

我们向你展示了将现有机器学习代码移植到 Ray 的简单示例，以及 Ray 如何扩展机器学习库以实现扩展的一些内部原理。我们还展示了使用 Ray 特定实现的强化学习和超参数调优的简单示例。

我们希望，通过这些相对简单的示例，能让你更好地了解如何在日常实现中最佳地使用 Ray。

^(1) 在这个例子中，我们使用了 `GridSearchCV`，它实现了穷举搜索。虽然这对于这个简单的例子是可行的，但 scikit-learn 目前提供了一个新的库 [Tune-sklearn](https://oreil.ly/p5p8d)，它提供了更强大的[调优算法](https://oreil.ly/aQoEw)，可以显著加快调优速度。话虽如此，相同的 Joblib 后端对这些算法的工作方式是一样的。

^(2) 在我们的测试中，XGBoost 的执行时间是 0.15 秒对 14.4 秒，LightGBM 是 0.24 秒对 12.4 秒。

^(3) 这里我们使用了一个现有的 [OpenAI Gym 环境](https://oreil.ly/BSXIK)，所以我们可以直接使用它的名称。

# 第 11 章\. 在 Ray 中使用 GPU 和加速器

虽然 Ray 主要专注于水平扩展，但有时使用像 GPU 这样的特殊加速器可能比仅仅向问题投入更多“常规”计算节点更便宜、更快。GPU 非常适合执行向量化操作，即一次对数据块执行相同的操作。机器学习，更广泛地说，线性代数，是一些主要的用例，^(1) 因为深度学习具有极强的可向量化性。

通常 GPU 资源比 CPU 资源更昂贵，因此 Ray 的架构使得仅在必要时请求 GPU 资源变得容易。要利用 GPU，你需要使用专门的库，由于这些库处理直接内存访问，其结果可能并不总是可序列化的。在 GPU 计算领域，NVIDIA 和（在较小程度上）AMD 是两个主要选择，它们有不同的集成库。

# GPU 擅长什么？

并非每个问题都适合 GPU 加速。GPU 特别擅长同时对许多数据点执行相同的计算。如果一个问题非常适合向量化，那么 GPU 很可能也适合它。

以下是受益于 GPU 加速的常见问题：

*   机器学习

*   线性代数

*   物理模拟



*   图形处理（这并不意外）

GPU 并不适合分支密集型的非向量化工作流，或者数据复制成本与计算成本相当甚至更高的工作流。

# 基础组件

使用 GPU 涉及额外的开销，类似于分发任务的开销（尽管稍快一些）。这种开销源于数据的序列化以及通信，尽管 CPU 和 GPU 之间的连接通常比网络连接更快。与使用 Ray 的分布式任务不同，GPU 没有 Python 解释器。你的高级工具通常会生成或调用原生 GPU 代码，而不是发送 Python lambda 函数。CUDA 和 Radeon Open Compute（ROCm）是与 GPU 交互的两个事实上的底层库，分别来自 NVIDIA 和 AMD。

NVIDIA 率先发布了 CUDA，它迅速获得了许多高级库和工具的支持，包括 TensorFlow。AMD 的 ROCm 起步较慢，尚未获得同等程度的采用。一些高级工具，包括 PyTorch，现在已经集成了 ROCm 支持，但许多其他工具需要使用特殊的 ROCm 分支版本，例如 TensorFlow（`tensorflow-rocm`）或 LAPACK（`rocSOLVER`）。

正确配置基础组件可能出奇地具有挑战性。例如，根据我们的经验，让 NVIDIA GPU Docker 容器在 Linux4Tegra 上与 Ray 一起构建就花了好几天时间。ROCm 和 CUDA 库有支持特定硬件的特定版本，同样，你可能希望使用的高级程序可能也只支持某些版本。如果你在 Kubernetes 或类似的容器化平台上运行，你可以从使用预构建容器（如 NVIDIA 的[CUDA 镜像](https://oreil.ly/klaV4)或 AMD 的[ROCm 镜像](https://oreil.ly/IKLF9)）作为基础中受益。

# 高级库

除非你有特殊需求，否则你可能会发现使用为你生成 GPU 代码的高级库最容易，例如基础线性代数子程序（BLAS）、TensorFlow 或 Numba。你应该尝试将这些库安装在你使用的基础容器或机器镜像中，因为它们在安装过程中通常涉及大量的编译时间。

其中一些库，如 Numba，会动态重写你的 Python 代码。要让 Numba 操作你的代码，你需要在函数上添加一个装饰器（例如，`@numba.jit`）。不幸的是，Ray 不直接支持`numba.jit`和其他动态重写你的函数。相反，如果你使用这样的库，只需按照示例 11-1 所示包装调用即可。

### 示例 11-1\. [简单的 CUDA 示例](https://oreil.ly/xjpkD)

```
from numba import cuda, float32

# CUDA kernel
@cuda.jit
def mul_two(io_array):
    pos = cuda.grid(1)
    if pos < io_array.size:
        io_array[pos] *= 2 # do the computation

@ray.remote
def remote_mul(input_array):
    # This implicitly transfers the array into the GPU and back, which is not free
    return mul_two(input_array)
```

## 注意

类似于 Ray 的分布式函数，这些工具通常会为你处理数据复制，但重要的是要记住，将数据移入和移出 GPU 并非没有成本。由于这些数据集可能很大，大多数库会尝试对相同的数据执行多个操作。如果你有一个重用数据的迭代算法，使用一个 actor 来持有 GPU 资源并将数据保留在 GPU 中可以减少这种成本。

无论你选择哪个库（或者你决定编写自己的 GPU 代码），你都需要确保 Ray 在具有 GPU 的节点上调度你的代码。

# 获取和释放 GPU 及加速器资源

你可以通过在`ray.remote`装饰器中添加`num_gpus`来请求 GPU 资源，这与请求内存和 CPU 的方式非常相似。与 Ray 中的其他资源（包括内存）一样，Ray 中的 GPU 不是保证的，Ray 也不会自动为你清理资源。虽然 Ray 不会自动为你清理内存，但 Python 会（在一定程度上），这使得 GPU 泄漏比内存泄漏更可能发生。

许多高级库不会释放 GPU，除非 Python 虚拟机退出。你可以通过在`ray.remote`装饰器中添加`max_calls=1`来强制 Python 虚拟机在每次调用后退出，从而释放任何 GPU 资源，如示例 11-2 所示。

### 示例 11-2\. [请求和释放 GPU 资源](https://oreil.ly/xjpkD)

```
# Request a full GPU, like CPUs we can request fractional
@ray.remote(num_gpus=1)
def do_serious_work():
# Restart entire worker after each call
@ray.remote(num_gpus=1, max_calls=1)
def do_serious_work():
```

重启的一个缺点是它会移除你重用 GPU 或加速器中现有数据的能力。你可以通过使用长期运行的 actor 来代替函数来解决这个问题，但代价是将这些资源锁定在这些 actor 中。

# Ray 的机器学习库

你也可以配置 Ray 内置的机器学习库以使用 GPU。要让 Ray Train 启动 PyTorch 以使用 GPU 资源进行训练，你需要在`Trainer`构造函数调用中设置`use_gpu=True`，就像你配置工作节点数量一样。Ray Tune 为你提供了更灵活的资源请求，你可以在`tune.run`中指定资源，使用与`ray.remote`相同的字典。例如，要为每个试验使用两个 CPU 和一个 GPU，你可以调用`tune.run(trainable, num_samples=10, resources_per_trial={"cpu": 2, "gpu": 2})`。

# 带有 GPU 和加速器的自动扩缩器

Ray 的自动扩缩器能够理解不同类型的节点，并根据请求的资源选择调度哪种节点类型。这对于 GPU 尤其重要，因为 GPU 往往比其他资源更昂贵（且供应更少）。在我们的集群上，由于我们只有四个带有 GPU 的节点，我们[如下配置](https://oreil.ly/juA4y)自动扩缩器：

```
imagePullSecrets: []
# In practice you _might_ want an official Ray image
# but this is for a bleeding-edge mixed arch cluster,
# which still is not fully supported by Ray's official
# wheels & containers.
image: holdenk/ray-ray:nightly
operatorImage: holdenk/ray-ray:nightly
podTypes:
  rayGPUWorkerType:
    memory: 10Gi
    maxWorkers: 4
    minWorkers: 1
# Normally you'd ask for a GPU but NV auto labeler is...funky on ARM
    CPU: 1
    rayResources:
      CPU: 1
      GPU: 1
      memory: 1000000000
    nodeSelector:
      node.kubernetes.io/gpu: gpu
  rayWorkerType:
    memory: 10Gi
    maxWorkers: 4
    minWorkers: 1
    CPU: 1
  rayHeadType:
    memory: 3Gi
    CPU: 1
```

这样，自动扩缩器就可以分配没有 GPU 资源的容器，从而允许 Kubernetes 将这些 Pod 放置在仅 CPU 的节点上。

# CPU 回退作为设计模式

大多数可以被 GPU 加速的高级库也有 CPU 回退功能。Ray 没有内置的方式来表达 CPU 回退或“如果有 GPU 则使用 GPU”的概念。在 Ray 中，如果你请求一个资源而调度器找不到它，并且自动扩缩器无法为其创建实例，那么函数或 actor 将永远阻塞。通过一点创造力，你可以在 Ray 中构建自己的 CPU 回退代码。

如果你想在集群有 GPU 资源时使用它们，否则回退到 CPU，你需要做一些额外的工作。确定集群是否有可用 GPU 资源的最简单方法是让 Ray 运行一个需要 GPU 的远程任务，然后根据此设置资源，如示例 11-3 所示。

### 示例 11-3\. [如果没有 GPU 则回退到 CPU](https://oreil.ly/xjpkD)



# 请求 GPU 的函数

```python
@ray.remote(num_gpus=1)
def do_i_have_gpus():
    return True

# 最多给它 4 分钟时间，看看我们能否获得一个 GPU
# 我们希望给自动扩缩器一些时间，看看它能否为我们启动一个 GPU 节点。
futures = [do_i_have_gpus.remote()]
ready_futures, rest_futures = ray.wait(futures, timeout=240)

resources = {"num_cpus": 1}
# 如果我们有一个就绪的 future，说明我们的集群中有一个 GPU 节点
if ready_futures:
    resources["num_gpus"] =1

# “展开”资源
@ray.remote(** resources)
def optional_gpu_task():
```

你使用的任何库也需要回退到基于 CPU 的代码。如果它们没有自动这样做（例如，你根据 CPU 或 GPU 调用两个不同的函数，比如 `mul_two_cuda` 和 `mul_two_np`），你可以传递一个布尔值来指示集群是否有 GPU。

> **警告**
>
> 如果 GPU 资源没有被正确释放，这仍然可能导致在 GPU 集群上失败。理想情况下，你应该修复 GPU 释放问题，但在多租户集群上，这可能不是一个选项。你也可以在每个函数内部使用 `try`/`except` 来获取 GPU。

# 其他（非 GPU）加速器

虽然本章大部分内容都集中在 GPU 加速器上，但相同的一般技术也适用于其他类型的硬件加速。例如，Numba 能够利用特殊的 CPU 特性，而 TensorFlow 可以利用张量处理单元（TPU）。在某些情况下，资源可能不需要代码更改，而是通过相同的 API 提供更快的性能，例如配备非易失性内存快速（NVMe）驱动器的机器。在所有这些情况下，你可以配置你的自动扩缩器，以与 GPU 大致相同的方式标记并使这些资源可用。

# 结论

GPU 是加速 Ray 上某些类型工作流的绝佳工具。虽然 Ray 本身没有提供使用 GPU 加速代码的钩子，但它与你可以用于 GPU 计算的各种库集成得很好。其中许多库并非为共享计算而创建，因此重要的是要警惕意外的资源泄漏，尤其是因为 GPU 资源往往更昂贵。

^(1) 另一个顶级用例是加密货币挖矿，但你不需要像 Ray 这样的系统来做这件事。使用 GPU 进行加密货币挖矿导致需求增加，许多显卡以高于标价的价格出售，NVIDIA 一直在[试图通过其最新的 GPU 阻止加密货币挖矿](https://oreil.ly/tG6qH)。

# 第 12 章 企业中的 Ray

在企业环境中部署软件通常会带来额外的要求，尤其是在安全性方面。企业部署往往涉及多个利益相关者，并需要为更大群体的科学家/工程师提供服务。虽然不是必需的，但许多企业集群往往具有某种形式的多租户，以允许更有效地利用资源（包括人力资源，如运营人员）。

# Ray 依赖安全问题

不幸的是，Ray 的默认需求文件引入了一些不安全的库。许多企业环境都有某种容器扫描或类似系统来检测此类问题。^(1) 在某些情况下，你可以简单地删除或升级标记的依赖问题，但当 Ray 将依赖项包含在其 wheel 中时（例如，Apache Log4j 问题），将自己限制在预构建的 wheel 中会有严重的缺点。如果你发现一个 Java 或原生库被标记，你需要使用升级后的版本从源代码重新构建 Ray。Derwen.ai 有一个在 Docker 中执行此操作的示例，位于其 [ray_base 仓库](https://oreil.ly/Qef7S)。

# 与现有工具交互

企业部署通常涉及与现有工具及其产生的数据进行交互。这里的一些潜在集成点是使用 Ray 的数据集通用 Arrow 接口与其他工具交互。当数据“静态”存储时，Parquet 是与其他工具交互的最佳格式。

# 将 Ray 与 CI/CD 工具结合使用

在大型团队中工作时，持续集成和交付（CI/CD）是项目有效协作的重要组成部分。将 Ray 与 CI/CD 结合使用的最简单选项是在本地模式下使用 Ray，并将其视为一个普通的 Python 项目。或者，你可以使用 Ray 的作业提交 API 提交测试作业并验证结果。这可以让你测试超出单机规模的 Ray 作业。无论你是使用 Ray 的作业 API 还是 Ray 的本地模式，你都可以将 Ray 与任何 CI/CD 工具和虚拟环境结合使用。

# 使用 Ray 进行身份验证

Ray 的默认部署使你很容易上手，因此它省略了客户端和服务器之间的任何身份验证。这种缺乏身份验证意味着任何可以连接到你的 Ray 服务器的人都可能提交作业并执行任意代码。通常，企业环境需要比默认配置提供的更高级别的访问控制。

Ray 的 gRPC 端点（不是作业服务器）可以配置为使用传输层安全（TLS）进行客户端和服务器之间的相互身份验证。Ray 在客户端和头节点之间使用与在工作节点之间相同的 TLS 通信机制。

> **警告**
>
> Ray 的 TLS 实现要求客户端拥有私钥。你应该将 Ray 的 TLS 实现视为类似于共享密钥加密，但速度较慢。

另一个适用于作业服务器的选项是让端点不安全，但限制谁可以与端点通信。^(2) 这可以使用入口控制器、网络规则，甚至作为虚拟专用网络（VPN）的集成部分来完成，例如 [Tailscale 为 Grafana 提供的 RBAC 规则示例](https://oreil.ly/M5O7q)。^(3) 值得庆幸的是，Ray 的仪表板——以及扩展的作业服务器端点——已经绑定到 `localhost/127.0.0.1` 并在端口 `8265` 上运行。例如，如果你的 Ray 头节点在 Kubernetes 上使用 Traefik 作为入口，你可以使用基本身份验证公开作业 API，如下所示：

```yaml
apiVersion: traefik.containo.us/v1alpha1
kind: Middleware
metadata:
  name: basicauth
  namespace: ray-cluster
spec:
  basicAuth:
    secret: basic-auth
-
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: longhorn-ingress
  namespace: longhorn-system
annotations:
  traefik.ingress.kubernetes.io/router.entrypoints: websecure
  traefik.ingress.kubernetes.io/router.tls.certresolver: le
  traefik.ingress.kubernetes.io/router.tls: "true"
  kubernetes.io/ingress.class: traefik
  traefik.ingress.kubernetes.io/router.middlewares: ba-ray-cluster@kubernetescrd
        spec:
          rules:
            - host: "mymagicendpoints.pigscanfly.ca"
              http:
                paths:
                - pathType: Prefix
                  path: "/"
                  backend:
                    service:
                      name: ray-head-svc
                      port:
                        number: 8265
```

依赖于限制端点访问的缺点是，任何可以访问该计算机的人都可以向你的集群提交作业，因此它不适用于共享计算资源。

# Ray 上的多租户

开箱即用，Ray 集群支持多个运行中的作业。当所有作业都来自同一用户，并且你不关心隔离作业时，你不需要考虑多租户的影响。

在我们看来，租户隔离不如 Ray 的其他部分发达。Ray 通过将单独的工作节点绑定到作业来实现每个用户的多租户安全，从而减少不同用户之间意外信息泄漏的机会。与 Ray 的执行环境一样，你的用户可以安装不同的 Python 库，但 Ray 不隔离系统级库（例如，CUDA）。



我们倾向于将 Ray 中的租户隔离想象成门上的锁。它的作用是让诚实的人保持诚实，并防止意外泄露。然而，命名资源（如命名 Actor）可以从任何其他作业中被调用。这是命名 Actor 的预期功能，但由于 `cloudpickle` 在 Ray 中被频繁使用，你应该将任何命名 Actor 视为具有*潜在*风险，即允许同一集群上的恶意行为者在你的作业中执行任意代码。

> **警告**
>
> 命名资源破坏了 Ray 的租户隔离。

虽然 Ray 确实提供了一些多租户支持，但我们建议部署多租户 Kubernetes 或 Yarn 集群。多租户自然引出了下一个问题：为数据源提供凭据。

# 数据源的凭据

多租户使数据源的凭据管理变得复杂，因为你无法依赖基于实例的角色/配置文件。通过在运行时环境中添加 `env_vars`，你可以在整个作业中指定凭据。理想情况下，你不应该在源代码中硬编码这些凭据，而是应该从类似 Kubernetes Secret 的地方获取它们，并通过以下方式传播这些值：

```python
ray.init(
                runtime_env={
                    "env_vars": {
                        "AWS_ACCESS_KEY_ID": "key",
                        "AWS_SECRET_ACCESS_KEY": "secret",
                    }
                }
            )
```

你也可以使用相同的技术，通过 `.option` 为每个函数分配凭据（例如，如果只有一个 Actor 应该具有写权限）。然而，在实践中，跟踪不同的凭据可能会变得很麻烦。

# 永久集群与临时集群

部署 Ray 时，你必须在永久集群和临时集群之间做出选择。对于永久集群，多租户问题以及确保自动扩缩器能够缩减（例如，没有挂起的资源）尤为重要。然而，随着越来越多的企业采用 Kubernetes 或其他云原生技术，我们认为临时集群的吸引力将会增加。

## 临时集群

临时集群有许多好处。其中最重要的两个是低成本和不需要多租户集群。临时集群允许在计算完成后完全释放资源。通过配置临时集群，你通常可以避免多租户问题，从而减少运维负担。临时集群使得尝试新版本的 Ray 和新的原生库变得相对轻量级。这也可以防止强制迁移带来的问题，每个团队都可以运行自己的 Ray 版本。^(4)

临时集群也有一些缺点，你在做选择时应该意识到。两个最明显的缺点是：除了应用程序启动时间外，还必须等待集群启动；以及无法使用集群上的缓存/持久化。启动临时集群取决于分配计算资源的能力，根据你的环境和预算，这可能需要从几秒到几天（在云服务出现问题时）。如果你的计算依赖于大量的状态或数据，每次在新集群上启动应用程序时，它都需要读回大量信息，这可能相当缓慢。

## 永久集群

除了成本和多租户问题，永久集群还会带来额外的缺点。永久集群更容易积累配置“工件”，当需要迁移到新集群时，这些工件可能更难重新创建。随着时间的推移，这些集群可能会因为底层硬件老化而变得脆弱。即使在云环境中也是如此，长期运行的实例越来越有可能遇到中断。永久集群中的长期资源最终可能包含需要因监管原因而清除的信息。

永久集群也有重要的、可能有用的好处。从开发者的角度来看，一个优势是能够拥有长期运行的 Actor 或其他资源。从运维的角度来看，永久集群不需要相同的启动时间，所以如果你发现自己需要执行新任务，你不必等待集群变得可用。表 12-1 总结了临时集群和永久集群之间的差异。

**表 12-1. 临时集群与永久集群对比图**

| | 临时/临时集群 | 永久集群 |
| --- | --- | --- |
| **资源成本** | 通常较低，除非运行的工作负载可以在用户之间进行装箱或共享资源 | 当资源泄漏阻止自动扩缩器缩减时成本较高 |
| **库隔离** | 灵活（包括原生） | 仅 venv/Conda 环境级别隔离 |
| **尝试新版本 Ray 的能力** | 是，可能需要为新 API 修改代码 | 开销更高 |
| **最长 Actor 生命周期** | 临时（随集群） | “永久”（不包括集群崩溃/重新部署） |
| **共享 Actor** | 否 | 是 |
| **启动新应用程序的时间** | 可能很长（取决于云） | 不定（如果集群有几乎即时的备用容量；否则取决于云） |
| **数据读取摊销** | 否（每个集群必须读取任何共享数据集） | 可能（如果结构良好） |

在临时集群和永久集群之间做出选择取决于你的用例和要求。在某些部署中，混合使用临时集群和永久集群可以提供正确的权衡。

# 监控

随着组织中 Ray 集群的规模或数量增长，监控变得越来越重要。Ray 通过其内部仪表板或 Prometheus 提供内置的指标报告，尽管 Prometheus 默认是禁用的。

> **注意**
>
> 当你安装 `ray[default]` 时，Ray 的内部仪表板会被安装，但如果你只安装 `ray` 则不会。

当你独自工作或调试生产问题时，Ray 的仪表板非常出色。如果已安装，Ray 会打印一条包含仪表板链接的信息日志消息（例如，`View the Ray dashboard at http://127.0.0.1:8265`）。此外，`ray.init` 的结果包含 `webui_url`，它指向指标仪表板。然而，Ray 的仪表板没有创建警报的能力，因此只有在你知道出了问题时才有帮助。Ray 的仪表板 UI 正在 Ray 2 中升级；图 12-1 显示了旧的仪表板，图 12-2 显示了新的仪表板。

![spwr 1201](img/spwr_1201.png)

**图 12-1. 旧的（2.0 之前）Ray 仪表板**

![spwr 1202](img/spwr_1202.png)

**图 12-2. 新的 Ray 仪表板**

如你所见，新的仪表板并非有机演变而来；相反，它是经过精心设计的，包含了新的信息。两个版本的仪表板都包含有关执行器进程和内存使用情况的信息。新的仪表板还有一个 Web UI，可以通过 ID 查找对象。

> **警告**
>
> 仪表板不应公开暴露，并且相同的端口用于作业 API。

Ray 指标也可以导出到 Prometheus，默认情况下，Ray 会为此选择一个随机端口。你可以通过查看 `ray.init` 结果中的 `metrics_export_port` 来找到该端口，或者在启动 Ray 头节点时使用 `--metrics-export-port=` 指定一个固定端口。Ray 与 Prometheus 的集成不仅提供了与指标可视化工具（如 Grafana）的集成（参见图 12-3），更重要的是，当某些参数超出预定范围时，它增加了警报功能。

![spwr 1203](img/spwr_1203.png)

**图 12-3. Ray 的 Grafana 仪表板示例**^(5)



要获取导出的指标，Prometheus 需要配置要抓取的主机或 Pod。对于使用静态集群的用户，这就像提供一个主机文件一样简单，但对于动态用户，你有[多种选择](https://oreil.ly/RR0kf)。Kubernetes 用户可以使用 [Pod 监控器](https://oreil.ly/85MrY)来配置 Prometheus 的 Pod 抓取。由于 Ray 集群没有一个统一的标签来标识所有节点，因此我们在这里使用两个 Pod 监控器——一个用于头节点，一个用于工作节点。

非 Kubernetes 用户可以使用 Prometheus 的[基于文件的发现](https://oreil.ly/eYXbq)机制，利用 Ray 在头节点上自动生成的文件 `/tmp/ray/prom_metrics_service​_dis⁠covery.json` 来实现此目的。

除了监控 Ray 本身，你还可以在 Ray 内部为你的代码添加监控。你可以将自己的指标添加到 Ray 的 Prometheus 指标中，也可以与 OpenTelemetry 集成。选择正确的指标和监控方式在很大程度上取决于你组织中其他部分使用什么。比较 OpenTelemetry 和 Prometheus 超出了本书的范围。

# 使用 Ray 指标监控你的代码

Ray 的内置指标在报告集群健康状况方面做得非常出色，但我们通常更关心应用程序的健康状况。例如，一个内存使用率低的集群可能看起来很好，但如果所有作业都卡住了，那么我们真正关心的事情（服务用户、训练模型等）并没有发生。幸运的是，你可以向 Ray 添加自己的指标来监控你的应用程序使用情况。

> **提示：** 你添加到 Ray 指标中的指标会作为 Prometheus 指标暴露出来，就像 Ray 的内置指标一样。

Ray 指标支持 `ray.util​.met⁠rics` 中的[计数器](https://oreil.ly/aW2y9)、[仪表](https://oreil.ly/xBLAh)和[直方图](https://oreil.ly/tNiTX)指标类型。这些指标对象是不可序列化的，因为它们引用了 C 对象。你需要在记录任何值之前显式地创建指标。创建新指标时，你可以指定名称、描述和标签。一个常用的标签是指标所使用的 Actor 的名称，用于 Actor 分片。由于它们不可序列化，你需要在 Actor 内部创建和使用它们（如示例 12-1），或者使用[惰性单例模式](https://oreil.ly/zKck9)（如示例 12-2）。

### 示例 12-1\. [在 Actor 内部使用 Ray 计数器](https://oreil.ly/LEzXb)

```python
# 用于报告 Ray 指标的单例

@ray.remote
class MySpecialActor(object):
    def __init__(self, name):
        self.total = 0
        from ray.util.metrics import Counter, Gauge
        self.failed_withdrawls = Counter(
            "failed_withdrawls", description="Number of failed withdrawls.",
            tag_keys=("actor_name",), # 如果你最终要对 Actor 进行分片，这很有用
        )
        self.failed_withdrawls.set_default_tags({"actor_name": name})
        self.total_guage = Gauge(
            "money",
            description="How much money we have in total. Goes up and down.",
            tag_keys=("actor_name",), # 如果你最终要对 Actor 进行分片，这很有用
        )
        self.total_guage.set_default_tags({"actor_name": name})
        self.accounts = {}

    def deposit(self, account, amount):
        if account not in self.accounts:
            self.accounts[account] = 0
        self.accounts[account] += amount
        self.total += amount
        self.total_guage.set(self.total)

    def withdrawl(self, account, amount):
        if account not in self.accounts:
            self.failed_withdrawls.inc()
            raise Exception("No account")
        if self.accounts[account] < amount:
            self.failed_withdrawls.inc()
            raise Exception("Not enough money")
        self.accounts[account] -= amount
        self.total -= amount
        self.total_guage.set(self.total)
```

### 示例 12-2\. [使用全局单例技巧在远程函数中使用 Ray 计数器](https://oreil.ly/LEzXb)

```python
# 用于报告 Ray 指标的单例

class FailureCounter(object):
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            print('Creating the object')
            cls._instance = super(FailureCounter, cls).__new__(cls)
            from ray.util.metrics import Counter
            cls._instance.counter = Counter(
                "failure",
                description="Number of failures (goes up only).")
        return cls._instance

# 这将因除以零而每次失败
@ray.remote
def remote_fun(x):
    try:
        return 10 / x
    except:
        FailureCounter().counter.inc()
        return None
```

OpenTelemetry 在多种语言中都可用，包括 Python。Ray 有一个基本的 OpenTelemetry 实现，但其使用广泛程度不如其 Prometheus 插件。

# 使用 Ray 包装自定义程序

Python 的一个强大功能是能够使用 [subprocess 模块](https://oreil.ly/rRlWj)启动子进程。^(6) 这些进程可以是任何 shell 命令或系统上的任何应用程序。此功能为 Ray 实现提供了许多有趣的选择。其中一个选择（我们将在本文中展示）是能够将任何自定义 Docker 镜像作为 Ray 执行的一部分来运行。^(7) 示例 12-3 演示了如何做到这一点。

### 示例 12-3\. [在 Ray 远程函数中执行 Docker 镜像](https://oreil.ly/gacKK)

```python
ray.init(address='ray://<your IP>:10001')

@ray.remote(num_cpus=6)
def runDocker(cmd):
   with open("result.txt", "w") as output:
       result = subprocess.run(
           cmd,
           shell=True,  # 将单个字符串传递给 shell，让其处理。
           stdout=output,
           stderr=output
       )

   print(f"return code {result.returncode}")
   with open("result.txt", "r") as output:
       log = output.read()
   return log

cmd='docker run --rm busybox echo "Hello world"'

result=runDocker.remote(cmd)
print(f"result: {ray.get(result)}")
```

这段代码包含一个简单的远程函数，它执行一个外部命令并返回执行结果。主函数向它传递一个简单的 `docker run` 命令，然后打印调用结果。

这种方法允许你将任何现有的 Docker 镜像作为 Ray 远程函数执行的一部分来运行，这反过来又允许多语言 Ray 实现，甚至允许执行具有特定库要求的 Python（需要为此远程函数运行创建虚拟环境）。它还允许轻松地将预构建的镜像包含在 Ray 执行中。

运行 Docker 镜像只是在 Ray 内部使用 `subprocess` 的一个有用应用。通常，安装在 Ray 节点上的任何应用程序都可以使用这种方法调用。

# 结论

尽管 Ray 最初是在研究实验室中创建的，但通过本文描述的实现增强，你可以开始将 Ray 引入主流企业计算基础设施。具体来说，请务必执行以下操作：

*   仔细评估这可能带来的安全性和多租户问题。

*   注意与 CI/CD 和可观测性工具的集成。

*   决定你需要永久性还是临时性的 Ray 集群。

这些考虑因素将根据你的企业环境和 Ray 的具体用例而变化。

在本书的这个阶段，你应该已经扎实掌握了所有 Ray 基础知识，并了解了下一步的方向。我们当然希望在 Ray 社区中见到你，并鼓励你查看[社区资源](https://oreil.ly/9xrm8)，包括 [Ray 的 Slack 频道](https://oreil.ly/PnLJO)。如果你想了解如何将 Ray 的各个部分组合起来的一种方式，附录 A 探讨了如何为一个开源卫星通信系统构建后端。



^(1) 一些常见的安全扫描器包括 `Grype`、`Anchore` 和 `Dagda`。

^(2) 使其与 `gRPC` 客户端协同工作更为复杂，因为 Ray 的工作节点需要能够与头节点和 Redis 服务器通信，而使用 `localhost` 进行绑定会破坏这种通信。

^(3) 作者之一有朋友在 Tailscale 工作，当然使用其他解决方案也完全没问题。

^(4) 实际上，我们建议只支持少数几个版本的 Ray，因为它发展非常迅速。

^(5) 配置请参见 `Ray metrics-1650932823424.json`。

^(6) 特别感谢 Michael Behrendt 提出了本节讨论的实现方法。

^(7) 这仅适用于 Ray 节点使用虚拟机上 Ray 安装的云部署。关于如何在 IBM Cloud 和 AWS 上进行此操作，请参阅 附录 B。

# 附录 A. Space Beaver 案例研究：Actors、Kubernetes 及更多

[Space Beaver 项目](https://oreil.ly/IDSzc)（来自 Pigs Can Fly Labs）使用 Swarm 的卫星服务和简单邮件传输协议（SMTP）来提供一种被礼貌地称为“注重价值”（即便宜）的离网消息传递服务。^(1) Space Beaver 核心架构的最初草案是使用 Scala 和 Akka 构建的，但后来我们切换到了使用 Ray。通过使用 Ray 和 Python 代替 Akka 和 Scala，我们能够复用网站的对象关系映射（ORM），并简化了部署。

虽然可以在 Kubernetes 上部署 Akka 应用程序，但（在 Holden 看来）这比使用 Ray 完成相同任务要复杂得多。^(2) 在本附录中，我们将逐步介绍 Space Beaver 后端的总体设计、各个 actor 的代码，并展示如何部署它（以及类似的应用程序）。

> **注意**
> 本案例研究的代码可以在 [Pigs Can Fly Labs GitHub 仓库](https://oreil.ly/cyuw4) 中找到。

# 高层设计

Space Beaver 的核心需求是作为电子邮件（通过 SMTP）、短信（通过 Twilio）和 Swarm 卫星 API 之间的桥梁。其中大多数涉及一些状态，例如运行 SMTP 服务器，但出站邮件消息可以在没有任何状态的情况下实现。图 A-1 展示了设计的粗略轮廓。

![spwr aa01](img/spwr_aa01.png)

**图 A-1. Actor 布局**

# 实现

既然你已经看到了粗略的设计，现在是时候探索如何将你在本书中学到的模式应用到一起，将所有这些整合起来了。

## 出站邮件客户端

出站邮件客户端是无状态的代码部分，因为它为每条出站消息建立一个连接。由于它是无状态的，我们将其实现为一个常规的远程函数，为每个传入请求创建一个。Ray 可以根据需要进行扩展，这取决于传入请求的数量。能够扩展包含电子邮件客户端的远程函数实例数量很有用，因为客户端最终可能会在外部主机上阻塞。

> **提示**
> 调度每个远程函数调用需要一些开销。在我们的案例中，预期的消息速率并不高。如果你对所需的并发性有很好的了解，你应该考虑使用 Ray 的 `multiprocessing.Pool` 来避免函数创建开销。

然而，我们希望序列化一些设置，比如在一个设置类中，因此我们用一个特殊的方法包装了出站邮件客户端函数，以传递自引用，尽管它不是一个 actor，如 示例 A-1 所示。

**示例 A-1. [邮件客户端](https://oreil.ly/9zM1N)**

```python
class MailClient(object):
    """
    Mail Client
    """

    def __init__(self, settings: Settings):
        self.settings = settings

    def send_message(self, *args, **kwargs):
        """
        Wrap send_msg to include settings.
        """
        return self.send_msg.remote(self, *args, **kwargs)

    @ray.remote(retry_exceptions=True)
    def send_msg(self, msg_from: str, msg_to: str, data: str):
        message = MIMEMultipart("alternative")
        message["From"] = msg_from
        message["To"] = msg_to
        message["Subject"] = f"A satelite msg: f{data[0:20]}"
        part1 = MIMEText(data, "plain")
        # Possible later: HTML
        message.attach(part1)

        with SMTP(self.settings.mail_server, port=self.settings.mail_port) as smtp:
            if self.settings.mail_username is not None:
                smtp.login(self.settings.mail_username,
                           self.settings.mail_password)
            logging.info(f"Sending message {message}")
            r = smtp.sendmail(
                msg=str(message),
                from_addr=msg_from,
                to_addrs=msg_to)
            return r
```

另一种合理的方法是使其有状态，并在消息之间保持连接。

## 共享的 Actor 模式和工具

我们系统的其余组件是有状态的，无论是长期网络连接还是数据库连接的上下文。由于用户 actor 需要与所有其他 actor 通信（反之亦然），为了简化发现系统中运行的其他 actor，我们添加了一个 `LazyNamedActorPool`，它结合了命名 actor 和 actor 池的概念（示例 A-2）。^(3)

**示例 A-2. [惰性命名 actor 池](https://oreil.ly/pNolb)**

```python
class LazyNamedPool:
    """
    Lazily constructed pool by name.
    """

    def __init__(self, name, size, min_size=1):
        self._actors = []
        self.name = name
        self.size = size
        self.min_actors = min_size

    def _get_actor(self, idx):
        actor_name = f"{self.name}_{idx}"
        try:
            return [ray.get_actor(actor_name)]
        except Exception as e:
            print(f"Failed to fetch {actor_name}: {e} ({type(e)})")
            return []

    def _get_actors(self):
        """
        Get actors by name, caches result once we have the "full" set.
        """
        if len(self._actors) < self.size:
            return list(flat_map(self._get_actor, range(0, self.size)))

    def get_pool(self):
        new_actors = self._get_actors()
        # Wait for at least min_actors to show up
        c = 0
        while len(new_actors) < self.min_actors and c < 10:
            print(f"Have {new_actors} waiting for {self.min_actors}")
            time.sleep(2)
            new_actors = self._get_actors()
            c = c + 1
        # If we got more actors
        if (len(new_actors) > len(self._actors)):
            self._actors = new_actors
            self._pool = ActorPool(new_actors)
        if len(new_actors) < self.min_actors:
            raise Exception("Could not find enough actors to launch pool.")
        return self._pool
```

我们使用的另一个共享模式是*优雅关闭*，即我们要求 actor 停止处理新消息。一旦 actor 停止接受新消息，队列中的现有消息将被清空——根据需要发送到卫星网络或 SMTP 网络。然后可以删除 actor，而无需持久化和恢复 actor 正在处理的消息。在接下来的邮件服务器中，此模式的实现如 示例 A-3 所示。

**示例 A-3. [停止以进行升级](https://oreil.ly/0PAD1)**



```
async def prepare_for_shutdown(self):
    """
    准备关闭，因此先移除 Pod 标签（如果存在），
    然后停止接受连接。
    """
    if self.label is not None:
        try:
            self.update_label(opp="remove")
            await asyncio.sleep(120)
        except Exception:
            pass
    self.server.stop()
```

## 邮件服务器 Actor

邮件服务器 Actor 负责接受新的入站消息并将其传递给用户 Actor。这通过 `aiosmtpd` 服务器处理器实现，如 示例 A-4 所示。

### 示例 A-4. [邮件服务器消息处理](https://oreil.ly/0PAD1)

```
async def handle_RCPT(self, server, session, envelope, address, rcpt_options):
    """
    RCPT 的回调。这仅接受发给我们的邮件，不进行中继。
    """
    logging.info(f"RCPT to with {address} received.")
    if not address.endswith(f"@{self.domain}"):
        self.emails_rejected.inc()
        return '550 not relaying to that domain'
    # 我们真的想支持多封邮件吗？不知道。
    envelope.rcpt_tos.append(address)
    return '250 OK'

async def handle_DATA(self, server, session, envelope):
    """
    消息数据的回调。
    """
    logging.info(f"Received message {envelope}")
    print('Message for %s' % envelope.rcpt_tos)
    parsed_email = message_from_bytes(envelope.content, policy=policy.SMTPUTF8)
    text = ""
    if "subject" in parsed_email:
        subject = parsed_email["subject"]
        text = f"{subject}\n"
    body = None
    # 你可能会认为 "get_body" 会给我们正文，但...也许不会？唉
    try:
        body = (parsed_email.get_body(preferencelist=('plain', 'html',)).
                get_content())
    except Exception:
        if parsed_email.is_multipart():
            for part in parsed_email.walk():
                ctype = part.get_content_type()
                cdispo = str(part.get('Content-Disposition'))

                # 跳过任何 text/plain (txt) 附件
                if ctype == 'text/plain' and 'attachment' not in cdispo:
                    body = part.get_payload(decode=True)  # 解码
                    break
                # 非多部分 - 即纯文本，无附件，
                # 祈祷好运
        else:
            body = parsed_email.get_payload(decode=True)
    text = f"{text}{body}"
    text = text.replace("\r\n", "\n").rstrip("\n")
    self.emails_forwaded.inc()
    for rcpt in envelope.rcpt_tos:
        message = CombinedMessage(
            text=text,
            to=parseaddr(rcpt)[1].split('@')[0],
            msg_from=envelope.mail_from,
            from_device=False,
            protocol=EMAIL_PROTOCOL)
        self.user_pool.get_pool().submit(
            lambda actor, message: actor.handle_message.remote(message),
            message)
    return '250 Message accepted for delivery'
```

拥有邮件服务器的一个重要部分是外部用户可以连接到服务器。对于 HTTP 服务，例如推理服务器，你可以使用 Ray Serve 来暴露你的服务。然而，邮件服务器使用 SMTP，目前无法通过 Ray Serve 暴露。因此，为了让 Kubernetes 将请求路由到正确的主机，邮件 Actor 会标记自身，如 示例 A-5 所示。

### 示例 A-5. [邮件服务器 Kubernetes 标签](https://oreil.ly/0PAD1)

```
def update_label(self, opp="add"):
    label = self.label
    patch_json = (
        "[{" +
        f""" "op": "{opp}", "path": "/metadata/labels/{label}", """ + 
        f""" "value": "present" """ +
        "}]")
    print(f"Preparing to patch with {patch_json}")
    try:
        kube_host = os.getenv("KUBERNETES_SERVICE_HOST")
        kube_port = os.getenv("KUBERNETES_PORT_443_TCP_PORT", "443")
        pod_namespace = os.getenv("POD_NAMESPACE")
        pod_name = os.getenv("POD_NAME")
        url = f"http://{kube_host}:{kube_port}/api/v1/namespace/" + 
              f"{pod_namespace}/pods/{pod_name}"
        headers = {"Content-Type": "application/json-patch+json"}
        print(f"Patching with url {url}")
        result = requests.post(url, data=patch_json, headers=headers)
        logging.info(f"Got back {result} updating header.")
        print(f"Got patch result {result}")
        if result.status_code != 200:
            raise Exception(f"Got back a bad status code {result.status_code}")
    except Exception as e:
        print(f"Got an error trying to patch with https API {e}")
        patch_cmd = [
            "kubectl",
            "patch",
            "pod",
            "-n",
            pod_namespace,
            pod_name,
            "--type=json",
            f"-p={patch_json}"]
        print("Running cmd:")
        print(" ".join(patch_cmd))
        out = subprocess.check_output(patch_cmd)
        print(f"Got {out} from patching pod.")
    print("Pod patched?")
```

## 卫星 Actor

*卫星 Actor* 与邮件服务器 Actor 类似，不同之处在于它不是接受入站请求，而是通过轮询获取新消息，并且我们也通过它发送消息。轮询就像开车时带着一个六岁的孩子，他不停地问：“我们到了吗？” 只不过在我们的情况下，问题是“你有新消息吗？” 在 Ray 中，异步 Actor 是实现轮询的最佳选择，因为轮询循环会永远运行，但你仍然希望能够处理其他消息。示例 A-6 展示了卫星 Actor 的轮询实现。

### 示例 A-6. [卫星 Actor 轮询](https://oreil.ly/kqkxU)

```
async def run(self):
    print("Prepairing to run.")
    internal_retries = 0
    self.running = True
    while self.running:
        try:
            self._login()
            while True:
                await asyncio.sleep(self.delay)
                await self.check_msgs()
                internal_retries = 0  # 成功时重置重试计数器。
        except Exception as e:
            print(f"Error {e} while checking messages.")
            logging.error(f"Error {e}, retrying")
            internal_retries = internal_retries + 1
            if (internal_retries > self.max_internal_retries):
                raise e
```

这个轮询循环将大部分逻辑委托给 `check_msgs`，如 示例 A-7 所示。

### 示例 A-7. [卫星检查消息](https://oreil.ly/kqkxU)

```
async def check_msgs(self):
    print("Checking messages...")
    res = self.session.get(
        self._getMessageURL,
        headers=self.hdrs,
        params={'count': self._page_request_size, 'status': 0})
    messages = res.json()
    for item in messages:
        # 这是否是我们负责的消息
        if int(item["messageId"]) % self.poolsize == self.idx:
            try:
                await self._process_mesage(item)
            except Exception as e:
                logging.error(f"Error {e} processing {item}")
            self.session.post(
                self._ackMessageURL.format(item['packetId']),
                headers=self.hdrs)
    print("Done!")
```

我们在卫星 Actor 中使用的另一个有趣的模式是，为测试暴露可序列化的结果，但在正常流程中保持数据在更高效的异步表示中。这个模式体现在 示例 A-8 中消息解码的方式。



### 示例 A-8\. [卫星进程消息](https://oreil.ly/kqkxU)

```python
async def _decode_message(self, item: dict) -> AsyncIterator[CombinedMessage]:
    """
    Decode a message. Note: result is not serializable.
    """
    raw_msg_data = item["data"]
    logging.info(f"msg: {raw_msg_data}")
    messagedata = MessageDataPB()  # noqa
    bin_data = base64.b64decode(raw_msg_data)
    # Note: this really does no validation, so if it gets a message instead
    # of MessageDataPb it just gives back nothing
    messagedata.ParseFromString(bin_data)
    logging.info(f"Formatted: {text_format.MessageToString(messagedata)}")
    if (len(messagedata.message) < 1):
        logging.warn(f"Received {raw_msg_data} with no messages?")
    for message in messagedata.message:
        yield CombinedMessage(
            text=message.text, to=message.to, protocol=message.protocol,
            msg_from=item["deviceId"], from_device=True
        )

async def _ser_decode_message(self, item: dict) -> List[CombinedMessage]:
    """
    Decode a message. Serializeable but blocking. Exposed for testing.
    """
    gen = self._decode_message(item)
    # See PEP-0530
    return [i async for i in gen]

async def _process_message(self, item: dict):
    messages = self._decode_message(item)
    async for message in messages:
        self.user_pool.get_pool().submit(
            lambda actor, msg: actor.handle_message.remote(msg),
            message)
```

## 用户 Actor

虽然其他 actor 都是异步的，允许在 actor 内部进行并行处理，但用户 actor 是同步的，因为 ORM 尚不支持异步执行。用户 actor 的代码在示例 A-9 中相对完整地展示，因此你可以看到共享的模式（这些模式在其他 actor 中也使用了，但为了简洁而省略了）。

### 示例 A-9\. [用户 actor](https://oreil.ly/oym1M)

```python
class UserActorBase():
    """
    Base client class for talking to the swarm.space APIs.
    Note: this actor is not async because Django's ORM is not happy with
    async.
    """

    def __init__(self, settings: Settings, idx: int, poolsize: int):
        print(f"Running on {platform.machine()}")
        self.settings = settings
        self.idx = idx
        self.poolsize = poolsize
        self.satellite_pool = utils.LazyNamedPool("satellite", poolsize)
        self.outbound_sms = utils.LazyNamedPool("sms", poolsize)
        self.mail_client = MailClient(self.settings)
        self.messages_forwarded = Counter(
            "messages_forwarded",
            description="Messages forwarded",
            tag_keys=("idx",),
        )
        self.messages_forwarded.set_default_tags(
            {"idx": str(idx)})
        self.messages_rejected = Counter(
            "messages_rejected",
            description="Rejected messages",
            tag_keys=("idx",),
        )
        self.messages_rejected.set_default_tags(
            {"idx": str(idx)})
        print(f"Starting user actor {idx}")

    def _fetch_user(self, msg: CombinedMessage) -> User:
        """
        Find the user associated with the message.
        """
        if (msg.from_device):
            device = Device.objects.get(serial_number=msg.msg_from)
            return device.user
        elif (msg.protocol == EMAIL_PROTOCOL):
            username = msg.to
            print(f"Fetching user {msg.to}")
            try:
                return User.objects.get(username=username)
            except Exception as e:
                print(f"Failed to get user: {username}?")
                raise e
        elif (msg.protocol == SMS_PROTOCOL):
            print(f"Looking up user for phone {msg.to}")
            try:
                return User.objects.get(twillion_number=str(msg.to))
            except Exception as e:
                print(f"Failed to get user: {username}?")
                raise e
        else:
            raise Exception(f"Unhandled protocol? - {msg.protocol}")

    def prepare_for_shutdown(self):
        """
        Prepare for shutdown (not needed for sync DB connection)
        """
        pass

    def handle_message(self, input_msg: CombinedMessage):
        """
        Handle messages.
        """
        print(f"Handling message {input_msg}")
        user = self._fetch_user(input_msg)
        self.messages_forwarded.inc()
        if (input_msg.from_device):
            msg = {
                "data": input_msg.text,
                "msg_from": f"{user.username}@spacebeaver.com",
                "msg_to": input_msg.to
            }
            # Underneath this calls a ray.remote method.
            self.mail_client.send_message(**msg)
        else:
            msg = {
                "protocol": input_msg.protocol,
                "msg_from": input_msg.msg_from,
                "msg_to": user.device.serial_number,
                "data": input_msg.text
            }
            self.satellite_pool.get_pool().submit(
                lambda actor, msg: actor.send_message.remote(**msg),
                msg)

@ray.remote(max_restarts=-1)
class UserActor(UserActorBase):
    """
    Routes messages and checks the user account info.
    """
```

## 注意

Django 是一个流行的 Python Web 开发框架，包含许多组件，包括我们正在使用的 ORM。

## SMS Actor 和 Serve 实现

除了用于卫星和电子邮件网关的 actor 之外，Space Beaver 还使用 Ray Serve 来暴露 `phone-api`，如示例 A-10 所示。

### 示例 A-10\. [使用 Ray Serve 处理入站 SMS](https://oreil.ly/BkdmL)

```python
from messaging.utils import utils
from pydantic import BaseModel, Field
from fastapi import FastAPI, HTTPException, Request
from ray import serve
from messaging.settings.settings import Settings
from messaging.proto.MessageDataPB_pb2 import SMS as SMS_PROTOCOL
from messaging.internal_types import CombinedMessage
from typing import Optional
from twilio.request_validator import RequestValidator

# 1: Define a FastAPI app and wrap it in a deployment with a route handler.
app = FastAPI()

class InboundMessage(BaseModel):
    x_twilio_signature: str
    message_from: str = Field(None, alias='from')
    to: str
    body: str
    msg_type: Optional[str] = Field(None, alias="type")

@serve.deployment(num_replicas=3, route_prefix="/")
@serve.ingress(app)
class PhoneWeb:
    def __init__(self, settings: Settings, poolsize: int):
        self.settings = settings
        self.poolsize = poolsize
        self.user_pool = utils.LazyNamedPool("user", poolsize)
        self.validator = RequestValidator(settings.TW_AUTH_TOKEN)

    # FastAPI will automatically parse the HTTP request for us.
    @app.get("/sms")
    async def inbound_message(self, request: Request, 
    message: InboundMessage) -> str:
        # Validate the message
        request_valid = self.validator.validate(
            request.url,
            request.form,
            request.headers.get('X-TWILIO-SIGNATURE', ''))
        if request_valid:
            internal_message = CombinedMessage(
                text=message.body, to=message.to, protocol=SMS_PROTOCOL,
                msg_from=message.message_from, from_device=False
            )
            self.user_pool.get_pool().submit(
                lambda actor, msg: actor.handle_message.remote(msg), 
                internal_message)
            return ""
        else:
            raise HTTPException(status_code=403, detail="Validation failed.")
```

# 测试

为了便于测试，actor 代码被拆分为一个基类，然后扩展为一个 actor 类。这允许独立于其在 Ray 上的部署来测试邮件服务器，如示例 A-11 所示。

### 示例 A-11\. [独立邮件测试](https://oreil.ly/7RwYR)



# 独立测试与完整 Actor 测试

## 独立测试

```python
class StandaloneMailServerActorTests(unittest.TestCase):
    port = 7779 + 100 * random.randint(0, 9)

    def setUp(self):
        self.port = self.port + 1
        self.actor = mailserver_actor.MailServerActorBase(
            idx=1, poolsize=1, port=self.port, hostname="0.0.0.0",
            label=None)
        self.actor.user_pool = test_utils.FakeLazyNamedPool("u", 1)
        self.pool = self.actor.user_pool.get_pool()

    def tearDown(self):
        self.actor.server.stop()
        self.server = None

    def test_constructor_makes_server(self):
        self.assertEquals(self.actor.server.hostname, "0.0.0.0")

    def test_extract_body_and_connect(self):
        client = Client("localhost", self.port)
        msg_text = "Hi Boop, this is timbit."
        client.sendmail("c@gull.com", "boop@spacebeaver.com",
                        msg_text)
        self.assertEquals(self.pool.submitted[0][1].text, msg_text)
        self.assertEquals(self.pool.submitted[0][1].protocol, EMAIL_PROTOCOL)
        self.assertEquals(self.pool.submitted[0][1].from_device, False)
```

虽然这些独立测试运行开销较小，但进行一些完整的 Actor 测试仍然是个好主意。通常可以通过在测试间复用 Ray 上下文来加速测试（尽管出错时调试会很痛苦），如示例 A-12 所示。

### 示例 A-12. [完整 Actor 测试](https://oreil.ly/VOvbo)

```python
@ray.remote
class MailServerActorForTesting(mailserver_actor.MailServerActorBase):
    def __init__(self, idx, poolsize, port, hostname):
        mailserver_actor.MailServerActorBase.__init__(self, idx, poolsize, 
                                                      port, hostname)
        self.user_pool = test_utils.FakeLazyNamedPool("user", 1)

class MailServerActorTestCases(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        ray.init()

    @classmethod
    def tearDownClass(cls):
        ray.shutdown()

    def test_mail_server_actor_construct(self):
        mailserver_actor.MailServerActor.remote(0, 1, 7587, "localhost")
```

# 部署

虽然 Ray 处理了大部分部署工作，但我们仍需创建一个 Kubernetes 服务，使我们的 SMTP 和 SMS 服务可被访问。在我们的测试集群上，我们通过暴露一个负载均衡器服务来实现这一点，如示例 A-13 所示。

### 示例 A-13. [SMTP 和 SMS 服务](https://oreil.ly/3pGrx)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: message-backend-svc
  namespace: spacebeaver
spec:
  selector:
    mail_ingress: present
  ports:
    - name: smtp
      protocol: TCP
      port: 25
      targetPort: 7420
  type: LoadBalancer
  loadBalancerIP: 23.177.16.210
  sessionAffinity: None
---
apiVersion: v1
kind: Service
metadata:
  name: phone-api-svc
  namespace: spacebeaver
spec:
  selector:
    ray-cluster-name: spacebeaver
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8000
  type: LoadBalancer
  sessionAffinity: None
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: spacebeaver-phone-api-ingress
  namespace: spacebeaver
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
    cert-manager.io/issue-temporary-certificate: "true"
    acme.cert-manager.io/http01-edit-in-place: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
      - phone-api.spacebeaver.com
    secretName: phone-api-tls-secret
  rules:
    - host: "phone-api.spacebeaver.com"
      http:
        paths:
        - pathType: Prefix
          path: "/"
          backend:
            service:
              name: phone-api-svc
              port:
                number: 80
```

如图所示，SMTP 和 SMS 服务使用不同的节点选择器将请求路由到正确的 Pod。

# 结论

Space Beaver 消息后端的 Ray 移植版显著降低了部署和打包的复杂性，同时提高了代码复用率。其中一部分得益于广泛的 Python 生态系统（流行的前端和后端工具），但更多则源于 Ray 的无服务器特性。在 Akka 中实现等效系统需要用户手动安排 Actor 的调度，而在 Ray 中，我们可以将此交给调度器处理。当然，Akka 也有其优势，比如强大的 JVM 生态系统，但希望这个案例研究能向你展示一些使用 Ray 的有趣方式。

^(1) Holden Karau 是 Pigs Can Fly Labs 的管理合伙人，虽然她真心希望你会购买离网消息设备，但她也意识到，阅读编程书籍的人与需要低成本开源卫星电子邮件消息的人的交集非常小。此外，在实践中，[Garmin inReach Mini2](https://oreil.ly/M7DEs)或 Apple 产品可能更适合许多消费者用例。

^(2) 在 Kubernetes 上的 Akka 中，用户需要手动在单独的容器上调度 Actor 并重启 Actor，而 Ray 可以为我们处理这些。

^(3) 另一种解决方案是让主程序或启动程序在创建 Actor 时使用其引用来调用它们。

# 附录 B. 安装和部署 Ray

Ray 的强大之处在于其支持多种部署模型，从单节点部署（允许你在本地实验 Ray）到包含数千台机器的集群。在本地 Ray 安装上开发的相同代码可以在 Ray 的整个安装谱系上运行。在本附录中，我们将展示在撰写本书时评估的一些安装选项。

# 在本地安装 Ray

最简单的 Ray 安装是通过`pip`在本地完成。使用以下命令：

```
pip install -U ray
```

此命令安装运行本地 Ray 程序或在 Ray 集群上启动程序所需的所有代码（参见“使用 Ray 集群”）。该命令安装最新的官方版本。此外，也可以从[每日构建版本](https://oreil.ly/2VzQD)或[特定提交](https://oreil.ly/f9k7H)安装 Ray。还可以在[Conda 环境](https://oreil.ly/1TsIZ)中安装 Ray。最后，你可以按照[Ray 文档](https://oreil.ly/rjane)中的说明从源代码构建 Ray。

# 使用 Ray Docker 镜像

除了在本地机器上原生安装外，Ray 还提供了运行提供的[Docker 镜像](https://oreil.ly/zrvoq)的选项。Ray 项目提供了丰富的[Docker 镜像](https://oreil.ly/0qv77)，针对不同的 Python 版本和硬件选项构建。这些镜像可以通过启动相应的 Ray 镜像来执行 Ray 代码：

```
docker run --rm --shm-size=<shm-size> -t -i <image name>
```

其中`<shm-size>`是 Ray 内部用于其对象存储的内存。一个合理的估计值是使用大约 30%的可用内存；`<image name>`是所使用的镜像名称。

执行此命令后，你将获得一个命令行提示符，可以输入任何 Ray 代码。

# 使用 Ray 集群

虽然本地 Ray 安装对于实验和初步调试非常有用，但 Ray 的真正威力在于其能够在机器集群上运行和扩展。

Ray *集群节点*是基于 Docker 镜像的逻辑节点。Ray 项目提供的 Docker 镜像包含运行逻辑节点所需的所有代码，但不一定包含运行用户应用程序所需的所有代码。这里的问题是，用户的代码可能需要特定的 Python 库，而这些库并非 Ray Docker 镜像的一部分。



为了解决这个问题，Ray 允许在集群安装过程中将特定库安装到节点上。这对于初始测试非常方便，但会显著影响节点的创建性能。因此，在生产环境安装中，通常建议使用基于 Ray 提供的镜像构建的自定义镜像，并添加所需的库。

Ray 提供了两种主要的安装选项：直接在硬件节点或云提供商的虚拟机上安装，以及在 Kubernetes 上安装。这里我们将讨论 Ray 在云提供商和 Kubernetes 上的安装。关于 Ray 在硬件节点上的安装信息，请参阅[Ray 文档](https://oreil.ly/3hYV0)。

官方[文档](https://oreil.ly/mrThY)描述了 Ray 在多个云提供商上的安装，包括 AWS、Azure、Google Cloud、阿里云和自定义云。这里我们将讨论在 AWS（因为它最流行）和 IBM Cloud（因为其中一位合著者在 IBM 工作，其采用独特方法）上的安装。^(1)

## 在 AWS 上安装 Ray

AWS 云安装利用 Boto3 AWS SDK for Python，并需要在`~/.aws/credentials`文件中配置您的 AWS 凭证。^(2)

一旦凭证创建完成并安装了 Boto3，您就可以使用[`ray-aws.yaml`文件](https://oreil.ly/zkodJ)（该文件改编自[Ray GitHub 仓库](https://oreil.ly/h0Un)），通过以下命令在 AWS 上安装 Ray：

```
ray up <your location>/ray-aws.yaml
```

此命令会创建集群。它还提供了一系列有用的命令供您使用：

```
Monitor autoscaling with
    ray exec ~/Projects/Platform-Infrastructure/middleware\
    /ray/install/ray-aws.yaml\
    'tail -n 100 -f /tmp/ray/session_latest/logs/monitor*'
Connect to a terminal on the cluster head:
    ray attach ~/Projects/Platform-Infrastructure/middleware\
    /ray/install/ray-aws.yaml
Get a remote shell to the cluster manually:
    ssh -o IdentitiesOnly=yes\
    -i /Users/boris/Downloads/id.rsa.ray-boris root@52.118.80.225
```

请注意，您看到的 IP 地址将与此处显示的不同。集群创建时，它使用一个防火墙，该防火墙仅允许通过安全 Shell（SSH）连接到集群。如果您想访问集群的仪表板，需要打开端口 8265；对于 gRPC 访问，请使用端口 10001。为此，请在 Amazon Elastic Compute Cloud (EC2) 仪表板中找到您的节点，单击“安全”选项卡，选择安全组，并修改入站规则。图 B-1 显示了一条允许从任何位置访问任何实例端口的新规则。有关入站规则配置的更多信息，请参阅[AWS 文档](https://oreil.ly/MRfib)。

![spwr ab01](img/spwr_ab01.png)

### 图 B-1\. AWS 控制台中的实例视图

根据您的 YAML 文件要求，您只能看到一个主节点，工作节点将根据提交作业的执行需求创建。要验证集群是否正常运行，您可以使用[`localPython.py` on GitHub](https://oreil.ly/OzOQN)中的代码，该代码验证是否可以连接到集群及其节点。

使用 Docker 镜像进行安装的另一种方法是[直接在虚拟机上安装 Ray](https://oreil.ly/k733p)。这种方法的优点是能够轻松地向虚拟机添加额外的软件，这在实际应用中非常有用。一个明显的用例是管理 Python 库。您可以使用基于 Docker 的安装来完成此操作，但随后需要为每个库配置构建 Docker 镜像。在基于虚拟机的方法中，无需创建和管理 Docker 镜像；只需进行适当的`pip`安装即可。此外，您可以在虚拟机上安装应用程序，以便在 Ray 执行中利用它们（参见“用 Ray 包装自定义程序”）。

## 提示

在虚拟机上安装 Ray 需要大量的设置命令，因此 Ray 节点启动可能需要相当长的时间。推荐的方法是启动一次 Ray 集群，创建一个新镜像，然后使用此镜像并移除额外的设置命令。

## 在 IBM Cloud 上安装 Ray

IBM Cloud 安装基于[Gen2 连接器](https://oreil.ly/tIF6Y)，该连接器使 Ray 集群能够部署在 IBM 的 Gen2 云基础设施上。与在 AWS 上安装 Ray 一样，您将从在 YAML 文件中创建集群规范开始。如果您不想手动创建 YAML 文件，可以使用 Lithopscloud 交互式地完成此操作。您可以像平常一样使用`pip`安装 Lithopscloud：

```
pip3 install lithopscloud
```

要使用 Lithopscloud，您首先需要创建一个[API 密钥](https://oreil.ly/ZO9Nv)或重用现有的密钥。使用您的 API 密钥，您可以运行`lithopscloud -o cluster.yaml`来生成`cluster.yaml`文件。启动 Lithopscloud 后，按照问题提示生成文件（您需要使用上下箭头进行选择）。您可以在[GitHub](https://oreil.ly/rQNOx)上找到生成文件的示例。

自动生成文件的局限性在于它为主节点和工作节点使用相同的镜像类型，这并不总是理想的。您通常可能希望为这些节点提供不同的类型。为此，您可以按如下方式修改自动生成的[`cluster.yaml`文件](https://oreil.ly/LqpIl)：

```
available_node_types:
 ray_head_default:
   max_workers: 0
   min_workers: 0
   node_config:
     boot_volume_capacity: 100
     image_id: r006-dd164da8-c4d9-46ba-87c4-03c614f0532c
     instance_profile_name: bx2-4x16
     key_id: r006-d6d823da-5c41-4e92-a6b6-6e98dcc90c8e
     resource_group_id: 5f6b028dc4ef41b9b8189bbfb90f2a79
     security_group_id: r006-c8e44f9c-7159-4041-a7ab-cf63cdb0dca7
     subnet_id: 0737-213b5b33-cee3-41d0-8d25-95aef8e86470
     volume_tier_name: general-purpose
     vpc_id: r006-50485f78-a76f-4401-a742-ce0a748b46f9
   resources:
     CPU: 4
 ray_worker_default:
   max_workers: 10
   min_workers: 0
   node_config:
     boot_volume_capacity: 100
     image_id: r006-dd164da8-c4d9-46ba-87c4-03c614f0532c
     instance_profile_name: bx2-8x32
     key_id: r006-d6d823da-5c41-4e92-a6b6-6e98dcc90c8e
     resource_group_id: 5f6b028dc4ef41b9b8189bbfb90f2a79
     security_group_id: r006-c8e44f9c-7159-4041-a7ab-cf63cdb0dca7
     subnet_id: 0737-213b5b33-cee3-41d0-8d25-95aef8e86470
     volume_tier_name: general-purpose
     vpc_id: r006-50485f78-a76f-4401-a742-ce0a748b46f9
   resources:
     CPU: 8
```

在这里，您定义了两种节点类型：默认主节点和默认工作节点（您可以定义多种工作节点类型，并为每种类型设置最大工作节点数）。因此，您现在可以拥有一个相对较小的主节点（始终运行）和更大的工作节点，这些工作节点将按需创建。

## 提示

如果您查看生成的 YAML 文件，您会注意到它包含大量的设置命令，因此 Ray 节点启动可能需要相当长的时间。推荐的方法是启动一次 Ray 集群，创建一个新镜像，然后使用此镜像并移除设置命令。

YAML 文件生成后，您可以安装 Gen2 连接器以便使用它。运行`pip3 install gen2-connector`。然后，您可以通过运行`ray up cluster.yaml`来创建集群。

与在 AWS 上安装 Ray 类似，此安装会显示一系列有用的命令：

```
Monitor autoscaling with
    ray exec /Users/boris/Downloads/cluster.yaml \
    'tail -n 100 -f /tmp/ray/session_latest/logs/monitor*'
Connect to a terminal on the cluster head:
    ray attach ~/Downloads/cluster.yaml
Get a remote shell to the cluster manually:
    ssh -o IdentitiesOnly=yes -i ~/Downloads/id.rsa.ray-boris root@52.118.80.225
```



要能够访问集群，请务必按照 [IBM Cloud 文档](https://oreil.ly/8oTDR)（图 B-2）打开所需的端口。

![spwr ab02](img/spwr_ab02.png)

### 图 B-2. 显示防火墙规则的 IBM Cloud 控制台

根据你的 YAML 文件要求，你只能看到一个头节点；工作节点将被创建以满足提交作业的执行需求。要验证集群是否正常运行，请执行 [*localPython.py* 脚本](https://oreil.ly/rl5SL)。

## 在 Kubernetes 上安装 Ray

当涉及到在 Kubernetes 上实际安装集群时，Ray 提供了两种基本机制：

### 集群启动器

类似于使用虚拟机的安装，这使得在任何云上部署 Ray 集群变得简单。它将使用云提供商的 SDK 预配一个新实例或机器，执行 shell 命令以使用提供的选项设置 Ray，并初始化集群。

### Ray Kubernetes Operator

这有助于在现有的 Kubernetes 集群上部署 Ray。该 Operator 定义了一个名为 `RayCluster` 的[自定义资源](https://oreil.ly/RTWR9)，它描述了 Ray 集群的期望状态，以及一个[自定义控制器](https://oreil.ly/ADp7y)（Ray Operator），它处理 `RayCluster` 资源并管理 Ray 集群。

## 提示

当你同时使用集群启动器和 Operator 在 Kubernetes 集群上安装 Ray 时，Ray 会利用 Kubernetes 的功能以 Kubernetes Pod 的形式创建新的 Ray 节点。虽然 Ray 自动扩缩器的工作方式相同，但它实际上是从 Kubernetes 集群中“窃取”资源。因此，你的 Kubernetes 集群必须足够大以支持所有 Ray 的资源需求，或者提供其自身的自动扩缩机制。此外，由于 Ray 的节点在这种情况下是作为底层 Kubernetes Pod 实现的，Kubernetes 资源管理器可以随时删除这些 Pod 以获取额外资源。

## 在 kind 集群上安装 Ray

为了演示这两种方法，让我们首先在 [kind（Docker 中的 Kubernetes）集群](https://oreil.ly/qvuAi)上安装和访问 Ray 集群。这个流行的工具使用 Docker 容器“节点”运行本地 Kubernetes 集群，通常用于本地开发。为此，你需要先运行以下命令创建一个集群：

```
kind create cluster
```

这将创建一个具有默认配置的集群。要修改配置，请参阅[配置文档](https://oreil.ly/Rvq54)。一旦集群启动并运行，你可以使用 `ray up` 或 Kubernetes Operator 来创建 Ray 集群。

## 使用 ray up

要使用 `ray up` 创建 Ray 集群，你必须在 YAML 文件中指定资源需求，例如 [*raycluster.yaml*](https://oreil.ly/YGOp5)，该文件改编自 [Ray GitHub 仓库](https://oreil.ly/m2mm2)中的 Ray Kubernetes 自动扩缩器默认值。此文件包含创建 Ray 集群所需的所有信息：

*   关于集群名称和自动扩缩参数的一般信息。

*   关于集群提供者（在我们的例子中是 Kubernetes）的信息，包括创建 Ray 集群节点所需的提供者特定信息。

*   节点特定信息（CPU/内存等）。这还包括节点启动命令列表，包括安装所需的 Python 库。

有了这个文件，创建集群的命令如下所示：

```
ray up <your location>/raycluster.yaml
```

一旦集群创建完成，你可以看到有几个 Pod 正在运行：

```
> get pods -n ray
NAME                   READY   STATUS    RESTARTS   AGE
ray-ray-head-88978     1/1     Running   0          2m15s
ray-ray-worker-czqlx   1/1     Running   0          23s
ray-ray-worker-lcdmm   1/1     Running   0          23s
```

根据我们的 YAML 文件要求，你可以看到一个头节点和两个工作节点。要验证集群是否正常运行，你可以使用以下 [job](https://oreil.ly/swESN)：

```
kubectl create -f <your location>/jobexample.yaml -n ray
```

执行结果类似于：

```
> kubectl logs ray-test-job-bx4xj-4nfbl -n ray
--2021-09-28 15:18:59--  https://raw.githubusercontent.com/scalingpythonml/...
Resolving raw.githubusercontent.com (raw.githubusercontent.com) ...
Connecting to raw.githubusercontent.com (raw.githubusercontent.com) ...
Length: 1750 (1.7K) [text/plain]
Saving to: ‘servicePython.py’

     0K .                                                     100% 9.97M=0s

2021-09-28 15:18:59 (9.97 MB/s) - ‘servicePython.py’ saved [1750/1750]

Connecting to Ray at service ray-ray-head, port 10001
Iteration 0
Counter({('ray-ray-head-88978', 'ray-ray-head-88978'): 30, ...
Iteration 1
……………………………….
Success!
```

一旦你的作业启动，你还可以通过运行以下命令来端口转发 `ray-ray-head` 服务：^(3)

```
kubectl port-forward -n ray service/ray-ray-head 10001
```

然后，使用[本书示例文件中的 *localPython.py* 测试脚本](https://oreil.ly/RV8yx)从你的本地机器连接到它。执行此代码会产生与前面显示相同的结果。

此外，你可以将 ray 服务端口转发到 8265 以查看 Ray 仪表板：

```
kubectl port-forward -n ray service/ray-ray-head 8265
```

完成后，你可以查看 Ray 仪表板（图 B-3）。

![spwr ab03](img/spwr_ab03.png)

### 图 B-3. Ray 仪表板

你可以使用以下命令卸载 Ray 集群：^(4)

```
ray down <your location>/raycluster.yaml
```

## 使用 Ray Kubernetes Operator

对于部署到 Kubernetes 集群，我们也可以使用 Ray Operator，这是推荐的方法。为了简化 Operator 的使用，Ray 提供了一个 [Helm chart](https://oreil.ly/4jjfI)，作为 Ray GitHub 仓库的一部分。在这里，我们没有使用 Helm chart，而是使用几个 YAML 文件来部署 Ray，以使安装更简单一些。

我们的部署分为三个文件：[*operatorcrd.yaml*](https://oreil.ly/wORyi)，包含所有用于创建 CustomResourceDefinition (CRD) 的命令；[*operator.yaml*](https://oreil.ly/RyjD7)，包含所有用于创建 Operator 的命令；以及 [*rayoperatorcluster.yaml*](https://oreil.ly/Ibqbn)，包含所有用于创建集群的命令。这些文件假定 Operator 是在 *ray* 命名空间中创建的。

要安装 Operator 本身，我们需要执行这两个命令：

```
kubectl apply -f <your location>/operatorcrd.yaml
kubectl apply -f <your location>/operator.yaml
```

完成后，使用以下命令确保 Operator Pod 正在运行：

```
> kubectl get pods -n ray
NAME                            READY   STATUS    RESTARTS   AGE
ray-operator-6c9954cddf-cjn9c   1/1     Running   0          110s
```

一旦 Operator 启动并运行，你可以使用以下命令启动集群本身：^(5)

```
kubectl apply -f <your location>/rayoperatorcluster.yaml -n ray
```

这里 *rayoperatorcluster.yaml* 的内容与 *raycluster.yaml* 的内容相似，但格式略有不同。一旦集群启动并运行，你可以使用与之前 `ray up` 描述的相同的验证代码。

## 在 OpenShift 上安装 Ray

OpenShift 是一种 Kubernetes 集群，因此理论上可以使用 Kubernetes Operator 在 OpenShift 集群上安装 Ray。不幸的是，这个安装过程稍微复杂一些。



如果你曾使用过 OpenShift，就会知道默认情况下，OpenShift 中的所有 Pod 都运行在[受限模式](https://oreil.ly/ZkcDY)下。此模式会拒绝访问所有主机功能，并要求 Pod 使用分配给命名空间的唯一标识符（UID）和安全增强型 Linux（SELinux）上下文来运行。

不幸的是，这对于设计为以用户 1000 运行的 Ray Operator 来说并不完全适用。为此，你需要对用于在 kind（以及任何其他纯 Kubernetes 集群）上安装的文件进行几处修改：

*   将 Operator 使用的 `ray-operator-serviceaccount` 服务账户添加到 `anyuid` 模式。这允许用户以任何非 root UID 运行：

    ```
    oc adm policy add-scc-to-user anyuid -z ray-operator-serviceaccount
    ```

*   修改 [`operator.yaml`](https://oreil.ly/eYIht) 以确保 Operator Pod 以用户 1000 运行。

此外，一个[测试任务](https://oreil.ly/R2r8x)也需要稍作修改以用户 1000 运行。这需要创建一个用于运行任务的 `ray-node-serviceaccount` 服务账户，并将此服务账户添加到 `anyuid` 模式，该模式允许用户以任何非 root UID 运行。

# 结论

Ray 提供了丰富的部署选项。在使用 Ray 解决特定问题时，你需要决定哪个选项最适合你的具体情况。

^(1) 为保持透明度：Boris 目前在 IBM 工作，Holden 曾在 IBM 工作。Holden 也曾为 Google、Microsoft 和 Amazon 工作。

^(2) 有关设置 Boto3 配置的信息，请参阅 [“Boto3 Docs 1.24.95” 文档](https://oreil.ly/5A6jE)。

^(3) 理论上，你也可以创建一个 Ingress 来连接到 Ray 集群。不幸的是，在 NGINX Ingress Controller 的情况下，它将无法工作。这里的问题在于 Ray 客户端使用的是不安全的 gRPC，而 NGINX Ingress Controller 仅支持安全的 gRPC 调用。在特定云上使用 Ray 集群时，在将 Ray 的 Head 服务暴露为 Ingress 之前，请检查 Ingress 是否支持不安全的 gRPC。

^(4) 此命令会删除 Pod，但会保留作为集群一部分创建的服务。你需要手动删除服务才能完成彻底清理。

^(5) 尽管文档提到了集群范围的部署 Operator，但它仅适用于部署 Operator 的命名空间。

# 附录 C. 使用 Ray 进行调试

根据你的调试技术，转向分布式系统可能需要一套新的技术。值得庆幸的是，像 Pdb 和 PyCharm 这样的工具允许你连接远程调试器，而 Ray 的本地模式可以在许多其他情况下让你使用现有的调试工具。有些错误发生在 Python 之外，使得调试更加困难，例如容器内存不足（OOM）错误、段错误和其他原生错误。

## 注意

本附录的某些部分与 [*Scaling Python with Dask*](https://oreil.ly/Fk0I6) 共享，因为它们是调试所有类型分布式系统的通用良好建议。

# 使用 Ray 的通用调试技巧

你可能有自己的标准调试技术来处理 Python 代码，本附录并非旨在取代它们。以下是一些在 Ray 中更有意义的通用技巧：

*   将失败的函数分解为更小的函数。由于 `ray.remote` 是在函数块上调度的，更小的函数更容易隔离问题。

*   注意任何无意的范围捕获。

*   采样数据并尝试在本地重现（本地调试通常更容易）。

*   使用 Mypy 进行类型检查。虽然我们并未在所有示例中包含类型，但大量使用类型可以捕获生产代码中棘手的错误。

*   当问题无论是否并行化都会出现时，请在单线程模式下调试你的代码，这样更容易理解发生了什么。

现在，有了这些额外的通用技巧，是时候了解更多关于帮助你进行 Ray 调试的工具和技术了。

# 序列化错误

序列化在 Ray 中扮演着重要角色，但也可能成为头痛的根源，因为微小的更改可能导致意外的变量捕获和序列化失败。值得庆幸的是，Ray 在 `ray.util` 中有一个实用函数 `inspect_serializability`，你可以用它来调试序列化错误。如果你故意定义一个捕获不可序列化数据的函数，如 示例 C-1，你可以运行 `inspect_serializability` 并查看它如何报告失败（如 示例 C-2）。

### 示例 C-1. [错误的序列化示例](https://oreil.ly/eygeJ)

```
pool = Pool(5)

def special_business(x):
    def inc(y):
        return y + x
    return pool.map(inc, range(0, x))
ray.util.inspect_serializability(special_business)
```

### 示例 C-2. 错误的序列化结果

```
=========================================================================
Checking Serializability of <function special_business at 0x7f78802820d0>
=========================================================================
!!! FAIL serialization: pool objects cannot be passed between processes or pickled
Detected 1 global variables. Checking serializability...
    Serializing 'pool' <multiprocessing.pool.Pool state=RUN pool_size=5>...
    !!! FAIL serialization: pool objects cannot be passed between processes ...
...
```

在这个例子中，Ray 检查元素的可序列化性，并指出不可序列化的值 `pool` 来自全局作用域。

# 使用 Ray Local 进行本地调试

在本地模式下使用 Ray 允许你使用习惯的工具，而无需处理设置远程调试的复杂性。我们不会涵盖各种本地 Python 调试工具，因此本节的存在只是为了提醒你，在开始使用本附录其余部分介绍的复杂调试技术之前，先尝试在本地模式下重现问题。

# 远程调试

远程调试可以是一个极好的工具，但需要更多对集群的访问权限，而这可能并不总是可用的。Ray 自己的特殊集成 `ray debug` 工具支持跨整个集群的跟踪。不幸的是，其他远程 Python 调试器一次只能附加到一台机器，因此你不能简单地将调试器指向整个集群。

## 警告

远程调试可能导致巨大的性能变化和安全影响。在集群上启用远程调试之前，通知所有用户非常重要。

如果你控制自己的环境，设置远程调试相对简单，但在企业部署中，你可能会发现启用此功能会遇到阻力。在这些情况下，使用本地集群或请求一个开发集群进行调试是你的最佳选择。

## 提示

对于交互式调试器，你可能需要与系统管理员合作，从集群中暴露额外的端口。

## Ray 的集成调试器（通过 Pdb）

Ray 集成了对使用 Pdb 进行调试的支持，允许你跨集群跟踪代码。你仍然需要更改启动命令（`ray start`）以包含（`ray start --ray-debugger-external`）来加载调试器。在启用 Ray 的外部调试器后，Pdb 将在额外的端口上监听（无需任何身份验证）以供调试器连接。

一旦你的集群配置并启动，你就可以在头节点上启动 Ray 调试器。^(1) 要启动调试器，你只需运行 `ray debug`，然后就可以使用所有你喜欢的 [Pdb 调试命令](https://oreil.ly/mR50g)。

## 其他工具



对于非集成工具，由于每次调用远程函数都可能被调度到不同的工作节点上，你可能会发现（暂时）将无状态函数转换为 actor 会更容易。这确实会影响性能，因此可能不适合生产环境，但这确实意味着重复的调用会被路由到同一台机器上，从而简化调试任务。

## PyCharm

PyCharm 是一款流行的 Python IDE，集成了调试器。虽然它不像 Pdb 那样完全集成，但通过一些简单的修改，你仍然可以使其工作。第一步是将`pydevd-pycharm`包添加到你的容器/依赖项中。然后，在你想要调试的 actor 中，你可以按照示例 C-3 所示启用 PyCharm 调试。

### 示例 C-3. [启用 PyCharm 远程调试](https://oreil.ly/eygeJ)

```python
@ray.remote
class Bloop():

    def __init__(self, dev_host):
        import pydevd_pycharm
        # Requires ability to connect to dev from prod.
        try:
            pydevd_pycharm.settrace(
                dev_host, port=7779, stdoutToServer=True, stderrToServer=True)
        except ConnectionRefusedError:
            print("Skipping debug")
            pass

    def dothing(x):
        return x + 1
```

然后，你的 actor 将从执行器创建一个连接，返回到你的 PyCharm IDE。

## Python 性能分析器

Python 性能分析器可以帮助追踪内存泄漏、热点代码路径以及其他需要处理的重要非错误状态。

从安全角度来看，性能分析器比实时远程调试问题更少，因为它们不需要从你的机器到集群的直接连接。相反，性能分析器运行并生成报告，你可以离线查看。性能分析仍然会引入性能开销，因此在决定是否启用时要小心。

要在执行器上启用 Python 内存分析，你可以将启动命令更改为带有前缀`mprof run -E --include-children, -o memory​_pro⁠file.dat --python`。然后，你可以收集`memory_profile`并在你的机器上用`matplotlib`绘制它们，看看是否有任何异常。

类似地，你可以在`ray execute`中启用函数分析，方法是将启动命令中的`ray start`替换为`echo "from ray.scripts.scripts import main; main()" > launch.py; python -m cProfile -o stats launch.py`。这比使用`mprof`更复杂一些，因为默认的 Ray 启动脚本与`cProfile`配合得不太好，所以你需要创建一个不同的入口点——但从概念上讲，它是等效的。

> **警告**
> 用于基于注释分析的`line_profiler`包与 Ray 配合得不太好，因此你必须使用整个程序的分析。

# Ray 与容器退出码

*退出码*是程序退出时设置的数字代码，除了 0 以外的任何值通常表示失败。这些代码（按照惯例）通常有含义，但并非 100%一致。以下是一些常见的退出码：

- `0`：成功（但经常被错误报告，尤其是在 shell 脚本中）
- `1`：通用错误
- `127`：命令未找到（在 shell 脚本中）
- `130`：用户终止（Ctrl-C 或 kill）
- `137`：内存不足错误*或*`kill -9`（强制终止，不可忽略）
- `139`：段错误（通常是本机代码中的空指针解引用）

你可以用`echo $?`打印出最后运行的命令的退出码。在严格模式下运行的脚本中（如一些 Ray 启动脚本），你可以在传播错误的同时打印出退出码，使用`[raycommand] || (error=$?; echo $error; exit $error)`。^(2)

# Ray 日志

Ray 的日志行为与许多其他分布式应用程序不同。由于 Ray 倾向于在与初始容器启动分开的容器上启动工作进程，^(3)与容器关联的 stdout 和 stderr（大多数情况下）不会包含你需要的调试信息。相反，你可以通过查找 Ray 在`/tmp/ray/session_latest`创建的符号链接所指向的最新会话目录，来访问头节点上的工作容器日志。

# 容器错误

调试容器错误可能特别具有挑战性，因为到目前为止探讨的许多标准调试技术都面临挑战。这些错误的范围可以从常见情况（如 OOM 错误）到更晦涩的情况。区分容器错误或退出的原因可能很困难，因为容器退出有时会删除日志。

在 Kubernetes 上，有时可以通过在日志请求中添加`-p`（例如`kubectl logs -p`）来获取已退出容器的日志。你还可以配置`terminationMessagePath`指向一个包含有关终止退出信息的文件。如果你的 Ray 工作节点正在退出，自定义 Ray 容器启动脚本以添加更多日志可能是有意义的。常见的额外日志类型包括来自*syslog*或*dmesg*的最后几行（寻找 OOM）到一个文件位置，你可以在以后用于调试。

最常见的容器错误类型——本机内存泄漏——可能具有挑战性。像[Valgrind](https://oreil.ly/8E9iG)这样的工具有时可以追踪本机内存泄漏。使用 Valgrind 等工具的细节超出了本书的范围，因此请查看[Python Valgrind 文档](https://oreil.ly/jzRwT)。你可能想尝试的另一个“技巧”是有效地对你的代码进行二分查找；由于本机内存泄漏最常发生在库调用中，你可以尝试注释掉它们并运行测试，看看哪个库调用是泄漏的来源。

# 本机错误

本机错误和核心转储可能具有挑战性，原因与容器错误相同。由于这些类型的错误通常导致容器退出，访问调试信息可能变得具有挑战性。对此的一个“快速”解决方案是在 Ray 启动脚本（在失败时）添加`sleep`，这样你就可以连接到容器（例如`[raylaunchcommand] || sleep 100000`）并使用本机调试工具。

然而，访问容器的内部可能说起来容易做起来难。在许多生产环境中，出于安全原因，你可能无法获得远程访问权限（例如在 Kubernetes 上使用`kubectl exec`）。如果是这种情况，你可以（有时）在容器规范中添加一个关闭脚本，将核心文件复制到容器关闭后仍然存在的位置（例如 s3、HDFS 或 NFS）。

# 结论

在 Ray 中开始使用调试工具时，你会多做一些工作，如果可能的话，Ray 的本地模式为远程调试提供了一个很好的替代方案。你可以利用 Ray actor 使远程函数的调度更具可预测性，从而更容易知道在哪里连接你的调试工具。并非所有错误都是平等的，有些错误，如本机代码中的段错误，尤其难以调试。祝你好运，找到 bug！我们相信你。

^(1) Ray 有`ray attach`命令可以创建到头节点的 SSH 连接；但是，并非所有头节点都有 SSH 服务器。在 Kubernetes 上的 Ray 上，你可以通过运行`kubectl exec -it -n [rayns] [podname] – /bin/bash`来访问头节点。每个集群管理器在这里略有不同，因此你可能需要查看集群管理器的文档。

^(2) 在哪里配置此更改的确切细节取决于所使用的集群管理器。对于使用自动扩展器的 Kubernetes 上的 Ray，你可以更改`workerStartRayCommands`。对于 AWS 上的 Ray，更改`worker_start_ray_commands`，等等。

^(3) 这是通过`ssh`或`kubectl exec`完成的。

# 索引

## 符号

- `@numba.jit`，更高级的库




### A

*   `@ray.remote`，创建基本的 Ray 远程 Actor，创建基本的 Ray 远程 Actor，创建基本的 Ray 远程 Actor

*   `@serve.deployment`，部署

*   `@virtual_actor`，虚拟 Actor

*   `@workflow.step`，工作流原语，构建工作流

*   加速器，在 Ray 中使用 GPU 和加速器

    *   （另请参阅 GPU）

    *   与自动扩缩器，支持 GPU 和加速器的自动扩缩器-支持 GPU 和加速器的自动扩缩器

    *   非 GPU，其他（非 GPU）加速器

    *   请求和释放资源，获取和释放 GPU 与加速器资源-获取和释放 GPU 与加速器资源

*   Actor 框架，它在生态系统中的位置？

*   Actor 模型，理解 Actor 模型-理解 Actor 模型

*   Actor 池，通过其进行扩展，扩展 Ray 远程 Actor-扩展 Ray 远程 Actor

*   Actor（参见远程 Actor；虚拟 Actor）

*   聚合

    *   在 Dask 中，聚合-聚合

    *   在数据集上，数据 Hello World-数据 Hello World

    *   使用 `GroupedDataset`，使用内置的 Ray Dataset 操作

*   Airflow，工作流调度

*   Amazon Web Services (AWS)，安装 Ray，在 AWS 上安装 Ray-在 AWS 上安装 Ray

*   AMD，ROCm 库，构建模块

*   注解，向其添加参数，向注解添加参数-部署的资源要求

*   Apache Airflow，工作流调度

*   Apache Arrow

    *   组件，创建和保存 Ray Dataset

    *   Dataset API，数据 Hello World

    *   使用其进行序列化，Apache Arrow

*   Apache Camel，超越 Kafka

*   Apache Kafka

    *   API，Kafka API-Kafka API

    *   解释，Kafka 基本概念-Kafka 基本概念

    *   与 Ray 一起实现，在 Ray 中使用 Kafka-在 Ray 中使用 Kafka

    *   安装，Apache Kafka

    *   消息格式，Kafka API

    *   扩展实现，扩展我们的实现-扩展我们的实现

    *   有状态流处理

        *   基于键的方法，基于键的方法-基于键的方法

        *   与键无关的方法，与键无关的方法

*   Apache Spark

    *   使用其进行大数据处理，使用 Spark 进行大数据处理

    *   Ray 与之对比，大数据 / 可扩展 DataFrame

    *   信息资源，在 Ray Dataset 上使用工具

*   应用程序内存，资源 / 垂直扩展

*   应用程序级任务错误，Ray 远程函数基础

*   应用程序

    *   部署，使用 Ray Job API 部署 Ray 应用程序-使用 Ray Job API 部署 Ray 应用程序

    *   在企业部署中监控，使用 Ray Metrics 为代码添加监控-使用 Ray Metrics 为代码添加监控

    *   要求，远程函数

    *   流式（参见流式应用程序）

    *   使用 Ray 包装自定义程序，使用 Ray 包装自定义程序-使用 Ray 包装自定义程序

*   Ray 架构，容错

*   ARM，为 ARM 安装 Ray，为 ARM 安装（从源码）-为 ARM 安装（从源码）

*   Arrow

    *   组件，创建和保存 Ray Dataset

    *   Dataset API，数据 Hello World

    *   使用其进行序列化，Apache Arrow

*   异步执行，扩展 Ray 远程 Actor-扩展 Ray 远程 Actor

*   异步句柄，部署

*   异步，定义，远程函数

*   企业部署中的身份验证，使用 Ray 进行身份验证-使用 Ray 进行身份验证

*   自动扩缩器，你可以在哪里运行 Ray？

    *   功能，自动扩缩器-自动扩缩器

    *   支持 GPU，支持 GPU 和加速器的自动扩缩器-支持 GPU 和加速器的自动扩缩器

*   AWS (Amazon Web Services)，安装 Ray，在 AWS 上安装 Ray-在 AWS 上安装 Ray

### B

*   贝叶斯优化（超参数调优），使用 Ray 进行超参数调优

*   最佳实践

    *   远程 Actor，Ray 远程 Actor 最佳实践

    *   远程函数，Ray 远程最佳实践-Ray 远程最佳实践

*   大数据，大数据 / 可扩展 DataFrame，使用 Spark 进行大数据处理

*   阻塞式求值，数据 Hello World

*   提升算法，在 Ray 中使用提升算法

    *   LightGBM，使用 LightGBM-使用 LightGBM

    *   XGBoost，使用 XGBoost-使用 XGBoost

*   广播连接，多 DataFrame 内部机制

### C

*   Camel，超越 Kafka

*   取消任务，Ray 远程函数基础

*   链式任务，嵌套和链式任务-嵌套和链式任务

*   CI/CD 工具，使用其进行企业部署，在 Ray 中使用 CI/CD 工具

*   类，序列化，cloudpickle-cloudpickle

*   云提供商，安装 Ray，使用 Ray 集群-在 IBM Cloud 上安装 Ray





*   `cloudpickle`，`cloudpickle`-`cloudpickle`

*   集群，你可以在哪里运行 Ray？

    *   （另请参阅 Kafka）

    *   集群节点，使用 Ray 集群

    *   集群编排器，它在生态系统中的位置？

    *   连接到，使用 Ray 运行你的代码

    *   创建，你可以在哪里运行 Ray？

    *   解释，你可以在哪里运行 Ray？-你可以在哪里运行 Ray？

    *   安装 Ray，使用 Ray 集群-在 OpenShift 上安装 Ray

    *   企业部署中的监控，监控-监控

    *   永久性与临时性，永久性集群与临时性集群-永久性集群

*   组合远程函数，Ray 远程函数的组合-Ray 远程函数的组合

*   部署的组合，部署组合-部署组合

*   并发，通过 Actor 进行扩展，扩展 Ray 远程 Actor-扩展 Ray 远程 Actor

*   Conda 环境，在其中安装 Ray，为 x86 和 M1 ARM 安装

*   条件步骤，构建工作流，使用条件步骤构建工作流

*   连接到集群，使用 Ray 运行你的代码

*   Kafka 中的消费者组，Kafka 基本概念

*   容器错误，容器错误

*   将数据集转换为本地对象，使用本地工具

*   CPU 回退，CPU 回退作为一种设计模式-CPU 回退作为一种设计模式

*   数据源的凭据，数据源的凭据

*   CUDA 库，构建模块

*   自定义应用程序，使用 Ray 进行封装，使用 Ray 封装自定义程序-使用 Ray 封装自定义程序

### D

*   Dask，使用 Dask 实现类似 pandas 的 DataFrame-使用 Dask 实现类似 pandas 的 DataFrame

    *   聚合，聚合-聚合

    *   组件，使用 Dask 实现类似 pandas 的 DataFrame

    *   完全并行操作，完全并行操作-完全并行操作

    *   完全洗牌，完全洗牌与分区

    *   索引，索引

    *   局限性，哪些功能不适用-哪些其他功能有所不同

    *   多个 DataFrame，使用多个 DataFrame-缺失的功能

    *   分区，分区-分区

    *   滚动窗口，滚动窗口和 map_overlap

    *   设置，使用 Ray Datasets 与不同工具

    *   洗牌，洗牌

*   数据局部性，放置组：组织你的任务和 Actor

*   数据处理框架，它在生态系统中的位置？

*   数据源，凭据，数据源的凭据

*   DataFrame，大数据 / 可扩展 DataFrame

    *   在 Dask 中，使用 Dask 实现类似 pandas 的 DataFrame-使用 Dask 实现类似 pandas 的 DataFrame

        *   聚合，聚合-聚合

        *   完全并行操作，完全并行操作-完全并行操作

        *   完全洗牌，完全洗牌与分区

        *   索引，索引

        *   局限性，哪些功能不适用-哪些其他功能有所不同

        *   多个 DataFrame，使用多个 DataFrame-缺失的功能

        *   分区，分区-分区

        *   滚动窗口，滚动窗口和 map_overlap

        *   洗牌，洗牌

    *   在 Modin 中，使用 Modin 实现类似 pandas 的 DataFrame

*   数据集，使用 Ray 处理高级数据

    *   （另请参阅 Ray Datasets）

    *   内置 Ray 操作，使用内置的 Ray Dataset 操作-使用内置的 Ray Dataset 操作

    *   转换为本地对象，使用本地工具

    *   创建，数据 Hello World-数据 Hello World，创建和保存 Ray Datasets-创建和保存 Ray Datasets

    *   使用 Dask，使用 Dask 实现类似 pandas 的 DataFrame-使用 Dask 实现类似 pandas 的 DataFrame

        *   聚合，聚合-聚合

        *   完全并行操作，完全并行操作-完全并行操作

        *   完全洗牌，完全洗牌与分区

        *   索引，索引

        *   局限性，哪些功能不适用-哪些其他功能有所不同

        *   多个 DataFrame，使用多个 DataFrame-缺失的功能

        *   分区，分区-分区

        *   滚动窗口，滚动窗口和 map_overlap

        *   洗牌，洗牌

    *   实现，实现 Ray Datasets

    *   使用 Modin，使用 Modin 实现类似 pandas 的 DataFrame

    *   设置以供使用，使用 Ray Datasets 与不同工具-使用 Ray Datasets 与不同工具

    *   使用 Spark，使用 Spark 处理大数据

*   使用 Ray 进行调试





### E

*   Ray 在生态系统中的位置，它在生态系统中的位置？-它在生态系统中的位置？

*   Dask 中的尴尬并行操作，尴尬并行操作-尴尬并行操作

*   企业部署

    *   应用监控，使用 Ray 指标为代码添加监控-使用 Ray 指标为代码添加监控

    *   身份验证，使用 Ray 进行身份验证-使用 Ray 进行身份验证

    *   与 CI/CD 工具集成，将 Ray 与 CI/CD 工具结合使用

    *   集群监控，监控-监控

    *   数据源凭证，数据源的凭证

    *   依赖安全，Ray 依赖安全问题

    *   与现有工具交互，与现有工具交互

    *   多租户，Ray 上的多租户-Ray 上的多租户

    *   永久集群与临时集群，永久集群与临时集群-永久集群

    *   封装自定义程序，使用 Ray 封装自定义程序-使用 Ray 封装自定义程序

*   RLlib 中的环境，使用 Ray 进行强化学习

*   临时集群与永久集群，永久集群与临时集群-永久集群

*   错误（参见使用 Ray 进行调试）

*   事件溯源，实现 Actor 的持久化

*   事件

    *   连接到工作流，触发工作流（连接到事件）-触发工作流（连接到事件）

    *   定义，工作流原语

*   异常

    *   处理，创建一个基本的 Ray 远程 Actor，处理异常

    *   抛出，创建一个基本的 Ray 远程 Actor

*   退出码，Ray 和容器退出码-Ray 和容器退出码

*   使用虚拟 Actor 扩展动态工作流，使用虚拟 Actor 扩展动态工作流-使用虚拟 Actor 扩展动态工作流

### F

*   FastAPI，使用 FastAPI 实现请求路由，使用 FastAPI 实现请求路由

*   容错，Ray 远程函数基础，容错-容错

*   全量 Shuffle，全量 Shuffle 和分区

*   函数（参见远程函数）

### G

*   GCS（全局控制存储），你可以在哪里运行 Ray？

    *   Actor 生命周期，创建一个基本的 Ray 远程 Actor

    *   容错，容错

*   全局调度器，放置组：组织你的任务和 Actor

*   GPU（图形处理单元）





### G

*   使用自动扩缩器，支持 GPU 和加速器的自动扩缩器-支持 GPU 和加速器的自动扩缩器
*   CPU 回退，CPU 回退作为设计模式-CPU 回退作为设计模式
*   高级库，高级库-高级库
*   底层库，基础构建模块
*   机器学习库，Ray 的机器学习库
*   请求和释放资源，获取和释放 GPU 与加速器资源-获取和释放 GPU 与加速器资源
*   何时使用，在 Ray 中使用 GPU 和加速器-GPU 擅长什么？
*   Space Beaver 案例研究中的优雅关闭，共享 Actor 模式与实用工具
*   图形处理单元（参见 GPU）
*   网格搜索（超参数调优），使用 Ray 进行超参数调优
*   GroupedDataset，数据 Hello World
*   gRPC，Apache Arrow

### H

*   句柄，类型，部署
*   处理
    *   工作流中的持久性保证，处理持久性保证
    *   异常，创建基本的 Ray 远程 Actor，处理异常
*   硬件节点，安装 Ray，使用 Ray 集群
*   哈希连接，多 DataFrame 内部机制
*   头节点，你可以在哪里运行 Ray？-你可以在哪里运行 Ray？
    *   容错，容错
*   GPU 高级库，高级库-高级库
*   高性能计算（HPC）系统，它在生态系统中的位置？
*   远程 Actor 的水平扩展，扩展 Ray 远程 Actor-扩展 Ray 远程 Actor
*   HPC（高性能计算）系统，它在生态系统中的位置？
*   超参数调优，使用 Ray 进行超参数调优-使用 Ray 进行超参数调优

### I

*   IBM Cloud，安装 Ray，在 IBM Cloud 上安装 Ray-在 IBM Cloud 上安装 Ray
*   索引，索引
*   inspect_serializability，序列化错误
*   安装
    *   Apache Kafka，Apache Kafka
    *   Ray，安装
        *   在云提供商上，使用 Ray 集群-在 IBM Cloud 上安装 Ray
        *   在集群上，使用 Ray 集群-在 OpenShift 上安装 Ray
        *   在 Conda 环境中，为 x86 和 M1 ARM 安装
        *   直接在虚拟机上，在 AWS 上安装 Ray
        *   使用 Docker 镜像，使用 Ray Docker 镜像-使用 Ray Docker 镜像
        *   在 kind 集群上，在 kind 集群上安装 Ray
        *   在 Kubernetes 上，在 Kubernetes 上安装 Ray-在 Kubernetes 上安装 Ray
        *   在 OpenShift 上，在 OpenShift 上安装 Ray
        *   使用 pip 命令，为 x86 和 M1 ARM 安装，本地安装 Ray
        *   使用 Ray Kubernetes operator，使用 Ray Kubernetes Operator-使用 Ray Kubernetes Operator
        *   使用 ray up 命令，使用 ray up-使用 ray up
        *   从源码安装，从源码为 ARM 安装-从源码为 ARM 安装
*   集成调试器，Ray 的集成调试器（通过 Pdb）
*   将工作流与其他原语集成，将工作流与其他 Ray 原语集成-将工作流与其他 Ray 原语集成
*   交互性，交互式

### J

*   作业 API，使用 Ray Job API 部署 Ray 应用程序-使用 Ray Job API 部署 Ray 应用程序
*   Joblib，在 Ray 中使用 scikit-learn-在 Ray 中使用 scikit-learn

### K

*   Kafka
    *   API，Kafka API-Kafka API
    *   解释，Kafka 基本概念-Kafka 基本概念
    *   使用 Ray 实现，在 Ray 中使用 Kafka-在 Ray 中使用 Kafka
    *   安装，Apache Kafka
    *   消息格式，Kafka API
    *   扩展实现，扩展我们的实现-扩展我们的实现
    *   有状态流处理
        *   基于键的方法，基于键的方法-基于键的方法
        *   与键无关的方法，与键无关的方法
*   键/值对，在 Kafka 中，Kafka 基本概念
*   kind（Docker 中的 Kubernetes）集群，安装 Ray，在 kind 集群上安装 Ray
*   Kubernetes，安装 Ray，在 Kubernetes 上安装 Ray-在 Kubernetes 上安装 Ray

### L

*   库
    *   高级库，高级库-高级库
    *   底层库，基础构建模块
    *   机器学习库，GPU 使用，Ray 的机器学习库
*   LightGBM，在 Ray 中使用提升算法，使用 LightGBM-使用 LightGBM
*   Lightning，在 Ray 中使用 PyTorch-在 Ray 中使用 PyTorch
*   加载数据，创建和保存 Ray 数据集-创建和保存 Ray 数据集
*   本地调试，使用 Ray Local 进行本地调试
*   本地对象，将数据集转换为，使用本地工具
*   本地调度器，放置组：组织你的任务和 Actor
*   日志，Ray 日志
*   丢失的对象，Ray 对象





### M

*   `M1` ARM，安装 Ray，为 x86 和 M1 ARM 安装

*   机器学习 (ML)，机器学习

    *   提升算法，在 Ray 中使用提升算法

        *   `LightGBM`，使用 LightGBM-使用 LightGBM

        *   `XGBoost`，使用 XGBoost-使用 XGBoost

    *   超参数调优，使用 Ray 进行超参数调优-使用 Ray 进行超参数调优

    *   `Lightning`，在 Ray 中使用 PyTorch-在 Ray 中使用 PyTorch

    *   `PyTorch`，在 Ray 中使用 PyTorch-在 Ray 中使用 PyTorch

    *   强化学习，使用 Ray 进行强化学习-使用 Ray 进行强化学习

    *   `scikit-learn`，在 Ray 中使用 scikit-learn-在 Ray 中使用 scikit-learn

*   邮件服务器 Actor（Space Beaver 案例研究），邮件服务器 Actor-邮件服务器 Actor

*   管理

    *   依赖项，使用运行时环境管理依赖项-使用运行时环境管理依赖项

    *   工作流，管理工作流-管理工作流

*   `map_batches` 函数，使用内置的 Ray Dataset 操作-使用内置的 Ray Dataset 操作

*   `map_overlap` 函数，滚动窗口和 map_overlap

*   Ray 上的 `Mars`，大数据 / 可扩展 DataFrame

*   `Kafka` 中的编组，Kafka API

*   Ray 中的内存使用，资源 / 垂直扩展

*   `Kafka` 中的消息格式，Kafka API

*   消息系统与分布式日志系统，Kafka 基本概念-Kafka 基本概念

*   工作流的元数据，使用工作流元数据-使用工作流元数据

*   指标（参见企业部署中的监控）

*   微服务

    *   Actor 类型，理解 Ray 中的微服务架构

    *   部署

        *   向注解添加参数，向注解添加参数-部署的资源要求

        *   组合，部署组合-部署组合

        *   解释，部署-部署

        *   使用 `FastAPI` 进行请求路由，使用 FastAPI 实现请求路由

    *   模型服务

        *   示例，简单模型服务示例-简单模型服务示例

        *   要求，模型服务实现的注意事项-模型服务实现的注意事项

        *   推测执行，使用 Ray 微服务框架进行推测性模型服务-使用 Ray 微服务框架进行推测性模型服务

*   ML（机器学习），机器学习

    *   提升算法，在 Ray 中使用提升算法

        *   `LightGBM`，使用 LightGBM-使用 LightGBM

        *   `XGBoost`，使用 XGBoost-使用 XGBoost

    *   超参数调优，使用 Ray 进行超参数调优-使用 Ray 进行超参数调优

    *   `Lightning`，在 Ray 中使用 PyTorch-在 Ray 中使用 PyTorch

    *   `PyTorch`，在 Ray 中使用 PyTorch-在 Ray 中使用 PyTorch

    *   强化学习，使用 Ray 进行强化学习-使用 Ray 进行强化学习

    *   `scikit-learn`，在 Ray 中使用 scikit-learn-在 Ray 中使用 scikit-learn

*   ML 库，GPU 使用，Ray 的 ML 库

*   模型服务

    *   示例，简单模型服务示例-简单模型服务示例

    *   要求，模型服务实现的注意事项-模型服务实现的注意事项

    *   推测执行，使用 Ray 微服务框架进行推测性模型服务-使用 Ray 微服务框架进行推测性模型服务

*   `Modin`，使用 Modin 实现类似 pandas 的 DataFrame

*   企业部署中的监控

    *   应用监控，使用 Ray 指标为代码添加检测-使用 Ray 指标为代码添加检测

    *   集群监控，监控-监控

*   `Dask` 中的多个 DataFrame，使用多个 DataFrame-缺失功能

*   多进程，远程函数

*   多租户，Ray 上的多租户-Ray 上的多租户

### N

*   命名 Actor

    *   创建，创建基本的 Ray 远程 Actor

    *   在 Space Beaver 案例研究中，共享 Actor 模式和实用程序

*   命名空间，命名空间

*   原生错误，原生错误

*   嵌套并行，远程 Ray 函数的组合-远程 Ray 函数的组合

*   嵌套任务，嵌套和链式任务-嵌套和链式任务

*   `Numba`，高级库，其他（非 GPU）加速器

*   `NVIDIA`，`CUDA` 库，构建模块

### O

*   对象存储，你可以在哪里运行 Ray？

*   `ObjectRefs`，Ray 对象

*   对象（工作流原语）

    *   定义，工作流原语

    *   使用示例，工作流、步骤和对象-工作流、步骤和对象

*   `OpenMP`，使用 XGBoost，使用 LightGBM





### O

*   `OpenShift`，安装 `Ray`，在 OpenShift 上安装 Ray

*   出站邮件客户端（Space Beaver 案例研究），出站邮件客户端-出站邮件客户端

*   远程函数的所有者，Ray 远程函数基础

### P

*   `pandas`，使用 Dask 实现类似 pandas 的 DataFrame

    *   （另请参阅 `Dask`；`DataFrames`）

    *   与 `Modin` 一起使用，使用 Modin 实现类似 pandas 的 DataFrame

    *   信息资源，在 Ray Datasets 上使用工具

    *   支持情况，大数据 / 可扩展 DataFrame

*   并行化框架，它在生态系统中的位置？

*   并行化远程函数，Sleepy 任务-Sleepy 任务

*   参数，添加到注解中，向注解添加参数-部署的资源要求

*   分区连接，多 DataFrame 内部机制

*   分区，在 Ray Datasets 上使用工具

    *   在 `Dask` 中，分区-分区

*   `Pdb`，通过其进行集成调试，Ray 的集成调试器（通过 Pdb）

*   永久集群与临时集群，永久集群与临时集群-永久集群

*   持久性，在远程 Actor 中实现，实现 Actor 的持久性-实现 Actor 的持久性

*   序列化，序列化/序列化

*   `pip` 命令，安装 `Ray`，为 x86 和 M1 ARM 安装，本地安装 Ray

*   流水线化，远程 Ray 函数的组合-远程 Ray 函数的组合

*   放置组，放置组：组织你的任务和 Actor-放置组：组织你的任务和 Actor

*   `RLlib` 中的策略，使用 Ray 进行强化学习

*   轮询，卫星 Actor-卫星 Actor

*   原语

    *   使用示例，工作流、步骤和对象-工作流、步骤和对象

    *   与工作流集成，将工作流与其他 Ray 原语集成-将工作流与其他 Ray 原语集成

    *   类型，工作流原语-工作流原语

*   问题空间，`Ray` 在其中，它在生态系统中的位置？-它在生态系统中的位置？

*   性能分析器，Python 性能分析器-Python 性能分析器

*   `PyCharm`，PyCharm

*   `Python` 性能分析器，Python 性能分析器-Python 性能分析器

*   `PyTorch`，将 PyTorch 与 Ray 一起使用-将 PyTorch 与 Ray 一起使用

### R

*   随机搜索（超参数调优），使用 Ray 进行超参数调优

*   `Ray`

    *   架构，容错

    *   阻塞求值，数据 Hello World

    *   集群

        *   连接到，使用 Ray 运行你的代码

        *   创建，你可以在哪里运行 Ray？

        *   解释，你可以在哪里运行 Ray？-你可以在哪里运行 Ray？

        *   在其上安装，使用 Ray 集群-在 OpenShift 上安装 Ray

    *   使用其进行调试

        *   容器错误，容器错误

        *   退出码，Ray 和容器退出码-Ray 和容器退出码

        *   通过 `Pdb` 进行集成调试，Ray 的集成调试器（通过 Pdb）

        *   本地调试，使用 Ray Local 进行本地调试

        *   日志，Ray 日志

        *   原生错误，原生错误

        *   `PyCharm`，PyCharm

        *   `Python` 性能分析器，Python 性能分析器-Python 性能分析器

        *   远程调试，远程调试

        *   远程函数及其调试，其他工具

        *   序列化错误，序列化错误

        *   调试技巧，使用 Ray 的通用调试技巧-使用 Ray 的通用调试技巧

    *   在生态系统中，它在生态系统中的位置？-它在生态系统中的位置？

    *   企业部署

        *   应用程序监控，使用 Ray 指标检测你的代码-使用 Ray 指标检测你的代码

        *   认证，使用 Ray 进行认证-使用 Ray 进行认证

        *   与 CI/CD 工具一起使用，将 Ray 与 CI/CD 工具一起使用

        *   集群监控，监控-监控

        *   数据源凭据，数据源的凭据

        *   依赖项安全，Ray 依赖项安全问题

        *   与现有工具交互，与现有工具交互

        *   多租户，Ray 上的多租户-Ray 上的多租户

        *   永久集群与临时集群，永久集群与临时集群-永久集群

        *   包装自定义程序，使用 Ray 包装自定义程序-使用 Ray 包装自定义程序

    *   运行环境，你可以在哪里运行 Ray？-你可以在哪里运行 Ray？

    *   安装，安装

        *   在云提供商上，使用 Ray 集群-在 IBM Cloud 上安装 Ray

        *   在集群上，使用 Ray 集群-在 OpenShift 上安装 Ray

        *   在 `Conda` 环境中，为 x86 和 M1 ARM 安装

        *   直接在虚拟机上，在 AWS 上安装 Ray





## Ray

*   安装方式
    *   使用 Docker 镜像，使用 Ray Docker 镜像-使用 Ray Docker 镜像
    *   在 kind 集群上，在 kind 集群上安装 Ray
    *   在 Kubernetes 上，在 Kubernetes 上安装 Ray-在 Kubernetes 上安装 Ray
    *   在 OpenShift 上，在 OpenShift 上安装 Ray
    *   使用 `pip` 命令，为 x86 和 M1 ARM 安装，本地安装 Ray
    *   使用 Ray Kubernetes operator，使用 Ray Kubernetes Operator-使用 Ray Kubernetes Operator
    *   使用 `ray up` 命令，使用 ray up-使用 ray up
    *   从源码安装，为 ARM 安装（从源码）-为 ARM 安装（从源码）
*   交互性，交互式
*   机器学习，机器学习
*   内存使用，资源 / 垂直扩展
*   作为响应式系统，它在生态系统中的位置？
*   使用原因，什么是 Ray，它在生态系统中的位置？-为什么需要 Ray？
*   与 Spark 对比，大数据 / 可扩展 DataFrame
*   流处理，流处理
*   它不是什么，Ray 不是什么
*   工作流调度，工作流调度

## Ray Datasets

*   （另请参阅 datasets）
*   内置操作，使用内置的 Ray Dataset 操作-使用内置的 Ray Dataset 操作
*   实现，实现 Ray Datasets
*   分区，在 Ray Datasets 上使用工具

## ray down 命令

使用 ray up

## ray memory 命令

资源 / 垂直扩展

## Ray objects

Ray 对象-Ray 对象

## Ray Serve

交互式，邮件服务器 Actor，SMS Actor 和 Serve 实现

*   Actor 类型，理解 Ray 中的微服务架构
*   部署
    *   向注解添加参数，向注解添加参数-部署的资源要求
    *   组合，部署组合-部署组合
    *   解释，部署-部署
    *   使用 FastAPI 进行请求路由，使用 FastAPI 实现请求路由
*   模型服务
    *   示例，简单模型服务示例-简单模型服务示例
    *   要求，模型服务实现的考虑因素-模型服务实现的考虑因素
    *   推测执行，使用 Ray 微服务框架进行推测性模型服务-使用 Ray 微服务框架进行推测性模型服务

## Ray Train

机器学习，Ray 的 ML 库

## Ray Tune

机器学习，使用 Ray 进行超参数调优-使用 Ray 进行超参数调优，Ray 的 ML 库

## ray up 命令

你可以在哪里运行 Ray？，使用 ray up-使用 ray up

## Ray Workflows

什么是 Ray Workflows？

*   （另请参阅 workflows）
*   构建工作流，构建工作流-构建工作流
    *   使用条件步骤，使用条件步骤构建工作流
    *   动态，构建动态工作流
*   与其他解决方案的比较，它与其他解决方案有何不同？
*   持久性保证，处理持久性保证
*   动态工作流，动态工作流
*   异常处理，处理异常
*   使用虚拟 Actor 扩展动态工作流，使用虚拟 Actor 扩展动态工作流-使用虚拟 Actor 扩展动态工作流
*   主要特性，主要特性是什么？
*   与其他原语集成，将工作流与其他 Ray 原语集成-将工作流与其他 Ray 原语集成
*   管理工作流，管理工作流-管理工作流
*   原语
    *   示例用法，工作流、步骤和对象-工作流、步骤和对象
    *   类型，工作流原语-工作流原语
*   触发工作流，触发工作流（连接到事件）-触发工作流（连接到事件）
*   虚拟 Actor，虚拟 Actor
*   工作流元数据，使用工作流元数据-使用工作流元数据

## ray.cancel

Ray 远程函数基础

## ray.data.Dataset

大数据 / 可扩展 DataFrame

## ray.get

Ray 远程（Task/Futures）Hello World，Ray 远程函数基础-Ray 远程函数基础

## ray.put

Ray 远程函数基础，Ray 对象-Ray 对象

## ray.remote

Ray 远程（Task/Futures）Hello World

## ray.wait

Ray 远程函数基础-Ray 远程函数基础

## Raylets

你可以在哪里运行 Ray？

## Rayvens

超越 Kafka

## reactive system

Ray 作为响应式系统，它在生态系统中的位置？

## reference counting

Ray 对象





*   强化学习，使用 Ray 进行强化学习-使用 Ray 进行强化学习

*   释放 GPU 资源，获取和释放 GPU 与加速器资源-获取和释放 GPU 与加速器资源

*   远程 Actor

    *   Actor 模型，理解 Actor 模型-理解 Actor 模型

    *   最佳实践，Ray 远程 Actor 最佳实践

    *   创建，Actor Hello World，创建一个基本的 Ray 远程 Actor-创建一个基本的 Ray 远程 Actor

    *   定义，远程 Actor

    *   删除，创建一个基本的 Ray 远程 Actor

    *   容错，容错-容错

    *   处理异常，创建一个基本的 Ray 远程 Actor

    *   实现持久化，实现 Actor 的持久化-实现 Actor 的持久化

    *   与工作流集成，将工作流与其他 Ray 原语集成-将工作流与其他 Ray 原语集成

    *   调用，创建一个基本的 Ray 远程 Actor

    *   作为 Kafka 消费者，在 Ray 中使用 Kafka-在 Ray 中使用 Kafka

    *   作为 Kafka 生产者，在 Ray 中使用 Kafka-在 Ray 中使用 Kafka

    *   生命周期，创建一个基本的 Ray 远程 Actor

    *   用于微服务，理解 Ray 中的微服务架构

    *   使用原因，Actor Hello World-Actor Hello World

    *   资源分配，资源 / 垂直扩展

    *   扩展，扩展 Ray 远程 Actor-扩展 Ray 远程 Actor

    *   序列化，cloudpickle

    *   在 Space Beaver 案例研究中

        *   邮件服务器，邮件服务器 Actor-邮件服务器 Actor

        *   卫星，卫星 Actor-卫星 Actor

        *   共享 Actor 模式，共享 Actor 模式和工具-共享 Actor 模式和工具

        *   短信，短信 Actor 和 Serve 实现

        *   测试，测试

        *   用户，用户 Actor-用户 Actor

    *   抛出异常，创建一个基本的 Ray 远程 Actor

*   远程调试，远程调试

*   远程函数

    *   最佳实践，Ray 远程最佳实践-Ray 远程最佳实践

    *   组合，远程 Ray 函数的组合-远程 Ray 函数的组合

    *   创建，Ray 远程 (Task/Futures) Hello World-Ray 远程 (Task/Futures) Hello World

    *   调试，其他工具

    *   示例，通过一个示例将其整合-通过一个示例将其整合

    *   容错，Ray 远程函数基础，容错

    *   生命周期，Ray 远程函数基础

    *   嵌套/链式任务，嵌套和链式任务-嵌套和链式任务

    *   并行化，Sleepy task-Sleepy task

    *   目的，远程函数

    *   `ray.get` 与 `ray.wait`，Ray 远程函数基础-Ray 远程函数基础

    *   资源分配，资源 / 垂直扩展

    *   序列化，cloudpickle

    *   在 Space Beaver 案例研究中，出站邮件客户端-出站邮件客户端

    *   何时不使用，Ray 远程函数基础

*   远程 Future，返回，Ray 远程 (Task/Futures) Hello World-Ray 远程 (Task/Futures) Hello World

*   远程对象，Ray 远程函数基础

*   使用 FastAPI 进行请求路由，使用 FastAPI 实现请求路由

*   请求 GPU 资源，获取和释放 GPU 与加速器资源-获取和释放 GPU 与加速器资源

*   资源分配，资源 / 垂直扩展-资源 / 垂直扩展

    *   使用放置组，放置组：组织你的任务和 Actor-放置组：组织你的任务和 Actor

*   资源捆绑包，放置组：组织你的任务和 Actor-放置组：组织你的任务和 Actor

*   资源副本，通过资源副本提高可扩展性-通过资源副本提高可扩展性

*   部署的资源要求，部署的资源要求

*   资源，请求和释放，获取和释放 GPU 与加速器资源-获取和释放 GPU 与加速器资源

*   返回远程 Future，Ray 远程 (Task/Futures) Hello World-Ray 远程 (Task/Futures) Hello World

*   RLlib，机器学习，使用 Ray 进行强化学习-使用 Ray 进行强化学习

*   ROCm (Radeon Open Compute) 库，构建模块

*   滚动窗口，滚动窗口和 map_overlap，分区

*   运行时环境，使用运行时环境管理依赖项-使用运行时环境管理依赖项

### S

*   卫星 Actor (Space Beaver 案例研究)，卫星 Actor-卫星 Actor

*   扩展





### T

*   任务错误，类型，`Essentials of Ray Remote Functions`
*   张量处理单元（TPU），`Other (Non-GPU) Accelerators`
*   TensorFlow，`Other (Non-GPU) Accelerators`
*   测试海狸案例研究，`Testing`
*   线程，`Scaling Ray Remote Actors`
*   抛出异常，`Creating a Basic Ray Remote Actor`
*   远程函数中的超时参数，`Essentials of Ray Remote Functions`
*   Kafka 中的主题，`Basic Kafka Concepts`，`Using Kafka with Ray`




### U

*   流式应用的用例，实现流式应用-实现流式应用

*   用户参与者（海狸案例研究），用户参与者-用户参与者

### V

*   垂直扩展，资源 / 垂直扩展-资源 / 垂直扩展

*   虚拟参与者

    *   定义，工作流原语

    *   使用示例，虚拟参与者

    *   扩展动态工作流，使用虚拟参与者扩展动态工作流-使用虚拟参与者扩展动态工作流

### W

*   网络爬虫，嵌套和链式任务-嵌套和链式任务

*   窗口化，实现流式应用

*   工作节点，你可以在哪里运行 Ray？-你可以在哪里运行 Ray？

*   RLlib 中的工作者，使用 Ray 进行强化学习

*   工作流，它在生态系统中的位置？，什么是 Ray Workflows？

    *   （另请参阅 Ray Workflows）

    *   构建，构建工作流-构建工作流

        *   使用条件步骤，使用条件步骤构建工作流

        *   动态，构建动态工作流

    *   定义，工作流原语

    *   持久性保证，处理持久性保证

    *   动态，动态工作流

        *   构建，构建动态工作流

        *   使用虚拟参与者扩展，使用虚拟参与者扩展动态工作流-使用虚拟参与者扩展动态工作流

    *   使用示例，工作流、步骤和对象-工作流、步骤和对象

    *   异常处理，处理异常

    *   与其他原语集成，将工作流与其他 Ray 原语集成-将工作流与其他 Ray 原语集成

    *   管理，管理工作流-管理工作流

    *   元数据，使用工作流元数据-使用工作流元数据

    *   调度，工作流调度

    *   触发，触发工作流（连接到事件）-触发工作流（连接到事件）

    *   虚拟参与者，虚拟参与者

*   使用 Ray 包装自定义程序，使用 Ray 包装自定义程序-使用 Ray 包装自定义程序

### X

*   x86，安装 Ray，为 x86 和 M1 ARM 安装

*   XGBoost，使用 XGBoost-使用 XGBoost

# 关于作者

**Holden Karau** 是一位酷儿跨性别加拿大人，Apache Spark 提交者，Apache 软件基金会成员，以及活跃的开源贡献者。作为一名软件工程师，她曾在 Apple、Google、IBM、Alpine、Databricks、Foursquare 和 Amazon 从事各种分布式计算、搜索和分类问题的工作。她毕业于滑铁卢大学，获得计算机科学数学学士学位。在软件之外，她喜欢玩火、焊接、骑踏板车、吃肉汁奶酪薯条和跳舞。

**Boris Lublinsky** 是 IBM Discovery Accelerator 平台的首席架构师，专注于 Kubernetes、无服务器、工作流和复杂系统设计。Boris 拥有超过 30 年的企业架构和软件开发经验。他是 *Applied SOA* (Wiley)、*Professional Hadoop Solutions* (Wiley)、[*Serving Machine Learning Models*](https://oreil.ly/DmXeE) (O’Reilly) 和 [*Kubeflow for Machine Learning*](https://oreil.ly/nSJJY) (O’Reilly) 的合著者。他也是多个开源项目的贡献者。Boris 是众多行业会议的常客演讲者，并且是几个芝加哥用户组的联合创始人。

# 版权页

*Scaling Python with Ray* 封面上的动物是斑点鹰鳐（*Aetobatus narinari*），因其有斑点的背表面和优雅、类似飞行的游泳方式而得名。这种软骨鱼通常单独出现，偶尔成小群，生活在大西洋、太平洋和印度洋的热带地区。

斑点鹰鳐体型大而扁平，尾巴很长——比其他鳐鱼的尾巴还长——重量可达惊人的 500 磅。它们吃双壳类动物、螃蟹、软体动物、甲壳类动物和鱼类，经常用它们鸭嘴般的吻部在海底挖掘这些小型海洋生物。这种挖掘行为在鳐鱼中是独一无二的。

斑点鹰鳐是出色的游泳者，大部分时间都在开阔水域中旅行，尽管人类最常在海湾和礁石附近观察到它们。已知这些鳐鱼会使用推力动作将自己推出水面，并且有几次报道称这种鱼落在船上甚至落在人身上。

尽管它们的主要自然捕食者是鲨鱼，但这些鳐鱼在水柱表面附近游泳的行为使它们特别容易受到刺网捕鱼的影响，这在一定程度上导致了种群数量的急剧下降。因此，斑点鹰鳐已被 IUCN 列为 *濒危* 物种。

封面插图由 Karen Montgomery 绘制，基于 *Natural History of Ceylon* 中的一幅古老线刻版画。封面字体是 Gilroy Semibold 和 Guardian Sans。正文字体是 Adobe Minion Pro；标题字体是 Adobe Myriad Condensed；代码字体是 Dalton Maag 的 Ubuntu Mono。
