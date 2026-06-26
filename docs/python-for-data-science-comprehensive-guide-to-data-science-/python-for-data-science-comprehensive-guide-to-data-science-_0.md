# Python 数据科学：Python 数据科学综合指南

# 书籍简介

你是否对使用 Python 学习数据科学感兴趣？你想知道入门需要什么吗？那么你选对了指南。

随着越来越多的数据变得可用和可访问，我们需要找到更大、更好的处理方法。这就是数据科学的用武之地。它是人工智能的未来，因此理解它（即使不学习）也很重要。理解数据科学能为企业带来的价值也很重要，本指南结束时，你将了解它是什么、如何运作，以及如何利用数据提取有意义、有价值的见解。

你将学到以下内容：

*   数据分析、数据科学和机器学习之间的区别
*   数据科学的含义和潜力
*   如何获取和处理数据
*   什么是特征选择
*   数据来源
*   如何使用`matplotlib`进行数据可视化
*   监督学习、无监督学习和强化学习之间的区别
*   什么是简单线性回归和多元线性回归
*   了解决策树和随机森林
*   什么是分类，包括逻辑回归和 K 近邻算法
*   决策树和随机森林分类
*   关于聚类的讨论
*   深入了解强化学习及其工作原理
*   简要了解人工神经网络

以及更多内容！

如果你想在数据科学之旅中抢占先机，点击“立即购买”按钮，永不回头。

# 引言

“数据是新的石油。”这是你在数据科学之旅中会经常看到的一句话，而且如今成为一名数据科学家被认为是非常性感的。随着时间的推移，产生的数据越来越多，找到处理所有数据的方法变得越来越迫切。我们必须以某种方式理解这一切，而唯一的方法就是通过数据科学为我们提供的方法和工具。

这是一本简短但全面的指南，介绍如何使用 Python 进行数据科学和数据分析。你将学习如何将机器学习和 Python 应用于现实世界的应用——技术、零售、科学、商业、制造、市场研究和金融等等。你将看到许多实用且有用的示例，了解现代数据分析如何与现代问题和问题解决相结合。

这是一件非常重要的事情，因为我们今天面临的海量数据为我们提供了许多机会，可以获得有意义的见解，并对几乎每个领域产生积极影响。这带来了自身的挑战，需要新的方法和技术、新的思维模式和技能。

## 为什么选择 Python？

因为它是最简单、最直观的编程语言，就这么简单。Python 被全球数据科学家广泛使用。它的简单性确保了科学家们不必花费数小时学习复杂的语言，然后才能开始他们的数据科学任务。

Python 为我们提供了大量有用的数据科学工具——`Scikit-learn`、`TensorFlow`、`NumPy`、`Pandas`等等——使我们的工作更轻松、更快捷。Python 是全球教授最多的计算机编程语言，它拥有最大的社区之一——无论你想知道什么，无论你遇到什么困难，都会有人知道答案，并乐于与你分享。

## 先决条件

在深入本指南之前，你需要具备一些条件：

*   计算机编程和 Python 知识



本指南并非关于如何使用 Python 的入门教程——在开始之前，你应该已经掌握了基础知识。你需要理解布尔运算符、比较运算符、变量、列表、循环、函数等等。如果还不熟悉，请先去学习这些内容，然后再开始学习数据科学。我不会在这里概述 Python 的基础知识。你不需要成为专家，但即使是最基础的知识也能让事情顺利得多。这其实并不复杂——计算机编程无非是给计算机一系列指令，告诉它你想让它做什么。一旦计算机理解了你的指令，它就能执行这些命令。Python 被用于数据科学的另一个原因是，你需要的大部分功能已经内置在编程语言中或作为库提供。很多时候，你只需要复制一些代码，稍作修改，然后执行即可。但这不能成为懒惰的借口。这并不意味着你不应该全力以赴学习 Python——否则，你如何发现问题？如果出现错误信息，你如何进行故障排除？学习编程语言会增强你的信心，因为你会了解其工作原理。

## 安装和设置 Python

