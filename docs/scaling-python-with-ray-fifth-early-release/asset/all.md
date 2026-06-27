![](Images/cover.png)

![](Images/cover.png)

# Scaling Python with Ray

by Holden Karau and Boris Lublinsky

Copyright © 2023 Holden Karau and Boris Lublinsky. All rights reserved.

Printed in the United States of America.

Published by O’Reilly Media, Inc., 1005 Gravenstein Highway North, Sebastopol, CA 95472.

O’Reilly books may be purchased for educational, business, or sales promotional use. Online editions are also available for most titles ([*http://oreilly.com*](http://oreilly.com)). For more information, contact our corporate/institutional sales department: 800-998-9938 or *corporate@oreilly.com*.

*   Acquisitions Editor: Jessica Haberman
*   Development Editor: Virginia Wilson
*   Production Editor: Gregory Hyman
*   Interior Designer: David Futato
*   Cover Designer: Karen Montgomery
*   Illustrator: Kate Dullea

*   June 2023: First Edition

# Revision History for the Early Release

*   2022-02-03: First Release
*   2022-03-25: Second Release
*   2022-05-09: Third Release
*   2022-06-21: Fourth Release
*   2022-08-02: Fifth Release

See [http://oreilly.com/catalog/errata.csp?isbn=9781098118808](http://oreilly.com/catalog/errata.csp?isbn=9781098118808) for release details.

The O’Reilly logo is a registered trademark of O’Reilly Media, Inc. *Scaling Python with Ray*, the cover image, and related trade dress are trademarks of O’Reilly Media, Inc.

The views expressed in this work are those of the authors, and do not represent the publisher’s views. While the publisher and the authors have used good faith efforts to ensure that the information and instructions contained in this work are accurate, the publisher and the authors disclaim all responsibility for errors or omissions, including without limitation responsibility for damages resulting from the use of or reliance on this work. Use of the information and instructions contained in this work is at your own risk. If any code samples or other technology this work contains or describes is subject to open source licenses or the intellectual property rights of others, it is your responsibility to ensure that your use thereof complies with such licenses and/or rights.

978-1-098-11880-8

# Preface

We wrote this book for developers and data scientists looking to build and scale applications in Python without becoming systems administrators. We expect this book to be most beneficial for individuals and teams dealing with the growing complexity and scale of problems moving from single-threaded solutions to multi-threaded, all the way to distributed computing.

While you can use Ray from Java, this book is in Python, and we assume a general familiarity with the Python ecosystem. If you are not familiar with Python, some excellent O’Reilly titles include Learning Python and Python for Data Analysis.

Serverless is a bit of a buzzword, and despite its name, it does contain servers, but the idea is you don’t have to worry about the servers. For many developers and data scientists, the promise of having things magically scale without worrying about the servers’ details is quite appealing. On the other hand, if you enjoy getting into the nitty-gritty of your servers, deployment mechanisms, load-balancers, etc., this is probably not the book for you — but hopefully, you recommend this to your users.

# Acknowledgments

This book would not exist if not for the communities it is built on. Thank you to the Ray/Berkeley community and the PyData community. Thank you for your contributions and guidance to all the early readers and reviewers. These reviewers include Dean Wampler, Jonathan Dinu, Adam Breindel, Bill Chambers, Trevor Grant, Ruben Berenguel, Michael Behrendt, Vini Jaiswal, and many more. A special thanks to Ann Spencer for reviewing the early proposals of what eventually became this and Scaling Python with Dask. Any remaining mistakes are the authors’ fault, sometimes against the advice of our reviewers.

Holden would also like to thank her wife and partners for putting up with her long in-the-bath-tub writing sessions. A special thank you to Timbit for guarding the house and generally giving me a reason to get out of bed (albeit often a bit too early for my taste).

![timbit](Images/timbit.png)

# A note on responsibility

As the saying goes, with great power comes great responsibility. Ray, and tools like it, enable you to build more complex systems handling more data and users. It’s important not to get too excited and carried away solving problems because they are fun, and stop to ask yourself what the impact of your decisions will be. You don’t have to search very hard to find stories of well-meaning engineers and data scientists accidentally building models or tools that caused devastating impacts, like the new VA payment system breaking, to hiring algorithms that discriminate based on gender. We ask that you use your newfound powers keeping this in mind, for one never wants to end up in a textbook for the wrong reasons.

# License

Once published in print and excluding O’Reilly’s distinctive design elements (i.e. cover art, design format, “look and feel”) or O’Reilly’s trademarks, service marks, and trade names, this book is available under a Creative Commons Attribution-Noncommercial-NoDerivatives 4.0 International Public License. We thank O’Reilly for allowing us to make this book available under a creative commons license. We hope that you will choose to support this book (and the authors) by purchasing several copies of this book with your corporate expense account (it makes an excellent gift for whichever holiday season is coming up next).

# Code Examples

The [Scaling Python ML Github](https://github.com/scalingpythonml/scalingpythonml) contains most of the examples for this book. The examples in this book are in the “ray” directory, with some parts (namely Dask on Ray) being found in the “dask” directory and Spark on Ray in the “spark” directory.

This book is here to help you get your job done. In general, if an example code is offered with this book, you may use it in your programs and documentation. You do not need to contact us for permission unless you’re reproducing a significant portion of the code. For example, writing a program that uses several chunks of code from this book does not require permission. Selling or distributing a CD-ROM of examples from O’Reilly books does require permission. Answering a question by citing this book and quoting example code does not require permission. The code is also available under an Apache 2 License. Incorporating a significant amount of example code from this book into your product’s documentation may require permission.

We appreciate, but do not require attribution. An attribution usually includes the title, author, publisher, and ISBN. For example: “*Scaling Python with Ray* (O’Reilly). Copyright 2022, ISBNGOHERE.”

If you feel your use of code examples falls outside fair use or the permission given above, feel free to contact us at [*permissions@oreilly.com*](mailto:permissions@oreilly.com).

# Chapter 1\. What Is Ray?

Ray is primarily a Python tool^([1](#ch01.xhtml_idm45991302313648)) for “Fast and Simple Distributed Computing.” The same lab^([2](#ch01.xhtml_idm45991302312928)) at University of California Berkeley that created the initial software that eventually became Apache Spark also created the first version of Ray. The researchers from that lab have started a company, Anyscale, to continue developing and offer products and services around Ray. The goal of Ray is to solve a wider variety of problems than its ancestors, supporting various scalable programing models that range from actors to machine learning to data parallelism. Its remote function and actor models make it a truly general purpose development environment instead of “big data” only.

Ray automatically scales compute resources as needed, allowing you to focus on your code instead of managing servers. Ray can manage and scale cloud resources directly on its own (using `ray up`) or by using a cluster manager like Kubernetes. In addition to traditional horizontal scaling (e.g., adding more machines) Ray can schedule tasks to take advantage of different machine sizes and accelerators like GPUs.

Since the introduction of AWS Lambda, interest in serverless computing—a cloud computing model in which the cloud provider allocates machine resources on demand, taking care of the servers on behalf of their customers—has exploded. Ray [provides](https://www.anyscale.com/blog/the-ideal-foundation-for-a-general-purpose-serverless-platform) a great foundation for general purpose serverless platform by providing the following features:

*   It hides servers. Ray autoscaling transparently manages servers based on the application requirements.

*   By providing an actors programming model, Ray implements not only stateless (typical for the majority of serverless implementations) but also a stateful programming model.

*   Ray allows you to specify resources, including hardware accelerators required for the execution of your serverless functions.

*   Ray supports direct communications between your tasks thus providing support not only for simple functions but also complex distributed applications.

Ray provides a wealth of libraries that are implemented leveraging its serverless capabilities, thus simplifying the creation of applications fully leveraging its capabilities. Normally, you would need different tools for everything from data processing, to workflow management. By using a single tool for a larger portion of your application you simplify not only development but also your operation management.

In this chapter, we’ll look at where Ray fits in the ecosystem and help you decide if it’s a good fit for your project.

# Why Do You Need It?

We often need something like Ray when our problems get too big to handle in a single process, covering from multicore to multicomputer. If you find yourself wondering how you can handle the next month’s growth in users, data, or complexity, our hope is you will take a look at Ray. Ray exists because scaling software is hard, and it tends to be the kind of problem that gets harder rather than simpler with time.

Not only can Ray scale to multiple computers, it also scales without you having to directly manage servers. Leslie Lamport has said, “A distributed system is one in which the failure of a computer you didn’t even know existed can render your own computer unusable.” While this kind of failure is still possible, Ray is able to automatically recover from many types of failures.

Ray runs cleanly on your laptop as well as at scale with the same APIs. This provides a very simple starting option for using Ray, that does not require you to go to the cloud to start experimenting with Ray. Once you feel comfortable with the APIs and application structure, you can simply move your code to the cloud for better scalability without the need to modify your code. This fills the needs that exist between a distributed system and a single-threaded application. Ray is able to manage multiple threads and GPUs with the same abstractions it uses for distributed computing.

# Where Can You Run Ray?

Ray can be deployed in a variety of environments ranging from your laptop to the cloud, to cluster managers like Kubernetes or Yarn, to six raspberry pis hidden under your desk.^([3](#ch01.xhtml_idm45991302856352)) In local mode, getting started can be as simple as a `pip install` and a call to `ray.init()`.^([4](#ch01.xhtml_idm45991302854832))

`ray up`, which is included as part of Ray, allows you to create clusters and it will:

*   Provision a new instance/machine (if running on the cloud^([6](#ch01.xhtml_idm45991303017440)) or cluster manager) using the provider’s SDK or accessing machines, if running directly on physical machines

*   Execute shell commands to set up Ray with the desired options

*   Run any custom, user defined setup commands, for example, setting environment variables and installing packages

*   Initialize the Ray cluster

*   Deploy an autoscaler if required

In addition to `ray up`, if running on kubernetes you can use Ray kubernetes operator. Although `ray up` or the kubernetes operator are the preferred ways of Ray cluster creation, if you have a set of existing machines (either physical or VMs) you can set up the Ray cluster manually.

Regardless of which deployment approach you take, the same Ray code should work everywhere.^([7](#ch01.xhtml_idm45991302931952)) We’ll look more at running Ray in local mode in the next chapter, and if you want to scale even more we’ll cover deploying to the cloud and resource managers in [Link to Come].

# Running Your Code with Ray

Ray is more than just a library you import; it is also a cluster management tool. In addition to importing the library you need to “connect” to a Ray cluster. You have three options for how to connect your code to a Ray cluster:

Calling `ray.init()` with no arguments

This launches an embedded, single-node Ray instance that is immediately available to the application.

Using the [Ray client `ray.init("ray://<head_node_host>:10001")`](https://docs.ray.io/en/latest/cluster/ray-client.html) to connect to a Ray cluster

By default, each Ray cluster launches with a Ray client server running on the head node that can receive remote client connections. Note however that when the client is located remotely, some operations run directly from the client may be slower due to WAN latencies. Ray is not resilient to network failures between the head node and the client.

Using the Ray command-line API

You can use the `ray submit` command to execute Python scripts on clusters. This will copy the designated file onto the head node cluster and execute it with the given arguments. Note that if you are passing the parameters, your code should use the Python `sys` module that provides access to any command-line arguments via the `sys.argv`. This removes the potential networking point of failure when using the ray client.

# Where Does It Fit in the Ecosystem?

Ray sits at a unique intersection of problem spaces. The first problem that Ray solves is that of scaling your Python code by managing resources, be it servers, threads, or GPUs. Ray’s core building blocks are a scheduler, distributed data storage, and actor system. The scheduler that Ray uses is general purpose enough to exist in the space of workflow scheduling, not just with “traditional” problems of scale. Ray’s actor system gives you a simple way of handling resilient distributed execution state.^([8](#ch01.xhtml_idm45991302923968)) In addition to the scalable building blocks, Ray has higher-level libraries such as Serve, Data, Tune, RLlib, Train and Workflows that exist in the machine learning problem space. These are designed to be used by folks with more of a data science background than necessarily a distributed systems background.

Overall Ray ecosystem is presented in [Figure 1-1](#ch01.xhtml_fig_ray_ecosystem).

![ch01 image01](Images/ch01_image01.png)

###### Figure 1-1\. The Ray ecosystem

Let’s take a look at some of the different problem spaces and see how Ray fits in and compares with existing tools.

[Table 1-1](#ch01.xhtml_table_comparing_ray) compares Ray to several related system categories.

Table 1-1\. Comparing Ray to related systems

| Cluster orchestrators | Cluster orchestrators, like [Kubernetes](https://docs.ray.io/en/latest/cluster/kubernetes.html), [SLURM](https://docs.ray.io/en/latest/cluster/slurm.html), and YARN, schedule containers. Ray can leverage these for allocating cluster nodes. |
| Parallelization frameworks | Compared to Python parallelization frameworks such as [multiprocessing](https://docs.python.org/3/library/multiprocessing.html) or [Celery](https://github.com/celery/celery), Ray offers a more general, higher-performance API. In addition Ray’s distributed objects support data sharing across parallel executors. |
| Data processing frameworks | Ray’s lower-level APIs are more flexible and better suited for a “distributed glue” framework than existing data processing frameworks such as [Spark](https://spark.apache.org), [MARS](https://github.com/mars-project/mars), or [Dask](https://dask.org). Although Ray has no inherent understanding of data schemas, relational tables, or streaming dataflow, it supports running many of these data processing frameworks, for example, [Modin](https://github.com/modin-project/modin), [Dask-on-Ray](https://docs.ray.io/en/latest/data/dask-on-ray.html), [MARS-on-Ray](https://docs.ray.io/en/latest/data/mars-on-ray.html), and [RayDP (Spark on Ray)](https://docs.ray.io/en/latest/data/raydp.html). |
| Actor frameworks | Unlike specialized actor frameworks such as [Erlang](https://www.erlang.org), [Akka](https://akka.io), and [Orleans](https://dotnet.github.io/orleans), Ray integrates Actor framework directly into programming languages. In addition Ray’s distributed objects support data sharing across actors. |
| Workflows | When most people talk about workflows they talk about UI or script-driven low code development. While this approach might be very useful for non-technical users, they frequently bring more pain than value to software engineers. Ray uses programmatic workflow implementation (compare to [Cadence](https://cadenceworkflow.io)). Implementation combines the flexibility of Ray’s dynamic task graphs with strong durability guarantees. It offers sub-second overheads for task launch and supports workflows with hundreds of thousands of steps. It also takes advantage of the Ray object store to pass distributed datasets between steps. |
| HPC Systems | Unlike Ray, which exposes tasks and actors APIs, a majority of HPC systems expose lower-level messaging APIs, providing a greater application flexibility. Additionally many of the HPC implementations offer optimized collective communications primitives. Ray provides a [Collection Communications](https://docs.ray.io/en/master/ray-collective.html) library that implements many of these functionalities. |

## “Big” Data / Scalable Dataframes

Ray offers a few different APIs for scalable dataframes, a cornerstone of the big data ecosystem. Ray builds on top of the Apache Arrow project to provide a (limited) distributed Dataframe API called `ray.data.Dataset`. This is largely intended for the simplest of transformations and reading from cloud or distributed storage. Beyond that, Ray also provides support for a more pandas-like experience through DaskOnRay, which leverages the Dask interface on top of Ray.

###### Warning

In addition to the libraries above, you may find references to Mars on Ray or Ray’s (deprecated) built-in pandas support. These libraries do not support distributed mode, so they can limit your scalability.

This is a rapidly evolving area and something to keep your eye on in the future.

## Machine Learning

Ray has multiple machine learning libraries, and for the most part, they serve to delegate much of the fancy parts to existing tools like PyTorch, Scikit-Learn, and Tensorflow while using Ray’s distributed computing facilities to scale. Ray Tune implements hyper-parameter tuning, using Ray’s ability to train many local Python-based models in parallel across a distributed set of machines. Ray Train implements distributed training with PyTorch or Tensorflow. Ray’s RLlib interface offers reinforcement learning with a number of core algorithms.

Part of what allows Ray to stand out from pure data-parallel systems for machine learning is its actor model, which allows easier tracking of “state”-like parameters and inter-worker communication. You can use this to implement your own custom algorithms that are not a part of Ray core.

## Workflow Scheduling

Workflow scheduling is one of these areas which, at first glance, can seem really simple. It’s “just” a graph of work that needs to be done. However, all programs can be expressed as “just” a graph of work that needs to be done. New in 2.0, Ray has a workflow library to simplify expressing both traditional business logic workflows and large-scale (e.g. ML training) workflows.

Ray is unique in workflow scheduling because it allows tasks to schedule other tasks without having to call back to a central node. This allows for greater flexibility and throughput.

If you find Ray’s workflow engine too low-level, you can use Ray to run Apache Airflow. Airflow is one of the more popular workflow scheduling engines in the big data space. The [Ray Airflow Provider](https://github.com/anyscale/airflow-provider-ray) lets you use your Ray cluster as a worker pool for Airflow.

## Streaming

Streaming is generally considered to be processing “real-time-ish” data, or data “as-it-arrives-ish.” Streaming adds another layer of complexity, especially the closer to real-time you try to get, as not all of your data will always arrive in order or on time. Ray offers some standard streaming primitives and can use Kafka as a streaming data source and sink. Ray uses its actor model APIs to interact with streaming data.

Ray streaming, like many streaming systems bolted on batch systems, has some interesting quirks. Ray streaming, notably, implements more of its logic in Java, unlike the rest of Ray. This can make debugging streaming applications more challenging than other components in Ray.

## Interactive

Not all “real-time-ish” applications are necessarily “streaming” applications. A common example of this is when you are interactively exploring a dataset. Similarly, interacting with user input (e.g., serving models) can be considered interactive rather than batch, but it is handled separately from the streaming libraries with “Ray Serve.”

# What Ray Is *Not*

While Ray is a general-purpose distributed system, it’s important to note there are some things Ray is not (although of course, you could make it be, but you may not want to):

*   SQL / analytics engine

*   Data storage system

*   Suitable for running nuclear reactors

*   Fully language independent

In all of these cases Ray can be used to do a bit of them, but you’re likely better of using more specialized tooling. For example, while Ray does have a key/value store, it isn’t designed to survive the loss of the leader node. This doesn’t mean that if you find yourself working on a problem that needs a bit of SQL, or some non-Python libraries, Ray cannot meet your needs—just you may need to bring in additional tools.

# Conclusion

Ray has the potential to greatly simplify your development and operational overhead for medium-to-large scale problems. It achieves this by offering a unified API across a variety of traditionally separate problems while providing serverless scalability. If you have problems spanning the domains that Ray serves, or just are tired of the operational overhead of managing your own clusters, we hope you’ll join us on the adventure of learning Ray. In the next chapter, we’ll show you how to get Ray installed in local mode on your machine, and will look at a few different hello-worlds from some of the ecosystems that Ray supports (actors, big-data, etc.).

^([1](#ch01.xhtml_idm45991302313648-marker)) You can also use Ray from Java. Like many Python applications, under the hood there is a lot C++ and some Fortran. Ray streaming also has some Java components.

^([2](#ch01.xhtml_idm45991302312928-marker)) Not exactly the same, but the subsequent iteration of. Its name is the [RISE Lab](https://rise.cs.berkeley.edu).

^([3](#ch01.xhtml_idm45991302856352-marker)) ARM support, including for PIs and native M1s, requires manual building for now.

^([4](#ch01.xhtml_idm45991302854832-marker)) Much of modern ray will automatically initialize a context if one is not present, allowing you to skip even this part.

^([5](#ch01.xhtml_idm45991299733360-marker)) Unfortunately a head node is also a single point of failure. If you lose a head node, you will use the cluster and need to recreate it. Moreover if you lose a head node, existing worker nodes can become orphans and will have to be removed “manually.”

^([6](#ch01.xhtml_idm45991303017440-marker)) Ray currently supports AWS, Azure, and GCP.

^([7](#ch01.xhtml_idm45991302931952-marker)) With large variances in speed. This can get more complicated when you need specific libraries or hardware for code, for example.

^([8](#ch01.xhtml_idm45991302923968-marker)) For those of you familiar, this is in the space of “reactive systems.”

# Chapter 2\. Getting Started with Ray (Locally)

As we’ve discussed, Ray is useful for managing resources from a single computer up to a cluster. It is simpler to get started with a local installation, which leverages the parallelism of multi-core/multi-CPU. Even when deploying to a cluster you’ll want to have Ray installed locally for development. Once you’ve got Ray installed, we’ll show you how to make and call your first asynchronous parallelized function and store state in an actor.

###### Tip

If you are in a hurry, you can also use [gitpod on the example repo](https://gitpod.io/#https://github.com/scalingpythonml/scalingpythonml) to get a web environment with the examples, or check out Anyscales managed Ray.

# Installing

Installing Ray, even on a single machine, can range from relatively straightforward to fairly complicated. Ray publishes wheels to PyPi following a normal release cadence as well as nightly releases. These wheels are currently only available for x86 users, so ARM users will mostly need to build Ray from source.^([1](#ch02.xhtml_idm45991301482448))

## Installing (for x86 and Mac ARM)

Most users can run `pip install -U ray` to install Ray from PyPi automatically. When you go to distribute your computation on multiple machines it’s often easier to have been working in a conda environment so you can match Python versions with your cluster and know your package dependencies. The commands in [Example 2-1](#ch02.xhtml_ex_ray_conda) set up a fresh conda environment with Python and install Ray with some minimal dependencies.

##### Example 2-1\.

```
conda create -n ray python=3.7  mamba -y
conda activate ray
# In a conda env this won't be auto-installed with ray so add them
pip install jinja2 python-dateutil cloudpickle packaging pygments \
    psutil nbconvert ray
```

For those running on systems without pre-built wheels, installing from source is possible but a little slow. See [Link to Come].

# Hello Worlds

Now that you have Ray installed, it’s time to learn about some of the Ray APIs. We’ll cover these APIs in more detail later, so don’t get too hung up on the details for now.

## Ray Remote (Task/Futures) Hello World

One of the core building blocks of Ray is that of “remote” functions/futures. The term “remote” here refers to remote to our main process, and can be on the same or a different machine.

To understand this better, you can write a function that returns where it is running. Ray distributes work between multiple processes and, when in distributed mode, multiple hosts. A local (non-ray) version of this function is shown in [Example 2-2](#ch02.xhtml_ex_local_fun).

##### Example 2-2\.

```
def hi():
    import os
    import socket
    return f"Running on {socket.gethostname()} in pid {os.getpid()}"
```

You can use the `ray.remote` decorator to create a remote function. Calling remote functions is a bit different and is done by calling `.remote` on the function. Ray will immediately return a future when you call a remote function instead of blocking for the result. You can use `ray.get` to get the values returned in those futures. To convert [Example 2-2](#ch02.xhtml_ex_local_fun) to a remote function, all you need to do is use the `ray.remote` decorator, as shown in [Example 2-3](#ch02.xhtml_ex_remote_fun).

##### Example 2-3\.

```
@ray.remote
def remote_hi():
    import os
    import socket
    return f"Running on {socket.gethostname()} in pid {os.getpid()}"
future = remote_hi.remote()
ray.get(future)
```

When you run these two examples, you’ll see that the first is executed in the same process, and that Ray schedules the second one in another process. When we run the two examples we get “Running on jupyter-holdenk in pid 33” and “Running on jupyter-holdenk in pid 173”, respectively.

### Sleepy task

While artificial, an easy way to understand how remote futures can help is by making an intentionally slow function, in our case `slow_task`, and having Python compute in regular function calls and Ray remote calls.

##### Example 2-4\.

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

When you run the code in [Example 2-4](#ch02.xhtml_sleepy_task), you’ll see that by using Ray remote functions your code is able to execute multiple remote functions at the same time. While you can do this without ray by using `multiprocessing`, Ray handles all of the details for you and can also eventually scale up to multiple machines.

### Nested and chained tasks

Ray is notable in the distributed processing world for allowing nested and chained tasks. Launching more tasks inside of other tasks can make certain kinds of recursive algorithms easier to implement. One of the more straightforward examples using nested tasks is a web crawler. In the web crawler, each page we visit can launch multiple additional visits to the links on that page, as shown in [Example 2-5](#ch02.xhtml_mini_crawl_task).

##### Example 2-5\.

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

Many other systems require that all tasks launch on a central coordinator node. Even those that support launching tasks in a nested fashion still usually depend on a central scheduler.

## Data Hello World

Ray has a somewhat limited dataset API for working with structured data. Apache Arrow powers Ray’s Data API. Arrow is a column-oriented, language-independent format with some popular operations. Many popular tools support Arrow, allowing easy transfer between them (such as Spark, Ray, Dask, Tensorflow, etc.)

Ray only recently added keyed aggregations on datasets with version 1.9\. The most popular distributed data example is word count, which requires aggregates. Instead of using these, we can perform embarrassingly parallel tasks, such as map transformations, as shown, by constructing a dataset of web pages shown in [Example 2-6](#ch02.xhtml_ds_hello).

##### Example 2-6\. Construct dataset of web pages

```
# Create a Dataset of URLS objects. We could also load this from a text file with ray.data.read_text()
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

Ray 1.9 added `GroupedDataset` for supporting different kinds of aggregations. By calling `groupby` with either a column name or a function that returns a key, you get a `GroupedDataset`. GroupedDataset’s have built in support for `count`, `max`, `min`, and other common aggregations. You can use GroupedDatasets to extend [Example 2-6](#ch02.xhtml_ds_hello) into a wordcount example as shown in [Example 2-7](#ch02.xhtml_ds_wc).

##### Example 2-7\. Construct dataset of web pages

```
words = pages.flat_map(lambda x: x.split(" ")).map(lambda w: (w, 1))
grouped_words = words.groupby(lambda wc: wc[0])
```

When you need to go beyond the built-in operations, Ray supports custom aggregations provided you implement its interface. We will cover more on Datasets, including aggregate functions, in [Link to Come].

###### Note

Ray uses blocking evaluation for its Dataset API. This means that when you call a function on a Ray dataset, it will wait until it completes the result instead of returning a future. The rest of the Ray core API uses futures.

If you want a full-featured DataFrame API, you can convert your Ray dataset into Dask. [Link to Come] covers how you can use Dask for more complex operations. If you are interested in learning more about Dask, you should check out Holden’s book *Scaling Python with Dask*.

## Actor Hello World

One of the unique parts of Ray is its emphasis on actors. Actors give you tools to manage the execution state, which is one of the more challenging parts of scaling systems. Actors send and receive messages, updating their state in response. These messages can come from other actors, programs, or your “main” execution thread with the Ray client. For every actor, Ray starts a dedicated process. Each actor has a mailbox of messages waiting to be processed, and when you call an actor Ray adds a message to the corresponding mailbox. which allows Ray to serialize message processing, thus avoiding expensive distributed locks. Actors can return values in response to messages, so when you send a message to an actor, Ray immediately returns a future so you can fetch the value when done.

Ray actors are created and called similarly to remote functions, but using Python classes, which gives the actor a place to store state. You can see this in action by modifying the classic “Hello World” example to greet you in sequence, as shown in [Example 2-8](#ch02.xhtml_actor_hello_world).

##### Example 2-8\. Actor Hello World

```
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

This example is fairly basic; it lacks any fault tolerance or concurrency within each actor. We’ll explore those more in [Link to Come].

# Conclusion

In this chapter, you have installed Ray on your local machine and used many of its core APIs. For the most part, you can continue to run the examples we’ve picked for this book in local mode. Naturally, a local mode can limit your scale or take longer to run. In the next chapter, we’ll look at some of the core concepts behind Ray. One of the concepts (fault tolerance) will be easier to illustrate with a cluster or cloud. So if you have access to a cloud account or a cluster, now would be an excellent time to jump over to [Link to Come] and look at the different deployment options.

^([1](#ch02.xhtml_idm45991301482448-marker)) As ARM grows in popularity, Ray is more likely to add ARM wheels so this is hopefully temporary.

^([2](#ch02.xhtml_idm45991293032336-marker)) Actors are still more expensive than lock-free remote functions which can be scaled horizontally. For example, lots of workers calling the same actor to update model weights will still be slower than embarrassingly parallel operations.

# Chapter 3\. Ray Remote Functions

You often need some form of distributed or parallel computing when building modern applications at scale. Many Python developers’ introduction to parallel comping is through the [multiprocessing module](https://docs.python.org/3.7/library/multiprocessing.html). Multiprocessing is limited in its ability to handle the requirements of modern applications. These requirements include the following:

*   Running the same code on multiple cores or machines

*   Tooling to handle machine and processing failures

*   Efficiently handling large parameters

*   Easily passing information between processes

Unlike multiprocessing, Ray’s remote functions satisfy the above requirements. It’s important to note that “remote” doesn’t necessarily refer to a separate computer despite its name - - it could be running on the same machine. What Ray does provide is mapping function calls to the right process on your behalf - Ray takes over distributing calls to that function instead of running in the same process. When calling remote functions, you are effectively running asynchronously^([1](#ch03.xhtml_idm45991292895392)) on multiple cores or different machines, without having to concern yourself with how or where.

In this chapter, you will learn how to create remote functions, wait for their completion, and fetch results. Once you’ve got the basics down, you will learn to compose remote functions together to create more complex operations. Before you go too far, let’s start with understanding some of what we glossed over in the previous chapter.

# Understanding Essentials of Ray Remote Functions

In the previous chapter, you learned how to create a basic Ray remote function ([Example 2-4](#ch02.xhtml_sleepy_task)).

When you call a remote function, it immediately returns an ObjectRef (a future), which is a reference to a remote object. Ray creates and executes a task itself in the background on a separate worker process and writes the result when finished into the original reference. You can then call `ray.get` on the ObjectRef to obtain the value. Note that `ray.get` is a blocking method waiting for task execution completion before returning the result.

Some details in [Example 2-4](#ch02.xhtml_sleepy_task) from the previous chapter are worth understanding. The example converts the iterator from a `iterator` to a `list` before passing it to `ray.get`. You need to do this when calling `ray.get` takes in a list of futures or an individual future.^([2](#ch03.xhtml_idm45991292883168)) `ray.get` waits until it has all of the objects so that it can return the list in order.

###### Tip

As with regular ray remote functions, it’s important to think about the amount of work done inside each remote invocation. For example, using `ray.remote` to compute factorials recursively will be slower than doing it locally since the work inside each function is small even though the overall work can be large. The exact amount depends on how busy your cluster is, but as a general rule anything that is executed in under a few seconds without any special resources is not worth scheduling remotely.

In our examples so far, using `ray.get` was fine because the futures all had the same execution time. If the execution times are different, such as training, a model on different-sized batches of data, and you don’t need all of the results at the same time, this can be quite wasteful. Instead of directly calling `ray.get`, you should use `ray.wait`, which returns the requested number of futures that have already been completed. To see the performance difference, you will need to modify your remote function to have a variable sleep time, as in [Example 3-1](#ch03.xhtml_variable_sleep_task).

##### Example 3-1\. Remote function with different execution times

```
@ray.remote
def remote_task(x):
    time.sleep(x)
    return x
```

As you may recall, the example remote function sleeps based on the input argument. Since the range is ascending in order, calling the remote function on it will result in futures that are complete in order. To ensure that the futures won’t complete in order you will need to modify the list, one way you can do this is by calling `things.sort(reverse=True)` prior to mapping your remote function over things.

To see the difference between using `ray.get` and `ray.wait`, you can write a function that collects the values from your futures with some time delay on each object to simulate business logic.

The first option, not using `ray.wait`, is a bit simpler and cleaner to read, as shown in [Example 3-2](#ch03.xhtml_get_only), but is not recommended for production use.

##### Example 3-2\. Ray get without the wait

```
# Process in order
def in_order():
    # Make the futures
    futures = list(map(lambda x: remote_task.remote(x), things))
    values = ray.get(futures)
    for v in values:
        print(f" Completed {v}")
        time.sleep(1) # Business logic goes here
```

The second option is a bit more complex, as shown in [Example 3-3](#ch03.xhtml_as_available). This works by calling `ray.wait` to find the next available future and iterating until all of the futures have been completed. `ray.wait` returns two lists, one of the object references for completed tasks (of the size requested, which defaults to one) and another list of the rest of the object references.

##### Example 3-3\. Using ray wait

```
# Process as results become available
def as_available():
    # Make the futures
    futures = list(map(lambda x: remote_task.remote(x), things))
    # While we still have pending futures
    while len(futures) > 0:
        ready_futures, rest_futures = ray.wait(futures)
        print(f"Ready {len(ready_futures)} rest {len(rest_futures)}")
        for id in ready_futures:
            print(f'completed value {id}, result {ray.get(id)}')
            time.sleep(1) # Business logic goes here
        # We just need to wait on the ones which are not yet available
        futures = rest_futures
```

Running these functions side by side with `timeit.time`, you can see the difference in performance. It’s important to note that this performance improvement depends on how long the non-parallelized business logic (the logic in the loop) takes. If you’re just summing the results, using `ray.get` directly could be OK, but if you’re doing something more complex, you should use `ray.wait`. When we run this, we see roughly a 2x performance improvement with `ray.wait`. You can try varying the sleep times and see how it works out.

You may wish to specify one of the few optional parameters to `ray.wait`:

`num_returns`

The number of ObjectRefs for Ray to wait for completion before returning. You should set `num_returns` to less than or equal to the length of the input list of `ObjectRefs`; otherwise, the function throws an exception.^([4](#ch03.xhtml_idm45991292639104)) The default value is 1.

`timeout`

The maximum amount of time in seconds to wait before returning. This defaults to -1 (which is treated as infinite).

`fetch_local`

You can disable fetching of results by setting this to `false` if you are only interested in ensuring the futures are completed.

###### Tip

The timeout parameter is extremely important in both `ray.get()` and `ray.wait()`. If this parameter is not specified and one of your remote functions misbehaves (i.e., never completes), then `ray.get()`/`ray.wait()` will never return, and your program will block forever.^([5](#ch03.xhtml_idm45991292581152)) As a result, for any production code, we recommend that you use the timeout parameter in both to avoid deadlocks.

Ray’s `get` and `wait` functions handle timeouts slightly differently. Ray doesn’t raise an exception on `ray.wait` when a timeout occurs; instead, it simply returns fewer ready futures than `num_returns`. However, if `ray.get` encounters a timeout, Ray will raise a `GetTimeoutError`. Note that the return of the wait/get function does not mean that your remote function will be terminated; it will still run in the dedicated process. You can explicitly terminate your future (as we will explain) if you want to release the resources.

###### Tip

Since `ray.wait` can return results in any order it’s essential to not depend on the order of the results. If you need to do different processing with different records (e.g., test a mix of group A and group B), you should encode this in the result (often with types).

If you have a task that does not finish in a reasonable time (e.g., a straggler), you can cancel the task using `ray.cancel` with the same `ObjectRef` used to `wait`/`get`. You can modify the previous `ray.wait` example to add a timeout and cancel any “bad” tasks, resulting in something like [Example 3-4](#ch03.xhtml_handle_bad_futures).

##### Example 3-4\. Ray wait with a timeout plus cancel

```
futures = list(map(lambda x: remote_task.remote(x), [1, threading.TIMEOUT_MAX]))
# While we still have pending futures
while len(futures) > 0:
    # In practice 10 seconds is too short for most cases.
    ready_futures, rest_futures = ray.wait(futures, timeout=10, num_returns=1)
    # If we get back anything less than num_returns
    if len(ready_futures) < 1:
        print(f"Timed out on {rest_futures}")
        # You don't _have to cancel_ but if you've your task is using a lot of resources
        ray.cancel(*rest_futures)
        # You should break since you exceeded your timeout
        break
    for id in ready_futures:
        print(f'completed value {id}, result {ray.get(id)}')
        futures = rest_futures
```

###### Warning

Canceling a task should not be part of your normal program flow. If you find yourself having to kill tasks frequently, you should investigate what’s going on. Any subsequent calls to wait or get for a canceled task are unspecified and could raise an exception or return incorrect results.

Another minor point that we skipped in the previous chapter is that while the examples so far return only a single value. Ray remote functions can return multiple values, as with regular Python functions.

Fault tolerance is an important consideration for those running in a distributed environment. If the worker executing the task dies unexpectedly,^([6](#ch03.xhtml_idm45991292510416)) Ray will rerun the task (after a delay) until either the task succeeds or the maximum number of retries is exceeded. We cover fault tolerance more in [Link to Come].

# Composition of Remote Ray Functions

You can make your remote functions even more powerful by composing them. The two most common methods of composition with remote functions in Ray are pipelining and nested parallelism. You can compose your functions with nested parallelism to express recursive functions. Ray also allows you to express sequential dependencies without having to block/collect the result in the driver, known as “pipelining.”

You can build a pipelined function by using ObjectRefs from an earlier `ray.remote` as parameters for a new remote function call. Ray will automatically fetch the ObjectRefs and pass the underlying objects to your function. This approach allows for easy coordination between the function invocations. Additionally, such an approach minimizes data transfer—the result will be sent directly to the node where execution of the second remote function is executed. A simple example of such sequential calculation is presented below [Example 3-5](#ch03.xhtml_ray_remote_seq).

##### Example 3-5\. Ray pipelining/sequential remote execution with tasks dependency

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

This code defines two remote functions and then starts three instances of the first one. ObjectRefs for all three instances are then used as an input for the second function. In this case, Ray will wait for all three instances to complete before starting to execute sum_values. You can use this approach not only for passing data but also for expressing basic workflow style dependencies. There is no restriction on the number of ObjectRef’s you can pass, and you can also pass “normal” Python objects at the same time.

You *cannot* use Python structures (for example, lists, dictionaries, or classes) containing `ObjectRef` instead of using `ObjectRef` directly. Ray only waits for and resolves `ObjectRef`s that are passed directly to a function. If you attempt to pass a structure, you will have to do your own `ray.wait` + `ray.get` inside of the function. [Example 3-6](#ch03.xhtml_broken_ray_remote_seq) shows a variation of code from [Example 3-5](#ch03.xhtml_ray_remote_seq) that does not work.

##### Example 3-6\. Broken sequential remote function execution with tasks dependency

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

[Example 3-6](#ch03.xhtml_broken_ray_remote_seq) has been modified from [Example 3-5](#ch03.xhtml_ray_remote_seq) to take a list of ObjectRefs as parameters instead of ObjectRefs themselves. Ray does not “look inside” any structure being passed in. As such, the function will be invoked immediately, and since types won’t match, the function will fail with an error *TypeError: unsupported operand type(s) for +: *int* and ‘ray._raylet.ObjectRef’*. You could fix this error by using `ray.wait` + `ray.get`, but this would still launch the function too early resulting in unnecessary blocking.

The other composition approach is nested parallelism where your remote function launches additional remote functions. This can be very useful in many cases, including recursive algorithms, combining hyperparameter tuning with parallel model training,^([7](#ch03.xhtml_idm45991292109856)) and more. Let’s take a look at two different ways you can implement nested parallelism, shown in [Example 3-7](#ch03.xhtml_nested_par).

##### Example 3-7\. Nested parallelism implementation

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

This code defines three different remote functions:

`generate_numbers`

A simple function that generates random numbers

`remote_objrefs`

Invokes several remote functions and returns resulting ObjectRefs

`remote_values`

Invokes several remote functions, waits for their completion, and returns the resulting values

As you can see from this example, nested parallelism allows for two different approaches. In the first case (`remote _objrefs`), you return all the `ObjectRefs` to the invoker of the aggregating function. In the first case, the invoking code is responsible for waiting for all the remote functions’ completion and processing the results. In the second case (`remote _values`), the aggregating function waits for all of the remote functions’ executions to complete and returns the actual execution results.

Returning all of the ObjectRefs allows for more flexibility with non-sequential consumption, as described back in `ray.await`, but it is not suitable for many recursive algorithms. With many recursive algorithms (e.g., quicksort, factorial, etc.) we have many levels of a combination step that need to be performed, requiring that the results be combined at each level of recursion.

# Ray Remote Best Practices

When you are using remote functions, keep in mind that you don’t want to make them too small. If the tasks are very small, using Ray can take longer than if you used Python without Ray. The reason for this is that every task invocation has a non-trivial overhead (e.g., scheduling, data passing, inter-process communication, updating the system state). To get the real advantage from the parallel execution, you need to make sure that this overhead is negligible compared to the execution time of the function itself.^([8](#ch03.xhtml_idm45991291844320))

As described in this chapter, one of the most powerful features of Ray remote is the ability to parallelize functions’ execution. Once you call the remote functions, the handle to the remote object (future) is returned immediately, and the invoker can continue execution either locally or with additional remote functions. If, at this point, you call `ray.get()`, your code will block waiting for a remote function to complete, and as a result you will have no parallelism. To ensure parallelization of your code you should invoke `ray.get()` only at the point when you absolutely need the data to continue the main thread of execution. Moreover, as described above, it is recommended to use `ray.wait` instead of `ray.get` directly. Additionally, if the result of one remote function is required for the execution of another remote function(s), consider using pipelining (described above) to leverage Ray’s task coordination.

When you submit your parameters to remote functions, Ray does not submit them directly to the remote function, but rather copies the parameters into object storage and then passes `ObjectRef` as a parameter. As a result, if you send the same parameter to multiple remote functions you are paying a (performance) penalty for storing the same data to the object storage several times. The larger the size of the data, the larger the penalty is. To avoid this, if you need to pass the same data to multiple remote functions, a better option is to first put the shared data in object storage and use the resulting `ObjectRef` as a parameter to the function. We illustrate how to do this in [“Ray Objects”](#ch05.xhtml_ray_objects).

As we will show in Chapter 5, remote function invocation is done by Raylet component. If you invoke a lot of remote functions from a single client, all these invocations are done by a single Raylet and as a result, it takes a certain time for a given Raylet to process these requests, which can cause a delay in starting all of the functions. A better approach, as described in [Ray design patterns](https://docs.ray.io/en/latest/ray-design-patterns/tree-of-tasks.html), is to use invocation tree—nested function invocation as described in the previous section. Basically, a client creates several remote functions, each of which, in turn, creates more remote functions and so on. In this approach, the invocations are spread across multiple Raylets, allowing scheduling to happen faster.

Every time you define a remote function using @ray.remote decorator Ray exports these definitions to all Ray workers, which takes time (especially if you have a lot of nodes). To reduce the number of function exports, a good practice is to define as many of the remote tasks on the top level outside of the loops and local functions using them.

# Bringing It Together with an Example

Machine learning models composed of other models, e.g., ensemble models, are well suited to evaluation with Ray. [Example 3-8](#ch03.xhtml_ensemble_example) shows what it looks like to use Ray’s function composition for a hypothetical spam model for web links.

##### Example 3-8\. Ensemble example

```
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

By using Ray instead of taking the summation of the time to evaluate all of the models, you instead only need to wait for the slowest model and all other models that finish faster are “free.” For example, if the models took equal lengths of time to run evaluating these models serially, without Ray, would take almost three times as long.

# Conclusion

In this chapter, you learned about a fundamental Ray feature—remote functions’ invocation and their usage for the creation of parallel asynchronous execution of Python across multiple cores and machines. You also learned multiple approaches for waiting for remote functions execution completion and how to use `ray.wait` to prevent deadlocks in your code. Finally, you have learned about remote functions composition and how you can use it for rudimentary execution control (mini workflows). You have also learned how to implement nested parallelism, where you can invoke several functions in parallel with each of these functions in turn, invoking more parallel functions. In the next chapter, you will learn how to manage the state in Ray using actors.

^([1](#ch03.xhtml_idm45991292895392-marker)) A fancy way of saying running multiple things at the same time without waiting on each other.

^([2](#ch03.xhtml_idm45991292883168-marker)) Ray does not “go inside” classes or structures to resolve futures, so if you have a list of lists of futures or a class containing a future, Ray will not resolve the “inner” future.

^([3](#ch03.xhtml_idm45991292877184-marker)) Less than 100 KiB by default.

^([4](#ch03.xhtml_idm45991292639104-marker)) Currently, if the list of ObjectRefs passed in is empty, Ray treats it as a special case, and returns immediately regardless of the value of `num_returns`.

^([5](#ch03.xhtml_idm45991292581152-marker)) If you’re working interactively, you can fix this with a SIGINT or the stop button in Jupyter.

^([6](#ch03.xhtml_idm45991292510416-marker)) Either because the process crashed or because the machine failed.

^([7](#ch03.xhtml_idm45991292109856-marker)) You can then train multiple models in parallel and train each of the models using data parallel gradient computations resulting in nested parallelism.

^([8](#ch03.xhtml_idm45991291844320-marker)) As an exercise you can remove sleep from function in [Example 2-4](#ch02.xhtml_sleepy_task) and you will see that execution of remote functions on Ray takes several times longer compared to regular functions invocation. Overhead is not constant, but rather depends on your network, size of the invocation parameters, etc. For example, if you have only small bits of data to transfer the overhead will be lower than if you are transferring say the entire text of wikipedia as a parameter.

# Chapter 4\. Remote Actors

In the previous chapter, you learned about Ray remote functions that are very useful for the parallel execution of stateless functions. But what if you need to maintain a state between invocations? Examples of such situations span from a simple counter to a neural network during training to a simulator environment. One option for maintaining a state in these situations is to return the state along with the result and pass it to the next call. Although technically this will work, this is not the best solution, due to a large amount of data that has to be passed around (especially as the size of the state starts to grow). Ray uses a concept called actors, which we will cover in this chapter, to manage the state.

###### Note

Much like Ray’s “remote” functions, all Ray Actors are “remote” actors, even when running on the same machine.

In a nutshell, an actor is a computer process with an address (handle). This means that it can also store things in memory - private to that process. Before delving into the details of how to implement and scale Ray actors, let’s first take a look at the concepts behind them. Actors come from the actor model design pattern. Understanding the actor model is key to effectively managing the state and concurrency.

# Understanding the Actor model

The [actor model](https://en.wikipedia.org/wiki/Actor_model) is a conceptual model to deal with concurrent computation and was introduced by Carl Hewitt in 1973\. The heart of this model is an actor - a universal primitive of concurrent computation with its state.

An actor has a simple [job](https://mattferderer.com/what-is-the-actor-model-and-when-should-you-use-it):

*   Store data

*   Receive messages from other actors

*   Pass messages to other actors

*   Create additional child actors

The data that an actor store is hidden from outside an actor and can be accessed/modified only by the actor itself. To change the actor’s state it is necessary to send messages to the actor that will modify the state. (Compare this to using method calls in object-oriented programming.) To ensure an actor’s state consistency, actors process one request at a time. This means that all actor method invocations are globally serialized for a given actor. To improve the throughput, people often create a pool of actors (assuming they can shard or replicate the actor’s state).

The actor model is a good fit for many distributed systems scenarios. Here are some typical use cases where usage of the Actor model can be advantageous:

*   You need to deal with a large distributed state that is hard to synchronize between invocations.

*   You want to work with single-threaded objects that do not require significant interaction from external components.

In both of these situations, you would implement the standalone parts of the work inside of an actor. You can put each piece of independent state inside of its own actor, and then any changes to the state come in through the actor. Most actor system implementations avoid concurrency issues by only using single-threaded actors.

Now that you know the general principles of the actor model, let’s take a closer look at Ray’s remote actors.

# Basic Ray Remote Actor

Ray implements remote actors as a stateful worker. When you create a new remote actor, Ray creates a new worker and schedules the actor’s methods on that worker.

A common example of an actor is a bank account. Let’s take a look at how you can implement an account using Ray remote actor. The creation of a Ray remote actor is as simple as decorating a Python class with the `@ray.remote` decorator ([Example 4-1](#ch04.xhtml_impl_ray_remote_actor)).

##### Example 4-1\. Implementing Ray remote actor

```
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

The Account actor class itself is fairly simple and has four methods:

Constructor

Creates an account, based on the starting and minimum balance. It also makes sure that the current balance is larger than the minimal one and throws an exception otherwise.

Balance

Returns the current balance of the account. Because an actor’s state is private to the actor, access to it is only available through the actor’s method.

Deposit

Deposits an amount to the account and returns a new balance.

Withdraw

Withdraws an amount from the account and returns a new balance. It also ensures that the remaining balance is greater than the predefined minimum balance and throws an exception otherwise.

Now that you have defined the class, you need to use Ray’s `.remote` to create an instance of this actor.

```
account_actor = Account.remote(balance = 100.,minimal_balance=20.)
```

Here `account_actor` represents an actor handle. These handles play an important role in the actor’s life cycle. Actor processes will be terminated automatically when the initial actor handle goes out of scope in Python (note that in this case the actor’s state is lost).

###### Tip

You can create multiple distinct actors from the same class, they will each have their own independent state.

Like an ObjectRef, you can pass an actor handle as a parameter to another actor or Ray remote function or a Python code. Note that [Example 4-1](#ch04.xhtml_impl_ray_remote_actor) uses @ray.remote annotation to define an ordinary Python class as a Ray remote actor. Alternatively, instead of using an annotation, you can leverage the following code to convert a Python class into a remote actor:

```
Account = ray.remote(Account)
account_actor = Account.remote(balance = 100.,minimal_balance=20.)
```

Once you have a remote actor in place you can invoke it using the code in [Example 4-2](#ch04.xhtml_inv_remote_actor).

##### Example 4-2\. Invoking remote actor

```
print(f"Current balance {ray.get(account_actor.balance.remote())}")
print(f"New balance {ray.get(account_actor.withdraw.remote(40.))}")
print(f"New balance {ray.get(account_actor.deposit.remote(30.))}")
```

###### Tip

To deal with exceptions, that can be thrown from the deposit and withdrawal methods code in [Example 4-2](#ch04.xhtml_inv_remote_actor) should be augmented with try/except clause:

```
try:
   print(f"New balance {ray.get(account_actor.withdraw.remote(-40.))}")
except Exception as e:
   print(f"Oops! {e} occurred.")
```

This will ensure that the code will intercept all the exceptions thrown by the actor’s code and implement all the necessary actions.

You can also create named actors using the following:

```
account_actor = Account.options(name='Account')\
   	.remote(balance = 100.,minimal_balance=20.)
```

Once the actor has a name you can use this name to obtain the actor’s handle from any place in the code:

```
ray.get_actor('Account')
```

As defined above, the default actor’s life cycle is linked to the actor’s handle being in scope. Actor lifetime can be decoupled from its handle being in scope, allowing an actor to persist even after the driver process exits. You can create a detached actor by specifying the lifetime parameter as detached, as shown below:

```
account_actor = Account.options(name='Account', , lifetime="detached")\
   	.remote(balance = 100.,minimal_balance=20.)
```

In theory, you can make an actor detached without specifying its name, but it makes sense to use named detached actors so that you can access them by name from any place in your code, even when an actor’s handle went out of scope. The detached actor itself can own any other tasks and objects. In addition, you can manually delete actors from both inside an actor, using ray.actor.exit_actor() or using an actor’s handle `ray.kill(account_actor)`. This can be useful if you know that you do not need specific actors anymore and want to reclaim the resources. As shown here, it’s fairly easy to create a basic Ray actor and manage its life cycle, but what happens if the Ray node on which the actor is running will go down for some reason?^([1](#ch04.xhtml_idm45991291404352)) The `@ray.remote` annotation allows you to specify two [parameters](https://docs.ray.io/en/master/package-ref.html#ray-remote) that control behavior in this case:

max_restarts

Specify the maximum number of times that the actor should be restarted when it dies unexpectedly. The minimum valid value is 0 (default), which indicates that the actor doesn’t need to be restarted. A value of -1 indicates that an actor should be restarted indefinitely.

max_task_retries

Specify how many times to retry an actor’s task if the task fails due to a system error. If set to -1, the system will retry the failed task until the task succeeds, or the actor has reached its max_restarts limit. If set to n > 0, the system will retry the failed task up to n times, after which the task will throw a RayActorError exception upon [ray.get](https://docs.ray.io/en/master/package-ref.html#ray.get).

As further explained in the next chapter and [here](https://docs.ray.io/en/master/fault-tolerance.html#actors) when an actor is restarted, Ray will recreate its state by rerunning its constructor. This means that if a state was changed during the actor’s execution, it will be lost. In order to preserve such a state, an actor has to implement its custom persistence. In our example case, the actor’s state is lost on failure since we haven’t used actor persistence. This might be okay for some use cases, but not acceptable for others (see also this [Ray pattern](https://docs.ray.io/en/master/ray-design-patterns/fault-tolerance-actor-checkpointing.html)). In the next section, you will learn how to programmatically implement custom actor persistence.

# Implementing Actor’s Persistence

In this implementation, the state is saved as a whole, which works well enough if the size of the state is relatively small and the state changes are relatively rare. Also to keep an example simple a local disk persistence is used. In reality, for a distributed Ray case, you should consider using NFS or S3 or a database to enable access to the actor’s data from any node in the Ray cluster. Persistent Account actor is presented in [Example 4-3](#ch04.xhtml_pers_acct_actor).^([2](#ch04.xhtml_idm45991291394176))

##### Example 4-3\. Persistent account actor

```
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

If we compare this implementation with the original one ([Example 4-1](#ch04.xhtml_impl_ray_remote_actor)), we will notice several important changes:

*   Here the constructor has two additional parameters - `account_key` and `basedir`. The account key is a unique identifier for the account that is also used as the name of the persistence file. Basedir is a base directory used for storing persistence files. When the constructor is invoked we first check if there is a persistent state for this account saved and if there is one, we ignore passed in balance and minimum balance and restore them from persistence.

*   Two additional methods are added to the class - `store_state` and `restore_state`. Store_state is a method that stores an actor state into a file. State information is represented as a dictionary with keys as names of the state elements and values as the state elements values. We are using Ray’s implementation of cloud pickling to convert this dictionary to the byte string and then write this byte string to the file, defined by the account key and base directory.^([3](#ch04.xhtml_idm45991291382304)) Restore_state is a method that restores a state from a file defined by an account key and base directory. It reads a binary string from the file and uses Ray’s implementation of cloud pickling to convert it to the dictionary. Then it uses the content of the dictionary to populate the state.

*   Finally, both `deposit` and `withdrawal` methods, that are changing the state, use the `store_state` method to update persistence.

The implementation shown in [Example 4-3](#ch04.xhtml_pers_acct_actor) works fine, but our account actor implementation now contains too much persistence-specific code and is tightly coupled to file persistence. A better solution is to separate persistence-specific code into a separate class.

We start by defining an abstract class defining methods that have to be implemented by any persistence class ([Example 4-4](#ch04.xhtml_base_pers_class)).

##### Example 4-4\. Base persistence class

```
class BasePersitence:
   def exists(self, key:str) -> bool:
       pass
   def save(self, key: str, data: dict):
       pass
   def restore(self, key:str) -> dict:
       pass
```

This class defines all the methods that have to be implemented by a concrete persistence implementation. With this in place a file persistence class implementing base persistence can be defined as in [Example 4-5](#ch04.xhtml_file_pers_class).

##### Example 4-5\. File persistence class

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

This implementation factors out most of the persistence-specific code from our original implementation ([Example 4-3](#ch04.xhtml_pers_acct_actor)). Now it is possible to simplify and generalize an account implementation ([Example 4-6](#ch04.xhtml_pers_actor_plug_pers)).

##### Example 4-6\. Persistent actor with pluggable persistence

```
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

Only the code changes from our original persistent actor implementation ([Example 4-3](#ch04.xhtml_pers_acct_actor)) are shown here. Note that the constructor is now taking the BasePersistence class, which allows for easily changing persistence implementation without changing the actor’s code. Additionally, `restore_state` and `savestate` methods are generalized to move all of the persistence-specific code to the persistence class.

This implementation is flexible enough to support different persistence implementations, but if a persistence implementation requires permanent connections to a persistence source (for example DB connection), it can become unscalable by simultaneously maintaining too many connections. In this case, we can implement persistence as an [additional actor](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray/actors/persistent_account_2actors.py). But this requires scaling of this actor. Let’s take a look at the options that Ray provides for scaling actors.

# Scaling Ray Remote Actors

The original actor model described earlier in this chapter, typically assumes that actors are lightweight, e.g. contain a single piece of state, and they do not require scaling/parallelization. In Ray and similar systems,^([4](#ch04.xhtml_idm45991291361168)) actors are often used for coarser grained implementations and can require scaling.^([5](#ch04.xhtml_idm45991291360448))

As with Ray remote functions, you can scale actors both horizontally (across processes/machines) with “pools” or vertically (with more resources). The [“Resources/Vertical Scaling”](#ch05.xhtml_ray_resources) section covers how to request more resources, but for now, let’s focus on horizontal scaling.

You can add more processes for actors Horizontal with Ray’s actor pool provided by the ray.util module. This class is similar to a multiprocessing pool and lets you schedule your tasks over a fixed pool of actors. It effectively uses a fixed set of actors as a single entity and manages which actor in the pool gets the next request. Note that actors in the pool are still individual actors and their state is not merged. So this scaling option only works in the case when an actor’s state is created in the constructor and does not change during the actor’s execution.

Let’s take a look at how to use an actor’s pool to improve the scalability of our account class with [persistence actor](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray/actors/persistent_account_2actors.py) ([Example 4-7](#ch04.xhtml_using_actors_pool)).

##### Example 4-7\. Using an actor’s pool for implementing persistence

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

Only the code changes from our original implementation are shown here (the complete code is [here](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray/actors/persistent_account_2actors_pool.py)). The code starts by creating a pool of 3 identical File persistence actors and then this pool is passed to an account implementation. The syntax of a pool-based execution is a lambda function that takes two parameters - an actor reference and a value to be submitted to the function. The limitation here is that value is a single object. One of the solutions for functions with multiple parameters is to use a tuple that can contain an arbitrary amount of components. The function itself is defined as a remote function on the required actor’s method. An execution on the pool is asynchronous (it just routes requests to one of the remote actors internally). This allows for the speeding up of execution of the store_state method which does not need the results of data storage. Here implementation is not waiting for results state storage, it just starts the execution. The `restore_state` method, on another hand, needs the result of pool invocation to proceed. A pool implementation internally manages the process of waiting for execution results to become ready and exposes this functionality through the `get_next()` function (note that this is a blocking call). Pool’s implementation manages a queue of execution results (in the same order as requests), This means that whenever we need to get a result from the pool it is necessary to first clear out the pool results queue to ensure that we get the right result. In addition to the multiprocessing-based scaling provided by the actor’s pool, Ray also supports scaling of the actor’s execution through concurrency. Ray offers two types of concurrency within an actor - threading and async execution.

When using concurrency inside actors, keep in mind that the Python’s [Global Interpreter Lock (GIL)](https://wiki.python.org/moin/GlobalInterpreterLock) will only allow one thread of Python code running at once. This means that pure Python will not provide true parallelism. On another hand, if you invoke Numpy, Cython, Tensorflow, or PyTorch code, these libraries will release the GIL when calling into C/C++ functions. By overlapping the time waiting for IO or working in native libraries both threading and async actor execution can achieve some parallelism.

AsyncIO can be thought of as cooperative multitasking, where your code or libraries needs to explicitly signal that it is waiting on a result, and Python can go ahead and execute another task by explicitly switching execution context. AsyncIO works by having a single process running through an event loop and changing which task it is executing when a task yields/awaits. AsyncIO tends to be lower overhead than multithreaded execution and can be a little easier to reason about. Ray Actors, but not remote functions, integrate with AsyncIO allowing you to write asynchronous actor methods.

You should use threaded execution when your code spends a lot of time blocking but not yielding control by calling `await`. Threads are managed by the operating system deciding when to run which thread. Using threaded execution can involve fewer code changes, as you do not need to be explicit about where your code is yielding. This can also make threaded execution more difficult to reason about.

You need to be careful and selectively use locks when accessing or modifying objects with both threads and *AsyncIo*. In both approaches, your objects share the same memory. By using locks you ensure that only one thread or task can access the specific memory. Locks have some overhead.^([6](#ch04.xhtml_idm45991291345536)) As a result, usage of actor’s concurrency is mostly applicable for use cases when a state is populated in a constructor and never changes.

To create an actor that uses AsyncIo, you need to define at least one async method. In this case, Ray will create an AsyncIo event loop for executing the actor’s methods. Submitting tasks to these actors is the same from the caller’s perspective as submitting tasks to a regular actor. The only difference is that when the task is run on the actor, it is posted to an AsyncIo event loop (note that usage of blocking `ray.get` or `ray.wait` calls inside async actor method is not allowed, because they will block the execution of the event loop) running in a background thread or thread pool instead of running directly on the main thread. An example of a very simple async actor is presented in [Example 4-8](#ch04.xhtml_simple_async_actor).

##### Example 4-8\. Simple async actor

```
@ray.remote
class AsyncActor:
   async def computation(self, num):
       print(f'Actor waiting for {num} sec')
       for x in range(num):
           await asyncio.sleep(1)
           print(f'Actor slept for {x+1} sec')
       return num
```

Because method `computation` is defined as `async`, Ray will create an async actor. Note that unlike ordinary `async` methods, that require `await` to invoke them, usage of the Ray async actors does not require any special invocation semantics. Additionally, Ray allows you to specify max concurrency for async actor’s execution during actor’s creation:

```
actor = AsyncActor.options(max_concurrency=5).remote()
```

To create a threaded actor, you need to specify `max_concurrency` during actor creation ([Example 4-9](#ch04.xhtml_simple_threaded_actor)).

##### Example 4-9\. Simple threaded actor

```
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

###### Tip

Because both Async and Threaded actors are using `max_ concurrency`, it might be a little confusing what type of actor is created. The thing to remember is that if `max_concurrency` is used it can be either Async and Threaded actor. If at least one of the actor’s methods is async, then it is an Async actor, otherwise, it is a Threaded one.

So, which scaling approach should we use for our implementation? This [blog post](https://leimao.github.io/blog/Python-Concurrency-High-Level/) provides a good summary of features for different approaches ([Table 4-1](#ch04.xhtml_comp_scaling_approaches)).

Table 4-1\. Comparison of different actor’s scaling approaches

| Scaling approach | Feature | Usage criteria |
| --- | --- | --- |
| Actor pool | Multiple processes, high CPU utilization | CPU-bound |
| Async actor | Single process, single thread, cooperative multitasking, tasks cooperatively decide on switching. | Slow IO-bound |
| Threaded actor | Single process, multiple threads, preemptive multitasking, OS decides on task switching. | Fast IO-bound and non-async libraries you do not control |

# Ray Remote Actors’ Best Practices

Because Ray remote actors are effectively remote functions, all of the Ray remote best practices described in the previous chapter are applicable. In addition, there are some actor-specific best practices.

As mentioned before, Ray offers support for actors’ fault tolerance. Specifically for actors, you can specify max_restarts to automatically enable restart for Ray actors. This means when your actor or the node hosting that actor crashes, the actor will be automatically reconstructed. However, this doesn’t provide ways for you to restore application-level states in your actor. Consider actor persistence approaches, described in this chapter to ensure restoration of execution level states as well. If in your applications you have global variables that you have to change do not change them in remote functions, rather use actors to encapsulate them and access them through the actor’s methods. This is because remote functions are running in different processes and do not share the same address space and as a result, these changes are not reflected across ray driver and remote functions. One of the common application use cases is the execution of the same remote function many times for different data sets. Usage of the remote functions directly can cause delays due to the creation of new processes for each of the functions. It can also overwhelm the Ray cluster with a large number of processes. A more controlled option for such a use case is the usage of the Actor’s pool. In this case, a pool provides a controlled set of workers that are readily available (no process creation delay) for execution. As the pool is maintaining its requests queue, the programming model for this option is identical to starting independent remote functions but provides a better-controlled execution environment.

# Conclusion

In this chapter, you have learned how to use Ray remote actors to implement stateful execution in Ray. You have learned about the actor model and how to implement Ray remote actors. Note that Ray internally heavily relies on using actors, for example, for multi-node [synchronization](https://docs.ray.io/en/master/advanced.html#multi-node-synchronization-using-signalactor), streaming (see Chapter 6), microservices implementation (see Chapter 7), etc. It is also widely used for ML implementations, see, for example, usage of actors for implementing [parameter server](https://ray-project.github.io/2018/07/15/parameter-server-in-fifteen-lines.html). You have also learned how to improve an actor’s reliability by implementing an actor’s persistence and saw a simple example of persistence implementation. Finally, you have learned about the options that Ray provides for scaling actors, their implementation, and tradeoffs. In the next chapter, we will discuss additional Ray’s design details.

^([1](#ch04.xhtml_idm45991291404352-marker)) Note that the Python exceptions are not considered system errors and will not trigger restarts, instead the exception will be saved as the result of the call and the actor will continue to run as normal.

^([2](#ch04.xhtml_idm45991291394176-marker)) In this implementation, we are using file system persistence, but the same approach can be used for other types of persistence, for example, S3 or databases.

^([3](#ch04.xhtml_idm45991291382304-marker)) See Chapter 5 for a detailed discussion on cloud pickling.

^([4](#ch04.xhtml_idm45991291361168-marker)) Including Akka

^([5](#ch04.xhtml_idm45991291360448-marker)) A coarse grained actor means a single actor may contain multiple pieces of state rather than fine-grained where each piece of state would be represented as a separate actor. This is similar to the concept of [coarse-grained locking](https://www.martinfowler.com/eaaCatalog/coarseGrainedLock.html).

^([6](#ch04.xhtml_idm45991291345536-marker)) Increasing the more processes/threads are “waiting” on a lock.

# Chapter 5\. Ray Design Details

Now that you’ve created and worked with remote functions and actors, it’s time to learn what’s happening behind the scenes. In this chapter, you will learn about important distributed system concepts, like fault tolerance, how Ray manages resources, and ways to speed up your remote functions and actors. Many of these details are most important when using Ray in a distributed fashion, but even local users benefit. Having a solid grasp of how Ray is working will help you decide how and when to use it.

# Fault Tolerance

Fault tolerance refers to how a system will handle failures of everything from user code to the framework itself or the machines it runs on. Ray has a different fault tolerance mechanism tailored for each system. Like many systems, Ray can not recover from the “head” node failing.^([1](#ch05.xhtml_idm45991291304752)) Overall, Ray’s [architecture](https://www.usenix.org/system/files/osdi18-moritz.pdf) ([Figure 5-1](#ch05.xhtml_overall-ray-architecture)) consists of an application layer and a system layer, both of which can handle failures.

###### Warning

There are some “non-recoverable” errors that exist in Ray, which you can not (at present) configure away. If the head node, global control store, or the connection between your application and the head node fails, your application will fail and not be able to be recovered by Ray. If you require fault tolerance for these situations, you will have to roll your own high availability, likely using Zookeeper or similar lower-level tools.

The system layer consists of three major components: a global control store, a distributed scheduler, and a distributed object-store. Except for the global control store, all components are horizontally scalable and fault-tolerant.

![fig 0501](Images/fig_0501.png)

###### Figure 5-1\. Overall Ray architecture

At the heart of Ray’s architecture is a global control store (GCS) that maintains the entire control state of the system. Internally, the GCS is a key-value store with pubsub^([2](#ch05.xhtml_idm45991291297936)) functionality. At present, the GCS is a single point of failure and runs on the head node. Usage of GCS, centrally maintaining Ray’s state significantly simplifies overall architecture, by enabling the rest of the system layer component to be stateless. This design is fundamental for fault tolerance (i.e., on failure, components simply restart and read the lineage from the GCS) and makes it easy to scale the distributed object store and scheduler independently, as all components share the needed state via the GCS.

Since remote functions do not contain any persistent state, recovering from their failure is relatively simple. Ray will try again until it succeeds or reaches a maximum number of retries. As seen in the previous chapter, you can control the number of retries through the max_retries parameter in the @ray.remote annotation. To try out and better understand Ray’s fault tolerance, you should write a “flaky” remote function that fails some % of the time as shown in [Example 5-1](#ch05.xhtml_ex_flaky_ray).

##### Example 5-1\. Auto retry remote functions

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

If your flaky function fails, you will see `WARNING worker.py:1215 -- A worker died or was killed while executing a task by an unexpected system error.` output to stderr. You’ll still get back the correct value when you execute `ray.get`, demonstrating Ray’s fault tolerance.

###### Tip

Alternatively, to see fault tolerance in action, if you’re running a distributed Ray cluster, you can find the node running your remote function by returning the hostname and then shut down the node while running a request.

Remote actors are a complicated case for fault tolerance as they contain state within them. In chapter [Link to Come], this is why you explored the different options for persisting & recovering that state. Actors can experience failure at any stage: setup, message processing, or between messages.

Unlike Ray Remote functions, if an actor fails while processing a message, Ray does not automatically retry it. This is true even if you have set `max_restarts`. Ray will restart your actor for processing the next message. On error, you will get back a `RayActorError` exception.

###### Tip

Ray actors are lazily initialized, so failure during the init stage is the same as failing on the first message.

When an actor fails between messages, Ray automatically attempts to recover the actor the next time it is called, up to max_retries times. If you’ve written your state recovery code well, failures between messages are generally invisible besides slightly slower processing times. If you don’t have state recovery, each restart will reset the actor to the initial values.

If your application fails, nearly all of the resources your application was using will eventually be garbage collected. The one exception is detached resources,^([3](#ch05.xhtml_idm45991291263088)) which Ray will restart as configured beyond the life of your current program provided the cluster does not fail.^([4](#ch05.xhtml_idm45991291262272))

Ray does not automatically attempt to recreate lost objects after they are first stored. You can configure Ray to try and recreate lost objects when accessed. In the next section, you’ll learn more about the Ray objects and how to configure that resiliency.

# Ray Objects

Ray objects can contain anything serializable (covered in the next section), including references to other ray Objects, called ObjectRefs. An ObjectRef, is essentially a unique ID that refers to a remote object and is conceptually similar to futures. Ray objects are created automatically for task results, and large parameters of actors and remote functions. You can manually create objects by calling `ray.put`, which will return an immediately ready ObjectRef, e.g. `o = ray.put(1)`.

###### Tip

In general, initially, small objects are stored in their owner’s in-process store while Ray stores large objects on the worker, which generates them. This allows Ray to balance each object’s memory footprint and resolution time.

The owner of an object is the worker that created the initial `ObjectRef`, by submitting the creating task or calling `ray.put`. The owner manages the lifetime of the object through reference counting.

###### Tip

Reference counting makes it especially important when defining objects to set them to None when you are done with them or make sure they go out of scope. Ray’s reference counting is susceptible to circular references, where objects refer to each other. Printing the objects stored in the cluster by running `ray memory --group-by STACK_TRACE` can be a good way to find objects Ray cannot garbage collect.

Ray objects are immutable, meaning they can not be modified. It’s important to note that if you change an object you’ve read from Ray (e.g. with a ray.get) or stored in Ray (e.g. with a ray.put) it won’t be reflected in the object store. For example [Example 5-2](#ch05.xhtml_ex_ray_immuteable).

##### Example 5-2\. Immutable Ray Objects

```
remote_array = ray.put([1])
v = ray.get(remote_array)
v.append(2)
print(v)
print(ray.get(remote_array))
```

When you run the above code you can see that while you can mutate a value, the change won’t propagate to the object store.

If a parameter or return value is large and used more than once, or medium-sized and used frequently, then it can be worthwhile to store it as an object explicitly. You can then use the ObjectRef in place of the regular parameter, and it will automatically be translated for you, as shown in [Example 5-3](#ch05.xhtml_ex_use_ray_put).

##### Example 5-3\. Use Ray Put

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

When another node needs an object it asks the owner for who has any copies of the object and then fetches and creates a local copy of that object. This means there can be many copies of the same object in object stores on different nodes. Ray does not pro-actively replicate objects, so it is also possible that Ray may only have one copy of an object.

By default, Ray will raise an ObjectLostError when you attempt to get a lost object. You can enable recomputing by providing *_enable_object_reconstruction=True* to ray.init or adding *--enable-object-reconstruction* to ray start. This recomputation^([5](#ch05.xhtml_idm45991291085872)) will only happen once the object is needed, e.g. it is lazy on resolution.

There are two possible ways to lose an object. Since the owner is responsible for reference counting, if the owner is lost, the object is lost regardless of whether there are other copies of the object. If there are no copies of an object left Ray, e.g. all the nodes having it stored die, Ray also loses the object.^([6](#ch05.xhtml_idm45991291084864))

###### Tip

Ray will follow the `max_retries` limit discussed above during reconstruction.

Ray’s object store uses reference counting garbage collection^([7](#ch05.xhtml_idm45991291082288)) to cleanup objects which your program doesn’t need anymore. The object store keeps track of both direct references, and ObjectRefs which refer to other ObjectRefs.^([8](#ch05.xhtml_idm45991291081600))

Even with garbage collection, an object store can fill up with objects. When an object store fills up, Ray will first execute garbage collection, removing objects with no references. If there is still memory pressure, the object store will attempt to spill to disk. Spilling to disk copies objects from memory to disk and is called spilling since it happens when the memory usage overflows.

###### Note

Earlier versions of Ray had the ability to create per-actor object eviction by setting a `object_store_memory` limit.

It’s possible that you may wish to fine-tune the object store settings. Depending on your use case, you may need more or less memory for the object store. You configure the object store through the `_system_config` settings. Two important configuration options include the minimum aggregate size to spill to disk, `min_spilling_size`, and total memory allocated to the object store, `object_store_memory_mb`. You can set these when calling `ray.init` as shown in [Example 5-4](#ch05.xhtml_ray_obj_store_config).

If you have a mixture of fast and slow disks (e.g. SSD, HDD, network), you should consider using the faster storage for spilled objects. Unlike the rest of the storage configs, you configure the spilled object storage location with a nested JSON blob. Like the rest of the object store settings, `object_spilling_config` is stored under `_system_config`. This is a bit counterintuitive, but if your machine had fast temporary storage at “/tmp/fast” you would configure Ray to use it as in [Link to Come].

##### Example 5-4\. Ray Object Store Configuration

```
 ray.init(num_cpus=20,
         _system_config={
            "min_spilling_size": 1024 * 1024,  # Spill at least 1MB
            "object_store_memory_mb": 500,
            "object_spilling_config": json.dumps(
                {"type": "filesystem", "params": {"directory_path": "/tmp/fast"}},
                )
             })
```

Frameworks like Ray use serialization to pass both data and functions between workers. Before Ray can transfer an object into the object store, it must first serialize the object.

# Serialization/Pickling

Ray, and systems like it, depend on serialization, to be able to store and move data (and functions) between different processes.^([9](#ch05.xhtml_idm45991290948448)) Not all objects are serializable, and as a result, can not move between workers. In addition to the object store and IPC, fault tolerance depends on serialization so the same restrictions apply. There are many different kinds of serialization, from multi-language data-only tools like JSON and Arrow to Python’s internal pickle. Serializing with pickle is called “pickling.” Pickling can handle a wider range of types than JSON, but can only be used between Python processes. Pickling does not work for all objects —in most cases, there is no good way to serialize (like a network connection), and in other cases, this is because no one has had the time to implement one.

In addition to communicating between processes, Ray also has a shared in-memory object store. This object store allows multiple processes on the same computer to share objects.

Ray uses a few different serialization techniques depending on the use case. With some exceptions, Ray’s Python libraries generally use a fork of Cloudpickle, an improved pickle. For Datasets, Ray tries to use Apache Arrow (Arrow) and will fall back to cloudpickle when Arrow does not work. Ray’s Java libraries use a variety of serializers, including “fast-serialization”, and msgpack. Internally, Ray uses protocol buffers between workers. As a Ray Python developer, you will benefit the most from an in-depth understanding of the Cloudpickle and Arrow serialization tools.

## Cloudpickle

Cloudpickle serializes the functions, actors, and most of the data in Ray. Most non-distributed Python code doesn’t depend on serializing functions. However, cluster computing often does require serializing functions. Cloudpickle is a project designed for cluster computing and can serialize and deserialize more functions than Python’s built-in pickle.

###### Tip

If you are uncertain why some data is not serializable, you can either try looking at the stack traces or use Ray’s `ray.util.inspect_serializability` function.

When pickling classes, Cloudpickle still uses the same extension mechanisms (getnewargs, getstate, setstate, etc.) as pickling. You can write a custom serializer if you have a class with non-serializable components, such as a database connection. While this won’t allow you to serialize things like database connections, you can instead serialize the information required to create a similar object. [Example 5-5](#ch05.xhtml_custom_serializer) takes this approach by serializing a class containing a thread pool.

##### Example 5-5\. Custom serializer

```
import ray.cloudpickle as pickle
from multiprocessing import Pool
pickle

class BadClass:
    def __init__(self, threadCount, friends):
        self.friends = friends
        self.p = Pool(threadCount) # not serializable

i = BadClass(5, ["boo", "boris"])
# This will fail with a "NotImplementedError: pool objects cannot be passed between processes or pickled"
# pickle.dumps(i)

class LessBadClass:
    def __init__(self, threadCount, friends):
        self.friends = friends
        self.p = Pool(threadCount)
    def __getstate__(self):
        state_dict = self.__dict__.copy()
        # We can't move the threads but we can move the info to make a pool of the same size
        state_dict["p"] = len(self.p._pool)
        return state_dict
    def __setsate__(self):
        self.__dict__.update(state)
        self.p = Pool(self.p)
k = LessBadClass(5, ["boo", "boris"])
pickle.loads(pickle.dumps(k))
```

Alternatively, Ray allows you to register serializers for classes. This approach allows you to change the serialization of classes that are not your own, as shown in [Example 5-6](#ch05.xhtml_custom_serializer_not_own_class).

##### Example 5-6\. Custom serializer, external class

```
def custom_serializer(bad):
    return {"threads": len(bad.p._pool), "friends": bad.friends}

def custom_deserializer(params):
    return BadClass(params["threads"], params["friends"])

# Register serializer and deserializer the BadClass:
ray.util.register_serializer(
  BadClass, serializer=custom_serializer, deserializer=custom_deserializer)
ray.get(ray.put(i))
```

Otherwise you would need to subclass and extend the classes, which can make your code difficult to read when working with external libraries.

###### Note

Cloudpickle requires that the version of Python loading and the version of Python reading is exactly the same. This requirement carries forward and means that all of Ray’s workers must have the same Python version.

## Apache Arrow

As mentioned before, Ray uses Apache Arrow to serialize Datasets when possible. Ray DataFrames can have types that are not supported by Apache Arrow. Under the hood, Ray performs schema inference or translation when loading data into Datasets. If Arrow can not represent a type, Ray serializes the dataset using lists via Cloudpickle.

Apache Arrow works with many data processing and machine learning tools, including Pandas, PySpark, Tensorflow, and Dask. Arrow is a columnar format with a strongly typed schema. It is generally more space-efficient than pickling, and it can be used not only between different versions of Python but also between programming languages (e.g. Rust/C/Java/Python/CUDA/ etc.)

###### Note

Not all tools using Apache Arrow support all of the same data types. For example, Arrow supports nested columns, which Pandas does not.

# Resources/Vertical Scaling

By default Ray assumes that all functions and actors have the same resource requirements (e.g. 1 CPU). For actors or functions with different resource requirements, you can specify the resources that your function or actor needs. The scheduler will attempt to find a node that has these resources available, and if there are none, the autoscaler, covered next, will attempt to allocate a node that meets those requirements.

The ray.remote decorator takes num_cpus, num_gpus, and memory as parameters to indicate the amount of resources an actor or remote function will consume. The defaults are one CPU and zero GPUs. You can override this value by specifying required resources in the *@ray.remote* annotation, for example, usage of annotation *@ray.remote(num_cpus=4, num_gpus=2)* will request four CPUs and two GPUs for function execution.

###### Tip

Most resource requests in Ray are “soft”, which means that Ray does not enforce or guarantee the limits, but does its best to try and meet them.

If you know how much memory a task or actor requires, you can specify it in the resource requirements of its ray.remote annotation to enable memory-aware scheduling.^([10](#ch05.xhtml_idm45991290600944)) For example, `@ray.remote(memory=500 * 1024 * 1024)` will request 500MiB of memory to for this task.^([11](#ch05.xhtml_idm45991290599600))

Ray can also keep track of and assign custom resources using the same mechanism as memory and CPU resources. When the worker process is starting, it needs to know all of the resources that are present. For manually launched workers you specify the customs resources with a `--resources` argument. For example, on a mixed ARCH cluster, you might want to add `--resources={"x86": "1"}` to the x86 nodes and `--resources{"arm64":"1"}` to the ARM nodes. If See [Link to Come] to configure resources with your deployment mechanism.

###### Tip

These resources don’t need to be limited to hardware, if you have certain libraries or datasets only available on some nodes due to licensing, you can use the same technique.

So far we’ve focused on horizontal scaling, but you can also use Ray to get more resources for each process. Scaling by using machines with more resources is known as vertical scaling. You can request different amounts of memory, CPU cores, or even GPUs from Ray for your tasks and actors. The default Ray configuration only supports machines of the same size, but as covered in [Link to Come], you can create multiple node types. If you create node or container types of different sizes this can be used for vertical scaling.

# Autoscaler

One of the important components of Ray is the autoscaler, which is responsible for managing the workers. More specifically, autoscaler is responsible for the following three functions:^([12](#ch05.xhtml_idm45991290581600))

*   Launching of the new workers (based on demand) including:

    *   Uploading user defined files or directories

    *   Running init/setup/start commands on the started worker

*   Termination of worker nodes if:

    *   The node is idle

    *   The node is failing to startup/initialize

    *   The node configuration changed

*   Restarting workers if:

    *   The Raylet running a worker crashes

    *   Worker’s set up/startup/file mounts changes

The auto-scaler creates new nodes in response to the following events:^([13](#ch05.xhtml_idm45991290569216))

*   Cluster creation with the min-nodes configuration. In this case, the autoscaler creates the required amount of nodes.

*   Resource demands. For remote functions with the resource requirements, the autoscaler checks whether a cluster can satisfy additional resource requirements and, if not, creates a new worker node(s).

*   Placement groups. Similar to resource demand, for new placement groups the autoscaler checks whether the cluster has enough resources and, if not, creates new worker node(s).

*   SDK [*request_resources*](https://docs.ray.io/en/latest/cluster/sdk.html) function call is similar to the cluster creation request, but these resources are never released for the life of the cluster.

Ray’s autoscaler works with different node/computer types, which can map to different physical instance type (for example different AWS node types), or accelerators (for example GPU).

# Placement Groups - Organizing your tasks & actors

Ray applications use placement groups to organize tasks as well as pre-allocate resources. Organizing tasks is sometimes important for re-using resources and increased data locality.

###### Tip

Ray is using node-based data storage, so running multiple functions with large data exchange on the same node leads to data locality and thus can often improve overall execution performance

Data locality can reduce the amount of data to be transferred, and is based on the idea it’s often faster to serialize a function than your data.^([14](#ch05.xhtml_idm45991290558176)) On the flip side it can also be used to minimize impact of hardware failure by ensuring work is spread out on many computers. Pre-allocating resources can speed up your work by allowing the auto-scaler to request multiple machines before they are needed.

When you start a remote function/actor Ray may need to start an additional node to meet the resource needs, which delays the function/actor creation. If you try to create several large functions/actors in series, Ray creates the workers sequentially, which slows down your job even more. You can force parallel allocation with Ray’s placement groups, which often reduces resources waiting time.

###### Tip

Ray creates placement groups atomically, so if you have a minimum number of resources required before your task can run, you can also use placement groups for this effect. Note though that placement groups can experience partial restarts.

You can use placement groups for a few different purposes:

*   Pre-allocating resources

*   [Gang Scheduling](https://en.wikipedia.org/wiki/Gang_scheduling) - ensuring that all tasks/actors will be scheduled and start at the same time.

*   Organizing your tasks and actors inside your cluster:

    *   Maximizing data locality - ensuring placing off all your tasks and actors close to your data to avoid object transfer overheads.

    *   Load balancing - improving application availability by placing your actors or tasks into different physical machines as much as possible.

Placement groups consist of both the desired resources for each worker, as well as the placement strategy.

Since a placement group can span multiple workers, you must specify the desired resources (or resource bundle) for each worker. Each group of resources for a worker is known as a resource bundle and must be able to fit inside a single machine, otherwise the autoscaler will be unable to create the node types and the placement group will never be scheduled.

Placement groups are collections of resource bundles, where a resource bundle is a collection of resources (CPU, GPU, etc.). You define the resource bundles with the same arguments. Each resource bundle must fit on a single machine.

You control how Ray schedules your resource group by setting placement strategies. Your placement strategy can either try and reduce the number of nodes (improving locality), or spreading the work out more (improving reliability and load balancing). You have a few variations on these core strategies to choose from:

*   STRICT_PACK - all bundles must be placed into a single node on the cluster.

*   PACK - all provided bundles are packed onto a single node on a best-effort basis. If strict packing is not feasible, bundles can be placed onto other nodes. This is the default placement group strategy.

*   STRICT_SPREAD - each bundle must be scheduled in a separate node.

*   SPREAD - Each bundle will be spread onto separate nodes on a best effort basis. If strict spreading is not feasible, some bundles can be collocated on nodes.

###### Tip

Multiple remote functions or actors can be in the same resource bundle. Any functions/actors using the same bundle will always be on the same node.

The lifecycle of placement groups has the following stages:

*   *Creation:* placement group creation request is sent to the Global Control Structure (GCS) that calculates how to distribute the bundles and sends resource reservation requests to all the nodes. Ray guarantees placement groups are placed *atomically*.

*   *Allocation:* placement groups are pending creation. If existing Ray nodes can satisfy resource requirements for a given strategy, then placing groups are allocated and success is returned. Otherwise, the result depends on whether Ray is able to add nodes. If the autoscaler is not present or the node limit is reached, then placement group allocation fails and the error is returned, otherwise the autoscaler scales the cluster to ensure pending groups can be allocated.

*   *Node’s failure:* when worker nodes^([15](#ch05.xhtml_idm45991290537088)) that contain some bundles of a placement group die, all the bundles will be rescheduled on different nodes by GCS. This means that the placement group creation *atomicity* only applies to initial placement creation. Once a placement group is created, it can become partial due to node failures.

*   *Cleanup:* Ray automatically removes placement groups when the job that created the placement group is finished. If you’d like to keep the placement group alive regardless of the job that created it, you should specify lifetime=”detached” during placement group creation. You can also explicitly free a placement group at any time by calling *remove_placement_group*.

To make a placement group you will need a few extra imports, shown in [Example 5-7](#ch05.xhtml_placement_group_imports). If you are working with Ray in local mode, it’s harder to see the effect of placement groups since there is only one node. You can still create CPU only bundles together into a placement group. Once you’ve created the placement group you can use `options` to run a function or actor in a specific bundle as shown in [Example 5-8](#ch05.xhtml_placement_group).

##### Example 5-7\. Placement group imports

```
from ray.util.placement_group import (
    placement_group,
    placement_group_table,
    remove_placement_group
)
```

##### Example 5-8\. CPU Only Placement group

```
# Create a placement group.
cpu_bundle = {"CPU": 3}
mini_cpu_bundle = {"CPU": 1}
pg = placement_group([cpu_bundle, mini_cpu_bundle])
ray.get(pg.ready())
print(placement_group_table(pg))
print(ray.available_resources())
# Run remote_fun in cpu_bundle
handle = remote_fun.options(placement_group=pg, placement_group_bundle_index=0).remote(1)
```

If you are running Ray on a cluster you can create a more complex resource group. If you have some GPU nodes in your cluster, you can create more complex placement groups. When we run a [Example 5-9](#ch05.xhtml_mixed_placement_group) on our test cluster, the auto scaler allocates a node with a GPU. Once you’re finished with your placement group you can delete it with `remove_placement_group(pg)`.

##### Example 5-9\. Mixed CPU & GPU Placement group

```
# Create a placement group.
cpu_bundle = {"CPU": 1}
gpu_bundle = {"GPU": 1}
pg = placement_group([cpu_bundle, gpu_bundle])
ray.get(pg.ready())
print(placement_group_table(pg))
print(ray.available_resources())
```

You can assign placement groups names. You can achieve this by specifying a parameter *name="desired_name”* at the point of placement group creation. This allows you to retrieve and use the placement group from any job in the Ray cluster by name rather than passing a placement group handle.

# Namespaces

A namespace is a logical grouping of jobs and actors that provides limited isolation. By default, each Ray program runs in its own anonymous namespace. The anonymous namespace can not be accessed from another Ray program. To share actors between your Ray applications, you’ll need to put both of your programs in the same namespace. When constructing your Ray context with `ray.init`, just add the `namespace` named parameter, e.g. `ray.init(namespace="timbit")`.

###### Note

Namespaces are not intended to provide security isolation.

You can get the current namespace by calling `ray.get_runtime_context().namespace`.

# Managing Dependencies with Runtime Environments

One of the big draws of Python is the amazing ecosystem of tools available. Ray supports managing dependencies with both conda and virtualenv. Ray dynamically creates these virtual environments inside of your larger container as needed and launches workers using the matching environment.

The fastest way to add a “few” packages to your runtime context is by specifying a list of packages from the [Python Package Index (PyPI)](https://pypi.org/) you need. Looking at the web scraping example from chapter 2 where you used the beautiful soup library, you can ensure this package is available in a distributed environment by creating an execution context with it as shown in [Example 5-10](#ch05.xhtml_pip_pkg_list).

##### Example 5-10\. pip package list

```
runtime_env = {"pip": ["bs4"]}
```

This works well for a few dependencies, but if you’ve got a requirements.txt like Holden’s [print the world](https://github.com/holdenk/print-the-world) project, you can also just point this to your local `requirements.txt` as shown in [Example 5-11](#ch05.xhtml_pip_pkg_reqs).

##### Example 5-11\. pip package requirements file

```
runtime_env = {"pip": "requirements.tt"}
```

###### Tip

If you have an even more complex setup using Conda, you can make a runtime context by passing the path to your Conda environment file or package list with `conda=` instead of `pip=`.

Once you’ve created a runtime context you can specify it either globally when creating your ray client, like in [Link to Come], or inside of the ray.remote decorator [Link to Come].

###### Warning

Not all dependencies are well suited to the dynamically created execution context. Anything involving large native code compilation without a pre-existing wheel takes too long, for example Tensorflow on ARM.

Adding certain packages to a runtime execution context can result in a slower start & scale-up. Think of, for example, how long it takes to install Tensorflow without a wheel. If Ray had to do that for each time it started another worker, this would be much slower. You can solve this by creating conda environments in your cluster or container. We discuss how to do this in [Link to Come].

# Deploying Ray Applications with the Ray Job API

In addition to connecting your job to an existing cluster with `ray.init`, Ray offers a job API. The job API provides a lightweight mechanism to submit jobs without having to worry about library mismatches and avoids the issue of flaky networks between the remote cluster and the head node. The three main methods of the job API you will use are:

*   Submit a new job to the cluster, returning a job ID.

*   Get a job’s status based on execution ID which returns back status of submitted job.

*   See the execution logs for a job for an execution ID

A job request consists of:

1.  a directory containing a collection of files and configurations that defines an application,

2.  an entrypoint for the execution

3.  A runtime Environments consisting of any needed files, Python libraries, and environment variables, etc.

The code below shows you how to^([16](#ch05.xhtml_idm45991290213280)) run your code on a Ray cluster with the job API. Below is the example of the Ray code that we want to submit to the cluster:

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

In addition to the Ray code itself, the example above shows several additional things:

*   The way to get variables that can be used during job submission

*   Accessing environment variables that can be set during job submission

*   Getting version of libraries, that are installed during job submission

With this in place you can now submit your job to the Ray cluster as follows:

```
client = JobSubmissionClient("<your Ray URL>")

job_id = client.submit_job(
   # Entrypoint shell command to execute
   entrypoint="python script_with_parameters.py --kwargs iterations=7",
   # Working dir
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

# Conclusion

In this chapter, you’ve gained a deeper understanding of how Ray works. Your knowledge of serialization will help you understand which work to distribute and which to keep in the same process. You now know your different options and how to choose the right scaling technique. You have a few different techniques to manage Python dependencies, even conflicting ones, on your Ray cluster. You are well set up to learn about the higher-level building blocks covered in the next part of the book.

^([1](#ch05.xhtml_idm45991291304752-marker)) Some distributed systems can survive failure of head nodes, these involve using systems such as Zookeeper and algorithms like Paxos or Raft that use multiple computers to monitor and restart jobs with a voting system. If you need to handle head node failure, you can write your own recovery logic, but this is very complicated to do right, instead a system like Spark, which has integrated job restarts, may be a better option. Even Spark

^([2](#ch05.xhtml_idm45991291297936-marker)) Pubsub systems allow processes to subscribe to updates by categories

^([3](#ch05.xhtml_idm45991291263088-marker)) Like detached actors and detached placement groups.

^([4](#ch05.xhtml_idm45991291262272-marker)) This can prevent your cluster from scaling down as Ray will not release the resources.

^([5](#ch05.xhtml_idm45991291085872-marker)) This recomputation is done using information in the global control store.

^([6](#ch05.xhtml_idm45991291084864-marker)) This case is distinct since the object may be stored only on nodes different from the owner.

^([7](#ch05.xhtml_idm45991291082288-marker)) The same algorithm as Python.

^([8](#ch05.xhtml_idm45991291081600-marker)) Same cycle problem as Python.

^([9](#ch05.xhtml_idm45991290948448-marker)) These processes can be on the same node or different ones

^([10](#ch05.xhtml_idm45991290600944-marker)) Specifying a memory requirement does NOT impose any limits on memory usage. The requirements are used for admission control during scheduling only (similar to how CPU scheduling works in Ray). It is up to the task itself to not use more memory than it requested.

^([11](#ch05.xhtml_idm45991290599600-marker)) Note that Ray itself does not impose any limits on the memory usage. It is up to the task itself to not use more memory than it requested.

^([12](#ch05.xhtml_idm45991290581600-marker)) for more detailed information on autoscaler refer to this excellent [video](https://www.youtube.com/watch?v=BJ06eJasdu4)

^([13](#ch05.xhtml_idm45991290569216-marker)) For more information on the worker nodes creation for different platforms refer to this [documentation](https://docs.ray.io/en/master/cluster/cloud.html#cluster-cloud).

^([14](#ch05.xhtml_idm45991290558176-marker)) Systems before Ray, like Spark and Hadoop, take advantage of data locality.

^([15](#ch05.xhtml_idm45991290537088-marker)) Ray’s cluster head node is a single point of failure, so if it fails, the whole cluster will fail, as mentioned in [Link to Come].

^([16](#ch05.xhtml_idm45991290213280-marker)) The complete code is in [github](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray_examples/misc/script_with_parameters.py)

# Chapter 6\. Implementing streaming applications

So far in the book we have been using Ray for implementing serverless batch applications. In this case, data is collected, or provided from the user, and then used for calculations. Another important group of use cases are the situations requiring you to process data in “real-time”.^([1](#ch06.xhtml_idm45991290200032)) This type of data processing is called streaming.

In this book, we mean streaming as taking action on a series of data close to the time when the data is created.

Some common streaming [use cases](https://www.upsolver.com/blog/6-most-common-streaming-data-use-cases) include the following:

*   Log Analysis is a way of gaining insights into the state of your hardware and software. It is typically implemented as a distributed processing of streams of logs as they are being produced.

*   Fraud Detection is monitoring financial transactions and watching for anomalies that signal fraud in real-time and stopping fraudulent transactions.

*   Cyber Security is the monitoring of interactions with the system to detect anomalies, allowing the identification of security issues in real-time to isolate threats.

*   Streaming logistics monitors cars, trucks, fleets, and shipments in real-time, to optimize routing.

*   IoT data processing: An example of this is collecting data about an engine to gain insights that can detect a faulty situation before becoming to a major problem.

*   Recommendation engines are used to understand user interests based on online behavior for serving ads, recommending products and services, etc.

When it comes to implementing streaming applications in Ray you currently have two main options:

*   Ray’s ecosystem provides a lot of underlying components, described in the previous chapters, that can be used for custom implementations of streaming applications.

*   There are some external libraries and tools that can be used with Ray to implement streaming.

Ray is not built as a streaming system, rather it is an ecosystem that enables companies to build streaming systems on these lower-level primitives. You can find several stories of users from big and small companies building streaming applications on top of Ray.

With that being said, building a small streaming application on Ray will give you a perfect example of how to think about Ray applications, how to use Ray effectively, and allow you to understand the basics of streaming applications and how Ray’s capabilities can be leveraged for its implementation. Even if you decide to use external libraries, this material will help you to make better decisions on whether and how to use these libraries.

One of the most popular approaches for implementing streaming applications is the usage of [Apache Kafka](https://kafka.apache.org/) to connect data producers with consumers implementing data processing.

Before delving into Ray’s streaming implementation let’s start with a quick introduction to Kafka.

# Apache Kafka

Here we describe only features of Kafka that are relevant for our discussion, for in-depth information refers to [Kafka documentation](https://kafka.apache.org/documentation/#gettingStarted).

## Basic Kafka concepts

Although many people consider Kafka to be a type of messaging system, similar to, for example, [RabbitMq](http://rabbitmq/), it is a very different thing. Kafka is a [distributed log](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying)^([2](#ch06.xhtml_idm45991290169808)) that stores records sequentially (see [Figure 6-1](#ch06.xhtml_img-distributed-log)). Kafka records are key/value pairs.^([3](#ch06.xhtml_idm45991290165840)) Both keys and values are represented in Kafka as byte arrays and are opaque to Kafka itself. Producers always write to the end of the log; while consumers can choose the position (offset) where they want to read from.

![fig 0601](Images/fig_0601.png)

###### Figure 6-1\. Distributed log

The main differences between log-oriented systems like Kafka and messaging systems, like RabbitMQ, are:

*   Logs orient systems persist records regardless of whether it is read. Queues only contain messages that are waiting for a consumer. You can replay records from a Log-based, which traditional messaging systems do not support.^([4](#ch06.xhtml_idm45991290161520))

*   While traditional message brokers manage consumers and their offsets, in log systems consumers are responsible for managing their offsets. This allows a log-based system to support significantly more consumers.

Similar to the messaging systems, Kafka organizes data into topics. Unlike messaging systems, topics in Kafka are purely logical constructs, composed of multiple partitions ([Figure 6-2](#ch06.xhtml_img-anatomy-topic)).

![fig 0602](Images/fig_0602.png)

###### Figure 6-2\. Anatomy of topic

Data in a partition is sequential and can be replicated across multiple brokers (see below). Partitioning is a vital scalability mechanism, allowing individual consumers to read dedicated partitions in parallel and allowing Kafka to store the partitions separately.

When writing to topics, Kafka supports two main partitioning mechanisms during write operation: if a key is not defined it uses round-robin partitioning, distributing the topic’s messages equally across partitions; if the key is defined, then the partition to write to is determined by the key. By default Kafka uses key hashing for partioning. You can also implement custom partitioning mechanism with Kafka. Message ordering only happens within a partition, so any messages to be processed order must be in the same partition.

You deploy Kafka in the form of a cluster composed of multiple (1 to n) brokers (servers) to maintain load balancing.^([5](#ch06.xhtml_idm45991290153728)) Depending on the configured replication factor, each partition can exist on one or more brokers, this can improve Kafka’s throughput.

Kafka clients can connect to any broker and the broker routes the requests transparently to one of the correct brokers.

To understand how applications scale with Kafka, you will need to understand how Kafka’s consumer groups ([Figure 6-3](#ch06.xhtml_img-kafka-cons-grp)) work.

![fig 0603](Images/fig_0603.png)

###### Figure 6-3\. Kafka consumer group

You can assign consumer that read from the same set of topics to a consumer group. Kafka then gives each consumer in the group a subset of the partitions. For example, if you have a topic with 10 partitions and a single consumer in a group, this consumer will read all of the topics’ partitions. With the same topic, if you instead have 5 consumers in the group, then each consumer will read two partitions from the topic. If you have 11 consumers, 10 of them will each read a single partition, and the 11th one will not read any data.

As you can see, the two main factors in how much you can scale your Kafka reading is the number of partitions and the number of consumers in your consumer group. It is easier to add more consumers to a consumer group than add new partitions, so over provisioning the number of partitions is a best practice.

## Kafka APIs

As defined in the [Kafka documentation](https://kafka.apache.org/20/documentation.html#api), Kafka has five core API groups:

*   The Producer API allows applications to send streams of data to topics in the Kafka cluster.

*   The Consumer API allows applications to read streams of data from topics in the Kafka cluster.

*   The AdminClient API allows managing and inspecting topics, brokers, and other Kafka objects.

*   The Streams API allows transforming streams of data from input topics to output topics.

*   The Connect API allows implementing connectors that continually pull from some source system or application into Kafka or push from Kafka into some sink system or application. These APIs are implemented in multiple [languages](https://docs.confluent.io/platform/current/clients/index.html), including Java, C/C++, Go, .Net and Python. We will be using Kafka’s [Python APIs](https://github.com/confluentinc/confluent-kafka-python) for integration with Ray, implementing the first three APIs groups, which is sufficient for our purposes.^([6](#ch06.xhtml_idm45991290138144))

###### Tip

Kafka messages are byte-arrays, so we need to serialize our messages (called marshaling in Kafka) using, for example, [Apache Avro](https://avro.apache.org/), [Google Protocol buffers](https://developers.google.com/protocol-buffers), [JSON](https://www.json.org/json-en.html) or [Python pickling](https://realpython.com/python-pickle-module/). The Python Kafka Github provides a handful of [examples](https://github.com/confluentinc/confluent-kafka-python/tree/master/examples) of using different encoding with Kafka. To make code examples simpler we will be using JSON throughout, but make sure that you pick up an appropriate marshaling for your implementation. When deciding on the format you need to consider its performance (remember we marshall/unmarshall every message), size (smaller messages are written/read faster), message extensibility (implementation behavior when a message is changed like field added or removed), and language interoperability. A good overview of different marshaling methods is presented [here](https://simon-aubury.medium.com/kafka-with-avro-vs-kafka-with-protobuf-vs-kafka-with-json-schema-667494cbb2af).

Unlike other messaging systems, Kafka does not guarantee non-duplicate messages. Instead, each Kafka consumer is responsible for ensuring messages are only processed once.

###### Note

If you are interested in learning more, the Confluent Kafka Python Client [documentation](https://docs.confluent.io/clients-confluent-kafka-python/current/overview.html) has more information on different commit options and their implications on delivery guarantees. By default, the Python client uses automatic commit, which is what we use in our examples. For real-life implementation, consider delivery guarantees (“exactly once”, “at least once”, etc.) that you need to provide and use an appropriate commit approach.

# Using Kafka with Ray

Now that you know about Kafka and its basic APIs, let’s take a look at options for integrating Kafka with Ray. We will implement both the Kafka consumer and producer as Ray actors.^([7](#ch06.xhtml_idm45991290125536)) There are several reasons you can benefit from using Ray actors with Kafka including:

*   Kafka consumers run in an infinite loop waiting for new records to arrive and need to keep track of messages consumed. Being a stateful service, Ray Actor provides an ideal paradigm for implementing a Kafka consumer.

*   By putting your Kafka producer in an actor, you can write records to any Kafka topic asynchronously without having to create separate producers.

A simple implementation of Kafka Producer Actor looks like [Example 6-1](#ch06.xhtml_kafka-producer-actor).

##### Example 6-1\. Kafka producer actor

```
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
               print(f’Message delivered to topic {msg.topic()} partition {msg.partition()} offset {msg.offset()}’)

       binary_key = None
       if key is not None:
           binary_key = key.encode('UTF8')
       self.producer.produce(topic=topic, value=json.dumps(data).encode('UTF8'), key=binary_key, callback=delivery_callback)
       self.producer.poll(0)

   def destroy(self):
       self.producer.flush(30)
```

The actor implementation in this listing includes the following methods:

*   The constructor, which initializes the Kafka producer based on the location of the Kafka cluster.

*   The method you will call to send data is produce, which takes data to write to Kafka (as a Python dictionary), an optional key (as a string), and the Kafka topic to write to. Here we chose to use a dictionary for the data as it is a fairly generic way to represent data and can be easily marshaled/unmarshaled to JSON. For debugging, we added an internal *delivery_callback* method that prints out when a message is written or an error has occurred.

*   A destroy method that Ray calls before exiting the application. Our destroy method waits for up to 30 seconds for any outstanding messages to be delivered and for delivery report callbacks to be triggered.

A simple implementation of Kafka consumer actor looks like [Example 6-2](#ch06.xhtml_kafka-consumer-actor).

##### Example 6-2\. Kafka consumer actor

```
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
           print(f’Consumer {self.id}’)
           print(f’Assignment: {partitions}’)

       # Subscribe to topics
       self.consumer.subscribe([self.topic], on_assign = print_assignment)
       while self.run:
           msg = self.consumer.poll(timeout=1.0)
           if msg is None:
               continue
           if msg.error():
               print(f"Consumer error: {msg.error()}”)
           else:
               # Proper message
               self.callback(self.id, msg)
   def stop(self):
       self.run = False

   def destroy(self):
       self.consumer.close()
```

The consumer actor in this listing has the following methods:

*   A constructor that initializes the Kafka consumer. Here we have some more parameters compared to a producer. In addition to the broker location, you need to specify:

    *   the topic name

    *   the consumer group name (for parallel runs)

    *   restart, which configures how the client behaves when starting with no offset or if the current offset does not exist anymore on the server^([8](#ch06.xhtml_idm45991290104080))

    *   callback which is a pointer to the customer’s function that is used to process a message.

*   A start method that runs an infinite loop polling for records. In our example, new records are just printed. For debugging, we also print show the consumer’s assignment - which partitions it is consuming

*   A stop method that updates the class property that stops the infinite loop.

*   A destroy method that Ray calls before exiting the application to kill the consumers.

In addition to these two actors, we also need to setup the Kafka topics. While Kafka auto-creates new topics as they are used, the default parameters for the number of partitions and [replication factor](https://kafka.apache.org/documentation/#replication) may not match your needs. We create the topic with our preferred settings in [Example 6-3](#ch06.xhtml_topics-setup-function).

##### Example 6-3\. Topics setup function

```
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

Because the topics may already exist, the code first deletes them. Once the deletion is completed, the code waits for a short period of time to make sure that deletion took place on the cluster and then recreates topics with the target number of partitions and replication factor.

With these three components in place, you can now create a Ray application to publish and read from Kafka. You can run this application either locally or on a cluster. The Ray application itself looks like [Example 6-4](#ch06.xhtml_ch6_bringing-it-all-together).

##### Example 6-4\. Bringing it all together

```
# Simple callback function to print topics
def print_message(consumer_id: str, msg):
   print(f"Consumer {consumer_id} new message: topic={msg.topic()}  partition= {msg.partition()}  "
     f"offset={msg.offset()} key={msg.key().decode('UTF8')}")
   print(json.loads(msg.value().decode('UTF8')))
# Setup topics
setup_topics()
# Setup random number generator
seed(1)
# Start Ray
ray.init()
# Start consumers and producers
n_consumers = 1     # Number of consumers
consumers = [KafkaConsumer.remote(print_message) for _ in range(n_consumers)]
producer = KafkaProducer.remote()
refs = [c.start.remote() for c in consumers]
# publish messages
user_name = 'john'
user_favorite_color = 'blue'
# loop forever publishing messages to Kafka
try:
   while True:
       user = {
           'name': user_name,
           'favorite_color': user_favorite_color,
           'favorite_number': randint(0, 1000)
       }
       producer.produce.remote(user, str(randint(0, 100)))
       sleep(1)

# end gracefully
except KeyboardInterrupt:
   for c in consumers:
       c.stop.remote()
finally:
   for c in consumers:
       c.destroy.remote()
   producer.destroy.remote()
   ray.kill(producer)
```

The code above does the following:

1.  defines a simple callback function for the Kafka consumer that just prints the message.

2.  initializes Ray.

3.  creates required topics

4.  starts both producer and consumers (the code allows us to specify the number of consumers we want to use)

5.  calls start method on all created consumers.

6.  once all consumers are created, the producer starts sending Kafka requests every second.

Additionally, the code also implements graceful termination, ensuring that all resources are cleaned up, once the job is interrupted.

The complete code for this example is [here](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray_examples/streaming/ray_with_kafka/ray_kafka.py).

Once the code runs it produces the output that looks as follows ([Example 6-5](#ch06.xhtml_execution-results-single-cons)).

##### Example 6-5\. Execution results for a single consumer

```
Topic  test  is deleted
Topic  test  is created
2021-08-23 17:00:57,951	INFO services.py:1264 -- View the Ray dashboard at http://127.0.0.1:8265
(pid=19981) Consumer  04c698a5-db3a-4da9-86df-cd7d6fb7dc6d
(pid=19981) Assignment: [TopicPartition{topic=test,partition=0,offset=-1001,error=None}, TopicPartition{topic=test,partition=1,offset=-1001,error=None}, TopicPartition{topic=test,partition=2,offset=-1001,error=None}, TopicPartition{topic=test,partition=3,offset=-1001,error=None}, TopicPartition{topic=test,partition=4,offset=-1001,error=None},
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

As you can see from the results, the execution does the following:

1.  deletes and recreates the topic *test*.

2.  creates a consumer listening to all of the partitions of a topic (we are running a single consumer here).

3.  Messages, that are delivered and consequently processed from different partitions, but are always read by the same consumer.

## Scaling our implementation

Now that everything is working, let’s see how to scale our implementation. As discussed earlier in this chapter, the basic approach to scale an application that reads from Kafka is to increase the number of Kafka consumers (assuming that the topic has enough partitions). Luckily the code ([Example 6-4](#ch06.xhtml_ch6_bringing-it-all-together)) already supports this, so we can easily increase the number of consumers by setting `n_consumer=5`. Once this update is done, re-running of the code will produce the output that looks as follows ([Example 6-6](#ch06.xhtml_execution-results-five-cons)).

##### Example 6-6\. Execution results for five consumers

```
Topic  test  is deleted
Topic  test  is created
2021-08-23 17:15:12,353	INFO services.py:1264 -- View the Ray dashboard at http://127.0.0.1:8265
(pid=20100) Message delivered to topic  test  partition  8  offset 0
(pid=20100) Message delivered to topic  test  partition  2  offset 0
(pid=20103) Consumer  9e2773d4-f006-4d4d-aac3-fe75ed27f44b
(pid=20103) Assignment: [TopicPartition{topic=test,partition=0,offset=-1001,error=None}, TopicPartition{topic=test,partition=1,offset=-1001,error=None}]
(pid=20107) Consumer  bdedddd9-db16-4c24-a7ef-338e91b4e100
(pid=20107) Assignment: [TopicPartition{topic=test,partition=4,offset=-1001,error=None}, TopicPartition{topic=test,partition=5,offset=-1001,error=None}]
(pid=20101) Consumer  d76b7fad-0b98-4e03-92e3-510aac2fcb11
(pid=20101) Assignment: [TopicPartition{topic=test,partition=6,offset=-1001,error=None}, TopicPartition{topic=test,partition=7,offset=-1001,error=None}]
(pid=20106) Consumer  e3d181af-d095-4b7f-b3d6-830299c207a8
……………………………………………………………………………………..
(pid=20100) Message delivered to topic  test  partition  8  offset 1
(pid=20104) Consumer  5ef01543-a1be-46c3-a5ab-735c42851d58 new message: topic= test  partition= 8  offset= 2  key= 100
(pid=20104) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 388}
(pid=20100) Message delivered to topic  test  partition  8  offset 2
(pid=20107) Consumer  bdedddd9-db16-4c24-a7ef-338e91b4e100 new message: topic= test  partition= 5  offset= 0  key= 12
(pid=20107) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 214}
(pid=20100) Message delivered to topic  test  partition  5  offset 0
(pid=20103) Consumer  9e2773d4-f006-4d4d-aac3-fe75ed27f44b new message: topic= test  partition= 1  offset= 0  key= 3
(pid=20103) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 499}
(pid=20100) Message delivered to topic  test  partition  1  offset 0
(pid=20101) Consumer  d76b7fad-0b98-4e03-92e3-510aac2fcb11 new message: topic= test  partition= 6  offset= 0  key= 49
(pid=20101) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 914}
(pid=20100) Message delivered to topic  test  partition  6  offset 0
(pid=20104) Consumer  5ef01543-a1be-46c3-a5ab-735c42851d58 new message: topic= test  partition= 8  offset= 3  key= 77
(pid=20104) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 443}
(pid=20100) Message delivered to topic  test  partition  8  offset 3
(pid=20103) Consumer  9e2773d4-f006-4d4d-aac3-fe75ed27f44b new message: topic= test  partition= 1  offset= 1  key= 98
(pid=20103) {'name': 'john', 'favorite_color': 'blue', 'favorite_number': 780}
……………………………………………………….
```

Here, unlike [Example 6-5](#ch06.xhtml_execution-results-single-cons), five Kafka consumers start each listening on 2 partitions (remember our topic uses ten partitions). You can also see that as messages are delivered on different partitions they are being processed by different consumer instances. So we can scale our Kafka applications manually, but what about autoscaling?

Unlike native Kubernetes auto scalers, for example, [Keda](https://keda.sh/), which scales consumers based on the [queue depth](https://faun.pub/event-driven-autoscaling-for-kubernetes-with-kafka-keda-d68490200812), Ray uses a different [approach](https://www.anyscale.com/blog/serverless-kafka-stream-processing-with-ray). Instead of bringing up and down Kafka consumers, Ray uses a fixed number of consumers and spreads them across nodes (adding nodes if required). This gives better performance for each consumer but still runs into issues when there are not enough partitions. Now that you know how to integrate Ray with Kafka let’s discuss how you can use this technique for building streaming applications.

# Building stream processing applications with Ray

There are two important classes of stream processing:

*   *Stateless stream processing*, where each event is handled completely independently from any previous events or mutable shared state. Given an event, the stream processor will treat it exactly the same way every time, no matter what data arrived beforehand or the state of the execution.

*   *Stateful stream processing*, which means that a “state” is shared between events and can influence the way current events are processed. The state, in this case, can be a result of previous events or produced by an external system, controlling stream processing.

Stateless stream processing implementations are typically simple and straightforward, They require an extension of the *start* method of the Kafka consumer ([Example 6-2](#ch06.xhtml_kafka-consumer-actor)) to implement any required transformation of the incoming messages. The result of these transformations can be sent either to different Kafka topics or to any other part of the code. An example stateless a streaming application can be found [here](https://www.anyscale.com/blog/serverless-kafka-stream-processing-with-ray).

Implementing stateful stream processing is typically more involved. Let’s take a look at different options for implementing stateful stream processing based on [dynamically controlled streams](https://www.lightbend.com/blog/serve-machine-learning-models-dynamically-controlled-streams).

## Implementing stateful stream processing

Our sample implementation uses the heater controller example^([9](#ch06.xhtml_idm45991290045232)) which consists of the following:

*   There is a constant stream of temperature measurements from the sensor.

*   The thermostat settings are defined as the desired temperature Td and ∆t

*   The thermostat settings can arrive at any point.

*   When the temperature falls below Td - ∆t, an implementation sends a signal to the heater to start.

*   When the temperature goes above Td + ∆t a signal is sent to the heater to stop.

*   A very simple “heater model” is used here, where temperature increases by 1 degree every N(configurable) minutes when the heater is on and decreases by 1 degree every M(configurable) minutes when it is off.

The following are simplifications that we made to the original example:

*   Instead of using Protobuf marshaling, we are using JSON marshaling (the same as in the previous examples), which allows us to marshall/unmarshall Python dictionary messages generically.

*   To simplify our implementation, instead of using two queues as in the original sample we are using a single queue containing both control and sensor messages, discriminating between the two as we receive them. Although it works in our toy example, it might not be a good solution in a real-life implementation with a large volume of messages, because it can slow down sensor message processing.

With these simplifications in place, we will here demonstrate two approaches to implement stateful stream processing with Ray - a key-based approach and a key independent one.

### Key-based approach

Many stateful streaming applications rely on Kafka message keys. Remember that Kafka partitioning uses the key hash to determine which partition a message is written to. This means that Kafka guarantees that all of the messages with the same key are always picked up by the same consumer. In this case, it is possible to implement stateful stream processing locally on the Kafka consumer that receives them. Because the consumer is implemented as a Ray Actor, Ray keeps track of the data inside the actor.^([10](#ch06.xhtml_idm45991290031968))

For this implementation, we created a small heater simulator program that you can find in the [accompanying Github project](https://github.com/scalingpythonml/scalingpythonml/tree/master/ray_examples/streaming/stateful_streaming)^([11](#ch06.xhtml_idm45991290030032)) that publishes and gets data based on the heater ID.^([12](#ch06.xhtml_idm45991290029168)) With this in place you can implement the temperature controller as follows ([Example 6-7](#ch06.xhtml_impl_temp_controller)).

##### Example 6-7\. Implementation of temperature controller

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

    # Process new message
    def process_new_message(self, message: dict):
        if 'measurement' in message:    # measurement request
            self.process_sensor_data(message)
        else:                           # temp set request
            self.set_temperature(message)

    # set new temperature
    def set_temperature(self, setting: dict):
        desired = setting['temperature']
        updelta = setting['up_delta']
        downdelta = setting['down_delta']
        print(f'Controller {self.id} new temperature setting {desired} up delta {updelta} '
              f'down delta {downdelta}')
        self.current_setting = desired
        self.up_delta = updelta
        self.down_delta = down_delta

    # Process new measurements
    def process_sensor_data(self, sensor: dict) ->bool:
        if self.current_setting is not None:           # desired temperature is set, otherwise ignore
            # calculate desired action
            measurement = sensor['measurement']
            action = Action.NONE
            if measurement > (self.current_setting + self.up_delta):
                action = Action.ON
            if measurement < (self.current_setting - self.down_delta):
                action = Action.OFF
            if action != Action.NONE and self.previous_command != action:  # new action
                self.previous_command = action
                # publish new action to kafka
                return True
            else:
                return False
        else:
            return False
```

The implementation is a Python class with the following methods:

*   A constructor taking Kafka producer actor ([Example 6-1](#ch06.xhtml_kafka-producer-actor)), that is used by this class to write control data to Kafka and an ID - an ID of this temperature controller (which is the same as heater device ID).

*   The erocess_new_message method that receives messages and depending on their contents calls either *set_temperature* or *process_sensordata*.

*   The set_temperature method is processing a new set temperature method from the thermostat. This message contains the new desired temperature along with additional heater-specific parameters - temperature intervals where controls are ignored.

*   The process_sensordata method which handles the temperature control. If the desired temperature is set, then it compares the current temperature with the desired one and calculates the desired control (heater on/off). To avoid resending the same control over and over again, this method additionally compares the calculated control value with the current (cached) and only submits a new control value if it has changed.

Because Kafka calculates partitions based on the key hash, the same partition can serve many keys. To manage multiple keys per partition we introduced a *TemperatureControllerManager* class whose purpose is to manage individual temperature controllers ([Example 6-8](#ch06.xhtml_impl_temp_contr_manager))

##### Example 6-8\. Implementation of temperature controller manager

```
class TemperatureControllerManager:
   def __init__(self, producer: KafkaProducer):
       self.controllers = {}
       self.producer = producer

   def process_controller_message(self, key: str,  request: dict):
       if not key in self.controllers:   # create a new controller
           print(f'Creating a new controller {controller_id}')
           controller = TemperatureController(producer=self.producer, id=key)
           self.controllers[key] = controller
       self.controllers[key].process_new_message(request)
```

This implementation is based on a dictionary keeping track of temperature controllers based on their IDs. The class provides 2 methods:

*   The constructor taking Kafka producer actor ([Example 6-1](#ch06.xhtml_kafka-producer-actor)). The constructor then creates a new empty dictionary of the individual temperature controllers.

*   The process_controller_message function that takes every new message received by the “local” Kafka consumer and, based on a key, decides if a required temperature controller exists. If it is not, a new temperature controller is created and stores a reference to it. After it finds or creates the controller, it then passes the message to it for processing.

To link this implementation to the Kafka consumer, we do need to modify the Kafka consumer ([Example 6-2](#ch06.xhtml_kafka-consumer-actor)) a little bit ([Example 6-9](#ch06.xhtml_int_kafka_cons_temp_con)).

##### Example 6-9\. Integrating Kafka consumer with temperature controller manager

```
@ray.remote
class KafkaConsumer:
   def __init__(self, producer: KafkaProducer, group: str = 'ray', broker: str = 'localhost:9092', topic: str = 'sensor', restart: str = 'earliest'):
       from confluent_kafka import Consumer
       import logging
       # Configuration
       consumer_conf = {'bootstrap.servers': broker,   # bootstrap server
                'group.id': group,                      # group ID
                'session.timeout.ms': 6000,            # session tmout
                'auto.offset.reset': restart}          # restart

       # Create Consumer instance
       self.consumer = Consumer(consumer_conf)
       self.topic = topic
       self.callback = TemperatureControllerManager(producer).process_controller_message

   def start(self):
       self.run = True
       def print_assignment(consumer, partitions):
       	print(f'Assignment: {partitions}')

       # Subscribe to topics
       self.consumer.subscribe([self.topic], on_assign = print_assignment)
       while self.run:
       	msg = self.consumer.poll(timeout=1.0)
       	if msg is None:
                 continue
       	If msg.error():
                  print(f'Consumer error: {msg.error()}')
           	    continue
       	else:
           	    # Proper message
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

A couple of notable differences between this and the original implementations are:

*   The constructor takes an additional parameter - the Kafka producer, which is used internally to create a *temperature controller manager* as part of the actor’s initialization.

*   For every incoming message, in addition to printing it out, we are invoking the temperature *controller manager* to process it.

With these changes in place, you can implement the main program, similar to [Example 6-4](#ch06.xhtml_ch6_bringing-it-all-together)^([13](#ch06.xhtml_idm45991289927280)) and start an execution. The partial execution result (in [Example 6-10](#ch06.xhtml_contr_execution_results)) shows the output of processing:

##### Example 6-10\. Controller execution results

```
(pid=29041) New message: topic= sensor  partition= 9  offset= 18
(pid=29041) key  1234  value  {'measurement': 44.99999999999996}
(pid=29041) New message: topic= sensor  partition= 9  offset= 19
(pid=29041) key  1234  value  {'measurement': 45.16666666666662}
(pid=29041) New message: topic= sensor  partition= 9  offset= 20
(pid=29041) key  1234  value  {'measurement': 45.333333333333286}
(pid=29041) New message: topic= sensor  partition= 9  offset= 21
(pid=29041) key  1234  value  {'measurement': 45.49999999999995}
(pid=29041) New message: topic= sensor  partition= 9  offset= 22
(pid=29041) key  1234  value  {'measurement': 45.666666666666615}
(pid=29041) New message: topic= sensor  partition= 9  offset= 23
(pid=29041) key  1234  value  {'measurement': 45.83333333333328}
(pid=29041) New message: topic= sensor  partition= 9  offset= 24
(pid=29041) key  1234  value  {'measurement': 45.99999999999994}
(pid=29041) New message: topic= sensor  partition= 9  offset= 25
(pid=29041) key  1234  value  {'measurement': 46.16666666666661}
(pid=29040) Message delivered to topic  heatercontrol  partition  9  offset 0
(pid=29041) New message: topic= sensor  partition= 9  offset= 26
(pid=29041) key  1234  value  {'measurement': 46.08333333333327}
(pid=29041) New message: topic= sensor  partition= 9  offset= 27
(pid=29041) key  1234  value  {'measurement': 45.999999999999936}
(pid=29041) New message: topic= sensor  partition= 9  offset= 28
(pid=29041) key  1234  value  {'measurement': 45.9166666666666}
(pid=29041) New message: topic= sensor  partition= 9  offset= 29
(pid=29041) key  1234  value  {'measurement': 45.833333333333265}
(pid=29041) New message: topic= sensor  partition= 9  offset= 30
(pid=29041) key  1234  value  {'measurement': 45.74999999999993}
```

This listing shows the behavior of the controller when the temperature is around the desired value (45 degrees). As expected the temperature keeps growing until it gets above 46 degrees (temperature intervals where controls are ignored is 1 degree). When the measurement is 46.16666666666661 the new message is sent to the heater to switch off and the temperature starts to decrease. Also looking at this listing we can see that the requests are always delivered to the same partition (they have the same key).

A key-based approach is a good option for many real world implementations. The advantage of this approach is that all of the data processing is done locally - inside the same Kafka consumer actor.

There are two potential pitfalls of such implementations:

*   As the number of keys grows it is necessary to ensure that the keys are evenly distributed across Kafka topic partitions. Ensuring this key distribution can sometimes require additional key design procedures, but the default hashing is often sufficient.

*   Execution locality can become a problem when executions are CPU and memory expensive. Because all the executions are part of the Kafka consumer actor, its scaling can become insufficient for keeping up with high-volume traffic

Some of these drawbacks can be rectified in a key independent approach.

### Key independent approach

The difference of this approach compared to the previous one is that both the temperature controller ([Example 6-8](#ch06.xhtml_impl_temp_contr_manager)) and temperature controller manager ([Example 6-9](#ch06.xhtml_int_kafka_cons_temp_con)) are converted from Python objects to [Ray actors](https://github.com/scalingpythonml/scalingpythonml/blob/master/streaming/persistent_ray/round_robin/ray_kafka_persistent.py). By doing this both become individually addressable and can be located anywhere.^([14](#ch06.xhtml_idm45991289639872)) Such an approach loses execution locality (which can lead to a slight execution time increase), but can improve overall scalability of the solution (each actor can run on a separate node). If necessary, you can improve scalability even further by leveraging an actor’s pool (described in chapter 4) and thus allowing Ray to split execution to even more nodes.

# Going beyond Kafka

In this chapter you have learned how to use Ray’s native capabilities to implement streaming by directly integrating Ray with Kafka. What if you need to use a different messaging infrastracture? If your favorite communication backbone provides Python APIs, you can integrate it with Ray, similar to the Kafka integration described above.

Another option, as mentioned in the beginning of this chapter, is to use an external library, for example, project [Rayvens](https://github.com/project-codeflare/rayvens), which internally leverages [Apache Camel](https://camel.apache.org/) (a generic integration framework) to make it possible to use a wide range of messaging backbones. You can find a description of the supported messaging backbones and an example of their usage [here](https://medium.com/codeflare/accessing-hundreds-of-event-sources-and-sinks-with-rayvens-17f3ff45d92).

Similar to the Kafka integration described above, under the hood, Rayvens is implemented as a set of Ray actors. The Rayvens base class Stream is a stateless, serializable, wrapper around the Stream Ray actor class which is responsible for keeping track of the current Rayvens state (see chapter 4 for using actors to manage global variables), including currently defined sources and sinks and their connectivity. Stream class hides the remote nature of a Stream actor and implement wrappers that are internally implementing all communications with the underlying remote actor. If you want more control (in terms of execution timing), it is possible to invoke methods directly on the stream actor. The stream actor will be reclaimed when the original stream handle goes out of scope.

As Rayvens is based on Camel, it requires a setting of Camel to make it work. Ravens supports two main options of Camel usage:

*   Local mode: in this mode Camel source or sink run in the same execution context as the stream actor which is attached to using the Camel client: same container, same virtual or physical machine.

*   Operator mode: in this case Camel source or sink run inside a Kubernetes cluster relying on the Camel operator to manage dedicated Camel pods.

# Conclusion

In this chapter, you have learned one option to use Ray for implementing streaming. You first learned the basics of Kafka - the most popular streaming application backbone used today - and some different ways to integrate it with Ray. You then learned how to scale Kafka-based applications with Ray. We have also outlined implementation approaches for both stateless and stateful streaming applications with Ray that you can use as a foundation for your custom implementations.

Finally, we briefly discussed alternatives to using Kafka as transport, including Rayvens - a general-purpose integration framework based on Apache Camel, that can be used for integration of a wide variety of streaming backbones. You can use this discussion to decide how to implement your specific transports.

In the next chapter, we will introduce Ray’s microservices framework implementation and its usage for model serving implementation.

^([1](#ch06.xhtml_idm45991290200032-marker)) We use the overloaded term real-time to mean processing the data as it arrives within some latency constraints

^([2](#ch06.xhtml_idm45991290169808-marker)) Other examples of distributed Log implementation are [Apache Bookkeeper](http://bookkeeper.apache.org/distributedlog/), [Apache Pulsar](https://pulsar.apache.org/), and [Pravega](https://pravega.io/).

^([3](#ch06.xhtml_idm45991290165840-marker)) Both key and value are optional, an empty value can be used to tombstone an existing value.

^([4](#ch06.xhtml_idm45991290161520-marker)) Although we tend to think about infinite logs, in reality a Kafka log is limited to the amount of disk space available to the corresponding Kafka server. As a result, Kafka introduces [log retention and cleanup policies](https://medium.com/@sunny_81705/kafka-log-retention-and-cleanup-policies-c8d9cb7e09f8), which prevent logs from growing indefinitely and consequently crashing Kafka servers. As a result, when we are talking about log replay in a production system, we are talking about replay within a retention window.

^([5](#ch06.xhtml_idm45991290153728-marker)) Refer to this nice [presentation](https://www.confluent.io/events/kafka-summit-europe-2021/capacity-planning-your-kafka-cluster/) on Kafka capacity planning and more. Kafka is also available as a serverless product from vendors such as ConfluentCloud.

^([6](#ch06.xhtml_idm45991290138144-marker)) For a simple example of using Python Kafka APIs see [Github](https://github.com/scalingpythonml/scalingpythonml/tree/master/ray_examples/streaming/just_kafka)

^([7](#ch06.xhtml_idm45991290125536-marker)) For another example of the same approach, see this [blog post](https://www.anyscale.com/blog/serverless-kafka-stream-processing-with-ray),

^([8](#ch06.xhtml_idm45991290104080-marker)) Allowed values for reset are *earliest* which automatically reset the offset to the beginning of the log, and *latest* which automatically resets the offset to the latest offset processed by the consumer group.

^([9](#ch06.xhtml_idm45991290045232-marker)) This example is adapted from [here](https://www.lightbend.com/blog/serve-machine-learning-models-dynamically-controlled-streams)

^([10](#ch06.xhtml_idm45991290031968-marker)) As described in chapter 4, Ray’s actors are not persistent, and as a result in the case of node failures, the actor state will be lost. We can implement persistence here as described in Chapter 4 to overcome this.

^([11](#ch06.xhtml_idm45991290030032-marker)) Note usage of threading to ensure that Kafka consumer is running forever without interference with measurement computations.

^([12](#ch06.xhtml_idm45991290029168-marker)) Again, this is a simplification we made for our toy example; in real implementations, every request to the temperature controller should contain replyTo topic, thus ensuring that any replies will get to the correct instance of the heater.

^([13](#ch06.xhtml_idm45991289927280-marker)) You can find the complete code for this implementation [here](https://github.com/scalingpythonml/scalingpythonml/blob/master/streaming/persistent_ray/keyed/keyed_ray_kafka_persistent.py)

^([14](#ch06.xhtml_idm45991289639872-marker)) Complete code for this example can be found [here](https://github.com/scalingpythonml/scalingpythonml/tree/master/streaming/persistent_ray/round_robin)

# Chapter 7\. Implementing Microservices

Initially, Ray was created as a framework for implementing [Reinforcement Learning](https://en.wikipedia.org/wiki/Reinforcement_learning) but gradually morphed into a full-fledged serverless platform. Similarly, initially introduced as a [better way to serve ML models](https://medium.com/distributed-computing-with-ray/machine-learning-serving-is-broken-f59aff2d607f), [Ray Serve](https://docs.ray.io/en/master/serve/index.html) has recently evolved into a full-fledged microservices framework. In this chapter, you will learn how you can use Ray Serve for implementing a general-purpose microservice framework and how to use this framework for model serving.

Complete code of all examples used in this chapter can be found on [Github](https://github.com/scalingpythonml/scalingpythonml/tree/master/ray_examples/serving).

# Microservice architecture in Ray

Ray microservice architecture (Ray Serve) is implemented on top of Ray by leveraging [Ray actors](https://docs.ray.io/en/master/actors.html#actor-guide). There are three kinds of actors that are created to make up a Serve instance:

*   **Controller**: A global actor unique to each Serve instance that manages the control plane. It is responsible for creating, updating, and destroying other actors. Serve API calls like creating or getting a deployment to make remote calls to the Controller.

*   **Router**: There is one router per node. Each router is a [Uvicorn HTTP server](https://www.uvicorn.org/) that accepts incoming requests, forwards them to replicas, and responds once they are completed.

*   **Worker Replica**: Worker replicas execute the user-defined code in response to a request. Each replica processes individual requests from the routers.

A user-defined code is implemented using a Ray [deployment](https://docs.ray.io/en/master/serve/core-apis.html) - an extension of a Ray Actor with additional features.

We will start by examining the deployment itself.

## Deployment

The central concept in Ray Serve is deployment, defining business logic that will handle incoming requests and the way this logic is exposed over HTTP or in Python. Let’s start with a very simple deployment implementing a temperature controller ([Example 7-1](#ch07.xhtml_ch07_ex1)).

##### Example 7-1\. Temperature controller deployment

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
```

The implementation is decorated by a `@serve.deployment` annotation, which tells Ray that this is a deployment. This deployment implements a single method: `__call__`. This method has a special meaning in deployment - it is invoked via HTTP (see below). It is a class method taking a [Starlette Request](https://www.starlette.io/requests/), which provides a convenient interface for the incoming HTTP request. In the case of temperature controller, the request contains two parameters - temperature itself and conversion type.

Once the deployment is defined, you need to deploy it using the following code `Converter.deploy()`, similar to `.remote()` when deploying an actor.

Once deployed, you can immediately access it via an HTTP interface ([Example 7-2](#ch07.xhtml_ch07_ex2)).

##### Example 7-2\. Accessing Converter over HTTP

```
print(requests.get("http://127.0.0.1:8000/Converter?temp=100.0&type=CF").text)
print(requests.get("http://127.0.0.1:8000/Converter?temp=100.0&type=FC").text)
print(requests.get("http://127.0.0.1:8000/Converter?temp=100.0&type=CC").text)
```

Note here that we are using URL parameters (query strings) to specify parameters. Also because the services are exposed externally via HTTP the requester can run anywhere, including code that is running outside of Ray.

The results of this invocation are presented below ([Example 7-3](#ch07.xhtml_ch07_ex3)).

##### Example 7-3\. Results of HTTP invocations of deployment

```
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

In addition to being able to invoke a deployment over HTTP, you can also invoke it directly using Python. In order to do this, you need to get a `handle` to the deployment and then use it for invocation ([Example 7-4](#ch07.xhtml_ch07_ex4)).

##### Example 7-4\. Invoking a deployment via a handle

```
handle = Converter.get_handle()
print(ray.get(handle.remote(Request({"type": "http", "query_string": b"temp=100.0&type=CF"}))))
print(ray.get(handle.remote(Request({"type": "http", "query_string": b"temp=100.0&type=FC"}))))
print(ray.get(handle.remote(Request({"type": "http", "query_string": b"temp=100.0&type=CC"}))))
```

Note that in the code above we are manually creating `starlette` requests by specifying the request type and a query string.

Once executed, this code returns the same results as above ([Example 7-3](#ch07.xhtml_ch07_ex3)). This example is using the same method `__call__` for both HTTP and Python requests. Although this works, the [best practice](https://docs.ray.io/en/master/serve/http-servehandle.html#servehandle-calling-deployments-from-python) is to implement additional methods for Python invocation to avoid the usage of `Request` objects in the Python invocation. In our example, we can extend our initial deployment ([Example 7-1](#ch07.xhtml_ch07_ex1)) with additional methods for Python invocations ([Example 7-5](#ch07.xhtml_ch07_ex5)).

##### Example 7-5\. Implementing additional methods for Python invocation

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

With these additional methods in place, Python invocations can be significantly simplified ([Example 7-6](#ch07.xhtml_ch07_ex6)).

##### Example 7-6\. Using additional methods for handle-based invocation

```
print(ray.get(handle.celcius_fahrenheit.remote(100.0)))
print(ray.get(handle.fahrenheit_celcius.remote(100.0)))
```

Note that here, unlike [Example 7-4](#ch07.xhtml_ch07_ex4), which is using the default method `__call__`, invoke methods are explicitly specified (instead of putting request type in the request itself, request type here is implicit - it’s a method name).

Ray offers two types of handles: synchronous and asynchronous. `Sync` flag `Deployment.get_handle(..., sync=True|False)` can be used to specify a handle type.

*   The default handle is synchronous. In this case, calling `handle.remote()` returns a Ray `ObjectRef`.

*   To create an asynchronous handle set `sync=False`. Async handle invocation is asynchronous and you will have to use `await` to get a Ray `ObjectRef`. To use `await`, you have to run `deployment.get_handle` and `handle.remote` in the Python `asyncio` event loop.

We will demonstrate the usage of async handles later in this chapter.

Finally, deployments can be updated by simply modifying the code or configuration options and calling deploy() again.

In addition to HTTP and direct Python invocation, described here, you can also use the Python APIs for invoking deployment using Kafka (see chapter 6 for Kafka integration approach).

Now that you know the basics of Deployment, let’s take a look at additional capabilities available for deployments.

## Additional deployment capabilities

Additional deployment capabilities are provided in three different ways:

*   Adding parameters to annotations

*   Using FastAPI HTTP Deployments

*   Via Deployment composition

Of course, you can combine all three to achieve your goals. Let’s take a close look at the options provided by each of the approaches.

### Adding parameters to annotations

The `@serve.deployment` annotation can take several [parameters](https://docs.ray.io/en/master/serve/core-apis.html), the most widely used being the number of replicas and resource requirements.

#### Improving scalability with resource replicas

By default, deployment.deploy() creates a single instance of a deployment. By specifying the number of replicas in `@serve.deployment` you can scale out a deployment to many processes. When the requests are sent to such a replicated deployment, Ray uses round-robin scheduling to invoke individual replicas. You can modify [Example 7-1](#ch07.xhtml_ch07_ex1) to add a number of replicas and ID for individual instances ([Example 7-7](#ch07.xhtml_ch07_ex7)).

##### Example 7-7\. Scaling deployment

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

Now the usage of either HTTP or handle based invocation produces the following result ([Example 7-8](#ch07.xhtml_ch07_ex8)).

##### Example 7-8\. Invoking scaled deployment

```
{'Deployment': '1dcb0b5b-b4ec-49cc-9673-ffbd57362a0d', 'Fahrenheit temperature': 212.0}
{'Deployment': '4dc103c8-d43c-4391-92e0-4e501d01aab9', 'Celsius temperature': 37.77777777777778}
{'Deployment': '0022de58-4e28-41a1-8073-85cdb4193daa', 'Unknown conversion code': 'CC'}
```

Looking at this result you can see that every request is processed by a different deployment instance (different ID).

This is manual scaling of deployment. What about autoscaling? Similar to the autoscaling of Kafka listeners (discussed in the previous chapter ), Ray’s approach to autoscaling is different from the one taken by Kubernetes natively (see, for example, [Knative](https://knative.dev/docs/)). Instead of creating a new instance, Ray’s auto-scaling approach is to create more nodes and redistribute deployments appropriately.

If your deployments begin to exceed ~3k requests per second you should also scale the HTTP ingress to Ray. By default, the ingress HTTP server is only started on the head node, but you can also start an HTTP_server on every node using `serve.start(http_options={“location”: “EveryNode”})`. If you scale the number of HTTP ingress, you will also need to deploy a load balancer, available from your cloud provider or installed locally.

#### Resource requirements for deployments

You can request specific resource requirements in `@serve.deployment`. For example, two cpus and 1 GPU would be:

```
@serve.deployment(ray_actor_options={"num_cpus": 2, "num_gpus": 1})
```

Another very useful parameter of `@serve.deployment` is `route_prefix`. As you can see from the HTTP access example ([Example 7-2](#ch07.xhtml_ch07_ex2)) the default prefix is the name of the Python class used in this deployment. Using `route_prefix`, for example:

```
@serve.deployment(route_prefix="/converter")
```

allows you to explicitly specify a prefix used by HTTP requests.

Additional configuration parameters are described [here](https://docs.ray.io/en/master/serve/core-apis.html).

### Implementing Request Routing with FastAPI HTTP

Although the initial example of a temperature converter deployment ([Example 7-1](#ch07.xhtml_ch07_ex1)) works fine, it is not very convenient to use. The issue is that you need to specify the transformation type with every request. A better approach is to have two separate endpoints (URLs) for the API - one for Celsius to Fahrenheit transformation and one for Fahrenheit to Celsius transformation. You can achieve this by leveraging serve [integration](https://docs.ray.io/en/master/serve/http-servehandle.html) with [FastAPI](https://fastapi.tiangolo.com/). With this, you can rewrite your temperature converter ([Example 7-1](#ch07.xhtml_ch07_ex1)) as follows ([Example 7-9](#ch07.xhtml_ch07_ex9)).

##### Example 7-9\. Implementing multiple HTTP APIs in a deployment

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

Note that here, we have introduced two different HTTP accessible APIs with two different URLs (effectively converting the second query string parameter to a set of URLs) - one per conversion type (we also leverage the `route_prefix` parameter described above). This can simplify HTTP access ([Example 7-10](#ch07.xhtml_ch07_ex10)) compared to the original one ([Example 7-2](#ch07.xhtml_ch07_ex2)).

##### Example 7-10\. Invoking deployment with multiple HTTP endpoints

```
print(requests.get("http://127.0.0.1:8000/converter/cf?temp=100.0&").text)
print(requests.get("http://127.0.0.1:8000/converter/fc?temp=100.0").text)
```

Additional features provided through FastAPI implementation include variable routes, automatic type validation, dependency injection (e.g., for database connections), [security support](https://fastapi.tiangolo.com/tutorial/security/), and more. Refer to FastAPI [documentation](https://fastapi.tiangolo.com/) on how to use these features.

### Deployment composition

Deployments can be built as a composition of other deployments. This allows for building very powerful deployment pipelines.

Let’s take a look at the specific example - [canary deployment](https://harness.io/blog/continuous-verification/blue-green-canary-deployment-strategies/). In this deployment strategy, you deploy a new version of your code/model in a limited fashion to see how it behaves. You can easily build this type of deployment using deployment composition. We will start by defining and deploying two very simple deployments ([Example 7-11](#ch07.xhtml_ch07_ex11)).

##### Example 7-11\. Basic deployments used for canary deployment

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

Those deployments take any data and return a string - `"result": "version1"` for deployment one and `"result": “version2"` for deployment two. You can combine these two deployments by implementing a canary deployment ([Example 7-12](#ch07.xhtml_ch07_ex12)).

##### Example 7-12\. Canary deployment

```
@serve.deployment(route_prefix="/versioned")
class Canary:
   def __init__(self, canary_percent):
       from random import random
       self.version_one = version_one.get_handle()
       self.version_two = version_two.get_handle()
       self.canary_percent = canary_percent

   # This method can be called concurrently!
   async def __call__(self, request):
       data = await request.body()
       if(random() < self.canary_percent):
           return await self.version_one.remote(data=data)
       else:
           return await self.version_two.remote(data=data)
```

This deployment illustrates several things. First, it demonstrates a constructor with parameters, which is very useful for deployment, allowing a single definition to be deployed with different parameters. The other thing that we did here is defining __call__ function as async, to process queries concurrently. The implementation of the `__call__` function is very simple - generate a new random number and, depending on its value and a value of `canary_percent`, you will invoke either version1 or version2 deployment.

Once the Canary model is deployed (using command: `Canary.deploy(.3)`, you can invoke it using HTTP. The result of invoking canary deployment ten times is shown in the [Example 7-13](#ch07.xhtml_ch07_ex13).

##### Example 7-13\. Results of the Canary deployment invocation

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

As you can see here, the canary model works fairly well and does exactly what you need.

Now that you know how to build and use Ray-based microservices, let’s see how you can use them for model serving.

# Using Ray Serve for model serving

In a nutshell, serving a model is no different than any other microservice (we will talk about specific model serving requirements later in this chapter). As long as you can get a machine-learning generated model in some shape or form ([pickle format](https://docs.python.org/3/library/pickle.html), straight Python code, binary format along with Python library for its processing, etc) compatible with Ray’s runtime, you can use this model to process inference requests. Let’s start with a simple example of model serving.

## Simple model service example

One of the popular model learning applications is red wine quality prediction, based on this [Kaggle dataset](https://www.kaggle.com/uciml/red-wine-quality-cortez-et-al-2009). There are numerous publications using this dataset to build ML implementation of wine quality, for example [here](https://www.analyticsvidhya.com/blog/2021/04/wine-quality-prediction-using-machine-learning/), [here](https://towardsdatascience.com/red-wine-quality-prediction-using-regression-modeling-and-machine-learning-7a3e2c3e1f46), and [here](https://towardsdatascience.com/predicting-wine-quality-with-several-classification-techniques-179038ea6434). For our example we have built several classification models for the red wine quality dataset, following this [article](https://towardsdatascience.com/predicting-wine-quality-with-several-classification-techniques-179038ea6434) (the actual code is in [Github](https://github.com/scalingpythonml/scalingpythonml/blob/master/ray_examples/serving/modelserving/wine_quality.py)). The code uses several different techniques for building a classification model of the red wine quality including:

*   [Decision trees](https://en.wikipedia.org/wiki/Decision_tree)

*   [Random forest](https://en.wikipedia.org/wiki/Random_forest)

*   [Ada boost](https://en.wikipedia.org/wiki/AdaBoost)

*   [Gradient boost](https://en.wikipedia.org/wiki/Gradient_boosting)

*   [XGBoost](https://en.wikipedia.org/wiki/XGBoost)

All implementations leverage the Scikit-learn Python library, which allows you to generate a model and export it using Pickle. When validating the models we saw the best results from Random forest, Gradient boost, and XGBoost, so we saved only these models locally (generated models are available in [Github](https://github.com/scalingpythonml/scalingpythonml/tree/master/ray_examples/serving/modelserving)). With the models in place, you can use a simple deployment that allows serving red wine quality model using Random forest classification ([Example 7-14](#ch07.xhtml_ch07_ex14)).

##### Example 7-14\. Implementing model serving using Random forest classification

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

This deployment has three methods:

*   `Constructor`, which loads a model and stores it locally. Note that here we are using model location as a parameter so that we can redeploy this deployment when a model changes

*   `__call__` method invoked by HTTP requests. This method retrieves the features (as a dictionary) and invokes the serve method for the actual processing. By defining it as async, it can process multiple requests simultaneously.

*   `Serve` method that can be used to invoke deployment via a handle. It converts the incoming dictionary into a vector and calls the underlying model for inference.

Once the implementation is deployed, it can be used for model serving. If invoked via HTTP, it takes a JSON string as a payload, for invocation using handle request is submitted via dictionary. Implementations for [XGBoost](https://github.com/scalingpythonml/scalingpythonml/blob/master/serving/modelserving/model_server_xgboost.py) and [Gradient boost](https://github.com/scalingpythonml/scalingpythonml/blob/master/serving/modelserving/model_server_grboost.py) look pretty much the same, with the exception that a generated model in these cases takes a two-dimensional array instead of a vector, so you need to do this transformation before invoking the model.

Additionally, you can take a look at Ray’s documentation for serving other types of models - [Tensorflow](https://docs.ray.io/en/master/serve/tutorials/tensorflow.html), [PyTorch](https://docs.ray.io/en/master/serve/tutorials/pytorch.html), etc.

Now that you know how to build a simple model serving implementation, the question is whether Ray-based microservices are a good platform for model serving.

## Considerations for model serving implementations

When it comes to model serving, there are a few specific requirements that are important in this case. A good definition of model serving specific requirements can be found [here](https://learning.oreilly.com/library/view/kubeflow-for-machine/9781492050117/). :

1.  The implementation has to be flexible. It should allow for your training to be implementation-agnostic (i.e TensorFlow versus PyTorch, vs Scikit-Learn). For an inference service invocation, it should not matter if the underlying model was trained using PyTorch, Scikit-learn, or TensorFlow - the service interface should be shared so that the user’s API remains consistent.

2.  It is sometimes advantageous to be able to batch requests in a variety of settings in order to realize better throughput. The implementation should make it simple to support batching of model serving requests.

3.  The implementation should provide the ability to leverage hardware optimizers that match the needs of the algorithm. Sometimes in the evaluation phase, you would benefit from hardware optimizers like GPUs to infer the models.

4.  The implementation should be able to seamlessly include additional components of an [inference graph](https://docs.seldon.io/projects/seldon-core/en/v1.1.0/graph/inference-graph.html). An inference graph could comprise feature transformers, predictors, explainers, and drift detectors.

5.  Implementation should allow scaling of serving instances, both explicitly and using auto scalers, regardless of the underlying hardware.

6.  It should be possible to expose model serving functionality via different protocols including HTTP, Kafka, etc.

7.  ML models traditionally do not extrapolate well outside of the training data distribution. As a result, if data drift occurs, the model performance can deteriorate, and it should be retrained and redeployed. Implementation should support an easy redeployment of models.

8.  Flexible deployment strategy implementations (including Canary deployment, Blue-Green deployments, and A/B testing) are required, to ensure that new versions of models will not behave worse than the existing ones.

Let’s see how these requirements are satisfied by Ray’s microservice framework.

1.  Ray’s deployment cleanly separates deployment APIs from model APIs. Thus, Ray “standardizes” deployment APIs and provides support for converting incoming data to the format required for the model. See [Example 7-14](#ch07.xhtml_ch07_ex14) for an example.

2.  Ray’s deployment makes it easy to implement request batching. Refer to this [tutorial](https://docs.ray.io/en/master/serve/tutorials/batch.html) for details on how to implement and deploy a Ray Serve deployment that accepts batches, configure the batch size, and query the model in Python.

3.  As described earlier in this chapter deployments support configurations that allow specifying hardware resources (CPU/GPU) required for its execution.

4.  Deployment composition described earlier in this chapter allows for easy creation of the model serving graphs, mixing and matching plain python code and existing deployments. We will present an additional example of deployment compositions later in this chapter

5.  As described earlier in this chapter, deployments support setting the number of replicas, thus easily scaling deployments. Coupled with Ray’s auto-scaling and the ability to define the number of HTTP servers, the microservice framework allows for very efficient scaling of model serving.

6.  As described above, deployments can be exposed via HTTP or straight Python. The latter option allows for integration with any required transport.

7.  As described earlier in this chapter, a simple redeployment of deployment allows you to update models without restarting the Ray cluster and interrupting applications that are leveraging model serving.

8.  As shown in the canary deployment example ([Example 7-12](#ch07.xhtml_ch07_ex12)), usage of deployment composition allows for easy implementation of any deployment strategy.

As we have shown here, the Ray microservice framework is a very solid foundation for model serving that satisfies all of the main requirements for model serving.

The last thing that you are going to learn in this chapter is the implementation of one of the advanced model serving techniques - [speculative model serving](https://www.lightbend.com/blog/akka-speculative-model-serving) - using the Ray microservices framework.

## Implementing Speculative Model serving using Ray microservice framework

Speculative model serving is an application of [speculative execution](https://en.wikipedia.org/wiki/Speculative_execution) - an optimization technique where a computer system performs some task that may not be needed. In a nutshell, speculative execution is about performing some task that may not be needed. The work is done before knowing whether it is actually required. This allows getting results upfront, so if they are actually needed they will be available with no delay. Speculative execution is important in model serving because it provides the following features for machine-serving applications:

*   Guaranteed execution time. Assuming that you have several models, with the fastest providing fixed execution time, it is possible to provide a model serving implementation with a fixed upper limit on execution time, as long as that time is larger than the execution time of the simplest model.

*   Consensus-based model serving. Assuming that you have several models, you can implement model serving where prediction is the one returned by the majority of the models.

*   Quality-based model serving. Assuming that you have a metric allowing you to evaluate the quality of model serving results, this approach allows you to pick the result with the best quality.

Here you will learn how to implement a consensus-based model serving using Ray’s microservice framework.

You have learned earlier in this chapter how to implement red wine quality scoring using three different models: random forest, gradient boost, and XGBoost. Now let’s try to produce an implementation that returns the result on which at least 2 models agree. The basic implementation looks as follows ([Example 7-15](#ch07.xhtml_ch07_ex15)).

##### Example 7-15\. Consensus-based model serving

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

The constructor of this deployment is creating handles for all of your deployments implementing individual models. Note that here we are creating async handles that allow parallel execution of each deployment.

The `__call__` method gets the payload and starts execution of all three models in parallel and then waits for all of them to complete (see this great [article](https://hynek.me/articles/waiting-in-asyncio/) on using `asyncio` for the execution of many coroutines and running them concurrently). Once you have all the results, you implement the consensus calculations and return the result (along with methods that voted for it) back.^([1](#ch07.xhtml_idm45991289423344))

# Conclusion

In this chapter, you have learned Ray’s implementation of the microservice framework and how this framework can be used by model serving. We started by describing a basic microservices deployment and extensions allowing for better control, scale, and extending of the deployment’s execution. We then showed an example of how this framework can be used to implement model serving, analyzed typical model serving requirements, and showed how they can be satisfied by Ray. Finally, you have learned how to implement an advanced model serving example - consensus-based model serving, allowing to improve the quality of individual model serving methods. An interesting [blog post](https://www.anyscale.com/blog/building-highly-available-and-scalable-online-applications-on-ray-at-ant) shows how to bring together the basic building blocks described here into more complex implementations.

In the next chapter, you will learn about workflows implementation in Ray and how to use them for automating your application execution.

^([1](#ch07.xhtml_idm45991289423344-marker)) You can also implement different policies for waiting for the model’s execution. If you want, for example, use at least one model’s result you can use `asyncio.wait(tasks). return_when=asyncio.FIRST_COMPLETED)` or just wait for a given time interval `asyncio.wait(tasks, interval)`.

# Chapter 8\. Advanced Data With Ray

Despite, or perhaps because of, the data ecosystems’ rapid advances, you will likely end up needing to use multiple tools as part of your data pipeline. Ray Datasets allow data sharing between tools in the data and ML ecosystems. This allows you to switch tools without having to manage copying data. Ray Datasets support Spark, Modin, Dask, and Mars and can also be used with ML tools like Tensorflow. You can also use Apache Arrow with Ray to allow more tools to work on top of Datasets, like R or even MATLAB. Ray Datasets act as a common format for all steps of your machine learning pipeline, simplifying legacy pipelines like [Link to Come] to [Link to Come].

All this boils down to: you can use the same dataset in multiple tools without worrying about the details. Internally many of these tools have their own formats but Ray and Apache Arrow manage the translations transparently.

In addition to simplifying your usage of different tools, Ray also has a growing collection of built-in operations for Datasets. These built-in operations are being actively developed and are not intended to be as full-featured as those of the data tools built on top of Ray.

###### Tip

As covered in [“Ray Objects”](#ch05.xhtml_ray_objects), Ray Datasets default behaviour may be different than you expect. You can enable object recovery by setting `_enable_object_reconstruction=True` in `ray.init` to make Ray Datasets more resilient.

Ray Datasets continue to be an area of active development, including large feature additions between minor releases, and there will likely be more functionality added by the time you are reading this chapter. Regardless, the fundamental principles of partitioning and multi-tool interoperability will remain the same.

# Creating and Saving Ray Datasets

As you saw in [Example 2-6](#ch02.xhtml_ds_hello), you can create Datasets from local collections by calling `ray.data.from_items`. However local collections naturally limit the scope of data that you can handle, so Ray supports many other options.

Ray uses [Apache Arrow](https://arrow.apache.org/) to load external data into Datasets, which supports a number of different file formats and file systems. The formats, at present, are csv, json, parquet, numpy, text, and raw binary. The functions for loading data follow the `read_[format]` pattern and are in the `ray.data` module.

##### Example 8-1\. Load Local Data

```
 ds = ray.data.read_csv("2021.csv")
```

When loading you can specify a target `parallelism`, but Ray may be limited by the number of files being loaded. Picking a good value for your target parallelism is complicated, and depends on a number of factors. You want to ensure that your data can fit easily in memory and take advantage of all of the machines in your cluster, while also not picking a number so high that the overhead of launching individual tasks exceeds the benefits. Generally, parallelism resulting in splits between 100s of MBs to 10s of gbs is often considered a sweet spot.

###### Tip

If you wish to customize how Arrow loads your data, you can pass additional arguments, like `compression` or `buffer_size`, to Arrow through the `arrow_open_stream_args` parameter.

Arrow has built-in native/"fast” support for s3, HDFS, and “regular” filesystems. Ray automatically selects the correct built-in filesystem driver based on the path.

###### Warning

When loading from a local filesystem it is up to you to ensure the file is available on all of the workers when running Ray-distributed.

Arrow, and by extension Ray, also uses fsspec which supports a wider array of filesystems, including https (when aiohttp is installed). Unlike with the “built-in” file systems, you need to manually specify the filesystem, as shown in [Example 8-2](#ch08.xhtml_ex_load_from_https).

##### Example 8-2\. Load Data Over HTTPS

```
fs = fsspec.filesystem('https')
ds = ray.data.read_csv(
    "https://https://gender-pay-gap.service.gov.uk/viewing/download-data/2021",
    filesystem=fs)
```

###### Warning

At present, the protocol is incorrectly stripped off, so you need to put it in twice, for example when loading data from an https website you would load from `https://https://[someurlhere].com`.

Ray has the ability to write in all of the formats it can read from. The writing functions, like the read functions, follow a pattern of `write_[format]`. There are a few minor differences between the read path and the write path. Instead of taking in a `parallelism` parameter, the write path always writes with the parallelism of the input DataSet.

##### Example 8-3\.

```
word_count.write_csv("s3://ray-demo/wc")
```

If Ray does not have I/O support for your desired format or filesystem, you should check and see if any of the other tools that Ray supports does. Then, as covered in the next section, you can convert your DataSet from/to the desired tool.

# Using Ray Datasets with Different Tools

Ray has built-in tooling to share data between the different data tools running on Ray. Most of these tools have their own internal representations of the data, but Ray handles converting the data as needed. Before you first use a Dataset with Spark or Dask you need to run a bit of “setup” code so that they delegate their execution to Ray, as shown in [Example 8-4](#ch08.xhtml_ex_setup_dask) and [Example 8-5](#ch08.xhtml_ex_setup_spark).

##### Example 8-4\. Setup Dask on Ray

```
from ray.util.dask import enable_dask_on_ray, disable_dask_on_ray
enable_dask_on_ray() # Routes all Dask calls through the Ray scheduler
```

##### Example 8-5\. Setup Dask on Spark

```
import raydp
spark = raydp.init_spark(
  app_name = "sleepy",
  num_executors = 2,
  executor_cores = 1,
  executor_memory = "2GB"
)
```

As with functions to read/load datasets, transfer-to-ray functions are defined on the `ray.data` module and follow the `from_[x]` pattern where [x] is the tool name. Similar to writing data, converting Datasets to a tool with a `to_[x]` function defined on the Dataset, where [x] is the tool name.

##### Example 8-6\. Ray Dataset in Dask

```
dask_df = ds.to_dask()
```

![fig0901](Images/fig0901.png)

###### Figure 8-1\. Some of the different tools you can connect with Arrow and Ray

###### Note

Datasets do not use Ray’s runtime environments for dependencies, so you must have your desired tools installed in your worker image, see XREF HERE. This is more involved for Spark as it requires the JVM and other non-Python components.

You are not limited to the tools that are built into Ray. If you have a new tool that supports Apache Arrow, and [you are using Apache Arrow supported types](https://arrow.apache.org/docs/python/api/datatypes.html), `to_arrow_refs()` gives you a zero copy Arrow representation of your dataset. Many tools and languages support Arrow including Tensorflow, R, and even Matlab. You can then use this list of Ray Arrow objects to pass into your tool, be it model training or any other purpose. You will learn more about this in the “Built-in Ray DataSet operations” section.

###### Tip

Dask and Spark both have non-DataFrame collections (Bags, Arrays, and RDDs) which cannot be converted with these APIs.

# Tools on Ray Datasets

This section assumes you have a good understanding of the data wrangling tools you’re going to use with ray, either pandas or Apache Spark. Pandas is ideal for users scaling Python analytics, and Spark is well suited for users connecting to big data tools. If you’re not familiar with the Pandas APIs, you should check out Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython by Wes McKinney. New Spark users should check out Learning Spark, and if you want to go super deep Holden recommends High Performance Spark by Holden and Rachel.^([2](#ch08.xhtml_idm45991289152080))

## Pandas-Like DataFrames with Dask

[Dask](https://www.dask.org/) on Ray is an excellent choice for data preparation for machine learning, or scaling existing pandas code. Many initial Dask developers also worked on Pandas leading to a comparatively solid distributed pandas interface.

###### Note

Portions of this section are based on the DataFrame chapter in Scaling Python with Dask.

Dask on Ray benefits from using Ray’s per-node/container shared memory storage for data. This is especially important when doing operations like broadcast joins, in Dask the same data will need to be stored in each worker process.^([3](#ch08.xhtml_idm45991289140880)) However, in Ray, it only needs to be stored once per-node/container.

Most of the distributed components of Dask’s DataFrames use the three core building blocks `map_partitions`, `reduction`, and `rolling`. You mostly won’t need to call these functions directly, instead you will use higher level APIs, but understanding them and how they work is important to understanding how Dask works. `shuffle` is a critical building block of distributed DataFrames for re-organizing your data. Unlike the other building blocks, you may use it directly more frequently as Dask is unable to abstract away partitioning

## Indexing

Indexing into a DataFrame is one of the powerful features of pandas, but comes with some restrictions when moving into a distributed system like Dask. Since Dask does not, by default, track the size of each partition, positional indexing by row is not supported. You can use positional indexing into columns, as well as label indexing for columns or rows. Indexing is frequently used to filter the data to only have the components you need. We did this for the San Francisco Covid data by looking at just the case rates for people of all vaccine statuses, as shown in [Example 8-7](#ch08.xhtml_index_covid_data).

##### Example 8-7\. Dask DataFrame Indexing

```
mini_sf_covid_df = sf_covid_df[sf_covid_df['vaccination_status'] == 'All'][['specimen_collection_date', 'new_cases']]
```

If you truly need positional indexing by row, you can implement your own by computing the size of each partition and using this to select the desired partition subsets. This is very inefficient, so Dask avoids implementing directly so you make an intentional choice before doing this.

## Shuffles

As mentioned in the previous chapter, shuffles are expensive. The primary causes of the expensive nature of shuffles are the comparative slowness of network speed to reading data from memory and serialization overhead. These costs scale as the amount of data being shuffled increases, so Dask has some techniques to reduce the amount of data being shuffled. These techniques depend on certain data properties or on the operation being performed.

###### Note

While understanding shuffles is important for performance, feel free to skip this section if your code is working well enough.

### Rolling Windows and map_overlap

One situation which can trigger the need for a shuffle is a rolling window, where at the edges of a partition your function needs some records from its neighbors. Dask Dataframe has a special `map_overlap` function where you can specify a “look-after”^([4](#ch08.xhtml_idm45991289098912)) and “look-before”^([5](#ch08.xhtml_idm45991289098224)) window of rows to transfer (either an integer or a time delta). The simplest example taking advantage of this is a rolling average.

##### Example 8-8\. Dask DataFrame rolling average

```
rolling_avg = partitioned_df.map_overlap(lambda df: df.rolling('5D').mean(), pd.Timedelta('5D'), 0)
```

This allows Dask to transfer only the data needed. For this implementation to work correctly your minimum partition size will need to be larger than your largest window.

###### Warning

Dask’s Rolling Windows will not cross multiple partitions. If your DataFrame is partitioned in such a way that the look-after or look-back is greater than the length of the neighbor’s partition, the results will either fail or be incorrect. Dask validates this for timedelta look-after, but no such checks are performed for look-backs or integer look-after.

### Aggregations

Aggregations are another special case that can reduce the amount of data that needs to be transferred over the network. Aggregations are anything where you combine records. If you are coming from a map/reduce or Spark background, reduceByKey, is the classic aggregation. Aggregations can either be “by key” or global across an entire DataFrame.

To aggregate by key, you first need to call `groupby` with the column[s] representing the key, or keying function to aggregate on. For example, calling `df.groupby("PostCode")` groups your DataFrame on postal code or calling `df.groupby(["PostCode", "SicCodes"])` uses a combination of columns for grouping. Function-wise, many of the same pandas aggregates are available, but the performance of aggregates in Dask are very different than with local pandas DataFrames.

###### Tip

If you’re aggregating by partition key, Dask can compute the aggregation without needing a shuffle.

The first way to speed up your aggregations is to reduce the columns that you are aggregating on, since the fastest data to process is no data. Finally, when possible, doing multiple aggregations at the same time reduces the number of times the same data needs to be shuffled, meaning if you need to compute the average and the max you should compute both at the same time.

##### Example 8-9\. Dask DataFrame Max Mean Together

```
dask.compute(
    raw_grouped[["new_cases"]].max(),
    raw_grouped[["new_cases"]].mean())
```

For distributed systems like Dask, if an aggregation can be partially evaluated and then merged you can potentially combine some records pre-shuffle. Not all partial aggregations are created equal. What matters with partial aggregations is how much data is reduced when merging values with the same key.

The most efficient aggregations take a sub-linear amount of space regardless of the number of records. Some of these can take constant space such as sum, count, first, minimum, maximum, mean, and standard deviation. For more complicated tasks, like quantiles and distinct counts, there are also sub-linear approximation options. These approximation options can be great, as exact answers can require linear growth in storage.

Some aggregation functions are not sublinear in growth, but “tend to” or “might” not grow too quickly. Counting the distinct values is in this group, but if all your values are unique then there is no space-saving.

To take advantage of efficient aggregations, you need to use a built-in aggregation from Dask, or write your own using Dask’s aggregation class. Whenever you can, use a built-in. Built-ins not only require less effort but also are often faster. Not all of the pandas’ aggregates are directly supported in Dask, so sometimes your only choice is to write your own aggregate.

If you chose to write your own aggregate, you have three functions to define: `chunk` for handling each group-partition/chunk, `agg` to combine the results of `chunk` between partitions, and (optionally) `finalize` to take the result of `agg` and produce a final value.

The fastest way to understand how to use partial aggregation is by looking at an example that uses all three functions. Using weighted average as an example, with [Example 8-10](#ch08.xhtml_weight_avg), can help you think of what is needed for each function. The first function needs to compute the weighted values and the weights. The agg function combines these by summing each side part of the tuple. Finally, the finalize function divides the total by the weights.

##### Example 8-10\. Dask Custom Aggregate

```
# Write a custom weighted mean, we get either a DataFrameGroupBy with multiple columns or SeriesGroupBy for each chunk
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

In some cases, like a pure summation, you don’t need to do any post-processing on agg’s output; so you can skip the finalize function.

Not all aggregations must be “byKey”; you can also compute aggregations across all rows. Dask’s custom aggregation interface, however, is only exposed with “byKey” operations. Dask’s built-in full DataFrame aggregations use a lower-level interface called `apply_contact_apply`, for partial aggregations. Rather than learn two different APIs for partial aggregations, we prefer to do a static `groupby` by providing a constant grouping function. This way we only have to know one interface for aggregations. You can use this to see what the aggregate COVID-19 numbers are across the DataFrame as shown in [Example 8-11](#ch08.xhtml_agg_entire).

##### Example 8-11\. Dask DataFrame Aggregate Entire DataFrame

```
raw_grouped = sf_covid_df.groupby(lambda x: 0)
```

If built-in aggregations exist they will likely be better than anything we may be able to write. Sometimes a partial aggregation is partially implemented, like in the case of Dask’s HyperLogLog: it is implemented only for full DataFrame. You can often translate simple aggregations using ``apply_contact_apply or `aca`` by copying the chunk function, using the `combine` parameter for `agg`, and using the `aggregate` parameter for `finalize`. This is shown with porting Dask’s HyperLogLog implementation in [Example 8-12](#ch08.xhtml_custom_agg_hyperloglog).

##### Example 8-12\. Dask DataFrame Port apply_concat_apply aggregate

```
# Wrap Dask's hyperloglog in dd.Aggregation

from dask.dataframe import hyperloglog

approx_unique = dd.Aggregation(
    name='aprox_unique',
    chunk=hyperloglog.compute_hll_array,
    agg=hyperloglog.reduce_state,
    finalize=hyperloglog.estimate_count)

aggregated = df_diff_with_emp_size.groupby("PostCode")["EmployerSize", "DiffMeanHourlyPercent"].agg(weighted_mean)
```

Slow/inefficient aggregations^([6](#ch08.xhtml_idm45991288738640)) use storage proportional to the records being aggregated. Examples from this slow group include making a list, and naively computing exact quantiles.^([7](#ch08.xhtml_idm45991288709360)) With these slow aggregates, there is no benefit to using Dask’s aggregation class over the `apply` API which you may wish to use for simplicity. For example, if you just wanted a list of employer IDs by postal code, rather than having to write three different functions you could use a one-liner like `df.groupby("PostCode")["EmployerId"].apply(lambda g: list(g))`. Apply is implemented as a “full-shuffle” which is covered in the next section.

###### Warning

Dask is unable to apply partial aggregations when you use the `apply` function.

### Full Shuffles and Partitioning

Sorting is inherently expensive in distributed systems because it, most often, requires a full shuffle. Full shuffles are sometimes an unavoidable part of working in Dask. Counter-intuitively, while full shuffles are themselves slow, you can use them to speed up future operations that are all happening on the same grouping key(s). As mentioned in the aggregation section, one of the ways a full shuffle is triggered is by using the `apply` method when partitioning is not aligned.

### Partitioning

You will most commonly use full-shuffles to repartition your data. It’s important to have the right partitioning when dealing with aggregations, rolling windows, or look-ups/indexing. As discussed in the rolling window section, Dask cannot do more than one partition worth of look-ahead or look-behind, so having the right partitioning is required to get correct results. For most other operations, having incorrect partitioning will slow down your job.

Dask has three primary methods for controlling the partitioning of a DataFrame: `set_index` `repartition`, and `shuffle`. You use `set_index` for situations where the partitioning is being changed to a new key/index. `repartition` keeps the same key/index but changes the splits. `repartition` and `set_index` take similar parameters, with `repartition` not taking an index key name. `shuffle` is a bit different since it does not produce a “known” partitioning scheme that operations like `groupby` can take advantage of.

The first step of getting the right partitioning for your DataFrame is to decide if you want an index. Indexes are useful when filtering data, indexing, grouping, and pretty much any other “by key” type operation. One such by key operation would be a groupby, then the column being grouped on could be a good candidate for the key. If you use a rolling window over a column, then that column must be the key, which makes choosing the key relatively easy. Once you’ve decided on an index you can call `set_index` with the column name of the index (e.g. `set_index("PostCode")`). This will, under most circumstances, result in a shuffle, so it’s a good time to size your partitions.

###### Tip

If you’re unsure what the current key used for partitioning is, you can check the `index` property to see the partitioning key.

Once you’ve chosen your key, the next question is how to “size” your partitions. The advice in [Link to Come] generally applies here: shoot for enough partitions to keep each machine busy but keep in mind the general sweet spot of 100mb to 1gb. Dask generally computes pretty even splits if you give it a target number of partitions.^([8](#ch08.xhtml_idm45991288662624)) Thankfully `set_index` will also take `npartitions`. To repartition the data by postal code, with 10 partitions, you would add `set_index("PostCode", npartitions=10)`, otherwise Dask will default to the number of input partitions.

If you plan to use rolling windows, you will likely need to ensure you have the right size (in terms of key range) covered in each partition. To do this as part of `set_index` you would need to compute your own divisions to ensure each partition has the right range of records present. Divisions are specified as a list starting from the minimal value of the first partition up to the maximum value of the last partition. Each value in between is a “cut” point for between the pandas DataFrames that make up the Dask DataFrame. To make a DataFrame with “[0, 100) [100, 200), (300, 500]” you would write `df.set_index("NumEmployees", divisions=[0, 100, 200, 300, 500])`. Similarly for the date range, to support a rolling window of up to 7 days, from the start of the pandemic to this writing is shown in [Example 8-13](#ch08.xhtml_set_index_with_rolling_window).

##### Example 8-13\. Dask DataFrame Rolling Window with set_index

```
divisions = pd.date_range(start="2021-01-01", end=datetime.today(), freq='7D').tolist()
partitioned_df_as_part_of_set_index = mini_sf_covid_df.set_index(
    'specimen_collection_date', divisions=divisions)
```

###### Warning

Dask, including rolling time windows, assumes that your partition index is monotonically^([9](#ch08.xhtml_idm45991288629728)) increasing.

So far you’ve had to specify the number of partitions, or the specific divisions, but you might be wondering if Dask can just figure this out itself. Thankfully, Dask’s repartition function has the ability to pick divisions from a target size. However, doing this is a non-trivial cost as Dask must evaluate the DataFrame as well as the repartition itself.

##### Example 8-14\. Dask DataFrame Automatic Partitioning

```
reparted = indexed.repartition(partition_size="20kb")
```

###### Warning

Dask’s set_index has a similar `partition_size` parameter, but as of the writing, it does not work.

As you’ve seen at the start of this chapter when writing DataFrame, each partition is given its own file, but sometimes this can result in files that are too big or too small. Some tools can only accept one file as input, so you need to repartition everything into a single partition. Other times, the data storage system is optimized for certain file sizes, like HDFS’ default block size of 128mb. The good news is you can use `repartition` or `set_index` to get your desired output structure.

## Embarrassingly Parallel Operations

`map_partitions` applies a function to each of the partitions underlying pandas DataFrames and the result is also a pandas DataFrame. Functions implemented with `map_partitions` are embarrassingly parallel^([10](#ch08.xhtml_idm45991288564864)) since they don’t require any inter-worker transfer of data. `map_partitions` implements `map`, and many row-wise operations. If there is a row-wise operation that you want to use that you find missing you can implement it yourself, as shown with [Example 8-15](#ch08.xhtml_filna_ex).

##### Example 8-15\. Dask DataFrame fillna

```
def fillna(df):
    return df.fillna(value={"PostCode": "UNKNOWN"}).fillna(value=0)

new_df = df.map_partitions(fillna)
# Since there could be an NA in the index clear the partition / division information
new_df.clear_divisions()
```

You aren’t limited to calling pandas’s built-ins as in the above example. Provided that your function takes and returns a DataFrame, you can do pretty much anything you want inside of `map_partitions`.

The full pandas API is too long to cover in the scope of this chapter, but if a function can operate on a row-by-row basis without any knowledge of the rows before or after, it may already be implemented in Dask Dataframes using map_partitions. If not you can also implement it yourself using the pattern from the [Example 8-15](#ch08.xhtml_filna_ex) example.

When using `map_partitions` on a DataFrame you can change anything about each row, including the key that it is partitioned on. If you are changing the values in the partition key, you must either clear the partitioning information on the resulting DataFrame with `clear_divisions()` or specify the correct indexing with `set_index` which you’ll learn more about in the next section.

###### Warning

Incorrect partitioning information can result in incorrect results, not just exceptions, as Dask may miss relevant data.

## Working with Multiple DataFrames

Pandas and Dask have four common functions for combining DataFrames. At the root is the concat function, which allows joining DataFrames on any axis. Concatenating DataFrames is generally slower in Dask since it involves inter-worker communication. The other three functions are join, merge, and append, which all implement special cases for common situations on top of concat, and have slightly different performance considerations. Having good divisions/partitioning, in terms of key selection and number of partitions, make a huge difference when working on multiple DataFrames.

Dask’s join and merge functions take most of the standard pandas arguments along with an extra, optional, `npartitions`. `npartitions` specifies a target number of output partitions, but is only used for hash-based joins (which you’ll learn about in the join type section). They both automatically repartition your input DataFrames if needed. This is great as you might not know the partitioning, but since repartitioning can be slow, explicitly using the lower-level `concat` function when you don’t expect any partitioning changes to be needed can help catch performance problems early. Dask’s join only takes more than two DataFrames at a time when doing a “left” or “outer” join type.

###### Tip

Dask has special logic to speed up multi-DataFrame joins, so in most cases rather than do `a.join(b).join(c).join(d).join(e)`, you will benefit from doing `a.join([b, c, d, e])`. However, if you have a small dataset you are performing a left join with, then the first syntax may be more efficient.

When you combine / `concat` DataFrames by row^([11](#ch08.xhtml_idm45991288467040)) the performance depends on if divisions of the DataFrames being combined are “well ordered.” We call the divisions of a series of DataFrames well ordered if all the divisions are known, and the highest division of the previous DataFrame is below that of the lowest division of the next. If any input has an unknown division Dask will produce an output without known partitioning. With all known partitions Dask treats row-based concatenations as a metadata-only change, and will not perform any shuffle. This requires that there is no overlap between the divisions. There is also an extra `interleave_partitions` parameter, which will change the join type for row-based combinations to one without the input partitioning restriction and resulting in a known partitioner.

Dask’s column-based `concat`^([12](#ch08.xhtml_idm45991288465488)) also has restrictions around the divisions/partitions of the DataFrames it is combining. Dask’s version of concat only supports “inner” or full “outer” join, not “left” or “right.” Column-based joins require that all inputs have known partitioners and also result in a DataFrame with known partitioning. Having a known partitioner can be useful for subsequent joins.

###### Warning

Dask’s concat, when operating by row, should not be called unknown divisions as it will likely return incorrect results.^([13](#ch08.xhtml_idm45991288463648))

### Multi-DataFrame Internals

Dask uses four different techniques/types, hash, broadcast, partitioned, and `stack_partitions`, to combine DataFrames with very different performance. Dask chooses the technique based on the indexes, divisions, and requested join type (e.g. outer/left/inner). The three column-based join techniques are hash joins, broadcast, and partitioned joins. When doing row-based combinations (e.g. `append`), Dask has a special technique called `stack_partitions` which is extra fast. It’s important that you understand the performance of each of these techniques and the conditions that will cause Dask to pick which approach.

**Hash** joins are the default that Dask uses when no other join technique is suitable. Hash joins involve shuffling the data for all the input DataFrames to partition on the target key. Hash joins use the hash values of keys which results in a DataFrame that is not in any particular order. As such the result of hash joins do not have any known divisions.

**Broadcast** joins are ideal for joining large dataframes with small dataframes. In a broadcast join Dask takes the smaller DataFrame and distributes it to all of the workers. This means that the smaller DataFrame must be able to fit in memory. To tell Dask that a DataFrame is a good candidate for broadcasting you make sure it is all stored in one partition, e.g. call `repartition(npartitions=1)`.

**Partitioned joins** happen when combining DataFrames along an index where the partitions/divisions are known for all the DataFrames. Since the input partitions are known, Dask is able to align the partitions between the DataFrames involving less data transfer as each output partition has a smaller than full set of inputs.

Since partition and broadcast joins are faster, it can be worth it to do some work to help Dask. For example, concatenating several DataFrames with known and aligned partitions/divisions, and one DataFrame which is unaligned, will result in an expensive hash join. Instead try and either set the index & partition on the remaining DataFrame, or join the less expensive DataFrames first then perform the expensive join after.

`stack_partitions` is different from all of the others since it doesn’t involve any movement of data. Instead, the resulting DataFrame partitions list is a union of the upstream partitions from the input DataFrames. Dask uses stack_partitions for most row-based combinations except when all of the input DataFrame divisions are known and they are not well ordered and you ask Dask to `interleave_partitions`. `stack_partitions` is only able to provide known partitioning in its output when the input divisions are known and well-ordered. If all of the divisions are known but not well ordered and you set `interleave_partitions` Dask will use a partitioned join instead. While this approach is comparatively inexpensive, it is not free, and can result in an excessively large number of partitions where you end up needing to re-partition anyway.

### Missing Functionality

Not all multi-DataFrame operations are implemented, like `compare`, which leads into the next section about the limitations of Dask DataFrames.

## What does not work

Dask’s DataFrame implements most, but not all, of the pandas DataFrame API. Some of the pandas API is not implemented in Dask due to the development time involved, and other parts to avoid exposing an API that would be unexpectedly slow.

Sometimes the API is just missing small parts as both pandas and Dask are under active development. An example of this is the `split` function from [Link to Come]. In local pandas, instead of doing `split().explode()`, you could have called `split(expand=true)`. Some of these can be excellent places where you can get involved and [contribute to the Dask project if you are interested](https://github.com/dask/dask/contribute).

Some libraries do not parallelize as well as others. In these cases, a common approach is to try and filter or aggregate the data down enough that it can be represented locally and then apply the local libraries to the data. For example, with graphing it’s common to pre-aggregate the counts or take a random sample and graph the result.

While much of the Pandas DataFrame API will work out-of-the-box, before you swap in Dask DataFrame it’s important to make sure you have good test coverage to catch the situations where it does not.

## What’s Slower

Usually, using Dask DataFrames will improve performance, but not always. Generally, smaller datasets will perform better in local pandas. As discussed, anything involving shuffles is generally slower in a distributed system than in a local one. Iterative algorithms can also produce large graphs of operations, which are slow to evaluate in Dask compared to traditional greedy evaluation.

Some problems are generally unsuitable for data-parallel computing. For example, writing out to a data store with a single lock that has more parallel writers will increase the lock contention and may make it slower than if a single thread was doing the writing. In these situations, you can sometimes repartition your data or write individual partitions to avoid lock contention.

## Handling Recursive Algorithms

Dask’s lazy evaluation, powered by its lineage graph, is normally beneficial allowing it to combine steps automatically. However, when the graph gets too large Dask can struggle to manage it which often shows up as a slow driver process or notebook, and sometimes an out of memory exception. Thankfully, you can work around this by writing your DataFrame out and reading it back in. Generally, Parquet is the best format for doing this as it is space-efficient and self-describing so no schema inference is required.

## What other functions are different

For performance reasons, various parts of Dask DataFrames behave a little differently than local Dataframes.

reset_index

The index will start back over at zero on each partition

kurtosis

Does not filter out NaNs, uses scipy defaults

concat

Instead of coercing category types, each category type is expanded to the union of all of the categories it is concatenated with.

sort_values

Dask only supports single column sorts

When joining more than two DataFrames at the same time the join type must be one of outer or left.

###### Tip

If you are interested in going deeper with Dask there are several Dask focused books in active development, including Scaling Python with Dask by Holden Karau and Mika Kimmins where much of this data frame chapter is based from.

###### Warning

Unlike Ray, Dask is generally lazy, meaning it does not evaluate data until forced. This can make debugging a challenge as errors may appear several lines removed from their root cause.

## Pandas Like DataFrames with Modin

[Modin](https://modin.readthedocs.io/en/stable/), like Dask DataFrame, is designed to largely be a plug-in replacement for pandas DataFrame. Modin DataFrames follow the same general performance as Dask DataFrames, with a few caveats. Modin offers less control over internals, which can limit performance for some applications. Since Modin and Dask DataFrame are sufficiently similar we won’t cover it here except to say it’s another option if Dask doesn’t meet your needs.

Since Modin on Ray is so similar to Dask DataFrame we’ve decided to skip repeating the examples from Dask on Ray as they would not change substantially.

## Big Data with Spark

If you’re working with an existing “big data” infrastructure, like Hive, Iceberg, HBase, or similar, Spark is an excellent choice. Spark has optimizations like filter push down, which can dramatically improve performance. Spark has a more traditional, “big data'' DataFrame interface. Spark’s strong suit is in the data ecosystem of which it is a part. As a Java-based tool, with a Python API, Spark plugs into much of the traditional “big data'' ecosystem. Spark supports the widest array of formats and filesystems, making it an excellent choice for the initial stages of many pipelines. While Spark continues to add more pandas-like functionality, its DataFrames started from more of a SQL-inspired design. There are several options to learn about Spark, including some O’Reilly books Learning Spark, High Performance Spark, and Spark the definitive guide.

###### Warning

Unlike Ray, Spark is generally lazy, meaning it does not evaluate data until forced. This can make debugging a challenge as errors may appear several lines removed from their root cause.

## Working with Local Tools

Some tools are not well suited to distributed operation. Thankfully, provided your DataSet is filtered down small enough, you can convert your DataSet into a variety of local in-process formats. If the entire DataSet can fit in memory, the `to_pandas` and `to_arrow` are the simplest way to convert a DataSet to a local object. For larger sized objects, where each partition may fit in memory but the entire DataSet may not, the `iter_batches` function will give you a generator/iterator where you can consume one partition at a time. `iter_batches` takes a `batch_format` parameter to switch between `pandas` or `pyarrow`. If possible, `pyarrow` is generally more efficient than `pandas`.

# Built-in Ray DataSet operations

In addition to allowing you to move data between different tools, Ray also has some built in operations. Ray Datasets do not attempt to match any particular existing API, but rather expose basic building blocks you can use when the existing libraries do not meet your needs.

Ray’s DataSet has support for a number of basic data operations. Ray Datasets do not aim to expose a pandas like API, rather it focuses on providing basic primitives to build on top of. The dataset API is functionally inspired, along with partition-oriented functions. Ray also recently added groupBys and aggregates.

The core building block of most of the DataSet operations is `map_batches`. By default `map_batches` executes the function you provide across the blocks/batches that make up a Dataset and uses the results to make a new Dataset. `map_batches` is used to implement `filter`, `flat_map`, and `map`. You can see the flexibility of `map_batches` by looking at the wordcount example rewritten to directly use `map_batches` and also drop any word that only shows up once.

##### Example 8-16\. Ray Wordcount with Map Batches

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

`map_batches` takes a number of parameters to customize its behavior. For stateful operations, you can change the `compute` strategy to `actors` from its default `tasks`. The previous example used the default format, which is Ray’s internal format, but you can also convert the data to `pandas` or `pyarrow`. You can see this in [Example 8-17](#ch08.xhtml_batch_op_on_pandas) where we have Ray convert the data to pandas for me.

##### Example 8-17\. Ray map_batches with pandas to update a column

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

###### Tip

The result you return must be a list, `pandas`, or `pyarrow`, and it does not need to match the same type that you take in.

Ray Datasets do not have a built-in way to specify additional libraries to be installed. You can use `map_batches` along with a task to accomplish this, as shown in [Link to Come] where we install extra libraries to parse the HTML.

##### Example 8-18\. Ray map_batches with extra libraries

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

# Exercise to the reader: generalize the above patterns - note the flatten magic difference

urls = ray.data.from_items(["http://www.holdenkarau.com", "http://www.google.com"])

pages = urls.map(fetch)

page_text = pages.map_batches(extract_text_for_batch)
words = page_text.map_batches(tokenize_batch)
word_count = words.groupby(lambda x: x).count()
word_count.show()
```

For operations needing shuffles Ray has a `GroupedDataset`, which behaves a bit differently. Unlike the rest of the DataSet API, `groupby` is lazily evaluated in Ray. `groupby` takes a column name or function where records with the same value will be aggregated together. Once you have the `GroupedDataset` you can then pass in multiple aggregates to the `aggregate` function. Ray’s `AggregateFn` class is conceptually similar to Dask’s `Aggregation` class except operating by row. Since it operates by row, you need to provide an `init` function for when a new key value is found. Instead of `chunk` for each new chunk you provide `accumulate` to add each new element. You still provide a method of combining the aggregators called `merge` instead of `agg`, and both have the same optional `finalize`. To understand the difference we rewrote the Dask weighted average example to ray in [Example 8-19](#ch08.xhtml_ray_basic_agg).

##### Example 8-19\. Ray weighted average aggregation

```
def init_func(key):
    # First elem is weighted total, second is weights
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
    accumulate_row=accumulate_func, # Used to be accumulate
    # There is a higher performance option called accumulate_block for vectorized op
    finalize=finalize)
aggregated = ds_with_median.groupby("PostCode").aggregate(weighted_mean)
```

###### Note

Full dataset aggregation is implemented using `None` since then all records have the same key.

Ray’s parallelism control does not have the same flexibility as indexes in Dask or partitioning in Spark. You can control the target number of partitions – but not how the data is spread out.

###### Note

Ray does not currently take advantage of the concept of “known partitioning” to minimize shuffles.

# How Ray Datasets are Implemented

Ray Datasets are built using the tools you have been working with in the previous chapters. Ray splits each DataSet into many smaller components. These smaller components are called both blocks and partitions inside of the Ray code. Each partition contains an Arrow DataSet representing a slice of the entire Ray DataSet. Since Arrow does not support all of the types from Ray, if you have non-supported types each partition also contains a list of the non-supported types.

The data inside of each dataset is stored in the standard Ray object store. Each partition is stored as a separate object, since Ray is not able to split up individual objects. This also means that you can use the underlying Ray objects as parameters to Ray remote functions and actors. The Dataset contains references to these objects as well as schema information.

###### Tip

Since the Dataset contains the schema information, loading a dataset blocks on the first partition so that the schema information can be determined. The remainder of the partitions are eagerly loaded, but in a non-blocking fashion like the rest of Ray’s operations.

In keeping with the rest of Ray, Datasets are immutable. When you want to do an operation on a dataset you apply a transformation, like `filter`, `join`, or `map` and Ray returns a new DataSet with the result.

Ray Datasets can use either tasks (aka remote functions) or actors for processing transformations. Some libraries built on top of Ray Datasets, like Modin, depend on using actor processing so they can implement certain ML tasks involving state.

# Conclusion

Ray’s transparent handling of moving data between tools makes it an excellent choice for building end-to-end machine learning pipelines when compared with traditional techniques where the communication barrier between tools is much higher. Two separate frameworks, Modin and Dask, both offer a “pandas like” experience on top of Ray Datasets making it easy to scale existing Data Science workflows. Spark on Ray (known as Ray DP) provides an easy integration path for those working in organizations with existing big-data tools. In this chapter, you have learned how to effectively process data with Ray to power your machine learning and other needs. In the next chapter, you will learn how you can use Ray to power machine learning.

^([1](#ch08.xhtml_idm45991289397744-marker)) Like an enum

^([2](#ch08.xhtml_idm45991289152080-marker)) Note: this is like a ford dealer recommending a ford, so take the advice here with a grain of salt.

^([3](#ch08.xhtml_idm45991289140880-marker)) Operations in native code can avoid this problem in Dask using multi-threading, but the details are beyond the scope of this book.

^([4](#ch08.xhtml_idm45991289098912-marker)) Sometimes also called a look-ahead

^([5](#ch08.xhtml_idm45991289098224-marker)) Sometimes also called a look-back

^([6](#ch08.xhtml_idm45991288738640-marker)) Or very likely to cause an out of memory exception.

^([7](#ch08.xhtml_idm45991288709360-marker)) There are alternate algorithms for exact quantiles that depend on more shuffles to reduce the space overhead.

^([8](#ch08.xhtml_idm45991288662624-marker)) Key-skew can make this impossible for a known partitioner.

^([9](#ch08.xhtml_idm45991288629728-marker)) Strictly increasing with no repeated values (e.g. 1,4,7 is monotonically increasing but 1,4,4,7 is not).

^([10](#ch08.xhtml_idm45991288564864-marker)) Embarrassingly parallel problems are ones where the overhead of distributed computing and communication is low. See [*https://en.wikipedia.org/wiki/Embarrassingly_parallel*](https://en.wikipedia.org/wiki/Embarrassingly_parallel).

^([11](#ch08.xhtml_idm45991288467040-marker)) similar to a SQL UNION

^([12](#ch08.xhtml_idm45991288465488-marker)) Similar to a SQL JOIN

^([13](#ch08.xhtml_idm45991288463648-marker)) Dask assumes the indices are aligned when there are no indices present.

# About the Authors

**Holden Karau** is a queer transgender Canadian, Apache Spark committer, Apache Software Foundation member, and an active open source contributor. As a software engineer, she’s worked on a variety of distributed computing, search, and classification problems at Apple, Google, IBM, Alpine, Databricks, Foursquare, and Amazon. She graduated from the University of Waterloo with a bachelor of mathematics in computer science. Outside of software, she enjoys playing with fire, welding, riding scooters, eating poutine, and dancing.

**Boris Lublinsky** is a Chief Architect for IBM’s Discovery Accelerator Platform, where he specializes in Kubernetes, serverless, workflows, and complex systems design. Boris has over 30 years of experience in enterprise architecture and software development. He is the coauthor of *Applied SOA* (Wiley), *Professional Hadoop Solutions* (Wiley), [*Serving Machine Learning Models*](https://learning.oreilly.com/library/view/serving-machine-learning/9781492024095) (O’Reilly), and [*Kubeflow for Machine Learning*](https://learning.oreilly.com/library/view/kubeflow-for-machine/9781492050117) (O’Reilly). He is also a contributor to several open source projects. Boris is a frequent speaker at numerous industry conferences and cofounder of several Chicago user groups.