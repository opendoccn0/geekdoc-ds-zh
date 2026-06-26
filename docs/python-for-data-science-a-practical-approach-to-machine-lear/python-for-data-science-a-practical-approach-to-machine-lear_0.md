# 数据科学的 Python：机器学习实用指南







![](img/image-tjtdgqwr.png)


## 致谢

我向那些在本书创作过程中发挥关键作用的个人和资源表示诚挚的感谢。他们的专业知识、指导和支持在这段旅程中弥足珍贵。

感谢你们分享对 Python、数据科学和机器学习复杂世界的深刻见解。你们的专业技术对塑造本书内容起到了关键作用。

感谢审稿人提供的全面审查和建设性反馈。你们细致的审查无疑提高了材料的质量和准确性。

数据科学社区：我向充满活力和动态的数据科学社区表示感谢，感谢其持续的灵感。社区内的集体知识和热情是本书分享实用见解的驱动力。

家人和朋友：对于我的家人和朋友，感谢你们坚定不移的支持、理解和鼓励，我深表感激。你们对这个项目的信念一直是持续的动力。

读者：最后但同样重要的是，对于踏上这段学习之旅的读者——你们对掌握数据科学和机器学习 Python 的好奇心和承诺，是推动本书影响力的燃料。

这项协作努力反映了一个热衷于推动数据科学领域发展的社区的奉献精神。感谢每一位贡献者成为《面向数据科学的 Python：机器学习实用方法》不可或缺的一部分。

## 前言

本书是一次深入数据操作、分析以及使用 Python 编程语言应用机器学习算法核心的全面旅程。其目的是为初学者和经验丰富的从业者提供所需的工具和知识，以驾驭这个动态领域的复杂性。

探索 Python 领域：本书首先为 Python 打下坚实的基础，确保读者无论其编程背景如何，都能自信地驾驭该语言的语法和数据结构。它以清晰和精确的方式揭示了 Python 的复杂性，使其成为数据分析的便捷而强大的工具。

揭示数据科学世界：在此基础上，探索深入到数据科学的基本原理。读者将找到数据清理、探索和可视化方面的全面指南，为明智的决策奠定基础。本书的实践方法确保理论概念能够立即应用，通过实践示例和练习强化学习。

实践中的机器学习：本书的核心在于其对机器学习的涵盖。从监督学习和无监督学习的基础到深度学习的复杂性，每个概念都在实际、现实世界的背景下呈现。通过清晰的解释和说明性示例，读者不仅将理解理论基础，还将获得实施和实验机器学习算法的技能。

现实世界的应用：在最后部分，本书超越了理论领域，提供了 Python 在数据科学中实际应用的见解。案例研究和现实世界的示例说明了如何运用 Python 解决复杂问题，使读者能够在各种场景中自信地应用他们的知识。

行动号召：当我们翻阅《面向数据科学的 Python：机器学习实用方法》的页面时，我希望读者不仅获得一套技能，而且培养一种心态——一种将挑战视为机遇、将数据视为等待讲述的故事、并认识到 Python 是这些叙事赋能者的心态。

## 序言

在数据科学这个充满活力的领域，Python 已经不仅仅是一种编程语言，更是一个强大的盟友，赋能数据爱好者解开隐藏在海量数据集中的奥秘。当我呈现《面向数据科学的 Python：机器学习实用方法》时，我的目标是引导你穿越这个动态的领域，提供对 Python 在数据科学和机器学习领域应用的实践性和全面性探索。

本书专为初入数据科学世界的新手以及寻求利用 Python 潜力的实用指南的经验丰富的从业者而设计。旅程始于 Python 编程的坚实基础，确保所有背景的读者都能自信地踏上这段征程。

然后我们深入数据科学的核心原理，揭示数据操作、探索和复杂性的奥秘。重点不仅在于理论，更在于即时应用。通过分步示例和练习，你将获得处理数据和提取有意义见解的技能。

本书的核心在于其对机器学习的探索。从理解基础到实施复杂算法，每一章都旨在提供理论理解和实际应用的结合。无论你是机器学习新手还是寻求深化知识，本书都提供了一幅导航这个迷人领域的路线图。

## 基础知识

我们生活在“数据时代”，这个时代拥有更强大的计算能力和更多的存储资源。这些数据或信息与日俱增，但真正的挑战在于理解所有这些数据。企业和组织正试图通过利用数据科学、数据挖掘和机器学习的概念和方法来构建智能系统来应对。其中，机器学习是计算机科学中最令人兴奋的领域。如果我们称机器学习为赋予数据意义的算法的应用和科学，这并不为过。

### 什么是机器学习？

机器学习（ML）是计算机科学的一个领域，借助它，计算机系统可以像人类一样为数据赋予意义。

简单来说，ML 是一种人工智能，它通过使用算法或方法从原始数据中提取模式。ML 的主要焦点是允许计算机系统从经验中学习，而无需显式编程或人工干预。

### 机器学习的必要性

人类，此时此刻，是地球上最聪明和最先进的物种，因为他们能够思考、评估和解决复杂问题。另一方面，人工智能仍处于初始阶段，在许多方面尚未超越人类智能。那么问题来了，为什么需要让机器学习？这样做的最合适理由是，“基于数据，高效且大规模地做出决策”。

最近，组织正在大力投资人工智能、机器学习和深度学习等新技术，以从数据中获取关键信息来执行多项现实世界的任务并解决问题。我们可以称之为机器做出的数据驱动决策，特别是为了自动化流程。这些数据驱动的决策可以用于那些本质上无法编程的问题，而不是使用编程逻辑。事实是我们离不开人类智能，但另一方面，我们都需要高效地大规模解决现实世界的问题。这就是机器学习需求产生的原因。

### 为什么以及何时让机器学习？

我们已经讨论了机器学习的必要性，但另一个问题出现了：在什么情况下我们必须让机器学习？可能存在多种情况，我们需要机器高效且大规模地做出数据驱动的决策。以下是一些让机器学习更有效的情况：

- 缺乏人类专业知识
- 动态场景
- 难以将专业知识转化为计算任务

### 机器学习模型

在讨论机器学习模型之前，我们必须理解 Mitchell 教授给出的以下 ML 的正式定义：

> “一个计算机程序被称为从经验 E 中学习，针对某类任务 T 和性能度量 P，如果它在任务 T 上的性能，由 P 衡量，随着经验 E 而提高。”

上述定义主要关注三个参数，也是任何学习算法的主要组成部分，即任务（T）、性能（P）和经验（E）。在此背景下，我们可以简化此定义为：

ML 是 AI 的一个领域，包含学习算法，这些算法：

- 提高其性能（P）
- 在执行某些任务（T）时
- 随着时间的推移和经验（E）的积累

基于以上内容，下图表示了一个机器学习模型：

![](img/image-b5g7dowj.jpg)

让我们现在更详细地讨论它们：

#### 任务（T）

从问题的角度来看，我们可以将任务 T 定义为要解决的现实世界问题。问题可以是任何事情，比如在特定位置找到最佳房价或找到最佳营销策略等。另一方面，如果我们谈论机器学习，任务的定义是不同的，因为基于 ML 的任务很难通过传统的编程方法解决。

当任务 T 基于系统必须遵循的用于操作数据点的过程时，它被称为基于 ML 的任务。基于 ML 的任务的示例包括分类、回归、结构化注释、聚类、转录等。

#### 经验（E）

顾名思义，它是从提供给算法或模型的数据点中获得的知识。一旦提供了数据集，模型将迭代运行并学习一些固有的模式。由此获得的学习被称为经验（E）。与人类学习进行类比，我们可以将这种情况想象为一个人从各种属性（如情况、关系等）中学习或获得经验。监督、无监督和强化学习是学习或获得经验的一些方式。我们的 ML 模型或算法获得的经验将用于解决任务 T。

#### 性能（P）

ML 算法应该执行任务并随着时间的推移获得经验。衡量 ML 算法是否按预期执行的度量是其性能（P）。P 基本上是一个定量指标，说明模型如何使用其经验 E 执行任务 T。有许多指标有助于理解 ML 性能，例如准确率分数、F1 分数、混淆矩阵、精确率、召回率、敏感性等。

### 机器学习的挑战

虽然机器学习正在迅速发展，在网络安全和自动驾驶汽车方面取得了重大进展，但作为整体 AI 的这一部分仍有很长的路要走。其背后的原因是 ML 未能克服许多挑战。ML 目前面临的挑战包括：

- 数据质量：为 ML 算法提供高质量的数据是最大的挑战之一。使用低质量数据会导致与数据预处理和特征提取相关的问题。
- 耗时的任务：ML 模型面临的另一个挑战是时间消耗，特别是数据获取、特征提取和检索。
- 缺乏专业人员：由于 ML 技术仍处于起步阶段，专家资源的可用性是一项艰巨的任务。
- 制定业务问题没有明确目标：业务问题没有明确的目标和明确的定义是 ML 的另一个关键挑战，因为这项技术还不太成熟。
- 过拟合问题：如果模型过拟合或欠拟合，它就不能很好地表示问题。
- 维度灾难：ML 模型面临的另一个挑战是数据点的特征过多。这可能是一个真正的障碍。
- 部署困难：ML 模型的复杂性使其在现实生活中部署相当困难。

### 机器学习的应用

机器学习是增长最快的技术，根据研究人员的说法，我们正处于 AI 和 ML 的黄金时代。它用于解决许多传统方法无法解决的现实世界复杂问题。以下是 ML 的一些现实世界应用：

- 情感分析
- 情感分析
- 错误检测和预防
- 天气预报和预测
- 股票市场分析和预测
- 语音合成
- 语音识别
- 客户细分
- 对象识别
- 欺诈检测
- 欺诈预防
- 在线购物中向客户推荐产品。

## Python 生态系统

### Python 简介

Python 是一种流行的面向对象编程语言，具有高级编程语言的功能。其易于学习的语法和可移植性使其在当今广受欢迎。以下事实为我们介绍了 Python：

- Python 由 Guido van Rossum 在荷兰 Stichting Mathematisch Centrum 开发。
- 它是作为名为‘ABC’的编程语言的后继者编写的。
- 其第一个版本于 1991 年发布。
- Python 这个名字是 Guido van Rossum 从名为 Monty Python's Flying Circus 的电视节目中挑选的。
- 它是一种开源编程语言，这意味着我们可以自由下载它并使用它来开发程序。可以从以下地址下载：
- Python 编程语言具有 Java 和 C 的特性。它具有优雅的‘C’代码，另一方面，它具有像 Java 一样的类和对象，用于面向对象编程。
- 它是一种解释型语言，这意味着 Python 程序的源代码将首先转换为字节码，然后由 Python 虚拟机执行。

### Python 的优势和劣势

每种编程语言都有其优势和劣势，Python 也不例外。

#### 优势

根据研究和调查，Python 是第五重要的语言，也是机器学习和数据科学最受欢迎的语言。这是因为 Python 具有以下优势：

- 易于学习和理解：Python 的语法更简单；因此，即使是初学者也相对容易学习和理解该语言。
- 多用途语言：Python 是一种多用途编程语言，因为它支持结构化编程、面向对象编程以及函数式编程。
- 大量模块：Python 拥有大量模块，涵盖编程的各个方面。这些模块易于使用，因此使 Python 成为一种可扩展的语言。
- 开源社区的支持：作为开源编程语言，Python 得到了非常庞大的开发者社区的支持。因此，Python 社区可以轻松修复错误。这一特性使 Python 非常健壮和适应性强。
- 可扩展性：Python 是一种可扩展的编程语言，因为它为支持大型程序提供了比 shell 脚本更好的结构。

#### 劣势

尽管 Python 是一种流行且强大的编程语言，但它有执行速度慢的弱点。

与编译语言相比，Python 的执行速度较慢，因为 Python 是一种解释型语言。这可能是 Python 社区改进的主要领域。

### 安装 Python

要在 Python 中工作，我们必须首先安装它。您可以通过以下两种方式中的任何一种执行 Python 的安装：

- 单独安装 Python
- 使用预打包的 Python 发行版：Anaconda

让我们详细讨论每一种。

#### 单独安装 Python

如果您想在计算机上安装 Python，那么您只需要下载适用于您平台的二进制代码。Python 发行版适用于 Windows、Linux 和 Mac 平台。

以下是在上述平台上安装 Python 的快速概述：

##### 在 Unix 和 Linux 平台上

借助以下步骤，我们可以在 Unix 和 Linux 平台上安装 Python：

1. 首先，转到 `https://www.python.org/downloads/`。
2. 接下来，单击链接下载适用于 Unix/Linux 的压缩源代码。
3. 现在，下载并解压文件。
4. 接下来，如果我们想自定义一些选项，可以编辑 `Modules/Setup` 文件。
5. 接下来，写入命令 `run ./configure script make install`

##### 在 Windows 平台上

借助以下步骤，我们可以在 Windows 平台上安装 Python：

1. 首先，转到 `https://www.python.org/downloads/`。
2. 接下来，单击 Windows 安装程序的链接，其中 XYZ 是我们希望安装的版本。
3. 现在，我们必须运行下载的文件。它将带我们进入 Python 安装向导，该向导易于使用。现在，接受默认设置并等待安装完成。

##### 在 Macintosh 平台上

对于 Mac OS X，推荐使用 Homebrew（一个优秀且易于使用的包安装程序）来安装 Python 3。如果您没有 Homebrew，可以使用以下命令安装：

```bash
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

可以使用以下命令进行更新：

```bash
$ brew update
```

现在，要在系统上安装 Python3，我们需要运行以下命令：

```bash
$ brew install python3
```

#### 使用预打包的 Python 发行版：Anaconda

Anaconda 是 Python 的打包编译版本，包含数据科学中广泛使用的所有库。我们可以按照以下步骤使用 Anaconda 设置 Python 环境：

步骤 1：首先，我们需要从 Anaconda 发行版下载所需的安装包。链接是 `https://www.anaconda.com/distribution/`。您可以根据需要从 Windows、Mac 和 Linux 操作系统中选择。

步骤 2：接下来，选择要安装在计算机上的 Python 版本。最新的 Python 版本是 3.7。在那里，您将获得 64 位和 32 位图形安装程序的选项。

步骤 3：选择操作系统和 Python 版本后，它将把 Anaconda 安装程序下载到您的计算机上。现在，双击该文件，安装程序将安装 Anaconda 包。

步骤 4：要检查是否已安装，请打开命令提示符并输入 Python，如下所示：

![](img/image-w5ip09gz.jpg)

### 为什么选择 Python 进行数据科学？

Python 是第五重要的语言，也是机器学习和数据科学最受欢迎的语言。以下是 Python 的特性，使其成为数据科学的首选语言：

- 广泛的包集合
- 易于原型设计
- 协作功能
- 一种语言适用于多个领域

### Python ML 生态系统的组件

在本节中，让我们讨论一些核心数据科学库，它们构成了 Python 机器学习生态系统的组件。这些有用的组件使建模成为数据科学的重要语言。虽然有许多这样的组件，但让我们在这里讨论 Python 生态系统的一些重要组件：

#### Jupyter Notebook

Jupyter 笔记本基本上提供了一个交互式计算环境，用于开发基于 Python 的数据科学应用程序。它们以前被称为 ipython 笔记本。以下是 Jupyter 笔记本的一些特性，使其成为 Python ML 生态系统最佳组件之一：

- Jupyter 笔记本可以通过逐步安排代码、图像、文本、输出等内容来说明分析过程。
- 它帮助数据科学家在开发分析过程时记录思考过程。
- 人们还可以将结果作为笔记本的一部分捕获。
- 借助 jupyter 笔记本，我们也可以与同行分享我们的工作。

##### 安装和执行

如果您使用的是 Anaconda 发行版，则无需单独安装 jupyter 笔记本，因为它已随附安装。您只需转到 Anaconda 提示符并输入以下命令：

```bash
C:\>jupyter notebook
```

按回车键后，它将在计算机的 `localhost:8888` 上启动一个笔记本服务器。如下图所示：

![](img/image-qmwdk9i7.jpg)

现在，单击“新建”选项卡后，您将获得一个选项列表。选择 Python 3，它将带您进入新笔记本开始工作。您将在以下屏幕截图中看到其概览：

![](img/image-cvphqkcb.jpg)
![](img/image-3vv87bx9.jpg)

另一方面，如果您使用的是标准 Python 发行版，则可以使用流行的 python 包安装程序 pip 安装 jupyter 笔记本。

```bash
pip install jupyter
```

##### Jupyter Notebook 中的单元格类型

以下是 jupyter 笔记本中的三种单元格类型：

- 代码单元格：顾名思义，我们可以使用这些单元格编写代码。编写代码/内容后，它将发送到与笔记本关联的内核。
- Markdown 单元格：我们可以使用这些单元格来注释计算过程。它们可以包含文本、图像、Latex 方程、HTML 标签等内容。
- 原始单元格：其中的文本按原样显示。这些单元格基本上用于添加我们不希望被 jupyter 笔记本的自动转换机制转换的文本。

#### NumPy

这是另一个有用的组件，使 Python 成为数据科学的首选语言之一。它基本上代表数值 Python，包含多维数组对象。使用 NumPy，我们可以执行以下重要操作：

- 数组上的数学和逻辑运算。
- 傅里叶变换
- 与线性代数相关的操作。

我们也可以将 NumPy 视为 MatLab 的替代品，因为 NumPy 通常与 Scipy（科学 Python）和 Mat-plotlib（绘图库）一起使用。

##### 安装和执行

如果您使用的是 Anaconda 发行版，则无需单独安装 NumPy，因为它已随附安装。您只需使用以下命令将包导入 Python 脚本：

```python
import numpy as np
```

另一方面，如果您使用的是标准 Python 发行版，则可以使用流行的 python 包安装程序 pip 安装 NumPy。

```bash
pip install NumPy
```

安装 NumPy 后，您可以像上面那样将其导入 Python 脚本。

#### Pandas

这是另一个有用的 Python 库，使 Python 成为数据科学的首选语言之一。Pandas 基本上用于数据操作、整理和分析。它由 Wes McKinney 于 2008 年开发。借助 Pandas，在数据处理中我们可以完成以下五个步骤：

- 加载
- 准备
- 操作
- 建模
- 分析

##### Pandas 中的数据表示

Pandas 中的整个数据表示是借助以下三种数据结构完成的：

- Series：它基本上是一个带轴标签的一维数组，这意味着它就像一个具有同质数据的简单数组。例如，以下系列是整数 1,5,10,15,24,25…的集合。

![](img/image-dlf2meme.jpg)

- 数据框：它是最有用的数据结构，几乎用于 pandas 中所有类型的数据表示和操作。它基本上是一个二维数据结构，可以包含异构数据。通常，表格数据使用数据框表示。例如，下表显示了具有姓名和学号、年龄和性别的学生数据：

![](img/image-qbbdb166.jpg)

- Panel：它是一个包含异构数据的三维数据结构。在图形表示中表示面板非常困难，但可以将其说明为 DataFrame 的容器。

下表给出了 Pandas 中使用的上述数据结构的维度和描述：

![](img/image-u5v3yl2w.jpg)

我们可以将这些数据结构理解为高维数据结构是低维数据结构的容器。

##### 安装和执行

如果您使用的是 Anaconda 发行版，则无需单独安装 Pandas，因为它已随附安装。您只需使用以下命令将包导入 Python 脚本：

```python
import pandas as pd
```

另一方面，如果您使用的是标准 Python 发行版，则可以使用流行的 python 包安装程序 pip 安装 Pandas。

```bash
pip install Pandas
```

安装 Pandas 后，您可以像上面那样将其导入 Python 脚本。

#### 示例

以下是使用 Pandas 从 ndarray 创建系列的示例：

```python
In [1]: import pandas as pd
In [2]: import numpy as np
In [3]: data = np.array(['g','a','u','r','a','v'])
In [4]: s = pd.Series(data)
In [5]: print (s)
0    g
1    a
2    u
3    r
4    a
5    v
dtype: object
```

#### Scikit-learn

另一个用于 Python 数据科学和机器学习的有用且最重要的 python 库是 Scikit-learn。以下是 Scikit-learn 的一些特性，使其如此有用：

- 它建立在 NumPy、SciPy 和 Matplotlib 之上。
- 它是开源的，可以在 BSD 许可下重用。
- 它对每个人都是可访问的，并且可以在各种情况下重用。
- 可以借助它实现广泛的机器学习算法，涵盖 ML 的主要领域，如分类、聚类、回归、降维、模型选择等。

##### 安装和执行

如果您使用的是 Anaconda 发行版，则无需单独安装 Scikit-learn，因为它已随附安装。您只需在 Python 脚本中使用该包即可。例如，通过以下脚本行，我们从以下位置导入乳腺癌患者数据集：

```python
from sklearn.datasets import load_breast_cancer
```

另一方面，如果您使用的是标准 Python 发行版并拥有 NumPy 和 SciPy，则可以使用流行的 python 包安装程序 pip 安装 Scikit-learn。

```bash
pip install -U scikit-learn
```

安装 Scikit-learn 后，您可以像上面那样在 Python 脚本中使用它。

## 机器学习方法

有各种 ML 算法、技术和方法可用于构建模型以使用数据解决现实世界的问题。在本章中，我们将讨论这些不同的方法。

### 不同类型的方法

以下是基于一些广泛类别的各种 ML 方法：

#### 基于人类监督

在学习过程中，一些基于人类监督的方法如下：

##### 监督学习

监督学习算法或方法是最常用的 ML 算法。这种方法或学习算法在训练过程中获取数据样本（即训练数据）及其关联的输出（即标签或响应）。

监督学习算法的主要目标是在执行多个训练数据实例后，学习输入数据样本和相应输出之间的关联。

例如，我们有 x：输入变量和 Y：输出变量

现在，应用一个算法来学习从输入到输出的映射函数，如下所示：

```math
Y=f(x)
```

现在，主要目标将是很好地近似映射函数，以便即使我们有新的输入数据（x），我们也可以轻松预测该新输入数据的输出变量（Y）。

它被称为监督，因为整个学习过程可以被认为是由老师或主管监督的。监督机器学习算法的示例包括决策树、随机森林、逻辑回归等。

基于 ML 任务，监督学习算法可以分为以下两大类：

- 分类
- 回归

## 分类

基于分类的任务的关键目标是预测给定输入数据的分类输出标签或响应。输出将基于模型在训练阶段学到的内容。我们知道分类输出响应意味着无序和离散值，因此每个输出响应将属于特定的类或类别。我们将在接下来的章节中详细讨论分类和相关算法。

## 回归

基于回归的任务的关键目标是预测给定输入数据的输出标签或响应，这些响应是连续的数值。输出将基于模型在其训练阶段学到的内容。基本上，回归模型使用输入数据特征（自变量）及其相应的连续数值输出（因变量或结果变量）来学习输入和相应输出之间的特定关联。我们将在后续章节中详细讨论回归和相关算法。

##### 无监督学习

顾名思义，它与监督 ML 方法或算法相反，这意味着在无监督机器学习算法中，我们没有任何监督者提供任何指导。无监督学习算法在以下场景中非常有用：我们没有像监督学习算法那样拥有预标记训练数据的自由，并且我们希望从输入数据中提取有用的模式。

例如，可以这样理解：假设我们有：

x：输入，那么将没有相应的输出变量，算法需要发现数据中的有趣模式以进行学习。

无监督机器学习算法的示例包括 K-means 聚类、K-最近邻等。

基于 ML 任务，无监督学习算法可以分为以下几类：

- 聚类
- 关联
- 降维

## 聚类

聚类方法是最有用的无监督 ML 方法之一。这些算法用于查找数据样本之间的相似性和关系模式，然后将这些样本聚类成基于特征具有相似性的组。聚类的现实世界示例是根据客户的购买行为对客户进行分组。

###### 关联

另一个有用的无监督 ML 方法是关联，用于分析大型数据集以查找模式，这些模式进一步表示各种项目之间的有趣关系。它也称为关联规则挖掘或购物篮分析，主要用于分析客户购物模式。

###### 降维

这种无监督 ML 方法用于通过选择一组主要或代表性特征来减少每个数据样本的特征变量数量。这里出现了一个问题：为什么我们需要降低维度？其背后的原因是特征空间复杂性问题，当我们开始从数据样本中分析和提取数百万个特征时就会出现这个问题。这个问题通常被称为“维度灾难”。PCA（主成分分析）、K-最近邻和判别分析是一些流行的算法。

###### 异常检测

这种无监督 ML 方法用于找出通常不会发生的罕见事件或观察结果。通过使用学习到的知识，异常检测方法将能够区分异常或正常的数据点。一些无监督算法，如聚类、KNN，可以基于数据及其特征检测异常。

##### 半监督学习

这类算法或方法既不是完全监督的，也不是完全无监督的。它们基本上介于两者之间，即监督和无监督学习方法之间。这类算法通常使用少量的监督学习组件（即少量的预标记注释数据）和大量的无监督学习组件（即大量未标记的数据）进行训练。我们可以遵循以下任何一种方法来实现半监督学习方法：

- 第一种也是最简单的方法是基于少量标记和注释数据构建监督模型，然后通过将相同的方法应用于大量未标记数据来构建无监督模型以获得更多标记样本。现在，在它们上训练模型并重复该过程。
- 第二种方法需要一些额外的努力。在这种方法中，我们可以首先使用无监督方法对相似的数据样本进行聚类，注释这些组，然后使用这些信息的组合来训练模型。

##### 强化学习

这些方法与先前研究的方法不同，也很少使用。在这种学习算法中，会有一个代理，我们希望随着时间的推移对其进行训练，以便它可以与特定环境进行交互。代理将遵循一组策略与环境进行交互，然后观察环境后，它将根据环境的当前状态采取行动。以下是强化学习方法的主要步骤：

1. 步骤 1：首先，我们需要准备一个具有一些初始策略集的代理。
2. 步骤 2：然后观察环境及其当前状态。
3. 步骤 3：接下来，根据环境的当前状态选择最佳策略并执行重要操作。
4. 步骤 4：现在，代理可以根据其在上一步中采取的操作获得相应的奖励或惩罚。
5. 步骤 5：现在，如果需要，我们可以更新策略。
6. 步骤 6：最后，重复步骤 2-5，直到代理学会并采用最佳策略。

#### 适合机器学习的任务

下图显示了哪种类型的任务适合各种 ML 问题：

![](img/image-uis159uu.jpg)

#### 基于学习能力

在学习过程中，以下是一些基于学习能力的方法：

##### 批量学习

在许多情况下，我们拥有端到端的机器学习系统，需要使用整个可用训练数据一次性训练模型。这种学习方法或算法称为批量或离线学习。它被称为批量或离线学习，因为它是一次性过程，模型将使用单个批次的数据进行训练。以下是批量学习方法的主要步骤：

1. 步骤 1：首先，我们需要收集所有训练数据以开始训练模型。
2. 步骤 2：现在，通过一次性提供整个训练数据开始模型的训练。
3. 步骤 3：接下来，一旦获得满意的结果/性能，就停止学习/训练过程。
4. 步骤 4：最后，将此训练好的模型部署到生产环境中。在这里，它将预测新数据样本的输出。

##### 在线学习

它与批量或离线学习方法完全相反。在这些学习方法中，训练数据以多个增量批次（称为小批次）提供给算法。以下是在线学习方法的主要步骤：

1. 步骤 1：首先，我们需要收集所有训练数据以开始模型的训练。
2. 步骤 2：现在，通过向算法提供一个小批次的训练数据开始模型的训练。
3. 步骤 3：接下来，我们需要以多个增量向算法提供训练数据的小批次。
4. 步骤 4：由于它不会像批量学习那样停止，因此在以小批次提供整个训练数据后，也要向其提供新的数据样本。
5. 步骤 5：最后，它将根据新的数据样本随着时间的推移不断学习。

#### 基于泛化方法

在学习过程中，以下是一些基于泛化方法的方法：

##### 基于实例的学习

基于实例的学习方法是一种有用的方法，它通过基于输入数据进行泛化来构建 ML 模型。它与先前研究的学习方法相反，因为这种学习涉及 ML 系统以及使用原始数据点本身来为新的数据样本绘制结果的方法，而不是在训练数据上构建显式模型。

简单来说，基于实例的学习基本上通过查看输入数据点开始工作，然后使用相似性度量，它将泛化并预测新的数据点。

##### 基于模型的学习

在基于模型的学习方法中，对基于各种模型参数（称为超参数）构建的 ML 模型进行迭代过程，其中输入数据用于提取特征。在这种学习中，超参数基于各种模型验证技术进行优化。这就是为什么我们可以说基于模型的学习方法使用更传统的 ML 方法进行泛化。

## 机器学习项目的数据加载

假设您想启动一个 ML 项目，那么您需要的第一件也是最重要的事情是什么？是我们需要加载的数据，以启动任何 ML 项目。关于数据，ML 项目最常见的数据格式是 CSV（逗号分隔值）。

基本上，CSV 是一种简单的文件格式，用于存储表格数据（数字和文本），例如纯文本中的电子表格。在 Python 中，我们可以用不同的方式将 CSV 数据加载到中，但在加载 CSV 数据之前，我们必须注意一些注意事项。

### 加载 CSV 数据时的注意事项

CSV 数据格式是 ML 数据最常见的格式，但在将其加载到 ML 项目中时，我们需要注意以下主要注意事项：

#### 文件头

在 CSV 数据文件中，标题包含每个字段的信息。我们必须对标题文件和数据文件使用相同的分隔符，因为标题文件指定了应如何解释数据字段。

以下是与 CSV 文件头相关的两种情况，必须考虑：

- 情况 I：当数据文件具有文件头时：如果数据文件具有文件头，它将自动为数据的每一列分配名称。
- 情况 II：当数据文件没有文件头时：如果数据文件没有文件头，我们需要手动为数据的每一列分配名称。

在这两种情况下，我们都必须明确指定我们的 CSV 文件是否包含标题。

#### 注释

任何数据文件中的注释都有其重要性。在 CSV 数据文件中，注释由行首的井号（#）表示。在将 CSV 数据加载到 ML 项目中时，我们需要考虑注释，因为如果文件中有注释，我们可能需要根据选择的加载方法来指示是否期望这些注释。

#### 分隔符

在 CSV 数据文件中，逗号（,）字符是标准分隔符。分隔符的作用是分隔字段中的值。在将 CSV 文件上传到 ML 项目时，考虑分隔符的作用很重要，因为我们可以使用不同的分隔符，如制表符或空格。但在使用与标准不同的分隔符的情况下，我们必须明确指定它。

#### 引号

在 CSV 数据文件中，双引号（“”）是默认的引号字符。在将 CSV 文件上传到 ML 项目时，考虑引号的作用很重要，因为我们可以使用除双引号以外的其他引号字符。但在使用与标准不同的引号字符的情况下，我们必须明确指定它。

### 加载 CSV 数据文件的方法

