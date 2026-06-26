# Python 数据分析：Python 编程从零开始全面指南


![](img/Image00000.jpg)





## 引言

在《数据分析的 Python 之道》这本书中，我们将探索数据分析的几个领域，以及它们如何与 Python 相互关联并协同工作。这些领域被划分为章节，以便详细解释当 Python 用于数据分析时，它们各自产生的影响。

本书首先讨论了多种类型的 Python 库，并描述了它们各自的功能和能力。我们还解释了哪些库最受欢迎以及原因。

在讨论了不同的 Python 库之后，我们接着深入探讨 Pandas 库，描述这个最基础的库如何成为当今最受欢迎的 Python 库。在描述完 Pandas 之后，我们讨论了 Python 数据的检索、处理和存储。这进而引出了如何使用图表和图形来可视化数据，这将帮助你熟悉 Python 所支持的数据。一些例子包括`SQLite`、`SQL`和`API`。

然后，我们将讨论预测分析和机器学习的过程，以及它们各自如何以特定方式与 Python 相关联。此外，它还描述了机器学习如何通过 Python 得到提升。

最后，我们将探讨 Python 如何参与信号处理和时间序列。你将再次看到许多图表，展示数据的实际运作。

## 第一章：关于 Python 库

Python 是当今最流行、应用最广泛的编程语言，这使它取代了业界提供的所有其他语言。

Python 在设计者中流行的原因有很多，其中之一是它拥有一个极其庞大的库集合，用户可以每天使用。以下是 Python 变得流行的一些关键点：

-   Python 包含一个庞大的库集合。
-   Python 因其简单易用而被称为初学者级别的编程语言。
-   从创建到部署和维护，Python 要求其开发者更具生产力。
-   可移植性是 Python 获得巨大声誉的另一个原因。
-   Python 的编程语言结构易于记忆，并且与`C`、`Java`和`C++`相比属于高级语言。因此，可以通过编写更少的代码行来创建现代应用程序。

Python 的简洁性吸引了许多工程师为机器学习创建新的库。由于其庞大的库集合，Python 在机器学习专家中变得非常流行。

### Python 与 API：哪个库被认为是最佳的

通过`API`或应用程序编程接口，将打开一个窗口，允许其应用程序通过机器到机器的通信进行交互。Python 中的框架加速了`API`的创建过程。这使得我们可以讨论最常见且可供你选择的 Python 库：

#### Flask

-   Flask 是一个快速发展的 Web 框架，旨在为逻辑上可行的`API`部署过程提供支持。总的来说，这只是 Flask 的潜在用途之一。
-   总体而言，它是一个用于 Web 应用程序开发的框架。
-   Flask 是轻量级的，支持单元测试和客户端会话的安全 cookie。
-   开发者称赞这个框架文档齐全，这意味着你会找到许多用例来学习。

#### Django

-   Django 也是一个基于 Python 的第三方 Web 框架。
-   在众多的 Python 库中，Django 的主要目的是简化创建复杂的、数据库驱动的网站的过程。
-   Django 库提供了大量的管理工具。因此，开发人员很可能无需使用特殊工具就能生成代码片段。
-   `Django REST`是使用最少代码创建 Web `API`的工具。

#### Falcon

-   Falcon 是一个轻量级的、符合`WSGI`标准的 Web 框架，旨在构建`RESTful API`。
-   初学者重视其文档齐全的教程，这些教程为重要的项目创建提供了大量指导。
-   Falcon 可以在任何工具上运行，并且仅依赖于两个第三方环境。

#### Eve

-   Eve 是一个免费的、基于 Python 的`REST API`框架，由 Flask 和 Cerberus 管理。
-   它允许快速开发独特的、功能丰富的`RESTful` Web 服务。
-   该框架支持`MongoDB`，并且由于扩展性而非常完美。

### 什么是 TensorFlow？

如果你目前正在从事一个 Python 中的`AI`项目，那么你可能已经发现了这个著名的开源库，名为`TensorFlow`。

这个库是由 Google 与 Brain Team 合作开发的。`TensorFlow`被广泛用于 Google 的每一个`AI`服务中。

`TensorFlow`的工作原理类似于一个计算库，用于编写包含大量张量操作的新计算，因为神经网络可以有效地表示为计算图，它们可以使用`TensorFlow`作为张量上的操作序列来实现。此外，张量是 N 维数组，代表你的数据。

#### TensorFlow 的亮点

`TensorFlow`在速度方面表现出色，它使用`XLA`等技术进行快速线性代数运算。

1.  **响应式构建**

    使用`TensorFlow`，我们可以轻松地可视化图的每一个部分，而使用`Numpy`或`SciKit`则无法做到这一点。

2.  **灵活性**

    `TensorFlow`的一个巨大特性是其操作的灵活性，这意味着它具有出色的可扩展性，并且你可以选择使其部分独立。

3.  **易于训练**

    它可以在`CPU`和`GPU`上轻松训练，用于分布式计算。

4.  **并行神经网络训练**

    `TensorFlow`提供流水线功能，这意味着你可以使用多个`GPU`训练不同的神经网络，这使得模型在大型系统上非常高效。

5.  **庞大的社区**

    显然，如果它是由 Google 开发的，那么已经有一个庞大的软件工程师团队在持续进行稳定性改进。

6.  **开源**

    这个`AI`库的优点在于它是开源的，所以只要他们有网络连接，每个人都可以使用它。

#### TensorFlow 用在哪里？

你每天都在间接使用`TensorFlow`，通过像 Google 语音搜索或 Google 照片这样的应用程序。这些应用程序就是使用这个库创建的。

`TensorFlow`中创建的所有库都是用`C`和`C++`编写的。但是，它有一个复杂的 Python 前端。你的 Python 代码将被编译，然后在使用`C`和`C++`开发的`TensorFlow`分布式执行引擎上执行。

`TensorFlow`的应用范围确实是无限的，这就是`TensorFlow`的魅力所在。

因此，在这个“十大 Python 库”博客中，接下来是`Scikit-Learn`！

### Scikit-Learn

#### 什么是 Scikit-Learn？

它是一个与`NumPy`和`SciPy`相关的 Python 库。它被认为是处理复杂数据的最佳库之一。

这个库正在发生许多变化。其中一个变化是交叉验证功能，提供了使用多个度量的能力。许多训练方法，如逻辑回归和最近邻，都得到了一些小的改进。

#### Scikit-Learn 的亮点

1.  **交叉验证**：有多种方法可以检查监督模型在未见数据上的准确性。
2.  **无监督学习算法**：同样，提供了大量的算法——从聚类、特征分析、主成分分析到自组织神经网络。
3.  **特征提取**：用于从图像和文本中提取特征（例如词袋模型）。

#### Scikit-Learn 用在哪里？

它包含一系列算法，用于执行高级`AI`和数据挖掘任务，如降维、分类、回归、聚类和模型选择。

因此，在这个“十大 Python 库”博客中，接下来是`Numpy`！

### Numpy

#### 什么是 Numpy？

`Numpy`被认为是 Python 中最流行的`AI`库之一。

`TensorFlow`和其他库在内部使用`Numpy`来对张量执行许多操作。数组接口是`Numpy`最好和最大的特性。

#### Numpy 的亮点

1.  **交互性**：`Numpy`智能且易于使用。
2.  **数学**：使复杂的数学实现变得简单。
3.  **直观**：使编码变得非常容易，并且理解概念很简单。
4.  **大量交互**：被广泛使用，因此有大量的开源贡献。

#### Numpy 用在哪里？

这个接口可以用于将图像、声波和其他二进制原始流表示为 N 维中的适当数字数组。

对于全栈工程师来说，要执行这个库进行`AI`学习，了解`Numpy`是必不可少的。

### 什么是 Keras？

`Keras`被认为是 Python 中最酷的`AI`库之一。它提供了一种更简单的工具来表达神经网络。`Keras`还提供了用于构建模型、处理数据集、图表解释等的最佳工具。

在后端，`Keras`内部使用`Theano`或`TensorFlow`。一些最著名的神经网络，如`CNTK`也可以使用。与其他`AI`库相比，`Keras`非常快。因为它使用后端框架创建计算图，然后使用它来执行操作。`Keras`中的所有模型都是可组合的。

#### Keras 的亮点

-   它可以在`CPU`和`GPU`上轻松运行。
-   `Keras`支持神经网络的几乎所有模型——全连接、卷积、池化、循环、嵌入等。此外，这些模型可以组合以构建更复杂的模型。
-   `Keras`本质上是模块化的，具有极强的表达力、灵活性，并且非常适合创新研究。
-   `Keras`是一个完全基于 Python 的框架，这使得它易于检查和调试。

#### Keras 用在哪里？

你现在已经经常与使用`Keras`构建的功能交互——它被 Netflix、Uber、Yelp、Instacart、Zocdoc、Square 等许多公司使用。它在那些将深度学习作为其产品核心的新公司中特别受欢迎。

`Keras`包含一系列常用神经网络构建块的实现，例如层、目标、激活函数、优化器以及大量用于处理图像和文本数据的工具。

此外，它还提供了几个预训练的数据集和预训练模型，如`MNIST`、`VGG`、`Inception`、`SqueezeNet`、`ResNet`等。

`Keras`也是深度学习研究人员的最爱，排名第二。`Keras`也被全球科学组织的研究人员采用，特别是`CERN`和`NASA`。

`PyTorch`是一个开源的`AI`库，围绕`Torch`库构建，用于计算机视觉和自然语言处理等应用。

#### PyTorch 的亮点

**混合前端**

新的混合前端在动态模式下提供了易用性和灵活性，同时始终切换到图表模式以在`C++`运行时环境中实现速度、改进和功能。

**分布式训练**

通过利用本地支持来异步执行聚合操作以及从 Python 和`C++`可访问的分布式通信，在研究和生产中提高性能。

**Python 优先**

`PyTorch`不是将 Python 绑定到一个强大的`C++`框架。它被设计为与 Python 深度集成，因此它可以与`Cython`和`Numba`等流行的库和包一起使用。

**库和工具**

一个由专家和开发人员组成的活跃社区已经建立了一个丰富的工具和库环境，用于增强`PyTorch`并帮助从计算机视觉到强化学习等领域的开发。

#### PyTorch 用在哪里？

`PyTorch`主要用于自然语言处理等应用。

它实际上是由 Facebook 的人工智能研究团队开发的，Uber 的用于概率编程的“Pyro”软件就是基于它。

`PyTorch`正在以多种方式超越`TensorFlow`，并且在最近几天获得了大量的关注。

### LightGBM

#### 什么是 LightGBM？

梯度提升实际上是最优秀和最著名的`AI`库之一，它帮助开发人员通过使用重新定义的基础模型和提升树来构建新的算法。因此，有一些优秀的库被用于快速高效地实现该方法。

这些库是`LightGBM`、`XGBoost`和`CatBoost`。所有这些库都是有助于解决常见问题的竞争者，并且可以以几乎相同的方式使用。

#### LightGBM 的亮点

-   极快的计算速度保证了高生产效率。
-   直观，因此易于使用。
-   比许多其他深度学习库训练更快。
-   当你考虑`NaN`值和其他特殊值时不会出错。

#### LightGBM 用在哪里？

这些库提供了特别灵活、改进和快速的梯度提升实现，这使其成为`AI`开发人员中的佼佼者。因为大多数`AI`全栈开发人员通过使用这些算法来参加`AI`竞赛。

### ELI5

#### 什么是 Eli5？

通常，`AI`模型预测的结果并不准确，而用 Python 构建的`Eli5` `AI`库有助于解决这个问题。它是可视化和调试所有`AI`模型并跟踪算法每个工作步骤的组合。

#### Eli5 的亮点

此外，`Eli5`支持其他库`XGBoost`、`lightning`、`scikit-learn`和`sklearn-crfsuite`库。所有前面提到的库都可以用来使用每一个来执行多个任务。

#### Eli5 用在哪里？

-   需要在短时间内进行大量计算的数值函数。
-   `Eli5`在需要与其他 Python 包集成的地方扮演着关键角色。
-   遗留应用程序和在不同领域实现更新的方法。

### SciPy

#### 什么是 SciPy？

`SciPy`是一个面向软件设计师和工程师的`AI`库。然而，你仍然需要了解`SciPy`库和`SciPy`堆栈之间的区别。`SciPy`库包含用于优化、线性代数、积分和统计的模块。

#### SciPy 的亮点

-   `SciPy`库的主要焦点是它使用`NumPy`构建，其显示使用`NumPy`。
-   同样，`SciPy`使用其独特的子模块提供所有已知的数值例程，如优化、数值积分等。
-   `SciPy`所有子模块中的所有功能都有非常好的文档记录。

#### SciPy 用在哪里？

`SciPy`是一个使用`NumPy`来识别科学函数的库。`SciPy`使用`NumPy`数组作为基本数据结构，并附带用于科学编程中常用任务的模块。

诸如线性代数、积分（微积分）、常微分方程求解和信号处理等任务通过`SciPy`得到高效处理。

### Theano

#### 什么是 Theano？

`Theano`是 Python 中的一个计算图`AI`库，用于计算多维数组。`TensorFlow`的工作原理类似，但它不如`TensorFlow`好。因为它无法适应技术环境。

此外，`Theano`也可以像`TensorFlow`一样在分布式或并行环境中使用。

#### Theano 的亮点

-   与`NumPy`紧密集成——能够在`Theano`编译的函数中使用完全的`NumPy`数组。
-   透明地使用`GPU`——比在`CPU`上更快地执行数据密集型计算。
-   高效的符号区分——`Theano`为你处理具有一个或多个输入的函数的导数。
-   速度和稳定性改进——当 x 非常小时，获得`log(1+x)`的正确答案。这只是展示`Theano`稳定性的一种方式。
-   动态`C`代码生成——比以往任何时候都更快地评估表达式，从而大大提高效率。
-   广泛的单元测试和自检——检测和分析模型中的多种错误和歧义。

#### Theano 用在哪里？

`Theano`表达式的实际语法是符号化的，这对于习惯于正常软件开发的初学者来说可能令人望而生畏。具体来说，表达式是在抽象意义上定义的，编译后实际用于进行计算。

`Theano`表达式的真正语法是符号化的，这对于习惯于正常软件开发的初学者来说可能令人望而生畏。具体来说，表达式是在抽象意义上定义的，编译后实际用于进行计算。

它专门用于处理深度学习中使用的大型神经网络计算所需的计算类型。它是同类库中的先驱之一（开发始于 2007 年），被认为是深度学习研究的行业标准。

`Theano`目前被用于许多神经网络项目中，并且`Theano`的受欢迎程度随着时间的推移而增长。

## 第二章：Pandas 全解析

`Pandas`是 Python 中的一个`AI`库，它提供了异常强大的数据结构和大量的分析工具。这个库的一个伟大特性是能够使用几个命令来解释复杂的数据操作。`Pandas`有如此多的内置方法用于收集、连接数据和提取，以及时间序列功能。

所有这些都伴随着出色的速度指标。

### Pandas 的亮点

`Pandas`确保控制数据的整个过程将变得更加简单。支持诸如重新排序、迭代、排序、聚合、连接和可视化等操作是`Pandas`的主要特性。

### Pandas 用在哪里？

现在，`pandas`库的版本较少，其中包含数百个新功能、错误修复、改进和`API`中的更改。`pandas`的改进涉及其收集和排序数据、为 follow 方法选择最合适的输出以及支持执行自定义类型操作的能力。

数据分析在所有其他方面都具有使用`Pandas`的特性。然而，当`Pandas`与其他库和工具一起使用时，可保证高性能和极大的灵活性。

### PyTorch 与 TensorFlow

这两个库之间为争夺主导地位而进行的激烈竞争已经持续了相当长一段时间。然而，没有人能否认它们是该领域顶级的 Python 库。`PyTorch`和`TensorFlow`都旨在为`AI`、深度学习和神经网络管理提供模块。

由于这两个框架在相似的领域工作，因此它们之间存在一些合理的竞争是合理的。让我们回顾一下它们的主要区别、优点，并尝试解决这场争论。

#### 著名的创建者：Facebook 和 Google

IT 行业的两大巨头创建了这些库。`PyTorch`是 Facebook 的杰作，它基于`Torch`。那么`TensorFlow`是什么？它是 Google 提供的瑰宝。它基于`Theano`。也就是说，这两个库都有丰富且备受尊敬的父辈。

#### 对 Windows 的支持

很长一段时间以来，使用 Microsoft Windows 操作系统的用户不被`PyTorch`的聚会所欢迎。这个开源的`AI`库在 2018 年 4 月发布了`PyTorch` Windows 支持。`TensorFlow`在 2016 年更早地采取了这一步骤来吸引 Windows 用户。

#### 对其他操作系统的支持

这两个 Python 库支持的系统列表仍然不同。尽管`PyTorch` Windows 支持扩展得到了很好的支持，但`TensorFlow`仍然有更多可以提供。虽然`PyTorch`支持 Linux、macOS 和 Window，但`TensorFlow`可在 Linux、macOS、Windows、Android 和 JavaScript 上使用。Google 发布了`TensorFlow.js` 1.0，用于 JavaScript 中的`AI`。

#### 计算图的差异

在试图解决`PyTorch`与`TensorFlow`之争时，不可能不提到它们处理计算图的方式的差异。这些图对于神经代码系统的开发至关重要。为什么？因为它们考虑了任务和数据的流程。

使用`PyTorch`，软件工程师创建动态图，通过翻译代表图的特定部分的代码行来构建。`TensorFlow`更喜欢另一种格式生成方法。图必须遵循构建过程。从那一点开始，它们需要使用`TensorFlow`执行引擎运行。

这看起来像是更多的工作，对吧？因为确实如此。如果你需要使用`TensorFlow`创建图，你将需要学习变量作用域。此外，`PyTorch`允许你使用标准的 Python 调试器。`TensorFlow`不使用标准的。因此，如果你需要在这些 Python 库之间进行选择，并且你希望在不学习新概念的情况下创建图，那么`PyTorch`就是适合你的库。

#### 机器学习模型的表示

第一印象就是一切。当你正在做一个关于你的项目的演示时，提供准确且易于理解的表示是有帮助的。`TensorFlow`为开发人员提供了`TensorBoard`，它允许`AI`模型的可视化。程序员使用这个工具进行错误检测和表示图表的准确性。`PyTorch`没有这样的功能，但你可能可以使用非本地工具来达到类似的结果。

#### 用户社区

这些 Python 库在当前的受欢迎程度上也有所不同。不要惊讶。`TensorFlow`已经存在了更长时间，这意味着更多的程序员正在使用这个框架进行桌面和深度学习应用程序。因此，如果你遇到阻碍你继续项目的障碍，`TensorFlow`社区比`PyTorch`更好。

#### 谁赢了？

我们说过我们将以合理的分数结束`PyTorch`与`TensorFlow`的对话。然而，这比人们想象的要困难。程序员应该选择最适合他们需求的工具。此外，这只是对这两个库的一个非常简短的介绍。我们不能基于一些差异做出假设。不幸的是，你必须选择哪个框架是你新的最好的朋友。

### 什么是 NumPy？

在学习了它的全名之后，你应该能够识别这个库的普遍好处：Numerical Python。这意味着该模块处理数字。`NumPy`是用于多维数组和矩阵的表示和管理的开源软件。这个库包含一系列用于处理此类复杂数组的函数。

那么，什么是`NumPy`？它是 Python 库之一，专门用于为多维数组的管理提供出色的数值功能。通过从`NumPy`获取模块，你将获得精确和准确的计算。此外，你将大大提高使用这些数据结构的 Python 的使用率。

### Sklearn 库定义：用法解释

Python 库的最终案例是`Sklearn`，于 2007 年创建。它是总结，因为它也受到从事`AI`的开发人员的高度评价。`Sklearn`（也称为`scikit-learn`）是一个库，包含用于收集大量未标记项目、评估变量之间的关系以及学习新观察结果的关联的算法。

也就是说，你可以获得无数的学习算法，以实现更高效的`AI`。`Sklearn`免费的 Python 库是统计建模和当然`AI`的高效工具！

### Pandas 基础

在开始之前，我想向你介绍`Pandas`，`Pandas`是一个 python 库，它为 Python 编程语言的数据分析单元提供高性能、易于使用的数据结构，例如序列、`DataFrame`和`Panel`。此外，`Pandas DataFrame`包含主要列、数据、行和列。要使用`pandas`库及其数据结构，你所要做的就是安装它并导入它。请参阅`Pandas`库的文档以获得最佳理解和安装指南。完整的代码可以在我的 GitHub 页面上找到。

可以在`pandas DataFrame`上执行的基本操作如下所示：

1.  创建一个`DataFrame`。
2.  在行和列上执行任务。
3.  数据的选择、添加、删除
4.  处理缺失数据。
5.  重命名`DataFrame`列和索引。

#### 1. 创建一个 DataFrame。

`pandas`数据框可以通过从外部加载数据来创建，例如数据库、`SQL`或`CSV`文件。但是，`pandas DataFrame`也可以从列表、字典等创建。创建`pandas`数据框的一种方法如下所示：

```python
# import the pandas library
import pandas as pd

# Dictionary of key pair values called data
data = {'Name':['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh'],
        'Age': [24, 23, 22, 19, 10]}

data
{'Age': [24, 23, 22, 19, 10], 'Name': ['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh']}

# Calling the pandas data frame method by passing the dictionary (data) as a parameter
df = pd.DataFrame(data)
df
```

![`miro.medium.com/max/60/1*yAS8YzrmPMzhg2bZeixHcA.png?q=20`](img/Image00002.jpg)

![](img/Image00003.jpg)

#### 2. 在行和列上执行任务。

DataFrame 是一个二维数据结构，数据存储在行和列中。下面我们可以在行和列上执行一些操作。

**选择列**：为了选择特定的列，我们可以在数据框中直接调用列的标题。

```python
# import the pandas library
import pandas as pd

# Dictionary of key pair values called data
data = {'Name':['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh'],
        'Age': [24, 23, 22, 19, 10]}

data
{'Age': [24, 23, 22, 19, 10], 'Name': ['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh']}

# Calling the pandas data frame method by passing the dictionary (data) as a parameter
df = pd.DataFrame(data)

# Selecting column
df[['Name']]
```

![`miro.medium.com/max/60/1*tmFwhE8xuz8jk6n9bmpCGQ.png?q=20`](img/Image00004.jpg)

![](img/Image00005.jpg)

**选择行**：`Pandas DataFrame`提供了一个名为`loc`的方法，用于从数据框中检索行。此外，也可以通过使用`iloc`作为函数来选择行。

```python
# Calling the pandas data frame method by passing the dictionary (data) as a parameter
df = pd.DataFrame(data)

# Selecting a row
row = df.loc[1]
row
Name    Tanu
Age       23
Name: 1, dtype: object
```

要选择特定的列，我们可以在数据框中直接命名列的标识。如上所述，要使用`loc`方法，你需要将数据框的索引作为参数传递。`loc`方法只接受数字作为参数。因此，在上面的示例中，我想要访问“Tanu”行，所以我将索引作为 1 传递。现在有一个快速任务给你们，使用`iloc`方法并告诉我结果。

#### 3. 数据选择、添加、删除。

你可以像处理类似类型的`Series`对象的字典一样语义地处理`DataFrame`。获取、设置和删除列的工作方式与字典操作类似：

```python
# import the pandas library
import pandas as pd

# Dictionary of key pair values called data
data = {'Name':['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh'],
        'Age': [24, 23, 22, 19, 10]}

# Calling the pandas data frame method by passing the dictionary (data) as a parameter
df = pd.DataFrame(data)

# Selecting the data from the column
df['Age']
0    24
1    23
2    22
3    19
4    10
Name: Age, dtype: int64
```

