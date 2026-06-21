 
 ![](img/cover.png)

![](img/cover.png)

# 使用 Dask 扩展 Python

Holden Karau 和 Mika Kimmins 著

版权所有 © 2023 Holden Karau 和 Mika Kimmins。保留所有权利。

在美国印刷出版。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数图书还提供在线版本（[`oreilly.com`](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 *corporate@oreilly.com*。

* 策划编辑：Nicole Butterfield
* 开发编辑：Virginia Wilson
* 生产编辑：Gregory Hyman
* 版式设计：David Futato
* 封面设计：Karen Montgomery
* 插图：Kate Dullea
* 2023 年 7 月：第一版

## 早期版本修订历史

* 2022-03-09：第一版发布
* 2022-08-XX：第二版发布

发布详情参见 [`oreilly.com/catalog/errata.csp?isbn=9781098119874`](http://oreilly.com/catalog/errata.csp?isbn=9781098119874)。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Scaling Python with Dask*、封面图片及相关商业外观均为 O'Reilly Media, Inc. 的商标。

本作品中表达的观点仅代表作者个人观点，不代表出版商的观点。虽然出版商和作者已本着善意努力确保本作品中包含的信息和说明准确无误，但出版商和作者不对任何错误或遗漏承担责任，包括但不限于因使用或依赖本作品而造成的损害。使用本作品中包含的信息和说明的风险由您自行承担。如果本作品包含或描述的任何代码示例或其他技术受开源许可证或他人的知识产权约束，您有责任确保您的使用符合此类许可证和/或权利。

978-1-098-11987-4

# 第 1 章. Dask 是什么？

Dask 是一个用于 Python 并行计算计算的框架，可从单台机器的多核扩展到拥有数千台机器的数据中心。它既有底层任务 API，也有更高级的数据导向 API。底层任务 API 为 Dask 与各种 Python 库的集成提供支持。拥有公开 API 使得围绕 Dask 的各种用例的工具生态系统得以发展。

Continuum Analytics，现称为 Anaconda Inc，发起了由 DARPA 资助的开源 [BLAZE 项目](https://blaze.readthedocs.io/en/latest/index.xhtml)，该项目已演变为 Dask。Continuum 参与开发了许多 Python 数据分析领域的重要库，甚至会议。Dask 仍然是一个开源项目，其大部分开发工作现在由 [Coiled](https://coiled.io/) 支持。

Dask 在分布式计算生态系统中独树一帜，它集成了流行的数据科学、并行和科学计算库。Dask 对不同库的集成使开发者能够在规模上重用他们现有的大部分知识。您还可以经常以最小的改动重用部分代码。

## 为什么需要 Dask？

Dask 简化了用 Python 编写的分析和机器学习代码的扩展，使您能够处理更大、更复杂的数据和问题。虽然"大数据"这个词现在可能不如几年前那么流行，但问题的数据规模并没有变小，计算和模型的复杂性也没有降低。Dask 让您主要使用您已经习惯的现有接口（例如 `pandas` 和 `multiprocessing`），同时超越单核甚至单台机器的规模。

> **注意**
> 
> 另一方面，如果您的所有数据都能装入笔记本电脑的内存，并且您能在泡一杯您最喜欢的热饮之前完成分析，那么您可能还不需要 Dask。

## Dask 在生态系统中处于什么位置？

Dask 为多个传统的独立工具提供了可扩展性。它最常用于扩展 Python 数据库，如 `pandas` 和 `NumPy`。Dask 扩展了现有的扩展工具，如 `multiprocessing`，使它们能够突破单台机器的当前限制，扩展到多台机器。

Dask 的大部分威力来自于构建在其之上的工具和库，它们融入数据处理生态系统的各个部分（如 BlazingSQL）。您的背景和兴趣自然会塑造您最初看待 Dask 的方式，因此在以下小节中，我将简要讨论如何使用 Dask 解决不同类型的问题，以及它与一些现有工具的比较。

### 大数据

与许多替代方案相比，Dask 具有更好的 Python 库集成和更低的任务开销。现有的大数据工具，如 `PySpark`，拥有更多的数据源和优化器（如谓词下推），但每任务的开销更高。Dask 的低开销主要是因为其余 Python 大数据生态系统主要构建在 Java 虚拟机（`JVM`）之上。这些工具具有查询优化器等高级功能，但代价是在 `JVM` 和 Python 之间复制数据。

与许多其他传统大数据工具（如 `Spark`、`Hadoop` 等）不同，Dask 将本地模式视为一等公民。传统大数据生态系统将本地模式用于测试，而 Dask 则专注于在单节点上运行时具有良好的性能。

另一个显著的文化差异来自打包方式，许多"大数据"项目将所有内容打包在一起（例如，`Spark SQL`、`Spark Kubernetes` 等一起发布）。Dask 采取更模块化的方法，其组件遵循各自的开发和发布节奏。Dask 的方法可以更快地迭代，代价是库之间偶尔会出现不兼容。

### 数据科学

数据科学生态系统中最流行的 Python 库之一是 `pandas`。Apache `Spark` 是最流行的分布式数据科学工具之一。它支持 Python 和 `JVM` 语言。`Spark` 最初尝试的 DataFrame 更接近 SQL，而不是您可能认为的 DataFrame。虽然 `Spark` 已开始通过 [Koalas 项目](https://koalas.readthedocs.io/en/latest/) 集成 `pandas` 支持，但在我看来，Dask 对数据科学库 API 的支持是最好的之一。^[1] 除了 `pandas` 的 API 之外，Dask 还支持扩展 `NumPy`、`scikit-learn` 和其他数据科学工具。

> **注意**
> 
> Dask 可以扩展以支持 `NumPy` 和 `pandas` 之外的数据类型，GPU 支持就是通过 `cuDF` 实现的。

### 并行 to 分布式 Python

并行 Python 涵盖了从 `multiprocessing` 到 `Celery` 的各种工具。^[2] Dask 使您能够指定任意的依赖关系图并并行执行它们。在底层，这种执行可以由单台机器（通过线程或进程）支持，也可以分布在多个工作节点上。

> **注意**
> 
> 许多大数据工具都有类似的底层任务 API，但它们是内部的，不对外公开供我们使用，也没有针对故障进行保护。

### Dask 社区库

Dask 的真正威力来自于围绕它构建的生态系统。不同的库构建在 Dask 之上，使您能够在同一框架中使用多种工具。这些社区库之所以如此强大，部分原因在于低层和高层 API 的组合，这些 API 不仅可用于第一方开发。

#### 加速 Python

您可以通过几种不同的方式加速 Python，从代码生成（如 `Numba`）到用于特殊硬件的库，如 NVidia 的 `CUDA`（以及 `cuDF` 等包装器）、AMD 的 `ROCm` 和 Intel 的 `MKL` 库。


 
Dask 本身并不是一个用于加速 Python 的库，但你可以将它与加速 Python 工具结合使用。为了便于使用，一些社区项目将加速工具与 Dask 集成，例如 `cuDF` 和 `dask-cuda`。在使用加速 Python 工具与 Dask 配合时，你需要注意构建代码的结构，以避免序列化错误（参见 [Link to Come]）。

#### SQL 引擎

Dask 本身没有 SQL 引擎；然而，[dask-sql](https://dask-sql.readthedocs.io/en/latest/) 和 [BlazingSQL](https://github.com/BlazingDB/blazingsql) 都使用 Dask 来提供分布式 SQL 引擎。`dask-sql` 使用了流行的 Apache Calcite 项目，该项目为许多其他 SQL 引擎提供支持。`BlazingSQL` 将 Dask DataFrame 扩展为支持 GPU 操作的 DataFrame。`cuDF` DataFrame 具有稍有不同的表示形式。Apache Arrow 使得 Dask DataFrame 与 `cuDF` 之间的转换变得简单直接。

> **提示**
>
> `dask-sql` 可以从 Dask 无法读取的 Hadoop 生态系统部分读取数据（例如，Hive）。

#### 工作流调度

如上所述，你可以在 Dask 中指定任意图，如果你愿意，也可以使用 Dask 本身来编写工作流。你可以调用系统命令并解析其结果，但仅仅因为你能做某事并不意味着它会变得有趣或简单。

大数据生态系统中工作流调度的家喻户晓的名字^(3) 是 Apache Airflow。虽然 Airflow 拥有出色的算子集合，使得表达复杂任务类型变得容易，但它以难以扩展而臭名昭著^(4)。Dask 可以用于运行 [Airflow 任务](https://airflow.apache.org/docs/apache-airflow/1.10.1/howto/executor/use-dask.xhtml)。或者，它可以作为其他任务调度系统（如 [Prefect](https://github.com/prefecthq/prefect)）的后端。Prefect 旨在为 Dask 带来类似 Airflow 的功能，并配备大型预定义任务库。由于 `prefect` 从一开始就使用 Dask 作为执行后端，因此它比在 Dask 上的 Airflow 具有更紧密的集成和更低的开销。

> **注意**
>
> 很少有工具涵盖所有相同的领域，其中最相似的工具是 Ray。Dask 和 Ray 都公开了 Python API，并在需要时提供底层扩展。有一个 [GitHub issue](https://github.com/ray-project/ray/issues/642)，两个系统的创建者在其中比较了它们的异同。从系统角度来看，Ray 和 Dask 之间最大的区别在于状态处理、容错能力以及集中式与分散式调度。Ray 用 C++ 实现了更多的逻辑，这可以带来性能优势，但也更难阅读。从用户角度来看，Dask 更侧重于数据科学，而 Ray 强调分布式状态和 actor 支持。Dask 可以使用 Ray 作为调度后端。^(5)

## Dask 不是什么

虽然 Dask 功能众多，但它并不是你挥一挥就能让代码变快的魔杖。在某些地方，Dask 具有 largely 兼容的即插即用 API，但误用它们可能导致执行速度变慢。Dask 不是代码重写或 JIT 工具，相反，Dask 允许你将这些工具扩展到集群上运行。Dask 专注于 Python，可能不是扩展与 Python 集成不紧密的语言（如 Go）的合适工具。Dask 没有内置的目录支持（例如，Hive 或 Iceberg），因此从存储在其中的表读取和写入数据可能会带来挑战。

## 结论

Dask 是扩展你的分析 Python 代码的可选方案之一。它涵盖了各种部署选项（从单台计算机上的多个核心到数据中心）。与许多类似领域的其他工具相比，Dask 采用模块化方法，这意味着花时间了解其周围的生态系统和库至关重要。扩展软件的正确选择取决于你的代码、生态系统、数据消费者以及项目的数据源。我希望我已经说服你值得花点时间尝试一下 Dask，这将在下一章中进行。

^(1) 当然，观点各不相同，例如，[*https://tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c*](https://tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c) 与 [*https://databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.xhtml*](https://databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.xhtml) 与 [*https://coiled.io/blog/dask-as-a-spark-replacement/*](https://coiled.io/blog/dask-as-a-spark-replacement/)。

^(2) Celery 是一个异步任务队列，它也会拆分和分发工作，但比 Dask 更底层，不具备 Dask 所拥有的高级便利性。

^(3) 假设是一个相当极客的家庭。

^(4) 每小时一千个任务需要大量的调优和手动考虑；参见 [*https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec*](https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec)

^(5) 或者换个角度，Ray 能够使用 Dask 来提供数据科学功能。

# 第 2 章. Dask 入门

我很高兴你决定通过尝试来探索 Dask 是否适合你。在本章中，我们将重点介绍如何在本地模式下开始使用 Dask。利用这一点，我们将探索一些更直接的并行计算任务（包括大家最喜欢的，词频统计 :p）。

## 本地安装 Dask

本地安装 Dask 相当简单。如果你想开始在多台机器上运行，通常从 conda 环境（或 virtualenv）开始会更容易。这让你可以通过运行 `pip freeze` 来了解你依赖哪些包，以确保在需要扩展时它们都在所有工作节点上。

虽然你可以直接 `pip install -U dask`，但我更喜欢使用 conda 环境，因为这样可以更容易地将 Python 版本与集群上的版本匹配，从而允许我直接将本地机器连接到集群。^(1) 如果你的机器上没有 conda，[Miniforge](https://github.com/conda-forge/miniforge/releases) 是在多个平台上快速安装 conda 的好方法。在新的 conda 环境中安装 Dask 如 示例 2-1 所示。

#### 示例 2-1. 在新的 conda 环境中安装 Dask

```
conda create -n dask python=3.8.6  mamba -y
conda activate dask
mamba install --yes python==3.8.6 cytoolz dask==2021.7.0 numpy pandas==1.3.0 beautifulsoup4 requests
```

> **注意**
>
> 你不一定需要在本地安装 Dask，尽管你可能会想要这样做。有一个 [带有 dask 的 binderhub 示例](https://mybinder.org/v2/gh/dask/dask-examples/main?urlpath=lab)，以及包括 [来自 Dask 的创建者](https://cloud.coiled.io/) 在内的分布式选项，你可以用来运行 Dask，还有其他提供商如 [Saturncloud](https://saturncloud.io/)。也就是说，即使你最终使用这些服务，我也建议在本地安装 Dask。

## Hello Worlds

现在你已经本地安装了 Dask，是时候尝试通过各种 API 提供的 "Hello World" 版本了。启动 Dask 有许多不同的选项。现在，你应该使用 `LocalCluster`，如 示例 2-2 所示。

#### 示例 2-2. 使用 LocalCluster 启动 Dask

```
import dask
from dask.distributed import Client
client = Client() # 这里我们可以指定集群，默认为本地模式
```

### 任务 Hello World


 
Dask 的核心构建块之一是 `dask.delayed`，它允许你以并行和可选分布式的方式运行函数。当你用 `dask.delayed` 包装一个函数并用 `dask.submit` 调用它时，你会得到一个"延迟"对象，代表期望的计算。Dask 是惰性求值的，因此它不会立即开始计算延迟函数，直到需要时才会执行。你可以将 Delayed 转换为 future，它代表任务及其值，使用 `dask.submit`。你可以使用 `dask.compute` 来获取这个（或多个）延迟对象或 future 的值。

#### 睡眠任务

虽然这是人为设计的例子，但一个简单的方法是编写一个故意放慢的函数，比如 `slow_task`，它会调用 sleep。然后你可以通过将函数映射到几个元素上，比较使用和不使用 `dask.delayed` 时 Dask 的性能，如下所示：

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

当我运行上述示例时，得到 `In sequence 20.01662155520171, in parallel 6.259156636893749`，这表明 Dask 可以并行运行部分任务，但不是全部。^(2)

#### 嵌套任务

`dask.delayed` 的一个巧妙之处在于，你可以在其他任务内部启动任务。^(3) 一个直观的真实世界例子是网络爬虫，当你访问一个网页时，你希望获取该页面上的所有链接。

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

### 分布式集合

除了底层任务 API 之外，Dask 还有分布式集合。这些集合使你能够处理无法放入单台机器的数据，并自然地在其上进行分布式工作。Dask 有一个无序集合称为"bag"，以及一个有序集合称为"array"。Dask array 旨在实现部分 `ndarray` 接口，而 bag 更侧重于函数式编程（例如，`map` 和 `filter` 等操作）。你可以从文件加载 Dask 集合，将本地集合分布式化，或者将 `dask.delayed` 任务的结果转换为集合。

#### Dask 数组

Dask 数组允许你超越单台计算机的内存甚至磁盘容量限制。许多标准的 numpy 操作开箱即用，包括平均值和标准差等聚合操作。Dask Array 中的 `from_array` 函数将本地类数组集合转换为分布式集合。示例 2-3 展示了如何从本地数组创建分布式数组，然后计算平均值。

##### 示例 2-3. 创建分布式数组并计算平均值

```
import dask.array as da
distributed_array = da.from_array(list(range(0, 1000)))
avg = dask.compute(da.average(distributed_array))
```

与所有分布式集合一样，Dask 数组中昂贵的操作与本地数组中昂贵的操作并不相同。在下一章中，你将了解更多关于 Dask 数组的实现方式，并希望能更好地理解它们的性能。

从本地集合创建分布式集合有一个限制，即初始集合必须能够放入单台计算机。你可能会问自己"何必麻烦呢？"，但仍然有几个好处。其中一些是并行操作，另一个是与较小的集合与较大的集合进行连接，以及从小变大的集合，比如网络爬虫。我将在后面的章节中介绍如何将更大的集合加载到 Dask 中。

#### Dask Bag 和词频统计

Dask Bag 比 Dask Array 实现了更多的函数式编程接口。大数据的"hello world"是词频统计，这用函数式编程接口更容易实现。既然你已经创建了爬虫函数，你可以使用 示例 2-4 中的 `from_delayed` 函数将其输出转换为 Dask bag。

##### 示例 2-4. 将爬虫函数的输出转换为 Dask bag

```
import dask.bag as db
githubs = ["https://github.com/scalingpythonml/scalingpythonml", "https://github.com/dask/distributed"]
initial_bag = db.from_delayed(map(crawl, githubs))
```

现在你有了 Dask bag 集合，你可以在其上构建大家最喜欢的"词频统计"示例。第一步是将文本 bag 转换为单词 bag，你可以使用 `map` 来实现（示例 2-5）。有了单词 bag 后，你可以使用 Dask 内置的 `frequency` 方法（示例 2-6），或者使用函数式转换编写自己的 `frequency` 方法（示例 2-7）。

##### 示例 2-5. 将文本 bag 转换为单词 bag

```
words_bag = initial_bag.map(lambda url_contents: url_contents[1].split(" ")).flatten()
```

##### 示例 2-6. Dask 内置的 `frequency` 方法

```
dask.compute(words_bag.frequencies())
```

##### 示例 2-7. 使用函数式转换编写自定义 `frequency` 方法

```
def make_word_tuple(w):
    return (w, 1)

def get_word(word_count):
    return word_count[0]

def sum_word_counts(wc1, wc2):
    return (wc1[0], wc1[1] + wc2[1])

word_count = words_bag.map(make_word_tuple).foldby(get_word, sum_word_counts)
```

在 Dask bag 上，`foldby`、`frequency` 和许多其他归约操作返回单个分区的 bag，意味着归约后的数据需要能放入单台计算机。Dask DataFrame 以不同的方式处理归约，没有同样的限制。

### Dask DataFrame（Pandas / 人们希望大数据的样子）

Pandas 是最受欢迎的 Python 数据库之一，Dask 有一个 DataFrame 库，实现了大部分 pandas API。得益于 Python 的鸭子类型，你通常可以用 Dask 的分布式 DataFrame 库替代 pandas。并非所有 API 都能完全同样工作，有些部分尚未实现，因此请确保你有良好的测试覆盖。

#### 警告

你对 pandas 中什么慢什么快的直觉并不能直接套用。我们将在 [Link to Come] 中进一步探讨这一点。

为了说明如何使用 Dask DataFrame，我们将重新设计上一节的词频统计示例，使用 Dask 的 DataFrame。与 Dask 的其他集合一样，你可以从本地集合、future 或分布式文件创建 Dask DataFrame。既然你已经创建了爬虫函数，你可以像之前一样，使用 示例 2-4 中的 `from_delayed` 函数将其输出转换为 Dask bag。你可以使用 pandas API 如 `explode` 和 `value_counts`，而不是使用 `map` 和 `foldby`，如 示例 2-8 所示。


 
 ##### 示例 2-8. DataFrame 词频统计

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

既然你已经在本地机器上运行了 Dask，如果你愿意，可以跳转到[链接待补充]查看不同的部署机制。在大多数情况下，你可以在本地模式下运行示例，尽管有时会稍慢一些或规模较小。不过，下一章将探讨 Dask 的核心概念，其中一些概念在集群上更容易进行实验。

^(1) 以这种方式部署 Dask 应用程序存在一些缺点，如[链接待补充]中所讨论的，但这可以作为一种出色的调试技术。

^(2) 当我在集群上运行此操作时，性能反而更差，因为与较小的延迟相比，将任务分发到远程计算机会产生额外开销。

^(3) 如果你来自 Apache Spark，这一点非常不同，因为只有驱动节点/头节点才能启动任务。

# 第 3 章. 了解 Dask 工作原理的必备知识

既然你已经用 Dask 运行了最初的几个任务，现在是时候了解一下幕后发生的事情了。根据你是在本地使用 Dask 还是以分布式方式使用，其行为可能会有所不同。虽然 Dask 在抽象化多线程或多服务器运行的许多细节方面做得很好，但扎实掌握 Dask 的工作原理将帮助你更好地决定如何使用它以及何时使用它。

### 执行后端

Dask 有许多不同的执行后端，不过我发现将它们分为两组来思考最为简单：本地和分布式。使用本地后端时，你的规模受限于单台计算机的处理能力。本地后端还具有避免网络开销、更简单的库管理以及成本优势^(1)。

#### 本地后端

Dask 的三个本地后端是单进程、多线程和多进程。单进程后端没有并行性，主要用于验证问题是否由并发引起。多线程和多进程后端适用于数据量较小，或者复制数据的成本高于计算时间的问题。

#### 提示

如果你没有配置特定的本地后端，Dask 会根据你使用的库来选择后端。

本地多线程调度器能够避免序列化数据和进程间通信的开销。多线程后端适用于大部分计算发生在原生代码中、Python 之外的场景。许多数值计算库都是如此，例如 `pandas` 和 `numpy`。如果你属于这种情况，可以在配置中将 Dask 设置为使用多线程：

##### 示例 3-1. Dask 使用多线程

```
dask.config.set(scheduler='threads')
```

本地多进程后端比多线程有一些额外的开销，尽管在 Unix 和类 Unix 系统上可以减少^(2)。多进程后端通过启动独立进程来规避 Python 的全局解释器锁。启动新进程比启动新线程更昂贵，而且 Dask 需要对在进程之间移动的数据进行序列化^(3)。

##### 示例 3-2. Dask 使用多进程

```
dask.config.set(scheduler='processes')
```

如果你在 Unix 系统上运行，可以使用 `"forkserver"`，这将减少启动每个 Python 解释器的开销^(4)。使用 forkserver 不会减少通信开销。

##### 示例 3-3. Dask 使用多进程 Forkserver

```
dask.config.set({"multiprocessing.context": "forkserver", "scheduler": "processes"})
```

Dask 的本地后端是为性能而设计的，而不是为了测试你的代码是否能在分布式调度器上工作。要测试你的代码能否远程运行，你应该使用带有 `"LocalCluster"` 的 Dask 分布式调度器。

#### 分布式（Dask 客户端）

Dask 有一个分布式调度器后端，可以与多种不同类型的集群通信，包括 `"LocalCluster"`。每种集群类型都在其自己的库中得到支持，`DaskClient` 会接收并调度一个调度器和工作节点。

Dask 客户端是你进入 Dask 分布式调度器的入口点。在[链接待补充]中，我们将使用带有 Kubernetes 集群的 Dask，如果你有其他类型的集群或想要了解更多细节，请参阅[链接待补充]。

### 库与依赖项

Dask 之所以如此强大，部分原因在于它所处的 Python 生态系统。虽然 Dask 会对我们的代码进行 pickle 序列化并发送到工作节点，但这不包括我们使用的库^(5)。要能够利用该生态系统，你需要能够使用额外的库。在探索阶段，随着你发现需要哪些包，在运行时安装包是很常见的。

`PipInstall` 工作节点插件接收一个包列表，并在运行时在所有工作节点上安装它们。回顾前面的爬虫示例，要安装 `bs4`，你可以调用 `distributed.diagnostics.plugin.PipInstall(["bs4"])`。Dask 启动的任何新工作节点都需要等待该包安装完成。`PipInstall` 插件非常适合快速原型设计，当你正在发现需要哪些包时。你可以将 `PipInstall` 视为在笔记本中替代 `!pip install` 的方案，而不是使用虚拟环境。

为了避免每次启动新工作节点时都要安装包的缓慢，你应该尝试预先安装你的库。每个集群管理器（例如 YARN、Kubernetes、Coiled、Saturn 等）都有自己的依赖管理方式。这可以是运行时或设置时预先安装包。不同集群管理器的具体细节在[链接待补充]中介绍。

例如，对于 Kubernetes，默认的启动脚本会检查一些关键环境变量（`EXTRA_APT_PACKAGES`、`EXTRA_CONDA_PACKAGES` 和 `EXTRA_PIP_PACKAGES`）的存在，结合自定义的工作节点规格，可以在运行时添加依赖项。其中一些，如 Coiled 和 Kubernetes，允许在构建工作节点镜像时添加依赖项。其他的，如 YARN，使用预先分配的 conda/虚拟环境打包。

#### 警告

在所有工作节点和客户端上安装相同版本的 Python 和库非常重要。不同版本的库可能导致彻底的失败，或者更微妙的数据正确性问题。

## Dask 的诊断用户界面

了解你的程序正在做什么时，你首先应该查看的地方之一就是 Dask 的诊断 UI。该 UI 允许你看到 Dask 正在执行什么、工作线程/进程/计算机的数量、内存利用率信息等等。如果你在本地运行 Dask，你很可能会在 `http://localhost:8787` 找到该 UI。

如果你使用 Dask 客户端连接到集群，UI 将在调度器节点上运行。你可以从 `client.dashboard_link` 获取仪表盘的链接。

#### 提示

对于远程笔记本用户，调度器节点的主机名可能无法直接从你的计算机访问。一种选择是使用 jupyter 代理，例如我通过访问 `https://jupyter.pigscanfly.ca/user/holdenk/proxy/dask-jovyan-4c81d51e-3.jhub:8787/status` 来访问端点 `dask-jovyan-4c81d51e-3.jhub:8787/status`。


 
 本章示例运行期间 Dask UI 如图 3-1 所示。

![DaskUI](img/DaskUI.png)

#### 图 3-1. Dask UI

该 UI 允许你查看 Dask 正在执行的操作、工作人员上存储的内容，以及浏览执行图。我将在"可视化"部分更深入地 revisit 执行图。

### 序列化与 Pickling

分布式和并行系统依赖序列化（在 Python 中有时称为 pickling）来在进程之间共享数据和函数/代码。Dask 使用多种序列化技术来匹配不同的用例，并在默认方案无法满足需求时提供按类扩展的钩子。

Cloudpickle 负责序列化 Dask 中的函数和通用 Python 类型。大多数 Python 代码并不依赖函数序列化，但集群计算通常需要。Cloudpickle 是专为集群计算设计的项目，能够序列化和反序列化比 Python 内置 pickle 更多的函数。

#### 警告

Dask 具有扩展序列化的固有能力，但注册方法不会自动发送到工作人员，而且也并非总是使用。^(6)

Dask 对 numpy 数组、sparse 和 cupy 有内置的特殊处理。这些序列化通常比默认序列化器更节省空间。当你创建一个包含这些类型之一且不需要任何特殊初始化的类时，应该从 `dask.distributed.protocol` 调用 `register_generic(YourClass)` 以利用 Dask 的特殊处理。

如果你有一个无法序列化的类，如示例 3-4 所示，你可以对其进行包装以添加序列化函数，如示例 3-5 所示。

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

    def __setstate__(self, state):
        self.conn = ConnectionClass(state["host"], state["port"])
```

如果你控制原始类，也可以直接添加 `getstate` / `setstate` 方法，而不必像上面那样进行包装。

###### 注意

Dask 会自动尝试压缩序列化后的数据，这通常能提升性能。你可以通过将 `distributed.comm.compression` 设置为 `None` 来禁用此功能。

### 分区 / 集合分块

分区使你能够控制用于处理数据的任务数量。如果你有数十亿行数据，为每一行使用一个任务会导致调度任务的时间超过工作本身。

Dask 对其不同集合的分区使用了略有不同的术语。理解分区是充分利用 Dask 的关键。在 Dask 中，分区影响数据在集群上的分布，而针对你的问题选择正确的分区可以带来数量级级别的性能提升。分区有几个不同的方面，如每个分区的大小、分区数量，以及可选属性如分区键、有序与无序等。

分区数量和大小密切相关，并影响最大并行度。分区太小或分区数量过多意味着 Dask 将花费更多时间调度任务而非运行任务。一般来说，分区大小的"甜蜜点"约为 100MB~1GB，但如果每个元素的计算非常昂贵，较小的分区大小可能表现更好。

理想情况下，你的分区大小应该相近，以避免出现拖后腿的任务。当你有大小不一的分区时，这被称为"倾斜"。倾斜有很多不同的来源，从输入文件大小到键倾斜^(7)。除了大小相等外，你还要确保有足够的分区来利用集群中的所有 CPU 核心。另一方面，分区过多会导致任务数量过多或网络流量过大。当数据倾斜过于严重时，你需要重新分区数据。

#### 提示

Dask UI 是查看是否可能存在拖后腿任务的好地方。

Dask Array 的分区称为"块"（chunks），表示元素数量。Dask 并不总是知道每个块的大小，尽管它总是知道块的数量，但当你应用过滤器或加载数据时，Dask 不知道每个块的大小。索引或切片 Dask 数组需要 Dask 知道每个块的大小，以便 Dask 找到包含所需元素的块。根据 Dask 数组的创建方式，Dask 可能知道也可能不知道每个块的大小。我将在 Dask 集合章节中详细讨论这一点。如果你想在 Dask 不知道块大小的情况下对数组进行索引，你需要首先对数组调用 `compute_chunk_sizes()`。从本地集合创建 Dask 数组时，你可以指定目标块大小，如示例 3-6 所示。

##### 示例 3-6. 自定义数组块大小

```
distributed_array = da.from_array(list(range(0, 10000)), chunks=10)
```

分区/分块不必是静态的，`rechunk` 函数允许你更改 Dask 数组的块大小。

Dask Bag 的分区称为 partitions。与 Dask Array 不同，由于 Dask Bag 不支持索引，Dask 不会跟踪每个分区中的元素数量。当你使用 scatter 时，Dask 会尽可能好地分布数据，但后续迭代可能会改变每个分区内的元素数量。与 Dask Array 类似，从本地集合创建时你可以指定 Bag 的分区数量，只是参数名为 `npartitions` 而非 `chunks`。

你可以通过调用 `repartition` 来更改 Bag 中的分区数量，参数可以是 `npartitions`（固定分区数）或 `partition_size`（每个分区的目标大小）。指定 `partition_size` 开销更大，因为 Dask 需要做一些额外计算来确定匹配的分区数量。

你可以将数据视为有键的，当存在索引时，或者数据可以通过值查找——就像哈希表一样。虽然 Bag 实现了 `groupBy` 等"有键"操作，将相同键的值组合在一起，但其分区并不知道键的概念，因此有键操作总是在所有分区上执行。

Dataframe 的分区选项最多。Dataframe 可以有不同大小的分区，以及已知或未知的分区。在未知分区的情况下，数据是分布式的，但 Dask 无法确定哪个分区持有特定的键。未知分区经常发生，因为任何可能改变键值的操作都会导致未知分区。Dataframe 上的 `known_divisions` 属性允许你查看 Dask 是否知道分区，而 `index` 属性显示使用的分割点和列。


 
如果 Dataframe 具有合适的分区，像 `groupBy` 这样通常需要大量节点间通信的操作就可以用更少的通信来执行。按 id 访问行要求 DataFrame 按该键进行分区。如果你想更改 DataFrame 分区的列，可以调用 `set_index` 来更改索引。设置索引与所有重新分区操作一样，涉及在工作人员之间复制数据，称为 shuffle。

#### 提示

数据集的"合适"分区器不仅取决于数据，还取决于你的操作。

### Shuffles

Shuffle 是指在不同工作人员之间传输数据以重新分区。Shuffle 可能是显式操作的结果，比如调用 `repartition`，也可能是隐式的，比如按键对数据进行分组或执行聚合。Shuffle 往往相对昂贵，因此尽量减少其所需频率并减少它们移动的数据量是很有用的。

理解 shuffle 最直接的情况是你明确要求 Dask 重新分区数据时。在这些情况下，你通常会看到多对多的工作人员通信，大部分数据需要通过网络移动。这自然比数据能够在本地处理的情况更昂贵，因为网络比 RAM 慢得多。

Shuffle 发生的另一个重要方式是通过归约/聚合隐式发生。在这些情况下，如果归约或聚合的部分操作可以在数据移动之前应用，Dask 就能够通过网络传输更少的数据，从而实现更快的 shuffle。

#### 提示

有时你会看到被称为"map-side"和"reduce-side"的东西，这其实只是指 shuffle 之前和之后。

在接下来的两章中，我们将探讨更多关于如何最小化 shuffle 影响的内容，届时我们会介绍聚合。

### 加载期间的分区

到目前为止，你已经了解了如何在从本地集合创建时控制分区，以及如何更改现有分布式集合的分区。从延迟任务创建集合时的分区通常来说是 1:1 的，每个延迟任务都是自己的分区。从文件加载数据时，分区会变得更加复杂，比如文件布局和压缩。一般来说，查看已加载数据的分区是一个好的做法，可以通过调用 bags 的 `npartitions`、arrays 的 `chunks` 或 dataframes 的 `index` 来实现。

## 任务、图和惰性求值

任务是 Dask 用来实现 `dask.delayed`、futures 以及 Dask 集合上操作的基本构建块。每个任务代表 Dask 无法进一步分解的一小块计算。任务通常是细粒度的，在计算结果时 Dask 会尝试将多个任务合并为单个执行。

### 惰性求值

Dask 的大部分都是惰性求值的，Dask futures 除外。惰性求值将组合计算的责任从你转移到了调度器。这意味着 Dask 会在合理的时候合并多个函数调用。不仅如此，有时如果只需要结构的一部分，Dask 能够通过仅计算相关部分来优化（比如 `head` 或 `tail` 调用）。实现惰性求值需要 Dask 构建任务图。这个任务图也被复用于容错。

与 Dask 的其他部分不同，futures 是即时求值的，这限制了将它们链接在一起时的优化，因为调度器在开始执行第一个 future 时对全局的视图不够完整。Futures 仍然会创建任务图，你可以在下一节中通过可视化来验证这一点。

### 可视化

可视化任务图是你在学习任务图和未来调试时使用的绝佳工具。`visualize` 函数既在 dask 库中定义，也在所有 Dask 对象上定义。与其在多个对象上分别调用 `.visualize`，你应该调用 `dask.visualize` 并传入你计划计算的物体列表，以查看 Dask 如何组合任务图。

你现在应该通过可视化上一章中大家最喜欢的词频统计示例来尝试这一点。当你在 `words_bag.frequencies()` 上调用 `dask.visualize` 时，你应该会得到类似 图 3-2 的结果。

![wordcount 可视化](img/wordcount-visualized.png)

#### 图 3-2. 可视化的词频统计任务图

#### 提示

Dask UI 也显示任务图的可视化表示，无需修改你的代码。

### 中间任务结果

中间任务结果通常在依赖任务开始执行后立即被移除。当我们需要对同一块数据执行多次计算时，这可能不是最优的。一种解决方案是将所有执行合并为一次 `dask.compute` 调用，这样 Dask 就能够根据需要保留数据。这在两种情况下会失效：一是交互式情况，我们事先不知道计算会是什么；二是迭代情况。在这些情况下，某种形式的缓存或持久化可能是有益的。你将在本章后面学习如何应用缓存。

### 任务大小

Dask 使用集中式调度器，这是许多系统的常见技术。然而，这意味着虽然一般任务调度开销为 1 毫秒，但随着系统中任务数量的增加，调度器可能成为瓶颈，开销也会增长。反直觉的是，这意味着随着系统增长，我们可能从更大、更粗粒度的任务中受益。

### 过大的任务图

有时任务图本身可能变得对 Dask 来说过于庞大。这可能表现为客户端或调度器上的内存不足异常，或者更常见的是随迭代变慢的作业。这种情况最常发生在递归算法中。一个常见的例子是分布式交替最小二乘法，其中图可能变得过于昂贵而无法保留。

当遇到过大的任务图时，第一步是看看是否可以通过使用更大的工作块或减少并行度来切换算法。例如，如果我们考虑用递归计算的斐波那契数列，更好的选择是使用动态规划或记忆化解决方案，而不是试图用 Dask 分布式计算任务。

如果你有迭代算法，并且没有更好的方法来实现你想要的目标，你可以通过定期写出中间工作并重新加载它来帮助 Dask。^(8) 通过这样做，Dask 不必跟踪创建数据所涉及的所有步骤，而只需要记住数据在哪里。接下来的两章将探讨如何为这些目的和其他目的高效地写入和加载数据。

#### 提示

在 Spark 中，等效的概念表达为"checkpointing"。

### 组合计算

要充分利用 Dask 的图优化，重要的是以更大的批次提交你的工作。首先，当你用 `dask.compute` 阻塞等待结果时，小批次会限制并行度。如果你有共享的父节点，比如同一数据上的两个结果，一起提交计算可以让 Dask 共享底层数据的计算。你可以通过在任务列表上调用 `visualize` 来验证 Dask 是否能够共享公共节点，例如，如果你采用示例 [Link to Come] 并一起可视化两个任务，你会在 [Link to Come] 中看到共享的节点。

有时你无法一起提交计算，但你仍然知道你想重用一些数据。在这些情况下，你应该探索持久化。

### 持久化、缓存与记忆化


 
持久化（Persistence）允许你将指定的 Dask 集合保留在集群内存中。要对集合进行持久化以便后续复用，只需在集合上调用 `dask.persist`。如果你选择了持久化，就需要负责在不再需要分布式集合时通知 Dask。与 Spark 不同，Dask 没有简单的 `unpersist` 等效操作，相反，你需要释放每个分区底层的 futures，如示例 3-7 所示。

##### 示例 3-7. 使用 Dask 进行手动持久化和内存管理

```
df.persist
## 你对 DF 执行一系列操作

## 我完成了！
from distributed.client import futures_of
list(map(lambda x: x.release(), futures_of(df)))
```

#### 警告

一个常见的错误是对那些不会多次使用、或者计算成本很低的对象进行持久化和缓存。

Dask 的本地模式有一个基于 `cachey` 的尽力而为缓存系统。由于这仅在本地模式下有效，我不会详细介绍，但如果你在本地模式下运行，可以查看[本地缓存文档](https://docs.dask.org/en/stable/caching.xhtml)。

#### 警告

当你尝试以分布式方式使用 Dask 缓存时，Dask 不会报错，但它根本不会生效。因此，在将代码从本地迁移到分布式环境时，务必检查是否使用了 Dask 的本地缓存。

### 容错性

Dask 的任务图用于提供其容错能力，这与 Spark 类似。容错性在你使用的计算机越多时变得越重要。当你在单台计算机上使用 Dask 时，容错的概念不那么重要，因为如果你的唯一一台计算机故障了，就没什么可恢复的了。然而，当你拥有数百台机器时，其中任何一台机器故障的概率都会上升。分布式系统中存在许多不同类型的故障，但幸运的是，其中很多都可以用相同的方式处理。

Dask 会自动重试调度器与工作者失去连接的任务。这种重试是通过使用 Dask 用于惰性评估的相同计算图来实现的。

#### 警告

Dask 客户端**不**具备对与调度器之间网络连接问题的容错能力。你可以采用的一种缓解技术是将客户端运行在与调度器相同的网络中。

机器故障是分布式系统中的现实。当工作者故障时，Dask 会将其视为网络故障一样处理，重试任何必要的任务。然而，Dask 无法从调度器或客户端代码的故障中恢复。^9^ 这使得在共享环境中运行时，以高优先级运行客户端和调度器节点以避免被抢占变得非常重要。

Dask 会自动重试导致工作者退出或崩溃的软件故障。与机器故障类似，从 Dask 的角度来看，工作者退出和网络故障看起来是一样的。

`IOError` 和 `OSError` 异常是 Dask 会重试的仅有的两类异常。如果你的工作者进程引发了这些错误之一，它们会被序列化并传输到调度器。Dask 的调度器随后会重试该任务。如果你的代码遇到了不应重试的 `IOError`（例如，一个不存在的网页），你需要将其包装在另一个异常中，以防止 Dask 重试它。

由于 Dask 会重试失败的计算，因此需要小心副作用或修改值。例如，如果你有一个 Dask `Bag` 的交易记录，并在 `map` 中更新数据库，Dask 可能会对该 `Bag` 重新执行一些操作多次，导致数据库更新发生多次。如果我们考虑从 ATM 取款，就可以看出这会导致一些不满意的客户和不正确的数据。相反，如果你需要修改少量数据，可以将其带回本地集合。

如果你的程序遇到任何其他异常，Dask 会将异常返回到你的主线程。^10^

## 结论

读完本章后，你应该对 Dask 如何扩展你的 Python 代码有了很好的理解。你现在应该了解分区的基本概念、为什么这很重要、任务大小以及 Dask 的容错方法。希望这能为你决定何时应用 Dask 以及接下来几章对 Dask 集合库进行更深入探讨做好准备。在下一章中，我们将重点介绍 Dask 的 `DataFrame`，因为它们是 Dask 分布式集合中功能最完善的。

^1^ 除非你在云提供商工作，计算机几乎免费。如果你在云提供商工作，请给我一些云积分。

^2^ 包括 OSX 和 Linux

^3^ 这也涉及必须存储驱动线程中任何对象的第二个副本，然后在工作者中使用。由于 Dask 对其集合进行分片，这通常不会像"正常"多进程那样快地爆炸。

^4^ [*https://docs.python.org/3/library/multiprocessing.xhtml#contexts-and-start-methods*](https://docs.python.org/3/library/multiprocessing.xhtml#contexts-and-start-methods)

^5^ 自动获取和运送库会非常困难且缓慢，尽管在某些情况下可以做到。

^6^ 参见 dask-distributed github issues 5561 和 2953

^7^ 当有键时

^8^ 如果数据集足够小，你也可以收集并分散。

^9^ 这对于大多数此类系统来说是常见的。Spark 确实具有从主节点故障中恢复的有限能力，但有很多限制且不常用。

^10^ 对于从 Spark 迁移过来的人来说，这种重试行为是不同的。Spark 会重试大多数异常，而 Dask 只会重试导致工作者退出的错误，或 `IOError` 和 `OSError`。

## 关于作者

`Holden Karau` 是一位酷儿跨性别加拿大人，Apache Spark 提交者，Apache 软件基金会成员，以及活跃的开源贡献者。作为软件工程师，她曾在 Apple、Google、IBM、Alpine、Databricks、Foursquare 和 Amazon 从事各种分布式计算、搜索和分类问题。她毕业于滑铁卢大学，获得计算机科学数学学士学位。在软件之外，她喜欢玩火、焊接、骑滑板车、吃肉汁奶酪薯条和跳舞。

`Mika Kimmins` 是一位数据工程师、分布式系统研究员和机器学习顾问。她曾在 Apple 担任 Siri 数据工程师，以及在学术和非营利工程职位上从事各种 NLP、语言建模、强化学习和大规模机器学习流水线工作。她目前正在哈佛大学攻读工程科学硕士和工商管理硕士学位，并持有多伦多大学计算机科学和数学学士学位。作为韩裔加拿大裔美国跨性别女性，Mika 积极参与基于数据的酷儿医疗保健倡导，为计算机科学本科生提供建议，并努力保持她的志愿 EMT 课程最新。她的爱好包括 figure skating、空中艺术和缝纫。
