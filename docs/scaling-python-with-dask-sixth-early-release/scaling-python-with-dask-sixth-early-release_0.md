 
 ![](img/cover.png)

![](img/cover.png)

# 使用 Dask 扩展 Python

作者：Holden Karau 和 Mika Kimmins

版权所有 © 2023 Holden Karau 和 Mika Kimmins。保留所有权利。

在美国印刷出版。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数图书还提供在线版本（[`oreilly.com`](http://oreilly.com)）。更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 `corporate@oreilly.com`。

* 策划编辑：Nicole Butterfield
* 开发编辑：Virginia Wilson
* 生产编辑：Gregory Hyman
* 版式设计：David Futato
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

详见 [`oreilly.com/catalog/errata.csp?isbn=9781098119874`](http://oreilly.com/catalog/errata.csp?isbn=9781098119874) 了解发布详情。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Scaling Python with Dask*、封面图片以及相关商业外观均为 O'Reilly Media, Inc. 的商标。

本作品中表达的观点属于作者，不代表出版商的观点。虽然出版商和作者已本着善意努力确保本作品中包含的信息和说明准确无误，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本作品而造成的损害。使用本作品中包含的信息和说明的风险由您自行承担。如果本作品包含或描述的任何代码示例或其他技术受开源许可证或他人的知识产权约束，您有责任确保您的使用符合此类许可证和/或权利。

978-1-098-11987-4

# 第 1 章. Dask 是什么？

Dask 是一个用于 Python 并行计算计算的框架，可从单台机器的多核扩展到拥有数千台机器的数据中心。它既有底层任务 API，也有更高级的数据导向 API。底层任务 API 为 Dask 与各种 Python 库的集成提供支持。拥有公开 API 使得围绕 Dask 的各种用例工具生态系统得以发展。

Continuum Analytics，现称为 Anaconda Inc，发起了开源的 DARPA 资助的 [BLAZE 项目](https://blaze.readthedocs.io/en/latest/index.xhtml)，该项目已演变为 Dask。Continuum 参与开发了许多 Python 数据分析领域的基本库，甚至包括会议。Dask 仍然是一个开源项目，其大部分开发工作现在由 [Coiled](https://coiled.io/) 支持。

Dask 在分布式计算生态系统中是独一无二的，因为它集成了流行的数据科学、并行和科学计算库。Dask 对不同库的集成使开发人员能够在规模上重用他们现有的大部分知识。您还可以经常以最小的更改重用部分代码。

## 为什么需要 Dask？

Dask 简化了用 Python 编写的分析和机器学习代码的扩展，使您能够处理更大、更 data 和更复杂的问题。Dask 旨在填补现有工具（如 `pandas` DataFrames 或 sci-kit 机器学习管道）开始变得太慢（或无法成功）的空间。虽然"大数据"这个词现在可能不如几年前那么流行，但问题的数据规模并没有变小，计算和模型的复杂性也没有变得更简单。Dask 允许您主要使用您习惯的现有接口（如 `pandas` 和 `multiprocessing`），同时超越单核甚至单台机器的规模。

> **注意**
> 
> 另一方面，如果您的所有数据都能放入笔记本电脑的内存中，并且您可以在有机会冲泡一杯您最喜欢的热饮之前完成分析，那么您可能还不需要 Dask。

## Dask 在生态系统中处于什么位置？

Dask 为多个传统上独立的工具提供可扩展性。它最常用于扩展 Python 数据库，如 `pandas` 和 `NumPy`。Dask 扩展了现有的扩展工具，如 `multiprocessing`，使它们能够超越当前单台机器的限制，扩展到多核和多机器。

![ecosystemfig](img/ecosystemfig.png)

> **图 1-1.** 生态系统演变的快速一览

从抽象的角度来看，Dask 位于机器和集群管理工具之上，使您能够专注于 Python 代码，而不是机器间通信的复杂性。

![layout](img/layout.png)

> **图 1-2.** 生态系统的另一种视角

如果一个问题的限制因素不是数据量，而是我们对数据进行的处理，我们就说这个问题是"计算密集型"的。内存密集型问题是指计算不是限制因素，而是将所有数据存储在内存中的能力成为限制因素的问题。有些问题可能同时表现出"计算密集型"和"内存密集型"的特征，大型深度学习问题通常就是这种情况。

多核（想想多线程）处理可以帮助解决"计算密集型"问题（达到机器核心数量的上限）。一般来说，多核处理无法帮助解决内存密集型问题，因为所有 CPU 对内存的访问都是相似的脚注：[非均匀内存访问（NUMA）系统除外。

加速处理，如专用指令集或专用硬件如张量处理单元或图形处理单元，通常只对计算密集型问题有用。有时使用加速处理可能会引入内存限制问题，因为加速计算可用的内存量可能小于"主"系统内存。

多机器处理对这两类问题都很重要，即"计算密集型"和"内存密集型"问题。由于机器中能够（负担得起）获得的核心数量是有限的，即使某个问题在某些规模上"只是"计算密集型的，您也需要考虑多机器处理。更常见的是，内存密集型问题非常适合多机器扩展，因为 Dask 通常可以将数据拆分到不同的机器之间。

Dask 同时具备多核和多机器扩展能力，使您能够按照最适合的方式扩展您的 Python 代码。

Dask 的强大之处很大程度上来自于构建在其之上的工具和库，它们适应数据处理生态系统的各个部分（如 BlazingSQL）。您的背景和兴趣自然会塑造您最初如何看待 Dask，因此在以下小节中，我将简要讨论如何使用 Dask 解决不同类型的问题，以及它与一些现有工具的比较。

### 大数据

与许多替代方案相比，Dask 具有更好的 Python 库集成和更低的任务开销。Apache Spark（及其 Python 伴侣 PySpark）是最受欢迎的大数据工具之一。现有的大数据工具，如 PySpark，拥有更多的数据源和优化器（如谓词下推），但每个任务的开销更高。Dask 的低开销主要是因为 Python 大数据生态系统的其余部分主要构建在 Java 虚拟机（JVM）之上。这些工具具有查询优化器等高级功能，但代价是在 JVM 和 Python 之间复制数据。


 
与许多其他传统大数据工具（如`Spark`、`Hadoop`等）不同，`Dask`将本地模式视为一等公民。传统大数据生态系统侧重于将本地模式用于测试，但`Dask`更关注在单节点上运行时的良好性能。

另一个显著的文化差异来自打包方式，许多"大数据"项目将所有内容打包在一起（例如，`Spark SQL`、`Spark Kubernetes`等一起发布）。`Dask`采取更模块化的方法，其组件遵循各自的开发和发布节奏。`Dask`的方式可以更快地迭代，代价是库之间偶尔会出现不兼容。

## 数据科学

数据科学生态系统中最流行的 Python 库之一是`pandas`。Apache `Spark`（及其 Python 伴侣`PySpark`）也是分布式数据科学中最流行的工具之一。它同时支持 Python 和 JVM 语言。`Spark`对 DataFrames 的首次尝试更接近 SQL，而非你可能认为的 DataFrames。虽然`Spark`已通过[Koalas 项目](https://koalas.readthedocs.io/en/latest/)开始集成`pandas`支持，但在我看来，`Dask`对数据科学库 API 的支持是最好的之一。¹ 除了`pandas`的 API 外，`Dask`还致力于扩展`NumPy`、`scikit-learn`和其他数据科学工具。

> **注意**
>
> `Dask`可以扩展以支持`NumPy`和`pandas`之外的数据类型，GPU 支持就是通过[cuDF](https://github.com/rapidsai/cudf)实现的。

## 从并行到分布式 Python

并行 Python 涵盖了从`multiprocessing`到`Celery`的广泛工具。² `Dask`使您能够指定任意的依赖关系图并并行执行它们。在底层，这种执行可以由单台机器（使用线程或进程）支持，也可以分布在多个工作节点上。

> **注意**
>
> 许多大数据工具都有类似的低级任务 API，但它们是内部的，不对外暴露供我们使用，也没有针对故障进行保护。

## Dask 社区库

`Dask`的真正威力来自围绕它构建的生态系统。不同的库构建在`Dask`之上，使您能够在同一框架中使用多种工具。这些社区库之所以强大，部分原因在于低级和高级 API 的组合，这些 API 不仅限于第一方开发。

### 加速 Python

您可以通过几种不同的方式加速 Python，从代码生成（如`Numba`）到针对特殊硬件的库，如 NVidia 的`CUDA`（以及`cuDF`等包装器）、AMD 的`ROCm`和 Intel 的`MKL`库。

`Dask`本身不是用于加速 Python 的库，但您可以将其与加速 Python 工具结合使用。为了便于使用，一些社区项目将加速工具与`Dask`集成，如`cuDF`和`dask-cuda`。在使用加速 Python 工具与`Dask`时，您需要小心构建代码结构以避免序列化错误（参见[链接待补充]）。

### SQL 引擎

`Dask`本身没有 SQL 引擎；然而，[FugueSQL](https://fugue-tutorials.readthedocs.io/tutorials/fugue_sql/index.xhtml)、[dask-sql](https://dask-sql.readthedocs.io/en/latest/)和[BlazingSQL](https://github.com/BlazingDB/blazingsql)使用`Dask`来提供分布式 SQL 引擎。`dask-sql`使用流行的 Apache `Calcite`项目，该项目为许多其他 SQL 引擎提供支持。`BlazingSQL`将`Dask` DataFrames 扩展为支持 GPU 操作的 DataFrames。`cuDF` DataFrames 具有稍有不同的表示形式。Apache `Arrow`使得`Dask` DataFrame 与`cuDF`之间的转换变得简单直接。

> **提示**
>
> `dask-sql`可以从`Dask`无法读取的 Hadoop 生态系统部分读取数据（例如`Hive`）。

### 工作流调度

如上所述，您可以在`Dask`中指定任意图，如果您愿意，也可以使用`Dask`本身编写工作流。您可以调用系统命令并解析其结果，但仅仅因为您能做某事并不意味着它会是有趣或简单的。

大数据生态系统中工作流调度的家喻户晓的名字³是 Apache `Airflow`。虽然`Airflow`拥有出色的操作符集合，可以轻松表达复杂的任务类型，但它以难以扩展而臭名昭著。⁴ `Dask`可用于运行[Airflow 任务](https://airflow.apache.org/docs/apache-airflow/1.10.1/howto/executor/use-dask.xhtml)。或者，它可以用作其他任务调度系统（如[Prefect](https://github.com/prefecthq/prefect)）的后端。`Prefect`旨在为`Dask`带来类似`Airflow`的功能，并拥有庞大的预定义任务库。由于`prefect`从一开始就使用`Dask`作为执行后端，它比`Airflow`在`Dask`上的集成更紧密、开销更低。

> **注意**
>
> 很少有工具覆盖所有相同的领域，最相似的工具是`Ray`。`Dask`和`Ray`都暴露 Python API，并在需要时提供底层扩展。有一个[GitHub issue](https://github.com/ray-project/ray/issues/642)，两个系统的创建者在其中比较了它们的异同。从系统角度来看，`Ray`和`Dask`之间最大的区别在于状态处理、容错能力以及集中式与分布式调度。`Ray`在 C++中实现了更多逻辑，这可以带来性能优势，但也更难阅读。从用户角度来看，`Dask`更侧重于数据科学，而`Ray`强调分布式状态和 actor 支持。`Dask`可以使用`Ray`作为调度后端。⁵

## Dask 不是什么

虽然`Dask`功能众多，但它不是您在代码上挥一挥就能让它变快的魔杖。在某些地方，`Dask`有很大程度上兼容的即插即用 API，但误用它们可能导致执行速度变慢。`Dask`不是代码重写或 JIT 工具，相反，`Dask`允许您将这些工具扩展到集群上运行。`Dask`专注于 Python，可能不是扩展与 Python 集成不紧密的语言（如`Go`）的正确工具。`Dask`没有内置的目录支持（例如`Hive`或`Iceberg`），因此从存储在其中的表读取和写入数据可能会带来挑战。

# 结论

`Dask`是扩展分析 Python 代码的可能选择之一。它涵盖了各种部署选项（从单台计算机上的多个核心到数据中心）。与许多类似领域的工具相比，`Dask`采取模块化方法，这意味着花时间了解其周围的生态系统和库至关重要。扩展软件的正确选择取决于您的代码、生态系统、数据消费者和项目的数据源。我希望我已经说服您值得花点时间尝试一下`Dask`，这将在下一章中进行。

¹ 当然观点各异，例如[`tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c`](https://tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c) 对比 [`databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.xhtml`](https://databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.xhtml) 对比 [`coiled.io/blog/dask-as-a-spark-replacement/`](https://coiled.io/blog/dask-as-a-spark-replacement/)。

² `Celery`通常用于后台作业管理，是一个异步任务队列，也可以拆分和分发工作，但比`Dask`更低级，没有`Dask`那样的高级便利性。

³ 假设是一个相当极客的家庭。


 
 ^(4) 每小时一千个任务需要大量的调优和人工干预；参见[*https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec*](https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec)

^(5) 或者换个角度，Ray 能够使用 Dask 来提供数据科学功能。

# 第 2 章 Dask 入门

我很高兴你决定通过尝试来探索 Dask 是否适合你。在本章中，我们将重点介绍如何在本地模式下开始使用 Dask。利用这个模式，我们将探索一些更直接的并行计算任务（包括大家最喜欢的，词频统计 :p）。

## 本地安装 Dask

本地安装 Dask 相当简单。如果你想开始在多台机器上运行，通常从 conda 环境（或 virtualenv）开始会更容易。这让你可以通过运行`pip freeze`来弄清楚你依赖哪些包，以便在需要扩展时确保它们都在所有工作节点上。

虽然你可以直接`pip install -U dask`，但我更喜欢使用 conda 环境，因为这样可以更容易地匹配集群上的 Python 版本，从而让我能够直接将本地机器连接到集群。^(1) 如果你的机器上没有 conda，[Miniforge](https://github.com/conda-forge/miniforge/releases)是一个在多个平台上快速安装 conda 的好方法。在新的 conda 环境中安装 Dask 如示例 2-1 所示。

##### 示例 2-1. 在新的 conda 环境中安装 Dask

```
conda create -n dask python=3.8.6  mamba -y
conda activate dask
mamba install --yes python==3.8.6 cytoolz dask==2021.7.0 numpy pandas==1.3.0 beautifulsoup4 requests
```

###### 注意

你不一定非要在本地安装 Dask，尽管你可能想要这样做。有一个[binderhub Dask 示例](https://mybinder.org/v2/gh/dask/dask-examples/main?urlpath=lab)，以及分布式选项，包括[Dask 的创建者们提供的](https://cloud.coiled.io/)，你可以用来运行 Dask，还有其他提供商如[Saturncloud](https://saturncloud.io/)。话虽如此，我还是建议你在本地安装 Dask，即使你最终使用这些服务。

## Hello World

现在你已经本地安装了 Dask，是时候尝试通过各种 API 提供的"Hello World"版本了。启动 Dask 有很多不同的选项。目前，你应该使用`LocalCluster`，如示例 2-2 所示。

##### 示例 2-2. 使用 LocalCluster 启动 Dask

```
import dask
from dask.distributed import Client
client = Client() # 这里我们可以指定集群，默认为本地模式
```

### 任务 Hello World

Dask 的核心构建块之一是`dask.delayed`，它允许你以并行且可选分布式的方式运行函数。当你用`dask.delayed`包装一个函数并用`dask.submit`调用它时，你会得到一个"delayed"对象，代表期望的计算。Dask 是惰性的，所以在需要之前它不会开始计算延迟的函数。当你用`dask.delayed`包装一个函数并用`dask.submit`调用它时（而不是直接在延迟值上调用`dask.compute`），得到的任务被称为"future"。你可以使用`dask.compute`来获取这个（或多个）延迟对象或 future 的值。

#### 睡眠任务

虽然是人造的，但一个简单的方法是编写一个故意放慢的函数，比如调用`slow_task`的`sleep`。然后你可以通过在有和没有`dask.delayed`的情况下将函数映射到几个元素上来比较 Dask 的性能，如下所示：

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
fast_time = timeit.timeit(lambda: list(dask.compute(*slowish_result)), number=1)
print("In sequence {}, in parallel {}".format(slow_time, fast_time))
```

当我运行上面的示例时，我得到`In sequence 20.01662155520171, in parallel 6.259156636893749`，这表明 Dask 可以并行运行一些任务，但不是全部。^(2)

#### 嵌套任务

`dask.delayed`的一个巧妙之处是，你可以在其他任务内部启动任务。^(3) 一个简单直接的现实世界例子是网络爬虫，当你访问一个网页时，你想获取该页面上的所有链接。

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

### 分布式集合

除了底层任务 API 之外，Dask 还有分布式集合。这些集合使你能够处理太大而无法放入单台机器的数据，并自然地在其上进行分布式工作。Dask 有一个无序集合称为"bag"，还有一个有序集合称为"array"。Dask array 旨在实现部分`ndarray`接口，而 bag 更侧重于函数式编程（例如，像`map`和`filter`这样的操作）。你可以从文件加载 Dask 集合，获取本地集合并将其分布式化，或者获取`dask.delayed`任务的结果并将其转换为集合。

在分布式集合中，Dask 使用分区来分割数据。分区用于降低与操作单个行相比的调度成本，这在"分区/分块集合"中有更详细的介绍。

## Dask 数组

Dask 数组允许你超越单台计算机的内存甚至磁盘容量。许多标准的 numpy 操作都是开箱即用的，包括`average`和`standard deviation`等聚合操作。Dask Array 中的`from_array`函数将本地类数组集合转换为分布式集合。示例 2-3 展示了如何从本地数组创建分布式数组，然后计算平均值。

##### 示例 2-3. 创建分布式数组并计算平均值

```
import dask.array as da
distributed_array = /*da.from_array(list(range(0, 1000)))
avg = dask.compute(da.average(distributed_array))
```

与所有分布式集合一样，在 Dask 数组上昂贵的操作与在本地数组上昂贵的操作不同。在下一章中，你将了解更多关于 Dask 数组是如何实现的，并希望能更好地理解它们的性能。


 
从本地集合创建分布式集合有一个限制，即初始集合必须能够容纳在单台计算机上。你可能会问自己"何必多此一举？"，但其实仍然有几个好处。其中包括并行操作、将较小的集合与较大的集合进行连接，以及从小变大的集合，比如网络爬虫。我将在后面的章节中介绍如何将更大的集合加载到 Dask 中。

## Dask Bag 与词频统计

Dask Bag 比 Dask Array 实现了更多的函数式编程接口。大数据的"Hello World"是词频统计，这用函数式编程接口更容易实现。由于你已经编写了爬虫函数，你可以使用 `from_delayed` 函数将其输出转换为 Dask bag，如示例 2-4 所示。

### 示例 2-4. 将爬虫函数的输出转换为 Dask bag

```
import dask.bag as db
githubs = ["https://github.com/scalingpythonml/scalingpythonml", "https://github.com/dask/distributed"]
initial_bag = db.from_delayed(map(crawl, githubs))
```

现在你已经有了一个 Dask bag 集合，可以在其上构建大家最喜欢的"词频统计"示例。第一步是将文本 bag 转换为单词 bag，你可以使用 `map` 来实现（示例 2-5）。一旦有了单词 bag，你可以使用 Dask 内置的 `frequency` 方法（示例 2-6），或者使用函数式转换编写自己的 `frequency` 方法（示例 2-7）。

### 示例 2-5. 将文本 bag 转换为单词 bag

```
words_bag = initial_bag.map(lambda url_contents: url_contents[1].split(" ")).flatten()
```

### 示例 2-6. Dask 内置的 `frequency` 方法

```
dask.compute(words_bag.frequencies())
```

### 示例 2-7. 使用函数式转换编写自定义的 `frequency` 方法

```
def make_word_tuple(w):
    return (w, 1)

def get_word(word_count):
    return word_count[0]

def sum_word_counts(wc1, wc2):
    return (wc1[0], wc1[1] + wc2[1])

word_count = words_bag.map(make_word_tuple).foldby(get_word, sum_word_counts)
```

在 Dask bag 上，`foldby`、`frequency` 和许多其他归约操作返回单分区的 bag，这意味着归约后的数据需要能容纳在单台计算机上。Dask DataFrame 以不同的方式处理归约，没有同样的限制。

## Dask DataFrame（Pandas / 人们希望大数据应有的样子）

Pandas 是最受欢迎的 Python 数据库之一，而 Dask 有一个 DataFrame 库，实现了大部分 pandas API。得益于 Python 的鸭子类型，你通常可以用 Dask 的分布式 DataFrame 库替代 pandas。但并非所有 API 都能完全以相同的方式工作，有些部分尚未实现，因此请确保你有良好的测试覆盖。

> **警告**
> 
> 你对 pandas 中什么慢什么快的直觉并不能直接套用。我们将在[链接待补充]中进一步探讨这一点。

为了说明如何使用 Dask DataFrame，我们将重新制作上一节中的词频统计示例，使用 Dask 的 DataFrame。与 Dask 的其他集合一样，你可以从本地集合、future 或分布式文件创建 Dask DataFrame。由于你已经编写了爬虫函数，你可以像之前一样，使用示例 2-4 中的 `from_delayed` 函数将其输出转换为 Dask bag。你可以使用 pandas API（如 `explode` 和 `value_counts`）来替代 `map` 和 `foldby`，如示例 2-8 所示。

### 示例 2-8. DataFrame 词频统计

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

在本章中，你在本地机器上运行了 Dask，并浏览了 Dask 不同内置库的大部分"Hello World"（或入门）示例。后续章节将更详细地深入介绍这些不同的工具。

既然你已经在本地机器上运行了 Dask，如果你愿意，可以跳到[链接待补充]查看不同的部署机制。在大多数情况下，你可以在本地模式下运行示例，尽管有时会稍慢或规模较小。然而，下一章将探讨 Dask 的核心概念，而且其中一个（可选的）即将出现的示例既强调了 Dask 在多台机器上运行的优势，通常在集群上也更容易探索。如果你没有可用的集群，你可以使用 [MicroK8s](https://microk8s.io/) 等工具来设置一个模拟集群。

^(1) 以这种方式部署 Dask 应用程序存在缺点，如[链接待补充]中所讨论的，但它可以是一种出色的调试技术。

^(2) 当我在集群上运行此操作时，性能更差，因为与较小的延迟相比，将任务分发到远程计算机会产生开销。

^(3) 如果你来自 Apache Spark，这非常不同，因为只有驱动节点/头节点才能启动任务。

# 第 3 章. 了解 Dask 的工作原理

既然你已经用 Dask 运行了前几个任务，现在是时候了解一下幕后发生的事情了。根据你是在本地使用 Dask 还是以分布式方式使用，行为可能会有所不同。虽然 Dask 在抽象化多线程或多服务器运行的许多细节方面做得很好，但扎实掌握 Dask 的工作方式将帮助你更好地决定何时以及如何使用它。

## 执行后端

Dask 有许多不同的执行后端，但我认为最容易将它们分为两组：本地和分布式。使用本地后端时，你的规模受限于单台计算机的处理能力。本地后端还具有避免网络开销、更简单的库管理和美元成本等优势^(1)。

### 本地后端

Dask 的三个本地后端是单进程、多线程和多进程。单进程后端没有并行性，主要用于验证问题是否由并发引起。多线程和多进程后端适用于数据量较小，或者复制数据的成本高于计算时间的问题。

> **提示**
> 
> 如果你没有配置特定的本地后端，Dask 会根据你正在使用的库来选择后端。

本地多线程调度器能够避免序列化数据和进程间通信成本。多线程后端适用于大部分计算发生在原生代码中、Python 之外的场景。许多数值库都是如此，例如 pandas 和 numpy。如果这适用于你，你可以在配置中将 Dask 配置为使用多线程：

### 示例 3-1. Dask 使用多线程

```
dask.config.set(scheduler='threads')
```

本地多进程后端比多线程有一些额外的开销，尽管在 Unix 和类 Unix 系统上可以减少^(2)。多进程后端通过启动单独的进程来规避 Python 的全局解释器锁。启动新进程比启动新线程更昂贵，而且 Dask 需要序列化在进程之间移动的数据^(3)。

### 示例 3-2. Dask 使用多进程


 
 ```
dask.config.set(scheduler='processes')
```

如果你在 Unix 系统上运行，可以使用 "forkserver"，这将减少启动每个 Python 解释器的开销^(4)。使用 forkserver 不会减少通信开销。

##### 示例 3-3. Dask 使用多进程 Forkserver

```
dask.config.set({"multiprocessing.context": "forkserver", "scheduler": "processes"})
```

Dask 的本地后端是为性能而设计的，而不是为了测试你的代码是否能在分布式调度器上运行。要测试你的代码能否在远程运行，你应该使用 Dask 的分布式调度器，并配合 "LocalCluster"。

### 分布式（Dask 客户端和调度器）

Dask 有一个分布式调度器后端，可以与多种不同类型的集群通信，包括一个 "库，它负责调度调度器 ^(5)，然后 Dask 客户端连接到该调度器。

Dask 客户端是你进入 Dask 分布式调度器的入口点。在[链接待补充]中，我们将使用 Dask 配合 Kubernetes 集群，如果你有其他类型的集群或需要更多细节，请参阅[链接待补充]。

### 自动扩缩容（也称为"自适应部署"）

Dask 的一些集群后端（包括 Kubernetes）支持自动扩缩容，Dask 称之为"自适应部署"。自动扩缩容主要适用于共享集群资源的场景，或者在云提供商上运行时，底层资源按小时付费的情况。

### Dask 客户端的重要限制

Dask 的客户端不具备"容错"能力，因此虽然 Dask 可以处理工作节点的故障，但如果客户端与调度器之间的连接中断，你的应用程序将会失败。一种常见的解决方法是在与调度器相同的环境中调度客户端，尽管这会在一定程度上降低将客户端和调度器作为独立组件的优势。

### 分布式集群中的库与依赖

Dask 之所以强大，部分原因在于其所处的 Python 生态系统。虽然 Dask 会对我们的代码进行 pickle 序列化 ^(6) 并发送到工作节点，但这并不包括我们使用的库^(7)。要充分利用该生态系统，你需要能够使用额外的库。在探索阶段，通常会在运行时安装软件包，因为你发现需要它们。

`PipInstall` 工作节点插件接受一个软件包列表，并在所有工作节点上运行时安装它们。回顾之前的爬虫示例，要安装 bs4，你可以调用 `distributed.diagnostics.plugin.PipInstall(["bs4"])`。Dask 启动的任何新工作节点都需要等待该软件包安装完成。`PipInstall` 插件非常适合快速原型设计，当你发现需要哪些软件包时可以使用。你可以将 `PipInstall` 视为笔记本中 `!pip install` 的替代品，而不是使用虚拟环境。

为了避免每次启动新工作节点时都要安装软件包的缓慢过程，你应该尝试预先安装你的库。每个集群管理器（例如 YARN、Kubernetes、Coiled、Saturn 等）都有自己的依赖管理方式。这可以是运行时或设置时预先安装软件包。不同集群管理器的具体细节在[链接待补充]中介绍。

例如，使用 Kubernetes 时，默认的启动脚本会检查一些关键环境变量（`EXTRA_APT_PACKAGES`、`EXTRA_CONDA_PACKAGES` 和 `EXTRA_PIP_PACKAGES`）的存在，结合自定义的工作节点规格，可以在运行时添加依赖。其中一些（如 Coiled 和 Kubernetes）允许在构建工作节点镜像时添加依赖。另一些（如 YARN）则使用预先分配的 conda/虚拟环境打包。

###### 警告

在所有工作节点和客户端上安装相同版本的 Python 和库非常重要。不同版本的库可能导致完全失败或更微妙的数据正确性问题。

## Dask 的诊断用户界面

了解你的程序正在做什么时，你应该首先查看 Dask 的诊断 UI。该 UI 允许你查看 Dask 正在执行的内容、工作线程/进程/计算机的数量、内存利用率信息等。如果你在本地运行 Dask，你很可能会在 `http://localhost:8787` 找到该 UI。

如果你使用 Dask 客户端连接到集群，UI 将在调度器节点上运行。你可以从 `client.dashboard_link` 获取仪表板的链接。

###### 提示

对于远程笔记本用户，调度器节点的主机名可能无法直接从你的计算机访问。一种选择是使用 jupyter 代理，例如我通过 `https://jupyter.pigscanfly.ca/user/holdenk/proxy/dask-jovyan-4c81d51e-3.jhub:8787/status` 访问端点 `dask-jovyan-4c81d51e-3.jhub:8787/status`。

本章示例运行期间 Dask UI 的显示如图 3-1 所示。

![DaskUI](img/DaskUI.png)

###### 图 3-1. Dask UI

该 UI 允许你查看 Dask 正在做什么、工作节点上存储了什么，以及探索执行图。我将在"可视化"中更多地回顾执行图。

## 序列化和 Pickle

分布式和并行系统依赖序列化（在 Python 中有时称为 pickling）来在进程之间共享数据和函数/代码。Dask 使用多种序列化技术来匹配用例，并在默认设置无法满足需求时提供按类扩展的钩子。

Cloudpickle 序列化 Dask 中的函数和通用 Python 类型。大多数 Python 代码不依赖函数序列化，但集群计算通常需要。Cloudpickle 是一个专为集群计算设计的项目，能够序列化和反序列化比 Python 内置 pickle 更多的函数。

###### 警告

Dask 有自己的序列化扩展能力，但注册方法不会自动发送到工作节点，而且并不总是使用^(8)。

Dask 对 numpy 数组、sparse 和 cupy 有内置的特殊处理。这些序列化通常比默认序列化器更节省空间。当你创建一个包含这些类型之一且不需要任何特殊初始化的类时，你应该从 `dask.distributed.protocol` 调用 `register_generic(YourClass)`，以利用 Dask 的特殊处理。

如果你有一个不可序列化的类，如示例 3-4 所示，你可以包装它以添加序列化函数，如示例 3-5 所示。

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

## 序列化失败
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

如果你控制原始类，也可以直接添加 getstate / setstate 方法，而不必像上面那样包装它。

###### 注意

Dask 会自动尝试压缩序列化数据，这通常会提高性能。你可以通过将 `distributed.comm.compression` 设置为 None 来禁用此功能。


 
 # 集合的分区 / 分块

分区让你能够控制用于处理数据的任务数量。如果你有数十亿行数据，为每一行使用一个任务，花在任务调度上的时间会比实际工作本身还多。

Dask 对其不同集合的分区使用了略有不同的术语。理解分区是高效使用 Dask 的关键。在 Dask 中，分区影响数据在集群上的分布方式，而针对你的问题选择合适的分区可以带来数量级级别的性能提升。分区有几个不同的方面，比如每个分区的大小、分区数量，以及一些可选属性如分区键、有序与无序等。

分区数量和大小密切相关，并影响最大并行度。分区太小，或者分区数量太多，意味着 Dask 会花费更多时间在任务调度上，而不是运行任务。一般来说，分区大小的"甜蜜点"大约在 100MB~1GB 左右，但如果每个元素的计算成本很高，较小的分区大小可能表现更好。

理想情况下，你的分区大小应该相近，以避免出现拖后腿的任务（stragglers）。当分区大小不同时，这被称为"倾斜"（skewed）。倾斜有很多不同的来源，从输入文件大小到键倾斜不等。除了大小相等之外，你还要确保有足够的分区来充分利用集群中的所有 CPU 核心。另一方面，分区过多会导致任务数量过多或网络流量过大。当数据倾斜过于严重时，你需要对数据进行重新分区。

> **提示**
> 
> Dask UI 是查看是否可能存在拖后腿任务的好地方。

Dask Array 的分区被称为"块"（chunks），表示元素的数量。Dask 并不总是知道每个块的大小，尽管它总是知道块的数量，但当你应用过滤器或加载数据时，Dask 并不知道每个块的大小。对 Dask 数组进行索引或切片需要 Dask 知道每个块的大小，这样 Dask 才能找到包含所需元素的块。根据 Dask 数组的创建方式，Dask 可能知道也可能不知道每个块的大小。我将在 Dask 集合章节中详细讨论这一点。如果你想对 Dask 不知道块大小的数组进行索引，你需要先在该数组上调用 `compute_chunk_sizes()`。从本地集合创建 Dask 数组时，你可以指定目标块大小，如示例 3-6 所示。

##### 示例 3-6. 自定义数组块大小

```
distributed_array = da.from_array(list(range(0, 10000)), chunks=10)
```

分区/分块不一定是静态的，`rechunk` 函数允许你更改 Dask 数组的块大小。

Dask Bag 的分区被称为分区。与 Dask Array 不同，由于 Dask Bag 不支持索引，Dask 不会跟踪每个分区中的元素数量。当你使用 scatter 时，Dask 会尽可能合理地对数据进行分区，但后续操作可能会改变每个分区内的元素数量。与 Dask Array 类似，从本地集合创建时你可以指定 Bag 的分区数量，只是参数名为 `npartitions` 而不是 `chunks`。

你可以通过调用 `repartition` 来更改 Bag 中的分区数量，可以指定 `npartitions`（固定分区数量）或 `partition_size`（每个分区的目标大小）。指定 `partition_size` 开销更大，因为 Dask 需要做一些额外的计算来确定匹配的分区数量。

你可以将带有索引的数据视为"键控"（keyed）数据，或者可以通过值来查找数据——就像哈希表一样。虽然 Bag 实现了 `groupBy` 等"键控"操作，将相同键的值组合在一起，但它的分区并不知道键的概念，因此键控操作总是在所有分区上执行。

DataFrame 的分区选项最多。DataFrame 可以有不同大小的分区，以及已知或未知的分区。对于未知分区，数据是分布式的，但 Dask 无法确定哪个分区持有特定的键。未知分区经常发生，因为任何可能改变键值的操作都会导致未知分区。DataFrame 上的 `known_divisions` 属性允许你查看 Dask 是否知道分区，而 `index` 属性显示使用的分割点和列。

如果 DataFrame 具有合适的分区，像 `groupBy` 这样通常涉及大量节点间通信的操作可以用更少的通信来执行。通过 id 访问行要求 DataFrame 按该键分区。如果你想更改 DataFrame 的分区列，可以调用 `set_index` 来更改索引。设置索引与所有重新分区操作一样，涉及在工作人员之间复制数据，称为洗牌（shuffle）。

> **提示**
> 
> 数据集的"正确"分区器不仅取决于数据，还取决于你的操作。

# 洗牌

洗牌是指在不同工作人员之间传输数据以重新分区。洗牌可能是显式操作的结果，如调用 `repartition`，也可能是隐式的，如按键分组数据或执行聚合。洗牌往往相对昂贵，因此减少洗牌次数和减少数据移动量都很有用。

理解洗牌最直接的情况是当你明确要求 Dask 重新分区数据时。在这些情况下，你通常会看到多对多的工作人员通信，大部分数据需要通过网络移动。这自然比数据能够在本地处理的情况更昂贵，因为网络比 RAM 慢得多。

洗牌发生的另一个重要方式是隐式地通过归约/聚合。在这些情况下，如果部分归约或聚合可以在数据移动之前应用，Dask 就能够减少通过网络传输的数据量，从而实现更快的洗牌。

> **提示**
> 
> 有时你会看到被称为"map-side"和"reduce-side"的东西，这其实只是指洗牌之前和之后。

我们将在接下来的两章中探讨更多关于如何最小化洗牌影响的内容，届时我们将介绍聚合。

## 加载时的分区

到目前为止，你已经了解了如何在从本地集合创建时控制分区，以及如何更改现有分布式集合的分区。从延迟任务创建集合时的分区通常是一一对应的，每个延迟任务自成一区。从文件加载数据时，分区变得更加复杂，涉及文件布局和压缩等因素。一般来说，查看已加载数据的分区情况是个好做法，可以调用 `npartitions`（用于 bags）、`chunks`（用于 arrays）或 `index`（用于 dataframes）。

# 任务、图与惰性求值

任务是 Dask 用于实现 `dask.delayed`、futures 以及 Dask 集合操作的基本构建块。每个任务代表 Dask 无法进一步分解的一小块计算。任务通常是细粒度的，在计算结果时 Dask 会尝试将多个任务合并为单次执行。

## 惰性求值


 
Dask 的大部分部分是惰性求值的，Dask futures 除外。惰性求值将组合计算的责任从你转移到了调度器。这意味着 Dask 会在适当的时候合并多个函数调用。不仅如此，有时如果只需要结构的一部分，Dask 能够通过仅求值相关部分来优化（如 `head` 或 `tail` 调用）。实现惰性求值需要 Dask 构建任务图。这个任务图也被复用于容错。

与 Dask 的其他部分不同，futures 是即时求值的，这限制了将它们链式组合时可用的优化，因为调度器在开始执行第一个 future 时对全局的了解不够完整。Futures 仍然会创建任务图，你可以在下一节中通过可视化来验证这一点。

## 可视化

可视化任务图是学习任务图和未来调试时的一个绝佳工具。`visualize` 函数既在 `dask` 库中定义，也在所有 Dask 对象上定义。与其在多个对象上分别调用 `.visualize`，你应该调用 `dask.visualize` 并传入你计划计算的对象列表，以查看 Dask 如何组合任务图。

你现在应该尝试可视化上一章中大家最喜欢的词频统计示例。当你对 `words_bag.frequencies()` 调用 `dask.visualize` 时，你应该会得到类似图 3-2 的结果。

![wordcount visualized](img/wordcount-visualized.png)

###### 图 3-2. 可视化的词频统计任务图

###### 提示

Dask UI 也会显示任务图的可视化表示，无需修改你的代码。

## 中间任务结果

中间任务结果通常在依赖任务开始执行后立即被移除。当我们需要对同一块数据执行多次计算时，这可能不是最优的。一种解决方案是将所有执行合并到一次 `dask.compute` 调用中，这样 Dask 就能根据需要保留数据。这在交互式场景（我们事先不知道计算将是什么）和迭代场景中就行不通了。在这些情况下，某种形式的缓存或持久化可能是有益的。你将在本章后面学习如何应用缓存。

## 任务粒度

Dask 使用集中式调度器，这是许多系统的常见技术。然而，这意味着虽然一般任务调度开销是 1ms，但随着系统中任务数量的增加，调度器可能成为瓶颈，开销也会增长。反直觉的是，这意味着随着系统规模扩大，我们可能从更大、更粗粒度的任务中受益。

## 过大的任务图

有时任务图本身可能变得过于庞大，Dask 难以处理。这可能表现为客户端或调度器上的内存不足异常，或者更常见的是随着迭代而变慢的作业。这种情况最常出现在递归算法中。一个常见的例子是分布式交替最小二乘法，此时图可能变得过于昂贵而难以维护。

当遇到过大的任务图时，第一步是看看是否可以通过使用更大的工作块或切换算法来减少并行度。例如，如果我们考虑用递归计算的斐波那契数，更好的选择是使用动态规划或记忆化解决方案，而不是试图用 Dask 分布式计算任务。

如果你有迭代算法，并且没有更好的方法来实现你想要的功能，你可以通过定期写出中间工作并重新加载来帮助 Dask。^(10) 这样做 Dask 就不必跟踪创建数据所涉及的所有步骤，而只需要记住数据在哪里。接下来的两章将探讨如何为这些和其他目的高效地写入和加载数据。

###### 提示

在 Spark 中，等价的概念表达为"checkpointing"。

## 组合计算

要充分利用 Dask 的图优化，重要的是以更大的批次提交你的工作。首先，当你用 `dask.compute` 阻塞等待结果时，小批次会限制并行度。如果你有共享的父节点，比如同一数据上的两个结果，一起提交计算可以让 Dask 共享底层数据的计算。你可以通过在任务列表上调用 `visualize` 来验证 Dask 是否能够共享公共节点，例如，如果你采用示例 [Link to Come] 并一起可视化两个任务，你就会在 [Link to Come] 中看到共享的节点。

有时你无法一起提交计算，但你仍然知道你想复用一些数据。在这些情况下，你应该探索持久化。

## 持久化、缓存与记忆化

持久化允许你将指定的 Dask 集合保留在集群内存中。要持久化集合以供将来复用，只需在集合上调用 `dask.persist`。如果你选择持久化，你将负责告诉 Dask 何时用完分布式集合。与 Spark 不同，Dask 没有简单的 `unpersist` 等价物，相反，你需要释放每个分区的底层 futures，如示例 3-7 所示。

##### 示例 3-7. Dask 的手动持久化和内存管理

```
df.persist
# 你在 DF 上做了一堆事情

# 我完成了！
from distributed.client import futures_of
list(map(lambda x: x.release(), futures_of(df)))
```

###### 警告

一个常见的错误是持久化和缓存那些使用不超过一次的东西，或者计算成本不高的东西。

Dask 的本地模式有一个基于 cachey 的尽力而为缓存系统。由于这仅在本地模式下工作，我不会详细介绍，但如果你在本地模式下运行，可以查看[本地缓存文档](https://docs.dask.org/en/stable/caching.xhtml)。

###### 警告

当你尝试以分布式方式使用 Dask 缓存时，Dask 不会报错，但它不会工作。因此，当从本地迁移到分布式时，请务必检查 Dask 本地缓存的使用情况。

# 容错

Dask 的任务图用于提供其容错能力，正如 Spark 一样。容错性随着你使用的计算机数量增加而变得越来越重要。当你在单台计算机上使用 Dask 时，容错的概念不那么重要，因为如果你的唯一计算机故障了，就没有什么可恢复的。然而，当你有数百台机器时，其中任何一台机器故障的概率都会上升。分布式系统中有许多不同类型的故障，但幸运的是，其中许多可以用相同的方式处理。

Dask 会自动重试调度器与工作者失去连接的任务。这个重试是通过使用 Dask 用于惰性求值的相同计算图来完成的。

###### 警告

Dask 客户端对于连接到调度器的网络问题**不是**容错的。你可以使用的一种缓解技术是在与调度器相同的网络中运行你的客户端。

机器故障是分布式系统中的现实。当工作者故障时，Dask 会将其与网络故障同等对待，重试任何必要的任务。然而，Dask 无法从调度器或你的客户端代码的故障中恢复。^(11) 这使得在共享环境中运行时，重要的是以高优先级运行你的客户端和调度器节点，以避免被抢占。

Dask 会自动重试导致工作者退出或崩溃的软件故障。与机器故障非常相似，从 Dask 的角度来看，工作者退出和网络故障看起来是一样的。


 
 `IOError`和`OSError`异常是 Dask 会重试的仅有的两类异常。如果你的工作进程引发了这些错误之一，它们会被序列化并传输到调度器。Dask 的调度器随后会重试该任务。如果你的代码遇到了一个不应被重试的`IOError`（例如，一个不存在的网页），你需要将其包装在另一个异常中，以防止 Dask 重试它。

由于 Dask 会重试失败的分布式并行迭代，因此需要注意副作用或更改值。例如，如果你有一个 Dask Bag 的交易记录，并在`map`中更新数据库，Dask 可能会多次重新执行该 Bag 上的某些操作，导致数据库更新发生多次。如果我们考虑从 ATM 取款，我们可以看到这将导致一些不满意的客户和数据不正确。相反，如果你需要修改少量数据，可以将其带回本地集合。

如果你的程序遇到任何其他异常，Dask 会将异常返回到你的主线程。^(12)

# 结论

读完本章后，你应该对 Dask 如何扩展你的 Python 代码有了很好的理解。你现在应该了解分区的基础知识、为什么这很重要、任务大小以及 Dask 的容错方法。希望这能为你决定何时应用 Dask 以及接下来几章中我们对 Dask 的集合库进行更深入探讨打下良好基础。在下一章中，我们将重点介绍 Dask 的 DataFrame，因为它们是 Dask 分布式集合中功能最完善的。

^(1) 除非你在云提供商工作，而且计算机几乎免费。如果你在云提供商工作，请给我一些云积分。

^(2) 包括 OSX 和 Linux

^(3) 这还涉及必须存储驱动线程中任何对象的第二个副本，然后在工作进程中使用。由于 Dask 对其集合进行分片，这通常不会像"普通"多进程那样快速膨胀。

^(4) [`docs.python.org/3/library/multiprocessing.xhtml#contexts-and-start-methods`](https://docs.python.org/3/library/multiprocessing.xhtml#contexts-and-start-methods)

^(5) 快速说五遍

^(6) 有时也称为"序列化"，在"序列化和 Pickling"中有详细介绍

^(7) 自动拾取和运送库会非常困难且缓慢，尽管在某些情况下可以做到。

^(8) 参见 dask-distributed github issues 5561 和 2953

^(9) 当有键时

^(10) 如果数据集足够小，你也可以收集和分散。

^(11) 这对于大多数此类系统来说很常见。Spark 确实具有从主节点故障中恢复的有限能力，但有很多限制，不经常使用。

^(12) 对于那些从 Spark 迁移过来的人，这种重试行为是不同的。Spark 会重试大多数异常，而 Dask 只会重试导致工作进程退出的错误，或 IOError 或 OSError。

# 第 4 章. Dask DataFrame

Pandas DataFrame 虽然流行，但随着数据规模的增长，由于它们将整个数据存储在内存中，很快就会遇到内存限制。Pandas DataFrame 拥有用于各种数据操作的健壮 API，并且经常是许多分析和机器学习项目的起点。虽然 pandas 本身没有内置机器学习功能，但数据科学家经常在新建项目的探索阶段将其用于数据和特征准备。因此，扩展 Pandas DataFrame 以能够处理大数据集对许多数据科学家来说至关重要。大多数数据科学家已经熟悉 pandas 库，而 Dask 的 DataFrame 实现了大部分 pandas API，同时增加了扩展能力。

Dask 是首批实现 pandas API 可用子集的框架之一，其他项目如 Spark 也添加了它们的方法。本章假设你对 pandas DataFrame API 有很好的理解；如果没有，你应该查看 Wes McKinney 的 *Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython*。

由于鸭子类型，你通常可以用 Dask DataFrame 替代 Pandas DataFrame，只需进行少量更改。然而，这可能会带来性能缺陷，而且某些函数并不存在。这些缺陷源于 Dask 的分布式并行特性，这会增加某些类型操作的通信成本。在本章中，你将学习如何最小化这些性能缺陷并解决任何缺失的功能。

Dask DataFrame 要求你的数据和计算都适合 Pandas DataFrame。Dask 有用于非结构化数据的 bag、用于数组结构数据的 array、用于任意函数的 delayed，以及用于有状态操作的 actor。如果即使在较小规模下，你也不会考虑使用 pandas 来解决你的问题，那么 Dask DataFrame 可能不是正确的解决方案。

## Dask DataFrame 的构建方式

Dask DataFrame 构建在 Pandas DataFrame 之上。每个分区^(1) 都存储为一个 pandas DataFrame。使用 pandas DataFrame 作为分区简化了许多 API 的实现。这对于基于行的操作尤其如此，Dask 将函数调用传递给每个 pandas DataFrame。

Dask DataFrame 的大多数分布式组件使用三个核心构建块：`map_partitions`、`reduction` 和 `rolling`。你通常不需要直接调用这些函数，而是使用更高级别的 API，但了解它们及其工作原理对于理解 Dask 的工作方式很重要。`shuffle` 是分布式 DataFrame 用于重新组织数据的关键构建块。与其他构建块不同，你可能更频繁地直接使用它，因为 Dask 无法抽象掉分区。

## 加载和写入

数据分析的价值仅在于它们能够访问的数据，而我们的见解只有在导致行动时才有帮助。由于并非所有数据都在 Dask 中，因此从外部世界读取和写入数据至关重要。到目前为止，本书中的示例主要使用了本地集合，但你还有更多选择。

Dask 支持读取和写入许多标准文件格式和文件系统。这些格式包括 CSV、HDF、固定宽度、Parquet 和 ORC。Dask 支持许多标准分布式文件系统，从 HDFS 到 S3，以及从"普通"文件系统读取。

**提示**

在 Dask 中从"普通""本地"文件读取可能很复杂，因为文件需要存在于所有工作进程上。如果文件只存在于主节点上，请考虑复制到 S3 或 NFS 等分布式文件系统，或者在本地加载并使用 Dask 的 `client.scatter` 函数来分发数据（如果数据足够小）。足够小的文件*可能*表明你尚未需要 Dask，除非对它们的处理复杂/缓慢。

### 格式

Dask 的 DataFrame 加载和写入函数以 `to_` 或 `read_` 作为前缀。每种格式都有自己的配置，但一般来说，第一个位置参数是要读取的数据的位置。位置可以是文件的通配符路径（例如，`"s3://test-bucket/magic/*"`）、文件列表或常规文件位置。

**注意**

通配符路径仅支持支持目录列表的文件系统。例如，它们在 HTTP 上不起作用。


 
加载数据时，将数据拆分为合适的分区数量可以加快所有操作的速度。如前所述，更多的分区允许更高的并行度，但会带来非零的开销。不同的格式有略微不同的控制方式。HDF 接受 `chunksize`，表示每个分区的行数。Parquet 也接受 `split_row_groups`，该参数接受一个整数，表示从 parquet 文件中期望的逻辑分区数，Dask 会将整个数据集拆分为这些块，或更少。如果未指定，默认行为是每个分区对应一个 parquet 文件。基于文本的格式（CSV、固定宽度等）接受 `blocksize` 参数，含义与 Parquet 的 `chunksize` 相同，但最大值为 64MB。你可以通过加载数据集并观察随着目标大小变小，任务数和分区数增加来验证这一点，如示例 4-1 所示。

##### 示例 4-1. Dask DataFrame 以 1KB 块加载 CSV

```
many_chunks = dd.read_csv(url, blocksize="1kb")
many_chunks.index
```

加载 CSV 和 JSON 文件更为复杂，因为与自描述数据类型不同，它们没有编码任何模式信息。Dask DataFrame 需要知道不同列的类型才能正确序列化数据。默认情况下，Dask 会自动查看前"几"条记录并猜测每列的数据类型。这个过程称为**模式推断**，可能相当缓慢。

##### 示例 4-2. Dask DataFrame 完全依赖推断加载 CSV

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021")
```

不幸的是，模式推断并不总是有效。例如，如果你尝试加载英国的性别薪酬差距数据，从 [`gender-pay-gap.service.gov.uk/viewing/download-data/2021`](https://gender-pay-gap.service.gov.uk/viewing/download-data/2021)，当你尝试访问数据时，如示例 4-2 所示，你会得到错误"Mismatched dtypes found in `pd.read_csv`/`pd.read_table`"。当 Dask 的列类型推断不正确时，你可以通过指定 `dtype` 参数来覆盖它（按列），如示例 4-3 所示。

##### 示例 4-3. Dask DataFrame 加载 CSV 并指定数据类型

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    dtype={'CompanyNumber': 'str', 'DiffMeanHourlyPercent': 'float64'})
```

###### 注意

理论上，你可以通过 `sample` 参数指定更多字节来让 Dask 采样更多记录，但目前这并不能解决问题^(2)。

即使模式推断没有返回错误，依赖它也有诸多缺点。模式推断涉及采样数据，因此其结果既是概率性的又很慢。如果可以的话，你应该使用自描述格式或避免模式推断，这样你的数据加载会更快更可靠。你可能遇到的一些常见自描述格式包括 Parquet、Avro 和 ORC。

添加文件格式需要大量工作，尤其是当没有现有的 Python 库时。如果有现有库，你可能会发现将原始数据读入 bag 并用 map 函数解析会更容易，这将在下一章中进一步探讨。

###### 提示

Dask 在加载时不会检测已排序的数据。相反，如果你有预排序的数据，在设置索引时添加 `sorted=true` 参数以利用这一点，这将在下一节中学习。如果你在数据未排序时指定此参数，可能会导致静默数据损坏。

你也可以将 Dask 连接到数据库或微服务。Dask 内置支持使用 SQLAlchemy 加载 SQL 数据库。为了让 Dask 在多台机器上拆分查询，你需要给 Dask 一个 `index` 键。通常 SQL 数据库会有一个主键或数字索引键可用于此目的。例如 `read_sql_table("customers", index_col="customer_id")`。

更高级的数据库或微服务连接最好使用 bag 接口并编写自定义加载代码来实现，这将在下一章中了解更多。

## 文件系统

加载数据可能是大量的工作，也可能成为瓶颈，因此 Dask 像大多数其他任务一样将其分布式处理。如果你使用 Dask distributed，每个工作人员都必须能够访问文件以实现并行加载。与其将文件复制到每个工作人员，网络文件系统允许所有人访问文件。Dask 的文件访问层使用 FSSPEC 库^(4)来访问不同的文件系统。由于 FSSPEC 支持如此广泛的文件系统，它不会为每个支持的文件系统安装所需的依赖。你可以通过运行以下命令查看支持哪些文件系统以及哪些需要额外的包：

##### 示例 4-4. Dask DataFrame 列出支持的文件系统

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    dtype={'CompanyNumber': 'str', 'DiffMeanHourlyPercent': 'float64'})
```

许多文件系统需要某种配置，无论是端点还是凭证。通常新的文件系统，如 MINIO，提供兼容 S3 的 API 但重载端点，需要一些额外的配置才能工作。使用 Dask 时，你可以通过 `storage_options` 向读写函数指定配置参数。每个人的配置可能都会有所不同^(5)。Dask 会将你的 `storage_options` 字典作为底层 FSSPEC 实现的关键字参数。例如，我的 minio `storage_options` 如示例 4-5 所示。

##### 示例 4-5. Dask 配置 MINIO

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

对 DataFrame 进行索引是 pandas 的强大功能之一，但在迁移到 Dask 这样的分布式系统时会受到一些限制。由于 Dask 不跟踪每个分区的大小，因此不支持按行进行位置索引。你可以对列使用位置索引，以及对列或行使用标签索引。

索引经常用于过滤数据，只保留你需要的部分。我对旧金山新冠数据这样做，只查看所有疫苗接种状态人群的病例率，如示例 4-6 所示。

##### 示例 4-6. Dask DataFrame 索引

```
mini_sf_covid_df = (sf_covid_df
                    [sf_covid_df['vaccination_status'] == 'All']
                    [['specimen_collection_date', 'new_cases']])
```

如果你确实需要按行进行位置索引，你可以通过计算每个分区的大小并使用它来选择所需的分区子集来实现。这非常低效，因此 Dask 避免直接实现，以便你在执行此操作之前做出有意选择。

# 洗牌

如前一章所述，**洗牌**是昂贵的。洗牌昂贵的主要原因是进程间移动数据的序列化开销，以及相对于从内存读取数据而言网络相对较慢。这些成本随着被洗牌数据量的增加而增加，因此 Dask 有一些技术来减少被洗牌的数据量。这些技术依赖于某些数据属性或正在执行的操作。

## 滚动窗口和 map_overlap


 
一种可能触发 shuffle 需求的情况是滚动窗口，在分区的边缘，你的函数需要从相邻分区获取一些记录。Dask DataFrame 有一个特殊的 `map_overlap` 函数，你可以在其中指定 `look-after` 窗口（也称为 look-ahead 窗口）和 `look-before` 窗口（也称为 look-back 窗口）来传输行（可以是整数或时间差）。利用这一点的最简单例子是滚动平均值，如示例 4-7 所示。

##### 示例 4-7. Dask DataFrame 滚动平均值

```
def process_overlap_window(df):
    return df.rolling('5D').mean()

rolling_avg = partitioned_df.map_overlap(
    process_overlap_window,
    pd.Timedelta('5D'),
    0)
```

使用 `map_overlap` 可以让 Dask 只传输所需的数据。为了使这个实现正确工作，你的最小分区大小需要大于最大的窗口。

###### 警告

Dask 的滚动窗口不会跨越多个分区。如果你的 DataFrame 分区方式导致 look-after 或 look-back 大于相邻分区的长度，结果将会失败或不正确。Dask 会对 timedelta 类型的 look-after 进行验证，但不会对 look-back 或整数类型的 look-after 执行此类检查。

一种有效但昂贵的技术来解决 Dask 单分区 look-ahead / look-behind 的限制，是 `repartition` 你的 Dask DataFrame。

## 聚合

聚合是另一种可以减少需要通过网络传输的数据量的特殊情况。聚合是组合记录的函数。如果你来自 map/reduce 或 Spark 背景，`reduceByKey` 是经典的聚合。聚合可以是"按键"的，也可以是在整个 DataFrame 上全局进行的。

要按键聚合，你首先需要调用 `groupby`，传入代表键的列，或用于聚合的键函数。例如，调用 `df.groupby("PostCode")` 按邮政编码分组你的 DataFrame，或调用 `df.groupby(["PostCode", "SicCodes"])` 使用列的组合进行分组。就功能而言，许多与 pandas 相同的聚合操作都是可用的，但 Dask 中聚合的性能与本地 pandas DataFrame 非常不同。

###### 提示

如果你是按分区键聚合，Dask 可以在不需要 shuffle 的情况下计算聚合。

加速聚合的第一种方法是减少你正在聚合的列，因为最快的数据就是不需要处理的数据。最后，在可能的情况下，同时执行多个聚合可以减少相同数据需要被 shuffle 的次数。因此，如果你需要计算平均值和最大值，你应该同时计算两者。

##### 示例 4-8. Dask DataFrame 同时计算最大值和平均值

```
dask.compute(
    raw_grouped[["new_cases"]].max(),
    raw_grouped[["new_cases"]].mean())
```

对于像 Dask 这样的分布式系统，如果聚合可以部分求值然后合并，你就可以在 shuffle 之前预先合并一些记录。并非所有部分聚合都是平等的。部分聚合的关键在于，与原始多个值相比，合并相同键的值时数据量减少的程度。

最高效的聚合无论记录数量多少都只占用次线性空间。其中一些可以占用恒定空间，例如 `sum`、`count`、`first`、`Minimum`、`maximum`、`mean` 和 `standard deviation`。更复杂的任务，如分位数和不同计数，也有次线性的近似选项。这些近似选项可能非常好，因为精确答案可能需要线性增长的存储空间。

有些聚合函数不是次线性增长的，但"倾向于"或"可能"不会增长得太快。计算不同值的数量就属于这一类，但如果所有值都是唯一的，就没有空间节省。

要利用高效的聚合，你需要使用 Dask 的内置聚合，或者使用 Dask 的聚合类编写自己的聚合。只要可能，就使用内置聚合。内置聚合不仅需要的努力更少，而且通常更快。并非所有 pandas 聚合都在 Dask 中直接支持，所以有时你唯一的选择就是编写自己的聚合。

如果你选择编写自己的聚合，你需要定义三个函数：`chunk` 用于处理每个分组-分区/块，`agg` 用于在分区之间组合 `chunk` 的结果，以及（可选的）`finalize` 用于获取 `agg` 的结果并产生最终值。

理解如何使用部分聚合的最快方法是查看一个使用所有三个函数的示例。在示例 4-9 中使用加权平均值，可以帮助你思考每个函数需要什么。第一个函数需要计算加权值和权重。`agg` 函数通过求和元组的每一侧来组合这些值。最后，`finalize` 函数将总和除以权重。

##### 示例 4-9. Dask 自定义聚合

```
# 编写自定义加权平均值，我们对每个块获取 DataFrameGroupBy 
# （多列）或 SeriesGroupBy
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

在某些情况下，比如纯求和，你不需要对 `agg` 的输出进行任何后处理；所以你可以跳过 finalize 函数。

并非所有聚合都必须按键进行；你也可以跨所有行计算聚合。然而，Dask 的自定义聚合接口仅通过按键操作暴露。

Dask 的内置完整 DataFrame 聚合使用一个称为 `apply_contact_apply` 的更低级别接口进行部分聚合。与其学习两个不同的部分聚合 API，我更倾向于通过提供一个常量分组函数来进行静态 `groupby`。这样，我们只需要了解一种聚合接口。你可以用它来计算整个 DataFrame 的 COVID-19 聚合数字，如示例 4-10 所示。

##### 示例 4-10. 聚合整个 DataFrame

```
raw_grouped = sf_covid_df.groupby(lambda x: 0)
```

当内置聚合存在时，它们很可能比你或我写的更好。有时部分聚合是部分实现的，例如 Dask 的 HyperLogLog：它仅针对完整 DataFrame 实现。你通常可以通过复制 `chunk` 函数，使用 `combine` 参数作为 `agg`，使用 `aggregate` 参数作为 `finalize`，来使用 `apply_contact_apply` 或 `aca` 转换简单聚合。这通过移植 Dask 的 HyperLogLog 实现在示例 4-11 中展示。

##### 示例 4-11. 在 dd.Aggregation 中包装 Dask 的 HyperLogLog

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


 
 缓慢/低效的聚合操作（或那些极有可能导致内存溢出异常的聚合）所使用的存储空间与正在聚合的记录数量成正比。这类缓慢聚合的例子包括生成列表和朴素地计算精确分位数。^(6) 对于这些缓慢的聚合操作，使用 Dask 的聚合类相比 `apply` API 没有任何优势，而后者你可能为了简洁而希望使用。例如，如果你只是想要按邮政编码分组的雇主 ID 列表，而不必编写三个函数，你可以使用一行代码如 `df.groupby("PostCode")["EmployerId"].apply(lambda g: list(g))`。Dask 将 `apply` 函数实现为"完全洗牌"，这将在下一节中介绍。

###### 警告

当你使用 `apply` 函数时，Dask 无法进行部分聚合。

## 完全洗牌与分区

如果某个操作在 Dask 中似乎比你在本地 DataFrame 中工作时预期的要慢，这可能是因为它需要完全洗牌。一个例子是排序，这在分布式系统中本质上是昂贵的，因为它通常需要洗牌。完全洗牌有时是在 Dask 中工作时不可避免的一部分。反直觉的是，虽然完全洗牌本身很慢，但你可以利用它们来加速将来所有发生在相同分组键上的操作。正如在聚合部分提到的，触发完全洗牌的一种方式是在分区未对齐时使用 `apply` 方法。

### 分区

你最常使用完全洗牌来重新分区数据。在处理聚合、滚动窗口或查找/索引时，拥有正确的分区非常重要。正如在滚动窗口部分讨论的，Dask 无法进行超过一个分区的向前或向后查找，因此拥有正确的分区对于获得正确结果是必需的。对于大多数其他操作，不正确的分区会减慢你的作业速度。

Dask 有三种主要方法来控制 DataFrame 的分区：`set_index`、`repartition` 和 `shuffle`。你在将分区更改为新的键/索引时使用 `set_index`。`repartition` 保持相同的键/索引但更改分割点。`repartition` 和 `set_index` 接受相似的参数，但 `repartition` 不需要索引键名称。一般来说，如果你不更改用于索引的列，应该使用 `repartition`。`shuffle` 略有不同，因为它不会产生 `groupby` 等操作可以利用的"已知"分区方案。

| 方法 | 更改索引键 | 设置分区数量 | 产生"已知"分区方案 | 理想使用场景 |
| --- | --- | --- | --- | --- |
| `set_index` | 是 | 是 | 是 | 更改索引键 |
| `repartition` | 否 | 是 | 是 | 增加/减少分区数量 |
| `shuffle` | 否 | 是 | 否 | 键的分布偏斜^(a) |

^(a) 对键进行哈希分布，如果键是唯一的（但聚集的），可以帮助随机分布偏斜的数据。

为 DataFrame 获得正确分区的第一步是确定你是否需要索引。索引在按索引值过滤数据、索引、分组以及几乎任何其他"按键"类型的操作时都很有用。一种这样的按键操作是 `groupby`，那么被分组的列可能是键的良好候选。如果你在某一列上使用滚动窗口，该列必须是键，这使得选择键相对容易。一旦你决定了索引，你可以调用 `set_index` 并传入索引的列名（例如 `set_index("PostCode")`）。这在大多数情况下会导致洗牌，所以这是调整分区大小的好时机。

###### 提示

如果你不确定当前用于分区的键是什么，可以检查 `index` 属性来查看分区键。

一旦你选择了键，下一个问题是如何确定分区的大小。"分区/分块集合" 中的建议通常适用于此处：目标是有足够的分区来保持每台机器忙碌，但要记住 100MB 到 1GB 的一般最佳点。如果你给出目标分区数量，Dask 通常会计算相当均匀的分割。^(7) 幸运的是，`set_index` 也接受 `npartitions` 参数。要按邮政代码重新分区数据，分为 10 个分区，你可以添加 `set_index("PostCode", npartitions=10)`，否则 Dask 将默认为输入的分区数量。

如果你计划使用滚动窗口，你可能需要确保每个分区中覆盖正确的大小（就键范围而言）。要在 `set_index` 中做到这一点，你需要计算自己的分区边界，以确保每个分区包含正确范围的记录。分区边界指定为一个列表，从第一个分区的最小值到最后一个分区的最大值。中间的每个值都是组成 Dask DataFrame 的 pandas DataFrame 之间的"切割"点。要创建一个具有 `[0, 100) [100, 200), (300, 500]` 的 DataFrame，你可以写 `df.set_index("NumEmployees", divisions=[0, 100, 200, 300, 500])`。类似地，对于日期范围，要支持最多 7 天的滚动窗口，从疫情开始到本文撰写时的示例显示在 示例 4-12 中。

##### 示例 4-12. Dask DataFrame 使用 set_index 的滚动窗口

```
divisions = pd.date_range(
    start="2021-01-01",
    end=datetime.today(),
    freq='7D').tolist()
partitioned_df_as_part_of_set_index = mini_sf_covid_df.set_index(
    'specimen_collection_date', divisions=divisions)
```

###### 警告

Dask 假设你的分区索引是单调^(8) 递增的，包括滚动时间窗口。

到目前为止，你必须指定分区数量或具体的分区边界，但你可能想知道 Dask 是否能自己解决这个问题。幸运的是，Dask 的 repartition 函数能够为目标大小选择分区边界。然而，这样做并非微不足道的成本，因为 Dask 必须评估 DataFrame 以及执行重新分区本身。

##### 示例 4-13. Dask DataFrame 自动分区

```
reparted = indexed.repartition(partition_size="20kb")
```

###### 警告

Dask 的 `set_index` 有类似的 `partition_size` 参数，但截至撰写本文时，仅适用于减少分区数量（参见 [`github.com/dask/dask/issues/7110`](https://github.com/dask/dask/issues/7110)）。

正如你在本章开头看到的，当写入 DataFrame 时，每个分区被赋予自己的文件，但有时这可能导致文件过大或过小。有些工具只能接受一个文件作为输入，因此你需要将所有内容重新分区为单个分区。其他时候，数据存储系统针对特定文件大小进行了优化，比如 HDFS 的默认块大小 128MB。好消息是诸如 `repartition` 或 `set_index` 的方法技术可以为你解决这些问题。

## 易并行操作

Dask 的 `map_partitions` 函数将函数应用于底层 pandas DataFrame 的每个分区，结果也是一个 pandas DataFrame。使用 `map_partitions` 实现的函数是易并行的^(9)，因为它们不需要任何工作人员之间的数据传输。Dask 使用 `map_partitions` 实现 `map`，以及许多逐行操作。如果你想使用一个发现缺失的逐行操作，你可以自己实现它，如 示例 4-14 所示。

##### 示例 4-14. Dask DataFrame `fillna`


 
 ```
def fillna(df):
    return df.fillna(value={"PostCode": "UNKNOWN"}).fillna(value=0)

new_df = df.map_partitions(fillna)
# Since there could be an NA in the index clear the partition / division information
new_df.clear_divisions()
```

你并不局限于像上面那样调用 pandas 的内置函数。只要你的函数接收并返回一个 `DataFrame`，你就可以在 `map_partitions` 内部做任何你想做的事情。

完整的 pandas API 太长，无法在本章中全部涵盖，但如果一个函数可以逐行操作，而无需了解前后行的任何信息，那么它可能已经在 Dask DataFrame 中通过 `map_partitions` 实现了。

使用 `map_partitions` 在 `DataFrame` 上操作时，你可以更改每一行的任何内容，包括用于分区的键。如果你**确实**更改了分区键中的值，你**必须**么在结果 `DataFrame` 上使用 `clear_divisions()` 清除分区信息，**要么**使用 `set_index` 指定正确的索引，这将在下一节中了解更多。

###### 警告

错误的分区信息可能导致错误的结果，而不仅仅是异常，因为 Dask 可能会遗漏相关数据。

# 处理多个 DataFrame

Pandas 和 Dask 有四个用于组合 DataFrame 的常用函数。最基础的是 `concat` 函数，它允许沿任何轴连接 DataFrame。在 Dask 中连接 DataFrame 通常较慢，因为它涉及工作人员之间的通信。其他三个函数是 `join`、`merge` 和 `append`，它们都在 `concat` 之上实现了常见情况的特例，并且具有略微不同的性能考量。拥有良好的分区/划分（在键选择和分区数量方面）在处理多个 DataFrame 时会产生巨大差异。

Dask 的 `join` 和 `merge` 函数接受大多数标准 pandas 参数，以及一个额外的可选参数 `npartitions`。`npartitions` 指定输出分区的目标数量，但仅用于基于哈希的连接（你将在连接类型部分了解）。两者都会在需要时自动重新分区输入的 DataFrame。这很好，因为你可能不知道分区情况，但由于重新分区可能很慢，当你不期望需要任何分区更改时，显式使用较低级别的 `concat` 函数可以帮助尽早发现性能问题。Dask 的 `join` 只有在执行"左"连接或"外"连接类型时，才能同时接受两个以上的 DataFrame。

###### 提示

Dask 有特殊的逻辑来加速多 DataFrame 连接，因此在大多数情况下，与其执行 `a.join(b).join(c).join(d).join(e)`，不如执行 `a.join([b, c, d, e])` 会更有利。但是，如果你要用一个小数据集执行左连接，那么第一种语法可能更高效。

当你按行组合或 `concat` DataFrame 时，性能取决于被组合 DataFrame 的分区是否"良好排序"。如果所有分区都已知，且前一个 DataFrame 的最高分区低于下一个 DataFrame 的最低分区，我们就称一系列 DataFrame 的分区是良好排序的。如果任何输入具有未知分区，Dask 将产生没有已知分区的输出。对于所有已知分区，Dask 将基于行的连接视为仅元数据更改，不会执行任何洗牌。这要求分区之间没有重叠。还有一个额外的 `interleave_partitions` 参数，它会将基于行的组合的连接类型更改为没有输入分区限制的类型，并产生一个已知的分区器。具有已知分区器的 Dask `DataFrame` 可以支持按键进行更快的查找和操作。

Dask 的基于列的 `concat`（类似于 SQL JOIN）对其组合的 DataFrame 的分区/划分也有限制。Dask 版本的 concat 仅支持"内"连接或完整的"外"连接，不支持"左"或"右"连接。基于列的连接要求所有输入都具有已知的分区器，并且结果 DataFrame 也具有已知的分区。拥有已知的分区器对于后续连接很有用。

###### 警告

不要在具有未知分区的 DataFrame 上按行使用 Dask 的 `concat`，因为它很可能返回错误的结果。

## 多 DataFrame 内部机制

Dask 使用四种技术——哈希、广播、分区和 `stack_partitions`——来组合 DataFrame，每种技术的性能差异很大。这四个函数与你选择的连接函数不是一一对应的。相反，Dask 根据索引、分区和请求的连接类型（例如外/左/内）来选择技术。三种基于列的连接技术是哈希连接、广播和分区连接。在进行基于行的组合时（例如 `append`），Dask 有一种称为 `stack_partitions` 的特殊技术，速度特别快。重要的是你要了解每种技术的性能，以及导致 Dask 选择哪种方法的条件。

**哈希**连接是默认选项，当没有其他连接技术适用时 Dask 会使用它。哈希连接会洗牌所有输入 DataFrame 的数据，以在目标键上进行分区。哈希连接使用键的哈希值，这导致 DataFrame 不处于任何特定顺序。因此，哈希连接的结果没有任何已知的分区。

**广播**连接非常适合将大数据框与小数据框连接。在广播连接中，Dask 将较小的 DataFrame 分发到所有工作人员。这意味着较小的 DataFrame 必须能够放入内存。要告诉 Dask 某个 DataFrame 是广播的良好候选，你需要确保它全部存储在一个分区中，例如调用 `repartition(npartitions=1)`。

**分区连接**发生在沿索引组合 DataFrame 时，且所有 DataFrame 的分区/划分都已知。由于输入分区已知，Dask 能够对齐 DataFrame 之间的分区，涉及较少的数据传输，因为每个输出分区拥有的输入集比完整的输入集小。

由于分区和广播连接更快，做一些工作来帮助 Dask 是值得的。例如，将几个具有已知且对齐分区/划分的 DataFrame，与一个未对齐的 DataFrame 连接，将导致昂贵的哈希连接。相反，尝试要么在剩余的 DataFrame 上设置索引和分区，要么先连接成本较低的 DataFrame，然后再执行昂贵的连接。

第四种，**`stack_partitions`**，与其他所有选项不同，因为它不涉及任何数据移动。相反，结果 DataFrame 分区列表是输入 DataFrame 的上游分区的并集。Dask 对大多数基于行的组合使用 `stack_partitions`，除非所有输入 DataFrame 的分区都已知且它们不是良好排序的，并且你要求 Dask 使用 `interleave_partitions`。`stack_partitions` 技术只有在输入分区已知且良好排序时，才能在其输出中提供已知的分区。如果所有分区都已知但不是良好排序的，并且你设置了 `interleave_partitions`，Dask 将使用分区连接。虽然这种方法相对便宜，但它并非没有代价，可能导致分区数量过多，需要你进行重新分区。

### 缺失的功能

并非所有多 DataFrame 操作都已实现，比如 `compare`，这就引出了下一节关于 Dask DataFrame 局限性的内容。

# 什么不起作用

Dask 的 DataFrame 实现了大部分但并非全部的 pandas DataFrame API。有些 pandas API 由于开发时间的原因未在 Dask 中实现。其他部分则未使用，以避免暴露会意外变慢的 API。


 
有时 API 只是缺少一些小部分，因为 pandas 和 Dask 都在积极开发中。一个例子是 示例 2-8 中的 `split` 函数。在本地 pandas 中，你可以调用 `split(expand=true)`，而不必使用 `split().explode()`。如果你感兴趣，其中一些可能是你可以参与并为 [Dask 项目做贡献](https://github.com/dask/dask/contribute) 的绝佳机会。

有些库的并行化效果不如其他库。在这些情况下，一种常见的方法是尝试将数据过滤或聚合到足以在本地表示的程度，然后将本地库应用于数据。例如，对于绘图，通常先预聚合计数或随机抽样，然后绘制结果。

虽然大部分 pandas DataFrame API 都能工作，但在替换为 Dask DataFrame 之前，确保你有良好的测试覆盖率来捕捉不适用的场景是很重要的。

## 什么更慢

通常，使用 Dask DataFrame 会提升性能，但并非总是如此。一般来说，较小的数据集在本地 pandas 中表现更好。如前所述，任何涉及 shuffle 的操作在分布式系统中通常都比在本地慢。迭代算法也可能产生大型操作图，与传统的贪婪求值相比，在 Dask 中求值较慢。

有些问题通常不适合数据并行计算。例如，写入具有单一锁的数据存储时，更多的并行写入者会增加锁争用，可能比单线程写入更慢。在这种情况下，你有时可以重新分区数据或将各个分区单独写入，以避免锁争用。

## 处理递归算法

Dask 的惰性求值由其血缘图驱动，通常是有益的，允许它自动组合步骤。然而，当图变得过大时，Dask 可能难以管理，这通常表现为驱动进程或笔记本变慢，有时还会出现内存不足异常。幸运的是，你可以通过将 DataFrame 写出再读回来解决这个问题。通常，Parquet 是执行此操作的最佳格式，因为它空间效率高且自描述，因此不需要模式推断。

## 其他哪些函数不同

出于性能原因，Dask DataFrame 的各个部分的行为与本地 DataFrame 略有不同。

* `reset_index` - 索引将在每个分区重新开始于零
* `kurtosis` - 不过滤 NaN，使用 scipy 默认值
* `concat` - 不强制转换类别类型，而是将每个类别类型扩展为与其连接的所有类别的并集
* `sort_values` - Dask 仅支持单列排序
* 同时连接两个以上 DataFrame 时，连接类型必须是 `outer` 或 `left` 之一

在我们看来，将代码移植为使用 Dask DataFrame 时，使用这些函数中的任何一个时都要特别小心，这些可能会导致难以追踪的正确性问题。

将现有 pandas 代码移植到 Dask 时，考虑使用本地单机版本生成测试数据集来比较结果，以确保所有更改都是有意为之。

# 使用 Dask DataFrame 进行数据科学：综合运用

Dask DataFrame 已经证明是大数据用途的流行框架，因此我们想重点介绍一个常见用例和注意事项。在这里，我们使用一个典型的数据科学挑战数据集——纽约市黄色出租车数据，并介绍使用此数据集的数据工程师可能会考虑的问题。在后续涵盖机器学习工作负载的章节中，我们将使用许多 DataFrame 工具来构建。

## 决定使用 Dask

如前所述，Dask 在数据并行任务中表现出色。特别合适的是已经以列式格式（如 Parquet）提供的数据集。我们还评估数据存储在哪里，如 S3 或其他远程存储选项。许多数据科学家和工程师可能拥有无法容纳在单台机器上的数据集，或由于合规性限制无法本地存储的数据集。Dask 的设计非常适合这些用例。

我们的纽约出租车数据符合所有这些条件：它们由 nyc.gov 以 Parquet 格式存储在 S3 中，并且由于按日期分区，可以轻松上下扩展。此外，我们评估数据已经是结构化的，因此可以使用 Dask DataFrame。由于 Dask DataFrame 和 pandas DataFrame 非常接近，我们还可以使用许多现有的 pandas 工作流。我们可以对这些数据进行抽样，在较小的开发环境中进行探索性数据分析，然后扩展到完整数据集，全部使用相同的代码。请注意，对于此示例，我们使用行组来指定分块行为。

### 示例 4-15. Dask DataFrame 加载多个 Parquet 文件

```python
filename = './nyc_taxi/*.parquet'
df_x = dd.read_parquet(
    filename,
    split_row_groups = 2
)
```

## 使用 Dask 进行探索性数据分析

探索性数据分析，通常缩写为 EDA，通常是数据科学的第一步，了解数据集并绘制其形状。在这里，我们使用 Dask DataFrame 来介绍该过程以及由于 pandas DataFrame 和 Dask DataFrame 之间的细微差异而产生的常见故障排除问题。

## 加载数据

第一次将数据加载到开发环境时，你可能会遇到块大小问题或模式问题。虽然 Dask 尝试推断两者，但有时无法做到。对于块大小问题，当你对简单代码调用 `.compute()` 并看到一个工作人员达到内存上限时，通常会出现。在这种情况下，需要一些手动工作来确定正确的块大小。对于模式问题，它会在读取数据时显示为错误或警告，或在以后以微妙的方式出现，例如 `float32` 和 `float64` 不匹配。如果你已经知道模式，最好在读取时通过指定 `dtypes` 来强制执行。

当你进一步探索数据集时，可能会遇到默认以你不喜欢的格式打印的数据，例如科学记数法。控制这一点的是通过 pandas，而不是 Dask 本身。Dask 隐式调用 pandas，因此你想使用 pandas 显式设置你喜欢的格式。

数据的汇总统计与 pandas 的 `.describe()` 一样工作，以及指定的百分位数或 `.quantile()`。如果你正在运行多个这样的操作，记得将它们多个计算链接在一起，这将节省来回计算时间。

### 示例 4-16. Dask DataFrame 描述百分位数并格式化显示

```python
#remember dask ddf is just pandas df
import pandas as pd
pd.set_option('display.float_format', lambda x: '%.5f' % x)
df.describe(percentiles = [.25, .5, .75]).compute()
```

## 绘制数据

绘制数据通常是了解数据集的重要步骤。绘制大数据是一个棘手的问题。我们作为数据工程师通常通过首先处理较小的抽样数据来解决这个问题。为此，Dask 将与 matplotlib 和 seaborn 等 Python 绘图库一起工作，就像 pandas 一样。Dask DataFrame 的优势在于，如果需要，我们现在能够绘制整个数据集。我们可以使用绘图框架与 Dask 一起绘制整个数据集。在这里，Dask 在分布式工作人员上进行过滤、聚合，只收集并交给带有 matplotlib 等库的客户端进行渲染。

> **提示**
> 
> 请注意，如果你习惯 NumPy 的逻辑，在绘图时必须考虑 Dask DataFrame 层。例如，NumPy 用户会熟悉用于定义绘图变量的 `df[col].values` 语法。`.values` 在 Dask 中意味着不同的操作；我们传递的是 `df[col]`。

### 示例 4-17. Dask DataFrame 绘制行程距离


 
 ```
import matplotlib.pyplot as plt
import seaborn as sns 
import numpy as np

get_ipython().run_line_magic('matplotlib', 'inline')
sns.set(style="white", palette="muted", color_codes=True)
f, axes = plt.subplots(1, 1, figsize=(11, 7), sharex=True)
sns.despine(left=True)
sns.distplot(np.log(df['trip_distance'].values+1), axlabel = "Log(trip_distance)", label = 'log(trip_distance)', bins = 50, color="r")
plt.setp(axes, yticks=[])
plt.tight_layout()
plt.show()
```

## 检查数据

使用过 Pandas DataFrame 的用户应该熟悉 `.loc()` 和 `.iloc()`，它们用于检查特定行或列的数据。这一逻辑同样适用于 Dask DataFrame，但 `.iloc()` 的行为存在重要差异。

由于 Dask DataFrame 可能跨越多个 Pandas DataFrame，`.iloc()`（一种通过索引访问位置的方式）在 Dask 中的工作方式并不完全相同，因为每个较小的 DataFrame 都有自己的 `iloc()` 值，而 Dask 并不跟踪每个较小 DataFrame 的大小。这意味着，Dask 很难确定全局索引值，因为它必须迭代地遍历每个 DataFrame 才能到达某个索引。用户应该对其 DataFrame 上的 `.iloc()` 进行合理性检查，确保返回的索引值是期望的正确值。

###### 提示

注意，调用 `.reset_index()` 等方法可能会重置每个较小 DataFrame 中的索引，当用户调用 `.iloc()` 时可能会返回多个值。

# 结论

在本章中，你学会了如何理解哪些操作在 Dask 中可能比预期更慢。你还掌握了许多应对 pandas DataFrame 与 Dask DataFrame 之间性能差异的技术。通过了解 Dask DataFrame 性能可能无法满足需求的场景，你也理解了哪些问题不太适合使用 Dask。为了将这些知识融会贯通，你还学习了 Dask DataFrame 的 IO 选项。接下来，你将进一步了解 Dask 的其他集合类型，以及如何超越集合进行操作。

在本章中，你了解了可能导致 Dask DataFrame 表现不同或比预期更慢的原因。这种对 Dask DataFrame 实现方式的理解同样可以帮助你判断分布式 DataFrame 是否适合你的问题。你还看到了如何将单台机器无法处理的数据集导入和导出 Dask 的 DataFrame。

^(1) 参见"分区 / 分块集合"以复习分区相关内容。

^(2) 当前的采样代码并不严格遵循请求的字节数。

^(3) 你也可以使用元存储，我们将在后面讨论。

^(4) 来自 intake 项目

^(5) [FSSPEC 文档](https://filesystem-spec.readthedocs.io/en/latest/api.xhtml#built-in-implementations)包含了配置每种后端的具体说明。

^(6) 用于精确分位数的替代算法依赖于更多的 shuffle 来减少空间开销。

^(7) 对于已知的分区器，键偏斜可能使这成为不可能。

^(8) 严格递增且没有重复值（例如，1,4,7 是单调递增的，但 1,4,4,7 不是）。

^(9) 易并行问题是指分布式计算和通信开销较低的问题。参见[*https://en.wikipedia.org/wiki/Embarrassingly_parallel*](https://en.wikipedia.org/wiki/Embarrassingly_parallel)

^(10) 类似于 SQL 的 UNION

^(11) 当没有索引存在时，Dask 假设索引是对齐的。

# 第 5 章 Dask 的集合类型

到目前为止，你已经了解了 Dask 的基本构建方式，以及 Dask 如何使用这些构建模块来支持 DataFrame 的数据科学工作。与 DataFrame 相比，Dask 的 bag 和 array 接口常常被忽视，本章将探讨它们在哪些场景下更为适用。正如[链接待定]部分所述，Dask bag 实现了常见的函数式 API，而 Dask Array 实现了 numpy 数组的一个子集。

###### 提示

理解分区对于理解集合类型至关重要。如果你跳过了"分区 / 分块集合"，现在是时候回去看看了。

## Dask 数组

Dask 数组实现了 numpy ndarray 接口的一个子集，这使得它们非常适合将使用 numpy 的代码移植到 Dask 上运行。你对上一章中 DataFrame 的大部分理解都可以迁移到 Dask 数组，同时你对 ndarray 的大部分理解也同样适用。

### 常见使用场景

Dask 数组的一些常见使用场景包括：

*   大规模成像与天文学数据

*   气象数据

*   多维数据

与 Dask DataFrame 和 pandas 类似，如果在较小规模的问题上你不会使用 `nparray`，那么 Dask 数组可能也不是正确的解决方案。

### 不宜使用 Dask 数组的情况

如果你的数据能够放入单台计算机的内存中，使用 Dask 数组相比 `nparray` 不太可能带来太多优势，尤其是与 Numba 等本地加速器相比。Numba 非常适合对本地任务进行向量化和并行化，无论是否使用 GPU。你可以在有或没有 Dask 的情况下使用 Numba，我们将在 Dask GPU 章节中探讨如何使用 Numba 进一步加速 Dask 数组。

Dask 数组与其本地对应物一样，要求所有数据类型相同。这意味着它们不能用于半结构化或混合类型（如字符串和整数）的数据。

### 加载 / 保存

与 Dask DataFrame 类似，加载和写入函数以 `to_` 或 `read_` 作为前缀。每种格式都有自己的配置，但一般来说，第一个位置参数是要读取的数据位置。该位置可以是文件通配路径（例如，`"s3://test-bucket/magic/*"`）、文件列表或常规文件位置。

Dask 数组支持读取以下格式：

*   zarr

*   npy 堆栈（仅限本地磁盘）

以及读取和写入：

*   hdf5

*   zarr

*   tiledb

*   npy 堆栈（仅限本地磁盘）

此外，除了文件格式，你还可以将 Dask 数组与 Dask bag 和 DataFrame 相互转换（前提是类型兼容）。你可能已经注意到，Dask 支持的数组读取格式并不像你想象的那么多，这可以是使用 bag 的一个绝佳场景（将在下一节中介绍）。

### 缺失的功能

虽然 Dask 数组实现了大量的 ndarray API，但这并不是完整的集合。与 Dask DataFrame 类似，有些缺失是故意的（例如，sort 的大部分功能、linalg 等），因为这些操作会很慢，而其他部分则只是因为还没有人花时间实现。

### Dask 特有函数

由于 Dask 数组的分区特性（与分布式 DataFrame 一样）使得性能有所不同，因此存在一些在 `numpy.linalg` 中找不到的 Dask 数组特有函数：

*   `map_overlap`：你可以将其用于数据的任何窗口视图，与 Dask DataFrame 上的 `map_overlap` 类似

*   `map_blocks`：这类似于 Dask DataFrame 的 `map_partitions`，你可以用它来实现 Dask 尚未实现的易并行操作，包括 numpy 中的新元素级函数。

*   `topk`：返回数组中前 k 个元素，而不是完全排序（排序代价高昂）。[topk 的计算成本要低得多](https://docs.dask.org/en/stable/generated/dask.array.topk.xhtml)^(1)。

*   `compute_chunk_sizes`：Dask 需要知道块大小以支持索引，如果数组的块大小未知，你可以调用此函数。

## Dask Bag


 
 为了继续与 Python 的内部数据结构进行类比，你可以将 bag 视为略有不同的列表或集合。你可以将 bag 看作列表，但没有顺序的概念（因此没有索引操作）。或者，如果你将 bag 看作集合，区别在于 bag 允许重复。Dask 的 bag 对其包含的内容限制最少，相应地拥有最小的 API。事实上，[Link to Come] 中的 wordcount 示例已经涵盖了 bag API 的大部分核心内容。

> **提示**
>
> 对于来自 Apache Spark 的用户，Dask bag 与 Spark 的 RDD 最为接近。

## 常见用例

当数据结构未知或不一致时，bag 是一个绝佳的选择。一些常见的用例如下：

* 将一组 `dask.delayed` 调用组合在一起，例如加载"杂乱"或非结构化（或不受支持）的数据
* 对非结构化数据（如 JSON）进行"清洗"（或添加结构）
* 在固定范围内并行化一组任务：例如，你想调用 API 100 次，但对细节并不挑剔
* 兜底方案：如果它不适合任何其他集合类型，bag 就是你的朋友

我们认为你会发现 Dask bag 最常见的用例是加载"杂乱"的数据或 Dask 没有内置支持的数据。

## 加载和保存 Dask Bag

Dask Bag 内置了文本文件的读取器，使用 `read_text`，以及 avro 文件的读取器，使用 `read_avro`。类似地，你可以将 Dask bag 写入文本文件和 avro 文件，但结果必须是可序列化的。当 Dask 的内置数据读取工具不够用时，通常会使用 bag，因此下一节将深入探讨如何超越这两种内置格式。

## 使用 Dask Bag 加载杂乱数据

通常，加载杂乱数据的目标是将其转换为结构化格式以便进一步处理，或者至少提取你感兴趣的组件。虽然你的数据格式可能会有所不同，但本节将介绍加载一些"杂乱"的 JSON 并提取一些相关字段。别担心，我们会在不同格式或来源可能需要不同技术的地方指出来。

对于杂乱的文本数据，这在 JSON 中很常见，你可以使用 bag 的 `read_text` 函数来加载数据，从而节省一些时间。`read_text` 函数默认按行分割记录；然而，许多格式无法按行处理。要一次获取整个文件，你可以将 `linedelimiter` 参数设置为一个找不到的值。通常 REST API 会将结果作为子组件返回，因此在 Example 5-1 中，我们加载了 [食品药品监督管理局 (FDA) 召回数据集](https://datadashboard.fda.gov/ora/cd/recalls.htm)，并将其精简到我们关心的部分。FDA 召回数据集是 JSON 数据中常见的嵌套数据集的一个很好的"真实世界"例子，直接在 DataFrame 中处理可能很困难。

##### 示例 5-1. 预处理 JSON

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

如果你需要从非受支持的来源（如自定义存储系统）或二进制格式加载数据，如 protocol buffers 或 Flexible Image Transport System，你需要使用更低级别的 API。对于仍然存储在 fsspec 支持的文件系统（如 S3）中的二进制文件，你可以尝试 Example 5-2 中的模式。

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

如果你不使用 fsspec 支持的文件系统，你仍然可以加载数据，如 Example 5-3 所示。

##### 示例 5-3. 使用纯自定义函数加载数据

```
def special_load_function(x):
    ## 在这个函数中执行你的特殊加载逻辑，比如读取数据库
    return ["Timbit", "Is", "Awesome"][0: x % 4]

partitions = bag.from_sequence(range(20), npartitions=5)
raw_data = partitions.map(special_load_function).flatten()
```

> **注意**
>
> 以这种方式加载数据要求每个文件能够放入一个 worker/executor 中。如果不是这样，事情会变得更加复杂。实现可分割的数据读取器超出了本书的范围，但你可以查看 Dask 的内部 IO 库（文本是最简单的）来获取一些灵感。

有时，对于嵌套的目录结构，创建文件列表可能需要很长时间。在这种情况下，并行化文件列表的创建也是值得的。有许多不同的技术可以并行化文件列表，但为了简单起见，我们在 Example 5-4 中展示了并行递归列表。

##### 示例 5-4. 并行（递归）列出文件

```
def parallel_recursive_list(path: str, fs = None) -> List[str]:
    print(f"Listing {path}")
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    infos = fs.ls(path, detail=True)
    # 上面可能会抛出 PermissionError，但如果无法列出目录，那可能是错误的，所以让它冒泡上来
    files = []
    dirs = []
    for i in infos:
        if i["type"] == "directory":
            # 你可以通过使用 futures 来加速，这在"高级调度"中有介绍
            dir_list = dask.delayed(parallel_recursive_list)(i["name"], fs=fs)
            dirs += dir_list
        else:
            files.append(i["name"])
    for sub_files in dask.compute(dirs):
        files.extend(sub_files)
    return files
```

> **提示**
>
> 你不一定非要自己进行目录列表。值得检查一下是否有 metastore，如 hive 或 iceberg，它可以给你文件列表，而无需所有这些缓慢的 API 调用。

这种方法有一些缺点； namely，所有文件名都会返回到一个单点，但这很少是问题。然而，即使你的文件列表太大而无法放入内存，你可能需要尝试用于目录发现的递归算法，然后使用迭代算法^(2) 进行文件列表，将文件名保留在 bag 中。代码会变得更加复杂，如 Example 5-5 所示，因此很少使用。

##### 示例 5-5. 并行列出文件而不收集到驱动程序


 
 ```python
def parallel_list_directories_recursive(path: str, fs = None) -> List[str]:
    """
    Recursively find all the sub directories.
    """
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    # Ideally we could filter for directories here, but fsspec lacks that (for now)
    infos = fs.ls(path, detail=True)
    # Above could throw PermissionError, but if we can't list the dir it's probably wrong so let it bubble up
    dirs = []
    result = []
    for i in infos:
        if i["type"] == "directory":
            # You can speed this up by using futures, covered in "Advanced Scheduling"
            result.append(i["name"])
            dir_list = dask.delayed(parallel_list_directories_recursive)(i["name"], fs=fs)
            dirs += dir_list
    for sub_dirs in dask.compute(dirs):
        result.extend(sub_dirs)
    return result

def list_files(path: str, fs = None) -> List[str]:
    """List files at a given depth with no recursion."""
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    # Ideally we could filter for directories here, but fsspec lacks that (for now)
    return map(lambda i: i["name"], filter(lambda i: i["type"] == "directory", fs.ls(path, detail=True)))

def parallel_list_large(path: str, npartitions = None, fs = None) -> bag:
    """
    Find all of the files (potentially too large to fit on the head node).
    """
    directories = parallel_list_directories_recursive(path, fs = fs)
    dir_bag = dask.bag.from_sequence(directories, npartitions = npartitions)
    return dir_bag.map(lambda dir: list_files(dir, fs = fs)).flatten()
```

一个完全基于`fsspec`的迭代算法并不会比朴素的列表遍历更快，因为`fsspec`不支持仅查询目录。

## 局限性

Dask bag 不太适合大多数归约或洗牌操作，因为其核心的`reduction`函数会将结果归约到单个分区，这要求所有数据都能容纳在单台机器上。你可以合理地使用纯常数空间的聚合操作，例如`mean`、`min`和`max`。然而，大多数时候，当你发现自己试图聚合数据时，应该考虑使用`bag.Bag.to_dataframe`将 bag 转换为 DataFrame。

# 结论

虽然 Dask DataFrame 使用最为广泛，但 Dask array 和 bag 也有其用武之地。你可以使用 Dask array 来加速和并行化大型多维数组处理。Dask bag 允许你处理那些不太适合放入 DataFrame 的数据，比如 PDF 或多维嵌套数据。这些集合获得的关注和积极开发远少于 Dask DataFrame，但在你的工作流中可能仍然占有一席之地。在下一章中，你将看到如何为 Dask 程序添加状态，包括对 Dask 集合的操作。

^(1) `topk`提取每个分区的`topk`元素，然后只需要从每个分区中洗牌`k`个元素。

^(2) 迭代算法涉及使用"while"或"for"等构造，而不是对同一函数的递归调用。

# 第 6 章 高级任务调度：Futures 及其伙伴

到目前为止，在 Dask 中你主要看到的是惰性操作，即 Dask 直到某些东西"强制"计算时才会执行工作。这种模式有许多好处，包括允许 Dask 的优化器在适当时合并步骤。然而，并非所有任务都适合惰性求值。一种不适合惰性求值的常见模式是"即发即忘"，即我们调用函数是为了其副作用^(1)，而不一定关心输出。试图用惰性求值（例如`dask.delayed`）来表达这一点会导致不必要的阻塞来强制计算。当惰性求值不符合你的需求时，你可以探索 Dask 的 futures。Futures 的用途远不止"即发即忘"，你可以从中获取结果。本章将探讨 futures 的一些常见用例。

> **注意**
>
> 你可能已经从 Python 中熟悉了 futures。Dask 的 futures 是 Python `concurrent.futures`库的扩展，允许你在其位置使用它们。类似于使用 Dask DataFrame 替代 Pandas DataFrame，行为可能会有所不同（尽管这里的差异更小）。

Dask futures 是 Dask 分布式客户端库的一部分，因此你将通过`from dask.distributed import Client`导入它来开始使用。

> **提示**
>
> 尽管名称如此，你可以在本地使用 Dask 的分布式客户端。

## 惰性与及早求值再探

及早求值是编程中最常见的求值形式，包括在 Python 中。虽然大多数及早求值是阻塞的，即程序在结果完成之前不会执行到下一条语句，但你仍然可以有异步/非阻塞的及早求值。Futures 是表示非阻塞及早计算的一种方式。

与惰性求值相比，非阻塞及早求值仍然有一些潜在的缺点。其中一些挑战包括：

- 无法合并相邻阶段（有时称为流水线）
- 不必要的计算
  - 重复的子图无法被 Dask 的优化器检测
  - 即使没有任何东西依赖于 future 的结果，它也可能被计算^(2)
- future 启动并阻塞其他 future 时可能产生过度阻塞
- 需要更仔细的内存管理

并非所有其他 Python 代码都是及早求值的。在 Python 3 中，一些内置函数使用惰性求值，例如`map`等运算符返回迭代器，仅在请求时才求值元素。

## futures 的用例

许多常见用例可以通过谨慎使用 futures 来加速：

- 与其他异步服务器（如 Tornado）集成——尽管我们通常认为大多数时候 Dask 不是"热路径"的正确解决方案，但也有例外，比如动态计算的分析仪表板。
- 请求/响应模式：调用远程服务并（稍后）阻塞其结果。这可以包括查询数据库、远程过程调用，甚至网站等服务。
- IO：输入/输出通常可能很慢，但你知道你希望它们尽快开始。
- 超时：有时你只关心是否能在一定时间内获得结果。例如，考虑一个增强型 ML 模型，你需要在一定时间范围内做出决策，快速收集所有可用模型的分数，然后跳过任何耗时太长的模型。
- 即发即忘：有时你可能不关心函数调用的结果，但你确实希望确保它被调用。Futures 允许你确保计算发生，而无需阻塞结果。
- Actor：我们在前一章已经介绍过，调用 actor 的结果就是 futures。

## 启动 Futures

启动 dask futures 的语法与 dask delayed 略有不同。Dask futures 从 Dask 分布式客户端启动，使用`submit`启动单个 future，或使用`map`启动多个 futures。

##### 示例 6-1. 启动 futures

```python
from dask.distributed import Client
client = Client()

def slow(x):
    time.sleep(3*x)
    return 3*x

slow_future = client.submit(slow, 1)
slow_futures = client.map(slow, range(1, 5))
```

与 Dask delayed 不同，future 一旦启动，Dask 就开始计算其值。

> **注意**
>
> 虽然这个`map`与 Dask bag 上的`map`有些相似，但每个项目都会产生一个独立的任务，而 bag 能够将任务分组到分区中以减少开销（尽管它们是惰性求值的）。

## Future 生命周期


 
Future 与 `dask.delayed` 的生命周期不同，除了即时计算之外。使用 `dask.delayed` 时，中间计算结果会自动清理，但 Dask Future 的结果会一直保存，直到 Future 被显式取消或其在 Python 中被垃圾回收。如果你不再需要某个 Future 的值，可以通过调用 `.cancel` 来取消它，释放任何占用的存储空间或核心资源。Future 的生命周期如下图所示：

##### 示例 6-2. Future 生命周期

```
myfuture = client.submit(slow, 5) # 开始运行
myfuture = None # Future 可能被垃圾回收并停止，因为没有其他引用

myfuture = client.submit(slow, 5) # 开始运行
del myfuture # Future 可能被垃圾回收并停止，因为没有其他引用

myfuture = client.submit(slow, 5) # 开始运行
myfuture.cancel() # Future 停止运行，任何其他引用指向已取消的 Future
```

取消 Future 的行为与删除或依赖垃圾回收不同。如果存在对 Future 的其他引用，那么删除或将单个引用设为 `None` 并不会取消该 Future。这意味着结果将继续存储在 Dask 中。另一方面，取消 Future 也有缺点：如果你判断错误且确实需要该 Future 的值，这将导致错误。

###### 警告

在 Jupyter notebook 中使用 Dask 时，notebook 可能会"保留"任何先前单元格的结果，因此即使 Future 未命名，它也会继续存在于 Dask 中，[对此感兴趣的读者可以在这里找到更多背景讨论](https://dask.discourse.group/t/why-is-distributed-leaking-memory-from-unused-futures/959?u=mvashishtha)。

# 即发即弃（Fire and Forget）

有时你不再需要某个 Future，但也不希望它被取消。这种模式称为"即发即弃"。这对于写入数据、更新数据库或其他"副作用"操作最为有用。如果所有对 Future 的引用都丢失了，垃圾回收可能导致其被取消。为了解决这个问题，Dask 提供了 aptly 命名的 `fire_and_forget` 方法，让你可以利用这种模式，如下所示，而无需保留引用。

##### 示例 6-3. 即发即弃

```
from dask.distributed import fire_and_forget

def do_some_io(data):
    """
    执行一些我们不需要阻塞的 IO 操作 :)
    """
    import requests
    return requests.get('https://httpbin.org/get', params=data)

def business_logic():
    # 创建一个 Future，但我们并不真正关心它的结果，只关心它被执行
    future = client.submit(do_some_io, {"timbit": "awesome"})
    fire_and_forget(future)

business_logic()
```

# 获取结果

更常见的情况是，最终你会想知道 Future 计算出了什么结果（或者甚至只是想知道它是否遇到了错误）。对于不仅仅是副作用的 Future，你最终想要获取其返回值（或错误）。Future 有阻塞方法 `result`，它可以返回 Future 中计算出的值，或者抛出 Future 中的异常。

##### 示例 6-4. 获取结果

```
future = client.submit(do_some_io, {"timbit": "awesome"})
future.result()
```

你可以将此扩展到多个 Future，如下所示，但有更快的方法。

##### 示例 6-5. 获取结果列表

```
for f in futures:
    time.sleep(2) # 业务数字逻辑
    print(f.result())
```

如果你有多个 Future 在一起，比如你用 `map` 创建的，你可以在它们可用时获取结果。如果你可以无序处理结果，这可以大大缩短处理时间。

##### 示例 6-6. 在结果可用时获取结果列表

```
from dask.distributed import as_completed

for f in as_completed(futures):
    time.sleep(2) # 业务数字逻辑
    print(f.result())
```

在这个示例中，通过在 Future 完成时处理它们，你可以让主线程对每个元素执行其"业务逻辑"（类似于聚合的 combine 步骤），只要该元素变得可用。如果 Future 在不同时间完成，这可以带来显著的速度提升。

如果你有一个截止时间，比如为广告服务评分模型^(3) 或对股票市场做一些花哨的操作，你可能不想等待所有 Future。相反，`wait` 函数允许你带超时地获取结果，如下所示：

##### 示例 6-7. 获取第一个 Future（在限定时间内）

```
from dask.distributed import wait
from dask.distributed.client import FIRST_COMPLETED

# 如果没有 Future 在限定时间内完成，将抛出异常
# 如果没有抛出异常，结果包含两个列表：
# done 列表可能返回一个到所有 Future。
# not_done 列表可能包含零个或多个 Future。
finished = wait(futures, 1, return_when=FIRST_COMPLETED)

# 处理返回的 Future
for f in finished.done:
    print(f.result())

# 取消不需要的 Future
for f in finished.not_done:
    f.cancel()
```

这个时间限制可以应用于整个集合或逐个应用。如果你想让所有 Future 在给定时间内完成，那么需要多一点工作，如下所示：

##### 示例 6-8. 获取在限定时间内完成的任何 Future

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
        True # 本轮没有 Future 完成

# 取消任何剩余的 Future
for f in futures:  
    f.cancel()
```

现在你可以从 Future 获取结果了，你可以比较 Dask delayed 与 Dask Future 的执行时间。

##### 示例 6-9. 一个展示 Future 如何更快的简单示例

```
slow_future = client.submit(slow, 1)
slow_delayed = dask.delayed(slow)(1)
# 假设我们在这里做一些其他工作
time.sleep(1)
future_time = timeit.timeit(lambda: slow_future.result(), number=1)
delayed_time = timeit.timeit(lambda: dask.compute(slow_delayed), number=1)
print(f"因此正如你所见，通过 future 时间 {future_time} 对比 {delayed_time}，future 会立即开始运行。")
```

在这个虽然刻意构造但说明问题的示例中，你可以看到通过尽早开始工作，future 在你获取结果时已经完成，而 `dask.delayed` 只有在你到达那里时才开始。

# 嵌套 Future

与 `dask.delayed` 一样，你也可以在 Future 内部启动 FutureIOR Future。语法略有不同，因为你需要获取 `client` 对象的实例，而它是不可序列化的，所以 `dask.distributed` 提供了特殊函数 `get_client` 来在分布式函数内部获取 client。一旦你有了 client，就可以像平常一样启动 Future，如 [Link to Come] 所示。

##### 示例 6-10. 启动嵌套 Future

```
from dask.distributed import get_client

def nested(x):
    client = get_client() # client 不可序列化，所以我们使用 get_client
    futures = client.map(slow, range(0, x))
    r = 0
    for f in as_completed(futures):
        r = r + f.result()
    return r

f = client.submit(nested, 3)
f.result()
```

不过请注意，由于 Dask 使用集中式调度器，client 正在与该集中式调度器通信以确定将 Future 放置在哪里。

# 用于调度的分布式数据结构

Dask 还提供了一系列数据结构来简化任务协调。这些数据结构包括队列、锁/信号量、事件和发布/订阅主题。这些分布式数据结构旨在与其本地对应物行为相似，但重要的是要记住 Dask 的分布式特性会为协调和远程过程调用增加开销。


 
例如，Dask 的分布式变量称为 `Variable`，它实现了 `get`、`set` 和 `delete`。`get` 函数接受一个 `timeout` 参数，这提醒你这些操作本质上是分布式的，因此比更新本地变量要慢。与多线程全局变量一样，当不同的工作进程更新同一个本地变量时，可能会发生竞态条件。

###### 提示

在构建 Dask 的分布式数据结构时可以为它们命名，两个同名的资源即使分别构建，也会被解析为同一个对象。

# 结论

虽然 Dask 的主要构建块是 `dask.delayed`，但它并非唯一的选择。通过使用 Dask 的 futures，你可以更多地控制执行流程。Futures 非常适用于 I/O、模型推理和对时间敏感的应用。为了换取这种额外的控制权，你需要负责管理 futures 及其产生的数据的生命周期，而这在使用 `dask.delayed` 时是不需要的。Dask 还拥有多种分布式数据结构，包括队列、变量和锁。虽然这些分布式数据结构比其本地对应物开销更大，但它们也为你提供了另一层控制任务调度的灵活性。

^(1) 比如将文件写入磁盘或更新数据库记录

^(2) 不过，如果指向它的唯一引用被垃圾回收了，那它可能就不会被保留。

^(3) 我们认为这是 Dask 有更大发展空间的领域之一，如果你想为截止时间关键的事件实现微服务，你可能需要探索将 Dask 与其他系统（如 Ray）结合使用。

# 第 7 章 使用 Dask Actors 添加可变/可变状态

Dask 专注于扩展分析用例，但你也可以用它来扩展许多其他类型的问题。到目前为止，你在 Dask 中使用的大多数工具都是函数式的。函数式编程意味着先前的调用不会影响未来的调用。无状态函数在 Dask 等分布式系统中很常见，因为它们可以安全地在失败时多次重新执行。在训练过程中更新模型权重是数据科学中状态的一个例子。在分布式系统中处理状态的最常见方式之一是使用 actor 模型。本章将介绍通用的 actor 模型，以及 Dask 的具体实现。

Dask Futures 提供了一种不可变的分布式状态，值存储在工作进程上。然而，对于想要更新状态的情况，这并不适用，比如更改银行账户余额（如下面的例子），或在训练期间更新机器学习模型权重。

###### 提示

Dask Actors 有诸多限制，我们认为在很多情况下，正确的做法是将可变状态保留在 Dask `外部`（比如在数据库中）。

当然，你不必使用分布式可变状态。在某些情况下，你可以选择不使用分布式状态，而是将其全部放在你的"主"程序中。这很快会导致负责你"主"程序的节点出现瓶颈。其他选项包括将状态存储在 Dask 外部，比如在数据库中，这有其自身的权衡。虽然本章重点介绍如何使用 actor 模型，但我们最后也会讨论何时不使用 Dask actors 以及处理状态的替代方案，这同样重要。

###### 提示

Dask 也有分布式可变对象，在"用于调度的分布式数据结构"中有介绍。

# 什么是 Actor 模型？

在 actor 模型中，actor 执行以下操作：

* 存储数据
* 接收和响应消息，包括来自其他 actor 和外部的消息
* 传递消息
* 创建新的 actor

Actor 模型是一种在并行和分布式系统中处理状态的技术，可以避免锁。虽然适当的锁可以确保只有一段代码修改给定值，但它可能非常昂贵且难以正确使用。锁的一个常见问题被称为死锁——即资源以错误的顺序获取/释放，导致程序可能永远阻塞。锁的缓慢和困难在分布式系统中只会增加^(1)。Actor 模型于 1973 年提出^(2)，此后已在大多数编程语言中实现，一些流行的现代实现包括 Scala 中的 Akka 和 .NET 语言。

从概念上讲，将 actor 视为在每个 actor 内部存储状态，并且每个 actor 是唯一被允许读取或更新该状态的实体，这会有所帮助。每当代码的另一部分想要访问或修改状态时，它必须请求 actor 来执行此操作。

从概念上讲，这与面向对象编程中的类非常相似。然而，与通用类不同，actor 一次处理一个请求，以确保 actor 的状态一致性。为了提高吞吐量，人们通常会创建一组 actor（假设它们可以对 actor 的状态进行分片或复制）。我们将在下一节中介绍一个例子。

Actor 模型适用于许多分布式系统场景。以下是 Actor 模型可能有优势的一些典型用例：

* 你需要处理难以在调用之间同步的大型分布式状态。
  * ML 模型权重
  * 计数器
  * 等等
* 你想与不需要外部组件大量交互的单线程对象一起工作。这对于尚未完全理解的遗留代码特别有用^(3)。

现在你已经对 actor 模型有了一般的了解，是时候学习 Dask 如何实现它，以及它的权衡了。

# Dask Actors

Dask Actors 是 Actor 的一种实现，Dask 与其他系统之间的一些属性有所不同。与 Dask 的其他部分不同，Dask Actors 不能容错。如果运行 actor 的节点或进程失败，actor 内部的数据将丢失，Dask 无法从中恢复。

## 你的第一个 Actor（它是一个银行账户）

在 Dask 中创建 actor 相对简单。首先，你创建一个普通的 Python 类，其中包含你将调用的函数。这些函数负责在 actor 模型中接收和响应"消息"。一旦你有了类，就将其 `submit` 给 Dask，同时带上标志 `actor=True`，Dask 会返回给你一个代表 actor 引用的 future。当你获取这个 future 的 `result` 时，Dask 会创建并返回给你一个"代理"对象，该对象将任何函数调用作为消息传递给 actor。

###### 注意

注意这实际上是一个面向对象的银行账户实现，只是我们没有任何锁，因为我们只有一个线程在更改值。

让我们看看如何实现一个常见的 actor 示例——银行账户。这里我们定义了三个方法：`balance`、`deposit` 和 `withdrawal`，这是你与 actor 交互的方式。一旦 actor 被定义，我们让 Dask 调度 spikes 调度 actor，以便我们可以调用它。

##### 示例 7-1. 创建一个银行账户 Actor


 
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

当你对生成的代理对象调用方法时，Dask 会分派一个远程过程调用，并立即返回一个特殊的 `ActorFuture`。这使你能够以非阻塞的方式使用 actor。与通用的 `@dask.delayed` 调用不同，这些调用都会被路由到同一个进程，即 Dask 调度 actor 的那个进程。

##### 示例 7-2. 使用银行账户 Actor

```
# 非阻塞
balance_future = account.balance()
# 阻塞
balance = balance_future.result()
try:
    f = account.withdrawl(100)
    f.result() # 抛出异常
except Exception as e:
    print(e)
```

`ActorFuture` `不可序列化`，因此如果你需要传递调用 actor 的结果，你需要进行阻塞并获取其值，如下所示：

##### 示例 7-3. ActorFuture 不可序列化

```
def inc(x):
    import time
    time.sleep(x)
    f = counter.add(x)
    # 注意：actor（在本例中为 `counter`）是可序列化的，但从它返回的 future 不可序列化
    # 这可能是因为 future 包含与 actor 的网络连接，因此需要在这里获取其
    # 具体值。如果我们不需要该值，可以避免阻塞，它仍然会执行。
    return f.result()
```

虽然每个银行账户使用一个 actor 能够很好地避免瓶颈，因为每个银行账户可能不会有太多交易排队，但这略有低效，因为 actor 存在非零的开销。一种解决方案是扩展我们的银行账户 actor，通过使用键和哈希映射来支持多个账户，但如果所有账户都在一个 actor 内部，这可能会导致扩展问题。

## 扩展 Dask Actor

本章前面描述的 actor 模型通常假设 actor 是轻量级的，意味着它们包含单一的状态，并且不需要扩展/并行化。在 Dask 和类似系统中^(4)，actor 通常用于更粗粒度的^(5)实现，并且可能需要扩展。

与 `dask delayed` 类似，你可以通过创建多个 actor 来水平扩展（跨进程/机器），或者垂直扩展（使用更多资源）。水平扩展 actor 并不像简单地增加更多机器或工作节点那么简单，Dask 无法将单个 actor 拆分到多个进程中。

要水平扩展 actor，你需要将状态拆分成可以由多个 actor 处理的方式，一种有时使用的技术是"Actor 池"，这些池可以具有静态映射，例如，用户 → actor，或者在 actor 共享数据库的情况下，可以使用轮询或其他非确定性的负载均衡。

![image7 1](img/image7-1.png)

我们将银行账户示例扩展到一个"银行"，其中一个 actor 可能负责多个账户（但不是银行中的所有账户）。然后我们可以使用带有哈希的 actor 池来将请求路由到正确的"分支"或 actor，如示例 7-4 所示。

##### 示例 7-4. 银行的哈希 Actor 池示例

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

## 局限性

如前所述，Dask Actor 无法抵御机器或进程故障。这是 Dask 中的设计决策，并非所有 actor 系统都如此。许多（但不是全部）actor 系统为 actor 在故障期间的持久化和恢复提供了不同的选项。例如，Ray 具有可恢复 actor 的概念（在工作流中自动管理或手动管理）。

###### 警告

对 `dask delayed` 函数的调用在失败时可能会重试，如果它们调用 actor 上的函数，那么这些函数调用将被重复执行。如果你不能让一个函数被重放，那么你需要确保它只从其他 actor 内部调用。

Dask 的 Actor 模型不如 Ray 的 Actor 模型功能丰富，就像 Ray 的数据帧不如 Dask 的功能丰富一样。你可能希望考虑在 Ray 上运行 Dask 以获得两者的最佳效果。虽然 Holden 有偏见，但如果你对 Ray 感兴趣，她建议你查看她的另一本书《Scaling Python with Ray》。

# 何时使用 Dask Actor

行业中一个常见问题是，没有意识到我们酷炫的新工具并不适合某项工作。俗话说"当你有一把锤子时，整个世界看起来都像钉子。"`如果你不需要修改状态，那么你可能不需要 actor，应该坚持使用任务。`重要的是要记住，还有其他处理状态的选项，如下表所示：

表 7-1. 管理可变状态的技术比较

|  | 本地（例如驱动程序）状态 | Dask Actor | 外部分布式状态（例如 Zookeeper、Ray 或 AKKA） |
| --- | --- | --- | --- |
| **可扩展性** | 否，所有状态必须适合单台机器 | 每个 actor 内的状态必须适合一台机器，但 actor 是分散的。 | 是^(a) |
| **弹性** | 半弹性，但不会增加弹性成本（例如驱动程序丢失已经是灾难性的） | 否，任何带有 actor 的工作节点丢失都会变成灾难性的。 | 是，即使整个集群丢失也可以恢复 |
| **性能开销** | 到驱动程序的 RPC | 与 `dask.delayed` 相同 | 到外部系统的 RPC + 外部系统开销 |
| **代码复杂度** | 低 | 中 | 高（需要学习并集成新库），避免重复执行的额外逻辑 |
| **部署复杂度** | 低 | 低 | 高（需要维护新系统） |


 
 | ^(a) Ray 的 actor 仍然要求 actor 内的状态必须能容纳在单台机器上。Ray 提供了额外的工具来对 actor 进行"分片"或创建 actor"池"。 |

与生活中大多数事情一样，选择合适的技术是一种针对你试图解决的问题的权衡。我们相信，在许多情况下，两种本地（例如 driver）状态之一，或者将 Ray Actor 与 Dask 结合使用以利用其分析能力，可以处理大多数需要可变状态的场景。

# 结论

在本章中，你学习了 actor 模型如何工作的基础知识，以及 Dask 如何实现它。你还了解了一些在分布式系统中处理状态的替代方案，以及如何在它们之间进行选择。Dask actor 是 Dask 中相对较新的部分，不具备与延迟函数相同的弹性属性。包含 actor 的 worker 发生故障是无法恢复的。许多其他 actor 系统提供了一定程度的故障恢复能力，如果你发现自己严重依赖 actor，你可能希望探索替代方案。

^(1) 参见 [`zookeeper.apache.org/doc/r3.7.0/zookeeperOver.xhtml#zkPerfRW`](https://zookeeper.apache.org/doc/r3.7.0/zookeeperOver.xhtml#zkPerfRW) 以了解 Zookeeper 的分布式性能

^(2) actor 模型于 1985 年被扩展用于并发计算——参见 Agha, Gul Abdulnabi 的《ACTORS: A Model of Concurrent Computation in Distributed Systems》

^(3) 想想 COBOL，作者离职了，文档也丢失了，但当你试图关闭它时，会计部门的人真的跑过来了。

^(4) 包括 Akka

^(5) 粗粒度 actor 指的是单个 actor 可能包含多个状态片段，而不是细粒度地让每个状态片段都表示为单独的 actor。这类似于[粗粒度锁](https://www.martinfowler.com/eaaCatalog/coarseGrainedLock.xhtml)的概念。

# 第 8 章 如何评估 Dask 的组件和库

用不可靠的组件构建可靠的系统虽然困难，但却是可能的^(1)。Dask 是一个主要由社区驱动的开源项目，其组件以不同的速度演进。并非 Dask 的所有部分都同样成熟；即使是我们在这本书中介绍的组件，也有不同程度的支持和开发。虽然 Dask 的核心部分维护良好且经过充分测试，但有些部分缺乏同等的维护水平。

了解你正在考虑使用的组件的状态至关重要。如果你需要使用 Dask 中维护较少或开发较少的部分，[防御性编程](https://en.wikipedia.org/wiki/Defensive_programming#:~:text=Defensive%20programming%20is%20a%20form,of%20software%20under%20unforeseen%20circumstances.)，包括彻底的代码测试，将变得更加关键。在 Dask 生态系统中较不成熟的领域工作，也可能是一个令人兴奋的机会，让你更深入地参与并贡献修复或文档。

> **注意**
>
> 这并不是说闭源软件不会面临同样的挑战（例如，未经测试的组件），但使用开源软件，我们更有能力进行评估并做出明智的选择。

当然，并非我们所有的项目都需要可维护，但俗话说，"没有什么比临时修复更永久的了。"如果某个项目确实是一次性使用的，你可以跳过这里的大部分分析，直接尝试这些库，看看它们是否适合你。

Dask 正在快速开发中，任何关于哪些组件已可用于生产的静态表格，到你阅读时都会过时。因此，与其分享我们对 Dask 哪些组件目前开发良好的看法，本章旨在为你提供评估你可能正在考虑的库的工具。在本章中，我们将你可以具体衡量的指标与更模糊的定性指标分开。也许反直觉的是，我们认为"更模糊"的定性指标是评估组件和项目的更好框架。

在此过程中，我们会查看一些项目及其衡量方式，但请记住，这些具体观察可能在你阅读时已经过时，你应该使用这里提供的工具进行自己的评估。

> **提示**
>
> 虽然我们在本章中关注 Dask 生态系统，但你可以将这些技术中的大部分应用于整个软件工具选择过程。

# 项目评估的定性考量

我们从定性工具开始，因为我们相信这些工具是确定项目对你项目的适用性的最佳方式。

## 项目优先级

有些项目优先考虑基准测试或性能数据；其他项目可能优先考虑正确性和清晰度，而另一些可能优先考虑完整性。项目的 `README` 或主页通常很好地表明了它的优先级。Apache Spark 在创建初期，其主页专注于带有基准测试的性能，而现在它展示了一个工具生态系统，更倾向于完整性。Dask Kubernetes 的 GitHub `README` 展示了一系列表明代码状态的徽章，除此之外内容不多，显示出强烈的开发者导向。

虽然关于关注基准测试的争论很多，但正确性^(2) 几乎永远不应该被牺牲。这并不意味着库不会有 bug；相反，项目应该认真对待正确性问题的报告，并给予比其他问题更高的优先级。查看项目是否重视正确性的一个绝佳方法是寻找正确性问题的报告，并观察核心开发者如何回应。

许多 Dask 生态系统项目使用 GitHub 内置的问题跟踪器，但如果你看不到任何活动，请检查 `README` 和开发者指南，看看项目是否使用不同的问题跟踪器。例如，许多 ASF 项目使用 `JIRA`。查看人们如何回应问题可以让你很好地了解他们认为哪些问题重要。你不需要查看所有问题，但 10 个问题的样本通常就能给你很好的概念（查看未解决和已关闭/已修复的问题）。

## 社区（无论好坏，包括公司和大学）

正如 ASF 的非官方格言之一所说："社区高于代码。"^(3) ASF 之道^(4)，[来自社区高于代码页面](https://theapacheway.com/community-over-code/)，将其描述为"最成功的长期项目重视广泛而协作的社区，而非代码本身的细节。"这句话与我们的经验相符，即技术改进更容易从其他项目复制，但社区更难迁移。衡量社区具有挑战性，人们很容易去看开发者或用户的数量，但我们认为必须超越这一点。

找到与特定项目相关的社区可能很棘手。花时间查看问题跟踪器、源代码、论坛（如 discourse）和邮件列表。例如，Dask 的 [discourse 非常活跃](https://dask.discourse.group/)。有些项目使用 `IRC`、`Slack` 或 `Discord` 作为它们的"交互式"通信方式——在我们看来，其中一些最好的项目会努力让这些对话出现在搜索索引中。有时社区的一部分可能存在于外部社交媒体网站上，这些对社区标准提出了独特的挑战。


 
开源软件项目存在多种类型的社区。用户社区是指使用软件来构建产品的人群。开发者社区则是致力于改进库的团队。有些项目中这两个社区有很大交集，但通常用户社区远大于开发者社区。我们往往倾向于评估开发者社区，但确保两者都健康是很重要的。开发者不足的软件项目进展会很缓慢，而没有用户的项目则常常难以被除开发者之外的任何人使用。

在很多情况下，一个拥有足够多讨厌鬼^(5)的大社区，其环境可能不如一个由友善之人组成的小社区来得愉快。如果你不能享受工作，就很难保持高效。遗憾的是，判断一个人是否是讨厌鬼，或者一个社区中是否存在讨厌鬼，是一个复杂的问题。如果人们在邮件列表或问题追踪器中普遍表现得粗鲁无礼，这可能表明该社区对新成员不够友好。^(6)

> **注意**
>
> 一些项目，包括 Holden 的某个项目，曾尝试使用[情感分析结合随机抽样](https://www.youtube.com/watch?v=TXYXsa7NpG8)来量化其中一些指标，但这是一个耗时的过程，在大多数情况下你可能可以跳过。

即使遇到最友善的人，贡献者所属的机构也可能很重要。例如，如果主要贡献者都是同一研究实验室的研究生或在同一家公司工作，软件被弃用的风险就会增加。这并不是说单一公司甚至单人^(7)的开源项目不好，但你应该相应调整自己的预期。

> **注意**
>
> 如果你担心某个项目不符合你当前的成熟度要求，而你有预算，这正是一个支持关键开源项目的好机会。联系维护者，了解他们需要什么，有时这很简单，比如一张购买新设备的支票，或者聘请他们为你的公司提供培训。

除了社区中的人是否友善之外，如果人们使用项目的方式与你考虑使用的方式相似，这也是一个积极的信号。例如，如果你是第一个将 Dask DataFrame 应用于新领域的人，尽管 Dask DataFrame 本身已经非常成熟，但你比同一应用领域的其他人已经在使用 Dask 的情况下，更可能发现缺失的组件。

## Dask 特定最佳实践

就 Dask 库而言，有一些 Dask 特定的最佳实践需要注意。一般来说，库不应该在客户端节点上有太多工作，应尽可能将工作委托给工作者。有时文档会忽略哪些部分在哪里执行，根据我们的经验，最快的判断方法是直接运行示例代码，查看哪些任务被调度到了工作者上。相关地，库应尽可能只返回最少量的数据。这些最佳实践与你编写自己的 Dask 代码时略有不同，因为你可以事先知道自己的数据大小，并确定何时本地计算是最佳路径。

## 最新的依赖项

如果某个项目将依赖项固定到特定版本，重要的是该固定版本不会与你想要使用的其他包产生冲突，更重要的是，不会固定不安全的依赖项。什么构成"最新"是一个见仁见智的问题，如果你是那种喜欢使用最新版本一切的开发者，你可能会对（大部分）只提供最低版本而不设最高版本的库感到满意。然而，这可能具有误导性，因为特别是在 Python 生态系统中，许多库不使用[语义化版本控制](https://semver.org/)（包括[使用 CalVer 的 Dask](https://docs.dask.org/en/stable/changelog.xhtml)），而且仅仅因为某个项目不排除新版本，并不意味着它实际上能与之兼容。

> **注意**
>
> 有些人会认为这是定量的，但在以 CalVer 为重点的生态系统中，我们认为这更多是定性的。

在考虑将新库添加到现有环境中时，一个好的检查方法是尝试在与计划使用环境相同的虚拟环境（或等效配置环境）中运行新库的测试套件。

## 文档

虽然不是每个工具都需要一本书，尽管我们确实希望你觉得书有用，但很少有库是真正"不言自明"的。对于简单的库，最低限度下，几个示例或编写良好的测试可以作为适当文档的替代。完整的文档是项目整体成熟度的良好标志。并非所有文档都是同等创建的，正如俗语所说，文档通常在完成之时（甚至之前）就已经过时了。在完全投入一个新库之前，一个好的练习是打开文档并尝试运行示例。如果入门示例无法运行（而且你无法弄清楚如何修复），你很可能会面临一段艰难的旅程。

## 开放贡献（代码及其他）

如果你发现某个库很有前景，但还不够完善，能够将自己的改进贡献回库中是很重要的。这对社区有益，而且自私地说，如果你不能将改进"上游化"，升级到新版本将会更具挑战性。^(8) 如今许多项目都有"贡献指南"，可以让你了解他们的工作方式，但没有什么比得上真正的测试贡献。开始参与一个项目的好地方是以新手的视角修复其文档，特别是上一节提到的那些入门示例。在快速迭代的项目中，文档常常变得不同步，如果你发现很难让自己的文档修改被接受，这强烈预示了日后贡献更复杂的改进将会有多困难。

需要注意的一点是问题报告的体验如何。由于几乎没有软件完全无 bug，你可能会遇到问题。无论你是否精力或技能来修复 bug，分享你的经验都至关重要，这样它才能被修复。分享 bug 可以帮助下一个遇到同样挑战的人感到不孤单，即使该问题尚未解决。

> **注意**
>
> 注意你尝试报告问题时的体验。大多数拥有活跃社区的大型项目会有一些指导来帮助你提交问题并确保它不会与之前的问题重复。如果缺乏这些，可能会更具挑战性（或者说明社区较小）

如果你没有时间做自己的测试贡献，你总是可以查看项目的拉取请求（或等效物），看看回应是显得积极还是对抗。

## 可扩展性

并非所有对库的修改都必须能够上游化。如果库的结构设计得当，你可以在不修改底层代码的情况下添加额外功能。例如，Dask 之所以如此强大，部分原因在于其可扩展性。例如，添加用户定义的函数和聚合使 Dask 能够被更多人使用。

# 开源项目评估的定量指标


 
作为软件开发者和数据科学家，我们常常试图使用量化指标来做出决策。软件的量化指标，无论是在开源还是闭源领域，都是一个活跃的研究领域，因此我们无法涵盖所有的量化指标。所有开源项目的量化指标都面临着一个重大挑战，那就是一旦涉及资金，这些指标就可能受到影响。因此我们建议关注定性因素，虽然这些因素更难衡量，但也更难被操纵。

这里我们介绍一些人们常尝试使用的常见指标，此外还有许多其他评估开源项目可用性的框架，包括[OSSM](https://www.timreview.ca/article/145)、[OpenSSF 安全指标](https://metrics.openssf.org/)[等等](https://scholar.google.com/scholar?hl=en&as_sdt=0%2C23&q=evaluating+open+source&btnG=)。其中一些框架表面上会生成自动化评分（如 OpenSSF），但根据我们的经验，这些收集的指标不仅可被操纵，而且经常被错误地收集^(9)。

## 发布历史

频繁的发布可能是库健康状况良好的一个标志。如果一个项目很长时间没有发布，你更有可能遇到与其他库的冲突。对于构建在`Dask`等工具之上的库，一种观察方式是看它们需要多少个月（或天）才能在`Dask`最新版本之上发布自己库的新版本。有些库不进行传统的发布，而是建议直接从源代码仓库安装。这通常是项目处于早期开发阶段的迹象，作为依赖项可能会更具挑战性^(10)。

发布历史是最容易操纵的指标之一，因为它只需要开发者进行一次发布。某些开发风格会在每次成功提交后自动创建发布，这（在我们看来）是一种**反模式**^(11)，因为你通常希望在完整发布之前有一定程度的人工测试或检查。

## 提交频率（和数量）

另一个人们常考虑的流行指标是提交频率或数量。这个指标并不合适，因为频率和数量可能因编码风格而有很大差异，而这与软件质量缺乏相关性。例如，倾向于压缩提交的开发者可能有较低的提交数量，而主要使用变基的开发者则会有较高的提交数量。

另一方面，完全没有近期提交可能表明一个项目已经"被遗弃"，如果你决定使用它，最终可能不得不维护一个分支。

## 库的使用情况

最简单的检查指标之一是看是否有人在使用某个包，可以通过查看安装量来判断。你可以从[pypistats](https://pypistats.org/)或[Google BigQuery](https://cloud.google.com/blog/topics/developers-practitioners/analyzing-python-package-downloads-bigquery)查看 PyPi 包的安装统计数据，使用[condastats 库](https://www.anaconda.com/blog/get-python-package-download-statistics-with-condastats)查看 conda 安装量。

![spwd0801](img/spwd0801.png)

###### 图 8-1\. 来自 PyPi Stats 的 Dask Kubernetes 安装统计

不幸的是，安装数量是一个嘈杂的指标，因为 PyPi 下载可能来自 CI 流水线，甚至来自有人启动了一个安装了该库但从未使用的新集群。这个指标不仅是非故意地嘈杂，而且同样的技术也可以用来人为地增加数字。

与其过度依赖包安装数量，我们喜欢寻找人们使用这些库的实际例子（例如在 GitHub 或[sourcegraph](https://sourcegraph.com/search?_ga=2.173011680.253080747.1666049881-235947563.1666049881)上搜索导入）。例如，我们可以尝试通过搜索[`(file:requirements.txt OR file:setup.py) cudf AND dask`](https://oreil.ly/gQWZY)和[`(file:requirements.txt OR file:setup.py) streamz AND dask`](https://oreil.ly/tYIJu)来大致了解有多少人在`Dask`中使用`streamz`或`cuDF`，使用 SourceGraph 搜索分别得到 72 和 33 个结果。这只能捕捉到一部分，但当我们将其与`dask`的相同查询（得到 500+）相比时，这表明在`dask`生态系统中`streamz`的使用量比`cudf`低。

寻找人们使用库的例子有其局限性，尤其是在数据处理方面。由于数据和机器学习流水线不太经常开源，对于用于这些目的的库，找到使用示例可能更难。

你可以查看的另一个使用代理指标是问题或邮件列表帖子的频率。如果项目托管在 GitHub 之类的平台上，star 数也可以是衡量使用量的有趣方式——但由于人们现在可以像购买 Instagram 点赞一样购买 GitHub star（如图 8-2 所示）——不要过分看重这个指标^(12)。

![spwd0802](img/spwd0802.png)

###### 图 8-2\. 某人出售 Github star 的示例

即使抛开购买 star 的情况，什么构成了值得"star"的项目因人而异。有些项目虽然不购买 star，但会在演讲中要求个人为他们的项目"star"，这可以迅速膨胀这个指标^(13)。

## 代码和最佳实践

软件测试对许多软件工程师来说是（或应该是）第二天性，但有时项目是在没有测试的情况下匆忙创建的。如果一个项目没有测试，而且测试大多通过，那么就很难对项目的行为方式有信心。即使在最专业的项目中，测试方面有时也会偷工减料，为项目增加更多测试可以是确保它继续以你需要的方式运行的好方法。一个好的问题是测试是否涵盖了对重要的部分。如果一个项目确实有相关测试，下一个自然的问题是它们是否被使用。如果运行测试太困难，人性往往会占上风，测试可能就不会被运行。所以一个好的步骤是看看你是否能在项目中运行测试。

###### 注意

测试覆盖率数字可能特别具有参考价值，但不幸的是，对于构建在`Dask`等系统之上的项目^(14)，获取准确的测试覆盖率信息是一个挑战。相反，这里通常需要更定性的方法。在非分布式系统中，测试覆盖率可以是一个优秀的自动计算量化指标。

我们相信大多数好的库都会有某种形式的持续集成（CI）或自动化测试，包括提议的更改（或创建拉取请求时）。你可以通过查看拉取请求标签来检查 GitHub 项目是否有持续集成。CI 对于整体减少错误非常有帮助，特别是回归错误^(15)。从历史上看，CI 的使用在某种程度上是项目偏好的问题，但随着免费工具的出现，包括 GitHub actions，许多多人软件项目现在都有某种形式的 CI。这是一种常见的软件工程实践，我们认为对于我们依赖的库来说是必不可少的。

静态类型经常被认为是一种编程最佳实践，尽管也有一些反对者。虽然数据流水线内部静态类型的优缺点争论复杂，但我们认为在库层面有`一些`类型检查是人们应该期待的。

# 结论


 
在 Dask 上构建数据（或其他）应用时，你可能需要生态系统中许多不同的工具。生态系统的各个部分以不同的速度演进，其中一些需要你投入更多精力才能有效使用。选择正确的工具，并由此选择正确的人，是项目成功的关键，而且根据我们的经验，这也决定了你的工作有多愉快。重要的是要记住，这些决定并非一成不变，但你在项目中使用某个库的时间越长，更换它往往就越困难。在本章中，你已经学会了如何评估生态系统不同组件的项目成熟度。你可以利用这一点来决定何时使用库，以及何时自己编写所需的功能。

^(1) 尽管从很多方面来说，这正是分布式系统的核心所在——从 Hadoop Map/Reduce 到 Dask，容错性因为计算机不可靠而成为我们工作的重要部分。

^(2) 牺牲正确性意味着产生错误的结果。一个"正确性"问题的例子是 Dask-On-Ray 中的 `set_index` 导致行消失，这花了大约一个月才修复[（我们认为考虑到复现它的挑战，这是相当合理的）](https://github.com/ray-project/ray/issues/20108)。有时正确性修复，就像安全修复一样，可能导致处理速度变慢，例如 MongoDB 的默认设置非常快，但 Bow 可能会丢失数据。

^(3) 我们不确定这句话的确切出处，它出现在 Shane 的董事职位声明以及 ASF 方式文档中。

^(4) 当然，对于任何被称为"X 方式"的东西，不同的人对 ASF 方式"真正"是什么有不同的理解。

^(5) 或者一个首席混蛋

^(6) Linux 内核是一个[更具挑战性的社区](https://www.zdnet.com/article/linux-developer-who-took-on-linus-torvalds-over-abuse-quits-toxic-kernel-community/)的经典例子。

^(7) 一个小型开发者社区但非常流行和成功的项目的例子是 homebrew

^(8) 无法回馈给上游开源的更改意味着每次升级时你都需要重新应用这些更改。虽然像 git 这样的现代工具稍微简化了这个过程的操作，但这可能是一个耗时的过程。

^(9) 例如，OpenSSF 报告称 Apache Spark 有未签名的发布版本，但所有发布版本实际上都是签名的。像 log4j 这样高度关键的项目被错误地评为低关键性分数，这说明了这些指标的一些局限性。

^(10) 在这些情况下，最好选择一个标签或提交来安装，这样你就不会最终得到不匹配的版本。

^(11) 快照工件是没问题的

^(12) 有一些工具试图帮助你更深入地挖掘 star 数据，包括 [`github.com/schosterbarak/ghrr`](https://github.com/schosterbarak/ghrr)，但我们仍然认为最好不要在 star 上花费太多时间或赋予太多权重。

^(13) 例如，我们可能会要求你为我们的示例仓库 [`github.com/scalingpythonml/scalingpythonml`](https://github.com/scalingpythonml/scalingpythonml) 点赞，通过这样做，我们（希望）增加 *star 的数量，而实际上不需要提高我们的质量。

^(14) 这是因为大多数检查代码覆盖率的 Python 工具假设只需要附加到一个 Python 虚拟机，然后查看代码的哪些部分被执行了。然而，在分布式系统中，情况不再如此，许多这些自动化工具无法工作。

^(15) 指某些以前工作的东西在新版本中停止工作

# 第 9 章 迁移现有分析工程

许多用户已经有当前部署的分析工作，他们希望将其迁移到 Dask。本章将讨论用户进行转换时的考虑因素、挑战和经验。本章探讨的主要迁移路径是将现有的来自其他分布式框架（如 Spark）的大数据工程迁移到 Dask。

## 为什么选择 Dask

以下是迁移到 Dask 的一些原因。

- Python 和 PyData 栈：开发人员更喜欢使用 Python 原生栈，代码风格可以始终保持 Pythonic。

- 基础设施管理开销：采用 Dask 的用户报告说运维开销更少。

- 减少数据复制：PySpark 用户经常需要将 Pandas 数据框转换为 PySpark 数据框，然后再转换回 Pandas。Dask 热烈地消除了中间步骤。

- 与 Dask API 的更好 ML 集成：futures、delayed 和 ML 集成需要开发人员维护的胶水代码更少，同时 Dask 提供的更灵活的任务图管理也带来了性能提升。

- 细粒度任务管理：Dask 的任务图在运行时实时生成和维护，用户可以同步访问任务字典。

- 调试开销：一些开发团队更喜欢 Python 中的调试体验，而不是混合的 python 和 java/scala 堆栈跟踪。

- 开发开销：Dask 中的开发步骤可以在开发人员的笔记本电脑上轻松本地完成，而不需要连接到强大的云机器来进行实验。

- 管理用户体验：Dask 可视化工具往往更美观、更直观，具有原生的 graphviz 任务图渲染。

## Dask 的局限性

Dask 尚处于起步阶段，使用 Python 数据栈执行大规模提取、转换、加载操作还相当新。Dask 存在局限性，这主要源于 PyData 栈传统上并未用于执行大规模数据工作负载。在撰写本文时，系统存在一些限制。然而，开发人员正在解决这些问题，其中许多不足之处将会得到弥补。你应该考虑的一些细粒度注意事项如下：

- Parquet 规模限制：如果 parquet 数据超过 10TB 规模，`fastparquet` 和 `pyarrow` 层面存在问题会拖慢 Dask，而且元数据管理开销会不堪重负。

- 10TB 规模及以上的 Parquet 文件的 ETL 工作负载，如果包含追加和更新等变更操作，会遇到一致性问题。

- 数据湖集成薄弱：PyData 栈传统上参与大数据世界不多，在数据湖管理（如 Apache Iceberg）方面的集成缺失。

- 高级查询优化：Spark 用户会熟悉 Catalyst 优化器，它下推谓词以优化执行器上的物理工作。Dask 目前缺少这一优化层。Spark 在早期也没有 Catalyst 引擎，目前正在进行为 Dask 构建这一功能的工作。

## 迁移路线图

虽然没有任何工程工作是线性的，但心中有路线图总是一个好主意。我们列出了迁移步骤的示例，作为团队在规划迁移时可能需要考虑的非详尽项目列表。

### 基础设施和数据

与任何分布式系统一样，两个主要考虑因素是代码和数据：我们需要工作人员拥有相同的所需 Python 包来处理给定任务，我们需要数据在正确的时间可被工作人员访问和共享。

### 集群类型


 
如果你正在考虑转换你的分析工程工作，你可能已经有一个由组织为你配置的系统。`Dask`支持许多常用的部署和开发环境，其中一些在扩展性、依赖管理和异构工作节点类型支持方面提供了更大的灵活性。我们已经在学术环境、商品云以及直接在虚拟机/容器上使用`Dask`，我们在本书附录 A 的表格中详细介绍了一些常用且受支持环境的优缺点。

根据集群的不同，你的工作节点可能比其他类型更短暂，并且在重新启动时它们的 IP 地址可能不是静态的。你应该确保为自己的集群设置准备工作节点-调度器的服务发现方法。它可以简单到只是一个它们读取的共享文件，或者更具弹性的代理。如果没有提供额外的参数，`Dask`工作节点将使用`DASK_SCHEDULER_ADDRESS`环境变量来连接。

##### 示例 9-1. 使用 Dask-Yarn 和 **skein** 在 Yarn 上部署 Dask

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

对于使用`PBS`、`Slurm`、`MOAB`、`SGE`、`LSF`和`HTCondor`等作业队列系统的高性能计算部署，你应该使用`dask-jobqueue`。

##### 示例 9-2. 使用 Slurm 上的作业队列部署 Dask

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

你可能已经拥有组织管理员设置好的共享文件系统。企业用户可能已经习惯了稳健配置的企业级分布式数据源，运行在`HDFS`、类似`S3`的 blob 存储上，`Dask`可以无缝地与之配合。`Dask`也能很好地集成网络文件系统以及 blob 存储。

我们发现一个 surprisingly 有用的用例是直接连接到`NFS`或`FTP`等网络存储。当处理学术数据集（如由其他组织直接托管的神经影像数据集）这类庞大且笨重的数据时，我们可以直接连接到源文件系统。当以这种方式使用`Dask`时，你应该测试并考虑网络超时设置。用户还应注意，目前`Dask`尚未提供连接数据湖（如`Iceberg`）的连接器。

##### 示例 9-3. 使用 Minio 读写 blob 存储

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

将现有逻辑转换到`Dask`是一个相当直观的过程。以下是一些注意事项，适用于那些来自`R`、`pandas`、`Spark`等库的用户，以及`Dask`在体验上可能有何不同，特别是在分布式设置中的读取、访问、修改和执行方面的实现差异：与其他 Python 库的使用。关于每种结构的详细讨论，请务必参考前面介绍各种`Dask`数据结构的章节。

### DataFrame 性能

如果你已经在其他平台上运行作业，很可能你已经在使用列式存储格式，如`parquet`，并在运行时读取。从`parquet`到 Python 数据类型的数据类型映射本质上是不精确的映射。在读取到任何运行时检查`dtypes`是个好主意，对`DataFrame`也同样适用。如果类型推断失败，列将默认变为`Object`。一旦你检查并确定类型推断不精确，指定`dtypes`可以显著加速你的作业。此外，对字符串、浮点数、日期时间和数组进行合理性检查始终是个好主意。在故障排除时，了解上游数据来源会很有帮助，比如`parquet`是否由`protobuf`生成，以及使用了什么编解码引擎，因为每一层都可能添加自己的特性。

当从云存储读取大文件到`DataFrame`时，在 dataframe 读取阶段提前选择列可能会很有用。来自`Spark`等其他平台的用户可能熟悉谓词下推，即使你没有明确指定所需列，它也会优化并只读取计算所需的列。`Dask`目前尚未提供这种优化。

在复杂查询之前，在`DataFrame`转换的早期设置智能索引可以加速处理。请注意，`Dask`目前尚不支持多索引。对于来自其他平台的多索引`DataFrame`，常见的解决方法是在单个拼接列上映射。

在转换阶段，由于`Dask` API 为用户提供了细粒度的分布式计算控制，因此需要注意何时将大数据通过 reduce 操作缩减为单个`pandas` dataframe。`repartition()`和`persist()`等方法是在`join()`等 shuffle 操作之前引入计算和缩减的好方法。

###### 提示

`Dask` `DataFrame`在`Pandas` `Dataframe`用户可能熟悉的方式中是不可变值的。由于无法对特定值进行内存修改，唯一的更改方式是对整个 dataframe 的整列进行 map 操作。如果你经常需要进行内存值更改，这更适合通过外部数据库来实现。

## 将 SQL 移植到 Dask

如前所述，`Spark`用户可能已有用`SQL`编写的现有逻辑。 democratize `Dask`不原生提供`SQL`引擎，开发者应该用`pandas`/`Dask` API 重新实现逻辑。如果需要健壮的关系逻辑，你应该考虑使用单独的关系数据库层，如`Postgres`，在将数据移入`Dask`运行时之前或之后。

##### 示例 9-4. 从 Postgres 数据库读取

```
df = dd.read_sql_table('accounts', 'sqlite:///path/to/your.db',
                 npartitions=10, index_col='id') 
```

最近，`fugue-sql`项目上线，为 Pydata 栈（包括`Dask`）提供了`SQL`兼容性。该项目尚处于初期阶段，但看起来很有前景。`Fugue`可以使用`DaskExecutionEngine`运行其`SQL`查询，或者你可以在你已经使用的`Dask` `DataFrame`上运行`fugue`查询。或者，你也可以在笔记本上对`dask` dataframe 快速运行`SQL`查询。以下是在笔记本中使用`fugue`的示例。

![spwd0901](img/spwd0901.png)

###### 图 9-1. 使用 Fugue SQL 在 dask dataframe 上运行 SQL

另一种方法是使用`Dask-SQL`库。该包使用`Apache Calcite`提供`SQL`解析前端，用于查询`Dask` `Dataframes`。使用该库，你可以将大多数基于`SQL`的操作传递给`dask_sql`上下文，它会被处理。该引擎处理标准的`SQL`输入如`SELECT`、`CREATE TABLE`，以及`ML`模型创建，使用`CREATE MODEL`语法。

## 部署监控


 
与许多其他分布式库一样，Dask 提供了日志功能，你可以配置将 Dask 日志发送到存储系统。具体方法因部署环境而异，也取决于是否涉及 Jupyter。

Dask 客户端公开了 `get_worker_logs()` 和 `get_scheduler_logs()` 方法，如有需要可以在运行时访问。此外，与其他分布式系统日志类似，你可以按主题记录事件，从而按事件类型轻松访问它们。

以下示例旨在说明分布式工作节点如何记录更复杂且结构化的事件。我们在集群上已有一个 Dask DataFrame，传递一些计算密集型任务，本例中是一个 softmax 函数，并记录自定义结构化事件。

##### 示例 9-5. 按主题记录日志 omi 本示例

```
from dask.distributed import Client

client = Client()
client.log_event(topic = "custom_events", msg = "hello world")
client.get_events("custom_events")
```

以下示例旨在说明如何使用分布式集群设置并记录可能更复杂的自定义结构化事件。我们在集群上有一个 Dask DataFrame，传递一些计算密集型任务，本例中是一个 softmax 函数，并记录事件，从客户端的视角检索它们。

##### 示例 9-6. 工作节点上的结构化日志记录

```
from dask.distributed import Client, LocalCluster

client = Client(cluster)  # 连接到分布式集群并覆盖默认设置

d = {'x': [3.0, 1.0, 0.2], 'y': [2.0, 0.5, 0.1], 'z': [1.0, 0.2, 0.4]}
scores_df = dd.from_pandas(pd.DataFrame(data=d), npartitions=1)

def compute_softmax(partition, axis = 0):
    """ 计算 logits 的 softmax
    :param logits: 要计算 softmax 的向量
    :param axis: 求和的轴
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
    # partition.log_event("softmax", {"start": start, "x": x, "stop": stop})
    dask.distributed.get_worker().log_event("softmax", {"start": start, "input": x, "stop": stop})
    return ret

scores_df.apply(compute_softmax, axis=1, meta=object).compute()
client.get_events("softmax")
```

# 结论

在本章中，你回顾了迁移现有分析工程工作时可能遇到的重要问题和考虑因素。你还了解了 Dask 的一些相似之处和不同之处，以及需要注意的事项。由于大规模数据工程在许多库之间往往有相似之处，人们很容易忽视细微的差异，而这些差异可能导致更大的性能或正确性问题。牢记这些因素将有助于你开启 Dask 之旅。

# 第 10 章. Dask 与 GPU 及其他特殊资源

有时，解决我们扩展问题的答案不是投入更多计算机，而是投入不同类型的资源。例如，一万只猴子试图复现莎士比亚的作品， versus 一个莎士比亚。虽然性能各有不同，但一些基准测试表明，使用 GPU 相比 CPU 可将模型训练时间提升高达 85%。延续其模块化传统，Dask 的 GPU 逻辑存在于 urs 及其周围的生态系统中。这些库可以在一组 GPU 工作节点上运行，或者在一台主机上的不同 GPU 之间并行化工作。

我们在计算机上完成的大部分工作都是在"中央处理器"（`CPU`）上进行的。图形处理器（`GPU`）最初是为显示视频而创建的，但涉及执行大量向量化浮点（例如非整数）运算。通过向量化操作，相同的操作并行应用于大量数据集，就像 `map` 一样。张量处理单元与 GPU 类似，只是不用于图形处理。

就我们的目的而言，在 Dask 中，我们可以将 GPU 和 TPU 视为专门用于卸载大型向量化计算的，但还存在许多其他类型的加速器。虽然本章大部分内容聚焦于 GPU，但相同的一般技术——尽管使用不同的库——通常也适用于其他加速器。其他类型的特殊资源包括 NVMe 驱动器、更快（或更大）的 RAM、TCP/IP 卸载、Just-a-Bunch-of-Disks 扩展端口，以及英特尔的 OPTAIN 内存。特殊资源/加速器可以改善从网络延迟到写入大文件到磁盘等各个方面。这些资源的共同点是，Dask 对它们没有内置的理解，你需要自己向 Dask 调度器提供这些信息并加以利用。

本章将探讨 Python 加速分析的现状，以及如何将这些工具与 Dask 结合使用。在本章中，你将了解哪些问题适合 GPU 加速、一些关于其他类型加速器的知识，以及如何将其应用于你的问题。

###### 警告

能够访问 GPU 的云账户和机器尤其受到互联网上某些不良分子的青睐，因为挖掘加密货币相对容易。对于那些习惯于仅处理公共数据和宽松安全控制的人来说，请将此作为审查安全流程并将运行时访问权限限制为仅需要的人的机会。否则，请准备好面对一笔巨大的云账单。

# 透明与非透明加速器

加速器大致分为两类：透明的（无需代码或更改）和非透明的优化器。加速器是否透明很大程度上取决于我们堆栈下方的某人是否已将其对我们透明化。

TCP/IP 卸载在用户空间层面通常是透明的，这意味着操作系统会为我们处理它。NVMe 驱动器通常也是透明的，通常看起来与旋转磁盘相同，只是更快。让 Dask 了解透明优化器仍然很重要，例如，磁盘密集型工作负载应该调度到具有更快磁盘的机器上。

非透明加速器包括 GPU、Optane、QAT 等。使用这些需要更改我们的代码才能利用它们。有时这可以简单到替换不同的库，但并非总是如此。许多非透明加速器需要复制我们的数据或特殊格式化才能操作。这意味着如果操作相对较快，转移到优化器反而可能使其变慢。

# 了解 GPU 或 TPU 是否有帮助

并非每个问题都适合 GPU 加速。GPU 特别擅长同时对大量数据点执行相同的计算。如果一个问题适合向量化计算，那么 GPU 很可能适合它。

一些从 GPU 加速中受益的常见问题包括：

* 机器学习
* 线性代数
* 物理模拟
* 图形处理（毫不奇怪）

GPU 不适合分支繁多的非向量化工作流，或者数据复制成本与计算成本相当或更高的工作流。

# 让 Dask 感知资源

如果你已确定你的问题适合某种特殊资源，下一步是让调度器了解哪些机器和进程拥有该资源。你可以通过向工作节点启动添加环境变量或命令行标志来实现（例如 `--resources "GPU=2"` 或 `DASK_DISTRIBUTED__WORKER__RESOURCES__GPU=2`）。


 
对于 NVIDIA 用户，`dask-cuda` 包可以为每个 GPU 启动一个工作进程，将 GPU 和线程绑定在一起以提升性能。例如，在我们配置了 GPU 资源的 Kubernetes 集群上，我们将工作进程配置为使用 `dask-cuda-worker` 启动器，如示例 10-1 所示。

##### 示例 10-1. 在 Dask Kubernetes 模板中使用 dask-cuda-worker 包

```
worker_template = make_pod_spec(image='holdenk/dask:latest',
                         memory_limit='8G', memory_request='8G',
                         cpu_limit=1, cpu_request=1)
worker_template.spec.containers[0].resources.limits["gpu"] = 1
worker_template.spec.containers[0].resources.requests["gpu"] = 1
worker_template.spec.containers[0].args[0] = "dask-cuda-worker --resources 'GPU=1'"
 Homeschooling"
worker_template.spec.containers[0].env.append("NVIDIA_VISIBLE_DEVICES=ALL")
# Or append --resources "GPU=2"
```

这里您可以看到，我们仍然添加了 `--resources` 标志，以便在混合环境中只选择 GPU 工作进程。

如果您使用 Dask 在单台计算机上的多个 GPU 上调度工作，例如使用 CUDA 的 Dask 本地模式，同样的 `dask-cuda` 包提供了 `LocalCUDACluster`，与 `dask-cuda-worker` 一样，您仍然需要手动添加资源标签，如示例 10-2 所示，但它会启动正确的工作进程并将它们绑定到线程。

##### 示例 10-2. 带有资源标签的本地 CUDACluster

```
from dask_cuda import LocalCUDACluster
from dask.distributed import Client
#NOTE: The resources= flag is important, by default the LocalCUDACluster *does not* label any resources which can make
# porting your code to a cluster where some workers have GPUs and some not painful.
cluster = LocalCUDACluster(resources={"GPU": 1})
client = Client(cluster)
```

###### 注意

对于同质集群，您可能会觉得避免标记这些资源很诱人，但除非您始终让工作进程/线程与加速器保持 1:1 的映射关系（或者所有工作进程可以同时使用该加速器），否则标记这些资源仍然是有益的。这对于不可共享（或难以共享）的资源（如 GPU/TPU）尤为重要，因为 Dask 可能会调度两个试图访问 GPU 的任务。但对于可共享的资源（如 NVMe 驱动器或 TCP/IP 卸载），如果它存在于集群的每个节点上并且始终如此，您可能可以跳过这一步。

需要注意的是，Dask 不会管理自定义资源（包括 GPU）。如果另一个进程在不询问 Dask 的情况下使用了所有 GPU 核心，对此没有任何保护措施。从某种严格意义上说，这让人联想到早期的计算时代，那时我们有"协作式"多任务处理，我们依赖于邻居的良好行为。

###### 警告

Dask 依赖于行为良好的 Python 代码，即不使用未请求的资源，并在完成后释放资源。最常见的情况是内存泄漏（包括加速和非加速的），通常 Vec 通常与 CUDA 等专业库有关，这些库在 Python 之外分配内存。这些库通常有特殊的步骤需要您在完成任务时调用，以便将资源提供给其他人使用。

# 安装库

既然 Dask 已经知道您集群上的特殊资源，现在是时候确保您的代码能够利用它们了。通常（但并非总是如此），这些加速器需要安装某种特殊库，这可能涉及较长的编译时间。在可能的情况下，从 conda 安装加速库并预先安装在工作进程上（在容器中或主机上）可以帮助减少这种开销。

对于 Kubernetes（或其他 Docker 容器用户），您可以通过制作一个预装了加速库的自定义容器来实现这一点，如示例 10-3 所示。

##### 示例 10-3. 预安装 cudf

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

然后要构建这个，我们运行以下脚本：

##### 示例 10-4. 构建自定义镜像

```
#/bin/bash
set -ex

docker buildx build -t holdenk/dask-extended  --platform linux/arm64,linux/amd64 --push . -f Dockerfile
docker buildx build -t holdenk/dask-extended-notebook  --platform linux/arm64,linux/amd64 --push . -f NotebookDockerfile
```

# 在 Dask 任务中使用自定义资源

重要的是，您要确保需要加速器的工作任务在有加速器可用的工作进程上运行。您可以在使用 Dask 调度任务时请求特殊资源，要么在 `client.submit` 中显式指定，如示例 10-5 所示，要么通过向现有代码添加注解来实现，如示例 10-6 所示。

##### 示例 10-5. 提交一个请求 GPU 的任务

```
future = client.submit(how_many_gpus, 1, resources={'GPU': 1})
```

##### 示例 10-6. 将一组操作注解为需要 GPU

```
with dask.annotate(resources={'GPU': 1}):
    future = client.submit(how_many_gpus, 1)
```

如果您从有 GPU 资源的集群迁移到没有 GPU 资源的集群，此代码将无限期挂起。后面介绍的"CPU 回退"设计模式可以缓解这个问题。

## 装饰器（包括 numba）

Numba 是一个流行的高性能 Python JIT（即时）编译库，它也支持各种加速器。大多数 JIT 代码和许多装饰器函数通常不能直接序列化，因此尝试直接用 `dask.submit` 进行 numba 处理是行不通的，如示例 10-7 所示。相反，正确的方法是包装函数，如示例 10-8 所示。

##### 示例 10-7. 装饰器难题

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

#####  clever 示例 10-8. 装饰器技巧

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

# In[ ]:

a = dask.delayed(wrapped_move_mean)(arr, 3)
```

###### 注意

示例 10-7 在本地模式下可以工作——但在扩展时不行。

## GPU


 
与 Python 中的大多数任务一样，有许多不同的库可用于 GPU 编程。这些库中的许多都支持 NVIDIA 的计算统一设备架构（CUDA），并对 AMD 新的"开放"HIP/Radeon Open Compute 模块（ROCm）接口提供实验性支持。NVIDIA 和 CUDA 率先进入市场，其采用率远高于 AMD 的 Radeon Open Compute 模块。以至于 ROCm 在很大程度上专注于将 CUDA 软件移植到 ROCm 平台。

我们不会深入探讨 Python GPU 库的世界，但你可能想查看[numba for GPUs](https://numba.readthedocs.io/en/stable/user/5minguide.xhtml#gpu-targets)、[tensorflow GPUs support](https://www.tensorflow.org/guide/gpu)、[以及 PyTorch's GPU support](https://pytorch.org/docs/stable/notes/cuda.xhtml)。

大多数具有某种形式 GPU 支持的库都需要编译大量非 Python 代码。因此，通常最好使用 `conda` 安装这些库，因为它通常具有更完整的二进制包，让你可以跳过编译步骤。

## 基于 Dask 构建的 GPU 加速

扩展 Dask 的三个主要 CUDA 库是 `cudf`（以前称为 `dask-cudf`）、"BlazingSQL"^(4) 和 `cuML`。目前这些库专注于 NVidia GPU。

**注意**

Dask 目前没有支持 OpenCL 或 HIP 集成的库。但这并不妨碍你使用支持它们的库来使用 GPU，如 Tensorflow，如前所述。

### cuDF

[cuDF](https://docs.rapids.ai/api/cudf) 是 Dask DataFrame 库的 GPU 加速版本。一些[基准测试显示性能提升了 7 倍~50 倍](https://arshovon.com/blog/cudf-vs-df/)。并非所有 DataFrame 操作都会有这样的加速。例如，如果你进行逐行操作而不是向量化类型操作，使用 `cuDF` 可能会比 Dask 的 DataFrame 库更慢。`cuDF` 支持大多数你可能使用的常见数据类型，但并非全部。

**注意**

在底层，`cuDF` 经常将工作委托给 `cuPY` 库，但由于它是由 NVIDIA 员工创建的，其重点是支持 NVIDIA 硬件，`cuDF` 不直接支持 ROCm。

### BlazingSQL

BlazingSQL 使用 GPU 加速来提供超快速的 SQL 查询。BlazingSQL 在 `cuDF` 之上运行。

**注意**

虽然 BlazingSQL 是一个很棒的工具，但它的大部分文档都损坏了。例如，在撰写本文时，主 README 中链接的示例没有一个能正确解析，而且文档站点完全离线。

### cuML

另一个用于"GPU 上流式处理"的 GPU 加速库是 `cuStreamz`，它基本上是 Dask 流式处理和 `cuDF` 的组合，我们在[Link to Come]中有更多介绍。

## 释放加速器资源

在 GPU 上分配内存往往很慢，因此许多库会保留这些资源。在大多数情况下，如果 Python 虚拟机退出，资源将被清理。最后的手段是使用 `client.restart` 重启所有工作进程。如果可能的话，最好手动管理资源——这取决于具体的库。例如，`cuPY` 用户——你可以通过调用 `free_all_blocks()` 释放使用过的块，[根据内存管理文档](https://docs.cupy.dev/en/stable Partial/stable/user_guide/memory.xhtml)。

## 设计模式：CPU 回退

CPU 回退指的是尝试使用加速器（如 GPU 或 TPU），如果加速器不可用，则"回退"到"常规"CPU 代码路径。在大多数情况下，这是一个好的设计模式，因为加速器（如 GPU）可能很昂贵，而且不一定总是可用。然而，在某些情况下，CPU 和 GPU 性能之间的差异如此之大，以至于回退到 CPU 不太可能在实际可行的时间内成功——这种情况最常出现在深度学习算法中。

面向对象和鸭子类型在某种程度上很适合这种情况，因为只要两个类实现了你正在使用的接口的相同部分，你就可以互换使用它们。然而，就像用 Dask DataFrame 替换 Pandas DataFrame 一样，这并不完美，尤其是在性能方面。

**警告**

在更好的世界里，我们可以提交请求 GPU 资源的任务，如果该任务未被调度，我们可以切换回仅 CPU 资源。不幸的是，Dask 的资源调度更接近"尽力而为"^(5)，因此我们可能会被调度到没有我们请求资源的节点上。

# 结论

专用加速器（如 GPU）可以为你的工作流带来巨大的差异。为你的工作流选择合适的加速器很重要，而且有些工作流并不适合加速。Dask 不会自动使用任何加速器，但你可以使用各种库进行 GPU 计算。这些库中的许多在创建时并没有考虑到共享计算，因此要注意意外的资源泄漏，尤其是因为 GPU 资源往往更昂贵。

^(1) 前提是莎士比亚还活着。但他已经不在了。

^(2) [`datamadness.github.io/TensorFlow2-CPU-vs-GPU#:~:text=While%20setting%20up%20the%20GPU,required%20training%20time%20by%2085%25`](https://datamadness.github.io/TensorFlow2-CPU-vs-GPU#:~:text=While%20setting%20up%20the%20GPU,required%20training%20time%20by%2085%25)。

^(3) [`distributed.dask.org/en/latest/resources.xhtml`](https://distributed.dask.org/en/latest/resources.xhtml)

^(4) 该项目可能已终止生命周期，很长时间没有提交记录，而且网站就像一个安全帽，就像那些 1990 年代的 geocities 网站。

^(5) 这一点记录不够完善，[`distributed.dask.org/en/stable/resources.xhtml`](https://distributed.dask.org/en/stable/resources.xhtml) 所以未来可能会改变。

# 附录 A. 使用 StreamZ 和 Dask 进行流式处理

本书一直专注于使用 Dask 构建批处理应用，即数据被收集或从用户提供，然后用于计算。另一组重要的用例是需要在数据可用时立即处理的情况^(1)。在数据可用时立即处理称为流式处理。

流式数据管道和分析正变得越来越流行，因为人们对数据驱动产品有更高的期望。想想当银行交易可能需要数周才能结算时你的感受，这可能显得过于古老和缓慢。或者如果你在社交媒体上屏蔽某人，你希望该屏蔽立即生效。虽然 Dask 擅长交互式分析，但我们认为它（目前）不擅长对用户查询的交互式响应^(2))。

流式作业与批处理作业在许多重要方面有所不同。它们往往有更快的处理时间要求，而且作业本身通常没有明确的终点（除了公司或服务关闭时）。一种"小型"批处理作业可能无法满足的情况包括动态广告（10 到 100 毫秒）。许多其他数据问题可能处于边界，比如推荐系统，你希望根据用户交互来更新它们，但几分钟的延迟可能（大部分情况下）是可以接受的。


 
 正如在[Link to Come]中讨论的，Dask 的流式组件似乎比其他组件使用频率更低。Dask 中的流式处理在某种程度上是事后添加的^(3)，在某些地方和某些时候你可能会注意到这一点。这在加载和写入数据时最为明显——所有数据都必须经过主客户端程序，然后再进行分散（scatter）或收集（collect）。

###### 警告

StreamZ 目前无法处理超过客户端计算机内存容量的每批数据。

在本附录中，你将了解 Dask 流式处理的设计基础、其局限性，以及它与其他一些流式系统的比较。

###### 注意

截至撰写本文时，StreamZ 在许多地方尚未实现 `ipython_display`，这可能会在 Jupyter 中导致类似错误的消息。你可以忽略这些消息（它会回退到 `repr`）。

# 在 Dask 上开始使用 StreamZ

StreamZ 的安装非常简单。它可以从 PyPi 获取，你可以直接 `pip` 安装它，不过与所有库一样，你必须在所有工作节点上使其可用。安装 StreamZ 后，你只需要创建一个 Dask 客户端（即使在本地模式下）并导入它，如示例 A-1 所示。

##### 示例 A-1. StreamZ 入门

```
import dask
import dask.dataframe as dd
from streamz import Stream
from dask.distributed import Client

client = Client()
```

###### 注意

当存在多个客户端时，StreamZ 会使用最近创建的 Dask 客户端。

# 流式数据源与数据汇

到目前为止，本书中我们已经从本地集合或分布式文件系统加载数据。虽然这些当然可以作为流式数据的来源（有一些限制），但流式领域中还存在一些额外的数据源。流式数据源的特点是它们没有明确的终点，因此行为更像生成器而不是列表。流式数据汇在概念上类似于生成器的消费者。

###### 注意

StreamZ 对数据汇（或写入目标）的支持有限，这意味着在许多情况下，你需要使用自己的函数以流式方式将数据写回。

一些流式数据源能够"重放"或"回溯"已发布的消息（在可配置的时间段内），这对于基于重新计算的容错方法特别有用。两种流行的分布式数据源（和数据汇）是 Apache Kafka 和 Apache Pulsar，它们都具有回溯先前消息的能力。一个缺乏此能力的流式系统示例是 RabbitMQ。

StreamZ 的 API 文档涵盖了支持的[数据源](https://streamz.readthedocs.io/en/latest/api.xhtml#sources)；为简单起见，这里我们将重点放在 Apache Kafka 和本地可迭代数据源上。StreamZ 在头进程（head process）中完成所有加载，然后你必须对结果进行"分散"（scatter）。加载流式数据应该看起来很熟悉，加载本地集合如示例 A-2 所示，Kafka 如示例 A-3 所示。

##### 示例 A-2. 加载本地迭代器

```
local_stream = Stream.from_iterable(
    ["Fight",
     "Flight",
     "Freeze",
     "Fawn"])
dask_stream = local_stream.scatter()
```

##### 示例 A-3. 从 Kafka 加载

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

在这两个示例中，StreamZ 将从最近的消息开始读取。如果你想让 StreamZ 回到存储消息的开头，你需要添加 ``。

###### 警告

StreamZ 仅在单个头进程上读取，这是你在扩展时可能遇到瓶颈的一个地方。

与本书其余部分一样，我们假设你正在使用现有的数据源——如果不是这种情况，我们鼓励你查看 Apache Kafka 或 Apache Pulsar 文档（以及 Kafka 适配器），以及来自 Confluent 的云服务。

# 词频统计

没有词频统计的流式处理章节是不完整的，但需要注意的是，我们的流式词频统计——除了数据加载的限制外——无法以分布式方式执行聚合。

##### 示例 A-4. 流式词频统计示例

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

在上面的示例中，你可以看到 StreamZ 的一些当前限制，以及一些熟悉的概念（如 `map`）。如果你想了解更多，完整的 [StreamZ API 在此介绍](https://streamz.readthedocs.io/en/latest/api.xhtml)，不过根据我们的经验，某些组件在非本地流上会随机无法工作。

# Dask 流式处理上的 GPU 管道

如果你正在使用 GPU，[cuStreamz](https://anaconda.org/rapidsai/custreamz) 项目简化了 `cuDF` 与 `Streamz` 的集成。`cuStreamz` 使用了许多自定义组件来提升性能，例如将数据从 Kafka 直接加载到 GPU，而不必先落入 Dask DataFrame 再进行转换。`cuStreamz` 还实现了自定义版本的检查点机制，比默认的 `Streamz` 项目更加灵活。该项目背后的开发人员（主要是受雇于希望向你销售更多 GPU 的公司）[声称最高可达 11 倍的速度提升](https://medium.com/rapids-ai/detecting-malicious-iot-network-traffic-using-rapids-forest-inference-library-and-custreamz-7d953f215588)。

# 限制、挑战与变通方案

大多数流式系统都有某种形式的状态检查点，允许流式应用程序在"主"控制程序失败时从最后一个检查点重新启动。`StreamZ` 的检查点技术仅限于不丢失任何未处理的记录，但累积的状态可能会丢失。如果你正在构建随时间累积的状态，你需要自己构建状态检查点/恢复机制。这一点尤为重要，因为在足够长的时间窗口内遇到单点故障的概率约为 100%，而流式应用程序通常旨在无限期运行。

这种无限期运行时间带来了许多其他挑战。小的内存泄漏会随时间累积，但你可以通过定期重启工作节点来缓解它们。

执行聚合的流式程序通常会遇到"延迟到达数据"的问题。这意味着，虽然你可以按自己的方式定义窗口，但可能会有*应该*属于该窗口的记录，但未能及时到达处理程序。`StreamZ` 没有内置的延迟到达数据解决方案。你的选择是在进程内部手动跟踪状态（并将其持久化到某处）、忽略延迟到达的数据，或使用支持延迟到达数据的其他流处理系统（包括 kSQL、Spark 或 Flink）。


 
 在某些流式应用中，消息被"恰好一次"处理非常重要（例如银行账户示例）。由于故障时会重新计算，Dask 通常不太适合这种情况。这同样适用于 Dask 上的 StreamZ，其中唯一的选择是"至少一次"执行。你可以通过维护进程外状态（如数据库）来记录已处理的消息并避免重复消息来解决这个问题。

# 结论

在我们看来，StreamZ 与 Dask 的结合在支持 Dask 内部流式数据方面已经有了一个有趣的开端。其当前的局限性使其最适合于少量流式数据传入的场景。话虽如此——在许多情况下，流式数据的数量远小于批处理数据，而能够在一个系统中同时处理两者可以避免代码或逻辑的重复。如果 StreamZ 不能满足你的需求，还有许多其他 Python 流式系统可供选择。你可能想要了解的 Python 流式系统包括 Ray streaming、Faust 或 PySpark。根据我们的经验，Apache Beam 的 Python API 比 StreamZ 有更大的成长空间。

^(1) 尽管 generally with some (hopefully small) delay

^(2) While these are both "interactive" the expectation of someone going to your website and placing an order versus a data scientist trying to come up with a new advertising campaign are very different.

^(3) The same is true for Spark Streaming, but Dask's streaming is even less integrated than Spark's streaming.

# 关于作者

`Holden Karau` 是一位酷儿跨性别加拿大人，Apache Spark 提交者，Apache 软件基金会成员，以及活跃的开源贡献者。作为一名软件工程师，她曾在 Apple、Google、IBM、Alpine、Databricks、Foursquare 和 Amazon 从事各种分布式计算、搜索和分类问题。她毕业于滑铁卢大学，获得计算机科学学士学位。在软件之外，她喜欢玩火、焊接、骑滑板车、吃肉汁奶酪薯条和跳舞。

`Mika Kimmins` 是一名数据工程师、分布式系统研究员和机器学习顾问。作为 Apple 的 Siri 数据工程师、学者以及非营利工程人员，她从事过各种自然语言处理、语言建模、强化学习和大规模机器学习流水线工作。她拥有哈佛大学的工程科学硕士学位和工商管理硕士学位，以及多伦多大学的计算机科学和数学学士学位。作为一名韩裔加拿大裔美国跨性别女性，Mika 积极参与基于数据的酷儿医疗保健倡导，为计算机科学本科生提供建议，并努力保持她的志愿急救员课程的时效性。她的爱好包括花样滑冰、空中艺术和缝纫。
