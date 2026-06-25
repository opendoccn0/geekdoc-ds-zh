# 数据分析的 Python：Python 编程从零开始全面指南





## 引言

在本书《数据分析的Python》中，我们将探索数据分析的几个领域，以及它们如何与Python相互关联并协同工作。这些领域被划分为不同的章节，以便详细解释当Python用于数据分析时，每个领域如何独立发挥作用。

本书首先讨论了多种类型的Python库，并描述了它们各自的功能和能力。我们还解释了哪些库最受欢迎以及原因。

在讨论了不同的Python库之后，我们将深入探讨Pandas库，并描述这个最基础的库如何成为当今最受欢迎的Python库。在介绍完Pandas之后，我们将讨论Python数据的检索、处理和存储方式。这进而引出如何使用图表和图形来可视化数据，从而帮助生成数据的可视化呈现。这将帮助你熟悉Python所支持的数据。一些例子包括SQLite、SQL和API。

接下来，我们将讨论预测分析和机器学习的过程，以及它们各自如何以特定方式与Python相关联并发挥作用。此外，还将描述Python如何推动机器学习的发展。

最后，我们将探讨Python在信号处理和时间序列中的应用。你将再次看到许多图表，展示数据的实际运作。

## 第1章：关于Python库

Python已成为最主流、应用最广泛的编程语言，使其得以取代行业中所有其他语言。

Python在开发者中流行的原因有很多，其中之一是它拥有一个极其庞大的库集合，用户可以日常使用。以下是Python流行的一些关键原因：

- Python拥有海量的库集合。
- Python因其简洁性和易用性，被称为初学者级别的编程语言。
- 从创建到部署和维护，Python要求其开发者具备更高的生产力。
- 可移植性是Python广受欢迎的另一个原因。
- Python的编程语言结构易于记忆，且相较于C、Java和C++属于高级语言。因此，可以通过编写更少的代码行来创建现代应用程序。

Python的简洁性吸引了众多开发者为机器学习创建新的库。由于其庞大的库集合，Python在机器学习专家中变得极为流行。

### Python与API：哪个库被认为是最佳的

通过API（应用程序编程接口），将打开一个窗口，允许其应用程序通过机器对机器的通信进行交互。Python中的框架加速了API的创建过程。这使得我们可以讨论最常见且可供你选择的Python库：

### Flask

- Flask是一个快速发展的Web框架，旨在为逻辑上可行的API部署过程提供支持。当然，这只是Flask的潜在用途之一。
- 总体而言，它是一个用于Web应用程序开发的框架。
- Flask轻量级，支持单元测试和客户端会话的安全Cookie。
- 开发者称赞该框架文档完善，意味着你可以找到许多用例来学习。

### Django

- Django也是一个基于Python的第三方Web框架。
- 在众多Python库中，Django的主要目的是简化创建复杂的、数据库驱动的网站的过程。
- Django库提供了大量的管理工具。因此，开发者很可能无需借助特殊工具就能编写代码片段。
- Django REST是使用最少代码创建Web API的工具。

### Falcon

- Falcon是一个轻量级、符合WSGI标准的Web框架，旨在构建RESTful API。
- 初学者看重其文档完善的教程，这些教程为重要的项目创建提供了大量指导。
- Falcon可在任何工具上运行，并且仅依赖两个第三方依赖项。

### Eve

- Eve是一个独立的、基于Python的REST API框架，由Flask和Cerberus管理。
- 它允许快速开发功能丰富的RESTful Web服务。
- 该框架支持MongoDB，并且非常适合扩展。

### 什么是TensorFlow？

如果你目前正在从事一个Python AI项目，那么你可能已经发现了这个著名的开源库——TensorFlow。

这个库是由Google与Brain Team合作开发的。TensorFlow被广泛应用于Google的众多AI服务中。

TensorFlow就像一个计算库，用于编写包含大量张量操作的新计算，因为神经网络可以有效地表示为计算图，它们可以作为张量上的操作序列在TensorFlow上执行。此外，张量是N维数组，用于表示你的数据。

### TensorFlow的亮点

TensorFlow在速度方面表现出色，它使用XLA等技术进行快速的线性代数运算。

1. **响应式构建**
   使用TensorFlow，我们可以轻松地可视化图中的每一个部分，而使用Numpy或SciKit则无法做到这一点。

2. **灵活性**
   TensorFlow的一个巨大特点是其操作的灵活性，这意味着它具有出色的可扩展性，并且你可以选择将需要的部分独立出来。

3. **易于训练**
   它可以在CPU和GPU上轻松训练，支持分布式计算。

4. **并行神经网络训练**
   TensorFlow提供流水线功能，你可以使用多个GPU训练不同的神经网络，这使得模型在大规模系统上效率极高。

5. **庞大的社区**
   显然，由于它是由Google开发的，已经有一个庞大的软件工程师团队在持续进行稳定性改进。

6. **开源**
   这个AI库的优点在于它是开源的，因此只要能上网，每个人都可以使用它。

### TensorFlow用在哪里？

你每天都在间接使用TensorFlow，例如通过Google语音搜索或Google照片等应用。这些应用就是使用这个库开发的。

TensorFlow中创建的所有库都是用C和C++编写的。但是，它有一个复杂的Python前端。你的Python代码将被编译，然后在使用C和C++构建的TensorFlow分布式执行引擎上执行。

TensorFlow的应用范围确实是无限的，这就是TensorFlow的魅力所在。

因此，在这个“十大Python库”博客中，接下来是Scikit-Learn！

### Scikit-Learn

#### 什么是Scikit-Learn？

它是一个与NumPy和SciPy相关的Python库。它被认为是处理复杂数据的最佳库之一。

这个库正在经历大量的修改。其中一个修改是交叉验证功能，提供了使用多个度量的能力。许多训练方法，如逻辑回归和最近邻，都得到了一些小的改进。

#### Scikit-Learn的亮点

## 交叉验证
存在一些专门的策略，用于在不显眼的数据上检查受监管模型的精确度。

## 无监督学习算法
同样，这里提供了大量的算法——从聚类、成分分析、主成分分析到单神经网络。

## 特征提取
用于从图像和文本中提取特征（例如词袋模型）

## Scikit-Learn 用在哪里？
它包含一系列用于执行首选人工智能和数据挖掘任务的算法，如降维、分类、回归、聚类和模型选择。

因此，在这个“十大 Python 库”博客的下一部分，我们将介绍 Numpy！

## Numpy

### 什么是 Numpy？
Numpy 被认为是 Python 中最受欢迎的人工智能库之一。

TensorFlow 和其他库在内部使用 Numpy 来对张量执行众多操作。数组接口是 Numpy 最出色且最强大的功能。

### Numpy 的亮点
- 交互式：Numpy 智能且易于使用。
- 数学性：使复杂的数学执行变得简单。
- 直观性：使编码变得非常容易，并且理解概念很简单。
- 大量交互：被广泛使用，因此有大量的开源贡献。

### Numpy 用在哪里？
此接口可用于将图像、声波和其他二进制原始流表示为 N 维中的适当数字数组。

对于执行此库进行人工智能学习，了解 Numpy 对于全栈工程师来说至关重要。

## 什么是 Keras？
Keras 被认为是 Python 中最酷的人工智能库之一。它提供了一种更简单的工具来表达神经网络。Keras 还提供了用于聚合模型、处理数据集、理解图表等的最佳实用程序。

在后端，Keras 内部使用 Theano 或 TensorFlow。一些最著名的神经网络，如 CNTK，也可以使用。与其他人工智能库相比，Keras 速度惊人。因为它使用后端框架创建计算图，然后使用它来执行操作。Keras 中的所有模型都是紧凑的。

### Keras 的亮点
- 它可以轻松地在 CPU 和 GPU 上运行。
- Keras 支持神经网络的几乎所有模型——全连接、卷积、池化、循环、嵌入等。此外，这些模型可以组合以构建更复杂的模型。
- Keras 本质上是模块化的，具有极强的表达能力、灵活性，并且非常适合创新研究。
- Keras 是一个完全基于 Python 的系统，这使得它易于检查和分析。

### Keras 用在哪里？
你现在已经经常与使用 Keras 制作的功能交互——它被 Netflix、Uber、Yelp、Instacart、Zocdoc、Square 等许多公司使用。它在将深度学习作为其产品核心的新公司中特别受欢迎。

Keras 包含一系列常用神经网络构建块的实现，例如层、目标、激活函数、优化器以及大量用于简化图像和文本数据处理的工具。

此外，它还提供了多个预训练数据集和预训练模型，如 MNIST、VGG、Inception、SqueezeNet、ResNet 等。

Keras 也是深度学习研究人员的最爱，排名第二。Keras 也被全球科学组织的研究人员采用，特别是 CERN 和 NASA。

PyTorch 是一个开源的人工智能库，围绕 Torch 库构建，用于计算机视觉和自然语言处理等应用。

### PyTorch 的亮点

#### 前端混合
新的混合前端在动态模式下提供了易用性和灵活性，同时始终切换到图表模式以在 C++ 运行时环境中实现速度、改进和功能。

#### 分布式训练
通过利用对聚合操作异步执行的本地支持以及可从 Python 和 C++ 访问的分布式通信，提高研究和生产中的性能。

#### Python 优先
PyTorch 不是绑定到强大 C++ 框架的 Python。它被设计为与 Python 深度集成，因此可以与 Cython 和 Numba 等流行库和包一起使用。

#### 库和工具
一个由专家和开发人员组成的活跃社区已经建立了一个繁荣的工具和库环境，用于增强 PyTorch 并帮助从计算机视觉到强化学习等领域的开发。

### PyTorch 用在哪里？
PyTorch 主要用于自然语言处理等应用。

它实际上是由 Facebook 的人工智能研究小组开发的，Uber 的“Pyro”概率编程软件主要基于它。

PyTorch 在某些方面正在超越 TensorFlow，并且在最近的日子里获得了大量的关注。

## LightGBM

### 什么是 LightGBM？
梯度提升实际上是一个非常优秀且最著名的人工智能库，它帮助开发人员通过使用重新定义的基本模型和独特的偏好树来构建新算法。因此，有一些优秀的库被期望用于快速高效地实现此方法。

这些库是 LightGBM、XGBoost 和 CatBoost。所有这些库都是有助于解决经典问题的竞争者，并且可以以几乎相同的方式使用。

### LightGBM 的亮点
- 极快的计算保证了高效率。
- 直观，因此易于使用。
- 比许多其他深度学习库训练更快。
- 当你考虑 NaN 值和其他规范值时不会提供错误。

### LightGBM 用在哪里？
这些库提供了特别灵活、改进和快速的梯度提升实现，这使其在人工智能开发人员中脱颖而出。因为大多数人工智能全栈开发人员通过使用这些算法来参与人工智能竞赛。

## ELI5

### 什么是 Eli5？
通常，人工智能模型预测的结果并不准确，而用 Python 构建的 Eli5 人工智能库有助于克服这一挑战。它是可视化和调试所有人工智能模型并跟踪算法每个工作步骤的组合。

### Eli5 的亮点
此外，Eli5 支持其他库 XGBoost、lightning、scikit-learn 和 sklearn-crfsuite 库。所有前面提到的库都可以用来执行多项任务，利用每一个库。

### Eli5 用在哪里？
- 需要在短时间内进行大量计算的数值函数。
- Eli5 在需要与不同 Python 包集成的地方发挥着至关重要的作用。
- 遗留应用程序和在不同领域实现最新方法。

## SciPy

### 什么是 SciPy？
SciPy 是一个面向软件开发人员和工程师的人工智能库。然而，你仍然需要了解 SciPy 库和 SciPy 堆栈之间的区别。SciPy 库包含用于优化、线性代数、积分和统计的模块。

### SciPy 的亮点
- SciPy 库的主要焦点是它使用 NumPy 构建，并且其展示使用 NumPy。
- 此外，SciPy 使用其独特的子模块提供所有成熟的数值例程，如优化、数值积分等。
- SciPy 所有子模块中的所有功能都有非常完善的文档。

### SciPy 用在哪里？
SciPy 是一个使用 NumPy 来识别科学函数的库。SciPy 使用 NumPy 数组作为基本数据结构，并附带用于科学编程中常用任务的模块。

诸如线性代数、积分（微积分）、常微分方程求解和信号处理等任务都通过 SciPy 高效处理。

## Theano

### 什么是 Theano？
Theano 是一个用于计算多维数组的 Python 计算图人工智能库。Theano 的工作方式类似于 TensorFlow，但它不如 TensorFlow 好。因为它无法适应技术环境。

此外，Theano 也可以像 TensorFlow 一样在分布式或并行条件下使用。

### Theano 的亮点

- 与NumPy紧密协调——能够在Theano定义的函数中直接使用NumPy数组。
- 透明地使用GPU——执行数据密集型计算的速度远超CPU。
- 高效的符号微分——Theano能自动为你处理具有一个或多个输入的函数的导数计算。
- 速度与稳定性提升——当x极小时，仍能正确计算log(1+x)。这只是展示Theano稳定性的一个例子。
- 动态C代码生成——以前所未有的速度评估表达式，从而大幅提升效率。
- 全面的单元测试与自检——能够检测并分析模型中的多种错误和歧义。

### Theano的应用场景？

Theano表达式的实际语法是符号化的，这对于习惯常规软件开发的初学者来说可能不太适应。具体来说，表达式是在抽象意义上定义的，经过编译后才真正用于计算。

Theano表达式的真实语法是符号化的，这对于习惯常规软件开发的初学者来说可能不太适应。具体来说，表达式是在抽象意义上定义的，经过编译后才真正用于计算。它最初是为处理深度学习中使用的大型神经网络计算所需的各类运算而设计的。它曾是同类库中的先驱之一（开发始于2007年），并被视为深度学习研究领域的行业标准。如今，Theano被应用于多个神经网络项目中，其受欢迎程度也与日俱增。

## 第二章：Pandas全解析

Pandas是Python中的一个AI库，它提供了强大的数据结构和丰富的分析工具。该库的一个突出特点是能够用少量指令处理复杂的数据操作。Pandas内置了大量用于数据收集、合并、筛选以及时间序列处理的方法。

所有这些都伴随着出色的性能表现。

### Pandas的亮点

Pandas确保整个数据处理过程更加简便。它支持诸如重新索引、迭代、排序、聚合、连接和可视化等操作，这些都是Pandas的核心功能。

### Pandas的应用场景？

目前，Pandas库的发布版本较少，但包含了数百项新功能、错误修复、改进和API调整。这些改进提升了其数据收集和排序能力，为`follow`方法选择最合适的输出，并支持执行自定义类型的操作。

数据分析是Pandas最主要的应用领域。然而，当Pandas与其他专用库和工具结合使用时，能提供极高的功能性和极大的灵活性。

### PyTorch与TensorFlow

这两个库之间为争夺主导地位的激烈竞争已持续相当长一段时间。但不可否认的是，它们是当前最顶尖的Python库。PyTorch和TensorFlow都旨在为AI、深度学习和神经网络管理提供模块。

由于这两个库在相似领域工作，它们之间存在一些合理的分工是合理的。让我们审视它们的主要区别、优势，并尝试解决这场争论。

### 著名开发者：Facebook和Google

IT行业的两大巨头创造了这些库。PyTorch是Facebook的杰作，基于Torch。而TensorFlow呢？它是Google的瑰宝，基于Theano。归根结底，这两个库都有富有且备受尊敬的“父母”。

### Windows支持

在相当长一段时间内，使用Microsoft Windows操作系统的用户无法参与PyTorch的盛宴。这个开源AI库于2018年4月发布了PyTorch Windows支持。TensorFlow则更早，在2016年就采取了这一举措来吸引Windows用户。

### 对其他操作系统的支持

这两个Python库支持的操作系统列表仍然存在差异。尽管PyTorch的Windows支持扩展已广受好评，但TensorFlow仍有更多可提供。PyTorch支持Linux、macOS和Windows，而TensorFlow可在Linux、macOS、Windows、Android和JavaScript上使用。Google发布了用于JavaScript中AI的TensorFlow.js 1.0。

### 计算图的差异

在试图解决PyTorch与TensorFlow之争时，不可能不提及它们处理计算图方式的差异。此类图表对于神经网络代码的开发至关重要。为什么？因为它们决定了任务和数据的流动。

使用PyTorch时，软件工程师创建动态图，通过翻译代表图表特定部分的代码行来构建。TensorFlow则偏好另一种图表生成方法。图表必须遵循编译过程。之后，它们需要使用TensorFlow执行引擎运行。

这看起来像是更多的工作，对吧？确实如此。如果你想使用TensorFlow创建图表，你需要学习变量作用域。而PyTorch允许你使用标准的Python调试器。TensorFlow则不使用标准调试器。因此，如果你需要在这些Python库之间做出选择，并且希望在不学习新概念的情况下创建图表，那么PyTorch就是适合你的库。

### 机器学习模型的表示

第一印象至关重要。当你为项目做演示时，提供精确且易于理解的可视化非常有用。TensorFlow为开发者提供了TensorBoard，用于可视化AI模型。软件工程师使用此工具进行错误检测和图表精度表示。PyTorch没有这样的功能，但你很可能可以使用非原生工具达到类似的效果。

### 用户社区

这些Python库在现有知名度上也存在差异。不要惊讶。TensorFlow存在的时间更长，这意味着更多的软件工程师使用该系统进行桌面和深度学习应用。因此，如果你遇到阻碍项目进展的难题，TensorFlow社区比PyTorch社区更强大。

### 谁赢了？

我们说过将以一个合理的评分结束PyTorch与TensorFlow的讨论。但这比预期的要困难得多。软件工程师应该选择最适合他们需求的工具。此外，这只是对这两个库的一个非常简短的介绍。我们不能基于一些差异就做出假设。不幸的是，你必须选择哪个框架是你新的最佳伙伴。

### 什么是NumPy？

在了解其全名后，你应该能够认识到这个库的普遍价值：Numerical Python。这意味着该模块处理数字。NumPy是用于多维数组和矩阵表示与管理的开源软件。该库包含一系列用于处理此类复杂数组的功能。

那么，NumPy到底是什么？它是Python库之一，专门提供强大的数值功能来管理多维数组。通过利用NumPy的模块，你将获得精确且准确的计算结果。并且你将通过这些数据结构极大地提升Python的使用效率。

### Sklearn库定义：用法解析

Python库的终极典范是Sklearn，创建于2007年。作为总结，它也深受从事AI工作的开发者推崇。Sklearn（也称为scikit-learn）是一个库，包含用于收集大量未标记项目、评估变量间关系以及学习新观测值关联的算法。

归根结底，你可以获得用于持续高效AI的无限学习算法。Sklearn这个免费的Python库是用于统计建模和AI的高效工具！

### Pandas基础

在开始之前，我想向你介绍Pandas，Pandas是一个Python库，提供高性能、易于使用的数据结构，例如，用于Python编程语言的数据检查单元的排列、数据框和面板。此外，Pandas数据框包含概念段、信息、行和列。要使用pandas库及其统计结构，你只需安装并导入它即可。请参阅Pandas库的文档以获得最有效的理解和安装指导。完整的代码可以在我的GitHub页面上找到。

可以链接到pandas数据框的基本操作如下所示：

- 1. 创建数据框。
- 2. 在行和列上执行操作。
- 3. 数据的选择、扩展、删除
- 4. 处理缺失信息。
- 5. 重命名数据框的列和索引。

#### 1. 创建数据框。

pandas统计结构可以通过从外部加载数据来创建，例如从数据库、SQL或CSV文件等现有功能中加载。然而，pandas数据框也可以从列表、字典等创建。创建pandas数据区域的一种方法如下所示：

```python
# import the pandas library
import pandas as pd

# Dictionary of key pair values called statistics
information = {'Name':['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh'],
              'Age': [24, 23, 22, 19, 10]}
data{'Age': [24, 23, 22, 19, 10], 'Name': ['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh']}# Calling the pandas data outline approach with
```

通过将字典（information）作为参数传递来辅助调用

```python
df = pd.DataFrame(data)
df
```

![](img/313ab6ea359d3c7b067059281abf5b0a_21_0.png)

| | Name | Age |
|---|---|---|
| 0 | Ashika | 24 |
| 1 | Tanu | 23 |
| 2 | Ashwin | 22 |
| 3 | Mohit | 19 |
| 4 | Sourabh | 10 |

#### 2. 在行和列上执行操作。

数据框是一个二维记录结构，信息存储在行和列中。下面我们可以在行和列上执行某些操作。

选择列：为了选择特定的列，我们能做的就是在数据框中直接调用列的标题。

```python
# import the pandas library
import pandas as pd

# Dictionary of key pair values referred to as statistics
information = {'Name':['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh'],
              'Age': [24, 23, 22, 19, 10]}

data{'Age': [24, 23, 22, 19, 10], 'Name': ['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh']}# Calling the pandas records define strategy by passing the phrase reference (information) as a parameter
```

```python
df = pd.DataFrame(data)
# Selecting section
df[['Name']]
```

![](img/313ab6ea359d3c7b067059281abf5b0a_22_0.png)

| | Name |
|---|---|
| 0 | Ashika |
| 1 | Tanu |
| 2 | Ashwin |
| 3 | Mohit |
| 4 | Sourabh |

选择行：Pandas数据框提供了一种名为“loc”的方法，用于从数据框中获取更好的行。此外，也可以通过使用“iloc”作为函数来选择行。

```python
# Calling the pandas facts define technique by means of passing the
# word reference (information) as a parameter
df = pd.DataFrame(data)

# Selecting a line
push = df.loc[1]
rowName Tanu

Age 23

Name: 1, dtype: object
```

要选择特定的列，我们能做的就是在数据框内部直接命名列的标识。如上所述，要使用“loc”方法，你需要将数据框的索引作为参数传递。loc方法只接受数字作为参数。因此，在上面的例子中，我想要访问“Tanu”行，所以我将索引作为1传递。现在给你们一个快速任务，使用“iloc”方法并告诉我结果。

#### 3. 信息选择、扩展、删除。

你可以像处理类似有序Series对象的字典一样语义地处理DataFrame。获取、设置和删除列的工作方式与字典操作类似：

```python
# import the pandas library
import pandas as pd

# Dictionary of key pair values called statistics
information = {'Name':['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh'],
'Age': [24, 23, 22, 19, 10]}# Calling the pandas information define method via passing the phrase reference (information) as a parameter
df = pd.DataFrame(data)

# Selecting the facts from the segment
df['Age']0 24
1 23
2 22
3 19
4 1 0
Name: Age, dtype: int64
```

列可以像字典一样被删除，只需使用del操作。

```python
del df['Age']
```

df

信息可以通过使用insert函数来保存。insert函数可用于在列中的特定位置插入：