可以像使用字典一样直接使用`del`操作来删除列。

```python
del df['Age']
df
```

可以使用 insert 函数保存数据。insert 函数可用于在列中的特定位置插入：

```python
df.insert(1, 'name', df['Name'])
df
```

#### 4. 处理缺失数据。

当我们访问大型数据集时，缺失数据经常出现。它经常像`NaN`（非数字）一样出现。为了填充这些值，我们可以使用`isnull()`方法。此方法检查数据框中是否存在空值。

**检查缺失值。**

```python
# importing the two pandas and numpy libraries
import pandas as pd
import numpy as np

# Dictionary of key pair values called data
data ={'First name':['Tanu', np.nan],
       'Age': [23, np.nan]}

df = pd.DataFrame(data)
df

# using the isnull() function
df.isnull()
```

这个 isnull()在空值不存在时返回 false，在空值存在时返回 true。现在我们已经找到了缺失值，下一步是用 0 填充这些值，这可以如下所示完成：

```python
df.fillna(0)
```

![`miro.medium.com/max/60/1*qCFYDct3CW9hMp3voYcfQA.png?q=20`](img/Image00006.jpg)

![](img/Image00007.jpg)

#### 5. 重命名 DataFrame 的列或索引

要为数据框的列或索引值提供不同的值，最好使用`rename()`方法。我故意更改了列名以提供更好的理解。

```python
# import the pandas library
import pandas as pd

# Dictionary of key pair values called data
data = {'NAMe':['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh'],
        'AGe': [24, 23, 22, 19, 10]}

# Calling the pandas data frame method by passing the dictionary (data) as a parameter
df = pd.DataFrame(data)
df

newcols = {'NAMe': 'Name',
           'AGe': 'Age'}

# Use `rename()` to rename your columns
df.rename(columns=newcols, inplace=True)
df

# The values of new index
newindex = {0: 'a',
            1: 'b',
            2: 'c',
            3: 'd',
            4: 'e'}

# Rename your index
df.rename(index=newindex)
```

因此，以上是 Python 中`pandas`数据框的主要方法或策略。

### 订阅

#### 表单的最终版本

#### Panda 的安装可能很困难

安装似乎是使用`pandas`或`Jupyter`最难的部分。如果你了解 Python 工具，这并不太难。对于其他人来说，幸运的是有 Python 元发行版可以处理基本步骤。一个模型是 Continuum Analytics 的 Anaconda Python 发行版，它是免费使用的，并且很可能是最容易开始的。（这是我进行公司培训时使用的东西）。

安装 Anaconda 后，你应该有一个名为`conda`的可执行文件（你需要在 Windows 上打开一个命令提示符）。`conda`工具在所有平台上运行。要安装`pandas`和`Jupyter`（我们将包含一些示例所需的更多库），请输入：

VIDEO

面向开发者的 Pandas 简介

面向开发者的 Pandas 简介

作者：Matt Harrison

立即购买

```bash
conda install pandas jupyter xlrd matplotlib
```

这将需要几分钟时间，但会为你提供一个包含大多数已安装库的环境。完成后，运行：

```bash
jupyter notebook
```

你应该有一个笔记本正在运行。一个程序将弹出一个目录列表。祝贺你克服了最困难的部分！

#### 创建一个笔记本

在 Jupyter 网站上，单击右侧的“新建”按钮。这将弹出一个下拉菜单。在下拉菜单中单击 Python，你现在将拥有自己的笔记本。笔记本是 Python 代码和 Markdown 文本的集合。在开始之前，你应该了解一些事情。

首先，有两种模式：

-   **命令模式**：你可以在其中创建单元格、移动单元格、执行它们并更改它们的类型（从代码到 markdown）。
-   **编辑模式**：你可以在其中更改单元格中的内容，非常像一个轻量级的编辑器。你也可以执行单元格。

以下是你需要知道的基本命令指令：

-   `b`：在下方创建一个单元格。
-   `dd`：删除此单元格（没错，是两个连续的“d”）。
-   上/下箭头：导航到不同的单元格。
-   Enter：进入单元格的编辑模式。

以下是你需要知道的编辑指令：

-   `Control-Enter`：运行单元格。
-   `Esc`：进入导航模式。

就是这样。还有更多指令（在命令模式下输入`h`以获取它们的列表），但这是我 90%的时间使用的。那不是很简单吗？

#### 使用 pandas

进入一个单元格并输入（首先通过输入`b`创建一个单元格，然后按 Enter 进入编辑模式）：

```python
import pandas as pd
```

输入`control enter`来运行这个单元格。如果你安装了`pandas`，这不会做太多事情，它只会导入库。然后，它会将你返回到命令模式。为了做一些有趣的事情，我们需要一些数据。在搜索了一段时间后，我和我的儿子在网上找到了一个 Excel 电子表格，其中包含有关总统的相关数据：不是你日常的`csv`文件，而是最好的。我们很幸运，因为`pandas`可以读取 Excel 文件！

在下面创建另一个单元格并输入并运行以下内容：

```python
df = pd.read_excel('http://qrc.depaul.edu/Excel_Files/Presidents.xls' )
```

这可能需要一些时间，因为它需要从 url 获取电子表格，然后处理它。结果将是一个变量`df`（`DataFrame`的缩写），其中包含该电子表格中的禁止数据。

通过创建另一个单元格并在其中放入以下内容，我们可以利用`Jupyter`的`REPL`组件来查看数据。（`Jupyter`实际上是一个花哨的 Python `REPL`，读取评估打印循环。）只需输入变量的名称，`Jupyter`就会对值进行漂亮的打印。

要查看`DataFrame`的内容，请输入并执行：

```python
df
```

这将显示一个漂亮的 HTML 表格内容。当然，如果`pandas`认为内容太多，它会隐藏部分内容。

#### 数据分析和绘图的快捷方式

`DataFrame`有多个列，我们可以评估。我的孩子特别对“政党”列感兴趣。运行以下内容将为你提供仅查看该列的机会：

```python
df['Political Party']
```

`pandas`的伟大之处在于它为我们处理数据的常见任务提供了快捷方式。如果我们想查看所有政党的计数，我们只需要运行这个命令来计算列中值的计数：

```python
df['Political Party'].value_counts()
```

非常简单，但更重要的是，`pandas`与`Matplotlib`绘图库集成。所以我们可以制作这些不错的饼图。以下是操作方法：

```python
%matplotlib inline
df['Political Party'].value_counts().plot(kind="pie")
```

如果你了解 Python 但不了解`Jupyter`，你不会识别第一行。没关系，因为它不是 Python，而是一个“单元格魔法”，或者是一个告诉`Jupyter`它应该在网页中安装绘图的命令。

我稍微更倾向于条形图，因为它允许你轻松地查看值的差异。在饼图上很难判断是否有共和党总统或民主党总统。没问题，这又是一行代码：

```python
df['Political Party'].value_counts().plot(kind="bar")
```

#### 三行代码 = pandas + 电子表格 + 图表

就是这样。通过三行代码（如果我们检查`Jupyter`命令，则是四行），我们可以加载`pandas`库，读取电子表格，并绘制图表：

```python
import pandas as pd
df = pd.read_excel('http://qrc.depaul.edu/Excel_Files/Presidents.xls')
%matplotlib inline
df['Political Party'].value_counts().plot(kind="pie")
```

这不仅仅是分析师或博士可以使用的。`Jupyter`和`pandas`是基本孩子可以成长的工具。如果你是开发人员，你应该花几分钟时间查看所有这些工具。为了好玩，尝试制作一些大学和职业列的图表。你会看到一个有趣的未来事物模式。我未来的计划以及你希望追求的职业。当你继续时，只需要额外的两行代码：

```python
df['College'].value_counts().plot(kind="bar")
df['Occupation'].value_counts().plot(kind="bar")
```

## 第三章：数据的检索、处理与存储

检索、处理和存储数据以供以后重用是大多数 Python 应用程序的核心部分。无论你是在实验室中进行计算还是在开发 Web 应用程序，你都需要以一致的方式保存数据。例如，你可能希望在执行分析后分析结果。或者你可能希望保留注册你网站的人员的电子邮件列表。

无论存储数据是否极其重要，每个应用程序都需要一些方法。你需要考虑一些因素，例如生成的数据量、数据的独立性、你以后将如何使用它等等。在本文中，我们将开始探索存储数据的各种方法。

### 使用 Numpy 的纯文本文件

在硬盘驱动器上存储数据时，一个常见的选择是使用纯文本文件。让我们从一个简单的示例开始，一个给定长度的`numpy`数组。我们可以按以下方式生成这样的数组：

```python
import numpy as np
data = np.linspace(0,1,201)
```

这将生成一个包含 201 个值的数组，这些值在 0 和 1 之间均匀分布。这意味着值将为 0、0.005、0.01 等。如果你想将数据保存到文件中，`numpy`允许你使用`savetxt`方法非常轻松地完成此操作，如下所示：

```python
np.savetxt('A_data.dat', data)
```

随意使用任何文本编辑器打开文件`a_data.dat`。你会看到你有一个数组中所有值的列表。这非常方便，因为该文件可以被任何支持读取文本文件的其他软件读取。到目前为止，这个模型相对简单，因为它只存储一个数组。想象一下，你需要存储两个数组，就像用于创建简单图表的数组一样。首先，我们需要创建两个数组：

```python
x = np.linspace(0, 1, 201)
y = np.random.random(201 )
```

你可以通过执行以下操作轻松保存它们：

```python
np.savetxt('AA_data.dat', [x, y])
```

如果你打开文件，你会看到它不是有两列，而是只有两行非常长的行。这通常不是问题，但是如果你用文字处理器或其他程序打开它，它会使你的文件难以阅读。如果你想将数据保存为两列（或更多），你需要堆叠它们。代码将如下所示：

```python
data = np.column_stack((x, y))
np.savetxt('AA_data.dat', data)
```

再次检查文件，你会看到 x 值在左侧，y 值在另一侧。这样的文件更容易阅读，并且正如我们稍后将看到的，允许你进行部分读取。但是，缺少一些重要的东西。如果有人打开文件，没有关于每列含义的信息。在这种情况下，更简单的解决方案是包含一个描述每列的标题：

```python
header = "X-Column, Y-Column"
np.savetxt('AB_data.dat', data, header=header)
```

再次检查文件，你会看到一个解释每列是什么的标题。注意行的第一个字符是`#`。这是通用的，以便轻松识别哪些行属于标题而不属于数据本身。如果你想包含多行标题，你可以执行以下操作：

```python
header = "X-Column, Y-Column\n"
header += "This is a second line"
np.savetxt('AB_data.dat', data, header=header)
```

上面代码中需要注意的通用事项是第一行末尾的`\n`。这是换行符，等同于在编写文件时按键盘上的 Enter 键。此字符告诉 Python 在将记录写入文件时转到下一行。

### 使用 Numpy 加载保存的数据

显然，保存到文件只是你想做的一半。另一半是读取它。幸运的是，使用`numpy`这很简单：

```python
data = np.loadtxt('AB_data.dat' )
x = data[:, 0]
y = data[:, 1]
```

请注意，它会自动删除标题。使用同一个库（在本例中为`numpy`）的好处是它使读写循环变得非常容易。如果你尝试从由其他程序创建的文件中读取数据，并且该程序使用其他字符来表示注释，你可以非常轻松地修改上面的代码：

```python
data = np.loadtxt('data.dat', comments='@')
```

在上面的示例中，代码将跳过所有以`@`符号开头的行。

### 使用 Numpy 保存部分文件

一种常见的情况是在数据采集或生成过程中保存到文件。这允许你，例如，监控评估的进度，并在程序出现问题时确保数据安全。代码与我们之前执行的代码基本相同，但并不完全相同：

```python
import numpy as np
x = np.linspace(0, 1, 201)
y = np.random.random(201 )
header = "X-Column, Y-Column\n"
header += "This is a second line"
f = open('AD_data.dat', 'wb')
np.savetxt(f, [], header=header)
for i in range(201):
    data = np.column_stack((x[i], y[i]))
    np.savetxt(f, data)
f.close()
```

你需要注意的主要事项是我们使用`open`显式打开文件。这里的重要部分是我们添加到末尾的`wb`。`w`代表写入模式，即如果文件不存在则创建文件，如果文件已存在则将其删除并从头开始。第二个字母`b`是二进制模式，这是让`numpy`将数据附加到文件所必需的。为了生成标题，我们首先保存一个带有标题的空列表。在 for 循环中，我们逐行将每个值保存到文件中。

使用上面的示例，如果你打开文件，你会看到它与之前完全一样。但是，如果你在 for 循环中包含一个 sleep 语句，并打开文件，你会看到部分保存。请记住，并非每个操作系统都允许你同时以两种不同的方式打开文件。此外，并非所有文本工具都能处理来自外部的文件更改，这意味着如果你不重新打开文件，你将看不到文件的更改。

### 刷新更改

如果你开始频繁保存部分数据，你会看到，特别是当你的应用程序崩溃时，一些数据点可能会丢失。写入磁盘是由操作系统处理的阶段，因此其行为可能因你使用的操作系统和计算机的繁忙程度而有很大不同。Python 将写入命令放入队列中，这意味着操作本身可以在以后的时间执行。如果你希望确保正在写入更改，特别是当你知道你的软件可能引发未处理的异常时，你可以包含`flush`命令。就像这样：

```python
f = open('AD_data.dat', 'wb')
for i in range(201):
    [...]
    f.flush()
```

这将确保你每次都在写入磁盘。Python 通常依赖于操作系统默认值来处理写入事件的缓冲。但是，在尝试突破极限时，需要重新获得控制权并了解可能产生的影响。

### With 语句

使用文件时，请确保在完成时关闭它。如果你不这样做，你可能会导致数据损坏。在上面的示例中，你可以看到如果 for 循环中出现错误，`f.close()`行将永远不会执行。为了避免此类问题，Python 提供了 with 语句。你可以这样使用它：

```python
with open('AE_data.dat', 'wb') as f:
    np.savetxt(f, [], header=header)
    for i in range(201):
        data = np.column_stack((x[i], y[i]))
        np.savetxt(f, data)
        f.flush()
        sleep(0.1)
```

第一行是这里的关键部分。我们不是做`f=open()`，而是使用`with`语句。只要我们在块内，文件就会保持打开状态。当块完成时，文件将被关闭，即使块内有异常。`with`允许你节省大量编写，因为你不必处理异常，也不必稍后关闭文件。一开始可能看起来是一个小的收获，但有意识的工程师会广泛使用它。

`with`语句的细节值得单独写一篇文章，这将在未来进行。目前，请记住当你看到它时它的含义。

### 更低级别的写入文本文件

到目前为止，我们已经了解了如何使用`numpy`来保存数据，因为它在许多应用程序中很受欢迎。但是，它可能不适合所有应用程序。Python 有自己的写入和读取文件的方法。让我们开始写一个文件。示例非常简单：

```python
f = open('BA_data.dat', 'w')
f.write('# This is the header')
f.close()
```

或者使用`with`：

```python
with open('BA_data.dat', 'w') as f:
    f.write('# This is the header')
```

`open`命令至少接受一个参数，即文件名。第二个参数是打开文件的模式。基本上，有三种：`r`用于读取，不更改；`a`用于附加或在文件不存在时创建文件；`w`用于创建一个空文件，即使文件已存在。如果没有给出模式，则默认为`r`，如果文件不存在，将引发`FileNotFound`异常。

既然我们已经将标题写入文件，我们需要向其中写入一些数据。例如，我们可以尝试以下操作：

```python
x = np.linspace(0,1,201)
with open('BB_data.dat', 'w') as f:
    f.write('# This is the header')
    for data in x:
        f.write(data)
```

但是，你会看到一个错误`TypeError`，因为你试图写入不是字符串的内容，在本例中是`numpy`数字。因此，首先，你需要将任何你想要写入的内容转换为字符串。对于数字，很简单，你只需要替换一行：

```python
f.write(str(data))
```

如果你打开文件，你会看到一些相当奇怪的东西。标题和数组的所有值都写在同一行，它们之间没有任何分隔。这实际上是预期的，因为你在使用更低级别的命令，你对写入文件的内容和方式有更具体的控制。

如果你记得上一节，你可以使用`\n`字符在写入文件后创建另一行。你的代码将如下所示：

```python
x = np.linspace(0,1,201)
with open('BB_data.dat', 'w') as f:
    f.write('# This is the header\n')
    for data in x:
        f.write(str(data)+'\n')
```

如果你再次打开文件，你会看到所有数据点都很好地堆叠在一起。你还会看到并非所有值都具有相同的长度。例如，你会发现诸如 0.01、0.005 和 0.17500000000000002 之类的元素。前两个有意义，但 0.33 那个可能看起来很奇怪。该数字中的剩余数字是由于浮点错误造成的。你可以在 Oracle 网站（更技术性）或 Wikipedia（更面向普通大众）上阅读更多相关信息。

### 格式化输出

将数据写入磁盘时，最重要的考虑因素之一是如何格式化它以便以后易于阅读。在上一节中，我们已经看到，如果你在每个值后不附加换行符，它们会连续打印在同一行。这使得你的数据几乎难以阅读回。因为每个数字的长度不同，你无法将行分成更小的数据块，等等。

因此，格式化输出对于长期理解你的数据至关重要。Python 提供了多种格式化字符串的方法。我将选择我通常使用的方法，但你可以自由尝试其他选项。让我们首先使用格式化修改上面的示例。你可以这样将每个值打印到不同的行：

```python
x = np.linspace(0,1,201)
with open('BC_data.dat', 'w') as f:
    f.write('# This is the header\n')
    for data in x:
        f.write('{}\n'.format(data))
```

如果你运行代码，输出文件将相同。当你使用 format 时，`{}`将被数据替换。它等同于我们之前使用的`str(data)`。但是，想象一下你希望以相同数量的字符输出所有值，你可以将最后一行替换为：

```python
f.write('{:.2f}\n'.format(data) )
```

这将为你提供诸如 0.00、0.01 等值。你在`{}`之间放置的内容是格式字符串，它告诉 Python 如何将数字转换为字符串。在这种情况下，它告诉它将数字视为具有 2 位小数的定点数。在基本层面上，它看起来非常好，但请注意你正在丢失数据。像 0.005 这样的值被四舍五入为 0.01。因此，你应该确定你想要实现什么，以免丢失大量数据。如果你正在进行 0.1 精度的分析，你可能不关心 0.005，但如果情况并非如此，你就丢失了大量数据。

适当的格式化需要一些调整。由于我们希望存储至少三个小数位，我们应该将行更改为：

```python
f.write('{:.3f}\n'.format(data))
```

现在你存储小数点后 0.33 位。格式化字符串值得单独写一篇文章。但是，你可以在这里看到主要选项。如果你处理的是整数，或者更大的浮点数（不在 0 和 1 之间），你可能需要确定数字将占用多少空间。例如，你可以尝试：

```python
import numpy as np
x = np.linspace(0,100,201)
with open('BC_data.dat', 'w') as f :
    for data in x:
        f.write('{:4.1f}\n'.format(data))
```

此命令告诉 Python 每个数字应总共分配 4 个空格，只有一个小数点。由于大多数数字只有 3 个字符（0.5），数字之前会有一个空格。之后，10.0 将直接从开头开始，小数将被很好地四舍五入。但是，你会看到 100 被移位了一个位置（它占用 5 个，而不是 4 个空格）。

你可以用格式化做很多事情。你可以将数据向左或向右对齐，在任一侧添加空格或其他字符，等等。我保证以后会涵盖这个主题。但是，在进一步了解之前，让我们继续将数据存储到文件中。

### 将数据存储在列中

让我们回顾一下之前的示例，我们在其中存储了两列数据。我们可能想要做同样的事情，而不使用`numpy`的`savetxt`。根据我们对格式化的了解，我们已经可以：

```python
import numpy as np
x = np.linspace(0,100,201)
y = np.random.random(201)
with open('BD_data.dat', 'w') as f :
    for i in range(len(x)):
        f.write('{:4.1f} {:.4f}\n'.format(x[i], y[i]))
```

检查保存的文件，你会看到两列数据，由空格分隔。你可以通过多种方式更改 writeline，例如，你可以有：

```python
f.write('{:4.1f}\t{:.4f}\n'.format(x[i], y[i]))
```

这将在列之间包含一个制表符，而不是空格。你可以根据自己的喜好格式化文件。但是，你应该小心并考虑如果出现异常，你将如何读取文件。

### 读取数据

将文件保存到文件后，能够将其读取回程序中至关重要。第一种方法很奇怪，但它会揭示一个观点。你可以使用`numpy`的`loadtxt`读取使用 writemethod 创建的数据：

```python
import numpy as np
data = np.loadtxt('BD_data.dat')
```

编写文本文件的好处之一是它们通常很容易被其他程序读取。甚至你的文本编辑器也能识别其中一个文件中的内容。当然，你也可以不使用`numpy`，只使用 Python 的内置方法读取文件。最简单的方法是：

```python
with open('BD_data.dat', 'r') as f:
    data = f.read()
```

但是，如果你检查数据，你会看到它是一个字符串。毕竟，纯文本文件实际上是字符串。根据你准备文件的方式，将数据转换为数组、列表等可能非常简单。但是，在进入这些细节之前，另一种读取文件的方法是逐行读取：

```python
with open('BD_data.dat', 'r') as f:
    data = f.readline()
    data_2 = f.readline()
```

在这种情况下，data 将保留标题，因为它是文件的第一行，而`data_2`将保留第一行数据。当然，这只会读取文件的前两行。要读取所有行，我们可以执行以下操作：

```python
with open('BD_data.dat', 'r') as f:
    line = f.readline()
    header = []
    data = [ ]
    while line:
        if line.startswith('#'):
            header.append(line)
        else:
            data.append(line)
        line = f.readline()
```

现在你看到事情变得越来越复杂。打开文件后，我们读取第一行，然后进入一个循环，只要文件中有更多行，该循环就会继续运行。我们开始两个空列表来保存标题和数据。对于每一行，我们检查它是否以`#`开头，这将对应于标题（或注释）。我们将其余行添加到`data`中。

如果你查看 data 变量，你会看到它并不完全可用。如果你读取带有两列的示例，你会看到`data`是一个列表，其中每个问题看起来像`' 0.0t0.02994n'`。如果我们想要重建之前的数据，我们需要反转编写过程。需要注意的主要事项是两个值由`\t`分隔，因此我们的代码将如下所示：

```python
with open('BD_data.dat', 'r') as f:
    line = f.readline( )
    header = []
    x = []
    y = []
    while line:
        if line.startswith('#'):
            header.append(line)
        else:
            data = line.split('\t')
            x.append(float(data[0]))
            y.append(float(data[1]))
        line = f.readline()
```

开始看起来相同，但我们已将数据分成`x`和`y`。在这种情况下，最大的变化是我们使用`split`方法来分隔字符串。由于我们的列由制表符分隔，我们使用字符`\t`。`data`将有两个元素，即两列，我们将每个元素附加到`x`和`y`。当然，我们不需要字符串，而是数字。这就是我们将 data 转换为浮点数的原因。

通过上面的技能，你可以看到可以恢复`numpy`的`loadtxt`的功能，但需要付出很大的努力。上面的代码仅在你有两列时有效，如果你有一个只有 1 列或超过 2 列的文件，它将失败。`loadtxt`没有明确要求期望多少列，它只是解析文本并发现它。但是，你可能并不总是有`numpy`可用，或者有时你需要更高级别的控制来读取或写入数据。

### 向他人学习