如果你想跟随本指南并亲自尝试所有代码示例，你需要在系统上安装 Anaconda。它是完全免费的，适用于 macOS、Windows 和 Linux——点击链接下载并安装到你的系统上——完整说明请参见链接：[`www.anaconda.com/download/`](https://www.anaconda.com/download/)。Anaconda 中包含了 Jupyter Notebook，这将是我们最常用的工具。Jupyter 是一个笔记本，你可以在其中输入和执行代码，并添加笔记和文本。如果 Anaconda 安装正确，你可以打开 Anaconda 提示符，在光标处输入`jupyter notebook`。笔记本将在你的默认浏览器中打开，你可以创建一个新的或打开一个现有的。Python 还包括工具，帮助你更快地学习和分析，确保你知道哪里出了问题以及需要修复什么。

## 无需数学！

通常，在进行数据分析时，你处理的是数字并从中提取见解。然而，你不需要成为数学专家！是的，你需要不错的数学和编程技能，并且需要对你最终工作的领域有所了解。但你不需要在任何方面都达到专家水平。你会遇到许多自称专家的人，声称可以教你所有知识——要注意，他们中许多人不过是骗子，或者只懂他们声称知识的一小部分。成功完成项目意味着知道下一步该做什么。本书不会让你成为专家，也不会声称如此，但它会为你提供一个不错的工作基础。在数学专业知识方面，你可能已经知道大多数常见的统计术语——标准差、均值等——并且在你的数据科学之旅中，你很可能会遇到线性代数和微积分。如果你有时间，并且真的感兴趣，你总是可以将其作为副业来学习更多。这可能会让你在特定项目上比其他人略有优势，也可能不会。数据科学归根结底是关于解决问题的，你的重点应该是面对挑战并努力克服它们。专注于核心数据科学主题，你就不会走太远。

## 加快学习的技巧

我能给你的加快学习的最佳技巧是投入更多时间学习。学习编程和像程序员一样思考需要时间。你也可以利用速查表，这在网上随处可见。即使是最有经验的程序员也在不断学习——没有人无所不知，而这是一个不断变化的领域。跟上最新的概念并不断练习是你唯一能做的。话虽如此，让我们开始了解 Python 数据科学究竟是什么。

本指南中图像和代码的来源：
[`matplotlib.org/2.0.2/gallery.html`](https://matplotlib.org/2.0.2/gallery.html)
[`scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-examples-linear-model-plot-ols-py`](http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-examples-linear-model-plot-ols-py)
[`chem-eng.utoronto.ca/~datamining/dmc/decision_tree_reg.htm`](http://chem-eng.utoronto.ca/~datamining/dmc/decision_tree_reg.htm)

# 第一章：数据分析？数据科学？还是机器学习？

这三个术语经常听到，并且经常互换使用。但是，它们应该互换使用吗，还是它们是完全不同的东西？数据科学和数据分析基本上是相同的，因为它们都朝着同一个目标努力——从数据中提取有用的见解，并根据这些见解做出决策。数据分析主要与数据汇总工具和发现模式相关，例如 Microsoft Excel。数据科学则与编码管理大型数据集相关。随着更多数据上线，来自搜索引擎、零售部门、电子商务企业、社交媒体等，数据科学变得更加流行。告诉别人你是数据科学家，听起来比说你是数据分析师酷得多。工作相似，功能在一定程度上重叠——它们都生成见解并发现数据中的模式，都对数据提出正确的智能问题。那么，机器学习在其中扮演什么角色？同样，机器学习和数据科学这两个术语经常互换使用，因为机器学习是从数据中学习。当我们对数据应用机器学习算法时，它会发现模式，然后将其学到的能力应用于新数据。假设我们想知道一个人是否可能偿还债务。我们有一个非常大的数据库，包含不同人的详细信息以及他们是否偿还了债务。我们还可以访问许多其他客户资料数据，例如年龄、地点、收入、职业等。通过应用正确的机器学习算法，模型可以从这些数据中学习。当我们添加新的、以前未见过的数据时，即关于新信用申请人的信息，计算机将应用它之前学到的知识到这些数据上。然后，我们可以创建一个小程序，使用地点、年龄、收入等信息来确定一个人是否可能偿还债务。这是一个简单的预测模型示例。

## 可能性和潜力

让机器从数据中学习，开启了一个充满可能性和潜力的全新世界，特别是预测和优化数据。海量数据的可用性使这成为可能，更不用说大量的计算机处理能力，使我们能够使用云计算或计算机每天处理海量数据。机器学习和数据科学算法正在不断完善，但它们已经应用于搜索引擎排名、过滤垃圾邮件、图像识别，甚至医疗诊断。

## 机器学习和数据分析的局限性

毫无疑问，你已经看过关于机器学习和数据分析如何改变我们工作方式的新闻——想想人工智能接管、失业、自动化等等。这不会在未来发生，因为它正在发生。机器学习已经在改变你做事的方式，从社交媒体网站、搜索引擎等收集数据。通过机器学习，我们可以更快地完成以下任务：

*   判断图像是否包含人脸——图像识别
*   预测广告是否足够吸引人或个性化，以至于用户会点击它——预测
*   创建准确的 YouTube 视频字幕——语音识别、语音转文本翻译




# 数据分析与机器学习

## 应用场景

*   预测引擎或引擎组件是否会故障——预防性维护
*   判断交易是否欺诈
*   识别电子邮件是否为垃圾邮件

所有这些之所以成为可能，是因为我们拥有强大的处理能力和所需的数据。然而，使用 Python 和机器学习来分析所有这些数据并非魔法——我们不能挥一挥魔杖就万事大吉！它当然也不能用来解决所有问题。为什么呢？很简单——我们所使用工具的性能和准确性几乎完全取决于数据，更不用说我们自身的判断力和技能了。当然，算法和计算机确实可以用来提供我们想要的答案，但前提是我们提出了正确的问题。这些问题只能由人类提出，而这一切最终取决于我们是否使用了计算机提供的答案。

## 性能与准确性

数据分析通常用于进行预测以及优化数据和结果。它可以回答的一些问题包括：

*   未来五年或十年产品需求会增加吗？
*   什么是最节省成本、优化业务的最佳配送路线？

这就是为什么准确性仅仅提高 1% 就能带来数百万美元的额外收入，而仅仅下降 1% 也可能导致巨大损失的原因。例如，一家大型商店可以根据预测结果来储备特定产品，前提是预测显示需求将会增加。物流公司可以更好地规划路线，降低燃料成本并加快配送速度。

除了提高准确性，数据分析还能确保更好、更可靠的性能。我们的分析在未见过的数据上表现如何？在分析数据和进行预测时，我们是否应该考虑其他因素？无论我们做什么工作，结果都应该始终准确且一致。否则，结果就无法重现，这就不科学——仅仅是猜测而已。

除了优化和预测，数据分析还能帮助我们发现新的机会，我们可以将工作应用于不同的领域和项目以产生结果。深入挖掘数据，我们还能看到模式和异常值。假设我们正在分析客户数据，数据聚合成我们可以探索的大集群。我们可以利用这些信息，查看在特定消费水平或收入范围内是否存在高浓度人群。

这些只是数据分析如何应用的几个例子。接下来，我们将通过一个快速示例来展示它是如何工作的。

## 鸢尾花数据集

我们将使用一个真实世界的例子来向您展示它是如何工作的，以及机器学习和 Python 在解决有趣的现实世界问题方面的潜力。计算机将使用我们提供的代码来学习和发现模式。然后，它将运用所学知识并将其应用于新数据。

以下是代码：

```python
# 导入必要的库
from sklearn.datasets import load_iris
from sklearn import tree
from sklearn.metrics import accuracy_score
import numpy as np

# 加载鸢尾花数据集
iris = load_iris()
x = iris.data  # 数据数组
y = iris.target  # 标签数组（即每个数据条目的答案）

# 获取标签名称，即三种花卉品种
y_names = iris.target_names

# 使用随机索引将数据集拆分为训练集和测试集
test_ids = np.random.permutation(len(x))

# 将数据和标签拆分为训练集和测试集
# 保留最后 10 个条目用于测试，其余用于训练
x_train = x[test_ids[:-10]]
x_test = x[test_ids[-10:]]
y_train = y[test_ids[:-10]]
y_test = y[test_ids[-10:]]

# 使用决策树进行分类
clf = tree.DecisionTreeClassifier()

# 使用训练集训练（拟合）分类器
clf.fit(x_train, y_train)

# 在测试数据集上进行预测
pred = clf.predict(x_test)
print(pred)  # 预测的标签，即花卉品种
print(y_test)  # 实际标签
print((accuracy_score(pred, y_test)) * 100)  # 预测准确率
```

运行该代码，您应该会看到类似以下的输出：

```
[0 1 1 1 0 2 0 2 2 2]
[0 1 1 1 0 2 0 2 2 2]
100.0
```

在输出的第一行，我们看到了预测结果。参考如下：

*   0 代表山鸢尾
*   1 代表变色鸢尾
*   2 代表维吉尼亚鸢尾

在第二行，我们得到了实际的品种，如上所述以及来自数据集。请注意，我们的预测准确率为 100%，这意味着我们对每个品种都做出了正确的预测。

如果这看起来令人困惑，请不要担心。您真正需要理解的是，我们创建的模型可以预测品种。我们通过将数据集拆分为两部分来实现这一点——一个训练集和一个测试集。算法在训练数据集上运行，然后我们将其应用于测试数据集以查看其准确性。我们可以根据在训练集中学到的知识来预测测试集中的品种。

## 潜力与影响

这只是一个小小的例子，但它具有巨大的潜力，其影响是广泛的。稍加修改，这个工作流程就可以应用于许多不同的问题和任务。

例如，我们可以将其应用于其他种类的花卉、动物和植物。我们可以将其用于分类任务（我们稍后会看到更多），比如判断癌症是恶性还是良性，判断一个人是否可能成为客户，以及判断照片中是否显示人脸。

真正的挑战在于获取足够高质量的数据来训练计算机——机器学习的真正精髓在于用一组数据训练计算机，然后在另一组数据上进行测试，可能还会将相同的模型应用于未来的数据集。

您很容易就能理解为什么围绕机器学习和数据分析有如此多的炒作。有了足够的数据，就可以创建自动化的系统来对物体进行分类和预测事件。计算机可以学会对未标记的图像进行分类，特别是在医学诊断和 X 光片方面。

数据分析过去用于查看过去的事件并准备报告，但现在，我们可以用它来进行实时和未来的预测。

在接下来的章节中，我们将带您更深入地了解数据分析师的思维方式，并探讨处理某些事情的不同方法。您将了解到，数据分析工作流程和过程通常遵循以下模式：

*   提出问题以识别问题
*   获取数据并处理数据
*   可视化数据
*   选择您想要遵循的方法和算法
*   评估输出
*   尝试不同的方法
*   比较结果
*   知道是否可以停止——结果是否足够好？




# 第二章：获取与处理数据

你首先应该确定项目目标。这样，你才能设定清晰的边界和期望。其次，需要收集或访问数据，我们将在下一章进行。

GIGO（垃圾进，垃圾出）是你在编程之旅中可能已经遇到过的术语，在数据分析中也常用。我们的数据分析准确性在很大程度上取决于数据的质量——如果输入的是垃圾，我们得到的也只能是垃圾。

作为数据科学家或机器学习工程师，你将花费大量时间获取高质量数据并进行处理。成功做到这一点的唯一方法是确保数据处于数据分析师可以使用的格式。在处理方面，必须使其能够应用算法，这将确保我们正确地完成工作。

## CSV 文件

最常见的格式之一是朴素的 CSV 文件，尤其是在使用 Python 进行数据分析时。CSV 代表逗号分隔值，意味着逗号分隔了列中的所有值。

这是一个例子：
```
cauliflower,6.8
kale,7.2
cucumber,4.2
```

这只是一个简单的例子，包含两列，但在大多数现代数据科学项目中，你的数据可能更像这样：
```
RowNumber,CustomerId,Surname,CreditScore,Geography,Gender,Age,Tenure….
1,15634602,Hargrave,619,Italy,Female,42,2,0,1,1,1,101348.88,12,15647311,Hill,608,Greece,Female,41,1,83807.86,1,0,1,112542.58,03,15619304,Onio,502,Italy,Female,42,8,159660.8,3,1,0,113931.57,14,15701354,Boni,699,Italy,Female,39,1,0,2,0,0,93826.63,05,15737888,Mitchell,850,Greece,Female,43,2,125510.82,1,1,1,79084.1,06,15574012,Chu,645,Greece,Male,44,8,113755.78,2,1,0,149756.71,17,15592531,Bartlett,822,Italy,Male,50,7,0,2,1,1,10062.8,08,15656148,Obinna,376,Portugal,Female,29,4,115046.74,4,1,0,119346.88,19,15792365,He,501,Italy,Male,44,4,142051.07,2,0,1,74940.5,010,15592389,H?,684,Italy,Male,27,2,134603.88,1,1,1,71725.73,011,15767821,Bearce,528,Italy,Male,31,6,102016.72,2,0,0,80181.12,012,15737173,Andrews,497,Greece,Male,24,3,0,2,1,0,76390.01,013,15632264,Kay,476,Italy,Female,34,10,0,2,1,0,26260.98,014,15691483,Chin,549,Italy,Female,25,5,0,2,0,0,190857.79,015,15600882,Scott,635,Greece,Female,35,7,0,2,1,1,65951.65,016,15643966,Goforth,616,Portugal,Male,45,3,143129.41,2,0,1,64327.26,017,15737452,Romeo,653,Portugal,Male,58,1,132602.88,1,1,0,5097.67,118,15788218,Henderson,549,Greece,Female,24,9,0,2,1,1,14406.41,019,15661507,Muldrow,587,Greece,Male,45,6,0,1,0,0,158684.81,020,15568982,Hao,726,Italy,Female,24,6,0,2,1,1,54724.03,021,15577657,McDonald,732,Italy,Male,41,8,0,2,1,1,170886.17,022,15597945,Dellucci,636,Greece,Female,32,8,0,2,1,0,138555.46,023,15699309,Gerasimov,510,Greece,Female,38,4,0,1,1,0,118913.53,124,15725737,Mosman,669,Italy,Male,46,3,0,2,0,1,8487.75,025,15625047,Yen,846,Italy,Female,38,5,0,1,1,1,187616.16,026,15738191,Maclean,577,Italy,Male,25,3,0,2,0,1,124508.29,027,15736816,Young,756,Portugal,Male,36,2,136815.64,1,1,1,170041.95,028,15700772,Nebechi,571,Italy,Male,44,9,0,2,0,0,38433.35,029,15728693,McWilliams,574,Portugal,Female,43,3,141349.43,1,1,1,100187.43,030,15656300,Lucciano,411,Italy,Male,29,0,59697.17,2,1,1,53483.21,031,15589475,Azikiwe,591,Greece,Female,39,3,0,3,1,0,140469.38,1….
```

在现实世界中，特别是涉及社交媒体、电子商务、在线广告等领域时，数据可能包含数千列和数百万行。

CSV 是一种方便的格式，网上有成千上万个。它们是结构化的，只需几行简单的代码，Python 就能使处理此类数据变得简单。你需要的代码无非是：
```python
import pandas as pd
dataset = pd.read_csv('Data.csv')
```

这是计算机和 Python 能够对数据进行任何操作之前的必要步骤，因此，只要你的数据源是 CSV 文件并且你使用 Python，请确保这些代码行位于项目顶部。

接下来，设置输入值（`X`）和输出文件（`y`）。通常情况下，输出值是目标输出。例如，最常见的数据科学目标之一是弄清楚某些输入值如何影响其对应的输出值。之后，我们可以将其应用于新的输入值，看看它是否有助于预测先前未知的输出值。

一旦数据可读且我们可以使用它，下一步通常是确保数值的量级和尺度没有太大的差异。为什么我们需要这样做？因为某些列中的数值可能与其他列完全不同。例如，客户年龄可能在 18 到 70 之间，但收入范围在 90,000 到 950,000 之间。这两列显示出巨大的数值差距。这将显著影响模型——收入范围可能比两列被同等对待时对模型输出的预测贡献更大。

缩放相似或相同量级的值被称为特征缩放，我们可以通过以下代码行来实现：
```python
from sklearn.preprocessing import StandardScaler
sc_X = StandardScaler()
X_train = sc_X.fit_transform(X_train)
X_test = sc_X.transform(X_test)
# sc_y = StandardScaler()
# y_train = sc_y.fit_transform(y_train)
```

我们在这里试图做的是将所有值缩放到相同的量级。这样，无论来自哪一列或哪一行，所有值都可以对预测和最终输出做出贡献。

机器学习和数据分析通常要求将数据集分为两部分——训练集和较小的测试集。我们需要较大的训练数据集，让计算机从中学习。然后，将这种学习应用于测试集，以查看其表现如何以及预测的准确性如何。

下面的代码是我们实现这一目标的最常用方法之一：
```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)
```

我们从 Scikit-Learn（一个用于机器学习的免费 Python 库）导入了 `train_test_split`，然后用它来分割数据集。最常见的分割是 80% 用于训练，20% 用于测试。为此，我们将测试集设置为：
```python
test_size = 0.2
```

`random_state` 可以是任何你想要的值，只要你在整个项目中始终使用相同的值即可。

虽然 80-20 是最常见的分割，但你可以使用任何你想要的比例。一些程序员选择 70-30，而另一些选择 60-40——这完全取决于你的项目要求。只需记住，你的训练数据集必须足够大，以便为计算机提供足够有意义的数据来学习。

这就是为什么你能使用的数据越多越好，因为它往往能确保学习更准确。数据太少，你的系统可能无法发现模式，而我们应用于数据的算法可能会过度泛化。这将导致算法在任何新数据上都无法正常工作。换句话说，在现有数据上，算法会提供出色的结果，但在新数据上很可能会严重失败。

你也可能遇到这样的情况：你有足够的数据来确保系统进行有意义的学习。获取新数据不会有任何好处，因为效果可能微乎其微，比如准确率提高 0.0000001%。不仅如此，收集更多数据可能会浪费时间、金钱和精力，与其浪费时间寻找新数据，不如利用好手头的数据。

## 特征选择

虽然你拥有大量数据，但你如何知道所有数据都是相关的？有用的？这些数据中的哪些列可能对你的结果有显著贡献？

通常，你拥有的一些数据是无关的。例如，一家初创企业的名称是否会影响其成功与否或获得融资的可能性？一个人最喜欢的颜色与其智力水平有任何关系吗？

数据处理中的另一个关键任务是选择要分析的相关特征。在无关的列和特征上浪费时间和资源几乎没有意义，这些特征甚至可能导致你的分析出现偏差。

回到本章的第一行——GIGO——垃圾进，垃圾出。

如果分析中包含了无关特征，你的结果也可能无关且不准确。你的计算机和算法只会从糟糕的示例中学习，从而导致糟糕的结果。

特征选择帮助我们移除“垃圾”，并确保我们的分析准确且相关。这个术语不言自明——我们选择与项目最相关、贡献最大的特征，确保预测模型更容易理解。

假设我们有超过 20 个描述客户的特征。这些可能包括年龄、性别、位置、收入、是否有孩子、是否拥有房屋、最近的购买记录等等。并非所有这些都与我们正在进行的分析或构建的模型相关。尽管它们都可能产生某种影响，但最终的分析可能过于复杂而无法使用。

特征选择使我们能够专注于相关性并简化我们的分析。关键问题是——你如何知道一个特征是否相关？记住——在引言中，我告诉过你数据科学家需要领域知识。领域知识加上专业知识，是判断特征相关性的重要因素。例如，以我们零售行业的客户数据库为例，数据团队需要零售知识。这样，他们才能选择正确的特征，这些特征将对模型和分析产生积极影响。

不同领域有时会提供相关性程度不同的特征。例如，零售数据的分析方式必须不同于葡萄酒质量数据。对于零售，重点是可能影响客户购买行为的特征。而葡萄酒数据则更侧重于化学成分及其如何影响偏好。

领域知识也是了解哪些特征依赖于其他特征以及依赖程度所必需的。例如，在葡萄酒质量数据中，葡萄酒中存在的物质可能会发生负面反应，这可能会影响每种物质的含量。当一种物质的水平发生变化时，可能会影响其他物质的水平。

这也适用于业务数据分析。你的客户越多，你的销售额可能就越高。收入较高的客户也更有可能花费更多的钱。

所有这些特征都相互依赖，如果我们排除其中一些，分析可能会变得更加简化。

当你有一个非常大的数据集，可能包含数十万列时，选择正确的特征可能需要时间。通常，专业人士会尝试不同的组合，看看什么能给出最好的结果，或者寻找对他们的项目有意义的东西。

在某些圈子里，领域专业知识被认为比数据分析技能更重要。如果我们从提出正确的问题开始，而不是将复杂、精细的算法应用于数据，我们会得到更好的结果。而知道正确的问题是什么，或者最重要的问题是什么的唯一方法，就是让你的团队中有人具备领域专业知识。

## 在线数据

我们研究了数据处理和特征选择，但还没有研究数据的来源。我们如何知道我们的数据是可信的？对于初学者来说，你从哪里获取数据以便练习数据分析？

最好的起点是 UCI 机器学习库：
[`archive.ics.uci.edu/ml/datasets.html`](https://archive.ics.uci.edu/ml/datasets.html)

在这里，你可以访问大量与社会科学、商业、物理科学、工程和生命科学相关的数据库。你可以处理关于银行营销、手写字符、社交媒体、无传感器驱动诊断、厄尔尼诺现象等数据。

另一个可以查找的地方是 Kaggle：
[`www.kaggle.com/datasets`](https://www.kaggle.com/datasets)

在这里，你会找到关于杂货购物、流行的泰坦尼克号生存数据集、亚马逊评论、房价、犯罪、统计数据和历史空气质量的数据集。

从这两个地方开始，你将有大量的工作要做。事实上，继续浏览他们的数据集，可以给你一些关于如何分析数据的想法。请记住，数据分析就是探索和解决问题，这就是为什么你应该花时间探索可用的数据。

## 内部数据

如果你的目标是在大学、公司或研究机构工作，你很可能会处理内部数据。例如，如果你在一家大型电子商务公司找到一份工作，你可能会处理该公司的数据，这些数据由公司收集和生成。

大型公司每秒可以生成许多兆字节的数据，这些数据通常存储在数据库中或在数据库中进行处理。你的工作将是利用你获得的见解，从无休止的数据流中理出头绪，以确保更好的盈利能力和/或效率。

首先，数据应与业务运营相关。这可能是购买时间、购买了什么、是否是打折产品等等。所有这些信息都存入数据库并进行备份，以便团队稍后进行分析。

这些数据可以存储在各种文件类型和格式中，如 `SQLite`、`CSV`、`BigQuery` 和 `JSON`。具体的文件类型取决于公司认为方便的内容及其现有基础设施。你需要知道的最重要的事情是如何处理所有文件类型，以确保从数据中获得最佳见解。

# 第三章：数据可视化

数据可视化确保我们有意义的数据分析更快、更容易进行，在许多情况下，它应该是数据分析的第一步之一。

数据被访问、处理，然后可视化以显示快速见解，例如寻找异常值、模式等。

## 可视化目标

数据可视化的两个主要目标是探索数据和传达数据。当数据以直方图、条形图或其他可视化格式呈现时，你应该能够立即看到任何模式。如果你使用折线图，你会立即看到趋势是否在上升。如果你使用饼图，你可以看到一个因素与其他因素相比的大小。使用数据可视化是因为它比一长串数字和其他数据更清晰。

例如，查看链接中的图表——它显示了全球对“bitcoin”一词的搜索趋势：
[`trends.google.com/trends/explore?q=bitcoin`](https://trends.google.com/trends/explore?q=bitcoin)

你应该立即看到对“bitcoin”的搜索量出现了巨大的（尽管是暂时的）增长，但在那个巨大的峰值之后，搜索量稳步下降。可能在峰值期间，关于比特币的炒作很多，但随着时间的推移，这种炒作会逐渐消退，因为炒作就是这样，或者因为人们已经熟悉了它。

无论情况如何，数据可视化都快速地向我们展示了这些模式——想象一下这些数据以数字列表的形式呈现。你知道分析起来会花费更长的时间，但一个简单的图表让我们一目了然地看到了正在发生的事情。

这就是为什么在向公众或小组展示数据时，数据可视化很重要。有些人喜欢不涉及大量细节的概览，而你最不想做的就是给他们一大堆无聊的数字和文本。当你展示数据时，让人们立即看到什么是重要的，什么是不重要的，你会产生更大的影响。

数据可视化可以通过几种方式完成。你可以使用 Microsoft Excel 创建图表和绘图，或者使用 `matplotlib`、`Bokeh`、`D3` 和 `Seaborn` 来创建可视化。在本指南的其余部分，我们将使用 Matplotlib，因为它是 Python 最流行的数据可视化库之一。

## 导入和使用 Matplotlib

根据 Matplotlib 主页：

“Matplotlib 是一个 Python 2D 绘图库，可以在各种硬拷贝格式和跨平台的交互环境中生成出版物质量的图形。Matplotlib 可以在 Python 脚本、Python 和 IPython shell、jupyter notebook、Web 应用程序服务器和四个图形用户界面工具包中使用。”

这意味着使用 Python 和一些简单的代码，你可以非常轻松地生成散点图、条形图、绘图和许多其他类型的可视化。与其把所有时间和精力都浪费在弄清楚事情上，不如将重点牢牢放在更快的数据探索和分析上。

好的，这听起来有点拗口——你只需要记住，它不过是探索数据和传达见解。

我们可以通过一个简单的例子来更清楚地说明这一点。看下面的条形图：
![](img/Image00002.jpg)

你只需要使用以下代码块就可以创建该条形图：
```python
import matplotlib.pyplot as plt
plt.rcdefaults()
import numpy as np
import matplotlib.pyplot as plt
plt.rcdefaults()
fig, ax = plt.subplots()
# Example data
people = ('Tom', 'Dick', 'Harry', 'Slim', 'Jim')
y_pos = np.arange(len(people))
performance = 3 + 10 * np.random.rand(len(people))
error = np.random.rand(len(people))
ax.barh(y_pos, performance, xerr=error, align='center',
        color='green', ecolor='black')
ax.set_yticks(y_pos)
ax.set_yticklabels(people)
ax.invert_yaxis()  # labels read top-to-bottom
ax.set_xlabel('Performance')
ax.set_title('How fast do you want to go today?')
plt.show()
```

这看起来可能很复杂，但其实不然。首先，我们导入了所需的库。然后我们设置数据并描述我们希望如何查看它。如果你必须从头开始编写整个代码，你可能会有些吃力，尤其是作为初学者，但我们不需要这样做。我们只需要复制代码并根据需要进行修改。

Matplotlib 不仅对创建水平条形图有用。你还可以用它来创建箱线图、散点图和许多其他数据表示形式。

![](img/Image00003.jpg)
```python
"""Simple demo of a scatter plot."""
import numpy as np
import matplotlib.pyplot as plt
N = 50
x = np.random.rand(N)
y = np.random.rand(N)
colors = np.random.rand(N)
area = np.pi * (15 * np.random.rand(N))**2  # 0 to 15 point radii
plt.scatter(x, y, s=area, c=colors, alpha=0.5)
```

![](img/Image00004.jpg)
```python
plt.show()
import matplotlib.pyplot as plt
from numpy.random import rand
fig, ax = plt.subplots()
for color in ['red', 'green', 'blue']:
    n = 750
    x, y = rand(2, n)
    scale = 200.0 * rand(n)
    ax.scatter(x, y, c=color, s=scale, label=color,
               alpha=0.3, edgecolors='none')
ax.legend()
ax.grid(True)
```

![](img/Image00005.jpg)
```python
plt.show()
```

![](img/Image00006.jpg)

这些只是一些简单的例子，向你展示使用 Matplotlib 可以做什么。

你可以使用这个很酷的库来创建适合出版的数据可视化。你可以根据需要修改代码以适应你的项目和要求。不再需要重新发明轮子——只需复制你需要的代码并进行调整。

也许在不久的将来，创建数据可视化会变得更加容易，特别是在处理大型数据集时。甚至可以创建动画可视化，即那些随时间数据变化而变化的可视化。

我们已经讨论了一些与数据分析相关的通用主题，现在是时候更深入地探讨数据分析和机器学习特有的高级主题了。本书旨在让你熟悉与数据分析和数据科学相关的术语和概念，我们将从监督学习和无监督学习开始。

## 监督学习和无监督学习

这是你在数据科学和机器学习中会遇到的两个最常见的术语，因为它们是数据科学家使用的两个最常用的机器学习类别。

### 监督学习

监督学习非常像通过看例子来学习。例如，假设我们有一个包含大量狗和猫图像的集合。所有图像都正确标记为“猫”或“狗”。当我们把这个集合交给计算机时，它将通过观察这些图像来学习如何正确分类狗或猫的图片。在这个过程中，计算机会在图像中发现相似性和模式。

当我们向计算机模型引入一组新的图像时，它将正确识别那些包含猫或狗的图像。

这很像你坐下来在监督下学习某样东西。有正确答案和错误答案；我们的计算机模型需要将它在第一个数据集上学到的东西应用到第二个数据集上，以便在大多数情况下能够正确预测正确答案——达到 100% 几乎是不可能的。

线性回归是监督学习最著名的例子之一。线性回归是关于为给定的输入（`X`）预测输出值（`y`）。首先必须做的是在数据中找到模式。然后，必须“拟合”一条线来描述 `X`/`y` 关系并预测 `y` 值。

![](img/Image00007.jpg)
```python
print(__doc__)
# Code source: Jaques Grobler
# License: BSD 3 clause
import matplotlib.pyplot as plt
import numpy as np
from sklearn import datasets, linear_model
from sklearn.metrics import mean_squared_error, r2_score
# Load the diabetes dataset
diabetes = datasets.load_diabetes()
# Use only one feature
diabetes_X = diabetes.data[:, np.newaxis, 2]
# Split the data into training/testing sets
diabetes_X_train = diabetes_X[:-20]
diabetes_X_test = diabetes_X[-20:]
# Split the targets into training/testing sets
diabetes_y_train = diabetes.target[:-20]
diabetes_y_test = diabetes.target[-20:]
# Create linear regression object
regr = linear_model.LinearRegression()
# Train the model using the training sets
regr.fit(diabetes_X_train, diabetes_y_train)
# Make predictions using the testing set
diabetes_y_pred = regr.predict(diabetes_X_test)
# The coefficients
print('Coefficients: \n', regr.coef_)
# The mean squared error
print("Mean squared error: %.2f"
      % mean_squared_error(diabetes_y_test, diabetes_y_pred))
# Explained variance score: 1 is perfect prediction
print('Variance score: %.2f' % r2_score(diabetes_y_test, diabetes_y_pred))
# Plot outputs
plt.scatter(diabetes_X_test, diabetes_y_test, color='black')
plt.plot(diabetes_X_test, diabetes_y_pred, color='blue', linewidth=3)
plt.xticks(())
plt.yticks(())
plt.show()
```

这看起来相对简单，但最终的线来自于对数值（真实值）和预测值之间平方和的迭代最小化。这意味着模型旨在通过使用它之前从数据中学到的东西来得出正确的预测。

分类是另一个监督学习任务，其目标是将数据正确分类到两个类别之一。例如，我们想确定一封电子邮件是否是垃圾邮件。模型将在正确标记的数据训练集（垃圾邮件/非垃圾邮件）上进行学习，然后利用所学创建一个模型来预测新数据上的标签。

### 无监督学习

无监督学习则相反——机器没有任何指导或监督来帮助它。这种学习通常被认为有可接受的答案，但不一定是正确的答案。

聚类是一种无监督学习任务，它试图确定数据点的聚合方式——数据点自然聚集的地方。数据点没有标签，因此没有机器模型可以学习的示例。相反，它必须学会自己识别模式。

这才是人工智能（AI）的真正本质，计算机可以在没有任何人为干预的情况下完成它必须做的事情。这完全是关于使用数据进行学习，并试图找出输入之间的关系。与分类和回归不同，聚类或无监督学习不期望有输出。重点完全放在输入上，寻找关系和模式。可能存在聚类。输入可能显示出清晰的关系或关联。或者模型可能根本找不到任何类型的关系。

## 解决问题

许多数据科学家解决问题的常见方法是二元法——该任务是由监督学习还是无监督学习涵盖？

确定这一点最简单的方法是弄清楚你期望的输出是什么。你是否希望根据新输入预测输出？如果是这样，那将是监督学习下的回归。或者，基于已标记的数据，新输入属于 A 类还是 B 类？那将属于分类，作为监督学习任务。你想看看数据点是否或如何聚合？是否存在自然的聚类？那将是无监督学习下的聚类。此外，如果你试图查看输入之间是否存在任何有趣的关系，那也属于无监督学习。

大多数数据分析中的高级问题都属于这些问题，因为目标始终是相同的——需要预测某些东西，无论是基于训练示例还是数据探索。

在下一章中，我们将更深入地探讨回归。

# 第四章：深入探讨回归

在上一章中，我们探讨了监督学习和无监督学习之间的区别，还谈到了一些线性回归。本章将更深入地探讨回归，特别是基于学习和新输入来预测输出。

回归是关于让我们看到自变量和因变量之间是否存在关系。例如，我们可以使用简单线性回归来告诉我们 `x` 和 `y` 之间是否存在关系。这对于预测趋势走向和进行时间序列建模（即年度温度水平及其是否证明全球变暖）非常有用。

## 简单线性回归

在本节中，我们将使用一个因变量和一个自变量。稍后，我们将研究使用多个变量并用它们来预测输出，类似于我们之前讨论的使用多个属性或特征进行预测。

让我们从一个简单的线性回归例子开始。我们将分析一个名为 `Salary_Data.csv` 文件中的薪资数据。数据集如下，逗号分隔所有值，包含三列——年数、经验和薪资。
```
YearsExperience,Salary
1.1,39343.00
1.3,46205.00
1.5,37731.00
2.0,43525.00
2.2,39891.00
2.9,56642.00
3.0,60150.00
3.2,54445.00
3.2,64445.00
3.7,57189.00
3.9,63218.00
4.0,55794.00
4.0,56957.00
4.1,57081.00
4.5,61111.00
4.9,67938.00
5.1,66029.00
5.3,83088.00
5.9,81363.00
6.0,93940.00
6.8,91738.00
7.1,98273.00
7.9,101302.00
8.2,113812.00
8.7,109431.00
9.0,105582.00
9.5,116969.00
9.6,112635.00
10.3,122391.00
10.5,121872.00
```

以下代码用于使用简单线性回归拟合训练集：
```python
# Import the libraries
import matplotlib.pyplot as plt
import pandas as pd
# Import the dataset
dataset = pd.read_csv('Salary_Data.csv')
X = dataset.iloc[:, :-1].values
y = dataset.iloc[:, 1].values
# Split the dataset into the Training set and Test set
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 1/3, random_state = 0)
# Fit Simple Linear Regression to the Training set
from sklearn.linear_model import LinearRegression
regressor = LinearRegression()
regressor.fit(X_train, y_train)
# Predict the Test set results
y_pred = regressor.predict(X_test)
# Visualize the Training set results
plt.scatter(X_train, y_train, color = 'red')
plt.plot(X_train, regressor.predict(X_train), color = 'blue')
plt.title('Salary vs Experience (Training set)')
plt.xlabel('Years of Experience')
plt.ylabel('Salary')
plt.show()
# Visualize the Test set results
plt.scatter(X_test, y_test, color = 'red')
plt.plot(X_train, regressor.predict(X_train), color = 'blue')
plt.title('Salary vs Experience (Test set)')
plt.xlabel('Years of Experience')
plt.ylabel('Salary')
plt.show()
```

我们的目标是建立一个使用工作年限来预测薪资的模型。首先，我们使用数据集的 70% 作为训练集来创建模型。然后它拟合一条尽可能接近大多数数据点的线。

![](img/Image00008.jpg)

一旦创建了这条线，它就被应用于我们的测试集，该测试集占原始数据集的 30%。

![](img/Image00009.jpg)

从图像中你可以看到，我们的线在训练集和测试集上都表现良好，这意味着这条线或模型在新数据上也会表现良好。

让我们回顾一下发生了什么。首先，导入了库——我们需要 `pandas` 来处理数据，`matplotlib` 来进行可视化。然后导入了数据集。自变量 `X` 被赋值为工作年限，因变量 `y` 被赋值为薪资。数据集被分割，70% 用于训练，30% 用于测试。

应用了线性回归模型，并使用 Scikit-learn 来拟合一条线。我们使用以下代码完成了这项工作：
```python
from sklearn.linear_model import LinearRegression
regressor = LinearRegression()
regressor.fit(X_train, y_train)
```

在模型从训练集（`X_train` 和 `y_train`）学习之后，将回归器应用于测试集 `X_test`，并使用 `matplotlib` 创建可视化以比较结果。

这是一种非常直接的方法——模型从训练数据中学习，将其所学应用于测试数据，并确定模型是否足够好。这就是简单线性回归的原理。

## 多元线性回归

多元线性回归也类似。我们仍然有相同的目标，即拟合一条显示自变量和因变量之间关系的线。这与简单线性回归的区别在于，我们有不止一个自变量。

让我们看一个名为 `50_Startups.csv` 的数据集示例，其中包含 50 家初创公司的详细信息。
```
R&D Spend,Administration,Marketing Spend,State,Profit
165349.2,136897.8,471784.1,New York,192261.83
162597.7,151377.59,443898.53,California,191792.06
153441.51,101145.55,407934.54,Florida,191050.39
144372.41,118671.85,383199.62,New York,182901.99
142107.34,91391.77,366168.42,Florida,166187.94
131876.9,99814.71,362861.36,New York,156991.12
134615.46,147198.87,127716.82,California,156122.51
130298.13,145530.06,323876.68,Florida,155752.61
120542.52,148718.95,311613.29,New York,152211.77
123334.88,108679.17,304981.62,California,149759.96
101913.08,110594.11,229160.95,Florida,146121.95
100671.96,91790.61,249744.55,California,144259.49
3863.75,127320.38,249839.44,Florida,141585.52
91992.39,135495.07,252664.93,California,134307.35
119943.24,156547.42,256512.92,Florida,132602.65
114523.61,122616.84,261776.23,New York,129917.04
78013.11,121597.55,264346.06,California,126992.93
94657.16,145077.58,282574.31,New York,125370.37
91749.16,114175.79,294919.57,Florida,124266.98
6419.7,153514.11,0,New York,122776.86
76253.86,113867.3,298664.47,California,118474.03
78389.47,153773.43,299737.29,New York,111313.02
73994.56,122782.75,303319.26,Florida,110352.25
67532.53,105751.03,304768.73,Florida,108733.99
77044.01,99281.34,140574.81,New York,108552.04
64664.71,139553.16,137962.62,California,107404.34
75328.87,144135.98,134050.07,Florida,105733.54
72107.6,127864.55,353183.81,New York,105008.31
66051.52,182645.56,118148.2,Florida,103282.38
65605.48,153032.06,107138.38,New York,101004.64
61994.48,115641.28,91131.24,Florida,99937.59
61136.38,152701.92,88218.23,New York,97483.56
63408.86,129219.61,46085.25,California,97427.84
55493.95,103057.49,214634.81,Florida,96778.92
46426.07,157693.92,210797.67,California,96712.84
6014.02,85047.44,205517.64,New York,96479.51
28663.76,127056.21,201126.82,Florida,90708.19
44069.95,51283.14,197029.42,California,89949.14
20229.59,65947.93,185265.1,New York,81229.06
38558.51,82982.09,174999.3,California,81005.76
28754.33,118546.05,172795.67,California,78239.91
27892.92,84710.77,164470.71,Florida,77798.83
23640.93,96189.63,148001.11,California,71498.49
15505.73,127382.3,35534.17,New York,69758.98
22177.74,154806.14,28334.72,California,65200.33
1000.23,124153.04,1903.93,New York,64926.08
1315.46,115816.21,297114.46,Florida,49490.75
0,135426.92,0,California,42559.73
542.05,51743.15,0,New York,35673.41
0,116983.8,45173.06,California,14681.4
```

你可以看到有几个特征——`R&D Spend`、`Marketing Spend`、`Administration` 等。我们的目标是看看自变量和因变量 `Profit` 之间是否存在任何关系。你还应该看到 `State` 列下的数据是文本格式，而不是数字格式。这些文本是 New York、California 和 Florida。那么，我们如何处理这个呢？

一个好方法是将分类数据（文本）转换为数值，我们使用以下代码来完成：
```python
from sklearn.preprocessing import LabelEncoder, OneHotEncoder
labelencoder = LabelEncoder()
X[:, 3] = labelencoder.fit_transform(X[:, 3])  #Note this
onehotencoder = OneHotEncoder(categorical_features = [3])
X = onehotencoder.fit_transform(X).toarray()
```

注意 `X[:, 3] = labelencoder.fit_transform(X[:, 3])`

我们转换了来自 `State` 列的数据，这是第四列——注意它的编号是 3，因为在 Python 中索引从零开始。我们希望将这些数据转换为我们可以处理的形式，因此我们创建了虚拟变量，其值为 0 或 1。这意味着它们表示某物存在或不存在。

例如，我们有以下带有分类变量的数据：
```
3.5, New York
2.0, California
6.7, Florida
```

如果使用虚拟变量，该数据将如下所示：
```
3.5, 1, 0, 0
2.0, 0, 1, 0
6.7, 0, 0, 1
```

`State` 列现在相当于三列：



|  | 纽约 | 加利福尼亚 | 佛罗里达 |
| --- | --- | --- | --- |
| 3.5 | 1 | 0 | 0 |
| 2.0 | 0 | 1 | 0 |
| 6.7 | 0 | 0 | 1 |

正如我们之前所说，虚拟变量用于表示某事物是否存在。通常，它们被用作替代品，使我们能够获取定性数据并进行定量分析。从该表中，我们可以轻松看出纽约的值为 3.5，具体分解如下：

*   纽约 – 1
*   加利福尼亚 – 0
*   佛罗里达 – 0



# 机器学习实战：从回归到聚类

## 虚拟变量陷阱与数据预处理

这是一种将文本类别转换为数值的非常简单的方法。然而，你需要小心**虚拟变量陷阱**。在这个陷阱中，存在一个额外的变量——这个变量本可以被消除，因为其他变量可以预测它。在上面的例子中，当纽约和加利福尼亚的列都为零时，你自动知道它是佛罗里达州。即使只有两个变量，你也能知道州。

回到我们的初创公司示例，我们可以通过在代码中添加以下内容来绕过这个陷阱：`X = X[:, 1:]`

这是我们目前的代码：

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# 导入数据集
dataset = pd.read_csv('50_Startups.csv')
X = dataset.iloc[:, :-1].values
y = dataset.iloc[:, 4].values
```

查看数据：

```python
dataset.head()
```

![](img/Image00010.jpg)

接下来，将分类变量转换为数值或虚拟变量：

```python
# 编码分类数据
from sklearn.preprocessing import LabelEncoder, OneHotEncoder

labelencoder = LabelEncoder()
X[:, 3] = labelencoder.fit_transform(X[:, 3])
onehotencoder = OneHotEncoder(categorical_features = [3])
X = onehotencoder.fit_transform(X).toarray()

# 避免虚拟变量陷阱
X = X[:, 1:]
```

这是你所有数据预处理的结果：

![](img/Image00011.jpg)

请注意，分类变量已经消失，冗余变量也被消除，因此我们不会陷入虚拟变量陷阱。

现在我们可以继续划分数据集，我们使用下面的代码来完成：

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)
```

我们选择了 80/20 的划分比例，所以我们的下一步是创建一个回归器，拟合直线，然后将其应用于我们的测试数据：

```python
from sklearn.linear_model import LinearRegression
regressor = LinearRegression()
regressor.fit(X_train, y_train)

# 预测测试集结果
y_pred = regressor.predict(X_test)
```

`X_test`的预测利润值如下所示：

![](img/Image00012.jpg)

当然，事情远不止于此。所有的变量都对目标有贡献吗？

许多数据分析师会添加额外的步骤，希望能创建更好的预测器和模型。他们可能包括**向后消除法**，即一次消除一个变量，直到只剩下几个。在这种情况下，我们知道哪个变量对结果贡献最大，从而提供准确的预测。

有很多方法可以让模型给出更好的结果；这完全取决于你的目标和资源。

# 决策树回归

如果自变量和因变量之间存在线性关系，回归方法非常有效。但如果这种关系不存在，即使目标仍然可以使用自变量来预测呢？

这就是决策树回归等方法可以派上用场的地方。在这种方法中，没有线性关系；它通过将数据集分解为越来越小的子集来工作。请看下面的插图来解释它：

![](img/Image00013.jpg)

它不是绘制和拟合直线，而是使用决策节点和叶节点。

这是一个它如何工作的例子——我们使用一个名为`Position_Salaries.csv`的数据集，它看起来像这样：

```
Position,Level,Salary
Business Analyst,1,45000
Junior Consultant,2,50000
Senior Consultant,3,60000
Manager,4,80000
Country Manager,5,110000
Region Manager,6,150000
Partner,7,200000
Senior Partner,8,300000
C-level,9,500000
CEO,10,1000000
```

```python
# 决策树回归
# 导入库
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# 导入数据集
dataset = pd.read_csv('Position_Salaries.csv')
X = dataset.iloc[:, 1:2].values
y = dataset.iloc[:, 2].values

# 将数据集划分为训练集和测试集
"""
from sklearn.cross_validation import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)
"""

# 将决策树回归拟合到数据集
from sklearn.tree import DecisionTreeRegressor
regressor = DecisionTreeRegressor(random_state = 0)
regressor.fit(X, y)

# 预测新结果
y_pred = regressor.predict(6.5)

# 可视化决策树回归结果（更高分辨率）
X_grid = np.arange(min(X), max(X), 0.01)
X_grid = X_grid.reshape((len(X_grid), 1))
plt.scatter(X, y, color = 'red')
plt.plot(X_grid, regressor.predict(X_grid), color = 'blue')
plt.title('Truth or Bluff (Decision Tree Regression)')
plt.xlabel('Position level')
plt.ylabel('Salary')
plt.show()
```

在 Jupyter notebook 中运行该代码，你应该会看到类似以下的内容：

当你运行前面的代码时，你应该在 Jupyter Notebook 中看到以下内容：

![](img/Image00014.jpg)

如你所见，职位级别和薪水之间不存在线性关系。相反，结果是阶梯状的。两者之间存在关系，我们可以看到它，但它的表达方式不同，不那么直接。

# 随机森林回归

当自变量和因变量之间几乎没有线性关系时，决策树回归是有效的。然而，在这种方法中，数据集只使用一次来产生结果。为什么？因为大多数情况下，看看其他方法产生的结果会更好，例如使用多个决策树并获取结果的平均值。

这可以使用随机森林回归来解决，它不过是决策树的集合，使用不同的子集，然后对结果取平均值。它类似于一遍又一遍地创建决策树并从每个决策树中获得一个结果。

用代码形式表示，它看起来像这样：

```python
# 随机森林回归
# 导入库
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline

# 导入数据集
dataset = pd.read_csv('Position_Salaries.csv')
X = dataset.iloc[:, 1:2].values
y = dataset.iloc[:, 2].values

# 将数据集划分为训练集和测试集
"""
from sklearn.cross_validation import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)
"""

# 特征缩放
"""
from sklearn.preprocessing import StandardScaler
sc_X = StandardScaler()
X_train = sc_X.fit_transform(X_train)
X_test = sc_X.transform(X_test)
sc_y = StandardScaler()
y_train = sc_y.fit_transform(y_train)
"""

# 将随机森林回归拟合到数据集
from sklearn.ensemble import RandomForestRegressor
regressor = RandomForestRegressor(n_estimators = 300, random_state = 0)
regressor.fit(X, y)

# 预测新结果
y_pred = regressor.predict(6.5)

# 可视化随机森林回归结果（更高分辨率）
X_grid = np.arange(min(X), max(X), 0.01)
X_grid = X_grid.reshape((len(X_grid), 1))
plt.scatter(X, y, color = 'red')
plt.plot(X_grid, regressor.predict(X_grid), color = 'blue')
plt.title('Truth or Bluff (Random Forest Regression)')
plt.xlabel('Position level')
plt.ylabel('Salary')
```

![](img/Image00015.jpg)

```python
plt.show()
```

![](img/Image00016.jpg)

如你所见，它与决策树回归非常相似——无论如何，它都是树的集合。如果数据集没有显示出太大的偏差，结果应该看起来相似。这是一个可视化，看看它们会是什么样子：

![](img/Image00017.jpg)

![](img/Image00015.jpg)

大多数数据科学家更喜欢使用随机森林回归，因为平均结果擅长减少误差。当你看代码时，它看起来相当简单，但在幕后，复杂算法正在做它们的工作，情况就不同了。可以把它想象成一个黑匣子——你有一个输入，一个黑匣子，和一个结果。我们不太清楚黑匣子里发生了什么，但如果我们愿意深入研究数学，我们就能发现。

我们将在本指南中经常遇到这一点，在下一章中，我们将讨论分类。

# 第 5 章：深入分类

分类最受欢迎的用途之一是确定一封电子邮件是否是垃圾邮件。它属于监督学习，与回归相同——模型使用标记的数据进行学习，然后将其所学应用于新的数据集。

假设我们有一个包含许多不同电子邮件消息的数据集。每个邮件都有一个标签：垃圾邮件或非垃圾邮件。模型在标记为垃圾邮件的消息中寻找模式，当模型执行预测时，模型在新消息中寻找相同的模式。

有几种分类方法，我们现在将讨论其中的几种。

# 逻辑回归

许多分类任务使用两个自变量来决定结果是 0 还是 1。假设，使用估计工资和年龄这两个变量，我们想决定一个结果，比如一个人是否以及何时进行了购买。我们该怎么做？我们需要一个模型来显示变量之间的关系并进行预测。

下面的插图更好地解释了这一点：

![](img/Image00018.jpg)

我们有两个变量，年龄和估计工资。数据点被分类——0 表示未进行购买，1 表示进行了购买。如你所见，一条线将两者分开，并使用颜色使其易于可视化。这就是逻辑回归，它基于数据点为 1 或 0 的概率。

还记得我们在上一章谈到的黑匣子吗？这非常相似，幕后有很多复杂的东西在进行。好消息是——实现它很简单，特别是当使用 Scikit-learn 和 Python 时。

查看数据集`Social_Network_Ads.csv`：

![](img/Image00019.jpg)

```python
# 逻辑回归
# 导入库
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline

# 导入数据集
dataset = pd.read_csv('Social_Network_Ads.csv')
X = dataset.iloc[:, [2, 3]].values
y = dataset.iloc[:, 4].values

# 将数据集划分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)

# 特征缩放
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)

# 将逻辑回归拟合到训练集
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression(random_state = 0)
classifier.fit(X_train, y_train)

# 预测测试集结果
y_pred = classifier.predict(X_test)

# 制作混淆矩阵
from sklearn.metrics import confusion_matrix
cm = confusion_matrix(y_test, y_pred)

# 可视化训练集结果
from matplotlib.colors import ListedColormap
X_set, y_set = X_train, y_train
X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                      np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
             alpha = 0.75, cmap = ListedColormap(('red', 'green')))
plt.xlim(X1.min(), X1.max())
plt.ylim(X2.min(), X2.max())
for i, j in enumerate(np.unique(y_set)):
    plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                c = ListedColormap(('red', 'green'))(i), label = j)
plt.title('Logistic Regression (Training set)')
plt.xlabel('Age')
plt.ylabel('Estimated Salary')
plt.legend()
plt.show()

# 可视化测试集结果
from matplotlib.colors import ListedColormap
X_set, y_set = X_test, y_test
X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                      np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
             alpha = 0.75, cmap = ListedColormap(('red', 'green')))
plt.xlim(X1.min(), X1.max())
plt.ylim(X2.min(), X2.max())
for i, j in enumerate(np.unique(y_set)):
    plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                c = ListedColormap(('red', 'green'))(i), label = j)
plt.title('Logistic Regression (Test set)')
plt.xlabel('Age')
plt.ylabel('Estimated Salary')
plt.legend()
plt.show()
```

运行它，这将显示在你的 Jupyter notebook 中：

![](img/Image00020.jpg)

![](img/Image00018.jpg)

正如你已经知道的，监督学习使用训练数据，机器从中学习，然后将其应用于测试集，以查看模型在预测新数据结果方面是否准确。

在测试集可视化中，你可以看到大多数绿点都在绿色区域，只有少数红点。使用逻辑回归几乎不可能达到 100%的准确性。因此，该模型可能擅长预测特定年龄和特定估计工资的人是否会进行购买。

确保你仔细查看这个代码块：

```python
# 特征缩放
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)
```

数据被转换以使其处于相同的尺度，从而避免依赖于一个变量或产生偏差。我们数据集中的估计工资以千为单位表示，但年龄的尺度要小得多。我们需要它们都在相同的范围内，以使我们的模型更合理。

逻辑回归并不是进行分类的唯一方法。

## K-近邻算法

你已经看到在逻辑回归中，0 和 1 之间存在线性边界。其结果是，一些数据点被遗漏了，一些本应放在另一边的数据点被遗漏了。

一些非线性模型更准确地捕获了更多的数据点，其中之一就是使用 K-近邻算法。

它提供一个新的数据点，然后计算属于每个类别的邻居数量。如果 A 类中的邻居多于 B 类，则新点归入 A 类。

在这种情况下，当一个新点被分类时，它是基于大多数最近的邻居。我们可以使用下面的代码来完成：

```python
from sklearn.neighbors import KNeighborsClassifier
classifier = KNeighborsClassifier(n_neighbors = 5, metric = 'minkowski', p = 2)
classifier.fit(X_train, y_train)
```

同样，我们不必从头开始编写所有内容，我们可以导入已经编写的代码并根据我们的目的进行修改。这使得一切变得快得多。当然，你可以学习幕后发生的一切，但在大多数情况下，预构建的代码更方便，并且足以给我们一个不错的模型。

再次使用`Social_Network_Ads.csv`数据库，以下是我们将如何实现此代码：

```python
# K-近邻算法 (K-NN)
# 导入库
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline

# 导入数据集
dataset = pd.read_csv('Social_Network_Ads.csv')
X = dataset.iloc[:, [2, 3]].values
y = dataset.iloc[:, 4].values

# 将数据集划分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)

# 特征缩放
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)

# 将 K-NN 拟合到训练集
from sklearn.neighbors import KNeighborsClassifier
classifier = KNeighborsClassifier(n_neighbors = 5, metric = 'minkowski', p = 2)
classifier.fit(X_train, y_train)

# 预测测试集结果
y_pred = classifier.predict(X_test)

# 制作混淆矩阵
from sklearn.metrics import confusion_matrix
cm = confusion_matrix(y_test, y_pred)

# 可视化训练集结果
from matplotlib.colors import ListedColormap
X_set, y_set = X_train, y_train
X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                      np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
             alpha = 0.75, cmap = ListedColormap(('red', 'green')))
plt.xlim(X1.min(), X1.max())
plt.ylim(X2.min(), X2.max())
for i, j in enumerate(np.unique(y_set)):
    plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                c = ListedColormap(('red', 'green'))(i), label = j)
plt.title('K-NN (Training set)')
plt.xlabel('Age')
plt.ylabel('Estimated Salary')
plt.legend()
plt.show()

# 可视化测试集结果
from matplotlib.colors import ListedColormap
X_set, y_set = X_test, y_test
X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                      np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
             alpha = 0.75, cmap = ListedColormap(('red', 'green')))
plt.xlim(X1.min(), X1.max())
plt.ylim(X2.min(), X2.max())
for i, j in enumerate(np.unique(y_set)):
    plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                c = ListedColormap(('red', 'green'))(i), label = j)
plt.title('K-NN (Test set)')
plt.xlabel('Age')
plt.ylabel('Estimated Salary')
plt.legend()
plt.show()
```

在 Jupyter notebook 中运行它，你会看到：

![](img/Image00021.jpg)

![](img/Image00022.jpg)

如你所见，我们有一个非线性边界。这是因为 K-近邻算法采用了不同的方法。你还可以看到一些数据点仍然被遗漏了，即一些红点仍然出现在绿色区域。如果你想捕获所有的红点，你需要考虑使用更大的数据集或不同的方法。或者，你可能需要考虑，由于模型和数据并不完美，也永远不会完美，因此无法达到 100%的捕获率。

# 决策树分类

决策树通常在分类中实现，正如你之前所学到的，决策树都是关于将数据集分解为更小的子集。我们也可以通过将子集分支出来创建一个关联的决策树。

这是一个插图，向你展示我们的意思：

![](img/Image00023.jpg)

将数据集分解为小子集的结果是分支和叶子。这可以使用下面的代码在`Social_Network_Ads.csv`数据集上应用于分类：

```python
# 决策树分类
# 导入库
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline

# 导入数据集
dataset = pd.read_csv('Social_Network_Ads.csv')
X = dataset.iloc[:, [2, 3]].values
y = dataset.iloc[:, 4].values

# 将数据集划分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)

# 特征缩放
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)

# 将决策树分类拟合到训练集
from sklearn.tree import DecisionTreeClassifier
classifier = DecisionTreeClassifier(criterion = 'entropy', random_state = 0)
classifier.fit(X_train, y_train)

# 预测测试集结果
y_pred = classifier.predict(X_test)

# 制作混淆矩阵
from sklearn.metrics import confusion_matrix
cm = confusion_matrix(y_test, y_pred)

# 可视化训练集结果
from matplotlib.colors import ListedColormap
X_set, y_set = X_train, y_train
X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                      np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
             alpha = 0.75, cmap = ListedColormap(('red', 'green')))
plt.xlim(X1.min(), X1.max())
plt.ylim(X2.min(), X2.max())
for i, j in enumerate(np.unique(y_set)):
    plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                c = ListedColormap(('red', 'green'))(i), label = j)
plt.title('Decision Tree Classification (Training set)')
plt.xlabel('Age')
plt.ylabel('Estimated Salary')
plt.legend()
plt.show()

# 可视化测试集结果
from matplotlib.colors import ListedColormap
X_set, y_set = X_test, y_test
X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                      np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
             alpha = 0.75, cmap = ListedColormap(('red', 'green')))
plt.xlim(X1.min(), X1.max())
plt.ylim(X2.min(), X2.max())
for i, j in enumerate(np.unique(y_set)):
    plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                c = ListedColormap(('red', 'green'))(i), label = j)
plt.title('Decision Tree Classification (Test set)')
plt.xlabel('Age')
plt.ylabel('Estimated Salary')
plt.legend()
plt.show()
```

最重要的区别在这个代码块中：

```python
from sklearn.tree import DecisionTreeClassifier
classifier = DecisionTreeClassifier(criterion = 'entropy', random_state = 0)
classifier.fit(X_train, y_train)
```

当你运行此代码时，以下内容将出现在你的 Jupyter notebook 中：

![](img/Image00024.jpg)

![](img/Image00025.jpg)

如你所见，这与 K-近邻算法和逻辑回归有很大不同。后者显示两个边界，但决策树显示的点不在主要的红色区域内，而是在较小的红色区域内。因此，该模型可以捕获原本不可能的数据点。

# 随机森林分类

如果你还记得，回归中的随机森林由多个决策树组成。分类中的随机森林也是如此，使用多棵树并对结果取平均值：

```python
# 随机森林分类
# 导入库
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline

# 导入数据集
dataset = pd.read_csv('Social_Network_Ads.csv')
X = dataset.iloc[:, [2, 3]].values
y = dataset.iloc[:, 4].values

# 将数据集划分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)

# 特征缩放
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)

# 将随机森林分类拟合到训练集
from sklearn.ensemble import RandomForestClassifier
classifier = RandomForestClassifier(n_estimators = 10, criterion = 'entropy', random_state = 0)
classifier.fit(X_train, y_train)

# 预测测试集结果
y_pred = classifier.predict(X_test)

# 制作混淆矩阵
from sklearn.metrics import confusion_matrix
cm = confusion_matrix(y_test, y_pred)

# 可视化训练集结果
from matplotlib.colors import ListedColormap
X_set, y_set = X_train, y_train
X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                      np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
             alpha = 0.75, cmap = ListedColormap(('red', 'green')))
plt.xlim(X1.min(), X1.max())
plt.ylim(X2.min(), X2.max())
for i, j in enumerate(np.unique(y_set)):
    plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                c = ListedColormap(('red', 'green'))(i), label = j)
plt.title('Random Forest Classification (Training set)')
plt.xlabel('Age')
plt.ylabel('Estimated Salary')
plt.legend()
plt.show()

# 可视化测试集结果
from matplotlib.colors import ListedColormap
X_set, y_set = X_test, y_test
X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),
                      np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01))
plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape),
             alpha = 0.75, cmap = ListedColormap(('red', 'green')))
plt.xlim(X1.min(), X1.max())
plt.ylim(X2.min(), X2.max())
for i, j in enumerate(np.unique(y_set)):
    plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],
                c = ListedColormap(('red', 'green'))(i), label = j)
plt.title('Random Forest Classification (Test set)')
plt.xlabel('Age')
plt.ylabel('Estimated Salary')
plt.legend()
plt.show()
```

运行代码，你应该会看到这个：

![](img/Image00026.jpg)

![](img/Image00027.jpg)

注意决策树和随机森林有多么相似——它们都采用了将数据集分解为更小子集的方法。区别在于随机森林使用随机性并对决策树的结果取平均值，从而创建一个产生更准确结果的模型。

在下一章中，我们将研究聚类。

# 第 6 章：聚类初探

之前，我们讨论了回归和分类，这两种监督学习方法，我们还谈到了标记数据以及机器如何从中学习。在机器学习和数据科学的早期，我们有正确答案，我们的工作是找出如何得到答案，然后将其应用于新数据。

本章将有所不同，因为我们将从无监督学习开始。在这里，我们没有正确答案或标签。我们有所有的输入数据，但我们没有输出，机器在从数据中学习时不受监督。算法被留在那里，从数据中学习它能学到的东西。

聚类尤其如此，我们希望看到数据中的簇或聚合。

## 聚类的目标和用途

聚类属于无监督学习，其中没有数据被标记，在许多情况下，可能没有正确答案。为什么？因为我们不像在监督学习中那样从正确答案开始。我们有我们的数据集，并且知道我们想要实现什么——看到有机的数据簇。

聚类不是关于预测结果。它是关于寻找可能在数据中可见的结构。这意味着数据集被分成组，其中每个组的成员具有相似性。例如，电子商务客户可能根据他们的收入或支出属于一个组。如果有足够的数据点，我们可能会看到聚合。

一开始，数据点不会显示出太多的模式。但是，一旦应用了聚类算法，数据就会开始变得有意义，因为我们可以轻松地看到簇。除了找到自然簇之外，聚类算法还可能显示异常值以进行异常检测——我们稍后会讨论这一点。

聚类在某些领域不断被应用，例如地震研究、生物学、产品分类、制造等。然而，关于有多少个簇或一个数据点应该属于哪个簇，并没有硬性规定。这取决于我们的项目目标来确定，这也是领域专业知识发挥作用的地方。

凭借对领域的扎实知识，我们可以正确地分析数据——无论你的技术或工具多么先进。目标和背景仍然是理解数据的两个最重要的因素。

## K-均值聚类

K-均值算法是你可以用聚类来分析数据的一种方法。它很简单，通过将对象分成我们想要的簇数——k 个簇来工作。你可以设置任何你想要的数字，但尽量使用一个刚好足够的数字，以确保你的工作有意义。这里有一个例子。

我们有一个名为`Mall_Customers.csv`的数据集，包含商场客户的详细信息，包括年龄、收入、支出、性别等。支出分数越高，他们的支出水平就越高。

首先，我们需要导入正确的库：

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline
```

然后导入数据并查看：

```python
dataset = pd.read_csv('Mall_Customers.csv')
dataset.head(10)
```

![](img/Image00028.jpg)

在这里，我们希望根据年收入和支出分数对客户进行分组。

```python
X = dataset.iloc[:, [3, 4]].values
```

我们希望显示这些簇，使营销部门能够制定他们的策略。我们可以将客户分为五组：




1.  中等年收入，中等消费评分
2.  高年收入，低消费评分
3.  低年收入，低消费评分
4.  低年收入，高消费评分
5.  高年收入，高消费评分




请密切关注第二组——如果大量客户属于这一组，商场就可能拥有巨大的潜在机会。这些客户可能收入很高，但并未在商场消费。如果该组人数足够多，市场部就可以制定计划，让他们在商场而不是其他地方消费。

虽然你可以自行选择聚类数量，但有一种方法可以确定最佳数量——我们使用肘部法则（Elbow method）结合 WCSS（簇内平方和）。以下是相关代码：

```python
from sklearn.cluster import KMeans

wcss = []
for i in range(1, 11):
    kmeans = KMeans(n_clusters = i, init = 'k-means++', random_state = 42)
    kmeans.fit(X)
    wcss.append(kmeans.inertia_)

plt.plot(range(1, 11), wcss)
plt.title('The Elbow Method')
plt.xlabel('Number of clusters')
plt.ylabel('WCSS')
plt.show()
```

![](img/Image00029.jpg)

肘部指向五，即最佳聚类数，这也正是我们之前指定的组数。

确定最佳数量后，就可以将 K-Means 应用于我们的数据集，并进行数据可视化。

```python
kmeans = KMeans(n_clusters = 5, init = 'k-means++', random_state = 42)
y_kmeans = kmeans.fit_predict(X)

plt.scatter(X[y_kmeans == 0, 0], X[y_kmeans == 0, 1], s = 100, c = 'red', label = 'Cluster 1')
plt.scatter(X[y_kmeans == 1, 0], X[y_kmeans == 1, 1], s = 100, c = 'blue', label = 'Cluster 2')
plt.scatter(X[y_kmeans == 2, 0], X[y_kmeans == 2, 1], s = 100, c = 'green', label = 'Cluster 3')
plt.scatter(X[y_kmeans == 3, 0], X[y_kmeans == 3, 1], s = 100, c = 'cyan', label = 'Cluster 4')
plt.scatter(X[y_kmeans == 4, 0], X[y_kmeans == 4, 1], s = 100, c ='magenta', label = 'Cluster 5')
plt.scatter(kmeans.cluster_centers_[:, 0], kmeans.cluster_centers_[:, 1], s =300, c = 'yellow', label = 'Centroids')
plt.title('Clusters of customers')
plt.xlabel('Annual Income (k$)')
plt.ylabel('Spending Score (1-100)')
plt.legend()
plt.show()
```

![](img/Image00030.jpg)

如图所示，我们得到了五个聚类。聚类或第二组有足够的数据点，值得市场部重点关注。

注意那些黄色的点。它们被称为质心，是 K-Means 算法运作的核心。算法初始时随机放置点，直到它们收敛到一个最小值——这意味着距离总和已被最小化。

这一切都取决于结果将被用于何处。我们不必非选五个——`n_clusters`可以设置为任何值。肘部法则帮助我们决定最佳数量，但最终还是取决于项目目标以及结果是否足够好。

## 异常检测

聚类不仅仅是为了展示自然的簇群。我们也可以用它来识别不属于任何簇的点，这就是异常检测的用武之地。

异常检测很重要，因为大的偏差可能会引发问题。登录行为是否有可疑之处？信用卡交易是真实的还是欺诈性的？储罐的压力和温度水平是否一致？

数据可视化让我们能立即看到异常值，并评估它们是否构成威胁。我们也可以使用均值和标准差来评估异常值——如果数据点偏离均值一个标准差，它可能就是一个异常值。

同样，领域专业知识在这里至关重要。异常的后果是否严重？例如，一家网店每天可能发生数千笔交易。如果我们的异常检测过于严格，可能会拒绝相当多的交易，导致销售损失。反之，如果过于宽松，更多交易会被批准，这可能导致客户投诉和潜在的客户流失。

让我们继续探讨强化学习。

# 第 7 章：什么是强化学习？

在前几章中，我们专注于从历史信息中提取洞察。然而，如果机器学习和数据科学要取得成功，我们的算法需要能够处理实时问题。例如，我们需要能够基于当前数据进行学习，并随着数据变化进行调整以确保获得最大奖励的系统。

这正是强化学习的切入点。它关乎随时间推移强化行为，奖励正确行为，惩罚错误行为。在不久之前，强化学习被用来击败世界围棋冠军和玩雅达利视频游戏。由于使用了强化来训练系统，它能够达到目标或最大化其奖励。

一个简单的例子是在线广告的 CTR（点击率）。假设你有十个广告，内容大同小异，但措辞和/或设计不同。你想知道哪个广告的 CTR 最高——广告获得的点击越多，企业的潜在客户就越多。

为了最大化 CTR，你可以在广告运行时进行调整。你不需要用完所有广告预算才能知道哪些有效哪些无效。相反，你应该在它们运行时进行监控并尽早调整，这样，未来的潜在客户就只会看到表现最佳的广告。

这很像一个关于多臂老虎机的概率论问题。假设你有有限的广告预算和十个广告变体。你会如何分配资源以确保获得最佳 CTR？

首先，你会单独测试每个广告。如果第一个表现良好，你会在剩余的广告活动中使用它，而不是把钱浪费在其他广告上。然而，这里有一个陷阱。第一个广告可能在开始时表现非常好，以至于你一直使用它。但如果第二个广告开始表现出色并超越了第一个呢？你不会知道，因为你已经利用了第一个广告的性能。

许多项目都包含权衡取舍，这就是为什么你应该在开始时就设定绩效目标，而不是在后期陷入大量假设的泥潭中。即使是复杂的算法和技术也有其限制和权衡——关键在于找到适合你特定项目的方法。

## 强化学习与监督学习和无监督学习的比较

根据定义，强化学习不属于监督学习或无监督学习。监督学习使用结构化和标记的数据进行学习，而无监督学习使用非结构化和未标记的数据来提取洞察。最大的区别在于，强化学习可以实时更新自身、最大化其奖励，并从用户交互中学习。相比之下，监督学习和无监督学习使用历史数据进行学习。

这三种学习类型之间的界限非常微妙，因为它们都专注于优化，并且在商业和科学环境中都很有用。

## 如何应用强化学习

强化学习对企业很有用，因为它可以用来优化 CTR。我们如何为特定标题最大化 CTR？通常，新闻故事在受欢迎程度和相关性方面的生命周期是有限的。考虑到时间是一种有限资源，我们如何能立即展示表现最好的标题？

这与在线广告 CTR 的原理相同。我们的广告预算有限，我们希望从中获得最大收益。让我们看一个使用`ads_CTR_Optimization.csv`数据集的例子。首先，我们需要导入用于处理数据和进行数据可视化的库：

```python
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline #so plots can show in our Jupyter Notebook
```

然后我们导入数据集并查看一下：

```python
dataset = pd.read_csv('Ads_CTR_Optimisation.csv')
dataset.head(10)
```

![](img/Image00031.jpg)

在每一轮中，我们都能看到展示的广告。我们还能看到哪些广告被点击了——0 表示未点击，1 表示已点击。正如我们之前所说，我们想先探索这些广告，选择最好的一个并加以利用。

一个好方法是使用汤普森采样（Thompson sampling）。它用于解决探索-利用困境，即找到平衡点。它通过采样潜在有希望的动作，同时丢弃那些表现不佳的动作来实现。这个算法使用概率，我们可以用以下代码来表达：

```python
import random

N = 10000
d = 10
ads_selected = []
numbers_of_rewards_1 = [0] * d
numbers_of_rewards_0 = [0] * d
total_reward = 0

for n in range(0, N):
    ad = 0
    max_random = 0
    for i in range(0, d):
        random_beta = random.betavariate(numbers_of_rewards_1[i] + 1, numbers_of_rewards_0[i] + 1)
        if random_beta > max_random:
            max_random = random_beta
            ad = i
    ads_selected.append(ad)
    reward = dataset.values[n, ad]
    if reward == 1:
        numbers_of_rewards_1[ad] = numbers_of_rewards_1[ad] + 1
    else:
        numbers_of_rewards_0[ad] = numbers_of_rewards_0[ad] + 1
    total_reward = total_reward + reward
```

当我们运行代码并可视化时：

```python
plt.hist(ads_selected)
plt.title('Histogram of ads selections')
plt.xlabel('Ads')
plt.ylabel('Number of times each ad was selected')
plt.show()
```

![](img/Image00032.jpg)

实现汤普森采样并不总是那么容易。它是更有趣的算法之一，广泛应用于优化在线广告、产品排序、新闻文章推荐和其他应用中。

还有许多其他有趣的启发式算法和算法，比如上置信界（Upper Confidence Bound）。目标是一样的——在学习的同时获得收益。算法不是在事后进行分析，而是实时执行，根据需要进行必要的调整。我们希望在平衡探索-利用权衡的同时最大化奖励。这意味着我们希望立即最大化性能，以确保未来性能得到提升。与其在此深入探讨，我建议你参考以下教程，我强烈建议你花时间看看。

[`web.stanford.edu/~bvr/pubs/TS_Tutorial.pdf`](https://web.stanford.edu/~bvr/pubs/TS_Tutorial.pdf)

# 第 8 章：人工神经网络

人类很容易识别数字或物体。我们也能毫不费力地理解一段文本或句子的含义。然而，计算机则完全是另一回事。我们认为微不足道、自动完成的事情，对算法或计算机来说可能是一项艰巨的任务。

相比之下，人类难以完成的复杂或冗长的计算，计算机可以轻松完成。由此可见，人类和计算机的能力是互补的，彼此相反。

计算机的下一个自然步骤是模仿人类的能力，甚至超越它们。乍一看，目标似乎是让计算机做人类做的事情，未来你可能很难分辨你是在和人还是和计算机交谈。

## 模仿人脑

实现这一目标的最佳方法之一是使用人工神经网络，或通常所称的 ANN。它们大致基于人脑及其神经元的工作方式。我们现在使用的基本模型显示，大脑通过神经元接收信号、处理信号并发送新信号来工作。在此过程中，它们可能与其他神经元连接，从感官获取输入或提供输出。这不是 100%准确的图景，但这种模型对许多不同的应用都很有用。

在人工神经网络中，神经元被放置在一个或多个层中，用于发送和接收信号。以下是来自 TensorFlow Playground 的插图，以便更清晰地说明：

![](img/Image00033.jpg)

在这里，你可以看到输入或特征是起点。然后它们连接到两个（隐藏）神经元层。最后，我们得到输出，数据经过迭代处理以提供一个概括性或有用的模型。

在许多方面，人工神经网络的使用方式与监督学习非常相似。ANN 通常被输入大量的训练数据，并创建一个模型或系统，让它们从样本数据中学习。在学习阶段，ANN 会推断出一些规则，使其能够识别数据，如图像、音频或文本。

正如你所知，识别的准确性在很大程度上取决于数据的数量和质量。记住——垃圾进，垃圾出。

人工神经网络将从输入的数据中学习。我们仍然可以提高性能和准确性，而且可以通过不总是围绕提高数据数量和质量的方法来实现。这些方法包括改变学习率、特征选择和正则化。

## 限制与潜力

ANN 背后的理论并不新鲜，但最近又重新强势兴起，无论人们是否理解，都在谈论它。这是因为现在有更多可用的数据，更不用说计算能力的指数级增长。在早期，构建和实施人工神经网络并不总是被认为实用，尤其是在资源和时间方面。

由于数据和计算能力的增加，ANN 比以往任何时候都更容易实现，几乎可以在任何地方进行，甚至可以在你日常的笔记本电脑或台式电脑上。

ANN 已经在幕后辛勤工作，为你提供正确的搜索结果、你可能感兴趣购买的产品、你可能点击的广告等。它们还可以用于识别视频、图像和音频内容。

目前，我们只是触及了 ANN 能为我们做什么的皮毛，它仍然有巨大的潜力。想想迈克尔·法拉第；当他进行电学实验时，没有人知道这会带来什么。当时，法拉第告诉英国首相，他最终将能够对电力征税。今天，我们的整个生活几乎都直接或间接地围绕或依赖于电力。同样的事情可能也适用于 ANN 和深度学习，后者是机器学习中专注于 ANN 的一个子领域。

看看下面的例子：

TensorFlow Playground 让我们看到这一切是如何运作的，所以请访问他们的网站[`playground.tensorflow.org`](https://playground.tensorflow.org)，查看你看到的所有不同术语——正则化、特征、激活、学习率、隐藏层等等。

一开始，它看起来像这样：

![](img/Image00034.jpg)

如果你点击左上角的播放按钮，你会看到一个动画。确保你看最右边以查看输出。过一会儿，它会变成这样：

![](img/Image00035.jpg)

你可以清楚地看到输入（特征）、隐藏层和输出之间的连接。你还可以看到输出上的蓝色区域。这很可能是一个分类任务，其中橙色属于 B 组，而蓝色属于 A 组。

观察 ANN 运行，你会看到两组之间的分界线变得越来越清晰。这是因为系统从训练数据中持续学习——学习越扎实，分类就越准确。

TensorFlow Playground 为你提供了一种简单的方式来学习神经网络的工作原理，向你展示了特征、隐藏层和输出的可视化。它甚至允许你稍微调整一些东西，比如改变学习率、训练与测试数据的比例以及隐藏层的数量。

例如，隐藏层数量可以设置为 3，学习率设置为 1——看起来会像这样：

![](img/Image00036.jpg)

点击播放按钮让它运行——出于某种原因，图像会保持这样：

![](img/Image00037.jpg)

再次查看输出。如图所示，分类看起来更糟了。不是大多数橙色点被包含在橙色区域内，而是我们看到许多遗漏，橙色点出现在蓝色区域。这是因为我们所做的那些更改。

注意输出。注意分类似乎变差了。不是将大多数黄色点包含在黄色区域内，而是有许多遗漏（许多黄色点落在蓝色区域内）。这是因为我们更改了参数。

例如，改变学习率会显著影响准确性和收敛性。太低，收敛会花费更长时间；太高，收敛可能会完全错过。

收敛可以通过几种方式在合理的时间内实现，例如，合适的学习率、合适的隐藏层数量、改变特征数量、应用正则化等。但过度优化一切并不总是有意义的。一开始就应该设定一个明确的目标，并坚持下去。如果途中出现有趣的机会，你也可以稍微调整参数，提高模型的性能。

下面的示例代码将让你对 Python 中的 ANN 有一个简单的了解：

```python
X = np.array([ [0,0,1],[0,1,1],[1,0,1],[1,1,1] ])
y = np.array([[0,1,1,0]]).T

syn0 = 2*np.random.random((3,4)) - 1
syn1 = 2*np.random.random((4,1)) - 1

for j in xrange(60000):
    l1 = 1/(1+np.exp(-(np.dot(X,syn0))))
    l2 = 1/(1+np.exp(-(np.dot(l1,syn1))))
    l2_delta = (y - l2)*(l2*(1-l2))
    l1_delta = l2_delta.dot(syn1.T) * (l1 * (1-l1))
    syn1 += l1.T.dot(l2_delta)
    syn0 += X.T.dot(l1_delta)
```

这是一个简单的例子——现实世界的 ANN 要长得多，也复杂得多，但使用它们正变得容易得多——即使不精通技术的人也能使用它们。

## 结论

感谢你花时间阅读我的指南。这绝不是一本关于使用 Python 进行数据科学的深入指南，但它确实涵盖了最重要的主题，并为你提供了关于它们如何工作的实际示例。

数据科学是一个复杂的学科，要理解它的工作原理，你需要具备使用正确语言（本例中为 Python）进行编程的先验知识。我在这里没有给你 Python 的基础知识，因为你已经需要这些知识才能跟上本指南，而且老实说，那本身就是一整本书。

数据科学是一个新兴领域，发展迅速，为拥有合适技能的人提供了大量机会。如今，这个令人兴奋的领域的工作机会比以往任何时候都多，未来也充满希望。

它不会消失，而且世界产生的数据越多，数据科学就会变得越深入，更不用说越重要。所以，现在就采取正确的步骤，加入这场没有放缓迹象的革命。

## 参考文献

Carter, Daniel Smilkov and Shan. “Tensorflow — Neural Network Playground.” Playground.tensorflow.org, playground.tensorflow.org/. Accessed 2 June 2021.

“Datasets - Keras Documentation.” Keras.io, keras.io/datasets/.

“Datasets | Kaggle.” Kaggle.com, 2019, www.kaggle.com/datasets.

“Deep Learning | Coursera.” Coursera, 2019, www.coursera.org/specializations/deep-learning.

https://www.facebook.com/data36. “Learn Python for Data Science - from Scratch (14 Articles).” Data36, 2017, data36.com/learn-python-for-data-science-from-scratch/. Accessed 1 Dec. 2019.

“Learn Python - Free Interactive Python Tutorial.” Learnpython.org, 2019, www.learnpython.org/.

Matplotlib. “Matplotlib: Python Plotting — Matplotlib 3.1.1 Documentation.” Matplotlib.org, 2012, matplotlib.org/.

“NumPy — NumPy.” Numpy.org, 2019, www.numpy.org/.

Pandas. “Python Data Analysis Library — Pandas: Python Data Analysis Library.” Pydata.org, 2018, pandas.pydata.org/.

“Python for Beginners.” Python.org, Python.org, 2019, www.python.org/about/gettingstarted/.

“PyTorch.” Pytorch.org, 2019, pytorch.org/.

“Virtualenv — Virtualenv 20.4.7 Documentation.” Virtualenv.pypa.io, virtualenv.pypa.io/en/stable/. Accessed 2 June 2021.

本指南中图像和代码的来源：

[`matplotlib.org/2.0.2/gallery.html`](https://matplotlib.org/2.0.2/gallery.html)

[`scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-examples-linear-model-plot-ols-py`](http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-examples-linear-model-plot-ols-py)

[`chem-eng.utoronto.ca/~datamining/dmc/decision_tree_reg.htm`](http://chem-eng.utoronto.ca/~datamining/dmc/decision_tree_reg.htm)