在处理 ML 项目时，最关键的任务是正确加载数据。ML 项目最常见的数据格式是 CSV，它有各种变体和不同的解析难度。在本节中，我们将讨论 Python 中加载 CSV 数据文件的三种常见方法：

#### 使用 Python 标准库加载 CSV

加载 CSV 数据文件的第一种也是最常用的方法是使用 Python 标准库，它为我们提供了各种内置模块，即 csv 模块。以下是使用它加载 CSV 数据文件的示例：

#### 示例

在此示例中，我们使用可以下载到本地目录的鸢尾花数据集。加载数据文件后，我们可以将其转换为 NumPy 数组并用于 ML 项目。以下是加载 CSV 数据文件的 Python 脚本：

首先，我们需要导入 Python 标准库提供的 csv 模块，如下所示：

```python
import csv
```

接下来，我们需要导入 Numpy 模块，将加载的数据转换为 NumPy 数组。

```python
import numpy as np
```

现在，提供存储在本地目录上的 CSV 数据文件的完整路径：

```python
path = r"c:\iris.csv"
```

接下来，使用 `csv.reader()` 函数从 CSV 文件读取数据：

```python
with open(path,'r') as f:
    reader = csv.reader(f,delimiter = ',')
    headers = next(reader)
    data = list(reader)
    data = np.array(data).astype(float)
```

我们可以使用以下脚本行打印标题的名称：

```python
print(headers)
```

以下脚本行将打印数据的形状，即文件中的行数和列数：

```python
print(data.shape)
```

下一个脚本行将给出数据文件的前三行：

```python
print(data[:3])
```

##### 输出

```text
['sepal_length', 'sepal_width', 'petal_length', 'petal_width']
(150, 4)
[[5.1 3.5 1.4 0.2]
 [4.9 3.  1.4 0.2]
 [4.7 3.2 1.3 0.2]]
```

#### 使用 NumPy 加载 CSV

加载 CSV 数据文件的另一种方法是使用 NumPy。以下是使用它加载 CSV 数据文件的示例：

#### 示例

在此示例中，我们使用 Pima Indians 数据集，其中包含糖尿病患者的数据。此数据集是一个没有标题的数值数据集。它也可以下载到本地目录。加载数据文件后，我们可以将其转换为 NumPy 数组并用于 ML 项目。以下是加载 CSV 数据文件的 Python 脚本：

```python
from numpy import loadtxt
path = r"C:\pima-indians-diabetes.csv"
datapath= open(path, 'r')
data = loadtxt(datapath, delimiter=",")
print(data.shape)
print(data[:3])
```

##### 输出

![](img/image-kkiddsw0.jpg)

#### 使用 Pandas 加载 CSV

加载 CSV 数据文件的另一种方法是使用 Pandas。这是一个非常灵活的函数，返回一个 DataFrame，可以立即用于绘图。以下是使用它加载 CSV 数据文件的示例：

#### 示例

在这里，我们将实现两个 Python 脚本，第一个是使用带有标题的 Iris 数据集，另一个是使用没有标题的数值数据集 Pima Indians 数据集。两个数据集都可以下载到本地目录。

###### 脚本-1

以下是使用 Pandas 在 Iris 数据集上加载 CSV 数据文件的 Python 脚本：

![](img/image-ylwdir5h.jpg)

###### 脚本-2

以下是使用 Pandas 在 Pima Indians 糖尿病数据集上加载 CSV 数据文件（同时提供标题名称）的 Python 脚本：

```python
from pandas import read_csv
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
print(data.shape)
print(data[:3])
```

##### 输出

![](img/image-v0k7nbn6.jpg)

上述三种加载 CSV 数据文件方法之间的差异可以通过给定的示例轻松理解。

## 用统计学理解数据

在处理机器学习项目时，我们通常忽略两个最重要的部分，称为数学和统计学。这是因为我们知道 ML 是一种数据驱动的方法，我们的 ML 模型只会产生与我们提供给它的数据一样好或一样差的结果。

在上一章中，我们讨论了如何将 CSV 数据上传到 ML 项目，但在上传之前理解数据会更好。我们可以通过两种方式理解数据：统计学和可视化。

在本章中，借助以下 Python 方法，我们将用统计学理解 ML 数据。

### 查看原始数据

第一个方法是查看您的原始数据。查看原始数据很重要，因为查看原始数据后获得的见解将提高我们为 ML 项目更好地预处理和处理数据的机会。

以下是使用 Pandas DataFrame 的 `head()` 函数在 Pima Indians 糖尿病数据集上实现的 Python 脚本，用于查看前 50 行以更好地理解它：

#### 示例

```python
from pandas import read_csv
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
print(data.head(50))
```

##### 输出

```text
    preg  plas  pres  skin  test  mass   pedi  age  class
0      6   148    72    35     0  33.6  0.627   50      1
1      1    85    66    29     0  26.6  0.351   31      0
2      8   183    64     0     0  23.3  0.672   32      1
3      1    89    66    23    94  28.1  0.167   21      0
4      0   137    40    35   168  43.1  2.288   33      1
5      5   116    74     0     0  25.6  0.201   30      0
6      3    78    50    32    88  31.0  0.248   26      1
7     10   115     0     0     0  35.3  0.134   29      0
8      2   197    70    45   543  30.5  0.158   53      1
9      8   125    96     0     0   0.0  0.232   54      1
10     4   110    92     0     0  37.6  0.191   30      0
11    10   168    74     0     0  38.0  0.537   34      1
12    10   139    80     0     0  27.1  1.441   57      0
13     1   189    60    23   846  30.1  0.398   59      1
14     5   166    72    19   175  25.8  0.587   51      1
15     7   100     0     0     0  30.0  0.484   32      1
16     0   118    84    47   230  45.8  0.551   31      1
17     7   107    74     0     0  29.6  0.254   31      1
18     1   103    30    38    83  43.3  0.183   33      0
19     1   115    70    30    96  34.6  0.529   32      1
20     3   126    88    41   235  39.3  0.704   27      0
21     8    99    84     0     0  35.4  0.388   50      0
22     7   196    90     0     0  39.8  0.451   41      1
23     9   119    80    35     0  29.0  0.263   29      1
24    11   143    94    33   146  36.6  0.254   51      1
25    10   125    70    26   115  31.1  0.205   41      1
26     7   147    76     0     0  39.4  0.257   43      1
27     1    97    66    15   140  23.2  0.487   22      0
28    13   145    82    19   110  22.2  0.245   57      0
29     5   117    92     0     0  34.1  0.337   38      0
30     5   109    75    26     0  36.0  0.546   60      0
31     3   158    76    36   245  31.6  0.851   28      1
32     3    88    58    11    54  24.8  0.267   22      0
33     6    92    92     0     0  19.9  0.188   28      0
34    10   122    78    31     0  27.6  0.512   45      0
35     4   103    60    33   192  24.0  0.966   33      0
36    11   138    76     0     0  33.2  0.420   35      0
37     9   102    76    37     0  32.9  0.665   46      1
38     2    90    68    42     0  38.2  0.503   27      1
39     4   111    72    47   207  37.1  1.390   56      1
40     3   180    64    25    70  34.0  0.271   26      0
41     7   133    84     0     0  40.2  0.696   37      0
42     7   106    92    18     0  22.7  0.235   48      0
43     9   171   110    24   240  45.4  0.721   54      1
44     7   159    64     0     0  27.4  0.294   40      0
45     0   180    66    39     0  42.0  1.893   25      1
46     1   146    56     0     0  29.7  0.564   29      0
47     2    71    70    27     0  28.0  0.586   22      0
48     7   103    66    32     0  39.1  0.344   31      1
49     7   105     0     0     0   0.0  0.305   24      0
```

我们可以从上面的输出中观察到，第一列给出了行号，这对于引用特定观察非常有用。

### 检查数据维度

了解我们为 ML 项目拥有的数据量（以行和列为单位）始终是一个好习惯。其背后的原因是：

- 假设我们有太多的行和列，那么运行算法和训练模型将需要很长时间。
- 假设我们的行和列太少，那么我们将没有足够的数据来很好地训练模型。

以下是通过打印 Pandas DataFrame 的 shape 属性实现的 Python 脚本。我们将在鸢尾花数据集上实现它，以获取其中的总行数和列数。

#### 示例

```python
from pandas import read_csv
path= r"C:\iris.csv"
data = read_csv(path)
print(data.shape)
```

##### 输出

```text
(150, 4)
```

我们可以从输出中轻松观察到，我们将使用的鸢尾花数据集有 150 行和 4 列。

### 获取每个属性的数据类型

了解每个属性的数据类型是另一个好习惯。其背后的原因是，根据要求，有时我们可能需要将一种数据类型转换为另一种。例如，我们可能需要将字符串转换为浮点数或整数，以表示分类或有序值。我们可以通过查看原始数据来了解属性的数据类型，但另一种方法是使用 Pandas DataFrame 的 `dtypes` 属性。借助它，我们可以对每个属性的数据类型进行分类。可以通过以下 Python 脚本理解：

#### 示例

```python
from pandas import read_csv
path= r"C:\iris.csv"
data = read_csv(path)
print(data.dtypes)
```

##### 输出

```text
sepal_length    float64
sepal_width     float64
petal_length    float64
petal_width     float64
dtype: object
```

从上面的输出中，我们可以轻松获取每个属性的数据类型。

### 数据的统计摘要

我们已经讨论了获取数据形状（即行数和列数）的 Python 方法，但很多时候我们需要查看该数据形状的摘要。这可以借助 Pandas DataFrame 的 `describe()` 函数完成，该函数进一步提供每个数据属性的以下 8 个统计属性：

- 计数
- 平均值
- 标准差
- 最小值
- 最大值
- 25%
- 中位数，即 50%
- 75%

#### 示例

```python
from pandas import read_csv
from pandas import set_option
path = r"C:\pima-indians-diabetes.csv"
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=names)
set_option('display.width', 100)
set_option('precision', 2)
print(data.shape)
print(data.describe())
```

##### 输出

![](img/image-mwjhy5ev.jpg)

从上面的输出中，我们可以观察到 Pima Indian Diabetes 数据集数据的统计摘要以及数据的形状。

### 查看类别分布

类别分布统计在分类问题中很有用，我们需要知道类别值的平衡情况。了解类别值分布很重要，因为如果我们有高度不平衡的类别分布（即一个类别的观察结果比另一个类别多得多），那么在 ML 项目的数据准备阶段可能需要特殊处理。我们可以使用 Pandas DataFrame 轻松获取 Python 中的类别分布。

#### 示例

```python
from pandas import read_csv
path = r"C:\pima-indians-diabetes.csv"
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=names)
count_class = data.groupby('class').size()
print(count_class)
```

##### 输出

```text
class
0    500
1    268
dtype: int64
```

从上面的输出中，可以清楚地看到类别 0 的观察数量几乎是类别 1 的两倍。

### 查看属性之间的相关性

两个变量之间的关系称为相关性。在统计学中，计算相关性最常用的方法是皮尔逊相关系数。它可以有三个值，如下所示：

- 系数值 = 1：表示变量之间完全正相关。
- 系数值 = -1：表示变量之间完全负相关。
- 系数值 = 0：表示变量之间完全没有相关性。

在将数据集用于 ML 项目之前，查看数据集中属性的成对相关性总是好的，因为一些机器学习算法（如线性回归和逻辑回归）在具有高度相关的属性时表现不佳。在 Python 中，我们可以使用 Pandas DataFrame 上的 `corr()` 函数轻松计算数据集属性的相关矩阵。

#### 示例

```python
from pandas import read_csv
from pandas import set_option
path = r"C:\pima-indians-diabetes.csv"
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=names)
set_option('display.width', 100)
set_option('precision', 2)
correlations = data.corr(method='pearson')
print(correlations)
```

##### 输出

```text
          preg  plas  pres  skin  test  mass  pedi   age  class
preg     1.00  0.13  0.14 -0.08 -0.07  0.02 -0.03  0.54   0.22
plas     0.13  1.00  0.15  0.06  0.33  0.22  0.14  0.26   0.47
pres     0.14  0.15  1.00  0.21  0.09  0.28  0.04  0.24   0.07
skin    -0.08  0.06  0.21  1.00  0.44  0.39  0.18 -0.11   0.07
test    -0.07  0.33  0.09  0.44  1.00  0.20  0.19 -0.04   0.13
mass     0.02  0.22  0.28  0.39  0.20  1.00  0.14  0.04   0.29
pedi    -0.03  0.14  0.04  0.18  0.19  0.14  1.00  0.03   0.17
age      0.54  0.26  0.24 -0.11 -0.04  0.04  0.03  1.00   0.24
class    0.22  0.47  0.07  0.07  0.13  0.29  0.17  0.24   1.00
```

上面输出中的矩阵给出了数据集中所有属性对之间的相关性。

### 查看属性分布的偏度

偏度可以定义为假设为高斯分布但看起来扭曲或向一个方向或另一个方向偏移，或者向左或向右偏移的分布。查看属性的偏度是一项重要任务，原因如下：

- 数据中存在偏度需要在数据准备阶段进行校正，以便我们可以从模型中获得更高的准确性。
- 大多数 ML 算法假设数据具有高斯分布，即正态或钟形曲线数据。

在 Python 中，我们可以使用 Pandas DataFrame 上的 `skew()` 函数轻松计算每个属性的偏度。

#### 示例

```python
from pandas import read_csv
path = r"C:\pima-indians-diabetes.csv"
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=names)
print(data.skew())
```

##### 输出

```text
preg     0.90
plas     0.17
pres    -1.84
skin     0.11
test     2.27
mass    -0.43
pedi     1.92
age      1.13
class    0.64
dtype: float64
```

从上面的输出中，可以观察到正偏或负偏。如果值接近零，则表示偏度较小。

## 用可视化理解数据

在上一章中，我们讨论了数据对机器学习算法的重要性，以及一些用统计学理解数据的 Python 方法。还有另一种方法称为可视化，用于理解数据。

借助数据可视化，我们可以看到数据的样子以及数据属性之间存在什么样的相关性。这是查看特征是否对应于输出的最快方法。借助以下 Python 方法，我们可以用统计学理解 ML 数据。

![](img/image-bi4lgv7g.jpg)

### 单变量图：独立理解属性

最简单的可视化类型是单变量或“单变量”可视化。借助单变量可视化，我们可以独立理解数据集的每个属性。以下是 Python 中实现单变量可视化的一些技术：

#### 直方图

直方图将数据分组到箱中，是获取数据集中每个属性分布概念的最快方法。以下是直方图的一些特征：

- 它为我们提供了为可视化创建的每个箱中的观察数量。
- 从箱的形状中，我们可以轻松观察分布，即它是高斯分布、偏态分布还是指数分布。
- 直方图还帮助我们查看可能的异常值。

#### 示例

下面的代码是创建 Pima Indian Diabetes 数据集属性直方图的 Python 脚本示例。在这里，我们将使用 Pandas DataFrame 上的 `hist()` 函数生成直方图，并使用 matplotlib 进行绘图。

```python
from matplotlib import pyplot
from pandas import read_csv
path = r"C:\pima-indians-diabetes.csv"
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=names)
data.hist()
pyplot.show()
```

##### 输出

![](img/image-ethmoqbf.jpg)

上面的输出显示它为数据集中的每个属性创建了直方图。由此，我们可以观察到 age、pedi 和 test 属性可能具有指数分布，而 mass 和 plas 具有高斯分布。

#### 密度图

获取每个属性分布的另一种快速简便的技术是密度图。它也像直方图，但在每个箱的顶部绘制了一条平滑的曲线。我们可以称它们为抽象的直方图。

#### 示例

在以下示例中，Python 脚本将为 Pima Indian Diabetes 数据集的属性分布生成密度图。

```python
from matplotlib import pyplot
from pandas import read_csv
path = r"C:\pima-indians-diabetes.csv"
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=names)
data.plot(kind='density', subplots=True, layout=(3,3), sharex=False)
pyplot.show()
```

##### 输出

![](img/image-fm3vlo78.jpg)

从上面的输出中，可以轻松理解密度图和直方图之间的区别。

#### 箱线图

箱线图，也简称为箱图，是查看每个属性分布的另一种有用技术。以下是此技术的特征：

- 它本质上是单变量的，总结了每个属性的分布。
- 它为中间值（即中位数）绘制一条线。
- 它在 25%和 75%周围绘制一个框。
- 它还绘制须线，这将使我们了解数据的分布情况。
- 须线外的点表示异常值。异常值将是中间数据分布大小的 1.5 倍以上。

#### 示例

在以下示例中，Python 脚本将为 Pima Indian Diabetes 数据集的属性分布生成密度图。

```python
from matplotlib import pyplot
from pandas import read_csv
path = r"C:\pima-indians-diabetes.csv"
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=names)
data.plot(kind='box', subplots=True, layout=(3,3), sharex=False,sharey=False)
pyplot.show()
```

##### 输出

![](img/image-pqw0kgjc.jpg)

从上面的属性分布图中，可以观察到 age、test 和 skin 似乎偏向较小的值。

### 多变量图：多个变量之间的交互

另一种类型的可视化是多变量或多变量可视化。借助多变量可视化，我们可以理解数据集多个属性之间的交互。以下是 Python 中实现多变量可视化的一些技术：

#### 相关矩阵图

相关性表示两个变量之间的变化。在前面的章节中，我们讨论了皮尔逊相关系数以及相关性的重要性。我们可以绘制相关矩阵来显示哪个变量相对于另一个变量具有高或低的相关性。

#### 示例

在以下示例中，Python 脚本将为 PimaIndian 糖尿病数据集生成并绘制相关矩阵。可以使用 Pandas DataFrame 上的 `corr()` 函数生成，并使用 pyplot 绘制。

```python
from matplotlib import pyplot
from pandas import read_csv
import numpy
Path = r"C:\pima-indians-diabetes.csv"
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(Path, names=names)
correlations = data.corr()
fig = pyplot.figure()
ax = fig.add_subplot(111)
cax = ax.matshow(correlations,vmin=-1, vmax=1)
fig.colorbar(cax)
ticks = numpy.arange(0,9,1)
ax.set_xticks(ticks)
ax.set_yticks(ticks)
ax.set_xticklabels(names)
ax.set_yticklabels(names)
pyplot.show()
```

##### 输出

![](img/image-z76h9qtc.jpg)

从上面的相关矩阵输出中，我们可以看到它是对称的，即左下角与右上角相同。还观察到每个变量彼此正相关。

#### 散点矩阵图

散点图显示一个变量受另一个变量影响的程度，或者借助二维中的点显示它们之间的关系。散点图在概念上非常像折线图，它们使用水平轴和垂直轴来绘制数据点。

#### 示例

在以下示例中，Python 脚本将为 Pima Indian Diabetes 数据集生成并绘制散点矩阵。可以使用 Pandas DataFrame 上的 `scatter_matrix()` 函数生成，并使用 pyplot 绘制。

```python
from matplotlib import pyplot
from pandas import read_csv
from pandas.tools.plotting import scatter_matrix
path = r"C:\pima-indians-diabetes.csv"
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=names)
scatter_matrix(data)
pyplot.show()
```

##### 输出

![](img/image-ocvec15i.jpg)

## 准备数据

机器学习算法完全依赖于数据，因为它是使模型训练成为可能的最关键方面。另一方面，如果我们无法在将数据提供给 ML 算法之前理解这些数据，那么机器将毫无用处。简单来说，我们始终需要为机器要解决的问题提供正确的数据，即正确比例、格式并包含有意义特征的数据。

这使得数据准备成为 ML 过程中最重要的一步。数据准备可以定义为使我们的数据集更适合 ML 过程的过程。

### 为什么需要数据

在为 ML 训练选择原始数据后，最重要的任务是数据预处理。从广义上讲，数据预处理将所选数据转换为我们可处理或可提供给 ML 算法的形式。我们始终需要预处理数据，以便它能够符合机器学习算法的期望。

### 数据预处理技术

我们有以下数据预处理技术可以应用于数据集，为 ML 算法生成数据：

#### 缩放

很可能我们的数据集包含具有不同比例的属性，但我们不能将此类数据提供给 ML 算法，因此需要重新缩放。数据重新缩放确保属性处于相同的比例。通常，属性被重新缩放到 0 和 1 的范围内。像梯度下降和 k-最近邻这样的 ML 算法需要缩放后的数据。我们可以借助 scikit-learn Python 库的 `MinMaxScaler` 类重新缩放数据。

#### 示例

在此示例中，我们将重新缩放之前使用的 Pima Indians Diabetes 数据集的数据。首先，将加载 CSV 数据（如前面章节中所做），然后借助 `MinMaxScaler` 类将其重新缩放到 0 和 1 的范围内。

以下脚本的前几行与我们在前面章节中加载 CSV 数据时编写的相同。

```python
from pandas import read_csv
from numpy import set_printoptions
from sklearn import preprocessing
path = r'C:\pima-indians-diabetes.csv'
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
dataframe = read_csv(path, names=names)
array = dataframe.values
```

现在，我们可以使用 `MinMaxScaler` 类将数据重新缩放到 0 和 1 的范围内。

```python
data_scaler = preprocessing.MinMaxScaler(feature_range=(0,1))
data_rescaled = data_scaler.fit_transform(array)
```

我们也可以根据自己的选择总结输出数据。在这里，我们将精度设置为 1，并在输出中显示前 10 行。

```python
set_printoptions(precision=1)
print ("\nScaled data:\n", data_rescaled[0:10])
```

##### 输出

```text
Scaled data:
[[0.4 0.7 0.6 0.4 0.  0.5 0.2 0.5 1. ]
 [0.1 0.4 0.5 0.3 0.  0.4 0.1 0.2 0. ]
 [0.5 0.9 0.5 0.  0.  0.3 0.3 0.2 1. ]
 [0.1 0.4 0.5 0.2 0.1 0.4 0.  0.  0. ]
 [0.  0.7 0.3 0.4 0.2 0.6 0.9 0.2 1. ]
 [0.3 0.6 0.6 0.  0.  0.4 0.1 0.2 0. ]
 [0.2 0.4 0.4 0.3 0.1 0.5 0.1 0.1 1. ]
 [0.6 0.6 0.  0.  0.  0.5 0.  0.1 0. ]
 [0.1 1.  0.6 0.5 0.6 0.5 0.  0.5 1. ]
 [0.5 0.6 0.8 0.  0.  0.  0.1 0.6 1. ]]
```

从上面的输出中，所有数据都重新缩放到 0 和 1 的范围内。

#### 归一化

另一种有用的数据预处理技术是归一化。这用于将数据的每一行重新缩放为长度为 1。它主要在稀疏数据集中很有用，其中有很多零。我们可以借助 scikit-learn Python 库的 `Normalizer` 类重新缩放数据。

##### 归一化的类型

在机器学习中，有两种类型的归一化预处理技术，如下所示：

###### L1 归一化

它可以定义为一种归一化技术，它以每行中绝对值之和始终为 1 的方式修改数据集值。它也称为最小绝对偏差。

#### 示例

在此示例中，我们使用 L1 归一化技术来归一化之前使用的 Pima Indians Diabetes 数据集的数据。首先，将加载 CSV 数据，然后借助 `Normalizer` 类对其进行归一化。

以下脚本的前几行与我们在前面章节中加载 CSV 数据时编写的相同。

```python
from pandas import read_csv
from numpy import set_printoptions
from sklearn.preprocessing import Normalizer
path = r'C:\pima-indians-diabetes.csv'
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
dataframe = read_csv (path, names=names)
array = dataframe.values
```

现在，我们可以使用带有 L1 的 `Normalizer` 类来归一化数据。

```python
Data_normalizer = Normalizer(norm='l1').fit(array)
Data_normalized = Data_normalizer.transform(array)
```

我们也可以根据自己的选择总结输出数据。在这里，我们将精度设置为 2，并在输出中显示前 3 行。

```python
set_printoptions(precision=2)
print ("\nNormalized data:\n", Data_normalized [0:3])
```

##### 输出

```text
Normalized data:
[[0.02 0.43 0.21 0.1  0.   0.1  0.   0.14 0.  ]
 [0.   0.36 0.28 0.12 0.   0.11 0.   0.13 0.  ]
 [0.03 0.59 0.21 0.   0.   0.07 0.   0.1  0.  ]]
```

###### L2 归一化

它可以定义为一种归一化技术，它以每行中平方和始终为 1 的方式修改数据集值。它也称为最小二乘。

#### 示例

在此示例中，我们使用 L2 归一化技术来归一化之前使用的 Pima Indians Diabetes 数据集的数据。首先，将加载 CSV 数据（如前面章节中所做），然后借助 `Normalizer` 类对其进行归一化。

以下脚本的前几行与我们在前面章节中加载 CSV 数据时编写的相同。

```python
from pandas import read_csv
from numpy import set_printoptions
from sklearn.preprocessing import Normalizer
path = r'C:\pima-indians-diabetes.csv'
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
dataframe = read_csv (path, names=names)
array = dataframe.values
```

现在，我们可以使用带有 L1 的 `Normalizer` 类来归一化数据。

```python
Data_normalizer = Normalizer(norm='l2').fit(array)
Data_normalized = Data_normalizer.transform(array)
```

我们也可以根据自己的选择总结输出数据。在这里，我们将精度设置为 2，并在输出中显示前 3 行。

```python
set_printoptions(precision=2)
print ("\nNormalized data:\n", Data_normalized [0:3])
```

##### 输出

```text
Normalized data:
[[0.03 0.83 0.4  0.2  0.   0.19 0.   0.28 0.01]
 [0.01 0.72 0.56 0.24 0.   0.22 0.   0.26 0.  ]
 [0.04 0.92 0.32 0.   0.   0.12 0.   0.16 0.01]]
```

#### 二值化

顾名思义，这是一种我们可以使数据二值化的技术。我们可以使用二进制阈值使数据二值化。高于该阈值的值将转换为 1，低于该阈值的值将转换为 0。

例如，如果我们选择阈值= 0.5，那么高于它的数据集值将变为 1，低于它的值将变为 0。这就是为什么我们可以称它为数据二值化或数据阈值化。当我们的数据集中有概率并希望将它们转换为精确值时，此技术很有用。

我们可以借助 scikit-learn Python 库的 `Binarizer` 类对数据进行二值化。

#### 示例

在此示例中，我们将重新缩放之前使用的 Pima Indians Diabetes 数据集的数据。首先，将加载 CSV 数据，然后借助 `Binarizer` 类将其转换为二进制值，即 0 和 1，具体取决于阈值。我们取 0.5 作为阈值。

以下脚本的前几行与我们在前面章节中加载 CSV 数据时编写的相同。

```python
from pandas import read_csv
from sklearn.preprocessing import Binarizer
path = r'C:\pima-indians-diabetes.csv'
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
dataframe = read_csv(path, names=names)
array = dataframe.values
```

现在，我们可以使用 `Binarize` 类将数据转换为二进制值。

```python
binarizer = Binarizer(threshold=0.5).fit(array)
Data_binarized = binarizer.transform(array)
```

在这里，我们在输出中显示前 5 行。

```python
print ("\nBinary data:\n", Data_binarized [0:5])
```

##### 输出

```text
Binary data:
[[1. 1. 1. 1. 0. 1. 1. 1. 1.]
 [1. 1. 1. 1. 0. 1. 0. 1. 0.]
 [1. 1. 1. 0. 0. 1. 1. 1. 1.]
 [1. 1. 1. 1. 1. 1. 0. 1. 0.]
 [0. 1. 1. 1. 1. 1. 1. 1. 1.]]
```

#### 标准化

另一种有用的数据预处理技术，基本上用于转换具有高斯分布的数据属性。它将均值和标准差（SD）转换为均值为 0、标准差为 1 的标准高斯分布。此技术在假设输入数据集具有高斯分布并在重新缩放数据时产生更好结果的 ML 算法（如线性回归、逻辑回归）中很有用。我们可以借助 scikit-learn Python 库的 `StandardScaler` 类标准化数据（均值= 0，标准差=1）。

#### 示例

在此示例中，我们将重新缩放之前使用的 Pima Indians Diabetes 数据集的数据。首先，将加载 CSV 数据，然后借助 `StandardScaler` 类将其转换为均值= 0、标准差= 1 的高斯分布。

以下脚本的前几行与我们在前面章节中加载 CSV 数据时编写的相同。

```python
from sklearn.preprocessing import StandardScaler
from pandas import read_csv
from numpy import set_printoptions
path = r'C:\pima-indians-diabetes.csv'
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
dataframe = read_csv(path, names=names)
array = dataframe.values
```

现在，我们可以使用 `StandardScaler` 类重新缩放数据。

```python
data_scaler = StandardScaler().fit(array)
data_rescaled = data_scaler.transform(array)
```

我们也可以根据自己的选择总结输出数据。在这里，我们将精度设置为 2，并在输出中显示前 5 行。

```python
set_printoptions(precision=2)
print ("\nRescaled data:\n", data_rescaled [0:5])
```

##### 输出

```text
Rescaled data:
[[ 0.64  0.85  0.15  0.91 -0.69  0.2   0.47  1.43  1.37]
 [-0.84 -1.12 -0.16  0.53 -0.69 -0.68 -0.37 -0.19 -0.73]
 [ 1.23  1.94 -0.26 -1.29 -0.69 -1.1   0.6  -0.11  1.37]
 [-0.84 -1.   -0.16  0.15  0.12 -0.49 -0.92 -1.04 -0.73]
 [-1.14  0.5  -1.5   0.91  0.77  1.41  5.48 -0.02  1.37]]
```

### 数据标记

我们讨论了良好数据对 ML 算法的重要性，以及在将数据发送到 ML 算法之前预处理数据的一些技术。这方面的另一个方面是数据标记。将具有适当标记的数据发送到 ML 算法也非常重要。例如，在分类问题中，数据上有许多形式为单词、数字等的标签。

#### 什么是标签编码？

大多数 sklearn 函数期望数据具有数字标签而不是单词标签。因此，我们需要将这些标签转换为数字标签。这个过程称为标签编码。我们可以借助 scikit-learn Python 库的函数执行数据的标签编码。

#### 示例

在以下示例中，Python 脚本将执行标签编码。首先，导入所需的 Python 库，如下所示：

```python
import numpy as np
from sklearn import preprocessing
```

现在，我们需要提供输入标签，如下所示：

```python
input_labels = ['red','black','red','green','black','yellow','white']
```

下一行代码将创建标签编码器并对其进行训练。

```python
encoder = preprocessing.LabelEncoder()
encoder.fit(input_labels)
```

脚本的下几行将通过编码随机排序的列表来检查性能：

```python
test_labels = ['green','red','black']
encoded_values = encoder.transform(test_labels)
print("\nLabels =",test_labels)
print("Encoded values =", list(encoded_values))
encoded_values = [3,0,4,1]
decoded_list = encoder.inverse_transform(encoded_values)
```

我们可以使用以下 python 脚本获取编码值的列表：

