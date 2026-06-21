![](Images/cover.png)

![](Images/cover.png)

# Scaling Python with Dask

by Holden Karau

Copyright © 2023 Holden Karau. All rights reserved.

Printed in the United States of America.

Published by O’Reilly Media, Inc., 1005 Gravenstein Highway North, Sebastopol, CA 95472.

O’Reilly books may be purchased for educational, business, or sales promotional use. Online editions are also available for most titles ([http://oreilly.com](http://oreilly.com)). For more information, contact our corporate/institutional sales department: 800-998-9938 or *corporate@oreilly.com*.

*   Acquisitions Editor: Rebecca Novack
*   Development Editor: Virginia Wilson
*   Production Editor: Gregory Hyman
*   Interior Designer: David Futato
*   Cover Designer: Karen Montgomery
*   Illustrator: Kate Dullea

*   July 2023: First Edition

# Revision History for the Early Release

*   2022-03-09: First Release

See [http://oreilly.com/catalog/errata.csp?isbn=9781098119874](http://oreilly.com/catalog/errata.csp?isbn=9781098119874) for release details.

The O’Reilly logo is a registered trademark of O’Reilly Media, Inc. *Scaling Python with Dask*, the cover image, and related trade dress are trademarks of O’Reilly Media, Inc.

The views expressed in this work are those of the author and do not represent the publisher’s views. While the publisher and the author have used good faith efforts to ensure that the information and instructions contained in this work are accurate, the publisher and the author disclaim all responsibility for errors or omissions, including without limitation responsibility for damages resulting from the use of or reliance on this work. Use of the information and instructions contained in this work is at your own risk. If any code samples or other technology this work contains or describes is subject to open source licenses or the intellectual property rights of others, it is your responsibility to ensure that your use thereof complies with such licenses and/or rights.

978-1-098-11987-4

# Chapter 1\. What Is Dask?

Dask is a framework for parallelized computing with Python that scales from multiple cores on one machine to data centers with thousands of machines. It has both low-level task APIs and higher-level data-focused APIs. The low-level task APIs power Dask’s integration with a wide variety of Python libraries. Having public APIs has allowed an ecosystem of tools to grow around Dask for various use cases.

Continuum Analytics, now known as Anaconda Inc, started the open-source DARPA funded [BLAZE project](https://blaze.readthedocs.io/en/latest/index.html), which has evolved into Dask. Continuum has participated in developing many essential libraries and even conferences in the Python data analytics space. Dask remains an open-source project, with much of its development now being supported by [Coiled](https://coiled.io/).

Dask is unique in the distributed computing ecosystem, by integrating popular data science, parallel, and scientific computing libraries. Dask’s integration of different libraries allows developers to re-use much of their existing knowledge at scale. You can also frequently re-use some of your code with minimal changes.

# Why Do You Need Dask?

Dask simplifies scaling analytics and ML code written in Python, allowing you to handle larger and more complex data and problems. While the term “big data” is perhaps less in vogue now than a few years ago, the data size of the problems has not gotten smaller, and the complexity of the computation and models have not gotten simpler. Dask allows you to primarily use the existing interfaces that you are used to (such as pandas and multiprocessing) while going beyond the scale of a single core or even a single machine.

###### Note

On the other hand, if all your data fits in memory on a laptop, and you can finish your analysis before you’ve had a chance to brew a cup of your favorite warm beverage, you probably don’t need Dask yet.

# Where Does Dask Fit in the Ecosystem?

Dask provides scalability to multiple, traditionally distinct tools. It is most often used to scale Python data libraries like pandas and NumPy. Dask extends existing tools for scaling, such as multiprocessing, allowing them to exceed their current limits of single machines to multi-machine.

Much of Dask’s power comes from the tools and libraries built on top of it, which fit into their parts of the data processing ecosystem (such as BlazingSQL). Your background and interest will naturally shape how you first view Dask, so in the following subsections, I’ll briefly discuss how you can use Dask for different types of problems, as well as how it compares to some existing tools.

## Big Data

Dask has better Python library integrations and lower overhead for tasks than many alternatives. Existing big data tools, like PySpark, have more data sources and optimizers (like predicate push-down) but higher overhead per task. Dask’s lower overhead is mainly because the rest of the Python big data ecosystem is built primarily on top of the Java Virtual Machine (JVM). These tools have advanced features like query optimizers, but with the cost of copying data between the JVM and Python.

Unlike many other traditional big data tools, Spark, Hadoop, etc., Dask considers local mode a first-class citizen. The traditional big data ecosystem focuses on using the local mode for testing, but Dask focuses on good performance when running on a single node.

Another significant cultural difference comes from packaging, with many projects in “big data” putting everything together (e.g., Spark SQL, Spark Kubernetes, etc., are released together). Dask takes a more modular approach, with its components following their own development and release cadence. Dask’s approach can iterate faster, at the cost of occasional incompatibilities between libraries.

## Data Science

One of the most popular Python libraries in the data science ecosystem is `pandas`. Apache Spark is one of the most popular tools for distributed data science. It has support for both Python and JVM languages. Spark’s first attempt at DataFrames more closely resembled SQL than what you may think of as DataFrames. While Spark has started to integrate pandas support with the [Koalas project](https://koalas.readthedocs.io/en/latest/), in my opinion, Dask’s support of data science library APIs is one of the best.^([1](#ch01.xhtml_idm45388143209440)) In addition to the pandas’ APIs, Dask supports scaling NumPy, scikit-learn, and other data science tools.

###### Note

Dask can be extended to support data types besides NumPy and pandas, and this is how GPU support is implemented with cuDF.

## Parallel to Distributed Python

Parallel Python encompasses a wide variety of tools ranging from multiprocessing to Celery.^([2](#ch01.xhtml_idm45388142735664)) Dask gives you the ability to specify an arbitrary graph of dependencies and execute them in parallel. Under the hood, this execution can be backed either by a single machine (with threads or processes) or distributed across multiple workers.

###### Note

Many big data tools have similar low-level task APIs, but they are internal and not exposed for our use or protected against failures.

## Dask Community Libraries

Dask’s true power comes from the ecosystem built around it. Different libraries are built on top of Dask, giving you the ability to use multiple tools in the same framework. These community libraries are so powerful, in part, because of the combination of low-level and high-level APIs that are available for more than just first-party development.

### Accelerated Python

You can accelerate Python in a few different ways, ranging from code generation (such as `Numba`) to libraries for special hardware such as NVidia’s `CUDA` (and wrappers like `cuDF`), AMD’s ROCm, and Intel’s `MKL` libraries.

Dask itself is not a library for accelerated Python, but you can use it in conjunction with accelerated Python tools. For ease of use, some community projects integrate acceleration tools with Dask, such as `cuDF` and `dask-cuda`. When using accelerated Python tools with Dask, you’ll need to be careful to structure your code to avoid serialization errors (see [Link to Come]).

### SQL engine

Dask itself does not have a SQL engine; however, both [dask-sql](https://dask-sql.readthedocs.io/en/latest/) and [BlazingSQL](https://github.com/BlazingDB/blazingsql) use Dask to provide a distributed SQL engine. Dask-sql uses the popular Apache Calcite project, which powers many other SQL engines. BlazingSQL extends Dask DataFrames to DataFrames supporting GPU operations. cuDF DataFrames have a slightly different representation. Apache Arrow makes it straightforward to convert a Dask DataFrame to cuDF and vice versa.

###### Tip

Dask-sql can read data from parts of the Hadoop ecosystem that Dask cannot read from (e.g., Hive).

### Workflow scheduling

As mentioned above, you can specify arbitrary graphs in Dask, and if you choose, you could write your workflows using Dask itself. You can call system commands and parse their results, but just because you can do something doesn’t mean it will be fun or simple.

The household name^([3](#ch01.xhtml_idm45388143225264)) for workflow scheduling in the big data ecosystem is Apache Airflow. While Airflow has a wonderful collection of operators, making it easy to express complex task types easily, it is notoriously difficult to scale ^([4](#ch01.xhtml_idm45388143224320)). Dask can be used to run [Airflow tasks](https://airflow.apache.org/docs/apache-airflow/1.10.1/howto/executor/use-dask.html). Alternatively, it can be used as a backend for other task scheduling systems like [Prefect](https://github.com/prefecthq/prefect). Prefect aims to bring Airflow like functionality to Dask with a large pre-defined task library. Since prefect used Dask as an execution backend from the start, it has a tighter integration and lower overhead than Airflow on Dask.

###### Note

Few tools cover all of the same areas, with the most similar tool being Ray. Dask and Ray both expose Python APIs, with underlying extensions when needed. There is a [GitHub issue](https://github.com/ray-project/ray/issues/642) where the creators of both systems compare their similarities and differences. From a systems perspective, the biggest differences between Ray and Dask are handling state, fault tolerance, and centralized vs de-centralized scheduling. Ray implements more of its logic in C++, which can have performance benefits but is also more difficult to read. From a user point of view, Dask has more of a data science focus, and Ray emphasizes distributed state and actor support. Dask can use Ray as a backend for scheduling.^([5](#ch01.xhtml_idm45388143218000))

# What Dask Is Not

While Dask is many things, it is not a magic wand you wave over your code to make it faster. There are places where Dask has largely compatible drop-in APIs, but misusing them can result in slower execution. Dask is not a code re-writing or JIT tool, instead, Dask allows you to scale these tools to run on clusters. Dask focuses on Python and may not be the right tool for scaling languages not tightly integrated with Python (such as Go). Dask does not have built-in catalog support (e.g., Hive or Iceberg), so reading and writing data from tables stored with them can pose a challenge.

# Conclusion

Dask is one of the possible options for scaling your analytical Python code. It covers various deployment options (from multiple cores on a single computer to data centers). Dask takes a modular approach, compared to many other tools in similar spaces, which means that taking the time to understand the ecosystem and libraries around it is essential. The right choice to scale your software depends on your code, the ecosystem, data consumers, and sources for your project. I hope I’ve convinced you that it’s worth the time to play with Dask a bit, which you do in the next chapter.

^([1](#ch01.xhtml_idm45388143209440-marker)) Of course opinions vary, e.g., [*https://tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c*](https://tomaspeluritis.medium.com/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c) versus [*https://databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.html*](https://databricks.com/blog/2021/04/07/benchmark-koalas-pyspark-and-dask.html) versus [*https://coiled.io/blog/dask-as-a-spark-replacement/*](https://coiled.io/blog/dask-as-a-spark-replacement/).

^([2](#ch01.xhtml_idm45388142735664-marker)) Celery is an asynchronous task queue which also splits up and distributes work but is at a lower level than Dask and does not have the same high-level conveniences as Dask.

^([3](#ch01.xhtml_idm45388143225264-marker)) Assuming a fairly nerdy household.

^([4](#ch01.xhtml_idm45388143224320-marker)) With one thousand tasks per hour taking substantial tuning and manual consideration; see [*https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec*](https://medium.com/@keozchan/scaling-airflow-to-1000-tasks-hour-aac3207b26ec)

^([5](#ch01.xhtml_idm45388143218000-marker)) Or flipping the perspective, Ray is capable of using Dask to provide data science functionality.

# Chapter 2\. Getting Started with Dask

I’m so happy that you’ve decided to explore whether Dask is the system for you by trying it out. In this chapter, we will focus on getting started with Dask in its local mode. Using this, we’ll explore a few more straightforward parallel computing tasks (including everyone’s favorite, wordcount :p).

# Installing Dask Locally

Installing Dask locally is reasonably straightforward. If you want to start running on multiple machines, it’s often easier when you start with a conda environment (or virtualenv). This lets you figure out what packages you depend on by running `pip freeze` to make sure they’re on all of the workers when it’s time to scale.

While you can just `pip install -U dask`, I prefer using a conda environment since it’s easier to match the version of Python to that on my cluster, which allows me to connect my local machine to the cluster directly.^([1](#ch02.xhtml_idm45388143451136)) If you don’t have conda on your machine, [Miniforge](https://github.com/conda-forge/miniforge/releases) is a good quick way to get conda installed across multiple platforms. Installing Dask into a new conda environment is shown in [Example 2-1](#ch02.xhtml_install_conda_env_with_dask).

##### Example 2-1\.

```
conda create -n dask python=3.8.6  mamba -y
conda activate dask
mamba install --yes python==3.8.6 cytoolz dask==2021.7.0 numpy pandas==1.3.0 beautifulsoup4 requests
```

###### Note

You don’t have to install Dask locally, although you probably will want to. There is a [binderhub example with dask](https://mybinder.org/v2/gh/dask/dask-examples/main?urlpath=lab) as well as distributed options including [from the creators of Dask](https://cloud.coiled.io/) that you can use to run Dask, as well as other providers like [Saturncloud](https://saturncloud.io/). That being said I recommend having Dask installed locally even if you end up using these services.

# Hello Worlds

Now that you have Dask installed locally, it’s time to try the versions of “Hello World” available through its various APIs. There are many different options for starting Dask. For now, you should use LocalCluster as shown in [Example 2-2](#ch02.xhtml_make_dask_client).

##### Example 2-2\.

```
import dask
from dask.distributed import Client
client = Client() # Here we could specify a cluster, defaults to local mode
```

## Task Hello World

One of the core building blocks of Dask is `dask.delayed`, which allows you to run functions in parallel and optionally distributed. When you wrap a function with `dask.delayed` and call it with dask.submit, you get back a “delayed” object representing the desired computation. Dask is lazy, so it does not begin computing the delayed function until needed. You can turn the Delayed into a future, which represents the task and it’s value with `dask.submit`. You can use `dask.compute` to get the value of this (or multiple) delayed objects or futures.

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

When I run the above example, I get `In sequence 20.01662155520171, in parallel 6.259156636893749`, which shows that Dask can run some of the tasks in parallel, but not all of them.^([2](#ch02.xhtml_idm45388135688704))

### Nested tasks

One of the neat things about `dask.delayed` is that you can launch tasks inside of other tasks.^([3](#ch02.xhtml_idm45388135525552)) A straightforward real-world example of this is with a web crawler, where, when you visit a webpage, you want to fetch all of the links from that page.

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

### Dask Arrays

Dask Arrays allow you to go beyond what can fit in memory, or even on disk, of a single computer. Many of the standard numpy operations are supported out of the box, including aggregates like average and standard deviation. The `from_array` function in Dask Array converts a local array-like collection into a distributed collection, [???](#ch02.xhtml_ex_dask_array) shows how to create a distributed array from a local one and then compute the average.

```
import dask.array as da
distributed_array = da.from_array(list(range(0, 1000)))
avg = dask.compute(da.average(distributed_array))
```

As with all distributed collections, what is expensive on a Dask Array is not the same as what is expensive on a local array. In the next chapter you’ll learn a bit more about how Dask Arrays are implemented, and hopefully gain a better intuition around their performance.

Creating a distributed collection from a local collection has the limit that the initial collection has to be able to fit on a single computer. You might ask yourself “why bother?”, and there are still several benefits. Some of these are parallel operations, another is joining with a smaller collection with a larger collection, and a small collection that becomes big, like crawling the web. I’ll cover loading larger collections into Dask in later chapters.

### Dask Bag and a word count

Dask Bag implements more of the functional programming interfaces than Dask Array. The “hello world” of big data is wordcount, which is easier to implement with functional programming interfaces. Since you’ve already made a crawler function, you can turn its output into a Dask bag using the `from_delayed` function in [???](#ch02.xhtml_make_bag_of_crawler).

```
import dask.bag as db
githubs = ["https://github.com/scalingpythonml/scalingpythonml", "https://github.com/dask/distributed"]
initial_bag = db.from_delayed(map(crawl, githubs))
```

Now that you have a Dask bag collection, you can build everyone’s favorite “word count” example on top of it. The first step is turning your bag of text into a bag of words, which you do by using `map` [???](#ch02.xhtml_make_a_bag_of_words). Once you have the bag of words, you can either use Dask’s built-in `frequency` method [???](#ch02.xhtml_wc_freq) or write your own `frequency` method using functional transformations [???](#ch02.xhtml_wc_func).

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

On Dask bags, `foldby`, `frequency`, and many other reductions return a single partition bag, meaning the data after reduction needs to fit in a single computer. Dask DataFrames handle reductions differently and don’t have that same restriction.

## Dask DataFrame (Pandas / What People Wish Big Data Was)

Pandas is one of the most popular Python data libraries and Dask has a DataFrame library that implements much of the pandas API. Thanks to Python’s duck-typing, you can often use Dask’s distributed DataFrame library in place of pandas. Not all of the API will work exactly the same, and some parts are not implemented, so be sure you have good test coverage.

###### Warning

Your intuition around what’s slow and fast with pandas does not carry over. We will explore this more in the [Link to Come].

To illustrate how you can use Dask DataFrame, we’ll re-work the wordcount example from the previous section to use Dask’s DataFrame. As with Dask’s other collections, you can create Dask Dataframes from local collections, futures, or distributed files. Since you already made a crawler function, you can turn its output into a Dask bag using the `from_delayed` function in [???](#ch02.xhtml_make_bag_of_crawler) as we did before. Instead of using `map`, and `foldby`, you can use pandas APIs like `explode` and `value_counts` as shown in [???](#ch02.xhtml_wc_dataframe).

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

Now that you’ve got Dask working on your local machine, if you want, you can jump on over to [Link to Come] and look at the different deployment mechanisms. For the most part, you can run the examples in local mode, albeit sometimes a little slower or smaller scale. However, the next chapter will look at the core concepts of Dask, and one of them will be easier to experiment with on a cluster.

^([1](#ch02.xhtml_idm45388143451136-marker)) There are downsides to deploying your Dask application in this way, as discussed in [Link to Come], but it can be an excellent debugging technique.

^([2](#ch02.xhtml_idm45388135688704-marker)) When I run this on a cluster I get worse performance as there is overhead to distributing a task to a remote computer compared to the small delay.

^([3](#ch02.xhtml_idm45388135525552-marker)) If you are coming from Apache Spark, this is very different as only the driver/head node can launch tasks.

# About the Author

**Holden Karau** is a queer transgender Canadian, Apache Spark committer, Apache Software Foundation member, and an active open source contributor. As a software engineer, she’s worked on a variety of distributed computing, search, and classification problems at Apple, Google, IBM, Alpine, Databricks, Foursquare, and Amazon. She graduated from the University of Waterloo with a bachelor of mathematics in computer science. Outside of software, she enjoys playing with fire, welding, riding scooters, eating poutine, and dancing.