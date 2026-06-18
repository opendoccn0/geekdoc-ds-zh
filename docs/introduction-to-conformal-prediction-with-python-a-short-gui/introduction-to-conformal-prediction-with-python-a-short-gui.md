

# Python 保形预测入门

量化机器学习模型不确定性的简明指南

Christoph Molnar

© 2023 *Christoph Molnar*，德国，慕尼黑
[christophmolnar.com](http://christophmolnar.com)

如需获取复制本书选段的许可，请联系 [christoph.molnar.ai@gmail.com](mailto:christoph.molnar.ai@gmail.com)。

2023年，第一版

Christoph Molnar
c/o MUCBOOK, Heidi Seibold
Elsenheimerstraße 48
80687 München, Germany

*commit id: 7319978*

## 目录

- 1 摘要 7
- 2 前言 9
- 3 本书适用读者 10
- 4 保形预测简介 11
  - 4.1 我们需要不确定性量化 11
  - 4.2 不确定性来源多样 12
  - 4.3 区分良好与不良预测 13
  - 4.4 其他方法无法保证覆盖率 15
  - 4.5 保形预测填补了空白 16
- 5 在Python中开始使用保形预测 19
  - 5.1 安装软件 19
  - 5.2 让我们来分类一些豆子 20
  - 5.3 第一次尝试：朴素方法 23
  - 5.4 第二次尝试：保形分类 24
  - 5.5 MAPIE入门 28
- 6 保形预测背后的直觉 33
  - 6.1 保形预测是一种方法论 37
  - 6.2 理解与样本外评估的相似性 38
  - 6.3 如何解释预测区域和覆盖率 41
  - 6.4 保形预测与监督学习 41
- 7 分类 43
  - 7.1 回到豆子问题 43
  - 7.2 朴素方法行不通 45
  - 7.3 Score方法简单但不自适应 46
  - 7.4 使用自适应预测集（APS）实现条件覆盖率 51
  - 7.5 用于固定大小集合的Top-k方法

## 1 概述

机器学习中信任的前提是不确定性量化。没有它，一个准确的预测和一个随意的猜测看起来别无二致。
然而，许多机器学习模型并未提供不确定性量化。尽管存在多种处理不确定性的方法——从贝叶斯后验到自助法——但我们无法保证这些方法在新数据上表现良好。
乍看之下，保形预测似乎只是又一个竞争者。但保形预测可以与其他任何不确定性方法结合使用，并且具有许多突出的优势：

- **保证覆盖率**：保形预测生成的预测区间对真实结果具有覆盖率保证
- **易于使用**：保形预测方法只需几行代码即可从头实现
- **模型无关**：保形预测适用于任何机器学习模型
- **无分布假设**：保形预测不依赖任何分布假设
- **无需重新训练**：保形预测无需重新训练模型即可使用
- **应用广泛**：保形预测适用于分类、回归、时间序列预测以及许多其他任务

听起来不错？那么这本书正是你了解这个多功能、易用且强大的工具的绝佳选择，它能帮助你驯服模型中的不确定性。
本书：

- 讲解保形预测背后的直觉
- 演示保形预测如何用于分类和回归
- 展示如何使用Python应用保形预测
- 帮助你快速学习新的保形算法

掌握本书知识，你将能够量化任何模型的不确定性。

## 2 前言

我与保形预测的初次相遇是在多年前，当时我读到一篇关于特征重要性的论文。我并非在寻找不确定性量化方法。尽管如此，我还是尝试理解保形预测，但很快就因未能立即理解这个概念而气馁，于是放弃了。
大约四年后，保形预测不断出现在我的Twitter和其他地方。我试图忽略它，大部分时候也成功了，但某个时刻我开始对理解保形预测产生了兴趣。于是我深入研究，发现了一种我实际上觉得非常直观的方法。
我最喜欢的学习方式是教学，因此我决定以电子邮件课程的形式进行深入探索。在五周的时间里，我的通讯《Mindful Modeler》¹成为了保形预测的课堂。我不知道这个实验结果如何。但很快我就发现许多人渴望学习保形预测。这门课程取得了成功。于是我决定在此基础上，将我所学的关于保形预测的一切整理成书。你现在手中（或内存中）拿着的就是成果。
我喜欢将学术知识转化为实用建议。保形预测正处于一个甜蜜点：学术界兴趣激增，且保形预测在实际数据科学中前景广阔。保形预测背后的数学并不简单。这也是我几年前放弃它的原因之一。但令人惊喜的是，从应用角度来看，保形预测非常简单。扎实的理论、易用性、广泛的适用性——保形预测已经准备就绪。但它目前仍主要存在于学术领域。
通过这本书，我希望能加强从学术到实践的知识转移，将保形预测带入大众视野。

¹https://mindfulmodeler.substack.com/

## 3 本书适合谁

本书面向数据科学家、统计学家、机器学习从业者以及所有其他希望学习如何使用保形预测量化不确定性的建模者。即使你已经在使用某种形式的不确定性量化，保形预测也是你工具箱中一个宝贵的补充。
前提条件：

- 你应该了解机器学习的基础知识
- 具有建模实践经验会有所帮助
- 如果你想跟随代码示例学习，你应该了解Python或其他编程语言的基础知识
- 这包括知道如何安装Python和Python库

本书不是对该主题的学术性介绍，而是一本非常实用的指南。因此，书中不会充斥大量理论和数学，而是提供直观的解释和实践示例。

## 4 保形预测简介

在本章中，你将学习

- 为什么以及何时需要不确定性量化
- 什么是保形预测

### 4.1 我们需要不确定性量化

机器学习模型进行预测，要完全信任这些预测，我们需要知道这些预测的真实确定性程度。
不确定性量化在许多情况下至关重要：

- 当我们使用模型预测来做出决策时
- 当我们希望设计能够处理意外情况的稳健系统时
- 当我们使用机器学习自动化了一项任务，并需要一个指标来判断何时需要人工干预时
- 当我们希望向利益相关者传达与预测相关的不确定性时

量化不确定性的重要性取决于机器学习的应用场景。以下是一些用例：

- 不确定性量化可以通过为评估潜在欺诈索赔的案件工作人员提供背景信息，来改进保险索赔中的欺诈检测。当用于检测欺诈的机器学习模型在预测中存在不确定性时，这一点尤为重要。在这种情况下，案件工作人员可以使用不确定性估计来优先处理索赔审查，并在必要时进行干预。
- 不确定性量化可用于改善银行应用程序的用户体验。虽然将金融交易分类为“租金”、“杂货”等可以在很大程度上通过机器学习实现自动化，但总会有一些交易难以分类。不确定性量化可以识别出棘手的交易，并提示用户进行分类。
- 使用机器学习进行需求预测可以通过不确定性量化得到改进，因为它可以提供关于预测置信度的额外背景信息。在需求必须达到一定阈值才能证明生产合理性的情况下，这一点尤为重要。通过了解预测的不确定性，组织可以就是否继续生产做出更明智的决策。

> **注意**

经验法则是，只要点预测信息量不足，你就需要不确定性量化。

但这种不确定性从何而来？

### 4.2 不确定性有多种来源

预测是测量和收集数据、清理数据以及训练模型的结果。在这个漫长的过程中，不确定性可能在每一步悄然潜入：

- 模型是在数据的随机样本上训练的，这使得模型本身成为一个随机变量。如果你在来自同一分布的不同样本上训练模型，你会得到一个略有不同的模型。
- 有些模型甚至是以非确定性方式训练的。想想神经网络中的随机权重初始化或随机森林中的采样机制。如果你在相同数据上两次训练一个非确定性模型，你会得到两个略有不同的模型。
- 当训练数据集较小时，模型训练中的这种不确定性会更严重。
- 超参数调优、模型选择和特征选择也存在同样的问题——所有这些建模步骤都涉及基于数据随机样本的估计，这增加了建模过程的不确定性。
- 数据可能测量不完美。特征或目标变量可能包含测量误差，例如人们错误填写调查问卷、抄写错误以及测量故障。
- 数据集可能存在缺失值。

一些例子：

- 假设我们正在预测房屋价值。地板类型特征并不总是准确的，因此我们的模型必须处理包含测量误差的数据。由于这个和其他原因，模型并不总能正确预测房屋价值。
- 决策树是出了名的不稳定——数据的微小变化可能导致树的结构产生巨大差异。虽然当只训练一棵树时，这种不确定性是“不可见”的，但当模型重新训练时，它就变得明显了，因为新的树很可能具有不同的分裂方式。
- 图像分类：人类标注者可能对如何分类图像存在分歧。因此，由不同人类标注者组成的数据集将包含不确定性，因为模型永远无法完美预测“正确”的类别，因为真正的类别本身就存在争议。

### 4.3 区分好预测与坏预测

一个训练好的机器学习模型可以看作是一个以特征为输入、输出预测的函数。但并非所有预测的难度都相同。有些预测会非常准确，但另一些则像是模型的随意猜测，如果模型没有输出某种置信度或确定性分数，我们就遇到了问题：我们无法区分好预测和随意猜测。两者都只是由模型输出而已。
想象一个图像分类器，它决定一张图片显示的是猫、狗还是其他动物。深入研究数据，我们发现有些图片中的宠物穿着服装，参见图4.1b。
对于分类，我们至少能了解分类的不确定性程度。看看图4.2中这两个模型概率分数的分布：

### 4.4 其他方法没有保证的覆盖率

有一个分类结果非常明确，因为概率很高。而在另一种情况下，“猫”类别的分类结果很接近，因此我们会认为这个分类的确定性较低。

乍一看，当模型输出概率并用它们来了解不确定性时，我们不是已经完成了吗？不幸的是，并非如此。让我们探讨一下原因。

对于分类问题，我们得到类别概率；贝叶斯模型产生预测后验分布；随机森林可以显示树之间的方差。理论上，我们可以直接依赖这些方法来处理不确定性。如果这样做，我们为什么还需要保形预测呢？

主要问题是，这些方法都没有提供任何合理的¹保证来覆盖真实结果（Niculescu-Mizil and Caruana 2005; Lambrou et al. 2012; Johansson and Gabrielsson 2019; Dewolf et al. 2022）。

- 类别概率：我们不应将这些分数解释为实际概率——它们看起来像概率，但通常未经校准。例如，如果在所有得分为90%的分类中，我们有90%的情况能找到真实类别，那么概率分数就是校准过的。
- 贝叶斯后验预测区间：虽然这些区间表达了我们对正确结果可能位置的信念，但该区间是基于先验的分布假设和为数据选择的分布族。但不幸的是，现实通常比我们所做的简化分布假设更复杂。
- 自助法：用抽样数据重新拟合模型可以让我们了解预测的不确定性。然而，众所周知，自助法会低估真实方差，这意味着90%的预测区间覆盖真实值的概率可能低于90%（Hesterberg 2015）。自助区间通常太窄，尤其是对于小样本。

> **朴素方法**
>
> 朴素方法是直接相信模型输出的不确定性分数——置信区间、方差、贝叶斯后验、多类别概率。问题在于：你不能期望这些结果是良好校准的。

### 4.5 保形预测填补了空白

保形预测是一组方法，它将不确定性分数转化为严格的分数。“严格”意味着输出具有概率保证，能够覆盖真实结果。

保形预测改变了预测的形态：它将点预测转化为预测区域。²对于多类别分类，它将类别输出转化为类别集合：

保形预测具有许多优势，使其成为一种有价值的工具：

- **无分布假设**：对数据分布没有假设，不像贝叶斯方法需要指定先验和数据分布
- **模型无关**：保形预测可以应用于任何预测模型
- **覆盖率保证**：生成的预测集具有以特定概率覆盖真实结果的保证

> ⚠️ 警告
>
> 保形预测有一个重要假设：可交换性。如果用于校准的数据与你想量化预测不确定性的数据非常不同，那么覆盖率保证就会失效。例如，对于保形时间序列预测，可交换性被放宽，但需要其他假设。

在我们深入探讨理论和直觉之前，让我们先看看保形预测的实际应用。

## 5 在Python中开始使用保形预测

在本章中，你将学习：

- 为什么天真地相信类别概率是不好的
- 如何在Python中使用MAPIE库进行保形预测
- 如何自己实现一个简单的保形预测算法

### 5.1 安装软件

要在你的机器上运行本书中的示例，你需要安装Python和一些库。以下是我使用的库及其版本：

- Python (3.10.7)
- scikit-learn (1.2.0)
- MAPIE¹ (0.6.1)
- pandas (1.5.2)
- matplotlib (3.6.2)

在我们深入探讨保形预测的任何理论之前，让我们先通过一个代码示例来感受一下。

¹https://mapie.readthedocs.io/en/latest/index.html

### 5.2 让我们来分类一些豆子

一家（虚构的）豆子公司使用机器学习将干豆²自动分类为7个不同品种之一：Barbunya、Bombay、Cali、Dermason、Horoz、Seker和Sira。

豆子数据集包含13,611颗豆子（Koklu and Ozkan 2020）。每一行代表一颗干豆，包含8个测量值，如长度、圆度和坚实度，此外还有作为预测目标的品种。

不同品种具有不同的特征，因此对其进行分类并按品种销售豆子是合理的。种植正确的品种对于产量和疾病防治很重要。使用机器学习自动化这项分类任务可以节省大量原本需要手动完成的时间。

以下是下载数据的方法：

```python
import os
import wget
import zipfile
from os.path import exists

# Download if not available
bean_data_file = "./DryBeanDataset/Dry_Bean_Dataset.xlsx"
base = "https://archive.ics.uci.edu/ml/machine-learning-databases/"
dataset_number = "00602"
if not exists(bean_data_file):
    filename = "DryBeanDataset.zip"
    url = base + dataset_number + "/" + filename
    wget.download(url)
    with zipfile.ZipFile(filename, 'r') as zip_ref:
        zip_ref.extractall('./')
    os.remove(filename)
```

²干豆不要与干豆混淆。嗯，你买的是干的干豆，但并非所有干豆都是干豆。明白了吗？干豆是一种在土耳其等地食用的豆子（小而白）。

这个模型是由很久以前离开公司的一位传奇人物在远古时代训练的。它是一个朴素贝叶斯模型。而且它很糟糕。这是他的代码：

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder
from sklearn.naive_bayes import GaussianNB

# Read in the data from Excel file
bean_data_file = "./DryBeanDataset/Dry_Bean_Dataset.xlsx"
beans = pd.read_excel(bean_data_file)
# Labels are characters but should be integers for sklearn
le = LabelEncoder()
beans["Class"] = le.fit_transform(beans["Class"])
# Split data into classification target and features
y = beans["Class"]
X = beans.drop("Class", axis = 1)

# Split of training data
X_train, X_rest1, y_train, y_rest1 = train_test_split(
    X, y, train_size=10000, random_state=2
)

# From the remaining data, split of test data
X_test, X_rest2, y_test, y_rest2 = train_test_split(
    X_rest1, y_rest1, train_size=1000, random_state=42
)

# Split remaining into calibration and "new" data
X_calib, X_new, y_calib, y_new = train_test_split(
    X_rest2, y_rest2, train_size=1000, random_state=42
)

# Fit the model
model = GaussianNB().fit(X_train, y_train)
```

¹一些方法，例如贝叶斯后验，实际上确实有覆盖真实值的保证。然而，这取决于建模假设，如先验和数据分布。对于几乎所有实际应用来说，这种分布假设都是过度简化的，并且很可能被违反。因此，你不能依赖基于强假设的覆盖率保证。

²置信区间（或贝叶斯后验）与预测区间之间存在差异。后者量化了预测的不确定性，因此可以应用于任何预测模型。前者仅对逻辑回归等参数模型有意义，并描述模型参数的不确定性。

我们没有将数据仅划分为训练集和测试集，而是将13,611颗豆子划分为：

- 10,000个数据样本（X_train, y_train）用于训练模型
- 1,000个数据样本（X_test, y_test）用于评估模型性能
- 1,000个数据样本（X_calib, y_calib）用于校准（稍后详述）
- 剩余的1,611个数据样本（X_new, y_new）用于保形预测步骤和评估保形预测器（稍后详述）

这位老兄甚至懒得调整超参数或进行模型选择。哎呀。好吧，让我们看看预测性能：

```python
from sklearn.metrics import confusion_matrix
# Check accuracy
y_pred = model.predict(X_test)
print("Accuracy:", (y_pred == y_test).mean())
# Create the confusion matrix
cm = confusion_matrix(y_test, y_pred)
print(pd.DataFrame(cm, index=le.classes_, columns=le.classes_))
```

准确率：0.758

| | BARBUNYA | BOMBAY | CALI | DERMASON | HOROZ | SEKER | SIRA |
|---|---|---|---|---|---|---|---|
| BARBUNYA | 46 | 0 | 47 | 0 | 6 | 0 | 4 |
| BOMBAY | 0 | 33 | 0 | 0 | 0 | 0 | 0 |
| CALI | 20 | 0 | 81 | 0 | 3 | 0 | 0 |
| DERMASON | 0 | 0 | 0 | 223 | 0 | 32 | 9 |
| HOROZ | 0 | 0 | 4 | 3 | 104 | 0 | 22 |
| SEKER | 2 | 0 | 0 | 26 | 1 | 127 | 22 |
| SIRA | 0 | 0 | 0 | 10 | 10 | 21 | 144 |

测试数据中75.80%的豆子被正确分类。如何解读这个混淆矩阵：行表示真实类别，列表示预测类别。例如，有47颗BARBUNYA豆子被错误地分类为CALI。

不同类似乎具有不同的分类难度，例如Bombay在测试数据中总是被正确分类，但Barbunya只有一半的时间被正确分类。

总体而言，这个模型并非最佳模型。<sup>3</sup>

不幸的是，这个模型无法轻易替换，因为它与豆子公司后端的其他部分纠缠不清，难以分割。而且没人愿意成为从这个像叠叠乐塔一样的后端中抽错积木的那个人。

这家干豆公司遇到了麻烦。几位客户投诉说，他们购买了一袋特定品种的豆子，但里面混入了太多其他品种的豆子。

豆子公司召开了一次紧急会议，决定推出高端产品，保证所标称豆子品种的百分比。例如，一袋标有“Seker”的豆子应至少含有95%的Seker豆子。

### 5.3 第一次尝试：一种朴素的方法

很好，现在所有的压力都落在了数据科学家身上，她需要基于这个糟糕的模型提供这样的保证。她的第一种方法是处理不确定性的“朴素方法”，即采用概率输出并相信它们。因此，她不是仅仅使用类别，而是采用预测的概率分数，如果该分数高于95%，这颗豆子就会被放入95%的袋中。

目前还不清楚对于那些不符合任何类别标准的豆子该怎么办，但员工中最受欢迎的选择似乎是做成炖菜。数据科学家并不完全信任模型分数，因此她检查了这种朴素方法的覆盖率。幸运的是，她可以获得新的、带标签的数据，用来估计她的方法效果如何。

她获取了新数据的概率预测，只保留预测概率>=0.95的豆子，并检查真实标签是否真的在那个95%的袋中。

<sup>3</sup> 其他模型，如随机森林，对于这个数据集更可能经过校准。但我是后来才发现这一点的，当时我已经对这个数据集投入了相当多的精力。而且我喜欢这些数据，所以我们继续使用这个例子。在复杂系统中，比如遗留代码等，陷入次优解决方案的情况并不少见。

```python
# Get the "probabilities" from the model
predictions = model.predict_proba(X_calib)
# Get for each instance the highest probability
high_prob_predictions = np.amax(predictions, axis=1)
# Select the predictions where probability over 99%
high_p_beans = np.where(high_prob_predictions >= 0.95)
# Let's count how often we hit the right label
its_a_match = (model.predict(X_calib) == y_calib)
coverage = np.mean(its_a_match.values[high_p_beans])
print(round(coverage, 3))
```

0.896

理想情况下，95%或更多的豆子应该具有预测的类别，但她发现95%的袋中只包含89.6%的正确品种。

现在怎么办？

她可以使用Platt缩放或等回归等方法来校准这些概率，但同样，无法保证新数据的正确覆盖率。

但她有了一个想法。

### 5.4 第二次尝试：保形分类

数据科学家决定以不同的方式思考这个问题：她不从概率分数开始，而是从如何获得95%的覆盖率保证开始。

她能否为每颗豆子生成一组预测，使得真实类别以95%的概率被覆盖？这似乎是一个找到正确阈值的问题。

因此她做了以下事情：

她忽略了输出可能是概率这一点。相反，她使用模型“概率”来构建一个不确定性的度量：

$s_i = 1 - f(x_i)[y_i]$

这是一个稍微不严谨的符号，表示我们用1减去模型对真实类别的分数。例如，如果第8颗豆子的真实标签是“Seker”，而Seker的概率分数是0.9，那么$s_8 = 0.1$。在保形预测的术语中，这个$s_i$分数被称为不一致性分数。

> **不一致性分数**

新数据点的不一致性分数$s_i$衡量的是，在给定$x_i$的模型输出的情况下，一个建议的结果$y$看起来有多不寻常。为了决定哪些可能的$y$是“保形的”（并共同构成预测区域），保形预测会计算一个阈值。这个阈值基于校准数据的不一致性分数及其真实标签。

然后她执行以下步骤来找到阈值：

1. 从未用于模型训练的数据开始
2. 计算分数$s_i$
3. 将分数从低（确定）到高（不确定）排序
4. 计算阈值$\hat{q}$，使得95%的$s_i$小于该值（即95%分位数）

因此，选择该阈值是为了覆盖95%的真实豆子类别。

在Python中，这个过程只需几行代码即可完成：

```python
# Size of calibration data
n = len(X_calib)
# Get the probability predictions
predictions = model.predict_proba(X_calib)
# We only need the probability for the true class
prob_true_class = predictions[np.arange(n), y_calib]
# Turn into uncertainty score (larger means more uncertain)
scores = 1 - prob_true_class
```

接下来，她需要找到截止点。

```python
# Setting the alpha so that we get 95% prediction sets
alpha = 0.05
# define quantile
q_level = np.ceil((n+1)*(1-alpha))/n
qhat = np.quantile(scores, q_level, method='higher')
```

分位数水平（基于α）需要进行有限样本修正来计算相应的分位数$\hat{q}$。在这种情况下，0.95乘以了$(n+1)/n$，这意味着当$n = 1000$时，$q_{level} = 0.951$。

如果我们可视化这些分数，可以看到关键在于在正确的位置进行截断：

```python
import matplotlib.pyplot as plt

# Get the "probabilities" from the model
predictions = model.predict_proba(X_calib)
# Get for each instance the actual probability of ground truth
prob_for_true_class = predictions[np.arange(len(y_calib)),y_calib]
# Create a histogram
plt.hist(1 - prob_for_true_class, bins=30, range=(0, 1))
# Add a title and labels
plt.xlabel("1 - s(y,x)")
plt.ylabel("Frequency")
plt.show()
```

![](img/2a976e9cbe102232182905ad68dde250_26_0.png)

阈值如何发挥作用？

对于上图，我们会截断所有高于$\hat{q} = 0.99906$的值。因为对于分数$s_i$低于0.99906（等价于类别“概率”> 0.001）的豆子，我们可以确信在95%的情况下包含了正确的类别。

但有一个问题：对于某些数据点，会有不止一个类别超过阈值。但预测集不是缺陷，而是保形预测的一个特性。

> **预测集**

预测集——对于多分类任务——是一个包含一个或多个类别的集合。保形分类为每个实例提供一个集合。

为了生成新数据点的预测集，数据科学家必须将所有低于阈值$\hat{q}$的类别组合成一个集合。

```python
prediction_sets = (1 - model.predict_proba(X_new) <= qhat)
```

让我们看看3颗“新”豆子（X_new）的预测集：

### 5.5 MAPIE入门

数据科学家也可以使用MAPIE⁴，一个用于共形预测的Python库。

⁴https://mapie.readthedocs.io/en/latest/index.html

```python
from mapie.classification import MapieClassifier

cp = MapieClassifier(estimator=model, cv="prefit", method="score")
cp.fit(X_calib, y_calib)

y_pred, y_set = cp.predict(X_new, alpha=0.05)
y_set = np.squeeze(y_set)
```

我们不再使用朴素贝叶斯模型对象，而是将模型视为一个MapieClassifier对象。如果你熟悉sklearn库，那么使用MAPIE中的对象会感觉很自然。这些MAPIE对象拥有`.fit`函数和`.predict()`函数，就像sklearn模型一样。MapieClassifier可以看作是我们原始模型的一个包装器。

![](img/2a976e9cbe102232182905ad68dde250_28_0.png)

当我们使用这个共形分类器的“predict”方法时，我们既得到通常的预测结果（“y_pred”），也得到共形预测的集合（“y_set”）。可以为α指定多个值。但在上面的代码中只指定了一个值，因此生成的y_set是一个形状为(1000, 7, 1)的数组，这意味着1000个数据点、7个类别和1个α值。`np.squeeze`函数移除了最后一个维度。

让我们看看一些生成的预测集合。由于`cp_score`只在对应的类别索引处包含“True”和“False”，我们必须使用类别标签来获得可读的结果。以下是豆子的前5个预测集合：

```python
for i in range(5):
    print(le.classes_[y_set[i]])
```

```
['DERMASON']
['DERMASON']
['DERMASON' 'SEKER']
['DERMASON']
['DERMASON' 'SEKER']
```

这些预测集合的大小为1或2。让我们看看X_new中的所有其他豆子：

```python
# 首先计算每个豆子的类别数量
set_sizes = y_set.sum(axis=1)
# 使用pandas计算每种大小出现的次数
print(pd.Series(set_sizes).value_counts())
```

```
2    871
1    506
3    233
4      1
dtype: int64
```

大多数集合的大小为1或2，包含3个品种的集合少得多，只有一个集合包含4个品种的豆子。

如果我们让α变小，即我们希望真实类别在其中的概率很高，情况就会有所不同。

```python
y_pred, y_set = cp.predict(X_new, alpha=0.01)
# 移除1维维度
y_set = np.squeeze(y_set)
for i in range(4):
    print(le.classes_[y_set[i]])
```

```
['DERMASON']
['DERMASON' 'SEKER']
['DERMASON' 'SEKER']
['DERMASON']
```

我们再次查看集合大小的分布：

```python
set_sizes = y_set.sum(axis=1)
print(pd.Series(set_sizes).value_counts())
```

```
3    780
2    372
4    236
1    222
5      1
dtype: int64
```

正如预期的那样，α值越小，我们得到的集合越大。这是因为α越低，集合就必须越频繁地覆盖真实参数。因此，我们已经可以看到集合大小和覆盖率之间存在权衡。我们为更高的覆盖率付出了更大集合大小的代价。这就是为什么100%的覆盖率（α = 0）会产生一个愚蠢的解决方案：它只会为每个豆子在每个集合中包含所有豆子品种。

如果我们想查看不同α下的结果，可以向MAPIE传递一个数组。MAPIE随后会自动计算所有不同α置信水平的集合。我们只需确保使用第三个维度来选择正确的值：

```python
y_pred, y_set = cp.predict(X_new, alpha=[0.1, 0.05])
# 获取第10个观测值和第二个alpha（0.05）的预测集合
print(le.classes_[y_set[10,:,1]])
```

```
['HOROZ' 'SIRA']
```

我们还可以创建一个pandas DataFrame来保存结果，这样打印出来会更美观：

```python
y_pred, y_set = cp.predict(X_new, alpha=0.05)
y_set = np.squeeze(y_set)
df = pd.DataFrame()

for i in range(len(y_pred)):
    predset = le.classes_[y_set[i]]
    # 创建一个包含计算值的新DataFrame
    temp_df = pd.DataFrame({
        "set": [predset],
        "setsize": [len(predset)]
    }, index=[i])
    # 将新DataFrame与现有DataFrame连接
    df = pd.concat([df, temp_df])

print(df.head())
```

```
          set  setsize
0  [DERMASON]        1
1  [DERMASON]        1
2  [DERMASON, SEKER]  2
3  [DERMASON]        1
4  [DERMASON, SEKER]  2
```

使用共形预测和MAPIE是一次很棒的体验。但这些结果真的是豆子公司所寻找的吗？我们将在分类章节中了解为什么豆子CEO可能庆祝得太早了。提示：共形预测器的覆盖率保证仅在平均意义上成立——不一定对每个类别都成立。

> **覆盖率**
>
> 包含真实标签的预测集合所占的百分比

下一章是关于共形预测背后的直觉。

## 6 共形预测背后的直觉

在本章中，你将学习

- 共形预测在直觉层面如何工作
- 共形预测的一般“配方”
- 与模型评估的相似之处

假设你有一个输出概率的图像分类器，但你想要具有真实类别保证覆盖率的预测集合。

首先，我们将校准数据集的预测从确定到不确定进行排序。校准数据集必须与训练数据集分开。对于图像分类器，我们可以使用 $s_i = 1 - f(x_i)[y_i]$ 作为所谓的非一致性分数，其中 $f(x_i)[y_i]$ 是模型对真实类别的概率输出。此过程将所有图像放置在分类确定性程度的某个尺度上，如下图所示。

> ⚠️ 不要使用训练数据进行校准
>
> 模型倾向于过拟合训练样本，这反过来会使其非一致性分数产生偏差。如果我们使用训练数据进行校准，阈值很可能太小，因此覆盖率会太低（低于 $1 - \alpha$）。保证的覆盖率仅在使用未用于训练模型的数据进行校准时才有效。

左边的狗模型输出为0.95，因此得到 s = 0.05，但右边穿着诡异服装的狗迷惑了神经网络。这张诡异的图像在狗类别上只得到0.15的分数，这转化为 s = 0.85。

![](img/2a976e9cbe102232182905ad68dde250_33_0.png)

图6.1：来自校准数据的图像，按从确定到不确定排序

我们依赖这种图像排序将图像分为确定（或一致）和不确定两类。每个部分的大小取决于用户选择的置信水平 $\alpha$。

如果 $\alpha = 0.1$，那么我们希望90%的不匹配出现在“确定”部分。找到阈值很容易，因为这意味着计算分位数 $\hat{q}$：90%（$= 1 - \alpha$）的图像低于该分数值，10%（$= \alpha$）高于该分数值：

在这个例子中，可怕的狗落入了不确定区域。

共形预测要求的另一个假设是可交换性。

> **可交换性**
>
> 为了使覆盖率保证成立，校准数据必须与我们预期的新数据“可交换”。例如，如果它们是从同一分布中随机抽取的，那么它们就是可交换的。如果它们来自不同的分布，它们可能不可交换。
>
> 例如，时间序列数据就不可交换，因为时间顺序很重要。我们将看到共形预测如何仍然可以适应这种情况。

### 6.1 保形预测是一种通用方法

用于分类的保形预测与用于回归的保形预测有所不同。例如，我们使用不同的非一致性得分，保形分类产生预测集，而保形回归产生预测区间。即使在分类中，也存在许多不同的保形预测算法。然而，所有保形预测算法都大致遵循相同的通用方法。这很好，因为它使得学习新的保形预测算法变得更容易。

保形预测包含三个步骤：训练、校准和预测。

**训练** 步骤如你所料：

- 1. 将数据划分为训练集和校准集
- 2. 在训练数据上训练模型

**校准** 步骤是魔法发生的地方：

- 1. 计算校准数据的不确定性得分（也称为非一致性得分）
- 2. 将得分从确定到不确定进行排序
- 3. 确定一个置信水平 $\alpha$（$\alpha = 0.1$ 意味着 90% 的覆盖率）
- 4. 找到分位数 $\hat{q}$，使得 $1 - \alpha$（乘以一个有限样本修正因子）的非一致性得分小于该值

**预测** 步骤是你如何使用校准后的得分：

- 1. 计算新数据的非一致性得分
- 2. 选择所有产生低于 $\hat{q}$ 得分的 y 值
- 3. 这些 y 值构成你的预测集或预测区间

在分类的情况下，y 值是类别；在回归的情况下，y 值是所有可能被预测的值。

保形预测算法之间的一个主要区别在于非一致性得分的选择。此外，它们在通用方法的细节上也可能有所不同，并略有偏离。在某种程度上，这个通用方法并不完全准确，或者更确切地说，它描述的是一个特定版本的保形预测，称为**分裂保形预测**。仅将数据分裂一次为训练集和校准集并不是对数据的最佳利用。如果你熟悉机器学习中的评估方法，你不会对以下扩展感到惊讶。

### 6.2 理解与样本外评估的相似之处

到目前为止，我们学习了使用单次分裂为训练集和校准集的保形预测。但你也可以使用以下方法进行重复分裂：

- k 折交叉分裂（类似于交叉验证）
- 自助法（bootstrapping）
- 留一法（也称为 jackknife）

这些听起来熟悉吗？如果你熟悉机器学习算法的评估和调优，那么你已经了解了这些重采样策略。

> **归纳保形预测**

依赖于将数据分裂为训练集和校准集的保形预测版本称为**归纳**或**分裂保形预测**。另一种方法是**传导**或**完全保形预测**（见下一个方框）。

为了评估或调优机器学习模型，你也必须使用未用于模型训练的数据。因此，我们在保形预测中遇到相同的选择是有道理的，我们同样需要在尽可能多地使用数据训练模型和拥有“新鲜”数据用于校准之间找到平衡。

对于交叉保形预测，你将数据分成若干份，例如 10 份。你将前 9 份一起用于训练模型，并为剩余的 1/10 计算非一致性得分。你重复此步骤 9 次，使得每一份数据都曾作为校准集。最终，你得到了整个数据集的非一致性得分，并可以像单次分裂场景一样继续计算保形预测的分位数。

如果你将交叉保形预测推向极致，就得到了**留一法（LOO）**，也称为 jackknife，即总共训练 n 个模型，每个模型使用 n-1 个数据点（$n$ 是训练和校准数据点的总数）。

这三种选项都是保形预测的归纳方法。另一种方法是传导或完全保形预测。

> **传导保形预测**

传导保形预测（也称为完全保形预测）使用整个数据集，包括新数据点，来创建预测区域。传导保形预测不划分数据，而是多次重新拟合模型以产生预测区域：为了获得新数据点的预测集，模型必须针对 $y_{new}$ 的每个可能值重新训练。本书不涵盖传导保形预测。

你应该选择哪种方法？

- 单次分裂：计算成本最低。导致预测集的方差较高，并且对数据的利用不是最优的。忽略了模型重新拟合带来的方差。如果重新拟合模型成本很高，则更可取。
- 留一法（LOO）：最昂贵，因为你需要训练 n 个模型。LOO 方法可能产生更小的预测集/区间，因为模型在使用更多数据点训练时通常更稳定。如果模型重新拟合速度快和/或数据集较小，则更可取。
- 交叉验证和其他重采样方法：在单次分裂和 LOO 之间的折中。

在 MAPIE Python 库中，切换重采样技术就像更改一个参数一样简单。以下代码使用分裂策略创建一个保形回归对象。

```
cp = MapieRegressor(model, cv="prefit")
```

你可以通过更改 CV 选项将保形回归改为交叉分裂：

```
cp = MapieRegressor(model, cv=10)
```

> ⚠️ 警告

如果你完全不指定 cv 选项，MAPIE 将使用 5 折交叉分裂——即使你已经训练了模型。

进入校准步骤对于所有“cv”选项都是相同的——对于交叉分裂或留一法，只是需要更长时间，因为模型被训练了多次。

```
cp.fit(x_calib, y_calib)
```

### 6.3 如何解释预测区域与覆盖率

共形预测中预测区域的解释取决于具体任务。对于分类任务，我们得到的是预测集；对于回归任务，则得到预测区间。覆盖率保证——即真实结果被预测区域覆盖的概率——是共形预测的核心。

例如，若期望覆盖率为90%（$\alpha = 0.1$），我们预期90%的预测区域能覆盖真实结果。这并不意味着每个单独的预测区域都有90%的概率包含真实结果。如果你有10个预测区域，可以预期其中9个会覆盖真实类别。但实际可能出现10个全覆盖、下次8个覆盖等情况。就像掷骰子：平均每6次会出现一次五点，但仅是平均而言。这种保证是“边际的”，即针对校准/新数据分布的样本平均而言（记住可交换性假设）。

预测区域可视为具有频率派解释的随机变量。即它们遵循概率的频率派解释，类似于线性回归模型中系数的置信区间。由于真实值被视为固定值，而预测区域是随机变量，因此说真实值“落入”区间是错误的。因为真实值固定但未知。此外，若只有一个区间，我们无法做出概率陈述，因为它只是预测区域随机变量的一次实现。它要么覆盖真实值，要么不覆盖，不受概率支配。我知道这很吹毛求疵，但事实如此。相反，我们只能讨论这些预测区域在长期中的平均行为，例如区域“变量”在重复观测中的表现。

### 6.4 共形预测与监督学习

从监督学习的思维模式来看，共形预测作为一种方法非常合理。在监督机器学习中，评估至关重要。评估必须在样本外进行，即训练数据与评估数据需分离。同时要求评估数据具有真实标签。这与共形预测非常相似——共形预测也需要一个校准数据集，且同样要求有真实标签可用。

我喜欢将共形预测视为将监督学习思维模式部分应用于不确定性量化。当然，这是简化说法，因为要求独立校准数据的真正动机涉及数学和统计理论。但与监督学习中模型评估的相似性确实存在，理解监督学习思维模式有助于理解共形预测。

> **无耻自荐**

若想了解更多不同的建模思维模式——从频率派推断到强化学习——我的著作《建模思维模式：从数据学习的多元文化》<sup>a</sup>将为你全面解析。

![《建模思维模式》书籍封面](image)

<sup>a</sup>https://christophmolnar.com/books/modeling-mindsets/

![](img/2a976e9cbe102232182905ad68dde250_41_0.png)

## 7 分类

本章将深入探讨分类问题。你将学习：

- 如何将共形预测应用于分类模型
- 边际覆盖率与条件覆盖率的区别
- 具体将学习以下方法：
    - 朴素方法
    - 分数方法（Sadinle等，2019）
    - 自适应预测集（APS）（Angelopoulos等，2020；Romano等，2020）
    - Top K（Angelopoulos等，2020）
    - 正则化APS（RAPS）（Angelopoulos等，2020）
    - 组平衡共形分类（Angelopoulos和Bates，2021）
    - 类别条件共形分类（Derhacobian等）

所有这些方法都生成预测集：

好消息：本文介绍的所有共形分类方法均已在MAPIE Python库中实现。

更好的消息：本文介绍的所有共形分类方法均适用于任何数据类型的输入特征。无论是图像分类器、表格分类器还是文本分类器等，所有方法均适用。唯一要求是输出需包含每个类别的某种（概率）分数。

### 7.1 回到豆子案例

我们将再次通过豆子案例进行讲解。若尚未下载豆子数据集，请参阅[入门章节](https://example.com)。为方便起见，此处再次提供训练豆子分类模型的代码：

![](img/2a976e9cbe102232182905ad68dde250_43_0.png)

图7.1：预测集

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder
from sklearn.naive_bayes import GaussianNB

# Read in the data from Excel file
bean_data_file = "./DryBeanDataset/Dry_Bean_Dataset.xlsx"
beans = pd.read_excel(bean_data_file)
# Labels are characters but should be integers for sklearn
le = LabelEncoder()
beans["Class"] = le.fit_transform(beans["Class"])
# Split data into classification target and features
y = beans["Class"]
X = beans.drop("Class", axis = 1)

# Split of training data
X_train, X_rest1, y_train, y_rest1 = train_test_split(
    X, y, train_size=10000, random_state=2
)

# From the remaining data, split of test data
X_test, X_rest2, y_test, y_rest2 = train_test_split(
    X_rest1, y_rest1, train_size=1000, random_state=42
)

# Split remaining into calibration and "new" data
X_calib, X_new, y_calib, y_new = train_test_split(
    X_rest2, y_rest2, train_size=1000, random_state=42
)

# Fit the model
model = GaussianNB().fit(X_train, y_train)
```

本例中，我们将尝试不同的共形预测方法，所有方法都生成预测集而非仅输出最高类别或类别概率。所有方法均在MAPIE中实现，可按如下方式加载：

```python
from mapie.classification import MapieClassifier
from mapie.metrics import classification_coverage_score
from mapie.metrics import classification_mean_width_score
```

第一行加载MapieClassifier，用于对分类模型进行共形化处理。第二、三行加载用于评估预测集的函数。

### 7.2 朴素方法无效

朴素方法是直接采用概率值并假设其已充分校准。因此，为生成至少具有$1 - \alpha$概率的预测集，我们采用以下朴素方法：对每个数据实例，从最高概率开始累加“概率”，直到累计分数超过$1 - \alpha$。

```python
# Initialize the MapieClassifier
mapie_score = MapieClassifier(model, cv="prefit", method="naive")
# Calibration step
mapie_score.fit(X_train, y_train)
# Prediction step
y_pred, y_set = mapie_score.predict(X_new, alpha=0.05)
# Removing the alpha-dimension
y_set = np.squeeze(y_set)
```

> **注意**

朴素方法不依赖校准数据。因此在`mapie_score.fit()`中使用何种数据并无影响。但若跳过此步骤，MAPIE将报错。

现在评估该方法。我们将关注预测集的平均大小——在保证覆盖率的前提下，越小越好。同时检查为数据集X_new生成的预测集的覆盖率，因为我们有对应的真实标签y_new。

幸运的是，MAPIE已实现覆盖率和集合大小的计算函数，可快速评估朴素方法的性能。

```python
cov = classification_coverage_score(y_new, y_set)
setsize = classification_mean_width_score(y_set)
print('Coverage: {:.2%}'.format(cov))
print('Avg. set size: {:.2f}'.format(setsize))
```

```
Coverage: 90.32%
Avg. set size: 1.41
```

如预期所示，覆盖率过低，因为训练数据中的分数不适合确定阈值$\hat{q}$。模型过于自信，导致新数据的覆盖率不足。

### 7.3 分数方法简单但不自适应

我们尝试的第一个共形方法是分数方法。这是[入门章节](https://mapie.readthedocs.io/en/latest/GettingStarted.html)中虚构数据科学家使用的方法。

#### 7.3.1 工作原理

评分方法遵循标准的共形预测流程。我们从训练和校准步骤开始：

-   将数据划分为训练集和校准集（大小为 $n_{cal}$）
-   在训练数据上训练模型
-   计算非一致性分数
    -   计算校准数据的预测值 $\hat{f}(x)$
    -   仅保留真实类别对应的概率 $\hat{f}(x_i)[y_i]$
    -   计算非一致性分数 $s_i = 1 - \hat{f}(x_i)[y_i]$
-   计算分位数水平：$q_{level} = 1 - \text{ceil}((n_{cal} + 1)(1 - \alpha))/n_{cal}$
-   计算分数 $s_i$ 的 $q_{level}$ 分位数 $\hat{q}$

分位数水平是 $1 - \alpha$ 乘以 $(n_{cal} + 1)/n_{cal}$，这作为一个有限样本修正项。该项仅在校准数据集较小时相关：若 $\alpha = 0.05$ 且 $n_{cal} = 50$，则 $q_{level} = 0.97$。若 $n_{cal} = 1000$，则 $q_{level} = 0.951$。

现在我们可以使用这个阈值 $\hat{q}$ 为新数据创建预测集：

-   获取一个新样本 $x_{new}$
-   对所有类别 $y$ 计算 $s(y, x_{new})$
-   选择所有满足 $s(y, x_{new}) \leq \hat{q}$ 的类别 $y$

现在我们可以享受具有以下边际覆盖保证的预测集：

$$1 - \alpha \leq \mathbb{P}(Y_{new} \in C(X_{new})) \leq 1 - \alpha + \frac{1}{n_{cal} + 1}$$

请注意，这里不仅有下界，还有上界。校准集越大，上界越紧。

#### 7.3.2 MAPIE 中的评分方法

在 MAPIE 中，我们可以通过选择 method='score' 来使用评分方法：

```python
mapie_score = MapieClassifier(model, cv='prefit', method='score')
mapie_score.fit(X_calib, y_calib)
y_pred, y_set = mapie_score.predict(X_new, alpha=0.05)
y_set = np.squeeze(y_set)
```

让我们分析预测集的覆盖率和大小。为此，我们再次使用新数据 (X_new, y_new)。

```python
cov = classification_coverage_score(y_new, y_set)
setsize = classification_mean_width_score(y_set)
print('Coverage: {:.2%}'.format(cov))
print("Avg. set size: {:.2f}".format(setsize))
```

Coverage: 96.28%
Avg. set size: 1.83

考虑到 $\alpha = 0.05$（这意味着预测集应有 95% 的覆盖率），现在的覆盖率是良好的。平均集合大小也相当小，这是好事。但使用评分方法并非一切顺利。

#### 7.3.3 评分方法缺乏适应性

虽然所有共形预测方法都保证边际覆盖率，但评分方法并不能适应每个分类的难度。

> **边际覆盖率**

边际覆盖率意味着**平均而言**，$1-\alpha$ 的预测区域包含新数据样本的真实标签。所有共形预测器都保证边际覆盖率。边际覆盖率可以估计为预测集覆盖新数据集（与校准集可交换）真实类别的百分比。

但我们无法保证每个数据点的覆盖率都是 $1 - \alpha$，甚至无法保证数据中的分组（例如每个类别）的覆盖率都是 $1 - \alpha$。也许一种豆子比另一种豆子更难分类。那么很可能一个类别的覆盖率高于 $1 - \alpha$，而另一个类别的覆盖率低于 $1 - \alpha$，但平均覆盖率是 $1 - \alpha$（即达到了边际覆盖率）。

如果你希望共形预测器也能为数据分组，甚至为特征空间中的任何点实现覆盖率保证，那么我们称之为条件覆盖率。

> **条件覆盖率**

条件覆盖率意味着 $1 - \alpha$ 的覆盖率不仅在平均意义上成立，而且在给定某些特征或数据分组的条件下也成立。完美的条件覆盖率（分解到每个数据点）无法保证，只能尝试实现。为定义的分组实现条件覆盖率是可能的。

对于虚构的带保证销售豆子的用例，类别条件覆盖率至关重要。边际覆盖率对此用例不够，因为一个或多个品种的覆盖率可能低于边际覆盖率（因此其他品种的覆盖率会高于它）。

由于我们有未使用过的数据 (X_new, y_new)，我们可以按类别检查覆盖率。为此，我们首先定义一个计算每个类别覆盖率的函数：

```python
def class_wise_performance(y_new, y_set, classes):
    df = pd.DataFrame()
    # Loop through the classes
    for i in range(len(classes)):
        # Calculate the coverage and set size for the current class
        ynew = y_new.values[y_new.values == i]
        yscore = y_set[y_new.values == i]
        cov = classification_coverage_score(ynew, yscore)
        size = classification_mean_width_score(yscore)

        # Create a new dataframe with the calculated values
        temp_df = pd.DataFrame({
            "class": [classes[i]],
            "coverage": [cov],
            "avg. set size": [size]
        }, index = [i])

        # Concatenate the new dataframe with the existing one
        df = pd.concat([df, temp_df])
    return(df)
```

我们可以将此函数应用于我们的新数据和相应的预测集。

```python
print(class_wise_performance(y_new, y_set, le.classes_))
```

| class | coverage | avg. set size |
|---|---|---|
| 0 BARBUNYA | 0.925287 | 2.137931 |
| 1 BOMBAY | 1.000000 | 1.000000 |
| 2 CALI | 0.965909 | 2.130682 |
| 3 DERMASON | 0.972906 | 1.463054 |
| 4 HOROZ | 0.938525 | 1.872951 |
| 5 SEKER | 0.970213 | 2.017021 |
| 6 SIRA | 0.974277 | 1.974277 |

豆子品种 BARBUNYA 的覆盖率最低，约为 92.53%。
总的来说，情况看起来不算太糟，但当然，每次训练新模型时情况都可能发生变化。

但有些奇怪的事情发生了：BOMBAY 品种的覆盖率是 100%。发生这种情况有一个简单的解释。正如我们在[入门章节](https://mapiereadthedocs.io/en/latest/getting_started.html)的混淆矩阵中看到的，BOMBAY 很容易分类。为了将覆盖率降低到 95%，MAPIE 将不得不开始人为地生成空预测集。MAPIE 开发者的一个设计决策是不产生空集。空集难以解释。如果你对这个话题感兴趣，请查看[问答章节](https://mapiereadthedocs.io/en/latest/faq.html)中的讨论。

> ⚠️ 警告

如果你需要预测集具有适应性，请不要使用评分方法。

最好使用旨在实现适应性的选项。在分类中有几种方法可以获得自适应预测集，我们将在接下来的章节中学习所有这些方法。

-   APS 和 RAPS 是自适应方法
-   分组平衡共形预测保证数据分组的覆盖率
-   类别条件共形预测保证所有类别的覆盖率

> 💡 结论：评分方法

评分方法易于实现和理解。它提供了覆盖率的上下界，并且与其他共形分类方法相比，产生的平均预测集最小。然而，该方法不具有适应性：覆盖率保证仅在平均意义上成立。困难的分类案例可能有太小的预测集，而简单的案例可能有太大的预测集。

### 7.4 使用自适应预测集（APS）实现条件覆盖率

在我们深入探讨 APS 背后的理论之前，让我们更多地谈谈适应性。

想象一下，你的数据中有两个聚类。一半的数据容易分类，另一半则难以分类。一个共形预测器可以通过以下场景实现 90% 的覆盖率：简单数据点的预测集覆盖率为 100%，而困难数据点的预测集覆盖率为 80%。在这种情况下，共形预测器不具有适应性。在实践中，这意味着简单数据的预测集平均来说太大，而困难数据的预测集太小。

> **适应性**

如果一个共形预测算法不仅实现了边际覆盖率，而且（近似）实现了条件覆盖率，那么它就是自适应的。

自适应预测集（APS）（Angelopoulos 等人，2020；Romano 等人，2020）旨在使共形分类具有适应性。

#### 7.4.1 APS 的工作原理

让我们回顾一下评分方法：评分方法只使用真实标签的概率，而忽略所有其他概率。对于一张猫的图片，概率为 cat=0.3、lion=0.6 和 dog=0.1，非一致性分数 $s_i$ 将是 $s_i = 1 - 0.3 = 0.7$，因为我们只使用猫类别的概率。

APS 使用不同的非一致性分数：其思想是从最大的概率开始累加，直到真实类别。因此，对于上面的例子，分数将是 $0.6 + 0.3 = 0.9$。输出 $\hat{f}(x)$ 是一个长度为 $k$ 的向量，每个类别一个概率。让我们将 $\hat{f}_{(k)}(x)$ 称为有序概率，使得 $\hat{f}_{(1)}(x)$ 是最大概率，$\hat{f}_{(k)}(x)$ 是最小概率。而 $z$ 是真实类别的索引（在猫的例子中，$z = 2$）

那么我们求和 $s = \hat{f}_{(1)}(x) + \hat{f}_{(2)}(x) + ... \hat{f}_{(z)}(x)$。在真实类别确实从模型获得最高概率的情况下，分数将是 $s = \hat{f}(x)[y] = \hat{f}_{(1)}(x)$，因为 $z = 1$。

适应性自动内置于分数定义中，因为“确定”的分类理想情况下只有一个高概率类别。而“不确定”的分类概率会分散在各个类别上，导致更大的集合。

校准过程照常进行：

-   计算校准数据的所有累积分数 $s_i$
-   计算分位数水平 $q_{level} = 1 - ceil((n_{cal} + 1)\alpha)/n_{cal}$
-   计算校准数据的 $q_{level}$ 分位数 $\hat{q}$，使得（大约）$1 - \alpha$ 的分数低于 $\hat{q}$

预测步骤也遵循常规流程：

#### 7.4.2 MAPIE 中的 APS

MAPIE 实现了所有三种包含选项。它们都以相同的初始化和校准过程开始。

```python
# 对于随机化选项，分类器会绘制随机数
# 因此，为了使代码可重现，我们必须设置 random_state
mapie_score = MapieClassifier(model, cv="prefit",
                              method="cumulated_score",
                              random_state=1)
mapie_score.fit(X_calib, y_calib)
```

在预测步骤中，我们必须决定是否包含最后一个标签。让我们看看所有 3 个选项，首先从包含超过阈值的标签这一默认选项开始。

##### 7.4.2.1 包含最后一个标签

在预测函数中，我们需要指定如何处理超过阈值的最后一个标签。在以下代码中，我们将其包含在预测集中。默认是包含它，因此我们可以省略 `include_last_label` 选项。

```python
y_pred, y_set = mapie_score.predict(X_new, alpha=0.05,
                                    include_last_label=True)
y_set = np.squeeze(y_set)
```

让我们检查覆盖率、集合大小和按类别的覆盖率。

```python
cov = classification_coverage_score(y_new, y_set)
setsize = classification_mean_width_score(y_set)
print('Coverage: {:.2%}'.format(cov))
print("Avg. set size: {:.2f}".format(setsize))
print(class_wise_performance(y_new, y_set, le.classes_))
```

```
Coverage: 96.96%
Avg. set size: 1.91
    class  coverage  avg. set size
0  BARBUNYA  0.931034      2.206897
1    BOMBAY  1.000000      1.000000
2      CALI  0.971591      2.153409
3  DERMASON  0.982759      1.512315
4     HOROZ  0.946721      1.979508
5     SEKER  0.982979      2.114894
6      SIRA  0.974277      2.131833
```

覆盖率略高于 95%，这是预期之中的，因为通过始终包含超过阈值的标签，我们获得了更大的覆盖率。

平均集合大小也大于 score 方法，这也是预期之中的，因为 score 方法平均产生的集合最小。

对于按类别的覆盖率，我们需要详细说明：

- 覆盖率略优于 score 方法，特别是查看下限时。
- 一些覆盖率远高于 95%，因为某些类别非常容易分类，并且真实类别的分数总是很高；MAPIE 必须产生空集来人为降低覆盖率，这是愚蠢的。

##### 7.4.2.2 排除最后一个标签

让我们看看排除标签时会发生什么。

```python
y_pred, y_set = mapie_score.predict(X_new, alpha=0.05,
                                  include_last_label=False)
y_set = np.squeeze(y_set)
cov = classification_coverage_score(y_new, y_set)
setsize = classification_mean_width_score(y_set)
print('Coverage: {:.2%}'.format(cov))
print("Avg. set size: {:.2f}".format(setsize))
print(class_wise_performance(y_new, y_set, le.classes_))
```

```
Coverage: 81.50%
Avg. set size: 1.18
    class  coverage  avg. set size
0  BARBUNYA  0.534483        1.218391
1    BOMBAY  1.000000        1.000000
2      CALI  0.846591        1.153409
3  DERMASON  0.921182        1.162562
4     HOROZ  0.803279        1.274590
5     SEKER  0.731915        1.131915
6      SIRA  0.848875        1.170418
```

集合大小相当小，但这是有代价的：覆盖率远低于目标 95%，这是排除会超过阈值的标签的结果。事实上，这意味着排除最后一个标签的 APS 并不是真正的保形预测器，因为它无法保证任何事情。

> ⚠️ 警告

不要使用排除最后一个标签的 APS，因为它会破坏覆盖率保证。只有在你知道自己在做什么的情况下才使用它。

##### 7.4.2.3 随机包含最后一个标签

让我们尝试最后一个选项，随机包含最后一个标签。

```python
y_pred, y_set = mapie_score.predict(X_new, alpha=0.05,
                        include_last_label="randomized")
y_set = np.squeeze(y_set)
cov = classification_coverage_score(y_new, y_set)
setsize = classification_mean_width_score(y_set)
print('Coverage: {:.2%}'.format(cov))
print("Avg. set size: {:.2f}".format(setsize))
print(class_wise_performance(y_new, y_set, le.classes_))
```

```
Coverage: 95.97%
Avg. set size: 1.89
```

| 类别 | 覆盖率 | 平均集合大小 |
|---|---|---|
| 0 BARBUNYA | 0.931034 | 2.212644 |
| 1 BOMBAY | 1.000000 | 2.000000 |
| 2 CALI | 0.960227 | 2.164773 |
| 3 DERMASON | 0.972906 | 1.443350 |
| 4 HOROZ | 0.934426 | 1.979508 |
| 5 SEKER | 0.961702 | 1.978723 |
| 6 SIRA | 0.967846 | 1.980707 |

现在覆盖率再次接近所需的 95%。事实上，在所有三个包含选项中，“随机化”选项是唯一具有以下保证的选项：

$$1 - \alpha \leq \mathbb{P}(Y_{test} \in C(X_{test})) \leq 1 - \alpha + \frac{1}{n_{cal} + 1}$$

其他两个选项（include_last_label=True/False）不满足此覆盖率。选项 `include_last_label=True` 至少可以保证覆盖率高于 $1 - \alpha$。

MAPIE 还有另一个设计选择需要记住：当然，人们会期望真实标签的覆盖率在 `include_last_label=False` 时最低，在 `randomized` 时增加，在 `True` 时最高。理论上，这是正确的。但在实践中，这并不总是发生。当将 `include_last_label` 设置为 True 或 False 时，MAPIE 不会产生空预测集。但“随机化”策略可以产生空集。这可能导致两种选项（False/True）的覆盖率都高于名义值 $1 - \alpha$，因此也高于“随机化”选项。

> 💡 结论：APS

APS 可以生成自适应集合。如果使用随机化选项，可以期望精确的边际覆盖率。当涉及许多可能的类别标签时，APS 可能会产生较大的预测集，RAPS 可能是更好的选择。

### 7.5 用于固定大小集合的 Top-k 方法

一个简单的替代方法是 top-k 方法（Angelopoulos 等人，2020）。Top-k 方法遵循与 APS 和 score 方法相同的保形分类配方，但使用不同的非一致性分数。Top-k 仅使用真实类别的排名，而不是概率结果。真实类别的排名越高，模型分类的确定性就越低。通常，在校准步骤中，我们找到分数的阈值 $\hat{q}$，在这种情况下是排名。

使用排名对预测集有显著影响：它们都具有相同的大小（至少在理论上）。

在 MAPIE 中，只需更改 method 参数即可。

```python
mapie_score = MapieClassifier(model, cv="prefit", method="top_k")
mapie_score.fit(X_calib, y_calib)
y_pred, y_set = mapie_score.predict(X_new, alpha=0.05)
y_set = np.squeeze(y_set)
cov = classification_coverage_score(y_new, y_set)
setsize = classification_mean_width_score(y_set)
print('Coverage: {:.2%}'.format(cov))
print("Avg. set size: {:.2f}".format(setsize))
print(class_wise_performance(y_new, y_set, le.classes_))
```

```
Coverage: 98.82%
Avg. set size: 3.61
```

| 类别 | 覆盖率 | 平均集合大小 |
|---|---|---|
| 0 BARBUNYA | 0.971264 | 3.413793 |
| 1 BOMBAY | 1.000000 | 7.000000 |
| 2 CALI | 0.982955 | 3.750000 |
| 3 DERMASON | 0.997537 | 4.261084 |
| 4 HOROZ | 0.971311 | 3.000000 |
| 5 SEKER | 0.987234 | 3.000000 |
| 6 SIRA | 1.000000 | 3.000000 |

在这种情况下，阈值是 3 个类别。由于 top-k 方法只能在不同的点上切割，覆盖率不会恰好是 $1 - \alpha$。如果我们重复多次进行实验，因为有时它也可能在4或2处切割，然后平均而言可能达到 $1 - \alpha$ 的覆盖率。

但这里有个问题：为什么有些集合大小会大于3？答案是概率中的并列情况。如果一个豆子具有以下有序概率：$[0.80, 0.17, 0.01, 0.01, 0.01, 0, 0]$，那么集合中包含5个类别而不是3个，因为有三个类别并列第三。

> **结论：Top-k**

Top-k 比 Score 方法更简单，并产生固定大小的集合。如果你需要为所有数据点产生相同大小的集合，这会很有用。Top-k 的适应性最差，因为它无论分类有多复杂，都会产生相同大小的预测集。

### 7.6 用于小集合的正则化 APS (RAPS)

APS 方法倾向于产生相当大的预测集，特别是当可能的类别不止少数几个时。原因在于：可能存在一个长尾的（噪声）类别，其概率很低。RAPS 通过引入正则化来修复 APS。

#### 7.6.1 工作原理

RAPS 引入了一个正则化项，惩罚包含过多类别的行为。正则化基于两个新参数，$\lambda$ 和 $k_{reg}$。我们不会深入探讨算法的工作细节，只介绍其背后的直觉。

- 首先，类别概率按降序排序。
- 所有排名高于 $k_{reg}$ 的类别都会受到惩罚项。
- 这个惩罚取决于 $\lambda$ 以及真实标签距离 $k_{reg}$ 有多少个类别。
- 惩罚被添加到类别概率中。

除了正则化部分，该过程与 APS 过程相同。惩罚的效果是，低概率的类别被包含的可能性降低，因为阈值 $\hat{q}$ 更早被达到。正则化并非没有代价，因为你必须牺牲一部分校准数据来调整正则化参数。

#### 7.6.2 MAPIE 中的 RAPS

作为 MAPIE 的用户，你不必担心正则化，因为它是自动完成的。默认情况下，20% 的校准数据用于正则化。

```python
mapie_score = MapieClassifier(model, cv="prefit", method="raps")
mapie_score.fit(X_calib, y_calib, size_raps=0.2)
y_pred, y_set = mapie_score.predict(X_new, alpha=0.05,
                                    include_last_label="randomized")
y_set = np.squeeze(y_set)
cov = classification_coverage_score(y_new, y_set)
setsize = classification_mean_width_score(y_set)
print('Coverage: {:.2%}'.format(cov))
print("Avg. set size: {:.2f}".format(setsize))
print(class_wise_performance(y_new, y_set, le.classes_))
```

Coverage: 96.03%
Avg. set size: 1.87

| class | coverage | avg. set size |
|---|---|---|
| 0 BARBUNYA | 0.919540 | 2.137931 |
| 1 BOMBAY | 1.000000 | 2.000000 |
| 2 CALI | 0.965909 | 2.102273 |
| 3 DERMASON | 0.972906 | 1.458128 |
| 4 HOROZ | 0.930328 | 1.827869 |
| 5 SEKER | 0.965957 | 2.017021 |
| 6 SIRA | 0.974277 | 2.003215 |

然而，在这种情况下，RAPS 并没有真正减少预测集的平均大小。RAPS 在类别很多的情况下更有用，例如拥有数千个类别的 ImageNet。

> 💡 结论：RAPS

RAPS 产生的预测集比 APS 小，是 Top-k（极端正则化）和 APS（无正则化）之间的折中方案。在 MAPIE 中，RAPS 仅适用于已训练的模型（不适用于 CV 或 LOO）。正则化需要牺牲一些校准数据来调整正则化参数。当你有很多类别时，RAPS 很有用。

### 7.7 分组平衡共形预测

虽然像 APS 和 RAPS 这样的方法可以让你更接近条件覆盖率，但它们绝不能保证覆盖率对每个数据点或数据点子集都成立。但如果你有特定的数据分组，并且希望保证这些分组的覆盖率呢？假设你希望图像分类的覆盖率保证对动物和穿着服装的动物都成立？

幸运的是，分组平衡共形预测不仅是可能的，而且很容易实现，并且能保证每个分组的覆盖率。只需将数据分成组，并对每个组分别进行共形预测。这要求你在预测时知道分组信息，因此如果我们按类别划分，分组平衡 CP 就行不通了。

通过进行分组平衡共形预测，我们获得了每个组内的边际覆盖率。听起来好得难以置信！但这是有代价的：对于分组 CP，我们必须按组划分校准数据。如果你的校准集中有 1000 个数据点，并且有 10 个大小相等的组，那么每个组只剩下大约 100 个数据点用于校准。随着组数的增加，以及如果你有不平衡的组，每个组的校准数据会迅速变少。更小的校准数据集意味着阈值估计的可靠性降低。虽然这不会损害覆盖率保证（平均而言），但方差会大得多。

让我们用豆子来试试这个。由于所有豆子特征都是数值型的，我们使用面积特征来定义一个小豆子组。

```python
X.Area.hist(bins = 100)
small_bean_index = X_calib.Area < 70000
```

![](img/2a976e9cbe102232182905ad68dde250_61_0.png)

然后我们可以简单地对小豆子组应用 CP。

```python
X_calib_group = X_calib[small_bean_index]
y_calib_group = y_calib[small_bean_index]
mapie_group = MapieClassifier(model, cv="prefit", method="score")
mapie_group.fit(X_calib_group, y_calib_group.values)
```

对于预测步骤，我们需要再次应用相同的分组定义来获取数据的子集，然后像往常一样应用共形预测器。

```python
group_index = X_new.Area < 70000
X_group = X_new[group_index]
y_pred, y_set = mapie_group.predict(X_group, alpha=0.05)
```

我们可以对大豆子做同样的事情。然后我们得到两个组的边际覆盖率保证。当然，对于遍历组，有更优雅的编码解决方案。这段代码只是展示分组平衡 CP 的基本原理。

> 💡 结论：分组平衡 CP

分组平衡共形预测保证了对数据任意分组的 $1 - \alpha$ 覆盖率。然而，组数越多，校准集中每个组的数据点就越少，校准质量就会受到影响。而且分组变量也必须对新数据可用。

### 7.8 用于按类别覆盖率的类别条件 APS (CCAPS)

回想一下[入门章节](https://example.com)中的豆子用例，理想的分组本应是按豆子品种。但品种是分类模型要预测的结果，因此我们在预测时无法获取它。如果我们能获取，就不需要机器学习模型了。

然而，仍然有一种方法可以保证按类别的覆盖率：类别条件共形预测。

类别条件 APS (CCAPS) 是一种保证每个类别预测集 $1 - \alpha$ 覆盖率的方法。在许多用例中，这是一个有用的特性，因为它使共形预测器更具适应性，并对每个类别给予同等关注。

校准步骤与分组平衡共形预测相同，我们使用类别作为分组变量。由于校准集的类别是已知的，我们可以简单地按类别划分数据，并像往常一样应用共形预测，但是按类别进行。对于豆子的例子，我们最终会得到 7 个共形预测器。

“问题”出现在预测步骤：我们不知道新数据的真实类别。解决方案（Derhacobian 等人）：我们应用所有得到的按类别共形预测器，预测集是所有共形类别的并集。

假设你有 $k = 3$ 个类别，你选择 $\alpha = 0.1$，相应的阈值 $\hat{q}_k$ 分别是 0.95、0.8 和 0.99。那么 CCAPS 选择 $\hat{q} = 0.99$。这个选择保证了所有类别的覆盖率 $\ge 1 - \alpha$，在我们的例子中是 10%。然而，这也意味着对于某些类别，覆盖率可能远高于 $1 - \alpha$。

### 7.9 选择保形分类方法的指南

本章涵盖了许多不同的保形分类方法。你应该在何时使用哪种方法？

这主要取决于你对条件覆盖的重视程度。我按照从“不关心”到“很重要”的顺序排列了建议。

- 你需要固定大小的预测集 $\Rightarrow$ 使用 Top-k
- 你完全不关心条件覆盖 $\Rightarrow$ Score 方法
- 你只要求保证每个**组**的覆盖，而不关心条件覆盖
    - 如果你每个组有足够的数据 $\Rightarrow$ 组平衡保形预测
    - 如果你没有足够的数据 $\Rightarrow$ APS 或 RAPS
- 你只要求保证每个类别的覆盖，而不关心条件覆盖 $\Rightarrow$ 类别条件保形预测
- 你普遍关心条件覆盖
    - 类别不是太多 $\Rightarrow$ APS
    - 你想要额外小的预测集，并且可以牺牲一些校准数据，或者你有成百上千个类别（而不仅仅是少数几个） $\Rightarrow$ RAPS

## 8 回归与分位数回归

在本章中，你将学习

- 如何将点预测转换为预测区间
- 如何使分位数回归保形化

### 8.1 动机

在回归中，目标变量是连续尺度的，这与分类不同，分类的目标是预测离散的类别。当使用 L2 损失 $L(y, x) = (y - x)^2$ 训练回归模型时，模型的预测可以被解释为目标的条件均值：

$\mathbb{E}(Y|X)$

但即使使用其他损失函数，预测仍然是一个点预测。

通过保形预测，我们可以将这个点预测转换为一个预测区间，该区间带有在未来观测中覆盖真实结果的保证。这类区间并非新事物：例如，分位数回归也可以达到相同的目标，但通常不具备保形回归的保证。

为了创建这样的保形区间，我们可以选择以下两种策略之一：

- 从点预测开始
- 从分位数回归生成的（非保形）区间开始

我们将为一个租金预测模型尝试这两种方法。

### 8.2 租金指数数据

让我们预测一下*查看笔记* 2003 年的租金（Fahrmeir 等人，2016；Umlauf 等人，2021）。年份本身并不重要，只是让大家感叹租金涨了这么多。重要的是用例：收集这些数据是为了计算租金指数。

租金指数根据公寓特征（如位置、大小和设施）定义了每平方米的可接受租金。在德国慕尼黑等城市，房东被要求遵守此类租金指数。

慕尼黑租金指数通常使用广义可加模型进行建模，因为要求模型具有可解释性。但我们将使用随机森林和梯度提升。

这是一个完美的保形预测用例，因为我们不仅对平均预测感兴趣，还对每平方米可接受租金的范围感兴趣。租金的不确定性来自剩余的市场不确定性、某些特征的缺失（例如出于法律原因），当然还有模型的不完美。

### 8.3 保形化均值回归

在这个版本中，我们从用于回归模型的随机森林开始，其中我们根据所有特征预测每平方米的租金。使用保形预测，我们将点预测转换为预测区间。

#### 8.3.1 在 MAPIE 中的工作原理

首先，我们需要加载所有库，获取数据并进行拆分。

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import RandomizedSearchCV
```

![](img/2a976e9cbe102232182905ad68dde250_66_0.png)

图 8.1：保形回归将点预测转换为预测区间

```python
# Read the rent index data
rent = pd.read_csv("http://www.bamlss.org/misc/rent99.raw", sep=' ')
y = rent["rentsqm"]
X = rent.drop(["rent", "rentsqm", "cheating"], axis = 1)

# Split of training data
X_train, X_rest1, y_train, y_rest1 = train_test_split(
    X, y, test_size=2000, random_state=2
)

# Split of test data
X_test, X_rest2, y_test, y_rest2 = train_test_split(
    X_rest1, y_rest1, test_size=1500, random_state=4
)

# Split rest into calibration and new data
X_calib, X_new, y_calib, y_new = train_test_split(
    X_rest2, y_rest2, test_size=500, random_state=42
)

"Data sizes: train: %i, test: %i, calibration: %i, new: %i" % (
    len(X_train), len(X_test), len(X_calib), len(X_new)
)
```

'Data sizes: train: 1082, test: 500, calibration: 1000, new: 500'

然后我们使用 sklearn（RandomForestRegressor）训练一个随机森林回归模型。这一次，我们实际上调整了模型，因为它不是由虚构的前豆子数据科学家直接提供的。那个懒家伙。调整可能需要更长的时间，因为我们正在进行随机搜索和交叉验证的超参数调优。我保持了较低的迭代次数，以使示例运行更快，代价是得到一个更差的模型。

```python
# These are the parameters that we want to optimize
params = {
    'n_estimators': [10, 50, 100, 500, 1000],
    'max_depth': [None, 1, 2, 5, 10],
    'min_samples_split': [2, 5, 10],
    'min_samples_leaf': [1, 2, 4],
}

# The model is a random forest
model = RandomForestRegressor()

# Create the random search object using 5-fold cross-validation
random_search = RandomizedSearchCV(
    estimator=model, param_distributions=params, cv=5,
    n_iter=10, random_state=0
)

# Fit the random search to the data
random_search.fit(X_train, y_train)
```

我们使用搜索得到的超参数重新拟合模型。

```python
model = RandomForestRegressor(
    **random_search.best_params_, random_state=1
)
model.fit(X_train, y_train)
```

接下来我们评估平均绝对误差：

```python
from sklearn.metrics import mean_absolute_error
# Make predictions using the fitted model
y_pred = model.predict(X_test)
# Calculate the mean absolute error
mae = mean_absolute_error(y_test, y_pred)
print(round(mae, 2))
```

1.64

⇒ 平均而言，预测偏差为每平方米 1.64 欧元。
同样，我们可以使用 MAPIE 库来使模型保形化。

```python
from mapie.regression import MapieRegressor

mapie_reg = MapieRegressor(estimator=model, cv="prefit")
mapie_reg.fit(X_calib, y_calib)
```

拟合保形回归器后，我们可以用它来生成预测区间。我们选择 α 为 0.33，这样平均而言，2/3 的真实租金会被区间覆盖。

```python
y_pred, y_pis = mapie_reg.predict(X_new, alpha=1/3)
```

太好了！
现在让我们处理结果。首先，让我们看一个单独的预测区间。让我们看看第一套公寓。

```python
print(X_new.iloc[0])
print("Predicted rent: {:.2f}".format(y_pred[0]))
interval = y_pis[0].flatten()
print("67% interval: [{:.2f};{:.2f}]".format(interval[0], interval[1]))
```

```
area           47.0
yearc        1932.0
location        1.0
bath            0.0
kitchen         0.0
district     1812.0
Name: 1303, dtype: float64
Predicted rent: 6.01
67% interval: [4.10;7.92]
```

X_new 中的第一套公寓面积为 47.00 平方米。预测的每平方米租金为 6.01 欧元，2/3 预测区间为 [4.1; 7.9]。

如果我们将其乘以面积，该公寓的预测租金为 282.37 欧元，而该数据点的实际租金为 272.77 欧元。如果我们用预测的置信区间乘以平方米数，我们得到一个区间 [192.8; 372.0]。

让我们更进一步，看看每平方米租金和面积之间的关系。我们可以通过特征“面积”来可视化预测区间：我们将使用 matplotlib 并定义一个函数，该函数接受特征名称并生成包含预测区间的散点图。

```python
import matplotlib.pyplot as plt

# Plots the quantile range of predicted values for given feature.
def plot_quantile_by_feature(X, y, pred, qrs, feature_name):
    """
    - X (pandas DataFrame): Dataframe with features for the data.
    - y (pandas Series): Pandas series with the target variable.
    - pred (array-like): An array with predictions.
    - qrs (array-like): Quantile range for plotting.
    - feature_name (string): The name of the feature being plotted.
    """
    xj= X[feature_name]
    # Sort the feature values
    order = np.argsort(xj.values)
    # Create a scatter plot of the predicted values
```

plt.scatter(xj, pred)
# 创建实际值的散点图
plt.scatter(xj, y.values, color="black", alpha=1/3)
# 用虚线绘制下分位数和上分位数
plt.plot(xj.values[order], qrs[order][:,0], color="C1", ls="--")
plt.plot(xj.values[order], qrs[order][:,1], color="C1", ls="--")
# 填充分位数之间的区域
plt.fill_between(xj.values[order].ravel(),
                 qrs[order][:,0].ravel(),
                 qrs[order][:,1].ravel(),
                 alpha=0.2,
                )
# 用特征名标记x轴
plt.xlabel(feature_name)
# 用"predicted rent per sqm"标记y轴
plt.ylabel("predicted rent per sqm")

然后我们可以将这个绘图函数应用于面积特征。

```
plot_quantile_by_feature(X_new, y_new, y_pred, y_pis, "area")
```

![](img/2a976e9cbe102232182905ad68dde250_71_0.png)

面积越大，租金越低，这很合理，因为目标是每平方米的租金，而不是总租金。

但为什么预测区间看起来像是五岁小孩涂的色？无法保证两个面积相似的点会有相似的预测，因为它们通常在许多其他特征上存在差异。

> **又一次无耻的自我推销**

如果你想展示一个特征的**效应**，你应该查看部分依赖图和累积局部效应图。这两种解释技术以及更多内容都在我的书《可解释机器学习》中有所涵盖。(Molnar 2022)

![](img/2a976e9cbe102232182905ad68dde250_72_0.png)

但当你查看教程时，通常会看到这些漂亮的区间，这是因为它们只使用了1个特征。这种做法为预测区间图设定了不切实际的美学标准，需要停止。

利用一些剩余的新数据，我们可以检查预测区间的大小。MAPIE提供了一些方便的函数来评估预测区间的宽度和覆盖率。

```
from mapie.metrics import regression_coverage_score
from mapie.metrics import regression_mean_width_score
size = regression_mean_width_score(y_pis[:,0], y_pis[:,1])
print("Avg. interval size: {:.2f}".format(size))
cov = regression_coverage_score(y_new, y_pis[:,0], y_pis[:,1])
print("Coverage: {:.2%}".format(cov))
```

Avg. interval size: 3.81
Coverage: 68.20%

考虑到我们期望的覆盖率为0.67，这个覆盖率是不错的。

#### 8.3.2 工作原理

MAPIE使得将回归模型转换为保形预测器变得容易，但保形回归在理论上是如何工作的呢？好消息是，在大多数情况下，我们可以使用与保形分类相同的流程来进行保形回归：

- 将数据分为训练集和校准集
- 在训练数据上训练模型
- 计算不一致性分数
- 找到阈值 $\hat{q}$
- 为新数据创建预测区间

分类和回归的主要区别在于我们使用的不一致性分数：

$$s(y, x) = |y - \hat{f}(x)|$$

这个函数计算当真实 $y$ 代入公式时预测的绝对残差。对这个分数进行保形化意味着找到阈值 $\hat{q}$，使得 $1 - \alpha$ 的预测分数低于它，而 $\alpha$ 的预测分数高于它。为了计算新数据点的预测区间，我们包含所有产生低于 $\hat{q}$ 分数的可能 $y$ 值。

> **警告**

如果只使用单次分割且残差未经方差调整，保形回归产生的预测区间大小都相同。

#### 8.3.3 使保形回归（稍微）自适应

不幸的是，所有预测区间的大小都相同。但我们可以通过以下替代方法获得自适应区间：

- 与其使用单次分割，我们可以使用交叉分割或留一法（也称为刀切法）。由于重新拟合，这使得区间略微自适应。然而，这只能轻微缓解问题，因为每个模型只能反映均值估计的变异。
- 自适应保形回归：我们不使用残差，而是使用标准化残差。这种方法需要第二个模型来估计方差并缩放残差：

$$s(y, x) = \frac{|y - \widehat{f}(x)|}{\widehat{\sigma}(x)}$$

这种方法被称为局部自适应保形预测 (Papadopoulos et al. 2008, 2011; Lei et al. 2018; Romano et al. 2019)。这种方法的一个问题是：它需要第二个模型，而这个模型不应该在与主模型相同的数据上训练。如果在相同的数据上训练，我们会低估方差。此外，如果数据确实是同方差的（即可以使用等宽区间），那么这种局部方法可能会不必要地扩大预测区间。
- 另一种自适应方法是分位数回归，我们接下来讨论。

> 💡 结论：保形（均值）回归

在现有回归模型之上运行良好，无需修改底层模型。而且它只需要1个模型。然而，所有区间的宽度都相同，因此这种方法不是自适应的。覆盖率通常过于保守 (Romano et al. 2019)。可以通过考虑局部自适应CP（需要第二个模型）或使用交叉或LOO版本的保形回归（需要重新拟合模型）来提高自适应性。

### 8.4 保形分位数回归 (CQR)

创建保形预测区间的另一种方法是从两个分位数回归模型开始，并对它们之间的区间进行保形化 (Romano et al. 2019)。这意味着你需要一个模型来预测目标的下分位数，另一个模型来预测上分位数，在我们的案例中，目标是每平方米的租金。

> ℹ️ 分位数回归

虽然回归模型通常针对分布的均值，但分位数回归针对分布的分位数：例如，10%分位数是目标值，其中10%的数据更小，90%的数据更大。

两个分位数回归模型已经为你提供了预测区间，但没有正式保证对于未来数据，这些区间将具有期望的真实结果覆盖率。转换到租金指数用例：从估计的1/6分位数到估计的5/6分位数的区间可能包含也可能不包含2/3的数据。

幸运的是，我们可以使用保形预测来保证覆盖率。

![](img/2a976e9cbe102232182905ad68dde250_75_0.png)

图8.2：保形分位数回归将区间转换为保形区间

#### 8.4.1 工作原理

保形分位数回归依赖于与其他保形预测器相同的一般保形预测流程，但使用了针对该任务定制的不一致性分数：

$$s(y, x) = max(\hat{f}_{low}(x) - y, y - \hat{f}_{up}(x))$$

$\hat{f}_{low}$ 是下分位数，$\hat{f}_{up}$ 是上分位数。在我们的例子中是1/6和5/6。这个不一致性分数 $s$ 可以解释为到最近区间边界的距离，但如果它在区间内部，我们给它一个负号。这个分数 $s$ 越大，该数据点的不确定性就越大，因为大的分数意味着（真实）结果远离分位数范围（如果为正）。

![](img/2a976e9cbe102232182905ad68dde250_76_0.png)

阈值 $\hat{q}$ 像往常一样，计算为 $1 - \alpha$ 较低而 $\alpha$ 较高的分位数。阈值 $\hat{q}$ 可以解释为区间必须扩展（在两端）的项。但 $\hat{q}$ 也可以是负数，在这种情况下区间会缩短。如果 $1 - \alpha$ 的 y 值已经在区间内（意味着模型校准良好），那么阈值 $\hat{q}$ 在期望上将为0。正阈值意味着原始区间太窄，负阈值意味着分位数区间太宽。

预测步骤包括首先预测上分位数和下分位数（非保形的）。然后将 $\hat{q}$ 加到上界，从下界减去：

#### 8.4.2 使用MAPIE的CQR

$C(x_{new}) = [\hat{f}_{low}(x_{new}) - Q_{1-\alpha}, \hat{f}_{up}(x_{new}) + Q_{1-\alpha}]$

在此方程中，$Q_{1-\alpha}$ 是：

$Q_{1-\alpha} = (1-\alpha)(1+1/n)$-th quantile of $\{s_i : i \in 1, ..., n\}$

CQR为我们提供了通常的（边际）覆盖保证：

$P(Y_{new} \in C(X_{new})) \geq 1 - \alpha$

该过程的校准部分不是自适应的，因为无论特征值如何，都会添加相同的项。然而，CQR是自适应的，因为分位数回归本身就是自适应的，并产生所谓的异方差区间。这简单地意味着没有假设方差在所有特征上都相同，但分位数回归足够灵活，可以适应不同的方差。虽然没有条件覆盖的正式保证，但CQR至少试图近似它。

对于MAPIE，你不需要两个，实际上需要三个模型：

- 中位数模型
- 下分位数模型
- 上分位数模型

中位数实际上并不用于校准。中位数模型的预测只是与校准后的区间一起返回给你。我猜这是MAPIE的设计选择，以使CQR类似于保形回归。

首先，我们训练三个分位数回归模型，在本例中使用梯度提升。其他选项可以是线性分位数回归或分位数森林。我们也可以使用针球损失并训练任何接受任意损失函数的模型。

在sklearn中训练梯度提升模型很简单：

```python
from sklearn.ensemble import GradientBoostingRegressor

# Defining the quantiles for the models
# Make sure to have the order right: lower, upper, median
alphas = [1/6, 5/6, 0.5]

models = []
for a in alphas:
    m = GradientBoostingRegressor(loss='quantile', alpha=a)
    m.fit(X_train, y_train)
    models.append(m)
```

今天有点懒，所以不做超参数调整。反正这并不真正改变保形预测部分的工作方式。让我们直接创建CQR。在初始化预测器对象时，我们已经需要将α传递给MAPIE。

```python
from mapie.quantile_regression import MapieQuantileRegressor
cqr = MapieQuantileRegressor(models, alpha=1/3, cv="prefit")
```

然后，我们用校准数据拟合保形分位数回归器（校准步骤）。

```python
cqr.fit(X_calib, y_calib)
```

预测步骤与往常一样。

```python
y_pred, y_qr = cqr.predict(X_new, alpha=1/3)
```

> ⚠️ 警告

上述代码会产生一个警告，即上分位数可能小于下分位数。问题在于两个分位数模型是独立训练的，对分位数没有约束。因此，如果分布相当窄，一点随机噪声就可能导致分位数重叠。对于发生这种情况的少数点，至少你知道真实的分位数范围可能很短。

我承诺过CQR会产生不同大小的区间。所以让我们看看区间宽度的分布：

```python
# Compute the distances of upper and lower bounds
widths = y_qr[:,1] - y_qr[:,0]
plt.hist(widths)
# Label the x-axis
plt.xlabel("Interval width")
# Label the y-axis
plt.ylabel("Frequency")
plt.show()
```

![](img/2a976e9cbe102232182905ad68dde250_79_0.png)

看起来不错且健康。很高兴确认我们的保形区间是自适应的。

让我们看看一些区间：

```python
for i in range(5):
    print("%.3f [%.3f;%.3f]" % (y_pred[i], y_qr[i,0], y_qr[i,1]))
```

```
5.986 [4.103;8.416]
6.937 [4.173;9.371]
4.843 [3.590;8.440]
9.680 [8.565;11.838]
6.135 [3.351;8.781]
```

看起来合理。
再次，让我们看看这个按特征划分的预测区间的幼稚图：

```python
plot_quantile_by_feature(X_new, y_new, y_pred, y_qr, "area")
```

![](img/2a976e9cbe102232182905ad68dde250_80_0.png)

由于我们有数据（X_new, y_new），我们也可以衡量覆盖是否正确。

```python
size = regression_mean_width_score(y_qr[:,0], y_qr[:,1])
print("Average interval width: {:.2f}".format(size))
cov = regression_coverage_score(y_new, y_qr[:,0], y_qr[:,1])
print("Coverage: {:.2%}".format(cov))
```

```
Average interval width: 3.94
Coverage: 67.60%
```

覆盖看起来不错。区间并不比保形回归的区间短。我的失望是无法估量的，我的一天都被毁了。

> 💡 结论：CQR

如果你需要自适应回归区间，这是一个很好的替代方案。它比保形回归产生更短的区间（至少在理论上）。然而，CQR需要三个模型（或至少两个）。如果它们是独立拟合的，你可能会得到一些分位数不一致的数据点。

## 9 瞥见分类和回归之外

虽然本书侧重于回归和分类，但本章稍微超越了这两个任务。回归和分类——虽然是常见的机器学习任务——是机器学习可以执行的众多任务的一个子集。我们能否将保形预测用于其他事情，例如时间序列预测、异常检测和多标签分类？

好消息是：我们有许多机器学习任务的保形方法。其中许多甚至有代码实现。

“坏”消息是：由于许多论文相当新（2020年代），并非所有这些方法都在软件中可用，仍然是研究课题。例如，MAPIE“只”实现了回归、分类、时间序列预测和多标签分类。但这个列表正在快速增长。如果你幸运的话，研究人员会在他们的论文中发布代码，但这与拥有像MAPIE这样文档齐全、测试充分、实现良好的库不同。

### 9.1 按任务和分数快速分类保形预测

一个有用的提醒：大多数保形预测算法产生预测区域，见图9.1。

但区域的样子对于不同的机器学习任务可能非常不同（例如，分类的集合和回归的区间）。即使是像分类这样的任务，也可以使用不同的非一致性分数，从而导致不同的保形预测算法。当你了解到一个新的

![](img/2a976e9cbe102232182905ad68dde250_83_0.png)

图9.1：保形预测产生预测区域

保形预测方法时，以下是你应该问的问题，以便快速对其进行分类：

- 该保形预测方法用于什么机器学习任务？
- 它使用什么非一致性分数？
- 该方法与标准的保形预测“配方”有何不同？

一个例子：正则化自适应预测集（RAPS）（Angelopoulos等人，2020年）：

该论文的摘要显示RAPS用于分类。通过进一步阅读论文，我们发现它使用累积概率分数作为非一致性分数，这与APS（自适应预测集）相同。然而，这两种方法的不同之处在于RAPS在校准步骤中使用正则化来过滤噪声类别。

让我们看看保形预测如何用于分类和回归之外的一些其他任务。以下保形方法的集合（按任务排序）只是为了让你对保形预测在回归和分类之外的一些应用有所了解。此外，我将在本章后面推荐一些很棒的资源。

让我们开始吧。

### 9.2 时间序列预测

时间序列预测可以看作是具有时间结构的回归。但这种时间结构在很大程度上改变了任务，并且乍一看与保形预测相矛盾。因为虽然保形预测被称为“无分布”，但它仍然需要可交换性假设。然而，在时间序列中，由于数据点的时间顺序，校准数据和新数据不是可交换的。

但你仍然可以使用一种叫做EnbPI（Xu和Xie，2020年）的算法。EnbPI代表集成预测区间，不需要可交换性假设。在训练期间，EnbPI基于数据的“块”子集训练多个自助法估计器。块子集是一个连续且固定的数据点时间窗口，在其上训练回归模型。

EnbPI在MAPIE中实现，如下代码片段所示，EnbPI比没有时间维度的回归需要更多的努力。代码来自这个更长的教程¹。

```python
alpha = 0.05
gap = 1
cv_mapiets = BlockBootstrap(
    n_resamplings=100, length=48, overlapping=True, random_state=59
)
mapie_enbpi = MapieTimeSeriesRegressor(
    model, method="enbpi", cv=cv_mapiets, agg_function="mean",
)
```

### 9.3 多标签分类

在某些分类设置中，一个实例可以关联多个标签。一部电影可能有两个类型标签（恐怖和喜剧），或者一张图像可能不仅有“狗”标签，还有“人”、“网球”和“公园”。

¹https://mapie.readthedocs.io/en/latest/examples_regression/4-tutorials/plot_ts-tutorial.html

这项任务被称为多标签分类。此类任务的期望结果本身就是一个预测集，而非单一的最优类别。

保形预测仍然可以帮助我们将预测集转化为保形预测集。多标签保形预测与其他保形算法在一个核心方面有所不同。大多数保形算法控制的是误覆盖率：$P(Y_{new} \in C(X_{new})) \geq 1 - \alpha$。而保形多标签分类控制的是一个更一般的风险概念：

$\mathbb{E}[L(C(X_{new}), Y_{new})] \leq \alpha$

在多标签分类中，所控制的风险基于 $L(C(x), y) = 1 - |y \cap C(x)|$，该公式计算的是一个数据点被遗漏的类别比例。至少，被称为保形风险控制（CRC）的方法（Angelopoulos et al. 2022a）是这样做的。CRC的目标是控制假阴性率。由于一个数据实例可能有多个正确标签，我们需要计算预测集中包含了哪些正确的标签。如果用户指定 $\alpha = 0.1$，那么，平均而言，由CRC生成的预测集会包含90%的真实标签。校准过程是通过为模型概率分数找到合适的阈值来完成的。MAPIE实现了CRC，其使用方式与保形分类一样简单。以下是来自MAPIE教程$^2$的一个简短代码片段。

```
mapie = MapieMultiLabelClassifier(model)
mapie.fit(X_calib, y_calib)
# alternative: method="rcps" with 'bound' and 'delta' args
mapie.predict(X_new, method="crc", alpha=0.1)
```

风险控制预测集（RCPS）（Bates et al. 2021）是CRC的一种替代方案，但同样通过风险控制来表述。这两种方法的不同之处——毫不意外——在于所使用的不一致性分数。RCPS同样在MAPIE中实现。

$^2$https://mapie.readthedocs.io/en/latest/examples_multilabel_classification/1-quickstart/plot_tutorial_multilabel_classification.html

> **使用保形预测进行风险控制**

风险控制是保形预测中一种非常通用的方法。事实上，回归和分类中使用的误覆盖率控制只是风险控制的一个特例，其中 $L$ 是误覆盖损失。

### 9.4 异常值检测

等等，这是一个无监督学习任务！保形预测并不在意。异常值检测模型是一个函数，即使你没有标签数据（异常值 vs. 非异常值），你仍然可以控制假阳性率。其思想是只保留那些与校准数据可交换的数据点。作为不一致性分数，你可以使用底层异常值检测模型产生的任何分数。

如果一个异常值检测模型为某个数据点产生了一个很大的分数，那么它很可能是一个异常值。

而这种情况下的保形预测，仅仅意味着为这些分数找到 $1 - \alpha$ 的阈值。真的，这个方法出奇地简单。

- 首先，在训练数据上训练一个异常值检测模型。例如：
    - 孤立森林
    - 到最近邻的距离或其他基于距离的方法
    - 核密度估计器
- 从异常值模型获取校准数据的分数
- 分数越大，数据点越不寻常
- 找到 $\hat{q}$，使得 $1 - \alpha$ 的异常值分数小于该值
- 我骗了你，不是 $1 - \alpha$，请先进行有限样本校正 $ceil[(n_{cal} + 1)(1 - \alpha)]/n_{cal}$，然后重复上述步骤
- “预测”新数据点：
    - 获取新点的异常值模型分数
    - 如果异常值分数大于 $\hat{q}$，则将其标记为异常值
    - 如果异常值分数较小，则它是“正常值”

此过程保证，对于实际来自与校准数据相同分布的数据，平均而言，$1 - \alpha$ 的数据点将被标记为正常值。更多细节请参见Angelopoulos and Bates (2021) 第4.4节。保形异常值检测未在MAPIE中实现。请自行实现。

### 9.5 概率校准

当你考虑校准一个输出概率的分类模型时，预测集通常不是首先想到的选项。

许多人认为校准是确保输出概率与真实概率相匹配。例如，90%的分类分数应该意味着真实类别在10次中有9次会被正确预测。

保形预测也可以通过所谓的Venn-ABERS预测器（Ayer et al. 1955; Vovk and Petej 2012）来解决这种形式的校准。忠于保形预测，Venn-ABERS预测器不调整概率值，而是提供一个概率范围。

不幸的是，Venn-ABERS未在MAPIE中实现，但你可以在各处找到实现了它的Github仓库，比如这个$^3$。

### 9.6 以及更多任务

上述任务只是研究人员正在保形化的任务范围的一瞥。这里还有一些例子：

- 推荐系统（Angelopoulos et al. 2022c）
- 图像到图像回归（Angelopoulos et al. 2022b）
- 时间序列异常检测（Burnaev and Ishimtsev 2016）
- 有序类别分类（Lu et al. 2022）
- 回归的完整概率分布（Chernozhukov et al. 2021）
- 生存分析（Miltenburg 2018; Candès et al. 2021）

$^3$https://github.com/ptocca/VennABERS

- 累积分布函数（回归）⁴
- 模型监控：博客文章⁵ 和论文⁶
- 保形化贝叶斯后验

如果你想了解保形预测研究的最新进展，下一节包含一些指引。

### 9.7 如何保持更新

保形预测领域正在经历研究的爆发。只需看看这个列表，看看2020年及以后有多少新的保形预测论文发表。以下是一些避免迷失的建议：

- 阅读或至少浏览论文“保形预测与无分布不确定性量化简介”⁷（Angelopoulos and Bates 2021）。我从那篇学术教程中学到了很多，写这本书时也大量依赖了那篇论文。
- 查看Awesome Conformal Prediction仓库⁸（Manokhin 2022），这可能是关于保形预测最完整的资源。如果你觉得有用，甚至可以在你的论文或项目中引用它。别忘了在Github上给它加星。
- 在Twitter⁹和LinkedIN¹⁰上关注Valeriy，他是Awesome Conformal Prediction仓库的作者。他致力于普及保形预测，我发现他的Twitter动态是获取保形预测新研究的最佳来源。
- 你也可以阅读“随机世界中的算法学习”（Vovk et al. 2005），而不是关注新闻，这本书虽然有点老，但深入探讨了保形预测的理论。第二版即将出版（或者在你读到这本书时可能已经出版）。

⁴https://valeman.medium.com/how-to-predict-full-probability-distribution-using-machine-learning-conformal-predictive-f8f4d805e420
⁵https://saattrupdan.github.io/2022-11-19-monitoring-with-uncertainty/
⁶https://arxiv.org/abs/2201.11676
⁷https://arxiv.org/abs/2107.07511
⁸https://github.com/valeman/awesome-conformal-prediction
⁹https://twitter.com/predict_addict
¹⁰https://www.linkedin.com/in/valeriy-manokhin-phd-mba-cqf-704731236/

## 10 设计你自己的保形预测器

在本章中，你将学习

- 构建自己的保形预测算法的技巧
- 从不确定性的标量启发式方法开始的通用步骤
- 如何评估保形预测器

即使你不打算在不久的将来自己实现一个保形预测器，你仍然会从本章中受益。

为什么要构建自己的保形预测器？

- 尽管保形预测的研究很热门，但保形预测方法中仍存在空白
- 你正在处理的任务和模型可能有一些特殊性，迫使你调整或创建一个保形预测算法
- 经历开发自己的保形预测器的步骤，也会让你更好地应用和评估你应用中的保形预测

让我们开始吧。

### 10.1 构建你自己的保形预测器的步骤

以下是构建你自己的保形预测器的步骤：

- 开始之前：检查Awesome CP仓库[^1]，看看是否已经存在合适的保形预测器

[^1]: https://github.com/valeman/awesome-conformal-prediction

### 10.2 寻找合适的不一致性分数

不一致性分数是保形预测器之间最大的区别。

保形预测器在方法的其他部分也可能有所不同，但不一致性分数决定了保形预测器的成败。

> **注意**

提示：创建自己的保形预测器最简单的方法是定义一个合适的不一致性分数。

我还没有提到对不一致性分数的任何约束。这是因为你在选择时有很大的自由度，最终仍然能得到一个保形预测器，这意味着边际覆盖率会很好。但如果你使用不合适的分数，预测集或区间会非常大，而条件覆盖率则会相去甚远。

选择不一致性分数的一些技巧：

- 对于“确定”的预测，分数应该小；对于不确定的预测，分数应该大
- 分数按不确定性对预测进行排序的能力越强，你的预测区域就越紧凑、越自适应
- 分数必须是1维的

通常我们不会直接从模型中获得不一致性分数。但对于许多模型，至少存在一种启发式的不确定性度量，我们可以对其进行转换。

### 10.3 从启发式的不确定性概念开始

我们需要区分不一致性分数和不确定性启发式。

不确定性启发式是衡量预测确定性的指标，有时可以从模型中“免费”获得。你可能无法直接将启发式用作不一致性分数。但你可以将其转换为分数。例如，分类模型的概率输出只是一个不确定性启发式。

启发式及其转换成的不一致性分数的例子：

- 类别概率 → 累积概率（直到真实类别）
- 类别概率 → （真实类别的）概率
- 预测方差 → 标准化残差
- 分位数范围 → 到下一个区间的距离（范围内为负，范围外为正）

然后，不一致性分数就是我们使用校准数据找到阈值的度量。

提示：如果你的起点是一个1维的不确定性启发式，你可以遵循一个简单的步骤来构建一个保形预测器。

### 10.4 1维不确定性启发式的通用步骤

如果你的启发式不确定性概念已经是一个1维数字，你可以使用以下模板：

```
$$s(x, y) = \frac{|y - \hat{f}(x)|}{u(x)}$$
```

$u(x)$ 是启发式的不确定性概念。一些例子：

- k个最近邻预测的方差
- 集成模型中各模型预测的方差
- 扰动模型特征时预测的方差

如果这个公式看起来很熟悉，可能是因为这个框架已经用于保形回归，其中 $u(x)$ 是由第二个模型试图预测残差时测量的预测方差。

关于1维不一致性分数的更多细节，请参见 Angelopoulos 和 Bates (2021)。

### 10.5 评估保形预测器的指标

你可以随意尝试不一致性分数和保形预测步骤。因为如果你正确设置了评估，你将能够判断你的方法是否成功。

你应该评估3个指标：

- 边际覆盖率
- 平均区域大小
- 条件覆盖率

要评估这些指标，你需要数据。你有两个选择：

- 模拟数据
- 真实数据

在进行评估时，请确保预测区域的训练、校准和评估是在不同的数据集上进行的。此外，你需要使用不同的数据划分重复计算几次，或者如果你使用模拟数据，则使用新抽取的数据。这是因为你希望对重复运行的结果取平均值，以获得对指标的良好估计。

> **注意**

提示：通过巧妙地保存结果，你可以节省大量时间，请参见此视频，第9分钟$^a$。

---
$^a$https://www.youtube.com/watch?v=TRx4a2u-j7M

#### 如何评估边际覆盖率：

将保形预测器应用于评估集。这将给你许多预测区域。计算预测区域覆盖真实结果的次数。边际覆盖率应 $\geq 1 - \alpha$。如果不是，你做错了什么，不能称你的方法为保形的。更准确地说，覆盖率应遵循beta分布（参见此视频$^2$的第9分钟）：$coverage \sim Beta(l, n_{cal} - 1 + 1)$，其中 $n_{cal}$ 是校准数据的数量，$l$ 是校正后的分位数水平：$l = ceil((n + 1)(1 - \alpha))$。当你重复保形预测时，覆盖率应该看起来像一个beta分布，你可以直观地进行比较。

#### 如何评估区域大小：

绘制预测区域大小（评估集）的直方图，并计算汇总统计量，如平均大小。平均预测区域大小越小越好。此外，如果直方图显示出良好的分布，这是条件覆盖率良好的一个指标（见下一点）。集合大小的低方差应该提醒你可能出了问题。

#### 如何评估条件覆盖率：

这有点棘手，因为你无法完美地测量条件覆盖率，但你可以检查你的CP算法是否至少具有一定的自适应性。思路：区域大小与预测的难度相关，如果不同大小的覆盖率接近 $1 - \alpha$，则表明条件覆盖率良好。因此，要测量条件覆盖率，你应该1) 按大小分割或分组区域，2) 计算每组内的边际覆盖率。如果所有覆盖率都接近 $1 - \alpha$，则表明你的CP算法具有自适应性。

> **注意**

提示：始终评估覆盖率和平均集合大小。同时，按平均区域大小评估覆盖率，作为条件覆盖率的近似值。

如果你的保形预测器在这3个指标上表现良好（或者至少在边际覆盖率和集合大小上），那么恭喜你，你刚刚构建了一个保形预测器！

$^2$https://www.youtube.com/watch?v=TRx4a2u-j7M

## 11 问答

### 11.1 如何选择校准大小？

1000就足够了（Angelopoulos and Bates 2021）。低于此值，越多越好。但这与训练和评估数据的大小存在权衡。

### 11.2 如何使保形预测可重现？

由于一些保形预测器具有随机元素，例如带有随机最后标签包含的APS，请确保设置随机种子：

```python
MapieClassifier(model, random_state=42)
```

### 11.3 alpha如何影响预测区域的大小？

- 小的 $\alpha$ $\rightarrow$ 更大的区域
- 大的 $\alpha$ $\rightarrow$ 更小的区域

### 11.4 如果我为保形分类选择一个大的 $lpha$ 会发生什么？

首先，预测集会变小。但如果预测集必须小于大小1才能达到 $1 - \alpha$ 的覆盖率呢？理论上，算法可能必须产生**空集**以确保恰好 $1 - \alpha$ 的覆盖率。在MAPIE中，这不会发生，因此覆盖率可能大于 $1 - \alpha$，并且随着你增加 $\alpha$ 而不会改变。这是一个设计选择。对于回归，这不会发生，因为预测区间可以连续调整，不必跳到0。

### 11.5 如何解释空预测集？

这个问题与上面关于保形分类中大 $\alpha$ 的问题有关。空集可以被视为将覆盖率降低到 $1 - \alpha$ 的代价。通过增加 $\alpha$，预测集倾向于变小，空集将开始出现，从最不确定的集合开始。

奇怪的部分：

- 如果 $\alpha$ 很小，比如 $\alpha = 0.01$，不确定的点往往会有大的预测集，至少与更确定的预测相比是这样。
- 但随着 $\alpha$ 变大，越来越多的不确定预测会转变为空集。

### 11.6 我可以使用相同的数据进行校准和模型评估吗？

最干净的方法是将数据分为训练集、测试集（评估模型性能）和校准集。对于调整和模型选择，训练数据可以进一步分为训练集和验证集。

但你可以使用相同的数据进行校准和模型评估吗？我不是100%确定，但如果校准和评估互不影响，可能是可以的。

彼此之间可能也不会影响建模选择。但请注意，评估仅影响不符合要求的模型输出。

正如你可能注意到的，我在书中甚至采用了四重划分：训练+验证集（X_train, y_train）、测试集（X_test, y_test）、校准集（X_calib, y_calib）和“新”数据（X_new, y_new）。如果你想**评估保形预测器**（包括边际覆盖、条件覆盖和区域大小），你需要使用那些既未用于训练也未用于校准的“新”数据。

### 11.7 如果我发现书中有错误或想提供反馈怎么办？

请发送邮件至 chris@christophmolnar.com，我会修正它！

## 12 致谢

本书站在巨人的肩膀上。特别是，本书严重依赖两位“巨人”。其中一位是题为“保形预测与无分布不确定性量化简介”（Angelopoulos and Bates 2021）的论文。这篇论文极大地帮助我入门了保形预测。非常感谢作者 Anastasios Angelopoulos 和 Stephen Bates，他们不仅撰写了论文，还在保形预测领域进行了大量研究和科学传播。另一位巨人是 Awesome Conformal Prediction 仓库¹（Manokhin 2022）。这个保形预测材料的“超级商店”帮助我为本书找到了资源，并对这个不断发展的主题有了尽可能全面的了解。因此，非常感谢 Valeriy Manokhin 承担起维护这个保形预测超级商店的巨大任务。

同样非常感谢 MAPIE 开发团队，特别是 Vincent Blot。在撰写本书时，我发现 MAPIE 中有一个小错误并报告了它，他们修复得非常快。当我以为又发现另一个错误时，结果证明是我自己搞错了。他们非常耐心地解释了一切。不仅如此，在我写作期间，他们还添加了许多功能。这让我更加有信心推荐 MAPIE 并在全书中使用这个库。

我还要感谢所有我的 Beta 读者提供的宝贵反馈：Junaid Butt、Piotr Dittwald、Guilherme Del Nero Maia 和 Eric Marcus。当然还有我的妻子 Heidi，每当我学到新东西并忍不住要告诉她时，她总是不得不忍受我的絮叨。

封面艺术（海狸）由 Fiverr² 上的 jeeshiu 创作。

¹https://github.com/valeman/awesome-conformal-prediction
²https://www.fiverr.com/jeeshiu

## 参考文献

Angelopoulos A, Bates S, Malik J, Jordan MI (2020) Uncertainty sets for image classifiers using conformal prediction. arXiv preprint arXiv:2009.14193

Angelopoulos AN, Bates S (2021) A gentle introduction to conformal prediction and distribution-free uncertainty quantification. arXiv preprint arXiv:2107.07511

Angelopoulos AN, Bates S, Fisch A, et al (2022a) Conformal risk control. arXiv preprint arXiv:2208.02814

Angelopoulos AN, Kohli AP, Bates S, et al (2022b) Image-to-image regression with distribution-free uncertainty quantification and applications in imaging. In: International conference on machine learning. PMLR, pp 717–730

Angelopoulos AN, Krauth K, Bates S, et al (2022c) Recommendation systems with distribution-free reliability guarantees. arXiv preprint arXiv:2207.01609

Ayer M, Brunk HD, Ewing GM, et al (1955) An empirical distribution function for sampling with incomplete information. The annals of mathematical statistics 641–647

Bates S, Angelopoulos A, Lei L, et al (2021) Distribution-free, risk-controlling prediction sets. Journal of the ACM (JACM) 68:1–34

Burnaev E, Ishimtsev V (2016) Conformalized density-and distance-based anomaly detection in time-series data. arXiv preprint arXiv:1608.04585

Candès EJ, Lei L, Ren Z (2021) Conformalized survival analysis. arXiv preprint arXiv:2103.09763

Chernozhukov V, Wüthrich K, Zhu Y (2021) Distributional conformal prediction. Proceedings of the National Academy of Sciences 118:e2107794118

Derhacobian A, Guibas J, Li L, Namboothiry B Adaptive prediction sets with class conditional coverage

Dewolf N, Baets BD, Waegeman W (2022) Valid prediction intervals for regression problems. Artificial Intelligence Review 1–37

Fahrmeir L, Heumann C, Künstler R, et al (2016) Statistik: Der weg zur daten-analyse. Springer-Verlag

Hesterberg TC (2015) What teachers should know about the bootstrap: Resampling in the undergraduate statistics curriculum. The american statistician 69:371–386

Johansson U, Gabrielsson P (2019) Are traditional neural networks well-calibrated? In: 2019 international joint conference on neural networks (IJCNN). IEEE, pp 1–8

Koklu M, Ozkan IA (2020) Multiclass classification of dry beans using computer vision and machine learning techniques. Computers and Electronics in Agriculture 174:105507

Lambrou A, Papadopoulos H, Nouretdinov I, Gammerman A (2012) Reliable probability estimates based on support vector machines for large multiclass datasets. In: IFIP international conference on artificial intelligence applications and innovations. Springer, pp 182–191

Lei J, G'Sell M, Rinaldo A, et al (2018) Distribution-free predictive inference for regression. Journal of the American Statistical Association 113:1094–1111

Lu C, Angelopoulos AN, Pomerantz S (2022) Improving trustworthiness of AI disease severity rating in medical imaging with ordinal conformal prediction sets. In: International conference on medical image computing and computer-assisted intervention. Springer, pp 545–554

Manokhin V (2022) Awesome conformal prediction. Version v1.0.0. Zenodo. URL https://doi.org/10.5281/zenodo.6467205

Miltenburg J van (2018) Conformal survival predictions at a user-controlled time point

Molnar C (2022) Interpretable machine learning: A guide for making black box models explainable³, 2nd edn.

Niculescu-Mizil A, Caruana R (2005) Predicting good probabilities with supervised learning. In: Proceedings of the 22nd international conference on machine learning. pp 625–632

Papadopoulos H, Gammerman A, Vovk V (2008) Normalized nonconformity measures for regression conformal prediction. In: Proceedings of the IASTED international conference on artificial intelligence and applications (AIA 2008). pp 64–69

Papadopoulos H, Vovk V, Gammerman A (2011) Regression conformal prediction with nearest neighbours. Journal of Artificial Intelligence Research 40:815–840

Romano Y, Patterson E, Candes E (2019) Conformalized quantile regression. Advances in neural information processing systems 32:

Romano Y, Sesia M, Candes E (2020) Classification with valid and adaptive coverage. Advances in Neural Information Processing Systems 33:3581–3591

Sadinle M, Lei J, Wasserman L (2019) Least ambiguous set-valued classifiers with bounded error levels. Journal of the American Statistical Association 114:223–234

Umlauf N, Klein N, Simon T, Zeileis A (2021) bamlss: A Lego toolbox for flexible Bayesian regression (and beyond). Journal of Statistical Software 100:1–53. https://doi.org/10.18637/jss.v100.i04

Vovk V, Gammerman A, Shafer G (2005) Algorithmic learning in a random world. Springer Science & Business Media

Vovk V, Petej I (2012) Venn-abers predictors. arXiv preprint arXiv:1211.0025

Xu C, Xie Y (2020) Conformal prediction for dynamic time-series. arXiv preprint arXiv:2010.09107

³https://christophm.github.io/interpretable-ml-book