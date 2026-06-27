# Python 扩展实战 (第五版早期发布)


![](img/cover.png)






# 前言

我们编写本书是为那些希望在 Python 中构建和扩展应用，而无需成为系统管理员的开发者和数据科学家。我们期望本书对那些处理日益复杂和大规模问题、从单线程解决方案转向多线程乃至分布式计算的个人和团队最为有益。

虽然您可以从 Java 使用 Ray，但本书基于 Python，我们假设您对 Python 生态系统有基本了解。如果您不熟悉 Python，一些优秀的 O’Reilly 图书包括《Learning Python》和《Python for Data Analysis》。

无服务器（Serverless）有点流行词的味道，尽管名字如此，它确实包含服务器，但其理念是您无需担心服务器。对于许多开发者和数据科学家来说，无需担心服务器细节就能让应用神奇扩展的承诺非常有吸引力。另一方面，如果您喜欢深入研究服务器、部署机制、负载均衡器等细节，本书可能不适合您——但希望您能向您的用户推荐本书。

# 致谢

如果没有本书所构建的社区，本书将无法存在。感谢 Ray/Berkeley 社区和 PyData 社区。感谢所有早期读者和审阅者的贡献和指导。这些审阅者包括 Dean Wampler、Jonathan Dinu、Adam Breindel、Bill Chambers、Trevor Grant、Ruben Berenguel、Michael Behrendt、Vini Jaiswal 等。特别感谢 Ann Spencer 审阅了最终成为本书和《使用 Dask 扩展 Python》的早期提案。任何剩余错误均由作者负责，有时是违背了审阅者的建议。

Holden 还要感谢她的妻子和伴侣们忍受她长时间在浴缸里的写作时光。特别感谢 Timbit 看家，并通常给我一个起床的理由（尽管常常对我来说有点太早）。

![timbit](img/timbit.png)

# 关于责任的说明

俗话说，能力越大，责任越大。Ray 及其类似工具使您能够构建更复杂的系统来处理更多数据和用户。重要的是不要过于兴奋和沉迷于解决问题，因为它们很有趣，而要停下来问问自己您的决定会产生什么影响。您无需费力寻找就能发现好心的工程师和数据科学家意外构建了造成毁灭性影响的模型或工具的故事，例如新的 VA 支付系统崩溃，或基于性别歧视的招聘算法。我们要求您在运用新获得的能力时牢记这一点，因为没有人愿意因为错误的原因出现在教科书中。

# 许可证

一旦印刷出版，并排除 O’Reilly 独特的设计元素（即封面艺术、设计格式、“外观和感觉”）或 O’Reilly 的商标、服务标志和商品名称，本书在知识共享署名-非商业性使用-禁止演绎 4.0 国际公共许可下可用。我们感谢 O’Reilly 允许我们在知识共享许可下提供本书。我们希望您选择通过使用公司费用账户购买多本本书来支持本书（和作者）（这是即将到来的任何节日季的绝佳礼物）。

# 代码示例