```python
df.insert(1, 'name', df['Name'])
```

df

#### 4. 处理缺失信息。

当我们访问大型信息集时，缺失信息经常出现。它经常像NaN（非数字）一样发生。为了填充这些值，我们可以使用“isnull()”方法。此方法检查数据框中是否存在无效值。

检查缺失值。

```python
# bringing in the two pandas and numpy librarie s
import pandas as pd
import numpy as np# Dictionary of key pair values referred to as statistics
information ={'First name':['Tanu', np.nan],
'Age': [23, np.nan]}df = pd.DataFrame(data)
df
```

# # using the isnull() function

```python
df.isnull()
```

此isnull()在无效值缺失时返回false，对于无效值则返回true。现在我们已经找到了缺失值，下一步是用0填充这些值，这可以如下所示完成：

```python
df.fillna(0)
```

![](img/313ab6ea359d3c7b067059281abf5b0a_25_0.png)

| | Name | Age |
|---|---|---|
| 0 | Tanu | 23.0 |
| 1 | 0 | 0.0 |

#### 5. 重命名数据框的列或索引

要为数据框的列或索引值提供不同的值，最好使用.rename()方法。我特意更改了部分名称以提供更清晰的理解。

```python
# import the pandas library
import pandas as pd

# Dictionary of key pair values known as data
information = {'NAMe':['Ashika', 'Tanu', 'Ashwin', 'Mohit', 'Sourabh'],
'AGe': [24, 23, 22, 19, 10]}# Calling the pandas facts outline approach through passing the word reference (information) as a parameter
df = pd.DataFrame(data)
df

newcols = {
'NAMe': 'Name',
'AGe': 'Age'
}

# Use `rename()` to rename your columns
df.rename(columns=newcols, inplace=True)
```

```python
df
# The values of new index
newindex = {
0: 'a',
1: 'b',
2: 'c',
3: 'd',
4: 'e'
}
# Rename your index
df.rename(index=newindex)
```

因此，以上是Python中pandas统计结构的主要技巧或策略。

订阅

表单的最终删除

### Panda的安装可能很困难

安装据说是使用pandas或Jupyter最难的部分。如果你了解Python工具，这并不太难。对于其他人，幸运的是有Python元发行版处理基本步骤。一个例子是Continuum Analytics的Anaconda Python发行版，它是免费使用的，并且很可能是最容易开始的。（这是我进行公司培训时使用的工具）。

安装Anaconda后，你应该有一个名为conda的可执行文件（你需要在Windows上打开命令提示符）。conda工具在所有平台上运行。要安装pandas和Jupyter（我们将为示例包含更多库），请输入：

VIDEO

面向开发者的Pandas简介

面向开发者的Pandas简介

作者：Matt Harrison

立即购买

```
conda install pandas jupyter xlrd matplotlib
```

这将需要一些时间，但会为你提供一个包含大多数已安装库的环境。完成后，运行：

```
jupyter-scratch pad
```

并且你应该有一个笔记本在运行。一个软件会弹出一个目录列表。祝贺你克服了最困难的部分！

### 创建记事本

在Jupyter网页上，点击右侧的“新建”按钮。这将弹出一个下拉菜单。在下拉菜单中点击Python，你现在将拥有自己的笔记本。笔记本是Python代码和Markdown编辑的集合。在开始之前，你应该了解一些事项。

首先，有两种模式：

- 命令模式：你可以在其中创建单元格、移动单元格、执行它们并更改它们的类型（从代码到markdown）。

### 使用 pandas

进入一个单元格并输入（首先通过输入 `b` 创建一个单元格，然后按回车键进入编辑模式）：

```
import pandas as pd
```

按 Control + Enter 运行此单元格。如果你已经安装了 pandas，这可能不会显示太多内容，但它绝对会导入该库。然后，它会将你返回到命令模式。为了做一些有趣的事情，我们需要一些数据。经过一番搜索，我和我的孩子在网上找到了一个包含总统相关信息的 Excel 电子表格：这不是你常见的 csv 文件，而是几乎没什么内容。不过我们很幸运，因为 pandas 可以读取 Excel 记录！

在下方创建另一个单元格，输入并运行以下内容：

```
df = pd.read_excel('http://qrc.depaul.edu/Excel_Files/Presidents.xls')
```

这可能也需要一些时间，因为它需要从 URL 获取电子表格，然后进行处理。结果将是一个变量 `df`（DataFrame 的缩写），其中保存了该电子表格中的数据。

只需创建另一个单元格并在其中输入以下内容，我们就可以充分利用 Jupyter 的 REPL 组件来查看数据。（Jupyter 是一个极其高级的 Python REPL，即读取-求值-打印循环。）只需输入变量名，Jupyter 就会隐式打印其值。

要查看 DataFrame 的内容，请输入并执行：

```
df
```

这将显示一个漂亮的 HTML 表格，其中包含内容。当然，如果 pandas 认为内容太多，它会隐藏一部分。

#### 数据分析和可视化的快捷方式

DataFrame 有不同的列，我们可以访问它们。我的孩子特别感兴趣的是使用“Political Party”列。运行以下命令将让你仅看到该列：

```
df['Political Party']
```

pandas 的妙处在于它为我们处理数据的常规任务提供了快捷方式。如果我们想查看所有政党的计数，我们只需运行这个命令来统计该列中值的计数：

```
df['Political Party'].value_counts()
```

非常流畅，但更值得注意的是，pandas 已经与 Matplotlib 绘图库集成。因此我们可以制作出相当不错的饼图。方法如下：

```
%matplotlib inline
df['Political Party'].value_counts().plot(kind="pie")
```

如果你了解 Python 但不了解 Jupyter，你可能不认识第一行。没关系，因为它不是 Python，而是一个“单元格魔法”，或者说是告诉 Jupyter 应该在网页中嵌入绘图的命令。

我稍微更倾向于柱状图，因为它能让你正确地查看数值差异。在饼图上很难判断是共和党总统更多还是民主党总统更多。这不是问题，同样只需一行代码：

```
df['Political Party'].value_counts().plot(kind="bar")
```

三行代码 = pandas + 电子表格 + 图表

就是这样。通过三行代码（如果我们检查 Jupyter 命令则是四行），我们就可以加载 pandas 库、读取电子表格并绘制图表：

```
import pandas as pd
df = pd.read_excel('http://qrc.depaul.edu/Excel_Files/Presidents.xls')
%matplotlib inline
df['Political Party'].value_counts().plot(kind="pie")
```

老实说，这不是分析师或博士们才能使用的工具。Jupyter 和 pandas 是基础的孩子也能成长的工具。如果你碰巧是一名开发者，你应该花几分钟时间了解一下所有这些工具。纯粹为了乐趣，尝试制作一些关于 College 和 Occupation 列的图表。你会看到一种有趣的未来景象。我未来的计划以及你希望从事的职业。当你继续时，只需额外两行代码：

```
df['College'].value_counts().plot(kind="bar")
df['Occupation'].value_counts().plot(kind="bar")
```

## 第三章：检索、处理和存储数据

检索、处理和存储记录以便以后重用是大多数 Python 应用程序的核心部分。无论你是在实验室进行计算还是构建 Web 应用程序，你都需要以一致的方式保存记录。例如，你可能希望在执行分析后保存结果。或者你可能希望保存在你网站上注册的人员的电子邮件列表。

无论存储数据是否至关重要，每个应用程序都需要不止一种方法。你需要考虑许多因素，例如生成的数据量、数据的独立性、你以后将如何使用它等等。在本文中，我们将开始探索存储数据的各种方法。

### 使用 Numpy 的纯文本文件

在将数据存储到硬盘时，一个常见的选择是使用纯文本文件。让我们从一个基本示例开始，一个给定长度的 numpy 数组。我们可以按以下方式生成这样的数组：

```python
import numpy as np

information = np.linspace(0, 1, 201)
```

这将生成一个包含 201 个值的数组，这些值在 0 和 1 之间均匀分布。这意味着这些值将类似于 0, 0.005, 0.01, ... 如果你想将数据保存到文件中，numpy 允许你使用 `savetxt` 方法非常轻松地完成，如下所示：

```python
np.savetxt('a_data.dat', information)
```

请随意使用任何文本编辑器打开文件 `a_data.dat`。你会看到数组中的值列表。这非常方便，因为该文件可以被任何支持读取文本文件的其他软件读取。到目前为止，这个示例相对简单，因为它只存储一个数组。想象一下，你需要存储两个数组，就像用于制作简单图表的那些数组一样。首先，我们需要创建这两个数组：

```python
x = np.linspace(0, 1, 201)

y = np.random.random(201)
```

你可以通过以下方式非常轻松地保存它们：

```python
np.savetxt('aa_data.dat', [x, y])
```

如果你打开该文件，你会看到它没有两列，而是只有两行非常长的内容。这通常不是问题，但如果你用文字处理器或特殊程序打开它，会使你的文件难以阅读。如果你想将文件保存为两列（或多列），你需要将它们堆叠起来。代码如下：

```python
information = np.column_stack((x, y))

np.savetxt('aa_data.dat', information)
```

再次检查文件，你会看到你有了 x

### 使用 Numpy 存储数据

存储数据最简单的方法是使用 `numpy` 库。`numpy.savetxt` 函数允许你将数据保存到文本文件中。例如，如果你有两个数组 `x` 和 `y`，你可以像这样将它们存储在一个文件中：

```python
import numpy as np

x = np.linspace(0, 1, 201)
y = np.random.random(201)
information = np.column_stack((x, y))
np.savetxt('AB_data.dat', information)
```

这将创建一个名为 `AB_data.dat` 的文件，其中包含两列数字。第一列包含来自 `x` 的值，第二列包含来自 `y` 的值。数字之间用空格分隔。这是一种常见的数据存储格式，很容易被其他程序读取。

然而，这里缺少一些信息。如果有人打开这个文件，他们无法知道每一列代表什么。在这种情况下，最简单的解决方案是添加一个描述每一列的表头：

```python
header = "X-Column, Y-Column"
np.savetxt('AB_data.dat', information, header=header)
```

再次检查文件，你会看到一个解释每一列内容的表头。注意该行的第一个字符是 `#`。这是标准做法，以便轻松识别哪些行是表头而不是数据本身。如果你想包含多行表头，可以这样做：

```python
header = "X-Column, Y-Column\n"
header += "This is a subsequent line"
np.savetxt('AB_data.dat', information, header=header)
```

上面代码中需要注意的重要一点是第一行末尾的 `\n`。这是换行符，与在键盘上按回车键写入文件时相同。这个字符告诉 Python 在将数据写入文件时转到下一行。

### 使用 Numpy 加载已保存的数据

显然，保存到文件只是你想要做的一半。另一半是读取它。幸运的是，使用 numpy 这很容易：

```python
information = np.loadtxt('AB_data.dat')
x = information[:, 0]
y = information[:, 1]
```

注意它会自动忽略表头。使用同一个库（本例中为 numpy）的优势在于，它使得读写循环变得异常简单。如果你试图从一个由其他程序创建且使用不同注释字符的文件中读取数据，你可以轻松修改上面的代码：

```python
information = np.loadtxt('data.dat', comments='@')
```

在上面的例子中，代码将跳过所有以 `@` 符号开头的行。

### 使用 Numpy 保存部分文件

一种常见情况是在数据采集或生成过程中保存到文件。这允许你，例如，监控实验进度，并在程序出错时仍能保存数据。代码与我们之前所做的基本相同，但并非完全一样：

```python
import numpy as np

x = np.linspace(0, 1, 201)
y = np.random.random(201)
header = "X-Column, Y-Column\n"
header += "This is a subsequent line"

f = open('AD_data.dat', 'wb')
np.savetxt(f, [], header=header)

for i in range(201):
    information = np.column_stack((x[i], y[i]))
    np.savetxt(f, information)
f.close()
```

你首先要注意的是，我们使用 `open` 函数显式地打开了文件。这里的第二个参数是我们在末尾包含的 `'wb'`。`w` 代表写入模式，意味着如果文件不存在则会创建它，如果已存在则会被删除并从头开始。第二个字母 `b` 代表二进制模式，这是让 numpy 向文件追加数据所必需的。为了创建表头，我们首先保存一个带有表头的空列表。在 for 循环内，我们将每个值逐行保存到文件中。

使用上面的例子，如果你打开文件，你会看到它和之前一样。但是，如果你在 for 循环中包含一个 `sleep` 语句，然后打开文件，你会看到部分保存的内容。请记住，并非每个操作系统都允许你同时以两种不同的模式打开文件。此外，并非所有文本编辑器都能看到来自外部的文件更改，这意味着除非你重新打开文件，否则你不会看到文件的更改。

### 刷新更改

如果你开始频繁保存部分数据，你会看到，特别是当你的应用程序崩溃时，一些数据点可能会丢失。写入磁盘是由操作系统处理的一个步骤，因此其行为可能因你使用的操作系统和计算机繁忙程度而有很大不同。Python 将写入命令放入队列，这意味着写入本身可能在很久之后才执行。如果你想确保更改被写入，特别是当你知道你的程序可能会引发未处理的异常时，你可以包含 `flush` 命令。就像这样简单：

```python
f = open('AD_data.dat', 'wb')
for i in range(201):
    [...]
    f.flush()
```

这将确保你每次都写入磁盘。Python 通常依赖操作系统的默认设置来处理写入事件的缓冲。然而，当试图突破限制时，重新获得控制权并理解可能产生的影响至关重要。

### With 语句

处理文件时，确保在完成后关闭它。如果不这样做，你可能会得到损坏的数据。在上面的例子中，你可以看到如果 for 循环内部发生错误，`f.close()` 这一行将永远不会被执行。为了避免这类问题，Python 提供了 `with` 语句。你可以像这样使用它：

```python
with open('AE_data.dat', 'wb') as f:
    np.savetxt(f, [], header=header)
    for i in range(201):
        information = np.column_stack((x[i], y[i]))
        np.savetxt(f, information)
        f.flush()
        sleep(0.1)
```

第一行是这里的关键。我们使用 `with` 语句而不是执行 `f=open()`。只要我们在代码块内部，文件就会保持打开状态。当代码块完成时，文件将被关闭，即使代码块内部有异常。`with` 允许你节省大量代码，因为你不必处理异常，也不必在之后关闭文件。起初这可能看起来是一个小的改进，但经验丰富的工程师会广泛使用它。

`with` 语句的细节值得单独写一篇文章，这在未来计划中。目前，记住当你看到它时它的含义即可。

### 更底层的文本文件写入

到目前为止，我们已经了解了如何使用 numpy 保存数据，因为它在许多应用中很流行。然而，它可能并不适合所有应用。Python 有自己写入和读取文件的方式。让我们开始写入文件。这个例子非常简单：

```python
f = open('BA_data.dat', 'w')
f.write('# This is the header')
f.close()
```

或者使用 `with`：

```python
with open('BA_data.dat', 'w') as f:
    f.write('# This is the header')
```

`open` 命令至少需要一个参数，即文件名。第二个参数是文件打开的模式。基本上有三种：`r` 用于读取，不更改；`a` 用于追加或在文件不存在时创建文件；`w` 用于创建新文件，即使文件已存在。如果没有给出模式，则假定为 `r`，如果文件不存在，将引发 `FileNotFoundError` 异常。

既然我们已经将表头写入文件，我们需要向其中写入一些数据。例如，我们可以尝试以下操作：

```python
x = np.linspace(0,1,201)
with open('BB_data.dat', 'w') as f:
    f.write('# This is the header')
    for data in x:
        f.write(data)
```

然而，你会看到一个错误 `TypeError`，因为你试图写入的不是字符串，在本例中是一个 numpy 数字。所以，首先，你需要将任何你想写入的内容转换为字符串。对于数字，这很简单，你只需要替换一行：

```python
f.write(str(data))
```

如果你打开文件，你会看到一些相当奇怪的东西。表头和你数组的所有值都写在同一行，它们之间完全没有分隔。这实际上是预料之中的。既然你使用的是更底层的命令，你对写入文件的内容和方式有更具体的控制。

如果你回忆上一节，你可以使用 `\n` 字符在写入文件后创建新行。你的代码将如下所示：

```python
x = np.linspace(0,1,201)
with open('BB_data.dat', 'w') as f:
    f.write('# This is the header\n')
```

for data in x:
    f.write(str(data)+'\n')

如果你再次打开文档，你会看到所有数据点都整齐地堆叠在一起。你还会注意到，不再所有属性都具有相同的长度。例如，你会发现诸如 0.01、0.005 和 0.17500000000000002 这样的元素。前两个看起来没问题，然而，0.33 这个数字可能看起来有点奇怪。该数字中剩余的数字是由于浮点误差造成的。你可以在 Oracle 网站（更专业）或 Wikipedia（更面向普通大众）上阅读更多相关信息。

### 设计输出格式

将数据写入文件时，最有趣的话题之一是如何格式化它，以便日后易于阅读。在上一节中，我们看到，如果你不在每个值后附加换行符，它们会连续打印在同一行。这使得你的数据几乎难以读回。因为每个数字的长度不同，你无法将该行分解成更小的数据块，等等。

因此，格式化输出对于长期理解你的数据至关重要。Python 提供了多种格式化字符串的方法。我将选择我通常使用的方法，当然你也可以尝试其他选择。让我们先用格式化来调整上面的模型。你可以这样将每个值打印到不同的行：

```python
x = np.linspace(0,1,201)

with open('BC_data.dat', 'w') as f:
    f.write('# This is the header\n')
    for information in x:
        f.write('{}\n'.format(data))
```

如果你运行代码，输出文件将是一样的。当你使用位置参数时，{} 会被数据替换。它等同于我们之前使用的 str(data)。然而，想象一下，如果你想输出所有具有相同字符数的值，你可以将最后一行替换为：

```python
f.write('{:.2f}\n'.format(data) )
```

这将为你提供像 0.00、0.01 等值。你在 {} 中放入的是格式化字符串，它告诉 Python 如何将你的数字转换为字符串。在这种情况下，它告诉 Python 将数字视为具有 2 位小数的定点数。在基本层面上，这看起来非常好，但请注意你正在丢失数据。像 0.005 这样的值被四舍五入为 0.01。因此，你应该清楚你想要达到什么目的，以免丢失重要数据。如果你正在进行精度为 0.1 的实验，你可能不在乎 0.005，但如果情况并非如此，你就丢失了大量数据。

适当的格式化需要一些调整。由于我们希望至少存储三位小数，我们应该将该行更改为：

```python
f.write('{:.3f}\n'.format(data))
```

现在你将小数存储到 0.33 位。格式化字符串值得单独讨论。然而，你可以在这里看到关键选项。如果你处理的是整数，或者更大的浮点数（不是介于 0 和 1 之间），你可能需要确定数字将占用多少空间。例如，你可以尝试：

```python
import numpy as np

x = np.linspace(0,100,201)

with open('BC_data.dat', 'w') as f :
    for data in x:
        f.write('{:4.1f}\n'.format(data))
```

这个指令告诉 Python 每个数字总共应分配 4 个空格，只保留一位小数。由于大多数数字只有 3 个字符（例如 0.5），数字前会有一个空格。之后，10.0 将从最开始的位置开始，小数将整齐对齐。然而，你会看到 100 被移位了一个位置（它占用 5 个空格，而不是 4 个）。

你可以对格式化进行大量调整。你可以将数据左对齐或右对齐，在任一侧添加空格或其他字符，等等。我保证以后会涵盖这个主题。不过，在进一步了解之前，让我们继续将数据保存到文件中。

### 以列形式存储数据

让我们回顾一下之前的模型，我们存储了两列数据。我们可能想做同样的事情，但不使用 numpy 的 savetxt。根据我们对格式化的了解，我们已经可以：

```python
import numpy as np

x = np.linspace(0,100,201)

y = np.random.random(201)

with open('BD_data.dat', 'w') as f :
    for i in range(len(x)):
        f.write('{:4.1f} {:.4f}\n'.format(x[i], y[i]))
```

检查保存的文件，你会看到两列数据，由空格分隔。你可以用多种方式更改写入方式，例如，你可以这样写：

```python
f.write('{:4.1f}\t{:.4f}\n'.format(x[i], y[i]))
```

这将在列之间添加一个制表符，而不是空格。你可以随心所欲地格式化你的文件。但是，你应该小心，并考虑如果出现异常，你将如何恢复数据。

### 读取数据

在我们将数据保存到文件后，能够将其再次读入我们的程序至关重要。第一种方法很奇怪，但它会揭示一个要点。你可以使用 numpy 的 loadtxt 读取用 writemethod 创建的数据：

```python
import numpy as np

information = np.loadtxt('BD_data.dat')
```

编写文本文件的好处之一是它们通常易于从其他程序读取。甚至你的文本编辑器也能识别此类文件中的内容。当然，你也可以不使用 numpy，只使用 Python 的内置方法读取文件。最简单的方法是：

```python
with open('BD_data.dat', 'r') as f:
    information = f.read()
```

然而，如果你检查 information，你会看到它是一个字符串。毕竟，纯文本文件实际上就是字符串。根据你准备文件的方式，将数据转换为数组、列表等可能非常简单。然而，在深入这些细节之前，另一种读取文件的方法是逐行读取：

```python
with open('BD_data.dat', 'r') as f:
    information = f.readline()
    data_2 = f.readline()
```

在这种情况下，information 将包含标题，因为它是文件的第一行，而 data_2 将包含第一行数据。当然，这只会读取文件的前两行。要读取所有行，我们可以这样做：

```python
with open('BD_data.dat', 'r') as f:
    line = f.readline()
    header = []
    information = []
    while line:
        if line.startswith('#'):
            header.append(line)
        else:
            data.append(line)
        line = f.readline()
```

现在你看到事情变得越来越复杂。打开文件后，我们读取第一行，然后进入一个循环，只要文件中还有更多行，该循环就会继续运行。我们创建两个空列表来存储标题和数据。对于每一行，我们检查它是否以 # 开头，这对应于标题（或注释）。我们将其余行添加到 information 中。

如果你查看 information 变量，你会发现它并不直接可用。如果你读取包含两列的模型，你会看到 information 是一个列表，其中每个元素看起来像 " 0.0t0.02994n"。如果我们想重建之前的数据，我们需要反转写入过程。需要注意的关键点是两个值由 \t 分隔，因此我们的代码将如下所示：with open('BD_data.dat', 'r') as f:
    line = f.readline()
    header = []
    x = []
    y = []
    while line:
        if line.startswith('#'):
            header.append(line)
        else:
            information = line.split('\t')
            x.append(float(information[0]))
            y.append(float(information[1]))
        line = f.readline()