开源软件的主要行动点之一是你可以自由查看其代码以了解它们的作用并向它们学习。在上面的示例中，我们建立了一个非常独特的结构，可以处理两列，但不能处理更多或更少。但是，当我们使用`loadtxt`时，我们不需要指定有多少列，该方法将发现它。让我们看看`loadtxt`代码，试图了解它的工作原理并改进我们自己的代码。

你首先需要注意的是`loadtxt`方法，包括注释，长度为 376 行，与我们 10 行长的读取两列的方法相比，这是一个相当大的差异。在第 1054 行，你可以找到`first_vals = split_line(first_line)`，它将你带到第 991 行，其中`numpy`定义了如何分割行。你会看到它实际上在做`line.split(delimiter)`，而`delimiter`可能是`None`（它来自定义`loadtxt`的那一行）。看到那一行会带你到 Python 文档，你可以在其中看到`split`的文档。

我们可以做的是找到第一行数据，使用恒定的分隔符分割它，或者我们可以给 Python 一个机会，通过使用`None`来完成它的工作。当我们读取第一行时，我们将知道有多少列可用，并且我们期望其他行具有相同数量的列。如果不是这种情况，我们应该引发异常，因为数据格式错误。请注意，`loadtxt`还处理将值解析为正确的数据类型。我们假设我们正在处理浮点数，并且我们使用了`float(data[0])`，如果我们尝试加载字符串，这将失败。

以灵活的方式加载数据，例如`numpy`所做的，通常很复杂。查看其他人编写的代码的好处是你可以从经验丰富的工程师那里学到很多东西，你可以看到他们考虑了你可能从未考虑过的问题。你也应该采用同样的方法，而不是依赖于在同一台 PC 上拥有`numpy`。当你认为你正在做某事时，它已经被解决了，试着从那个经验中学习。阅读代码是学习的绝佳资源。

### 保存非数字数据

到目前为止，我们一直在处理数字，这就是使用`numpy`提供如此主要优势的原因。但是，许多应用程序需要处理各种类型的数据。让我们从最用户友好的一个开始：存储字符串。有一个著名的用于学习`AI`的男性和女性数据集，称为 Iris 数据集。它包含三种不同类型花朵的几个参数的观察结果。

我不会在这里复制数据集，但我将仅将其用作灵感。想象一下你标记了一些目标数据，每个数据对应三种选项中的一种特定花朵。但是，并非所有观察都是真实的，有些被标记为假的。我们可以非常轻松地创建一个列表，其中包含一些随机数据：

```python
import random
observations = ['Real', 'Fake']
flowers = ['Iris setosa', 'Iris virginica', 'Iris versicolor']
with open('DA_data.dat', 'w') as f:
    for _ in range(20):
        observation = random.choice(observations)
        flower = random.choice(flowers)
        f.write('{} {}\n'.format(observation, flower))
```

有两种类型的观察，有三种不同类型的花朵。你选择一种随机类型的观察和一种随机花朵，并将其写入文件。当然，我们不必将自己限制在字符串数据。我们也可以保存数值。第一个数据集包含 4 个数值：花萼和花瓣的大小和宽度。我们可以通过更改文本来添加一些假数据：

```python
import random
observations = ['Real', 'Fake']
flowers = ['Iris setosa', 'Iris virginica', 'Iris versicolor']
with open('DB_data.dat', 'w') as f:
    for _ in range(20):
        observation = random.choice(observations)
        flower = random.choice(flowers)
        sepal_width = random.random()
        sepal_length = random.random()
        petal_width = random.random()
        petal_length = random.random()
        f.write('{} {} {:.3f} {:.3f}\n'.format(observation,
            flower,sepal_length,sepal_width,petal_length,petal_width) )
```

如果你查看文件，你会看到你拥有与之前相同的数据，另外还有 4 个数字字段。可能，你已经看到了该方法的局限性。但是，让我们更详细地了解它。

### 读取非数字数据

与之前一样，读取非数字数据与读取数字数据一样简单。例如，你可以执行以下操作：

```python
with open('DB_data.dat', 'r') as f:
    line = f.readline()
    data = []
    while line:
        data.append(line.split(' '))
        line = f.readline()
    print(data)
```

你看到我们正在分割空格，这在上面的示例中被认为是一个好主意。但是，如果你查看数据，你会看到花朵的名称被分割了，我们最终得到 6 个元素的行，而不是预期的 5 个。这是一个主要示例，因为每个字段恰好有一个空格，因此我们可以将属于名称的两个字段合并。

更复杂的数据，例如句子，将需要更仔细的处理。在句子中，你将有可变数量的空格，因此你将遇到巨大的困难来确定哪些元素属于哪个数据段。你可以在保存文件时用逗号替换空格，这将起作用，前提是你要保存的数据中没有逗号。

如果你用逗号分隔数据，你将拥有一个通常称为逗号分隔值或`csv`的文件。你可以在 Github 上查看我创建的文件的输出。这种类型的文件可以被文本读取器以及数字程序（如 Excel、Libre Office、Matlab 等）解释。如果你查看 Github 上的文件，你会发现它看起来格式良好。有一些标准，你可以尝试模仿它们。

当然，如果你的数据中有逗号，文件将被破坏。文件的完整性将很好，但很难确定如何在没有错误的情况下再次读取它。存储数据是为了让你可以读回，如果过程中有异常，你将不确定你的数据意味着什么。你不必使用逗号，也不必使用单个字符。你可以用分号分隔数据。

当你存储数据时，你需要考虑存储过程，但也要考虑以后以明确方式读取它的过程。如果你只存储数字数据，选择一个字符来分隔特征可能看起来是个好主意。使用逗号可能看起来是正确的，直到你发现在某些国家，逗号分隔数字的小数部分。

一周前，我们已经了解了如何将数据保存到纯文本文件中，这些文件可以被任何编辑器或其他程序读取。我们还发现，如果你用逗号分隔数据，你的文件将遵循一个标准，因此它将与其他应用程序（如电子表格）兼容。这种方法的一个主要限制是，如果数据本身包含逗号，你的文件可能不再清晰。

在这里，我们将讨论数据的编码。这将使我们了解为什么你用 Python 保存的内容可以被普通文字处理器或 Web 浏览器读取。我们还将看到，如果你以适当的方式编码数据，你可以节省磁盘空间。最后，你将对保存纯文本文件和二进制数据之间的区别有一个实际的了解。

### 保存文本文件到底意味着什么

一周前，你已经看到了许多保存文本文件的方法。最明显的特征之一是这些文件可以被任何必要的文本工具打开，你不需要 Python 来读取它们。这已经应该表明存在一个基本属性，允许程序相互共享文件。

正如你可能已经听说的那样，计算机不识别字母或颜色，它们只识别 1 和 0。这意味着应该有一种方法将这种类型的数据解释为字母（或数字，或颜色）。将一种表示形式转换为另一种表示形式的方法称为编码。你可能已经听说过`ascii`或`Unicode`。这些是定义如何将字节流（例如 1 和 0）解释为你现在在屏幕上看到的字母的方法。

`ASCII`代表美国信息交换标准代码。它是将字节转换为字符以及反向转换的最佳方式的标准。如果你查看`ASCII`表，你会看到它定义了如何将 0 到 127 的数字转换为字符。128 个选择确实不是一个随意的选择，它是 7 位或 7 个 1 和 0 的序列可以产生的所有组合。你还可以看到扩展的`ascii`表，它添加了多达 255 个（例如 8 位）的所有字符。

我们应该做一个快速测试。我们可以创建一个 0 到 255（8 位）范围内的整数数组，并将其保存到文件中，然后将该文件的大小与数组的大小进行比较。代码将如下所示：

```python
import sys
import numpy as np
x = np.linspace(0, 255, 256, dtype=np.uint8)
with open('AA_data.dat', 'w') as f:
    for data in x:
        f.write(str(data)+'\n')
```

数组的每个元素都是 8 位长（或 1 个字节）。我们存储 256 个元素，因此我们期望文件大小为 256 字节。但是，如果你测试它，你会看到它比这更大：大约 914 字节。这个差异不是微不足道的，那么它来自哪里？

我们存储了 256 个元素，但文件中有更多数字。10 个元素是 1 位数长，90 个是 2 位数，156 个是 3 位数长。总共有 658 个数字，加上 256 个换行符。如果你将它们加起来，你得到正好 914。这意味着每个字符正好占用 1 个字节或 8 位。如果你在 Windows 上，还有一个额外的考虑，因为换行符被替换为两个字符，因此你必须添加 512 个字符而不是 256 个。

当你想写入 1 时，它占用 1 个字节。但是，当你存储 10 时，它将占用 2 个字节。你需要记住，在八位的整数部分中，两者占用相同的内存量。通过这个简单的示例，你开始看到在保存数据时需要考虑许多小细节。

### 文本数据的各种编码

你可能在上一节中说过`ASCII`仅限于一组字符。如果你需要编写特定语言的字符，例如西班牙语的ñ，你必须依赖不同的规则。这导致了数百种编码的出现，它们之间的兼容性很小。如果你是 Notepad++用户，你可以在菜单上看到你可以选择文件的编码。

当你打开一个文本文件时，程序需要将字节转换为字符，主要是通过查找表。如果你更改该表，你将更改输出。如果你使用文本工具（如 Notepad++），你会看到你可以选择文件的编码。在菜单上选择编码，然后在字符集中，你会发现大量的选择。如果你玩它，你会看到输出可能会改变，特别是如果有来自不同语言的特殊字符。

问题变得更加严重，因为网站的用户来自不同的国家，希望使用不同的字符集。这就是为什么出现了一个覆盖标准，称为`Unicode`。`Unicode`包含并扩展了`ascii`表，最多支持 32 位字符，这是数十亿种不同的选择。`Unicode`包含来自现代和古代语言的大量字符，以及你已经熟悉的所有表情符号。

如果你想指定保存文件时使用的编码，你可以执行以下操作：

```python
import codecs
data_to_save = 'Information to Save'
with codecs.open('AB_unicode.dat', 'w', 'utf-8') as f:
    f.write(data_to_save)
```

在上面的代码中，重要的是说`utf-8`的那一行。`Unicode`有许多实现，每个实现使用不同的位数。你可以在 8、16 和 32 之间进行选择。你也可以将编码更改为`ascii`。作为练习，考虑一下当你保存数据时需要多少空间。用文本工具打开保存的文件，看看你是否能看到消息。

### 保存 Numpy 数组

上周我们已经看到可以将`numpy`数组保存到任何编辑器都可以读取的文本文件中。这意味着数据将被转换为`ascii`（或`Unicode`），然后写入文件。根据你存储的数字数量，很难确定它将占用多少空间。`Numpy`还提供了另一种以二进制格式存储数据的方法。

我们在上一篇文章中所做的就是将数组转换为其字符表示，这将使我们能够在屏幕上读回它。但是，有时我们可能不想读回，我们真的希望我们的任务能够加载数据回来。因此，我们应该直接将字节保存到磁盘，而不是它们的字符串表示。

我们首先创建一个数组，然后将其保存为`numpy`二进制和`ascii`以进行比较：

```python
import numpy as np
a = np.linspace(0, 1000, 1024, dtype=np.uint8)
np.save('AC_binay', a)
with open('AC_ascii.dat', 'w') as f:
    for i in a:
        f.write(str(i)+'\n')
```

你将得到两个不同的文件，一个名为`'AC_binary.npy'`，另一个名为`'AC_ascii.dat'`。后者可以用任何文本工具打开，而前者将给你一个普通的文件。如果你比较大小，你会看到二进制文件比 ascii 文件占用更少的内存。

首先，你需要注意上面代码中的一些奇怪之处。我们指定数组的类型为`np.uint8`，这意味着我们使用 8 位整数。使用 8 位，你可以达到 2⁸-1，即 255。此外，由于我们正在创建一个 0 到 1000 之间的线性空间，包含 1024 个元素，每个元素都将被四舍五入。但是，这个讨论是为了让你开始思考一些数据类型以及它们的含义。如果你检查 ascii 文件，你会看到数字增加到 255，然后从零开始。

因此，我们有 1024 个数字，每个占用 8 位，或相当于 1 个字节。因此，数组将占用 1KB（1 千字节），但我们保存的文件比这更大（大约 1.12KB）。你可以计算 ascii 文件并查看是否可以预测其大小。让我们改为创建一个包含 1 的数组的文件：

```python
import numpy as np
a = np.ones((1024), dtype=np.uint8)
np.save('AD_binay', a)
with open('AD_ascii.dat', 'w') as f:
    for i in a:
        f.write(str(i)+'\n')
```

首先要注意的是 ascii 文件现在比上面的示例小。你为每个值保存两个字符（1 和换行符），而之前你每行最多可以有四个字符。但是，`numpy`二进制文件的大小相同。如果你运行上面的代码，但将数组的类型指定为`np.uint16`，会发生什么？

你会看到 ascii 文件仍然占用相同的空间，正好 2KB（或 Windows 上的 3KB）。但是，`numpy`二进制格式占用更多空间，正好多 1KB。数组本身占用 2KB 内存，还有额外的 0.12KB，与之前一样。这已经给了我们一个线索，但你可以继续测试。将类型更改为`np.uint32`，你会看到 ascii 数据仍然大小相同，但二进制文件比之前多占用 2KB。再次，你将 4KB 保存到一个占用 4.12KB 的文件中。

`numpy`节省的那些额外的 0.12KB 相当于我们在上一篇文章中创建的标题。二进制文件还需要存储数据以便被解释。你还需要注意，你存储的不仅仅是“一个数字”，你还在存储它的数据类型。下次你检查该文件时，你将拥有一个 8、16 或 32 位变量。而 ascii 文件则没有该信息。

通过这些示例，它可能看起来保存 ascii 文件比保存二进制文件更好。我们需要了解如果你的数组中有除 1 以外的其他内容会发生什么：

```python
import numpy as np
a = np.linspace(0,65535,65536, dtype=np.uint16)
np.save('AE_binay', a)
with open('AE_ascii.dat', 'w') as f:
    for i in a:
        f.write(str(i)+'\n')
```

比较两个文件的大小，并尝试了解为什么它们如此不同。

### Pickle 简介

到目前为止，我们已经讨论了如何将字符串或`numpy`数组保存到文件中。但是，Python 允许你表示多种类型的文件结构，例如列表、字典、自定义对象等。你可以考虑如何将列表转换为字符串序列，并使用相反的操作来恢复变量。这就是我们在将数组写入纯文本文件时所做的。

但是，这很麻烦，因为它完全容易受到小更改的影响。例如，保存数字列表与混合数字和字符串的列表并不相同。幸运的是，Python 附带了一个允许我们保存几乎所有我们需要的东西的包，称为`Pickle`。让我们首先在现实生活中研究它，然后看看它是如何工作的。

想象一下你有一个混合了一些数字和一些字符串的列表，你想将它们保存到文件中，你可以执行以下操作：

```python
import pickle
data = [1, 1.2, 'a', 'b']
with open('AF_custom.dat', 'wb') as f:
    pickle.dump(data, f)
```

如果你尝试用文本编辑器打开文件`AF_custom.dat`，你会看到一堆奇怪的字符。请注意，我们以`wb`模式打开文件，这意味着我们像以前一样写入，但文件是以二进制格式打开的。这是允许 Python 将字节流写入文件的特性。

如果你想将数据加载回 Python，你可以执行以下操作：

```python
with open('AF_custom.dat', 'rb') as f:
    new_data = pickle.load(f)
    print(new_data)
```

再次注意，我们使用`rb`而不是仅仅`r`来打开文件。然后你确实将`f`的内容加载到名为`new_data`的变量中。

`Pickle`将一个对象（在上面的示例中是一个列表）转换为一系列字节。该过程称为序列化。负责序列化数据的算法特定于 Python，因此它不能直接与其他编程语言一起使用。在 Python 中，序列化对象称为 pickling，当你反序列化时，它被称为 unpickling。

#### Pickling numpy 数组

你可以使用`Pickle`来保存不同类型的变量。例如，你可以使用它来存储`numpy`数组。让我们看看当你使用默认的`numpy`保存方法和`Pickle`时会发生什么：

```python
import numpy as np
import pickle
data = np.linspace(0, 1023, 1000, dtype=np.uint8)
np.save('AG_numpy', data)
with open('AG_pickle.dat', 'wb') as f:
    pickle.dump(data, f)
```

与之前的示例一样，`numpy`文件将正好占用 1128 字节。1000 个用于数据本身，128 个用于附加信息。`pickle`文件将占用 1159 字节，考虑到它是一个通用方法而不是特定于`numpy`的，这并不算太差。

要读取文件，你做的与之前完全相同：

```python
with open('AG_pickle.dat', 'rb') as f:
    new_data = pickle.load(f)
    print(new_data)
```

如果你检查数据，你会看到它确实是一个`numpy`数组。如果你在未安装`numpy`的位置运行代码，你会看到以下错误：

```
Traceback (most recent call last):
  File "AG_pickle_numpy.py", line 14, in
    new_data = pickle.load(f)
ModuleNotFoundError: No module named 'numpy'
```

因此，你已经看到`pickle`在引擎盖下做了很多事情，比如尝试导入`numpy`。

#### Pickling 函数

为了向你展示`Pickle`确实很灵活，你将了解如何存储函数。你可能已经听说 Python 中的一切都是对象，而`Pickle`实际上是序列化对象的一种方法。因此，它实际上存储的是什么并不重要。对于一个函数，你会有这样的东西：

```python
def my_function(var):
    new_str = '='*len(var)
    print(new_str+'\n'+var+'\n'+new_str)

my_function('Testing')
```

这是一个函数的简单示例。它用`=`符号包围文本。存储此函数与存储任何其他对象完全相同：

```python
import pickle
with open('AH_pickle_function.dat', 'wb') as f:
    pickle.dump(my_function, f)
```

并且要加载它并使用它，你会这样做：

```python
with open('AH_pickle_function.dat', 'rb') as f:
    new_function = pickle.load(f)
    new_function('New Test' )
```

#### Pickle 的限制

为了让`Pickle`工作，你需要能够访问你正在 pickling 的对象的定义。在上面的示例中，你已经看到你需要导入`numpy`才能 unpickle 一个数组。但是，如果你尝试从与创建它不同的文件中 unpickle 你的函数，你会得到以下错误：

```
Traceback (most recent call last):
  File "", line 2, in
AttributeError: Can't get attribute 'my_function' on
```

如果你想在另一个文件中 unpickle 一个函数（很可能就是这种情况），你可以执行以下操作：

```python
import pickle
from AH_pickle_function import my_function
with open('AH_pickle_function.dat', 'rb') as f:
    new_function = pickle.load(f )
```

现在，显然，你可以看看这有什么用。如果你导入了`my_function`，你不需要加载 pickled 文件。这是真的。存储一个函数或类没有意义，因为无论如何你都已经定义了它。最大的区别在于你需要存储类的实例的情况。让我们定义一个存储其实例化时间的类：

```python
import pickle
from time import time
from datetime import datetime
class MyClass:
    def __init__(self):
        self.init_time = time()
    def __str__(self):
        dt = datetime.fromtimestamp(self.init_time)
        return 'MyClass made at {:%H:%M on %m-%d-%Y}'.\
format(dt)

my_class = MyClass()
print(my_class)
with open('AI_pickle_object.dat', 'wb') as f :
    pickle.dump(my_class, f)
```

如果你这样做，你将拥有一个存储其创建时间的对象，如果你打印该对象，你会看到格式良好的日期。还要注意，你正在保存`my_class`而不是`MyClass`到 pickled 文件中。这意味着你正在保存类的实例，其中包含你定义的属性。

从另一个文件中，你可能想要加载你保存的内容。你需要导入`MyClass`类，否则实例本身将是你保存的内容：

```python
import pickle
from AI_pickle_object import MyClass
with open('AI_pickle_object.dat', 'rb') as f:
    new_class = pickle.load(f)
    print(new_class)
```

请注意，我们没有导入`time`或`datetime`，只是`pickle`用于加载对象和类本身。`Pickle`是一个很好的工具，当你需要保存对象的精确状态以便以后了解工作时。

#### Pickle 的危险

如果你环顾四周，你会发现许多人警告`Pickle`不安全。主要原因是当你 unpickle 时，任意代码可以在机器上执行。如果你是唯一使用文件的人，或者你真的信任给你文件的人，就不会有问题。但是，如果你正在构建在线服务，那么 unpickle 由任意用户发送的数据可能会产生后果。

当`Pickle`运行时，它将寻找一个名为`__reduce__`的特殊方法，该方法指示对象如何被 pickled 和 unpickled。无需深入细节，你可以指定一个可调用对象，该对象将在 unpickle 时执行。在上面的示例中，你可以将额外的方法添加到`MyClass`：

```python
class MyClass:
    def __init__(self):
        self.init_time = time()
    def __str__(self):
        dt = datetime.fromtimestamp(self.init_time)
        return 'MyClass made at {:%H:%M:%S on %m-%d-%Y}'.\
format(dt)
    def __reduce__(self):
        return (os.system, ('ls',) )
```

再次运行代码以保存 pickled 文件。如果你运行文件以加载 pickled 对象，你会看到你完成文本的文件夹中的所有内容都显示出来。Windows 用户可能看不到它发生，因为根据你使用 Power Shell 还是 CMD，`ls`命令未定义。

这是一个非常天真的示例。除了`ls`，你应该删除一个文件，与外部攻击者建立连接，将所有文件发送到服务器等。你可以看到，如果你允许其他人在你的计算机上执行命令，最终会发生不好的事情。

对于绝大多数最终用户来说，`Pickle`的安全风险非常低。最重要的问题是信任 pickled 文件的来源。如果是你自己、同事等，那么你应该没问题。如果你的 pickled 文件的来源不可靠，你应该注意风险。

你可能会问为什么 Python 会打开这个安全漏洞。很好的答案是，通过能够指定如何 unpickle 一个对象，你可以更高效地存储数据。这个想法是你可以定义如何重新创建一个对象，而不是它包含的所有数据。对于`numpy`数组，想象一下你定义一个 1024X1024 元素的矩阵，全部为 1（或零）。你可以存储每个值，这将占用大量内存，或者你可以直接告诉 Python 运行`numpy`并创建矩阵，这不会占用太多空间（只是一行代码）。

拥有控制权总是更好。如果你想确保不会发生不好的事情，你需要学习其他序列化数据的方法。

**注意**

如果你像上面的示例中那样使用`Pickle`，你应该考虑将`pickle`更改为`cPickle`，这是一个相同的算法，但直接用`C`编写，运行速度快得多。

### 使用 JSON 进行序列化

序列化背后的主要思想是将对象转换为其他东西，可以“轻松”存储或传输。`Pickle`是一种特别有用的方法，但在安全性方面存在一些限制。此外，`Pickle`的结果不可读，因此更难检查文件的内容。

JavaScript 对象表示法，简称`JSON`，已成为与 Web 服务交换数据的通用标准。它是一种定义如何格式化字符串的规范，这些字符串稍后可以转换为变量。让我们首先看一个带有字典的简单示例：

```python
import json
data = {'first': [0, 1, 2, 3],
              'second': 'An example string'}
with open('AK_json.dat', 'w') as f:
    json.dump(data, f)
```

如果你打开文件，你会看到结果是一个文本文件，可以用文字处理器轻松读取。此外，你可以通过查看文件内容快速识别数据是什么。你还可以定义更复杂的数据结构，例如字典和列表的混合。要读回`json`文件，你可以执行以下操作：

```python
with open('AK_json.dat', 'r') as f:
    new_data = json.load(f)
```

`Json`很方便，因为它可以格式化数据，以便与其他编程语言共享，通过设备传输，并在每次保存到文件时轻松检查。但是，如果你尝试保存类的实例，你会得到这样的错误：