[Scaling Python ML Github](https://github.com/scalingpythonml/scalingpythonml) 包含本书的大部分示例。本书中的示例位于“ray”目录中，部分（即 Dask on Ray）位于“dask”目录中，Spark on Ray 位于“spark”目录中。

本书旨在帮助您完成工作。通常，如果本书提供示例代码，您可以在程序和文档中使用它。除非您复制大量代码，否则无需联系我们获取许可。例如，编写一个使用本书多个代码块的程序不需要许可。销售或分发 O’Reilly 图书示例的 CD-ROM 需要许可。通过引用本书和引用示例代码来回答问题不需要许可。代码也可在 Apache 2 许可下使用。将本书中大量示例代码纳入产品文档可能需要许可。

我们感谢但不要求署名。署名通常包括书名、作者、出版商和 ISBN。例如：“*使用 Ray 扩展 Python* (O’Reilly)。版权所有 2022，ISBN GOHERE。”

如果您觉得您对代码示例的使用超出合理使用或上述许可范围，请随时通过 permissions@oreilly.com 联系我们。

# 第 1 章。什么是 Ray？

Ray 主要是一个 Python 工具^(1)，用于“快速简单的分布式计算”。加州大学伯克利分校的同一个实验室^(2)创建了最终成为 Apache Spark 的初始软件，也创建了 Ray 的第一个版本。该实验室的研究人员已成立公司 Anyscale，以继续开发并围绕 Ray 提供产品和服务。Ray 的目标是解决比其前身更广泛的问题，支持从 Actor 到机器学习再到数据并行的各种可扩展编程模型。其远程函数和 Actor 模型使其成为一个真正通用的开发环境，而不仅仅是“大数据”。



Ray 能够根据需求自动扩展计算资源，让你专注于代码本身，而非服务器管理。Ray 可以独立管理并扩展云资源（通过 `ray up` 命令），也可以借助 Kubernetes 等集群管理器来实现。除了传统的水平扩展（例如增加更多机器），Ray 还能调度任务以利用不同规格的机器和 GPU 等加速器。

自 AWS Lambda 推出以来，人们对无服务器计算的兴趣激增——这是一种云计算模型，云提供商按需分配机器资源，并代客户管理服务器。Ray [提供](https://www.anyscale.com/blog/the-ideal-foundation-for-a-general-purpose-serverless-platform)了一个构建通用无服务器平台的绝佳基础，具备以下特性：

*   它隐藏了服务器。Ray 的自动扩缩容功能会根据应用需求透明地管理服务器。

*   通过提供 Actor 编程模型，Ray 不仅实现了无状态编程模型（这是大多数无服务器实现的典型方式），还实现了有状态编程模型。

*   Ray 允许你指定资源，包括执行无服务器函数所需的硬件加速器。

*   Ray 支持任务间的直接通信，因此不仅支持简单函数，也支持复杂的分布式应用。

Ray 提供了丰富的库，这些库利用其无服务器能力构建，从而简化了充分利用其功能的应用开发。通常，从数据处理到工作流管理，你需要不同的工具。通过使用单一工具处理应用的大部分功能，你不仅简化了开发，也简化了运维管理。

在本章中，我们将探讨 Ray 在生态系统中的定位，并帮助你判断它是否适合你的项目。

# 为什么需要它？

当问题规模扩大到单个进程难以处理时——涵盖从多核到多机——我们常常需要像 Ray 这样的工具。如果你发现自己正在思考如何应对下个月用户、数据或复杂性的增长，我们希望你能了解一下 Ray。Ray 的存在是因为扩展软件很难，而且这类问题往往会随时间推移变得越来越难，而非越来越简单。

Ray 不仅可以扩展到多台计算机，还能在无需你直接管理服务器的情况下进行扩展。莱斯利·兰波特曾说过：“分布式系统就是指，一台你甚至不知道其存在的计算机发生故障，就能让你自己的计算机无法使用。”虽然这种故障仍然可能发生，但 Ray 能够自动从多种类型的故障中恢复。

Ray 可以在你的笔记本电脑上干净地运行，也可以通过相同的 API 进行大规模部署。这为使用 Ray 提供了一个非常简单的起点，无需上云即可开始尝试。一旦你熟悉了 API 和应用结构，只需将代码迁移到云端即可获得更好的可扩展性，而无需修改代码。这填补了分布式系统和单线程应用之间的需求空白。Ray 能够使用与分布式计算相同的抽象来管理多个线程和 GPU。

# 可以在哪里运行 Ray？

Ray 可以部署在各种环境中，从你的笔记本电脑到云端，再到 Kubernetes 或 Yarn 等集群管理器，甚至是你桌子底下隐藏的六个树莓派。^(3) 在本地模式下，开始使用可以简单到只需 `pip install` 和调用 `ray.init()`。^(4)

`ray up` 是 Ray 的一部分，允许你创建集群，它将：

*   使用提供商的 SDK 配置新的实例/机器（如果在云端^(6)或集群管理器上运行），或者直接访问物理机器（如果直接在物理机器上运行）

*   执行 shell 命令以使用所需选项设置 Ray

*   运行任何自定义的、用户定义的设置命令，例如设置环境变量和安装包

*   初始化 Ray 集群

*   如果需要，部署自动扩缩容器

除了 `ray up`，如果在 Kubernetes 上运行，你可以使用 Ray Kubernetes Operator。虽然 `ray up` 或 Kubernetes Operator 是创建 Ray 集群的首选方式，但如果你有一组现有的机器（无论是物理机还是虚拟机），你也可以手动设置 Ray 集群。

无论你采用哪种部署方式，相同的 Ray 代码都应该能在任何地方运行。^(7) 我们将在下一章更详细地探讨在本地模式下运行 Ray，如果你想进一步扩展，我们将在[待补充链接]中介绍部署到云端和资源管理器。

# 使用 Ray 运行代码

Ray 不仅仅是一个导入的库；它也是一个集群管理工具。除了导入库，你还需要“连接”到 Ray 集群。你有三种方式将代码连接到 Ray 集群：

调用不带参数的 `ray.init()`

这将启动一个嵌入式的、单节点的 Ray 实例，该实例立即可供应用程序使用。

使用 [Ray 客户端 `ray.init("ray://<head_node_host>:10001")`](https://docs.ray.io/en/latest/cluster/ray-client.html) 连接到 Ray 集群

默认情况下，每个 Ray 集群启动时都会在头节点上运行一个 Ray 客户端服务器，可以接收远程客户端连接。但请注意，当客户端位于远程时，由于广域网延迟，某些直接从客户端运行的操作可能会变慢。Ray 对头节点和客户端之间的网络故障不具备弹性。

使用 Ray 命令行 API

你可以使用 `ray submit` 命令在集群上执行 Python 脚本。这会将指定的文件复制到头节点集群，并使用给定的参数执行它。请注意，如果你传递参数，你的代码应该使用 Python 的 `sys` 模块，该模块通过 `sys.argv` 提供对任何命令行参数的访问。这消除了使用 Ray 客户端时潜在的网络故障点。

# 它在生态系统中的位置？

Ray 处于问题空间的独特交叉点。Ray 解决的第一个问题是通过管理资源（无论是服务器、线程还是 GPU）来扩展你的 Python 代码。Ray 的核心构建块是调度器、分布式数据存储和 Actor 系统。Ray 使用的调度器足够通用，可以存在于工作流调度领域，而不仅仅是“传统”的扩展问题。Ray 的 Actor 系统为你提供了一种处理弹性分布式执行状态的简单方法。^(8) 除了可扩展的构建块，Ray 还有更高层次的库，如 Serve、Data、Tune、RLlib、Train 和 Workflows，这些库存在于机器学习问题领域。它们是为具有数据科学背景而非分布式系统背景的人员设计的。

整体的 Ray 生态系统如 图 1-1 所示。

![ch01 image01](img/ch01_image01.png)

###### 图 1-1\. Ray 生态系统

让我们看看一些不同的问题领域，了解 Ray 如何融入并与现有工具进行比较。

表 1-1 将 Ray 与几个相关的系统类别进行了比较。

表 1-1\. Ray 与相关系统的比较

| 集群编排器 | 集群编排器，如 [Kubernetes](https://docs.ray.io/en/latest/cluster/kubernetes.html)、[SLURM](https://docs.ray.io/en/latest/cluster/slurm.html) 和 YARN，用于调度容器。Ray 可以利用这些来分配集群节点。 |



| 并行化框架 | 与 [multiprocessing](https://docs.python.org/3/library/multiprocessing.html) 或 [Celery](https://github.com/celery/celery) 等 Python 并行化框架相比，Ray 提供了更通用、更高性能的 API。此外，Ray 的分布式对象支持跨并行执行器的数据共享。 |

| 数据处理框架 | 与 [Spark](https://spark.apache.org)、[MARS](https://github.com/mars-project/mars) 或 [Dask](https://dask.org) 等现有数据处理框架相比，Ray 的底层 API 更加灵活，更适合作为“分布式粘合剂”框架。尽管 Ray 本身不理解数据模式、关系表或流式数据流，但它支持运行许多此类数据处理框架，例如 [Modin](https://github.com/modin-project/modin)、[Dask-on-Ray](https://docs.ray.io/en/latest/data/dask-on-ray.html)、[MARS-on-Ray](https://docs.ray.io/en/latest/data/mars-on-ray.html) 和 [RayDP (Spark on Ray)](https://docs.ray.io/en/latest/data/raydp.html)。 |

| Actor 框架 | 与 [Erlang](https://www.erlang.org)、[Akka](https://akka.io) 和 [Orleans](https://dotnet.github.io/orleans) 等专用 Actor 框架不同，Ray 将 Actor 框架直接集成到编程语言中。此外，Ray 的分布式对象支持跨 Actor 的数据共享。 |

| 工作流 | 当大多数人谈论工作流时，他们指的是 UI 或脚本驱动的低代码开发。虽然这种方法对非技术用户可能非常有用，但对软件工程师来说，它们带来的麻烦往往多于价值。Ray 使用编程式工作流实现（可与 [Cadence](https://cadenceworkflow.io) 比较）。这种实现结合了 Ray 动态任务图的灵活性和强大的持久性保证。它提供亚秒级的任务启动开销，并支持包含数十万步骤的工作流。它还利用 Ray 对象存储在步骤之间传递分布式数据集。 |

| HPC 系统 | 与暴露任务和 Actor API 的 Ray 不同，大多数 HPC 系统暴露更底层的消息 API，提供更大的应用灵活性。此外，许多 HPC 实现提供了优化的集体通信原语。Ray 提供了一个 [集体通信](https://docs.ray.io/en/master/ray-collective.html) 库，实现了其中的许多功能。 |

## “大数据” / 可扩展数据帧

Ray 为可扩展数据帧提供了几种不同的 API，这是大数据生态系统的基石。Ray 构建在 Apache Arrow 项目之上，提供了一个（有限的）分布式数据帧 API，称为 `ray.data.Dataset`。这主要用于最简单的转换以及从云或分布式存储读取数据。除此之外，Ray 还通过 DaskOnRay 提供了更类似 pandas 的体验，它利用了基于 Ray 的 Dask 接口。

###### 警告

除了上述库之外，您可能会发现关于 Mars on Ray 或 Ray（已弃用）内置 pandas 支持的引用。这些库不支持分布式模式，因此可能会限制您的可扩展性。

这是一个快速发展的领域，也是未来值得关注的地方。

## 机器学习

Ray 拥有多个机器学习库，在大多数情况下，它们的作用是将大部分复杂功能委托给 PyTorch、Scikit-Learn 和 Tensorflow 等现有工具，同时利用 Ray 的分布式计算设施进行扩展。Ray Tune 实现了超参数调优，利用 Ray 在分布式机器集上并行训练许多本地 Python 模型的能力。Ray Train 使用 PyTorch 或 Tensorflow 实现分布式训练。Ray 的 RLlib 接口提供了具有多种核心算法的强化学习。

Ray 在机器学习方面区别于纯数据并行系统的一部分原因是其 Actor 模型，它允许更容易地跟踪“状态”类参数和工作节点间的通信。您可以使用它来实现 Ray 核心中不包含的自定义算法。

## 工作流调度

工作流调度是这样一个领域，乍一看可能显得非常简单。它“只是”一个需要完成的工作图。然而，所有程序都可以表示为“只是”一个需要完成的工作图。Ray 2.0 中的新功能是一个工作流库，用于简化表达传统业务逻辑工作流和大规模（例如 ML 训练）工作流。

Ray 在工作流调度方面是独特的，因为它允许任务调度其他任务，而无需回调中央节点。这提供了更大的灵活性和吞吐量。

如果您觉得 Ray 的工作流引擎过于底层，您可以使用 Ray 来运行 Apache Airflow。Airflow 是大数据领域中比较流行的工作流调度引擎之一。[Ray Airflow Provider](https://github.com/anyscale/airflow-provider-ray) 让您可以将 Ray 集群用作 Airflow 的工作节点池。

## 流处理

流处理通常被认为是处理“近实时”数据，或“到达即处理”的数据。流处理增加了另一层复杂性，尤其是当您试图接近实时处理时，因为并非所有数据总是能按顺序或按时到达。Ray 提供了一些标准的流处理原语，并且可以使用 Kafka 作为流数据源和接收器。Ray 使用其 Actor 模型 API 与流数据交互。

Ray 流处理，就像许多嫁接在批处理系统上的流系统一样，有一些有趣的怪癖。值得注意的是，与 Ray 的其他部分不同，Ray 流处理更多地在 Java 中实现其逻辑。这可能使调试流应用程序比调试 Ray 的其他组件更具挑战性。

## 交互式

并非所有“近实时”应用程序都必然是“流”应用程序。一个常见的例子是当您交互式地探索数据集时。类似地，与用户输入交互（例如，服务模型）可以被认为是交互式的而非批处理的，但它通过“Ray Serve”与流处理库分开处理。

# Ray *不是*什么

虽然 Ray 是一个通用的分布式系统，但重要的是要注意 Ray 不是什么（尽管当然，您可以使其成为，但您可能不想）：

*   SQL / 分析引擎

*   数据存储系统

*   适合运行核反应堆

*   完全语言无关

在所有这些情况下，Ray 可以用来做一点，但您可能最好使用更专业的工具。例如，虽然 Ray 确实有一个键/值存储，但它不是设计来承受主节点丢失的。这并不意味着如果您发现自己正在处理一个需要一点 SQL 或一些非 Python 库的问题，Ray 无法满足您的需求——只是您可能需要引入额外的工具。

# 结论

Ray 有潜力极大地简化您在中大规模问题上的开发和运维开销。它通过提供跨各种传统上独立问题的统一 API，同时提供无服务器可扩展性来实现这一点。如果您的问题跨越 Ray 服务的领域，或者只是厌倦了管理自己的集群的运维开销，我们希望您能加入我们学习 Ray 的冒险之旅。在下一章中，我们将向您展示如何在本地模式下将 Ray 安装到您的机器上，并将查看 Ray 支持的一些生态系统（actors、大数据等）中的一些不同的 hello-world 示例。

^(1) 您也可以从 Java 使用 Ray。与许多 Python 应用程序一样，底层有大量的 C++ 和一些 Fortran。Ray 流处理也有一些 Java 组件。

^(2) 不完全相同，但是其后续迭代。它的名字是 [RISE Lab](https://rise.cs.berkeley.edu)。



^(3) 对 ARM 架构的支持，包括对树莓派和原生 M1 芯片的支持，目前仍需手动构建。

^(4) 现代 Ray 的大部分功能会在没有上下文时自动初始化一个，从而允许你甚至跳过这一步。

^(5) 不幸的是，头节点也是一个单点故障。如果你失去了头节点，你将无法使用集群，并且需要重新创建它。此外，如果你失去了头节点，现有的工作节点可能会成为孤儿节点，必须“手动”移除。

^(6) Ray 目前支持 AWS、Azure 和 GCP。

^(7) 速度差异很大。例如，当你需要特定的库或硬件来运行代码时，情况会变得更加复杂。

^(8) 对于熟悉的朋友来说，这属于“响应式系统”的范畴。

# 第 2 章. Ray 入门（本地）

正如我们所讨论的，Ray 对于管理从单台计算机到集群的资源非常有用。从本地安装开始更简单，它利用了多核/多 CPU 的并行性。即使部署到集群，你也会希望在本地安装 Ray 以便进行开发。一旦你安装了 Ray，我们将向你展示如何创建并调用你的第一个异步并行函数，以及如何在 actor 中存储状态。

> **提示**
>
> 如果你时间紧迫，也可以使用[示例仓库上的 gitpod](https://gitpod.io/#https://github.com/scalingpythonml/scalingpythonml)来获取一个包含示例的 Web 环境，或者查看 Anyscales 托管的 Ray。

# 安装

安装 Ray，即使在单台机器上，也可能从相对简单到相当复杂。Ray 按照正常的发布周期向 PyPi 发布 wheel 包，也有每夜构建版本。这些 wheel 包目前仅适用于 x86 用户，因此 ARM 用户大多需要从源码构建 Ray。^(1)

## 安装（适用于 x86 和 Mac ARM）

大多数用户可以运行 `pip install -U ray` 从 PyPi 自动安装 Ray。当你需要在多台机器上分发计算任务时，通常在 conda 环境中工作会更容易，这样你可以匹配集群的 Python 版本并了解你的包依赖关系。示例 2-1 中的命令设置了一个全新的 conda 环境，安装了 Python 和 Ray 以及一些最小依赖项。

##### 示例 2-1.

```
conda create -n ray python=3.7  mamba -y
conda activate ray
# In a conda env this won't be auto-installed with ray so add them
pip install jinja2 python-dateutil cloudpickle packaging pygments \
    psutil nbconvert ray
```

对于在没有预构建 wheel 包的系统上运行的用户，从源码安装是可能的，但有点慢。请参阅[待补充链接]。

# Hello World

现在你已经安装了 Ray，是时候了解一些 Ray API 了。我们将在后面更详细地介绍这些 API，所以现在不要太纠结于细节。

## Ray Remote (Task/Futures) Hello World

Ray 的核心构建块之一是“远程”函数/未来。这里的“远程”指的是相对于我们的主进程而言的远程，可以在同一台机器上，也可以在不同的机器上。

为了更好地理解这一点，你可以编写一个函数来返回它运行的位置。Ray 在多个进程之间分配工作，在分布式模式下，还会在多个主机之间分配。这个函数的本地（非 Ray）版本如示例 2-2 所示。

##### 示例 2-2.

```
def hi():
    import os
    import socket
    return f"Running on {socket.gethostname()} in pid {os.getpid()}"
```

你可以使用 `ray.remote` 装饰器来创建一个远程函数。调用远程函数有点不同，是通过调用函数的 `.remote` 方法来完成的。当你调用一个远程函数时，Ray 会立即返回一个未来，而不是阻塞等待结果。你可以使用 `ray.get` 来获取这些未来中返回的值。要将示例 2-2 转换为远程函数，你只需要使用 `ray.remote` 装饰器，如示例 2-3 所示。

##### 示例 2-3.

```
@ray.remote
def remote_hi():
    import os
    import socket
    return f"Running on {socket.gethostname()} in pid {os.getpid()}"
future = remote_hi.remote()
ray.get(future)
```

当你运行这两个示例时，你会看到第一个在同一个进程中执行，而 Ray 将第二个调度到另一个进程中。当我们运行这两个示例时，我们分别得到“Running on jupyter-holdenk in pid 33”和“Running on jupyter-holdenk in pid 173”。

### Sleepy task

虽然有些刻意，但理解远程未来如何提供帮助的一个简单方法是创建一个故意很慢的函数，在我们的例子中是 `slow_task`，然后让 Python 在常规函数调用中计算，以及在 Ray 远程调用中计算。

##### 示例 2-4.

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

当你运行示例 2-4 中的代码时，你会看到通过使用 Ray 远程函数，你的代码能够同时执行多个远程函数。虽然你可以不使用 Ray 而通过 `multiprocessing` 来实现这一点，但 Ray 为你处理了所有细节，并且最终可以扩展到多台机器。

### 嵌套和链式任务

Ray 在分布式处理领域的一个显著特点是允许嵌套和链式任务。在其他任务内部启动更多任务可以使某些类型的递归算法更容易实现。使用嵌套任务的一个更直接的例子是网络爬虫。在网络爬虫中，我们访问的每个页面都可以启动对该页面上链接的多次额外访问，如示例 2-5 所示。

##### 示例 2-5.

```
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
                link_futures += [crawl.remote(link["href"], depth=(depth+1), maxdepth=maxdepth)]
                # Don't branch too much were still in local mode and the web is big
                if c > maxlinks:
                    break
            except:
                pass
        for r in ray.get(link_futures):
            links += r
        return links
    except requests.exceptions.InvalidSchema:
        return [] # Skip non-web links
    except requests.exceptions.MissingSchema:
        return [] # Skip non-web links

ray.get(crawl.remote("http://holdenkarau.com/"))
```

许多其他系统要求所有任务都在一个中央协调节点上启动。即使是那些支持以嵌套方式启动任务的系统，通常也依赖于中央调度器。

## Data Hello World

Ray 有一个功能相对有限的数据集 API，用于处理结构化数据。Apache Arrow 为 Ray 的 Data API 提供支持。Arrow 是一种面向列的、与语言无关的格式，具有一些流行的操作。许多流行工具支持 Arrow，允许在它们之间轻松传输（例如 Spark、Ray、Dask、Tensorflow 等）。



Ray 最近在 1.9 版本中为数据集添加了键值聚合功能。最流行的分布式数据示例是词频统计，它需要聚合操作。我们可以通过构建一个网页数据集来执行完全并行的任务，例如映射转换，如 示例 2-6 所示，而不是使用这些聚合。

##### 示例 2-6\. 构建网页数据集

```
# 创建一个 URL 对象的数据集。我们也可以通过 ray.data.read_text() 从文本文件加载
urls = ray.data.from_items([
    "https://github.com/scalingpythonml/scalingpythonml",
    "https://github.com/ray-project/ray"])

def fetch_page(url):
    import requests
    f = requests.get(url)
    return f.text

pages = urls.map(fetch_page)
# 查看一个页面以确保其正常工作
pages.take(1)
```

Ray 1.9 添加了 `GroupedDataset` 以支持不同类型的聚合。通过调用 `groupby` 并传入列名或返回键的函数，你会得到一个 `GroupedDataset`。`GroupedDataset` 内置支持 `count`、`max`、`min` 和其他常见聚合。你可以使用 `GroupedDataset` 将 示例 2-6 扩展为词频统计示例，如 示例 2-7 所示。

##### 示例 2-7\. 构建网页数据集

```
words = pages.flat_map(lambda x: x.split(" ")).map(lambda w: (w, 1))
grouped_words = words.groupby(lambda wc: wc[0])
```

当你需要超越内置操作时，Ray 支持自定义聚合，前提是你实现其接口。我们将在 [待补充链接] 中更详细地介绍数据集，包括聚合函数。

###### 注意

Ray 对其数据集 API 使用阻塞式求值。这意味着当你在 Ray 数据集上调用函数时，它会等待完成并返回结果，而不是返回一个 future。Ray 核心 API 的其余部分使用 future。

如果你想要一个功能齐全的 DataFrame API，可以将你的 Ray 数据集转换为 Dask。[待补充链接] 介绍了如何使用 Dask 进行更复杂的操作。如果你有兴趣了解更多关于 Dask 的信息，你应该查看 Holden 的书 *Scaling Python with Dask*。

## Actor Hello World

Ray 的独特之处之一在于它对 actor 的强调。Actor 为你提供了管理执行状态的工具，这是扩展系统中更具挑战性的部分之一。Actor 发送和接收消息，并相应地更新其状态。这些消息可以来自其他 actor、程序，或者你的 Ray 客户端“主”执行线程。对于每个 actor，Ray 都会启动一个专用进程。每个 actor 都有一个等待处理的消息邮箱，当你调用一个 actor 时，Ray 会向相应的邮箱添加一条消息。这使得 Ray 能够序列化消息处理，从而避免昂贵的分布式锁。Actor 可以返回值以响应消息，因此当你向 actor 发送消息时，Ray 会立即返回一个 future，以便你在完成后获取该值。

Ray actor 的创建和调用类似于远程函数，但使用 Python 类，这为 actor 提供了存储状态的地方。你可以通过修改经典的“Hello World”示例来按顺序向你问好，从而看到其实际效果，如 示例 2-8 所示。

##### 示例 2-8\. Actor Hello World

```
@ray.remote
class HelloWorld(object):
    def __init__(self):
        self.value = 0
    def greet(self):
        self.value += 1
        return f"Hi user #{self.value}"

# 创建 actor 的一个实例
hello_actor = HelloWorld.remote()

# 调用 actor
print(ray.get(hello_actor.greet.remote()))
print(ray.get(hello_actor.greet.remote()))
```

这个例子相当基础；它缺乏任何容错机制或每个 actor 内部的并发性。我们将在 [待补充链接] 中更深入地探讨这些内容。

# 总结

在本章中，你已经在本地机器上安装了 Ray 并使用了它的许多核心 API。在大多数情况下，你可以继续以本地模式运行我们为本书挑选的示例。当然，本地模式可能会限制你的规模或需要更长的运行时间。在下一章中，我们将探讨 Ray 背后的一些核心概念。其中一个概念（容错）用集群或云来说明会更容易。因此，如果你有云账户或集群的访问权限，现在正是跳转到 [待补充链接] 查看不同部署选项的好时机。

^(1) 随着 ARM 的日益普及，Ray 更有可能添加 ARM 轮子，因此这希望是暂时的。

^(2) Actor 仍然比可以水平扩展的无锁远程函数开销更大。例如，许多 worker 调用同一个 actor 来更新模型权重，仍然会比完全并行的操作慢。

# 第 3 章\. Ray 远程函数

在构建大规模现代应用程序时，你通常需要某种形式的分布式或并行计算。许多 Python 开发者是通过 [multiprocessing 模块](https://docs.python.org/3.7/library/multiprocessing.html) 接触到并行计算的。Multiprocessing 在处理现代应用程序的需求方面存在局限性。这些需求包括：

*   在多个核心或机器上运行相同的代码

*   处理机器和处理故障的工具

*   高效处理大型参数

*   轻松地在进程之间传递信息

与 multiprocessing 不同，Ray 的远程函数满足上述要求。需要注意的是，“远程”并不一定指单独的计算机，尽管它的名字如此——它可能在同一台机器上运行。Ray 实际提供的是代表你将函数调用映射到正确的进程——Ray 接管了对该函数的调用分发，而不是在同一进程中运行。调用远程函数时，你实际上是在多个核心或不同机器上异步运行^(1)，而无需关心如何或在哪里运行。

在本章中，你将学习如何创建远程函数、等待它们完成以及获取结果。一旦掌握了基础知识，你将学习如何将远程函数组合在一起以创建更复杂的操作。在深入之前，让我们先理解一些我们在上一章中略过的内容。

# 理解 Ray 远程函数的要点

在上一章中，你学习了如何创建一个基本的 Ray 远程函数（示例 2-4）。

当你调用一个远程函数时，它会立即返回一个 `ObjectRef`（一个 future），这是一个远程对象的引用。Ray 会在后台的独立 worker 进程中创建并执行任务，并在完成后将结果写入原始引用。然后你可以对 `ObjectRef` 调用 `ray.get` 来获取值。请注意，`ray.get` 是一个阻塞方法，它会等待任务执行完成后再返回结果。

上一章 示例 2-4 中的一些细节值得理解。该示例在将迭代器传递给 `ray.get` 之前，将其从 `iterator` 转换为 `list`。当你调用 `ray.get` 时，需要传入一个 future 列表或单个 future，这时就需要这样做。^(2) `ray.get` 会等待直到拥有所有对象，以便按顺序返回列表。

###### 提示

与常规的 ray 远程函数一样，考虑每个远程调用内部完成的工作量非常重要。例如，使用 `ray.remote` 递归计算阶乘会比在本地计算慢，因为每个函数内部的工作量很小，即使整体工作量可能很大。具体数量取决于你的集群繁忙程度，但作为一般规则，任何在几秒内执行完毕且不需要特殊资源的任务都不值得远程调度。



在我们目前的示例中，使用 `ray.get` 是可行的，因为所有 future 的执行时间都相同。如果执行时间不同，例如在不同大小的数据批次上训练模型，并且你不需要同时获取所有结果，那么直接使用 `ray.get` 可能相当浪费。你应该使用 `ray.wait`，它会返回指定数量的、已经完成的 future。要观察性能差异，你需要修改远程函数，使其具有可变的睡眠时间，如 示例 3-1 所示。

##### 示例 3-1. 具有不同执行时间的远程函数

```python
@ray.remote
def remote_task(x):
    time.sleep(x)
    return x
```

你可能还记得，示例中的远程函数会根据输入参数进行睡眠。由于范围是升序排列的，对其调用远程函数将导致 future 按顺序完成。为了确保 future 不会按顺序完成，你需要修改列表，一种方法是在将远程函数映射到 `things` 之前调用 `things.sort(reverse=True)`。

要观察使用 `ray.get` 和 `ray.wait` 之间的差异，你可以编写一个函数，从 future 中收集值，并在每个对象上添加一些时间延迟以模拟业务逻辑。

第一种选择，不使用 `ray.wait`，更简单且代码更清晰，如 示例 3-2 所示，但不建议在生产环境中使用。

##### 示例 3-2. 不使用 wait 的 Ray get

```python
# 按顺序处理
def in_order():
    # 创建 futures
    futures = list(map(lambda x: remote_task.remote(x), things))
    values = ray.get(futures)
    for v in values:
        print(f" Completed {v}")
        time.sleep(1) # 业务逻辑放在这里
```

第二种选择稍微复杂一些，如 示例 3-3 所示。它通过调用 `ray.wait` 来查找下一个可用的 future，并迭代直到所有 future 都完成。`ray.wait` 返回两个列表：一个是已完成任务的对象引用列表（数量为请求的数量，默认为 1），另一个是剩余对象引用的列表。

##### 示例 3-3. 使用 ray wait

```python
# 当结果可用时处理
def as_available():
    # 创建 futures
    futures = list(map(lambda x: remote_task.remote(x), things))
    # 当我们还有待处理的 futures 时
    while len(futures) > 0:
        ready_futures, rest_futures = ray.wait(futures)
        print(f"Ready {len(ready_futures)} rest {len(rest_futures)}")
        for id in ready_futures:
            print(f'completed value {id}, result {ray.get(id)}')
            time.sleep(1) # 业务逻辑放在这里
        # 我们只需要等待那些尚未可用的
        futures = rest_futures
```

使用 `timeit.time` 并行运行这些函数，你可以看到性能上的差异。需要注意的是，这种性能提升取决于非并行化的业务逻辑（循环中的逻辑）需要多长时间。如果你只是对结果求和，直接使用 `ray.get` 可能没问题，但如果你执行更复杂的操作，你应该使用 `ray.wait`。当我们运行这个示例时，使用 `ray.wait` 大约有 2 倍的性能提升。你可以尝试改变睡眠时间，看看效果如何。

你可能希望为 `ray.wait` 指定几个可选参数之一：

`num_returns`

Ray 在返回前等待完成的 `ObjectRefs` 数量。你应该将 `num_returns` 设置为小于或等于输入 `ObjectRefs` 列表的长度；否则，函数将抛出异常。^(4) 默认值为 1。

`timeout`

返回前等待的最大时间（以秒为单位）。默认为 -1（视为无限）。

`fetch_local`

如果你只关心确保 future 已完成，可以通过将此参数设置为 `false` 来禁用获取结果。

###### 提示

`timeout` 参数在 `ray.get()` 和 `ray.wait()` 中都极其重要。如果未指定此参数，并且你的某个远程函数行为异常（即永不完成），那么 `ray.get()`/`ray.wait()` 将永远不会返回，你的程序将永远阻塞。^(5) 因此，对于任何生产代码，我们建议你在两者中都使用 `timeout` 参数以避免死锁。

Ray 的 `get` 和 `wait` 函数处理超时的方式略有不同。当发生超时时，Ray 不会在 `ray.wait` 上引发异常；相反，它返回的就绪 future 数量会少于 `num_returns`。但是，如果 `ray.get` 遇到超时，Ray 将引发 `GetTimeoutError`。请注意，wait/get 函数的返回并不意味着你的远程函数将被终止；它仍将在专用进程中运行。如果你想释放资源，可以显式终止你的 future（我们将在后面解释）。

###### 提示

由于 `ray.wait` 可以按任意顺序返回结果，因此绝对不要依赖结果的顺序。如果你需要对不同的记录进行不同的处理（例如，测试 A 组和 B 组的混合），你应该在结果中编码此信息（通常使用类型）。

如果你有一个任务在合理时间内未完成（例如，一个落后的任务），你可以使用与 `wait`/`get` 相同的 `ObjectRef` 通过 `ray.cancel` 取消该任务。你可以修改之前的 `ray.wait` 示例，添加超时并取消任何“坏”任务，结果类似于 示例 3-4。

##### 示例 3-4. 带超时和取消的 Ray wait

```python
futures = list(map(lambda x: remote_task.remote(x), [1, threading.TIMEOUT_MAX]))
# 当我们还有待处理的 futures 时
while len(futures) > 0:
    # 实际上，10 秒对于大多数情况来说太短了。
    ready_futures, rest_futures = ray.wait(futures, timeout=10, num_returns=1)
    # 如果我们得到的就绪 future 少于 num_returns
    if len(ready_futures) < 1:
        print(f"Timed out on {rest_futures}")
        # 你不必取消，但如果你的任务使用了大量资源
        ray.cancel(*rest_futures)
        # 你应该中断，因为你已经超过了超时时间
        break
    for id in ready_futures:
        print(f'completed value {id}, result {ray.get(id)}')
        futures = rest_futures
```

###### 警告

取消任务不应成为你正常程序流程的一部分。如果你发现自己经常需要终止任务，你应该调查发生了什么。对已取消任务的任何后续 `wait` 或 `get` 调用都是未定义的，可能会引发异常或返回不正确的结果。

我们在上一章跳过的另一个小点是，虽然到目前为止的示例只返回单个值，但 Ray 远程函数可以返回多个值，就像普通的 Python 函数一样。

容错性是分布式环境中运行的重要考虑因素。如果执行任务的 worker 意外死亡，^(6) Ray 将重新运行任务（在延迟之后），直到任务成功或超过最大重试次数。我们将在 [待补充链接] 中更详细地介绍容错性。

# 远程 Ray 函数的组合

你可以通过组合远程函数使其更加强大。Ray 中远程函数组合的两种最常见方法是流水线化和嵌套并行。你可以使用嵌套并行来组合函数以表达递归函数。Ray 还允许你表达顺序依赖关系，而无需在驱动程序中阻塞/收集结果，这被称为“流水线化”。



你可以通过将早期 `ray.remote` 调用的 `ObjectRef` 作为新远程函数调用的参数，来构建一个流水线函数。Ray 会自动获取这些 `ObjectRef` 并将底层对象传递给你的函数。这种方法使得函数调用之间的协调变得简单。此外，这种方法还能最小化数据传输——结果将直接发送到执行第二个远程函数的节点。下面是一个简单的顺序计算示例 示例 3-5。

##### 示例 3-5\. Ray 流水线/带任务依赖的顺序远程执行

```
@ray.remote
def generate_number(s: int, limit: int, sl: float) -> int :
   random.seed(s)
   time.sleep(sl)
   return random.randint(0, limit)

@ray.remote
def sum_values(v1: int, v2: int, v3: int) -> int :
   return v1+v2+v3

# get result
print(ray.get(sum_values.remote(generate_number.remote(1, 10, .1),
       generate_number.remote(5, 20, .2), generate_number.remote(7, 15, .3))))
```

这段代码定义了两个远程函数，然后启动了第一个函数的三个实例。这三个实例的 `ObjectRef` 被用作第二个函数的输入。在这种情况下，Ray 会等待所有三个实例完成，然后才开始执行 `sum_values`。你不仅可以使用这种方法传递数据，还可以用它来表达基本的工作流风格依赖。你可以传递的 `ObjectRef` 数量没有限制，同时也可以传递“普通”的 Python 对象。

你*不能*使用包含 `ObjectRef` 的 Python 结构（例如，列表、字典或类）来代替直接使用 `ObjectRef`。Ray 只会等待并解析直接传递给函数的 `ObjectRef`。如果你尝试传递一个结构，你将不得不在函数内部自行处理 `ray.wait` + `ray.get`。示例 3-6 展示了 示例 3-5 代码的一个无法工作的变体。

##### 示例 3-6\. 无法工作的带任务依赖的顺序远程函数执行

```
@ray.remote
def generate_number(s: int, limit: int, sl: float) -> int :
   random.seed(s)
   time.sleep(sl)
   return random.randint(0, limit)

@ray.remote
def sum_values(values: []) -> int :
   return sum(values)

# get result
print(ray.get(sum_values.remote([generate_number.remote(1, 10, .1),
       generate_number.remote(5, 20, .2), generate_number.remote(7, 15, .3)])))
```

示例 3-6 是从 示例 3-5 修改而来，它接受一个 `ObjectRef` 列表作为参数，而不是 `ObjectRef` 本身。Ray 不会“深入查看”传入的任何结构。因此，该函数将被立即调用，并且由于类型不匹配，函数将因错误 *TypeError: unsupported operand type(s) for +: *int* and ‘ray._raylet.ObjectRef’* 而失败。你可以通过使用 `ray.wait` + `ray.get` 来修复此错误，但这仍然会过早地启动函数，导致不必要的阻塞。

另一种组合方法是嵌套并行，即你的远程函数启动额外的远程函数。这在许多情况下都非常有用，包括递归算法、将超参数调整与并行模型训练相结合^(7) 等等。让我们看看实现嵌套并行的两种不同方式，如 示例 3-7 所示。

##### 示例 3-7\. 嵌套并行实现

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
    # If we get back anything less than num_returns there was a timeout
    if len(ready_futures) < 1:
        ray.cancel(*rest_futures)
        break
    for id in ready_futures:
        print(f'completed result {ray.get(id)}')
        futures = rest_futures
```

这段代码定义了三个不同的远程函数：

`generate_numbers`
一个生成随机数的简单函数。

`remote_objrefs`
调用多个远程函数并返回结果 `ObjectRef`。

`remote_values`
调用多个远程函数，等待它们完成，并返回结果值。

正如你从这个例子中看到的，嵌套并行允许两种不同的方法。在第一种情况（`remote_objrefs`）中，你将所有 `ObjectRef` 返回给聚合函数的调用者。在这种情况下，调用代码负责等待所有远程函数完成并处理结果。在第二种情况（`remote_values`）中，聚合函数等待所有远程函数执行完成，并返回实际的执行结果。

返回所有 `ObjectRef` 允许在非顺序消费方面具有更大的灵活性，正如之前在 `ray.await` 中描述的那样，但它不适用于许多递归算法。对于许多递归算法（例如，快速排序、阶乘等），我们需要执行多个级别的组合步骤，这要求在每个递归级别上组合结果。

# Ray Remote 最佳实践

在使用远程函数时，请记住不要让它们过于细小。如果任务非常小，使用 Ray 可能会比不使用 Ray 的纯 Python 耗时更长。原因在于每次任务调用都有相当大的开销（例如，调度、数据传递、进程间通信、更新系统状态）。为了从并行执行中获得真正的优势，你需要确保这个开销与函数本身的执行时间相比可以忽略不计。^(8)

正如本章所述，Ray remote 最强大的功能之一是能够并行化函数的执行。一旦你调用远程函数，对远程对象（future）的句柄会立即返回，调用者可以继续本地执行或调用额外的远程函数。如果此时你调用 `ray.get()`，你的代码将阻塞等待远程函数完成，结果就是你将失去并行性。为了确保代码的并行化，你应该只在绝对需要数据来继续主线程执行时才调用 `ray.get()`。此外，如上所述，建议使用 `ray.wait` 而不是直接使用 `ray.get`。另外，如果一个远程函数的结果是执行另一个远程函数所必需的，请考虑使用流水线（如上所述）来利用 Ray 的任务协调功能。

当你向远程函数提交参数时，Ray 并不是直接将它们提交给远程函数，而是将参数复制到对象存储中，然后将 `ObjectRef` 作为参数传递。因此，如果你将相同的参数发送给多个远程函数，你会因为多次将相同数据存储到对象存储而付出（性能）代价。数据越大，代价越大。为了避免这种情况，如果你需要将相同的数据传递给多个远程函数，更好的选择是首先将共享数据放入对象存储，然后使用生成的 `ObjectRef` 作为函数的参数。我们在 “Ray 对象” 中演示了如何做到这一点。



正如我们将在第 5 章中展示的，远程函数调用是由`Raylet`组件完成的。如果你从单个客户端调用大量远程函数，所有这些调用都将由单个`Raylet`执行，因此，给定的`Raylet`处理这些请求需要一定时间，这可能导致启动所有函数时出现延迟。一个更好的方法，如[Ray 设计模式](https://docs.ray.io/en/latest/ray-design-patterns/tree-of-tasks.html)中所述，是使用调用树——即上一节描述的嵌套函数调用。基本上，客户端创建多个远程函数，每个函数又创建更多远程函数，依此类推。在这种方法中，调用被分散到多个`Raylet`上，从而允许调度更快地发生。

每次你使用`@ray.remote`装饰器定义远程函数时，Ray 都会将这些定义导出到所有 Ray 工作节点，这需要时间（特别是如果你有很多节点）。为了减少函数导出的次数，一个好的做法是在顶层、循环和使用它们的局部函数之外，定义尽可能多的远程任务。

## 通过一个示例将其整合

由其他模型组成的机器学习模型，例如集成模型，非常适合使用 Ray 进行评估。示例 3-8 展示了如何使用 Ray 的函数组合来构建一个假设的网页链接垃圾邮件模型。

### 示例 3-8\. 集成示例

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
    spammers_url = "https://raw.githubusercontent.com/matomo-org/referrer-spam-list/master/spammers.txt"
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
def combine_is_spam(us: Tuple[str, str], model1: bool, model2: bool, model3: bool) -> Tuple[str, str, bool]:
    # Questionable fake ensemble
    score = model1 * 0.2 + model2 * 0.4 + model3 * 0.4
    if score > 0.2:
        return True
    else:
        return False
```

通过使用 Ray，你不需要将评估所有模型的时间相加，而只需等待最慢的模型，所有其他更快完成的模型都是“免费的”。例如，如果模型运行时间相等，串行评估这些模型（不使用 Ray）将花费几乎三倍的时间。

# 结论

在本章中，你了解了 Ray 的一个基本特性——远程函数的调用及其用于在多个核心和机器上创建 Python 并行异步执行的用途。你还学习了等待远程函数执行完成的多种方法，以及如何使用`ray.wait`来防止代码中的死锁。最后，你了解了远程函数组合以及如何将其用于基本的执行控制（迷你工作流）。你还学习了如何实现嵌套并行，即你可以并行调用多个函数，而这些函数中的每一个又可以依次调用更多并行函数。在下一章中，你将学习如何在 Ray 中使用 actor 管理状态。

^(1) 一种花哨的说法，即同时运行多个任务而不相互等待。

^(2) Ray 不会“深入”类或结构体内部来解析 future，因此如果你有一个包含 future 的列表的列表或一个包含 future 的类，Ray 不会解析“内部”的 future。

^(3) 默认情况下小于 100 KiB。

^(4) 目前，如果传入的`ObjectRef`列表为空，Ray 会将其视为特殊情况，并立即返回，无论`num_returns`的值如何。

^(5) 如果你在交互式环境中工作，你可以通过`SIGINT`或 Jupyter 中的停止按钮来修复这个问题。

^(6) 要么是因为进程崩溃，要么是因为机器故障。

^(7) 然后你可以并行训练多个模型，并使用数据并行梯度计算来训练每个模型，从而实现嵌套并行。

^(8) 作为练习，你可以从示例 2-4 的函数中移除 sleep，你会看到在 Ray 上执行远程函数比常规函数调用花费的时间长数倍。开销不是恒定的，而是取决于你的网络、调用参数的大小等。例如，如果你只有少量数据要传输，开销会比传输整个维基百科文本作为参数时要低。

## 第 4 章\. 远程 Actor

在上一章中，你了解了 Ray 远程函数，它们对于无状态函数的并行执行非常有用。但如果你需要在调用之间维护状态呢？这种情况的例子从简单的计数器到训练中的神经网络再到模拟器环境都有。在这些情况下维护状态的一个选项是将状态与结果一起返回，并将其传递给下一次调用。虽然从技术上讲这可行，但这并不是最佳解决方案，因为需要传递大量数据（尤其是当状态大小开始增长时）。Ray 使用一个称为 actor 的概念来管理状态，我们将在本章中介绍。

> **注意**
> 就像 Ray 的“远程”函数一样，所有 Ray Actor 都是“远程”actor，即使它们在同一台机器上运行。

简而言之，actor 是一个具有地址（句柄）的计算机进程。这意味着它也可以在内存中存储东西——对该进程是私有的。在深入探讨如何实现和扩展 Ray actor 的细节之前，让我们先看看它们背后的概念。Actor 来自 actor 模型设计模式。理解 actor 模型是有效管理状态和并发的关键。

## 理解 Actor 模型

[Actor 模型](https://en.wikipedia.org/wiki/Actor_model)是一个用于处理并发计算的概念模型，由 Carl Hewitt 于 1973 年提出。该模型的核心是 actor——一个具有自身状态的并发计算通用原语。

Actor 有一个简单的[工作](https://mattferderer.com/what-is-the-actor-model-and-when-should-you-use-it)：

*   存储数据

*   从其他 actor 接收消息

*   向其他 actor 传递消息

*   创建额外的子 actor



Actor 存储的数据对外部是隐藏的，只能由 Actor 自身访问/修改。要改变 Actor 的状态，必须向该 Actor 发送消息来修改状态。（可与面向对象编程中的方法调用进行比较。）为确保 Actor 状态的一致性，Actor 一次只处理一个请求。这意味着对于给定的 Actor，所有方法调用都是全局串行化的。为了提高吞吐量，人们通常会创建一个 Actor 池（假设他们可以对 Actor 的状态进行分片或复制）。

Actor 模型非常适合许多分布式系统场景。以下是使用 Actor 模型可能带来优势的一些典型用例：

*   你需要处理大量分布式状态，而这些状态在调用之间难以同步。

*   你想使用单线程对象，这些对象不需要外部组件的大量交互。

在这两种情况下，你都会在 Actor 内部实现工作的独立部分。你可以将每一块独立的状态放入自己的 Actor 中，然后任何状态的更改都通过该 Actor 进行。大多数 Actor 系统实现通过仅使用单线程 Actor 来避免并发问题。

既然你已经了解了 Actor 模型的一般原理，让我们更深入地了解 Ray 的远程 Actor。

# 基本的 Ray 远程 Actor

Ray 将远程 Actor 实现为一个有状态的工作进程。当你创建一个新的远程 Actor 时，Ray 会创建一个新的工作进程，并在该工作进程上调度 Actor 的方法。

Actor 的一个常见例子是银行账户。让我们看看如何使用 Ray 远程 Actor 实现一个账户。创建 Ray 远程 Actor 就像用 `@ray.remote` 装饰器装饰一个 Python 类一样简单（示例 4-1）。

##### 示例 4-1\. 实现 Ray 远程 Actor

```python
@ray.remote
class Account:
   def __init__(self, balance: float, minimal_balance: float):
       if balance < minimal_balance:
           raise Exception("Starting balance is less then minimal balance")
       self.balance = balance
       self.minimal = minimal_balance

   def balance(self) -> float:
       return self.balance

   def deposit(self, amount: float) -> float:
       if amount < 0:
          raise Exception("Can not deposit negative amount")
       self.balance = self.balance + amount
       return self.balance

   def withdraw(self, amount: float) -> float:
       if amount < 0:
          raise Exception("Can not withdraw negative amount")

       balance = self.balance - amount
       if balance < self.minimal:
           raise Exception("Withdraw is not supported by current balance")
       self.balance = balance
       return balance
```

`Account` Actor 类本身相当简单，有四个方法：

构造函数

创建一个账户，基于初始余额和最低余额。它还确保当前余额大于最低余额，否则抛出异常。

余额

返回账户的当前余额。由于 Actor 的状态是私有的，只能通过 Actor 的方法访问。

存款

向账户存入一定金额并返回新余额。

取款

从账户中取出一定金额并返回新余额。它还确保剩余余额大于预定义的最低余额，否则抛出异常。

现在你已经定义了这个类，你需要使用 Ray 的 `.remote` 来创建这个 Actor 的一个实例。

```python
account_actor = Account.remote(balance = 100.,minimal_balance=20.)
```

这里的 `account_actor` 代表一个 Actor 句柄。这些句柄在 Actor 的生命周期中扮演着重要角色。当初始 Actor 句柄在 Python 中超出作用域时，Actor 进程将自动终止（注意，在这种情况下 Actor 的状态会丢失）。

###### 提示

你可以从同一个类创建多个不同的 Actor，它们各自拥有自己独立的状态。

与 `ObjectRef` 类似，你可以将 Actor 句柄作为参数传递给另一个 Actor、Ray 远程函数或 Python 代码。注意 示例 4-1 使用 `@ray.remote` 注解将一个普通的 Python 类定义为 Ray 远程 Actor。或者，你也可以利用以下代码将 Python 类转换为远程 Actor：

```python
Account = ray.remote(Account)
account_actor = Account.remote(balance = 100.,minimal_balance=20.)
```

一旦你有了一个远程 Actor，你就可以使用 示例 4-2 中的代码来调用它。

##### 示例 4-2\. 调用远程 Actor

```python
print(f"Current balance {ray.get(account_actor.balance.remote())}")
print(f"New balance {ray.get(account_actor.withdraw.remote(40.))}")
print(f"New balance {ray.get(account_actor.deposit.remote(30.))}")
```

###### 提示

为了处理存款和取款方法可能抛出的异常，示例 4-2 中的代码应该用 `try/except` 子句进行增强：

```python
try:
   print(f"New balance {ray.get(account_actor.withdraw.remote(-40.))}")
except Exception as e:
   print(f"Oops! {e} occurred.")
```

这将确保代码能够拦截 Actor 代码抛出的所有异常并执行所有必要的操作。

你也可以使用以下方式创建命名 Actor：

```python
account_actor = Account.options(name='Account')\
   	.remote(balance = 100.,minimal_balance=20.)
```

一旦 Actor 有了名字，你就可以在代码的任何地方使用这个名字来获取 Actor 的句柄：

```python
ray.get_actor('Account')
```

如上所述，默认的 Actor 生命周期与其句柄在作用域内相关联。Actor 的生命周期可以与其句柄在作用域内解耦，允许 Actor 在驱动进程退出后仍然存在。你可以通过将 `lifetime` 参数指定为 `detached` 来创建一个分离的 Actor，如下所示：

```python
account_actor = Account.options(name='Account', , lifetime="detached")\
   	.remote(balance = 100.,minimal_balance=20.)
```

理论上，你可以不指定名称就创建一个分离的 Actor，但使用命名的分离 Actor 是有意义的，这样你可以在代码的任何地方通过名称访问它们，即使 Actor 的句柄已经超出作用域。分离的 Actor 本身可以拥有任何其他任务和对象。此外，你可以手动删除 Actor，可以从 Actor 内部使用 `ray.actor.exit_actor()`，或者使用 Actor 的句柄 `ray.kill(account_actor)`。如果你知道不再需要特定的 Actor 并希望回收资源，这会很有用。如上所示，创建一个基本的 Ray Actor 并管理其生命周期相当容易，但如果运行 Actor 的 Ray 节点因某种原因宕机了会怎样？^(1) `@ray.remote` 注解允许你指定两个[参数](https://docs.ray.io/en/master/package-ref.html#ray-remote)来控制这种情况下的行为：

`max_restarts`

指定 Actor 在意外死亡时应重启的最大次数。最小有效值为 0（默认），表示不需要重启。值为 -1 表示应无限期重启 Actor。

`max_task_retries`

指定如果 Actor 的任务因系统错误而失败时应重试多少次。如果设置为 -1，系统将重试失败的任务直到任务成功，或者 Actor 达到其 `max_restarts` 限制。如果设置为 n > 0，系统将重试失败的任务最多 n 次，之后任务将在 [`ray.get`](https://docs.ray.io/en/master/package-ref.html#ray.get) 时抛出 `RayActorError` 异常。



正如下一章以及[此处](https://docs.ray.io/en/master/fault-tolerance.html#actors)将进一步解释的那样，当一个 actor 被重启时，Ray 会通过重新运行其构造函数来重建其状态。这意味着，如果在 actor 执行期间状态发生了变化，该变化将会丢失。为了保留此类状态，actor 必须实现其自定义的持久化机制。在我们的示例中，由于我们没有使用 actor 持久化，因此在故障时 actor 的状态会丢失。这对于某些用例可能是可以接受的，但对于其他用例则不行（另请参阅此 [Ray 模式](https://docs.ray.io/en/master/ray-design-patterns/fault-tolerance-actor-checkpointing.html)）。在下一节中，你将学习如何以编程方式实现自定义 actor 持久化。

# 实现 Actor 的持久化

在此实现中，状态被整体保存，如果状态的大小相对较小且状态变化相对不频繁，这种方法效果足够好。同时，为了保持示例简单，使用了本地磁盘持久化。实际上，对于分布式 Ray 场景，你应该考虑使用 NFS、S3 或数据库，以便能够从 Ray 集群中的任何节点访问 actor 的数据。持久化账户 actor 在示例 4-3 中展示。^(2)

##### 示例 4-3\. 持久化账户 actor

```python
@ray.remote
class Account:
   def __init__(self, balance: float, minimal_balance: float, account_key: str, basedir: str = '.'):
       self.basedir = basedir
       self.key = account_key
       if not self.restorestate():
           if balance < minimal_balance:
               raise Exception("Starting balance is less then minimal balance")
           self.balance = balance
           self.minimal = minimal_balance
           self.storestate()

   def balance(self) -> float:
       return self.balance

   def deposit(self, amount: float) -> float:
       if amount < 0:
          raise Exception("Can not deposit negative amount")
       self.balance = self.balance + amount
       self.storestate()
       return self.balance

   def withdraw(self, amount: float) -> float:
       if amount < 0:
          raise Exception("Can not withdraw negative amount")
       balance = self.balance - amount
       if balance < self.minimal:
           raise Exception("Withdraw is not supported by current balance")
       self.balance = balance
       self.storestate()
       return balance

   def restore_state(self) -> bool:
       if exists(self.basedir + '/' + self.key):
           with open(self.basedir + '/' + self.key, "rb") as f:
               bytes = f.read()
           state = ray.cloudpickle.loads(bytes)
           self.balance = state['balance']
           self.minimal = state['minimal']
           return True
       else:
           return False

   def store_state(self):
       bytes = ray.cloudpickle.dumps({'balance' : self.balance, 'minimal' : self.minimal})
       with open(self.basedir + '/' + self.key, "wb") as f:
           f.write(bytes)
```

如果我们将此实现与原始实现（示例 4-1）进行比较，我们会注意到几个重要的变化：

*   这里构造函数有两个额外的参数 - `account_key` 和 `basedir`。账户密钥是账户的唯一标识符，也用作持久化文件的名称。`basedir` 是用于存储持久化文件的基础目录。当构造函数被调用时，我们首先检查是否存在为此账户保存的持久化状态，如果存在，我们忽略传入的余额和最低余额，并从持久化中恢复它们。

*   类中添加了两个额外的方法 - `store_state` 和 `restore_state`。`store_state` 是一个将 actor 状态存储到文件中的方法。状态信息表示为一个字典，其中键是状态元素的名称，值是状态元素的值。我们使用 Ray 的 cloud pickling 实现将此字典转换为字节字符串，然后将此字节字符串写入由账户密钥和基础目录定义的文件中。^(3) `restore_state` 是一个从由账户密钥和基础目录定义的文件中恢复状态的方法。它从文件中读取二进制字符串，并使用 Ray 的 cloud pickling 实现将其转换为字典。然后，它使用字典的内容来填充状态。

*   最后，两个改变状态的方法 `deposit` 和 `withdrawal` 都使用 `store_state` 方法来更新持久化。

示例 4-3 中展示的实现工作正常，但我们的账户 actor 实现现在包含了太多持久化特定的代码，并且与文件持久化紧密耦合。一个更好的解决方案是将持久化特定的代码分离到一个单独的类中。

我们首先定义一个抽象类，该类定义了任何持久化类都必须实现的方法（示例 4-4）。

##### 示例 4-4\. 基础持久化类

```python
class BasePersitence:
   def exists(self, key:str) -> bool:
       pass
   def save(self, key: str, data: dict):
       pass
   def restore(self, key:str) -> dict:
       pass
```

这个类定义了所有具体持久化实现都必须实现的方法。有了这个基础，可以定义一个实现基础持久化的文件持久化类，如示例 4-5 所示。

##### 示例 4-5\. 文件持久化类

```python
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

此实现将我们原始实现（示例 4-3）中的大部分持久化特定代码提取了出来。现在可以简化和泛化账户实现（示例 4-6）。

##### 示例 4-6\. 具有可插拔持久化的持久化 actor

```python
@ray.remote
class Account:
   def __init__(self, balance: float, minimal_balance: float, account_key: str,
                persistence: BasePersitence):
       self.persistence = persistence
       self.key = account_key
       if not self.restorestate():
           if balance < minimal_balance:
               print(f"Balance {balance} is less then minimal balance {minimal_balance}")
               raise Exception("Starting balance is less then minimal balance")
           self.balance = balance
           self.minimal = minimal_balance
           self.storestate()
………………………..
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

这里只展示了与我们原始持久化 actor 实现（示例 4-3）相比的代码更改。请注意，构造函数现在接受 `BasePersistence` 类，这允许在不更改 actor 代码的情况下轻松更改持久化实现。此外，`restore_state` 和 `savestate` 方法被泛化，将所有持久化特定的代码移动到持久化类中。



此实现足够灵活，可以支持不同的持久化实现，但如果持久化实现需要与持久化源（例如数据库连接）保持永久连接，则可能因同时维护过多连接而变得不可扩展。在这种情况下，我们可以将持久化实现为[额外的 actor](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray/actors/persistent_account_2actors.py)。但这需要对该 actor 进行扩展。让我们看看 Ray 为扩展 actor 提供的选项。

# 扩展 Ray 远程 Actor

本章前面描述的原始 actor 模型通常假设 actor 是轻量级的，例如只包含单个状态片段，且不需要扩展/并行化。在 Ray 及类似系统中，^(4) actor 常用于更粗粒度的实现，可能需要扩展。^(5)

与 Ray 远程函数类似，你可以通过"池"水平扩展 actor（跨进程/机器），或垂直扩展（提供更多资源）。“资源/垂直扩展”部分介绍了如何请求更多资源，但现在让我们专注于水平扩展。

你可以使用`ray.util`模块提供的 Ray actor 池为 actor 水平添加更多进程。该类类似于`multiprocessing`池，允许你在固定的 actor 池上调度任务。它有效地将一组固定的 actor 作为单个实体使用，并管理池中哪个 actor 接收下一个请求。请注意，池中的 actor 仍然是独立的 actor，它们的状态不会合并。因此，这种扩展选项仅在 actor 状态在构造函数中创建且在 actor 执行期间不更改的情况下有效。

让我们看看如何使用 actor 池来提高我们账户类与[持久化 actor](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray/actors/persistent_account_2actors.py)的可扩展性（示例 4-7）。

##### 示例 4-7\. 使用 actor 池实现持久化

```
pool = ActorPool([FilePersistence.remote(), FilePersistence.remote(), FilePersistence.remote()])

@ray.remote
class Account:
   def __init__(self, balance: float, minimal_balance: float, account_key: str, persistence: ActorPool):
       self.persistence = persistence
       self.key = account_key
       if not self.restorestate():
           if balance < minimal_balance:
               print(f"Balance {balance} is less then minimal balance {minimal_balance}")
               raise Exception("Starting balance is less then minimal balance")
           self.balance = balance
           self.minimal = minimal_balance
           self.storestate()
………………………………………..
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
       self.persistence.submit(lambda a, v: a.save.remote(v), (self.key,
                                   {'balance' : self.balance, 'minimal' : self.minimal}))
```

这里只显示了与原始实现相比的代码更改（完整代码在[此处](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray/actors/persistent_account_2actors_pool.py)）。代码首先创建一个包含 3 个相同`FilePersistence` actor 的池，然后将此池传递给`Account`实现。基于池的执行语法是一个 lambda 函数，它接受两个参数——一个 actor 引用和一个要提交给函数的值。这里的限制是值是单个对象。对于具有多个参数的函数，解决方案之一是使用可以包含任意数量组件的元组。函数本身被定义为所需 actor 方法上的远程函数。池上的执行是异步的（它只是在内部将请求路由到其中一个远程 actor）。这允许加速`store_state`方法的执行，该方法不需要数据存储的结果。这里的实现不等待状态存储结果，它只是开始执行。另一方面，`restore_state`方法需要池调用的结果才能继续。池实现内部管理等待执行结果就绪的过程，并通过`get_next()`函数公开此功能（请注意，这是一个阻塞调用）。池的实现管理一个执行结果队列（与请求顺序相同），这意味着每当我们需要从池中获取结果时，必须先清空池结果队列以确保获得正确的结果。除了 actor 池提供的基于多进程的扩展外，Ray 还支持通过并发扩展 actor 的执行。Ray 在 actor 内提供两种类型的并发——线程和异步执行。

在 actor 内部使用并发时，请记住 Python 的[全局解释器锁（GIL）](https://wiki.python.org/moin/GlobalInterpreterLock)一次只允许一个 Python 代码线程运行。这意味着纯 Python 不会提供真正的并行性。另一方面，如果你调用`Numpy`、`Cython`、`Tensorflow`或`PyTorch`代码，这些库在调用 C/C++函数时会释放 GIL。通过重叠等待 IO 或在本机库中工作的时间，线程和异步 actor 执行都可以实现一定的并行性。

`AsyncIO`可以被视为协作式多任务处理，你的代码或库需要明确发出信号表明它正在等待结果，Python 可以通过显式切换执行上下文来继续执行另一个任务。`AsyncIO`的工作原理是让单个进程运行事件循环，并在任务 yield/await 时更改其正在执行的任务。`AsyncIO`通常比多线程执行开销更低，并且可能更容易理解。Ray Actor（但不是远程函数）与`AsyncIO`集成，允许你编写异步 actor 方法。

当你的代码花费大量时间阻塞但不通过调用`await`让出控制权时，你应该使用线程执行。线程由操作系统管理，决定何时运行哪个线程。使用线程执行可能涉及更少的代码更改，因为你不需要明确指定代码在哪里让出。这也可能使线程执行更难理解。

在使用线程和`AsyncIo`访问或修改对象时，你需要小心并选择性地使用锁。在这两种方法中，你的对象共享相同的内存。通过使用锁，你可以确保只有一个线程或任务可以访问特定内存。锁有一些开销。^(6) 因此，actor 并发的使用主要适用于状态在构造函数中填充且永不更改的用例。



要创建一个使用 AsyncIo 的 actor，你至少需要定义一个异步方法。在这种情况下，Ray 会为执行 actor 的方法创建一个 AsyncIo 事件循环。从调用者的角度来看，向这些 actor 提交任务与向普通 actor 提交任务是相同的。唯一的区别是，当任务在 actor 上运行时，它会被发布到一个在后台线程或线程池中运行的 AsyncIo 事件循环（注意，在异步 actor 方法内部不允许使用阻塞的 `ray.get` 或 `ray.wait` 调用，因为它们会阻塞事件循环的执行），而不是直接在主线程上运行。一个非常简单的异步 actor 示例见 示例 4-8。

##### 示例 4-8. 简单的异步 actor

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

因为方法 `computation` 被定义为 `async`，Ray 将创建一个异步 actor。请注意，与需要 `await` 来调用的普通 `async` 方法不同，使用 Ray 异步 actor 不需要任何特殊的调用语义。此外，Ray 允许你在创建 actor 时指定异步 actor 执行的最大并发度：

```python
actor = AsyncActor.options(max_concurrency=5).remote()
```

要创建一个线程化 actor，你需要在创建 actor 时指定 `max_concurrency`（示例 4-9）。

##### 示例 4-9. 简单的线程化 actor

```python
@ray.remote
class ThreadedActor:
   def computation(self, num):
       print(f'Actor waiting for {num} sec')
       for x in range(num):
           sleep(1)
           print(f'Actor slept for {x+1} sec')
       return num

actor = ThreadedActor.options(max_concurrency=3).remote()
```

###### 提示

因为异步和线程化 actor 都使用 `max_concurrency`，所以可能会有点混淆创建的是哪种类型的 actor。需要记住的是，如果使用了 `max_concurrency`，它可能是异步 actor，也可能是线程化 actor。如果 actor 的至少一个方法是异步的，那么它就是异步 actor；否则，它就是线程化 actor。

那么，我们的实现应该使用哪种扩展方法呢？这篇 [博客文章](https://leimao.github.io/blog/Python-Concurrency-High-Level/) 对不同方法的特性进行了很好的总结（表 4-1）。

表 4-1. 不同 actor 扩展方法的比较

| 扩展方法 | 特性 | 使用标准 |
| --- | --- | --- |
| Actor 池 | 多进程，高 CPU 利用率 | CPU 密集型 |
| 异步 actor | 单进程，单线程，协作式多任务，任务协作决定切换。 | 慢速 IO 密集型 |
| 线程化 actor | 单进程，多线程，抢占式多任务，操作系统决定任务切换。 | 快速 IO 密集型和你无法控制的非异步库 |

# Ray 远程 Actor 的最佳实践

因为 Ray 远程 actor 实际上是远程函数，所以前一章描述的所有 Ray 远程最佳实践都适用。此外，还有一些特定于 actor 的最佳实践。

如前所述，Ray 提供了对 actor 容错的支持。具体到 actor，你可以指定 `max_restarts` 来自动启用 Ray actor 的重启。这意味着当你的 actor 或托管该 actor 的节点崩溃时，actor 将自动重建。然而，这并没有提供恢复 actor 中应用程序级状态的方法。请考虑本章描述的 actor 持久化方法，以确保执行级状态也能恢复。如果你的应用程序中有必须更改的全局变量，不要在远程函数中更改它们，而是使用 actor 来封装它们，并通过 actor 的方法访问它们。这是因为远程函数在不同的进程中运行，不共享相同的地址空间，因此这些更改不会在 Ray 驱动程序和远程函数之间同步。一个常见的应用程序用例是多次对不同数据集执行相同的远程函数。直接使用远程函数可能会因为为每个函数创建新进程而导致延迟。它还可能因大量进程而使 Ray 集群不堪重负。对于这种用例，一个更可控的选择是使用 Actor 池。在这种情况下，池提供了一组可控的、随时可用（没有进程创建延迟）的工作进程用于执行。由于池维护其请求队列，此选项的编程模型与启动独立远程函数相同，但提供了更好的可控执行环境。

# 结论

在本章中，你学习了如何使用 Ray 远程 actor 在 Ray 中实现有状态执行。你了解了 actor 模型以及如何实现 Ray 远程 actor。请注意，Ray 内部大量依赖于使用 actor，例如，用于多节点[同步](https://docs.ray.io/en/master/advanced.html#multi-node-synchronization-using-signalactor)、流处理（见第 6 章）、微服务实现（见第 7 章）等。它也广泛用于机器学习实现，例如，参见使用 actor 实现[参数服务器](https://ray-project.github.io/2018/07/15/parameter-server-in-fifteen-lines.html)。你还学习了如何通过实现 actor 的持久化来提高 actor 的可靠性，并看到了一个简单的持久化实现示例。最后，你了解了 Ray 提供的用于扩展 actor 的选项、它们的实现和权衡。在下一章中，我们将讨论 Ray 的更多设计细节。

^(1) 请注意，Python 异常不被视为系统错误，不会触发重启，相反，异常将被保存为调用的结果，actor 将继续正常运行。

^(2) 在此实现中，我们使用了文件系统持久化，但相同的方法可用于其他类型的持久化，例如 S3 或数据库。

^(3) 关于云序列化的详细讨论，请参见第 5 章。

^(4) 包括 Akka

^(5) 粗粒度 actor 意味着单个 actor 可能包含多个状态片段，而不是细粒度 actor，其中每个状态片段都表示为一个单独的 actor。这类似于[粗粒度锁](https://www.martinfowler.com/eaaCatalog/coarseGrainedLock.html)的概念。

^(6) 增加更多“等待”锁的进程/线程。

# 第 5 章. Ray 设计细节

既然你已经创建并使用了远程函数和 actor，是时候了解幕后发生的事情了。在本章中，你将学习重要的分布式系统概念，如容错、Ray 如何管理资源以及加速远程函数和 actor 的方法。这些细节中的许多在以分布式方式使用 Ray 时最为重要，但即使是本地用户也能受益。扎实掌握 Ray 的工作原理将帮助你决定如何以及何时使用它。

# 容错



# 容错性

容错性指的是系统如何处理从用户代码到框架本身或其运行机器的各类故障。Ray 为每个系统量身定制了不同的容错机制。与许多系统一样，Ray 无法从“头”节点故障中恢复。^(1) 总体而言，Ray 的[架构](https://www.usenix.org/system/files/osdi18-moritz.pdf)（图 5-1）由应用层和系统层组成，两者都能处理故障。

> **警告**
>
> Ray 中存在一些目前无法通过配置消除的“不可恢复”错误。如果头节点、全局控制存储或应用程序与头节点之间的连接发生故障，你的应用程序将会失败，并且无法被 Ray 恢复。如果你需要针对这些情况的容错能力，你必须自行实现高可用性，很可能需要使用 Zookeeper 或类似的底层工具。

系统层由三个主要组件组成：全局控制存储、分布式调度器和分布式对象存储。除了全局控制存储，所有组件都具有水平可扩展性和容错性。

![图 0501](img/fig_0501.png)

> **图 5-1. Ray 整体架构**

Ray 架构的核心是一个全局控制存储，它维护着整个系统的控制状态。在内部，GCS 是一个具有发布/订阅^(2)功能的键值存储。目前，GCS 是一个单点故障，运行在头节点上。集中维护 Ray 状态的 GCS 的使用，通过使系统层的其余组件无状态，显著简化了整体架构。这种设计是容错的基础（即，在故障时，组件只需重启并从 GCS 读取谱系），并使得独立扩展分布式对象存储和调度器变得容易，因为所有组件都通过 GCS 共享所需的状态。

由于远程函数不包含任何持久状态，从其故障中恢复相对简单。Ray 会不断重试，直到成功或达到最大重试次数。如前一章所述，你可以通过 `@ray.remote` 注解中的 `max_retries` 参数来控制重试次数。为了尝试并更好地理解 Ray 的容错性，你应该编写一个“不稳定”的远程函数，该函数有一定概率失败，如示例 5-1 所示。

### 示例 5-1. 自动重试远程函数

```python
@ray.remote
def flaky_remote_fun(x):
    import random
    import sys
    if random.randint(0, 2) == 1:
        sys.exit(0)
    return x

r = flaky_remote_fun.remote(1)
```

如果你的不稳定函数失败，你会在 stderr 看到 `WARNING worker.py:1215 -- A worker died or was killed while executing a task by an unexpected system error.` 输出。当你执行 `ray.get` 时，你仍然会得到正确的值，这证明了 Ray 的容错性。

> **提示**
>
> 或者，为了观察容错的实际效果，如果你运行的是一个分布式 Ray 集群，你可以通过返回主机名来找到运行远程函数的节点，然后在运行请求时关闭该节点。

远程 Actor 是容错性的一个复杂案例，因为它们内部包含状态。在[待补充]章节中，这就是为什么你探索了持久化和恢复该状态的不同选项。Actor 可能在任何阶段发生故障：设置、消息处理或消息之间。

与 Ray 远程函数不同，如果 Actor 在处理消息时失败，Ray 不会自动重试它。即使你设置了 `max_restarts` 也是如此。Ray 会重启你的 Actor 以处理下一条消息。出错时，你会收到一个 `RayActorError` 异常。

> **提示**
>
> Ray Actor 是延迟初始化的，因此在初始化阶段失败与在第一条消息上失败是相同的。

当 Actor 在消息之间失败时，Ray 会在下次被调用时自动尝试恢复该 Actor，最多重试 `max_retries` 次。如果你的状态恢复代码编写得当，消息之间的故障通常是不可见的，除了处理时间稍慢。如果你没有状态恢复，每次重启都会将 Actor 重置为初始值。

如果你的应用程序失败，你应用程序使用的几乎所有资源最终都会被垃圾回收。一个例外是分离资源，^(3) 只要集群没有故障，Ray 会在你当前程序的生命周期之外按配置重启它们。^(4)

Ray 不会在对象首次存储后自动尝试重新创建丢失的对象。你可以配置 Ray 在访问时尝试重新创建丢失的对象。在下一节中，你将了解更多关于 Ray 对象以及如何配置该弹性的信息。

# Ray 对象

Ray 对象可以包含任何可序列化的内容（下一节介绍），包括对其他 Ray 对象的引用，称为 `ObjectRefs`。`ObjectRef` 本质上是一个引用远程对象的唯一 ID，在概念上类似于 futures。Ray 对象会为任务结果以及 Actor 和远程函数的大参数自动创建。你可以通过调用 `ray.put` 手动创建对象，这将返回一个立即就绪的 `ObjectRef`，例如 `o = ray.put(1)`。

> **提示**
>
> 通常，最初，小对象存储在其所有者的进程内存储中，而 Ray 将大对象存储在生成它们的 worker 上。这允许 Ray 平衡每个对象的内存占用和解析时间。

对象的所有者是创建初始 `ObjectRef` 的 worker，它通过提交创建任务或调用 `ray.put` 来创建。所有者通过引用计数管理对象的生命周期。

> **提示**
>
> 引用计数使得在定义对象时，当你用完它们时将它们设置为 `None` 或确保它们超出作用域变得尤为重要。Ray 的引用计数容易受到循环引用的影响，即对象相互引用。通过运行 `ray memory --group-by STACK_TRACE` 打印集群中存储的对象，是查找 Ray 无法垃圾回收的对象的好方法。

Ray 对象是不可变的，这意味着它们不能被修改。需要注意的是，如果你更改了从 Ray 读取的对象（例如，通过 `ray.get`）或存储在 Ray 中的对象（例如，通过 `ray.put`），更改不会反映在对象存储中。例如示例 5-2。

### 示例 5-2. 不可变的 Ray 对象

```python
remote_array = ray.put([1])
v = ray.get(remote_array)
v.append(2)
print(v)
print(ray.get(remote_array))
```

当你运行上面的代码时，你可以看到虽然你可以修改一个值，但更改不会传播到对象存储。

如果一个参数或返回值很大且使用多次，或者中等大小且频繁使用，那么将其显式存储为对象可能是值得的。然后你可以使用 `ObjectRef` 代替常规参数，它会自动为你转换，如示例 5-3 所示。

### 示例 5-3. 使用 Ray Put

```python
import numpy as np
@ray.remote
def sup(x):
    import random
    import sys
    return len(x)

p = ray.put(np.array(range(0, 1000)))
ray.get([sup.remote(p), sup.remote(p), sup.remote(p)])
```

当另一个节点需要一个对象时，它会询问所有者谁拥有该对象的任何副本，然后获取并创建该对象的本地副本。这意味着同一个对象在不同节点的对象存储中可能有许多副本。Ray 不会主动复制对象，因此 Ray 也可能只有一个对象的副本。



默认情况下，当你尝试获取一个丢失的对象时，Ray 会抛出 `ObjectLostError`。你可以通过向 `ray.init` 提供 `_enable_object_reconstruction=True` 或向 `ray start` 添加 `--enable-object-reconstruction` 来启用重新计算。这种重新计算^(5)仅在对象被需要时才会发生，例如，它是延迟解析的。

丢失对象有两种可能的方式。由于所有者负责引用计数，如果所有者丢失，无论对象是否有其他副本，该对象都会丢失。如果 Ray 中没有对象的副本留下，例如所有存储它的节点都宕机了，Ray 也会丢失该对象。^(6)

###### 提示

在重建过程中，Ray 将遵循上面讨论的 `max_retries` 限制。

Ray 的对象存储使用引用计数垃圾回收^(7)来清理你的程序不再需要的对象。对象存储跟踪直接引用以及引用其他 `ObjectRefs` 的 `ObjectRefs`。^(8)

即使有垃圾回收，对象存储也可能被对象填满。当对象存储满时，Ray 首先会执行垃圾回收，移除没有引用的对象。如果仍然存在内存压力，对象存储将尝试溢出到磁盘。溢出到磁盘是将对象从内存复制到磁盘，之所以称为溢出，是因为它发生在内存使用量溢出时。

###### 注意

早期版本的 Ray 通过设置 `object_store_memory` 限制来创建按参与者（per-actor）的对象驱逐功能。

你可能希望微调对象存储设置。根据你的用例，你可能需要更多或更少的对象存储内存。你可以通过 `_system_config` 设置来配置对象存储。两个重要的配置选项包括溢出到磁盘的最小聚合大小 `min_spilling_size`，以及分配给对象存储的总内存 `object_store_memory_mb`。你可以在调用 `ray.init` 时设置这些，如 示例 5-4 所示。

如果你有快速和慢速磁盘的混合（例如 SSD、HDD、网络），你应该考虑使用更快的存储来存放溢出的对象。与其他存储配置不同，你使用嵌套的 JSON 块来配置溢出对象的存储位置。与其他对象存储设置一样，`object_spilling_config` 存储在 `_system_config` 下。这有点违反直觉，但如果你的机器在“/tmp/fast”有快速临时存储，你可以如 [待添加链接] 所示配置 Ray 来使用它。

##### 示例 5-4. Ray 对象存储配置

```
ray.init(num_cpus=20,
         _system_config={
            "min_spilling_size": 1024 * 1024,  # 至少溢出 1MB
            "object_store_memory_mb": 500,
            "object_spilling_config": json.dumps(
                {"type": "filesystem", "params": {"directory_path": "/tmp/fast"}},
                )
             })
```

像 Ray 这样的框架使用序列化在工作者之间传递数据和函数。在 Ray 将对象传输到对象存储之前，它必须先序列化该对象。

# 序列化/Pickling

Ray 及其类似系统依赖于序列化，以便能够在不同进程之间存储和移动数据（和函数）。^(9) 并非所有对象都是可序列化的，因此无法在工作者之间移动。除了对象存储和 IPC，容错也依赖于序列化，因此适用相同的限制。序列化有很多种，从多语言的纯数据工具如 JSON 和 Arrow，到 Python 内部的 pickle。使用 pickle 进行序列化称为“pickling”。Pickling 可以处理比 JSON 更广泛的类型，但只能在 Python 进程之间使用。Pickling 并不适用于所有对象——在大多数情况下，没有好的方法来序列化（比如网络连接），而在其他情况下，这是因为没有人有时间去实现。

除了进程间通信，Ray 还有一个共享的内存对象存储。这个对象存储允许同一台计算机上的多个进程共享对象。

Ray 根据用例使用几种不同的序列化技术。除了一些例外，Ray 的 Python 库通常使用 Cloudpickle 的一个分支，这是一个改进的 pickle。对于数据集，Ray 尝试使用 Apache Arrow (Arrow)，当 Arrow 不工作时会回退到 cloudpickle。Ray 的 Java 库使用各种序列化器，包括“fast-serialization”和 msgpack。在内部，Ray 在工作者之间使用协议缓冲区。作为 Ray Python 开发者，深入理解 Cloudpickle 和 Arrow 序列化工具将使你受益最多。

## Cloudpickle

Cloudpickle 序列化 Ray 中的函数、参与者和大多数数据。大多数非分布式 Python 代码不依赖于序列化函数。然而，集群计算通常确实需要序列化函数。Cloudpickle 是一个为集群计算设计的项目，可以序列化和反序列化比 Python 内置 pickle 更多的函数。

###### 提示

如果你不确定为什么某些数据不可序列化，你可以尝试查看堆栈跟踪或使用 Ray 的 `ray.util.inspect_serializability` 函数。

在序列化类时，Cloudpickle 仍然使用与 pickle 相同的扩展机制（`getnewargs`、`getstate`、`setstate` 等）。如果你有一个包含不可序列化组件（如数据库连接）的类，你可以编写自定义序列化器。虽然这不允许你序列化像数据库连接这样的东西，但你可以序列化创建类似对象所需的信息。示例 5-5 采用了这种方法，序列化了一个包含线程池的类。

##### 示例 5-5. 自定义序列化器

```
import ray.cloudpickle as pickle
from multiprocessing import Pool
pickle

class BadClass:
    def __init__(self, threadCount, friends):
        self.friends = friends
        self.p = Pool(threadCount) # 不可序列化

i = BadClass(5, ["boo", "boris"])
# 这将失败并抛出 "NotImplementedError: pool objects cannot be passed between processes or pickled"
# pickle.dumps(i)

class LessBadClass:
    def __init__(self, threadCount, friends):
        self.friends = friends
        self.p = Pool(threadCount)
    def __getstate__(self):
        state_dict = self.__dict__.copy()
        # 我们无法移动线程，但可以移动创建相同大小池所需的信息
        state_dict["p"] = len(self.p._pool)
        return state_dict
    def __setsate__(self):
        self.__dict__.update(state)
        self.p = Pool(self.p)
k = LessBadClass(5, ["boo", "boris"])
pickle.loads(pickle.dumps(k))
```

或者，Ray 允许你为类注册序列化器。这种方法允许你更改非你自己的类的序列化，如 示例 5-6 所示。

##### 示例 5-6. 自定义序列化器，外部类

```
def custom_serializer(bad):
    return {"threads": len(bad.p._pool), "friends": bad.friends}

def custom_deserializer(params):
    return BadClass(params["threads"], params["friends"])

# 为 BadClass 注册序列化器和反序列化器：
ray.util.register_serializer(
  BadClass, serializer=custom_serializer, deserializer=custom_deserializer)
ray.get(ray.put(i))
```

否则，你需要子类化并扩展这些类，这可能会使你在使用外部库时代码难以阅读。

###### 注意

Cloudpickle 要求加载的 Python 版本和读取的 Python 版本完全相同。这个要求延续下来，意味着 Ray 的所有工作者必须具有相同的 Python 版本。

## Apache Arrow



如前所述，Ray 在可能的情况下使用 Apache Arrow 来序列化数据集。Ray DataFrame 可能包含 Apache Arrow 不支持的类型。在底层，Ray 在将数据加载到数据集中时会执行模式推断或转换。如果 Arrow 无法表示某种类型，Ray 会通过 Cloudpickle 使用列表来序列化数据集。

Apache Arrow 可与多种数据处理和机器学习工具配合使用，包括 Pandas、PySpark、Tensorflow 和 Dask。Arrow 是一种列式格式，具有强类型模式。它通常比 pickle 更节省空间，并且不仅可以在不同版本的 Python 之间使用，还可以在不同编程语言之间使用（例如 Rust/C/Java/Python/CUDA 等）。

> **注意**
>
> 并非所有使用 Apache Arrow 的工具都支持所有相同的数据类型。例如，Arrow 支持嵌套列，而 Pandas 不支持。

# 资源/垂直扩展

默认情况下，Ray 假设所有函数和 Actor 具有相同的资源需求（例如 1 个 CPU）。对于具有不同资源需求的 Actor 或函数，你可以指定你的函数或 Actor 所需的资源。调度器将尝试找到一个具有这些可用资源的节点，如果没有，接下来将介绍的自动扩缩器将尝试分配一个满足这些需求的节点。

`ray.remote` 装饰器接受 `num_cpus`、`num_gpu` 和 `memory` 作为参数，以指示 Actor 或远程函数将消耗的资源量。默认值为一个 CPU 和零个 GPU。你可以通过在 `@ray.remote` 注解中指定所需资源来覆盖此值，例如，使用注解 `@ray.remote(num_cpus=4, num_gpus=2)` 将为函数执行请求四个 CPU 和两个 GPU。

> **提示**
>
> Ray 中的大多数资源请求是“软性”的，这意味着 Ray 不会强制执行或保证限制，但会尽力尝试满足它们。

如果你知道一个任务或 Actor 需要多少内存，你可以在其 `ray.remote` 注解的资源需求中指定它，以启用内存感知调度。^(10) 例如，`@ray.remote(memory=500 * 1024 * 1024)` 将为此任务请求 500MiB 的内存。^(11)

Ray 还可以使用与内存和 CPU 资源相同的机制来跟踪和分配自定义资源。当工作进程启动时，它需要知道所有存在的资源。对于手动启动的工作进程，你可以使用 `--resources` 参数指定自定义资源。例如，在混合架构集群中，你可能希望向 x86 节点添加 `--resources={"x86": "1"}`，向 ARM 节点添加 `--resources{"arm64":"1"}`。请参阅[待补充链接]以使用你的部署机制配置资源。

> **提示**
>
> 这些资源不必局限于硬件，如果你由于许可原因在某些节点上才有某些库或数据集，你可以使用相同的技术。

到目前为止，我们主要关注水平扩展，但你也可以使用 Ray 为每个进程获取更多资源。通过使用具有更多资源的机器进行扩展称为垂直扩展。你可以为你的任务和 Actor 从 Ray 请求不同数量的内存、CPU 核心甚至 GPU。默认的 Ray 配置仅支持相同大小的机器，但如[待补充链接]所述，你可以创建多种节点类型。如果你创建不同大小的节点或容器类型，这可以用于垂直扩展。

# 自动扩缩器

Ray 的重要组件之一是自动扩缩器，它负责管理工作进程。更具体地说，自动扩缩器负责以下三个功能：^(12)

*   启动新的工作进程（基于需求），包括：

    *   上传用户定义的文件或目录

    *   在启动的工作进程上运行初始化/设置/启动命令

*   终止工作节点，如果：

    *   节点空闲

    *   节点启动/初始化失败

    *   节点配置发生更改

*   重启工作进程，如果：

    *   运行工作进程的 Raylet 崩溃

    *   工作进程的设置/启动/文件挂载发生更改

自动扩缩器会响应以下事件创建新节点：^(13)

*   使用最小节点配置创建集群。在这种情况下，自动扩缩器会创建所需数量的节点。

*   资源需求。对于具有资源需求的远程函数，自动扩缩器会检查集群是否能满足额外的资源需求，如果不能，则创建新的工作节点。

*   放置组。与资源需求类似，对于新的放置组，自动扩缩器会检查集群是否有足够的资源，如果没有，则创建新的工作节点。

*   SDK [`request_resources`](https://docs.ray.io/en/latest/cluster/sdk.html) 函数调用类似于集群创建请求，但这些资源在集群的生命周期内永远不会被释放。

Ray 的自动扩缩器适用于不同的节点/计算机类型，这些类型可以映射到不同的物理实例类型（例如不同的 AWS 节点类型）或加速器（例如 GPU）。

# 放置组 - 组织你的任务和 Actor

Ray 应用程序使用放置组来组织任务以及预分配资源。组织任务有时对于重用资源和提高数据局部性很重要。

> **提示**
>
> Ray 使用基于节点的数据存储，因此在同一节点上运行多个具有大量数据交换的函数会导致数据局部性，从而通常可以提高整体执行性能。

数据局部性可以减少需要传输的数据量，其基于这样一个理念：序列化函数通常比序列化你的数据更快。^(14) 另一方面，它也可以通过确保工作分布在多台计算机上来最小化硬件故障的影响。预分配资源可以通过允许自动扩缩器在需要之前请求多台机器来加速你的工作。

当你启动一个远程函数/Actor 时，Ray 可能需要启动一个额外的节点来满足资源需求，这会延迟函数/Actor 的创建。如果你尝试连续创建几个大型函数/Actor，Ray 会按顺序创建工作进程，这会进一步减慢你的作业速度。你可以使用 Ray 的放置组强制并行分配，这通常可以减少资源等待时间。

> **提示**
>
> Ray 原子地创建放置组，因此如果你的任务在运行之前需要最少数量的资源，你也可以使用放置组来实现此效果。但请注意，放置组可能会经历部分重启。

你可以将放置组用于几个不同的目的：

*   预分配资源

*   [成组调度](https://en.wikipedia.org/wiki/Gang_scheduling) - 确保所有任务/Actor 将被调度并同时启动。

*   在集群内组织你的任务和 Actor：

    *   最大化数据局部性 - 确保将你的所有任务和 Actor 放置在靠近数据的地方，以避免对象传输开销。

    *   负载均衡 - 通过尽可能将你的 Actor 或任务放置到不同的物理机器上来提高应用程序的可用性。

放置组由每个工作进程的所需资源以及放置策略组成。

由于一个放置组可以跨越多个工作进程，你必须为每个工作进程指定所需的资源（或资源捆绑包）。每个工作进程的一组资源称为资源捆绑包，并且必须能够放入单个机器中，否则自动扩缩器将无法创建节点类型，放置组将永远不会被调度。

放置组是资源捆绑包的集合，其中资源捆绑包是资源（CPU、GPU 等）的集合。你使用相同的参数定义资源捆绑包。每个资源捆绑包必须能放入单个机器中。



你通过设置放置策略来控制 Ray 如何调度你的资源组。你的放置策略可以尝试减少节点数量（提高局部性），或者将工作更分散地分布（提高可靠性和负载均衡）。你有几种核心策略的变体可供选择：

*   `STRICT_PACK` - 所有 bundle 必须放置在集群中的单个节点上。

*   `PACK` - 所有提供的 bundle 尽力打包到单个节点上。如果严格打包不可行，bundle 可以放置到其他节点上。这是默认的放置组策略。

*   `STRICT_SPREAD` - 每个 bundle 必须调度到单独的节点上。

*   `SPREAD` - 每个 bundle 将尽力分散到单独的节点上。如果严格分散不可行，一些 bundle 可以共置在节点上。

> **提示**
> 多个远程函数或 actor 可以在同一个资源 bundle 中。任何使用相同 bundle 的函数/actor 将始终位于同一节点上。

放置组的生命周期包含以下阶段：

*   *创建：* 放置组创建请求被发送到全局控制结构（GCS），GCS 计算如何分配 bundle 并向所有节点发送资源预留请求。Ray 保证放置组是*原子性*放置的。

*   *分配：* 放置组处于待创建状态。如果现有的 Ray 节点可以满足给定策略的资源要求，则放置组被分配并返回成功。否则，结果取决于 Ray 是否能够添加节点。如果自动扩缩器不存在或达到节点限制，则放置组分配失败并返回错误，否则自动扩缩器会扩展集群以确保待处理的组可以被分配。

*   *节点故障：* 当包含放置组某些 bundle 的工作节点^(15)死亡时，所有 bundle 将由 GCS 重新调度到不同的节点上。这意味着放置组创建的*原子性*仅适用于初始放置创建。一旦放置组创建完成，它可能因节点故障而变得不完整。

*   *清理：* 当创建放置组的作业完成时，Ray 会自动移除放置组。如果你想让放置组独立于创建它的作业而保持存活，你应该在创建放置组时指定 `lifetime="detached"`。你也可以随时通过调用 `remove_placement_group` 显式释放一个放置组。

要创建一个放置组，你需要一些额外的导入，如 示例 5-7 所示。如果你在本地模式下使用 Ray，由于只有一个节点，放置组的效果不太明显。你仍然可以将仅 CPU 的 bundle 组合成一个放置组。创建放置组后，你可以使用 `options` 在特定的 bundle 中运行函数或 actor，如 示例 5-8 所示。

##### 示例 5-7\. 放置组导入

```python
from ray.util.placement_group import (
    placement_group,
    placement_group_table,
    remove_placement_group
)
```

##### 示例 5-8\. 仅 CPU 放置组

```python
# 创建一个放置组。
cpu_bundle = {"CPU": 3}
mini_cpu_bundle = {"CPU": 1}
pg = placement_group([cpu_bundle, mini_cpu_bundle])
ray.get(pg.ready())
print(placement_group_table(pg))
print(ray.available_resources())
# 在 cpu_bundle 中运行 remote_fun
handle = remote_fun.options(placement_group=pg, placement_group_bundle_index=0).remote(1)
```

如果你在集群上运行 Ray，你可以创建更复杂的资源组。如果你的集群中有一些 GPU 节点，你可以创建更复杂的放置组。当我们在测试集群上运行 示例 5-9 时，自动扩缩器会分配一个带有 GPU 的节点。完成放置组使用后，你可以用 `remove_placement_group(pg)` 删除它。

##### 示例 5-9\. 混合 CPU 和 GPU 放置组

```python
# 创建一个放置组。
cpu_bundle = {"CPU": 1}
gpu_bundle = {"GPU": 1}
pg = placement_group([cpu_bundle, gpu_bundle])
ray.get(pg.ready())
print(placement_group_table(pg))
print(ray.available_resources())
```

你可以为放置组分配名称。这可以通过在创建放置组时指定参数 `name="desired_name"` 来实现。这允许你通过名称从 Ray 集群中的任何作业检索和使用放置组，而无需传递放置组句柄。

# 命名空间

命名空间是作业和 actor 的逻辑分组，提供有限的隔离。默认情况下，每个 Ray 程序都在其自己的匿名命名空间中运行。匿名命名空间无法从另一个 Ray 程序访问。要在你的 Ray 应用程序之间共享 actor，你需要将两个程序放在同一个命名空间中。在使用 `ray.init` 构造你的 Ray 上下文时，只需添加 `namespace` 命名参数，例如 `ray.init(namespace="timbit")`。

> **注意**
> 命名空间并非旨在提供安全隔离。

你可以通过调用 `ray.get_runtime_context().namespace` 获取当前命名空间。

# 使用运行时环境管理依赖项

Python 的一大吸引力在于其可用的惊人工具生态系统。Ray 支持使用 conda 和 virtualenv 管理依赖项。Ray 根据需要在更大的容器内动态创建这些虚拟环境，并使用匹配的环境启动 worker。

向运行时上下文添加“几个”包的最快方法是指定你需要的 [Python 包索引 (PyPI)](https://pypi.org/) 包列表。查看第 2 章中使用 beautiful soup 库的网页抓取示例，你可以通过创建包含该包的执行上下文来确保此包在分布式环境中可用，如 示例 5-10 所示。

##### 示例 5-10\. pip 包列表

```python
runtime_env = {"pip": ["bs4"]}
```

这对于几个依赖项效果很好，但如果你有一个像 Holden 的 [print the world](https://github.com/holdenk/print-the-world) 项目那样的 `requirements.txt`，你也可以直接将其指向你本地的 `requirements.txt`，如 示例 5-11 所示。

##### 示例 5-11\. pip 包需求文件

```python
runtime_env = {"pip": "requirements.tt"}
```

> **提示**
> 如果你有更复杂的使用 Conda 的设置，你可以通过传递 Conda 环境文件或包列表的路径（使用 `conda=` 而不是 `pip=`）来创建运行时上下文。

创建运行时上下文后，你可以在创建 Ray 客户端时全局指定它（如 [待添加链接]），或者在 `ray.remote` 装饰器内部指定 [待添加链接]。

> **警告**
> 并非所有依赖项都适合动态创建的执行上下文。任何涉及大型原生代码编译且没有预构建 wheel 的操作都需要太长时间，例如在 ARM 上的 Tensorflow。

将某些包添加到运行时执行上下文可能会导致启动和扩展变慢。例如，想想在没有 wheel 的情况下安装 Tensorflow 需要多长时间。如果 Ray 每次启动另一个 worker 都必须这样做，那将慢得多。你可以通过在集群或容器中创建 conda 环境来解决这个问题。我们将在 [待添加链接] 中讨论如何操作。

# 使用 Ray Job API 部署 Ray 应用程序

除了使用 `ray.init` 将你的作业连接到现有集群外，Ray 还提供了一个作业 API。作业 API 提供了一种轻量级的机制来提交作业，无需担心库不匹配，并避免了远程集群和头节点之间网络不稳定的问题。你将使用作业 API 的三个主要方法是：

*   向集群提交新作业，返回一个作业 ID。

*   根据执行 ID 获取作业状态，该状态返回已提交作业的状态。



# 第 5 章 作业 API

*   查看作业执行日志以获取执行 ID

一个作业请求包含：

1.  一个包含定义应用程序的文件和配置集合的目录，
2.  一个执行入口点
3.  一个运行时环境，包含所需的文件、Python 库和环境变量等。

下面的代码展示了如何使用作业 API 在 Ray 集群上运行代码。以下是想要提交到集群的 Ray 代码示例：

```python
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

print(f'Environment variable MY_VARIABLE has a value of {os.getenv("MY_VARIABLE")}')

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

除了 Ray 代码本身，上面的示例还展示了几个额外的内容：

*   获取可在作业提交期间使用的变量的方法
*   访问可在作业提交期间设置的环境变量
*   获取在作业提交期间安装的库的版本

有了这些，你现在可以按照以下方式将作业提交到 Ray 集群：

```python
client = JobSubmissionClient("<your Ray URL>")

job_id = client.submit_job(
   # 入口点 shell 命令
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

在本章中，你对 Ray 的工作原理有了更深入的理解。你对序列化的了解将帮助你理解哪些工作需要分发，哪些需要保持在同一进程中。你现在知道了不同的选项以及如何选择正确的扩展技术。你有几种不同的技术来管理 Ray 集群上的 Python 依赖项，甚至是相互冲突的依赖项。你已经为学习本书下一部分涵盖的更高级构建块做好了准备。

^(1) 一些分布式系统可以承受主节点故障，这涉及使用 Zookeeper 等系统以及 Paxos 或 Raft 等算法，这些算法使用多台计算机通过投票系统来监控和重启作业。如果你需要处理主节点故障，你可以编写自己的恢复逻辑，但这非常复杂，因此像 Spark 这样集成了作业重启的系统可能是更好的选择。即使是 Spark

^(2) 发布订阅系统允许进程按类别订阅更新

^(3) 类似于 detached actors 和 detached placement groups。

^(4) 这可能会阻止你的集群缩减规模，因为 Ray 不会释放资源。

^(5) 此重新计算使用全局控制存储中的信息完成。

^(6) 这种情况是不同的，因为对象可能仅存储在与所有者不同的节点上。

^(7) 与 Python 相同的算法。

^(8) 与 Python 相同的循环问题。

^(9) 这些进程可以在同一节点上，也可以在不同的节点上

^(10) 指定内存要求不会对内存使用施加任何限制。这些要求仅用于调度期间的准入控制（类似于 Ray 中的 CPU 调度方式）。任务本身不应使用超过其请求的内存。

^(11) 请注意，Ray 本身不会对内存使用施加任何限制。任务本身不应使用超过其请求的内存。

^(12) 有关自动扩展器的更详细信息，请参阅这个优秀的[视频](https://www.youtube.com/watch?v=BJ06eJasdu4)

^(13) 有关不同平台的 worker 节点创建的更多信息，请参阅此[文档](https://docs.ray.io/en/master/cluster/cloud.html#cluster-cloud)。

^(14) Ray 之前的系统，如 Spark 和 Hadoop，利用了数据局部性。

^(15) Ray 的集群主节点是单点故障，因此如果它发生故障，整个集群将失败，如[待补充链接]中所述。

^(16) 完整代码在 [github](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray_examples/misc/script_with_parameters.py) 上

# 第 6 章 实现流式应用程序

到目前为止，在本书中，我们一直使用 Ray 来实现无服务器批处理应用程序。在这种情况下，数据被收集或由用户提供，然后用于计算。另一个重要的用例组是需要“实时”处理数据的情况。^(1) 这种类型的数据处理称为流处理。

在本书中，我们指的是在数据创建时对一系列数据采取行动。

一些常见的流处理[用例](https://www.upsolver.com/blog/6-most-common-streaming-data-use-cases)包括：

*   日志分析是深入了解硬件和软件状态的一种方式。它通常实现为对正在产生的日志流进行分布式处理。
*   欺诈检测是监控金融交易并实时观察异常以识别欺诈并阻止欺诈交易。
*   网络安全是监控与系统的交互以检测异常，允许实时识别安全问题以隔离威胁。
*   流式物流实时监控汽车、卡车、车队和货物，以优化路线。
*   IoT 数据处理：一个例子是收集有关发动机的数据，以获取洞察力，从而在成为主要问题之前检测出故障情况。
*   推荐引擎用于根据在线行为了解用户兴趣，以投放广告、推荐产品和服务等。

当涉及到在 Ray 中实现流式应用程序时，你目前有两个主要选择：

*   Ray 的生态系统提供了许多底层组件，如前几章所述，可用于流式应用程序的自定义实现。
*   有一些外部库和工具可以与 Ray 一起使用来实现流处理。



Ray 并非作为一个流式系统而构建，而是一个生态系统，使公司能够在这些更底层的原语之上构建流式系统。你可以找到许多来自大小公司的用户在 Ray 之上构建流式应用的案例。

话虽如此，在 Ray 上构建一个小型流式应用将为你提供一个完美的范例，展示如何思考 Ray 应用、如何有效使用 Ray，并让你理解流式应用的基础知识以及如何利用 Ray 的能力来实现它。即使你决定使用外部库，这些材料也将帮助你更好地决策是否以及如何使用这些库。

实现流式应用最流行的方法之一是使用 [Apache Kafka](https://kafka.apache.org/) 来连接数据生产者和实现数据处理的消费者。

在深入探讨 Ray 的流式实现之前，让我们先快速介绍一下 Kafka。

# Apache Kafka

这里我们只描述与讨论相关的 Kafka 特性，深入信息请参阅 [Kafka 文档](https://kafka.apache.org/documentation/#gettingStarted)。

## Kafka 基本概念

尽管许多人认为 Kafka 是一种消息系统，类似于例如 [RabbitMq](http://rabbitmq/)，但它是非常不同的东西。Kafka 是一个[分布式日志](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying)^(2)，它按顺序存储记录（参见图 6-1）。Kafka 记录是键/值对。^(3) 键和值在 Kafka 中都表示为字节数组，对 Kafka 本身是不透明的。生产者总是写入日志的末尾；而消费者可以选择他们想要读取的位置（偏移量）。

![fig 0601](img/fig_0601.png)

###### 图 6-1\. 分布式日志

像 Kafka 这样的日志导向系统与像 RabbitMQ 这样的消息系统之间的主要区别在于：

*   日志导向系统无论记录是否被读取都会持久化记录。队列只包含等待消费者的消息。你可以从基于日志的系统中重放记录，而传统的消息系统不支持这一点。^(4)

*   虽然传统的消息代理管理消费者及其偏移量，但在日志系统中，消费者负责管理自己的偏移量。这使得基于日志的系统能够支持更多的消费者。

与消息系统类似，Kafka 将数据组织成主题。与消息系统不同，Kafka 中的主题是纯粹的逻辑构造，由多个分区组成（图 6-2）。

![fig 0602](img/fig_0602.png)

###### 图 6-2\. 主题剖析

分区中的数据是顺序的，并且可以跨多个代理（见下文）复制。分区是一个至关重要的可扩展性机制，允许单个消费者并行读取专用分区，并允许 Kafka 单独存储分区。

在写入主题时，Kafka 在写入操作期间支持两种主要的分区机制：如果未定义键，则使用轮询分区，将主题的消息均匀分配到各个分区；如果定义了键，则写入哪个分区由键决定。默认情况下，Kafka 使用键哈希进行分区。你也可以使用 Kafka 实现自定义分区机制。消息排序仅发生在分区内，因此任何需要按顺序处理的消息必须位于同一分区。

你以集群形式部署 Kafka，该集群由多个（1 到 n）代理（服务器）组成，以维持负载均衡。^(5) 根据配置的复制因子，每个分区可以存在于一个或多个代理上，这可以提高 Kafka 的吞吐量。

Kafka 客户端可以连接到任何代理，代理会将请求透明地路由到正确的代理之一。

要理解应用程序如何随 Kafka 扩展，你需要了解 Kafka 的消费者组（图 6-3）是如何工作的。

![fig 0603](img/fig_0603.png)

###### 图 6-3\. Kafka 消费者组

你可以将读取相同主题集的消费者分配给一个消费者组。然后 Kafka 为组中的每个消费者分配一部分分区。例如，如果你有一个包含 10 个分区的主题，并且组中只有一个消费者，那么该消费者将读取该主题的所有分区。对于同一个主题，如果你改为在组中有 5 个消费者，那么每个消费者将从该主题读取两个分区。如果你有 11 个消费者，其中 10 个将各自读取一个分区，而第 11 个将不会读取任何数据。

如你所见，扩展 Kafka 读取能力的两个主要因素是分区数量和消费者组中的消费者数量。向消费者组添加更多消费者比添加新分区更容易，因此过度配置分区数量是一种最佳实践。

## Kafka API

如 [Kafka 文档](https://kafka.apache.org/20/documentation.html#api)中所定义，Kafka 有五个核心 API 组：

*   Producer API 允许应用程序向 Kafka 集群中的主题发送数据流。

*   Consumer API 允许应用程序从 Kafka 集群中的主题读取数据流。

*   AdminClient API 允许管理和检查主题、代理和其他 Kafka 对象。

*   Streams API 允许将数据流从输入主题转换到输出主题。

*   Connect API 允许实现连接器，这些连接器持续从某些源系统或应用程序拉取数据到 Kafka，或从 Kafka 推送到某些接收系统或应用程序。这些 API 在多种[语言](https://docs.confluent.io/platform/current/clients/index.html)中实现，包括 Java、C/C++、Go、.Net 和 Python。我们将使用 Kafka 的 [Python API](https://github.com/confluentinc/confluent-kafka-python) 与 Ray 集成，实现前三个 API 组，这足以满足我们的目的。^(6)

###### 提示

Kafka 消息是字节数组，因此我们需要使用例如 [Apache Avro](https://avro.apache.org/)、[Google Protocol buffers](https://developers.google.com/protocol-buffers)、[JSON](https://www.json.org/json-en.html) 或 [Python pickling](https://realpython.com/python-pickle-module/) 来序列化我们的消息（在 Kafka 中称为编组）。Python Kafka Github 提供了一些使用不同编码与 Kafka 集成的[示例](https://github.com/confluentinc/confluent-kafka-python/tree/master/examples)。为了使代码示例更简单，我们将全程使用 JSON，但请确保为你的实现选择合适的编组方式。在决定格式时，你需要考虑其性能（记住我们对每条消息进行编组/解组）、大小（较小的消息写入/读取更快）、消息可扩展性（当消息被更改（如添加或删除字段）时的实现行为）以及语言互操作性。[这里](https://simon-aubury.medium.com/kafka-with-avro-vs-kafka-with-protobuf-vs-kafka-with-json-schema-667494cbb2af)对不同的编组方法进行了很好的概述。

与其他消息系统不同，Kafka 不保证消息不重复。相反，每个 Kafka 消费者负责确保消息只被处理一次。

###### 注意



如果您有兴趣了解更多，Confluent Kafka Python 客户端[文档](https://docs.confluent.io/clients-confluent-kafka-python/current/overview.html)提供了关于不同提交选项及其对交付保证影响的更多信息。默认情况下，Python 客户端使用自动提交，这也是我们示例中所采用的方式。在实际实现中，请考虑您需要提供的交付保证（“精确一次”、“至少一次”等），并使用适当的提交方法。

# 在 Ray 中使用 Kafka

既然您已经了解了 Kafka 及其基本 API，让我们来看看将 Kafka 与 Ray 集成的选项。我们将把 Kafka 消费者和生产者都实现为 Ray actor。^(7) 使用 Ray actor 与 Kafka 结合有几个好处，包括：

*   Kafka 消费者运行在一个无限循环中，等待新记录到达，并且需要跟踪已消费的消息。作为一个有状态的服务，Ray Actor 为实现 Kafka 消费者提供了理想的范式。

*   通过将您的 Kafka 生产者放入一个 actor 中，您可以异步地将记录写入任何 Kafka 主题，而无需创建单独的生产者。

一个简单的 Kafka Producer Actor 实现如示例 6-1 所示。

## 示例 6-1. Kafka 生产者 actor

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
               print(f'Message delivered to topic {msg.topic()} partition {msg.partition()} offset {msg.offset()}')

       binary_key = None
       if key is not None:
           binary_key = key.encode('UTF8')
       self.producer.produce(topic=topic, value=json.dumps(data).encode('UTF8'), key=binary_key, callback=delivery_callback)
       self.producer.poll(0)

   def destroy(self):
       self.producer.flush(30)
```

此清单中的 actor 实现包含以下方法：

*   构造函数，它根据 Kafka 集群的位置初始化 Kafka 生产者。

*   您将调用以发送数据的方法是 `produce`，它接受要写入 Kafka 的数据（作为 Python 字典）、一个可选的键（作为字符串）以及要写入的 Kafka 主题。这里我们选择使用字典作为数据，因为它是一种相当通用的数据表示方式，并且可以轻松地序列化/反序列化为 JSON。为了调试，我们添加了一个内部 `delivery_callback` 方法，用于在消息写入成功或发生错误时打印信息。

*   一个 `destroy` 方法，Ray 在退出应用程序之前会调用它。我们的 `destroy` 方法会等待最多 30 秒，以确保所有未完成的消息被投递，并且投递报告回调被触发。

一个简单的 Kafka consumer actor 实现如示例 6-2 所示。

## 示例 6-2. Kafka 消费者 actor

```python
@ray.remote
class KafkaConsumer:
   def __init__(self, callback, group: str = 'ray', broker: str = 'localhost:9092', topic: str = 'test', restart: str = 'latest'):
       from confluent_kafka import Consumer
       from uuid import uuid4
       # Configuration
       consumer_conf = {'bootstrap.servers': broker,   # bootstrap server
                'group.id': group,                      # group ID
                'session.timeout.ms': 6000,      # session tmout
                'auto.offset.reset': restart}         # restart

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

此清单中的消费者 actor 具有以下方法：

*   一个初始化 Kafka 消费者的构造函数。与生产者相比，这里我们有更多的参数。除了 broker 位置，您还需要指定：

    *   主题名称

    *   消费者组名称（用于并行运行）

    *   `restart`，它配置客户端在启动时没有偏移量或当前偏移量在服务器上不再存在时的行为^(8)

    *   `callback`，这是一个指向用于处理消息的客户函数的指针。

*   一个 `start` 方法，它运行一个无限循环来轮询记录。在我们的示例中，新记录只是被打印出来。为了调试，我们还打印显示消费者的分配情况——它正在消费哪些分区。

*   一个 `stop` 方法，它更新类属性以停止无限循环。

*   一个 `destroy` 方法，Ray 在退出应用程序之前会调用它来终止消费者。

除了这两个 actor，我们还需要设置 Kafka 主题。虽然 Kafka 会在使用时自动创建新主题，但分区数量和[复制因子](https://kafka.apache.org/documentation/#replication)的默认参数可能不符合您的需求。我们在示例 6-3 中使用我们首选的设置创建主题。

## 示例 6-3. 主题设置函数

```python
def setup_topics(broker: str = 'localhost:9092', topics: [] = ['test'],
                partitions: int = 10, replication: int = 1):
   # Recreate topic
   # Wait for operation completion method
   def wait_for_operation_completion(futures: dict, success: str, failure: str):
       for topic, f in futures.items():
           try:
               f.result()  # The result itself is None
               print(f"Topic {topic} {success}")
           except Exception as e:
               print(f"{failure} {topic} error {e}")

   admin = AdminClient({'bootstrap.servers': broker})

   # Delete topics
   fs = admin.delete_topics(topics)

   # Wait for each operation to finish.
   wait_for_operation_completion(fs, " is deleted", "Failed to delete topic ")

   # Wait to make sure topic is deleted
   sleep(3)
   # Call create_topics to asynchronously create topics.
   new_topics = [NewTopic(topic, num_partitions=partitions,
                          replication_factor=replication) for topic in topics]
   fs = admin.create_topics(new_topics)

   # Wait for each operation to finish.
   wait_for_operation_completion(fs, " is created", "Failed to create topic ")
```

因为主题可能已经存在，所以代码首先删除它们。一旦删除完成，代码会等待一小段时间以确保删除已在集群上生效，然后使用目标分区数量和复制因子重新创建主题。

有了这三个组件，您现在可以创建一个 Ray 应用程序来发布和读取 Kafka。您可以在本地或集群上运行此应用程序。Ray 应用程序本身如示例 6-4 所示。

## 示例 6-4. 整合所有内容



# 用于打印主题的简单回调函数

```python
def print_message(consumer_id: str, msg):
   print(f"Consumer {consumer_id} new message: topic={msg.topic()}  partition= {msg.partition()}  "
     f"offset={msg.offset()} key={msg.key().decode('UTF8')}")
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
# 无限循环向 Kafka 发布消息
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

上述代码执行以下操作：

1.  定义了一个简单的 Kafka 消费者回调函数，仅用于打印消息。

2.  初始化 Ray。

3.  创建所需的主题。

4.  启动生产者和消费者（代码允许我们指定要使用的消费者数量）。

5.  在所有创建的消费者上调用 `start` 方法。

6.  一旦所有消费者创建完毕，生产者便开始每秒发送 Kafka 请求。

此外，该代码还实现了优雅终止，确保在作业中断时清理所有资源。

此示例的完整代码在[此处](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray_examples/streaming/ray_with_kafka/ray_kafka.py)。

代码运行后，会产生如下所示的输出（示例 6-5）。

##### 示例 6-5. 单个消费者的执行结果

```
Topic  test  is deleted
Topic  test  is created
2021-08-23 17:00:57,951	INFO services.py:1264 -- View the Ray dashboard at http://127.0.0.1:8265
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d
(pid=19981) Assignment: TopicPartition{topic=test,partition=0,offset=-1001,error=None}, TopicPartition{topic=test,partition=1,offset=-1001,error=None}, TopicPartition{topic=test,partition=2,offset=-1001,error=None}, TopicPartition{topic=test,partition=3,offset=-1001,error=None}, TopicPartition{topic=test,partition=4,offset=-1001,error=None},
…………………………………………………………………………………………..
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d new message: topic= test  partition= 8  offset= 0  key= 57
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 779}
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d new message: topic= test  partition= 2  offset= 0  key= 63
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 120}
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d new message: topic= test  partition= 8  offset= 1  key= 83
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 483}
(pid=19977) Message delivered to topic  test  partition  8  offset 0
(pid=19977) Message delivered to topic  test  partition  2  offset 0
(pid=19977) Message delivered to topic  test  partition  8  offset 1
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d new message: topic= test  partition= 8  offset= 2  key= 100
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 388}
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d new message: topic= test  partition= 5  offset= 0  key= 12
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 214}
(pid=19977) Message delivered to topic  test  partition  8  offset 2
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d new message: topic= test  partition= 1  offset= 0  key= 3
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 499}
(pid=19977) Message delivered to topic  test  partition  5  offset 0
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d new message: topic= test  partition= 6  offset= 0  key= 49
(pid=19981) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 914}
(pid=19977) Message delivered to topic  test  partition  1  offset 0
(pid=19977) Message delivered to topic  test  partition  6  offset 0
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d new message: topic= test  partition= 8  offset= 3  key= 77
…………………………...
```

从结果中可以看出，执行过程如下：

1.  删除并重新创建了主题 `test`。

2.  创建了一个监听主题所有分区的消费者（此处我们运行的是单个消费者）。

3.  从不同分区传递并随后处理的消息，始终由同一个消费者读取。

## 扩展我们的实现

现在一切正常，让我们看看如何扩展我们的实现。正如本章前面所讨论的，扩展从 Kafka 读取的应用程序的基本方法是增加 Kafka 消费者的数量（假设该主题有足够的分区）。幸运的是，代码（[示例 6-4）已经支持这一点，因此我们可以通过设置 `n_consumer=5` 来轻松增加消费者数量。完成此更新后，重新运行代码将产生如下所示的输出（示例 6-6）。

##### 示例 6-6. 五个消费者的执行结果



```
主题 test 已删除
主题 test 已创建
2021-08-23 17:15:12,353 INFO services.py:1264 -- 在 http://127.0.0.1:8265 查看 Ray 仪表板
(pid=20100) 消息已投递到主题 test 分区 8 偏移量 0
(pid=20100) 消息已投递到主题 test 分区 2 偏移量 0
(pid=20103) 消费者 9e2773d4-f006-4d4d-aac3-fe75ed27f44b
(pid=20103) 分配: [TopicPartition{topic=test,partition=0,offset=-1001,error=None}, TopicPartition{topic=test,partition=1,offset=-1001,error=None}]
(pid=20107) 消费者 bdedddd9-db16-4c24-a7ef-338e91b4e100
(pid=20107) 分配: [TopicPartition{topic=test,partition=4,offset=-1001,error=None}, TopicPartition{topic=test,partition=5,offset=-1001,error=None}]
(pid=20101) 消费者 d76b7fad-0b98-4e03-92e3-510aac2fcb11
(pid=20101) 分配: [TopicPartition{topic=test,partition=6,offset=-1001,error=None}, TopicPartition{topic=test,partition=7,offset=-1001,error=None}]
(pid=20106) 消费者 e3d181af-d095-4b7f-b3d6-830299c207a8
……………………………………………………………………………………..
(pid=20100) 消息已投递到主题 test 分区 8 偏移量 1
(pid=20104) 消费者 5ef01543-a1be-46c3-a5ab-735c42851d58 新消息: topic= test partition= 8 offset= 2 key= 100
(pid=20104) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 388}
(pid=20100) 消息已投递到主题 test 分区 8 偏移量 2
(pid=20107) 消费者 bdedddd9-db16-4c24-a7ef-338e91b4e100 新消息: topic= test partition= 5 offset= 0 key= 12
(pid=20107) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 214}
(pid=20100) 消息已投递到主题 test 分区 5 偏移量 0
(pid=20103) 消费者 9e2773d4-f006-4d4d-aac3-fe75ed27f44b 新消息: topic= test partition= 1 offset= 0 key= 3
(pid=20103) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 499}
(pid=20100) 消息已投递到主题 test 分区 1 偏移量 0
(pid=20101) 消费者 d76b7fad-0b98-4e03-92e3-510aac2fcb11 新消息: topic= test partition= 6 offset= 0 key= 49
(pid=20101) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 914}
(pid=20100) 消息已投递到主题 test 分区 6 偏移量 0
(pid=20104) 消费者 5ef01543-a1be-46c3-a5ab-735c42851d58 新消息: topic= test partition= 8 offset= 3 key= 77
(pid=20104) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 443}
(pid=20100) 消息已投递到主题 test 分区 8 偏移量 3
(pid=20103) 消费者 9e2773d4-f006-4d4d-aac3-fe75ed27f44b 新消息: topic= test partition= 1 offset= 1 key= 98
(pid=20103) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 780}
……………………………………………………….
```

这里，与示例 6-5 不同，五个 Kafka 消费者各自开始监听 2 个分区（请记住我们的主题使用了十个分区）。你还可以看到，随着消息在不同分区上投递，它们正由不同的消费者实例处理。因此，我们可以手动扩展我们的 Kafka 应用程序，但自动扩展呢？

与原生 Kubernetes 自动扩展器（例如，[Keda](https://keda.sh/)，它基于[队列深度](https://faun.pub/event-driven-autoscaling-for-kubernetes-with-kafka-keda-d68490200812)来扩展消费者）不同，Ray 使用了一种不同的[方法](https://www.anyscale.com/blog/serverless-kafka-stream-processing-with-ray)。Ray 不是启动和关闭 Kafka 消费者，而是使用固定数量的消费者并将它们分布在各个节点上（如果需要则添加节点）。这为每个消费者提供了更好的性能，但在分区不足时仍然会遇到问题。现在你知道了如何将 Ray 与 Kafka 集成，让我们讨论如何使用这种技术来构建流处理应用程序。

# 使用 Ray 构建流处理应用程序

流处理有两个重要的类别：

*   *无状态流处理*，其中每个事件的处理完全独立于任何先前的事件或可变的共享状态。给定一个事件，流处理器每次都会以完全相同的方式处理它，无论之前到达了什么数据或执行的状态如何。

*   *有状态流处理*，这意味着事件之间共享一个“状态”，并且该状态可以影响当前事件的处理方式。在这种情况下，状态可以是先前事件的结果，也可以是由外部系统产生，用于控制流处理。

无状态流处理实现通常简单直接。它们需要扩展 Kafka 消费者的 *start* 方法（示例 6-2）来实现对传入消息的任何所需转换。这些转换的结果可以发送到不同的 Kafka 主题，也可以发送到代码的任何其他部分。一个无状态流处理应用的示例可以在这里找到[这里](https://www.anyscale.com/blog/serverless-kafka-stream-processing-with-ray)。

实现有状态流处理通常更为复杂。让我们看看基于[动态控制流](https://www.lightbend.com/blog/serve-machine-learning-models-dynamically-controlled-streams)实现有状态流处理的不同选项。

## 实现有状态流处理

我们的示例实现使用了加热器控制器示例^(9)，它包含以下内容：

*   来自传感器的温度测量值持续不断。

*   恒温器设置定义为期望温度 Td 和 ∆t。

*   恒温器设置可以在任何时间点到达。

*   当温度降至 Td - ∆t 以下时，实现会向加热器发送启动信号。

*   当温度升至 Td + ∆t 以上时，会向加热器发送停止信号。

*   这里使用了一个非常简单的“加热器模型”，当加热器开启时，温度每 N（可配置）分钟升高 1 度；当加热器关闭时，温度每 M（可配置）分钟降低 1 度。

以下是我们对原始示例所做的简化：

*   我们没有使用 Protobuf 编组，而是使用 JSON 编组（与前面的示例相同），这允许我们通用地编组/解组 Python 字典消息。

*   为了简化我们的实现，我们没有像原始示例那样使用两个队列，而是使用一个包含控制消息和传感器消息的单一队列，在接收时区分这两种消息。虽然这在我们的玩具示例中有效，但在处理大量消息的真实实现中可能不是一个好的解决方案，因为它可能会减慢传感器消息的处理速度。

在这些简化的基础上，我们将在此演示两种使用 Ray 实现有状态流处理的方法——一种基于键的方法和一种与键无关的方法。

### 基于键的方法

许多有状态流处理应用依赖于 Kafka 消息键。请记住，Kafka 分区使用键哈希来确定消息写入哪个分区。这意味着 Kafka 保证所有具有相同键的消息总是由同一个消费者接收。在这种情况下，可以在接收它们的 Kafka 消费者上本地实现有状态流处理。因为消费者是作为 Ray Actor 实现的，Ray 会跟踪 Actor 内部的数据。^(10)

对于这个实现，我们创建了一个小型加热器模拟器程序，你可以在[配套的 Github 项目](https://github.com/scalingpythonml/scalingpythonml/tree/master/ray_examples/streaming/stateful_streaming)^(11)中找到它，它基于加热器 ID 发布和获取数据。^(12)有了这个，你可以如下实现温度控制器（示例 6-7）。

##### 示例 6-7\. 温度控制器的实现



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
        print(f'Controller {self.id} new temperature setting {desired} up delta {updelta} '
              f'down delta {downdelta}')
        self.current_setting = desired
        self.up_delta = updelta
        self.down_delta = down_delta

    # 处理新的测量数据
    def process_sensor_data(self, sensor: dict) ->bool:
        if self.current_setting is not None:           # 已设置目标温度，否则忽略
            # 计算期望动作
            measurement = sensor['measurement']
            action = Action.NONE
            if measurement > (self.current_setting + self.up_delta):
                action = Action.ON
            if measurement < (self.current_setting - self.down_delta):
                action = Action.OFF
            if action != Action.NONE and self.previous_command != action:  # 新动作
                self.previous_command = action
                # 将新动作发布到 Kafka
                return True
            else:
                return False
        else:
            return False
```

该实现是一个 Python 类，包含以下方法：

*   一个构造函数，接收 Kafka 生产者 actor（示例 6-1），该类使用它将控制数据写入 Kafka，以及一个 ID——此温度控制器的 ID（与加热器设备 ID 相同）。

*   `process_new_message` 方法接收消息，并根据其内容调用 `set_temperature` 或 `process_sensor_data`。

*   `set_temperature` 方法处理来自恒温器的新温度设置。此消息包含新的期望温度以及额外的加热器特定参数——控制被忽略的温度区间。

*   `process_sensor_data` 方法处理温度控制。如果设置了目标温度，则将当前温度与目标温度进行比较，并计算期望的控制（加热器开/关）。为避免重复发送相同的控制指令，此方法还会将计算出的控制值与当前（缓存的）值进行比较，仅在值发生变化时才提交新的控制值。

由于 Kafka 基于键的哈希值计算分区，同一个分区可以服务多个键。为了管理每个分区的多个键，我们引入了 `TemperatureControllerManager` 类，其目的是管理各个温度控制器（示例 6-8）。

##### 示例 6-8. 温度控制器管理器的实现

```
class TemperatureControllerManager:
   def __init__(self, producer: KafkaProducer):
       self.controllers = {}
       self.producer = producer

   def process_controller_message(self, key: str,  request: dict):
       if not key in self.controllers:   # 创建一个新控制器
           print(f'Creating a new controller {controller_id}')
           controller = TemperatureController(producer=self.producer, id=key)
           self.controllers[key] = controller
       self.controllers[key].process_new_message(request)
```

此实现基于一个字典，根据 ID 跟踪温度控制器。该类提供 2 个方法：

*   构造函数接收 Kafka 生产者 actor（示例 6-1）。构造函数随后创建一个新的空字典，用于存放各个温度控制器。

*   `process_controller_message` 函数接收“本地” Kafka 消费者收到的每条新消息，并根据键决定所需的温度控制器是否存在。如果不存在，则创建一个新的温度控制器并存储其引用。找到或创建控制器后，它将消息传递给控制器进行处理。

要将此实现与 Kafka 消费者关联起来，我们需要对 Kafka 消费者（示例 6-2）进行一些修改（示例 6-9）。

##### 示例 6-9. 将 Kafka 消费者与温度控制器管理器集成

```
@ray.remote
class KafkaConsumer:
   def __init__(self, producer: KafkaProducer, group: str = 'ray', broker: str = 'localhost:9092', topic: str = 'sensor', restart: str = 'earliest'):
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
       self.callback = TemperatureControllerManager(producer).process_controller_message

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
                 print(f"New message: topic={msg.topic()}  partition= {msg.partition()} offset={msg.offset()}")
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

与原始实现相比，有几个显著的不同之处：

*   构造函数接受一个额外的参数——Kafka 生产者，它在内部用于在 actor 初始化时创建 `TemperatureControllerManager`。

*   对于每条传入的消息，除了打印出来，我们还会调用温度 `controller manager` 来处理它。

有了这些更改，你就可以实现主程序，类似于 示例 6-4^(13)，并开始执行。部分执行结果（在 示例 6-10 中）显示了处理输出：

##### 示例 6-10. 控制器执行结果



```
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 18
(pid=29041) 键  1234  值  {'measurement': 44.99999999999996}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 19
(pid=29041) 键  1234  值  {'measurement': 45.16666666666662}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 20
(pid=29041) 键  1234  值  {'measurement': 45.333333333333286}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 21
(pid=29041) 键  1234  值  {'measurement': 45.49999999999995}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 22
(pid=29041) 键  1234  值  {'measurement': 45.666666666666615}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 23
(pid=29041) 键  1234  值  {'measurement': 45.83333333333328}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 24
(pid=29041) 键  1234  值  {'measurement': 45.99999999999994}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 25
(pid=29041) 键  1234  值  {'measurement': 46.16666666666661}
(pid=29040) 消息已投递到主题  heatercontrol  分区  9  偏移量 0
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 26
(pid=29041) 键  1234  值  {'measurement': 46.08333333333327}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 27
(pid=29041) 键  1234  值  {'measurement': 45.999999999999936}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 28
(pid=29041) 键  1234  值  {'measurement': 45.9166666666666}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 29
(pid=29041) 键  1234  值  {'measurement': 45.833333333333265}
(pid=29041) 新消息：主题= sensor  分区= 9  偏移量= 30
(pid=29041) 键  1234  值  {'measurement': 45.74999999999993}
```

此列表展示了控制器在温度接近目标值（45 度）时的行为。正如预期，温度持续上升，直到超过 46 度（控制被忽略的温度区间为 1 度）。当测量值为 46.16666666666661 时，新的消息被发送到加热器以关闭它，温度开始下降。同时，从这个列表中我们也可以看到，请求总是被投递到同一个分区（它们具有相同的键）。

基于键的方法是许多现实世界实现的一个不错选择。这种方法的优势在于所有数据处理都在本地完成——在同一个 Kafka 消费者 actor 内部。

这种实现有两个潜在的陷阱：

*   随着键数量的增长，有必要确保键在 Kafka 主题分区之间均匀分布。确保这种键分布有时可能需要额外的键设计步骤，但默认的哈希通常就足够了。

*   当执行是 CPU 和内存密集型时，执行局部性可能成为一个问题。因为所有执行都是 Kafka 消费者 actor 的一部分，其扩展性可能不足以跟上高流量。

其中一些缺点可以在与键无关的方法中得到纠正。

### 与键无关的方法

这种方法与前一种方法的区别在于，温度控制器（`示例 6-8`）和温度控制器管理器（`示例 6-9`）都从 Python 对象转换为[Ray actors](https://github.com/scalingpythonml/scalingpythonml/blob/master/streaming/persistent_ray/round_robin/ray_kafka_persistent.py)。通过这样做，两者都变得可独立寻址，并且可以位于任何地方。^[14] 这种方法失去了执行局部性（这可能导致执行时间略有增加），但可以提高解决方案的整体可扩展性（每个 actor 可以在单独的节点上运行）。如果需要，你可以通过利用 actor 池（在第 4 章中描述）来进一步提高可扩展性，从而允许 Ray 将执行分配到更多的节点。

# 超越 Kafka

在本章中，你学习了如何使用 Ray 的原生能力，通过直接将 Ray 与 Kafka 集成来实现流处理。如果你需要使用不同的消息基础设施怎么办？如果你喜欢的通信骨干网提供了 Python API，你可以将其与 Ray 集成，类似于上面描述的 Kafka 集成。

另一个选择，正如本章开头提到的，是使用外部库，例如项目[Rayvens](https://github.com/project-codeflare/rayvens)，它内部利用[Apache Camel](https://camel.apache.org/)（一个通用集成框架），使得可以使用广泛的消息骨干网。你可以在[这里](https://medium.com/codeflare/accessing-hundreds-of-event-sources-and-sinks-with-rayvens-17f3ff45d92)找到支持的消息骨干网的描述及其使用示例。

与上面描述的 Kafka 集成类似，在底层，Rayvens 被实现为一组 Ray actors。Rayvens 基类`Stream`是一个无状态的、可序列化的`Stream` Ray actor 类的包装器，该 actor 类负责跟踪当前的 Rayvens 状态（有关使用 actors 管理全局变量，请参见第 4 章），包括当前定义的源和汇及其连接性。`Stream`类隐藏了`Stream` actor 的远程特性，并实现了包装器，这些包装器内部实现了与底层远程 actor 的所有通信。如果你想获得更多控制权（在执行时间方面），可以直接在流 actor 上调用方法。当原始流句柄超出作用域时，流 actor 将被回收。

由于 Rayvens 基于 Camel，它需要设置 Camel 才能工作。Rayvens 支持 Camel 使用的两种主要选项：

*   本地模式：在此模式下，Camel 源或汇与使用 Camel 客户端连接的流 actor 在相同的执行上下文中运行：相同的容器、相同的虚拟机或物理机。

*   操作员模式：在这种情况下，Camel 源或汇在 Kubernetes 集群内运行，依赖 Camel 操作员来管理专用的 Camel pod。

# 结论

在本章中，你学习了使用 Ray 实现流处理的一种选择。你首先学习了 Kafka 的基础知识——当今最流行的流应用骨干网——以及将其与 Ray 集成的一些不同方式。然后你学习了如何使用 Ray 扩展基于 Kafka 的应用程序。我们还概述了使用 Ray 实现无状态和有状态流应用程序的方法，你可以将其作为自定义实现的基础。

最后，我们简要讨论了使用 Kafka 作为传输的替代方案，包括 Rayvens——一个基于 Apache Camel 的通用集成框架，可用于集成各种流骨干网。你可以利用这个讨论来决定如何实现你的特定传输。

在下一章中，我们将介绍 Ray 的微服务框架实现及其在模型服务实现中的使用。

^[1] 我们使用“实时”这个被过度使用的术语来表示在某个延迟约束内处理到达的数据。

^[2] 分布式日志实现的其他示例包括[Apache Bookkeeper](http://bookkeeper.apache.org/distributedlog/)、[Apache Pulsar](https://pulsar.apache.org/)和[Pravega](https://pravega.io/)。

^[3] 键和值都是可选的，空值可用于对现有值进行墓碑标记。




^(4) 尽管我们倾向于认为日志是无限的，但实际上 Kafka 日志受限于相应 Kafka 服务器可用的磁盘空间。因此，Kafka 引入了[日志保留和清理策略](https://medium.com/@sunny_81705/kafka-log-retention-and-cleanup-policies-c8d9cb7e09f8)，以防止日志无限增长并最终导致 Kafka 服务器崩溃。因此，当我们谈论生产系统中的日志重放时，我们指的是在保留窗口内的重放。

^(5) 请参阅这个关于 Kafka 容量规划等内容的精彩[演示](https://www.confluent.io/events/kafka-summit-europe-2021/capacity-planning-your-kafka-cluster/)。Kafka 也可以作为无服务器产品从 ConfluentCloud 等供应商处获得。

^(6) 有关使用 Python Kafka API 的简单示例，请参阅 [Github](https://github.com/scalingpythonml/scalingpythonml/tree/master/ray_examples/streaming/just_kafka)。

^(7) 有关相同方法的另一个示例，请参阅此[博客文章](https://www.anyscale.com/blog/serverless-kafka-stream-processing-with-ray)。

^(8) reset 的允许值为 *earliest*（自动将偏移量重置到日志开头）和 *latest*（自动将偏移量重置到消费者组处理的最新偏移量）。

^(9) 此示例改编自[此处](https://www.lightbend.com/blog/serve-machine-learning-models-dynamically-controlled-streams)。

^(10) 如第 4 章所述，Ray 的 actor 不是持久化的，因此在节点故障的情况下，actor 状态将会丢失。我们可以按照第 4 章的描述在此处实现持久化来克服这个问题。

^(11) 请注意使用线程来确保 Kafka 消费者永远运行，而不会干扰测量计算。

^(12) 同样，这是我们在示例中做的简化；在实际实现中，对温度控制器的每个请求都应包含 replyTo 主题，从而确保任何回复都能到达正确的加热器实例。

^(13) 您可以在此处找到此实现的完整代码[此处](https://github.com/scalingpythonml/scalingpythonml/blob/master/streaming/persistent_ray/keyed/keyed_ray_kafka_persistent.py)。

^(14) 此示例的完整代码可在此处找到[此处](https://github.com/scalingpythonml/scalingpythonml/tree/master/streaming/persistent_ray/round_robin)。

# 第 7 章 实现微服务

最初，Ray 是作为实现[强化学习](https://en.wikipedia.org/wiki/Reinforcement_learning)的框架而创建的，但逐渐演变成一个成熟的无服务器平台。同样，[Ray Serve](https://docs.ray.io/en/master/serve/index.html) 最初是作为一种[服务 ML 模型的更好方式](https://medium.com/distributed-computing-with-ray/machine-learning-serving-is-broken-f59aff2d607f)引入的，最近已发展成为一个成熟的微服务框架。在本章中，您将学习如何使用 Ray Serve 实现通用微服务框架，以及如何使用此框架进行模型服务。

本章中使用的所有示例的完整代码可在 [Github](https://github.com/scalingpythonml/scalingpythonml/tree/master/ray_examples/serving) 上找到。

## Ray 中的微服务架构

Ray 微服务架构（Ray Serve）是通过利用 [Ray actors](https://docs.ray.io/en/master/actors.html#actor-guide) 在 Ray 之上实现的。有三种类型的 actor 被创建以组成一个 Serve 实例：

*   **Controller**：每个 Serve 实例独有的全局 actor，管理控制平面。它负责创建、更新和销毁其他 actor。像创建或获取部署这样的 Serve API 调用会远程调用 Controller。

*   **Router**：每个节点有一个路由器。每个路由器都是一个 [Uvicorn HTTP 服务器](https://www.uvicorn.org/)，它接受传入的请求，将它们转发给副本，并在完成后进行响应。

*   **Worker Replica**：工作副本执行用户定义的代码以响应请求。每个副本处理来自路由器的单个请求。

用户定义的代码使用 Ray [deployment](https://docs.ray.io/en/master/serve/core-apis.html) 实现 - 这是 Ray Actor 的扩展，具有附加功能。

我们将从检查部署本身开始。

### 部署

Ray Serve 中的核心概念是部署，它定义了处理传入请求的业务逻辑以及通过 HTTP 或 Python 暴露此逻辑的方式。让我们从一个非常简单的部署开始，实现一个温度控制器（示例 7-1）。

#### 示例 7-1. 温度控制器部署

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
```

该实现由 `@serve.deployment` 注解修饰，它告诉 Ray 这是一个部署。此部署实现了一个方法：`__call__`。此方法在部署中具有特殊含义 - 它通过 HTTP 调用（见下文）。它是一个类方法，接受一个 [Starlette Request](https://www.starlette.io/requests/)，它为传入的 HTTP 请求提供了方便的接口。在温度控制器的情况下，请求包含两个参数 - 温度本身和转换类型。

一旦定义了部署，您需要使用以下代码 `Converter.deploy()` 来部署它，类似于部署 actor 时的 `.remote()`。

部署后，您可以立即通过 HTTP 接口访问它（示例 7-2）。

#### 示例 7-2. 通过 HTTP 访问 Converter

```python
print(requests.get("http://127.0.0.1:8000/Converter?temp=100.0&type=CF").text)
print(requests.get("http://127.0.0.1:8000/Converter?temp=100.0&type=FC").text)
print(requests.get("http://127.0.0.1:8000/Converter?temp=100.0&type=CC").text)
```

请注意，我们使用 URL 参数（查询字符串）来指定参数。此外，由于服务通过 HTTP 对外暴露，请求者可以在任何地方运行，包括在 Ray 之外运行的代码。

此调用的结果如下所示（示例 7-3）。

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

除了可以通过 HTTP 调用部署外，您还可以直接使用 Python 调用它。为此，您需要获取部署的 `handle`，然后使用它进行调用（示例 7-4）。

#### 示例 7-4. 通过 handle 调用部署

```python
handle = Converter.get_handle()
print(ray.get(handle.remote(Request({"type": "http", "query_string": b"temp=100.0&type=CF"}))))
print(ray.get(handle.remote(Request({"type": "http", "query_string": b"temp=100.0&type=FC"}))))
print(ray.get(handle.remote(Request({"type": "http", "query_string": b"temp=100.0&type=CC"}))))
```




请注意，在上面的代码中，我们通过指定请求类型和查询字符串来手动创建 `starlette` 请求。

一旦执行，此代码将返回与之前相同的结果（示例 7-3）。此示例对 HTTP 和 Python 请求使用了相同的 `__call__` 方法。虽然这可行，但[最佳实践](https://docs.ray.io/en/master/serve/http-servehandle.html#servehandle-calling-deployments-from-python)是为 Python 调用实现额外的方法，以避免在 Python 调用中使用 `Request` 对象。在我们的示例中，我们可以扩展初始部署（示例 7-1），为 Python 调用添加额外的方法（示例 7-5）。

##### 示例 7-5. 为 Python 调用实现额外的方法

```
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
   def celsius_fahrenheit(self, temp):
       return 9.0/5.0 * temp + 32.0

   def fahrenheit_celsius(self, temp):
       return (temp - 32.0) * 5.0/9.0
```

有了这些额外的方法，Python 调用可以大大简化（示例 7-6）。

##### 示例 7-6. 使用额外的方法进行基于句柄的调用

```
print(ray.get(handle.celcius_fahrenheit.remote(100.0)))
print(ray.get(handle.fahrenheit_celcius.remote(100.0)))
```

请注意，这里与示例 7-4（使用默认方法 `__call__`）不同，调用方法被显式指定（而不是将请求类型放在请求本身中，这里的请求类型是隐式的——它是一个方法名）。

Ray 提供两种类型的句柄：同步和异步。`Sync` 标志 `Deployment.get_handle(..., sync=True|False)` 可用于指定句柄类型。

*   默认句柄是同步的。在这种情况下，调用 `handle.remote()` 返回一个 Ray `ObjectRef`。

*   要创建异步句柄，请设置 `sync=False`。异步句柄调用是异步的，你必须使用 `await` 来获取 Ray `ObjectRef`。要使用 `await`，你必须在 Python `asyncio` 事件循环中运行 `deployment.get_handle` 和 `handle.remote`。

我们将在本章后面演示异步句柄的用法。

最后，可以通过简单地修改代码或配置选项并再次调用 `deploy()` 来更新部署。

除了此处描述的 HTTP 和直接 Python 调用之外，你还可以使用 Python API 通过 Kafka 调用部署（有关 Kafka 集成方法，请参见第 6 章）。

既然你已经了解了部署的基础知识，让我们来看看部署可用的其他功能。

## 其他部署功能

其他部署功能通过三种不同的方式提供：

*   向注解添加参数

*   使用 FastAPI HTTP 部署

*   通过部署组合

当然，你可以结合所有三种方式来实现你的目标。让我们仔细看看每种方法提供的选项。

### 向注解添加参数

`@serve.deployment` 注解可以接受多个[参数](https://docs.ray.io/en/master/serve/core-apis.html)，最常用的是副本数量和资源需求。

#### 通过资源副本提高可扩展性

默认情况下，`deployment.deploy()` 创建部署的单个实例。通过在 `@serve.deployment` 中指定副本数量，你可以将部署扩展到多个进程。当请求发送到这样的复制部署时，Ray 使用轮询调度来调用各个副本。你可以修改示例 7-1 以添加副本数量和各个实例的 ID（示例 7-7）。

##### 示例 7-7. 扩展部署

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
           return {"Deployment": self.id, "Unknown conversion code" : request.query_params["type"]}
```

现在，使用基于 HTTP 或句柄的调用都会产生以下结果（示例 7-8）。

##### 示例 7-8. 调用扩展后的部署

```
{'Deployment': '1dcb0b5b-b4ec-49cc-9673-ffbd57362a0d', 'Fahrenheit temperature': 212.0}
{'Deployment': '4dc103c8-d43c-4391-92e0-4e501d01aab9', 'Celsius temperature': 37.77777777777778}
{'Deployment': '0022de58-4e28-41a1-8073-85cdb4193daa', 'Unknown conversion code': 'CC'}
```

查看此结果，你可以看到每个请求都由不同的部署实例（不同的 ID）处理。

这是部署的手动扩展。那么自动扩展呢？类似于 Kafka 监听器的自动扩展（在上一章中讨论），Ray 的自动扩展方法与 Kubernetes 原生采用的方法不同（例如，参见 [Knative](https://knative.dev/docs/)）。Ray 的自动扩展方法不是创建新实例，而是创建更多节点并适当地重新分配部署。

如果你的部署开始超过每秒约 3k 个请求，你还应该扩展 Ray 的 HTTP 入口。默认情况下，入口 HTTP 服务器仅在头节点上启动，但你也可以使用 `serve.start(http_options={"location": "EveryNode"})` 在每个节点上启动 `HTTP_server`。如果你扩展了 HTTP 入口的数量，你还需要部署一个负载均衡器，可以从你的云提供商获取或在本地安装。

#### 部署的资源需求

你可以在 `@serve.deployment` 中请求特定的资源需求。例如，两个 CPU 和 1 个 GPU 将是：

```
@serve.deployment(ray_actor_options={"num_cpus": 2, "num_gpus": 1})
```

`@serve.deployment` 的另一个非常有用的参数是 `route_prefix`。从 HTTP 访问示例（示例 7-2）中可以看到，默认前缀是此部署中使用的 Python 类的名称。使用 `route_prefix`，例如：

```
@serve.deployment(route_prefix="/converter")
```

允许你显式指定 HTTP 请求使用的前缀。

其他配置参数在[此处](https://docs.ray.io/en/master/serve/core-apis.html)描述。

### 使用 FastAPI HTTP 实现请求路由

虽然温度转换器部署的初始示例（示例 7-1）工作正常，但使用起来不太方便。问题在于你需要在每个请求中指定转换类型。更好的方法是为 API 设置两个独立的端点（URL）——一个用于摄氏度到华氏度的转换，一个用于华氏度到摄氏度的转换。你可以通过利用 serve 与 [FastAPI](https://fastapi.tiangolo.com/) 的[集成](https://docs.ray.io/en/master/serve/http-servehandle.html)来实现这一点。这样，你可以重写你的温度转换器（示例 7-1），如下所示（示例 7-9）。

##### 示例 7-9. 在部署中实现多个 HTTP API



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

请注意，这里我们引入了两个不同的、可通过 HTTP 访问的 API，它们使用两个不同的 URL（实际上是将第二个查询字符串参数转换为一组 URL）——每种转换类型一个（我们还利用了上文描述的`route_prefix`参数）。与原始方式（示例 7-2）相比，这可以简化 HTTP 访问（示例 7-10）。

##### 示例 7-10. 调用具有多个 HTTP 端点的部署

```
print(requests.get("http://127.0.0.1:8000/converter/cf?temp=100.0&").text)
print(requests.get("http://127.0.0.1:8000/converter/fc?temp=100.0").text)
```

通过 FastAPI 实现提供的额外功能包括变量路由、自动类型验证、依赖注入（例如，用于数据库连接）、[安全支持](https://fastapi.tiangolo.com/tutorial/security/)等。有关如何使用这些功能，请参阅 FastAPI 的[文档](https://fastapi.tiangolo.com/)。

### 部署组合

部署可以构建为其他部署的组合。这允许构建非常强大的部署流水线。

让我们看一个具体的例子——[金丝雀部署](https://harness.io/blog/continuous-verification/blue-green-canary-deployment-strategies/)。在这种部署策略中，你以有限的方式部署代码/模型的新版本，以观察其行为。你可以使用部署组合轻松构建这种类型的部署。我们将从定义和部署两个非常简单的部署开始（示例 7-11）。

##### 示例 7-11. 用于金丝雀部署的基本部署

```
@serve.deployment
def version_one(data):
   return {"result": "version1"}
model_one.deploy()

@serve.deployment
def version_two(data):
   return {"result": "version2"}
model_two.deploy()
```

这些部署接受任何数据并返回一个字符串——部署一返回`"result": "version1"`，部署二返回`"result": "version2"`。你可以通过实现一个金丝雀部署来组合这两个部署（示例 7-12）。

##### 示例 7-12. 金丝雀部署

```
@serve.deployment(route_prefix="/versioned")
class Canary:
   def __init__(self, canary_percent):
       from random import random
       self.version_one = version_one.get_handle()
       self.version_two = version_two.get_handle()
       self.canary_percent = canary_percent

   # 此方法可以并发调用！
   async def __call__(self, request):
       data = await request.body()
       if(random() < self.canary_percent):
           return await self.version_one.remote(data=data)
       else:
           return await self.version_two.remote(data=data)
```

这个部署说明了几点。首先，它展示了一个带参数的构造函数，这对部署非常有用，允许使用不同的参数部署单个定义。我们在这里做的另一件事是将`__call__`函数定义为异步的，以并发处理查询。`__call__`函数的实现非常简单——生成一个新的随机数，根据其值和`canary_percent`的值，你将调用`version1`或`version2`部署。

一旦`Canary`模型被部署（使用命令：`Canary.deploy(.3)`），你就可以通过 HTTP 调用它。调用金丝雀部署十次的结果如示例 7-13 所示。

##### 示例 7-13. 金丝雀部署调用的结果

```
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

正如你在这里看到的，金丝雀模型运行得相当好，并且完全符合你的需求。

现在你知道了如何构建和使用基于 Ray 的微服务，让我们看看如何将它们用于模型服务。

# 使用 Ray Serve 进行模型服务

简而言之，服务一个模型与任何其他微服务没有区别（我们将在本章后面讨论特定的模型服务要求）。只要你能以某种形式（[pickle 格式](https://docs.python.org/3/library/pickle.html)、纯 Python 代码、二进制格式及其处理所需的 Python 库等）获得与 Ray 运行时兼容的机器学习生成的模型，你就可以使用这个模型来处理推理请求。让我们从一个简单的模型服务示例开始。

## 简单的模型服务示例

一个流行的学习模型应用是基于这个[Kaggle 数据集](https://www.kaggle.com/uciml/red-wine-quality-cortez-et-al-2009)的红酒质量预测。有许多出版物使用这个数据集来构建葡萄酒质量的机器学习实现，例如[这里](https://www.analyticsvidhya.com/blog/2021/04/wine-quality-prediction-using-machine-learning/)、[这里](https://towardsdatascience.com/red-wine-quality-prediction-using-regression-modeling-and-machine-learning-7a3e2c3e1f46)和[这里](https://towardsdatascience.com/predicting-wine-quality-with-several-classification-techniques-179038ea6434)。对于我们的示例，我们遵循这篇文章（[这里](https://towardsdatascience.com/predicting-wine-quality-with-several-classification-techniques-179038ea6434)）为红酒质量数据集构建了几个分类模型（实际代码在[Github](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray_examples/serving/modelserving/wine_quality.py)上）。该代码使用了几种不同的技术来构建红酒质量的分类模型，包括：

*   [决策树](https://en.wikipedia.org/wiki/Decision_tree)

*   [随机森林](https://en.wikipedia.org/wiki/Random_forest)

*   [Ada boost](https://en.wikipedia.org/wiki/AdaBoost)

*   [梯度提升](https://en.wikipedia.org/wiki/Gradient_boosting)

*   [XGBoost](https://en.wikipedia.org/wiki/XGBoost)

所有实现都利用了 Scikit-learn Python 库，该库允许你生成模型并使用 Pickle 导出。在验证模型时，我们看到随机森林、梯度提升和 XGBoost 的结果最好，因此我们只在本地保存了这些模型（生成的模型可在[Github](https://github.com/scalingpythonml/scalingpythonml/tree/master/ray_examples/serving/modelserving)上找到）。有了模型，你可以使用一个简单的部署，该部署允许使用随机森林分类来服务红酒质量模型（示例 7-14）。

##### 示例 7-14. 使用随机森林分类实现模型服务

```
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




# 模型服务实现

*   `Constructor`，用于加载模型并将其存储在本地。请注意，这里我们使用模型位置作为参数，以便在模型更改时可以重新部署此部署。

*   `__call__` 方法由 HTTP 请求调用。此方法检索特征（作为字典）并调用 `serve` 方法进行实际处理。通过将其定义为 `async`，它可以同时处理多个请求。

*   `Serve` 方法，可用于通过句柄调用部署。它将传入的字典转换为向量，并调用底层模型进行推理。

一旦实现被部署，它就可以用于模型服务。如果通过 HTTP 调用，它接受一个 JSON 字符串作为负载；如果使用句柄调用，则通过字典提交请求。[XGBoost](https://github.com/scalingpythonml/scalingpythonml/blob/master/serving/modelserving/model_server_xgboost.py) 和 [Gradient boost](https://github.com/scalingpythonml/scalingpythonml/blob/master/serving/modelserving/model_server_grboost.py) 的实现看起来非常相似，只是在这些情况下，生成的模型接受一个二维数组而不是向量，因此在调用模型之前需要进行此转换。

此外，你可以查看 Ray 关于服务其他类型模型的文档 - [Tensorflow](https://docs.ray.io/en/master/serve/tutorials/tensorflow.html)、[PyTorch](https://docs.ray.io/en/master/serve/tutorials/pytorch.html) 等。

既然你知道了如何构建一个简单的模型服务实现，问题就是基于 Ray 的微服务是否是模型服务的良好平台。

## 模型服务实现的考虑因素

当涉及到模型服务时，有几个特定的要求在此情况下很重要。关于模型服务特定要求的一个很好的定义可以在这里找到 [here](https://learning.oreilly.com/library/view/kubeflow-for-machine/9781492050117/)。

1.  实现必须灵活。它应该允许你的训练与实现无关（即 TensorFlow 与 PyTorch，与 Scikit-Learn）。对于推理服务调用，底层模型是使用 PyTorch、Scikit-learn 还是 TensorFlow 训练的并不重要 - 服务接口应该是共享的，以便用户的 API 保持一致。

2.  有时在各种设置中能够批处理请求以实现更好的吞吐量是有利的。实现应该使支持模型服务请求的批处理变得简单。

3.  实现应该提供利用与算法需求相匹配的硬件优化器的能力。有时在评估阶段，你会受益于像 GPU 这样的硬件优化器来推断模型。

4.  实现应该能够无缝地包含 [inference graph](https://docs.seldon.io/projects/seldon-core/en/v1.1.0/graph/inference-graph.html) 的附加组件。推理图可以包括特征转换器、预测器、解释器和漂移检测器。

5.  实现应该允许扩展服务实例，无论是显式地还是使用自动缩放器，无论底层硬件如何。

6.  应该能够通过不同的协议（包括 HTTP、Kafka 等）公开模型服务功能。

7.  ML 模型传统上在训练数据分布之外的外推效果不佳。因此，如果发生数据漂移，模型性能可能会恶化，应该重新训练和重新部署。实现应该支持模型的轻松重新部署。

8.  需要灵活的部署策略实现（包括 Canary 部署、Blue-Green 部署和 A/B 测试），以确保新版本的模型不会比现有模型表现更差。

让我们看看 Ray 的微服务框架如何满足这些要求。

1.  Ray 的部署将部署 API 与模型 API 清晰地分离。因此，Ray “标准化”了部署 API，并提供了将传入数据转换为模型所需格式的支持。参见 Example 7-14 作为示例。

2.  Ray 的部署使得实现请求批处理变得容易。有关如何实现和部署接受批处理的 Ray Serve 部署、配置批处理大小以及在 Python 中查询模型的详细信息，请参考此 [tutorial](https://docs.ray.io/en/master/serve/tutorials/batch.html)。

3.  如本章前面所述，部署支持允许指定其执行所需硬件资源（CPU/GPU）的配置。

4.  本章前面描述的部署组合允许轻松创建模型服务图，混合和匹配纯 Python 代码和现有部署。我们将在本章后面展示部署组合的另一个示例。

5.  如本章前面所述，部署支持设置副本数量，从而轻松扩展部署。结合 Ray 的自动缩放和定义 HTTP 服务器数量的能力，微服务框架允许非常高效地扩展模型服务。

6.  如上所述，部署可以通过 HTTP 或直接 Python 公开。后一种选项允许与任何所需的传输集成。

7.  如本章前面所述，简单的部署重新部署允许你在不重启 Ray 集群和中断利用模型服务的应用程序的情况下更新模型。

8.  如 Canary 部署示例（Example 7-12）所示，部署组合的使用允许轻松实现任何部署策略。

正如我们在此所示，Ray 微服务框架是模型服务的一个非常坚实的基础，满足了模型服务的所有主要要求。

你将在本章中学到的最后一件事是使用 Ray 微服务框架实现一种高级模型服务技术 - [speculative model serving](https://www.lightbend.com/blog/akka-speculative-model-serving)。

## 使用 Ray 微服务框架实现推测性模型服务

推测性模型服务是 [speculative execution](https://en.wikipedia.org/wiki/Speculative_execution) 的一种应用 - 一种优化技术，计算机系统执行一些可能不需要的任务。简而言之，推测性执行是关于执行一些可能不需要的任务。工作是在知道是否实际需要之前完成的。这允许提前获得结果，因此如果它们确实需要，它们将没有延迟地可用。推测性执行在模型服务中很重要，因为它为机器服务应用程序提供了以下功能：

*   保证的执行时间。假设你有几个模型，其中最快的提供固定的执行时间，只要该时间大于最简单模型的执行时间，就可以为模型服务实现提供固定的执行时间上限。

*   基于共识的模型服务。假设你有几个模型，你可以实现模型服务，其中预测是大多数模型返回的那个。

*   基于质量的模型服务。假设你有一个允许你评估模型服务质量的指标，这种方法允许你选择质量最好的结果。

在这里，你将学习如何使用 Ray 的微服务框架实现基于共识的模型服务。

你在本章前面已经学习了如何使用三个不同的模型实现红酒质量评分：随机森林、梯度提升和 XGBoost。现在让我们尝试产生一个实现，返回至少 2 个模型同意的结果。基本实现如下所示（Example 7-15）。




##### 示例 7-15. 基于共识的模型服务

```
@serve.deployment(route_prefix="/speculative")
class Speculative:
   def __init__(self):
       self.rfhandle = RandomForestModel.get_handle(sync=False)
       self.xgboosthandle = XGBoostModel.get_handle(sync=False)
       self.grboosthandle = GRBoostModel.get_handle(sync=False)
   async def __call__(self, request):
       payload = await request.json()
       f1, f2, f3 = await asyncio.gather(self.rfhandle.serve.remote(payload),
                self.xgboosthandle.serve.remote(payload), self.grboosthandle.serve.remote(payload))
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

此部署的构造函数为所有实现独立模型的部署创建句柄。请注意，这里我们创建的是异步句柄，允许每个部署并行执行。

`__call__` 方法获取请求负载，并开始并行执行所有三个模型，然后等待它们全部完成（关于使用 `asyncio` 执行多个协程并使其并发运行，请参阅这篇精彩的[文章](https://hynek.me/articles/waiting-in-asyncio/)）。一旦获得所有结果，你便实现共识计算，并将结果（连同投票支持该结果的方法）返回。^(1)

# 总结

在本章中，你学习了 Ray 对微服务框架的实现，以及该框架如何用于模型服务。我们首先描述了基本的微服务部署，以及允许对部署执行进行更好控制、扩展和扩展的扩展。然后，我们展示了如何使用此框架实现模型服务的示例，分析了典型的模型服务需求，并展示了 Ray 如何满足这些需求。最后，你学习了如何实现一个高级模型服务示例——基于共识的模型服务，它允许提高单个模型服务方法的质量。一篇有趣的[博客文章](https://www.anyscale.com/blog/building-highly-available-and-scalable-online-applications-on-ray-at-ant)展示了如何将这里描述的基本构建块组合成更复杂的实现。

在下一章中，你将学习 Ray 中的工作流实现，以及如何使用它们来自动化你的应用程序执行。

^(1) 你也可以实现不同的策略来等待模型执行。例如，如果你想至少使用一个模型的结果，可以使用 `asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)`，或者只等待给定的时间间隔 `asyncio.wait(tasks, interval)`。

# 第 8 章. 使用 Ray 处理高级数据

尽管数据生态系统发展迅速，或者也许正因为如此，你最终可能需要使用多种工具作为数据管道的一部分。Ray Datasets 允许在数据和 ML 生态系统中的工具之间共享数据。这使你无需管理数据复制即可切换工具。Ray Datasets 支持 Spark、Modin、Dask 和 Mars，也可以与 Tensorflow 等 ML 工具一起使用。你还可以将 Apache Arrow 与 Ray 一起使用，以允许更多工具在 Datasets 之上工作，例如 R 甚至 MATLAB。Ray Datasets 作为机器学习管道所有步骤的通用格式，简化了像 [待补充链接] 到 [待补充链接] 这样的传统管道。

所有这些归结为：你可以在多个工具中使用相同的数据集，而无需担心细节。在内部，许多这些工具都有自己的格式，但 Ray 和 Apache Arrow 透明地管理转换。

除了简化你对不同工具的使用外，Ray 还为 Datasets 提供了不断增长的内置操作集合。这些内置操作正在积极开发中，其功能完整性并不打算达到构建在 Ray 之上的数据工具的水平。

###### 提示

如 “Ray 对象” 中所述，Ray Datasets 的默认行为可能与你预期的不同。你可以通过在 `ray.init` 中设置 `_enable_object_reconstruction=True` 来启用对象恢复，使 Ray Datasets 更具弹性。

Ray Datasets 仍然是一个活跃的开发领域，包括在次要版本之间添加大型功能，并且在你阅读本章时可能会添加更多功能。无论如何，分区和多工具互操作性的基本原则将保持不变。

# 创建和保存 Ray Datasets

正如你在 示例 2-6 中看到的，你可以通过调用 `ray.data.from_items` 从本地集合创建 Datasets。然而，本地集合自然地限制了你可以处理的数据范围，因此 Ray 支持许多其他选项。

Ray 使用 [Apache Arrow](https://arrow.apache.org/) 将外部数据加载到 Datasets 中，它支持多种不同的文件格式和文件系统。目前，这些格式包括 csv、json、parquet、numpy、text 和 raw binary。加载数据的函数遵循 `read_[format]` 模式，并位于 `ray.data` 模块中。

##### 示例 8-1. 加载本地数据

```
ds = ray.data.read_csv("2021.csv")
```

加载时，你可以指定目标 `parallelism`，但 Ray 可能会受到正在加载的文件数量的限制。为你的目标并行度选择一个好的值很复杂，取决于许多因素。你需要确保你的数据可以轻松放入内存，并利用集群中的所有机器，同时不要选择一个过高的数字，以至于启动单个任务的开销超过了收益。通常，导致分片大小在数百 MB 到数十 GB 之间的并行度通常被认为是最佳点。

###### 提示

如果你希望自定义 Arrow 加载数据的方式，可以通过 `arrow_open_stream_args` 参数向 Arrow 传递额外的参数，例如 `compression` 或 `buffer_size`。

Arrow 内置了对 s3、HDFS 和“常规”文件系统的原生/“快速”支持。Ray 根据路径自动选择正确的内置文件系统驱动程序。

###### 警告

从本地文件系统加载时，你需要确保在运行 Ray 分布式时，文件在所有工作节点上都可用。

Arrow，以及扩展的 Ray，也使用 fsspec，它支持更广泛的文件系统，包括 https（当安装了 aiohttp 时）。与“内置”文件系统不同，你需要手动指定文件系统，如 示例 8-2 所示。

##### 示例 8-2. 通过 HTTPS 加载数据

```
fs = fsspec.filesystem('https')
ds = ray.data.read_csv(
    "https://https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    filesystem=fs)
```

###### 警告

目前，协议被错误地剥离了，因此你需要输入两次，例如，从 https 网站加载数据时，你需要从 `https://https://[someurlhere].com` 加载。

Ray 能够以它能读取的所有格式写入数据。写入函数与读取函数一样，遵循 `write_[format]` 模式。读取路径和写入路径之间有一些细微差别。写入路径不接受 `parallelism` 参数，而是始终以输入 DataSet 的并行度写入。

##### 示例 8-3.

```
word_count.write_csv("s3://ray-demo/wc")
```



如果 Ray 不支持您所需的格式或文件系统的 I/O，您应该检查 Ray 支持的其他工具是否支持。然后，如下一节所述，您可以将您的 DataSet 与所需工具进行相互转换。

# 在 Ray Datasets 中使用不同工具

Ray 内置了工具，用于在运行于 Ray 上的不同数据工具之间共享数据。这些工具大多拥有自己的数据内部表示，但 Ray 会根据需要处理数据转换。在您首次将 Dataset 与 Spark 或 Dask 一起使用之前，需要运行一些“设置”代码，以便将它们的执行委托给 Ray，如 示例 8-4 和 示例 8-5 所示。

##### 示例 8-4. 在 Ray 上设置 Dask

```
from ray.util.dask import enable_dask_on_ray, disable_dask_on_ray
enable_dask_on_ray() # Routes all Dask calls through the Ray scheduler
```

##### 示例 8-5. 在 Ray 上设置 Spark

```
import raydp
spark = raydp.init_spark(
  app_name = "sleepy",
  num_executors = 2,
  executor_cores = 1,
  executor_memory = "2GB"
)
```

与读取/加载数据集的函数类似，转换到 Ray 的函数定义在 `ray.data` 模块上，并遵循 `from_[x]` 模式，其中 [x] 是工具名称。与写入数据类似，将 Dataset 转换为工具的函数定义在 Dataset 上，遵循 `to_[x]` 模式，其中 [x] 是工具名称。

##### 示例 8-6. 在 Dask 中使用 Ray Dataset

```
dask_df = ds.to_dask()
```

![fig0901](img/fig0901.png)

###### 图 8-1. 您可以使用 Arrow 和 Ray 连接的一些不同工具

###### 注意

Dataset 不使用 Ray 的运行时环境来处理依赖项，因此您必须在您的工作节点镜像中安装所需的工具，参见此处的交叉引用。对于 Spark 来说这更为复杂，因为它需要 JVM 和其他非 Python 组件。

您不仅限于 Ray 内置的工具。如果您有一个支持 Apache Arrow 的新工具，并且[您正在使用 Apache Arrow 支持的类型](https://arrow.apache.org/docs/python/api/datatypes.html)，`to_arrow_refs()` 会为您提供数据集的零拷贝 Arrow 表示。许多工具和语言都支持 Arrow，包括 Tensorflow、R，甚至 Matlab。然后您可以使用这个 Ray Arrow 对象列表传递给您的工具，无论是模型训练还是任何其他目的。您将在“内置 Ray DataSet 操作”部分了解更多相关信息。

###### 提示

Dask 和 Spark 都有非 DataFrame 集合（Bags、Arrays 和 RDDs），这些集合无法通过这些 API 进行转换。

# Ray Datasets 上的工具

本节假设您对将与 Ray 一起使用的数据整理工具有很好的理解，无论是 pandas 还是 Apache Spark。Pandas 非常适合扩展 Python 分析的用户，而 Spark 则非常适合连接大数据工具的用户。如果您不熟悉 Pandas API，您应该查看 Wes McKinney 所著的《Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython》。新的 Spark 用户应该查看《Learning Spark》，如果您想深入了解，Holden 推荐由 Holden 和 Rachel 所著的《High Performance Spark》。^(2)

## 使用 Dask 实现类似 Pandas 的 DataFrame

在 Ray 上运行的 [Dask](https://www.dask.org/) 是为机器学习准备数据或扩展现有 pandas 代码的绝佳选择。许多最初的 Dask 开发人员也参与过 Pandas 的开发，这导致了一个相对稳固的分布式 pandas 接口。

###### 注意

本节部分内容基于《Scaling Python with Dask》中的 DataFrame 章节。

在 Ray 上运行的 Dask 得益于使用 Ray 的每节点/容器共享内存存储来存储数据。这在执行广播连接等操作时尤为重要，在 Dask 中，相同的数据需要存储在每个工作进程中。^(3) 然而，在 Ray 中，它只需要在每个节点/容器中存储一次。

Dask DataFrame 的大部分分布式组件使用三个核心构建块：`map_partitions`、`reduction` 和 `rolling`。您通常不需要直接调用这些函数，而是使用更高级的 API，但理解它们及其工作方式对于理解 Dask 的工作原理非常重要。`shuffle` 是分布式 DataFrame 用于重新组织数据的关键构建块。与其他构建块不同，您可能会更频繁地直接使用它，因为 Dask 无法抽象掉分区。

## 索引

对 DataFrame 进行索引是 pandas 的强大功能之一，但在迁移到像 Dask 这样的分布式系统时会有一些限制。由于 Dask 默认不跟踪每个分区的大小，因此不支持按行进行位置索引。您可以对列使用位置索引，以及对列或行使用标签索引。索引通常用于过滤数据，只保留您需要的组件。我们对旧金山 Covid 数据就是这样做的，只查看所有疫苗接种状态人群的病例率，如 示例 8-7 所示。

##### 示例 8-7. Dask DataFrame 索引

```
mini_sf_covid_df = sf_covid_df[sf_covid_df['vaccination_status'] == 'All'][['specimen_collection_date', 'new_cases']]
```

如果您确实需要按行进行位置索引，您可以通过计算每个分区的大小并使用它来选择所需的分区子集来实现自己的索引。这非常低效，因此 Dask 避免直接实现，以便您在执行此操作之前做出有意识的选择。

## Shuffle 操作

如前一章所述，shuffle 操作代价高昂。其代价高昂的主要原因是网络速度与从内存读取数据相比相对较慢，以及序列化开销。这些成本随着被 shuffle 的数据量增加而增加，因此 Dask 有一些技术来减少被 shuffle 的数据量。这些技术依赖于某些数据属性或正在执行的操作。

###### 注意

虽然理解 shuffle 对于性能很重要，但如果您的代码运行良好，可以随意跳过本节。

### 滚动窗口和 map_overlap

一种可能触发需要 shuffle 的情况是滚动窗口，在分区的边缘，您的函数需要来自其邻居的一些记录。Dask DataFrame 有一个特殊的 `map_overlap` 函数，您可以指定一个“向前查看”^(4) 和“向后查看”^(5) 的行窗口进行传输（可以是整数或时间增量）。利用这一点的最简单例子是滚动平均值。

##### 示例 8-8. Dask DataFrame 滚动平均值

```
rolling_avg = partitioned_df.map_overlap(lambda df: df.rolling('5D').mean(), pd.Timedelta('5D'), 0)
```

这允许 Dask 只传输所需的数据。为了使此实现正常工作，您的最小分区大小需要大于您的最大窗口。

###### 警告

Dask 的滚动窗口不会跨越多个分区。如果您的 DataFrame 的分区方式使得向前查看或向后查看大于邻居分区的长度，结果将失败或不正确。Dask 会验证时间增量的向前查看，但不会对向后查看或整数的向前查看执行此类检查。

### 聚合

聚合是另一种可以减少需要通过网络传输的数据量的特殊情况。聚合是任何您合并记录的操作。如果您来自 map/reduce 或 Spark 背景，`reduceByKey` 是经典的聚合。聚合可以是“按键”聚合，也可以是整个 DataFrame 的全局聚合。



要按键进行聚合，你首先需要调用`groupby`并指定代表键的列，或用于聚合的键函数。例如，调用`df.groupby("PostCode")`会按邮政编码对 DataFrame 进行分组，而调用`df.groupby(["PostCode", "SicCodes"])`则使用列的组合进行分组。从功能上讲，许多相同的 pandas 聚合函数都可用，但 Dask 中聚合的性能与本地 pandas DataFrame 的性能差异很大。

###### 提示

如果你是按分区键进行聚合，Dask 可以在不需要混洗的情况下计算聚合。

加速聚合的第一种方法是减少你聚合的列，因为处理最快的数据就是没有数据。最后，在可能的情况下，同时进行多个聚合可以减少相同数据需要混洗的次数，这意味着如果你需要计算平均值和最大值，你应该同时计算两者。

##### 示例 8-9. Dask DataFrame 同时计算最大值和平均值

```
dask.compute(
    raw_grouped[["new_cases"]].max(),
    raw_grouped[["new_cases"]].mean())
```

对于像 Dask 这样的分布式系统，如果一个聚合可以部分求值然后合并，你就可以在混洗前预先合并一些记录。并非所有的部分聚合都是等同的。部分聚合的关键在于合并具有相同键的值时，数据减少了多少。

最高效的聚合无论记录数量多少，都只占用次线性的空间量。其中一些可以占用常数空间，例如`sum`、`count`、`first`、`minimum`、`maximum`、`mean`和`standard deviation`。对于更复杂的任务，如分位数和唯一计数，也有次线性的近似选项。这些近似选项可能非常有用，因为精确答案可能需要线性增长的存储空间。

有些聚合函数的增长不是次线性的，但“倾向于”或“可能”不会增长太快。计算唯一值就属于这一类，但如果你的所有值都是唯一的，那么就没有节省空间的效果。

要利用高效的聚合，你需要使用 Dask 内置的聚合，或者使用 Dask 的聚合类编写自己的聚合。只要可能，就使用内置的。内置的不仅需要更少的努力，而且通常更快。并非所有的 pandas 聚合都直接在 Dask 中支持，所以有时你唯一的选择就是编写自己的聚合。

如果你选择编写自己的聚合，你需要定义三个函数：`chunk`用于处理每个组分区/块，`agg`用于合并分区之间`chunk`的结果，以及（可选的）`finalize`用于获取`agg`的结果并产生最终值。

理解如何使用部分聚合的最快方法是查看一个使用所有三个函数的示例。以加权平均为例，参考示例 8-10，可以帮助你思考每个函数需要什么。第一个函数需要计算加权值和权重。`agg`函数通过对元组的每一部分求和来合并这些值。最后，`finalize`函数将总和除以权重。

##### 示例 8-10. Dask 自定义聚合

```
# 编写一个自定义加权平均值，我们为每个块获得一个包含多列的 DataFrameGroupBy 或 SeriesGroupBy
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

aggregated = df_diff_with_emp_size.groupby("PostCode")["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean)
```

在某些情况下，比如纯求和，你不需要对`agg`的输出进行任何后处理；所以你可以跳过`finalize`函数。

并非所有的聚合都必须是“按键”的；你也可以跨所有行计算聚合。然而，Dask 的自定义聚合接口仅通过“按键”操作暴露。Dask 内置的全 DataFrame 聚合使用一个名为`apply_concat_apply`的更低级接口进行部分聚合。与其学习两个不同的部分聚合 API，我们更倾向于通过提供一个常量分组函数来进行静态`groupby`。这样我们只需要知道一个聚合接口。你可以用这个来查看整个 DataFrame 的聚合 COVID-19 数字，如示例 8-11 所示。

##### 示例 8-11. Dask DataFrame 聚合整个 DataFrame

```
raw_grouped = sf_covid_df.groupby(lambda x: 0)
```

如果存在内置聚合，它们可能比我们能编写的任何东西都更好。有时部分聚合是部分实现的，比如 Dask 的 HyperLogLog 的情况：它仅针对完整 DataFrame 实现。你通常可以通过复制 chunk 函数、为`agg`使用`combine`参数、为`finalize`使用`aggregate`参数，来使用`apply_concat_apply`或`aca`移植简单的聚合。这在示例 8-12 中通过移植 Dask 的 HyperLogLog 实现来展示。

##### 示例 8-12. Dask DataFrame 移植 apply_concat_apply 聚合

```
# 将 Dask 的 hyperloglog 包装在 dd.Aggregation 中

from dask.dataframe import hyperloglog

approx_unique = dd.Aggregation(
    name='aprox_unique',
    chunk=hyperloglog.compute_hll_array,
    agg=hyperloglog.reduce_state,
    finalize=hyperloglog.estimate_count)

aggregated = df_diff_with_emp_size.groupby("PostCode")["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean)
```

慢/低效的聚合^(6)使用的存储与被聚合的记录成正比。这个慢组中的例子包括制作列表和朴素地计算精确分位数。^(7)对于这些慢聚合，使用 Dask 的聚合类相比`apply` API 没有优势，你可能为了简单而希望使用后者。例如，如果你只是想按邮政编码获取雇主 ID 列表，而不是编写三个不同的函数，你可以使用像`df.groupby("PostCode")["EmployerId"].apply(lambda g: list(g))`这样的一行代码。`Apply`是作为“完全混洗”实现的，这将在下一节中介绍。

###### 警告

当你使用`apply`函数时，Dask 无法应用部分聚合。

### 完全混洗和分区

排序在分布式系统中本质上是昂贵的，因为它通常需要完全混洗。完全混洗有时是在 Dask 中工作不可避免的一部分。反直觉的是，虽然完全混洗本身很慢，但你可以用它们来加速未来所有发生在相同分组键上的操作。正如在聚合部分提到的，触发完全混洗的方式之一是在分区未对齐时使用`apply`方法。

### 分区

你最常使用完全混洗来重新分区你的数据。在处理聚合、滚动窗口或查找/索引时，拥有正确的分区非常重要。正如在滚动窗口部分讨论的，Dask 无法进行超过一个分区的向前或向后查看，因此需要正确的分区才能获得正确的结果。对于大多数其他操作，不正确的分区会减慢你的作业速度。



Dask 提供了三种主要方法来控制 DataFrame 的分区：`set_index`、`repartition` 和 `shuffle`。当需要将分区更改为新的键/索引时，使用 `set_index`。`repartition` 保持相同的键/索引，但改变分割方式。`repartition` 和 `set_index` 接受相似的参数，但 `repartition` 不接受索引键名。`shuffle` 有所不同，因为它不会产生一个“已知的”分区方案，而像 `groupby` 这样的操作可以利用这种方案。

为 DataFrame 设置正确分区的第一步是决定是否需要索引。索引在过滤数据、索引、分组以及几乎所有其他“按键”类型操作中都很有用。一个这样的按键操作就是 `groupby`，那么被分组的列可以作为键的合适候选。如果你对某一列使用滚动窗口，那么该列必须是键，这使得选择键相对容易。一旦你决定了索引，就可以使用索引的列名调用 `set_index`（例如 `set_index("PostCode")`）。在大多数情况下，这将导致一次 shuffle，因此这是调整分区大小的好时机。

###### 提示

如果你不确定当前用于分区的键是什么，可以检查 `index` 属性来查看分区键。

一旦你选择了键，下一个问题是如何“调整”分区的大小。[待补充链接] 中的建议通常适用：目标是拥有足够的分区以保持每台机器繁忙，但要记住 100mb 到 1gb 的一般最佳范围。如果你给 Dask 一个目标分区数，它通常会计算出相当均匀的分割。^(8) 值得庆幸的是，`set_index` 也接受 `npartitions`。要按邮政编码重新分区数据，设置为 10 个分区，你可以添加 `set_index("PostCode", npartitions=10)`，否则 Dask 将默认使用输入分区的数量。

如果你计划使用滚动窗口，你可能需要确保每个分区覆盖正确的大小（就键范围而言）。要在 `set_index` 中完成此操作，你需要计算自己的 divisions 以确保每个分区包含正确范围的记录。Divisions 被指定为一个列表，从第一个分区的最小值开始，到最后一个分区的最大值结束。中间的每个值都是构成 Dask DataFrame 的 pandas DataFrame 之间的“切割”点。要创建一个包含“[0, 100) [100, 200), (300, 500]”的 DataFrame，你可以编写 `df.set_index("NumEmployees", divisions=[0, 100, 200, 300, 500])`。类似地，对于日期范围，要支持长达 7 天的滚动窗口，从大流行开始到撰写本文时的示例如 示例 8-13 所示。

##### 示例 8-13\. 使用 set_index 的 Dask DataFrame 滚动窗口

```
divisions = pd.date_range(start="2021-01-01", end=datetime.today(), freq='7D').tolist()
partitioned_df_as_part_of_set_index = mini_sf_covid_df.set_index(
    'specimen_collection_date', divisions=divisions)
```

###### 警告

Dask，包括滚动时间窗口，假设你的分区索引是单调递增的^(9)。

到目前为止，你必须指定分区数量或特定的 divisions，但你可能想知道 Dask 是否能自己弄清楚。值得庆幸的是，Dask 的 `repartition` 函数能够根据目标大小选择 divisions。然而，这样做并非没有代价，因为 Dask 必须评估 DataFrame 以及重新分区本身。

##### 示例 8-14\. Dask DataFrame 自动分区

```
reparted = indexed.repartition(partition_size="20kb")
```

###### 警告

Dask 的 `set_index` 有一个类似的 `partition_size` 参数，但截至撰写本文时，它不起作用。

正如你在本章开头写入 DataFrame 时所看到的，每个分区都被赋予自己的文件，但有时这可能导致文件过大或过小。某些工具只能接受一个文件作为输入，因此你需要将所有内容重新分区到单个分区中。其他时候，数据存储系统针对特定文件大小进行了优化，例如 HDFS 的默认块大小为 128mb。好消息是你可以使用 `repartition` 或 `set_index` 来获得所需的输出结构。

## 尴尬并行操作

`map_partitions` 将一个函数应用于底层 pandas DataFrame 的每个分区，结果也是一个 pandas DataFrame。使用 `map_partitions` 实现的函数是尴尬并行的^(10)，因为它们不需要任何工作节点之间的数据传输。`map_partitions` 实现了 `map` 以及许多逐行操作。如果你想使用某个逐行操作但发现缺失，你可以自己实现它，如 示例 8-15 所示。

##### 示例 8-15\. Dask DataFrame fillna

```
def fillna(df):
    return df.fillna(value={"PostCode": "UNKNOWN"}).fillna(value=0)

new_df = df.map_partitions(fillna)
# 由于索引中可能存在 NA，因此清除分区/分割信息
new_df.clear_divisions()
```

你并不局限于像上面的例子那样调用 pandas 的内置函数。只要你的函数接受并返回一个 DataFrame，你几乎可以在 `map_partitions` 内部做任何你想做的事情。

完整的 pandas API 太长，无法在本章范围内涵盖，但如果一个函数可以逐行操作而无需了解前后的行，它可能已经使用 `map_partitions` 在 Dask DataFrame 中实现了。如果没有，你也可以使用 示例 8-15 中的模式自己实现它。

在 DataFrame 上使用 `map_partitions` 时，你可以更改每一行的任何内容，包括它所分区的键。如果你更改了分区键中的值，你必须要么使用 `clear_divisions()` 清除结果 DataFrame 上的分区信息，要么使用 `set_index` 指定正确的索引，你将在下一节中了解更多。

###### 警告

不正确的分区信息可能导致不正确的结果，而不仅仅是异常，因为 Dask 可能会错过相关数据。

## 处理多个 DataFrame

Pandas 和 Dask 有四个用于组合 DataFrame 的常用函数。其基础是 `concat` 函数，它允许在任何轴上连接 DataFrame。在 Dask 中连接 DataFrame 通常较慢，因为它涉及工作节点之间的通信。其他三个函数是 `join`、`merge` 和 `append`，它们都在 `concat` 之上实现了常见情况的特例，并且具有略微不同的性能考虑。在处理多个 DataFrame 时，拥有良好的 divisions/分区（就键选择和分区数量而言）会产生巨大的差异。

Dask 的 `join` 和 `merge` 函数接受大多数标准的 pandas 参数，以及一个额外的可选参数 `npartitions`。`npartitions` 指定目标输出分区数，但仅用于基于哈希的连接（你将在连接类型部分了解）。如果需要，它们都会自动重新分区你的输入 DataFrame。这很棒，因为你可能不知道分区情况，但由于重新分区可能很慢，当你不期望需要任何分区更改时，显式使用底层的 `concat` 函数可以帮助及早发现性能问题。Dask 的 `join` 只有在执行“左”或“外”连接类型时才一次接受两个以上的 DataFrame。

###### 提示

Dask 有特殊的逻辑来加速多 DataFrame 连接，因此在大多数情况下，与其执行 `a.join(b).join(c).join(d).join(e)`，不如执行 `a.join([b, c, d, e])` 会更有益。但是，如果你有一个小数据集要进行左连接，那么第一种语法可能更高效。




当你按行合并/`concat` DataFrame 时^(11)，性能取决于被合并 DataFrame 的分区是否“有序”。我们称一系列 DataFrame 的分区是有序的，如果所有分区都是已知的，并且前一个 DataFrame 的最高分区低于下一个 DataFrame 的最低分区。如果任何输入具有未知分区，Dask 将生成一个没有已知分区的输出。当所有分区都已知时，Dask 将基于行的连接视为仅元数据更改，并且不会执行任何混洗。这要求分区之间没有重叠。还有一个额外的`interleave_partitions`参数，它将基于行的组合的连接类型更改为没有输入分区限制的类型，并产生一个已知的分区器。

Dask 基于列的`concat`^(12)对其合并的 DataFrame 的分区/分区也有限制。Dask 版本的 concat 仅支持“内连接”或完全“外连接”，不支持“左连接”或“右连接”。基于列的连接要求所有输入都具有已知的分区器，并且也会产生一个具有已知分区的 DataFrame。拥有已知的分区器对于后续连接可能很有用。

###### 警告

Dask 的`concat`在按行操作时，不应在未知分区上调用，因为它很可能返回错误的结果。^(13)

### 多 DataFrame 内部机制

Dask 使用四种不同的技术/类型：`hash`、`broadcast`、`partitioned`和`stack_partitions`来合并 DataFrame，其性能差异很大。Dask 根据索引、分区和请求的连接类型（例如外连接/左连接/内连接）来选择技术。三种基于列的连接技术是哈希连接、广播连接和分区连接。当进行基于行的组合（例如`append`）时，Dask 有一种特殊的技术叫做`stack_partitions`，它特别快。理解每种技术的性能以及导致 Dask 选择哪种方法的条件非常重要。

**哈希连接**是 Dask 在没有其他连接技术适用时使用的默认方式。哈希连接涉及将所有输入 DataFrame 的数据混洗，以按目标键进行分区。哈希连接使用键的哈希值，这导致生成的 DataFrame 没有任何特定顺序。因此，哈希连接的结果没有任何已知的分区。

**广播连接**非常适合将大型 DataFrame 与小型 DataFrame 连接。在广播连接中，Dask 获取较小的 DataFrame 并将其分发给所有工作节点。这意味着较小的 DataFrame 必须能够放入内存中。要告诉 Dask 某个 DataFrame 是广播的良好候选者，你需要确保它全部存储在一个分区中，例如调用`repartition(npartitions=1)`。

**分区连接**发生在沿索引合并 DataFrame 时，其中所有 DataFrame 的分区/分区都是已知的。由于输入分区是已知的，Dask 能够对齐涉及的 DataFrame 之间的分区，从而减少数据传输，因为每个输出分区具有比完整输入集更小的子集。

由于分区连接和广播连接更快，因此值得做一些工作来帮助 Dask。例如，连接几个具有已知且对齐分区的 DataFrame 和一个未对齐的 DataFrame，将导致昂贵的哈希连接。相反，尝试设置剩余 DataFrame 的索引和分区，或者先连接较便宜的 DataFrame，然后再执行昂贵的连接。

`stack_partitions`与其他所有技术都不同，因为它不涉及任何数据移动。相反，生成的 DataFrame 分区列表是输入 DataFrame 上游分区的并集。Dask 对大多数基于行的组合使用`stack_partitions`，除非所有输入 DataFrame 的分区都是已知的且未按顺序排列，并且你要求 Dask 使用`interleave_partitions`。`stack_partitions`仅在输入分区已知且有序时才能在其输出中提供已知分区。如果所有分区都是已知的但未按顺序排列，并且你设置了`interleave_partitions`，Dask 将改用分区连接。虽然这种方法相对开销较小，但并非免费，并且可能导致分区数量过多，最终你可能需要重新分区。

### 缺失的功能

并非所有多 DataFrame 操作都已实现，例如`compare`，这引出了下一节关于 Dask DataFrame 限制的内容。

## 不可用的功能

Dask 的 DataFrame 实现了 pandas DataFrame API 的大部分，但不是全部。由于开发时间的原因，pandas API 的某些部分在 Dask 中未实现，而其他部分则是为了避免暴露意外缓慢的 API。

有时 API 只是缺少一些小部分，因为 pandas 和 Dask 都在积极开发中。一个例子是来自[待添加链接]的`split`函数。在本地 pandas 中，你本可以调用`split(expand=true)`，而不是执行`split().explode()`。其中一些可能是你可以参与并[为 Dask 项目做出贡献的好地方](https://github.com/dask/dask/contribute)。

有些库的并行化效果不如其他库。在这些情况下，一种常见的方法是尝试过滤或聚合数据，使其足以在本地表示，然后将本地库应用于数据。例如，在绘图时，通常会预先聚合计数或随机抽样，然后绘制结果。

虽然大部分 Pandas DataFrame API 可以开箱即用，但在切换到 Dask DataFrame 之前，确保你有良好的测试覆盖以捕获其不适用的情况非常重要。

## 什么情况下更慢

通常，使用 Dask DataFrame 会提高性能，但并非总是如此。一般来说，较小的数据集在本地 pandas 中性能更好。如前所述，任何涉及混洗的操作在分布式系统中通常比在本地系统中慢。迭代算法也可能产生大型操作图，与传统的贪婪评估相比，在 Dask 中评估速度较慢。

有些问题通常不适合数据并行计算。例如，写入具有单个锁的数据存储，如果有更多并行写入者，会增加锁争用，可能使其比单线程写入更慢。在这些情况下，你有时可以重新分区数据或写入单个分区以避免锁争用。

## 处理递归算法

Dask 的惰性评估由其谱系图驱动，通常是有益的，允许它自动组合步骤。然而，当图变得太大时，Dask 可能难以管理它，这通常表现为驱动程序进程或笔记本运行缓慢，有时会出现内存不足异常。幸运的是，你可以通过将 DataFrame 写出并重新读入来解决这个问题。通常，Parquet 是执行此操作的最佳格式，因为它空间效率高且自描述，因此不需要模式推断。

## 其他函数有何不同

出于性能原因，Dask DataFrame 的某些部分的行为与本地 DataFrame 略有不同。

`reset_index`

索引将在每个分区从零开始重新计数。

`kurtosis`

不过滤 NaN 值，使用 scipy 的默认值。

`concat`

不是强制转换类别类型，而是将每个类别类型扩展为其连接的所有类别的并集。

`sort_values`

Dask 仅支持单列排序。

当同时连接两个以上的 DataFrame 时，连接类型必须是外连接或左连接之一。

###### 提示




如果你有兴趣深入探索 Dask，目前有几本专注于 Dask 的书籍正在积极编写中，其中包括 Holden Karau 和 Mika Kimmins 合著的《Scaling Python with Dask》，本章关于数据帧的大部分内容便基于此书。

> **警告**
> 与 Ray 不同，Dask 通常是惰性求值的，这意味着它不会在被迫之前计算数据。这可能会使调试变得具有挑战性，因为错误可能出现在距离其根本原因好几行代码之外的地方。

## 类似 Pandas 的数据帧与 Modin

[Modin](https://modin.readthedocs.io/en/stable/) 与 Dask DataFrame 类似，旨在很大程度上作为 pandas DataFrame 的插件替代品。Modin DataFrames 的总体性能与 Dask DataFrames 相似，但有一些注意事项。Modin 对内部机制的控制较少，这可能会限制某些应用程序的性能。由于 Modin 和 Dask DataFrame 足够相似，我们在此不再赘述，只说明如果 Dask 不能满足你的需求，它是另一个选择。

由于 Ray 上的 Modin 与 Dask DataFrame 非常相似，我们决定跳过重复 Ray 上的 Dask 示例，因为它们不会有实质性变化。

## 使用 Spark 处理大数据

如果你正在使用现有的“大数据”基础设施，如 Hive、Iceberg、HBase 或类似系统，Spark 是一个绝佳的选择。Spark 拥有过滤器下推等优化，可以显著提高性能。Spark 拥有更传统的“大数据”数据帧接口。Spark 的优势在于其所属的数据生态系统。作为一个基于 Java 的工具，带有 Python API，Spark 可以接入许多传统的“大数据”生态系统。Spark 支持最广泛的格式和文件系统，使其成为许多管道初始阶段的绝佳选择。虽然 Spark 持续添加更多类似 pandas 的功能，但其数据帧最初更多地受到 SQL 设计的启发。有多种学习 Spark 的途径，包括一些 O'Reilly 书籍，如《Learning Spark》、《High Performance Spark》和《Spark: The Definitive Guide》。

> **警告**
> 与 Ray 不同，Spark 通常是惰性求值的，这意味着它不会在被迫之前计算数据。这可能会使调试变得具有挑战性，因为错误可能出现在距离其根本原因好几行代码之外的地方。

## 使用本地工具

有些工具不太适合分布式操作。幸运的是，只要你的数据集被过滤得足够小，你就可以将你的数据集转换为各种本地进程内格式。如果整个数据集可以放入内存，`to_pandas` 和 `to_arrow` 是将数据集转换为本地对象的最简单方法。对于较大的对象，其中每个分区可能适合内存但整个数据集可能不适合，`iter_batches` 函数将为你提供一个生成器/迭代器，你可以一次消费一个分区。`iter_batches` 接受一个 `batch_format` 参数，用于在 `pandas` 或 `pyarrow` 之间切换。如果可能，`pyarrow` 通常比 `pandas` 更高效。

# 内置的 Ray DataSet 操作

除了允许你在不同工具之间移动数据外，Ray 还有一些内置操作。Ray Datasets 不试图匹配任何特定的现有 API，而是暴露基本构建块，你可以在现有库不满足需求时使用它们。

Ray 的 DataSet 支持许多基本数据操作。Ray Datasets 不旨在暴露类似 pandas 的 API，而是专注于提供可构建的基础原语。数据集 API 受函数式编程启发，并包含面向分区的函数。Ray 最近还添加了 groupBys 和聚合操作。

大多数 DataSet 操作的核心构建块是 `map_batches`。默认情况下，`map_batches` 在构成数据集的块/批次上执行你提供的函数，并使用结果创建一个新的数据集。`map_batches` 用于实现 `filter`、`flat_map` 和 `map`。你可以通过查看重写为直接使用 `map_batches` 并删除任何只出现一次的单词的 wordcount 示例来了解 `map_batches` 的灵活性。

##### 示例 8-16. 使用 Map Batches 的 Ray Wordcount

```python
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

`map_batches` 接受多个参数来定制其行为。对于有状态操作，你可以将 `compute` 策略从其默认的 `tasks` 更改为 `actors`。前面的示例使用了默认格式，即 Ray 的内部格式，但你也可以将数据转换为 `pandas` 或 `pyarrow`。你可以在示例 8-17 中看到这一点，其中我们让 Ray 将数据转换为 pandas。

##### 示例 8-17. 使用 pandas 的 Ray map_batches 更新列

```python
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

> **提示**
> 你返回的结果必须是列表、`pandas` 或 `pyarrow`，并且不需要与你接收的类型相同。

Ray Datasets 没有内置的方式来指定要安装的额外库。你可以使用 `map_batches` 结合一个任务来完成此操作，如[待补充链接]所示，我们在其中安装了额外的库来解析 HTML。

##### 示例 8-18. 使用额外库的 Ray map_batches

```python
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

# Exercise to the reader: generalize the above patterns - note the flatten magic difference

urls = ray.data.from_items(["http://www.holdenkarau.com", "http://www.google.com"])

pages = urls.map(fetch)

page_text = pages.map_batches(extract_text_for_batch)
words = page_text.map_batches(tokenize_batch)
word_count = words.groupby(lambda x: x).count()
word_count.show()
```

对于需要 shuffle 的操作，Ray 有一个 `GroupedDataset`，其行为略有不同。与 DataSet API 的其余部分不同，`groupby` 在 Ray 中是惰性求值的。`groupby` 接受一个列名或函数，其中具有相同值的记录将被聚合在一起。一旦你有了 `GroupedDataset`，你就可以将多个聚合传递给 `aggregate` 函数。Ray 的 `AggregateFn` 类在概念上类似于 Dask 的 `Aggregation` 类，但按行操作。由于它按行操作，你需要为发现新键值时提供一个 `init` 函数。你提供 `accumulate` 来添加每个新元素，而不是为每个新块提供 `chunk`。你仍然提供一个合并聚合器的方法，称为 `merge` 而不是 `agg`，两者都有相同的可选 `finalize`。为了理解区别，我们在示例 8-19 中将 Dask 加权平均示例重写为 Ray 版本。



##### 示例 8-19. Ray 加权平均聚合

```python
def init_func(key):
    # 第一个元素是加权总和，第二个是权重
    return [0, 0]

def accumulate_func(accumulated, row):
    return [
        accumulated[0] + (float(row["EmployerSize"]) * float(row["DiffMeanHourlyPercent"])),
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
    accumulate_row=accumulate_func, # 以前是 accumulate
    # 有一个更高性能的选项叫做 accumulate_block，用于向量化操作
    finalize=finalize)
aggregated = ds_with_median.groupby("PostCode").aggregate(weighted_mean)
```

###### 注意

全数据集聚合使用 `None` 实现，因为此时所有记录都具有相同的键。

Ray 的并行控制不像 Dask 的索引或 Spark 的分区那样灵活。你可以控制目标分区数量——但无法控制数据的分布方式。

###### 注意

Ray 目前未利用“已知分区”概念来最小化数据混洗。

# Ray 数据集的实现方式

Ray 数据集是使用你在前面章节中接触过的工具构建的。Ray 将每个 `DataSet` 拆分为多个更小的组件。这些更小的组件在 Ray 代码中同时被称为块和分区。每个分区包含一个 Arrow `DataSet`，代表整个 Ray `DataSet` 的一个切片。由于 Arrow 不支持 Ray 的所有类型，如果存在不支持的类型，每个分区还会包含一个不支持类型的列表。

每个数据集内部的数据存储在标准的 Ray 对象存储中。每个分区作为单独的对象存储，因为 Ray 无法拆分单个对象。这也意味着你可以将底层的 Ray 对象用作 Ray 远程函数和 Actor 的参数。`Dataset` 包含对这些对象的引用以及模式信息。

###### 提示

由于 `Dataset` 包含模式信息，加载数据集时会在第一个分区上阻塞，以便确定模式信息。其余分区会以非阻塞方式急切加载，就像 Ray 的其他操作一样。

与 Ray 的其他部分保持一致，数据集是不可变的。当你想对数据集执行操作时，需要应用转换，如 `filter`、`join` 或 `map`，Ray 会返回一个包含结果的新 `DataSet`。

Ray 数据集可以使用任务（即远程函数）或 Actor 来处理转换。一些构建在 Ray 数据集之上的库（如 Modin）依赖于使用 Actor 处理，以便实现涉及状态的特定机器学习任务。

# 结论

Ray 在工具间透明处理数据移动的能力，使其成为构建端到端机器学习流水线的绝佳选择，相比传统技术中工具间更高的通信障碍。两个独立的框架 Modin 和 Dask 都在 Ray 数据集之上提供了“类似 pandas”的体验，使得扩展现有数据科学工作流变得简单。Ray 上的 Spark（称为 Ray DP）为那些在拥有现有大数据工具的组织中工作的人员提供了简单的集成路径。在本章中，你学习了如何使用 Ray 有效处理数据以支持你的机器学习和其他需求。在下一章中，你将学习如何使用 Ray 来驱动机器学习。

^(1) 类似于枚举

^(2) 注意：这就像福特经销商推荐福特，所以这里的建议请酌情参考。

^(3) 在 Dask 中，使用多线程的原生代码操作可以避免此问题，但细节超出了本书范围。

^(4) 有时也称为前瞻

^(5) 有时也称为回溯

^(6) 或者很可能导致内存不足异常。

^(7) 存在用于精确分位数的替代算法，这些算法依赖于更多的混洗来减少空间开销。

^(8) 键倾斜可能使已知分区器无法实现。

^(9) 严格递增且无重复值（例如，1,4,7 是单调递增的，但 1,4,4,7 不是）。

^(10) 尴尬并行问题是指分布式计算和通信开销较低的问题。参见 [*https://en.wikipedia.org/wiki/Embarrassingly_parallel*](https://en.wikipedia.org/wiki/Embarrassingly_parallel)。

^(11) 类似于 SQL UNION

^(12) 类似于 SQL JOIN

^(13) 当没有索引存在时，Dask 假设索引是对齐的。

# 关于作者

**Holden Karau** 是一位酷儿跨性别加拿大人，Apache Spark 提交者，Apache 软件基金会成员，以及活跃的开源贡献者。作为软件工程师，她曾在 Apple、Google、IBM、Alpine、Databricks、Foursquare 和 Amazon 从事各种分布式计算、搜索和分类问题的工作。她毕业于滑铁卢大学，获得计算机科学数学学士学位。在软件之外，她喜欢玩火、焊接、骑踏板车、吃肉汁奶酪薯条和跳舞。

**Boris Lublinsky** 是 IBM Discovery Accelerator 平台的首席架构师，专注于 Kubernetes、无服务器、工作流和复杂系统设计。Boris 拥有超过 30 年的企业架构和软件开发经验。他是 *Applied SOA* (Wiley)、*Professional Hadoop Solutions* (Wiley)、[*Serving Machine Learning Models*](https://learning.oreilly.com/library/view/serving-machine-learning/9781492024095) (O’Reilly) 和 [*Kubeflow for Machine Learning*](https://learning.oreilly.com/library/view/kubeflow-for-machine/9781492050117) (O’Reilly) 的合著者。他也是多个开源项目的贡献者。Boris 是众多行业会议的常客演讲者，并且是几个芝加哥用户组的联合创始人。