```python
print("\nEncoded values =", encoded_values)
print("\nDecoded labels =", list(decoded_list))
```

##### 输出

```text
Labels = ['green', 'red', 'black']
Encoded values = [1, 2, 0]
Encoded values = [3, 0, 4, 1]
Decoded labels = ['white', 'black', 'yellow', 'green']
```

## 数据特征选择

在上一章中，我们详细讨论了如何为机器学习预处理和准备数据。在本章中，让我们详细理解数据特征选择及其涉及的各个方面。

### 数据特征选择的重要性

机器学习模型的性能与用于训练它的数据特征成正比。如果提供给它的数据特征不相关，ML 模型的性能将受到负面影响。另一方面，使用相关数据特征可以提高 ML 模型的准确性，特别是线性和逻辑回归。

现在问题出现了，什么是自动特征选择？它可以定义为一种过程，借助它我们选择数据中与我们感兴趣的输出或预测变量最相关的特征。它也称为属性选择。

以下是数据建模前自动特征选择的一些好处：

- 在数据建模之前执行特征选择将减少过拟合。
- 在数据建模之前执行特征选择将提高 ML 模型的准确性。
- 在数据建模之前执行特征选择将减少训练时间。

### 特征选择技术

以下是我们可以在 Python 中用于建模 ML 数据的自动特征选择技术：

#### 单变量选择

这种特征选择技术在选择那些与预测变量具有最强关系的特征方面非常有用，借助统计测试。我们可以借助 scikit-learn Python 库的 `SelectKBest` 类实现单变量特征选择技术。

```python
from pandas import read_csv
from numpy import set_printoptions
from sklearn.feature_selection import SelectKBest
from sklearn.feature_selection import chi2
path = r'C:\pima-indians-diabetes.csv'
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
dataframe = read_csv(path, names=names)
array = dataframe.values
```

接下来，我们将数组分离为输入和输出组件：

```python
X = array[:,0:8]
Y = array[:,8]
```

以下代码行将从数据集中选择最佳特征：

```python
test = SelectKBest(score_func=chi2, k=4)
fit = test.fit(X,Y)
```

我们也可以根据自己的选择总结输出数据。在这里，我们将精度设置为 2，并显示具有最佳特征的 4 个数据属性以及每个属性的最佳分数：

```python
set_printoptions(precision=2)
print(fit.scores_)
featured_data = fit.transform(X)
print ("\nFeatured data:\n",featured_data[0:4])
```

##### 输出

```text
[ 111.52 1411.89   17.61   53.11 2175.57  127.67    5.39  181.3 ]
Featured data:
[[148.    0.   33.6   50. ]
 [ 85.    0.   26.6   31. ]
 [183.    0.   23.3   32. ]
 [ 89.   94.   28.1   21. ]]
```

#### 递归特征消除

顾名思义，RFE（递归特征消除）特征选择技术递归地移除属性，并使用剩余属性构建模型。我们可以借助 scikit-learn Python 库的 `RFE` 类实现 RFE 特征选择技术。

#### 示例

在此示例中，我们将使用带有逻辑回归算法的 RFE 从 Pima Indians Diabetes 数据集中选择具有最佳特征的前 3 个属性。

```python
from pandas import read_csv
from sklearn.feature_selection import RFE
from sklearn.linear_model import LogisticRegression
path = r'C:\pima-indians-diabetes.csv'
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
dataframe = read_csv(path, names=names)
array = dataframe.values
```

接下来，我们将数组分离为输入和输出组件：

```python
X = array[:,0:8]
Y = array[:,8]
```

以下代码行将从数据集中选择最佳特征：

```python
model = LogisticRegression()
rfe = RFE(model, 3)
fit = rfe.fit(X, Y)
print("Number of Features: %d")
print("Selected Features: %s")
print("Feature Ranking: %s")
```

##### 输出

```text
Number of Features: 3
Selected Features: [ True False False False False True True False]
Feature Ranking: [1 2 3 5 6 1 1 4]
```

我们可以在上面的输出中看到，RFE 选择 preg、mass 和 pedi 作为前 3 个最佳特征。它们在输出中标记为 1。

#### 主成分分析

PCA 通常称为数据缩减技术，是一种非常有用的特征选择技术，因为它使用线性代数将数据集转换为压缩形式。我们可以借助 scikit-learn Python 库的 `PCA` 类实现 PCA 特征选择技术。我们可以选择输出中的主成分数量。

#### 示例

在此示例中，我们将使用 PCA 从 Pima Indians Diabetes 数据集中选择最佳的 3 个主成分。

```python
from pandas import read_csv
from sklearn.decomposition import PCA
path = r'C:\pima-indians-diabetes.csv'
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
dataframe = read_csv(path, names=names)
array = dataframe.values
```

接下来，我们将数组分离为输入和输出组件：

```python
X = array[:,0:8]
Y = array[:,8]
```

以下代码行将从数据集中提取特征：

```python
pca = PCA(n_components=3)
fit = pca.fit(X)
print("Explained Variance: %s") % fit.explained_variance_ratio_
print(fit.components_)
```

##### 输出

```text
Explained Variance: [ 0.88854663  0.06159078  0.02579012]
[[ -2.02176587e-03  9.78115765e-02  1.60930503e-02  6.07566861e-02
   9.93110844e-01  1.40108085e-02  5.37167919e-04 -3.56474430e-03]
 [  2.26488861e-02  9.72210040e-01  1.41909330e-01 -5.78614699e-02
  -9.46266913e-02  4.69729766e-02  8.16804621e-04  1.40168181e-01]
 [ -2.24649003e-02  1.43428710e-01 -9.22467192e-01 -3.07013055e-01
   2.09773019e-02 -1.32444542e-01 -6.39983017e-04 -1.25454310e-01]]
```

我们可以从上面的输出中观察到，3 个主成分与源数据几乎没有相似之处。

#### 特征重要性

顾名思义，特征重要性技术用于选择重要特征。它基本上使用训练有素的监督分类器来选择特征。我们可以借助 scikit-learn Python 库的 `ExtraTreeClassifier` 类实现此特征选择技术。

#### 示例

在此示例中，我们将使用 `ExtraTreeClassifier` 从 Pima Indians Diabetes 数据集中选择特征。

```python
from pandas import read_csv
from sklearn.ensemble import ExtraTreesClassifier
path = r'C:\Desktop\pima-indians-diabetes.csv'
names = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
dataframe = read_csv(data, names=names)
array = dataframe.values
```

接下来，我们将数组分离为输入和输出组件：

```python
X = array[:,0:8]
Y = array[:,8]
```

以下代码行将从数据集中提取特征：

```python
model = ExtraTreesClassifier()
model.fit(X, Y)
print(model.feature_importances_)
```

##### 输出

```text
[ 0.11070069  0.2213717   0.08824115  0.08068703  0.07281761  0.14548537
  0.12654214  0.15415431]
```

从输出中，我们可以观察到每个属性都有分数。分数越高，该属性的重要性就越高。

## 分类

分类可以定义为从观察值或给定数据点预测类别或类别的过程。分类输出可以具有诸如“黑色”或“白色”或“垃圾邮件”或“非垃圾邮件”的形式。

从数学上讲，分类是近似从输入变量（X）到输出变量（Y）的映射函数（f）的任务。它基本上属于监督机器学习，其中目标也与输入数据集一起提供。

分类问题的一个示例可以是电子邮件中的垃圾邮件检测。输出只能有两个类别，“垃圾邮件”和“非垃圾邮件”；因此这是二元类型的分类。

要实现此分类，我们首先需要训练分类器。对于此示例，“垃圾邮件”和“非垃圾邮件”电子邮件将用作训练数据。成功训练分类器后，它可以用于检测未知电子邮件。

### 分类中的学习者类型

关于分类问题，我们有两种类型的学习者：

#### 惰性学习者

顾名思义，这种类型的学习者在存储训练数据后等待测试数据出现。只有在获得测试数据后才进行分类。它们在训练上花费的时间较少，但在预测上花费的时间较多。惰性学习者的示例包括 K-最近邻和基于案例的推理。

#### 积极学习者

与惰性学习者相反，积极学习者在存储训练数据后不等待测试数据出现就构建分类模型。它们在训练上花费的时间较多，但在预测上花费的时间较少。积极学习者的示例包括决策树、朴素贝叶斯和人工神经网络（ANN）。

### 在 Python 中构建分类器

Scikit-learn 是一个用于机器学习的 Python 库，可用于在 Python 中构建分类器。在 Python 中构建分类器的步骤如下：

#### 导入必要的 python 包

要使用 scikit-learn 构建分类器，我们需要导入它。我们可以使用以下脚本导入：

```python
import sklearn
```

#### 导入数据集

导入必要的包后，我们需要一个数据集来构建分类预测模型。我们可以从 sklearn 数据集导入，也可以根据需要使用其他数据集。我们将使用 sklearn 的乳腺癌威斯康星诊断数据库。我们可以使用以下脚本导入：

```python
from sklearn.datasets import load_breast_cancer
```

以下脚本将加载数据集；

```python
data = load_breast_cancer()
```

我们还需要组织数据，可以使用以下脚本完成：

```python
label_names = data['target_names']
labels = data['target']
feature_names = data['feature_names']
features = data['data']
```

以下命令将打印标签的名称，在我们的数据库中是“恶性”和“良性”。

```python
print(label_names)
```

上述命令的输出是标签的名称：

```text
['malignant' 'benign']
```

这些标签映射到二进制值 0 和 1。恶性癌症由 0 表示，良性癌症由 1 表示。

可以使用以下命令查看这些标签的特征名称和特征值：

```python
print(feature_names[0])
```

上述命令的输出是标签 0（即恶性癌症）的特征名称：

```text
mean radius
```

类似地，可以如下生成标签 1 的特征名称：

```python
print(feature_names[1])
```

上述命令的输出是标签 1（即良性癌症）的特征名称：

```text
mean texture
```

我们可以使用以下命令打印这些标签的特征：

```python
print(features[0])
```

这将给出以下输出：

![](img/image-ug6ry1il.jpg)

我们可以使用以下命令打印这些标签的特征：

```python
print(features[1])
```

这将给出以下输出：

![](img/image-xthl6od3.jpg)

#### 步骤 3：将数据组织为训练集和测试集

由于我们需要在未见过的数据上测试模型，因此我们将数据集分为训练集和测试集。我们可以使用 sklearn python 包的 `train_test_split()` 函数将数据拆分为集合。以下命令将导入该函数：

```python
from sklearn.model_selection import train_test_split
```

现在，下一个命令将数据拆分为训练和测试数据。在此示例中，我们使用 40%的数据进行测试，60%的数据进行训练：

```python
train, test, train_labels, test_labels = train_test_split(features,labels,test_size = 0.40, random_state = 42)
```

#### 步骤 4-模型评估

将数据分为训练和测试后，我们需要构建模型。我们将使用朴素贝叶斯算法来实现此目的。以下命令将导入 GaussianNB 模块：

```python
from sklearn.naive_bayes import GaussianNB
```

现在，初始化模型，如下所示：

```python
gnb = GaussianNB()
```

接下来，借助以下命令，我们可以训练模型：

```python
model = gnb.fit(train, train_labels)
```

现在，为了评估目的，我们需要进行预测。可以使用 `predict()` 函数完成，如下所示：

```python
preds = gnb.predict(test)
print(preds)
```

这将给出以下输出：

![](img/image-8ryvrtzp.jpg)

上面输出中的 0 和 1 序列是恶性肿瘤和良性肿瘤类别的预测值。

#### 步骤 5-查找准确性

我们可以通过比较两个数组（即 test_labels 和 preds）来查找上一步中构建的模型的准确性，我们将使用 `accuracy_score()` 函数来确定准确性。

```python
from sklearn.metrics import accuracy_score
print(accuracy_score(test_labels,preds))
```

```text
0.951754385965
```

上面的输出显示朴素贝叶斯分类器的准确率为 95.17%。

### 分类评估指标

即使您已经完成了机器学习应用程序或模型的实现，工作也尚未完成。我们必须找出我们的模型有多有效？可能存在不同的评估指标，但我们必须仔细选择，因为指标的选择会影响机器学习算法性能的衡量和比较方式。

以下是您可以根据数据集和问题类型选择的一些重要分类评估指标：

#### 混淆矩阵

这是衡量分类问题性能的最简单方法，其中输出可以是两种或更多类型的类别。混淆矩阵不过是一个具有两个维度的表格，即“实际”和“预测”，此外，两个维度都有“真正例（TP）”、“真负例（TN）”、“假正例（FP）”、“假负例（FN）”，如下所示：

![](img/image-0g4d269c.jpg)

与混淆矩阵相关的术语解释如下：

- 真正例（TP）：当数据点的实际类别和预测类别均为 1 时的情况。
- 真负例（TN）：当数据点的实际类别和预测类别均为 0 时的情况。
- 假正例（FP）：当数据点的实际类别为 0 且预测类别为 1 时的情况。
- 假负例（FN）：当数据点的实际类别为 1 且预测类别为 0 时的情况。

我们可以使用 `confusion_matrix()` 函数查找混淆矩阵。借助以下脚本，我们可以找到上述构建的二元分类器的混淆矩阵：

```python
from sklearn.metrics import confusion_matrix
```

##### 输出

```text
[[ 73   7]
 [  4 144]]
```

#### 准确率

它可以定义为我们的 ML 模型做出的正确预测的数量。我们可以使用以下公式通过混淆矩阵轻松计算：

![](img/image-gi9km3o4.jpg)

对于上述构建的二元分类器，TP + TN = 73+144 = 217，TP+FP+FN+TN = 73+7+4+144=228。

因此，准确率 = 217/228 = 0.951754385965，这与我们创建二元分类器后计算的结果相同。

##### 精确率

精确率用于文档检索，可以定义为我们的 ML 模型返回的正确文档的数量。我们可以使用以下公式通过混淆矩阵轻松计算：

![](img/image-bkjn42l8.jpg)

对于上述构建的二元分类器，TP = 73，TP+FP = 73+7 = 80。因此，精确率 = 73/80 = 0.915

##### 召回率或敏感性

召回率可以定义为我们的 ML 模型返回的正例数量。我们可以使用以下公式通过混淆矩阵轻松计算：

![](img/image-2muwvvjn.jpg)

对于上述构建的二元分类器，TP = 73，TP+FN = 73+4 = 77。因此，召回率 = 73/77 = 0.94805

##### 特异性

特异性与召回率相反，可以定义为我们的 ML 模型返回的负例数量。我们可以使用以下公式通过混淆矩阵轻松计算：

![](img/image-wqion56u.jpg)

对于上述构建的二元分类器，TN = 144，TN+FP = 144+7 = 151。因此，特异性 = 144/151 = 0.95364

### 各种 ML 分类算法

以下是一些重要的 ML 分类算法：

- 逻辑回归
- 支持向量机（SVM）
- 决策树
- 朴素贝叶斯
- 随机森林

我们将在后续章节中详细讨论所有这些分类算法。

### 应用

分类算法的一些最重要应用如下：

- 语音识别
- 手写识别
- 生物识别
- 文档分类

## 逻辑回归

逻辑回归是一种监督学习分类算法，用于预测目标变量的概率。目标或因变量的性质是二分的，这意味着只有两个可能的类别。

简单来说，因变量本质上是二进制的，数据编码为 1（代表成功/是）或 0（代表失败/否）。

从数学上讲，逻辑回归模型将 P(Y=1)预测为 X 的函数。它是最简单的 ML 算法之一，可用于各种分类问题，如垃圾邮件检测、糖尿病预测、癌症检测等。

### 逻辑回归的类型

通常，逻辑回归是指具有二元目标变量的二元逻辑回归，但还有另外两类目标变量可以由它预测。基于这些类别的数量，逻辑回归可以分为以下类型：

#### 二元或二项式

在这种分类中，因变量将只有两种可能的类型，即 1 和 0。例如，这些变量可能代表成功或失败、是或否、赢或输等。

#### 多项式

在这种分类中，因变量可以有 3 个或更多可能的无序类型，或者没有定量意义的类型。例如，这些变量可能代表“类型 A”或“类型 B”或“类型 C”。

#### 有序

在这种分类中，因变量可以有 3 个或更多可能的有序类型，或者具有定量意义的类型。例如，这些变量可能代表“差”或“好”、“非常好”、“优秀”，每个类别可以有 0,1,2,3 的分数。

### 逻辑回归假设

在深入逻辑回归的实现之前，我们必须了解以下假设：

- 在二元逻辑回归的情况下，目标变量必须始终是二元的，期望的结果由因子水平 1 表示。
- 模型中不应存在多重共线性，这意味着自变量必须彼此独立。
- 我们必须在模型中包含有意义的变量。
- 我们应该为逻辑回归选择较大的样本量。

### 二元逻辑回归模型

逻辑回归的最简单形式是二元或二项式逻辑回归，其中目标或因变量只能有 2 种可能的类型，即 1 或 0。它允许我们对多个预测变量和二元/二项式目标变量之间的关系进行建模。在逻辑回归的情况下，线性函数基本上用作另一个函数的输入，如以下关系所示：

![](img/image-d04ozeqr.jpg)

其中，是逻辑或 sigmoid 函数，可以如下给出：

![](img/image-ybazjn6q.jpg)

sigmoid 曲线可以借助以下图形表示。我们可以看到 y 轴的值介于 0 和 1 之间，并在 0.5 处穿过 x 轴。

![](img/image-z9ip75fn.jpg)

类别可以分为正类或负类。如果输出介于 0 和 1 之间，则属于正类的概率。对于我们的实现，我们解释假设函数的输出，如果≥0.5 则为正，否则为负。我们还需要定义一个损失函数来衡量算法使用函数上的权重（由 theta 表示）执行的效果，如下所示：

![](img/image-pt6lj1im.jpg)

现在，定义损失函数后，我们的主要目标是最小化损失函数。这可以通过拟合权重来完成，这意味着增加或减少权重。借助损失函数对每个权重的导数，我们将能够知道哪些参数应该具有较高的权重，哪些应该具有较小的权重。

以下梯度下降方程告诉我们如果修改参数，损失将如何变化：

![](img/image-62m3rfvg.jpg)

### 在 Python 中实现

现在我们将在 Python 中实现上述二项式逻辑回归的概念。为此，我们使用名为‘iris’的多变量花卉数据集，该数据集有 3 个类别，每个类别有 50 个实例，但我们将使用前两个特征列。每个类别代表一种鸢尾花。

首先，我们需要导入必要的库，如下所示：

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn import datasets
```

接下来，加载鸢尾花数据集，如下所示：

```python
iris = datasets.load_iris()
X = iris.data[:, :2]
y = (iris.target != 0) * 1
```

我们可以如下绘制训练数据：

![](img/image-08nwyhxl.jpg)
![](img/image-vnv2wyh2.jpg)

接下来，我们将定义 sigmoid 函数、损失函数和梯度下降，如下所示：

```python
class LogisticRegression:
    def __init__(self, lr=0.01, num_iter=100000, fit_intercept=True, verbose=False):
        self.lr = lr
        self.num_iter = num_iter
        self.fit_intercept = fit_intercept
        self.verbose = verbose

    def add_intercept(self, X):
        intercept = np.ones((X.shape[0], 1))
        return np.concatenate((intercept, X), axis=1)

    def sigmoid(self, z):
        return 1 / (1 + np.exp(-z))

    def loss(self, h, y):
        return (-y * np.log(h) - (1 - y) * np.log(1 - h)).mean()

    def fit(self, X, y):
        if self.fit_intercept:
            X = self.add_intercept(X)
```

现在，初始化权重，如下所示：

```python
        self.theta = np.zeros(X.shape[1])
        for i in range(self.num_iter):
            z = np.dot(X, self.theta)
            h = self.sigmoid(z)
            gradient = np.dot(X.T, (h - y)) / y.size
            self.theta -= self.lr * gradient
            z = np.dot(X, self.theta)
            h = self.sigmoid(z)
            loss = self.loss(h, y)
            if(self.verbose ==True and i % 10000 == 0):
                print(f'loss: {loss} \t')
```

借助以下脚本，我们可以预测输出概率：

```python
    def predict_prob(self, X):
        if self.fit_intercept:
            X = self.add_intercept(X)
        return self.sigmoid(np.dot(X, self.theta))

    def predict(self, X):
        return self.predict_prob(X).round()
```

接下来，我们可以评估模型并绘制它，如下所示：

```python
model = LogisticRegression(lr=0.1, num_iter=300000)
preds = model.predict(X)
(preds == y).mean()
plt.figure(figsize=(10, 6))
plt.scatter(X[y == 0][:, 0], X[y == 0][:, 1], color='g', label='0')
plt.scatter(X[y == 1][:, 0], X[y == 1][:, 1], color='y', label='1')
plt.legend()
x1_min, x1_max = X[:,0].min(),X[:,0].max(),
x2_min, x2_max = X[:,1].min(),X[:,1].max(),
xx1, xx2 = np.meshgrid(np.linspace(x1_min, x1_max), np.linspace(x2_min, x2_max))
grid = np.c_[xx1.ravel(), xx2.ravel()]
probs = model.predict_prob(grid).reshape(xx1.shape)
plt.contour(xx1, xx2, probs, [0.5], linewidths=1, colors='red');
```

![](img/image-vrk92cb4.jpg)

### 多项式逻辑回归模型

逻辑回归的另一种有用形式是多项式逻辑回归，其中目标或因变量可以有 3 个或更多可能的无序类型，即没有定量意义的类型。

### 在 Python 中实现

现在我们将在 Python 中实现上述多项式逻辑回归的概念。为此，我们使用 sklearn 中的一个数据集。

首先，我们需要导入必要的库，如下所示：

```python
Import sklearn
from sklearn import datasets
from sklearn import linear_model
from sklearn import metrics
from sklearn.model_selection import train_test_split
```

接下来，我们需要加载数字数据集：

```python
digits = datasets.load_digits()
```

现在，定义特征矩阵（X）和响应向量（y），如下所示：

```python
X = digits.data
y = digits.target
```

借助下一行代码，我们可以将 X 和 y 拆分为训练集和测试集：

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.4, random_state=1)
```

现在创建逻辑回归对象，如下所示：

```python
digreg = linear_model.LogisticRegression()
```

现在，我们需要使用训练集训练模型，如下所示：

```python
digreg.fit(X_train, y_train)
```

接下来，在测试集上进行预测，如下所示：

```python
y_pred = digreg.predict(X_test)
```

接下来打印模型的准确性，如下所示：

```python
print("Accuracy of Logistic Regression model is:", metrics.accuracy_score(y_test, y_pred)*100)
```

##### 输出

```text
Accuracy of Logistic Regression model is: 95.6884561891516
```

从上面的输出中，我们可以看到模型的准确率约为 96%。

## 支持向量机（SVM）

支持向量机（SVM）是强大而灵活的监督机器学习算法，既可用于分类也可用于回归。但通常，它们用于分类问题。在 20 世纪 60 年代，SVM 首次被引入，后来在 1990 年得到了改进。与其他机器学习算法相比，SVM 有其独特的实现方式。最近，由于它们处理多个连续和分类变量的能力，它们非常受欢迎。

### SVM 的工作原理

SVM 模型基本上是多维空间中不同类别的超平面表示。超平面将以迭代方式由 SVM 生成，以便最小化误差。SVM 的目标是将数据集划分为类别，以找到最大间隔超平面（MMH）。

![](img/image-lcdnr985.jpg)

以下是 SVM 中的重要概念：

- 支持向量：最接近超平面的数据点称为支持向量。分隔线将借助这些数据点定义。
- 超平面：如上图所示，它是一个决策平面或空间，被具有不同类别的对象集分隔。
- 间隔：它可以定义为不同类别的最近数据点之间的两条线之间的间隙。它可以计算为从直线到支持向量的垂直距离。大间隔被认为是好的间隔，小间隔被认为是坏的间隔。

SVM 的主要目标是将数据集划分为类别，以找到最大间隔超平面（MMH），这可以通过以下两个步骤完成：

1. 首先，SVM 将迭代生成超平面，以最佳方式分隔类别。
2. 然后，它将选择正确分隔类别的超平面。

### 在 Python 中实现 SVM

要在 Python 中实现 SVM，我们将从标准库导入开始，如下所示：

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import seaborn as sns; sns.set()
```

接下来，我们从 `sklearn.dataset.sample_generator` 创建一个示例数据集，该数据集具有线性可分的数据，用于使用 SVM 进行分类：

```python
from sklearn.datasets.samples_generator import make_blobs
X, y = make_blobs(n_samples=100, centers=2,
                  random_state=0, cluster_std=0.50)
plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='summer');
```

生成具有 100 个样本和 2 个簇的示例数据集后，输出如下：

![](img/image-bbdjrney.jpg)

我们知道 SVM 支持判别分类。它通过简单地找到一条线（在二维情况下）或流形（在多维情况下）来将类别彼此分开。它在上面的数据集上实现如下：

```python
xfit = np.linspace(-1, 3.5)
plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='summer')
plt.plot([0.6], [2.1], 'x', color='black', markeredgewidth=4, markersize=12)
for m, b in [(1, 0.65), (0.5, 1.6), (-0.2, 2.9)]:
    plt.plot(xfit, m * xfit + b, '-k')
plt.xlim(-1, 3.5);
```

输出如下：

![](img/image-u1bbto3e.jpg)

我们可以从上面的输出中看到，有三个不同的分隔符完美地判别了上述样本。

如前所述，SVM 的主要目标是将数据集划分为类别，以找到最大间隔超平面（MMH），因此我们可以在每个线周围绘制一定宽度的间隔，直到最近的点，而不是在类别之间绘制零线。可以这样做：

```python
xfit = np.linspace(-1, 3.5)
plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='summer')
for m, b, d in [(1, 0.65, 0.33),(0.5, 1.6, 0.55),(-0.2, 2.9, 0.2)]:
    yfit= m * xfit + b
    plt.plot(xfit, yfit, '-k')
    plt.fill_between(xfit, yfit - d, yfit + d, edgecolor='none', color='#AAAAAA', alpha=0.4)
plt.xlim(-1, 3.5);
```

![](img/image-hhyldu8h.jpg)

从上面的输出图像中，我们可以轻松观察到判别分类器中的“间隔”。SVM 将选择最大化间隔的线。

接下来，我们将使用 Scikit-Learn 的支持向量分类器在此数据上训练 SVM 模型。在这里，我们使用线性内核来拟合 SVM，如下所示：

```python
from sklearn.svm import SVC # "Support vector classifier"
model = SVC(kernel='linear', C=1E10)
model.fit(X, y)
```

输出如下：

```text
SVC(C=10000000000.0, cache_size=200, class_weight=None, coef0=0.0,
    decision_function_shape='ovr', degree=3, gamma='auto_deprecated',
    kernel='linear', max_iter=-1, probability=False, random_state=None,
    shrinking=True, tol=0.001, verbose=False)
```

现在，为了更好地理解，以下将绘制 2D SVC 的决策函数：

```python
def decision_function(model, ax=None, plot_support=True):
    if ax is None:
        ax = plt.gca()
    xlim = ax.get_xlim()
    ylim = ax.get_ylim()
```

为了评估模型，我们需要创建网格，如下所示：

```python
    x = np.linspace(xlim[0], xlim[1], 30)
    y = np.linspace(ylim[0], ylim[1], 30)
    Y, X = np.meshgrid(y, x)
    xy = np.vstack([X.ravel(),Y.ravel()]).T
    P = model.decision_function(xy).reshape(X.shape)
```

接下来，我们需要绘制决策边界和间隔，如下所示：

```python
    ax.contour(X, Y, P, colors='k',
               levels=[-1, 0, 1], alpha=0.5, linestyles=['--', '-', '--'])
```

现在，类似地绘制支持向量，如下所示：

```python
    if plot_support:
        ax.scatter(model.support_vectors_[:, 0],
                   model.support_vectors_[:, 1],
                   s=300, linewidth=1, facecolors='none');
    ax.set_xlim(xlim)
    ax.set_ylim(ylim)
```

现在，使用此函数拟合我们的模型，如下所示：

```python
plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='summer')
decision_function(model);
```

![](img/image-yu0gbf1o.jpg)

我们可以从上面的输出中观察到，SVM 分类器拟合到具有间隔（即虚线）和支持向量（此拟合的关键元素）的数据，这些支持向量接触虚线。这些支持向量点存储在分类器的 `support_vectors_` 属性中，如下所示：

```python
model.support_vectors_
```

输出如下：

```text
array([[0.5323772 , 3.31338909],
       [2.11114739, 3.57660449],
       [1.46870582, 1.86947425]])