```
TypeError: Object of kind 'MyClass' is not JSON serializable
```

`JSON`也无法开箱即用地与`numpy`数组一起使用。

### 结合 JSON 和 Pickle

正如你所看到的，`JSON`是一种将文本写入文件的方法，其格式使得加载数据并将其转换为列表、字典等变得容易。另一方面，`Pickle`将对象转换为字节。最好将两者结合，将字节写入文本文件。结合纯文本和字节可能是一个好主意，如果你希望用眼睛查看文件的部分内容，同时保留保存复杂结构的可能性。

我们追求的并不那么复杂。我们需要一种将字节转换为`ASCII`字符串的方法。如果你记得本文开头的讨论，有一个标准的`ASCII`可以将字节转换为你可读的字符。当网络开始流行时，人们需要超越简单的单词。因此，出现了另一个标准，你可以将字节转换为字符。这称为`Base64`，被大多数编程语言支持，而不仅仅是 Python。

例如，我们将生成一个`numpy`数组，我们将`pickle`它，然后我们将创建一个包含该数组和当前时间的字典。代码如下：

```python
import pickle
import json
import numpy as np
import time
import base64
np_array = np.ones((1000, 2), dtype=np.uint8)
array_bytes = pickle.dumps(np_array)
data = {'array': base64.b64encode(array_bytes).decode('ascii'),
              'time': time.time(),}
with open('AL_json_numpy.dat', 'w') as f:
    json.dump(data, f)
```

**注意**

在上面的示例中，我们使用`pickle.dumps`而不是`pickle.dump`，它返回数据而不是将其写入文件。

你可以随意查看文件。你会看到你可以读取其中的一些部分，比如“array”这个词和它被创建的时间。但是，数组本身是一系列没有意义的字符。如果你想加载文件，你需要按相反的顺序重复该函数：

```python
import pickle
import base64
import json
with open('AL_json_numpy.dat', 'r') as f:
    data = json.load(f)
    array_bytes = base64.b64decode(data['array'])
    np_array = pickle.loads(array_bytes)
    print(data['time'])
    print(np_array)
    print(type(np_array))
```

第一步是打开文件并读取它。然后，你获取`base64`编码的`pickle`并解码它。输出直接是 pickled 数组，你继续 unpickle 它。你可以打印值并看到你已经成功恢复了`numpy`数组。

现在，你可能会问自己两个问题。为什么要费心 pickling、编码并通过`json`序列化，而不是直接 pickling 数据字典。以及为什么我们先 pickled 数组，然后在`base64`中编码，而不是直接写入`pickle`的输出。

首先，如果你用其他程序查看数据，费心是合理的。保存可以轻松读取的额外信息的文件有助于快速确定它是否是你想要读取的文件。例如，你可以用文字处理器打开文件，看到日期不是你感兴趣的，然后继续。

第二个问题实际上更深入。请记住，当你写入纯文本文件时，你依赖于特定的编码。目前最广泛使用的是`utf-8`。这极大地限制了你将字节写入磁盘的方式，因为你只能使用有限的字符集。`Base64`处理仅使用允许的字符。

但是，你需要记住`base64`是在相当长一段时间前创建的，用于通过设备传输数据。这使得`base64`比它可能的更慢、更占内存。如今，由于`Unicode`，你不必受限于`ascii`规范。但是，坚持使用标准是确保代码在多个系统中兼容的好习惯。

### 其他序列化选项

我们已经了解了如何使用`Pickle`和`JSON`序列化对象，然而，它们并不是仅有的两个选择。毫无疑问，它们是最流行的，但你可能会遇到打开由不同程序创建的文件的挑战。例如，LabView 通常使用`XML`而不是`JSON`来存储数据。

虽然`JSON`可以很好地转换为 python 变量，但`XML`更复杂。通常，`XML`文档来自外部源，例如网站或其他程序。要加载这些文件中的数据，你需要依赖`ElementTree`。查看链接以获取官方文档，了解其工作原理。

另一个选择是`YAML`。它是一种简单的标记语言，例如 Python，使用空格来分隔内容块。`YAML`的优点是它很容易输入。例如，想象一下你正在使用文本数据作为程序的输入。当你查看选择时，文件将被轻松解析。`YAML`文件如下所示：

```yaml
data:
  creation_date: 2018-08-08
  values: [1, 2, 3, 4]
```

要读取文件，你需要安装一个名为`PyYAML`的包，实际上使用`pip`：

```bash
pip install pyyaml
```

读取的文本如下所示：

```python
import yaml
with open('AM_example.yml', 'r') as f:
    data = yaml.load(f)
    print(data)
```

你也可以编写一个`yaml`文件：

```python
import yaml
from time import time
data = {'values': [1, 2, 3, 4, 5],
              'creation_date': time(),}
with open('AM_data.yml', 'w') as f:
    yaml.dump(data, f)
```

讨论`YAML`超出了本文的范围，但你可以在网上找到大量信息。`YAML`仍然不是一个标准，但它正在获得动力。用`YAML`编写配置文件感觉非常自然。与`XML`相比，需要的编写量要少得多，而且在我看来，它比`JSON`看起来更有条理。

### 使用数据库存储数据

可能听起来比实际更复杂。在本文中，我们将介绍如何使用数据库来存储各种类型的数据。我们将首先回顾如何搜索特定参数以及如何准确获取所需内容。

在之前的文章中，我们已经了解了如何将数据保存到纯文本文件中，这只是序列化我们对象的一种独特方法。在下一篇文章中，我们已经了解了如何使用 Python 的内置工具将复杂对象序列化为二进制文件。在本文中，我们将研究另一个非常宝贵的模块，称为`SQLite`，它将使我们能够将数据存储在数据库中。

### 数据库

你可能听说过网站的数据库。它是存储你的用户名、电子邮件和密码的地方。它是服务保存所有关于你的数据的地方。但是，数据库也可以用于较小规模的项目，例如用于控制查找中心设备的软件或用于数据分析。

数据库的最简单形式可以被认为是一个带有列和行的表。如果你曾经使用过电子表格，它看起来完全像那样。`Pandas`的 DataFrames 具有类似的格式。带有每列标题和每行不同条目的表。这实际上迫使你以有序的方式存储数据。

与数据库合作是一项艰巨的任务，因为它通常涉及学习另一种脚本语言来存储和检索数据。在本教程中，你将熟悉其中一种称为`SQL`的语言的基础知识。仅凭基础知识，你就可以完成很多事情。

需要提到的重要一点是，通常你需要安装更多软件才能使用数据库。如果你曾经考虑过`MySQL`或`Postgres`，你可能知道这些是需要整个课程的大型库。但是，Python 打包了`SQLite`，一个非常简单、单文件的数据库。运行此处的示例不需要额外的软件。

### 创建一个表

让我们快速从`SQLite`开始。使用数据库需要做的第一件事是创建数据库本身。对于`SQLite`，这将是一个文件。就这么简单：

```python
import sqlite3
conn = sqlite3.connect('AA_db.sqlite')
conn.close()
```

当你使用 connect 时，`SQLite`将尝试打开你指定的文件，如果文件不存在，它将创建一个新文件。有了数据库后，你需要在其中创建一个表。这就是我之前提到的`SQL`语言变得至关重要的地方。我们需要假设你想创建一个存储两个变量的表：实验的描述和执行实验的人的名称。你会这样做：

```python
import sqlite3
conn = sqlite3.connect('AA_db.sqlite')
cur = conn.cursor()
cur.execute('CREATE TABLE experiments (name VARCHAR, description VARCHAR)')
conn.commit()
conn.close()
```

打开（或创建）数据库后，我们需要创建一个游标。游标将允许你执行`SQL`代码。要创建一个表，我们需要使用以下命令：

```sql
CREATE TABLE experiments (name VARCHAR, description VARCHAR)
```

它非常具有说明性：你正在创建一个名为 experiments 的表，其中包含两列：name 和 description。每一列的类型都是`VARCHAR`。现在不要担心太多。最后一行将更改保存到数据库，然后关闭连接。恭喜，你创建了你的第一个表！

现在的问题是，你所做的事情没有输入。如果你使用`PyCharm`，例如，它附带了一个内置的`SQLite`实现。因此，你可以直接单击文件，你几乎肯定会找到数据库的内容。你也可以尝试像`SQLite program`这样的应用程序来查看文件。还有一个 Firefox 插件。

### 向数据库添加数据

既然你有了数据库，现在是存储一些数据的好机会。所有模型都通过创建连接和游标开始，我们将从此开始，但你应该将其添加到你的代码中。向数据库添加数据也涉及使用`SQL`。你应该这样做：

```python
cur.execute('INSERT INTO experiments (name, description) values ("Aquiles", "My experiment description")')
conn.commit()
```

你可以根据需要多次运行此命令，如果你使用外部工具检查数据库，你会看到你继续向表中添加行。如上所述，如果你使用变量而不是纯文本，`SQL`代码可能会引发问题。

想象一下你尝试保存一个包含字符`"`的字符串。`SQL`会感觉到你变量中的`"`只是关闭了参数，它会引发错误。更糟糕的是，如果它是由其他人构建的变量，这可能会引发所谓的`SQL`注入。同样，`Pickle`可以用来运行任意代码，`SQL`可以被欺骗来执行不良操作。不久之后，你几乎肯定会理解 XKCD `SQL`注入笑话。

向表中添加新条目的正确方法是：

```python
cur.execute('INSERT INTO experiments (name, description) VALUES (?, ?)',
            ('Another User', 'Another Experiment, but using " other characters"'))
conn.commit()
```

假设数据库的访问权仅属于你，例如你不会从公众那里获取元素，那么你不必太担心安全性。尽管如此，了解这一点很重要。

### 检索数据

既然你有了一些存储在数据库中的数据，我们可能应该检索它。你可以这样做：

```python
cur.execute('SELECT * FROM experiments')
data = cur.fetchall()
```

第一行要求 experiments 中的所有列。这就是`*`的含义。第二行只是获取值。我们使用了`fetchall()`，但你可能还想使用`fetchone()`来只获取一个元素。

到目前为止，没有什么特别的。想象一下你只想获取特定用户参与的条目。你可以这样做：

```python
cur.execute('SELECT * FROM experiments WHERE name="Aquiles"')
data_3 = cur.fetchall()
```

**注意**

`SQL`对其指令不区分大小写。`SELECT`或`select`或`Select`意味着相同。但是，如果你将`Aquiles`更改为`aquiles`，结果将不同。

当然，也可能没有与你的条件匹配的行，因此结果将是一个空列表。再次记住，我们正在寻找的`Aquiles`可能是一个变量，如果你有特殊字符，你可能会遇到`SQL`错误。

现在，有两个问题可能已经出现在你的脑海中。一方面，没有办法引用数据库中的特定列。两个具有相同内容的条目彼此无法区分。

另一个更多的是功能需求。想象一下你想保存更多关于用户的信息，而不仅仅是名称。向 experiments 数据库添加额外的列没有意义，因为我们会复制大量数据。在理想情况下，我们将创建一个新表，仅用于注册用户及其数据。

### 添加主键

如果你曾经使用过任何电子表格软件甚至`Pandas DataFrame`，你可能已经看到每一行都与一个数字相关联。这很方便，因为一旦你发现大数据在第 N 行，你只需记住该数字并直接检索数据。

我们创建的表没有这个编号，也称为主键。添加另一个列通常不是问题，但由于我们正在处理主键，`SQLite`不允许我们一步完成。我们应该创建另一个表，复制前一个表的内容，等等。由于我们只有玩具数据，我们可以从头开始。

首先，我们将从数据库中删除表，丢失其所有内容。然后我们将创建一个新表，包含其主键，并向其中添加一些内容。我们可以用一个很长的`SQL`命令完成所有这些，而不是运行多个`cur.execute()`。为此，我们使用 Python 的三引号文档：

```python
sql_command = """
DROP TABLE IF EXISTS experiments;
CREATE TABLE experiments (id INTEGER,
    name VARCHAR ,
    description VARCHAR,
    PRIMARY KEY (id));
INSERT INTO experiments (name, description) values ("Aquiles", "My experiment description");
INSERT INTO experiments (name, description) values ("Aquiles 2", "My experiment description 2");
"""
cur.executescript(sql_command)
conn.commit()
```

这里的重要部分是`SQL`命令。首先，如果表存在，我们删除它。如果它不存在，它将引发错误，其余代码将不会执行。然后，我们创建另一个表，其中包含一个名为`id`的新列，类型为整数。在最后，我们将该标识定义为表的主键。最后，我们向表中添加两个条目。

如果再次运行检索代码，你会看到每个元素都有一个唯一的数字来标识它。如果我们想检索第一个（或第二个等）元素，我们可以这样做：

```python
cur.execute('SELECT * FROM experiments WHERE id=1')
data = cur.fetchone( )
```

请注意，我们使用`fetchone`而不是`fetchall`，因为我们知道输出应该只有一个元素。检查如果你使用两种方式从数据库获取数据，有什么区别。

添加主键对于减少检索所需数据的时间至关重要。不仅因为它允许你引用特定条目，还因为数据库的工作方式，通过其键访问记录要快得多。

### 字段的默认值

到目前为止，我们只使用了两种类型的变量：`VARCHAR`和`INTEGER`。`varchar`用于执行实验的人的名称及其描述，而整数仅用于`id`编号。但是，我们可以扩展更复杂的表。例如，我们可以确定类型以及长度的限制。我们还可以指定默认值，简化向表中存储新条目的操作。这样做的好处之一是我们的数据将保持一致。

想象一下你想存储实验运行的日期，你应该包含一个额外的字段，每次创建新实验时，你也包含一个带有日期的字段，或者你告诉数据库自动包含日期。在创建表时，你应该这样做：

```sql
DROP TABLE IF EXISTS experiments;
CREATE TABLE experiments (id INTEGER,
    name VARCHAR,
    description VARCHAR,
    performed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id));
INSERT INTO experiments (name, description) values ("Aquiles", "My experiment description");
INSERT INTO experiments (name, description) values ("Aquiles 2", "My experiment description 2");
```

注意名为`performed_at`的新字段，它使用`TIMESTAMP`作为其类型，并且还显示一个`DEFAULT`值。如果你检查两个插入的实验（你可以使用上一个示例的代码），你会看到有另一个带有当前日期和时间的字段。你还可以为其他字段指定默认值，例如：

```sql
CREATE TABLE experiments (id INTEGER,
    name VARCHAR DEFAULT "Aquiles",
    description VARCHAR ,
    performed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ,
    PRIMARY KEY (id));
```

下次你添加另一个实验时，如果你没有指定执行它的用户，它将默认为`Aquiles`（我的名字）。指定默认值是避免数据丢失的有用方法。例如，`performed_at`将始终被添加。这确保了即使有人忘记明确声明实验的时间，至少也做出了一个合理的假设。

### SQLite 数据类型

`SQLite`与其他数据库管理器（如`MySQL`或`Postgres`）不同，因为它在数据类型和长度方面具有灵活性。`SQLite`仅定义 4 种字段类型：

-   `NULL`。该值是一个`NULL`值。
-   `INTEGER`。该值是一个有符号数字，根据值的大小存储在 1、2、3、4、6 或 8 个字节中。
-   `REAL`。该值是一个浮点值，存储为 8 字节 IEEE 浮点数。
-   `TEXT`。该值是一个文本字符串，使用数据库编码（`UTF-8`、`UTF-16BE`或`UTF-16LE`）存储。
-   `BLOB`。该值是一个数据块，完全按输入方式存储。

然后它定义了所谓的亲和性，它指定了要存储在列中的数据的首选类型。这对于保持与其他数据库源的兼容性非常重要，如果你遵循针对不同数据库类型的教程，可能会产生一些头痛。我们使用的类型`VARCHAR`不是预定义的数据类型之一，但它通过亲和性得到支持。它将被视为`TEXT`字段。

如果你是数据库新手，`SQLite`管理数据类型的方式并不重要。如果你不是数据库新手，你需要查看官方文档以了解差异并充分利用其功能。

### 关系数据库

也许你已经听说过关系数据库。到目前为止，在我们使用`SQLite`的方式中，与纯`CSV`文件相比，很难看到优势。如果你只是存储一个表，那么你可能完全可以用电子表格或`Pandas DataFrame`来完成。数据库的强度在你开始在字段之间建立关系时变得更加明显。

在我们之前讨论的示例中，你已经看到当你运行实验时，你可能希望保留参与计算的用户。用户的数量可能有限，你可能希望跟踪一些信息，例如姓名、电子邮件和电话号码。

组织所有这些信息的最佳方法是创建一个保存用户的表。每个条目将有一个主键。从 experiments 表中，你不是存储用户的名称，而是存储用户的密钥。此外，你可以指定在创建另一个实验时，与实验关联的用户已经存在。这是通过外键执行的，如下所示：

```sql
DROP TABLE IF EXISTS experiments;
DROP TABLE IF EXISTS users;
CREATE TABLE users(
    id INTEGER,
    name VARCHAR,
    email VARCHAR,
    telephone VARCHAR,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id));
CREATE TABLE experiments (id INTEGER,
    user_id INTEGER ,
    description VARCHAR ,
    performed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id)
    FOREIGN KEY (user_id) REFERENCES users(id));
```

**警告**

根据你的`SQLite`安装，你可能需要包含对外键的支持。在创建数据库时运行以下命令以确保：

```python
cur.execute("PRAGMA foreign_keys = ON;")
```

首先，你需要创建一个新用户，例如：

```sql
INSERT INTO users (name, email, telephone) values ("Aquiles", "example@example.com", "123456789");
```

然后你可以创建另一个实验：

```sql
INSERT INTO experiments (user_id, description) values (1, "My experiment description");
```

请注意，如果你尝试添加一个`user_id`不存在的实验，你会得到一个错误：

```sql
INSERT INTO experiments (user_id, description) values (2, "My experiment description");
```

当你使用 Python 运行上面的代码时，你会得到以下消息：

```
sqlite3.IntegrityError: FOREIGN KEY constraint failed
```

这正是我们所期望的。但是，请注意，如果你忘记`user_id`，即如果你没有指定一个值，它将默认为`Null`，这是有效的（一个没有用户的实验）。如果你想避免这种行为，你应该明确指定它：

```sql
CREATE TABLE experiments (id INTEGER,
    user_id INTEGER NOT NULL ,
    description VARCHAR ,
    performed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id)
    FOREIGN KEY (user_id) REFERENCES users(id));
```

现在我们已经指定`user_id`不是`NULL`。如果我们尝试运行以下代码：

```sql
INSERT INTO experiments (description) values ("My experiment description 2");
```

它将引发以下错误：

```
sqlite3.IntegrityError: NOT NULL constraint failed: experiments.user_id
```

### 将 Numpy 数组存储到数据库中

将复杂数据存储到数据库中确实不是一项微不足道的任务。数据库仅指定几种数据类型，而`numpy`数组不在其中。这意味着我们需要将数组转换为可以存储在数据库中的内容。由于`SQLite`仅显示 4 种主要数据类型，我们坚持使用其中一种。在上一篇文章中，我们讨论了很多关于序列化的内容。类似的概念可用于将数组保存在数据库中。

例如，你可以使用`Pickle`将数据转换为字节，并使用`base64`将其作为`TEXT`字段存储。你还可以将`Pickle`对象直接存储到`BLOB`字段中。你可以将数组转换为列表并用`''`分隔其值，或者使用特定的文档来分隔行和列等。但是，`SQLite`还提供了注册新数据类型的可能性。如 Stack Overflow 上的这个答案所述，我们需要创建一个适配器和一个转换器：

```python
import sqlite3
import numpy as np
import io

def adapt_array(arr):
    out = io.BytesIO()
    np.save(out, arr )
    out.seek(0)
    return sqlite3.Binary(out.read())

def convert_array(text):
    out = io.BytesIO(text)
    out.seek(0)
    return np.load(out)

sqlite3.register_adapter(np.ndarray, adapt_array)
sqlite3.register_converter("array", convert_array)
```

我们在上面代码中做的是告诉`SQLite`当声明一个类型为 array 的字段时。当我们存储字段时，它将被转换为字节，可以作为`BLOB`存储在数据库中。检索数据时，我们将读取字节并将其转换为`numpy`数组。请注意，这是可行的，因为 save 和 load 方法知道如何在保存/加载时处理字节。

请注意，不需要注册每个适配器和转换器。第一个负责将特定数据类型转换为`SQLite`兼容对象。你可能需要这样做来自动序列化你自己的类等。转换器负责转换回你的对象。你可以玩一下，看看当你不注册其中一个时会发生什么。

当你定义表时，你可以使用你最近创建的`'array'`数据类型：

```sql
DROP TABLE IF EXISTS measurements;
CREATE TABLE measurements (id INTEGER PRIMARY KEY,
    description VARCHAR ,
    arr array);
```

需要注意的是，为了使上面的代码在启动与数据库的连接时工作，你需要包含以下内容：

```python
conn = sqlite3.connect('AI_db.sqlite', detect_types=sqlite3.PARSE_DECLTYPES)
```

`PARSE_DECLTYPES`选项告诉`SQLite`使用注册的适配器和转换器。如果你没有启用该选项，它可能不会使用你注册的内容，并将默认为标准数据类型。

要存储数组，你可以执行以下操作：

```python
x = np.random.rand(10,2)
cur.execute('INSERT INTO measurements (arr) values (?)', (x,))
cur.execute('SELECT arr FROM measurements')
data = cur.fetchone()
print(data )
```

这会将你的数组转换为字节，并将其存储在数据库中。当你读回它时，它会将字节再次转换为数组。

你需要考虑的是，当你将`numpy`数组（或任何非标准对象）存储到数据库中时，你会失去数据库的自然优势，例如对元素进行操作的能力。我建议使用`SQL`可以轻松替换符合规则的每个列中的字段，例如，但你几乎不会对`numpy`数组执行此操作，至少使用`SQL`命令不会。

### 合并信息

到目前为止，我们已经了解了如何创建一些带有值的表，以及如何使用主键和外键将它们关联起来。但是，`SQL`比这更强大，特别是在恢复数据时。你可以做的一件事是将来自多个表的数据合并到一个表中。我们必须快速了解可能的情况。首先，我们将重新创建带有 experiments 和 users 的表，正如我们之前看到的那样。你可以在这里查看代码。你应该有两个用户条目和两个 experiments 条目。

你可以运行以下代码：

```python
import sqlite3
conn = sqlite3.connect('AH_db.sqlite' )
cur = conn.cursor()
sql_command = """
SELECT users.id, users.name, experiments.description
FROM experiments
INNER JOIN users ON experiments.user_id=users.id;
"""
cur.execute(sql_command)
data = cur.fetchall()
for d in data:
    print(d)
```

你将看到打印的是用户的标识、实验的标识和描述。这比实际查看用户的 id 方便得多，因为你直接查看所需的数据。此外，你可以根据两个表的属性过滤结果。想象一下你想获取由'Aquiles'执行的实验，但你不知道它的用户 id。你可以将上面的命令更改为以下内容：

```sql
SELECT users.id, users.name, experiments.description
FROM experiments
INNER JOIN users ON experiments.user_id=users.id
WHERE users.name="Aquiles";
```

你会看到只检索到与该用户相关的数据。

连接语句非常复杂且非常灵活。你可能已经注意到我们使用了`INNER JOIN`选项，但它不是主要的可能性。如果你想合并没有通过外键关联的表，例如，你可能想要合并来自多个来源的数据，这些数据属于同一天，你可以使用不同类型的连接。这个网站上的图表非常清晰，但阅读细节超出了入门教程的能力。

