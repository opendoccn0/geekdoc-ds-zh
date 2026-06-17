

# 社会公益运筹学：SAS® 与 Python 实践者入门指南



### 关于本书

#### 本书涵盖哪些内容？

本书旨在展示运筹学（OR）方法论在旨在让世界变得更美好的应用中的实践。本书还提供了使用SAS和Python对运筹学问题进行建模和求解的技能与实用案例。

每个用例都是一个经过实施并证明成功的现实应用。我们使用SAS和Python来解决这些用例，旨在推动学生学习这两种编程语言以解决运筹学问题，并为教授们在课堂上选择侧重哪种技术提供了灵活性。

本书不涵盖运筹学理论或优化算法。相反，它专注于问题建模与公式化。

#### 本书适合谁阅读？

本书面向数据科学家、分析与运筹学从业者，以及对学习基于应用案例的优化建模感兴趣的研究生水平学生。

#### 本书的先决条件是什么？

需要具备线性代数知识（特别是代数求和语法）。

#### 关于示例，我应该了解什么？

书中的所有示例均使用SAS和Python进行公式化，为读者提供了有用的编码语法。所有应用均基于真实的Data4Good项目。

#### 用于开发本书内容的软件

SAS OPTMODEL 和 Python/Pyomo。

#### 示例代码和数据

您可以通过访问作者页面 https://support.sas.com/authors 来获取本书的示例代码和数据。

#### SAS OnDemand for Academics

本书兼容SAS OnDemand for Academics。如果您正在使用SAS OnDemand for Academics，请从此处开始：https://www.sas.com/en_us/software/on-demand-for-academics.html。

#### 练习解答在哪里？

部分问题的解答可在书末找到。

#### 我们希望听到您的声音

SAS Press的书籍由SAS用户为SAS用户撰写。我们欢迎您参与其开发，并欢迎您对正在使用的SAS Press书籍提供反馈。请访问 sas.com/books 以执行以下操作：

- 注册评审一本书
- 推荐一个主题
- 了解如何成为SAS Press作者的信息
- 提供对一本书的反馈

通过访问作者页面，您可以了解更多关于这些作者的信息，在那里您可以下载免费的书籍摘录、访问示例代码和数据、阅读最新评论、获取更新等：

- https://support.sas.com/summerville
- https://support.sas.com/pratt

#### 关于作者

![](img/b2cb81e31e2972c972d02d63930c3376_12_0.png)

Natalia Summerville是纪念斯隆-凯特琳癌症中心战略与创新部应用数据科学总监。她的团队开发数据分析产品，以支持医院战略、护理交付创新以及前沿的癌症研究。此前，她在SAS领导了一个由运筹学和机器学习专家组成的团队，为医疗保健、生命科学、零售和制造等行业的客户构建分析引擎。自2005年以来，Natalia一直在教授本科和研究生级别的运筹学、数据分析和机器学习课程，目前她是杜克大学的兼职教授。她对Data4Good运动充满热情，并一直与许多非营利和使命驱动型组织合作，为社会公益实施数据分析。她是INFORMS“Pro-Bono Analytics”委员会的成员，也是“Franz Edelman Award”委员会的成员。

![](img/b2cb81e31e2972c972d02d63930c3376_13_0.png)

Rob Pratt自2000年起在SAS工作，是分析研发部科学计算部的高级经理。他管理着一个开发团队，负责优化建模语言以及线性、混合整数线性、二次和锥优化求解器。他获得了代顿大学数学学士学位（辅修英语），以及北卡罗来纳大学教堂山分校数学硕士学位和运筹学博士学位。

通过访问作者页面，您可以了解更多关于这些作者的信息，在那里您可以下载免费的书籍摘录、访问示例代码和数据、阅读最新评论、获取更新等：
http://support.sas.com/summerville
http://support.sas.com/pratt

#### 献词

献给我们亲爱的、活泼的Naba的明亮记忆。您将永远活在我们心中。

## 第1章

### 引言：数学优化与Data4Good运动

Data4Good是一项广泛的倡议，涵盖了许多为非营利组织和/或以更广泛利益为使命的组织提供的分析实施类型。Data4Good项目的例子包括支持救灾的人道主义物流、癌症治疗创新、儿童游乐场的公平获取以及森林砍伐预测等。通常，由于这些组织可用于分析的预算有限，这些实施是由数据科学家和分析专业人士以无偿/志愿者身份完成的。在过去的十年里，Data4Good运动显著扩展，激励越来越多的分析专业人士运用他们的技能来支持使命驱动型组织。

然而，这些应用大多集中在描述性/诊断性分析，有时是预测性分析，而很少涉及规范性分析。传统上，只有分析成熟的组织才会构建包含优化模型的端到端规范性分析引擎。这主要是因为正确公式化优化模型通常需要博士级别的专业数学知识（且这类知识稀缺）、支持这些公式化的可用数据，以及建立专注于用户采纳和最终价值的新决策支持系统的既定流程。尽管Data4Good中的优化项目（相对于描述性和预测性建模项目）数量较少，但我们坚信优化工具可以成为帮助这些使命驱动型组织做出更好决策并更高效地利用其非常有限资源的关键。

在本书中，我们介绍了优化建模概念，这些概念可以帮助任何组织提高效率，但侧重于Data4Good应用。本书讨论的所有应用都来自经过验证的真实实施，尽管为了教学目的常常进行了简化。

我们希望通过学习本书，您不仅能熟悉优化建模和脚本编写（使用SAS和Python），还能了解到优化如何让世界变得更美好的暖心应用。

## 第2章

### 数学优化全景

数学优化为组织提供可操作的洞察和结果，其根本目标是提高组织效率。这种价值驱动的关注点将优化置于规范性分析的顶端，该领域为那些决定利用数据构建和实施优化工具的组织带来最高的竞争优势。但在深入探讨数学优化的定义和具体特征之前，让我们先回顾一下三个主要的高级分析领域及其相互关系。

#### 2.1 高级分析领域

高级分析通常根据其用途和对组织的竞争优势被分为三类（或四类，取决于来源）。这些领域是描述性/诊断性（一些作者将其分为两个独立类别）、预测性和规范性，如图2.1所示。

#### 2.1 高级分析领域

##### 描述性/诊断性分析

描述性和/或诊断性分析侧重于利用数据分析来理解发生了什么以及为何发生。除了散点图和相关性分析等基础数据分析技术外，最常用的高级分析模型包括：

- 聚类分析（无监督机器学习），用于理解观测组及其相似性
- 网络分析，用于描述互联数据中的模式
- 回归分析（监督机器学习），用于理解因果关系

例如，我们可能希望利用聚类技术，根据实验室测试的分子特征来理解患者群体之间的差异。我们也可能希望利用回归模型，识别影响墙板制造关键质量指标的最相关生产设置。

##### 预测性分析

预测性分析利用统计分析来预测未来状态。除了同比和移动平均等朴素预测技术外，一些典型的预测模型包括：

- ARIMA模型（时间序列预测），用于从过去的序列数据中提取历史模式，并利用这些历史模式预测未来的观测值
- 循环神经网络（监督机器学习），用于基于先前状态及其相互作用来预测未来状态

例如，时间序列模型可以预测特定杂货店的每周产品销售额，或预测医院产科病房的每日预期入院人数。

##### 规范性分析

规范性分析侧重于提供实现组织目标的最佳未来行动。除了基于启发式规则的方法和决策分析等技术外，最常用的高级分析工具包括：

- 优化，它包括业务问题的代数表示，涵盖相关目标、关键绩效指标（KPI）、规则和限制，以及寻找满足这些规则同时最大化或最小化这些KPI的最佳决策的数学算法
- 仿真模型，用于构建数字系统表示，包括相关参数的随机分布，并运行假设分析和评估决策选项
- 马尔可夫链，用于建模根据概率规则在状态之间进行转换的系统

例如，我们可能需要找到零售员工的最佳排班计划，旨在覆盖需求最高的班次，同时使用数学优化来最小化加班时间。

这三个高级分析领域密切相关，通常一个成功的分析实施需要所有这三个领域。例如，在优化模型中，我们经常需要纳入产品的预测需求，或制造设置与相关KPI之间的关系，而这又分别使用时间序列和回归模型。

#### 2.2 生成最优解决方案的流程

在彻底的数据探索、验证和预测模型构建（如果需要）之后，要通过数学优化生成最优解决方案，需要经历四个主要步骤。这些步骤在图2.2中突出显示。

我们首先需要将问题组装成一个优化结构，这包括识别以下组成部分（也在表2.1中呈现）：

表2.1：优化组成部分

| 优化组成部分 | 定义 | 示例 |
| :--- | :--- | :--- |
| 决策变量 | 可控操作 | 促销折扣<br>投资基金选择<br>教室分配给学生小组 |
| 约束条件 | 规则和限制 | 不让利润为负<br>保持在可用预算内<br>每个小组需要有一间教室 |
| 目标函数 | 关键绩效指标的目标 | 最大化收入<br>最小化最终库存<br>最大化教室利用率 |

- 决策变量是用户可以采取的可控操作。例如，定价分析师决定为特定产品分配多少价格促销折扣以及何时分配。
- 约束条件是限制这些决策的所有规则和限制。例如，促销折扣不得导致所有产品的利润为负。
- 目标函数是组织在此决策过程中希望实现的KPI的具体目标。例如，用户可能希望最大化收入。

在进入下一步之前，通常将这些组成部分用自然语言写出来会很有帮助。例如：

- 我需要决定如何为我的产品定价（决策变量）。
- 我希望实现最高收入（目标函数）。
- 利润不能为负（约束条件）。
- 每个产品的需求预计为 $100 - 0.2 * 价格$（约束条件）。

请注意，上面的需求方程（尽管为本示例进行了简化）需要一个解释价格与需求之间关系的预测模型。

一旦清楚理解了上述组成部分，我们需要使用适当的代数方法将此问题数学化地表述出来。例如：

```
最大化 \sum_{p} 需求_{p} \times 价格_{p}
约束条件 \sum_{p} (价格_{p} - 成本_{p}) \geq 0
需求_{p} = 100 - 0.2价格_{p} \quad \text{对于所有 } p \in 产品
价格_{p} \geq 0 \quad \text{对于所有 } p \in 产品
```

下一步是将代数公式用数学编程语言（如SAS OPTMODEL或Python Pyomo）表达出来，这些语言使用直观的编码语法，便于数学和代码之间的轻松转换。

最后一步是调用一个高效的算法（有时称为求解器）来生成最优解决方案。在上面的示例中，该算法将返回每个产品的最优价格，该价格将产生最大收入，同时确保利润非负。

#### 2.3 优化模型的类型

优化模型根据问题代数表示的数学特征进行分类，例如约束/目标函数的线性以及所使用的决策变量类型。一些最常用的优化模型包括线性规划（LP）、整数规划（IP）、混合整数线性规划（MILP）、非线性规划（NLP）和多目标优化。此列表并非详尽无遗。这些模型类型之间的差异如表2.2所示。

表2.2：最常用的优化类型

| 优化组成部分 | 线性规划 | 混合整数线性规划 | 非线性规划 | 多目标优化 |
| :--- | :--- | :--- | :--- | :--- |
| 决策变量 | 连续 | 连续、整数或二进制 | 连续 | 连续、整数或二进制 |
| 约束条件 | 线性 | 线性 | 非线性 | 线性或非线性 |
| 目标函数 | 一个 | 一个 | 一个 | 多于一个 |

网络优化模型值得特别提及。许多经过充分研究的公式，如最短路径或旅行商问题，都有MILP模型。然而，它们特定的结构特征使得专门的算法能够比典型的MILP算法（如分支定界法）更快地生成解决方案。因此，在适当的情况下，通常希望将MILP模型重新表述为网络模型，以利用其特定结构和专门算法。

#### 2.4 最优性与算法性能

一些优化问题可能非常复杂（涉及决策变量数量、约束数量、非线性以及变量的整数性等）。这种复杂性转化为解决方案算法可能运行时间很长，有时甚至无法达到最优解决方案。然而，在实践中，很多时候即使一个可行解不是全局最优的，它仍然可以比现状提供显著的业务价值。

#### 2.5 示例应用——医疗资源优化

2020年3月，COVID-19全球大流行迫使医院重新分配其大部分资源，以维持急诊室（ER）和重症监护室（ICU）的运转，从而满足民众日益增长的COVID-19紧急护理需求，并暂停了诊所和医院提供的许多择期手术和诊疗项目。SAS与克利夫兰诊所合作开发了一个数学模型，以支持关于重新开放这些可选服务的决策，同时考虑了人力、设备和COVID-19检测等方面的容量限制。

该问题被表述为一个多目标混合整数线性规划（MILP）数学模型。模型的组成部分描述如下。

###### 决策变量

该模型中的可控决策变量定义为选择重新开放的子服务及其重新开放日期。

###### 约束条件

子服务的重新开放和接收的患者数量必须遵守许多约束，其中最重要的有：

- 设施、其服务及其相应子服务的每项资源容量不得超过。
- 设施的ICU资源利用率不得超过指定的上限。
- 设施接收的患者数量绝不能超过最大预测需求。
- 所有设施每日急诊手术和接收患者的总数不应超过每日可用的快速检测数量。
- 如果某个子服务在某天于某个设施/服务线上开放，则应在剩余规划期内保持开放（逻辑条件）。

###### 目标函数

该模型有两个目标函数，旨在重启诊所的现金流，从而进一步支持紧急护理：

- 最大化总收入
- 最大化总利润

收入和利润是规划期内接收患者数量的函数。

更详细的信息以及完整代码可在 https://github.com/sassoftware/medical-resource-optimization 找到。

更多非常有用的优化模型示例及其SAS代码可在 https://support.sas.com/rnd/app/examples/ORexamples.html#MPE 找到。

## 第3章

### 用例结构与代码初始化

我们现在将描述每一章和用例的结构，以及运行本书所提供代码所需的代码初始化。这对于顺利学习用例及其相关章节至关重要。

#### 3.1 用例结构

每一章首先从高层次描述一种数学优化模型，并指向相关文献，以便读者深入了解模型和算法背后的理论。然后，通过用例进一步讨论这些概念，通常复杂度递增。每个用例的结构如下。

##### 3.1.1 引言

每个用例的引言部分对优化应用及其现实世界影响进行了高层次概述。本书中的所有用例都来自实际应用，并进行了一些修改，以使表述适合向读者介绍优化建模。本节还对原作者给予了应有的认可，并提供了读者可以找到更多关于原始应用信息的链接。

##### 3.1.2 问题定义

本节使用优化元素对应用进行形式化描述：目标/目标函数、规则/约束和控制/决策变量。

##### 3.1.3 数据与设置输入

我们大致区分两种类型的输入：数据和设置（尽管两者都可以从数据表中读取）。

- *数据输入*在此定义为通常从数据库提供的输入，可能非常大，例如，每种食品元素的成本、产品需求等。
- *设置输入*定义为应用程序用户可以修改以进一步塑造问题的单个数据点，例如，总预算、价格促销中包含的最大产品数量等。

每个用例都提供了一个详细的数据字典，其中包含代码中要读取的所有数据表。数据字典包含数据表的名称、变量、它们的类型以及每个变量的描述。最后，我们包含了每个表的简短快照（通常只有几条记录），以进一步了解数据结构。请注意，对数据结构的任何修改都需要相应的代码修改。

所有用例数据都以CSV文件的形式在本书的配套材料中提供。

##### 3.1.4 数学公式

在定义用例的约束和目标函数的方程之前，我们介绍了所有术语及其详细描述，包括维度（或集合）、数据参数（来自输入数据）、用户设置（硬编码或从输入设置表中读取）以及决策变量。

然后，我们使用前面详细说明的术语对所有约束进行数学公式化，并描述每个约束。最后，我们对目标函数进行数学公式化和描述。

##### 3.1.5 数学公式与SAS模型

在本节中，我们展示了表述用例所需的SAS OPTMODEL代码。为方便读者，我们将代码的每个部分与相关的数学公式相匹配，以促进读者对代码语法的理解。示例如表3.1所示。

表3.1：SAS代码示例

| 数学公式 | SAS代码 |
| :--- | :--- |
| $t \in \text{TIMES}$ | `set TIMES;` |
| $\text{capacity}$ | `num capacity = 40;` |
| $\text{NumStart}_t$ | `var NumStart {TIMES} >= 0 integer;` |
| $\sum_t \text{NumStart}_t \le \text{capacity}$ | `con CapacityCon:`<br>`sum {t in TIMES} NumStart[t] <= capacity;` |

##### 3.1.6 SAS输出

本节分享了运行代码后SAS OPTMODEL提供的摘要输出的屏幕截图。示例如图3.1所示。此输出包含一些相关信息，例如使用的求解器和算法的名称、解决方案状态（最优、不可行等）、目标函数的最优值（如果找到）以及与算法进展相关的更多信息。我们请求打印的任何额外值也会出现。

##### 3.1.7 数学公式与Python模型

与SAS OPTMODEL部分类似，这里我们使用Python的Pyomo包提供详细的语法，并将此语法与数学公式的每个部分相关联。示例如表3.2所示。

表3.2：Python代码示例

| 数学公式 | Python代码 |
| :--- | :--- |
| capacity | `m.capacity = Param()` |
| t ∈ TIMES | `m.times = Set()` |
| NumStart_t | `m.NumStart = Var(m.times, domain=NonNegativeIntegers)` |
| Σ_t NumStart_t ≤ capacity | `def Capacity_Rule(m):`<br>`    return (sum(m.NumStart[t] for t in m.times) <= m.capacity)`<br>`m.Capacity = Constraint(rule=Capacity_Rule)` |

##### 3.1.8 Python输出

本节分享了运行代码后Pyomo提供的摘要输出的屏幕截图。示例如图3.2所示。此输出包含一些相关信息，例如状态、终止条件、算法进展的一些统计信息以及我们请求打印的任何额外值。

```
- Status: ok
  Termination condition: optimal
  Statistics:
    Branch and bound:
      Number of bounded subproblems: 1
      Number of created subproblems: 1
  Error rc: 0
  Time: 0.042832136154174805

Optimum Total Shortage Value:
46.0
Max Shortage Value:
7.0
```

图3.2：Python输出

##### 3.1.9 输出结果

最后，我们提供了代码生成的输出结果的快照（几条记录），并解释了它们的含义。这些结果特指决策变量的最优值。

#### 3.2 代码初始化

在优化应用中，通常使用两种类型的软件：一种是代数表达数学模型的建模语言，另一种是求解问题的求解器。本书的重点是优化应用建模的艺术，因此我们主要依赖建模语言软件，特别是SAS的OPTMODEL和Python的Pyomo。然后我们调用

### 用例结构与代码初始化

将问题传递给相应的求解器以生成解决方案。这是优化从业者通常遵循的流程，除非问题规模超出现有求解器的处理能力，用户需要设计特定算法（有时是启发式算法）来为问题生成解决方案。

为了能够运行用例 SAS/Python 部分中展示的数学公式代码，我们鼓励读者打开随附的 `.sas` 和 `.ipynb` 文件。这些文件包含相关的设置代码行，例如：

- 将 CSV 文件导入适当的形式：SAS 数据集或 pandas DataFrame
- 调用相应的过程/包
- 将 SAS 数据集或 pandas DataFrame 读入定义的优化参数

这三个步骤在用例部分没有详细说明，读者需要直接从代码文件中获取正确的语法。

我们现在将描述每个软件所需的安装。

##### 3.2.1 SAS 代码初始化

本书使用 SAS Viya 中的 SAS Optimization 以及以下相关产品：

- 建模语言：OPTMODEL
- 求解器：LP、MILP、NLP、network
- 代码编辑器：SAS Studio

详细文档请参见 [SAS23]。我们强烈建议读者在需要时参考此文档以更好地理解语法，以及在需要调试代码时参考。

在本书出版时，SAS 提供两种免费试用选项，本书提供的代码可以在其中任何一种中运行：

- SAS Viya for Learners。https://www.sas.com/en_us/software/viya-for-learners.html 读者需要拥有学术电子邮件才能申请访问权限。此版本包含最新的 SAS 平台 SAS Viya，并包括 SAS OPTMODEL。根据您的学术机构，可能不允许上传个人数据。
- SAS OnDemand for Academics https://support.sas.com/en/software/ondemand-for-academics-support.html 读者不需要特定类型的电子邮件即可申请访问权限。此试用版基于 SAS 9 平台构建，功能可能比 SAS Viya 更有限。此选项中唯一的数据限制是与大小相关的。

同样需要提及的是，SAS 确实提供了一种替代公式语言 (sasoptpy)，支持在 Python 中编写模型同时调用 SAS 求解器。文档可在此处找到：https://sassoftware.github.io/sasoptpy

##### 3.2.2 Python 代码初始化

本书使用 Python 3.10.4 [dt22f] 和以下包：

- 建模语言：Pyomo 6.4.2。软件文档可在 [dt22e] 中找到，相关研究可在 [BHH+21] 和 [HWW11] 中找到。
- 求解器：GLPK 版本 5.0 和 IPOPT 版本 3.14.9。软件文档可在 [dt12] 和 [dt22a] 中找到，相关研究可在 [WB06] 中找到。
- 代码编辑器：Jupyter Notebook 6.4.12。文档可在 [dt22b] 中找到。
- 支持：pandas 1.4.3 和 NumPy 1.23.3。文档可在 [dt22d] 和 [dt22c] 中找到，相关研究可在 [dt20]、[WM10] 和 [HMvdW+20] 中找到。