```

### SVM 内核

实际上，SVM 算法是使用内核实现的，内核将输入数据空间转换为所需的形式。SVM 使用一种称为内核技巧的技术，其中内核获取低维输入空间并将其转换为更高维的空间。简单来说，内核通过添加更多维度将不可分的问题转换为可分的问题。它使 SVM 更强大、更灵活、更准确。以下是 SVM 使用的一些内核类型：

#### 线性内核

它可以用作任何两个观察之间的点积。线性内核的公式如下：

```math
k(x,xi) = sum(x*xi)
```

从上面的公式中，我们可以看到两个向量（例如 x 和 xi）之间的乘积是每对输入值乘积的和。

#### 多项式内核

它是线性内核的更通用形式，可以区分弯曲或非线性输入空间。以下是多项式内核的公式：

```math
K(x, xi) = 1 + sum(x * xi)^d
```

其中 d 是多项式的度数，我们需要在学习算法中手动指定。

#### 径向基函数内核

RBF 内核主要用于 SVM 分类，将输入空间映射到无限维空间。以下公式从数学上解释了它：

```math
K(x,xi) = exp(-gamma * sum((x – xi²))
```

其中，gamma 范围从 0 到 1。我们需要在学习算法中手动指定它。gamma 的一个好的默认值是 0.1。

由于我们为线性可分数据实现了 SVM，我们可以在 Python 中为非线性可分数据实现它。这可以通过使用内核来完成。

#### 示例

以下是使用内核创建 SVM 分类器的示例。我们将使用 sklearn 中的鸢尾花数据集。

我们将从导入以下包开始：

```python
import pandas as pd
import numpy as np
from sklearn import svm, datasets
import matplotlib.pyplot as plt
```

现在，我们需要加载输入数据：

```python
iris = datasets.load_iris()
```

从此数据集中，我们取前两个特征，如下所示：

```python
X = iris.data[:, :2]
y = iris.target
```

接下来，我们将使用原始数据绘制 SVM 边界，如下所示：

```python
x_min, x_max = X[:, 0].min() - 1, X[:, 0].max() + 1
y_min, y_max = X[:,1].min() - 1, X[:, 1].max() + 1
h = (x_max / x_min)/100
xx, yy = np.meshgrid(np.arange(x_min, x_max, h), np.arange(y_min, y_max, h))
X_plot = np.c_[xx.ravel(), yy.ravel()]
```

现在，我们需要提供正则化参数的值，如下所示：

```python
C = 1.0
```

接下来，可以创建 SVM 分类器对象，如下所示：

```python
Svc_classifier = svm.SVC(kernel='linear', C=C).fit(X, y)
Z = svc_classifier.predict(X_plot)
Z = Z.reshape(xx.shape)
plt.figure(figsize=(15, 5))
plt.subplot(121)
plt.contourf(xx, yy, Z, cmap=plt.cm.tab10, alpha=0.3)
plt.scatter(X[:, 0], X[:, 1], c=y, cmap=plt.cm.Set1)
plt.xlabel('Sepal length')
plt.ylabel('Sepal width')
plt.xlim(xx.min(), xx.max())
plt.title('Support Vector Classifier with linear kernel')
```

##### 输出

```text
Text(0.5, 1.0, ‘Support Vector Classifier with linear kernel’)
```

![](img/image-h98iv0tu.jpg)

要创建具有 rbf 内核的 SVM 分类器，我们可以将内核更改为 rbf，如下所示：

```python
Svc_classifier = svm.SVC(kernel='rbf', gamma ='auto',C=C).fit(X, y)
Z = svc_classifier.predict(X_plot)
Z = Z.reshape(xx.shape)
plt.figure(figsize=(15, 5))
plt.subplot(121)
plt.contourf(xx, yy, Z, cmap=plt.cm.tab10, alpha=0.3)
plt.scatter(X[:, 0], X[:, 1], c=y, cmap=plt.cm.Set1)
plt.xlabel('Sepal length')
plt.ylabel('Sepal width')
plt.xlim(xx.min(), xx.max())
plt.title('Support Vector Classifier with rbf kernel')
```

##### 输出

```text
Text(0.5, 1.0, 'Support Vector Classifier with rbf kernel')
```

![](img/image-27ncdmtl.jpg)

我们将 gamma 的值设为‘auto’，但您也可以提供 0 到 1 之间的值。

### SVM 分类器的优缺点

#### SVM 分类器的优点

SVM 分类器提供很高的准确性，并且在高维空间中表现良好。SVM 分类器基本上使用训练点的子集，因此结果使用非常少的内存。

#### SVM 分类器的缺点

它们的训练时间很长，因此在实践中不适合大型数据集。另一个缺点是 SVM 分类器在重叠类别上表现不佳。

## 决策树

通常，决策树分析是一种预测建模工具，可应用于许多领域。决策树可以通过算法方法构建，该方法可以根据不同的条件以不同的方式分割数据集。决策树是最强大的算法，属于监督算法类别。

它们可用于分类和回归任务。树的两个主要实体是决策节点（数据被分割的地方）和叶节点（我们得到结果的地方）。下面给出了一个二叉树的示例，用于预测一个人是否适合，提供各种信息，如年龄、饮食习惯和锻炼习惯：

![](img/image-uq5wg1ky.jpg)

在上面的决策树中，问题是决策节点，最终结果是叶节点。我们有以下两种类型的决策树：

- 分类决策树：在这种决策树中，决策变量是分类的。上面的决策树是分类决策树的示例。
- 回归决策树：在这种决策树中，决策变量是连续的。

### 实现决策树算法

#### 基尼指数

它是用于评估数据集中二元分割的成本函数的名称，适用于分类目标变量“成功”或“失败”。

基尼指数的值越高，同质性越高。完美的基尼指数值为 0，最差为 0.5（对于 2 类问题）。可以使用以下步骤计算分割的基尼指数：

1. 首先，使用公式 `p²+q²` 计算子节点的基尼指数，这是成功和失败概率的平方和。
2. 接下来，使用该分割的每个节点的加权基尼分数计算分割的基尼指数。

分类和回归树（CART）算法使用基尼方法生成二元分割。

#### 创建分割

分割基本上包括数据集中的一个属性和一个值。我们可以借助以下三个部分在数据集中创建分割：

- 第 1 部分：计算基尼分数：我们在上一节中刚刚讨论了这一部分。
- 第 2 部分：分割数据集：它可以定义为将数据集分成两个行列表，其中包含属性的索引和该属性的分割值。从数据集中获得两个组（右和左）后，我们可以使用第一部分计算的基尼分数计算分割值。分割值将决定属性将属于哪个组。
- 第 3 部分：评估所有分割：找到基尼分数并分割数据集后的下一部分是评估所有分割。为此，首先，我们必须检查与每个属性关联的每个值作为候选分割。然后我们需要通过评估分割的成本来找到最佳分割。最佳分割将用作决策树中的节点。

#### 构建树

我们知道树有根节点和终端节点。创建根节点后，我们可以通过以下两个部分构建树：

##### 第 1 部分：创建终端节点

在创建决策树的终端节点时，一个重要的点是决定何时停止生长树或创建进一步的终端节点。这可以通过使用两个标准来完成，即最大树深度和最小节点记录，如下所示：

- 最大树深度：顾名思义，这是树中根节点之后的最大节点数。一旦树达到最大深度（即一旦树获得最大数量的终端节点），我们必须停止添加终端节点。
- 最小节点记录：它可以定义为给定节点负责的最小训练模式数。一旦树达到这些最小节点记录或低于此最小值，我们必须停止添加终端节点。

终端节点用于进行最终预测。

##### 第 2 部分：递归分割

正如我们理解何时创建终端节点，现在我们可以开始构建我们的树。递归分割是构建树的一种方法。在这种方法中，一旦创建了一个节点，我们就可以通过一次又一次地调用相同的函数，在数据集分割生成的每个数据组上递归地创建子节点（添加到现有节点的节点）。

#### 预测

构建决策树后，我们需要对其进行预测。基本上，预测涉及使用特定提供的数据行导航决策树。

我们可以借助递归函数进行预测，如上所述。相同的预测例程再次调用左子节点或右子节点。

#### 假设

以下是我们创建决策树时的一些假设：

- 在准备决策树时，训练集作为根节点。
- 决策树分类器更喜欢特征值是分类的。如果您想使用连续值，则必须在模型构建之前对其进行离散化。
- 基于属性的值，记录被递归分布。
- 统计方法将用于将属性放置在任何节点位置，即作为根节点或内部节点。

### 在 Python 中实现

#### 示例

在以下示例中，我们将在 Pima Indian Diabetes 上实现决策树分类器：

首先，从导入必要的 python 包开始：

```python
import pandas as pd
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
```

接下来，从其网页链接下载鸢尾花数据集，如下所示：

```python
col_names = ['pregnant', 'glucose', 'bp', 'skin', 'insulin', 'bmi', 'pedigree', 'age', 'label']
pima = pd.read_csv(r"C:\pima-indians-diabetes.csv", header=None, names=col_names)
pima.head()
```

![](img/image-uz4qxh5f.jpg)

现在，将数据集拆分为特征和目标变量，如下所示：

```python
feature_cols = ['pregnant', 'insulin', 'bmi', 'age','glucose','bp','pedigree']
X = pima[feature_cols] # Features
y = pima.label # Target variable
```

接下来，我们将数据分为训练和测试拆分。以下代码将数据集拆分为 70%的训练数据和 30%的测试数据：

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=1)
```

接下来，使用 sklearn 的 `DecisionTreeClassifier` 类训练模型，如下所示：

```python
clf = DecisionTreeClassifier()
clf = clf.fit(X_train,y_train)
```

最后，我们需要进行预测。可以使用以下脚本完成：

```python
y_pred = clf.predict(X_test)
```

接下来，我们可以获取准确率分数、混淆矩阵和分类报告，如下所示：

```python
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score
result = confusion_matrix(y_test, y_pred)
print("Confusion Matrix:")
print(result)
result1 = classification_report(y_test, y_pred)
print("Classification Report:",)
print (result1)
result2 = accuracy_score(y_test,y_pred)
print("Accuracy:",result2)
```

##### 输出

![](img/image-fbrat01g.jpg)

### 可视化决策树

上述决策树可以借助以下代码进行可视化：

```python
from sklearn.tree import export_graphviz
from sklearn.externals.six import StringIO
from IPython.display import Image
import pydotplus
dot_data = StringIO()
export_graphviz(clf, out_file=dot_data, filled=True, rounded=True,
                special_characters=True,feature_names = feature_cols,
                class_names=['0','1'])
graph = pydotplus.graph_from_dot_data(dot_data.getvalue())
graph.write_png('Pima_diabetes_Tree.png')
Image(graph.create_png())
```

![](img/image-ute656cl.jpg)

## 朴素贝叶斯

朴素贝叶斯算法是一种基于应用贝叶斯定理的分类技术，其强假设是所有预测变量彼此独立。简单来说，假设是类中特征的存在与同一类中任何其他特征的存在是独立的。例如，如果一部手机具有触摸屏、互联网功能、良好的摄像头等，则可以认为它是智能手机。尽管所有这些特征彼此依赖，但它们独立地贡献于该手机是智能手机的概率。

### 在 Python 中使用朴素贝叶斯构建模型

Python 库 Scikit learn 是最有用的库，可帮助我们在 Python 中构建朴素贝叶斯模型。在 Scikit learn Python 库下，我们有以下三种类型的朴素贝叶斯模型：

#### 高斯朴素贝叶斯

它是最简单的朴素贝叶斯分类器，假设每个标签的数据来自简单的高斯分布。

#### 多项式朴素贝叶斯

另一个有用的朴素贝叶斯分类器是多项式朴素贝叶斯，其中特征被假设来自简单的多项式分布。这种类型的朴素贝叶斯最适合表示离散计数的特征。

#### 伯努利朴素贝叶斯

另一个重要模型是伯努利朴素贝叶斯，其中特征被假设为二进制（0 和 1）。使用“词袋”模型的文本分类可以是伯努利朴素贝叶斯的应用。

#### 示例

根据我们的数据集，我们可以选择上述任何一种朴素贝叶斯模型。在这里，我们将在 Python 中实现高斯朴素贝叶斯模型：

我们将从必要的导入开始：

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns; sns.set()
```

现在，通过使用 Scikit learn 的 `make_blobs()` 函数，我们可以生成具有高斯分布的点簇，如下所示：

```python
from sklearn.datasets import make_blobs
X, y = make_blobs(300, 2, centers=2, random_state=2, cluster_std=1.5)
plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='summer');
```

接下来，要使用 GaussianNB 模型，我们需要导入并创建其对象，如下所示：

```python
from sklearn.naive_bayes import GaussianNB
model_GBN = GaussianNB()
model_GNB.fit(X, y);
```

现在，我们必须进行预测。可以在生成一些新数据后完成，如下所示：

```python
rng = np.random.RandomState(0)
Xnew = [-6, -14] + [14, 18] * rng.rand(2000, 2)
ynew = model_GNB.predict(Xnew)
```

接下来，我们绘制新数据以查找其边界：

```python
plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='summer')
lim = plt.axis()
plt.scatter(Xnew[:, 0], Xnew[:, 1], c=ynew, s=20, cmap='summer', alpha=0.1)
plt.axis(lim);
```

现在，借助以下代码行，我们可以找到第一个和第二个标签的后验概率：

```python
yprob = model_GNB.predict_proba(Xnew)
yprob[-10:].round(3)
```

##### 输出

![](img/image-1r1dcf5l.jpg)

### 优点和缺点

#### 优点

以下是使用朴素贝叶斯分类器的一些优点：

- 朴素贝叶斯分类易于实现且速度快。
- 它将比判别模型（如逻辑回归）更快地收敛。
- 它需要较少的训练数据。
- 它本质上具有高度可扩展性，或者它们随预测变量和数据点的数量线性扩展。
- 它可以进行概率预测，并且可以处理连续和离散数据。
- 朴素贝叶斯分类算法可用于二元和多类分类问题。

#### 缺点

以下是使用朴素贝叶斯分类器的一些缺点：

- 朴素贝叶斯分类最重要的缺点之一是其强特征独立性，因为在现实生活中，几乎不可能有一组完全独立的特征。
- 朴素贝叶斯分类的另一个问题是“零频率”，这意味着如果一个分类变量有一个类别但在训练数据集中未被观察到，那么朴素贝叶斯模型将为其分配零概率，并且无法进行预测。

### 朴素贝叶斯分类的应用

以下是朴素贝叶斯分类的一些常见应用：

- 实时预测：由于其易于实现和快速计算，它可用于实时预测。
- 多类预测：朴素贝叶斯分类算法可用于预测目标变量多个类别的后验概率。
- 文本分类：由于多类预测的特性，朴素贝叶斯分类算法非常适合文本分类。这就是为什么它也用于解决垃圾邮件过滤和情感分析等问题。
- 推荐系统：与协同过滤等算法一起，朴素贝叶斯构成了一个推荐系统，可用于过滤未见过的信息，并预测用户是否喜欢给定的资源。

#### 随机森林

随机森林是一种监督学习算法，既可用于分类也可用于回归。但然而，它主要用于分类问题。我们知道森林由树木组成，更多的树木意味着更健壮的森林。类似地，随机森林算法在数据样本上创建决策树，然后从每个决策树获得预测，最后通过投票选择最佳解决方案。它是一种集成方法，比单个决策树更好，因为它通过平均结果来减少过拟合。

### 随机森林算法的工作原理

我们可以借助以下步骤理解随机森林算法的工作原理：

1. 步骤 1：首先，从给定的数据集中选择随机样本。
2. 步骤 2：接下来，此算法将为每个样本构建一个决策树。然后它将从每个决策树获得预测结果。
3. 步骤 3：在此步骤中，将对每个预测结果进行投票。
4. 步骤 4：最后，选择得票最多的预测结果作为最终预测结果。

下图将说明其工作原理：

![](img/image-ip5w6bgb.jpg)

### 在 Python 中实现

首先，从导入必要的 Python 包开始：

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

接下来，从其网页链接下载鸢尾花数据集，如下所示：

```python
path = "https://archive.ics.uci.edu/ml/machine-learning-databases/iris/iris.data"
```

接下来，我们需要为数据集分配列名，如下所示：

```python
headernames = ['sepal-length','sepal-width', 'petal-length', 'petal-width', 'Class']
```

现在，我们需要将数据集读取到 pandasdataframe 中，如下所示：

```python
dataset = pd.read_csv(path, names=headernames)
dataset.head()
```

![](img/image-9w8xoniz.jpg)

数据预处理将借助以下脚本行完成：

```python
X = dataset.iloc[:, :-1].values
y = dataset.iloc[:, 4].values
```

接下来，我们将数据分为训练和测试拆分。以下代码将数据集拆分为 70%的训练数据和 30%的测试数据：

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.30)
```

接下来，使用 sklearn 的 `RandomForestClassifier` 类训练模型，如下所示：

```python
from sklearn.ensemble import RandomForestClassifier
classifier = RandomForestClassifier(n_estimators=50)
classifier.fit(X_train, y_train)
```

最后，我们需要进行预测。可以使用以下脚本完成：

```python
y_pred = classifier.predict(X_test)
```

接下来，打印结果，如下所示：

```python
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score
result = confusion_matrix(y_test, y_pred)
print("Confusion Matrix:")
print(result)
result1 = classification_report(y_test, y_pred)
print("Classification Report:",)
print (result1)
result2 = accuracy_score(y_test,y_pred)
print("Accuracy:",result2)
```

##### 输出

![](img/image-odxy0l86.jpg)

### 随机森林的优缺点

#### 优点

以下是随机森林算法的优点：

- 它通过平均或组合不同决策树的结果来克服过拟合问题。
- 随机森林比单个决策树更适合处理大范围的数据项。
- 随机森林比单个决策树具有更小的方差。
- 随机森林非常灵活，具有非常高的准确性。
- 随机森林算法不需要数据缩放。即使在提供未缩放的数据后，它也能保持良好的准确性。
- 即使大部分数据缺失，随机森林算法也能保持良好的准确性。

#### 缺点

以下是随机森林算法的缺点：

- 复杂性是随机森林算法的主要缺点。
- 随机森林的构建比决策树更困难且更耗时。
- 实现随机森林算法需要更多的计算资源。
- 当我们有大量决策树时，它的直观性较差。
- 与其他算法相比，使用随机森林的预测过程非常耗时。

## 回归

回归是另一个重要且广泛使用的统计和机器学习工具。基于回归的任务的关键目标是预测给定输入数据的输出标签或响应，这些响应是连续的数值。输出将基于模型在训练阶段学到的内容。基本上，回归模型使用输入数据特征（自变量）及其相应的连续数值输出（因变量或结果变量）来学习输入和相应输出之间的特定关联。

![](img/image-nhqiymwb.jpg)

### 回归模型的类型

![](img/image-qovpc9qu.jpg)

回归模型有以下两种类型：

- 简单回归模型：这是最基本的回归模型，其中预测来自数据的单个单变量特征。
- 多元回归模型：顾名思义，在此回归模型中，预测来自数据的多个特征。

### 在 Python 中构建回归器

Python 中的回归器模型可以像构建分类器一样构建。Scikit-learn 是一个用于机器学习的 Python 库，也可用于在 Python 中构建回归器。

在以下示例中，我们将构建基本的回归模型，该模型将拟合一条线到数据，即线性回归器。在 Python 中构建回归器的必要步骤如下：

#### 步骤 1：导入必要的 python 包

要使用 scikit-learn 构建回归器，我们需要导入它以及其他必要的包。我们可以使用以下脚本导入：

```python
import numpy as np
from sklearn import linear_model
import sklearn.metrics as sm
import matplotlib.pyplot as plt
```

#### 步骤 2：导入数据集

导入必要的包后，我们需要一个数据集来构建回归预测模型。我们可以从 sklearn 数据集导入，也可以根据需要使用其他数据集。我们将使用我们保存的输入数据。我们可以使用以下脚本导入：

```python
input = r'C:\linear.txt'
```

接下来，我们需要加载此数据。我们使用函数加载它。

```python
input_data = np.loadtxt(input,delimiter=',')
X, y = input_data[:, :-1], input_data[:, -1]
```

#### 步骤 3：将数据组织为训练集和测试集

由于我们需要在未见过的数据上测试模型，因此我们将数据集分为训练集和测试集。以下命令将执行此操作：

```python
training_samples = int(0.6 * len(X))
testing_samples = len(X) - num_training
X_train, y_train = X[:training_samples], y[:training_samples]
X_test, y_test = X[training_samples:], y[training_samples:]
```

#### 步骤 4-模型评估和预测

将数据分为训练和测试后，我们需要构建模型。我们将使用 Scikit-learn 的函数来实现此目的。以下命令将创建一个线性回归器对象。

```python
reg_linear= linear_model.LinearRegression()
```

接下来，使用训练样本训练此模型，如下所示：

```python
reg_linear.fit(X_train, y_train)
```

现在，最后我们需要使用测试数据进行预测。

```python
y_test_pred = reg_linear.predict(X_test)
```

#### 步骤 5-绘图和可视化

预测后，我们可以借助以下脚本绘制和可视化它：

```python
plt.scatter(X_test, y_test, color='red')
plt.plot(X_test, y_test_pred, color='black', linewidth=2)
plt.xticks(())
plt.yticks(())
plt.show()
```

##### 输出

![](img/image-yxjdsiyu.jpg)

在上面的输出中，我们可以看到数据点之间的回归线。

#### 步骤 6-性能计算

我们还可以借助各种性能指标计算回归模型的性能，如下所示：

```python
print("Regressor model performance:")
print("Mean absolute error(MAE) =",round(sm.mean_absolute_error(y_test, y_test_pred), 2))
print("Mean squared error(MSE) =", round(sm.mean_squared_error(y_test, y_test_pred), 2))
print("Median absolute error =", round(sm.median_absolute_error(y_test, y_test_pred), 2))
print("Explain variance score =",round(sm.explained_variance_score(y_test, y_test_pred), 2))
print("R2 score =",round(sm.r2_score(y_test, y_test_pred), 2))
```

##### 输出

```text
Regressor model performance:
Mean absolute error(MAE) = 1.78
Mean squared error(MSE) = 3.89
Median absolute error = 2.01
Explain variance score = -0.09
R2 score = -0.09
```

### ML 回归算法的类型

最有用和最受欢迎的 ML 回归算法是线性回归算法，它进一步分为两种类型，即：

- 简单线性回归算法。
- 多元线性回归算法。

我们将在下一章讨论它并在 Python 中实现它。

### 应用

ML 回归算法的应用如下：

- 预测或预测分析：回归的重要用途之一是预测或预测分析。例如，我们可以预测 GDP、石油价格，或者简单地说，随时间变化的定量数据。
- 我们可以借助回归优化业务流程。例如，商店经理可以创建一个统计模型来理解客户到达的高峰时间。
- 错误纠正：在业务中，做出正确的决策与优化业务流程同样重要。回归可以帮助我们做出正确的决策，也可以纠正已经实施的决策。
- 它是经济学中最常用的工具。我们可以使用回归来预测供应、需求、消费、库存投资等。
- 一家金融公司总是对最小化风险组合感兴趣，并希望了解影响客户的因素。所有这些都可以借助回归模型进行预测。

## 线性回归

线性回归可能是最重要和最广泛使用的回归技术之一。它是最简单的回归方法之一。它的主要优点之一是易于解释结果。

### 问题表述

当实现某些因变量𝑦对独立变量集𝐱 = (𝑥₁, …, 𝑥ᵣ)的线性回归时，其中𝑟是预测变量的数量，您假设𝑦和𝐱之间存在线性关系：𝑦 = 𝛽₀ + 𝛽₁𝑥₁ + ⋯ + 𝛽ᵣ𝑥ᵣ + 𝜀。这个方程是回归方程。𝛽₀, 𝛽₁, …, 𝛽ᵣ是回归系数，𝜀是随机误差。

线性回归计算回归系数的估计量，或者简单地说是预测权重，用𝑏₀, 𝑏₁, …, 𝑏ᵣ表示。这些估计量定义了估计的回归函数𝑓(𝐱) = 𝑏₀ + 𝑏₁𝑥₁ + ⋯ + 𝑏ᵣ𝑥ᵣ。这个函数应该足够好地捕获输入和输出之间的依赖关系。

每个观察值𝑖 = 1, …, 𝑛的估计或预测响应𝑓(𝐱ᵢ)应尽可能接近相应的实际响应𝑦ᵢ。所有观察值𝑖 = 1, …, 𝑛的差异𝑦ᵢ - 𝑓(𝐱ᵢ)称为残差。回归是关于确定最佳预测权重，即对应于最小残差的权重。

为了获得最佳权重，您通常最小化所有观察值𝑖 = 1, …, 𝑛的残差平方和（SSR）：SSR = Σᵢ(𝑦ᵢ - 𝑓(𝐱ᵢ))²。这种方法称为普通最小二乘法。

### 回归性能

实际响应𝑦ᵢ, 𝑖 = 1, …, 𝑛的变化部分是由于对预测变量𝐱ᵢ的依赖。然而，输出还有额外的固有方差。

决定系数，用𝑅²表示，告诉您使用特定回归模型，𝑦中可以由对𝐱的依赖解释的变化量。较大的𝑅²表示更好的拟合，并且意味着模型可以更好地解释输出随不同输入的变化。

值𝑅² = 1 对应于 SSR = 0。这是完美的拟合，因为预测和实际响应的值完全相互拟合。

### 简单线性回归

简单或单变量线性回归是线性回归的最简单情况，因为它只有一个自变量，𝐱 = 𝑥。

下图说明了简单线性回归：

![](img/image-ciwp5l1s.jpg)

#### 简单线性回归示例

在实现简单线性回归时，您通常从给定的输入-输出（𝑥-𝑦）对集合开始。这些对是您的观察值，在图中显示为绿色圆圈。例如，最左边的观察值具有输入𝑥 = 5 和实际输出或响应𝑦 = 5。下一个具有𝑥 = 15 和𝑦 = 20，依此类推。

估计的回归函数，由黑线表示，具有方程𝑓(𝑥) = 𝑏₀ + 𝑏₁𝑥。您的目标是计算预测权重𝑏₀和𝑏₁的最优值，以最小化 SSR 并确定估计的回归函数。

𝑏₀的值，也称为截距，显示估计回归线与𝑦轴相交的点。它是𝑥 = 0 时估计响应𝑓(𝑥)的值。𝑏₁的值确定估计回归线的斜率。

预测响应，显示为红色方块，是回归线上对应于输入值的点。例如，对于输入𝑥 = 5，预测响应为𝑓(5) = 8.33，由最左边的红色方块表示。

垂直虚线灰色线代表残差，可以计算为𝑦ᵢ - 𝑓(𝐱ᵢ) = 𝑦ᵢ - 𝑏₀ - 𝑏₁𝑥ᵢ，对于𝑖 = 1, …, 𝑛。它们是绿色圆圈和红色方块之间的距离。当您实现线性回归时，您实际上是在尝试最小化这些距离，并使红色方块尽可能接近预定义的绿色圆圈。

### 多元线性回归

多元或多变量线性回归是具有两个或更多自变量的线性回归的情况。

如果只有两个自变量，则估计的回归函数是𝑓(𝑥₁, 𝑥₂) = 𝑏₀ + 𝑏₁𝑥₁ + 𝑏₂𝑥₂。它表示三维空间中的回归平面。回归的目标是确定权重𝑏₀, 𝑏₁和𝑏₂的值，使得该平面尽可能接近实际响应，同时产生最小的 SSR。

超过两个自变量的情况类似，但更通用。估计的回归函数是𝑓(𝑥₁, …, 𝑥ᵣ) = 𝑏₀ + 𝑏₁𝑥₁ + ⋯ +𝑏ᵣ𝑥ᵣ，当输入数量为𝑟时，有𝑟 + 1 个权重需要确定。

### 多项式回归

您可以将多项式回归视为线性回归的通用情况。您假设输出和输入之间存在多项式依赖关系，因此，估计的回归函数是多项式的。

换句话说，除了像𝑏₁𝑥₁这样的线性项之外，您的回归函数𝑓可以包括非线性项，如𝑏₂𝑥₁², 𝑏₃𝑥₁³，甚至𝑏₄𝑥₁𝑥₂, 𝑏₅𝑥₁²𝑥₂。

多项式回归的最简单示例具有单个自变量，估计的回归函数是二次多项式：𝑓(𝑥) = 𝑏₀ + 𝑏₁𝑥 + 𝑏₂𝑥²。

现在，请记住，您想要计算𝑏₀, 𝑏₁和𝑏₂以最小化 SSR。这些是您的未知数！

记住这一点，将先前的回归函数与用于线性回归的函数𝑓(𝑥₁, 𝑥₂) = 𝑏₀ + 𝑏₁𝑥₁ + 𝑏₂𝑥₂进行比较。它们看起来非常相似，并且都是未知数𝑏₀, 𝑏₁和𝑏₂的线性函数。这就是为什么您可以将多项式回归问题作为线性问题来解决，其中项𝑥²被视为输入变量。

在两个变量和二次多项式的情况下，回归函数具有以下形式：𝑓(𝑥₁, 𝑥₂) = 𝑏₀ + 𝑏₁𝑥₁ + 𝑏₂𝑥₂ + 𝑏₃𝑥₁² + 𝑏₄𝑥₁𝑥₂ + 𝑏₅𝑥₂²。

解决问题的过程与前面的情况相同。您对五个输入应用线性回归：𝑥₁, 𝑥₂, 𝑥₁², 𝑥₁𝑥₂和𝑥₂²。作为回归的结果，您获得最小化 SSR 的六个权重的值：𝑏₀, 𝑏₁, 𝑏₂, 𝑏₃, 𝑏₄和𝑏₅。

当然，还有更一般的问题，但这应该足以说明问题。

### 欠拟合和过拟合

在实现多项式回归时可能出现的一个非常重要的问题是关于选择多项式回归函数的最佳次数。

没有直接的规则可以做到这一点。它取决于具体情况。但是，您应该意识到选择次数可能导致的两个问题：欠拟合和过拟合。

欠拟合发生在模型无法准确捕获数据之间的依赖关系时，通常是由于其自身简单性的结果。它通常在已知数据上产生较低的𝑅²，并且在应用于新数据时具有较差的泛化能力。

过拟合发生在模型学习数据依赖性和随机波动时。换句话说，模型过于好地学习了现有数据。具有许多特征或项的复杂模型通常容易过拟合。当应用于已知数据时，此类模型通常产生高𝑅²。然而，它们通常不能很好地泛化，并且在用于新数据时具有明显较低的𝑅²。

下图说明了欠拟合、良好拟合和过拟合的模型：

![](img/image-2ukydv8e.jpg)

#### 欠拟合、良好拟合和过拟合模型的示例

左上图显示了一条具有低𝑅²的线性回归线。同样重要的是，直线无法考虑实际响应随着𝑥远离二十五而向零增加的事实。这很可能是欠拟合的例子。

右上图说明了次数等于二的多项式回归。在这种情况下，这可能是建模此数据的最佳次数。该模型具有在许多情况下令人满意的𝑅²值，并且很好地显示了趋势。

左下图呈现了次数等于三的多项式回归。𝑅²的值高于前面的情况。该模型在已知数据上的表现优于以前的模型。然而，它显示出一些过拟合的迹象，特别是对于接近六十的输入值，其中线开始下降，尽管实际数据没有显示这一点。

最后，在右下图中，您可以看到完美的拟合：六个点和五次（或更高）的多项式线产生𝑅² = 1。每个实际响应等于其相应的预测。

在某些情况下，这可能正是您所寻找的。然而，在许多情况下，这是一个过拟合的模型。它很可能在未见过的数据上表现不佳，特别是对于大于五十的输入。

例如，它毫无根据地假设对于大于五十的𝑥，响应显著下降，并且对于接近六十的𝑥，𝑦达到零。这种行为是过度努力学习和拟合现有数据的结果。

### 用于线性回归的 Python 包

现在是时候开始在 Python 中实现线性回归了。为此，您将应用适当的包及其函数和类。

NumPy 是一个基础的 Python 科学包，允许对单维和多维数组进行许多高性能操作。它还提供许多数学例程。当然，它是开源的。

包 scikit-learn 是一个广泛使用的 Python 机器学习库，建立在 NumPy 和其他一些包之上。它提供了预处理数据、降低维度、实现回归、分类、聚类等的手段。像 NumPy 一样，scikit-learn 也是开源的。

如果您想实现线性回归并需要超出 scikit-learn 范围的功能，您应该考虑 stats models。它是一个强大的 Python 包，用于估计统计模型、执行测试等。它也是开源的。

### 使用 scikit-learn 的简单线性回归

您将从最简单的情况开始，即简单线性回归。实现线性回归时有五个基本步骤：

1. 导入您需要的包和类。
2. 提供要处理的数据，并最终进行适当的转换。
3. 创建回归模型并使用现有数据拟合它。
4. 检查模型拟合的结果，以了解模型是否令人满意。
5. 应用模型进行预测。