### 在科学项目中使用数据库的最佳方法

对于初次使用的工程师来说，使用数据库的深度并不明显，特别是如果你不熟悉 Web 开发领域。数据库的主要优势之一是你不必记住整个结构。例如，想象一下你有一个大型项目，其中包含大量实验的大量测量，涉及许多用户。显然，你无法将所有数据加载到内存变量中。

通过使用数据库，你几乎可以过滤在给定时间段内由特定用户执行的测量，或者匹配特定描述，而无需将所有内容加载到内存中。即使很简单，这个示例也已经向你展示了一个实际的使用场景，其中 DataFrames 或`numpy`数组将失败。

数据库用于一些大型科学项目，例如天文观测、模拟等。通过使用数据库，各种小组可以为用户提供过滤和连接功能，获取所需的数据而不是完整的集合。当然，对于小团体来说，这可能看起来有些过度。但是，想象一下你可以筛选多年收集的数据以找到特定的测量值。

处理大量数据时，无论是实验还是模拟，将其保存到多个文本文件中效率不高。有时你需要访问非常特定的文件子集，并且需要快速完成。在这些情况下，`HDF5`格式通过一个高度优化的库解决了这两个问题。`HDF5`在科学环境中被广泛使用，并且在 Python 中具有出色的性能，旨在与`numpy`开箱即用。

`HDF5`团队在一个简单的平台上支持任何大小的文件，每个文件都有一个内部结构，允许你搜索特定的数据集。你可以将其视为一个具有自己创新结构的单个文件，就像一组文件夹和子文件夹一样。通常，数据以二进制格式存储，并且该库最适合多种数据类型。`HDF5`格式的一个主要选项是它允许将元数据附加到结构中的每个变量，使其成为生成独立文件的理想选择。

在 Python 中，与`HDF5`结构的接口可以通过一个名为`h5py`的包完成。`h5py`包最有趣的特性之一是数据仅在需要时从文件读取。想象一下你有一个大型数组，无法放入可用的`RAM`内存中。你可能已经创建了数组，例如，在与用于分析数据的计算机不同的计算机上。`HDF5`格式允许你选择要读取的数组元素，语法类似于`numpy`。然后你可以处理存储在硬盘驱动器上的数据，而不是在`RAM`内存中，而无需对现有代码进行大量更改。

在本文中，我们将选择如何使用`h5py`从硬盘驱动器存储和检索数据。我们将研究存储数据的各种方法以及如何改进读取过程。本文中出现的所有模型也可在我们的 Github 存储库中找到。

### 安装

`HDF5`格式由 HDF Group 支持，它依赖于开源标准，这意味着你的数据将始终可用，即使该组织消失。Python 支持由`h5py`包提供，可以通过`pip`添加。请记住，你应该使用虚拟环境来运行测试：

```bash
pip install h5py
```

该路径还将安装`numpy`，如果你的环境中还没有它。

如果你正在寻找一个图形工具来检查`HDF5`文件的内容，你可以安装`HDF5 Viewer`。它是用`Java`编写的，因此几乎可以在任何 PC 上运行。

### 基本保存和读取数据

我们必须立即开始使用`HDF5`库。我们将创建一个新文件并将一个`numpy`随机数组保存到其中。

```python
import h5py
import numpy as np
arr = np.random.randn(1000)
with h5py.File('random.hdf5', 'w') as f:
    dset = f.create_dataset("default", data=arr)
```

前几行非常清楚，我们导入包`h5py`和`numpy`，并创建一个包含随机值的数组。我们以写入权限`w`打开一个名为`random.hdf5`的文件，这意味着如果已经存在一个具有相同名称的文件，它将被覆盖。如果你想保留文件但仍然可以写入它，你可以使用`a`而不是`w`打开它。我们创建一个名为`default`的数据集，并将数据设置为之前创建的随机数组。数据集是我们数据的容器，实际上是`HDF5`格式的构建块。

要读回数据，我们可以使用与读取`numpy`文件类似的方法：

```python
with h5py.File('random.hdf5', 'r') as f:
    data = f['default']
    print(min(data))
    print(max(data))
    print(data[:15])
```

我们以读取属性`r`打开文件，并通过直接寻址名为`default`的数据集来恢复数据。如果你打开一个文件并且不知道哪些数据集可用，你可以恢复它们：

```python
for key in f.keys():
    print(key)
```

当你读取所需的数据集后，你可以像使用任何`numpy`数组一样使用它。例如，你可以查看数组中的最大值和最小值，或者你可以选择其前 15 个值。然而，这些简单的示例隐藏了许多在引擎盖下发生的事情，需要讨论以了解`HDF5`的最大潜力。

在上面的示例中，你可以将数据用作数组。例如，你可以通过编写`data[2]`来处理第三个元素，或者你应该使用`data[1:3]`获取一系列值。请注意，数据不是数组而是数据集。你可以通过编写`print(type(data))`来查看它。数据集的工作方式与数组完全不同，因为它们的数据存储在硬盘驱动器上，如果我们不使用它们，它们不会加载到`RAM`内存中。例如，以下代码将不起作用：

```python
f = h5py.File('random.hdf5', 'r')
data = f['default']
f.close()
print(data[1])
```

出现的错误相当长，但最后一行非常有用：

```
ValueError: Not a dataset (not a dataset)
```

错误意味着我们试图访问一个我们不再有权访问的数据集。这确实令人困惑，但这是因为我们关闭了文件，因此我们永远无法再次访问数据中的第二个值。当我们分配`f['default']`给变量`data`时，我们实际上并没有从文件读取数据，而是生成了一个指向硬盘驱动器上数据位置的指针。但是，以下代码将起作用：

```python
f = h5py.File('random.hdf5', 'r')
data = f['default'][:]
f.close()
print(data[10])
```

如果你注意，主要区别在于我们在读取数据集后添加了`[:]`。许多优秀的指南都以这些类型的示例结束，但从未真正展示`HDF5`与`h5py`包结合使用的最大潜力。根据我们到目前为止的示例，你可能会问为什么使用`HDF5`，如果保存`numpy`文件给你类似的功能。让我们深入了解`HDF5`组的细节。

### 从 HDF5 文件中进行特定读取

到目前为止，我们已经看到当我们读取数据集时，我们实际上并没有从磁盘读取数据，而是创建了一个指向硬盘驱动器上特定位置的链接。我们可以了解如果，例如，我们显式检查数据集的前 10 个元素会发生什么：

```python
with h5py.File('random.hdf5', 'r') as f :
    data_set = f['default']
    data = data_set[:10]
    print(data[1])
    print(data_set[1])
```

我们将代码分成多行以使其更清晰，但你可以更灵活地操作。在上面的行中，我们首先读取文件，然后检查`default`数据集。我们将数据集的前 10 个元素分配给名为`data`的变量。文件关闭后（当`with`完成时），我们可以访问存储在`data`中的值，但`data_set`将引发错误。请注意，当我们显式访问数据集的前 10 个值时，我们可能正在从磁盘读取。如果你打印 data 和`data_set`的类型，你会看到它们确实不同。第一个是`numpy`数组，而第二个是`h5py DataSet`。

类似的行为在更复杂的情况下也有效。我们创建另一个文件，这次包含两个数据集，让我们根据另一个数据集的元素选择一个数据集的值。让我们首先创建另一个文件并存储数据；这一部分是最简单的：

```python
import h5py
import numpy as np
arr1 = np.random.randn(10000)
arr2 = np.random.randn(10000)
with h5py.File('complex_read.hdf5', 'w') as f:
    f.create_dataset('array_1', data=arr1)
    f.create_dataset('array_2', data=arr2)
```

我们有两个名为`array_1`和`array_2`的数据集，每个数据集都存储了一个随机的`numpy`数组。我们想要读取`array_2`中对应于`array_1`值为正的元素的值。我们可以尝试这样做：

```python
with h5py.File('complex_read.hdf5', 'r') as f:
    d1 = f['array_1']
    d2 = f['array_2']
    data = d2[d1>0]
```

但它不会起作用。`d1`是一个数据集，不能与整数进行比较。基本方法是实际从磁盘读取数据，然后进行考虑。因此，我们将得到这样的结果：

```python
with h5py.File('complex_read.hdf5', 'r') as f:
    d1 = f['array_1']
    d2 = f['array_2']
    data = d2[d1[:]>0]
```

第一个数据集`d1`在我们执行`d1[:]`时确实加载到内存中，但我们只从第二个数据集`d2`获取一些元素。如果`d1`数据集太大而无法同时加载到内存中，我们必须在循环内工作。

```python
with h5py.File('complex_read.hdf5', 'r') as f:
    d1 = f['array_1']
    d2 = f['array_2']
    data = []
    for i in range(len(d1)):
        if d1[i] > 0:
            data.append(d2[i])
    print('The size of data with a for loop: {}'.format(len(data)))
```

当然，逐个读取数组元素并将其附加到列表中存在效率问题，但这是使用`HDF5`而不是文本或`numpy`文件的最大优势之一的一个很好的例子。在循环内，我们只将一个元素加载到内存中。在我们的示例中，每个元素只是一个数字，但它可能是任何东西，从文本到照片或视频。

一如既往，根据你的应用程序，你必须选择是否将整个数组读入内存。有时你在具有大量内存的不同计算机上运行模拟，但你的计算机没有类似的规格，你被迫读取数据块。请记住，从硬盘驱动器读取相对较慢，特别是如果你使用`HDD`而不是`SDD`磁盘，或者如果你从设备驱动器读取，则更慢。

### 向 HDF5 文件进行特定写入

在上面的示例中，我们在创建数据集时附加了数据。然而，对于某些应用程序，你需要在生成数据时保存数据。`HDF5`允许你以与读回数据类似的方式保存数据。我们应该了解如何创建一个空数据集并向其中添加一些数据。

```python
arr = np.random.randn(100)
with h5py.File('random.hdf5', 'w') as f:
    dset = f.create_dataset("default", (1000,))
    dset[10:20] = arr[50:60 ]
```

前几行与之前相同，除了`create_dataset`。我们在创建时不附加数据，我们只创建一个空数据集，准备容纳多达一千个元素。与之前类似，当我们从数据集读取特定元素时，我们只在将值分配给`dset`变量的特定元素时写入磁盘。在上面的示例中，我们只将值分配给数组的子集，即第 10 到 19 个元素。

如果你读回文件并打印数据集的前 20 个值，你会看到除了第 10 到 19 个索引外，它们都是零。有一个常见的错误可能会给你带来很多麻烦。以下代码可能不会将任何内容保存到磁盘：

```python
arr = np.random.randn(1000)
with h5py.File('random.hdf5', 'w') as f:
    dset = f.create_dataset("default", (1000,))
    dset = arr
```

这个错误经常带来很多问题，因为你可能不知道你没有保存任何内容，直到你尝试读回它。这里的问题是你没有指定要保存数据的位置，你只是用`numpy`数组覆盖了`dset`变量。由于数据集和数组具有相同的长度，你应该使用`dset[:] = arr`。这个错误比你想象的更频繁地发生，而且因为它实际上不是错误，你不会看到任何打印到终端的错误，但你的数据将全是零。

到目前为止，我们一直在处理一维数组，但我们并不局限于它们。例如，我们需要预期我们需要使用 2D 数组，我们可以简单地这样做：

```python
dset = f.create_dataset('default', (500, 1024))
```

这将允许我们在 500x1024 数组中保存数据。要使用数据集，我们可以使用与之前相同的语法，但考虑第二个维度：

```python
dset[1,2] = 1
dset[200:500, 500:1024] = 123
```

### 指定数据类型以优化空间

到目前为止，我们已经介绍了`HDF5`提供的一小部分内容。除了你要存储的数据量之外，你可能需要指定数据的种类以优化空间。`h5py`文档提供了所有支持类型的列表，这里我们将只指出其中的几个。我们同时处理同一文件中的多个数据集。

```python
with h5py.File('several_datasets.hdf5', 'w') as f:
    dset_int_1 = f.create_dataset('integers', (10, ), dtype='i1')
    dset_int_8 = f.create_dataset('integers8', (10, ), dtype='i8' )
    dset_complex = f.create_dataset('complex', (10, ), dtype='c16')
    dset_int_1[0] = 1200
    dset_int_8[0] = 1200.1
    dset_complex[0] = 3 + 4j
```

在上面的示例中，我们创建了三个不同的数据集，每个数据集具有不同的类型。1 字节的整数、8 字节的数字和 16 字节的复数。我们只存储一个数字，即使我们的数据集可以容纳多达 10 个元素。你可以读回值并查看实际存储的内容。这里需要注意的两件事是 1 字节的整数应该四舍五入为 127（而不是 1200），8 字节的整数应该四舍五入为 1200（而不是 1200.1）。

如果你曾经在`C`或`Fortran`等语言中编程，你可能知道一系列数据类型的含义。但是，如果你一直使用 Python，可能你没有遇到任何问题，因为没有明确指定你正在处理的数据类型。要记住的通用事项是字节数告诉你你可以存储多少个数字。如果你使用 1 个字节，你有 8 位，因此你可以存储 2⁸ 个不同的数字。在上面的示例中，数字都是正数、负数和 0。当你使用 1 字节的整数时，你可以存储-128 到 127 的值，总共 2⁸ 个有效数字。当你使用 8 个字节时也是类似的，但数字范围更大。

你选择的数据类型将影响其大小。首先，我们需要通过一个简单的示例了解这是如何工作的。我们需要创建三个文件，每个文件包含一个数据集，用于 100000 个元素，但具有不同的数据类型。我们将向它们保存相同的数据，然后我们可以分析它们的大小。我们创建一个随机数组分配给每个数据集以填充内存。请记住，数据将转换为数据集中指定的格式。

```python
arr = np.random.randn(100000)
f = h5py.File('integer_1.hdf5', 'w')
d = f.create_dataset('dataset', (100000,), dtype='i1')
d[:] = arr
f.close()
f = h5py.File('integer_8.hdf5', 'w')
d = f.create_dataset('dataset', (100000,), dtype='i8')
d[:] = arr
f.close()
f = h5py.File('float.hdf5', 'w')
d = f.create_dataset('dataset', (100000,), dtype='f16' )
d[:] = arr
f.close()
```

如果你查看每个文件的大小，你会得到类似这样的结果：

| 文件 | 大小 (b) |
| --- | --- |
| integer_1 | 102144 |
| integer_8 | 802144 |
| float | 1602144 |

大小和数据类型之间的关系非常明显。当你从 1 字节的整数转到 8 字节的整数时，文件大小增加 8 倍，类似地，当你转到 16 字节时，它占用大约两倍的空间。但是，空间不是主要需要考虑的问题，你还应该考虑将数据写入磁盘所需的时间。你需要写入的内容越多，所需的时间就越长。根据你的应用程序，优化数据的读写可能至关重要。

请注意，如果你使用错误的数据类型，你可能还会丢失数据。例如，如果你有 8 字节的整数并将它们存储为 1 字节的数字，它们的值将被截断。在实验室工作时，拥有生成各种类型数据的设备是非常常见的。一些`DAQ`卡有 16 位，一些相机使用 8 位，而另一些可以使用 24 位。关注数据类型很重要，但另一方面，Python 工程师可能不会考虑这一点，因为你不需要明确声明类型。

同样有趣的是，当你用`numpy`初始化一个数组时，它将默认为每个元素 8 字节（64 位）的浮点数。如果，例如，你用零初始化一个数组来存储将只有 2 字节的数据，这可能是一个问题。数组本身的类型可能不会改变，如果你在创建数据集时保存数据（包括`data=my_array`），它将默认为格式`'f8'`，这是数组具有的格式，而不是你的实际数据。

如果你在简单应用程序上使用 Python，考虑数据类型并不是经常发生的事情。但是，你需要了解数据类型的存在以及它们可能对你的结果产生的影响。也许你有巨大的硬盘驱动器，你不在乎存储相对较大的文件，但当你关心保存速度时，没有其他解决方法，只能优化代码的每个部分，包括数据类型。

### 压缩数据

保存数据时，你可以选择使用各种算法对其进行压缩。`h5py`包支持几个压缩过滤器，例如`GZIP`、`LZF`和`SZIP`。使用其中一个压缩过滤器时，数据在传输到磁盘时将被处理，并在读取时解压缩。因此，下游代码的工作方式没有变化。我们可以重复类似的测试，存储各种数据类型，但使用压缩过滤器。我们的代码如下：

```python
import h5py
import numpy as np
arr = np.random.randn(100000)
with h5py.File('integer_1_compr.hdf5', 'w') as f:
    d = f.create_dataset('dataset', (100000,), dtype='i1', compression="gzip", compression_opts=9)
    d[:] = arr
with h5py.File('integer_8_compr.hdf5', 'w') as f:
    d = f.create_dataset('dataset', (100000,), dtype='i8', compression="gzip", compression_opts=9)
    d[:] = arr
with h5py.File('float_compr.hdf5', 'w') as f:
    d = f.create_dataset('dataset', (100000,), dtype='f16', compression="gzip", compression_opts=9)
    d[:] = arr
```

我们选择`gzip`是因为它在所有平台上都受支持。参数`compression_opts`设置压缩级别。级别越高，数据占用的空间越少，但处理器需要工作的时间越长。默认级别是 4。我们可以根据压缩级别查看文件的差异：

| 类型 | 无压缩 | 压缩 9 | 压缩 4 |
| --- | --- | --- | --- |
| integer_1 | 102144 | 28016 | 30463 |
| integer_8 | 802144 | 43329 | 57971 |
| float | 1602144 | 1469580 | 1469868 |

压缩对整数数据集的影响比浮点数据集更明显。我把它交给你来理解为什么压缩在前两个示例中效果很好，而在另一个示例中效果不佳。作为提示，你应该查看你实际保存的数据类型。

读取压缩数据不会改变上面讨论的任何代码。基本的`HDF5`库将处理使用适当的算法从压缩数据集中提取数据。因此，如果你为保存实现压缩，你不需要更改用于读取的代码。

压缩数据是你需要考虑的另一个工具，与数据处理的多个因素一起。你应该考虑额外的处理器时间和有价值的压缩率，以测试两者之间的权衡是否在你的个人应用程序中值得。它对下游代码的简单性使得测试和找到最佳方案变得非常容易。

### 调整数据集大小

当你正在进行分析时，可能很难知道你的数据会有多大。想象一下你正在录制一部电影，也许你在一秒钟后停止它，也许在一小时后停止。幸运的是，`HDF5`允许动态调整数据集大小，并且计算成本最小。数据集在创建后可以调整大小，直到达到最大大小。你在创建数据集时通过关键字`maxshape`指定此最大维度：

```python
import h5py
import numpy as np
with h5py.File('resize_dataset.hdf5', 'w') as f:
    d = f.create_dataset('dataset', (100, ), maxshape=(500, ))
    d[:100] = np.random.randn(100)
    d.resize((200,))
    d[100:200] = np.random.randn(100)
with h5py.File('resize_dataset.hdf5', 'r') as f:
    dset = f['dataset' ]
    print(dset[99])
    print(dset[199])
```

首先，你创建一个数据集来存储一百个值，并设置最大维度为多达 500 个值。存储第一批值后，你可以扩展数据集以存储接下来的一百个值。你可以重复此过程，直到数据集具有 500 个值。对于具有不同形状的数组也是如此，N 维矩阵的任何问题都可以调整大小。你可以通过读回文件并打印两个值到命令行来验证数据是否已正确存储。

你也可以在以后调整数据集大小，不必在创建文件的同一会话中执行。例如，你可以这样做（注意我们以属性`a`打开文件，而不是销毁以前的文件）：

```python
with h5py.File('resize_dataset.hdf5', 'a') as f:
    dset = f['dataset']
    dset.resize((300,))
    dset[:200] = 0
    dset[200:300] = np.random.randn(100)
with h5py.File('resize_dataset.hdf5', 'r') as f :
    dset = f['dataset']
    print(dset[99])
    print(dset[199])
    print(dset[299])
```

在上面的示例中，你可以看到我们正在打开数据集，修改其前 200 个值，并将新值附加到索引 200 到 299 的元素。读回文件并打印一些值表明它按预期工作。

想象一下你正在购买一部电影，但你不知道它会有多长。一张图片是一个 2D 数组，每个元素都是一个像素，而一部电影实际上是堆叠多个 2D 数组。为了存储视频，我们需要在`HDF`文件中表示一个三维数组，但我们可能不想为长度设置限制。为了能够扩展数据集的第三轴而没有固定的最大值，我们可以这样做：

```python
with h5py.File('movie_dataset.hdf5', 'w') as f:
    d = f.create_dataset('dataset', (1024, 1024, 1), maxshape=(1024, 1024, None ))
    d[:,:,0] = first_frame
    d.resize((1024,1024,2) )
    d[:,:,1] = second_frame
```

数据集保存 1024x1024 像素的矩形图像，而第三维为我们提供了时间上的堆叠。我们假设图像的形状不会改变，但我们可能希望在不构建限制的情况下堆叠恒定的运动。这就是为什么我们将第三维的`maxshape`设置为`None`。

### 以块形式保存数据

为了优化数据的存储，你可以选择以块的形式进行。每个块在硬盘驱动器上是连续的，并作为一个块存储，即整个块将被写入两次。读取块时，将发生相同的情况，整个块将被加载。要创建分块数据集，命令是：

```python
dset = f.create_dataset("chunked", (1000, 1000), chunks=(100, 100))
```

该命令意味着`dset[0:100,0:100]`中的所有数据将一起存储。对于`dset[200:300, 200:300]`、`dset[100:200, 400:500]`等也是如此。根据`h5py`，使用块时有一些性能影响：

-   分块具有性能影响。建议将块的总大小保持在 10 KiB 到 1 MiB 之间，对于较大的数据集则更大。还要注意，当访问块中的任何元素时，整个块将从磁盘读取。
-   还可以选择启用自动分块，它将自动处理选择合适的大小。如果你使用压缩或`maxshape`，则默认启用自动分块。你可以通过执行以下操作显式启用它：

```python
dset = f.create_dataset("autochunk", (1000, 1000), chunks=True)
```

### 使用组组织数据

我们已经了解了存储和读取数据的各种方法。现在我们需要介绍`HDF5`的另一个重要主题，即在文件中组织数据的能力。数据集可以放在组中，其行为类似于目录。我们可以先创建一个组，然后向其中添加一个数据集：

```python
import numpy as np
import h5py
arr = np.random.randn(1000)
with h5py.File('groups.hdf5', 'w') as f:
    g = f.create_group('Base_Group')
    gg = g.create_group('Sub_Group')
    d = g.create_dataset('default', data=arr)
    dd = gg.create_dataset('default', data=arr )
```

我们创建一个名为`Base_Group`的组，在其中，我们创建另一个名为`Sub_Group`的组。在每个组中，我们创建一个名为`default`的数据集，并将随机数组保存到其中。当你读回文件时，你会看到数据是如何组织的：

```python
with h5py.File('groups.hdf5', 'r') as f:
    d = f['Base_Group/default']
    dd = f['Base_Group/Sub_Group/default']
    print(d[1])
    print(dd[1])
```

如你所见，要访问数据集，我们将其作为文件中的文件夹进行寻址：`Base_Group/default`或`Base_Group/Sub_Group/default`。当你读取文件时，也许你不知道组是如何命名的，你需要展示它们。最简单的方法是使用`keys()`：

```python
with h5py.File('groups.hdf5', 'r') as f:
    for k in f.keys():
        print(k)
```

但是，当你有嵌套组时，你还需要开始嵌套 for 循环。有一种最好的方法来遍历树，但它更复杂。我们需要使用`visit()`方法，如下所示：