## 第 4 章

### 线性规划

线性规划 (LP) 是一种基本的优化方法，构成了运筹学中其他几个领域的基础。本章首先回顾 LP 概念，然后介绍两个基于实际应用的用例，随后是与这些用例相关的练习题。

#### 4.1 概念回顾

*线性规划 (LP) 问题*是一种所有变量连续、目标函数线性且所有约束线性的优化问题。用数学符号表示，该问题是最大化或最小化线性函数 $\sum_{j=1}^n c_j x_j$，受线性约束 $\sum_{j=1}^n a_{i,j} x_j = b_i$（对于 $i \in \{1, \dots, m\}$）和 $\ell_j \le x_j \le u_j$（对于 $j \in \{1, \dots, n\}$）的限制。这里，$c_j$ 值称为*目标系数*，$a_{i,j}$ 值称为*约束系数*，$b_i$ 是*右端项*，$\ell_j$ 和 $u_j$ 分别是决策变量 $x_j$ 的*下界和上界*。通常，决策变量代表物理量，其中 $\ell_j = 0$ 且 $u_j = \infty$，但任一界可以是有限的或无限的。因为一切都是线性的，LP 问题也可以用矩阵-向量形式表示如下：最大化或最小化 $c^\top x$，受 $Ax = b$ 和 $\ell \le x \le u$ 的约束。为简单起见，这里使用的符号将每个约束表示为等式，但大多数 LP 求解器接受 $=$、$\le$ 和 $\ge$ 约束的任何组合。

要解决 LP 问题，有几种常见的替代算法：

- *原始单纯形法*，由 George Dantzig 于 1947 年设计，分两个阶段进行。第一阶段（“阶段 I”）找到一个满足所有约束的*可行*解，第二阶段（“阶段 II”）将可行解改进为一个既满足所有约束又优化目标函数的*最优*解。当您想要解决一系列 LP 问题，其中每个 LP 的可行解对后续 LP 也是可行时，此算法特别有用，这在向现有问题添加新决策变量时经常发生。*热启动*过程可以利用此结构跳过阶段 I，而不是从头开始。
- *筛选算法*是原始单纯形法的一种列生成变体，一次只考虑变量的一个小子集，并根据约减成本根据需要引入其他变量。当变量数量远大于约束数量时，此算法往往表现更好。
- *对偶单纯形法*同样分两个阶段进行，但在向问题添加新约束时（如在混合整数线性规划的分支定界算法中，将在第 5 章讨论）进行热启动时更高效。
- *网络单纯形算法*对于主要由网络结构组成的问题（例如最小成本网络流问题）是高效的。
- *内点算法*对于具有数百万决策变量的大型 LP 可能很高效，部分原因是它自然可以使用并行处理。
- *Dantzig-Wolfe 分解*对于约束矩阵具有块角结构的问题（即问题分解为多个子问题，这些子问题仅通过整体约束的一小部分相互链接）可以表现良好。有关 SAS 中自动 Dantzig-Wolfe 实现的更多信息，请参见 [SAS23] 中的分解算法章节。

SAS 提供所有这些 LP 算法，默认选择基于问题结构。*并发*选项可以在多个线程上同时运行多个 LP 算法，并在第一个算法完成时返回最优解。有关 SAS 中 LP 求解器的更多信息，请参见 [SAS23] 中的线性规划求解器章节。

在 Python 中，可以调用不同的线性规划求解器，例如开源求解器 GLPK [dt12]。有关线性模型和求解算法的深入信息，请参阅 [BT97]。

#### 4.2 用例：营养供应链：食品篮优化

联合国世界粮食计划署 (WFP) 是全球最大的抗击饥饿人道主义机构，每年在 75 个国家向约 8000 万人提供粮食援助。Peters 等人 [PSG+21] 开发了一个综合模型，通过同时优化食品篮、采购计划和救援行动的路线计划来支持 WFP。在本节中，我们将重点介绍上述综合研究中涉及的简化食品篮优化。该研究获得了 INFORMS 颁发的 2021 年 Franz Edelman 高级分析、运筹学和管理科学成就奖。

##### 4.2.1 问题定义

食品篮优化问题侧重于寻找要包含在包裹中的最佳食品商品，以便以最低成本达到所需的营养水平。

##### 4.2.2 数据和设置输入

此应用程序需要考虑的每种食品商品的营养水平数据（数据输入），以及每种商品的成本（数据输入）和每种营养素的最低要求水平（数据输入）。表 4.1 中的数据字典包含有关表格和变量的更详细信息。

## 4.2 用例：营养供应链

表 4.1：数据字典

| 数据表 | 变量名 | 变量类型 | 变量描述 |
| :--- | :--- | :--- | :--- |
| INPUT_FOOD | Food | 字符型 | 食品商品名称（例如，Eggs_Raw） |
| INPUT_FOOD | Cost | 数值型 | 每份食品商品的成本（例如，3.5） |
| INPUT_FOOD_NUTR | Food | 字符型 | 食品商品名称（例如，Eggs_Raw） |
| INPUT_FOOD_NUTR | Nutr | 字符型 | 营养素名称（例如，Fiber） |
| INPUT_FOOD_NUTR | Value | 数值型 | 食品商品每份中该营养素的含量（例如，42） |
| INPUT_MIN_INTAKE | Nutr | 字符型 | 营养素名称（例如，Fiber） |
| INPUT_MIN_INTAKE | Req | 数值型 | 健康饮食所需的最低营养素摄入量（例如，1800） |

表 4.2、4.3 和 4.4 展示了输入数据的快照。

表 4.2：INPUT_FOOD 数据快照

| Food | Cost |
| :--- | :--- |
| Beef | 6 |
| Cheese | 0.5 |
| Corn Meal | 0.5 |

表 4.3：INPUT_FOOD_NUTR 数据快照

| Food | Nutr | Value |
| :--- | :--- | :--- |
| Corn Meal | Calories | 360 |
| Corn Meal | Protein | 9 |
| Corn Meal | Fiber | 1 |

表 4.4：INPUT_MIN_INTAKE 数据快照

| Nutr | Req |
| :--- | :--- |
| Calories | 1800 |
| Protein | 45 |
| Fiber | 26 |

##### 4.2.3 数学公式

###### 维度

本用例相关的维度是食品商品集合和营养素集合，如表 4.5 所示。

表 4.5：维度

| 维度名称 | 维度描述 |
| :--- | :--- |
| $f \in \text{FOOD}$ | 食品商品集合 |
| $n \in \text{NUTR}$ | 营养素集合 |

###### 数据参数

表 4.6 展示了从 INPUT_FOOD、INPUT_FOOD_NUTR 和 INPUT_MIN_INTAKE 表中读取的输入参数。

表 4.6：数据参数

| 参数名称 | 参数描述 |
| :--- | :--- |
| $\text{foodCost}_f$ | 食品商品 $f$ 的成本 |
| $\text{nutrVal}_{n,f}$ | 食品商品 $f$ 中营养素 $n$ 的含量 |
| $\text{nutrReq}_n$ | 营养素 $n$ 的最低需求量 |

###### 决策变量

关键决策变量是食品篮中包含的食品商品数量，如表 4.7 所示。

表 4.7：决策变量

| 变量名称 | 变量描述 |
| :--- | :--- |
| $\text{FoodAmt}_f$ | 食品篮中包含的食品商品 $f$ 的数量 |

###### 约束条件

本用例施加以下约束：

$$\sum_{f} nutrVal_{n,f} \times FoodAmt_{f} \geq nutrReq_{n} \quad \text{for all } n \quad (4.1)$$

约束 (4.1) 确保食品篮满足所有营养素的最低需求水平。

###### 目标函数

本用例的目标是最小化食品篮的总成本：

$$\min \ TotalCost = \sum_{f} foodCost_{f} \times FoodAmt_{f}$$

##### 4.2.4 数学公式与 SAS 模型

表 4.8 和 4.9 展示了数学公式和相应的 SAS 代码。完整代码可在支持材料中找到。

表 4.8：集合、参数和变量的 SAS 代码

| 数学公式 | SAS 代码 |
| :--- | :--- |
| $f \in \text{FOOD}$ | `set <str> FOOD;` |
| $n \in \text{NUTR}$ | `set <str> NUTR;` |
| $foodCost_{f}$ | `num foodCost {FOOD};` |
| $nutrReq_{n}$ | `num nutrReq {NUTR};` |
| $nutrVal_{n,f}$ | `num nutrVal {NUTR, FOOD};` |
| $FoodAmt_{f}$ | `var FoodAmt {FOOD} >= 0;` |

表 4.9：约束和目标函数的 SAS 代码

| 数学公式 | SAS 代码 |
| :--- | :--- |
| $\sum_f nutrVal_{n,f} \times FoodAmt_f \geq nutrReq_n$ for all $n$ | `con Nutrition {n in NUTR}:` |
| | `sum {f in FOOD} nutrVal[n,f] * FoodAmt[f]` |
| | `>= nutrReq[n];` |
| $\min TotalCost = \sum_f foodCost_f \times FoodAmt_f$ | `min TotalCost =` |
| | `sum {f in FOOD} foodCost[f] * FoodAmt[f];` |

##### 4.2.5 SAS 输出

图 4.1 展示了 SAS 代码生成的解决方案摘要，包括目标函数的最优值。

![](img/b2cb81e31e2972c972d02d63930c3376_42_0.png)

##### 4.2.6 数学公式与 Python 模型

表 4.10 和 4.11 展示了数学公式和相应的 Python 代码。完整代码可在支持材料中找到。

表 4.10：集合、参数和变量的 Python 代码

| 数学公式 | Python 代码 |
| :--- | :--- |
| $f \in \text{FOOD}$ | m.food = Set() |
| $n \in \text{NUTR}$ | m.nutr = Set() |
| $\text{foodCost}_f$ | m.foodCost = Param(m.food) |
| $\text{nutrReq}_n$ | m.nutrReq = Param(m.nutr) |
| $\text{nutrVal}_{n,f}$ | m.nutrVal = Param(m.nutr, m.food) |
| $\text{FoodAmt}_f$ | m.FoodAmt = Var(m.food, domain=NonNegativeReals) |

表 4.11：约束和目标函数的 Python 代码

| 数学公式 | Python 代码 |
| :--- | :--- |
| $\sum_f \text{nutrVal}_{n,f} \times \text{FoodAmt}_f \geq \text{nutrReq}_n$ for all $n$ | def Nutr_Rule(m,n): |
| | return (sum(m.nutrVal[n,f]*m.FoodAmt[f] |
| | for f in m.food) >= m.nutrReq[n]) |
| | m.Nutr = Constraint(m.nutr, rule=Nutr_Rule) |
| $\min \text{TotalCost} = \sum_f \text{foodCost}_f \times \text{FoodAmt}_f$ | def Cost_Rule(m): |
| | return (sum(m.foodCost[f]*m.FoodAmt[f] |
| | for f in m.food)) |
| | m.Cost = Objective(rule=Cost_Rule, sense=minimize) |

##### 4.2.7 Python 输出

图 4.2 展示了 Python 代码生成的输出，包括目标函数的最优值。

```
Solver Status:

- Status: ok
  Message: Ipopt 3.11.1\x3a Optimal Solution Found
  Termination condition: optimal
  Id: 0
  Error rc: 0
  Time: 0.040258169174194336

Optimum Objective Function Value:
3.9672110634577433
```

图 4.2：Python 输出

##### 4.2.8 输出结果

表 4.12 展示了最优结果的快照。这是食品篮中每种食品商品应包含的最优数量（重量）。

表 4.12：最优结果数据快照

| Food | Amt |
|---|---|
| Flour | 0.93 |
| Corn Meal | 0 |
| Oatmeal | 5.87 |

#### 4.3 用例：营养供应链：食品篮与配送优化

如前一个用例所述，联合国世界粮食计划署（WFP）是全球最大的抗击饥饿人道主义机构，每年在 75 个国家向约 8000 万人提供粮食援助。在本节中，我们将扩展食品篮优化模型，以包含最优配送决策，因为需要考虑不同的供应商。

##### 4.3.1 问题定义

除了优化要包含的食品商品外，我们还需要确定每种食品的最优供应商。每种食品商品可以从不同的供应商处以不同的成本运输。供应商对每种食品商品的可用性也可能不同。

##### 4.3.2 数据与设置输入

此应用需要考虑每种食品商品的营养水平数据（数据输入）以及每种营养素的最低需求水平（数据输入）。我们现在还包括供应商的食品商品可用性和成本（数据输入）。在本用例中，可用性和成本取决于供应商。

表 4.13 中的数据字典包含了关于表和变量的更详细信息。

表 4.13：数据字典

| 数据表 | 变量名 | 变量类型 | 变量描述 |
| :--- | :--- | :--- | :--- |
| INPUT_FOOD | Food | 字符型 | 食品商品名称（例如，Eggs.Raw） |
| INPUT_FOOD | Cost | 数值型 | 每份食品商品的成本（例如，3.5） |
| INPUT_FOOD_NUTR | Food | 字符型 | 食品商品名称（例如，Eggs.Raw） |
| INPUT_FOOD_NUTR | Nutr | 字符型 | 营养素名称（例如，Fiber） |
| INPUT_FOOD_NUTR | Value | 数值型 | 食品商品每份中该营养素的含量（例如，42） |
| INPUT_MIN_INTAKE | Nutr | 字符型 | 营养素名称（例如，Fiber） |
| INPUT_MIN_INTAKE | Req | 数值型 | 健康饮食所需的最低营养素摄入量（例如，1800） |
| INPUT_SUPPLIERS | Food | 字符型 | 食品商品名称（例如，Eggs.Raw） |
| INPUT_SUPPLIERS | Supplier_ID | 数值型 | 供应商识别号（例如，1） |
| INPUT_SUPPLIERS | Tcost | 字符型 | 供应商提供的食品项目的运输成本（例如，2.5） |
| INPUT_SUPPLIERS | Avail | 字符型 | 供应商提供的食品项目每单位的可用性（例如，100） |

## 4.3 应用案例：营养供应链

表 4.14 展示了额外的供应商输入数据快照，需与表 4.2、4.3 和 4.4 结合使用。

表 4.14：INPUT_SUPPLIERS 数据快照

| 食品 | 供应商_ID | 运输成本 | 可用数量 |
|---|---|---|---|
| 牛肉 | 1 | 0.1642 | 170 |
| 牛肉 | 2 | 0.20 | 98 |
| 牛肉 | 3 | 0.35 | 120 |

##### 4.3.3 数学建模

###### 用户自定义设置

表 4.15 展示了此建模所需的额外用户自定义设置。

| 设置名称 | 设置描述 |
|---|---|
| numBaskets | 需要运输的食品篮总数 |

###### 维度

本案例相关的维度是食品商品、营养素和供应商的集合，如表 4.16 所示。

| 维度名称 | 维度描述 |
|---|---|
| f ∈ FOOD | 食品商品集合 |
| n ∈ NUTR | 营养素集合 |
| s ∈ SUPP | 供应商集合 |

###### 数据参数

表 4.17 展示了从 INPUT_FOOD、INPUT_FOOD_NUTR、INPUT_MIN_INTAKE 和 INPUT_SUPPLIERS 表中读取的输入参数。

表 4.17：数据参数

| 参数名称 | 参数描述 |
| :--- | :--- |
| $foodCost_f$ | 食品商品 $f$ 的成本，与供应商无关 |
| $foodTcost_{f,s}$ | 食品商品 $f$ 从供应商 $s$ 运输的成本 |
| $foodAvail_{f,s}$ | 供应商 $s$ 可提供的食品商品 $f$ 的数量 |
| $nutrReq_n$ | 营养素 $n$ 的最低需求量 |
| $nutrVal_{n,f}$ | 食品商品 $f$ 中营养素 $n$ 的含量 |

###### 决策变量

关键决策变量是从每个供应商运输的每种食品商品的数量，如表 4.18 所示。

表 4.18：决策变量

| 变量名称 | 变量描述 |
| :--- | :--- |
| $FoodAmt_{f,s}$ | 从供应商 $s$ 采购并包含在食品篮中的商品 $f$ 的数量 |

###### 约束条件

本案例施加了以下约束：

$$\sum_{f,s} nutrVal_{n,f} \times FoodAmt_{f,s} \geq numBaskets \times nutrReq_n \quad \text{for all } n \quad (4.2)$$

$$FoodAmt_{f,s} \leq foodAvail_{f,s} \quad \text{for all } f, s \quad (4.3)$$

约束 (4.2) 确保所有待运输的食品篮都达到所有营养素的最低要求，约束 (4.3) 则禁止超过食品商品的给定可用数量。

###### 目标函数

本案例的目标是最小化所有食品篮的总成本，包括运输成本：

$$\min \ TotalCost = \sum_{f,s} (foodCost_f + foodTcost_{f,s})FoodAmt_{f,s}$$

##### 4.3.4 数学建模与 SAS 模型

表 4.19 和 4.20 展示了数学建模和相应的 SAS 代码。完整代码可在支持材料中找到。

表 4.19：集合、参数和变量的 SAS 代码

| 数学表达 | SAS 代码 |
| :--- | :--- |
| numBaskets | num numBaskets = 85; |
| f ∈ FOOD | set <str> FOOD; |
| n ∈ NUTR | set <str> NUTR; |
| s ∈ SUPP | set SUPP; |
| foodCost_f | num foodCost {FOOD}; |
| foodTcost_{f,s} | num foodTcost {FOOD, SUPP}; |
| foodAvail_{f,s} | num foodAvail {FOOD, SUPP}; |
| nutrReq_n | num nutrReq {NUTR}; |
| nutrVal_{n,f} | num nutrVal {NUTR, FOOD}; |
| FoodAmt_{f,s} | var FoodAmt {FOOD, SUPP} >= 0; |

表 4.20：约束和目标函数的 SAS 代码

| 数学建模 | SAS 代码 |
| :--- | :--- |
| $\sum_{f,s} \text{nutrVal}_{n,f} \times \text{FoodAmt}_{f,s} \geq \text{numBaskets} \times \text{nutrReq}_n$ for all $n$ | `con Nutrition {n in NUTR}:`<br>`sum {f in FOOD, s in SUPP} nutrVal[n,f] * FoodAmt[f,s]`<br>`>= numBaskets * nutrReq[n];` |
| $\text{FoodAmt}_{f,s} \leq \text{foodAvail}_{f,s}$ for all $f,s$ | `con Supply {f in FOOD, s in SUPP}:`<br>`FoodAmt[f,s] <= foodAvail[f,s];` |
| $\min \text{TotalCost} = \sum_{f,s} (\text{foodCost}_f + \text{foodTcost}_{f,s}) \times \text{FoodAmt}_{f,s}$ | `min TotalCost =`<br>`sum {f in FOOD, s in SUPP}`<br>`(foodCost[f] + foodTcost[f,s]) * FoodAmt[f,s];` |

##### 4.3.5 SAS 输出

图 4.3 展示了 SAS 代码生成的解摘要，包括目标函数的最优值。

![](img/b2cb81e31e2972c972d02d63930c3376_50_0.png)

图 4.3：SAS 输出

##### 4.3.6 数学建模与 Python 模型

表 4.21 和 4.22 展示了数学建模和相应的 Python 代码。完整代码可在支持材料中找到。

表 4.21：集合、参数和变量的 Python 代码

| 数学表达 | PYTHON 代码 |
| :--- | :--- |
| numBaskets | m.numBaskets = 85 |
| $f \in$ FOOD | m.food = Set() |
| $n \in$ NUTR | m.nutr = Set() |
| $s \in$ SUPP | m.supp = Set() |
| $foodCost_f$ | m.foodCost = Param(m.food) |
| $foodTcost_{f,s}$ | m.foodTcost = Param(m.food, m.supp) |
| $foodAvail_{f,s}$ | m.foodAvail = Param(m.food, m.supp) |
| $nutrReq_n$ | m.nutrReq = Param(m.nutr) |
| $nutrVal_{n,f}$ | m.nutrVal = Param(m.nutr, m.food) |
| $FoodAmt_{f,s}$ | m.FoodAmt = Var(m.food, m.supp, domain=NonNegativeReals) |

##### 4.3.7 Python 输出

图 4.4 展示了 Python 代码生成的输出，包括目标函数的最优值。

##### 4.3.8 输出结果

表 4.23 展示了最优结果的快照。这些是从每个供应商处请求的每种食品商品的最优数量（重量）。

表 4.22：约束和目标函数的 Python 代码