这些步骤对于大多数回归方法和实现或多或少是通用的。在本书的其余部分，您将学习如何在几种不同的场景中执行这些步骤。

#### 步骤 1：导入包和类

第一步是导入包 numpy 和类 `LinearRegression`，来自 `sklearn.linear_model`：

```python
>>> import numpy as np
>>> from sklearn.linear_model import LinearRegression
```

现在，您拥有了实现线性回归所需的所有功能。

NumPy 的基本数据类型是称为 `numpy.ndarray` 的数组类型。本章的其余部分使用术语数组来引用 `numpy.ndarray` 类型的实例。

您将使用类 `sklearn.linear_model.LinearRegression` 来执行线性和多项式回归，并相应地进行预测。

#### 步骤 2：提供数据

第二步是定义要处理的数据。输入（回归变量，𝑥）和输出（响应，𝑦）应该是数组或类似对象。这是为回归提供数据的最简单方式：

```python
>>> x = np.array([5, 15, 25, 35, 45, 55]).reshape((-1, 1))
>>> y = np.array([5, 20, 14, 32, 22, 38])
```

现在，您有两个数组：输入 x 和输出 y。您应该在 x 上调用 `.reshape()`，因为此数组必须是二维的，或者更准确地说，它必须有一列和尽可能多的行。这正是 `.reshape()` 的参数(-1, 1)指定的。

这是 x 和 y 现在的样子：

```python
>>> x
array([[ 5],
       [15],
       [25],
       [35],
       [45],
       [55]])
>>> y
array([ 5, 20, 14, 32, 22, 38])
```

如您所见，x 有两个维度，`x.shape` 是(6, 1)，而 y 有一个维度，`y.shape` 是(6,)。

#### 步骤 3：创建模型并拟合它

下一步是创建线性回归模型并使用现有数据拟合它。创建类 `LinearRegression` 的实例，它将表示回归模型：

```python
>>> model = LinearRegression()
```

此语句将变量 model 创建为 `LinearRegression` 的实例。您可以向 `LinearRegression` 提供几个可选参数：

- `fit_intercept` 是一个布尔值，如果为 True，则决定计算截距𝑏₀，如果为 False，则将其视为等于零。默认为 True。
- `normalize` 是一个布尔值，如果为 True，则决定对输入变量进行归一化。默认为 False，在这种情况下，它不会对输入变量进行归一化。
- `copy_X` 是一个布尔值，决定是复制（True）还是覆盖输入变量（False）。默认为 True。
- `n_jobs` 是整数或 None。它表示并行计算中使用的工作数。默认为 None，通常表示一个工作。-1 表示使用所有可用的处理器。

您的模型如上所述使用所有参数的默认值。是时候开始使用模型了。首先，您需要在 model 上调用 `.fit()`：

```python
>>> model.fit(x, y)
LinearRegression()
```

使用 `.fit()`，您使用现有的输入和输出 x 和 y 作为参数来计算权重𝑏₀和𝑏₁的最优值。换句话说，`.fit()` 拟合模型。它返回 self，即变量 model 本身。这就是为什么您可以将最后两条语句替换为这一条：

```python
>>> model = LinearRegression().fit(x, y)
```

此语句与前两条语句执行相同的操作。它只是更短。

#### 步骤 4：获取结果

一旦您的模型拟合，您就可以获取结果以检查模型是否令人满意地工作并解释它。您可以通过在 model 上调用 `.score()` 来获得决定系数𝑅²：

```python
>>> r_sq = model.score(x, y)
>>> print(f"coefficient of determination: {r_sq}")
coefficient of determination: 0.7158756137479542
```

当您应用 `.score()` 时，参数也是预测变量 x 和响应 y，返回值是𝑅²。

model 的属性是 `.intercept_`，表示系数𝑏₀，和 `.coef_`，表示𝑏₁：

```python
>>> print(f"intercept: {model.intercept_}")
intercept: 5.633333333333329
>>> print(f"slope: {model.coef_}")
slope: [0.54]
```

上面的代码说明了如何获取𝑏₀和𝑏₁。您可以注意到 `.intercept_` 是一个标量，而 `.coef_` 是一个数组。

注意：在 scikit-learn 中，按照惯例，尾随下划线表示属性是估计的。在此示例中，`.intercept_` 和 `.coef_` 是估计值。

𝑏₀的值约为 5.63。这说明当𝑥为零时，您的模型预测响应为 5.63。值𝑏₁ = 0.54 意味着当𝑥增加 1 时，预测响应增加 0.54。

您会注意到您也可以将 y 作为二维数组提供。在这种情况下，您将获得类似的结果。它可能看起来像这样：

```python
>>> new_model = LinearRegression().fit(x, y.reshape((-1, 1)))
>>> print(f"intercept: {new_model.intercept_}")
intercept: [5.63333333]
>>> print(f"slope: {new_model.coef_}")
slope: [[0.54]]
```

如您所见，此示例与前一个非常相似，但在此情况下，`.intercept_` 是一个包含单个元素𝑏₀的一维数组，`.coef_` 是一个包含单个元素𝑏₁的二维数组。

#### 步骤 5：预测响应

一旦您有了一个令人满意的模型，那么您就可以使用它对现有或新数据进行预测。要获得预测响应，请使用 `.predict()`：

```python
>>> y_pred = model.predict(x)
>>> print(f"predicted response:\n{y_pred}")
predicted response:
[ 8.33333333 13.73333333 19.13333333 24.53333333 29.93333333 35.33333333]
```

应用 `.predict()` 时，您将回归变量作为参数传递，并获得相应的预测响应。这是一种几乎相同的预测响应的方式：

```python
>>> y_pred = model.intercept_ + model.coef_ * x
>>> print(f"predicted response:\n{y_pred}")
predicted response:
[[ 8.33333333]
 [13.73333333]
 [19.13333333]
 [24.53333333]
 [29.93333333]
 [35.33333333]]
```

在这种情况下，您将 x 的每个元素乘以 `model.coef_` 并将 `model.intercept_` 加到乘积中。

这里的输出与前面的示例仅在维度上不同。预测响应现在是一个二维数组，而在前面的情况下，它有一个维度。

如果您将 x 的维度减少到一个，那么这两种方法将产生相同的结果。您可以通过在将 x 乘以 `model.coef_` 时将 x 替换为 `x.reshape(-1)`、`x.flatten()` 或 `x.ravel()` 来实现。

在实践中，回归模型通常用于预测。这意味着您可以使用拟合模型根据新输入计算输出：

```python
>>> x_new = np.arange(5).reshape((-1, 1))
>>> x_new
array([[0],
       [1],
       [2],
       [3],
       [4]])
>>> y_new = model.predict(x_new)
>>> y_new
array([5.63333333, 6.17333333, 6.71333333, 7.25333333, 7.79333333])
```

这里 `.predict()` 应用于新的回归变量 `x_new` 并产生响应 `y_new`。此示例方便地使用 numpy 生成一个数组，其中包含从 0（包含）到 5（不包含）的元素，即 0, 1, 2, 3 和 4。

### 使用 scikit-learn 的多元线性回归

您可以按照与简单回归相同的步骤实现多元线性回归。主要区别在于您的 x 数组现在将有两列或更多列。

#### 步骤 1 和 2：导入包和类，并提供数据

首先，您导入 numpy 和 `sklearn.linear_model.LinearRegression` 并提供已知的输入和输出：

```python
>>> import numpy as np
>>> from sklearn.linear_model import LinearRegression
>>> x = [
...     [0, 1], [5, 1], [15, 2], [25, 5], [35, 11], [45, 15], [55, 34], [60, 35]
... ]
>>> y = [4, 5, 20, 14, 32, 22, 38, 43]
>>> x, y = np.array(x), np.array(y)
```

这是定义输入 x 和输出 y 的简单方法。您可以打印 x 和 y 以查看它们现在的样子：

```python
>>> x
array([[ 0,  1],
       [ 5,  1],
       [15,  2],
       [25,  5],
       [35, 11],
       [45, 15],
       [55, 34],
       [60, 35]])
>>> y
array([ 4,  5, 20, 14, 32, 22, 38, 43])
```

在多元线性回归中，x 是一个至少有两列的二维数组，而 y 通常是一个一维数组。这是多元线性回归的一个简单示例，x 恰好有两列。

#### 步骤 3：创建模型并拟合它

下一步是创建回归模型作为 `LinearRegression` 的实例，并使用 `.fit()` 拟合它：

```python
>>> model = LinearRegression().fit(x, y)
```

此语句的结果是变量 model，它引用 `LinearRegression` 类型的对象。它表示使用现有数据拟合的回归模型。

#### 步骤 4：获取结果

您可以以与简单线性回归相同的方式获取模型的属性：

```python
>>> r_sq = model.score(x, y)
>>> print(f"coefficient of determination: {r_sq}")
coefficient of determination: 0.8615939258756776
>>> print(f"intercept: {model.intercept_}")
intercept: 5.52257927519819
>>> print(f"coefficients: {model.coef_}")
coefficients: [0.44706965 0.25502548]
```

您使用 `.score()` 获得𝑅²的值，并使用 `.intercept_` 和 `.coef_` 获得回归系数估计量的值。同样，`.intercept_` 持有偏差𝑏₀，而现在 `.coef_` 是一个包含𝑏₁和𝑏₂的数组。

在此示例中，截距约为 5.52，这是当𝑥₁ = 𝑥₂ = 0 时预测响应的值。𝑥₁增加 1 导致预测响应增加 0.45。类似地，当𝑥₂增长 1 时，响应增加 0.26。

#### 步骤 5：预测响应

预测也以与简单线性回归相同的方式工作：

```python
>>> y_pred = model.predict(x)
>>> print(f"predicted response:\n{y_pred}")
predicted response:
[ 5.77760476  8.012953   12.73867497 17.9744479  23.97529728 29.4660957
 38.78227633 41.27265006]
```

预测响应是使用 `.predict()` 获得的，这等效于以下内容：

```python
>>> y_pred = model.intercept_ + np.sum(model.coef_ * x, axis=1)
>>> print(f"predicted response:\n{y_pred}")
predicted response:
[ 5.77760476  8.012953   12.73867497 17.9744479  23.97529728 29.4660957
 38.78227633 41.27265006]
```

您可以通过将输入的每一列乘以适当的权重，将结果求和，并将截距加到总和中来预测输出值。

您也可以将此模型应用于新数据：

```python
>>> x_new = np.arange(10).reshape((-1, 2))
>>> x_new
array([[0, 1],
       [2, 3],
       [4, 5],
       [6, 7],
       [8, 9]])
>>> y_new = model.predict(x_new)
>>> y_new
array([ 5.77760476,  7.18179502,  8.58598528,  9.99017554, 11.3943658 ])
```

这就是使用线性回归模型的预测。

### 使用 scikit-learn 的多项式回归

使用 scikit-learn 实现多项式回归与线性回归非常相似。只有一个额外的步骤：您需要转换输入数组以包含非线性项，如𝑥²。

#### 步骤 1：导入包和类

除了 numpy 和 `sklearn.linear_model.LinearRegression`，您还应该从 `sklearn.preprocessing` 导入类 `PolynomialFeatures`：

```python
>>> import numpy as np
>>> from sklearn.linear_model import LinearRegression
>>> from sklearn.preprocessing import PolynomialFeatures
```

导入现在完成，您拥有工作所需的一切。

#### 步骤 2：提供数据

此步骤定义输入和输出，与线性回归的情况相同：

```python
>>> x = np.array([5, 15, 25, 35, 45, 55]).reshape((-1, 1))
>>> y = np.array([15, 11, 2, 8, 25, 32])
```

现在您拥有适当格式的输入和输出。请记住，您需要输入是二维数组。这就是为什么使用 `.reshape()`。

#### 步骤 3：转换输入数据

这是您需要为多项式回归实现的新步骤！正如您之前学到的，在实现多项式回归时，您需要包含𝑥²——可能还有其他项——作为附加特征。因此，您应该转换输入数组 x 以包含任何附加列，其中包含𝑥²的值，最终包含更多特征。

可以通过多种方式转换输入数组，例如使用 numpy 的 `insert()`。但类 `PolynomialFeatures` 对此目的非常方便。继续创建此类的实例：

```python
>>> transformer = PolynomialFeatures(degree=2, include_bias=False)
```

变量 transformer 引用 `PolynomialFeatures` 的实例，您可以使用它来转换输入 x。

您可以向 `PolynomialFeatures` 提供几个可选参数：

- `degree` 是一个整数（默认为 2），表示多项式回归函数的次数。
- `interaction_only` 是一个布尔值（默认为 False），决定是否仅包含交互特征（True）或所有特征（False）。
- `include_bias` 是一个布尔值（默认为 True），决定是否包含偏差或截距列（值为 1）（True）或不包含（False）。

此示例使用除 `include_bias` 之外的所有参数的默认值。您有时会想尝试函数的次数，无论如何提供此参数对可读性都有好处。

在应用 transformer 之前，您需要使用 `.fit()` 拟合它：

```python
>>> transformer.fit(x)
PolynomialFeatures(include_bias=False)
```

一旦 transformer 拟合，它就可以创建新的、修改后的输入数组。您应用 `.transform()` 来执行此操作：

```python
>>> x_ = transformer.transform(x)
```

这是使用 `.transform()` 转换输入数组。它将输入数组作为参数并返回修改后的数组。

您也可以使用 `.fit_transform()` 将前面的三条语句替换为一条：

```python
>>> x_ = PolynomialFeatures(degree=2, include_bias=False).fit_transform(x)
```

使用 `.fit_transform()`，您在一条语句中拟合并转换输入数组。此方法也接受输入数组，并有效地执行与按顺序调用 `.fit()` 和 `.transform()` 相同的操作。它也返回修改后的数组。新的输入数组如下所示：

```python
>>> x_
array([[  5.,  25.],
       [ 15., 225.],
       [ 25., 625.],
       [ 35., 1225.],
       [ 45., 2025.],
       [ 55., 3025.]])
```

修改后的输入数组包含两列：一列包含原始输入，另一列包含它们的平方。

#### 步骤 3：创建模型并拟合它

此步骤也与线性回归的情况相同。您创建并拟合模型：

```python
>>> model = LinearRegression().fit(x_, y)
```

回归模型现在已创建并拟合。它已准备好应用。您应该记住，`.fit()` 的第一个参数是修改后的输入数组 `x_`，而不是原始的 x。

#### 步骤 4：获取结果

您可以以与线性回归相同的方式获取模型的属性：

```python
>>> r_sq = model.score(x_, y)
>>> print(f"coefficient of determination: {r_sq}")
coefficient of determination: 0.8908516262498563
>>> print(f"intercept: {model.intercept_}")
intercept: 21.372321428571436
>>> print(f"coefficients: {model.coef_}")
coefficients: [-1.32357143  0.02839286]
```

同样，`.score()` 返回𝑅²。它的第一个参数也是修改后的输入 `x_`，而不是 x。权重的值与 `.intercept_` 和 `.coef_` 相关联。这里，`.intercept_` 表示𝑏₀，而 `.coef_` 引用包含𝑏₁和𝑏₂的数组。

您可以使用不同的转换和回归参数获得非常相似的结果：

```python
>>> x_ = PolynomialFeatures(degree=2, include_bias=True).fit_transform(x)
```

如果您使用默认参数 `include_bias=True` 调用 `PolynomialFeatures`，或者如果您只是省略它，那么您将获得新的输入数组 `x_`，其中包含额外的最左列，其中仅包含 1 值。此列对应于截距。在这种情况下，修改后的输入数组如下所示：

```python
>>> x_
array([[1.000e+00, 5.000e+00, 2.500e+01],
       [1.000e+00, 1.500e+01, 2.250e+02],
       [1.000e+00, 2.500e+01, 6.250e+02],
       [1.000e+00, 3.500e+01, 1.225e+03],
       [1.000e+00, 4.500e+01, 2.025e+03],
       [1.000e+00, 5.500e+01, 3.025e+03]])
```

`x_` 的第一列包含 1，第二列包含 x 的值，而第三列包含 x 的平方。

截距已经包含在最左列的 1 中，您在创建 `LinearRegression` 的实例时不需要再次包含它。因此，您可以提供 `fit_intercept=False`。下一条语句如下所示：

```python
>>> model = LinearRegression(fit_intercept=False).fit(x_, y)
```

变量 model 再次对应于新的输入数组 `x_`。因此，`x_` 应作为第一个参数传递，而不是 x。

这种方法产生以下结果，与前面的情况相似：

```python
>>> r_sq = model.score(x_, y)
>>> print(f"coefficient of determination: {r_sq}")
coefficient of determination: 0.8908516262498564
>>> print(f"intercept: {model.intercept_}")
intercept: 0.0
>>> print(f"coefficients: {model.coef_}")
coefficients: [21.37232143 -1.32357143  0.02839286]
```

您看到现在 `.intercept_` 为零，但 `.coef_` 实际上将𝑏₀作为其第一个元素。其他一切都相同。

#### 步骤 5：预测响应

如果您想获得预测响应，只需使用 `.predict()`，但请记住参数应该是修改后的输入 `x_`，而不是旧的 x：

```python
>>> y_pred = model.predict(x_)
>>> print(f"predicted response:\n{y_pred}")
predicted response:
[15.46428571  7.90714286  6.02857143  9.82857143 19.30714286 34.46428571]
```

如您所见，预测的工作方式与线性回归的情况几乎相同。它只需要修改后的输入，而不是原始输入。

如果您有多个输入变量，您可以应用相同的过程。您将拥有一个包含多于一列的输入数组，但其他一切都相同。这是一个例子：

```python
>>> # 步骤 1：导入包和类
>>> import numpy as np
>>> from sklearn.linear_model import LinearRegression
>>> from sklearn.preprocessing import PolynomialFeatures
>>> # 步骤 2a：提供数据
>>> x = [
...     [0, 1], [5, 1], [15, 2], [25, 5], [35, 11], [45, 15], [55, 34], [60, 35]
... ]
>>> y = [4, 5, 20, 14, 32, 22, 38, 43]
>>> x, y = np.array(x), np.array(y)
>>> # 步骤 2b：转换输入数据
>>> x_ = PolynomialFeatures(degree=2, include_bias=False).fit_transform(x)
>>> # 步骤 3：创建模型并拟合它
>>> model = LinearRegression().fit(x_, y)
>>> # 步骤 4：获取结果
>>> r_sq = model.score(x_, y)
>>> intercept, coefficients = model.intercept_, model.coef_
>>> # 步骤 5：预测响应
>>> y_pred = model.predict(x_)
```

此回归示例产生以下结果和预测：

```python
>>> print(f"coefficient of determination: {r_sq}")
coefficient of determination: 0.9453701449127822
>>> print(f"intercept: {intercept}")
intercept: 0.8430556452395876
>>> print(f"coefficients:\n{coefficients}")
coefficients:
[ 2.44828275  0.16160353 -0.15259677  0.47928683 -0.4641851 ]
>>> print(f"predicted response:\n{y_pred}")
predicted response:
[ 0.54047408 11.36340283 16.07809622 15.79139    29.73858619 23.50834636
 39.05631386 41.92339046]
```

在这种情况下，有六个回归系数，包括截距，如估计的回归函数𝑓(𝑥₁, 𝑥₂) = 𝑏₀ + 𝑏₁𝑥₁ + 𝑏₂𝑥₂ + 𝑏₃𝑥₁² + 𝑏₄𝑥₁𝑥₂ + 𝑏₅𝑥₂²所示。

您还可以注意到，对于相同的问题，多项式回归产生了比多元线性回归更高的决定系数。起初，您可能认为获得如此大的𝑅²是一个极好的结果。它可能是。

### 使用 statsmodels 的高级线性回归

您也可以使用包 statsmodels 在 Python 中实现线性回归。通常，当您需要更详细的结果时，这是可取的。

该过程与 scikit-learn 类似。

#### 步骤 1：导入包

首先，您需要做一些导入。除了 numpy，您还需要导入 `statsmodels.api`：

```python
>>> import numpy as np
>>> import statsmodels.api as sm
```

现在您拥有所需的包。

#### 步骤 2：提供数据并转换输入

您可以以与使用 scikit-learn 相同的方式提供输入和输出：

```python
>>> x = [
...     [0, 1], [5, 1], [15, 2], [25, 5], [35, 11], [45, 15], [55, 34], [60, 35]
... ]
>>> y = [4, 5, 20, 14, 32, 22, 38, 43]
>>> x, y = np.array(x), np.array(y)
```

输入和输出数组已创建，但工作尚未完成。

如果您希望 statsmodels 计算截距𝑏₀，则需要向输入添加 1 列。默认情况下，它不考虑𝑏₀。这只是一个函数调用：

```python
>>> x = sm.add_constant(x)
```

这就是使用 `add_constant()` 向 x 添加 1 列的方式。它将输入数组 x 作为参数，并返回一个新数组，其中在开头插入了 1 列。这是 x 和 y 现在的样子：

```python
>>> x
array([[ 1.,  0.,  1.],
       [ 1.,  5.,  1.],
       [ 1., 15.,  2.],
       [ 1., 25.,  5.],
       [ 1., 35., 11.],
       [ 1., 45., 15.],
       [ 1., 55., 34.],
       [ 1., 60., 35.]])
>>> y
array([ 4,  5, 20, 14, 32, 22, 38, 43])
```

您可以看到修改后的 x 有三列：第一列是 1，对应于𝑏₀并替代截距，以及原始特征的两列。

#### 步骤 3：创建模型并拟合它

基于普通最小二乘的回归模型是类 `statsmodels.regression.linear_model.OLS` 的实例。您可以这样获得一个：

```python
>>> model = sm.OLS(y, x)
```

您应该小心！注意第一个参数是输出，后跟输入。这与相应的 scikit-learn 函数的顺序相反。

一旦您的模型创建，您就可以在其上应用 `.fit()`：

```python
>>> results = model.fit()
```

通过调用 `.fit()`，您获得变量 results，它是类 `statsmodels.regression.linear_model.RegressionResultsWrapper` 的实例。此对象包含有关回归模型的大量信息。

#### 步骤 4：获取结果

变量 results 引用包含有关线性回归结果的详细信息的对象。解释这些结果远远超出了本章的范围，但您将在此处学习如何提取它们。

您可以调用 `.summary()` 来获取包含线性回归结果的表格：

```python
>>> print(results.summary())
                            OLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared:                       0.862
Model:                            OLS   Adj. R-squared:                  0.806
Method:                 Least Squares   F-statistic:                     15.56
Date:                Thu, 12 May 2022   Prob (F-statistic):            0.00713
Time:                        14:15:07   Log-Likelihood:                -24.316
No. Observations:                   8   AIC:                           54.63
Df Residuals:                       5   BIC:                           54.87
Df Model:                           2
Covariance Type:             nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          5.5226      4.431      1.246      0.268      -5.867      16.912
x1             0.4471      0.285      1.567      0.178      -0.286       1.180
x2             0.2550      0.453      0.563      0.598      -0.910       1.420
==============================================================================
Omnibus:                        0.561   Durbin-Watson:                   3.268
Prob(Omnibus):                  0.755   Jarque-Bera (JB):                0.534
Skew:                           0.380   Prob(JB):                        0.766
Kurtosis:                       1.987   Cond. No.                         80.1
==============================================================================

Warnings:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

这个表格非常全面。您可以找到与线性回归相关的许多统计值，包括𝑅², 𝑏₀, 𝑏₁和𝑏₂。

在这个特定的情况下，您可能会收到一个警告，说 kurtosistest 仅对 n>=20 有效。这是由于示例中提供的观察数量较少。

您可以从上面的表格中提取任何值。这是一个例子：

```python
>>> print(f"coefficient of determination: {results.rsquared}")
coefficient of determination: 0.8615939258756776
>>> print(f"adjusted coefficient of determination: {results.rsquared_adj}")
adjusted coefficient of determination: 0.8062314962259487
>>> print(f"regression coefficients: {results.params}")
regression coefficients: [5.52257928 0.44706965 0.25502548]
```

这就是您获得线性回归的一些结果的方式：

- `.rsquared` 持有𝑅²。
- `.rsquared_adj` 表示调整后的𝑅²，即根据输入特征数量校正的𝑅²。
- `.params` 引用包含𝑏₀, 𝑏₁和𝑏₂的数组。

您还可以注意到，这些结果与使用 scikit-learn 针对相同问题获得的结果相同。

#### 步骤 5：预测响应

您可以使用 `.fittedvalues` 或使用输入数组作为参数的 `.predict()` 来获得用于创建模型的输入值的预测响应：

```python
>>> print(f"predicted response:\n{results.fittedvalues}")
predicted response:
[ 5.77760476  8.012953   12.73867497 17.9744479  23.97529728 29.4660957
 38.78227633 41.27265006]
>>> print(f"predicted response:\n{results.predict(x)}")
predicted response:
[ 5.77760476  8.012953   12.73867497 17.9744479  23.97529728 29.4660957
 38.78227633 41.27265006]
```

这是已知输入的预测响应。如果您想使用新的回归变量进行预测，也可以使用新数据作为参数应用 `.predict()`：

```python
>>> x_new = sm.add_constant(np.arange(10).reshape((-1, 2)))
>>> x_new
array([[1., 0., 1.],
       [1., 2., 3.],
       [1., 4., 5.],
       [1., 6., 7.],
       [1., 8., 9.]])
>>> y_new = results.predict(x_new)
>>> y_new
array([ 5.77760476,  7.18179502,  8.58598528,  9.99017554, 11.3943658 ])
```

您可以注意到预测结果与使用 scikit-learn 针对相同问题获得的结果相同。

### 超越线性回归

线性回归有时不合适，特别是对于高复杂度的非线性模型。

幸运的是，还有其他回归技术适用于线性回归效果不佳的情况。其中一些是支持向量机、决策树、随机森林和神经网络。

有许多 Python 库用于使用这些技术进行回归。其中大多数是免费和开源的。这就是为什么 Python 是机器学习的主要编程语言之一的原因。

包 scikit-learn 提供了使用其他回归技术的方式，与您所看到的非常相似。它包含支持向量机、决策树、随机森林等的类，具有 `.fit()`、`.predict()`、`.score()` 等方法。

## 聚类

聚类是一组用于将数据划分为组或簇的技术。簇被松散地定义为数据对象的组，这些对象与其簇中的其他对象比与其他簇中的数据对象更相似。

### 什么是聚类算法？

聚类是一种无监督的机器学习任务。您可能还会听到这被称为聚类分析，因为这种方法的工作方式。

使用聚类算法意味着您将向算法提供大量没有标签的输入数据，并让它在数据中找到任何可以找到的分组。

这些分组被称为簇。簇是一组数据点，这些数据点基于它们与周围数据点的关系而彼此相似。聚类用于特征工程或模式发现等事情。

当您开始处理一无所知的数据时，聚类可能是获得一些见解的好地方。

### 聚类算法的类型

有不同类型的聚类算法可以处理各种独特的数据。

#### 基于密度

在基于密度的聚类中，数据按数据点浓度高的区域分组，这些区域被数据点浓度低的区域包围。基本上，算法找到数据点密集的地方，并将这些地方称为簇。

这样做的好处是簇可以是任何形状。您不受预期条件的约束。

此类型下的聚类算法不会尝试将异常值分配给簇，因此它们被忽略。

#### 基于分布

使用基于分布的聚类方法，所有数据点都被视为簇的一部分，基于它们属于给定簇的概率。

它的工作原理如下：有一个中心点，随着数据点与中心的距离增加，它成为该簇一部分的概率就会降低。

如果您不确定数据中的分布可能是什么，您应该考虑不同类型的算法。

#### 基于质心

基于质心的聚类是您可能最常听到的。它对您给出的初始参数有点敏感，但它快速且高效。

这些类型的算法根据数据中的多个质心来分离数据点。每个数据点根据其与质心的平方距离被分配到一个簇。

这是最常用的聚类类型。

#### 基于层次

基于层次的聚类通常用于层次数据，例如您从公司数据库或分类法中获得的数据。它构建一个簇树，因此所有内容都是从上到下组织的。

这比其他聚类类型更具限制性，但它非常适合特定类型的数据集。

### 何时使用聚类

当您有一组未标记的数据时，您很可能正在使用某种无监督学习算法。

有许多不同的无监督学习技术，如神经网络、强化学习和聚类。您想要使用的特定类型的算法将取决于您的数据是什么样子。

当您尝试进行异常检测以尝试查找数据中的异常值时，您可能想要使用聚类。它通过查找这些簇组并显示确定数据点是否为异常值的边界来提供帮助。

如果您不确定要为机器学习模型使用哪些特征，聚类会发现您可以用来找出数据中突出内容的模式。

聚类对于探索您一无所知的数据特别有用。可能需要一些时间来确定哪种类型的聚类算法效果最好，但当您这样做时，您将获得关于数据的宝贵见解。您可能会发现您从未想到过的联系。

聚类的一些现实世界应用包括保险中的欺诈检测、图书馆中书籍的分类以及营销中的客户细分。它也可以用于更大的问题，如地震分析或城市规划。

### 8 大聚类算法

现在您对聚类算法的工作原理和可用的不同类型有了一些背景知识，我们可以讨论您在实践中通常会看到的实际算法。

我们将在 Python 的 sklearn 库中的示例数据集上实现这些算法。

我们将使用 sklearn 库中的 `make_classification` 数据集来演示不同的聚类算法不适合所有聚类问题。

#### K-means 聚类算法

K-means 聚类是最常用的聚类算法。它是一种基于质心的算法，也是最简单的无监督学习算法。

该算法试图最小化簇内数据点的方差。这也是大多数人接触无监督机器学习的方式。

K-means 最适合在较小的数据集上使用，因为它会迭代所有数据点。这意味着如果数据集中有大量数据点，它将花费更多时间来分类数据点。

由于这是 k-means 聚类数据点的方式，因此它不能很好地扩展。

##### 实现

```python
from numpy import unique
from numpy import where
from matplotlib import pyplot
from sklearn.datasets import make_classification
from sklearn.cluster import KMeans
# initialize the data set we'll work with
training_data, _ = make_classification(
    n_samples=1000,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=4
)
# define the model
kmeans_model = KMeans(n_clusters=2)
# assign each data point to a cluster
dbscan_result = dbscan_model.fit_predict(training_data)
# get all of the unique clusters
dbscan_clusters = unique(dbscan_result)
# plot the DBSCAN clusters
for dbscan_cluster in dbscan_clusters:
    # get data points that fall in this cluster
    index = where(dbscan_result == dbscan_clusters)
    # make the plot
    pyplot.scatter(training_data[index, 0], training_data[index, 1])
