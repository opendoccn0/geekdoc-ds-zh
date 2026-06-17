

# Python 数学优化实用指南

这本关于优化的实用指南将数学理论与动手编码示例相结合，探讨如何使用Python对问题建模并获得最佳解决方案。它平衡了理论与实际应用，是应用数学、数据科学、商业、工业工程和运筹学专业的高年级本科生及研究生，以及相关领域从业者的理想资源。

本书从优化概念的介绍开始，阐述了优化问题的关键要素，以及在数学建模现实问题时需要做出的选择。涵盖的主题从线性优化和网络优化，到凸优化和不确定性下的优化。

书中的Python代码片段，以及作者GitHub上配套的50多个Jupyter笔记本，让学生能够将理论付诸实践，解决受现实挑战启发的问题，同时大量的练习有助于学生深化对所讨论方法的理解。

KRZYSZTOF POSTEK是波士顿咨询集团驻阿姆斯特丹的高级优化数据科学家。他于2017年获得蒂尔堡大学运筹学博士学位。在以色列理工学院完成博士后研究后，他曾在鹿特丹伊拉斯谟大学和代尔夫特理工大学担任教职多年。他的研究兴趣主要围绕不确定性下的优化。

ALESSANDRO ZOCCA是阿姆斯特丹自由大学数学系的助理教授。他于2015年获得埃因霍温大学数学博士学位。他先后在阿姆斯特丹CWI和加州理工学院从事博士后研究，并获得了荷兰研究组织Rubicon基金资助。他的工作涉及应用概率、学习和优化领域，尤其受到电力系统可靠性应用的启发。

JOAQUIM A.S. GROMICHO担任ORTEC的科学与教育官，并在阿姆斯特丹大学担任商业分析正教授。他于1995年获得鹿特丹伊拉斯谟大学优化博士学位，之后在里斯本大学担任了两年助理教授。他为荷兰统计与运筹学会服务，担任应用与影响杂志STAtOR的主编，以及EURO从业者论坛指导委员会成员。

JEFFREY C. KANTOR于1981年获得普林斯顿大学化学工程博士学位。在特拉维夫大学完成博士后研究后，他加入了圣母大学化学工程系。他的研究兴趣集中在非线性控制理论及其在化学和生物过程中的应用。他的奖项包括美国国家科学基金会总统青年研究员奖、卡米尔和亨利·德雷福斯研究学者奖，并且是美国科学促进会会士。他热衷于为优化建模，并为Pyomo社区做出了贡献。


## 前言

你是一名工程、商业、经济、运筹学或应用数学专业的学生，需要以某种方式使用优化吗？你是一名数据科学专业人士，希望为现实世界的决策问题找到最佳可行解吗？那么你需要学习数学优化。

虽然机器学习是分类和预测任务（如预测客户流失的可能性或预测产品价格）的正确工具，但数学优化是做出最佳决策的首选技术，例如如何分配预算以防止客户流失，根据价格预测决定何时购买或生产多少，或者在旅行时选择哪条路径或执行哪一系列任务。因此，掌握数学优化对于开发现代决策解决方案至关重要。

本书是你掌握数学优化的全面、实践指南。我们相信在实践中学习，这就是为什么我们采用实践方法，在全书中提供使用Python的示例。根据我们的经验，我们发现这种方法也极大地帮助学生理解潜在的数学概念。

我们不假设你之前学过优化或运筹学，因此我们提供：

- 对优化建模数学基础的全面覆盖；
- 50多个说明性的Jupyter笔记本，展示所介绍方法的示例应用；
- 机会在80多个综合练习的基础上测试你的知识，书末提供部分练习的解答。

通过这种方式，我们帮助你从一开始就设计、证明数学正确性并实现优化模型的工业化。只要你具备一些Python基础知识或渴望获得它，你将学习如何使用Pyomo包在Python中实现你的模型，将数据输入这些模型，选择合适的求解器（确定最佳解决方案的软件），并轻松找到复杂现实世界问题的最优解。

本书中的代码脚本也可在在线配套资源[Pos+23]中免费获取。今天就开始释放数学优化的力量吧！

## 书籍结构

本书分为两部分，确保一个连贯的进阶过程，以适应不同的学术水平和专业要求。第一部分包含前五章，介绍了在数学优化流行教科书中常见但很少一起呈现的概念和材料。这部分特意设计以符合本科项目的基础要求，提供全面的实践方法，为学生进行高级研究和有影响力的职业做好准备。从第6章开始，第二部分标志着向传统文献中较少涉及的主题过渡。这专为研究生课程和旨在提升专业知识和影响力的有抱负的专业人士设计。它在保持第一部分实践方法的同时，介绍了前沿方法论。

本书还包括附录A中的线性代数入门，以涵盖必要的线性代数术语和符号。

每章的方法都通过多个Python代码脚本进行说明，并提供练习以测试对引入概念的理解。在书末，你会找到每章一个练习的解答。其余练习的解答仅对教师在出版商网站 www.cambridge.org/highereducation/ISBN/9781009493505/resources 上提供。

本书适合根据学生背景开设的本科和研究生水平的两个一学期课程。可能采用本教科书的课程非常多样；一个广泛但不详尽的列表包括：运筹学、供应链与物流管理、流程运营、流程控制、运营管理、高级分析、规范性分析、商业分析、化学过程控制、组合与整数优化、随机优化、线性优化、系统工程、运营规划、可持续性优化、非线性优化、鲁棒优化和数学优化。

## 先决条件

跟随本书内容，只需要以下数学分支的基础知识：

- *线性代数*：矩阵和向量，尽管读者需要知道的基本概念在附录A中进行了回顾。
- *微积分*：单变量和多变量函数的一阶和二阶导数。
- *概率*：期望、概率、累积分布函数和概率密度函数。

此外，如果读者对Python编程有基本的熟悉程度会很有帮助，但这些知识可以通过学习本书轻松获得。

## 致谢

本书源于我们在各自大学所教授的课程，我们非常感谢自己的老师以及帮助塑造本材料的学生们。在书籍撰写过程中，我们也从众多人士的校对、建议、示例和练习中受益匪浅。我们要特别感谢（按字母顺序排列）：Alex Dowling, Ana Isabel Barros, Britt van Veggel, Caroline Jagtenberg, Dick den Hertog, Filipe Brandão, Francisco Saldanha da Gama, Gerrit Timmer, Goos Kant, Jan Brinkhuis, Jasper van Doorn, Jelke van Hoorn, Justin Starreveld, Laurens Bliek, Leon Lan, Maria Teresa Melo, Nicolau Santos, Niels van der Laan, Ronald Buitenhek, Rosario Paradiso 和 Wouter Kool。

最后，我们必须感谢那些未直接参与我们学术工作，但其影响渗透于我们工作中的人员所给予的宝贵支持。我们衷心感谢我们的伴侣和家人：Heidi, Marlies, Angel, Joana, Tina-Luíza 和 Diane。他们坚定不移的支持和鼓励一直是我们力量和灵感的源泉。

## 数学优化

数学优化模型是寻找现实优化问题最佳解决方案的数学手段。它们由三部分组成：描述可能解决方案的**决策变量**、定义这些解决方案需要满足条件的**约束**，以及为每个解决方案分配一个值以表达其“好坏”的**目标函数**。

一旦你将相关数据和参数输入模型，你的目标就是找到一个满足所有约束且具有最佳值的解决方案，就像一个导航系统为你的车辆找到合适的路线，并尽可能快地将你带到目的地。

在本章中，我们的目标是向你介绍这些概念及其实施方式，描述不同理论（模型）和软件（编程语言、建模包和求解器）组件之间的交互。为了保持具体性，我们将围绕一个将在第1.1节介绍的实际例子展开讨论。

在第1.2节，我们将从这个单一例子中抽象出来，给出用于建模问题的通用数学符号，并在第1.3节做出重要声明：尽管模型是定义良好的数学对象，但构建它们的过程本身就是艺术与科学的结合。第1.4节将解释解决问题的一般“游戏规则”，包括可以做出的各种软件选择。特别是，我们解释了选择Pyomo库作为本书代码片段建模语言的原因。

在第1.5节，我们概述了基本的Pyomo组件，并展示了如何实现和求解初始优化问题。最后，在第1.6节，我们将概述本书的内容。

#### 1.1 一个激励性示例：生产计划

一家小型公司开发了两种版本的新产品。每个版本的产品由相同的原材料制成，原材料成本为每克10美元，并需要两种不同类型的专门劳动力。

*U* 是该产品的高价版本。*U* 每单位售价270美元，需要10克原材料、1小时*A*类劳动力和2小时*B*类劳动力。由于价格较高，*U* 的市场需求限制为每周40单位。*V* 是该产品的低价版本，每单位售价210美元，需求无限，需要9克原材料、1小时*A*类劳动力和1小时*B*类劳动力。这些数据汇总在表1.1中。

劳动力的可用性和原材料库存限制了公司的每周生产。原材料必须提前订购，且保质期短。周末剩余的任何原材料都会被丢弃。表1.2详细说明了原材料和劳动力的成本和可用性。

公司希望最大化其毛利润。每周应提前订购多少原材料？公司每周应生产多少单位的U和V？

以上是一个优化问题的例子，我们现在将为其创建一个数学模型。为此，起点是列出与问题相关的决策变量。**决策变量**是可以修改以实现期望结果的数量。虽然此阶段引入的一些决策变量可能在后期变得冗余，但此阶段的目标是创建一个全面的变量列表，这些变量将有助于表达问题的目标和约束。

在表1.3中，我们列出了决策变量及其符号、描述以及从问题数据中已知的任何下限和上限。

下一步是制定一个**目标函数**，描述我们将如何衡量候选解决方案的价值。在这种情况下，解决方案的价值通过利润来衡量，我们希望最大化利润：

最大化利润。

利润反过来等于收入减去运营成本：

利润 = 收入 - 成本。

收入和成本是线性**表达式**，可以用决策变量来表示：

$$\text{收入} = 270y_U + 210y_V$$
$$\text{成本} = 10x_M + 50x_A + 40x_B.$$

如上所示，表达式是变量的代数组合，可以通过名称引用。当相同的变量组合在模型中多次出现，或者希望将较长的表达式分解为较小的单元时，表达式非常有用。在这里，我们创建了收入和成本的表达式，以简化目标函数。

决策变量 $y_U, y_V, x_M, x_A, x_B$ 必须满足问题陈述中描述的特定条件。**约束**是决策变量或表达式之间的数学关系，表述为等式或不等式。在这个问题中，对于每种资源，都有一个线性约束限制总生产：

$$10y_U + 9y_V \leq x_M \quad \text{(原材料)}$$
$$1y_U + 1y_V \leq x_A \quad \text{(劳动力 A)}$$
$$2y_U + 1y_V \leq x_B \quad \text{(劳动力 B)}.$$

我们现在准备以本书将始终遵循的方式制定完整的数学优化问题。首先，我们陈述要最大化（或最小化）的目标函数，然后列出所有约束，最后报告所有决策变量及其界限：

$$\begin{aligned}
\max \quad & 270y_U + 210y_V - 10x_M - 50x_A - 40x_B \\
\text{s.t.} \quad & 10y_U + 9y_V \leq x_M \\
& 1y_U + 1y_V \leq x_A \\
& 2y_U + 1y_V \leq x_B \\
& 0 \leq x_M \\
& 0 \leq x_A \leq 80 \\
& 0 \leq x_B \leq 100 \\
& 0 \leq y_U \leq 40 \\
& 0 \leq y_V.
\end{aligned}$$

这完成了这个生产计划问题示例的数学描述。问题的**最优解**是满足约束并达到最大/最小目标的任何决策变量向量。

然而，即使对于这样一个简单的问题，最优解是什么也并不立即显而易见。这正是数学优化算法发挥作用的地方——它们是通用程序，只要问题可以如上所述以标准化方式表述，就能找到问题的最优解。

在接下来的章节中，我们将深入探讨与建模和求解优化问题相关的所有问题。但是，如果你对上述问题在Python中的实现和求解感兴趣，请参阅第1.5节。

表1.1 问题数据和参数摘要。

| 产品版本 | 所需原材料 | 所需劳动力 A | 所需劳动力 B | 市场需求 | 价格 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| U | 10 克 | 1 小时 | 2 小时 | ≤40 单位 | $270 |
| V | 9 克 | 1 小时 | 1 小时 | 无限 | $210 |

表1.2 原材料和劳动力的成本和可用性摘要。

| 资源 | 可用数量 | 成本 |
| :--- | :--- | :--- |
| 原材料 | 无限制 | $10 / 克 |
| 劳动力 A | 80 小时 | $50 / 小时 |
| 劳动力 B | 100 小时 | $40 / 小时 |

表1.3 决策变量及其界限摘要。

| 决策变量 | 描述 | 下限 | 上限 |
| :--- | :--- | :--- | :--- |
| $x_M$ | 使用的原材料数量 | 0 | - |
| $x_A$ | 使用的劳动力 A 数量 | 0 | 80 |
| $x_B$ | 使用的劳动力 B 数量 | 0 | 100 |
| $y_U$ | 要生产的 U 单位数量 | 0 | 40 |
| $y_V$ | 要生产的 V 单位数量 | 0 | - |

注 1.1 在许多教科书中，习惯上将决策变量列在符号 `max` 下，以区别于问题表述中的任何其他参数（这些参数也可以表示为符号或字母）。然而，在本书中，我们坚持以下约定：决策变量仅指那些在问题表述中明确说明其定义域的变量。

#### 1.2 通用数学优化模型

上一节通过一个例子介绍了优化的组成部分，现在我们从所有例子中抽象出来，给出一个通用的数学表述。我们的意图是精确地说明是什么使数学优化成为一个强大的工具：一旦转化为数学模型，来自不同应用领域的优化问题“看起来都一样”。正是这种相似性，使得创建通用算法和求解器成为可能，无论原始问题来自哪个特定领域，这些算法和求解器都能求解这些模型。

如前所述，一个数学优化模型由三个组成部分构成：

- **决策变量**，对应于我们在决策问题中必须做出的行动或选择：为每种产品类型生产多少产品，或者在其他问题中，是否开设新的制造工厂、使用哪些供应路线，或者我们应该以什么价格销售我们的产品。
- **目标函数**，用于评估一个特定的解（即对前面引入的决策变量值的特定选择）。对于目标函数，应指定一个“目标”，即*最大化*或*最小化*它——在生产计划的例子中，我们的目标是最大化利润。在其他应用中，目标可以是最小化运营成本或最大化满足的客户数量。
- **约束**，限制决策变量的可能取值，即必须满足的条件——在生产计划的例子中，产品数量受到原材料和劳动力可用性的限制。其他常见的约束例子包括：必须满足最大允许预算、必须满足所有重要客户的需求，或者仓库容量不能被超出。约束定义了模型的**可行集**，即满足所有约束的解的集合。

目标是找到一个**全局最优解**：一个可行的决策变量值选择，它能产生最佳的目标函数值。尽管相当简单，但第 1.1 节的例子已经包含了数学优化问题的所有关键要素。

从数学上讲，我们可以如下描述优化问题。给定一个待最小化的目标函数 $f: X \rightarrow \mathbb{R}$，其中 $X \subseteq \mathbb{R}^n$ 是候选解的**可行集**，我们寻求找到 $x \in X$ 满足以下条件 $f(y) \geq f(x) \quad \forall y \in X$，即我们找到的解至少与所有其他可能的解一样好。类似地，我们可以通过将最后一个条件改为 $f(y) \leq f(x) \quad \forall y \in X$ 来定义一个最大化问题。在这两种情况下，我们将这样的解称为最优解。表述最小化问题的一般形式是

```
min $f(x)$
s.t. $x \in X$
```

最大化问题也类似。不同类型的函数 $f$ 和集合 $X$ 导致不同类型的优化问题和不同的求解技术。关于优化历史的精彩概述，我们推荐读者参阅 [Kit11]；关于技术概述，可参阅 [KIG14]。

#### 1.3 建模既是艺术也是科学

尽管上一节的数学表述可能会给人一种印象，即对于给定的问题，总是存在一个清晰且定义良好的模型，但事实并非如此，通常也没有“唯一且最佳”的模型。事实上，建模作为一个将问题转化为数学可解对象的过程，是艺术与科学的混合体，在此过程中必须提出三个基本问题：

- *建模什么？* 首先，建模者必须将现实世界的问题转化为抽象的数学表示。现实世界的每一个方面都不能或不应该被模型考虑在内，因此在这第一步中就有许多选择要做，这些选择通常对模型和求解方法有重大影响。
- *如何建模？* 可能存在多种等效的模型表述。从概念上讲，等效模型解决的是同一个优化问题，但适用的求解方法或计算复杂度可能不同。
- *如何解释模型解？* 在求解模型后，必须对解进行评估并转化回原始的现实世界问题。

处理这些问题应被视为一个持续（或循环）的过程，而不是顺序步骤。例如，如果最终解被证明不切实际，我们需要调整模型。如果某些期望的特性无法被高效地建模，也许我们应该重新评估模型中应包含什么。数学模型是一个工具，而不是目标（好吧，除了数学家研究它之外）。模型“总是有缺陷的”，我们的挑战在于将其完善到实际可用的程度。

#### 1.4 使用 Pyomo 对问题进行建模和求解

在对模型和建模进行了所有必要的免责声明之后，我们准备开始面对关键问题：我们如何获得最佳可能的解决方案，以及这样的解决方案的价值是什么？

一种可能的方法是检查你的问题是否属于已知问题类别，对于这些类别，已经存在高效的算法。如果是这样，你可以实现其中一种算法，并进行必要的修改以适应你的特定情况。或者，你也可以自己开发一个算法，但那时你还需要论证为什么找到的解是（近似）最优的。如果这些策略中的任何一种看起来可行，那么请务必进行实现，因为定制算法通常是快速执行时间的良好候选者。

然而，一般来说，最简单的方法是避免自己部署算法，而是通过称为**求解器**的软件来找到解决方案。求解器通常也保证最优性，即提供一个证明，表明没有其他解更好。虽然对于大多数一般优化问题，这种保证只是局部的，即没有“接近”找到的解的解能击败它，但对于本书讨论的大多数模型，这种保证也将是全局的，即找到的解将与其他任何解一样好或更好，正如我们将在第 5 章中解释的那样。

解决实际问题所需的时间将因问题类型而异，因此本书分为涵盖不同类型问题的章节。例如，第 3 章讨论的问题将极其难以解决，而属于第 4 章的类似规模的问题则可以立即解决。复杂性理论是数学的一个分支，试图分析和区分各种问题的难度。在本书中，我们将暗示不同问题复杂性的实际含义。

虽然计算机肯定能够运行给定优化问题的求解算法，但它（还）无法自己对问题进行建模——是人类学会了理解不同决策、约束以及（可能多个）需要满足的目标之间的关系。因此，优化建模是人类智慧与计算机处理能力的结合。因此，我们用来表述优化问题的编程语言/工具必须尽可能接近我们思考它的方式，这一点至关重要。在本书中，我们采用基于 Python 的接口，即 Pyomo 建模包。

Pyomo 是一个集成到 Python 编程环境中的数学优化代数建模语言。它使用户能够创建由决策变量、表达式、目标函数和约束组成的优化模型。Pyomo 提供了转换模型的工具，然后使用各种开源和商业求解器来求解它们。

图 1.1 说明了用户、建模包和求解器之间的关系。用户利用 Pyomo 以最便于人类概念化的方式表述优化问题。Pyomo 反过来将这个优化模型转换为最适合特定求解器的形式。求解器然后找到问题的最优解并将其发送回 Pyomo，Pyomo 再将其呈现给用户。

图 1.1 突出了 Pyomo 的一个关键优势：同一个模型可以由不同的求解器求解，而无需用特定于求解器的 Python 语言重写。这一点很重要

![](img/348dec8ddc487993d0c40a0ca5a9ab74_27_0.png)

在实践中，你可能会先使用开源求解器，然后发现随着问题规模的扩大，可能需要切换到更强大的商业求解器。求解器可以类比于Python中的各种数值线性代数或机器学习库——有些在特定任务上表现出色，而另一些则在其他类型的任务上更胜一筹。市面上有多种商业和开源求解器可供选择，理解它们之间的主要差异并解读其生成的解决方案输出至关重要。本书将提供相关指导。

#### 1.5 Pyomo入门：回到生产规划

本书为大多数示例提供了Python代码片段¹，展示如何使用Pyomo库实现每个优化模型。本节旨在让读者熟悉该建模语言的基本组件。虽然本节内容详实，但并非详尽指南，希望全面了解Pyomo的读者请参阅[Har+17]及完整的Pyomo文档[Pyo23]。

我们将结合第1.1节介绍的最优生产规划示例，定义对应的Pyomo模型，同时介绍Pyomo库的基本组件。

为简化起见，该数学模型的参数值直接包含在Pyomo模型中。这种方法适用于决策变量和约束较少的问题，但限制了模型的可重用性。后续章节将演示集合、索引参数、变量和约束的使用，这些对于更通用的“数据驱动”应用至关重要。

此外，我们使用Python装饰器来指定Pyomo表达式、目标和约束。虽然装饰器对某些Python用户甚至当前Pyomo用户可能不熟悉，但它们显著提高了Pyomo模型的可读性。此功能相对较新，在Pyomo的最新版本中可用。

##### 预备步骤：安装Pyomo和求解器

首先验证Pyomo和指定求解器的安装。

本书尽可能使用免费提供的开源求解器。开源与商业求解器的差异类似于其他软件领域。开源求解器免费且允许更深入地探索内置算法，而商业求解器通常对大规模问题有更好的扩展性，并提供更好的支持。通常，没有单一求解器在所有问题上都占优，因此以允许尝试多种求解器的方式来构建问题非常有用。

本书前四章统一使用HiGHS（参见[Hal+]）作为求解器。HiGHS是一个开源的高性能线性与混合整数优化求解器。另一个具有相同功能的开源替代方案是COIN-OR CBC求解器（参见[For+]）。后续章节将根据需要引入具有不同功能的求解器。

¹ 所有示例的完整代码可在专门的Jupyter笔记本在线集合[Pos+23]及其对应的GitHub仓库中找到。

### 1 数学优化

以下代码片段导入Pyomo库和HiGHS求解器。如果在Google Colab上运行，会先安装它们；如果在本地运行，则默认已预先安装Python、Pyomo和HiGHS求解器。然后通过appsi模块设置使用HiGHS作为求解器，并验证其可用性。为便于后续使用，求解器接口存储在全局对象SOLVER中。

```
import sys

if 'google.colab' in sys.modules:
    %pip install pyomo >/dev/null 2>/dev/null
    %pip install highspy >/dev/null 2>/dev/null

solver = 'appsi_highs'

import pyomo.environ as pyo
SOLVER = pyo.SolverFactory(solver)

assert SOLVER.available(), f"Solver {solver} is not available."
```

注意还有其他合适的求解器，包括开源的如GLPK、IPopt和CBC，以及商业的如CPLEX、Gurobi、Xpress和Mosek。

##### 步骤1. 导入Pyomo

新建Pyomo模型的第一步是将所需组件导入Python环境。`pyomo.environ`模块提供了构建Pyomo模型最常用的组件。虽然此模块已在前面的代码片段中导入，但此处再次强调我们的标准化约定。本书统一使用别名`pyo`导入`pyomo.environ`。

```
import pyomo.environ as pyo
```

本书中的大多数示例除Pyomo外，还使用多个Python包，这些包需要在使用前安装和导入。我们使用以下常用别名引用这些包：

```
import matplotlib.pyplot as plt
import networkx as nx
import numpy as np
import pandas as pd
```

##### 步骤2. ConcreteModel对象

Pyomo模型可以使用任何标准Python变量名命名。以下代码创建一个`ConcreteModel`实例并存储在名为`model`的Python变量中。最好使用简短名称，因为它将作为每个Pyomo变量和约束的前缀。`ConcreteModel`接受可选的字符串参数来为后续报告添加标题。

当问题数据在构建时已知时，使用`pyo.ConcreteModel()`创建模型对象。或者，`pyo.AbstractModel()`可以创建稍后提供问题数据以创建特定模型实例的模型。然而，在使用本书演示的“数据驱动”方法时，通常不需要这样做。

`.display()`方法是显示Pyomo模型当前内容的便捷方式。在开发新模型时，这是验证模型是否按预期构建的宝贵工具。此时，模型的主要组件为空。

```
model = pyo.ConcreteModel("Production Planning: Version 1")
model.display()
```

##### 步骤3. 决策变量

决策变量使用Pyomo的`pyo.Var()`类创建。决策变量可以分配给任何有效的Python标识符。我们使用Python“点”表示法将决策变量分配给模型实例。变量名称选择以反映其在数学模型中的名称。

`pyo.Var()`接受可选的关键字参数。最常用的关键字参数包括：

- “domain”指定决策变量的值集。默认情况下，域是所有实数的集合。其他常用域包括`pyo.Binary`、`pyo.NonNegativeReals`和`pyo.NonNegativeIntegers`。
- “bounds”是可选的关键字参数，用于指定包含下界和上界值的元组。指定决策变量的任何已知固定界限是良好的建模实践。如果其中一个界限未知，可以使用`None`作为占位符。将界限指定为`(0, None)`等同于将域指定为`pyo.NonNegativeReals`。

以下代码展示了可选关键字的使用。显示模型表明决策变量的值尚不清楚。

```
model.x_M = pyo.Var(bounds=(0, None))
model.x_A = pyo.Var(bounds=(0, 80))
model.x_B = pyo.Var(bounds=(0, 100))
model.y_U = pyo.Var(bounds=(0, 40))
model.y_V = pyo.Var(bounds=(0, None))
```

##### 步骤4. 表达式

Pyomo表达式是涉及决策变量的数学公式。以下单元格创建收入和成本表达式，分别分配给`model.cost`和`model.revenue`。

```
model.cost = 10 * model.x_M + 50 * model.x_A + 40 * model.x_B
model.revenue = 270 * model.y_U + 210 * model.y_V
```

##### 步骤5. 目标

目标是最大化毛利润，其中毛利润定义为收入与成本之差。在Pyomo中可以通过两种方式指定此目标，以下代码均有说明。

```
# 使用Objective类直接定义目标函数
model.profit = pyo.Objective(expr=model.revenue - model.expense,
                             sense=pyo.maximize)

# 使用装饰器定义目标函数
@model.Objective(sense=pyo.maximize)
def profit(m):
    return m.revenue - m.cost
```

第一种方法是使用`pyo.Objective()`，其中要优化的表达式通过`expr`关键字分配，目标类型通过`sense`关键字分配。为清晰起见，始终包含`sense`关键字参数是良好的实践。

最近的Pyomo版本提供了第二种使用Python装饰器（参见[Smi+]）指定目标的方法。Python装饰器修改下一行定义的函数的行为。在此情况下，装饰器`@model.Objective()`修改`profit()`的行为，使其向Pyomo返回利润表达式。关键字`sense`设置目标类型，可以是最大化或最小化目标函数返回的值。装饰后，函数`profit()`以Pyomo模型作为其第一个参数，并将其名称添加到模型属性中。

实际上，Pyomo装饰器是将函数插入Pyomo模型以充当表达式、目标或约束的标签。装饰器可以提高更复杂模型的可读性和可维护性。它们还简化了创建其他Pyomo对象表达式、约束和其他优化相关元素的语法。

##### 步骤6. 约束

约束是表达式之间的逻辑关系，定义了优化问题中可行解的范围。逻辑关系可以是等式（=）、小于（≤）或大于（≥）。

约束可以使用`pyo.Constraint()`创建。约束作为关键字参数`expr`传递给`pyo.Constraint()`。对于此应用，约束可以表示如下：

```
model.raw_materials = pyo.Constraint(expr=10 * model.y_U + 9 * model.y_V <=
                                     model.x_M)
model.labor_A = pyo.Constraint(expr=1 * model.y_U + 1 * model.y_V <=
                               model.x_A)
model.labor_B = pyo.Constraint(expr=2 * model.y_U + 1 * model.y_V <=
                               model.x_B)
```

或者，`@model.Constraint()`装饰器将以下函数的输出“标记”为约束。对于当前示例，约束使用装饰器表示如下所示。在本书及其配套笔记本中，我们尽可能使用装饰器来提高Pyomo模型的可读性和可维护性。

```python
@model.Constraint()
def raw_materials(m):
    return 10 * m.y_U + 9 * m.y_V <= m.x_M

@model.Constraint()
def labor_A(m):
    return 1 * m.y_U + 1 * m.y_V <= m.x_A

@model.Constraint()
def labor_B(m):
    return 2 * m.y_U + 1 * m.y_V <= m.x_B
```

##### 第7步：求解模型

模型已完全定义，下一步是计算解。这通过将我们在第1步中使用SolverFactory创建的求解器对象应用于模型来完成，如下所示代码所示。可选关键字`tee=True`会导致求解器打印详细输出，这在调试开发新模型时出现的问题时很有帮助。

```python
results = SOLVER.solve(model, tee=True)
```

##### 第8步：报告解

大多数应用的最后一步是以合适的格式报告解。我们在此示例中使用Pandas库演示简单的表格和图形报告。后续章节将展示报告和可视化解的其他方法。
Pyomo提供了多个函数来创建包含解值的模型报告。`pprint()`方法可以应用于整个模型或模型的单个组件。注意，除了`pprint()`，还存在`display()`：前者即使在求解模型之前也能很好地工作，而后者则假设已经找到了解。如果模型已经求解，使用哪一个则取决于个人喜好。

```python
# 显示整个模型
model.pprint()
# 显示模型的一个组件
model.profit.pprint()
```

在Pyomo模型的解成功计算后，目标函数、表达式和决策变量的值可以通过`pyo.value()`访问。结合Python的f字符串[Pyt23]，`pyo.value()`提供了一种创建格式化报告的便捷方式。Pyomo提供了一种访问解的快捷表示法。

在计算出解后，会创建一个与决策变量同名的函数，该函数将报告解的值。

```python
# 访问变量或表达式的值
pyo.value(model.profit)

# 使用f字符串打印变量或表达式的值
print(f" Profit = {pyo.value(model.profit): 9.2f}")
print(f"Revenue = {pyo.value(model.revenue): 9.2f}")
print(f"    Cost = {pyo.value(model.cost): 9.2f}")

# 访问解值的快捷方式
print("x_A =", model.x_A())
print("x_B =", model.x_B())
print("x_M =", model.x_M())
```

或者，可以使用Pandas创建报告。Pandas是一个用于处理Python中数据的开源库，在数据科学社区中被广泛使用。这里，我们使用一个Pandas Series()对象来保存和显示解数据。

```python
# 为生产和原材料创建pandas series
production = pd.Series(
    {
        "U": pyo.value(model.y_U),
        "V": pyo.value(model.y_V),
    }
)

raw_materials = pd.Series(
    {
        "A": pyo.value(model.x_A),
        "B": pyo.value(model.x_B),
        "M": pyo.value(model.x_M),
    }
)

# 创建一个1x2的子图网格并配置全局设置
fig, ax = plt.subplots(1, 2, figsize=(8, 3.5))
plt.rcParams["font.size"] = 12
colors = plt.cm.tab20c.colors
color_sets = [[colors[0], colors[4]], [colors[16], colors[8], colors[12]]]
datasets = [production, raw_materials]
titles = ["Production", "Raw Materials"]

# 在子图上绘制数据
for i, (data, title, color_set) in enumerate(zip(datasets, titles,
                                                color_sets)):
    data.plot(ax=ax[i], kind="barh", title=title, alpha=0.7, color=color_set)
    ax[i].set_xlabel("Units")
    ax[i].invert_yaxis()
plt.tight_layout()
plt.show()
```

![](img/348dec8ddc487993d0c40a0ca5a9ab74_34_0.png)

**图1.2** 最优解的可视化以及所需劳动力A和B以及市场需求的相应值。

然后我们可以使用Matplotlib库对其进行可视化，例如，使用条形图（见图1.2）。

#### 1.6 本书内容预期

本书涵盖了建模优化问题的基础理论和应用（数值）两个方面。我们认为这种结合极其重要。
首先，因为优化是一个主要基于特定应用发展起来的数学领域，如果不从应用角度来介绍它，就失去了意义。其次，理解优化工具背后的数学原理为用户提供了必要的技能，以选择正确的方法、解释解并创建自己的优化工具。
基于这些原因，我们将逐步建立对优化问题建模的数学理解和能力，从最简单到最复杂的问题。接下来，我们将展示如何使用Pyomo来表述它们，使用合适的求解器来求解它们，并解释获得的解。
为了将这两者顺利结合，我们在每章末尾提供一个完整的示例，将现实生活中的情况转化为模型，并指出我们每次所做的建模决策。此外，我们将展示如何解释求解器为我们构建的优化模型提供的输出。
解释输出是建模的逆过程：从抽象回到现实。假设一个寻找路径的模型包含各个变量，这些变量说明是否使用了每个可能的线段。这些变量允许我们识别使用的线段，并通过将一个线段的终点与另一个线段的起点匹配，将它们按正确的顺序连接起来。
在整本书中，为了保持符号简洁，我们经常使用向量和矩阵表示法。因此，我们在附录A中包含了必要的（基础）线性代数知识。

# 练习

**练习1.1** 你刚刚预订了一个周末出游，并选好了装行李的包。是时候决定带什么了，你已经把所有可能相关的物品都摊在床上。所有东西似乎都能装进包里，但由于涉及一些步行，你规定了愿意携带的最大重量。你刚读完第1章，决定将你的行李决策表述为一个优化问题。

(a) 你能按照第1.2节的思路描述你关于带什么的决策吗？

(b) 现在你想知道表达约束和目标所需的数据。你能获得所有需要的数据吗？你需要做什么？

(c) 你现在能够以客观的方式描述要携带的潜在物品，包括数据。如下所示：

| 物品 | 克 | 效用 |
|---|---|---|
| 拖鞋 | 150 | 10 |
| 睡衣 | 350 | 9 |
| 一条裤子 | 250 | 6 |
| 蓝色T恤 | 100 | 6 |
| 红色T恤 | 120 | 7 |
| 保温瓶 | 500 | 6 |
| 口腔卫生套装 | 120 | 9 |
| 这本书 | 550 | 8 |
| 最新的丹·布朗小说 | 850 | 8 |
| 双筒望远镜 | 350 | 6 |
| 内衣 | 100 | 10 |
| 袜子 | 50 | 9 |

你决定携带不超过一点五千克（你不考虑体积因素）。使用这些数据，你将如何建模你的行李组合优化以最大化总效用？

(d) 知道你可以为决策变量添加一个定义域，并通过声明`domain=pyo.Binary`使其具有所需的“是/否”行为，编写你需要做出决策的代码。

(e) 是否带这本书是不用考虑的：当然要带！这如何修改你的问题？

# 线性优化

#### 2.1 公式化

最简单且最可扩展的优化问题类型是目标函数和约束使用最简单的函数类型——线性函数来表述的问题。我们将这类问题称为**线性优化（LO）**问题。
以下示例说明了一个线性优化问题。

> **示例2.1（制造微芯片——问题表述）** BIM公司（Best International Machines）生产两种类型的微芯片：逻辑芯片（1克硅，1克塑料，4克铜）和存储芯片（1克锗，1克塑料，2克铜）。每个逻辑芯片可以以12美元的利润出售，每个存储芯片可以以9美元的利润出售。当前原材料库存如下：1000克硅，1500克锗，1750克塑料，4800克铜。在尊重原材料库存可用性的情况下，每种微芯片应生产多少才能使利润最大化？

设$x \ge 0$表示要生产的逻辑芯片数量，$y \ge 0$表示存储芯片数量。在上述描述的问题中，目标是最大化总利润。由于每个逻辑芯片的利润为12美元，每个存储芯片的利润为9美元，要最大化的总利润等于

$$12x + 9y.$$

在最大化这个量的同时，我们必须遵守一些约束。我们知道不能使用超过库存可用的原材料。对于铜，这意味着逻辑芯片的联合使用量为$4x$克（每个芯片4克，共$x$个芯片），存储芯片的联合使用量为$2y$克（每个芯片2克，共$y$个芯片），不能超过4800克铜的最大可用量：

$$4x + 2y \le 4800.$$

类似地，我们可以推导出硅的条件，它只涉及逻辑芯片（存储芯片不需要这种材料），

$$x \le 1000,$$

锗的条件，它只涉及存储芯片（逻辑芯片不需要这种材料），

$$y \le 1500,$$以及塑料的条件，它涉及两种芯片，

$$x + y \leq 1750.$$

将所有组成部分整合在一起，我们得到以下形式的优化问题：

$$
\begin{aligned}
\max \quad & 12x + 9y \\
\text{s.t.} \quad & x \leq 1000 \quad \text{(硅)} \\
& y \leq 1500 \quad \text{(锗)} \\
& x + y \leq 1750 \quad \text{(塑料)} \\
& 4x + 2y \leq 4800 \quad \text{(铜)} \\
& x, y \geq 0.
\end{aligned}
$$

示例 2.1 中描述的问题相对较小，仅有 $n = 2$ 个决策变量和 $m = 4$ 个约束条件。然而，很容易想象，增加更多产品和约束条件会使问题显著复杂化。在这种情况下，显式列出每个约束条件并完全展开所有表达式可能会模糊整体结构，使得难以辨别问题的关键方面。

事实上，使用向量和矩阵来表述、分析和比较线性优化问题要常见得多。这种格式不仅更符合计算实现，而且极大地促进了识别不同线性优化问题之间的相似性，无论它们是关于芯片生产还是食品制造。如果你是初次接触或需要复习如何使用向量和矩阵来表述方程和不等式，我们建议你参考附录 A。我们现在将使用向量和矩阵呈现线性优化问题的通用形式，并展示它如何涵盖示例 2.1 中描述的具体实例。

**示例 2.2（制造微芯片——矩阵表述）** 作为构建我们问题的向量-矩阵表述的第一步，我们将决策变量 $x$ 和 $y$ 重命名为 $x_1$ 和 $x_2$，得到：

$$
\begin{aligned}
\max \quad & 12x_1 + 9x_2 \\
\text{s.t.} \quad & x_1 \leq 1000 \quad \text{(硅)} \\
& x_2 \leq 1500 \quad \text{(锗)} \\
& x_1 + x_2 \leq 1750 \quad \text{(塑料)} \\
& 4x_1 + 2x_2 \leq 4800 \quad \text{(铜)} \\
& x_1, x_2 \geq 0.
\end{aligned}
$$

使用这种表示法，我们将决策变量向量表示为 $\boldsymbol{x} = \begin{pmatrix} x_1 \\ x_2 \end{pmatrix}$，其中 $x_1$ 和 $x_2$ 就是各自的分量。

我们现在使用向量形式重写目标函数。为此，我们定义向量

## 2.1 表述

$$c = \begin{pmatrix} 12 \\ 9 \end{pmatrix}$$

使得目标函数为

$$\max c^\top x = \max 12x_1 + 9x_2.$$

对于约束条件，我们将问题系数定义为

$$A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \\ 4 & 2 \end{bmatrix}, \quad \text{和} \quad b = \begin{pmatrix} 1000 \\ 1500 \\ 1750 \\ 4800 \end{pmatrix}.$$

不等式组 $Ax \le b$，逐行阅读时，正确地复制了所有约束条件：

$$Ax = \begin{bmatrix} x_1 \\ x_2 \\ x_1 + x_2 \\ 4x_1 + 2x_2 \end{bmatrix} \le \begin{pmatrix} 1000 \\ 1500 \\ 1750 \\ 4800 \end{pmatrix} = b \iff \begin{cases} x_1 \le 1000 \\ x_2 \le 1500 \\ x_1 + x_2 \le 1750 \\ 4x_1 + 2x_2 \le 4800. \end{cases}$$

这样，我们的优化问题就变成了：

$$
\begin{aligned}
\max \quad & c^\top x \\
\text{s.t.} \quad & Ax \le b \\
& x \ge 0.
\end{aligned}
$$

用简洁的矩阵形式表达问题的一个显著优势不仅在于节省空间，还在于它清晰地揭示了来自不同领域问题之间的相似性。这种统一性也允许我们使用单一工具（求解器）来解决所有问题。此外，当不必要的细节和方程被抽象为单一的矩阵-向量表达式时，线性优化问题的理论分析就变得简化，便于探索以下关键问题：

- 是否存在最优解？
- 是只有一个解还是多个解？
- 如何证明一个解的最优性？

为了对一整类优化问题一次性回答此类问题，通常定义所谓的优化问题**标准形式**，它规定 (i) 目标是最大化还是最小化，(ii) 约束是不等式还是等式，以及 (iii) 变量取什么符号。一旦我们确定了特定的标准形式，我们就可以推导出各种有用的结果和性质，这些结果和性质将适用于所考虑类别的所有问题（因为任何问题都可以转换为给定形式），而无需考虑“如果问题是最大化则……，如果是最小化则……”之类的情况。

在本书中，我们遵循标准惯例，用目标为最小化、所有约束为 $\ge$ 类型、所有变量为非负的线性优化问题来表示。换句话说，我们使用以下线性优化问题的通用表述：

### 2 线性优化

$$
\begin{aligned}
\min \quad & c^\top x \quad (2.4) \\
\text{s.t.} \quad & Ax \geq b \\
& x \geq 0
\end{aligned}
$$

其中 $n$ 个（决策）变量被分组在向量 $x \in \mathbb{R}^n$ 中，$c \in \mathbb{R}^n$ 是目标系数，$m$ 个线性约束由矩阵 $A \in \mathbb{R}^{m \times n}$ 和向量 $b \in \mathbb{R}^m$ 指定。

当然，线性优化问题也可以 (i) 是最大化问题，(ii) 涉及等式约束和 $\leq$ 形式的约束，以及 (iii) 具有无界或非正的决策变量 $x_i$。事实上，任何具有这些特征的线性优化问题都可以通过添加/删除变量和/或将特定不等式乘以 $-1$ 轻松转换为标准形式 (2.4)。为了说明这一点，我们将把我们的示例问题转换为这种标准形式，基于我们已有的表述。

> **示例 2.3（制造微芯片——从矩阵表述到标准最小化形式）** 回顾 (2.2) 中的问题及其矩阵表述 (2.3)。我们开始将上述线性优化问题转换为其标准形式，首先从其目标开始。最大化一个给定量等价于最小化该量的相反数，因此设置

$$\bar{c} = \begin{pmatrix} -12 \\ -9 \end{pmatrix}$$

就足够了，因为最小化

$$\bar{c}^\top x = -12x_1 - 9x_2$$

与最大化 $12x_1 + 9x_2$ 是相同的。

对于约束条件，我们也可以将所有左侧和右侧系数乘以 $-1$ 来构建以下矩阵和向量：

$$\bar{A} = \begin{bmatrix} -1 & 0 \\ 0 & -1 \\ -1 & -1 \\ -4 & -2 \end{bmatrix}, \quad \text{和} \quad \bar{b} = \begin{pmatrix} -1000 \\ -1500 \\ -1750 \\ -4800 \end{pmatrix}.$$

可以很容易地检查，不等式组 $\bar{A}x \geq \bar{b}$，逐行阅读时，确实产生了所有问题约束：

$$\bar{A}x = \begin{bmatrix} -x_1 \\ -x_2 \\ -x_1 - x_2 \\ -4x_1 - 2x_2 \end{bmatrix} \geq \begin{pmatrix} -1000 \\ -1500 \\ -1750 \\ -4800 \end{pmatrix} = \bar{b} \iff \begin{cases} x_1 \leq 1000 \\ x_2 \leq 1500 \\ x_1 + x_2 \leq 1750 \\ 4x_1 + 2x_2 \leq 4800. \end{cases}$$

因此，我们将原始问题重新表述为标准形式：

$$
\begin{aligned}
\min \quad & \bar{c}^\top x \\
\text{s.t.} \quad & \bar{A}x \geq \bar{b} \\
& x \geq 0.
\end{aligned}
$$

## 2.1 表述

在投入精力表述了第一个问题之后，我们现在准备实际分析这个问题及其可行/最优解集。

**示例 2.4（制造微芯片——问题分析）** 为了建立对可行集的一些直观认识，我们可以列出一些容易猜测的可行解的小列表，并计算相应的目标函数值，见表 2.1。它们可以通过计算多个约束条件取等号的点来获得。

表 2.1 *可行集的所有角点列表及相应的目标函数值。*

| $x_1$ | $x_2$ | 值 |
|---|---|---|
| 0.0 | 0.0 | 0.0 |
| 0.0 | 1500.0 | 13,500.0 |
| 250.0 | 1500.0 | 16,500.0 |
| 650.0 | 1100.0 | 17,700.0 |
| 1000.0 | 0.0 | 12,000.0 |
| 1000.0 | 400.0 | 15,600.0 |

利用我们有一个二维问题的事实，我们可以可视化整个可行集（见图 2.1）。

(2.2) 中的优化问题可以在 Pyomo 中实现如下：

```python
m = pyo.ConcreteModel("BIM production planning")

# Decision variables and their domains
m.x1 = pyo.Var(domain=pyo.NonNegativeReals)
m.x2 = pyo.Var(domain=pyo.NonNegativeReals)

# Objective function
m.profit = pyo.Objective(expr=12 * m.x1 + 9 * m.x2, sense=pyo.maximize)

# Constraints
m.silicon = pyo.Constraint(expr=m.x1 <= 1000)
m.germanium = pyo.Constraint(expr=m.x2 <= 1500)
m.plastic = pyo.Constraint(expr=m.x1 + m.x2 <= 1750)
m.copper = pyo.Constraint(expr=4 * m.x1 + 2 * m.x2 <= 4800)

SOLVER.solve(m)
```

请注意，强制两个变量非负的约束，即 $x_1, x_2 \geq 0$，没有显式地作为 Pyomo 约束实现，而是通过变量声明中的 `domain=NonNegativeReals` 参数包含在内。

如果我们想实现相同的优化问题但利用其标准形式，我们可以使用 `numpy` 库如下：

### 2 线性优化

![](img/348dec8ddc487993d0c40a0ca5a9ab74_41_0.png)

**图 2.1** 可行集（灰色区域），由线性约束（实线）和与目标函数对应的等值线（平行虚线）围成。

```python
m = pyo.ConcreteModel("BIM BIM production planning in matrix form")

# Define the number of variables and constraints
n_vars = 2
n_constraints = 4

# Decision variables and their domain
m.x = pyo.Var(range(n_vars), domain=pyo.NonNegativeReals)

# Define the vectors and matrices
c = np.array([-12, -9])
A = np.array([[-1, 0], [0, -1], [-1, -1], [-4, -2]])
b = np.array([-1000, -1500, -1750, -4800])

# Objective function
m.profit = pyo.Objective(
    expr=sum(c[i] * m.x[i] for i in range(n_vars)), sense=pyo.minimize
)

# Constraints
m.constraints = pyo.ConstraintList()
for i in range(n_constraints):
    m.constraints.add(expr=sum(A[i, j] * m.x[j] for j in range(n_vars)) >= b[i])

SOLVER.solve(m)
```

上面的例子建模起来相当直接，因为决策变量的选择是显而易见的，约束条件也容易表述。此外，手工找到最优解也很容易，并且“肉眼”就能明显看出它确实是最优的。

令人惊讶的是，即使规模更大、看似更复杂的问题，也可以仅使用线性约束来建模。然而，对于这类问题，我们通常无法手工求解，也无法“凭肉眼”判断某个特定解是否为最优解。为了能够自信地处理现实世界的问题，我们需要获取更多关于线性优化的知识。

在接下来的章节中，我们将扩展目前所学的内容。首先，我们将扩展使用线性约束对各种情况进行建模的能力。其次，我们将为寻找给定解的最优性证明提供正式定义。最后，我们将直观地解释线性优化问题的数值算法是如何工作的。

#### 2.2 建模技术

对于某些表达式，例如示例 2.1 中的那些，很明显我们可以用线性函数来表示它们。然而，对于现实世界应用中的许多相关目标函数和约束条件，要快速识别出这一点则更为困难。同时，由于线性优化问题迄今为止是最容易求解的问题，只要可能，就应该使用线性约束来表达问题。为此，我们将介绍一系列有用的线性优化建模技术。

##### 2.2.1 绝对值

使用绝对值来构建优化模型通常很有用。然而，它们的存在使得问题更难求解，因为绝对值是一个非线性函数。在本小节中，我们将展示在大多数情况下，通过对包含绝对值的表达式进行简单的操作，可以使优化问题重新变为线性问题。

设 $g: \mathbb{R}^n \rightarrow \mathbb{R}$ 是决策变量 $x$ 的一个线性函数。首先，考虑约束中出现形如 $|g(x)|$ 的绝对值的情况。在这种情况下，我们可以引入一个辅助变量 $y \in \mathbb{R}$，并将所有出现的 $|g(x)|$ 替换为 $y$，前提是我们在优化问题中添加以下两个额外的约束：

$$
\begin{cases}
y \geq g(x) \\
y \geq -g(x).
\end{cases}
$$

请注意，即使没有明确表述，变量 $y$ 也始终是非负的。

例如，考虑以下约束 $2|x_1 + 5x_2 - x_3| - 3|x_2 + 7x_4| \leq 10$。应用上述技术两次，每个绝对值一次（因此引入两个辅助变量 $y$ 和 $z$），我们可以得到以下等效的线性约束集：

$$
\begin{cases}
2y - 3z \leq 10 \\
y \geq x_1 + 5x_2 - x_3 \\
y \geq -(x_1 + 5x_2 - x_3) \\
z \geq x_2 + 7x_4 \\
z \geq -(x_2 + 7x_4).
\end{cases}
$$

现在考虑优化问题中目标函数出现形如 $|f(\mathbf{x})|$ 的绝对值的情况，其中 $f: \mathbb{R}^n \to \mathbb{R}$ 是决策变量 $\mathbf{x}$ 的某个线性函数。只有在以下情况下，该问题才能被线性化：

- 它是一个最小化问题，并且 $|f(\mathbf{x})|$ 前面的系数为正；或者
- 它是一个最大化问题，并且 $|f(\mathbf{x})|$ 前面的系数为负。

如果我们处于这两种情况之一，对于目标函数中出现的每个形如 $|f(\mathbf{x})|$ 的绝对值，我们可以这样做：(i) 引入两个新的非负变量 $y^+, y^- \geq 0$，(ii) 将每个出现的 $|f(\mathbf{x})|$ 替换为 $y^+ + y^-$，以及 (iii) 添加线性约束 $f(\mathbf{x}) = y^+ - y^-$。很容易证明，对于每一对新的辅助变量 $y^+, y^-$，在修改后问题的任何解中，$y^+$ 或 $y^-$ 中总有一个为零。

例如，考虑一个最小化问题，其目标函数为 $|x_1 - 2x_4| + 3x_2$。使用表达式 $f(\mathbf{x}) = x_1 - 2x_4$，我们可以得到以下等效的线性优化问题：

$$
\begin{aligned}
\min \quad & y^+ + y^- + 3x_2 \\
\text{s.t.} \quad & \dots \\
& y^+ - y^- = x_1 - 2x_4 \\
& y^+, y^- \geq 0.
\end{aligned}
$$

如果线性函数的绝对值出现在目标函数中，但不符合上述两种情况中的任何一种，这种方法就行不通了。尽管如此，优化问题仍然可以线性化，但需要使用整数变量，我们将在第 3 章中介绍。

> **示例 2.5（最小绝对偏差回归）** 线性回归是一种监督机器学习技术，至少可以追溯到十九世纪。它仍然是现代数据分析的基石，生成一个线性模型，根据一个或多个自变量预测因变量的值。本笔记本介绍了一种不同于传统线性回归的方法，采用线性优化基于最小绝对偏差（LAD）指标进行优化。

与旨在最小化平方误差和的标准技术不同，这种基于 LAD 的方法侧重于最小化观测值与估计值之间的绝对差之和。这对应于考虑误差的 $L_1$ 范数，该范数以其对异常值的鲁棒性而闻名。这里介绍的方法紧密遵循综述论文 [NW82]。

假设我们有一个有限的数据集，包含 $n$ 个点 $\{ (\mathbf{X}^{(i)}, y^{(i)}) \}_{i=1,\dots,n}$，其中 $\mathbf{X}^{(i)} \in \mathbb{R}^k$ 且 $y^{(i)} \in \mathbb{R}$。线性回归模型假设 $k$ 个回归变量向量 $\mathbf{X}$ 与因变量 $y$ 之间的关系是线性的。这种关系通过误差或偏差项 $e_i$ 来建模，它量化了每个数据点偏离模型预测的程度，定义如下：

$$
e_i := y^{(i)} - \boldsymbol{m}^\top \boldsymbol{X}^{(i)} - b = y^{(i)} - \sum_{j=1}^k X_j^{(i)} m_j - b, \quad (2.5)
$$

其中 $m_1, \ldots, m_k$ 和 $b$ 是某些实数。

LAD 是此类线性回归的一种可能的统计最优性准则。与著名的最小二乘技术类似，它试图找到一个线性系数向量 $\boldsymbol{m} = (m_1, \ldots, m_k)$ 和截距 $b$，使得模型能够紧密地近似给定的数据集。该方法最小化绝对误差之和，即 $\sum_{i=1}^n |e_i|$。

因此，LAD 回归可以表述为一个优化问题，其中截距 $b$、系数 $m_i$ 和误差 $e_i$ 作为决策变量，即

$$
\begin{aligned}
\min \quad & \sum_{i=1}^n |e_i| \quad (2.6) \\
\text{s.t.} \quad & e_i = y^{(i)} - \boldsymbol{m}^\top \boldsymbol{X}^{(i)} - b, \quad \forall i = 1, \ldots, n \\
& e_i \in \mathbb{R}, \quad \forall i = 1, \ldots, n \\
& \boldsymbol{m} \in \mathbb{R}^k, \\
& b \in \mathbb{R}.
\end{aligned}
$$

由于这是一个最小化问题，并且绝对值出现在目标函数中，我们可以使用绝对值技巧将其转化为线性问题。更具体地说，为每个项 $e_i$ 引入两个新变量 $e_i^-, e_i^+ \ge 0$，我们可以将 (2.6) 重写为

$$
\begin{aligned}
\min \quad & \sum_{i=1}^n (e_i^+ + e_i^-) \quad (2.7) \\
\text{s.t.} \quad & e_i^+ - e_i^- = y^{(i)} - \boldsymbol{m}^\top \boldsymbol{X}^{(i)} - b, \quad \forall i = 1, \ldots, n \\
& e_i^+, e_i^- \ge 0, \quad \forall i = 1, \ldots, n \\
& \boldsymbol{m} \in \mathbb{R}^k, \\
& b \in \mathbb{R}.
\end{aligned}
$$

这个线性优化问题可以在 Pyomo 中实现如下，示例可视化见图 2.2。

```python
m = pyo.ConcreteModel("LAD regression")

# get dimensions of data, assuming the data points have already been
# imported as (X, y)
n, k = X.shape

# create index sets (note use of Python style zero based indexing)
model.I = pyo.RangeSet(0, n - 1)
model.J = pyo.RangeSet(0, k - 1)

# create variables
model.ep = pyo.Var(model.I, domain=pyo.NonNegativeReals)
```

### 2 线性优化

```python
model.em = pyo.Var(model.I, domain=pyo.NonNegativeReals)
model.m = pyo.Var(model.J)
model.b = pyo.Var()

# 约束条件
@model.Constraint(model.I)
def residuals(m, i):
    return m.ep[i] - m.em[i] == y[i] - sum(X[i][j] * m.m[j] for j in m.J) - m.b

# 目标函数
@model.Objective(sense=pyo.minimize)
def sum_of_abs_errors(m):
    return sum(m.ep[i] + m.em[i] for i in m.I)

SOLVER.solve(model)
```

在上述代码中，我们引入了两个新的Pyomo组件。首先，我们使用了Pyomo的“RangeSet”组件来定义一个包含一系列数值的集合。这是为决策变量、约束条件和其他模型组件指定索引的一种便捷方式。请注意，与Python原生的`range`函数不同，`RangeSet`同时包含起始值和结束值。

其次，我们使用了Pyomo支持的另一种方法，它利用Python装饰器来定义目标函数和约束条件。使用装饰器使得Pyomo模型更易于阅读和维护，这也将成为本书代码片段的默认约定。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_45_0.png)

## 示例 2.6（投资组合优化——最小化平均绝对偏差）

投资组合优化和现代投资组合理论在金融和投资领域有着悠久而重要的历史。其核心思想是找到一种金融证券的投资组合，以实现金融风险与回报之间的最佳平衡。在本例中，我们考虑[KY91]中提出的方法，该方法试图最小化投资组合回报的平均绝对偏差（MAD）作为金融风险的度量。我们直接使用历史股票价格数据（如图2.3所示）将这样一个模型构建为一个大规模线性优化问题。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_46_0.png)

图 2.3 一组股票在三年期间的历史价格（对数尺度）。

投资组合优化问题是在满足所需回报率约束以及投资者希望施加的任何其他约束条件下，找到一种投资资本配置以最小化投资组合的风险度量。假设我们可以在固定时间范围内的每个交易日$t$（$t = 1, \dots, T$）做出投资决策，并且有一组$J$种资产可供选择投资。

如果我们希望获得有保证的最低投资组合回报率$R$，同时又要最小化风险，我们可以选择将投资组合回报的平均绝对偏差（MAD）作为目标函数。更具体地说，我们可以考虑$J$种资产在$T$个时间段内的投资组合回报的MAD，其中资产$j$的权重为$w_j$，其表达式为

$$\text{MAD}(\boldsymbol{w}) = \frac{1}{T} \sum_{t=1}^{T} \left| \sum_{j=1}^{J} w_j (r_{t,j} - \bar{r}_j) \right|,$$

其中$r_{t,j}$是资产$j$在时间$t$的回报率，$\bar{r}_j$是资产$j$的平均回报率，$w_j$是投资于资产$j$的资金占投资组合总额的比例。请注意，由于使用了绝对值，投资组合的MAD并非单个资产MAD $\Delta_j$的加权和，对于每个$j = 1, \dots, J$，$\Delta_j$定义为

$$\Delta_j = \frac{1}{T} \sum_{t=1}^T |r_{t,j} - \bar{r}_j|.$$

MAD投资组合优化问题为

$$\begin{aligned}
\min \quad & \frac{1}{T} \sum_{t=1}^T \left| \sum_{j=1}^J w_j(r_{t,j} - \bar{r}_j) \right| \\
\text{s.t.} \quad & \sum_{j=1}^J w_j \bar{r}_j \geq R \\
& \sum_{j=1}^J w_j = 1 \\
& w_j \geq 0, \quad \forall j \in J \\
& w_j \leq w_j^{ub}, \quad \forall j \in J.
\end{aligned}$$

下界$w_j \geq 0$是“禁止卖空”约束。上界$w_j \leq w_j^{ub}$强制要求投资组合达到一定的分散化水平。为每个$t = 1, \dots, T$定义两组辅助变量$u_t \geq 0$和$v_t \geq 0$，可以将问题重新表述为一个线性优化（LO）问题：

$$\begin{aligned}
\min \quad & \frac{1}{T} \sum_{t=1}^T (u_t + v_t) \\
\text{s.t.} \quad & u_t - v_t = \sum_{j=1}^J w_j(r_{t,j} - \bar{r}_j), \quad \forall t \in 1, \dots, T \\
& \sum_{j=1}^J w_j \bar{r}_j \geq R \\
& \sum_{j=1}^J w_j = 1 \\
& w_j \geq 0, \quad \forall j \in J \\
& w_j \leq w_j^{ub}, \quad \forall j \in J \\
& u_t, v_t \geq 0, \quad \forall t = 1, \dots, T.
\end{aligned}$$

我们可以在Pyomo中如下实现这一点，我们将整个代码封装在一个便捷的函数中：

#### 2.2 建模技术

```python
def mad_portfolio(assets):
    daily_returns = assets.diff()[1:] / assets.shift(1)[1:]
    mean_return = daily_returns.mean()

    m = pyo.ConcreteModel("MAD portfolio optimization")

    m.R = pyo.Param(mutable=True, default=0)
    m.w_lb = pyo.Param(mutable=True, default=0)
    m.w_ub = pyo.Param(mutable=True, default=1.0)

    m.ASSETS = pyo.Set(initialize=assets.columns)
    m.TIME = pyo.RangeSet(len(daily_returns.index))

    m.w = pyo.Var(m.ASSETS)
    m.u = pyo.Var(m.TIME, domain=pyo.NonNegativeReals)
    m.v = pyo.Var(m.TIME, domain=pyo.NonNegativeReals)

    @m.Objective(sense=pyo.minimize)
    def MAD(m):
        return sum(m.u[t] + m.v[t] for t in m.TIME) / len(m.TIME)

    @m.Constraint(m.TIME)
    def portfolio_returns(m, t):
        date = daily_returns.index[t - 1]
        return m.u[t] - m.v[t] == sum(
            m.w[j] * (daily_returns.loc[date, j] - mean_return[j]) for j in
            m.ASSETS
        )

    @m.Constraint()
    def sum_of_weights(m):
        return sum(m.w[j] for j in m.ASSETS) == 1

    @m.Constraint()
    def mean_portfolio_return(m):
        return sum(m.w[j] * mean_return[j] for j in m.ASSETS) >= m.R

    @m.Constraint(m.ASSETS)
    def no_short(m, j):
        return m.w[j] >= m.w_lb

    @m.Constraint(m.ASSETS)
    def diversify(m, j):
        return m.w[j] <= m.w_ub

    return m
```

```python
# 假设历史资产价格已作为名为 assets 的 DataFrame 导入
m = mad_portfolio(assets)
m.w_lb = 0
m.w_ub = 0.2
m.R = 0.001
SOLVER.solve(m)
```

在上面的代码中，我们引入了两个新的Pyomo组件。首先，我们使用了Pyomo的“Param”组件，它作为优化问题参数的容器。这些参数在模型范围内是不可变的，作为求解器使用的常数，但不会改变。它们可以是标量值、数组，甚至是带索引的集合，并可用于目标函数和约束条件中，以提供数值系数或边界。

我们还使用了“Set”组件，它可以在Pyomo中用于定义集合，这些集合作为索引变量、参数、约束条件和优化模型其他组件的基础。集合对于构建复杂模型至关重要，使您能够高效地表示多维变量和约束条件。

上述投资组合问题的最优解及其性质如图2.4所示。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_49_0.png)

##### 2.2.2 最小最大目标

另一类看似复杂但可以轻松重写为线性优化（LO）问题的目标函数，是那些表示为多个线性函数最大值的函数。给定一个有限索引集$\mathcal{K}$和一组向量$\{c_k\}_{k \in \mathcal{K}}$，最小最大问题由下式给出

$$\min_{k \in \mathcal{K}} \max c_k^T x. \tag{2.8}$$

像(2.8)这样的通用表达式可以通过引入一个辅助变量$z$并设定如下条件进行线性化

$$\begin{aligned} \min \quad & z \\ \text{s.t.} \quad & c_k^T x \leq z, \quad \forall k \in \mathcal{K}. \end{aligned}$$

这个技巧之所以有效，是因为如果*所有*对应于不同索引$k \in \mathcal{K}$的量都低于辅助变量$z$，那么我们就能保证它们的最大值也低于$z$，反之亦然。请注意，绝对值函数可以重写为$|x_i| = \max\{x_i, -x_i\}$，因此，涉及目标函数中绝对值的优化问题的线性化是此方法的一个特例。

> **示例 2.7（制造微芯片——最大化最低可能利润）** 正如我们可以在(2.8)中最小化最大值一样，我们也可以最大化最小值。让我们考虑与示例2.1相同的BIM微芯片生产问题，但假设微芯片的销售价格存在不确定性。BIM估计价格有三种可能情景$P = \{(\$12,\$9),(\$11,\$10),(\$8,\$11)\}$，而不仅仅是名义价格$12和$9。一个旨在实现最低可能利润中最大值的生产计划优化问题，可以使用上述技巧进行表述，并在Pyomo中实现如下：

```python
def BIM_maxmin(costs):
    m = pyo.ConcreteModel("BIM production planning with maxmin objective")

    m.x1 = pyo.Var(domain=pyo.NonNegativeReals)
    m.x2 = pyo.Var(domain=pyo.NonNegativeReals)
    m.z = pyo.Var()

    m.profit = pyo.Objective(sense=pyo.maximize, expr=m.z)

    m.maxmin = pyo.ConstraintList()
    for c1, c2 in costs:
        m.maxmin.add(expr=m.z <= c1 * m.x1 + c2 * m.x2)

    m.silicon = pyo.Constraint(expr=m.x1 <= 1000)
    m.germanium = pyo.Constraint(expr=m.x2 <= 1500)
    m.plastic = pyo.Constraint(expr=m.x1 + m.x2 <= 1750)
    m.copper = pyo.Constraint(expr=4 * m.x1 + 2 * m.x2 <= 4800)

    return m

BIM = BIM_maxmin([[12, 9], [11, 10], [8, 11]])
SOLVER.solve(BIM)
```

在Pyomo中，“ConstraintList”充当一个灵活的容器，用于在优化模型中存储约束表达式列表。与通常涉及预定义索引的常规Constraint组件不同，ConstraintList允许我们动态添加约束，这在约束数量事先未知或根据条件逻辑变化时特别有用。这种动态特性使得以编程方式构建和修改模型变得更加容易。

##### 2.2.3 分式目标

在某些问题中，我们可能希望最小化一个量与另一个量的比值，其中两者都依赖于决策变量。尽管像

$$\frac{x_1}{2x_2 + 5}$$

这样的项显然不是线性表达式，但在某些条件下，也可以使用线性问题来最小化它们。为了演示这一点，取一个有限索引集 $\mathcal{I}$，并考虑具有如下形式分式目标函数的优化问题：

$$\begin{aligned}
\min \quad & \frac{\boldsymbol{c}^\top \boldsymbol{x} + \alpha}{\boldsymbol{d}^\top \boldsymbol{x} + \beta} \\
\text{s.t.} \quad & A\boldsymbol{x} \leq \boldsymbol{b} \\
& \boldsymbol{x} \geq 0,
\end{aligned}$$

其中项 $\boldsymbol{d}^\top \boldsymbol{x} + \beta$ 在 $\boldsymbol{x}$ 的整个可行集上要么严格为正，要么严格为负。

首先令 $t = (\boldsymbol{d}^\top \boldsymbol{x} + \beta)^{-1}$，然后对每个索引 $i$ 令 $y_i = x_i t$，我们得到以下等价的线性优化问题：

$$\begin{aligned}
\min \quad & \boldsymbol{c}^\top \boldsymbol{y} + \alpha t \\
\text{s.t.} \quad & A\boldsymbol{y} \leq t\boldsymbol{b} \\
& \boldsymbol{d}^\top \boldsymbol{y} + \beta t = 1 \\
& t \geq 0 \\
& \boldsymbol{y} \geq 0.
\end{aligned}$$

注意，$t$ 的不等式实际上应该是严格的，即 $t > 0$，但鉴于上述对 $\boldsymbol{d}^\top \boldsymbol{x} + \beta$ 的假设，放宽约束并不会改变最优解。

**示例 2.8（制造微芯片——不同的利润公式）** 回顾示例 2.1 中引入的 BIM 生产模型。现在假设数对 $(12,9)$ 反映的是以美元计的销售价格（收入），而不是每单位生产的利润。那么我们需要考虑生产成本。假设芯片 $(x_1, x_2)$ 的生产成本等于固定成本 100（与生产数量无关）加上 $7/6x_1$ 再加上 $5/6x_2$。最大化收入与成本之间的差额是合理的。这种方法得到以下线性模型：

#### 2.2 建模技术

$$\begin{aligned}
\max \quad & \left(12 - \frac{7}{6}\right)x_1 + \left(9 - \frac{5}{6}\right)x_2 - 100 \\
\text{s.t.} \quad & x_1 \leq 1000 \quad \text{(硅)} \\
& x_2 \leq 1500 \quad \text{(锗)} \\
& x_1 + x_2 \leq 1750 \quad \text{(塑料)} \\
& 4x_1 + 2x_2 \leq 4800 \quad \text{(铜)} \\
& x_1, x_2 \geq 0.
\end{aligned}$$

```python
def BIM_with_revenues_minus_costs():
    m = pyo.ConcreteModel("BIM production planning with revenues minus costs")

    m.x1 = pyo.Var(domain=pyo.NonNegativeReals)
    m.x2 = pyo.Var(domain=pyo.NonNegativeReals)

    m.revenue = pyo.Expression(expr=12 * m.x1 + 9 * m.x2)
    m.variable_cost = pyo.Expression(expr=7 / 6 * m.x1 + 5 / 6 * m.x2)
    m.fixed_cost = 100

    m.profit = pyo.Objective(
        sense=pyo.maximize, expr=m.revenue - m.variable_cost - m.fixed_cost
    )

    m.silicon = pyo.Constraint(expr=m.x1 <= 1000)
    m.germanium = pyo.Constraint(expr=m.x2 <= 1500)
    m.plastic = pyo.Constraint(expr=m.x1 + m.x2 <= 1750)
    m.copper = pyo.Constraint(expr=4 * m.x1 + 2 * m.x2 <= 4800)

    return m

BIM_linear = BIM_with_revenues_minus_costs()
SOLVER.solve(BIM_linear)
```

这个第一个模型与原始 BIM 模型具有相同的最优解，即 (650,1100)，收入为 17,700，成本为 1775。

或者，我们可能旨在优化计划的效率，表示为收入与成本的比率：

$$\begin{aligned}
\max \quad & \frac{12x_1 + 9x_2}{\frac{7}{6}x_1 + \frac{5}{6}x_2 + 100} \\
\text{s.t.} \quad & x_1 \leq 1000 \quad \text{(硅)} \\
& x_2 \leq 1500 \quad \text{(锗)} \\
& x_1 + x_2 \leq 1750 \quad \text{(塑料)} \\
& 4x_1 + 2x_2 \leq 4800 \quad \text{(铜)} \\
& x_1, x_2 \geq 0.
\end{aligned}$$

### 2 线性优化

要解决这个第二个版本，我们需要处理目标函数中出现的分式，方法是引入一个辅助变量 $t \geq 0$。更具体地说，我们将模型重新表述如下：

$$\begin{aligned}
\max \quad & 12y_1 + 9y_2 \\
\text{s.t.} \quad & y_1 \leq 1000 \cdot t \quad & (\text{硅}) \\
& y_2 \leq 1500 \cdot t \quad & (\text{锗}) \\
& y_1 + y_2 \leq 1750 \cdot t \quad & (\text{塑料}) \\
& 4y_1 + 2y_2 \leq 4800 \cdot t \quad & (\text{铜}) \\
& \frac{7}{6}y_1 + \frac{5}{6}y_2 + 100 \cdot t = 1 \quad & (\text{分式}) \\
& y_1, y_2, t \geq 0.
\end{aligned}$$

尽管进行了变量替换，我们总是可以通过 $(x_1, x_2) = (y_1/t, y_2/t)$ 来恢复原始解。

```python
def BIM_with_revenues_over_costs():
    m = pyo.ConcreteModel("BIM production planning with revenues over costs")

    m.y1 = pyo.Var(domain=pyo.NonNegativeReals)
    m.y2 = pyo.Var(domain=pyo.NonNegativeReals)
    m.t = pyo.Var(domain=pyo.NonNegativeReals)

    m.revenue = pyo.Expression(expr=12 * m.y1 + 9 * m.y2)
    m.variable_cost = pyo.Expression(expr=7 / 6 * m.y1 + 5 / 6 * m.y2)
    m.fixed_cost = 100

    m.profit = pyo.Objective(sense=pyo.maximize, expr=m.revenue)

    m.silicon = pyo.Constraint(expr=m.y1 <= 1000 * m.t)
    m.germanium = pyo.Constraint(expr=m.y2 <= 1500 * m.t)
    m.plastic = pyo.Constraint(expr=m.y1 + m.y2 <= 1750 * m.t)
    m.copper = pyo.Constraint(expr=4 * m.y1 + 2 * m.y2 <= 4800 * m.t)
    m.frac = pyo.Constraint(expr=m.variable_cost + m.fixed_cost * m.t == 1)

    return m

BIM_fractional = BIM_with_revenues_over_costs()
SOLVER.solve(BIM_fractional)
```

第二个模型的最优解为 $(250, 1500)$，收入为 $16,500$，成本为 $1641.667$。

对于最优解，以收入与成本比率衡量的效率，两个模型是不同的。对于第一个模型，效率等于 $\frac{17,700}{1775} = 9.972$，严格小于第二个模型的效率，即 $\frac{16,500}{1641.667} = 10.051$。

#### 2.3 线性对偶

在示例 2.1 及其所有后续变体中，求解器确信它提供给我们的解是最优解。这种确定性是如何实现的？我们现在将开发一种通用方法来构建这样的**最优性证明**。首先，我们将演示如何为一个小问题手动猜测/创建这样一个证明。

> **示例 2.9（制造微芯片——最优性证明）** 我们再次考虑示例 2.1 中提出的 BIM 生产问题，并展示如何通过操作其约束来推导我们已找到解的最优性证明。首先考虑约束 $x_1 \le 1000$ 和 $x_2 \le 1500$。如果我们将第一个约束乘以 12，第二个约束乘以 9，我们得到不等式组

$$12x_1 \le 12,000$$
$$9x_2 \le 13,500.$$

将两个不等式相加得到

$$12x_1 + 9x_2 \le 25,500.$$

注意，左边与目标函数相同。同时，因为我们是通过将对任何可行 $(x_1,x_2)$ 都成立的不等式的非负倍数相加而得到这个不等式的，所以这个不等式也必须对任何可行 $(x_1,x_2)$ 成立。因此，不可能找到一个解使得目标函数值大于 25,500。这给了我们最优值的第一个上限。是否存在能达到这个值的解？你可以验证这是不可能的。

现在，让我们看看其他约束。将铜约束和锗约束相加，我们得到 $4x_1 + 3x_2 \le 6300$，这等价于

$$12x_1 + 9x_2 \le 18,900.$$

同样，左边与目标函数形式相同。同时，右边低于 25,500。因此，我们得到了一个比之前更紧的上界。这解释了为什么之前不可能找到达到该界限的解。

但是，新的界限能否被某个解达到，或者我们能否进一步降低这个上界？后者是正确的——通过取塑料约束的六倍并加上铜约束的 $3/2$ 倍，我们得到

$$12x_1 + 9x_2 \le 17,700.$$

在这种情况下，我们可以找到一个可行解 $x_1,x_2$ 来达到上界规定的值 17,700，即 $(x_1,x_2) = (650,1100)$。同时，因为这是一个上界，我们知道没有可行解能达到更高的目标值。因此，找到的解是最优的，不等式 $12x_1 + 9x_2 \le 17,700$ 作为其最优性的证明。

在上面的例子中，我们隐式地为原始问题（我们将称之为**原始问题**）构建了一个**对偶问题**。正如我们将看到的，对偶问题本身就是一个线性优化问题。

### 2 线性优化

旨在确定目标函数最佳界限的问题。让我们为上述示例正式推导其对偶问题。

### 示例 2.10（制造微芯片——对偶问题）
再次考虑微芯片生产问题：

```
max 12x_1 + 9x_2
s.t. x_1 ≤ 1000
    x_2 ≤ 1500
    x_1 + x_2 ≤ 1750
    4x_1 + 2x_2 ≤ 4800
    x_1, x_2 ≥ 0.
```

如示例 2.9 所示，我们可以通过将约束乘以非负数并相加，使得左侧看起来像目标函数，而右侧是相应的界限，从而为目标函数值构造界限。

令 λ_1, λ_2, λ_3, λ_4 为非负数。我们将这些变量分别乘以原始问题的四个约束，然后将它们逐项相加，得到不等式

```
(λ_1 + λ_3 + 4λ_4)x_1 + (λ_2 + λ_3 + 2λ_4)x_2 ≤ 1000λ_1 + 1500λ_2 + 1750λ_3 + 4800λ_4.
```

显然，如果 λ_1, λ_2, λ_3, λ_4 ≥ 0 满足

```
λ_1 + λ_3 + 4λ_4 ≥ 12,
λ_2 + λ_3 + 2λ_4 ≥ 9,
```

那么成立

```
12x_1 + 9x_2 ≤ (λ_1 + λ_3 + 4λ_4)x_1 + (λ_2 + λ_3 + 2λ_4)x_2 (2.9)
≤ 1000λ_1 + 1500λ_2 + 1750λ_3 + 4800λ_4,
```

其中第一个不等式源于 x_1, x_2 ≥ 0 的事实，而最右侧的表达式成为目标函数最优值的上界。为了使这个上界尽可能紧，我们可以寻找使表达式 1000λ_1 + 1500λ_2 + 1750λ_3 + 4800λ_4 *最小化* 的非负数 λ_1, λ_2, λ_3, λ_4 ≥ 0。通过这样做，我们构建了以下线性优化问题，我们称之为**对偶问题**：

```
min 1000λ_1 + 1500λ_2 + 1750λ_3 + 4800λ_4
s.t. λ_1 + λ_3 + 4λ_4 ≥ 12
    λ_2 + λ_3 + 2λ_4 ≥ 9
    λ_1, λ_2, λ_3, λ_4 ≥ 0.
```

很容易求解并找到最优解 (λ_1, λ_2, λ_3, λ_4) = (0, 0, 6, 1.5)，此时目标函数值为 17,700。根据 (2.9)，这个值是原始问题的（最紧）上界。这里，我们给出此示例的 Pyomo 代码。

```
model = pyo.ConcreteModel("BIM production planning dual problem")

# Decision variables and their domain
model.y1 = pyo.Var(domain=pyo.NonNegativeReals)
model.y2 = pyo.Var(domain=pyo.NonNegativeReals)
model.y3 = pyo.Var(domain=pyo.NonNegativeReals)
model.y4 = pyo.Var(domain=pyo.NonNegativeReals)

# Objective function
model.obj = pyo.Objective(
    sense=pyo.minimize,
    expr=1000 * model.y1 + 1500 * model.y2 + 1750 * model.y3 + 4800 * model.y4,
)

# Constraints
model.x1 = pyo.Constraint(expr=model.y1 + model.y3 + 4 * model.y4 >= 12)
model.x2 = pyo.Constraint(expr=model.y2 + model.y3 + 2 * model.y4 >= 9)

SOLVER.solve(m)
```

在上面的例子中，我们为一个特定的最大化问题构造了对偶，其中所有变量都是非负的，所有约束都是 $\le$ 形式的不等式。
对于标准形式 (2.4) 的一般最小化线性优化问题，过程是类似的，对偶可以表述如下：

| 原始问题： | 对偶问题： |
| :--- | :--- |
| $\min \quad c^\top x \quad (2.10)$ | $\max \quad b^\top \lambda \quad (2.11)$ |
| $\text{s.t.} \quad Ax \ge b$ | $\text{s.t.} \quad A^\top \lambda \le c$ |
| $\quad \quad \quad x \ge 0.$ | $\quad \quad \quad \lambda \ge 0.$ |

对于具有不同约束/变量的一般最小化-最大化问题，我们可以提供以下步骤来构造对偶问题：

1.  重写原始线性优化问题，使得所有包含变量的项位于每个约束的左侧，所有常数位于右侧。
2.  对于每个原始约束 $A_i x \ge b_i$（不包括定义域限制），添加一个对偶变量 $\lambda_i$，并将其在对偶目标函数中的系数设置为约束右侧的常数，即 $b_i$。如果原始问题有 $m$ 个约束（即矩阵 $A$ 是 $m \times n$ 的），那么得到的对偶变量向量 $\lambda$ 是 $m$ 维的。
3.  目标函数在原始和对偶之间从最小化切换到最大化，反之亦然。
4.  根据原始定义域限制和原始约束，分别添加对偶约束和定义域限制，如表 2.2a 和 2.2b 所示。特别地，如果原始问题是 $n$ 维的并且有 $m$ 个原始约束，那么对偶问题将是 $m$ 维的，并且有 $n$ 个对偶约束。

这些程序规则可以通过两种方式推导出来：要么像示例 2.10 那样“手动”使用界限构造对偶问题，要么更简单地使用第 5 章稍后将介绍的拉格朗日松弛技术。

现在让我们使用这些规则推导一个线性优化问题的对偶。考虑一个具有三个变量 $x_1, x_2, x_3$（在左侧）的线性优化问题，它展示了所有类型的约束，并推导其对偶（在右侧）：

```
min $x_1 - 2x_2 + 4x_3$ (2.12) & max $3\lambda_1 - 5\lambda_2 + 7\lambda_3 + 11\lambda_4$ (2.13)
s.t. $-x_1 + 3x_2 = 3$ & s.t. $-\lambda_1 + 2\lambda_2 + \lambda_4 \leq 1$
$2x_1 - x_2 + 3x_3 \geq -5$ & $3\lambda_1 - \lambda_2 + \lambda_4 \geq -2$
$x_3 \leq 7$ & $3\lambda_2 + \lambda_3 - \lambda_4 = 4$
$x_1 + x_2 - x_3 \leq 11$ & $\lambda_1 \in \mathbb{R}$
$x_1 \geq 0$ & $\lambda_2 \geq 0$
$x_2 \leq 0$ & $\lambda_3 \leq 0$
$x_3 \in \mathbb{R}$. & $\lambda_4 \leq 0$.
```

由于原始问题是一个最小化问题，我们需要查看表 2.2a。特别注意，对偶有四个变量（因为原始有四个线性约束）和三个线性约束（因为原始有三个变量）。

最后，我们指出，如果取一个对偶问题，将其视为原始问题，并推导其对偶，那么将重新获得原始的原始问题。

我们现在来到本节的核心部分——所有这些对偶性如何用于为解构建最优性证明？从数学上讲，使最优性证明搜索有效的是原始问题和对偶问题通过称为弱对偶和强对偶的定理相互关联这一事实。第一个定理正式指出，我们可以使用对偶问题来获得原始问题最优值的界限。

#### 2.3 线性对偶

**定理 2.1（弱对偶定理——线性情况）** *对于原始问题的所有可行解 $x$ 和对偶问题的所有可行解 $\lambda$，以下不等式成立：*

$$c^\top x \leq b^\top \lambda.$$

证明非常简单，首先使用对偶问题的不等式约束，然后使用原始问题的不等式约束，得到以下不等式链 $c^\top x \leq \lambda^\top Ax \leq \lambda^\top b = b^\top \lambda$，从而证明了所需的结果。

如前所述，弱对偶可用于证明候选解对 $(x, \lambda)$ 实际上是最优的。假设 $x$ 和 $\lambda$ 分别是原始问题和对偶问题的可行解。那么，如果等式 $c^\top x = b^\top \lambda$ 成立，弱对偶意味着 $x$ 和 $\lambda$ 分别是原始问题和对偶问题的最优解。

如果目标函数可以在不违反约束的情况下无限改进，则称优化问题是**无界**的；如果可行集为空，即没有满足所有约束的可行点，则称其为**不可行**的。使用这些定义，我们可以陈述上述定理的三个直接推论：

1.  如果原始问题是无界的，那么对偶是不可行的；
2.  如果对偶问题是无界的，那么原始问题是不可行的；
3.  如果一个原始解 $x$ 与一个对偶解 $\lambda$ 达到相同的值，即 $c^\top x = b^\top \lambda$，那么它们*都*是最优的。

以下结果表明了**强对偶**成立的条件，即原始问题和对偶问题具有完全相同最优值的条件。

**定理 2.2（强对偶——线性情况）** *如果一个线性优化问题有最优解，那么它的对偶也有最优解，并且各自的最优值相等，即 $c^\top x = b^\top \lambda$。因此，如果原始问题或对偶问题中任何一个是有界且可行的，那么线性优化问题就满足强对偶。*

以几乎不需要任何假设为代价保证强对偶是处理线性问题的巨大优势之一。正如我们将在第 5 章看到的，对于一般的优化问题，我们并不总是拥有这种特权，那里只能“在不添加假设的情况下”证明弱对偶。

强对偶使我们能够推导出原始最优解和对偶最优解之间的一个重要关系，即所谓的**互补松弛**条件。如果原始问题的最优解存在且已知，这些条件可用于确定对偶问题的唯一解。

**命题 2.1（互补松弛——线性情况）** *令 $x$ 为原始问题的可行解，$\lambda$ 为对偶问题的可行解。它们分别是各自问题的最优解，当且仅当*

$$\begin{cases} \lambda^\top (b - Ax) = 0 \\ (A^\top \lambda - c)^\top x = 0. \end{cases}$$

#### 2.4 求解方法

本章最后，我们将从宏观层面介绍用于求解一般线性优化问题的两种基本算法。虽然我们不会深入细节，但理解它们的工作原理有助于理解求解器的输出，我们将在本章最后一部分展示这些输出。

求解线性优化问题最常用的两种方法是**单纯形法**和**内点法**，更多细节请参见 [BJS10]。首先，我们在图 2.5 中以例 2.1 问题的可行集为例，图示说明了它们之间的区别。我们看到，单纯形算法通过依次选择可行集的顶点（且仅选择顶点）来运行。内点法，顾名思义，通过在可行集内部（而非边界上）的点之间移动来探索解空间，最终收敛到与单纯形法相同的最优解。

这两种不同的算法是如何得到相同的最优解的呢？

##### 2.4.1 单纯形法

如图 2.5 所示，单纯形法仅访问可行集的顶点，即满足 $m$ 个线性无关约束（包括 $x$ 的非负性约束）等式成立的点。事实上，可以证明，对于任何线性优化问题，如果存在最优解，那么它一定可以在这些点中找到。

如何仅搜索这些点的列表并高效地完成呢？为了高效地枚举所有可能的此类约束集，我们将线性优化问题重写为以下形式：

$$
\begin{aligned}
\max \quad & \boldsymbol{c}^{\top} \boldsymbol{x} \\
\text { s.t. } \quad & A \boldsymbol{x}+\boldsymbol{x}^{\prime}=\boldsymbol{b} \\
& \boldsymbol{x}, \boldsymbol{x}^{\prime} \geq 0,
\end{aligned}
$$

其中，不等式通过引入一个**松弛变量**向量 $\boldsymbol{x}^{\prime} \in \mathbb{R}^{m}$ 被重写为等式，直观上，这些变量取任何（非负）值，等于原始左右两边之差。通过将 $\boldsymbol{x}$ 和 $\boldsymbol{x}^{\prime}$ 合并为一个向量，该问题等价于：

$$
\begin{aligned}
\max \quad & \left(\boldsymbol{c}^{\prime}\right)^{\top} \boldsymbol{x} \\
\text { s.t. } \quad & A^{\prime} \boldsymbol{x}=\boldsymbol{b} \\
& \boldsymbol{x} \geq 0,
\end{aligned}
$$

其中

$$
\boldsymbol{c}^{\prime}:=\left[\begin{array}{c}\boldsymbol{c} \\ \mathbf{0}\end{array}\right], \quad \boldsymbol{x}:=\left[\begin{array}{l}\boldsymbol{x} \\ \boldsymbol{x}^{\prime}\end{array}\right], \quad \text { and } \quad A^{\prime}:=\left[A \quad I\right],
$$

$I$ 是 $m \times m$ 的单位矩阵。在这种表示法中，一个**顶点**对应一个**基本解**，而基本解对应于从矩阵 $A$ 中选择 $m$ 个线性无关的列，其索引属于集合 $\mathcal{B}$。如果我们记 $\mathcal{N}=\{1, \ldots, n+m\} \backslash \mathcal{B}$，那么与 $\mathcal{B}$ 对应的基本解是通过求解以下线性方程组得到的：

$$
\left\{\begin{array}{l}A_{\mathcal{B}} \boldsymbol{x}_{\mathcal{B}}=\boldsymbol{b} \\ \boldsymbol{x}_{\mathcal{N}}=\mathbf{0} .\end{array}\right.
$$

单纯形法循环遍历不同的基 $\mathcal{B}_{1}, \mathcal{B}_{2}, \ldots$，直到找到最优解。它使用规则来决定哪些列进入基和离开基，使得每一步都能得到一个目标函数值更优的基本解。一个有效的实现会力求最小化求逆矩阵 $B$ 所需的计算量。在最坏的情况下，它可能仍然需要访问可行集的所有点。

单纯形法是为一般线性优化问题开发的第一个算法。虽然在极具挑战性的问题中，该方法可能会遍历可行集的所有顶点，但它在实际问题上表现出色，即使问题规模非常大。

##### 2.4.2 内点法

内点法，顾名思义，通过仅搜索可行集“严格内部”的点来解决线性优化问题。它们迭代地求解辅助优化问题：

$$
\min _{\boldsymbol{x} \in \mathbb{R}^{n}} \boldsymbol{c}^{\top} \boldsymbol{x}+\mu\left(\sum_{i=1}^{m} \log \left(b_{i}-\boldsymbol{a}_{i}^{\top} \boldsymbol{x}\right)+\sum_{j=1}^{n} \log \left(x_{j}\right)\right) . \tag{2.15}
$$

在这个辅助问题中，约束被移入目标函数，作为一个由 $\mu > 0$ 参数化的附加**障碍项**。

为了使障碍项有意义，$x$ 的所有分量都需要为正，并且所有约束都需要被严格满足：$a_i^T x < b_i$。这解释了为什么特定点需要位于可行集内部。此外，参数 $\mu$ 越小，障碍项对目标函数实际值的“重要性”就越低，而原始目标函数的作用就越大。通过这种方式，随着 $\mu$ 递减，障碍项的作用越来越小，同时仍然确保解满足问题约束。这样，随着 $\mu$ 递减，辅助问题的最优解可以逼近原始问题的最优解。

在实际实现中，内点法依次求解一系列问题 (2.15)，其中 $\mu_1 > \mu_2 > \dots > 0$，每一步都使用前一个 $\mu_{k-1}$ 的最优解作为当前 $\mu_k$ 问题的初始点。

内点法虽然看起来比单纯形法更复杂，但可以证明它们能高效地收敛到最优解。从数学上讲，这意味着所需的迭代次数可以被一个多项式上界限定，该多项式的变量是问题规模（变量数和约束数）。

#### 2.5 一个完整示例：BIM 年度生产计划

本示例是例 2.1 中阐述的 BIM 芯片生产问题的延续。回顾一下，BIM 使用四种原材料生产逻辑芯片和存储芯片。BIM 需要根据微芯片的预测需求，仔细管理这些原材料的采购和库存。数据分析得出了表 2.3 所示的月度需求预测。

表 2.3 BIM 芯片的月度需求预测。

| 芯片类型 | 1月 | 2月 | 3月 | 4月 | 5月 | 6月 | 7月 | 8月 | 9月 | 10月 | 11月 | 12月 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 逻辑芯片 | 88 | 125 | 260 | 217 | 238 | 286 | 248 | 238 | 265 | 293 | 259 | 244 |
| 存储芯片 | 47 | 62 | 81 | 65 | 95 | 118 | 86 | 89 | 82 | 82 | 84 | 66 |

表 2.4 存储了年初每种材料的库存量以及年末期望保留的库存量。

表 2.4 BIM 原材料的初始和期末库存水平。

| | 铜 | 硅 | 锗 | 塑料 |
|---|---|---|---|---|
| 初始库存 | 480 | 1000 | 1500 | 1750 |
| 年末最低库存 | 200 | 500 | 500 | 1000 |

每种原材料每月都可以采购，但每种材料类型的单价每月不同，如表 2.5 所述。

库存受每月总容量 9000 单位的限制，无论库存产品的材料类型如何。库存持有成本为每单位每月 $0.05，无论材料类型如何。由于预算限制，BIM 每月在新采购材料上的支出不能超过 5000。

表 2.5 BIM 示例中原材料的月度单价。

| 材料 | 1月 | 2月 | 3月 | 4月 | 5月 | 6月 | 7月 | 8月 | 9月 | 10月 | 11月 | 12月 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 铜 | 1 | 1 | 1 | 2 | 2 | 3 | 3 | 2 | 2 | 1 | 1 | 2 |
| 硅 | 4 | 3 | 3 | 3 | 5 | 5 | 6 | 5 | 4 | 3 | 3 | 5 |
| 锗 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 2 | 3 | 4 | 5 | 6 |
| 塑料 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 |

BIM 的目标是在满足生产所需数量的同时，最小化材料的采购和持有成本。生产是按订单进行的，这意味着不保留芯片库存。让我们基于预测的芯片需求，对材料采购计划进行建模并求解最优方案。

现在让我们构建优化模型。定义原材料集合 $P = \{\text{copper}, \text{silicon}, \text{germanium}, \text{plastic}\}$ 和一年 12 个月的集合 $T$。定义：

- $x_{pt} \ge 0$ 为描述在月份 $t \in T$ 采购的原材料 $p \in P$ 数量的变量；
- $s_{pt} \ge 0$ 为描述在月份 $t \in T$ 结束时库存中剩余的原材料 $p \in P$ 数量的变量。请注意，这些值由 $x$ 变量唯一确定，但我们保留这些额外变量以简化建模。

我们最优采购和生产问题的目标函数是最小化总成本。如果 $\pi_{pt}$ 是产品 $p \in P$ 在月份 $t \in T$ 的单价，$h_{pt}$ 是单位持有成本，我们可以将总成本表示为：

$$
\sum_{p \in P} \sum_{t \in T} \pi_{pt} x_{pt} + \sum_{p \in P} \sum_{t \in T} h_{pt} s_{pt}.
$$

现在让我们关注约束条件。如果 $\beta \ge 0$ 表示月度采购预算，预算约束可以表示为：

$$
\sum_{p \in P} \pi_{pt} x_{pt} \le \beta \quad \forall t \in T.
$$

此外，我们使用以下约束将库存限制在存储容量 $\ell \ge 0$ 以内：

$$
\sum_{p \in P} s_{pt} \le \ell \quad \forall t \in T.
$$

接下来，我们添加另一个约束，通过平衡采购量、前期库存和需求 $\delta_{pt}$ 来固定变量 $s_{pt}$ 的值，其中每月的需求由两种芯片的总需求决定。这里，当 $t$ 是第一个周期（即一月）时，$s_{p,t-1}$ 定义为初始库存：

$$
x_{pt} + s_{p,t-1} = \delta_{pt} + s_{pt}, \quad \forall p \in P, t \in T.
$$

最后，我们通过以下约束来体现 12 月所需的最低库存水平：

$$
s_{p\text{Dec}} \ge \Omega_p, \quad \forall p \in P,
$$

其中 $(\Omega_p)_{p \in P}$ 是期望期末库存的向量。

### 2 线性优化

总体而言，我们得到以下优化问题：

```
min \sum_{p \in P} \sum_{t \in T} \pi_{pt} x_{pt} + \sum_{p \in P} \sum_{t \in T} h_{pt} s_{pt}
\sum_{p \in P} \pi_{pt} x_{pt} \leq \beta, \quad \forall t \in T
\sum_{p \in P} s_{pt} \leq \ell, \quad \forall t \in T
x_{pt} + s_{p,t-1} = \delta_{pt} + s_{pt}, \quad \forall p \in P, t \in T
s_{p\text{Dec}} \geq \Omega_p, \quad \forall p \in P
x_{pt}, s_{pt} \geq 0, \quad \forall p \in P, t \in T.
```

以下是其Pyomo实现：

```
demand_data = """chip,Jan,Feb,Mar,Apr,May,Jun,Jul,Aug,Sep,Oct,Nov,Dec
Logic,88,125,260,217,238,286,248,238,265,293,259,244
Memory,47,62,81,65,95,118,86,89,82,82,84,66"""
demand_chips = pd.read_csv(StringIO(demand_data), index_col="chip")
display(demand_chips)

price_data = """product,Jan,Feb,Mar,Apr,May,Jun,Jul,Aug,Sep,Oct,Nov,Dec
copper,1,1,1,2,2,3,3,2,2,1,1,2
silicon,4,3,3,3,5,5,6,5,4,3,3,5
germanium,5,5,5,3,3,3,3,2,3,4,5,6
plastic,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1"""
price = pd.read_csv(StringIO(price_data), index_col="product")
display(price)

# 定义一个简单的数据框，描述每种微芯片类型的材料使用情况
use = dict()
use["Logic"] = {"silicon": 1, "plastic": 1, "copper": 4}
use["Memory"] = {"germanium": 1, "plastic": 1, "copper": 2}
use = pd.DataFrame.from_dict(use).fillna(0).astype(int)

# 使用矩阵乘法计算每月所需的每种原材料数量
demand = use.dot(demand_chips)

def BIMProductAcquisitionAndInventory(
    demand, acquisition_price, existing, desired, stock_limit, month_budget
):
    m = pyo.ConcreteModel("BIM product acquisition and inventory")
```

## 2.5 一个完整示例

```
periods = demand.columns
products = demand.index
first = periods[0]
prev = {j: i for i, j in zip(periods, periods[1:])}
last = periods[-1]

m.T = pyo.Set(initialize=periods)
m.P = pyo.Set(initialize=products)
m.PT = m.P * m.T  # 为避免内部集合膨胀

m.x = pyo.Var(m.PT, domain=pyo.NonNegativeReals)
m.s = pyo.Var(m.PT, domain=pyo.NonNegativeReals)

@m.Param(m.PT)
def pi(m, p, t):
    return acquisition_price.loc[p][t]

@m.Param(m.PT)
def h(m, p, t):
    return 0.05  # 持有成本

@m.Param(m.PT)
def delta(m, p, t):
    return demand.loc[p, t]

@m.Expression()
def acquisition_cost(m):
    return pyo.quicksum(m.pi[p, t] * m.x[p, t] for p in m.P for t in m.T)

@m.Expression()
def inventory_cost(m):
    return pyo.quicksum(m.h[p, t] * m.s[p, t] for p in m.P for t in m.T)

@m.Objective(sense=pyo.minimize)
def total_cost(m):
    return m.acquisition_cost + m.inventory_cost

@m.Constraint(m.PT)
def balance(m, p, t):
    if t == first:
        return existing[p] + m.x[p, t] == m.delta[p, t] + m.s[p, t]
    return m.x[p, t] + m.s[p, prev[t]] == m.delta[p, t] + m.s[p, t]

@m.Constraint(m.P)
def finish(m, p):
    return m.s[p, last] >= desired[p]

@m.Constraint(m.T)
def inventory(m, t):
    return pyo.quicksum(m.s[p, t] for p in m.P) <= stock_limit

@m.Constraint(m.T)
def budget(m, t):
    return pyo.quicksum(m.pi[p, t] * m.x[p, t] for p in m.P) <= month_budget

return m

budget = 5000
m = BIMProductAcquisitionAndInventory(
    demand,
    price,
    {"silicon": 1000, "germanium": 1500, "plastic": 1750, "copper": 4800},
    {"silicon": 500, "germanium": 500, "plastic": 1000, "copper": 2000},
    9000,
    budget,
)
SOLVER.solve(m)
```

表2.6和表2.7报告了在预算为5000时，材料采购和库存水平的最优解，另见图2.6。

表2.6 全年最优材料采购量。

| 材料 | 1月 | 2月 | 3月 | 4月 | 5月 | 6月 | 7月 | 8月 | 9月 | 10月 | 11月 | 12月 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 硅 | 0 | 0 | 0 | 965 | 0 | 0 | 0 | 0 | 0 | 1078.1 | 217.9 | 0 |
| 塑料 | 0 | 0 | 0 | 0 | 0 | 0 | 266 | 327 | 347 | 375 | 343 | 1310 |
| 铜 | 0 | 0 | 3548 | 0 | 0 | 0 | 0 | 0 | 962 | 1336 | 4312 | 0 |
| 锗 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

表2.7 全年最优库存水平。

| 材料 | 1月 | 2月 | 3月 | 4月 | 5月 | 6月 | 7月 | 8月 | 9月 | 10月 | 11月 | 12月 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 硅 | 912 | 787 | 527 | 1275 | 1037 | 751 | 503 | 265 | 0 | 785.1 | 744 | 500 |
| 塑料 | 1615 | 1428 | 1087 | 805 | 472 | 68 | 0 | 0 | 0 | 0 | 0 | 1000 |
| 铜 | 4354 | 3730 | 6076 | 5078 | 3936 | 2556 | 1392 | 262 | 0 | 0 | 3108 | 2000 |
| 锗 | 1453 | 1391 | 1310 | 1245 | 1150 | 1032 | 946 | 857 | 775 | 693 | 609 | 543 |

![](img/348dec8ddc487993d0c40a0ca5a9ab74_66_0.png)

**图2.6** 全年最优库存水平的可视化。

## 练习

**练习2.1** 由于新机型上市，一家智能手机商店的经理想要清空她的库存：8部手机、4个免提套件和19张预付卡。得益于一项市场研究，她知道可以推出一个包含一部手机和两张预付卡的套餐，该套餐将产生7美元的利润。同样，她可以准备一个包含一部手机、一个免提套件和三张预付卡的礼盒，利润为9美元。她确信在库存允许的范围内，这两种套餐的任何数量都能售出。

(a) 给出一个线性优化模型，以确定经理应准备的每种套餐的数量，从而最大化其净利润。最优解是什么？

(b) 一家超市连锁的销售代表提议购买商店的库存（是产品，而非套餐）。商店经理想知道，为了获得与她自己销售套餐相当的单位利润，她应该为每种产品（手机、免提套件和预付卡）协商的最低单价是多少。

(c) 练习前两部分中的两个模型之间有什么关系？

(d) 如果超市提出以下报价购买全部库存，你会建议商店经理如何应对：

-   65美元
-   62美元
-   60美元？

**练习2.2** Furnco公司使用木材和劳动力制造桌子和椅子。木材成本为每板英尺1美元，共有40,000板英尺可用。制作一张未上漆的桌子或椅子需要2小时劳动力；上漆则分别需要额外的3小时和2小时，共有6000个劳动力小时可用。未上漆/上漆的桌子售价为70美元/140美元，椅子售价为60美元/110美元。建立一个线性优化问题，以最大化制造桌子和椅子的利润。

**练习2.3** BigFarm有两个农场，种植小麦和玉米。由于土壤条件不同，两个农场种植作物的产量和成本存在差异。产量和成本如下所示。每个农场有100英亩可耕地。为了满足需求，必须种植11,000蒲式耳小麦和7000蒲式耳玉米。确定一个种植计划，以最小化满足这些需求的成本。

| | 农场1 | 农场2 |
|---|---|---|
| 玉米产量/英亩（蒲式耳） | 500 | 650 |
| 玉米成本/英亩（美元） | 100 | 120 |
| 小麦产量/英亩（蒲式耳） | 400 | 350 |
| 小麦成本/英亩（美元） | 90 | 80 |

**练习2.4** Gromicho Electronics生产三种产品。每种产品必须在三种类型的机器上各加工一次。当机器使用时，必须由一名工人操作。下表显示了在每台机器上加工每种产品所需的时间（小时）以及每种产品的利润。目前，有五台1型机器、三台2型机器和四台3型机器可用。公司有10名工人可用，必须确定分配多少工人到每台机器。工厂每周开放40小时，每名工人每周工作35小时。建立一个线性优化模型，使Gromicho Electronics能够以最大化每周利润的方式将工人分配到机器。（注意：工人不必将整个工作周都用于操作一台机器。）

| | 产品1 | 产品2 | 产品3 |
|---|---|---|---|
| M1 | 2 | 3 | 4 |
| M2 | 3 | 5 | 6 |
| 机器3 | 4 | 7 | 9 |
| 利润（美元） | 6 | 8 | 10 |

**练习2.5** 你是一名金融分析师，负责优化一个金融资产组合。该组合包括各种股票、债券和其他投资。你的目标是将一定数量的资金分配给组合中的每项资产，以在保持指定风险水平的同时最大化预期回报。该组合包含以下资产：

| 股票 | 平均年回报率（%） | 年标准差（%） |
|---|---|---|
| A | 12 | 18 |
| B | 8 | 15 |
| C | 5 | 6 |

你有1,000,000美元的总投资预算，希望将这些资金分配给各项资产，以在确保组合标准差不超过12%的前提下最大化预期回报。将其表述为一个线性优化问题。你可以假设不同资产的风险是线性组合的。

**练习2.6** 一家公司使用两种类型的机器M1和M2制造两种产品，产品A和产品B。每单位产品A需要在M1上加工2小时，在M2上加工1小时在M2上。产品B的每个单位需要在M1上工作1小时，在M2上工作3小时。公司每天有40小时的M1可用时间和30小时的M2可用时间。产品A的单位利润为100美元，产品B的单位利润为150美元。确定每种产品的生产数量，以在遵守机器时间约束的前提下最大化利润。

**练习 2.7** 考虑一家公司，其项目包含两个可以同时进行的活动。当两个活动都完成时，项目结束。公司旨在尽快完成该项目。

根据当前估计，活动1将在200天内完成，而活动2需要100天。为了加快进程，公司有50万美元的预算用于缩短完成时间。公司估计：

- 每为活动1花费1万美元，其完成时间减少3天；
- 每为活动2花费1万美元，其完成时间减少2天。

什么样的预算分配能使公司尽快完成项目？将此问题表述为一个优化问题。

**练习 2.8** 一名卡车司机必须按顺序将包裹送到1、2、3号房屋。正常行驶时间分别为 $a_1$、$a_2$ 和 $a_3$ 个时间单位，每栋房屋 $i$ 有截止时间 $d_i$。司机可以调整速度，从一栋房屋到下一栋房屋需要 $a_i x_i$ 个时间单位，其中 $x_i \in \mathbb{R}^+$。如果 $x_i > 1$，司机较慢；如果 $0 < x_i < 1$，司机较快，约束条件为 $x_1 + x_2 + x_3 \geq 2.5$ 且 $x_1, x_2, x_3 \geq 0.5$。目标是最小化总交付延迟，定义为在每栋房屋的到达时间与 $d_i$ 之间的正差值。假设司机到达后立即前往下一栋房屋。

(a) 将上述问题表述为一个线性优化模型。
(b) 假设司机可能在第一栋房屋的 $d_1$ 之前到达，以便准时进行第二次交付。调整之前的问题，使得司机不仅在迟到时受到惩罚，而且在过早到达时（按比例）也受到惩罚。

**练习 2.9** 考虑以下问题：

```
min  |x_1| + |x_2|
s.t. 2x_1 + x_2 \geq 3
     x_1 \geq -1
     x_2 \geq 2.
```

(a) 用图形表示并求解。
(b) 将问题重新表述为一个线性优化问题。

**练习 2.10** 考虑以下优化问题：

```
max  (5x_1 + 6x_2) / (2x_2 + 7)
s.t. 2x_1 + 3x_2 \leq 6
     2x_1 + x_2 \leq 3
     x_1, x_2 \geq 0.
```

将其表述为一个线性优化问题并求解。

## 混合整数线性优化

#### 3.1 建模

线性优化问题的一个特定特征是，只要决策变量满足所有约束，它们可以取任何值。然而，在许多情况下，以无法用线性（不）等式约束表达的方式来限制解空间是有意义的。例如，某些数字可能需要是整数，例如分配给任务的人员数量。另一种情况是，某些约束仅在另一个约束成立时才需要成立。例如，发电厂产生的电量只有在发电机开启时才不得低于某个最小阈值。正如我们到目前为止所看到的，这两个例子都不能仅用线性约束来表达。在这些情况下，通常仍然可以将问题表述为线性优化问题，尽管可能需要对某些变量施加一些额外的限制，要求它们仅取整数值。我们将这种某些变量被约束为整数的线性优化问题称为**混合整数线性优化（MILO）**问题。

考虑以下对示例2.1中引入的芯片生产问题的略微修改版本。

> **示例 3.1（制造微芯片——调整材料浪费）** BIM公司意识到，在生产两种微芯片时，总有1%的铜被浪费，更准确地说，是所需量的1%。这意味着生产一个逻辑芯片需要4.04克铜，生产一个内存芯片需要2.02克铜。如果我们重写示例2.1中的线性优化问题，并相应地修改相关约束中的系数，我们得到以下问题：

$$
\begin{aligned}
\max \quad & 12x_1 + 9x_2 \\
\text{s.t.} \quad & x_1 \leq 1000 \quad & (\text{硅}) \\
& x_2 \leq 1500 \quad & (\text{锗}) \\
& x_1 + x_2 \leq 1750 \quad & (\text{塑料}) \\
& 4.04x_1 + 2.02x_2 \leq 4800 \quad & (\text{含废料的铜}) \\
& x_1, x_2 \geq 0.
\end{aligned}
$$

如果我们求解它，会得到一个与原始问题不同的最优解，即 $(x_1, x_2) \approx (626.238, 1123.762)$，最优值约为17,628.713。新的最优解不是整数，但实际上，并没有约束要求 $x_1$ 和 $x_2$ 必须是整数。

从生产的角度来看，我们希望制造整数个微芯片，但不清楚如何实施分数最优解 $(x_1, x_2) \approx (626.238, 1123.762)$。向下取整到 $(x_1, x_2) = (626, 1123)$ 直观上会产生一个可行解，但这可能导致利润损失和/或材料使用效率低下。向上取整到 $(x_1, x_2) = (627, 1124)$ 可能导致不可行解，因为可用材料不足。当然，我们可以手动检查所有潜在的整数解。然而，如果问题结构更复杂或决策变量数量更多，这将变得更加困难，并且可能无法得到真正的最优解。

一个更安全的方法是明确要求两个决策变量为非负整数，从而将原始线性优化问题转化为以下MILO：

$$
\begin{aligned}
\max \quad & 12x_1 + 9x_2 \\
\text{s.t.} \quad & x_1 \leq 1000 \quad & (\text{硅}) \\
& x_2 \leq 1500 \quad & (\text{锗}) \\
& x_1 + x_2 \leq 1750 \quad & (\text{塑料}) \\
& 4.04x_1 + 2.02x_2 \leq 4800 \quad & (\text{含废料的铜}) \\
& x_1, x_2 \in \mathbb{N}_+.
\end{aligned}
$$

这个新MILO问题的最优解是 $(x_1, x_2) = (626, 1124)$，利润为17,628。请注意，对于这个特定问题，上述两种朴素的取整策略都不会产生真正的最优解。获取最优解的Python代码如下。

```python
m = pyo.ConcreteModel("BIM production planning with perturbed coefficients")

m.x1 = pyo.Var(domain=pyo.NonNegativeIntegers)
m.x2 = pyo.Var(domain=pyo.NonNegativeIntegers)

m.profit = pyo.Objective(expr=12 * m.x1 + 9 * m.x2, sense=pyo.maximize)

m.silicon = pyo.Constraint(expr=m.x1 <= 1000)
m.germanium = pyo.Constraint(expr=m.x2 <= 1500)
m.plastic = pyo.Constraint(expr=m.x1 + m.x2 <= 1750)
m.copper = pyo.Constraint(expr=4.04 * m.x1 + 2.02 * m.x2 <= 4800)

SOLVER.solve(m)
```

正如第2章介绍的“普通”线性优化问题一样，使用矩阵和向量来表述MILO问题要简洁得多：

$$
\begin{aligned}
\min \quad & \boldsymbol{c}^\top \boldsymbol{x} \\
\text{s.t.} \quad & \boldsymbol{A} \boldsymbol{x} \geq \boldsymbol{b} \\
& x_i \in \mathbb{Z}, \quad i \in \mathcal{I},
\end{aligned}
$$

其中 $\mathcal{I} \subseteq \{1, \ldots, n\}$ 是标识取整数值变量的索引子集。其余变量被默认为实变量，即对于 $i \notin \mathcal{I}$，$x_i \in \mathbb{R}$。当然，如果要求决策变量为非负，我们可以使用集合 $\mathbb{N}$ 代替 $\mathbb{Z}$。

> **示例 3.2（制造微芯片——矩阵表述）** 为了用矩阵符号表述示例3.1中的问题，我们设

$$
c = \begin{pmatrix} -12 \\ -9 \end{pmatrix}, \quad A = -\begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \\ 4.04 & 2.02 \end{bmatrix}, \quad \text{and} \quad b = -\begin{pmatrix} 1000 \\ 1500 \\ 1750 \\ 4800 \end{pmatrix}.
$$

得到问题：

$$
\begin{aligned}
\min \quad & c^\top x \\
\text{s.t.} \quad & Ax \geq b \\
& x_i \in \mathbb{N}, \quad i \in \mathcal{I} = \{1, 2\}.
\end{aligned}
$$

整数变量的一个特例是**二元变量**，它们只能取 $\mathbb{B} = \{0, 1\}$ 中的值。MILO自然适用于我们需要处理整数的情况，例如调度人员，如下例所示。

> **示例 3.3（员工轮班调度）** 考虑以下受[Loz18]启发的商店周轮班调度模型。

调度问题可以描述如下：一家新店开业，计划每周7天、每天24小时营业。每天有三个8小时的班次。早班从6:00到14:00，晚班从14:00到22:00，夜班从22:00到次日6:00。夜间只有一名工人，白天有两名，但周日每个班次只有一名。每位工人每周工作时间不超过40小时，并且在两个班次之间必须休息12小时。至于每周休息日，休息周日的员工通常也倾向于在周六休息。原则上，有10名员工可用，这显然太多了。需要的工人越少，其他商店可用的资源就越多。

假设我们有 $N$ 名可用员工，该问题要求将这些可用员工分配到一组具有特定人员配备要求的预定班次中。令 $R_{d,s}$ 描述日期-班次对 $(d, s)$ 所需的最少工人数。

每天有三个班次，每周七天。这些观察表明需要三个有序集合：

- W，包含 $N$ 个元素，代表工人。
- D，标记一周中的日期。
- S，标记每天的班次。

## 3.1 公式化

为了提高模型的可读性，添加以下额外集合是方便的：

-   T 是一个有序集合，包含所有（日期，班次）对，描述了一周内所有可用的班次。
-   B 是一个有序集合，包含一周内所有重叠的24小时时段。该集合的元素包含相应时段中的（日期，班次）对。此集合将用于限制每个24小时内，每位员工的分配不超过一次。
-   E 是一个集合，包含所有周末的（日期，班次）对。此集合将用于实现员工在周末排班中的偏好。

回顾一下，我们将使用的集合定义如下：

```
W = {w_1, w_2, ..., w_l} 所有员工的集合
D = {Mon, Tues, ..., Sun} 一周中的天
S = {morning, evening, night} 每天8小时的班次
T = D × S 所有（日期，班次）对的有序集合
B ⊂ T × T × T 所有24个连续时段的区块
E ⊂ T 对应于周末的时段子集。
```

决策变量为

```
a_{w,d,s} = \begin{cases} 1 & \text{如果员工 } w \text{ 被分配到日期、班次对 } (d,s) \in T \ 0 & \text{否则} \end{cases}
e_w = \begin{cases} 1 & \text{如果员工 } w \text{ 被分配到周末日期、班次对 } (d,s) \in E \ 0 & \text{否则} \end{cases}
n_w = \begin{cases} 1 & \text{如果员工 } w \text{ 在本周内需要工作} \ 0 & \text{否则。} \end{cases}
```

特别要注意的是，我们只有二元决策变量。

有了这些变量，目标是最小化满足排班和工作要求所需的员工总数，同时也要尽量满足员工对周末排班分配的偏好。例如，这可以通过最小化满足所有排班要求所需的员工数量与被分配到周末班次的员工数量的加权和来实现。由此得到的目标函数是

```
\min \sum_{w \in W} n_w + \gamma \sum_{w \in W} e_w,
```

其中权重 $\gamma$ 是一个固定的正参数，它决定了这两个指标在理想的排班计划中的相对重要性。

现在让我们使用已创建的变量来公式化约束条件：

-   对于每个（日期，班次）对，我们需要有足够的员工来满足人员配置要求：

```
\sum_{w \in W} a_{w,d,s} \geq R_{d,s}, \quad \forall (d,s) \in T.
```

-   任何员工每周工作时间不得超过40小时，这意味着分配的白班天数乘以8小时不能大于40：
$$8 \sum_{d,s \in T} a_{w,d,s} \leq 40, \quad \forall w \in \mathbf{W}.$$
-   任何员工在每个24小时内不得被分配超过一个班次，为此我们需要遍历所有由三个连续工作班次组成的24小时时段，并确保每位员工的总分配次数小于或等于1：
$$a_{w,d_1,s_1} + a_{w,d_2,s_2} + a_{w,d_3,s_3} \leq 1, \quad \forall w \in \mathbf{W}, \forall ((d_1,s_1),(d_2,s_2),(d_3,s_3)) \in \mathbf{B}.$$
-   变量 $n_w$ 需要正确地等于1，如果给定员工被分配到本周内的任何白班，否则为0。考虑到21是本周白班的总数，我们可以如下实现这种关系：
$$\sum_{d,s \in T} a_{w,d,s} \leq 21 \cdot n_w, \quad \forall w \in \mathbf{W}. \tag{3.1}$$
-   当员工 $w$ 被分配到任何周末白班时，变量 $e_w$ 必须等于1。我们可以在我们问题的背景下，公式化一个约束来正确地强制执行这种关系：
$$\sum_{d,s \in E} a_{w,d,s} \leq 6 \cdot e_w, \quad \forall w \in \mathbf{W}. \tag{3.2}$$

确实，当任何变量 $a_{w,d,s}$ 等于1时，$n_w$ 必须变为1，同时，数字21足够大，使得该约束的右侧不会对分配给员工 $w$ 的总班次数（超出其他约束所做的限制）构成额外限制。同时，由于我们的目标函数是最小化，在最优解中，如果左侧等于0，变量 $n_w$ 将自然变为0，因此该约束正确地强制跟踪了本周内雇佣的员工数量。

确实，如果任何周末白班被分配给员工 $w$，变量 $e_w$ 被强制等于1，并且由于周末有六个白班，如果发生这种情况，该约束不会对分配给 $w$ 的周末班次数（超出其他约束所做的限制）施加额外限制。同时，由于我们的目标是最小化，在最优解中，如果 $w$ 没有任何周末白班，$e_w$ 将变为0。

由此产生的混合整数线性规划问题如下：

```
$$\begin{aligned}
\min \quad & \sum_{w \in \mathbf{W}} n_w + \gamma \sum_{w \in \mathbf{W}} e_w \n\text{s.t.} \quad & \sum_{w \in \mathbf{W}} a_{w,d,s} \geq R_{d,s}, \quad \forall (d,s) \in \mathbf{T} \n& 8 \sum_{d,s \in \mathbf{T}} a_{w,d,s} \leq 40, \quad \forall w \in \mathbf{W}
\end{aligned}$$
```

$$a_{w,d_1,s_1} + a_{w,d_2,s_2} + a_{w,d_3,s_3} \leq 1, \quad \forall w, \forall ((d_1,s_1),(d_2,s_2),(d_3,s_3)) \in \mathbf{B}$$
$$\sum_{d,s \in T} a_{w,d,s} \leq 21 \cdot n_w, \quad \forall w \in \mathbf{W}$$
$$\sum_{d,s \in E} a_{w,d,s} \leq 6 \cdot e_w, \quad \forall w \in \mathbf{W}$$
$$a_{w,d,s} \in \mathbb{B}, \quad \forall d \in D, \forall s \in S, \forall w \in \mathbf{W}$$
$$n_w, e_w \in \mathbb{B}, \quad \forall w \in \mathbf{W}.$$

该模型的Pyomo实现如下：

```
def shift_schedule(N=10, hours=40):
    m = pyo.ConcreteModel("Workforce Shift Scheduling")

    # 可用员工的有序集合
    m.W = pyo.Set(initialize=[f"W{i:02d}" for i in range(1, N + 1)])

    # 天和班次的有序集合
    m.D = pyo.Set(initialize=["Mon", "Tue", "Wed", "Thu", "Fri", "Sat",
                              "Sun"])
    m.S = pyo.Set(initialize=["morning", "evening", "night"])

    # 日期、班次时段的有序集合
    m.T = pyo.Set(initialize=m.D * m.S)

    # 24小时时段区块的有序集合
    m.B = pyo.Set(
        initialize=[
            [m.T.at(i), m.T.at(i + 1), m.T.at(i + 2)] for i in range(1,
                                                                       len(m.T) - 1)
        ]
    )

    # 周末班次的有序集合
    m.E = pyo.Set(initialize=m.T, filter=lambda m, day, shift: day in
                  ["Sat", "Sun"])

    # 员工需求参数
    @m.Param(m.T)
    def R(m, day, shift):
        if shift in ["night"] or day in ["Sun"]:
            return 1
        return 2

    # 每位员工每周最大工作小时数
    m.H = pyo.Param(mutable=True, default=hours)

    # 决策变量：a[员工, 日期, 班次] = 1 表示将员工分配到某个时段
    m.a = pyo.Var(m.W, m.T, domain=pyo.Binary)

    # 决策变量：e[员工] = 1 表示员工被分配到周末班次
    m.e = pyo.Var(m.W, domain=pyo.Binary)

    # 决策变量：n[员工] = 1
    m.n = pyo.Var(m.W, domain=pyo.Binary)

    # 为每个时段分配足够数量的员工
    @m.Constraint(m.T)
    def required_workers(m, day, shift):
        return m.R[day, shift] == sum(m.a[worker, day, shift] for worker in m.W)

    # 员工每周工作时间限制为40小时，假设每班8小时
    @m.Constraint(m.W)
    def forty_hour_limit(m, worker):
        return 8 * sum(m.a[worker, day, shift] for day, shift in m.T) <= m.H

    # 员工在每个24小时区块内最多被分配一个时段
    @m.Constraint(m.W, m.B)
    def required_rest(m, worker, d1, s1, d2, s2, d3, s3):
        return m.a[worker, d1, s1] + m.a[worker, d2, s2] + m.a[worker, d3, s3] <= 1

    # 确定员工是否被分配到任何班次
    @m.Constraint(m.W)
    def is_needed(m, worker):
        return (
            sum(m.a[worker, day, shift] for day, shift in m.T) <= len(m.T) * m.n[worker]
        )

    # 确定员工是否被分配到周末班次
    @m.Constraint(m.W)
    def is_weekend(m, worker):
        return sum(m.a[worker, day, shift] for day, shift in m.E) <= 6 * m.e[worker]

    # 最小化所需员工和所需周末员工的混合目标
    @m.Objective(sense=pyo.minimize)
    def minimize_workers(m):
        return sum(
            i * m.n[worker] + 0.1 * i * m.e[worker] for i, worker in enumerate(m.W)
        )
```

### 3 混合整数线性优化

```python
return m

m = shift_schedule(10, 40)
SOLVER.solve(m)
```

图 3.1 是针对问题的特定实例获得的最优排班计划的可视化表示。虽然有 $N = 10$ 名员工可用，但只需其中七人即可满足给定的人员配置要求和班次。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_76_0.png)

在上一章中，我们声称每个可以表述为线性优化（LO）问题的优化问题都是“容易”求解的。这是否意味着，相比之下，每个混合整数线性优化（MILO）问题都容易求解呢？不一定——由于 MILO 具有显著更强的建模能力，它确实可以用来建模那些本质上“困难”的问题，即那些即使允许使用 MILO 以外的工具，也不存在已知高效求解过程的问题。我们在此说明一个经典问题，即背包问题，它可以用来表示需要最优分配资源的情况，例如在员工排班中。

> **示例 3.4（资源分配——背包问题）** 一位旅行者只能携带一个有重量限制的背包，并且必须用最有价值的物品装满它。给定一个包含 $n$ 个物品的有限集合，其中每个物品 $i$ 具有重量 $w_i$ 和价值 $v_i$，我们希望选择放入背包的物品子集，使得总重量小于或等于给定的限制 $W$，并且总价值尽可能大。它可以表述为一个 MILO 问题，如下所示：

$$
\begin{aligned}
\max \quad & \sum_{i=1}^{n} v_i x_i \\
\text{s.t.} \quad & \sum_{i=1}^{n} w_i x_i \leq W \\
& x_i \in \mathbb{B}, \quad i = 1, \dots, n.
\end{aligned}
$$

**背包问题**是最基本的组合优化问题之一，其变体经常出现在资源分配中，决策者需要在固定的时间/预算约束下选择一组不可分割的任务/资源。例如，该问题的通用版本通常在在线计算集群中求解。已知该问题是 **NP-完全** 的，这意味着普遍认为对于此类问题，不存在一种算法在最坏情况下不需要检查所有 $2^n$ 种解。

从最后一个例子可以清楚地看到，我们渴望将遇到的任何问题都建模为 MILO，有时可能会导致我们表述出一个 NP-完全问题。这是否意味着 MILO 是一种低效的技术？答案是否定的，因为已经为 MILO 开发了强大的求解器，使得高效求解具有数千个整数变量的优化问题成为可能。

为了充分利用 MILO 的威力，我们需要熟悉那些使我们能够使用整数变量和 MILO 约束来建模问题的技术和技巧。与上一章类似，我们首先在 3.2 节介绍新的 MILO 建模机会，然后在 3.3 节介绍关键的求解方法。同时，我们希望读者意识到，在某些情况下，存在其他建模替代方案，它们比通过复杂的技巧“强行”将给定约束转化为 MILO 形式更好。其中一种替代方案称为 **析取规划**，Pyomo 支持该方法。在本章后面，我们将通过具体的合适示例说明如何等效地使用析取规划来替代 MILO 约束。

#### 3.2 建模技术

##### 3.2.1 取一组不连续值的变量

MILO 可用于建模取不连续值的变量。例如，考虑这样一种情况：对于一个决策变量 $x$，我们必须有 $x = 0$ 或 $l \leq x \leq u$。通过引入一个二元变量 $y \in \mathbb{B}$，其解释为

$$
y = \begin{cases} 0, & \text{如果 } x = 0, \\ 1, & \text{如果 } l \leq x \leq u, \end{cases} \quad (3.3)
$$

我们可以使用以下线性约束来建模不连续变量 $x$：

$$
\begin{aligned}
x &\leq u y \\
x &\geq l y \\
y &\in \mathbb{B}.
\end{aligned}
$$

通过这组约束，关系式 (3.3) 得以强制执行。

##### 3.2.2 控制是否满足给定约束的变量

在许多优化问题中，我们希望确保某个约束 $\boldsymbol{a}^\top \boldsymbol{x} \leq b$ *仅* 在特定条件下成立，我们可以用一个是/否决策变量（例如二元变量 $y \in \mathbb{B}$）来捕捉这些条件。所谓的 **大 $M$ 法** 提供了一种构建此类“可选”约束的方法，方法是将原始约束写为

$$\boldsymbol{a}^\top \boldsymbol{x} \leq b + M(1 - y),$$

其中 $M > 0$ 是一个很大的数。在此约束中，如果二元变量 $y$ 取值为 1（对应“是”），则右端项等于 $b$，我们恢复原始约束，此时约束“需要成立”。否则，如果 $y = 0$（对应“否”），则由于 $M(1 - y) = M$ 项，右端项变得非常大，以至于该约束实际上对 $\boldsymbol{x}$ 没有施加任何限制。

$M$ 的值通常可以很容易地猜测或从问题的性质推导出来：它应该足够大以使该技巧生效，即大于所有合理 $\boldsymbol{x}$ 对应的 $\boldsymbol{a}^\top \boldsymbol{x} - b$，但也不应过大，因为这会降低求解器的性能。

在示例 3.3 中，我们已经在两个约束中隐式使用了大 $M$ 法，参见 (3.1) 和 (3.2)，我们为每个约束单独选择了尽可能小的 $M$ 值。我们现在将看到这个技巧应用于几个具体情况。

##### 3.2.3 带有固定分量的成本函数

在生产计划问题中，生产特定产品的成本通常包括一个固定分量（例如，机器设置成本）和一个随生产规模变化的分量。这样的成本函数 $f(x)$，其单位成本为 $c$，固定分量为 $k$，由下式给出

$$f(x) = \begin{cases} 0, & \text{如果 } x = 0 \\ k + cx, & \text{如果 } x > 0 \end{cases}$$

可以通过添加一个二元变量 $y \in \mathbb{B}$ 来建模，如下所示：

$$\begin{aligned} f(x, y) &= ky + cx \\ x &\leq My \\ y &\in \mathbb{B}, \end{aligned}$$

其中 $M > 0$ 是一个大的正常数，应该是 $x$ 的一个上界。

##### 3.2.4 或-或约束

或-或约束要求以下约束中至少有一个成立：

$$\boldsymbol{a}_1^\top \boldsymbol{x} \leq b_1 \quad \text{或} \quad \boldsymbol{a}_2^\top \boldsymbol{x} \leq b_2.$$

在这种情况下，我们也可以使用大 $M$ 法。添加一个新的二元变量 $y \in \mathbb{B}$ 和两个大的正常数 $M_1, M_2 > 0$，等效的线性约束为

$$\begin{aligned} \boldsymbol{a}_1^\top \boldsymbol{x} &\leq b_1 + M_1 y \\ \boldsymbol{a}_2^\top \boldsymbol{x} &\leq b_2 + M_2 (1 - y) \\ y &\in \mathbb{B}. \end{aligned}$$

##### 3.2.5 如果-那么约束

如果-那么条件要求如果一个条件，比如

$$A: \quad \boldsymbol{a}_1^\top \boldsymbol{x} \leq b_1,$$

必须成立，那么*另一个*条件，比如

$$B: \quad \boldsymbol{a}_2^\top \boldsymbol{x} \leq b_2$$

也必须成立。线性约束之间的这种关系仍然可以如下编码为 MILO。

核心思想是认识到蕴含 $A \Rightarrow B$ 在逻辑上等价于 $\overline{A} \vee B$。利用这一事实，如果-那么条件可以等效地重写为以下或-或约束：

$$\boldsymbol{a}_1^\top \boldsymbol{x} > b_1 \quad \text{或} \quad \boldsymbol{a}_2^\top \boldsymbol{x} \leq b_2.$$

反过来，引入两个大常数 $M_1, M_2 > 0$ 和一个二元变量 $y$，这个或-或约束等价于

$$\begin{aligned} \boldsymbol{a}_1^\top \boldsymbol{x} &> b_1 - M_1 y \\ \boldsymbol{a}_2^\top \boldsymbol{x} &\leq b_2 + M_2 (1 - y) \\ y &\in \mathbb{B}. \end{aligned}$$

重要的是要小心，因为在 MILO 中，严格不等式形式 $\boldsymbol{a}_1^\top \boldsymbol{x} > b_1 - M_1 y$ 无法直接强制执行，总是实现为弱不等式 $\boldsymbol{a}_1^\top \boldsymbol{x} \geq b_1 - M_1 y$，这在大多数情况下是没问题的。

> **示例 3.5（机器调度问题中的逻辑约束）** 在机器调度问题中，例如后面示例 3.8 中介绍的问题，通常存在以下形式的逻辑约束：如果任务 $A$ 在任务 $B$ 之前开始，那么任务 $C$ 也必须在任务 $B$ 之前开始。这种情况可能出现在，例如，两组任务需要不同的机器设置，而没有人愿意频繁更改设置时。这可以使用如果-那么约束来表达
$$\text{finish}_A \leq \text{start}_B \quad \Rightarrow \quad \text{finish}_C \leq \text{start}_B,$$
它可以重新表述为 MILO 约束
$$\begin{aligned} \text{finish}_A &> \text{start}_B - M_1 y \\ \text{finish}_C &\leq \text{start}_B + M_2 (1 - y). \end{aligned}$$

在下一个示例中，我们说明了在优化问题中如何运用“如果-那么”逻辑，该问题旨在为电动汽车确定最有效的充电策略。

## 示例 3.6（电动汽车充电策略）

给定当前位置 $x$、电池电量 $c$ 和规划时长 $D$，驾驶员需要提前规划何时休息以及何时为电动汽车充电。数据提供了每个充电站的位置和可用充电速率。到充电站的距离是相对于任意位置测量的。目标是在满足以下约束的前提下，以尽可能短的时间从位置 $x$ 行驶到位置 $x + D$：

- 最大电量为 $c^{\text{max}} = 150$ kW。
- 为应对不可预见的事件，电量状态不应低于电池最大容量的 20%，因此 $c^{\text{min}} = 30$ kW。
- 为舒适起见，两次停靠之间的间隔不应超过 $r^{\text{max}} = 3$ 小时，且休息站停留时间至少为 $t_{\text{rest}} = 20$ 分钟。
- 任何停靠都包含 $t_{\text{lost}} = 10$ 分钟的“损失时间”。

我们做了一些简化假设，这些假设可以在后续放宽：

- 行驶以恒定速度 $v = 100$ 公里/小时和恒定放电率 $R = 0.24$ kW/公里进行。
- 电池以充电站确定的恒定速率充电。
- 仅考虑在充电站停靠，并且总是在休息时充电。

问题陈述确定了四个状态变量：

- $c$ 当前电池电量；
- $r$ 自上次休息以来经过的时间；
- $t$ 自行程开始以来经过的时间；
- $x$ 当前位置。

充电站位于位置 $d_i$（$i \in I$），其单位时间充电速率为 $C_i$。到达充电站 $i$ 的时间由下式给出：

$$c_i^{\text{arr}} = c_{i-1}^{\text{dep}} - R(d_i - d_{i-1})$$
$$r_i^{\text{arr}} = r_{i-1}^{\text{dep}} + \frac{d_i - d_{i-1}}{v}$$
$$t_i^{\text{arr}} = t_{i-1}^{\text{dep}} + \frac{d_i - d_{i-1}}{v},$$

其中符号 $t_{i-1}^{\text{dep}}$ 指的是从前一个位置出发的时间。在每个充电位置，都需要决定是否停靠、休息和充电。如果决定停靠，则有：

$$c_i^{\text{dep}} \leq c^{\text{max}}$$
$$r_i^{\text{dep}} = 0$$
$$t_i^{\text{dep}} \geq t_i^{\text{arr}} + t_{\text{lost}} + \frac{c_i^{\text{dep}} - c_i^{\text{arr}}}{C_i}$$
$$t_i^{\text{dep}} \geq t_i^{\text{arr}} + t_{\text{rest}},$$

这考虑了电池电量、损失时间和电池充电所需时间，并允许最短休息时间。另一方面，如果决定跳过充电和休息机会，则有：

$$c_i^{\text{dep}} = c_i^{\text{arr}}$$
$$r_i^{\text{dep}} = r_i^{\text{arr}}$$
$$t_i^{\text{dep}} = t_i^{\text{arr}}.$$

后两组约束具有“异或”关系。也就是说，两组约束中只有一组成立，但不能同时成立。

$$\begin{aligned}
\min \quad & t_{n+1}^{\text{arr}} \\
\text{s.t.} \quad & r_i^{\text{arr}} \leq r^{\text{max}}, \quad \forall i \in I \\
& c_i^{\text{arr}} \geq c^{\text{min}}, \quad \forall i \in I \\
& c_i^{\text{arr}} = c_{i-1}^{\text{dep}} - R(d_i - d_{i-1}), \quad \forall i \in I \\
& r_i^{\text{arr}} = r_{i-1}^{\text{dep}} + \frac{d_i - d_{i-1}}{v}, \quad \forall i \in I \\
& t_i^{\text{arr}} = t_{i-1}^{\text{dep}} + \frac{d_i - d_{i-1}}{v}, \quad \forall i \in I \\
& \left[ \begin{array}{l}
c_i^{\text{dep}} \leq c^{\text{max}} \\
r_i^{\text{dep}} = 0 \\
t_i^{\text{dep}} \geq t_i^{\text{arr}} + t_{\text{lost}} + \frac{c_i^{\text{dep}} - c_i^{\text{arr}}}{C_i} \\
t_i^{\text{dep}} \geq t_i^{\text{arr}} + t_{\text{rest}}
\end{array} \right] \vee \left[ \begin{array}{l}
c_i^{\text{dep}} = c_i^{\text{arr}} \\
r_i^{\text{dep}} = r_i^{\text{arr}} \\
t_i^{\text{dep}} = t_i^{\text{arr}}
\end{array} \right], \quad \forall i \in I \\
& c_i^{\text{dep}}, c_i^{\text{arr}}, r_i^{\text{dep}}, r_i^{\text{arr}}, t_i^{\text{dep}}, t_i^{\text{arr}} \geq 0, \quad \forall i \in I.
\end{aligned}$$

该模型的 Pyomo 实现如下：

```python
n_charging_stations = 20

# randomly distribute charging stations along a fixed route
np.random.seed(2023)
d = np.round(np.cumsum(np.random.triangular(20, 150, 223,
    n_charging_stations)), 1)

# randomly assign changing rates to the charging stations
c = np.random.choice([50, 100, 150, 250], n_charging_stations, p=[0.2, 0.4,
    0.3, 0.1])

# assign names to the charging stations
s = [f"S{i:02d}" for i in range(n_charging_stations)]

stations = pd.DataFrame([s, d, c]).T
stations.columns = ["name", "location", "kw"]

x = 0  # current location (km)
D = 2000  # planning horizon
c_max = 150  # max charge limits (kWh)
c_min = 0.2 * c_max  # min charge limits (kWh)
c = c_max  # battery level at x=0
v = 100.0  # velocity km/hr
R = 0.24  # discharge rate kWh/km
t_lost = 10 / 60  # lost time
t_rest = 20 / 60  # min stop time
r_max = 3  # max time between stops

def ev_plan(stations, x, D):
    m.D = D
    # find stations between x and x + D
    on_route = stations[(stations["location"] >= x) & (stations["location"] <= x + m.D)]

    m = pyo.ConcreteModel("Recharging EV strategy")

    m.n = pyo.Param(default=len(on_route))

    # locations and road segments between location x and x + D
    m.STATIONS = pyo.RangeSet(1, m.n)
    m.LOCATIONS = pyo.RangeSet(0, m.n + 1)
    m.SEGMENTS = pyo.RangeSet(1, m.n + 1)

    # distance traveled
    m.x = pyo.Var(m.LOCATIONS, domain=pyo.NonNegativeReals, bounds=(0, 10000))

    # arrival and departure charge at each charging station
    m.c_arr = pyo.Var(m.LOCATIONS, domain=pyo.NonNegativeReals, bounds=(c_min, c_max))
    m.c_dep = pyo.Var(m.LOCATIONS, domain=pyo.NonNegativeReals, bounds=(c_min, c_max))

    # arrival and departure times from each charging station
    m.t_arr = pyo.Var(m.LOCATIONS, domain=pyo.NonNegativeReals, bounds=(0, 100))
    m.t_dep = pyo.Var(m.LOCATIONS, domain=pyo.NonNegativeReals, bounds=(0, 100))

    # arrival and departure rest from each charging station
    m.r_arr = pyo.Var(m.LOCATIONS, domain=pyo.NonNegativeReals, bounds=(0, r_max))
    m.r_dep = pyo.Var(m.LOCATIONS, domain=pyo.NonNegativeReals, bounds=(0, r_max))

    # initial conditions
    m.x[0].fix(x)
    m.t_dep[0].fix(0.0)
    m.r_dep[0].fix(0.0)
    m.c_dep[0].fix(c)

    @m.Param(m.STATIONS)
    def C(m, i):
        return on_route.loc[i - 1, "kW"]

    @m.Param(m.LOCATIONS)
    def location(m, i):
        if i == 0:
            return x
        elif i == m.n + 1:
            return x + m.D
        else:
            return on_route.loc[i - 1, "location"]

    @m.Param(m.SEGMENTS)
    def dist(m, i):
        return m.location[i] - m.location[i - 1]

    @m.Objective(sense=pyo.minimize)
    def min_time(m):
        return m.t_arr[m.n + 1]

    @m.Constraint(m.SEGMENTS)
    def drive_time(m, i):
        return m.t_arr[i] == m.t_dep[i - 1] + m.dist[i] / v

    @m.Constraint(m.SEGMENTS)
    def rest_time(m, i):
        return m.r_arr[i] == m.r_dep[i - 1] + m.dist[i] / v

    @m.Constraint(m.SEGMENTS)
    def drive_distance(m, i):
        return m.x[i] == m.x[i - 1] + m.dist[i]

    @m.Constraint(m.SEGMENTS)
    def discharge(m, i):
        return m.c_arr[i] == m.c_dep[i - 1] - R * m.dist[i]

    @m.Disjunction(m.STATIONS, xor=True)
    def recharge(m, i):
        # list of constraints that apply if there is no stop at station i
        disjunct_1 = [
            m.c_dep[i] == m.c_arr[i],
            m.t_dep[i] == m.t_arr[i],
            m.r_dep[i] == m.r_arr[i],
        ]

        # list of constraints that apply if there is a stop at station i
        disjunct_2 = [
            m.t_dep[i] == t_lost + m.t_arr[i] + (m.c_dep[i] - m.c_arr[i]) / m.C[i],
            m.c_dep[i] >= m.c_arr[i] + t_rest,
            m.r_dep[i] == 0,
        ]

        # return a list disjuncts
        return [disjunct_1, disjunct_2]

    return m

m = ev_plan(stations, 0, 2000)
pyo.TransformationFactory("gdp.bigm").apply_to(m)
SOLVER.solve(m)
```

图 3.2(a) 总结了上述特定实例中充电站的位置和充电容量。最优充电策略报告在表 3.1 中，并在图 3.2(b) 中可视化。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_84_0.png)

### 3 混合整数线性优化

表 3.1 最优电动汽车充电策略详情。

| | 位置 | $t^{\text{arr}}$ | $t^{\text{dep}}$ | $c^{\text{arr}}$ | $c^{\text{dep}}$ | $t^{\text{stop}}$ |
|---|---|---|---|---|---|---|
| 0 | 0.00 | - | 0.00 | - | 150.00 | - |
| 1 | 112.20 | 1.12 | 1.12 | 123.07 | 123.07 | 0.00 |
| 2 | 294.90 | 2.95 | 3.16 | 79.22 | 83.38 | 0.21 |
| 3 | 439.50 | 4.60 | 4.60 | 48.67 | 48.67 | 0.00 |
| 4 | 517.30 | 5.38 | 6.16 | 30.00 | 91.51 | 0.78 |
| 5 | 598.30 | 6.97 | 6.97 | 72.07 | 72.07 | 0.00 |
| 6 | 729.50 | 8.28 | 8.28 | 40.58 | 40.58 | 0.00 |
| 7 | 773.60 | 8.73 | 9.61 | 30.00 | 101.30 | 0.88 |
| 8 | 933.00 | 11.20 | 11.20 | 63.05 | 63.05 | 0.00 |
| 9 | 1070.70 | 12.58 | 13.08 | 30.00 | 63.58 | 0.50 |
| 10 | 1210.60 | 14.48 | 15.12 | 30.00 | 150.00 | 0.65 |
| 11 | 1340.30 | 16.42 | 16.42 | 118.87 | 118.87 | 0.00 |
| 12 | 1475.40 | 17.77 | 17.94 | 86.45 | 86.78 | 0.17 |
| 13 | 1597.40 | 19.16 | 19.16 | 57.50 | 57.50 | 0.00 |
| 14 | 1680.50 | 19.99 | 20.43 | 37.56 | 78.72 | 0.44 |
| 15 | 1798.10 | 21.61 | 21.61 | 50.50 | 50.50 | 0.00 |
| 16 | 1883.50 | 22.46 | 22.74 | 30.00 | 57.96 | 0.28 |
| 17 | 1998.00 | 23.89 | 23.89 | 30.48 | 30.48 | 0.00 |
| 18 | 2000.00 | 23.91 | - | 30.00 | - | - |

##### 3.2.6 变量的乘积

如果优化问题包含两个变量的乘积，在少数特殊情况下，仍然可以通过增加一个新变量和一组额外的约束来“线性化”它。

两个二元变量 $x_1, x_2 \in \mathbb{B}$ 的乘积 $x_1x_2$ 可以用一个新变量 $y$ 和以下附加约束来替代：

$$y \leq x_1$$
$$y \leq x_2$$
$$y \geq x_1 + x_2 - 1$$
$$y \in \mathbb{B}.$$

类似地，对于 $x_1 \in \mathbb{B}$ 且 $0 \leq l \leq x_2 \leq u$ 的乘积 $x_1x_2$，可以用一个新变量 $y$ 和以下附加约束来替代：

$$y \leq u x_1$$
$$y \geq l x_1$$
$$y \leq x_2 - l(1 - x_1)$$
$$y \geq x_2 - u(1 - x_1)$$
$$y \in \mathbb{R}$$
$$x_1 \in \mathbb{B}$$
$$x_2 \geq 0.$$

##### 3.2.7 析取建模

在看过几个将逻辑关系转化为混合整数线性约束的例子后，现在应该清楚，尽管它们很有用，但有些牵强。确实，(i) 它们需要确定常数 $M$ 的值，并且 (ii) 从最终的问题表述中可能无法立即识别出它们对应的是“或”约束还是“如果-那么”约束。

以这种方式表述约束的优点是其通用性，因为可以使用各种通用的混合整数线性求解器。然而，有时在建模时“记住”逻辑结构可能是有益的。这是析取规划的核心思想，它是一类包含析取（“或”）约束的优化问题。

使用析取规划表述的好处在于它能够保留并利用当前问题的内在逻辑框架，从而降低其组合复杂性。这一优势通过后续的例子可以最有效地阐明。

**示例 3.7（多产品工厂优化）** 一个小型生产设施生产两种产品，$X$ 和 $Y$。在当前技术 $\alpha$ 下，该设施受以下条件和约束：

- 产品 $X$ 需要 1 小时的 A 类人工，2 小时的 B 类人工，以及 $100 的原材料。产品 $X$ 的售价为每单位 $27。每日需求量限制为 40 单位。
- 产品 $Y$ 需要 1 小时的 A 类人工，1 小时的 B 类人工，以及 $90 的原材料。产品 $Y$ 的售价为每单位 $210，需求量无限。
- 每天有 50 小时的 A 类人工可用，成本为 $50/小时。
- 每天有 100 小时的 B 类人工可用，成本为 $40/小时。

根据现有数据，我们推断 $X$ 和 $Y$ 的单位净利润分别为 $40 和 $30。

考虑以下生产问题：

```
max 40x + 30y
s.t. x <= 40 (demand)
    x + y <= 80 (labor A)
    2x + y <= 100 (labor B)
    x, y >= 0,
```

及其 Pyomo 实现：

```
m = pyo.ConcreteModel("Multi-Product Factory")

m.production_x = pyo.Var(domain=pyo.NonNegativeReals)
m.production_y = pyo.Var(domain=pyo.NonNegativeReals)

@m.Objective(sense=pyo.maximize)
def maximize_profit(m):
    return 40 * m.production_x + 30 * m.production_y

@m.Constraint()
def demand(m):
    return m.production_x <= 40

@m.Constraint()
def laborA(m):
    return m.production_x + m.production_y <= 80

@m.Constraint()
def laborB(m):
    return 2 * m.production_x + m.production_y <= 100

SOLVER.solve(m)
```

最优解为 $(x,y) = (20,60)$，利润为 $2600。

B 类人工对于生产产品 $X$ 来说成本相对较高。假设开发了一种新技术 $\beta$，有可能通过将完成产品 $X$ 所需的时间减少到 1.5 小时来降低成本，但需要技能更高的劳动力，单位成本为每小时 $60。

使用技术 $\alpha$ 时，产品 $X$ 的单位净利润为 $270 - 100 - 50 - 2 \cdot 40 = \$40$，而使用技术 $\beta$ 时为 $270 - 100 - 50 - 1.5 \cdot 40 = \$60$。

我们需要评估新技术是否有益，即采用它是否会导致更高的利润。这里的决策是使用技术 $\alpha$ 还是 $\beta$。

在这种情况下，目标函数和 B 类人工约束都存在“或”结构：

$$p = 40x + 30y, \quad 2x + y \le 100 \quad \text{或} \quad p = 60x + 30y, \quad 1.5x + y \le 100.$$
$$\underbrace{\qquad\qquad\qquad\qquad\qquad\qquad}_{\alpha \text{ 技术}} \qquad\qquad \underbrace{\qquad\qquad\qquad\qquad\qquad\qquad}_{\beta \text{ 技术}}$$

有几种常用的技术可以将析取嵌入混合整数线性优化问题。

第一种方法使用“大-$M$”技术，引入一个二元决策变量 $z$，与选择技术 $\alpha$（$z = 0$）或技术 $\beta$（$z = 1$）相关联。使用混合整数线性规划，我们可以将此问题表述如下：

$$\begin{aligned}
\max \quad & p \\
\text{s.t.} \quad & x \le 40 \tag{需求} \\
& x + y \le 80 \tag{A 类人工} \\
& p \le 40x + 30y + Mz \tag{技术 $\alpha$ 下的利润} \\
& p \leq 60x + 30y + M(1 - z) \tag{技术 $\beta$ 下的利润} \\
& 2x + y \leq 100 + Mz \tag{技术 $\alpha$ 下的 B 类人工} \\
& 1.5x + y \leq 100 + M(1 - z) \tag{技术 $\beta$ 下的 B 类人工} \\
& x, y \geq 0 \\
& z \in \mathbb{B} \\
& p \in \mathbb{R},
\end{aligned}$$

其中变量 $z \in \mathbb{B}$ 分别“激活”与旧技术或新技术相关的约束，$M$ 是一个足够大的常数。其 Pyomo 实现如下：

```
m = pyo.ConcreteModel("Multi-Product Factory - MILO formulation")

m.profit = pyo.Var(domain=pyo.NonNegativeReals)
m.production_x = pyo.Var(domain=pyo.NonNegativeReals)
m.production_y = pyo.Var(domain=pyo.NonNegativeReals)

m.z = pyo.Var(domain=pyo.Binary)
M = 10000

@m.Objective(sense=pyo.maximize)
def maximize_profit(m):
    return m.profit

@m.Constraint()
def profit_constr_1(m):
    return m.profit <= 40 * m.production_x + 30 * m.production_y + M * m.z

@m.Constraint()
def profit_constr_2(m):
    return m.profit <= 60 * m.production_x + 30 * m.production_y + M * (1 - m.z)

@m.Constraint()
def demand(m):
    return m.production_x <= 40

@m.Constraint()
def laborA(m):
    return m.production_x + m.production_y <= 80

@m.Constraint()
def laborB_1(m):
    return 2 * m.production_x + m.production_y <= 100 + M * m.z

@m.Constraint()
def laborB_2(m):
    return 1.5 * m.production_x + m.production_y <= 100 + M * (1 - m.z)

SOLVER.solve(m)
```

或者，我们可以使用析取来表述问题，保留其逻辑结构，如下所示：

max $p$
s.t. $x \le 40$ (需求)
$x + y \le 80$ (A 类人工)
$\begin{bmatrix} p = 40x + 30y \\ 2x + y \le 100 \end{bmatrix} \vee \begin{bmatrix} p = 60x + 30y \\ 1.5x + y \le 100 \end{bmatrix}$
$x, y \ge 0$.

这种表述方式，如果软件能够处理，其好处在于求解器可以根据给定的析取，智能地将问题的解划分为各种子情况。Pyomo 原生支持析取，如下实现所示。

```
m = pyo.ConcreteModel("Multi-Product Factory - Disjunctive Programming")

m.profit = pyo.Var(bounds=(-1000, 10000))
m.x = pyo.Var(domain=pyo.NonNegativeReals, bounds=(0, 1000))
m.y = pyo.Var(domain=pyo.NonNegativeReals, bounds=(0, 1000))

@m.Objective(sense=pyo.maximize)
def maximize_profit(m):
    return m.profit

@m.Constraint()
def demand(m):
    return m.x <= 40

@m.Constraint()
def laborA(m):
    return m.x + m.y <= 80
```

### 3 混合整数线性优化

# 使用 Pyomo 的 Disjunction 组件定义析取式
# 'xor=True' 表示析取项中只有一个必须为真
@m.Disjunction(xor=True)
def technologies(m):
    # 该函数返回一个包含两个析取项的列表
    # 每个析取项包含一个利润和一个约束
    return [
        [m.profit == 40 * m.x + 30 * m.y, 2 * m.x + m.y <= 100],
        [m.profit == 60 * m.x + 30 * m.y, 1.5 * m.x + m.y <= 100],
    ]

# 使用大M法将广义析取规划（GDP）模型转化为混合整数线性优化问题并求解
pyo.TransformationFactory("gdp.bigm").apply_to(m)
SOLVER.solve(m)

新的最优解为 $(x,y) = (40,40)$，对应的利润为 $3600。

当存在多个相互关联的逻辑约束时，即存在许多相互作用/可能限制其他逻辑约束选项的逻辑约束时，析取规划尤其强大。以下示例很好地说明了这一点。

**示例 3.8（机器调度）** 考虑在单台机器上调度一组作业的问题，已知每个作业的释放时间、持续时间和截止时间。我们的目标是找到机器上作业的顺序，以满足截止日期。如果不存在这样的调度，则目标是找到“最不差”的调度，以最小化指定的性能指标。问题数据汇总在表 3.2 中，取自 [GPS02, 第 5 章]。

表 3.2 所有作业的时间约束汇总。

| $j$ | release$_j$ | duration$_j$ | due$_j$ |
| :--- | :--- | :--- | :--- |
| A | 2 | 5 | 10 |
| B | 5 | 6 | 21 |
| C | 4 | 8 | 15 |
| D | 0 | 4 | 10 |
| E | 0 | 2 | 5 |
| F | 8 | 3 | 15 |
| G | 9 | 2 | 22 |

对于在单台机器上调度作业，存在许多众所周知的经验规则，例如先进先出（FIFO）和最早截止日期（EDD）。图 3.3 显示了使用甘特图实现 FIFO 规则得到的调度。每个作业应完成的时间窗口以灰色显示，而作业的实际调度为绿色或红色，具体取决于它是否在该窗口内。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_91_0.png)

**图 3.3** 使用 FIFO 策略为表 3.2 中描述的实例获得的调度。产生的总逾期时间为 31。

遵循特定规则并不能保证获得最优调度。这促使我们制定一个适当的优化问题。让我们为每个作业 $j$ 引入以下三个决策变量，其中最关键的是作业开始处理的时间：

- $\text{start}_j \ge 0$ 是作业 $j$ 开始的时间；
- $\text{finish}_j \ge 0$ 是作业 $j$ 完成的时间；
- $\text{past}_j \ge 0$ 是作业 $j$ 逾期的时间。

根据应用和情况，目标函数可以有多种不同的选择。最小化逾期作业的数量、最小化最大逾期时间或总逾期时间都是合适的目标。我们这里选择最小化总逾期时间，即，

$$\min \sum_j \text{past}_j.$$

约束描述了决策变量之间的关系。例如，作业在释放处理之前不能开始：

$$\text{start}_j \ge \text{release}_j.$$

一旦开始，处理将持续到作业完成。完成时间与截止时间进行比较，结果存储在决策变量 $\text{past}_j$ 中。这些决策变量用于处理可能无法在截止时间前完成所有作业的情况：

$$\begin{aligned}
\text{finish}_j &= \text{start}_j + \text{duration}_j \\
\text{past}_j &\ge \text{finish}_j - \text{due}_j \\
\text{past}_j &\ge 0.
\end{aligned}$$

最后一组约束要求没有一对作业同时在同一台机器上运行。为此，我们考虑每一对唯一的 $(i, j)$，其中施加约束 $i < j$ 以避免重复考虑同一对。然后对于任何唯一的一对 $i$ 和 $j$，要么 $i$ 在 $j$ 开始之前完成，要么 $j$ 在 $i$ 开始之前完成。这表示为析取式族：

$[\text{finish}_i \le \text{start}_j] \lor [\text{finish}_j \le \text{start}_i], \quad \forall i < j.$

此类约束可以使用额外的二进制变量 $z_{ij} \in \mathbb{B}$ 来强制执行，如下所示：

$\text{finish}_i \le \text{start}_j + M z_{ij}$
$\text{finish}_j \le \text{start}_i + M(1 - z_{ij}).$

然而，所有这些析取式都高度相关，因为如果我们有

$\text{finish}_i \le \text{start}_j, \quad \text{finish}_j \le \text{start}_k,$

那么自动地我们也必须有

$\text{finish}_i \le \text{start}_k,$

析取规划能够非常有效地利用这一点，而标准的混合整数线性优化重构则忽略了这种结构。

析取规划版本的模型可以实现如下：

```python
# 问题数据作为作业的嵌套 Python 字典。
# 每个作业由一个键标记，并关联一个字典，包含：
# - 作业被释放到机器处理的时间，
# - 作业的预期持续时间，以及
# - 截止日期。

jobs = pd.DataFrame(
    {
        "A": {"release": 2, "duration": 5, "due": 10},
        "B": {"release": 5, "duration": 6, "due": 21},
        "C": {"release": 4, "duration": 8, "due": 15},
        "D": {"release": 0, "duration": 4, "due": 10},
        "E": {"release": 0, "duration": 2, "due": 5},
        "F": {"release": 8, "duration": 3, "due": 15},
        "G": {"release": 9, "duration": 2, "due": 22},
    }
).T

def machine_schedule(jobs):
    m = pyo.ConcreteModel("Job machine scheduling")

    # 使用数据框索引创建作业集，以及
    # 不同作业的有序对 (i,j) 集合，其中 i < j
    m.JOBS = pyo.Set(initialize=jobs.index)
    m.PAIRS = pyo.Set(initialize=m.JOBS * m.JOBS, filter=lambda m, i, j: i < j)

    # 我们将时间范围的上限设置为 100
    m.maxtime = pyo.Param(initialize=100)
    m.start = pyo.Var(m.JOBS, domain=pyo.NonNegativeReals, bounds=(0, m.maxtime))
    m.finish = pyo.Var(m.JOBS, domain=pyo.NonNegativeReals, bounds=(0, m.maxtime))
    m.past = pyo.Var(m.JOBS, domain=pyo.NonNegativeReals, bounds=(0, m.maxtime))

    @m.Constraint(m.JOBS)
    def job_release(m, job):
        return m.start[job] >= jobs.loc[job, "release"]

    @m.Constraint(m.JOBS)
    def job_duration(m, job):
        return m.finish[job] == m.start[job] + jobs.loc[job, "duration"]

    @m.Constraint(m.JOBS)
    def past_due_constraint(m, job):
        return m.past[job] >= m.finish[job] - jobs.loc[job, "due"]

    @m.Disjunction(m.PAIRS, xor=True)
    def machine_deconflict(m, job_a, job_b):
        return [m.finish[job_a] <= m.start[job_b], m.finish[job_b] <= m.start[job_a]]

    @m.Objective(sense=pyo.minimize)
    def minimize_past(m):
        return sum(m.past[job] for job in m.JOBS)

    return m

m = machine_schedule(jobs)
pyo.TransformationFactory("gdp.bigm").apply_to(m)
SOLVER.solve(m)

optimalschedule = pd.DataFrame(
    {
        "start": m.start.extract_values(),
        "finish": m.finish.extract_values(),
        "past": m.past.extract_values(),
    }
)
```

> 通过求解优化问题获得的解决方案优于从 FIFO 策略得出的解决方案；比较图 3.3。然而，在处理大型调度问题时，启发式技术变得至关重要。

#### 3.3 求解方法

混合整数线性优化问题比线性优化问题难解得多。同时，对求解方法的要求保持不变：快速找到最优解，并提供最优性证明。如何做到这一点？一种直接但蛮力的方法是检查整数变量的每个潜在值，并为剩余的连续变量（如果有）求解一个线性优化问题。

> **示例 3.9（制造微芯片——蛮力求解）** 如果我们枚举示例 3.1 可行集中的所有整数解，最终会得到 1,150,751 个 $(x_1,x_2)$ 对。对于每一对，我们可以计算相应的目标函数值并确定最优值。对于这样一个小的二维问题，这种蛮力搜索很快就能返回最优解，但当决策变量和约束的数量增长时，这种方法很快变得不切实际。

然而，对于具有许多维度和/或许多可行解的问题，这种方法将过于耗时。我们现在将介绍求解混合整数线性优化问题的两种最著名和最流行的方法。两者都使用线性求解算法应用于给定混合整数线性优化问题的**线性松弛**作为其关键构建块，线性松弛是通过“松弛” $x$ 上的整数约束（即用 $x \geq 0$ 替换）得到的问题。

由于混合整数线性优化问题的可行集是其线性松弛可行集的子集，因此很明显，在最小化的情况下，线性松弛的最优值小于或等于混合整数线性优化的最优值。为了排除违反整数约束的这种“好”解，两种方法都在需要时巧妙地添加了额外的约束。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_94_0.png)

**图 3.4** 为表 3.2 中描述的实例获得的最优调度。产生的总逾期时间为 16。

### 3 混合整数线性优化

## 分支定界法

最常见的求解方法称为**分支定界法**。首先，求解MILO的线性松弛问题。显然，如果松弛问题的最优解在原本要求为整数的变量上恰好是整数，那么我们就找到了原问题的最优解——这种情况虽然罕见，但确实会出现在具有特殊结构的问题中，我们将在第4章讨论一些例子。

线性松弛的最优值为MILO的最优值提供了一个下界。此时，如果可能，我们会使用任何启发式方法来构造（未松弛的）MILO问题的一个原始可行解，从而获得一个上界（“某个”解至少和“最优”解一样好）。同样，如果这个解达到了下界，它就是MILO问题的最优解。

如果两个界不同，我们进行*分支*步骤。该步骤包括选择一个在LO问题最优解中具有分数值$\bar{x}_j$的整数变量$x_j$，并创建两个新的子问题：一个添加约束$x_j \le \lfloor \bar{x}_j \rfloor$，另一个添加约束$x_j \ge \lceil \bar{x}_j \rceil$。

这两个子问题的可行域都比原始问题更严格，而原始MILO的最优解必然位于其中一个分支中。对于这两个子问题，我们可以像第一步那样获得界，并改进（收紧）全局的下界和上界。重复这些步骤，直到找到MILO的最优解。

分支定界法相对于枚举所有可能解的优势在于使用了下界/上界。这些界允许我们“剪枝”某些分支，从而无需检查许多可能的解。剪枝有三个原因：不可行性、（局部）最优性和界限。

首先，如果任何子问题不可行，它应该被丢弃。其次，如果一个子问题的下界和上界相等，我们就确定了该子问题的一个最优整数解，我们不再对该子问题进行分支，因为我们无法进一步改进（因此有“局部最优”这个术语）。第三，子问题的界告诉我们其对应可行域中所有整数解的最佳可能目标值。如果这个最佳可能目标值不比在树中其他地方找到的当前最佳可行解更好，我们也可以再次丢弃这个子问题。

图3.6和图3.7给出了以下LO问题的分支定界过程示例：

```
max $2x_1 + 3x_2$ (3.4)
s.t. $2x_1 + x_2 \le 10$
$3x_1 + 6x_2 \le 40$
$x_1, x_2 \ge 0$
$x_1, x_2 \in \mathbb{N}$.
```

分支定界法的性能可以通过紧凑的问题建模得到极大提升，即原始问题的可行域与其线性松弛之间的差距很小。这种紧凑的建模通常能带来更好的界，从而剪枝更多子问题，加速计算。极端情况是使用凸包进行建模。集合$S$的凸包是包含$S$的最小凸集，或者等价地，是其所有点的凸组合的集合；参见图3.5。

#### 3.3 求解方法

![](img/348dec8ddc487993d0c40a0ca5a9ab74_96_0.png)

**图3.5** 一个具有九个可行点（蓝色）的MILO问题的线性松弛的三种可能可行域（绿色、紫色和蓝色）。蓝色区域是这些点的凸包。如果问题建模使得可行域为蓝色区域，那么线性松弛将是精确的，并能找到原始MILO的最优解。

图3.5展示了三个不同的**多面体**，每个对应一组不同的不等式。这些多面体对应三个独立的MILO问题。值得注意的是，这三个MILO问题共享相同的最优解，因为定义为这些多面体内整数点的可行域完全重合。另一方面，三个对应的线性松弛是不同的。

给定一个MILO问题，总存在一个对应于可行域凸包的多面体（即图3.5中的蓝色区域）。如果模型恰好以这种形式表达，则无需对变量施加整数约束，最优解也会具有整数值。这个性质被称为“自然整数性”。这个性质强调了MILO问题特定建模的重要性，其中某些表示方法可以在无需额外整数约束的情况下带来更高效的解。在第4章中，我们将展示一些重要的优化模型是自然整数的，这一特性使它们非常特殊。

然而，如果模型以不同方式表达（例如，可行域为绿色或紫色），找到这样的多面体并不容易。为特定问题找到紧凑的建模是一门需要数学建模经验的艺术。这里的一些“经验法则”是：(i) 尽可能少地使用带有大常数$M$的大$M$约束，(ii) 避免存在多余的决策变量，以及 (iii) 避免将最优解应满足等式的关系建模为不等式。

理论上，每个MILO都有一个等价的LO建模，例如，整数可行域的凸包。使用凸包建模求解线性松弛将立即得到最优整数解。然而，这种建模要么难以找到，要么需要过多的变量和/或约束。尽管如此，如果我们有凸包建模，我们可以简单地使用线性优化方法来求解我们的MILO。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_97_0.png)

图3.6 求解问题(3.4)的分支定界树，总结了每个节点的值和每个分支添加的割。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_98_0.png)

## 割平面法

另一种求解方法是直接处理原始问题与其线性松弛之间的差距。一个不等式$a^\top x \le b$是MILO的**有效不等式**，如果对于其（整数）可行域中的所有$x$，$a^\top x \le b$都成立。换句话说，有效不等式从线性松弛的可行域中切掉了非整数点。

然而，要使用这种方法，需要知道如何高效地生成此类不等式。生成有效不等式的一种系统方法是使用**Chvátal-Gomory割**。考虑约束$Ax \le b$，其中$x \in \mathbb{N}^n$，$A \in \mathbb{R}^{m \times n}$。表达式$\lambda^\top Ax \le \lambda^\top b$（其中$\lambda \in \mathbb{R}^m_{\ge 0}$）是一个有效不等式。由于$x$是整数且非负，$\lfloor \lambda^\top A \rfloor x \le \lambda^\top b$也是有效的。现在注意到右边也可以取整：$\lfloor \lambda^\top A \rfloor x \le \lfloor \lambda^\top b \rfloor$，这就是一个Chvátal-Gomory割。

在某些情况下，迭代地确定有用的有效不等式可以高效完成，这为使用割平面法求解此类问题开辟了道路。该方法迭代地求解线性松弛，并在发现分数解时添加新的合适有效不等式。然而，“纯”割平面法通常只适用于非常特定的问题，并且在一般情况下收敛速度不够快。

## MILO算法的性能

求解一般MILO问题的最有效方法将分支定界法与有效不等式相结合，即它们同时分析分支定界树，并向生成的子问题添加有效不等式。

特定算法的性能通常与初始模型建模密切相关。设计合适的问题建模是艺术与科学的结合，需要经验和直觉的融合。这个过程还涉及熟悉特定求解器的复杂性，因为计算效率最终取决于求解器内部工作的复杂性。

例如，直观上可能认为好的问题建模应该涉及最少数量的决策变量和/或约束。然而，下面的例子说明，认为最优建模涉及尽可能少约束的直观信念有时可能会产生误导。

> **例3.10（设施选址——更少的约束对MILO并不总是好的）**
考虑一个供应商面临以最小成本满足特定客户需求，同时决定建造多少设施以及在哪里建造的问题。给定一组客户$I$和一组可能的位置$J$，令$c_j$为建造设施$j$的成本，$h_{ij}$为在设施$j$满足客户$i$需求所产生的成本。引入两组二元变量，

$$x_j := \begin{cases} 1 & \text{如果建造设施 } j \\ 0 & \text{否则，} \end{cases}$$

和

$$y_{ij} := \begin{cases} 1 & \text{如果客户 } i \text{ 在设施 } j \text{ 被服务} \\ 0 & \text{否则。} \end{cases}$$

由此得到的**MILO**模型为

$$
\min \sum_{j \in J} c_j x_j + \sum_{i \in I} \sum_{j \in J} h_{ij} y_{ij}
$$

约束条件为 $\sum_{j \in J} y_{ij} = 1, \quad \forall i \in I \quad \text{(每个客户都被服务)}$

$\quad y_{ij} \le x_j, \quad \forall i \in I, \forall j \in J \quad \text{(设施建成才能使用)}$

$\quad x_j \in \mathbb{B}, \quad \forall i \in I$

$\quad y_{ij} \in \mathbb{B}, \quad \forall i \in I, \forall j \in J.$

令 $n = |J|$ 为可能的设施数量，$m = |I|$ 为客户数量。注意，由于对每个 $i \in I$ 都有 $\sum_j y_{ij} = 1$，我们可以将 $n \times m$ 个约束 $y_{ij} \le x_j$ 替换为仅 $n$ 个约束，即

$$
\sum_i y_{ij} \le m x_j, \quad \forall j \in J.
$$

这种方法使得模型的数学表述更加简洁。然而，如果我们想通过线性松弛来求解问题，这可能不是一个好主意。实际上，通过减少约束数量，我们无意中扩大了松弛问题的可行域，使其在可行整数点周围变得不那么紧致。这一点在使用这些较弱约束求解优化问题时所需的运行时间增加中变得非常明显，参见图3.8。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_100_0.png)

**图3.8** 商业求解器Gurobi在相同规模递增实例上，对两种不同问题表述的运行时间比较。我们禁用了割平面以获得更透明的求解时间比较。

#### 3.4 一个完整示例：重新审视BIM生产

我们再次考虑第2.5节中的BIM原材料计划问题，但采用了更复杂的定价和采购协议。现在有三个供应商，每个供应商可以提供以下材料：

- A：硅、锗和塑料；
- B：铜；
- C：以上所有材料。

对于供应商，适用以下条件：铜应以100克的倍数采购，因为它以该重量的板材形式交付。

硅、锗和塑料等单位产品可以以任何非负实数数量采购，但价格是按每“开始”的100单位批次收取的，无论该批次是否完全使用。这意味着30单位硅、10单位锗和50单位塑料的成本与1单位硅相同，但比30单位硅、30单位锗和50单位塑料的成本低一半。

此外，供应商C销售所有产品，并在同时购买两种产品时提供折扣：100克铜和一批100单位的单位产品一起购买仅需7美元。这种套装价格仅适用于成对购买，这意味着100克铜和两批产品需要13美元。价格汇总（单位：美元）如下表所示：

| 供应商 | 每100克铜板 | 批次 | 套装 |
| :--- | :--- | :--- | :--- |
| A | - | 5 | - |
| B | 3 | - | - |
| C | 4 | 6 | 7 |

接下来，对于库存产品，库存成本汇总如下表：

| 每10克铜 | 每单位硅 | 每单位锗 | 每单位塑料 |
| :--- | :--- | :--- | :--- |
| 0.1 | 0.02 | 0.02 | 0.02 |

铜的持有价格是按每10克计算的，库存的铜向上取整到10克的倍数，这意味着12克的成本与20克相同。仓库的容量限制允许任何时候最多库存10公斤铜，但对单位产品的库存数量没有实际限制。生产是按订单进行的，这意味着不保留芯片库存。

回顾年初每种材料的库存和年末期望保留的库存：

| | 铜 | 硅 | 锗 | 塑料 |
| :--- | :--- | :--- | :--- | :--- |
| 初始库存 | 480 | 1000 | 1500 | 1750 |
| 年末最低库存 | 200 | 500 | 500 | 1000 |

目标是使用这些数据构建一个优化模型并求解，以最小化产品的采购和持有成本，同时满足生产所需的数量。

像往常一样，我们需要通过命名决策变量和识别相关索引集来开始建模。在第2.5节中，我们已经有了一个时间周期集合 $T$（即月份）和一个产品集合 $P$。由于我们想跟踪为哪种材料从哪个供应商购买了多少，我们需要一个额外的供应商索引集合 $S$。

在第2.5节的完整示例中，所有决策变量都是连续的，但现在我们还需要考虑几个整数决策变量：

- 单位产品的批次数；
- 铜板数量；
- 库存中的“体积单位”数量，因为铜的库存是按每10克付费的；
- 同月从供应商C采购的铜板-单位产品批次对的数量，以获得折扣。

鉴于上述情况，我们可以重用第2.5节完整示例中的变量 $s_{pt}$ 来计算每种产品的总克数/单位数。然而，关于采购变量，我们现在需要跟踪单位产品和供应商。为此，我们引入整数变量 $y_{ts}$ 表示从供应商 $s$ 采购的铜板数量，以及连续变量 $x_{pts}$ 表示从供应商 $s$ 采购的单位产品 $p$ 的数量。为了将这些变量转换为“无论供应商如何，采购的产品数量”，我们引入另一个变量 $u_{pt}$。

此外，我们引入用于计算模型中“棘手”整数数量的变量。为了计算供应商 $s$ 处单位产品的批次数，我们引入整数变量 $b_{ts}$，类似地，我们引入整数变量 $r_t$ 表示库存中10克铜的批次数。从供应商C一起购买铜板和一批单位产品是有利的，因为我们可以获得 $\beta = 4 + 6 - 7$ 的折扣。因此，我们引入一个额外的整数变量 $p_t$ 来计算此类对的数量，使得 $\beta p_t$ 表示在 $t$ 月获得的总“折扣”金额。我们需要添加额外的约束，以确保这三个变量相对于采购和库存变量“取到它们应该取的值”。

考虑到以上所有因素，我们将使用以下决策变量：

- $y_{ts}$：在 $t$ 月从供应商 $s$ 采购的铜板数量；
- $x_{pts}$：在 $t$ 月从供应商 $s$ 采购的单位产品 $p$ 的数量；
- $u_{pt}$：在 $t$ 月采购的产品 $p$ 的总数量（所有供应商合计）；
- $b_{ts}$：在 $t$ 月从供应商 $s$ 采购的100单位产品批次的数量；
- $p_t$：在 $t$ 月从供应商C采购的批次-铜板对的数量；
- $r_t$：在 $t$ 月库存中10单位铜的数量（向上取整）。

我们首先使用美分作为单位来构建目标函数。如果用 $\alpha_s$ 表示供应商 $s$ 处单位产品的每批成本，那么总材料采购成本为

$$
\sum_{t \in T} \left( \sum_{s \in S} \pi_s b_{ts} + \alpha_s y_{ts} \right) - \beta p_t,
$$

其中，我们将供应商 $C$ 的采购成本计算为铜板总成本加上单位材料批次成本减去购买对产生的折扣：

$$
\pi_C b_{t,C} + \alpha_C y_{t,C} - \beta p_t.
$$

总库存成本为

$$
\sum_{t \in T} \left( 0.1r_t + \sum_{p \in P \setminus \{\text{copper}\}} h_p s_{pt} \right).
$$

现在，我们需要构建一个约束系统，以确保上述成本计算正确。

为了将采购的单位材料数量转换为100单位的批次，我们构建以下约束：

$$
\sum_{p \in P \setminus \{\text{copper}\}} x_{pts} \leq 100b_{ts}.
$$

由于铜的库存成本是通过向上取整到10克单位来计算的，我们通过以下约束来考虑这一点：

$$
s_{\text{copper},t} \leq 10r_t.
$$

最后，我们可以使用以下约束来计算在供应商C采购的铜板-单位材料批次对的数量：

$$
p_t \leq b_{t,C}, \quad \text{且} \quad p_t \leq y_{t,C}.
$$

选择满足这些约束的最大可能数量 $p_t$ 自然会导致最大化对的数量，从而最大化总折扣。

其余约束，如库存平衡约束、总库存容量等，是直接明了的，这给出了以下完整的模型表述：

$$
\begin{aligned}
\min \quad & \sum_{t \in T} \left( \left( \sum_{s \in S} \pi_s b_{ts} + \alpha_s y_{ts} \right) - \beta p_t \right) + \sum_{t \in T} \left( \gamma_{\text{copper}} r_t + \sum_{p \in P \setminus \{\text{copper}\}} \gamma_p s_{pt} \right) \\
\text{s.t.} \quad & \sum_{p \in P \setminus \{\text{copper}\}} x_{pts} \leq 100 \cdot b_{ts}, \quad \forall t \in T, \forall s \in S \\
& s_{\text{copper},t} \leq 10 \cdot r_t, \quad \forall t \in T \\
& s_{\text{copper},t} \leq 10,000, \quad \forall t \in T \\
& u_{\text{copper},t} = 100 \sum_{s \in S} y_{ts}, \quad \forall t \in T \\
& p_t \leq b_{t,C}, \quad p_t \leq y_{t,C}, \quad \forall t \in T \\
& u_{pt} = \sum_{s \in S} x_{pts}, \quad \forall t \in T, \forall p \in P \setminus \{\text{copper}\} \\
& s_{p,t-1} + u_{p,t} = \delta_{pt} + s_{pt}, \quad \forall t \in T, \forall p \in P \\
& s_{p,\text{Dec}} \geq \Omega_p, \quad \forall p \in P \\
& b_{ts}, r_t \in \mathbb{Z}_+, \quad \forall t \in T, \forall s \in S,
\end{aligned}
$$

其中我们假设 $s_{p,t-1}$ 代表初始库存状态。注意，由于 $r_t$、$b_{ts}$ 在目标函数中以非负系数出现，而 $p_t$ 以正系数出现，在最优解中，这些变量将自动取到相应约束所允许的最小值（$r_t$、$b_{ts}$）和最大值（$p_t$）。

## 3.4 一个完整示例

这个优化问题具有非常特殊的结构，即对于每个月 $t \in T$，需要做出两类决策：采购和库存。因此，我们可以将该模型视为由 $|T| = 12$ 对相互关联的小型模型组成。Pyomo 包含 *块* 的概念，非常适合对此类结构进行建模。在下面的实现中，我们使用 Pyomo 的 `block` 组件将模型分解为两个子模型：[A]采购和 [I]库存。

```python
def BIMproduction(
    demand,
    existing,
    desired,
    stock_limit,
    supplying_copper,
    supplying_batches,
    price_copper_sheet,
    price_batch,
    discounted_price,
    batch_size,
    copper_sheet_mass,
    copper_bucket_size,
    unitary_products,
    unitary_holding_costs,
):
    m = pyo.ConcreteModel(
        "BIM product acquisition and inventory with sophisticated prices"
    )

    periods = demand.columns
    products = demand.index
    first = periods[0]
    prev = {j: i for i, j in zip(periods, periods[1:])}
    last = periods[-1]

    m.T = pyo.Set(initialize=periods)
    m.P = pyo.Set(initialize=products)

    m.PT = m.P * m.T  # to avoid internal set bloat

    @m.Block(m.T)
    def A(b):
        b.x = pyo.Var(supplying_batches, products,
                      domain=pyo.NonNegativeReals)
        b.b = pyo.Var(supplying_batches, domain=pyo.NonNegativeIntegers)
        b.y = pyo.Var(supplying_copper, domain=pyo.NonNegativeIntegers)
        b.p = pyo.Var(domain=pyo.NonNegativeIntegers)

        @b.Constraint(supplying_batches)
        def in_batches(b, s):
            return pyo.quicksum(b.x[s, p] for p in products) <= batch_size * \
                   b.b[s]

        @b.Constraint()
        def pairs_in_batches(b):
            return b.p <= b.b["C"]

        @b.Constraint()
        def pairs_in_sheets(b):
            return b.p <= b.y["C"]

        @b.Expression(products)
        def u(b, p):
            if p == "copper":
                return copper_sheet_mass * pyo.quicksum(
                    b.y[s] for s in supplying_copper
                )
            return pyo.quicksum(b.x[s, p] for s in supplying_batches)

        @b.Expression()
        def cost(b):
            discount = price_batch["C"] + price_copper_sheet["C"] - discounted_price
            return (
                pyo.quicksum(price_copper_sheet[s] * b.y[s] for s in supplying_copper)
                + pyo.quicksum(price_batch[s] * b.b[s] for s in supplying_batches)
                - discount * b.p
            )

    @m.Block(m.T)
    def I(b):
        b.s = pyo.Var(products, domain=pyo.NonNegativeReals)
        b.r = pyo.Var(domain=pyo.NonNegativeIntegers)

        @b.Constraint()
        def copper_in_buckets(b):
            return b.s["copper"] <= copper_bucket_size * b.r

        @b.Constraint()
        def capacity(b):
            return b.s["copper"] <= stock_limit

        @b.Expression()
        def cost(b):
            return unitary_holding_costs["copper"] * b.r + pyo.quicksum(
                unitary_holding_costs[p] * b.s[p] for p in unitary_products
            )

    @m.Param(m.PT)
    def delta(m, t, p):
        return demand.loc[t, p]

    @m.Expression()
    def acquisition_cost(m):
        return pyo.quicksum(m.A[t].cost for t in m.T)

    @m.Expression()
    def inventory_cost(m):
        return pyo.quicksum(m.I[t].cost for t in m.T)

    @m.Objective(sense=pyo.minimize)
    def total_cost(m):
        return m.acquisition_cost + m.inventory_cost

    @m.Constraint(m.PT)
    def balance(m, p, t):
        if t == first:
            return existing[p] + m.A[t].u[p] == m.delta[p, t] + m.I[t].s[p]
        else:
            return m.A[t].u[p] + m.I[prev[t]].s[p] == m.delta[p, t] + m.I[t].s[p]

    @m.Constraint(m.P)
    def finish(m, p):
        return m.I[last].s[p] >= desired[p]

    return m
```

然后，我们可以将参数和数据传递给这个 Pyomo 模型并求解，如下方代码片段所示。

```python
from io import StringIO

demand_data = """
chip, Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec
logic, 88, 125, 260, 217, 238, 286, 248, 238, 265, 293, 259, 244
memory, 47, 62, 81, 65, 95, 118, 86, 89, 82, 82, 84, 66
"""
demand_chips = pd.read_csv(StringIO(demand_data), index_col="chip")
use = dict()
use["logic"] = {"silicon": 1, "plastic": 1, "copper": 4}
use["memory"] = {"germanium": 1, "plastic": 1, "copper": 2}
use = pd.DataFrame.from_dict(use).fillna(0).astype(int)
demand = use.dot(demand_chips)

m = BIMproduction(
    demand=demand,
    existing={"silicon": 1000, "germanium": 1500, "plastic": 1750, "copper": 4800},
    desired={"silicon": 500, "germanium": 500, "plastic": 1000, "copper": 2000},
    stock_limit=10000,
    supplying_copper=["B", "C"],
    supplying_batches=["A", "C"],
    price_copper_sheet={"B": 300, "C": 400},
    price_batch={"A": 500, "C": 600},
    discounted_price=700,
    batch_size=100,
    copper_sheet_mass=100,
    copper_bucket_size=10,
    unitary_products=["silicon", "germanium", "plastic"],
    unitary_holding_costs={"copper": 10, "silicon": 2, "germanium": 2, "plastic": 2},
)
SOLVER.solve(m)
```

最优解的总成本为 $1102.16。该解规定了如表 3.3 和 3.4 所示的单元产品和铜板的采购计划。
单元和板材的采购计划导致了如表 3.5 和 3.6 所述的批次，以及向供应商 C 采购的配对，从而获得折扣。

表 3.3 单元材料的采购计划。

| 供应商 | 材料 | 1月 | 2月 | 3月 | 4月 | 5月 | 6月 | 7月 | 8月 | 9月 | 10月 | 11月 | 12月 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A | 硅 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| | 锗 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| | 塑料 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| C | 硅 | 0 | 0 | 0 | 0 | 0 | 214 | 249 | 237 | 265 | 349 | 257 | 690 |
| | 锗 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| | 塑料 | 0 | 0 | 0 | 0 | 0 | 15 | 251 | 363 | 335 | 351 | 343 | 1310 |

表 3.4 铜板材料的采购计划。

| 供应商 | 1月 | 2月 | 3月 | 4月 | 5月 | 6月 | 7月 | 8月 | 9月 | 10月 | 11月 | 12月 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B | 0 | 0 | 0 | 0 | 0 | 7 | 7 | 5 | 7 | 6 | 6 | 11 |
| C | 0 | 0 | 0 | 0 | 0 | 3 | 5 | 6 | 6 | 7 | 6 | 20 |

表 3.5 批次的采购计划。

| 供应商 | 1月 | 2月 | 3月 | 4月 | 5月 | 6月 | 7月 | 8月 | 9月 | 10月 | 11月 | 12月 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| C | 0 | 0 | 0 | 0 | 0 | 3 | 5 | 6 | 6 | 7 | 6 | 20 |

表 3.6 供应商 C 的铜板和批次配对采购计划。

| 1月 | 2月 | 3月 | 4月 | 5月 | 6月 | 7月 | 8月 | 9月 | 10月 | 11月 | 12月 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 3 | 5 | 6 | 6 | 7 | 6 | 20 |

表 3.7 由最优采购和生产计划得出的每月末库存水平。

| 材料 | 1月 | 2月 | 3月 | 4月 | 5月 | 6月 | 7月 | 8月 | 9月 | 10月 | 11月 | 12月 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 硅 | 912 | 787 | 527 | 310 | 72 | 0 | 1 | 0 | 0 | 56 | 54 | 500 |
| 塑料 | 1615 | 1428 | 1087 | 805 | 472 | 83 | 0 | 36 | 24 | 0 | 0 | 1000 |
| 铜 | 4354 | 3730 | 2528 | 1530 | 388 | 8 | 44 | 14 | 90 | 54 | 50 | 2042 |
| 锗 | 1453 | 1391 | 1310 | 1245 | 1150 | 1032 | 946 | 857 | 775 | 693 | 609 | 543 |

![](img/348dec8ddc487993d0c40a0ca5a9ab74_108_0.png)

表 3.7 总结了对解的描述，展示了每月库存的产品，并在图 3.9 中进行了可视化。

# 练习

**练习 3.1** 回顾示例 3.10，并假设同一供应商用于安装设施的预算有限：只能安装数量为 $p$ 的设施。此外，潜在客户只有在设施距离最近设施在给定距离阈值 $S$ 之内时才会从该供应商处购买。一个简单的例子应该能让你相信，在这种情况下，服务所有潜在客户可能是不可行的。因此，供应商通过为每个潜在客户分配一个权重来区分其重要性。由于并非总能服务所有客户，目标是在给定安装设施数量的情况下，最大化所服务客户的总权重。

- (a) 展示如何调整示例 3.10 中的模型来解决此问题。你应该得到两个模型：你在示例 3.10 中看到的较弱的聚合模型，以及你看到的较强的非聚合模型。
- (b) 上一个问题的模型实际上可以大幅简化：查阅著名论文 [CR74] 中所谓的 **最大覆盖** 模型，看看如何使用单索引来表达它。实现这三个模型，并分析它们在随机生成问题上随实例规模的可扩展性。你观察到了什么？
- (c) 注意，包括 [CR74] 中的模型在内，都恰好安装 $p$ 个设施。然而，即使安装所有设施，最大可达覆盖率也可能低于 100%。展示如何修改模型以严格按字典序追求两个目标：首先，最大化覆盖率，其次，在最大

## 练习 3.1

(d) 上一点的**字典序优化**方法是处理成本与收益之间权衡的一种特定方式。另一种常见方法是确定每个预算下可达到的最高覆盖率的所谓**有效前沿**或**帕累托前沿**。请为你选择的该问题的一个实例确定此前沿。

## 练习 3.2

**数独**谜题的目标是用数字填充一个 $9 \times 9$ 的网格，使得每一列、每一行以及构成网格的九个 $3 \times 3$ 子网格都包含从 1 到 9 的所有数字。每一行、列或子网格中的每个数字必须唯一且不能重复。一个数独谜题的示例如下所示。

| 7 |   | 2 | 4 | 8 |
|---|---|---|---|---|
| 2 | 6 |   | 8 | 5 |
| 5 |   | 9 |   |   |
|   |   | 1 | 5 |   |
|   | 2 |   |   | 6 |
|   |   | 6 | 7 |   |
|   |   |   | 6 | 3 |
| 6 |   | 5 | 1 | 4 |
| 9 | 3 | 4 |   | 7 |

(a) 将数独谜题表述为一个整数优化模型。使用上述符号将问题表述为整数优化模型。目标函数是什么？我们如何将数独的固定/给定元素纳入模型？

(b) 你的模型将为每组给定元素提供一个解（如果存在）。如果一个数独只有唯一可行解，则称其为*正则*的。你如何确定你找到的解是否是正则的？

(c) 使用你的混合整数线性规划公式求解上述数独示例，并验证你已获得有效解。是否存在多个可行解？

## 练习 3.3

一家公司有 $N$ 个项目在考虑中。项目 $i$ 在未来两年内增加的利润由 $p_i$ 给出。项目 $i$ 在第 1 年需要支出 $c_i$，在第 2 年需要支出 $d_i$。第 1 年可用于项目的资金为 $B_1$，第 2 年可用于项目的资金为 $B_2$。每个项目不能部分承担。此外，如果选择项目 4，则不应选择项目 5。如果选择项目 7，则也应选择项目 8。最后，如果项目 1 和 2 都被选择，则应选择项目 3；如果项目 1 或 2 中有一个未被选择，则项目 3 不应被选择。建立一个整数线性优化问题以最大化利润。

## 练习 3.4

一家制造商可以生产 $n$ 种不同的产品，并以 $p_i$（$i = 1, \dots, n$）的利润销售产品 $i$。此外，生产 1 单位产品 $i$ 需要 $r_i$ 单位的原材料。总共有 $R$ 单位的原材料可用。如果生产任何产品 $i$，则会产生 $\$s_i$ 的设置成本。制造商最多只能销售 $M_i$ 单位的产品 $i$。建立一个整数优化问题以最大化利润。

## 练习 3.5

一个大城市被划分为 $d$ 个区。救护车从区 $i$ 到区 $j$ 所需的时间（以分钟计）由 $t_{ij}$ 给出。区内行驶时间可忽略不计，因此我们假设 $t_{ii} = 0$。区 $i$ 的人口由 $p_i$ 给出。该市有 $n$ 辆救护车，并希望将它们定位以最大化生活在救护车 $\alpha$ 分钟范围内的人数。由于区 1 有一家医院，因此应在区 1 定位一辆救护车。在区 $i$ 定位一辆救护车的费用为每年 $\$c_i$。可用预算为每年 $\$C$。建立一个（整数）线性优化问题以实现上述目标。

## 练习 3.6

一个给定的县有 $n$ 个城市。该县必须确定在哪里建造消防站。该县希望建造所需的最少数量的消防站，以确保每个城市在 15 分钟（驾驶时间）内至少有一个消防站。该县城市之间的驾驶时间（以分钟计）已预先计算并以表格形式给出。建立一个整数线性优化模型，以确定应建造多少个消防站以及它们应建在哪里。

## 练习 3.7

在一个中等节奏的餐馆中，由于需求激增和有限的烹饪能力，餐食准备先于顾客到达。8 小时的运营被分为 48 个 10 分钟的时间段，营业前还有一个小时，增加了六个时间段。

在每个时间段内，最多可以开始烹饪 $C$ 份餐食，这些餐食在 $t + 2$ 间隔准备好出售，并可销售至 $t + 8$ 间隔，之后将被丢弃。在任何时刻，无论开始时间如何，最多只能有 $C$ 份餐食在准备中。

给定每个时间段的历史平均需求 $d_t$，建立一个混合整数线性规划问题，以确定在每个间隔开始烹饪的餐食数量以满足此需求。

## 练习 3.8

将以下问题表述为混合整数优化问题并求解：

$$\frac{abc}{def} = \frac{1}{5},$$

其中 $a, b, c, d, e,$ 和 $f$ 应取集合 $\{1, 2, \dots, 6\}$ 中的不同整数值。*提示：* $\log(ab) = \log(a) + \log(b)$ 且 $2x - 1$ 将 $\mathbb{B}$ 转换为 $\{-1, 1\}$。

## 练习 3.9

假设有三个类型为 $\sum_{j \in J} a_{ij} x_j \leq b_i, i = 1, 2, 3$ 的约束，其中 $a_{ij}$ 是一个通用实数，$x_j$ 是每个 $j \in J$ 的决策变量。我们希望构建一个目标函数来反映约束的满足方式。更具体地说：

- 对于每个满足的约束，目标函数增加 1；
- 如果至少有一个约束被满足，则目标函数增加 1；
- 如果约束 1 和 2 同时被满足，则目标函数额外增加 1。

示例：

- 满足所有约束产生 $3 \times 1 + 1 + 1 = 5$。
- 仅满足约束 3 产生 $1 + 1 = 2$。
- 满足约束 1 和 2 产生 $2 \times 1 + 1 + 1 = 4$。
- 不满足任何约束产生 0。

建立一个混合整数线性规划，使目标函数最大化。

## 练习 3.10

一家公司生产和销售 $m$ 种不同的产品。对于每种产品 $j = 1, \dots, m$，需求预测等于 $d_j$。为了生产每种产品，公司使用 $n$ 种类型的原料。具体来说，产品 $j$ 所需的原料 $i$ 的数量由 $a_{ij}$ 表示。公司从供应商处购买原料，该供应商采用以下定价策略：购买一单位原料 $i$ 的成本为 $c_i$，但是，如果购买的原料 $i$ 超过 $q_i$ 单位，公司将获得数量折扣，整个订单中原料 $i$ 的单位成本降低至 $c'_i$。供应链部门必须决定购买的原料数量，以满足每种产品的需求，同时最小化采购成本。建立一个混合整数线性规划问题，可用于帮助供应链部门。

# 网络优化

#### 4.1 引言

在前面的章节中，我们通过首先制定所有必要的约束，然后将问题传递给线性规划或混合整数线性规划求解器来处理一般问题，但在某种程度上，我们忽略了问题的结构。然而，分析这种结构通常是有利的，因为它可以使我们找到更好的解决方法。在本章中，我们考虑一类具有特殊结构的非常普遍的问题——**网络**问题。在下面的例子中，我们说明关键思想。

> **示例 4.1（晚宴座位安排）** 假设我们正在组织一场婚宴，我们的目标是让来自不同家庭的客人尽可能多地相互交流。实现这一目标的一种可能方式是安排人们在餐桌就座，使得同一家庭的成员不超过给定阈值 $k_{\max}$ 坐在同一张桌子旁。我们如何解决这样的问题？

首先，我们需要问题数据——对于每个家庭 $f \in F$，我们需要知道其成员数量 $m_f$，对于每张桌子 $t \in T$，我们需要知道其容量 $c_t$。使用这些数据和我们目前学到的工具，我们可以将此问题表述为一个线性规划问题。

如果我们不关心具体的个人，而只关心给定家庭的成员数量，那么我们可以使用变量 $x_{ft}$ 来确定家庭 $f$ 中将坐在桌子 $t$ 上的成员数量。在问题表述中，我们没有给出任何目标函数，因为我们的目标是找到一个可行的座位安排。因此，我们可以将目标函数设置为一个常数值，例如 0，而不区分各种可行解。

该优化问题的数学表述如下：

$$\begin{aligned}
\min \quad & 0 \\
\text{s.t.} \quad & \sum_{f} x_{ft} \leq c_t, \quad \forall t \in T \\
& \sum_{t} x_{ft} = m_f, \quad \forall f \in F \\
& 0 \leq x_{ft} \leq k_{\max}, \quad \forall f \in F, t \in T.
\end{aligned}$$

这三个约束确保：

- 每张桌子的座位容量不超过；

### 4 网络优化

-   每个家庭的所有成员都已入座；并且
-   每个家庭在每张桌子就座的成员数量不超过 $k_{\max}$。

考虑该问题的一个具体实例，其中家庭规模 $m = (6,8,2,9,13,1)$，桌子容量 $c = (8,8,10,4,9)$，阈值 $k_{\max} = 3$。最优解可在表 4.1 中找到。

表 4.1 满足 $k_{\max} = 3$ 要求的座位安排方案。

| f/t | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 0 | 2 | 3 | 1 | 0 | 0 |
| 1 | 2 | 0 | 3 | 0 | 3 |
| 2 | 2 | 0 | 0 | 0 | 0 |
| 3 | 0 | 2 | 3 | 1 | 3 |
| 4 | 1 | 3 | 3 | 3 | 3 |
| 5 | 1 | 0 | 0 | 0 | 0 |

一个奇特的事实是，尽管我们并未明确要求所有变量 $x_{ft}$ 必须为整数，但最优解最终仍然是整数。这并非巧合，它源于当前问题的一个特定结构特性。这意味着，即使对于更大规模的同类问题，我们也可以使用线性规划（LO）求解器而非混合整数线性规划（MILO）求解器来找到整数解，从而获得巨大的计算优势。

我们的目标是让不同家庭的成员尽可能多地交流。$k_{\max} = 3$ 是存在可行桌子分配方案的最低可能值吗？或者我们能否通过降低这个数字使桌子安排更加多样化？为了找出答案，我们可以将 $k = k_{\max}$ 设为一个决策变量，并将 (4.1) 的目标函数改为最小化 $k$，得到以下问题：

$$\begin{aligned}
\min \quad & k \\
\text{s.t.} \quad & \sum_{f} x_{ft} \leq c_t, \quad \forall t \in T \\
& \sum_{t} x_{ft} = m_f, \quad \forall f \in F \\
& 0 \leq x_{ft} \leq k, \quad \forall f \in F, t \in T \\
& k \geq 0.
\end{aligned}$$

(4.2) 的最优解在表 4.2 中给出。不幸的是，这个解不再是整数。

从数学上讲，这是由于将 $k$ 设为决策变量后，之前确保解为整数且无需额外代价的结构特性已经丧失。要找到这个问题的解，我们需要使用 MILO 求解器，它返回与之前相同的最优值 $k = 3$。

然而，使用 MILO 求解器对于这类问题未必是最佳方法。许多现实生活中的情况（例如，将人员分配到小组/团队）需要解决类似 (4.1) 的大规模问题，并且存在一些算法能够比 LO 求解器更好地利用问题的特殊**网络结构**。

#### 4.1 引言

表 4.2 *最小化 $k$ 的分配问题的最优 $x_{ft}$ 解。*

| $f/t$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 0 | 2.6 | 2.2 | 0.0 | 0.0 | 1.2 |
| 1 | 1.0 | 2.6 | 1.8 | 0.0 | 2.6 |
| 2 | 0.0 | 0.0 | 2.0 | 0.0 | 0.0 |
| 3 | 1.8 | 0.6 | 2.6 | 1.4 | 2.6 |
| 4 | 2.6 | 2.6 | 2.6 | 2.6 | 2.6 |
| 5 | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 |

![](img/348dec8ddc487993d0c40a0ca5a9ab74_114_0.png)

为了说明这一点，我们首先使用图来可视化该问题，参见图 4.1a，其中：

-   左侧的节点代表家庭；
-   右侧的节点代表桌子；
-   每个从左到右的箭头都带有一个数字，表示弧 $(f,t)$ 的容量，即家庭 $f$ 最多可以有多少成员被分配到桌子 $t$（这等于 $k_{\max}$）。

如果我们将每个家庭视为“人员供应”，每张桌子视为“人员需求”，那么我们可以将原始任务重新表述为：将人员从家庭 $f$ 发送到桌子 $t$，使得每个人都被分配到某张桌子，桌子的容量得到遵守，并且没有桌子获得超过 $k_{\max} = 3$ 名来自同一家庭的成员。

通过在图 4.1a 中添加两个节点，我们可以将问题表述为一个略有不同的流问题，其中所有问题参数都体现为弧容量；参见图 4.1b。在这样的网络中，考虑从**源节点**“门”向**目标节点**“座位”发送资源的问题，其限制条件是：对于任何既不是起点也不是目标的节点，流入和流出的流量之和相等（**平衡约束**）。如果存在一个满足弧容量的流，并且源节点的流出总量等于人员总数，即 $\sum_{f \in F} m_f$，则意味着存在一个满足我们要求的家庭-桌子分配方案。

因此，如果我们最大化通过“门”并到达“座位”的总流量，并且该流量与人员总数匹配，那么问题就解决了。尽管这听起来并不令人印象深刻，但这意味着它可以被视为一个著名的最大流问题的特例，对于该问题存在比通用 LO 求解器高效得多的算法。其中一种算法是 Bellman-Ford 算法，在以下代码中使用 Python 包 `networkx` 隐式调用。

```python
def model_as_network(members, capacity, kmax):
    families = [f"f{i}" for i in range(len(members))]
    tables = [f"t{j}" for j in range(len(capacity))]

    G = nx.DiGraph()
    G.add_edges_from([("door", f, {"capacity": n}) for f, n in zip(families, members)])
    G.add_edges_from([(f, t) for f in families for t in tables], capacity=kmax)
    G.add_edges_from([(t, "seat", {"capacity": n}) for t, n in zip(tables, capacity)])

    return G

members = [6, 8, 2, 9, 13, 1]
capacity = [8, 8, 10, 4, 9]
G = model_as_network(members, capacity, kmax=3)
flow_value, flow_dict = nx.maximum_flow(G, "door", "seat")
```

在图 4.2 中，我们展示了使用各种 MILO 求解器和 Bellman-Ford 算法求解随机生成的、规模递增的家庭-桌子问题实例的平均运行时间。认识到我们正在处理的优化问题属于一个特定的问题类别，并且有专门的算法可用，可以带来数量级更快的求解时间，尤其是对于大规模实例。

在前面的例子中，我们遇到了一个可以轻松建模为网络问题的优化问题。通常，一个网络 $G = (V,E)$ 是一个由一组**节点** $V$ 和一个**有向弧**或**无向边**集合 $E \subseteq V \times V$ 组成的图（这是我们从现在开始将遵循的命名约定）。从节点 $i$ 到节点 $j$ 的有向弧表示为 $(i,j)$。边通常具有相关的成本和/或容量。如果我们决定使用有向弧，流量总是非负的，但可能被要求是整数或不是（取决于具体应用）。类似地，如果我们使用无向边 $(i,j)$ 等同于 $(j,i)$，我们可以设定约定：该边上的正流量对应于从 $i$ 到 $j$ 的流量，负流量对应于从 $j$ 到 $i$ 的流量。网络是建模各种问题的强大概念，通常与流、匹配或分配相关。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_116_0.png)

**图 4.2** 使用网络公式（使用 networkx 内置函数）与标准 MILO 公式（使用 CBC、HiGHS 和 Gurobi 求解器）的求解时间（以秒为单位）。水平轴：家庭成员和桌子对的数量。

> **示例 4.2（运输物流——最小成本流问题）** 在物流优化的背景下，一家公司旨在确定从其生产设施向整个大陆的零售地点运输货物的最具成本效益的策略。这个问题可以自然地使用图来表述。该网络的每个节点 $j \in V$ 代表一个制造工厂、一个配送中心或一个零售点。相应地，节点 $j$ 的特征是具有供应量 $b_j > 0$、需求量 $b_j < 0$，或者仅作为转运点，$b_j = 0$。每条有向弧 $(i,j) \in E$ 代表地点 $i$ 和 $j$ 之间的一种可能的运输方式（铁路、航空、公路），具有相关的最大容量 $u_{ij} \ge 0$ 和使用边 $(i,j)$ 发送每单位货物的成本 $c_{ij} \ge 0$。请注意，同一对节点 $(i,j)$ 之间可能存在多条边，用于建模这些地点之间可用的不同运输方式，每种方式都有特定的成本和最大容量。我们参考图 4.3 查看其中一个图的小型实例。

对于每条边 $(i,j) \in E$，我们引入一个决策变量 $x_{ij} \ge 0$，描述通过边 $(i,j) \in E$ 从节点 $i$ 发送到节点 $j$ 的非负货物量。这些量通常被称为**流量**。最小成本流问题旨在找到一组流量 $\{x_{ij}\}_{(i,j)\in E}$，使得通过网络的成本最小，同时满足可用供应以满足需求。它可以表述如下：

$$\min \sum_{(i,j)\in E} c_{ij}x_{ij} \quad (4.3a)$$

$$\text{s.t.} \sum_{i\in V: (i,j)\in E} x_{ij} - \sum_{i\in V: (j,i)\in E} x_{ji} = b_j, \quad \forall j \in V \quad (4.3b)$$

$$0 \le x_{ij} \le u_{ij}, \quad \forall (i,j) \in E. \quad (4.3c)$$

方程 (4.3b) 是关键约束，通常称为**流量守恒**或**流量平衡**约束，表达了到达节点的货物净余额为零的事实。

#### 4.1 引言

节点 $j$ 的流入量减去流出量应恰好等于为该节点设定的供需量 $b_j$。

以下代码片段在 Pyomo 中为一个小型网络实例实现了最小费用流问题。

```python
network_fig4 = {
    "nodes": {
        "a": {"b": 1},
        "b": {"b": 0},
        "c": {"b": 0},
        "d": {"b": 2},
        "e": {"b": -2},
        "f": {"b": 0},
        "g": {"b": -1},
        "h": {"b": 0},
    },
    "edges": {
        ("a", "b"): {"u": 2, "c": 3},
        ("a", "c"): {"u": 2, "c": 1},
        ("a", "d"): {"u": 3, "c": 2},
        ("b", "e"): {"u": 1, "c": 1},
        ("c", "b"): {"u": 2, "c": 1},
        ("c", "e"): {"u": 2, "c": 4},
        ("c", "d"): {"u": 1, "c": 1},
        ("d", "g"): {"u": 3, "c": 2},
        ("d", "f"): {"u": 2, "c": 3},
        ("c", "f"): {"u": 2, "c": 1},
        ("f", "e"): {"u": 2, "c": 4},
        ("g", "f"): {"u": 1, "c": 8},
        ("f", "h"): {"u": 3, "c": 2},
        ("e", "h"): {"u": 2, "c": 2},
        ("g", "h"): {"u": 2, "c": 0},
    },
}
```

```python
def mincostflow(network):
    model = pyo.ConcreteModel("Minimum cost flow")

    model.x = pyo.Var(network["edges"], domain=pyo.NonNegativeReals)

    @model.Objective(sense=pyo.minimize)
    def objective(m):
        return sum(data["c"] * m.x[e] for e, data in
                   network["edges"].items())

    @model.Expression(network["nodes"])
    def incoming_flow(m, j):
        return sum(m.x[i, j] for i in network["nodes"] if (i, j) in network["edges"])

    @model.Expression(network["nodes"])
    def outgoing_flow(m, j):
        return sum(m.x[j, i] for i in network["nodes"] if (j, i) in network["edges"])

    @model.Constraint(network["nodes"])
    def flow_conservation(m, j):
        return m.outgoing_flow[j] - m.incoming_flow[j] == network["nodes"][j]["b"]

    @model.Constraint(network["edges"])
    def flow_upper_bound(m, *e):
        return m.x[e] <= network["edges"][e]["u"]

    return model

model = mincostflow(network)
SOLVER.solve(model)
```

网络问题有何特别之处？首先，它们使我们能够以一种便捷的方式可视化和构建优化问题及其约束。一个典型的网络问题包含以下组成部分：

- 一个（有向或无向）图，包含：
  - 弧/边，具有容量的上下界，并为每条弧/边分配一个单位成本；
  - 节点，被分配了供需量（通常我们用正数表示供应，负数表示需求）；
- 决策变量，最常对应于沿弧/边的流量，但也可能存在与节点相关的决策变量，例如，在涉及节点处产品制造并进一步沿弧分配的问题中。

这是一个非常便捷的建模和思考问题的框架，但这并非网络问题的唯一优势。

正如在示例 4.1 中已经看到的，在网络问题中常见的某些条件下，我们可以获得混合整数线性优化问题的整数解，而*无需*明确要求这一点，也*无需*借助分支定界或割平面算法。正如在示例 4.1 中，我们求解了当前问题的线性松弛，仍然得到了整数解。此外，对于某些网络问题，我们可以设计出比使用线性优化公式求解更快的专用算法，这在示例 4.1 中也得到了说明。

因此，利用网络结构是有意义的，而且通常可以将一个建模为网络的问题转化为一个属于经过充分研究的网络问题的等价问题。本章剩余部分的结构如下：首先，在 4.2 节中，我们引入全单模性的概念——这是等式约束集的一个性质，它允许我们在不失去最优解整数性的情况下忽略整数性约束。接下来，在 4.3 节中，我们构建一个已知网络问题的目录，研究它们的计算难度，并展示它们的结构如何常常意味着全单模性成立。

#### 4.2 全单模矩阵与解的整数性

我们首先引入全单模矩阵的基本概念。

**定义 4.1** 一个 $m \times n$ 矩阵 $A$ 被称为**全单模的 (TU)**，如果对于 $k \in \{1, \dots, \min\{n, m\}\}$，$A$ 的每个 $k \times k$ 子矩阵的行列式都等于 $-1$、$0$ 或 $1$。

这个性质足以立即判断给定线性优化问题的最优解是否为整数，如下命题所示。

**命题 4.1** *考虑如下形式的线性优化问题*

$$\begin{aligned}
\min \quad & c^\top x \\
\text{s.t.} \quad & Ax \geq b \\
& x \geq 0.
\end{aligned}$$

*如果约束矩阵 $A$ 是全单模的，并且向量 $b$ 具有整数分量，那么任何最优解 $x^*$ 的分量都是整数。*

认识到当前的混合整数线性优化问题具有全单模约束矩阵的优势在于，我们可以将其作为线性优化问题来求解，忽略整数性约束，因为我们保证最优解（如果存在）具有整数分量。

当然，使用定义来检查矩阵的全单模性通常是一项繁琐的任务。然而，存在简单的准则来检查约束矩阵 $A$ 是否是全单模的。我们现在不加证明地提供两个此类充分（但非必要）条件的例子。

*全单模矩阵的准则 1：* 一个 $m \times n$ 矩阵 $A$ 是全单模的，如果*所有*以下陈述都成立：

- 对于所有 $i \in \{1, \dots, m\}$ 和 $j \in \{1, \dots, n\}$，$a_{ij} \in \{-1, 0, 1\}$；
- $A$ 的每一列最多包含两个非零元素；
- 存在行集 $\{1, \dots, m\}$ 的一个划分 $(P, Q)$，使得对于所有 $j \in \{1, \dots, n\}$，$\sum_{i \in P} a_{ij} = \sum_{i \in Q} a_{ij}$。

*全单模矩阵的准则 2：* 一个 $m \times n$ 矩阵 $A$ 是全单模的，如果其所有元素都在 $\{-1, 0, 1\}$ 中，并且每列最多有一个 $-1$ 和一个 $1$。

请注意，我们陈述命题 4.1 时使用的是标准形式的问题，这要求目标函数为“最小化”，约束为 $\le$，并且所有变量非负。我们已经知道所有线性优化问题都可以重写为等价的这种形式。那么，了解在此类问题“重写”中使用的典型操作也保持全单模性是有帮助的。换句话说，如果最终的标准问题在不要求整数性的情况下产生整数解，那么无论其形式如何，“原始”问题也将如此。

**命题 4.2** *如果 $A$ 是一个全单模矩阵，那么以下操作保持全单模性：*

- *从 $A$ 中删除行或列；*
- *重新排列 $A$ 的行或列；*
- *在 $A$ 中引入现有行或列的副本；*
- *在 $A$ 中引入单位向量或零向量作为行或列；*
- *将 $A$ 的整行或整列乘以 $-1$；*
- *取 $A$ 的转置；*
- *取 $A$ 的逆（仅当 $A$ 是方阵且其行列式非零时）。*

基于所有这些结果，人们可能会倾向于认为，例如，组合矩阵 $[A_1 | A_2]$（通过将两个矩阵的列并排放置到一个矩阵中获得）在 $A_1$ 和 $A_2$ 都是全单模时也是全单模的。然而，这通常并不成立，并且很容易找到反例。

> **示例 4.3（晚宴座位安排——矩阵的全单模性）** 让我们应用命题 4.2 中概述的操作来验证问题 (4.1) 的全单模性。为此，我们需要分析用于将此问题表述为标准形式的矩阵 $A$ 和向量 $x$。让我们将所有决策变量组合成一个长向量：

$$x = [x_{1,1}, \dots, x_{1,n_T}, x_{2,1}, \dots, x_{2,n_T}, \dots, x_{n_F,1}, \dots, x_{n_F,n_T}]^\top.$$

接下来讨论约束条件，我们可以将“桌子容量约束”改写为

$$-\sum_{f} x_{ft} \geq -c_t, \quad \forall t \in T$$

而“每个家庭的所有成员都必须有座位”这一等式约束可以拆分为两个不等式约束，两者共同确保等式成立：

$$\sum_{t} x_{ft} \geq m_f, \quad \forall f \in F$$
$$-\sum_{t} x_{ft} \geq -m_f, \quad \forall f \in F.$$

由于非负性约束在标准形式中已单独处理，剩下的唯一需要改写的约束是“每个家庭在每张桌子的人数不超过$k$人”，可改写为

$$-x_{ft} \geq -k$$

通过在矩阵$A$的相应位置填入0、$-1$和1，我们可以将问题的所有约束改写为

$$\left[\begin{array}{ccccccccccc}
-1 & -1 & \dots & -1 & & & & & & & \\
& & & & -1 & -1 & \dots & -1 & & & \\
\vdots & & & & & & & & \vdots & & \\
& & & & & & \dots & -1 & -1 & \dots & -1 \\
1 & & & 1 & & & \dots & 1 & & & \\
\vdots & & & & & & & & \vdots & & \\
& 1 & & & 1 & \dots & & & \dots & 1 & \\
-1 & & & -1 & & & \dots & -1 & & & \\
\vdots & & & & & & & & \vdots & & \\
& -1 & & & -1 & \dots & & & \dots & -1 & \\
-1 & & & & & \dots & & & & \\
\vdots & & & & & & & & \vdots & & \\
& & & & & & \dots & & \dots & -1 & \\
\end{array}\right] \boldsymbol{x} \geq \left[\begin{array}{c}
c_1 \\
c_2 \\
\vdots \\
c_{n_T} \\
m_1 \\
\vdots \\
m_{n_F} \\
-m_1 \\
\vdots \\
-m_{n_F} \\
-k \\
\vdots \\
-k \\
\end{array}\right]$$

向量$\boldsymbol{b}$的整数性直接由问题数据得出。因此，我们只需证明矩阵$A$具有全单模性（TU），而这乍看之下并不明显。

然而，最后的$n_F \times n_T$行是单位向量（除一个元素为1外其余全为零的向量）乘以$-1$。基于这一事实以及命题4.2中关于“引入单位向量作为行”和“将整行或整列乘以$-1$”是保持全单模性的操作的规则，我们知道可以将证明$A$的全单模性简化为证明一个不含这些行的更小矩阵的全单模性（如果该小矩阵是全单模的，那么大矩阵也是全单模的，因为添加这样的行不会改变全单模性状态）：

$$\begin{bmatrix} -1 & -1 & \dots & -1 & & & \dots & \\ & -1 & -1 & \dots & -1 & \dots & & \\ \vdots & & & & & & \vdots \\ & & & \dots & -1 & -1 & \dots & -1 \\ 1 & & 1 & & \dots & 1 & & \\ \vdots & & \vdots & & & & \vdots \\ & 1 & & 1 & \dots & & \dots & 1 \\ -1 & & -1 & & \dots & -1 & & \\ \vdots & & \vdots & & & & \vdots \\ & -1 & & -1 & \dots & & \dots & -1 \end{bmatrix}$$

现在，最后一组行（含$-1$元素的行）是它们前面那组行的副本乘以$-1$。再次利用命题4.2，特别是关于“引入给定行的副本”和“将整行或整列乘以$-1$”的规则，我们可以将研究范围限定在移除这些行后得到的更小矩阵的全单模性上，即

$$\begin{bmatrix} -1 & -1 & \dots & -1 & & & \dots & \\ & -1 & -1 & \dots & -1 & \dots & & \\ \vdots & & & & & & \vdots \\ & & & \dots & -1 & -1 & \dots & -1 \\ 1 & & 1 & & \dots & 1 & & \\ \vdots & & \vdots & & & & \vdots \\ & 1 & & 1 & \dots & & \dots & 1 \end{bmatrix}$$

这个更小矩阵的所有元素都属于$\{-1,0,1\}$，且每列至多有一个$-1$和一个$1$，因此根据准则2，它是全单模的，从而原始矩阵$A$也是全单模的。这保证了线性优化算法足以找到晚宴座位问题的整数解。

上一个例子中的推理初看可能相当复杂。好消息是，以这种方式证明一个新遇到的网络问题的全单模性相当少见。实际上，更常见的做法是首先尝试检查新遇到的问题是否可以改写为一个已充分理解且其全单模性已确立的成熟网络问题。这种重构通常涉及一系列技巧，例如添加节点和弧，我们将在第4.3.9节详细阐述。

#### 4.3 建模与特殊网络问题

本章前面我们已经展示了晚宴座位问题可以轻松地重构为最大流问题。虽然这种转换最初可能显得多余且不必要，但它提供了显著的优势。最大流问题在学术文献中得到了极其广泛的研究，具有众多已确立的性质。因此，利用这些现有知识使我们能够站在前人的肩膀上，从而提高我们解决问题方法的效率和鲁棒性。特别是，对于成熟的网络问题，可能已有专门的算法在计算时间上优于线性优化求解器。建模和解决网络问题的艺术通常涉及将手头的问题归约为一个已知的、存在高效算法的问题。

在本节中，我们将介绍一系列著名的经典网络问题，并附上它们通常出现的现实场景。这个“画廊”将包括满足全单模性、易于处理的问题，以及已知缺乏此性质、更难解决的更具挑战性的问题。在每个例子中，我们将强调在将问题表述为线性优化问题后，相应的矩阵是否具有全单模性。此外，我们将指出手头的问题是否可以通过标准线性优化算法的更高效改编来解决，或者通过应用专门算法来解决。

最后，在第4.3.9节，我们将介绍一组操作和建模技巧，旨在促进将一个网络问题转换为另一个网络问题。

##### 4.3.1 最小费用流

我们从经典的**最小费用流问题**开始，这在例4.2中已经介绍过。这是一个典型的数学“原型问题”，正如我们将看到的，许多其他问题都可以归约到它。

为了分析该问题的全单模性，请注意(4.3b)中的流量守恒约束可以写成矩阵形式$Ax = b$。矩阵$A$的大小为$|E| \times |V|$，其每一列对应一个节点，每一行对应一条边。根据约束(4.3b)的精确表述，每一列包含一个$-1$和一个$+1$，分别对应于该有向弧的两个端点（源节点和目标节点）。因此，根据准则2，很容易得出矩阵$A$是全单模的。

对于这个特定问题，还有其他（甚至更高效的）算法，例如**网络单纯形算法**、**消圈算法**和**消割算法**。

##### 4.3.2 最短路径

有几种网络优化问题可以归约为最小费用流问题。第一个例子是在给定网络中寻找两个节点之间最短路径的问题。

假设给定一个网络$G = (V,E)$，其中每条边$(i,j) \in E$关联一个长度/旅行成本$c_{ij}$。对于任意一对起点$s \in V$和终点$t \in V$，**最短路径问题**旨在确定从$s$到$t$穿过网络的路径，使得所经过边的总长度最小。如图4.4所示。

作为线性优化模型，最短路径问题是最小费用流问题的一个特例。事实上，它可以使用单位边容量（即对每个$(i,j) \in E$，$u_{ij} = 1$）来表述为(4.3)，并选取

$$b_j = \begin{cases} 1, & \text{当 } j = s \\ -1, & \text{当 } j = t \\ 0, & \text{其他情况。} \end{cases}$$

![](img/348dec8ddc487993d0c40a0ca5a9ab74_124_0.png)

**图 4.4** 一个最小的最短路径问题实例，重构为最小费用流问题，其中我们从起点节点$a$向终点节点$f$发送一个单位的流量。最优解以蓝色高亮显示。

这一事实直接意味着最短路径问题从最小费用流问题继承了其约束矩阵的全单模性，因此最短路径问题的解也保证是整数解。

如前所述，有许多网络模型的最优解可以通过专用算法找到。对于具有非负边权重的最短路径问题，**Dijkstra算法**是首选的计算方法[Dij22]。它基于一个简单直观的事实：最短路径可以拼接，可以概括如下：

1.  设起始节点为节点1，目标节点为节点$n$。初始化一个节点列表及其临时标签（标签 = 迄今为止找到的最短距离）$s_1 = 0$，$s_i = +\infty$，$i \neq 1$。
    将所有节点索引$1, \dots, n$放入集合$\mathcal{S} = \{1, \dots, n\}$中。
2.  当$\mathcal{S}$中$s_i$最低的节点$i$不是节点$n$时，重复：
    从$\mathcal{S}$中移除$i$。从现在起，标签$s_i$变为永久标签——从1到$i$的路径长度无法再缩短。对于所有存在弧$(i, j)$的$j$，更新其对应的临时标签为
    $$s_j := \min\{s_j, s_i + c_{ij}\}.$$
3.  从1到$n$的最短路径长度为$s_n$。一个简单的回溯算法可以恢复该路径：初始化路径为$n$，然后将满足$s_i + c_{ij} = s_j$的节点$i$前置到路径中（其中$j$是最近添加到路径的节点），直到最终添加节点1。

该算法可以在与图中节点数$n$的平方成比例的操作次数内找到从1到任何节点的最短路径，我们将其记为$\mathcal{O}(n^2)$。这个符号表示存在一个常数$C$，使得对于任何图，总步数都小于或等于$Cn^2$。

#### 4.3 建模与特殊网络问题

**示例 4.4（Dijkstra 算法图解）** 我们将展示 Dijkstra 算法在寻找图 4.5 所示小型网络实例中从节点 *a* 到节点 *c* 最短路径时的运行过程。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_125_0.png)

我们从算法的步骤 1 开始。由于我们从节点 *a* 出发，可以给 *a* 标记为 0，这意味着从 *a* 到 *a* 的最短路径长度为 0，并给所有其他节点标记为 $+\infty$，这意味着我们尚无从 *a* 到它们的最短距离估计。

我们使用图 4.6 来描述算法的步骤 2。

由于 *a* 现在具有最低的临时标记，我们将其设为永久标记，并扫描从 *a* 可达的节点，如图 4.6a 所示。对于每个这样的节点，我们将标记更新为当前值与当前节点（永久）标记加上相应弧长度之和的最小值。因此，*b* 获得标记 $10 = 0 + 10$，*d* 获得标记 $5 = 0 + 5$。其他节点保留其 $+\infty$ 标记。

接下来，具有最低临时标记的节点是 *d*。我们将其设为永久标记并扫描其后继节点，即 $\{b, c, e\}$，更新它们的标记；参见图 4.6b。

在算法步骤 2 的下一次迭代中，具有最低临时标记的节点是 *e*。如图 4.6c 所示，我们将此标记设为永久标记并扫描 *e* 的后继节点，更新它们的标记。显然，已经具有永久标记的节点（如 *a*）会被跳过，因为它们的标记必然低于更新后的值。

按照这种方式继续，我们最终在图 4.6d 中为节点 *c* 标记了一个永久标记，表示最短距离为 9。

算法后续步骤中标记的值汇总在表 4.3 中，其中每一行增加一个永久标记，并列出该时刻的标记。

表格的最后一行列出了最终的标记值。在我们的小型示例中，所有标记都变成了永久标记，但这并非必然情况，因为算法在目的地获得永久标记时即终止。

表 4.3 标记更新汇总。

| 节点 | a | b | c | d | e |
|---|---|---|---|---|---|
| | 0 | | | | |
| a | 0 | 10 | | 5 | |
| d | | 8 | 14 | 5 | 7 |
| e | | 8 | 13 | | 7 |
| b | | 8 | 9 | | |
| c | | | 9 | | |
| | 0 | 8 | 9 | 5 | 7 |

根据最后的标记值和图 4.6 中的原始网络，我们可以恢复路径为 $[a, d, b, c]$，长度为 $5 + 3 + 1 = 9$（参见图 4.7）。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_126_0.png)

![](img/348dec8ddc487993d0c40a0ca5a9ab74_126_1.png)

![](img/348dec8ddc487993d0c40a0ca5a9ab74_126_2.png)

![](img/348dec8ddc487993d0c40a0ca5a9ab74_126_3.png)

图 4.6 为永久标记节点 $c$ 从而找到从 $a$ 到 $c$ 最短路径所需的四次步骤 2 重复。颜色较深的节点具有永久标记，改进后的标记显示在括号中。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_127_0.png)

##### 4.3.3 运输问题

示例 4.2 中最小成本流问题的一个更简单版本是基本运输问题，其中仅存在从供应节点到需求节点的直接弧。考虑 $n$ 个供应商，其库存量为 $s_1, \dots, s_n \ge 0$，以及 $m$ 个需求点，其库存需求为 $d_1, \dots, d_m \ge 0$。将一单位库存从供应商 $i$ 运输到需求点 $j$ 的成本为 $c_{ij} \ge 0$。运输问题旨在以最具成本效益的方式分配可用库存以满足需求。

这个**运输问题**可以重新表述为图 4.8 所示的加权二分网络 $G = (V,E)$ 上的最小成本流问题。更具体地说，我们

![](img/348dec8ddc487993d0c40a0ca5a9ab74_127_1.png)

考虑两种类型的节点，供应节点和需求节点，并将节点集定义为 $V = \{s_1, \dots, s_n, d_1, \dots, d_m\}$。然后，我们仅在每个供应节点和每个需求节点之间绘制有向边，得到边集 $E = \{(s_i, d_j) : i \in \{1, \dots, n\}, j \in \{1, \dots, m\}\}$。

这个运输问题可以作为网络 $G = (V, E)$ 上最小成本流问题的一个实例来求解，其中我们为 $i \in \{1, \dots, n\}$ 设置 $b_{s_i} = s_i$，为 $j \in \{1, \dots, m\}$ 设置 $b_{d_j} = -d_j$，并且对所有 $(i, j) \in E$ 设置容量 $u_{ij} = \infty$（如果没有运输限制）。因此，运输问题继承了全单模性性质。

由于其特殊的二分结构，运输问题也可以用专门的算法求解，例如 $(\alpha, \beta)$ 算法，该算法等价于单纯形法，但在每一步都利用二分结构以实现最高效率。

> **示例 4.5（汽油配送）** YaYa Gas-n-Grub 是一家在美国销售汽油和便利商品的区域便利店网络的特许经营商和运营商。每家商店由 YaYa Gas-n-Grub 的特许经营商独立拥有，他们向特许经营商支付服务费。汽油由当前供应商通过卡车从区域配送站运送。每辆卡车运送 8000 加仑，每次配送固定费用为 700 美元，或每加仑 0.0875 美元。
>
> 特许经营商渴望降低配送成本以提高利润。YaYa Gas-n-Grub 决定接受其他配送站 A 和 B 的提议，为特许经营运营商供应汽油。他们没有采用每次配送的固定费用，而是提出了基于位置的定价。由于他们已有现有客户，A 和 B 只能分别为新客户提供有限数量的汽油，总计分别为 100,000 和 80,000 加仑。新供应商与当前供应商的唯一区别在于配送费用。
>
> YaYa Gas-n-Grub 的运营商希望以最小化特许经营商成本的方式分配汽油配送（参见表 4.4）。

表 4.4 *每个特许经营商记录的需求及其各自的汽油配送价格（美分/加仑）。*

| 特许经营商 | 需求 | 当前供应商（可用 500,000） | A 站（可用 100,000） | B 站（可用 80,000） |
| :--- | :--- | :--- | :--- | :--- |
| Alice | 30,000 | 8.75 | 8.3 | 10.2 |
| Badri | 40,000 | 8.75 | 8.1 | 12.0 |
| Cara | 50,000 | 8.75 | 8.3 | 100.0 |
| Dan | 80,000 | 8.75 | 9.3 | 8.0 |
| Emma | 30,000 | 8.75 | 10.1 | 10.0 |
| Fujita | 45,000 | 8.75 | 9.8 | 10.0 |
| Grace | 80,000 | 8.75 | 100.0 | 8.0 |
| Helen | 18,000 | 8.75 | 7.5 | 10.0 |

我们引入决策变量 $x_{d,s} \ge 0$，其中下标 $d \in 1, \dots, n_d$ 指配送目的地，下标 $s \in 1, \dots, n_s$ 指来源地。$x_{d,s}$ 的值是从来源地 $s$ 运送到目的地 $d$ 的汽油量。

给定从 $d$ 到 $s$ 运送一单位汽油的成本率 $r_{d,s}$，目标是在满足所有目的地 $D_d$ 的需求要求和所有来源地 $S_s$ 的供应约束的前提下，最小化从来源地到目的地运输汽油的总成本。用数学语言，我们可以将完整问题写为

$$\min \sum_{d=1}^{n_d} \sum_{s=1}^{n_s} r_{d,s} x_{d,s}$$
$$\text{s.t.} \sum_{s=1}^{n_s} x_{d,s} = D_d, \quad \forall d = 1, \dots, n_d \quad (\text{需求约束})$$
$$\sum_{d=1}^{n_d} x_{d,s} \leq S_s, \quad \forall s = 1, \dots, n_s \quad (\text{供应约束})$$
$$x_{d,s} \geq 0, \quad \forall d = 1, \dots, n_d, s = 1, \dots, n_s.$$

下面的 Pyomo 模型是该数学模型的实现，解决方案显示在表 4.5 和图 4.9 中。为了可读性，集合和索引已用更具描述性的符号指定。

表 4.5 最优汽油配送详情及相应节省。

| | A 站 | B 站 | 当前供应商 | 当前成本 | 新成本 | 节省 |
|---|---|---|---|---|---|---|
| Alice | 30,000 | 0 | 0 | 2625.0 | 2490.0 | 135.0 |
| Badri | 40,000 | 0 | 0 | 3500.0 | 3240.0 | 260.0 |
| Cara | 12,000 | 0 | 38,000 | 4375.0 | 4321.0 | 54.0 |
| Dan | 0 | 20,000 | 0 | 1750.0 | 1600.0 | 150.0 |
| Emma | 0 | 0 | 30,000 | 2625.0 | 2625.0 | 0.0 |
| Fujita | 0 | 0 | 45,000 | 3937.5 | 3937.5 | 0.0 |
| Grace | 0 | 60,000 | 20,000 | 7000.0 | 6550.0 | 450.0 |
| Helen | 18,000 | 0 | 0 | 1575.0 | 1350.0 | 225.0 |

![](img/348dec8ddc487993d0c40a0ca5a9ab74_129_0.png)

#### 4.3 建模与特殊网络问题

```python
rates = pd.DataFrame(
    [
        ["Alice", 8.3, 10.2, 8.75],
        ["Badri", 8.1, 12.0, 8.75],
        ["Cara", 8.3, 100.0, 8.75],
        ["Dan", 9.3, 8.0, 8.75],
        ["Emma", 10.1, 10.0, 8.75],
        ["Fujita", 9.8, 10.0, 8.75],
        ["Grace", 100, 8.0, 8.75],
        ["Helen", 7.5, 10.0, 8.75],
    ],
    columns=["Destination", "Terminal A", "Terminal B", "Current Supplier"],
).set_index("Destination")
```

```python
demand = pd.Series(
    {
        "Alice": 30000,
        "Badri": 40000,
        "Cara": 50000,
        "Dan": 20000,
        "Emma": 30000,
        "Fujita": 45000,
        "Grace": 80000,
        "Helen": 18000,
    },
    name="demand",
)
```

```python
supply = pd.Series(
    {"Terminal A": 100000, "Terminal B": 80000, "Current Supplier": 500000},
    name="supply",
)
```

```python
def transport(supply, demand, rates):
    m = pyo.ConcreteModel("Gasoline distribution")

    m.SOURCES = pyo.Set(initialize=rates.columns)
    m.DESTINATIONS = pyo.Set(initialize=rates.index)

    m.x = pyo.Var(m.DESTINATIONS, m.SOURCES, domain=pyo.NonNegativeReals)

    @m.Param(m.DESTINATIONS, m.SOURCES)
    def Rates(m, dst, src):
        return rates.loc[dst, src]

    @m.Objective(sense=pyo.minimize)
    def total_cost(m):
        return sum(
            m.Rates[dst, src] * m.x[dst, src] for dst, src in
            m.DESTINATIONS * m.SOURCES
        )

    @m.Expression(m.DESTINATIONS)
    def cost_to_destination(m, dst):
        return sum(m.Rates[dst, src] * m.x[dst, src] for src in m.SOURCES)

    @m.Expression(m.DESTINATIONS)
    def shipped_to_destination(m, dst):
        return sum(m.x[dst, src] for src in m.SOURCES)

    @m.Expression(m.SOURCES)
    def shipped_from_source(m, src):
        return sum(m.x[dst, src] for dst in m.DESTINATIONS)

    @m.Constraint(m.SOURCES)
    def supply_constraint(m, src):
        return m.shipped_from_source[src] <= supply[src]

    @m.Constraint(m.DESTINATIONS)
    def demand_constraint(m, dst):
        return m.shipped_to_destination[dst] == demand[dst]

    m.dual = pyo.Suffix(direction=pyo.Suffix.IMPORT)

    return m

m = transport(supply, demand, rates / 100)
SOLVER.solve(m)
```

旧的配送总成本为 313,000/8000 · 700 = $27,387.50，而采用新合同后成本仅为 $26,113.50。

**示例 4.6（共享单车系统再平衡）** 考虑以下由共享单车网络再平衡问题引发的简化问题。考虑一个有向图 $G = (V, E)$，其中节点是共享单车站点，站点 $i$ 和 $j$ 之间的有向边表示可以以单位成本 $c_{ij}$ 将自行车从站点 $i$ 重新分配到站点 $j$。自行车再平衡问题的目标是以最具成本效益的方式重新分配自行车以满足需求。设 $x_{ij}$ 为描述从自行车站点 $i$ 运输到自行车站点 $j$ 的自行车数量的决策变量。假设每个自行车站点 $i$ 当前有 $b_i \ge 0$ 辆自行车，预测需求为 $d_i \ge 0$ 辆自行车。如果自行车总可用量等于预测的总自行车需求，即 $\sum_{i \in V} b_i = \sum_{i \in V} d_i$，那么我们可以建立以下混合整数线性规划问题：

$$
\begin{aligned}
\min \quad & \sum_{(i,j) \in E} c_{ij} x_{ij} \\
\text{s.t.} \quad & b_i + \sum_{j:(j,i) \in E} x_{ji} - \sum_{j:(i,j) \in E} x_{ij} = d_i, \quad \forall i \in V \\
& x_{ij} \in \mathbb{Z}_+, \quad \forall (i,j) \in E.
\end{aligned}
$$

等式约束规定，在每个节点处，通过计算该节点的“净自行车平衡”来满足需求，该平衡考虑了初始自行车数量以及自行车的流入和流出。在此公式中，共享单车再平衡问题是运输问题的一个特例。

如果预测的总需求大于自行车总可用量，我们可以为每个节点 $i$ 引入一个非负整数变量 $\delta_i$，描述该节点未满足的需求。然后，我们通过在目标函数中添加一个额外的惩罚项，试图找到一个尽可能满足预测需求的解决方案。该变体可以表述如下：

$$
\begin{aligned}
\min \quad & \sum_{(i,j) \in E} c_{ij} x_{ij} + \sum_{i \in V} \alpha_i \delta_i \\
\text{s.t.} \quad & b_i + \sum_{j:(j,i) \in E} x_{ji} - \sum_{j:(i,j) \in E} x_{ij} = d_i - \delta_i, \quad \forall i \in V \\
& x_{ij} \in \mathbb{Z}_+, \quad \forall (i,j) \in E \\
& \delta_i \in \mathbb{Z}_+, \quad \forall i \in V.
\end{aligned}
$$

##### 4.3.4 最大权重二部图匹配

**最大权重二部图匹配问题**考虑两个基数相同的集合 $I$ 和 $J$，并希望将每个 $i \in I$ 与恰好一个 $j \in J$ 配对，以及配对 $i$ 和 $j$ 的成本。指派问题的两个例子是：(i) 将具有不同费率/技能的工人/代理分配给不同的任务，或 (ii) 将请求出租车的客户分配给特定的出租车司机。

这个问题可以建模为最小成本流问题，方法是再次采用一个二部图网络，其中 $V = I \cup J$，$E = \{(i,j) : i \in I, j \in J\}$，并为 $i \in I$ 设置 $b_i = 1$，为 $j \in J$ 设置 $b_j = -1$，并且对所有 $(i,j) \in E$ 设置 $u_{ij} = 1$。这种转换如图 4.10 所示。因为得到的矩阵是全单模矩阵，所以存在一个仅由 0 和 1 组成的最优整数解，这给出了我们期望的指派。

##### 4.3.5 最大流与最小割

**最大流问题（max-flow problem）**是另一个基础的“母问题”，许多其他网络优化问题都可以归结为该问题。在这个特定问题中，目标不是最小化与流相关的成本，而是最大化流本身的大小。

考虑一个网络 $G = (V, E)$，其中有一个源点 $s \in V$ 和一个汇点 $t \in V$，并且边 $(i, j) \in E$ 具有容量 $u_{ij} \ge 0$。目标是在不超过边容量的情况下，尽可能多地从源点向汇点发送流。这个问题可以通过向 $E$ 添加边 $(t, s)$ 来建模为最小成本流问题，得到一个新的边集 $\tilde{E}$，为所有 $i \in V$ 设置 $b_i = 0$，并取 $c_{ts} = -1$，对于 $(i, j) \in \tilde{E} \setminus \{(t, s)\}$ 取 $c_{ij} = 0$。为完整起见，该公式可以重写为

$$
\begin{aligned}
\max \quad & x_{ts} \\
\text{s.t.} \quad & \sum_{i:(j,i)\in\tilde{E}} x_{ji} - \sum_{i:(i,j)\in\tilde{E}} x_{ij} = 0, \quad \forall j \in V \\
& 0 \le x_{ij} \le u_{ij}, \quad \forall (i,j) \in \tilde{E},
\end{aligned}
$$

其中我们假设 $u_{ts}$ 是一个非常大的数 $M$，这样该边的容量就不会成为最大化流的障碍。

与此问题对应的约束矩阵是全单模的，因为约束可以重写为

$$
\begin{bmatrix} A & 0_{|E|^2} \\ I_{|E|} & I_{|E|} \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} 0 \\ u \end{bmatrix},
$$

其中 $y$ 是一个额外的 $|E|$ 维非负决策变量向量，用于强制执行容量约束。我们使用符号 $0_n$ 和 $I_n$ 分别表示大小为 $n$ 的全零矩阵和大小为 $n$ 的单位矩阵；参见附录 A。这种扩展矩阵的全单模性源于最短路径问题中 $A$ 的论证，然后通过引入单位向量作为额外的行和列来获得大矩阵（这些都是保持全单模性的操作）。

最大流问题的“镜像”是**最小割问题（min-cut problem）**，其目标是找到 $V$ 的一个最佳特定划分，称为**割**，将其划分为两个不相交的集合 $V_s$ 和 $V_t$，使得 $s \in V_s$，$t \in V_t$，$V_s \cap V_t = \emptyset$，且 $V_s \cup V_t = V$。割 $(V_s, V_t)$ 的容量定义为从 $V_s$ 到 $V_t$ 的边的容量之和，即

##### 4.3.6 最大匹配

$c(V_s, V_t) = \sum_{(i,j) \in E: i \in V_s, j \in V_t} u_{ij}$。

目标是找到一个容量最小的割，最小割问题可以表述如下：

$$
\begin{aligned}
\min \quad & \sum_{(i,j) \in E} u_{ij}x_{ij} \\
\text{s.t.} \quad & x_{ij} \ge y_j - y_i, \quad \forall (i,j) \in E \\
& y_s = 0 \\
& y_t = 1 \\
& x_{ij} \ge 0, \quad \forall (i,j) \in E \\
& y_i \in \mathbb{B}, \quad \forall i \in V.
\end{aligned}
$$

在最优解中，如果 $i \in V_s$，则 $y_i = 0$；如果 $i \in V_t$，则 $y_i = 0$；而变量 $x_{ij}$ 在存在从 $i \in V_s$ 到 $j \in V_t$ 的边时等于 1。

可以证明，在没有整数约束的情况下，最小割问题是最大流问题的（一种重新表述的）对偶问题。此外，众所周知，对于给定的网络和容量，这两个问题具有相同的最优目标值。两个问题都存在高效的专用算法，例如福特-富尔克森算法。

最后，以下结果是一个著名的定理，它是该线性网络优化问题中强对偶定理的一个特例。

**定理 4.1（最大流最小割定理）** *从源点到汇点的最大流量等于最小割中边的总权重，即，如果移除这些边，将使源点与汇点断开连接的最小边总权重。*

现在考虑最大流问题的一个特例，即**最大匹配问题**，其目标是在给定图中识别出尽可能多的、由边连接的不同节点对。例如，当我们试图在考虑合适的捐赠者/接受者兼容性和捐赠意愿的同时，在潜在的肾脏捐赠者和接受者之间找到尽可能多的匹配时，就会出现最大匹配问题。

首先，我们介绍该问题的更简单版本，即处理二部图的情况，如图 4.11 所示。在二部图最大匹配问题中，给定两个集合 $I$ 和 $J$，边仅连接 $I$ 中的节点与 $J$ 中的节点，即 $E \subseteq I \times J$。匹配 $M \subseteq E$ 是一个边的子集，其中 $M$ 中没有两条边共享一个节点。目标是找到一个基数最大的匹配。在上述医疗保健的例子中，这对应于匹配肾脏捐赠者和合适的接受者。

二部图最大匹配问题可以通过添加一个连接到 $I$ 的源节点 $s$、一个从 $J$ 连接到的汇节点 $t$，并将所有边容量设置为 1，从而建模为最大流问题。另一方面，其混合整数线性优化（MILO）表述为

### 4 网络优化

$$
\begin{aligned}
\max \quad & \sum_{(i,j) \in E} x_{ij} \\
\text{s.t.} \quad & \sum_{i \in I: (i,j) \in E} x_{ij} \leq 1 \\
& \sum_{j \in J: (i,j) \in E} x_{ij} \leq 1 \\
& x_{ij} \in \mathbb{B}, \quad \forall (i,j) \in E.
\end{aligned}
$$

二部图匹配的约束矩阵是全幺模矩阵（TU），这意味着线性松弛的解是整数解。因此，我们可以用线性优化来解决这个问题。也存在一种称为**匈牙利算法**的专用算法。

该问题的一个更困难的通用版本是节点无法被划分为不相交集合 $I$ 和 $J$（使得 $E \subseteq I \times J$）的情况，如图 4.12 所示。

设 $A$ 为网络的**关联矩阵**，即 $A \subseteq \mathbb{B}^{|V| \times |E|}$，其中如果 $k \in \{i,j\}$，则 $a_{k,(i,j)} = 1$，否则 $a_{k,(i,j)} = 0$。其 MILO 表述为

$$
\begin{aligned}
\max \quad & \sum_{e \in E} x_e \\
\text{s.t.} \quad & A\mathbf{x} \leq 1, \\
& \mathbf{x} \in \mathbb{B}^{|E|}.
\end{aligned}
$$

在这种更一般的情况下，约束矩阵*不是*全幺模矩阵，线性松弛没有整数最优解。然而，通用匹配问题仍然可以使用专用算法（如**开花算法** [Sch03]）高效求解。

##### 4.3.7 旅行商问题

我们现在介绍一个重要的网络问题，其产生的约束矩阵通常不是全幺模矩阵，并且它是基于网络的优化中的“圣杯”问题之一。给定一组城市 $V$ 和城市 $i,j \in V$ 之间的距离 $c_{ij} \in \mathbb{R}$，**旅行商问题（TSP）** 确定访问每个城市恰好一次的最短路线。TSP 的一个表述为

$$
\begin{aligned}
\min \quad & \sum_{i \in V} \sum_{j \in V} c_{ij} x_{ij} \\
\text{s.t.} \quad & \sum_{i \in V} x_{ij} = 1, \quad \forall j \in V \\
& \sum_{j \in V} x_{ij} = 1, \quad \forall i \in V \\
& \sum_{i \in S, j \notin S} x_{ij} \geq 1, \quad \forall S \subseteq V \quad (4.6) \\
& x_{ij} \in \mathbb{B}, \quad \forall i,j \in V.
\end{aligned}
$$

注意，由于连通性约束 (4.6)（一种子回路消除形式），该表述具有指数级数量的约束。TSP 是 NP 难问题，目前没有已知的算法可以高效地解决一般情况。关于 TSP 的更多细节、其历史和当前技术现状，我们建议感兴趣的读者参考书籍 [App+07] 和网站 [Coo]。

##### 4.3.8 图着色

考虑一个无向图 $G = (V,E)$，它由一组节点 $V$ 和一组边 $E \subseteq V \times V$ 组成。$G$ 的**图着色**是为 $G$ 的顶点分配颜色，使得没有两个相邻顶点共享相同的颜色。**图着色问题**旨在找到任何这样的着色。除了找到一种着色外，人们可能还希望使用尽可能少的不同颜色。这个看似理论性的问题可以用来模拟现实生活中的情况，例如下面示例中说明的调度问题。

> **示例 4.7（考试安排作为图着色）** 在一所小型大学中，有一个适合考试的单一讲堂。考虑在同一周内有限的可用时间段中为每场考试选择时间段的问题。假设讲堂足够大，可以同时容纳任意数量的考试。由于许多课程由相同的学生选修，因此共享至少一名学生的两门课程的考试不能安排在同一个时间段。讲堂每次被分配用于考试的时间段都有一些与雇佣临时工作人员监考相关的间接成本。因此，目标是在遵守上述限制的同时，使用尽可能少的时间段。

这种情况可以建模为图着色问题。考虑一个无向图 $G = (V, E)$，其中各门课程由节点表示，当至少一名学生同时选修两门课程的考试时，两个节点之间就有一条边。每个节点必须被分配一种颜色，每种颜色代表一个不同的时间段。解决上述调度问题对应于找到一种使用尽可能少颜色的着色。

我们可以使用 MILO 将此问题表述如下。考虑 $K$ 种可能的颜色（时间段），并定义以下决策变量：

- $w_k \in \mathbb{B}, k = 1, \dots, K$，如果使用第 $k$ 种颜色（时间段），则等于 1；
- $x_{ik} \in \mathbb{B}, i \in V, k = 1, \dots, K$，如果节点（课程）$i$ 被分配第 $k$ 种颜色（时间段），则等于 1。

使用这些变量，我们可以将最小图着色问题表述为

$$
\begin{aligned}
\min \quad & \sum_{k=1}^K w_k \\
\text{s.t.} \quad & x_{ik} + x_{jk} \leq 1, \quad \forall (i,j) \in E, \forall k = 1, \dots, K \\
& x_{ik} \leq w_k, \quad \forall i \in V, \forall k = 1, \dots, K \\
& \sum_{i \in V} x_{ik} = 1, \quad \forall k = 1, \dots, K \\
& w_k \in \mathbb{B}, \quad \forall k = 1, \dots, K \\
& x_{ik} \in \mathbb{B}, \quad \forall i \in V, \forall k = 1, \dots, K.
\end{aligned}
$$

在这个表述中，目标函数试图最小化使用的颜色数量，而约束确保：(i) 两个相连的节点不共享相同的颜色，(ii) 只有正在使用的颜色 $k$ 才能被分配给节点 $i$，以及 (iii) 每个节点必须恰好被分配一种颜色。该问题的最优解被称为图 $G$ 的**色数**，对应于安排所有考试所需的时间段的最小数量（例如问题和解决方案见图 4.13）。

##### 4.3.9 建模技术

正如我们在前面的示例中已经看到的，为了将新问题“调整”为已知问题，人们设计了多种技巧。其中最常见的有：

-   修改/添加边。在网络中，边/弧可以被反转/添加，其容量和/或成本可以被设置/调整。例如，我们在示例4.1和图4.4中引入了额外的边。
-   拆分节点。一个节点 $v \in V$ 可以被拆分为两个节点 $v^+$ 和 $v^-$。所有边 $(v,w) \in E$ 现在都从 $v^-$ 出发，即对于所有 $(v,w) \in E$，有 $(v^-,w) \in \hat{E}$。边 $(w,v) \in E$ 指向 $v^+$：对于所有 $(w,v) \in E$，有 $(w,v^+) \in \hat{E}$。最后，添加一条新边 $(v^+,v^-)$。通过设置 $(v^+,v^-)$ 的容量，我们可以限制通过节点 $v$ 的流量（当将流量转换回原始图时）。我们在示例4.1中看到了这个技巧的应用。
-   添加节点。可以添加节点来模拟网络的特定特征。一个重要的特例是添加一个源节点 $s$ 和一个汇节点 $t$。源节点有指向所有原始节点的边：对于所有 $v \in V$，有 $(s,v) \in \hat{E}$。汇节点有来自所有原始节点的边：对于所有 $v \in V$，有 $(v,t) \in \hat{E}$。我们在图4.4中看到了这个技巧的应用。

#### 4.4 一个完整示例：加密货币市场中的套利搜索

加密货币交易所是提供加密货币购买、销售和交换的网络服务。这些交易所为持有者提供流动性，并确立这些货币的相对价值。加入交易所使用户能够在数字钱包中持有多种货币，买卖货币，并使用加密货币进行金融交易。

在这个示例中，我们通过测试套利机会来探索加密货币交易所的效率。如果客户可以通过一系列无风险交易实现净利润，则存在套利机会。有效市场假说认为，套利机会会被投资者迅速识别和利用。由于他们的交易，价格达到新的均衡，因此在有效市场中，任何套利机会都将是微小且短暂的。这里的问题是，利用实时数据和快速执行，交易者是否可能从这些短暂的套利机会中获利。

除了标准包之外，在这个示例中，我们还需要用于图相关功能的 `networkx` 包，以及 `ccxt`，这是一个支持最大和最常见加密货币交易所实时API的开源库。

首先，我们需要一些术语。两种特定货币之间的交易称为市场，每个交易所托管多个市场；`ccxt` 用一个跨交易所通用的符号标记每个市场。市场符号是一个大写字符串，由一对交易货币的缩写组成，用斜杠（/）分隔。第一个缩写是基础货币，第二个是报价货币。基础货币的价格以报价货币的单位计价。例如，$ETH/BTC$ 指的是以比特币（BTC）单位报价的以太坊（ETH）基础货币市场。相同的市场符号可以指卖出基础货币的报价（“买价”）或卖出基础货币的报价（“卖价”）。例如，$x$ ETH/BTC 意味着我们可以用一单位ETH购买 $x$ 单位的BTC。

交易所可以用一个有向图表示，该图根据该交易所可用的市场符号构建，如图4.14所示。在这样的图中，货币对应于有向图上的节点。市场符号对应于有向图中的边，其中源表示报价货币，目标表示基础货币。

货币交易所的订单簿是交易订单的实时库存。*买价*是以不超过“买价”的报价货币价格购买最多指定数量基础货币的报价。*卖价*是以不低于报价货币指定价值的价格出售最多指定数量基础货币的报价。交易所试图以小于或等于买价的价格将买价与卖价订单匹配。如果发生交易，买家将收到小于或等于买价数量和卖价数量的基础货币，价格小于或等于买价且不低于指定价值。

货币交易所的订单簿是订单的实时库存，例如表4.6所示。交易所订单簿维护着交易所交易的所有活跃订单的列表。高于最低卖价的传入买价或低于最高买价的传入卖价将立即匹配，并按照交易所的规则执行交易。

### 表4.6 交易所订单簿示例。

| base | quote | bid_price | bid_volume | ask_price | ask_volume |
|---|---|---|---|---|---|
| BTC/USD | BTC | USD | 22,802.31 | 0.305724 | 22,806.98 | 1.06225 |
| BUSD/USD | BUSD | USD | 1.0 | 305,903.93 | 1.0001 | 526,363.54 |
| ETH/USD | ETH | USD | 1,821.78 | 0.06938 | 1,822.12 | 3.7 |
| USDC/USD | USDC | USD | 1.0001 | 496,371.76 | 1.0002 | 369,691.6 |
| USDT/USD | USDT | USD | 1.0 | 301,354.9 | 1.0001 | 1,043,381.46 |
| UST/USD | UST | USD | — | — | — | — |
| BTC/USDT | BTC | USDT | 22,800.85 | 0.15 | 22,807.99 | 0.159694 |
| BUSD/USDT | BUSD | USDT | 0.9998 | 249,813.73 | 0.9999 | 174,993.84 |
| ETH/USDT | ETH | USDT | 1,821.31 | 1.0 | 1,822.08 | 1.0 |
| USDC/USDT | USDC | USDT | 0.9998 | 264,185.0 | 0.9999 | 168,052.0 |
| UST/USDT | UST | USDT | — | — | — | — |
| ETH/BTC | ETH | BTC | 0.079848 | 1.266 | 0.079884 | 0.365 |
| BTC/BUSD | BTC | BUSD | 22,800.39 | 0.04 | 22,810.05 | 0.002462 |
| ETH/BUSD | ETH | BUSD | 1,821.14 | 0.305 | 1,822.18 | 0.305 |
| USDC/BUSD | USDC | BUSD | 0.9999 | 339,672.09 | 1.0001 | 365,694.2 |
| BTC/USDC | BTC | USDC | 22,801.97 | 0.095 | 22,808.93 | 0.095 |
| ETH/USDC | ETH | USDC | 1,821.25 | 0.295 | 1,822.13 | 0.295 |
| BTC/UST | BTC | UST | — | — | — | — |

### 将套利搜索问题建模为图

出现在市场符号 $b/q$ 订单簿中的买价，是潜在对手方以报价货币 $q$ 给出的买价购买一定数量基础货币 $b$ 的订单。对于货币交易者来说，订单簿中的买价是将基础货币 $b$ 兑换为报价货币 $q$ 的机会。

图着色问题是已知的NP难问题，因此肯定不允许TU矩阵约束公式化。如上所述，它可以用于建模各种使用非重叠约束的问题，并且为更高效地解决图着色问题而开发的技巧也可以支持此类问题的解决。

**图4.13** 使用 $K = 7$ 解决的图着色问题示例。

(a) 原始网络实例。(b) 使用最少颜色（即3种）的最优解。

```python
def graph_coloring(G, K=7):
    m = pyo.ConcreteModel("Graph Coloring")

    m.colors = pyo.RangeSet(0, K - 1)
    m.nodes = pyo.Set(initialize=list(G.nodes))
    m.edges = pyo.Set(initialize=list(G.edges), dimen=2)

    m.x = pyo.Var(m.nodes, m.colors, domain=pyo.Binary)
    m.w = pyo.Var(m.colors, domain=pyo.Binary)

    @m.Constraint(m.edges, m.colors)
    def edge_constraint(m, i, j, k):
        return m.x[i, k] + m.x[j, k] <= 1

    @m.Constraint(m.nodes)
    def node_constraint(m, i):
        return pyo.quicksum(m.x[i, k] for k in m.colors) == 1

    @m.Constraint(m.nodes, m.colors)
    def used_color_constraint(m, i, k):
        return m.x[i, k] <= m.w[k]

    @m.Objective(sense=pyo.minimize)
    def number_used_colors(m):
        return pyo.quicksum(m.w[k] for k in m.colors)

    return m

# assumes G is a networkx graph
m = graph_coloring(G, K)
SOLVER.solve(m)
```

订单簿可以表示为一个有向图，其中节点对应于各个货币。从节点 $b$ 到节点 $q$ 的有向边 $b \rightarrow q$ 描述了我们将货币 $b$ 兑换为货币 $q$ 的一个机会。令 $V_b$ 和 $V_q$ 分别表示我们持有的每种货币的数量，并令 $x_{b \rightarrow q}$ 表示用于兑换货币 $q$ 的货币 $b$ 的数量。在执行交易 $x_{b \rightarrow q}$ 后，我们的货币持有量发生如下变化：

$$\Delta V_b = -x_{b \rightarrow q}$$
$$\Delta V_q = a_{b \rightarrow q} x_{b \rightarrow q},$$

其中 $a_{b \rightarrow q}$ 是一个*转换系数*，等于以货币 $q$ 表示的货币 $b$ 的价格。沿边 $b \rightarrow q$ 进行交易的容量 $c_{b \rightarrow q}$ 由以下关系指定：

$$x_{b \rightarrow q} \leq c_{b \rightarrow q}.$$

由于我们图中的弧对应于两种类型的订单——买单和卖单——我们需要建立一种一致的方式来用 $a_{b \rightarrow q}$、$c_{b \rightarrow q}$ 符号表示它们。现在，假设我们是接受图中现有买单和卖单的一方。

对于买单，我们有机会将基础货币 $b$ 兑换为报价货币 $q$，我们将使用以下符号：

$$a_{b \rightarrow q} = \text{买入价}$$
$$c_{b \rightarrow q} = \text{买入量}.$$

货币对 $b/q$ 的卖单是以不低于以报价货币给出的卖价出售基础货币的订单。卖出量是待售基础货币的数量。对我们而言，卖单是将报价货币兑换为基础货币的机会，因此

$$a_{q \rightarrow b} = \frac{1}{\text{卖价}}$$
$$c_{q \rightarrow b} = \text{卖出量} \times \text{卖出量}.$$

在图 4.14 所示的有向图中（使用交易所订单簿数据创建），我们区分了不同的订单类型，用绿色高亮显示买单，用红色高亮显示卖单。

## *寻找负环：专用网络算法*

通过对买单和卖单的统一处理，我们已准备好制定数学问题。如果在有向图中能找到一条闭合路径和一系列交易，导致货币持有量净增加，则存在套利机会。给定一条路径

$$i_0 \rightarrow i_1 \rightarrow i_2 \rightarrow \cdots \rightarrow i_{n-1} \rightarrow i_n$$

如果 $i_n = i_0$，则该路径是闭合的。如果路径中的每条边都具有非零容量，则该路径具有有限容量。对于足够小的货币 $i_0$ 持有量 $w_{i_0}$（由于容量限制），一条满足 $i_0 = i_n$ 的闭合路径代表一个套利机会，如果

$$\prod_{k=0}^{n-1} a_{i_k \rightarrow i_{k+1}} > 1. \qquad (4.7)$$

## 4.4 一个完整示例

![](img/348dec8ddc487993d0c40a0ca5a9ab74_142_0.png)

如果我们只关心寻找一个套利循环，而不考虑交易量，我们可以使用 networkx 库中众多最短路径算法中的一种。为了将寻找满足 (4.7) 的路径的问题转化为一个需要最小化的项之和，我们可以对两边取负对数，得到条件：

$$-\log \left(\prod_{k=0}^{n-1} a_{i_k \rightarrow i_{k+1}}\right) = -\sum_{k=0}^{n-1} \log(a_{i_k \rightarrow i_{k+1}}) < 0,$$

换句话说，如果我们为图中的弧分配负对数作为权重，那么我们的问题就转化为寻找一个总权重之和为负的循环的问题。

简单循环是一条没有节点出现两次的闭合路径。如果简单循环不是彼此的循环置换（本质上，是重写相同的路径但起点=终点不同），则它们是不同的。可以通过检查图中是否存在任何负简单循环来检查套利机会。

然而，通过搜索套利机会来寻找负权重循环可能是一项艰巨的任务——对所有简单循环进行暴力搜索的复杂度为 $(n + e)(c + 1)$，这对于大规模应用是不切实际的。

基于 Bellman-Ford 算法的更高效搜索嵌入在 networkx 函数 `negative_edge_cycle` 中，该函数检查有向图中是否存在负环。此函数速度很快，但它只指示是否存在负环，我们甚至不知道它是什么类型的循环，因此很难利用该信息进行套利。幸运的是，networkx 库还包含函数 `find_negative_cycle`，如果存在，它会返回一个负边循环。在图 4.15 中，我们展示了以这种方式找到的套利机会，并报告了相应的交易回报。

## 4.4 一个完整示例

![](img/348dec8ddc487993d0c40a0ca5a9ab74_144_0.png)

图 4.16 识别为负环的、回报率为 0.148% 的汇率最佳单循环套利机会。涉及交易的弧显示为较粗的线条。

该循环的回报率为 0.05%，它可能不是具有最大回报的交易循环。可能存在其他具有更高或更低回报的循环，这些循环允许更高或更低的交易量。对所有简单循环（即没有节点出现两次的闭合路径）进行暴力搜索表明，存在一个长度为 8、回报率为 0.148% 的循环，参见图 4.16。

## 使用线性优化在容量约束下优化套利

前面的分析展示了依赖通用网络算法实现的一些实际局限性：

-   首先，可能存在多个负环，因此可能存在多个套利机会，即最优策略由多个循环的组合构成。
-   其次，简单地使用最短路径算法搜索负环没有考虑容量约束，即每笔交易的最大规模。因此，最终可能得到一个具有良好套利“汇率”的循环，但由于可交易的最大金额，其绝对收益不一定大。

相反，我们可以通过线性优化来制定寻找最大收益套利的问题。

假设给定一个有向图，其中每条边 $i \rightarrow j$ 都标有一个“乘数” $a_{i \rightarrow j}$，表示每单位货币 $i$ 可以兑换多少单位的货币 $j$，以及一个“容量” $c_{i \rightarrow j}$，表示多少单位的货币 $i$ 可以兑换为货币 $j$。

我们将交易过程分解为由 $t = 1, 2, \dots, T$ 索引的步骤，其中货币在单一步骤中在两个相邻节点之间交换。我们用 $x_{i \rightarrow j}(t)$ 表示在步骤 $t$ 中从节点 $i$ 交易到节点 $j$ 的货币数量。这样，我们在时间 0 以金额 $w_{USD}(0)$ 开始，并旨在最大化时间 $T$ 的金额 $w_{USD}(T)$。令 $O_j$ 表示从 $j$ 出发的弧所指向的节点集合，令 $I_j$ 表示指向 $j$ 的弧所来源的节点集合。

单笔交易将 $x_{i \rightarrow j}(t)$ 单位的货币 $i$ 转换为货币 $j$。在事件 $t$ 的所有交易之后，交易者将持有 $v_j(t)$ 单位的货币 $j$，其中

$$v_j(t) = v_j(t-1) + \sum_{i \in I_j} a_{i \rightarrow j} x_{i \rightarrow j}(t) - \sum_{k \in O_j} x_{j \rightarrow k}(t).$$

对于每条有向边 $(j, k) \in E$，所有交易的总和必须满足

$$\sum_{t=1}^T x_{j \rightarrow k}(t) \leq c_{j \rightarrow k}.$$

优化模型的目标是找到一系列货币交易以增加参考货币的持有量。该解决方案受限于假设交易者不能卖空任何货币。由此产生的模型公式为

$$\begin{aligned} \max \quad & w_{USD}(T) \\ \text{s.t.} \quad & w_{USD}(0) = w_0 \tag{4.8} \\ & w_j(t) = w_j(t-1) + \sum_{i \in I_j} a_{i \rightarrow j} x_{i \rightarrow j}(t) - \sum_{k \in O_j} x_{j \rightarrow k}(t), \quad \forall j \in N, \forall t > 0 \tag{4.9} \\ & w_j(t-1) \geq \sum_{k \in O_j} x_{j \rightarrow k}(t), \quad \forall t > 0 \tag{4.10} \\ & \sum_{t=1}^T x_{j \rightarrow k}(t) \leq c_{j \rightarrow k}, \quad \forall t > 0, \forall (j, k) \in E \tag{4.11} \\ & w_j(t), x_{i \rightarrow j}(t) \geq 0, \tag{4.12} \end{aligned}$$

## 4.4 一个完整的示例

其中约束条件为

- (4.8)：初始金额条件；
- (4.9)：连接给定节点在前一和后续时间段状态的平衡方程；
- (4.10)：该约束捕捉了我们不能在时间步 $t$ 交易超过我们在时间步 $t - 1$ 拥有的某种货币的事实。此约束“强制”了交易的时间顺序，即我们不能在时间段 $t$ 交易在同一时间段内收到的单位；
- (4.11)：与最大允许交易量相关的容量约束；
- (4.12)：非负性约束。

以下 Python 代码实现了此公式，图 4.17 展示了通过这种方式找到的最优套利机会。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_146_0.png)

**图 4.17** 在容量约束下，初始财富为 $10,000 且使用 $T = 8$ 作为最大交易链长度的情况下，找到的回报率为 0.09% 的最优套利机会。

### 4 网络优化

```python
def crypto_model(order_book_dg, T=10, v0=100.0):
    m = pyo.ConcreteModel("Cryptocurrency arbitrage")

    # length of the trading chain
    m.T0 = pyo.RangeSet(0, T)
    m.T1 = pyo.RangeSet(1, T)

    # currency nodes and trading edges
    m.NODES = pyo.Set(initialize=list(order_book_dg.nodes))
    m.EDGES = pyo.Set(initialize=list(order_book_dg.edges))

    # currency on hand at each node
    m.v = pyo.Var(m.NODES, m.T0, domain=pyo.NonNegativeReals)

    # amount traded on each edge at each trade
    m.x = pyo.Var(m.EDGES, m.T1, domain=pyo.NonNegativeReals)

    # total amount traded on each edge over all trades
    m.z = pyo.Var(m.EDGES, domain=pyo.NonNegativeReals)

    # "multiplier" on each trading edge
    @m.Param(m.EDGES)
    def a(m, src, dst):
        return order_book_dg.edges[(src, dst)]["a"]

    @m.Param(m.EDGES)
    def c(m, src, dst):
        return order_book_dg.edges[(src, dst)]["capacity"]

    @m.Objective(sense=pyo.maximize)
    def wealth(m):
        return m.v["USD", T]

    @m.Constraint(m.EDGES)
    def total_traded(m, src, dst):
        return m.z[src, dst] == sum([m.x[src, dst, t] for t in m.T1])

    @m.Constraint(m.EDGES)
    def edge_capacity(m, src, dst):
        return m.z[src, dst] <= m.c[src, dst]

    # initial assignment of 100 units on a selected currency
    @m.Constraint(m.NODES)
    def initial(m, node):
        if node == "USD":
            return m.v[node, 0] == v0
        return m.v[node, 0] == 0

    @m.Constraint(m.NODES, m.T1)
    def no_shorting(m, node, t):
        out_nodes = [dst for src, dst in m.EDGES if src == node]
        return m.v[node, t - 1] >= sum(m.x[node, dst, t] for dst in out_nodes)

    @m.Constraint(m.NODES, m.T1)
    def balances(m, node, t):
        in_nodes = [src for src, dst in m.EDGES if dst == node]
        out_nodes = [dst for src, dst in m.EDGES if src == node]
        return m.v[node, t] == m.v[node, t - 1] + sum(
            m.a[src, node] * m.x[src, node, t] for src in in_nodes
        ) - sum(m.x[node, dst, t] for dst in out_nodes)

    return m

# assume order_book_dg is the order book in the form of a directed weighted graph
v0 = 10000.0
T = 8
m = crypto_model(order_book_dg, T=T, v0=v0)
SOLVER.solve(m)
```

## 练习

**练习 4.1** 在给定的一天，五个事件在指定地点发生，其已知的开始时间和持续时间（也以小时计）如下左表所示。

| 事件 | 地点 | 开始时间 | 持续时间 |
|---|---|---|---|
| a | A | 10 | 2 |
| b | B | 11 | 1 |
| c | C | 13 | 1 |
| d | D | 15 | 1 |
| e | E | 16 | 2 |

| | A | B | C | D | E |
|---|---|---|---|---|---|
| A | 0 | 2 | 3 | 4 | 3 |
| B | 2 | 0 | 1 | 3 | 4 |
| C | 3 | 1 | 0 | 1 | 3 |
| D | 4 | 3 | 1 | 0 | 1 |
| E | 3 | 4 | 3 | 1 | 0 |

每个事件都需要一个评审团在场，并且同一个评审团可以出现在不同的事件中，前提是他们能够及时从一个地点赶到另一个地点。事件地点之间的旅行时间（以小时计）也是已知的，如上右表所示。

(a) 建立一个可行连接的网络，其中每个节点是一个事件，并找到最小化所需评审团数量的问题的最优解。你能为更大的问题提出一个总能确定最优解的一般程序吗？

(b) 现在考虑一个不同的模型，其中每个事件是一条弧，连接其起始节点到其结束节点。在这个网络中，结束节点连接到可以跟随的事件的起始节点。将上一个问题的问题表述为一个混合整数线性规划问题并求解。是否可以仅使用线性规划求解器来解决它？

(c) 如果目标是最小化评审团从他们参加的第一个事件开始到最后一个事件结束所花费的总小时数，如何修改上一个问题的线性规划模型？是否可以仅使用线性规划求解器来解决它？

(d) 如果我们将所有参与评审团的总工作时间（从他们第一个事件开始到最后一个事件结束）限制为小于或等于 10，但仍然希望最小化参与的评审团数量，会发生什么？是否可以仅使用线性规划求解器来解决它？

(e) 如果每个评审团的工作时间最多为 6 小时，同时最小化参与的评审团数量或总工作时间，会发生什么？

**练习 4.2** 考虑一个计算机网络，其连接方式使得每对计算机之间都存在一条路径，尽管并非所有计算机都直接连接。假设消息在两个相邻计算机之间传输所需的时间是已知的。计算机可以转发消息，因此消息在到达目的地之前可能经过一条路径。目标是向所有计算机发送一条消息，使得每台计算机尽可能早地收到消息。这样的消息应如何在网络中路由？假设在转发前处理消息所花费的时间可以忽略不计。

**练习 4.3** 考虑一个在时间 0 刚刚以 $12,000 购买了一辆新车的个人。维护一辆车一年的成本取决于其年初的车龄，如下表所示。为了避免与旧车相关的高昂维护成本，可以折价换购一辆新车。折价换购的价格取决于换购时的车龄（见下表）。我们假设在任何时间，购买一辆新车的成本都是 $12,000。目标是最小化未来五年内产生的净成本（购买成本 + 维护成本 – 折价换购所得）。

| 车龄（年） | 年度维护成本（$） | 折价换购价格（$） |
|---|---|---|
| 0 | 2,000 | 7,000 |
| 1 | 4,000 | 6,000 |
| 2 | 5,000 | 2,000 |
| 3 | 9,000 | 1,000 |
| 4 | 12,000 | 0 |

将此问题表述为一个最短路径问题，并使用你选择的算法求解。

**练习 4.4** 考虑一组 $n_S$ 名学生需要与 $n_P$ 个研究项目进行匹配。每个学生对他们想要参与的项目有偏好，用数字 $w_{sp} \in \{1, \dots, 5\}$ 表示，数字越高表示学生 $s$ 对项目 $p$ 的偏好越高。同时，每个项目有有限数量 $c_p$ 的学生名额。你的目标是通过将学生与他们偏好的项目匹配，同时遵守项目容量约束，来最大化学生和项目导师的满意度。解释如何创建一个网络优化模型来解决在遵守项目容量约束的同时最大化学生满意度的问题。

**练习 4.5** 考虑组织一个社交活动，参与者需要配对进行活动。每个参与者可以指定一个他们希望与之配对的人员名单。假设参与者人数为偶数，制定最大化首选配对数量的问题。

**练习 4.6** 假设你是一位著名艺术展览的策展人，你拥有来自不同艺术家的大量艺术作品收藏，每件作品都有其独特的风格和有限的使用颜色。挑战在于以最大化展览视觉吸引力的方式排列这些艺术品。

为了创造视觉上令人惊叹的体验，你决定将艺术品挂在大型画廊的墙上。关键在于，你希望以这样的方式组织它们，使得没有两件相邻的作品使用相同的颜色。

此外，艺术家们提供了一份约束清单，指明由于主题或风格冲突，哪些艺术品不应相邻放置。

考虑提供的约束，制定在墙上找到最美观的艺术品排列的问题。

**练习 4.7** 在科技城，一群工程师和数据科学家面临着一个独特而复杂的挑战。他们的任务是使用 $n$ 个战略性放置的连接器创建一个高效的电缆网络。假设在两个连接器 $i$ 和 $j$ 之间建造一条直接电缆的成本为 $w_{ij} > 0$。制定一个数学模型，以确定在假设可以沿着电缆（可能通过其他连接器）在任何两个连接器之间遍历的情况下，最便宜的网络。你将如何有效地解决这个问题？

**练习 4.8** 再次考虑上一个练习的问题。科技城市政厅增加了一个“简单”的额外约束：为了实现终端的串联连接，每个连接器最多只能连接到另外两个连接器。制定一个包含此约束的数学模型。

**练习 4.9** 考虑一个有向图 $G = (V, E)$ 和其中两个不同的顶点 $s$ 和 $t$。从 $s$ 到 $t$ 的两条路径被称为边不相交的，如果图的每条边最多出现在其中一条路径中。你将如何确定最大数量的边不相交路径？

**练习 4.10** 1927 年，卡尔·门格尔证明了最大数量的边不相交 $s-t$ 路径等于使 $s$ 与 $t$ 断开连接的最小基数弧集。这是第 4 章讨论的一个结果的特例；是哪一个？

### 5 凸优化

#### 5.1 引言

到目前为止，我们的目标一直是将现实世界的决策问题表述为（混合整数）线性优化问题。原因很明确：线性函数很简单，因此用它们表述的问题也应该很简单。然而，出现了两个问题。首先，线性函数的世界是否足够灵活，能够模拟所有现实问题？其次，混合整数线性问题是唯一能快速求解的简单问题吗？

关于第一个问题，一个例子将表明，许多现实问题本质上是非线性的，这可能会带来困难。关于第二个问题，我们将看到，幸运的是，简单问题和困难问题之间的真正分界线不是线性与非线性，而是凸与非凸。凸性是优化问题的一个理想性质，它使得优化问题可以被证明求解到最优解。

我们现在从一个例子开始，展示非线性可能导致什么。

> **例 5.1（牛奶混合与调配）** 一家散装供应商向几位客户（记为 1、2 和 3）供应定制的混合牛奶。每位客户都指定了最低脂肪含量、最高价格和希望购买的最大牛奶量。供应商从当地农场（记为 A 和 B）采购原料奶。每个农场生产的牛奶都有已知的脂肪含量和成本。

该供应商最近发现了两个更便宜的远程农场（记为 C 和 D）的原料奶来源。这些远程农场生产的牛奶等级可以与当地农场的牛奶混合。然而，供应商只有一辆卡车和一个储罐来运输来自远程农场的牛奶。因此，来自远程农场的牛奶必须在运输到混合站之前在储罐中混合。这形成了一个成分均匀的“调配池”，用于与当地牛奶混合以满足客户的要求。

问题数据总结在表 5.1 中。给出了每个农场原料奶的脂肪含量和成本。对于每位客户，提供了所需的牛奶脂肪含量、价格和最大需求量。牛奶可以从每个农场 A 或 B 运输到每位客户，也可以从远程农场 C 和 D 调配后运送给每位客户。

对于供应商来说，最大化收入的最优方式是什么，即如何组合来自当地农场 A 和 B 的运输，以及如何调配来自远程农场 C 和 D 的牛奶？

表 5.1 *牛奶调配问题的客户数据（上）和供应商数据（下）。*

| | 脂肪含量 | 价格 | 需求量 |
|---|---|---|---|
| 客户 1 | 0.045 | 52.0 | 6000.0 |
| 客户 2 | 0.030 | 48.0 | 2500.0 |
| 客户 3 | 0.040 | 50.0 | 4000.0 |
| | 脂肪含量 | 成本 | 位置 |
| 农场 A | 0.045 | 45.0 | 当地 |
| 农场 B | 0.03 | 42.0 | 当地 |
| 农场 C | 0.033 | 37.0 | 远程 |
| 农场 D | 0.05 | 45.0 | 远程 |

这个问题被称为**调配问题**，存在几种等价的数学表述。这里，我们将使用一种称为 *p*-参数化的表述，其中调配池的成分是一个新的连续决策变量 *p* ≥ 0。其他决策变量是：

- $z_{l,c}$：从当地农场 $l \in L = \{A, B\}$ 运输到客户 $c \in K$ 的牛奶量；
- $x_r$：从远程农场 $r \in R = \{C, D\}$ 购买的原料奶量；
- $y_c$：从远程农场调配的牛奶运送给客户 $c \in K = \{1, 2, 3\}$ 的量。

目标函数包括从远程农场购买原料奶的成本和销售调配牛奶的收入：

$$\text{利润} = \sum_{(l,c) \in L \times K} (\text{价格}_c - \text{成本}_l) z_{l,c} + \sum_{c \in K} \text{价格}_c y_c - \sum_{r \in R} \text{成本}_r x_r.$$

第一个约束条件指出，从当地农场和调配池运送给每位客户的产品总量不能超过需求量：

$$\sum_{l \in L} z_{l,c} + y_c \leq \text{需求}_c, \quad \forall c \in K.$$

此外，从远程农场的采购量和从调配池运送给客户的量必须平衡：

$$\sum_{r \in R} x_r = \sum_{c \in K} y_c.$$

接下来，我们假设牛奶调配池的脂肪成分是线性的，也就是说，调配池的平均脂肪成分 *p* 必须满足从远程农场进入调配池的脂肪总量和运送给客户的脂肪总量之间的总体平衡：

$$\sum_{r \in R} \text{脂肪}_r \cdot x_r = p \sum_{c \in K} y_c.$$

$$\underbrace{\quad}_{\text{非线性}}$$

最后，每位客户 $c \in K$ 所需的脂肪含量满足一个混合约束：

$$p \cdot y_c + \sum_{l \in L} \text{脂肪}_l z_{l,c} \ge \text{脂肪}_c^{\min} \cdot \left( \sum_{l \in L} z_{l,c} + y_c \right), \quad \forall c \in K.$$

最后两个约束包含非线性（确切地说是**双线性**）项，每一项都由决策变量 $p$ 与所有 $c \in K$ 的决策变量 $y_c$ 的乘积 $p \cdot y_c$ 组成。

完整的数学模型如下：

$$\begin{aligned}
\max \quad & \sum_{(l,c) \in L \times K} (\text{价格}_c - \text{成本}_l) z_{l,c} + \sum_{c \in K} \text{价格}_c y_c - \sum_{r \in R} \text{成本}_r x_r \\
\text{s.t.} \quad & \sum_{l \in L} z_{l,c} + y_c \le \text{需求}_c, \quad \forall c \in K \\
& \sum_{r \in R} x_r = \sum_{c \in K} y_c \\
& \sum_{r \in R} \text{脂肪}_r \cdot x_r = p \sum_{c \in K} y_c \\
& p \cdot y_c + \sum_{l \in L} \text{脂肪}_l \cdot z_{l,c} \ge \text{脂肪}_c^{\min} \left( \sum_{l \in L} z_{l,c} + y_c \right), \quad \forall c \in K \\
& z_{l,c}, x_r, y_c \ge 0, \quad \forall r \in R, c \in K, l \in L \\
& p \ge 0.
\end{aligned}$$

$p$ 与其他变量的乘积对优化问题的性质产生了深远影响，该问题不再是线性优化问题。这不是建模错误，因为该调配问题不存在线性表述。

在这种情况下我们该如何进行？对于固定的 $p$，问题变成线性的，这表明一种可能的策略是求解一个“密集网格”的可能 $p$ 值，以观察最优值如何变化。得到的图如图 5.1 所示。该图展示了非凸双线性约束如何导致

![](img/348dec8ddc487993d0c40a0ca5a9ab74_153_0.png)

**图 5.1** 利润作为描述调配池平均脂肪成分的连续变量 $p$ 的函数。

多个局部最大值——值 $p = 0.04$ 和 $p = 0.045$ 都是局部最大值，也就是说，它们产生的利润高于其附近的值，但它们不如全局最大值 $p = 0.033$，后者产生了最大的利润 102,833.33。

在这个特定案例中，这种捷径是可行的，因为只有一个制造麻烦的变量 $p$，我们可以搜索其可能的值。然而，当有更多变量导致非线性时，这就不那么容易了。我们需要一种优化技术，能够一次性求解出最优的调配池成分 $p$ 和利润。

以下 Pyomo 代码使用通用非线性求解器 `ipopt` [WB06] 求解此问题，得到最优解 $p = 0.033$，利润等于 102,833.33。

```python
def milk_pooling_bilinear():
    m = pyo.ConcreteModel("Milk pooling bilinear model")

    # define sources
    m.L = pyo.Set(initialize=suppliers.index[suppliers["location"] == "local"].tolist())
    m.R = pyo.Set(
        initialize=suppliers.index[suppliers["location"] == "remote"].tolist()
    )

    # define customers
    m.C = pyo.Set(initialize=customers.index.tolist())

    # define flowrates
    m.x = pyo.Var(m.R, domain=pyo.NonNegativeReals)
    m.y = pyo.Var(m.C, bounds=lambda m, c: (0, customers.loc[c, "demand"]))
    m.z = pyo.Var(m.L * m.C, domain=pyo.NonNegativeReals)
    m.p = pyo.Var(bounds=(remote_suppliers["fat"].min(), remote_suppliers["fat"].max()))

    @m.Objective(sense=pyo.maximize)
    def profit(m):
        return (
            +sum(
                m.z[l, c] * (customers.loc[c, "price"] - suppliers.loc[l, "cost"])
                for l, c in m.L * m.C
            )
            + sum(m.y[c] * customers.loc[c, "price"] for c in m.C)
            - sum(m.x[r] * suppliers.loc[r, "cost"] for r in m.R)
        )

    @m.Constraint(m.C)
    def customer_demand(m, c):
        return sum(m.z[l, c] for l in m.L) + m.y[c] <= customers.loc[c, "demand"]
```

### 5 凸优化

```python
@m.Constraint()
def pool_balance(
    m,
):
    return sum(m.x[r] for r in m.R) == sum(m.y[c] for c in m.C)

@m.Constraint()
def pool_quality(m):
    return sum(suppliers.loc[r, "fat"] * m.x[r] for r in m.R) == m.p * \
        sum(
            m.x[r] for r in m.R
        )

@m.Constraint(m.C)
def customer_quality(m, c):
    return m.p * m.y[c] + sum(
        suppliers.loc[l, "fat"] * m.z[l, c] for l in m.L
    ) >= customers.loc[c, "min_fat"] * (sum(m.z[l, c] for l in m.L) + \
        m.y[c])

return m

m_global = milk_pooling_bilinear()
pyo.SolverFactory("ipopt").solve(m_global)
```

然而，在这种情况下，收敛到最优点纯属运气。通用非线性优化求解器的工作方式是，它们从一个初始解开始，然后不断改进，直到满足一组条件（称为KKT条件，将在第5.3.3节中解释）时停止。如果我们从一个不同的初始点开始，最终可能会陷入某个次优的局部极小值。我们可以通过改变函数 `milk_pooling_bilinear` 的可选参数来改变 `ipopt` 选择初始点的方式，从而触发这种情况。然后我们得到的解是局部最大值 $p = 0.045$，对应的利润为101,392.15，这比全局最优解大约差1.4%。虽然这看起来差异不大，但在大规模的混合应用中，可能会造成巨大的经济损失。

如例5.1所示，最小化一个非线性函数的问题很容易存在多个**局部最优解**；关于这个概念的图示，请参见图5.2。随着决策变量和变量乘积项数量的增加，局部最优解的数量也可能增加。由于非线性优化求解器本质上是“局部最优解猎手”，它们最终都会陷入某个局部最优解，而不知道这是否是其中“最好”的一个，即**全局最优解**。

这是否意味着如果一个问题只能用非线性函数表达，我们就注定失败了呢？并非如此，因为存在一大类优化问题，我们可以证明其每个局部最优解也都是全局最优解。实际上，这意味着任何非线性求解器都会给我们提供真正最优的解。

#### 5.1 引言

![](img/348dec8ddc487993d0c40a0ca5a9ab74_156_0.png)

**图5.2** 对于一个最小化问题，局部最小值（左图，一个点至少与所有足够接近它的点一样好）和全局最小值（右图，一个点至少与任何其他点一样好）的图示。

> **例5.2（一杯水的质心）** 考虑以下问题：我们需要在一个区间上最小化一个非线性函数，该问题最初源于确定一个圆柱形杯子（直径4，高度20，总质量100）中水的最佳高度 $x$，以通过最小化质心高度来确保其最大稳定性：
>
> $$\min \frac{\pi x^2 + 500}{2\pi x + 50}$$
> $$\text{s.t.} \quad 0 \le x \le 20.$$
>
> 尽管是非线性的，但这个问题很容易通过解析法（寻找导数为0的点）和数值法求解到全局最优。

为了理解例5.1和例5.2之间差异的本质，我们最好将它们都视为一个一般优化问题的特例：

$$\min_{x \in S} f(x). \tag{5.1}$$

在此背景下，我们引入函数和集合的凸性概念。

**定义5.1（凸集）** 一个集合 $S \subseteq \mathbb{R}^n$ 是**凸的**，如果

$$\theta x + (1 - \theta)y \in S, \quad \forall x, y \in S, \theta \in [0, 1].$$

凸集的第一个例子是图2.1中线性规划的可行域。这个称为多面体的集合是半空间的交集，每个半空间本身都是一个凸集。图5.3展示了其他集合的例子，一个是凸的，两个是非凸的。最右边的集合是混合整数线性规划问题可行集的一个例子，这在一定程度上解释了求解此类问题的困难。

接下来，我们定义**凸函数**的概念。

### 5 凸优化

![](img/348dec8ddc487993d0c40a0ca5a9ab74_157_0.png)

图5.3 一个凸集（a）和两个非凸集（b和c）。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_157_1.png)

图5.4 凸函数（a）和非凸函数（b）的例子。

**定义5.2（凸函数）** 我们说一个函数 $f: S \subseteq \mathbb{R}^n \to \mathbb{R}$ 是凸的，如果其定义域 $S$ 是凸的，并且对于所有点 $\boldsymbol{x}, \boldsymbol{y} \in S$ 和任意标量 $0 \le \theta \le 1$，有

$$f(\theta \boldsymbol{x} + (1 - \theta) \boldsymbol{y}) \le \theta f(\boldsymbol{x}) + (1 - \theta) f(\boldsymbol{y}).$$

我们说函数 $f$ 是凹的，如果 $-f$ 是凸的。最后，如果对于所有点 $\boldsymbol{x}, \boldsymbol{y} \in S$，上述不等式是严格的，则 $f$ 是严格凸（凹）的。

简而言之，凸函数是这样的函数：连接其图像上任意两点的线段完全位于图像上方或之上。图5.4和图5.5给出了凸函数和非凸函数的例子。

回到优化问题（5.1），我们对集合和函数凸性的兴趣源于以下结果。

**定理5.1** *凸（凹）函数 $f: S \subseteq \mathbb{R}^n \to \mathbb{R}^n$ 在凸集 $S$ 上的局部最小值（最大值）也是其全局最小值（最大值）。*

![](img/348dec8ddc487993d0c40a0ca5a9ab74_158_0.png)

**图5.5** 两个变量 $(x,y)$ 的凸函数（a）和非凸函数（b）的曲面图示例。

如果 $f$ 是凸函数且 $S$ 是凸集，我们将（5.1）称为**凸优化问题**。

现在，让我们回到我们的例子，并通过上述定义的视角来审视它们。在例5.1中，当考虑关于 $p$ 的优化问题时，$p$ 的可行集是凸的。然而，目标函数不是凸的（因为它有多个局部极小值），因此使得问题不是凸的。相反，在例5.2中，可行集和目标函数都是凸的，这就是为什么我们可以期望任何求解器都能给我们一个全局最优解。

对于上述例子，我们可以“用肉眼”验证所涉及函数和集合的凸性。然而，对于大型问题，我们需要能够以凸的方式建模它们，或者使用更具扩展性的技术来验证它们的凸性。在本章的剩余部分，我们将首先关注这个方面。接下来，我们将第2章中为线性规划引入的对偶概念扩展到凸的情况，并简要解释最常见的求解算法。

#### 5.2 凸优化问题：建模与验证

验证一个形如（5.1）的优化问题是否是凸的，可以简化为逐一检查用于构建它的函数是否是凸的。这是因为凸集可以用凸函数来构建。更具体地说，遵循一套称为**规范凸规划**的特定规则，我们能够使用相对简单的凸函数构建非常复杂的凸问题。因此，我们从简单的凸函数和一些验证凸性的条件开始。

##### 5.2.1 凸函数

**例5.3** 以下是单变量凸函数 $\mathbb{R} \to \mathbb{R}$ 的例子：

- 任何线性函数 $x \mapsto ax + b$；
- 指数函数 $x \mapsto e^x$；
- 幂函数 $x \mapsto x^a$，其中固定 $a \geq 1$ 或 $a \leq 0$；
- 负对数函数 $x \mapsto -\log(x)$；
- 负熵函数 $x \mapsto x \log(x)$。

我们可以绘制上述每个函数来确信它们的凸性，但是如何在无法绘制的情况下证明“更难”的函数的凸性呢？我们需要一个更方便的凸性判据。上述函数很容易看出是凸的，因为它们都是二次可微的，并且它们的二阶导数总是非负的。事实证明，这个判据的一个扩展适用于更多变量的函数。为了表述这个扩展，我们需要方阵定性的概念。

**定义5.3** 设 $S^n := \{Q \in \mathbb{R}^{n \times n} : Q = Q^\top\}$ 为所有实对称 $n \times n$ 矩阵的集合。一个矩阵 $Q \in S^n$ 被称为：

- **正（半）定**，如果对于所有非零向量 $t \in \mathbb{R}^n$，有 $t^\top Q t > 0$（$t^\top Q t \geq 0$，分别地）；
- **负（半）定**，如果 $-Q$ 是正（半）定的，或者等价地，对于所有非零向量 $t \in \mathbb{R}^n$，有 $t^\top Q t < 0$（$t^\top Q t \leq 0$，分别地）；
- **不定**，如果它既不是半正定也不是半负定。

如果 $Q$ 是正（半）定矩阵，我们记作 $Q \succ 0$（分别地，$Q \succeq 0$），并使用类似的符号表示负（半）定矩阵。

注意，一个对称矩阵是正定（半正定）的一个等价条件是其所有特征值都是严格正（非负）的。不定矩阵的特征值有正有负。

**例5.4** 考虑以下矩阵：
$$Q_1 = \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}, \quad Q_2 = \begin{bmatrix} -2 & -2 \\ 2 & -5 \end{bmatrix}, \quad Q_3 = \begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix}, \quad Q_4 = \begin{bmatrix} -3 & 2 \\ -4 & 3 \end{bmatrix}.$$
矩阵 $Q_1$ 是正定的，因为对于每个非零向量 $t = (t_1, t_2) \in \mathbb{R}^2$，有 $t^\top Q_1 t = 2(t_1^2 - t_2 t_1 + t_2^2) = (t_1 - \frac{t_2}{2})^2 + \frac{3t_2^2}{4} > 0$。矩阵 $Q_2$ 是负定的，因为对于每个非零向量 $t = (t_1, t_2) \in \mathbb{R}^2$，有 $t^\top Q_2 t = -t_1^2 + 4t_1 t_2 - 4t_2^2 = -(t_1 - 2t_2)^2 < 0$。矩阵 $Q_3$ 是半正定的，因为 $t^\top Q_3 t = (t_1 - t_2)^2 \geq 0$，并且可以通过非平凡对达到零，例如，$(1, 1)^\top Q_3(1, 1) = 0$。矩阵 $Q_4$ 是不定的，因为 $(0, 1)^\top Q_4(0, 1) = -2 < 0$ 且 $(1, 0)^\top Q_4(1, 0) = 1 > 0$。
我们也可以通过计算特征值得出相同的结论。我们有 $Q_1 \succ 0$，其所有特征值严格为正，即1和3。类似地，$Q_2 \prec 0$，因为它有严格负的特征值（$-6$ 和 $-1$），而 $Q_3 \succeq 0$ 因为它有非负的特征值（2和0）。$Q_4$ 是不定的，因为它有正负两种特征值，即 $-3$ 和 2。

有了上述知识，我们可以陈述两个一般的凸性判据。

#### 5.2 凸优化问题：建模与验证

**命题 5.1** 设 $f: S \rightarrow \mathbb{R}$ 是一个定义在凸域 $S \subseteq \mathbb{R}^n$ 上的函数。以下陈述成立：

(i) 若 $f$ 可微，则 $f$ 是凸函数当且仅当
$$f(\boldsymbol{y}) \geq f(\boldsymbol{x}) + \nabla f(\boldsymbol{x})^\top (\boldsymbol{y} - \boldsymbol{x}), \quad \forall \boldsymbol{x}, \boldsymbol{y} \in S.$$
(ii) 若 $f$ 二阶可微，则 $f$ 是凸函数当且仅当其海森矩阵 $\nabla^2 f(\boldsymbol{x})$ 对所有 $\boldsymbol{x} \in S$ 都是半正定的。

**例 5.5** 此准则足以验证凸性，例如对于二次函数
$$f(x_1, x_2) = x_1^2 + 4x_2^2,$$
因为其海森矩阵为
$$\nabla^2 f(x_1, x_2) = \begin{bmatrix} 2 & 0 \\ 0 & 8 \end{bmatrix},$$
由于 $\boldsymbol{t}^\top \nabla^2 f(x_1, x_2) \boldsymbol{t} = 2t_1^2 + 8t_2^2 \geq 0$，该矩阵是半正定的。

**例 5.6（普通最小二乘回归 第1部分）** 在第2章中，我们介绍了带最小绝对偏差（LAD）的线性回归；参见例2.5。这里，我们考虑相同的问题设置，但略微改变其底层的优化问题，特别是其目标函数，从而得到经典的**普通最小二乘（OLS）**回归。

与例2.5类似，假设我们有一个由 $n$ 个点 $\{(\boldsymbol{X}^{(i)}, y^{(i)})\}_{i=1, \dots, n}$ 组成的有限数据集，其中 $\boldsymbol{X}^{(i)} \in \mathbb{R}^k$ 且 $y^{(i)} \in \mathbb{R}$。我们希望拟合一个带截距的线性模型，其误差或偏差项 $e_i$ 等于
$$e_i = y^{(i)} - \boldsymbol{m}^\top \boldsymbol{X}^{(i)} - b = y^{(i)} - \sum_{j=1}^k X_j^{(i)} m_j - b, \qquad (5.2)$$
其中 $b, m_1, \dots, m_k$ 是某些实数。OLS 是此类线性回归的一种可能的统计最优性准则，它试图最小化平方误差之和，即 $\sum_{i=1}^n e_i^2$。因此，OLS 回归可以表述为一个以系数 $b$ 和 $m_i$ 以及误差 $e_i$ 为决策变量的优化问题，即：
$$\begin{aligned} \min \quad & \sum_{i=1}^n e_i^2 \\ \text{s.t.} \quad & e_i = y^{(i)} - \boldsymbol{m}^\top \boldsymbol{X}^{(i)} - b, \quad \forall i = 1, \dots, n \\ & \boldsymbol{m} \in \mathbb{R}^k \\ & b \in \mathbb{R} \\ & \boldsymbol{e} \in \mathbb{R}^n. \end{aligned} \qquad (5.3)$$

令 $\theta = (b, \boldsymbol{m}) \in \mathbb{R}^{k+1}$ 为包含所有决策变量的向量。记向量 $\boldsymbol{y} = (y^{(1)}, \dots, y^{(n)})$，并定义与数据集相关的所谓**设计矩阵** $\tilde{\boldsymbol{X}} = \mathbb{R}^{n \times (k+1)}$ 为

$$\tilde{\boldsymbol{X}} = \begin{bmatrix} 1 & \boldsymbol{X}^{(1)} \\ 1 & \boldsymbol{X}^{(2)} \\ \vdots & \vdots \\ 1 & \boldsymbol{X}^{(n)} \end{bmatrix}.$$

然后我们可以将 (5.3) 重写为关于变量向量 $\theta$ 的无约束优化问题，即

$$\min_{\theta} f(\theta),$$

其中 $f: \mathbb{R}^{k+1} \to \mathbb{R}$ 定义为 $f(\theta) := \|\boldsymbol{y} - \tilde{\boldsymbol{X}}\theta\|_2^2$。注意，这里的 $\boldsymbol{y}$ 和 $\boldsymbol{X}^{(i)}$（$i = 1, \dots, n$）不是变量向量，而是已知参数向量。目标函数的海森矩阵可以计算为

$$\nabla^2 f(\theta) = 2\tilde{\boldsymbol{X}}^\top \tilde{\boldsymbol{X}}.$$

特别地，它是一个不依赖于变量 $\theta$ 的常数矩阵，并且总是半正定的，因为

$$\boldsymbol{t}^\top \nabla^2 f(\theta) \boldsymbol{t} = 2\boldsymbol{t}^\top \tilde{\boldsymbol{X}}^\top \tilde{\boldsymbol{X}} \boldsymbol{t} = 2\|\tilde{\boldsymbol{X}} \boldsymbol{t}\|_2^2 \geq 0, \quad \forall \boldsymbol{t} \in \mathbb{R}^{k+1}.$$

因此，OLS 优化问题总是凸的。

OLS 问题可以用 Pyomo 实现如下。利用问题的凸性以及解的唯一性，我们可以使用通用非线性求解器 `ipopt`。图5.6展示了使用 OLS 和 LAD 回归得到的两种线性拟合。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_161_0.png)

**图 5.6** 针对一个包含500个点的合成数据集，比较 OLS 回归和 LAD 回归。

```python
def ols_regression(X, y):
    m = pyo.ConcreteModel("OLS Regression")

    n, k = X.shape

    m.I = pyo.RangeSet(0, n - 1)
    m.J = pyo.RangeSet(0, k - 1)

    m.e = pyo.Var(m.I, domain=pyo.Reals)
    m.m = pyo.Var(m.J)
    m.b = pyo.Var()

    @m.Constraint(m.I)
    def residuals(m, i):
        return m.e[i] == y[i] - sum(X[i][j] * m.m[j] for j in m.J) - m.b

    @m.Objective(sense=pyo.minimize)
    def sum_of_square_errors(m):
        return sum((m.e[i]) ** 2 for i in m.I)

    return m

m = ols_regression(X, y)
pyo.SolverFactory("ipopt").solve(m)
```

在上面的例子中，我们可以使用基于可微性的凸性准则。然而，并非所有函数都是可微的，在现实世界的问题中，我们遇到的大多数函数由许多子函数组成，对于这些函数，即使是像命题5.1这样简单的准则也难以验证，例如由于不可微性。但是，正如我们有基于简单子部分的导数来计算复杂函数导数的规则一样，对于验证凸性，我们有一组保持凸性的凸函数运算。此类运算的例子包括：

- **非负加权和：** 如果 $f_1, \dots, f_m$ 是凸函数且 $w_1, \dots, w_m \ge 0$，则 $g = w_1 f_1 + \dots + w_m f_m$ 是凸函数；
- **线性变换：** 如果 $f$ 是凸函数，则函数 $g(x) := f(Ax + b)$ 是凸函数；
- **逐点最大值：** 如果 $f_1, \dots, f_m$ 是凸函数，则函数 $g(x) = \max\{f_1(x), \dots, f_m(x)\}$ 是凸函数；
- **最小化：** 如果 $f$ 在 $(x, y)$ 上是凸函数且 $C$ 是一个非空凸集，则 $g(x) = \inf_{y \in C} f(x, y)$ 在 $x$ 上是凸函数，前提是对于所有 $x$，$g(x) > -\infty$；
- **复合：** 如果 $f$ 和 $g$ 是凸函数且 $g$ 是非递减的，则它们的复合函数 $h(x) = g(f(x))$ 是凸函数。

我们建议读者参考 [BV04, 第3章] 以获取更多例子。可以使用上述准则和规则集来验证/构造复杂的多元凸函数。

**例 5.7** 多元凸函数 $\mathbb{R}^n \to \mathbb{R}$ 的例子如下：

- 每个范数都是凸的，因此特别地，$\mathbb{R}^n$ 上任何 $p \ge 1$ 的 $p$-范数都是凸的，即 $\boldsymbol{x} \mapsto \|\boldsymbol{x}\|_p := (\sum_{i=1}^n |x_i|^p)^{1/p}$；
- 最大值函数 $\boldsymbol{x} \mapsto \max\{x_1, \dots, x_n\}$；
- 二次除以线性函数 $(x, y) \mapsto \frac{x^2}{y}$，其中 $y > 0$；
- 对数求和指数函数 $\boldsymbol{x} \mapsto \log(e^{x_1} + \dots + e^{x_n})$；
- 几何平均数 $\boldsymbol{x} \mapsto (\prod_{i=1}^n x_i)^{1/n}$；
- 对数行列式 $X \mapsto \log \det X$（$X$ 是方阵）。

##### 5.2.2 由凸函数构建的凸集

在解决现实世界的优化问题时，直接可视化可行集 $S$ 通常是不可能的。因此，我们需要研究其凸性，这需要专注于定义该集的约束条件，特别是这些约束中出现的函数的性质。

凸集与凸函数的联系在于，对于每个 $t \in \mathbb{R}$，函数 $f: \mathbb{R}^n \to \mathbb{R}$ 的**次水平集** $S(t)$，即集合

$$S(t) = \{\boldsymbol{x} \in \mathbb{R}^n : f(\boldsymbol{x}) \le t\},$$

当 $f$ 是凸函数时，该集合是凸的。

**例 5.8** 如果一个优化问题只有一个形如

$$x^2 - 4 \le 0,$$

的约束，我们可以从函数 $f(x) = x^2 - 4$ 的凸性得出结论，其可行集，即满足此条件的点集 $\{\boldsymbol{x} \in \mathbb{R}^n : f(\boldsymbol{x}) \le 0\}$，是凸的。

与函数类似，我们可以依赖一组“规则”，通过这些规则，我们可以从更简单的凸集构建复杂的凸集。对我们来说最重要的是，任意数量凸集的交集仍然是凸的。因此，如果我们把优化问题的所有约束写成

$$X = \{x \in \mathbb{R}^n : g_1(x) \le 0, \dots, g_m(x) \le 0\}$$

那么只要每个集合 $X_i = \{x \in \mathbb{R}^n : g_i(x) \le 0\}$ 是凸的，那么 $X = X_1 \cap \dots \cap X_m$ 自动也是凸的。结合我们之前的陈述，这意味着只需分别检查每个函数 $g_1, \dots, g_m$ 是否是凸的就足够了！这通常是实践中验证优化问题凸性的方法。

**例 5.9（线性等式）** 由形如

$$\boldsymbol{a}^\top \boldsymbol{x} = b$$

的线性等式约束确定的可行集也是凸的，因为它们可以等价地重写为两个涉及线性（因此是凸的）函数的不等式约束的交集，即

$$
\begin{cases} \boldsymbol{a}^\top \boldsymbol{x} - b \leq 0 \\ -\boldsymbol{a}^\top \boldsymbol{x} + b \leq 0. \end{cases}
$$

另一个由更简单凸集的交集产生的凸集例子是线性规划问题的可行集，称为**多面体**（复数：polyhedra）$\{\boldsymbol{x} \in \mathbb{R}^n : A\boldsymbol{x} \leq \boldsymbol{b}\}$，其中给定矩阵 $A \in \mathbb{R}^{m \times n}$ 和向量 $\boldsymbol{b} \in \mathbb{R}^m$。**多胞体**是有界多面体。

凸集的其他例子包括单点集、线性空间的每个象限、线性子空间（也称为超平面）、锥、球体等。更多关于保持凸性的运算示例，请参见 [BV04, 第2章]。

##### 5.2.3 凸优化问题

了解如何验证函数和由函数定义的集合的凸性后，我们可以构建一个一般的凸优化问题：

$$
\begin{aligned} \min \quad & f(\boldsymbol{x}) \\ \text{s.t.} \quad & g_i(\boldsymbol{x}) \leq 0, \quad \forall i = 1, \dots, m \\ & h_i(\boldsymbol{x}) = 0, \quad \forall i = m+1, \dots, p, \\ & \boldsymbol{x} \in \mathbb{R}^n, \end{aligned} \tag{5.4}
$$

其中 $f, g_1, \dots, g_m$ 是从 $S \subseteq \mathbb{R}^n$ 到 $\mathbb{R}$ 的凸函数，$h_i(\boldsymbol{x}) = \boldsymbol{a}_i^\top \boldsymbol{x} - b_i$ 是线性函数。作为凸集的交集，(5.4) 的可行集是凸的。最大化一个凹函数等价于最小化一个凸函数。

> **例 5.10（马科维茨投资组合优化 第1部分）** 一个典型的随机优化问题就是所谓的投资组合选择问题，也称为**马科维茨投资组合优化**。假设一位投资者拥有初始资本 $C$，她希望将其投资于 $n$ 种可能的风险资产，每种资产都有一个未知的回报率 $r_i, i = 1, \dots, n$，或者投资于另一种具有保证回报率 $R$ 的无风险资产。令 $\boldsymbol{x}$ 为一个向量，其第 $i$ 个分量 $x_i$ 描述投资于资产 $i$ 的金额，$\tilde{x}$ 为投资于无风险资产的金额。我们考虑一个随机模型，其中 $n$ 种风险资产的回报是一个随机向量 $\boldsymbol{r}$，其期望值 $\boldsymbol{\mu} = \mathbb{E}\boldsymbol{r}$ 和协方差
> $$\boldsymbol{\Sigma} = \mathbb{E}\left[(\boldsymbol{r} - \boldsymbol{\mu})(\boldsymbol{r} - \boldsymbol{\mu})^\top\right]$$
> 已知。投资回报 $y = R\tilde{x} + \boldsymbol{r}^\top \boldsymbol{x}$ 也就成为一个随机变量，其均值为
> $$\mathbb{E}y = R\tilde{x} + \mathbb{E}\boldsymbol{r}^\top \boldsymbol{x} = R\tilde{x} + \boldsymbol{\mu}^\top \boldsymbol{x}$$
> 方差为
> $$\text{Var}(y) = \mathbb{E}(y - \mathbb{E}y)^2 = \boldsymbol{x}^\top \boldsymbol{\Sigma} \boldsymbol{x}.$$
> 投资回报的方差是量化投资 $\boldsymbol{x}$ 风险的一种可能方式。

投资者需要选择一个在风险和预期回报之间取得良好平衡的投资组合。可以尝试在可承受风险上限约束下最大化预期回报，从而得到以下优化问题：

$$
\begin{aligned} \max \quad & R\tilde{x} + \mu^\top x \\ \text{s.t.} \quad & \sum_{i=1}^n x_i + \tilde{x} = C \\ & x^\top \Sigma x \le \gamma \\ & \tilde{x} \ge 0 \\ & x \ge 0. \end{aligned}
$$

第一个约束描述了总投资金额必须等于初始资本的事实。第二个约束确保所选投资组合的方差不超过参数 $\gamma$，该参数反映了投资者愿意承担的风险。最后一个非负约束排除了卖空的可能性。

可以很容易地证明二次约束 $x^\top \Sigma x \le \gamma$ 关于 $x$ 是凸的，因为 $\Sigma$ 作为协方差矩阵是半正定的。因此，优化问题 (5.5) 是凸的。由于问题的凸性，不存在局部最大值；因此，像 `ipopt` 这样的通用非线性优化求解器足以找到唯一的全局最大值。

```python
def markowitz(gamma, mu, Sigma):
    m = pyo.ConcreteModel("Markowitz portfolio optimization")

    m.xtilde = pyo.Var(domain=pyo.NonNegativeReals)
    m.x = pyo.Var(range(n), domain=pyo.NonNegativeReals)

    @m.Objective(sense=pyo.maximize)
    def objective(m):
        return mu @ m.x + R * m.xtilde

    @m.Constraint()
    def bounded_variance(m):
        return (m.x @ (Sigma @ m.x)) <= gamma

    @m.Constraint()
    def total_assets(m):
        return sum(m.x[i] for i in range(n)) + m.xtilde == C

    return m

# Specify the initial capital, the risk threshold, and the guaranteed
# return rate.
C = 1
gamma = 1
R = 1.01
```

#### 5.2 凸优化问题：建模与验证

```python
# Specify the number of assets, their expected return, and their covariance matrix.
n = 3
mu = np.array([1.2, 1.1, 1.3])
Sigma = np.array([[1.5, 0.5, 2], [0.5, 2, 0], [2, 0, 5]])

# Check that the matrix Sigma is semi-definite positive
assert np.all(np.linalg.eigvals(Sigma) >= 0)

# When changing the matrix Sigma, make sure to input a semi-definite positive matrix.
# The easiest way to generate a random covariance matrix is as follows:
# first generate a random m x m matrix A and than take the matrix A A^T
# which is always semi-definite positive by construction.
#
# m = 3
# A = np.random.rand(m, m)
# Sigma = A.T @ A

m = markowitz(gamma, mu, Sigma)
pyo.SolverFactory("ipopt").solve(m)
```

![](img/348dec8ddc487993d0c40a0ca5a9ab74_166_0.png)

**图 5.7** 最优投资回报随风险阈值参数 $\gamma$ 的变化而变化。

图 5.7 显示了当风险阈值 $\gamma$ 增加时，投资回报如何变化。

例 5.11（凸二次优化） 前一个问题是一个非常重要的类别——凸二次问题——的特例。更具体地说，对于 $P$ 是半正定矩阵且 $g_1, \dots, g_m$ 是凸函数的情况，该问题可以表述为

$$
\begin{aligned}
\min \quad & \frac{1}{2} \boldsymbol{x}^\top P \boldsymbol{x} + \boldsymbol{q}^\top \boldsymbol{x} + r \\
\text{s.t.} \quad & g_i(\boldsymbol{x}) \leq 0, \quad \forall i = 1, \dots, m, \\
& \boldsymbol{a}_i^\top \boldsymbol{x} = b_i, \quad \forall i = m+1, \dots, p.
\end{aligned}
$$

关于建模问题的一个重要事项是，同一个问题，根据其表述方式的不同，可能满足也可能不满足凸性的简单准则（所有函数都是凸的）。因此，在构建优化模型时，我们应始终寻求在表述问题约束时达到最大程度的简洁。

例 5.12 考虑优化问题

$$
\begin{aligned}
\min \quad & x_1^2 + x_2^2 \\
\text{s.t.} \quad & x_1 / (1 + x_2^2) \leq 0, \\
& (x_1 + x_2)^2 = 0.
\end{aligned}
$$

它有一个凸的可行集，但不等式约束中使用的函数通常不是凸的，并且等式约束涉及一个非线性函数。然而，该问题可以重写为等价形式，即

$$
\begin{aligned}
\min \quad & x_1^2 + x_2^2 \\
\text{s.t.} \quad & x_1 \leq 0, \\
& x_1 + x_2 = 0,
\end{aligned}
$$

其中所有涉及的函数都是凸的。

#### 5.3 凸优化的对偶性

在第 2.3 节中，我们了解到每个线性规划问题都有其相关的对偶线性优化问题。这非常有用，因为它是提供最优性证明的途径。凸优化的力量在于，完全相同的性质也成立，只有一些微小的变化。本节将展示最优解–最优性证明解如何被视为所谓的 Karush–Kuhn–Tucker (KKT) 条件的解。这很重要，因为在底层，每个非线性求解器本质上都是一个求解 KKT 条件的数值过程。

### 5.3.1 推导对偶：类比线性规划

虽然线性规划问题的对偶可以通过“手动”操作约束和目标函数来推导，但对于凸问题，需要一种更通用的方法。为了构建这种更

#### 5.3 凸优化的对偶性

##### 5.3.1 拉格朗日对偶性

一般方法是，我们首先使用所谓的**拉格朗日松弛**重新推导线性规划问题的对偶问题。

> **示例 5.13（线性规划问题的拉格朗日对偶）** 考虑线性规划问题
> $$v(P) = \min \quad c^\top x$$
> $$\text{s.t.} \quad Ax \leq b,$$
> $$x \geq 0.$$

我们定义一个与该问题相关的特殊函数，称为拉格朗日函数，如下所示：
$$L(x, \lambda) = c^\top x + \lambda^\top (Ax - b), \quad \lambda \geq 0.$$

该函数的解释是：我们不在优化问题中以“硬性方式”强制执行约束，而是将它们移动到一个新的增广目标函数中，使得对原始约束 $Ax \leq b$ 的违反程度越大，目标函数的值就越低——注意“惩罚参数” $\lambda$ 的非负性。

对于每个 $\lambda \geq 0$ 的值，我们可以通过最大化 $L(x, \lambda)$ 的值来获得线性规划问题最优值的下界。事实上，对于每个满足约束 $Ax \leq b$ 的 $x \geq 0$，我们有
$$L(x, \lambda) = c^\top x + \lambda^\top (Ax - b) \leq c^\top x.$$

考虑定义为以下形式的拉格朗日对偶函数 $\ell(\lambda)$：
$$\ell(\lambda) := \inf_{x \geq 0} L(x, \lambda). \tag{5.6}$$

如上所述，这提供了一个下界，因为
$$\ell(\lambda) = \inf_{x \geq 0} L(x, \lambda) \leq v(P).$$

左侧的下确界是 $\lambda$ 的函数，并且由于这本身就是一个优化问题，我们可以推导出其值为：
$$\ell(\lambda) = \min_{x \geq 0} c^\top x + \lambda^\top (Ax - b)$$
$$= -\lambda^\top b + \min_{x \geq 0} \left(c^\top + \lambda^\top A\right)x$$
$$= \begin{cases} -\lambda^\top b, & \text{if } \left(c + A^\top \lambda\right) \leq 0 \\ -\infty, & \text{otherwise.} \end{cases}$$

因为 $\ell(\lambda) \leq v(P)$，所以寻找 $v(P)$ 的最紧下界可以转化为最大化 $\ell(\lambda)$ 的问题：
$$\max_{\lambda \geq 0} \ell(\lambda). \tag{5.7}$$

因为当我们最小化时，我们不希望得到 $-\infty$ 的值，所以我们可以将 $\lambda$ 限制在 $\ell(\lambda)$ 为有限值的范围内，从而得到以下优化问题：

$$\max \quad -\lambda^\top b$$
$$\text{s.t.} \quad -\lambda^\top A \leq c^\top$$
$$\lambda \geq 0.$$

经过代换 $\lambda' = -\lambda$ 后，这恰好就是第 2.3 节推导出的对偶问题。

上述示例表明，线性规划对偶性是拉格朗日对偶性的一个特例，我们现在正式介绍拉格朗日对偶性。考虑一个一般的凸优化问题，我们将其称为**原始问题** (P)：

$$v(P) = \min f(x)$$
$$\text{s.t.} \quad g(x) \leq 0$$
$$x \in X \subseteq \mathbb{R}^n.$$

其中 $g$ 是一个凸函数向量，$X$ 是 $\mathbb{R}^n$ 的一个凸子集。**拉格朗日对偶问题** (D) 是

$$v(D) = \max \ell(\lambda)$$
$$\text{s.t.} \quad \lambda \geq 0.$$

其中 $\ell(\lambda)$ 的值通过求解另一个子问题获得，该子问题也称为**拉格朗日松弛**或**拉格朗日对偶函数**，即

$$\ell(\lambda) := \inf_{x \in X} f(x) + \lambda^\top g(x). \tag{5.8}$$

这个函数是否总是像线性规划问题的情况一样容易推导？不一定，然而，对于许多重要的问题类别，例如凸二次优化，它确实是可能的，并且由此产生的对偶问题可以极大地帮助解决原始问题。在第 6 章中，我们将展示对于称为**锥优化**（也包括凸二次优化）的凸优化的一个特殊子类，对偶函数的推导与线性规划问题一样简单。

##### 5.3.2 弱对偶性与强对偶性

了解了如何为凸优化问题构建对偶后，我们就可以陈述此类问题的“最优性证明”结果。第一个定理正式指出，我们可以使用对偶问题来获得原始问题最优值的界限。

**定理 5.2（弱对偶定理 - 凸情况）** *对于原始问题的所有可行解 $x$ 和对偶问题的所有可行解 $\lambda$，以下不等式成立：*

$$f(x) \geq \ell(\lambda).$$

*证明* 任何可行解 $x$ 都为 $f(y) + \lambda^\top g(y)$ 的最优值提供了一个上界，因此
$$\ell(\lambda) = \min_{y \in X} \{f(y) + \lambda^\top g(y)\} \leq f(x) + \lambda^\top g(x) \leq f(x),$$
其中最后一个不等式是由于对于每个 $x \in X$，$g(x) \leq 0$。$\square$

设 $v(P)$ 为原始问题的最优值，$v(D)$ 为对偶问题的最优值。弱对偶定理有以下直接推论：

1.  $v(P) \geq v(D)$；
2.  如果 $x$ 是 (P) 的可行解，$\lambda$ 是 (D) 的可行解，并且 $f(x) = \ell(\lambda)$，那么这些点分别是各自问题的最优解；
3.  如果 (P) 是无界的，即 $v(P) = -\infty$，那么对于所有 $\lambda \geq 0$，$\ell(\lambda) = -\infty$；
4.  如果 (D) 是无界的，即 $v(D) = +\infty$，那么 (P) 是不可行的。

值得注意的是，即使原始问题是非凸的，拉格朗日对偶也可以用于计算上可处理地获得原始问题最优值的下界。事实上，无论 $f, g, h$ 和 $X$ 的性质如何，函数 $\ell(\lambda, \mu)$ 在 $(\lambda, \mu)$ 中总是凹的，因为它是（可能无限多个）函数 $f(x) + \lambda^T g(x) + \mu^T h(x)$ 的逐点最小值，而这些函数在 $(\lambda, \mu)$ 中是线性的。

我们对对偶性的兴趣主要是由于需要通过对偶问题找到我们为原始问题找到的解的最优性证明。我们将差值 $v(P) - v(D)$ 称为**对偶间隙**。如果等式 $v(P) = v(D)$ 成立，即最优对偶间隙为零，那么我们说**强对偶性**成立。

问题是：强对偶性是否总是成立？对于表现良好的问题，答案是肯定的，如下例所示。

> **示例 5.14** 考虑凸问题
> $$\begin{aligned}
> \min \quad & x_1^2 + x_2^2 \\
> \text{s.t.} \quad & x_1 + x_2 \geq 4 \\
> & x_1, x_2 \geq 0.
> \end{aligned}$$

我们应用拉格朗日对偶性，其中 $g(x) = -x_1 - x_2 + 4$ 且 $X = \mathbb{R}_+$。拉格朗日对偶函数为
$$\ell(\lambda) = \min_{x \geq 0} x_1^2 + x_2^2 + \lambda(4 - x_1 - x_2) = 4\lambda + \min_{x_1 \geq 0} x_1^2 - \lambda x_1 + \min_{x_2 \geq 0} x_2^2 - \lambda x_2.$$

在最后一步中，我们使用了上述问题可分离的事实。当 $\lambda \geq 0$ 时，两个最小值都在 $x_1 = x_2 = \lambda/2$ 处取得，而如果 $\lambda < 0$，则 $x_1 = x_2 = 0$。我们得出结论
$$\ell(\lambda) = \begin{cases} 4\lambda & \text{if } \lambda < 0 \\ 4\lambda - \lambda^2/2, & \text{if } \lambda \geq 0, \end{cases}$$
这是一个凹函数，如图 5.8 中的图表所示。

对偶问题为
$$\begin{aligned}
\max \quad & 4\lambda - \lambda^2/2 \\
\text{s.t.} \quad & \lambda \geq 0.
\end{aligned}$$

注意在这个示例中：(i) 对偶问题是在凸集上最大化一个凹函数，(ii) 对偶问题的目标函数处处可微（包括在 $\lambda = 0$ 处），以及 (iii) 强对偶性成立。原始问题的解是 $x = (2,2)$，对偶问题的解是 $\lambda = 4$。很容易验证 $v(P) = 8 = v(D)$。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_171_0.png)

然而，在凸优化中，强对偶性并不能得到保证。事实上，需要一个“额外”的条件。下一个命题陈述了强对偶性成立的一个充分“额外”条件。

**命题 5.2（强对偶性的 Slater 条件）** *如果问题*
$$
\begin{aligned}
\min \quad & f(\boldsymbol{x}) \\
\text{s.t.} \quad & \boldsymbol{g}(\boldsymbol{x}) \leq 0 \\
& \boldsymbol{h}(\boldsymbol{x}) = 0 \\
& \boldsymbol{x} \in \mathbb{R}^n
\end{aligned}
$$
*是凸的，并且存在 $\hat{\boldsymbol{x}}$ 使得对于每个非线性 $g_i$ 有 $g_i(\hat{\boldsymbol{x}}) < 0$，并且当 $g_i$ 是线性时 $g_i(\hat{\boldsymbol{x}}) \leq 0$，那么强对偶性成立，即 $v(D) = v(P)$。*

粗略地说，这意味着对于给定的凸优化问题，可行解集 $\boldsymbol{x}$ 必须“足够丰富”才能使强对偶性成立。
以下示例展示了如果 Slater 条件不满足可能会发生什么。

> **示例 5.15（凸问题的强对偶性可能不成立）** 考虑问题
> $$
> \begin{aligned}
> \min \quad & x \\
> \text{s.t.} \quad & x^2 \leq 0 \\
> & x \in \mathbb{R}.
> \end{aligned}
> $$
> 目标函数和约束中出现的函数都是凸的，所以问题是凸的。我们可以很容易地手工解决原始问题，因为存在唯一的可行点 $x = 0$，得到 $v(P) = 0$。然而，这个优化问题的强对偶性并不成立。事实上，通过写出拉格朗日松弛，可以计算出对于所有 $\lambda \geq 0$，$\ell(\lambda) = -\infty$，因此 $v(D) = -\infty \neq 0 = v(P)$。

除了像例5.15那样的病态问题，强对偶性在实际遇到的问题中通常成立。然而，问题在于，如果对偶优化问题不是以封闭形式定义，而是对偶函数是(5.8)中下确界的结果，那么如何实际确定最优对偶解λ。

因此，寻找最优解及其对应的最优性证明的问题更为困难。幸运的是，对于定义问题的所有函数都是可微的情况，最优对偶解可以与原始解一起作为满足所谓Karush–Kuhn–Tucker条件的对(x, λ)来确定。

##### 5.3.3 Karush–Kuhn–Tucker (KKT) 条件

从现在起，我们假设定义目标函数和约束条件的所有函数都是可微的。类似于线性规划的情况，在某些温和的假设下，原始最优解和对偶最优解的组合满足一组特定的条件，这些条件被称为**Karush–Kuhn–Tucker (KKT) 条件**，具体如下：

$$
\begin{cases}
\nabla f(x) + \sum_{i=1}^m \lambda_i \nabla g_i(x) + \sum_{i=m+1}^p \mu_i \nabla h_i(x) = 0, & (\text{平稳性}) \\
g_i(x) \leq 0, & \text{对于 } i = 1, \dots, m & (\text{原始可行性}) \\
h_i(x) = 0, & \text{对于 } i = m+1, \dots, p & (\text{原始可行性}) \\
\lambda_i \geq 0, & \text{对于 } i = 1, \dots, m & (\text{对偶可行性}) \\
\lambda_i g_i(x) = 0, & \text{对于 } i = 1, \dots, m. & (\text{互补松弛性})
\end{cases}
$$

直观地说，第一个条件对应于对偶函数ℓ(λ)定义为拉格朗日函数关于x的下确界这一事实，因此其导数应等于0。下面的命题展示了在哪些情况下，求解KKT条件就足以找到所需的最优解。

**命题5.3（KKT条件何时返回最优解？）** *考虑一个具有可微目标函数和约束函数的优化问题P：*

- (a) *如果P满足强对偶性，那么任何原始最优解x和对偶最优解λ, μ必须满足KKT条件。*
- (b) *如果P是凸的，那么x, λ, μ共同满足KKT条件当且仅当x是原始最优解，λ, μ是对偶最优解且强对偶性成立。*
- (c) *如果P满足Slater条件（因此，特别是P是凸的），那么x, λ, μ共同满足KKT条件当且仅当x是原始最优解，λ, μ是对偶最优解。*

KKT条件在优化中扮演着重要角色。在少数特殊情况下，可以解析地求解KKT条件，从而解决优化问题。更一般地，许多凸优化算法和数值过程被构思（或可以解释）为求解KKT条件的方法。

#### 5.4 凸优化问题的求解方法

本节简要概述凸优化问题的求解方法。因为数值方法无论如何都归结为寻找KKT条件系统解的方法，所以我们首先展示如何在几个简单问题中通过手工解析求解它们。之后，我们将简要介绍此类问题的基本数值方法。

##### 5.4.1 解析解

**例5.16（凸问题的KKT条件）** 考虑以下具有五个不等式约束的凸问题：

$$
\begin{aligned}
\min \quad & f(\boldsymbol{x}) = x_1^2 + x_2^2 + x_3^2 \\
\text{s.t.} \quad & g_1(\boldsymbol{x}) = 2x_1 + x_2 - 5 \leq 0 \\
& g_2(\boldsymbol{x}) = x_1 + x_3 - 2 \leq 0 \\
& g_3(\boldsymbol{x}) = 1 - x_1 \leq 0 \\
& g_4(\boldsymbol{x}) = 2 - x_2 \leq 0 \\
& g_5(\boldsymbol{x}) = -x_3 \leq 0 \\
& x_1, x_2, x_3 \geq 0.
\end{aligned}
$$

为了写出平稳性条件，我们首先计算梯度$\nabla f(\boldsymbol{x}) = (2x_1, 2x_2, 2x_3)$和

$$
\nabla g(\boldsymbol{x}) = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 0 & 1 \\ -1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & -1 \end{bmatrix}.
$$

通过显式写出$\nabla f(\boldsymbol{x}) + \boldsymbol{\lambda}^\top \nabla g(\boldsymbol{x}) = 0$中的三个方程（每个变量一个），五个互补松弛条件（每个约束一个）以及所有其他可行性不等式，KKT条件为

$$
\left\{\begin{aligned}
& 2x_1 + 2\lambda_1 + \lambda_2 - \lambda_3 = 0 \\
& 2x_2 + \lambda_1 - \lambda_4 = 0 \\
& 2x_3 + \lambda_2 - \lambda_5 = 0 \\
& 2x_1 + x_2 - 5 \leq 0 \\
& x_1 + x_3 - 2 \leq 0 \\
& 1 - x_1 \leq 0 \\
& 2 - x_2 \leq 0 \\
& -x_3 \leq 0 \\
& \lambda_1, \lambda_2, \lambda_3, \lambda_4, \lambda_5 \geq 0 \\
& \lambda_1(2x_1 + x_2 - 5) = 0 \\
& \lambda_2(x_1 + x_3 - 2) = 0 \\
& \lambda_3(1 - x_1) = 0 \\
& \lambda_4(2 - x_2) = 0 \\
& \lambda_5 x_3 = 0.
\end{aligned}\right.
$$

$$
\begin{aligned}
& (\text{平稳性}) \\
& (\text{原始可行性}) \\
& (\text{对偶可行性}) \\
& (\text{互补松弛性})
\end{aligned}
$$

这个方程组可以求解，例如，使用高斯消元法，可以找到$x = (1,2,0)$和$\lambda = (0,0,2,4,0)$。该问题是凸的，我们可以验证Slater条件得到满足，例如，通过点$\hat{x} = (1.25,2.25,0.5)$，因此命题5.3(c)保证$x$和$\lambda$分别是原始最优解和对偶最优解。

##### 5.4.2 数值方法

无需深入理论，可以说每个用于求解一般凸优化问题的软件都旨在寻找KKT条件的解。关于光滑、可微凸优化的一本好书是[BV04]，其中描述的算法在求解器cvxopt [ADV23]中实现。不幸的是，该求解器与Pyomo没有接口。

当函数可微但不一定凸时，可以应用可微内点法，这些方法表现出非常快的收敛速度，并且，特别是在使用自协调障碍函数时，也非常稳定。一个流行的求解器是ipopt [WB06]，它实际上是一种内点法。由于ipopt不假设凸性，其适用性相当广泛，代价是只保证局部最优性，正如我们在本章前面牛奶池化示例（见例5.1）中看到的那样。

值得一提的是CVXPY，[Dia+23a]，它虽然作为类似于Pyomo的建模语言，但通过专门关注凸优化问题而与众不同。它建立在规范凸规划的概念之上，[Dia+23b]，该概念基于确保凸性或拟凸性的组合规则。CVXPY依赖于外部求解器，默认情况下使用一个二次求解器和两个锥求解器。这些求解器都不适用于Pyomo，因此可以说凸优化是一个专门的领域，在某种程度上“超出了”Pyomo的范围。

然而，Pyomo可用的许多非线性求解器都利用了凸性。商业求解器CPLEX、Gurobi和XPRESS可以处理凸二次模型，甚至包括离散变量。Gurobi还可以优化非凸二次模型。商业求解器Mosek可能是Pyomo可用的最强大的非线性求解器，在混合整数情况下也是如此。所有这些求解器也利用模型的任何锥结构，我们将在第6章讨论。

尽管本书主要讨论具有可微凸函数的模型，但值得一提的是，所有有限值凸函数几乎处处可微。在没有梯度的点上，凸函数具有梯度的推广，即所谓的次梯度，从而导致称为次梯度方法的简单优化算法。这些方法最初由Shor设计，显示出收敛缓慢，并且已知有许多改进。特别是，拉格朗日对偶总是凸的且通常不可微。这些可以通过次梯度方法理想地求解。

#### 5.5 一个完整示例：用于二元分类的支持向量机

支持向量机（SVM）是一种监督式机器学习模型。与其他机器学习技术类似，训练一个SVM分类器涉及求解一个优化问题。该问题使用具有已知结果的训练样本求解一次，其最优解描述了分类器的最佳参数。然后，得到的分类器可用于对未知结果的数据进行分类。

在本示例中，我们将演示使用线性和二次优化创建用于二元分类的SVM的过程。我们的实现将首先关注线性SVM，它使用超平面来分隔特征空间。我们将探讨原始问题和对偶问题两种表述。然后，利用核函数，对偶问题的表述被扩展到高阶和非线性特征空间中的二元分类。

## 二元分类

**二元分类器**是一种将对象分为两类的机器学习工具。二元分类器是设计用来回答诸如“这项医疗检测是否表明有疾病？”、“这位特定客户是否会喜欢那部特定电影？”、“这张照片中是否包含汽车？”或“这张纸币是真币还是假币？”等问题的函数。这些问题的答案基于**特征**的值，这些特征可能包括物理测量值或其他从具有已知结果的代表性样本中收集的数据类型。

用数学术语来说，二元分类器是一个函数，它基于包含在向量 $x \in \mathbb{R}^p$ 中的 $p$ 个特征的值，来预测一个二元结果，例如 $y = \pm 1$ 或 $y \in \mathbb{B}$。

例如，考虑安装在自动售货机上用于检测纸币的设备。该分类器旨在准确识别并接受真币，同时拒绝假币。分类器的性能可以使用下表中的定义进行评估，其中“正例”指真币实例：

| | 预测为正 | 预测为负 |
|---|---|---|
| 实际为正 | 真正例 (TP) | 假负例 (FN) |
| 实际为负 | 假正例 (FP) | 真负例 (TN) |

如果一张真币被错误地拒绝为假负例，自动售货机用户会感到沮丧。**灵敏度**定义为真正例（TP）的数量除以实际正例总数（TP + FN）。高灵敏度意味着低假负例率，意味着几乎所有真币都被接受，这是用户期望的结果。

另一方面，自动售货机所有者希望机器避免接受假币，并希望假正例（FP）的数量较低。**精确度**是真正例（TP）的数量除以预测正例总数（TP + FP）。高精确度意味着低假正例率，意味着几乎所有被接受的纸币都是真币，这是所有者期望的结果。

为了实现高灵敏度，分类器可以遵循“无罪推定”原则，仅在确定纸币是假币时才拒绝。为了实现高精确度，分类器可以采用“有罪推定”原则，除非绝对确定纸币是真币，否则就拒绝。开发二元分类器的挑战在于平衡这些相互冲突的目标，并同时从两个角度优化性能。在本示例中，我们将看到各种SVM如何实现这种平衡。

## 问题描述与数据

我们的目标是训练一个二元分类器来检测假币。我们考虑一个公开数据集 [Loh13]，其中包含来自一系列已知真币和已知假币样本的数据。数据包括从纸币图像的小波变换中获得的四个连续统计度量，分别命名为方差、偏度、峰度和熵，以及一个名为类别的二元变量，如果是真币则为0，如果是假币则为1。

按照惯例，我们将数据集分为用于训练分类器的**训练集**和用于评估分类器性能的**测试集**。为了能够绘制数据集以进行可视化，我们选择特征的一个二维子集：方差和偏度。得到的散点图见图5.9。

SVM传统上是在一个类别标签为 $-1$ 和另一个为 $+1$ 的设定中解释的。因此，我们重新缩放类别特征，使真币的值为 $+1$，假币的值为 $-1$。

## 线性支持向量机

线性SVM是一种使用线性方程来确定类别分配的二元分类方法。基本公式表示为

$$y^{\text{pred}} = \text{sgn} (\boldsymbol{w}^\top \boldsymbol{x} + b),$$

其中 $\boldsymbol{x} \in \mathbb{R}^p$ 是特征空间中的一个点，sgn 是一个定义为

$$\text{sgn}(x) = \begin{cases} -1 & x < 0 \\ 0 & x = 0 \\ 1 & x > 0. \end{cases}$$

的函数。这里，$\boldsymbol{w} \in \mathbb{R}^p$ 表示一组系数，$\boldsymbol{w}^\top \boldsymbol{x}$ 是点积，$b$ 是一个标量系数。线性函数使用由 $\boldsymbol{w}$ 和 $b$ 定义的超平面来分隔特征空间。超平面一侧的点被赋予正结果（$+1$），而另一侧的点被赋予负结果（$-1$）。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_176_0.png)

我们首先实现一个朴素的线性SVM模型。下面的代码包含一个线性SVM的Python实现，使用一个类来存储系数 $w$ 和 $b$。实际上，对图5.9中纸币训练集的目视检查表明，二维特征集可以大致沿着“方差”为零的垂直轴进行分割。大多数正结果在轴的右侧，大多数负结果在轴的左侧。由于 $w$ 是垂直于该平面的向量，我们手动选择

$$w = \begin{bmatrix} w_{variance} \\ w_{skewness} \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \quad b = 0.$$

我们通过计算**准确率分数**来评估线性SVM的准确性，即被准确预测的样本比例。

```python
# Linear Support Vector Machine (SVM) class
class LinearSVM:
    # Initialize the Linear SVM with weights w and bias b
    def __init__(self, w, b):
        self.w = pd.Series(w)
        self.b = float(b)

    # Call method to compute the decision function using the input data X
    def __call__(self, X):
        return np.sign(X.dot(self.w) + self.b)

    # String representation method for the Linear SVM class
    def __repr__(self):
        return f"LinearSvm(w = {self.w.to_dict()}, b = {self.b})"

# Assume training set is available, split into features X_train and outputs y_train
# Assume test set is available, split into features X_test and outputs y_test

# Visual estimate of w and b for a linear classifier
w = pd.Series({"variance": 1, "skewness": 0})
b = 0

# create an instance of LinearSVM
svm = LinearSvm(w, b)

# predictions for the training set
y_pred = svm(X_test)

# fraction of correct predictions
accuracy = sum(y_pred == y_test) / len(y_test)
```

达到的准确率为82.9%，这还不错，但如果使用比垂直直线更复杂的工具，我们肯定可以做得更好。图5.10中的散点图帮助我们理解SVM何时表现正确。仍然有许多点可以被正确分类，假负例和假正例的数量相似。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_178_0.png)

仅凭准确率分数并不总是评估二元分类器性能的可靠指标。例如，当一个结果明显比另一个更频繁时，一个总是预测更常见结果而不考虑特征向量的分类器，可以在完全错误地处理较不常见结果的情况下获得非常高的准确率分数。

此外，在许多应用中，假正例的后果可能与假负例的后果不同。因此，我们寻求一套更全面的指标来比较二元分类器。分类器的**灵敏度**衡量数据集中有多少实际正项被标记为正。另一方面，**精确度**计算被标记为正的项中有多少实际上是正的。在文献中，**马修斯相关系数（MCC）**被推荐作为二元分类器的可靠性能度量。上述模型达到了0.647的马修斯相关系数（MCC），85.7%的灵敏度和85.2%的精确度。

## 一个用于寻找最佳线性SVM分类器的线性优化模型

我们的目标是展示如何将训练一个最佳可能的线性分类器的问题，构建并求解为一个线性优化问题。一个训练集或验证集由 $n$ 个观测值 $(\boldsymbol{x}_i, y_i)$ 组成，其中 $y_i = \pm 1$ 且 $\boldsymbol{x}_i \in \mathbb{R}^p$，$i = 1, \dots, n$。训练任务是找到系数 $\boldsymbol{w} \in \mathbb{R}^p$ 和 $b \in \mathbb{R}$，以在验证集上实现高灵敏度和高精度。理想情况下，我们希望找到 $\boldsymbol{w}$ 和 $b$ 使得

$$\boldsymbol{w}^\top \boldsymbol{x}_i + b > 0, \quad \forall i : y_i = +1$$
$$\boldsymbol{w}^\top \boldsymbol{x}_i + b < 0, \quad \forall i : y_i = -1,$$

这可以合并为一个表达式：

$$y_i \left( \boldsymbol{w}^\top \boldsymbol{x}_i + b \right) > 0, \quad \forall i = 1, \dots, n.$$

这个条件没有对 $\boldsymbol{w}$ 或 $b$ 的尺度施加限制（即，如果条件对任何一对 $(\boldsymbol{w}, b)$ 成立，那么它对 $(\gamma \boldsymbol{w}, \gamma b)$ 也成立，其中 $\gamma > 0$）。因此，为了方便，我们对正确分类的点施加一个修正条件，确保“不等式成立的最小间隔为1”，这样在某种程度上，正负数据点之间就存在严格的分离：

$$y_i \left( \boldsymbol{w}^\top \boldsymbol{x}_i + b \right) \geq 1 \quad \forall i = 1, \dots, n.$$

这个条件被称为**硬间隔分类器**。间隔的大小（$+1$ 和 $-1$ 子集各自距离分隔线的距离）由 $\boldsymbol{w}$ 和 $b$ 的尺度决定。在实践中，找到能完美分离所有数据的 $\boldsymbol{w}$ 和 $b$ 并不总是可能的。

为此，当拟合SVM到数据时，通常使用通过最小化所谓的**铰链损失函数**得到的**软间隔分类器**。如果上述不等式无法满足，该函数等于等式左右两边之差；如果满足，则为0。给定参数 $\boldsymbol{w}$ 和 $b$，铰链损失函数定义为

$$\ell(\boldsymbol{x}, y) = \left( 1 - y \left( \boldsymbol{w}^\top \boldsymbol{x} + b \right) \right)^+,$$

其中符号 $z^+ = \max(0, z)$。对于任何误分类的点，铰链损失函数大于0，并且其增长与特征向量距离分离平面的远近成正比。

利用铰链损失函数，训练问题被表述为在所有数据样本上最小化铰链损失函数：

$$\min_{\boldsymbol{w}, b} \frac{1}{n} \sum_{i=1}^n \left( 1 - y_i \left( \boldsymbol{w}^\top \boldsymbol{x}_i + b \right) \right)^+.$$

实践表明，仅最小化这一项会产生 $\boldsymbol{w}$ 分量很大的分类器，这些分类器在新数据样本上表现不佳。因此，**正则化**添加了一项来惩罚 $\boldsymbol{w}$ 的大小。在大多数公式中，使用某种范数 $\|\boldsymbol{w}\|$ 进行正则化，通常是平方和，例如 $\|\boldsymbol{w}\|_2^2 = \sum_i w_i^2$。另一个选择是 $\|\boldsymbol{w}\|_1 = \sum_i |w_i|$，这类似于Lasso回归，可能导致稀疏的权重向量 $\boldsymbol{w}$（包含许多零分量），从而指示特征向量的哪些元素可以忽略不计，不影响分类。

## 5.5 一个完整示例

选择后一种函数得到目标函数

$$\min_{w,b} \left[ \lambda \|w\|_1 + \frac{1}{n} \sum_{i=1}^n \left( 1 - y_i(w^\top x_i + b) \right)^+ \right].$$

通过引入 $n$ 个辅助非负变量 $z_i \ge 0$，使得

$$y_i(w^\top x_i + b) \ge 1 - z_i, \quad \forall i = 1, \dots, n,$$

我们可以将拟合线性分类器的问题表述为

$$\begin{aligned}
\min \quad & \lambda \|w\|_1 + \frac{1}{n} \sum_{i=1}^n z_i \\
\text{s.t.} \quad & z_i \ge 1 - y_i(w^\top x_i + b), \quad \forall i = 1, \dots, n \\
& z_i \ge 0, \quad \forall i = 1, \dots, n \\
& w \in \mathbb{R}^p \\
& b \in \mathbb{R}.
\end{aligned}$$

这是关于决策变量 $w \in \mathbb{R}^p$、$b \in \mathbb{R}$ 和 $z \in \mathbb{R}^n$ 的原始优化问题，总共有 $n + p + 1$ 个未知数和 $2n$ 个约束条件。这可以通过通常的技术重新表述为一个线性优化问题，即令 $w = w^+ - w^-$，其中 $w^+$ 和 $w^-$ 是非负的。那么

$$\begin{aligned}
\min \quad & \lambda \sum_{j=1}^p (w_j^+ + w_j^-) + \frac{1}{n} \sum_{i=1}^n z_i \\
\text{s.t.} \quad & z_i \ge 1 - y_i \left( (w^+ - w^-)^\top x_i + b \right), \quad \forall i = 1, \dots, n \\
& z_i \ge 0, \quad \forall i = 1, \dots, n \\
& w^+, w^- \ge 0 \\
& b \in \mathbb{R}.
\end{aligned}$$

我们使用Pyomo实现SVM模型的调优。使用训练集创建一个线性优化问题的实例。此实现被表述为一个函数，该函数从训练数据和其他规范生成SVM对象的实例，并返回我们上面构建的SVM对象。

```python
def svm_linear(X, y, lambd=1):
    m = pyo.ConcreteModel("Linear SVM")

    # Use dataframe columns and index to index variables and constraints
    m.P = pyo.Set(initialize=X.columns)
    m.N = pyo.Set(initialize=X.index)

    # Decision variables
    m.wp = pyo.Var(m.P, domain=pyo.NonNegativeReals)
    m.wn = pyo.Var(m.P, domain=pyo.NonNegativeReals)
    m.b = pyo.Var()
    m.z = pyo.Var(m.N, domain=pyo.NonNegativeReals)

    @m.Expression(m.P)
    def w(m, p):
        return m.wp[p] - m.wn[p]

    @m.Objective(sense=pyo.minimize)
    def lasso(m):
        return sum(m.z[i] for i in m.N) / len(m.N) + lambd * sum(
            m.wp[p] + m.wn[p] for p in m.P
        )

    @m.Constraint(m.N)
    def hingeloss(m, i):
        return m.z[i] >= 1 - y[i] * (sum(m.w[p] * X.loc[i, p] for p in m.P) +
                                     m.b)

    return m

m = svm_linear(X_train, y_train)
SOLVER.solve(m)
w = pd.Series([m.w[p]() for p in m.P], index=m.P)
b = m.b()
linear_svm = LinearSVM(w, b)
```

这个新的分类器比之前的分类器表现更好，马修斯相关系数（MCC）为0.727，灵敏度为95.0%，精度为80.7%，准确率为85.8%（可视化见图5.11）。

正如我们所看到的，使用最优线性分类器获得的准确率高于我们最初创建的朴素分类器。图片显示，这是因为“分离超平面”在我们的特征空间中呈现出从左上到右下的倾斜形状。尽管我们设法显著提高了分类器相对于朴素分类器的准确率，但通过超越线性分类器并允许更复杂的模型，还有更显著的提升空间。

## 带有 $L_2$ 正则化项的线性SVM

我们现在将继续训练能够实现比非线性分类器更高准确率的非线性分类器。出于计算原因（如后面在“核技巧”中解释的），通常通过求解调优/拟合问题的对偶问题来拟合非线性分类器。因为通常从带有**二次正则化项** $\|\cdot\|_2$ 而非 $\|\cdot\|_1$ 的问题推导这个对偶问题，所以我们首先为带有二次惩罚项的线性SVM分类器的调优制定优化问题。

训练目标是最小化到误分类数据点的总距离，并带有正则化函数 $\|w\|_2^2$。由此产生的优化问题是一个带有线性约束的二次问题，即：

## 5.5 一个完整示例

![](img/348dec8ddc487993d0c40a0ca5a9ab74_182_0.png)

图5.11 描述线性SVM分类性能的散点图。

```
min \frac{1}{2}\|w\|_2^2 + \frac{c}{n} \sum_{i=1}^n z_i
s.t. \quad z_i \geq 1 - y_i(w^T x_i + b), \quad \forall i = 1, \dots, n
\quad z_i \geq 0, \quad \forall i = 1, \dots, n
\quad w \in \mathbb{R}^p
\quad b \in \mathbb{R}.
```

选择较大的 $c$ 值将减少误分类的数量和大小。代价将是更高的权重 $w$ 以及随之而来的过拟合训练数据的风险。以下代码表述了这个优化问题，返回生成的SVM作为输出，并使用通用非线性优化求解器 `ipopt` 进行求解。

```python
def svm_quadratic(X, y, c=1):
    m = pyo.ConcreteModel("SVM quadratic with L2 regularization")

    # Use dataframe columns and index to index variables and constraints
    m.P = pyo.Set(initialize=X.columns)
```

## 5.5 一个完整示例

```python
m.N = pyo.Set(initialize=X.index)

# Decision variables
m.w = pyo.Var(m.P)
m.b = pyo.Var()
m.z = pyo.Var(m.N, domain=pyo.NonNegativeReals)

@m.Objective(sense=pyo.minimize)
def qp(m):
    return sum(m.w[i] ** 2 for i in m.P) / 2 + (c / len(m.N)) * sum(
        m.z[i] for i in m.N
    )

@m.Constraint(m.N)
def hingeloss(m, i):
    return m.z[i] >= 1 - y[i] * (sum(m.w[p] * X.loc[i, p] for p in m.P) +
                                 m.b)

return m

m = svm_quadratic(X_train, y_train)
pyo.SolverFactory("ipopt").solve(m)
w = pd.Series([m.w[p]() for p in m.P], index=m.P)
b = m.b()
quadratic_svm = LinearSVM(w, b)
```

所得线性分类器的性能与之前的非常相似。事实上，它的马修斯相关系数（MCC）为0.730，灵敏度为93.6%，精确度为82.0%，准确率为86.2%。尽管如此，这有助于我们向使用非线性分类器迈进。我们现在将推导上述优化问题的对偶形式。

## 对偶形式

上述线性SVM的对偶形式提供了对SVM工作原理的深入理解，并且对于将SVM扩展到非线性分类至关重要。对偶形式首先创建一个可微的拉格朗日函数，其中包含对偶变量 $\alpha_i \geq 0$ 和 $\beta_i \geq 0$，其中 $i = 1, \dots, n$：

$$\mathcal{L} = \frac{1}{2} \|\mathbf{w}\|_2^2 + \frac{c}{n} \sum_{i=1}^n z_i + \sum_{i=1}^n \alpha_i \left(1 - z_i - y_i(\mathbf{w}^\top \mathbf{x}_i + b)\right) + \sum_{i=1}^n \beta_i(-z_i).$$

为了对原始决策变量 $\mathbf{w}$、$b$ 和 $z$ 最小化此拉格朗日函数，我们对原始变量求偏导数并令其等于零，得到以下方程：

$$\frac{\partial \mathcal{L}}{\partial z_i} = \frac{c}{n} - \alpha_i - \beta_i = 0 \implies 0 \leq \alpha_i \leq \frac{c}{n}$$

$$\frac{\partial \mathcal{L}}{\partial \mathbf{w}} = \mathbf{w} - \sum_{i=1}^n \alpha_i y_i \mathbf{x}_i = 0 \implies \mathbf{w} = \sum_{i=1}^n \alpha_i y_i \mathbf{x}_i$$

$$\frac{\partial \mathcal{L}}{\partial b} = -\sum_{i=1}^n \alpha_i y_i = 0 \implies \sum_{i=1}^n \alpha_i y_i = 0.$$

这些可以整理成一个关于 $n$ 个变量 $\alpha_i$（$i = 1, \dots, n$）的标准二次优化问题：

$$\min \quad \frac{1}{2} \sum_{i=1}^n \sum_{j=1}^n \alpha_i \alpha_j y_i y_j (\mathbf{x}_i^\top \mathbf{x}_j) - \sum_{i=1}^n \alpha_i$$

$$\text{s.t.} \quad \sum_{i=1}^n \alpha_i y_i = 0$$

$$\alpha_i \in \left[0, \frac{C}{n}\right], \quad \forall i = 1, \dots, n.$$

因此，得到的对偶问题也是一个关于 $\alpha$ 的二次优化问题。容易验证两个问题之间存在强对偶性，因为原始问题和对偶问题都是容易（严格）可行的。我们可以使用一个对称的 $n \times n$ **Gram矩阵**来表述对偶问题，该矩阵定义为

$$G = \begin{bmatrix} (y_1 \mathbf{x}_1^\top) (y_1 \mathbf{x}_1) & \dots & (y_1 \mathbf{x}_1^\top) (y_n \mathbf{x}_n) \\ \vdots & \ddots & \vdots \\ (y_n \mathbf{x}_n^\top) (y_1 \mathbf{x}_1) & \dots & (y_n \mathbf{x}_n^\top) (y_n \mathbf{x}_n) \end{bmatrix}.$$

使用这个矩阵，问题可以表述为

$$\min \quad \frac{1}{2} \boldsymbol{\alpha}^\top G \boldsymbol{\alpha} - \sum_{i=1}^n \alpha_i$$

$$\text{s.t.} \quad \sum_{i=1}^n \alpha_i y_i = 0$$

$$\alpha_i \in \left[0, \frac{C}{n}\right], \quad \forall i = 1, \dots, n.$$

与原始问题相比，对偶形式似乎将决策变量的数量从 $n + p + 1$ 减少到了 $n$。这是以引入一个具有 $n^2$ 个系数和潜在 $n^3$ 阶处理时间的稠密矩阵为代价的。对于大型训练集（其中 $n \sim 10^4 - 10^6$ 甚至更大），这将成为一项计算成本极高的任务。此外，对于 $p < n$ 的情况，Gram矩阵将是秩亏的。我们可以通过引入 $n \times p$ 矩阵 $F$ 来避免计算和存储完整的Gram矩阵 $G$：

$$F = \begin{bmatrix} y_1 \mathbf{x}_1^\top \\ y_2 \mathbf{x}_2^\top \\ \vdots \\ y_n \mathbf{x}_n^\top \end{bmatrix},$$

这样 $G = F F^\top$。然后，我们可以通过关系式 $\mathbf{w} = F^\top \boldsymbol{\alpha}$ 轻松地从对偶最优解恢复原始最优解。优化问题变为

$$\min \frac{1}{2} \boldsymbol{w}^\top \boldsymbol{w} - \mathbf{1}^\top \boldsymbol{\alpha}$$
$$\text{s.t.} \quad \boldsymbol{y}^\top \boldsymbol{\alpha} = 0$$
$$\boldsymbol{w} = F^\top \boldsymbol{\alpha}$$
$$0 \le \alpha_i \le \frac{c}{n}$$
$$\boldsymbol{w} \in \mathbb{R}^p$$
$$\boldsymbol{\alpha} \in \mathbb{R}^n.$$

关于原始解的另一部分（SVM由两部分组成：$\boldsymbol{w}$ 和 $b$），我们可以通过考虑对偶变量的互补条件来恢复偏置项 $b$。如果 $\beta_i > 0$（等价于 $\alpha_i < \frac{c}{n}$），则松弛变量 $z_i$ 为零。如果 $\alpha_i > 0$，则 $1 - y_i(\boldsymbol{w}^\top \boldsymbol{x}_i + b)$。将这些事实结合起来，可以得到 $b$ 的公式，即

$$b = y_i - \boldsymbol{w}^\top \boldsymbol{x}_i, \quad \forall i = 1, \dots, n \quad \text{s.t.} \quad 0 < \alpha_i < \frac{c}{n}.$$

```python
def svm_dual(X, y, c=1):
    m = pyo.ConcreteModel("Linear SVM Dual")

    # Use dataframe columns and index to index variables and constraints
    m.P = pyo.Set(initialize=X.columns)
    m.N = pyo.Set(initialize=X.index)

    # Model parameters
    F = X.mul(y, axis=0)
    m.C = pyo.Param(initialize=c / len(m.N))

    # Decision variables
    m.w = pyo.Var(m.P)
    m.a = pyo.Var(m.N, bounds=(0, m.C))

    @m.Objective(sense=pyo.minimize)
    def dualqp(m):
        return sum(m.w[i] ** 2 for i in m.P) / 2 - sum(m.a[i] for i in m.N)

    @m.Constraint()
    def bias(m):
        return sum(y.loc[i] * m.a[i] for i in m.N) == 0

    @m.Constraint(m.P)
    def projection(m, p):
        return m.w[p] == sum(F.loc[i, p] * m.a[i] for i in m.N)

    return m

m = svm_dual(X_train, y_train)
pyo.SolverFactory("ipopt").solve(m)
```

```python
# Extract the optimal values of w and b
w = pd.Series([m.w[p]() for p in m.P], index=m.P)
a = pd.Series([m.a[i]() for i in m.N], index=m.N)

# Find alpha closest to the center of [0, c/n]
i = a.index[(a - m.C / 2).abs().argmin()]
b = y_train.loc[i] - X_train.loc[i, :].dot(w)
dual_svm = LinearSVM(w, b)
```

使用对偶形式训练的线性分类器的马修斯相关系数（MCC）为0.752，灵敏度为92.6%，精确度为85.7%，准确率为87.6%。

## 核化（非线性）SVM与核技巧

我们现在将介绍核化（非线性）支持向量机的概念。尽管此类SVM几乎总是通过求解对偶问题来解决（如上文论证所示，其维度远小于原始问题），但我们首先通过原始问题进行推导，以提供更多的直观理解。

线性SVM假设存在一个线性超平面可以将带标签的数据点集分开。然而，这通常是不可能的，因此需要某种非线性方法，即通过非线性变换来扩展特征向量

$$\boldsymbol{x} \rightarrow \phi(\boldsymbol{x}),$$

其中 $\phi(\boldsymbol{x})$ 是一个将 $\boldsymbol{x}$ 映射到更高维特征空间的函数。也就是说，$\phi: \mathbb{R}^p \rightarrow \mathbb{R}^d$，其中 $d \geq p$。额外的维度可能包括诸如 $\boldsymbol{x}$ 中各项的幂、这些项的乘积或其他类型的非线性变换等特征。通过这种方式，SVM有了更多的“操作空间”来尝试将一个点与另一个点分开。

对应于这样的变换向量，我们有一个二元分类工具，由下式给出

$$y^{\text{pred}} = \text{sgn}\left(\boldsymbol{w}^\top \phi(\boldsymbol{x}) + b\right).$$

与之前一样，我们希望找到一个 $\boldsymbol{w} \in \mathbb{R}^d$ 的选择，使得软间隔分类器满足

$$y_i\left(\boldsymbol{w}^\top \phi(\boldsymbol{x}_i) + b\right) \geq 1 - z_i, \quad \forall i = 1, \ldots, n.$$

使用与之前相同的机制，我们为 $\|\cdot\|_2^2$ 正则化问题建立拉格朗日函数：

$$\mathcal{L} = \frac{1}{2}\|\boldsymbol{w}\|_2^2 + \frac{c}{n}\sum_{i=1}^n z_i + \sum_{i=1}^n \alpha_i\left(1 - z_i - y_i\left(\boldsymbol{w}^\top \phi(\boldsymbol{x}_i) + b\right)\right) + \sum_{i=1}^n \beta_i(-z_i),$$

然后对其求偏导数以找到

$$\frac{\partial \mathcal{L}}{\partial z_i} = \frac{c}{n} - \alpha_i - \beta_i = 0 \implies 0 \leq \alpha_i \leq \frac{c}{n}$$
$$\frac{\partial \mathcal{L}}{\partial \boldsymbol{w}} = \boldsymbol{w} - \sum_{i=1}^n \alpha_i y_i \phi(\boldsymbol{x}_i) = 0 \implies \boldsymbol{w} = \sum_{i=1}^n \alpha_i y_i \phi(\boldsymbol{x}_i)$$
$$\frac{\partial \mathcal{L}}{\partial b} = -\frac{c}{n}\sum_{i=1}^n \alpha_i y_i = 0 \implies \sum_{i=1}^n \alpha_i y_i = 0.$$

这与线性支持向量机的情况类似，但现在权重向量 $w \in \mathbb{R}^d$ 可能处于一个具有非线性特征的高维空间中。通过代数推导，我们再次得到一个关于 $n$ 个变量 $\alpha_i$（$i = 1, \dots, n$）的二次问题：

$$\min \frac{1}{2} \sum_{i=1}^n \sum_{j=1}^n \alpha_i \alpha_j y_i y_j \phi(x_i)^T \phi(x_j) - \sum_{i=1}^n \alpha_i$$
$$\text{s.t.} \sum_{i=1}^n \alpha_i y_i = 0$$
$$\alpha_i \in \left[0, \frac{c}{n}\right], \quad \forall i = 1, \dots, n,$$

其中，对于新点 $x$ 的最终分类器由下式给出：

$$y^{\text{pred}} = \text{sgn}\left(w^T \phi(x) + b\right) = \text{sgn}\left(\sum_{i=1}^n \alpha_i y_i \phi(x_i)^T \phi(x) + b\right).$$

如果你观察上面的优化问题和相应的分类器工具，这是一个有趣的情况：分离超平面嵌入在由映射 $\phi(x)$ 确定的非线性特征的高维空间中，但训练和使用分类器所需的所有信息仅仅是内积 $\phi(x_i)^T \phi(x_j)$ 和 $\phi(x_i)^T \phi(x)$，而不是“原始的” $\phi(x_i)$ 和 $\phi(x)$ 值。如果我们有一个函数 $K(x, z)$ 能返回 $\phi(x)^T \phi(z)$ 的值，那么我们就永远不需要实际计算 $\phi(x)$、$\phi(z)$ 或它们的内积。

**Mercer定理**则反其道而行之，它指定了一个函数 $K(x, z)$ 可以表示为某个 $\phi(x)$ 的内积的条件。如果 $K(x, z)$ 是对称的，即 $K(x, z) = K(z, x)$，并且对于任意点集 $x_1, x_2, \dots, x_n$ 构造的Gram矩阵

$$\begin{bmatrix} K(x_1, x_1) & \dots & K(x_1, x_n) \\ \vdots & \ddots & \vdots \\ K(x_n, x_1) & \dots & K(x_n, x_n) \end{bmatrix}$$

是半正定的，那么就存在某个 $\phi(x)$ 使得 $K(x, z)$ 是一个内积。我们称这样的函数为**核函数**。其实际意义在于，我们可以使用核函数来训练和实现非线性分类器，而无需计算高维特征。这一显著结果被称为**核技巧**。

为了利用核技巧，我们假设已经确定了一个合适的核函数 $K(x, z)$，然后将所有 $\phi(x_i)^T \phi(x)$ 的实例替换为该核函数。“核化”的支持向量机由以下问题的解给出：

$$\min \frac{1}{2} \sum_{i=1}^n \sum_{j=1}^n \alpha_i \alpha_j y_i y_j K(x_i, x_j) - \sum_{i=1}^n \alpha_i$$
$$\text{s.t.} \sum_{i=1}^n \alpha_i y_i = 0$$
$$\alpha_i \in \left[0, \frac{c}{n}\right], \quad \forall i = 1, \dots, n,$$

其中

$$b = y_i - \sum_{j=1}^n \alpha_j y_j K(\mathbf{x}_j, \mathbf{x}_i), \quad \forall i = 1, \dots, n \quad \text{s.t.} \quad 0 < \alpha_i < \frac{c}{n}.$$

最终的分类器由下式给出：

$$y^{\text{pred}} = \text{sgn} \left( \sum_{i=1}^n \alpha_i y_i K(\mathbf{x}_i, \mathbf{x}) + b \right).$$

为了得到更紧凑的公式，我们可以定义 $n \times n$ 的正对称半正定Gram矩阵

$$G = \begin{bmatrix} y_1 y_1 K(\mathbf{x}_1, \mathbf{x}_1) & \dots & y_1 y_n K(\mathbf{x}_1, \mathbf{x}_n) \\ \vdots & \ddots & \vdots \\ y_n y_1 K(\mathbf{x}_n, \mathbf{x}_1) & \dots & y_n y_n K(\mathbf{x}_n, \mathbf{x}_n) \end{bmatrix}.$$

与线性支持向量机的情况一样，对应于二次优化对偶问题的Gram矩阵可能不是满秩的，这会导致一些数值问题。为了解决这个问题，我们可以将 $G$ 分解为 $G = FF^\top$，其中 $F$ 的维度为 $n \times q$，$q$ 是 $G$ 的秩。这种分解不是唯一的。如下文的Python代码所示，一种合适的分解是谱分解 $G = U \Lambda U^T$，其中 $\Lambda$ 是一个 $q \times q$ 的非零特征值对角矩阵，$U$ 是一个 $n \times q$ 的正规矩阵，满足 $U^\top U = I_q$。那么

$$F = U \Lambda^{1/2}.$$

一旦完成此分解，核化支持向量机的优化问题就与线性支持向量机在对偶公式中的问题相同：

$$\begin{aligned} \min \quad & \frac{1}{2} \boldsymbol{\alpha}^\top F F^\top \boldsymbol{\alpha} - \mathbf{1}^\top \boldsymbol{\alpha} \\ \text{s.t.} \quad & \sum_{i=1}^n \alpha_i y_i = 0 \\ & 0 \le \alpha_i \le \frac{c}{n} \quad \forall i = 1, \dots, n \\ & \boldsymbol{\alpha} \in \mathbb{R}^n. \end{aligned}$$

结果是一个关于对偶系数 $\boldsymbol{\alpha}$ 和辅助变量 $\mathbf{v}$ 的二次问题：

$$\begin{aligned} \min \quad & \frac{1}{2} \mathbf{v}^\top \mathbf{v} - \mathbf{1}^\top \boldsymbol{\alpha} \tag{5.9} \\ \text{s.t.} \quad & \mathbf{y}^\top \boldsymbol{\alpha} = 1 \\ & \mathbf{v} = F^\top \boldsymbol{\alpha} \\ & 0 \le \alpha_i \le \frac{c}{n} \quad \forall i = 1, \dots, n \\ & \mathbf{v} \in \mathbb{R}^q \\ & \boldsymbol{\alpha} \in \mathbb{R}^n. \end{aligned}$$

## 5.5 一个完整的例子

总之，训练线性支持向量机和核化支持向量机的本质区别在于需要计算和分解Gram矩阵。结果是一组非零系数 $\alpha_i > 0$，它们定义了一组支持向量 $\mathcal{SV}$。然后分类器由下式给出：

$$y^{\text{pred}} = \text{sgn}\left(\sum_{i \in \mathcal{SV}} \alpha_i y_i K(\boldsymbol{x}_i, \boldsymbol{x}) + b\right).$$

以下代码使用3阶多项式核（这对应于在特征向量中包含所有特征直到3次幂）实现了该模型，并使用非线性求解器 `ipopt` 进行求解。

```python
class KernelSVM:
    # Initialize the Kernel SVM with weights and bias
    def __init__(self, X, y, a, b, kernel):
        self.X = np.array(X)
        self.u = np.multiply(np.array(a), np.array(y))
        self.b = b
        self.kernel = kernel

    # Call method to compute the decision function using the input dataframe Z
    def __call__(self, Z):
        K = [
            [self.kernel(self.X[i, :], Z.loc[j, :]) for j in Z.index]
            for i in range(len(self.X))
        ]
        y_pred = np.sign((self.u @ K) + self.b)
        return pd.Series(y_pred, index=Z.index)

def svm_kernel_model(X, y, c=1, tol=1e-8, kernel=lambda x, z: x @ z):
    # Convert to numpy arrays for speed improvement
    n, p = X.shape
    X_ = X.to_numpy()
    y_ = y.to_numpy()

    # Gram matrix
    G = np.zeros((n, n))
    for i in range(n):
        for j in range(i, n):
            G[j, i] = G[i, j] = y_[i] * y_[j] * kernel(X_[i, :], X_[j, :])

    # Factor the Gram matrix
    eigvals, eigvecs = np.linalg.eigh(G)
    idx = eigvals >= tol * max(eigvals)
    F = pd.DataFrame(eigvecs[:, idx] @ np.diag(np.sqrt(eigvals[idx])),
                     index=X.index)

    # Build model
    m = pyo.ConcreteModel("SVM with kernel")

    # Use dataframe columns and index to index variables and constraints
    m.Q = pyo.Set(initialize=F.columns)
    m.N = pyo.Set(initialize=F.index)

    # Model parameters
    m.C = pyo.Param(initialize=c / len(m.N))

    # Decision variables
    m.u = pyo.Var(m.Q)
    m.a = pyo.Var(m.N, bounds=(0, m.C))

    @m.Objective(sense=pyo.minimize)
    def kernelqp(m):
        return sum(m.u[i] ** 2 for i in m.Q) / 2 - sum(m.a[i] for i in m.N)

    @m.Constraint()
    def bias(m):
        return sum(y.loc[i] * m.a[i] for i in m.N) == 0

    @m.Constraint(m.Q)
    def projection(m, q):
        return m.u[q] == sum(F.loc[i, q] * m.a[i] for i in m.N)

    return m

def svm_kernel(X, y, c=1, tol=1e-8, kernel=lambda x, z: x @ z):
    # create an optimization model for SVM binary classifier using a kernel
    m = svm_kernel_model(X, y, c=c, tol=tol, kernel=kernel)

    # Solve with the interior point method
    SOLVER_NLO.solve(m)

    # Extract solution
    sol = pd.Series([m.a[i]() for i in m.N], index=m.N)

    # Find b by locating a closest to the center of [0, c/n]
    i = sol.index[(sol - m.C / 2).abs().argmin()]
    b = y.loc[i] - sum(
        [sol[j] * y.loc[j] * kernel(X.loc[j, :], X.loc[i, :]) for j in m.N]
    )

    # Display the support vectors
    y_support = pd.Series(
        [1 if m.a[i]() > 1e-4 * m.C else -1 for i in m.N], index=X.index
    )
    scatter_labeled_data(
        X,
        y_support,
        colors=["b", "y"],
```

labels=["支持向量 1", "支持向量 2"],
)

# 寻找支持向量
SV = [i for i in m.N if m.a[i]() > 1e-3 * m.C]

return KernelSVM(X.loc[SV, :], y.loc[SV], sol.loc[SV], b, kernel)
```

这个新分类器比之前的性能更好，其马修斯相关系数（MCC）为0.820，灵敏度为88.0%，精确度为95.9%，准确率为90.9%。
能够使用特征的非线性变换使我们获得了0.1的马修斯相关系数值提升。这一改进在图5.12中也清晰可见。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_191_0.png)

## 练习

**练习 5.1** 将以下优化问题重新表述为一个等价的线性优化问题：

$$\min \sum_{i=1}^n \max \left\{ i + \boldsymbol{a}_1^\top \boldsymbol{y}, i \left( 1 + \boldsymbol{a}_2^\top \boldsymbol{x} \right) \right\}$$
$$\text{s.t.} \quad \frac{(1 + b_i x_i)}{1 + y_i} \leq 1 \quad \forall i = 1, \dots, n$$
$$\exp \left( 1 + 3 \boldsymbol{a}_2^\top \boldsymbol{x} \right) \leq 1$$
$$\boldsymbol{x}, \boldsymbol{y} \geq 0,$$

其中 $\boldsymbol{a}_1, \boldsymbol{a}_2, \boldsymbol{b} \in \mathbb{R}^n$ 是常数。

### **练习 5.2**

(a) 下列矩阵是正定、半正定、不定、半负定还是负定的？

$$A = \begin{bmatrix} 0 & 2 & 1 \\ 2 & 0 & -3 \\ 1 & -3 & 0 \end{bmatrix}$$

(b) 对于哪些 $x$ 值，矩阵 $A(x)$ 是正定的？对于哪些 $x$ 值，矩阵 $A(x)$ 是负定的？

$$A(x) = \begin{bmatrix} x & -1 & 3 \\ -1 & 1 & 0 \\ 3 & 0 & 2 \end{bmatrix}$$

(c) 通过证明函数 $f(x, y) = e^{x-y} + x^6 - \ln(x)$ 的海森矩阵是半正定的，来证明该函数是凸函数。

### **练习 5.3**

- (a) 证明两个凸集的交集是凸集。
- (b) 证明任意数量凸集的交集是凸集。
- (c) 给出一个例子，说明两个凸集的并集不一定是凸集。

**练习 5.4** 使用凸函数的以下三个性质，以三种不同的方式证明 $f(x) = x^2$ 是凸函数：

- (a) 对于 $0 < \theta < 1$，有 $f(\theta x + (1-\theta)y) \leq \theta f(x) + (1-\theta)f(y)$。
- (b) $f(y) \geq f(x) + \nabla_x f(x)^\top (y - x)$。
- (c) 对于所有 $x$，海森矩阵是半正定的。

172

5 凸优化

**练习 5.5** 使用拉格朗日函数找到以下问题的驻点：

$$\begin{aligned} \min \quad & 5x - 3y \\ \text{s.t.} \quad & x^2 + y^2 = 136 \\ & x, y \in \mathbb{R}. \end{aligned}$$

**练习 5.6** 陈述以下问题的KKT条件，并利用它们找到其全局最小值：

$$\begin{aligned} \min \quad & x^2 + y^2 \\ \text{s.t.} \quad & x + y \geq 4 \\ & x, y \in \mathbb{R}. \end{aligned}$$

**练习 5.7** 考虑以下问题：

$$\begin{aligned} \max \quad & \ln(x + 1) + y \\ \text{s.t.} \quad & 2x + y \leq 3 \\ & x, y \geq 0. \end{aligned}$$

- (a) 证明函数 $f(x, y) = \ln(x + 1) + y$ *不是*凸函数。
- (b) 将该问题重新表述为一个等价的凸最小化问题。
- (c) 写出KKT条件，并找到(b)中所述问题的全局最小值。

**练习 5.8** 考虑以下问题（注意它不是凸问题）：

$$\begin{aligned} \min \quad & f(x) = x^3 - x^2 + 5 \\ \text{s.t.} \quad & f(x) \geq \max\{e^x, x + 2\}. \end{aligned}$$

- (a) 陈述该问题的KKT条件。
- (b) 找到最小化 $f(x)$ 的*无约束*问题的两个驻点，并确定每个驻点是否对应一个最小值。
- (c) 证明(b)中得到的每个最小值都满足KKT条件。这个/这些解是否也是约束问题的最优解？

**练习 5.9** 考虑一种由两种成分（标记为A和B）制成的产品。我们可以用A和B的任何组合来制造该产品，但我们可以收取的价格取决于所选成分的数量。如果我们用 $x_A$ 和 $x_B$ 表示我们为产品选择的成分A和B的数量，那么我们产品的价格由 $12\sqrt{x_A} + 10\sqrt{x_B}$ 给出。成分A的单位成本是2，成分B的单位成本是5。建立并求解一个优化问题，以确定使利润最大化的成分A和B的最优组合。

**练习 5.10** 一辆车行驶了一段长度为 $t$ 的时间。它首先以速度 $s_1$ 行驶了 $t_1$ 个时间单位，然后在剩余时间（因此 $t = t_1 + t_2$）内加速并以速度 $s_2 > s_1$ 行驶了 $t_2$ 个时间单位。车辆以速度 $s$ 行驶时，单位时间使用的能量由函数 $u(s) = s^\alpha$ 给出，其中 $\alpha > 1$。

## 练习

(a) 证明函数 $u(s)$ 是凸函数。

(b) 车辆在整个时间段 $t$ 内的平均速度定义为

$$\bar{s} = \frac{t_1 s_1 + t_2 s_2}{t}.$$

利用 $u(s)$ 的凸性，证明以速度 $\bar{s}$ 行驶 $t$ 个时间单位所使用的能量，小于先以速度 $s_1$ 行驶 $t_1$ 个时间单位，再以速度 $s_2$ 行驶 $t_2$ 个时间单位所使用的能量。

(c) 现在假设车辆必须行驶 $D$ 公里，并且必须在 $B$ 小时内到达最终目的地。然而，它还必须在 $A$ 小时内在距离 $d_1 < D$ 处接一位乘客。如果目标是最小化总使用能量，车辆的最优速度是多少？

(d) 你能对你在问题(c)中得到的解的结构给出一个直观的解释吗？

# 6
## 锥优化

#### 6.1 引言

在第5章中，我们声称简单问题与困难问题的分水岭在于它们的凸性状态。然而，凸优化问题是一个非常广泛的类别，其缺点之一是其对偶问题并不总是容易获得；参见第5.3节的讨论。鉴于同时求解原始问题和对偶问题的计算优势，一个自然的问题出现了：是否存在一个凸优化问题的子类，它既能充分表达以建模相关的现实问题，同时又允许我们像线性优化那样系统地推导出对偶问题？

答案是肯定的，这就是**锥优化问题**，它是凸优化问题的一个特定类别，包含线性优化作为其特例：

线性优化 $\subset$ 锥优化 $\subset$ 凸优化。

用于表述锥问题的符号类似于线性优化：

$$\begin{aligned}
\min \quad & c^\top x \\
\text{s.t.} \quad & A_i x + b_i \in K_i, \quad i = 1, \dots, m \\
& x \in \mathbb{R}^n,
\end{aligned}$$

其中集合 $K_i$ 被称为**锥**。我们现在将通过一个例子来介绍如何这样表述一个非线性问题。

> **例 6.1（经济订货量）** 经济订货量（EOQ）是库存管理中的一个经典问题，最早在 [Har15] 中提出。这个优化模型旨在确定能使维持特定物品库存成本最小化的订货量。

设 $h$ 为持有物品的年成本，包括任何融资费用，$c$ 为下订单和接收订单的固定成本，$d$ 为年需求量。如果订购数量为 $x$ 的产品，下订单的成本为 $c$，导致每件商品的订单成本为 $x/c$。假设需求在时间上是均匀的，需求耗尽库存将需要 $x/d$ 年，因此一件商品平均将在库存中停留 $x/2d$ 年，产生成本 $hx/2d$。为了最小化每件商品的平均成本，我们最小化函数

$$\frac{hx}{2d} + \frac{c}{x},$$

该函数乘以 $d$ 后，等价于最小化函数
$$f(x) = \frac{hx}{2} + \frac{cd}{x},$$
这将在后面简化符号。EOQ是使 $f(x)$ 最小化的 $x$ 值，即以下优化问题的最优解：
$$EOQ = \arg \min_{x} \quad f(x) = \frac{hx}{2} + \frac{cd}{x} \tag{6.1}$$
$$\text{s.t.} \quad x > 0.$$
图6.1说明了该问题的性质及其最优解。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_196_0.png)

**图 6.1** 对于一个 $h = 0.75$、$c = 500$、$d = 10,000$ 的EOQ问题实例，总成本及其两项的可视化。

鉴于定义域相当简单，我们可以通过将 $f(x)$ 的导数设为零并求解所得方程来解析地推导出EOQ问题的解，得到
$$EOQ = x^{opt} = \sqrt{\frac{2cd}{h}}$$
$$f^{opt} = f(x^{opt}) = \sqrt{2cdh}.$$
使用图6.1中的参数，最优订货量为 $x^{opt} \approx 3651.48$ 件，导致最优成本为 $f^{opt} \approx 2738.61$。
如果问题涉及多种产品，需要订购数量 $x_1, x_2, \dots, x_n$，并受仓库总容量约束
$$x_1 + \dots + x_n \leq C,$$
那么解析解将不再容易获得。因此，我们现在将展示如何将上述优化问题表述为一个简单的锥问题，该问题可以

#### 6.1 引言

可以很容易地验证目标函数 $f(x)$ 是一个凸函数，因此，该问题可以使用任何凸优化求解器来求解。然而，它是一种特殊类型的凸问题，我们将在下面的重新表述中明确这一点。通过引入第二个辅助决策变量 $y \ge 1/x$，可以将 (6.1) 的目标函数线性化。由此产生的优化问题是

$$\begin{aligned} \min \quad & f(x,y) = \frac{hx}{2} + cdy \\ \text{s.t.} \quad & xy \ge 1 \\ & x,y > 0. \end{aligned}$$

该问题的最优解总是满足 $y = 1/x$，因为目标函数中的系数 $cd$ 是正的，因此 $y$ 会尽可能小。这个问题有两个决策变量，一个线性目标函数和一个双曲线约束 $xy \ge 1$。图 6.2 展示了该优化问题的结构和最优解。

![img/348dec8ddc487993d0c40a0ca5a9ab74_197_0.png](img/348dec8ddc487993d0c40a0ca5a9ab74_197_0.png)

**图 6.2** EOQ 问题重新表述为具有双曲线约束的线性目标问题。

利用两个变量的非负性（这意味着 $x + y \ge 0$），约束 $xy \ge 1$ 可以使用以下技巧重新表述：

$$\begin{aligned} xy \ge 1 & \iff 4xy \ge 4 \iff (x+y)^2 - (x-y)^2 \ge 4 \\ & \iff \left\| \begin{bmatrix} 2 \\ x-y \end{bmatrix} \right\|_2 \le x+y, \end{aligned}$$

其中 $\|u\|_2 = \sqrt{u_1^2 + \cdots + u_n^2}$ 是向量 $u \in \mathbb{R}^n$ 的 2-范数。最终的约束被称为二阶锥优化约束（SOCO 约束），EOQ 问题可以重写为以下二阶锥优化（SOCO）问题：

$$\begin{aligned} \min \quad & f(x,y) = \frac{hx}{2} + cdy \\ \text{s.t.} \quad & \left\| \begin{bmatrix} 2 \\ x - y \end{bmatrix} \right\|_2 \leq x + y \\ & x, y \geq 0. \end{aligned}$$

通常，具有这类约束的问题比一般的凸问题更易于处理和求解。这一事实背后的原因之一是，与线性优化（LO）问题类似，我们可以相对容易地构建对偶问题。正如我们将在本章后面演示的那样，对偶问题可以以更自动化的方式构建，绕过第 5 章中概述的通过拉格朗日函数进行的广泛推导。在本例中，对偶问题是

$$\begin{aligned} \max \quad & -2\lambda_1 \\ \text{s.t.} \quad & \begin{bmatrix} h/2 \\ cd \end{bmatrix} = \begin{bmatrix} 0 & 1 & 1 \\ 0 & -1 & 1 \end{bmatrix} \begin{bmatrix} \lambda_1 \\ \lambda_2 \\ \lambda_3 \end{bmatrix} + \begin{bmatrix} \mu_1 \\ \mu_2 \end{bmatrix} \\ & \left\| \begin{bmatrix} \lambda_1 \\ \lambda_2 \end{bmatrix} \right\|_2 \leq \lambda_3 \\ & \begin{bmatrix} \mu_1 \\ \mu_2 \end{bmatrix} \in \mathbb{R}^2_+ \\ & \lambda \in \mathbb{R}^3. \end{aligned}$$

Pyomo 内核库为使用 Pyomo 进行高级应用开发提供了一个实验性的建模接口。特别是，内核库为使用 Mosek 或 Gurobi 商业求解器的锥约束提供了直接支持。Pyomo 到锥求解器的接口包括六种形式的锥约束。`conic.quadratic` 约束表示为

$$\sum_i x_i^2 \leq r^2, \quad r \geq 0,$$

其中项 $x_i$ 和 $r$ 是 `pyomo.kernel` 变量。

上述给出的 SOCO 形式需要重新表述才能与 Pyomo 的 `conic.quadratic` 约束一起使用。第一步是引入旋转坐标 $t = x + y$ 和 $v = x - y$，并引入一个具有固定值的新变量 $u = 2$，以适应 Pyomo 的二次约束模型，

$$\begin{aligned} \min \quad & f(x,y) = \frac{hx}{2} + cdy \\ \text{s.t.} \quad & t = x + y \\ & u = 2 \\ & v = x - y \\ & u^2 + v^2 \leq t^2 \\ & x, y, t, u, v \geq 0. \end{aligned}$$

### 6 锥优化

这个包含变量 $t, u, v, x, y$ 的模型版本可以直接在 Pyomo 中使用 `conic.quadratic` 实现。然而，该模型可以进一步简化为

$$\begin{aligned} \min \quad & f(u,v) = \frac{1}{4}[(h+2cd)t + (h-2cd)v] \\ \text{s.t.} \quad & u = 2 \\ & u^2 + v^2 \leq t^2 \\ & t, u, v \geq 0. \end{aligned}$$

我们现在可以使用 Pyomo 实现这个 EOQ 模型，如下所示：

```python
import pyomo.kernel as pmo

h = 0.75  # cost of holding one item for one year
c = 500.0  # cost of processing one order
d = 10000.0  # annual demand

m = pmo.block()

# define variables for conic constraints
m.u = pmo.variable(lb=0)
m.v = pmo.variable(lb=0)
m.t = pmo.variable(lb=0)

# relationships for conic constraints to decision variables
m.u_eq = pmo.constraint(m.u == 2)
m.q = pmo.conic.quadratic(m.t, [m.u, m.v])

# linear objective
m.eoq = pmo.objective(((h + 2 * c * d) * m.t + (h - 2 * c * d) * m.v) / 4)

# solve with 'mosek_direct' or 'gurobi_direct'
SOLVER = pmo.SolverFactory("mosek_direct")
SOLVER.solve(m)
```

最优解是 $EOQ = 3654.48$，与我们之前得到的解析解略有不同。这种差异可以归因于数值不精确性和所采用的特定建模方法。接下来，我们将探索利用 Pyomo 的功能来获得更精确的解。

`pyomo.kernel` 通过应用于锥求解器接口的 `.as_domain()` 方法，为锥求解器提供了额外的支持。添加 `.as_domain()` 允许使用常量、线性表达式或 "None" 来代替 Pyomo 变量。

`pyomo.kernel.conic.rotated_quadratic` 将约束表示为

$$\sum_i x_i^2 \leq 2r_1r_2, \quad r_1, r_2 \geq 0.$$

#### 6.1 引言

这使得可以通过引入一个具有固定值 $z^2 = 2$ 的辅助变量 $z$ 来直接表达双曲线约束 $xy \geq 1$，使得

$$xy \geq 1 \iff z^2 \leq 2xy, \quad \text{where } z^2 = 2.$$

现在要在 Pyomo 中实现的新模型表述是

$$\begin{aligned} \min \quad & f(x,y) = \frac{hx}{2} + cdy \\ \text{s.t.} \quad & z^2 \leq 2xy \\ & z = \sqrt{2} \\ & x,y > 0. \end{aligned}$$

相应的代码如下所示，使用 `.as_domain()` 消除了指定变量 $z$ 的需要。

```python
import pyomo.kernel as pmo

h = 0.75  # cost of holding one item for one year
c = 500.0  # cost of processing one order
d = 10000.0  # annual demand

m = pmo.block()

# define variables for conic constraints
m.x = pmo.variable(lb=0)
m.y = pmo.variable(lb=0)

# conic constraint
m.q = pmo.conic.rotated_quadratic.as_domain(m.x, m.y, [np.sqrt(2)])

# linear objective
m.eoq = pmo.objective(h * m.x / 2 + c * d * m.y)

# solve with 'mosek_direct'
SOLVER = pmo.SolverFactory("mosek_direct")
SOLVER.solve(m)
```

这最后一个 Pyomo 实现返回 $EOQ = 3651.48$ 作为最优解，这与我们通过解析得到的结果一致。请注意，与之前的 Pyomo 实现相比，此计算的精度有所提高。

上述示例中解决的问题是定义为以下形式的一般锥优化问题的特例

$$\begin{aligned} \min \quad & \boldsymbol{c}^\top \boldsymbol{x} \\ \text{s.t.} \quad & \boldsymbol{A}_i \boldsymbol{x} + \boldsymbol{b}_i \in \boldsymbol{K}_i, \quad i = 1, \ldots, m \\ & \boldsymbol{x} \in \mathbb{R}^n, \end{aligned}$$

其中集合 $\boldsymbol{K}_i$ 被称为**锥**。

### 6 锥优化

在本章中，我们将展示锥优化的强大功能。首先，在第 6.2 节中，我们将展示各种各样的非线性约束都可以用这种方式建模。接下来，在第 6.3 节中，我们将证明构建 (6.2) 的对偶问题并不比线性优化（LO）的情况更复杂，这显著提高了我们为获得的解构建最优性证书的能力。在第 6.4 节中，我们将简要提及半正定锥，它允许我们将更广泛的约束族建模为锥形式。最后，在第 6.5 节中，我们将概述将同一问题表述为一般凸问题和锥问题的计算优势。

#### 6.2 建模

##### 6.2.1 锥与锥可表示约束

我们从一些定义开始讨论锥问题的建模：

-   子集 $C \subseteq \mathbb{R}^n$ 是一个**锥**，如果对于每个 $x \in C$ 和 $\theta \ge 0$，我们有 $\theta x \in C$；
-   子集 $C \subseteq \mathbb{R}^n$ 是一个**凸锥**，如果它既是凸的又是锥，也就是说，对于任何 $x_1, x_2 \in C$ 和 $\theta_1, \theta_2 \ge 0$，我们有 $\theta_1 x_1 + \theta_2 x_2 \in C$。

存在多种多样的可能锥，但我们引入的最重要的是那些使得求解像 (6.2) 这样的问题变得容易，并且能够表达应用中遇到的最广泛可能范围的约束的锥。

### 非负象限（线性锥）

我们引入的第一个也是最简单的锥是**非负象限**或**线性锥** $K_{\text{LO}}^m = \mathbb{R}_+^m$，它可以用于以锥的形式表述线性优化（LO）问题。具体来说，标准 LO 问题 (2.4) 可以重写为

$$\begin{aligned} \min \quad & c^\top x \\ \text{s.t.} \quad & Ax - b \in K_{\text{LO}}^m \\ & x \in \mathbb{R}_+^n, \end{aligned}$$

其中第一个约束意味着所有可行点 $x$ 通过线性变换 $Ax - b$ 的像需要属于锥 $K_{\text{LO}}^m = \mathbb{R}_+^m$。非负象限 $K_{\text{LO}}^m = \mathbb{R}_+^m$ 显然是一个凸锥。

### 二阶锥（SOCO 锥）

第二类最常用的锥是所谓的**二阶锥**，它允许我们对各种具有类二次约束的问题进行建模。形式上，二阶锥 $K_{\text{SOCO}}^{n+1}$，也称为 **SOCO 锥**、**洛伦兹锥**或**冰淇淋锥**，定义为

$$K_{\text{SOCO}}^{n+1} := \left\{ (x, t) \in \mathbb{R}^{n+1} : \|x\|_2 \le t \right\} = \left\{ (x, t) \in \mathbb{R}^{n+1} : \sqrt{\sum_{i=1}^n x_i^2} \le t \right\}.$$

很容易证明 $K_{\text{SOCO}}^{n+1}$ 也是一个凸锥。

#### 6.2 建模

> **示例 6.2（凸二次约束）** 对于任意 $t \geq 0$，考虑一个约束，其中给定向量 $x$ 的欧几里得范数平方被 $t$ 上界限定，即 $x^\top x \leq t$。该约束等价于以下 SOCO 约束：
$$\left\| \begin{array}{c} x \\ \frac{1-t}{2} \end{array} \right\|_2 \leq \frac{1+t}{2}.$$

SOCO 锥可用于表述线性约束，因此是其推广。

> **示例 6.3（线性约束）** 每个线性约束都可以等价地重写为 SOCO 约束：
$$a^\top x \leq b \iff \left[ \begin{array}{c} 0 \\ b - a^\top x \end{array} \right] \in K_{\text{SOCO}}^{n+1}.$$

我们再提供两个可以使用 SOCO 锥建模的约束示例。

> **示例 6.4（二次除以线性函数的上图）** 考虑约束
$$\frac{x^\top x}{t} \leq s,$$
其中 $x$ 和 $t > 0$ 都是决策变量。尽管它看起来高度非凸，但可以重新表述为
$$\left\{ \begin{array}{l} x^\top x \leq st \\ s, t \geq 0 \end{array} \right. \iff \left\| \begin{array}{c} x \\ \frac{s-t}{2} \end{array} \right\|_2 \leq \frac{s+t}{2}.$$

> **示例 6.5（几何平均的下图）** 另一个有用的建模技巧如下：
$$\left\{ \begin{array}{l} x_1, x_2 \geq 0 \\ 0 \leq t \leq \sqrt{x_1 x_2} \end{array} \right. \iff \left\{ \begin{array}{l} t \leq \tau \\ \left\| \begin{array}{c} \tau \\ \frac{x_1 - x_2}{2} \end{array} \right\|_2 \leq \frac{x_1 + x_2}{2} \end{array} \right.$$
当需要建模两个非负决策变量的乘积大于某个量的情况时，此示例非常有用，例如在计算矩形空间面积时就会遇到这种情况。

> **示例 6.6（重新审视 SVM 问题）** 再次考虑第 5.5 节中讨论的 SVM 问题。通过设置 $v = F^\top \alpha$ 并引入一个额外的决策变量 $r \geq 0$ 来指定旋转二次锥（参见示例 6.1），我们有
$$\alpha^\top F F^\top \alpha \leq 2r \iff v^\top v \leq 2r \iff (r, 1, v) \in Q_r^{2+q}.$$

那么，(5.9) 中的凸问题可以重写为关于对偶系数 $\alpha$ 和辅助变量 $r$ 和 $v$ 的锥问题：

$$\begin{aligned}
\min \quad & r - 1^\top \alpha \\
\text{s.t.} \quad & (r, 1, v) \in \mathcal{Q}_r^{2+q} \\
& v = F^\top \alpha \\
& 0 \leq \alpha_i \leq \frac{c}{n} \quad \forall i = 1, \dots, n \\
& \alpha \in \mathbb{R}^n \\
& v \in \mathbb{R}^q \\
& r \geq 0.
\end{aligned}$$

## 指数锥

在使用对数或指数函数的优化问题中，另一个有用的凸锥是**指数锥**，其定义方式稍显复杂：

$$K_{\text{exp}} = \{(x_1, x_2, x_3) \in \mathbb{R}^3 : x_1 \geq x_2 \exp(x_3/x_2), x_2 > 0\} \cup \{(x_1, 0, x_3) \in \mathbb{R}^3 : x_1 \geq 0, x_3 \leq 0\}.$$

上述定义中并集的第二项确保了 $K$ 是一个闭集。指数锥可用于建模与概率、统计以及其他涉及指数和对数函数的领域相关的各种约束。

> **示例 6.7（Softplus 函数）** 在统计和机器学习问题中，经常需要最小化所谓的 **softplus 函数**，其定义为 $f(x) = \log(1 + \exp(x))$。最小化这样的函数等价于最小化一个辅助变量 $t$，并满足约束

$$\log(1 + \exp(x)) \leq t.$$

该约束允许使用指数锥进行等价的锥表示。更具体地说，通过添加两个决策变量 $u, v$，它等价于以下约束系统：

$$\begin{cases}
u + v \leq 1 \\
(u, 1, x - t) \in K_{\text{exp}} \\
(v, 1, -t) \in K_{\text{exp}}.
\end{cases}$$

更多指数锥的示例可以在 [Mos23a] 中找到。

> **示例 6.8（使用 Kelly 准则的增长最优投资组合）** Kelly 增长最优投资组合是一种投资策略，是示例 5.10 中介绍的 Markowitz 均值-方差投资组合的替代方案。与均值-方差框架的风险-收益权衡考虑不同，Kelly 增长最优投资组合旨在最大化投资资本在多个时期的长期指数增长率。

Kelly 问题的目标是最大化投资者财富的增长率。在每个阶段 $n = 1, \dots, N$，投资者财富 $W_n$ 的总回报 $R_n$ 由 $W_n = W_{n-1}R_n$ 给出。经过 $N$ 个阶段后，得到

$$W_N = W_0 R_1 R_2 \cdots R_{N-1} R_N = W_0 \prod_{n=1}^N R_n.$$

Kelly 的想法是最大化平均对数回报。直观地说，这个目标可以被证明是最大化几何平均回报

$$\left( \prod_{n=1}^N R_n \right)^{1/N} = \exp \left( \frac{1}{N} \sum_{n=1}^N \log R_n \right),$$

这等价于最大化财富的期望对数效用

$$\log W_N = \log W_0 \left( \sum_{n=1}^N \log R_n \right).$$

对数效用提供了一定程度的风险厌恶。如果回报 $R_i$ 是独立同分布的随机变量，那么从长远来看，

$$\mathbb{E}[\log W_N] = \log W_0 \mathbb{E}[\log R],$$

其中 $R$ 是总回报（最终财富与初始财富的比率），因此最优的对数增长回报几乎肯定会导致比任何其他策略更高的财富。

Kelly 准则的经典表述是考虑对具有二元结果的赌博游戏进行重复下注。在每个阶段，下注一单位，如果成功，则以概率 $p$ 返回 $1+b$，否则下注一无所获。数字 $b$ 指的是游戏的“赔率”。问题在于确定赌徒财富的哪一部分应该在每次游戏实例上下注。设 $w$ 是每次实例上下注的财富比例。由于剩余的财富 $1-w$ 是无风险持有的，因此任何阶段的总回报为

$$R = \begin{cases} R_1 := (1-w) + w(1+b) = 1+bw, & \text{概率为 } p \\ R_2 := 1-w, & \text{概率为 } 1-p. \end{cases}$$

在 Kelly 的设定中，目标是最大化期望对数回报

$$\max_{w \ge 0} p \log(1+bw) + (1-p) \log(1-w). \tag{6.4}$$

这个问题的著名解析解是

$$w^* = \begin{cases} p - \frac{1-p}{b}, & p(b+1) > 1 \\ 0, & p(b+1) \le 1. \end{cases}$$

我们可以使用这个解析解来验证我们现在将使用锥优化获得的该问题的解。为了能够使用锥优化工具箱，我们引入两个辅助变量 $q_1$ 和 $q_2$，并对目标函数 (6.4) 中的项取指数，得到

### 6 锥优化

$q_1 \leq \log(1 + bw) \iff \exp q_1 \leq 1 + bw \iff (1 + bw, 1, q_1) \in \mathbf{K}_{\exp}$

以及

$q_2 \leq \log(1 - w) \iff \exp q_2 \leq 1 - w \iff (1 - w, 1, q_2) \in \mathbf{K}_{\exp}$。

有了这些约束，Kelly 问题变为

$$\begin{aligned}
\max \quad & pq_1 + (1 - p)q_2 \\
\text{s.t.} \quad & (1 + bw, 1, q_1) \in \mathbf{K}_{\exp} \\
& (1 - w, 1, q_2) \in \mathbf{K}_{\exp} \\
& w \geq 0 \\
& q_1, q_2 \in \mathbb{R}.
\end{aligned}$$

以下代码展示了如何使用 Pyomo 内核库的锥优化函数和 Mosek 求解器获得最优解。

```python
import pyomo.kernel as pmo

# parameter values
b = 1.25
p = 0.51

# conic optimization solution to Kelly's problem
def kelly(p, b):
    m = pmo.block()

    # decision variables
    m.q1 = pmo.variable()
    m.q2 = pmo.variable()
    m.w = pmo.variable(lb=0)

    # objective
    m.ElogR = pmo.objective(p * m.q1 + (1 - p) * m.q2, sense=pmo.maximize)

    # conic constraints
    m.t1 = pmo.conic.primal_exponential.as_domain(1 + b * m.w, 1, m.q1)
    m.t2 = pmo.conic.primal_exponential.as_domain(1 - m.w, 1, m.q2)

    return m

# conic optimization solution for w
m = kelly(p, b)
pmo.SolverFactory("mosek_direct").solve(m)
print(f"Conic optimization solution for w: {m.w(): 0.4f}")
```

## Kelly问题的解析解

```python
w_analytical = p - (1 - p) / b if p * (b + 1) > 1 else 0
print(f"Analytical solution for w: {w_analytical: 0.4f}")
```

对于给定的参数 $b = 1.25$ 和 $p = 0.51$，两种解法一致，且等于 $w^{\text{opt}} = w^* \approx 0.1180$。

## 示例 6.9（风险约束的Kelly问题）

示例6.8中的Kelly准则有一个关键缺点：它优化的是长期结果，但并不能确保投资者不会首先破产。

因此，我们遵循Busseti、Ryu和Boyd（2016）的方法，考虑Kelly问题的风险约束版本，其中我们添加了约束 $\mathbb{E}[R^{-\lambda}] \leq 1$，其中 $\lambda \geq 0$ 是风险厌恶参数。对于此处考虑的具有已知概率的两种结果的情况，该约束可重写为

$p_1 R_1^{-\lambda} + p_2 R_2^{-\lambda} \leq 1$。

当 $\lambda = 0$ 时，该约束总是满足的，没有风险厌恶效应。选择 $\lambda > 0$ 要求低回报结果以低概率发生，并且这种效应随着 $\lambda$ 值的增大而增强。通过设置赌注大小 $w = 0$ 以得到 $R_1 = 1$ 和 $R_2 = 0$，总能找到一个可行解。

该约束可以使用指数锥重新表述。为此，让我们执行以下等价重写：

$e^{\log(p_1) - \lambda \log(R_1)} + e^{\log(p_2) - \lambda \log(R_2)} \leq 1$。

之前，我们引入了两个辅助实变量 $q_1, q_2 \in \mathbb{R}$，使得 $q_i \leq \log(R_i)$，利用它们我们可以将风险约束重新表述为

$e^{\log(p_1) - \lambda q_1} + e^{\log(p_2) - \lambda q_2} \leq 1$。

再引入两个非负辅助变量 $u_1, u_2 \geq 0$，使得 $u_i \geq e^{\log(p_i) - \lambda q_i}$，风险约束由下式给出

$u_1 + u_2 \leq 1$
$(u_1, 1, \log(p_1) - \lambda q_1) \in \mathbf{K}_{\text{exp}}$
$(u_2, 1, \log(p_2) - \lambda q_2) \in \mathbf{K}_{\text{exp}}$。

对于固定概率 $p_1 = p$ 和 $p_2 = 1 - p$，赔率 $b$，以及风险厌恶参数 $\lambda \geq 0$，风险约束的Kelly赌注是锥问题的解，该问题可以重写为

$\max \quad p q_1 + (1 - p) q_2$
$\text{s.t.} \quad (1 + bw, 1, q_1) \in \mathbf{K}_{\text{exp}}$
$\quad \quad (1 - w, 1, q_2) \in \mathbf{K}_{\text{exp}}$
$\quad \quad u_1 + u_2 \leq 1$
$\quad \quad (u_1, 1, \log(p) - \lambda q_1) \in \mathbf{K}_{\text{exp}}$
$\quad \quad (u_2, 1, \log(1-p) - \lambda q_2) \in \mathbf{K}_{\text{exp}}$
$\quad \quad u_1, u_2, w \geq 0$
$\quad \quad q_1, q_2 \in \mathbb{R}$。

以下单元格使用Pyomo模型和Mosek求解器来解决此问题。

```python
import pyomo.kernel as pmo

# parameter values
b = 1.25
p = 0.51
lambd = 3

def kelly_rc(p, b, lambd):
    m = pmo.block()

    # decision variables
    m.q1 = pmo.variable()
    m.q2 = pmo.variable()
    m.w = pmo.variable(lb=0)

    # objective
    m.ElogR = pmo.objective(p * m.q1 + (1 - p) * m.q2, sense=pmo.maximize)

    # conic constraints
    m.t1 = pmo.conic.primal_exponential.as_domain(1 + b * m.w, 1, m.q1)
    m.t2 = pmo.conic.primal_exponential.as_domain(1 - m.w, 1, m.q2)

    # risk constraints
    m.u1 = pmo.variable(lb=0)
    m.u2 = pmo.variable(lb=0)
    m.r0 = pmo.constraint(m.u1 + m.u2 <= 1)
    m.r1 = pmo.conic.primal_exponential.as_domain(m.u1, 1, np.log(p) - lambd * m.q1)
    m.r2 = pmo.conic.primal_exponential.as_domain(m.u2, 1, np.log(1 - p) - lambd * m.q2)

    return m

# conic optimization solution to the risk-constrained version of Kelly's problem
m = kelly_rc(p, b, lambd)
pmo.SolverFactory("mosek_direct").solve(m)
print(f"Risk-constrained solution for w: {m.w(): 0.4f}")
```

对于示例6.8中考虑的相同参数 $b = 1.25$ 和 $p = 0.51$，最优风险厌恶解规定投资较小比例的财富，即 $w^{\text{opt}} = 0.0589 < w^* = 0.11800$。

## 幂锥

另一个强大的建模工具是幂锥，对于参数 $0 < \alpha < 1$，其定义为

$$K_{\text{pow}, \alpha}^n = \left\{ \boldsymbol{x} \in \mathbb{R}^n : x_1^\alpha x_2^{1-\alpha} \ge \sqrt{x_3^2 + \cdots + x_n^2}, x_1, x_2 \ge 0 \right\}.$$

> **示例 6.10（$p$-幂惩罚）** 在某些应用中，需要通过将决策变量 $x$ 偏离零向量的 $p$ 次幂 $|x|^p$ 包含在目标函数中来对其进行惩罚，其中 $p > 1$。这种项的含义是，偏离零的较大偏差比小偏差受到更大的惩罚。约束 $|x|^p \le t$ 可以等价地重写为

$$(t, 1, x) \in K_{\text{pow}, 1/p}^3.$$

更多幂锥的示例可以在 [Mos23b] 中找到。

##### 6.2.2 锥可表示约束的演算

在上一小节中，我们看到了简单锥可表示约束的示例。对于大规模现实世界问题，通常的问题是如何快速确定给定约束是否可以通过（一组）锥约束来表示。我们需要一组“规则”，使我们能够从其形式和子组件中识别出这样的约束。

为了建立这样一组规则，让我们定义：如果约束 $g(\boldsymbol{x}) \le t$ 可以等价地重写为一个或多个形式如下的约束

$$A \begin{bmatrix} \boldsymbol{x} \\ t \end{bmatrix} + \boldsymbol{b} \in \boldsymbol{K} \qquad (6.5)$$

对于某个矩阵 $A$、某个向量 $\boldsymbol{b}$ 和某个锥 $\boldsymbol{K}$，则该约束是**锥可表示的**。

虽然上一节中的所有示例都是针对给定变量向量的*单个*函数 $g(\boldsymbol{x})$ 定义的，但可以对多个锥可表示函数 $g_i(\cdot)$ 执行某些操作，从而导致另一个锥可表示约束：

- **线性替换：** 如果 $h$ 是锥可表示的，则 $g(\boldsymbol{x}) = h(C\boldsymbol{x} + d)$ 是锥可表示的；
- **求和：** 如果每个 $g_i$ 是锥可表示的，则 $g(\boldsymbol{x}) = \sum_{i=1}^m \alpha_i g_i(\boldsymbol{x})$（其中 $\alpha_i \ge 0$）是锥可表示的；
- **最大值：** 如果每个 $g_i$ 是锥可表示的，则 $g(\boldsymbol{x}) = \max_{i=1,\dots,m} g_i(\boldsymbol{x})$ 是锥可表示的；
- **部分最小化：** 如果 $h$ 是锥可表示的，则 $g(\boldsymbol{x}) = \min_{\boldsymbol{y}} h(\boldsymbol{x}, \boldsymbol{y})$ 是锥可表示的。

现在考虑几个示例，说明上述规则集如何帮助我们识别和建模锥优化问题。

> **示例 6.11（一般凸二次约束）** 考虑形式如下的二次约束

$$\boldsymbol{x}^\top A \boldsymbol{x} + \boldsymbol{q}^\top \boldsymbol{x} + r \le 0,$$

其中矩阵 $Q = H^\top H$ 是半正定的。该约束可以等价地重写如下：

$$\left\|\begin{array}{c}Hx\\ \frac{1+q^\top x+r}{2}\end{array}\right\|_2 \leq \frac{1-q^\top x-r}{2}$$

这很容易从半正定矩阵 $Q$ 的分解 $Q = H^\top H$（根据定义存在）得出，通过重写

$$x^\top Qx + q^\top x + r \leq 0 \iff x^\top H^\top Hx \leq -q^\top x - r,$$

然后使用示例6.2中引入的等价性以及上面提到的线性替换性质。

凸二次优化应用于各种场景，例如，您正在解决最小二乘问题、在最小平均回报约束下最小化投资组合的方差、电气工程中的信号处理计算等。

> **示例 6.12（Markowitz投资组合优化第2部分）** 再次考虑示例5.10中的投资组合优化。回想一下，矩阵 $\Sigma$ 描述了不确定回报率 $r_i$（$i = 1, \dots, n$）之间的协方差。由于 $\Sigma$ 根据定义是半正定的，它允许进行Cholesky分解，即 $\Sigma = BB^\top$。然后我们可以将二次约束重写为 $\|B^\top x\|_2 \leq \gamma$，并因此使用洛伦兹锥将其表示为 $(\gamma, B^\top x) \in K_{\text{SOCO}}^{n+1}$。这样，我们意识到我们在 (5.5) 中制定的原始投资组合问题实际上是一个锥二次优化问题，因此可以更快、更可靠地解决。该问题的最优解是在允许特定风险水平 $\gamma$ 的同时具有最大预期回报的解。

然而，投资者可能追求回报与风险之间的不同权衡，并制定一个略有不同的优化问题，即

$$\begin{aligned} \max \quad & R\tilde{x} + \mu^\top x - \alpha x^\top \Sigma x \\ \text{s.t.} \quad & \sum_{i=1}^n x_i + \tilde{x} = C \\ & \tilde{x} \geq 0 \\ & x \geq 0, \end{aligned}$$

其中 $\alpha \geq 0$ 是一个“风险容忍度”参数，描述了投资者对回报与风险的相对重要性。

风险，由投资回报的方差 $x^\top \Sigma x = x^\top B^\top Bx$ 量化，现在作为惩罚项出现在目标函数中。请注意，即使在这个新表述中，我们也有一个锥问题，因为我们可以将其重写为

$$\begin{aligned} \max \quad & R\tilde{x} + \mu^\top x - \alpha \gamma \\ \text{s.t.} \quad & \sum_{i=1}^n x_i + \tilde{x} = C \\ & \|B^\top x\|_2^2 \leq s \end{aligned}$$$\tilde{x} \geq 0$
$x \geq 0$
$s \geq 0.$

求解所有满足 $\alpha \geq 0$ 的值，可以得到所谓的**有效前沿**，如图 6.3 所示。

**图 6.3** 最优目标函数值与风险容忍水平之间的权衡。

**例 6.13（普通最小二乘回归 第二部分）** 如果使用的损失函数是二次的，如例 5.6 中的 OLS 回归，那么二阶锥优化（SOCO）可以用来构建线性回归问题。令 $A = [a_1 \dots a_N] \in \mathbb{R}^{N \times n}$ 为一个包含 $N$ 个数据点的数据集，每个点有 $n$ 个特征/解释变量，$y \in \mathbb{R}^N$ 为对应的观测值/因变量向量。

在一个典型的回归问题中，我们希望估计回归系数向量 $x$，使其能最好地预测观测值，这里的“最好”意味着 $Ax$ 与 $y$ 之间的“距离”是“最小的”。对于 OLS 回归，目标是最小化该向量的 2-范数；参见例 5.6。该问题可以重写为一个 SOCO 问题，如下所示：

$$\min_{x} \sqrt{\sum_{i=1}^{N} (a_i x - y_i)^2} \iff \min_{x} \|Ax - y\|_2$$
$$\iff \min_{x,t} t$$
$$\text{s.t.} \quad \|Ax - y\|_2 \leq t.$$

### 6 锥优化

**例 6.14（逻辑回归）** 逻辑回归是机器学习中的一种分类工具，需要将一个参数向量 $x \in \mathbb{R}^n$ 拟合到数据集 $\{(a_1, y_1), \dots, (a_N, y_N)\}$，其中 $a_i \in \mathbb{R}^n$，且二元“标签” $y_i \in \{-1, 1\}$，通过最小化损失函数

$$\min \sum_{i=1}^N \log \left(1 + \exp \left(-y_i \left(a_i^T x\right)\right)\right)$$
$$\text{s.t.} \quad x \in \mathbb{R}^n.$$

利用求和与线性替换规则，我们可以将其重新表述为一个锥优化问题：

$$\min \sum_{i=1}^N t_i$$
$$\text{s.t.} \quad u_i + v_i \leq 1, \quad \forall i = 1, \dots, N$$
$$(u_i, 1, s_i - t_i) \in K_{\text{exp}}, \quad \forall i = 1, \dots, N$$
$$(v_i, 1, -t_i) \in K_{\text{exp}}, \quad \forall i = 1, \dots, N$$
$$s_i = -y_i(a_i^T x), \quad \forall i = 1, \dots, N$$
$$t, s, u, v \in \mathbb{R}^N$$
$$x \in \mathbb{R}^n.$$

**例 6.15（方差均值比）** 考虑约束

$$\frac{(Ax + b)^T(Ax + b)}{c^T x + d} \leq t,$$

这是一个典型的方差均值比上界的例子，例如在投资组合优化中对随机变量进行优化时会出现。同样，我们可以利用线性替换性质和例 6.4 来证明这个约束是 SOCO 可表示的。

**例 6.16（部分最小化 – 方差）** 考虑一个投资组合优化问题，其中 $n$ 个资产的收益向量 $z \in \mathbb{R}^n$ 服从离散均匀概率分布，使得对于某个 $N$，有 $\mathbb{P}(z = z^i) = 1/N$。如果我们用 $x \in \mathbb{R}^n$ 表示描述每个资产投资组合权重的决策变量向量，那么投资组合收益的方差为

$$F(x) = \frac{1}{N} \sum_{i=1}^N \left( x^T z^i - \left( \frac{1}{N} \sum_{j=1}^N x^T z^j \right) \right)^2.$$

可以证明，这个量可以方便地重新表述为一个涉及 SOCO 约束的优化问题的最优值。更具体地说，$F(x)$ 可以重新推导为

$F(\boldsymbol{x}) = \inf_{y \in \mathbb{R}} f(\boldsymbol{x}, y)$,

其中函数 $f(\boldsymbol{x}, y) := \frac{1}{N} \sum_{i=1}^N (\boldsymbol{x}^\top \boldsymbol{z}^i - y)^2$ 很容易看出在 $(\boldsymbol{x}, y)$ 上是凸的且 SOCO 可表示的，因此，其最小值——方差 $F(\boldsymbol{x})$——在 $\boldsymbol{x}$ 上也是凸的。

#### 6.3 锥优化中的对偶性

##### 6.3.1 对偶优化问题

我们现在介绍锥优化问题的对偶问题构造是多么简单。我们首先通过类比线性优化（LO）如何通过拉格朗日函数 (5.8) 推导对偶问题来进行说明：

| 原问题： | 对偶问题： |
| :--- | :--- |
| $\min \quad \boldsymbol{c}^\top \boldsymbol{x}$ | $\max \quad \boldsymbol{b}^\top \boldsymbol{y}$ |
| $\text{s.t.} \quad A\boldsymbol{x} = \boldsymbol{b}$ | $\text{s.t.} \quad A^\top \boldsymbol{y} \leq \boldsymbol{c}$ |
| $\boldsymbol{x} \geq 0$ | |

### 6 锥优化

$$\ell(\lambda) = \min_{\boldsymbol{x}} L(\boldsymbol{x}, \lambda) = \begin{cases} \lambda^\top \boldsymbol{b} & \text{if } \boldsymbol{c} - A^\top \lambda = 0 \\ -\infty, & \text{otherwise}, \end{cases}$$

对于任意可行解 $\boldsymbol{x}$，弱对偶性 $\ell(\lambda) \leq \boldsymbol{c}^\top \boldsymbol{x}$ 成立，而对偶问题则被表述为寻找最佳下界：

$$\max_{\lambda} \quad \ell(\lambda)$$
$$\text{s.t.} \quad \lambda \in \mathbb{R}^m_+.$$

如你所见，如果 $\mathbb{R}^m_+$ 是 $\mathbb{R}^m_+$ 的对偶锥（事实确实如此），那么这个问题表述就完全符合 D-锥优化。

在上述推导中，关键事实是 $\lambda$ 所属的集合与当问题约束满足时 $A\boldsymbol{x} + \boldsymbol{b}$ 所属的集合之间的配对。在这种情况下，这两个集合都是线性锥 $\mathbb{R}^m_+$，它们互为**对偶锥**。

**定义 6.1** 对于凸锥 $\boldsymbol{K} \subset \mathbb{R}^m$，其对偶锥 $\boldsymbol{K}^*$ 定义为子集

$$\boldsymbol{K}^* := \left\{ \boldsymbol{x} \in \mathbb{R}^m : \boldsymbol{x}^\top \boldsymbol{y} \geq 0 \quad \forall \boldsymbol{y} \in \boldsymbol{K} \right\}.$$

对于具有线性目标函数和锥约束的一般问题（如 (6.2) 所述），我们定义拉格朗日函数为

$$L\left(\boldsymbol{x}, \lambda^1, \dots, \lambda^m\right) := \boldsymbol{c}^\top \boldsymbol{x} - \sum_{i=1}^m \lambda_i^\top \left(A_i \boldsymbol{x} + \boldsymbol{b}_i\right).$$

最后一项“适当地惩罚”了锥约束，因为如果 $\boldsymbol{x}$ 是可行的，那么由于 $\lambda_i \in \boldsymbol{K}^*$，对于所有 $i = 1, \dots, m$，我们有 $-\lambda_i^\top \left(A_i \boldsymbol{x} + \boldsymbol{b}_i\right) \leq 0$。因此，我们得到弱对偶结果

$$\boldsymbol{c}^\top \boldsymbol{x} \geq \max_{\lambda_i \in \boldsymbol{K}^*} \min_{\boldsymbol{x}} L\left(\boldsymbol{x}, \lambda^1, \dots, \lambda^m\right) = v(D), \quad \forall \boldsymbol{x} \text{ s.t. } A_i \boldsymbol{x} + \boldsymbol{b}_i \in \boldsymbol{K}_i.$$

对偶函数的推导过程与线性规划（LO）情况相同，即通过对 $\boldsymbol{x}$ 最小化拉格朗日函数来获得原问题的下界：

$$\ell(\lambda) := \min_{\boldsymbol{x}} L\left(\boldsymbol{x}, \lambda^1, \dots, \lambda^m\right) = \min_{\boldsymbol{x}} \boldsymbol{c}^\top \boldsymbol{x} - \sum_{i=1}^m \lambda_i^\top \left(A_i \boldsymbol{x} + \boldsymbol{b}_i\right)$$
$$= \min_{\boldsymbol{x}} - \sum_{i=1}^m \lambda_i^\top \boldsymbol{b}_i + \boldsymbol{x}^\top \left(\boldsymbol{c} - \sum_{i=1}^m A_i^\top \lambda_i\right)$$
$$= \begin{cases} - \sum_{i=1}^m \lambda_i^\top \boldsymbol{b}_i, & \text{if } \boldsymbol{c} - \sum_{i=1}^m A_i^\top \lambda_i = 0, \\ -\infty, & \text{otherwise}. \end{cases}$$

寻找最佳下界 $\ell(\lambda)$，即在 $\lambda_i \in \boldsymbol{K}_i^*$（$i = 1, \dots, m$）上最大化此函数，就得到了 D-锥优化。

这种方法中唯一缺失的一步是能够计算本章中引入的锥的对偶。

#### 6.3 锥优化中的对偶性

表 6.1 锥及其对偶锥。

| 锥 | 定义 $K$ | 对偶锥 $K^*$ |
| :--- | :--- | :--- |
| $K_{\text{LO}}$ | $\mathbb{R}^n_+$ | $\mathbb{R}^n_+$ |
| $K_{\text{SOCO}}$ | $\{(\boldsymbol{x}, t) \in \mathbb{R}^n : \|\boldsymbol{x}\|_2 \leq t\}$ | $\{(\boldsymbol{x}, t) \in \mathbb{R}^n : \|\boldsymbol{x}\|_2 \leq t\}$ |
| $K_{\text{exp}}$ | $\{(x_1, x_2, x_3) \in \mathbb{R}^3 : x_2 \exp(x_1/x_2) \leq x_3, x_2 > 0\} \cup \{(x_1, x_2, x_3) \in \mathbb{R}^3 : x_1 \geq 0, x_3 \leq 0\}$ | $\text{cl} \left\{ \boldsymbol{y} \in \mathbb{R}^3 : y_1 \geq -y_3 e^{y_2/y_3 - 1}, y_1 > 0, y_3 < 0 \right\}$ |
| $K_{\text{pow}}$ | $\left\{ \boldsymbol{x} \in \mathbb{R}^n : x_1^\alpha x_2^{1-\alpha} \geq \sqrt{x_3^2 + \cdots + x_n^2}, x_1, x_2 \geq 0 \right\}$ | $\left\{ \boldsymbol{y} \in \mathbb{R}^n : \left( \frac{y_1}{\alpha_1}, \frac{y_2}{1-\alpha}, y_3, \dots, y_n \right) \in K_{\text{pow}}^{\alpha, 1-\alpha} \right\}$ |

### 线性锥和二阶锥

线性锥和二阶锥都是自对偶的，这意味着任何此类锥的对偶就是锥本身，即

$$(\mathbb{R}^n_+)^* = \mathbb{R}^n_+ \quad \text{and} \quad (K_{\text{SOCO}}^n)^* = K_{\text{SOCO}}^n.$$

### 指数锥

对于指数锥，我们有其对应对偶锥的如下表述：

$$K_{\text{exp}}^* = \text{cl} \left\{ \boldsymbol{y} \in \mathbb{R}^3 : y_1 \geq -y_3 e^{y_2/y_3 - 1}, y_1 > 0, y_3 < 0 \right\},$$

其中 $\text{cl}(S)$ 是取集合 $S$ 闭包的操作，大致意味着我们也包括 $S$ “边界”上的所有点。

### 幂锥

幂锥具有以下对偶锥：

$$(K_{\text{pow}}^{\alpha, 1-\alpha})^* = \left\{ \boldsymbol{y} \in \mathbb{R}^n : \left( \frac{y_1}{\alpha_1}, \frac{y_2}{1-\alpha}, y_3, \dots, y_n \right) \in K_{\text{pow}}^{\alpha, 1-\alpha} \right\}.$$

##### 6.3.2 强对偶性和 KKT 条件

锥优化是凸优化的一个特例，因此凸对偶理论立即适用于此。因此，强对偶性的概念对于锥问题也是明确定义的，即 $v(P) = v(D)$ 的情况。同样，在这种情况下，只要我们能为原问题或对偶问题展示一个严格可行点，Slater 条件就足以证明强对偶性。更明确地说，以下任一条件都足以保证强对偶性：

$$\exists \boldsymbol{x} : A_i \boldsymbol{x} + \boldsymbol{b}_i \in \text{int} K_i \quad \text{or} \quad \exists \boldsymbol{\lambda}_i \in \text{int} K_i^* : \boldsymbol{c} = \sum_{i=1}^m A_i^\top \boldsymbol{\lambda}_i,$$

其中 $\text{int}(S)$ 是取集合 $S$ 内部的操作，大致意味着“只包括严格在其内部的点”。

锥优化问题 (6.2) 的 KKT 条件为：

$$\begin{cases} \nabla_x L(\boldsymbol{x}, \boldsymbol{\lambda}) = \boldsymbol{c} - \sum_{i=1}^m A_i^\top \boldsymbol{\lambda}_i = \boldsymbol{0} & (\text{stationarity}) \\ A_i \boldsymbol{x} + \boldsymbol{b}_i \in \text{int} \boldsymbol{K}_i & (\text{primal feasibility}) \\ \boldsymbol{\lambda}_i \in \boldsymbol{K}_i^* & (\text{dual feasibility}) \\ \boldsymbol{\lambda}_i^\top (A_i \boldsymbol{x} + \boldsymbol{b}_i) = 0 & (\text{complementarity slackness}). \end{cases}$$

## 6.4 *SDO 锥

文献中还经常考虑另一种锥——半正定锥（SDO 锥），它在商业分析应用中不太常见，并且需要稍微更一般的符号表示。为了完整性，我们在此讨论它。

令 $\boldsymbol{S}^n = \{Q \in \mathbb{R}^{n \times n} : Q = Q^\top\}$ 为所有实对称 $n \times n$ 矩阵的集合。**半正定锥**或 **SDO 锥**被定义为对称半正定 $n \times n$ 矩阵的集合，即

$$\boldsymbol{K}_{\text{SDO}}^n := \{Q \in \boldsymbol{S}^n : Q \succeq 0\} \subset \boldsymbol{S}^n,$$

其中“SDO”是“半正定优化”的缩写。由于这是矩阵空间而非向量空间中的锥，因此在处理相应符号时需要注意。在这种情况下，将变量向量 $\boldsymbol{x}$ 映射到 $\boldsymbol{S}^n$ 的映射 $\mathcal{A}$ 采取以下形式

$$\mathcal{A}\boldsymbol{x} + B := \sum_{i=1}^n A_i x_i + B.$$

> **示例 6.18（一个 SDO 约束）** 以下是一个 SDO 约束的示例：
> $$\underbrace{\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}}_{B} + x_1 \underbrace{\begin{bmatrix} -2 & 1 \\ 1 & 3 \end{bmatrix}}_{A_1} + x_2 \underbrace{\begin{bmatrix} 1 & 4 \\ 4 & -5 \end{bmatrix}}_{A_2} \in \boldsymbol{K}_{\text{SDO}}^2,$$
> 因为 $B$、$A_1$ 和 $A_2$ 都是对称矩阵。

每个可以用二阶锥（因此也可以用非负象限锥）表达的约束，都可以用 SDO 锥来表达。

因为 SDO 锥由矩阵而非向量组成，所以需要稍微更复杂的符号来表述涉及 SDO 约束的对偶问题，而在原始情况下我们使用了相关矩阵的转置。让我们重新定义以下两个操作：

-   两个对称矩阵的“点积”，即 $\boldsymbol{\lambda}_i^\top \boldsymbol{b}_i$ 的类比，是
    $$\langle A, B \rangle_{\boldsymbol{S}^n} = \sum_{i,j=1}^n A_{ij} B_{ij},$$
    这是向量内积的矩阵类比；

• 映射 $\mathcal{A}: \mathbb{R}^n \to \mathbf{S}^n$ 的“转置”被定义为映射 $\mathcal{A}^\top: \mathbf{S}^n \to \mathbb{R}^n$，满足
$$\langle B, \mathcal{A}z \rangle_{\mathbf{S}^n} = \langle \mathcal{A}^\top B, z \rangle_{\mathbb{R}^n}, \quad \forall B \in \mathbf{S}^n, z \in \mathbb{R}^n.$$
一个例子能最好地阐明这个概念。

> **例 6.19** 考虑映射 $\mathcal{A}: \mathbb{R}^3 \to \mathbf{S}^2$，定义为
$$\mathcal{A}: z \to z_1 \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} + z_3 \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix}.$$
其转置为 $\mathcal{A}^\top: \mathbf{S}^2 \to \mathbb{R}^3$，使得对于每个 $B \in \mathbf{S}^2$ 和每个 $z \in \mathbb{R}^3$，下式成立：
$$\left\langle B, z_1 \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} + z_3 \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} \right\rangle_{\mathbf{S}^2} = \langle \mathcal{A}^\top B, z \rangle_{\mathbb{R}^3}.$$
更明确地，我们可以将转置映射 $\mathcal{A}^\top$ 描述为
$$\mathcal{A}^\top: B \to \begin{bmatrix} \left\langle B, \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \right\rangle_{\mathbf{S}^2} \\ 0 \\ \left\langle B, \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} \right\rangle_{\mathbf{S}^2} \end{bmatrix}.$$
换言之，映射 $\mathcal{A}^\top$ 返回一个向量，其元素是当完全展开以下点积时 $z$ 变量的系数：
$$\left\langle B, z_1 \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} + z_3 \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} \right\rangle_{\mathbf{S}^2} = z_1 \left\langle B, \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \right\rangle_{\mathbf{S}^2} + 0 \cdot z_2 + z_3 \left\langle B, \begin{bmatrix} 2 & -2 \\ -2 & 1 \end{bmatrix} \right\rangle_{\mathbf{S}^2}.$$

半定规划锥对于许多与组合学或几何学相关的现象非常有用，例如为给定数据集拟合最小体积的椭球。

> **例 6.20（使用半定规划锥问题的最小体积椭球）** 我们获得了 $\mathbb{R}^n$ 中的 $N$ 个数据点 $\boldsymbol{y}_1, \dots, \boldsymbol{y}_N$，需要构建一个优化工具，该工具将作用于这些数据以及所有与之足够“相似”的数据，即不完全落入某个观测值但接近它们的数据。为此，我们可能希望估计“相似”结果的集合，以便构建一个包含所有数据点的小型凸集。
这种想法的一个具体实例是拟合一个尽可能小的椭球以包含所有 $\boldsymbol{y}_1, \dots, \boldsymbol{y}_N$。一个一般的椭球可以描述为 $\{\boldsymbol{y} : \|X\boldsymbol{y} - \boldsymbol{b}\|_2 \le 1\}$，其中 $X \succeq 0$ 是一个“缩放”椭球的半正定矩阵，$\boldsymbol{b} \in \mathbb{R}^n$ 是椭球的中心。
我们的目标是在包含所有数据点的同时，使椭球尽可能小。椭球的体积与其定义矩阵 $X$ 的行列式成反比。因此，最小化椭球体积同时包含所有点的优化问题是

$$\begin{aligned}
\max \quad & \det(X) \\
\text{s.t.} \quad & \|X y_k - b\|_2 \leq 1, \quad k = 1, \dots, N \\
& X \in \mathbf{K}_{\text{SDO}}^n \\
& b \in \mathbb{R}^n.
\end{aligned}$$

#### 6.5 数值求解方法

有许多求解器可用于锥优化问题。半定规划和二阶锥规划的最佳求解器是 MOSEK。其他商业求解器如 CPLEX 和 Gurobi 支持二阶锥规划但不支持半定规划。ECOS 是一个免费的二阶锥规划求解器，也有许多免费的半定规划求解器可用：SeDuMi、SDPT3、SDPA、CSDP、PENLAB、SDPNAL。

#### 6.6 一个完整示例：多层建筑保温

建筑物安装保温层是为了降低年度能源成本。然而，安装需要花钱，因此决定安装多少保温层是在保温的年化资本成本与供暖和空调的年度运营成本之间的权衡。本笔记本展示了使用锥优化来构建和求解一个优化问题。

考虑一堵墙或一个表面，它将建筑物内温度为 $T_i$ 的受控室内空间与温度为 $T_o$ 的外部环境隔开。在给定时间点，通过墙体的热传导量（以单位时间传递的热量衡量）由下式给出

$$\frac{dQ}{dt} = UA(T_i - T_o),$$

其中 $U$ 是总传热系数，$A$ 是传热面积。对于由 $N$ 层不同保温材料构成的墙体，总传热系数 $U$ 的倒数由一系列串联的热“阻”之和给出

$$\frac{1}{U} = R_0 + \sum_{n=1}^N R_n,$$

其中 $R_0$ 是结构元件的热阻。第 $n$ 层保温层的热阻等于 $R_n = \frac{x_n}{k_n}$，其中 $x_n$ 是材料厚度，$k_n$ 是热导率，因此我们可以重写为

$$\frac{1}{U} = R_0 + \sum_{n=1}^N \frac{x_n}{k_n}.$$

## 6.6 一个完整示例

经济目标是最小化成本 $C$，该成本由年度能源运营费用和保温资本成本组合而成。

我们假设年度能源成本与总传热系数 $U$ 成正比，并令 $\alpha \ge 0$ 为总传热系数 $U$ 与年度能源成本之间比例关系的系数。此外，我们假设在第 $n$ 层安装单位面积保温层的成本由仿射表达式 $a_n + b_n x_n$ 给出。组合的年化成本为

$$C = \alpha U + \beta \sum_{n=1}^{N} (a_n y_n + b_n x_n),$$

其中 $\beta$ 是等效年化保温成本的折现因子，$y_n$ 是一个二元变量，表示第 $n$ 层是否包含在安装中。$x_n$ 的可行值受以下约束限制

$$\begin{cases} x_n \le T y_n \\ \sum_{n=1}^{N} x_n \le T, \end{cases}$$

其中 $T$ 是保温厚度的上限。

### $N = 1$ 层的解析解

在单层情况下，$N = 1$，图 6.4 展示了运营成本和资本成本之间的权衡。由于 $N = 1$，我们有一个一维的成本优化问题，可以直接获得闭式解析解。实际上，成本 $C(x)$ 作为厚度 $x$ 的函数的表达式为

$$C(x) = \frac{\alpha k}{k R_0 + x} + \beta (a + b x).$$

![](img/348dec8ddc487993d0c40a0ca5a9ab74_218_0.png)

**图 6.4** 目标函数 $C(x)$ 被分解为其两个组成部分（能源运营成本和保温资本成本）以及相应的最优解 $x^*$。

对于固定参数 $k$、$R_0$、$\beta$、$b$，我们可以计算最优厚度 $x^*$ 为

$$x^* = -kR_0 + \sqrt{\frac{\alpha k}{\beta b}}.$$

### 多层解作为混合整数二次约束优化（MIQCO）问题

对于多层情况，我们无法轻易找到解析的最优层组合，必须求助于锥优化。

在 $N$ 层的一般情况下，目标函数由下式给出

$$\frac{\alpha}{R} + \beta \sum_{n=1}^N (a_n y_n + b_n x_n y_n),$$

其中第一项对于变量 $x_1, \dots, x_N$ 是非线性的，因为第一项的分母等于

$$R = R_0 + \sum_{n=1}^N \frac{x_n}{k_n}.$$

为了解决这个问题，我们可以将 $U$ 作为一个决策变量，并添加一个约束

$$\frac{1}{R} \leq U.$$

由于我们最小化目标函数且 $U$ 没有其他约束，问题将保证 $U$ 等于 $1/R$。额外的约束 $RU \leq 1$ 可以使用一个附加决策变量 $z$ 重新表述为

$$1 \leq RU \iff \begin{cases} z^2 \leq 2RU \\ z = 2 \end{cases} \iff \begin{cases} \left\| \begin{matrix} \sqrt{2}z \\ R - U \end{matrix} \right\|_2 \leq R + U \\ z = 2, \end{cases}$$

由此我们可以看到，整个问题可以重新表述为一个锥优化问题。上面的中间公式可以在 Pyomo 中实现为一个**旋转锥约束** [San23]，其形式为

$$\sum_{n=0}^{N-1} z_n^2 \leq 2r_1 r_2.$$

在我们的情况下，我们选择 $n = 1$，$z_0 = z$，$r_1 = R$，$r_2 = U$。采用此公式，完整的多层优化问题则为

$$\begin{aligned} \min \quad & \alpha U + \beta \sum_{n=1}^N (a_n y_n + b_n x_n) \\ \text{s.t.} \quad & R = R_0 + \sum_{n=1}^N \frac{x_n}{k_n} \\ & x_n \leq T y_n, \quad \forall n = 1, \dots, N \end{aligned}$$

## 6.6 一个完整的例子

$$\sum_{n=1}^{N} x_n \leq T$$
$$z^2 \leq 2RU$$
$$z = \sqrt{2}$$
$$R, U > 0$$
$$x_n \geq 0, \quad \forall n = 1, \dots, N$$
$$y_n \in \mathbb{B}, \quad \forall n = 1, \dots, N.$$

以下是实现该模型以获得最优解的 Pyomo 代码。

```python
import pyomo.kernel as pmo

def insulate(df, alpha, beta, R0, T):
    m = pmo.block()

    # index set
    m.N = df.index

    a = df["a"]
    b = df["b"]
    k = df["k"]

    # decision variables
    m.R = pmo.variable(lb=0)
    m.U = pmo.variable(lb=0)
    m.x = pmo.variable_dict({n: pmo.variable(lb=0) for n in m.N})
    m.y = pmo.variable_dict({n: pmo.variable(domain=pmo.Binary) for n in m.N})

    # objective
    m.cost = pmo.objective(
        alpha * m.U + beta * sum(a[n] * m.y[n] + b[n] * m.x[n] for n in m.N)
    )

    # insulation model
    m.insulation = pmo.constraint(m.R == R0 + sum(m.x[n] / k[n] for n in m.N))

    # total thickness limit
    m.thickness = pmo.constraint(sum(m.x[n] for n in m.N) <= T)

    # layer model
    m.layers = pmo.constraint_dict(
        {n: pmo.constraint(m.x[n] <= T * m.y[n]) for n in m.N}
    )

    # conic constraint
    m.q = pmo.conic.rotated_quadratic.as_domain(m.R, m.U, [np.sqrt(2)])

    return m

# application parameters
alpha = 30  # $ K / W annualized cost per sq meter per W/sq m/K
beta = 0.05  # equivalent annual cost factor
R0 = 2.0  # Watts/K/m**2
T = 0.15  # maximum insulation thickness
df = pd.DataFrame(
    {
        "Foam": {"k": 0.015, "a": 0.0, "b": 110.0},
        "Wool": {"k": 0.010, "a": 0.0, "b": 200.0},
    }
).T

m = insulate(df, alpha, beta, R0, T)
pmo.SolverFactory("mosek_direct").solve(m)
```

对于上述 pandas 数据框中指定的两种材料，最优解为 $x_0^* = x_{\text{foam}}^* = 0.0628$ 和 $x_1^* = x_{\text{wool}}^* = 0.0872$，如图 6.5 所示。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_221_0.png)

**图 6.5** 上述求解的两层问题的图形表示。绿线代表厚度约束 $x_0 + x_1 \leq T$，曲线是目标函数的等值线，最优解 $\mathbf{x}^* = (x_0^*, x_1^*)$ 以红色突出显示。

## 练习

**练习 6.1** 考虑一家拥有两个部门 $A$ 和 $B$ 的公司，它们需要在 $n$ 周内共同生产一种产品。每周都有必须满足的需求 $d_i$。公司可以现在生产产品并储存起来以满足未来的需求，但由于仓库容量有限，只能储存 $C$ 件产品（你可以假设可以储存小数件产品）。

由于劳动协议，部门 $A$ 和 $B$ 每周都有最低和最高工作小时数。这些最低和最高小时数可能每周不同。生产的产品数量等于部门 $A$ 工作小时数的平方根乘以部门 $B$ 工作小时数的平方根。（重要的是，$A$ 和 $B$ 需要工作的最低小时数可能导致生产的产品多于可储存的数量。在这种情况下，两个部门的工人仍然必须工作最低小时数，但不会生产超过可储存的最大数量的产品。）

你可以假设一周内生产的所有产品都在周末完成，并且所有需求都集中在周末（你不必担心一周*内*的产能或需求）。

目标是使部门 $A$ 和 $B$ 的总工作小时数最小化。定义一个二阶锥优化问题来解决这个问题。

**练习 6.2** 将以下优化问题表述为锥优化问题：

$$\begin{aligned}
\min \quad & \|Ax + b\|_1^2 \\
\text{s.t.} \quad & e^{a_1^T x + b_1} + e^{a_2^T x + b_2} + a_5^T x - \sum_{i=1}^n \ln(x_i) + b_5 \leq 0 \\
& \|Dx + d\|_\infty \leq 1 \\
& \sqrt{(a_3^T x + b_3)^2 + (a_4^T x + b_4)^2 + \sum_{i=1}^n x_i^2} + a_3^T x \leq 1 \\
& x \in \mathbb{R}
\end{aligned}$$

其中 $x, a_1, a_2, a_3, a_4, a_5 \in \mathbb{R}^n$, $D \in \mathbb{R}^{m \times n}$, $A \in \mathbb{R}^{m \times n}$, $b \in \mathbb{R}^m$, $b_1, b_2, b_3, b_4, b_5 \in \mathbb{R}$, 且 $d \in \mathbb{R}^m$。

**练习 6.3** 确定以下每个集合是否是凸集，以及是否是锥。

- (a) $\mathcal{S}_1 = \{x \in \mathbb{R}^2 \mid 2x_2 \leq x_1 \text{ and } 2x_1 \geq x_2\}$
- (b) $\mathcal{S}_2 = \{x \in \mathbb{R}^2 \mid 2x_2 \leq x_1 + 1 \text{ and } 2x_1 \geq x_2 + 1\}$
- (c) $\mathcal{S}_3 = \{x \in \mathbb{R}^2 \mid x_1 \geq -2x_2\}$
- (d) $\mathcal{S}_4 = \{x \in \mathbb{R}^2 \mid x_1^2 \leq x_2\}$
- (e) $\mathcal{S}_5 = \{x \in \mathbb{R}^2 \mid x_1^2 \geq x_2\}$

*提示：* 所有这些集合都是二维的，所以如果对你有帮助，你可以尝试绘制/可视化这些集合。

**练习 6.4** 证明每个二阶（或洛伦兹）锥 $K_{\text{SOCO}}^{n+1} = \{(x, t) : \|x\| \leq t\} \subseteq \mathbb{R}^{n+1}$ 都是凸锥。

**练习 6.5** 证明或证伪以下陈述：

- (a) 两个锥的并集本身是一个锥。
- (b) 两个凸锥的并集本身是一个凸锥。
- (c) 两个凸锥的交集本身是一个凸锥。

**练习 6.6** 证明 $\mathbb{R}_n^+$ 是自对偶锥，即 $(\mathbb{R}_n^+)^* = \mathbb{R}_n^+$。

**练习 6.7**

(a) 证明对于 $x_1, x_2 \geq 0$，以下等价关系成立：
$$x_3^2 \leq 2x_1x_2 \iff \sqrt{2x_3^2 + (x_1 - x_2)^2} \leq x_1 + x_2.$$
(b) 利用 (a) 和任何二阶锥都是凸锥的事实，证明集合
$$Q_3^r = \{x \in \mathbb{R}^3 \mid x_3^2 \leq 2x_1x_2, x_1 \geq 0, x_2 \geq 0\}$$
是一个凸锥。

**练习 6.8** 将以下每个约束写成 $A_ix - b_i \in K$ 的形式。
(a) $x(x+1) \leq t$。
(b) $\frac{(x^2+1)}{(2x+5)} \leq t$，其中 $x \geq 0$。
(c) $(2x+1)^4 + x \leq t$。
（你可以使用多个锥不等式，并且锥不等式中的 $x$ 不需要是 (a)、(b) 和 (c) 中不等式中出现的标量。）

**练习 6.9** 考虑以下约束：
$$\mathbb{P}\left(\sum_{i=1}^{10} x_i(a_i + b_iz) < 10\right) > 0.95, \tag{6.8}$$
其中 $a_i, b_i, i = 1, \dots, 10$ 是已知常数，$z$ 是一个随机变量，其概率分布为
$$\mathbb{P}(z = y_j) = p_j, \quad j = 1, \dots, N.$$
一种保守近似此类约束的方法是使用所谓的马尔可夫不等式，该不等式指出对于随机变量 $X$ 和常数 $\alpha$，有：
$$\mathbb{P}(X \geq \alpha) \leq \frac{\mathbb{E}\exp(X)}{\exp(\alpha)}.$$
利用这个不等式和指数锥，获得 (6.8) 的一个锥形、保守的近似。

**练习 6.10** 再次考虑练习 6.1 中需要建造仓库的情况。现在商店的数量等于 $m$，这些商店的坐标由 $v_1, \dots, v_m \in \mathbb{R}^2$ 给出。我们希望最小化*距离之和*，即从仓库到所有商店的距离之和。然而，我们有一个额外的约束，即任何商店到仓库的距离都不应超过 $R$。将此问题表述为一个二阶锥优化问题。

### 7 考虑不确定性：优化遇见现实

#### 7.1 引言

在迄今为止讨论的所有优化问题中，我们将问题描述中的量视为精确的，但在现实中，它们并不总是可以被信任或假设为我们所想的那样。不确定性可能会以以下形式对优化问题的解产生负面影响：

- 估计/预测误差（在机器学习驱动的世界中日益重要）：
    - 在生产计划问题中，未来的客户需求是一个预测值；
    - 在车辆路径问题中，沿各条道路的行驶时间是实时更新的预测值；
    - 在风电场布局问题中，发电量水平基于风力预测。
- 测量误差：
    - 仓库经理在当前库存水平的数据记录中可能存在错误；
    - 给定化学物质的浓度水平与预期不同。
- 实施误差：
    - 在一家化学公司中，一定数量的原料被送往生产，但由于设备误差，实际收到的数量略少；
    - 发送到天线的电力受发电机误差的影响。

由于存在如此多的不确定性，自然的问题是：

- 如何检查“事先不知道确切数字”对解决方案的性能可能有多糟糕？
- 如果一个给定的解决方案对问题参数的变化非常敏感，是否可以通过提前考虑不确定性来找到更好的解决方案？如果可以，如何实现？

在这个简短的章节中，我们将首先展示三个例子，说明如何检查解决方案对数据变化的敏感性。然后，我们将为本书的其余部分设定方向，其中两种主要方法——鲁棒优化和随机优化——将被“添加”到我们迄今为止所学的一切之上。

#### 7.2 三个说明性示例

以下三个示例按照不确定性对最优解影响的复杂程度递增顺序呈现：

1.  在最简单的情况下，不确定性不影响解的可行性，但可能意味着解在实际执行中成本更高/耗时更长；
2.  下一个层级是不确定性可能影响解的可行性，但仅限于单个时间段内；
3.  在最困难的情况下，不确定性影响给定决策时间段内解的可行性，其后果会延续到决策过程的后续时间段。

我们从一个航空公司每天都在解决的著名机队分配问题开始。

> **示例 7.1（机队分配问题）** 给定一组航班，航空公司需要以最具成本效益的方式确定每架飞机运营的具体航线。航空公司应尽量使用尽可能少的飞机，但同一架飞机只有在前一航班到达与下一航班起飞之间的时间间隔大于或等于一小时的情况下，才能运营两个连续的航班。

航空公司运营团队的任务是确定运营给定航班列表所需的最少飞机数量。这个问题被称为**机队分配问题**或**飞机轮转问题**，可以作为一个混合整数线性优化问题进行建模和求解。

MILO 建模的思路是在一个图中为每架飞机构建一条“可行路径”，其中航班是索引为 $1, \dots, F$ 的节点，并且有一个源节点 $0$ 和一个汇节点 $F + 1$，使得只能使用那些可以相互衔接运营的节点之间的弧。用 $\mathcal{F} = \{1, \dots, F\}$ 表示航班索引集合，用 $\mathcal{M} = \{1, \dots, M\}$ 表示飞机索引集合。

每架飞机可以使用的弧集合 $\mathcal{A} \subseteq \mathcal{F} \cup \{0\} \times \mathcal{F} \cup \{F + 1\}$ 为：
$$ \mathcal{A} = \bigcup_{f_1, f_2 \in \mathcal{F}} \{(f_1, f_2) : f_1 \text{ 至少在 } f_2 \text{ 起飞前 1 小时到达} \} \cup \bigcup_{f \in \mathcal{F}} \{(0, f), (f, F + 1)\}, $$
其中 $0$ 和 $F + 1$ 扮演虚拟航班/节点的角色。

在此背景下，对于 $a \in \mathcal{A}$ 和 $i \in \mathcal{M}$，$x_{a,i} \in \mathbb{B}$ 是一个二元决策变量，表示航班对 $a = (f_1, f_2)$ 是否由飞机 $i$ 运营（$x_{a,i} = 1$）或不运营（$x_{a,i} = 0$）。此外，我们使用二元变量 $y_i \in \mathbb{B}$（$i \in \mathcal{M}$）来跟踪飞机 $i$ 是否被使用。相应的 MILO 为：
$$ \min \sum_{i \in \mathcal{M}} y_i \quad (7.1a) $$
$$ \text{s.t.} \sum_{\substack{g \in \mathcal{F} \cup \{0, F + 1\}: \ a = (g, f) \in \mathcal{A}}} x_{a,i} = \sum_{\substack{h \in \mathcal{F} \cup \{0, F + 1\}: \ a' = (f, h) \in \mathcal{A}}} x_{a',i}, \quad \forall f \in \mathcal{F}, \forall i \in \mathcal{M} \quad (7.1b) $$
$$ \sum_{i \in \mathcal{M}} \sum_{g \in \mathcal{F} \cup \{0, F+1\}: a=(g,f) \in \mathcal{A}} x_{a,i} = 1, \quad \forall f \in \mathcal{F} \quad (7.1c) $$
$$ \sum_{f \in \mathcal{F} \cup \{0, F+1\}: a=(0,f) \in \mathcal{A}} x_{a,i} \le 1, \quad \forall i \in \mathcal{M} \quad (7.1d) $$
$$ x_{(f,0),i} \le y_i, \quad \forall f \in \mathcal{F}, \forall i \in \mathcal{M} \quad (7.1e) $$
$$ y_i \le y_{i-1}, \quad \forall i \in \mathcal{M}: i > 0 \quad (7.1f) $$
$$ x_{a,i} \in \mathbb{B}, \quad \forall a \in \mathcal{A}, i \in \mathcal{M} \quad (7.1g) $$
$$ y_i \in \mathbb{B}, \quad \forall i \in \mathcal{M}, \quad (7.1h) $$

其中：

-   目标函数 (7.1a) 旨在最小化使用的飞机数量；
-   约束 (7.1b) 强制要求对于给定的“真实”航班，使用飞机 $i$ 的“入弧”数量必须等于使用该飞机的“出弧”数量；
-   约束 (7.1c) 确保每个航班恰好由一架飞机运营；
-   约束 (7.1d) 强制要求每架飞机最多服务于一条“路径”；
-   约束 (7.1e) 确保如果使用给定飞机运营了至少一条弧 $(f,0)$，则该飞机被使用；
-   (7.1f) 是一个对称性破缺约束（它不改变问题，但使许多等价解中只有一个可行），确保我们按照飞机在飞机集合中出现的顺序使用它们。

让我们尝试使用以下数据求解该问题的一个实例：

表 7.1 一家小型航空公司需要运营的 $F = 30$ 个航班集合。

| 航班 | 起飞时间 | 到达时间 | 航班 | 起飞时间 | 到达时间 | 航班 | 起飞时间 | 到达时间 |
|---|---|---|---|---|---|---|---|---|
| 0 | 13 | 22 | 10 | 6 | 18 | 20 | 15 | 21 |
| 1 | 14 | 23 | 11 | 10 | 19 | 21 | 11 | 14 |
| 2 | 10 | 19 | 12 | 0 | 9 | 22 | 3 | 6 |
| 3 | 10 | 22 | 13 | 14 | 23 | 23 | 15 | 18 |
| 4 | 1 | 4 | 14 | 8 | 14 | 24 | 4 | 10 |
| 5 | 0 | 12 | 15 | 16 | 19 | 25 | 19 | 22 |
| 6 | 11 | 23 | 16 | 5 | 8 | 26 | 20 | 23 |
| 7 | 2 | 11 | 17 | 7 | 13 | 27 | 17 | 20 |
| 8 | 3 | 15 | 18 | 13 | 19 | 28 | 6 | 9 |
| 9 | 12 | 18 | 19 | 5 | 8 | 29 | 7 | 10 |

运营表 7.1 中的航班列表并满足所有时间约束所需的最少飞机数量为 14 架，最优调度方案见图 7.1（该方案不唯一！）。

当两个连续航班由同一架飞机调度，且间隔仅为一小时时，第二个航班的准时起飞并非总是可能。实际上，在实践中，只有“一切顺利”，即第一个航班准时到达且飞机服务时间不超过一小时，第二个航班才能无延误运营。情况并非总是如此，因此，前一个航班的延误可能会传播到后一个航班，导致两个航班都延误。

如何快速了解一个调度方案有多“冒险”？一个可能的代理指标是最优调度中相隔一小时间隔的连续航班对的数量。如图 7.1 所示，有五对这样的航班；见红色弧线。所有这些衔接都顺利进行的可能性有多大？在某些情况下，这可能很低。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_227_0.png)

**图 7.1** 针对表 7.1 给定实例，使用最少飞机数量的最优机队分配。这些弧线在图中绘制了可行路径，对应于将一架飞机分配给服务一个或多个航班。如果两个航班之间的时间严格大于最小过站时间（一小时），则弧线为绿色；如果等于，则为红色。

上述示例相当简单：如果出现问题，例如一个航班延误，其延误可能会传播到分配给同一架飞机的后续航班，但后者可能仍然可以运营，只是时间推迟。换句话说，参数/数据扰动可能会给乘客带来一些烦恼/不便（除非他们正在转机并可能错过下一趟航班），但不会影响问题本身的可行性（当然，它会影响底层 MILO 公式的可行性，但实际实施可以轻松调整）。

然而，存在一些优化问题，当某些参数/数据偏离其原始值时，它们会变得不可行，或者其原始最优解变得“无法修复”。考虑以下问题，它是 [Wil13] 中问题 12.3 的一个略微修改版本。

### 示例 7.2（使用共享资源的生产计划）

一位生产计划员必须决定下个月工厂要制造的产品组合。他的目标是最大化所有产品的总利润。每单位产品需要在各种加工机器上花费一定的时间（以小时计）。每个产品的数据见表 7.2。每种类型的可用机器数量如下：四台磨床、两台立式钻床、三台卧式钻床、一台镗床和一台刨床。

表 7.2 生产计划问题的产品数据。

| 产品 | 磨削 | 立式钻孔 | 卧式钻孔 | 镗孔 | 刨削 | 利润 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 0.5 | 0.1 | 0.2 | 0.05 | - | 7.0 |
| 1 | 0.7 | 0.2 | - | 0.03 | - | 6.0 |
| 2 | - | - | 0.8 | - | 0.01 | 8.0 |
| 3 | - | 0.3 | - | 0.07 | - | 4.0 |
| 4 | 0.3 | - | - | 0.10 | 0.05 | 8.0 |
| 5 | 0.2 | 0.6 | - | - | - | 9.0 |
| 6 | 0.5 | - | 0.6 | 0.08 | 0.05 | 3.0 |

假设整个月有 24 个工作日，每个工作日 8 小时，因此总共有 192 个可用工作小时。整个优化问题可以表述为一个整数线性优化问题：

$$ \max \sum_{p \in P} c_p x_p $$
$$ \text{s.t.} \sum_{p \in P} a_{p,r} x_p \leq b_r, \quad \forall r \in R $$
$$ x_p \in \mathbb{Z}_+, \quad \forall p \in P, $$

其中 $p \in P$ 是产品，$r \in R$ 是机器（资源），每种资源的可用量为 $b_r$，$a_{p,r}$ 是产品 $p$ 在机器 $r$ 上的资源需求，$c_p$ 是产品 $p$ 的单位利润，决策变量 $x_p$ 是生产数量。

最优生产计划为 $x_0 = 0$，$x_1 = 116$，$x_2 = 720$，$x_3 = 0$，$x_4 = 1885$，$x_5 = 601$，$x_6 = 0$，利润为 26,945。

现在假设每个产品的机器需求数据不是精确已知的，而是预计会在两个方向上变化最多 5%。这意味着我们可能面临资源不足以生产所需数量的情况。我们如何研究这种资源短缺的潜在影响？

一种可能的方法是进行模拟研究，我们决定按随机顺序生产非零数量的产品，并对每个产品检查每种资源剩余多少。如果资源总量不足以满足全部数量，我们将生产削减到可行的数量。对于产品顺序的每种随机排列，加工时间 $a_{p,r}$ 的一个特定实现变为 $(1 + z_{p,r})a_{p,r}$，其中 $z_{p,r}$ 是从区间 $[-0.05, 0.05]$ 中随机抽样的实数。在这种情况下，模拟利润等于 26,474.55，期望生产量与平均模拟生产量的比较见表 7.3。

## 7 考虑不确定性：优化与现实

表 7.3 展示了示例 7.2 生产问题中，在模拟条件下期望与实际平均实现的生产水平。

| 产品 | 期望值 | 实现值 |
|---|---|---|
| 0 | 0.0 | 0.00 |
| 1 | 116.0 | 74.63 |
| 2 | 720.0 | 708.00 |
| 3 | 0.0 | 0.00 |
| 4 | 1885.0 | 1839.65 |
| 5 | 601.0 | 585.59 |
| 6 | 0.0 | 0.00 |

因此，平均实现利润比假设值低约 3.13%，生产数量也与预期不同。如果公司已就交付的产品数量签订了合同，那么由于未能达到交付目标，公司可能会陷入困境。

在多阶段问题中，情况变得更加复杂，因为即使是单个参数/数据的扰动也可能在多个时间段内传播。例如，在示例 7.1 中，如果一个航班延误，它会影响同一架飞机所有后续航班的到达时间。在这种情况下评估不确定性的影响时，仅仅“试图通过操纵参数值（同时保持解不变）来使约束被违反”是不够的，我们还需要考虑到决策者有机会通过后续决策来适应变化，正如接下来的例子所示。

示例 7.3（BIM 生产计划对不确定需求的鲁棒性分析）
考虑第 2.5 节描述的 BIM 公司原材料采购计划问题。进一步假设采购计划是“时间冻结的”，即每个月采购的原材料数量恰好是该示例最优解中的数量，但现在芯片的需求量在各个月份之间可能不同。
具体来说，我们假设两种芯片的需求量相对于预测值可能增加或减少 ρ = 10%。在这种情况下，我们如何检查采购计划的可行性？
我们运行一个小规模模拟，以观察系统在各种需求场景下的行为。在这种模拟中，我们可以跟踪几个量：库存状态，以及如果在特定月份生产不足可能导致的未满足需求。由于需求可能与假设值不同，我们需要假设决策者对此如何反应，因为可能发生以下情况：

- 在需求低于预期的情况下，我们可能生产了最初假设数量的芯片，这意味着会有芯片剩余——这产生了对“芯片库存”量的需求，或者需要假设多余的芯片会损失；
- 在需求过剩的情况下，我们可以在库存允许的情况下扩大生产以满足需求，或者我们可以坚持原始生产计划——在这种情况下，跟踪有多少过剩需求未被满足会很有帮助。

为了说明，让我们假设在每个月，根据观察到的需求，我们调整芯片生产以最小化未满足的需求量，同时保持在产能约束范围内。

图 7.2 描绘了随时间推移，每种类型芯片的平均未满足需求数量。它表明，如果满足需求是首要任务，那么在原材料订单保持固定的情况下，仅仅针对预测需求进行优化并不是最佳解决方案。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_230_0.png)

**图 7.2** 在包含 50 个样本、不确定性 $\rho = 10\%$ 的模拟中，每种芯片类型的平均未满足需求。

这表明，如果满足需求是首要任务，那么在原材料订单保持固定的情况下，仅仅针对预测的芯片需求进行优化并不是最佳解决方案。

#### 7.3 包含不确定性的优化

优化*并*考虑不确定性意味着我们寻求一个能考虑“数据的不同可能结果”的解。从逻辑上讲，这听起来像是“同时解决同一问题的多个版本”，因此我们可以预期，与确定性情况相比，这会增加问题的难度。

此外，问题非常模糊，因为不再有“目标函数的单一结果”——一切都取决于数据的实现。例如，如果目标函数的值依赖于不确定参数，那么应该最小化哪个值？是所有可能值的平均值，还是最坏情况下的值？约束条件也是如此——约束是否满足取决于未知值，我们是希望它们在 90% 的可能结果中被满足，还是在*所有*可能结果中都被满足？

关键决策如下：

- 最重要的不确定性是什么？
- 某些决策是否可以在不确定性变得已知后进行修改，还是我们需要事先固定所有决策？
- 我们对不确定性了解多少？我们是否有可以作为概率分布使用的过去数据或预测，还是只知道给定参数与其估计值的偏差不超过，比如 5%？
- 我们在解决问题时采用什么心态？是针对平均性能还是最坏情况性能进行优化？我们是希望约束始终被满足，还是以足够高的概率被满足？

有许多使用优化的研究和应用领域，每个领域对上述问题的回答方式不同，这导致了不同的（元）算法。使事情更加复杂的是，在诸如第 5 章和第 6 章给出的一般问题中包含不确定性，比在第 2 至 4 章的基于 MILO 的问题中要困难得多。

为了保持简洁，并意识到第 2 至 4 章的材料足以涵盖绝大多数现实世界问题，我们采用“我们有一个 MILO 公式化的问题，需要处理其中的不确定性”的心态。为此，我们提出三种方法：

- 添加到确定性方法中的*简单技巧*——有时，对确定性问题进行简单且基于常识的修改就能“完成”考虑不确定性的任务。
- *鲁棒优化*：一种通用范式，我们定义不确定性的一组可能结果，并要求解在假设最坏情况结果（针对你的特定解）总会发生的情况下表现最佳。
- *随机优化*：一种通用范式，我们（基于数据）定义未知参数的概率分布，并希望解在平均意义上表现最佳，和/或满足某些概率保证。

这些方法最好用我们已经研究过的例子来说明，表 7.4 给出了这三种方法的可能实现方式（并非唯一可能的方式）。

从表中看，“鲁棒”和“随机”优化列中提出的方案似乎过于复杂。虽然它们的实现确实比“技巧”更复杂，但可能在解的保守性较低方面得到回报，即它们能产生更好的目标函数值，而不会变得“对从未发生的事件具有鲁棒性”。

#### 7.4 设置与展望

如前所述，从现在开始，我们将专注于可以表述为 MILO 且受不确定性影响的问题。从数学上讲，这意味着如下形式的问题

```
min  c^T x
s.t. A(z)x ≤ b(z),
     x ∈ R^n,
```

表 7.4 以三个考虑的问题为例，概述了关键的不确定性处理方法。

| 示例 | 考虑不确定性的技巧 | 鲁棒优化 | 随机优化 |
| :--- | :--- | :--- | :--- |
| 机队分配 示例 7.1 | 保持飞机数量固定，最小化“有风险的 1 小时衔接”数量 | 假设最多有五个航班延误不超过 1 小时。最小化飞机数量，确保没有航班的延误传播到另一个航班 | 假设每个航班有 5% 的概率延误 1 小时，最小化飞机数量，使得预期的延误总和小于 4 小时 |
| 生产计划 示例 7.2 | 假设每个任务额外增加 5% 的持续时间 | 假设最多两个任务可能延长最多 5%，但你不知道是哪两个，找到一个利润最大化的生产计划，确保在每种此类场景下约束都成立 | 假设每个任务持续时间有 0.3 的概率延长 10%。以 80% 的计划可行性保证最大化利润 |
| 库存控制 示例 7.3 | 每种材料保持 5% 的额外库存 | 假设每个时期的需求变化为 ±5%，且 12 个月内的总绝对需求扰动最多为 10% | 假设每个时期的需求在名义值的 [95%, 105%] 范围内均匀分布，以 95% 的概率不缺货为约束最小化库存成本 |

其中我们假设系数矩阵 $A(z) \in \mathbb{R}^{m \times n}$ 和向量 $b(z) \in \mathbb{R}^m$ 线性依赖于不确定参数 $z$。更具体地说，对于每个 $i = 1, \dots, m$，(7.2) 的第 $i$ 个约束具有形式

$a_i(z)^\top x \leq b_i(z)$，

或者更明确地，

$(a_i + A_i z)^\top x \leq b_i + b_i^\top z$，

前提是 $a_i(z) = a_i + A_i z$ 且 $b_i(z) = b_i + b_i^\top z$。

为简单起见，我们假设 (7.2) 的目标函数不依赖于不确定性，但在后续章节中，我们将展示如何处理它确实依赖于不确定性的情况。

问题 (7.2) 是单阶段不确定性下优化问题的一个例子，其中 $x$ 需要在观察到 $z$ 之前决定。通常，在观察到（部分）不确定性后，某些决策可以被调整。因此，我们还将讨论在多阶段设置下求解优化问题，允许不确定性呈现随机或最坏情况的性质。以下方案概述了本书剩余部分的结构：

| 决策阶段 | 单阶段 | 多阶段 |
| :--- | :--- | :--- |
| 不确定性思维 | 最坏情况 | 第8章 | 第10章 |
| | 随机性 | 第9章 | 第10章 |

由于目前尚无广泛采用的软件包来解决不确定性下的优化问题，我们将更详细地解释特定算法的实现细节。

## 练习

**练习 7.1** 本练习旨在反思数据不确定性对多个系统所用优化解决方案的影响，以及为它们选择最佳解决方案方法。

- (a) 请列举至少三种必然存在于地图导航系统中的不确定性类型。你认为这些不确定性是如何处理的？
- (b) 假设你的数据非常符合某种统计分布。例如，你处理的是行程时间，而这些时间可以用（平移的）指数分布很好地建模。在所介绍的方法（随机、鲁棒、简单技巧）中，哪一种似乎最合理地用于确定最短路径？
- (c) 假设你的优化模型涉及危及生命的决策，例如确定施加于特定身体组织的辐射强度（优化的量是同时使用的多个波束的强度），并且在治疗过程中患者的确切位置存在不确定性。你会选择哪种方法？
- (d) 假设你的模型非常复杂，但你非常清楚不确定性的对抗性影响。例如，在复杂的供应链中，你可以非常可靠地将客户需求的变化转化为库存的平均成本或客户信任的损失。你会倾向于使用哪种方法？

### 8 鲁棒优化

#### 8.1 引言

本章介绍鲁棒优化（RO），我们的目标是解决一个混合整数线性规划（MILO）问题，其中一些参数/数据可以取多个（可能是无限多个）值，并且我们希望最优解在假设未知问题参数可能总是呈现“最坏可能”情况时，仍能表现“尽可能好”。

> **例 8.1** 考虑例7.2中的生产计划问题，其中不确定性影响任务的持续时间。回顾一下，$P$ 表示产品的集合，$R$ 是机器的集合，它们是共享资源。为了以鲁棒的方式处理这个问题，让我们引入一个集合 $Z$，它包含不确定参数（即可能的任务持续时间）可以取的值。更具体地说，让我们假设所有任务都可以超过其标称持续时间 $a_{p,r}$ 一个“额外余量” $\rho > 0$，因此取值为
>
> $$Z = Z(\rho) := \{\tilde{a}_{p,r} : \tilde{a}_{p,r} \in [a_{p,r}, (1+\rho)a_{p,r}], p \in P, r \in R\}.$$
>
> 根据这个定义，同一问题的鲁棒形式变为：
>
> $$\min \sum_{p \in P} c_p x_p \quad (8.1)$$
> $$\text{s.t.} \sum_{p \in P} \tilde{a}_{p,r} x_p \leq b_r, \quad \forall r \in R, \forall \tilde{a}_{p,r} \in Z$$
> $$x_p \in \mathbb{Z}_+, \quad \forall p \in P.$$
>
> 可以验证，这个问题等同于我们简单地假设每个任务持续时间都达到其最大持续时间的问题，因此，求解它只需将系数 $\tilde{a}_{p,r}$ 替换为其最大可能值 $(1+\rho)a_{p,r}$。
>
> 然而，假设每个任务都多花 $\rho$ 百分比的时间有点过于保守，因为我们并不期望所有任务都达到其最大持续时间。一个替代方案可以是假设所有任务持续时间与其标称值（因此是我们的“预测误差”）的绝对差值的总和被某个标量 $\Gamma > 0$ 所限定。这将导致不确定参数的一个不同集合 $Z$，即
>
> $$Z(\Gamma) := \left\{ \tilde{a}_{p,r} : \tilde{a}_{p,r} \in [a_{p,r}, (1+\rho)a_{p,r}], p \in P, r \in R, \sum_{p,r} |\tilde{a}_{p,r} - a_{p,r}| \leq \Gamma \right\}. \quad (8.2)$$
>
> 构建一个如 (8.2) 所示的合理结果集合并非不合理，但是，假设 $Z(\Gamma)$ 如 (8.2) 所定义，并且在给定我们的决策下，持续时间的最坏可能实现会发生，我们如何求解问题 (8.1) 呢？答案并非显而易见，因为不清楚 $Z(\Gamma)$ 中的最坏情况是什么。

本章旨在开发处理不确定性集合和鲁棒问题的方法，例如上述示例中的问题。然而，为了开发方法，首先需要解决一些相当基本的问题，以便优化问题能够被明确定义：

- 应该如何从数学上表述优化问题，以反映“在最坏可能情景下的最佳可能解决方案”的思想？
- 如何构建“合理的”**不确定性集合** $Z$，其中包含情景/不确定参数的实现？

我们将在第8.2节解决第一个问题，在第8.3节解决第二个问题，之后才在第8.4节转向具体的求解方法。

#### 8.2 鲁棒优化建模

##### 8.2.1 最坏情况下的最佳解决方案

为了正确表述 (MI)LO 问题的鲁棒版本，我们首先引入一些标准符号。假设我们正在求解一个一般的 MILO 问题，其系数依赖于一个参数向量 $z \in \mathbb{R}^l$，即

$$\begin{aligned}
\min \quad &(c + Cz)^\top x \\
\text{s.t.} \quad &(a_i + A_i z)^\top x \leq b_i + b_i^\top z, \quad i = 1, \dots, m \\
&x \in \mathbb{R}^n,
\end{aligned}$$

其中 $x \in \mathbb{R}^n$ 是决策变量向量（如果需要，我们可以自由添加整数约束），$c, a_i \in \mathbb{R}^n$，$b_i \in \mathbb{R}$。矩阵 $C, A_i \in \mathbb{R}^{n \times l}$ 和向量 $b_i \in \mathbb{R}^l$ 描述了 $z$ 如何分别影响目标函数和约束条件。因为当 $z = 0$（“无数据扰动情况”）时，$C$、$A_i$ 和 $b_i$ 变得无关紧要，所以我们称 $c, a_i$ 和 $b_i$ 为**标称值**。因此，我们将 $Z$ 称为不确定性集合，将任何单个元素 $z \in Z$ 称为**情景**。

我们的目标是在知道实现的情景 $z$ *之前*，优化并找到*最佳*决策 $x$，并假设 $z$ 在给定我们的决策下可能呈现其最坏可能的值。因此，为了表述一个**鲁棒 MILO**：

- 我们最小化目标函数在所有 $z \in Z$ 上的最坏可能值，即
$$\sup_{z \in Z} (c + Cz)^\top x,$$
- 我们将每个约束重写为
$$\sup_{z \in Z} \{(a_i + A_i z)^\top x - b_i - b_i^\top z\} \leq 0$$
$$\iff (a_i + A_i z)^\top x - b_i - b_i^\top z \leq 0, \quad \forall z \in Z,$$
因为我们希望每个约束对所有 $z \in Z$ 都成立。

如果我们将这两个要素结合起来，我们得到以下表述：

$$\min_{x} \sup_{z \in Z} \left\{ (c + Cz)^\top x \right\}$$
$$\text{s.t.} \quad (a_i + A_i z)^\top x \leq b_i + b_i^\top z, \quad i = 1, \dots, m, \quad \forall z \in Z$$
$$x \in \mathbb{R}^n. \quad (8.3)$$

这就是我们需要将任何希望使用鲁棒优化求解的 MILO 问题转换成的问题表述。因此，在接下来的几节中，我们将专注于建模，解释如何将手头的问题等价地重新表述为 (8.3)。

##### 8.2.2 移除受不确定性影响的等式约束

鲁棒优化建模的第一个重要方面是，我们不能直接处理具有不确定参数的等式约束的问题。为了理解这一点，请考虑以下示例。

> **例 8.2（汽车制造 第1部分）** 假设一家汽车工厂需要规划其 $n$ 个月的生产。单辆汽车的生产成本在不同月份可能不同，第 $t$ 个月为 $p_t$。每个月底未售出的任何汽车都有库存成本 $h$（在整个规划期内恒定）。第 $t$ 期的客户需求（必须满足）为 $z_t$。优化问题可以写为
>
> $$\min \sum_{t=1}^n p_t x_t + h \sum_{t=1}^n v_t$$
> $$\text{s.t.} \quad v_1 = x_1 - z_1$$
> $$v_t = v_{t-1} + x_t - z_t, \quad t = 2, \dots, n$$
> $$x_t, v_t \geq 0, \quad t = 1, \dots, n,$$
>
> 其中决策变量 $x_t$ 描述第 $t$ 个月生产多少辆汽车，$v_t$ 是第 $t$ 个月后的库存。约束 $v_t \geq 0$ 保证客户需求得到满足。现在假设我们为客户需求添加一个不确定性集合 $Z$，得到以下问题：
>
> $$\min \sum_{t=1}^n p_t x_t + h \sum_{t=1}^n v_t$$
> $$\text{s.t.} \quad v_1 = x_1 - z_1, \quad \forall z \in Z$$
> $$v_t = v_{t-1} + x_t - z_t, \quad t = 2, \dots, n, \quad \forall z \in Z$$
> $$x_i, v_i \geq 0, \quad i = 1, \dots, n.$$
>
> 这个表述没有意义，因为约束
>
> $$v_i = v_{i-1} + x_i - z_i, \quad z \in Z,$$
>
> 如果 $z_i$ 可以取多个不同的值，那么对于固定的 $v$ 和 $x$ 来说，这个约束不可能成立。

上述示例并不意味着涉及不确定参数的等式约束问题无法进行“鲁棒化”。我们仍然可以通过消除部分变量来处理这类问题。其直观思路是：若存在等式约束，则可将其中一个变量用其他变量表示。

> **示例 8.3（汽车制造问题第二部分）** 在示例 8.2 描述的汽车制造问题中，我们可以通过将每个变量 $v_i$ 表示为 $v_i = \sum_{s=1}^i (x_s - z_s)$ 来消除所有变量 $v_i$。代入这些表达式后，问题可重写为

$$\min \sum_{i=1}^n p_i x_i + h \sum_{i=1}^n \sum_{s=1}^i (x_s - z_s)$$

$$\text{s.t.} \sum_{s=1}^i (x_s - z_s) \geq 0, \quad i = 1, \dots, n$$

$$x_i \geq 0, \quad i = 1, \dots, n,$$

该问题仅包含不等式约束，因此当 $z$ 可取多个值时具有实际意义。

##### 8.2.3 “等价”问题的非等价性

在前面的章节中，同一个问题可以用不同方式表述并得到相同的最优解，这一点是明确的。然而，一旦我们为两个“等价”的优化问题引入鲁棒性，情况可能就不同了。

> **示例 8.4** 考虑约束 $z_1 x_1 + z_2 x_2 \leq 4$ 与以下约束系统：

$$\begin{cases} z_1 x_1 \leq t_1 \\ z_2 x_2 \leq t_2 \\ t_1 + t_2 \leq 4. \end{cases}$$

对于任意固定的 $z = (z_1, z_2)$，这两个系统是等价的，因为对应的两个可行集

$$X_1 = \{x \in \mathbb{R}^2 : z_1 x_1 + z_2 x_2 \leq 4\} \text{ 和}$$
$$X_2 = \{x \in \mathbb{R}^2 : \exists t_1, t_2 : t_1 + t_2 \leq 4, z_1 x_1 \leq t_1, z_2 x_2 \leq t_2\}$$

是相等的。然而，考虑不确定性集合 $Z = \{z : -1 \leq z_1, z_2 \leq 1, z_1 + z_2 = 0\}$，这会导致可行集

$$\widetilde{X}_1 = \{x : z_1 x_1 + z_2 x_2 \leq 4 \; \forall z \in Z\} \text{ 和}$$
$$\widetilde{X}_2 = \{x : \exists t_1, t_2 : t_1 + t_2 \leq 4, z_1 x_1 \leq t_1 \; \forall z \in Z, z_2 x_2 \leq t_2 \; \forall z \in Z\}.$$

可以验证

$$\widetilde{X}_1 = \{x : \max\{x_1 - x_2, x_2 - x_1\} \leq 4\} \text{ 且 } \widetilde{X}_2 = \{x : |x_1| + |x_2| \leq 4\},$$

并且特别地，$\widetilde{X}_1 \neq \widetilde{X}_2$。

在上述示例中，两个不确定参数显然密切相关（我们有 $z_1 + z_2 = 0$，因此 $z_1$ 和 $z_2$ 不能自由达到其极值），并且在原始约束中它们是共同出现的。然而，一旦我们将它们解耦到不同的约束中并施加鲁棒性，$z$ 的不同场景将使两个不同的约束达到“最坏可能”。为这种不可能发生的事件做准备，会导致最终的表述过于保守。

##### 8.2.4 消除目标函数中的不确定性

我们建模方法的最后一个方面是一个相当直观的技巧，它在开发求解方法时被证明非常有帮助。不失一般性，我们可以考虑仅在约束中存在不确定性的鲁棒优化问题。确实，如果目标函数中存在不确定性，例如 $(c + Cz)^\top x$，我们可以通过引入辅助变量 $t \in \mathbb{R}$ 并使用以下标准技巧来“消除”它：

```
min $t$
s.t. $(c + Cz)^\top x \leq t$, $\forall z \in Z$
$(a_i + A_i z)^\top x - b_i - b_i^\top z \leq 0$, $i = 1, \dots, m$, $\forall z \in Z$
$x \in \mathbb{R}^n, t \in \mathbb{R}$.
```

问题 (8.3) 和 (8.4) 是*等价*的，这意味着从任一问题的最优解出发，可以构造出另一个问题的最优解，且目标函数值相同。这一事实的好处在于，它使我们能够将关于鲁棒优化的全部讨论简化为仅关于约束的讨论（类似于线性优化问题“标准形”的作用）。

##### 8.2.5 建模 – 总结

我们可以用以下几点来总结本节：

- 如果存在受不确定性影响的等式约束，应通过代入法消除它们；
- 通过将相关约束拆分为更小的约束来分离相关不确定性，可能导致过于保守的解；
- 不确定性可以从目标函数中消除。

鉴于此，从现在起我们将考虑以下标准化问题：

```
min $c^\top x$
s.t. $(a_i + A_i z)^\top x \leq b_i + b_i^\top z$, $i = 1, \dots, m$, $\forall z \in Z$
$x \in \mathbb{R}^n$.
```

#### 8.3 不确定性集合设计

##### 8.3.1 基本建模选择

$Z$ 场景的构建是鲁棒优化问题表述和求解的核心。为了使鲁棒优化方法在数学上可行，我们假设集合 $Z$ 是紧致且凸的。除了这个基本假设外，我们通常会落入以下两种情况之一：

- *关于 z 没有数据或统计信息*。在这种情况下，技术层面可做的相对较少，最佳策略是构建一个“合理的”结果/场景集合。例如，在示例 7.2 的情况下，可以基于专家知识假设，最多有五个任务可能同时比其标称持续时间延长最多 10%。
- *有关于 z 的统计信息*。这种情况可能意味着历史数据、概率分布或具有特定不确定性估计的预测（贝叶斯预测、置信区域），我们可以利用这些来构建一个以*高概率*包含 z 结果的不确定性集合。

读者可以尝试为本书迄今为止讨论的许多优化问题（例如，示例 7.1 中通常可以预期有多少航班延误）提出“常识性”的不确定性集合版本。下面，我们给出两个示例，说明数据驱动不确定性集合的可能来源以及需要做出的建模选择。

> **示例 8.5（从数据构建不确定性集合）** 当有关于可能扰动值的数据时，可以指定不确定性集合 Z，使其包含 α ∈ (0, 1)% 的实现值。在这样做时，重要的是保持不确定性集合尽可能小，因为其体积越大，解就越安全，但这是以目标函数值为代价的。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_239_0.png)

图 8.1 展示了几个拟合到二维数据样本的集合示例，其中数据样本可以对应于芯片生产中的实际原材料使用量（示例 2.1）——我们将在本章末尾详细阐述这个示例。

在图 8.1 的左侧面板中，我们看到一个数据样本，已为其拟合了一个包含 100 个点中 87 个的矩形不确定性集合（覆盖实际实现的*高概率*）。在中间面板中，我们可以观察到另一个样本，这次是高度相关的样本。直接为此样本拟合一个矩形会得到一个包含大量“空白空间”的集合，这可能导致过于保守的解决方案。在这种情况下，可以先旋转数据，然后为数据拟合一个形状，如右侧面板所示。

**示例 8.6（从预测误差构建不确定性集合）** 在基于预测的背景下，可以使用特定的预测引擎来估计不确定参数的 90% 置信区间。在图 8.2 中，我们展示了未来 10 周客户需求的点预测（黑色曲线）以及需求的默认 5% 和 95% 分位数曲线（“置信集” – 蓝色区域）。不确定性集合（红色阴影区域）是针对每个 $x$ 坐标值定义的，为“置信区间的一半”。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_240_0.png)

这种形式的不确定性集合可以在示例 7.3 中芯片生产的需求预测背景下构建。

##### 8.3.2 不确定性集合的形状

我们现在概述不确定性集合可以采取的几种“形状”。正如我们将在本章后面看到的，不确定性集合可以采取的具体形状对最终待解决问题的复杂性有重大影响。因此，拥有一份适用于各种情况的“形状”简短列表非常重要，以保持问题 (8.5) 易于求解。

#### 盒式不确定性

建模不确定性最简单的想法是让每个未知量独立于其他量变化。也就是说，我们为每个不确定参数创建一个可能值的区间，从而得到最简单的**盒式不确定性集合**：

$$Z = \{z \in \mathbb{R}^l : l_j \le z_j \le u_j, j = 1, \dots, l\} = \prod_{j=1}^l [l_j, u_j]. \tag{8.6}$$

这就是在示例 7.2 中用于测试初始解鲁棒性的不确定性集合类型。

## 预算不确定性

上一节的盒式不确定性集以其简单性为优势。然而，在现实情况中，所有参数 $z_j$ *同时*达到其最*极端*（上界或下界）值的情况并不常见。因此，盒式不确定性集可以被“裁剪”，同时仍然包含 $z$ 的大多数统计场景。实现这一方法的一个非常流行的想法是**基数约束不确定性集**或**预算不确定性集**[BS04]。该集合的高层思想如下：

> 对于不确定参数 $z$ 的每个分量 $z_i$，我们已知其标称值 $\bar{z}_i$，并且它位于区间 $[\bar{z}_i - \hat{z}_i, \bar{z}_i + \hat{z}_i]$ 内，但 $z_i$ 中最多有 $\Gamma$ 个分量可以同时*偏离*其标称值。

在数学上，这一思想表述如下：

$$Z = \left\{ z \in \mathbb{R}^l : \bar{z}_j - \hat{z}_j \leq z_j \leq \bar{z}_j + \hat{z}_j, j = 1, \dots, l, \sum_{j=1}^l \frac{|z_j - \bar{z}_j|}{\hat{z}_j} \leq \Gamma \right\}.$$

其好处在于，它“裁剪”了盒式不确定性集的“角落”，同时仍然是一个可以用有限数量的线性优化（LO）约束来表述的集合（这将导致鲁棒问题具有混合整数线性优化（MILO）可表示性）。

请注意，在 $\bar{z}_j = 0$ 且 $\hat{z}_j = 1$ 对于每个 $j = 1, \dots, l$ 都成立的特殊情况下，预算不确定性集允许更紧凑的描述，即

$$Z = \{ z \in \mathbb{R}^l : \|z\|_\infty \leq 1, \|z\|_1 \leq \Gamma \}.$$

## 椭球不确定性

如前所述，在数据驱动的背景下，统计信息可用于构建高概率不确定性集。在统计学中，多维参数向量的典型置信区域是一个椭球体，当我们假设不确定参数服从多元正态分布时，它自然产生。

这引出了一个自然的想法，即将不确定性集设为一个椭球体，即

$$Z = \{ z \in \mathbb{R}^l : \|Pz - c\|_2 \leq r \}.$$

与预算不确定性集类似，椭球体的好处在于“不包含场景的角落”，并且可以从真实数据出发以统计上合理的方式构建。例如，可以构建包含大多数可用数据点的最小可能椭球体，类似于示例 6.20。

## 一般锥不确定性集

到目前为止考虑的所有不确定性集都可以包含在以下一般性表述中：

$$Z = \{ z \in \mathbb{R}^l : F_j z + f_j \in K_j, j = 1, \dots, K \}, \quad (8.7)$$

其中每个 $K_i$ 是我们在第 6 章中引入的线性优化（LO）、二阶锥优化（SOCO）或半定优化（SDO）锥之一。由于其通用性，我们将在第 8.4.2 节中使用此表述，为所有类型的不确定性集提供所谓的**鲁棒对等式**的通用推导。

##### 8.3.3 不确定性集的规模设定

无论不确定性集的“形状”如何，获得的解决方案都需要进行测试（通常使用我们在第 7 章中所做的模拟），以查看其是否满足预期目标。之所以需要这样做，原因如下。如果构建一个不确定性集以使解决方案至少具有 $(1 - \alpha)\%$ 的可行性保证，那么该解决方案通常会比这更鲁棒。

为了更好地理解这一点，我们在图 8.3 中可视化了 $z$ 空间中的情况，其中采用的不确定性集是一个椭球体。对于一个固定的可行解 $\bar{x}$，使得单个约束成立的 $z$ 集合是一个半空间，定义为

$$\left\{ z : (A_i^\top x + b_i)^\top z \leq b_i - a_i^\top x \right\}.$$

根据我们解决方案的构建方式，我们知道这个半空间包含不确定性集（因为解决方案的构建是为了对 $Z$ 中的所有实现都有效）。然而，如果我们对所有约束的所有此类半空间求交集，我们得到图 8.3 中的三角形阴影区域。这个解决方案的“鲁棒性区域”包含不确定性集 $Z$，但也包含更多内容。

构建不确定性集更多是一门艺术，而非精确科学。它应尽可能基于数据或专家知识，并最好使用最简单的约束（线性或二阶锥约束）。“初次猜测”的不确定性集不太可能导致完美的解决方案，因此，集规模的校准过程，加上解决方案性能的模拟，是必须的。

#### 8.4 解决方法

在讨论了使问题（例如 (8.5)）有意义的必要细节之后，我们现在可以给出解决鲁棒优化（RO）问题的两种方法。这归结为在以下选项之间做出选择：

-   迭代地从 $Z$ 构建一个有限的场景列表，我们的解决方案对该列表是鲁棒的；
-   使用数学将问题转换为等效形式，其中每个可行解对于所有 $z \in Z$ 都立即可行。

第一种方法简单，但可能需要多次迭代，而第二种方法只需解决一次，但需要更多的数学知识。

##### 8.4.1 对抗性方法

鲁棒问题具有两层结构：有一个优化器试图选择最佳的 $\boldsymbol{x}$，还有一个对手，在给定固定决策 $\boldsymbol{x}$ 的情况下，将选择最坏的可能场景 $\boldsymbol{z}$。因此，逻辑上这个问题可以顺序求解：找到某个 $\boldsymbol{x}$，然后找到相应的最坏情况 $\boldsymbol{z}$，修正 $\boldsymbol{x}$ 使其对该场景也鲁棒，并以这种方式持续迭代。

这种直觉部分正确：尽管 $Z$ 包含无限多个元素，但在实践中，只有相对较少的 $Z$ 的元素*真正重要*。换句话说，如果只考虑整个集合 $Z$ 的一个有限场景子集 $\overline{Z} \subset Z$，我们可以期望最优解是相同的。这是迭代方法的核心思想，它逐渐扩展一个有限的场景集，只使用重要的新场景，直到找到鲁棒解。

是否有保证这种迭代方案最终会结束？如果集合 $Z$ 是一个多面体（即，它仅使用线性约束来表述），答案是肯定的：由于有界多面体中只有有限多个顶点，这种添加场景的迭代过程必须结束。然而，需要添加的场景数量可能相当大。

考虑到 (8.7) 中定义的一般不确定性集，该算法过程可以描述如下：

1.  为每个约束 $i$（其中 $i = 1, \dots, m$）初始化一个单独的场景集 $\overline{Z}^i = \{\mathbf{0}\}$。
2.  通过枚举约束 $i$ 在有限集 $\overline{Z}^i$ 的所有元素上，求解主问题
    $$\begin{aligned}
    \min \quad & \boldsymbol{c}^\top \boldsymbol{x} \\
    \text{s.t.} \quad & (\boldsymbol{a}_i + A_i \boldsymbol{z})^\top \boldsymbol{x} \leq b_i + \boldsymbol{b}_i^\top \boldsymbol{z}, \quad i = 1, \dots, m, \quad \forall \boldsymbol{z} \in \overline{Z}^i \\
    & \boldsymbol{x} \in \mathbb{R}^n,
    \end{aligned}$$
    并将最优解记为 $\bar{\boldsymbol{x}}$。
3.  对于每个 $i$，求解相应的**悲观子问题**：
    $$\begin{aligned}
    \max_{\boldsymbol{z}} \quad & (\boldsymbol{a}_i + A_i \boldsymbol{z})^\top \bar{\boldsymbol{x}} - \boldsymbol{b}_i^\top \boldsymbol{z} \\
    \text{s.t.} \quad & F_j \boldsymbol{z} + \boldsymbol{f}_j \in \boldsymbol{K}_j, \quad j = 1, \dots, K,
    \end{aligned}$$
    找到其最优解 $\boldsymbol{z}^*$。如果 $(\boldsymbol{a}_i + A_i \boldsymbol{z}^*)^\top \bar{\boldsymbol{x}} - \boldsymbol{b}_i^\top \boldsymbol{z}^* > b_i$，则 $\overline{Z}^i := \overline{Z}^i \cup \{\boldsymbol{z}^*\}$，否则，保持集合 $\overline{Z}^i$ 不变。
4.  如果在步骤 3 中没有向任何集合 $\overline{Z}^i$ 添加新场景，则算法停止并返回 $\bar{\boldsymbol{x}}$ 作为最优解。否则，转到步骤 2。

这种方法有许多优点。首先是其简单性：所需条件仅为 (i) 原始问题的表述，以及 (ii) 求解每个约束 $i$ 的悲观化子问题的能力。这种简单性是有代价的：在每次迭代中，步骤2中求解的问题规模会随着场景集合的增大而增加，并且在某个时刻，可能将无法求解。好消息是，即使这种情况发生，当前阶段获得的解 $\bar{x}$ 已经对集合 $\overline{Z}^i$ 中的所有场景具有鲁棒性，而且即使这些场景未能完全描述整个不确定性集合，当前解 $\bar{x}$ 通常也能提供某种程度合理的部分鲁棒性。

##### 8.4.2 约束的鲁棒对应形式

在上一节的迭代方法中，对于每个 $x$，我们需要显式地求解最坏情况的 $z$，此外，集合 $\overline{Z}$ 在每一步都会增加。人们可能会问：我们能否发明一种技巧，使得给定一个决策 $x$，正确的最坏情况 $z$ 能够“自动选择”？在本节中，我们将展示类似这样的方法确实是可行的。

目标是在不失去鲁棒性的前提下，消除量词“$\forall z \in Z$”。解决这个问题的主要思想是将每个带有 $\forall z \in Z$ 表达式的约束重新表述为等价的闭式约束集。

我们分别关注每个约束，因为 $x$ 需要满足*所有*约束，因此需要*分别满足每一个*。

我们首先用一个例子来说明我们的想法。

> **例 8.7** 考虑以下约束：
> $(2 + z_1)x_1 + (3 - z_1 + z_2)x_2 + (4 - z_2)x_3 \leq 4, \quad \forall z \in Z = \{(z_1, z_2) : |z_1| + |z_2| \leq 1\}$。
>
> 让我们推导左侧的最坏情况值：
> $$\sup_{z \in Z} \{(2 + z_1)x_1 + (3 - z_1 + z_2)x_2 + (4 - z_2)x_3\}$$
> $$= 2x_1 + 3x_2 + 4x_3 + \sup_{z \in Z} \{(x_1 - x_2)z_1 + (x_2 - x_3)z_2\}$$
> $$= 2x_1 + 3x_2 + 4x_3 + \max\{|x_1 - x_2|, |x_2 - x_3|\}.$$
>
> 由此，我们得到该约束的以下等价闭式形式：
> $$2x_1 + 3x_2 + 4x_3 + \max\{|x_1 - x_2|, |x_2 - x_3|\} \leq 4,$$
> 这又等价于以下线性不等式组：
> $$\begin{cases} 2x_1 + 3x_2 + 4x_3 + t \leq 4 \\ x_1 - x_2 \leq t \\ -x_1 + x_2 \leq t \\ x_2 - x_3 \leq t \\ -x_2 + x_3 \leq t. \end{cases}$$
>
> 原始的鲁棒约束已被转化为一组确定性的线性约束。为了将约束重新表述为等价的线性不等式组，我们必须添加一些额外的变量，这在鲁棒优化中是预料之中的。

我们现在将推导具有通用锥形不确定性集合的线性约束的鲁棒对应形式

$$Z = \{z \in \mathbb{R}^l : F_i z + f_i \in K_i\}.$$

我们将假设 $Z$ 的内部非空且 $Z$ 是一个有界集合。对于这样的不确定性集合，最大化约束左侧的悲观化问题是一个简单的锥问题：

$$\begin{aligned} \max_{z} \quad & a_i^\top x + (A_i^\top x - b_i)^\top z \quad &(8.10) \\ \text{s.t.} \quad & F_i z + f_i \in K_i. \quad &(8.11) \end{aligned}$$

我们将把 (8.10) 视为原问题（参见第2章和第6章），并看看我们能从其对偶问题中推断出什么，这可能有助于设计一个“自动选择最坏场景”的机制。(8.10) 的最优解存在且有界，因为我们假设 $Z$ 是一个紧集。根据锥对偶性（参见第6.3节），我们知道如果原问题可行，则强对偶性成立。由于原问题不仅可行而且有界，我们知道相应的对偶问题也是可行的，并且两个优化问题的最优值相等。

(8.10) 的对偶问题是

$$\begin{aligned} \min \quad & a_i^\top x + \sum_{i=1}^m \lambda_i^\top f_i \\ \text{s.t.} \quad & (A_i^\top x - b_i) + \sum_{i=1}^m F_i^\top \lambda_i = 0 \\ & \lambda_i \in K_i^*, \quad i = 1, \dots, m. \end{aligned}$$

换句话说，对于任何 $x$，如果我们有向量 $\lambda_i \in K_i^*$ 使得 $(A_i^\top x - b_i) + \sum_{i=1}^m F_i^\top \lambda_i = 0$，那么

$$a_i^\top x + \sum_{i=1}^m \lambda_i^\top f_i \ge \sup_{z \in Z} \left( (a_i + A_i z)^\top x - b_i^\top z \right).$$

因此，如果 $a_i^\top x + \sum_{i=1}^m \lambda_i^\top f_i \le b_i$，那么我们可以保证

$$\sup_{z \in Z} (a_i + A_i z)^\top x \le b_i + b_i^\top z.$$

于是我们得到等价关系

$$\begin{aligned} \sup_{z \in Z} (a_i + A_i z)^\top x &\le b_i + b_i^\top z \\ \Longleftrightarrow \quad \inf_{\lambda_i \in K_i^*, (A_i^\top x - b_i) + \sum_{i=1}^m F_i^\top \lambda_i = 0} \quad & a_i^\top x + \sum_{i=1}^m \lambda_i^\top f_i \le b_i. \end{aligned}$$

观察右侧的不等式，我们看到一个优化问题。唯一需要注意到的技巧是，如果我们有一组可行的 $\lambda_i \in K_i^*$ 使得目标函数值至多为 $b_i$，那么对于最优的 $\lambda_i \in K_i^*$ 这也必然成立。同时，$\lambda$ 不是由对手控制的变量——它是“我们自己的”变量，我们用它来构造对手行为的有效上界。因此，我们可以去掉下确界符号，并得出结论：我们的原始约束等价于以下系统：

$$\begin{cases} \boldsymbol{a}_i^\top \boldsymbol{x} + \sum_{i=1}^m \boldsymbol{\lambda}_i^\top \boldsymbol{f}_i \leq b_i \\ (\boldsymbol{A}_i^\top \boldsymbol{x} - \boldsymbol{b}_i) + \sum_{i=1}^m \boldsymbol{F}_i^\top \boldsymbol{\lambda}_i = 0 \\ \boldsymbol{\lambda}_i \in \boldsymbol{K}_i^*, \quad i = 1, \dots, m. \end{cases}$$

我们现在将看到这个通用公式如何根据不确定性集合的“形状”转化为不同的最终形式。如果不确定性集合 $Z$ 是多面体的，那么任何约束的鲁棒对应形式都可以通过考虑对手问题的标准线性规划对偶来获得。

**例 8.8（多面体和盒式不确定性集合）** 考虑约束

$$(\boldsymbol{a} + \boldsymbol{A}\boldsymbol{z})^\top \boldsymbol{x} \leq b, \quad \forall \boldsymbol{z} \in Z,$$

其中不确定性集合 $Z$ 是多面体的，例如 $Z = \{\boldsymbol{z} \in \mathbb{R}^l : \boldsymbol{D}\boldsymbol{z} \leq \boldsymbol{d}\}$。那么，以下逻辑等价关系成立：

$$(\boldsymbol{a} + \boldsymbol{A}\boldsymbol{z})^\top \boldsymbol{x} \leq b, \quad \forall \boldsymbol{z} \in Z = \{\boldsymbol{z} \in \mathbb{R}^l : \boldsymbol{D}\boldsymbol{z} \leq \boldsymbol{d}\}$$
$$\Longleftrightarrow \max_{\boldsymbol{z} \in \mathbb{R}^l : \boldsymbol{D}\boldsymbol{z} \leq \boldsymbol{d}} (\boldsymbol{a} + \boldsymbol{A}\boldsymbol{z})^\top \boldsymbol{x} \leq b.$$

考虑最终问题，这是一个以 $\boldsymbol{z}$ 为变量、$\boldsymbol{x}$ 为参数的标准线性规划问题，即

$$\boldsymbol{a}^\top \boldsymbol{x} + \max_{\boldsymbol{z}} \quad (\boldsymbol{A}^\top \boldsymbol{x})^\top \boldsymbol{z} \qquad \text{(SP)}$$
$$\text{s.t.} \quad \boldsymbol{D}\boldsymbol{z} \leq \boldsymbol{d}$$
$$\boldsymbol{z} \in \mathbb{R}^l.$$

对应的对偶子问题，其对偶变量为 $\boldsymbol{\lambda} \geq 0$，是

$$\min \quad \boldsymbol{d}^\top \boldsymbol{\lambda} \qquad \qquad \qquad \qquad \qquad \text{(DSP)}$$
$$\text{s.t.} \quad \boldsymbol{D}^\top \boldsymbol{\lambda} = \boldsymbol{A}^\top \boldsymbol{x}$$
$$\boldsymbol{\lambda} \geq 0.$$

根据强线性规划对偶性，子问题 (SP) 及其对偶 (DSP) 具有相同的最优值，因此，对于任何 $\boldsymbol{x}$，以下恒等式成立：

$$\boldsymbol{a}^\top \boldsymbol{x} + \min_{\boldsymbol{\lambda} \geq 0: \boldsymbol{D}^\top \boldsymbol{\lambda} = \boldsymbol{A}^\top \boldsymbol{x}} \boldsymbol{d}^\top \boldsymbol{\lambda} = \boldsymbol{a}^\top \boldsymbol{x} + \max_{\boldsymbol{z} \in \mathbb{R}^l: \boldsymbol{D}\boldsymbol{z} \leq \boldsymbol{d}} (\boldsymbol{A}^\top \boldsymbol{x})^\top \boldsymbol{z} \leq b.$$

请注意，存在满足 $\boldsymbol{D}^\top \boldsymbol{\lambda} = \boldsymbol{A}^\top \boldsymbol{x}$ 且 $\boldsymbol{d}^\top \boldsymbol{\lambda} \leq b$ 的 $\boldsymbol{\lambda}$ 是上述约束对 $\boldsymbol{x}$ 成立的充分条件。因此，我们可以得出结论，原始约束等价于以下约束集

### 8 鲁棒优化

$$
\begin{cases}
\boldsymbol{a}^{\top} \boldsymbol{x} + \boldsymbol{d}^{\top} \boldsymbol{\lambda} \leq b \\
D^{\top} \boldsymbol{\lambda} = A^{\top} \boldsymbol{x} \\
\boldsymbol{\lambda} \geq 0.
\end{cases}
$$
(8.12)

箱式不确定性集是多面体不确定性集的一种特例，其中每个不确定参数 $z_j$ 可以在给定区间 $[l_j, u_j]$ 内变化，即

$$
Z_{\text{box}} = \prod_{j=1}^{l} [l_j, u_j] \subset \mathbb{R}^l
$$
是有限区间的笛卡尔积。箱式不确定性集 $Z_{\text{box}}$ 可以等价地重写为 $Z_{\text{box}} = \{\boldsymbol{z} \in \mathbb{R}^n : D\boldsymbol{z} \leq \boldsymbol{d}\}$，其中
$$
D = \begin{pmatrix} I \\ -I \end{pmatrix} \quad \text{and} \quad \boldsymbol{d} = \begin{pmatrix} \boldsymbol{u} \\ -\boldsymbol{l} \end{pmatrix}.
$$

对于每个 $\boldsymbol{z} \in Z_{\text{box}}$，约束 $(\boldsymbol{a} + A\boldsymbol{z})^{\top} \boldsymbol{x} \leq b$ 的可处理鲁棒对等形式可以从上述更一般的情况中获得，如下所示：

$$
\begin{cases}
\boldsymbol{a}^{\top} \boldsymbol{x} + \boldsymbol{u}^{\top} \boldsymbol{\nu} - \boldsymbol{l}^{\top} \boldsymbol{\mu} \leq b \\
\boldsymbol{\nu} - \boldsymbol{\mu} = A^{\top} \boldsymbol{x} \\
\boldsymbol{\nu}, \boldsymbol{\mu} \geq 0,
\end{cases}
$$
其中 $\boldsymbol{\nu}, \boldsymbol{\mu} \in \mathbb{R}^l$ 源自拉格朗日对偶子问题的（对偶）变量，它们分别对应于上界（$\boldsymbol{u}$ 向量）和下界（$\boldsymbol{l}$ 向量）。

由于约束的最终形式“存储”了关于不确定性集形状的信息，因此在以下示例中，一个鲁棒线性规划约束在椭球不确定性集下转化为二阶锥规划约束，这并不令人意外。

**示例 8.9（椭球不确定性集）** 考虑一个形式为 $(\boldsymbol{a} + A\boldsymbol{z})^{\top} \boldsymbol{x} \leq b$ 的单个鲁棒约束，其中不确定性集是椭球
$$
Z = \{\boldsymbol{z} \in \mathbb{R}^l : \|P\boldsymbol{z}\|_2 \leq r\} = \left\{ \boldsymbol{z} \in \mathbb{R}^l : \begin{bmatrix} P \\ \boldsymbol{0}^{\top} \end{bmatrix} \boldsymbol{z} + \begin{bmatrix} \boldsymbol{0} \\ r \end{bmatrix} \in \boldsymbol{K}_{\text{SOCO}}^{l+1} \right\},
$$
其中 $P$ 是一个正定的 $l \times l$ 矩阵，$r > 0$ 是一个正标量。根据我们的一般方法，可以通过取一个对偶向量 $\boldsymbol{\lambda} = (\boldsymbol{\kappa}, \eta) \in \boldsymbol{K}_{\text{SOCO}}^{l+1}$（其中 $\boldsymbol{\kappa} \in \mathbb{R}^l$，$\eta \in \mathbb{R}$）并写出以下系统来推导鲁棒对等形式：

$$
\begin{cases}
\boldsymbol{a}^{\top} \boldsymbol{x} + \begin{bmatrix} \boldsymbol{0} \\ r \end{bmatrix}^{\top} \boldsymbol{\lambda} \leq b \\
(A^{\top} \boldsymbol{x} - \boldsymbol{b}) + \begin{bmatrix} P \\ \boldsymbol{0}^{\top} \end{bmatrix}^{\top} \boldsymbol{\lambda} = 0 \\
\boldsymbol{\lambda} = (\boldsymbol{\kappa}, \eta) \in \boldsymbol{K}_{\text{SOCO}}^{l+1},
\end{cases}
$$
这可以进一步简化为
$$
\begin{cases}
\boldsymbol{a}^\top \boldsymbol{x} + r\eta \leq b \\
(\boldsymbol{A}^\top \boldsymbol{x} - \boldsymbol{b}) + \boldsymbol{P}^\top \boldsymbol{\kappa} = 0 \\
\boldsymbol{\lambda} = (\boldsymbol{\kappa}, \eta) \in \boldsymbol{K}_{\text{SOCO}}^{l+1}.
\end{cases}
$$
由于矩阵 $\boldsymbol{P}$ 是正定的，因此它也是可逆的，我们可以将不等式转换为 $\boldsymbol{\kappa}$ 的公式：$\boldsymbol{\kappa} = -\boldsymbol{P}^{-1}(\boldsymbol{A}^\top \boldsymbol{x} - \boldsymbol{b})$。接下来，我们可以观察到 $\eta$ 仅出现在第一个不等式中，因此我们可以假设它取该表达式可能的最小值。从约束 $(\boldsymbol{\kappa}, \eta) \in \boldsymbol{K}_{\text{SOCO}}^{l+1}$ 我们有 $\eta \geq \|\boldsymbol{P}^{-1}(\boldsymbol{A}^\top \boldsymbol{x} - \boldsymbol{b})\|_2$。除了这个约束外，没有其他对 $\eta$ 的约束，并且让它取尽可能小的值是合理的，因此我们可以假设 $\eta = \|\boldsymbol{P}^{-1}(\boldsymbol{A}^\top \boldsymbol{x} - \boldsymbol{b})\|_2$。这将我们的不等式系统简化为单个不等式：
$$
\boldsymbol{a}^\top \boldsymbol{x} + r \|\boldsymbol{P}^{-1}(\boldsymbol{A}^\top \boldsymbol{x} - \boldsymbol{b})\|_2 \leq b.
$$
通过用不同的变量 $\boldsymbol{u} = \boldsymbol{P}\boldsymbol{z}$（等价地 $\boldsymbol{z} = \boldsymbol{P}^{-1}\boldsymbol{u}$）重写原始约束和不确定性集公式，也可以用简单得多的方式获得相同的结果：
$$
\boldsymbol{a}^\top \boldsymbol{x} + \left(\boldsymbol{P}^{-1}(\boldsymbol{A}^\top \boldsymbol{x} - \boldsymbol{b})\right)^\top \boldsymbol{u} \leq b, \quad \forall \boldsymbol{u} \in \mathbb{R}^l : \|\boldsymbol{u}\|_2 \leq r.
$$
柯西不等式告诉我们，表达式 $\boldsymbol{y}^\top \boldsymbol{u}$ 在 $\|\boldsymbol{u}\|_2 \leq r$ 上的最大值在 $\boldsymbol{u} = r\boldsymbol{y}/\|\boldsymbol{y}\|_2$ 时达到，即当两个向量 $\boldsymbol{u}$ 和 $\boldsymbol{y}$ 指向同一方向时。这立即给出了左侧的最坏情况值，即 $\boldsymbol{a}^\top \boldsymbol{x} + r\|\boldsymbol{P}^{-1}(\boldsymbol{A}^\top \boldsymbol{x} - \boldsymbol{b})\|_2$。

尽管原始约束是线性的，但鲁棒约束变成了二阶锥规划约束。这通常是因为鲁棒约束隐式地包含了非线性不确定性集的描述。

表 8.1 概述了在某些简化之后，几种不确定性集的鲁棒对等形式——大多数结果可以通过考虑对手问题的标准线性规划对偶来推导。

以上整个讨论适用于单个约束，这意味着我们需要为每个约束设置另一组对偶向量 $\boldsymbol{\lambda}_i$。将所有约束的鲁棒对等形式加上目标函数相加，我们可以将问题 (8.5) 表述为以下等价形式：

$$
\begin{aligned}
\min \quad & \boldsymbol{c}^\top \boldsymbol{x} \\
\text{s.t.} \quad & \boldsymbol{a}_i^\top \boldsymbol{x} + \sum_{j=1}^K \boldsymbol{\lambda}_{i,j}^\top \boldsymbol{f}_i \leq b_i, \quad & i = 1, \dots, m \\
& \boldsymbol{A}_i^\top \boldsymbol{x} + \sum_{j=1}^K \boldsymbol{F}_i^\top \boldsymbol{\lambda}_i = 0, \quad & i = 1, \dots, m \\
& \boldsymbol{\lambda}_{i,j} \in \boldsymbol{K}_{i,j}^*, \quad & i = 1, \dots, m \\
& \boldsymbol{x} \in \mathbb{R}^n.
\end{aligned}
$$

表 8.1 几种不确定性集 $Z$ 下约束 $(a + Az)^T x \leq b, \forall z \in Z$ 的鲁棒对等形式。

| 不确定性集 $Z$ | 鲁棒对等形式 | 可处理性 |
| :--- | :--- | :--- |
| 对称箱式 $\|z\|_{\infty} \leq d_{\max}$ | $a^T x + d_{\max} \|A^T x\|_1 \leq b$ | 线性规划 |
| 一般箱式 $l_j \leq z_j \leq u_j$ | $\begin{cases} a^T x + u^T \nu - l^T \mu \leq b, \\ \nu - \mu = A^T x, \\ \nu, \mu \geq 0, \end{cases}$ | 线性规划 |
| 多面体 $Dz \leq d$ | $\begin{cases} a^T x + d^T \lambda \leq b \\ D^T \lambda = A^T x \\ \lambda \geq 0 \end{cases}$ | 线性规划 |
| 预算式 $\|z\|_{\infty} \leq 1, \|z\|_1 \leq \Gamma$ | $\begin{cases} a^T x + \|(A^T x) - \alpha + \beta\|_1 + \lambda \Gamma \leq b \\ \alpha + \beta \leq \lambda \\ \alpha, \beta, \lambda \geq 0 \end{cases}$ | 线性规划 |
| 椭球式 $\|Pz\|_2 \leq r$ | $a^T x + r\|P^{-1} A^T x\|_2 \leq b$ | 二阶锥规划 |

#### 8.5 一个完整示例：鲁棒微芯片生产规划

现在假设存在不确定性影响 BIM 的微芯片生产。具体来说，公司注意到生产两种微芯片所需的铜量并非*恰好*是 4 克和 2 克，而是由于影响生产过程的某些外部因素而变化。这种不确定性如何影响最优生产计划？

*箱式不确定性*

假设我们获得了 $n = 2000$ 对逻辑芯片和内存芯片生产的观测铜消耗量。如图 8.4 所示，这些量分别围绕原始值 4 克和 2 克变化。一个非常简单且有些天真的不确定性集可以是包含所有提供数据的最小箱体。

使用提供的数据，我们可以计算包含下界和上界的向量，分别为 $l$ 和 $u$。使用由它们定义的箱式不确定性集，我们可以考虑其优化模型的以下鲁棒变体：

$$
\begin{aligned}
\max \quad & 12x_1 + 9x_2 \\
\text{s.t.} \quad & x_1 \leq 1000 \\
& x_2 \leq 1500 \\
& x_1 + x_2 \leq 1750 \\
& z_1 x_1 + z_2 x_2 \leq 4800, \quad \forall l \leq z \leq u \\
& x_1, x_2 \geq 0.
\end{aligned}
$$
利用线性规划对偶性，我们可以处理受不确定性影响的约束，即
$$
z_1 x_1 + z_2 x_2 \leq 4800, \quad \forall l \leq z \leq u
$$

## 8.5 一个完整示例

![](img/348dec8ddc487993d0c40a0ca5a9ab74_250_0.png)

**图 8.4** 定义的盒式不确定性集合，包含了数据集中提供的所有铜消耗量组合。

并推导出以下等价约束集：

$$\begin{cases} u^\top y - l^\top w \leq 4800 \\ y - w = x \\ y, w \geq 0, \end{cases}$$

这将使我们能够获得一个可求解的鲁棒化线性规划问题。

```python
def BIMWithBoxUncertainty(lower, upper, domain=pyo.NonNegativeReals):
    m = pyo.ConcreteModel("BIM with Box Uncertainty")

    m.chips = pyo.Set(initialize=chips)
    m.x = pyo.Var(m.chips, within=domain)

    m.profit = pyo.Objective(
        expr=sum([profits[c] * m.x[c] for c in m.chips]), sense=pyo.maximize
    )

    m.silicon = pyo.Constraint(expr=m.x["logic"] <= 1000)
    m.germanium = pyo.Constraint(expr=m.x["memory"] <= 1500)
    m.plastic = pyo.Constraint(expr=sum([m.x[c] for c in m.chips]) <= 1750)

    m.y = pyo.Var(m.chips, domain=pyo.NonNegativeReals)
    m.w = pyo.Var(m.chips, domain=pyo.NonNegativeReals)

    m.robustcopper = pyo.Constraint(
        expr=sum([upper[c] * m.y[c] - lower[c] * m.w[c] for c in m.chips]) <= 4800
    )

    @m.Constraint(m.chips)
    def PerVariable(m, c):
        return m.x[c] == m.y[c] - m.w[c]

    return m

# continuous variables
m = BIMWithBoxUncertainty(lower, upper)
SOLVER.solve(m)

# integer variables
m = BIMWithBoxUncertainty(lower, upper, domain=pyo.NonNegativeIntegers)
SOLVER.solve(m)
```

最优解为 $x = (612.4, 1137.6)$，利润为 17,587.20；而如果我们施加整数约束，则得到 $x = (612, 1138)$，利润为 17,586。

## 预算不确定性集合

现在假设每个不确定系数 $z_j$ 可以偏离名义值 $\bar{z}_j$ 最多 $\pm\delta$，但实际偏离的系数不超过 $\Gamma$ 个，因此

$$\begin{aligned}
\max \quad & 12x_1 + 9x_2 \\
\text{s.t.} \quad & x_1 \leq 1000 \\
& x_2 \leq 1500 \\
& x_1 + x_2 \leq 1750 \\
& z_1x_1 + z_2x_2 \leq 4800, \quad \forall y \in \mathbb{R}^2 : z_j = \bar{z}_j + \delta y_j, \|y\|_\infty \leq 1, \|y\|_1 \leq \Gamma \\
& x_1, x_2 \geq 0,
\end{aligned}$$

其中 $(\bar{z}_1, \bar{z}_2) = (4, 2)$。利用拉格朗日对偶性，我们可以推导出鲁棒化的等价线性规划问题：

$$\begin{aligned}
\max \quad & 12x_1 + 9x_2 \\
\text{s.t.} \quad & x_1 \leq 1000 \\
& x_2 \leq 1500 \\
& x_1 + x_2 \leq 1750 \\
& \bar{z}_1x_1 + \bar{z}_2x_2 + \lambda\Gamma + t_1 + t_2 \leq 4800 \\
& -\delta x_1 + \lambda + t_1 \geq 0 \\
& -\delta x_2 + \lambda + t_2 \geq 0 \\
& \delta x_1 + \lambda + t_1 \geq 0 \\
& \delta x_2 + \lambda + t_2 \geq 0 \\
& x_1, x_2, \lambda, t_1, t_2 \geq 0.
\end{aligned}$$

该鲁棒问题的 Pyomo 实现如下：

```python
def BIMWithBudgetUncertainty(delta, gamma, domain=pyo.NonNegativeReals):
    m = pyo.ConcreteModel("BIM with Budget Uncertainty")

    m.chips = pyo.Set(initialize=chips)
    m.x = pyo.Var(m.chips, domain=domain)

    m.profit = pyo.Objective(
        expr=sum([profits[c] * m.x[c] for c in m.chips]), sense=pyo.maximize
    )

    m.silicon = pyo.Constraint(expr=m.x["logic"] <= 1000)
    m.germanium = pyo.Constraint(expr=m.x["memory"] <= 1500)
    m.plastic = pyo.Constraint(expr=sum([m.x[c] for c in m.chips]) <= 1750)

    m.t = pyo.Var(m.chips, domain=pyo.NonNegativeReals)
    m.lam = pyo.Var(domain=pyo.NonNegativeReals)

    m.robustcopper = pyo.Constraint(
        expr=sum([copper[c] * m.x[c] for c in m.chips])
        + gamma * m.lam
        + sum(m.t[c] for c in m.chips)
        <= 4800
    )

    @m.Constraint(m.chips)
    def up_rule(m, c):
        return m.t[c] >= delta * m.x[c] - m.lam

    @m.Constraint(m.chips)
    def down_rule(m, c):
        return m.t[c] >= -delta * m.x[c] - m.lam

    return m

m = BIMWithBudgetUncertainty(0.01, 2, domain=pyo.NonNegativeIntegers)
SOLVER.solve(m)
```

当 $\delta = 0.01$ 且 $\Gamma = 2$ 时，我们得到的最优整数解为 $x = (641, 1109)$，利润为 17,673。

## 预算不确定性集合的对抗性方法

除了采用鲁棒对偶方法，我们也可以使用对抗性方法。该方法首先针对数据的名义值求解问题，然后迭代地搜索使当前解违反铜约束的场景，并重新求解问题以考虑该场景。
为此，我们需要 (i) 稍微修改问题建模函数以允许参数 $z$ 有多个场景，以及 (ii) 一个函数，该函数针对给定解，在参数 $\Gamma$ 和 $\delta$ 限制下找到不确定性的最坏可能实现。

函数 (ii) 的作用是针对给定解 $(\bar{x}_1, \bar{x}_2)$ 求解以下最大化问题：

$$\max (\bar{z}_1 + \delta y_1)\bar{x}_1 + (\bar{z}_2 + \delta y_2)\bar{x}_2 - 4800$$
$$\text{s.t. } |y_1| + |y_2| \le \Gamma$$
$$-1 \le y_i \le 1, \quad i = 1,2.$$

我们将上述两个函数封装到一个对抗性方法的循环中。该循环从无扰动假设开始，逐步生成违反约束的场景，并重新优化，直到最大约束违反量低于可容忍的阈值。完整的 Pyomo 代码如下。

```python
def BIMWithSetOfScenarios(
    delta, Z=[{"logic": 0, "memory": 0}], domain=pyo.NonNegativeReals
):
    chips = ["logic", "memory"]
    profits = {"logic": 12, "memory": 9}
    copper = {"logic": 4, "memory": 2}

    m = pyo.ConcreteModel("BIM basic problem")

    m.chips = pyo.Set(initialize=chips)
    m.scenarios = pyo.Set(initialize=range(len(Z)))
    m.x = pyo.Var(m.chips, within=pyo.NonNegativeReals)

    m.profit = pyo.Objective(
        expr=pyo.quicksum([profits[c] * m.x[c] for c in m.chips]),
        sense=pyo.maximize,
    )

    m.silicon = pyo.Constraint(expr=m.x["logic"] <= 1000)
    m.germanium = pyo.Constraint(expr=m.x["memory"] <= 1500)
    m.plastic = pyo.Constraint(expr=pyo.quicksum([m.x[c] for c in m.chips]) <= 1750)

    @m.Constraint(m.scenarios)
    def balance(m, i):
        z = Z[i]
        return pyo.quicksum(copper[c] * m.x[c] * (1 + z[c]) for c in m.chips) <= 4800

    return m

def BIMPessimization(x, delta, gamma):
    chips = ["logic", "memory"]
    copper = {"logic": 4, "memory": 2}

    m = pyo.ConcreteModel("BIM pessimization problem")
    m.chips = pyo.Set(initialize=chips)
    m.z = pyo.Var(m.chips, within=pyo.Reals)
    m.u = pyo.Var(m.chips, within=pyo.NonNegativeReals)

    @m.Constraint(m.chips)
    def absolute_value_1(m, i):
        return m.z[i] <= m.u[i]

    @m.Constraint(m.chips)
    def absolute_value_2(m, i):
        return -m.z[i] <= m.u[i]

    @m.Constraint(m.chips)
    def absolute_value_less_than_one(m, i):
        return m.u[i] <= 1.0

    m.budget_constraint = pyo.Constraint(
        expr=pyo.quicksum([m.u[i] for i in m.chips]) <= gamma
    )
    m.violation = pyo.Objective(
        expr=-4800
        + pyo.quicksum([copper[c] * x[c] * (1 + delta * m.z[c]) for c in m.chips]),
        sense=pyo.maximize,
    )

    return m
```

```python
# Parameters
adversarial_converged = False
stopping_precision = 0.1
max_iterations = 5
adversarial_iterations = 0
delta = 0.2
gamma = 1.5
chips = ["logic", "memory"]

# Initialize the null scenario - no perturbation
Z = [{"logic": 0, "memory": 0}]

while (not adversarial_converged) and (adversarial_iterations < max_iterations):
    # Building and solving the master problem
    model = BIMWithSetOfScenarios(delta, Z, domain=pyo.NonNegativeIntegers)
    SOLVER.solve(model)

    # Saving the current solution
    x = {i: model.x[i]() for i in model.chips}

    print(f"\nIteration #{adversarial_iterations}")
    print("Current solution: ")
    for c in chips:
        print(f"x['{c}']= {x[c]:.2f}")

    # Pessimization
    m = BIMPessimization(x, delta, gamma)
    SOLVER.solve(m)

    worst_z = {i: m.z[i]() for i in chips}
    constraint_violation = m.violation()

    # If pessimization yields no violation, stop the procedure,
    # otherwise add a scenario and repeat
    if constraint_violation < stopping_precision:
        print("No violation found. Stopping the procedure.")
        adversarial_converged = True
    else:
        print(
            f"Violation found: z['logic'] = {worst_z['logic']}",
            f"z['memory'] = {worst_z['memory']}",
            f"constraint violation: {constraint_violation:6.2f}"
        )
        Z.append(worst_z)

    adversarial_iterations += 1
```

如表 8.2 所示，只需在基线场景上增加两个场景即可得到本质上是鲁棒的解！因此，在许多情况下，对抗性方法非常可行。事实上，由于两个不确定参数的预算不确定性集合最多有八个顶点，我们可以保证永远不会超过八次迭代就能达到完全鲁棒的解（约束违反量恰好为 0）。
然而，如果不确定性集合不是多面体，而是例如具有无限多个极点的椭球（球），则情况并非如此——预计在一定次数的迭代后，总会存在一些微小的约束违反。

## 球形不确定性集合

现在让我们对铜消耗相关的不确定性做出另一个不同的假设。更具体地说，我们假设两个不确定系数 $z_1$ 和 $z_2$ 可以在以点 $(\bar{z}_1, \bar{z}_2) = (4,2)$ 为中心、半径为 $r$ 的二维球内变化。一个直接的重新表述得到等价约束：
$$\bar{z}_1 x_1 + \bar{z}_2 x_2 + r \|x\|_2 \leq 4800.$$

表 8.2 迭代总结。

| 迭代次数 | 当前解 | 发现的违反 | 约束违反量 |
| :--- | :--- | :--- | :--- |
| 0 | $x_1 = 650.00, x_2 = 1100.00$ | $z_1 = 1.0, z_2 = 0.5$ | 740.00 |
| 1 | $x_1 = 37.50, x_2 = 1500.00$ | – | 无违反 |

通过定义辅助变量 $y = 4800 - \bar{z}_1 x_1 - \bar{z}_2 x_2 \ge 0$ 和 $w = rx \ge 0$，我们可以将问题重写为：

$$\|w\|_2^2 \le y^2.$$

由此产生的优化问题是非线性的，但专用的求解器可以利用其锥形结构来高效求解。具体来说，商业求解器 `cplex`、`gurobi` 和 `xpress` 支持凸二次不等式，我们可以利用这一点在 `pyomo.environ` 中对此变体进行建模，如下所示：

```python
def BIMWithBallUncertaintyAsSquaredSecondOrderCone(r,
    domain=pyo.NonNegativeReals):
    m = pyo.ConcreteModel("BIM with Ball Uncertainty as SOC")

    m.chips = pyo.Set(initialize=chips)
    m.x = pyo.Var(m.chips, within=domain)

    # the nonnegativity of this variable is essential!
    m.y = pyo.Var(within=pyo.NonNegativeReals)

    m.profit = pyo.Objective(
        expr=sum([profits[c] * m.x[c] for c in m.chips]), sense=pyo.maximize
    )

    m.silicon = pyo.Constraint(expr=m.x["logic"] <= 1000)
    m.germanium = pyo.Constraint(expr=m.x["memory"] <= 1500)
    m.plastic = pyo.Constraint(expr=sum([m.x[c] for c in m.chips]) <= 1750)
    m.copper = pyo.Constraint(
        expr=m.y == 4800 - sum(copper[c] * m.x[c] for c in m.chips)
    )
    m.robust = pyo.Constraint(expr=sum((r * m.x[c]) ** 2 for c in m.chips) <=
        m.y**2)

    return m

m = BIMWithBallUncertaintyAsSquaredSecondOrderCone(r,
    domain=pyo.NonNegativeIntegers)
pyo.SolverFactory("gurobi_direct").solve(m)
```

这个 Pyomo 实现使用 `gurobi` 求解了对应于 $r = 0.05$ 的实例，得到最优解 $x = (617, 1133)$，利润为 17,601。你可以尝试实现椭球不确定性情况下的对抗方法，看看需要多少次迭代才能收敛到最优解。

## 练习

**练习 8.1** 考虑定义在图 $G = (V, E)$ 上的最短路径问题，其目标是从节点 $s$ 遍历到节点 $t$，每条边都有权重 $w_{ij}$。假设每条边的长度可以通过机制 $(1 + z_{ij})w_{ij}$ 进行扰动，其中对于所有 $(i,j) \in E$，有 $0 \le z_{ij} \le 1$，并且所有扰动的总和不能大于 $\Gamma \ge 1$。你的目标是确定通过该图的最坏情况下的最短路径。将此问题表述为一个混合整数线性优化问题。是否可以通过放宽变量的整数约束仍然得到整数最优解？

**练习 8.2** 为以下鲁棒对应问题推导一个线性优化重构：

$$(4 + a_1)x_1 + (5 - a_2)x_2 + a_3x_3 \le 5, \quad \forall (a_1, a_2, a_3): -1 \le a_1, a_2, a_3 \le 1.$$

**练习 8.3** 为以下鲁棒对应问题推导一个二阶锥重构：

$$(4 + a_1)x_1 + (5 - a_2)x_2 + a_3x_3 \le 5, \quad \forall (a_1, a_2, a_3): \|\mathbf{a}\|_2 \le 1.$$

**练习 8.4** 考虑一个具有 $n$ 维变量 $\mathbf{x}$ 和 $M$ 个形如

$$\hat{\mathbf{a}}_k^\top \mathbf{x} \le b_k, \quad k = 1, \dots, M$$

的线性不等式的优化问题。假设对于最优解 $\mathbf{x}^*$，有 $m$ 个紧约束，即存在 $0 < m \le M$ 个约束使得等式 $\hat{\mathbf{a}}_k^\top \mathbf{x}^* = b_k$ 成立。考虑系数不完全已知的情况，更具体地说，它们等于

$$a_{ik} = \hat{a}_{ik} + z_k, \quad \forall i = 1, \dots, n$$

其中 $\{z_k\}_{k=1,\dots,M}$ 是在区间 $[-1,1]$ 上独立同分布的一维均匀随机变量。注意，相同的随机量被添加到向量 $\hat{\mathbf{a}}$ 的每个分量中；换句话说，用向量形式表示，我们有 $\mathbf{a}_k = \hat{\mathbf{a}}_k + z_k \mathbf{1}$。对于所有 $m$ 个紧约束，仍然满足 $\mathbf{a}_k^\top \mathbf{x}^* \le b_k$ 的概率是多少？

**练习 8.5** 将以下鲁棒约束重写为二阶锥约束：

$$z_1x_1 + z_2x_2 \le 4 \quad \forall \mathbf{z} \in Z = \{\mathbf{z} \in \mathbb{R}^2 : \sqrt{(z_1 - 1)^2 + (z_2 - 2)^2} \le 6\}.$$

**练习 8.6** 考虑鲁棒约束：$-z_1 \log(x_1) + z_2x_2 \le 2, \quad \forall \mathbf{z} \in Z = \{\mathbf{z} \in \mathbb{R}^2 : \mathbf{z} \ge 0, z_1 + z_2 \le 1\}$。

(a) 使用对偶性，将鲁棒约束重写为有限个约束的集合。
(b) 在求解 (a) 时，你在哪里使用了强对偶性？为什么它成立？

**练习 8.7** 在（重新）表述鲁棒约束时，你必须小心确保约束确实是等价的，本练习说明了可能出错的情况。考虑约束

$$|x_1 - z| + |x_2 - z| \le 2, \quad \forall z \in Z = \{z \in \mathbb{R} : |z| \le 1\}. \tag{8.14}$$

使用处理绝对值的标准技巧，我们设 $y_i = |x_i - z| = \max\{x_i - z, z - x_i\}$，其中 $i = 1,2$。那么 (8.14) 可以重写为

$$y_1 + y_2 \le 2$$
$$y_1 \ge x_1 - z \quad \forall z : |z| \le 1$$
$$y_1 \ge z - x_1 \quad \forall z : |z| \le 1$$
$$y_2 \ge x_2 - z \quad \forall z : |z| \le 1$$
$$y_2 \ge z - x_2 \quad \forall z : |z| \le 1.$$
(8.15)

(a) 通过给出一个对 (8.14) 可行但对 (8.15) 不可行的 $x$ 值，证明 (8.14) 中的鲁棒约束与 (8.15) 中的鲁棒约束集不等价。
(b) 在 (8.15) 的约束集中，原始约束 (8.14) 被 $y$ 变量分成了两部分。给出 (8.14) 的一个正确的线性重构，其中你*不*拆分约束。你不需要推导鲁棒对应，也就是说，一旦你得到了带有 $\forall z : |z| \le 1$ 的线性约束就可以停止。*提示：* 你需要四个约束。

**练习 8.8** 考虑背包问题：

$$\max \sum_{i=1}^n p_i x_i$$
$$\text{s.t.} \sum_{i=1}^n z_i x_i \le V$$
$$0 \le x_i \le 1, \quad \forall i = 1, \dots, n,$$

其中容量约束中出现的权重参数 $z = (z_1, \dots, z_n)$ 是不确定的，并在特定的不确定性集 $Z \subset \mathbb{R}^n$ 中变化。

(a) 假设箱式不确定性，即 $Z_{\text{box}} = \prod_{i=1}^n [l_i, u_i]$，这意味着对于每个 $i = 1, \dots, n$，有 $l_i \le z_i \le u_i$。为容量约束 $\sum_{i=1}^n z_i x_i \le V$ 对于所有 $z \in Z_{\text{box}}$ 制定鲁棒对应。
(b) 假设预算不确定性集，即
$$Z_{\text{budget}} = \left\{ z \in \mathbb{R}^n : \bar{w}_j - \hat{w}_j \le z_j \le \bar{w}_j + \hat{w}_j, \forall j, \quad \sum_{j=1}^n \frac{|z_j - \bar{w}_j|}{\hat{w}_j} \le \Gamma \right\}.$$
为容量约束 $\sum_{i=1}^n z_i x_i \le V$ 对于所有 $z \in Z_{\text{budget}}$ 制定鲁棒对应。
(c) 假设球形不确定性，即 $Z = Z_{\text{ball}}(0, R)$，这意味着对于所有 $\|z\|_2 \le R$，有 $\sum_{i=1}^n z_i x_i \le V$。为容量约束制定鲁棒对应。
(d) 假设一个不同的球形不确定性集，即 $Z = Z_{\text{ball}}(c, R)$，这意味着对于所有 $\|z - c\|_2 \le R$，有 $\sum_{i=1}^n z_i x_i \le V$，其中 $c \in \mathbb{R}^n$ 是一个给定的常数向量。为容量约束制定鲁棒对应。
(e) 对于三种不确定性集（箱式、预算和球形）中的每一种，找出一个优点和一个缺点。

### 8 鲁棒优化

**练习 8.9** 你想在下次度假时带三个行李箱。你乘坐的航空公司不限制行李箱的数量，只要它们的总重量不超过 15 公斤。三个行李箱的重量分别为 $w_1 = 3$、$w_2 = 10$ 和 $w_3 = 15$ 公斤。此外，三个行李箱具有不同的“价值”（考虑到你放入每个箱子的不同物品），即 $p_1 = 1$、$p_2 = 2$ 和 $p_3 = 5$。

(a) 制定一个整数线性优化问题来解决这个问题。最优解是什么？
(b) 假设你使用的秤有 10% 的测量误差，这意味着实际重量可能比测量值高 10% 或低 10%。这个问题的鲁棒解是什么？
(c) 现在假设秤有 2 公斤的*绝对*误差。现在的鲁棒解是什么？

**练习 8.10** 假设需要将预算 $B$ 投资于 $n$ 项资产。每项资产的预期回报为 $\hat{p}_i$。然而，这些回报本质上是随机的，可以建模如下：资产 $i$ 的回报等于 $p_i = \hat{p}_i + z_i$，其中 $z \in \mathbb{R}^n$ 是满足约束 $\|z\|_2 \le R$ 的波动向量。

(a) 将此问题表述为一个鲁棒优化问题。
(b) 你认为哪种方法具有最高的预期总回报：基于*预期*回报决定投资的方法，还是从鲁棒优化获得的方法？在哪些现实情况下你会使用鲁棒优化方法，而在哪些其他情况下你会使用预期回报？

### 9 随机优化

#### 9.1 引言

在本章中，与第8章相比，我们假设数据或专家知识不仅能告诉我们问题参数可能取值的信息，还能提供这些取值的相对可能性，即概率分布。

关于 $z$ 的分布信息可以有多种不同的形式，例如：

- 1. 以数据点的形式获得原始数据——如果假设每个数据点出现的概率相等，这可以解释为一个离散概率分布；
- 2. 基于数据，估计出一个特定的概率分布，例如正态分布；
- 3. 使用预测工具来预测参数 $z$ 的值，但提供的是一个概率分布，而非点预测。

所有这些都为处理不确定性开辟了新的可能性，因为在这种设定下，我们可以关注不同于最坏情况值的不同量：例如，平均结果，或结果达到某个特定值的概率。

当一个人反复多次求解一个优化问题时（例如，每天一次或每15秒一次），这一点尤其有意义。在这种情况下，可以预期从长远来看，目标值会“平均化”，并且有足够的历史数据来推断底层的概率分布。因此，在优化阶段考虑这些信息是有意义的。

> **例 9.1（马科维茨投资组合优化 第3部分）** 再次考虑例5.10和例6.12中的投资组合优化问题。具体来说，假设有一笔初始资本 $C$ 需要投资于 $n$ 种可能资产中的一部分，每种资产都有一个未知的回报率 $r_i, i = 1, \dots, n$，或者投资于另一种具有保证回报率 $R$ 的无风险资产。令 $r$ 为收集未知回报率的随机向量。令 $x$ 为向量，其第 $i$ 个分量 $x_i$ 描述投资于资产 $i$ 的金额，$\tilde{x}$ 为投资于无风险资产的金额。我们希望权重 $x_i$ 为非负（我们不能卖空资产）并完全投入我们的资本，即 $\sum_{i=1}^n x_i + \tilde{x} = C$。

在这种随机设定下，*优化*投资组合的含义并不明确。如果我们知道预期回报率 $\mu = \mathbb{E}r$，最简单的答案是确定使*预期回报*最大化的投资组合：

$$
\max \mathbb{E}(R\tilde{x} + \boldsymbol{r}^\top \boldsymbol{x}) \\
\text{s.t.} \quad \sum_{i=1}^n x_i + \tilde{x} = C \\
\quad \tilde{x} \geq 0 \\
\quad \boldsymbol{x} \geq 0.
$$

在这种设定下，目标函数被重写为 $R\tilde{x} + \boldsymbol{\mu}^\top \boldsymbol{x}$，我们得到一个确定性的线性优化问题。

然而，最大化预期回报的投资组合也可能具有风险。因此，可以施加额外的约束来限制投资组合的风险水平。一种可能的方法是强制投资组合方差的上界为 $\gamma^2$，这正是(5.5)中的形式：

$$
\max \quad R\tilde{x} + \boldsymbol{\mu}^\top \boldsymbol{x} \\
\text{s.t.} \quad \text{Var}(\boldsymbol{r}^\top \boldsymbol{x}) \leq \gamma^2 \\
\quad \sum_{i=1}^n x_i + \tilde{x} = C \\
\quad \tilde{x} \geq 0 \\
\quad \boldsymbol{x} \geq 0.
$$

另一种方法是强制要求投资于风险资产的资本低于 $\alpha$ 的概率不超过一个固定概率 $\beta \in [0,1]$。相应的问题表述为：

$$
\max \quad R\tilde{x} + \boldsymbol{\mu}^\top \boldsymbol{x} \\
\text{s.t.} \quad \mathbb{P}(\boldsymbol{r}^\top \boldsymbol{x} < \alpha) \leq \beta \\
\quad \sum_{i=1}^n x_i + \tilde{x} = C \\
\quad \tilde{x} \geq 0 \\
\quad \boldsymbol{x} \geq 0.
$$

这个例子说明，根据偏好，有许多方法可以将 $z$ 的分布“压缩”成一个单一的值来进行约束或优化。用本章的术语来说，三种典型的方式是：

- 期望值；
- 概率；以及
- 其他“风险”的复合度量，例如方差。

这些不同的形式对不同类型的分布知识是“友好”的，因此，你总是需要自己选择最适合你应用的设定。我们将逐一介绍这些可能性，并指出所使用的关键技术。

#### 9.2 期望值

考虑随机性最基本的方法是考虑给定不确定量的平均值或期望值。对于约束条件，期望值并不那么受欢迎，因为针对平均结果的保护意味着较低的保护水平。因此，我们考虑期望值仅出现在目标函数中的问题，例如

$$\min_{x} \mathbb{E}f(x,z). \tag{9.1}$$

> **例 9.2（海鲜配送中心的库存优化 第1部分）** 每天，一个海鲜配送中心以单位成本 $c$ 购买 $x$ 吨金枪鱼。接下来，从零售商那里观察到一定的需求 $z$，鱼以每吨 $p > c$ 的单价出售给零售商。剩余的鱼必须储存在冷库中，单位持有成本为 $h$。海鲜配送中心不能出售超过其库存的鱼，因此最多出售 $\min\{z,x\}$ 吨，可能剩余 $\max\{0,x-z\}$ 吨。因此，净利润为 $p\min\{z,x\} - cx - h(x-z)^+$。假设可以获得金枪鱼需求 $z$ 的概率分布 $\mathbb{P}$ 的合理估计，如果我们想最大化长期净利润，那么可以制定以下优化问题：

$$
\max \mathbb{E}\left[p\min\{z,x\} - cx - h(x-z)^+\right] \\
\text{s.t.} \quad x \geq 0.
$$

注意，在这个简单问题的设定中，决策变量 $x$ 的可行集不受不确定性的影响，因为无论需求 $z$ 如何，我们都有 $x \geq 0$。

这是所谓的**报童问题**的一个实例，它是许多与库存和销售管理相关的优化问题的基石。

我们现在将考虑两种解决这些问题的基本方法：在9.2.1节中，我们研究 $\mathbb{E}f(x,z)$ 可以显式地重写为 $x$ 的函数的情况。之后，在9.2.2节中，我们将研究无法做到这一点，但期望值仍然可以使用数据进行近似的情况。

##### 9.2.1 易于计算的期望值

有时可以显式计算出现在(9.1)目标函数中的期望值。虽然这种情况很少见，但它是一个重要的情况，因为它有效地将随机问题转化为确定性问题。考虑以下例子。

> **例 9.3（二次函数与正态分布）** 假设 $z$ 服从多元正态分布 $z \sim \mathcal{N}(\mu, \Sigma)$，并且 $f(x,z)$ 是一个形式如下的二次函数

$$f(x,z) = \left((a+Az)^\top x\right)^\top \left((a+Az)^\top x\right) + x^\top Cz.$$

那么，期望值 $\mathbb{E}f(\boldsymbol{x},\boldsymbol{z})$ 可以显式地重写为

$$
\mathbb{E}\left[((\boldsymbol{a}+A\boldsymbol{z})^{\top}\boldsymbol{x})\left((\boldsymbol{a}+A\boldsymbol{z})^{\top}\boldsymbol{x}\right)+\boldsymbol{x}^{\top}C\boldsymbol{z}\right] \\
=\boldsymbol{x}^{\top}\left((\boldsymbol{a}+A\boldsymbol{\mu})(\boldsymbol{a}+A\boldsymbol{\mu})^{\top}+\boldsymbol{\Sigma}\right)\boldsymbol{x}+\boldsymbol{x}^{\top}C\boldsymbol{\mu},
$$

这是 $\boldsymbol{x}$ 的一个凸二次函数。这并不奇怪，因为 $f(\boldsymbol{x},\boldsymbol{z})$ 对 $\boldsymbol{x}$ 是凸的，而取期望值保持了凸性。$\square$

类似地，可以为其他一些（简单的）分布和足够简单的函数 $f(\boldsymbol{x},\boldsymbol{z})$ 推导出显式的期望值。即使没有闭式表达式，只要能够计算并将 $\mathbb{E}f(\boldsymbol{x},\boldsymbol{z})$ 的值和梯度（可能还有海森矩阵）传递给求解器，这类问题就可以有效地解决。

**例 9.4（最大化快闪店的利润）** 有一个机会经营一家快闪店，为在著名地点举办的每个活动销售一件独特的纪念品。这些物品从供应商处购买的成本为每件12美元，售价为40美元。未售出的物品可以退还给供应商，价值仅为2美元（见表9.1）。

表9.1 快闪店问题的财务数据。

| 参数 | 符号 | 值 |
| :--- | :---: | :---: |
| 销售价格 | $r$ | $40$ |
| 单位成本 | $c$ | $12$ |
| 残值 | $w$ | $2$ |

然而，这些物品的需求只有在天气好的时候才会很高。历史数据表明有三种典型场景，详见表9.2。

表9.2 快闪店问题中的天气和需求场景。

| 场景 ($s$) | 概率 ($p_s$) | 需求 ($d_s$) |
| :--- | :---: | :---: |
| 晴朗天空 | 0.1 | 650 |
| 好天气 | 0.6 | 400 |
| 坏天气 | 0.3 | 200 |

问题是要确定为快闪店订购多少件物品。当然，困境在于，在下订单之前不会知道天气情况。订购足够的物品以满足好天气的需求，如果天气不好，会导致退货的财务损失。另一方面，只订购足够满足坏天气需求的物品，则会在好天气时“错失赚钱机会”。应该订购多少件物品进行销售？

解决这个问题的一个天真方案是订购等于预期需求的数量，可以计算为

#### 9.2 期望值

$E(D) = \sum_{s \in S} p_s d_s = 0.1 \cdot 650 + 0.6 \cdot 400 + 0.3 \cdot 200 = 365.$

选择一个订货量 $\hat{x} = E[D] = 365$ 会产生一个预期利润，我们称之为**平均情景的期望值（EVM）**。通过订购这个确切数量的商品，我们可以计算出每个情景 $s$ 的净利润 $f_s(\hat{x})$，具体如表 9.3 所示。

表 9.3 *快闪店问题中平均情景解决方案的性能。*

| 情景 ($s$) | 需求 ($d_s$) | 概率 ($p_s$) | 售出 ($y_s$) | 残值 ($x - y_s$) | 利润 ($f_s$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 晴朗天气 | 650 | 0.30 | 365 | 0 | $10,220 |
| 良好天气 | 400 | 0.60 | 365 | 0 | $10,220 |
| 恶劣天气 | 200 | 0.10 | 200 | 165 | $3,950 |
| 平均利润 | | | | | $8,339 |

平均情景的期望值等于

$EVM = E(f) \sum_{s \in S} p_s f_s(\hat{x}) = \$8339.$

如上表所示，没有任何情景出现亏损，这似乎是一个令人满意的结果。然而，我们能否找到一个能带来更高预期利润的订货量？

为了回答这个问题，让我们用数学术语来表述这个问题。设 $x$ 为一个非负数，表示将要订购的商品数量；$y_s$ 为一个非负变量，描述在考虑的所有情景集合 $S$ 中，情景 $s$ 下售出的商品数量。售出商品数量 $y_s$ 是需求 $d_s$ 和订货量 $x$ 中的较小者，即

$y_s = \min(d_s, x), \quad \forall s \in S.$

事件结束后，任何未售出的库存 $x - y_s$ 将以残值价格 $w$ 出售。考虑到销售收入 $r y_s$、未售出库存的残值 $w(x - y_s)$ 以及订货成本 $cx$，情景 $s$ 下的利润 $f_s$ 由下式给出

$f_s = r y_s + w(x - y_s) - cx, \quad \forall s \in S.$

使用前面引入的常数，情景 $s \in S$ 下的利润 $f_s$ 可以写为

$f_s = \underbrace{r y_s}_{\text{销售收入}} + \underbrace{w(x - y_s)}_{\text{残值}} - \underbrace{cx}_{\text{订货成本}}.$

预期利润由 $E(F) = \sum_s p_s f_s$ 给出。优化问题是在决策变量满足操作约束的条件下，找到能使预期利润最大化的订货量 $x$。变量 $x$ 和 $y_s$ 是非负整数，而 $f_s$ 是一个可以取正值或负值的实数。综合这些事实，待解决的优化问题是

### 9 随机优化

$$\max \quad \mathbb{E}(F) = \sum_{s \in S} p_s f_s$$
$$\text{s.t.} \quad f_s = r y_s + w(x - y_s) - cx, \quad \forall s \in S$$
$$y_s \leq x, \quad \forall s \in S$$
$$y_s \leq d_s, \quad \forall s \in S$$
$$y_s \in \mathbb{Z}_+, \quad \forall s \in S$$
$$x \in \mathbb{Z}_+,$$

其中 $S$ 是所有考虑情景的集合。让我们看看如何在 Pyomo 中实现这个问题。

```python
# price and scenario information
r = 40
c = 12
w = 2

scenarios = {
    "sunny skies": {"demand": 650, "p": 0.1},
    "good weather": {"demand": 400, "p": 0.6},
    "poor weather": {"demand": 200, "p": 0.3},
}

def PopUpShop(r, c, w, scenarios):
    m = pyo.ConcreteModel("Pop-up shop")

    # set of scenarios
    m.S = pyo.Set(initialize=scenarios.keys())

    # decision variables
    m.x = pyo.Var(domain=pyo.NonNegativeIntegers)
    m.y = pyo.Var(m.S, domain=pyo.NonNegativeIntegers)
    m.f = pyo.Var(m.S, domain=pyo.Reals)

    # parameters
    m.r = pyo.Param(initialize=r)
    m.c = pyo.Param(initialize=c)
    m.w = pyo.Param(initialize=w)

    # objective
    @m.Objective(sense=pyo.maximize)
    def EV(m):
        return sum([scenarios[s]["probability"] * m.f[s] for s in m.S])

    # constraints
    @m.Constraint(m.S)
    def profit(m, s):
        return m.f[s] == m.r * m.y[s] + m.w * (m.x - m.y[s]) - m.c * m.x

    @m.Constraint(m.S)
    def sales_less_than_order(m, s):
        return m.y[s] <= m.x

    @m.Constraint(m.S)
    def sales_less_than_demand(m, s):
        return m.y[s] <= scenarios[s]["demand"]

    return m

m = PopUpShop(r, c, w, scenarios)
SOLVER.solve(m)
```

最优订货量结果为 $x = 400$ 单位，优化的详细逐情景结果如表 9.4 所示。

表 9.4 快闪店问题中随机解决方案的性能。

| 情景 ($s$) | 需求 ($d_s$) | 概率 ($p_s$) | 售出 ($y_s$) | 残值 ($x - y_s$) | 利润 ($f_s$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 晴朗天气 | 650 | 0.30 | 400 | 0 | $11,200 |
| 良好天气 | 400 | 0.60 | 400 | 0 | $11,200 |
| 恶劣天气 | 200 | 0.10 | 200 | 200 | $3,600 |
| 平均利润 | | | | | $8,920 |

对所有情景进行优化得出的预期利润为 $8920，比简单订购预期销售数量的朴素策略增加了 $581（或 7%）。新的最优解决方案下了更大的订单，即 $x = 400$。在恶劣天气条件下，会有更多的退货和更低的利润，但这被良好天气条件下增加的利润所完全弥补。

通过解决这个规划问题所产生的额外价值被称为**随机解的价值（VSS）**。VSS 是与仅仅满足预期需求的订货量相比所增加的利润。在本例中，
$$VSS = EV - EVM = 8920 - 8339 = \$581.$$

##### 9.2.2 样本平均近似

如果 $\mathbb{E}f(x,z)$ 无法显式计算，但我们有函数 $f(x,z)$ 对于任何固定 $z$ 的表达式，那么一种策略是构造一个大小为 $N$ 的有限独立同分布随机样本 $z^1, \dots, z^N$，并用它来近似目标函数为
$$\mathbb{E}f(x,z) \approx \bar{f}_N(x) := \frac{1}{N} \sum_{j=1}^N f(x,z^j).$$

这意味着我们用以下问题的最优解来近似原始问题 $\min_{x \in X} \mathbb{E} f(x, z)$ 的最优解：

$$\min_{x \in X} \mathbb{E} f(x, z) \approx \min_{x \in X} \bar{f}_N(x) = \frac{1}{N} \sum_{j=1}^N f(x, z^j).$$

这种方法被称为**样本平均近似（SAA）**。只要样本量足够大（相对于 $z$ 的维度），SAA 通常效果很好。然而，在小样本情况下，这种方法存在将决策**过拟合**到手头特定样本而非整个分布 $\mathbb{P}$ 的风险。换句话说，解决方案可能在样本内表现良好，但在样本外表现不佳。

**例 9.5（海鲜配送中心库存优化第 2 部分）** 再次考虑例 9.2 中说明的问题，并进一步假设金枪鱼的需求（以吨计）可以建模为一个连续随机变量 $z$，其累积分布函数为 $F(\cdot)$。我们考虑以下三种分布，如图 9.1 所示：

![](img/348dec8ddc487993d0c40a0ca5a9ab74_267_0.png)

1.  区间 $[25, 175]$ 上的均匀分布；
2.  区间 $[50, +\infty)$ 上的帕累托分布，其中 $x_m = 50$，指数 $\alpha = 2$；
3.  区间 $[0, +\infty)$ 上的威布尔分布，其中形状参数 $k = 2$，尺度参数 $\lambda = 112.84$。

注意，上述所有三种分布具有相同的期望值，即 $\mathbb{E} z = 100$ 吨。我们使用显式公式找到海鲜库存问题的最优解，该公式涉及三种分布的逆累积分布函数（CDF）/分位数函数 $F$，使用闭式公式

$$x^* = F^{-1}\left(\frac{p - c}{p + h}\right).$$

如果我们取 $c = 10$，$p = 25$，$h = 3$ 作为模型参数值，那么感兴趣的分位数为 $q = \frac{p - c}{p + h} \approx 0.5357$。然后我们可以推断出，对于均匀分布，最优订货量为 $x^* = 105.36$；对于帕累托分布，为 $x^* = 73.38$；对于威布尔分布，为 $x^* = 98.84$。分位数 $q$ 与三个最优解之间的关系如图 9.2 所示。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_268_0.png)

**图 9.2** 三种不同需求分布的 CDF 以及 $q \approx 0.5357$ 时对应的最优解。

忽略闭式解，我们可以通过为每种分布采样 $N = 5000$ 个情景来近似最优解，参见以下 Python 代码。

```python
def SeafoodStockSAA(N, sample):
    model = pyo.ConcreteModel("Seafood Stock using SAA method")

    def indices_rule(model):
        return range(N)

    model.indices = pyo.Set(initialize=indices_rule)
    model.xi = pyo.Param(model.indices, initialize=dict(enumerate(sample)))

    # first stage variable: x (amount of fish bought)
    model.x = pyo.Var(domain=pyo.NonNegativeReals)

    def first_stage_profit(model):
        return -c * model.x

    model.first_stage_profit = pyo.Expression(rule=first_stage_profit)

    # second stage variables: y (sold) and z (unsold)
    model.y = pyo.Var(model.indices, domain=pyo.NonNegativeReals)  # sold
    model.z = pyo.Var(
        model.indices, domain=pyo.NonNegativeReals
    )  # unsold to be returned

    # second stage constraints
    model.cantsoldfishidonthave = pyo.ConstraintList()
    model.fishdonotdisappear = pyo.ConstraintList()
```

for i in model.indices:
    model.cantsoldfishidonthave.add(expr=model.y[i] <= model.xi[i])
    model.fishdonotdisappear.add(expr=model.y[i] + model.z[i] == model.x)

def second_stage_profit(model):
    return sum([p * model.y[i] - h * model.z[i] for i in model.indices]) / float(N)

model.second_stage_profit = pyo.Expression(rule=second_stage_profit)

def total_profit(model):
    return model.first_stage_profit + model.second_stage_profit

model.total_expected_profit = pyo.Objective(rule=total_profit, sense=pyo.maximize)

return model

np.random.seed(1)
N = 5000

samples = np.random.uniform(low=25.0, high=175.0, size=N)
model = SeafoodStockSAA(N, samples)
SOLVER.solve(model)

shape = 2
xm = 50
samples = (np.random.pareto(a=shape, size=N) + 1) * xm
model = SeafoodStockSAA(N, samples)
SOLVER.solve(model)

shape = 2
scale = 113
samples = scale * np.random.weibull(a=shape, size=N)
model = SeafoodStockSAA(N, samples)
SOLVER.solve(model)

我们得到以下近似解：对于均匀分布，$x^* = 105.82$；对于帕累托分布，$x^* = 73.33$；对于威布尔分布，$x^* = 100.06$。

我们还可以关注在SAA方法中，随着样本量增加，最优解收敛到“真实最优值”的速度有多快（因此，在多大程度上我们不应信任基于过小样本的SAA解）。在图9.3中，我们展示了当样本量$N < 500$时，解趋于稳定。

#### 9.3 概率

![](img/348dec8ddc487993d0c40a0ca5a9ab74_270_0.png)

图9.3 对于从$N = 25$到$N = 3000$的不同样本量，随机抽样问题的解。

##### 9.3.1 基础与建模选择

我们现在转向另一种情况，即我们关注的不是目标函数，而是约束条件。具体来说，目标是确保约束条件以一定的概率成立。考虑以下例子。

> **例9.6（混合问题第1部分）** 我们需要以成本效益高的方式将两种成分（数量为$x_1$和$x_2$）混合，以获得营养充足的混合物：具体而言，混合物应包含7公斤钙和4公斤蛋白质。第二成分中每公斤的钙和蛋白质含量是确定的，均为1。然而，我们并不确切知道第一成分的营养价值，因此我们引入两个参数$z_1$和$z_2$，应将其视为随机变量。相应的线性规划问题为

$$
\begin{aligned}
\min \quad & x_1 + x_2 \\
\text{s.t.} \quad & z_1 x_1 + x_2 \geq 7 \\
& z_2 x_1 + x_2 \geq 4 \\
& x_1, x_2 \geq 0.
\end{aligned}
$$

解决此问题的一种方法是使用**机会约束**来指定我们愿意承担的最大可接受“风险”水平。换句话说，我们要求约束条件*以高概率*满足，该概率大于我们可以选择的阈值。引入三个阈值$\varepsilon, \varepsilon_1, \varepsilon_2 \in (0, 1)$（但应取较小值），我们可以通过*单独*考虑来满足此要求，得到问题

min $x_1 + x_2$
s.t. $\mathbb{P}(z_1 x_1 + x_2 \geq 7) \geq 1 - \varepsilon_1$
$\mathbb{P}(z_2 x_1 + x_2 \geq 4) \geq 1 - \varepsilon_2$
$x_1, x_2 \geq 0.$

或者，联合考虑，

min $x_1 + x_2$
s.t. $\mathbb{P}(z_1 x_1 + x_2 \geq 7, z_2 x_1 + x_2 \geq 4) \geq 1 - \varepsilon$
$x_1, x_2 \geq 0.$

这两种设计选择导致问题的可行域看起来不同，如图9.4所示。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_271_0.png)

**图9.4** 问题(9.3)的可行域（黄色）和问题(9.2)的可行域（蓝色），对应相同的阈值$\varepsilon = \varepsilon_1 = \varepsilon_2 = 0.7$，并假设不确定系数$z_1, z_2$服从独立的$\chi^2$分布，参数分别为$\nu_1 = 1.4$和$\nu_2 = 0.6$。

特别是，单独的机会约束可能产生比联合机会约束更大（即更乐观）的可行域；参见图9.4中的示例。

例9.6突出了在追求约束$A(z)x - b(z) \leq 0$的概率保证时的关键问题：选择采用：

- 一组**单独的机会约束**
  $\mathbb{P}(a_1(z)^\top x - b_1(z) \leq 0) \geq 1 - \varepsilon_1$
  $\vdots$
  $\mathbb{P}(a_m(z)^\top x - b_m(z) \leq 0) \geq 1 - \varepsilon_m$;

- 或形式如下的**联合机会约束**
$$\mathbb{P}\left(a_i(\boldsymbol{z})^\top \boldsymbol{x} - b_i(\boldsymbol{z}) \leq 0, \quad \forall i = 1, \ldots, m\right) \geq 1 - \varepsilon,$$
其中$\varepsilon \in (0,1)$。

这个选择有两个方面：(i) 对特定应用背景的适用性，以及 (ii) 所产生约束的计算复杂性。
如果$A(\boldsymbol{z})\boldsymbol{x} - \boldsymbol{b}(\boldsymbol{z})$的行*共同*描述了一个精确的可靠性目标，那么联合选项似乎是合适的。如果约束代表不同且不相关的目标，则更合适单独考虑它们。在后一种情况下，我们有更大的灵活性来设置不同的阈值$\varepsilon_1, \ldots, \varepsilon_m$，可能对各种约束的优先级进行排序。
在计算上，处理单独的机会约束比处理联合机会约束更容易（尽管除了少数特定情况外，两者都不简单）。因此，即使在联合机会约束更合适的情况下，通常也倾向于使用单独的机会约束。
接下来，我们将根据手头优化问题的结构，介绍处理机会约束的各种方法：

- 针对联合/单独约束可以重新表述为精确等价形式并使用现成软件求解的特殊情况的精确方法：
  - 当$\boldsymbol{z}$服从离散分布时，单独和联合机会约束的混合整数线性规划重新表述；
  - 当$\boldsymbol{z}$服从连续分布时，单独和联合机会约束对应凸优化问题的情况列表。
- 一种类似SAA的方法，以确保原始约束对于足够多的抽样场景$\boldsymbol{z}$成立。

##### 9.3.2 离散分布的混合整数线性规划重新表述

假设已知$\boldsymbol{z}$的分布是离散的，概率分布为$\mathbb{P}(\boldsymbol{z} = \boldsymbol{z}^j) = p_j$，其中$j = 1, \ldots, N$。在这种情况下，如果我们希望一个通用的单独机会约束$\boldsymbol{a}(\boldsymbol{z})^\top \boldsymbol{x} - b(\boldsymbol{z}) \leq 0$以至少$1 - \varepsilon$的概率成立，我们可以使用大$M$技术构建一个混合整数线性规划重新表述，如下所示：

$$
\left\{\begin{array}{ll}
\boldsymbol{a}(\boldsymbol{z}^j)^\top \boldsymbol{x} - b(\boldsymbol{z}^j) \leq M u_j, & j = 1, \ldots, N \\
\sum_{j=1}^N p_j u_j \leq \varepsilon & (9.4) \\
u_j \in \mathbb{B}, & j = 1, \ldots, N,
\end{array}\right.
$$

其中$M$是一个“足够大”的数。其思想是，每个二元变量$u_j$决定是否允许与样本$\boldsymbol{z}^j$相关的约束被违反，通过将右端项增加一个数$M$来实现。约束(9.4)中的第二个约束强制要求被违反约束的总概率质量不超过$\varepsilon$。

这种方法的优点显而易见——它很简单。缺点也很明显——问题中增加了$N$个新的二元变量，从而变成了混合整数线性规划问题，可能难以求解。

本章末尾的完整示例将使用此方法来解决一个能源调度问题，该问题使用了风能实现的有限样本。

##### 9.3.3 连续分布的对数凹性与凸性

除了导致混合整数线性规划重新表述的离散概率情况外，还存在一般的连续概率分布，对于这些分布，机会约束问题是凸优化问题，或者更具体地说，是线性或二阶锥优化问题。通往这些特殊情况的途径在于考虑一类具有**对数凹**密度或累积密度函数的特殊概率分布。

**定义9.1** 函数$f: \mathbb{R}^m \to \mathbb{R}$被称为**对数凹**的，如果对于每个$\boldsymbol{x}, \boldsymbol{y} \in \mathbb{R}^m$和每个$0 < \theta < 1$，满足

$$f(\theta \boldsymbol{x} + (1 - \theta)\boldsymbol{y}) \geq f(\boldsymbol{x})^\theta f(\boldsymbol{y})^{1-\theta},$$

或者等价地，如果$\log f(\boldsymbol{x})$是$\boldsymbol{x}$的凹函数，即对于每个$\boldsymbol{x}, \boldsymbol{y} \in \mathbb{R}^m$和每个$0 < \theta < 1$

$$\log f(\theta \boldsymbol{x} + (1 - \theta)\boldsymbol{y}) \geq \theta \log f(\boldsymbol{x}) + (1 - \theta) \log f(\boldsymbol{y}).$$

尽管定义可能感觉不熟悉，但许多常见的概率分布具有对数凹密度，包括：

- 标准正态分布和多元正态分布；
- 指数分布；
- 任何凸集上的均匀分布；
- 逻辑分布；
- 形状参数$\geq 1$的威布尔分布。

可以证明，具有对数凹密度$f(\cdot)$的分布的累积分布函数$F(\cdot)$也是对数凹的。然而，存在一些具有非对数凹密度但累积分布函数是对数凹的分布，例如：

- 对数正态分布；
- 帕累托分布；
- 形状参数$< 1$的威布尔分布。

证明$m$维分布的累积分布函数$F$的对数凹性的一个可能策略是考虑相应的概率密度$h(\cdot)$并检查以下条件之一是否成立：

- $\log f(\cdot)$是凹的（其中$\log 0 = -\infty$），或
- $f(\cdot)^{-1/m}$是凸的（其中$0^{-1/m} = \infty$）。

#### 9.3 概率

我们现在将区分几种重要的特殊情况，在这些情况下，相应的可行集

$$C(\varepsilon) := \{x \in \mathbb{R}^n : \mathbb{P}(A(z)x - b(z) \leq 0) \geq 1 - \varepsilon\}$$

是凸的（最低要求）和/或可以使用方便的凸约束来表达（这会更好）。这些情况将特别取决于 $b(z), A(z)$ 的行数（单个或联合机会约束）、$\mathbb{P}$ 的形式，以及 $b(z)$ 和 $A(z)$ 的形式。这些情况的总结见表 9.5。

情况 1。假设 $z$ 是一个一维随机变量，其累积分布函数为 $F(\cdot)$。如果 $b(z) = 0$ 且 $A(z) = z + b(x)$，其中 $b(x)$ 是 $x$ 的标量函数，则机会约束 $\mathbb{P}(z \cdot x + b(x) \leq 0) \geq 1 - \varepsilon$ 可以等价地重写为以下约束：

$$F^{-1}(1 - \varepsilon)x + b(x) \leq 0.$$

然后可以通过检查这个新获得的函数来直接验证 $C(\varepsilon)$ 的凸性，特别是当 $b(x)$ 是 $x$ 的线性函数时，它总是成立的。

情况 2。假设 $z$ 是一个一维随机变量，其累积分布函数为 $F(\cdot)$。如果 $A(z) = a$ 是一个常数向量且 $b(z) = z$，那么对于所有 $\varepsilon \in [0,1]$，$C(\varepsilon) = \{x \in \mathbb{R}^n : \mathbb{P}(a^\top x - z \leq 0) \geq 1 - \varepsilon\}$ 是一个闭凸集，并且可以等价地重写为以下线性约束：

$$a^\top x \leq F^{-1}(\varepsilon).$$

情况 3。假设 $z$ 是一个 $m$ 维随机向量，其具有多元**对数凹**累积分布函数 $F(\cdot)$。如果 $A(z) = A$ 是一个常数 $m \times n$ 矩阵且 $b(z) = z$，那么对于所有 $\varepsilon \in [0,1]$，$C(\varepsilon) = \{x \in \mathbb{R}^n : \mathbb{P}(Ax \leq z) \geq 1 - \varepsilon\}$ 是一个闭凸集。注意，在这种情况下，通常不存在机会约束的等价确定性重构。

情况 4。假设 $z$ 是一个 $m$ 维随机向量，服从多元正态分布 $\mathcal{N}(\mu, \Sigma)$，$A(z) = z$，且 $b(z) = b$。令 $\Phi^{-1}(\alpha)$ 为标准正态分布的 $\alpha$-分位数。那么，机会约束 $\mathbb{P}(z^\top x \geq b) \geq 1 - \varepsilon$ 可以等价地重写为

$$\mu^\top x \geq b + \Phi^{-1}(1 - \varepsilon)\|\Sigma^{1/2}x\|_2.$$

此外，如果 $\varepsilon \leq 1/2$，这个约束（因此集合 $C(\varepsilon)$）是凸的，并且可以使用二阶锥来表示，参见第 6.2 节。

情况 5。假设 $z$ 是一个 $m$ 维随机向量，服从多元正态分布 $\mathcal{N}(\mu, \Sigma)$，$A(z) = (z_1, \dots, z_{m-1})$，且 $b(z) = z_m$。那么，如果 $\varepsilon \leq 1/2$，集合 $C(\varepsilon) = \{x \in \mathbb{R}^n : \mathbb{P}(A(z)x \geq b(z)) \geq 1 - \varepsilon\}$ 是凸的，并且可以等价地重写为

$$\mu^\top y \geq \Phi^{-1}(1 - \varepsilon)\|\Sigma^{1/2}y\|_2,$$

其中对于 $i = 1, \ldots, m - 1$，$y_i = x_i$，且 $y_m = -1$。只要 $\varepsilon \leq 1/2$，结果就是凸的，并且可以使用二阶锥来表示；参见第 6.2 节。

表 9.5 机会约束可处理示例总结。

| 情况 | 单个/联合 | 条件 $b(z), A(z)$ | dim($z$) | 分布类型 | 总结 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 单个 | $A(z) = z + b(x)$ | 1 | 可逆累积分布函数 | 线性约束 |
| 2 | 单个 | $A(z) = a, b(z) = z$ | 1 | 可逆累积分布函数 | 线性约束 |
| 3 | 联合 | 常数 $A(z) = A$ | 任意 | 对数凹累积分布函数 | 凸可行集 |
| 4 | 单个 | $A(z) = z$ | 任意 | 多元正态 | SOCP 约束 |
| 5 | 单个 | $A(z) = (z_1, \dots, z_{m-1}), b(z) = z_m$ | 任意 | 多元正态 | SOCP 约束 |

作为本节的总结，我们重新审视在 (9.2) 和 (9.3) 中引入的机会约束混合问题的两个版本。

> **示例 9.7（混合问题第 2 部分）** 首先，考虑单个约束的情况，即 (9.2)。如果 $x_1 > 0$ 且 $\varepsilon_1, \varepsilon_2 > 0$，我们可以使用情况 1 中说明的方法来推导出两个单个机会约束

$$\mathbb{P}(z_1 x_1 + x_2 \geq 7) \geq 1 - \varepsilon_1, \quad \text{和} \quad \mathbb{P}(z_2 x_1 + x_2 \geq 4) \geq 1 - \varepsilon_2,$$

可以分别重写为关于 $x_1, x_2$ 的线性（因此是凸的）约束，即

$$F_1^{-1}(\varepsilon_1)x_1 + x_2 \geq 7, \quad \text{和} \quad F_2^{-1}(\varepsilon_2)x_1 + x_2 \geq 4,$$

其中 $F_1$ 和 $F_2$ 是 $z_1$ 和 $z_2$ 的累积分布函数。

至于 (9.3) 中的联合约束，如果我们假设 $z_1$ 和 $z_2$ 是独立的随机变量，那么我们可以将概率分解如下：

$$\begin{aligned}
&\mathbb{P}(z_1 x_1 + x_2 \geq 7, z_2 x_1 + x_2 \geq 4) \\
&= \mathbb{P}(z_1 x_1 + x_2 \geq 7) \cdot \mathbb{P}(z_2 x_1 + x_2 \geq 4) \\
&= \begin{cases}
\left(1 - F_1\left(\frac{7-x_2}{x_1}\right)\right) \cdot \left(1 - F_2\left(\frac{4-x_2}{x_1}\right)\right), & \text{如果 } x_1 > 0 \\
1, & \text{如果 } x_1 = 0, x_2 \geq 7 \\
0, & \text{如果 } x_1 = 0, 0 \leq x_2 < 7,
\end{cases}
\end{aligned}$$

这可能导致关于 $x_1$ 和 $x_2$ 的非线性约束，具体取决于累积分布函数 $F_1$ 和 $F_2$。

##### 9.3.4 类似 SAA 的方法：抽样

最后一个简单的想法是抽取 $\boldsymbol{z}$ 的许多场景，并要求解在每个场景中都满足约束。直观地说，对于足够大的样本，解应该以高概率满足约束。

这种方法非常直观，但不清楚应该抽取多少场景才能保证所获得的解以足够高的概率是可行的。考虑一般问题

$$\begin{aligned}
\min \quad & \boldsymbol{c}^\top \boldsymbol{x} \\
\text{s.t.} \quad & \mathbb{P}\left((\boldsymbol{a}_i + A_i \boldsymbol{z})^\top \boldsymbol{x} \leq b_i + \boldsymbol{b}_i^\top \boldsymbol{z}, \forall i = 1, \ldots, m\right) \leq \varepsilon \\
& \boldsymbol{x} \in \mathbb{R}^n,
\end{aligned}$$

其中 $X$ 是一个凸闭集。

基于抽样的方法如下：我们从真实分布 $\mathbb{P}$ 中抽取 $N$ 个独立同分布的样本 $z^1, \dots, z^N$，并定义**随机抽样问题**为

$$\begin{aligned}
\min \quad & c^\top x \\
\text{s.t.} \quad & (a_i + A_i z^j)^\top x \leq b_i + b_i^\top z^j, \quad \forall i = 1, \dots, m, \quad \forall j = 1, \dots, N \\
& x \in \mathbb{R}^n.
\end{aligned}$$

存在理论结果 [DV04] 提供了使 (9.6) 以足够高的概率满足原始问题约束所需的精确 $N$。然而，这种理论上保证的 $N$ 往往相当大，因此在实际应用中，需要对样本数量进行微调。

#### 9.4 风险度量

到目前为止，我们一直在考虑两种方法——期望和约束违反的概率——它们分别代表了随机优化问题的“回报”或“风险”方面。然而，存在一种工具试图将这两者结合成一个单一的度量来优化：**风险度量**。我们现在将简要说明一些可能的变体及其含义，从海鲜冷库问题开始。

> **示例 9.8（海鲜配送中心库存优化第 3 部分）** 在示例 9.2 中，海鲜配送中心旨在*平均*优化其利润。然而，对于需求 $z$ 的某个特定实现，在特定的一天，利润 $f(x^*, z)$ 可能与相应的期望值有很大不同。如果 $z$ 具有很大的变异性，这很可能发生，这也会使利润 $f(x^*, z)$ 高度可变。我们可以衡量这种变异性的程度，例如，考虑利润的方差 $\text{Var}[f(x, z)]$。如果海鲜配送中心想要对冲这种变异性，她可以考虑一个略有不同的优化问题，即

$$\max_{x \geq 0} \mathbb{E}_z f(x, z) - \kappa \text{Var}(f(x, z)),$$

其中 $\kappa$ 是**风险厌恶参数**：$\kappa$ 越大，上述优化问题就越试图找到一个利润方差最小的解。然而，请注意，目标函数中的附加方差项破坏了优化问题的凸性。这种选择的其他缺点是：(a) 方差是对称的，因此正偏差与负偏差具有相同的权重（在许多应用中这是不可取的），以及 (b) 参数 $\kappa$ 是尺度相关的。

更一般地，我们可以考虑任何**风险度量** $\rho$，即一个将随机变量/向量映射到实数的函数。风险度量通常将期望值 $\mathbb{E} f(x, z)$ 与另一个称为**离散度量**的标量项结合起来，该标量项衡量结果的不确定性。其思想是使用所选的风险度量 $\rho$，并取 $\rho(f(x, z))$ 作为目标函数，以获得更具风险意识的最优决策。风险度量最典型的选择如下所列：

#### 9.5 一个完整示例：机会约束经济调度

在本示例中，我们将探讨机会约束在需要对系统运行提供高概率保证的领域——**经济调度**（ED）问题中的应用。

该问题考虑的是在短期内确定最优能源生产以满足所有能源需求。设 $V$ 表示一组节点，每个节点代表城市、工业区、发电厂或这些的组合。每个节点 $i \in V$ 可能具有：

-   一定的能源需求 $d_i \geq 0$；
-   一台发电机组，其能源产量需介于 $p_i^{\min}$ 和 $p_i^{\max}$ 个功率单位之间。在节点 $i$ 生产一个单位功率的成本由可变成本 $c_i \geq 0$ 给出。重要的是，并非所有节点都有需求和发电能力；更具体地说，一个节点可能只有发电能力或只有需求。

目标是为每个节点 $i \in V$ 确定最优生产水平 $p_i$，使得：

-   总能源需求得到满足；
-   不超过任何生产限制；
-   总能源生产成本最小化。

如果我们完全控制能源生产且客户需求已知，我们可以将问题表述为以下混合整数线性规划（MILO）问题：

$$
\min \quad \sum_{i \in V} c_i p_i
$$
$$
\text{s.t.} \quad \sum_{i \in V} p_i = \sum_{i \in V} d_i
$$
$$
\quad p_i^{\min} \leq p_i \leq p_i^{\max}, \quad \forall i \in V.
$$

现在，假设我们已经建造了若干海上风力涡轮机。这些风力涡轮机共同产生一个随机的非负额外能量，记为 $\omega$。对于一个固定的 $\omega$ 值，待解决的优化问题就是“填补”风力发电未满足的剩余能源需求：

$$
\min \sum_{i \in V} c_i p_i
$$
$$
\text{s.t.} \quad \omega + \sum_{i \in V} p_i = \sum_{i \in V} d_i
$$
$$
p_i^{\min} \leq p_i \leq p_i^{\max}, \quad \forall i \in V.
$$

然而，问题在于 $\omega$ 是一个随机变量，并且在需要设定传统发电机的发电水平 $p_i$ 之前通常无法完全知晓。由于风力发电的随机波动，ED问题最好被建模为一个随机优化问题。风力发电的间歇性使得在实时基础上完美平衡供需几乎不可能，但在实践中，存在一定的误差容忍度，即一定程度的供需不匹配可以被轻松调整。

为了在此假设下表述问题，让我们定义：

-   $\Delta \geq 0$ 为供需之间绝对功率不匹配的容忍度；
-   $\varepsilon \in [0,1]$ 为供需偏差超过 $\Delta$ 时我们愿意接受的风险水平；
-   $\omega$ 为描述海上风力涡轮机总发电功率的非负随机变量。

在此设定下，我们不再要求供需完美匹配，而是使用以下机会约束要求绝对差值保持在功率阈值 $\Delta$ 以下：

$$
\mathbb{P}\left(\left|\omega + \sum_{i \in V} p_i - \sum_{i \in V} d_i\right| \leq \Delta\right) \geq 1 - \varepsilon.
$$

为了将问题表述为MILO，我们可以使用两个单独的机会约束来消除绝对值——注意，这种方式放松了约束，因为要求两个单侧约束各自以概率 $1 - \varepsilon$ 成立，与要求它们共同以概率 $1 - \varepsilon$ 成立并不相同，但在实践中我们可以微调 $\varepsilon$ 来适应这种变化。这种拆分导致以下带有机会约束的优化问题：

$$
\min \sum_{i \in V} c_i p_i
$$
$$
\text{s.t.} \quad \mathbb{P}\left(\omega + \sum_{i \in V} p_i - \sum_{i \in V} d_i \leq \Delta\right) \geq 1 - \varepsilon
$$
$$
\mathbb{P}\left(\omega + \sum_{i \in V} p_i - \sum_{i \in V} d_i \geq -\Delta\right) \geq 1 - \varepsilon
$$
$$
p_i^{\min} \leq p_i \leq p_i^{\max}, \quad \forall i \in V.
$$

我们使用样本平均近似（SAA）方法来解决这个机会约束问题，其中风力发电使用 $N = 500$ 个总风力发电结果的历史数据进行建模。由于我们有一个包含 $N$ 个可能风力发电结果的离散集合，遵循第 9.3.2 节介绍的方法，我们可以将带有机会约束的ED问题重新表述为一个MILO问题。更具体地说，我们为每个风力发电样本 $j$ 引入一个二元变量 $u_j$，借助大M法，它决定了与第 $j$ 个样本相关的约束是否允许被违反，并添加一个约束以确保约束被违反的总概率最多为 $\varepsilon$，即，

$$
\frac{1}{N} \sum_{j=1}^{N} u_j \leq \varepsilon.
$$

由此产生的MILO为

$$
\begin{aligned}
\min \quad & \sum_{i \in V} c_i p_i \\
\text{s.t.} \quad & \omega_j + \sum_{i \in V} p_i - \sum_{i \in V} d_i \leq \Delta + u_j M_j, \quad \forall j = 1, \dots, N \\
& \omega_j + \sum_{i \in V} p_i - \sum_{i \in V} d_i \geq -\Delta - u_j M_j, \quad \forall j = 1, \dots, N \\
& \sum_{j=1}^{N} u_j \leq \varepsilon N \\
& p_i^{\min} \leq p_i \leq p_i^{\max}, \quad \forall i \in V \\
& u_j \in \mathbb{B}, \quad \forall j = 1, \dots, N.
\end{aligned}
$$

对于每个样本，当 $u_j = 1$ 时供需约束被禁用，否则 $u_j = 0$。注意，对于每个约束，我们只使用一个单独的 $u_j$ 变量。实际上，使用两个独立的 $u_j^{(1)}$ 和 $u_j^{(2)}$ 会得到相同的目标值，但模型在关于前面引入的供需约束违反方面将是不正确的。

这里的常数 $M_j$ 应根据数据选择：一个肯定有效的合理选择是取其等于左侧减去 $\Delta$，同时将 $p_i$ 替换为 $p_i^{\max}$。

该模型在Pyomo中的实现如下所示。注意，模型将 $\varepsilon$ 和 $\Delta$ 表述为可变模型参数，以便我们可以重复求解同一模型实例，并在需要时修改这两个参数。反过来，这要求常数 $M_j$ 是一个表达式。

```python
def economic_dispatch(nodes, samples, eps, Delta):
    model = pyo.ConcreteModel("Economic Dispatch")

    model.n = pyo.Param(mutable=False, initialize=len(samples))
    model.eps = pyo.Param(mutable=True, initialize=eps)
    model.Delta = pyo.Param(mutable=True, initialize=Delta)

    model.N = pyo.Set(initialize=range(model.n()))
    model.nodes = pyo.Set(initialize=nodes.keys())
```

### 9 随机优化

```python
@model.Expression(model.N)
def M(model, j):
    return (
        samples[j]
        + sum(data["p_max"] for _, data in nodes.items())
        + sum(data["d"] for _, data in nodes.items())
        - model.Delta
    )

model.p = pyo.Var(
    nodes,
    domain=pyo.NonNegativeReals,
    bounds=lambda m, i: (nodes[i]["p_min"], nodes[i]["p_max"]),
)
model.u = pyo.Var(model.N, domain=pyo.Binary)

@model.Objective(sense=pyo.minimize)
def objective(m):
    return sum(data["c_var"] * m.p[i] for i, data in nodes.items())

@model.Constraint(model.N)
def supply_demand_leq(m, j):
    wind = samples[j]
    supply = sum(m.p[i] for i, data in nodes.items())
    demand = sum(data["d"] for _, data in nodes.items())
    return wind + supply - demand <= model.Delta + model.M[j] * m.u[j]

@model.Constraint(model.N)
def supply_demand_geq(m, j):
    wind = samples[j]
    supply = sum(m.p[i] for i, data in nodes.items())
    demand = sum(data["d"] for _, data in nodes.items())
    return wind + supply - demand >= -model.Delta - model.M[j] * m.u[j]

@model.Constraint()
def success_probability(m):
    return sum(m.u[j] for j in model.N) <= model.eps * model.n

return model
```

假设已导入 N=500 个风电样本，求解该模型并报告结果。

```python
eps = 0.20
Delta = 1000
model = economic_dispatch(nodes, wind_production_samples, eps, Delta)
SOLVER.solve(model)
```

对于给定的风电样本和指定参数，我们看到最优发电量为 1733.39，成本为 7850.60。

## 练习

**练习 9.1** 一家运输公司有 $n$ 个仓库，货物在这些仓库之间运输。仓库 $i$ 与仓库 $j \neq i$ 之间的运输需求被建模为随机变量 $z_{ij}$。仓库 $i$ 当前可用的车辆总容量记为 $s_i, i = 1, \dots, n$。该公司正在考虑重新部署其车队，以更好地应对不确定的需求。将单位容量从位置 $i$ 移动到位置 $j$ 的成本为 $c_{ij}$。重新部署后，观察到随机向量 $z$ 的实现值，并根据每个位置可用的运输容量上限来满足需求。从位置 $i$ 运输单位货物到位置 $j$ 的利润等于 $q_{ij}$。如果位置 $i$ 的总需求超过该位置可用的容量，则超出的需求将损失。由公司决定每个需求 $z_{ij}$ 中有多少将被满足，以及哪部分将无法满足。为简单起见，我们将所有容量和运输量视为连续变量。将最大化期望利润的问题表述为一个两阶段线性随机优化问题。

**练习 9.2** 本练习说明，有时对目标函数形式在多个场景上取平均值可以产生“凸化”效应。

考虑如下形式的优化问题

$$\min \quad \mathbb{E}f(x,z)$$
$$\text{s.t.} \quad -1 \leq x \leq 1.$$

假设不确定参数 $z$ 只有两个等概率的场景：

$$\mathbb{P}(z = -1) = \mathbb{P}(z = 1) = 0.5.$$

构造一个函数 $f(x,z)$，使得对于任何可能的 $z$，该函数关于 $x$ 都不是凸的，但目标中的期望值函数是关于 $x$ 的凸函数。

相反的情况是否可能，即 $f(x, -1)$ 和 $f(x,1)$ 都是凸的，但期望值却不是凸的？

**练习 9.3** 考虑 CVaR 的约束

$$\beta + \frac{1}{1-\alpha} \mathbb{E} \max \left\{ x^\top z - \beta, 0 \right\} \leq t,$$

其中 $x$ 和 $\beta$ 是决策变量，$z$ 是具有已知概率分布的不确定随机向量。如果使用 SAA 方法，该约束的线性规划重构会是什么样子？

**练习 9.4** Bonferroni 不等式是概率论中的一个结果，常用于简化联合机会约束。它指出，事件并集的概率小于或等于它们各自概率之和：

$$\mathbb{P}(E_1 \cup E_2 \cup \dots \cup E_m) \leq \sum_{i=1}^m \mathbb{P}(E_i).$$

假设你正在处理一个联合机会约束系统：

$$\mathbb{P}\left( a_i(z)^\top x - b_i(z) \leq 0, i = 1, \dots m \right) \geq 1 - \epsilon,$$

其中 $z$ 已知服从离散概率分布 $\mathbb{P}(z = z^j) = p_j$，$j = 1, \ldots, N$。利用离散分布机会约束的混合整数线性规划重构和 Bonferroni 不等式，构建该联合机会约束的（保守）重构。提示：为每个不等式引入一个额外的决策变量。

**练习 9.5** 考虑以下优化问题：

$$\begin{aligned}
\min \quad & x_2 - x_1 \\
\text{s.t.} \quad & \mathbb{P}(z \geq x_1, z \leq x_2) \geq 0.8 \\
& x_1, x_2 \geq 0,
\end{aligned}$$

其中 $z$ 服从具有三角形密度函数 $f(z)$ 的概率分布，该函数由下式给出

$$f(z) = \begin{cases} 
0 & \text{for } z < 0 \\
z & \text{for } 0 \leq z \leq 1 \\
2 - z & \text{for } 1 \leq z \leq 2 \\
0 & \text{otherwise}.
\end{cases}$$

将此问题重构为一个等价的凸优化问题。最优解和最优值是什么？本练习说明了置信区间作为“最小可能集合”的思想，未知参数的值将以高概率属于该集合。

**练习 9.6** 考虑一个投资组合优化问题，有 $n$ 种资产和 $N$ 种可能的收益场景，使得第 $i$ 种资产在第 $j$ 种场景下的收益记为 $r_{ij}$。每个场景都有已知的概率 $p_j \geq 0$。

目标是使用权重 $x_1, \ldots, x_n \geq 0$（其中 $\sum_i x_i = 1$）来分配可用资本，这将产生一个投资组合，其在第 $j$ 种场景下的收益为

$$\sum_{i=1}^N x_i r_{ij}$$

构建优化问题，其目标是最小化投资组合收益的方差。这个问题是凸的吗？

**练习 9.7** 考虑优化问题

$$\begin{aligned}
\min \quad & \mathbb{E}(zx) \\
\text{s.t.} \quad & -2 \leq x \leq 2,
\end{aligned}$$

其中 $z$ 的概率分布由下式给出

$$\mathbb{P}(z = -1) = \mathbb{P}(z = 0.5) = 0.5.$$

使用样本量 $N = 1$ 的 SAA 方法获得的解的期望性能是多少？考虑到目标函数的精确值，所获得的最优解的期望性能是多少？

**练习 9.8** 考虑受混合问题启发的具有随机参数的线性模型：

$$v(z) := \min \quad x_1 + x_2$$
$$\text{s.t.} \quad z_1 x_1 + x_2 \geq 7$$
$$\quad \quad \quad z_2 x_1 + x_2 \geq 4$$
$$\quad \quad \quad x_1, x_2 \geq 0,$$

其中 $z_1 \sim \mathcal{U}[1,4]$ 且 $z_2 \sim \mathcal{U}[1/3,1]$。

(a) **[显式等待观察解]** 假设可以在观察到随机向量 $z = (z_1, z_2)$ 之后优化 $x$。*将随机参数视为确定性的*，计算最优解 $x_1^*(z)$ 和 $x_2^*(z)$ 作为 $z = (z_1, z_2)$ 的函数，以及问题的相应最优值 $v(z)$。*提示：* 利用 $z \in [1,4] \times [1/3,1]$ 这一事实。

(b) **[悲观/最坏情况解]** 使用你在 (a) 中计算的函数 $v(z)$，描述最坏情况场景，即对应于返回最高成本 $v(z)$ 的 $z$ 值的场景。这种情况下的解 $x^*(z)$ 是什么？

(c) **[乐观/最佳情况解]** 使用你在 (a) 中计算的函数 $v(z)$，描述最佳情况场景，即对应于返回最高成本 $v(z)$ 的 $z$ 值的场景。这种情况下的解 $x^*(z)$ 是什么？

(d) 使用你在 (a) 中计算的函数 $v(z)$ 以及随机参数在区间 $[1,4]$ 和 $[1/3,1]$ 内均匀变化的事实，计算期望值 $\mathbb{E}v(z)$。

**练习 9.9** 考虑一个均值为 $\mu$、标准差为 $\sigma$ 的正态分布，其概率分布函数为

$$f(x) = \frac{1}{\sigma \sqrt{2\pi}} \exp \left( - \frac{(x - \mu)^2}{2\sigma^2} \right), \quad x \in \mathbb{R}.$$

通过以下两种方式证明该密度函数是对数凹的：

(a) 直接使用对数凹性的定义并证明相应的不等式；

(b) 通过证明 $\log f(x)$ 是凹函数。*提示：* 检查二阶导数的符号。

考虑区间 $[1, +\infty)$ 上指数为 $\alpha > 0$ 的帕累托分布，其累积分布函数 (CDF) 由 $F_\alpha(x) := 1 - x^{-\alpha}$ 给出。

(c) 证明该累积分布函数是对数凹的。

(d) 通过对累积分布函数关于 $x$ 求导来计算该分布的概率分布函数，然后证明该概率分布函数不是对数凹的。*提示：* 检查二阶导数的符号。

**练习 9.10**

(a) 考虑一个半正定 $n \times n$ 矩阵 $\Sigma$，并证明 $\sqrt{x^T \Sigma x}$ 是关于 $x$ 的凸函数。*提示：* 尝试将手头的函数重写为范数，利用任何半正定矩阵 $\Sigma$ 都可以唯一分解为 $\Sigma = L^T L$（其中 $L$ 也是 $n \times n$）这一事实。

(b) 假设 $z$ 服从多元正态分布 $\mathcal{N}(\mu, \Sigma)$，并令 $\Phi^{-1}(\varepsilon)$ 为标准正态分布 $\mathcal{N}(0, I)$ 的 $\varepsilon$-分位数。根据理论，我们知道对于任意 $h \in \mathbb{R}$，机会约束 $\mathbb{P}(z^T x \geq b) \geq 1 - \varepsilon$ 可以等价地重写为

$$b - \mu^T x + \Phi^{-1}(1 - \varepsilon)\sqrt{x^T \Sigma x} \leq 0.$$

利用 (a)，证明该机会约束是凸的当且仅当 $\varepsilon \leq 1/2$。*提示：* 记住标准多元正态分布以零为中心，并思考当 $\varepsilon = 1/2$ 时 $\Phi^{-1}(1 - \varepsilon)$ 会发生什么。先考虑一维情况。

### 10 两阶段问题

我们现在考虑的情况不像“首先我们做出决策，然后我们观察不确定性并计算成本”那么简单：

$$x \xrightarrow{\text{决策}} z \xrightarrow{\text{观察到不确定参数}}$$

相反，我们将考虑一旦观察到不确定性，可以做出或调整某些决策的可能性。最简单的是一个两阶段序列：

$$x \xrightarrow{\text{决策}} z \xrightarrow{\text{观察到不确定参数}} y \xrightarrow{\text{决策}}$$

对于给定的 $x$，不同的最优 $y$ 可能对应于 $z$ 的不同结果。因此，理想情况下，我们在优化 $x$ 时，需要考虑到 $z$ 的所有可能结果以及作为对 $z$ 的响应的相应最优决策 $y$。

上述陈述有点模糊，我们需要更精确地表述它。沿用第 7 章概述的 MILO 问题世界，我们将两阶段优化问题表述为

$$\begin{aligned}
\min \quad & c^\top x + \Box Q(x,z) \\
\text{s.t.} \quad & Ax \leq b \\
& x \in \mathbb{R}^{n_x},
\end{aligned}$$

这被称为第一阶段问题，其中**第二阶段成本函数**或**追索函数** $Q(x,z)$ 被表述为在 $z$ 已知后求解的优化问题的最优值：

$$\begin{aligned}
Q(x,z) = \min \quad & q^\top y \\
\text{s.t.} \quad & R(z)x + S(z)y \leq t(z) \\
& y \in \mathbb{R}^{n_y}.
\end{aligned}$$

按照惯例，如果第二阶段问题不可行，我们定义 $Q(x,z) = +\infty$。这样，如果存在这样的解 $x$，第一阶段问题就会倾向于选择一个解 $x$，使得无论 $z$ 的结果如何，都存在一个可行的第二阶段决策 $y$。

我们假设第二阶段问题中的约束由 $m$ 个线性约束组成

$$r_j(z)^\top x + s_j(z)^\top y \leq t_j(z), \quad j = 1, \dots, m,$$

其中 $r_j(z), s_j(z), t_j(z)$ 如第 7 章那样线性依赖于 $z$。

### 10 两阶段问题

关于公式 (10.1)–(10.2)，有两个重要的说明：

- 第二阶段结果旁边有一个 $\Box$。它的作用是让我们自由选择要应用哪种思维方式（第 8 章和第 9 章中介绍的两种）：
  - *鲁棒优化*，我们关心第二阶段成本函数在不确定性集合 $Z$ 上的最坏情况实现。在这种情况下，第一阶段问题的目标函数变为
    $$c^\top x + \sup_{z \in Z} Q(x, z).$$
  - *随机优化*，我们关心第二阶段成本在所有可能实现上的期望值。在这种情况下，第一阶段问题的目标函数变为
    $$c^\top x + \mathbb{E}Q(x, z).$$

为此，我们当然需要一些关于 $z$ 的概率分布的信息。与第 9 章不同，我们这里不考虑“类概率”表达式，即第二阶段成本高于某个值的概率，或“类风险度量”表达式。虽然理论上这些都是有效的选择，但在实践中，它们会使问题变得过于难以求解，因此期望值是最常见的选择。

- 在第一阶段问题中，我们保持约束 $Ax \leq b$ 不受不确定性影响——我们在此假设，即使 $A$ 和 $b$ 依赖于不确定性 $z$，也已经使用第 8 章和第 9 章的技术以令人满意的方式解决了。

我们现在将考虑 [BL11] 提出的一个经典的航空公司座位分配例子，这将帮助我们理解在不同类型不确定性下，单阶段和两阶段优化之间的不同建模选择。虽然我们在这个例子中讨论的内容并不完全符合上述“纯粹”形式的两阶段优化问题，但它将帮助我们阐明，考虑不确定性通常有助于做出更好的第一阶段决策。

> **示例 10.1（具有有限需求场景的航空公司座位分配）** 以下问题改编自 [BL11] 提出的一个练习。改编包括为问题重新表述之间的一致性而更改参数，以及对具有机会约束的**样本平均近似 (SAA)** 的额外处理。

一家航空公司正在决定如何为阿姆斯特丹-布宜诺斯艾利斯航线的新飞机分配座位。这架飞机可容纳 200 名经济舱乘客。可以为头等舱座位创建一个区域，但每个头等舱座位占用两个经济舱座位的空间。也可以创建一个商务舱区域，但每个商务舱座位占用 1.5 个经济舱座位的空间。头等舱机票的利润是经济舱机票利润的三倍，而商务舱机票的利润是经济舱机票利润的两倍。一旦飞机被划分为这些座位等级，就不能更改。

航空公司知道飞机并非每个区域总是满员。航空公司最初确定了三个出现频率大致相等的场景：

1. 工作日早晚高峰交通；
2. 周末交通；
3. 工作日中午交通。

在场景 1 中，航空公司认为他们可以售出多达 20 张头等舱机票、50 张商务舱机票和 200 张经济舱机票。在场景 2 中，这些数字分别为 10、24 和 175，而在场景 3 中，分别为 6、10 和 150。表 10.1 总结了这三个场景的预测需求。

表 10.1 按场景划分的座位需求。

| 场景 | 头等舱座位 | 商务舱座位 | 经济舱座位 |
| :--- | :---: | :---: | :---: |
| (1) 工作日早晚 | 20 | 50 | 200 |
| (2) 周末 | 10 | 24 | 175 |
| (3) 工作日中午 | 6 | 10 | 150 |
| 平均值 | **12** | **28** | **175** |

航空公司的目标是最大化机票收入。出于营销目的，航空公司不会在每个区域出售超过座位数量的机票（因此，不采用超售策略）。我们进一步假设，寻求头等舱或商务舱座位的客户，如果这些座位不可用，不会被降级。

### 模型 1. 平均需求场景的确定性解

随机优化中的一个常见起点是求解确定性问题，其中未来需求固定为其均值，并计算相应的最优解。由此产生的目标函数值在 [BL11] 中被 Birge 称为*期望值问题的期望* (EEV)，或被其他人称为*均值的期望* (EVM) 解。

让我们引入三个可能等级的集合 $C$，即 $C = \{F, B, E\}$。目标函数是最大化机票收入：

$$\max_{s_c, t_c} \sum_{c \in C} r_c t_c,$$

其中 $r_c$ 是出售等级 $c \in C$ 的座位的机票收入。

令 $s_c$ 表示新飞机中安装的等级 $c \in C$ 的座位数量。令 $f_c$ 为比例因子，表示等级 $c \in C$ 中一个座位所占用的经济舱座位数量。那么，由于飞机总共可容纳 200 个经济舱座位，容量约束为

$$\sum_{c \in C} f_c s_c \leq 200.$$

令 $\mu_c$ 为等级 $c \in C$ 的座位的平均需求，令 $t_c$ 为等级 $c \in C$ 售出的机票数量。为了确保我们不会售出超过可用座位数量的机票，也不会超过需求，我们需要添加两个额外的约束：

### 10 两阶段问题

$t_c \leq s_c, \quad \forall c \in C$
$t_c \leq \mu_c, \quad \forall c \in C.$

最后，机票和座位变量都需要是非负整数，因此我们添加约束 $t, s \in \mathbb{Z}_+$。该模型可以用 Pyomo 实现如下：

```python
# scenario data
demand = pd.DataFrame(
    {
        "morning and evening": {"F": 20, "B": 50, "E": 200},
        "weekend": {"F": 10, "B": 24, "E": 175},
        "midday": {"F": 6, "B": 10, "E": 150},
    }
).T

# global revenue and seat factor data
capacity = 200
revenue_factor = pd.Series({"F": 3.0, "B": 2.0, "E": 1.0})
seat_factor = pd.Series({"F": 2.0, "B": 1.5, "E": 1.0})

def aircraft_deterministic(demand):
    m = pyo.ConcreteModel("Aircraft seat allocation - Deterministic")

    m.CLASSES = pyo.Set(initialize=demand.columns)

    # first stage variables and constraints
    m.seats = pyo.Var(m.CLASSES, domain=pyo.NonNegativeIntegers)

    @m.Constraint(m.CLASSES)
    def plane_seats(m, c):
        return sum(m.seats[c] * seat_factor[c] for c in m.CLASSES) <= capacity

    # second stage variable and constraints
    m.tickets = pyo.Var(m.CLASSES, domain=pyo.NonNegativeIntegers)

    @m.Constraint(m.CLASSES)
    def demand_limits(m, c):
        return m.tickets[c] <= demand[c].mean()

    @m.Constraint(m.CLASSES)
    def seat_limits(m, c):
        return m.tickets[c] <= m.seats[c]

    # objective
    @m.Objective(sense=pyo.maximize)
    def revenue(m):
        return sum(m.tickets[c] * revenue_factor[c] for c in m.CLASSES)

    return m

model_eev = aircraft_deterministic(demand)
SOLVER.solve(model_eev)
```

对于该模型，其解如图 10.1 所示，最优收益（以经济舱票价为单位）等于 203.33。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_290_0.png)

## 模型 2. 两阶段随机优化公式及其扩展形式

如果我们假设需求不确定，可以构建一个两阶段随机优化问题。第一阶段或“此时此地”变量 $s_c$ 与座位分配相关。由于它们依赖于实现的需求 $z$，描述售出机票数量的变量 $t_c$ 是第二阶段或追索决策变量。完整的问题公式如下：第一阶段问题是

$$\max \quad \mathbb{E}_z Q(s, z)$$
$$\text{s.t.} \quad \sum_{c \in C} f_c s_c \leq 200$$
$$s \in \mathbb{Z}_+,$$

其中 $Q(s, z)$ 是第二阶段问题的值，定义为

$$Q(s,z) := \max_{c \in C} \sum r_c t_c$$
$$\text{s.t.} \quad t_c \leq s_c, \quad \forall c \in C$$
$$\quad t_c \leq z_c, \quad \forall c \in C$$
$$\quad t \in \mathbb{Z}_+$$

鉴于假设机票需求只有有限数量 $N = |S|$ 的场景，我们可以写出上述两阶段随机优化问题的扩展形式并精确求解。为此，我们将第二阶段变量 $t_{c,s}$ 修改为同时以舱位 $c$ 和场景 $s$ 为索引。因此，期望可以用 $N$ 个场景上的平均收益来替代，即

$$\max_{s \in S} \frac{1}{N} \sum_{c \in C} r_c t_{c,s}$$

其中出现分数 $\frac{1}{N}$，是因为我们假设所有 $N$ 个场景是等可能的。第一阶段约束保持不变，而第二阶段约束则为每个场景 $s \in S$ 复制，即

$$t_{c,s} \leq s_c, \quad \forall c \in C$$
$$t_{c,s} \leq z_{c,s}, \quad \forall (c,s) \in C \times S$$

该模型的 Pyomo 实现如下：

```python
def aircraft_stochastic(demand):
    m = pyo.ConcreteModel("Aircraft seat allocation - Demand scenarios")

    m.CLASSES = pyo.Set(initialize=demand.columns)
    m.SCENARIOS = pyo.Set(initialize=demand.index)

    # first stage variables and constraints
    m.seats = pyo.Var(m.CLASSES, domain=pyo.NonNegativeIntegers)

    @m.Constraint(m.CLASSES)
    def plane_seats(m, c):
        return sum(m.seats[c] * seat_factor[c] for c in m.CLASSES) <= capacity

    # second stage variable and constraints
    m.tickets = pyo.Var(m.CLASSES, m.SCENARIOS, domain=pyo.NonNegativeIntegers)

    @m.Constraint(m.CLASSES, m.SCENARIOS)
    def demand_limits(m, c, s):
        return m.tickets[c, s] <= demand[c][s]

    @m.Constraint(m.CLASSES, m.SCENARIOS)
    def seat_limits(m, c, s):
        return m.tickets[c, s] <= m.seats[c]

    # objective
    @m.Objective(sense=pyo.maximize)
    def revenue(m):
        return sum(
            m.tickets[c, s] * revenue_factor[c] for c in m.CLASSES for s in m.SCENARIOS
        )

    return m

model_stochastic = aircraft_stochastic(demand)
SOLVER.solve(model_stochastic)
```

对于该模型，其解如图 10.2 所示，最优期望收益（以经济舱票价为单位）等于 209.33。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_292_0.png)

## 模型 3. 添加机会约束

航空公司希望为其忠诚度计划的客户提供特殊保障。具体来说，它希望以 98% 的概率满足头等舱座位的需求，以 95% 的概率满足商务舱座位的需求（针对忠诚度计划的客户）。如果头等舱乘客能购买到头等舱座位，则视为得到保障。如果商务舱乘客购买到商务舱座位或升级到头等舱座位，则视为得到保障。

假设忠诚度计划乘客的需求服从正态分布，即头等舱和商务舱分别为 $z_F \sim \mathcal{N}(\mu_F, \sigma_F^2)$ 和 $z_B \sim \mathcal{N}(\mu_B, \sigma_B^2)$，其中参数在表 10.2 中给出。为完整起见，我们也列出了经济舱乘客的参数。

表 10.2 需求分布参数。

| | $\mu$ | $\sigma$ |
|---|---|---|
| F | 12 | 4 |
| B | 28 | 8 |
| E | 175 | 20 |

我们进一步假设头等舱和商务舱座位的需求彼此独立，且与场景（一周中的时间）独立。

令 $s_F$ 为头等舱座位数，$s_B$ 为商务舱座位数。概率约束为

$\mathbb{P}(s_F \geq z_F) \geq 0.98, \quad \text{and} \quad \mathbb{P}(s_F + s_B \geq z_F + z_B) \geq 0.95.$

这些可以等价地写成线性约束，具体为

$\frac{s_F - \mu_F}{\sigma_F} \geq 2.054 \quad \text{and} \quad \frac{(s_F + s_B) - (\mu_F + \mu_B)}{\sqrt{\sigma_F^2 + \sigma_B^2}} \geq 1.645.$

对于第二个约束，我们利用了两个独立随机变量 $z_F$ 和 $z_B$ 的和服从均值为 $\mu_F + \mu_B$、方差为 $\sigma_F^2 + \sigma_B^2$ 的正态分布这一事实。

我们将这两个机会约束的等价线性对应形式添加到随机优化模型中。我们不必编写一个函数来创建全新的模型，而是可以使用先前的函数来创建模型，并使用装饰器添加这两个机会约束。

```python
from scipy.stats import norm

mu = demand.mean()
sigma = {"F": 4, "B": 16, "E": 20}

def aircraft_cc(demand, QoSF=0.98, QoSFB=0.95):
    # create two-stage stochastic model as before
    m = aircraft_stochastic(demand)

    # add equivalent counterparts of the chance constraints to the 1st
    # stage problem
    # the coefficients related the inverse CDF of the standard normal
    # are computed using the norm.ppf function

    @m.Constraint()
    def first_class(m):
        return (m.seats["F"] - mu["F"]) >= norm.ppf(QoSF) * sigma["F"]

    @m.Constraint()
    def business_class(m):
        return m.seats["F"] + m.seats["B"] - (mu["F"] + mu["B"]) >=
            norm.ppf(
                QoSFB
            ) * np.sqrt(sigma["F"] ** 2 + sigma["B"] ** 2)

    return m

model_cc = aircraft_cc(demand)
SOLVER.solve(model_cc)
```

对于该模型，其解如图 10.3 所示，最优期望收益（以经济舱票价为单位）等于 177.00。这自然低于使用模型 2 获得的收益，因为我们为头等舱和商务舱乘客预留了更多座位，旨在满足忠诚度计划乘客的高服务质量水平。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_294_0.png)

**图 10.3** 包含与忠诚度计划相关的机会约束的 $N = 3$ 个等可能场景的两阶段随机优化问题的解。

#### 10.1 两阶段鲁棒优化

在鲁棒优化（RO）的思维框架下求解两阶段问题颇具挑战，因为它试图兼顾两方面：(i) 覆盖 $Z$ 的所有可能结果，以及 (ii) 在面对各种结果 $z$ 时，使 $y$ 尽可能灵活。因此，已发展的两种方法在其中一方或另一方做出了妥协：

- 第一种方法（第 10.1.1 节）类似于第 8.4.1 节的对抗方法：它逐步构建一个有限的 $z$ 实现集合，并为每个实现及 $x$ 优化各自的决策。其期望是，包含的场景越多，$Z$ 被“覆盖”的比例就越高。
- 第二种方法（第 10.1.2 节）保持整个集合 $Z$ 不变，但将 $y$ 限制为 $z$ 的一个简单函数（实际上是一个线性函数），该函数随后与 $x$ 一起被优化。

对于这两种“简化”方法，都需要满足特定条件，我们将相应地予以介绍。

##### 10.1.1 列与约束生成（CCG）

假设我们最初不考虑整个场景集合 $Z$，而只关注一个有限的场景集合 $\bar{Z}(K) = \{z^1, \dots, z^K\} \subset Z$，并希望针对第一阶段决策 $x$ 以及给定 $\bar{Z}(K)$ 中场景下的最佳可能第二阶段决策 $y^K$ 进行优化。为此，对每个 $k$，我们构建一个独立的 $y^k$，使得待求解的问题为：

$$
\begin{aligned}
\min \quad & c^\top x + \tau \\
\text{s.t.} \quad & q^\top y^k \leq \tau, & k = 1, \dots, K \\
& Ax \leq b \\
& R(z^k)x + S(z^k)y^k \leq t(z^k), & k = 1, \dots, K \\
& x \in \mathbb{R}^{n_x} \\
& \tau \in \mathbb{R} \\
& y^k \in \mathbb{R}^{n_y} & k = 1, \dots, K.
\end{aligned}
$$

现在，将 (10.3) 的最优解记为 $\bar{x}, \bar{y}^k, \bar{\tau}$，并假设我们想确定是否存在一个场景 $z \in Z$ “未被考虑”，即存在一个实现 $z \in Z$，使得现有的 $y^k$（$k = 1, \dots, K$）中没有一个对其可行。为此，我们可以求解悲观化问题：

$$
\begin{aligned}
\max \quad & \theta \\
\text{s.t.} \quad & \theta \leq \max \left\{ \begin{array}{l}
r_1(z)^\top x + s_1(z)^\top y^k - t_1(z), \\
\vdots \\
r_m(z)^\top x + s_m(z)^\top y^k - t_m(z),
\end{array} \right\} \quad \forall k = 1, \dots, K \\
& z \in Z \\
& \theta \in \mathbb{R}.
\end{aligned}
$$

如果 (10.4) 的最优值为正，则意味着通过这种方式找到的场景 $z$ 满足：对于每个已存在的补救行动 $y$，其至少有一个约束被违反。

然而，(10.4) 的约束无法简单且精确地转化为混合整数线性优化（MILO）形式。处理这种情况有两种方式：(i) 使用一个有限（但很大）的集合 $Z$，以便可以通过简单的循环来寻找违反约束的 $z$；或者 (ii) 对于一般的 $Z$，使用大 $M$ 法对上述问题进行重构，即：

$$
\begin{aligned}
\max \quad & \theta \\
\text{s.t.} \quad & \theta \leq r_j(z)^\top x + s_j(z)^\top y^k - t_j(z) + M u_{jk}, \quad \forall j, k \\
& \sum_{j=1}^m u_{jk} \leq m - 1, \quad \forall k \\
& z \in Z \\
& \theta \in \mathbb{R} \\
& u_{jk} \in \mathbb{B}, \quad \forall j, k,
\end{aligned}
$$

其中最后一个约束的目的是确保对于每个 $k$，至少有一个约束的不等式没有被 $M$ “松弛”，从而确保原始不等式确实被违反。

CCG 算法由交替进行的两个步骤组成：针对固定且有限的 $z$ 集合进行优化，以及寻找一个新的悲观 $z$：

1.  从 $k = 1$ 和一个包含任意 $z^1 \in Z$ 的集合 $\bar{Z}(1) = \{z^1\}$ 开始。
2.  求解第 $k$ 次迭代问题 (10.3)，并将其最优解记为 $\bar{x}, \bar{y}^k$。
3.  求解第 $k$ 次迭代悲观化问题 (10.4)，并将其最优值记为 $\bar{\theta}$。如果找到一个解使得 $\bar{\theta} > 0$，则将相应的 $\bar{z}$ 添加到 $\bar{Z}$ 并返回步骤 2。否则，停止。

该算法的优点在于其概念简单，但要使其有效工作，我们需要一个求解 (10.4) 的过程。其次，我们希望所需的场景数量不必太大（这通常如此）。幸运的是，即使由于内存限制而不得不提前停止算法，所得解仍然提供了一定的鲁棒性。在第 10.4 节，我们将演示 CCG 方法的一个实现。

##### 10.1.2 决策规则

我们现在介绍一种替代方法，其中我们根据定义考虑所有 $z \in Z$，但通过将 $y$ 明确表述为 $z$ 的一个特定函数，来避免 $y$ 对 $z$ 的“最大适应性”。保持此类函数简单是合理的——特别是，线性函数是一个自然的选择：

$$y = Pz + p.$$

由 $p$ 和 $P$ 定义的这种函数的“形状”随后与决策 $x$ 一起被优化，从而有效地使问题变为单阶段问题。为了使这种方法有意义，我们将做出以下假设：

- 所有第二阶段变量 $y$ 都是连续的——确实，除非在某些非常特殊的情况下，否则无法将一般的连续决策建模为可以取任意值的参数 $z$ 的线性函数；
- 对于每个 $j = 1, \dots, m$，$s_j(z) := s_j$——确实，否则，在第二阶段问题的约束中，我们将得到形如 $s_j(z)^\top (Pz + p)$ 的项，这将使问题变得困难——我们尚未学会如何“鲁棒化”那些关于不确定参数是二次的约束。

在这些假设下，两阶段问题可以写成单阶段问题：

$$
\begin{aligned}
\min \quad & \sup_{z \in Z} c^\top x + q^\top (Pz + p) \\
\text{s.t.} \quad & Ax \leq b, \\
& r_j(z)^\top x + s_j^\top (Pz + p) \leq t_j(z), \quad \forall j = 1, \dots, m, \quad z \in Z \\
& x \in \mathbb{R}^{n_x} \\
& P \in \mathbb{R}^{n_y \times l} \\
& p \in \mathbb{R}^{n_y}.
\end{aligned}
$$

目标函数和所有约束 (i) 对于决策变量 $x, P, p$ 是线性的，(ii) 对于 $z$ 也是线性的。因此，该问题可以使用第 8 章的技术进行重构/求解。

尽管将第二阶段决策明确表述为 $z$ 的线性函数可能看起来限制性很强，但它们却出奇地强大，甚至在某些问题实例中，线性决策规则实际上是最优的。

#### 10.2 两阶段随机优化

正如我们可以用最坏情况思维求解两阶段问题（见第 10.1 节）一样，我们也可以利用关于不确定参数分布的知识。在第 9 章中，我们考虑了三种不同的方式来考虑分布知识：期望、概率和风险度量。鉴于求解两阶段问题本身的难度，考虑概率或风险度量从未真正流行起来。因此，我们在理论上将介绍的聚合第二阶段结果的唯一方式是期望，尽管我们也会在示例 10.1 的一个扩展上演示机会约束方法。

当考虑第二阶段成本函数的期望成本时，第一阶段问题的目标函数将包含一项

$$\mathbb{E}Q(x, z),$$

如果概率分布允许太多不同的实现，这将不容易优化（除非我们有一个简单的 $Q(x,z)$ 表达式和一个相对简单的 $z$ 分布——这实际上会将我们置于第 9.2 节的设定中）。

假设随机性由一个包含 $d$ 个独立随机分量的随机向量 $z$ 描述，每个分量只有三种可能的实现。在这种情况下，场景总数将是 $3^d$，因此随着 $d$ 呈指数增长，这对数值求解构成了挑战。当向量 $z$（或仅其部分分量）具有连续分布时，情况会变得更糟。

在这两种情况下（有限但非常大的场景集或连续分布），一种常见的方法是通过模拟将场景集缩减到可管理的大小。如果 $z$ 具有连续分布，我们本质上是通过随机抽样的足够多的场景来近似其分布。假设我们生成了随机向量 $z$ 的 $N$ 个独立样本 $z^1, z^2, \dots, z^N$（或者我们拥有相同大小的 $z$ 历史数据）。然后我们可以“假装”这些是 $z$ 所有可用的场景，并求解问题

$$\min \quad c^\top x + \frac{1}{N} \sum_{j=1}^N q^\top y^j \tag{10.6}$$

$$\text{s.t.} \quad Ax \leq b$$
$$\quad \quad R(z^j)x + S(z^j)y^j \leq t(z^j), \quad \forall j = 1, \dots, N$$
$$\quad \quad x \in \mathbb{R}^{n_x}$$
$$\quad \quad y^j \in \mathbb{R}^{n_y}, \quad \quad \quad \quad \quad \quad \quad \forall j = 1, \dots, N,$$

其中我们认为这些“抽样场景”是等概率的，即我们取它们的似然度为 $p_i = \frac{1}{N}$，其中 $i = 1, \dots, N$（当我们有固定数量的场景时，情况不一定如此）。这种求解策略称为 SAA 方法（参见第 9.2.2 节）。

请注意，扩展形式 (10.6) 在理论上是“容易”求解的，因为它是一个混合整数线性规划（MILO）。然而，对于大规模问题，为了使其既精确又能代表真实分布 $\mathbb{P}$ 所需的样本量 $N$ 可能很大，直接求解 (10.6) 可能会困难到“一次就卡住”。因此，人们开发了巧妙的方法，称为**分解算法**，这些算法利用了对于固定的 $x$，第二阶段问题可以针对每个 $z^j$ 并行求解这一事实。这种方法的一个例子是 $L$ 形算法；例如，参见 [BL11]。

使用 SAA 方法，我们只是在近似实际两阶段问题的值，但理论结果（参见 [SDR14, 第 5 章]）表明，随着样本量 $N$ 的增加，这种近似变得越来越精确。

由于示例 10.1 中提出的第二个模型本质上已经是 SAA 方法在两阶段设定中最小化期望目标函数值的实现，因此在下文中，我们提议快速了解 SAA 如何也能用于处理具有相关不确定参数的两阶段设定中的机会约束。

## 示例 10.2（具有相关连续需求的航空公司座位分配）

再次考虑示例 10.1 中的航空公司座位分配问题。现在让我们超越只有三个等可能场景的简化假设，考虑需求由随机向量 $(z_F, z_B, z_E)$ 描述的情况，其中 $z_c$ 是 $c \in C$ 类座位的需求。具体来说，我们假设三类别的机票需求由一个三维多元正态分布 $z$ 捕获，其均值为 $\mu = (\mu_F, \mu_B, \mu_E)$，方差为 $(\sigma_F^2, \sigma_B^2, \sigma_E^2)$（如表 10.2 所示），协方差矩阵为

$$\Sigma = \begin{pmatrix} \sigma_F^2 & \rho_{FB}\sigma_F\sigma_B & \rho_{FE}\sigma_F\sigma_E \\ \rho_{BF}\sigma_B\sigma_F & \sigma_B^2 & \rho_{BE}\sigma_B\sigma_E \\ \rho_{EF}\sigma_E\sigma_F & \rho_{EB}\sigma_E\sigma_B & \sigma_E^2 \end{pmatrix}.$$

我们假设 $\rho_{FB} = 0.6$，$\rho_{BE} = 0.4$，$\rho_{FE} = 0.2$。

请注意，我们使用连续随机变量对每个类别的需求进行建模，这是对现实世界的简化，因为机票需求始终是一个离散的非负数。因此，我们将所有获得的随机数向下取整。

然而，由于场景数量不再是有限的，我们无法精确求解该问题。相反，我们可以使用 SAA 方法来近似目标函数中出现的期望值。SAA 的第一步是生成一组 $N$ 个场景 $(z_{F,s}, z_{B,s}, z_{E,s})$，其中 $s = 1, \dots, N$。我们可以通过从具有给定均值和方差的正态分布中抽样来实现这一点。

然后我们使用生成的 $N = 1000$ 个场景求解随机问题。请注意，我们可以通过使用不同的数据框作为参数调用先前定义的函数 `airline_stochastic` 来求解模型。

```python
# sample size
N = 1000

# define the mean mu and standard deviation sigma of the demand for each class
mu = demand.mean()
sigma = {"F": 4, "B": 16, "E": 20}
classes = demand.columns

# correlation matrix
P = np.array([[1, 0.6, 0.2], [0.6, 1, 0.4], [0.2, 0.4, 1]])

# take P to be the identity matrix to obtain uncorrelated demand
# P = np.eye(3)

# build covariance matrix from covariances and correlations
s = np.array(list(sigma.values()))
S = np.diag(s) @ P @ np.diag(s)

# generate N samples, round each demand entry to nearest integer,
# and correct non-negative values
seed = 0
rng = np.random.default_rng(seed)
samples = rng.multivariate_normal(list(mu), S, N).round()
demand_saa = pd.DataFrame(samples, columns=classes)
demand_saa[demand_saa < 0] = 0

# find an approximate solution of the stochastic model using the SAA method
model_saa = aircraft_stochastic(demand_saa)
SOLVER.solve(model_saa)
```

对于此模型，样本的统计特性和相关性如图 10.4 所示，最优期望收益（以经济舱票价为单位）等于 210.43。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_300_0.png)

## 使用 SAA 处理相关需求情况下的机会约束

示例 10.1 中模型 3 所使用的机会约束的线性对应形式是在假设头等舱和商务舱旅行需求独立正态分布的情况下推导出来的。当需求场景从相关分布中抽样时，此假设不再成立。

最终模型通过使用两个显式跟踪未满足需求的线性约束来近似机会约束，从而替代了机会约束。为此，我们引入了两组新的整数变量 $y_s$ 和 $w_s$ 以及一个大 $M$ 常数，并使用第 3.2 节中解释的方法，用从样本中获得的经验分布来近似真实的多元分布。

第一阶段保持不变，第二阶段的目标值也保持不变。调整后的第二阶段约束为：

$$t_c \le s_c, \quad \forall c \in C$$
$$t_c \le z_{c,s}, \quad \forall (c,s) \in C \times S$$
$$s_F + M y_s \ge z_{F,s}, \quad \forall s \in S$$
$$s_F + s_B + M w_s \ge z_{F,s} + z_{B,s}, \quad \forall s \in S$$
$$\frac{1}{N} \sum_{s \in S} y_s \le 1 - 0.98$$
$$\frac{1}{N} \sum_{s \in S} w_s \le 1 - 0.95,$$

其中 $y_s$ 和 $w_s$ 是二元变量，表示不满足航空公司对头等舱和商务舱乘客忠诚度计划要求的场景。

在以下代码中，我们实现并求解这个新模型：

```python
# define big M constant for chance constraints MILO counterparts
bigM = 100

def aircraft_final(demand):
    m = pyo.ConcreteModel("Aircraft seat allocation - Correlated demand")

    m.CLASSES = pyo.Set(initialize=demand.columns)
    m.SCENARIOS = pyo.Set(initialize=demand.index)

    # first stage variables and constraints
    m.seats = pyo.Var(m.CLASSES, domain=pyo.NonNegativeIntegers)

    @m.Constraint(m.CLASSES)
    def plane_seats(m, c):
        return sum(m.seats[c] * seat_factor[c] for c in m.CLASSES) <= capacity

    # second stage variable and constraints
    m.tickets = pyo.Var(m.CLASSES, m.SCENARIOS, domain=pyo.NonNegativeIntegers)
```

#### 10.2 两阶段随机优化

```python
m.first_class = pyo.Var(m.SCENARIOS, domain=pyo.Binary)
m.business_class = pyo.Var(m.SCENARIOS, domain=pyo.Binary)

@m.Constraint(m.CLASSES, m.SCENARIOS)
def demand_limits(m, c, s):
    return m.tickets[c, s] <= demand[c][s]

@m.Constraint(m.CLASSES, m.SCENARIOS)
def seat_limits(m, c, s):
    return m.tickets[c, s] <= m.seats[c]

@m.Constraint(m.SCENARIOS)
def first_class_loyalty(m, s):
    return m.seats["F"] + bigM * m.first_class[s] >= demand["F"][s]

@m.Constraint()
def first_class_loyalty_rate(m):
    return sum(m.first_class[s] for s in m.SCENARIOS) <= 0.02 * len(m.SCENARIOS)

@m.Constraint(m.SCENARIOS)
def business_class_loyalty(m, s):
    return (
        m.seats["F"] + m.seats["B"] + bigM * m.business_class[s]
        >= demand["B"][s] + demand["F"][s]
    )

@m.Constraint()
def business_class_loyalty_rate(m):
    return sum(m.business_class[s] for s in m.SCENARIOS) <= 0.05 * len(m.SCENARIOS)

# objective
@m.Objective(sense=pyo.maximize)
def revenue(m):
    return sum(
        m.tickets[c, s] * revenue_factor[c] for c in m.CLASSES for s in m.SCENARIOS
    )

return m

model = aircraft_final(demand_saa)
SOLVER.solve(model)
```

对于此模型，期望收益（以经济舱票价为单位）等于177.05。这自然低于之前获得的收益，因为我们为头等舱和商务舱乘客预留了更多座位，旨在满足忠诚度计划乘客的高质量服务要求。

#### 10.3 扩展到更多时间阶段

通常，多阶段优化可以跨越任意多的时间阶段：

$x_1 \rightarrow z_1 \rightarrow x_2 \rightarrow z_2 \rightarrow \cdots$
决策 不确定性 已知 决策 不确定性 已知

然而，出于许多实际目的，仅将规划范围划分为两个阶段就足够了：当前阶段，称为*第一阶段*，实施“现在决策”；未来阶段，称为*第二阶段*，实施“等待决策”，这些决策将在一些不确定性变得已知后实施。

为什么两阶段框架就足够了？实际上，一旦“现在决策”实施，我们进入下一个时间阶段，其中一些信息变得已知，我们就可以建立一个新的优化问题。在这个问题中，时间段1的决策成为“现在决策”，所有剩余的决策成为“等待决策”。这种方法是一种标准实践，称为**移动/滚动时域优化**，如图10.5所示，其中变量 $x_i$ 描述阶段 $i$ 的决策，$z_i$ 是阶段 $i$ 后揭示的不确定参数。

在轴上方，我们描绘了一个“梦想优化问题”，如果整个时间范围的所有信息都已提前知道，就可以解决这个问题。然而，解决这样的问题很困难，原因有二：

- 信息通常越远越不确定；
- 跨越整个范围的问题规模会太大。

因此，通常的做法如时间轴下方所示。在每个时间段，只解决一个有限规模的两阶段问题，它不超出当前步骤的下一步。

在第一阶段决策实施并观察到不确定性后，建立一个新的小型两阶段问题版本（不同版本用决策变量旁边的不同括号上标表示，如 $x_1^{(1)}$），然后重复此过程。这样，每个时间阶段解决的问题规模保持较小，而每个新实施的决策都适应刚刚观察到的信息。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_303_0.png)

#### 10.4 一个完整示例：两阶段生产规划

再次考虑第1.1节的生产规划问题，其中一家小型初创公司宣布了两种型号 $U$ 和 $V$ 的初始生产。为完整起见，我们首先回顾问题设置，然后引入额外的不确定性层：

- 型号 $U$ 是价格较高的版本，需要10单位原材料。人工需求估计为1小时人工A和2小时人工B。型号 $U$ 将以每单位270美元的价格出售。
- 型号 $V$ 需要9单位相同原材料，估计需要1小时人工A和1小时人工B。型号 $V$ 以每单位210美元的价格出售，需求无限。
- 生产前的营销活动提供型号 $U$ 的保证交付，以换取定金。最初预计此类订单数量为20单位。由于价格较高，型号 $U$ 的需求有限，因此生产不超过40单位。
- 原材料成本为每单位10美元。原材料交货周期长，必须现在订购。未使用的原材料没有废料价值。
- 根据当前人员配置，有80小时人工A可用，成本为每小时50美元，100小时人工B可用，成本为每小时40美元。
- 公司直到生产开始才能准确知道生产每种产品所需的人工。估计每单位生产所需的人工A和人工B可能分别偏差15%和25%。此外，型号 $U$ 的定金需求量存在不确定性——它可能与名义值20相差最多25%，上下浮动。然而，预计这些参数中最多有两个会受到其最大扰动。

公司的首席运营官（COO）必须在没有关于制造型号所需人工的完整信息或生产前营销活动结果知识的情况下，决定现在订购多少原材料。如果COO现在订购太多，原材料将被浪费。如果COO订购太少，将失去利润机会。无论哪种情况，实现的利润都将低于潜在利润。如何做出最佳决策？

### 问题描述

问题具有清晰的两阶段结构：原材料的订购必须在未知需求被观察到和人工需求已知之前完成。然而，关于两种型号生产数量的决策可以在完全了解不确定性的情况下做出。

关于不确定性本身，除了相应参数可能取的值集外，没有给出其他信息：

### 10 两阶段问题

- $z_A$：生产每单位产品所需人工A数量的相对不确定性；
- $z_B$：生产每单位产品所需人工B数量的相对不确定性；
- $z_D$：产品 $U$ 初始订单数量的不确定性，

其中：

$|z_A| \le 0.15$ & $\pm 15\%$ 人工A的不确定性
$|z_B| \le 0.25$ & $\pm 25\%$ 人工B的不确定性
$|z_D| \le 0.25$ & $U$ 初始订单的 $25\%$ 不确定性

并且其中最多有两个达到其最大偏差，可以表述为以下预算约束：

$$\frac{|z_A|}{0.15} + \frac{|z_B|}{0.25} + \frac{|z_D|}{0.25} \le 2.$$

让我们看看这些参数 $z_A$ 和 $z_B$ 如何影响问题。从销售价格中减去未知人工成本后，每种设备的单位利润为：

$$P_U = 270 - 50(1 + z_A) - 80(1 + z_B) - 100 \implies P_U \in [2.5, 57.5]$$
$$P_V = 210 - 50(1 + z_A) - 40(1 + z_B) - 90 \implies P_V \in [12.5, 47.5].$$

事先不清楚哪种产品更有利可图。考虑到产品 $U$ 预购需求的额外不确定性，无法提前确定不确定性 $z_A, z_B, z_D$ 对此问题的最坏情况结果。

由于我们没有关于不确定参数底层概率分布的信息，一种自然的方法是以最坏情况公式来解决这个问题。然而，为完整起见，我们也研究如果 $(z_A, z_B, z_D)$ 的每个实现概率相等，最优解会是什么样子。

### 两阶段问题公式

我们建立鲁棒优化问题，目标是在约束和不确定性下最大化最坏情况利润，如下所示：

$$\max_{x} \quad -10x + \inf_{z \in Z} Q(x, z)$$
$$\text{s.t.} \quad x \ge 0,$$

其中 $x$ 是订购的原材料数量，不确定性 $z = (z_A, z_B, z_D)$ 由下式给出

$$Z = \left\{ z \in \mathbb{R}^3 : |z_A| \le 0.15, |z_B|, |z_D| \le 0.25, \frac{|z_A|}{0.15} + \frac{|z_B|}{0.25} + \frac{|z_D|}{0.25} \le 2 \right\}.$$

$Q(x, z)$ 是第二阶段利润，定义为以下问题的最优值

$$Q(x, z) = \min_{y} \quad y_3$$
$$\text{s.t.} \quad (140 - 50z_A - 80z_B)y_1 + (120 - 50z_A - 40z_B)y_2 \ge y_3$$
$$y_1 \ge 20(1 + z_D)$$
$$y_2 \le 40$$

## 10.4 一个完整示例

$$
(1 + z_A)y_1 + (1 + z_B)y_2 \leq 80
$$
$$
2(1 + z_A)y_1 + (1 + z_B)y_2 \leq 100
$$
$$
-x + 10y_1 + 9y_2 \leq 0
$$
$$
y_1, y_2, y_3 \geq 0.
$$

额外的决策变量 $y_3$ 旨在使第二阶段问题的目标函数不受不确定性影响。显然，$x$ 在这里扮演第一阶段变量的角色，而 $y_1, y_2, y_3$ 是第二阶段变量。与我们教材的符号保持一致，我们可以将问题数据表述为

$$
\boldsymbol{x} = (x), \boldsymbol{y} = \begin{pmatrix} y_1 \\ y_2 \\ y_3 \end{pmatrix}, \boldsymbol{z} = \begin{pmatrix} z_A \\ z_B \\ z_D \end{pmatrix}.
$$

最后，我们使用本章开头使用的相同符号，将数据矩阵定义为不确定性的函数：

$$
c = (-10), \boldsymbol{q} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}, R(\boldsymbol{z}) = \begin{pmatrix} 0 \\ 0 \\ 0 \\ -1 \end{pmatrix}, \boldsymbol{t}(\boldsymbol{z}) = \begin{pmatrix} 0 \\ -20(1 + z_D) \\ 80 \\ 100 \\ x \end{pmatrix}
$$

$$
S(\boldsymbol{z}) = \begin{pmatrix} -(140 - 50z_A - 80z_B) & -(120 - 50z_A - 40z_B) & 1 \\ 1 & 0 & 0 \\ 1 + z_A & 1 + z_A & 0 \\ 2(1 + z_B) & 1 + z_B & 0 \\ 10 & 9 & 0 \end{pmatrix}.
$$

## 使用抽样场景求解鲁棒问题

如果我们确实关心的是最坏情况下的利润，那么如何求解这样的两阶段问题呢？请注意，矩阵 $S(\boldsymbol{z})$ 依赖于 $\boldsymbol{z}$，因此我们无法轻易地将第二阶段决策表述为 $\boldsymbol{z}$ 的线性函数（线性决策规则）。然而，我们可以生成一个包含 $N$ 个场景的有限列表，并求解一个在该场景集合上最大化最坏情况利润的问题：

$$
\max \quad \boldsymbol{c}^\top \boldsymbol{x} + \tau
$$
$$
\text{s.t.} \quad \boldsymbol{q}^\top \boldsymbol{y}^j \geq \tau, \quad j = 1, \dots, N
$$
$$
\quad \quad R(\boldsymbol{z}^j)\boldsymbol{x} + S(\boldsymbol{z}^j)\boldsymbol{y}^j \leq \boldsymbol{t}(\boldsymbol{z}^j), \quad j = 1, \dots, N
$$
$$
\quad \quad \boldsymbol{x}, \boldsymbol{y}^1, \dots, \boldsymbol{y}^N, \tau \geq 0.
$$

然后，我们从给定的不确定性集合中均匀随机抽样，生成 $N = 1000$ 个场景。接着，我们求解标称问题（输入一个参数为标称值的单一场景）和使用 $N = 1000$ 个样本的鲁棒问题。

### 10 两阶段问题

```python
# 在给定集合中均匀抽样随机变量 z_A, z_B, z_D
def z_sample(seed):
    rng = np.random.default_rng(seed)
    while True:
        sample = {
            "z_A": 0.15 * rng.uniform(low=-1, high=1),
            "z_B": 0.25 * rng.uniform(low=-1, high=1),
            "z_D": 0.25 * rng.uniform(low=-1, high=1),
        }
        if (
            abs(sample["z_A"]) / 0.15
            + abs(sample["z_B"]) / 0.25
            + abs(sample["z_D"]) / 0.25
            <= 2
        ):
            break
    return sample
```

```python
# 获取随机变量 z_A, z_B, z_D 的 1000 个实现值的样本
N = 1000
Z = [z_sample(j) for j in range(N)]
```

```python
# 使用抽样实现值求解鲁棒问题的函数
def max_min_profit(model_params, Z):
    m = pyo.ConcreteModel("Worst case problem")

    # 第一阶段变量
    c, q, *_ = model_params()

    m.I = pyo.Set(initialize=c.keys())
    m.J = pyo.Set(initialize=q.keys())

    m.x = pyo.Var(m.I, domain=pyo.NonNegativeReals)
    m.tau = pyo.Var()

    m.SCENARIOS = pyo.Set(initialize=range(len(Z)))

    @m.Block(m.SCENARIOS)
    def scenario(b, s):
        # 获取该场景的模型参数
        _, q, R, S, t = model_params(**Z[s])

        # 第二阶段变量
        b.y = pyo.Var(b.model().J, domain=pyo.NonNegativeReals)

        @b.Constraint()
        def stage_net_profit(b):
            return b.y["y3"] >= b.model().tau

        @b.Constraint(S.keys())
        def model_constraints(b, k):
            return (
                sum(R[k][i] * b.model().x[i] for i in b.model().I)
                + sum(S[k][j] * b.y[j] for j in b.model().J)
                <= t[k]
            )

    # 最坏情况利润
    @m.Objective(sense=pyo.maximize)
    def worst_case_profit(m):
        return sum(c[i] * m.x[i] for i in m.I) + m.tau

    return m

# 求解标称问题
m = max_min_profit(model_params, [{"z_A": 0, "z_B": 0, "z_D": 0}])
SOLVER.solve(m)

# 使用抽样实现值求解鲁棒问题
m = max_min_profit(model_params, Z)
SOLVER.solve(m)
```

使用不确定参数的标称值，最优解为 $x^* = 740.00$，最优利润为 2600.00。对于基于 1000 个抽样场景计算的最坏情况利润优化，最优原材料订购量为 $x^* = 547.81$，最坏情况利润为 883.04。

## 使用 SAA 进行平均情况优化

我们可能不关心最坏情况利润，而是希望优化平均情况利润，假设不确定性集合中的每个场景都是等可能的。在这种情况下，我们可以使用与之前相同的 $N = 1000$ 个样本，通过 SAA 方法来近似最优解。我们正在实现的相应优化模型是

$$
\max \quad c^T x + \frac{1}{N} \sum_{j=1}^N q^T y^j
$$
$$
\text{s.t.} \quad Ax \leq b
$$
$$
\quad R(z^j)x + S(z^j)y^j \leq t(z^j), \quad j = 1, \dots, N
$$
$$
\quad x, y^1, \dots, y^N, \tau \geq 0.
$$

```python
def max_avg_profit(model_params, Z):
    m = pyo.ConcreteModel("Average case problem (using SAA)")

    # 第一阶段变量
    c, *_ = model_params()

    m.I = pyo.Set(initialize=c.keys())
    m.x = pyo.Var(m.I, domain=pyo.NonNegativeReals)

    m.SCENARIOS = pyo.Set(initialize=range(len(Z)))

    @m.Block(m.SCENARIOS)
    def scenario(b, s):
        # 获取该场景的模型参数
        _, q, R, S, t = model_params(**Z[s])

        # 第二阶段变量
        b.y = pyo.Var(q.keys(), domain=pyo.NonNegativeReals)

        @b.Constraint(S.keys())
        def model_constraints(b, k):
            return (
                sum(R[k][i] * b.model().x[i] for i in m.I)
                + sum(S[k][j] * b.y[j] for j in q.keys())
                <= t[k]
            )

    # 平均利润
    @m.Objective(sense=pyo.maximize)
    def avg_profit(m):
        return sum(c[i] * m.x[i] for i in m.I) + sum(
            m.scenario[s].y["y3"] for s in m.SCENARIOS
        ) / len(m.SCENARIOS)

    return m

m = max_avg_profit(model_params, Z)
SOLVER.solve(m)

# 将每个场景的利润实现值存储到 numpy 数组中
avg_case_ps = np.zeros(len(Z))

for s in range(len(Z)):
    _, q, R, S, t = model_params(**Z[s])
    avg_case_ps[s] = sum(c[i] * m.x[i]() for i in m.I) + \
        m.scenario[s].y["y3"]()
```

对于这个模型，最优原材料订购量变为 $x^* = 637.08$，平均利润为 2305.93。

当然，这只是通过观察第一阶段决策来比较这两种方法。人们也可能对以下两个量感兴趣：

- 鲁棒解的最优订购决策的“平均情况性能”——要找到这个值，需要固定这个第一阶段决策，然后对每个抽样场景优化第二阶段决策，最后取其成本的平均值。

- 鲁棒解的最优订购决策的“最坏情况性能”——要找到这个值，需要使用一个类似于我们用来求解鲁棒解的函数，但将第一阶段决策固定为从随机解中获得的那个。

事实证明，具有鲁棒思维的第一阶段解 $x^* = 547.81$ 的最坏情况性能为 883.04，平均性能为 2140.78。另一方面，具有平均思维的第一阶段解 $x^* = 637.08$ 的最坏情况性能为 $-9.63$，平均性能为 2305.93。因此，这里存在一个*权衡*：有些解在平均情况下表现良好，但在情况非常糟糕时表现不佳，反之亦然；参见图 10.6 中的直方图。

我们观察到的是一个非常典型的模式：鲁棒解的“值范围”更窄，无论是在最好情况还是最坏情况下都是如此，因此它提供了更稳定的利润关系。然而，这是以在“平均”场景下性能较差为代价的。每当您需要在不确定性下求解问题，并且不确定应该优化最坏情况还是平均情况性能时，您都可以预期会经常观察到这种现象。权衡的程度可以帮助您做出正确的决策。

## *用于鲁棒解的列与约束生成*

我们现在回到尝试求解最坏情况解的问题。之前那种抽样大量场景并求解最大-最小优化问题的方法的缺点是，它需要很多场景才能合理地确保我们覆盖了 $z$ 的大多数极端结果。这正是 CCG 算法旨在解决的问题。

缓解风险——其核心思想是逐步构建一个“不利”情景列表，并最终希望以远少于1000个问题副本的方式来解决问题。

在CCG的悲观化步骤中，对于一组$k$个实现，我们已求解了以下问题：

```
max $c^T x + \tau$
s.t. $q^T y^j \geq \tau$, $j = 1, \dots, k$
$R(z^j)x + S(z^j)y^j \leq t(z^j)$, $j = 1, \dots, k$
$x, y^1, \dots, y^k, \tau \geq 0$
```

我们希望找到一个新的实现$z$，使得对于每个$j$，约束系统

```
$R(z)\bar{x} + S(z)\bar{y}^j \leq t(z)$
```

中至少有一行被违反。如果我们展开每一行中的项，并将约束重写为更易于理解的、关于$z_A$、$z_B$、$z_D$的约束形式，那么对于每个$i$，以下四个条件中至少有一个必须成立：

```
$(50\bar{y}_1^i + 50\bar{y}_2^i)z_A + (80\bar{y}_1^i + 40\bar{y}_2^i)z_B > -\bar{y}_3^i + 140\bar{y}_1^i + 120\bar{y}_2^i$ (利润)
$20z_D > \bar{y}_1^i - 20$ (需求)
$(\bar{y}_1^i + \bar{y}_2^i)z_A > 80 - \bar{y}_1^i - \bar{y}_2^i$ (劳动力 A)
$(2\bar{y}_1^i + \bar{y}_2^i)z_B > 100 - 2\bar{y}_1^i - \bar{y}_2^i$ (劳动力 B)。
```

使用一个足够大的数$M$和每个条件对应的二进制变量$u_{ik} \in \mathbb{B}$，我们可以将搜索不可行情景的问题表述为：

```
max $\theta$
s.t. $(50\bar{y}_1^i + 50\bar{y}_2^i)z_A + (80\bar{y}_1^i + 40\bar{y}_2^i)z_B - \theta \geq -\bar{y}_3^i + 140\bar{y}_1^i + 120\bar{y}_2^i - Mu_{i1}$, $\forall j$
$20z_D - \theta \geq \bar{y}_1^i - 20 - Mu_{i2}$, $\forall j$
$(\bar{y}_1^i + \bar{y}_2^i)z_A - \theta \geq 80 - \bar{y}_1^i - \bar{y}_2^i - Mu_{i3}$, $\forall j$
$(2\bar{y}_1^i + \bar{y}_2^i)z_B - \theta \geq 100 - 2\bar{y}_1^i - \bar{y}_2^i - Mu_{i4}$, $\forall j$
$\sum_{k=1}^4 u_{ik} \leq 3$, $\forall j$
$\theta \geq 0$
$z \in Z$
$u_{jk} \in \mathbb{B}$, $\forall j, k$。
```

这可以在Pyomo中实现，如下所示。请注意，为了增加灵活性，悲观化问题包含了参数偏差的最大值和一个不确定性预算$\Gamma$。

检查实现可以发现，我们寻找的是那些只会使第二阶段问题的“可行性”约束被违反的情景$z$，而不考虑与“利润相关”的代理约束。这样做的原因是（可能）加速CCG的收敛——利润约束无论如何都会被处理，因为变量$y_3$可以针对每个新生成的$z^i$和每个新生成的主问题解自由调整。同时，我们消除了迭代构建一个仅违反所有$i$的利润约束、而不会实际损害生产计划可行性的情景列表$z$的风险。

我们设定了50次迭代的硬性限制，并决定当悲观化子问题的最优值小于0.1时停止算法（考虑到劳动力可用性数值在80和100的数量级，且购买的原材料数量也预计在数百左右，与最优利润相当，0.1的约束违反量似乎“可接受地小”）。

```
# 创建必要数据结构的辅助函数
def subproblem_params(dec):
    Left = {
        "demand": {"z_A": 0, "z_B": 0, "z_D": 20},
        "profit": {
            "z_A": (50 * dec["y1"] + 50 * dec["y2"]),
            "z_B": (80 * dec["y1"] + 40 * dec["y2"]),
            "z_D": 0,
        },
        "labor A": {"z_A": dec["y1"] + dec["y2"], "z_B": 0, "z_D": 0},
        "labor B": {"z_A": 0, "z_B": 2 * dec["y1"] + dec["y2"], "z_D": 0},
    }

    Right = {
        "demand": dec["y1"] - 20,
        "profit": 140 * dec["y1"] + 120 * dec["y2"] - dec["y3"],
        "labor A": 80 - dec["y1"] - dec["y2"],
        "labor B": 100 - 2 * dec["y1"] - dec["y2"],
    }

    return Left, Right

# 在CCG算法的每一步求解的悲观化问题
def pessimization_problem(
    subproblem_params,
    master_solution,
    z_A_max=0.15,
    z_B_max=0.25,
    z_D_max=0.5,
    Gamma=2,
):
    # 初始定义
    m = pyo.ConcreteModel()
    big_M = 1000

    L, R = subproblem_params(master_solution[0])

    # 变量的索引
    m.Z_INDICES = pyo.Set(initialize=["z_A", "z_B", "z_D"])

    # 情景的索引
    m.SCENARIOS = pyo.Set(initialize=range(len(master_solution)))

    m.z = pyo.Var(m.Z_INDICES, domain=pyo.Reals)
    m.z_abs = pyo.Var(m.Z_INDICES, domain=pyo.NonNegativeReals)

    m.theta = pyo.Var(domain=pyo.Reals)

    # 对z本身的约束
    m.A_ub = pyo.Constraint(expr=m.z["z_A"] <= z_A_max)
    m.A_lb = pyo.Constraint(expr=-m.z["z_A"] <= z_A_max)
    m.A_abs = pyo.Constraint(expr=m.z["z_A"] <= m.z_abs["z_A"])

    m.B_lb = pyo.Constraint(expr=m.z["z_B"] <= z_B_max)
    m.B_ub = pyo.Constraint(expr=-m.z["z_B"] <= z_B_max)
    m.B_abs = pyo.Constraint(expr=m.z["z_B"] <= m.z_abs["z_B"])

    m.D_lb = pyo.Constraint(expr=m.z["z_D"] <= z_D_max)
    m.D_ub = pyo.Constraint(expr=-m.z["z_D"] <= z_D_max)
    m.D_abs = pyo.Constraint(expr=m.z["z_D"] <= m.z_abs["z_D"])

    m.z_budget = pyo.Constraint(
        expr=m.z_abs["z_A"] / z_A_max
        + m.z_abs["z_B"] / z_B_max
        + m.z_abs["z_D"] / z_D_max
        <= Gamma
    )

    # bounds = {"z_A": (-0.15, 0.15),"z_B": (-0.25, 0.25), "z_D": (-0.5, 0.5)}

    # 约束违反：分块处理
    @m.Block(m.SCENARIOS)
    def scenario(b, s):
        # 获取该情景的模型参数
        L, R = subproblem_params(master_solution[s])

        # 第二阶段变量
        b.u = pyo.Var(L.keys(), domain=pyo.Binary)

        # 加速CCG收敛的技巧
        @b.Constraint()
        def at_least_one_violated(b):
            # 只关心与“实际”约束相关的违反，不关心利润约束
            return sum(b.u[k] for k in L.keys() if k != "profit") <= len(L.keys()) - 2

        @b.Constraint(L.keys())
        def model_constraints(b, k):
            return (
                sum(L[k][i] * b.model().z[i] for i in b.model().Z_INDICES)
                - b.model().theta
                >= R[k] - b.u[k] * big_M
            )

    # 最坏情况利润
    @m.Objective(sense=pyo.maximize)
    def max_violation(m):
        return m.theta

    return m

# 设置CCG过程的参数
ccg_converged = False
stopping_precision = 0.1
max_iterations = 50
ccg_iterations = 0

# 初始化空情景 - 无扰动
Z = [{"z_A": 0, "z_B": 0, "z_D": 0}]

while (not ccg_converged) and (ccg_iterations < max_iterations):
    # 构建并求解主问题
    m = max_min_profit(model_params, Z)
    SOLVER.solve(m)

    # 将主问题的数据导出到字典列表中
    c, q, *_ = model_params()

    master_solution = []

    print(f"\nIteration #{ccg_iterations}")

    for s in range(len(Z)):
        single_solution = {}

        for x_key in c.keys():
            single_solution[x_key] = m.x[x_key]()

        for y_key in q.keys():
            single_solution[y_key] = m.scenario[s].y[y_key]()

        master_solution.append(single_solution)

    print(f'Current solution: x = {master_solution[0]["x"]:.2f}')

    # 悲观化
    m = pessimization_problem(subproblem_params, master_solution, 0.15, 0.25, 0.25, 2)
    SOLVER.solve(m)
    theta_opt, z_A, z_B, z_D = m.theta(), m.z["z_A"](), m.z["z_B"](), m.z["z_D"]()

    # 如果悲观化没有产生违反，则停止该过程，
    # 否则添加一个情景并重复
    if theta_opt < stopping_precision:
        print("No violation found. Stopping the procedure.")
        ccg_converged = True
    else:
        print(f"Violation found: z_A = {z_A:4.2f}, z_B = {z_B:4.2f}, z_D = {z_D:4.2f}")
        print(f"Constraint violation: {theta_opt:6.2f}")
        Z.append({"z_A": z_A, "z_B": z_B, "z_D": z_D})

    ccg_iterations += 1
```

表10.3显示，仅需四次迭代，而非1000个情景，就能得到一个“几乎”鲁棒的解，其第一阶段决策与第一种情况基本相同。

因此，仅在需要时且如果需要时才生成情景是值得的。这种“延迟生成情景”的原则在大规模优化的许多领域都有应用，不仅在鲁棒性背景下，甚至在确定性问题中也是如此，后者被称为**列生成**，但本书不作讨论。

#### 10.5 一个完整示例：带补救行动的最优潮流问题

在这个例子中，我们说明了线性决策规则思想在两阶段最优潮流问题中的应用。在该问题中，传统发电机的功率必须自动调整，以平衡可再生能源输入变化导致的能量盈余/短缺。

我们考虑OPF问题的一个变体，其中每个传统发电机$i$提前承诺生产由OPF问题确定的特定能量$p_i$，假设所有太阳能电池板和风力涡轮机的可再生能源产量将

表10.3 *CCG过程迭代总结。*

| 迭代次数 | 当前解 | 发现的违反 | 约束违反量 |
| :--- | :--- | :--- | :--- |
| 0 | 740.00 | $z_A = 0.00, z_B = 0.25, z_D = -0.25$ | 25.00 |
| 1 | 600.00 | $z_A = 0.00, z_B = 0.10, z_D = 0.25$ | 10.00 |
| 2 | 600.00 | $z_A = 0.02, z_B = 0.21, z_D = 0.25$ | 10.00 |
| 3 | 547.14 | $z_A = -0.15, z_B = 0.25, z_D = 0.17$ | 3.31 |
| 4 | 547.14 | 未发现违反 | - |

## 10.5 一个完整示例

应等于预测值，也记为 $\bar{p}_j$。然而，发电机 $j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}$ 的可再生能源输出会偏离其预测值，偏差量为 $\Delta_j$，从而导致发电量为

$$p_j = \bar{p}_j + \Delta_j, \quad j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}.$$

因此，常规发电机需要采取**补救行动**以确保网络平衡，即总发电量等于总需求量。这意味着该问题具有两阶段结构：

- 首先，为燃煤和燃气机组设定“名义”发电水平；
- 其次，观测到风电/光伏发电机的实际可再生能源输出后，需要调整燃煤和燃气机组的发电水平。

如果我们针对平均情况下的总成本进行优化，那么该问题的适当两阶段表述为

$$\min \sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} c_i(\bar{p}_i) + \mathbb{E}Q(\bar{p}, \Delta)$$
$$\text{s.t.} \quad p_i^{\min} \le \bar{p}_i \le p_i^{\max}, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}},$$

其中，补救函数 $Q(\bar{p}, \Delta)$ 定义为以下问题的最优值：

$$\min \sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} \hat{c}_i(r_i)$$
$$\text{s.t.} \quad p_i = \bar{p}_i + r_i \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}$$
$$p_i^{\min} \le p_i \le p_i^{\max}, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}$$
$$\sum_{j:(i,j) \in E} f_{ij} - \sum_{j:(j,i) \in E} f_{ji} = p_i - d_i, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}$$
$$\sum_{j:(i,j) \in E} f_{ij} - \sum_{j:(j,i) \in E} f_{ji} = \bar{p}_i + \Delta_i - d_i, \quad \forall i \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}$$
$$\sum_{j:(i,j) \in E} f_{ij} - \sum_{j:(j,i) \in E} f_{ji} = \bar{p}_i - d_i, \quad \forall i \in V \setminus \mathcal{G}^{\text{gen}}$$
$$f_{ij} = b_{ij}(\theta_i - \theta_j), \quad \forall (i,j) \in E$$
$$-f_{ij}^{\max} \le f_{ij} \le f_{ij}^{\max}, \quad \forall (i,j) \in E$$
$$\theta_i \in \mathbb{R}, \quad \forall i \in V$$
$$f_{ij} \in \mathbb{R}, \quad \forall (i,j) \in E$$
$$r_i \in \mathbb{R}, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}},$$

其中

$$\mathcal{G}^{\text{gen}} = \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}} \cup \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}$$

且 $c_i(\cdot)$ 和 $\hat{c}_i(\cdot)$ 是与预先承诺的 $\bar{p}_i$ 和调整量 $r_i$ 相关的成本函数。请记住，在 $\bar{p}_i$ 中，只有 $i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}$ 的那些才是实际的决策变量，而 $\bar{p}_i$（$i \in \mathcal{G}^{\text{solar}} \cup \mathcal{G}^{\text{wind}}$）是已知参数（可将其视为风电和光伏功率预测值）。

### 10 两阶段问题

现在，我们将实现一种特定类型的线性决策规则。对于每个常规发电机，我们设定一个补救行动，即根据可再生能源的实现情况实时调整其发电量。更具体地说，每个常规发电机 $i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}$ 有一个*参与因子* $\alpha_i \ge 0$，它决定了该发电机对总不平衡量 $\sum_j \Delta_j$ 的响应程度。具体而言，常规发电机 $i$ 在采取补救行动后的发电量记为 $p_i$，由下式给出

$$p_i := \bar{p}_i - \alpha_i \sum_{j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}} \Delta_j, \quad i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}.$$

在上述问题的符号体系中，我们选择将补救行动 $r_i$ 设为不确定参数 $\Delta$ 的函数，而非决策变量，因为

$$r_i = -\alpha_i \sum_{j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}} \Delta_j.$$

参与因子 $\alpha_i \in [0,1]$ 表示发电机 $i$ 需要补偿的功率不平衡比例。为确保功率平衡得到满足，我们需要 $\sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} \alpha_i = 1$。确实，在这种情况下，假设第一阶段功率是平衡的，即 $\sum_{i \in \mathcal{G}} p_i - \sum_{i \in V} d_i = 0$，那么第二阶段后的净功率平衡为

$$\sum_{i \in \mathcal{G}} p_i - \sum_{i \in V} d_i$$
$$= \sum_{j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}} (\bar{p}_j + \Delta_j) + \sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} \left( \bar{p}_i - \alpha_i \sum_{j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}} \Delta_j \right) - \sum_{i \in V} d_i$$
$$= \sum_{j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}} \Delta_j - \sum_{j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}} \left( \sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} \alpha_i \right) \Delta_j + \sum_{i \in \mathcal{G}} \bar{p}_i - \sum_{i \in V} d_i$$
$$= \sum_{i \in \mathcal{G}} \bar{p}_i - \sum_{i \in V} d_i = 0$$

参与因子 $\alpha_i$ 不必对所有发电机都相同，事实上，它们可以与初始功率水平 $p_i$ 一起联合优化。由于作为补救行动产生的能源成本更高，我们通过在目标函数中添加成本项 $\sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} \hat{c}_i(\alpha_i \sum_{j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}} \Delta_j)$ 来考虑这一点，其中 $\hat{c}_i(\cdot)$ 是某些成本函数。

由此产生的两阶段随机优化问题为

$$\begin{aligned}
\min \quad & \sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} c_i(\bar{p}_i) + \mathbb{E}Q(\bar{p}, \alpha, \Delta) \\
\text{s.t.} \quad & \sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} \alpha_i = 1 \\
& p_i^{\min} \le \bar{p}_i \le p_i^{\max}, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}} \\
& \alpha_i \ge 0, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}.
\end{aligned}$$

## 10.5 一个完整示例

其中，补救函数 $Q(\bar{p}, \alpha, \Delta)$ 定义为以下问题的最优值

$$\begin{aligned}
\min \quad & \sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} \hat{c}_i(\alpha_i \Delta^{\text{tot}}) \\
\text{s.t.} \quad & \Delta_{\text{tot}} = \sum_{j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}} \Delta_j \\
& p_i^{\min} \leq p_i - \alpha_i \Delta^{\text{tot}} \leq p_i^{\max}, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}} \\
& \sum_{j: (i,j) \in E} f_{ij} - \sum_{j: (j,i) \in E} f_{ji} = \bar{p}_i - \alpha_i \Delta_{\text{tot}} - d_i, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}} \\
& \sum_{j: (i,j) \in E} f_{ij} - \sum_{j: (j,i) \in E} f_{ji} = \bar{p}_i + \Delta_i - d_i, \quad \forall i \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}} \\
& \sum_{j: (i,j) \in E} f_{ij} - \sum_{j: (j,i) \in E} f_{ji} = \bar{p}_i - d_i, \quad \forall i \in V \setminus \mathcal{G}^{\text{gen}} \\
& f_{ij} = b_{ij}(\theta_i - \theta_j), \quad \forall (i,j) \in E \\
& -f_{ij}^{\max} \leq f_{ij} \leq f_{ij}^{\max}, \quad \forall (i,j) \in E \\
& \theta_i \in \mathbb{R}, \quad \forall i \in V \\
& f_{ij} \in \mathbb{R}, \quad \forall (i,j) \in E.
\end{aligned}$$

唯一剩下的问题是 $\Delta_j$ 的值从何而来。一种方法是为 $\Delta_j$ 构建一个不确定集，并利用第8章的鲁棒对偶/对抗方法技术，确保不等式约束对 $\Delta_j$ 的所有实现都成立。如果我们针对目标函数的最坏情况进行优化，而不是针对期望值，这将是一个可靠的方法。

然而，由于在这个特定应用中我们针对期望值进行优化，因此采用SAA方法是合理的。更具体地说，我们对可再生能源波动 $\Delta$ 进行 $T$ 次采样，记为 $\{\Delta^s\}_{s \in S}$，其中 $S = \{1, \dots, T\}$，并通过所有这些样本的经验平均值来近似期望值，同时强制约束对每个这样的实现都成立。这样，我们实际求解的问题为

$$\begin{aligned}
\min \quad & \sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} c_i(\bar{p}_i) + \frac{1}{T} \sum_{s=1}^T \sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} \hat{c}_i(\alpha_i \Delta_{\text{tot}}^s) \\
\text{s.t.} \quad & \Delta_{\text{tot}}^s = \sum_{j \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}} \Delta_j^s \\
& p_i^{\min} \leq \bar{p}_i - \alpha_i \Delta_{\text{tot}}^s \leq p_i^{\max}, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}, \forall s \in S \\
& \sum_{j: (i,j) \in E} f_{ij}^s - \sum_{j: (j,i) \in E} f_{ji}^s = \bar{p}_i - \alpha_i \Delta_{\text{tot}}^s - d_i, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}, \forall s \in S \\
& \sum_{j: (i,j) \in E} f_{ij}^s - \sum_{j: (j,i) \in E} f_{ji}^s = \bar{p}_i + \Delta_i^s - d_i, \quad \forall i \in \mathcal{G}^{\text{wind}} \cup \mathcal{G}^{\text{solar}}, \forall s \in S \\
& \sum_{j: (i,j) \in E} f_{ij}^s - \sum_{j: (j,i) \in E} f_{ji}^s = \bar{p}_i - d_i, \quad \forall i \in V \setminus \mathcal{G}^{\text{gen}}, \forall s \in S \\
& f_{ij}^s = b_{ij}(\theta_i^s - \theta_j^s), \quad \forall (i,j) \in E, \forall s \in S
\end{aligned}$$

$$-f_{ij}^{\max} \leq f_{ij}^s \leq f_{ij}^{\max}, \quad \forall (i,j) \in E, \forall s \in S$$
$$\theta_i^s \in \mathbb{R}, \quad \forall i \in V, \forall s \in S$$
$$f_{ij}^s \in \mathbb{R}, \quad \forall (i,j) \in E, \forall s \in S$$
$$\sum_{i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}} \alpha_i = 1$$
$$p_i^{\min} \leq \bar{p}_i \leq p_i^{\max}, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}$$
$$\alpha_i \geq 0, \quad \forall i \in \mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}.$$

为了将问题恢复为线性问题，我们假设发电成本建模为
$$c_i(x) := c_i x, \quad \hat{c}_i(x) = 2c_i|x|,$$
其中 $c_i$ 是第 $i$ 台发电机的单位生产成本。$\hat{c}_i(\cdot)$ 函数的这种结构意味着，我们假设发电机能源调度的任何实时调整成本是预先调度单位能源发电成本的两倍。

## 基于参与因子的常规发电机带补救措施的最优潮流

```python
def OPF_participationfactors(
    network,
    imbalances,
    totalimbalances,
    abstotalimbalances,
    uniformparticipationfactors=False,
):
    # Define a model
    model = pyo.ConcreteModel("OPF with participation factors")

    # Define sets
    model.T = pyo.Set(initialize=range(len(imbalances)))
    model.V = pyo.Set(initialize=network["nodes"].keys())
    model.E = pyo.Set(initialize=network["edges"].keys())
    model.SWH = pyo.Set(
        initialize=[
            i
            for i, data in network["nodes"].items()
            if data["energy_type"] in ["wind", "solar", "hydro"]
        ]
    )
    model.CG = pyo.Set(
        initialize=[
            i
            for i, data in network["nodes"].items()
            if data["energy_type"] in ["coal", "gas"]
        ]
    )
    model.NG = pyo.Set(
        initialize=[
            i for i, data in network["nodes"].items() if pd.isna(data["energy_type"])
        ]
    )

    # Declare decision variables
    model.p = pyo.Var(model.V, domain=pyo.NonNegativeReals)
    model.r = pyo.Var(model.V, model.T, domain=pyo.NonNegativeReals)
    model.alpha = pyo.Var(model.V, domain=pyo.NonNegativeReals)
    model.theta = pyo.Var(model.V, model.T, domain=pyo.Reals)
    model.f = pyo.Var(model.E, model.T, domain=pyo.Reals)
    model.abs_total_imbalance = pyo.Param(
        model.T, domain=pyo.NonNegativeReals, initialize=abstotalimbalances
    )
    model.total_imbalance = pyo.Param(
        model.T, domain=pyo.Reals, initialize=totalimbalances
    )

    # Declare objective function including the recourse actions
    model.objective = pyo.Objective(
        expr=sum(
            data["c_var"] * model.p[i]
            for i, data in network["nodes"].items()
            if data["is_generator"]
        )
        + 1
        / len(model.T)
        * sum(
            sum(
                2 * data["c_var"] * model.alpha[i] *
                model.abs_total_imbalance[t]
                for i, data in network["nodes"].items()
                if data["energy_type"] in ["coal", "gas"]
            )
            for t in model.T
        ),
        sense=pyo.minimize,
    )

    # Declare constraints
    # First-stage production levels must meet generator limits
    model.generation_upper_bound = pyo.Constraint(
        model.V, rule=lambda m, i: m.p[i] <= network["nodes"][i]["p_max"]
    )
    model.generation_lower_bound = pyo.Constraint(
        model.V, rule=lambda m, i: network["nodes"][i]["p_min"] <= m.p[i]
    )

    # Wind, solar and hydro generators have zero participation factors
    model.windsolarhydro_nopartecipationfactors = pyo.Constraint(
        model.SWH, rule=lambda m, i: m.alpha[i] == 0
    )

    # Load nodes have zero participation factors
    model.load_nopartecipationfactors = pyo.Constraint(
        model.NG, rule=lambda m, i: m.alpha[i] == 0
    )

    # Participation factors must sum to one
    model.sum_one = pyo.Constraint(rule=sum(model.alpha[i] for i in model.V)
        == 1)

    if uniformparticipationfactors:
        # Participation factors must be equal
        model.equal_participationfactors = pyo.Constraint(
            model.CG, rule=lambda m, i: m.alpha[i] == 1 / len(model.CG)
        )

    # Second-stage production levels must also meet generator limits
    model.power_withrecourse = pyo.Constraint(
        model.V,
        model.T,
        rule=lambda m, i, t: m.r[i, t] == m.p[i] - m.alpha[i] *
            m.total_imbalance[t],
    )
    model.generation_upper_bound_withrecourse = pyo.Constraint(
        model.CG,
        model.T,
        rule=lambda m, i, t: m.r[i, t] <= network["nodes"][i]["p_max"],
    )
    model.generation_lower_bound_withrecourse = pyo.Constraint(
        model.CG,
        model.T,
        rule=lambda m, i, t: network["nodes"][i]["p_min"] <= m.r[i, t],
    )

    # Expressions for outgoing and incoming flows
    model.outgoing_flow = pyo.Expression(
        model.V,
        model.T,
        rule=lambda m, i, t: sum(m.f[i, j, t] for j in model.V if (i, j) in
            model.E),
    )
    model.incoming_flow = pyo.Expression(
        model.V,
        model.T,
        rule=lambda m, i, t: sum(m.f[j, i, t] for j in model.V if (j, i) in
            model.E),
    )

    # Net power production at each node after recourse actions
    model.flow_conservation = pyo.Constraint(
        model.V,
        model.T,
        rule=lambda m, i, t: m.incoming_flow[i, t] - m.outgoing_flow[i, t]
            == m.r[i, t] + imbalances[t][i] - nodes[i]["d"],
    )

    model.susceptance = pyo.Constraint(
        model.E,
        model.T,
        rule=lambda m, i, j, t: m.f[(i, j), t]
            == network["edges"][(i, j)]["b"] * (m.theta[i, t] - m.theta[j, t]),
    )

    model.flows_upper_bound = pyo.Constraint(
        model.E,
        model.T,
        rule=lambda m, i, j, t: m.f[(i, j), t] <= network["edges"][(i,
            j)]["f_max"],
    )
    model.flows_lower_bound = pyo.Constraint(
        model.E,
        model.T,
        rule=lambda m, i, j, t: -m.f[(i, j), t] <= network["edges"][(i,
            j)]["f_max"],
    )

    return model
```

## 场景生成

我们生成 $T = 100$ 个场景，其中风能和太阳能发电量偏离预测值。这种偏差被称为*不平衡*，我们假设实际风能或太阳能发电量在预测值的 0.5 到 1.5 倍之间，均匀随机生成。为了便于计算，对于每个场景，我们定义一个单独的数据结构，包含总能源不平衡量和总绝对不平衡量。

```python
# Define the set of nodes with possible deviations from forecasts,
# i.e. those with either a wind or a solar generator
SW = {48, 53, 58, 60, 64, 65}
SW_df = nodes_df[nodes_df["node_id"].isin(SW)]

# Define the number of scenarios and the random seed
T = 100
seed = 0
rng = np.random.default_rng(seed)

# Imbalances are generated uniformly at random assuming the realized
# wind or solar power is between 0.5 and 1.5 times the forecasted value
imbalances = [
    {
        i: rng.uniform(-nodes_df["p_min"][i] / 2, nodes_df["p_min"][i] / 2)
        if i in SW
        else 0
        for i in nodes_df.index
    }
    for t in range(T)
]
totalimbalances = {t: sum(imbalances[t].values()) for t in range(len(imbalances))}
abstotalimbalances = {t: abs(totalimbalances[t]) for t in range(len(totalimbalances))}
```

## 完美预测情况（无不平衡）

我们首先求解太阳能和风能发电预测完美（即没有不平衡）情况下的优化模型。在这种情况下，不需要补救措施，问题的第二阶段部分是平凡的。

```python
# Trivial arrays for the case of perfect forecast and no need of recourse actions
zeroimbalances = [{i: 0 for i in nodes_df.index}]
zerototalimbalances = {0: sum(zeroimbalances[0].values())}
zeroabstotalimbalances = {0: abs(zerototalimbalances[0])}

# Solve the model
m = OPF_participationfactors(
    network,
    zeroimbalances,
    zerototalimbalances,
    zeroabstotalimbalances,
    uniformparticipationfactors=True,
)
SOLVER.solve(m)
firststagecost = sum(
    data["c_var"] * m.p[i].value
    for i, data in network["nodes"].items()
    if data["is_generator"]
)
```

由此产生的（仅第一阶段）能源生产成本为 40,385.16。关键在于理解如果可再生能源发电存在扰动，该解决方案的表现如何。首先，不能保证在这种情况下能找到可行解。我们可以在保持初始解 $\bar{p}$ 固定的同时求解其余变量，并检查在均匀参与因子下，我们考虑的任何场景中都无法找到可行流。相反，如果我们允许非均匀参与因子，那么在 100 个场景中有 13 个场景无法找到可行解。暂时抛开可行性问题，让我们检查一下均匀参与因子下会产生多少额外成本，这将在我们的场景中取平均值。我们可以通过取总不平衡量并计算

## 随机情形（非零不平衡量）

如果我们假设太阳能和风能的预测并非完美，那么在每个场景中，网络中的总能量不平衡量将不为零。由此产生的平均总能源生产成本将远高于确定性场景。这是直观的，因为需要补救行动来覆盖不平衡量，而补救行动比第一阶段的生产水平决策要昂贵得多。

我们现在使用生成的100个场景，求解考虑太阳能和风能预测波动的两阶段随机优化模型。在这种情况下，仍然需要补救行动，但我们假设所有10台位于 $\mathcal{G}^{\text{coal}} \cup \mathcal{G}^{\text{gas}}$ 中的传统发电机具有固定的均匀参与因子，等于0.1。

```python
m = OPF_participationfactors(
    network,
    imbalances,
    totalimbalances,
    abstotalimbalances,
    uniformparticipationfactors=True,
)
SOLVER.solve(m)
print(
    "The optimal production levels for the conventional generators are",
    [np.round(m.p[i].value, 2) for i in m.CG],
)
print(
    "The participation factors for the conventional generators are",
    [np.round(m.alpha[i].value, 2) for i in m.CG],
)

firststagecost = sum(
    data["c_var"] * m.p[i].value
    for i, data in network["nodes"].items()
    if data["is_generator"]
)
averagerecoursecost = (
    1
    / T
    * sum(
        sum(
            2 * data["c_var"] * m.alpha[i].value * m.abs_total_imbalance[t]
            for i, data in network["nodes"].items()
        )
        for t in m.T
    )
)
```

第一阶段能源生产成本为41,719.19，由于补救行动产生的平均能源生产成本为5354.25，因此总成本为47,073.44。

我们看到，总平均生产成本略高于第一个“完美预测”名义场景，但这个新获得解决方案的好处在于，我们确信在所有场景中都有一个可行的电力潮流调度。

我们认为，使用这个解决方案应该是更可取的：即使“名义”解决方案的平均生产成本略低，我们也需要考虑当解决方案变得不可行时，对网络运营商来说代价有多大。拥有一个不可行的网络配置意味着存在级联故障和/或停电的风险，这除了可能损坏基础设施外，从财务和社会角度来看代价也极其高昂，而有13%的发生概率是无法承受的。

接下来，我们优化参与因子 $\alpha_i$ 以及初始功率水平，从而降低平均总成本。我们可以使用与之前相同的函数来实现这一点，但将参数 `uniformparticipationfactors` 改为 `False`。由此产生的第一阶段能源生产成本为40,446.13，由于补救行动产生的平均能源生产成本为5969.05，因此总成本为46,415.18。这种能源调度比具有均匀参与因子的解决方案便宜约1.4%。这看起来可能是一个很小的差异，但考虑到能源生产和消费的巨大数量，例如在国家层面，这会产生巨大的差异。

## 练习

**练习 10.1** 考虑以下两阶段随机优化问题：

$$
\begin{aligned}
\min \quad & x + \mathbb{E}Q(x,z) \\
\text{s.t.} \quad & x \geq 0,
\end{aligned}
$$

其中不确定参数 $z$ 是一维的，并且在区间 $[0,4]$ 上服从均匀分布，第二阶段问题是

$$
\begin{aligned}
\min \quad & 2y \\
\text{s.t.} \quad & y + x \geq z - 2 \\
& y + x \geq 4 - 2z \\
& y \geq 0.
\end{aligned}
$$

这个问题的最优解和最优值是什么？如果假设 $z$ 取其平均值，得到的解及其在目标函数方面的平均情况性能会是什么？

**练习 10.2** 考虑以下两阶段鲁棒优化问题：

$$
\begin{aligned}
\min \quad & x + \sup_{z \in Z} Q(x,z) \\
\text{s.t.} \quad & x \geq 0,
\end{aligned}
$$

其中 $Z = [0,3]$，并且

$$
\begin{aligned}
Q(x,z) = \min \quad & y \\
\text{s.t.} \quad & y \leq x + z + 1 \\
& y \geq x + z - 1 \\
& y \geq 0.
\end{aligned}
$$

这个问题的最优解和最优值是什么？

**练习 10.3** 再次考虑上一个练习的问题。通常通过将两阶段鲁棒优化问题表述为单阶段问题来简化（在这种情况下，第二阶段决策 $y$ 不能根据 $z$ 变化）。

对于上述问题，这样的表述如下：

$$
\begin{aligned}
\min \quad & x + y \\
\text{s.t.} \quad & y \leq x + z + 1, \quad \forall z \in Z \\
& y \geq x + z - 1, \quad \forall z \in Z \\
& x, y \geq 0.
\end{aligned}
$$

这个问题的最优解和最优值是什么？

**练习 10.4** 考虑练习10.2的优化问题，并使用线性决策规则方法求解。最优决策 $x$ 和最优值是否与解析最优解相同？

**练习 10.5** 具有多面体不确定性集（盒式、预算式等）的单阶段鲁棒优化问题可以通过枚举不确定性集的所有顶点（极点）并在其上强制约束来等效求解。也就是说，涉及约束

$$
(a + Az)^\top x \leq b - b^\top z, \quad \forall z \in Z
$$

的问题等价于具有约束

$$
(a + Az)^\top x \leq b - b^\top z, \quad \forall z \in \bar{Z}
$$

的问题，其中 $\bar{Z}$ 是 $Z$ 的顶点集。然而，这种直觉对于两阶段问题并不成立。为了证明这一点，构造一个具有单维区间不确定性集 $Z = [a,b]$ 的鲁棒两阶段优化问题，其中不确定参数的最坏情况实现不是其端点之一。

**练习 10.6** 再次考虑问题 (10.7)。使用样本平均近似方法，对递增的样本量进行求解。你是否观察到收敛到通过数学分析获得的最优解和最优值？

**练习 10.7** 求解问题 (10.7) 的鲁棒优化版本，即求解问题：

$$
\begin{aligned}
\min \quad & x + \sup_{z \in Z} Q(x,z) \\
\text{s.t.} \quad & x \geq 0,
\end{aligned}
$$

其中 $Z = [0,4]$，第二阶段问题保持不变。获得的最优解是否与两阶段随机优化情况下的相同或不同？鲁棒解的平均性能如何？随机优化解的最坏情况性能如何？

**练习 10.8** 考虑一个两阶段随机优化问题，其中所有第一阶段和第二阶段决策变量都是连续的（没有整数约束）。证明使用样本平均近似技术求解问题所对应的第二阶段值函数 $Q(x)$：

$$
\begin{aligned}
Q(x) = \min \quad & \frac{1}{N} \sum_{j=1}^{N} q^T y^j \\
\text{s.t.} \quad & R(z^j)x + S(z^j)y^j \leq t(z^j), \quad j = 1, \ldots, N \\
& y^j \in \mathbb{R}^{n_y}, \quad j = 1, \ldots, N,
\end{aligned}
$$

关于 $x$ 是凸的。

**练习 10.9** 构造一个两阶段随机优化问题，其中使用样本平均近似方法获得的解总是不可行的，也就是说，当使用一个最优的第一阶段决策，并用该固定的第一阶段决策求解原始两阶段随机优化问题时，不存在可行解。

**练习 10.10** 考虑一个发电扩展规划问题，其中有一组发电机 $g \in \{A, B, C\}$，如下图所示。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_327_0.png)

目标是确定要“扩展”和利用哪些发电机，以最低成本满足能源需求。

对于这个问题，我们有六个决策变量：对于每个发电机 $g$，有一个*战略性*（第一阶段）投资决策 $x_g$ 和一个*操作性*（第二阶段）能源流决策 $y_g$。投资规模是离散的，有三种可能的规模：小、中或大（即 $x_g \in \{0,1,2,3\}$）。能源流 $y_g$ 是连续且非负的（即 $y_g \geq 0$）。

我们的初始优化模型包含10个参数：

- 总需求 $d$；
- 容量因子 $\tau_g$，$g \in \{A, B, C\}$；
- 固定成本 $f_g$，$g \in \{A, B, C\}$；
- 可变成本 $c_g$，$g \in \{A, B, C\}$。

如果参数不存在不确定性，那么“标称”问题可以数学表述为以下单阶段优化问题：

$$
\begin{aligned}
\min \quad & \sum_{g} f_g x_g + \sum_{g} c_g y_g \\
\text{s.t.} \quad & \sum_{g} y_g \geq d \\
& y_g \leq \tau_g x_g, \quad \forall g \in \{A, B, C\} \\
& y_g \geq 0, \quad \forall g \in \{A, B, C\} \\
& x_g \in \{0, 1, 2, 3\}, \quad \forall g \in \{A, B, C\}.
\end{aligned}
$$

在我们的优化模型 (10.9) 的10个参数中，有三个被认为是不确定的。它们是需求 $d$ 以及风电和太阳能的容量因子 $\tau_B$ 和 $\tau_C$。其余七个参数被认为是已知/固定的，并取以下值：

$$
\tau_A = 0.90, \quad \begin{pmatrix} f_A \\ f_B \\ f_C \end{pmatrix} = \begin{pmatrix} 8 \\ 4 \\ 2 \end{pmatrix}, \quad \begin{pmatrix} c_A \\ c_B \\ c_C \end{pmatrix} = \begin{pmatrix} 1.0 \\ 0.1 \\ 0.1 \end{pmatrix}.
$$

对于不确定参数，我们假设存在一个包含四个场景的离散集合，每个场景以已知概率发生。对于每个场景 $s \in \{1, 2, 3, 4\}$，令 $p^s, d^s, \tau_B^s$ 和 $\tau_C^s$ 分别表示与场景 $s$ 相关的概率和参数值，这些值在下表中给出。

| $s$ | $p^s$ | $d^s$ | $\tau_B^s$ | $\tau_C^s$ |
|---|---|---|---|---|
| 1 | 1/4 | 1.5 | 0.40 | 0.30 |
| 2 | 1/4 | 1.8 | 0.30 | 0.30 |
| 3 | 1/4 | 2.2 | 0.40 | 0.20 |
| 4 | 1/4 | 2.5 | 0.30 | 0.20 |

(a) *标称解及其性能。* 在本练习的这一部分，我们测试通过优化“平均场景”这一常见做法获得的解的性能。对于不确定参数，假设一个单一的“标称场景”是所提供的四个场景的平均值：

$$
d = 2, \quad \begin{pmatrix} \tau_B \\ \tau_C \end{pmatrix} = \begin{pmatrix} 0.35 \\ 0.25 \end{pmatrix}.
$$

对于这个标称场景，确定 (10.9) 的最优解。接下来，假设决策 $x$ 是固定的，但决策 $y$ 可以根据观察到的不确定参数值进行调整。对于为标称解获得的 $x$-决策，不可行（不存在可行的决策 $y$）的概率是多少？在存在可行解的场景中，平均目标函数值是多少？

(b) *无遗憾决策。* 识别是否存在无论假设的数据场景如何都保持最优的决策。也就是说，对于所考虑的每个场景，求解标称问题 (10.9)，并检查解的哪些部分在不同场景下保持不变。

(c) *随机优化。* 在所提供的四个场景下，构建 (10.9) 的两阶段随机优化版本，并求解此问题至最优。此解的期望目标函数值是多少？最优的 $x$ 决策与最佳“标称解”有何不同？

(d) *鲁棒优化。* 构建 (10.9) 的两阶段鲁棒优化版本，并假设每个不确定参数具有区间不确定性集来求解，其中 $\mathcal{U}_d = \{d: 1.5 \le d \le 2.5\}$，$\mathcal{U}_{\tau_B} = \{\tau_B: 0.30 \le \tau_B \le 0.40\}$，以及 $\mathcal{U}_{\tau_C} = \{\tau_C: 0.20 \le \tau_C \le 0.30\}$。对第二阶段使用CCG方法或线性决策规则。最优的 $x$ 决策与最佳“标称解”有何不同？

## 附录 A

## 线性代数入门

我们简要回顾线性代数的一些关键概念，并介绍本书中将使用的一些符号。首先，我们需要区分标量、向量和矩阵。

- 标量是一个单独的数值，通常是实数 $s \in \mathbb{R}$。
- 向量是标量的一个数组 $\boldsymbol{v} = [v_1, v_2, \dots, v_n] \in \mathbb{R}^n$，其中每个标量我们都可以称为条目、分量或元素。我们将向量 $\boldsymbol{v}$ 的第 $i$ 个条目称为 $v_i$。向量的维度等于其条目的数量，因此 $\boldsymbol{v} \in \mathbb{R}^n$ 的维度是 $n$。我们将始终用粗体书写向量。
- 一个 $m \times n$ 矩阵是一个包含行和列的标量矩形数组，即，
$$
A = \begin{bmatrix} A_{11} & A_{12} & \dots & A_{1n} \\ \vdots & \ddots & & \vdots \\ A_{m1} & \dots & & A_{mn} \end{bmatrix} \in \mathbb{R}^{m \times n}.
$$

一个 $m \times n$ 矩阵的元素通过索引对 $(i,j)$ 访问，其中 $i$ 是行索引，范围从1到 $m$，$j$ 是列索引，范围从1到 $n$。如果一个矩阵的行数与列数相同，则称为方阵。我们将始终用大写字母书写矩阵。

向量可以看作是矩阵的特例，同样，标量也可以看作是向量和矩阵的特例。更具体地说，标量是一个 $1 \times 1$ 矩阵或向量。默认情况下，向量被视为列向量。因此，一个 $n$ 维向量可以看作是一个 $n \times 1$ 矩阵。

可以通过将向量的每个分量乘以标量来将向量 $\boldsymbol{v}$ 与标量 $s$ 相乘，得到一个新向量，定义为
$$
s\boldsymbol{v} = [sv_1, \dots, sv_n].
$$

两个相同维度的向量，比如 $\boldsymbol{v}, \boldsymbol{w} \in \mathbb{R}^n$，可以相加或相减，这些运算是按分量进行的：
$$
\boldsymbol{v} + \boldsymbol{w} = [v_1 + w_1, \dots, v_n + w_n].
$$

当矩阵具有完全相同的尺寸时，可以类似地进行加法或减法。

通常方便使用符号 $0_n$ 表示所有条目都为零的 $n \times n$ 矩阵，使用符号 $I_n$ 表示大小为 $n$ 的单位矩阵，即对角线上为1，其他位置为0的 $n \times n$ 矩阵。

一个 $m \times n$ 矩阵 $A$ 的转置是通过交换其行和列得到的 $n \times m$ 矩阵 $A^\top$，即 $(A^\top)_{ij} = A_{ji}$。由于向量是矩阵的特例，我们可以将 $n \times 1$（列）向量的转置定义为其作为行向量 $1 \times n$ 的表示。

如果 $A = A^\top$，即其条目关于主对角线对称，则称矩阵 $A$ 是对称的。

两个矩阵 $A$ 和 $B$ 之间的有序乘法仅在第一个矩阵的列数等于第二个矩阵的行数时才有定义。假设这种情况成立，并且 $A$ 和 $B$ 分别是 $m \times n$ 和 $n \times d$ 矩阵，那么 $AB$ 是一个 $m \times d$ 矩阵，其条目定义为

$$
(AB)_{ij} = \sum_{k=1}^n A_{ik}B_{kj}.
$$

矩阵-向量乘法是这种情况的一个特例，当矩阵的列数与向量的行数匹配时是可能的。更具体地说，如果 $A$ 是一个 $m \times n$ 矩阵，$v$ 是一个 $n \times 1$ 向量，那么 $Av$ 是一个 $m \times 1$ 向量，其条目定义为

$$
(Av)_i = \sum_{k=1}^n A_{ik}v_k.
$$

如果我们考虑两个相同维度的向量之间的乘法，那么我们就得到了所谓的两个向量之间的点积。如果 $v, w \in \mathbb{R}^n$，它们的点积是定义为

$$
v \cdot w = v^\top w = \sum_{i=1}^n v_i w_i \in \mathbb{R}.
$$

对于任何正整数 $p$，我们可以将向量 $v$ 的 $p$-范数定义为非负标量

$$
\|v\|_p := \left( \sum_{i=1}^n |v_i|^p \right)^{1/p}.
$$

在 $p = 2$ 的特殊情况下，我们得到欧几里得范数，它也可以使用点积等价地重新表述为

$$
\|v\|_2 = \sqrt{v^\top v}.
$$

给定一个 $n \times n$ 矩阵 $A$，如果存在一个向量 $v \in \mathbb{R}^n$ 使得

$$
Av = \lambda v,
$$

则标量 $\lambda \in \mathbb{R}$ 被称为 $A$ 的特征值。

原则上，特征值可以是复数，但由Charles Hermite提出的著名谱定理保证，实对称矩阵的所有特征值都是实数。

## 附录 B

## 部分习题解答

### 解答 1.1

(a) 对于每个物品，你必须决定是否携带：因此，每个潜在可装载的物品对应一个决策变量。

(b) 你应该考虑其重量相对于你愿意携带的最大重量。总重量将受限于你设定的限制，并产生一个约束条件。为了优化，我们需要以某种方式评估解的价值。一种方法是衡量每个物品的效用：一个表示物品重要性的数值，需要你自己决定。我们已经有了总重量，产生了一个约束，现在我们有了总效用：你想要最大化的目标函数。

(c) 用 $I$ 表示物品集合，$g_i$ 表示物品 $i$ 的重量（克），$u_i$ 表示物品 $i$ 的效用，可以设想决策变量 $x_i$ 表示是否选择物品 $i$。当且仅当物品被选中时，这些变量应取值为 1。

我们的模型变为：

$$\begin{aligned} \max \quad & \sum_{i \in I} u_i x_i \\ \text{s.t.} \quad & \sum_{i \in I} g_i x_i \leq w \\ & x_i \in \mathbb{B}, \quad \forall i \in I. \end{aligned}$$

我们在确保总重量在规定界限 $w = 1500$ 内的同时，最大化总效用。

(d) 假设有一个名为 `data` 的数据框，我们可以编写以下代码。

```python
def Luggage(data, max_weight):
    m = pyo.ConcreteModel()
    m.I = pyo.Set(initialize=data.index)
    m.g = pyo.Param(m.I, initialize=data.gram)
    m.u = pyo.Param(m.I, initialize=data.utility)
    m.w = pyo.Param(initialize=max_weight)
    m.x = pyo.Var(m.I, domain=pyo.Binary)

    @m.Objective(sense=pyo.maximize)
    def utility(m):
        return pyo.quicksum(m.u[i] * m.x[i] for i in m.I)

    @m.Constraint()
    def weight(m):
        return pyo.quicksum(m.g[i] * m.x[i] for i in m.I) <= m.w

    return m
```

为了完整性，让我们看看一种从文本获取数据的方法：

```python
text = """\item slippers, 150 gram, utility 10
\item pyjamas, 350 gram, utility 9
\item pair of trousers, 250 gram, utility 6
\item blue T-shirt, 100 gram, utility 6
\item red T-shirt, 120 gram, utility 7
\item thermal bottle, 500 gram, utility 6
\item dental hygiene kit, 120 gram, utility 9
\item this book, 550 gram, utility 8
\item the latest Dan Brown, 850 gram, utility 8
\item binoculars, 350 gram, utility 6
\item underwear, 100 gram, utility 10
\item socks, 50 gram, utility 9"""

def unpack(line):
    d, g, u = line.split(",")
    return (
        d.replace(r"\item", "").strip(),
        int(g.replace(" gram", "").strip()),
        int(u.replace("utility", "").strip()),
    )

records = [unpack(line) for line in text.splitlines()]

data = pd.DataFrame.from_records(
    records, columns=["item", "gram", "utility"]
).set_index("item", drop=True)
```

我们现在可以用以下代码解决我们的问题：

```python
lug = Luggage(data, 2000)
SOLVER.solve(lug)
sol = pd.DataFrame.from_dict(
    lug.x.extract_values(), orient="index", columns=["used"], dtype=bool
)
```

下表中提供的解存储在一个数据框中。

| | used |
|---|---|
| slippers | True |
| pajamas | True |
| pair of trousers | True |
| blue T-shirt | True |
| red T-shirt | True |
| thermal bottle | False |
| dental hygiene kit | True |
| this book | False |
| the latest Dan Brown | False |
| binoculars | False |
| underwear | True |
| socks | True |

在这种情况下，解释相对直接：我们取指示变量设置为 1 或如表中所示为 True 的物品。当然，我们可以用许多其他方式列出解，例如仅包含所选物品的打包清单。我们也对所有情况下装载的重量和携带的效用感兴趣。调用 `lug.utility()` 得到 66，而 `lug.weight()` 意味着我们将携带 1240 克。

(e) 你要么为这本书设置一个额外的约束，使决策变量取值为 1，要么将允许重量降低到 1500 - 550 = 950 克，将书从模型中移除，放入包中，然后解决这个较小的问题。忽略关于这本书的决定会导致选择额外的 890 克重量，效用为 57；基本上，这意味着你会把睡衣留在家里，如下表所示。

| | used |
|---|---|
| slippers | True |
| pajamas | False |
| pair of trousers | True |
| blue T-shirt | True |
| red T-shirt | True |
| thermal bottle | False |
| dental hygiene kit | True |
| the latest Dan Brown | False |
| binoculars | False |
| underwear | True |
| socks | True |

### 解答 2.1

(a) 经理可以决定销售多少 *套餐* 和多少 *盒子*。我们分别用 $x_1$ 和 $x_2$ 表示这两个变量。每售出一个套餐消耗库存中的一部手机和两张预付费 SIM 卡。每个盒子消耗一部手机、一个免提套件和三张预付费 SIM 卡。目标是最大化销售决定数量的套餐和盒子所赚取的钱，约束条件确保库存得到遵守。模型可以表述如下：

```
max 7x_1 + 9x_2
s.t. x_1 + x_2 <= 8
    x_2 <= 4
    2x_1 + 3x_2 <= 19
    x_1, x_2 >= 0.
```

在下图中，我们看到了图形解法，其中在最优解 $x_1^* = 5, x_2^* = 3$ 处绘制了目标函数的等值线。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_335_0.png)

下面是模型在 Pyomo 中的一个直接实现，使用了决策变量的索引。

```python
def PhoneStore_v2():
    m = pyo.ConcreteModel("Phone Store with indices")

    m.T = pyo.Set(initialize=["offer", "box"])
    m.x = pyo.Var(m.T, within=pyo.NonNegativeReals)

    @m.Objective(sense=pyo.maximize)
    def obj(m):
        return 7 * m.x["offer"] + 9 * m.x["box"]

    @m.Constraint()
    def phones(m):
        return m.x["offer"] + m.x["box"] <= 8

    @m.Constraint()
    def handfree(m):
        return m.x["box"] <= 4

    @m.Constraint()
    def sim(m):
        return 2 * m.x["offer"] + 3 * m.x["box"] <= 19

    return m
```

(b) 如果 $\lambda_1, \lambda_2$ 和 $\lambda_3$ 分别表示接受一部手机、一个免提套件和一张预付费 SIM 卡的最低价格，经理希望解决以下问题，以找到销售人员为获得额外手机、免提套件和预付费卡应支付的最低价格，同时经理与原始计划相比不亏钱：

$$\begin{aligned} \min \quad & 8\lambda_1 + 4\lambda_2 + 19\lambda_3 \\ \text{s.t.} \quad & \lambda_1 + 2\lambda_3 \geq 7 \\ & \lambda_1 + \lambda_2 + 3\lambda_3 \geq 9 \\ & \lambda_1, \lambda_2, \lambda_3 \geq 0. \end{aligned}$$

这个问题的表述是为了最小化销售人员支付给经理的总金额，同时确保套餐和盒子的收入至少得到满足。

(c) 这两个问题是彼此的对偶问题。

(d) 由于经理知道整个库存最多可能获得 $62，前两个选项是显而易见的：卖！第三个选项也很有趣，前提是组织活动的麻烦估计至少花费 $2。将组织活动的麻烦作为决策过程的一部分进行评估的重要性表明，该模型显然不完整，但绝对有用。这是大多数模型的命运！

### 解答 3.1

(a) 决策变量与示例 3.10 中相同：

$$x_j = \begin{cases} 1 & \text{设施 } j \text{ 被安装} \\ 0, & \text{否则} \end{cases}$$

和

$$y_{ij} = \begin{cases} 1 & \text{客户 } i \text{ 在 } j \text{ 处被服务} \\ 0, & \text{否则。} \end{cases}$$

模型如下。首先是聚合模型：

$$\begin{aligned} \max \quad & \sum_{i \in I} \sum_{j \in J} v_i y_{ij} \\ \text{s.t.} \quad & \sum_{i \in I} y_{ij} \leq n x_j, \quad \forall j \in J \\ & \sum_{j \in J} y_{ij} \leq 1, \quad \forall i \in I \\ & \sum_{j \in J} x_j = p \\ & y_{ij} = 0, \quad \forall i \in I, \forall j \in J : d_{ij} > S \\ & x_j \in \mathbb{B}, \quad \forall j \in J \\ & y_{ij} \in \mathbb{B}, \quad \forall i \in I, \forall j \in J. \end{aligned}$$

现在是分解模型：

$$\begin{aligned} \max \quad & \sum_{i \in I} \sum_{j \in J} v_i y_{ij} \\ \text{s.t.} \quad & y_{ij} \leq x_j, \quad \forall i \in I, \forall j \in J \\ & \sum_{j \in J} y_{ij} \leq 1, \quad \forall i \in I \\ & \sum_{j \in J} x_j = p \end{aligned}$$

## 附录B 部分习题解答

$$y_{ij} = 0, \quad \forall i \in I, \forall j \in J : d_{ij} > S$$
$$x_j \in \mathbb{B}, \quad \forall j \in J$$
$$y_{ij} \in \mathbb{B}, \quad \forall i \in I, \forall j \in J.$$

(b) 对于单索引模型，我们使用相同的变量 $x_j$ 来表示设施 $j$ 是否被建设，但不再使用变量 $y_{ij}$ 来表示客户 $i$ 是否在 $j$ 处得到服务，而是为每个客户 $i \in I$ 定义变量 $z_i$，以表示该客户是否能被一个实际已安装的设施所服务：

$$\max \sum_{i \in I} v_i z_i$$
$$\text{s.t.} \quad z_i \le \sum_{j \in J : d_{ij} \le S} x_j, \quad \forall i \in I$$
$$\sum_{j \in J} x_j = p$$
$$x_j \in \mathbb{B}, \quad \forall j \in J$$
$$z_i \in \mathbb{B}, \quad \forall i \in I.$$

第一个约束有效地允许 $z_i$ 在至少有一个设施在其可达范围内被安装时得到服务。因此，我们将此模型称为覆盖模型。
我们实现了所有三个模型，并生成了具有以下维度的随机实例。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_337_0.png)

![](img/348dec8ddc487993d0c40a0ca5a9ab74_338_0.png)

![](img/348dec8ddc487993d0c40a0ca5a9ab74_338_1.png)

![](img/348dec8ddc487993d0c40a0ca5a9ab74_338_2.png)

从这些实验中，我们可能会注意到几点：首先，在这种情况下，非聚合模型始终优于聚合模型，即使不关闭割生成也是如此。其次，对于非聚合模型，尤其是最大覆盖模型，求解器的选择似乎对求解时间没有显著影响。最后，更值得注意的是，覆盖模型在实例规模增大时表现得更好。请注意，创建 Pyomo 模型的时间大于求解它的时间。此外，建模所需时间的增长情况更差。请注意，所有三个模型都是等价的，并且每个模型都给出相同的最优解。

(c) 其思想是让我们的问题以一种方式求解，使得一个目标相对于另一个目标具有“优先级”。这可以通过两种方式实现：(i) 顺序求解两个问题，在第二轮中，我们通过一个约束“锁定”第一个问题的目标值；(ii) 为其中一个目标选择一个巧妙的惩罚项，以便两个问题可以一次性求解。我们在此选择第二种方法。

我们需要将 $x_i$ 变量引入目标函数，添加：

$$\sum_{j} w_j x_j.$$

$w_j$ 应为负数以在最大化时进行惩罚，但应选择较小的值，以免模糊主要目标。每增加一个被服务的客户，其价值应大于任何数量的设施保持关闭所能抵消的价值。选择

$$w_j = \frac{-\min(v_i)}{p+1}$$

是合适的，假设每个 $v_i$ 为正数。最后一个模型变为：

$$\begin{aligned}
\max \quad & \sum_{i \in I} v_i z_i + \sum_{j \in J} w_j x_j \\
\text{s.t.} \quad & z_i \leq \sum_{j \in J: d_{ij} \leq S} x_j, \quad \forall i \in I \\
& \sum_{j \in J} x_j \leq p \\
& x_j \in \mathbb{B}, \quad \forall j \in J \\
& z_i \in \mathbb{B}, \quad \forall i \in I.
\end{aligned}$$

其他两个模型可以以同样的方式修改。

(d) 现在是回顾在 Pyomo 中参数可以是可变的好时机。将参数 $p$ 定义为可变，允许为每个 $p$ 值修改并重新优化模型。我们随机生成的一个实例给出了以下帕累托前沿：

![](img/348dec8ddc487993d0c40a0ca5a9ab74_340_0.png)

我们可以看到，对于这个例子，尽管有预算限制，我们最多只能覆盖大约 88% 的客户。

**解答 4.1** 尽管规模较小，但本习题考虑的问题代表了许多实际应用，包括将飞机和机组人员分配到已安排的航班。

(a) 将每个事件表示为一个节点，如果事件 *t* 的开始时间不早于事件 *s* 的结束时间加上从 *s* 到 *t* 的行程时间，则从事件 *s* 向事件 *t* 画一条箭头。我们得到以下网络。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_340_1.png)

我们很容易看出，两个陪审团就足够了：一个参加 *a* 和 *e*，另一个按顺序参加 *b*、*c* 和 *d*。

为这个问题开发一个通用程序并不容易，但我们可以至少更好地表述它。事实上，我们正在寻找一组覆盖所有节点的最小的不同*路径*，并且没有两条路径共享任何节点，参见 [Wik23]。

事实证明，只要我们的图没有任何环，就可以通过在一个专门构建的图上找到最大流来解决此类问题的任何实例，该方法在 [BL23] 中有描述。我们构建一个网络，其中最大流问题将对应于尽可能多地将后续事件对与单个陪审团连接起来。在该图中，每个事件接收两个节点，$x$（该事件作为另一个事件的前驱）和 $y$（该事件作为另一个事件的后继），如果第一个事件可以先于后者发生，则我们将一个事件的 $x$ 节点与另一个事件的 $y$ 节点连接起来。此外，我们添加一个源节点 $s$，连接到所有 $x$ 节点，以及一个目标节点 $t$，连接到所有 $y$ 节点。我们假设每条弧的容量为 1。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_341_0.png)

其思想是，总流量越高，就有越多的事件对由同一个陪审团连接，我们总共需要的陪审团就越少。确定从 $s$ 到 $t$ 的最大流得到以下解，从中我们可以轻松恢复原始解。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_341_1.png)

(b) 每个事件接收开始和结束节点，并由连接它们的边表示。从事件的结束节点到可达范围内后续事件的开始节点创建额外的边。正如示例 4.1 中一样，从网络的开始到每个事件的开始添加一条边，从每个事件的结束到网络的结束添加另一条边。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_342_0.png)

在每条边上，我们在括号中注明应通过该边的流量的下限和上限。为确保每个事件都有一个陪审团，这些边的下限和上限都等于 1。所有其他边允许 0 到 5 的流量，这是事件的总数，因此也是所需陪审团的最大数量。

我们可以将此问题表述为一个最小成本流问题，其中每条边上的单位流量定价为 1。由于约束结构是流问题的结构，该问题是全幺模的，我们可以使用线性规划求解器找到最优解，该解将值 1 分配给变量：

$x_{s_e,f_e}, x_{s_d,f_d}, x_{f_b,s_c}, x_{s,s_a}, x_{f_a,s_e}, x_{s_b,f_b}, x_{s_a,f_a}, x_{f_d,t}, x_{f_e,t}, x_{s_c,f_c}, x_{f_c,s_d}, x_{s,s_b}$

并将 0 分配给所有其他变量。$v$ 的值为 2，因此两个陪审团就足够了。

以下是相应的 Pyomo 实现：

```python
def Scheduling(G, s="s", t="t", domain=pyo.Reals):
    m = pyo.ConcreteModel("Scheduling event juries")
    m.E = G.edges
    m.N = G.nodes

    def _bounds(m, s, t):
        return G.get_edge_data(s, t).get("lower", 0), G.get_edge_data(s, t).get("upper", None)

    m.x = pyo.Var(m.E, within=domain, bounds=_bounds)
    m.v = pyo.Var(within=domain)

    @m.Objective(sense=pyo.minimize)
    def obj(m):
        return m.v

    @m.Constraint(m.N)
    def flow_balance(m, n):
        rhs = m.v if n == s else -m.v if n == t else 0
        return (
            sum(m.x[e] for e in G.out_edges(n)) - sum(m.x[e] for e in G.in_edges(n))
            == rhs
        )

    return m
```

该解也可以在网络中看到：

![](img/348dec8ddc487993d0c40a0ca5a9ab74_343_0.png)

(c) 我们的问题变成了一个最小成本流问题，其中我们为每个对应于事件或行程的弧分配一个等于事件持续时间或行程时间的权重。由于约束没有变化，该问题仍然是全幺模的，可以使用线性规划求解器求解。
以下是相应的 Pyomo 实现：

```python
def SchedulingMinimumWorkingTime(G, s="s", t="t", domain=pyo.Reals):
    m = pyo.ConcreteModel("Scheduling event juries minimizing total working hours")
    m.E = G.edges
    m.N = G.nodes
    m.d = pyo.Param(m.E, initialize=nx.get_edge_attributes(G, "duration"))

    def _bounds(m, s, t):
        return G.get_edge_data(s, t).get("lower", 0), G.get_edge_data(s, t).get("upper", None)

    m.x = pyo.Var(m.E, within=domain, bounds=_bounds)
    m.v = pyo.Var(within=domain)

    @m.Objective(sense=pyo.minimize)
```

def obj(m):
    return sum(m.d[e] * m.x[e] for e in m.E)

@m.Constraint(m.N)
def flow_balance(m, n):
    rhs = m.v if n == s else -m.v if n == t else 0
    return (
        sum(m.x[e] for e in G.out_edges(n)) - sum(m.x[e] for e in G.in_edges(n))
        == rhs
    )

return m
```

解决方案不出所料，是使用五个评审团，因为这样在工作时间内就不会发生任何行程（无论如何都必须覆盖活动，因此问题简化为最小化总行程时间的问题）。

(d) 在这种情况下，前一个模型目标函数中的表达式被用作约束条件。约束矩阵现在包含了除0、1和-1之外的其他数字，这显然使其不是全幺模矩阵。因此，该问题无法仅用线性规划求解器解决——线性规划版本的解将是一个分数解，使用2.75个评审团，总工作时间为10小时。通过强制x变量为整数将其转化为混合整数线性规划，可以得到以下三个评审团的调度方案，总工作时间为9小时。

Pyomo模型如下所示：

```
def SchedulingLimitingTotalWorkingTime(G, s="s", t="t", domain=pyo.Reals):
    m = pyo.ConcreteModel("Scheduling event juries limiting total working hours")
    m.E = G.edges
    m.N = G.nodes
    m.d = pyo.Param(m.E, initialize=nx.get_edge_attributes(G, "duration"))
    m.d_max = pyo.Param(initialize=10, mutable=True)

    def _bounds(m, s, t):
        return G.get_edge_data(s, t).get("lower", 0), G.get_edge_data(s, t).get(
            "upper", None
        )

    m.x = pyo.Var(m.E, within=domain, bounds=_bounds)
    m.v = pyo.Var(within=domain)

    @m.Objective(sense=pyo.minimize)
    def obj(m):
        return m.v

    @m.Constraint()
    def limit_total_working_time(m):
        return sum(m.d[e] * m.x[e] for e in m.E) <= m.d_max

@m.Constraint(m.N)
def flow_balance(m, n):
    rhs = m.v if n == s else -m.v if n == t else 0
    return (
        sum(m.x[e] for e in G.out_edges(n)) - sum(m.x[e] for e in G.in_edges(n))
        == rhs
    )

return m
```

![](img/348dec8ddc487993d0c40a0ca5a9ab74_345_0.png)

(e) 在我们开始为添加了新约束的问题设计特殊方法之前，最好先验证一下没有该约束的解是否已经可行（在这种情况下它也将是最优的）。如果我们采用(a)的解，我们会发现覆盖*a*和*e*的评审团从10点开始，到18点结束，违反了最多六小时工作时间的限制。另一个评审团参加了三个活动，但在最大限制内。因此，我们需要另一个解决方案。

事实证明，对*每个评审团*施加限制会导致需要区分流量。我们最终得到了一个被称为*多商品流问题*的问题表述，这在实践中是出了名的难以解决。这里的想法是，我们假设最多有*K*种不同的商品可以流经网络（*K*的最佳上界是活动的总数，即*K* = 5）。每种这样的流将对应于通过系统的一条路径，我们将为每种流分别施加流量平衡约束，并且也将为每种流分别计算在活动和行程中花费的总时间。以下是针对具有源节点*s*和目标节点*t*的一般图*G* = (*V*, *E*)的数学模型：

min $\sum_{k \in \{1, \dots, K\}} \sum_{j: (s,j) \in E} x_{sjk}$

s.t. $\sum_{i \in V: (i,j) \in E} x_{ijk} - \sum_{i \in V: (j,i) \in E} x_{jik} = b_j, \quad \forall j \in V, \forall k \in \{1, \dots, K\}$

$$\sum_{(i,j)\in E} x_{ijk}w_{ij} \leq 6, \quad \forall k \in \{1,\dots,K\}$$
$$l_{ij} \leq \sum_{k\in\{1,\dots,K\}} x_{ijk} \leq u_{ij}, \quad \forall (i,j) \in E$$
$$x_{ijk} \in \mathbb{B}, \quad \forall (i,j) \in E, \forall k \in \{1,\dots,K\},$$

其中 $b_s = 1$, $b_t = -1$，其他情况下 $b_j = 0$。第一个约束不过是一系列流量平衡约束，强制与商品（评审团）*k*对应的流成为一条路径。第二个约束施加了每个商品（评审团）的总工作时长约束。第三个约束表明每个活动必须至少被一条路径覆盖。

在我们的问题实例上实现的上述模型的解在下图中可视化，其中不同商品的流已用不同颜色区分。

![](img/348dec8ddc487993d0c40a0ca5a9ab74_346_0.png)

请注意，我们也可以使用上述问题表述来解决原始问题，只需移除总工作时间约束即可。

Pyomo实现如下：

```
def SchedulingLimitingIndividualWorkingTime(G, s="s", t="t",
    nof_events=len(events)):
    m = pyo.ConcreteModel("Scheduling event juries limiting individual working hours")
    m.E = G.edges
    m.N = G.nodes
    m.J = pyo.RangeSet(nof_events)
    m.EN = pyo.Set(
        initialize=[e for e in m.E if all("_" in x for x in e) and
                   e[0][-1] == e[1][-1]]
    )
    m.d = pyo.Param(m.E, initialize=nx.get_edge_attributes(G, "duration"))
    m.max_d = pyo.Param(initialize=6, mutable=True)

m.x = pyo.Var(m.E, m.J, within=pyo.Binary)
m.v = pyo.Var(m.J, within=pyo.Reals)

@m.Objective(sense=pyo.minimize)
def obj(m):
    return sum(m.v[j] for j in m.J)

@m.Constraint(m.N, m.J)
def flow_balance(m, n, j):
    rhs = m.v[j] if n == s else -m.v[j] if n == t else 0
    return (
        sum(m.x[e, j] for e in G.out_edges(n))
        - sum(m.x[e, j] for e in G.in_edges(n))
        == rhs
    )

@m.Constraint(m.J)
def limit_duration(m, j):
    return sum(m.d[e] * m.x[e, j] for e in m.E) <= m.max_d

@m.Constraint(m.EN)
def attend_all_events(m, u, v):
    return sum(m.x[(u, v), j] for j in m.J) == 1

return m
```

**解 5.1** 我们可以通过使用额外的变量 $w_i$ 和额外的约束来使目标函数线性化。目标变为 $\sum_{i=1}^n w_i$，需要包含的额外约束是 $w_i \geq i + a_1^T y$ 和 $w_i \geq i(1 + a_2^T x)$，其中 $i = 1, \dots, n$。
为了线性化第一个约束，我们将不等式两边乘以 $1 + y_i$（由于 $y_i \geq 0$，这严格为正），得到 $1 + b_i x_i \leq 1 + y_i$。
为了线性化第二个约束，我们可以在两边取自然对数 $\ln(\cdot)$，得到以下线性约束：
$$1 + 3a_2^T x \leq 0.$$
由于 $\ln(\cdot)$ 是一个递增函数，不等号 $\leq$ 保持不变。将所有这些要素组合在一起，等价的线性优化问题是

$$\begin{aligned}
\min \quad & \sum_{i=1}^n w_i \\
\text{s.t.} \quad & w_i \geq i + a_1^T y, \quad \forall i \\
& w_i \geq i \left(1 + a_2^T x\right), \quad \forall i \\
& 1 + b_i x_i \leq 1 + y_i, \quad \forall i \\
& 1 + 3a_2^T x \leq 0 \\
& x, y \geq 0.
\end{aligned}$$

## 附录B 部分习题解答

**解 6.1** 设 $x_i$ 和 $y_i$ 分别表示部门 $A$ 和 $B$ 在第 $i$ 周工作的小时数。此外，设 $w_i$ 为第 $i$ 周生产的商品数量，$u_i$ 为第 $i$ 周结束时的存储产品数量，$l_{Ai}$ 为第 $i$ 周部门 $A$ 应工作的最少小时数，$u_{Ai}$ 为最多小时数。符号 $l_{Bi}$ 和 $u_{Bi}$ 用于部门 $B$。使用这些符号，我们可以将问题陈述如下：

$$\min \sum_{i=1}^n (x_i + y_i)$$
$$\text{s.t.} \quad \sqrt{x_i}\sqrt{y_i} \geq w_i, \quad i = 1, \dots, n$$
$$\sum_{j=1}^i w_j - u_i = \sum_{j=1}^i d_j, \quad i = 1, \dots, n$$
$$0 \leq u_i \leq C, \quad i = 1, \dots, n$$
$$w_i \geq 0, \quad i = 1, \dots, n$$
$$l_{Ai} \leq x_i \leq u_{Ai}, \quad i = 1, \dots, n$$
$$l_{Bi} \leq y_i \leq u_{Bi}, \quad i = 1, \dots, n.$$

注意 $\sqrt{x_i}\sqrt{y_i} \geq w_i$ 等价于 $w_i^2 \leq x_i y_i$。因此，上述问题等价于

$$\min \sum_{i=1}^n (x_i + y_i)$$
$$\text{s.t.} \quad \sum_{j=1}^i w_j - u_i = \sum_{j=1}^i d_j, \quad i = 1, \dots, n$$
$$(2w_i, x_i - y_i, x_i + y_i) \in \mathbf{K}_{\text{SOCO}}^3, \quad i = 1, \dots, n$$
$$0 \leq u_i \leq C, \quad i = 1, \dots, n$$
$$w_i \geq 0, \quad i = 1, \dots, n$$
$$l_{Ai} \leq x_i \leq u_{Ai}, \quad i = 1, \dots, n$$
$$l_{Bi} \leq y_i \leq u_{Bi}, \quad i = 1, \dots, n.$$

## **解 7.1**

(a) 一个明显的不确定性是每段道路上的行驶速度。
这种不确定性有两个主要来源：交通状况和我们的能力（车辆类型、驾驶员技能等）。
另一个不确定性是旅途中每段道路的可达性。
不同的地点可能有不同的不确定性来源：世界上某些地区可能受天气严重影响，例如雨季的非洲土路。
像谷歌这样的软件巨头拥有丰富的数据，可以从中做出准确的预测。
人们只能猜测在优化过程中如何考虑这种预测的不确定性。

## 附录B 部分习题解答

我们推测观察到了某种鲁棒性，因为用户会因到达时间远晚于预测或经常因障碍物被迫改道而感到极其烦恼。

(b) 这样的引入是考虑随机优化的一个绝佳契机。

(c) 生命攸关意味着错误可能是致命的。这听起来是鲁棒优化的一个绝佳案例。

(d) 使模型具有鲁棒性或随机性会增加模型的复杂性。简单的技巧很可能是这里的解决之道。

**解 8.1** 一个不含不确定性的最短路问题基本表述为

$$
\min \sum_{(i,j) \in E} x_{ij}w_{ij} \\
\text{s.t.} \sum_{(s,i) \in E} x_{si} = 1 \\
\sum_{(i,t) \in E} x_{it} = 1 \\
\sum_{(i,j) \in E} x_{ij} - \sum_{(j,k) \in E} x_{jk} = 0, \quad \forall j \in V \setminus \{s,t\} \\
x_{ij} \in \mathbb{B}, \quad \forall (i,j) \in E.
$$

如我们所见，不确定性仅存在于目标函数中，因此我们需要推导其最坏情况值。我们可以直接应用适用于此情况的预算不确定性集公式，但也可以从头推导悲观化问题的对偶。这个悲观化问题是

$$
\max \sum_{(i,j) \in E} x_{ij}(1 + z_{ij})w_{ij} \\
\text{s.t.} \quad 0 \leq z_{ij} \leq 1, \quad \forall (i,j) \in E \\
\sum_{(i,j) \in E} z_{ij} \leq \Gamma.
$$

我们可以通过如下定义的拉格朗日函数推导其对偶：

$$
L(\boldsymbol{x}, \alpha, \beta) = \sum_{(i,j) \in E} x_{ij}(1 + z_{ij})w_{ij} + \sum_{(i,j) \in E} \alpha_{ij}(1 - z_{ij}) + \beta \left( \Gamma - \sum_{(i,j) \in E} z_{ij} \right) \\
= \sum_{(i,j) \in E} (x_{ij}w_{ij} + \alpha_{ij}) + \beta \Gamma + \sum_{(i,j) \in E} (x_{ij}w_{ij} - \alpha_{ij} - \beta) z_{ij}.
$$

在此背景下，我们可以看到对偶函数是

$$
g(\alpha, \beta) = \sup_{\alpha \geq 0, \beta \geq 0} L(\boldsymbol{x}, \alpha, \beta) \\
= \begin{cases} \sum_{(i,j) \in E} (x_{ij}w_{ij} + \alpha_{ij}) + \beta \Gamma, & \text{if } x_{ij}w_{ij} \leq \alpha_{ij} + \beta \quad \forall (i,j) \in E \\
+ \infty, & \text{otherwise.} \end{cases}
$$

悲观化问题的对偶是求该函数最小值的问题。因此，将其嵌入我们原始的优化问题表述中以得到以下鲁棒问题表述是合理的：

$$
\min \sum_{(i,j) \in E} (x_{ij}w_{ij} + \alpha_{ij}) + \beta\Gamma \\
\text{s.t.} \sum_{(s,i) \in E} x_{si} = 1 \\
\sum_{(i,t) \in E} x_{it} = 1 \\
\sum_{(i,j) \in E} x_{ij} - \sum_{(j,k) \in E} x_{jk} = 0, \quad \forall j \in V \setminus \{s,t\} \\
x_{ij}w_{ij} \le \alpha_{ij} + \beta, \quad \forall (i,j) \in E \\
x_{ij} \in \mathbb{B}, \quad \forall (i,j) \in E \\
\alpha_{ij} \ge 0, \quad \forall (i,j) \in E \\
\beta \ge 0.
$$

这个问题不是全幺模的，因为可以构造出最优解为分数解的问题实例。例如，考虑一个包含顶点 $s$、$t$、$u_1$、$u_2$ 和四条弧的网络，其长度如下：$w_{su_1} = w_{su_2} = 0$，$w_{u_1t} = w_{u_2t} = 1$，且 $\Gamma = 1$。可以验证，在没有整数约束的情况下，可以得到最优解 $x_{su_1} = x_{su_2} = x_{u_1t} = x_{u_2t} = 0.5$，其最坏情况目标函数值为 1.5。相比之下，两个可用的整数解都得到最坏情况目标函数值为 2：

$$
x_{su_1} = x_{u_1t} = 1, \quad x_{u_2t} = x_{su_2} = 0
$$

以及

$$
x_{su_1} = x_{u_1t} = 0, \quad x_{su_2} = x_{u_2t} = 1.
$$

**解 9.1** 设 $x_{ij}$ 表示我们从仓库 $i$ 调动到仓库 $j$ 的车辆容量。注意，我们总可以取这个量为非负的，即 $x_{ij} \ge 0$，因为如果我们将容量从仓库 $j$ 调动到仓库 $i$，我们可以取 $x_{ij} = 0$，而其“镜像”变量 $x_{ji} \ge 0$ 为非负。注意到在需求实现前调动车辆的成本为 $\sum_{i \ne j} c_{ij}x_{ij}$，利润最大化问题的第一阶段问题可以写成如下形式：

$$
\max \quad -\sum_{i \ne j} c_{ij}x_{ij} + \mathbb{E}Q(\boldsymbol{x}, \boldsymbol{z}) \\
\text{s.t.} \quad \boldsymbol{x} \ge 0.
$$

第一阶段问题之后，仓库 $i$ 的新容量（我们记为 $l_i$）等于初始值 $s_i$，减去我们从仓库 $i$ 调出的容量，加上我们调入仓库 $i$ 的容量，即，

$$
l_i = s_i - \sum_{j \ne i} x_{ij} + \sum_{j \ne i} x_{ji}.
$$

第二阶段问题描述了在每个仓库发生的情况，其目标是在我们已经决定如何在仓库之间调动多少容量 $\boldsymbol{x}$ *之后*，并且在需求 $\boldsymbol{z}$ *实现时*，最大化利润。设 $y_{ij}$ 为第二阶段变量，表示我们决定在仓库 $i$ 满足的从 $i$ 到 $j$ 的需求数量。显然，$0 \le y_{ij} \le z_{ij}$，但同时，每个仓库不能超过可用的车辆容量，因此 $\sum_{j \ne i} y_{ij} \le l_i$。显然，在每个仓库 $i$，我们获得的利润等于从该仓库调出的总需求，即 $\sum_{j \ne i} q_{ij} y_{ij}$。基于这些考虑，第二阶段问题变为

$$
Q(\mathbf{x}, \mathbf{z}) := \max_{i \ne j} \sum q_{ij} y_{ij} \\
\text{s.t.} \sum_{j \ne i} y_{ij} \le s_i - \sum_{j \ne i} x_{ij} + \sum_{j \ne i} x_{ji}, \\
y_{ij} \le z_{ij}, \\
\mathbf{y} \ge 0.
$$

**解 10.1** 这个问题可以解释如下：$x$ 是对不确定量 $\max\{4 - 2z, z - 2\}$ 的值所做的“猜测”，在观察到 $z$ 之后，$y_1$ 是必须加到 $x$ 值上的两倍昂贵的“额外量”，以获得至少等于 $\max\{4 - 2z, z - 2\}$ 的数。给定区间 $[0, 4]$，我们知道 $\max\{4 - 2z, z - 2\}$ 取到的最大值是 4，因此选择大于此值的 $x$ 没有意义，所以我们只能考虑 $x \in [0, 4]$。

为了计算补偿函数 $\mathbb{E}Q(x, z)$，我们需要计算期望值。我们将根据 $z \le 2$ 或 $z > 2$ 分为两种情况，每种情况的概率均为 0.5。

如果 $z \le 2$，那么如果 $4 - 2z \le x$（条件概率为 $x/4$），在这种情况下我们可以设 $y = 0$；或者如果 $x > 4 - 2z$（条件概率为 $1 - x/4$），在这种情况下，平均而言，$y$ 将需要等于 $(4 - x)/2$。

如果 $z > 2$，那么如果 $x \ge 2$，我们可以设 $y = 0$。否则，以条件概率 $x/2$，我们将有 $x \ge z - 2$；以条件概率 $1 - x/2$，我们将有 $x < z - 2$，在这种情况下，平均而言，$y$ 将需要等于 $(2 - x)/2$。

一般来说，我们有以下补偿函数的表述：

$$
\mathbb{E}Q(x, z) = \begin{cases} \frac{1}{2} 2 (1 - x/4) (2 - x/2), & \text{if } 2 \le x \le 4 \\
\frac{1}{2} 2 \left( (1 - x/4) (2 - x/2) + (1 - x/2)^2 \right), & \text{if } 0 \le x \le 2. \end{cases}
$$

我们可以通过解析方法最小化函数 $x + \mathbb{E}Q(x, z)$，将其导数设为 0，得到最优点 $x^* = 4/3$，其期望性能等于 2.333。

对于 $z$ 的平均值 2 所得到的解将是 $x = 0$，其相应的平均性能将等于 3，因此明显劣于最优随机解。

## 参考文献

[ADV23] Martin S. Andersen, Joachim Dahl, and Lieven Vandenberghe. *CVXOPT – Python Software for Convex Optimization*. 2023. URL: https://cvxopt.org/index.html [accessed November 2023].

[App+07] David L. Applegate et al. *The Traveling Salesman Problem: A Computational Study*. Princeton Series in Applied Mathematics. Princeton University Press, 2007.

[BJS10] M. S. Bazaraa, John J. Jarvis, and Hanif D. Sherali. *Linear Programming and Network Flows*. John Wiley & Sons Inc, 2010.

[BL11] John R Birge and Francois Louveaux. *Introduction to Stochastic Programming*. Springer Science & Business Media, 2011.

[BL23] Michelle Bodnar and Andrew Lohr. *Introduction to Algorithms – CLRS, Chapter 26 Problems*. 2023. URL: https://walkccc.me/CLRS/Chap26/Problems/26-2/ [accessed November 2023].

[BS04] Dimitris Bertsimas and Melvyn Sim. “The price of robustness.” *Operations Research* 52.1 (2004), pp. 35–53. https://doi.org/10.1287/opre.1030.0065.

[BV04] Stephen Boyd and Lieven Vandenberghe. *Convex Optimization*. Cambridge University Press, 2004.

[Coo] W. Cook. *The Traveling Salesman Problem*. www.math.uwaterloo.ca/tsp/index.html.

[CR74] Richard Church and Charles ReVelle. “The maximal covering location problem.” *Papers of the Regional Science Association* 32.1 (1974), pp. 101–118. https://doi.org/10.1007/BF01942293.

[Dia+23a] Steven Diamond et al. *CVXPY – A Python Library for Convex Optimization Problems*. 2023. www.cvxpy.org/ [accessed November 2023].

[Dia+23b] Steven Diamond et al. *Disciplined Convex Programming (DCP) Rules – CVXPY Tutorial*. 2023. www.cvxpy.org/tutorial/dcp/index.html [accessed November 2023].

[Dij22] Edsger W. Dijkstra. “A note on two problems in connexion with graphs.” In: *Edsger Wybe Dijkstra: His Life, Work, and Legacy*. Morgan Claypool, 2022, pp. 287–290.

[DV04] D. P. De Farias and B. Van Roy. “On constraint sampling in the linear programming approach to approximate dynamic programming.” *Mathematics of Operations Research* 29.3 (2004), pp. 462–478.

[For+] John Forrest et al. *COIN-OR CBC User’s Manual*. https://coinor.github.io/Cbc/intro.html [accessed November 2023].

[GPS02] Christelle Guéret, Christian Prins, and Marc Sevaux. *Applications of Optimization with Xpress-MP*. Dash Optimization, 2002.

[Hal+] Julian Hall et al. *Highs Solver*. https://highs.dev/ [accessed November 2023].

[Har+17] William E. Hart et al. *Pyomo – Optimization Modeling in Python*, 2nd ed. Springer International Publishing, 2017. https://doi.org/10.1007/978-3-319-58821-6.

[Har15] Ford W. Harris. “Operations and cost.” *Factory Management Series* 48 (1915), p. 52.

[KIG14] Serkan Kiranyaz, Turker Ince, and Moncef Gabbouj. “Optimization techniques: an overview.” *Multidimensional Particle Swarm Optimization for Machine Learning and Pattern Recognition*. Springer, 2014, pp. 13–44. https://doi.org/10.1007/978-3-642-37846-1_2.

[Kit11] Mitri Kitti. *History of Optimization*. 2011. www.mitrikitti.fi/opthist.html [accessed 15 October 2021].

[KY91] Hiroshi Konno and Hiroaki Yamazaki. “Mean-absolute deviation portfolio optimization model and its applications to Tokyo Stock Market.” *Management Science* 37.5 (1991), pp. 519–531.

## 参考文献

[Loh13] Volker Lohweg. *Banknote Authentication*. 2013. https://doi.org/10.24432/C55P57.

[Loz18] Christian Carballo Lozano. *Modeling and Optimization of a Weekly Workforce with Python and Pyomo*. 2018. https://bit.ly/3IHmEcm [访问于 2023年9月26日].

[Mos23a] Mosek. *Exponential Cone – MOSEK Modeling Cookbook*. 2023. http://docs.mosek.com/modelingcookbook/expo.html [访问于 2023年11月].

[Mos23b] Mosek. *Power Cone – MOSEK Modeling Cookbook*. 2023. http://docs.mosek.com/modelingcookbook/powo.html [访问于 2023年11月].

[NW82] Subhash C. Narula and John F. Wellington. “The minimum sum of absolute errors regression: A state of the art survey.” *International Statistical Review / Revue Internationale de Statistique* 50.3 (1982), p. 317. https://doi.org/10.2307/1402501.

[Pos+23] Krzysztof Postek et al. *Companion JupyterBook for “Hands-On Mathematical Optimization with Python”* 2023. https://mobook.github.io/MO-book/intro.html.

[Pyo23] Pyomo Development Team. *Pyomo Documentation*. 2023.

[Pyt23] Python. *Python 3 Documentation – Input and Output*. Python Software Foundation, 2023. https://docs.python.org/3/tutorial/inputoutput.html [访问于 2023年11月].

[San23] Sandia. *Rotated Quadratic Cone – Pyomo Documentation*. Sandia National Laboratories, 2023. https://bit.ly/3x3McOi [访问于 2023年11月].

[Sch03] Alexander Schrijver. *Combinatorial Optimization: Polyhedra and Efficiency*. Springer, 2003.

[SDR14] Alexander Shapiro, Darinka Dentcheva, and Andrzej Ruszczyński. *Lectures on Stochastic Programming: Modeling and Theory*. SIAM, 2014.

[Smi+] Kevin D. Smith et al. *PEP 318 – Decorators for Functions and Methods*. Python Software Foundation, 2023. https://peps.python.org/pep-0318/ [访问于 2023年11月].

[WB06] Andreas Wächter and Lorenz T Biegler. “On the implementation of an interior-point filter line-search algorithm for large-scale nonlinear programming.” *Mathematical Programming* 106.1 (2006), pp. 25–57.

[Wik23] Wikipedia. *Path Cover*. 2023. https://en.wikipedia.org/wiki/Path_cover [访问于 2023年11月].

[Wil13] H. Paul Williams. *Model Building in Mathematical Programming*. John Wiley & Sons, 2013.

## 索引

- 准确率分数, 156
- 飞机轮班问题, 204
- 弧, 94
- 平衡约束, 93
- 障碍项, 40
- 基本解, 39
- 大$M$法, 57
- 双线性项, 132
- 二元分类器, 154
- 二元变量, 50
- 混合问题, 130, 249
- 开花算法, 115
- 盒式不确定集, 219
- 分支定界, 74
- 预算不确定集, 220
- 标准形, 17
- 基数约束不确定集, 220
- 机会约束, 249
- 色数, 116
- Chvátal–Gomory 割, 78
- 列与约束生成 CCG, 274
- 列生成, 294
- 互补松弛性, 37
- 复杂性理论, 6
- 条件风险价值 (CVaR), 256
- 锥, 174, 179, 180
    - 凸锥, 180
    - 对偶锥, 191
    - 指数锥, 182
    - 冰淇淋锥, 180
    - 线性锥, 180
    - 洛伦兹锥, 180
    - 半正定锥, 194
    - SDO 锥, 194
    - 二阶锥, 180
    - SOCO 锥, 180
- 锥优化, 148
- 锥优化问题, 174
- 锥可表示性, 187
- 锥旋转约束, 198
- 约束, 3, 4
- 凸函数, 135
- 凸优化问题, 137
- 凸二次问题, 146
- 凸集, 135
- 割, 112
- 割消去算法, 102
- 割平面法, 78
- 环消去算法, 102
- 决策变量, 2, 4
- 分解算法, 277
- 设计矩阵, 140
- Dijkstra 算法, 103
- 有向弧, 94
- 规范凸规划, 137, 153
- 析取规划, 56
- 离散度量, 255
- 对偶锥, 192
- 对偶问题, 33, 34
- 对偶间隙, 149
- 最早交货期 (EDD), 69
- 经济调度, 257
- 边, 94
- 有效前沿, 88, 189
- 平均场景期望值 (EVM), 243
- 指数风险规避, 256
- 表达式, 3
- 设施选址, 78
- 可行集, 4
- 特征, 154
- 先进先出 (FIFO), 69
- 机队分配问题, 204
- 流, 95
- 流守恒, 95
- 流平衡, 95
- 甘特图, 69
- 全局最优解, 4, 134
- 图着色, 115
- 图着色问题, 115
- 硬间隔分类器, 158
- 铰链损失函数, 158
- 匈牙利算法, 114
- 单个机会约束, 250
- 不可行问题, 37
- 内点法, 38
- 联合机会约束, 251
- Karush–Kuhn–Tucker (KKT) 条件, 151
- 核技巧, 166
- 背包问题, 56
- 拉格朗日对偶问题, 148
- 拉格朗日对偶函数, 148
- 拉格朗日松弛, 147, 148
- 字典序优化, 87, 88
- 线性优化 (LO), 15
- 线性松弛, 73
- 局部最优解, 6, 134
- 对数凹, 252, 253
- 逻辑回归, 190
- 机器调度, 69
- Markowitz 投资组合优化, 143
- 矩阵
    - Gram 矩阵, 163
    - 关联矩阵, 115
    - 不定矩阵, 138
    - 负（半）定矩阵, 138
    - 正（半）定矩阵, 138
    - 全单模矩阵, 98
- Matthews 相关系数, 157
- 最大流问题, 94, 111
- 最大权重二部匹配问题, 111
- 最大化问题, 4
- 最大覆盖, 87
- 最大匹配问题, 113
- 最大流问题, 见最大流问题
- 均值-标准差模型, 256
- 均值-方差模型, 256
- 最小费用流问题, 102
- 最小割问题, 112
- 混合整数线性优化 (MILO), 48
- 滚动时域优化, 282
- 网络, 91
- 网络单纯形算法, 102
- 网络结构, 92
- 报童问题, 241
- 节点, 94
- 标称值, 214
- 非负象限, 180
- NP-完全性, 56
- 目标函数, 2, 4
- 最优解, 3
- 最优性证书, 33
- 普通最小二乘 (OLS), 139
- 过拟合, 246
- Pareto 前沿, 88
- 悲观化子问题, 222
- 多面体, 143
- 多胞形, 75, 143
- 混合问题, 131
- 精确率, 154, 157
- 原问题
    - 凸原问题, 148
    - 线性原问题, 33
- 二次正则化项, 160
- 随机采样问题, 255
- 补救行动, 295
- 补救函数, 265
- 正则化, 158
- 风险规避参数, 255
- 风险度量, 255
- 鲁棒对应问题, 220
- 鲁棒 MILO, 214
- 滚动时域优化, 282
- 样本平均近似 (SAA), 246, 266
- 场景, 214
- 第二阶段成本函数, 265
- 灵敏度, 154, 157
- 最短路径问题, 102
- 单纯形法, 38
- 松弛变量, 39
- 软间隔分类器, 158
- Softplus 函数, 182
- 求解器, 5
- 源节点, 93
- 强对偶性, 37, 149
- 下水平集, 142
- 数独, 88
- 目标节点, 93
- 测试集, 155
- 训练集, 155
- 运输问题, 106
- 旅行商问题, 115
- 无界问题, 37
- 不确定集, 214
- 无向边, 94
- 有效不等式, 78
- 随机解的价值 (VSS), 245
- 风险价值 (VaR), 256
- 顶点, 39