 
 ![](img/cover.png)

![](img/cover.png)

# 使用 Dask 扩展 Python

作者：Holden Karau

版权所有 © 2023 Holden Karau。保留所有权利。

在美国印刷出版。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数图书还提供在线版本（[`oreilly.com`](http://oreilly.com)）。更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 `corporate@oreilly.com`。

- 策划编辑：Rebecca Novack
- 开发编辑：Virginia Wilson
- 制作编辑：Gregory Hyman
- 内页设计：David Futato
- 封面设计：Karen Montgomery
- 插图：Kate Dullea
- 2023 年 7 月：第一版

## 早期版本修订历史

- 2022-03-09：首次发布

详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098119874`](http://oreilly.com/catalog/errata.csp?isbn=9781098119874)。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Scaling Python with Dask*、封面图片以及相关商业外观均为 O'Reilly Media, Inc. 的商标。

本作品中表达的观点仅代表作者个人观点，不代表出版商的观点。尽管出版商和作者已本着善意努力确保本作品中包含的信息和说明准确无误，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本作品而造成的损害。使用本作品中包含的信息和说明的风险由您自行承担。如果本作品包含或描述的任何代码示例或其他技术受开源许可证或他人的知识产权约束，您有责任确保您的使用符合此类许可证和/或权利。

978-1-098-11987-4

# 第 1 章 Dask 是什么？

Dask 是一个用于 Python 并行计算计算的框架，可从单台机器上的多核扩展到拥有数千台机器的数据中心。它既有底层任务 API，也有更高级别的面向数据的 API。底层任务 API 为 Dask 与各种 Python 库的集成提供了动力。拥有公开 API 使得围绕 Dask 的各种用例工具生态系统得以发展。

Continuum Analytics，现称为 Anaconda Inc，发起了开源的 DARPA 资助的 [BLAZE 项目](https://blaze.readthedocs.io/en/latest/index.html)，该项目已演变为 Dask。Continuum 参与开发了许多 Python 数据分析领域的基本库，甚至会议。Dask 仍然是一个开源项目，其大部分开发现在由 [Coiled](https://coiled.io/) 支持。

Dask 在分布式计算生态系统中是独一无二的，因为它集成了流行的数据科学、并行和科学计算库。Dask 对不同库的集成使开发人员能够在规模上重用他们现有的大部分知识。您还可以经常重用部分代码，只需进行最少的更改。

## 为什么需要 Dask？

Dask 简化了用 Python 编写的分析和机器学习代码的扩展，使您能够处理更大、更复杂的数据和问题。虽然"大数据"这个词现在可能不如几年前那么流行，但问题的数据规模并没有变小，计算和模型的复杂性也没有变得更简单。Dask 允许您主要使用您已经习惯的现有接口（例如 `pandas` 和 `multiprocessing`），同时超越单核甚至单台机器的规模。

> **注意**
> 
> 另一方面，如果您的所有数据都能装入笔记本电脑的内存中，并且您可以在有机会冲泡一杯您最喜欢的热饮之前完成分析，那么您可能还不需要 Dask。

## Dask 在生态系统中的定位是什么？

Dask 为多个传统上独立的工具提供了可扩展性。它最常用于扩展 Python 数据库，如 `pandas` 和 `NumPy`。Dask 扩展了现有的扩展工具，如 `multiprocessing`，使它们能够超越当前单台机器的限制，扩展到多台机器。

Dask 的大部分威力来自于构建在其之上的工具和库，它们融入数据处理生态系统的各个部分（如 BlazingSQL）。您的背景和兴趣自然会塑造您最初如何看待 Dask，因此在下面的子节中，我将简要讨论如何将 Dask 用于不同类型的问题，以及它与一些现有工具的比较。

### 大数据

与许多替代方案相比，Dask 具有更好的 Python 库集成和更低的任务开销。现有的大数据工具，如 PySpark，有更多的数据源和优化器（如谓词下推），但每个任务的开销更高。Dask 的低开销主要是因为 Python 大数据生态系统的其余部分主要构建在 Java 虚拟机（`JVM`）之上。这些工具具有查询优化器等高级功能，但代价是在 `JVM` 和 Python 之间复制数据。

与许多其他传统大数据工具（如 Spark、Hadoop 等）不同，Dask 将本地模式视为一等公民。传统大数据生态系统侧重于将本地模式用于测试，但 Dask 侧重于在单节点上运行时具有良好的性能。

另一个重要的文化差异来自打包方式，许多"大数据"项目将所有内容打包在一起（例如，Spark SQL、Spark Kubernetes 等一起发布）。Dask 采取更模块化的方法，其组件遵循各自的开发和发布节奏。Dask 的方法可以更快地迭代，但代价是库之间偶尔会出现不兼容。

### 数据科学

数据科学生态系统中最流行的 Python 库之一是 `pandas`。Apache Spark 是分布式数据科学中最流行的工具之一。它支持 Python 和 `JVM` 语言。Spark 首次尝试的 DataFrame 更接近 SQL，而不是您可能认为的 DataFrame。虽然 Spark 已经开始通过 [Koalas 项目](https://koalas.readthedocs.io/en/latest/) 集成 pandas 支持，但在我看来，Dask 对数据科学库 API 的支持是最好的之一。^1 除了 `pandas` API 之外，Dask 还支持扩展 `NumPy`、`scikit-learn` 和其他数据科学工具。

> **注意**
> 
> Dask 可以扩展以支持 `NumPy` 和 `pandas` 之外的数据类型，GPU 支持就是通过 `cuDF` 实现的。

### 并行到分布式 Python

并行 Python 涵盖了从 `multiprocessing` 到 Celery 的各种工具。^2 Dask 使您能够指定任意的依赖关系图并并行执行它们。在底层，这种执行可以由单台机器（使用线程或进程）支持，也可以分布在多个工作节点上。

> **注意**
> 
> 许多大数据工具都有类似的底层任务 API，但它们是内部的，不供我们使用，也没有针对故障进行保护。

#### Dask 社区库

Dask 的真正威力来自于围绕它构建的生态系统。不同的库构建在 Dask 之上，使您能够在同一框架中使用多种工具。这些社区库之所以如此强大，部分原因是由于低级和高级 API 的结合，这些 API 不仅可用于第一方开发。

##### 加速 Python

您可以通过几种不同的方式加速 Python，从代码生成（如 `Numba`）到用于特殊硬件的库，如 NVidia 的 `CUDA`（以及 `cuDF` 等包装器）、AMD 的 ROCm 和 Intel 的 `MKL` 库。


 
 Dask 本身并非用于 Python 加速的库，但你可以将其与 Python 加速工具结合使用。为了便于使用，一些社区项目将加速工具与 Dask 集成，例如 `cuDF` 和 `dask-cuda`。在使用加速 Python 工具与 Dask 配合时，你需要注意代码的结构，以避免序列化错误（参见 [Link to Come]）。

#### SQL 引擎

Dask 本身没有 SQL 引擎；不过，[dask-sql](https://dask-sql.readthedocs.io/en/latest/) 和 [BlazingSQL](https://github.com/BlazingDB/blazingsql) 都使用 Dask 来提供分布式 SQL 引擎。`dask-sql` 使用了广受欢迎的 Apache Calcite 项目，该项目为许多其他 SQL 引擎提供支持。`BlazingSQL` 将 Dask DataFrame 扩展为支持 GPU 操作的 DataFrame。`cuDF` DataFrame 具有稍有不同的表示形式。Apache Arrow 使得 Dask DataFrame 与 `cuDF` 之间的转换变得简单直接。

> **提示**
>
> `dask-sql` 可以从 Hadoop 生态系统的某些部分读取数据，而 Dask 无法直接读取这些数据（例如，Hive）。

#### 工作流调度

如上所述，你可以在 Dask 中指定任意图，如果你愿意，也可以使用 Dask 本身来编写工作流。你可以调用系统命令并解析其结果，但仅仅因为你能做某事，并不意味着它会变得有趣或简单。

大数据生态系统中工作流调度的家喻户晓的名字是 Apache Airflow。虽然 Airflow 拥有出色的算子集合，使得表达复杂任务类型变得容易，但它以难以扩展而臭名昭著。Dask 可以用于运行 [Airflow 任务](https://airflow.apache.org/docs/apache-airflow/1.10.1/howto/executor/use-dask.html)。或者，它可以作为其他任务调度系统（如 [Prefect](https://github.com/prefecthq/prefect)）的后端。Prefect 旨在为 Dask 带来类似 Airflow 的功能，并拥有庞大的预定义任务库。由于 ` Dask 作为执行后端，因此与 Airflow on Dask 相比，它具有更紧密的集成和更低的开销。

> **注意**
>
> 很少有工具涵盖所有相同的领域，其中最相似的工具是 Ray。Dask 和 Ray 都提供 Python API，并在需要时提供底层扩展。有一个 [thorny issue](https://github.com/ray-project/ray/issues/642)，两个系统的创建者在其中比较了它们的异同。从系统角度来看，Ray 和 Dask 之间最大的区别在于状态处理、容错能力以及集中式与分散式调度。Ray 用 C++ 实现了更多的逻辑，这可以带来性能优势，但也更难阅读。从用户角度来看，Dask 更侧重于数据科学，而 Ray 强调分布式状态和 actor 支持。Dask 可以使用 Ray 作为调度后端。

## Dask 不是什麼

虽然 Dask 功能众多，但它不是一根魔杖，挥一挥就能让你的代码变快。在某些地方，Dask 提供了基本兼容的即插即用 API，但误用它们可能导致执行速度更慢。Dask 不是代码重写或 JIT 工具，相反，Dask 允许你将这些工具扩展到集群上运行。Dask 专注于 Python，对于扩展与 Python 集成不紧密的语言（如 Go）可能不是合适的工具。Dask 没有内置的目录支持（例如，Hive 或 Iceberg），因此从存储在其中的表读取和写入数据可能会带来挑战。

## 结论

Dask 是扩展分析型 Python 代码的选项之一。它涵盖了各种部署选项（从单台计算机上的多个核心到数据中心）。与许多类似领域的其他工具相比，Dask 采用模块化方法，这意味着花时间了解其周围的生态系统和库至关重要。扩展软件的正确选择取决于你的代码、生态系统、数据消费者以及项目的数据源。我希望我已经说服你值得花点时间尝试一下 Dask，这将在下一章中进行。

---

# 第 2 章 Dask 入门

我很高兴你决定通过尝试来探索 Dask 是否适合你。在本章中，我们将重点介绍如何在本地模式下开始使用 Dask。利用这一点，我们将探索一些更直接的并行计算任务（包括大家最喜欢的 wordcount :p）。

## 本地安装 Dask

本地安装 Dask 相当简单。如果你想开始在多台机器上运行，通常从 conda 环境（或 `virtualenv`）开始会更容易。这让你可以通过运行 `pip freeze` 来找出你依赖的软件包，以便在扩展时确保它们都在所有工作节点上。

虽然你可以直接 `pip install -U dask`，但我 ⚠️  原文此处有脚注标记，但用户要求保留核心内容，此处保留正文 更喜欢使用 conda 环境，因为这样可以更容易地将 Python 版本与集群上的版本匹配，从而允许我直接将本地机器连接到集群。如果你的机器上没有 conda，[Miniforge](https://github.com/conda-forge/miniforge/releases) 是在多个平台上快速安装 conda 的好方法。示例 2-1 展示了如何在新的 conda 环境中安装 Dask。

**示例 2-1.**

```
conda create -n dask python=3.8.6  mamba -y
conda activate dask
mamba install --yes python==3.8.6 cytoolz dask==2021.7.0 numpy pandas==1.3.0 beautifulsoup4 requests
```

> **注意**
>
> 你不必在本地安装 Dask，尽管你可能会想要这样做。有一个 [binderhub 示例 with dask](https://mybinder.org/v2/gh/dask/dask-examples/main?urlpath=lab)，以及分布式选项，包括 [来自 Dask 的创建者](https://cloud.coiled.io/)，你可以用来运行 Dask，还有其他提供商如 [Saturncloud](https://saturncloud.io/)。也就是说，即使你最终使用这些服务，我也建议在本地安装 Dask。

## Hello Worlds

现在你已经本地安装了 Dask，是时候尝试通过各种 API 提供的 "Hello World" 版本了。启动 Dask 有许多不同的选项。目前，你应该使用 `LocalCluster`，如示例 2-2 所示。

**示例 2-2.**

```python
import dask
from dask.distributed import Client
client = Client() # 这里我们可以指定集群，默认为本地模式
```

### 任务 Hello World


 
Dask 的核心构建块之一是 `dask.delayed`，它允许你以并行且可选分布式的方式运行函数。当你用 `dask.delayed` 包装一个函数并用 `dask.submit` 调用它时，你会得到一个"延迟"对象，代表期望 computation。Dask 是惰性求值的，因此它不会开始计算延迟函数，直到需要时才会执行。你可以将 Delayed 转换为 future，它代表任务及其值，通过 `dask.submit` 实现。你可以使用 `dask.compute` 来获取这个（或多个）延迟对象或 futures 的值。

### 睡眠任务

虽然这是人为设计的例子，但一个简单的方法是编写一个故意放慢的函数，比如调用 sleep 的 `slow_task`。然后你可以通过将函数映射到几个元素上，比较使用和不使用 `dask.delayed` 时 Dask 的性能，如下所示：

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

当我运行上面的例子时，我得到 `In sequence 20.01662155520171, in parallel 6.259156636893749`，这表明 Dask 可以并行运行一些任务，但不是所有任务。^(2)

### 嵌套任务

`dask.delayed` 的一个巧妙之处是，你可以在其他任务内部启动任务。^(3) 一个直观的真实世界例子是网络爬虫，当你访问一个网页时，你想获取该页面上的所有链接。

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

## 分布式集合

除了底层任务 API 之外，Dask 还有分布式集合。这些集合使你能够处理太大而无法放入单台机器的数据，并自然地在其上进行分布式工作。Dask 有一个无序集合称为"bag"，以及一个有序集合称为"array"。Dask array 旨在实现部分 `ndarray` 接口，而 bag 更侧重于函数式编程（例如，`map` 和 `filter` 之类的操作）。你可以从文件加载 Dask 集合，获取本地集合并将其分布式化，或者获取 `dask.delayed` 任务的结果并将其转换为集合。

### Dask 数组

Dask 数组允许你超越单台计算机的内存甚至磁盘容量。许多标准的 numpy 操作开箱即用，包括平均值和标准差等聚合操作。Dask Array 中的 `from_array` 函数将本地类数组集合转换为分布式集合，??? 展示了如何从本地数组创建分布式数组，然后计算平均值。

```
import dask.array as da
distributed_array = da.from_array(list(range(0, 1000)))
avg = dask.compute(da.average(distributed_array))
```

与所有分布式集合一样，Dask 数组中昂贵的操作与本地数组中昂贵的操作不同。在下一章中，你将了解更多关于 Dask 数组的实现方式，并有望更好地理解它们的性能。

从本地集合创建分布式集合有一个限制，即初始集合必须能够放入单台计算机。你可能会问自己"何必呢？"，但仍然有几个好处。其中一些是并行操作，另一个是与较小的集合与较大的集合进行连接，以及从小变大的集合，比如爬取网页。我将在后面的章节中介绍如何将更大的集合加载到 Dask 中。

### Dask Bag 和词频统计

Dask Bag 实现的函数式编程接口比 Dask Array 更多。大数据的"hello world"是词频统计，这更容易用函数式编程接口实现。既然你已经创建了爬虫函数，你可以使用 ??? 中的 `from_delayed` 函数将其输出转换为 Dask bag。

```
import dask.bag as db
githubs = ["https://github.com/scalingpythonml/scalingpythonml", "https://github.com/dask/distributed"]
initial_bag = db.from_delayed(map(crawl, githubs))
```

现在你有了 Dask bag 集合，你可以在其上构建大家最喜欢的"词频统计"示例。第一步是将你的文本 bag 转换为单词 bag，你可以通过使用 `map` ??? 来实现。一旦你有了单词 bag，你可以使用 Dask 内置的 `frequency` 方法 ???，或者使用函数式转换编写自己的 `frequency` 方法 ???。

```
words_bag = initial_bag.map(lambda url_contents: url_contents[1].split(" ")).flatten()
```

```
dask.compute(words_bag.frequencies())
```

```
def make_word_tuple(w):
    return (w, 1)

def get_word(word_count):
    return word_count[0]

def sum_word_counts(wc1, wc2):
    return (wc1[0], wc1[1] + wc2[1])

word_count = words_bag.map(make_word_tuple).foldby(get_word, sum_word_counts)
```

在 Dask bag 上，`foldby`、`frequency` 和许多其他归约操作返回单个分区的 bag，意味着归约后的数据需要放入单台计算机。Dask DataFrame 以不同的方式处理归约，没有同样的限制。

## 放大器：Dask DataFrame（Pandas / 人们希望大数据成为的样子）

Pandas 是最流行的 Python 数据库之一，Dask 有一个 DataFrame 库，实现了大部分 pandas API。得益于 Python 的鸭子类型，你通常可以用 Dask 的分布式 DataFrame 库替代 pandas。并非所有 API 都能完全同样工作，有些部分尚未实现，因此请确保你有良好的测试覆盖率。

**警告**

你对 pandas 中什么慢什么快的直觉并不能直接套用。我们将在 [Link to Come] 中进一步探讨这一点。

为了说明如何使用 Dask DataFrame，我们将重新处理上一节中的词频统计示例，以使用 Dask 的 DataFrame。与 Dask 的其他集合一样，你可以从本地集合、futures 或分布式文件创建 Dask DataFrame。既然你已经创建了爬虫函数，你可以像之前一样，使用 ??? 中的 `from_delayed` 函数将其输出转换为 Dask bag。你可以使用 pandas API 如 `explode` 和 `value_counts`，而不是使用 `map` 和 `foldby`，如 ??? 所示。


 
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

## 结论

既然你已经在本地机器上运行起了 Dask，如果你愿意，可以跳转到[链接待补充]，了解不同的部署机制。大多数情况下，你可以在本地模式下运行这些示例，尽管有时会稍慢一些或规模小一些。不过，下一章将探讨 Dask 的核心概念，其中一些概念在集群上更容易进行实验。

^(1) 以这种方式部署 Dask 应用程序存在一些缺点，详见[链接待补充]，但这可以作为一种出色的调试技术。

^(2) 当我在集群上运行此操作时，性能反而更差，因为与较小的延迟相比，将任务分发到远程计算机会产生额外开销。

^(3) 如果你来自 Apache Spark 背景，这一点会非常不同，因为只有驱动节点/头节点才能启动任务。

# 关于作者

`Holden Karau` 是一位酷儿跨性别加拿大人，Apache Spark 提交者，Apache 软件基金会成员，以及活跃的开源贡献者。作为一名软件工程师，她曾在 Apple、Google、IBM、Alpine、Databricks、Foursquare 和 Amazon 从事各种分布式计算、搜索和分类问题。她毕业于滑铁卢大学，获得计算机科学数学学士学位。在软件之外，她喜欢玩火、焊接、骑滑板车、吃肉汁奶酪薯条（poutine）和跳舞。