# show the DBSCAN plot
pyplot.show()
```

#### DBSCAN 聚类算法

DBSCAN 代表具有噪声的基于密度的空间聚类应用。它是一种基于密度的聚类算法，与 k-means 不同。

这是一种很好的算法，用于查找数据集中的异常值。它基于不同区域中数据点的密度来查找任意形状的簇。它通过低密度区域分隔区域，以便它可以检测高密度簇之间的异常值。

在处理形状奇怪的数据时，此算法优于 k-means。

DBSCAN 使用两个参数来确定簇的定义方式：`minPts`（需要聚类在一起以使区域被视为高密度的最小数据点数）和`eps`（用于确定数据点是否与其他数据点在同一区域的距离）。

选择正确的初始参数对于此算法正常工作至关重要。

##### 实现

```python
from numpy import unique
from numpy import where
from matplotlib import pyplot
from sklearn.datasets import make_classification
from sklearn.cluster import DBSCAN
# initialize the data set we'll work with
training_data, _ = make_classification(
    n_samples=1000,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=4
)
# define the model
dbscan_model = DBSCAN(eps=0.25, min_samples=9)
# train the model
dbscan_model.fit(training_data)
# assign each data point to a cluster
dbscan_result = dbscan_model.predict(training_data)
# get all of the unique clusters
dbscan_cluster = unique(dbscan_result)
# plot the DBSCAN clusters
for dbscan_cluster in dbscan_clusters:
    # get data points that fall in this cluster
    index = where(dbscan_result == dbscan_clusters)
    # make the plot
    pyplot.scatter(training_data[index, 0], training_data[index, 1])
# show the DBSCAN plot
pyplot.show()
```

#### 高斯混合模型算法

k-means 的一个问题是数据需要遵循圆形格式。k-means 计算数据点之间距离的方式与圆形路径有关，因此非圆形数据无法正确聚类。

这是高斯混合模型解决的问题。您不需要圆形数据就能很好地工作。

高斯混合模型使用多个高斯分布来拟合任意形状的数据。

有几个单高斯模型充当此混合模型中的隐藏层。因此，模型计算数据点属于特定高斯分布的概率，这就是它将属于的簇。

##### 实现

```python
from numpy import unique
from numpy import where
from matplotlib import pyplot
from sklearn.datasets import make_classification
from sklearn.mixture import GaussianMixture
# initialize the data set we'll work with
training_data, _ = make_classification(
    n_samples=1000,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=4
)
# define the model
gaussian_model = GaussianMixture(n_components=2)
# train the model
gaussian_model.fit(training_data)
# assign each data point to a cluster
gaussian_result = gaussian_model.predict(training_data)
# get all of the unique clusters
gaussian_clusters = unique(gaussian_result)
# plot Gaussian Mixture the clusters
for gaussian_cluster in gaussian_clusters:
    # get data points that fall in this cluster
    index = where(gaussian_result == gaussian_clusters)
    # make the plot
    pyplot.scatter(training_data[index, 0], training_data[index, 1])
# show the Gaussian Mixture plot
pyplot.show()
```

#### BIRCH 算法

平衡迭代缩减和使用层次结构的聚类（BIRCH）算法在大型数据集上比 k-means 算法表现更好。

它将数据分解为小的摘要，而不是原始数据点，这些摘要被聚类。摘要尽可能多地保存有关数据点的分布信息。

此算法通常与其他聚类算法一起使用，因为其他聚类技术可用于 BIRCH 生成的摘要。

BIRCH 算法的主要缺点是它仅适用于数值数据值。除非您进行一些数据转换，否则不能将其用于分类值。

##### 实现

```python
from numpy import unique
from numpy import where
from matplotlib import pyplot
from sklearn.datasets import make_classification
from sklearn.cluster import Birch
# initialize the data set we'll work with
training_data, _ = make_classification(
    n_samples=1000,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=4
)
# define the model
birch_model = Birch(threshold=0.03, n_clusters=2)
# train the model
birch_model.fit(training_data)
# assign each data point to a cluster
birch_result = birch_model.predict(training_data)
# get all of the unique clusters
birch_clusters = unique(birch_result)
# plot the BIRCH clusters
for birch_cluster in birch_clusters:
    # get data points that fall in this cluster
    index = where(birch_result == birch_clusters)
    # make the plot
    pyplot.scatter(training_data[index, 0], training_data[index, 1])
# show the BIRCH plot
pyplot.show()
```

#### 亲和传播聚类算法

这种聚类算法与其他算法完全不同，因为它聚类数据的方式。

每个数据点与所有其他数据点通信，以让彼此知道它们有多相似，这开始揭示数据中的簇。您不必告诉此算法在初始化参数中期望多少个簇。

当数据点之间发送消息时，会找到称为示例的数据集，它们代表簇。

示例是在数据点相互传递消息并就哪个数据点最能代表簇达成共识后找到的。

当您不确定期望多少个簇时，例如在计算机视觉问题中，这是一个很好的起点。

##### 实现

```python
from numpy import unique
from numpy import where
from matplotlib import pyplot
from sklearn.datasets import make_classification
from sklearn.cluster import AffinityPropagation
# initialize the data set we'll work with
training_data, _ = make_classification(
    n_samples=1000,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=4
)
# define the model
model = AffinityPropagation(damping=0.7)
# train the model
model.fit(training_data)
# assign each data point to a cluster
result = model.predict(training_data)
# get all of the unique clusters
clusters = unique(result)
# plot the clusters
for cluster in clusters:
    # get data points that fall in this cluster
    index = where(result == cluster)
    # make the plot
    pyplot.scatter(training_data[index, 0], training_data[index, 1])
# show the plot
pyplot.show()
```

#### 均值漂移聚类算法

这是另一种特别适用于处理图像和计算机视觉处理的算法。

均值漂移类似于 BIRCH 算法，因为它也在没有设置初始簇数的情况下查找簇。

这是一种层次聚类算法，但缺点是它在处理大型数据集时不能很好地扩展。

它的工作原理是迭代所有数据点并将它们移向众数。在此上下文中，众数是区域中数据点的高密度区域。

这就是为什么您可能听到此算法被称为众数搜索算法。它将对每个数据点执行此迭代过程，并将它们移动到其他数据点所在的位置，直到所有数据点都被分配到一个簇。

##### 实现

```python
from numpy import unique
from numpy import where
from matplotlib import pyplot
from sklearn.datasets import make_classification
from sklearn.cluster import MeanShift
# initialize the data set we'll work with
training_data, _ = make_classification(
    n_samples=1000,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=4
)
# define the model
mean_model = MeanShift()
# assign each data point to a cluster
mean_result = mean_model.fit_predict(training_data)
# get all of the unique clusters
mean_clusters = unique(mean_result)
# plot Mean-Shift the clusters
for mean_cluster in mean_clusters:
    # get data points that fall in this cluster
    index = where(mean_result == mean_cluster)
    # make the plot
    pyplot.scatter(training_data[index, 0], training_data[index, 1])
# show the Mean-Shift plot
pyplot.show()
```

#### OPTICS 算法

OPTICS 代表排序点以识别聚类结构。它是一种基于密度的算法，类似于 DBSCAN，但它更好，因为它可以在密度变化的数据中找到有意义的簇。它通过排序数据点来实现这一点，以便最近的点在排序中是邻居。

这使得检测不同密度的簇变得更容易。OPTICS 算法只处理每个数据点一次，类似于 DBSCAN（尽管它比 DBSCAN 运行得慢）。每个数据点还存储一个特殊距离，表示该点属于特定簇。

##### 实现

```python
from numpy import unique
from numpy import where
from matplotlib import pyplot
from sklearn.datasets import make_classification
from sklearn.cluster import OPTICS
# initialize the data set we'll work with
training_data, _ = make_classification(
    n_samples=1000,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=4
)
# define the model
optics_model = OPTICS(eps=0.75, min_samples=10)
# assign each data point to a cluster
optics_result = optics_model.fit_predict(training_data)
# get all of the unique clusters
optics_clusters = unique(optics_clusters)
# plot OPTICS the clusters
for optics_cluster in optics_clusters:
    # get data points that fall in this cluster
    index = where(optics_result == optics_clusters)
    # make the plot
    pyplot.scatter(training_data[index, 0], training_data[index, 1])
# show the OPTICS plot
pyplot.show()
```

#### 凝聚层次聚类算法

这是最常见的层次聚类算法类型。它用于根据对象彼此之间的相似性将对象分组到簇中。

这是一种自底向上的聚类形式，其中每个数据点被分配到自己的簇中。然后这些簇被连接在一起。

在每次迭代中，相似的簇被合并，直到所有数据点都成为一个大根簇的一部分。

凝聚聚类最擅长查找小簇。最终结果看起来像一个树状图，因此您可以在算法完成时轻松可视化簇。

##### 实现

```python
from numpy import unique
from numpy import where
from matplotlib import pyplot
from sklearn.datasets import make_classification
from sklearn.cluster import AgglomerativeClustering
# initialize the data set we'll work with
training_data, _ = make_classification(
    n_samples=1000,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=4
)
# define the model
agglomerative_model = AgglomerativeClustering(n_clusters=2)
# assign each data point to a cluster
agglomerative_result = agglomerative_model.fit_predict(training_data)
# get all of the unique clusters
agglomerative_clusters = unique(agglomerative_result)
# plot the clusters
for agglomerative_cluster in agglomerative_clusters:
    # get data points that fall in this cluster
    index = where(agglomerative_result == agglomerative_clusters)
    # make the plot
    pyplot.scatter(training_data[index, 0], training_data[index, 1])
# show the Agglomerative Hierarchy plot
pyplot.show()
```

#### 其他类型的聚类算法

我们已经介绍了八大顶级聚类算法，但还有更多可用的算法。有一些非常专门调整的聚类算法可以快速准确地处理您的数据。以下是其他一些可能对您感兴趣的算法。

还有另一种层次算法，与凝聚方法相反。它从自顶向下的聚类策略开始。因此，它将从一个大的根簇开始，并从中分解出各个簇。

这被称为分裂层次聚类算法。有研究表明，这比凝聚聚类创建更准确的层次结构，但它要复杂得多。

Mini-Batch K-means 类似于 K-means，不同之处在于它使用固定大小的小随机数据块，因此可以存储在内存中。这有助于它比 K-means 运行得更快，因此它在更短的时间内收敛到解决方案。

此算法的缺点是速度提升会牺牲一些簇质量。我们将简要介绍的最后一个算法是谱聚类。此算法与我们研究过的其他算法完全不同。它通过利用图论来工作。此算法不对数据集中的簇进行任何初始猜测。它将数据点视为图中的节点，簇是基于具有连接边的节点社区来查找的。

## K-means 算法

聚类方法是一种机器学习技术，用于识别数据集中数据对象的簇。有许多不同类型的聚类方法，但 K-means 是最古老和最容易理解的方法之一。这些特性使得在 Python 中实现聚类相当简单，即使对于新手程序员和数据科学家也是如此。

### 如何在 Python 中执行 K-Means 聚类

在本节中，您将逐步了解该算法的传统版本。理解算法的细节是在 Python 中编写聚类管道的基本步骤。您在本节中学到的内容将帮助您决定 K-means 是否是解决聚类问题的正确选择。

### 理解 K-Means 算法

传统的 K-means 只需要几个步骤。第一步是随机选择 k 个质心，其中 k 等于您选择的簇数。质心是代表簇中心的数据点。

算法的主要元素通过称为期望最大化（expectation-maximization）的两步过程工作。期望步骤将每个数据点分配给其最近的质心。然后，最大化步骤计算每个簇的所有点的平均值，并设置新的质心。传统版本的算法如下所示：

![](img/image-1ec3qfye.jpg)

簇分配的质量是通过在质心收敛或匹配先前迭代的分配后计算误差平方和（SSE）来确定的。SSE 定义为每个点到其最近质心的欧几里得距离的平方和。由于这是误差的度量，因此 K-means 的目标是尝试最小化此值。

下图显示了在相同数据集上运行两次算法的前五次迭代中质心和 SSE 的更新：

![](img/image-cctsbaa4.jpg)

此图的目的是显示质心的初始化是一个重要步骤。它还强调了 SSE 作为聚类性能度量的使用。在选择簇数和初始质心之后，重复期望最大化步骤，直到质心位置收敛且不变。

随机初始化步骤导致算法是非确定性的，这意味着如果您在相同数据集上运行两次相同的算法，簇分配将会变化。研究人员通常运行整个算法的多次初始化，并选择具有最低 SSE 的初始化的簇分配。

### 在 Python 中编写您的第一个 K-Means 聚类代码

值得庆幸的是，流行的机器学习包 scikit-learn 中有一个强大的聚类实现。您将学习如何使用 scikit-learn 版本的算法编写实用的实现。

此示例中的代码需要一些流行的外部 Python 包，并假设您已使用 Anaconda 安装了 Python。有关在 Windows 上设置 Python 环境以进行机器学习的更多信息，请阅读在 Windows 上设置 Python 以进行机器学习。

否则，您可以通过安装所需的包开始：

```bash
(base) $ conda install matplotlib numpy pandas seaborn scikit-learn ipython
(base) $ conda install -c conda-forge kneed
```

代码的呈现方式使您可以按照 ipython 控制台或 Jupyter Notebook 中的步骤进行操作。单击每个代码块右上角的提示符（>>>）以查看格式化为复制粘贴的代码。您也可以通过单击下面的链接下载本文中使用的源代码：

此步骤将导入本节所有代码所需的模块：

```python
In [1]: import matplotlib.pyplot as plt
   ...: from kneed import KneeLocator
   ...: from sklearn.datasets import make_blobs
   ...: from sklearn.cluster import KMeans
   ...: from sklearn.metrics import silhouette_score
   ...: from sklearn.preprocessing import StandardScaler
```

您可以使用 `make_blobs()` 生成上面 GIF 中的数据，这是 scikit-learn 中用于生成合成簇的便捷函数。`make_blobs()` 使用以下参数：

- `n_samples` 是要生成的总样本数。
- `centers` 是要生成的中心数。
- `cluster_std` 是标准差。

`make_blobs()` 返回两个值的元组：

- 一个二维 NumPy 数组，包含每个样本的 x 和 y 值
- 一个一维 NumPy 数组，包含每个样本的簇标签

生成合成数据和标签：

```python
In [2]: features, true_labels = make_blobs(
   ...:     n_samples=200,
   ...:     centers=3,
   ...:     cluster_std=2.75,
   ...:     random_state=42
   ...: )
```

像 K-means 这样的非确定性机器学习算法很难重现。`random_state` 参数设置为整数值，以便您可以遵循本章中介绍的数据。在实践中，最好将 `random_state` 保留为默认值 None。

以下是 `make_blobs()` 返回的每个变量的前五个元素：

```python
In [3]: features[:5]
Out[3]:
array([[ 9.77075874,  3.27621022],
       [-9.71349666, 11.27451802],
       [-6.91330582, -9.34755911],
       [-10.86185913, -10.75063497],
       [ -8.50038027,  -4.54370383]])

In [4]: true_labels[:5]
Out[4]: array([1, 0, 2, 2, 2])
```

数据集通常包含以不同单位测量的数值特征，例如身高（以英寸为单位）和体重（以磅为单位）。机器学习算法会认为体重比身高更重要，仅仅是因为体重的值更大，并且人与人之间的变异性更高。

机器学习算法需要在公平的环境中考虑所有特征。这意味着所有特征的值必须转换为相同的尺度。

将数值特征转换为使用相同尺度的过程称为特征缩放。它是大多数基于距离的机器学习算法的重要数据预处理步骤，因为它可能对算法的性能产生重大影响。

有几种实现特征缩放的方法。确定哪种技术适合您的数据集的好方法是阅读 scikit-learn 的预处理文档。

在此示例中，您将使用 `StandardScaler` 类。此类实现了一种称为标准化的特征缩放类型。标准化缩放或移动数据集中每个数值特征的值，使特征的均值为 0，标准差为 1：

```python
In [5]: scaler = StandardScaler()
   ...: scaled_features = scaler.fit_transform(features)
```

查看 `scaled_features` 中的值是如何缩放的：

```python
In [6]: scaled_features[:5]
Out[6]:
array([[ 2.13082109,  0.25604351],
       [-1.52698523,  1.41036744],
       [-1.00130152, -1.56583175],
       [-1.74256891, -1.76832509],
       [-1.29924521, -0.87253446]])
```

现在数据已准备好进行聚类。scikit-learn 中的 `KMeans` 估计器类是您在将估计器拟合到数据之前设置算法参数的地方。scikit-learn 实现是灵活的，提供了几个可以调整的参数。

以下是此示例中使用的参数：

- `init` 控制初始化技术。该算法的标准版本通过将 init 设置为“random”来实现。将其设置为“k-means++”采用一种高级技巧来加速收敛，您稍后将使用它。
- `n_clusters` 设置聚类步骤的 k。这是 K-means 最重要的参数。
- `n_init` 设置要执行的初始化次数。这很重要，因为两次运行可能收敛到不同的簇分配。scikit-learn 算法的默认行为是执行十次运行并返回具有最低 SSE 的结果。
- `max_iter` 设置算法每次初始化的最大迭代次数。

使用以下参数实例化 `KMeans` 类：

```python
In [7]: kmeans = KMeans(
   ...:     init="random",
   ...:     n_clusters=3,
   ...:     n_init=10,
   ...:     max_iter=300,
   ...:     random_state=42
   ...: )
```

参数名称与本章前面描述算法时使用的语言相匹配。现在类已准备好，下一步是将其拟合到 `scaled_features` 中的数据。这将在您的数据上执行十次算法运行，每次运行最多 300 次迭代：

```python
In [8]: kmeans.fit(scaled_features)
Out[8]:
KMeans(init='random', n_clusters=3, random_state=42)
```

调用 `.fit()` 后，具有最低 SSE 的初始化运行的统计信息可作为 `kmeans` 的属性使用：

```python
In [9]: # The lowest SSE value
   ...: kmeans.inertia_
Out[9]: 74.57960106819854

In [10]: # Final locations of the centroid
   ...: kmeans.cluster_centers_
Out[10]:
array([[ 1.19539276,  0.13158148],
       [-0.25813925,  1.05589975],
       [-0.91941183, -1.18551732]])

In [11]: # The number of iterations required to converge
   ...: kmeans.n_iter_
Out[11]: 6
```

最后，簇分配存储在 `kmeans.labels_` 中的一维 NumPy 数组中。以下是前五个预测标签：

```python
In [12]: kmeans.labels_[:5]
Out[12]: array([0, 1, 2, 2, 2], dtype=int32)
```

请注意，前两个数据对象的簇标签顺序被翻转了。在 `true_labels` 中的顺序是[1, 0]，但在 `kmeans.labels_` 中是[0, 1]，即使这些数据对象在 `kmeans.lables_` 中仍然是其原始簇的成员。

这种行为是正常的，因为簇标签的顺序取决于初始化。第一次运行中的簇 0 可能在第二次运行中标记为簇 1，反之亦然。这不会影响聚类评估指标。

### 选择适当的簇数

在本节中，您将了解两种常用于评估适当簇数的方法：

- 肘部法则
- 轮廓系数

这些通常用作互补评估技术，而不是一种优于另一种。要执行肘部法则，请运行几个递增的 k，每次迭代，并记录 SSE：

```python
In [13]: kmeans_kwargs = {
   ...:     "init": "random",
   ...:     "n_init": 10,
   ...:     "max_iter": 300,
   ...:     "random_state": 42,
   ...: }
   ...:
   ...: # A list holds the SSE values for each k
   ...: sse = []
   ...: for k in range(1, 11):
   ...:     kmeans = KMeans(n_clusters=k, **kmeans_kwargs)
   ...:     kmeans.fit(scaled_features)
   ...:     sse.append(kmeans.inertia_)
```

前面的代码块使用了 Python 的字典解包运算符（**）。要了解有关此强大 Python 运算符的更多信息，请查看如何在 Python 中遍历字典。

当您将 SSE 绘制为簇数的函数时，请注意 SSE 随着 k 的增加而继续减少。随着添加更多的质心，每个点到其最近质心的距离将减少。

有一个甜蜜点，SSE 曲线开始弯曲，称为肘部点。该点的 x 值被认为是误差和簇数之间的合理权衡。在此示例中，肘部位于 x=3：

```python
In [14]: plt.style.use("fivethirtyeight")
   ...: plt.plot(range(1, 11), sse)
   ...: plt.xticks(range(1, 11))
   ...: plt.xlabel("Number of Clusters")
   ...: plt.ylabel("SSE")
   ...: plt.show()
```

上面的代码生成以下图表：

![](img/image-92qminrt.jpg)

确定 SSE 曲线中的肘部点并不总是直截了当的。如果您在选择曲线的肘部点时遇到困难，那么您可以使用 Python 包 `kneed` 以编程方式识别肘部点：

```python
In [15]: kl = KneeLocator(
   ...:     range(1, 11), sse, curve="convex", direction="decreasing"
   ...: )

In [16]: kl.elbow
Out[16]: 3
```

轮廓系数是簇内聚度和分离度的度量。它根据两个因素量化数据点与其分配的簇的匹配程度：

- 数据点与簇中其他点的接近程度
- 数据点与其他簇中点的距离

轮廓系数值范围在-1 和 1 之间。较大的数字表示样本比其他簇更接近其簇。

在 scikit-learn 的轮廓系数实现中，所有样本的平均轮廓系数被总结为一个分数。`silhouette score()` 函数需要至少两个簇，否则将引发异常。

再次循环 k 的值。这次，不是计算 SSE，而是计算轮廓系数：

```python
In [17]: # A list holds the silhouette coefficients for each k
   ...: silhouette_coefficients = []
   ...:
   ...: # Notice you start at 2 clusters for silhouette coefficient
   ...: for k in range(2, 11):
   ...:     kmeans = KMeans(n_clusters=k, **kmeans_kwargs)
   ...:     kmeans.fit(scaled_features)
   ...:     score = silhouette_score(scaled_features, kmeans.labels_)
   ...:     silhouette_coefficients.append(score)
```

绘制每个 k 的平均轮廓分数显示，k 的最佳选择是 3，因为它具有最大分数：

```python
In [18]: plt.style.use("fivethirtyeight")
   ...: plt.plot(range(2, 11), silhouette_coefficients)
   ...: plt.xticks(range(2, 11))
   ...: plt.xlabel("Number of Clusters")
   ...: plt.ylabel("Silhouette Coefficient")
   ...: plt.show()
```

上面的代码生成以下图表：

![](img/image-m4zzxww6.jpg)

最终，您对使用簇数的决定应由领域知识和聚类评估指标的组合来指导。

### 使用高级技术评估聚类性能

肘部法则和轮廓系数在不使用真实标签的情况下评估聚类性能。真实标签根据人类或现有算法的分配将数据点分类为组。这些类型的指标尽力建议正确的簇数，但在没有上下文的情况下使用时可能会产生误导。

当与基于密度的方法在非球形簇上进行比较时，肘部法则和轮廓系数的结果很少与人类直觉匹配。这种情况突出了为什么需要高级聚类评估技术。要可视化示例，请导入这些附加模块：

```python
In [19]: from sklearn.cluster import DBSCAN
   ...: from sklearn.datasets import make_moons
   ...: from sklearn.metrics import adjusted_rand_score
```

这次，使用 `make_moons()` 生成新月形状的合成数据：

```python
In [20]: features, true_labels = make_moons(
   ...:     n_samples=250, noise=0.05, random_state=42
   ...: )
   ...: scaled_features = scaler.fit_transform(features)
```

将 K-means 和 DBSCAN 算法都拟合到新数据，并通过使用 Matplotlib 绘制簇分配来直观评估性能：

```python
In [21]: # Instantiate k-means and dbscan algorithms
   ...: kmeans = KMeans(n_clusters=2)
   ...: dbscan = DBSCAN(eps=0.3)
   ...:
   ...: # Fit the algorithms to the features
   ...: kmeans.fit(scaled_features)
   ...: dbscan.fit(scaled_features)
   ...:
   ...: # Compute the silhouette scores for each algorithm
   ...: kmeans_silhouette = silhouette_score(
   ...:     scaled_features, kmeans.labels_
   ...: ).round(2)
   ...: dbscan_silhouette = silhouette_score(
   ...:     scaled_features, dbscan.labels_
   ...: ).round (2)
```

打印两种算法的轮廓系数并进行比较。较高的轮廓系数表示更好的簇，在这种情况下具有误导性：

```python
In [22]: kmeans_silhouette
Out[22]: 0.5

In [23]: dbscan_silhouette
Out[23]: 0.38
```

K-means 算法的轮廓系数更高。DBSCAN 算法似乎根据数据的形状找到了更自然的簇：

![](img/image-zid70xe6.jpg)

这表明您需要一种更好的方法来比较这两种聚类算法的性能。

使用 ARI 作为性能指标比较 DBSCAN 和 K-means 的聚类结果：

```python
In [25]: ari_kmeans = adjusted_rand_score(true_labels, kmeans.labels_)
   ...: ari_dbscan = adjusted_rand_score(true_labels, dbscan.labels_)

In [26]: round(ari_kmeans, 2)
Out[26]: 0.47

In [27]: round(ari_dbscan, 2)
Out[27]: 1.0
```

ARI 输出值范围在-1 和 1 之间。接近 0.0 的分数表示随机分配，接近 1 的分数表示完美标记的簇。

根据上面的输出，您可以看到轮廓系数具有误导性。ARI 显示 DBSCAN 是合成新月示例的最佳选择，与 K-means 相比。

### 如何在 Python 中构建 K-Means 聚类管道

现在您对 Python 中的聚类有了基本的了解，是时候在真实数据集上执行聚类了。这些数据包含由癌症基因组图谱（TCGA）泛癌分析项目研究人员撰写的论文中的基因表达值。

有 881 个样本（行），代表五种不同的癌症亚型。每个样本有 20,531 个基因（列）的基因表达值。该数据集可从 UC Irvine 机器学习存储库获取，但您可以使用下面的 Python 代码以编程方式获取数据。

在本节中，您将构建一个强大的聚类管道。由于您将对原始输入数据执行多次转换，因此您的管道还将作为实用的聚类框架。

#### 构建 K-Means 聚类管道

假设您想从一个全新的命名空间开始，导入构建和评估管道所需的所有模块，包括 pandas 和 seaborn 用于更高级的可视化：

```python
In [1]: import tarfile
   ...: import urllib
   ...:
   ...: import numpy as np
   ...: import matplotlib.pyplot as plt
   ...: import pandas as pd
   ...: import seaborn as sns
   ...:
   ...: from sklearn.cluster import KMeans
   ...: from sklearn.decomposition import PCA
   ...: from sklearn.metrics import silhouette_score, adjusted_rand_score
   ...: from sklearn.pipeline import Pipeline
   ...: from sklearn.preprocessing import LabelEncoder, MinMaxScaler
```

从 UCI 下载并提取 TCGA 数据集：

```python
In [2]: uci_tcga_url = "https://archive.ics.uci.edu/ml/machine-learning-databases/00401/"
   ...: archive_name = "TCGA-PANCAN-HiSeq-801x20531.tar.gz"
   ...: # Build the url
   ...: full_download_url = urllib.parse.urljoin(uci_tcga_url, archive_name)
   ...:
   ...: # Download the file
   ...: r = urllib.request.urlretrieve (full_download_url, archive_name)
   ...: # Extract the data from the archive
   ...: tar = tarfile.open(archive_name, "r:gz")
   ...: tar.extractall()
   ...: tar.close()
```

下载和提取完成后，您应该有一个如下所示的目录：

```text
TCGA-PANCAN-HiSeq-801x20531/
│
├── data.csv
└── labels.csv
```

scikit-learn 中的 `KMeans` 类需要一个 NumPy 数组作为参数。NumPy 包有一个辅助函数，可以将数据从文本文件加载到内存中作为 NumPy 数组：

```python
In [3]: datafile = "TCGA-PANCAN-HiSeq-801x20531/data.csv"
   ...: labels_file = "TCGA-PANCAN-HiSeq-801x20531/labels.csv"
   ...:
   ...: data = np.genfromtxt(
   ...:     datafile,
   ...:     delimiter=",",
   ...:     usecols=range(1, 20532),
   ...:     skip_header=1
   ...: )
   ...:
   ...: true_label_names = np.genfromtxt(
   ...:     labels_file,
   ...:     delimiter=",",
   ...:     usecols=(1,),
   ...:     skip_header=1,
   ...:     dtype="str"
   ...: )
```

查看前五个样本的数据的前三列以及前五个样本的标签：

```python
In [4]: data[:5, :3]
Out[4]:
array([[0.    , 2.01720929, 3.26552691],
       [0.    , 0.59273209, 1.58842082],
       [0.    , 3.51175898, 4.32719872],
       [0.    , 3.66361787, 4.50764878],
       [0.    , 2.65574107, 2.82154696]])