| 数学建模 | Python 代码 |
| :--- | :--- |
| $\sum_{f,s} nutrVal_{n,f} \times FoodAmt_{f,s} \geq numBaskets \times nutrReq_n$, for all $n$ | `def Nutr_Rule(m,n):`<br>`    return (sum(m.nutrVal[n,f]*m.FoodAmt[f,s]`<br>`    for f in m.food for s in m.supp) >= m.numBaskets*m.nutrReq[n])`<br>`m.Nutr = Constraint(m.nutr, rule=Nutr_Rule)` |
| $FoodAmt_{f,s} \leq foodAvail_{f,s}$ for all $f,s$ | `def Food_Avail_Rule(m,f,s):`<br>`    return (m.FoodAmt[f,s] <= m.foodAvail[f,s])`<br>`m.Food_Avail = Constraint(m.food, m.supp, rule=Food_Avail_Rule)` |
| $\min TotalCost = \sum_{f,s} (foodCost_f + foodTcost_{f,s})FoodAmt_{f,s}$ | `def Min_Cost_Rule(m):`<br>`    return (sum((m.foodCost[f] + m.foodTcost[f,s])*m.FoodAmt[f,s]`<br>`    for f in m.food for s in m.supp))`<br>`m.Cost = Objective(rule=Min_Cost_Rule, sense=minimize)` |

```
Solver Status:

- Status: ok
  Termination condition: optimal
  Statistics:
    Branch and bound:
      Number of bounded subproblems: 0
      Number of created subproblems: 0
  Error rc: 0
  Time: 0.05143117904663086

Optimum Objective Function Value:
1430.0324819070006
```

图 4.4：Python 输出

表 4.23：最优结果数据快照

| 食品 | 供应商 | 数量 |
| :--- | :--- | :--- |
| 玉米粉 | 1 | 50 |
| 玉米粉 | 2 | 33 |
| 面粉 | 1 | 30 |

#### 4.4 练习题

1.  一家无杀戮动物收容所认为，未来三年每年需要以下数量的志愿者：第一年 60 人；第二年 70 人；第三年 50 人。每年年初，他们必须决定招募多少新志愿者以及解雇多少志愿者。招募一名新志愿者的成本为 400 美元。收容所预计每年为每名受雇志愿者支付 1000 美元的交通补贴。第一年初，该收容所有 50 名志愿者。确定如何在未来三年内最小化收容所的成本。如果招募一名新志愿者的成本增加到 1200 美元，你的解决方案有何不同？

2.  对于食品篮优化案例，禁止使用燕麦片并研究由此产生的最优解决方案。你可以通过从食品输入表中删除一行、从食品索引集中删除 'Oatmeal'、将 *FoodAmt['Oatmeal']* 的上限更改为 0，或将 *FoodAmt['Oatmeal']* 固定为 0 来实现。

3.  对于食品篮和配送优化案例，省略显式约束 (4.3)，改为对 $FoodAmt_{f,s}$ 变量施加上限。在 SAS 中，你可以在 VAR 语句中或通过修改 .ub 变量后缀来实现。在 Python 中，你也可以在定义变量时添加上限。比较此更改前后日志中的预求解问题统计信息。

## 第5章

### 混合整数线性规划

混合整数线性规划（MILP）是工业界应用最广泛运筹学技术之一。大多数现实世界的优化项目都需要同时进行连续和离散决策。本章首先回顾MILP概念，然后介绍两个基于实际应用的用例，最后提供与这些用例相关的若干练习题。

#### 5.1 概念回顾

在第4章讨论的线性规划（LP）问题中，目标函数和约束条件必须是线性的，变量必须是连续的。如果决策变量代表离散数量（例如要生产的飞机数量），则优化模型需要*整数变量*，这些变量必须取整数值。一个重要的特例是，当决策变量代表是/否决策，可能取值为1和0时（例如是否在候选地点建造设施），此时整数变量称为*二元变量*。具有线性目标函数、所有约束条件为线性且所有变量为整数的优化问题称为*整数线性规划（ILP）*问题。如果问题同时包含连续变量和整数变量，则称为*混合整数线性规划（MILP）*问题。在实践中，无论变量是否包含连续变量，ILP和MILP通常统称为MILP。

求解MILP问题最常用的算法是*分支定界法*，由Land和Doig [LD60]提出。该算法实现动态树搜索，其中树的根节点对应于将所有变量暂时视为连续变量后得到的*线性规划松弛*。LP求解器首先求解根节点LP。如果所有整数变量都取整数值，则问题解决，算法终止并返回最优解。否则，选择一个*分数变量*（在LP解中取分数值的整数变量），并根据分数值创建两个子节点。例如，假设整数变量$x_3$在LP解中取值4.2，并被选为分数变量。那么两个子节点分别对应$x_3 \leq \lfloor 4.2 \rfloor = 4$和$x_3 \geq \lceil 4.2 \rceil = 5$。这个过程称为对$x_3$进行*分支*，将可行域划分为两个不重叠的区域，这两个区域共同包含所有整数可行解。每个子节点在添加分支变量的额外约束后求解，该过程递归重复。对于一个有$n$个变量（全部为二元变量）的问题，这种分治方法可能创建一个有$2^{n+1} - 1$个节点的树。在实践中，找到并证明最优解所需的树要小得多，因为节点可以通过三种可能的方式*剪枝*：

- 如果当前节点的LP解中没有分数变量，则不进行分支，节点被*整性剪枝*。
- 如果当前节点的LP不可行，则不进行分支，节点被*不可行性剪枝*。
- 如果当前节点LP的最优目标值不优于*当前最优解*（迄今为止找到的最佳整数可行解），则不进行分支，节点被*定界剪枝*。

上述算法是一种简单方法，有时称为*基础分支定界法*。商业求解器实现了多种技术来缩短总求解时间：

- *预处理器*在求解根LP之前调用，试图通过移除可确定为不必要的变量和约束来减小问题规模。
- *割平面*（或*割*）是有效的约束，即每个整数可行解都满足这些约束。*割生成器*试图找到被当前分数解违反的割。将这些割添加到问题中，尤其是在根节点，可以减少所需的分支量。带有割平面的分支定界算法通常称为*分支切割法*。
- *原始启发式*试图构建良好的整数可行解，有时从头开始，有时通过修改现有解。在搜索早期找到解增加了通过定界剪枝的机会。
- *对称性检测*避免在两个节点对应本质上相同的问题时执行冗余工作。

有关SAS中实现的分支切割算法的更多信息，请参阅[SAS23]中的混合整数线性规划求解器章节。

另一种称为*Dantzig-Wolfe分解*的算法有时可以利用额外的问题结构显著提高求解时间，SAS提供了该强大算法的自动化实现。更多详情请参阅[SAS23]中的分解算法章节。

与线性规划问题类似，在Python中，GLPK也可以求解混合整数线性问题[dt12]。

有关混合整数线性模型和求解算法的深入信息，请参考[BW05]或[Wol20]。

#### 5.2 用例：COVID-19期间优化K-5学生课表

在2020年春季开始的COVID-19大流行期间，公立和私立学校都在努力设计如何最好地让学生返校进行面对面教学（如果确实要返校的话）。对学生和教师的健康风险、在职父母在儿童保育选项上的挣扎（即情绪失控）、学校容量和预算限制等众多因素，使这个问题成为后勤噩梦。即使没有情感和政治影响，课表安排（这类调度问题）也是一个会让最勇敢的运筹学从业者感到恐惧的概念。鉴于这种复杂性，大多数学校开始虚拟上课。然而，对于许多学生，特别是年龄最小的学生，身处面对面环境并接受教师直接指导最适合他们的学习风格和学术需求。该模型的目标是推荐一个在遵守州和联邦指南、学校容量和后勤约束的前提下，最大化面对面教学时间的课表。

以下问题定义是SAS卓越分析中心（Subramanian Pazhani、Matt Fletcher、Lee Ellen Harmer和Natalia Summerville）与达勒姆公立学校（Matthew Palmer）在2020年合作开发的原始问题的简化版本。更多细节可在[Sum20]和[Paz20]中找到。

##### 5.2.1 问题定义

我们必须决定分配多少学生到每个教室（决策变量），以使面对面教学总时间最大化（目标函数）。不能超过CDC建议的教室最大容量（约束），不同年级的学生必须有相同的教学时长（约束），并且不同年级的学生不能在同一时间混合在同一教室（约束）。

##### 5.2.2 数据和设置输入

所需数据包括每个年级的学生人数（数据输入）和每个教室的实际容量（数据输入）。用户还需要指定参数，例如时间块粒度或每个时间块的小时数（设置输入）、每日开始和结束时间（设置输入）以及允许的容量百分比（设置输入）。本用例使用Lakewood小学的数据。

表5.1中的数据字典包含有关表格和变量的更详细信息。

表5.1：数据字典

| 数据表 | 变量名 | 变量类型 | 变量描述 |
| :--- | :--- | :--- | :--- |
| INPUT_GRADES | Grade_ID | 字符型 | 学校年级的唯一ID |
| INPUT_GRADES | Population | 数值型 | 年级总人数（学生数量） |
| INPUT_ROOMS | Room_ID | 字符型 | 教室的唯一ID |
| INPUT_ROOMS | Capacity | 数值型 | 教室总容量（学生数量） |
| INPUT_SETTINGS | Setting_Name | 字符型 | 配置设置的名称（例如，MAX_ROOM_CAPACITY，START_TIME） |
| INPUT_SETTINGS | Setting_Value | 数值型 | 配置设置的值（例如，50%，上午8点） |
| INPUT_SETTINGS | Setting_Desc | 字符型 | 配置设置的描述 |

## 5.2 应用案例：优化K-5年级学生课程表

表5.2和表5.3展示了输入数据的快照。

**表5.2：INPUT_GRADES 数据快照**

| Grade_ID | Population |
| :--- | :--- |
| PreK | 36 |
| Kindergarten | 60 |
| First | 59 |

**表5.3：INPUT_ROOMS 数据快照**

| Room_ID | Capacity |
| :--- | :--- |
| A121 | 30 |
| A120 | 26 |
| A123 | 30 |

##### 5.2.3 数学公式化

###### 用户自定义设置

表5.4展示了来自INPUT_SETTINGS表的用户自定义设置，这些在数学模型中被视为常量。

**表5.4：用户自定义设置**

| 设置名称 | 设置描述 |
| :--- | :--- |
| maxPctCapacity | 允许的最大容量百分比 |
| hrsBlock | 每个时间段的小时数 |
| startTime | 每日开始时间 |
| endTime | 每日结束时间 |

###### 计算设置

表5.5展示了从其他输入设置计算得出的设置，该设置在数学模型中被视为常量。

**表5.5：计算设置**

| 设置名称与公式 | 设置描述 |
| :--- | :--- |
| $numBlocks = \frac{endTime - startTime}{hrsBlock}$ | 每天的时间段数量 |

###### 维度

本应用案例中相关的维度是年级、教室和时间段，如表5.6所示。

**表5.6：维度**

| 维度名称 | 维度描述 |
| :--- | :--- |
| $g \in GRADES$ | 年级集合 |
| $r \in ROOMS$ | 教室集合 |
| $b \in BLOCKS$ | 时间段集合 |

###### 数据参数

每个教室的容量和每个年级的学生人数是来自INPUT_GRADES和INPUT_ROOMS表的主要数据输入，如表5.7所示。

**表5.7：数据参数**

| 参数名称 | 参数描述 |
| :--- | :--- |
| $capacity_r$ | 每个教室 $r$ 的物理容量 |
| $population_g$ | 年级 $g$ 的学生人数 |

###### 决策变量

关键决策变量是分配到每个年级、教室和时间段的学生人数，以及一个二进制变量，用于指示该分配是否为正，如表5.8所示。

**表5.8：决策变量**

| 变量名称 | 变量描述 |
| :--- | :--- |
| $NumStudents_{g,r,b}$ | 在时间段 $b$ 内，教室 $r$ 中来自年级 $g$ 的学生人数 |
| $Assign_{g,r,b}$ | 二进制变量，用于指示年级 $g$ 是否被分配到时间段 $b$ 的教室 $r$ |

###### 约束条件

本应用案例施加了以下约束：

```
$NumStudents_{g,r,b} \leq maxPctCapacity \times capacity_r$ for all $g, r, b$ (5.1)
$Assign_{g,r,b} \leq NumStudents_{g,r,b}$ for all $g, r, b$ (5.2)
$population_g \times Assign_{g,r,b} \geq NumStudents_{g,r,b}$ for all $g, r, b$ (5.3)
$\sum_g Assign_{g,r,b} \leq 1$ for all $r, b$ (5.4)
$\sum_{r,b} Assign_{g,r,b} \leq \frac{\sum_{g1,r,b} Assign_{g1,r,b}}{|GRADES|} + 1$ for all $g$ (5.5)
```

约束(5.1)是为了不超过按学生人数计算的缩减后教室容量。
为了保证不同年级的学生不会在同一时间混合在一个教室里，我们引入了一个辅助二进制变量来指示一个年级是否被分配到某个时间段的某个教室。为了确保当该年级没有学生被分配时，该辅助变量取值为0，而当有任何学生被分配时取值为1，我们使用了一个大M值（即年级 $g$ 的学生人数），并施加了约束(5.2)和(5.3)。关于大M公式的更多建议详见本章后面的“技巧与窍门”部分。
约束(5.4)确保每个教室每个时间段只分配一个年级。
在本应用案例中，我们还希望平衡各年级学生分配到时间段和教室的情况（作为总面对面时间的代理），确保面对面时间不会对某个年级不成比例。约束(5.5)强制实现了这种跨年级的平衡，允许年级之间最多相差一个时间段。

###### 目标函数

本应用案例的目标是最大化学生的面对面教学时间：

$$\max \text{TotalStudentHours} = \text{hrsBlock} \times \sum_{g,r,b} \text{NumStudents}_{g,r,b}$$

##### 5.2.4 数学公式化与SAS模型

表5.9和表5.10展示了数学公式化和相应的SAS代码。完整代码可在支持材料中找到。

**表5.9：集合、参数和变量的SAS代码**

| MATHEMATICS | SAS CODE |
| :--- | :--- |
| $maxPctCapacity$ | num maxPctCapacity; |
| $hrsBlock$ | num hrsBlock; |
| $startTime$ | num startTime; |
| $endTime$ | num endTime; |
| $numBlocks = \frac{endTime - startTime}{hrsBlock}$ | num numBlocks = (endTime - startTime) / hrsBlock; |
| $g \in GRADES$ | set <str> GRADES; |
| $r \in ROOMS$ | set <str> ROOMS; |
| $b \in BLOCKS$ | set BLOCKS = 1..numBlocks; |
| $capacity_r$ | num capacity {ROOMS}; |
| $population_g$ | num population {GRADES}; |
| $NumStudents_{g,r,b}$ | var NumStudents {GRADES, ROOMS, BLOCKS} >= 0 integer; |
| $Assign_{g,r,b}$ | var Assign {GRADES, ROOMS, BLOCKS} binary; |

**表5.10：约束和目标函数的SAS代码**

| MATHEMATICS | SAS CODE |
| :--- | :--- |
| $NumStudents_{g,r,b} \le maxPctCapacity \times capacity_r$ for all $g,r,b$ | con LimitedRoomCapacity {g in GRADES, r in ROOMS, b in BLOCKS}: NumStudents[g,r,b] <= maxPctCapacity * capacity[r]; |
| $Assign_{g,r,b} \le NumStudents_{g,r,b}$ for all $g,r,b$ | con DefineAssign1 {g in GRADES, r in ROOMS, b in BLOCKS}: Assign[g,r,b] <= NumStudents[g,r,b]; |
| $population_g \times Assign_{g,r,b} \ge NumStudents_{g,r,b}$ for all $g,r,b$ | con DefineAssign2 {g in GRADES, r in ROOMS, b in BLOCKS}: population[g] * Assign[g,r,b] >= NumStudents[g,r,b]; |
| $\sum_g Assign_{g,r,b} \le 1$ for all $r,b$ | con OneGradePerRoomBlock {r in ROOMS, b in BLOCKS}: sum {g in GRADES} Assign[g,r,b] <= 1; |
| $\sum_{r,b} Assign_{g,r,b} \le \frac{\sum_{g1,r,b} Assign_{g1,r,b}}{|GRADES|} + 1$ for all $g$ | con BalanceHoursGrades {g in GRADES}: sum {r in ROOMS, b in BLOCKS} Assign[g,r,b] <= (sum {g1 in GRADES, r in ROOMS, b in BLOCKS} Assign[g1,r,b]) / card(GRADES) + 1; |
| $max \ TotalStudentHours = hrsBlock \times \sum_{g,r,b} NumStudents_{g,r,b}$ | max TotalStudentHours = hrsBlock * sum {g in GRADES, r in ROOMS, b in BLOCKS} NumStudents[g,r,b]; |

##### 5.2.5 SAS输出

图5.1展示了SAS代码生成的解决方案摘要，包括目标函数的最优值。

![](img/b2cb81e31e2972c972d02d63930c3376_65_0.png)

图5.1：SAS输出

##### 5.2.6 数学公式化与Python模型

表5.11和表5.12展示了数学公式化和相应的Python代码。完整代码可在支持材料中找到。

**表5.11：集合、参数和变量的Python代码**

| MATHEMATICS | PYTHON CODE |
| :--- | :--- |
| $maxPctCapacity$ | m.maxPctCapacity=Param() |
| $hrsBlock$ | m.hrsBlock=Param() |
| $startTime$ | m.startTime=Param() |
| $endTime$ | m.endTime=Param() |
| $numBlocks = \frac{endTime - startTime}{hrsBlock}$ | m.numBlocks=Param(initialize=(m.endTime-m.startTime)/(m.hrsBlock)) |
| $g \in GRADES$ | m.grades = Set() |
| $r \in ROOMS$ | m.rooms = Set() |
| $b \in BLOCKS$ | m.blocks = RangeSet(1,m.numBlocks) |
| $capacity_r$ | m.capacity=Param(m.rooms) |
| $population_g$ | m.population=Param(m.grades) |
| $NumStudents_{g,r,b}$ | m.NumStudents=Var(m.grades,m.rooms,m.blocks,domain=NonNegativeIntegers) |
| $Assign_{g,r,b}$ | m.Assign=Var(m.grades,m.rooms,m.blocks,domain=Binary) |

**表5.12：约束和目标函数的Python代码**

| Mathematical Constraint | Python Code |
| :--- | :--- |
| $NumStudents_{g,r,b} \le maxPctCapacity \times capacity_{r}$ for all $g,r,b$ | `def LimitedRoomCapacity(m,g,r,b):`<br>`return m.NumStudents[g,r,b] <= m.maxPctCapacity*m.capacity[r]`<br>`m.LimitedRoomCapacity = Constraint(m.grades, m.rooms, m.blocks, rule=LimitedRoomCapacity)` |
| $Assign_{g,r,b} \le NumStudents_{g,r,b}$ for all $g,r,b$ | `def DefineAssign1(m,g,r,b):`<br>`return m.Assign[g,r,b] <= m.NumStudents[g,r,b]`<br>`m.DefineAssign1 = Constraint(m.grades, m.rooms, m.blocks, rule=DefineAssign1)` |
| $population_{g} \times Assign_{g,r,b} \ge NumStudents_{g,r,b}$ for all $g,r,b$ | `def DefineAssign2(m,g,r,b):`<br>`return m.population[g]*m.Assign[g,r,b] >= m.NumStudents[g,r,b]`<br>`m.DefineAssign2 = Constraint(m.grades, m.rooms, m.blocks, rule=DefineAssign2)` |
| $\sum_{g} Assign_{g,r,b} \le 1$ for all $r,b$ | `def OneGradePerRoomBlock(m,r,b):`<br>`return sum(m.Assign[g,r,b] for g in m.grades) <= 1`<br>`m.OneGradePerRoomBlock = Constraint(m.rooms, m.blocks, rule=OneGradePerRoomBlock)` |
| $\sum_{r,b} Assign_{g,r,b} \le \frac{\sum_{g1,r,b} Assign_{g1,r,b}}{|GRADES|} + 1$ for all $g$ | `def BalanceHoursGrades(m,g):`<br>`return (sum(m.Assign[g,r,b] for r in m.rooms for b in m.blocks) - (sum(m.Assign[g1,r,b] for g1 in m.grades for r in m.rooms for b in m.blocks))/len(m.grades)) <= 1`<br>`m.BalanceHoursGrades = Constraint(m.grades, rule=BalanceHoursGrades)` |
| $\max TotalStudentHours = hrsBlock \times \sum_{g,r,b} NumStudents_{g,r,b}$ | `def TotalStudentHours(m):`<br>`return sum(m.hrsBlock*m.NumStudents[g,r,b] for g in m.grades for r in m.rooms for b in m.blocks)`<br>`m.TotalStudentHours = Objective(rule=TotalStudentHours, sense=maximize)` |

##### 5.2.7 Python 输出

图 5.2 展示了 Python 代码生成的输出，包括目标函数的最优值。

```
Solver Status:

- Status: ok
  Termination condition: optimal
  Statistics:
    Branch and bound:
      Number of bounded subproblems: 281
      Number of created subproblems: 281
  Error rc: 0
  Time: 0.33526611328125

Optimum Objective Function Value:
1328.0
```

图 5.2：Python 输出

##### 5.2.8 输出结果

表 5.13 展示了最优结果的快照。这是按年级、教室和时间段定义的每个队列中的学生人数。

表 5.13：最优结果数据快照

| 年级 | 教室 | 时间段 | 学生人数 |
|---|---|---|---|
| 学前班 | A120 | 4 | 13 |
| 学前班 | A137 | 1 | 12 |
| 学前班 | A137 | 4 | 12 |