```python
def get_all(name):
    print(name)
with h5py.File('groups.hdf5', 'r') as f:
    f.visit(get_all)
```

请注意，我们定义了一个函数`get_all`，它接受一个参数`name`。当我们使用`visit`方法时，它接受一个像`get_all`这样的函数作为参数。访问将遍历每个元素，并记住该函数不会返回除`None`以外的值，它将继续迭代。例如，想象一下我们正在寻找一个名为`Sub_Group`的元素，我们需要更改`get_all`：

```python
def get_all(name):
    if 'Sub_Group' in name:
        return name
with h5py.File('groups.hdf5', 'r') as f:
    g = f.visit(get_all)
    print(g)
```

当`visit`方法遍历每个元素时，当函数返回非`None`的值时，它将停止并修复`get_all`生成的值。由于我们正在寻找`Sub_Group`，我们让`get_all`在发现`Sub_Group`作为正在分析的名称的元素时返回组的名称。请记住`g`是一个字符串，如果你想实际获取组，你应该这样做：

```python
with h5py.File('groups.hdf5', 'r') as f:
    g_name = f.visit(get_all)
    group = f[g_name]
```

此外，你可以像之前解释的那样处理组。第二种方法是使用名为`visititems`的方法，该方法接受一个具有两个参数的函数：`name`和 object。我们可以这样做：

```python
def get_objects(name, obj):
    if 'Sub_Group' in name:
        return obj
with h5py.File('groups.hdf5', 'r') as f:
    group = f.visititems(get_objects)
    data = group['default']
    print('First data element: {}'.format(data[0]))
```

使用`visititems`的主要区别在于，我们不仅可以访问正在分析的对象的名称，还可以访问对象本身。你可以看到函数返回的是对象而不是名称。这个示例允许你执行更复杂的过滤。例如，你可能对空组或包含特定类型数据集的组感兴趣。

### 在 HDF5 中存储元数据

`HDF5`中经常被忽略的一个方面是将元数据附加到任何组或数据集的可能性。元数据对于理解数据来源、用于测量或模拟的参数等至关重要。元数据是使文件自我描述的要素。想象一下你打开更多专业数据并发现一个 200x300x250 矩阵。也许你知道它是一部电影，但你不知道哪个维度是时间，也不知道帧之间的时间步长。

将元数据存储到`HDF5`文件中可以通过多种方式完成。最好的方法是通过向组和数据集添加属性。

```python
import time
import numpy as np
import h5py
import os
arr = np.random.randn(1000)
with h5py.File('groups.hdf5', 'w') as f:
    g = f.create_group('Base_Group' )
    d = g.create_dataset('default', data=arr)
    g.attrs['Date'] = time.time()
    g.attrs['User'] = 'Me'
    d.attrs['OS'] = os.name
    for k in g.attrs.keys():
        print('{} => {}'.format(k, g.attrs[k]))
    for j in d.attrs.keys():
        print('{} => {}'.format(j, d.attrs[j]))
    for j in d.attrs.keys():
        print('{} => {}'.format(j, d.attrs[j]))
```

在上面的代码中，你可以看到`attrs`类似于一个字典。在基本层面上，你不应该使用属性来存储数据，将它们保持尽可能小。但是，你不仅限于单个值，你还可以存储数组。如果你碰巧将元数据存储在字典中，并且想要自动将其添加到属性中，你可以使用`update`：

```python
with h5py.File('groups.hdf5', 'w') as f:
    g = f.create_group('Base_Group')
    d = g.create_dataset('default', data=arr )
    metadata = {'Date': time.time(),
                'User': 'Me',
                'Operating system': os.name,}
    f.attrs.update(metadata)
    for m in f.attrs.keys():
        print('{} => {}'.format(m, f.attrs[m]))
```

请记住，`hdf5`支持的数据类型是有限的。例如，不支持字典。如果你想将字典添加到`hdf5`文件中，你应该对其进行序列化。在 Python 中，你可以通过多种方式序列化字典。在下面的示例中，我们将使用`JSON`，因为它在许多领域非常受欢迎，但你可以使用任何你喜欢的东西，包括`pickle`。

```python
import json
with h5py.File('groups_dict.hdf5', 'w') as f:
    g = f.create_group('Base_Group')
    d = g.create_dataset('default', data=arr)
    metadata = {'Date': time.time(),
                'User': 'Me',
                'Operating system': os.name, }
    m = g.create_dataset('metadata', data=json.dumps(metadata))
```

开始是相同的，我们创建一个组和一个数据集。为了保存元数据，我们定义另一个数据集，恰当地称为`metadata`。当我们表示数据时，我们使用`json.dumps`，它会将字典转换为长字符串。我们实际上是在`HDF5`中存储一个字符串而不是字典。要加载它，我们需要读取数据集并使用`json.loads`将其转换回字典：

```python
with h5py.File('groups_dict.hdf5', 'r') as f:
    metadata = json.loads(f['Base_Group/metadata'][()])
    for k in metadata:
        print('{} => {}'.format(k, metadata[k]))
```

当你使用`json`编码数据时，你正在定义一个特定的格式。你可能使用了`YAML`、`XML`等。因为可能不清楚如何加载以这种方式存储的元数据，你可以向数据集的属性添加一个属性，指示你使用了哪种序列化方法。

### 关于 HDF5 的最后考虑

在许多应用程序中，文本文件可能是唯一需要的东西，并提供了一种简单的方法来保存记录并与其他研究人员共享。但是，当数据量增加时，你需要寻找比文本文件更合适的工具。`HDF`格式的主要优势之一是它是独立的，这意味着文件本身包含读取它所需的所有信息，包括元数据信息以帮助你重新创建结果。此外，`HDF`格式在多种操作系统和编程语言中得到支持。

`HDF5`文件很复杂，允许你在其中存储大量数据。与数据库相比，主要优势在于它们仍然是可以轻松共享的单个文件。数据库需要一个完整的系统来管理它们，它们不能有效地共享等。如果你习惯于使用`SQL`，你应该查看`HDFql`项目，它允许你使用`SQL`从`HDF5`文件中解析数据。

将大量数据存储到同一个文件中容易损坏。如果你的文件失去完整性，例如，由于硬盘驱动器损坏，很难估计会丢失多少数据。如果你将多年的测量存储到一个文件中，你将使自己面临不必要的风险。此外，备份将变得笨重，因为你可能无法对单个二进制文件进行定期备份。

`HDF5`是一种具有悠久历史并且许多专家使用的格式。它需要一些时间来适应，你需要学习一段时间，直到你找到一种方法，它可以让你存储你的数据。

`HDF5`是一个很好的草图，如果你需要在你的实验室中建立关于如何存储数据和元数据的横向建议。

## 第四章：数据可视化

浏览 Python Package Index，你会发现几乎满足所有数据可视化需求的库——从用于眼动研究的`GazeParser`到用于神经网络训练实时可视化的`pastalog`。尽管其中许多库高度专注于完成特定任务，但有些库无论你的领域如何都可以使用。

今天，我们将评估 10 个跨学科的 Python 数据可视化库，从最好的到最不为人知的。

### matplotlib

`matplotlib`是 Python 数据可视化库的鼻祖。尽管已有 10 多年的历史，它仍然是 Python 社区中使用最广泛的绘图库。它被设计为紧密模仿`MATLAB`，这是一种在 1980 年代开发的专有编程语言。

由于`matplotlib`是第一个 Python 数据可视化库，许多其他库都基于它构建或旨在与之配合使用。一些库如`pandas`和`Seaborn`是`matplotlib`的“包装器”。它们允许你使用更少的代码访问`matplotlib`的一些方法。

虽然`matplotlib`对于获取数据的感觉很有用，但它对于快速有效地创建出版级图表并不特别有用。正如 Chris Moffitt 在他的 Python 可视化工具评估中指出的那样，`matplotlib`“非常强大，但随之而来的是复杂性。”

`matplotlib`长期以来因其默认样式而受到批评，这些样式具有特定的 90 年代风格。即将发布的`matplotlib`2.0 版本承诺进行许多新的样式更改以解决此问题。

### Seaborn

`Seaborn`利用`matplotlib`的力量，只需几行代码即可创建精美的图表。关键区别在于`Seaborn`的默认样式和调色板，旨在更具美感和现代感。由于`Seaborn`基于`matplotlib`，你需要了解`matplotlib`才能更改`Seaborn`的默认值。

### ggplot

`ggplot`基于`ggplot2`，一个 R 绘图系统，以及图形语法的概念。`ggplot`的工作方式与`matplotlib`不同：它允许你分层元素以创建完整的绘图。例如，你可以从轴开始，然后添加点，然后是线、趋势线等。尽管图形语法被誉为一种“直观”的绘图方法，但经验丰富的`matplotlib`用户可能需要时间来适应这种新思维。

根据创建者的说法，`ggplot`不是为创建高度自定义的图形而设计的。它牺牲了复杂性，以换取更简单的绘图方法。

`ggplot`与`pandas`紧密集成，因此在使用`ggplot`时，最好将数据存储在`DataFrame`中。

### Bokeh

与`ggplot`类似，`Bokeh`基于图形语法，但与`ggplot`不同，它是 Python 原生的，而不是从 R 移植过来的。它的优势在于能够创建交互式、Web 就绪的图表，这些图表可以轻松输出为`JSON`对象、`HTML`文件或智能 Web 应用程序。`Bokeh`还支持流式和实时数据。

`Bokeh`提供三个具有不同控制级别的界面，以适应特定的用户类型。最高级别用于快速创建图表。它包括创建常见图表的方法，例如条形图、散点图和直方图。中间级别具有与`matplotlib`相同的特性，允许你控制每个图表的基本构建块（例如散点图中的点）。最低级别是为开发人员和软件工程师设计的。它没有预设默认值，需要你定义图表的每个元素。

### pygal

与`Bokeh`和`Plotly`类似，`pygal`提供可以嵌入 Web 浏览器的交互式图表。它的主要区别在于能够将图表输出为`SVG`。对于较小的数据集，`SVG`将为你提供最佳效果。但是，如果你创建包含大量数据点的图表，它们将出现渲染问题并变得缓慢。

由于每种图表类型都打包到一个方法中，并且内置样式很漂亮，因此只需几行代码就可以创建一个漂亮的图表。

### Plotly

你可能知道`Plotly`是一个在线数据可视化平台，但你是否知道你可以从 Python 笔记本中访问其功能？与`Bokeh`类似，`Plotly`的优势在于创建智能图表，但它提供了一些你在许多库中找不到的图表，例如形状图、树状图和 3D 图表。

### geoplotlib

`geoplotlib`是一个用于创建地图和绘制地理数据的工具包。你可以使用它来创建各种数据类型，例如等值线图、热图和点密度图。你需要安装`Pyglet`（一个面向对象的编程接口）才能使用`geoplotlib`。但是，由于大多数 Python 数据可视化库不提供地图，因此拥有一个专门用于地图的库是非常好的。

### Glimmer

`Glimmer`受 R 的`Shiny`包启发。它允许你仅使用 Python 脚本将分析转换为交互式 Web 应用程序，因此你不需要了解其他语言，如`HTML`、`CSS`或`JavaScript`。`Glimmer`适用于任何 Python 数据可视化库。创建图表后，你可以在其上构建字段，以便用户可以过滤和排序数据。

### missingno

处理缺失数据是一件痛苦的事情。`missingno`允许你通过可视化图表快速评估数据集的完整性，而不是遍历表格。你可以根据成功或位置关系过滤和排序数据，使用热图或树状图。

### Calfskin

`Calfskin`的创建者 Christopher Groskopf 说得好：“Calfskin 是那些需要图表并且不在乎它们是否完美的 Python 绘图库。”它旨在与所有数据类型一起工作，并将图表生成为`SVG`，因此你可以缩放它们而不会丢失图像质量。由于这个库相对较新，部分文档仍在开发中。你可以创建的图表显然是基本的——但这就是目标。

### 可视化工具之间的区分因素

上面按数据和技术进行的分解揭示了我们如何达到现在 Python 可视化包的丰富程度，但它也解释了为什么不同包之间的用户平台功能存在如此大的差异。具体来说，在支持的图表类型、数据大小、UI 和`API`类型方面存在真正的差异，这使得库的选择不仅仅是个人偏好或便利的问题，因此它们至关重要：

#### 图表类型

最基本的图表类型在许多库之间共享，但其他类型仅在特定库中可用。考虑到库的数量、图表类型及其随时间的发展，很难准确描述每个库中支持的内容，但如果你查看每个库的示例展示，通常可以清楚地了解核心内容。作为粗略指南：

-   统计图表（散点图、线图、区域图、条形图、直方图）：几乎所有 InfoVis 库都很好地覆盖了这些图表，但它们是`Seaborn`、`bqplot`、`Altair`、`ggplot2`、`plotnine`的主要重点。
-   图像、规则网格、矩形网格：`Bokeh`、`Datashader`、`HoloViews`、`Matplotlib`、`Plotly`以及大多数 SciVis 库都很好地支持。
-   不规则 2D 网格（三角网格）：SciVis 库以及`Matplotlib`、`Bokeh`、`Datashader`、`HoloViews`都很好地支持。
-   地理数据：`Matplotlib`（带`Cartopy`）、`GeoViews`、`ipyleaflet`、`Plotly`。
-   网络/图：`NetworkX`、`Plotly`、`Bokeh`、`HoloViews`、`Datashader`。
-   3D（网格、散点等）：SciVis 库完全支持，`Plotly`、`Matplotlib`、`HoloViews`和`ipyvolume`也提供了一些支持。

#### 数据大小

每个库的草图和主要技术决定了支持的数据大小，因此该库是否适用于大型图像、电影、多维数组、长时间序列、网络或其他大型数据集：

-   **SciVis**：可以处理大型网格数据集，千兆字节或更大，使用聚合数据库和本机 GUI 应用程序。
-   **基于 Matplotlib**：通常可以处理大量点并具有良好的性能，或者在某些特殊情况下更大（例如取决于后端）。
-   **JSON**：没有特殊处理，`JSON`的基于文本的数据编码将基于`JSON`的规范限制在几千到几十万个，因为文件大小和文本处理所需。
-   **JavaScript**：`ipywidgets`、`Bokeh`和`Plotly`都使用`JSON`，但通过额外的二进制数据传输结构扩展了它们，因此它们可以处理数万到数百万个数据点。
-   **WebGL**：使用`HTML Canvas`的 JavaScript 库在高性能下限制在几千个点，但`WebGL`（通过`ipyvolume`、`Plotly`，有时`Bokeh`）允许多达数百万个。
-   **服务器端渲染**：来自`Datashader`或`Vaex`的外部 InfoVis 服务器端渲染允许数十亿、数万亿或更多数据点在 Web 浏览器中，通过将任意大的分布式或内存不足的数据集转换为固定大小的图像以部署在客户端程序中。

考虑到这些库支持的数据大小（以及因此的数据类型）的广泛扩展，希望处理大尺寸的用户必须首先选择合适的库。

#### UI 和发布

特定库在图表的使用方式上差异很大。

-   **静态图像**：大多数库现在可以无头工作以创建静态图像，通常是`PNG`，通常是干净的矢量格式，如`SVG`或`PDF`。
-   **本机 GUI 应用程序**：SciVis 库以及`Matplotlib`和`Vaex`可以创建特定于操作系统的 GUI 窗口，这些窗口提供更好的性能、对大型数据集的支持以及与其他工作区应用程序的集成，但它们与特定操作系统相关联，并且通常需要在本地运行而不是通过 Web。有时，基于 JavaScript 的包也可以通过嵌入 Web 浏览器嵌入到本地应用程序中。
-   **导出到 HTML**：大多数 JavaScript 和`JSON`库可以在无服务器模式下工作，生成智能图表（缩放、平移等），可以在没有 Python 的情况下通过电子邮件发送或发布在 Web 服务器上。
-   **Jupyter 笔记本**：大多数 InfoVis 库现在支持在`Jupyter`笔记本中合理使用，基于 JavaScript 的图表由 Python 支持。基于`ipywidgets`的项目提供与`Jupyter`更紧密的集成，而其他一些方法在`Jupyter`中仅提供有限的交互性（例如`HoloViews`与`Matplotlib`一起使用而不是`Bokeh`）。
-   **独立的电子仪表板和应用程序**：`Plotly`图表可以与`Dash`一起用于独立的可部署应用程序，`Bokeh`、`HoloViews`和`GeoViews`可以使用`Bokeh Server`部署。大多数其他 InfoVis 库可以使用新的`Panel`库作为仪表板部署，包括至少`Matplotlib`、`Altair`、`Plotly`、`Datashader`、`hvPlot`、`Seaborn`、`plotnine`和`yt`。然而，尽管它们具有在线交互性，但基于`ipywidgets`的库（`ipyleaflet`、`pythreejs`、`ipyvolume`、`bqplot`）很难作为面向公众的功能部署，因为`Jupyter`会话允许任意代码执行（但请参阅旧的`Jupyter`仪表板挑战和容器`ipywidgets`以获取可行的解决方案）。

因此，用户需要考虑给定的库是否涵盖他们为其可视化假设的用途范围。

#### 编程接口类型

不同的信息可视化库提供了广泛的编程接口，非常适合完全不同类型的用户和多种创建可视化的方法。这些 API 在完成基本任务所需的代码量以及它们为用户提供处理不同任务和创建新类型图表的控件方面存在数量级的差异：

-   **基于对象的 Matplotlib API**：`Matplotlib`的主要 API，允许完全控制和组合性，但对于某些基本任务（如创建子图）来说复杂且明显冗长。
-   **基本 Pyplot API**：`Matplotlib`的基本接口允许 Matlab 风格的基本命令，这些命令对于简单示例来说很短，但不具有组合性，因此通常仅限于一组支持的选项。
-   **基本 Pandas `.plot()` API**：以数据框为中心，用户只需在`Pandas`中设置数据，然后选择子集进行绘图。正如本系列的下一篇文章将讨论的那样，现在支持广泛的绘图库以及其他数据结构，使其成为一组非常支持的基本绘图命令。不是直接可组合的，但可以从底层绘图库返回可组合对象（关于`hvPlot`）。
-   **声明式图形 API**：受图形语法启发的库，如`ggplot`、`plotnine`、`Altair`和（部分）`Bokeh`提供了一种属性方法来形成图形原语，如轴和字形，以创建完整的绘图。
-   **声明式数据 API**：基于特定库的本地 API，`HoloViews`和`GeoViews`提供了一个更高级别的声明式和组合式 API，专注于解释、描述和处理可可视化数据，而不是绘图元素。

所有这些 API 都适合具有不同背景和目标的用户，使某些任务变得简单而紧凑，而其他任务则变得更加困难。除了`Matplotlib`，大多数库支持一个或最多两个可选 API，因此选择一个其方法与每个用户的技术背景和首选工作流程相匹配的库至关重要。

## 第五章：数据库操作

[内容继续...]



### 数据库

从改进协会到库存贸易，每个协会都依赖于大型数据库。这些本质上是表的集合，并通过部分相互关联。这些数据库框架支持 SQL，即结构化查询语言，用于创建、访问和操作数据。SQL 用于访问数据，以及创建和重建存储数据之间的关系。此外，这些数据库支持数据库规范化规则，以避免数据冗余。

Python 编程语言具有强大的数据库编程功能。Python 支持 MySQL、Oracle、Sybase、PostgreSQL 等优秀数据库。Python 还支持数据定义语言（DDL）、数据操作语言（DML）和数据查询语句。对于数据库编程，Python DB API 是一个广泛使用的模块，它提供了数据库软件编程接口。

### Python 用于数据库编程的优势

使用 Python 进行数据库应用程序编程有许多充分的理由：

- 与其他语言相比，Python 编程似乎更加专业和快速。
- Python 以其简洁性而备受推崇。
- 它是平台独立的。
- Python 支持 SQL 游标。
- 在许多编程语言中，程序员需要处理数据库的打开和关闭连接，以避免进一步的特定实例和错误。在 Python 中，这些连接由系统处理。
- Python 支持关系数据库框架。
- Python 数据库 API 与专有数据库兼容，因此迁移和移植数据库应用程序接口非常容易。

### Python 的 DB-API（SQL-API）

Python DB-API 独立于任何数据库引擎，这使您能够编写 Python 脚本来访问任何数据库引擎。MySQL 的 Python DB API 实现是`MySQLdb`。对于 PostgreSQL，它支持`psycopg`、`PyGresQL`和`pyPgSQL`模块。Oracle 的 DB-API 实现是`dc_oracle2`和`cx_oracle`。`Pydb2`是 DB2 的 DB-API 实现。Python 的 DB-API 包括连接对象、游标对象、异常和其他模块内容，所有这些我们都将讨论。

#### 连接对象

连接对象与数据库建立关联，并且也用于许多事务。这些连接对象还用作数据库会话的提供者。

连接创建如下：

```python
>>>conn = MySQLdb.connect('library', user='suhas', password='python')
```

您可以使用连接对象调用`submit()`、`rollback()`和`close()`等方法，如下所示：

```python
>>>cur = conn.cursor() #创建新的游标对象以执行 SQL 语句
>>>conn.commit() #提交事务
>>>conn.rollback() #回滚事务
>>>conn.close() #关闭连接
>>>conn.callproc(proc,param) #调用存储过程进行执行
>>>conn.getsource(proc) #获取存储过程代码
```

#### 游标对象

游标是 SQL 的最佳特性之一。这些对象负责向数据库服务器提交各种 SQL 语句。`MySQLdb.cursors`中有几个游标类：

1. `BaseCursor`是游标对象的基类。
2. `Cursor`是默认的游标类。`CursorWarningMixIn`、`CursorStoreResultMixIn`、`CursorTupleRowsMixIn`和`BaseCursor`是游标类的一些组成部分。
3. `CursorStoreResultMixIn`使用`mysql_store_result()`函数从已完成的查询中检索结果集。这些结果集存储在客户端。
4. `CursorUseResultMixIn`使用`mysql_use_result()`函数从执行的查询中检索结果集。这些结果集存储在服务器端。

以下示例演示了使用游标对象执行 SQL 命令。您可以使用`execute`来执行`SELECT`等 SQL 命令。要完成所有 SQL 活动，您需要关闭游标，即`cursor.close()`。

```python
>>>cursor.execute('SELECT * FROM books')
>>>cursor.execute('''SELECT * FROM books WHERE book_name = 'python' AND book_author = 'Imprint Lutz' )
>>>cursor.close()
```

#### DB-API 中的错误和异常处理

在 Python DB-API 模块中，异常处理非常简单。我们可以在程序中设置指示器和错误处理消息。Python DB-API 有不同的选项来处理这个问题，例如`Warning`、`InterfaceError`、`DatabaseError`、`IntegrityError`、`InternalError`、`NotSupportedError`、`OperationalError`和`ProgrammingError`。

我们需要逐一检查它们：

1. `IntegrityError`：让我们详细看看完整性错误。在下面的示例中，我们将尝试在数据库中输入重复记录。它将显示一个完整性错误，`_mysql.exceptions.IntegrityError`，如下所示：

```python
>>> cursor.execute('insert books esteems (%s,%s,%s,%s)',('Py9098','Programming With Perl',120,100))
```

```
Traceback (latest call last):
  File "", line 1, in ?
  File "/usr/lib/python2.3/site-bundles/MySQLdb/cursors.py", line 95, in execute
    return self._execute(query, args)
  File "/usr/lib/python2.3/site-bundles/MySQLdb/cursors.py", line 114, in _execute
    self.errorhandler(self, exc, esteem)
_mysql_exceptions.IntegrityError: (1062, "Copy passage 'Py9098' for key 1")
```

