![](assets/cover.png)

![](assets/cover.png)

# Scaling Python with Dask

by Holden Karau and Mika Kimmins

Copyright © 2023 Holden Karau and Mika Kimmins. All rights reserved.

Printed in the United States of America.

Published by O’Reilly Media, Inc., 1005 Gravenstein Highway North, Sebastopol, CA 95472.

O’Reilly books may be purchased for educational, business, or sales promotional use. Online editions are also available for most titles ([http://oreilly.com](http://oreilly.com)). For more information, contact our corporate/institutional sales department: 800-998-9938 or *corporate@oreilly.com*.

*   Acquisitions Editor: Nicole Butterfield
*   Development Editor: Virginia Wilson
*   Production Editor: Gregory Hyman
*   Interior Designer: David Futato
*   Cover Designer: Karen Montgomery
*   Illustrator: Kate Dullea

*   July 2023: First Edition

# Revision History for the Early Release

*   2022-03-09: First Release
*   2022-08-18: Second Release
*   2022-10-06: Third Release
*   2022-11-22: Fourth Release
*   2023-01-23: Fifth Release
*   2023-03-27: Sixth Release

See [http://oreilly.com/catalog/errata.csp?isbn=9781098119874](http://oreilly.com/catalog/errata.csp?isbn=9781098119874) for release details.

The O’Reilly logo is a registered trademark of O’Reilly Media, Inc. *Scaling Python with Dask*, the cover image, and related trade dress are trademarks of O’Reilly Media, Inc.

The views expressed in this work are those of the authors and do not represent the publisher’s views. While the publisher and the authors have used good faith efforts to ensure that the information and instructions contained in this work are accurate, the publisher and the authors disclaim all responsibility for errors or omissions, including without limitation responsibility for damages resulting from the use of or reliance on this work. Use of the information and instructions contained in this work is at your own risk. If any code samples or other technology this work contains or describes is subject to open source licenses or the intellectual property rights of others, it is your responsibility to ensure that your use thereof complies with such licenses and/or rights.

978-1-098-11987-4

# Chapter 1\. What Is Dask?

Dask is a framework for parallelized computing with Python that scales from multiple cores on one machine to data centers with thousands of machines. It has both low-level task APIs and higher-level data-focused APIs. The low-level task APIs power Dask’s integration with a wide variety of Python libraries. Having public APIs has allowed an ecosystem of tools to grow around Dask for various use cases.

Continuum Analytics, now known as Anaconda Inc, started the open-source DARPA funded [BLAZE project](https://blaze.readthedocs.io/en/latest/index.xhtml), which has evolved into Dask. Continuum has participated in developing many essential libraries and even conferences in the Python data analytics space. Dask remains an open-source project, with much of its development now being supported by [Coiled](https://coiled.io/).

Dask is unique in the distributed computing ecosystem, by integrating popular data science, parallel, and scientific computing libraries. Dask’s integration of different libraries allows developers to re-use much of their existing knowledge at scale. You can also frequently re-use some of your code with minimal changes.

# Why Do You Need Dask?

Dask simplifies scaling analytics and ML code written in Python, allowing you to handle larger and more complex data and problems. Dask aims to fill the space where your existing tools, like pandas DataFrames, or your sci-kit machine learning pipelines start to become too slow (or do not succeed). While the term “big data” is perhaps less in vogue now than a few years ago, the data size of the problems has not gotten smaller, and the complexity of the computation and models have not gotten simpler. Dask allows you to primarily use the existing interfaces that you are used to (such as pandas and multiprocessing) while going beyond the scale of a single core or even a single machine.

###### Note

On the other hand, if all your data fits in memory on a laptop, and you can finish your analysis before you’ve had a chance to brew a cup of your favorite warm beverage, you probably don’t need Dask yet.

# Where Does Dask Fit in the Ecosystem?

Dask provides scalability to multiple, traditionally distinct tools. It is most often used to scale Python data libraries like pandas and NumPy. Dask extends existing tools for scaling, such as multiprocessing, allowing them to exceed their current limits of single machines to multi-core and multi-machine.

![ecosystemfig](assets/ecosystemfig.png)

###### Figure 1-1\. A quick Look at the ecosystem evolution

From an abstraction point of view, Dask sits above the machines and cluster management tools, allowing you to focus on Python code instead of the intricacies of machine-to-machine communication.

![layout](assets/layout.png)

###### Figure 1-2\. An alternate look at the ecosystem

We say a problem is “compute” bound if the limiting factor is not the amount of data, but rather the work we are doing on the data. Memory bound problems are problems where the computation is not the limiting factor, rather the ability to store all of the data in memory is the limiting factor. Some problems can exhibit both “compute” and “memory” bound problems as is often the case for large deep learning problems.

Multi-Core (think multi-threading) processing can help with “compute” problems (up to the limit of the number of cores in a machine). Generally multi-core processing is unable to help with memory bound problems as all CPUs have similar access to the memory footnote:[With the exception of non-uniform memory access (NUMA) systems

Accelerated processing, like specialized instruction sets or specialized hardware like tensor processing units or graphics processing units, is generally only useful for compute bound problems. Sometimes using accelerated processing can introduce memory bounding problems, as the amount of memory available to the accelerated computation can be smaller than the “main” system memory.

Multi-Machine processing is important both of these classes of problems, namely “compute” bound and “memory” bound problems. Since the number of cores you can get in a machine (affordable) are limited, even if a problem is “only” compute bound at certain scales you will need to consider multi-machine processing. More commonly, memory bound problems are a good fit for multi-machine scaling as Dask can often split up the data between the different machines.

Dask has both multi-core and multi-machine scaling, allowing you to scale your Python code as you best see fit.

Much of Dask’s power comes from the tools and libraries built on top of it, which fit into their parts of the data processing ecosystem (such as BlazingSQL). Your background and interest will naturally shape how you first view Dask, so in the following subsections, I’ll briefly discuss how you can use Dask for different types of problems, as well as how it compares to some existing tools.

## Big Data

Dask has better Python library integrations and lower overhead for tasks than many alternatives. Apache Spark (and it’s Python companion PySpark) is one of the most popular tools for big data. Existing big data tools, like PySpark, have more data sources and optimizers (like predicate push-down) but higher overhead per task. Dask’s lower overhead is mainly because the rest of the Python big data ecosystem is built primarily on top of the Java Virtual Machine (JVM). These tools have advanced features like query optimizers, but with the cost of copying data between the JVM and Python.

Unlike many other traditional big data tools, Spark, Hadoop, etc., Dask considers local mode a first-class citizen. The traditional big data ecosystem focuses on using the local mode for testing, but Dask focuses on good performance when running on a single node.

Another significant cultural difference comes from packaging, with many projects in “big data” putting everything together (e.g., Spark SQL, Spark Kubernetes, etc., are released together). Dask takes a more modular approach, with its components following their own development and release cadence. Dask’s approach can iterate faster, at the cost of occasional incompatibilities between libraries.

## Data Science

One of the most popular Python libraries in the data science ecosystem is `pandas`. Apache Spark (and it’s Python companion PySpark) is also one of the most popular tools for distributed data science. It has support for both Python and JVM languages. Spark’s first attempt at DataFrames more closely resembled SQL than what you may think of as DataFrames. While Spark has started to integrate pandas support with the [Koalas project](https://koalas.readthedocs.io/en/latest/), in my opinion, Dask’s support of data science library APIs is one of the best.^([1](#ch01.xhtml_idm45301859476736)) In addition to the pandas’ APIs, Dask supports scaling NumPy, scikit-learn, and other data science tools.

###### Note

Dask can be extended to support data types besides NumPy and pandas, and this is how GPU support is implemented with link::$https://github.com/rapidsai/cudf$$[cuDF].

## Parallel to Distributed Python

Parallel Python encompasses a wide variety of tools ranging from multiprocessing to Celery.^([2](#ch01.xhtml_idm45301858169008)) Dask gives you the ability to specify an arbitrary graph of dependencies and execute them in parallel. Under the hood, this execution can be backed either by a single machine (with threads or processes) or distributed across multiple workers.

###### Note

Many big data tools have similar low-level task APIs, but they are internal and not exposed for our use or protected against failures.

## Dask Community Libraries

Dask’s true power comes from the ecosystem built around it. Different libraries are built on top of Dask, giving you the ability to use multiple tools in the same framework. These community libraries are so powerful, in part, because of the combination of low-level and high-level APIs that are available for more than just first-party development.

### Accelerated Python

You can accelerate Python in a few different ways, ranging from code generation (such as `Numba`) to libraries for special hardware such as NVidia’s `CUDA` (and wrappers like `cuDF`), AMD’s ROCm, and Intel’s `MKL` libraries.

Dask itself is not a library for accelerated Python, but you can use it in conjunction with accelerated Python tools. For ease of use, some community projects integrate acceleration tools with Dask, such as `cuDF` and `dask-cuda`. When using accelerated Python tools with Dask, you’ll need to be careful to structure your code to avoid serialization errors (see [Link to Come]).

### SQL engines

Dask itself does not have a SQL engine; however, [FugueSQL](https://fugue-tutorials.readthedocs.io/tutorials/fugue_sql/index.xhtml), [dask-sql](https://dask-sql.readthedocs.io/en/latest/), and [BlazingSQL](https://github.com/BlazingDB/blazingsql) use Dask to provide a distributed SQL engine. Dask-sql uses the popular Apache Calcite project, which powers many other SQL engines. BlazingSQL extends Dask DataFrames to DataFrames supporting GPU operations. cuDF DataFrames have a slightly different representation. Apache Arrow makes it straightforward to convert a Dask DataFrame to cuDF and vice versa.

###### Tip

Dask-sql can read data from parts of the Hadoop ecosystem that Dask cannot read from (e.g., Hive).

### Workflow scheduling

As mentioned above, you can specify arbitrary graphs in Dask, and if you choose, you could write your workflows using Dask itself. You can call system commands and parse their results, but just because you can do something doesn’t mean it will be fun or simple.

The household name^([3](#ch01.xhtml_idm45301858262960)) for workflow scheduling in the big data ecosystem is Apache Airflow. While Airflow has a wonderful collection of operators, making it easy to express complex task types easily, it is notoriously difficult to scale ^([4](#ch01.xhtml_idm45301858262240)). Dask can be used to run [Airflow tasks](https://airflow.apache.org/docs/apache-airflow/1.10.1/howto/executor/use-dask.xhtml). Alternatively, it can be used as a backend for other task scheduling systems like [Prefect](https://github.com/prefecthq/prefect). Prefect aims to bring Airflow like functionality to Dask with a large pre-defined task library. Since prefect used Dask as an execution backend from the start, it has a tighter integration and lower overhead than Airflow on Dask.

###### Note

Few tools cover all of the same areas, with the most similar tool being Ray. Dask and Ray both expose Python APIs, with underlying extensions when needed. There is a [GitHub issue](https://github.com/ray-project/ray/issues/642) where the creators of both systems compare their similarities and differences. From a systems perspective, the biggest differences between Ray and Dask are handling state, fault tolerance, and centralized vs de-centralized scheduling. Ray implements more of its logic in C++, which can have performance benefits but is also more difficult to read. From a user point of view, Dask has more of a data science focus, and Ray emphasizes distributed state and actor support. Dask can use Ray as a backend for scheduling.^([5](#ch01.xhtml_idm45301859683184))

# What Dask Is Not

While Dask is many things, it is not a magic wand you wave over your code to make it faster. There are places where Dask has largely compatible drop-in APIs, but misusing them can result in slower execution. Dask is not a code re-writing or JIT tool, instead, Dask allows you to scale these tools to run on clusters. Dask focuses on Python and may not be the right tool for scaling languages not tightly integrated with Python (such as Go). Dask does not have built-in catalog support (e.g., Hive or Iceberg), so reading and writing data from tables stored with them can pose a challenge.

# Conclusion

Dask is one of the possible options for scaling your analytical Python code. It covers various deployment options (from multiple cores on a single computer to data centers). Dask takes a modular approach, compared to many other tools in similar spaces, which means that taking the time to understand the ecosystem and libraries around it is essential. The right choice to scale your software depends on your code, the ecosystem, data consumers, and sources for your project. I hope I’ve convinced you that it’s worth the time to play with Dask a bit, which you do in the next chapter.

^([1](#ch01.xhtml_idm45301859476736-marker)) Of course opinions vary, e.g., [*https://tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c*](https://tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c) versus [*https://databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.xhtml*](https://databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.xhtml) versus [*https://coiled.io/blog/dask-as-a-spark-replacement/*](https://coiled.io/blog/dask-as-a-spark-replacement/).

^([2](#ch01.xhtml_idm45301858169008-marker)) Celery often used for background job management is an asynchronous task queue which can also splits up and distributes work but is at a lower level than Dask and does not have the same high-level conveniences as Dask.

^([3](#ch01.xhtml_idm45301858262960-marker)) Assuming a fairly nerdy household.

^([4](#ch01.xhtml_idm45301858262240-marker)) With one thousand tasks per hour taking substantial tuning and manual consideration; see [*https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec*](https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec)

^([5](#ch01.xhtml_idm45301859683184-marker)) Or flipping the perspective, Ray is capable of using Dask to provide data science functionality.

# Chapter 2\. Getting Started with Dask

I’m so happy that you’ve decided to explore whether Dask is the system for you by trying it out. In this chapter, we will focus on getting started with Dask in its local mode. Using this, we’ll explore a few more straightforward parallel computing tasks (including everyone’s favorite, wordcount :p).

# Installing Dask Locally

Installing Dask locally is reasonably straightforward. If you want to start running on multiple machines, it’s often easier when you start with a conda environment (or virtualenv). This lets you figure out what packages you depend on by running `pip freeze` to make sure they’re on all of the workers when it’s time to scale.

While you can just `pip install -U dask`, I prefer using a conda environment since it’s easier to match the version of Python to that on my cluster, which allows me to connect my local machine to the cluster directly.^([1](#ch02.xhtml_idm45301859102512)) If you don’t have conda on your machine, [Miniforge](https://github.com/conda-forge/miniforge/releases) is a good quick way to get conda installed across multiple platforms. Installing Dask into a new conda environment is shown in [Example 2-1](#ch02.xhtml_install_conda_env_with_dask).

##### Example 2-1\. Installing Dask into a new conda environment

```
conda create -n dask python=3.8.6  mamba -y
conda activate dask
mamba install --yes python==3.8.6 cytoolz dask==2021.7.0 numpy pandas==1.3.0 beautifulsoup4 requests
```

###### Note

You don’t have to install Dask locally, although you probably will want to. There is a [binderhub example with dask](https://mybinder.org/v2/gh/dask/dask-examples/main?urlpath=lab) as well as distributed options including [from the creators of Dask](https://cloud.coiled.io/) that you can use to run Dask, as well as other providers like [Saturncloud](https://saturncloud.io/). That being said I recommend having Dask installed locally even if you end up using these services.

# Hello Worlds

Now that you have Dask installed locally, it’s time to try the versions of “Hello World” available through its various APIs. There are many different options for starting Dask. For now, you should use LocalCluster as shown in [Example 2-2](#ch02.xhtml_make_dask_client).

##### Example 2-2\. Using LocalCluster to start Dask

```
import dask
from dask.distributed import Client
client = Client() # Here we could specify a cluster, defaults to local mode
```

## Task Hello World

One of the core building blocks of Dask is `dask.delayed`, which allows you to run functions in parallel and optionally distributed. When you wrap a function with `dask.delayed` and call it with dask.submit, you get back a “delayed” object representing the desired computation. Dask is lazy, so it does not begin computing the delayed function until needed. When you wrap a function with `dask.delayed` and call it with `dask.submit` (instead of directly calling `dask.compute` on the delayed value) the resulting task is called a “future”. You can use `dask.compute` to get the value of this (or multiple) delayed objects or futures.

### Sleepy task

While artificial, an easy way to see the difference is by writing an intentionally slow function, like `slow_task` which calls sleep. Then you can compare the performance of Dask by mapping the function over a few elements with and without `dask.delayed` as shown below:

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

When I run the above example, I get `In sequence 20.01662155520171, in parallel 6.259156636893749`, which shows that Dask can run some of the tasks in parallel, but not all of them.^([2](#ch02.xhtml_idm45301851626448))

### Nested tasks

One of the neat things about `dask.delayed` is that you can launch tasks inside of other tasks.^([3](#ch02.xhtml_idm45301851309792)) A straightforward real-world example of this is with a web crawler, where, when you visit a webpage, you want to fetch all of the links from that page.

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

## Distributed Collections

In addition to the low-level task APIs, Dask also has distributed collections. These collections enable you to work with data that would be too large to fit on a single machine and naturally distribute work on it. Dask has both an unordered collection called “bag”, and an ordered collection called “array.” Dask array aims to implement some of the ndarray interface, whereas bag focuses more on functional programming (e.g., things like `map` and `filter`). You can load Dask collections from files, take local collections and distribute them, or take the results of dask.delayed tasks and turn them into a collection.

In distributed collections Dask splits the data up using partitions. Partitions are used to decrease the scheduling cost compared to operating on individual rows, which is covered in more detail in [“Partitioning / Chunking Collections”](#ch03.xhtml_basic_partitioning).

### Dask Arrays

Dask Arrays allow you to go beyond what can fit in memory, or even on disk, of a single computer. Many of the standard numpy operations are supported out of the box, including aggregates like average and standard deviation. The `from_array` function in Dask Array converts a local array-like collection into a distributed collection. [Example 2-3](#ch02.xhtml_ex_dask_array) shows how to create a distributed array from a local one and then compute the average.

##### Example 2-3\. Creating a distributed array and computing the average

```
import dask.array as da
distributed_array = da.from_array(list(range(0, 1000)))
avg = dask.compute(da.average(distributed_array))
```

As with all distributed collections, what is expensive on a Dask Array is not the same as what is expensive on a local array. In the next chapter you’ll learn a bit more about how Dask Arrays are implemented, and hopefully gain a better intuition around their performance.

Creating a distributed collection from a local collection has the limit that the initial collection has to be able to fit on a single computer. You might ask yourself “why bother?”, and there are still several benefits. Some of these are parallel operations, another is joining with a smaller collection with a larger collection, and a small collection that becomes big, like crawling the web. I’ll cover loading larger collections into Dask in later chapters.

### Dask Bag and a word count

Dask Bag implements more of the functional programming interfaces than Dask Array. The “hello world” of big data is wordcount, which is easier to implement with functional programming interfaces. Since you’ve already made a crawler function, you can turn its output into a Dask bag using the `from_delayed` function in [Example 2-4](#ch02.xhtml_make_bag_of_crawler).

##### Example 2-4\. Turning the crawler function’s output into a Dask bag

```
import dask.bag as db
githubs = ["https://github.com/scalingpythonml/scalingpythonml", "https://github.com/dask/distributed"]
initial_bag = db.from_delayed(map(crawl, githubs))
```

Now that you have a Dask bag collection, you can build everyone’s favorite “word count” example on top of it. The first step is turning your bag of text into a bag of words, which you do by using `map` ([Example 2-5](#ch02.xhtml_make_a_bag_of_words)). Once you have the bag of words, you can either use Dask’s built-in `frequency` method ([Example 2-6](#ch02.xhtml_wc_freq)) or write your own `frequency` method using functional transformations ([Example 2-7](#ch02.xhtml_wc_func)).

##### Example 2-5\. Turning a bag of text into a bag of words

```
words_bag = initial_bag.map(lambda url_contents: url_contents[1].split(" ")).flatten()
```

##### Example 2-6\. Dask’s built-in `frequency` method

```
dask.compute(words_bag.frequencies())
```

##### Example 2-7\. Using functional transformations to write a custom `frequency` method

```
def make_word_tuple(w):
    return (w, 1)

def get_word(word_count):
    return word_count[0]

def sum_word_counts(wc1, wc2):
    return (wc1[0], wc1[1] + wc2[1])

word_count = words_bag.map(make_word_tuple).foldby(get_word, sum_word_counts)
```

On Dask bags, `foldby`, `frequency`, and many other reductions return a single partition bag, meaning the data after reduction needs to fit in a single computer. Dask DataFrames handle reductions differently and don’t have that same restriction.

## Dask DataFrame (Pandas / What People Wish Big Data Was)

Pandas is one of the most popular Python data libraries and Dask has a DataFrame library that implements much of the pandas API. Thanks to Python’s duck-typing, you can often use Dask’s distributed DataFrame library in place of pandas. Not all of the API will work exactly the same, and some parts are not implemented, so be sure you have good test coverage.

###### Warning

Your intuition around what’s slow and fast with pandas does not carry over. We will explore this more in the [Link to Come].

To illustrate how you can use Dask DataFrame, we’ll re-work the wordcount example from the previous section to use Dask’s DataFrame. As with Dask’s other collections, you can create Dask Dataframes from local collections, futures, or distributed files. Since you already made a crawler function, you can turn its output into a Dask bag using the `from_delayed` function from [Example 2-4](#ch02.xhtml_make_bag_of_crawler), as we did before. Instead of using `map`, and `foldby`, you can use pandas APIs like `explode` and `value_counts` as shown in [Example 2-8](#ch02.xhtml_wc_dataframe).

##### Example 2-8\. DataFrame wordcount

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

# Conclusion

In this chapter you got Dask working on your local machine, as well as had a tour of the different “hello world” (or getting started) examples with most of Dask’s different built-in libraries. Subsequent chapters will dive into these different tools in more detail.

Now that you’ve got Dask working on your local machine, if you want, you can jump on over to [Link to Come] and look at the different deployment mechanisms. For the most part, you can run the examples in local mode, albeit sometimes a little slower or smaller scale. However, the next chapter will look at the core concepts of Dask, and one of the (optional) upcoming examples both emphasizes the benefits of Dask running on multiple machines and is generally easier to explore on a cluster. If you don’t have a cluster available, you can may wish to set-up a simulated one using something like link::https://microk8s.io/$$[MicroK8s].

^([1](#ch02.xhtml_idm45301859102512-marker)) There are downsides to deploying your Dask application in this way, as discussed in [Link to Come], but it can be an excellent debugging technique.

^([2](#ch02.xhtml_idm45301851626448-marker)) When I run this on a cluster I get worse performance as there is overhead to distributing a task to a remote computer compared to the small delay.

^([3](#ch02.xhtml_idm45301851309792-marker)) If you are coming from Apache Spark, this is very different as only the driver/head node can launch tasks.

# Chapter 3\. Understanding enough of how Dask works

Now that you’ve run your first few tasks with Dask, it’s time to learn a little bit about what’s happening behind the scenes. Depending on if you are using Dask locally or in a distributed fashion the behavior can be a little different. While Dask does a good job of abstracting away many of the details of running on multiple threads or servers, having a solid grasp of how Dask is working will help you better decide both how and when to use it.

# Execution Backends

Dask has many different execution backends, however, I find it easiest to think about them in two groups, local and distributed. With local backends, you are limited in scale to what a single computer can handle. Local backends also have advantages like avoiding network overhead, simpler library management, and dollar cost^([1](#ch03.xhtml_idm45301850617120)).

## Local Backends

Dask’s three local backends are single-process, multithreaded, and multi-process. The single-process backend has no parallelism and is mostly useful for validating that a problem is caused by concurrency. Multi-threaded and multi-process backends are ideal for problems where the data is small, or the cost of copying it would be higher than computation time.

###### Tip

If you don’t configure a specific local backend, Dask will pick the backend based on the library you are working with.

The local multithreaded scheduler is able to avoid having to serialize data and inter-process-communication costs. The multithreaded backend is suited for tasks where the majority of the computation is happening in native code, outside of Python. This is the case for many numeric libraries, such as pandas and numpy. If that is the case for you, you can configure Dask to use multithreading in the config:

##### Example 3-1\. Dask Use Multithreading

```
dask.config.set(scheduler='threads')
```

The local multi-process backend has some additional overhead over multi-threaded, although it can be decreased on Unix & Unix-like systems^([2](#ch03.xhtml_idm45301850607584)). The multi-process backend is able to avoid Python’s global interpreter lock by launching separate processes. Launching a new process is more expensive than a new thread, and Dask needs to serialize data that moves between processes.^([3](#ch03.xhtml_idm45301850606960))

##### Example 3-2\. Dask Use Multiprocess

```
dask.config.set(scheduler='processes')
```

If you are running on a Unix system you can use the “forkserver” which will reduce the overhead of starting each Python interpreter^([4](#ch03.xhtml_idm45301852943856)). Using the forkserver will not reduce the communication overhead.

##### Example 3-3\. Dask Use Multiprocess Forkserver

```
dask.config.set({"multiprocessing.context": "forkserver", "scheduler": "processes"})
```

Dask’s local backends are designed for performance rather than testing that your code will work on a distributed scheduler. To test that your code will run remotely, you should use Dask’s Distributed scheduler with a “LocalCluster” instead.

## Distributed (Dask Client and Scheduler)

Dask has one distributed scheduler backend, that talks to many different types of clusters, including a “LocalCluster”. Each type of cluster is supported in its own library, which schedules the scheduler ^([5](#ch03.xhtml_idm45301850556064)) that the Dask client then connects to.

The Dask Client is your entry point into the Dask distributed scheduler. In [Link to Come] will be using Dask with a Kubernetes cluster, and if you have another type of cluster or want details please see [Link to Come].

### Auto-Scaling (also known as “Adaptive Deployments.”)

Some of Dask’s cluster backends, including Kubernetes, support auto-scaling, which Dask calls “adaptive deployments.” Auto-scaling is useful mostly in situations of shared cluster resources, or when running on cloud providers where the underlying resources are payed for by the hour.

### Important Limitations with the Dask Client

Dask’s client is not “fault-tolerant”, so while Dask can handle the failures of it’s workers, if the connection between the client and the scheduler is broken your application will fail. A common work around for this is scheduling the client in the same environment as the scheduler, although this does somewhat reduce the usefuleness of having the client and scheduler as separate components.

### Libraries & Dependencies in Distributed Clusters

Part of why Dask is so powerful is the Python ecosystem that it is in. While Dask will pickle ^([6](#ch03.xhtml_idm45301850523856)) and send our code to the workers, this doesn’t include the libraries we use.^([7](#ch03.xhtml_idm45301850522624)) To be able to take advantage of that ecosystem you need to be able to use additional libraries. During the exploration phase it is common to install packages at run-time as you discover that you need them.

The `PipInstall` worker plugin takes a list of packages and installs them at run-time on all of the workers. Looking back at the scraping example, to install bs4 you would call `distributed.diagnostics.plugin.PipInstall(["bs4"])`. Any new workers which are launched by Dask then need to wait for the package to be installed. The `PipInstall` plugin is ideal for quick prototyping when you are discovering which packages you need. You can think of `PipInstall` as the replacement for `!pip install` in a notebook over having a virtualenv.

To avoid the slowness of having to install packages each time a new worker is launched you should try and pre-install your libraries. Each cluster manager (e.g. YARN, Kubernetes, Coiled, Saturn, etc.) has its own ways for managing dependencies. This can be both run-time or setup-time where the packages are pre-installed. The specifics for the different cluster managers are covered in [Link to Come].

With, for example, Kubernetes, the default startup script checks for the presence of some key environment variables (`EXTRA_APT_PACKAGES`, `EXTRA_CONDA_PACKAGES`, and `EXTRA_PIP_PACKAGES`), which, in conjunction with customized worker specs can be used to add dependencies at runtime. Some of them, like Coiled & Kubernetes allow for adding dependencies when building an image for our workers. Others, like YARN, use pre-allocated conda/virtual environment packing.

###### Warning

It is very important to have the same version of Python and libraries installed on all of the workers and your client. Different versions of libraries can lead to outright failures or subtler data correctness issues.

# Dask’s Diagnostics User Interface

One of your first stops in understanding what your program is doing should be Dask’s Diagnostics UI. The UI allows you to see what Dask is executing, number of worker threads/processes/computers, memory utilization information, and much more. If you are running Dask locally, you will likely find the UI at `http://localhost:8787`.

If you’re using the Dask client to connect to a cluster the UI will be running on the scheduler node. You can get the link to the dashboard from `client.dashboard_link`.

###### Tip

For remote notebook users, the hostname of the scheduler node may not be reachable directly from your computer. One option is to use the jupyter proxy, for example I go to `https://jupyter.pigscanfly.ca/user/holdenk/proxy/dask-jovyan-4c81d51e-3.jhub:8787/status` to access the endpoint `dask-jovyan-4c81d51e-3.jhub:8787/status`.

The Dask UI during the running of the examples of this chapter is shown in [Figure 3-1](#ch03.xhtml_fig_dask_ui).

![DaskUI](assets/DaskUI.png)

###### Figure 3-1\. The Dask UI

The UI allows you to see what Dask is doing, what’s being stored on the workers, and explore the execution graph. I’ll revisit the execution graph more in the [“Visualize”](#ch03.xhtml_graph_visualize).

# Serialization and Pickling

Distributed and parallel systems depend on serialization, sometimes called pickling in Python, to share data and functions/code between processes. Dask uses a mixture of serialization techniques to match the use case, and provides hooks to extend by class when the defaults don’t meet your needs.

Cloudpickle serializes the functions and the generic Python types in Dask. Most Python code doesn’t depend on serializing functions, but cluster computing often does. Cloudpickle is a project designed for cluster computing and is able to serialize & de-serialize more functions than Python’s built-in pickle.

###### Warning

Dask has its own ability to extend serialization, but the registry methods are not automatically sent to the workers, and it’s not always used.^([8](#ch03.xhtml_idm45301850501952))

Dask has built-in special handling for numpy arrays, sparse, and cupy. These serializations tend to be more space-efficient than the default serializers. When you make a class that contains one of these types and does not require any special initialization, you should call `register_generic(YourClass)` from `dask.distributed.protocol` to take advantage of Dask’s special handling.

If you have a class that is not serializable, like in [Example 3-4](#ch03.xhtml_fail_to_ser), you can wrap it to add serialization functions to it as shown in [Example 3-5](#ch03.xhtml_custom_ser_with_pickle).

##### Example 3-4\. Dask Fails to Serialize

```
class ConnectionClass:
    def __init__(self, host, port):
        import socket
        self.socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.socket.connect((host, port))

@dask.delayed
def bad_fun(x):
    return ConnectionClass("www.scalingpythonml.com", 80)

# Fails to serialize
if False:
    dask.compute(bad_fun(1))
```

##### Example 3-5\. Custom Serialization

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

If you control the original class, you can also directly add the getstate / setstate methods instead of wrapping it as above.

###### Note

Dask automatically attempts to compress serialized data which generally improves performance. You can disable this by setting `distributed.comm.compression` to None.

# Partitioning / Chunking Collections

Partitioning gives you the ability to control the number of tasks used to process your data. If you have billions of rows, using one task for each row would spend more time scheduling the tasks than the work itself.

Dask uses slightly different terminology for partitioning in each of its collections. Understanding partitioning is key to being able to make the most efficient use of Dask. In Dask Partitioning impacts how data is located on your cluster, and the right partitioning for your problem can make order of magnitude level improvements. Partitioning has a few different aspects, like size of each partition, number of partitions, as well as optional properties like partition key, and sorted v.s. unsorted.

The number and size of partitions are closely related and impact the maximum parallelism. Partitions that are too small, or too many partitions, means that Dask will spend more time scheduling the tasks than running them. A general “sweet spot” for partition size is around 100mb~1Gb, but if your computation per element is very expensive smaller partition sizes can perform better.

Ideally your partitions should be similar in size to avoid stragglers. When you’ve got partitions of different sizes it is called “skewed.” There are many different sources of skew, ranging from input file sizes to key skew^([9](#ch03.xhtml_idm45301850330112)). In addition to equal size you also want to make sure that you have enough partitions to take advantage of all the CPU cores in your cluster. On the flipside, having too many partitions causes an excessive number of tasks or excessive network traffic. When your data gets too skewed, you will need to re-partition the data.

###### Tip

The Dask UI is a great place to see if you might have stragglers.

Dask Array’s partitions are called “chunks” representing the number of elements. Dask does not always know the size of each chunk, although it always knows the number of chunks, but when you apply a filter or load data Dask is unaware of the size of each chunk. Indexing or slicing a Dask array requires that Dask knows the size of each chunk so Dask can find the chunk(s) with the desired elements. Depending on how your Dask array was created, Dask may or may not know the size of each chunk. I’ll talk about this more in the Dask collection chapter. If you want to index into an array where Dask does not know the chunk sizes you will need to first call `compute_chunk_sizes()` on the array.When creating a Dask array from a local collection, you can specify the target chunk size as shown in [Example 3-6](#ch03.xhtml_custom_array_chunk_size).

##### Example 3-6\. Custom Array Chunk Size

```
distributed_array = da.from_array(list(range(0, 10000)), chunks=10)
```

Partitions/chunking doesn’t have to be static, and the `rechunk` function allows you to change the chunk size of a Dask array.

Dask Bag’s partitions are called partitions. Unlike with Dask Arrays, since Dask Bag’s do not support indexing, Dask does not track the number of elements in each partition. When you use scatter, Dask will try to partition the data as well as possible, but subsequent iterations can change the number of elements inside of each partition. Similar to Dask Arrays, when creating from a local collection you can specify the number of partitions of a bag, except the parameter is called `npartitions` instead of `chunks`.

You can change the number of partitions in a Bag by calling `repartition` with either `npartitions` (for a fixed number of partitions) or `partition_size` for a target size of each partition. Specifying `partition_size` is more expensive since Dask needs to do some extra computation to determine what the matching number of partitions would be.

You can think of data as keyed when there is an index, or the data can be looked up by a value – like in a hashtable. While Bag implements “keyed” operations like groupBy where values with the same key are combined, it’s partitioning does not have any idea of key and instead keyed operations always operate on all partitions.

Dataframes have the most options for partitioning. Dataframes can have partitions of different sizes, as well as known or unknown partitioning. With unknown partitioning, the data is distributed but Dask is unable to determine which partition holds a particular key. Unknown partitioning happens often as any operation which could change the value of a key results in unknown partitioning. The `known_divisions` property on a Dataframe allows you to see if Dask knows the partitioning, and the `index` property shows the splits used and the column.

If a Dataframe has the right partitioning, operations like groupBy which would normally involve a lot of inter-node communication can be executed with less communication. Accessing rows by id requires that the DataFrame is partitioned on that key. If you want to change the column that your DataFrame is partitioned on you can call `set_index` to change the index. Setting index, like all of the repartitioning operations, involves copying the data between workers, known as a shuffle.

###### Tip

The “right” partitioner for a dataset depends on not only the data but also your operations.

## Shuffles

Shuffling refers to transferring data between different workers to repartition the data. Shuffling can be the result of an explicit operation, like calling repartition, or implicit like grouping data together by key or performing an aggregation. Shuffles tend to be relatively expensive, so it’s useful to minimize how often they are needed and also reduce the amount of data they move.

The most straightforward case to understand shuffles are those when you explicitly ask Dask to repartition your data. In those cases you generally see many-to-many worker communication with the majority of the data needing to be moved over the network. This is naturally more expensive than situations where data is able to be processed locally as the network is much slower than RAM.

Another important way that shuffles happen is implicitly through a reduction/aggregation. In these cases, if parts of the reduction or aggregation can be applied prior to moving the data around, Dask is able to transfer less data over the network, making for a faster shuffle.

###### Tip

Sometimes you’ll see things referred to as “map-side” and “reduce-side”, this just really means before and after the shuffle.

We’ll explore more about how to minimize the impact of shuffles in the next two chapters where we introduce aggregations.

## Partitions During Load

So far you’ve seen how to control partitions when creating from a local collection as well as how-to change the partitioning of an existing distributed collection. Partitioning during the creation of a collection from delayed tasks is generally speaking 1:1, with each delayed task being its own partition. When loading data from files partitioning becomes a bit more complicated, like file layout and compression. Generally speaking, it is good practice to look at the partitioning of data you have loaded by calling `npartitions` for bags, `chunks` for arrays, or `index` for dataframes.

# Tasks, Graphs, and Lazy Evaluation

Tasks are the building blocks that dask uses to implement dask.delayed, futures, and operations on dask’s collections. Each task represents a small piece of computation that Dask can not break down any further. Tasks are often fine-grained, and when computing a result Dask will try and combine multiple tasks together into a single execution.

## Lazy Evaluation

Most of Dask is lazily evaluated, with the exception of Dask futures. Lazy evaluation shifts the responsibility for combining computations together from you to the scheduler. This means that Dask will, when it makes sense, combine multiple function calls. Not only that, but sometimes if just parts of a structure are needed, Dask is able to optimize by evaluating only the relevant parts (like `head` or `tail` calls). Implementing lazy evaluation requires Dask to construct a task graph. This task graph is also re-used for fault-tolerance.

Unlike the rest of Dask, futures are eagerly evaluated, which limits the optimizations available when chaining them together as the scheduler has a less complete view of the world when it starts executing the first future. Futures still create task graphs, and you can verify this by visualizing them in the next section.

## Visualize

Visualizing the task graph is an excellent tool for you to use while learning about task graphs and debugging in the future. The visualize function is defined both in the dask library as well as on all Dask objects. Instead of calling `.visualize` separately on multiple objects, you should call `dask.visualize` with the list of objects you are planning to compute to see how Dask combines the task graph.

You should try this out now by visualizing everyone’s favourite wordcount example from the previous chapter. When you call `dask.visualize` on `words_bag.frequencies()` you should get a result that looks something like [Figure 3-2](#ch03.xhtml_vis_ex).

![wordcount visualized](assets/wordcount-visualized.png)

###### Figure 3-2\. Visualized wordcount task graph

###### Tip

The Dask UI also shows visualized representations of the task graph, without needing to modify your code.

## Intermediate Task Results

Intermediate task results are generally removed as soon as the dependent task has started to execute. This can be less than optimal when we need to perform multiple computations on the same piece of data. One solution to this is combining all of our execution together into one call to `dask.compute`, so that Dask is able to keep the data around as needed. This breaks down in both the interactive case where we don’t know in advance what our computation is going to be and iterative cases. In those cases, some form of caching or persistence can be beneficial. You will learn about how to apply caching later in this chapter.

## Task Sizing

Dask uses a centralized scheduler, which is a common technique for many systems. It does mean however that while the general task scheduling overhead is 1ms, as the number of tasks in a system increases the scheduler can become a bottleneck, and the overhead can grow. Counter-intuitively this means as our system grows we may benefit from larger coarser-grained tasks.

## Too large Task Graphs

Sometimes the task graph itself can become too much for Dask to handle. This can show up as an out-of-memory exception on the client or scheduler or more commonly jobs that slow down with iterations. Most frequently this occurs with recursive algorithms. One common example of a situation where the graph can become too expensive to keep is distributed alternating least squares.

The first step when encountering a situation with a too-large task graph is to see if you can reduce the parallelism by using larger chunks of work or switching the algorithm. For example, if we think of fibonacci numbers computed with recursion, a better option would be using a dynamic programming or memoized solution instead of trying to distribute the computation task with Dask.

If you have an iterative algorithm, and there isn’t a better way to accomplish what you want, you can help Dask out by periodically writing out the intermediate work and reloading it.^([10](#ch03.xhtml_idm45301850190736)) By doing this Dask does not have to keep track of all of the steps involved in creating the data, but instead just needs to remember where the data is. The next two chapters will look at how to write and load data efficiently for these and other purposes.

###### Tip

In Spark the equivalent idea is expressed as “checkpointing.”

## Combining Computation

To take the most advantage of Dask’s graph optimization, it’s important to submit your work in larger batches. First off, when you’re blocking on the result with `dask.compute`, small batches can limit the parallelism. If you have a shared parent, say two results on the same data, submitting the computations together allows Dask to share the computation of the underlying data. You can verify if Dask is able to share a common node by calling visualize on your list of tasks, e.g. if you take example [Link to Come] and visualize both the tasks together you’ll see the shared node in [Link to Come].

Sometimes you can’t submit the computation together, but you still know that you want to re-use some data. In those cases you should explore persistence.

## Persist, Caching & Memoization

Persistence allows you to keep specified Dask collections in memory on the cluster. To persist a collection for future re-use just call `dask.persist` on the collection. If you choose persistence, you will be responsible for telling Dask when you are done with a distributed collection. Unlike Spark, Dask does not have an east `unpersist` equivalent, instead, you need to release the underlying futures for each partition as shown in [Example 3-7](#ch03.xhtml_manual_persist).

##### Example 3-7\. Manual persistence and memory management with Dask

```
df.persist
# You do a bunch of things on DF

# I'm done!
from distributed.client import futures_of
list(map(lambda x: x.release(), futures_of(df)))
```

###### Warning

A common mistake is to persist and cache things that are not used more than once, or are inexpensive to compute.

Dask’s local mode has a best-effort caching system based on cachey. Since this only works in local mode I won’t go into the details, but if you are running in local mode you can take a look at [the local cache documentation](https://docs.dask.org/en/stable/caching.xhtml).

###### Warning

Dask does not raise an error when you attempt to use Dask caching in a distributed fashion, it just won’t work. So when migrating code from local to distributed make sure to check for usage of Dask’s local caching.

# Fault Tolerance

Dask’s task graph is used to provide it’s fault tolerance, as in Spark. Fault Tolerance becomes increasingly important the more computers you use. When you are using Dask on a single computer the concept of fault tolerance is less important since if your one computer fails there is nothing to recover. However, when you have 100s of machines, the odds of any one of those machines failing goes up. There are many different kinds of failures in a distributed system, but thankfully many of them can be handled in the same way.

Dask automatically retries tasks where the scheduler loses connection to the worker. This retry is accomplished by using the same graph of computation Dask uses for lazy evaluation.

###### Warning

The dask client is **not** fault-tolerant to network issues connecting to the scheduler. One mitigation technique you can use is running your client in the same network as the scheduler.

Machine failure is a fact of life with distributed systems. When a worker fails, Dask will treat it in the same way as a network failure, retrying any necessary tasks. However, Dask can not recover from failures of the scheduler of your client code.^([11](#ch03.xhtml_idm45301850144832)) This makes it important that when you are running in a shared environment it is important to run your client and scheduler nodes at a high priority to avoid pre-emption.

Dask automatically retries software failures that exit or crash the worker. Much like machine failure, from Dask’s point of view a worker exiting and a network failure look the same.

IOErrors and OSErrors exceptions are the only two classes of exceptions Dask will retry. If your worker process raises one of these errors, they are pickled and transferred over to the scheduler. Dask’s scheduler then retries the task. If your code encounters an IOError which should not be retried (e.g. say a webpage which doesn’t exist), you’ll need to wrap it in another exception to keep Dask from retrying it.

Since Dask retries failed computation, it’s important to be careful with side-effects or changing values. For example, if you have a Dask Bag of transactions and were to update a database as part of a `map`, Dask might re-execute some of the operations on that bag multiple times resulting in the update to the database happening more than once. If we think of a withdrawal from an ATM, we can see how this would result in some unhappy customers, and incorrect data. Instead if you need to mutate small bits of data you can bring it back to a local collection.

If your program encounters any other exceptions, Dask will return the exception to your main thread.^([12](#ch03.xhtml_idm45301850141984))

# Conclusion

After this chapter you should have a good grasp of how Dask is able to scale your Python code. You should now understand the basics of partitioning, why this matters, task sizing, and Dask approach to fault tolerance. This will hopefully set you up well for deciding when to apply Dask and the next few chapters where we do a deeper dive on Dask’s collection libraries. In the next chapter we’ll focus on Dask’s DataFrames as they are the most full-featured of Dask’s distributed collections.

^([1](#ch03.xhtml_idm45301850617120-marker)) Unless you work for a cloud provider and computers are close enough to free. If you do work for a cloud provider please send me cloud credits.

^([2](#ch03.xhtml_idm45301850607584-marker)) Including OSX & Linux

^([3](#ch03.xhtml_idm45301850606960-marker)) This also involves having to store a second copy of any object that is in the driver thread and then used in a worker. Since Dask shards it’s collections this doesn’t generally blow up as quickly as with “normal” multiprocessing.

^([4](#ch03.xhtml_idm45301852943856-marker)) [*https://docs.python.org/3/library/multiprocessing.xhtml#contexts-and-start-methods*](https://docs.python.org/3/library/multiprocessing.xhtml#contexts-and-start-methods)

^([5](#ch03.xhtml_idm45301850556064-marker)) Say that five times fast

^([6](#ch03.xhtml_idm45301850523856-marker)) Sometimes also called “serialization”, covered in detail in [“Serialization and Pickling”](#ch03.xhtml_ser_pick_dtl)

^([7](#ch03.xhtml_idm45301850522624-marker)) Automatically picking up and shipping the libraries would be very hard and also slow, although it can be done under certain circumstances.

^([8](#ch03.xhtml_idm45301850501952-marker)) See dask-distributed github issues 5561 and 2953

^([9](#ch03.xhtml_idm45301850330112-marker)) When keyed

^([10](#ch03.xhtml_idm45301850190736-marker)) You could also collect and scatter if the dataset is small enough.

^([11](#ch03.xhtml_idm45301850144832-marker)) This is common for most systems like this. Spark does have limited ability to recover from head node failure, but has many restrictions and is not frequently used.

^([12](#ch03.xhtml_idm45301850141984-marker)) For those migrating from Spark, this retry behaviour is different. Spark will retry most exceptions, whereas Dask will only retry errors resulting in a worker exiting, or IOError or OSError.

# Chapter 4\. Dask DataFrame

Pandas DataFrames, while popular, quickly run into memory constraints as data sizes grow since they store the entire data in memory. Pandas DataFrames have a robust API for all kinds of data manipulation and are frequently the starting point for many analytics and machine learning projects. While pandas itself does not have machine learning built in, data scientists often use it as part of data and feature preparation during the exploratory phase of new projects. As such, scaling Pandas DataFrames to be able to handle large data sets is of vital importance to many data scientists. Most data scientists are already familiar with the pandas libraries, and Dask’s DataFrame implements much of the pandas API while adding the ability to scale.

Dask is one of the first to implement a usable subset of the pandas APIs, other projects like Spark have added their approaches. This chapter assumes you have a good understanding of the pandas DataFrame APIs; if not, you should check out *Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython* by Wes McKinney.

You can often use Dask DataFrames as a replacement for Pandas DataFrames with minor changes thanks to duck-typing. However, this can have performance drawbacks, and some functions are not present. These drawbacks come from the distributed parallel nature of Dask, which adds communication costs for certain types of operations. In this chapter, you will learn how to minimize these performance drawbacks and work around any missing functionality.

Dask DataFrames requires that your data and your computation are well suited to Pandas DataFrames. Dask has bag’s for unstructured data, arrays for array structured data, delayed for arbitrary functions, and actors for stateful operations. If even at a small scale, you wouldn’t consider using pandas for your problem, Dask DataFrames are probably not the right solution.

# How Dask DataFrames Are Built

Dask DataFrames build on top of Pandas DataFrames. Each partition^([1](#ch04.xhtml_idm45301850103072)) is stored as a pandas DataFrame. Using pandas DataFrames for the partitions simplifies the implementation of much of the APIs. This is especially true for row-based operations, where Dask passes the function call down to each pandas DataFrame.

Most of the distributed components of Dask’s DataFrames use the three core building blocks `map_partitions`, `reduction`, and `rolling`. You mostly won’t need to call these functions directly, instead, you will use higher-level APIs, but understanding them and how they work is important to understanding how Dask works. `shuffle` is a critical building block of distributed DataFrames for re-organizing your data. Unlike the other building blocks, you may use it directly more frequently as Dask is unable to abstract away partitioning.

# Loading and Writing

Data analytics are only as valuable as the data they have access to, and our insights are only helpful if they result in action. Since not all of our data is in Dask, it’s essential to read and write data from the rest of the world. So far, the examples in this book have mainly used local collections, but you have many more options.

Dask supports reading and writing many standard file formats and file systems. These formats include CSV, HDF, fixed-width, Parquet, and ORC. Dask supports many of the standard distributed file systems, from HDFS to S3, and reading from “regular” file systems.

###### Tip

Reading from “regular” “local” files can be complicated in Dask as the files need to exist on all workers. If a file only exists on the head node, consider copying to a distributed filesystem like S3 or NFS, or load it locally and use Dask’s “client.scatter” function to distribute the data if it’s small enough. Sufficiently small files *may* be a sign that you don’t yet need Dask, unless the processing on them is complex/slow.

## Formats

Dask’s DataFrame loading and writing functions start with `to_` or `read_` as the prefixes. Each format has its own configuration, but in general, the first positional argument is the location of the data to be read. The location can be a wildcard path of files (e.g., “s3://test-bucket/magic/*”), a list of files, or a regular file location.

###### Note

Wildcard paths only work with filesystems that support directory listing. For example, they do not work on HTTP.

When loading data, breaking the data into the right number of partitions will speed up all of your operations. As discussed, more partitions allow for more parallelism but have a non-zero overhead. The different formats have slightly different ways to control this. HDF takes `chunksize`, indicating the number of rows per-partition. Parquet also takes `split_row_groups`, which takes an integer of logical partitioning desired out of the parquet file, and Dask will split the whole set into those chunks, or less. If not given, the default behavior is each partition to correspond to a parquet file. The text-based formats (CSV, fixed-width, etc.) take a `blocksize` parameter with the same meaning as Parquet’s `chunksize` but a maximum value of 64MB. You can verify this by loading a dataset and seeing the number of tasks and partitions increase with smaller target sizes as in [Example 4-1](#ch04.xhtml_ex_load_1kb).

##### Example 4-1\. Dask DataFrame load CSV with 1KB junks

```
many_chunks = dd.read_csv(url, blocksize="1kb")
many_chunks.index
```

Loading CSV and JSON files is more complicated as, unlike self-describing data types, they don’t have any schema information encoded. Dask DataFrames need to know the types of the different columns to serialize the data correctly. By default, Dask will automatically look at the first “few” records and guess the data types for each column. This process is known as schema inference, and can be quite slow.

##### Example 4-2\. Dask DataFrame load CSV depending entirely on inference

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021")
```

Unfortunately, schema inference does not always work. For example, if you try and load the UK’s gender pay gap disparity data, from [*https://gender-pay-gap.service.gov.uk/viewing/download-data/2021*](https://gender-pay-gap.service.gov.uk/viewing/download-data/2021), when you try and access the data, as in [Example 4-2](#ch04.xhtml_ex_load_uk_gender_pay_gap_infered), you will get an error of “Mismatched dtypes found in `pd.read_csv`/`pd.read_table`“. When Dask’s column type inference is incorrect you can override it (per-column) by specifying the `dtype` parameter as shown in [Example 4-3](#ch04.xhtml_ex_load_uk_gender_pay_gap).

##### Example 4-3\. Dask DataFrame load CSV and specify data type

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    dtype={'CompanyNumber': 'str', 'DiffMeanHourlyPercent': 'float64'})
```

###### Note

In theory, you can have Dask sample more records by specifying more bytes with the `sample` parameter, but this does not currently fix the problem^([2](#ch04.xhtml_idm45301849979840)).

Even when schema inference does not return an error, depending on it has a number of drawbacks. Schema inference involves sampling data and its results are therefore both probabilistic and slow. When you can, you should use self-describing formats or otherwise avoid schema inference your data loading will be faster and more reliable. Some common self-describing formats you may encounter include Parquet, Avro, and ORC.

Adding file formats is a lot of work, especially if there are no existing Python libraries. If there are existing libraries, you might find it easier to read the raw data into a bag and parse it with a map function, which I’ll explore more of in the next chapter.

###### Tip

Dask does not detect sorted data on-load. Instead, if you have pre-sorted data, add the “sorted=true” parameter when setting an index to take advantage, which you will learn about in the next section. If you specify this when the data is not sorted, you may get silent data corruption.

You can also connect Dask to databases or microservices. Dask has built-in support for loading SQL databases using SQLAlchemy. For Dask to split up the query on multiple machines, you need to give Dask an “index” key. Often SQL databases will have a primary key or numerical index key that you can use for this purpose. e.g. `read_sql_table("customers", index_col="customer_id")`.

More advanced connections to databases or microservices are best made using the bag interface and writing your custom load code, which you will learn more about in the next chapter.

## File Systems

Loading data can be a substantial amount of work and a bottleneck, so Dask distributes this like most other tasks. If you are using Dask distributed, each worker must have access to the files to parallelize the loading. Rather than copying the file to each worker, network file systems allow everyone to access the files. Dask’s file access layer uses the FSSPEC library^([4](#ch04.xhtml_idm45301849959968)) to access the different file systems. Since FSSPEC supports such a range of file systems, it does not install the requirements for every supported file system. You can see what file systems are supported and which ones need additional packages by running:

##### Example 4-4\. Dask DataFrame list supported filesystems

```
df = dd.read_csv(
    "https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    dtype={'CompanyNumber': 'str', 'DiffMeanHourlyPercent': 'float64'})
```

Many filesystems require some kind of configuration, be it endpoint or credentials. Often new filesystems, like MINIO, offer S3 compatible APIs but overload the endpoint and require some extra configuration to function. With Dask you specify the configuration parameters to the read/write function with `storage_options`. Everyone’s configuration here will likely be a bit different^([5](#ch04.xhtml_idm45301849883808)). Dask will use your storage_options dict as the keyword arguments to the underlying FSSPEC implementation. For example, my storage_options for minio are shown in [Example 4-5](#ch04.xhtml_minio_storage_options).

##### Example 4-5\. Dask Configure MINIO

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

# Indexing

Indexing into a DataFrame is one of the powerful features of pandas, but comes with some restrictions when moving into a distributed system like Dask. Since Dask does not track the size of each partition, positional indexing by row is not supported. You can use positional indexing into columns, as well as label indexing for columns or rows.

Indexing is frequently used to filter the data to only have the components you need. I did this for the San Francisco Covid data by looking at just the case rates for people of all vaccine statuses, as shown in [Example 4-6](#ch04.xhtml_index_covid_data).

##### Example 4-6\. Dask DataFrame Indexing

```
mini_sf_covid_df = (sf_covid_df
                    [sf_covid_df['vaccination_status'] == 'All']
                    [['specimen_collection_date', 'new_cases']])
```

If you truly need positional indexing by row, you can implement your own by computing the size of each partition and using this to select the desired partition subsets. This is very inefficient, so Dask avoid implementing directly so you make an intentional choice before doing this.

# Shuffles

As mentioned in the previous chapter, shuffles are expensive. The primary causes of the expensive nature of shuffles are the the serialization overhead in moving data between processes and the comparative slowness of networks relative to reading data from memory. These costs scale as the amount of data being shuffled increases, so Dask has techniques to reduce the amount of data being shuffled. These techniques depend on certain data properties or the operation being performed.

## Rolling windows and map_overlap

One situation that can trigger the need for a shuffle is a rolling window, where at the edges of a partition your function needs some records from its neighbors. Dask Dataframe has a special `map_overlap` function in which you can specify a `look-after` window (also called a look-ahead window) and `look-before` window (also called a look-back window) of rows to transfer (either an integer or a time delta). The simplest example taking advantage of this is a rolling average shown in [Example 4-7](#ch04.xhtml_rolling_date_ex).

##### Example 4-7\. Dask DataFrame rolling average

```
def process_overlap_window(df):
    return df.rolling('5D').mean()

rolling_avg = partitioned_df.map_overlap(
    process_overlap_window,
    pd.Timedelta('5D'),
    0)
```

Using `map_overlap` allows Dask to transfer only the data needed. For this implementation to work correctly, your minimum partition size needs to be larger than your largest window.

###### Warning

Dask’s rolling windows will not cross multiple partitions. If your DataFrame is partitioned so that the look-after or look-back is greater than the length of the neighbor’s partition, the results will either fail or be incorrect. Dask validates this for timedelta look-after, but no such checks are performed for look-backs or integer look-after.

An effective, but expensive, technique to work around the single-partition look-ahead / look-behind of Dask is to `repartition` your Dask DataFrames.

## Aggregations

Aggregations are another special case that can reduce the amount of data that needs to be transferred over the network. Aggregations are functions which combine records. If you are coming from a map/reduce or Spark background, reduceByKey, is the classic aggregation. Aggregations can either be “by key” or global across an entire DataFrame.

To aggregate by key, you first need to call `groupby` with the column(s) representing the key, or the keying function to aggregate on. For example, calling `df.groupby("PostCode")` groups your DataFrame by postal code, or calling `df.groupby(["PostCode", "SicCodes"])` uses a combination of columns for grouping. Function-wise, many of the same pandas aggregates are available, but the performance of aggregates in Dask are very different than with local pandas DataFrames.

###### Tip

If you’re aggregating by partition key, Dask can compute the aggregation without needing a shuffle.

The first way to speed up your aggregations is to reduce the columns that you are aggregating on, since the fastest data to process is no data. Finally, when possible, doing multiple aggregations at the same time reduces the number of times the same data needs to be shuffled. Therefor if you need to compute the average and the max you should compute both at the same time.

##### Example 4-8\. Dask DataFrame Max Mean Together

```
dask.compute(
    raw_grouped[["new_cases"]].max(),
    raw_grouped[["new_cases"]].mean())
```

For distributed systems like Dask, if an aggregation can be partially evaluated and then merged, you can potentially combine some records pre-shuffle. Not all partial aggregations are created equal. What matters with partial aggregations is the amount of data is reduced when merging values with the same key compared to the original multiple values.

The most efficient aggregations take a sublinear amount of space regardless of the number of records. Some of these can take constant space such as sum, count, first, minimum, maximum, mean, and standard deviation. More complicated tasks, like quantiles and distinct counts, also have sublinear approximation options. These approximation options can be great, as exact answers can require linear growth in storage.

Some aggregation functions are not sublinear in growth, but “tend to” or “might” not grow too quickly. Counting the distinct values is in this group, but if all your values are unique there is no space-saving.

To take advantage of efficient aggregations, you need to use a built-in aggregation from Dask, or write your own using Dask’s aggregation class. Whenever you can, use a built-in. Built-ins not only require less effort, but also are often faster. Not all of the pandas aggregates are directly supported in Dask, so sometimes your only choice is to write your own aggregate.

If you choose to write your own aggregate, you have three functions to define: `chunk` for handling each group-partition/chunk, `agg` to combine the results of `chunk` between partitions, and (optionally) `finalize` to take the result of `agg` and produce a final value.

The fastest way to understand how to use partial aggregation is by looking at an example that uses all three functions. Using weighted average in [Example 4-9](#ch04.xhtml_weight_avg), can help you think of what is needed for each function. The first function needs to compute the weighted values and the weights. The `agg` function combines these by summing each side part of the tuple. Finally, the `finalize` function divides the total by the weights.

##### Example 4-9\. Dask custom aggregate

```
# Write a custom weighted mean, we get either a DataFrameGroupBy 
# with multiple columns or SeriesGroupBy for each chunk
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

In some cases, like a pure summation, you don’t need to do any post processing on `agg`’s output; so you can skip the finalize function.

Not all aggregations must be by key; you can also compute aggregations across all rows. Dask’s custom aggregation interface, however, is only exposed with by key operations.

Dask’s built-in full DataFrame aggregations use a lower level interface called `apply_contact_apply`, for partial aggregations. Rather than learn two different APIs for partial aggregations, I prefer to do a static `groupby` by providing a constant grouping function. This way, we have to know only one interface for aggregations. You can use this to find the aggregate COVID-19 numbers across the DataFrame, as shown in [Example 4-10](#ch04.xhtml_agg_entire).

##### Example 4-10\. Aggregate entire DataFrame

```
raw_grouped = sf_covid_df.groupby(lambda x: 0)
```

When built-in aggregation exists, they will likely be better than one you or I would write. Sometimes a partial aggregation is partially implemented, as in the case of Dask’s HyperLogLog: it is implemented only for full DataFrames. You can often translate simple aggregations using `apply_contact_apply` or `aca` by copying the `chunk` function, using the `combine` parameter for `agg`, and using the `aggregate` parameter for `finalize`. This is shown via porting Dask’s HyperLogLog implementation in [Example 4-11](#ch04.xhtml_custom_agg_hyperloglog).

##### Example 4-11\. Wrapping Dask’s HyperLogLog in dd.Aggregation

```
# Wrap Dask's hyperloglog in dd.Aggregation

from dask.dataframe import hyperloglog

approx_unique = dd.Aggregation(
    name='aprox_unique',
    chunk=hyperloglog.compute_hll_array,
    agg=hyperloglog.reduce_state,
    finalize=hyperloglog.estimate_count)

aggregated = (df_diff_with_emp_size.groupby("PostCode")
              ["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean))
```

Slow/inefficient aggregations (or those very likely to cause an out of memory exception) use storage proportional to the records being aggregated. Examples from this slow group include making a list and naively computing exact quantiles.^([6](#ch04.xhtml_idm45301849386576)) With these slow aggregates, using Dask’s aggregation class has no benefit over the `apply`, API which you may wish to use for simplicity. For example, if you just wanted a list of employer IDs by postal code, rather than having to write three functions you could use a one-liner like `df.groupby("PostCode")["EmployerId"].apply(lambda g: list(g))`. Dask implements the `apply` function as a “full-shuffle” which is covered in the next section.

###### Warning

Dask is unable to apply partial aggregations when you use the `apply` function.

## Full shuffles and partitioning

If an operation seems to be slower inside of Dask than you would expect from local working in local Data Frames it might be because it requires a full shuffle. An example of this is sorting which is inherently expensive in distributed systems because it, most often, requires a shuffle. Full shuffles are sometimes an unavoidable part of working in Dask. Counterintuitively, while full shuffles are themselves slow, you can use them to speed up future operations that are all happening on the same grouping key(s). As mentioned in the aggregation section, one of the ways a full shuffle is triggered is by using the `apply` method when partitioning is not aligned.

### Partitioning

You will most commonly use full-shuffles to repartition your data. It’s important to have the right partitioning when dealing with aggregations, rolling windows, or look-ups/indexing. As discussed in the rolling window section, Dask cannot do more than one partition worth of look-ahead or look-behind, so having the right partitioning is required to get the correct results. For most other operations, having incorrect partitioning will slow down your job.

Dask has three primary methods for controlling the partitioning of a DataFrame: `set_index` `repartition`, and `shuffle`. You use `set_index` when changing the partitioning to a new key/index. `repartition` keeps the same key/index but changes the splits. `repartition` and `set_index` take similar parameters, with `repartition` not taking an index key name. In general, if you are not changing the column used for the index, you should use `repartition`. `shuffle` is a bit different since it does not produce a “known” partitioning scheme that operations like `groupby` can take advantage of.

| Method | Changes Index Key | Sets Number of Partitions | Results in a “known” partitioning scheme | Ideal Use Case |
| --- | --- | --- | --- | --- |
| set_index | Yes | Yes | Yes | Changing the index key |
| repartition | No | Yes | Yes | Increasing / decreasing number of partitions |
| shuffle | No | Yes | No | Skewed distribution of key^([a](#ch04.xhtml_idm45301849329552)) |
| ^([a](#ch04.xhtml_idm45301849329552-marker)) Hashes the key for distribution which can help randomly distribute skewed data **if** the keys are unique (but clustered). |

The first step of getting the right partitioning for your DataFrame is whether you want an index. Indexes are useful when filtering data by an indexed value, indexing, grouping, and almost any other “by key” type operation. One such by key operation would be a `groupby`, then the column being grouped on could be a good candidate for the key. If you use a rolling window over a column, that column must be the key, which makes choosing the key relatively easy. Once you’ve decided on an index, you can call `set_index` with the column name of the index (e.g. `set_index("PostCode")`). This will, under most circumstances, result in a shuffle, so it’s a good time to size your partitions.

###### Tip

If you’re unsure what the current key used for partitioning is, you can check the `index` property to see the partitioning key.

Once you’ve chosen your key, the next question is how to size your partitions. The advice in [“Partitioning / Chunking Collections”](#ch03.xhtml_basic_partitioning) generally applies here: shoot for enough partitions to keep each machine busy, but keep in mind the general sweet spot of 100mb to 1gb. Dask generally computes pretty even splits if you give it a target number of partitions.^([7](#ch04.xhtml_idm45301849323168)) Thankfully, `set_index` will also take `npartitions`. To repartition the data by postal code, with 10 partitions, you would add `set_index("PostCode", npartitions=10)`, otherwise Dask will default to the number of input partitions.

If you plan to use rolling windows, you will likely need to ensure that you have the right size (in terms of key range) covered in each partition. To do this as part of `set_index`, you would need to compute your own divisions to ensure each partition has the right range of records present. Divisions are specified as a list starting from the minimal value of the first partition up to the maximum value of the last partition. Each value in between is a “cut” point for between the pandas DataFrames that make up the Dask DataFrame. To make a DataFrame with `[0, 100) [100, 200), (300, 500]` you would write `df.set_index("NumEmployees", divisions=[0, 100, 200, 300, 500])`. Similarly for the date range, to support a rolling window of up to 7 days, from the start of the pandemic to this writing is shown in [Example 4-12](#ch04.xhtml_set_index_with_rolling_window).

##### Example 4-12\. Dask DataFrame rolling window with set_index

```
divisions = pd.date_range(
    start="2021-01-01",
    end=datetime.today(),
    freq='7D').tolist()
partitioned_df_as_part_of_set_index = mini_sf_covid_df.set_index(
    'specimen_collection_date', divisions=divisions)
```

###### Warning

Dask, including for rolling time windows, assumes that your partition index is monotonically^([8](#ch04.xhtml_idm45301849249072)) increasing.

So far, you’ve had to specify the number of partitions, or the specific divisions, but you might be wondering if Dask can just figure this out itself. Thankfully, Dask’s repartition function has the ability to pick divisions for a given target size. However, doing this is a non-trivial cost as Dask must evaluate the DataFrame as well as the repartition itself.

##### Example 4-13\. Dask DataFrame automatic partitioning

```
reparted = indexed.repartition(partition_size="20kb")
```

###### Warning

Dask’s set_index has a similar `partition_size` parameter, but as of the writing, only works to reduce the number of partitions (see [*https://github.com/dask/dask/issues/7110*](https://github.com/dask/dask/issues/7110)).

As you’ve seen at the start of this chapter, when writing DataFrame, each partition is given its own file, but sometimes this can result in files that are too big or too small. Some tools can only accept one file as input, so you need to repartition everything into a single partition. Other times, the data storage system is optimized for a certain file size, like HDFS’ default block size of 128mb. The good news is the methods techniques, such as `repartition` or `set_index` solves these problems for you.

# Embarrassingly Parallel Operations

Dask’s `map_partitions` function applies a function to each of the partitions underlying pandas DataFrames, and the result is also a pandas DataFrame. Functions implemented with `map_partitions` are embarrassingly parallel^([9](#ch04.xhtml_idm45301849222480)) since they don’t require any inter-worker transfer of data. Dask implements `map` with `map_partitions`, as well as many row-wise operations. If you want to use a row-wise operation that you find missing, you can implement it yourself, as shown in [Example 4-14](#ch04.xhtml_filna_ex).

##### Example 4-14\. Dask DataFrame `fillna`

```
def fillna(df):
    return df.fillna(value={"PostCode": "UNKNOWN"}).fillna(value=0)

new_df = df.map_partitions(fillna)
# Since there could be an NA in the index clear the partition / division information
new_df.clear_divisions()
```

You aren’t limited to calling pandas’ built-ins as above. Provided that your function takes and returns a DataFrame, you can do pretty much anything you want inside `map_partitions`.

The full pandas API is too long to cover in this chapter, but if a function can operate on a row-by-row basis without any knowledge of the rows before or after, it may already be implemented in Dask Dataframes using map_partitions.

When using `map_partitions` on a DataFrame, you can change anything about each row, including the key that it is partitioned on. If you **are** changing the values in the partition key, you **must** either clear the partitioning information on the resulting DataFrame with `clear_divisions()` **or** specify the correct indexing with `set_index` which you’ll learn more about in the next section.

###### Warning

Incorrect partitioning information can result in incorrect results, not just exceptions, as Dask may miss relevant data.

# Working with Multiple DataFrames

Pandas and Dask have four common functions for combining DataFrames. At the root is the `concat` function, which allows joining DataFrames on any axis. Concatenating DataFrames is generally slower in Dask since it involves interworker communication. The other three functions are `join`, `merge`, and `append`, which all implement special cases for common situations on top of `concat`, and have slightly different performance considerations. Having good divisions/partitioning, in terms of key selection and number of partitions, makes a huge difference when working on multiple DataFrames.

Dask’s `join` and `merge` functions take most of the standard pandas arguments along with an extra, optional, `npartitions`. `npartitions` specifies a target number of output partitions, but is used for only hash based joins (which you’ll learn about in the join type section). Both automatically repartition your input DataFrames if needed. This is great, as you might not know the partitioning, but since repartitioning can be slow, explicitly using the lower level `concat` function when you don’t expect any partitioning changes to be needed can help catch performance problems early. Dask’s `join` can take more than two DataFrames at a time only when doing a “left” or “outer” join type.

###### Tip

Dask has special logic to speed up multi-DataFrame joins, so in most cases, rather than do `a.join(b).join(c).join(d).join(e)`, you will benefit from doing `a.join([b, c, d, e])`. However, if you are performing a left join with a a small dataset, then the first syntax may be more efficient.

When you combine or `concat` DataFrames by row^([10](#ch04.xhtml_idm45301849122784)) the performance depends on if divisions of the DataFrames being combined are “well ordered.” We call the divisions of a series of DataFrames well ordered if all the divisions are known, and the highest division of the previous DataFrame is below that of the lowest division of the next. If any input has an unknown division, Dask will produce an output without known partitioning. With all known partitions Dask treats row-based concatenations as a metadata only change, and will not perform any shuffle. This requires that there is no overlap between the divisions. There is also an extra `interleave_partitions` parameter, which will change the join type for row based combinations to one without the input partitioning restriction and resulting in a known partitioner. Dask DataFrame’s with known partitioners can support faster lookups and operations by key.

Dask’s column based `concat` (similar to a SQL JOIN) also has restrictions around the divisions/partitions of the DataFrames it is combining. Dask’s version of concat supports only “inner” or full “outer” join, not “left” or “right.” Column based joins require that all inputs have known partitioners and also result in a DataFrame with known partitioning. Having a known partitioner can be useful for subsequent joins.

###### Warning

Don’t use Dask’s concat when operating by row on DataFrame with unknown divisions as it will likely return incorrect results. ^([11](#ch04.xhtml_idm45301849119776))

## Multi-DataFrame Internals

Dask uses four techniques —  hash, broadcast, partitioned, and `stack_partitions` — to combine DataFrames, and each have very different performance. These four functions do not map 1:1 with the join functions you choose from. Rather, Dask chooses the technique based on the indexes, divisions, and requested join type (e.g. outer/left/inner). The three column-based join techniques are hash joins, broadcast, and partitioned joins. When doing row based combinations (e.g. `append`), Dask has a special technique called `stack_partitions` that is extra fast. It’s important that you understand the performance of each of these techniques and the conditions that will cause Dask to pick which approach.

**Hash** joins are the default which Dask uses when no other join technique is suitable. Hash joins shuffle the data for all the input DataFrames to partition on the target key. Hash joins use the hash values of keys, which results in a DataFrame that is not in any particular order. As such the result of hash joins do not have any known divisions.

**Broadcast** joins are ideal for joining large dataframes with small dataframes. In a broadcast join, Dask takes the smaller DataFrame and distributes it to all of the workers. This means that the smaller DataFrame must be able to fit in memory. To tell Dask that a DataFrame is a good candidate for broadcasting, you make sure it is all stored in one partition, e.g. call `repartition(npartitions=1)`.

**Partitioned joins** happen when combining DataFrames along an index where the partitions/divisions are known for all the DataFrames. Since the input partitions are known, Dask is able to align the partitions between the DataFrames, involving less data transfer as each output partition has a smaller than full set of inputs.

Since partition and broadcast joins are faster, doing some work to help Dask can be worth it. For example, concatenating several DataFrames with known and aligned partitions/divisions, and one DataFrame which is unaligned, will result in an expensive hash join. Instead, try to either set the index and partition on the remaining DataFrame, or join the less expensive DataFrames first then perform the expensive join after.

The fourth, **`stack_partitions`,** is different from all of the other options since it doesn’t involve any movement of data. Instead, the resulting DataFrame partitions list is a union of the upstream partitions from the input DataFrames. Dask uses stack_partitions for most row-based combinations except when all of the input DataFrame divisions are known and they are not well ordered and you ask Dask to `interleave_partitions`. The `stack_partitions` technique is able to provide known partitioning in its output only when the input divisions are known and well ordered. If all of the divisions are known but not well ordered and you set `interleave_partitions` Dask will use a partitioned join instead. While this approach is comparatively inexpensive, it is not free, and can result in an excessively large number of partitions requiring you repartition anyway.

## Missing functionality

Not all multi-DataFrame operations are implemented, like `compare`, which leads into the next section about the limitations of Dask DataFrames.

# What Does Not Work

Dask’s DataFrame implements most, but not all, of the pandas DataFrame API. Some of the pandas API is not implemented in Dask because of the development time involved. Other parts are not used to avoid exposing an API that would be unexpectedly slow.

Sometimes the API is just missing small parts, as both pandas and Dask are under active development. An example is the `split` function from [Example 2-8](#ch02.xhtml_wc_dataframe). In local pandas, instead of doing `split().explode()`, you could have called `split(expand=true)`. Some of these can be excellent places where you can get involved and [contribute to the Dask project](https://github.com/dask/dask/contribute) if you are interested.

Some libraries do not parallelize as well as others. In these cases, a common approach is to try to filter or aggregate the data down enough that it can be represented locally and then apply the local libraries to the data. For example, with graphing, it’s common to pre-aggregate the counts or take a random sample and graph the result.

While much of the pandas DataFrame API will work, before you swap in Dask DataFrame, it’s important to make sure you have good test coverage to catch the situations where it does not.

# What’s Slower

Usually, using Dask DataFrames will improve performance, but not always. Generally, smaller datasets will perform better in local pandas. As discussed, anything involving shuffles is generally slower in a distributed system than in a local one. Iterative algorithms can also produce large graphs of operations, which are slow to evaluate in Dask compared to traditional greedy evaluation.

Some problems are generally unsuitable for data-parallel computing. For example, writing out to a data store with a single lock that has more parallel writers will increase the lock contention and may make it slower than if a single thread was doing the writing. In these situations, you can sometimes repartition your data or write individual partitions to avoid lock contention.

# Handling Recursive Algorithms

Dask’s lazy evaluation, powered by its lineage graph, is normally beneficial, allowing it to combine steps automatically. However, when the graph gets too large Dask can struggle to manage it, which often shows up as a slow driver process or notebook, and sometimes an out of memory exception. Thankfully, you can work around this by writing out your DataFrame and reading it back in. Generally, Parquet is the best format for doing this as it is space-efficient and self-describing, so no schema inference is required.

# What other functions are different

For performance reasons, various parts of Dask DataFrames behave a little differently than local Dataframes.

*   reset_index - the index will start back over at zero on each partition

*   kurtosis - uses does not filter out NaNs, uses scipy defaults

*   concat - instead of coercing category types, each category type is expanded to the union of all of the categories it is concatenated with.

*   sort_values - Dask only supports single column sorts

*   When joining more than two DataFrames at the same time the join type must be one of outer or left.

In our opinion it’s important to be especially careful anytime you use any of these functions when porting your code to use Dask DataFrames, and these could result in difficult to track down correctness issues.

When porting existing pandas code to Dask, consider using the local single-machine version to produce test data sets to compare the results with to ensure that all changes are intentional.

# Data Science with Dask dataframe: putting it together

Dask Dataframe has already proven to be a popular framework for big data uses, so we wanted to highlight a common use case and considerations. Here, we use a canonical data science challenge dataset, the NYC Yellow taxicab, and walk through what a data engineer working with this dataset might consider. In the subsequent chapters covering ML workloads, we will be using many of the dataframe tools to build on.

## Deciding to use Dask

As discussed earlier, Dask excels in data-parallel tasks. A particularly good fit is a dataset that may already be available in columnar format, like Parquet. We also assess where the data lives, like S3 or other remote storage options. Many data scientists and engineers would probably have a dataset that cannot be contained on a single machine, or cannot be stored locally due to compliance constraints. Dask’s design lends itself well to these use cases.

Our NYC taxi data fits all these: They are stored in S3 by nyc.gov as parquet, and easily scalable up and down as they are partitioned by dates. Additionally, we evaluate that data is structured already, so we can use Dask dataframe. Since Dask dataframe and pandas dataframes are close together, we can also use a lot of existing workflows for pandas. We can sample a few of these, do our Exploratory Data Analysis in a smaller dev environment, and then scale it up to the full dataset, all with the same code. Note that for this example, we use row groups to specify chunking behavior.

##### Example 4-15\. Dask DataFrame load multiple parquet files

```
filename = './nyc_taxi/*.parquet'
df_x = dd.read_parquet(
    filename,
    split_row_groups = 2
)
```

## Exploratory Data Analysis with Dask

Exploratory Data Analysis, often abbreviated EDA, is often the first step of data science, understanding the dataset and plotting the shape. Here, we use Dask DataFrames to walk through the process and common troubleshooting issues that arise from nuanced differences between Pandas DataFrame and Dask DataFrame.

## Loading Data

The first time you load the data into your dev environment, you might encounter blocksize issues, or schema issues. While Dask tries to infer both, at times it cannot. For blocksize issues, it will often show up when you call .compute() on a trivial code, and see one worker hitting the memory ceiling. In that case, some manual work would be involved in determining the right chunksize. For schema issues, it would show up as an error or warning as you read the data, or in subtle ways later on, such as mismatching float32 and float64\. If you know the schema already, it’s a good idea to enforce that by specifying dtypes at reading.

As you further explore a dataset, you might encounter data printed by default in a format that you don’t like, for example, scientific notation. The control for that is through pandas, not Dask itself. Dask implicitly calls pandas, so you want to explicitly set your preferred format using pandas.

Summary statistics on the data works just like .describe() from pandas, along with specified percentiles or .quantile(). Remember to chain multiple computes together if you are running several of these, which will save compute time back and forth.

##### Example 4-16\. Dask DataFrame describe percentiles with pretty formatting

```
#remember dask ddf is just pandas df
import pandas as pd
pd.set_option('display.float_format', lambda x: '%.5f' % x)
df.describe(percentiles = [.25, .5, .75]).compute()
```

## Plotting data

Plotting data is often an important step in getting to know your dataset. Plotting big data is a tricky subject. We as data engineers often get around that issue by first working with a smaller sampled data. For that, Dask would work alongside a python plotting library like matplotlib and seaborn, just like Pandas. The advantage of Dask dataframe is that we are now able to plot the entire dataset, if desired. We can use plotting frameworks along with Dask to plot the entire dataset. Here, Dask does the filter, aggregation on the distributed workers, and only collect and give to a client with libraries like matplotlib to render.

###### Tip

Note that if you’re used to the Numpy logic, you will have to think of the Dask dataframe layer when plotting. E.g. Numpy users would be familiar with df[col].values syntax for defining plotting variables. The .values mean a different action in Dask; what we pass is df[col] instead.

##### Example 4-17\. Dask DataFrame plotting trip distance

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

## Inspecting data

Pandas DataFrame users would be familiar with .loc() and .iloc() for inspecting data at a particular row or column. This logic translates to Dask DataFrame, with important difference in .iloc() behaviors.

Since Dask Dataframe spans potentially multiple Pandas DataFrame, .iloc(), which is a way to access the positions by its index, doesn’t work exactly the same for Dask, since each smaller DataFrame would have its own iloc() value, and Dask does not track the size of each smaller DataFrames. Meaning, a global index value is hard for Dask to figure out, since Dask will have to iteratively count through each DataFrame to get to an index. Users should sanity check out .iloc() on their DataFrame, and ensure that indices return the right values desired.

###### Tip

Be aware that calling methods like .reset_index() can reset indices in each of the smaller DataFrames, potentially returning multiple values when users call .iloc().

# Conclusion

In this chapter, you’ve learned how to understand what kinds of operations are slower than you might expect with Dask. You’ve also gained a number of techniques to deal with the performance differences between pandas DataFrames and Dask DataFrames. By understanding the situations where Dask DataFrames performance may not meet your needs, you’ve also gained an understanding of what problems are not well suited to Dask. So that you can put this all together, you’ve also learned about Dask DataFrame IO options. From here you will go on to learn more about Dask’s other collections and then how to move beyond collections.

In this chapter you have learned what may cause your Dask DataFrames behave differently or slower than you might expect. This same understanding of how Dask DataFrames are implemented can help you decide if distributed DataFrames are well suited to your problem. You’ve also seen how to get datasets larger than a single machine can handle into and out of Dask’s DataFrames.

^([1](#ch04.xhtml_idm45301850103072-marker)) See [“Partitioning / Chunking Collections”](#ch03.xhtml_basic_partitioning) for a review of partitioning.

^([2](#ch04.xhtml_idm45301849979840-marker)) The current sampling code does not strictly respect the number of bytes requested.

^([3](#ch04.xhtml_idm45301849971120-marker)) You can also use a metastore, we’ll discuss later.

^([4](#ch04.xhtml_idm45301849959968-marker)) from the intake project

^([5](#ch04.xhtml_idm45301849883808-marker)) [FSSPEC documentation](https://filesystem-spec.readthedocs.io/en/latest/api.xhtml#built-in-implementations) includes the specifics for configuring each of the backends.

^([6](#ch04.xhtml_idm45301849386576-marker)) Alternate algorithms for exact quantiles depend on more shuffles to reduce the space overhead.

^([7](#ch04.xhtml_idm45301849323168-marker)) Key-skew can make this impossible for a known partitioner.

^([8](#ch04.xhtml_idm45301849249072-marker)) Strictly increasing with no repeated values (e.g. 1,4,7 is monotonically increasing but 1,4,4,7 is not).

^([9](#ch04.xhtml_idm45301849222480-marker)) Embarrassingly parallel problems are ones where the overhead of distributed computing and communication is low. See [*https://en.wikipedia.org/wiki/Embarrassingly_parallel*](https://en.wikipedia.org/wiki/Embarrassingly_parallel)

^([10](#ch04.xhtml_idm45301849122784-marker)) similar to a SQL UNION

^([11](#ch04.xhtml_idm45301849119776-marker)) Dask assumes the indices are aligned when there are no indices present.

# Chapter 5\. Dask’s Collections

So far you’ve seen the basics of how Dask is built as well as how Dask uses these building blocks to support data science with DataFrames. Often overlooked, relative to DataFrames, this chapter explores where Dask’s bag and array interfaces are more appropriate. As mentioned in the [Link to Come] section, Dask bags implement common functional APIs and Dask Arrays implement a subset of numpy arrays.

###### Tip

It’s important to understand partitioning to understand collections. If you skipped [“Partitioning / Chunking Collections”](#ch03.xhtml_basic_partitioning), now is a good time to head back and take a look.

# Dask Arrays

Dask Arrays implement a subset of the numpy ndarray interface, making them ideal for porting code that uses numpy to run on Dask. Much of your understanding from the previous chapter with DataFrames carries over to Dask Arrays, as well as much of your understanding of ndarrays.

## Common Use Cases

Some common use cases for Dask arrays include:

*   Large-scale imaging & astronomy data

*   Weather data

*   Multi-dimensional data

Similar to Dask DataFrames and pandas, if you wouldn’t use an nparray for the problem at a smaller scale, a Dask Array may not be the right solution.

## Times to not use Dask Arrays

If your data fits in memory on a single computer, using Dask array’s are *unlikely* to give you many benefits over nparrays, especially compared to local accelerators like Numba. Numba is well suited to vectorizing and parallelizing local tasks with and without GPUs. You can use Numba with and without Dask, and we’ll look at how to further speed up Dask Arrays using Numba with Dask in the Dask GPU chapter.

Dask Arrays, like their local counterpart, require that data is all of the same type. This means that they can not be used for semi-structured or mixed type (think strings and ints) data.

## Loading / Saving

As with Dask DataFrames, loading and writing functions start with `to_` or `read_` as the prefixes. Each format has its own configuration, but in general, the first positional argument is the location of the data to be read. The location can be a wildcard path of files (e.g., “s3://test-bucket/magic/*”), a list of files, or a regular file location.

Dask arrays support reading the following formats:

*   zarr

*   npy stacks (only local disk)

And reading from and writing to:

*   hdf5

*   zarr

*   tiledb

*   npy stacks (local disk only)

In addition, to file formats, you can convert Dask Arrays to/from Dask bags and DataFrames (provided the types are compatible). As you may have noted, Dask does not support reading arrays from as many formats as you might, which can be an excellent use of bags (covered in the next section).

## What’s Missing

While Dask Arrays implement a large amount of the ndarray APIs this is not a complete set. Like with Dask DataFrames, some of this is intentional (e.g. sort much of linalg, etc.) which would be slow, and other parts are just missing because no one has had the time to implement them yet.

## Special Dask Functions

Since, as with distributed DataFrames, the partitioned nature of Dask Arrays make performance a bit different there are some unique Dask array functions not found in `numpy.linalg`:

*   map_overlap: You can use this for any windowed view of the data, as with map_overlap on Dask DataFrames

*   map_blocks: This is similar to Dask’s DataFrames `map_partitions` and you can use it for implementing embarrassingly parallel operations that Dask has not yet, including new element-wise functions in numpy.

*   topk: returns the topk elements of the array in place of fully sorting it (which is expensive). [topk can be evaluated much less expensively](https://docs.dask.org/en/stable/generated/dask.array.topk.xhtml)^([1](#ch05.xhtml_idm45301848749088)).

*   compute_chunk_sizes: Dask needs to know the chunk sizes to support indexing, and if an array has unknown chunk sizes you can call this function.

# Dask Bags

To continue to draw parallels to Python’s internal data structures you can think of bags as slightly-different lists or sets. You can think of bags like lists except without the concept of order (so no indexing operations). Alternatively, if you think of bags like sets, the difference is that bags allow duplicates. Dask’s bags have the least number of restrictions on what they contain and similarly have the smallest API. In fact the wordcount example in [Link to Come] covered most of the core of the APIs in bag.

###### Tip

For users coming from Apache Spark, Dask bags are most closely related to Spark’s RDDs.

## Common Use Cases

Bags are an excellent choice when the structure of the data is unknown or otherwise not consistent. Some of the common use cases are as follows:

*   Grouping together a bunch of dask.delayed calls, for example for loading “messy” or unstructured (or unsupported) data

*   “Cleaning” (or adding structure) to unstructured data (like JSON)

*   Parallelizing a group of tasks over a fixed range: e.g. you want to call an API 100 times but you are not picky about the details.

*   Catch-all: if it doesn’t fit in any other collection type, bag’s your friend

We believe that the most common use case for Dask bags you will find is loading “messy” data or data which Dask does not have built-in support for.

## Loading and Saving Dask Bags

Dask Bags has built-in readers for text files, with `read_text`, and avro files, with `read_avro`. Similarly you can write Dask bags to text files and avro files, although the results must be serializable. Bags are commonly used when Dask’s built-in tools for reading data are not enough, so the next section will dive into how to go beyond these two built-in formats.

## Loading Messy Data With a Dask Bag

Normally the goal with loading messy data is to get it into a structured format for further processing, or at least extract the components that you are interested in. While your data formats will likely be a bit different, this section will look at loading some “messy” JSON and then extracting some relevant fields. Don’t worry, we call out places where different formats or sources may require different techniques.

For messy textual data, which is a common occurrence with JSON, you can save yourself some time by loading the data using bag’s `read_text` function. The `read_text` function defaults to splitting up the records by line; however, many formats can not be processed by line. To get the whole file at a time you can set the `linedelimiter` parameter to one not found. Often REST APIs will return the results as a sub-component, so in [Example 5-1](#ch05.xhtml_preprocess_json), we load the [Food and Drug Administration (FDA) recall dataset](https://datadashboard.fda.gov/ora/cd/recalls.htm) and strip it down to the part we care about. The FDA recall dataset is a wonderful “real-world” example of nested datasets often found in JSON data, which can be hard to process directly in DataFrames.

##### Example 5-1\. Pre-process JSON

```
def make_url(idx):
    page_size = 100
    start = idx * page_size
    return f"https://api.fda.gov/food/enforcement.json?limit={page_size}&skip={start}"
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

If you need to load data from a non-supported source (like a custom storage system) or a binary format, like protocol buffers or Flexible Image Transport System, you’ll need to use lower-level APIs. For binary files that are still stored in a fsspec supported file system like S3, you can try the pattern in [Example 5-2](#ch05.xhtml_custom_load).

##### Example 5-2\. Load PDFS from an fsspec supported filesystem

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
    contents = bag_filenames.map(lambda f:load_file(fs, f))
    return contents
```

If you are not using a fsspec supported filesystem, you can still load the data as illustrated in [Example 5-3](#ch05.xhtml_custom_load_nonfs).

##### Example 5-3\. Load data using a purely custom function

```
def special_load_function(x):
    ## Do your special loading logic in this function, like reading a database
    return ["Timbit", "Is", "Awesome"][0: x % 4]

partitions = bag.from_sequence(range(20), npartitions=5)
raw_data = partitions.map(special_load_function).flatten()
```

###### Note

Loading data in this fashion requires that each file be able to fit inside an worker/executor. If that is not the case, things get much more complicated. Implementing splittable data readers is beyond the scope of this book, but you can take a look at Dask’s internal IO libraries (text is the easiest) to get some inspiration.

Sometimes with nested directory structures, creating the list of files can take a long time. In that case, it’s worthwhile to parallelize the listing of files as well. There are a number of different techniques to parallelize file listing, but for simplicity, we show parallel recursive listing in [Example 5-4](#ch05.xhtml_parallel_list).

##### Example 5-4\. List the files in parallel (recursively)

```
def parallel_recursive_list(path: str, fs = None) -> List[str]:
    print(f"Listing {path}")
    if fs is None:
        (fs, path) = fsspec.core.url_to_fs(path)
    info = []
    infos = fs.ls(path, detail=True)
    # Above could throw PermissionError, but if we can't list the dir it's probably wrong so let it bubble up
    files = []
    dirs = []
    for i in infos:
        if i["type"] == "directory":
            # You can speed this up by using futures, covered in "Advanced Scheduling"
            dir_list = dask.delayed(parallel_recursive_list)(i["name"], fs=fs)
            dirs += dir_list
        else:
            files.append(i["name"])
    for sub_files in dask.compute(dirs):
        files.extend(sub_files)
    return files
```

###### Tip

You don’t always have to do the directory listing yourself. It can be worthwhile to check and see if there is a metastore, like hive or iceberg, which can give you the list of files without all of these slow API calls.

This approach has some downsides; namely, all the file names come back to a single point, but this is rarely an issue. However, if even the list of your files is too big to fit in memory, you’ll want to try recursive algorithm for directory discovery follow by an iterative algorithm^([2](#ch05.xhtml_idm45301848238464)) for file listing that keeps the names of the files in the bag. The code becomes a bit more complex, as shown in [Example 5-5](#ch05.xhtml_parallel_list_large), so it is rarely used.

##### Example 5-5\. List the files in parallel without collecting to the driver

```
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

A fully iterative algorithm with fsspec would not be any faster than the naive listing since fsspec does not support querying for “just” directories.

## Limitations

Dask bags are not well suited to most reduction or shuffling operations as its core `reduction` function reduces results down to one partition, requiring that all of the data fit on a single machine. You can reasonably use aggregations which are pure constant space, such as mean, min, and max. However, most of the time, you find yourself trying to aggregate your data, you should consider transforming your bag into a DataFrame with `bag.Bag.to_dataframe`.

# Conclusion

While Dask DataFrames get the most use, Dask arrays and bags have their place. You can use Dask arrays to speed up and parallelize large multi-dimensional array processes. Dask bags allow you to work with data that doesn’t fit nicely into a DataFrame, like PDFs or multidimensional nested data. These collections get much less focus and active development than Dask DataFrames, but may still have their place in your workflows. In the next chapter you will see how you can add state to your Dask programs including with operations on Dask’s collections.

^([1](#ch05.xhtml_idm45301848749088-marker)) topk extracts the topk elements of each partition and then only needs to shuffle the k elements out of each partition.

^([2](#ch05.xhtml_idm45301848238464-marker)) Iterative algorithms involve using construct like “while” or “for” instead of recursive calls to the same function.

# Chapter 6\. Advanced Task Scheduling: Futures and Friends

So far in Dask, you have mostly seen lazy operations, where Dask doesn’t do the work until something “forces” the computation. This pattern has a number of benefits, including allowing Dask’s optimizer to combine steps when it makes sense. However, not all tasks are well suited to lazy evaluation. One common pattern not well suited to lazy evaluation is “fire-and-forget”, where we call a function for its side effect^([1](#ch06.xhtml_idm45301847884288)) and necessarily care about the output. Trying to express this with lazy evaluation (e.g. dask.delayed) results in unnecessary blocking to force computation. When lazy evaluation is not what you need, you can explore Dask’s futures. Futures can be used for much more than just “fire-and-forget” and you can return results from them. This chapter will explore a number of common use cases for futures.

###### Note

You may already be familiar with futures from Python. Dask’s futures are an extension of Python’s `concurrent.futures` library allowing you to use them in it’s place. Similar to using Dask DataFrames in place of Pandas DataFrames, the behaviour can be a bit different (although the differences here are smaller).

Dask futures are a part of Dask’s distributed client library, so you will get started by importing it with `from dask.distributed import Client`.

###### Tip

Despite the name, you can use Dask’s distributed client locally.

# Lazy and Eager Evaluation Revisited

Eager evaluation is the most common form of evaluation in programming, including in Python. While most eager evaluation is blocking, that is the program will not move to the next statement until the result is completed, you can still have asynchronous/non-blocking eager evaluation. Futures are one way of representing non-blocking eager computation.

Non-blocking eager evaluation still has some potential downsides compared to lazy evaluation. Some of these challenges include:

*   Inability to combine adjacent stages (sometimes known as pipelining)

*   Unnecessary computation

    *   Repeated sub-graphs can not be detected by Dask’s optimizer

    *   Even if nothing depends on the result of the future, it may be computed^([2](#ch06.xhtml_idm45301847747840))

*   Potential excessive blocking when futures launch and block on other futures

*   More careful memory management required

Not all other Python code is eagerly evaluated. In Python 3 some built-in functions use lazy evaluation, with operators like `map` returning iterators and only evaluating elements on request.

# Use cases for futures

Many common use cases can be made faster with careful application of futures:

*   Integrate with other async servers (like Tornado) – although we generally believe that most of the time, Dask is not the right solution for the “hot path”, there are exceptions like dynamically computed analytic dashboards.

*   Request/Response pattern: make a call to a remote service and (later) block on its result. This can include querying services like databases, remote procedure calls, or even websites.

*   IO: Input/output can often be slow but you know you want them to start happening as soon as possible.

*   Timeouts: Sometimes you only care about a result if you can get it within a certain period of time. For example, think of a boosted ML model where you need to make a decision within a certain timeframe, collecting all scores from available models quickly and then skipping any that take too long.

*   Fire and forget: Sometimes you might not care about the result of a function call, but you do want to ensure it is called. Futures allow you to ensure a computation occurs without having to block on the result.

*   Actors: We’ll covered these in the previous chapter, and the results from calling actors are futures.

# Launching Futures

The syntax for launching dask futures is a little different than that for dask delayed. Dask futures are launched from the Dask distributed client with either `submit` for single futures or `map` for multiple futures.

##### Example 6-1\. Launching futures

```
from dask.distributed import Client
client = Client()

def slow(x):
    time.sleep(3*x)
    return 3*x

slow_future = client.submit(slow, 1)
slow_futures = client.map(slow, range(1, 5))
```

Unlike with Dask delayed, as soon as the future is launched Dask begins to compute the value.

###### Note

While this `map` is somewhat similar to the `map` on Dask bags, each item results in a separate task, whereas bags are able to group together tasks into partitions to reduce the overhead (although they are lazily evaluated).

# Future Lifecycle

Futures have a different lifecycle from `dask.delayed` beyond eager computation. With `dask.delayed` intermediate computations are automatically cleaned up, however Dask futures results are stored until the future is either explicitly canceled or the reference to it is garbage collected in Python. If you no longer need the value of a future, you can cancel it and free any storage space or cores used by calling `.cancel`. The future lifecycle is illustrated below:

##### Example 6-2\. Future Lifecycle

```
myfuture = client.submit(slow, 5) # Starts running
myfuture = None # future may be GCd and then stop since there are no other references

myfuture = client.submit(slow, 5) # Starts running
del myfuture # future may be GCd and then stop since there are no other references

myfuture = client.submit(slow, 5) # Starts running
myfuture.cancel() # Future stops running, any other references point to cancelled future
```

Canceling a future behaves differently than deleting or depending on garbage collection. If there is another reference to the future then deleting or setting the individual reference to None will not cancel the future. This means the result will remain stored in Dask. On the other hand, canceling futures has the downside that if you are incorrect and the futures value is needed this will cause an error.

###### Warning

When using Dask in a Jupyter notebook the notebook may “hold on to” the result of any previous cell, so even if the future is un-named it will remain present in Dask, [there is a discussion here with more context for those interested.](https://dask.discourse.group/t/why-is-distributed-leaking-memory-from-unused-futures/959?u=mvashishtha)

# Fire and Forget

Sometimes you no longer need a future, but you also don’t want it to be canceled. This pattern is called “fire and forget.” This is most useful for things like writing data out, updating a database, or other “side effect.” If all reference to a future is lost, garbage collection can result in it being canceled. To work around this Dask has the aptly named `fire_and_forget` method, which allows you to take advantage of this pattern, as shown below, without needing to keep references around.

##### Example 6-3\. Fire and Forget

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

# Retrieving Results

More commonly, eventually, you’ll want to know what the future has computed (or even just if it encountered an error). For futures that are not just side effects, you’ll eventually want to get the return value (or error) from the futures. Futures have the blocking method, `result` which gives you back the value computed in the future or raises the exception from the future.

##### Example 6-4\. Get Result

```
future = client.submit(do_some_io, {"timbit": "awesome"})
future.result()
```

You can extend this to multiple futures, as below, but there are ways to do it faster.

##### Example 6-5\. Get A List of Results

```
for f in futures:
    time.sleep(2) # Business numbers logic
    print(f.result())
```

If you’ve got multiple futures together, say you created them with `map`, you can get the results back as they become available. If you can process the results out of order, this can greatly improve your processing time.

##### Example 6-6\. Get A List of Results As They Become Available

```
from dask.distributed import as_completed

for f in as_completed(futures):
    time.sleep(2) # Business numbers logic
    print(f.result())
```

In this example, by processing futures as they complete you can have the main thread do its “business logic” (similar to combine step for an aggregate) for each element as it becomes available. If the futures finish at different times this can be a large speed up.

If you have a deadline, like say scoring a model for ad serving^([3](#ch06.xhtml_idm45301847358032)) or doing something funky with the stock market, you might not want to wait for all of your futures. Instead, the `wait` function allows you to fetch results with a timeout, as shown below:

##### Example 6-7\. Get the first future (within a time limit)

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

This time limit can either apply to the entire set or one at a time. If you want all features finished by a given time then you need a bit more work, as shown below:

##### Example 6-8\. Get any futures that finish within a time limit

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

Now that you can get the results from futures, you can compare the execution time of Dask delayed v.s. Dask futures.

##### Example 6-9\. A quick example of how futures can be faster

```
slow_future = client.submit(slow, 1)
slow_delayed = dask.delayed(slow)(1)
# Pretend we do some other work here
time.sleep(1)
future_time = timeit.timeit(lambda: slow_future.result(), number=1)
delayed_time = timeit.timeit(lambda: dask.compute(slow_delayed), number=1)
print(f"So as you can see by the future time {future_time} v.s. {delayed_time} the future starts running right away.")
```

In this, albeit contrived, example you can see how by starting the work as soon as possible the future is completed by the time you get the result, whereas the `dask.delayed` only starts when you get there.

# Nested Futures

As with `dask.delayed`, you can also launch futures from inside futures. The syntax is a bit different as you need to get an instance of the `client` object, which is not serializable, so `dask.distributed` has the special function `get_client` to get the client inside of a distributed function. Once you have the client, you can then launch the future like normal as shown in [Link to Come].

##### Example 6-10\. Launchinged a nested future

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

Note though since Dask uses a centralized scheduler, the client is communicating with that centralized scheduler to determine where to place the future.

# Distributed Data Structures for Scheduling

Dask also has a collection of data structures to simplify task coordination. These data structures include queues, locks/semaphores, events, and publish / subscriber topics. These distributed data structures aim to behave similarly to their local counterparts, but it’s important to remember that the distributed nature of Dask adds overhead for coordination and remote procedure calls.

For example, Dask’s distributed variable is called `Variable` which implements `get`, `set`, and `delete`. The `get` function takes a `timeout`, which should remind you that these operations are distributed in nature and therefore slower than updating a local variable. As with multi-threaded global variables, race conditions can occur when different workers update the same local variable.

###### Tip

You can name Dask’s distributed data structures when constructing them, and two resources with the same name will be resolved to the same object even if they are constructed separately.

# Conclusion

While Dask’s primary building block is `dask.delayed`, it’s not the only option. You can control more of your execution flow by using Dask’s futures. Futures are ideal for I/O, model inference, and deadline-sensitive applications. In exchange for this additional control, you are responsible for managing the lifecycle of your futures and the data they produce in a way that you are not with `dask.delayed`. Dask also has a number of distributed data structures including queues, variables, and locks. While these distributed data structures are more expensive than their local counterparts, they also give you another layer of flexibility around controlling your task scheduling.

^([1](#ch06.xhtml_idm45301847884288-marker)) Like writing a file to disk or updating a database record

^([2](#ch06.xhtml_idm45301847747840-marker)) Although if the only reference to it gets garbage collected it may not.

^([3](#ch06.xhtml_idm45301847358032-marker)) We believe that this is one of the areas where Dask has more room for growth, and if you do want to implement a microservice for deadline critical events you may want to explore using Dask in conjunction with other systems like Ray.

# Chapter 7\. Adding Changeable/Mutable State with Dask Actors

Dask is focused on scaling analytic use cases, but you can use it to scale many other types of problems. So far most of the tools you have used in Dask are functional. Functional programming means that previous calls do not impact future calls. Stateless functions are common in distributed systems like Dask as they can safely be re-executed multiple times on failure. Updating the weights of a model during training is an example of state common in data science. One of the most common ways of handling state in a distributed system is with the actor model. This chapter will introduce both the general actor model, and Dask’s specific implementation.

Dask Futures offer a non-mutable distributed state, where values are stored on the workers. However, this doesn’t work well for situations where you want to update the state, like changing the value in a bank account balance (as in the example below), or updating machine learning model weights during training.

###### Tip

Dask Actors have a number of limitations and we believe that in many cases the right answer is to keep mutable state *outside* of Dask (like in a database).

Of course, you don’t have to use distributed mutable state. In some cases, you may choose to not use distributed state and instead put it all in your “main” program. This can quickly lead to bottlenecks on the node responsible for your “main” program. Other options include storing your state outside of Dask, like in a database, which has its own trade-offs. While this chapter focuses on how to use the actor model, we conclude with when to not use Dask actors and alternatives for handling state which is of equal importance.

###### Tip

Dask also has distributed mutable objects, covered in [“Distributed Data Structures for Scheduling”](#ch06.xhtml_dds_scheduling).

# What is the Actor Model?

In the actor model, actors do the following:

*   Store data

*   Receive and respond to messages, including from other actors and external

*   Pass messages

*   Create new actors

The actor model is a technique of dealing with state in parallel and distributed systems that avoid locks. While proper locking ensures that only one piece of code modifies a given value, it can be very expensive and difficult to get right. A common problem with locking is known as deadlocking—this is where resources are acquired/released in an incorrect order that the program can block forever. Locks slowness and difficulty only increase in distributed systems^([1](#ch07.xhtml_idm45301846880192)). The actor model was introduced in 1973^([2](#ch07.xhtml_idm45301846878752)) and has since been implemented in most programming languages, with some popular modern implementations including Akka in Scala and the .NET languages.

Conceptually it can be helpful to think of actors as storing state inside each actor and that each actor is then the only thing allowed to read or update the state. Whenever another part of the code wants to access or modify the state it must ask the actor to do this.

Conceptually, this is very similar to classes in object-oriented programming. However, unlike with generic classes, actors process one request at a time to ensure an actor’s state consistency. To improve the throughput, people often create a pool of actors (assuming they can shard or replicate the actor’s state). We’ll cover an example in the next section.

The actor model is a good fit for many distributed systems scenarios. Here are some typical use cases where the Actor model can be advantageous:

*   You need to deal with a large distributed state that is hard to synchronize between invocations.

    *   ML Model weights

    *   Counters

    *   etc.

*   You want to work with single-threaded objects that do not require significant interaction from external components. This is especially useful for not fully understood legacy code^([3](#ch07.xhtml_idm45301846872000)).

Now that you have an understanding of the actor model in general, it’s time for you to learn about how Dask implements it, and its trade-offs.

# Dask Actors

Dask Actors are one implementation of Actors, and some of the properties differ between Dask and other systems. Unlike the rest of Dask, Dask Actors are not resilient to failures. If the node, or process, running the actor fails, the data inside the actor is lost and Dask is not able to recover from it.

## Your First Actor (it’s a bank account)

Creating an actor in Dask is relatively simple. To start with, you make a normal Python class with functions that you will call. These functions are responsible for receiving and responding to “messages” in the actor model. Once you have your class, you `submit` it to Dask, along with the flag `actor=True`, and Dask gives you back a future representing a reference to the actor. When you get the `result` of this future, Dask creates and returns to you a “proxy” object which passes any function calls as messages to the actor.

###### Note

Note this is effectively an object-oriented bank account implementation, except we don’t have any locks since we only ever have a single thread changing the values.

Let’s take a look at how you can implement a common example actor for a bank account. Here we define three methods: balance, deposit, and withdrawal, which will be how you can interact with the actor. Once the actor is defined, we ask Dask to schedule the actor so that we can call it.

##### Example 7-1\. Making a Bank Account Actor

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

When you call methods on the resulting proxy object, Dask dispatches a remote procedure call and returns a special ActorFuture immediately. This allows you to use actors in a non-blocking fashion. Unlike the generic `@dask.delayed` calls, these are all routed to the same process, namely the one where Dask has scheduled the actor.

##### Example 7-2\. Using the Bank Account Actor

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

The ActorFuture **is not serializable** so if you need to transfer the result of calling an actor, you need to block and get its value as shown below:

##### Example 7-3\. ActorFuture’s are not serializable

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

While having one actor per bank account does a good job of avoiding bottlenecks since each bank account likely won’t have too many transactions queued, it is slightly inefficient as there is a non-zero actor overhead. One solution is to extend our bank account actor to support multiple accounts by using a key and hashmap, but if all accounts are inside one actor this can lead to scaling problems.

## Scaling Dask actors

The actor model described earlier in this chapter typically assumes that actors are lightweight, meaning they contain a single piece of state, and they do not require scaling/parallelization. In Dask and similar systems^([4](#ch07.xhtml_idm45301846600704)), actors are often used for coarser grained^([5](#ch07.xhtml_idm45301846600016)) implementations and can require scaling.

As with dask delayed, you can scale actors both horizontally (across processes/machines) by creating multiple actors or vertically (with more resources). Scaling actors horizontally is not as simple as just adding more machines or workers, Dask can not break up a single actor across multiple processes.

To scale actors horizontally, it is up to you to break up the state in such a way that you can have multiple actors handling it, one technique sometimes used is “Actors Pools” and these pools can either have a static mapping of say, user → actor or in the situation where the actors share a database round-robin or other non-deterministic balancing can be used.

![image7 1](assets/image7-1.png)

We extend the bank account example to a “bank” where an actor may be responsible for multiple accounts (but not all of the accounts in the bank). We can then use an actor pool with hashing to route the requests to the correct “branch” or actor as shown in [Example 7-4](#ch07.xhtml_sketchy_bank_ex).

##### Example 7-4\. Hashing Actor Pool Example For a Bank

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

## Limitations

As previously mentioned, Dask Actors are not resilient to machine or process failure. This is a design decision in Dask and is not true for all actor systems. Many, but not all, actor systems offer different options for the persistence and recovery of actors during failure. For example, Ray has the concept of recoverable actors (managed automatically inside of workflows or manually).

###### Warning

Calls to dask delayed functions may be retried on failure, and if they call functions on actors those function calls will then be duplicated. If you can not have a function replayed then you need to ensure it is only called from inside other actors.

Dask’s Actor model is less full-featured than Ray’s actor model, much like Ray’s data frame is less full-featured than Dask’s. You may wish to consider running Dask on Ray to get the best of both worlds. While Holden is biased, she suggests you check out her other book “Scaling Python with Ray” if you are interested in Ray.

# When to use Dask Actors

A common problem in the industry is not realizing when our cool new tool is not the right tool for the job. As the saying goes “when you have a hammer the whole world looks like a nail.” **You likely do not need actors and should stick with tasks if you are not mutating state.** It is important for you to remember that there are other options for handling state, as shown in the table below:

Table 7-1\. Comparison of Techniques for Managing Mutable State

|  | Local (e.g. driver) state | Dask Actors | External Distributed State (e.g. Zookeeper or Ray, or AKKA) |
| --- | --- | --- | --- |
| **Scaleable** | No, all state must fit on single machine | State within each actor must fit on a machine, but actors are spread out. | Yes^([a](#ch07.xhtml_idm45301846258688)) |
| **Resilient** | semi but no increase in resilience cost (e.g. loss of driver is already catastrophic) | No, loss of any worker with an actor becomes catastrophic. | Yes, loss of entire cluster can be recovered from |
| **Performance Overhead** | RPC to driver | Same as dask.delayed | RPC to external system + external systems overhead |
| **Code complexity** | Low | Medium | High (new library to learn and integrate), extra logic for avoiding duplicate execution |
| **Deployment complexity** | Low | Low | High (new system to maintain) |
| ^([a](#ch07.xhtml_idm45301846258688-marker)) Ray actors still require that the state within an actor must fit on a single machine. Ray has additional tools to “shard” or create “pools” of actors. |

As with most things in life, picking the right technique is a compromise specific to the problem you are trying to solve. We believe that for many situations one of the two local (e.g. driver) state or using Ray Actors in conjunction with Dask for its analytics powers can handle most cases where you need mutable state.

# Conclusion

In this chapter you have learned the basics of how the actor model works as well as how Dask implements it. You’ve also learned some alternatives to dealing with state in a distributed system, and how to choose between them. Dask actors are a relatively new part of Dask, and do not have the same resilience properties as delayed functions. Failure of a worker containing an actor can not be recovered from. Many other actor systems offer some ability to recover from failures, and if you find yourself depending heavily on actors you may wish to explore alternatives.

^([1](#ch07.xhtml_idm45301846880192-marker)) See [https://zookeeper.apache.org/doc/r3.7.0/zookeeperOver.xhtml#zkPerfRW](https://zookeeper.apache.org/doc/r3.7.0/zookeeperOver.xhtml#zkPerfRW) for an understanding of Zookeepers distributed performance

^([2](#ch07.xhtml_idm45301846878752-marker)) The actor model was extended in 1985 for concurrent computation – see ACTORS: A Model of Concurrent Computation in Distributed Systems by Agha, Gul Abdulnabi

^([3](#ch07.xhtml_idm45301846872000-marker)) Think COBOL where the author left and the documentation was lost but when you tried to turn it off accounting came running, literally.

^([4](#ch07.xhtml_idm45301846600704-marker)) Including Akka

^([5](#ch07.xhtml_idm45301846600016-marker)) A coarse grained actor means a single actor may contain multiple pieces of state rather than fine-grained where each piece of state would be represented as a separate actor. This is similar to the concept of [coarse-grained locking](https://www.martinfowler.com/eaaCatalog/coarseGrainedLock.xhtml).

# Chapter 8\. How to evaluate Dask’s components and libraries

It’s hard, although possible, to build reliable systems out of unreliable components^([1](#ch08.xhtml_idm45301846134768)). Dask is a largely community-driven open-source project, and its components evolve at different rates. Not all parts of Dask are equally mature; even the components we cover in this book have different levels of support and development. While Dask’s core parts are well-maintained and tested, some parts lack the same level of maintenance.

It’s essential to understand the state of the components that you are considering using. If you need to use a less maintained or developed part of Dask, [defensive programming](https://en.wikipedia.org/wiki/Defensive_programming#:~:text=Defensive%20programming%20is%20a%20form,of%20software%20under%20unforeseen%20circumstances.), including thorough code testing, will become even more critical. Working on less established parts of the Dask ecosystem can also be an exciting opportunity to become more involved and contribute fixes or documentation.

###### Note

This is not to say that closed-source software does not suffer from the same challenges (e.g., untested components), but we are in a better place to evaluate and make informed choices with open-source software.

Of course, not all of our projects need to be maintainable, but as the saying goes, “nothing is more permanent than a temporary fix.” If something is truly a one-time use project, you can likely skip most of the analysis here and try out the libraries to see if they work for you.

Dask is under rapid development, and any static table of which components are production ready would be out of date by the time it was read. So instead of sharing our views on what components of Dask are currently well-developed, this chapter aims to give you the tools to evaluate the libraries you may be considering. In this chapter, we separate metrics that you can measure concretely from the fuzzier qualitative metrics. Perhaps counter-intuitively, we believe that the “fuzzier” qualitative metrics are a better framework for evaluating components and projects.

Along the way, we’ll look at some projects and how they are measured, but please keep in mind these specific observations may be out of date by the time you read it, and you should do your own evaluation with the tools provided here.

###### Tip

While we focus on the Dask ecosystem in this chapter, you can apply most of these techniques throughout software tool selection.

# Qualitative Considerations for Project Evaluation

We start by focusing on qualitative tools since we believe these tools are the best for determining the suitability of a project for your project.

## Project Priorities

Some projects prioritize benchmarks or performance numbers; other projects can prioritize correctness and clarity, while others may prioritize completeness. A project’s README or home page is often a good sign of what it prioritizes. Early in its creation, Apache Spark’s home page focused on performance with bechmarks, whereas now it shows an ecosystem of tools leading more towards completeness. The Dask Kubernetes Github README shows a collection of badges indicating the state of the code and not much else, showing a strong developer focus.

While there are many arguments for and against focusing on benchmarks, correctness^([2](#ch08.xhtml_idm45301846125616)) should almost never be sacrificed. This does not mean that libraries will never have bugs; rather, projects should take reports of correctness issues seriously and treat them with higher priority than others. An excellent way to see if a project values correctness is to look for issue reports of correctness and observe how the core developers respond.

Many Dask ecosystem projects use GitHubs built-in issue tracker, but if you don’t see any activity, check the README and Developer guides to see if the project uses a different issue tracker. For example, many ASF projects use JIRA. Looking into how folks respond to issues gives you a good idea of what issues they consider important. You don’t need to look at all of them, but a small sample of 10 will often give you a good idea (look at open and not fixed as well as closed and fixed).

## Community (and for better or worse, Companies and Universities)

As one of the unofficial ASF sayings goes “community over code.”^([3](#ch08.xhtml_idm45301846121344)) The ASF way^([4](#ch08.xhtml_idm45301846120496)), [from the community over code page](https://theapacheway.com/community-over-code/), describes this as “the most successful long-lived projects value a broad and collaborative community over the details of the code itself.” This saying matches our experience, where technical improvements are easier to copy from other projects, but the community is much harder to move. Measuring community is challenging, and it can be tempting to look at the number of developers or users, but we think it’s essential to go beyond that.

Finding the community associated with a particular project can be tricky. Take your time to look around at issue trackers, source code, forums (like discourse) and mailing lists. For example, Dask’s [discourse is highly active](https://dask.discourse.group/). Some projects use IRC, Slack, or Discord or their “interactive” communication – and in our opinion, some of the best ones put in the effort to make the conversations from these appear in search indexes. Sometimes parts of the community may exist on external social media sites, and these pose a unique set of challenges to community standards.

There are multiple types of communities for open-source software projects. The user community is the people who are using the software to build things. The developer community is the group working on improving the library. Some projects have large intersections between these communities, but often the user community is much larger than the developer community. We are biased toward evaluating the developer community, but it’s important to ensure both are healthy. Software projects without enough developers will move slowly and projects without users are frequently challenging to use by anyone except the developers.

In many situations, a large community with enough assholes^([5](#ch08.xhtml_idm45301846117152)) can be a much less enjoyable environment than a small community of nice folks. You are less likely to be productive if you are not enjoying your work. Sadly figuring out if someone is an asshole or if a community has assholes in it is a complex problem. If people are generally rude on the mailing list or in the issue tracker, this can be a sign that the community is not as welcoming to new members.^([6](#ch08.xhtml_idm45301846116464))

###### Note

Some projects, including one of Holden’s projects, have attempted to quantify some of these metrics using [sentiment analysis combined with random sampling](https://www.youtube.com/watch?v=TXYXsa7NpG8), but this is a time-consuming process you can probably skip in most cases.

Even with the nicest people, it can matter which institutions the contributors are associated with. If, for example, the top contributors are all grad students in the same research lab or work at the same company, the risk that the software is abandoned increases. This is not to say that single-company or even single-person^([7](#ch08.xhtml_idm45301846112896)) open-source projects are bad, but you should adjust your expectations to match.

###### Note

If you are concerned a project does not meet your current level of maturity and you have a budget, this can be an excellent opportunity to support critical open-source projects. Reach out to maintainers and see what they need, sometimes, it’s as simple as a check for new hardware or hiring them to provide training for your company.

Beyond if people are nice in a community, if folks are using the project similarly to how you are considering using it, that can be a positive sign. If, for example, you are the first person to apply Dask DataFrames to a new domain, while Dask DataFrame’s themselves are very mature, you are more likely to find missing components than if other folks in the same area of application are already using Dask.

## Dask-Specific Best Practices

When it comes to Dask libraries, there are a number of Dask-specific best practices to look for. In general, libraries should not have too much work on the client node, and as much work as possible should be delegated to the workers. Sometimes the documentation will gloss over which parts happen where, and the fastest way to tell in our experience is to simply run the example code and look to see what tasks are getting scheduled on the workers. Relatedly, libraries should bring back only the smallest bits of data when possible. These best practices are slightly different than that of when you are writing your own Dask code since you can know what your data size is beforehand and determine when local compute is the best path forward.

## Up-to-Date Dependencies

If a project pins a dependency at a specific version, it is important that the version pinned does not have conflicts with the other packages you want to use, and, even more importantly, does not have pinned insecure dependencies. What constitutes “up to date” is a matter of opinion, if you are the kind of developer who likes using the latest version of everything, you’ll probably be happiest with libraries that (mostly) provide minimum but not maximum versions. However, this can be misleading as, especially in the Python ecosystem, many libraries do not use [semantic versioning](https://semver.org/) (including [Dask, which uses CalVer](https://docs.dask.org/en/stable/changelog.xhtml)), and just because a project does not exclude a new version does not mean will actually work with it.

###### Note

Some folks would call this quantitative, but in a CalVer-focused ecosystem, we believe this is more qualitative.

A good check, when considering adding a new library to an existing environment, is to try and run the new libraries test suite in the same virtual environment (or equivalent configured one) as you plan to use it in.

## Documentation

While not every tool needs a book, although we do hope you find books useful, very few libraries are truly “self-explanatory.” On the low end, for simple libraries, a few examples or well-written tests can serve as a stand-in for proper documentation. Complete documentation is a good sign of overall project maturity. Not all documentation is created equally, and as the saying goes, documentation is normally out of date as soon as finished (if not before). A good exercise to do, before you dive all the way into a new library, is to open up the documentation and try and run the examples. If the getting-started examples don’t work (and you can’t figure out how to fix them), you will likely be in for a rough ride.

## Open to contributions (code and otherwise)

If you find the library is promising, but not all the way there, it’s important to be able to contribute your improvements back to the library. This is good for the community, and selfishly if you can’t “upstream” your improvements, upgrading to new versions will be more challenging.^([8](#ch08.xhtml_idm45301846100768)) Many projects now days have “Contribution Guides” which can give you an idea of how they like to work, but nothing beats a real test contribution. A great place to start with a project is fixing its documentation with the eyes of a newcomer, especially those getting started examples from the previous section. Documentation often becomes out of sync in fast-moving projects, and if you find it difficult to get your documentation changes accepted, that is a strong indicator of how challenging it will be to contribute more complicated improvements later.

Something to pay attention to is what the issue-reporting experience is like. Since almost no software is completely free of bugs, you may encounter an issue. Whether you have the energy or skills to fix the bug, sharing your experience is vital so it can be fixed. Sharing the bug can help the next person encountering the same challenge feel not alone, even if the issue is unresolved.

###### Note

Pay attention to your experience trying to report an issue. Most large projects with active communities will have some guidance to help you submit your issue and ensure it’s not duplicating a previous issue. If that’s lacking, this could be more challenging (or a smaller community)

If you don’t have time to make your own test contribution, you can always take a look at a project’s pull requests (or equivalent) and see if the responses seem positive or antagonistic.

## Extendable

Not all changes to libraries necessarily need to be able to go upstream. If a library is appropriately structured, you can add additional functionality without changing the underlying code. For example, part of what makes Dask so powerful is its extensibility. For example, adding user-defined functions and aggregations allows Dask to be useable by many.

# Quantitative Metrics for Open Source Project Evaluation

As software developers and data scientists, we often try to use quantitative metrics to make our decisions. Quantitative metrics for software, both in open source and closed source, is an area of active research, so we won’t be able to cover all of the quantitative metrics. A large challenge with all of the quantitative metrics for open-source projects is that, especially once money gets involved, the metrics can be influenced. We instead recommend focusing on qualitative factors which, while more difficult to measure, are also more difficult to game.

Here we cover a few common metrics that folks commonly attempt to use, and there are many other frameworks for evaluating open-source projects for use, including [the OSSM](https://www.timreview.ca/article/145), [OpenSSF Security metrics](https://metrics.openssf.org/), [and many more](https://scholar.google.com/scholar?hl=en&as_sdt=0%2C23&q=evaluating+open+source&btnG=). Some of these frameworks ostensibly produce automated scores (like the OpenSSF), but in our experience, not only are the metrics collected gameable they are often collected incorrectly^([9](#ch08.xhtml_idm45301846092432)).

## Release History

Frequent releases can be a good sign of a healthy library. If a project has not been released for a long time you are more likely to run into conflicts with other libraries. For libraries built on top of tools like Dask, one way to look is how many months (or days) it takes to release a new version of their library on top of the latest version of Dask. Some libraries do not do traditional releases but rather suggest installing directly from the source repo. This is often a sign of a project earlier in the development phase and can be more challenging to take on as a dependency.^([10](#ch08.xhtml_idm45301846090288))

Release history is one of the easiest metrics to game, as all it requires is the developers making a release. Some development styles will automatically create releases after every successful checkin, which (in our opinion) is an anti-pattern^([11](#ch08.xhtml_idm45301846089120)) as you often want some additional level of human testing or checking before a full release.

## Commit Frequency (and volume)

Another popular metric people consider is commit frequency or volume. This metric is ill-suited as the frequency and volume can vary widely depending on coding styles which lack correlation with software quality. For example, developers who tend to squash commits can have lower commit volume, whereas developers who use rebases primarily will have a higher volume of commits.

On the flip side, the complete lack of recent commits can be a sign that a project has become “abandoned” and if you decide to use it you will end up having to maintain a fork.

## Library Usage

One of the simplest metrics to check is if people are using a package by looking at the installs. You can check PyPi package installs stats are available from [pypistats](https://pypistats.org/) or on [Google’s BigQuery](https://cloud.google.com/blog/topics/developers-practitioners/analyzing-python-package-downloads-bigquery), and conda installs using the [condastats library](https://www.anaconda.com/blog/get-python-package-download-statistics-with-condastats).

![spwd0801](assets/spwd0801.png)

###### Figure 8-1\. Dask Kubernetes Install Stats from PyPi Stats

Unfortunately, installation counts are a noisy metric, as PyPi downloads can come from CI pipelines to even someone spinning up a new cluster with the library installed but never used. Not only is this metric un-intentionally noisy, but the same techniques can also be used to increase the numbers artificially.

Instead of depending heavily on the number of package installs, we like to look and see if we can find examples of people using the libraries (e.g. search for imports on github or [sourcegraph](https://sourcegraph.com/search?_ga=2.173011680.253080747.1666049881-235947563.1666049881)). For example, we can try and get an approximate number of people using streamz or cuDF with Dask by searching [`(file:requirements.txt OR file:setup.py) cudf AND dask`](https://oreil.ly/gQWZY) and [`(file:requirements.txt OR file:setup.py) streamz AND dask`](https://oreil.ly/tYIJu) with SourceGraph, which yields 72 and 33 respectively. This only captures a few, but when we compare this to the same query for dask (which yields 500+) it suggests that streamz has lower usage than cudf in the dask ecosystem.

Looking for examples of people using a library has its limitations, especially with data processing. Since data and machine learning pipelines are not as frequently open-sourced, finding examples can be harder for libraries used for those purposes.

Another proxy for usage you can look at is the frequency of issues or mailing list posts. If a project is hosted on something like GitHub, stars can also be an interesting way of measuring usage – but as people can now buy GitHub stars just like Instagram likes (as shown in [Figure 8-2](#ch08.xhtml_fig_ghstarsforsale)) – don’t weigh this metric too heavily^([12](#ch08.xhtml_idm45301846074016)).

![spwd0802](assets/spwd0802.png)

###### Figure 8-2\. Sample of someone selling Github stars

Even setting aside people purchasing stars, what constitutes a project worth “starring” varies from person to person. Some projects will, while not purchasing stars, ask individuals to “star” their projects in talks which can quickly inflate this metric.^([13](#ch08.xhtml_idm45301846070160))

## Code and Best Practices

Software testing is second nature to many software engineers, but sometimes projects are created hastily without tests. If a project does not have tests, and tests that are mostly passing, then it’s much harder to have confidence in how the project will behave. Even in the most professional of projects, corners sometimes get cut when it comes to testing, and adding more tests to a project can be a great way to ensure that it continues to function in the ways you need it to. A good question is if the tests cover the parts that are important to you. If a project does have relevant tests, the next natural question is if they are being used. If it’s too difficult to run tests, human nature often takes over, and the tests may not be run. So a good step is to see if you can run the tests in the project.

###### Note

Test coverage numbers can be especially informative, but unfortunately, for projects built on top of systems like Dask^([14](#ch08.xhtml_idm45301846065696)), getting accurate test coverage information is a challenge. Instead, a more qualitative approach is often needed here. In non-distributed systems, test coverage can be an excellent automatically computed quantitative metric.

We believe that most good libraries will have some form of continuous integration (CI) or automated testing, including proposed changes (or when a pull request is created). You can check if a GitHub project has continuous integration by looking at the pull-requests tab CI can be very helpful for reducing bugs overall, especially regressions^([15](#ch08.xhtml_idm45301846064496)). Historically, use of CI was somewhat a matter of project preference, but with the creation of free tools, including GitHub actions, many multi-person software projects now have some form of CI. This is a common software engineering practice, and we consider it essential for libraries that we depend on.

Static typing is frequently considered a programming best practice, with some detractors. While the arguments for and against static types inside data pipelines are complex, we believe *some* typing at the library level is something one should expect.

# Conclusion

When building data (or other) applications on Dask, you will likely need many different tools from the ecosystem. The ecosystem evolves at different rates, with some parts requiring more investment by you to effectively use. Choosing the right tools, and transitively the right people, are key to having your project succeed, and in our experience, how enjoyable your work will be. It’s important to remember that these decisions are not set-in-stone, but changing a library tends to get harder the longer you’ve been using it in your project. In this chapter, you’ve learned how to evaluate the different components of the ecosystem for project maturity. You can use this to decide when to use a library v.s. writing the functionality, you need yourself.

^([1](#ch08.xhtml_idm45301846134768-marker)) Although in many ways that is what distributed systems are all about, from Hadoop Map/Reduce to Dask, fault tolerance because computers are unreliable are a big part of what we do.

^([2](#ch08.xhtml_idm45301846125616-marker)) Sacrificing correctness means producing incorrect results. An example “correctness” issue is `set_index` in Dask-On-Ray causing rows to disappear, which took about a month to fix [(which in our opinion is quite reasonable given the challenges reproducing it).](https://github.com/ray-project/ray/issues/20108) Sometimes correctness fixes, like security fixes, can result in slower processing, for example MongoDB’s defaults are very fast but can lose data.

^([3](#ch08.xhtml_idm45301846121344-marker)) We are uncertain of who exactly this quote originates from, it’s on Shane’s director position statement as well as in the ASF way documentation.

^([4](#ch08.xhtml_idm45301846120496-marker)) Of course for anything called “the X way”, different folks have different interpretations of what the ASF way “really” is.

^([5](#ch08.xhtml_idm45301846117152-marker)) Or a lead asshole

^([6](#ch08.xhtml_idm45301846116464-marker)) The Linux Kernel is one of the classic examples of a somewhat [more challenging community.](https://www.zdnet.com/article/linux-developer-who-took-on-linus-torvalds-over-abuse-quits-toxic-kernel-community/)

^([7](#ch08.xhtml_idm45301846112896-marker)) One example of a small developer community but very popular and successful project is homebrew

^([8](#ch08.xhtml_idm45301846100768-marker)) Changes from upstream open source you are unable to contribute back mean that you need to re-apply those changes every time you to go upgrade. While modern tools like git simplify the mechanics of this a little bit, it can be a time consuming process.

^([9](#ch08.xhtml_idm45301846092432-marker)) For example, the OpenSSF reports that Apache Spark has unsigned releases, but all of the releases are signed. Projects which are highly critical (like log4j) are incorrectly low criticality scores illustrating some of the limits with these metrics.

^([10](#ch08.xhtml_idm45301846090288-marker)) In these cases it’s good to pick a tag or a commit to install from so you don’t end up with mis-matched versions.

^([11](#ch08.xhtml_idm45301846089120-marker)) Snapshot artifacts are a-ok

^([12](#ch08.xhtml_idm45301846074016-marker)) There some tools to try and help you dig deeper into the star data, including [https://github.com/schosterbarak/ghrr](https://github.com/schosterbarak/ghrr) but we still think it’s better to not spend too much time or weight on stars.

^([13](#ch08.xhtml_idm45301846070160-marker)) For example, we might ask you to star our example repo [https://github.com/scalingpythonml/scalingpythonml](https://github.com/scalingpythonml/scalingpythonml), and by doing this, we (hopefully) increase the number of *s without actually needing to increase our quality.

^([14](#ch08.xhtml_idm45301846065696-marker)) This is because most of the Python tools that check code coverage assume that there is only one Python VM they need to attach to and see what parts of code are executed. However, in a distributed system, this is no longer the case and many of these automated tools do not work.

^([15](#ch08.xhtml_idm45301846064496-marker)) Where something that used to work stops working in a newer release

# Chapter 9\. Migrating Existing Analytic Engineering

Many users will already have analytic work that is currently deployed that they want to migrate over to Dask. This chapter will discuss the considerations, challenges, and experiences of users making the switch. The main migration pathway explored in the chapter is moving an existing big data engineering from another distributed framework, such as Spark, into Dask.

# Why Dask

Here are some of the reasons to migrate into Dask.

*   Python and PyData stack: the developers preferred using Python-native stack, and code style can remain consistently Pythonic.

*   Infrastructure administration overhead: users who adopted Dask report less operations overhead.

*   Reduced data copying: Pyspark users often need to turn Pandas dataframe to PySpark dataframe, to convert back to Pandas. Dask eliminates the intermediate step.

*   Better ML integrations with Dask APIs: futures, delayed, and ML integrations require less glue code from the developer to maintain, as well as performance improvement from more flexible task graph management Dask offers.

*   Fine-grained task management: Dask’s task graph is generated and maintained real-time during runtime, and users can access the task dictionary synchronously.

*   Debugging overhead: Some developer teams prefer debugging experience in Python, as opposed to mixed python and java/scala stacktrace.

*   Development overhead: The development step in Dask can be done locally with ease with the developer’s laptop, as opposed to needing to connect to a powerful cloud machine in order to experiment.

*   Management UX: Dask visualization tools tend to be more visually pleasing and intuitive to reason, with native graphviz rendering for task graphs.

# Limitations of Dask

Dask is in its infancy, and the use of Python Data stack to perform large-scale Extract, Transform, Load operations is fairly new. There are limitations to Dask, which mainly arise from the fact that PyData stack has traditionally not been used to perform large-scale data workloads. At the time of writing, there are some limits to the system. However, they are being addressed by developers, and a lot of this deficieicnes would be filled in. Some of the fine-grained considerations you should have are as follows:

*   Parquet scale limits: If parquet data exceeds 10TB scale, there are issues at the fastparquet and pyarrow level that slows Dask down, and metadata management overhead overwhelms.

*   ETL workloads with Parquet files at 10TB scale and beyond that includes a mutation, such as append and update, runs into consistency issues.

*   Weak datalake integrations: PyData stack has not engaged as much in the big data world traditionally, and the integrations on data lake management, such as Apache Iceberg, is missing

*   High-level query optimization: Users of Spark would be familiar with the Catalyst optimizer that pushes down predicates for optimizing the physical work on the executors. This optimization layer is missing in Dask at the moment. Spark in its early years also did not have the Catalyst engine written yet, and there are work in progress to build this out for Dask.

# Migration Roadmap

While no engineering work is linear in process, it’s always a good idea to have a roadmap in mind. We’ve laid out an example of migration steps as a non-exhaustive list of items a team might want to think through when planning their move.

## Infrastructure and Data

As with any distributed system, the two main consideration is code and data: we need the workers to have the same required Python packages to work on a given, and we need the data to be accessible and sharable by the workers at the right time.

## Type of Clusters

If you are considering moving your analytic engineering job, you probably have a system that’s provisioned to you by your organization. Dask is supported in many commonly used deployment and development environment, with some allowing more flexibility in scaling, dependency management, and support of heterogenous worker types. We have used Dask on academic environments, commodity cloud, and directly over VMs / containers, and we detailed pros and cons some well-used and supported environment are detailed in the table in Appedix A of this book.

Depending on the cluster, your workers might be more transient than other types, and their IP address might not be static when they get spun up again. You should ensure Worker - Scheduler service discovery methods are put in place for your own cluster setup. It could be as simple as a shared file that they read from, or a more resilient broker. If no additional arguments are given, Dask workers would use DASK_SCHEDULER_ADDRESS environment variable to connect.

##### Example 9-1\. Deploying Dask on Yarn with Dask-Yarn and skein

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

For HPC deployments using job queuing systems such as PBS, Slurm, MOAB, SGE, LSF, and HTCondor, you should use dask-jobqueue.

##### Example 9-2\. Deploying Dask on using job-queue over Slurm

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

### Data Sources

You likely have a shared filesystem already set up by your organization’s admin. Enterprise users might be used to already robustly-provisioned distributed data sources, running on HDFS, blob storage like S3, which Dask works seamlessly. Dask also integrates well networked filesystems, as well as blob storage.

We found that one of the surprisingly useful use cases are connecting directly to network storage like NFS or FTP. When working on academic dataset that’s large and clunky to work with, like neuroimaging dataset that’s directly hosted by another organization, we could connect directly to the source filesystem. When using Dask this way, you should test out and consider network timeout allowances. Users should also note at this moment, Dask does not have a connector to data lakes such as Iceberg.

##### Example 9-3\. Read and Write to blob storage using Minio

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

## Development: Considerations

Translating an existing logic to Dask is a fairly intuitive process. Here’s some considerations if for those coming from libraries such as R, pandas, Spark, and how it might differ in experience from them, especially as it relates to implementation differences in reading, accessing in distributed setting, modifying, and executing: use with other Python libraries. For detailed discussion on each structure, be sure to refer to previous chapters which introduced each Dask data structures.

### DataFrame Performance

If you have a job that you are already running on a different platform, it’s likely you are already using columnar storage format, like parquet, and reading at runtime. The datatype mapping from parquet to python datatypes is an inherently imprecise mapping. It’s a good idea to check dtypes when read into any runtime, and same applies to DataFrame. If type inference fails, a column would default to Object. Once you inspect and determine type inference is imprecise, specifying dtypes can speed up your job a lot. Additionally, it’s always a good idea to sanity-check strings, floating point numbers, datetime, and arrays. When troubleshooting, knowing where the upstream data is coming from can be helpful here, if the parquet is generated from protobuf, and what encode and decode engine is used, as each layer can add its own quirks.

When reading a large file from cloud storage into DataFrame, it may be useful to select columns ahead of time at dataframe read stage. Users from other platform like Spark provides predicate pushdown, where even if you don’t quite specify columns desired, it would optimize and only read the required column for computation. Dask doesn’t quite provide that optimization yet.

Setting smart indices early on transformation of your DataFrame, prior to complex query, can speed things up. Be aware that multi-indexing is not supported by Dask yet. A common workaround for a multi-indexed DataFrame from other platform is mapping as a single concatenated column.

During transform stage, since Dask API gives users fine-grained control of how to distribute computation, it’s good to be mindful of when to introduce reduce operations on large data down to a single pandas dataframe. Methods such as repartition() and persist() are great way to introduce computations and reductions early on, before a shuffle operation such as a join().

###### Tip

Dask DataFrame is not value-mutable in the way that Pandas Dataframe users might be familiar with. Since in-memory modification of a particular value is not possible, only way to change would be a map operation over the an whole column of the entire dataframe. If an in-memory value change is something you have to do often, that is better achieved through an external database.

## Porting SQL to Dask

As previously mentioned, Spark users might have existing logic that is written in SQL. Dask does not natively offer SQL engine, and developers should re-implement the logic in pandas / Dask API. If a robust relational logic is required, you should consider using a separate database layer that is relational, such as Postgres, either before moving the data into Dask runtime, or after.

##### Example 9-4\. Reading from a Postgres database

```
df = dd.read_sql_table('accounts', 'sqlite:///path/to/your.db',
                 npartitions=10, index_col='id') 
```

Recently, fugue-sql project came on-line, which provides SQL compatibility to Pydata stack, including Dask. The project is in its infancy, but seems promising. Fugue can run its SQL queries using DaskExecutionEngine, or you can run fugue queries over Dask DataFrame you already are using. Alternatively, you can run a quick SQL query on dask dataframe on your notebook as well. Here’s an example of using fugue in notebook.

![spwd0901](assets/spwd0901.png)

###### Figure 9-1\. Running SQL over dask dataframe with Fugue SQL

An alternate method is to use Dask-SQL library. This package uses Apache Calcite to provide the SQL parsing frontend, and is used to query Dask Dataframes. With that library, you can pass most of the SQL based operations to dask_sql context, and it will be handled. The engine handles standard SQL inputs like SELECT, CREATE TABLE, but also ML model creation, with CREATE MODEL syntax.

## Deployment Monitoring

Like many other distributed libraries, Dask provides logs, and you can configure Dask logs to be sent to a storage system. The method will vary by the deployment environment, and whether jupyter is involved.

Dask client exposes get_worker_logs() and get_scheduler_logs() method that can be accessed at runtime if desired. Additionally, similar to other distributed system logging, you can log events by topic, making them easily accessible by event types.

The following example is meant to illustrate how distributed workers can log more complex and structured events. We have a Dask DataFrame already on a cluster, we pass some compute-heavy task, in this case a softmax function, and log custom structured events.

##### Example 9-5\. Basic logging by topic example

```
from dask.distributed import Client

client = Client()
client.log_event(topic = "custom_events", msg = "hello world")
client.get_events("custom_events")
```

The following example is meant to illustrate using distributed cluster setup and logging a potentially more complex, custom structured events. We have a Dask DataFrame on cluster, passing some compute-heavy task, in this case a softmax function, and log the events, retrieving them from the view of the client.

##### Example 9-6\. Structured logging on workers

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

# Conclusion

In this chapter you have reviewed the large questions and considerations you might put in when migrating existing analytic engineering work. You’ve also learned some of the similarities and dissimilarities of Dask, and what to look out for. Since Data Engineering on large scale tends to have similarities across many libraries, it’s often easy to overlook minute differences that leads to larger performance or correctness issues. Keeping them in mind will help you as you take your first journeys in Dask.

# Chapter 10\. Dask with GPUs and Other Special Resources

Sometimes the answer to our scaling problem isn’t throwing more computers at it; it’s throwing different types of resources at it. For example, ten thousand monkies trying to reproduce the works of Shakespeare v.s. one Shakespeare^([1](#ch10.xhtml_idm45301845368864)). While performance varies, some benchmarks have shown up to an 85% improvement in model training times when using GPUs over CPUs^([2](#ch10.xhtml_idm45301845368176)). Continuing its modular tradition, the GPU logic of Dask is found in the libraries and ecosystem surrounding it. The libraries can either run on a collection of GPU workers or parallelize work over different GPUs on one host.

Most work we do on the computer is done on the “Central Processing Unit” (CPU). Graphics Processing Units (GPUs) were created for displaying video, but involve doing large amounts of vectorized floating point (e.g. non-integer) operations. With vectorized operations, the same operation is applied in parallel on large sets of data, like a `map`. Tensor-Processing Units are similar to GPUs, except without also being used for graphics.

For our purposes, in Dask, we can think of GPUs and TPUs as specializing in off-loading large vectorized computations, but there are many other kinds of accelerators that exist. While much of this chapter is focused on GPUs, the same general techniques, albeit with different libraries, generally apply to other accelerators. Other kinds of specialized resources include NVMe drives, faster (or larger) RAM, TCP/IP offload, Just-a-Bunch-of-Disks expansion ports, and Intel’s OPTAIN memory. Special resources/accelerators can improve everything from network latency to writing large files to disk. What all these share is that Dask has no built-in understanding of these resources, and it’s up to you to provide that information to Dask scheduler and also take advantage of it.

This chapter will look at the current state of accelerated analytics on Python and how to use these tools together with Dask. In this chapter, you will learn what kinds of problems are well suited to GPU acceleration, a bit about other kinds of accelerators, and how to apply this to your problems.

###### Warning

Cloud accounts and machines with access to GPUs are especially of interest to less-than-savory folks on the internet due to the relative ease of mining crypto currency. For those used to working with only public data and lax security controls, take this as an opportunity to review your security process and restrict runtime access to only those who need it. Or be prepared for a really large cloud bill.

# Transparent v.s. non-Transparent Accelerators

Accelerators largely break down into two categories: transparent (no code or change required), and non-transparent optimizers. If an accelerator is transparent or not largely depends on if someone below us in the stack has made it transparent to us.

TCP/IP offloading is generally transparent at the user space level, which means the operating system takes care of it for us. NVMe drives are also generally transparent, generally appearing the same as spinning disks except faster. It is still important to make Dask aware of transparent optimizers, for example, a disk-intensive workload should be scheduled on the machines with faster disks.

The non-transparent accelerators include GPUs, Optane, QAT, and many more. Using these requires changing our code to be able to take advantage of them. Sometimes this can be as simple as swapping in a different library, but not always. Many non-transparent accelerators require either copying our data or special formatting to be able to operate. This means that if an operation is relatively fast, moving to an optimizer could make it slower.

# Understanding if GPUs or TPUs can help

Not every problem is a good fit for GPU acceleration. GPUs are especially good at performing the same calculation on a large number of data points at the same time. If a problem is well suited to vectorized computation then there is a good chance that GPUs may be well suited to it.

Some common problems that benefit from GPU acceleration include:

*   Machine learning

*   Linear algebra

*   Physics simulations

*   Graphics (no surprise here)

GPUs are not well suited to branch-heavy non-vectorized workflows or workflows where the cost of copying the data is similar to or higher than the cost of the computation.

# Making Dask Resource Aware

If you have decided that your problem is well suited to a specialized resource, the next step is to make the scheduler aware of which machines, and processes, have the resource.^([3](#ch10.xhtml_idm45301845305664)) You can do this by adding either environment variable or command line flag to the worker launch (e.g. `--resources "GPU=2"` or `DASK_DISTRIBUTED__WORKER__RESOURCES__GPU=2`).

For NVIDIA users the `dask-cuda` package can launch one worker per GPU, pining the GPU and thread together for performance. For example, on our Kubernetes cluster with GPU resources we configure the workers to use the `dask-cuda-worker` launcher as shown in [Example 10-1](#ch10.xhtml_ex_dask_cuda_k8s).

##### Example 10-1\. Use the dask-cuda-worker package in the Dask Kubernetes template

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

Here you see we still add the `--resources` flag so that in a mixed environment we can select just the GPU workers.

If your using Dask to schedule work on multiple GPUs on a single computer, e.g. Dask local mode with CUDA, the same `dask-cuda` package provides a `LocalCUDACluster`, as with `dask-cuda-worker` you still need to add the resource tag manually as shown in [Example 10-2](#ch10.xhtml_ex_dask_cuda_local) but it launches the correct workers and pins them to threads.

##### Example 10-2\. Local CUDACluster with resource tagging

```
from dask_cuda import LocalCUDACluster
from dask.distributed import Client
#NOTE: The resources= flag is important, by default the LocalCUDACluster *does not* label any resources which can make
# porting your code to a cluster where some workers have GPUs and some not painful.
cluster = LocalCUDACluster(resources={"GPU": 1})
client = Client(cluster)
```

###### Note

For homogenous clusters it may seem tempting to avoid labeling these resources, but unless you will always have a 1:1 mapping of worker process/thread to the accelerator (or the accelerator can be used by all workers at the same time) it is still beneficial to label these resources. This is important for non-shareable (or difficult to share) resources like GPUs/TPUs since Dask might schedule two tasks trying to access the GPU. but for shareable resources like NVMe drives, or TCP/IP off-loading, if it’s present on every node in the cluster and will always be you can probably skip it.

It’s important to note that Dask does not manage custom resources (including GPUs). If another process uses all of the GPU cores without asking Dask there is no protection for this. In some ways, this is reminiscent of early computing, where we had “cooperative” multi-tasking, we depend on our neighbors being well-behaved.

###### Warning

Dask depends on well-behaved Python code, which does not use resources it has not asked for and releases the resources when finished. This most commonly happens with memory leaks (both accelerated and not) commonly with specialized libraries like CUDA which allocate memory outside of Python. These libraries often have special steps you need to call when you are done with the task you’ve asked to make the resources available for others.

# Installing the libraries

Now that Dask is aware of the special resources on your cluster, it’s time to make sure that your code can take advantage of them. Often, but not always, these accelerators will require some kind of special library installed, which may involve long compile times. When possible, installing the acceleration libraries from conda and pre-installing on the workers (in the container or on the host) when possible can help minimize this overhead.

For Kubernetes (or other Docker container users) you can do this by making a custom container with the accelerator libraries pre-installed as in [Example 10-3](#ch10.xhtml_preinstall_gpu_docker).

##### Example 10-3\. Pre-Install cudf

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

Then to build this we run the following script:

##### Example 10-4\. Build Custom

```
#/bin/bash
set -ex

docker buildx build -t holdenk/dask-extended  --platform linux/arm64,linux/amd64 --push . -f Dockerfile
docker buildx build -t holdenk/dask-extended-notebook  --platform linux/arm64,linux/amd64 --push . -f NotebookDockerfile
```

# Using Custom Resources inside your Dask Tasks

It is important that you make sure your tasks that need accelerators run on worker processes with the accelerator available. You can ask for special resources when scheduling tasks with Dask, either explicitly in `client.submit` as in [Example 10-5](#ch10.xhtml_ex_submit_gpu) or by adding an annotation to your existing code [Example 10-6](#ch10.xhtml_ex_annotate_gpu).

##### Example 10-5\. Submit a task asking for a GPU

```
future = client.submit(how_many_gpus, 1, resources={'GPU': 1})
```

##### Example 10-6\. Annotate a group of operations as needing a GPU

```
with dask.annotate(resources={'GPU': 1}):
    future = client.submit(how_many_gpus, 1)
```

If you move from a cluster with GPU resources to a cluster without, this code will hang indefinitely. The “CPU Fallback” design pattern covered later can mitigate this.

## Decorators (including numba)

Numba is a popular high-performance JIT (just in time) compilation library for Python, which has also has support for various accelerators. Most JIT code, and many decorator functions, are generally not directly serializable, so attempting to directly numba it with dask.submit does not work [Example 10-7](#ch10.xhtml_ex_dask_submit_numba_incorrect). Instead, the correct way is to wrap the function, as shown in [Example 10-8](#ch10.xhtml_ex_dask_submit_numba_correct).

##### Example 10-7\. Decorator Difficulty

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

##### Example 10-8\. Decorator Hack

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

###### Note

[Example 10-7](#ch10.xhtml_ex_dask_submit_numba_incorrect) will work in local mode – but not when you go to scale.

## GPUs

Like most tasks in Python, there are many different libraries for working with GPUs. Many of these libraries support NVIDIA’s Compute Unified Device Architecture (CUDA) with experimental support for AMD’s new “open” HIP/ Radeon Open Compute module(ROCm) interfaces. NVIDIA and CUDA was the first on the scene and has a much larger adoption than AMD’s Radeon Open Compute module. So much so that ROCm has a large focus on supporting ports of CUDA software to the ROCm platform.

We won’t dive deep into the world of Python GPU libraries, but you may want to check out [numba for GPUs](https://numba.readthedocs.io/en/stable/user/5minguide.xhtml#gpu-targets), [tensorflow GPUs support](https://www.tensorflow.org/guide/gpu), [and PyTorch’s GPU support.](https://pytorch.org/docs/stable/notes/cuda.xhtml)

Most of the libraries that have some form of GPU support require compiling large amounts of non-Python code. As such it’s often best to install these libraries with conda which frequently has more complete binary packaging allowing you to skip the compile step.

# GPU Acceleration built on top of Dask

The three main CUDA libraries extending Dask are, “cudf” (previously called dask-cudf), and “BlazingSQL”^([4](#ch10.xhtml_idm45301844454704)), and “cuML.” Currently these libraries are focused on NVidia GPUs.

###### Note

Dask does not currently have any libraries powering integrations with OpenCL or HIP. This does not preclude you in any way from using GPUs with libraries that support them, like Tensorflow, as previously illustrated.

## cuDF

[cuDF](https://docs.rapids.ai/api/cudf) is a GPU-accelerated version of Dask’s DataFrame library. Some [benchmarking shows performance speedsup of 7x~50x](https://arshovon.com/blog/cudf-vs-df/). Not all DataFrame operations will have this same speed up. For example, if you are operating row-by-row instead of in vectorized type operations, you may experience slower performance when using cuDF over Dask’s DataFrame library. cuDF supports most of the common data types you are likely to use, but not all.

###### Note

Under the hood cuDF frequently delegates work to the cuPY library, but since it is created by NVIDIA employees and their focus is on supporting NVIDIA hardware, cuDF does not have direct support for ROCm.

## BlazingSQL

BlazingSQL uses GPU acceleration to provide super-fast SQL queries. Blazing SQL operates on top of cuDFs.

###### Note

While BlazingSQL is a wonderful tool, much of it’s documentation is broken. For example, at the time of this writing none of the examples linked in the main README resolve correctly and the documentation site is entirely off-line.

## cuML

Another GPU accelerated library for “streaming on GPUs” is “cuStreamz” which is basically a combination of Dask streaming and cuDF, which we cover more on in [Link to Come].

# Freeing Accelerator Resources

Allocating memory on GPUs tend to be slow, so many libraries hold on to these resources. In most situations, if the Python VM exits the resources will be cleared up. An option of last resort is to bounce all of the workers using `client.restart`. When possible, you will be best served by manually managing resources – which is library dependent. For example, cuPY users – you can free the blocks once used by calling `free_all_blocks()`, [as per the memory management documentation.](https://docs.cupy.dev/en/stable/user_guide/memory.xhtml)

# Design Patterns: CPU Fallback

CPU Fallback refers to attempting to use an accelerator, like GPU or TPU, and “falling-back” to the “regular” CPU code path if the accelerator is unavailable. In most cases, this is a good design pattern to follow, as accelerators (like GPUs) can be expensive and may not always be available. However, in some cases, the performance difference between CPU and GPU performance is so large, that falling back to CPU is unlikely to be able to succeed in a practical amount of time – this occurs most often with deep learning algorithms.

Object-oriented and duck-typing are somewhat well suited to this, since, provided that two classes implement the same parts of the interface you are using, you can swap them around. However, much like swapping in Dask DataFrames for Pandas DataFrames, it is imperfect, especially when it comes to performance.

###### Warning

In a better world, we could submit a task requesting GPU resources, and if that does not get scheduled, we could switch back to CPU-only resources. Unfortunately, Dask’s resources scheduling is closer to “best effort”^([5](#ch10.xhtml_idm45301844407472)), so we may be scheduled on nodes without the resources we request.

# Conclusion

Specialized accelerators, like GPUs, can make large differences in your workflows. Picking the right accelerator for your workflow is important, and some workflows are not well suited to acceleration. Dask does not automate the usage of any accelerators but there are various libraries that you can use for GPU computation. Many of these libraries were not created with the idea of shared computation in mind, so it’s important to be on the lookout for accidental resource leaks, especially since GPU resources tend to be more expensive.

^([1](#ch10.xhtml_idm45301845368864-marker)) Provided Shakespear is still alive. Which he is not.

^([2](#ch10.xhtml_idm45301845368176-marker)) [https://datamadness.github.io/TensorFlow2-CPU-vs-GPU#:~:text=While%20setting%20up%20the%20GPU,required%20training%20time%20by%2085%25](https://datamadness.github.io/TensorFlow2-CPU-vs-GPU#:~:text=While%20setting%20up%20the%20GPU,required%20training%20time%20by%2085%25).

^([3](#ch10.xhtml_idm45301845305664-marker)) [https://distributed.dask.org/en/latest/resources.xhtml](https://distributed.dask.org/en/latest/resources.xhtml)

^([4](#ch10.xhtml_idm45301844454704-marker)) This project may be end-of-life, there has not been a commit for an extended period of time and the website is just a hard-hat like those 1990s geocities websites.

^([5](#ch10.xhtml_idm45301844407472-marker)) This is not as documented, [https://distributed.dask.org/en/stable/resources.xhtml](https://distributed.dask.org/en/stable/resources.xhtml) so may change in the future.

# Appendix A. Streaming with StreamZ and Dask

This book has been focused on using Dask to build batch applications, where data is collected, or provided from the user, and then used for calculations. Another important group of use cases are the situations requiring you to process data as it becomes available^([1](#app01.xhtml_idm45301844398544)). Processing data as it becomes available is called streaming.

Streaming data pipelines and analytics are becoming more popular as people have higher expectations from their data powered products. Think about how you feel when a bank transaction might take weeks to settle, it may seem archaically slow. Or if you block someone on social media, you expect that block to take effect immediately. While Dask excels at interactive analytics, we believe it does not (currently) excel at interactive responses to user queries^([2](#app01.xhtml_idm45301844397408)).

Streaming jobs are different from batch jobs in a number of important ways. They tend to have faster processing time requirements, and the jobs themselves often have no defined endpoint (besides when the company or service is shut down). One situation where “small” batch jobs may not cut it includes dynamic advertising (10s to 100s of milliseconds). Many other data problems may straddle the line, such as recommendations, where you want to update them based on user interactions but a few minute delay is probably (mostly) ok.

As discussed in [Link to Come], Dask’s streaming component appears to be less frequently used than other components. Streaming in Dask is, to an extent, added on after the fact^([3](#app01.xhtml_idm45301844395008)) and there are certain places and times when you may notice this. This is most apparent when loading and writing data—everything must move through the main client program and is then either scattered or collected

###### Warning

StreamZ is not currently capable of handling more data per-batch than can fit on the client computer in memory.

In this appendix, you will learn the basics of how Dask Streaming is designed, its limitations, and how it compares to some other streaming systems.

###### Note

As of this writing, StreamZ does not implement **ipython_display** in many places which may result in error-like messages in Jupyter. You can ignore these (it falls back to repr).

# Getting Started with StreamZ on Dask

StreamZ is straightforward to install. It’s available from PyPi, and you can directly `pip` install it, although as with all libraries, you must make it available on all the workers. Once you have installed StreamZ you just need to create a Dask client (even in local mode) and import it, as shown in [Example A-1](#app01.xhtml_get_started_streamz).

##### Example A-1\. Getting Started with Streamz

```
import dask
import dask.dataframe as dd
from streamz import Stream
from dask.distributed import Client

client = Client()
```

###### Note

When there are multiple clients, StreamZ uses the most recent Dask client created.

# Streaming Data Sources & Sinks

So far in this book we’ve either loaded data from local collections or distributed file systems. While these can certainly serve as sources for streaming data (with some limitations), there are some additional data sources that exist in the streaming world. Streaming Data Sources are distinct as they do not have a defined end, and therefore behave a bit more like a generator than a list. Streaming sinks are conceptually similar to consumers of generators.

###### Note

StreamZ has limited sink (or write destination) support, meaning in many cases it is up to you to write your data back out in a streaming fashion with your own function.

Some streaming data sources have the ability to “replay” or “look back” at messages that have been published (up to a configurable time period) which is especially useful for a recompute-based approach to fault tolerance. Two of the popular distributed data sources (and sinks) are Apache Kafka and Apache Pulsar both of which have the ability to look back at previous messages. An example streaming system that lacks this ability is RabbitMQ.

StreamZs API documentation covers which [sources](https://streamz.readthedocs.io/en/latest/api.xhtml#sources) are supported; for simplicity we will focus here on Apache Kafka & the local iterable source. StreamZ does all loading in the head process and then you must “scatter” the result. Loading streaming data should look familiar with loading a local collection shown in [Example A-2](#app01.xhtml_load_ex_local) and Kafka in [Example A-3](#app01.xhtml_load_ex_kafka).

##### Example A-2\. Load Local Iterator

```
local_stream = Stream.from_iterable(
    ["Fight",
     "Flight",
     "Freeze",
     "Fawn"])
dask_stream = local_stream.scatter()
```

##### Example A-3\. Load from Kafka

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

In both these examples StreamZ will start reading from the most recent message. If you want StreamZ to go back to the start of the messages stored you would add ``.

###### Warning

StreamZs reading exclusively on a single head process is a likely place you may encounter bottlenecks as you scale.

As with the rest of this book, we assume that you are using existing data sources – and if that’s not the case we encourage you to check out the Apache Kafka or Apache Pulsar documentation (along with the Kafka adapter) as well as the cloud offerings from confluent.

# Wordcount

No streaming section would be complete without wordcount, but it’s important to note that our streaming wordcount – in addition to the restriction with data loading – could not perform the aggregation in a distributed fashion.

##### Example A-4\. Streaming Wordcount Example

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

In the above example you can see some of the current limitations of StreamZ, as well as some familiar concepts (like map). If you’re interested in learning more the full [StreamZ API is covered here](https://streamz.readthedocs.io/en/latest/api.xhtml), although in our experience, some components will randomly not work on non-local streams.

# GPU Pipelines on Dask Streaming

If you are working with GPUs, the [cuStreamz](https://anaconda.org/rapidsai/custreamz) project simplifies the integration of cuDF with Streamz. cuStreamz uses a number of custom components for performance, like loading data from Kafka into the GPU instead of having to first land in a Dask DataFrame and then convert it. cuStreamz also implements a custom version of checkpointing with more flexibility than the default Streamz project. The developers behind the project, who are largely employed by people hoping to sell you more GPUs, [claim up to an 11x speedup](https://medium.com/rapids-ai/detecting-malicious-iot-network-traffic-using-rapids-forest-inference-library-and-custreamz-7d953f215588).

# Limitations, Challenges, and Workarounds

Most streaming systems have some form of state checkpointing, allowing streaming applications to be restarted from the last check-point when the “main” control program fails. StreamZs checkpointing technique is limited to not losing any unprocessed records, but accumulated state can be lost. It is up to you to build your own state checkpointing / restoration if you are building up state over time. This is especially important as the probability of encountering a single point of failure over a long enough window is ~100% and streaming applications are often intended to run indefinitely.

This indefinite run time leads to a number of other challenges. Small memory leaks can add up over time, but you can mitigate them by having the worker restart periodically.

Streaming programs that perform aggregations often have problems with “late arriving data.” This means that, while you can define your window however you want, you may have records that *should* have been in that window, but did not arrive in time for the process. StreamZ has no built-in solution for late arriving data. Your choices are to manually track the state inside of your process (and persist it somewhere), ignore late arriving data, or use another stream processing system with support for late arriving data (including kSQL, Spark, or Flink).

In some streaming applications it is important that messages are processed “exactly-once” (e.g. a bank account example). Dask is generally not well suited to such situations due to recomputing on failure. This similarly applies to StreamZ on Dask where the only option is “at-least-once” execution. You can work around this by keeping out-of-process state (like a database) on what messages have been processed and avoiding duplicate messages.

# Conclusion

In our opinion, StreamZ with Dask is off to an interesting start in support of streaming data inside of Dask. Its current limitations make best suited to situations where there is a small amount of streaming data coming in. That being said – in many situations the amount of streaming data is much smaller than the batch oriented data, and being able to stay within one system for both allows you to avoid duplicated code or logic. If StreamZ does not meet your needs, there are many other Python streaming systems available. Some Python streaming systems you may want to check out include Ray streaming, Faust, or PySpark. In our experience, Apache Beam’s Python API has even more room to grow than StreamZ.

^([1](#app01.xhtml_idm45301844398544-marker)) Albiet generally with some (hopefully small) delay

^([2](#app01.xhtml_idm45301844397408-marker)) While these are both “interactive” the expectation of someone going to your website and placing an order versus a data scientist trying to come up with a new advertising campaign are very different.

^([3](#app01.xhtml_idm45301844395008-marker)) The same is true for Spark Streaming, but Dask’s streaming is even less integrated than Spark’s streaming.

# About the Authors

**Holden Karau** is a queer transgender Canadian, Apache Spark committer, Apache Software Foundation member, and an active open source contributor. As a software engineer, she’s worked on a variety of distributed computing, search, and classification problems at Apple, Google, IBM, Alpine, Databricks, Foursquare, and Amazon. She graduated from the University of Waterloo with a bachelor of mathematics in computer science. Outside of software, she enjoys playing with fire, welding, riding scooters, eating poutine, and dancing.

**Mika Kimmins** is a data engineer, distributed systems researcher, and ML consultant. She worked on a variety of NLP, language modeling, reinforcement learning, and ML pipelining at scale as a Siri Data Engineer at Apple, an academic, and in not-for-profit engineering capacities. She holds an MS in Engineering Science and an MBA from Harvard, and a BS in Computer Science and Mathematics from the University of Toronto. As a Korean-Canadian-American trans woman, Mika is active in data-driven advocacy for queer healthcare access, advises undergraduate Computer Science students, and attempts to keep her volunteer EMT courses current. Her hobbies include figure skating, aerial arts, and sewing.