#### 5.3 用例：优化母乳捐赠收集站点

“母亲的乳汁银行”是一家与 WakeMed 合作的乳汁银行，是北美人类乳汁银行协会（HMBANA）的成员。该银行在接收捐赠前会对捐赠者进行筛查。收到捐赠后，会通过混合、巴氏杀菌和细菌检测等进一步处理，然后将乳汁分发给客户。他们服务于 8 个州 44 家医院的新生儿重症监护室（NICU）和分娩中心。该银行从全国各地的多个州获取乳汁捐赠，其中北卡罗来纳州的捐赠较为集中。

以下问题定义是原始问题的简化版本，由北卡罗来纳州立大学工业工程专业的学生（Jenny Breese、Diego Hernandez、Sean Murray、John Schell 和 Conner Walker）在讲师 Natalia Summerville 的指导下，于 2018 年与“母亲的乳汁银行”（Montana Wagner-Gillespie）合作开发。更多信息可在 [Alb20] 和 [Las19] 中找到。

##### 5.3.1 问题定义

位于北卡罗来纳州卡里的乳汁银行有一个仓库站点，捐赠者可以在此投放乳汁。如果捐赠者附近没有投放点，银行将支付隔夜母乳运输费用，从而产生高昂的运输成本。银行认为，增设额外的收集站点可以扩大其覆盖范围并可能降低成本。这些新增的仓库站点可以全年开放或季节性开放。

为了支持该银行，我们构建了一个优化模型，以决定在何处以及设立多少个收集站点（决策变量），目标是最小化总运输距离乘以总运输重量（作为运输成本的代理指标），针对的是那些附近没有投放点的捐赠者。我们假设，如果驾驶距离超过预设的英里数（约束条件），捐赠者将选择邮寄而非驾车前往收集站点，并且开放的站点数量不能超过某个上限（约束条件）。由于银行只要捐赠者通过筛查并获得批准，就会接受并容纳所有乳汁捐赠，因此我们不考虑容量约束。我们也不考虑收集站点的建设成本，因为通常只需要一个冰柜，并且由志愿者运营。

##### 5.3.2 数据与设置输入

所需数据包括：捐赠者位置（以邮政编码表示，数据输入）、其典型（历史）运输次数（数据输入）和典型运输重量（数据输入）。我们还需要获取潜在投放收集站点的位置（数据输入），这些站点大多是愿意在其场所设立收集点的诊所和医院。每个捐赠者与每个潜在收集站点之间的距离（数据输入）也已提供。最后，用户还需要提供可设立的最大站点数（设置输入）以及捐赠者愿意前往投放点的最大距离（设置输入）。详细的数据字典见表 5.14。

表 5.14：数据字典

| 数据表 | 变量名 | 变量类型 | 变量描述 |
| :--- | :--- | :--- | :--- |
| INPUT_DONORZIP | DonorZip | 数值型 | 捐赠者邮政编码 |
| INPUT_DONORZIP | donorShip | 数值型 | 一个时间段内的典型运输次数 |
| INPUT_DONORZIP | weight | 数值型 | 一个时间段内的典型运输重量 |
| INPUT_DROPOFFZIP | dropoff | 数值型 | 可能收集站点的邮政编码 |
| INPUT_DISTANCES | donor | 数值型 | 捐赠者邮政编码 |
| INPUT_DISTANCES | dropoff | 数值型 | 可能收集站点的邮政编码 |
| INPUT_DISTANCES | distance | 数值型 | 捐赠者与可能收集站点之间的距离 |
| INPUT_SETTINGS | Setting_Name | 字符型 | 配置设置的名称（例如，MAX_DISTANCE） |
| INPUT_SETTINGS | Setting_Value | 数值型 | 配置设置的值（例如，20） |
| INPUT_SETTINGS | Setting_Desc | 字符型 | 配置设置的描述 |

表 5.15、5.16 和 5.17 展示了输入数据的快照。

表 5.15：INPUT_DONORZIP 数据快照

| DonorZip | Weight | DonorShip |
|---|---|---|
| 27007 | 35.125 | 6 |
| 27054 | 25.125 | 2 |
| 27103 | 68.0625 | 10 |

表 5.16：INPUT_DROPOFFZIP 数据快照

| DropOff |
|---|
| 27103 |
| 27312 |
| 27405 |

表 5.17：INPUT_DISTANCES 数据快照

| Donor | DropOff | Distance |
|---|---|---|
| 27007 | 27103 | 43.6009 |
| 27007 | 27312 | 106.3164 |
| 27007 | 27405 | 67.594 |

##### 5.3.3 数学公式

###### 用户定义的设置

表 5.18 展示了来自 INPUT_SETTINGS 表的用户定义设置，这些在数学模型中被视为常数。

表 5.18：用户定义的设置

| 设置名称 | 设置描述 |
|---|---|
| maxDistance | 捐赠者愿意前往投放点的最大距离 |
| maxNumSites | 乳汁银行可以增加的最大投放点数量 |

###### 维度

本用例相关的维度是捐赠者位置和投放站点，如表 5.19 所示。

表 5.19：维度

| 维度名称 | 维度描述 |
| :--- | :--- |
| $d \in DONORS$ | 捐赠者位置集合 |
| $s \in SITES$ | 投放站点集合 |

###### 数据参数

每个教室的容量和每个年级的人口是来自 INPUT_GRADES 和 INPUT_ROOMS 表的主要数据输入，如表 5.20 所示。

表 5.20：数据参数

| 参数名称 | 参数描述 |
| :--- | :--- |
| $distance_{d,s}$ | 从捐赠者 $d$ 到站点 $s$ 的距离 |
| $weight_d$ | 从捐赠者位置 $d$ 运输的典型月均重量 |
| $amount_d$ | 从捐赠者位置 $d$ 运输的典型数量 |

###### 决策变量

关键决策变量是一个二元变量，表示某个特定投放点是否开放；以及一个辅助二元变量，用于跟踪哪些捐赠者位置被分配到即将开放的投放点，如表 5.21 所示。

表 5.21：决策变量

| 变量名称 | 变量描述 |
| :--- | :--- |
| $Open_s$ | 二元变量，表示站点 $s$ 是否开放 |
| $Assign_{d,s}$ | 二元变量，表示捐赠者位置 $d$ 是否被分配到站点位置 $s$ |

###### 约束条件

本用例施加以下约束：

$$\sum_{s} Assign_{d,s} \leq 1 \quad \text{for all } d \quad (5.6)$$
$$\sum_{d} Assign_{d,s} \geq Open_{s} \quad \text{for all } s \quad (5.7)$$
$$\sum_{d} Assign_{d,s} \leq |DONORS| \times Open_{s} \quad \text{for all } s \quad (5.8)$$
$$\sum_{s} distance_{d,s} \times Assign_{d,s} \leq maxDistance \quad \text{for all } d \quad (5.9)$$
$$\sum_{s} Open_{s} \leq maxNumSites \quad \text{for all } d \quad (5.10)$$

约束 (5.6) 确保每个捐赠者最多被分配到一个投放站点。
为了确保我们只开放有捐赠者被分配的站点，我们引入了一个辅助二元变量来表示捐赠者是否被分配到某个站点。为了确保当没有捐赠者被分配时该辅助变量取值为 0，而当有任何捐赠者被分配时取值为 1，我们使用了一个大 M 值（捐赠者总数）并施加了约束 (5.7) 和 (5.8)。关于大 M 公式的更多建议详见“技巧与窍门”部分。
约束 (5.9) 确保捐赠者只被分配到最大行驶距离内的站点。
约束 (5.10) 确保开放的站点数量不超过允许的最大数量。

###### 目标函数

本用例的目标是最小化未被分配到新投放点的捐赠者的总运输距离（重量乘以数量乘以距离）。

## 5.3 应用案例：优化母乳捐赠

位置：

$$\min TotalWeightedDistance = \sum_{d} distance_{d,27609} \times weight_{d} \times amount_{d} \times \left(1 - \sum_{s} Assign_{d,s}\right)$$

##### 5.3.4 数学公式与SAS模型

表5.22和表5.23展示了数学公式及对应的SAS代码。完整代码可在支持材料中找到。

表5.22：集合、参数和变量的SAS代码

| 数学符号 | SAS代码 |
| :--- | :--- |
| $maxDistance$ | num maxDistance; |
| $maxNumSites$ | num maxNumSites; |
| $d \in DONORS$ | set DONORS; |
| $s \in SITES$ | set SITES; |
| $distance_{d,s}$ | num distance {DONORS, SITES}; |
| $weight_{d}$ | num weight {DONORS}; |
| $amount_{d}$ | num amount {DONORS}; |
| $Open_{s}$ | var Open {SITES} binary; |
| $Assign_{d,s}$ | var Assign {DONORS, SITES} binary; |

表5.23：约束条件和目标函数的SAS代码

| 数学符号 | SAS代码 |
| :--- | :--- |
| $\sum_s Assign_{d,s} \le 1$ for all $d$ | `con Assign_Once {d in DONORS}:`<br>`  sum {s in SITES} Assign[d,s] <= 1;` |
| $\sum_d Assign_{d,s} \ge Open_s$ for all $s$ | `con If_NotAssigned_Then_Closed {s in SITES}:`<br>`  sum {d in DONORS} Assign[d,s] >= Open[s];` |
| $\sum_d Assign_{d,s} \le |DONORS| \times Open_s$ for all $s$ | `con If_Assigned_Then_Open {s in SITES}:`<br>`  sum {d in DONORS} Assign[d,s] <= card(DONORS) * Open[s];` |
| $\sum_s distance_{d,s} \times Assign_{d,s} \le maxDistance$ for all $d$ | `con Distance_Traveled {d in DONORS}:`<br>`  sum {s in SITES} distance[d,s] * Assign[d,s] <= maxDistance;` |
| $\sum_s Open_s \le maxNumSites$ | `con Only_Open_N_Sites:`<br>`  sum {s in SITES} Open[s] <= maxNumSites;` |
| $\min TotalWeightedDistance = \sum_d distance_{d,27609} \times weight_d \times amount_d \times (1 - \sum_s Assign_{d,s})$ | `min TotalWeightedDistance =`<br>`  sum {d in DONORS} distance[d,27609] * weight[d] * amount[d] *`<br>`  (1 - sum {s in SITES} Assign[d,s]);` |

##### 5.3.5 SAS输出

图5.3展示了SAS代码生成的解决方案摘要，包括目标函数的最优值。

| SAS系统 |
|---|
| OPTMODEL过程 |
| 解决方案摘要 |
| 求解器 | MILP |
| 算法 | 分支定界 |
| 目标函数 | TotalWeightedDistance |
| 解状态 | 最优 |
| 目标值 | 8513904.3346 |
| 相对间隙 | 0 |
| 绝对间隙 | 0 |
| 原始不可行性 | 2.220446E-16 |
| 边界不可行性 | 2.220446E-16 |
| 整数不可行性 | 1.199041E-14 |
| 最佳边界 | 8513904.3346 |
| 节点数 | 1 |
| 找到的解数 | 7 |
| 迭代次数 | 2018 |
| 预处理时间 | 0.02 |
| 求解时间 | 0.22 |

图5.3：SAS输出

##### 5.3.6 数学公式与Python模型

表5.24和表5.25展示了数学公式及对应的Python代码。完整代码可在支持材料中找到。

表5.24：集合、参数和变量的Python代码

| 数学符号 | Python代码 |
| :--- | :--- |
| $maxDistance$ | m.maxDistance = Param() |
| $maxNumSites$ | m.maxNumSites = Param() |
| $d \in DONORS$ | m.donors = Set() |
| $s \in SITES$ | m.sites = Set() |
| $distance_{d,s}$ | m.distance = Param(m.donors,m.sites) |
| $weight_d$ | m.weight = Param(m.donors) |
| $amount_d$ | m.amount = Param(m.donors) |
| $Open_s$ | m.Open = Var(m.sites, domain = Binary) |
| $Assign_{d,s}$ | m.Assign = Var(m.donors, m.sites, domain = Binary) |

表5.25：约束条件和目标函数的Python代码

##### 5.3.7 Python输出

图5.4展示了Python代码生成的输出，包括目标函数的最优值。

```
求解器状态：

- 状态：正常
  终止条件：最优
  统计信息：
    分支定界：
      有界子问题数：3921
      创建的子问题数：3921
  错误代码：0
  时间：0.8281762599945068

最优目标函数值：
8513904.334555969
```

图5.4：Python输出

##### 5.3.8 输出结果

表5.26展示了最优结果的快照，即建议建立的捐赠站点与捐赠者邮政编码的分配方案。

表5.26：最优结果数据快照

| 捐赠者邮政编码 | 投递点邮政编码 |
|---|---|
| 27502 | 27518 |
| 27510 | 27707 |
| 27511 | 27518 |

#### 5.4 技巧与窍门

##### 5.4.1 *大M*公式与辅助二元变量

在混合整数线性规划应用中，我们经常需要添加辅助二元决策变量来准确地表示业务问题，而这些辅助变量有时需要使用*大M*公式。假设你有一个二元变量 $y$，并且想要强制执行一个逻辑蕴含

$$f(x) > b \implies y = 1,$$

等价地，其逆否命题为，

$$y = 0 \implies f(x) \leq b.$$

一些优化建模语言，包括SAS中的OPTMODEL，支持使用指示约束来直接表达逻辑蕴含。否则，你可以引入一个常数大M值 $M$ 并施加一个线性约束

$$f(x) - b \leq My.$$

那么 $y = 0$ 将意味着 $f(x) - b \leq 0$，符合预期，而 $y = 1$ 将意味着 $f(x) - b \leq M$，你需要选择 $M$ 使得后一个约束是冗余的。偶尔，优化实践者会使用任意大的值，如 $M = 99999$，但最佳实践是使用依赖于数据的值。值太大会引入数值困难，值太小会切断可行解。$M$ 的理想选择是当 $y = 1$ 时，左侧表达式 $f(x) - b$ 的一个紧上界。

在我们的学校优化案例中，我们生成了一个名为 $Assign_{g,r,b}$ 的二元变量，该变量被要求保证来自不同教室的学生不会被分配到同一个房间和时间段。为了使该变量在任何来自年级 $g$ 的学生被分配到相应的房间 $r$ 和时间段 $b$ 时取值为1，我们引入了一种*大M*类型的公式，将*大M*值设置为 $population_g$。*大M*的另一个可能值是 $\sum_g population_g$，但这个值不如原始定义那么紧，这可能会导致更长的运行时间（而我们，运筹学实践者，不喜欢长的运行时间！）。

##### 5.4.2 两个二元变量之间的逻辑蕴含

当二元变量表示是/否决策时，经常出现的一个蕴含是

$$x = 1 \implies y = 1.$$

也就是说，如果 $x$ 代表的决策是“是”，那么 $y$ 代表的决策也是“是”。例如，如果你将一个客户分配给一个设施，你必须打开该设施。你可以通过指示约束或显式施加一个线性约束来强制执行这种关系

$$x \leq y.$$

如果 $x = 1$，这个约束强制 $1 \leq y$，等价地，$y = 1$。如果 $x = 0$，那么 $y$ 可以取任意值（0或1），符合预期。注意，这个公式是上一节的特例，通过取 $f(x) = x$，$b = 0$，和 $M = 1$ 得到。

#### 5.5 练习题

1.  在使用放射线治疗脑肿瘤时，医生希望尽可能多的放射线轰击包含肿瘤的组织。然而，约束条件是正常组织能承受的最大放射线量是有限的，超过这个量会造成组织损伤。因此，医生必须决定如何瞄准放射线，以最大化照射到肿瘤组织的放射线量，同时不损伤正常组织。作为这种情况的一个简单示例，假设有三种类型的放射线束（束的区别在于瞄准的位置和强度）可以瞄准一个肿瘤。包含肿瘤的区域被划分为四个区域：两个区域包含正常组织（区域1和2），两个区域包含肿瘤（区域3和4）。每种类型的束向每个区域输送的放射线量如表5.27所示。如果每个正常组织区域最多能承受40单位的放射线，那么应该使用哪些束来最大化肿瘤接收到的总放射线量？（改编自S. Christian Albright和Wayne L. Winston所著的《商业分析：数据分析与决策，第六版》。）

**表5.27：问题1的数据**

| 束 | 区域1 | 区域2 | 区域3 | 区域4 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 24 | 18 | 12 | 30 |
| 2 | 18 | 15 | 9 | 27 |
| 3 | 14 | 12 | 20 | 20 |

2.  USP Media需要为其主要客户Tesma在一个为期两天的规划期内，决定在四个可用电视节目中各安排多少个广告时段（30秒广告）。USP不允许

#### 5.5 练习题

对于同一客户在同一电视节目/同一天内，不得安排超过三个广告位。Tesma公司要求通过整体广告计划，至少触达5000万30-50岁的男性用户。Tesma的预算为1,000,000美元。可用的电视节目、其成本（每个广告位，单位：千美元）和预期受众（每个广告位，单位：百万人）数据在MILP_P2_media_cost_audience.csv文件中提供。

- (a) 制定一个使预算偏差最小化的广告计划。
- (b) 该计划的预期受众覆盖量是多少？
- (c) 该计划的预算偏差是多少？

3. 对于K-5学生课程表用例，如果我们允许每个年级的面对面教学时间最多相差一小时，那么总的面对面教学时间会增加多少？也就是说，如果一年级有两小时的面对面教学时间，那么二年级可以有一到三小时。

4. 对于母乳用例，更新目标函数以最小化新站点数量（而不是最小化距离 × 权重 × 数量），但不允许总距离 × 权重 × 数量超过800万。

5. 对于母乳用例，通过减少变量数量、移除超出允许距离的捐赠者/投放点组合，评估运行时间的改进情况。

6. 对于母乳用例，通过将大M约束（5.8）分解为对所有$d$和$s$的$Assign_{d,s} \leq Open_s$，评估运行时间的差异。

## 第6章

### 非线性规划

一些现实世界的优化问题自然涉及决策变量之间的非线性关系。例如，收入最大化可能涉及两个决策变量的乘积，一个代表价格，另一个代表作为价格递减函数的预期销售额。本章首先回顾非线性规划（NLP）的概念，然后介绍两个基于实际应用的用例，最后提供与这些用例相关的若干练习题。

#### 6.1 概念回顾

*非线性规划（NLP）问题*是一种所有变量都是连续的，并且目标函数和/或某些约束不是线性的优化问题。需要强调的是，如果并非所有变量都是连续的，那么该问题将是*混合整数非线性规划（MINLP）*，这会带来巨大的麻烦。本章仅讨论NLP。用数学符号表示，该问题是在约束$g_i(x_1, \dots, x_n) = b_i$（$i \in \{1, \dots, m\}$）和$\ell_j \le x_j \le u_j$（$j \in \{1, \dots, n\}$）下，最大化或最小化函数$f(x_1, \dots, x_n)$。这里，$f$是*目标函数*，$g_i$函数是*约束函数*，$b_i$是*右端项*，$\ell_j$和$u_j$分别是决策变量$x_j$的*下界和上界*。通常，决策变量代表物理量，其中$\ell_j = 0$且$u_j = \infty$，但任一界可以是有限的或无限的。为简单起见，此处使用的符号将每个约束表示为等式，但大多数NLP求解器接受=、≤和≥约束的任意组合。

要解决NLP问题，两种替代算法很常见：

- *有效集算法*在每次迭代中考虑所有等式约束和不等式约束的一个子集。这种方法可能很有帮助，因为通过暂时忽略一些不等式约束，可以减少总体计算时间。
- *内点法*对于大规模NLP可能很高效，部分原因是它可以自然地使用并行处理。

SAS提供了这两种NLP算法，内点法是默认选项。*并发*选项可以在多个线程上同时运行有效集和内点法算法，并在第一个算法完成时返回最优解。两种算法都返回一个*局部最优*解，该解是可行的，并且比任何邻近解具有更好的目标值。相比之下，*全局最优*解是可行的，并且在所有解（无论是否邻近）中具有最佳可能的目标值。对于具有许多局部最优解的问题，*多起点*选项可以提高找到全局最优解的可能性。有关SAS中NLP求解器的更多信息，请参阅[SAS23]中的非线性规划求解器章节。

在Python中，最常用的非线性规划求解器之一是IPOPT [dt22a]。

有关非线性模型和求解算法的深入信息，请参考[BSS13]。

#### 6.2 用例：优化前列腺近距离治疗中的种子放置

前列腺癌的放射治疗可以通过近距离治疗（永久植入放射性种子或高剂量率治疗）进行。在近距离治疗中，放射源（碘-125或钯-103）被永久植入前列腺中，其模式旨在最大化肿瘤剂量，同时避免周围正常组织过度暴露。放射性种子植入的一个主要限制是难以在前列腺内按照指定的几何模式精确放置60-150个种子。如果一个种子被放置在特定位置，那么它会对治疗区域内的每个点贡献一定量的辐射剂量。所有结构的剂量下限和上限是预先定义的。

以下用例是基于为纪念斯隆-凯特琳癌症中心进行的扩展研究的简化应用[LZ08]，该研究获得了2007年INFORMS颁发的弗朗茨·埃德尔曼奖（Franz Edelman Award for Achievement in Advanced Analytics, Operations Research, and Management Science）。