2. `OperationalError`：如果有任何活动错误，例如未选择数据库，Python DB-API 将此错误处理为`OperationalError`，如下所示：

```python
>>> cursor.execute('Create database Library')
>>> q='select title from books where cost>=%s request through name'
>>>cursor.execute(q,[50])
```

```
Traceback (latest call last):
  File "", line 1, in ?
  File "/usr/lib/python2.3/site-bundles/MySQLdb/cursors.py", line 95, in execute
    return self._execute(query, args)
  File "/usr/lib/python2.3/site-bundles/MySQLdb/cursors.py", line 114, in _execute
    self.errorhandler(self, exc, esteem)
  File "/usr/lib/python2.3/site-bundles/MySQLdb/connections.py", line 33, in defaulterrorhandler
    raise errorclass, errorvalue
_mysql_exceptions.OperationalError: (1046, 'No Database Selected')
```

3. `ProgrammingError`：如果有任何编程错误，例如重复的数据库语句，Python DB-API 将此错误处理为`ProgrammingError`，如下所示：

```python
>>> cursor.execute('Create database Library')
```

```
Traceback (latest call last):
  File "", line 1, in ?
  File "/usr/lib/python2.3/site-bundles/MySQLdb/cursors.py", line 95, in execute
    return self._execute(query, args)
  File "/usr/lib/python2.3/site-bundles/MySQLdb/cursors.py", line 114, in _execute
    self.errorhandler(self, exc, esteem)
  File "/usr/lib/python2.3/site-bundles/MySQLdb/connections.py", line 33, in defaulterrorhandler
    raise errorclass, errorvalue
_mysql_exceptions.ProgrammingError: (1007, "Can't make database 'Library'. Database exists")
```

### Python 和 MySQL

Python 和 MySQL 是创建数据库应用程序的绝佳组合。在 Linux 上启动 MySQL 服务后，您需要获取`MySQLdb`，一个用于 MySQL 的 Python DB-API，来操作数据库。您可以使用以下命令测试`MySQLdb`模块是否在您的系统中安装：

```python
>>>import MySQLdb
```

如果此路径运行成功，您现在就可以开始为数据库编写脚本了。

要在 Python 中编写数据库应用程序，需要遵循 5 个步骤：

1. 使用以下命令导入 SQL 接口：

```python
>>> import MySQLdb
```

2. 使用以下命令与数据库建立连接：

```python
>>> conn=MySQLdb.connect(host='localhost',user='root',passwd='')
```

… 其中`host`是主机名，后跟用户名和密码。对于 root 用户，无需提供密码。

3. 使用以下命令为连接创建游标：

```python
>>>cursor = conn.cursor()
```

4. 使用此游标执行任何 SQL 查询，如下所示——这里`1L`或`2L`的输出表示此查询影响的行数：

```python
>>> cursor.execute('Create database Library')
1L # 表示影响的行数
>>> cursor.execute('use Library')
>>>table='create desk books(book_accno char(30) crucial key, book_name char(50),no_of_copies int(5),price int(5))'
>>> cursor.execute(table)
0L
```

5. 最后，获取结果集并遍历此结果集。在此步骤中，客户端可以发送结果集，如下所示：

```python
>>> cursor.execute('select * from books')
2L
>>> cursor.fetchall()
(('Py9098', 'Programming With Python', 100L, 50L), ('Py9099', 'Programming With Python', 100L, 50L))
```

在此示例中，使用`fetchall()`函数获取结果集。

### 更多 SQL 任务

我们可以使用 Python DB-API 执行所有 SQL 任务。插入、删除、更新和替换查询可以表示如下。

1. 插入 SQL 查询

```python
>>>cursor.execute('insert books esteems (% s,%s,%s,%s)',('Py9098','Programming With Python',100,50))
1L # 影响的行数。
>>> cursor.execute('insert books esteems (%s,%s,%s,%s)',('Py9099','Programming With Python',100,50))
1L # 影响的行数。
```

如果客户端希望为一本书的营销号插入重复列，Python DB-API 将报告错误，因为它是关键键。以下示例说明了这一点：

```python
>>> cursor.execute('insert books esteems (%s,%s,%s,%s)',('Py9099','Programming With Python',100,50))
>>>cursor.execute('insert books esteems (%s,%s,%s,%s)',('Py9098','Programming With Perl',120,100))
```

```
Traceback (latest call last):
  Record "", line 1, in ?
  Record "/usr/lib/python2.3/site-bundles/MySQLdb/cursors.py", line 95, in execute
    return self._execute(query, args)
  Record "/usr/lib/python2.3/site-bundles/MySQLdb/cursors.py", line 114, in _execute
    self.errorhandler(self, exc, esteem)
  Record "/usr/lib/python2.3/site-bundles/MySQLdb/connections.py", line 33, in defaulterrorhandler
    raise errorclass, errorvalue
_mysql_exceptions.IntegrityError: (1062, "Copy passage 'Py9098' for key 1")
```

2. 更新 SQL 查询可用于刷新数据库中的现有数据，如下所示：

```python
>>> cursor.execute('update books set price=%s the place no_of_copies<=%s',[60,101])
2L
>>> cursor.execute('select * from books')
2L
>>> cursor.fetchall()
(('Py9098', 'Programming With Python', 100L, 60L), ('Py9099', 'Programming With Python', 100L, 60L))
```

3. 删除 SQL 查询可用于删除数据库中的现有记录，如下所示：

```python
>>> cursor.execute('delete from books where no_of_copies<=%s',[101])
2L
>>> cursor.execute('select * from books')
0L
>>> cursor.fetchall()
()
```

```python
>>> cursor.execute('select * from books')
3L
>>> cursor.fetchall()
(('Py9099', 'Python-Cookbook', 200L, 90L), ('Py9098', 'Programming With Python', 100L, 50L), ('Py9097', 'Python-Nut shell', 300L, 80L))
```

4. 聚合函数可以与 Python DB-API 一起在数据库中使用，如下所示：

```python
>>> cursor.execute('select * from books')
4L
>>> cursor.fetchall()
(('Py9099', 'Python-Cookbook', 200L, 90L), ('Py9098', 'Programming With Python', 100L, 50L), ('Py9097', 'Python-Nut shell', 300L, 80L), ('Py9096', 'Python-Nut shell', 400L, 90L))
>>> cursor.execute("select sum(price),avg(price) from books where book_name='Python-Nut shell'")
1L
>>> cursor.fetchall()
((170.0, 85.0),)
```

# 第 6 章：预测分析与机器学习

人工智能是计算机科学中的一个高级领域，目前正在飞速发展。硬件技术的最新发展带来了计算能力的普遍提升，例如 GPU（图形处理单元）和神经网络的进步，人工智能已成为一个现代术语。基本上，利用人工智能技术，我们可以构建算法来提取数据并从中发现巨大的隐藏事实。

预测分析也是计算机学习领域的一部分，它仅限于根据过去的模式从数据中预测未来结果。虽然预测分析已经使用了二十多年，特别是在银行和金融领域，但计算机学习的应用在最近一段时间变得突出，例如从图像中识别项目、内容分类和推荐系统。

### 机器学习

机器学习内部利用统计学、数学和计算机科学基础来构建算法，这些算法可以在实时和批处理模式下进行分类、预测和优化。分类和回归是计算机学习中问题的两个主要类别。让我们详细了解一下机器学习和预测分析。

#### 分类

在问题的这个类别下，我们经常根据其独特属性将一个项目分类到一个或多个类别中。例如，根据银行客户的记录将其分类为是否有资格获得住房改善。通常，我们会拥有客户的交易数据，如年龄、收入、教育背景、工作经验、所在公司、受抚养人数、月度支出、过去的贷款（如果有）、消费习惯、信用记录等，根据这些数据，我们通常会计算他是否应该获得信贷。

有许多通用的计算机学习算法用于解决分类问题。逻辑回归是其中一种方法，可能是最广泛使用和最了解的，也是最古老的。除此之外，我们还有一些最优秀和最复杂的模型，从决策树到随机森林、AdaBoost、XP 支持、支持向量机、朴素贝叶斯和神经网络。在过去的几年里，深度学习一直处于前沿。通常，神经网络和深度学习用于训练图像。如果有成千上万张猫和狗的图片，您需要编写一个可以自动区分猫和狗图像的代码，您可能需要深入研究深度学习方法，如卷积神经网络。Light、censor、sensor 流等是 Python 中进行深度学习的一些流行库。

为了衡量回归模型的准确性，使用了假阳性率、假阴性率、敏感性等指标。

#### 回归

回归是机器学习中的另一类问题，我们试图预测变量的连续值，而不是分类问题中的类别。回归方法通常用于预测股票价格、房屋或汽车的销售价格、特定项目的活动等。当时间序列属性也成为一个重要因素时，回归问题变得非常有趣。使用普通最小二乘法的线性回归是该领域最好的机器学习算法之一。对于基于时间序列的示例，使用 ARIMA、指数移动平均、加权移动平均和简单移动平均。

为了衡量回归模型的准确性，使用了均方误差、总均方误差、均方根误差等指标。

### 预测分析

计算机学习和预测分析之间有一些重叠领域。虽然像逻辑回归和线性回归这样的日常方法既属于计算机学习也属于预测分析，但像决策树、随机森林这样的高级算法主要是机器学习。在预测分析下，问题的目标范围较窄，目的是在未来某个时间点估计特定变量的值。预测分析严重依赖统计，而计算机学习则更多地是统计、编程和数学的结合。

典型的预测分析师花费大量时间计算 t 平方、f 统计量、Innova、卡方或普通最小二乘。数据是否正态分布或偏斜、应该使用学生 t 分布还是双曲弧、alpha 应该取 5%还是 10%等问题总是困扰着他们。他们在细节中寻找魔鬼。计算机学习设计师则不费心处理这些问题。他们的头痛完全不同，他们最终会陷入准确性改进、假阳性率最小化、异常处理、运行标准化或交叉验证中。

预测分析师大多使用 Excel 等工具。情景或目标模拟是他们的首选。他们偶尔使用 VBA 或微件，很少编写任何长代码。人工智能设计师则花费所有精力编写复杂的代码，超出了普通功能的理解范围，他们使用 R、Python、Saas 等工具。编程是他们的真正工作，修复错误和在各种场景上测试是日常流程。

这些差异也导致了他们的工作和薪酬的显著差异。虽然预测分析师已经过时，但人工智能是未来。一个普通的人工智能设计师或数据科学家（正如现在通常所知）的薪酬比普通程序员或预测分析师高出 60-80%，就这一点而言，他们是当前技术赋能世界的主要驱动力。Uber、亚马逊，现在自动驾驶汽车也仅仅是因为他们才成为可能。

### 机器学习与预测分析的深入比较（信息图）



| 机器学习 | 预测分析 |
| --- | --- |
| 它可以被视为人工智能的一个子领域。 | 它是一个日常术语，涵盖了包括预测分析在内的不同子领域。 |
| 强调编码 | 主要面向流行的编程，用户无需自己编写大量代码 |
| 它被视为源于软件工程，例如软件工程可以被视为其父学科 | 统计学可以被视为其父学科 |
| 它是未来的创新 | 它正逐渐过时 |
| 它以计算设备为主导，采用多种难以理解但能产生理想结果的策略，例如深度学习 | 统计学可以被视为其父学科 |
| 使用诸如 `SaaS`、`Python` 和 `R` 等工具 | 使用诸如 `Excel`、`SPSS` 和 `Minitab` 等工具 |
| 它范围广泛且持续扩展 | 它的扩展和应用范围相对有限。 |



## 第七章：时间序列与信号处理

### 什么是时间序列？
时间序列是在固定时间间隔内记录的一组观测值。根据观测频率，时间序列可以是每小时、每日、每周、每月、每季度和每年的。有时，你可能还有秒级甚至毫秒级的时间序列，例如每秒的点击量和用户访问量等。

为什么要分析时间序列？因为这是建立序列模型之前的初步步骤。而且，时间序列预测具有巨大的商业意义，因为对业务和销售至关重要的东西、网站的访问量、股票价格等本质上都是时间序列数据。

那么，分析时间序列包括什么呢？时间序列分析包括理解序列内在性质的独特方面，以便你能够更好地做出必要且准确的预测。

### 如何在 Python 中导入时间序列？
那么如何导入时间序列数据呢？时间序列数据通常存储在`.csv`文件或其他电子表格格式中，并包含两列：日期和测量值。

我们需要使用 pandas 包中的`read_csv()`函数来读取时间序列数据集（一个关于澳大利亚药品销售的 csv 文件）作为 pandas 数据框。添加`parse_dates=['date']`参数将使日期列被解析为日期字段。

```python
from dateutil.parser import parse
import matplotlib as mpl
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np
import pandas as pd

plt.rcParams.update({'figure.figsize': (10, 7), 'figure.dpi': 120})

#### 导入为数据框
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'])
df.head()

ser = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date')
ser.head()
```

### 什么是面板数据？
面板数据也是一种基于时间的数据集。关键在于，与时间序列一样，它还包括为相同时间段测量的至少一个相关变量。通常，面板数据中的列包含描述性变量，如果这些列在未来的预测期可用，它们可能有助于预测 Y。

面板数据的一个示例如下所示。

```python
#### 数据集来源：https://github.com/rouseguy
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/MarketArrivals.csv')
df = df.loc[df.market=='MUMBAI', :]
df.head()
```

### 可视化时间序列
让我们使用 matplotlib 来绘制序列图。

```python
#### 时间序列数据来源：R 中的 fpp 包。
import matplotlib.pyplot as plt

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date')

###### 绘图
def plot_df(df, x, y, title="", xlabel='Date', ylabel='Value', dpi=100):
    plt.figure(figsize=(16,5), dpi=dpi)
    plt.plot(x, y, color='tab:red')
    plt.gca().set(title=title, xlabel=xlabel, ylabel=ylabel)
    plt.show()

plot_df(df, x=df.index, y=df.value, title='1992 年至 2008 年澳大利亚每月糖尿病药物销售额。')

#### 导入数据
df = pd.read_csv('datasets/AirPassengers.csv', parse_dates=['date'])
x = df['date'].values
y1 = df['value'].values

###### 绘图
fig, ax = plt.subplots(1, 1, figsize=(16,5), dpi= 120)
plt.fill_between(x, y1=y1, y2=-y1, alpha=0.5, linewidth=2, color='seagreen')
plt.ylim(-800, 800)
plt.title('航空乘客（双侧视图）', fontsize=16)
plt.hlines(y=0, xmin=np.min(df.date), xmax=np.max(df.date), linewidth=.5)
plt.show()
```

由于这是一个每月的时间序列，并且始终遵循特定的模式，你可以将每年绘制为同一图表中的不同线条。这为你提供了并排查看年度模式的机会。

##### 时间序列的季节性图

```python
#### 导入数据
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date')
df.reset_index(inplace=True)

###### 准备数据
df['year'] = [d.year for d in df.date]
df['month'] = [d.strftime('%b') for d in df.date]
years = df['year'].unique()

###### 准备颜色
np.random.seed(100)
mycolors = np.random.choice(list(mpl.colors.XKCD_COLORS.keys()), len(years), replace=False)

###### 绘图
plt.figure(figsize=(16,12), dpi= 80)
for i, y in enumerate(years):
    if i > 0:
        plt.plot('month', 'value', data=df.loc[df.year==y, :], color=mycolors[i], label=y)
        plt.text(df.loc[df.year==y, :].shape[0]-.9, df.loc[df.year==y, 'value'][-1:].values[0], y, fontsize=12, color=mycolors[i])

###### 装饰
plt.gca().set(xlim=(-0.3, 11), ylim=(2, 30), ylabel='$Drug Sales', xlabel='$Month')
plt.yticks(fontsize=12, alpha=.7)
plt.title("药品销售时间序列的季节性图", fontsize=20)
plt.show()
```

##### 按月（季节性）和按年（趋势）分布的箱线图
你可以按固定间隔汇总数据，并了解特征在给定年份或月份内的分布情况，以及随时间的变化情况。

```python
#### 导入数据
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date')
df.reset_index(inplace=True)

###### 准备数据
df['year'] = [d.year for d in df.date]
df['month'] = [d.strftime('%b') for d in df.date]
years = df['year'].unique()

###### 绘图
fig, axes = plt.subplots(1, 2, figsize=(20,7), dpi= 80)
sns.boxplot(x='year', y='value', data=df, ax=axes[0])
sns.boxplot(x='month', y='value', data=df.loc[~df.year.isin([1991, 2008]), :])

###### 设置标题
axes[0].set_title('按年箱线图\n（趋势）', fontsize=18);
axes[1].set_title('按月箱线图\n（季节性）', fontsize=18)
plt.show()
```

![按年和按月箱线图](img/Image00008.jpg)

箱线图使按年和按月的分布变得清晰。此外，在按月箱线图中，12 月和 1 月的药品销售额肯定更高，这可以归因于节假日季节。

到目前为止，我们已经考虑了相似性来理解模式。现在，如何找出与正常模式的任何偏差？

### 时间序列中的模式
时间序列可以分为以下部分：基础水平 + 趋势 + 季节性 + 误差

当时间序列中观察到增长或下降的趋势时，就出现了模式。而季节性是指由于季节性因素，在固定时间间隔内观察到的明显重复模式。它可能是由于一年的长度、月份中的日期、工作日甚至一天中的时间造成的。

然而，并非所有时间序列都必须具有模式和季节性。时间序列可能没有明显的模式，但具有季节性。反之亦然。

因此，时间序列可以被预测为模式、季节性和误差项的组合。

```python
fig, axes = plt.subplots(1,3, figsize=(20,4), dpi=100)
pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/guinearice.csv', parse_dates=['date'], index_col='date').plot(title='仅趋势', legend=False, ax=axes[0])
pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/sunspotarea.csv', parse_dates=['date'], index_col='date').plot(title='仅季节性', legend=False, ax=axes[1])
pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/AirPassengers.csv', parse_dates=['date'], index_col='date').plot(title='趋势和季节性', legend=False, ax=axes[2])
```

![时间序列中的模式](img/Image00009.jpg)

另一个需要考虑的方面是周期性行为。当序列中的上升和下降模式不是在固定的时间间隔内出现时，就会发生这种情况。应注意不要将“周期性”影响与“季节性”影响混淆。

那么，如何区分“周期性”和“季节性”模式呢？如果模式不是固定的时间频率，那么它就是周期性的。因为，与季节性不同，周期性影响通常受商业和其他经济因素的影响。

### 加法和乘法时间序列
根据趋势和季节性的性质，时间序列可以建模为加法或乘法，其中序列中的每个值可以表示为各部分的和或乘积：

加法时间序列：值 = 基础水平 + 趋势 + 季节性 + 误差

乘法时间序列：值 = 基础水平 x 趋势 x 季节性 x 误差

### 如何将时间序列分解为其组成部分？
你可以通过将时间序列视为基础水平、趋势、季节性指数和残差的加法或乘法组合来进行经典分解。statsmodels 中的`seasonal_decompose`函数可以方便地实现这一点。

```python
from statsmodels.tsa.seasonal import seasonal_decompose
from dateutil.parser import parse

#### 导入数据
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date')

#### 乘法分解
result_mul = seasonal_decompose(df['value'], model='multiplicative', extrapolate_trend='freq')

#### 加法分解
result_add = seasonal_decompose(df['value'], model='additive', extrapolate_trend='freq')

###### 绘图
plt.rcParams.update({'figure.figsize': (10,10)})
result_mul.plot().suptitle('乘法分解', fontsize=22)
result_add.plot().suptitle('加法分解', fontsize=22)
plt.show()
```

![加法和乘法分解](img/Image00010.jpg)

设置`extrapolate_trend='freq'`可以处理序列开始处趋势和残差中的任何缺失值。

如果你仔细观察加法分解的残差，它仍然留下了一些模式。然而，乘法分解看起来非常随机，这是好的。因此，理想情况下，对于这个特定的序列，应该首选乘法分解。

趋势、季节性和最终组成部分的数值输出存储在`result_mul`输出本身中。让我们提取它们并放入数据框中。

```python
#### 提取组成部分 -
#### 实际值 = (季节性 * 趋势 * 残差) 的乘积
df_reconstructed = pd.concat([result_mul.seasonal, result_mul.trend, result_mul.resid, result_mul.observed], axis=1)
df_reconstructed.columns = ['seas', 'trend', 'resid', 'actual_values']
df_reconstructed.head()
```

如果你检查，季节性、趋势和残差列的乘积应该等于`actual_values`。

### 平稳和非平稳时间序列
平稳性是时间序列的一个属性。平稳序列是指序列的值不是时间的函数。也就是说，序列的统计特性（如均值、方差和自相关）随时间保持不变。序列的自相关仅仅是序列与其过去值的相关性，稍后会详细介绍。

平稳时间序列也是没有季节性影响的。

那么如何判断一个序列是否平稳呢？让我们绘制一些图表来说明：

![平稳和非平稳时间序列](img/Image00011.jpg)

那么为什么平稳序列很重要呢？为什么我还在讨论它？我稍后会讲到，但要知道，可以通过应用适当的变换使时间序列平稳。大多数统计预测方法旨在处理平稳时间序列。识别过程的第一步通常是进行一些变换，将非平稳序列转换为平稳序列。

#### 如何使时间序列平稳？
你可以通过以下方式使序列平稳：
1. 对序列进行差分（一次或多次）
2. 取序列的对数
3. 取序列的 n 次根
4. 以上方法的组合

使序列平稳最常用和有效的方法是通过至少一次差分序列，直到它变得近似平稳。

那么什么是差分呢？如果`Y_t`是时间't'的值，那么`Y`的一阶差分是`Y = Yt – Yt-1`。用更简单的话说，差分序列就是用当前值减去下一个值。

如果一阶差分不能使序列平稳，你可以进行二阶差分。依此类推。

例如，考虑以下序列：`[1, 5, 2, 12, 20]`

一阶差分得到：`[5-1, 2-5, 12-2, 20-12] = [4, -3, 10, 8]`

二阶差分得到：`[-3-4, -10-3, 8-10] = [-7, -13, -2]`

### 为什么在预测前要使非平稳序列平稳？
预测平稳序列相当简单，而且估计更可靠。一个主要原因是，自回归预测模型本质上是使用序列本身的滞后值作为预测变量的线性回归模型。

我们知道，如果预测变量（X 变量）彼此不相关，线性回归效果最好。因此，使序列平稳可以解决这个问题，因为它消除了任何持续的自相关，从而使预测模型中的预测变量（序列的滞后值）大致独立。

既然我们已经确定了使序列平稳很重要，那么如何检验给定序列是否平稳呢？

### 如何检验平稳性？
可以通过观察序列的图来确定序列的平稳性，就像我们之前所做的那样。

另一种方法是将序列分成至少两个相邻部分，并计算摘要统计量，如均值、方差和自相关。如果这些统计量非常不同，那么序列可能不是平稳的。

然而，你需要一种定量的方法来确定给定序列是否平稳。这可以通过称为“单位根检验”的统计检验来实现。有几种类型的检验，用于检验时间序列是否非平稳且具有单位根。

单位根检验有多种实现，例如：
1. 增广迪基-福勒检验（ADF 检验）
2. KPSS 检验（趋势平稳）
3. 菲利普斯-佩龙检验（PP 检验）

最常用的是 ADF 检验，其原假设是时间序列具有单位根且非平稳。因此，如果 ADF 检验中的 P 值小于显著性水平（0.05），你就拒绝原假设。

另一方面，KPSS 检验用于检验趋势平稳性。其原假设和 P 值解释与 ADF 检验相反。

以下代码使用 python 中的 statsmodels 包执行这两种检验。