开头部分似乎相同，另一方面，我们已经将统计数据分离到了 x 和 y 中。对于这种情况，最大的变化是我们使用了 `break` 方法来分离字符串。由于我们的分段是通过制表符分隔的，我们使用了字符 `\t`。`information` 将包含两个组成部分，即两个分段，我们将每个分段分别连接到 x 和 y。显然，我们不需要字符串，而是需要数字。这就是我们将数据转换为浮点数的原因。

通过上述技巧，你可以看到，即使需要付出大量努力，也有可能提高 numpy 的 `loadtxt` 的效用。上述代码仅在你有两个分段的情况下有效；如果你有一个只包含 1 个分段的文件，或者超过 2 个分段，它就会失败。`loadtxt` 并没有明确要求期望多少个分段，它只是解析内容并自动发现。

然而，你可能并不总是能使用 numpy，或者有时你需要对数据的读取或写入方式有更高级别的控制。

### 向他人学习

开源软件的主要活动原则之一是，你可以自由查看他们的代码，以了解他们的工作并从中学习。在上面的例子中，我们建立了一个非常独特的结构，可以处理两个分段，不多也不少。但是，当我们使用 `loadtxt` 时，我们不需要指定有多少个分段，该方法会自动发现。让我们看看 `loadtxt` 的代码，尝试了解它的工作原理并改进我们自己的代码。

首先你需要注意的是，`loadtxt` 方法（包括注释）有 376 行，这与我们读取两个分段的 10 行方法相比是一个巨大的差异。在第 1054 行，你可以找到 `first_vals = split_line(first_line)`，这会将你带到第 991 行，其中 numpy 定义了如何分割行。你会看到它实际上执行了 `line.split(delimiter)`，而 `delimiter` 可能是 `None`（它来自定义 `loadtxt` 的同一行）。查看该行会带你到优秀的 Python 文档，你可以在那里看到 `split` 的文档。

我们可以做的是搜索包含数据的第一行，使用固定的分隔符分割它，或者我们可以让 Python 通过使用 `None` 来发挥其最佳性能。当我们读取第一行时，我们将知道有多少个分段，并且我们期望其他行具有相同数量的分段。如果情况并非如此，由于数据格式错误，我们应该引发一个异常。请注意，`loadtxt` 还处理将变量解析为正确的数据类型。我们假设我们处理的是浮点数，并且我们使用了 `float(data[0])`，如果我们尝试加载字符串，这将会失败。

以灵活的方式加载数据，例如 numpy 所做的，通常很复杂。查看他人编写的代码的好处是，你可以从经验丰富的工程师那里学到很多东西，你可以看到他们预见到了你可能从未考虑过的问题。你也应该采用同样的方法，而不是依赖于在相同的计算机上使用 numpy。当你认为你正在做某件已经被解决的事情时，尝试利用那个经验。阅读代码是学习的绝佳资源。

### 保存非数字数据

到目前为止，我们一直在处理数字，这就是使用 numpy 提供如此主要优势的原因。然而，许多应用程序需要处理各种数据。让我们从最简单的开始：存储字符串。有一个众所周知的数据集供人们学习 AI，称为鸢尾花数据集。它包含对三种不同类型花朵的几个参数的观察。

我不会在这里复制数据集，但我将仅将其作为灵感。想象一下，你标记了一些目标事实，每个事实都评估三种选择中的一种特定花朵。然而，并非所有观察都是真实的，有些被标记为假的。我们可以非常轻松地创建一个文件，使用一些随机数据：

```python
import random

observations = ['Real', 'Fake']

flowers = ['Iris setosa', 'Iris virginica', 'Iris versicolor']

with open('DA_data.dat', 'w') as f:

    for _ in range(20):

        observation = random.choice(observations)

        bloom = random.choice(flowers)

        f.write('{} {}\n'.format(observation, bloom))
```

有两种类型的观察，有三种不同类型的花朵。你选择一种随机类型的观察和一种随机的花朵，并将其写入文件。显然，我们不必将自己限制在字符串数据上。我们也可以保存数值。原始数据集包含 4 个数值：花萼和花瓣的大小和宽度。我们可以通过更改内容来添加一些假数据：

```python
import random

observations = ['Real', 'Fake']

flowers = ['Iris setosa', 'Iris virginica', 'Iris versicolor']

with open('DB_data.dat', 'w') as f:

    for _ in range(20):

        observation = random.choice(observations)

        blossom = random.choice(flowers)

        sepal_width = random.random()

        sepal_length = random.random()

        petal_width = random.random()

        petal_length = random.random()

        f.write('{} {} {:.3f} {:.3f} {:.3f} {:.3f}\n'.format(

            observation,

            blossom,

            sepal_length,

            sepal_width,

            petal_length,

            petal_width))
```

如果你查看该文件，你会看到你拥有与之前类似的数据，另外还有 4 个数字字段。可能，你已经看到了该方法的局限性。但是，让我们更详细地看看它。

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

你会看到我们正在分割空格，这在上面的例子中被认为是一个好主意。但是，如果你查看数据，你会看到花朵的名称被分割了，我们最终得到了 6 个元素的行，而不是预期的 5 个。这是一个主要的例子，因为每个字段恰好有一个空格，因此我们可以将属于名称的两个部分合并。

更复杂的数据，例如句子，将需要更仔细的处理。在一个句子中，你将有可变数量的空格，因此你将很难弄清楚哪些元素属于哪个数据部分。当你保存文件时，你可以用逗号替换空格，这将有效，前提是你要保存的数据中没有逗号。

如果你用逗号分隔数据，你将拥有一个通常称为逗号分隔值或 csv 的文件。你可以在 Github 上查看我创建的文件的输出。这类文件可以被文本读取器以及数字程序（如 Excel、Libre Office、Matlab 等）解释。你甚至可以注意到，如果你在 Github 上查看该文件，它看起来格式良好。有一些标准，你可以尝试模仿它们。

显然，如果你的数据包含逗号，文件将被破坏。你的文件的完整性将没问题，但很难确定如何在没有错误的情况下再次读取它。存储数据是为了让你可以读回，如果过程中存在特殊情况，你将不确定你的数据意味着什么。你不必使用逗号，也不必使用单个字符。例如，你可以用点和逗号分隔数据。

当你存储数据时，你需要考虑存储的过程，但也要考虑以明确的方式理解它的时间。如果你只存储数字数据，选择一个字符作为分隔符可能看起来是个好主意。使用逗号可能看起来是正确的，直到你发现在某些国家，逗号分隔数字的小数部分。

上周我们已经了解了如何将数据保存到简单的文本文件中，这些文件可以由任何编辑器或特殊程序读取。我们还发现，如果你用逗号分隔数据，你的文件将遵循一个标准，因此它将与其他应用程序（如电子表格）兼容。这种方法的一个主要限制是，如果数据本身包含逗号，你的文件可能不再清晰。

在这里，我们将讨论信息的编码。这将让我们明白，为什么你用Python保存的内容可以用普通的文字处理器或网络浏览器来查看。我们还将看到，如果以合适有效的方式编码数据，你可以在磁盘上节省空间。最终，你将对保存纯文本文件和二进制数据之间的区别有一个实际的认识。

保存文本文件到底意味着什么

上周你已经看到了多种保存文本文件的方法。其中一个最显著的特点是，这些文件可以用任何必要的文本工具打开，你不需要Python来读取它们。这已经应该表明，存在一种基本属性，允许程序相互共享文件。

正如你可能已经听说过的，计算机不认识字母或颜色，它们只认识1和0。这意味着应该有一种方法将这种数据形式解码为字母（或数字，或颜色）。将一种表示形式转换为另一种表示形式的方法称为编码。你很可能已经听说过ASCII或Unicode。这些是规定如何将字节流（例如1和0）解码为你现在在屏幕上看到的字母的格式。

ASCII代表美国信息交换标准代码。它是一种精确的将字节转换为字符以及反向转换的最佳方式。如果你查看ASCII表，你会看到它规定了如何将从0到127的数字转换为字符。128个选择并非随意选择，它是7位或7个1和0的序列所能产生的所有组合。你还可以看到扩展的ASCII表，它增加了所有多达255个（例如8位）的字符。

我们应该做一个快速测试。我们可以创建一个0到255（8位）范围内的整数数组，并将其保存到文件中，然后比较该文件的大小与数组的大小。代码将如下所示：

```
import sys

import numpy as np

x = np.linspace(0, 255, 256, dtype=np.uint8)

with open('AA_data.dat', 'w') as f:

for records in x:

f.write(str(data)+'\n')
```

数组的每个元素长度为8位（或1字节）。我们存储了256个元素，因此我们预计文件大小应为256字节。但是，如果你测试它，你会看到它比这更大：大约914字节。这个差异不小，那么它来自哪里？

我们存储了256个元素，但文件中有更多数字。10个元素是1位数长，90个是2位数，156个是3位数长。总共有658个数字，加上256个换行符。如果你把它们加起来，你正好得到914。这意味着每个字符正好占用1字节或8位。如果你在Windows上，还有一个额外的考虑，因为换行符被替换为两个字符，因此你需要添加512个字符而不是256个。

当你想写一个1时，它占用1字节。但是，当你存储一个10时，它将占用2字节。你需要记住，在8位整数部分的空间中，它们两者占用相同的内存量。通过这个简单的例子，你开始看到在保存数据时需要考虑许多小细节。

### 文本数据的各种编码

你可能在前面的部分已经说过，ASCII仅限于一组有限的字符。如果你需要编写特定语言的字符，例如西班牙语的ñ，你必须依赖不同的规则。这导致了大量超过几种的编码，它们之间的兼容性很小。如果你是Notepad++的用户，你可以在菜单上看到你可以为文件选择编码。

当你打开一个文本文件时，程序需要将字节解码为字符，主要是通过查找表。如果你更改该表，你就更改了输出。如果你使用文本工具，例如Notepad++，你会看到你可以确定文件的编码。在菜单上选择编码，然后字符集，你会发现很多选项。如果你尝试它，你会看到输出可能会改变，特别是如果有来自不同语言的特殊字符。

问题在网站拥有来自不同国家的用户希望使用不同的字符集时变得尤为严重。这就是为什么出现了一个称为Unicode的通用标准。Unicode包含并扩展了ASCII表，最多支持32位字符，这是数十亿种不同的选择。Unicode包含大量来自现代和古代语言的符号，以及你现在已经熟悉的所有表情符号。

如果你想在保存文件时指定所使用的编码，你可以执行以下操作：

```
import codecs

data_to_save = 'Information to Save'
with codecs.open('AB_unicode.dat', 'w', 'utf-8') as f:
    f.write(data_to_save)
```

在上面的代码中，重要的一行是写着utf-8的那一行。Unicode有多种实现，每种实现使用不同的位数。你可以选择8、16和32。你也可以将编码更改为ASCII。作为一个练习，考虑一下当你保存数据时需要多少空间。用文本工具打开正在保存的文件，看看你是否能看到消息。

### 保存Numpy数组

上周我们已经看到，可以将numpy数组保存到任何编辑器都可以读取的文本文件中。这意味着数据将被转换为ASCII（或Unicode），然后存储在文件中。根据你存储的数字位数，很容易确定它将占用多少空间。Numpy还提供了另一种以二进制格式存储数据的方法。

我们之前做的是将数组转换为字符表示，这将使我们能够在屏幕上读回它。但是，有时我们可能不想读回，我们只是希望我们的程序能够加载数据回来。因此，我们应该直接将字节保存到磁盘，而不是它们的字符串表示。

我们首先创建一个数组，然后将其分别保存为numpy二进制和ASCII，以便比较它们：

```
import numpy as np

a = np.linspace(0, 1000, 1024, dtype=np.uint8)

np.save('AC_binay', a)

with open('AC_ascii.dat', 'w') as f:

for l in a:

f.write(str(i)+'\n')
```

你将得到两个不同的文件，一个名为'AC_binary.npy'，另一个名为'AC_ascii.dat'。后者可以用任何文本工具打开，而前者将给你一个看起来很普通的文件。如果你比较大小，你会看到二进制文件比ASCII文件占用更少的内存。

首先，你需要注意到上面代码中的一些奇怪之处。我们指定数组的类型为np.uint8，这意味着我们使用8位整数。使用8位，你可以达到2^8-1，即255。此外，由于我们正在创建一个0到1000之间具有1024个元素的线性空间，每个元素都将被舍入。但是，这个讨论是为了让你开始思考一些数据类型以及它们的含义。如果你检查ASCII文件，你会看到数字增加到255，然后它们从零重新开始。

因此，我们有1024个数字，每个占用8位，或者等效地1字节。因此，数组将占用1KB（1千字节），但我们保存的文件比这更大（大约1.12KB）。你可以计算ASCII文件的大小，看看你是否能预测它的大小。让我们改为创建一个由1组成的数组的文件：

```
import numpy as np

a = np.ones((1024), dtype=np.uint8)

np.save('AD_binay', a)

with open('AD_ascii.dat', 'w') as f:

for l in a:
```

需要注意的主要一点是，ASCII记录在现代比上面模型中的要小。你为每个因子节省了两个字符（数字1和换行符），而之前每行最多可能有四个字符。然而，numpy并行记录的大小完全相同。如果你运行上面的代码，但将显示类型指定为`np.uint16`，会发生什么？

你会看到ASCII文档仍然占用相同的空间，精确地说是2KB（或在Windows上是3KB）。然而，numpy二进制代理占用的空间更大，精确地说多了1KB。数组本身占用2KB内存，还有额外的0.12KB，与之前完全一样。这已经给了我们一个线索，说明正在发生什么，不过你可以继续测试。将类型更改为`np.uint32`，你会看到ASCII数据仍然是相同的大小，而二进制文件比之前多占用了2KB。再次，你节省了4KB到一个占用4.12KB的文件。

numpy节省的那些额外的0.12KB与我们在上一篇文章中创建的头部成比例。二进制记录还需要保存位置信息以便被翻译。你还需要看到，你存储的不仅仅是“一个”数字，你还存储了它的数据类型。下次你检查那个文档时，你会有一个8位、16位或32位的变量。而ASCII记录则没有这些信息。

通过这些模型，它甚至可能看起来保存ASCII文档比保存二进制记录更出色。我们需要识别当你的数组中有除1以外的东西时会发生什么：

```python
import numpy as np

a = np.linspace(0,65535,65536, dtype=np.uint16)

np.save('AE_binay', a)
```

```python
with open('AE_ascii.dat', 'w') as f:

    for l in a:

        f.write(str(i)+'\n')
```

分析两个文档的大小，并尝试理解为什么它们如此不同。

### Pickle简介

到目前为止，我们讨论了如何将字符串或numpy数组保存到文档。然而，Python允许你表示多种类型的数据结构，例如列表、字典、自定义对象等。你可以考虑如何将一个列表转换为一系列字符串，并使用相反的操作来恢复变量。这就是我们在编写熟悉的程序到简单文本文件时所实现的。

然而，这是笨拙的，因为它完全容易受到小变化的影响。例如，保存一个数字列表与保存一个混合数字和字符串的列表并不总是相同的。幸运的是，Python附带了一个包，允许我们保存几乎任何我们想要的东西，称为Pickle。让我们先在现实生活中学习它，然后看看它是如何工作的。

想象你有一个混合了一些数字和一些字符串的列表，你想将它们保存到一个文档，你可以执行以下操作：

```python
import pickle

information = [1, 1.2, 'a', 'b']

with open('AF_custom.dat', 'wb') as f:

    pickle.dump(data, f)
```

如果你尝试用文本编辑器打开文档AF_custom.dat，你会看到一堆奇怪的字符。注意我们以`wb`模式打开文档，这意味着我们像以前一样写入，但文档是以二进制格式打开的。这是允许Python将字节流写入记录的功能。

如果你想将数据加载回Python，你可以执行以下操作：

```python
with open('AF_custom.dat', 'rb') as f:
    new_data = pickle.load(f)
    print(new_data)
```

再次注意，我们使用了`rb`而不是仅仅`r`来打开记录。然后你将f的内容加载到一个名为`new_data`的变量中。

Pickle将一个对象，在上面的模型中是一个列表，转换为一系列字节。这个过程称为序列化。负责序列化数据的算法是Python特有的，因此它并不总是与其他编程语言开箱即用。在Python中，序列化一个对象被称为pickling，当你反序列化时被称为unpickling。

### Pickling numpy数组

你可以使用Pickle来保存各种类型的变量。例如，你可以用它来存储一个numpy数组。让我们看看当你使用默认的numpy保存方法和Pickle时会发生什么：

```python
import numpy as np
import pickle

information = np.linspace(0, 1023, 1000, dtype=np.uint8)
np.save('AG_numpy', information)
```

```python
with open('AG_pickle.dat', 'wb') as f:

    pickle.dump(data, f)
```

像之前的模型一样，numpy文档将精确占用1128字节。1000字节用于记录本身，128字节用于额外信息。pickle记录将占用1159字节，考虑到它是一个通用系统而不是numpy特有的，这并不算糟糕。

要读取记录，你执行与之前完全相同的操作：

```python
with open('AG_pickle.dat', 'rb') as f:

    new_data = pickle.load(f)

    print(new_data)
```

如果你测试数据，你会看到它完全是一个numpy数组。如果你在未安装numpy的地方运行代码，你会看到以下错误：

```
Traceback (latest call last):

  File "AG_pickle_numpy.py", line 14, in
    new_data = pickle.load(f)

ModuleNotFoundError: No module named 'numpy'
```

因此，你已经看到pickle在引擎盖下做了很多事情，比如尝试导入numpy。

### Pickling函数

为了向你展示Pickle确实灵活，你将看到如何存储函数。可能你已经听说Python中的一切都是对象，而Pickle确实是序列化对象的一种方法。因此，它实际上并不重要你存储的是什么。对于一个函数，你会有类似这样的东西：

```python
def my_function(var):
    new_str = '='*len(var)
    print(new_str+'\n'+var+'\n'+new_str)

my_function('Testing')
```

这是一个函数的简单例子。它用等号包围内容。存储这个函数与存储任何其他对象完全相同：

```python
import pickle

with open('AH_pickle_function.dat', 'wb') as f:
    pickle.dump(my_function, f)
```

并且，要加载它并使用它，你会这样做：

```python
with open('AH_pickle_function.dat', 'rb') as f:
    new_function = pickle.load(f)

new_function('New Test' )
```

### Pickle的限制

为了让Pickle工作，你需要有你正在pickling的对象的定义。在上面的模型中，你已经看到你需要numpy来unpickle一个数组。然而，如果你尝试从与创建它不同的文件unpickle你的函数，你会得到以下错误：

```
Traceback (latest call last):

  File "", line 2, in
AttributeError: Can't get nice 'my_function' on
```

如果你需要在另一个文件中unpickle一个函数（很可能就是这种情况），你可以执行以下操作：

```python
import pickle

from AH_pickle_function import my_function

with open('AH_pickle_function.dat', 'rb') as f:
    new_function = pickle.load(f )
```

现在，显然，你可以检查这有什么用。如果你导入了`my_function`，你不需要加载腌制的文件。这是真的。存储一个函数或一个类没有意义，因为无论如何你都已经定义了它。最大的区别在于你需要存储一个类的实例的情况。让我们定义一个类来存储它被实例化的时间：

```python
import pickle

from time import time

from datetime import datetime

class MyClass:
    def __init__(self):
```

self.init_time = time()
def __str__(self):
    dt = datetime.fromtimestamp(self.init_time)
    return 'MyClass made at {:%H:%M on %m-%d-%Y}'.format(dt)
my_class = MyClass()
print(my_class)
with open('AI_pickle_object.dat', 'wb') as f:
    pickle.dump(my_class, f)

如果你这样做，你将得到一个存储了其创建时间的对象，并且如果你打印该对象，你会看到格式美观的日期。同时请注意，你保存的是 `my_class` 而不是 `MyClass` 到 pickle 文件中。这意味着你保存的是类的一个实例，包含了你定义的属性。

在后续的文件中，你可能想要加载你保存的内容。你需要导入 `MyClass` 类，否则对象本身将是你保存的内容：

```python
import pickle
from AI_pickle_object import MyClass
with open('AI_pickle_object.dat', 'rb') as f:
    new_class = pickle.load(f)
print(new_class)
```

注意，我们不再导入 `time` 或 `datetime`，只导入了 pickle 用于加载对象以及类本身。当你需要保存对象的精确状态以便后续处理时，Pickle 是一个非常棒的工具。

### Pickle 的危险性

如果你四处查看，会发现许多人警告说 Pickle 并不总是安全的。主要原因是当你反序列化时，可能会在机器上执行任意代码。如果你是文件的唯一使用者，或者你真的信任给你文件的人，那就不会有问题。然而，如果你正在构建一个在线服务，反序列化任意用户发送的数据可能会带来严重后果。

当 Pickle 运行时，它会在类型上寻找一个名为 `__reduce__` 的特殊方法，该方法描述了对象如何被序列化和反序列化。无需深入细节，你可以指定一个在反序列化时执行的可调用对象。在上面的模型中，你可以向 `MyClass` 添加额外的方法：

```python
class MyClass:
    def __init__(self):
        self.init_time = time()
    def __str__(self):
        dt = datetime.fromtimestamp(self.init_time)
        return 'MyClass made at {:%H:%M:%S on %m-%d-%Y}'.format(dt)
    def __reduce__(self):
        return (os.system, ('ls',) )
```

再次运行代码以保存 pickle 文件。如果你运行加载 pickle 对象的文件，你会看到运行脚本的目录中的所有内容都被显示出来。Windows 用户可能也看不到它发生，因为根据你使用的是 PowerShell 还是 CMD，`ls` 命令可能未定义。

这是一个非常简单的模型。除了 `ls`，你还可以删除文件、与外部攻击者建立连接、将所有文件发送到服务器等等。你可以看到，如果你允许他人在你的计算机上执行命令，从长远来看，坏事终将发生。

对于绝大多数最终用户来说，Pickle 的安全风险极低。最重要的问题是信任你的 pickle 文件的来源。如果是你自己、朋友等，那么你应该没问题。如果你的 pickle 文件来源不可靠，你应该意识到其中的危险。

你可能会问为什么 Python 会开放这个安全风险。一个很好的答案是，通过能够指定如何反序列化对象，你可以更高效地存储数据。其理念是你可以定义如何重新创建一个对象，而不仅仅是它包含的所有数据。以 numpy 数组为例，想象你定义了一个 1024x1024 元素的矩阵，全部为 1（或 0）。你可以存储每个值，这将占用大量内存，或者你可以只告诉 Python 运行 numpy 并创建矩阵，这不会占用太多空间（只是一行代码）。

拥有控制权总是更好。如果你想确保不会发生任何坏事，你需要找到不同的数据序列化方法。

**注意**