我们还要提到，纪念斯隆-凯特琳癌症中心的研究人员在2021年再次成为弗朗茨·埃德尔曼奖的决赛选手，这次是他们在医学物理领域的工作，通过高能光子束放置优化改进了放射治疗[ZHZ+22]。

##### 6.2.1 问题定义

用优化术语来说，我们需要决定种子放置的位置，使得健康组织的暴露最小化，同时实现肿瘤组织的靶向暴露。我们通过最小化所有点的最大暴露来解决这个问题，同时满足肿瘤点暴露的下限约束。贡献方程是种子到点距离的非线性函数，这实际上使其成为一个非线性优化问题。

辐射暴露通常与距离的平方根成反比[BFG+01]。然而，为了本例的说明和简化目的，我们将其定义为与距离成反比，并表示如下：

$$Exposure = \frac{1}{Distance}$$

##### 6.2.2 数据和设置输入

所需数据包括所有将要测量暴露的预定义点、它们的x和y坐标，以及分类为健康组织或肿瘤组织（数据输入）。我们还需要指定参数，例如要放置的种子数量（用户输入）和目标辐射暴露（用户输入）。

表6.1中的数据字典包含了关于表格和变量的更详细信息。

表6.1：数据字典

| 数据表 | 变量名 | 变量类型 | 变量描述 |
| :--- | :--- | :--- | :--- |
| INPUT_POINTS | Point_ID | Num | 每个点的唯一ID |
| INPUT_POINTS | X_Coord | Num | X坐标 |
| INPUT_POINTS | Y_Coord | Num | Y坐标 |
| INPUT_POINTS | Tumor_Flg | Num | 如果该点有肿瘤组织则为1，否则为0 |
| INPUT_SETTINGS | Setting_Name | Char | 配置设置的名称（例如，Num_Seeds） |
| INPUT_SETTINGS | Setting_Value | Num | 配置设置的值（例如，4） |

表6.2和表6.3显示了输入数据的快照。图6.1显示了肿瘤组织的热图，红色区域代表肿瘤组织，蓝色区域代表健康组织。

表6.2：INPUT_POINTS数据快照

| Point_ID | X_Coord | Y_Coord | Tumor_Flg |
| :--- | :--- | :--- | :--- |
| 1 | 1 | 1 | 0 |
| 2 | 1 | 2 | 1 |
| 3 | 1 | 3 | 0 |

表6.3：INPUT_SETTINGS数据快照

| Setting_Name | Setting_Value |
| :--- | :--- |
| NumSeeds | 3 |
| TargetTumorExp | 3 |

![](img/b2cb81e31e2972c972d02d63930c3376_87_0.png)

##### 6.2.3 数学公式

###### 用户自定义设置

表 6.4 展示了来自 `INPUT_SETTINGS` 表的用户自定义设置，这些设置在数学模型中被视为常量。

表 6.4：用户自定义设置
| 设置名称 | 设置描述 |
| :--- | :--- |
| numSeeds | 将在治疗区域放置的放射性粒子数量 |
| targetTumorExp | 治疗区域内肿瘤点的目标辐射暴露量 |

###### 维度

本用例中相关的维度是预定义的点和将要放置在治疗区域的粒子，如表 6.5 所示。

表 6.5：维度
| 维度名称 | 维度描述 |
| :--- | :--- |
| p ∈ POINTS | 治疗区域内的目标点集合 |
| s ∈ SEEDS | 将要放置在治疗区域的粒子集合 |

###### 数据参数

表 6.6 展示了从 `INPUT_POINTS` 表读取的预定义目标点的坐标。

表 6.6：数据参数
| 参数名称 | 参数描述 |
| :--- | :--- |
| pointX_p | 目标点 p 的 X 坐标 |
| pointY_p | 目标点 p 的 Y 坐标 |
| tumorFlg_p | 指示点 p 是否具有肿瘤组织的标志 |

###### 决策变量

关键的决策变量是每个粒子的精确位置（坐标），以及一个表示每个点暴露量的辅助变量，如表 6.7 所示。

表 6.7：决策变量
| 变量名称 | 变量描述 |
| :--- | :--- |
| $SeedX_s$ | 粒子 $s$ 的 X 坐标 |
| $SeedY_s$ | 粒子 $s$ 的 Y 坐标 |
| $Exposure_p$ | 点 $p$ 处的辐射暴露量 |
| $MaxExposure$ | 所有 $p$ 点中的最大暴露量 |

###### 约束条件

本用例施加了以下约束：

$$\min_p pointX_p \le SeedX_s \le \max_p pointX_p \quad \text{for all } s \quad (6.1)$$
$$\min_p pointY_p \le SeedY_s \le \max_p pointY_p \quad \text{for all } s \quad (6.2)$$
$$Exposure_p = \sum_s \frac{1}{\sqrt{(SeedX_s - pointX_p)^2 + (SeedY_s - pointY_p)^2 + 0.01}} \quad \text{for all } p \quad (6.3)$$
$$Exposure_p \ge targetTumorExp \quad \text{for all } p|tumorFlg_p = 1 \quad (6.4)$$
$$MaxExposure \ge Exposure_p \quad \text{for all } p \quad (6.5)$$

约束 (6.1) 和 (6.2) 将粒子的放置限制在由目标点定义的治疗区域内。约束 (6.3) 通过计算每个粒子与每个点之间的欧几里得距离，然后应用我们之前介绍的暴露方程，来定义每个点的总暴露量。我们在分母中添加了一个小的扰动值以避免除以零。约束 (6.4) 要求肿瘤组织上的暴露量至少达到目标值。最后，约束 (6.5) 与最小化最大暴露量的目标函数一起建模时，将 $MaxExposure$ 决策变量的值设置为最大的 $Exposure_p$。

## 6.2 用例：优化粒子放置

###### 目标函数

本用例的目标是最小化所有目标点的最大暴露量：

$$\min \text{MinMaxExposure} = \text{MaxExposure}$$

##### 6.2.4 数学公式与 SAS 模型

表 6.8 和 6.9 展示了数学公式和相应的 SAS 代码。完整代码可在支持材料中找到。

表 6.8：集合、参数和变量的 SAS 代码
| 数学公式 | SAS 代码 |
| :--- | :--- |
| $numSeeds$ | num numSeeds; |
| $targetTumorExp$ | num targetTumorExp; |
| $p \in POINTS$ | set POINTS; |
| $s \in SEEDS$ | set SEEDS = 1..numSeeds; |
| $pointX_p$ | num pointX {POINTS}; |
| $pointY_p$ | num pointY {POINTS}; |
| $tumorFlg_p$ | num tumorFlg {POINTS}; |
| $SeedX_s$ | var SeedX {SEEDS}; |
| $SeedY_s$ | var SeedY {SEEDS}; |
| $Exposure_p$ | var Exposure {POINTS} >= 0; |
| $MaxExposure$ | var MaxExposure >= 0; |

表 6.9：约束和目标函数的 SAS 代码
| 数学公式 | SAS 代码 |
| :--- | :--- |
| $\min_s pointX_p \le SeedX_s$<br>$\max_s pointX_p \ge SeedX_s$<br>for all $s$ | `con Xbounds {s in SEEDS}:`<br>`min {p in POINTS} pointX[p] <= SeedX[s] <= max {p in POINTS} pointX[p];` |
| $\min_s pointY_p \le SeedY_s$<br>$\max_s pointY_p \ge SeedY_s$<br>for all $s$ | `con Ybounds {s in SEEDS}:`<br>`min {p in POINTS} pointY[p] <= SeedY[s] <= max {p in POINTS} pointY[p];` |
| $Exposure_p$ for all $p$ | `con ExposureDef {p in POINTS}:`<br>`Exposure[p] =`<br>`sum {s in SEEDS} (1 /`<br>`(sqrt((SeedX[s] - pointX[p])^2 + (SeedY[s] - pointY[p])^2) + 0.01));` |
| $Exposure_p \ge targetTumorExp$ for all $p \mid tumorFlg_p = 1$ | `con ExposureLowerBound {p in POINTS: tumorFlg[p] = 1}:`<br>`Exposure[p] >= targetTumorExp;` |
| $MaxExposure \ge Exposure_p$ for all $p$ | `con MaxExposureCon {p in POINTS}:`<br>`MaxExposure >= Exposure[p];` |
| $\min MinMaxExposure = MaxExposure$ | `min MinMaxExposure = MaxExposure;` |

##### 6.2.5 SAS 输出

图 6.2 展示了 SAS 代码生成的解决方案摘要，包括目标函数的最优值。

表 6.12：SAS 输出
| The SAS System | |
| :--- | :--- |
| The OPTMODEL Procedure | |
| **Solution Summary** | |
| Solver | Multistart NLP |
| Algorithm | Interior Point Direct |
| Objective Function | MinMaxExposure |
| Solution Status | Optimal |
| Objective Value | 3.000000907 |
| Number of Starts | 100 |
| Number of Sample Points | 3200 |
| Number of Distinct Optima | 79 |
| Random Seed Used | 6814260 |
| Optimality Error | 2.4924616E-8 |
| Infeasibility | 2.616183E-10 |
| Presolve Time | 0.00 |
| Solution Time | 0.29 |

图 6.2：SAS 输出

##### 6.2.6 数学公式与 Python 模型

表 6.10 和 6.11 展示了数学公式和相应的 Python 代码。完整代码可在支持材料中找到。

表 6.10：集合、参数和变量的 Python 代码
| 数学公式 | Python 代码 |
| :--- | :--- |
| $numSeeds$ | m.numSeeds=Param() |
| $targetTumorExp$ | m.targetTumorExp=Param() |
| $p \in POINTS$ | m.points = Set() |
| $s \in SEEDS$ | m.seeds = RangeSet(1,m.numSeeds,1) |
| $pointX_p$ | m.pointX = Param(m.points) |
| $pointY_p$ | m.pointY = Param(m.points) |
| $tumorFlg_p$ | m.tumorFlg = Param(m.points) |
| $SeedX_s$ | m.SeedX = Var(m.seeds, domain=Reals) |
| $SeedY_s$ | m.SeedY = Var(m.seeds, domain=Reals) |
| $Exposure_p$ | m.Exposure = Var(m.points,domain=NonNegativeReals) |
| $MaxExposure$ | m.MaxExposure = Var(domain=NonNegativeReals) |

## 6.2 用例：优化粒子放置

表 6.11：约束和目标函数的 Python 代码
| 数学公式 | Python 代码 |
| :--- | :--- |
| $\min_p pointX_p \le SeedX_s$<br>$\max_p pointX_p \le$<br>for all $s$ | def Seed_Placement_X_Rule(m,s):<br>return (min(m.pointX[p] for p in m.points), m.SeedX[s],<br>max(m.pointX[p] for p in m.points))<br>m.SeedPlacementXArea = Constraint(m.seeds,rule=Seed_Placement_X_Rule) |
| $\min_p pointY_p \le SeedY_s$<br>$\max_p pointY_p \le$<br>for all $s$ | def Seed_Placement_Y_Rule(m,s):<br>return (min(m.pointY[p] for p in m.points), m.SeedY[s],<br>max(m.pointY[p] for p in m.points))<br>m.SeedPlacementYArea = Constraint(m.seeds,rule=Seed_Placement_Y_Rule) |
| $Exposure_p$ for all $p$ | def Exposure_Def_Rule(m,p):<br>return sum(1/(((m.SeedX[s]-m.pointX[p])**(2)+<br>(m.SeedY[s]-m.pointY[p])**(2))**(1/2)+0.01) for s in m.seeds)<br>== m.Exposure[p]<br>m.ExposureDefinition = Constraint(m.points,rule=Exposure_Def_Rule) |
| $Exposure_p \ge$<br>targetTumorExp for all $p|tumorFlg_p = 1$ | def Min_Tumor_Exp_Rule(m,p):<br>if m.tumorFlg[p]==1:<br>return m.Exposure[p] >= m.targetTumorExp<br>return Constraint.Skip<br>m.MinTumorExposure = Constraint(m.points,rule=Min_Tumor_Exp_Rule) |
| $MaxExposure \ge Exposure_p$ for all $p$ | def Max_Exposure_Rule(m,p):<br>return m.Exposure[p] <= m.MaxExposure<br>m.MaxExposureRule = Constraint(m.points,rule=Max_Exposure_Rule) |
| $\min MinMaxExposure = MaxExposure$ | def Min_Max_Exposure_Rule(m)<br>return (m.MaxExposure)<br>m.MinMaxExposure = Objective(rule=Min_Max_Exposure_Rule, sense=minimize) |

##### 6.2.7 Python 输出

图 6.3 展示了 Python 代码生成的输出，包括目标函数的最优值。

```
Solver Status:

- Status: ok
  Message: Ipopt 3.11.1\x3a Optimal Solution Found
  Termination condition: optimal
  Id: 0
  Error rc: 0
  Time: 0.09293007850646973

Optimum Objective Function Value:

2.999999984664533
```

图 6.3：Python 输出

##### 6.2.8 输出结果

表 6.12 展示了最优结果的快照，代表了每个粒子应放置的精确位置（坐标）。图 6.4 展示了该解决方案的热力图，其中三个粒子的位置用 * 标出，颜色代表暴露量。例如，颜色越红，表示所有粒子的总暴露量越高。

表 6.12：最优结果数据快照
| Seed_ID | X_Coord | Y_Coord |
| :---: | :---: | :---: |
| 1 | 2.5728 | 2.7079 |
| 2 | 3.6943 | 1.3182 |
| 3 | 1.3530 | 2.3167 |

#### 6.3 应用案例：优化堤坝高度以预防洪水

洪水预防政策在全球范围内都具有相关性，但在海平面以下和高水位国家（如荷兰）则更为关键。洪水发生的概率可能极高，对人类生命造成的后果可能是灾难性的。已有多种模型被提出，用于选择最优投资政策，该政策需在平衡投资与预期灾害管理成本的同时，明确堤坝、结构和沙丘的建设特性。

以下应用案例源自并简化自 Brekelmans 等人 [BHRE12] 的研究，该研究获得了 INFORMS 颁发的 2013 年 Franz Edelman 高级分析、运筹学和管理科学成就奖。参数值提取自 Eijgenraam 等人 [EBdHR17] 的相关出版物。

##### 6.3.1 问题定义

为应对洪水预防问题，当局需要决定在规划期内如何逐步增加现有堤坝的高度。为平衡投资与损害成本，提供了用于估算洪水概率、建设成本和投资成本的非线性函数，这些函数均取决于每个计划期的高度增加量，以及从历史数据中估算并在此问题中提供的若干参数。

##### 6.3.2 数据与设置输入

此应用不需要显式数据，但需要若干参数（或用户定义的设置）来构建定义洪水概率、投资成本和损害成本的非线性方程（用户输入）。为简化代码，我们将直接在公式和代码语法中设置这些参数，而非像之前的应用那样从数据输入表中获取。

##### 6.3.3 数学公式

###### 用户定义的设置

表 6.13 显示了在数学模型中被视为常数的用户定义设置。

表 6.13：用户定义的设置

| 设置名称 | 设置描述 |
| :--- | :--- |
| prob0 | 初始洪水概率 |
| damageCost0 | 初始损害成本 |
| α | 洪水概率函数的形状参数 |
| η | 洪水概率函数的形状参数 |
| γ | 经济增长率参数 |
| ζ | 损害成本函数的形状参数 |
| λ | 投资成本函数的形状参数 |
| c | 投资成本函数的形状参数 |
| b | 投资成本函数的形状参数 |
| timeHorizon | 规划期内的期数 |

###### 维度

此应用案例中相关的维度是规划期内可以做出决策的时期，如表 6.14 所示。

表 6.14：维度

| 维度名称 | 维度描述 |
| :--- | :--- |
| $p \in PERIODS$ | 规划期内的时期集合 |

###### 决策变量

关键决策变量是每个时期设定的高度增量。支持公式的其他决策变量包括每个时期的总高度、与该高度相关的洪水概率以及损害和投资成本，如表 6.15 所示。

表 6.15：决策变量

| 变量名称 | 变量描述 |
| :--- | :--- |
| $PeriodHeightInc_p$ | 时期 $p$ 的高度增量 |
| $TotalHeightInc_p$ | 时期 $p$ 的累计高度增量 |
| $FloodProb_p$ | 时期 $p$ 的洪水概率 |
| $DamageCost_p$ | 时期 $p$ 因洪水造成的损害成本 |
| $InvCost_p$ | 时期 $p$ 堤坝高度增加的投资成本 |

###### 约束条件

此应用案例施加了以下约束：

$TotalHeightInc_p = \sum_{p1=1}^{p} PeriodHeightInc_{p1}$ 对所有 $p$ (6.6)

$FloodProb_p = prob0 \times e^{\alpha(\eta p - TotalHeightInc_p)}$ 对所有 $p$ (6.7)

$DamageCost_p = damageCost0 \times e^{\gamma p + \zeta TotalHeightInc_p}$ 对所有 $p$ (6.8)

$InvCost_p = (c + b \times PeriodHeightInc_p) \times e^{\lambda TotalHeightInc_p}$ 对所有 $p$ (6.9)

约束 (6.6) 通过汇总各时期增量来计算累计高度增加。约束 (6.7) 将时期 $p$ 发生洪水的概率定义为 $TotalHeightInc_p$ 和给定形状参数的函数。类似地，约束 (6.8) 和 (6.9) 分别定义了损害成本和投资成本。

###### 目标函数

此应用案例的目标是最小化所有时期的总预期成本：

$$\min \ TotalCost = \sum_{p} (FloodProb_{p} \times DamageCost_{p} + InvCost_{p})$$

##### 6.3.4 数学公式与 SAS 模型

表 6.16 和 6.17 显示了数学公式和相应的 SAS 代码。完整代码可在支持材料中找到。

表 6.16：集合、参数和变量的 SAS 代码

| 数学公式 | SAS 代码 |
| :--- | :--- |
| $prob0$ | num prob0 = 0.00044; |
| $damageCost0$ | num damageCost0 = 1565; |
| $\alpha$ | num alpha = 0.0330; |
| $\eta$ | num eta = 0.320; |
| $\gamma$ | num gamma = 0.0196; |
| $\zeta$ | num zeta = 0.00377; |
| $\lambda$ | num lambda = 0.0014; |
| $c$ | num c = 16.69; |
| $b$ | num b = 0.63; |
| $timeHorizon$ | num timeHorizon = 100; |
| $p \in PERIODS$ | set PERIODS = 1..timeHorizon; |
| $PeriodHeightInc_{p}$ | var PeriodHeightInc {PERIODS} >= 0; |
| $TotalHeightInc_{p}$ | var TotalHeightInc {PERIODS} >= 0; |
| $FloodProb_{p}$ | var FloodProb {PERIODS} >= 0; |
| $DamageCost_{p}$ | var DamageCost {PERIODS} >= 0; |
| $InvCost_{p}$ | var InvCost {PERIODS} >= 0; |

表 6.17：约束和目标函数的 SAS 代码

| 数学公式 | SAS 代码 |
| :--- | :--- |
| $TotalHeightInc_p = \sum_{p_1=1}^{p} PeriodHeightInc_{p_1}$ 对所有 $p$ | `con TotalHeightDef {p in PERIODS}: TotalHeightInc [p] = sum {p1 in PERIODS: p1 <= p} PeriodHeightInc[p1];` |
| $FloodProb_p = prob0 \times e^{\alpha(\eta p - TotalHeightInc_p)}$ 对所有 $p$ | `con FloodProbDef {p in PERIODS}: FloodProb [p] = prob0 * exp(alpha*(eta*p - TotalHeightInc[p]));` |
| $DamageCost_p = damageCost0 \times e^{\gamma p + \zeta TotalHeightInc_p}$ 对所有 $p$ | `con DamageCostDef {p in PERIODS}: DamageCost [p] = damageCost0 * exp(gamma*p + zeta*TotalHeightInc[p]);` |
| $InvCost_p = (c + b \times PeriodHeightInc_p) \times e^{\lambda TotalHeightInc_p}$ 对所有 $p$ | `con InvCostDef {p in PERIODS}: InvCost [p] = (c + b*PeriodHeightInc[p]) * exp(lambda*TotalHeightInc[p]);` |
| $\min TotalCost = \sum_p (FloodProb_p \times DamageCost_p + InvCost_p)$ | `min TotalCost = sum {p in PERIODS} (FloodProb[p] * DamageCost[p] + InvCost[p]);` |

##### 6.3.5 SAS 输出

图 6.5 显示了 SAS 代码生成的解决方案摘要，包括目标函数的最优值。

| SAS 系统 |
| :--- |
| OPTMODEL 过程 |
| **解决方案摘要** |
| 求解器 | 多起点 NLP |
| 算法 | 内点直接法 |
| 目标函数 | TotalCost |
| 解状态 | 最优 |
| 目标值 | 1910.229532 |
| 起点数 | 59 |
| 样本点数 | 1600 |
| 不同最优解数 | 2 |
| 使用的随机种子 | 6064271 |
| 最优性误差 | 9.126878E-12 |
| 不可行性 | 1.2699843E-7 |
| 预求解时间 | 0.00 |
| 求解时间 | 1.60 |

图 6.5：SAS 输出

