

# 实用Python人工智能编程

作者：Mark Watson

![](img/3c9182279deab7c6899ce25367b1a478_0_0.png)

# 实用Python人工智能编程

Mark Watson

本书可在 http://leanpub.com/pythonai 购买

本版本发布于 2023-02-02

![](img/3c9182279deab7c6899ce25367b1a478_1_0.png)

这是一本 Leanpub 图书。Leanpub 通过精益出版流程赋能作者和出版商。精益出版是指使用轻量级工具和多次迭代来发布进行中的电子书，以获取读者反馈，不断调整直到找到合适的书籍，并在完成后建立影响力。

© 2023 Mark Watson

## 目录

- 封面材料、版权与许可
- 目录
- 前言
- 第1章：Python人工智能入门
- 第2章：机器学习基础
- 第3章：自然语言处理
- 第4章：计算机视觉
- 第5章：强化学习
- 第6章：构建人工智能应用
- 第7章：高级主题
- 附录A：Python库参考
- 附录B：术语表
- 索引

## 目录

语义网、关联数据与知识图谱

## 封面材料、版权与许可

版权所有 2022-2023 Mark Watson。保留所有权利。本书可使用知识共享“相同方式共享、禁止修改、禁止商业性使用”许可进行分享。

本电子书将不定期更新，请定期访问 [本书的 leanpub.com 网页](https://leanpub.com/pythonai) 以获取更新信息。

请访问 [我的网站](http://markwatson.com) 并在社交媒体上关注我。

## 前言

亲爱的读者，本书旨在向您展示各种实用的 AI 技术与示例，并在您发现感兴趣或可能对工作有用的内容时，作为一个起点。本书的一个共同主题是涵盖那些过去困难或不可能、但现在使用深度学习变得简单得多（或至少成为可能）的 AI 编程任务。我还涵盖了广泛的非深度学习材料，包括一章关于具有历史意义和当前实用价值的符号 AI。

我尝试每年至少更新一次我的书籍，因此在 Leanpub 购买时，请注明您希望在新版本可用时收到通知。Leanpub 书籍的新版本更新是免费的。

我开发 AI 应用和工具的职业生涯始于 1982 年。在 2010 年左右深度学习突破出现之前，我的大部分开发工作都是使用 Common Lisp、Java 和 C++。当我开始将大部分时间用于创建深度学习模型时，我的语言偏好发生了变化。Python 拥有最多的深度学习工具、库和框架，因此实际上我已将 Python 作为主要编程语言。话虽如此，我仍然大量使用 Common Lisp、Haskell、Swift 和 Scheme。我建议不要抱有“总是使用一种编程语言”的心态。

为什么写这本书？我在这里涵盖的一些内容已经在我之前写的 Common Lisp、Java、Clojure 和 Haskell 人工智能书籍中有所涉及。我的目标是优先涵盖更多深度学习材料，同时仍然简要介绍经典机器学习、知识表示、信息收集以及语义网/关联数据理论与应用。我们还涵盖了知识表示，包括：像 Soar 和 Prolog 这样的经典系统、约束编程，以及关系型和图数据存储的实际应用。我的许多工作涉及自然语言处理（NLP）和处理非结构化数据的相关技术，我们将在一定程度上深入探讨这些材料。

为什么选择 Python？Python 是一种非常高级的语言，其他程序员很容易阅读。由于 Python 是最受欢迎的编程语言之一，因此有许多可用的库和框架。最好的代码是我们不必自己编写的代码，只要第三方代码是开源的，我们就可以在需要时阅读和修改它。使用 Python 的另一个原因（我们在本书中大量依赖）是使用预训练的深度学习模型，这些模型被封装成 Python 包和库。

## 关于作者

我已撰写超过 20 本书，拥有超过 50 项美国专利，并曾在 Google、Capital One、SAIC、Mind AI 等有趣的公司工作。您可以在我的网站 https://markwatson.com 上免费阅读我所有的近期书籍（包括本书）。如果要总结我的职业生涯，简而言之就是我非常享受并热爱我的工作。我希望您在这里学到的东西既能带来乐趣，也能帮助您的工作。

如果您想支持我的工作，请考虑在 Leanpub 上购买我的书籍，并在 GitHub 上为您觉得有用的代码仓库加星。您也可以在 Mastodon 和 Twitter 上与我互动。

## 使用示例代码

我为本书编写的示例代码采用 Apache 2 许可，因此您可以随意重用。我在示例中还使用了几个现有的开源包和库，这些包和库使用宽松的使用许可（我链接了 GitHub 仓库，请检查其许可是否适用于您的项目）。本书中的大多数深度学习示例和少数“经典”机器学习示例都以 Jupyter notebook 的形式提供在 **jupyter_notebooks** 目录中，可以直接在 Google Colab 上运行（或在您的笔记本电脑上本地安装 Jupyter），或者等效的 Python 源文件位于 **deep-learning** 目录中。使用 Colab 的一个优势是大多数所需的库都是预安装的。

本书的示例位于 GitHub 仓库 https://github.com/mark-watson/PythonPracticalAIBookCode。

一些示例使用了来自 Hugging Face 和 OpenAI 的 GPT-3 的 API。我假设您已注册并拥有访问密钥，这些密钥应位于环境变量 **HF_API_TOKEN** 和 **OPENAI_KEY** 中。如果您不想注册这些服务，我仍然希望您喜欢阅读示例代码和示例输出。

我的代码示例的 GitHub 仓库 https://github.com/mark-watson/PythonPracticalAIBookCode 偶尔会包含一些子目录，其中包含的代码不在本书的当前版本中，但可能会出现在未来的版本中。这些子目录包含一个名为 **NOT_YET_IN_BOOK.md** 的文件。我计划在未来发布本书的新版本。

我并非为本书中的所有材料都编写了原创示例代码。在某些情况下，对于推荐系统和从文本生成图像等任务，存在现有的库，我引用了第三方示例并讨论了您可能想要使用它们的方式和原因。

## 书籍封面

我住在亚利桑那州的塞多纳。我很幸运地参观了弗德谷近一百个古老的美洲原住民遗址。我在其中一个遗址拍摄了封面照片。

这张照片展示了我和我的妻子 Carol，她帮助我进行书籍制作。

![](img/3c9182279deab7c6899ce25367b1a478_7_0.png)

## 致谢

我要感谢我的妻子 Carol Watson，她编辑了我所有的书。
我要感谢以下报告了本书中错误或拼写错误的读者：Ryan O'Connor（拼写错误）。

# 第一部分 - 入门

在接下来的三章中，我们将设置 Python 编程环境，使用 Scikit-learn 库进行一个经典机器学习示例，并实验通常被称为“老式符号 AI”（GOFAI）的内容。

## Python 开发环境

我并不使用单一的 Python 开发设置。在这里，我将描述我使用的工具以及在什么情况下使用它们。

当您设置 Python 开发环境时，有几件事需要考虑，以确保您的环境设置正确并能够正确运行您的代码。以下是一些帮助您入门的建议（网络参考：[入门](https://www.python.org/about/gettingstarted/)、[测试](https://docs.python.org/3/library/unittest.html)、[虚拟环境](https://docs.python.org/3/tutorial/venv.html) 和 [打包](https://packaging.python.org/en/latest/tutorials/managing-dependencies/)）：

- 使用 Git 或其他版本控制系统来管理您的代码库并跟踪更改。这将使与其他开发人员协作并保持代码组织变得更容易。我不会在这里介绍 Git，因此如果您以前没有使用过，请[阅读一个好的教程](https://git-scm.com/docs/gittutorial)。
- 使用虚拟环境将您的开发环境和依赖项与系统的其余部分隔离开来。这将使管理依赖项并避免与系统上的其他软件发生冲突变得更容易。
- 使用 pip 或其他包管理器来管理您的依赖项并安装包。这将使安装和更新包变得更容易，并有助于确保您安装了正确版本的包。
- 对于大型程序，使用 IDE（如 PyCharm、VSCode 或任何其他 IDE）来编写、运行和调试您的代码。对于简短的 Python 程序，我通常跳过使用 IDE，而是使用 Emacs + Python 模式。
- 测试您的代码：务必测试您的代码。使用 unittest、nose 或 pytest 等测试框架来自动化您的测试过程。
- 保持您的环境和依赖项最新，以确保您使用的是最新版本的包，并且您的代码能够正确运行。
- 为您的代码添加注释和文档，以便其他开发人员（以及您自己！！）能够理解您的代码在做什么以及它是如何工作的。即使您正在处理个人项目，当您以后需要重新审视自己的代码时，“未来的您”会感谢您添加了注释。

在使用 Python 或任何其他编程语言进行开发时，您会在书籍和网络上找到很多建议。虽然我真的很喜欢调整我的开发环境以使其“恰到好处”，但我尽量减少在这个调整过程中投入的时间。这可能也适用于您：当您在工作日结束时感到疲倦，可能无法以最佳状态开发新算法或编码时，可以利用那段时间阅读和尝试您的开发环境，学习您最喜欢的编程语言的新功能，或尝试一个新的文本编辑器。

### 管理 Python 版本和库

有多种工具可用于管理 Python 版本和已安装的库。这里我将讨论我使用的工具。

### Anaconda

Anaconda 公司维护着开源工具并提供企业级支持。我使用他们的 MiniConda 包管理器来安装包含特定 Python 版本和特定库的不同环境，以用于各个项目。

请暂停并阅读在线文档。*

我使用 Anaconda 来管理机器学习和深度学习中复杂的库和框架，这些库和框架在有 GPU 可用时通常有不同的要求。与其他选项相比，使用 Anaconda 安装包需要更长时间，但 Anaconda 更严格的包依赖分析最终在我笔记本电脑或服务器上运行深度学习时为我节省了时间。

以下是一个为下一章示例设置环境的例子：

```
conda create -n ml python=3.10
conda activate ml
conda install scikit-learn
```

### Google Colab

Google Colab，全称 Colaboratory，是 Google 开发的一个免费的基于云的数据科学和机器学习平台。它允许用户在基于 Web 的环境中编写和执行代码，支持 Jupyter notebooks 并与 Google Drive 等其他 Google 服务集成。

Google Colab 让我无需在笔记本电脑或服务器上安装 Python 和依赖项，就能开始处理机器学习和深度学习项目。它允许我同时处理具有不同要求的项目，同时保持每个项目独立。

从技术上讲，Colab 是一个运行在云端虚拟机上的 Jupyter notebook 环境，可以访问 GPU 和 TPU 等强大硬件。该虚拟机预装了 TensorFlow、PyTorch 和 scikit-learn 等流行的数据科学库和工具，使得开始机器学习和深度学习项目变得容易。

Colab 还包含代码执行、调试和版本控制等功能，以及与他人共享和协作 notebook 的能力。此外，它允许你将 Google Drive 挂载为存储，这对于大型数据集或模型非常有用。

总的来说，Google Colab 对数据科学家和机器学习工程师来说是一个有用的工具，因为它提供了一个方便而强大的环境来开发和运行代码，以及协作和共享结果。

自 2015 年以来，我的大部分工作都围绕着深度学习，Google Colab 为我节省了大量时间和精力。我付费使用 Colab Pro（每月 10 美元）以获得使用 GPU 和 TPU 的更高优先级，但这并非严格必要（许多用户只使用免费层）。

### venv

**venv** 为项目的已安装 Python 可执行文件和库创建一个子目录。你可以随意命名这个子目录（我喜欢用“venv”这个名字）：

我有时会使用 venv* 来处理与 Python 相关但不属于机器学习或深度学习的工作。**venv** 用于为每个项目创建隔离的虚拟 Python 开发环境，例如：

```
$ python3 -m venv venv
$ source venv/bin/activate
$ pip install minizinc sparqlwrapper
```

我们在第 2 行激活新创建的虚拟环境，并在第 3 行将两个 Python 包安装到新的虚拟环境中。

### 编辑器和 IDE

我假设你已经有一个喜欢的 Python 编辑器或 IDE。这里我只提及我使用的工具，以及为什么我为不同类型的任务选择不同的工具。

当我处理一个包含许多分散在多个目录和子目录中的源文件的大型 Python 项目时，我喜欢使用 VSCode，因为我发现导航和代码浏览快速而容易。

对于我的大部分工作，即由较小项目组成、所有代码都在单个或少数几个源文件中的项目，我更喜欢使用带有 **python-mode** 的 Emacs。对于较大的项目，我有时会使用带有 *treemacs* 的 Emacs 来快速导航文件。我特别喜欢 Emacs 和 **emacs-mode** 的交互式编码风格，因为它可以轻松加载整个文件、重新加载更改的函数定义等，并在提供的 REPL 中进行交互式工作。

我有时会使用 PyCharm IDE。PyCharm 也具有出色的快速代码导航支持，并且功能齐全。大约一年前，我主要使用 PyCharm 进行开发工作，但最近我又回到了使用 Emacs 和 **python-mode** 作为我的主要日常工具。

*https://docs.python.org/3/library/venv.html

### 代码风格

我建议安装并配置 [black](https://black.readthedocs.io/)，然后安装 [isort](https://pycqa.github.io/isort/)。一些 Python 开发者喜欢将 black 和 isort 与他们的编辑器或 IDE 集成，以便在每次保存文件时重新格式化 Python 代码，但我更喜欢使用一个名为 **tidy** 的 **Makefile** 目标来对项目中的所有 Python 源文件运行 black 和 isort。这两个工具都很容易安装：

```
pip install black
pip install isort
```

你也可以手动运行它们：

```
$ black *.py
reformatted us_states.py

All done!
1 file reformatted, 1 file left unchanged.
$ isort *.py
$
```

*https://black.readthedocs.io/
†https://pycqa.github.io/isort/

## “经典”机器学习

“经典”机器学习（ML）是一个广泛的领域，涵盖了各种从数据中学习的算法和技术。这些技术用于进行预测、对数据进行分类以及发现模式和见解。一些最常见的经典 ML 算法类型包括：

- 线性回归：一种通过拟合线性方程到观测数据来建模因变量和一个或多个自变量之间关系的方法。
- 逻辑回归：一种通过拟合逻辑函数到观测数据来建模二元因变量和一个或多个自变量之间关系的方法。
- 决策树：一种基于输入变量的值建模决策规则的方法，这些规则以树状结构组织。
- 随机森林：一种创建多个决策树并对结果取平均以提高模型整体性能的方法。
- K-近邻（K-NN）：一种通过在训练数据中找到 K 个最近的样本并分配其中最常见的类别来对数据进行分类的方法。
- 朴素贝叶斯：一种基于贝叶斯定理和输入变量之间独立性假设对数据进行分类的方法。

我们将涵盖“经典”ML 的一个非常小的子集，然后在后面的章节中更深入地探讨深度学习。深度学习在几个方面与经典 ML 不同：

- 规模：经典 ML 算法通常设计用于处理中小型数据集，而深度学习算法设计用于处理大规模数据集，例如数百万或数十亿个样本。
- 架构：经典 ML 算法具有相对较浅的架构，层数和参数较少，而深度学习算法具有深层架构，包含许多层和数百万或数十亿个参数。
- 非线性：经典 ML 算法有时是线性的（即输入和输出之间的关系由线性方程建模），而深度学习算法是非线性的（即关系由非线性函数建模）。
- 特征提取：“经典”ML 需要特征提取，这是将原始输入数据转换为算法可用的特征集的过程。深度学习可以从原始数据中自动学习特征，因此通常不需要太多单独的特征提取工作。

因此，深度学习是机器学习的一个子领域，专注于设计和实现具有多层的人工神经网络，这些网络能够从大规模和复杂的数据中学习。它的特点是深层架构、非线性以及从原始数据中学习特征的能力，这使其区别于“经典”机器学习算法。

### 示例材料

这里我们仅介绍一个我认为属于“经典机器学习”的示例，使用的是scikit-learn* Python库。后续我们将用三个独立的章节来介绍深度学习。深度学习模型更为通用和强大，但重要的是要认识到，使用更简单的技术也能解决哪些类型的问题。

本章的唯一要求是 **pip install scikit-learn pandas**。

请注意，本书的内容深受我个人工作所用技术的影响。我主要使用深度学习，因此其内容占了本书的一半。对于这个经典机器学习章节，我只使用分类模型。我不会涵盖回归或聚类模型。

我们将在接下来的分类示例和后面章节的深度学习分类示例中使用相同的威斯康星州癌症数据集。以下是文件 **labeled_cancer_data.csv** 的前几行：

| Cl.thickness | Cell.size | Cell.shape | Marg.adhesion | Epith.c.size | Bare.nuclei | Bl.cromatin | Normal.nucleoli | Mitoses | Class |
|---|---|---|---|---|---|---|---|---|---|
| 5 | 1 | 1 | 1 | 2 | 1 | 3 | 1 | 1 | 0 |
| 3 | 1 | 1 | 1 | 2 | 2 | 3 | 1 | 1 | 0 |
| 4 | 1 | 1 | 3 | 2 | 1 | 3 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 2 | 10 | 3 | 1 | 1 | 0 |
| 2 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 5 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 3 | 1 | 1 | 0 |
| 5 | 3 | 3 | 3 | 2 | 3 | 4 | 4 | 1 | 1 |
| 8 | 7 | 5 | 10 | 7 | 9 | 5 | 5 | 4 | 1 |

最后一列 **class** 表示样本的类别，0代表非恶性，1代表恶性。scikit-learn库提供了高级且易于使用的工具，用于读取CSV（电子表格）数据以及为训练和测试准备数据。我在这里没有使用这些工具，因为我复用了后面深度学习示例中的数据加载代码。

我们将使用Pandas库，如果你以前没有使用过Pandas，可能需要参考 [Pandas文档](https://pandas.pydata.org/docs/)†。以下是Pandas通常很有用的原因总结：它是一个流行的数据操作和分析Python库，为处理结构化数据（通常是电子表格数据）提供了数据结构和数据分析工具。Pandas中的一个关键数据结构是DataFrame，它是一个包含行和列的二维数据表。

DataFrame本质上是一个带标签的二维数组，其中每列都有一个名称，每行都有一个索引。DataFrame类似于关系数据库中的表或电子表格中的数据。它们可以从多种数据源创建，例如CSV、Excel、SQL数据库，甚至Python列表和字典。它们还可以使用各种内置方法和功能进行转换、清理和操作。

Pandas DataFrame提供了许多处理和操作数据的功能。最常见的有：

-   索引：可以通过标签或索引选择数据。
-   过滤：可以根据任何条件过滤数据。
-   分组：可以按任何列对数据进行分组。
-   合并与连接：可以将数据与其他数据连接或合并。
-   数据类型转换：可以将数据转换为任何数据类型。
-   处理缺失数据：可以根据任何条件填充或删除数据。

DataFrame在数据科学和机器学习项目中被广泛用于加载、清理、处理和分析数据。它们也用于数据可视化、数据预处理和特征工程任务。

**load.py** 代码清单：

```python
import pandas

def load_data():

    train_df = pandas.read_csv("labeled_cancer_data.csv")
    test_df = pandas.read_csv("labeled_test_data.csv")

    train = train_df.values
    X_train = train[:,0:9].astype(float) # 9 inputs
    print("Number training examples:", len(X_train))
    # Training data: one target output (0 for no cancer, 1 for malignant)
    Y_train = train[:,-1].astype(float)
    test = test_df.values
    X_test = test[:,0:9].astype(float)
    Y_test = test[:,-1].astype(float)
    print("Number testing examples:", len(X_test))
    return (X_train, Y_train, X_test, Y_test)
```

在第8行，我们从数据框中获取值数组，在第9行，我们复制所有行的数据，跳过最后一列（我们希望预测的目标分类），并将所有数据转换为浮点数。在第14行，我们只复制训练数据数组的最后一列，用作目标分类。

### 使用Scikit-learn的分类模型

分类是一种监督式机器学习问题，其目标是根据一组特征预测输入样本的类别或类别。分类模型的目标是学习从输入特征到输出类别标签的映射。

Scikit-learn (sklearn) 是一个流行的机器学习Python库，它之所以有效有几个原因（部分源于 [Scikit-learn文档*](https://scikit-learn.org/0.21/documentation.html)）：

-   Scikit-learn为广泛的机器学习模型提供了一致且直观的API，这使得在不同算法之间切换和尝试不同方法变得容易。
-   Scikit-learn包含大量用于监督、无监督和半监督学习的模型（例如，线性和非线性模型、聚类和降维）。
-   Scikit-learn包含广泛的预处理和数据转换工具，例如特征缩放、独热编码、特征提取等，可用于在训练模型之前准备和转换数据。
-   Scikit-learn提供了多种评估指标，例如准确率、精确率、召回率、F1分数等，可用于评估模型在给定数据集上的性能。
-   Scikit-learn设计为可扩展的，这意味着它可以处理大型数据集和高维特征空间。它还提供了用于并行和分布式计算的工具，可用于加速大型数据集上的训练过程。
-   Scikit-learn设计为易于使用，具有清晰简洁的代码、文档齐全的API以及大量的示例和教程，帮助用户快速入门。
-   Scikit-learn正在积极开发和维护，定期更新和修复错误，并拥有一个庞大而活跃的用户和开发者社区，他们为该库做出贡献，并通过邮件列表、论坛和其他渠道提供支持。

所有这些特性使得Scikit-learn成为一个强大且广泛使用的机器学习库，适用于各种类型的机器学习任务。

```python
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import classification_report, confusion_matrix

from load_data import load_data

(X_train, Y_train, X_test, Y_test) = load_data()

# Remove mean and scale to unit variance:
scaler1 = StandardScaler()
scaler2 = StandardScaler()

X_train = scaler1.fit_transform(X_train)
X_test = scaler2.fit_transform(X_test)

# Use the KNN classifier to fit data:
classifier = KNeighborsClassifier(n_neighbors=5)
classifier.fit(X_train, Y_train)

# Predict y data with classifier:
y_predict = classifier.predict(X_test)

# Print results:
print(confusion_matrix(Y_test, y_predict))
print(classification_report(Y_test, y_predict))
```

我们现在可以训练和测试模型，并评估模型的准确性。在阅读以下输出时，你应该理解几个定义。在机器学习中，精确率、召回率、F1分数和支持度都是用于评估分类模型性能的指标，特别是在二元分类方面：

-   精确率：模型做出的所有正向预测中，真正例预测所占的比例。它衡量的是有多少正向预测实际上是正确的。
-   召回率：在所有实际正向观察中，真正例预测所占的比例。它衡量的是模型找到所有正向观察的能力。
-   F1分数：精确率和召回率的调和平均值。它衡量的是精确率和召回率之间的平衡，通常在你希望在精确率和召回率之间寻求平衡时使用。
-   支持度：每个类别中的观察数量。

这些指标从正确识别正向观察和避免假阳性预测两个方面，提供了模型性能的整体视图。

*https://scikit-learn.org/stable/
†https://pandas.pydata.org/docs/

```
$ python classification.py
Number training examples: 677
Number testing examples: 15
[[7 0]
 [1 7]]
              precision    recall  f1-score   support

         0.0       0.88      1.00      0.93         7
         1.0       1.00      0.88      0.93         8

    accuracy                           0.93        15
   macro avg       0.94      0.94      0.93        15
weighted avg       0.94      0.93      0.93        15
```

### 经典机器学习总结

我已承认我个人偏向深度学习而非更简单的机器学习，而我在本章中仅使用了Scikit-learn大约1%的功能，这或许证明了这一点。

## 符号人工智能

1982年，当我开始作为AI从业者领取薪水时，我的公司为我购买了一台Xerox 1108 Lisp机器，我利用所有业余时间研读了几年前购买的帕特里克·温斯顿的两本书：《Lisp》和《人工智能》。这些材料大多是现在被称为符号人工智能或老式人工智能（GOFAI）的内容。对于现代AI开发者来说，本章内容是可选的，但我最近编写了下面列出的Python示例，当时我正在思考今天的知识表示与40年前相比有多么不同。除了使用Python + Swi-Prolog和Python + MiniZinc约束满足系统的材料外，本章中没有任何内容是我今天会考虑用于工作的，但你可能仍然会喜欢这些示例。在本章之后，我们将深入探讨深度学习、使用RDF和属性图数据存储的信息组织。

我在本章中没有用“纯Python”实现三个示例，而是使用了三个用C/C++实现的知名工具的Python绑定：

- Swi-Prolog是一个Prolog系统，拥有许多可用于各种任务的库。
- Soar认知架构是一个灵活且通用的推理和知识管理系统，用于构建智能软件代理。
- MiniZinc是一个强大的约束满足系统。

本章内容对于现代AI从业者来说是可选的，但我希望你觉得它有趣。

### 符号人工智能与深度学习的比较

符号人工智能，也称为“老式人工智能”（GOFAI），是一种使用符号表示和逻辑推理来解决问题的人工智能形式。它基于这样的理念：计算机可以被编程来操纵符号，就像人类在头脑中操纵符号一样：逻辑推理过程就是这方面的例子。

符号人工智能系统可以由用于表示知识的规则集、事实和过程，以及使用这些符号表示进行推理和决策的推理引擎组成。符号人工智能系统的一些例子包括专家系统、其他类型的基于规则的系统和决策树。这些系统通常基于一组预定义的规则，系统的性能基于这些规则中手动编码（或可以学习）的知识。符号人工智能在很大程度上是非数值的。

相比之下，深度学习使用数值表示（包含浮点数据的高维矩阵或张量），是机器学习的一个子集，它使用具有许多层的神经网络（“深度”一词源于拥有数十甚至数百层的概念，这与早期仅由几层组成的神经网络模型不同）从数据中学习并进行预测或决策。简单神经模型和深度学习模型的基本构建块都是人工神经元，这是一个简单的数学函数，接收输入，应用转换并产生输出。神经网络可以通过调整神经元的权重来学习执行各种任务，例如图像识别、自然语言处理和游戏。

关键区别在于，虽然符号人工智能依赖于手工编码的规则和逻辑推理，但深度学习依赖于从数据中学习。符号人工智能系统通常具有高度的可解释性和透明度，因为规则和知识是明确编码的，可以由人类检查，而深度学习模型由于其复杂性和理解其如何做出决策的困难，通常被认为是“黑匣子”。

因此，符号人工智能使用符号表示和逻辑推理，而深度学习使用神经网络从数据中学习。前者更具可解释性但灵活性较差，而后者更灵活，在大多数应用中功能强大得多，但可解释性较差。

我们将在下一节从一个“纯Python”示例开始。

### 在Python中实现框架数据结构

我在1980年代早期的大多数学习实验和AI项目都是用Common Lisp从头开始构建的，嵌套框架数据结构是一个常见的构建块。在这里，我们允许三种类型的数据存储在框架中：

- 数字
- 字符串
- 其他框架

我们编写一个通用的Python类**Frame**，支持创建框架并将框架（包括深度嵌套的框架）转换为字符串表示。我们还编写了一个简单的Python类**BookShelf**作为框架的容器，支持搜索包含字符串值的任何框架。

```python
# 在Python中实现类似Lisp的框架

class Frame():
    frame_counter = 0
    def __init__(self, name = ''):
        Frame.frame_counter += 1
        self.objects = []
        self.depth = 0
        if (len(name)) == 0:
            self.name = f"Frame:{Frame.frame_counter}"
        else:
            self.name = f'"{name}"'

    def add_subframe(self, a_frame):
        a_frame.depth = self.depth + 1
        self.objects.append(a_frame)

    def add_number(self, a_number):
        self.objects.append(a_number)

    def add_string(self, a_string):
        self.objects.append(a_string)

    def __str__(self):
        indent = " " * self.depth * 2
        ret = indent + f"<Frame {self.name}>\n"
        for frm in self.objects:
            if isinstance(frm, (int, float)):
                ret = ret + indent + '  ' + f"<Number {frm}>\n"
            if isinstance(frm, str):
                ret = ret + indent + '  ' + f'<String "{frm}">\n'
            if isinstance(frm, Frame):
                ret = ret + frm.__str__()
        return ret

f1 = Frame()
f2 = Frame("a sub-frame")
f1.add_subframe(f2)
f1.add_number(3.14)
f2.add_string("a string")
print(f1)
f2.add_subframe(Frame('a sub-sub-frame'))
print(f1)
```

```python
class BookShelf():

    def __init__(self, name = ''):
        self.frames = []

    def add_frame(self, a_frame):
        self.frames.append(a_frame)

    def search_text(self, search_string):
        ret = []
        for frm in self.frames:
            if frm.__str__().index(search_string):
                ret.append(frm)
        return ret

bookshelf = BookShelf()
bookshelf.add_frame(f1)
search_results = bookshelf.search_text('sub')
print("Search results: all frames containing 'sub':")
for rs in search_results:
    print(rs)
```

类**Frame**的实现很直接。初始化方法**init**定义了一个包含对象（或框架）的列表，将默认框架嵌套深度设置为零，并分配一个可读的名称。有三个单独的方法用于添加子框架、数字和字符串。

方法**str**确保当我们打印框架时，输出是人类可读的，并可视化框架嵌套。

以下是一些输出：

```
$ python
>>> from frame import Frame Bookshelf
>>> f1 = Frame()
>>> f2 = Frame("a sub-frame")
>>> f1.add_subframe(f2)
>>> f1.add_number(3.14)
>>> f2.add_subframe(Frame('a sub-sub-frame'))
>>> print(f1)
<Frame Frame:4>
  <Frame "a sub-frame">
    <Frame "a sub-sub-frame">
  <Number 3.14>
```

```
>>> bookshelf = BookShelf()
>>> bookshelf.add_frame(f1)
>>> search_results = bookshelf.search_text('sub')
>>> for rs in search_results:
...     print(rs)
...
<Frame Frame:4>
  <Frame "a sub-frame">
    <Frame "a sub-sub-frame">
  <Number 3.14>
```

在我1980年代早期的AI实验中，我会从实现一个简单的框架库开始，并为我从事的两种应用类型扩展它：自然语言处理（NLP）和规划系统。

我不再使用框架，而是更喜欢使用现成的图形数据库，我们将在后面的章节中介绍。图形可以表示更广泛的数据表示，因为框架表示树形结构数据，而图形比树更通用。

### 通过调用Swi-Prolog使用谓词逻辑

如果你不知道如何用Prolog编程，或者对学习Prolog没有兴趣，请跳过本节。我有一个名为《Prolog for AI applications》的书籍写作项目，正在进行中。当那本书发布时，我会在这里添加一个链接。在我的Prolog书籍发布之前，请使用Sheila McIlraith的[Swi-Prolog教程](https://www.cs.toronto.edu/~sheila/324/f05/tuts/swi.pdf)*。它是为她的学生编写的，是一个很好的起点。你也可以使用官方的[Swi-Prolog手册](https://www.swi-prolog.org/pldoc/doc_for?object=manual)†获取具体信息。如果你只想阅读材料而不编写自己的Python + Prolog应用程序，我将使本节自成一体。

你可以从阅读[设置Swi-Prolog以便从Python调用](https://www.swi-prolog.org/pldoc/man?section=mqi-python-installation)‡的文档开始。

我拥有许多关于Prolog的书籍，但我推荐的最喜欢的是莱昂·S·斯特林和埃胡德·Y·夏皮罗的《Prolog的艺术》§。以下是使用Prolog的一些好处：

- Prolog非常适合符号推理：Prolog是一种逻辑编程语言，这意味着它特别适合涉及符号推理和符号操作的任务。这使其成为自然语言处理、知识表示和专家系统等任务的绝佳选择。

*https://www.cs.toronto.edu/~sheila/324/f05/tuts/swi.pdf
†https://www.swi-prolog.org/pldoc/doc_for?object=manual
‡https://www.swi-prolog.org/pldoc/man?section=mqi-python-installation
§https://mitpress.mit.edu/9780262691635/the-art-of-prolog/
```

### Prolog 的优势

-   Prolog 内置了对逻辑和基于规则系统的支持，这使得表示知识和执行推理变得容易。Prolog 的语法基于一阶逻辑，这意味着它类似于人类思考和推理的方式。
-   Prolog 提供了高级且富有表现力的语法，使得编写和理解代码相对容易。Prolog 的声明式特性也使其比其他一些语言更具可读性和可维护性。
-   Prolog 提供了自动回溯和搜索功能，这使得实现需要搜索大量可能解决方案空间的算法变得容易。
-   Prolog 有一组内置谓词和库支持自然语言处理，这使其成为自然语言理解和生成等任务的理想选择。现在，深度学习技术是更有效的 NLP 技术。
-   Prolog 拥有庞大的用户和开发者社区，这意味着有许多开源库和工具可用于 Prolog 项目。
-   Prolog 可以轻松与其他编程语言集成，例如 Python、C、C++、Common Lisp 和 Java。这种与其他语言的集成使得 Prolog 成为需要结合不同语言的项目的好选择。
-   Prolog 代码简洁，这意味着需要编写的代码行数更少。此外，一些程序员发现该语言的声明式特性使其更不容易出错。

### 使用 Swi-Prolog 处理语义网、获取网页和处理 JSON

在多个方面，阅读 Tim Berners-Lee、James Hendler 和 Ora Lassila 于 2001 年发表的历史性《科学美国人》文章《语义网——一种对计算机有意义的新形式的 Web 内容将释放新可能性的革命》改变了我的生活。我花了很多时间尝试使用 Swi-Prolog 的 **semweb** 库，我发现这是尝试 RDF 最简单的方法。我们将在后面的章节中介绍开源的 Apache Jena/Fuseki RDF 数据存储和查询引擎。Common Lisp 和语义网工具公司 [Franz Inc.](https://franz.com)† 非常慷慨地资助我撰写了两本涵盖 Common Lisp、Java、Clojure 和 Scala 的语义网书籍（可从我的[网站](https://markwatson.com)‡ 下载 PDF）。撰写这些书籍直接导致我受邀在 Google 参与一个使用其知识图谱的项目。

这里我提到了如何加载 **semweb** 库，并参考了[库文档](https://www.swi-prolog.org/pldoc/doc_for?object=section(%27packages/semweb.html%27))§：

```
1 ?- use_module(library(semweb/rdf_db)).
2 ?- use_module(library(semweb/sparql_client)).
3 ?- sparql_query('select * where { ?s ?p "Amsterdam" }',
4                 Row,
5                 host('dbpedia.org'), path('/sparql/')).
```

输出是：

```
1 Row = row('http://dbpedia.org/resource/Anabaptist_riot',
2           'http://dbpedia.org/ontology/combatant') ;)
3 Row = row('http://dbpedia.org/resource/Thirteen_Years_War_(1454-1466)',
4           'http://dbpedia.org/ontology/combatant') ;)
5 Row = row('http://dbpedia.org/resource/Womens_Euro_Hockey_League',
6           'http://dbpedia.org/ontology/participant') ;)
```

Prolog 是一种灵活且通用的语言，用于编写编译器、处理文本处理等。无论使用何种编程语言，我需要的一件常见事情是从网络获取内容。这里有一个简单的示例，你可以尝试执行 HTTP GET 操作并将获取的数据回显到标准输出：

```
1 use_module(library(http/http_open)).
2 http_open('https://markwatson.com', In, []),
3   copy_stream_data(In, user_output),
4   close(In).
```

类似地，处理 JSON 数据是一项常见任务，因此这里有一个示例：

```
1 ?- use_module(library(http/json)). % to enable json_read_dict/2
2 ?- FPath = 'test.json', open(FPath, read, Stream), json_read_dict(Stream, Dicty).
```

### Python 和 Swi-Prolog 互操作

你需要安装由 Swi-Prolog 开发者支持的 Python 桥接库：

```
1 pip install swiplserver
```

我从 [Swi-Prolog 文档](https://www.swi-prolog.org/pldoc/man?section=clpfd-n-queens)* 复制了一个 Prolog 程序，用于计算如何在棋盘上放置八个皇后，使得没有皇后可以吃掉另一个皇后。这里我通过输入分号键获取另一个答案，或输入句号键停止，得到了三个结果：

*https://www.swi-prolog.org/pldoc/man?section=clpfd-n-queens

```
$ swipl

?- use_module(library(clpfd)). /* constraint satisfaction library */
true.

?- [n_queens]. /* load the file n_queens.pl */
true.

?- n_queens(8, Qs), label(Qs).
Qs = [1, 5, 8, 6, 3, 7, 2, 4] ;
Qs = [1, 6, 8, 3, 7, 4, 2, 5] ;
Qs = [1, 7, 4, 6, 8, 2, 5, 3] .
```

**n_queens.pl** 的源代码包含在本书的示例目录 **swi-prolog** 中。此示例是从 Swi-Prolog 文档中复制的。以下是使用此 Prolog 示例的 Python 代码：

```
from swiplserver import PrologMQI
from pprint import pprint

with PrologMQI() as mqi:
    with mqi.create_thread() as prolog_thread:
        prolog_thread.query("use_module(library(clpfd)).")
        prolog_thread.query("[n_queens].")
        result = prolog_thread.query("n_queens(8, Qs), label(Qs).")
        pprint(result)
        print(len(result))
```

我们可以运行此示例以查看所有 92 个可能的答案：

```
$ p n_queens.py
[{'Qs': [1, 5, 8, 6, 3, 7, 2, 4]},
 {'Qs': [1, 6, 8, 3, 7, 4, 2, 5]},
 {'Qs': [1, 7, 4, 6, 8, 2, 5, 3]},
 {'Qs': [1, 7, 5, 8, 2, 4, 6, 3]},
 {'Qs': [2, 4, 6, 8, 3, 1, 7, 5]},
 ...
]
92
```

这里我同步调用 Swi-Prolog 系统；也就是说，每次调用 **prolog_thread.query** 都会等待答案准备好。如果你也可以异步运行长时间运行的查询，请阅读[在线说明*](https://www.swi-prolog.org/pldoc/doc_for?object=section(%27packages/mqi.html%27))。

在上一个示例中，我们只是从 Python 运行了一个现有的 Prolog 程序。现在让我们看一个从 Python 脚本断言事实和 Prolog 规则的示例。首先我们看一个简单的 Prolog 规则、断言事实和将规则应用于事实的示例。我们将使用 Prolog 源文件 **family.pl**：

```
1 parent(X, Y) :- mother(X, Y).
2 parent(X, Y) :- father(X, Y).
3 grandparent(X, Z) :-
4   parent(X, Y),
5   parent(Y, Z).
```

在使用 Python 脚本之前，让我们在 Swi-Prolog REPL 中运行一个示例（在第 2 行，运行 **[family]** 加载 Prolog 源文件 **family.pl**）：

```
1 $ swipl
2 ?- [family].
3 true.
4
5 ?- assertz(mother(irene, ken)).
6 true.
7
8 ?- assertz(father(ken, ron)).
9 true.
10
11 ?- grandparent(A,B).
12 A = irene,
13 B = ron ;
14 false.
```

运行 Prolog 查询时，你可能会得到零个、一个或多个结果。结果一次打印一个。在打印结果后输入分号字符请求打印下一个结果。在打印结果后输入句号让 Prolog 系统知道你不想再看更多可用结果。当我在第 13 行第一个结果打印后输入分号字符时，Prolog 系统打印 *false*，因为没有更多可用结果。

现在我们可以编写一个 Python 脚本 **family.py**，它加载 Prolog 规则文件 **family.pl**，断言事实，运行 Prolog 查询，并将结果返回到 Python 脚本：

```
python
from swiplserver import PrologMQI
from pprint import pprint

with PrologMQI() as mqi:
    with mqi.create_thread() as prolog_thread:
        prolog_thread.query("[family].")
        print("Assert a few initial facts:")
        prolog_thread.query("assertz(mother(irene, ken)).")
        prolog_thread.query("assertz(father(ken, ron)).")
        result = prolog_thread.query("grandparent(A, B).")
        pprint(result)
        print(len(result))
        print("Assert another test fact:")
        prolog_thread.query("assertz(father(ken, sam)).")
        result = prolog_thread.query("grandparent(A, B).")
        pprint(result)
        print(len(result))
```

输出如下：

```

$ python family.py
Assert a few initial facts:
[{'A': 'irene', 'B': 'ron'}]
1
Assert another test fact:
[{'A': 'irene', 'B': 'ron'}, {'A': 'irene', 'B': 'sam'}]
2
```

Swi-Prolog 仍在积极开发中（该项目始于 1985 年）并用于新项目。如果 Prolog 编程的声明式特性吸引你，那么我敦促你花时间将 Swi-Prolog 集成到你的一个基于 Python 的项目中。

### Swi-Prolog 和 Python 深度学习互操作

Python 和 Prolog 应用程序的良好用例涉及使用 Python 代码获取和处理数据，然后将数据导入 Prolog。应用程序随后可以使用 Prolog 的推理和其他能力。

这里我们看一个简单的示例，它：

-   使用 Firebase Hacker News API 获取最新故事。
-   使用 spaCy 库基于深度学习的 NLP 模型从文章中识别人名和组织名。

+   - 以Prolog事实的形式断言，例如 organization(Name, URI)*。

我们将在后续章节深入介绍spaCy库。在本示例中，请将spaCy视为一个“黑盒”。

以下代码清单展示了Python脚本**hackernews.py**：

```python
from urllib.request import Request, urlopen
import json
from bs4 import BeautifulSoup
from pprint import pprint

from swiplserver import PrologMQI

import spacy
try:
    spacy_model = spacy.load("en_core_web_sm")
except:
    from os import system
    system("python -m spacy download en_core_web_sm")
    spacy_model = spacy.load('en_core_web_sm')

LEN = 100 # larger amount of text is more expensive for OpenAI APIs

def get_new_stories(anAgent={'User-Agent': 'PythonAiBook/1.0'}):
    req = Request("https://hacker-news.firebaseio.com/v0/newstories.json",
                  headers=anAgent)
    httpResponse = urlopen(req)
    data = httpResponse.read()
    #print(data)
    ids = json.loads(data)
    #print(ids)
    # just return the most recent 3 stories:
    return ids[0:3]

ids = get_new_stories()

def get_story_data(id, anAgent={'User-Agent': 'PythonAiBook/1.0'}):
    req = Request(f"https://hacker-news.firebaseio.com/v0/item/{id}.json",
                  headers=anAgent)
    httpResponse = urlopen(req)
    return json.loads(httpResponse.read())

def get_story_text(a_uri, anAgent={'User-Agent': 'PythonAiBook/1.0'}):
    req = Request(a_uri, headers=anAgent)
    httpResponse = urlopen(req)
    soup = BeautifulSoup(httpResponse.read(), "html.parser")
    return soup.get_text()

def find_entities_in_text(some_text):
    def clean(s):
        return s.replace('\n', ' ').strip()
    doc = spacy_model(some_text)
    return map(list, [[clean(entity.text), entity.label_] for entity in doc.ents])

import re
regex = re.compile('[^a-z_]')

def safe_prolog_text(s):
    s = s.lower().replace(' ','_').replace('&','and').replace('-','_')
    return regex.sub('', s)

for id in ids:
    story_json_data = get_story_data(id)
    #pprint(story_json_data)
    if story_json_data != None and 'url' in story_json_data:
        print(f"Processing {story_json_data['url']}\n")
        story_text = get_story_text(story_json_data['url'])
        entities = list(find_entities_in_text(story_text))
        #print(entities)
        organizations = \
            set([safe_prolog_text(name)
                 for [name, entity_type] in entities if entity_type == "ORG"])
        people = \
            set([safe_prolog_text(name)
                 for [name, entity_type] in entities if entity_type == "PERSON"])
        with PrologMQI() as mqi:
            with mqi.create_thread() as prolog_thread:
                for person in people:
                    s = f"assertz(person({person}, '{story_json_data['url']}'))."
                    #print(s)
                    try:
                        prolog_thread.query(s)
                    except:
                        print(f"Error with term: {s}")
                for organization in organizations:
                    s = f"assertz(organization({organization}, '{story_json_data['url']}'))."
                    #print(s)
                    try:
                        prolog_thread.query(s)
                    except:
                        print(f"Error with term: {s}")
                try:
                    result = prolog_thread.query("organization(Organization, URI).")
                    pprint(result)
                except:
                    print("No results for organizations.")
                try:
                    result = prolog_thread.query("person(Person, URI).")
                    pprint(result)
                except:
                    print("No results for people.")
```

以下是一些示例输出：

```
{'Organization': 'bath_and_beyond_inc',
 'URI': 'https://bedbathandbeyond.gcs-web.com/news-releases/news-release-details/be-d-bath-beyond-inc-provides-business-update'},
{'Person': 'ryan_holiday',
 'URI': 'https://www.parttimetech.io/p/what-do-you-really-want'},
{'Organization': 'nasa_satellite',
 'URI': 'https://landsat.gsfc.nasa.gov/article/now-then-landsat-u-s-mosaics/'},
{'Organization': 'nih',
 'URI': 'https://nap.nationalacademies.org/catalog/26424/measuring-sex-gender-identity-and-sexual-orientation'},
{'Organization': 'the_national_academies',
 'URI': 'https://nap.nationalacademies.org/catalog/26424/measuring-sex-gender-identity-and-sexual-orientation'},
{'Organization': 'microsoft',
 'URI': 'https://invention.si.edu/susan-kare-iconic-designer'},
{'Person': 'susan_kare',
 'URI': 'https://invention.si.edu/susan-kare-iconic-designer'},
```

后续我们将使用深度学习模型来总结文本和执行其他自然语言处理任务。这个示例可以扩展，用于定义**summary(URI, "...")**形式的Prolog项。其他应用思路可能包括使用Python脚本用于：

+   - 收集股票市场数据，为基于规则的Prolog推理器提供股票购买选择依据。
- 一个主要用Python编写的客户服务聊天机器人，可以通过使用基于Prolog的推理系统进行扩展。

### Soar认知架构

Soar*是一个灵活且通用的推理和知识管理系统，用于构建智能软件代理。Soar项目是一个经典的AI工具，并具有保持更新的优势。在我撰写本文时，Soar的GitHub仓库†几天前刚刚更新。以下是其简要历史：

Soar是一种认知架构，最初在卡内基梅隆大学开发。它是一个基于规则的系统，模拟人类认知的问题解决能力。该架构由几个相互作用的组件组成，包括产生式系统（一个基于规则的系统）、情景记忆（记住过去的经验）和工作记忆（用于当前世界状态）。

产生式系统是Soar的核心组件，负责做出决策和执行动作。它基于产生式规则的概念，即描述一个条件以及当该条件满足时要采取的动作的规则。产生式系统使用规则根据系统的当前状态做出决策和执行动作。

情景记忆是一个存储过去事件和经验信息的组件。它允许使用Soar构建的系统记住过去的事件，并利用这些信息做出影响未来世界状态的决策。工作记忆是一个存储系统当前状态信息的组件，被产生式系统用于做出决策。

Soar还包括其他几个组件，例如解释设施，允许系统解释其决策和动作；以及学习设施，允许系统从其经验中学习。

Soar是一种通用架构，可应用于广泛的任务和领域。过去，它特别适用于涉及规划、问题解决和决策的任务。它已被用于各种应用，包括机器人技术、自然语言处理和智能辅导系统。

我在最初使用Soar项目多年后撰写此材料。我准备以下材料的主要参考是John E. Laird的短文《Soar认知架构简介》‡。对于自学，您可以从Soar教程页面§开始，该页面提供了八部分教程的单独PDF文件下载、适用于Linux、Windows和macOS的二进制Soar可执行文件以及所有教程代码。

*https://soar.eecs.umich.edu/
†https://github.com/SoarGroup/Soar
‡https://arxiv.org/pdf/2205.03854.pdf
§https://soar.eecs.umich.edu/articles/downloads/soar-suite/228-soar-tutorial-9-6-0

我认为Soar很重要，因为它提出并实现了一种通用的认知架构。提醒读者：Soar学习曲线陡峭，解决实际问题有更简单的框架。稍后我们将看一个来自Soar教程的经典“积木世界”问题示例，即在桌子上移动积木，受诸如如果积木上有其他物体则不允许移动等约束。解决这个相当简单的问题大约需要400行Soar源代码。

### 背景理论

Soar认知架构（我通常简称为Soar）的设计目标是提供“固定的结构、机制和表示”*，以在广泛的任务中开发人类水平的行为。有一家名为Soar.com†的商业公司，将Soar用于商业和政府项目。

我们将在后续章节介绍强化学习‡（我通常简称为RL），但Soar和RL都支持类似的基础设施：一个模拟环境、代表环境状态的数据，以及可以在环境中执行以改变状态的可能动作。

正如我们所讨论的，Soar架构有两种主要的记忆类型：

+   - 工作记忆 - 这是指定环境当前状态的数据。环境中的动作通过修改、添加或删除来改变工作记忆中的数据。冒着过度拟人化的风险，可以将其视为人类的短期记忆。
- 产生式记忆 - 这种数据是一种产生式规则的形式，其中规则的左侧由模式组成，如果与工作记忆匹配，则执行规则右侧的动作。将这些产生式规则视为长期记忆。

Soar的工作记忆和产生式记忆都是符号数据。作为对比，深度学习中的数据是数值型的，主要是张量。这种符号数据包括目标（G）、问题空间（PS）、状态（S）和算子（O）。

Soar算子从一个状态转换到另一个状态（图片来自Soar教程）：

*https://soar.eecs.umich.edu/workshop/30/laird2.pdf
†https://try.soar.com
‡https://en.wikipedia.org/wiki/Reinforcement_learning

### 设置 Python 和 Soar 开发环境

在你的系统上安装 Soar 并创建 Python 绑定需要几分钟时间。首先克隆 [Soar GitHub 仓库*](https://github.com/SoarGroup/Soar)，然后从顶层目录运行安装脚本：

```
python scons/scons.py sml_python
```

如果你想安装所有语言绑定，请将 **sml_python** 替换为 **all**。切换到 **out** 子目录并记下目录路径。在我的系统上：

```
$ pwd
/Users/markw/SOAR/Soar/out
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/Users/markw/SOAR/Soar/out
$ export PYTHONPATH=$PYTHONPATH:/Users/markw/SOAR/Soar/out
```

我将在此展示一个简单的例子，并解释 Soar 的部分功能。完成后，你可以参考 Neha Rajan 和 Sunderrajan Srinivasan 的一篇近期论文 [探索 SOAR 中智能体的学习能力：使用八皇后问题†](https://thescipub.com/pdf/jcssp.2020.642.650.pdf)，其中包含使用 Soar 进行认知建模的完整示例和一个更复杂的例子。

### 最小化 Soar 教程

我将提供一个最小化的 Soar 介绍，稍后我们将提供一个 Python 和 Soar 互操作的示例，目的是向你介绍 Soar。如果这些材料看起来有趣，我鼓励你学习 [Soar 教程页面‡](https://soar.eecs.umich.edu/articles/downloads/soar-suite/228-soar-tutorial-9-6-0)。

Soar 支持一种规则语言，使用高效的 [Rete 算法§](https://en.wikipedia.org/wiki/Rete_algorithm)（针对大量规则进行了优化，对大型工作记忆的优化较少）。让我们看看 Soar 教程第一章（第一个 PDF 文件）中的一个示例规则：

```
1 sp {hello-world
2   (state <s> ^type state)
3 -->
4   (write |Hello World|)
5   (halt)
6 }
```

第 1 行的标记 **sp** 代表 Soar Production。规则包含在 { 和 } 中。此规则的名称是符号 **hello-world**。在教程中，你通常会看到规则名称使用字符 * 和 - 进行分隔。规则有“左侧”和“右侧”，由 --> 分隔。如果所有左侧模式都匹配工作记忆元素，则执行右侧操作。

下图来自 Soar 教程，显示了两个堆叠在一起的方块。底部的方块放在桌子上：

此图表示状态 **s1**，它是图的根节点，图中还包含名为 **b1** 和 **b2** 的方块以及名为 **t1** 的桌子。方块和桌子都有属性 ^color、^name 和 ^type。方块还有一个可选属性 ^ontop。

规则右侧操作可以修改、删除或添加工作记忆数据。例如，匹配方块 **b1** 属性值的左侧可以将其 ^ontop 属性从值 **b2** 修改为名为 **t1** 的桌子。

### 带有 Python 互操作的示例 Soar 系统

我们将在 Python 互操作示例中使用 Soar 教程中最简单的积木世界示例。在 Soar 教程的示例目录中，此示例分布在八个源文件中。我已将它们复制到本书 GitHub 仓库中的单个文件 **Soar/blocks-world/bw.soar**。

```python
import Python_sml_ClientInterface as sml

def callback_debug(mid, user_data, agent, message):
    print(message)

if __name__ == "__main__":
    soar_kernel = sml.Kernel.CreateKernelInCurrentThread()
    soar_agent = soar_kernel.CreateAgent("agent")
    soar_agent.RegisterForPrintEvent(sml.smlEVENT_PRINT, callback_debug, None) # no \n    user data
    soar_agent.ExecuteCommandLine("source bw.soar")
    run_result=soar_agent.RunSelf(50)
    soar_kernel.DestroyAgent(soar_agent)
    soar_kernel.Shutdown()
```

运行此示例：

```bash
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/Users/markw/SOAR/Soar/out
$ export PYTHONPATH=$PYTHONPATH:/Users/markw/SOAR/Soar/out
$ python bw.py
```

```
1:    0: 01 (initialize-blocks-world)
Five Blocks World - just move blocks.
The goal is to get EDBCA.
AC
DEB

2:    0: 08 (move-block)
Apply 08: move-block(C,table)P10*apply*move-block*internal
A
DEB
C

3:    0: 07 (move-block)
Apply 07: move-block(B,table)P10*apply*move-block*internal
DE
B
C
A

4:    0: 017 (move-block)
Apply 017: move-block(E,table)P10*apply*move-block*internal
D
27 B
28 C
29 A
30 E
31
32     5:   0: 025 (move-block)
33 Apply 025: move-block(D,E)P10*apply*move-block*internal
34 B
35 C
36 A
37 ED
38
39     6:   0: 027 (move-block)
40 Apply 027: move-block(C,D)P10*apply*move-block*internal
41 B
42 EDC
43 A
44
45     7:   0: 010 (move-block)
46 Apply 010: move-block(B,C)P10*apply*move-block*internal
47 EDCB
48 A
49
50     8:   0: 011 (move-block)
51 Apply 011: move-block(A,B)P10*apply*move-block*internal
52 EDCBA
53 Goal Achieved (five blocks).
54 System halted.
55 Interrupt received.This Agent halted.
```

我认为 Soar 具有历史意义，是构建大规模推理系统的大型、持续数十年研究项目的一个重要例子。

### 使用 MiniZinc 和 Python 进行约束编程

与 Soar 一样，我们对约束编程的探索将是简短的，希望通过几个例子足以向你介绍一种新的编程风格。我仍然使用约束编程，并希望你可能觉得本节中的材料有用。

虽然我试图使这些材料自成一体，但你可能希望使用 [MiniZinc Python*](https://minizinc-python.readthedocs.io/en/latest/getting_started.html) 文档作为 Python 接口的参考，以及 [MiniZinc 手册†](https://www.minizinc.org/doc-2.6.4/en/index.html) 作为 MiniZinc 语言及其在你自己项目中使用的参考。

约束编程（CP）是一种问题解决范式，涉及指定问题的约束，然后搜索满足这些约束的解决方案。MiniZinc 是一种用于约束编程的高级建模语言，允许用户以紧凑和表达性强的方式指定约束和目标。

在 MiniZinc 中，模型由一组变量和一组约束定义，这些约束限制了这些变量的可能值。变量可以是不同类型，例如整数、布尔值和集合，约束可以使用各种内置谓词和运算符指定。模型还可以包含一个目标函数，求解器尝试对其进行优化。

一旦在 MiniZinc 中定义了模型，就可以使用约束求解器进行求解，约束求解器是一个软件程序，它将模型作为输入并返回满足约束的解决方案。MiniZinc 支持多种约束求解器，包括 Gecode、Chuffed 和 OR-Tools，每种求解器都有其自身的优点和缺点。

MiniZinc 提供了一个名为“注释”的功能，允许用户向求解器指定附加信息，例如搜索解决方案的方式，或设置求解器运行的最大时间。

### MiniZinc 和 Python 的安装与设置

你需要首先安装 MiniZinc 系统。对于 macOS，这可以通过 **brew install minizinc** 完成，或者可以从 [macOS 和 Linux 的源代码安装](https://www.minizinc.org/doc-2.5.5/en/installation_detailed_linux.html)*。Python 接口可以通过 **pip install minizinc** 安装。

下图显示了带有简单约束满足问题的 MiniZincIDE：

当我在 macOS 上使用 **brew** 安装 **minizinc** 时，求解器 **coinbc** 会自动安装，因此我们在此使用它。这是 MiniZinc 源文件 **test1.mzn**，你也在上图中看到：

```
1  int: n;
2  int: m;
3  var 1..n: x;
4  var 1..n: y;
5  constraint x+y = n;
6  constraint x*y = m;
```

有几个可能的求解器可以与 MiniZinc 一起使用。当我在 macOS 上使用 *brew* 安装时，求解器“coinbc”可用。当我在 Ubuntu Linux 上安装 **sudo apt install minizinc** 时，求解器“gecode”可用。

请注意，我们没有像使用 MiniZincIDE 时那样为常量 **n** 和 **m** 设置值。相反，我们在第 7 行和第 8 行的 Python 代码中设置它们，然后调用求解器：

from minizinc import Instance, Model, Solver

coinbc = Solver.lookup("coinbc")

test1 = Model("./test1.mzn")
instance = Instance(coinbc, test1)
instance["n"] = 30
instance["m"] = 200

result = instance.solve()
print(result)
print(result["x"])
print(result["y"])

结果如下：

```
$ python test1.py
Solution(x=20, y=10, _checker='')
20
10
```

让我们看一个更复杂的例子：在美国地图上，相邻的州被涂上与其邻州不同的颜色，使得任何有共同边界的州颜色都不同。我们用整数来表示颜色，数字与颜色的对应关系并不重要。以下是 **us_states.mzn** 的部分代码：

```
int: nc = 3; %% needs to be 4 to solve this problem

var 1..nc: alabama;
var 1..nc: alaska;
var 1..nc: arizona;
var 1..nc: arkansas;
var 1..nc: california;
...
constraint alabama != florida;
constraint alabama != georgia;
constraint alabama != mississippi;
constraint alabama != tennessee;
constraint arizona != california;
constraint arizona != colorado;
constraint arizona != nevada;
constraint arizona != new_mexico;
constraint arizona != utah;
...
solve satisfy;
```

例如，第9行的语句 **constraint alabama != florida;** 意味着由于阿拉巴马州和佛罗里达州接壤，它们必须有不同的颜色索引。最初我们在第1行将允许的颜色数量设置为3，仅允许三种颜色时，此问题无解。
输出结果为：

```
$ minizinc --solver coinbc us_states.mzn
=====UNSATISFIABLE=====
```

因此我们需要超过三种颜色。让我们尝试 **int: nc = 4;**：

```
$ minizinc --solver coinbc us_states.mzn
alabama = 2;
alaska = 1;
arizona = 3;
arkansas = 4;
california = 4;
colorado = 4;
connecticut = 2;
delaware = 4;
...
```

这是一个使用该模型并从解对象中提取分配的颜色索引的Python脚本 **us_states.py**：

```
from minizinc import Instance, Model, Solver

coinbc = Solver.lookup("coinbc")

model = Model("./us_states.mzn")
instance = Instance(coinbc, model)
instance["nc"] = 4 # solve for a maximum of 4 colors

result = instance.solve()
print(result)
all_states = list(result.__dict__['solution'].__dict__.keys())
all_states.remove('_checker')
print(all_states)
for state in all_states:
    print(f" {state} \t: \t{result[state]}")
```

以下是部分输出：

```
$ python us_states.py
Solution(alabama=2, alaska=1, arizona=3, arkansas=4, california=4, colorado=4, connecticut=2, delaware=4, florida=1, georgia=4, hawaii=1, idaho=4, ... ]
alabama    :  2
alaska     :  1
arizona    :  3
arkansas   :  4
...
wisconsin  :  1
wyoming    :  3
```

### 传统符号AI总结

实际上，过去十年我的几乎所有工作都使用了深度学习，或者是语义网、关联数据与深度学习项目的组合。虽然本章内容对现代AI从业者来说是可选的，但我仍然发现使用MiniZinc进行约束编程和Prolog很有用。我包含Soar认知架构的内容，是因为我既觉得它有趣，也相信任何“真正的AI”（或通用人工智能）的未来发展都将涉及混合方法，而Soar实现中包含了许多好的思想。

# 第二部分 - 知识表示

在接下来的两章中，我们将探讨多种技术，用于编码信息和知识，以便AI系统进行自动化处理。我们将延续上一章的内容，深入探讨使用图数据存储和关系型数据库。本部分最后，我们将回顾语义网和关联数据背后的理论，并探讨一些实际应用。

我们在上一章已经触及了符号知识表示。本章及接下来的两章，我们将介绍如何使用图和关系型数据存储来组织和利用“作为数据的知识”。通常在软件开发中，我们启动任何项目时都会评估数据源、格式和模式，以及我们需要完成的操作。

AI开发类似但又不同。通常我们需要推断缺失的数据，对不确定性进行推理，并且通常需要组织数据以捕捉变化环境的特征等。在后面关于语义网和关联数据的章节中，我们将看到基于本体规则推断缺失数据的形式化方法。

## 设置使用图和关系型数据库的环境

我在工作中使用多种类型的数据存储，但为了本书的普遍目的，特别是本章，我们可以仅使用三个平台来探索有趣的想法，并为本书后面的示例奠定基础：

- Apache Jena Fuseki* 用于RDF数据存储、SPARQL查询†以及Fuseki的Web界面来探索数据集。
- Neo4j Community Edition‡ 用于基于磁盘的事务型图数据库、Cypher查询语言§以及Web界面来探索数据集。如果你愿意，也可以使用与Neo4j相当兼容的Memgraph¶。
- SQLite║ 用于事务型关系数据存储和SQL查询语言**。

下一章将详细介绍RDF和SPARQL查询语言。

从技术上讲，使用图和关系型数据库进行知识表示涉及使用图结构和关系数据模型，以结构化、计算高效且易于访问的方式表示和组织知识。

图结构是节点（也称为顶点）和连接节点的边（也称为弧）的集合。图中的每个节点和边都可以具有属性，例如标签和属性，这些属性提供有关它们所代表实体的信息。图可以用于以多种方式表示知识，例如通过语义网络和使用本体来定义术语、类、类型等。

另一方面，关系型数据库使用表格数据模型来表示知识。关系型数据库的基本构建块是表，它是行（也称为元组）和列（也称为属性）的集合。每一行代表一个实体的实例，列提供有关该实体属性的信息。实体之间的关系也可以通过外键表示，外键将一个表链接到另一个表。

结合这两种技术，知识可以表示为相互连接的实体图，其中每个实体存储在关系型数据库表中，并通过图中边表示的关系与其他实体连接。这允许对知识进行高效的查询和操作，以及集成和推理大量信息的能力。

*https://jena.apache.org/documentation/fuseki2/
†https://jena.apache.org/tutorials/sparql.html
‡https://neo4j.com/download-center/#community
§https://neo4j.com/docs/cypher-manual/current/
¶https://memgraph.com
║https://www.sqlite.org/index.html
**https://en.wikipedia.org/wiki/SQL

### Apache Jena Fuseki RDF数据存储和SPARQL查询服务器

我在工作中使用多种RDF数据存储（Franz AllegroGraph、Stardog、GraphDB和Blazegraph），但我特别喜欢Apache Jena Fuseki（我通常简称为Fuseki），因为它是开源的，它遵循RDF*和SPARQL*等新技术，并且有一个简单易用的Web界面）。我们的大部分实验将使用Python SPARQL客户端库，但你也会花时间使用Web界面来运行SPARQL查询。

RDF数据以三元组形式存在：主体、属性（或谓词）和客体。RDF有多种序列化格式，包括XML、Turtle、N1等。更多细节请参考我的书《Clojure实用AI编程》*中“语义网和知识图谱背景材料”一章（在线阅读链接）。这里我们使用可以将RDF数据作为JSON返回的客户端库和Web服务。

本章是关于准备工具以供使用。下一章我们将更深入地探讨RDF和SPARQL。

我有一个GitHub仓库，包含Fuseki、示例数据以及在一两分钟内设置和运行的说明：https://github.com/mark-watson/fuseki-semantic-web-dev-setup。你可以克隆这个仓库并在你的笔记本电脑上跟着操作，或者如果你还不确定是否想在自己的项目中使用语义网技术，也可以只阅读以下文本。

我们将在本章的几个示例中使用SPARQL查询语言，然后在下一章更深入地探讨SPARQL和其他语义网技术的使用。

**test_fuseki_client.py** 的代码清单（在 **semantic-web** 目录中）：

```
## Test client for Apache Jena Fuselki server on localhost
##
## Do git clone https://github.com/mark-watson/fuseki-semantic-web-dev-setup
## and run ./fuseki-server --file RDF/fromdbpedia.ttl /news
## in the cloned directory before running this example.

import rdflib
from SPARQLWrapper import SPARQLWrapper, JSON
from pprint import pprint

queryString = """
SELECT *
```

*https://markwatson.com/books/clojureai-site/#semantic-web

### Neo4j 社区版、Cypher 查询服务器与 Memgraph 图数据库

此处的示例使用 Neo4j。你可以[按照这些说明安装 Neo4J](https://neo4j.com/docs/operations-manual/current/installation/)* 并跟着操作，或者如果你不确定是否会在应用中使用属性图数据库，也可以只阅读示例代码和示例输出。

注意：你也可以使用与 Neo4j 大体兼容的 [Memgraph 图数据库](https://memgraph.com)†。但是，我们使用的是 Neo4J 免费社区版中包含的示例图数据库，因此如果你使用 Memgraph 来学习本材料，将需要额外做一些工作。

我们将使用一个 Python 客户端来访问 Neo4J 示例电影数据图数据库。

### 使用 Neo4j 的管理技巧和示例

阅读本节时，请打开 [Neo4J Cypher 查询语言教程网页](https://neo4j.com/developer/cypher/guide-cypher-basics/)‡ 作为参考，因为我不会在此重复那些信息。

本节的 Python 源代码可以在 **neo4j** 目录中找到。

在编写 Python 脚本向 Neo4J 创建数据时，从图中移除所有数据并验证移除情况很有用：

```
MATCH (n) DETACH DELETE n
MATCH (n) RETURN n
```

我们将使用 Neo4j 社区版内置的交互式电影数据库教程数据。我假设你已经在本地 Neo4J 副本上运行了教程，或者已经打开了 Cypher 教程。以下 Cypher 代码片段为电影《黑客帝国》创建了一个具有属性 *title*、*released year* 和 *tagline* 的电影图节点。为演员 Keanu Reeves 和 Carrie-Anne Moss 创建了两个节点，它们具有属性 *name* 和 *born*（出生年份）。最后，我们创建了两个链接，表明两位演员都出演了电影《黑客帝国》。

```
CREATE (TheMatrix:Movie
        {title:'The Matrix', released:1999,
         tagline:'Welcome to the Real World'})
CREATE (Keanu:Person {name:'Keanu Reeves', born:1964})
CREATE (Carrie:Person {name:'Carrie-Anne Moss', born:1967})
CREATE
    (Keanu)-[:ACTED_IN {roles:['Neo']}]->(TheMatrix),
    (Carrie)-[:ACTED_IN {roles:['Trinity']}]->(TheMatrix))
```

特别有用和值得注意的是，它还能为节点之间的链接定义属性。如果你在应用中使用属性图，你将从以下步骤开始：

-   记录你的应用所需的节点和链接类型，以及这些节点和链接类型将附加哪些属性。
-   编写一个 Python 加载脚本，将你的数据源转换为 Cypher **CREATE** 语句，并填充你的 Neo4J 数据库。
-   编写用于搜索、修改和删除数据的 Python 工具。
-   编写你的 Python 应用程序。

让我们继续 Cypher 教程材料，添加数据约束以确保所有电影和演员节点名称唯一：

```
CREATE CONSTRAINT FOR (n:Movie) REQUIRE (n.title) IS UNIQUE
CREATE CONSTRAINT FOR (n:Person) REQUIRE (n.name) IS UNIQUE
```

为所有电影节点按电影上映日期键建立索引：

```
CREATE INDEX FOR (m:Movie) ON (m.released)
```

这并非严格必要，但就像我们在关系型数据库中为列建立索引一样，为节点建立索引可以极大地加快查询速度。以下是来自 Neo4J 教程的一个测试查询：

```
MATCH (tom:Person {name: "Tom Hanks"})-[:ACTED_IN]->(tomHanksMovies)
RETURN tom,tomHanksMovies
```

当我在应用程序中使用来自公共 SPARQL 端点（如 DBpedia 或 Wikidata）的 RDF 数据时，我首先使用这些服务的基于 Web 的 SPARQL 客户端，找到有用的实体，手动查看为这些实体定义了哪些属性（或谓词），然后编写自定义 SPARQL 查询来获取任何特定应用所需的数据。在后面的章节中，我们将构建一个 Python 命令行工具来部分自动化此过程。

以下示例 **fuseki_cities_and_coldest_temperatures.py** 查找 20 个类型为“城市”的 DBpedia URI（我们加载到本地 Fuseki 实例中的 DBpedia 的一小部分，唯一的城市是亚利桑那州塞多纳的家乡），并为每个城市 URI 收集一些属性的数据。稍后，我们将对公共 DBpedia SPARQL 端点进行相同的查询。

```python
import rdflib
from SPARQLWrapper import SPARQLWrapper, JSON
from pprint import pprint

queryString = """
SELECT *
WHERE {
    ?city_uri
        <http://dbpedia.org/ontology/type>
        <http://dbpedia.org/resource/City> .
    ?city_uri
        <http://dbpedia.org/property/yearRecordLowF>
        ?record_year_low_temperature .
    ?city_uri
        <http://dbpedia.org/property/populationEst>
        ?population .
    ?city_uri
        <http://www.w3.org/2000/01/rdf-schema#label>
        ?dbpedia_label FILTER (lang(?dbpedia_label) = 'en') .
}
LIMIT 20
"""

sparql = SPARQLWrapper("http://localhost:3030/news")
sparql.setQuery(queryString)
sparql.setReturnFormat(JSON)
sparql.setMethod('POST')
ret = sparql.queryAndConvert()
for r in ret["results"]["bindings"]:
    pprint(r)
```

输出为：

```
$ python fuseki_cites_and_coldest_temperatures.py
{'city_uri': {'type': 'uri',
              'value': 'http://dbpedia.org/resource/Sedona,_Arizona'},
 'dbpedia_label': {'type': 'literal',
                   'value': 'Sedona, Arizona',
                   'xml:lang': 'en'},
 'population': {'datatype': 'http://www.w3.org/2001/XMLSchema#integer',
                'type': 'literal',
                'value': '10281'},
 'record_year_low_temperature': {'datatype':
                                 'http://www.w3.org/2001/XMLSchema#integer',
                                 'type': 'literal',
                                 'value': '0'}}
```

我们可以对这个示例稍作修改，以访问公共 DBPedia SPARQL 端点，而不是我们本地的 Fuseki 实例。我复制了上面的 Python 脚本，将其重命名为 **dbpedia_cities_and_coldest_temperatures.py**，只更改了 SPARQL 端点的 URI，并注释掉了设置 HTTP 方法为 POST 的行：

```python
sparql = SPARQLWrapper("http://dbpedia.org/sparql")
#sparql.setMethod('POST')
```

查询公共 DBPedia SPARQL 端点时的输出是（输出为简洁起见进行了编辑，仅显示 DBPedia 中数千个城市中的两个）：

```
$ python dbpedia_cities_and_coldest_temperatures.py
{'city_uri': {'type': 'uri',
              'value': 'http://dbpedia.org/resource/Allardt,_Tennessee'},
 'dbpedia_label': {'type': 'literal',
                   'value': 'Allardt, Tennessee',
                   'xml:lang': 'en'},
 'population': {'datatype': 'http://www.w3.org/2001/XMLSchema#integer',
                'type': 'typed-literal',
                'value': '627'},
 'record_year_low_temperature': {'datatype':
                                 'http://www.w3.org/2001/XMLSchema#integer',
                                 'type': 'typed-literal',
                                 'value': '-27'}}
{'city_uri': {'type': 'uri',
              'value': 'http://dbpedia.org/resource/Dayton,_Ohio'},
 'dbpedia_label': {'type': 'literal',
                   'value': 'Dayton, Ohio',
                   'xml:lang': 'en'},
 'population': {'datatype': 'http://www.w3.org/2001/XMLSchema#integer',
                'type': 'typed-literal',
                'value': '137644'},
 'record_year_low_temperature': {'datatype':
                                 'http://www.w3.org/2001/XMLSchema#integer',
                                 'type': 'typed-literal',
                                 'value': '-28'}}
 ...
```

我们将在下一章中使用更多的 SPARQL 查询。

### Neo4J 电影图数据库示例的 Python 客户端代码

默认情况下，并非所有链接都会显示。如果我们双击左上角的节点“Cast Away”，则该节点的所有链接都会在显示图中显示：

我们可以查询在特定时间段内创建的电影：

```
MATCH (nineties:Movie) WHERE nineties.released >= 1990 AND
                    nineties.released < 2000
RETURN nineties.title
```

以下查询返回所有与汤姆·汉克斯在任何电影中共同出演的演员姓名：

```
MATCH (tom:Person
       {name: "Tom Hanks"})-[:ACTED_IN]->(m)<-[:ACTED_IN]-(coActors)
RETURN DISTINCT coActors.name
```

这里我们使用一个内置函数来查找电影数据图中凯文·贝肯和梅格·瑞恩之间的最短路径。Cypher 图表达式 -[*]- 代表图中“凯文·贝肯”和“梅格·瑞恩”节点之间的任何路径：

```
MATCH p=shortestPath(
    (bacon:Person {name:"Kevin Bacon"})-[*]-(meg:Person {name:"Meg Ryan"})
)
RETURN p
```

这是最短路径：

以下代码清单展示了我修改过的 Neo4J 文档中的一个示例：

```
import logging, sys, os

from neo4j import GraphDatabase
from neo4j.exceptions import ServiceUnavailable

USER = 'neo4j'
PASSWORD = os.environ.get('NEO4J_AURADB_PASSWORD')

class MovieDbExample:
    "从 Neo4J Python 客户端文档复制的样板代码"

    def __init__(self, uri, user, password):
        self.driver = GraphDatabase.driver(uri, auth=(user, password))

    def close(self):
        self.driver.close()

    @staticmethod
    def enable_log(level, output_stream):
        handler = logging.StreamHandler(output_stream)
        handler.setLevel(level)
        logging.getLogger("neo4j").addHandler(handler)
        logging.getLogger("neo4j").setLevel(level)

    def find_movies(self, actor_name):
        with self.driver.session() as session:
            result = session.execute_read(self._movies_actor_is_in, actor_name)
            for row in result:
                print("Movie: {row}".format(row=row))

    @staticmethod
    def _movies_actor_is_in(tx, actor_name):
        query = (
            "MATCH (actor:Person {name: $actor_name})-[:ACTED_IN]->(movies) "
            "RETURN movies.title as title"
        )
        result = tx.run(query, actor_name=actor_name)
        return [row["title"] for row in result]

if __name__ == "__main__":
    bolt_url = "neo4j://localhost:7687"
    MovieDbExample.enable_log(logging.INFO, sys.stdout)
    MovieDbExample = MovieDbExample(bolt_url, USER, PASSWORD)
```

```
MovieDbExample.find_movies("Tom Hanks")
MovieDbExample.close()
```

对于实际应用，你将编写许多辅助函数来执行所需的 Cypher 查询。在编写一行 Python 代码之前，我建议你始终在 Neo4J Web 应用中使用测试图数据库数据进行实验，并交互式地编写所需的 Cypher 查询。一旦你有了可工作的查询，就可以基于我们刚刚查看的示例和 Neo4J Python 文档来编写 Python 客户端代码。

至此，我们对属性图的简要介绍就结束了。在我自己的工作中，我大部分工作使用语义网 RDF 图数据库，因此我们稍后将更深入地探讨 RDF 和 SPARQL 查询语言，但本书中除了在后面的示例知识图谱创建器中支持 RDF 和 Cypher 数据生成外，将不再进一步使用属性图。我个人大约 90% 的图数据工作使用 RDF，而像 Neo4J 这样的属性图大约只占 10%。

我想向你介绍属性图，因为我知道有些开发者使用属性图更容易上手。亲爱的读者，我相信花点时间尝试一下这两种方法，然后选择一种你喜欢的，是值得的。

### SQLite 关系型数据库

SQLite 数据库现在已包含在标准 Python 发行版中，因此 SQLite 是我默认的持久化数据存储。我倾向于在图数据库符合应用程序需求时，专门使用 RDF 和 SPARQL（或偶尔使用 Neo4J）。本节的示例代码可以在目录 /misc/datastores 中找到，该目录还包含我未在本书正文中介绍的 Postgres 示例。我们还将在后面的章节中，在知识图谱导航器示例中使用 SQLite 来缓存对 DBPedia 的 SPARQL 查询。

我们首先使用标准库 **sqlite3** 编写一个简单的可重用 SQLite 库，该库定义在文件 **sqlite_lib.py** 中：

```
from sqlite3 import connect, version

def create_db(db_file_path):
    "创建数据库"
    conn = connect(db_file_path)
    print(version)
    return conn.close()

def connection(db_file_path):
    "创建数据库连接"
    return connect(db_file_path)
```

```
def query(conn, sql, variable_bindings=None):
    "运行测试查询"
    cur = conn.cursor()
    status = cur.execute(sql, variable_bindings) if variable_bindings else cur.execute(sql)
    print(f"查询状态: {status}")
    return cur.fetchall()
```

这是一个测试程序 **sqlite_example.py**：

```
from sqlite_lib import create_db, connection, query

def test_sqlite_lib():
    "测试库"
    dbpath = ':memory:'
    create_db(dbpath)
    conn = connection(':memory:')
    query(conn, 'CREATE TABLE people (name TEXT, email TEXT);')
    print(query(conn,
        "INSERT INTO people VALUES ('Mark', 'mark@markwatson.com')"))
    print(query(conn,
        "INSERT INTO people VALUES ('Kiddo', 'kiddo@markwatson.com')"))
    print(query(conn, 'SELECT * FROM people'))
    print(query(conn, 'UPDATE people SET name = ? WHERE email = ?', [
        'Mark Watson', 'mark@markwatson.com']))
    print(query(conn, 'SELECT * FROM people'))
    print(query(conn, 'DELETE FROM people  WHERE name=?', ['Kiddo']))
    print(query(conn, 'SELECT * FROM people'))
    return conn.close()

test_sqlite_lib()
```

我们将在本书后面结合使用 SQLite、RDF 和 SPARQL，以及深度学习自然语言处理库。

## 语义网、关联数据和知识图谱

使用语义网和关联数据进行知识表示涉及使用网络标准和技术，以结构化、机器可读的格式表示和互联互联网上的数据。

我们将从语义网数据标准（如 RDF、RDFS 和 OWL）的教程开始。正如我们在上一章的设置示例中看到的，我们使用两种方法构建 Python 客户端：使用 Python 库 **SPARQLWrapper** 和 **rdflib**，以及使用通用 Python 库 **requests** 和 **json**。我们将更深入地探讨示例应用程序知识图谱创建器和知识图谱导航器。

语义网的范围包括互联网上所有遵循特定标准（如 RDF）的公共数据源。知识图谱可以是大规模的，如驱动谷歌和 Facebook 业务的图谱，也可以是特定于某个组织的。知识图谱可以出现在面向客户的应用程序中，也可以是内部工程基础设施的一部分。

语义网是对万维网未来的愿景，其中网络上的数据以机器可以理解、推理并用于执行任务的方式表示。它建立在现有网络之上，并被设计为向后兼容。语义网依赖于本体的使用，本体是知识领域的形式化表示，以及资源描述框架，这是一种以机器可读格式表达本体的标准。

关联数据是使用 RDF 在网络上发布和链接数据的一组最佳实践。它涉及使用 URI 来标识网络上的资源，并使用链接来连接资源。这允许创建一个相互关联的数据网络，其中每个资源都可以以机器可以理解和遵循的方式链接到其他资源。

语义网和关联数据共同提供了一个框架，用于以结构化和机器可读的格式表示和互联网络上的数据，从而实现对大量信息的集成、查询和推理。这有助于使网络上的数据对人类和机器都更易于访问和使用，从而实现更强大、更智能的应用程序和服务。

作为开发者，你可能熟悉企业级关系型和其他类型数据库的术语 *数据湖*。简单来说，像我们之前设置的 Fuseki 和 Neo4J 这样的图数据库只是实现 *数据湖* 的另一种工具，但我更喜欢使用知识图谱这个术语来指代基于 RDF/RDFS/OWL/SPARQL 的数据存储，因为它们能够推断未明确

### 概述与理论

你将学习如何执行以下操作：

- 理解 RDF 数据格式。
- 了解 SPARQL 查询的更多用例。
- 使用 Python 脚本查询远程 SPARQL 端点，如 DBPedia 和 WikiData，正如我们在上一章中所做的那样。
- 使用 SQLite 关系数据库缓存 SPARQL 远程查询，以提高效率，并构建可能间歇性访问互联网的系统。
- 快速了解 RDF、RDFS 和 OWL 推理器。

语义网旨在为软件系统提供一个庞大的链接数据集，就像万维网为人类阅读和浏览提供大量链接的网页一样。语义网就像网络一样，任何人都可以生成他们想要的任何内容。这种发布任何内容的自由之所以适用于网络，是因为我们运用理解自然语言的能力来解释我们所读到的内容——并且常常根据我们自己的知识，摒弃我们认为不正确的材料。

语义网和链接数据技术对于较少量的数据也很有用，例如包含企业信息的知识图谱。我们将进一步探讨知识图谱的用例。

语义网的核心概念是来自不同来源的数据集成和使用。正如我们即将看到的，实现语义网的工具旨在编码数据和共享来自许多不同来源的数据。

我在本书中介绍语义网，是因为我相信语义网技术与人工智能系统在收集和处理网络数据方面是互补的。随着越来越多的网页由应用程序生成（而不是简单地显示静态 HTML 文件），为人类读者生成 HTML 和为软件代理生成语义数据变得更容易。

### RDF：通用数据格式

资源描述框架（RDF）用于编码信息，而 RDF Schema（RDFS）便于使用具有不同 RDF 编码的数据，而无需将一组模式转换为另一组。稍后，使用 OWL，我们可以简单地声明一个谓词（或属性）与另一个相同；也就是说，一个谓词是另一个谓词的子谓词（例如，可以声明属性 **containsCity** 是 **containsPlace** 的子属性，因此如果某物包含一个城市，那么它也包含一个地方），等等。RDF 语句的谓词部分通常指一个属性。

RDF 数据最初编码为 XML，旨在用于自动处理。在本章中，我们将使用两种易于阅读的格式，称为“N-Triples”和“N3”。Apache Jena 可用于在所有 RDF 格式之间进行转换，因此我们不妨使用更易于阅读和理解的格式。RDF 数据由一组三元组值组成：

- 主体
- 谓词
- 客体

我使用语义网技术的一些工作涉及处理新闻报道，从文本中提取语义信息，并将其存储在 RDF 中。在本章中，当我们实现代码为知识图谱自动生成 RDF 时，我将使用这个应用领域作为示例。我处理像这样的三元组：

- 主体：新闻文章的 URL（或 URI）。
- 谓词（或属性）：像“containsPerson”这样的关系。
- 客体：像“Bill Clinton”这样的字面值或代表 Bill Clinton 的 URI。

通常，主体指代实体。在下一章中，我们将使用我们在前面章节中开发的实体识别库，从文本输入创建 RDF。

我们将使用 URI 或字符串字面值作为客体的值。我们将始终使用 URI 来表示主体和谓词。无论如何，通常更倾向于使用 URI 而不是字符串字面值。我们将看到一个这种首选用法的例子，但首先我们需要学习 N-Triple 和 N3 RDF 格式。

我认为 RDF 比编程语言、关系数据库和带模式的 XML 中的对象建模更灵活。如果我们能够动态地将新属性标记到现有数据上，那么在我们修改现有数据源时，如何防止我可能称之为“数据混乱”的情况呢？事实证明，这个问题的解决方案也是用数据编码真实语义（或意义）的解决方案：我们通常为 RDF 主体、谓词和客体使用唯一的 URI，并且通常倾向于不使用字符串字面值。谓词的定义与命名空间相关联，稍后使用 OWL，我们将声明不同命名空间中具有相同语义意义的谓词的等价性。我将尝试通过一些例子来更清楚地说明这个想法，如需进一步参考，[Wikipedia 上有一篇关于 RDF 的优秀文章](https://en.wikipedia.org/wiki/Resource_Description_Framework)。

三元组的任何部分（主体、谓词或客体）要么是 URI，要么是字符串字面值。URI 编码命名空间。例如，上一个示例中的 containsPerson 谓词可以写成：

```
http://knowledgebooks.com/ontology/#containsPerson
```

这个 URI 的第一部分被认为是此谓词“containsPerson”的命名空间。当不同的 RDF 三元组使用这个相同的谓词时，这对我们来说是一种保证，即所有使用此谓词的用户都理解相同的含义。此外，我们稍后将看到，我们可以使用 RDFS 来声明此谓词（在命名空间 http://knowledgebooks.com/ontology/ 中）与在其他数据源中使用的不同 URI 表示的谓词之间的等价性。从“人工智能”的意义上说，我们编写的软件并不像人类读者那样理解像“containsCity”、“containsPerson”或“isLocation”这样的谓词，人类读者可以通过结合对“contains”、“city”、“is”、“person”和“location”这些词的共同理解来理解它们，但对于许多有趣且有用的应用程序类型来说，只要谓词使用一致，这就可以了。我们将看到我们可以为命名空间定义缩写前缀，这使得 RDF 和 RDFS 文件更短、更易于阅读。

RDF 有许多序列化格式（在我们的 Python 示例中，我们将主要使用 JSON）：

- Turtle
- N3
- N-Triples
- NQuads
- TriG
- JSON
- JSON-LD
- RDF/XML
- RDF/JSON
- TriX
- RDF Binary

N-Triple 格式中的语句由三个 URI（两个 URI 和一个用于客体的字符串字面值）组成，后跟一个句点以结束语句。虽然语句通常在源文件中每行写一个，但它们可以跨行书写；是结尾的句点标记了语句的结束。N-Triple 格式文件的标准文件扩展名是 *.nt，N3 格式文件的标准扩展名是 *.n3。

我倾向于使用 N-Triple 格式文件作为我编写的程序将数据保存为 RDF 的输出。N-Triple 文件不使用任何缩写，每个 RDF 语句都是自包含的。我经常使用像 Jena 或 RDF4J 中的命令行命令这样的工具，将 N-Triple 文件转换为 N3 或其他格式，如果我将要读取它们甚至手动编辑它们。这里有一个使用 N3 语法的例子：

```
@prefix kb: <http://knowledgebooks.com/ontology#>

<http://news.com/201234/> kb:containsCountry "China" .
```

N3 格式在 N-Triple 格式的基础上添加了前缀（缩写）。在实践中，最好使用 URI http://dbpedia.org/resource/China 而不是字面值“China”。

这里我们看到了缩写前缀“kb:”用于我的公司 Knowledge-Books.com 本体的命名空间。RDF 语句中的第一个术语（主体）是新闻文章的 URI。第二个术语（谓词）是“kb:”命名空间中的“containsCountry”。语句中的最后一项（客体）是字符串字面值“China”。我将用英语描述这个 RDF 语句为：“URI http://news.com/201234 处的新闻文章提到了中国。”

这是一个非常简单的 N3 示例，我们将扩展它以展示 N3 表示法的附加功能。作为另一个例子，让我们看看这篇新闻文章也提到美国的情况。我们不必像这样添加一个全新的语句，而是可以使用 N3 表示法将它们组合起来。这里我们有两个独立的 RDF 语句：

```
@prefix kb: <http://knowledgebooks.com/ontology#> .

<http://news.com/201234/>
  kb:containsCountry
    <http://dbpedia.org/resource/China> .

<http://news.com/201234/>
  kb:containsCountry
    <http://dbpedia.org/resource/United_States> .
```

我们可以合并多个共享相同主体和可选相同谓词的 RDF 语句：

```
@prefix kb: <http://knowledgebooks.com/ontology#> .

<http://news.com/201234/>
  kb:containsCountry
    <http://dbpedia.org/resource/China> ,
    <http://dbpedia.org/resource/United_States> .
```

缩进和放置在单独行上是任意的——使用任何你喜欢的可读样式。我们还可以添加使用相同主体的附加谓词（我将在这里使用字符串字面值而不是 URI 作为客体，以使以下示例更简洁，但在实践中更倾向于使用 URI）：

```
@prefix kb: <http://knowledgebooks.com/ontology#> .

<http://news.com/201234/>
  kb:containsCountry "China" ,
                    "USA" .
  kb:containsOrganization "United Nations" ;
  kb:containsPerson "Ban Ki-moon" , "Gordon Brown" ,
                    "Hu Jintao" , "George W. Bush" ,
                    "Pervez Musharraf" ,
                    "Vladimir Putin" ,
                    "Mahmoud Ahmadinejad" .
```

这条单独的N3语句代表了十个独立的RDF三元组。每个定义具有相同主语和谓语的三元组部分，其宾语用逗号分隔，并以句号结尾。请注意，无论您使用何种RDF存储系统（我们将使用Jena），以XML、N-Triple或N3格式文件加载RDF都没有区别：在内部，主语、谓语和宾语三元组的存储和使用方式都是相同的。数据存储中的RDF三元组表示有向图，这些图可能并非全部相互连接。

我曾向您承诺，RDF数据存储中的数据易于扩展。举个例子，假设我们编写了一个能够阅读在线新闻文章并创建RDF数据以捕获文章中部分语义的软件。如果我们扩展程序，使其还能识别文章的发布日期，我们只需重新处理文章，并为每篇文章使用如下形式向RDF数据存储添加一个三元组：

```
@prefix kb: <http://knowledgebooks.com/ontology#> .

<http://news.com/201234/>
  kb:datePublished
    "2008-05-11" .
```

请注意，我将一条RDF语句分成了三行（第3-5行），但这本可以写在一行。第3-5行的RDF语句是合法的，RDF解析器会正确处理它。这里我们只是将日期表示为一个字符串。我们可以为表示特定日期的宾语添加一个类型：

```
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix kb: <http://knowledgebooks.com/ontology#> .

<http://news.com/201234/>
  kb:datePublished
    "2008-05-11"^^xsd:date .
```

此外，如果我们并非所有新闻文章都有日期，这通常也是可以接受的，因为在构建SPARQL查询时，您可以匹配可选模式。例如，如果您正在查找特定主题的文章，那么某些结果可能附带该文章的发布日期，而某些则没有。实际上，RDF支持类型，我们会像最后一个示例中那样使用日期类型，而不是字符串。然而，在为本章设计示例程序时，我决定简化URI的表示，并经常使用字符串字面量作为简单的Java字符串。

### 使用RDF Schema扩展RDF

RDF Schema (RDFS) 支持基于集合包含关系定义类和属性。在RDFS中，类和属性是正交的。让我们从一个使用额外命名空间的示例开始：

```
@prefix kb: <http://knowledgebooks.com/ontology#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dbo: <http://dbpedia.org/ontology/> .

<http://news.com/201234/>
  kb:containsCountry
    <http://dbpedia.org/resource/China> .

<http://news.com/201234/>
  kb:containsCountry
    <http://dbpedia.org/resource/United_States> .

<http://dbpedia.org/resource/China>
  rdfs:label "China"@en,
  rdf:type dbo:Place ,
  rdf:type dbo:Country .
```

由于语义网旨在由软件系统自动处理，因此它被编码为RDF。在实现和使用语义网时，必须解决一个问题：每个发布语义网数据的人都可以自由创建自己的RDF模式来存储数据。例如，对于新闻故事和股市数据等主题，通常没有单一的标准RDF模式定义。SKOS是一个包含标准模式的命名空间，最广泛使用的标准是schema.org。理解使用不同模式集成不同数据源的方法，有助于理解语义网应用背后的设计决策。在本章中，我经常在knowledgebooks.com命名空间中使用我自己的模式来展示您在这里看到的简单示例。当您构建自己的生产系统时，部分工作是搜索schema.org和SKOS，以便在可能的情况下使用标准命名空间和模式，因为这有助于将您的数据与网络上的其他RDF数据链接起来。当您将组织内部使用的专有知识图谱与来自WikiData和DBPedia等来源的公共开放数据链接时，使用标准模式会有所帮助。

让我们考虑一个例子：假设您本地的知识图谱提到了乔·拜登总统，那么我们可以“铸造”我们自己的URI，例如：

```
https://knowledgebooks.com/person#Joe_Biden
```

在这种情况下，本地知识图谱的用户将无法利用关联数据。例如，DBPedia和WikiData中乔·拜登的URI是：

```
https://dbpedia.org/resource/Joe_Biden
http://www.wikidata.org/entity/Q6279
```

如果您正在阅读本书的PDF副本，这两个URI都可以通过点击链接来访问。请“顺藤摸瓜”，看看这两个URI如何解析为人类可读的网页。

亲爱的读者，在告诉您始终尝试使用像上面乔·拜登示例那样的公共和标准URI之后，我现在将恢复在接下来的讨论中使用简单的虚构URI。

我们将从一个示例开始，该示例是上一节示例的扩展，也使用了RDFS。我们添加几条额外的RDF语句：

```
@prefix kb: <http://knowledgebooks.com/ontology#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

kb:containsCity rdfs:subPropertyOf kb:containsPlace .
kb:containsCountry rdfs:subPropertyOf kb:containsPlace .
kb:containsState rdfs:subPropertyOf kb:containsPlace .
```

最后三行声明了：

-   属性 **containsCity** 是 **containsPlace** 的子属性。
-   属性 **containsCountry** 是 **containsPlace** 的子属性。
-   属性 **containsState** 是 **containsPlace** 的子属性。

为什么这很有用？至少有两个原因：
您可以查询RDF数据存储中所有使用属性 **containsPlace** 的三元组，同时也能匹配属性等于 **containsCity**、**containsCountry** 或 **containsState** 的三元组。甚至可能没有任何三元组显式使用属性 **containsPlace**。

考虑一个假设的情况，您正在使用两个不同的RDF数据存储，它们使用不同的属性来命名城市：**cityName** 和 **city**。您可以将 **cityName** 定义为 **city** 的子属性，然后针对单一属性名 **city** 编写所有查询。这消除了将不同来源的数据转换为使用相同模式的必要性。您还可以使用OWL来声明属性和类的等价性。

除了提供用于描述属性和通过属性描述类成员的词汇表外，RDFS还用于逻辑推理以推断新的三元组、组合来自不同RDF数据源的数据，并允许对RDF数据存储进行有效查询。我们将在后面使用库执行SPARQL查询时看到RDFS所有这些特性的示例。

### SPARQL查询语言

我们在上一章简要介绍了SPARQL的使用。SPARQL是一种用于查询RDF数据存储的查询语言。虽然SPARQL最初可能看起来像SQL，但我们将看到一些重要的区别，例如支持RDFS和OWL推理，以及基于图而非关系的匹配操作。我们将在本节介绍SPARQL的基础知识，然后在学习如何将SPARQL查询嵌入Python应用程序时看到更多示例。

我们将使用N3格式的RDF文件 `test_data/news.n3` 作为示例。我是通过爬取news.yahoo.com网站上的路透社新闻故事并自动从文章文本中提取命名实体来自动创建此文件的。在本章中，我们使用这些示例RDF文件。

您已经看到过该文件的片段，我在此列出整个文件以供参考，已编辑以适应行宽：如果您在电脑前并在文本编辑器中打开该文件，您可能会发现 `news.n3` 文件更容易阅读，这样您就不会受限于书页所能容纳的内容：

```
@prefix kb: <http://knowledgebooks.com/ontology#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

kb:containsCity rdfs:subPropertyOf kb:containsPlace .

kb:containsCountry rdfs:subPropertyOf kb:containsPlace .

kb:containsState rdfs:subPropertyOf kb:containsPlace .

<http://yahoo.com/20080616/usa_flooding_dc_16/>
    kb:containsCity "Burlington" , "Denver" ,
                    "St. Paul" , "Chicago" ,
                    "Quincy" , "CHICAGO" ,
                    "Iowa City" ;
    kb:containsRegion "U.S. Midwest" , "Midwest" ;
    kb:containsCountry "United States" , "Japan" ;
    kb:containsState "Minnesota" , "Illinois" ,
                    "Mississippi" , "Iowa" ;
    kb:containsOrganization "National Guard" ,
                            "U.S. Department of Agriculture",
                            "White House" ,
                            "Chicago Board of Trade" ,
                            "Department of Transportation" ;
    kb:containsPerson "Dena Gray-Fisher" ,
                      "Donald Miller" ,
                      "Glenn Hollander" ,
                      "Rich Feltes" ,
                      "George W. Bush" ;
    kb:containsIndustryTerm "food inflation", "food",
                            "finance ministers" ,
                            "oil" .

<http://yahoo.com/78325/ts_nm/usa_politics_dc_2/>
```

kb:containsCity "华盛顿", "巴格达", "阿灵顿", "弗林特";
kb:containsCountry "美国", "阿富汗", "伊拉克";
kb:containsState "伊利诺伊州", "弗吉尼亚州", "亚利桑那州", "密歇根州";
kb:containsOrganization "白宫", "奥巴马政府", "伊拉克政府";
kb:containsPerson "大卫·彼得雷乌斯", "约翰·麦凯恩", "霍希亚尔·兹巴里", "巴拉克·奥巴马", "乔治·W·布什", "卡莉·菲奥莉娜";
kb:containsIndustryTerm "油价".

<http://yahoo.com/10944/ts_nm/worldleaders_dc_1/>
kb:containsCity "华盛顿";
kb:containsCountry "美国", "巴基斯坦", "伊朗伊斯兰共和国";
kb:containsState "马里兰州";
kb:containsOrganization "马里兰大学", "联合国";
kb:containsPerson "潘基文", "戈登·布朗", "胡锦涛", "乔治·W·布什", "佩尔韦兹·穆沙拉夫", "弗拉基米尔·普京", "史蒂文·库尔", "马哈茂德·艾哈迈迪-内贾德".

<http://yahoo.com/10622/global_economy_dc_4/>
kb:containsCity "圣保罗", "吉隆坡";
kb:containsRegion "中西部";
kb:containsCountry "美国", "英国", "沙特阿拉伯", "西班牙", "意大利", "印度", "法国", "加拿大", "俄罗斯", "德国", "中国", "日本", "韩国";
kb:containsOrganization "联邦储备银行", "欧盟", "欧洲中央银行", "欧盟委员会";
kb:containsPerson "李明博", "拉贾特·纳格", "路易斯·伊纳西奥·卢拉·达席尔瓦", "杰弗里·拉克尔";
kb:containsCompany "开发银行管理", "路透社", "里士满联邦储备银行";
kb:containsIndustryTerm "央行", "食品", "能源成本", "财长", "原油价格", "油价", "石油冲击", "食品价格", "财长", "油价", "石油".

请注意，在上面的 RDF 列表中，我利用了 N3 和 Turtle RDF 格式的自由语法来重新格式化数据以适应页面宽度。

我们将从一个简单的 SPARQL 查询开始，该查询针对主体（新闻文章 URL）和客体（匹配的国家），其中谓词的值等于 containsCountry。查询中的变量以问号字符开头，可以使用任何名称：

```
SELECT ?subject ?object
WHERE {
    ?subject
    <http://knowledgebooks.com/ontology#containsCountry>
    ?object .
}
```

理解当我们对示例数据应用上一个 SPARQL 查询时发生的事情非常重要。从概念上讲，会扫描示例数据中的所有三元组，保留那些三元组中谓词部分等于

```
http://knowledgebooks.com/ontology#containsCountry.
```

的三元组。

在实践中，支持 SPARQL 查询的 RDF 数据存储会对 RDF 数据进行索引，因此不需要对示例数据进行完整扫描。这类似于关系数据库，其中会创建索引以避免需要对数据库表执行完整扫描。

在实践中，当你探索像 DBpedia 或 WikiData 这样的知识图谱（它们只是非常大的 RDF 三元组集合）时，你可能会运行一个查询，并在三元组存储中发现一个有用或有趣的实体 URI，然后深入挖掘以获取有关该实体的更多信息。在本章后面的示例（知识图谱导航器）中，我们尝试使用 DBpedia 数据作为知识图谱来自动化这个探索过程。

我们将使用相同的代码来访问示例数据中的小型 RDF 语句示例，就像访问 DBpedia 或 WikiData 一样。

我们可以通过使用命名空间前缀使上一个查询更易于阅读并减少拼写错误的机会：

```
PREFIX kb: <http://knowledgebooks.com/ontology#>
SELECT ?subject ?object
WHERE {
    ?subject kb:containsCountry ?object .
}
```

我们本可以对任何其他谓词进行过滤，例如 **containsPlace**。这是另一个使用字符串字面量匹配来查找所有完全匹配文本“马里兰州”的文章的示例。

```
PREFIX kb: <http://knowledgebooks.com/ontology#>
SELECT ?subject WHERE { ?subject kb:containsState "马里兰州" . }
```

输出是：

```
http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
```

我们还可以使用正则表达式匹配部分字符串字面量：

```
PREFIX kb: <http://knowledgebooks.com/ontology#>
SELECT ?subject ?object
WHERE {
    ?subject
    kb:containsOrganization
    ?object FILTER regex(?object, "大学") .
}
```

输出是：

```
http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1
"马里兰大学"
```

我们可能想要返回所有匹配包含组织属性且客体是包含子字符串“大学”的字符串的三元组。FILTER 检查后的匹配语句与第一个模式中匹配主体的每个三元组相匹配：

```
PREFIX kb: <http://knowledgebooks.com/ontology#>
SELECT DISTINCT ?subject ?a_predicate ?an_object
WHERE {
    ?subject kb:containsOrganization ?object .
    FILTER regex(?object,"大学") .
    ?subject ?a_predicate ?an_object .
}
ORDER BY ?a_predicate ?an_object
LIMIT 10
OFFSET 5
```

当 WHERE 子句包含多个要匹配的三元组模式时，这相当于布尔“与”操作。DISTINCT 子句删除重复结果。ORDER BY 子句按字母顺序对输出进行排序：在这种情况下，首先按谓词（containsCity、containsCountry 等）排序，然后按客体排序。LIMIT 修饰符限制返回的结果数量，OFFSET 修饰符设置要跳过的匹配结果数量。

输出是：

```
http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsOrganization
    "马里兰大学" .

http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsPerson,
    "潘基文" .

http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsPerson
    "乔治·W·布什" .

http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsPerson
    "戈登·布朗" .

http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsPerson
    "胡锦涛" .

http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsPerson
    "马哈茂德·艾哈迈迪-内贾德" .

http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsPerson
    "佩尔韦兹·穆沙拉夫" .

http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsPerson
    "史蒂文·库尔" .

http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsPerson
    "弗拉基米尔·普京" .

http://news.yahoo.com/s/nm/20080616/ts_nm/worldleaders_trust_dc_1/
    http://knowledgebooks.com/ontology#containsState
    "马里兰州" .
```

我们已经完成了关于使用 SELECT 查询形式的快速教程。本章中我没有介绍其他三种查询形式：

- CONSTRUCT – 返回查询结果的新 RDF 图。
- ASK – 返回布尔值 true 或 false，指示查询是否匹配任何三元组。
- DESCRIBE – 返回包含匹配资源的新 RDF 图。

我们稍后将使用 OPTIONAL 查询形式，它允许复杂查询包含不必匹配的模式。

### OWL：网络本体语言

我们在本章中已经看到了一些使用 RDFS 定义子属性的示例。网络本体语言（OWL）扩展了 RDFS 的表达能力。我们现在来看一些 OWL 示例，然后查看 Java 单元测试的部分内容，该测试展示了三个使用 OWL 推理的 SPARQL 查询。以下 RDF 数据存储至少支持一定程度的 OWL 推理：

- ProtegeOwlApis - 与 Protege 本体编辑器兼容。
- Pellet - 描述逻辑推理器。

### OWL DL 推理器

-   Owlim - 与某些版本的 Sesame 兼容的 OWL DL 推理器。
-   Jena - 用于 Apache Jena Fuseki 的通用库。
-   OWLAPI - 一个使用许多其他库的更简单的 API。
-   Stardog - 一个商业的 OWL 和 RDF 推理系统及数据存储。
-   Allegrograph - 一个商业的 RDF+ 和 RDF 推理系统及数据存储。

OWL 比 RDFS 更具表达力，因为它支持基数、更丰富的类关系和描述逻辑（DL）推理。OWL 对类的处理方式与 Java 和 Smalltalk 等面向对象编程语言非常不同。在 OWL 中，类的实例被称为个体，类成员资格由一组属性确定，这些属性允许 DL 推理器推断个体的类成员资格（这被称为蕴含）。

在前面的示例中，我们一直在使用 RDF 文件 `news.n3`，我们将通过添加代表 RDF、RDFS 和 OWL 的新三元组来分层新的示例。我们在 `news.n3` 中看到，使用 **rdfs:subPropertyOf** 属性定义了三个三元组，以创建一个更通用的 **kb:containsPlace** 属性：

```
kb:containsCity rdfs:subPropertyOf kb:containsPlace .
kb:containsCountry rdfs:subPropertyOf kb:containsPlace .
kb:containsState rdfs:subPropertyOf kb:containsPlace .

kb:containsPlace rdf:type owl:transitiveProperty .

kbplace:UnitedStates kb:containsState kbplace:Illinois .
kbplace:Illinois kb:containsCity kbplace:Chicago .
```

我们还可以推断出：

```
kbplace:UnitedStates kb:containsPlace kbplace:Chicago .
```

我们还可以在 OWL 中对逆属性进行建模。例如，这里我们添加一个逆属性 `kb:containedIn`，将其添加到上一个列表的示例中：

```
kb:containedIn owl:inverseOf kb:containsPlace .
```

给定一个支持 OWL 的 RDF 容器，我们现在可以执行 SPARQL 查询来匹配属性 `kb:containedIn`，并在 RDF 三元组存储中“匹配”那些从未被断言但由 OWL 推理器推断出的三元组。

你应该理解类成员资格的概念，不是通过明确声明一个对象（或个体）是类的成员，而是因为个体具有可用于推断类成员资格的属性。

万维网联盟定义了三个复杂度递增的 OWL 语言版本：OWL Lite、OWL DL 和 OWL Full。OWL DL（支持描述逻辑）是使用最广泛（且推荐）的 OWL 版本。OWL Full 在计算上是不可判定的，因为它支持完整的逻辑、多重类继承以及其他可能使其在除较小问题外的所有问题上都难以计算的特性。

### 用于问答的混合深度学习和 RDF/SPARQL 应用

我们将稍微超前一点，使用两个深度学习模型（spaCy NLP 和 Transformer）与 SPARQL 查询来回答自然语言问题。我在 2001 年 1 月写了这个示例，它在社交媒体上引起了很多兴趣，后来我注意到几个项目采用了我的基本想法：

-   使用 spaCy 识别文本中的专有名词（例如，人名、地点、公司等）。
-   使用 SPARQL 查询收集描述所有已识别专有名词的文本。
-   使用一个具有两个输入的问答 Transformer 模型：用户的问题和 SPARQL 查询收集的文本。

**注意：** 这个示例现在有些过时了，因为 GPT-3（我们将在本书后面使用）和 ChatGPT 模型可以直接回答问题。尽管如此，我们在这里使用的示例非常简单且“可破解”，希望你喜欢它。

你可以在 Google Colab 上访问此示例：[Colab DBPedia Sparql Question Answering Demo*](https://colab.research.google.com/drive/1FX-0eiz2vayXsqfSB2ONuJYG8BaYpGO?usp=sharing)。

## 语义网、关联数据和知识图谱

DbPedia QA 系统.ipynb

文件 编辑 视图 插入 运行时 工具 帮助 最后编辑于 无

+ 代码 + 文本

连接 编辑

DBPedia 问答系统 版权所有 2020-2021 Mark Watson。保留所有权利。许可证：Apache 2 https://markwatson.com

```
%capture
!pip install transformers
!pip install SPARQLWrapper
!pip freeze

from transformers import pipeline

qa = pipeline(
    "question-answering",
    #model="NeuML/bert-small-cord19qa",
    model="NeuML/bert-small-cord19-squad2",
    tokenizer="NeuML/bert-small-cord19qa"
)

!pip install import spacy
!python -m spacy download en_core_web_sm
```

```
import spacy

nlp_model = spacy.load('en_core_web_sm')
```

+ 代码 + 文本

```
from SPARQLWrapper import SPARQLWrapper, JSON

sparql = SPARQLWrapper("http://dbpedia.org/sparql")

def query(query):
    sparql.setQuery(query)
    sparql.setReturnFormat(JSON)
    return sparql.query().convert()['results']['bindings']
```

这里我们安装一个预训练的深度学习模型，该模型可以在给定包含问题答案的文本的情况下回答问题。然后我们导入 spaCy NLP 库。最后，我定义了一个用于进行 SPARQL 查询的简单实用函数。

```
def entities_in_text(s):
    doc = nlp_model(s)
    ret = {}
    for [ename, etype] in [[entity.text, entity.label_] for entity in doc.ents]:
        if etype in ret:
            ret[etype] = ret[etype] + [ename]
        else:
            ret[etype] = [ename]
    return ret

def dbpedia_get_entities_by_name(name, dbpedia_type):
    sparql = "select distinct ?s ?comment where {{ ?s <http://www.w3.org/2000/01/rdf-schema#label>
    #print(sparql)
    results = query(sparql)
    return(results)

entity_type_to_type_uri = {'PERSON': '<http://dbpedia.org/ontology/Person>',
    'GPE': '<http://dbpedia.org/ontology/Place>', 'ORG':
    '<http://dbpedia.org/ontology/Organisation>'}
```

```
def QA(query_text):
    entities = entities_in_text(query_text)

    def helper(entity_type):
        ret = ""
        if entity_type in entities:
            for hname in entities[entity_type]:
                results = dbpedia_get_entities_by_name(hname, entity_type_to_type_uri[entity_type])
                for result in results:
                    ret += ret + result['comment']['value'] + " . "
        return ret

    context_text = helper('PERSON') + helper('ORG') + helper('GPE')
    print("\ncontext text:\n", context_text, "\n")

    print("Answer from transformer model:")
    print("Original query: ", query_text)
    print("Answer:")

    answer = qa({
            "question": query_text,
            "context": context_text
            })
    print(answer)
```

这里定义了两个函数。**entities_in_text** 使用 spaCy 在文本中查找实体，并返回实体和实体类型。顶层函数 **QA** 接收一个问题作为输入，查找实体，从 DBpedia 收集关于这些实体的文本，然后使用预训练的问答深度学习模型来回答输入的问题。

![](img/3c9182279deab7c6899ce25367b1a478_75_0.png)

这里我们使用顶层函数 QA 处理了几个示例问题。

### 知识图谱创建器：将文本文件转换为 Fuseki 的 RDF 数据输入数据

我将我的 **kgcreator** 命令行 Python 应用发布到了 PyPy：[https://pypi.org/project/kgcreator/](https://pypi.org/project/kgcreator/)。
GitHub 仓库是 [https://github.com/mark-watson/kgcreator](https://github.com/mark-watson/kgcreator)。

你可以使用以下命令安装我的 **kgcreator** 库：

```
pip install kgcreator
pip install spacy
python -m spacy download en_core_web_sm
```

如果你克隆了 **kgcreator** 的仓库，那么你可以使用 **test_data** 目录中的测试输入文件来运行程序，首先查看程序的命令行选项，然后在测试输入文件上运行它：

```
kgcreator --help
kgcreator --inputdir=test_data --outputfile=out.rdf --outputfileneo4j=out.cypher
```

RDF 数据和用于 Neo4J 的 Cypher 数据都会写入本地输出文件。主库文件 **kgcreator.py** 足够短，可以列出并讨论。在第 6-12 行，我们加载了一个 spaCy 英语语言模型。如果模型尚未下载，加载操作会抛出异常，然后我们下载该模型。

函数 **find_entities_in_text**（第 14-19 行）使用 spaCy 库查找人物、组织等实体。函数 **data2Rdf**（第 21-27 行）需要三个参数：文件路径的元数据、值/缩写子列表的列表，以及用于写入 RDF 数据的输出文件流。函数 **data2Cypher**（第 29-45 行）接受相同的参数，但改为以 Cypher 格式写入数据以供 Neo4J 使用：

```
from os import scandir
from os.path import splitext, exists
from pprint import pprint
import spacy

try:
    nlp_model = spacy.load('en_core_web_sm')
except:
    print("Loading spaCy model file...")
    from os import system
    system("python -m spacy download en_core_web_sm")
    nlp_model = spacy.load('en_core_web_sm')

def find_entities_in_text(some_text):

    def clean(s):
        return s.replace('\n', ' ').strip()
    doc = nlp_model(some_text)
    return map(list, [[clean(entity.text), entity.label_] for entity in doc.ents])

def data2Rdf(meta_data, entities, fout):
```

for [value, abbreviation] in entities:
    a_literal = '"' + value + '"'
    if value in v2umap:
        a_literal = v2umap[value]
    fout.write('<' + meta_data + '>\t' + e2umap[abbreviation] + '\t' +
              a_literal + ' .\n') if abbreviation in e2umap else None

def data2Cypher(meta_data, entities, fout):
    SUMMARY = "待完成"
    for [name, atype] in entities:
        if atype in e2umap:
            fout.write('CREATE (' + name.replace(" ", '_') +
                       ':CategoryType {name:' + e2umap[atype] + '})\n')
    # 首先为源URI创建一个节点：
    meta_print_name = meta_data[meta_data.index('//') + 2:]
    fout.write('CREATE (' + meta_print_name + ':News {name:"' + meta_print_name +
               '", uri: "' + meta_data + '", summary: "' + SUMMARY + '"})\n')

    for [name, atype] in entities:
        fout.write('CREATE (' + name.replace(" ", '_') + ')-[:Category]->(' + e2umap[atype] + '))\n')
        fout.write('CREATE (' + meta_print_name + ')-[:' + e2umap[atype] + ']->(' +
                   name.replace(" ", '_') + ')\n')

e2umap = {'ORG': '<https://schema.org/Organization>',
          'LOC': '<https://schema.org/location>',
          'GPE': '<https://schema.org/location>',
          'NORP': '<https://schema.org/nationality>',
          'PRODUCT': '<https://schema.org/Product>',
          'PERSON': '<https://schema.org/Person>'}
v2umap = {'IBM': '<http://dbpedia.org/page/IBM>',
          'The Wall Street Journal': '<http://dbpedia.org/page/The_Wall_Street_Journal>',
          'Banco Espirito': '<http://dbpedia.org/page/Banco_Esp%C3%ADrito_Santo>',
          'Australian Broadcasting Corporation': '<http://dbpedia.org/page/Australian_Broadcasting_Corporation>',
          'Australian Writers Guild': '<http://dbpedia.org/page/Australian_Broadcasting_Corporation>',
          'Microsoft': '<http://dbpedia.org/page/Microsoft>'}

def process_directory(directory_name, output_rdf, output_neo4j):
    with open(output_rdf, 'w') as frdf:
        with open(output_neo4j, 'w') as fneo4j:
            with scandir(directory_name) as entries:
                for entry in entries:
                    [_, file_extension] = splitext(entry.name)
                    if file_extension == '.txt':
                        check_file_name = entry.path[0:-4:None] + '.meta'
                        if exists(check_file_name):
                            process_file(entry.path, check_file_name, frdf, fneo4j)
                        else:
                            print('警告：在目录', directory_name, '中，文件', entry.path, '没有对应的 .meta 文件')

def process_file(txt_path, meta_path, frdf, fneo4j):
    print(f"** process_file txt_path={txt_path} meta_path={meta_path}")
    def read_data(text_path, meta_path):
        with open(text_path) as f:
            t1 = f.read()
        with open(meta_path) as f:
            t2 = f.read()
        return [t1, t2]

    def modify_entity_names(ename):
        return ename.replace('the ', '')

    [txt, meta] = read_data(txt_path, meta_path)
    entities = find_entities_in_text(txt)
    entities = [[modify_entity_names(e), t] for [e, t] in entities if t in
        ['NORP', 'ORG', 'PRODUCT', 'GPE', 'PERSON', 'LOC']]
    data2Rdf(meta, entities, frdf)
    data2Cypher(meta, entities, fneo4j)

# process_directory('../test_data', 'out.rdf', 'out.cypher')

字典对象 **e2umap**（定义在第47-52行）将spaCy实体类型名称映射到一个URI，例如 ‘PERSON’: ‘https://schema.org/Person’。字典对象 **v2umap**（定义在第53-61行）将常见组织的名称映射到URI。请注意，此映射可以扩展以包含额外的实体名称。如果 **v2umap** 不包含某个组织名称，则该组织将作为字符串字面量输出，而不是URI。

顶层函数 **process_directory**（第63-75行）读取输入目录中的所有文本文件，并调用我们已经讨论过的辅助函数，使用辅助函数 **process_file** 创建输出的RDF和Cypher文件。

### 旧技术：OpenCyc知识库（可选材料）

这里我们使用OpenCyc知识库的免费版本。OpenCyc已不再由Cyc公司支持（他们仍然销售商业版本）。我仍然认为这个知识库很有用，这里我们使用一个已转换为RDF数据的版本。

在将OpenCyc数据作为RDF加载到Apache Fuseki并探索数据之后，我们将使用SPARQL SERVICE操作符将本地服务器的数据与公共DBpedia知识图谱的数据结合起来。

Adam Sanchez有一个[包含OpenCyc OWL/RDF文件的GitHub仓库*](https://github.com/asanchez75/opencyc)。虽然我试图让这一节内容自成一体且有趣，但如果你想尝试最新的OpenCyc 4.0 OWL/RDF数据集，那么[下载此文件†](https://www.amazon.com/clouddrive/share/urllDhQbmeMz24TUNED3KiyzrqOlMYZ5gdLpTTSdcFR)并在你的笔记本电脑上跟着操作。

本节的材料基于我2014年写的一篇旧博客文章[在StarDog中使用OpenCyc RDF/OWL数据 ‡](https://mark-watson.blogspot.com/2014/07/using-opencyc-rdfowl-data-in-stardog.html)，该文展示了如何将OpenCyc OWL/RDF文件导入到商业RDF数据存储Stardog中。这里我使用Apache Jena/Fuseki做类似的事情，但我们将比原文更深入地探讨。

如果你下载了最新的OpenCyc OWL文件，可以通过以下方式加载：

```
./fuseki-server --file /Users/markw/OpenCyc_owl_rdf/opencyc-latest.owl /opencyc
```

正如我在博客文章中所做的那样，我们首先使用一个SPARQL查询，其中“Clinton”作为三元组中的对象，我们从这个查询中得到207个三元组：

```
SELECT ?s ?p ?o WHERE { ?s ?p ?o FILTER(REGEX(?o, "Clinton")) } LIMIT 500
```

这个三元组标识了希拉里·克林顿的OpenCyc主题：

```
<http://sw.opencyc.org/concept/Mx4rvV7SqpwpEbGdrcN5Y29ycA>
<http://sw.cyc.com/CycAnnotations_v1#label>
"HillaryClinton"@en .
```

```
SELECT ?p ?o
WHERE {
  <http://sw.opencyc.org/concept/Mx4rvV7SqpwpEbGdrcN5Y29ycA>
  ?s ?p
} LIMIT 500
```

特别有用的是匹配结果：

```
?p  ?o
<http://www.w3.org/2002/07/owl#sameAs>
  <http://dbpedia.org/resource/Hillary_Rodham_Clinton>
```

这让我们可以将OpenCyc的数据与DBPedia的数据结合起来（限制为2500个结果）。这不是一个特别好的例子，因为我们并没有真正将OpenCyc的数据与DBPedia的数据关联起来（我们稍后会合并结果），而只是执行了两个独立的查询：

```
SELECT *
WHERE {
  <http://sw.opencyc.org/concept/Mx4rvV7SqpwpEbGdrcN5Y29ycA> ?p ?o .

  SERVICE <http://dbpedia.org/sparql?timeout=30000> {
    <http://dbpedia.org/resource/Hillary_Rodham_Clinton>
      ?p_dbpedia_1
      ?o_dbpedia_1 .
    ?s_dbpedia_2
      ?p_dbpedia_2
      <http://dbpedia.org/resource/Hillary_Rodham_Clinton> .
  }
} limit 2500
```

选择了两个仅使用英语的结果（DBPedia包含许多人类语言的三元组）：

```
?p  ?o  ?p_dbpedia_1    ?o_dbpedia_1    ?s_dbpedia_2    ?p_dbpedia_2

<http://www.w3.org/2002/07/owl#sameAs>
  <http://dbpedia.org/resource/Hillary_Rodham_Clinton>
  <http://www.w3.org/2000/01/rdf-schema#label>
  "Hillary Clinton"@en
  <http://dbpedia.org/resource/American_Academy_of_Arts_and_Sciences_members>
  <http://dbpedia.org/ontology/wikiPageWikiLink>

<http://www.w3.org/2002/07/owl#sameAs>
<http://dbpedia.org/resource/Hillary_Rodham_Clinton>
<http://www.w3.org/2000/01/rdf-schema#label>
"Hillary Rodham Clinton"@en
<http://dbpedia.org/resource/Lincoln_Bedroom_for_contributors_controversy>
<http://dbpedia.org/ontology/wikiPageWikiLink>
```

如果我们不链接来自两个RDF服务的数据，那么显然最好执行两个独立的查询，然后在我们的应用程序中合并结果。
在链接OpenCyc和DBPedia的数据之前，让我们看一个Python SPARQL查询示例，该示例仅访问本地Fuseki服务器上的OpenCyc RDF数据：

```
import rdflib
from SPARQLWrapper import SPARQLWrapper, JSON
from pprint import pprint

queryString = """
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT *
WHERE {
<http://sw.opencyc.org/concept/Mx4rvV7SqpwpEbGdrcN5Y29ycA>
rdfs:label ?label
FILTER (lang(?label) = 'en') .
<http://sw.opencyc.org/concept/Mx4rvV7SqpwpEbGdrcN5Y29ycA>
<http://www.w3.org/2002/07/owl#sameAs> ?dbpedia_uri
filter(strstarts(str(?dbpedia_uri), "http://dbpedia.org/resource")) .
}
LIMIT 5
"""

sparql = SPARQLWrapper("http://localhost:3030/opencyc")
sparql.setQuery(queryString)
sparql.setReturnFormat(JSON)
sparql.setMethod('POST')
ret = sparql.queryAndConvert()
for r in ret["results"]["bindings"]:
    pprint(r)
```

输出为：

现在，让我们将OpenCyc的本地SPARQL查询结果与DBPedia中的信息关联起来。我们将上一个代码清单中的**queryString**变量值替换为：

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT *
WHERE {
    <http://sw.opencyc.org/concept/Mx4rvV7SqpwpEbGdrcN5Y29ycA>  rdfs:label ?label
    FILTER (lang(?label) = 'en') .
    <http://sw.opencyc.org/concept/Mx4rvV7SqpwpEbGdrcN5Y29ycA>
        <http://www.w3.org/2002/07/owl#sameAs> ?dbpedia_uri
        filter(strstarts(str(?dbpedia_uri), "http://dbpedia.org/resource")) .
    SERVICE <http://dbpedia.org/sparql?timeout=30000> {
        ?dbpedia_uri  ?dbpedia_property ?dbpedia_object  .
    }
}
LIMIT 4
```

输出结果为：

```
$ python opencyc_example_2.py
{'dbpedia_object': {'type': 'literal',
                    'value': 'Hillary Rodham Clinton',
                    'xml:lang': 'en'},
 'dbpedia_property': {'type': 'uri',
                      'value': 'http://www.w3.org/2000/01/rdf-schema#label'},
 'dbpedia_uri': {'type': 'uri',
                 'value': 'http://dbpedia.org/resource/Hillary_Rodham_Clinton'},
 'label': {'type': 'literal', 'value': 'Hillary Clinton', 'xml:lang': 'en'}}

{'dbpedia_object': {'type': 'literal',
                    'value': 'Hillary Clinton',
                    'xml:lang': 'ca'},
 'dbpedia_property': {'type': 'uri',
                      'value': 'http://www.w3.org/2000/01/rdf-schema#label'},
 'dbpedia_uri': {'type': 'uri',
                 'value': 'http://dbpedia.org/resource/Hillary_Rodham_Clinton'},
 'label': {'type': 'literal', 'value': 'Hillary Clinton', 'xml:lang': 'en'}}

{'dbpedia_object': {'type': 'literal',
                    'value': 'Hillary Clintonova',
                    'xml:lang': 'cs'},
 'dbpedia_property': {'type': 'uri',
                      'value': 'http://www.w3.org/2000/01/rdf-schema#label'},
 'dbpedia_uri': {'type': 'uri',
                 'value': 'http://dbpedia.org/resource/Hillary_Rodham_Clinton'},
 'label': {'type': 'literal', 'value': 'Hillary Clinton', 'xml:lang': 'en'}}
```

我们可以使用SPARQL的OPTIONAL操作符来匹配可能存在也可能不存在的数据模式。OPTIONAL是一个二元操作符，它组合了两个图模式：

```
SELECT *
WHERE {
    <http://sw.opencyc.org/concept/Mx4rvV7SqpwpEbGdrcN5Y29ycA>  rdfs:label ?label
    FILTER (lang(?label) = 'en') .
    <http://sw.opencyc.org/concept/Mx4rvV7SqpwpEbGdrcN5Y29ycA>
      <http://www.w3.org/2002/07/owl#sameAs> ?dbpedia_uri
      filter(strstarts(str(?dbpedia_uri), "http://dbpedia.org/resource")) .
    SERVICE <http://dbpedia.org/sparql?timeout=15000> {
      ?dbpedia_uri  rdfs:label ?dbpedia_label
      FILTER (lang(?dbpedia_label) = 'en') .
      OPTIONAL {
        ?dbpedia_uri  rdfs:comment ?dbpedia_comment
        FILTER (lang(?dbpedia_comment) = 'en')
      } .
    }
}
```

当我需要收集某个实体的文本信息时，我通常会在DBPedia上查找评论数据（就像我们在之前的**kgcreator**示例中所做的那样）。在这个例子中，没有英文评论，因此返回的JSON中没有评论结果：

```
$ python opencyc_example_3.py
{'dbpedia_label': {'type': 'literal',
                   'value': 'Hillary Rodham Clinton',
                   'xml:lang': 'en'},
 'dbpedia_uri': {'type': 'uri',
                 'value': 'http://dbpedia.org/resource/Hillary_Rodham_Clinton'},
 'label': {'type': 'literal', 'value': 'Hillary Clinton', 'xml:lang': 'en'}}
```

如果我们没有使用OPTIONAL操作符，那么我们就无法检索到WHERE子句中第一个模式的数据。

我们现在结束了关于使用不再更新的OpenCyc数据的讨论，接下来将在下一节中查看使用Wikidata SPARQL服务器而非DBPedia的Python代码。

### 使用Wikidata而非DBPedia的示例

Wikidata使用抽象的URI，而DBPedia使用人类可读的URI。由于Wikidata的抽象URI，我在尝试新想法时通常使用DBPedia。话虽如此，Wikidata包含更多数据。本节中的示例将帮助你开始使用Wikidata进行实验。

与DBPedia一样，从Wikidata的公共SPARQL端点[https://query.wikidata.org](https://query.wikidata.org)开始。我想通过一个SPARQL查询，引导你将抽象的URI解析为人类可读的形式：

![](img/3c9182279deab7c6899ce25367b1a478_85_0.png)

在SPARQL结果中有三个匹配的主题：

- wd:Q37156*，其URI值为 https://www.wikidata.org/wiki/Q37156。点击此链接。这是我们想要的实体，但也请尝试点击以下链接：
- wd:Q5968787†
- wd:Q19874511‡

*https://www.wikidata.org/wiki/Q37156
†https://www.wikidata.org/wiki/Q5968787
‡https://www.wikidata.org/wiki/Q19874511

这是一个使用Wikidata的简单Python程序。在这个例子中，我们进行了多次SPARQL查询：首先查找IBM的Wikidata URI，然后查找每个URI的所有**label**属性值：

```
## Test client for Wikidata SPARQL endpoint

from SPARQLWrapper import SPARQLWrapper, JSON
from pprint import pprint

queryString = """
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT *
WHERE {
  ?subject skos:altLabel "International Business Machines"@en .
}
LIMIT 4
"""

uris = []

sparql = SPARQLWrapper("https://query.wikidata.org/sparql")
sparql.setQuery(queryString)
sparql.setReturnFormat(JSON)
ret = sparql.query().convert()
for r in ret["results"]["bindings"]:
  pprint(r)
  if 'subject' in r:
    if 'value' in r['subject']:
      uri = r['subject']['value']
      print(uri)
      uris.append(uri)

queryString2 = """
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
SELECT *
WHERE {
  <A_URI> wdt:P31 ?entity_label . # wdt:P31 is instanceOf
  ?entity_label skos:altLabel ?entity_human_readable_label
    FILTER (lang(?entity_human_readable_label) = 'en') .
}
LIMIT 5
"""

def wd_helper(an_ibm_uri):
    print(f"\n *** {an_ibm_uri} ***\n")
    query = queryString2.replace("A_URI", an_ibm_uri)
    #print(query)
    sparql.setQuery(query)
    sparql.setReturnFormat(JSON)
    ret = sparql.query().convert()['results']['bindings']
    for r in ret:
        print(r['entity_human_readable_label']['value'])

for uri in uris:
    wd_helper(uri)
```

输出结果为：

```
$ python wikidata1.py
{'subject': {'type': 'uri', 'value': 'http://www.wikidata.org/entity/Q37156'}}
http://www.wikidata.org/entity/Q37156
{'subject': {'type': 'uri', 'value': 'http://www.wikidata.org/entity/Q5968787'}}
http://www.wikidata.org/entity/Q5968787
{'subject': {'type': 'uri',
            'value': 'http://www.wikidata.org/entity/Q19874511'}}
http://www.wikidata.org/entity/Q19874511

 *** http://www.wikidata.org/entity/Q37156 ***

device
hw
hardware
computer component
computer accessory

 *** http://www.wikidata.org/entity/Q5968787 ***

edifice
buildings

 *** http://www.wikidata.org/entity/Q19874511 ***

lab
research laboratory
research facility
research lab
laboratories
```

我希望你从这些材料中获得几个要点：

- 当使用像DBpedia和Wikipedia这样的公共知识图谱时，你应该首先使用公共SPARQL端点来探索数据，以了解哪些信息可能对你的项目有用。
- 编写底层库来执行SPARQL查询，并过滤和转换JSON查询结果数据，使其成为你可以轻松使用的格式。
- 在拥有数据访问和转换工具的基础之后，再编写你的应用程序。

在下一节中，我们将介绍我编写的一个用于探索知识图谱的工具。

### 知识图谱导航器：使用英语探索DBpedia

当我在应用程序中需要使用DBpedia数据时，在开始编写任何代码之前，我会使用以下工具探索可能有用的信息：

- https://dbpedia.org/sparql DBpedia SPARQL端点。
- https://dbpedia.org/fct/ OPEN LINK软件文本搜索和实体搜索。

以下示例是我努力创建的一个工具，它可以快速识别人物、地点和组织等实体，以及这些已发现实体之间的关系。
我已将kgn命令行Python应用发布到PyPy：https://pypi.org/project/kgn/。GitHub仓库是 https://github.com/mark-watson/kgn。
我们将查看一些代码片段。以下是按源文件字母顺序排列的路线图：

- cache.py 将SPARQL查询结果缓存到SQLite数据库中。
- cli.py 是顶层命令行工具。
- colorize.py 为生成的SPARQL查询着色，使其更具可读性。
- kgn.py 是知识图谱导航器的主要逻辑。
- kgnutils.py 包含一个函数，用于将文本实体名称解析为DBpedia URI。
- relationships.py 接收N个实体URI的列表，并执行详尽搜索以查找成对实体之间的关系。此代码的运行复杂度为O(N^2)，因此最好不要输入超过5或6个文本实体名称。
- sparql.py 是一组可重用的SPARQL工具。

+   - textui.py 包含用于文本用户界面的辅助函数。

这是一个相当长的示例，但如果你之前跟随过 Python + SPARQL 查询示例，那么应该能相当清楚地理解其工作原理。当我们在输入文本中识别实体时，会生成 SPARQL 查询来匹配字面实体名称。如果成功，我们就获得了输入文本中实体的 DBpedia URI，然后就可以轻松获取实体的注释文本，并使用类似以下的 SPARQL 匹配模式搜索连接任意两个实体 URI 的属性（关系）：

```
<entity_1_URI> ?p <entity_2_URI> .
```

**kgn.py** 中主应用逻辑的代码清单：

```python
from pprint import pprint
from .kgnutils import dbpedia_get_entities_by_name
from .textui import select_entities, get_query
from .relationships import entity_results_to_relationship_links
import spacy

try:
    nlp_model = spacy.load('en_core_web_sm')
except:
    print("Loading spaCy model file...")
    from os import system
    system("python -m spacy download en_core_web_sm")
    nlp_model = spacy.load('en_core_web_sm')


def entities_in_text(s):
    " use spaCY to find entity names in text "
    doc = nlp_model(s)
    ret = {}
    for [ename, etype] in [[entity.text, entity.label_] for entity in doc.ents]:
        if etype in ret:
            ret[etype] = ret[etype] + [ename]
        else:
            ret[etype] = [ename]
    return ret

entity_type_to_type_uri = {'PERSON': '<http://dbpedia.org/ontology/Person>',
    'GPE': '<http://dbpedia.org/ontology/Place>', 'ORG':
    '<http://dbpedia.org/ontology/Organisation>'}
short_comment_to_uri = {}

def shorten_comment(comment, uri):
    sc = comment[0:70:None] + '...'
    short_comment_to_uri[sc] = uri
    return sc

query = ''

def kgn():
    print("Knowledge Graph Navigator (note: only runs in a terminal)")
    while True:
        query = get_query()
        if query == 'quit' or query == 'q':
            break
        elist = entities_in_text(query)
        people_found_on_dbpedia = []
        places_found_on_dbpedia = []
        organizations_found_on_dbpedia = []
        global short_comment_to_uri
        short_comment_to_uri = {}
        for key in elist:
            type_uri = entity_type_to_type_uri[key]
            for name in elist[key]:
                dbp = dbpedia_get_entities_by_name(name, type_uri)
                for d in dbp:
                    short_comment = shorten_comment(d[1][1], d[0][1])
                    people_found_on_dbpedia.extend([name + ' || ' +
                        short_comment]) if key == 'PERSON' else None
                    places_found_on_dbpedia.extend([name + ' || ' +
                        short_comment]) if key == 'GPE' else None
                    organizations_found_on_dbpedia.extend([name + ' || ' +
                        short_comment]) if key == 'ORG' else None
        user_selected_entities = select_entities(people_found_on_dbpedia,
            places_found_on_dbpedia, organizations_found_on_dbpedia)
        uri_list = []
        for entity in user_selected_entities['entities']:
            short_comment = entity[4 + entity.index(' || '):None:None]
            uri_list.extend([short_comment_to_uri[short_comment]])
        print("\n\nEntity data:")
        pprint(user_selected_entities)
        print("\n\n")
        relation_data = (
            entity_results_to_relationship_links(uri_list))
        print('\n\nDiscovered relationship links:\n')
        for relationship in relation_data:
            print(relationship[0] + ' --> ' + relationship[2][1] +
                  ' --> ' + relationship[1])
```

这个命令行工具在 PyCharm 等 IDE 的 shell 中运行效果不佳，因此请注意第 40 行打印的提示，并在能正确渲染 Unicode 字符和彩色/样式化文本的终端窗口中运行 **kgn**。

**kgnutils.py** 的代码清单，它使用 SPARQL 查询将实体名称解析为 DBpedia URI：

```python
from .sparql import dbpedia_sparql
from .colorize import colorize_sparql

def dbpedia_get_entities_by_name(name, dbpedia_type):
    sparql = (
        'select distinct ?s ?comment {{ ?s ?p "{}"@en . ?s <http://www.w3.org/2000/01/rdf-schema#comment> ?comment . FILTER (lang(?comment) = \'en\') . ?s <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> {} . }} limit 15'
        .format(name, dbpedia_type))
    print('Generated SPARQL to get DBpedia entity URIs from a name:')
    print(colorize_sparql(sparql))
    return dbpedia_sparql(sparql)
```

**relationships.py** 的代码清单，它查找连接任意两个实体 URI 的 RDF 属性：

```python
from .sparql import dbpedia_sparql
from .colorize import colorize_sparql

def flatten(a_list):
    return [item for items in a_list for item in items]

def dbpedia_get_relationships(s_uri, o_uri):
    query = (
        "SELECT DISTINCT ?p {{ {} ?p {} . FILTER (!regex(str(?p), 'wikiPage', 'i'))\n}} LIMIT 5"
        .format(s_uri, o_uri))
    results = dbpedia_sparql(query)
    print('Generated SPARQL to get relationships between two entities:')
    print(colorize_sparql(query))
    return [r for r in flatten(results) if not r == 'p']

def entity_results_to_relationship_links(uris):
    uris = [('<' + uri + '>') for uri in uris]
    relationship_statements = []
    for e1 in uris:
        for e2 in uris:
            if not e1 == e2:
                l1 = dbpedia_get_relationships(e1, e2)
                l2 = dbpedia_get_relationships(e2, e1)
                for x in l1:
                    relationship_statements.extend([[e1, e2, x]]) if not [e1,
                        e2, x] in relationship_statements else None
                for x in l2:
                    relationship_statements.extend([[e1, e2, x]]) if not [e1,
                        e2, x] in relationship_statements else None
    return relationship_statements
```

**sparql.py** 的代码清单，这是一个用于查询 DBpedia 或 Wikidata SPARQL 服务器端点的实用程序：

```python
import requests
from .cache import fetch_result_dbpedia, save_query_results_dbpedia
wikidata_endpoint = 'https://query.wikidata.org/bigdata/namespace/wdq/sparql'
dbpedia_endpoint = 'https://dbpedia.org/sparql'


def do_query_helper(endpoint, query):
    cached_results = fetch_result_dbpedia(query)
    if len(cached_results) > 0:
        print('Using cached query results')
        return cached_results # eval(cached_results)

    params = {'query': query, 'format': 'json'}
    response = requests.get(endpoint, params=params)
    json_data = response.json()
    vars = json_data['head']['vars']
    results = json_data['results']
    if 'bindings' in results:
        bindings = results['bindings']
        qr = [[[var, binding[var]['value']] for var in vars] for binding in bindings]
        save_query_results_dbpedia(query, qr)
        return qr
    return []

def wikidata_sparql(query):
    return do_query_helper(wikidata_endpoint, query)

def dbpedia_sparql(query):
    return do_query_helper(dbpedia_endpoint, query)
```

这个用于执行 SPARQL 查询的 Python 示例代码与之前所有使用 **SPARQLWrapper** 库的示例不同。这里我使用了 Python **requests** 库。

这个程序会产生大量打印输出，因此我建议你参考我的命令行工具 **kgn** 的 GitHub 仓库 [https://github.com/mark-watson/kgn](https://github.com/mark-watson/kgn) 以获取顶层 README 文件中的示例用法。

### 语义网、关联数据和知识图谱总结

我希望你既喜欢本章内容，又能在个人或专业项目中找到一些实际用途。我倾向于使用开源的 Apache Jena/Fuseki 平台。虽然不是开源软件，但 [Ontotext GraphDB*](https://www.ontotext.com/products/graphdb/) 的免费使用版本提供了有趣的图可视化工具，你可能想尝试一下。我有时也会使用商业产品 [Franz AllegroGraph†](https://allegrograph.com) 和 [Stardog‡](https://www.stardog.com/platform)。

本章中的 Python 示例是帮助你入门的简单示例。在实际项目中，我构建了一个底层实用程序库来处理从 SPARQL 端点返回的 JSON 数据。例如，我几乎总是编写过滤器来移除文本数据中非英语的内容。这种过滤对于 Wikidata 尤其重要，因为其大多数数据都为人类书写的大多数语言进行了复制。

*https://www.ontotext.com/products/graphdb/
†https://allegrograph.com
‡https://www.stardog.com/platform

# 第三部分 - 深度学习

在接下来的两章中，我们将探讨深度学习的一些基础理论，然后通过实际示例来构建模型，包括从电子表格数据构建模型、执行自然语言处理（NLP）任务，以及利用模型从文本生成图像的乐趣。

当您阅读完本节并想了解更多关于特定深度学习架构的知识时，我推荐使用这份最新的简短描述性论文列表：https://github.com/dair-ai/ML-Papers-Explained。

## 深度学习基础

深度学习是机器学习的一个子领域，专注于设计和实现具有多层的人工神经网络（ANNs），也称为深度神经网络（DNNs）。这些网络的灵感来源于人脑的结构和功能，旨在从图像、文本和音频等大量数据中学习。

神经网络由相互连接的节点层（或神经元）组成，这些层被组织为输入层、一个或多个隐藏层和输出层。每个神经元从前一层的神经元接收输入，执行计算，并将结果传递给下一层的神经元。计算通常涉及输入与一组权重的点积以及一个激活函数，该函数是应用于结果的非线性函数。权重是网络在训练过程中学习的参数。

深度神经网络的基本构建块是人工神经元，也称为感知机，它是生物神经元的简单数学模型。感知机从其他神经元接收输入，对输入应用线性变换，然后应用非线性激活函数。

深度学习网络可以是前馈网络，其中数据从输入到输出单向流动；也可以是循环网络，其中数据可以循环流动。

深度学习架构有不同类型，例如前馈神经网络、卷积神经网络（CNNs）、循环神经网络（RNNs）和生成对抗网络（GANs）。这些架构旨在从不同类型的数据中学习特定类型的特征和模式。

深度学习模型使用大量标记数据进行训练，通常使用监督或半监督学习技术。训练过程涉及调整网络的权重以最小化损失函数，该函数衡量预测输出与真实输出之间的差异。这个过程被称为反向传播，它是一种通过将误差反向传播回网络来训练神经网络权重的算法。在我20世纪80年代写的第一本人工智能书中，我详细介绍了反向传播的实现。当我在这里撰写关于深度学习的材料时，我认为更重要的是您具备为不同应用选择合适工具的技能，而较少关注底层实现细节。我认为这体现了人工智能发展轨迹的变化，从构建工具转向使用可用工具和有时是先前训练好的模型的技能，同时将更多精力用于分析业务功能和一般应用领域。

深度学习已应用于计算机视觉、自然语言处理、语音识别等多个领域。

### 使用TensorFlow和Keras构建癌症预测模型

请[点击此链接访问Google Colab*](https://colab.research.google.com/drive/18UJ-5i6_SyfU01PptfNxvR3ZCNirrRgc?usp=sharing)查看使用TensorFlow构建威斯康星大学癌症数据集模型的示例。该Jupyter笔记本的一部分也可以在文件**deep-learning/wisconsin_data_github.py**中找到，但您需要安装Colab自动安装的所有依赖项，并且可能需要移除对TensorBoard的调用。

我们使用Python包[skimpy†](https://pypi.org/project/skimpy/)，这是一个用于从[Pandas‡](https://pandas.pydata.org)数据框创建摘要统计信息的轻量级工具。请注意，我将不加过多解释地使用Pandas数据框，因此如果您从未使用过Pandas，请复习[关于导入和使用CSV电子表格数据的教程§](https://pandas.pydata.org/docs/getting_started/intro_tutorials/02_read_write.html#min-tut-02-read-write)。其他教程是可选的。

我们使用**skimpy**库来获取数据集的信息：

```
train_uri = "https://raw.githubusercontent.com/mark-watson/cancer-deep-learning-model/master/train.csv"
test_uri = "https://raw.githubusercontent.com/mark-watson/cancer-deep-learning-model/master/test.csv"

train_df = pandas.read_csv(train_uri, header=None)

skim(train_df)
```

*https://colab.research.google.com/drive/18UJ-5i6_SyfU01PptfNxvR3ZCNirrRgc?usp=sharing
†https://pypi.org/project/skimpy/
‡https://pandas.pydata.org
§https://pandas.pydata.org/docs/getting_started/intro_tutorials/02_read_write.html#min-tut-02-read-write

skimpy摘要

**数据摘要**

| 数据框 | 值 |
| :--- | :--- |
| 行数 | 497 |
| 列数 | 10 |

**数据类型**

| 列类型 | 计数 |
| :--- | :--- |
| int64 | 10 |

**数值**

| | 缺失值 | 完整率 | 均值 | 标准差 | p0 | p25 | p75 | p100 | 直方图 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | 1 | 4.5 | 2.8 | 1 | 2 | 6 | 10 | ▇▃▁▁▁▁▁▁▁▁ |
| 1 | 0 | 1 | 3.2 | 3.1 | 1 | 1 | 5 | 10 | ▇▃▁▁▁▁▁▁▁▁ |
| 2 | 0 | 1 | 3.3 | 3 | 1 | 1 | 5 | 10 | ▇▃▁▁▁▁▁▁▁▁ |
| 3 | 0 | 1 | 2.9 | 2.9 | 1 | 1 | 4 | 10 | ▇▃▁▁▁▁▁▁▁▁ |
| 4 | 0 | 1 | 3.2 | 2.2 | 1 | 2 | 4 | 10 | ▇▃▁▁▁▁▁▁▁▁ |
| 5 | 0 | 1 | 3.6 | 3.6 | 1 | 1 | 6 | 10 | ▇▃▁▁▁▁▁▁▁▁ |
| 6 | 0 | 1 | 3.4 | 2.5 | 1 | 2 | 5 | 10 | ▇▃▁▁▁▁▁▁▁▁ |
| 7 | 0 | 1 | 2.9 | 3.1 | 1 | 1 | 4 | 10 | ▇▃▁▁▁▁▁▁▁▁ |
| 8 | 0 | 1 | 1.6 | 1.7 | 1 | 1 | 1 | 10 | ▇▃▁▁▁▁▁▁▁▁ |
| 9 | 0 | 1 | 0.36 | 0.48 | 0 | 0 | 1 | 1 | ▇▃▁▁▁▁▁▁▁▁ |

我们需要准备训练和测试数据：

```
train = train_df.values
X_train = train[:,0:9].astype(float) # 9 inputs
print("Number training examples:", len(X_train))
Y_train = train[:,-1].astype(float)  # one target output (0 for no cancer, 1 for malignant)

test = pandas.read_csv(test_uri, header=None).values
X_test = test[:,0:9].astype(float)
Y_test = test[:,-1].astype(float)
```

我们现在需要定义TensorFlow/Keras模型架构并训练模型：

```
model = Sequential()
model.add(Dense(tf.constant(15), input_dim=tf.constant(9), activation='relu'))
model.add(Dense(tf.constant(15), input_dim=tf.constant(15), activation='relu'))
model.add(Dropout(0.2)),
model.add(Dense(tf.constant(1), activation='sigmoid'))
model.summary()

model.compile(optimizer='sgd',
              loss='mse',
              metrics=['accuracy'])

logdir = os.path.join("logs", datetime.datetime.now().strftime("%Y%m%d-%H%M%S"))
callbacks = [TensorBoard(log_dir=logdir,histogram_freq=1,write_graph=True, write_images=True)]

model.fit(X_train, Y_train, batch_size=100, epochs=60, callbacks=callbacks)
```

我们使用训练好的模型对测试数据进行预测：

```
y_predict = model.predict([[4,1,1,3,2,1,3,1,1], [3,7,7,4,4,9,4,8,1]])
print("* y_predict (should be close to [[0], [1]]):", y_predict)

* y_predict (should be close to [[0], [1]]): [[0.37185097]
 [0.9584093 ]]
```

您可以将这个使用TensorFlow和Keras的示例与我们使用相同数据但使用**Scikit-learn**库的类似分类示例进行比较。

### PyTorch和JAX

除了TensorFlow/Keras，另外两个最流行的深度学习框架是[PyTorch](https://pytorch.org/tutorials/beginner/basics/intro.html)*和[JAX](https://jax.readthedocs.io/en/latest/notebooks/quickstart.html)†。

这三个框架都很流行且得到良好支持。我在TensorFlow最初发布时就开始学习深度学习，并且我至少90%的专业深度学习工作都使用TensorFlow（通常使用更易于使用的Keras API）。由于我自己的历史，我向您展示TensorFlow/Keras示例，但如果PyTorch或JAX更吸引您，那么请务必使用适合您需求的框架。

> *https://pytorch.org/tutorials/beginner/basics/intro.html
†https://jax.readthedocs.io/en/latest/notebooks/quickstart.html

## 使用深度学习进行自然语言处理

在20世纪80年代，我花了数年时间使用符号AI方法进行自然语言处理（NLP），例如增强转移网络和概念依赖理论，结果喜忧参半。对于小词汇量和小话语领域，这些技术取得了适度的成功。如今，我在工作中只使用深度学习方法进行NLP。

NLP中的深度学习是机器学习的一个分支，它利用深度神经网络来理解、解释和生成人类语言。它通过提高各种NLP任务（如文本分类、语言翻译、情感分析和自然语言生成（例如ChatGPT））的准确性，彻底改变了NLP领域。

循环神经网络（RNNs）、卷积神经神经网络（CNNs）和Transformer模型等深度学习模型已被用于在各种NLP任务上实现最先进的性能。这些模型已在大量文本数据上进行训练，这使它们能够学习人类语言中的复杂模式，并提高对单词上下文和含义的理解。

预训练模型（如BERT和GPT-3）的使用在NLP中也变得流行，我在工作中经常使用这两者。这些模型已在大量文本语料库上进行预训练，并且可以针对特定任务进行微调，这大大减少了训练派生模型所需的数据量和计算资源。

NLP中的深度学习已应用于各个行业，如聊天机器人、自动化客户服务和语言翻译服务。它也用于自然语言理解、问答和文本摘要等研究领域。

因此，NLP中的深度学习通过利用深度神经网络来理解和解释人类语言，极大地提高了各种NLP任务的性能。预训练模型的使用也使得针对特定任务微调模型变得更加容易，这导致了在工业和研究领域的广泛应用。

在过去的十年里，深度学习技术已经解决了大多数NLP问题，至少在“足够好”的工程意义上是如此。在我撰写本文时，ChatGPT模型在SAT大学入学考试的语言部分获得了80%的准确率。在本章中，我们将尝试一些有用的公共模型，这些模型可以作为付费API调用使用，在许多情况下你也可以自己运行这些模型。

### OpenAI GPT-3 API

OpenAI GPT-3（生成式预训练Transformer 3）是由OpenAI开发的先进语言处理模型。OpenAI API服务有三个通用类别：

- GPT-3，执行各种自然语言任务。
- Codex，将自然语言转换为代码。
- DALL·E，创建和编辑原创图像。

GPT-3能够生成类似人类的文本，完成语言翻译、摘要和问答等任务，以及更多。OpenAI提供GPT-3 API，允许开发者轻松地将GPT-3的功能集成到他们的应用程序中。

GPT-3 API为开发者提供了一个简单灵活的接口，以访问GPT-3的功能，如文本补全、语言翻译和文本生成。可以通过简单的API调用访问该API，并可以集成到各种应用程序中，如聊天机器人、语言翻译服务和文本摘要。

此外，OpenAI提供了许多预构建模型供开发者使用，例如GPT-3语言模型、GPT-3翻译模型和GPT-3摘要模型。这些预构建模型允许开发者快速轻松地访问GPT-3的功能，而无需训练自己的模型。

总的来说，OpenAI GPT-3 API为开发者提供了一个强大且易于使用的工具，用于将先进的语言处理功能集成到他们的应用程序中，对于希望为其项目添加自然语言处理功能的开发者来说，这可能是一个改变游戏规则的工具。

我们在这里只使用GPT-3 API。以下示例源自官方示例集cookbook示例，地址为https://github.com/openai/openai-cookbook。第一个示例使用输入文本样本调用OpenAI GPT-3 Completion API，模型完成文本（deep-learning/openai/openai-example.py）：

```python
# from OpenAI's documentation

import os

import openai

openai.api_key = os.environ.get('OPENAI_KEY')

# create a completion
input_text = "Mary went to the grocery store. She bought"
completion = openai.Completion.create(engine="davinci",
                                    prompt=input_text)

# print the completion
print(completion.choices[0].text)
```

每次运行此示例，你都会得到不同的输出。这是一次运行示例：

```
$ python openai-example.py
bread, butter, and tomatoes. She ran into some old friends, but she
```

### 使用GPT-3为K-Means聚类命名

我非常喜欢找到简单的应用示例，这些示例解决了我以前花了很多时间用其他技术解决的问题。例如，大约在2010年，我和一位客户创建了一些临时方法，为K-Means聚类赋予有意义的聚类名称。几年后，在Capital One，我的团队为专利“SYSTEM TO LABEL K-MEANS CLUSTERS WITH HUMAN UNDERSTANDABLE LABELS*”集思广益了其他技术，用于为聚类分配有意义的名称。

OpenAI的一个示例Jupyter笔记本https://github.com/openai/openai-cookbook/blob/main/examples/Clustering.ipynb使用如下文本提示优雅地解决了这个问题：

```python
f'What do the following customer reviews have in common?\n\nCustomer reviews:\n"""\n\{reviews}\n"""\n\nTheme: '
```

其中变量**reviews**包含特定聚类中连接的食谱评论。食谱聚类被命名为：

```
Cluster 0 Theme:  All of the reviews are positive and the customers are satisfied with the product they purchased.

Cluster 1 Theme:  All of the reviews are about pet food.

Cluster 2 Theme:  All of the reviews are positive and express satisfaction with the product.

Cluster 3 Theme:  All of the reviews are about food or drink products.
```

### 使用GPT-3将自然语言查询转换为SQL

我有一个长期项目，现在可以使用OpenAI GPT-3模型轻松解决，即将自然语言查询转换为SQL查询。我曾为我的Java AI书†的前两版写过一个示例（我后来删除了这个示例，因为代码难以理解）。我后来用Common Lisp重写了这个示例，并在20世纪90年代末和21世纪初的几个咨询项目中使用了这两个版本。

我建议你参考一个官方OpenAI示例https://github.com/openai/openai-cookbook/blob/main/examples/Backtranslation_of_SQL_queries.py。在我的Java和Common Lisp NLP查询示例中，我会针对数据库测试生成的SQL查询，以确保它们是合法查询等，如果你修改OpenAI的示例，我建议你也这样做。

这是一个示例查询和可用数据库表的定义：

```python
nl_query: str = "Return the name of each department that had more than 10 employees in June 2021",
eval_template: str = "{};\n-- Explanation of the above query in human readable format\n-- {}",
table_definitions: str = "# Employee(id, name, department_id)\n# Department(id, name, address)\n# Salary_Payments(id, employee_id, amount, date)\n",
```

以下是OpenAI示例的输出：

```
$ python Backtranslation_of_SQL_queries.py
SELECT department.name
FROM department
JOIN employee ON department.id = employee.department_id
JOIN salary_payments ON employee.id = salary_payments.employee_id
WHERE salary_payments.date BETWEEN '2021-06-01' AND '2021-06-30'
GROUP BY department.name
HAVING COUNT(*) > 10
```

我认为这是通过预训练模型创造性地使用深度学习的一个绝佳例子。我敦促亲爱的读者，花些时间浏览Hugging Face的示例Jupyter笔记本，看看哪些可能适用于你的开发项目。我一直觉得我的工作“站在巨人的肩膀上”，也就是说，我的工作建立在他人工作的基础上。在深度学习和大型语言模型的新时代，非常大的团队在模型和技术上工作，个人无法与之竞争，作为独立开发者或在小公司工作时，我们需要灵活且有创意地使用来自OpenAI、Hugging Face、Google、Microsoft、Meta等的资源。

### Hugging Face API

Hugging Face提供了一个广泛的预训练模型库和一组易于使用的API，允许开发者快速轻松地将NLP功能集成到他们的应用程序中。预训练模型基于最先进的Transformer架构，这些架构已在大量数据语料库上进行训练，并且可以针对特定任务进行微调，使开发者能够轻松地为其项目添加NLP功能。Hugging Face维护了一个任务页面，列出了他们支持的所有机器学习任务领域https://huggingface.co/tasks：

- 计算机视觉
- 自然语言处理

*https://patents.justia.com/patent/20210357429
†https://leanpub.com/javaai

### 音频
- 表格数据
- 多模态
- 强化学习

作为一家开源和开放模型公司，Hugging Face 是自然语言处理技术的提供商，专注于开发和提供用于自然语言处理任务的最先进预训练模型和工具。他们开发了一个预训练模型库，包括基于Transformer架构的模型，如BERT、GPT-2和GPT-3，这些模型可以针对各种任务进行微调，例如语言理解、语言翻译和文本生成。

Hugging Face 还提供了一套API，允许开发者轻松访问这些预训练模型的功能。这些API为开发者提供了一个简单灵活的接口，以访问这些模型的功能，如文本补全、语言翻译和文本生成。这使得开发者能够快速轻松地将自然语言处理能力集成到他们的应用程序中，而无需具备广泛的自然语言处理或深度学习知识。

Hugging Face API 可以通过简单的API调用访问，并通过API密钥进行身份验证。它们支持多种编程语言，如Python、Java和JavaScript，使开发者能够轻松地将其集成到应用程序中。

由于我个人的兴趣主要集中在用于处理文本数据、从文本中自动提取结构化数据以及问答系统的自然语言处理上，因此我将仅列出他们的自然语言处理任务类型：

![](img/3c9182279deab7c6899ce25367b1a478_103_0.png)

### 共指消解：使用 Hugging Face API 将文本中的代词解析为专有名词

你可以在 **PythonPracticalAIBookCode/deep-learning/huggingface_apis/hf-coreference.py** 中找到这个示例脚本：

```python
import json
import requests
import os
from pprint import pprint

# NOTE: Hugging Face does not have a direct anaphora resolution model, so this
#       example is faking it using masking with a BERT model.

HF_API_TOKEN = os.environ.get('HF_API_TOKEN')
headers = {"Authorization": f"Bearer {HF_API_TOKEN}"}
API_URL = "https://api-inference.huggingface.co/models/bert-base-uncased"

def query(payload):
    data = json.dumps(payload)
    response = requests.request("POST", API_URL, headers=headers, data=data)
    return json.loads(response.content.decode("utf-8"))

data = query("John Smith bought a car. [MASK] drives it fast.")

pprint(data)
```

以下是示例输出（我仅显示了每个查询中得分最高的结果）：

```
$ python hf-coreference.py
[{'score': 0.9037206768989563,
  'sequence': 'john smith bought a car. he drives it fast.',
  'token': 2002,
  'token_str': 'he'},
 {'score': 0.015135547146201134,
  'sequence': 'john smith bought a car. john drives it fast.',
  'token': 2198,
  'token_str': 'john'}]
```

### GPT-2 Hugging Face 文档

[Hugging Face GPT2 模型的文档页面](https://huggingface.co/docs/transformers/model_doc/gpt2)包含许多使用其GPT2模型进行分词和其他自然语言处理任务的示例。

### 从文本中回答问题

我们已经在 *语义网、链接数据和知识图谱* 章节的 *用于问答的混合深度学习和RDF/SPARQL应用* 部分看到了一个Jupyter Notebook示例，该示例使用了Hugging Face的 **NeuML/bert-small-cord19-squad2** 模型，利用大段上下文文本来回答问题。

### 使用 Hugging Face API 计算句子的语义相似度

给定一个句子列表，我们可以为每个句子计算句子嵌入。任何新句子都可以通过计算其嵌入并找到最接近的余弦相似度匹配来进行匹配。文件 **hf-sentence_similarities.py** 的内容：

```python
import json
import requests
import os
from pprint import pprint

HF_API_TOKEN = os.environ.get('HF_API_TOKEN')
headers = {"Authorization": f"Bearer {HF_API_TOKEN}"}
API_URL = "https://api-inference.huggingface.co/models/sentence-transformers/all-MiniLM-L6-v2"

def query(payload):
    data = json.dumps(payload)
    response = requests.request("POST", API_URL, headers=headers, data=data)
    return json.loads(response.content.decode("utf-8"))
data = query(
    {
        "inputs": {
            "source_sentence": "That is a happy person",
            "sentences": ["That is a happy dog", "That is a very happy person", "Today is a sunny day"],
        }
    }
)
```

以下是示例输出：

```
$ python hf-sentence_similarities.py
[0.6945773363113403, 0.9429150819778442, 0.2568760812282562]
```

这里我们使用的是免费的Hugging Face API之一。在本章的最后，我们将使用一个替代的句子嵌入模型，你可以轻松地在你的笔记本电脑上运行它。

### 在笔记本电脑上使用预训练的 Hugging Face 模型总结文本

对于大多数Hugging Face预训练模型，你可以通过API调用在Hugging Face服务器上运行它们，或者使用 **transformers** 库下载并在你的笔记本电脑上运行模型。下载的模型和相关文件大小略小于两GB。一旦模型下载到本地文件系统的 ~/.cache/huggingface 目录，你就可以再次使用该模型而无需重新下载。

```python
from transformers import pipeline
from pprint import pprint

summarizer = pipeline("summarization", model="facebook/bart-large-cnn")

text = "The President sent a request for changing the debt ceiling to Congress. The \npresident might call a press conference. The Congress was not oblivious of what the Supreme Court's majority had ruled on budget matters. Even four Justices had found nothing to criticize in the President's requirement that the Federal Government's four-year spending plan. It is unclear whether or not the President and Congress can come to an agreement before Congress recesses for a holiday. There is major disagreement between the Democratic and Republican parties on spending."

results = summarizer(text, max_length=60)[0]
print("".join(results['summary_text']))
```

以下是一些示例输出：

```
$ python hf-summarization.py
The President sent a request for changing the debt ceiling to Congress. The Congress was not oblivious of what the Supreme Court's majority had ruled on budget matters.
Even four Justices had found nothing to criticize in the President's requirement that the Federal Government's four-year spending plan be changed
```

### 使用 Hugging Face API 进行零样本分类

零样本分类模型的工作原理是指定你希望分配给输入文本的分类标签。在这个例子中，我们要求模型将文本分类为以下类别之一：'退款'、'常见问题'、'法律'。通常，对于文本分类应用，我们需要使用我们感兴趣的各类别文本示例来预训练模型。使用Meta/Facebook的预训练零样本模型 **bart-large-mnli** 则不需要这项额外的工作：

```python
import json
import requests
import os
from pprint import pprint

HF_API_TOKEN = os.environ.get('HF_API_TOKEN')
headers = {"Authorization": f"Bearer {HF_API_TOKEN}"}
API_URL = "https://api-inference.huggingface.co/models/facebook/bart-large-mnli"

def query(payload):
    data = json.dumps(payload)
    response = requests.request("POST", API_URL, headers=headers, data=data)
    return json.loads(response.content.decode("utf-8"))
data = query(
    {
        "inputs": "Hi, I recently bought a device from your company but it is not working as advertised and I would like to get reimbursed!",
        "parameters": {"candidate_labels": ["refund", "legal", "faq"]},
    }
)
pprint(data)
```

以下是一些示例输出：

```
$ python hf-zero_shot_classification.py
{'labels': ['refund', 'faq', 'legal'],
 'scores': [0.877787709236145, 0.10522633045911789, 0.01698593981564045],
 'sequence': 'Hi, I recently bought a device from your company but it is not '
             'working as advertised and I would like to get reimbursed!'}
```

### 使用 Transformer 模型比较句子的相似度

虽然我使用OpenAI和HuggingFace来处理我使用的大多数预训练自然语言处理模型，但我最近在一个快速工作项目中使用了来自[Ubiquitous Knowledge Processing Lab](https://www.informatik.tu-darmstadt.de/ukp/ukp_home/index.en.jsp)的句子相似度Transformer模型，他们用于查找相似句子的库支持简单易用。这个模型是用PyTorch编写的。以下是他们的一个示例，为本书稍作修改：

```python
# pip install sentence_transformers
# The first time this script is run, the sentence_transformers library will
# download a pre-trained model.

# This example is derived from examples at https://www.sbert.net/docs/quickstart.html

from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer('all-MiniLM-L6-v2')

sentences = ['The IRS has new tax laws.',
             'Congress debating the economy.',
             'The politician fled to South America.',
             'Canada and the US will be in the playoffs.',
             'The cat ran up the tree',
             'The meal tasted good but was expensive and perhaps not worth the price']

#Sentences are encoded by calling model.encode()
sentence_embeddings = model.encode(sentences)

#Compute cosine similarity between all pairs
cos_sim = util.cos_sim(sentence_embeddings, sentence_embeddings)

#Add all pairs to a list with their cosine similarity score
all_sentence_combinations = []
```

### 深度学习自然语言处理总结

在本示例及前面的章节中，我们已经看到了深度学习在自然语言处理（NLP）方面的诸多有效应用实例。我从事其他NLP方法的研究已有25年，亲爱的读者，请相信我的判断：深度学习已经彻底革新了NLP领域。对于几乎所有实际的NLP应用，来自Hugging Face和OpenAI等组织的深度学习库和模型都应是您首要考虑的选择。

# 第四部分 - 图像生成、强化学习与推荐系统概述

本书的最后一部分涵盖了三个重要主题的概述，我将进行简要介绍，或许在下一版中会补充更多内容。

## 图像生成概述

我在工作中从未使用过深度学习进行图像生成，但我喜欢尝试各种代码和模型示例，以及像DALL·E这样的现成网络应用。我们将使用Brett Kuprel的[Mini-Dalle模型*](https://github.com/kuprel/min-dalle) GitHub仓库，这是一个将DALL·E Mini精简后移植到PyTorch的版本。
您可以直接在[Google Colab†](https://colab.research.google.com/drive/1FxTaCCVtLWUfvHKvcgnwAerJtq5a6KSX?usp=sharing)上运行此示例。以下是该笔记本中示例代码的清单：

```
!pip install min-dalle

import os

from IPython.display import display, update_display
import torch
from min_dalle import MinDalle

dtype = "float32"

model = MinDalle(
    dtype=getattr(torch, dtype),
    device='cuda',
    is_mega=True,
    is_reusable=True
)

directory = "/content"

for root, subdirectories, files in os.walk(directory):

    for filename in files:
        if filename.endswith(".png"):
            path_img = os.path.join(root, filename)
            os.remove(path_img)

text = "parrot sitting on old man's shoulder"

image_stream = model.generate_image_stream(
    text=text,
    seed=-123,
    grid_size=2,
    progressive_outputs=True,
    is_seamless=False,
    temperature=1.5,
    top_k=int(256),
    supercondition_factor=float(12)
)

for image in image_stream:
    display(image, display_id=1)
    # optional:
    image.save("./"+text.replace(" ", "_")+".png")
```

*https://github.com/kuprel/min-dalle
†https://colab.research.google.com/drive/1FxTaCCVtLWUfvHKvcgnwAerJtq5a6KSX?usp=sharing

首次运行此代码时，预训练模型文件将被下载。我们在第11-16行创建了一个类实例。如果**is_mega**为true，则会构建一个更大的模型。如果**is_reusable**为true，则会重用同一模型来生成更多图像。

第27行设置的示例提示文本“parrot sitting on old man’s shoulder”可以更改为任何您想尝试的内容。

您可以尝试更改温度（增加以获得更多随机性并与训练示例产生差异）、随机种子和文本提示。这是一个生成的包含四张图像的图像（因为我们设置输出图像网格大小为2）：

![](img/3c9182279deab7c6899ce25367b1a478_113_0.png)

我将上述图像尺寸缩小了四倍，以保持本电子书的大小相对较小。当您运行此示例时，您将获得更高分辨率的图像。

即使不更改随机种子或参数，您也会得到不同的结果。这是我在Google Colab上第二次运行此示例的输出样本：

![](img/3c9182279deab7c6899ce25367b1a478_114_0.png)

我也将最后一张图像的尺寸缩小了四倍，以便包含在本章中。
GitHub仓库中的三个Python模型文件总共约600行代码，使其成为一个相当简短的完整注意力网络/Transformer示例。我们不会在此详细讲解代码，但如果您对实现感兴趣，请在阅读[模型代码†](https://github.com/kuprel/min-dalle/tree/main/min_dalle/models)之前，先阅读OpenAI的原始论文[Zero-Shot Text-to-Image Generation*](https://arxiv.org/abs/2102.12092)。

### 图像生成推荐阅读

该示例程序足够小，可以在Google Colab或您的笔记本电脑上运行（如果您使用的GPU显存小于16G，可能需要将**top_k=int(256)**的值降低到128）。

您可以从[https://openai.com/blog/dall-e/](https://openai.com/blog/dall-e/)获取更多关于DALL-E和DALL·E 2的信息。使用OpenAI的DALL·E网络服务，您将获得质量高得多的图像。

我们在此不会介绍StyleGAN（由NVIDIA的研究人员创建），因为在我撰写本章时，它几乎是两年前的技术了，但我建议您使用[TensorFlow/Keras StyleGAN示例](https://keras.io/examples/generative/stylegan/)进行实验。StyleGAN可以逐步提高图像的分辨率。StyleGAN还可以混合多张图像的风格来创建新图像。

*https://keras.io/examples/generative/stylegan/

## 强化学习概述（可选材料）

强化学习已应用于机器人、游戏、推荐系统等多个领域。强化学习（RL）是一个广泛的主题，我们只涵盖我自己使用的RL方面。

这是本书的一个共同主题：如果我不喜欢某个主题，或者我没有太多实践经验，我通常不会写它，或者只是简要提及并提供进一步学习的参考资料。我在专业上使用RL的经验有限，主要是几年前在Capital One的一个项目，这里我将引导您走上我在参与该项目之前所走的相同学习路径。

### 概述

强化学习是一种机器学习类型，关注在动态和不确定环境中的决策。RL使用智能体的概念，智能体通过采取行动并以奖励或惩罚的形式接收反馈来与其环境交互。智能体的目标是学习一个策略，该策略是从环境状态到行动的映射，目标是最大化随时间的预期累积奖励。

RL有几个关键组成部分：

- 环境：智能体与之交互的系统或“世界”。
- 智能体：根据其当前状态、当前环境及其策略选择行动的决策者。
- 状态：当前环境、智能体的参数和训练策略的表示，以及可能环境中其他智能体的可见行动。
- 行动：智能体做出的决策。
- 奖励：智能体因其行动而收到的标量反馈值。

强化学习算法可分为两大类：基于值的和基于策略的。在基于值的RL中，智能体学习不同状态或状态-行动对的值估计，然后用于确定最优策略。相比之下，在基于策略的RL中，智能体直接学习策略，而不估计状态或状态-行动对的值。

强化学习可以使用不同的技术实现，例如Q-learning、SARSA、DDPG、A2C、PPO等。其中一些技术是基于模型的，这意味着智能体使用环境模型来模拟不同行动的效果并提前规划。其他则是无模型，这意味着智能体直接从环境中获得的奖励和状态转移中学习。

如果你喜欢本章的概述内容，我建议你考虑投入时间学习由Martha和Adam White教授的Coursera强化学习专项课程 https://www.coursera.org/learn/fundamentals-of-reinforcement-learning*。Coursera上有50多门强化学习课程†。在我开始Capital One的强化学习项目之前，我学习了Martha和Adam White教授的课程。

我最喜欢的强化学习书籍是Richard Sutton和Andrew Barto所著的《强化学习导论（第二版）》，可以在 http://www.incompleteideas.net/book/the-book-2nd.html 免费在线阅读。他们最初用Common Lisp编写了书中的示例，但大部分代码已有Python重写版本。示例的Common Lisp代码在这里‡。张尚同将书中的示例翻译成了Python，可在此处找到§。Martha和Adam White的Coursera课程使用这本书作为参考。

强化学习的核心思想是，我们训练一个软件智能体与环境交互并改变环境，其依据是智能体对当前行动效用的预期，即这些行动能在未来提升成功指标。在编写智能体时，存在一种张力：是简单地重复使用过去证明有用的行动，还是积极探索环境中的新行动。我们将介绍一些关于此的有趣形式化方法。

为强化学习训练智能体提供训练环境有两种通用方法：现实世界中的物理设备或模拟环境。本书不是关于机器人的，因此我们采用第二种方法。

对强化学习问题进行建模的最终目标是计算一个策略，该策略可用于在与训练环境相似的环境中控制智能体。在时间**t**的模型中，我们有一个给定的状态State<sub>t</sub>。强化学习策略可以在训练期间和生产环境中持续更新。一个策略在给定State<sub>t</sub>时，计算出要执行的Action<sub>t</sub>，并将状态更改为State<sub>t+1</sub>。

### 可用的强化学习工具

对于强化学习的初步实验，我建议遵循我在工作中使用强化学习之前所走过的相同路径：

- 使用OpenAI Gym库的一个维护分支 [Gymnasium¶](https://github.com/Farama-Foundation/Gymnasium)。
- 学习Martha和Adam White的Coursera课程。
- 阅读Sutton/Barto的强化学习书籍及其配套的Common Lisp或Python示例。

最初的OpenAI RL Gym是一个很好的入门环境，适合简单的环境和示例，但我在自学中进展不大。强化学习Coursera课程很好地概述了理论和实践，然后我在项目开始前尽可能多地学习了Sutton/Barto的内容。

### 强化学习小结

亲爱的读者，请原谅本概述章节的简短。我可能会在本书的下一版中用几个例子重写本章。我将本章标记为可选材料，因为我觉得大多数读者将有限的学习时间投入到理解如何使用深度学习和预训练模型上会更有收获。

## 推荐系统概述

推荐系统是一种信息过滤系统，它利用历史数据（如过去的用户行为或交互）来预测用户对某些物品或产品的兴趣可能性。例如应用：如果一个产品网站有10万种产品，这对客户来说太多了，无法一一浏览。基于客户的过去购买记录、寻找具有相似购买行为的客户等，就有可能过滤展示给客户的产品。

编写推荐系统是几乎所有向客户销售产品的企业的一项常见需求。在开始之前，我们需要定义两个你可能不熟悉的术语：[协同过滤*](https://en.wikipedia.org/wiki/Collaborative_filtering)：同时利用用户之间和物品之间的相似性来计算推荐。这篇链接的维基百科文章还讨论了基于内容的过滤，它使用用户和物品的特征。

由GroupLens研究组织创建的[Movie Lens数据集†](https://grouplens.org/datasets/movielens/)使用了用户电影偏好 https://movielens.org 数据集。该数据集是开发和评估推荐系统算法和模型的标准。

至少有三种好的方法可以采用：

- 使用像[Amazon Personalize‡](https://aws.amazon.com/personalize/)这样的交钥匙推荐系统，它是AWS上的一个一站式服务。你可以通过花大约一个小时完成[入门教程§](https://github.com/aws-samples/amazon-personalize-samples)来评估Amazon Personalize是否适合你的公司使用。
- 使用标准库或TensorFlow实现之一，采用经典的[矩阵分解](https://en.wikipedia.org/wiki/Matrix_factorization_(recommender_systems))方法进行协同过滤。例如Eric Lundquist的Python库[rankfm¶](https://github.com/etlundquist/rankfm)和[TensorFlow Recommenders库](https://www.tensorflow.org/recommenders/examples/quickstart)的第一个示例。Google有一个[很好的矩阵分解教程**](https://developers.google.com/machine-learning/recommendation/collaborative/matrix)。虽然我更喜欢使用更复杂的TensorFlow Recommenders库，但使用矩阵分解可能是一个好的开始方式，我建议花一个小时完成[这个Google Colab教程††](https://colab.research.google.com/github/google/eng-edu/blob/main/ml/recommendation-systems/recommendation-systems.ipynb)。
- 使用[TensorFlow Recommenders‡‡](https://www.tensorflow.org/recommenders)库，它支持多塔深度学习模型，这些模型使用用户交互数据、用户详细数据和产品详细数据。

> *https://en.wikipedia.org/wiki/Collaborative_filtering
> †https://grouplens.org/datasets/movielens/
> ‡https://aws.amazon.com/personalize/
> §https://github.com/aws-samples/amazon-personalize-samples
> ¶https://github.com/etlundquist/rankfm
> https://www.tensorflow.org/recommenders/examples/quickstart
> **https://developers.google.com/machine-learning/recommendation/collaborative/matrix
> ††https://colab.research.google.com/github/google/eng-edu/blob/main/ml/recommendation-systems/recommendation-systems.ipynb
> ‡‡https://www.tensorflow.org/recommenders

本章我们不会从头开始编写任何推荐系统。我们将回顾一个我在工作中使用过的开源推荐系统——TensorFlow Recommenders库。

推荐系统可以使用多种技术，例如协同过滤、基于内容的过滤以及结合过滤算法、矩阵分解或深度学习技术的混合方法等，来为用户生成个性化推荐。协同过滤算法基于相似用户的行为进行推荐，而基于内容的过滤算法则基于用户先前表现出兴趣的物品属性进行推荐。混合方法可以通过整合额外的数据源（如人口统计信息）或利用更先进的机器学习技术（如深度学习或强化学习）来进一步增强。

### TensorFlow Recommenders

我在一个工作项目中使用了Google的TensorFlow Recommenders库。我推荐它，因为它有非常好的文档、许多使用Movie Lens数据集的示例，并且相当容易适应通用的用户/产品推荐系统。

我们将参考文档和示例 https://www.tensorflow.org/recommenders，并遵循最后一个Movie Lens示例。

有几种类型的数据可用于推荐电影：

- 用户交互（选择电影）。
- 用户数据。本示例中未使用用户数据，但对于产品推荐系统，我已为所有与用户相关的可用数据特征创建了嵌入。
- 基于电影标题文本嵌入的电影数据。注意：对于产品推荐系统，你可能仍然会使用产品描述的文本嵌入，但你也可能会基于产品特征创建嵌入。

我们将使用TensorFlow Recommenders的丰富特征示例*。对于以下概述讨论，你可能需要打开此链接阅读此示例，或者打开替代的Google Colab示例链接†在Colab上运行该示例。请注意，此示例在Colab上大约需要十分钟运行。在我们的讨论中，我将使用简短的代码片段和Colab中示例的一个截图，这样你现在可以选择不打开任何一个链接，直接跟随阅读。

TF recommenders示例首先使用TensorFlow Data库读取Movie Lens‡数据集：

```python
import tensorflow_datasets as tfds
ratings = tfds.load("movielens/100k-ratings", split="train")
movies = tfds.load("movielens/100k-movies", split="train")

ratings = ratings.map(lambda x: {
    "movie_title": x["movie_title"],
    "user_id": x["user_id"],
    "timestamp": x["timestamp"],
})
movies = movies.map(lambda x: x["movie_title"])
```

我们需要为唯一的电影标题和唯一的用户ID生成嵌入层。我们首先获取唯一电影标题和用户ID的序列：

```python
unique_movie_titles = np.unique(np.concatenate(list(movies.batch(1000))))
unique_user_ids = np.unique(np.concatenate(list(ratings.batch(1_000).map(
    lambda x: x["user_id"]))))
```

在这个示例中，Python用户和电影模型都派生自Python类`tf.keras.Model`。让我们看看这两个模型的实现：

```python
class UserModel(tf.keras.Model):

  def __init__(self):
    super().__init__()

    self.user_embedding = tf.keras.Sequential([
        tf.keras.layers.StringLookup(
            vocabulary=unique_user_ids, mask_token=None),
        tf.keras.layers.Embedding(len(unique_user_ids) + 1, 32),
    ])
    self.timestamp_embedding = tf.keras.Sequential([
        tf.keras.layers.Discretization(timestamp_buckets.tolist()),
        tf.keras.layers.Embedding(len(timestamp_buckets) + 1, 32),
    ])
    self.normalized_timestamp = tf.keras.layers.Normalization(
        axis=None
    )

    self.normalized_timestamp.adapt(timestamps)

  def call(self, inputs):
    # Take the input dictionary, pass it through each input layer,
    # and concatenate the result.
    return tf.concat([
        self.user_embedding(inputs["user_id"]),
        self.timestamp_embedding(inputs["timestamp"]),
        tf.reshape(self.normalized_timestamp(inputs["timestamp"]), (-1, 1)),
    ], axis=1)
```

函数**tf.keras.layers.StringLookup**用于从唯一字符串ID序列创建嵌入层。用户选择事件的时间戳相当连续，因此我们使用**tf.keras.layers.Discretization**将广泛的时间戳值范围折叠成离散的区间。

派生自类**tf.keras.Model**的类需要实现一个**call**方法，该方法接收输入并返回一个包含输入和时间戳嵌入的拼接结果的单一张量。

我们为电影构建一个类似的模型：

```python
class MovieModel(tf.keras.Model):

    def __init__(self):
        super().__init__()

        max_tokens = 10_000

        self.title_embedding = tf.keras.Sequential([
            tf.keras.layers.StringLookup(
                vocabulary=unique_movie_titles, mask_token=None),
            tf.keras.layers.Embedding(len(unique_movie_titles) + 1, 32)
        ])

        self.title_vectorizer = tf.keras.layers.TextVectorization(
            max_tokens=max_tokens)

        self.title_text_embedding = tf.keras.Sequential([
            self.title_vectorizer,
            tf.keras.layers.Embedding(max_tokens, 32, mask_zero=True),
            tf.keras.layers.GlobalAveragePooling1D(),
        ])

        self.title_vectorizer.adapt(movies)

    def call(self, titles):
        return tf.concat([
            self.title_embedding(titles),
            self.title_text_embedding(titles),
        ], axis=1)
```

类**MovieModel**与类**UserModel**不同，因为我们为电影标题而不是ID创建嵌入。

我们还将用户模型包装在一个单独的查询模型中，该模型将用户模型与全连接层结合：

```python
class QueryModel(tf.keras.Model):
  """Model for encoding user queries."""

  def __init__(self, layer_sizes):
    """Model for encoding user queries.

    Args:
      layer_sizes:
        A list of integers where the i-th entry represents the number of units
        the i-th layer contains.
    """
    super().__init__()

    # We first use the user model for generating embeddings.
    self.embedding_model = UserModel()

    # Then construct the layers.
    self.dense_layers = tf.keras.Sequential()

    # Use the ReLU activation for all but the last layer.
    for layer_size in layer_sizes[:-1]:
      self.dense_layers.add(tf.keras.layers.Dense(layer_size, activation="relu"))

    # No activation for the last layer.
    for layer_size in layer_sizes[-1:]:
      self.dense_layers.add(tf.keras.layers.Dense(layer_size))

  def call(self, inputs):
    feature_embedding = self.embedding_model(inputs)
    return self.dense_layers(feature_embedding)
```

**call**方法返回将输入层馈送到具有*relu*非线性激活函数的全连接层后计算出的值。

我们还将电影模型包装在一个候选推荐模型中：

```python
class CandidateModel(tf.keras.Model):
    """Model for encoding movies."""

    def __init__(self, layer_sizes):
        """Model for encoding movies.

        Args:
            layer_sizes:
                A list of integers where the i-th entry represents the number of units
                the i-th layer contains.
        """
        super().__init__()

        self.embedding_model = MovieModel()

        # Then construct the layers.
        self.dense_layers = tf.keras.Sequential()

        # Use the ReLU activation for all but the last layer.
        for layer_size in layer_sizes[:-1]:
            self.dense_layers.add(tf.keras.layers.Dense(layer_size, activation="relu"))

        # No activation for the last layer.
        for layer_size in layer_sizes[-1:]:
            self.dense_layers.add(tf.keras.layers.Dense(layer_size))

    def call(self, inputs):
        feature_embedding = self.embedding_model(inputs)
        return self.dense_layers(feature_embedding)
```

**call**方法返回将电影模型的输入层馈送到具有*relu*非线性激活函数的全连接层后计算出的值。

我们最终通过创建类**MovielensModel**的实例并调用其继承的**fit**方法来训练一个深度学习模型：

```python
model = MovielensModel([64, 32])
model.compile(optimizer=tf.keras.optimizers.Adagrad(0.1))

two_layer_history = model.fit(
    cached_train,
    validation_data=cached_test,
    validation_freq=5,
    epochs=num_epochs,
    verbose=0)

accuracy = two_layer_history.history["val_factorized_top_k/top_100_categorical_accuracy"][-1]
print(f"Top-100 accuracy: {accuracy:.2f}.")
```

输出如下所示：

```
Top-100 accuracy: 0.29.
```

这个Top-100准确率意味着，如果你进行电影推荐，它有29%的概率出现在用户的前100个推荐中。

我们可以绘制单层和双层模型的训练准确率与训练轮次的关系图：

![](img/3c9182279deab7c6899ce25367b1a478_126_0.png)

示例Google Colab项目有一个额外的训练运行，通过在用户和电影包装Python类中堆叠许多额外的隐藏层来获得更好的准确率。

### 推荐系统总结

如果你需要为你的工作编写一个推荐系统，那么我希望这个简短的概述章节能让你入门。以下是其他方法和一些资源：

- 考虑使用[Amazon Personalize](https://aws.amazon.com/personalize/)，这是AWS上的一个现成服务。
- 考虑使用Google的现成[Recommendations AI](https://cloud.google.com/recommendations)。
- Eric Lundquist编写了一个Python库[rankfm](https://github.com/etlundquist/rankfm)，用于推荐和排名问题的分解机。
- 如果产品数据包含图片，那么考虑使用这个[Keras示例](https://keras.io/examples/nlp/nl_image_search/)作为创建图像嵌入和实现图像搜索的指南。
- 一个研究想法：[一个Keras示例](https://keras.io/examples/structured_data/movielens_recommendations_transformers/)*，由Khalid Salama编写，将输入训练数据转换为文本表示，以输入到Transformer模型。这个示例基于论文[Behavior Sequence Transformer for E-commerce Recommendation in Alibaba](https://arxiv.org/abs/1905.06874)†，作者是Qiwei Chen, Huan Zhao, Wei Li, Pipei Huang, 和 Wenwu Ou。

*https://keras.io/examples/structured_data/movielens_recommendations_transformers/
†https://arxiv.org/abs/1905.06874
```

## 书籍总结

亲爱的读者，感谢您抽出时间与我一同踏上这段探索之旅：使用Python探索AI编程理念。由于部分材料可能很快会过时，我怀着紧迫感撰写并迅速出版了这本书。事实上，我仅用了两个半月的时间就完成了本书的写作。

我的前十本书由麦格劳-希尔、施普林格-维拉格、约翰·威利等出版社以传统纸质书形式出版。随后，我出版了几本采用自由许可协议的书籍，可从[https://markwatson.com](https://markwatson.com)下载。我后续在[Leanpub*](https://leanpub.com/u/markwatson)上发布的七本电子书已累计更新至多个新版本。在此，我要感谢Leanpub平台简化了电子书的撰写与频繁更新流程。

在新版本电子书中，我倾向于移除一些可能已过时的内容，并添加关于不同主题的新章节。因此，当您获取我的书籍新版本时（在Leanpub上免费获取），也请考虑保留旧版本。

我居住在亚利桑那州塞多纳市。如果您途经塞多纳，欢迎联系我（详见[https://markwatson.com](https://markwatson.com)），我们可以一起喝杯咖啡，聊聊Python和AI。

*https://leanpub.com/u/markwatson