如果你像上面的示例一样使用 Pickle，你应该考虑将 pickle 替换为 `cPickle`，这是一个类似的算法，但直接用 C 编写，运行速度快得多。

### 使用 JSON 进行序列化

序列化背后的主要思想是将对象转换为其他东西，以便可以“轻松”存储或传输。Pickle 是一个特别有用的途径，但在安全性方面存在某些限制。此外，Pickle 的结果不是人类可读的，因此更难检查文件的内容。

JavaScript Object Notation，简称 JSON，已成为与 Web 服务交换数据的标准。它是一种定义最佳字符串格式化方式的标准，这些字符串稍后可以转换为变量。让我们首先看一个使用字典的简单模型：

```python
import json

data = {
    'first': [0, 1, 2, 3],
    'second': 'An example string'
}

with open('AK_json.dat', 'w') as f:
    json.dump(data, f)
```

如果你打开文件，你会看到结果是一个文本文件，可以很容易地用文字处理器读取。此外，你只需查看文件内容就可以快速识别数据是什么。你还可以定义更复杂的数据结构，例如列表和字典的混合等。要读回 json 文件，你可以这样做：

```python
with open('AK_json.dat', 'r') as f:
    new_data = json.load(f)
```

JSON 非常方便，因为它可以格式化数据，以便与其他编程语言共享、通过网络传输，并且在保存到文件时易于检查。但是，如果你尝试保存类的实例，你会得到这样的错误：

`TypeError: Object of type 'MyClass' is not JSON serializable`

JSON 也无法直接与 numpy 数组配合使用。

### 结合 JSON 和 Pickle

正如你所看到的，JSON 是一种将文本写入文件的方法，其格式使得数据易于加载回并转换为列表、字典等。另一方面，Pickle 将对象转换为字节。将两者结合，将字节写入文本文件是一个很好的主意。结合纯文本和字节可能是一个聪明的想法，如果你可能想通过肉眼检查文件的部分内容，同时保留保存复杂结构的可能性。

我们追求的并不复杂。我们想要一种将字节转换为 ASCII 字符串的方法。如果你记得本文开头的讨论，有一个名为 ASCII 的标准可以将字节转换为你可读的字符。当互联网开始兴起时，人们需要超越简单的单词。因此，出现了另一个标准，你可以将字节转换为字符。这被称为 Base64，被大多数编程语言支持，而不仅仅是 Python。

例如，我们将生成一个 numpy 数组，对其进行 pickle，然后创建一个包含该数组和当前时间的字典。代码如下：

```python
import pickle
import json
```

import numpy as np
import time
import base64
np_array = np.ones((1000, 2), dtype=np.uint8)
array_bytes = pickle.dumps(np_array)
information = {
    'cluster': base64.b64encode(array_bytes).decode('ascii'),
    'time': time.time(),
}
with open('AL_json_numpy.dat', 'w') as f:
    json.dump(data, f)

注意

在上面的模型中，我们使用 `pickle.dumps` 作为 `pickle.dump` 的替代方案，它返回记录，而不是将其组合到文档中。

你可以随意查看该记录。你会看到你可以读取其中的几个部分，比如短语 'exhibit' 和它被创建的时间。然而，集群本身是一组没有意义的字符。如果你需要将记录加载回来，你必须以相反的顺序重复该功能：

import pickle
import base64
import json
with open('AL_json_numpy.dat', 'r') as f:
    information = json.load(f)

    array_bytes = base64.b64decode(data['array'])

    np_array = pickle.loads(array_bytes)

    print(data['time'])

    print(np_array)

    print(type(np_array))

第一步是打开文件并研究它。然后，你抓取 base64 编码的 pickle 并解码它。输出直接是加盐的集群，你继续对其进行 unpickle。你可以打印特征并看到你已经有效地恢复了 numpy 展示。

现在，你可能会问自己两个问题。为什么要费心通过 json 进行 pickle、编码和序列化，而不是直接 pickle 数据短语引用。此外，为什么我们先处理展示，然后用 base sixty four 编码，而不是直接写入 pickle 的输出。

首先，如果你用特殊的项目查看你的数据，那么避免麻烦是合理的。拥有可以有效读取的额外数据的文档有助于快速选择它是否是你需要读取的文件。例如，你可以用文字处理器打开文档，看到日期不是你感兴趣的，然后继续。

第二个问题实际上更深入。请记住，当你保存到纯文本文件时，你正在等待特定的编码。如今最广泛识别的是 utf-8。这极大地限制了你将字节写入磁盘的方式，因为你只能使用有限的字符集。Base64 仅使用允许的字符。

然而，你需要记住 base64 是很久以前为了在设备之间传输数据而创建的。这使得 base64 比它可能的情况更慢且内存效率更低。如今，由于 Unicode，你不需要被 ascii 细节所限制。然而，如果你想让你的代码在多个系统中兼容，遵循时尚是一个好习惯。

### 其他序列化选项

我们已经了解了如何使用 Pickle 和 JSON 序列化对象，尽管它们并非唯一的选择。毫无疑问它们是最流行的，但你可能还会面临打开由不同项目创建的文件的挑战。例如，LabView 经常使用 XML 而不是 JSON 来存储信息。

虽然 JSON 可以有效地转换为 python 变量，但 XML 更加复杂。通常，XML 文档来自外部来源，例如网站或其他程序。要加载这些文件中的数据，你需要依赖 ElementTree。查看链接以获取可靠的文档来了解它的工作原理。

另一个选择是 YAML。它是一种简单的标记语言，例如 Python，使用区域来分隔内容块。YAML 的优点是它很容易输入。例如，想象你正在使用文本数据作为程序的输入。当你处理选择时，文档将被有效地解析。YAML 文件如下所示：

information:
  creation_date: 2018-08-08
  values: [1, 2, 3, 4]

要读取文件，你需要安装一个名为 PyYAML 的包，实际上使用 pip：

pip install pyyaml

而读取的内容如下所示：

import yaml
with open('AM_example.yml', 'r') as f:
    information = yaml.load(f)
print(data)

你也可以编写 yaml 文件：

import yaml
from time import time
information = {
    'values': [1, 2, 3, 4, 5],
    'creation_date': time(),
}
with open('AM_data.yml', 'w') as f:
    yaml.dump(data, f)

讨论 YAML 超出了本文的范围，但你可以在网上找到大量信息。YAML 仍然不是一个标准，但它正在获得动力。用 YAML 编写配置文件感觉非常自然。与 XML 相比，它需要的编写量要少得多，而且看起来更有条理，至少对我来说比 JSON 更有条理。

使用数据库来存储数据可能听起来比实际情况复杂得多。在本文中，我们将介绍如何使用数据库来存储各种类型的数据。我们将简要回顾如何搜索特定参数以及如何准确获取所需内容。

在之前的文章中，我们已经了解了如何将数据保存到纯文本文件中，这实际上是我们序列化对象的一种独特方法。在接下来的发布中，我们已经了解了如何使用 Python 的内置工具将复杂文章序列化为二进制文件。在本文中，我们将研究另一个非常宝贵的模块，称为 SQLite，它将使我们能够在数据库中存储记录。

### 数据库

你可能在网站方面听说过数据库。它是存储你的用户名、电子邮件和密码的地方。它是管理部门保存关于你的所有信息的地方。然而，数据库也可以用于较小规模的项目，例如用于控制搜索中心设备的程序或用于数据分析。

数据库的最简单形式可以被认为是一个带有列和行的桌面。如果你曾经使用过电子表格，它看起来完全一样。Pandas 的 Data Frames 具有类似的组织。带有每个区域标题的表和每行不同的条目。这实际上要求你以有序的方式存储数据。

与数据库合作是一项困难的任务，因为它通常包括掌握另一种脚本语言以存储和恢复数据。在本教程中，你将熟悉其中一种称为 SQL 的语言的基础知识。仅凭基础知识，你就可以完成很多工作。

需要提出的重要一点是，通常你需要安装更多软件才能使用数据库。如果你曾经考虑过 MySQL 或 Postgres，你可能知道这些是需要整个研讨会的大型库。然而，Python 打包了 SQLite，这是一个非常简单、单文件数据库。运行此处的示例不需要额外的软件。

### 创建表

让我们快速开始使用 SQLite。使用数据库需要做的第一件事是创建数据库本身。对于 SQLite，这将是一个文件。它就像这样简单：

import sqlite3

conn = sqlite3.connect('AA_db.sqlite')

conn.close()

当你使用 associate 时，SQLite 将尝试打开你指定的文件，如果它不存在，它将创建一个新文件。当你拥有数据库时，你需要在其中创建一个表。这就是我之前提到的 SQL 语言变得至关重要的地方。我们需要接受你想创建一个存储两个变量的表，一个检查的描述和执行它的人的标题。你会做以下操作：

import sqlite3

conn = sqlite3.connect('AA_db.sqlite')

cur = conn.cursor()

cur.execute('CREATE TABLE examinations (name VARCHAR, depiction VARCHAR)')

conn.commit()

conn.close()

打开（或创建）数据库后，我们需要创建一个游标。游标将允许你执行 SQL 代码。要创建一个表，我们需要使用以下命令：

CREATE TABLE checks (name VARCHAR, portrayal VARCHAR)

这非常有启发性：你正在创建一个名为`investigations`的表，它包含两个部分：`name`和`portrayal`。这两个部分都是`VARCHAR`类型。现在不必对此过于纠结。`post`路径将更改保存到数据库中，然后你关闭连接。恭喜，你已经创建了你的第一个表！

目前的问题是，你还没有对已创建的内容进行任何输入。例如，如果你使用PyCharm，它内置了SQLite实现。因此，你可以直接点击文件，几乎可以立即查看数据库的内容。你也可以尝试使用像SQLite程序这样的工具来查看文件。还有一个Firefox插件。

### 向数据库添加数据

既然你有了一个数据库，这是一个将一些数据存储到其中的好机会。所有示例都从创建连接和游标开始，我们从现在起将忽略这一点，但你应该将其包含在你的代码中。向数据库添加数据也涉及使用SQL。你应该执行以下操作：

```
cur.execute('INSERT INTO investigations (name, portrayal) values ("Aquiles", "My examination description")')
conn.commit()
```

你可以根据需要多次运行此命令，如果你使用外部工具检查数据库，你会看到你不断向表中添加行。如上所示，如果你使用变量而不是纯文本，SQL代码可能会引发问题。

想象一下，你尝试保存一个包含字符`"`的字符串。SQL会认为你变量中的`"`只是关闭了引号，并会返回一个错误。更糟糕的是，如果这是一个由其他人构建的变量，这可能会导致所谓的SQL注入。同样，就像Pickle可以被用来运行任意代码一样，SQL也可能被欺骗执行不良操作。很快你几乎肯定会理解XKCD的SQL注入笑话。

向表中添加新条目的正确方法是：

```
cur.execute('INSERT INTO tests (name, portrayal) VALUES (?, ?)',
('Another User', 'Another Experiment, however making use of " other characters"'))
conn.commit()
```

假设数据库的访问权限仅限于你，例如你不会从公共来源获取变量，那么你不必过于担心安全问题。尽管如此，了解这一点很重要。

### 检索数据

既然你已经在数据库中存储了一些记录，我们应该能够检索它。你可以执行以下操作：

```
cur.execute('SELECT * FROM investigations')
information = cur.fetchall()
```

第一行是请求`investigations`表中的所有列。这就是`*`的含义。第二行只是获取值。我们使用了`fetchall()`，但你也可以使用`fetchone()`来只获取一个元素。

到目前为止，没有什么特别独特的地方。想象一下，你只想获取某个特定用户被添加的条目。你可以执行以下操作：

```
cur.execute('SELECT * FROM examinations WHERE name="Aquiles"')
data_3 = cur.fetchall()
```

### 注意

SQL对其指令并不总是区分大小写。`SELECT`、`select`或`Select`含义相同。但是，如果你将`Aquiles`改为`aquiles`，结果将会不同。

显然，也可能出现没有条目匹配你的标准，因此结果将是一个空列表。再次记住，我们正在寻找的`Aquiles`可能是一个变量，如果你有特殊字符，你同样会面临SQL错误。

现在，有两个问题可能已经浮现在你的脑海中。一方面，没有办法引用数据库中的特定条目。两个内容相同的条目是无法区分的。

另一方面，这更多是一个功能需求。想象一下，你想保存更多关于用户的信息，而不仅仅是名字。向`tests`数据库添加额外的列没有意义，因为我们会重复大量数据。理想情况下，我们会创建一个新表，专门用来记录用户及其信息。

### 添加主键

如果你曾经使用过任何电子表格软件甚至Pandas DataFrame，你可能已经注意到每一行都与一个数字相关联。这很方便，因为一旦你发现大数据在第N行，你只需记住那个数字并直接检索数据。

我们创建的表缺少这种编号，也称为主键。添加另一个字段通常不是问题，但由于我们处理的是主键，SQLite不允许我们一步完成。我们应该创建另一个表，复制前一个表的内容，等等。由于我们只有测试数据，我们可以从头开始。

首先，我们将从数据库中删除该表，丢失其所有内容。然后我们将创建一个新表，包含其主键，并向其中添加一些内容。我们可以用一个很长的SQL命令来完成所有这些，而不是运行多个`cur.execute()`。为此，我们使用Python的三引号表示法：

```
sql_command = """
DROP TABLE IF EXISTS tests;

CREATE TABLE analyses (
id INTEGER,
name VARCHAR,
depiction VARCHAR,
PRIMARY KEY (id));

INSERT INTO examinations (name, portrayal) values ("Aquiles", "My trial depiction");

INSERT INTO examinations (name, portrayal) values ("Aquiles 2", "My trial depiction 2");
"""

cur.executescript(sql_command)
conn.commit()
```

这里的主要部分是SQL命令。首先，如果表存在，我们删除它。如果它不存在，它将抛出一个错误，其余代码将不会执行。然后，我们创建另一个表，包含一个名为`id`的新字段，类型为整数。在最后，我们将`id`定义为表的主键。最后，我们向表中添加两个条目。

如果再次运行检索代码，你会看到每个条目都有一个唯一的数字来标识它。如果我们想获取第一个（或第二个等）条目，我们只需执行以下操作：

```
cur.execute('SELECT * FROM trials WHERE id=1')
information = cur.fetchone()
```

注意，我们使用`fetchone`而不是`fetchall`，因为我们知道结果应该只有一个条目。检查一下，如果你使用两种方式从数据库获取数据，会有什么不同。

添加主键对于减少检索所需数据的时间至关重要。不仅因为它允许你引用特定条目，还因为数据库的工作方式，通过键来寻址记录要快得多。

### 字段的默认值

到目前为止，我们只使用了两种类型的变量：`VARCHAR`和`INTEGER`。`varchar`用于进行实验的人员的名称及其描述，而整数仅用于`id`编号。然而，我们可以构建更复杂的表。例如，我们可以指定类型以及长度的限制。我们还可以指定默认值，从而简化向表中存储新条目的操作。这样做的好处之一是我们的数据将保持一致。

想象一下，你还想存储运行检查的日期，你应该包含一个额外的字段，每次创建新测试时，你也包含一个带有日期的字段，或者你告诉数据库自动包含日期。在创建表时，你应该执行以下操作：

```
DROP TABLE IF EXISTS tests;
CREATE TABLE checks (
```

### SQLite 数据类型

与其他数据库管理系统（如 MySQL 或 Postgres）相比，SQLite 在数据类型和长度方面具有独特的灵活性。SQLite 仅定义了 4 种字段类型：

- NULL。该值为 NULL 值。
- INTEGER。该值为有符号整数，根据数值大小存储在 1、2、3、4、6 或 8 个字节中。
- REAL。该值为浮点数值，存储为 8 字节 IEEE 浮点数。
- TEXT。该值为文本字符串，使用数据库编码（UTF-8、UTF-16BE 或 UTF-16LE）存储。
- BLOB。该值为数据块，完全按照输入时的原始形式存储。

随后，SQLite 定义了所谓的“类型亲和性”，它决定了列中应存储的数据类型。这对于保持与其他数据库源的兼容性非常有价值，但如果你正在学习针对其他类型数据库的教程，可能会带来一些困扰。我们之前使用的类型 `VARCHAR` 并非预定义的数据类型，但它通过类型亲和性得到支持，将被作为 TEXT 字段处理。

如果你是数据库新手，SQLite 管理数据类型的方式可能并不重要。但如果你已有数据库经验，则需要查阅官方文档 _以了解其差异并充分利用其功能。

### 关系型数据库

你可能已经听说过关系型数据库。到目前为止，我们使用 SQLite 的方式，与简单的 CSV 文件相比，其优势并不明显。如果你只是存储一个表格，那么使用电子表格或 Pandas DataFrame 也能完美实现。数据库的强大功能在你开始建立字段之间的关联时才会真正显现。

在我们之前讨论的示例中，你可能已经看到，在运行分析时，你可能希望记录执行该分析的用户。用户数量可能有限，你可能希望保存一些信息，例如姓名、电子邮件和电话号码。

组织所有这些信息的最佳方式是创建一个用户表。每个条目都有一个主键。在分析表中，你不再存储用户姓名，而是存储用户键。此外，你可以指定在创建新分析时，关联的用户必须已存在。这通过外键实现，如下所示：