##### 6.3.6 数学公式与 Python 模型

表 6.18 和 6.19 显示了数学公式和相应的 Python 代码。完整代码可在支持材料中找到。

表 6.18：集合、参数和变量的 Python 代码

| 数学公式 | Python 代码 |
| :--- | :--- |
| $prob0$ | m.prob0 = 0.00044 |
| $damageCost0$ | m.damageCost0 = 1565 |
| $\alpha$ | m.alpha = 0.0330 |
| $\eta$ | m.eta = 0.320 |
| $\gamma$ | m.gamma = 0.0196 |
| $\zeta$ | m.zeta = 0.00377 |
| $\lambda$ | m.lambda1 = 0.0014 |
| $c$ | m.c = 16.69 |
| $b$ | m.b = 0.63 |
| $timeHorizon$ | m.timeHorizon = 100 |
| $p \in PERIODS$ | m.periods = RangeSet(1, m.timeHorizon, 1) |
| $PeriodHeightInc_p$ | m.PeriodHeightInc = Var(m.periods, domain=NonNegativeReals) |
| $TotalHeightInc_p$ | m.TotalHeightInc = Var(m.periods, domain=NonNegativeReals) |
| $FloodProb_p$ | m.FloodProb = Var(m.periods, domain=NonNegativeReals) |
| $DamageCost_p$ | m.DamageCost = Var(m.periods, domain=NonNegativeReals) |
| $InvCost_p$ | m.InvCost = Var(m.periods, domain=NonNegativeReals) |

## 表 6.19：约束与目标函数的 Python 代码

| 数学公式 | Python 代码 |
| :--- | :--- |
| $TotalHeightInc_p = \sum_{p1=1}^{p} PeriodHeightInc_{p1}$，对所有 $p$ | `def Total_H_Inc_Def_Rule(m,p):`<br>`    return (sum(m.PeriodHeightInc[p1] for p1 in m.periods if p1 <= p)`<br>`            == m.TotalHeightInc[p])`<br>`m.Total_H_Inc_Def = Constraint(m.periods, rule=Total_H_Inc_Def_Rule)` |
| $FloodProb_p = prob0 \times e^{\alpha(p1-p) - TotalHeightInc_p}$，对所有 $p$ | `def Flood_Prob_Def_Rule(m,p):`<br>`    return (m.prob0*exp(m.alpha*(m.eta*p-m.TotalHeightInc[p]))`<br>`            == m.FloodProb[p])`<br>`m.Flood_Prob_Def = Constraint(m.periods, rule=Flood_Prob_Def_Rule)` |
| $DamageCost_p = damageCost0 \times e^{\gamma p + \zeta TotalHeightInc_p}$，对所有 $p$ | `def Damage_Cost_Def_Rule(m,p):`<br>`    return (m.damageCost0*exp(m.gamma*p+m.zeta*m.TotalHeightInc[p])`<br>`            == m.DamageCost[p])`<br>`m.Damage_Cost_Def = Constraint(m.periods, rule=Damage_Cost_Def_Rule)` |
| $InvCost_p = (c + bPeriodHeightInc_p) \times e^{\lambda TotalHeightInc_p}$，对所有 $p$ | `def Inv_Cost_Def_Rule(m,p):`<br>`    return ((m.c+m.b*m.PeriodHeightInc[p])*`<br>`            exp(m.lambda1*(m.TotalHeightInc[p]))== m.InvCost[p])`<br>`m.Inv_Cost_Def = Constraint(m.periods, rule=Inv_Cost_Def_Rule)` |
| $\min TotalCost = \sum_p (FloodProb_p \times DamageCost_p + InvCost_p)$ | `def Min_Total_Cost_Rule(m):`<br>`    return (sum(m.FloodProb[p]*m.DamageCost[p]+m.InvCost[p]`<br>`            for p in m.periods))`<br>`m.Min_Total_Cost = Objective(rule=Min_Total_Cost_Rule, sense=minimize)` |

##### 6.3.7 Python 输出

图 6.6 展示了 Python 代码生成的输出，包括目标函数的最优值。

```
Solver Status:

- Status: ok
  Message: Ipopt 3.11.1\x3a Optimal Solution Found
  Termination condition: optimal
  Id: 0
  Error rc: 0
  Time: 0.1491379737854004

Optimum Objective Function Value:
1910.2295282458997
```

图 6.6：Python 输出

##### 6.3.8 输出结果

表 6.20 展示了最优结果的快照，代表了每个时期需要增加的高度。

表 6.20：最优结果数据快照

| 时期 | 高度增加 |
|---|---|
| 1 | 0.00004 |
| 2 | 0.00005 |
| 3 | 0.00009 |
| 4 | 0.00068 |
| 5 | 0.44299 |
| 6 | 0.75764 |

图 6.7 展示了最优解的图表，以及由此产生的洪水概率。正如预期的那样，洪水概率随着高度的增加而降低。

![](img/b2cb81e31e2972c972d02d63930c3376_105_0.png)

图 6.7：最优解与洪水概率

#### 6.4 练习题

1.  一家二手店需要为十件商品制定降价计划，以便为未来两周内预期捐赠的更新季节性商品腾出空间。每件商品的当前价格（美元/磅）和当前库存（磅）在 NLP_P2_item_base_prices.csv 中提供。商店在规划期结束时不能持有超过 15 磅的这些商品。规划期结束时剩余的任何库存都需要以每磅 1.2 美元的费用由商店处理。假设每个产品 $p$ 的简化价格-需求关系如下：

    $$Demand_p = \frac{BasePrice_p - MarkedPrice_p}{BasePrice_p} \times Inventory_p$$

    为每件商品制定一个最优定价计划，以最大化商店的收入（考虑商品的处理费用）。规划期结束时的最优收入是多少？

2.  对于种子放置用例，省略约束 (6.1) 和 (6.2)，改为对 $SeedX_s$ 和 $SeedY_s$ 变量施加下界和上界。在 SAS 中，你可以在 VAR 语句中执行此操作，或者通过修改 .lb 和 .ub 变量后缀来实现。比较此更改前后日志中的预求解问题统计数据。

3.  对于种子放置用例，分别将种子数量更改为 1、2 和 4 来求解问题，并比较所得的解。

4.  对于种子放置用例，修改代码以最小化总暴露量 $\sum_p Exposure_p$，同时满足对所有肿瘤 $p$ 的 $Exposure_p \geq targetTumorExp$ 约束。

5.  对于防洪用例，修改代码以禁止在前 50 年、75 年和 100 年内增加高度，并研究由此产生的最优解。

6.  对于防洪用例，修改输入参数以增加损害成本和/或减少投资成本，并描述对最优解的影响。

## 第 7 章

### 网络优化

网络通常用于建模涉及实体对之间关系的优化问题。本章首先回顾网络优化概念，然后介绍两个基于实际应用的用例，最后提供与这些用例相关的几个练习题。

#### 7.1 概念回顾

网络由一组称为 *节点* 的对象和一组 *链接* 组成，链接代表节点对之间的关系。例如，在道路网络中，节点对应于交叉路口，两个节点之间的链接对应于连接它们的道路，一个常见的优化问题是找到网络中两个指定节点之间的最短路径。解决网络优化问题的一种方法是显式地引入决策变量、线性目标函数和线性约束，然后调用线性规划求解器或混合整数线性规划求解器。SAS 还提供了一个网络求解器，它调用专门的算法来解决几类网络问题，包括：

-   双连通分量
-   团枚举
-   连通分量
-   环枚举
-   线性分配
-   最大流
-   最小费用网络流
-   最小割
-   最小生成树
-   路径枚举
-   最短路径
-   拓扑排序
-   传递闭包
-   旅行商问题
-   车辆路径问题

对于这些问题，你只需要指定节点、链接和任何相关的数值属性（例如链接权重），而无需显式定义变量、目标函数和约束。有关 SAS 中网络求解器的更多信息，请参阅 [SAS23] 中的网络求解器章节。

本章中的用例对应于旅行商问题 (TSP) 和车辆路径问题 (VRP)。在 TSP 中，给定一组节点和一组链接，每个链接都有一个权重，表示这两个节点之间的距离。问题是要找到一个最优的 *行程*，该行程恰好访问每个节点一次，并最小化由链接权重之和衡量的总行驶距离。这个色彩斑斓的问题名称的由来是，节点代表城市，行程代表一位销售员的旅行路线，他离开家乡城市，访问每个其他城市，然后返回家中。图 7.1 展示了一个包含 200 个节点的完整网络的最优 TSP 解，其中每个链接权重是两个节点之间的欧几里得距离。

![](img/b2cb81e31e2972c972d02d63930c3376_109_0.png)

图 7.1：TSP 解

#### 7.2 用例：优化临床样本路由

在 VRP 中，一个节点代表一个仓库，其他节点代表客户，每个客户都有必须满足的需求。每个链接权重再次对应于行驶距离（或成本）。你还会得到一组车辆，每辆车都有一个容量，限制了它可以服务的总需求。问题是要找到一组最优的子行程（每辆车一个），这些子行程从仓库开始并结束于仓库，共同恰好访问每个客户一次，同时遵守车辆容量限制，并最小化由所有车辆的链接权重之和衡量的总成本。图 7.2 展示了一个包含 21 个客户（22 个节点）的完整网络的最优 VRP 解，其中节点标签是客户需求，每辆车的容量为 3000，链接权重是欧几里得距离。

![](img/b2cb81e31e2972c972d02d63930c3376_110_0.png)

图 7.2：VRP 解

有关网络模型和求解算法的深入信息，请参考 [Ber91]。

## 7.2 用例：优化马拉维临床样本路由——TSP

获得诊断检测服务是公共卫生系统的关键要素，尤其是在 HIV 等传染病高发的国家

## 7.2 应用案例：优化临床样本运输路线

以及结核病。这些检测服务需要每日物流收集和运输临床样本进行处理。高效的路线是样本及时送达和患者及时诊断的关键。

在本节中，我们将回顾由Gibson等人[GDJ+23]进行的日常路线优化工作的简化版本，该工作在2020年获得了INFORMS的“用运筹学做好事”奖。此简化被建模为旅行商问题（TSP），旨在找到一条路线，其中一组地点必须被访问恰好一次，同时最小化总旅行距离。关于解决TSP的最新方法的全面描述，请参见[ABCC06]。我们将使用Miller、Tucker和Zemlin在[MTZ60]中提出的一个简单（但效率较低）的紧凑公式。

##### 7.2.1 问题定义

多个地点有需要被取走并运送到实验室进行处理的实验室样本。我们假设只有一辆车从实验室出发，在访问所有地点后返回实验室。

##### 7.2.2 数据与设置输入

此模型需要所有地点之间的距离（数据输入）。表7.1中的数据字典包含了关于该表和变量的更详细信息。

表7.1：数据字典

| 数据表 | 变量名 | 变量类型 | 变量描述 |
| :--- | :--- | :--- | :--- |
| INPUT_DIST | From | Num | 车辆离开的设施（例如，1） |
| INPUT_DIST | To | Num | 车辆前往的设施（例如，2） |
| INPUT_DIST | Dist | Num | 距离（例如，4.3） |

表7.2显示了输入数据的快照。

表7.2：INPUT_DIST 数据快照

| From | To | Dist |
| :---: | :---: | :---: |
| 1 | 2 | 7.27 |
| 1 | 3 | 3.58 |
| 1 | 4 | 3.04 |

##### 7.2.3 数学公式

###### 维度

为了与TSP文献保持一致，我们将地点称为*节点*，节点对之间的连接称为*链接*。本应用案例中相关的维度是节点集和链接集，如表7.3所示。

表7.3：维度

| 维度名称 | 维度描述 |
| :--- | :--- |
| $i \in NODES$ | 地点集合 |
| $(i, j) \in LINKS$ | 节点对之间的连接集合 |

###### 数据参数

表7.4显示了从INPUT_DIST表读取的输入参数。

表7.4：数据参数

| 参数名称 | 参数描述 |
| :--- | :--- |
| $N$ | 需要访问的节点数量 |
| $dist_{i,j}$ | 从节点 $i$ 到节点 $j$ 的距离 |

###### 决策变量

关键的决策变量是链接 $(i, j)$ 是否被使用以及节点 $i$ 被访问的顺序，如表7.5所示。

表7.5：决策变量

| 变量名称 | 变量描述 |
| :--- | :--- |
| $Use_{i,j}$ | 二进制变量，表示链接 $(i, j)$ 是否在车辆路线中被使用 |
| $Order_i$ | 访问节点的顺序 |

###### 约束条件

本应用案例施加了以下约束：

$$\sum_{i \neq j} Use_{i,j} = 1 \quad \text{for all } j \quad (7.1)$$
$$\sum_{j \neq i} Use_{i,j} = 1 \quad \text{for all } i \quad (7.2)$$
$$Order_i - Order_j + N \times Use_{i,j} \leq N - 1 \quad \text{for all } (i, j) \mid j \neq 1 \quad (7.3)$$

约束 (7.1) 和 (7.2) 要求每个节点被访问和离开恰好一次。约束 (7.3) 保证没有子回路；也就是说，路线是一个大的回路。为简单起见，我们假设实验室是节点1。要理解 (7.3) 如何消除子回路，假设 $C$ 是一个不包含节点1的（非空）子回路中的链接集。那么沿着子回路对 (7.3) 求和将得到

$$\sum_{(i,j) \in C} (Order_i - Order_j + N \times 1) \leq \sum_{(i,j) \in C} (N - 1),$$

这简化为错误的陈述

$$N|C| \leq (N - 1)|C|,$$

因此任何包含此类子回路的解都会违反约束。

###### 目标函数

本应用案例的目标是最小化旅行距离：

$$\min \ TotalCost = \sum_{i,j} dist_{i,j} \times Use_{i,j}$$

##### 7.2.4 数学公式与SAS模型

表7.6和表7.7显示了数学公式和相应的SAS代码。完整代码可在支持材料中找到。

表7.6：集合、参数和变量的SAS代码

| 数学公式 | SAS 代码 |
| :--- | :--- |
| $N$ | `num n = card(NODES);` |
| $(i, j) \in \text{LINKS}$<br>$i \in \text{NODES}$ | `set <num,num> LINKS;`<br>`set NODES = union {<i,j> in LINKS} {i,j};` |
| $dist_{i,j}$ | `num dist {LINKS};` |
| $Use_{i,j}$<br>$Order_i$ | `var Use {LINKS} binary;`<br>`var Order {NODES} >= 0 <= n - 1 integer;` |

表7.7：约束和目标函数的SAS代码

| 数学公式 | SAS 代码 |
| :--- | :--- |
| $\sum_{i \neq j} Use_{i,j} = 1$<br>for all $j$ | `con EnterNode {j in NODES}:`<br>`sum {<i,(j)> in LINKS} Use[i,j] = 1;` |
| $\sum_{j \neq i} Use_{i,j} = 1$<br>for all $i$ | `con LeaveNode {i in NODES}:`<br>`sum {<(i),j> in LINKS} Use[i,j] = 1;` |
| $Order_i - Order_j + N \times Use_{i,j} \leq N - 1$<br>for all $(i, j) \mid j \neq 1$ | `con NoSubtours {<i,j> in LINKS: j ne 1}:`<br>`Order[i] + 1 - Order[j] <= n * (1 - Use[i,j]);` |
| $\min TotalCost = \sum_{i,j} dist_{i,j} \times Use_{i,j}$ | `min TotalCost =`<br>`sum {<i,j> in LINKS} dist[i,j] * Use[i,j];` |

##### 7.2.5 SAS输出

图7.3显示了SAS代码生成的解决方案摘要，包括目标函数的最优值。更详细的示例输出在第7.2.8节中介绍。

![](img/b2cb81e31e2972c972d02d63930c3376_115_0.png)

图7.3：SAS输出

##### 7.2.6 数学公式与Python模型

表7.8和表7.9显示了数学公式和相应的Python代码。请注意，在此特定情况下，为了使Python代码正常运行，$N$ 参数需要在NODES集合之前定义，而 $dist$ 参数需要在LINKS集合之后定义。完整代码可在支持材料中找到。

表7.8：集合、参数和变量的Python代码

| 数学公式 | Python 代码 |
| :--- | :--- |
| $N$ | `m.N = len(pd.unique(input_dist['From']))` |
| $i \in NODES$<br>$(i,j) \in LINKS$ | `m.nodes = RangeSet(1,m.N)`<br>`m.links = Set(initialize=[(i,j)`<br>`for i in m.nodes for j in m.nodes if i != j])` |
| $dist_{i,j}$ | `m.dist = Param(m.links)` |
| $Use_{i,j}$<br>$Order_i$ | `m.Use = Var(m.links, domain=Binary)`<br>`m.Order = Var(m.nodes, domain=NonNegativeIntegers,`<br>`bounds=(0,m.N-1))` |

表7.9：约束和目标函数的Python代码

| 数学公式 | Python 代码 |
| :--- | :--- |
| $\sum_{i \neq j} Use_{i,j} = 1$<br>for all $j$ | `def Enter_Once_Rule(m,j):`<br>`    return (sum(m.Use[i,j] for i in m.nodes if i!=j) == 1)`<br>`m.Enter_All = Constraint(m.nodes,rule=Enter_Once_Rule)` |
| $\sum_{j \neq i} Use_{i,j} = 1$<br>for all $i$ | `def Leave_Once_Rule(m,i):`<br>`    return (sum(m.Use[i,j] for j in m.nodes if i!=j) == 1)`<br>`m.Leave_All = Constraint(m.nodes,rule=Leave_Once_Rule)` |
| $Order_i - Order_j + N \times Use_{i,j} \leq N - 1$ for all $(i,j) \mid j \neq 1$ | `def NoSubT_Rule(m,i,j):`<br>`    if j!=1: return (m.Order[i] - m.Order[j]`<br>`        + m.N * m.Use[i,j] <= m.N-1)`<br>`    else: return Constraint.Skip`<br>`m.NoSubT = Constraint(m.links, rule=NoSubT_Rule)` |
| $\min TotalCost = \sum_{i,j} dist_{i,j} \times Use_{i,j}$ | `def Min_Cost_Rule(m):`<br>`    return (sum(m.dist[i,j]*m.Use[i,j] for i,j in m.links))`<br>`m.Min_Cost = Objective(rule=Min_Cost_Rule,`<br>`sense=minimize)` |

##### 7.2.7 Python输出

图7.4显示了Python代码生成的输出，包括目标函数的最优值。更详细的示例输出在第7.2.8节中介绍。

```
Solver Status:

- Status: ok
  Termination condition: optimal
  Statistics:
    Branch and bound:
      Number of bounded subproblems: 1
      Number of created subproblems: 1
  Error rc: 0
  Time: 0.04198598861694336

Optimum Objective Function Value:
25.92
```

图7.4：Python输出

##### 7.2.8 输出结果

表7.10显示了最优结果的快照。这是构成最优路线的链接集。

表7.10：最优结果数据快照

| From | To |
|---|---|
| 1 | 4 |
| 4 | 5 |
| 5 | 8 |

#### 7.3 应用案例：优化马拉维临床样本运输路线——VRP

在上一节应用案例的基础上，我们现在将旅行商问题（TSP）扩展为车辆路径问题（VRP）。主要区别在于VRP能够为具有容量限制的车辆建模多条路线。

## 7.3 应用案例：优化临床样本路径

##### 7.3.1 问题定义

对车辆路径问题的这一扩展，通过引入每个地点的需求量和每辆车的容量，使我们能够更真实地建模这个临床样本路径问题。

##### 7.3.2 数据与设置输入

此应用需要所有地点对之间的距离以及每个地点的需求量（数据输入）。
表7.11中的数据字典包含了关于表格和变量的更详细信息。

表7.11：数据字典
| 数据表 | 变量名 | 变量类型 | 变量描述 |
| :--- | :--- | :--- | :--- |
| INPUT_DIST | From | Num | 车辆离开的设施（例如，1） |
| INPUT_DIST | To | Num | 车辆前往的设施（例如，2） |
| INPUT_DIST | Dist | Num | 距离（例如，4.3） |
| INPUT_DEMAND | Location | Num | 设施的数字标识（例如，1） |
| INPUT_DEMAND | Demand | Num | 需要提取的样本数量（例如，5） |

表7.12和表7.13展示了输入数据的快照。

表7.12：INPUT_DIST 数据快照
| From | To | Dist |
| :--- | :--- | :--- |
| 1 | 2 | 7.27 |
| 1 | 3 | 3.58 |
| 1 | 4 | 3.04 |

表7.13：INPUT_DEMAND 数据快照
| Location | Demand |
| :--- | :--- |
| 1 | 0 |
| 2 | 5 |
| 3 | 7 |

##### 7.3.3 数学公式

###### 用户定义设置

表7.14展示了用户定义的设置。为简化起见，我们假设每辆车具有相同的容量。

表7.14：用户定义设置
| 设置名称 | 设置描述 |
| :--- | :--- |
| numVehicles | 可用车辆总数 |
| cap | 车辆容量（假设所有车辆容量相同） |

###### 维度

为了与车辆路径问题文献保持一致，我们将地点称为*节点*，节点对之间的连接称为*链接*。此应用案例中相关的维度是节点集和链接集，如表7.15所示。