In [5]: true_label_names[:5]
Out[5]: array(['PRAD', 'LUAD', 'PRAD', 'PRAD', 'BRCA'], dtype='
```

`data` 变量包含来自 20,531 个基因的所有基因表达值。`true_label_names` 是 881 个样本中每个样本的癌症类型。`data` 中的第一条记录对应于 `true_labels` 中的第一个标签。

标签是包含癌症类型缩写的字符串：

- BRCA：乳腺浸润性癌
- COAD：结肠腺癌
- KIRC：肾透明细胞癌
- LUAD：肺腺癌
- PRAD：前列腺腺癌

要在评估方法中使用这些标签，您首先需要使用 `LabelEncoder` 将缩写转换为整数：

```python
In [6]: label_encoder = LabelEncoder()

In [7]: true_labels = label_encoder.fit_transform(true_label_names)

In [8]: true_labels[:5]
Out[8]: array([4, 3, 4, 4, 0])
```

由于 `label_encoder` 已拟合到数据，您可以使用 `.classes_` 查看表示的唯一类。将数组的长度存储到变量 `n_clusters` 以供以后使用：

```python
In [9]: label_encoder.classes_
Out[9]: array(['BRCA', 'COAD', 'KIRC', 'LUAD', 'PRAD'], dtype='

In [10]: n_clusters = len(label_encoder.classes_)
```

在实际的机器学习管道中，数据在输入聚类算法之前通常会经历多次转换序列。您在本章前面了解了其中一个转换步骤（特征缩放）的重要性。同样重要的数据转换技术是降维，它通过移除或组合特征来减少数据集中的特征数量。

降维技术有助于解决机器学习算法中称为维度灾难的问题。简而言之，随着特征数量的增加，特征空间变得稀疏。这种稀疏性使得算法难以在高维空间中找到彼此接近的数据对象。由于基因表达数据集有超过 20,000 个特征，它符合降维的绝佳候选条件。

主成分分析（PCA）是众多降维技术之一。PCA 通过将输入数据投影到称为成分的较低维度来转换输入数据。成分通过输入数据特征的线性组合捕获输入数据的可变性。

注意：PCA 的完整描述超出了本章的范围，但您可以在 scikit-learn 用户指南中了解更多信息。

下一个代码块向您介绍 scikit-learn 管道的概念。scikit-learn `Pipeline` 类是机器学习管道抽象概念的具体实现。

您的基因表达数据不是 `KMeans` 类的最佳格式，因此您需要构建一个预处理管道。该管道将实现 `StandardScaler` 类的替代方案，称为 `MinMaxScaler`，用于特征缩放。当您不假设所有特征的形状遵循正态分布时，可以使用 `MinMaxScaler`。

预处理管道中的下一步将实现 `PCA` 类以执行降维：

```python
In [11]: preprocessor = Pipeline(
   ...:     [
   ...:         ("scaler", MinMaxScaler()),
   ...:         ("pca", PCA(n_components=2, random_state=42)),
   ...:     ]
   ...: )
```

现在您已经构建了一个处理数据的管道，您将构建一个单独的管道来执行聚类。您将覆盖 `KMeans` 类的以下默认参数：

- `init`：您将使用“k-means++”而不是“random”，以确保质心初始化时具有一定的距离。在大多数情况下，这将比“random”有所改进。
- `n_init`：您将增加初始化次数以确保找到稳定的解决方案。
- `max_iter`：您将增加每次初始化的迭代次数以确保 K-means 收敛。

使用 `KMeans` 构造函数中的用户定义参数构建聚类管道：

```python
In [12]: clusterer = Pipeline(
   ...:     [
   ...:         (
   ...:             "kmeans",
   ...:             KMeans(
   ...:                 n_clusters=n_clusters,
   ...:                 init="k-means++",
   ...:                 n_init=50,
   ...:                 max_iter=500,
   ...:                 random_state=42,
   ...:             ),
   ...:         ),
   ...:     ]
   ...: )
```

`Pipeline` 类可以链接以形成更大的管道。通过将“preprocessor”和“clusterer”管道传递给 `Pipeline` 来构建端到端聚类管道：

```python
In [13]: pipe = Pipeline(
   ...:     [
   ...:         ("preprocessor", preprocessor),
   ...:         ("clusterer", clusterer)
   ...:     ]
   ...: )
```

使用 `data` 作为参数调用 `.fit()` 会在数据上执行所有管道步骤：

```python
In [14]: pipe.fit(data)
Out[14]:
Pipeline(steps=[('preprocessor',
                 Pipeline(steps=[('scaler', MinMaxScaler()),
                                 ('pca',
                                  PCA(n_components=2, random_state=42))])),
                ('clusterer',
                 Pipeline(steps=[('kmeans',
                                  KMeans(max_iter=500, n_clusters=5, n_init=50,
                                         random_state=42))]))])
```

该管道执行所有必要的步骤，以在基因表达数据上执行聚类！根据您的 Python REPL，`.fit()` 可能会打印管道的摘要。管道内定义的对象可以使用其步骤名称访问。

通过计算轮廓系数来评估性能：

```python
In [15]: preprocessed_data = pipe["preprocessor"].transform(data)

In [16]: predicted_labels = pipe["clusterer"]["kmeans"].labels_

In [17]: silhouette_score(preprocessed_data, predicted_labels)
Out[17]: 0.5118775528450304
```

由于真实簇标签可用，也计算 ARI：

```python
In [18]: adjusted_rand_score(true_labels, predicted_labels)
Out[18]: 0.722276752060253
```

如前所述，每个聚类性能指标的范围从-1 到 1。轮廓系数为 0 表示簇显著重叠，轮廓系数为 1 表示簇分离良好。ARI 分数为 0 表示簇标签是随机分配的，ARI 分数为 1 表示真实标签和预测标签形成相同的簇。

由于您在聚类管道的 PCA 步骤中指定了 `n_components=2`，您也可以在真实标签和预测标签的上下文中可视化数据。使用 pandas DataFrame 和 seaborn 绘图库绘制结果：

```python
In [19]: pcadf = pd.DataFrame(
   ...:     pipe["preprocessor"].transform(data),
   ...:     columns=["component_1", "component_2"],
   ...: )
   ...:
   ...: pcadf["predicted_cluster"] = pipe["clusterer"]["kmeans"].labels_
   ...: pcadf["true_label"] = label_encoder.inverse_transform(true_labels)

In [20]: plt.style.use("fivethirtyeight")
   ...: plt.figure(figsize=(8, 8))
   ...:
   ...: scat = sns.scatterplot(
   ...:     "component_1",
   ...:     "component_2",
   ...:     s=50,
   ...:     data=pcadf,
   ...:     hue="predicted_cluster",
   ...:     style="true_label",
   ...:     palette="Set2",
   ...: )
   ...:
   ...: scat.set_title(
   ...:     "Clustering results from TCGA Pan-Cancer\nGene Expression Data"
   ...: )
   ...: plt.legend(bbox_to_anchor=(1.05, 1), loc=2, borderaxespad=0.0)
   ...:
   ...: plt.show()
```

图表如下所示：

![](img/image-zld9ooot.jpg)

簇的可视化表示证实了两个聚类评估指标的结果。您的管道性能相当好。簇仅略微重叠，并且簇分配比随机好得多。

#### 调整 K-Means 聚类管道

您的第一个聚类管道表现良好，但仍有改进的空间。这就是为什么您费尽心思构建管道：您可以调整参数以获得最理想的聚类结果。

参数调整的过程包括顺序改变算法参数的输入值之一并记录结果。在参数调整过程结束时，您将获得一组性能分数，每个给定参数的新值一个。参数调整是从聚类管道中最大化性能的强大方法。

通过将 PCA 参数 `n_components=2` 设置为 2，您将所有特征压缩成两个成分或维度。这个值对于在二维图上进行可视化很方便。但仅使用两个成分意味着 PCA 步骤不会捕获输入数据的所有解释方差。

解释方差衡量 PCA 转换后的数据与实际输入数据之间的差异。`n_components` 和解释方差之间的关系可以在图中可视化，以向您显示在 PCA 中需要多少个成分才能捕获输入数据中一定百分比的方差。您还可以使用聚类性能指标来评估需要多少个成分才能获得令人满意的聚类结果。

在此示例中，您将使用聚类性能指标来确定 PCA 步骤中适当数量的成分。`Pipeline` 类在此情况下非常强大。它允许您使用 for 循环执行基本参数调整。

迭代 `n_components` 的范围并记录每次迭代的评估指标：

```python
In [21]: # Empty lists to hold evaluation metrics
   ...: silhouette_scores = []
   ...: ari_scores = []
   ...: for n in range(2, 11):
   ...:     # This set the number of components for pca,
   ...:     # but leaves other steps unchanged
   ...:     pipe["preprocessor"]["pca"].n_components = n
   ...:     pipe.fit(data)
   ...:
   ...:     silhouette_coef = silhouette_score(
   ...:         pipe["preprocessor"].transform(data),
   ...:         pipe["clusterer"]["kmeans"].labels_,
   ...:     )
   ...:     ari = adjusted_rand_score(
   ...:         true_labels,
   ...:         pipe["clusterer"]["kmeans"].labels_,
   ...:     )
   ...:
   ...:     # Add metrics to their lists
   ...:     silhouette_scores.append(silhouette_coef)
   ...:     ari_scores.append(ari)
```

将评估指标绘制为 `n_components` 的函数，以可视化添加成分与聚类结果性能之间的关系：

```python
In [22]: plt.style.use("fivethirtyeight")
   ...: plt.figure(figsize=(6, 6))
   ...: plt.plot(
   ...:     range(2, 11),
   ...:     silhouette_scores,
   ...:     c="#008fd5",
   ...:     label="Silhouette Coefficient",
   ...: )
   ...: plt.plot(range(2, 11), ari_scores, c="#fc4f30", label="ARI")
   ...:
   ...: plt.xlabel("n_components")
   ...: plt.legend()
   ...: plt.title("Clustering Performance as a Function of n_components")
   ...: plt.tight_layout()
   ...: plt.show()
```

上面的代码生成一个图表，显示性能指标作为 `n_components` 的函数：

![](img/image-sd7uqanl.jpg)

从这个图中可以得出两个要点：

- 轮廓系数线性下降。轮廓系数取决于点之间的距离，因此随着维度数量的增加，稀疏性增加。
- 随着添加成分，ARI 显著改善。它似乎在 `n_components=7` 之后开始逐渐减少，因此这将是用于呈现此管道最佳聚类结果的值。

像大多数机器学习决策一样，您必须在优化聚类评估指标和聚类任务的目标之间取得平衡。在簇标签可用的情况下，如本章中使用的癌症数据集，ARI 是一个合理的选择。ARI 量化了您的管道能够重新分配簇标签的准确性。

另一方面，轮廓系数是探索性聚类的好选择，因为它有助于识别子簇。这些子簇值得进一步研究，从而带来新的重要见解。

## 均值漂移算法

在本章中，我们将从头开始构建自己的均值漂移算法。我将在原始数据中添加一个簇/组。您可以随意添加新数据或保持原样。

```python
import matplotlib.pyplot as plt
from matplotlib import style
style.use('ggplot')
import numpy as np
X = np.array([[1, 2],
              [1.5, 1.8],
              [5, 8 ],
              [8, 8],
              [1, 0.6],
              [9,11],
              [8,2],
              [10,2],
              [9,3],])
plt.scatter(X[:,0], X[:,1], s=150)
plt.show()
colors = 10*["g","r","c","b","k"]
```

如果运行，代码生成：

![](img/image-4akpqpxq.png)

就像在 K Means 部分一样，这创建了明显的组。使用 K Means，我们甚至告诉机器我们想要‘k’个簇（2）。使用均值漂移，我们期望机器自己弄清楚，对于我们来说，我们期望上面的代码有三个组。

我们将开始我们的均值漂移类：

```python
class Mean_Shift:
    def __init__(self, radius=4):
        self.radius = radius
```

我们将从半径 4 开始，因为我们可以估计我们的数据集半径为 4 是有意义的。这就是我们在初始化方法中现在需要的全部。继续 fit 方法：

```python
    def fit(self, data):
        centroids = {}
        for i in range(len(data)):
            centroids[i] = data[i]
```

在这里，我们从创建起始质心开始。回想一下均值漂移的方法是：

1. 使所有数据点成为质心
2. 取质心半径内所有特征集的平均值，将此平均值设置为新质心。
3. 重复步骤 2 直到收敛。

到目前为止，我们已经完成了步骤 1。现在我们需要重复步骤 2 直到收敛！

```python
        while True:
            new_centroids = []
            for i in centroids:
                in_bandwidth = []
                centroid = centroids[i]
                for featureset in data:
                    if np.linalg.norm(featureset-centroid) < self.radius:
                        in_bandwidth.append(featureset)
                new_centroid = np.average(in_bandwidth,axis=0)
                new_centroids.append(tuple(new_centroid))
            uniques = sorted(list(set(new_centroids)))
```

在这里，我们开始迭代每个质心，并查找范围内的所有特征集。从那里，我们取平均值，并将该平均值设置为“新质心”。最后，我们创建一个 uniques 变量，它跟踪所有已知质心的排序列表。我们在这里使用 set，因为可能有重复项，而重复的质心实际上只是同一个质心。

结束 fit 方法：

```python
            prev_centroids = dict(centroids)
            centroids = {}
            for i in range(len(uniques)):
                centroids[i] = np.array(uniques[i])
            optimized = True
            for i in centroids:
                if not np.array_equal(centroids[i], prev_centroids[i]):
                    optimized = False
                if not optimized:
                    break
            if optimized:
                break
        self.centroids = centroids
```

在这里，我们记录之前的质心，然后开始通过将它们设置为 uniques 来重置“当前”或“新”质心。最后，我们比较之前的质心和新的质心，并测量移动。如果任何质心已经移动，那么我们不满意我们已经完全收敛和优化，我们希望继续运行另一个周期。如果我们优化了，很好，我们中断，然后最后将 centroids 属性设置为我们得出的最终质心。

我们现在可以结束第一部分和类，添加以下内容：

```python
clf = Mean_Shift()
clf.fit(X)
centroids = clf.centroids
plt.scatter(X[:,0], X[:,1], s=150)
for c in centroids:
    plt.scatter(centroids[c][0], centroids[c][1], color='k', marker='*', s=150)
plt.show()
```

![](img/image-4hmd6mri.png)

到目前为止的完整代码：

```python
import matplotlib.pyplot as plt
from matplotlib import style
style.use('ggplot')
import numpy as np
X = np.array([[1, 2],
              [1.5, 1.8],
              [5, 8 ],
              [8, 8],
              [1, 0.6],
              [9,11],
              [8,2],
              [10,2],
              [9,3],])
##plt.scatter(X[:,0], X[:,1], s=150)
##plt.show()
colors = 10*["g","r","c","b","k"]
class Mean_Shift:
    def __init__(self, radius=4):
        self.radius = radius
    def fit(self, data):
        centroids = {}
        for i in range(len(data)):
            centroids[i] = data[i]
        while True:
            new_centroids = []
            for i in centroids:
                in_bandwidth = []
                centroid = centroids[i]
                for featureset in data:
                    if np.linalg.norm(featureset-centroid) < self.radius:
                        in_bandwidth.append(featureset)
                new_centroid = np.average(in_bandwidth,axis=0)
                new_centroids.append(tuple(new_centroid))
            uniques = sorted(list(set(new_centroids)))
            prev_centroids = dict(centroids)
            centroids = {}
            for i in range(len(uniques)):
                centroids[i] = np.array(uniques[i])
            optimized = True
            for i in centroids:
                if not np.array_equal(centroids[i], prev_centroids[i]):
                    optimized = False
                if not optimized:
                    break
            if optimized:
                break
        self.centroids = centroids
clf = Mean_Shift()
clf.fit(X)
centroids = clf.centroids
plt.scatter(X[:,0], X[:,1], s=150)
for c in centroids:
    plt.scatter(centroids[c][0], centroids[c][1], color='k', marker='*', s=150)
plt.show()
```

此时，我们已经得到了所需的质心，并且我们感到非常聪明。从这里开始，我们需要做的就是计算欧几里得距离，我们就有了簇和分类！从那里预测很容易！只有一个问题：半径

我们基本上硬编码了半径。我通过查看数据集并决定 4 是一个不错的数字来做到这一点。它根本不是动态的。想象一下，如果我们有 50 个维度？它不会那么简单。机器能否查看数据集并提出一些合理的东西？

到目前为止我们的代码：

```python
import matplotlib.pyplot as plt
from matplotlib import style
style.use('ggplot')
import numpy as np
X = np.array([[1, 2],
              [1.5, 1.8],
              [5, 8 ],
              [8, 8],
              [1, 0.6],
              [9,11],
              [8,2],
              [10,2],
              [9,3],])
##plt.scatter(X[:,0], X[:,1], s=150)
##plt.show()
colors = 10*["g","r","c","b","k"]
class Mean_Shift:
    def __init__(self, radius=4):
        self.radius = radius
    def fit(self, data):
        centroids = {}
        for i in range(len(data)):
            centroids[i] = data[i]
        while True:
            new_centroids = []
            for i in centroids:
                in_bandwidth = []
                centroid = centroids[i]
                for featureset in data:
                    if np.linalg.norm(featureset-centroid) < self.radius:
                        in_bandwidth.append(featureset)
                new_centroid = np.average(in_bandwidth,axis=0)
                new_centroids.append(tuple(new_centroid))
            uniques = sorted(list(set(new_centroids)))
            prev_centroids = dict(centroids)
            centroids = {}
            for i in range(len(uniques)):
                centroids[i] = np.array(uniques[i])
            optimized = True
            for i in centroids:
                if not np.array_equal(centroids[i], prev_centroids[i]):
                    optimized = False
            if optimized:
                break
        self.centroids = centroids
clf = Mean_Shift()
clf.fit(X)
centroids = clf.centroids
plt.scatter(X[:,0], X[:,1], s=150)
for c in centroids:
    plt.scatter(centroids[c][0], centroids[c][1], color='k', marker='*', s=150)
plt.show()
```

代码有效，但我们决定硬编码的半径很弱。我们想要更好的东西！首先，我将开始修改我们的 `__init___` 方法：

```python
    def __init__(self, radius=None, radius_norm_step = 100):
        self.radius = radius
        self.radius_norm_step = radius_norm_step
```

这里的计划是创建一个巨大的半径，但使该半径按步骤进行，如带宽或一堆不同长度的半径，我们称之为步骤。如果特征集在最近的半径内，它将比远得多的特征集具有更高的“权重”。唯一的问题是这些步骤应该是什么！现在，开始我们的 fit 方法：

```python
    def fit(self, data):
        if self.radius == None:
            all_data_centroid = np.average(data, axis=0)
            all_data_norm = np.linalg.norm(all_data_centroid)
            self.radius = all_data_norm / self.radius_norm_step
        centroids = {}
        for i in range(len(data)):
            centroids[i] = data[i]
```

在这里，如果用户没有硬编码半径，那么我们将找到所有数据的“中心”。然后，我们将取该数据的范数，然后我们说每个半径 self.radius 基本上是完整的数据长度，除以我们想要的步骤数。从这里开始，质心定义与上面代码中的相同。现在我们开始优化 while 循环：

```python
        weights = [i for i in range(self.radius_norm_step)][::-1]
        while True:
            new_centroids = []
            for i in centroids:
                in_bandwidth = []
                centroid = centroids[i]
                for featureset in data:
                    #if np.linalg.norm(featureset-centroid) < self.radius:
                    #    in_bandwidth.append(featureset)
                    distance = np.linalg.norm(featureset-centroid)
                    if distance == 0:
                        distance = 0.00000000001
                    weight_index = int(distance/self.radius)
                    if weight_index > self.radius_norm_step-1:
                        weight_index = self.radius_norm_step-1
                    to_add = (weights[weight_index]**2)*[featureset]
                    in_bandwidth +=to_add
                new_centroid = np.average(in_bandwidth,axis=0)
                new_centroids.append(tuple(new_centroid))
            uniques = sorted(list(set(new_centroids)))
```

注意权重的定义，以及 `for featureset in data` 中的变化。权重列表只是一个简单的列表，我们将获取特征集距离质心的“半径步数”，将这些步数作为权重列表的索引值。迭代特征时，我们计算距离，添加权重，然后将“加权”数量的质心添加到 in_bandwidth 中。完成后，我们取 in_bandwidth 的平均值，将其作为新的质心。

请注意，这种加权方法非常繁琐。我确信有更好的方法可以做到这一点。这只是我快速想到的，可以随意改进。使用这种方法，我们很可能有非常接近但不完全相同的质心。我们也想合并这些。为此，我们这样做：

```python
            to_pop = []
            for i in uniques:
                for ii in [i for i in uniques]:
                    if i == ii:
                        pass
                    elif np.linalg.norm(np.array(i)-np.array(ii)) <= self.radius:
                        #print(np.array(i), np.array(ii))
                        to_pop.append(ii)
                        break
            for i in to_pop:
                try:
                    uniques.remove(i)
                except:
                    pass
```

同样，这不是优雅的，但它会起作用。我们继续使用上一章中已有的代码：

```python
            prev_centroids = dict(centroids)
            centroids = {}
            for i in range(len(uniques)):
                centroids[i] = np.array(uniques[i])
            optimized = True
            for i in centroids:
                if not np.array_equal(centroids[i], prev_centroids[i]):
                    optimized = False
            if optimized:
                break
        self.centroids = centroids
```

然而，现在我们有点期望“fit”也对现有特征集进行分类。让我们添加它，仍然在 fit 方法中：

```python
        self.classifications = {}
        for i in range(len(self.centroids)):
            self.classifications[i] = []
        for featureset in data:
            #compare distance to either centroid
            distances = [np.linalg.norm(featureset-self.centroids[centroid]) for centroid in self.centroids]
            #print(distances)
            classification = (distances.index(min(distances)))
            # featureset that belongs to that cluster
            self.classifications[classification].append(featureset)
```

所有这些只是获取已知的特征集，计算到质心的最小距离，并将其分类为属于最近的质心。最后，我们可以使用此代码创建 predict 方法：

```python
    def predict(self,data):
        #compare distance to either centroid
        distances = [np.linalg.norm(data-self.centroids[centroid]) for centroid in self.centroids]
        classification = (distances.index(min(distances)))
        return classification
```

很好，其余的代码在最后保持不变，但我仍然会把它放在这里：

```python
clf = Mean_Shift()
clf.fit(X)
centroids = clf.centroids
print(centroids)
colors = 10*['r','g','b','c','k','y']
for classification in clf.classifications:
    color = colors[classification]
    for featureset in clf.classifications[classification]:
        plt.scatter(featureset[0],featureset[1], marker = "x", color=color, s=150, linewidths = 5, zorder = 10)
for c in centroids:
    plt.scatter(centroids[c][0],centroids[c][1], color='k', marker = "*", s=150, linewidths = 5)
plt.show()
```

![](img/image-3mncpr5q.png)

太棒了！我们可以使用 Scikit-Learn 的 `make_blobs` 对我们的聚类算法进行真正的压力测试，我们可以用它来创建特征集。

在脚本顶部，您可以这样做：

```python
from sklearn.datasets.samples_generator import make_blobs
```

然后对于我们的特征集：

```python
X, y = make_blobs(n_samples=15, centers=3, n_features=2)
```

确保删除或注释掉 X 的先前定义。

到目前为止的完整代码：

```python
import matplotlib.pyplot as plt
from matplotlib import style
import numpy as np
from sklearn.datasets.samples_generator import make_blobs
style.use('ggplot')
X, y = make_blobs(n_samples=15, centers=3, n_features=2)
##X = np.array([[1, 2],
##       [1.5, 1.8],
##       [5, 8],
##       [8, 8],
##       [1, 0.6],
##       [9, 11],
##       [8, 2],
##       [10, 2],
##       [9, 3]])
##plt.scatter(X[:, 0],X[:, 1], marker = "x", s=150, linewidths = 5, zorder = 10)
##plt.show()
'''
1. Start at every datapoint as a cluster center
2. take mean of radius around cluster, setting that as new cluster center
3. Repeat #2 until convergence.
'''
class Mean_Shift:
    def __init__(self, radius = None, radius_norm_step = 100):
        self.radius = radius
        self.radius_norm_step = radius_norm_step
    def fit(self,data):
        if self.radius == None:
            all_data_centroid = np.average(data,axis=0)
            all_data_norm = np.linalg.norm(all_data_centroid)
            self.radius = all_data_norm/self.radius_norm_step
            print(self.radius)
        centroids = {}
        for i in range(len(data)):
            centroids[i] = data[i]
        weights = [i for i in range(self.radius_norm_step)][::-1]
        while True:
            new_centroids = []
            for i in centroids:
                in_bandwidth = []
                centroid = centroids[i]
                for featureset in data:
                    distance = np.linalg.norm(featureset-centroid)
                    if distance == 0:
                        distance = 0.00000000001
                    weight_index = int(distance/self.radius)
                    if weight_index > self.radius_norm_step-1:
                        weight_index = self.radius_norm_step-1
                    to_add = (weights[weight_index]**2)*[featureset]
                    in_bandwidth +=to_add
                new_centroid = np.average(in_bandwidth,axis=0)
                new_centroids.append(tuple(new_centroid))
            uniques = sorted(list(set(new_centroids)))
            to_pop = []
            for i in uniques:
                for ii in [i for i in uniques]:
                    if i == ii:
                        pass
                    elif np.linalg.norm(np.array(i)-np.array(ii)) <= self.radius:
                        #print(np.array(i), np.array(ii))
                        to_pop.append(ii)
                        break
            for i in to_pop:
                try:
                    uniques.remove(i)
                except:
                    pass
            prev_centroids = dict(centroids)
            centroids = {}
            for i in range(len(uniques)):
                centroids[i] = np.array(uniques[i])
            optimized = True
            for i in centroids:
                if not np.array_equal(centroids[i], prev_centroids[i]):
                    optimized = False
            if optimized:
                break
        self.centroids = centroids
        self.classifications = {}
        for i in range(len(self.centroids)):
            self.classifications[i] = []
        for featureset in data:
            #compare distance to either centroid
            distances = [np.linalg.norm(featureset-self.centroids[centroid]) for centroid in self.centroids]
            #print(distances)
            classification = (distances.index(min(distances)))
            # featureset that belongs to that cluster
            self.classifications[classification].append(featureset)
    def predict(self,data):
        #compare distance to either centroid
        distances = [np.linalg.norm(data-self.centroids[centroid]) for centroid in self.centroids]
        classification = (distances.index(min(distances)))
        return classification
clf = Mean_Shift()
clf.fit(X)
centroids = clf.centroids
print(centroids)
colors = 10*['r','g','b','c','k','y']
for classification in clf.classifications:
    color = colors[classification]
    for featureset in clf.classifications[classification]:
        plt.scatter(featureset[0],featureset[1], marker = "x", color=color, s=150, linewidths = 5, zorder = 10)
for c in centroids:
    plt.scatter(centroids[c][0],centroids[c][1], color='k', marker = "*", s=150, linewidths = 5)
plt.show()
```

![](img/image-uzxguakp.png)

## 层次聚类

层次聚类是另一种学习算法，用于将具有相似特征的未标记数据点分组在一起。层次聚类算法分为以下两类：

- 凝聚层次算法：在凝聚层次算法中，每个数据点被视为单个簇，然后连续合并或聚集（自底向上方法）簇对。簇的层次结构表示为树状图或树结构。
- 分裂层次算法：另一方面，在分裂层次算法中，所有数据点被视为一个大簇，聚类过程涉及将一个大簇划分为各种小簇（自顶向下方法）。

### 执行凝聚层次聚类的步骤

我们将解释最常用和最重要的层次聚类，即凝聚层次聚类。执行相同操作的步骤如下：

1. 步骤 1：将每个数据点视为单个簇。因此，我们开始时将有 K 个簇。数据点的数量在开始时也将是 K。
2. 步骤 2：现在，在此步骤中，我们需要通过连接两个最近的数据点来形成一个大簇。这将导致总共 K-1 个簇。
3. 步骤 3：现在，要形成更多簇，我们需要连接两个最近的簇。这将导致总共 K-2 个簇。
4. 步骤 4：现在，要形成一个大簇，重复上述三个步骤，直到 K 变为 0，即没有更多数据点要连接。
5. 步骤 5：最后，在形成一个大簇后，将使用树状图根据问题将其划分为多个簇。

### 树状图在凝聚层次聚类中的作用

正如我们在最后一步中讨论的，树状图的作用在形成大簇后开始。树状图将用于根据我们的问题将簇划分为多个相关数据点的簇。可以通过以下示例理解：

#### 示例 1

为了理解，让我们从导入所需的库开始：

```python
%matplotlib inline
import matplotlib.pyplot as plt
import numpy as np
```

接下来，我们将绘制为此示例获取的数据点：

```python
X = np.array([[7,8],[12,20],[17,19],[26,15],[32,37],[87,75],[73,85], [62,80],[73,60],[87,96],])
labels = range(1, 11)
plt.figure(figsize=(10, 7))
plt.subplots_adjust(bottom=0.1)
plt.scatter(X[:,0],X[:,1], label='True Position')
for label, x, y in zip(labels, X[:, 0], X[:, 1]):
    plt.annotate(label,xy=(x, y), xytext=(-3, 3),textcoords='offset points', ha='right', va='bottom')
plt.show()
```

![](img/image-l6nst1f7.jpg)

从上图中，很容易看出我们的数据点中有两个簇，但在现实世界的数据中，可能有数千个簇。接下来，我们将使用 Scipy 库绘制数据点的树状图：

```python
from scipy.cluster.hierarchy import dendrogram, linkage
from matplotlib import pyplot as plt
linked = linkage(X, 'single')
labelList = range(1, 11)
plt.figure(figsize=(10, 7))
dendrogram(linked, orientation='top',labels=labelList, distance_sort='descending',show_leaf_counts=True)
plt.show()
```

![](img/image-th216psb.jpg)

现在，一旦形成大簇，就选择最长的垂直距离。然后如下面的图所示，通过它绘制一条垂直线。由于水平线在两点处与蓝线相交，因此簇的数量将为两个。

![](img/image-ul57absb.jpg)

接下来，我们需要导入聚类的类并调用其 `fit_predict` 方法来预测簇。我们导入 sklearn 库的 `AgglomerativeClustering` 类：

```python
from sklearn.cluster import AgglomerativeClustering
cluster = AgglomerativeClustering(n_clusters=2, affinity='euclidean', linkage='ward')
cluster.fit_predict(X)
```

接下来，使用以下代码绘制簇：

```python
plt.scatter(X[:,0],X[:,1], c=cluster.labels_, cmap='rainbow')
```

![](img/image-qo7d6q5i.jpg)

上图显示了我们数据点中的两个簇。

#### 示例 2

正如我们从上面讨论的简单示例中理解了树状图的概念，让我们转到另一个示例，我们使用层次聚类在 Pima Indian Diabetes 数据集中创建数据点的簇：

```python
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline
import numpy as np
from pandas import read_csv
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
array = data.values
X = array[:,0:8]
Y = array[:,8]
data.shape
```

```text
(768, 9)
```

```python
data.head()
```

![](img/image-4983ojfx.jpg)

```python
patient_data = data.iloc[:, 3:5].values
import scipy.cluster.hierarchy as shc
plt.figure(figsize=(10, 7))
plt.title("Patient Dendograms")
dend = shc.dendrogram(shc.linkage(data, method='ward'))
```

![](img/image-1g39v01v.jpg)

```python
from sklearn.cluster import AgglomerativeClustering
cluster = AgglomerativeClustering(n_clusters=4, affinity='euclidean', linkage='ward')
cluster.fit_predict(patient_data)
plt.figure(figsize=(10, 7))
plt.scatter(patient_data[:,0], patient_data[:,1], c=cluster.labels_, cmap='rainbow')
```

![](img/image-0ytjlgyh.jpg)

## 寻找最近邻

K-最近邻（KNN）算法是一种监督 ML 算法，可用于分类和回归预测问题。然而，它主要用于工业中的分类预测问题。以下两个属性可以很好地定义 KNN：

- 惰性学习算法：KNN 是一种惰性学习算法，因为它没有专门的训练阶段，并且在分类时使用所有数据进行训练。
- 非参数学习算法：KNN 也是一种非参数学习算法，因为它不对底层数据做任何假设。

### KNN 算法的工作原理

K-最近邻（KNN）算法使用“特征相似性”来预测新数据点的值，这意味着新数据点将根据其与训练集中点的匹配程度被分配一个值。我们可以借助以下步骤理解其工作原理：

1. 步骤 1：要实现任何算法，我们需要数据集。因此，在 KNN 的第一步中，我们必须加载训练数据和测试数据。
2. 步骤 2：接下来，我们需要选择 K 的值，即最近的数据点。K 可以是任何整数。
3. 步骤 3：对于测试数据中的每个点，执行以下操作：
    - 3.1：使用以下任何方法计算测试数据和训练数据每一行之间的距离：欧几里得、曼哈顿或汉明距离。最常用的距离计算方法是欧几里得。
    - 3.2：现在，根据距离值，按升序排序。
    - 3.3：接下来，它将从排序后的数组中选择前 K 行。
    - 现在，它将根据这些行中最频繁的类别为测试点分配一个类别。
4. 步骤结束

#### 示例

以下是理解 K 概念和 KNN 算法工作原理的示例：假设我们有一个数据集，可以绘制如下：

![](img/image-w4m42ahm.jpg)

现在，我们需要将新数据点（黑点，在点 60,60 处）分类为蓝色或红色类别。我们假设 K = 3，即它将找到三个最近的数据点。如下图所示：

![](img/image-fx9mjkwe.jpg)

我们可以在上图中看到黑点数据点的三个最近邻居。在这三个中，有两个属于红色类别，因此黑点也将被分配到红色类别。

### 在 Python 中实现

我们知道 K-最近邻（KNN）算法可用于分类和回归。以下是 Python 中将 KNN 用作分类器和回归器的方法：

#### KNN 作为分类器

首先，从导入必要的 python 包开始：

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

接下来，从其网页链接下载鸢尾花数据集，如下所示：

```python
path = "https://archive.ics.uci.edu/ml/machine-learning-databases/iris/iris.data"
```

接下来，我们需要为数据集分配列名，如下所示：

```python
headernames = ['sepal-length','sepal-width', 'petal-length', 'petal-width', 'Class']
```

现在，我们需要将数据集读取到 pandas dataframe 中，如下所示：

```python
dataset = pd.read_csv(path, names=headernames)
dataset.head()
```

![](img/image-phkhtjh7.jpg)

数据预处理将借助以下脚本行完成：

```python
X = dataset.iloc[:, :-1].values
y = dataset.iloc[:, 4].values
```

接下来，我们将数据分为训练和测试拆分。以下代码将数据集拆分为 60%的训练数据和 40%的测试数据：

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.40)
```

接下来，数据缩放将如下进行：

```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
scaler.fit(X_train)
X_train = scaler.transform(X_train)
X_test = scaler.transform(X_test)
```

接下来，使用 sklearn 的 `KNeighborsClassifier` 类训练模型，如下所示：

```python
from sklearn.neighbors import KNeighborsClassifier
classifier = KNeighborsClassifier(n_neighbors=8)
classifier.fit(X_train, y_train)
```

最后，我们需要进行预测。可以使用以下脚本完成：

```python
y_pred = classifier.predict(X_test)
```

接下来，打印结果，如下所示：

```python
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score
result = confusion_matrix(y_test, y_pred)
print("Confusion Matrix:")
print(result)
result1 = classification_report(y_test, y_pred)
print("Classification Report:",)
print (result1)
result2 = accuracy_score(y_test,y_pred)
print("Accuracy:",result2)
```

##### 输出

![](img/image-kogjgmv2.jpg)
![](img/image-j0vt57zc.jpg)

#### KNN 作为回归器

首先，从导入必要的 Python 包开始：

```python
import numpy as np
import pandas as pd
```

接下来，从其网页链接下载鸢尾花数据集，如下所示：

```python
path = "https://archive.ics.uci.edu/ml/machine-learning-databases/iris/iris.data"
```

接下来，我们需要为数据集分配列名，如下所示：

```python
headernames = ['sepal-length','sepal-width', 'petal-length', 'petal-width', 'Class']
```

现在，我们需要将数据集读取到 pandas dataframe 中，如下所示：

```python
data = pd.read_csv(url, names=headernames)
array = data.values
X = array[:,:2]
Y = array[:,2]
data.shape
```

```text
output:(150, 5)
```

接下来，从 sklearn 导入 `KNeighborsRegressor` 以拟合模型：

```python
from sklearn.neighbors import KNeighborsRegressor
knnr= KNeighborsRegressor(n_neighbors=10)
knnr.fit(X, y)
```

最后，我们可以找到 MSE，如下所示：

```python
print ("The MSE is:",format(np.power(y-knnr.predict(X),2).mean()))
```

##### 输出

```text
The MSE is: 0.12226666666666669
```

### KNN 的优缺点

#### 优点

- 它是非常简单易懂和解释的算法。
- 它对于非线性数据非常有用，因为此算法中没有关于数据的假设。
- 它是一种通用算法，因为我们可以将其用于分类和回归。
- 它具有相对较高的准确性，但比 KNN 有更好的监督学习模型。

#### 缺点

- 它在计算上有点昂贵，因为它存储所有训练数据。
- 与其他监督学习算法相比，需要高内存存储。
- 在 N 很大的情况下，预测很慢。
- 它对数据的尺度以及不相关的特征非常敏感。

### KNN 的应用

以下是 KNN 可以成功应用的一些领域：

#### 银行系统

KNN 可用于银行系统，以预测个人是否适合贷款批准？该个人是否具有与违约者相似的特征？

#### 计算信用评级

KNN 算法可用于通过与具有相似特征的人进行比较来查找个人的信用评级。

#### 政治

借助 KNN 算法，我们可以将潜在选民分类为不同的类别，如“将投票”、“不会投票”、“将投票给‘国大党’”、“将投票给‘BJP’”。

KNN 算法可以应用的其他领域包括语音识别、手写检测、图像识别和视频识别。

## 性能指标

我们可以使用各种指标来评估 ML 算法的性能，包括分类和回归算法。我们必须仔细选择评估 ML 性能的指标，因为：

- ML 算法性能的衡量和比较方式将完全取决于您选择的指标。
- 您如何权衡结果中各种特征的重要性将完全受您选择的指标影响。

### 分类问题的性能指标

我们在前面的章节中讨论了分类及其算法。在这里，我们将讨论可用于评估分类问题预测的各种性能指标。

#### 混淆矩阵

这是衡量分类问题性能的最简单方法，其中输出可以是两种或更多类型的类别。混淆矩阵不过是一个具有两个维度的表格，即“实际”和“预测”，此外，两个维度都有“真正例（TP）”、“真负例（TN）”、“假正例（FP）”、“假负例（FN）”，如下所示：

![](img/image-bmp7lban.jpg)

与混淆矩阵相关的术语解释如下：

- 真正例（TP）：当数据点的实际类别和预测类别均为 1 时的情况。
- 真负例（TN）：当数据点的实际类别和预测类别均为 0 时的情况。
- 假正例（FP）：当数据点的实际类别为 0 且预测类别为 1 时的情况。
- 假负例（FN）：当数据点的实际类别为 1 且预测类别为 0 时的情况。

我们可以使用 `sklearn.metrics` 的 `confusion_matrix` 函数来计算分类模型的混淆矩阵。

#### 分类准确率

它是分类算法最常见的性能指标。它可以定义为正确预测的数量与所有预测数量的比率。我们可以使用以下公式通过混淆矩阵轻松计算：

![](img/image-zye7rc8p.jpg)

我们可以使用 `sklearn.metrics` 的 `accuracy_score` 函数来计算分类模型的准确率。

#### 分类报告

此报告包含精确率、召回率、F1 和支持度的分数。它们解释如下：

##### 精确率

精确率用于文档检索，可以定义为我们的 ML 模型返回的正确文档的数量。我们可以使用以下公式通过混淆矩阵轻松计算：

![](img/image-wdkvf3rm.jpg)

##### 召回率或敏感性

召回率可以定义为我们的 ML 模型返回的正例数量。我们可以使用以下公式通过混淆矩阵轻松计算：

![](img/image-6347enln.jpg)

##### 特异性

特异性与召回率相反，可以定义为我们的 ML 模型返回的负例数量。我们可以使用以下公式通过混淆矩阵轻松计算：

![](img/image-tlb14pqu.jpg)

##### 支持度

支持度可以定义为真实响应的样本数量，这些样本位于目标值的每个类别中。

##### F1 分数

此分数将为我们提供精确率和召回率的调和平均值。从数学上讲，F1 分数是精确率和召回率的加权平均值。F1 的最佳值为 1，最差值为 0。我们可以使用以下公式计算 F1 分数：

```math
𝑭𝟏 = 𝟐 ∗ (𝒑𝒓𝒆𝒄𝒊𝒔𝒊𝒐𝒏 ∗ 𝒓𝒆𝒄𝒂𝒍𝒍) / (𝒑𝒓𝒆𝒄𝒊𝒔𝒊𝒐𝒏 + 𝒓𝒆𝒄𝒂𝒍𝒍)
```

F1 分数对精确率和召回率具有相等的相对贡献。我们可以使用 `sklearn.metrics` 的 `classification_report` 函数来获取分类模型的分类报告。

#### AUC（ROC 曲线下面积）

AUC（曲线下面积）-ROC（受试者工作特征）是一种基于不同阈值的分类问题的性能指标。顾名思义，ROC 是概率曲线，AUC 衡量可分离性。简单来说，AUC-ROC 指标将告诉我们模型区分类别的能力。AUC 越高，模型越好。

从数学上讲，可以通过在各种阈值下绘制 TPR（真正例率）即敏感性或召回率与 FPR（假正例率）即 1-特异性来创建。以下是显示 ROC、AUC 的图表，y 轴为 TPR，x 轴为 FPR：

![](img/image-a8i8j5hz.jpg)

我们可以使用 `sklearn.metrics` 的 `roc_auc_score` 函数来计算 AUC-ROC。

#### LOGLOSS（对数损失）

它也称为逻辑回归损失或交叉熵损失。它基本上定义在概率估计上，并衡量分类模型的性能，其中输入是 0 到 1 之间的概率值。通过与准确率区分，可以更清楚地理解它。我们知道准确率是模型中预测（预测值=实际值）的计数，而 Log Loss 是基于预测与实际标签的差异程度的预测不确定性量。借助 Log Loss 值，我们可以更准确地了解模型的性能。我们可以使用 `sklearn.metrics` 的 `log_loss` 函数来计算 Log Loss。

#### 示例

以下是 Python 中的一个简单方法，它将让我们了解如何在二元分类模型上使用上述解释的性能指标：

```python
from sklearn.metrics import confusion_matrix
from sklearn.metrics import accuracy_score
from sklearn.metrics import classification_report
from sklearn.metrics import roc_auc_score
from sklearn.metrics import log_loss
X_actual = [1, 1, 0, 1, 0, 0, 1, 0, 0, 0]
Y_predic = [1, 0, 1, 1, 1, 0, 1, 1, 0, 0]
results = confusion_matrix(X_actual, Y_predic)
print ('Confusion Matrix :')
print(results)
print ('Accuracy Score is',accuracy_score(X_actual, Y_predic))
print ('Classification Report : ')
print (classification_report(X_actual, Y_predic))
print('AUC-ROC:',roc_auc_score(X_actual, Y_predic))
print('LOGLOSS Value is',log_loss(X_actual, Y_predic))
```

##### 输出

```text
Confusion Matrix :
[[3 3]
 [1 3]]
Accuracy Score is 0.6
Classification Report :
              precision    recall  f1-score   support

           0       0.75      0.50      0.60         6
           1       0.50      0.75      0.60         4

micro avg       0.60      0.60      0.60        10
macro avg       0.62      0.62      0.60        10
weighted avg    0.65      0.60      0.60        10

AUC-ROC: 0.625
LOGLOSS Value is 13.815750437193334
```

### 回归问题的性能指标

我们在前面的章节中讨论了回归及其算法。在这里，我们将讨论可用于评估回归问题预测的各种性能指标。

#### 平均绝对误差（MAE）

它是回归问题中使用的最简单的误差指标。它基本上是预测值和实际值之间绝对差的平均值之和。简单来说，通过 MAE，我们可以了解预测错误的程度。MAE 不指示模型的方向，即不指示模型的性能不足或性能过度。以下是计算 MAE 的公式：

![](img/image-bmgo2zr3.jpg)

其中，𝑌=实际输出值
Y^^=预测输出值。

我们可以使用 `sklearn.metrics` 的 `mean_absolute_error` 函数来计算 MAE。

#### 均方误差

MSE 类似于 MAE，但唯一的区别是它在求和之前对实际和预测输出值的差进行平方，而不是使用绝对值。差异可以在以下方程中注意到：

![](img/image-l71q6jap.jpg)

其中，𝑌=实际输出值
Y^^ =预测输出值。

我们可以使用 `sklearn.metrics` 的 `mean_squared_error` 函数来计算 MSE。

#### R 平方

R 平方指标通常用于解释目的，并提供一组预测输出值与实际输出值拟合优度的指示。以下公式将帮助我们理解它：

![](img/image-xns18u38.jpg)

在上面的方程中，分子是 MSE，分母是𝑌值的方差。

我们可以使用 `sklearn.metrics` 的 `r2_score` 函数来计算 R 平方值。

#### 示例

以下是 Python 中的一个简单方法，它将让我们了解如何在回归模型上使用上述解释的性能指标：

```python
from sklearn.metrics import r2_score
from sklearn.metrics import mean_absolute_error
from sklearn.metrics import mean_squared_error
X_actual = [5, -1, 2, 10]
Y_predic = [3.5, -0.9, 2, 9.9]
print ('R Squared =',r2_score(X_actual, Y_predic))
print ('MAE =',mean_absolute_error(X_actual, Y_predic))
print ('MSE =',mean_squared_error(X_actual, Y_predic))
```

##### 输出

```text
R Squared = 0.9656060606060606
MAE = 0.42499999999999993
MSE = 0.5674999999999999
```

## 自动化工作流

为了成功执行和产生结果，机器学习模型必须自动化一些标准工作流。自动化这些标准工作流的过程可以借助 Scikit-learn 管道完成。从数据科学家的角度来看，管道是一个通用但非常重要的概念。它基本上允许数据从其原始格式流向一些有用的信息。管道的工作原理可以借助以下图表理解：

![](img/image-6h6hv4jo.jpg)

ML 管道的块如下：

- 数据摄取：顾名思义，这是将数据导入 ML 项目以供使用的过程。数据可以从单个或多个系统实时或批量提取。这是最具挑战性的步骤之一，因为数据的质量会影响整个 ML 模型。
- 数据准备：导入数据后，我们需要准备数据以供 ML 模型使用。数据预处理是数据准备最重要的技术之一。
- ML 模型训练：下一步是训练我们的 ML 模型。我们有各种 ML 算法，如监督、无监督、强化，用于从数据中提取特征并进行预测。
- 模型评估：接下来，我们需要评估 ML 模型。在 AutoML 管道的情况下，可以使用各种统计方法和业务规则来评估 ML 模型。
- ML 模型重新训练：在 AutoML 管道的情况下，第一个模型不一定是最好的。第一个模型被视为基线模型，我们可以重复训练它以提高模型的准确性。
- 部署：最后，我们需要部署模型。此步骤涉及将模型应用于业务运营并迁移以供其使用。

### 伴随 ML 管道的挑战

为了创建 ML 管道，数据科学家面临许多挑战。这些挑战分为以下三类：

#### 数据质量

任何 ML 模型的成功在很大程度上取决于数据的质量。如果我们提供给 ML 模型的数据不准确、不可靠且不稳健，那么我们将得到错误或误导性的输出。

#### 数据可靠性

与 ML 管道相关的另一个挑战是我们提供给 ML 模型的数据的可靠性。我们知道，数据科学家可以从各种来源获取数据，但为了获得最佳结果，必须确保数据来源可靠且受信任。

#### 数据可访问性

为了从 ML 管道中获得最佳结果，数据本身必须是可访问的，这需要数据的整合、清理和管理。由于数据可访问性属性，元数据将使用新标签进行更新。

### 建模 ML 管道和数据准备

数据泄漏，从训练数据集泄漏到测试数据集，是数据科学家在为 ML 模型准备数据时需要处理的重要问题。通常，在数据准备时，数据科学家在学习之前对整个数据集使用标准化或归一化等技术。但这些技术无法帮助我们防止数据泄漏，因为训练数据集会受到测试数据集中数据规模的影响。

通过使用 ML 管道，我们可以防止这种数据泄漏，因为管道确保数据准备（如标准化）仅限于交叉验证过程的每个折叠。

#### 示例

以下是 Python 中的一个示例，演示数据准备和模型评估工作流。为此，我们使用 Sklearn 中的 Pima Indian Diabetes 数据集。首先，我们将创建一个标准化数据的管道。然后将创建一个线性判别分析模型，最后将使用 10 折交叉验证评估管道。

首先，导入所需的包，如下所示：

```python
from pandas import read_csv
from sklearn.model_selection import KFold
from sklearn.model_selection import cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
```

现在，我们需要加载 Pima 糖尿病数据集，如前面的示例所示：

```python
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
array = data.values
```

接下来，我们将使用以下代码创建管道：

```python
estimators = []
estimators.append(('standardize', StandardScaler()))
estimators.append(('lda', LinearDiscriminantAnalysis()))
model = Pipeline(estimators)
```

最后，我们将评估此管道并输出其准确性，如下所示：

```python
kfold = KFold(n_splits=20, random_state=7)
results = cross_val_score(model, X, Y, cv=kfold)
print(results.mean())
```

##### 输出

```text
0.7790148448043184
```

上面的输出是数据集上设置准确性的摘要。

### 建模 ML 管道和特征提取

数据泄漏也可能发生在 ML 模型的特征提取步骤中。这就是为什么特征提取过程也应该被限制以防止训练数据集中的数据泄漏。与数据准备的情况一样，通过使用 ML 管道，我们也可以防止这种数据泄漏。ML 管道提供的工具 FeatureUnion 可用于此目的。

#### 示例

以下是 Python 中的一个示例，演示特征提取和模型评估工作流。为此，我们使用 Sklearn 中的 Pima Indian Diabetes 数据集。

首先，将使用 PCA（主成分分析）提取 3 个特征。然后，将使用统计分析提取 6 个特征。特征提取后，将使用 FeatureUnion 工具组合多个特征选择和提取过程的结果。最后，将创建一个逻辑回归模型，并将使用 10 折交叉验证评估管道。

首先，导入所需的包，如下所示：

```python
from pandas import read_csv
from sklearn.model_selection import KFold
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import Pipeline
from sklearn.pipeline import FeatureUnion
from sklearn.linear_model import LogisticRegression
from sklearn.decomposition import PCA
from sklearn.feature_selection import SelectKBest
```

现在，我们需要加载 Pima 糖尿病数据集，如前面的示例所示：

```python
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
array = data.values
```

接下来，将创建特征联合，如下所示：

```python
features = []
features.append(('pca', PCA(n_components=3)))
features.append(('select_best', SelectKBest(k=6)))
feature_union = FeatureUnion(features)
```

接下来，将使用以下脚本行创建管道：

```python
estimators = []
estimators.append(('feature_union', feature_union))
estimators.append(('logistic', LogisticRegression()))
model = Pipeline(estimators)
```

最后，我们将评估此管道并输出其准确性，如下所示：

```python
kfold = KFold(n_splits=20, random_state=7)
results = cross_val_score(model, X, Y, cv=kfold)
print(results.mean())
```

##### 输出

```text
0.7789811066126855
```

上面的输出是数据集上设置准确性的摘要。

## 提升机器学习模型的性能

### 通过集成提升性能

集成可以通过组合多个模型来提升机器学习结果。基本上，集成模型由几个单独训练的监督学习模型组成，它们的结果以各种方式合并，以实现比单个模型更好的预测性能。集成方法可以分为以下两组：

#### 顺序集成方法

顾名思义，在这种类型的集成方法中，基础学习器是按顺序生成的。这种方法的动机是利用基础学习器之间的依赖性。

#### 并行集成方法

顾名思义，在这种类型的集成方法中，基础学习器是并行生成的。这种方法的动机是利用基础学习器之间的独立性。

### 集成学习方法

以下是最流行的集成学习方法，即组合来自不同模型的预测的方法：

#### Bagging

术语 bagging 也称为 bootstrap 聚合。在 bagging 方法中，集成模型试图通过组合在随机生成的训练样本上训练的单个模型的预测来提高预测准确性并减少模型方差。集成模型的最终预测将通过计算所有单个估计器的预测的平均值来给出。bagging 方法的最佳示例之一是随机森林。

#### Boosting

在 boosting 方法中，构建集成模型的主要原理是通过按顺序训练每个基础模型估计器来增量构建它。顾名思义，它基本上结合了几个弱基础学习器，这些学习器在训练数据的多次迭代中按顺序训练，以构建强大的集成。在弱基础学习器的训练期间，为那些先前被错误分类的学习器分配更高的权重。boosting 方法的示例是 AdaBoost。

#### 投票

在这种集成学习模型中，构建了不同类型的多个模型，并使用一些简单的统计信息（如计算均值或中位数等）来组合预测。此预测将作为训练的附加输入，以进行最终预测。

### Bagging 集成算法

以下是三种 bagging 集成算法：

#### Bagged 决策树

我们知道 bagging 集成方法在具有高方差的算法上表现良好，在这方面，最好的算法是决策树算法。在以下 Python 方法中，我们将使用 sklearn 的 `BaggingClassifier` 函数和 `DecisionTreeClasifier`（一种分类和回归树算法）在 Pima Indians 糖尿病数据集上构建 bagged 决策树集成模型。

首先，导入所需的包，如下所示：

```python
from pandas import read_csv
from sklearn.model_selection import KFold
from sklearn.model_selection import cross_val_score
from sklearn.ensemble import BaggingClassifier
from sklearn.tree import DecisionTreeClassifier
```

现在，我们需要加载 Pima 糖尿病数据集，如前面的示例所示：

```python
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
array = data.values
X = array[:,0:8]
Y = array[:,8]
```

接下来，为 10 折交叉验证提供输入，如下所示：

```python
seed = 7
kfold = KFold(n_splits=10, random_state=seed)
cart = DecisionTreeClassifier()
```

我们需要提供要构建的树的数量。这里我们构建 150 棵树：

```python
num_trees = 150
```

接下来，使用以下脚本构建模型：

```python
model = BaggingClassifier(base_estimator=cart, n_estimators=num_trees, random_state=seed)
```

计算并打印结果，如下所示：

```python
results = cross_val_score(model, X, Y, cv=kfold)
print(results.mean())
```

##### 输出

```text
0.7733766233766234
```

上面的输出显示我们获得了约 77%的 bagged 决策树分类器模型的准确率。

#### 随机森林

它是 bagged 决策树的扩展。对于单个分类器，训练数据集的样本是带替换地获取的，但树的构建方式减少了它们之间的相关性。此外，在构建每棵树时，考虑特征的随机子集来选择每个分割点，而不是贪婪地选择最佳分割点。

在以下 Python 方法中，我们将使用 sklearn 的 `RandomForestClassifier` 类在 Pima Indians 糖尿病数据集上构建 bagged 随机森林集成模型。

首先，导入所需的包，如下所示：

```python
from pandas import read_csv
from sklearn.model_selection import KFold
from sklearn.model_selection import cross_val_score
from sklearn.ensemble import RandomForestClassifier
```

现在，我们需要加载 Pima 糖尿病数据集，如前面的示例所示：

```python
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
array = data.values
X = array[:,0:8]
Y = array[:,8]
```

接下来，为 10 折交叉验证提供输入，如下所示：

```python
seed = 7
kfold = KFold(n_splits=10, random_state=seed)
```

我们需要提供要构建的树的数量。这里我们构建 150 棵树，分割点从 5 个特征中选择：

```python
num_trees = 150
max_features = 5
```

接下来，使用以下脚本构建模型：

```python
model = RandomForestClassifier(n_estimators=num_trees, max_features=max_features)
```

计算并打印结果，如下所示：

```python
results = cross_val_score(model, X, Y, cv=kfold)
print(results.mean())
```

##### 输出

```text
0.7629357484620642
```

上面的输出显示我们获得了约 76%的 bagged 随机森林分类器模型的准确率。

#### Extra Trees

它是 bagged 决策树集成方法的另一种扩展。在此方法中，随机树是从训练数据集的样本构建的。

在以下 Python 方法中，我们将使用 sklearn 的 `ExtraTreesClassifier` 类在 Pima Indians 糖尿病数据集上构建 extra tree 集成模型。

首先，导入所需的包，如下所示：

```python
from pandas import read_csv
from sklearn.model_selection import KFold
from sklearn.model_selection import cross_val_score
from sklearn.ensemble import ExtraTreesClassifier
```

现在，我们需要加载 Pima 糖尿病数据集，如前面的示例所示：

```python
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
array = data.values
X = array[:,0:8]
Y = array[:,8]
```

接下来，为 10 折交叉验证提供输入，如下所示：

```python
seed = 7
kfold = KFold(n_splits=10, random_state=seed)
```

我们需要提供要构建的树的数量。这里我们构建 150 棵树，分割点从 5 个特征中选择：

```python
num_trees = 150
max_features = 5
```

接下来，使用以下脚本构建模型：

```python
model = ExtraTreesClassifier(n_estimators=num_trees, max_features=max_features)
```

计算并打印结果，如下所示：

```python
results = cross_val_score(model, X, Y, cv=kfold)
print(results.mean())
```

##### 输出

```text
0.7551435406698566
```

上面的输出显示我们获得了约 75.5%的 bagged extra trees 分类器模型的准确率。

### Boosting 集成算法

以下是两种最常见的 boosting 集成算法：

#### AdaBoost

它是最成功的 boosting 集成算法之一。该算法的主要关键在于它们为数据集中的实例分配权重的方式。因此，该算法在构建后续模型时需要较少关注实例。

在以下 Python 方法中，我们将使用 sklearn 的 `AdaBoostClassifier` 类在 Pima Indians 糖尿病数据集上构建用于分类的 Ada Boost 集成模型。

首先，导入所需的包，如下所示：

```python
from pandas import read_csv
from sklearn.model_selection import KFold
from sklearn.model_selection import cross_val_score
from sklearn.ensemble import AdaBoostClassifier
```

现在，我们需要加载 Pima 糖尿病数据集，如前面的示例所示：

```python
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
array = data.values
X = array[:,0:8]
Y = array[:,8]
```

接下来，为 10 折交叉验证提供输入，如下所示：

```python
seed = 5
kfold = KFold(n_splits=10, random_state=seed)
```

我们需要提供要构建的树的数量。这里我们构建 150 棵树，分割点从 5 个特征中选择：

```python
num_trees = 50
```

接下来，使用以下脚本构建模型：

```python
model = AdaBoostClassifier(n_estimators=num_trees, random_state=seed)
```

计算并打印结果，如下所示：

```python
results = cross_val_score(model, X, Y, cv=kfold)
print(results.mean())
```

##### 输出

```text
0.7539473684210527
```

上面的输出显示我们获得了约 75%的 AdaBoost 分类器集成模型的准确率。

#### 随机梯度提升

它也称为梯度提升机。在以下 Python 方法中，我们将使用 sklearn 的 `GradientBoostingClassifier` 类在 Pima Indians 糖尿病数据集上构建用于分类的随机梯度提升集成模型。

首先，导入所需的包，如下所示：

```python
from pandas import read_csv
from sklearn.model_selection import KFold
from sklearn.model_selection import cross_val_score
from sklearn.ensemble import GradientBoostingClassifier
```

现在，我们需要加载 Pima 糖尿病数据集，如前面的示例所示：

```python
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
array = data.values
X = array[:,0:8]
Y = array[:,8]
```

接下来，为 10 折交叉验证提供输入，如下所示：

```python
seed = 5
kfold = KFold(n_splits=10, random_state=seed)
```

我们需要提供要构建的树的数量。这里我们构建 150 棵树，分割点从 5 个特征中选择：

```python
num_trees = 50
```

接下来，使用以下脚本构建模型：

```python
model = GradientBoostingClassifier(n_estimators=num_trees, random_state=seed)
```

计算并打印结果，如下所示：

```python
results = cross_val_score(model, X, Y, cv=kfold)
print(results.mean())
```

##### 输出

```text
0.7746582365003418
```

上面的输出显示我们获得了约 77.5%的梯度提升分类器集成模型的准确率。

### 投票集成算法

如前所述，投票首先从训练数据集创建两个或多个独立模型，然后投票分类器将包装模型，并在需要新数据时取子模型预测的平均值。

在以下 Python 方法中，我们将使用 sklearn 的 `VotingClassifier` 类在 Pima Indians 糖尿病数据集上构建用于分类的投票集成模型。我们将逻辑回归、决策树分类器和 SVM 的预测组合在一起用于分类问题，如下所示：

首先，导入所需的包，如下所示：

```python
from pandas import read_csv
from sklearn.model_selection import KFold
from sklearn.model_selection import cross_val_score
from sklearn.linear_model import LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.svm import SVC
from sklearn.ensemble import VotingClassifier
```

现在，我们需要加载 Pima 糖尿病数据集，如前面的示例所示：

```python
path = r"C:\pima-indians-diabetes.csv"
headernames = ['preg', 'plas', 'pres', 'skin', 'test', 'mass', 'pedi', 'age', 'class']
data = read_csv(path, names=headernames)
array = data.values
X = array[:,0:8]
Y = array[:,8]
```

接下来，为 10 折交叉验证提供输入，如下所示：

```python
kfold = KFold(n_splits=10, random_state=7)
```

接下来，我们需要创建子模型，如下所示：

```python
estimators = []
model1 = LogisticRegression()
estimators.append(('logistic', model1))
model2 = DecisionTreeClassifier()
estimators.append(('cart', model2))
model3 = SVC()
estimators.append(('svm', model3))
```

现在，通过组合上面创建的子模型的预测来创建投票集成模型。

```python
ensemble = VotingClassifier(estimators)
results = cross_val_score(ensemble, X, Y, cv=kfold)
print(results.mean())
```

##### 输出

```text
0.7382262474367738
```

上面的输出显示我们获得了约 74%的投票分类器集成模型的准确率。

## 参考文献

### Python 基础

- D. M. (2009) - Python Essential Reference.
- McKinney, W. (2017) - Python for Data Analysis.
- J. (2016) - Python Data Science Handbook.

### 数据科学基础

- H., & H. (2017) - “R for Data Science.
- Provost, F., & T. (2013) - Data Science for Business.

### 机器学习

- T., R., & Friedman, J. (2009) - The Elements of Statistical Learning.
- S., & V. (2019) - Python Machine Learning.

### 深度学习

- I., Y., & A. (2016) - Deep Learning.
- F. (2017) - Deep Learning with Python.

### 数据可视化

- E. R. (2001) - The Visual Display of Quantitative Information.
- Cairo, A. (2016) - The Truthful Art: Data, Charts, and Maps for Communication.

### Python 库

- F., (2011) - Scikit learn: Machine Learning in Python.
- McKinney, W. (2018) - Python for Data Science For Dummies.

### 案例研究和应用

- O’Neil, C., & R. (2013) - Doing Data Science.
- Provost, F., & T. (2013) - Data Science for Business.

### 数据科学伦理

- O’Neil, C. (2016) - Weapons of Math Destruction: How Big Data Increases Inequality and Threatens Democracy.
- N. (2016) - Automating the News: How Algorithms Are Rewriting the Media.