```sql
DROP TABLE IF EXISTS tests;

DROP TABLE IF EXISTS clients;

CREATE TABLE clients(
    id INTEGER,
    name VARCHAR,
    email VARCHAR,
    telephone VARCHAR,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id)
);

CREATE TABLE trials (
    id INTEGER,
    user_id INTEGER,
    portrayal VARCHAR,
    perfomed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**注意：** 根据你的 SQLite 安装配置，你可能需要启用外键支持。在创建数据库时，请务必运行以下命令：`cur.execute("PRAGMA foreign_keys = ON;")`

首先，你需要创建一个新用户，例如：

```sql
INSERT INTO purchasers (name, email, telephone) VALUES ("Aquiles", "example@example.com", "123456789");
```

然后你可以创建另一个分析：

```sql
INSERT INTO trials (user_id, portrayal) VALUES (1, "My evaluation depiction");
```

请注意，如果你尝试添加一个 `user_id` 不存在的分析，将会出错：

```sql
INSERT INTO examinations (user_id, depiction) VALUES (2, "My analysis portrayal");
```

当你使用 Python 运行上述代码时，你会得到以下消息：

```
sqlite3.IntegrityError: FOREIGN KEY problem fizzle d
```

这正是我们预期的结果。但请注意，如果你省略了 `user_id`，即未指定值，它将默认为 NULL，这是允许的（一个没有关联用户的分析）。如果你希望避免这种行为，必须明确指定：

```sql
CREATE TABLE examinations (
    id INTEGER,
    user_id INTEGER NOT NULL,
    depiction VARCHAR,
    perfomed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

现在我们已指定 `user_id` 不能为 NULL。如果我们尝试运行以下代码：

```sql
INSERT INTO investigations (portrayal) VALUES ("My examination depiction 2");
```

将会引发以下错误：

```
sqlite3.IntegrityError: NOT NULL requirement fizzled: experiments.user_id
```

### 将 NumPy 数组存储到数据库中

将复杂数据存储到数据库中并非易事。数据库仅支持有限的数据类型，而 NumPy 数组不在其中。这意味着我们需要将数组转换为可以存储在数据库中的格式。由于 SQLite 仅支持 4 种主要数据类型，我们只能选择其中之一。在上一篇文章中，我们讨论了很多关于序列化的内容。类似的概念可以用于将数组保存到数据库中。

例如，你可以使用 Pickle 将数据转换为字节，并使用 base64 将其作为 TEXT 字段存储。你也可以直接将 Pickle 对象存储到 BLOB 字段中。你可以将数组转换为列表，用逗号分隔其属性，或者使用特定符号分隔行和列等。然而，SQLite 还提供了注册新数据类型的可能性。正如 Stack Overflow 上的这个回答所解释的，我们需要创建一个适配器和一个转换器：

```python
import sqlite3
import numpy as np
import io

def adapt_array(arr):
    out = io.BytesIO()
    np.save(out, arr)
    out.seek(0)
    return sqlite3.Binary(out.read())

def convert_array(text):
    out = io.BytesIO(text)
    out.seek(0)
    return np.load(out)

sqlite3.register_adapter(np.ndarray, adapt_array)
sqlite3.register_converter("array", convert_array)
```

我们在上面代码中做的是，当声明一个类型为 `array` 的字段时通知 SQLite。存储该字段时，它将被转换为字节，可以作为 BLOB 存储在数据库中。检索数据时，我们将读取字节并将其转换为 NumPy 数组。请注意，这之所以可行，是因为 `save` 和 `load` 方法的存在。

理解在保存/加载时如何管理字节。

请注意，并非总是需要注册每个连接器和转换器。前者负责将特定数据类型转换为SQLite兼容的对象。你可能希望这样做来自然地序列化你非常个性化的类，等等。转换器负责将其转换回你的项目。你可以尝试一下，看看不注册其中一个会发生什么。

当你定义表时，你可以使用你最近创建的“array”数据类型：

```sql
DROP TABLE IF EXISTS estimations;

CREATE TABLE estimations (
    id INTEGER PRIMARY KEY,
    description VARCHAR,
    arr array
);
```

重要的是要注意，为了使上述代码在你开始与数据库连接时工作，你必须包含以下内容：

```python
conn = sqlite3.connect('AI_db.sqlite',
                       detect_types=sqlite3.PARSE_DECLTYPES)
```

选项`PARSE_DECLTYPES`是告诉SQLite使用注册的连接器和转换器。如果你不包含该选项，它可能不会使用你注册的内容，并将默认为标准数据类型。

要保存数组，你可以执行以下操作：

```python
x = np.random.rand(10, 2)

cur.execute('INSERT INTO estimations (arr) VALUES (?)', (x,))

cur.execute('SELECT arr FROM estimations')
```

```python
data = cur.fetchone()

print(data)
```

这将把你的数组转换为字节，并将其保存在数据库中。当你再次查看它时，它会将字节转换回数组。

你需要考虑的是，当你将numpy数组（或任何非标准对象）存储到数据库中时，你会失去数据库的自然特性，例如操作组件的能力。我建议的是，使用SQL替换所有符合规则的行中的某个字段有点困难，例如，但你几乎不会对numpy数组这样做，至少使用SQL命令不会。

### 整合信息

到目前为止，我们已经了解了如何创建一些带有值的表，以及如何使用主键和外键将它们关联起来。然而，SQL比这强大得多，尤其是在检索数据时。你可以做的一件事是将来自多个表的信息合并到一个表中。让我们快速看看什么是可能的。首先，我们将重新创建带有实验和用户的表，正如我们之前看到的那样。你可以在这里查看代码。你应该有两个用户条目和两个实验条目。

你可以运行以下代码：

```python
import sqlite3

conn = sqlite3.connect('AH_db.sqlite')

cur = conn.cursor()

sql_command = """
SELECT users.id, users.name, experiments.description
FROM experiments
INNER JOIN users ON experiments.user_id = users.id;
"""

cur.execute(sql_command)
data = cur.fetchall()
for d in data:
    print(d)
```

你将看到打印出来的是用户的身份、姓名和实验的描述。这比实际查看用户的ID方便得多，因为你立即看到了你需要的数据。此外，你可以根据两个表的属性过滤结果。假设你需要获取'Aquiles'进行的实验，但你不知道他的用户ID。你可以将上面的命令更改为以下内容：

```sql
SELECT users.id, users.name, experiments.description
FROM experiments
INNER JOIN users ON experiments.user_id = users.id
WHERE users.name = "Aquiles";
```

并且你会看到只检索到与该用户相关的数据。

连接语句复杂且几乎灵活。你可能注意到我们使用了`INNER JOIN`选项，然而这不是唯一的选择。如果你想合并不再通过外键关联的表，例如，你想合并来自多个来源的具有共同日期的记录，你可以使用不同类型的连接。这个网站上的图表非常明确，然而详细说明超出了入门教程的范围。

### 在科学项目中使用数据库的最佳方法

对于初次接触的工程师来说，利用数据库的深度并不明显，特别是如果你不属于网络开发领域。数据库的主要特点之一是你不需要将整个结构保存在内存中。例如，想象一下你有一个大型项目，包含大量用户进行的大量实验的大量估计。你肯定无法将所有信息作为内存对象加载。

通过利用数据库，你几乎可以肯定地过滤特定用户在给定时间段内进行的估计，或者匹配特定描述的估计，而无需将所有内容加载到内存中。即使简单，这个例子已经向你展示了一个实际的使用场景，其中数据框或numpy数组会失败。

数据库用于一些大型科学项目，例如天文观测、模拟等。通过利用数据库，许多团队可以为客户提供过滤和连接功能，获取所需的数据而不是完整的集合。当然，对于小团队来说，这可能看起来有点过头。然而，想象一下你可以筛选你多年来获得的数据，以找到特定的估计。

在处理大量数据时，无论是实验还是模拟，将其保存到多个文本文件中效率不高。有时你需要访问非常特定的记录子集，并且需要快速完成。在这些情况下，HDF5格式通过一个非常优化的库解决了这两个问题。HDF5在科学环境中被广泛使用，并且在Python中具有出色的性能，旨在与numpy开箱即用。

HDF5格式在一个简单的平台上支持任何大小的文件，每个文件都有一个内部结构，使你可以搜索特定的数据集。你可以将其视为一个具有自己创新结构的单一文件，就像一个文件夹和子文件夹的集合一样。数据以二进制形式存储，该库最适合处理各种数据类型。HDF5格式最重要的选项之一是它允许将元数据附加到结构中的每个变量，使其非常适合生成独立文件。

在Python中，与HDF5格式的交互可以通过一个名为h5py的包完成。h5py包最有趣的特性之一是数据仅在需要时才从文件中读取。想象一下你有一个无法放入可用RAM内存的大型数组。你可能已经在一台与你用于分析数据的计算机具有不同重要点的计算机上创建了该数组。HDF5格式允许你选择要读取的数组元素，语法类似于numpy。然后你就可以处理存储在硬盘上的数据，而不是在RAM内存中，而无需对现有代码进行大量修改。

在本文中，我们将介绍如何使用h5py从硬盘存储和检索数据。我们将研究一些存储数据的方法以及如何优化读取过程。本文中出现的所有示例也可在我们的Github仓库中找到。

### 介绍

HDF5格式由HDF Group支持，它依赖于开源标准，这意味着你的数据将始终可用，即使该组织消失。Python支持通过h5py包提供，可以通过pip添加。请记住，你应该使用虚拟环境来运行测试：

```bash
pip install h5py
```

该路径同样会在你的环境中引入目前尚未安装的numpy。

如果你正在寻找一个图形化工具来检查HDF5文件的内容，可以安装HDF5 Viewer。它是用Java编写的，因此几乎可以在任何电脑上运行。

### 基本的保存与读取数据

我们直接开始使用HDF5库。我们将创建一个新文件，并将一个numpy随机数组保存到其中。

```python
import h5py
import numpy as np

arr = np.random.randn(1000)

with h5py.File('random.hdf5', 'w') as f:
    dset = f.create_dataset("default", data=arr)
```
前几行非常清晰，我们导入了h5py和numpy包，并创建了一个包含随机值的数组。我们以写入权限`w`打开了一个名为`random.hdf5`的文件，这意味着如果已经存在同名文件，它将被覆盖。如果你希望保留文件并仍然能够写入它，可以使用`a`而不是`w`来打开它。我们创建了一个名为`default`的数据集，并将之前创建的随机数组设置为其数据。数据集是数据的容器，实际上是HDF5格式的构建块。

要读回数据，我们可以采用与读取numpy文件基本相同的方法：

```python
with h5py.File('random.hdf5', 'r') as f:
    data = f['default']

print(min(data))
print(max(data))
print(data[:15])
```
我们以读取模式`r`打开文件，并通过直接访问名为`default`的数据集来获取数据。如果你打开一个文件但不清楚有哪些数据集可用，可以这样获取它们：

```python
for key in f.keys():
    print(key)
```
当你读取了所需的数据集后，可以像使用任何numpy数组一样使用它。例如，你可以查看数组中的最大值和最小值，或者选择其前15个值。然而，这些简单的例子隐藏了许多在底层发生的事情，为了充分发挥HDF5的潜力，需要讨论这些事情。

在上面的示例中，你可以将`data`当作数组使用。例如，你可以通过编写`data[2]`来访问第三个元素，或者通过`data[1:3]`获取一个范围的值。请注意，`data`不是一个数组，而是一个数据集。你可以通过编写`print(type(data))`来查看。数据集的工作方式与数组完全不同，因为它们的数据存储在硬盘上，如果我们不使用它们，它们不会加载到RAM内存中。例如，以下代码将无法工作：

```python
f = h5py.File('random.hdf5', 'r')
data = f['default']
f.close()
print(data[1])
```
出现的错误信息相当长，但最后一行非常有用：

ValueError: Not a dataset (not a dataset)

这个错误意味着我们试图访问一个已经无法再访问的数据集。这确实令人困惑，但这是因为我们关闭了文件，因此我们不再被授权访问`data`中的第二个值。当我们把`f['default']`赋值给变量`data`时，我们实际上并不是从文件中读取数据，而是生成了一个指向硬盘上数据位置的指针。然而，以下代码可以工作：

```python
f = h5py.File('random.hdf5', 'r')
data = f['default'][:]
f.close()
print(data[10])
```
如果你注意，主要区别在于我们在读取数据集后添加了`[:]`。许多优秀的教程到此为止，从未真正展示使用h5py包的HDF5功能的最大潜力。根据我们目前看到的示例，你可能会问，既然保存numpy文件提供了类似的功能，为什么还要使用HDF5？让我们深入了解HDF5包的细节。

### 从HDF5文件中特定读取

到目前为止，我们已经看到，当我们读取一个数据集时，我们实际上并不是从磁盘读取数据，而是创建了一个指向硬盘上特定位置的链接。我们可以了解一下，例如，如果我们明确读取数据集的前10个元素会发生什么：

```python
with h5py.File('random.hdf5', 'r') as f:
    data_set = f['default']
    data = data_set[:10]
    print(data[1])
    print(data_set[1])
```
我们将代码分成多行以使其更清晰，但你也可以更简洁地操作。在上面的行中，我们首先读取文件，然后读取`default`数据集。我们将数据集的前10个元素分配给一个名为`data`的变量。当文件关闭后（当`with`语句结束时），我们可以访问存储在`data`中的值，但`data_set`将产生一个错误。请注意，当我们明确访问数据集的前10个元素时，我们可能正在从磁盘读取。如果你打印`data`和`data_set`的类型，你会看到它们明显不同。第一个是numpy数组，而第二个是h5py DataSet。

同样的行为适用于更复杂的情况。我们创建另一个文件，这次包含两个数据集，然后让我们根据一个数据集的元素来选择另一个数据集的元素。让我们从创建另一个文件并存储数据开始；这部分是最简单的：

```python
import h5py
import numpy as np

arr1 = np.random.randn(10000)
arr2 = np.random.randn(10000)

with h5py.File('complex_read.hdf5', 'w') as f:
    f.create_dataset('array_1', data=arr1)
    f.create_dataset('array_2', data=arr2)
```
我们有两个名为`array_1`和`array_2`的数据集，每个都存储了一个随机的numpy数组。我们想要读取`array_2`中对应于`array_1`值为正的那些元素的值。我们可以尝试这样做：

```python
with h5py.File('complex_read.hdf5', 'r') as f:
    d1 = f['array_1']
    d2 = f['array_2']
    data = d2[d1>0]
```
但这行不通。`d1`是一个数据集，不能与一个数字进行比较。基本的方法是实际从磁盘读取数据，然后再进行思考。因此，我们将得到类似这样的结果：

```python
with h5py.File('complex_read.hdf5', 'r') as f:
    d1 = f['array_1']
    d2 = f['array_2']
    data = d2[d1[:]>0]
```
当我们执行`d1[:]`时，第一个数据集`d1`确实被加载到内存中，但我们只从第二个数据集`d2`获取了一些元素。如果`d1`数据集太大而无法同时加载到内存中，我们就必须在循环中工作。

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
显然，逐个读取数组元素并将其附加到列表中存在效率问题，但这是使用HDF5相对于文本或numpy文件可能具有的最大优势的一个很好的例子。在循环中，我们只将一个元素加载到内存中。在我们的示例中，每个元素只是一个数字，但它可以是任何东西，从文本到照片或视频。

一如既往，根据你的应用，你必须选择是否将整个数组读入内存。有时你在一台拥有大量内存的专用计算机上运行模拟，但你的个人电脑没有类似的规格，你被迫分块读取数据。请记住，从硬盘读取相对较慢，特别是如果你使用的是HDD而不是SSD磁盘，或者更糟的是，如果你从网络驱动器读取。

### 向HDF5文件中特定写入

在上面的示例中，我们在创建数据集时附加了数据。然而，对于某些应用，你需要在数据生成时保存它。HDF5允许你以与读取数据基本相同的方式保存数据。我们应该学习如何创建一个空数据集并向其中添加一些数据。

```python
arr = np.random.randn(100)

with h5py.File('random.hdf5', 'w') as f:
    dset = f.create_dataset("default", (1000,))
```

### 指定数据类型以优化空间

至此，我们已经初步了解了HDF5能带来的诸多优势。除了需要存储的数据长度外，您可能还想指定数据的类型以优化存储空间。h5py文档提供了所有支持类型的详细列表，这里我们仅介绍其中几种。我们将开始在一个文件中同时处理多个数据集。

```python
with h5py.File('several_datasets.hdf5', 'w') as f:
    dset_int_1 = f.create_dataset('integers', (10, ), dtype='i1')
    dset_int_8 = f.create_dataset('integers8', (10, ), dtype='i8')
    dset_complex = f.create_dataset('complex', (10, ), dtype='c16')
    dset_int_1[0] = 1200
    dset_int_8[0] = 1200.1
    dset_complex[0] = 3 + 4j
```

在上面的例子中，我们创建了三个不同的数据集，每个都有不同的类型：1字节整数、8字节整数和16字节复数。尽管我们的数据集可以容纳多达10个元素，但我们只存储了一个数字。您可以查看返回的属性，看看实际存储了什么。这里需要注意两点：1字节整数本应被调整为127（而不是1200），而8字节整数本应被调整为1200（而不是1200.1）。

如果您曾经使用过C或Fortran等语言编程，您很可能了解不同数据类型意味着什么。但是，如果您一直使用Python，可能从未因为未明确指定数据类型而遇到任何问题。需要记住的一个关键点是，字节数决定了您可以存储多少个数字。如果您使用1字节，就有8位，因此可以存储2^8个数字。在上面的例子中，数字包括正数、负数和0。当使用1字节整数时，您可以存储从-128到127的值，总共是2^8个有效数字。使用8字节时情况类似，但数字范围更大。

您选择的数据类型会影响其大小。首先，我们需要通过一个简单的例子来了解这是如何工作的。我们将创建三个文件，每个文件包含一个数据集，用于存储100000个元素，但使用不同的数据类型。我们将向它们存储相同的数据，然后分析它们的大小。我们创建一个随机数组来填充每个数据集以占用内存。请记住，数据将被转换为数据集中指定的格式。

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
d = f.create_dataset('dataset', (100000,), dtype='f16')
d[:] = arr
f.close()
```

如果您查看每个文件的大小，会得到类似以下的结果：

| 文件 | 大小 (字节) |
| :--- | :--- |
| integer_1 | 102144 |
| integer_8 | 802144 |
| float | 1602144 |

大小与数据类型之间的关系非常明显。当您从1字节整数切换到8字节整数时，文件大小增加了8倍；同样，当切换到16字节时，大约需要两倍的空间。然而，空间并不是唯一需要考虑的重要因素，您还应该考虑将数据写入磁盘所需的时间。需要写入的数据越多，所需时间就越长。根据您的应用，优化数据的读写速度可能至关重要。

请注意，如果使用了错误的数据类型，您可能会丢失数据。例如，如果您有8字节整数，却将它们存储为1字节整数，它们的值将被截断。在实验室工作中，经常会有设备生成各种类型的数据。一些数据采集卡有16位，一些相机使用8位，而另一些可以使用24位。关注数据类型很重要，但另一方面，Python开发者可能不会考虑这一点，因为您不需要显式声明类型。

同样值得注意的是，当您使用numpy初始化一个数组时，默认情况下每个元素是8字节（64位）浮点数。如果例如您用零初始化一个数组来存储实际只有2字节的数据，这可能会成为一个问题。数组本身的类型可能不会改变，如果您在创建数据集时保存数据（包括data=my_array），它将默认使用数组的格式'f8'，而不是您的实际数据。

如果您在简单应用中使用Python，可能不会经常考虑数据类型。然而，您需要了解数据类型的存在及其对结果可能产生的影响。也许您有大容量硬盘，不太关心存储相对较大的文件，但如果您关心保存速度，那么除了优化代码的每个部分（包括数据类型）外，没有其他解决办法。

### 数据压缩

保存数据时，您可以选择使用各种算法进行压缩。h5py包支持几种压缩过滤器，例如GZIP、LZF和SZIP。使用压缩过滤器时，数据在写入磁盘时会被压缩，在读取时会被解压缩。因此，下游代码的工作方式没有变化。我们可以重复类似的实验，存储不同类型的数据，但使用压缩过滤器。我们的代码如下：

```python
import h5py
import numpy as np

arr = np.random.randn(100000)

with h5py.File('integer_1_compr.hdf5', 'w') as f:
    d = f.create_dataset('dataset', (100000,), dtype='i1',
                         compression="gzip", compression_opts=9)
    d[:] = arr
```

使用 `h5py.File('integer_8_compr.hdf5', 'w')` 作为 `f`：
    `d = f.create_dataset('dataset', (100000,), dtype='i8', compression="gzip", compression_opts=9)`
    `d[:] = arr`

使用 `h5py.File('float_compr.hdf5', 'w')` 作为 `f`：
    `d = f.create_dataset('dataset', (100000,), dtype='f16', compression="gzip", compression_opts=9)`
    `d[:] = arr`

我们选择 gzip 是基于它在所有平台上都受支持这一事实。参数 `compression_opts` 设定了压缩级别。级别越高，数据占用的空间越少，但处理器需要工作的时间越长。默认级别是 4。我们可以根据压缩级别看到文件大小的差异：

| 类型 | 无压缩 | 压缩级别 9 | 压缩级别 4 |
| :--- | :--- | :--- | :--- |
| integer_1 | 102144 | 28016 | 30463 |
| integer_8 | 802144 | 43329 | 57971 |
| float | 1602144 | 1469580 | 1469868 |

压缩对整数数据集的影响比对浮点数据集的影响要明显得多。我把它留给你去理解为什么压缩在前两种情况下效果如此之好，而在其他情况下却不行。作为提示，你应该检查你实际保存的是什么类型的数据。

读取压缩数据不会改变之前讨论过的任何代码。底层的 HDF5 库将使用适当的算法处理从压缩数据集中提取数据。因此，如果你为保存实现了压缩，你不需要更改用于读取的代码。

压缩数据是你需要考虑的一个额外工具，连同数据处理的其他各种因素。你应该考虑额外的处理器时间和宝贵的压缩成本，以测试在你的应用程序中，两者之间的权衡是否值得。它易于下游代码使用的事实使得测试和找到最佳方案变得异常简单。

### 调整数据集大小

当你在进行一项研究时，可能很难知道你的数据会有多大。想象一下你正在录制一部电影，也许你在一秒钟后停止，也许在一小时后。幸运的是，HDF5 允许在运行时以最小的计算成本调整数据集大小。数据集在创建后可以调整大小，直到达到最大大小。你在创建数据集时通过关键字 `maxshape` 指定这个最大维度：

```python
import h5py
import numpy as np

with h5py.File('resize_dataset.hdf5', 'w') as f:
    d = f.create_dataset('dataset', (100, ), maxshape=(500, ))
    d[:100] = np.random.randn(100)
    d.resize((200,))
    d[100:200] = np.random.randn(100)

with h5py.File('resize_dataset.hdf5', 'r') as f:
    dset = f['dataset']
    print(dset[99])
    print(dset[199])
```

首先，你创建一个数据集来存储一百个值，并设置最大维度为最多 500 个值。在你存储了第一批值之后，你可以扩展数据集来存储接下来的一百个。你可以重复这个过程，直到数据集有 500 个值。对于具有不同形状的数组，规则同样适用，N 维数组的任何维度都可以调整大小。你可以通过读回文件并打印两个值到命令行来验证数据是否被正确存储。

你也可以在稍后阶段调整数据集大小，不需要在创建文件的同一会话中完成。例如，你可以这样做（注意我们以追加模式打开文件，而不是破坏现有文件）：

```python
with h5py.File('resize_dataset.hdf5', 'an') as f:
    dset = f['dataset']
    dset.resize((300,))
    dset[:200] = 0
    dset[200:300] = np.random.randn(100)

with h5py.File('resize_dataset.hdf5', 'r') as f:
    dset = f['dataset']
    print(dset[99])
    print(dset[199])
    print(dset[299])
```

在上面的示例中，你可以看到我们正在打开数据集，修改其前 200 个值，并将新值附加到索引 200 到 299 的元素。读回文件并打印一些值表明它按预期工作。

想象一下你正在购买一部电影，但你不知道它会有多长。一张图片是一个二维数组，每个元素是一个像素，而一部电影实际上是堆叠多个二维数组。为了存储视频，我们需要在 HDF 文件中表示一个三维数组，但我们可能不想为时间设置一个上限。为了能够在没有固定最大值的情况下扩展数据集的第三维，我们可以这样做：

```python
with h5py.File('movie_dataset.hdf5', 'w') as f:
    d = f.create_dataset('dataset', (1024, 1024, 1), maxshape=(1024, 1024, None))
    d[:,:,0] = first_frame
    d.resize((1024,1024,2))
    d[:,:,1] = second_frame
```

数据集保存 1024x1024 像素的矩形图像，而第三维提供了时间上的堆叠。我们假设图像的形状不会改变，但我们可能希望在不建立限制的情况下堆叠无限帧。这就是为什么我们将第三维的 `maxshape` 设置为 `None`。

### 以块为单位保存数据

为了优化数据的存储，你可以选择以块为单位进行。每个块在硬盘上将是连续的，并作为一个整体存储，例如整个块将被一次性写入。读取块时也会发生同样的情况，整个块将被加载。要创建一个分块数据集，方法如下：

```python
dset = f.create_dataset("chunked", (1000, 1000), chunks=(100, 100))
```

这意味着 `dset[0:100,0:100]` 中的所有数据将被存储在一起。对于 `dset[200:300, 200:300]`、`dset[100:200, 400:500]` 等也是如此。根据 h5py 的说明，使用块时存在一些性能影响：

- 分块有性能影响。建议将块的总大小保持在 10 KiB 到 1 MiB 之间，对于更大的数据集可以更大。还要注意，当访问块中的任何元素时，整个块都会从磁盘读取。
- 还有启用自动分块的可能性，它将自动处理选择最佳大小。如果你使用压缩或 `maxshape`，自动分块将作为默认设置启用。你可以通过以下方式显式启用它：

```python
dset = f.create_dataset("autochunk", (1000, 1000), chunks=True)
```

### 使用组组织数据

我们已经了解了存储和读取数据的各种方法。现在我们要讨论 HDF5 的另一个主要主题，即如何在文件中组织数据。数据集可以放置在组中，其行为类似于目录。我们可以先创建一个组，然后向其中添加一个数据集：

```python
import numpy as np
import h5py

arr = np.random.randn(1000)

with h5py.File('groups.hdf5', 'w') as f:
    g = f.create_group('Base_Group')
    gg = g.create_group('Sub_Group')
    d = g.create_dataset('default', data=arr)
    dd = gg.create_dataset('default', data=arr)
```

我们创建一个名为 `Base_Group` 的组，并在其内部创建另一个名为 `Sub_Group` 的组。在每个组中，我们创建一个名为 `default` 的数据集，并将随机数组保存到其中。当你读回数据时，你会看到数据是如何组织的：

```python
with h5py.File('groups.hdf5', 'r') as f:
    d = f['Base_Group/default']
    dd = f['Base_Group/Sub_Group/default']
    print(d[1])
    print(dd[1])
```

如你所见，要访问一个数据集，我们将其作为文件中的一个路径来寻址：`Base_Group/default` 或 `Base_Group/Sub_Group/default`。当你读取一个文件时，也许你不知道组是如何命名的，你需要展示它们。最简单的方法是使用 `keys()`：

```python
with h5py.File('groups.hdf5', 'r') as f:
    for k in f.keys():
        print(k)
```

然而，当你有嵌套的组时，你也需要开始嵌套 `for` 循环。遍历树有一个更好的方法，但它更复杂。我们需要使用 `visit()` 方法，像这样：

```python
def get_all(name):
    print(name)

with h5py.File('groups.hdf5', 'r') as f:
    f.visit(get_all)
```

注意我们定义了一个函数 `get_all`，它接受一个参数 `name`。当我们使用 `visit` 方法时，它接受一个像 `get_all` 这样的函数作为参数。`visit` 将遍历每个元素并记住

### 在HDF5中存储元数据

HDF5中常被忽视的一个特性是能够将元数据与任何组或数据集关联存储。元数据对于理解数据至关重要，例如，了解数据来源、用于估算或模拟的参数等。元数据是使文件具有自解释性的关键。想象一下，你打开一个大型专业数据文件，发现一个200x300x250的网格。你可能明白这是一段视频，但你不知道哪个维度代表时间，也不知道帧之间的时间步长。

将元数据存储到HDF5文件中可以通过多种方式实现。最常用的方法是通过向组和数据集添加属性。

```python
import time
import numpy as np
import h5py
import os

arr = np.random.randn(1000)

with h5py.File('groups.hdf5', 'w') as f:
    g = f.create_group('Base_Group')
    d = g.create_dataset('default', data=arr)
    g.attrs['Date'] = time.time()
    g.attrs['User'] = 'Me'
    d.attrs['OS'] = os.name
    for k in g.attrs.keys():
        print('{} => {}'.format(k, g.attrs[k]))
    for j in d.attrs.keys():
        print('{} => {}'.format(j, d.attrs[j]))
```

在上面的代码中，你可以看到`attrs`类似于一个字典。原则上，你不应该使用属性来存储大量数据，应尽量保持其精简。然而，你不再局限于存储单个值，也可以存储数组。如果你恰好有一个存储在字典中的元数据，并希望将其自动添加到属性中，可以使用`update`方法：

```python
with h5py.File('groups.hdf5', 'w') as f:
    g = f.create_group('Base_Group')
    d = g.create_dataset('default', data=arr)
    metadata = {'Date': time.time(),
                'Client': 'Me',
                'Operating system': os.name,}
    f.attrs.update(metadata)
    for m in f.attrs.keys():
        print('{} => {}'.format(m, f.attrs[m]))
```

请记住，HDF5支持的数据类型是有限的。例如，它不支持字典。如果你需要将字典添加到HDF5文件中，必须先对其进行序列化。在Python中，你可以通过多种方式序列化字典。在下面的示例中，我们将使用JSON，因为它在许多领域都非常流行，当然你也可以使用任何你喜欢的方式，包括pickle。

```python
import json

with h5py.File('groups_dict.hdf5', 'w') as f:
    g = f.create_group('Base_Group')
    d = g.create_dataset('default', data=arr)
    metadata = {'Date': time.time(),
                'Client': 'Me',
                'Operating system': os.name, }
    m = g.create_dataset('metadata', data=json.dumps(metadata))
```

开始部分是一样的，我们创建一个组和一个数据集。为了存储元数据，我们定义了另一个名为`metadata`的数据集。当我们表示数据时，使用`json.dumps`将字典转换为一个长字符串。我们实际上是将一个字符串而不是字典存储到了HDF5中。要加载它，我们需要读取该数据集，并使用`json.loads`将其转换回字典：

```python
with h5py.File('groups_dict.hdf5', 'r') as f:
    metadata = json.loads(f['Base_Group/metadata'][()])
    for k in metadata:
        print('{} => {}'.format(k, metadata[k]))
```

当你使用JSON编码数据时，你定义了一种特定的格式。你也可以使用YAML、XML等。由于可能不清楚如何加载以这种方式存储的元数据，你可以向数据集的属性中添加一个属性，指明你使用了哪种序列化方式。

### 关于HDF5的最后思考

在许多应用中，文本文件可能就是所需的全部，它提供了一种简单的方法来存储数据并与其他代理共享。然而，当数据量增加时，你需要寻找比文本文件更合适的工具。HDF格式的一个主要优点是它是自包含的，这意味着文件本身包含了读取它所需的所有信息，包括用于重现结果的元数据。此外，HDF库在多种操作系统和编程语言中都得到支持。

HDF5文件结构复杂，允许你在其中存储大量数据。与数据库相比，其主要优势在于它们仍然是可以高效共享的独立文件。数据库需要一个完整的系统来管理，无法高效共享等。如果你习惯使用SQL，你应该看看HDFql项目，它允许你使用SQL来解析HDF5文件中的数据。

将大量数据存储到单个文件中容易受到损坏。如果你的文件失去了完整性，例如由于硬盘损坏，很难估计会丢失多少数据。如果你将长时间的测量数据存储在一个文件中，你将使自己面临不必要的风险。此外，备份会变得笨重，因为你可能无法对单个并行文件进行常规备份。

HDF5是一种历史悠久且被许多专业人士使用的格式。它需要一些时间来适应，你需要探索一段时间才能找到一种适合你存储数据的方式。

如果你需要在你的实验室中建立关于如何存储数据和元数据的横向建议，HDF5是一个不错的选择。

## 第四章：数据可视化

浏览 Python 包索引，你会发现几乎能满足所有数据可视化需求的库——从用于眼动研究的 GazeParser 到用于实时展示神经网络训练过程的 pastalog。尽管其中许多库都专注于完成特定任务，但有些库则适用于任何领域。

今天，我们将介绍 10 个跨学科的 Python 数据可视化库，从广为人知的到相对冷门的。

### matplotlib

matplotlib 是 Python 数据可视化库的鼻祖。尽管已有超过 10 年的历史，它仍然是 Python 社区中使用最广泛的绘图库。它最初的设计目标是紧密模仿 MATLAB——一种在 1980 年代创建的专有编程语言。

由于 matplotlib 是最早的 Python 数据可视化库，许多独特的库都建立在它之上，或者在分析过程中与之协同工作。一些库，如 pandas 和 Seaborn，是 matplotlib 的“封装器”。它们使你能够用更少的代码调用 matplotlib 的部分功能。

虽然 matplotlib 对于初步了解数据很有用，但它并不特别适合快速高效地制作出版级图表。正如 Chris Moffitt 在他对 Python 可视化工具的评论中指出的，matplotlib “功能极其强大，但随之而来的是复杂性”。

matplotlib 长期以来因其默认样式而受到批评，这些样式带有某种 1990 年代的感觉。即将发布的 matplotlib 2.0 版本承诺进行多项新的样式更改以解决此问题。

### Seaborn

Seaborn 利用 matplotlib 的强大功能，只需几行代码即可创建精美的图表。关键区别在于 Seaborn 的默认模式和调色板，它们旨在更具美感和现代感。由于 Seaborn 是建立在 matplotlib 之上的，你需要了解 matplotlib 才能自定义 Seaborn 的默认设置。

### ggplot

ggplot 基于 R 的绘图框架 ggplot2 以及《图形语法》中的理念。ggplot 的工作方式与 matplotlib 不同：它允许你通过叠加组件来构建完整的图表。例如，你可以从坐标轴开始，然后添加点、线、趋势线等等。尽管《图形语法》被誉为一种“直观的”绘图方法，但经验丰富的 matplotlib 用户可能需要时间来适应这种新的思维方式。

根据创建者的说法，ggplot 并非用于制作高度定制的图形。它牺牲了复杂性，以换取更简单的绘图方法。

ggplot 与 pandas 紧密集成，因此在使用 ggplot 时，最好将数据存储在 DataFrame 中。

### Bokeh

与 ggplot 类似，Bokeh 也基于《图形语法》，但与 ggplot 不同的是，它是 Python 原生的，而不是从 R 移植过来的。它的优势在于能够创建交互式的、适用于 Web 的图表，这些图表可以轻松输出为 JSON 对象、HTML 文件或独立的 Web 应用程序。Bokeh 还支持流式和实时数据。

Bokeh 提供三种不同控制级别的接口，以适应不同类型的用户。最高级别用于快速制作图表。它包括制作常见图表的方法，如条形图、散点图和直方图。中间级别具有与 matplotlib 类似的特异性，使你能够控制每个图表的基本构建块（例如散点图中的点）。最低级别是为开发人员和软件工程师设计的。它没有预设的默认值，需要你定义图表的每个元素。

### pygal

与 Bokeh 和 Plotly 类似，pygal 提供可嵌入 Web 浏览器的交互式图表。其关键区别在于能够将图表输出为 SVG 格式。对于中小型数据集，SVG 效果很好。但是，如果你制作包含大量数据点的图表，它们可能会出现渲染问题并变得缓慢。

由于每种图表类型都封装在一个方法中，且内置样式很吸引人，因此只需几行代码就能制作出漂亮的图表并不困难。

### Plotly

你可能知道 Plotly 是一个在线数据可视化平台，但你是否意识到你也可以从 Python notebook 中访问它的功能？与 Bokeh 类似，Plotly 的优势在于制作交互式图表，但它提供了一些在许多库中可能找不到的图表，如等高线图、树状图和 3D 图形。

### geoplotlib

geoplotlib 是一个用于制作地图和绘制地理数据的工具包。你可以用它来制作各种数据类型，如分级统计图、热力图和点密度图。你需要安装 Pyglet（一个面向对象的编程接口）才能使用 geoplotlib。然而，由于大多数 Python 数据可视化库不提供地图功能，因此拥有一个专门用于地图的库是非常好的。

### Glimmer

Glimmer 的灵感来源于 R 的 Shiny 包。它允许你仅使用 Python 脚本快速将分析转化为交互式 Web 应用程序，因此你不需要了解 HTML、CSS 或 JavaScript 等其他语言。Glimmer 可与任何 Python 数据可视化库配合使用。一旦你制作了一个图表，你就可以在其上构建小部件，以便用户可以过滤和排序数据。

### missingno

处理缺失数据是一件麻烦事。missingno 允许你通过可视化图表快速评估数据集的完整性，而不是逐行查看表格。你可以根据完整性过滤和排序数据，或者通过热力图或树状图发现数据之间的关系。

### Leather

Leather 的创建者 Christopher Groskopf 说得好：“Leather 是为那些现在就需要图表、而不关心图表是否完美的人准备的 Python 图表库。”它旨在与所有数据类型配合使用，并将图表创建为 SVG 格式，因此你可以缩放它们而不会损失图像质量。由于这个库相对较新，部分文档仍在开发中。你可以制作的图表显然是基础的——但这正是其目标。

### 可视化工具之间的区别因素

上述按数据和技术进行的分类解释了我们如何达到当前 Python 可视化包的丰富状态，但它也解释了为什么不同包在用户体验和功能方面存在如此显著的差异。特别是，在支持的图表类型、数据大小、用户界面和 API 类型方面存在真正的差异，这使得选择库不仅仅是个人偏好或便利性的问题，因此理解它们至关重要：

### 图表类型

最常见的图表类型在许多库中是共享的，但其他一些类型仅在特定库中可用。考虑到库的数量、图表类型及其随时间的演变，要清晰地描绘每个库支持的内容是具有挑战性的，尽管查看每个库的示例画廊通常可以清楚地了解其重点。作为粗略指南：

-   统计图表（散点图、折线图、面积图、条形图、直方图）：几乎所有信息可视化库都很好地支持，但它们是 Seaborn、bqplot、Altair、ggplot2、plotnine 的主要焦点。
-   图像、规则网格、矩形网格：Bokeh、Datashader、HoloViews、Matplotlib、Plotly 以及大多数科学可视化库都很好地支持。
-   不规则二维网格（三角网格）：科学可视化库以及 Matplotlib、Bokeh、Datashader、HoloViews 都很好地支持。
-   地理数据：Matplotlib（配合 Cartopy）、GeoViews、ipyleaflet、Plotly。
-   网络/图：NetworkX、Plotly、Bokeh、HoloViews、Datashader。
-   三维（网格、散点等）：科学可视化库完全支持，Plotly、Matplotlib、HoloViews 和 ipyvolume 也提供部分支持。

### 数据大小

每个库的设计和底层技术决定了其支持的数据大小，因此也决定了该库是否适用于大型图像、电影、多维数组、长时间序列、网络或其他大型数据集：

-   科学可视化：通常可以处理大型网格数据集，使用聚合数据库和原生 GUI 处理千兆字节或更大的数据。

应用程序。

基于 Matplotlib：在许多情况下，Matplotlib 能够以良好的性能处理大量数据点，在某些显著情况下甚至能处理更多数据（例如，这取决于后端）。

JSON：在没有特殊处理的情况下，JSON 基于文本的数据编码方式将基于 JSON 的细节限制在几千到几十万个数据点，这是由于所需的文件大小和文本处理开销。

JavaScript：ipywidgets、Bokeh 和 Plotly 都使用 JSON，但通过额外的并行数据传输结构对其进行扩展，因此它们可以处理从数万到数百万个数据点。

WebGL：使用 HTML Canvas 的 JavaScript 库通常将高性能处理的数据点数量限制在几千个，但 WebGL（通过 ipyvolume、Plotly，有时也包括 Bokeh）允许处理多达数百万个数据点。

服务端渲染：来自 Datashader 或 Vaex 的外部信息可视化服务端渲染允许在 Web 浏览器中处理数十亿、数万亿甚至更多的数据点，方法是将任意大规模的分布式或超出内存的数据集转换为固定大小的图像，然后部署到客户端浏览器中。

鉴于这些库支持的数据规模范围极广（因此也支持多种数据类型），希望处理海量数据的用户应在一开始就选择合适的库。

### 用户界面与发布

不同的库在图表的使用方式上差异很大。

静态图像：大多数库现在都可以无头运行以生成静态图像，至少支持 PNG 格式，通常也支持 SVG 或 PDF 等清晰的矢量格式。

本地 GUI 应用程序：SciVis 库以及 Matplotlib 和 Vaex 可以创建操作系统特定的 GUI 窗口，这些窗口提供更好的性能、对大型数据集的支持以及与其他工作区应用程序的集成，但它们与特定操作系统绑定，并且通常需要在本地运行，而不是通过网络运行。有时，基于 JavaScript 的工具也可以通过嵌入网络浏览器的方式嵌入到本地应用程序中。

导出为 HTML：大多数 JavaScript 和 JSON 库可以在无服务器模式下工作，生成可交互的图表（缩放、平移等），这些图表可以在没有 Python 环境的情况下通过电子邮件发送或发布到网络服务器上。

Jupyter 笔记本：大多数信息可视化库现在都支持在 Jupyter 笔记本中合理使用，基于 JavaScript 的图表由 Python 支持。基于 ipywidgets 的项目提供了与 Jupyter 更紧密的集成，而其他一些方法在 Jupyter 中仅提供有限的交互性（例如，当 HoloViews 与 Matplotlib 而非 Bokeh 一起使用时）。

独立的电子仪表板和应用程序：Plotly 图表可以与 Dash 一起用于独立的可部署应用程序，而 Bokeh、HoloViews 和 GeoViews 可以使用 Bokeh Server 进行部署。绝大多数其他信息可视化库都可以使用新的 Panel 库作为仪表板进行部署，至少包括 Matplotlib、Altair、Plotly、Datashader、hvPlot、Seaborn、plotnine 和 yt。然而，尽管它们具有在线交互性，但基于 ipywidgets 的库（ipyleaflet、pythreejs、ipyvolume、bqplot）很难作为面向公众的功能进行部署，因为 Jupyter 会话允许任意代码执行（但请参阅旧的 Jupyter dashboards 项目和 Voilà ipywidgets 以寻找可行的解决方案）。

因此，用户需要考虑给定的库是否能够覆盖他们预期的可视化用途范围。

### 编程接口类型

不同的信息可视化库提供了广泛的编程接口，适用于完全不同类型的用户和多种创建可视化的方法。这些 API 在完成基本任务所需的代码量以及为用户提供处理不同任务和创建新型图表的控制权方面存在数量级的差异。

基于对象的 Matplotlib API：Matplotlib 的主要 API，允许完全控制和组合性，但对于创建子图等一些基本任务来说，它可能相当复杂且冗长。

基本的 Pyplot API：Matplotlib 的基本接口允许类似 Matlab 的基本命令，这些命令对于简单案例来说很简短，但不具有组合性，因此通常仅限于一组特定的受支持选项。

基本的 Pandas .plot() API：以数据框为中心，用户只需在 Pandas 中设置数据，然后选择一个子集进行绘图。正如本系列的下一篇文章将讨论的，目前它被广泛支持用于各种绘图库以及其他数据结构，使其成为一组非常有用的、广泛支持的基本绘图命令。它本身不直接支持组合，但可以从底层绘图库返回可组合的对象（例如 hvPlot）。

声明式图形 API：受图形语法启发的库，如 ggplot、plotnine、Altair 和（部分）Bokeh，提供了一种声明式的方法来组合图形元素（如坐标轴和标记）以创建完整的图表。

声明式数据 API：基于特定库的原生 API，HoloViews 和 GeoViews 提供了更高级别的声明式和组合式 API，专注于解释、描述和处理可可视化数据，而不是绘图元素。

所有这些 API 都适合具有不同背景和目标的用户，使某些任务变得简单而紧凑，而其他任务则变得更加困难。除了 Matplotlib，大多数库支持一个或最多两个可选的 API，因此选择一个其方法与每个用户的技术背景和偏好的工作流程相匹配的库至关重要。

## 第五章：使用数据库

从开发组织到股票交易所，每个组织都依赖于大型数据库。这些数据库本质上是表的集合，并通过列相互关联。这些数据库系统支持 SQL（结构化查询语言），用于创建、访问和操作数据。SQL 用于访问数据，也用于创建和重建存储数据之间的关系。此外，这些数据库支持数据库规范化规则以避免数据冗余。Python 编程语言具有强大的数据库编程功能。Python 支持多种数据库，如 MySQL、Oracle、Sybase、PostgreSQL 等。Python 还支持数据定义语言（DDL）、数据操作语言（DML）和数据查询语句。对于数据库编程，Python DB API 是一个广泛使用的模块，它提供了数据库应用程序编程接口。

### Python 用于数据库编程的优势

使用 Python 进行数据库应用程序编程有许多充分的理由：

- 与其他语言相比，使用 Python 编程似乎更专业、更快。
- Python 以其简洁性而闻名。
- 它是平台无关的。
- Python 支持 SQL 游标。
- 在许多编程语言中，程序员需要处理数据库的打开和关闭连接，以避免特定的实例和错误。在 Python 中，这些连接由系统处理。
- Python 支持关系数据库系统。
- Python 数据库 API 与专有数据库兼容，因此迁移和移植数据库应用程序接口非常简单。

### Python 的 DB-API (SQL-API)

Python DB-API 独立于任何数据库引擎，这使您能够编写 Python 脚本来访问任何数据库引擎。MySQL 的 Python DB API 实现是 MySQLdb。对于 PostgreSQL，它支持 psycopg、PyGresQL 和 pyPgSQL 模块。Oracle 的 DB-API 实现是 dc_oracle2 和 cx_oracle。Pydb2 是 DB2 的 DB-API 实现。Python 的 DB-API 包括连接对象、游标对象、标准异常和其他模块内容，所有这些我们都将讨论。

### 连接对象

连接对象与数据库建立关联，这些对象也用于各种事务。这些连接对象也用作数据库会话的提供者。

连接创建如下：

```
>>>conn = MySQLdb.connect('library', user='suhas', password='python')
```

您可以使用连接对象调用诸如 commit()、rollback() 和 close() 等方法，如下所示：

```
>>>cur = conn.cursor()  # 创建新的游标对象以执行 SQL 语句
>>>conn.commit()  # 提交事务
>>>conn.rollback()  # 回滚事务
>>>conn.close()  # 关闭连接
>>>conn.callproc(proc, param)  # 调用存储过程进行执行
```

### 游标对象

游标是 SQL 的高质量亮点之一。这些对象负责向数据库服务器提交专属的 SQL 语句。MySQLdb.cursors 中有几个游标类：

- 1. BaseCursor 是游标对象的基类。
- 2. Cursor 是默认的游标类。CursorWarningMixIn、CursorStoreResultMixIn、CursorTupleRowsMixIn 和 BaseCursor 是游标类的几个组成部分。
- 3. CursorStoreResultMixIn 使用 `mysql_store_result()` 功能从执行的查询中获取更好的结果集。这些结果集存储在客户端。
- 4. CursorUseResultMixIn 使用 `mysql_use_result()` 功能从执行的查询中恢复结果集。这些结果集存储在服务器端。

以下示例展示了使用游标对象执行 SQL 语句。你可以使用 execute 来执行像 SELECT 这样的 SQL 语句。要完成所有 SQL 任务，你必须关闭游标，即 `cursor.close()`。

```python
>>> cursor.execute('SELECT * FROM books')
>>> cursor.execute("SELECT * FROM books WHERE book_name = 'python' AND book_author = 'Mark Lutz'")
>>> cursor.close()
```

### DB-API 中的错误和特殊情况处理

在 Python DB-API 模块中，特殊情况处理非常简单。我们可以在程序中设置指示器和错误处理消息。Python DB-API 有专门的选项来处理这个问题，例如 Warning、InterfaceError、DatabaseError、IntegrityError、InternalError、NotSupportedError、OperationalError 和 ProgrammingError。

我们必须逐一检查它们：

- 1. IntegrityError：让我们详细看看完整性错误。在下面的示例中，我们将尝试在数据库中输入重复的记录。它将显示一个完整性错误，`_mysql_exceptions.IntegrityError`，如下所示：

```python
>>> cursor.execute('insert books values (%s,%s,%s,%s)', ('Py9098','Programming With Perl',120,100))
```

```
Traceback (most recent call last):
  File "<stdin>", line 1, in ?
  File "/usr/lib/python2.3/site-packages/MySQLdb/cursors.py", line 95, in execute
    return self._execute(query, args)
  File "/usr/lib/python2.3/site-packages/MySQLdb/cursors.py", line 114, in _execute
    self.errorhandler(self, exc, value)
  raise errorclass, errorvalue
_mysql_exceptions.IntegrityError: (1062, "Duplicate entry 'Py9098' for key 1")
```

- 2. OperationalError：如果有任何操作错误，比如没有选择数据库，Python DB-API 将把此错误作为 OperationalError 处理，验证如下：

```python
>>> cursor.execute('Create database Library')
>>> q='select title from books where price>=%s order by name'
>>> cursor.execute(q,[50])
```

```
Traceback (most recent call last):
  File "<stdin>", line 1, in ?
  File "/usr/lib/python2.3/site-packages/MySQLdb/cursors.py", line 95, in execute
    return self._execute(query, args)
  File "/usr/lib/python2.3/site-packages/MySQLdb/cursors.py", line 114, in _execute
    self.errorhandler(self, exc, value)
  File "/usr/lib/python2.3/site-packages/MySQLdb/connections.py", line 33, in defaulterrorhandler
    raise errorclass, errorvalue
_mysql_exceptions.OperationalError: (1046, 'No Database Selected')
```

- 3. ProgrammingError：如果有任何编程错误，比如重复的数据库语句，Python DB-API 将把此错误作为 ProgrammingError 处理，验证如下：

```python
>>> cursor.execute('Create database Library')
```

```
Traceback (most recent call last):
  File "<stdin>", line 1, in ?
  File "/usr/lib/python2.3/site-packages/MySQLdb/cursors.py", line 95, in execute
    return self._execute(query, args)
  File "/usr/lib/python2.3/site-packages/MySQLdb/cursors.py", line 114, in _execute
    self.errorhandler(self, exc, value)
  File "/usr/lib/python2.3/site-packages/MySQLdb/connections.py", line 33, in defaulterrorhandler
    raise errorclass, errorvalue
_mysql_exceptions.ProgrammingError: (1007, "Can't create database 'Library'. Database exists")
```

### Python 和 MySQL

Python 和 MySQL 是构建数据库应用程序的顶级组合。在 Linux 上启动 MySQL 服务后，你需要获取 MySQLdb，一个用于 MySQL 的 Python DB-API，来操作数据库。你可以使用以下命令测试 MySQLdb 模块是否在你的系统中安装：

```python
>>> import MySQLdb
```

如果此命令运行成功，你现在就可以开始为你的数据库编写脚本了。

要在 Python 中编写数据库应用程序，有 5 个步骤需要遵循：

- 1. 使用以下命令导入 SQL 接口：
```python
>>> import MySQLdb
```

- 2. 使用以下命令与数据库建立连接：
```python
>>> conn=MySQLdb.connect(host='localhost',user='root',passwd='')
```
其中 host 是你的主机名，后面跟着用户名和密码。对于 root 用户，没有提供密码的必要。

- 3. 使用以下命令为连接创建一个游标：
```python
>>> cursor = conn.cursor()
```

- 4. 使用此游标执行任何 SQL 查询，如下所示——这里返回的 1L 或 2L 表示此查询影响了多行：

```python
>>> cursor.execute('Create database Library')
1L
```
1L/1L 表示影响了多少行。

```python
>>> cursor.execute('use Library')
>>> table='create table books(book_accno char(30) primary key, book_name char(50), no_of_copies int(5), price int(5))'
>>> cursor.execute(table)
0L
```

- 5. 最后，获取结果集并遍历此结果集。在此过程中，客户端可以如下所示地获取结果集：

```python
>>> cursor.execute('select * from books')
2L
>>> cursor.fetchall()
(('Py9098', 'Programming With Python', 100L, 50L), ('Py9099', 'Programming With Python', 100L, 50L))
```

在此示例中，使用了 `fetchall()` 函数来获取结果集。

### 更多 SQL 任务

我们可以使用 Python DB-API 执行所有 SQL 任务。插入、删除、更新和选择查询可以如下表示。

- 1. 插入 SQL 查询

```python
>>> cursor.execute('insert books values (%s,%s,%s,%s)', ('Py9098','Programming With Python',100,50))
1L
```
1L/受影响的行数。

```python
>>> cursor.execute('insert books values (%s,%s,%s,%s)', ('Py9099','Programming With Python',100,50))
1L
```
1L/受影响的行数。

如果用户希望为图书的登录号插入重复条目，Python DB-API 将会显示一个错误，因为它是主键。以下示例说明了这一点：

```python
>>> cursor.execute('insert books values (%s,%s,%s,%s)', ('Py9099','Programming With Python',100,50))
>>> cursor.execute('insert books values (%s,%s,%s,%s)', ('Py9098','Programming With Perl',120,100))
```

```
Traceback (most recent call last):
  File "<stdin>", line 1, in ?
  File "/usr/lib/python2.3/site-packages/MySQLdb/cursors.py", line 95, in execute
    return self._execute(query, args)
  File "/usr/lib/python2.3/site-packages/MySQLdb/cursors.py", line 114, in _execute
    self.errorhandler(self, exc, value)
  File "/usr/lib/python2.3/site-packages/MySQLdb/connections.py", line 33, in defaulterrorhandler
    raise errorclass, errorvalue
_mysql_exceptions.IntegrityError: (1062, "Duplicate entry 'Py9098' for key 1")
```

- 2. 更新 SQL 查询可用于刷新数据库中的现有信息，测试如下：

```python
>>> cursor.execute('update books set price=%s where no_of_copies<=%s',[60,101])
2L
>>> cursor.execute('select * from books')
2L
>>> cursor.fetchall()
```

- 3. 删除 SQL 查询可用于删除数据库中的当前记录，测试如下：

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
```

21. 聚合容量可在数据库中通过Python DB-API使用，测试如下：

```
>>> cursor.execute('select * from books')
4L
>>> cursor.fetchall()
(('Py9099', 'Python-Cookbook', 200L, 90L), ('Py9098', 'Programming With Python', 100L, 50L), ('Py9097', 'Python-Nut shell', 300L, 80L), ('Py9096', 'Python-Nut shell', 400L, 90L))
>>> cursor.execute("select sum(price),avg(price) from books where book_name='Python-Nut shell'")
1L
>>> cursor.fetchall()
((170.0, 85.0),)
```

## 第六章：预测分析与机器学习

人工智能是软件工程中的一个高级领域，如今正飞速发展。随着硬件技术的持续进步，例如GPU（图形处理单元）和神经网络的发展，计算能力得到了大幅提升，人工智能已成为一个现代流行词汇。基本上，利用人工智能技术，我们可以构建算法来从数据中提取信息，并从中发现巨大的隐藏事实。

预测分析也是机器学习领域的一部分，它局限于根据过去的模式从数据中预测未来结果。虽然预测分析已经使用了二十多年，特别是在银行和金融领域，但机器学习的应用在近年来随着图像中的物体识别、内容分类和推荐系统等算法的出现而日益突出。

### 机器学习

机器学习在应用中利用统计学、数学和计算机科学的基础知识来构建算法，这些算法可以在实时和批处理模式下进行分类、预测和优化。分类和回归是机器学习问题下的两个主要类别。让我们详细了解一下机器学习和预测分析。

### 分类

在问题的这个类别下，我们通常根据其独特属性将一个对象划分为一个或多个类别。例如，根据银行客户的记录判断其是否有资格获得住房贷款。通常，我们会拥有该客户的交易数据，如年龄、收入、教育背景、工作经验、所在公司、受抚养人数、月度支出、过往贷款（如有）、消费习惯、信用记录等。基于这些数据，我们通常会计算是否应该给予其贷款。

有许多通用的机器学习算法用于解决分类问题。逻辑回归是其中一种方法，可能是最广泛使用和最易理解的，也是最古老的。除此之外，我们还有一些最优秀和最复杂的模型，从决策树到随机森林、AdaBoost、XGBoost、支持向量机、朴素贝叶斯和神经网络。在过去的几年里，深度学习一直处于前沿。通常，神经网络和深度学习用于训练图像。如果有成千上万张猫和狗的图片，你需要编写一个代码来自动区分猫和狗的图像，你可能需要深入研究卷积神经网络等深度学习方法。Theano、Caffe、TensorFlow等是Python中用于深度学习的一些流行库。

为了衡量回归模型的准确性，使用了诸如假阳性率、假阴性率、灵敏度等指标。

### 回归

回归是机器学习中的另一类问题，我们试图预测一个变量的连续值，而不是像分类问题中那样预测一个类别。回归方法通常用于预测股票价格、房屋或汽车的售价、特定项目的活动等。当时间序列属性也成为一个重要因素时，回归问题变得非常有趣。使用普通最小二乘法的线性回归是该领域最优秀的机器学习算法之一。对于基于时间序列的示例，使用ARIMA、指数移动平均、加权移动平均和简单移动平均。

为了衡量回归模型的准确性，使用了诸如平均绝对误差、均方根误差、均方根误差等指标。

### 预测分析

机器学习和预测分析之间有一些重叠领域。虽然像逻辑回归和线性回归这样的常规方法既属于机器学习也属于预测分析，但像决策树、随机森林这样的高级算法则主要是机器学习。在预测分析下，问题的目标范围较窄，旨在预测未来某个时间点特定变量的值。预测分析严重依赖统计学，而机器学习则更多地是统计学、编程和数学的结合。一个典型的预测分析师会花费大量时间计算t平方、F统计量、ANOVA、卡方或普通最小二乘。诸如数据是否正态分布或偏斜、应该使用学生t分布还是双曲线分布、alpha值应该取5%还是10%等问题一直困扰着他们。他们在细节中寻找魔鬼。而机器学习设计师则不会为这些问题烦恼。他们的烦恼完全不同，他们纠结于精度提升、假阳性率最小化、异常处理、运行标准化或K折交叉验证。

预测分析师大多使用Excel等工具。情景分析或目标搜索是他们的首选。他们偶尔使用VBA或宏，很少编写冗长的代码。人工智能设计师则将所有精力投入到编写复杂代码以理解常规功能之外的东西，他们使用R、Python、SaaS等工具。编程是他们的本职工作，修复bug和在各种场景下进行测试是日常流程。

这些差异也导致了他们工作和薪酬的显著差异。虽然预测分析师已是过去式，但人工智能才是未来。一个普通的人工智能设计师或数据科学家（如今通常这样称呼）的薪酬比普通软件工程师或预测分析师高出60-80%，他们是当今技术赋能世界的关键驱动者。Uber、亚马逊以及现在的自动驾驶汽车也仅仅是因为他们才成为可能。

#### 机器学习与预测分析的深度对比（信息图）

| 机器学习 | 预测分析 |
|---|---|
| 可以被视为人工智能的一个子领域。 | 是一个涵盖包括预测分析在内的多个子领域的通用术语。 |
| 严重依赖编码 | 主要面向流行编程，用户无需编写大量代码 |
| 被视为源自软件工程，例如软件工程可以被视为其父领域 | 统计学可以被视为其父领域 |
| 它是明天的创新 | 它正在变得过时 |
| 它以计算机为主导，包含许多难以理解但能带来理想结果的复杂方法，如深度学习 | 统计学可以被视为其父领域 |
| 使用SaaS、Python和R等工具 | 使用Excel、SPSS和Minitab等工具 |
| 范围广泛且不断扩展 | 范围和应用相对有限。 |

## 第七章：时间序列与信号处理

什么是时间序列？
时间序列是在日常时间间隔内记录的一系列观测值。

### 2. 如何在Python中导入时间序列？

根据观测的频率，时间序列通常也可以是每小时、每天、每周、每月、每季度和每年的。有时，你可能还有秒级和毫秒级的时间序列，例如，每时每刻的点击次数和访客数量等。

为什么要分析时间序列？
因为这是在建立序列预测之前的初步步骤。

此外，时间序列预测具有巨大的商业意义，因为对高效运营和销售至关重要的东西，如网站的访问量、股票价格等，本质上都是时间序列数据。

那么，分析时间序列包括什么？
时间序列分析包括理解序列内在性质的独特方面，以便你能够更好地进行必要且准确的预测。

那么如何导入时间序列数据？
时间序列的数据通常存储在`.csv`文件或其他电子表格格式中，并包含两列：日期和测量值。

我们需要利用pandas包中的`read_csv()`函数来读取时间序列数据集（一个关于澳大利亚药品销售的csv文件）作为pandas数据框。添加`parse_dates=['date']`参数将使日期列被解析为日期字段。

```python
from dateutil.parser import parse
import matplotlib as mpl
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np
import pandas as pd
plt.rcParams.update({'figure.figsize': (10, 7), 'figure.dpi': 120})
# Import as Dataframe
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv', parse_dates=['date'])
df.head()
ser = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv', parse_dates=['date'], index_col='date')
ser.head()
```

### 3. 什么是面板数据？

面板数据也是一种基于时间的数据集。
关键在于，与时间序列不同，它还包括至少一个在相同时间段内测量的相关变量。
通常，面板数据中存在的列包含描述性变量，如果这些变量在未来的预测期内可以获取，那么它们对于预测Y（目标变量）会很有帮助。
面板数据的一个示例如下所示。

```python
# dataset source: https://github.com/rouseguy
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/MarketArrivals.csv')
df = df.loc[df.market=='MUMBAI', :]
df.head()
```

### 可视化时间序列

让我们用matplotlib来绘制这个序列。

```python
# Time series data source: fpp package in R.
import matplotlib.pyplot as plt
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv', parse_dates=['date'], index_col='date')

# Draw Plot
def plot_df(df, x, y, title="", xlabel='Date', ylabel='Value', dpi=100):
    plt.figure(figsize=(16,5), dpi=dpi)
    plt.plot(x, y, color='tab:red')
    plt.gca().set(title=title, xlabel=xlabel, ylabel=ylabel)
    plt.show()

plot_df(df, x=df.index, y=df.value, title='Monthly adversarial to diabetic medicine deals in Australia from 1992 to 2008.')

# Import facts
df = pd.read_csv('datasets/AirPassengers.csv', parse_dates=['date'])
x = df['date'].values
y1 = df['value'].values

# Plot
fig, ax = plt.subplots(1, 1, figsize=(16,5), dpi= 120)
plt.fill_between(x, y1=y1, y2=-y1, alpha=0.5, linewidth=2, color='seagreen')
plt.ylim(-800, 800)
plt.title('Air Passengers (Two Side View)', fontsize=16)
plt.hlines(y=0, xmin=np.min(df.date), xmax=np.max(df.date), linewidth=.5)
plt.show()
```

由于这是一个每月的时间序列，并且始终遵循特定的模式，你可以将每一年作为单独的线绘制在同一张图上。这为你提供了一个机会，可以并排查看每年的模式。

### 时间序列的季节性图

```python
# Import Data
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv', parse_dates=['date'], index_col='date')
df.reset_index(inplace=True)

# Prepare information
df['year'] = [d.year for d in df.date]
df['month'] = [d.strftime('%b') for d in df.date]
years = df['year'].unique()

# Prep Colors
np.random.seed(100)
mycolors = np.random.choice(list(mpl.colors.XKCD_COLORS.keys()), len(years), replace=False)

# Draw Plot
plt.figure(figsize=(16,12), dpi= 80)
for i, y in enumerate(years):
    if i > 0:
        plt.plot('month', 'value', data=df.loc[df.year==y, :], color=mycolors[i], label=y)
        plt.text(df.loc[df.year==y, :].shape[0]-.9, df.loc[df.year==y, 'value'][-1:].values[0], y, fontsize=12, color=mycolors[i])

# Decoration
plt.gca().set(xlim=(-0.3, 11), ylim=(2, 30), ylabel='$Drug Sales')
plt.xlabel('$Month$')
plt.yticks(fontsize=12, alpha=.7)
plt.title("Seasonal Plot of Drug Sales Time Series", fontsize=20)
plt.show()
```

### 按月（季节性）和按年（趋势）分布的箱线图

你可以按常规间隔汇总数据，并了解特征在给定年份或月份内的分布情况，以及它随时间的变化情况。

```python
# Import Data
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv', parse_dates=['date'], index_col='date')
df.reset_index(inplace=True)

# Prepare data
df['year'] = [d.year for d in df.date]
df['month'] = [d.strftime('%b') for d in df.date]
years = df['year'].unique()

# Draw Plot
fig, axes = plt.subplots(1, 2, figsize=(20,7), dpi= 80)
sns.boxplot(x='year', y='value', data=df, ax=axes[0])
sns.boxplot(x='month', y='value', data=df.loc[~df.year.isin([1991, 2008]), :])

# Set Title
axes[0].set_title('Year-wise Box Plot\n(The Trend)', fontsize=18);
axes[1].set_title('Month-wise Box Plot\n(The Seasonality)', fontsize=18)

plt.show()
```

![](img/313ab6ea359d3c7b067059281abf5b0a_139_0.png)

### 按年和按月的箱线图

箱线图使按年和按月的分布变得清晰。此外，在按月的箱线图中，12月和1月的药品销售额肯定更高，这可以归因于节假日季节。

到目前为止，我们已经考虑了相似性以理解模式。现在，如何找出与正常模式的任何偏差？

### 时间序列中的模式

任何序列都可以分为以下部分：基础水平 + 趋势 + 季节性 + 误差

当在时间序列中观察到递增或递减的趋势时，就出现了模式。而当由于季节性因素，在常规间隔之间存在明显的重复实例时，则考虑季节性。这可能是由于一年的长度、月份中的日期、工作日甚至一天中的时间造成的。

然而，并非每个时间序列都必须同时具有模式和季节性。一个时间序列可能没有明显的模式，但具有季节性。反之亦然。

因此，一个时间序列可能被预测为模式、季节性和误差项的组合。

```python
fig, axes = plt.subplots(1,3, figsize=(20,4), dpi=100)

pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/guinearice.csv', parse_dates=['date'], index_col='date').plot(title='Trend Only', legend=False, ax=axes[0])

pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/sunspotarea.csv', parse_dates=['date'], index_col='date').plot(title='Seasonality Only', legend=False, ax=axes[1])

pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/AirPassengers.csv', parse_dates=['date'], index_col='date').plot(title='Trend and Seasonality', legend=False, ax=axes[2])
```

### 时间序列中的模式

另一个需要考虑的方面是周期性行为。当序列中的上升和下降趋势并非以固定的时间间隔出现时，就会发生这种情况。需要注意的是，不要将“周期性”影响与“季节性”影响混淆。

那么，如何区分“周期性”与“季节性”模式呢？

如果模式的频率不再是固定的，那么它就是周期性的。因为，与季节性不同，周期性影响通常受到商业和其他经济因素的影响。

6.  加法和乘法时间序列

根据趋势和季节性的考虑，时间序列可以被建模为加法或乘法形式，其中序列中的每个值都可以表示为各组成部分的和或积：

加法时间序列：

值 = 基础水平 + 趋势 + 季节性 + 误差

乘法时间序列：

值 = 基础水平 x 趋势 x 季节性 x 误差

7.  如何将时间序列分解为其组成部分？

你可以通过将序列视为基础水平、趋势、季节性和残差的加法或乘法组合，来对时间序列进行经典分解。

`statsmodels` 中的 `seasonal_decompose` 函数可以方便地实现此功能。

```python
from statsmodels.tsa.seasonal import seasonal_decompose
from dateutil.parser import parse
```

```python
# Import Data
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/acea/a10.csv', parse_dates=['date'], index_col='date')
```

```python
# Multiplicative Decomposition
result_mul = seasonal_decompose(df['value'], model='multiplicative', extrapolate_trend='freq')
```

```python
# Additive Decomposition
result_add = seasonal_decompose(df['value'], model='additive', extrapolate_trend='freq')
```

```python
# Plot
plt.rcParams.update({'figure.figsize': (10,10)})
result_mul.plot().suptitle('Multiplicative Decompose', fontsize=22)
result_add.plot().suptitle('Additive Decompose', fontsize=22)
plt.show()
```

### 加法与乘法分解

设置 `extrapolate_trend='freq'` 可以处理趋势和残差在序列开始部分的任何缺失值。

如果你仔细观察加法分解的残差，会发现其中仍残留一些模式。然而，乘法分解的残差看起来非常随机，这是很好的。因此，对于这个特定的序列，理想情况下应优先选择乘法分解。

趋势、季节性和最终组成部分的数值输出存储在 `result_mul` 对象本身中。让我们提取它们并放入一个数据框中。

```python
# Extract the Components -

# Actual Values = Product of (Seasonal * Trend * Resid)

df_reconstructed = pd.concat([result_mul.seasonal, result_mul.trend,
result_mul.resid, result_mul.observed], axis=1)

df_reconstructed.columns = ['seas', 'pattern', 'resid', 'actual_values']

df_reconstructed.head()
```

如果你检查一下，`seas`、`pattern` 和 `resid` 列的乘积应该完全等于 `actual_values`。

### 8. 平稳与非平稳时间序列

平稳性是时间序列的一个属性。平稳序列是指其值不随时间变化的序列。

也就是说，序列的统计特性（如均值、方差和自相关）随时间保持恒定。序列的自相关仅仅是序列与其过去值之间的相关性，这一点稍后会详细说明。

平稳时间序列也意味着没有季节性影响。

那么，如何判断一个序列是否平稳呢？让我们绘制一些图表来说明：

## 平稳与非平稳时间序列

上图来源于 R 语言的 TSTutorial。

那么，为什么平稳序列很重要？为什么我还在讨论它？

我稍后会解释，但要明白，可以通过应用适当的变换使时间序列变得平稳。大多数统计预测方法都是为处理平稳时间序列而设计的。识别过程的第一步通常是进行一些变换，将非平稳序列转换为平稳序列。

如何使时间序列平稳？

你可以通过以下方法使序列平稳：

- 1. 对序列进行差分（一次或多次）
- 2. 取序列的对数
- 3. 取序列的 n 次方根
- 4. 以上方法的组合

使序列平稳化最常用且有效的方法是至少对序列进行一次差分，直到它变得近似平稳。

那么，什么是差分？

如果 `Y_t` 是时间 `t` 的值，那么 `Y` 的一阶差分就是 `Yt – Yt-1`。用更简单的话说，对序列进行差分就是用当前值减去前一个值。

如果一阶差分不能使序列平稳，你可以进行二阶差分。依此类推。

例如，考虑以下序列：[1, 5, 2, 12, 20]

一阶差分得到：[5-1, 2-5, 12-2, 20-12] = [4, -3, 10, 8]

二阶差分得到：[-3-4, -10-3, 8-10] = [-7, -13, -2]

### 9. 为什么在预测前要将非平稳序列平稳化？

预测平稳序列相当简单，而且估计值更加可靠。

一个主要原因是，自回归预测模型本质上是使用序列自身的滞后值作为预测变量的线性回归模型。

我们知道，如果预测变量（X 变量）彼此不相关，线性回归效果最好。因此，平稳化序列可以解决这个问题，因为它消除了任何持续的自相关，从而使预测模型中的预测变量（序列的滞后值）近似独立。

既然我们已经确定平稳化序列很重要，那么如何检验给定的序列是否平稳呢？

### 10. 如何检验平稳性？

可以通过观察序列的图（如前所述）来确定序列的平稳性。

另一种方法是将序列分成至少两个相邻部分，并计算均值、方差和自相关等摘要统计量。如果这些统计量差异很大，那么该序列很可能不是平稳的。

然而，你需要一种定量的方法来确定给定的序列是否平稳。这可以通过称为“单位根检验”的统计检验来实现。有多种类型的检验，用于检验时间序列是否非平稳且具有单位根。

单位根检验有多种实现方式，例如：

- 1. 增广迪基-富勒检验（ADF 检验）
- 2. KPSS 检验（趋势平稳检验）
- 3. 菲利普斯-佩龙检验（PP 检验）

最常用的是 ADF 检验，其原假设是时间序列具有单位根且是非平稳的。因此，在 ADF 检验中，如果 P 值小于显著性水平（0.05），你就拒绝原假设。

另一方面，KPSS 检验用于检验趋势平稳性。其原假设和 P 值的解释与 ADF 检验正好相反。下面的代码使用 Python 的 `statsmodels` 包执行了这两种检验。

```python
from statsmodels.tsa.stattools import adfuller, kpss

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/acea/a10.csv', parse_dates=['date'])

# ADF Test
```

### ADF检验与KPSS检验

```python
result = adfuller(df.value.values, autolag='AIC')
print(f'ADF Statistic: {result[0]}')
print(f'p-value: {result[1]}')
for key, value in result[4].items():
    print('Critical Values:')
    print(f' {key}, {value}')

# KPSS Test
result = kpss(df.value.values, regression='c')
print('\nKPSS Statistic: %f' % result[0])
print('p-value: %f' % result[1])
for key, value in result[3].items():
    print('Critical Values:')
    print(f' {key}, {value}')
```

ADF统计量: 3.14518568930674
p值: 1.0
临界值:
1%, -3.465620397124192
临界值:
5%, -2.8770397560752436
临界值:
10%, -2.5750324547306476
KPSS统计量: 1.313675
p值: 0.010000
临界值:
10%, 0.347
临界值:
5%, 0.463
临界值:
2.5%, 0.574
临界值:
1%, 0.739

白噪声与平稳序列有什么区别？

与平稳序列类似，白噪声在时间上同样不发生变化，即其均值和方差在一段时间后不会改变。无论如何，关键在于，白噪声是完全随机的，且均值为零。

白噪声中没有任何模式。如果你将调频收音机中的声音信号视为一个时间序列，那么你在频道之间听到的清晰静电声就是白噪声。

从科学上讲，一个均值为零的完全随机数序列就是白噪声。

```python
randvals = np.random.randn(1000)
pd.Series(randvals).plot(title='Random White Noise', color='k')
```

![随机白噪声](img/313ab6ea359d3c7b067059281abf5b0a_149_0.png)

### 如何对时间序列进行去趋势处理

对时间序列进行去趋势处理，就是从时间序列中移除趋势成分。然而，如何消除趋势呢？有多种不同的方法。

1.  从时间序列中减去最佳拟合线。这条最佳拟合线可以通过以时间步长为自变量的线性回归模型获得。对于更复杂的模式，你可能需要在模型中使用二次项（x^2）。
2.  减去我们之前观察到的时间序列分解得到的趋势成分。
3.  减去均值。
4.  应用滤波器，如Baxter-King滤波器（`statsmodels.tsa.filters.bkfilter`）或Hodrick-Prescott滤波器（`statsmodels.tsa.filters.hpfilter`），以移除移动平均趋势线或周期性部分。

我们将执行前两种方法。

```python
# Using scipy: Subtract the line of best fit
from scipy import signal

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'])

detrended = signal.detrend(df.value.values)

plt.plot(detrended)
plt.title('Drug Sales detrended by means of subtracting the least squares fit', fontsize=16)
```

![通过减去最小二乘拟合进行去趋势](img/313ab6ea359d3c7b067059281abf5b0a_150_0.png)

```python
# Using statsmodels: Subtracting the Trend Component.
from statsmodels.tsa.seasonal import seasonal_decompose

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date')

result_mul = seasonal_decompose(df['value'], model='multiplicative', extrapolate_trend='freq')
detrended = df.value.values - result_mul.trend
plt.plot(detrended)
plt.title('Drug Sales detrended by subtracting the trend part', fontsize=16)
```

![通过减去趋势成分进行去趋势](img/313ab6ea359d3c7b067059281abf5b0a_151_0.png)

### 如何对时间序列进行去季节性处理？

对时间序列进行去季节性处理也有不同的方法。以下是一些方法：

1.  取一个大小等于季节性窗口的移动平均值。这将同时平滑序列。
2.  对序列进行季节性差分（从当前值中减去上一季节的值）。
3.  将序列除以从STL分解中获得的平均指数。

如果除以平均指数效果不佳，可以尝试对序列取对数，然后再进行去季节性处理。之后可以通过取指数恢复到原始尺度。

```python
# Subtracting the Trend Part.
df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date')

# Time Series Decomposition
result_mul = seasonal_decompose(df['value'], model='multiplicative', extrapolate_trend='freq')

# Deseasonalize
deseasonalized = df.value.values / result_mul.seasonal

# Plot
plt.plot(deseasonalized)
plt.title('Drug Sales Deseasonalized', fontsize=16)
plt.plot()
```

![去季节性时间序列](img/313ab6ea359d3c7b067059281abf5b0a_152_0.png)

### 如何检查时间序列的季节性？

通常的方法是绘制序列图，并查看在固定时间间隔内是否存在可重复的模式。因此，季节性的变化是由时钟或日历控制的：

1.  一天中的小时
2.  一个月中的天
3.  每周
4.  每月
5.  每年

然而，如果你需要逐步确定地检查季节性，可以使用自相关函数（ACF）图。关于ACF的更多信息将在后续章节中介绍。但是，当存在强烈的季节性模式时，ACF图通常会在季节性窗口的倍数处显示出明显的重复峰值。

例如，药品销售时间序列是一个月度序列，模式每年重复一次。因此，你可以看到在第12、24、36...行处出现峰值。

我需要提醒你，在实际数据集中，如此强烈的模式并不一定可见，并且可能被任何噪声扭曲，因此你需要仔细观察才能捕捉到这些模式。

```python
from pandas.plotting import autocorrelation_plot

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv')

# Draw Plot
plt.rcParams.update({'figure.figsize': (9, 5), 'figure.dpi': 120})
autocorrelation_plot(df.value.tolist())
```

![自相关图](img/313ab6ea359d3c7b067059281abf5b0a_154_0.png)

或者，如果你想要一个统计检验，CH检验可以确定是否需要进行常规差分以使序列平稳化。

### 如何处理时间序列中的缺失值？

有时，你的时间序列会有缺失的日期/时间。这意味着这些时间段的数据没有被捕获或不可用。因此，这些天的值可能为零，在这种情况下，你可以用零填充这些时间段。

此外，对于时间序列，你通常不应该用序列的均值替换缺失值，特别是如果序列不是平稳的。作为快速解决方法，你可能想做的是向前填充前一个值。

然而，根据序列的性质，在得出结论之前，你需要考虑多种方法。除了归因之外，一些有效的选择包括：

-   向后填充
-   线性插值
-   二次插值
-   最近邻均值
-   正常对应物的均值

为了量化归因性能，我手动向时间序列引入缺失值，用上述方法进行归因，然后计算归因值与实际值的均方误差。

```python
# Create dataset
from scipy.interpolate import interp1d
from sklearn.metrics import mean_squared_error

df_orig = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/ace/a10.csv', parse_dates=['date'], index_col='date').head(100)
df = pd.read_csv('datasets/a10_missings.csv', parse_dates=['date'], index_col='date')

fig, axes = plt.subplots(7, 1, sharex=True, figsize=(10, 12))
plt.rcParams.update({'xtick.bottom': False})

#### 1. Actual
df_orig.plot(title='Actual', ax=axes[0], label='Actual', color='red', style=".- ")
df.plot(title='Actual', ax=axes[0], label='Actual', color='green', style=".- ")
axes[0].legend(["Missing Information", "Accessible Data"])

#### 2. Forward Fill
df_ffill = df.ffill()
error = np.round(mean_squared_error(df_orig['value'], df_ffill['value']), 2)
df_ffill['value'].plot(title='Forward Fill (MSE: ' + str(error) + ")", ax=axes[1], label='Forward Fill', style=".- ")
```

#### 3. 向后填充

```python
df_bfill = df.bfill()

blunder = np.round(mean_squared_error(df_orig['value'],
    df_bfill['value']), 2)

df_bfill['value'].plot(title="Backward Fill (MSE: " + str(error) + ")",
    ax=axes[2], label='Back Fill', color='firebrick', style=".- ")
```

#### 4. 线性插值

```python
df['rownum'] = np.arange(df.shape[0])

df_nona = df.dropna(subset = ['value'])

f = interp1d(df_nona['rownum'], df_nona['value'] )

df['linear_fill'] = f(df['rownum'])

mistake = np.round(mean_squared_error(df_orig['value'],
    df['linear_fill']), 2)

df['linear_fill'].plot(title="Linear Fill (MSE: " + str(error) + ")",
    ax=axes[3], label='Cubic Fill', color='brown', style=".- ")
```

#### 5. 三次插值

```python
f2 = interp1d(df_nona['rownum'], df_nona['value'], kind='cubic')

df['cubic_fill'] = f2(df['rownum'])

mistake = np.round(mean_squared_error(df_orig['value'],
    df['cubic_fill']), 2)

df['cubic_fill'].plot(title="Cubic Fill (MSE: " + str(error) + ")",
    ax=axes[4], label='Cubic Fill', color='red', style=".- ")
```

# 附加参考：

- https://docs.scipy.org/doc/scipy/reference/tutorial/interpolate.html
- https://docs.scipy.org/doc/scipy/reference/interpolate.html

#### 6. 最近 n 个过去邻居的均值

```python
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
```

```python
df['knn_mean'] = knn_mean(df.value.values, 8)
mistake = np.round(mean_squared_error(df_orig['value'],
    df['knn_mean']), 2)
df['knn_mean'].plot(title="KNN Mean (MSE: " + str(error) +")",
    ax=axes[5], label='KNN Mean', color='tomato', alpha=0.5, style=".- ")
```

#### 7. 季节性均值

```python
def seasonal_mean(ts, n, lr=0.7):
    """
    处理季节性间隔上的值的均值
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

mistake = np.round(mean_squared_error(df_orig['value'],
    df['seasonal_mean']), 2)

df['seasonal_mean'].plot(title="Seasonal Mean (MSE: " + str(error)
    +")", ax=axes[6], label='Seasonal Mean', color='blue', alpha=0.5,
    style=".- ")
```

# 缺失值处理

根据你希望插补的精确程度，你同样可以考虑以下方法。

1. 如果你有解释性特征，可以使用预测模型，如随机森林或 k-近邻 来预测它。
2. 如果你有充足的过去观测值，可以预测缺失值。
3. 如果你有充足的未来观测值，可以回测缺失值。
4. 从先前周期预测值。

### 16. 什么是自相关和偏自相关函数？

自相关实际上是一个序列与其自身滞后值的相关性。如果一个序列具有强自相关性，这意味着该序列的先前估计值（滞后值）可能对预测当前值有用。

偏自相关同样传达类似的信息，但它传达的是序列与其滞后值之间的纯粹相关性，排除了中间滞后值的相关性贡献。

```python
from statsmodels.tsa.stattools import acf, pacf

from statsmodels.graphics.tsaplots import plot_acf, plot_pacf

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv')

# 计算最多 50 个滞后的 ACF 和 PACF

# acf_50 = acf(df.value, nlags=50)

# pacf_50 = pacf(df.value, nlags=50)

# 绘制图表

fig, axes = plt.subplots(1,2,figsize=(16,3), dpi= 100)
plot_acf(df.value.tolist(), lags=50, ax=axes[0])
plot_pacf(df.value.tolist(), lags=50, ax=axes[1])
```

ACF 和 PACF

如何解释偏自相关函数？
那么你如何计算偏自相关呢？
一个序列滞后 (k) 的偏自相关是

该滞后在 Y 的自回归方程中的系数。Y 的自回归方程就是 Y 以其自身滞后值为预测变量的线性回归。

例如，如果 Y_t 是当前序列，Y_t-1 是 Y 的滞后 1，那么滞后 3 (Y_t-3) 的偏自相关就是以下方程中 Y_t-3 的系数 $\alpha_3$：

$$Y_t = \alpha_0 + \alpha_1 Y_{t-1} + \alpha_2 Y_{t-2} + \alpha_3 Y_{t-3}$$

自回归方程

# 滞后图

滞后图是时间序列与其自身滞后值的散点图。它通常用于检查自相关性。如果序列中存在任何模式，如你下面看到的，那么该序列就是自相关的。如果没有这样的模式，该序列很可能是随机的白噪声。

在下面的太阳黑子季度时间序列模型中，随着 n_lag 的增加，图表变得越来越分散。

```python
from pandas.plotting import lag_plot

plt.rcParams.update({'ytick.left' : False, 'axes.titlepad':10})

# 导入

ss = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/sunspotarea.csv')

a10 = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv')
```

# 绘图

```python
fig, axes = plt.subplots(1, 4, figsize=(10,3), sharex=True, sharey=True, dpi=100)

for i, ax in enumerate(axes.flatten()[:4]):
    lag_plot(ss.value, lag=i+1, ax=ax, c='firebrick')
    ax.set_title('Lag ' + str(i+1))

fig.suptitle('Lag Plots of Sun Spots Region \n(Points get large and dispersed with increasing lag -> lesser correlation)\n', y=1.15)

fig, axes = plt.subplots(1, 4, figsize=(10,3), sharex=True, sharey=True, dpi=100)

for i, ax in enumerate(axes.flatten()[:4]):
    lag_plot(a10.value, lag=i+1, ax=ax, c='firebrick')
    ax.set_title('Lag ' + str(i+1))

fig.suptitle('Lag Plots of Drug Sales', y=1.05)

plt.show()
```

滞后图 药品销售

滞后图 太阳黑子

如何检查时间序列的可预测性？

一个时间序列的规律性和可重复模式越多，就越容易预测。'近似熵'可用于衡量时间序列变化的规律性和不规则性。

近似熵越高，预测它就越困难。

另一个更高级的替代方法是'样本熵'。

样本熵类似于近似熵，但在评估复杂性时，即使对于较小的时间序列也更一致。例如，一个数据点较少的不规则时间序列可能比一个更'正常'的时间序列具有更低的'近似熵'，而一个更长的随机时间序列将具有更高的'近似熵'。

样本熵很好地处理了这个问题。请参见下面的示例。

```python
# https://en.wikipedia.org/wiki/Approximate_entropy

ss = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/sunspotarea.csv')

a10 = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv')

rand_small = np.random.randint(0, 100, size=36)

rand_big = np.random.randint(0, 100, size=136)

def ApEn(U, m, r):
    """计算近似熵"""
    def _maxdist(x_i, x_j):
        return max([abs(ua - va) for ua, va in zip(x_i, x_j)])

    def _phi(m):
        x = [[U[j] for j in range(i, i + m - 1 + 1)] for i in range(N - m + 1)]
        C = [len([1 for x_j in x if _maxdist(x_i, x_j) <= r])/(N - m + 1.0) for x_i in x]
        return (N - m + 1.0)**(- 1) * sum(np.log(C))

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

# https://en.wikipedia.org/wiki/Sample_entropy
```

def SampEn(U, m, r):
    """样本熵"""
    def _maxdist(x_i, x_j):
        return max([abs(ua - va) for ua, va in zip(x_i, x_j)])
    def _phi(m):
        x = [[U[j] for j in range(i, i + m)] for i in range(N - m + 1)]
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

### 如何以及为何要平滑时间序列？

平滑时间序列可能在以下方面有所帮助：

-   降低信号中的噪声影响，以获得对无噪声序列的现实估计。
-   序列的平滑形式可以作为一个特征来解释原始序列本身。
-   更好地可视化潜在模式。

那么，如何平滑一个序列呢？我们必须讨论以下技术：

1.  取移动平均
2.  进行LOESS平滑（局部回归）
3.  进行LOWESS平滑（局部加权回归）

移动平均仅仅是定义宽度的移动窗口的平均值。然而，你应该明智地选择窗口宽度，因为过大的窗口大小会过度平滑序列。例如，一个等于季节跨度（例如，对于月度序列是12）的窗口大小，将有效地消除季节性影响。

LOESS，即“局部回归”的缩写，在每个点的邻近区域拟合多个回归模型。它在`statsmodels`包中实现，你可以使用`frac`参数来控制平滑程度，该参数决定了拟合回归模型时应考虑的邻近数据点的比例。

```python
from statsmodels.nonparametric.smoothers_lowess import lowess
plt.rcParams.update({'xtick.bottom' : False, 'axes.titlepad':5})

# 导入
df_orig = pd.read_csv('datasets/elecequip.csv', parse_dates=['date'], index_col='date')

# 1. 移动平均
df_ma = df_orig.value.rolling(3, center=True, closed='both').mean()

# 2. Loess平滑（5% 和 15%）
df_loess_5 = pd.DataFrame(lowess(df_orig.value,
np.arange(len(df_orig.value)), frac=0.05)[:, 1], index=df_orig.index,
columns=['value'])

df_loess_15 = pd.DataFrame(lowess(df_orig.value,
np.arange(len(df_orig.value)), frac=0.15)[:, 1], index=df_orig.index,
columns=['value'])

# 绘图

fig, axes = plt.subplots(4,1, figsize=(7, 7), sharex=True,
dpi=120)

df_orig['value'].plot(ax=axes[0], color='k', title='原始
序列')
df_loess_5['value'].plot(ax=axes[1], title='Loess平滑 5%')
df_loess_15['value'].plot(ax=axes[2], title='Loess平滑 15%')
df_ma.plot(ax=axes[3], title='移动平均 (3)')
fig.suptitle('如何平滑时间序列', y=0.95,
fontsize=14)

plt.show()
```

![](img/313ab6ea359d3c7b067059281abf5b0a_167_0.png)

### 平滑时间序列

如何利用格兰杰因果检验来理解一个时间序列是否有助于预测另一个？

格兰杰因果检验用于确定一个时间序列是否有助于预测另一个。

格兰杰因果检验是如何工作的？

它基于这样的可能性：如果X导致Y，那么基于Y的过去值和X的过去值对Y的预测，应该优于仅基于Y的过去值对Y的预测。

因此，请注意，格兰杰因果检验不应用于测试Y的滞后是否导致Y。相反，它通常仅用于外生（非Y滞后）变量。

它在`statsmodels`包中实现得很好。

它接受一个具有两列的二维数组作为第一个参数。特征在第一列，指示变量（X）在第二列。

零假设是：第二列中的序列不会格兰杰导致第一列中的序列。如果P值小于显著性水平（0.05），那么你拒绝零假设，并得出结论：指定的X滞后实际上是有用的。

第二个参数`maxlag`表示测试中应包含Y的多少个滞后。

```python
from statsmodels.tsa.stattools import grangercausalitytests

df = pd.read_csv('https://raw.githubusercontent.com/selva86/datasets/master/a10.csv', parse_dates=['date'])

df['month'] = df.date.dt.month

grangercausalitytests(df[['value', 'month']], maxlag=2)
```

格兰杰因果检验

滞后数（无零） 1

基于SSR的F检验：F=54.7797 , p=0.0000 , df_denom=200, df_num=1

基于SSR的卡方检验：chi2=55.6014 , p=0.0000 , df=1

似然比检验：chi2=49.1426 , p=0.0000 , df=1

参数F检验：F=54.7797 , p=0.0000 , df_denom=200, df_num=1

格兰杰因果检验

滞后数（无零） 2

基于SSR的F检验：F=162.6989, p=0.0000 , df_denom=197, df_num=2

基于SSR的卡方检验：chi2=333.6567, p=0.0000 , df=2

似然比检验：chi2=196.9956, p=0.0000 , df=2

参数F检验：F=162.6989, p=0.0000 , df_denom=197, df_num=2

在上述案例中，所有检验的P值均为零。因此，“月份”无疑可以用来预测航空旅客数量。

### Python中的信号是什么？

信号类似于事件的通知。当系统中发生事件时，会产生一个信号来通知不同的组件该事件。例如，如果你按下Ctrl + c，会产生一个名为SIGINT的信号，任何程序都可以通过读取该信号来了解该事件。信号使用整数来唯一标识。

#### Python信号处理

Python的`signal`模块对于Python中几乎所有关键的信号处理活动都是必需的。

要了解Python信号处理的工作原理，我们需要考虑“信号处理器”。信号处理器是一个任务或程序，当检测到特定信号时执行。处理器接受两个参数，即信号编号和一个帧。

你可以在处理器中打印一行或启动其他任务来响应信号。`signal.signal()`函数将处理器分配给一个信号。现在，不再赘述，让我们看一个例子。

### Python信号示例

以下示例展示了如何编程系统以响应SIGINT信号。

```python
import signal
import time
def handler(a, b): # 表示处理器
    print("Signal Number:", a, " Frame: ", b)
signal.signal(signal.SIGINT, handler) # 将处理器分配给信号SIGINT
while 1:
    print("Press ctrl + c") # 等待SIGINT
    time.sleep(10)
```

第1行和第2行导入了将在程序中使用的`signal`和`time`模块。

信号处理器在第5到6行定义。它打印信号的整数值以及随信号一起接收的帧。

第8行使用`signal.signal()`函数将处理器分配给信号SIGINT。这意味着每次CPU接收到“ctrl + c”信号时，都会调用潜在的处理器。

第10到12行是为了让软件无限期运行而编写的。

要执行此程序，请将代码保存为`python_signal.py`，并在同一文件夹中打开命令窗口。然后在路径窗口中运行命令`python python_signal.py`。应用程序应该会开始运行。现在按ctrl + c以获得以下结果。你也可以通过关闭路径窗口或按ctrl + z来结束应用程序。

下图展示了上述Python信号处理示例产生的输出。

```
pankaj:signal_processing pankaj$ python3.6 python_signal.py
Press ctrl + c
^CSignal Number: 2  Frame:  <frame object at 0x101268a20>

Press ctrl + c
^CSignal Number: 2  Frame:  <frame object at 0x101268a20>

^Z
[2]+  Stopped                 python3.6 python_signal.py
pankaj:signal_processing pankaj$
```

### Python信号警报

我们再看一个示例来展示SIGALARM信号的使用。

```python
import signal

import time

def alarm_handler(signum, stack):

    print('Alarm at:', time.ctime())

signal.signal(signal.SIGALRM, alarm_handler)  # 将alarm_handler分配给SIGALARM

signal.alarm(4) # 设置四秒后的警报

print('Current time:', time.ctime())
```

`time.sleep(6)` # 为警报触发预留充足的延迟时间

上述Python警告信号程序产生以下输出。

在此模型中，明显在第12行设置了延迟，目的是使应用程序不会在警报时间之前提前终止。警报在四秒后设置（第10行），而`alarm_handler`则执行警报所需的操作。

### Python信号处理概述

需要记住的是，信号在不同操作系统中并不相同。部分信号在所有操作系统中通用，而另一些则不然。此外，在处理字符串时，只有进程的主线程才能接收信号。

### 结论

很高兴看到你读完了《*Python数据分析*》。希望你已掌握了关于当前可用最佳数据分析程序的丰富知识。

如果你喜欢其中的所有信息并觉得非常有用，那么在亚马逊上留下好评将非常感谢！除此之外，希望你能将书中所有内容应用到你当前对数据分析和Python整体的兴趣中。我们也希望所有的图表、图形和示例都易于理解，以便你能够比较它们所使用的过程。