表7.15：维度
| 维度名称 | 维度描述 |
| :--- | :--- |
| $i \in NODES$ | 地点集合 |
| $(i, j) \in LINKS$ | 节点对之间的连接集合 |

###### 数据参数

表7.16展示了从INPUT_DIST和INPUT_DEMAND表中读取的输入参数。

表7.16：数据参数
| 参数名称 | 参数描述 |
| :--- | :--- |
| $N$ | 需要访问的节点数量 |
| $dist_{i,j}$ | 从节点 $i$ 到节点 $j$ 的距离 |
| $dem_i$ | 节点 $i$ 的需求量 |

###### 决策变量

关键的决策变量是链接 $(i, j)$ 是否被使用，以及访问节点 $i$ 后的累积需求量，如表7.17所示。

表7.17：决策变量
| 变量名称 | 变量描述 |
| :--- | :--- |
| $Use_{i,j}$ | 二进制变量，表示链接 $(i, j)$ 是否在车辆路径中使用 |
| $CDem_i$ | 访问节点 $i$ 后的累积需求量 |

###### 约束条件

此应用案例施加了以下约束：

$$\sum_{i \neq j} Use_{i,j} = 1 \quad \text{for all } j \neq 1 \quad (7.4)$$
$$\sum_{j \neq i} Use_{i,j} = 1 \quad \text{for all } i \neq 1 \quad (7.5)$$
$$\sum_{i \neq 1} Use_{i,1} = numVehicles \quad (7.6)$$
$$\sum_{j \neq 1} Use_{1,j} = numVehicles \quad (7.7)$$
$$CDem_i + dem_j - CDem_j \leq (cap + dem_j) \times (1 - Use_{i,j}) \quad \text{for all } (i, j) \mid j \neq 1 \quad (7.8)$$
$$CDem_j - CDem_i - dem_j \leq (cap - dem_j) \times (1 - Use_{i,j}) \quad \text{for all } (i, j) \mid j \neq 1 \quad (7.9)$$

约束(7.4)和(7.5)要求除实验室外的每个节点被访问和离开恰好一次。为简化起见，我们假设实验室是节点1。约束(7.6)和(7.7)要求实验室被访问和离开恰好 $numVehicles$ 次（每辆车一次）。约束(7.8)保证每辆车的路径由单个子回路组成。约束(7.9)不是必需的，但通过防止 $CDem_j$ 高估节点 $j$ 的实际累积需求量，可以产生更易于解释的输出。

###### 目标函数

此应用案例的目标是最小化行驶距离：

$$\min \ TotalCost = \sum_{i,j} dist_{i,j} \times Use_{i,j}$$

##### 7.3.4 数学公式与SAS模型

表7.18和表7.19展示了数学公式和相应的SAS代码。完整代码可在支持材料中找到。

表7.18：集合、参数和变量的SAS代码
| 数学公式 | SAS代码 |
| :--- | :--- |
| $numVehicles$ | num numVehicles = 3; |
| $cap$ | num cap = 100; |
| $N$ | num n = card(NODES); |
| $(i,j) \in LINKS$ | set <num,num> LINKS; |
| $i \in NODES$ | set NODES = union {<i,j> in LINKS} {i,j}; |
| $dist_{i,j}$ | num dist {LINKS}; |
| $dem_i$ | num dem {NODES}; |
| $Use_{i,j}$ | var Use {LINKS} binary; |
| $CDem_i$ | var CDem {NODES} >= 0 <= cap; |

表7.19：约束和目标函数的SAS代码
| 数学公式 | SAS代码 |
| :--- | :--- |
| $\sum_{i \neq j} Use_{i,j} = 1$ for all $j \neq 1$ | `con EnterNode {j in NODES diff {1}}:`<br>`sum {<i,(j)> in LINKS} Use[i,j] = 1;` |
| $\sum_{i \neq j} Use_{i,j} = 1$ for all $i \neq 1$ | `con LeaveNode {i in NODES diff {1}}:`<br>`sum {<(i),j> in LINKS} Use[i,j] = 1;` |
| $\sum_{i \neq 1} Use_{i,1} = numVehicles$ | `con EnterDepot:`<br>`sum {<i,1> in LINKS} Use[i,1] = numVehicles;` |
| $\sum_{j \neq 1} Use_{1,j} = numVehicles$ | `con LeaveDepot:`<br>`sum {<1,j> in LINKS} Use[1,j] = numVehicles;` |
| $(cap + dem_j) \times (1 - Use_{i,j}) \leq CDem_i - CDem_j$ for all $(i,j) \mid j \neq 1$ | `con NoSubtours {<i,j> in LINKS: j ne 1}:`<br>`CDem[i] + dem[j] - CDem[j] <=`<br>`(CDem[i].ub + dem[j] - CDem[j].lb) * (1 - Use[i,j]);` |
| $(cap - dem_j) \times (1 - Use_{i,j}) \leq CDem_j - CDem_i$ for all $(i,j) \mid j \neq 1$ | `con NoSubtours2 {<i,j> in LINKS: j ne 1}:`<br>`CDem[j] - CDem[i] - dem[j] <=`<br>`(CDem[j].ub - CDem[i].lb - dem[j]) * (1 - Use[i,j]);` |
| $\min TotalCost = \sum_{i,j} dist_{i,j} \times Use_{i,j}$ | `min TotalCost =`<br>`sum {<i,j> in LINKS} dist[i,j] * Use[i,j];` |

##### 7.3.5 SAS输出

图7.5展示了SAS代码生成的解决方案摘要，包括目标函数的最优值。更详细的示例输出见第7.3.8节。

| The SAS System | |
|---|---|
| The OPTMODEL Procedure | |
| Solution Summary | |
| Solver | Network |
| Problem Type | Vehicle Routing |
| Solution Status | Optimal |
| Objective Value | 39.95 |
| Relative Gap | 0 |
| Absolute Gap | 0 |
| Primal Infeasibility | 0 |
| Bound Infeasibility | 0 |
| Integer Infeasibility | 0 |
| Best Bound | 39.95 |
| Nodes | 1 |
| Iterations | 23 |
| Solution Time | 0.03 |

图7.5：SAS输出

##### 7.3.6 数学公式与Python模型

表7.20和表7.21展示了数学公式和相应的Python代码。请注意，在此特定情况下，为使Python代码正常运行，$N$ 参数需要在NODES集合之前定义，而 $dist$ 参数需要在LINKS集合之后定义。完整代码可在支持材料中找到。

表7.20：集合、参数和变量的Python代码
| 数学公式 | Python代码 |
| :--- | :--- |
| $numVehicles$ | m.numVehicles = 3 |
| $cap$ | m.cap = 100 |
| $N$ | m.N = len(pd.unique(input_dist['From'])) |
| $i \in NODES$ | m.nodes = RangeSet(1,m.N) |
| $(i,j) \in LINKS$ | m.links = Set(initialize=[(i,j) for i in m.nodes for j in m.nodes if i != j]) |
| $dist_{i,j}$ | m.dist = Param(m.links) |
| $dem_i$ | m.dem = Param(m.nodes) |
| $Use_{i,j}$ | m.Use = Var(m.links, domain=Binary) |
| $CDem_i$ | m.CDem= Var(m.nodes, bounds=(0,m.cap)) |

表7.21：约束和目标函数的Python代码
| 数学公式 | Python代码 |
| :--- | :--- |
| $\sum_{i \neq j} Use_{i,j} = 1$ for all $j \neq 1$ | `def Enter_Node_Rule(m,j):`<br>`    return (sum(m.Use[i,j] for i in m.nodes if i!=j) == 1)`<br>`m.Enter_Node = Constraint(m.nodes,rule=Enter_Node_Rule)` |
| $\sum_{i \neq j} Use_{i,j} = 1$ for all $i \neq 1$ | `def Leave_Node_Rule(m,i):`<br>`    return (sum(m.Use[i,j] for j in m.nodes if i!=j) == 1)`<br>`m.Leave_Node = Constraint(m.nodes,rule=Leave_Node_Rule)` |
| $\sum_{j \neq 1} Use_{1,j} = numVehicles$ | `def Enter_Depo_Rule(m):`<br>`    return (sum(m.Use[1,j] for j in m.nodes if 1!=j) == 1)`<br>`m.Enter_Depo = Constraint(m.nodes,rule=Enter_Depo_Rule)` |
| $\sum_{j \neq 1} Use_{j,1} = numVehicles$ | `def Leave_Depo_Rule(m):`<br>`    return (sum(m.Use[i,1] for i in m.nodes if i!=1) == 1)`<br>`m.Leave_Depo = Constraint(m.nodes,rule=Leave_Depo_Rule)` |
| $(cap + dem_j) \times (1 - Use_{i,j}) \leq CDem_i - dem_j$ for all $(i,j) \mid j \neq 1$ | `def No_SubTour1_Rule(m,i,j):`<br>`    if j!=1: return (m.CDem[i] + m.dem[j] - m.CDem[j] <=`<br>`        (m.cap + m.dem[j])*(1 - m.Use[i,j]))`<br>`    else: return Constraint.Skip`<br>`m.No_SubTour1 = Constraint(m.links, rule=No_SubTour1_Rule)` |
| $(cap - dem_j) \times (1 - Use_{i,j}) \leq CDem_i - dem_j$ for all $(i,j) \mid j \neq 1$ | `def No_SubTour2_Rule(m,i,j):`<br>`    if j!=1: return (m.CDem[j] - m.dem[j] - m.CDem[i] <=`<br>`        (m.cap - m.dem[j])*(1 - m.Use[i,j]))`<br>`    else: return Constraint.Skip`<br>`m.No_SubTour2 = Constraint(m.links, rule=No_SubTour2_Rule)` |
| $\min TotalCost = \sum_{i,j} dist_{i,j} \times Use_{i,j}$ | `def Min_Cost_Rule(m):`<br>`    return (sum(m.dist[i,j]*m.Use[i,j] for i,j in m.links))`<br>`m.Min_Cost = Objective(rule=Min_Cost_Rule,`<br>`    sense=minimize)` |

##### 7.3.7 Python 输出

图 7.6 展示了 Python 代码生成的输出，包括目标函数的最优值。更详细的示例输出见第 7.3.8 节。

```
Solver Status:

- Status: ok
  Termination condition: optimal
  Statistics:
    Branch and bound:
      Number of bounded subproblems: 1
      Number of created subproblems: 1
  Error rc: 0
  Time: 0.036968231201171875

Optimum Objective Function Value:
39.95
```

图 7.6：Python 输出

##### 7.3.8 输出结果

表 7.22 展示了最优结果的快照。这是构成最优路径的链接集合。

表 7.22：最优结果数据快照

| 从 | 到 |
|---|---|
| 1 | 4 |
| 4 | 1 |
| 1 | 5 |
| 5 | 8 |

#### 7.4 练习题

1.  一个食品银行组织需要将现有的配送仓库分配给三个区域。表 7.23 提供了从每个仓库到每个区域运输食品的每周固定成本。每个区域需要恰好分配一个仓库。仓库到区域的最优分配方案是什么？

表 7.23：问题 1 的数据

| 从/到 | 区域 1 | 区域 2 | 区域 3 |
| :--- | :---: | :---: | :---: |
| NY | 25 | 45 | 55 |
| NJ | 52 | 19 | 30 |
| PA | 29 | 38 | 21 |
| CT | 18 | 54 | 39 |

2.  对于旅行商问题用例，省略子回路消除约束 (7.3)，并研究由此产生的解。

3.  对于旅行商问题用例，用 SAS 中的指示约束替换子回路消除约束 (7.3)，如下所示：
    ```
    con NoSubtours {<i,j> in LINKS: j ne 1}:
        Use[i,j] = 1 implies Order[i] + 1 <= Order[j];
    ```

4.  对于旅行商问题用例，加强子回路消除约束 (7.3)，如下所示：
    $$Order_i - Order_j + N \times Use_{i,j} + (N - 2) \times Use_{j,i} \leq N - 1$$
    比较此更改前后的初始线性规划界。

5.  对于旅行商问题用例，通过执行以下语句调用 SAS 中的网络求解器：
    ```
    set <num,num> TOUR;
    solve with network /
        tsp direction=directed include=(weight=dist) out=(tour=TOUR);
    put TOUR=;
    ```

6.  对于车辆路径问题用例，研究将车辆数量增加和减少 1 的影响。

7.  对于车辆路径问题用例，省略约束 (7.9)，并研究对所得 $CDem$ 值的影响。最优目标值是否改变？

8.  对于车辆路径问题用例，用 SAS 中的指示约束替换约束 (7.8) 和 (7.9)，如下所示：
    ```
    con NoSubtours {<i,j> in LINKS: j ne 1}:
        Use[i,j] = 1 implies CDem[i] + dem[j] = CDem[j];
    ```

9.  对于车辆路径问题用例，通过执行以下语句调用 SAS 中的网络求解器：
    ```
    set DEPOT = {1};
    set <num,num,num,num> VRPLINKS; /* route, order, from, to */
    solve with network /
        vrp=(depot=DEPOT capacity=(cap) demand=dem
             minRoutes=(numVehicles) maxRoutes=(numVehicles))
        direction=directed include=(weight=dist)
        out=(vrplinks=VRPLINKS);
    put VRPLINKS=;
    ```

## 第 8 章

### 多目标优化

优化问题通常涉及多个有时相互竞争的目标。本章首先回顾多目标优化的概念，然后介绍一个基于实际应用的用例，接着是与该用例相关的几个练习题。

#### 8.1 概念回顾

**帕累托前沿**

对于单目标优化问题，比较两个可行解通常很直接：目标值更好的解更优。然而，对于多目标优化问题，情况更为复杂。例如，假设有两个目标。如果解 $A$ 在两个目标上都优于解 $B$，那么解 $A$ 更优，解 $B$ 被称为被解 $A$ *支配*。但如果解 $A$ 在一个目标上优于解 $B$，而在另一个目标上劣于解 $B$，则决策者需要评估权衡以在这两个解之间做出选择。这两个解被称为*非支配解*，所有非支配解的集合称为*帕累托前沿*。

一些求解器，包括 SAS 中的黑盒优化求解器，能自然地处理多个目标，并返回一组近似帕累托前沿的非支配解。然后，决策者可以选择其中一个解，或许基于优化模型未捕捉到的额外考虑。有关 SAS 中黑盒优化求解器的更多信息，请参阅 [SAS23] 中的黑盒优化求解器章节。

**混合目标**

许多优化求解器一次只优化一个目标函数。处理多个目标的常见方法是将它们混合成一个带有非负权重的单一目标，这些权重反映每个目标的相对重要性。具体来说，如果有 $k$ 个目标函数 $f_1, \dots, f_k$ 需要最小化，你会指定非负权重 $\alpha_i$（$i \in \{1, \dots, k\}$），并最小化混合目标函数 $\sum_{i=1}^k \alpha_i f_i$。使用这种方法时，考虑各个目标函数的量级非常重要，特别是当它们以不同单位衡量时，以确保一个目标不会完全掩盖其他目标的效果。

**顺序算法**

实践中最常用的多目标优化算法是*顺序*（也称为*字典序*）方法。它确实需要两个额外的但通常是直观的输入：目标函数的优先级排序以及与每个目标函数相关联的容差。该算法然后按照给定的优先级顺序一次优化一个目标函数，在每次求解后添加一个割平面，不允许先前的目标函数值恶化超过相关容差。

有关多目标优化模型和求解算法的深入信息，请参考 [Ehr05]。

#### 8.2 用例：优化旧金山警察巡逻时间表

1988 年，旧金山警察局 (SFPD) 采用了一种开创性的方法来安排警察巡逻时间表 [TH89]，这为他们赢得了 INFORMS 颁发的 1988 年 Franz Edelman 高级分析、运筹学和管理科学成就奖。

与大多数警察局一样，SFPD 需要为警察巡逻制定每日时间表，同时考虑几个相关指标，如市民安全、运营成本和警官响应时间等。警察局会估算不同地点在一天中不同时间和一周中不同天所需的警官数量。高效的时间表需要通过最小化短缺（警官不足）和过剩（警官过多）来平衡工作量。

##### 8.2.1 问题定义

为了用优化模型来制定这个调度问题，我们将决策变量定义为在一天中每个时间点开始轮班的巡逻警官数量。这是一种广泛使用的方法，比决定每个时间点有多少警官在巡逻能实现更紧凑的公式化。为了生成合理的时间表，我们需要在最小化短缺的同时，不安排超过可用数量的警官。然而，有几种有意义的方法来衡量短缺，每种衡量方式都转化为不同的市民安全关切。总短缺（计算为所有时间窗口中所有未满足需求的总和）衡量整体安全关切，而最大短缺（计算为所有时间窗口中最大的未满足需求）衡量随时间推移的最大安全关切。

##### 8.2.2 数据和设置输入

此应用需要估算每个时间窗口所需的警官数量（数据输入）。
表 8.1 中的数据字典包含了关于该表和变量的更详细信息。

表 8.1：数据字典

| 数据表 | 变量名 | 变量类型 | 变量描述 |
| :--- | :--- | :--- | :--- |
| INPUT_DEMAND | Time | Num | 时间窗口的开始小时（例如，2） |
| INPUT_DEMAND | Demand | Num | 所需巡逻警官数量的估计值（例如，2） |
| INPUT_SETTINGS | Setting_Name | Char | 配置设置的名称（例如，CAPACITY） |
| INPUT_SETTINGS | Setting_Value | Num | 配置设置的值（例如，40） |
| INPUT_SETTINGS | Setting_Desc | Char | 配置设置的描述 |

表 8.2 展示了输入数据的快照。

## 表 8.2：INPUT_DEMAND 数据快照

| 时间 | 需求 |
|---|---|
| 0 | 19 |
| 1 | 7 |
| 2 | 6 |

##### 8.2.3 数学公式

###### 用户定义的设置

表 8.3 展示了在数学模型中被视为常量的用户定义设置。请注意，*容差* 也是使用顺序算法所需输入的一部分。

#### 表 8.3：用户定义的设置

| 设置名称 | 设置描述 |
|---|---|
| *capacity* | 可用巡逻警官的总数 |
| *duration* | 一个工作班次的小时数 |
| *tolerance* | 在优化次要目标时，用于放宽主要目标的量 |

###### 维度

本用例中相关的维度是整体时间集和给定班次中的时间，如表 8.4 所示。

#### 表 8.4：维度

| 维度名称 | 维度描述 |
|---|---|
| $t \in$ TIMES | 时间集（每小时一个） |
| $t \in$ TIMES$_s$ | 班次 $s$ 中的时间集 |

###### 数据参数

表 8.5 展示了从 INPUT_DEMAND 表中读取的输入参数。

#### 表 8.5：数据参数

| 参数名称 | 参数描述 |
|---|---|
| *demand*$_t$ | 时间 $t$ 对巡逻警官的需求 |

## 8.2 用例：优化警察巡逻排班

###### 决策变量

关键的决策变量是在时间 $t$ 开始其班次的警官数量，如表 8.6 所示。其他决策变量依赖于此。

#### 表 8.6：决策变量

| 变量名称 | 变量描述 |
| :--- | :--- |
| $NumStart_t$ | 在时间 $t$ 开始其班次的警官数量 |
| $NumPatrol_t$ | 在时间 $t$ 正在巡逻的警官数量 |
| $Shortage_t$ | 时间 $t$ 未满足的需求 |
| $MaxShortage$ | 所有时间中的最大短缺量 |

###### 约束条件

本用例施加以下约束：

$$\sum_t NumStart_t \leq capacity \quad (8.1)$$
$$NumPatrol_t = \sum_{s:t \in TIMES_s} NumStart_s \quad \text{for all } t \quad (8.2)$$
$$Shortage_t \geq demand_t - NumPatrol_t \quad \text{for all } t \quad (8.3)$$
$$MaxShortage \geq Shortage_t \quad \text{for all } t \quad (8.4)$$

约束 (8.1) 强制使用的警官数量不超过可用数量。约束 (8.2) 根据已经开始其班次的警官数量定义正在巡逻的警官数量。约束 (8.3) 定义了时间 $t$ 的短缺量。约束 (8.4) 根据时间 $t$ 的短缺量定义了最大短缺量。

###### 目标函数

本用例的主要目标是最小化总短缺量：

$$\min TotalShortage = \sum_t Shortage_t$$

本用例的次要目标是最小化最大短缺量：

$$\min MaxShortage = \max_t Shortage_t$$

并受制于一个关于总短缺量的额外（“目标削减”）约束（遵循本章第一节提到的顺序算法）

$$TotalShortage \leq tolerance \times TotalShortage^*$$

其中 $TotalShortage^*$ 是最小总短缺量。

##### 8.2.4 数学公式与 SAS 模型

表 8.7 和 8.8 展示了数学公式和相应的 SAS 代码。表 8.9 展示了顺序算法的 SAS 代码。完整代码可在支持材料中找到。

#### 表 8.7：集合、参数和变量的 SAS 代码