```python
from statsmodels.tsa.stattools import adfuller, kpss

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'])

#### ADF 检验
result = adfuller(df.value.values, autolag='AIC')
print(f'ADF 统计量: {result[0]}')
print(f'p 值: {result[1]}')
for key, value in result[4].items() :
    print('临界值:')
    print(f' {key}, {value}')

#### KPSS 检验
result = kpss(df.value.values, regression='c')
print('\nKPSS 统计量: %f' % result[0])
print('p 值: %f' % result[1])
for key, value in result[3].items():
    print('临界值:')
    print(f' {key}, {value}')
```

ADF 统计量: 3.14518568930674
p 值: 1.0
临界值:
1%, -3.465620397124192
临界值:
5%, -2.8770397560752436
临界值:
10%, -2.5750324547306476

KPSS 统计量: 1.313675
p 值: 0.010000
临界值:
10%, 0.347
临界值:
5%, 0.463
临界值:
2.5%, 0.574
临界值:
1%, 0.739

##### 白噪声与平稳序列有什么区别？
与平稳序列一样，白噪声也不是时间的函数，即其均值和方差不会随时间变化。然而，关键在于，白噪声是完全随机的，均值为零。

白噪声完全没有模式。如果你将 FM 收音机中的噪声信号视为时间序列，你在频道之间听到的稳定静电就是白噪声。

从数学上讲，均值为零的完全随机数序列就是白噪声。

```python
randvals = np.random.randn(1000)
pd.Series(randvals).plot(title='随机白噪声', color='k')
```

![随机白噪声](img/Image00012.jpg)

##### 如何去除时间序列的趋势
去除时间序列的趋势就是从时间序列中移除趋势部分。但是，如何移除趋势呢？有不同的方法。

1. 从时间序列中减去最佳拟合线。最佳拟合线可以从以时间为预测变量的线性回归模型中获得。对于更复杂的趋势，你可能需要在模型中使用二次项（`x²`）。
2. 减去从我们之前看到的时间序列分解中获得的趋势部分。
3. 减去均值
4. 应用滤波器，如 Baxter-King 滤波器（`statsmodels.tsa.filters.bkfilter`）或 Hodrick-Prescott 滤波器（`statsmodels.tsa.filters.hpfilter`）来移除移动平均趋势线或周期性部分。

我们将实现前两种方法。

```python
###### 使用 scipy：减去最佳拟合线
from scipy import signal

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'])
detrended = signal.detrend(df.value.values)
plt.plot(detrended)
plt.title('通过减去最小二乘拟合去除趋势的药品销售', fontsize=16)
```

![通过减去最小二乘拟合去除时间序列趋势](img/Image00013.jpg)

```python
###### 使用 statsmodels：减去趋势部分。
from statsmodels.tsa.seasonal import seasonal_decompose

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date')
result_mul = seasonal_decompose(df['value'], model='multiplicative', extrapolate_trend='freq')
detrended = df.value.values - result_mul.trend
plt.plot(detrended)
plt.title('通过减去趋势部分去除趋势的药品销售', fontsize=16)
```

![通过减去趋势部分去除趋势](img/Image00014.jpg)

##### 如何对时间序列进行去季节化？
也有不同的方法对时间序列进行去季节化。以下是一些：
1. 取大小为季节性窗口的移动平均。这将同时平滑序列。
2. 对序列进行季节性差分（从当前值中减去上一季节的值）
3. 通过从 STL 分解获得的季节性指数除以序列

如果通过季节性指数除以效果不好，可以尝试取序列的对数，然后进行去季节化。之后可以通过取指数恢复到原始尺度。

```python
###### 减去趋势部分。
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date')

###### 时间序列分解
result_mul = seasonal_decompose(df['value'], model='multiplicative', extrapolate_trend='freq')

###### 去季节化
deseasonalized = df.value.values/result_mul.seasonal

###### 绘图
plt.plot(deseasonalized)
plt.title('去季节化的药品销售', fontsize=16)
plt.plot()
```

![去季节化时间序列](img/Image00015.jpg)

##### 如何检验时间序列的季节性？
通常的方法是绘制序列图，并检查在固定时间间隔内是否有可重复的模式。因此，季节性的变化由时钟或日历控制：
1. 一天中的小时
2. 月份中的日期
3. 每周
4. 每月
5. 每年

但是，如果你需要逐步确定季节性，请使用自相关函数（ACF）图。关于 ACF 将在后续章节中详细介绍。但是，当存在强烈的季节性模式时，ACF 图通常会在季节性窗口的倍数处显示出明显的重复峰值。

例如，药品销售时间序列是一个每月序列，模式每年重复一次。因此，你可以看到在第 12、24、36..行有峰值。

我必须提醒你，在实际数据集中，这种强烈的模式并不一定可见，并且可能被任何噪声扭曲，因此你需要仔细观察才能捕捉到这些模式。

```python
from pandas.plotting import autocorrelation_plot

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv')

###### 绘图
plt.rcParams.update({'figure.figsize':(9,5), 'figure.dpi':120})
autocorrelation_plot(df.value.tolist())
```

![自相关图](img/Image00016.jpg)

或者，如果你需要统计检验，CH 检验可以确定是否需要季节性差分来使序列平稳。

##### 如何处理时间序列中的缺失值？
有时，你的时间序列会有缺失的日期/时间。这意味着这些时间段的数据未被记录或不可用。也可能是这些天的值为零，在这种情况下，你可以用零填充这些时间段。

此外，对于时间序列，你通常不应该用序列的均值替换缺失值，特别是如果序列不是平稳的。作为快速解决方法，你可以做的是向前填充前一个值。

但是，根据序列的性质，在得出结论之前你需要考虑多种方法。与归因相比，一些有效的选择包括：
- 向后填充
- 线性插值
- 二次插值
- 最近邻均值
- 季节性均值

为了量化归因性能，我手动向时间序列引入缺失值，用上述方法进行归因，然后测量归因值与实际值之间的均方误差。

```python
###### 创建数据集
from scipy.interpolate import interp1d
from sklearn.metrics import mean_squared_error

df_orig = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date').head(100)
df = pd.read_csv('datasets/a10_missings.csv', parse_dates=['date'], index_col='date')

fig, axes = plt.subplots(7, 1, sharex=True, figsize=(10, 12))
plt.rcParams.update({'xtick.bottom' : False})

###### 1. 实际 - -
df_orig.plot(title='实际', ax=axes[0], label='实际', color='red', style=".- ")
df.plot(title='实际', ax=axes[0], label='实际', color='green', style=".- ")
axes[0].legend(["缺失数据", "可用数据"])

###### 2. 向前填充 - -
df_ffill = df.ffill()
error = np.round(mean_squared_error(df_orig['value'], df_ffill['value']), 2)
df_ffill['value'].plot(title='向前填充 (MSE: ' + str(error) +")", ax=axes[1], label='向前填充', style=".- ")

###### 3. 向后填充 - -
df_bfill = df.bfill()
error = np.round(mean_squared_error(df_orig['value'], df_bfill['value']), 2)
df_bfill['value'].plot(title="向后填充 (MSE: " + str(error) +")", ax=axes[2], label='向后填充', color='firebrick', style=".- ")

###### 4. 线性插值 - -
df['rownum'] = np.arange(df.shape[0])
df_nona = df.dropna(subset = ['value'])
f = interp1d(df_nona['rownum'], df_nona['value'] )
df['linear_fill'] = f(df['rownum'])
error = np.round(mean_squared_error(df_orig['value'], df['linear_fill']), 2)
df['linear_fill'].plot(title="线性填充 (MSE: " + str(error) +")", ax=axes[3], label='线性填充', color='brown', style=".- ")

###### 5. 三次插值 - -
f2 = interp1d(df_nona['rownum'], df_nona['value'], kind='cubic')
df['cubic_fill'] = f2(df['rownum'])
error = np.round(mean_squared_error(df_orig['value'], df['cubic_fill']), 2)
df['cubic_fill'].plot(title="三次填充 (MSE: " + str(error) +")", ax=axes[4], label='三次填充', color='red', style=".- ")

###### 插值参考：
###### https://docs.scipy.org/doc/scipy/reference/tutorial/interpolate.html
###### https://docs.scipy.org/doc/scipy/reference/interpolate.html

###### 6. 'n'个最近过去邻居的均值 -
def knn_mean(ts, n):
    out = np.copy(ts )
    for i, val in enumerate(ts):
        if np.isnan(val):
            n_by_2 = np.ceil(n/2)
            lower = np.max([0, int(i-n_by_2)])
            upper = np.min([len(ts)+1, int(i+n_by_2)])
            ts_near = np.concatenate([ts[lower:i], ts[i:upper]])
            out[i] = np.nanmean(ts_near)
    return out

df['knn_mean'] = knn_mean(df.value.values, 8)
error = np.round(mean_squared_error(df_orig['value'], df['knn_mean']), 2)
df['knn_mean'].plot(title="KNN 均值 (MSE: " + str(error) +")", ax=axes[5], label='KNN 均值', color='tomato', alpha=0.5, style=".- ")

###### 7. 季节性均值 - -
def seasonal_mean(ts, n, lr=0.7):
    """计算季节性区间的均值
    ts: 时间序列的一维数组
    n: 时间序列的季节性窗口长度
    """
    out = np.copy(ts)
    for i, val in enumerate(ts):
        if np.isnan(val):
            ts_seas = ts[i-1::-n] # 仅过去季节
            if np.isnan(np.nanmean(ts_seas)):
                ts_seas = np.concatenate([ts[i-1::-n], ts[i::n]]) # 过去和未来
            out[i] = np.nanmean(ts_seas) * lr
    return out

df['seasonal_mean'] = seasonal_mean(df.value, n=12, lr=1.25)
error = np.round(mean_squared_error(df_orig['value'], df['seasonal_mean']), 2)
df['seasonal_mean'].plot(title="季节性均值 (MSE: " + str(error) +")", ax=axes[6], label='季节性均值', color='blue', alpha=0.5, style=".- ")
```

![缺失值处理](img/Image00017.jpg)

你也可以考虑以下方法，具体取决于你希望归因有多精确。
1. 如果你有描述性变量，可以使用预测模型（如随机森林或 k 近邻）来预测它。
2. 如果你有足够的过去观测值，可以预测缺失值。
3. 如果你有足够的未来观测值，可以回测缺失值。
4. 从过去周期预测伙伴。

### 什么是自相关和偏自相关函数？
自相关实际上是序列与其自身滞后值的相关性。如果一个序列是完全自相关的，这意味着序列的过去值（滞后值）可能有助于预测当前值。

偏自相关也传递类似的信息，但它传递的是序列与其滞后值的纯粹相关性，不包括中间滞后值的相关性贡献。

```python
from statsmodels.tsa.stattools import acf, pacf
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv')

#### 计算最多 50 个滞后的 ACF 和 PACF
#### acf_50 = acf(df.value, nlags=50)
#### pacf_50 = pacf(df.value, nlags=50)

###### 绘图
fig, axes = plt.subplots(1,2,figsize=(16,3), dpi= 100)
plot_acf(df.value.tolist(), lags=50, ax=axes[0])
plot_pacf(df.value.tolist(), lags=50, ax=axes[1])
```

![ACF 和 PACF](img/Image00018.jpg)

##### 如何理解偏自相关函数？
那么如何计算偏自相关呢？序列滞后(k)的偏自相关是 Y 的自回归方程中该滞后的系数。Y 的自回归方程就是 Y 与其自身滞后值作为预测变量的线性回归。

例如，如果`Y_t`是当前序列，`Y_t-1`是 Y 的滞后 1，那么滞后 3（`Y_t-3`）的偏自相关是以下方程中`Y_t-3`的系数`$\alpha_3$`：

![自回归方程](img/Image00019.jpg)

##### 滞后图
滞后图是时间序列与其自身滞后值的散点图。它通常用于检查自相关。如果序列中存在任何模式，如你下面看到的，那么该序列就是自相关的。如果没有这样的模式，该序列可能是随机的背景噪声。

在下面的太阳黑子季度时间序列模型中，随着`n_lag`的增加，图变得越来越分散。

```python
from pandas.plotting import lag_plot

plt.rcParams.update({'ytick.left' : False, 'axes.titlepad':10})

###### 导入
ss = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/sunspotarea.csv')
a10 = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv')

###### 绘图
fig, axes = plt.subplots(1, 4, figsize=(10,3), sharex=True, sharey=True, dpi=100)
for i, ax in enumerate(axes.flatten()[:4]):
    lag_plot(ss.value, lag=i+1, ax=ax, c='firebrick')
    ax.set_title('滞后 ' + str(i+1))
fig.suptitle('太阳黑子区域滞后图\n（随着滞后增加，点变大且分散 -> 相关性降低）\n', y=1.15)

fig, axes = plt.subplots(1, 4, figsize=(10,3), sharex=True, sharey=True, dpi=100)
for i, ax in enumerate(axes.flatten()[:4]):
    lag_plot(a10.value, lag=i+1, ax=ax, c='firebrick')
    ax.set_title('滞后 ' + str(i+1))
fig.suptitle('药品销售滞后图', y=1.05)
plt.show()
```

![药品销售滞后图](img/Image00020.jpg)

![太阳黑子滞后图](img/Image00021.jpg)

##### 如何检验时间序列的可预测性？
时间序列具有越多日常和可重复的模式，就越容易预测。“近似熵”可用于衡量时间序列中变化的规律性和不可预测性。近似熵越高，预测就越困难。

另一个更好的选择是“样本熵”。样本熵类似于近似熵，但在评估较小时间序列的复杂性时更稳定。例如，数据点较少的随机时间序列可能比更“正常”的时间序列具有更低的“近似熵”，而更长的随机时间序列将具有更高的“样本熵”。样本熵很好地解决了这个问题。请参见下面的示例。

```python
###### https://en.wikipedia.org/wiki/Approximate_entropy
ss = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/sunspotarea.csv')
a10 = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv')
rand_small = np.random.randint(0, 100, size=36)
rand_big = np.random.randint(0, 100, size=136)

def ApEn(U, m, r):
    """计算近似熵"""
    def _maxdist(x_i, x_j):
        return max([abs(ua - va) for ua, va in zip(x_i, x_j)])

    def _phi(m):
        x = [[U[j] for j in range(i, i + m - 1 + 1)] for i in range(N - m + 1)]
        C = [len([1 for x_j in x if _maxdist(x_i, x_j) <= r])/(N - m + 1.0) for x_i in x]
        return (N - m + 1.0)**(-1) * sum(np.log(C))

    N = len(U)
    return abs(_phi(m+1) - _phi(m))

print(ApEn(ss.value, m=2, r=0.2*np.std(ss.value))) # 0.651
print(ApEn(a10.value, m=2, r=0.2*np.std(a10.value))) # 0.537
print(ApEn(rand_small, m=2, r=0.2*np.std(rand_small))) # 0.143
print(ApEn(rand_big, m=2, r=0.2*np.std(rand_big))) # 0.716

0.6514704970333534
0.5374775224973489
0.0898376940798844
0.7369242960384561

###### https://en.wikipedia.org/wiki/Sample_entropy
def SampEn(U, m, r):
    """计算样本熵"""
    def _maxdist(x_i, x_j):
        return max([abs(ua - va) for ua, va in zip(x_i, x_j)])

    def _phi(m):
        x = [[U[j] for j in range(i, i + m - 1 + 1)] for i in range(N - m + 1)]
        C = [len([1 for j in range(len(x)) if i != j and _maxdist(x[i], x[j]) <= r]) for i in range(len(x))]
        return sum(C)

    N = len(U)
    return - np.log(_phi(m+1)/_phi(m))

print(SampEn(ss.value, m=2, r=0.2*np.std(ss.value))) # 0.78
print(SampEn(a10.value, m=2, r=0.2*np.std(a10.value))) # 0.41
print(SampEn(rand_small, m=2, r=0.2*np.std(rand_small))) # 1.79
print(SampEn(rand_big, m=2, r=0.2*np.std(rand_big))) # 2.42

0.7853311366380039
0.41887013457621214
inf
2.181224235989778

del sys.path[0]
```

##### 如何以及为什么平滑时间序列？
平滑时间序列可能有助于：
- 减少信号中噪声的影响，以获得噪声分离后的真实估计值。
- 序列的平滑版本可以用作澄清原始序列本身的问题。
- 更好地可视化基本模式

那么如何平滑序列呢？我们将讨论以下方法：
1. 取移动平均
2. 进行 LOESS 平滑（局部回归）
3. 进行 LOWESS 平滑（局部加权回归）

移动平均只是定义宽度的移动窗口的平均值。但是，你应该明智地选择窗口宽度，因为过大的窗口大小会过度平滑序列。例如，等于季节性周期（例如，每月序列的 12）的窗口大小将有效地消除季节性影响。

LOESS，即“局部回归”的缩写，在每个点的附近区域拟合多个回归。它在 statsmodels 包中实现，你可以使用`frac`参数控制平滑程度，该参数指定应考虑用于拟合回归模型的数据点的范围。

```python
from statsmodels.nonparametric.smoothers_lowess import lowess

plt.rcParams.update({'xtick.bottom' : False, 'axes.titlepad':5})

###### 导入
df_orig = pd.read_csv('datasets/elecequip.csv', parse_dates=['date'], index_col='date')

###### 1. 移动平均
df_ma = df_orig.value.rolling(3, center=True, closed='both').mean()

###### 2. Loess 平滑（5%和 15%）
df_loess_5 = pd.DataFrame(lowess(df_orig.value, np.arange(len(df_orig.value)), frac=0.05)[:, 1], index=df_orig.index, columns=['value'])
df_loess_15 = pd.DataFrame(lowess(df_orig.value, np.arange(len(df_orig.value)), frac=0.15)[:, 1], index=df_orig.index, columns=['value'])

###### 绘图
fig, axes = plt.subplots(4,1, figsize=(7, 7), sharex=True, dpi=120)
df_orig['value'].plot(ax=axes[0], color='k', title='原始序列')
df_loess_5['value'].plot(ax=axes[1], title='Loess 平滑 5%')
df_loess_15['value'].plot(ax=axes[2], title='Loess 平滑 15%')
df_ma.plot(ax=axes[3], title='移动平均 (3)')
fig.suptitle('如何平滑时间序列', y=0.95, fontsize=14)
plt.show()
```

![平滑时间序列](img/Image00022.jpg)

##### 如何使用格兰杰因果检验来理解一个时间序列是否有助于预测另一个？
格兰杰因果检验用于确定一个时间序列是否有助于预测另一个。

格兰杰因果检验是如何工作的？它基于这样的假设：如果 X 导致 Y，那么基于 Y 的过去值和 X 的过去值的 Y 的预测应该优于仅基于 Y 的过去值的 Y 的预测。

因此，请注意，格兰杰因果检验不应用于检验 Y 的滞后值是否导致 Y。相反，它通常仅用于外生（非 Y 滞后）变量。

它在 statsmodel 包中实现得很好。它接受一个具有两列的二维数组作为主要参数。值在第一列，预测变量（X）在第二列。

原假设是：第二列中的序列不会格兰杰导致第一列中的序列。如果 P 值小于显著性水平（0.05），那么你就拒绝原假设，并得出结论：X 的指定滞后值确实有用。

第二个参数`maxlag`指定应将 Y 的多少个滞后值纳入检验。

```python
from statsmodels.tsa.stattools import grangercausalitytests

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'])
df['month'] = df.date.dt.month
grangercausalitytests(df[['value', 'month']], maxlag=2)
```

格兰杰因果关系
滞后数（无零） 1
基于 SSR 的 F 检验: F=54.7797 , p=0.0000 , df_denom=200, df_num=1
基于 SSR 的卡方检验: chi2=55.6014 , p=0.0000 , df=1
似然比检验: chi2=49.1426 , p=0.0000 , df=1
参数 F 检验: F=54.7797 , p=0.0000 , df_denom=200, df_num=1

格兰杰因果关系
滞后数（无零） 2
基于 SSR 的 F 检验: F=162.6989, p=0.0000 , df_denom=197, df_num=2
基于 SSR 的卡方检验: chi2=333.6567, p=0.0000 , df=2
似然比检验: chi2=196.9956, p=0.0000 , df=2
参数 F 检验: F=162.6989, p=0.0000 , df_denom=197, df_num=2

在上面的例子中，所有检验的 P 值都是零。因此，“月份”确实可以用来预测航空乘客。

### Python 中的信号是什么？
信号类似于事件的通知。当系统中发生事件时，会生成一个信号来通知不同的组件该事件。例如，如果你按下`Ctrl + c`，会生成一个名为`SIGINT`的信号，任何程序都可以通过读取该信号来了解该事件。信号由整数唯一标识。

#### Python 信号处理
Python 信号模块对于 python 中几乎所有重要的信号处理活动都是必需的。要了解 python 信号处理的工作原理，我们需要考虑“信号处理程序”。信号处理程序是一个任务或程序，当检测到特定信号时执行。处理程序接受两个参数，即信号编号和帧。

你可以在处理程序中打印一行或启动其他任务作为对信号的响应。`signal.signal()`函数将处理程序分配给信号。现在不多说了，让我们看一个例子。

#### Python 信号示例
以下示例展示了如何编程系统以响应`SIGINT`信号。

```python
import signal
import time

def handler(a, b): # 表示处理程序
    print("信号编号:", a, " 帧: ", b)

signal.signal(signal.SIGINT, handler) # 将处理程序分配给信号 SIGINT

while 1:
    print("按 ctrl + c") # 等待 SIGINT
    time.sleep(10)
```

第 1 行和第 2 行导入信号和时间模块以在程序中使用。信号处理程序在第 5 到 6 行定义。它打印信号的整数值以及随信号一起接收的帧。第 8 行使用`signal.signal()`函数将处理程序分配给信号`SIGINT`。这意味着每次 CPU 收到'ctrl + c'信号时，都会调用潜在的处理程序。第 10 到 12 行是为了让程序无限期运行而编写的。

要执行此程序，请将代码保存为`python_signal.py`并在同一文件夹中打开命令窗口。然后在路径窗口中运行命令`python python_signal.py`。应用程序应该会继续运行。现在按 ctrl + c 以获得以下结果。你也可以通过关闭路径窗口或按 ctrl + z 来结束应用程序。

下图显示了上述 python 信号处理示例产生的输出。

![python 信号处理, python SIGINT 处理程序](img/Image00023.jpg)

#### Python 信号警报
我们再看一个例子来演示`SIGALARM`信号的使用。

```python
import signal
import time

def alarm_handler(signum, stack):
    print('警报时间:', time.ctime())

signal.signal(signal.SIGALRM, alarm_handler) # 将 alarm_handler 分配给 SIGALARM
signal.alarm(4) # 设置四秒后的警报
print('当前时间:', time.ctime())
time.sleep(6) # 为警报发生留出足够的延迟
```

上面的 python 警报信号程序产生以下输出。在这个例子中，值得注意的是在第 12 行创建了一个延迟，以便应用程序不会在警报时间之前停止。警报在四秒后设置（第 10 行），`alarm_handler`执行警报需要做的工作。

#### Python 信号处理总结
需要记住的是，信号在不同的操作系统中并不相同。一些信号在所有操作系统中都有效，而另一些则无效。在处理线程时，只有进程的主线程才能接收信号。

### 结论
很高兴看到你完成了《Python 数据分析》。希望你能够获得关于最佳数据分析程序的丰富知识。如果你喜欢其中的所有信息并发现它非常有用，那么在亚马逊上留下一个好评将非常棒！除此之外，希望你能够将其中的所有内容应用到你当前对数据分析和 Python 的整体兴趣中。我们还希望所有的图表、图形和示例都易于理解，以便你可以比较它们使用的过程。