| 数学表示 | SAS 代码 |
| :--- | :--- |
| $capacity$ | num capacity = 40; |
| $duration$ | num duration = 8; |
| $tolerance$ | num tolerance = 1.1; |
| $t \in TIMES$ | set TIMES; |
| $demand_t$ | num demand {TIMES}; |
| $maxTotalShortageBound$ | num maxTotalShortageBound init 0; |
| $NumStart_t$ | var NumStart {TIMES} >= 0 integer; |
| $NumPatrol_t$ | var NumPatrol {TIMES} >= 0 integer; |
| $Shortage_t$ | var Shortage {TIMES} >= 0 integer; |
| $MaxShortage$ | var MaxShortage >= 0 integer; |

## 8.2 用例：优化警察巡逻排班

#### 表 8.8：约束和目标函数的 SAS 代码

| 数学公式 | SAS 代码 |
| :--- | :--- |
| $\sum_t \text{NumStart}_t \le \text{capacity}$ | `con CapacityCon:`<br>`sum {t in TIMES} NumStart[t] <= capacity;` |
| $\text{NumPatrol}_t = \sum_{s \in \text{TIMES}_s} \text{NumStart}_s$<br>for all $t$ | `con NumOfficersPatrollingCon {t in TIMES}:`<br>`NumPatrol[t] =`<br>`sum {s in TIMES_shift[s]} NumStart[s];` |
| $\text{Shortage}_t \ge \text{demand}_t - \text{NumPatrol}_t$<br>for all $t$ | `con ShortageCon {t in TIMES}:`<br>`Shortage[t] >= demand[t] - NumPatrol[t];` |
| $\text{MaxShortage} \ge \text{Shortage}_t$<br>for all $t$ | `con MaxShortageCon {t in TIMES}:`<br>`MaxShortage >= Shortage[t];` |
| $\min \text{TotalShortage} = \sum_t \text{Shortage}_t$ | `impvar TotalShortage = sum {t in TIMES} Shortage[t];`<br>`min MinTotalShortage = TotalShortage;` |
| $\min \text{MaxShortage}$ | `min MinMaxShortage = MaxShortage;` |
| $\text{TotalShortage} \le \text{tolerance} \times \text{maxTotalShortageBound}$ | `con BoundCon:`<br>`TotalShortage <= tolerance * maxTotalShortageBound;` |

#### 表 8.9：顺序优化的 SAS 代码

| 描述 | SAS 代码 |
| :--- | :--- |
| 运行第一次求解 | solve obj MinTotalShortage; |
| 记录最优总短缺量以用于 Bound 约束 | maxTotalShortageBound = TotalShortage; |
| 声明 Bound 约束 | con BoundCon: TotalShortage <= tolerance * maxTotalShortageBound; |
| 运行第二次求解 | solve obj MinMaxShortage; |

##### 8.2.5 SAS 输出

图 8.1 展示了 SAS 代码在第一次求解（最小化总短缺量）后产生的解决方案摘要。总短缺量的最优值为 46，最大短缺量的值为 8。更详细的示例输出在 8.2.8 节中介绍。

图 8.2 展示了 SAS 代码在第二次求解（最小化最大短缺量）后产生的解决方案摘要，同时不允许总短缺量超过前一次求解的最优值经容差调整后的值。此次求解后，最大短缺量的最优值从 8 降至 3，总短缺量的值从 46 增至 50。

### SAS 系统

#### OPTMODEL 过程

| 解决方案摘要 | |
| :--- | :--- |
| **求解器** | MILP |
| **算法** | 分支定界 |
| **目标函数** | MinTotalShortage |
| **解决方案状态** | 最优 |
| **目标值** | 46 |
| **相对间隙** | 0 |
| **绝对间隙** | 0 |
| **原始不可行性** | 0 |
| **边界不可行性** | 0 |
| **整数不可行性** | 0 |
| **最佳边界** | 46 |
| **节点数** | 1 |
| **找到的解数** | 6 |
| **迭代次数** | 39 |
| **预求解时间** | 0.00 |
| **求解时间** | 0.01 |

| MinTotalShortage | MinMaxShortage |
| :--- | :--- |
| 46 | 8 |

图 8.1：SAS 输出

### SAS 系统

#### OPTMODEL 过程

| 解决方案摘要 | |
| :--- | :--- |
| **求解器** | MILP |
| **算法** | 分支定界 |
| **目标函数** | MinMaxShortage |
| **解决方案状态** | 最优 |
| **目标值** | 3 |
| **相对间隙** | 0 |
| **绝对间隙** | 0 |
| **原始不可行性** | 9.769963E-15 |
| **边界不可行性** | 0 |
| **整数不可行性** | 2.975398E-14 |
| **最佳边界** | 3 |
| **节点数** | 1 |
| **找到的解数** | 1 |
| **迭代次数** | 55 |
| **预求解时间** | 0.01 |
| **求解时间** | 0.02 |

| MinTotalShortage | MinMaxShortage |
| :--- | :--- |
| 50 | 3 |

图 8.2：SAS 输出

##### 8.2.6 数学公式与 Python 模型

表 8.10 和 8.11 展示了数学公式和相应的 Python 代码。表 8.12 展示了顺序算法的 Python 代码。完整代码可在支持材料中找到。

#### 表 8.10：集合、参数和变量的 Python 代码

| 数学表示 | Python 代码 |
| :--- | :--- |
| $capacity$ | `m.capacity = Param()` |
| $duration$ | `m.duration = Param()` |
| $tolerance$ | `m.tolerance = Param()` |
| $t \in TIMES$ | `m.times = Set()` |
| $demand_t$ | `m.demand = Param(m.times)` |
| $maxTotalShortageBound$ | `m.maxTotalShortageBound = Param(initialize=0, mutable=True)` |
| $NumStart_t$ | `m.NumStart = Var(m.times, domain=NonNegativeIntegers)` |
| $NumPatrol_t$ | `m.NumPatrol = Var(m.times, domain=NonNegativeIntegers)` |
| $Shortage_t$ | `m.Shortage = Var(m.times, domain=NonNegativeIntegers)` |
| $MaxShortage$ | `m.MaxShortage = Var(domain=NonNegativeIntegers)` |

## 表 8.11：约束与目标函数的 Python 代码

| 数学公式 | Python 代码 |
| :--- | :--- |
| $\sum_i \text{NumStart}_i \le \text{capacity}$ | `def Capacity_Rule(m):` |
| | `    return (sum(m.NumStart[t] for t in m.times) <= m.capacity)` |
| | `m.Capacity = Constraint(rule=Capacity_Rule)` |
| $\text{NumPatrol}_t = \sum_{s \in \text{TIMES}_s} \text{NumStart}_s$ 对所有 $t$ | `def Num_Patrol_Rule(m,t):` |
| | `    return (m.NumPatrol[t] ==` |
| | `        sum(m.NumStart[t1] for t1 in m.times if t-m.duration+1<=t1<=t) +` |
| | `        sum(m.NumStart[t1] for t1 in m.times if t1>=(max(m.times)-m.duration+2+t)))` |
| | `m.Num_Patrol_Rule = Constraint(m.times,rule=Num_Patrol_Rule)` |
| $\text{Shortage}_t \ge \text{demand}_t - \text{NumPatrol}_t$ 对所有 $t$ | `def Define_Shortage_Rule(m,t):` |
| | `    return (m.Shortage[t] >= m.demand[t] - m.NumPatrol[t])` |
| | `m.Define_Shortage = Constraint(m.times,rule=Define_Shortage_Rule)` |
| $\text{MaxShortage} \ge \text{Shortage}_t$ 对所有 $t$ | `def Define_Max_Shortage_Rule(m,t):` |
| | `    return (m.MaxShortage >= m.Shortage[t])` |
| | `m.Define_Max_Shortage = Constraint(m.times,rule=Define_Max_Shortage_Rule)` |
| $\min \text{TotalShortage} = \sum_t \text{Shortage}_t$ | `def Min_Total_Shortage_Rule(m):` |
| | `    return sum(m.Shortage[t] for t in m.times)` |
| | `m.Min_Total_Shortage = Objective(rule=Min_Total_Shortage_Rule, sense=minimize)` |
| $\min \text{MaxShortage}$ | `def Min_Max_Shortage_Rule(m):` |
| | `    return m.MaxShortage` |
| | `m.Min_Max_Shortage = Objective(rule=Min_Max_Shortage_Rule, sense=minimize)` |
| $\text{TotalShortage} \le \text{tolerance} \times \text{maxTotalShortageBound}$ | `def Bound_Rule(m):` |
| | `    return (m.Min_Total_Shortage <= m.tolerance*m.maxTotalShortageBound)` |
| | `m.Bound = Constraint(rule=Bound_Rule)` |

## 8.2 应用案例：优化警察巡逻排班

### 表 8.12：顺序优化的 Python 代码

| 描述 | Python 代码（在构建实例数据后运行） |
| :--- | :--- |
| 停用 Bound 约束和 Min_Max_Shortage 目标 | `m.Bound.deactivate()` |
| | `m.Min_Max_Shortage.deactivate()` |
| 创建实例 | `instance = m.create_instance(InstanceData)` |
| 选择求解器并运行第一次求解 | `solver = SolverFactory("glpk")` |
| | `solution=solver.solve(instance)` |
| 在 Bound 约束中使用最优 TotalShortage 并激活约束 | `maxTotalShortageBound=value(instance.TotalShortage)` |
| | `m.Bound.activate()` |
| 停用 Min_Total_Shortage 并激活 Min_Max_Shortage 目标 | `m.Min_Total_Shortage.deactivate()` |
| | `m.Min_Max_Shortage.activate()` |
| 创建实例 | `instance = m.create_instance(InstanceData)` |
| 选择求解器并运行第二次求解 | `solver = SolverFactory("glpk")` |
| | `solution=solver.solve(instance)` |

##### 8.2.7 Python 输出

图 8.3 显示了在第一次求解（最小化总短缺量）后 Python 代码产生的输出。总短缺量的最优值为 46，最大短缺量的值为 7。更详细的示例输出见第 8.2.8 节。

图 8.4 显示了在第二次求解（最小化最大短缺量）后 Python 代码产生的输出，同时不允许总短缺量超过前一次求解的最优值（经容差调整后）。此次求解后，最大短缺量的最优值从 7 降至 3，总短缺量的值从 46 增至 47。

```
- Status: ok
  Termination condition: optimal
  Statistics:
    Branch and bound:
      Number of bounded subproblems: 1
      Number of created subproblems: 1
  Error rc: 0
  Time: 0.042832136154174805

Optimum Total Shortage Value:
46.0
Max Shortage Value:
7.0
```
图 8.3：Python 输出

```
- Status: ok
  Termination condition: optimal
  Statistics:
    Branch and bound:
      Number of bounded subproblems: 1
      Number of created subproblems: 1
  Error rc: 0
  Time: 0.04799842834472656

Optimum Max Shortage Value:
3.0
Total Shortage Value:
47.0
```
图 8.4：Python 输出

##### 8.2.8 输出结果

表 8.13 显示了每小时应开始轮班的警官最优数量的快照。图 8.5 显示了以最小化总短缺量为主要目标的最优解图。图 8.6 显示了以最小化最大短缺量为次要目标的最优解图。

### 表 8.13：最优结果数据快照

| 时间 | NumStart |
|---|---|
| 15 | 4 |
| 16 | 9 |
| 17 | 0 |

![](img/b2cb81e31e2972c972d02d63930c3376_144_0.png)

### 图 8.5：主要目标的最优解

![](img/b2cb81e31e2972c972d02d63930c3376_144_1.png)

### 图 8.6：次要目标的最优解

#### 8.3 练习题

1.  北卡罗来纳州旅游局负责协调所有吸引旅游业到该州的努力。该机构收到了五份项目提案，例如目的地营销和基础设施改善，并必须尝试在接下来的两周内安排这些项目。假设每个项目持续时间为一周，并且每个项目只能在两周中的一周启动。每个项目的成本取决于项目被安排在哪一周，数据在 MC_P1_project_costs.csv 中提供。此外，ID 为 2 和 5 的项目不能安排在同一周，每个项目只能安排一次，并且并非每个项目都必须被安排。该机构在整个规划期的总预算为 100,000 美元。

    Pro Bono Analytics 的志愿者们提出了一个基于回归的模型，用于估计这些项目对旅游繁荣度（游客数量）以及每位游客支出（美元）的影响。这些信息在 MC_P2_project_master.csv 数据中提供。

    - (a) 找出能使总支出（所有游客花费的总美元数）最大化的项目调度方案。
    - (b) 找出能使游客总数最大化的项目调度方案。
    - (c) 假设该机构的首要任务是最大化总支出。然而，他们也希望在保证总支出在最优值 10% 以内的前提下，将游客数量最大化作为第二优先级。

2.  对于警察巡逻排班用例，使用 MOD 函数重写 NumOfficersPatrollingCon 约束中求和的索引集，如下所示。

    ```
    set TIMES_shift {s in TIMES} =
        setof {t in s..s+duration-1} mod(t,maxTime+1);
    ```

3.  对于警察巡逻排班用例，使用 SAS 中的 LINEARIZE 选项自动线性化 MAX 运算符，如下所示。省略 Shortage 和 MaxShortage 变量，省略 ShortageCon 和 MaxMaxShortageCon 约束，将 Shortage 声明为隐式变量，并声明两个目标：

    ```
    impvar Shortage {t in TIMES} =
        max(demand[t] - NumPatrol[t], 0);
    min MinTotalShortage = sum {t in TIMES} Shortage[t];
    min MinMaxShortage = max {t in TIMES} Shortage[t];
    ```

    然后在每个 solve 语句中使用 LINEARIZE 选项。例如，第一个变为：

    ```
    solve obj MinTotalShortage linearize;
    ```

## 第 9 章

### 练习题解答

#### 9.1 线性规划（第 4 章）

问题 1：在第 1 年和第 2 年各雇佣 10 人，并在第 3 年解雇 20 人。

#### 9.2 混合整数线性规划（第 5 章）

问题 1：选择梁 1 和 3。

问题 2.a：在节目 1/第 2 天安排 3 个时段，节目 2/第 2 天安排 2 个时段，节目 3/第 2 天安排 1 个时段，节目 4/第 2 天安排 3 个时段。

问题 2.b：5000 万。

问题 2.c：250,000 美元。

#### 9.3 非线性优化（第 6 章）

问题 1：最优收入（考虑处置成本）为 518.86 美元。

#### 9.4 网络优化（第 7 章）

问题 1：将 CT 分配给区域 1，NJ 分配给区域 2，PA 分配给区域 3。

#### 9.5 多目标优化（第 8 章）

问题 1.a：在第 2 周安排项目 2，在第 2 周安排项目 3。

问题 1.b：在第 1 周安排项目 1，在第 1 周安排项目 5，在第 2 周安排项目 3，在第 2 周安排项目 4。

问题 1.c：在第 2 周安排项目 2，在第 2 周安排项目 4。

### 参考文献

- [ABCC06] D.L. Applegate, R.E. Bixby, V. Chvátal, and W.J. Cook. *旅行商问题：一项计算研究*. Princeton, NJ: Princeton University Press, 2006.
- [Alb20] Keith Albertson. 学生帮助母亲乳库扩大覆盖范围，节省开支. https://www.iise.org/iemagazine/2020-01/html/case-study/case-study.html, 2020.
- [Ber91] Dimitri P. Bertsekas. *线性网络优化：算法与代码*. MIT Press, 1991.
- [BFG+01] Kenneth P. Botwin, Eric D. Freeman, Robert D. Gruber, et al. 在透视引导下进行尾部硬膜外类固醇注射的医生所受的辐射暴露. *Pain Physician*, 4(4):343–348, 2001.
- [BHH+21] Michael L. Bynum, Gabriel A. Hackebeil, William E. Hart, et al. *Pyomo——Python中的优化建模*. Cham, Switzerland: Springer Science & Business Media, 第三版, 2021.
- [BHRE12] Ruud Brekelmans, Dick den Hertog, Kees Roos, and Carel Eijgenraam. 最低成本下的安全堤坝高度：非齐次情况. *Operations Research*, 60(6):1342–1355, 2012.
- [BSS13] Mokhtar S. Bazaraa, Hanif D. Sherali, and Chitharanjan M. Shetty. *非线性规划：理论与算法*. John Wiley & Sons, 2013.
- [BT97] Dimitris Bertsimas and John N. Tsitsiklis. *线性优化导论*, 第6卷. Belmont, MA: Athena Scientific, 1997.
- [BW05] Dimitris Bertsimas and Robert Weismantel. *整数规划优化*, 第13卷. Dynamic Ideas, 2005.
- [dt12] The GLPK development team. GLPK (GNU线性规划工具包). https://www.gnu.org/software/glpk/, 2012.
- [dt20] The pandas development team. pandas-dev/pandas: Pandas, 2020年2月.
- [dt22a] The IPOPT development team. IPOPT. https://coin-or.github.io/Ipopt/, 2022.
- [dt22b] The Jupyter development team. Jupyter Notebook 6.4.12. https://jupyter.org/, 2022.
- [dt22c] The NumPy development team. NumPy 1.23.3. https://numpy.org/, 2022.
- [dt22d] The pandas development team. Pandas 1.4.3. https://pandas.pydata.org/, 2022.
- [dt22e] The Pyomo development team. Pyomo 6.4.2. http://www.pyomo.org/, 2022.
- [dt22f] The Python development team. Python 3.10.4. https://www.python.org/downloads/release/python-3104/, 2022.
- [EBdHR17] Carel Eijgenraam, Ruud Brekelmans, Dick den Hertog, and Kees Roos. 防洪的最优策略. *Management Science*, 63(5):1644–1656, 2017.
- [Ehr05] Matthias Ehrgott. *多目标优化*, 第491卷. Springer Science & Business Media, 2005.
- [GDJ+23] Emma Gibson, Sarang Deo, Jónas Oddur Jónasson, et al. 通过改进数据共享和每日路线优化重新设计马拉维的样本运输. *Manufacturing & Service Operations Management*, 25(4):1209–1226, 2023.
- [HMvdW+20] Charles R. Harris, K. Jarrod Millman, Stéfan J. van der Walt, et al. 使用NumPy进行数组编程. *Nature*, 585(7825):357–362, 2020年9月.
- [HWW11] William E. Hart, Jean-Paul Watson, and David L. Woodruff. Pyomo：在Python中建模和求解数学规划. *Mathematical Programming Computation*, 3(3):219–260, 2011.
- [Las19] Rob Lasson. 从捐赠者到婴儿. https://www.ise.ncsu.edu/blog/2019/10/23/from-donors-to-babies/, 2019.
- [LD60] Ailsa H. Land and Alison G. Doig. 求解离散规划问题的自动方法. *Econometrica: Journal of the Econometric Society*, 28(3):497–520, 1960.
- [LZ08] Eva K. Lee and Marco Zaiders. 运筹学推动癌症治疗进步. *Interfaces*, 38(1):5–25, 2008.
- [MTZ60] C.E. Miller, A.W. Tucker, and R.A. Zemlin. 旅行商问题的整数规划表述. *Journal of the Association for Computing Machinery*, 7:326–329, 1960.
- [Paz20] Subramanian Pazhani. 返校优化. https://blogs.sas.com/content/operations/2020/10/26/backtoschooloptimization/, 2020.
- [PSG+21] Koen Peters, Sérgio Silva, Rui Goncalves, et al. 营养供应链：优化人道主义食品援助. *INFORMS Journal on Optimization*, 3(2):200–226, 2021.
- [SAS23] SAS Institute Inc. SAS优化：数学优化流程. https://go.documentation.sas.com/doc/en/pgmsascdc/v_042/casmopt/titlepage.htm, 2023.
- [Sum20] Natalia Summerville. 支持安全返校的数学优化. https://www.linkedin.com/pulse/mathematical-optimization-support-safe-back-to-school-summerville, 2020.
- [TH89] Philip E. Taylor and Stephen J. Huxley. 旧金山警察局打破传统：使用基于优化的决策支持系统进行巡逻警官排班. *INFORMS Journal on Applied Analytics*, 19(1):4–24, 1989.
- [WB06] Andreas Wächter and Lorenz T. Biegler. 大规模非线性规划的内点滤波线搜索算法的实现. *Mathematical Programming*, 106(1):25–57, 2006.
- [WM10] Wes McKinney. Python中用于统计计算的数据结构. 收录于 Stéfan van der Walt and Jarrod Millman, 编辑, *第9届Python科学会议论文集*, 第56–61页, 2010.
- [Wol20] Laurence A. Wolsey. *整数规划*. John Wiley & Sons, 2020.
- [ZHZ+22] Masoud Zarepisheh, Linda Hong, Ying Zhou, et al. 癌症放射治疗的自动化和临床最优治疗计划. *INFORMS Journal on Applied Analytics*, 52(1):69–89, 2022.

### 准备好提升您的SAS®和JMP®技能了吗？

![](img/b2cb81e31e2972c972d02d63930c3376_155_0.png)

成为首批了解新书、特别活动和独家折扣信息的人。
[support.sas.com/newbooks](https://support.sas.com/newbooks)

分享您的专业知识。与SAS合著一本书。
[support.sas.com/publish](https://support.sas.com/publish)

通过免费在线学习继续提升您的技能。
[https://www.sas.com/en_us/training/offers/free-training.html](https://www.sas.com/en_us/training/offers/free-training.html)

sas.com/books
获取更多书籍和资源。

![](img/b2cb81e31e2972c972d02d63930c3376_155_1.png)