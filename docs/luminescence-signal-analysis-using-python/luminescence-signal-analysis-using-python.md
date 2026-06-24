# Python 发光信号分析指南







## 前言

发光剂量测定学是一门成熟的科学学科，在科学的各个领域有着广泛的应用。
本书的目标是：

- 总结发光剂量测定学中使用的基本原理、实验方法和模型
- 以系统和统一的方式组织文献中使用的各种模型的命名法
- 提供完整且自成一体的Python代码，研究人员可以立即将其用于自己的实验数据。

本书涵盖了Python在辐射剂量测定学这一通用学科以及发光剂量测定学、发光测年和辐射防护剂量测定学等特定领域的应用。本书将为参与发光剂量测定学的广泛科学受众——物理学家、地质学家、考古学家、固体物理学家以及在研究中使用辐射的科学家——提供一个有用的工具。

本书的特点是包含96个详细的Python代码示例，这些示例完全融入文本中，确保其对研究人员、从业者和学生有用。用户可以立即运行Python代码，并根据自己的实验数据进行修改，以探索各种发光模型。在每一章中，都总结了该主题背后的理论，并给出了文献中的适当参考文献，以便研究人员查阅理论的细节和相关实验。每个Python代码都包含注释，解释代码的结构和各个部分。各章详细讨论了如何提取数学上描述发光信号的各种参数。

在过去的10年里，研究人员开发了一组新的分析方程和技术，用于发光信号的计算机化分析。其中一些新方程基于Lambert W函数，该函数已在其他科学领域使用多年。本书的目标是整合基于Lambert W函数的最新理论研究，并提供在实际应用和各种剂量测定材料中使用它们所需的Python代码。

我建议读者将第1章作为本书其余部分介绍的各种发光信号、模型和分析方程的路线图。此外，读者会在每章开头找到一个示意图，总结了该章中的各种模型和方程。

这是一本边做边学的书，因此我强烈建议读者加载、运行和修改Python代码。根据我的经验，这是学习和吸收为各种主题提出的模型和分析方程的最佳方法之一。

## 使用本书中的Python代码

本书假设读者具备一些Python基础知识，但我相信它对Python新手以及希望了解更多各种发光现象的经验丰富的程序员都有用。书中所有程序的Python代码均可从作者的GitHub仓库下载：

https://github.com/vpagonis/Python-Codes

这些代码是在Anaconda3环境中使用Python 3.8开发的；它们是自包含且可直接运行的，代表了作者编写的新代码。

经验丰富的程序员肯定会发现他们可以改进这里给出的Python代码，当然也可以使代码更紧凑和优雅。然而，我选择提供简单明了的Python代码，这些代码可以很容易地根据读者的目的进行修改，而不是试图创建可能难以理解的紧凑代码。我有意将所需的外部Python包数量保持在最低限度，以便新手可以轻松地理解Python代码。本书中的所有图表都是使用书中的Python代码生成的，这样用户在运行代码时可以立即知道预期结果。书中各种发光模型的额外图形是使用Inkscape绘制的，整本书是使用LyX制作的。

## 本书使用的新命名法

本书中的发光模型分为两大类，基于离域和局域电子跃迁。在离域跃迁模型中，导带和/或价带参与发光过程，而在局域跃迁模型中，发光过程不涉及能带。

本书详细研究了四类主要的离域模型，即一级动力学（FOK）模型、通用单陷阱（GOT）模型、混合动力学阶数（MOK）模型和经验通用动力学阶数（GOK）模型。

除了这四种离域模型外，本书还重点介绍了*局域*激发态隧穿（EST）模型，该模型已用于描述来自各种剂量测定材料的各种发光信号。

对于这五种类型的每一种模型，本书涵盖了多种发光信号：热释光（TL）、光释光（OSL）、红外释光（IRSL），以及常用的实验模式：连续波（CW-OSL或CW-IRSL）、线性调制（LM-OSL或LM-IRSL）、恒定加热速率TL、ITL和时间分辨（TR）。

本书使用的命名法是新的、简单的、一致的和直接的。它基于*各种模型的名称*和*发光信号的名称*的组合。

例如，名称FOK-TL表示一个适用于TL信号的一级动力学模型。同样，MOK-LM表示一个基于混合阶动力学的模型，适用于LM信号，等等。

## 本书的组织结构

本书包含对实验发光数据的分析，以及用于解释实验的现象学模型。

第1章介绍了各种类型的实验发光数据，并讨论了测量发光信号的各种实验技术。此外，本章还对局域和离域模型进行了总体概述，这些模型将在本书后面详细研究。

第2章和第3章是分析来自离域跃迁模型的TL信号的实用指南，而第4章和第5章讨论了如何分析来自四种*局域*跃迁模型的TL信号；这些章节对于长石和其他表现出量子隧穿现象的剂量测定材料非常重要。

第6章和第7章介绍了基于局域和离域跃迁模型的ITL信号分析。随后是第8章和第9章，其中包含基于离域跃迁模型的OSL信号的模型和分析方法。第10章和第11章包含基于局域跃迁模型的IRSL信号的模型和示例。

第12章和第13章描述了基于局域和离域跃迁模型的时间分辨发光信号的分析。最后，第14-15章描述了剂量测定材料的剂量响应这一重要主题，以及如何使用各种模型对其进行数学描述。

## 致谢

我感谢 Zachary Evenson 和 Springer Nature 的技术人员在出版过程中提供的协助。

美国马里兰州威斯敏斯特
2021年12月

Vasilis Pagonis



## 第一章
剂量测量材料发光信号概述

### 1.1 引言

在本导论章节中，我们将概述本书研究的发光信号，并引导读者了解文献中用于分析这些信号的各种模型和解析方程。

第 1.2 节概述了固体中的辐照过程，以及电子陷阱、空穴陷阱和复合中心的产生或湮灭。当固体受到辐照时，辐照过程使原子电离，在导带中产生电子，在价带中产生空穴。导带中的电子被俘获在禁带中的*电子陷阱*中，空穴则被俘获在*空穴陷阱*中（空穴陷阱也可作为发光中心）。辐照后，系统处于激发态，这些激发态在自然界中的寿命差异很大，从微秒到数十亿年不等。当材料在实验室中受到热或光的激发时，被俘获的电子被释放，并可能最终与发光中心的空穴复合，从而导致样品发光。这就是热激发和光激发发光信号的起源，它们被广泛应用于发光剂量测量和发光测年。

实验室中通常使用各种激发方法来释放被俘获的电子，这些方法产生不同类型的发光信号。就发光过程涉及的时间尺度而言，可以区分两大类实验。第一类研究的是热释光（TL）、等温发光（ITL）、光释光（OSL）和红外释光（IRSL）等现象，这些现象发生在秒级的时间尺度上。

第 1.3 节和第 1.4 节分别对 TL 和 ITL 信号进行了总体描述。第 1.5 节和第 1.6 节分别概述了使用可见光和红外光测量的 OSL 和 IRSL 信号。

除了这些发生在秒级时间框架内的发光实验外，我们还将考虑时间分辨（TR）实验，其中使用短光脉冲在时间上分离发光的激发和发射。TR 实验通常涉及比 TL/OSL 短得多的时间尺度，通常在毫秒或微秒量级。本章第 1.7 节概述了 TR 信号。

本章在第 1.8 节继续，简要描述了光吸收（OA）和电子自旋共振（ESR）信号，以及它们在发光剂量测量中的联系和重要性。介绍了发光信号的剂量响应，并概述了用于描述实验剂量响应曲线的各种模型和解析方程。

最后，本章在第 1.9 节结束，总体讨论了研究人员可以从分析剂量测量材料的发光信号中获得哪些类型的信息。

关于本书描述的现象的全面综述，读者可参阅几本关于发光剂量测量及其应用的现有教科书和综述文章（Chen and Pagonis [1], Yukihara and McKeever [2], Pagonis et al. [3], Bøtter-Jensen et al. [4], Chen and McKeever [5]）。关于几种热释光模型及其解析解的近期全面综述，读者可参考 Kitis 等人的综述文章 [6]。关于描述发光现象的 R 代码的近期广泛汇编，读者可参考 Pagonis 的著作 [7]。

### 1.2 固体的辐照：电子陷阱、空穴陷阱和复合中心

电离辐射与天然和人造无机材料的相互作用使得这些材料适合用作辐射探测器。一个重要的辐射探测器家族，称为被动探测器，是基于禁带内存在局域能级。这些能级是由晶格中的缺陷和杂质的存在，以及这些材料在自然界或实验室中的辐照所产生的。

在固体能带模型的框架下，辐照过程在导带中产生电子，在价带中产生空穴。导带中的电子被俘获在*电子陷阱*中，空穴被俘获在*空穴陷阱*中，由禁带内的能级表示。电子陷阱和空穴陷阱也可以作为*发光中心*。

图 1.1a 展示了天然晶体中电子和空穴俘获的示意图。在此示例中，电离辐射与晶格的相互作用同时产生并移动一个电子（显示为黑点）和相应的空穴（显示为较大的红点）。产生的电子和空穴代表自由电荷，它们在晶体中迁移，直到最终被带相反电荷的晶格缺陷俘获，如图 1.1a 所示。电子将被俘获在带正电的电子陷阱中（显示为灰色阴影圆圈），而空穴可以被俘获在带负电的空穴陷阱中（显示为浅绿色圆圈）。

## 晶体中电子的俘获与脱俘获

![天然晶体中电子的俘获与脱俘获。](img/6c9bb36e5edd70ac8a86661c479d11aa_21_0.png)

**图 1.1** 天然晶体中电子的俘获与脱俘获。**a** 电离辐射产生可移动的电子-空穴对，它们可以在晶体中迁移，直到被带相反电荷的晶格缺陷俘获。**b** 晶体的热或光激发释放被俘获的电子，该电子与被俘获的空穴复合，释放一个光子

如前一节所述，辐照后系统处于激发态，这些激发态在自然界中的寿命差异很大，从微秒到数十亿年不等。实验室中的热或光激发释放被俘获的电子和/或空穴，这些电子和空穴最终可能在发光中心复合，导致样品发光。图 1.1b 示意性地展示了这种复合过程。

使材料成为剂量计的特性是材料中被俘获的电子数量与辐照剂量之间的函数关系。

所有实际晶体都不是理想的，因为它们总是包含缺陷，即*缺陷*和*杂质*。这些缺陷导致晶体周期性的局部改变，从而在禁带内产生新的能级，使得电子和空穴能够被俘获成为可能（Chen and Pagonis [1]）。

一个众所周知的缺陷类型是*弗伦克尔缺陷*，它们是通常位于晶格位置的间隙原子、离子或分子，已经从晶体中的原始位置移出，如图 1.2a 中的箭头所示。相应的空位称为*肖特基缺陷*，如图 1.2b 中的方块所示。肖特基缺陷可以通过例如宿主离子扩散到晶体表面而产生。

不幸的是，只有极少数材料的电子陷阱、空穴陷阱和复合中心的性质是已知的。一个性质已知的著名例子是天然晶体中的*色心*（Nassau [8]）。色

## 晶体中的弗伦克尔缺陷与肖特基缺陷

![](img/6c9bb36e5edd70ac8a86661c479d11aa_22_0.png)

**图 1.2 a** 晶体中弗伦克尔缺陷的示意图，由正离子位移产生。**b** 肖特基缺陷的示意图，由一对正负离子位移至晶体表面产生

色心可以是晶体结构中的弗伦克尔缺陷。这些缺陷通常由热激发释放电子或辐照引入。色心分为两类：*电子色心*和*空穴色心*。在这两种情况下，色心只能吸收特定波长的光，而我们在这些晶体中看到的颜色是被吸收波长的互补色。

图 1.3 展示了萤石（CaF$_2$）中色心的一个例子。萤石晶体由交替排列的钙离子（Ca$^{2+}$）和氟离子（F$^-$）组成。每个正钙离子都被负氟离子包围，反之亦然。正负电荷之间的静电吸引力在晶体中形成了强键。纯净的萤石晶体是透明的，但天然萤石因存在色心而呈现多种颜色。

其中一种色心是萤石的紫色 *F心* 或弗伦克尔缺陷。图 1.3a 是 CaF$_2$ 结构的二维表示。F$^-$ 离子离开其通常位置的方式有多种：这可能发生在晶体生长过程中，或者当高能辐射将 F$^-$ 离子从其通常位置位移到晶体中的另一点时。通过在过量 Ca 存在下生长萤石，或通过施加电场从晶体中移除一些 F$^-$ 离子（Nassau [8]），也可以产生此类中心。

由于晶体必须保持电中性，一个电子通常会占据空位，形成*电子色心*，如图 1.3b 所示。这个未配对的电子现在可以存在于激发态，并且在能级之间可能发生新的跃迁，从而导致这些晶体的着色和荧光。

关于更多示例以及石英中发光过程的详细阐述，包括空位、本征缺陷和杂质，我们参考 Preusser 等人 [9] 的详细综述文章。

## F心作为电子色心的形成

![](img/6c9bb36e5edd70ac8a86661c479d11aa_23_0.png)

图 1.3 电子色心示例。**a** 正常萤石 CaF2 晶体结构的二维表示。**b** 一个氟离子被位移，空位被一个电子取代，形成以*电子色心*形式存在的 F心或弗伦克尔缺陷

## 1.3 热释光（TL）实验与模型

当实验室中对样品的激发是热激发时，产生的信号称为*热释光*（TL）。TL 实验中常用的实验加热函数有线性、双曲线和指数加热函数。在 TL 实验中，记录光强度随温度的变化，总信号称为 *TL 发光曲线*。图 1.4a 显示了剂量测量材料 BeO 的 TL 发光曲线示例（Polymeris 等人 [10]）。

在这种情况下，TL 发光曲线很简单，只包含一个峰。该材料的 TL 信号可能可以用一个类似于图 1.5 所示的简单模型来描述。这是文献中广泛研究的最简单模型，由一个陷阱和一个复合中心组成（OTOR）。OTOR 模型在 TL 数据中的应用在本书的多个章节中有详细介绍。

图 1.5 中的箭头表示电子跃迁，其中一些涉及电子和空穴通过导带和/或价带的传输。这种类型的模型称为*非局域跃迁模型*。

来自广泛剂量测量材料的 TL 信号不能用非局域跃迁模型描述，必须使用类似于图 1.6 所示的模型。与 OTOR 模型相比，图 1.6 所示的模型涉及局域能级之间的跃迁，不涉及导带或价带。这种类型的模型用于描述，例如，来自长石、磷灰石和其他剂量测量材料的 TL 信号。

本书详细研究了四类主要的非局域模型，即一级动力学（FOK）模型、通用单陷阱模型（GOT）、混合级动力学模型（MOK）和经验通用级动力学模型（GOK）。这些模型导出的解析方程通常用于分析 TL 信号，总结在图 1.7 中。图 1.7 中的最后一项是激发态隧穿模型（EST），它是一种局域跃迁模型。这些 TL 模型及其相应的解析方程在本书的第 2-5 章中有详细讨论。

本书中使用的解析方程命名法是新的、简单的、一致的和直接的。它基于*各种模型的名称*和*发光信号的名称*的组合，如下所示。

例如，在图 1.7 中，名称 FOK-TL 表示适用于 TL 信号的一级动力学解析方程。类似地，MOK-TL 和 GOK-TL 分别表示基于混合级和通用级动力学的 TL 解析方程。对于图 1.7 中所示的 GOT 模型，我们使用术语 KV-TL（而不是 GOT-TL），因为这些方程是由 Kitis 和 Vlachos [12] 开发的。类似地，对于图 1.7 中所示的 EST 模型，我们使用术语 KP-TL（而不是 EST-TL），因为这些方程是由 Kitis 和 Pagonis [13] 开发的。

TL 模型中的所有微分方程都包含由下式给出的阿伦尼乌斯热激发项 $p(t)$：

$$p(t) = s \exp \left[ \frac{-E}{k_B T(t)} \right]$$

(1.1)

其中 $E$（eV）是陷阱的热激活能，$k_B = 8.617 \times 10^{-5}$ eV/K 是玻尔兹曼常数，$T(t)$（K）是样品随时间变化的温度，$s$（$s^{-1}$）是相应的频率因子。频率因子的典型值为 $s = 10^8 - 10^{12}$ $s^{-1}$，激活能 $E = 0.7 - 2$ eV。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_26_0.png)

图 1.7 用于分析 TL 信号的主要模型及其相应解析方程的示意图。其中四个是*非局域*跃迁模型：一级动力学（FOK）、通用单陷阱（GOT）、混合级动力学（MOK）和经验通用级动力学（GOK）模型。激发态隧穿模型（EST）是一种*局域跃迁*模型

## 1.4 等温发光（ITL）实验与模型

当样品在恒定温度下被激发时，产生的信号称为*等温发光*（ITL）。在 ITL 实验中，记录光强度随时间的变化，总信号称为 *ITL 曲线*。ITL 实验中的激发速率 $p(t)$（单位 $s^{-1}$）为：

$$p(t) = s \exp \left[ \frac{-E}{k_B T_{ISO}} \right]$$

其中 $T_{iso}$ 是 ITL 实验期间的恒定温度。图 1.4b (Polymeris et al. [10]) 展示了剂量测量材料 LiF: Mg,Ti 的 ITL 曲线示例。

ITL 信号也可以用 FOK、GOT、MOK、GOK 和 EST 模型来描述，这与 TL 信号的情况类似。这五种模型导出的解析方程常用于 ITL 信号的分析，它们被总结在图 1.8 中。本书第 6 章和第 7 章将详细讨论这些 ITL 模型及其相应的解析方程。

ITL 所使用的命名法同样基于各种模型名称与发光信号名称的组合。例如，在图 1.8 中，名称 GOK-ITL 表示适用于 ITL 信号的通用级动力学解析方程。对于 GOT 模型，我们再次使用术语 KV-ITL（而非 GOT-ITL），这是基于 Kitis 和 Vlachos [12] 的工作。类似地，对于 EST 模型，我们使用术语 KP-ITL（而非 EST-ITL），这是基于 Kitis 和 Pagonis [13] 的工作。

## 1.5 光释光 (OSL) 实验与模型

当使用可见光对样品进行光学激发时，涉及的是*光释光* (OSL)。在这些 OSL 实验中，通常使用波长为 470 nm 的蓝色 LED。当激发使用可见光且光源光强恒定时，这种受激发光被称为*连续波光释光* (CW-OSL)，其激发速率 $p(t)$（单位为 $s^{-1}$）由下式给出：

$$p(t) = \sigma I$$

其中 $\sigma$ ($cm^2$) 表示 CW-OSL 过程的光学截面，$I$（光子 $cm^{-2}$ $s^{-1}$）表示光子通量。激发速率 $p(t)$ 的单位是 $s^{-1}$。

图 1.4c (Pagonis et al. [11]) 展示了长石样品的 CW-OSL 曲线示例。

当光学激发使用光强随时间线性增加的光源进行时，这种受激发光被称为*线性调制光释光* (LM-OSL)，其激发速率 $p(t)$ ($s^{-1}$) 由下式给出：

$$p(t) = \frac{\sigma I}{P} t$$

其中 $\sigma$、$I$ 的含义与公式 (1.3) 相同，$t$ 是经过的时间，$P$ ($s$) 是总光照时间。图 1.4d (Kitis et al. [6]) 展示了剂量测量材料 $CaF_2:Mn$ 的 LM-OSL 曲线示例。

在 LM-OSL 实验期间，光强被记录为时间的函数，同时线性增加激发强度，从而获得峰形的 LM-OSL 曲线。

OSL 信号也可以用 FOK、GOT、MOK、GOK 和 EST 模型来描述，这与 TL 和 ITL 信号的情况类似。这五种模型导出的解析方程常用于 CW-OSL 信号的分析，它们被总结在图 1.9 中。

在该图中，名称 FOK-CW 和 FOK-LM 分别表示用于 CW-OSL 和 LM-OSL 信号的一级动力学解析方程。类似地，对于 GOT 模型，KV-CW 和 KV-LM 分别表示用于 CW-OSL 和 LM-OSL 信号的解析方程。对于 EST 模型，相应的方程分别称为 KP-CW 和 KP-LM。

本书第 8 章和第 9 章将详细讨论这些 OSL 模型及其相应的解析方程。

图 1.9 用于分析 CW-OSL 和 LM-OSL 信号的主要*离域*和*定域*模型及其相应的解析方程。四种离域模型是一级动力学 (FOK)、通用单陷阱 (GOT)、混合级动力学 (MOK)、经验通用级动力学 (GOK)。定域模型是激发态隧穿模型 (EST)

## 1.6 红外释光 (IRSL) 实验与模型

当使用红外光子对辐照后的样品进行光学激发时，该过程称为*红外释光 (IRSL)*。在这些 IRSL 实验中，通常使用波长为 850 nm 的红外 LED。

图 1.10 示意图展示了本书讨论的*定域*跃迁 EST 模型，以及用于分析 CW-IRSL 和 LM-IRSL 信号的相应解析方程

实验。在这种情况下，公式 (1.3) 和 (1.4) 中的 $\sigma$ (cm$^2$) 表示 IRSL 过程对应的*红外*光学截面。

在 CW-IRSL 实验期间，光强保持恒定，大多数情况下会产生一条单调衰减的曲线。对红外 LED 进行线性调制则会产生 LM-IRSL 信号。

CW-IRSL 和 LM-IRSL 信号的形状通常与 CW-OSL 和 LM-OSL 信号的形状非常相似。然而，这两种信号是用波长非常不同的光获得的（蓝色 LED 为 470 nm，而红外 LED 为 850 nm）。广泛的研究表明，产生这些信号的机制非常不同。对于大多数剂量测量材料的 CW-OSL 和 LM-OSL 信号，其机制被认为涉及导带，因为蓝色 LED 的能量较高，并且可以用类似于图 1.5 所示 OTOR 模型的*离域*模型来描述。

对于 CW-IRSL 和 LM-IRSL 信号，其产生机制被认为涉及位于导带和价带之间的定域能级，如前面图 1.6 所示。本章前面提到的 EST 模型是隧穿定域跃迁模型 (TLT) 的一个例子，它基于量子力学隧穿过程。

图 1.10 是 EST 模型的示意图，该模型导出了常用于分析 CW-IRSL 信号的解析方程。在该图中，名称 KP-CW 和 KP-LM 分别表示用于 CW-IRSL 和 LM-IRSL 信号的 EST 模型解析方程。

图 1.10 中显示的另一个半经验模型/方程是拉伸指数函数，它也可用于分析 CW-IRSL 信号。

本书第 10 章和第 11 章将详细讨论这些 IRSL 模型及其相应的解析方程。

## 1.7 时间分辨 (TR) 发光实验与模型

在时间分辨 (TR) 实验中，光学激发用于在时间上分离激发和发光发射。发光使用短暂的光脉冲（通常来自高亮度 LED）进行激发，并在激发期间（LED 开启时）以及实验的弛豫阶段（LED 关闭时）监测发射。TR 实验装置的详细信息可以在 Chithambo 等人 [14] 的综述文章中找到。

TR 技术在研究各种剂量测量材料的发光机制方面非常有用。光学激发以脉冲模式进行，从而产生*脉冲 OSL* 和*脉冲 IRSL* 信号（POSL 和 PIRSL）。

图 1.11 总结了本书中用于分析 TR 信号的模型和解析方程。TR-OSL 模型基于离域跃迁，术语 FOK-TR 表示用于分析 TR 信号的一级动力学解析方程。相比之下，TR-IRSL 模型基于 EST 模型中的定域跃迁，术语 EST-TR 表示用于分析 TR 信号的 EST 模型解析方程。半经验拉伸指数方程也可用于分析 TR-OSL 和 TR-IRSL 模型的弛豫阶段。本书第 12 章和第 13 章将详细讨论这些 TR 模型及其相应的解析方程。

图 1.12 展示了石英的 TR-OSL 实验数据示例。图 1.13 展示了一个用于描述 TR 信号的模型，该模型包含离域和定域电子跃迁。

图 1.11 示意图展示了本书中用于分析时间分辨发光信号的几种模型及其相应的解析方程

## 1 剂量测量材料发光信号概述

![](img/6c9bb36e5edd70ac8a86661c479d11aa_32_0.png)

图 1.12 沉积石英的 TR-OSL 曲线示例，由 60 μs 脉冲产生。更多详情请参见 Chithambo 等人 [14]

![](img/6c9bb36e5edd70ac8a86661c479d11aa_32_1.png)

图 1.13 一个更复杂的发光模型，用于描述 TR 实验，涉及离域和局域电子跃迁。此处显示的一些跃迁具有离域性质，而其他跃迁则是局域性质的内部跃迁。关于石英中此热猝灭模型的详细描述，请参见 Pagonis 等人 [15]

## 1.8 ESR 和 OA 实验：与发光信号的关联

本节我们将简要讨论光吸收（OA）和电子自旋共振（ESR）实验，并指出它们与 TL 和 OSL 数据的关系。关于这些类型实验与 TL/OSL 数据关联的更完整综述，读者可参考 Trompier 等人 [16] 的 ESR 综述论文，以及 Chen 和 Pagonis [1] 书中广泛的参考文献列表。

ESR 和 OA 实验通常与 TL 和/或 OSL 在同一样品中同时测量。这些额外类型的实验提供了关于潜在发光机制以及俘获中心和发光中心性质的重要信息。

电子自旋（或顺磁）共振（ESR 或 EPR）的吸收技术用于研究由于未配对电子磁矩而表现出顺磁性的材料。ESR 谱通常表示为固定射频的振荡磁场能量的吸收或色散与施加的静态磁场强度的关系图。在 ESR 谱学已应用的多种顺磁性物质中，本背景下感兴趣的是固体（主要是单晶）中的杂质中心。当然，相同的杂质中心可能与 TL 相关，要么作为电荷载流子俘获中心，要么作为复合中心，它们也可能负责光吸收（Chen 和 Pagonis [1]）。由于 ESR 通常能够识别晶体中的杂质，在同时进行的 TL-ESR 测量显示两种现象之间存在直接关系的情况下，ESR 的识别可作为 TL 过程中所涉及杂质身份的直接证明。ESR 信号和 OA 数据通常在某个温度范围内显示下降，此时俘获态变得不稳定。这种不稳定性可能与电荷载流子从顺磁杂质中热释放有关，或者与作为 TL 复合中心的顺磁杂质被填充有关。在这两种情况下，预计 TL 峰将类似于 ESR 信号的负导数，并且也与 OA 的行为非常相似。

TL、OSL、OA 和 ESR 信号的剂量响应曲线通常表现出非线性区域，与超线性和亚线性现象有关。这些在第 14 章和第 15 章中结合涉及 Lambert W 函数的最新理论研究进行了详细讨论。

图 1.14 显示了来自熔融二氧化硅样品的 TL、ESR 和 OA 信号的同时测量及可能的关联（Wieser 等人 [17]）。这种多方面的实验类型对于识别各种发光信号的来源，即剂量测量材料中俘获中心和复合中心的性质，非常有用。

图 1.15 以示意图形式展示了 OTOR 模型，该模型可用于描述剂量测量材料辐照过程中的电子跃迁。

## 1 剂量测量材料发光信号概述

![](img/6c9bb36e5edd70ac8a86661c479d11aa_34_0.png)

**图 1.14** 单个熔融二氧化硅样品中 $E'_1$ 中心浓度（ESR）、TL 和 OA 信号的超线性剂量依赖性。注意两个坐标轴均为对数刻度。更多详情请参见 Pagonis 等人 [18]，原始数据来自 Wieser 等人 [17]

![](img/6c9bb36e5edd70ac8a86661c479d11aa_34_1.png)

**图 1.15** 最简单的 OTOR 模型，显示了*辐照阶段*的各种电子跃迁。辐照在导带和价带中分别产生电子和空穴。导带中的电子随后可以被电子俘获中心俘获，或者与复合中心/空穴俘获中心的空穴复合。价带中的空穴可以被相同的复合中心/空穴俘获中心俘获

![](img/6c9bb36e5edd70ac8a86661c479d11aa_35_0.png)

图 1.16 示意图，展示了本书中用于描述发光信号剂量响应的模型和解析方程。模型包括 OTOR、双俘获中心单复合中心（TTOR）和一般级动力学（GOK）模型。饱和指数加线性（SEL）和双饱和指数（DSE）方程被视为经验公式

图 1.16 是一个示意图，展示了本书中用于描述发光信号剂量响应的各种类型模型。最简单的 OTOR 模型导出两个解析方程：饱和指数（SE）方程和 Pagonis-Kitis-Chen 方程（PKC）。更复杂的双俘获中心单复合中心（TTOR）模型导出 PKC-超线性（PKC-S）方程，该方程描述了剂量测量材料的超线性剂量响应。此外，图 1.16 显示了用于辐照过程的经验 GOK 模型及相应的 GOK 方程。最后，两个常用于分析剂量响应曲线的经验解析方程是双饱和指数（DSE）和饱和指数加线性（SEL）模型。这些模型及相应的解析方程在第 14 章和第 15 章关于发光信号剂量响应的部分进行了详细讨论。

## 1.9 我们能从发光信号中提取什么信息？

本章及本书其余部分讨论的发光信号显然是复杂的。研究人员面临的基本问题是，他们能从实验曲线中提取什么样的信息，以及如何解释这些信号。

通常，研究人员希望提取以下具体信息：

- 每次受激发光效应期间发射光的*强度*，作为时间或温度的函数。
- *剂量响应*，即发射光强度作为辐照剂量的函数。
- 负责光发射的能级的基本*物理参数*。对于热激发过程，这些参数通常是俘获中心的活化能 $E$ 和频率因子 $s$。对于光激发过程，则是相应过程的截面 $\sigma$。
- 关于观察到的发光信号背后的*物理机制*以及所涉及的各种过程的信息。
- 关于信号*起源*的信息，即离域的导带和价带是否参与发光过程，和/或局域能级跃迁是否在发光信号的产生中起作用。

剂量测量材料的发光信号的特点是存在多个组分，源自不同的俘获中心或复合中心。这些信号根据样品的预处理（辐照剂量、先前的光学和热刺激、辐射质量等）而变化，并通过基于耦合微分方程组的现象学模型进行数学描述。

如本章所述，文献中广泛使用的两种模型类型是*离域模型*（基于涉及导带和价带的跃迁）和*局域模型*（通常涉及俘获中心/复合中心的不同局域能级）。关于各种发光模型的全面历史总结，读者可参考例如 Chen 和 Pagonis [1] 的书，以及 McKeever 和 Chen [19] 的综述论文。这些模型的细节及其 Python 实现在后续几章中给出。

*建模*研究的主要目标是：

- 为这些剂量测量信号提供定量描述。
- 开发精确评估表征俘获中心和复合中心参数的方法。
- 寻找解释预处理样品行为的通用模型。
- 帮助研究人员理解潜在的发光产生机制。

## 参考文献

1. R. Chen, V. Pagonis, *Thermally and Optically Stimulated Luminescence: A Simulation Approach* (Wiley, Chichester, 2011)
2. E.G. Yukihara, S.W.S. McKeever, *Optically Stimulated Luminescence* (Wiley, 2011)
3. V. Pagonis, G. Kitis, C. Furetta, *Numerical and Practical Exercises in Thermoluminescence* (Springer Science & Business Media, 2006)
4. L. Bøtter-Jensen, S.W.S. McKeever, A.G. Wintle, *Optically Stimulated Luminescence Dosimetry* (Elsevier Science, 2003)

## 参考文献

-   R. Chen, S.W.S. McKeever, *热释光及相关现象理论* (World Scientific, Singapore, 1997)
-   G. Kitis, G.S. Polymeris, V. Pagonis, 受激发光发射：从现象学模型到主解析方程。Appl. Radiat. Isot. **153**(2019)
-   V. Pagonis, *发光：使用R进行数据分析与建模* (Use R! Springer International Publishing, 2021)
-   K. Nassau, 颜色的物理与化学：颜色的十五种成因，颜色的物理与化学：颜色的十五种成因，作者：Kurt Nassau。技术报告，ISBN 0-471-39106-9, Wiley-VCH (2001)
-   F. Preusser, M. Chithambo, T. Götte, M. Martini, K. Ramseyer, E.J. Sendezera, G. Susino, A.G. Wintle, 石英作为天然发光剂量计。Earth-Sci. Rev. **97**(1), 184–214 (2009)
-   G.S. Polymeris, V. Pagonis, G. Kitis, 剂量测定材料线性及等温加热过程中热释光过程的研究。J. Lumin. **222**(2020)
-   V. Pagonis, G.S. Polymeris, G. Kitis, 关于光学和等温处理对长石发光信号影响的研究。Radiat. Meas. **82**, 93–101 (2015)
-   G. Kitis, N.D. Vlachos, 基于OTOR模型并使用Lambert W函数推导的TL、OSL及其他发光激发模式的通用半解析表达式。Radiat. Meas. **48**, 47–54 (2013)
-   G. Kitis, V. Pagonis, 缺陷随机分布中隧穿复合受激发光发射的解析解。J. Lumin. **137**, 109–115 (2013)
-   M.L. Chithambo, C. Ankjærgaard, V. Pagonis, 石英的时间分辨发光：当代发展与应用概述。Physica B: Condensed Matter. **481**, 8–18 (2016)
-   V. Pagonis, C. Ankjærgaard, A.S. Murray, M. Jain, R. Chen, J. Lawless, S. Greilich, 基于时间分辨光释光对石英中热猝灭机制的建模。J. Lumin. **130**(5), 902–909 (2010)
-   F. Trompier, C. Bassinet, S. Della Monaca, A. Romanyukha, R. Reyes, I. Clairand, 事故剂量测定的物理与生物物理技术概述。Radiat. Protect. Dosim. **144**, 571–574 (2011)
-   A. Wieser, Y. Göksu, D.F. Regulla, A. Waibel, 熔融石英中E1'中心的意外超线性剂量依赖性。Int. J. Radiat. Appl. Instrum. Part D. Nucl. Tracks Radiat. Meas. **18**(1), 175–178 (1991)
-   V. Pagonis, G. Kitis, R. Chen, 重访超线性：使用Lambert W函数对固体缺陷剂量响应的新解析方程。J. Lumin. **227**(2020)
-   S.W.S. McKeever, R. Chen, 发光模型。Radiat. Meas. **27**(5), 625–661 (1997)

## 第2章
来自离域跃迁的热释光：模型

### 2.1 引言

本章概述并数学描述了基于固体中涉及导带/价带的离域跃迁的热释光发光模型。本章提出的模型和方程将在下一章用于拟合来自多种剂量测定材料的实验热释光数据。

第2.2节包含最简单的单陷阱单复合中心模型的数学描述。OTOR模型中的常微分方程组使用两个Python ODE求解器odeint和solve_ivp进行求解。随后在第2.3节，我们对OTOR模型中参数变化对热释光信号影响进行了建模研究。

第2.4–2.6节介绍了第一和第二热释光动力学的数学描述。我们还展示了相应热释光信号剂量响应的模拟。在第2.7节，我们总结了四种非常有用的FOK方程版本，用于拟合实验热释光、等温热释光、连续波光释光和线性调制光释光数据，即FOK-TL、FOK-ITL、FOK-CW和FOK-LM方程。

热释光发光曲线的几何形状因子在第2.8节引入，第2.9–2.11节介绍了从热释光发光曲线确定热动力学参数$E,s$的初始上升法和各种升温速率法。

广泛使用的经验性一般级动力学方程在第2.12节讨论，并介绍了用于确定活化能$E$的Chen方程。第2.13节总结了四种基于一般级动力学分析发光信号的方程，即GOK-TL、GOK-ITL、GOK-CW和GOK-LM方程。

第2.14–2.15节介绍了重要的一般单陷阱方程及其基于Lambert $W$函数的通用解析解，称为KV方程。第2.16节包含四种非常有用的KV方程版本，用于拟合实验数据，即KV-TL、KV-ITL、KV-CW和KV-LM方程。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_39_0.png)

图 2.1 本章讨论的*离域*模型概述。每个模型的解析方程分别总结在表2.1、2.3、2.4和2.5中，对应第一级动力学、经验性一般级动力学、一般单陷阱模型和混合级动力学模型。

本章在第2.17–2.18节继续讨论混合级动力学及其与更复杂的IMTS模型的关系。第2.19节包含四种非常有用的MOK解析方程版本，用于拟合实验数据，即MOK-TL、MOK-ITL、MOK-CW和MOK-LM方程。在最后的第2.20节，我们提供了分析剂量测定材料热释光数据的实验方案建议。

图2.1展示了本章讨论的模型概述。

### 2.2 最简单的热释光模型 (OTOR)

材料在加热时发光的过程可以通过考虑由两个局域能级组成的最简单模型来理解，即一个孤立的电子陷阱和一个复合中心，如图2.2所示。这通常被称为*单陷阱单复合中心模型*。我们现在讨论OTOR模型的微分方程方法。

在OTOR模型中，被俘获的电子可以通过热或光激发释放到导带中。一旦进入导带，电子可以被复合中心俘获，或者可以被重新俘获到电子陷阱中。OTOR模型的这些跃迁如图2.2所示。

让我们用$N$表示晶体中陷阱的总浓度，用$n(t)$表示时间$t$时晶体中被填充陷阱的浓度，用$n_c(t)$表示导带中电子的瞬时浓度，用$m(t)$表示复合中心中被俘获空穴的浓度。时间$t = 0$时被填充陷阱和复合中心的初始浓度分别用$n_0$和$m_0$表示。导带中电子的初始浓度取为$n_c(0) = 0$。

在典型的热释光实验中，样品以恒定的升温速率$\beta = dT/dt$从室温加热到高温，通常在500°C左右。随着样品温度升高，T中的被俘获电子被热释放到导带中，如图2.2中的向上箭头所示。这些导带电子可以以复合系数$A_m$与复合中心中的空穴复合，或者以重新俘获系数$A_n$被重新俘获到电子陷阱中，如图2.2所示。

热激发过程中控制该过程的方程为：

$$\frac{dn}{dt} = A_n(N - n)n_c - n p(t)$$

$$\frac{dn_c}{dt} = n p(t) - A_n(N - n)n_c - A_m m n_c$$

$$I(t) = -\frac{dm}{dt} = A_m m n_c$$

$$\frac{dm}{dt} = \frac{dn}{dt} + \frac{dn_c}{dt}$$

## 2.2 最简单的 TL 模型（OTOR）

电荷中性条件为：

$$m = n + n_c$$

发射光与自由电子在复合中心与空穴的复合有关，发光强度 $I(t)$ 由公式 (2.3) 给出。项 $p(t)$（$s^{-1}$）表示被俘获电子的热激发或光激发速率，在热释光（TL）的情况下，由 $p(t) = s \exp[-E/k_B T(t)]$ 给出。

我们现在展示如何使用 Python 数值求解这个微分方程组。在 Python 中求解初值问题通常分两步进行。在代码 2.1 中，我们定义了一个函数 `deriv(y,t)`，它包含自变量 $t$、因变量 $y$ 以及任何必要的常数参数。该函数将返回每个因变量的一阶导数值，以数组或列表的形式。其次，我们在代码行 `ret=odeint(deriv,y0,t)` 中使用科学 Python（SciPy）的 ODE 求解器函数 `odeint()` 来计算在指定时间范围内的解。参数 `ret` 包含解，而值 $n(t)$、$n_c(t)$ 和 $m(t)$ 通过命令 `n,nc,m=ret.T` 获得，以便可以绘制它们。有关使用 Python ODE 求解器求解 ODE 系统的更详细示例，请参见 Johannsson [2]。

代码 2.1 使用 `odeint()` 求解器求解 OTOR 模型的微分方程组，激活能 $E = 1$ eV，频率因子 $s = 10^{12}$ $s^{-1}$，$A_m = 10^{-8}$ $cm^3$ $s^{-1}$，$A_n = 10^{-8}$ $cm^3$ $s^{-1}$，$n_0 = 10^{10}$ $cm^{-3}$，$m_0 = 10^{10}$ $cm^{-3}$，$N = 10^{10}$ $cm^{-3}$，$n_c(0) = 0$，以及恒定的升温速率 $\beta = 1$ K/s。

时间范围由代码中的行 `t=np.linspace(0,180,180)` 定义，我们寻找的因变量是 $n(t)$、$n_c(t)$ 和 $m(t)$。初始条件包含在参数 `y0=n0,nc0,m0` 中。温度 $T(t)$ 通过升温速率参数 `hr` 和时间数组 `t` 的乘积 `hr*t` 来计算。

图 2.3 显示了在典型 TL 实验过程中，被俘获电子浓度（$n$）、导带电子浓度（$n_c$）和发光强度（$TL$）的变化情况。随着样品温度的升高，图 2.3a 中的被俘获电子浓度 $n(t)$ 减少，而 TL 强度最初增加。然而，随着被俘获电子被热释放到导带中，陷阱逐渐被清空，TL 强度将达到最大值，然后降至零，如图 2.3b 所示。

在图 2.3a 中，浓度 $n_c(T)$ 乘以了 $10^3$ 的因子以便可见，即 $n_c(T)$ 比 $n(T)$ 小几个数量级。根据电荷守恒，浓度 $m(t) = n(t) + n_c(t)$ 在所有时刻都成立。

### 代码 2.1 使用 ODE 求解器 odeint 求解 OTOR 模型

```python
# 使用求解器 odeint 求解 OTOR 模型的 ODE
import numpy as np
from scipy.integrate import odeint
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# 初始条件。
n0, nc0, m0 = 1e10, 0, 1e10
# 初始条件向量
y0 = n0, nc0, m0
# OTOR 的数值参数。
N, An, Am, s, E, hr = 1e10, 1e-8, 1e-8, 1e12, 1, 1
# 以秒为单位的时间点网格
t = np.linspace(0, 180, 180)
kB = 8.617e-5

# OTOR 模型的微分方程。
def deriv(y, t):
    n, nc, m = y
    dndt = - n*s*np.exp(-E/(kB*(273+hr*t)))+ nc*An*(N-n)
    dncdt =  n*s*np.exp(-E/(kB*(273+hr*t)))- nc*An*(N-n)-m*Am*nc
    dmdt = -m*Am*nc
    return dndt, dncdt, dmdt
# 在时间网格 t 上积分 OTOR 方程。
# 调用 `odeint` 生成解。
ret = odeint(deriv, y0, t)
n, nc, m = ret.T
# 绘制数据
plt.subplot(1,2, 1)
plt.plot(hr*t, n, 'b',  linewidth=2, label='n(t)')
plt.plot(hr*t,nc*1000,'r--',linewidth=2,label='nc(t) x10$^{3}$')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Filled traps [cm$^{-3}$]')
plt.ylim(0,1.2e10)
plt.xlim(0,180)
plt.title('(a)')
plt.text(20,.6e10,'OTOR model')
plt.text(20,.5e10,'numerical')
plt.text(20,.4e10,'solution')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.subplot(1,2, 2)
TL= n*s*np.exp(-E/(kB*(273+hr*t)))- nc*An*(N-n)
plt.plot(hr*t,TL,linewidth=2,label='TL=-dn/dt')
plt.ylim(0,2.2e8)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

我们也可以使用替代的 Python ODE 求解器函数 `solve_ivp()`，如代码 2.2 和图 2.4 所示，它也分两步进行。我们定义一个函数 $f(t,y)$，它接受自变量 $t$、因变量 $y$ 以及任何必要的常数参数。该函数将返回每个因变量 $y$ 的一阶导数值，以数组或列表的形式。其次，我们导入并使用科学 Python（SciPy）的 ODE 求解器 `scipy.integrate.solve_ivp` 来计算在指定时间范围内的解 $y$。

在代码 2.2 中，参数 `sol` 包含关于 ODE 解的所有信息。时间 $t$ 包含在参数 `sol.t` 中，而参数 `sol.y[0]`、`sol.y[1]` 等是因变量的解。在我们的示例中，OTOR 模型的解 $n(t)$、$n_c(t)$ 和 $m(t)$ 分别是 $n(t)=sol.y[0]$、$n_c(t)=sol.y[1]$ 和 $m(t)=sol.y[2]$。

**图 2.4** 使用 ODE 求解器函数 `solve_ivp()` 获得的数值解。在这种情况下，求解器的输出在等间隔的时间间隔处计算，由 Python 代码中的参数 `tspan` 确定。

Python 函数 `np.squeeze()` 用于将解转换为可以使用 `plot` 命令绘制的形式。具体来说，`np.squeeze(sol.y)` 用于从数组 `sol.y` 中移除三个单维值 `nvals`、`ncvals`、`mvals`。

温度值通过将时间乘以升温速率参数 `hr` 来计算。如果在调用 `solve_ivp()` 函数时未包含参数 `t_eval=tspan`，则解将在不等间隔的时间间隔处计算。

在代码 2.2 中，代码中的行 `tspan=np.linspace(0,180,30)` 定义了时间范围 `tspan`，我们寻找的因变量是 $n(t)$、$n_c(t)$ 和 $m(t)$。初始条件包含在参数 `yinit = [1e10,0,1e10]` 中，即 $n(0) = 10^{10}$ $cm^{-3}$、$n_c(0) = 0$ 和 $m(0) = 10^{10}$ $cm^{-3}$。

### 代码 2.2 使用 ODE 求解器 solve_ivp 求解 OTOR 模型

```python
# 使用求解器 solve_ivp 求解 OTOR
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# OTOR 的数值参数。
N, An, Am, s, E, hr, kB = 1e10, 1e-8, 1e-8, 1e12, 1, 1, 8.617e-5
# 定义导数函数
def f(t, y):
    dydt=[
        -y[0]*s*np.exp(-E/(kB*(273+hr*t)))+y[1]*An*(N-y[0]),
        y[0]*s*np.exp(-E/(kB*(273+hr*t)))- y[1]*An*(N-y[0])-y[2]*Am*y[1],
        -y[2]*Am*y[1]]
    return dydt
tspan = np.linspace(0, 180,30)
yinit = [1e10,0,1e10]
# 求解微分方程
sol = solve_ivp(lambda t, y: f(t, y), [tspan[0], tspan[-1]],
                yinit, t_eval=tspan)
temps=hr*sol.t.reshape(-1,1)
nvals,ncvals,mvals=np.squeeze(sol.y)
# 绘图
plt.plot(temps,nvals, 'o-',label='n(T)')
plt.ylabel('n(T) and TL')
plt.ylim(0,1.2e10)
plt.title('OTOR model, using ODE solver "solve_ivp"')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.plot(sol.t, 40*Am*ncvals*mvals,'o-',label='TLx40')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

## 2.3 在 OTOR 模型中改变参数

最简单的 OTOR 模型中的电子陷阱由两个动力学参数表征：激活能 $E$（eV）和频率因子 $s$（单位为 $s^{-1}$）。代码 2.3 和图 2.5 显示了在 OTOR 模型中改变参数 $E$、$s$ 对 TL 发光曲线的影响。在此代码中，我们定义了一个函数 `TL(An, E, s)`，其中包含如前一个代码中定义的函数 `def f(t,y)`。这个新函数的输出由四个数组 `temps`、`nvals`、`ncvals`、`mvals` 组成，它们分别代表解 $T(t), n(t), n_c(t), m(t)$ 的数值。函数 `TL(An, E, s)` 使用不同的参数 $E$、$s$ 值调用，并将结果绘制在一起。

图 2.5a 显示，随着能量 $E$ 的增加，TL 峰向更高温度移动，而曲线下的面积保持不变。这在物理上是合理的：随着 $E$ 的增加，需要更高的温度来释放被俘获的电子。

图 2.5b 显示，随着频率因子 $s$ 的增加，TL 发光曲线向更低温度移动。这在物理上也是合理的，因为 $s$ 是电子从陷阱中释放的单位时间概率。在图 2.5a,b 的两种情况下，我们期望

## 2.3 在OTOR模型中改变参数

![](img/6c9bb36e5edd70ac8a86661c479d11aa_46_0.png)

该面积与释放的电子总数成正比，这等于模型中的初始浓度 $n_0$。这就是为什么在两种情况下面积保持不变的原因。

代码 2.3 中的热释光强度使用公式 (2.3) 计算。

## 代码 2.3 在OTOR模型中改变参数 E,s

```python
# 在OTOR模型中改变参数 E,s
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# OTOR的数值参数。
N, Am, hr, kB= 1e10, 1e-8, 1, 8.617e-5
yinit = [1e10,0,1e10]
def TL(An,E,s):
    def f(t, y):
        dydt =[-y[0]*s*np.exp(-E/(kB*(273+hr*t)))+y[1]*An*\
        (N-y[0]), y[0]*s*np.exp(-E/(kB*(273+hr*t)))- y[1]*\
        An*(N-y[0])-y[2]*Am*y[1], -y[2]*Am*y[1]]
        return dydt
    sol = solve_ivp(lambda t, y: f(t, y), [20,220],yinit)
    nvals,ncvals,mvals=np.squeeze(sol.y)
    temps=hr*np.squeeze(sol.t)
    return temps, nvals,ncvals,mvals
plt.subplot(1,2,1)
labels=['E=1.0 eV','E=1.05 eV','E=1.1 eV']
lins=['solid','dashed','dotted']
E=[1.,1.05,1.1]
for j in range (0,3,1):
    temps, nvals, ncvals, mvals=TL(1e-10,E[j],1e12)
    plt.plot(temps, Am*ncvals*mvals,
    linestyle=lins[j], linewidth=3,label=labels[j])
plt.ylim(0,4.2e8)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.title(r'(a)')
plt.subplot(1,2,2)
s=[1e11,1e12,5e12]
labels=[r's=10$^{11}$ s$^{-1}$',r's=10$^{12}$ s$^{-1}$',
r's=5x10$^{12}$ s$^{-1}$']
for j in range (0,3,1):
    temps, nvals, ncvals, mvals=TL(1e-10,1,s[j])
    plt.plot(temps, Am*ncvals*mvals,
    linestyle=lins[j],linewidth=3, label=labels[j])
plt.ylim(0,5.2e8)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.title(r'(b)')
plt.tight_layout()
plt.show()
```

虽然参数 $E$ 和 $s$ 表征了电子陷阱，但复合过程可以用无量纲的再俘获比 $R = A_n/A_m$ 来表征。代码 2.4 和图 2.6 显示了 $R = 10^{-3}$、1、3 这三个不同值下的热释光辉光曲线。在此代码中，我们定义了与之前代码中相同的函数 TL(An, E, s)，并使用不同的参数 $A_n$ 值（因此得到不同的比值 $R = A_n/A_m$）调用该函数，然后将结果绘制在一起。

对于较小的再俘获比 $R = 10^{-3} \ll 1$，我们看到热释光辉光曲线呈不对称形状，然而随着 $R$ 值增加到 $R = 1$，热释光辉光曲线逐渐变得更加对称。我们将在接下来的几节中更详细地讨论热释光辉光曲线的形状。具体来说，我们将看到小 $R$ 值对应的不对称形状对应于*一级动力学*，而 $R = 1$ 时几乎对称的形状对应于*二级动力学*。

## 2.3 在OTOR模型中改变参数

![](img/6c9bb36e5edd70ac8a86661c479d11aa_48_0.png)

图 2.6 在OTOR模型中改变再俘获比 $R = A_n/A_m$ 对热释光辉光曲线的影响。对于 $R \ll 1$ 的低值，不对称形状对应于一级动力学，而对于 $R \sim 1$ 的值，几乎对称的形状是二级动力学的特征

## 代码 2.4 在OTOR模型中改变再俘获比 R

```python
# 在OTOR模型中改变参数 R
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# OTOR的数值参数。
N, Am, hr, kB= 1e10, 1e-8, 1, 8.617e-5
yinit = [1e10,0,1e10]
def TL(An,E,s):
    def f(t, y):
        dydt =[-y[0]*s*np.exp(-E/(kB*(273+hr*t)))+y[1]*An*\
        (N-y[0]), y[0]*s*np.exp(-E/(kB*(273+hr*t)))- y[1]*\
        An*(N-y[0])-y[2]*Am*y[1], -y[2]*Am*y[1]]
        return dydt
    sol = solve_ivp(lambda t, y: f(t, y), [50,200],yinit)
    nvals,ncvals,mvals=np.squeeze(sol.y)
    temps=hr*np.squeeze(sol.t)
    return temps, nvals,ncvals,mvals
#######
temps, nvals, ncvals, mvals=TL(1e-11,1,1e12)
plt.plot(temps, Am*ncvals*mvals, '-', linewidth=3,
        label='R=0.001')
temps, nvals, ncvals, mvals=TL(1e-8,1,1e12)
plt.plot(temps, Am*ncvals*mvals, '--', linewidth=3,
        label='R=1')
temps, nvals, ncvals, mvals=TL(3e-8,1,1e12)
plt.plot(temps, Am*ncvals*mvals, '-.', linewidth=3,
        label='R=3')
plt.ylim(0,4e8)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.title(r'OTOR model, varying the retrapping ratio R')
plt.text(170,2.5e8,r'R=A$_{n}$/A$_{m}$')
plt.tight_layout()
plt.show()
```

在接下来的几节中，我们将讨论发光过程中的一级、二级和一般级动力学。我们从最常见的实验情况开始，即热释光辉光曲线具有一级动力学的不对称形状，如图 2.6 中 $R = 10^{-3}$ 的实线曲线所示。

## 2.4 一级动力学的FOK-TL方程

在发光实验的光学或热激发过程中，我们关注的是剂量陷阱中俘获电子浓度的变化率（$dn/dt$）。在大多数发光剂量材料中，发光信号强度 $I(t)$ 遵循以下微分方程：

$$I(t) = -\frac{dn}{dt} = n p(t) \qquad (2.6)$$

其中 $p(t)$（$s^{-1}$）是热或光激发的速率。这个方程表达了发光过程中著名的*一级动力学*。例如，在热释光的情况下，这个方程变成了由 Randall 和 Wilkins (R-W) [3] 首先研究的著名一级动力学微分方程：

## 2.4 一级动力学的FOK-TL方程

33

> **一级热释光动力学的R-W微分方程**
$$I_{TL} = -\frac{dn}{dt} = n s e^{-\frac{E}{kT}}$$ (2.7)

假设恒定的加热速率 $\beta = dT/dt$，公式 (2.7) 的解为：

> **一级热释光动力学中R-W对 $n(t)$ 的解**
$$n(t) = n_0 \exp\left[-\frac{s}{\beta} \int_{T_0}^T e^{-\frac{E}{kT'}} dT'\right]$$ (2.8)

通过对这个方程求导 $I_{TL} = -dn/dt$，我们得到由 Randall 和 Wilkins [3] 引入的一级热释光动力学的著名R-W方程：

> **一级热释光动力学中R-W对热释光强度的解**
$$I_{TL} = n_0 s \exp\left[-\frac{E}{kT}\right] \exp\left[-\frac{s}{\beta} \int_{T_0}^T e^{-\frac{E}{kT'}} dT'\right]$$ (2.9)

其中 $n_0$ 是 $t = 0$ 时俘获电子浓度的初始值，$T_0$ 是初始温度，$T'$ 是代表温度的虚拟积分变量。公式 (2.9) 中热释光强度 $I_{TL}$ 的单位是 $\text{cm}^{-3} \text{s}^{-1}$。

热释光强度公式 (2.9) 是两个表达式的乘积：指数函数 $\exp(-E/kT)$ 随着样品温度 $T$ 的升高而增加，以及函数 $\exp\left[-\frac{s}{\beta} \int_{T_0}^T e^{-\frac{E}{kT'}} dT'\right]$ 随着 $T$ 的增加而减小到零。这两个表达式相乘的结果就是峰形的热释光辉光曲线。

公式 (2.9) 是解析的，但它包含积分 $\int_{T_0}^T e^{-\frac{E}{kT'}} dT'$，该积分必须通过数值计算，通常被称为*热释光指数积分*。对于实际工作，最好使用该积分的近似值，文献中已经使用了几种不同的近似方法。在大多数热释光实验中，加热过程从室温开始，因此热释光积分可以近似为：

> $$\int_{T_0}^T e^{-\frac{E}{kT'}} dT' \simeq \int_0^T e^{-\frac{E}{kT'}} dT'$$ (2.10)

通过保留级数展开的前两项，我们得到以下*指数热释光积分*的近似解析方程（Chen 和 Pagonis [4]）：

> **热释光积分的近似**

$$ \int_{T_0}^T e^{-\frac{E}{kT'}} dT' \simeq \frac{kT^2}{E} \exp\left[-\frac{E}{kT}\right] \left(1 - \frac{2kT}{E}\right) \quad (2.11) $$

结合公式 (2.8)、(2.9) 和 (2.11)，我们得到以下非常有用的简单解析表达式，用于一级动力学：

> **一级热释光动力学的FOK-TL方程**

$$ n(T) = n_0 \exp\left\{-\frac{skT^2}{\beta E} \exp\left[-\frac{E}{kT}\right] \left(1 - \frac{2kT}{E}\right)\right\} \quad (2.12) $$

$$ I_{TL} = n_0 s \exp\left[-\frac{E}{kT}\right] \exp\left\{-\frac{skT^2}{\beta E} \exp\left[-\frac{E}{kT}\right] \left(1 - \frac{2kT}{E}\right)\right\} \quad (2.13) $$

我们将解析方程 (2.13) 称为*FOK-TL方程*，并在本书的多个代码中使用它，每当我们需要计算一级动力学的热释光峰时。

代码 2.5 求解了一级动力学的R-W微分方程，激活能 $E = 1$ eV，频率因子 $s = 10^{12}$ s$^{-1}$，$n_0 = N = 10^{10}$ cm$^{-3}$，以及恒定的加热速率 $\beta = 1$ K/s。从图 2.7 可以看出，一级热释光峰不是对称的。在此代码中，我们使用两个函数 `nfirst(n0, tmps)` 和 `TLfirst(n0, tmps)` 分别计算 $n(T)$ 和 $I(T)$ 的解析方程。R-W微分方程的数值解是使用求解器 `odeint()` 获得的。

图 2.7 还显示了解析方程 (2.12) 和 (2.13) 的实线图。解析方程和数值积分的结果完全相同。我们得出结论，近似解析方程 (2.12) 和 (2.13) 非常精确地表示了一级热释光辉光曲线。

发光过程中一级动力学的物理起源也可以通过考虑上一节讨论的OTOR模型来解释。OTOR模型在某些物理条件下会导致一级动力学，这些条件在第 2.14 节中讨论。

## 2.4 一级动力学的FOK-TL方程

![](img/6c9bb36e5edd70ac8a86661c479d11aa_52_0.png)

### 代码 2.5 一级动力学的TL常微分方程

```python
# Numerically solve the ODE for R-W: first order kinetics
import numpy as np
from scipy.integrate import odeint
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# Function for analytical solution
def nfirst(n0,tmps):
    return n0*np.exp(-s*kB*((273+tmps)**2.0)/(hr*E)*
    np.exp(-E/(kB*(273+tmps)))*(1-2*kB*(273+tmps)/E))
def TLfirst(n0,tmps):
    return n0*s*np.exp(-E/(kB*(273+tmps)))*
    np.exp(-s*kB*((273+tmps)**2.0)/(hr*E)*
    np.exp(-E/(kB*(273+tmps)))*(1-2*kB*(273+tmps)/E))
# Numerical parameters for R-W model.
kB,       N,       s,       E , n0 ,   hr=
8.617e-5, 1e10,    1e12,    1 , 1e10, 1
# A grid of time points and temperatures
t = np.linspace(0, 180, 60)
temps=hr*t
# The R-W model differential equation.
def deriv(y, t):
    n = y
    dndt = - n*s*np.exp(-E/(kB*(273+hr*t)))
    return dndt
y0 = n0
ret = odeint(deriv, y0, t)
n= ret.flatten()
# Plot the data
plt.subplot(1,2, 1)
plt.plot(temps, n, 'o', label='Numerical')
plt.plot(temps,[nfirst(n0,x) for x in temps],'-',
label='Analytical')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Filled traps [cm$^{-3}$]')
plt.ylim(0,1.2e10)
plt.xlim(0,180)
plt.title('(a)')
plt.text(20,.6e10,'R-W model')
plt.text(20,.5e10,'numerical')
plt.text(20,.4e10,'solution n(t)')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.subplot(1,2, 2)
TL= n*s*np.exp(-E/(kB*(273+hr*t)))
plt.plot(temps,TL,'o',label='Numerical')
plt.plot(temps,[TLfirst(n0,x) for x in temps],'-',
label='Analytical')
plt.ylim(0,4e8)
plt.text(50,1.5,'TL')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

必须牢记，绝大多数热释光剂量学材料都表现出一级动力学过程，而非一级动力学行为的报道则非常少。自然界中一级动力学如此普遍的现象，已由Pagonis和Kitis [5]通过模拟存在许多竞争者时的热释光发光曲线进行了解释。这些作者表明，一级动力学的物理起源在于剂量学材料中存在竞争者。这些作者的模拟显示，随着竞争者数量的增加，发光过程的动力学阶数 $b$ 趋向于一级动力学值 $b = 1$。

## 2.5 遵循一级动力学的热释光峰剂量响应的模拟

在某些物理假设下，辐照过程结束时被填充陷阱的浓度 ($n_0$) 与样品所接受的辐射剂量 $D$ 成正比。当样品在辐照结束后被加热时，观察到的热释光强度也可能与 $n_0$ 成正比（同样是在某些物理假设下）。

然后，我们可以通过绘制具有不同初始浓度 $n_0$ 的热释光发光峰（同时保持模型中所有其他参数固定）来模拟剂量学陷阱的剂量响应。

代码 2.6 展示了被填充陷阱的初始浓度 ($n_0$) 对遵循一级动力学的热释光峰的影响。函数 `TLfirst(n0, tmps)` 被调用三次，以绘制具有不同初始浓度 $n_0$ 值的热释光发光曲线。图 2.8 中一级热释光峰的高度与 $n_0$ 成正比，并且在某些物理条件下，该高度也与加热过程前样品所接受的辐照剂量 $D$ 成正比。

图 2.8 中看到的一级峰的另一个重要特征是，对应于热释光峰最大值的温度对于不同的 $n_0$ 值不会改变。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_54_0.png)

图 2.8 具有三种不同初始电子陷阱浓度 $n_0 = 1, 2, 3 \times 10^{10} \text{ cm}^{-3}$ 的一级热释光发光峰的模拟。随着 $n_0$ 的变化，热释光最大强度的位置没有显著移动，峰高和曲线下总面积与 $n_0$ 成正比。

### 代码 2.6 具有可变初始陷阱浓度的一级热释光峰

```python
# Simulate first-order glow peaks with various
# initial electron trap concentrations (n0).
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
kB, E, s, beta = 
8.617e-5, 1, 1e12, 1
def TLfirst(n0,tmps):
    return n0*s*np.exp(-E/(kB*(273+tmps)))*
    np.exp(-s*kB*((273+tmps)**2.0)/(beta*E)*
    np.exp(-E/(kB*(273+tmps))))*(1-2*kB*(273+tmps)/E))
tims= range(50,int(170/beta)-1,1)
temps=[beta*tim for tim in tims]
plt.plot(temps,[TLfirst(1e10,x) for x in temps],'+-',c='r',
label=r'n$_{0}$=1e10 cm$^{-3}$')
plt.plot(temps,[TLfirst(2e10,x) for x in temps],'o-',c='g',
label=r'n$_{0}$=2e10 cm$^{-3}$')
plt.plot(temps,[TLfirst(3e10,x) for x in temps],'^-',c='b',
label=r'n$_{0}$=3e10 cm$^{-3}$')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.title('Variable Initial occupancy n0')
plt.text(60,8e8,'First order')
plt.text(60,7.2e8,'Kinetics')
plt.ylabel(r'TL [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.show()
```

图 2.9 显示了剂量学材料 MgB₄O₇:Dy,Na 或 MBO (Pagonis et al. [6]) 的实验热释光发光曲线示例，该曲线展示了这种行为类型。该数据表明，随着辐照剂量的增加，热释光峰的高度与辐照剂量 (1, 3, 4, 6) Gy 成比例增加。同时，热释光峰的形状保持不变。这在图 2.9b 中显示，其中热释光峰通过除以其最大值进行了归一化，因此它们的最大高度相同。这种随辐照剂量变化的行为类型，即热释光峰的形状和最大高度对应的温度保持不变，是大多数剂量学材料的典型特征。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_56_0.png)

图 2.9 **a** 样品 MBO 在不同β剂量下的一系列热释光发光曲线示例。**b** (a) 中的数据已归一化到最大热释光高度。随着剂量的增加，(a) 中热释光发光曲线的形状保持不变，而热释光信号的高度与辐照剂量成正比。更多细节请参见 Pagonis et al. [6]。

## 2.6 发光过程中的二级动力学

如前所述，大多数发光剂量学材料表现出一级动力学。然而，文献中也有一些材料遵循*二级动力学*的报道。正如我们将在第 2.14 节中看到的，OTOR 模型在某些物理假设下会导致二级动力学。以下微分方程描述了发光过程中的二级动力学：

$$I(t) = -\frac{dn}{dt} = \frac{n^2}{N} p(t) \qquad (2.14)$$

在热释光的情况下，该方程变为：

> **二级动力学热释光的微分方程**

$$I_{TL}(t) = -\frac{dn}{dt} = \frac{n^2}{N} s e^{-\frac{E}{kT}} \qquad (2.15)$$

再次假设恒定的加热速率，方程 (2.15) 的解是 Garlick 和 Gibson [7] 著名的二级动力学方程：

> **二级热释光动力学的 Garlick-Gibson 方程**

$$I_{TL} = \frac{n_0^2 s}{N} e^{-\frac{E}{kT}} \left[ 1 + \frac{n_0 s}{\beta N} \int_{T_0}^T e^{-\frac{E}{kT'}} dT' \right]^{-2}$$

(2.16)

其中所有变量与一级动力学方程中的含义相同。如前所述，方程 (2.16) 中热释光强度 $I_{TL}$ 的单位是 cm$^{-3}$ s$^{-1}$。

与一级动力学的情况类似，我们可以使用方程 (2.11) 近似热释光指数积分，得到以下解析方程：

> **二级热释光动力学的解析解**

$$I_{TL}(T) = \frac{n_0^2 s}{N} e^{-\frac{E}{kT}} \left[ 1 + \frac{n_0 s}{\beta N} \frac{k T^2}{E} \exp \left[ -\frac{E}{kT} \right] \left( 1 - \frac{2kT}{E} \right) \right]^{-2}$$

(2.17)

代码 2.7 展示了改变被填充陷阱的初始浓度 $n_0$ 对遵循二级动力学的热释光峰的影响。函数 `TLsec(n0, tmps)` 被调用三次，使用方程 (2.17) 绘制具有不同初始浓度 $n_0$ 值的热释光发光曲线。二级热释光峰的*面积*与 $n_0$ 成正比，并且（在某些物理条件下）该面积也与加热过程前样品所接受的辐照剂量 $D$ 成正比。

如图 2.10 所示，二级热释光峰的一个重要特征是，对应于热释光峰最大值的温度对于不同的 $n_0$ 值会发生变化。这种行为类型在剂量学材料中非常罕见；在大多数天然和合成发光材料中，热释光最大值对应的温度保持不变，热释光发光曲线的形状也保持不变（详见 Pagonis 和 Kitis [5] 的讨论，以及 Sunta et al. [8, 9] 的论文）。

## 2.6 发光过程中的二级动力学

![](img/6c9bb36e5edd70ac8a86661c479d11aa_58_0.png)

图 2.10 三种不同初始电子陷阱浓度 $n_0/N = 0.2, 0.4, 0.6$ 下的二级热释光峰模拟。随着剂量增加，热释光曲线的形状并非保持不变，最大热释光强度的位置向低温方向移动。然而，峰下的面积仍与 $n_0$ 成正比。

## 代码 2.7 初始陷阱浓度可变的二级热释光峰

```python
# Simulate second-order glow peaks with various
# initial electron trap concentrations (n0).
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
kB, E, s, beta, N = 8.617e-5, 1, 1e12, 1, 1e10

def TLsec(n0, tmps):
    expint = kB * ((273 + tmps) ** 2.0) / E * \
        np.exp(-E / (kB * (273 + tmps))) * (1 - 2 * kB * (273 + tmps) / E)
    return (n0 ** 2.0) * (s / N) * np.exp(-E / (kB * (273 + tmps))) * \
        ((1 + (n0 * s / (beta * N)) * expint) ** (-2.00))

tims = range(50, int(220 / beta) - 1, 1)
temps = [beta * tim for tim in tims]
plt.plot(temps, [TLsec(2e9, x) for x in temps], '+-',
         c='r', label=r'n$_{0}$/N=0.2')
plt.plot(temps, [TLsec(4e9, x) for x in temps], 'o-',
         c='g', label=r'n$_{0}$/N=0.4')
plt.plot(temps, [TLsec(6e9, x) for x in temps], '^-',
         c='b', label=r'n$_{0}$/N=0.6')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.title('Variable Initial occupancy n0')
plt.text(50, 1e8, 'Second order')
plt.text(50, .9e8, 'Kinetics')
plt.ylabel(r'TL [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.show()
```

接下来，我们概述一级动力学（FOK）过程的重要解析方程。

## 2.7 FOK-TL、FOK-ITL、FOK-CW 和 FOK-LM 方程

我们现在总结用于分析一级动力学过程（FOK）的热释光（TL）、等温衰减（ITL）、连续波光释光（CW-OSL）和线性调制光释光（LM-OSL）信号的解析方程。FOK 过程的微分方程一般形式为：

> **发光信号的通用 FOK 微分方程**

$$I = -\frac{dn}{dt} = n \ p(t) \qquad (2.18)$$

其中 $p(t)$ ($s^{-1}$) 是每种发光信号的相应激发速率。对于热释光信号，激发速率为 $s \exp[-E/ (k_B T)]$，在第 2.4 节中，我们推导了恒定升温速率 $\beta$ 下的 FOK-TL 方程：

> **用于分析热释光信号的 FOK-TL 方程**

$$I_{TL} = n_0 s \exp\left[-\frac{E}{k T}\right] \exp\left\{-\frac{s k T^2}{\beta E} \exp\left[-\frac{E}{k T}\right] \left(1 - \frac{2kT}{E}\right)\right\} \qquad (2.19)$$

对于等温衰减信号，激发速率 $p(t) = s \exp[-E/ (kT_{ISO})]$，其中 $T_{ISO}$ 是等温衰减实验期间的恒定温度。方程 (2.18) 对于等温衰减实验的解是一个简单的衰减指数，我们得到 *FOK-ITL 方程*：

> **用于分析等温衰减信号的 FOK-ITL 方程**

$$I(T) = n_0 s e^{-E/kT_{ISO}} \exp \left\{ -s e^{-E/kT_{ISO}} t \right\} \qquad (2.20)$$

对于连续波光释光或连续波红外释光信号，激发速率 $p(t) = \sigma I = \lambda$，其中 $\sigma$ (cm$^2$) 表示光释光过程的光学截面，$I$ (photons cm$^{-2}$ s$^{-1}$) 表示光子通量。方程 (2.18) 对于连续波光释光实验的解同样是一个简单的衰减指数，我们得到 *FOK-CW 方程*：

> **用于分析连续波光释光信号的 FOK-CW 方程**

$$I(t) = n_0 \sigma I \exp \{-\sigma I t\} \qquad (2.21)$$

对于线性调制光释光或线性调制红外释光信号，激发速率 $p(t) = \sigma I t / P = \lambda t / P$，其中 $P$ 是总激发时间，我们得到 *FOK-LM 方程*：

> **用于分析线性调制光释光信号的 FOK-LM 方程**

$$I(T) = n_0 \frac{\sigma I}{P} t \exp \left\{ -\frac{\sigma I}{2P} t^2 \right\} \qquad (2.22)$$

表 2.1 总结了本节中用于分析发光信号的 FOK 方程，这些方程是在一级动力学模型内建立的。

**表 2.1** 用于分析热释光、等温衰减、连续波光释光和线性调制光释光信号的一级动力学 FOK 方程表

| 信号类型 | 方程 | 激发速率 $p(t)$ (s$^{-1}$) | 参数 |
| :--- | :--- | :--- | :--- |
| 热释光 | **FOK-TL** 方程 (2.19) | $s \exp \{-E / (kT)\}$ | $n_0$ |
| 等温衰减 | **FOK-ITL** 方程 (2.20) | $s \exp \{-E / (kT_{ISO})\}$ | $n_0$ |
| 连续波光释光 | **FOK-CW** 方程 (2.21) | $\sigma I = \lambda$ | $n_0$ |
| 线性调制光释光 | **FOK-LM** 方程 (2.22) | $\sigma I t / P = \lambda t / P$ | $n_0$ |

## 2.8 几何形状因子

表征热释光峰形状的一个有用方法是使用几何形状因子 $\mu_g$，如图 2.11 所示。如果我们用 $T_m$ 表示最大温度，用 $T_1$ 和 $T_2$ 分别表示低半高温度和高半高温度，则低温半宽定义为 $\tau = T_m - T_1$，高温半宽定义为 $\delta = T_2 - T_m$，半高全宽定义为 $\omega = T_2 - T_1$，那么几何形状因子定义为：

> **热释光曲线的几何形状因子**

$$\mu_g = \delta / \omega \qquad (2.23)$$

这些宽度如图 2.11 所示。一级峰相当不对称，$\mu_g \approx 0.42$，而二级峰则非常接近对称，$\mu_g \approx 0.52$。在实验热释光峰中，已观察到介于这两个值之间的中间 $\mu_g$ 形状因子，偶尔也会超出 $\mu_g = 0.42 - 0.52$ 的范围（Chen 和 McKeever [10]）。

代码 2.8 使用相同的动力学参数，模拟并一起绘制了一级和二级热释光峰。

在此代码中，我们使用了本章前面部分定义的函数 `TLfirst(n0, tmps)` 和 `TLsec(n0, tmps)`。图 2.12 中的图表显示，二级热释光峰（圆圈符号）明显比具有相同参数的一级热释光峰（+ 符号）更宽。此外，二级热释光峰也几乎完全对称，$\mu_g \approx 0.52$。从物理角度来看，二级动力学是一个比一级动力学更慢的过程。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_61_0.png)

图 2.11 热释光峰示意图。半宽 $\tau$、$\delta$、$\omega$ 定义了几何形状因子 $\mu_g = \delta / \omega$。一级峰具有不对称形式，$\mu_g \approx 0.42$，而二级峰则非常接近对称，$\mu_g \approx 0.52$

![](img/6c9bb36e5edd70ac8a86661c479d11aa_62_0.png)

图 2.12 使用相同动力学参数评估的一级和二级热释光峰的模拟比较。二级过程在时间上更慢，且二级峰的形状几乎对称

## 代码 2.8 使用相同参数比较一级和二级热释光

```python
# Compare 1st and 2nd order TL with the same parameters
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
kB, E, s, beta, N = 8.617e-5, 1, 1e12, 1, 1e10

def TLfirst(n0, tmps):
    return n0 * s * np.exp(-E / (kB * (273 + tmps))) * \
        np.exp(-s * kB * ((273 + tmps) ** 2.0) / (beta * E) * \
        np.exp(-E / (kB * (273 + tmps)))) * (1 - 2 * kB * (273 + tmps) / E))

def TLsec(n0, tmps):
    expint = kB * ((273 + tmps) ** 2.0) / E * \
        np.exp(-E / (kB * (273 + tmps)))) * (1 - 2 * kB * (273 + tmps) / E)
    return (n0 ** 2.0) * (s / N) * np.exp(-E / (kB * (273 + tmps)))) * \
        ((1 + (n0 * s / (beta * N)) * expint) ** (-2.00))

tims = range(25, int(220 / beta) - 1, 1)
temps = [beta * tim for tim in tims]
plt.plot(temps, [TLfirst(1e10, x) for x in temps], '+-',
         c='r', label=r'b=1')
plt.plot(temps, [TLsec(1e10, x) for x in temps], 'o-', c='b',
         label=r'b=2')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.title('Compare b=1 and b=2')
plt.text(40, 2.7e8, 'Compare Kinetics')
plt.text(40, 2.5e8, 'First order vs')
plt.text(40, 2.3e8, 'second order')
plt.ylabel(r'TL [a.u.]')
plt.xlabel(r'Temperature T [$^{o}C$]')
plt.show()
```

## 2.9 用于估算 $E$ 的初始升温法

分析热释光数据的 *初始升温法* 是估算活化能（$-E$）的最简单方法。在此方法中，将热释光强度的自然对数 $\ln(TL)$ 绘制在 y 轴上，将 $1/(k_BT)$ 绘制在 x 轴上，其中 $k_B = 8.617 \times 10^{-5}$ (eV K$^{-1}$) 是玻尔兹曼常数。所得线性图的斜率即为活化能 $E$。以下 Python 代码 2.9 和图 2.13 展示了使用初始升温法估算 $E$ 的示例。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_63_0.png)

图 2.13 应用初始升温法求活化能 $E$ 的示例。a 红色圆圈表示正在分析的初始升温区域；b 最佳拟合直线的斜率给出活化能（$-E$）

## 2.9 用于估算E的初始升温法

正在分析的TL数据是针对剂量测量材料LiB4O7:Cu,In (LBO)的TL辉光曲线，该曲线具有两个峰（Kitis等人[11]）。代码2.9中的参数initialPos和finalPos用于选择文件中将应用初始升温法的数据点范围。根据经验法则，最好选择位于TL峰最大强度5-10%以下的TL点。

该代码使用`stats`包中的函数`stats.linregress(x, y)`来评估实验数据的最佳线性拟合。该线性回归函数的输出包括参数slope、r_value、intercept、p_value和std_err。在此代码中，参数rsqr表示线性回归决定系数R²。代码2.9绘制了通过数据的最佳直线拟合，并使用`prettytable`包中的函数`PrettyTable()`以表格形式打印线性回归的最终结果。本例中的活化能为E = (1.26 ± 0.05) eV，回归系数为R² = 0.994。

## 代码2.9 初始升温法：从TL数据中求能量E

```
# 应用初始升温法求活化能E
# 从txt文件加载数据，该文件包含成对的数据，形式为：(温度_K, TL强度（任意单位）)
import numpy as np
from scipy import stats
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from prettytable import PrettyTable
data = np.loadtxt('lbodata.txt')
x_data,y_data = data[:, 0], data[:, 1]
plt.subplot(1,2, 1)
plt.plot(x_data,y_data,'+-',c='green',label='TL')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [K]')
plt.ylim(0,140)
plt.text(370, 100, 'Sample')
plt.text(370, 90, 'LBO')
kB=8.617*1e-5 # 玻尔兹曼常数，单位eV/K
initialPos=7 #分析数据点 #8 到 #14
finalPos=13
plt.plot(x_data[initialPos:finalPos],y_data[initialPos:finalPos],"o",c='r',label='IR-data')
plt.title('(a)')
x= 1/(kB*x_data[initialPos:finalPos])
y= np.log(y_data[initialPos:finalPos])
slope, intercept,r_value,p_value, std_err=stats.linregress(x,y)
plt.subplot(1,2,2)
plt.plot(x,y,'ro',label='Data')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.plot(x,x*slope+intercept,label='Fit')
plt.xlabel(r'1/(kT) (eV$^{-1}$)')
plt.ylabel('ln(TL)')
plt.title('(b) Initial rise method')
plt.tight_layout()
slope, intercept, rsqr, p_value,std_err=np.round(slope,2),np.round(intercept,2),np.round(r_value**2.0,3),format(p_value,"10.2E"), np.round(std_err,2)
myTable=PrettyTable(['E (eV)','dE (eV)','p-value','R^2'])
myTable.add_row([-slope, std_err, p_value,rsqr])
print(myTable)
plt.show()
```

| E (eV) | dE (eV) | p-value | R^2 |
|--------|---------|---------|-----|
| 1.26   | 0.05    | 1.56E-05| 0.994|

## 2.10 升温速率对TL辉光曲线的影响

当样品以不同的恒定速率加热时，TL辉光曲线会向更高温度方向移动，而在大多数情况下，TL辉光曲线下的面积保持不变。

在代码2.10中，函数`TLfirst(beta, temps)`被调用了三次，使用了不同的升温速率参数`beta`值，以绘制在升温速率$\beta = 1, 2, 3$ K/s下测量的三个一级TL辉光曲线。我们再次使用一级动力学解析方程(2.13)来绘制图2.14中的TL辉光曲线。

在比较不同升温速率下测量的信号时，一个重要的注意事项是，应绘制TL/$\beta$作为温度的函数，即y轴应为计数/K，而*不是*计数/s。当TL数据以这种方式绘制时，对于一级动力学，预期曲线下的面积将保持不变，而TL峰的高度将降低，如图2.14所示。

在某些材料中，当应用变升温速率方法时，TL辉光曲线下的面积会急剧减少。这通常用热猝灭现象来解释，该现象将在后续章节中详细讨论。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_66_0.png)

**图2.14** 模拟在三种不同升温速率$\beta = 1, 2, 3$ K/s下测量的相同TL辉光曲线。随着升温速率增加，TL峰向右移动至更高温度，强度降低。然而，曲线下的面积保持不变。注意y轴刻度是$TL/\beta$，即计数/K，而不是计数/s。

## 代码2.10 三种不同升温速率下的TL辉光曲线

```
# 绘制三种不同升温速率下的相同TL辉光曲线
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
kB, E, s, n0, N=8.617e-5, 1, 1e12, 1e10, 1e10
def TLfirst(beta,tmps):
    return n0*(s/beta)*np.exp(-E/(kB*(273+tmps)))*np.exp(-s*kB*((273+tmps)**2.0)/(beta*E))*np.exp(-E/(kB*(273+tmps)))*(1-2*kB*(273+tmps)/E)
temps=range(50,160,1)
symb=('o-','^-','+-')
for j in range(1,4,1):
    plt.plot(temps,[TLfirst(j,x) for x in temps],
    symb[j-1])
plt.title('Variable heating rates')
plt.xlim(50,160)
plt.ylim(0,4e8)
plt.text(105,3.3e8,'1 K/s')
plt.text(117,3.1e8,'2 K/s')
plt.text(130,2.8e8,'3 K/s')
plt.ylabel(r'TL/$\beta$ [a.u.]')
plt.xlabel(r'Temperature T [$^{\circ}$C]')
plt.show()
```

## 2.11 用于求动力学参数$E$, $s$的升温速率法

通过对公式(2.9)求导并令其等于零，我们得到TL实验中最大TL强度对应的温度($T_m$)与所用升温速率$\beta$之间的著名关系（Chen和Pagonis [4]）：

> **在一级动力学中由$E$, $T_m$求$s$**

$$s = \frac{\beta E}{k_B T_m^2} \exp\left(\frac{E}{k_B T_m}\right)$$

(2.24)

通过整理并对两边取自然对数，我们得到：

> **一级动力学的升温速率方程**

$$\ln\left(\frac{T_m^2}{\beta}\right) = \frac{E}{k_B T_m} + \ln\left(\frac{E}{s k_B}\right)$$

(2.25)

该方程允许我们在已知$E$和$T_m$值的情况下，评估一级TL辉光曲线的频率因子$s$。

该方程也是*变升温速率法*的基础，该方法用于计算活化能$E$和频率因子$s$。

根据公式(2.25)，绘制$\ln(T_m^2/\beta)$作为$1/(k_B T_m)$的函数会得到一条直线。线性图的斜率代表活化能$E$，截距等于$\ln[E/(k_B s)]$。一旦从斜率估算出$E$的值，频率因子$s$即可通过最佳拟合线的y截距，使用以下方程求得：

## 升温速率法中求$s$的方程

$$s = \frac{E}{k_B} e^{-\text{intercept}} \quad (2.26)$$

代码2.11和图2.15演示了如何使用升温速率法求$E, s$。该代码使用函数`TLfirst(beta, t)`模拟了在不同升温速率$\beta$下测量的四个一级TL峰，如图2.15a所示。每个峰中最大TL强度对应的温度$T_m$使用Python函数`np.argmax()`计算。函数`stats.linregress(x, y)`从`stats`包导入，用于评估实验数据的最佳线性拟合，如图2.15b所示。这里`r_value`表示线性回归决定系数R。代码绘制了通过数据的最佳直线拟合，并使用`PrettyTable`包打印线性回归的最终结果。

代码结果显示，活化能$E = (1.02 \pm 0.02)$ eV，在预期值$E = 1.00$ eV的2%以内。类似地，频率因子由公式(2.26)求得为$s = 2.11 \times 10^{12}$ s$^{-1}$，而不是预期值$s = 1.0 \times 10^{12}$ s$^{-1}$。这种差异是由于出现了$e^{-\text{intercept}}$项。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_68_0.png)

**图2.15** 应用升温速率法同时获得活化能$E$和频率因子$s$。**a** 升温速率$\beta = 1-4$ K/s下的模拟TL辉光曲线，以及**b** 最佳拟合线的斜率和截距得出两个参数（$E, s$）。

在公式(2.26)中；由于指数因子的存在，截距值的微小变化会导致计算出的$s$值发生巨大变化。

关于加热速率法测定$E$和$s$精度的最新评估，请参阅Chen等人的论文[12]。

## 代码 2.11 将加热速率法应用于热释光数据以求取E,s

```python
# Apply the heating rate method to find E,s
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import stats
from prettytable import PrettyTable
kB, E, s, n0 = 8.617e-5, 1, 1e12, .2e10
def TLfirst(beta,temps):
    return n0*(s/beta)*np.exp(-E/(kB*(273+temps)))* \
    np.exp(-s*kB*((273+temps)**2.0)/(beta*E))* \
    np.exp(-E/(kB*(273+temps)))*(1-2*kB*(273+temps)/E))
temps=np.arange(50,160)
It1=[TLfirst(1,x) for x in temps]
It2=[TLfirst(2,x) for x in temps]
It3=[TLfirst(3,x) for x in temps]
It4=[TLfirst(4,x) for x in temps]
plt.subplot(1,2, 1)
symb=('o-','^-','+-','x-')
for j in range(1,5,1):
    plt.plot(temps,[TLfirst(j,x) for x in temps],symb[j-1])
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.text(130,6e7,r'$\beta$=1-4 K/s')
plt.xlim(70,160)
plt.ylim(0,7e7)
plt.title('(a)')
Tmax=[273+temps[np.argmax(It1)],273+temps[np.argmax(It2)],
273+temps[np.argmax(It3)],273+temps[np.argmax(It4)]]
y=[np.log(Tmax[0]**2/1),np.log(Tmax[1]**2/2),np.log(Tmax[2]**2/3),np.log(Tmax[3]**2/4)]
x=[1.0/(kB*u) for u in Tmax]
plt.subplot(1,2, 2)
plt.plot(x,y,"o",c="r")
plt.ylabel(r'ln(T$_{m}^{2}$/$\beta$)')
plt.xlabel(r'1/(kT$_{m}$)  [eV$^{-1}$]')
x=np.array(x)
y=np.array(y)
slope, intercept,r_value,p_value,std_err=stats.linregress(x,y)
plt.plot(x,x*slope+intercept,label='Fit')
slope, intercept, rsqr, std_err=np.round(slope,2), \
np.round(intercept,2),np.round(r_value**2.0,3), \
np.round(std_err,2)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.title('(b)')
plt.text(29,11.6,'Heating rate')
plt.text(29,11.5,'method')
plt.tight_layout()
s=format(np.exp(-intercept)*slope/kB, "10.2E")
myTable=PrettyTable([ "E (eV)", "dE (eV)", \
"intercept I","s (s^-1)","R^2"])
myTable.add_row([slope, std_err, intercept, s, rsqr])
print(myTable)
plt.show()
```

| E (eV) | dE (eV) | 截距 I | s (s^-1) | R^2 |
| :--- | :--- | :--- | :--- | :--- |
| 1.02 | 0.02 | -19.0 | 2.11E+12 | 0.999 |

## 2.12 经验性一般级动力学方程

某些剂量测量材料中的热释光发光峰并不具备一级动力学峰的确切形状。相反，它们的形状有时介于一级动力学（几何形状因子 $\mu_g = 0.42$）和二级动力学（$\mu_g = 0.52$）的值之间。这些中间形状可以通过一般级动力学进行经验性描述。

此类热释光发光峰可以用著名的*经验性一般级微分方程*来描述。该经验性一般级动力学的微分方程可写为：

$$I = -\frac{dn}{dt} = s'n^b \exp(-E/k_BT).$$

其中 $n$ (cm$^{-3}$) 是陷阱中电子的浓度，$T$=温度（单位 $K$），$k_B$=玻尔兹曼常数（单位 eV K$^{-1}$），$E$ (eV) 和 $s'$ 分别是与电子从陷阱中热释放相关的激活能和指前因子。无量纲常数 $b$ 是热释光过程的动力学级数，对于大多数已报道的热释光峰，其值在 1 到 2 之间（May 和 Partridge [13]）。

公式 (2.27) 中“指前因子” $s'$ 的单位是 $\text{cm}^{3(b-1)} \text{s}^1$，因此 $s'$ 不可能具有频率因子的直接物理意义。对于 $b = 2$ 的二级动力学，这些单位简化为 $\text{cm}^3\text{s}^{-1}$；对于 $b = 1$ 的一级过程，则简化为 $\text{s}^{-1}$。对于线性加热函数 $\beta$（单位 K/s），使得温度随时间变化为 $T = T_o + \beta t$，公式 (2.27) 的解为：

$$I = s'' n_0 \exp(-E/kT) \left[ 1 + (b-1)(s''/\beta) \int_{T_0}^T \exp(-E/kT') dT' \right]^{-b/(b-1)} \quad (2.28)$$

其中 $s'' = s' n_0^{b-1}$，$n_0$ ($\text{cm}^{-3}$) 是被俘获电子的初始浓度，$T'$ 是代表温度的虚拟积分变量。

由于一般级动力学方程纯粹是经验性的，人们在文献中会发现公式 (2.27) 和 (2.28) 的不同版本。例如，Rasheedy [14] 提出了以下一般级动力学微分方程：

> **Rasheedy 一般级动力学微分方程**

$$I = -\frac{dn}{dt} = s \frac{n^b}{N^{b-1}} \exp(-E/kT) \quad (2.29)$$

这种特定形式的一般级动力学微分方程的优点在于，公式 (2.29) 右侧出现的频率参数 $s$ 对于所有一般级动力学级数 $b$ 的值都具有适当的单位 $\text{s}^{-1}$。由于该方程的频率因子 $s$ 具有适当的单位，本书将使用它来评估一般级动力学的热释光发光曲线。Rasheedy [14] 提出的公式 (2.29) 的解析解为：

$$I_{TL} = \frac{n_0^b s}{N^{b-1}} e^{-\frac{E}{kT}} \left[ 1 + (b-1) \left( \frac{n_0}{N} \right)^{b-1} \frac{s}{\beta} \int_{T_0}^T \exp(-E/kT') dT' \right]^{-b/(b-1)}$$

通过使用热释光积分的近似公式 (2.11)，该方程变为：

> **一般级动力学的解析解**

$$I_{TL} = \frac{n_0^b s}{N^{b-1}} e^{-\frac{E}{kT}} \left\{ 1 + (b-1) \left( \frac{n_0}{N} \right)^{b-1} \frac{s k_B T^2}{\beta E} \left[ e^{-\frac{E}{kT}} \left( 1 - \frac{2k_B T}{E} \right) \right] \right\}^{-\frac{b}{b-1}} \quad (2.30)$$

![](img/6c9bb36e5edd70ac8a86661c479d11aa_72_0.png)

图 2.16 一般级动力学方程 (2.30) 在三个动力学级数参数 $b$ 值下的绘图。当 $b$ 从 $b = 1.001$ 增加到 $b = 2$ 时，热释光发光曲线从不对称的一级动力学变为非常接近对称的二级热释光发光曲线。

代码 2.12 和图 2.16 显示了公式 (2.30) 在三个动力学级数 $b = 1.001$, 1.5, 2 下的绘图。函数 `TLgen(b, tmps)` 被调用三次以绘制热释光发光曲线，参数为 $E = 1$ eV, $s = 10^{12}$ s$^{-1}$, $n_0 = N = 10^{10}$ cm$^{-3}$，加热速率 $\beta = 1$ K/s。

请注意，在代码 2.12 中，我们使用 $b = 1.001$ 而不是 $b = 1$。这是因为公式 (2.30) 在 $b = 1$ 时发散，这是由于指数项 $-b/(b - 1)$ 的缘故。

## 代码 2.12 一般级动力学解析方程的绘图

```python
# Plot of the analytical equation for GOK
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
KB, E, s, beta, n0, N= 8.617e-5, 1, 1e12, 1, 1e10, 1e10
def TLgen(b,tmps):
    expint=kB*((273+tmps)**2.0)/E* \
    np.exp(-E/(kB*(273+tmps)))*(1-2*kB*(273+tmps)/E)
    a=(n0**(b-1))*(s/(N**(b-1)))
    return n0*a*np.exp(-E/(kB*(273+tmps)))* \
    ((1+(b-1)*a/beta*expint)**(-b/(b-1)) )
tims= range(25,int(220/beta)-1,3)
temps=[beta*tim for tim in tims]
plt.plot(temps,[TLgen(1.001,x) for x in temps],'+-',
c='r',label=r'b=1.001')
plt.plot(temps,[TLgen(1.5,x) for x in temps] ,'o-',
c='g',label=r'b=1.5')
plt.plot(temps, [TLgen(2.0,x) for x in temps] ,'^-',
    c='b',label=r'b=2')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.title('Compare GOK TL glow curves: b=1, 1.5 and 2')
plt.ylabel('TL [a.u.]')
plt.xlabel(r'Temperature T [$^\circ$C]')
plt.show()
```

一般级动力学方程在热释光文献中已被广泛用于描述各种材料中热释光发光曲线的形状。然而，一般级动力学受到了批评，因为它是一个经验方程，因此一般级动力学参数 $b$ 没有直接的物理意义。正如我们将在本章后面讨论的，描述热释光发光曲线形状更有用的参数是OTOR模型中的再俘获比 $R$。这个比值具有直接的物理意义，将在第 2.14 节中讨论。

尽管一般级动力学参数 $b$ 被广泛使用，但作者建议研究人员使用再俘获比 $R$ 而不是 $b$ 来描述热释光发光曲线的形状，即使用KV-TL方程而不是GOK-TL方程。

另一种方法是使用*混合级动力学*，这将在本章后面讨论。使用混合级动力学时，合适的参数是无量纲的混合级参数 $\alpha$，它可以用来代替动力学级数 $b$ 和再俘获比 $R$，以描述热释光发光曲线的形状。

也许一般级动力学模型最有用的方面是陈氏方程，它可以用来估算剂量测量陷阱的激活能 $E$，方法是使用实验测得的宽度 $\tau$、$\delta$、$\omega$ 和几何形状因子 $\mu_g$。

Halperin 和 Braner [15] 开发了基于测量热释光发光曲线低温半宽 $\tau$、高温半宽 $\delta$ 或全宽 $\omega$ 的形状方法。这些温度宽度先前在图 2.11 中展示过。

Halperin 和 Braner [15] 的方程被 Chen [16, 17] 修正。例如，*一级峰*的陈氏方程为：

## 2.13 GOK-TL、GOK-ITL、GOK-CW 和 GOK-LM 方程

GOK 更一般形式的微分方程为：

> **用于热/光激发信号的 GOK 常微分方程**

$$I = -\frac{dn}{dt} = \frac{n^b}{N^{b-1}} p(t) \quad (2.39)$$

其中 $p(t)$ ($s^{-1}$) 是每种发光信号对应的适当激发速率。这个更一般的 GOK 方程的解为：

> **用于热/光激发信号的 GOK 方程**

$$I(T) = \frac{n_0^b}{N^{b-1}} p(t) \left[ 1 + (b - 1) \left(\frac{n_0}{N}\right)^{b-1} \int_0^t p(t') dt' \right]^{-b/(b-1)} \quad (2.40)$$

我们现在将通用方程 (2.40) 应用于描述 TL、ITL、CW-OSL 和 LM-OSL 信号的 GOK 模型。

对于 TL 信号，激发速率为 $s \exp[-E/(k_BT)]$，GOK 方程 (2.40) 变为：

> **用于分析 TL 信号的 GOK-TL 方程**

$$I(T) = n_0 c s e^{-E/kT} \left[ 1 + (b-1) \frac{s}{\beta} c \int_{T_0}^T \exp(-E/kT') dT' \right]^{-b/(b-1)}$$

(2.41)

其中 $c = (n_0/N)^{b-1}$。我们将解析方程 (2.41) 称为 *GOK-TL 方程*。

对于 ITL 信号，激发速率 $p(t) = s \exp[-E/(kT_{ISO})]$，其中 $T_{ISO}$ 是 ITL 实验期间的恒定温度。对于 ITL 实验，我们得到 *GOK-ITL 方程*：

> **用于分析 ITL 信号的 GOK-ITL 方程**

$$I(T) = n_0 c s e^{-E/kT_{ISO}} \left[ 1 + (b-1) c s t e^{-E/kT_{ISO}} \right]^{-b/(b-1)}$$

(2.42)

其中 $c = (n_0/N)^{b-1}$。

对于 CW-OSL 或 CW-IRSL 信号，激发速率 $p(t) = \sigma I = \lambda$，其中 $\sigma$ (cm$^2$) 代表 CW-OSL 过程的光学截面，$I$ (photons cm$^{-2}$ s$^{-1}$) 代表光子通量。对于 CW 实验，我们得到 *GOK-CW 方程*：

> **用于分析 CW-OSL/CW-IRSL 信号的 GOK-CW 方程**

$$I(T) = n_0 c \lambda \left[ 1 + (b-1) c \lambda t \right]^{-b/(b-1)}$$

(2.43)

其中 $c = (n_0/N)^{b-1}$ 且 $\lambda = \sigma I$。

对于 LM-OSL 或 LM-IRSL 信号，激发速率 $p(t) = \sigma I t / P = \lambda t / P$，我们得到 *GOK-LM 方程*：

> **用于分析 LM-OSL/LM-IRSL 信号的 GOK-LM 方程**

$$I(T) = n_0 c \frac{\lambda t}{P} \left[ 1 + (b - 1) c \lambda \frac{t^2}{2P} \right]^{-b/(b-1)}$$

(2.44)

其中 $P$ 是总激发时间，$\lambda = \sigma I$。

表 2.3 总结了本节中用于分析发光信号的 GOK 方程，这些方程是在经验性一般级动力学模型框架内推导出来的。

| 信号类型 | 方程 | 激发速率 $p(t)$ ($s^{-1}$) | 参数 |
| :--- | :--- | :--- | :--- |
| TL | **GOK-TL** 方程 (2.41) | $s \exp\{-E/(kT)\}$ | $b, N, n_0$ |
| ITL | **GOK-ITL** 方程 (2.42) | $s \exp\{-E/(kT_{ISO})\}$ | $b, N, n_0$ |
| CW-OSL/CW-IRSL | **GOK-CW** 方程 (2.43) | $\sigma I = \lambda$ | $b, N, n_0$ |
| LM-OSL/LM-IRSL | **GOK-LM** 方程 (2.44) | $\sigma It/P = \lambda t/P$ | $b, N, n_0$ |

## 2.14 通用单陷阱方程 (GOT)

我们现在展示OTOR模型的微分方程组如何可以用一个微分方程来近似，这个方程被称为*通用单陷阱 (GOT) 方程*。我们还将看到，在某些物理假设下，GOT 方程可以在发光过程中导出一级和二级动力学。

GOT 方程的推导需要一些简化假设，其中最重要的是准平衡 (QE) 假设，表达为：

> $$\left| \frac{dn_c}{dt} \right| \ll \left| \frac{dn}{dt} \right|, \left| \frac{dm}{dt} \right|$$

(2.45)

QE 假设要求导带中的自由电子浓度是准稳态的 (Chen and Pagonis [4])。实际上，这意味着导带中 $n_c$ 的浓度始终远小于 $n$ 的浓度，或者 $n \simeq m$。这允许我们设 $dn_c/dt = 0$，并将方程 (2.2) 中的 $n_c$ 代入方程 (2.3)，得到：

> **用于发光信号的 GOT 常微分方程**

$$I(t) = -\frac{dn}{dt} = p(t) \frac{n^2}{(N - n)R + n} \quad (2.46)$$

其中我们将无量纲的再俘获比定义为 $R = A_n/A_m$。方程 (2.46) 被称为*通用单陷阱 (GOT) 方程*，它适用于热激发和光激发现象，只需将激发项 $p(t)$ 替换为适当的数学表达式即可。当 GOT 方程在 1960 年首次被提出时 (Halperin and Braner [15])，无法对其进行解析求解。大约 50 年后，Kitis 和 Vlachos [1] 获得了其解析解，将在下一节中介绍。

对于 TL，热激发速率是 $p(t) = s \exp[-E/kT]$，GOT 常微分方程 (2.46) 可以写为：

> **用于 TL 信号的 GOT 常微分方程**

$$I(t) = -\frac{dn}{dt} = s \exp[-E / (k_B T)] \frac{n^2}{(N - n)R + n}. \quad (2.47)$$

GOT 模型在再俘获非常弱 ($R = A_n/A_m \ll 10^{-2}$) 或非常强的情况下会导出一级动力学。例如，假设 $(N - n)R \ll n$，方程 (2.47) 导出以下微分方程：

$$I = -\frac{dn}{dt} = n s \exp[-E / (k_B T)] \quad (2.48)$$

这当然是一级动力学的常微分方程。GOT 方程在边界条件 $R = 1$ 或 $A_n = A_m$ 时也会导出二级动力学。在这种情况下，方程 (2.47) 导出以下二级动力学的微分方程：

$$I = -\frac{dn}{dt} = \frac{n^2}{N} s \exp[-E / (k_B T)] \quad (2.49)$$

这当然是二级动力学的常微分方程。

图 2.17 展示了使用代码 2.13 在特定参数值下数值求解 GOT 方程的一个例子。

用于一级动力学求 E 的 Chen 方程

$E = 1.52kT_m^2/\tau - 1.58(2kT_m)$ (2.31)
$E = 0.976kT_m^2/\delta$ (2.32)
$E = 2.52kT_m^2/\omega - (2kT_m)$ (2.33)

以及具有不同系数的二级峰的类似方程（参见例如 Chen and Pagonis [4]）。

在另一项工作中，Chen [16] 使用形状（或对称）因子 $\mu_g = \delta/\omega$ 的插值来评估一般级动力学峰的活化能。他首先证明了一级峰 $\mu_g \approx 0.42$，二级峰 $\mu_g \approx 0.52$。

Chen [16] 将所有这种形式的方程合并为一个，并用 $\alpha$ 表示 $\delta$、$\tau$ 或 $\omega$：

用于一般级动力学求 E 的 Chen 方程

$E_{\alpha} = c_{\alpha}(kT_m^2/\alpha) - b_{\alpha}(2kT_m)$ (2.34)
$c_{\tau} = 1.52 + 3(\mu_g - 0.42)$ $b_{\tau} = 1.58 + 4.2(\mu_g - 0.42)$ (2.35)
$c_{\delta} = 0.976 + 7.3(\mu_g - 0.42)$ $b_{\delta} = 0$ (2.36)
$c_{\omega} = 2.52 + 10.2(\mu_g - 0.42)$ $b_{\omega} = 1$ (2.37)

还注意到，在一般级动力学的情况下，频率因子 $s$ 与参数 $E$、$T_m$、$b$ 之间的关系是 (Chen and Pagonis [4])：

在 GOK 中由 E, T_m, b 求 s

$s = \frac{\beta E}{k_B T_m^2} \exp\left(\frac{E}{k_B T_m}\right) [1 + (b - 1) 2k_B T/E]^{-1}$ (2.38)

当应用变加热速率法在一般级动力学情况下求 $E$、$s$ 时，可以使用此方程。它基本上是一级方程 (2.24) 的推广。

由于它们在求频率因子 $s$ 方面的重要性，变加热速率方程总结在表 2.2 中。

表 2.2 从 TL 信号分析中求频率因子 $s$ 的一级动力学 (FOK) 和一般级动力学 (GOK) 方程表

求频率因子 $s$ 的方程

**FOK 模型**
$s = \frac{\beta E}{k_B T_m^2} \exp\left(\frac{E}{k_B T_m}\right)$

**GOK 模型**
$s = \frac{\beta E}{k_B T_m^2} \exp\left(\frac{E}{k_B T_m}\right) [1 + (b - 1) 2k_B T / E]^{-1}$

## 2.15 GOT方程的解析解：KV方程

Kitis和Vlachos [1] 利用朗伯$W$函数，成功地对GOT方程 (2.46) 进行了解析求解。后来，Singh和Gartia [18] 使用omega函数（朗伯$W$函数的一个特例）也得到了解析解。当$A_n < A_m$，即$R < 1$时，Kitis和Vlachos [1] 得到了被俘获电子浓度$n(t)$的以下一般解析表达式：

> **使用朗伯$W$函数的GOT解析解$n(t)$ ($R < 1$)**

$$n(t) = \frac{N R}{1 - R} \frac{1}{W[e^z]}$$

(2.50)

其中$W[e^z]$是朗伯$W$函数 (Corless et al. [19, 20])。该函数是超越方程$y + \ln y = z$的解$y = W[e^z]$。在解析方程 (2.50) 中，$W$表示朗伯$W$函数的*实正部*。事实上，Kitis和Vlachos [1] 发现OTOR模型存在第二个对应于$R > 1$的解。然而，出于我们的目的，我们只需要关注$W$的正实分支，因为俘获比$R$在$0 < R < 1$范围内的值可以描述介于一级和二级动力学之间的任何发光信号。

当激发速率为$p(t)$时，方程 (2.50) 中的函数$z(t)$具有以下一般形式 (Kitis and Vlachos [1])：

$$z(t) = \frac{1}{c} - \ln(c) + \frac{1}{1-R} \int_0^t p(t) dt$$ (2.51)

无量纲正常数$c > 0$定义为：

$$c = \frac{n_0}{N} \frac{1-R}{R}$$ (2.52)

其中$n_0$是$t = 0$时刻被填满陷阱的初始数量。
对方程 (2.50) 求导$I(t) = -dn/dt$，我们得到一般解析解：

> **第一个主方程：一般KV方程** ($c > 0$, $R < 1$)

$$I(t) = \frac{N R}{(1-R)^2} \frac{p(t)}{W[e^z] + W[e^z]^2}$$ (2.53)

$$z(t) = \frac{1}{c} - \ln(c) + \frac{1}{1-R} \int_0^t p(t) dt$$ (2.54)

$$c = \frac{n_0}{N} \frac{1-R}{R}$$ (2.55)

我们将解析方程 (2.53) 称为热/光激发现象的一般*Kitis-Vlachos方程*（*KV方程*）。在Kitis等人 [21] 的综述论文中，该解析方程也被称为*第一个主方程*。这是因为方程 (2.53) 非常通用，只需对激发速率$p(t)$使用不同的数学表达式，就可以描述源自*非局域*电子跃迁（TL、ITL、CW-OSL、LM-OSL）的各种发光信号。

**表 2.4** 用于分析TL、ITL、CW-OSL/CW-IRSL和LM-OSL/LM-IRSL信号的KV方程表。本表中的方程指的是本章描述的*非局域*GOT模型。

| 信号类型 | 方程 | 激发速率 $p(t)$ ($s^{-1}$) | 参数 |
| :--- | :--- | :--- | :--- |
| TL | **KV-TL** 方程 (2.56) | $s \exp\{-E / (kT)\}$ | $R, N, n_0$ |
| ITL | **KV-ITL** 方程 (2.59) | $s \exp\{-E / (kT_{ISO})\}$ | $R, N, n_0$ |
| CW-OSL/CW-IRSL | **KV-CW** 方程 (2.62) | $\sigma I = \lambda$ | $R, N, n_0$ |
| LM-OSL/LM-IRSL | **KV-LM** 方程 (2.65) | $\sigma It / P = \lambda t / P$ | $R, N, n_0$ |

KV方程 (2.53) 的各种形式将在下一节讨论，并总结在表2.4中。

## 2.16 KV-TL、KV-ITL、KV-CW和KV-LM方程

对于TL信号，激发速率为$p(t) = s \exp[-E / (k_B T)]$，KV方程 (2.53) 和无量纲函数$z(t)$变为：

> **TL信号的KV-TL方程** ($c > 0$, $R < 1$)

$$I(T) = \frac{N R}{(1 - R)^2} \frac{s \exp[-E / (k_B T)]}{W[e^z] + W[e^z]^2}$$ (2.56)

$$z = \frac{1}{c} - \ln(c) + \frac{s}{(1 - R) \beta} \int_{T_0}^T \exp[-\frac{E}{k T'}] dT'$$ (2.57)

$$c = \frac{n_0}{N} \frac{1 - R}{R}$$ (2.58)

我们将解析方程 (2.56) 称为*TL的Kitis-Vlachos方程（KV-TL方程）*。

对于ITL信号，激发速率$p(t) = s \exp[-E / (k T_{ISO})]$，其中$T_{ISO}$是ITL实验期间的恒定温度。对于ITL实验，我们得到*KV-ITL方程*：

> **ITL信号的KV-ITL方程** ($c > 0$, $R < 1$)

$$I(t) = \frac{N R}{(1 - R)^2} \frac{s \exp[-E / (k_B T_{ISO})]}{W[e^z] + W[e^z]^2}$$ (2.59)

$$z = \frac{1}{c} - \ln(c) + \frac{s \exp[-E / (k_B T_{ISO})] t}{1 - R}$$ (2.60)

$$c = \frac{n_0}{N} \frac{1 - R}{R}$$ (2.61)

对于CW-OSL或CW-IRSL信号，激发速率$p(t) = \sigma I = \lambda$，其中$\sigma$ (cm$^2$) 表示CW-OSL过程的光学截面，$I$ (photons cm$^{-2}$ s$^{-1}$) 表示光子通量。对于CW实验，我们得到*KV-CW方程*：

> **CW-OSL/CW-IRSL的KV-CW方程** ($c > 0$, $R < 1$)

$$I(t) = \frac{N R}{(1-R)^2} \frac{\lambda}{W[e^z] + W[e^z]^2} \quad (2.62)$$

$$z = \frac{1}{c} - \ln(c) + \frac{\lambda t}{1-R} \quad (2.63)$$

$$c = \frac{n_0}{N} \frac{1-R}{R} \quad (2.64)$$

对于LM-OSL或LM-IRSL信号，激发速率$p(t) = \sigma I t / P = \lambda t / P$，我们得到*KV-LM方程*：

> **LM-OSL/LM-IRSL的KV-LM方程** ($c > 0$, $R < 1$)

$$I(t) = \frac{N R}{(1-R)^2} \frac{\lambda t / P}{W[e^z] + W[e^z]^2} \quad (2.65)$$

$$z = \frac{1}{c} - \ln(c) + \frac{\lambda t^2}{2 P (1-R)} \quad (2.66)$$

$$c = \frac{n_0}{N} \frac{1-R}{R} \quad (2.67)$$

其中$\lambda = \sigma I$ (s$^{-1}$)，$P$是总激发时间。

图2.18和代码2.14展示了$W$朗伯函数的绘图，并通过使用从`scipy.special`包导入的函数`lambertw(x)`实现了方程 (2.56)–(2.58)。关于朗伯$W$函数及其实数和复数分支的更多细节，读者可参考Kitis等人 [21] 的综述论文。

如前所述，对于实际的TL工作，我们只需要关注图2.18a所示的朗伯函数的实正分支，因为它可以描述任何动力学介于一级和二级之间（$1 \le b \le 2$）的TL信号的形状。为了编写Python代码，朗伯函数和密切相关的omega函数可以像任何其他超越函数（如$\sin(x)$、$\exp(x)$等）一样处理，并且它们在所有编程语言（Python、R、MATLAB、Mathematica等）中都很容易获得。

图2.18b展示了方程 (2.50) 和 (2.56) 分别对应于$n(t)$和$TL = -dn/dt$的绘图。代码2.14中的参数为$n_0 = N = 10^{10} \text{ cm}^{-3}$，$R = 10^{-4}$，$s = 10^{12} \text{ s}^{-1}$，$E=1 \text{ eV}$，$\beta=1 \text{ K/s}$。

在代码2.14中，我们通过使用函数`np.real(lambertw(np.exp(zTL)))`来计算`lambertw(x)`函数的实部。

## 代码2.14 朗伯函数绘图与GOT模型的数值解

```python
# 使用朗伯W函数绘制GOT的解析解
from scipy.special import lambertw
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
t = np.arange(0.0, 150.0, 1.0)
ys = lambertw(t)
plt.subplot(1,2, 1)
plt.plot(t, ys,label='Lambert W(x)')
```

## 2 从离域跃迁推导热释光：模型

```python
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('W(x)')
plt.xlabel('x')
plt.title('(a)')
plt.subplot(1,2, 2)
t = np.arange(0.0, 150.0, 3)
no,       N,       R,      s,      E, kB,       beta= \
1.0E10, 1.0E10, 1e-4, 1e12, 1, 8.617e-5, 1
c=(no/N)*(1-R)/R
expint=kB*((273+beta*t)**2.0)/(beta*E)*\
    np.exp(-E/(kB*(273+t*beta)))*(1-2*kB*(273+beta*t)/E)
zTL=(1/c)-np.log(c)+(s*expint/(beta*(1-R)))
lam=np.real(lambertw(np.exp(zTL)))
plt.plot(t, (N*R/((1-R)))*(1/lam), 'r-', label='n(t)')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('n(t)    and  TL')
plt.ylim(0,1.2e10)
plt.xlim(0,150)
plt.title('(b)')
plt.text(20,.6e10,'GOT model')
plt.text(20,.5e10,'KV-TL equation')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.plot(t,30*(N*R/((1-R)**2.0))*s*np.exp(-E/(kB*(273+t*beta)))/(lam+lam**2), 'b--', label='TL x30')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal  [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

对于GOT模型中的某些参数值，GOT方程(2.50)和KV-TL方程(2.56)的数值计算可能导致数值溢出。图2.19a和代码2.15展示了这种情况的一个例子，其中代码生成的图形在温度高于约130°C时被截断。图2.19中的参数与图2.18相同，除了更高的俘获比$R = 0.99$。

如图2.19b所示，通过使用Python内置的`wrightomega()`函数代替更通用的`lambertw()`函数，可以避免这种数值溢出。`wrightomega()`函数*仅*适用于W函数的第一个正实数分支，并且可以描述任何动力学介于一级和二级之间（$1 < b < 2$）的热释光信号形状。

在本书的Python代码中，我们将主要使用由Singh和Gartia [18]引入的更简单的`wrightomega()`函数，而不是`lambertw()`函数。然而，在第14-15章中，当我们推导剂量计材料的剂量响应解析方程时，我们将改用`lambertw()`函数。

## 2.16 KV-TL、KV-ITL、KV-CW和KV-LM方程

69

![](img/6c9bb36e5edd70ac8a86661c479d11aa_86_0.png)

### 代码2.15 使用omega函数绘制KV-TL方程

```python
# Plot the solution of GOT, using the Wright omega function
from scipy.special import lambertw
from scipy.special import wrightomega
import numpy as np
import matplotlib.pyplot as plt
t = np.arange(0.0, 200.0, 1.0)
ys = lambertw(t)
no, N, R, s, E, kB, beta= \
1.0E10, 1.0E10, .99, 1e12, 1, 8.617e-5, 1
c=(no/N)*(1-R)/R
expint=kB*((273+beta*t)**2.0)/(beta*E)*\
np.exp(-E/(kB*(273+t*beta)))*(1-2*kB*(273+beta*t)/E)
zTL=(1/c)-np.log(c)+(s*expint/(beta*(1-R)))
lam=np.real(lambertw(np.exp(zTL)))
lam2=wrightomega(zTL)
plt.subplot(1, 2, 1)
plt.plot(t, (N*R/((1-R)))*(1/lam), 'r-', label='n(t)')
plt.plot(t, 30*(N*R/((1-R)**2.0))*s*np.exp(-E/(kB*(273+t*beta)))/(lam+lam**2), 'b--', label='TL x30')
plt.title('(a)')
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.text(0,.7e10,'KV-TL eqt.')
plt.text(0,.6e10,'lambertw')
plt.text(0,.5e10,'overflow')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.subplot(1,2, 2)
plt.ylabel('n(t) and TL')
plt.text(0,.7e10,'KV-TL eqt.')
plt.text(0,.6e10,'with')
plt.text(0,.5e10,'wrightomega')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.plot(t,(N*R/((1-R)))*(1/lam2),'r-',label='n(t)')
plt.plot(t,30*(N*R/((1-R)**2.0))*s*np.exp(-E/(kB* (273+t*beta) ))/(lam2+lam2**2),'b--',label='TL x30')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

## 2.17 混合级动力学与IMTS模型

在前面的章节中，我们介绍了OTOR模型作为基本的发光模型，它可以由GOT方程近似。我们还看到，在某些物理假设下，GOT方程会导出一级和二级动力学。我们描述了GOT/OTOR方程的解析解，该解涉及朗伯$W$函数。

历史上，为了填补一级和二级动力学之间的空白，研究人员引入了*混合级动力学（MOK）*，它是一级和二级动力学方程的线性组合。具体来说，Chen等人[22]在1981年引入了用于热释光的MOK模型，后来Kitis等人[23]引入了用于光释光的MOK模型。

本节介绍通用的*相互作用多陷阱系统模型（IMTS）*，以及其更受限的版本，称为非相互作用多陷阱系统（NMTS）。在特殊的物理假设下，NMTS模型被证明会导出MOK模型。IMTS模型在图2.20的能带模型中示意性地展示。这里的主要增加是存在一个竞争陷阱，其浓度用$n_d$，$N_d$表示。

在加热阶段，对于单个活性陷阱，IMTS方程变为：

![](img/6c9bb36e5edd70ac8a86661c479d11aa_88_0.png)

图2.20 IMTS模型示意图，描述了在热或光激发阶段的受激发光效应。该模型类似于OTOR模型，增加了图中所示为$n_d$，$N_d$的竞争陷阱

$$\frac{dn}{dt} = -ns \exp[-E / (k_B T)] + A_n (N - n) n_c$$

$$\frac{dn_d}{dt} = A_d (N_d - n_d) n_c$$

$$\frac{dm}{dt} = \frac{dn}{dt} + \frac{dn_d}{dt} + \frac{dn_c}{dt}$$

$$I(t) = -\frac{dm}{dt} = A_m m n_c$$

其中$p(t)$再次取决于实验激发模式。这里$n$和$N$（$cm^{-3}$）分别是被占据和可用的电子陷阱浓度，$m$，$M$（$cm^{-3}$）分别是被占据和可用的发光中心浓度。$N_d$，$n_d$（$cm^{-3}$）是可用的和被占据的热去耦深陷阱（TDDT）浓度，$n_c$和$n_v$（$cm^{-3}$）分别是导带中的电子和价带中的空穴浓度，$A_n$（$cm^3 s^{-1}$）是电子陷阱的俘获系数，$A_m$（$cm^3 s^{-1}$）是复合系数，$A_d$（$cm^3 s^{-1}$）是TDDT的俘获概率系数。一个常用的加热函数是线性加热，形式为$T = T_o + \beta t$，其中$\beta$是恒定的加热速率。

在上述模型中，索引为$d$的竞争陷阱只能俘获电子，但不允许这些被俘获的电子发生热激发，因此这些陷阱被称为热去耦深陷阱（TDDT）。

复合中心（RC）中的空穴浓度$m$等于：

$$m = n + n_c + n_d \quad (2.72)$$

从而维持系统的电荷平衡。

当在辐照阶段TDDT饱和时，即$n_{d0} = N_d$，该陷阱在加热阶段无法从导带俘获自由载流子。这种特殊情况被称为IMTS模型的*非相互作用多陷阱系统（NMTS）*极限。

与OTOR模型的情况类似，通过使用准平衡（QE）条件，可以得到NMTS模型的解析表达式。由于NMTS模型中的TDDT是饱和的，我们有$dn_d/dt = 0$。按照处理GOT方程的相同步骤，方程(2.70)可以对$n_c$求解，然后代入方程(2.71)得到：

> **NMTS模型的微分方程**

$$I = s \exp[-E / (k_B T)] \, n \frac{(n + N_d) A_m}{(N - n) A_n + (n + N_d) A_m} \quad (2.73)$$

在慢再俘获的情况下$(N - n)A_n \ll (n + N_d)A_m$，方程(2.73)直接导出一级动力学表达式。

或者，在快再俘获的情况下，条件$(N - n)A_n \gg (n + N_d)A_n$，加上低辐照剂量下的$n \ll N$，导出以下受激发光强度表达式：

$$I = \frac{A_m}{N A_n} \, s \exp[-E / (k_B T)] \, n (n + N_d) \quad (2.74)$$

对于$A_n = A_m$的特殊情况，方程(2.73)变为：

$$I = \frac{1}{N + N_d} \, s \exp[-E / (k_B T)] \, n (n + N_d) \quad (2.75)$$

方程(2.74)和(2.75)都可以写成以下形式：

> **混合级动力学（MOK）模型的微分方程**

$$I = -\frac{dn}{dt} = g s \exp[-E / (k_B T)] n (n + N_d) \quad (2.76)$$

其中常数 $g = A_m / (N A_n)$ 或 $g = 1 / (N + N_d)$。在本书给出的示例中，我们将使用表达式 $g = 1 / (N + N_d)$。然而，请注意，无论使用第一个还是第二个方程来定义因子 $g$，模型的结果都保持不变。

方程 (2.76) 是*混合级动力学 (MOK)* 模型的微分方程，它是两项 $g s \exp[-E / (k_B T)] n N_d$ 和 $g s \exp[-E / (k_B T)] n^2$ 的和，分别对应于一级和二级动力学 (Chen et al. [22])。

在其更一般的形式中，方程 (2.76) 可以描述各种热激发和光激发发光现象。

在下一节中，我们将介绍 MOK 模型中方程 (2.76) 的一般解析解。

## 2.18 MOK 模型的一般解析解

Chen et al. [22] 将无量纲混合级参数 $\alpha$ 定义为：

$$\alpha = \frac{n_0}{n_0 + N_d} \quad (2.77)$$

微分方程 (2.76) 的解析解为：

$$n(t) = \frac{\alpha N_d}{F(t) - \alpha} \quad (2.78)$$

其中 $F(t)$ 由下式给出：

$$F(t) = \exp\left(g N_d \int_0^t s \exp[-E / (k_B T(t'))] dt'\right) \quad (2.79)$$

通过对公式 (2.78) 求导，可以得到描述 MOK 模型中 TL 信号强度的以下表达式：

$$I(t) = g N_d^2 \frac{\alpha p(t) F(t)}{[F(t) - \alpha]^2} \quad (2.80)$$

通过使用公式 (2.11) 中指数 TL 积分的近似形式，并利用 $I(T) = I(t)/\beta$，我们得到 MOK 模型中 TL 强度的以下有用解析形式：

> **MOK 模型中 $n(t)$ 和 TL 的解析方程**

$$n(T) = \frac{\alpha N_d}{F(T) - \alpha} \quad (2.81)$$

$$I(T) = \frac{g N_d^2}{\beta} \frac{\alpha s \exp[-E/(k_B T)] F(T)}{[F(T) - \alpha]^2} \quad (2.82)$$

$$F(T) = \exp\left\{ g N_d \frac{s}{\beta} \frac{k T^2}{E} \exp\left[-\frac{E}{k T}\right] \left(1 - \frac{2kT}{E}\right)\right\} \quad (2.83)$$

方程 (2.80) 是以下更一般的*第二主方程*在 MOK 模型中的 TL 应用，其中包含描述各种实验发光模式的函数 $p(t)$。

> **第二主方程：MOK 模型的通解**

$$I(t) = g N_d^2 \frac{\alpha p(t) F(t)}{[F(t) - \alpha]^2} \quad (2.84)$$

$$F(t) = \exp\left\{ g N_d \int_0^t p(t) dt \right\} \quad (2.85)$$

关于发光现象的五个主方程的详细信息，读者可参考 Kitis et al. [21] 的综述论文。这个第二主方程将文献中先前可用的 MOK 模型 TL (Chen et al. [22]) 以及 OSL (Kitis et al. [23]) 的几个表达式统一起来。

方程 (2.84) 已成功应用于模拟发光信号，以及过去 50 年来各种各样的实验数据 (Gómez-Ros and Kitis [24], Kitis et al. [25], Yossian and Horowitz [26])。

MOK 模型描述了一级和二级表达式之间的中间情况，即当 $\alpha \cong 0$ 时，它趋向于一级；当 $\alpha \cong 1$ 时，它趋向于二级。Chen et al. [22] 根据给定的 MOK 参数 $E$, $s$, $\beta$, $\alpha$ 和 $n_0$ 的数值，从 $T_1$, $T_m$ 和 $T_2$ 的数值推导出了 $\mu_g$ 的值。他们发现 $\mu_g$ 是 $\alpha$ 的一个相对较强的函数，而对 $E$ 和 $s$ 的依赖性非常弱。

对称因子 $\mu_g$ 作为 $\alpha$ 的函数，被发现从 0.42 的值（当 $\alpha$ 等于零时，一级动力学的特征值）逐渐变化到 0.52 的值（当 $\alpha$ 等于一时，二级动力学的特征值）。图 2.21 显示了混合级动力学参数 $\alpha$ 与一般级动力学参数 $b$ 之间的关系（例如，参见 Pagonis et al. [27] 的 TL 书中的模拟）。

Chen et al. [22] 指出，MOK 方程包含三个自由拟合参数，即活化能 $E$、指前因子 $s$ 和参数 $\alpha$。就参数数量而言，MOK 与 GOK 方程相似，人们可以预期两者在描述一般 TL 发光峰方面同样有效。此外，两者在以下意义上相似：当为相关参数选择适当的值时，它们都趋向于一级或二级情况。然而，MOK 参数 $\alpha$ 在 NMTS 模型中具有物理意义，而 GOK 中的动力学级数 $b$ 是一个纯粹的经验参数，没有直接的物理意义。

MOK 方法相对于 GOK 方法的一个重要优势在于，简单的假设可以从 IMTS 模型微分方程推导出 MOK 方程。没有类似的推导可以得到 GOK 方程，因此它完全是经验性的。

代码 2.16 和图 2.22a 分别使用函数 nMOK ( tmps ) 和 TLMOK ( tmps ) 绘制了 MOK 模型的解析解，即方程 (2.81) 和 (2.82)。模型参数为 $n_0 = N = 10^{10} \text{ cm}^{-3}$, $N_d = 10^{12} \text{ cm}^{-3}$, $s=10^{12} \text{ s}^{-1}$, $E=1 \text{ eV}$, $\beta=1 \text{ K/s}$。使用这些值，MOK 参数 $\alpha = n_0 / (n_0 + N_d) = 0.0099$，我们预期 TL 发光曲线具有一级特征，图 2.22a 确实显示了这一点。

76

2 来自离域跃迁的 TL：模型

**图 2.21** 混合级动力学参数 $\alpha$ 作为一般级动力学参数 $b$ 的函数

**图 2.22** a 使用文本中给出的参数绘制的 MOK 模型解析解，方程 (2.81) 和 (2.82)。MOK 参数 $\alpha = 0.0099$，TL 发光曲线具有一级特征。b 对于竞争陷阱浓度 $N_d = 10^{12}, 10^{10}, 10^8 \text{ cm}^{-3}$ 的三个值，绘制的解析 MOK 方程 (2.82)。$\alpha = 0.01, 0.5, 0.99$ 的值分别近似对应于 $b \simeq 1, b \simeq 1.5$ 和 $b \simeq 2$

图 2.22b 显示了针对三个不同的 $\alpha$ 值计算的 TL 发光曲线。$\alpha = n_0 / (n_0 + N_d)$ 的值在代码中根据 $n_0$ 和 $N_d$ 的值计算，因子 $g$ 根据 $g = 1/(N + N_d)$ 计算。图 2.22b 中的可变参数是竞争陷阱的浓度 $N_d$。随着 $N_d$ 的增加，$\alpha$ 的值减小，图 2.22b 中 TL 发光曲线的形状从二级动力学变为一级动力学。与之前的代码一样，方程 (2.81) 和 (2.82) 中出现的指数积分使用方程 (2.11) 进行近似。

图 2.22b 中的结果是当竞争者浓度占主导地位时一级动力学占优的一个例子。随着竞争者浓度 $N_d$ 的增加，TL 发光曲线的动力学趋向于 $b = 1$（另见 Pagonis and Kitis [5]）。

## 代码 2.16 MOK-TL 解析解的绘图

```python
# MOK 解析方程的绘图
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
kB, E, s, beta = 8.617e-5, 1, 1e12, 1
def nMOK(tmps):
    expint=kB*((273+tmps)**2.0)/E*\
    np.exp(-E/(kB*(273+tmps)))*(1-2*kB*(273+tmps)/E)
    Ft=np.exp(g*Nd*s/beta*expint)
    return alpha*Nd/(Ft-alpha)
def TLMOK(tmps):
    expint=kB*((273+tmps)**2.0)/E*\
    np.exp(-E/(kB*(273+tmps)))*(1-2*kB*(273+tmps)/E)
    Ft=np.exp(g*Nd*s/beta*expint)
    return g*(Nd**2.0)*alpha*s*np.exp(-E/(kB*(273+tmps)))*\
    Ft/((Ft-alpha)**2.0)
tims= range(25,160)
temps=[beta*tim for tim in tims]
n10, N1, Nd= 1e10 ,1e10, 1e12
alpha, g =n10/(n10+Nd), 1/(N1+Nd)
plt.subplot(1, 2, 1)
plt.plot(temps,[nMOK(x) for x in temps],'o',label='n(t)')
plt.plot(temps,[30*TLMOK(x) for x in temps],'+',
label='TL x30')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.title('(a)')
plt.ylabel('n(t) and TL (MOK)')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.text(25,.8e10,'MOK model')
plt.subplot(1,2, 2)
plt.plot(temps,[TLMOK(x) for x in temps],'+-',
label=r'$\alpha$=0.01')
n10, N1, Nd= 1e10 ,1e10, 1e10
alpha, g =n10/(n10+Nd), 1/(N1+Nd)
plt.plot(temps,[TLMOK(x) for x in temps],'^-',
label=r'$\alpha$=0.5')
n10, N1, Nd= 1e10 ,1e10, 1e8
alpha, g =n10/(n10+Nd), 1/(N1+Nd)
plt.plot(temps,[TLMOK(x) for x in temps],'o-',
label=r'$\alpha$=0.99')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.title('(b)')
```

plt.xlim(40,160)
plt.ylabel('TL [a.u.]')
plt.xlabel(r'Temperature T [$^{o}$C]')
plt.tight_layout()
plt.show()

在下一节中，我们将应用第二个主方程 (2.84) 来描述 TL、ITL、CW-OSL 和 LM-OSL 信号。

## 2.19 MOK-TL、MOK-ITL、MOK-CW 和 MOK-LM 方程

对于 TL 信号，激发速率为 $s \exp[-E/(k_BT)]$，第二个主方程 (2.84) 和无量纲函数 $F(t)$ 变为：

> **用于分析 TL 信号的 MOK-TL 方程**

$$I(T) = \frac{g N_d^2}{\beta} \frac{\alpha s \exp[-E/(k_BT)] F(T)}{[F(T) - \alpha]^2} \quad (2.86)$$

$$F(T) = \exp\left\{g N_d \frac{s}{\beta} \frac{k T^2}{E} \exp\left[-\frac{E}{kT}\right] \left(1 - \frac{2kT}{E}\right)\right\} \quad (2.87)$$

我们将解析方程 (2.86) 称为 *MOK-TL* 方程。

对于 ITL 信号，我们在前一章中看到，激发速率 $p(t) = s \exp[-E/(kT_{ISO})]$，其中 $T_{ISO}$ 是 ITL 实验期间的恒定温度。对于 ITL 实验，我们得到 *MOK-ITL* 方程：

> **用于分析 ITL 信号的 MOK-ITL 方程**

$$I(t) = g N_d^2 \frac{\alpha s \exp[-E/(kT_{ISO})] F(t)}{[F(t) - \alpha]^2} \quad (2.88)$$

$$F(t) = \exp\{g N_d s \exp[-E/(kT_{ISO})] t\} \quad (2.89)$$

对于 CW-OSL 或 CW-IRSL 信号，激发速率 $p(t) = \sigma I = \lambda$，其中 $\sigma$ (cm$^2$) 代表 CW-OSL 过程的光学截面，$I$ (photons cm$^{-2}$ s$^{-1}$) 代表光子通量。对于 CW 实验，我们得到 *MOK-CW 方程*：

> **用于 CW-OSL/CW-IRSL 信号的 MOK-CW 方程**

$$I(t) = g N_d^2 \frac{\alpha \lambda F(t)}{[F(t) - \alpha]^2} \quad (2.90)$$

$$F(t) = \exp \{g N_d \lambda t\} \quad (2.91)$$

对于 LM-OSL 或 LM-IRSL 信号，激发速率 $p(t) = \sigma I t / P = \lambda t / P$，我们得到 *MOK-LM 方程*：

> **用于 LM-OSL/LM-IRSL 信号的 MOK-LM 方程**

$$I(t) = g N_d^2 \frac{\alpha \lambda t F(t) / P}{[F(t) - \alpha]^2} \quad (2.92)$$

$$F(t) = \exp \left\{ g N_d \frac{\lambda t^2}{2P} \right\} \quad (2.93)$$

其中 $P$ 是总激发时间。

表 2.5 总结了本节中用于分析发光信号的 MOK 方程。这些解析方程是在 *离域混合级动力学模型* 内开发的。

**表 2.5** 用于分析 TL、ITL、CW-OSL 和 LM-OSL 信号的混合级动力学 MOK 方程表。本表中的方程指的是本章描述的 *离域* MOK 模型

| 信号类型 | 方程 | 激发速率 $p(t)$ (s$^{-1}$) | 参数 |
| :--- | :--- | :--- | :--- |
| TL | **MOK-TL** 方程 (2.86) | $s \exp\{-E/(kT)\}$ | $g, \alpha, N_d$ |
| ITL | **MOK-ITL** 方程 (2.88) | $s \exp\{-E/(kT_{ISO})\}$ | $g, \alpha, N_d$ |
| CW-OSL/CW-IRSL | **MOK-CW** 方程 (2.90) | $\sigma I = \lambda$ | $g, \alpha, N_d$ |
| LM-OSL/LM-IRSL | **MOK-LM** 方程 (2.92) | $p(t) = \sigma I t / P = \lambda t / P$ | $g, \alpha, N_d$ |

在本章中，我们通过假设这些信号源于涉及导带和价带的离域跃迁，为分析和建模热激发信号建立了必要的理论背景。在下一章中，我们将把这些理论考虑和模型应用于 TL 信号的计算机化分析。

## 2.20 分析 TL 数据的推荐方案

我们建议在研究新型剂量测量材料的 TL 特性时遵循以下步骤。

- 1. *初始上升法。* 当存在孤立的 TL 峰时，应用初始上升法获取活化能 $E$。根据经验，最大强度位于 $100^\circ\text{C}$ 附近的一级 TL 峰的能量值可能约为 $E = 1\text{ eV}$，而 $300^\circ\text{C}$ 附近的峰的能量可能约为 $E = 1.4\text{ eV}$。如果初始上升法得出的值远高于或远低于这些值，则需要进一步的数据分析。
- 2. *使用几种不同的加热速率测量 TL 信号，并应用可变加热速率法。* 正如本章所讨论的，对使用几种不同加热速率获得的 TL 数据进行分析，可用于估算每个陷阱的活化能 $E$ 和频率因子 $s$。重要的是，使用至少四种不同的加热速率（最好是低于 $10\text{ K/s}$ 的低加热速率）重复 $E$、$s$ 分析，以避免与 TL 设备的加热元件产生热接触问题。然后，将这些 $E$、$s$ 值与其他方法获得的最佳拟合参数进行比较，并评估结果是否彼此一致。
- 3. *部分热清洗分析。* 这也称为 $T_{\text{max}} - T_{\text{STOP}}$ 和 $E - T_{\text{STOP}}$ 分析方法。在该方法最简单的变体中，通过以下步骤对 TL 发光曲线进行部分热清洗：(a) 将辐照样品加热到低于最大 TL 强度温度 $T_{\text{max}}$ 的温度 $T_{\text{STOP}}$，(b) 测量 TL 发光曲线，以及 (c) 对此部分 TL 发光曲线应用初始上升法。此多步骤过程必须重复多次，以获得 $T_{\text{max}} - T_{\text{STOP}}$ 图和相应的 $E - T_{\text{STOP}}$ 图。有关此方法及其变体的详细讨论，请参阅 McKeever 的著作 [28]。
- 4. *TL 剂量响应。* 测量几种辐照剂量下的 TL 信号，在线性坐标和双对数坐标上绘制 TL 剂量响应 $TL(D)$，以测试超线性行为。

如果剂量响应曲线不包含超线性行为区域，则使用以下几种可能的拟合函数之一拟合响应曲线：饱和指数、双饱和指数以及本书第 14-15 章描述的 Pagonis-Kitis-Chen (PKC) 方程。如果剂量响应包含超线性行为区域，则使用解析的 PKC-超线性 (PKC-S) 方程拟合响应曲线。

- 5. *峰动力学分析。* 测量几种辐照剂量下的 *TL* 信号，并检查发光曲线中各个峰的形状。如果形状随辐照剂量没有显著变化，则表明是一级动力学。如果各个峰的最大值随辐照剂量没有显著移动，则提供了一级动力学的进一步证据。使用计算机化发光曲线去卷积 (CGCD) 对 TL 发光曲线进行去卷积，并获得最佳拟合参数。

重要的是，对在不同剂量下测量的更多 TL 发光曲线重复 CGCD 过程。然后比较从不同剂量获得的最佳拟合参数，并评估不同剂量的结果是否彼此一致。

- 6. *等温衰减实验。* 这是一种有价值的分析方法，可以帮助识别单个等温分量，这些分量可能与 TL 信号中的特定峰相关。此类实验还有助于区分离域能量跃迁和局域性质的跃迁。有关使用等温实验获取发光过程性质信息的详细最新示例，请参阅 Kitis 等人的实验工作 [11]。

## 参考文献

- 1. G. Kitis, N.D. Vlachos, General semi-analytical expressions for TL, OSL and other luminescence stimulation modes derived from the OTOR model using the Lambert W-function. Radiat. Meas. **48**, 47–54 (2013)
- 2. R. Johansson, *Numerical Python. Scientific Computing and Data Science Applications with Numpy, SciPy and Matplotlib* (Apress, Berkeley, CA, 2019)
- 3. J.T. Randall, M.H.F. Wilkins, Phosphorescence and electron traps. I. The study of trap distributions, in *Proceedings of the Royal Society of London A: Mathematical, Physical and Engineering Sciences*, vol. 184(999), pp. 366–389 (1945)
- 4. R. Chen, V. Pagonis, *Thermally and Optically Stimulated Luminescence: A Simulation Approach* (Wiley, Chichester, 2011)
- 5. V. Pagonis, G. Kitis, Prevalence of first-order kinetics in thermoluminescence materials: an explanation based on multiple competition processes. Physica Status Solidi B **249**, 1590–1601 (2012)
- 6. V. Pagonis, N. Brown, G.S. Polymeris, G. Kitis, Comprehensive analysis of thermoluminescence signals in Mg4BO7: Dy, Na dosimeter. J. Lumin. **213**, 334–342 (2019)
- 7. G.F.J. Garlick, A.F. Gibson, The electron trap mechanism of luminescence in sulphide and silicate phosphors. Proc. Phys. Soc. **60**, 574–590 (1948)
- 8. C.M. Sunta, W.E.F. Ayta, J.F.D. Chubaci, S. Watanabe, A critical look at the kinetic models of thermoluminescence: I. first-order kinetics. J. Phys. D: Appl. Phys. **34**(17), 2690–2698 (2001)
- 9. C.M. Sunta, W.E.F. Ayta, J.F.D. Chubaci, S. Watanabe, A critical look at the kinetic models of thermoluminescence II. non-first order kinetics. J. Phys. D: Appl. Phys. **38**(1), 95–102 (2004)
- 10. R. Chen, S.W.S. McKeever, *Theory of Thermoluminescence and Related Phenomena* (World Scientific, Singapore, 1997)

## 2 来自离域跃迁的热释光：模型

11. G. Kitis, G.S. Polymeris, I.K. Sfampa, M. Prokic, N. Meriç, V. Pagonis, Mg4BO7: Dy, Na 和 Li4BO7:Cu 剂量计中热释光的快速等温衰减。Radiat. Meas. **84**, 15–25 (2016)
12. R. Chen, J.L. Lawless, V. Pagonis, 论评估热释光峰活化能的各种升温速率法。Radiat. Meas. **150** (2022)
13. C.E. May, J.A. Partridge, α辐照碱金属卤化物的热释光动力学。J. Chem. Phys. **40**(5), 1401–1409 (1964)
14. M S Rasheedy, 论热释光辉光峰的通用级动力学。J. Phys.: Condens. Matter **5**, 633–636 (1993)
15. A. Halperin, A.A. Branner, 从辉光曲线评估热活化能。Phys. Rev. **117**, 408–415 (1960)
16. R. Chen, 具有通用级动力学的辉光曲线。J. Electrochem. Soc. **116**, 1254 (1969)
17. R. Chen, 论从辉光曲线计算活化能和频率因子。J. Appl. Phys. **40**, 570–585 (1969)
18. L.L. Singh, R.K. Gartia, OTOR/GOT 微分方程简化形式的理论推导。Radiat. Meas. **59**, 160–164 (2013)
19. R.M. Corless, G.H. Gonnet, D.G.E. Hare, D.J. Jerey, D.E. Knuth, 论朗伯W函数。Adv. Comput. Math. **5**, 329–359 (1996)
20. R.M. Corless, D.J. Jerey, D.E. Knuth, 载于*国际符号与代数计算研讨会论文集*。朗伯W函数的一个级数展开 (ISSAC, 1997), pp. 133–140
21. G. Kitis, G.S. Polymeris, V. Pagonis, 受激发光发射：从唯象模型到主解析方程。Appl. Radiat. Isotop. **153**(2019)
22. R. Chen, N. Kristianpoller, Z. Davidson, R. Visocekas, 热激发过程中的一级和二级混合动力学。J. Lumin. **23**, 293–303 (1981)
23. G. Kitis, C. Furetta, V. Pagonis, 光释光的混合级动力学模型。Mod. Phys. Lett. B **23**(27), 3191–3207 (2009)
24. J.M. Gómez-Ros, G. Kitis, 使用混合和通用级动力学的计算机化辉光曲线解卷积。Radiat. Prot. Dosim. **101**, 47–52 (2002)
25. G. Kitis, J.M. Gómez-Ros, 用于混合级动力学和连续陷阱分布的辉光曲线解卷积函数。Nucl. Instrum. Methods A **440**(440), 224–231 (1999)
26. D. Yossian, Y.S. Horowitz, 混合级和通用级动力学在合成辉光峰及LiF:Mg, Ti (TLD-100) 峰5中的应用。Radiat. Meas. **27**(3), 465–471 (1997)
27. V. Pagonis, G. Kitis, C. Furetta, *热释光数值与实践练习* (Springer Science & Business Media, 2006)
28. S.W.S. McKeever, *固体热释光* (Cambridge University Press, 1985)

## 第3章
## 来自离域跃迁的热释光信号：数据分析

### 3.1 引言

在本章中，我们将前一章讨论的模型和解析方程应用于几种剂量测定材料的实验热释光辉光曲线。
在第3.2节中，我们介绍计算机化辉光曲线解卷积（CGCD）的一般原理和数学方面。概述了文献中可用于热释光信号CGCD分析的各种现有软件包。随后在第3.3节介绍了各种CGCD方程及其变换等效形式。本章中的CGCD示例基于Python中的`optimize`包和`curve_fit()`函数，这将在第3.4节中讨论。
第3.5–3.6节包含使用FOK模型的解析Randall-Wilkins解（即原始FOK-TL方程及其变换等效形式）进行CGCD分析的示例。随后在第3.7–3.8节中，使用前一章开发的解析GOK-TL方程给出了类似的示例。
第3.9–3.10节包含使用通用单陷阱（GOT）模型的解析解（即KV-TL方程及其变换等效形式）进行CGCD分析的示例。第3.11–3.12节讨论了使用混合级动力学（MOK）对单峰热释光辉光曲线进行CGCD。
第3.13–3.14节展示了使用变换后的KV-TL和变换后的GOK-TL方程，对剂量测定材料LiB4O7:Cu,In (LBO) 的双峰实验热释光数据进行CGCD的示例。
本章最后在第3.15–3.16节给出了更复杂的CGCD示例，使用变换后的KV-TL和变换后的GOK-TL方程，分析常用剂量测定材料LiF (TLD-700) 的9峰热释光辉光曲线。
图3.1展示了本章讨论的离域跃迁模型及其相应解析方程的概览。

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2022
V. Pagonis, *Luminescence Signal Analysis Using Python*,
https://doi.org/10.1007/978-3-030-96798-7_3

图3.1 本章讨论的模型及其相应解析方程概览。列出的模型有一级动力学（FOK）、通用单陷阱（GOT）、混合级动力学（MOK）和经验通用级动力学（GOK）。解析方程总结在表3.1中。

### 3.2 热释光辉光曲线解卷积导论

计算机化曲线拟合分析是热释光信号分析的重要组成部分，已经发展出多种复杂的CGCD技术。将复杂的辉光曲线解卷积为其各个辉光峰，广泛应用于剂量测定目的以及使用曲线拟合方法评估俘获参数 $E$ 和 $s$。

Chen 和 McKeever [1] 以及 Chen 和 Pagonis [2] 的著作总结了常用于分析多峰热释光辉光曲线的曲线拟合程序。他们强调了使用仔细测量的热释光辉光曲线的首要重要性，因为测量辉光曲线中的任何错误都可能导致计算机化程序得出错误结果。在一级Randall-Wilkins型数学表达式线性叠加的情况下，此类程序更有可能产生准确的结果。这些作者得出结论，使用特定理论模型的曲线拟合方法应极其谨慎地应用，并且在从良好的曲线拟合结果中得出结论时应格外小心。

Horowitz 和 Yossian [3] 在《辐射防护剂量学》杂志的特刊中对该主题进行了广泛而详细的综述。Bos 等人 [4] 在几篇重要论文中介绍了评估计算机程序分析辉光曲线能力的结果。他们的比较研究是在辉光曲线分析互比（GLOw Curve ANalysis INtercomparison, GLOCANIN）项目的框架内进行的。这些论文包含了对来自10个国家的11名参与者使用的13种不同计算机程序的分析结果，分析对象包括计算机生成的辉光曲线和实验测量的辉光曲线。互比项目集中在拟合优度、峰面积 $A$ 的确定、峰最大值温度 $T_m$ 以及俘获参数（即活化能 $E$ 和频率因子 $s$）上。

已经有多篇关于开发改进的热释光解卷积程序的出版物（例如参见 Peng 等人 [5]，Chung 等人 [6–8]，Puchalska 等人 [9]，Pagonis 等人 [10]）。两个基于Microsoft Windows的开放访问软件接口是 *GlowFit* 和 *TLanal*。*GlowFit* 可用于解卷积一级动力学热释光辉光曲线，使用最小二乘Levenberg–Marquardt算法。其图形界面使得在拟合峰参数到辉光曲线的初始阶段（参数初始化）和最终阶段（手动调整）能够轻松直观地操作辉光峰。该程序可从网络免费下载。*GlowFit* 的主要优势在于能够解析由强烈重叠峰组成的复杂热释光辉光曲线，例如在重掺杂LiF:Mg,Ti (MTT) 探测器中观察到的曲线。这种解析主要通过设置约束或固定选定参数来实现。拟合参数的初始值放在所谓的模式文件中（Puchalska 等人 [9]）。

*TLanal* 也是一个基于Windows的程序，可用于一种热释光材料（LiF）、一种热释光读出器、各种辐射照射以及各种加热曲线（Chung 等人 [6–8]）。Afouxenidis 等人 [11] 开发了一个基于Windows Excel电子表格的通用热释光和光释光数据CGCD程序。最近，Peng 等人 [12] 开发的R包 *tgcd* 中实现了几个用R编写的CGCD代码。

复杂热释光辉光曲线的分析之所以复杂，是因为重叠峰的确切数量未知。CGCD技术首先通过使用众所周知的 $T_{max} - T_{stop}$ 和 $E - T_{stop}$ 技术（例如参见 McKeever 的书 [13]）从实验上确定辉光曲线中存在的辉光峰数量。让我们用 $f(T)$ 表示单个辉光峰的数学函数。在一级峰的情况下，涉及三个参数，即活化能 $E$、频率因子 $s$ 和俘获载流子的初始浓度 $n_0$。如果我们处理的是归一化到最大峰强度的一级峰，则两个参数 $E$ 和 $s$ 就足以完全描述该峰。二级峰的情况类似，需要三个参数来定义辉光峰。在混合级和通用级峰的情况下，需要一个额外的参数，前者是混合级动力学参数 $\alpha$，后者是通用动力学级数 $b$。这些模型参数和相应的解析热释光方程总结在表3.1中。

当涉及多个辉光峰时，辉光曲线可以写成$$I(T) = \sum_{i=1}^{p} \alpha_i f_i(T), \quad (3.1)$$

其中 $\alpha_i$ 是缩放因子，$f_i(T)$ 是为描述各个发光峰（一级、二级、通用级或混合级）而选择的数学函数，$p$ 是发光曲线中的峰数。因此，当涉及 $p$ 个一级峰时，需要 $3p$ 个参数；而如果各个峰是通用级或混合级，则应考虑 $4p$ 个参数。曲线拟合的过程包括：首先猜测参数，使用公式 (3.1) 计算 $I(T)$，并将其与实验曲线进行比较。然后调整参数，使实验曲线与计算曲线之间的差异最小化。

一种流行的方法是 Levenberg-Marquardt 非线性最小二乘拟合。最小二乘拟合过程最小化目标函数：

$$f = \sum_{i=1}^{n} \left( y_i^{expt} - y_i^{fit} \right)^2, \quad i = 1 \dots n \quad (3.2)$$

其中 $y_i^{expt}$ 和 $y_i^{fit}$ 分别是第 $i$ 个实验点和拟合值，$n$ 是数据点的数量。当已知实验数据点的权重时，可以使用“卡方”函数代替：

$$\chi^2 = \sum_{i=1}^{n} \left( \frac{y_i^{expt} - y_i^{fit}}{w_i} \right)^2$$

其中 $w_i$ 是权重参数。

在 CGCD 最小化目标函数过程的最后，人们希望评估拟合优度。由于数据点存在随机变化，不能期望目标函数最终为零。方程对数据的拟合优度通常用品质因子（FOM）表示，其定义如下（Balian 和 Eddy [14]）：

$$FOM = \frac{\sum_{i=1}^{n} | y_i^{expt} - y_i^{fit} |}{\sum_{i=1}^{n} | y_i^{expt} |}, \quad i = 1 \dots n \quad (3.3)$$

其中 $y_i^{expt}$ 和 $y_i^{fit}$ 的定义如上。由于 $FOM$ 通过曲线下的积分进行归一化，因此可以比较不同发光曲线的拟合优度。当 $FOM$ 为百分之几时，拟合被认为是可接受的。

显然，人们希望获得目标函数的*全局最小值*，以获得最佳的参数集。不幸的是，这类非线性函数通常有许多*局部最小值*，实际上所有最小化方法都会导致一个不一定是全局最小值的局部最小值。人们使用各种各样的方法来进行这种最小化，并增加接近全局最小值的概率，即使参数集的初始猜测与最终最优值相差甚远。其中一些方法包括最速下降法、牛顿法、拟牛顿法、模拟退火和禁忌搜索（Battiti 等 [15]）以及遗传算法（Adamiec 等 [16, 17]）。关于使用几种不同算法分析 TR-IRSL 信号的示例，请参见 Pagonis 等 [18]。

## 3.3 CGCD 方程及其变换等效形式

在本章中，我们将使用上一章研究的四种离域跃迁模型的 TL 解析方程，即 FOK、GOT、MOK 和 GOK 模型。表 3.1 总结了常用于分析 TL 峰的 CGCD 方程。

对于这些模型中的每一个，我们都开发了两种类型的 Python 代码，分别基于模型中的原始方程及其变换版本。在 TL 文献的早期，研究人员试图通过用可以直接从实验数据评估的等效参数替换原始变量来变换原始解析方程。这种变换解析方程的想法首先由 Podgorsak 等 [19] 应用于使用双曲加热函数推导的一级动力学 TL 表达式。该研究领域的下一个重大进展由 Kitis 等 [20] 取得，他们在线性加热函数下为一级、二级和通用级动力学开发了变换方程。在后来的工作中，Kitis 和 Gómez-Ros [21] 以及 Gómez-Ros 和 Kitis [22] 为混合级动力学和连续陷阱分布开发了变换方程。Kitis 等 [23] 的额外工作为指数加热函数开发了相应的变换方程。在 OSL 领域，Kitis 和 Pagonis [24] 为 LM-OSL 信号开发了方程。最近，Sadek 等 [25] 变换了从 GOT 模型推导出的解析 KV-TL 表达式，而 Kitis 和 Pagonis [26] 在 EST 模型中开发了变换的解析表达式，用于从陷阱激发态的量子隧穿复合过程（参见本书第 4 章）。

在这些模型中开发变换方程的通用方法在 Kitis 等 [27] 的综述论文中有详细描述。TL 变换基于将方程中的两个变量替换为两个新变量，这两个新变量可以直接从实验数据估计。具体来说，TL 方程中被捕获电子的初始浓度 $n_0$ 和频率因子 $s$ 被最大强度 $I_m$ 和相应的温度 $T_m$ 替换。对于 LM-OSL 信号，光学激发常数 $\lambda$ 将被最大 LM-OSL 信号出现的时间 $t_m$ 替换。

在作者看来，应尽可能避免使用表 3.1 中列出的经验 GOK 方程，因为这些参数没有从动力学模型推导出的直接物理意义。相比之下，该表中的其余方程具有直接的物理意义，应代替（或补充）GOK 方程用于实验数据分析。

表 3.1 本章开发的用于 TL 信号 CGCD 分析的解析方程及其变换版本表。这些指的是 TL 的*离域*模型

| 模型 | 解析 TL 方程 | 参数 |
| :--- | :--- | :--- |
| FOK | **FOK-TL 方程 (3.5)** | $E, s, A$ |
| FOK | **变换后的 FOK-TL 方程 (3.6)** | $E, T_m, I_m$ |
| GOT | **KV-TL 方程 (3.19)** | $E, c, s', A$ |
| GOT | **变换后的 KV-TL 方程 (3.22)** | $E, R, T_m, I_m$ |
| MOK | **MOK-TL 方程 (3.29)** | $E, \alpha, s', A$ |
| MOK | **变换后的 MOK-TL 方程 (3.34)** | $E, \alpha, T_m, I_m$ |
| GOK | **GOK-TL 方程 (3.9)** | $E, b, s', A$ |
| GOK | **变换后的 GOK-TL 方程 (3.10)** | $E, b, T_m, I_m$ |

## 3.4 使用 Python 包 Optimize 和函数 Curve_fit()

在本章中，我们使用 Python 中的 `optimize` 包对 TL 发光曲线进行 CGCD 分析。具体来说，我们将导入并使用 `curve_fit()` 函数，形式如下：
`params, cov = scipy.optimize.curve_fit(f, xdata, ydata, p0, bounds)`
这里 `f` 是用于拟合数据（`xdata`, `ydata`）的解析函数。数组 `p0` 包含参数的初始猜测值，选项 `bounds` 指定参数的下限和上限 `bounds = (lowerbounds, higherbounds)`。

`curve_fit()` 函数的输出有两个组成部分：`params` 和 `cov`。第一个组成部分是数组 `params`，它包含参数的最优值，使得从 `f(xdata, *params) - ydata` 计算的残差平方和最小化。这里 `*params` 用于传递在 `optimize.curve_fit()` 函数中获得的拟合参数数组。

`curve_fit()` 函数输出的第二个参数是 `cov`，它是一个二维数组，包含最佳拟合参数 `params` 的估计协方差。`cov` 的对角线元素提供了最佳拟合估计参数的方差 $\sigma^2$，可以使用 Python 命令 `diag(cov)` 计算。为了计算参数的一个标准差不确定度（$1\sigma$）而不是方差 $\sigma^2$，我们计算数组 `np.sqrt(np.diag(cov))`。

在本章的 Python 代码中，残差使用差值 `f(xdata, *params) - ydata` 计算。如上一节所述，对于未加权数据，要最小化的量是残差平方和 $f$；对于加权数据，则是卡方参数 $\chi^2$。

在应用CGCD分析方法时，应记住最佳拟合过程的解并非唯一，通常存在无限多种参数组合可以实现非常好的拟合。此外，CGCD过程的结果在许多情况下会受到参数初始值选择的强烈影响。

这些都是优化函数中众所周知的标准问题，当然并非发光数据分析所独有。强烈建议研究人员使用多种不同方法来评估表征发光信号的最佳参数，而不仅仅是使用单一的拟合方法。通过对同一样品的不同实验结果使用多种不同的分析方法进行分析，可以更好地理解并确信最佳拟合参数以及潜在的发光过程。

## 3.5 使用原始FOK-TL（Randall-Wilkins）方程进行CGCD

在上一章中，我们看到了Randall-Wilkins（R-W）方程对一级动力学的解，该解被称为FOK-TL方程：

$$I_{TL}(T) = n_0 s \exp \left[ -\frac{E}{kT} \right] \exp \left\{ -\frac{s k T^2}{\beta E} \exp \left[ -\frac{E}{kT} \right] \left( 1 - \frac{2kT}{E} \right) \right\} \quad (3.4)$$

为了进行CGCD分析，我们引入参数 $A = n_0 s$，得到：

> **用于一级TL峰CGCD的FOK-TL方程**

$$I_{TL}(T) = A \exp \left[ -\frac{E}{kT} \right] \exp \left\{ -\frac{s k T^2}{\beta E} \exp \left[ -\frac{E}{kT} \right] \left( 1 - \frac{2kT}{E} \right) \right\} \quad (3.5)$$

该CGCD方程中的三个独立拟合参数是 $E$ (eV)、比例因子 $A$ 和频率因子 $s$ ($s^{-1}$)。

代码3.1实现了用于CGCD分析的FOK-TL方程。该代码导入并使用了SciPy包中的 `optimize` 模块和 `curve_fit()` 函数。来自 `prettytable` 包的 `PrettyTable()` 函数用于格式化和打印最小二乘拟合结果的表格。图3.2显示了之前在第3.2节中提到的GLOCANIN项目中的参考辉光曲线#1的解卷积结果（Bos等人[4]）。该模拟数据通过除以最大TL强度进行了归一化，以帮助最小二乘拟合程序达到最小值。最小二乘拟合程序的起始值 $A$、$s$、$E$ 包含在参数 `inis` 中。

最佳拟合激活能为 $E = (1.183 \pm 3 \times 10^{-6})$ eV，在预期值 $E = 1.182$ eV 的 $\sim 0.08\%$ 范围内。FOM=0.003 %，表明与该模拟TL峰的拟合极佳。其余最佳拟合参数为 $s = 9.8 \times 10^{10}$ s$^{-1}$，$A = 3.6 \times 10^{12}$ a.u.。Bos等人[4]在该模拟辉光曲线论文中使用的原始频率因子值为 $s = 8.05 \times 10^{10}$ s$^{-1}$，与 $s$ 的最佳拟合值非常接近。

最佳拟合的残差 $y_i^{expt} - y_i^{fit}$ 被计算并绘制在数据下方。

### 代码3.1 使用FOK-TL方程解卷积Glocanin TL

```python
# 使用原始FOK-TL方程解卷积Glocanin TL
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
from prettytable import PrettyTable
data = np.loadtxt('glocanin1.txt')
x_data,y_data = data[:, 0], data[:, 1]/max(data[:, 1])
kB, beta= 8.617e-5, 1
# 用于计算FOK-TL (R-W)方程的函数
def TLFOK(T,A,s,E):
    expint=kB*(T**2.0)/(beta*E)*\
           np.exp(-E/(kB*T))*(1-2*kB*T)/E
    return A*np.exp(-E/(kB*T))*np.exp(-(s)*expint)
inis=([1e15,1e10,1])  # 拟合的起始值 (A, s, E)
# 寻找最优参数
params, cov=optimize.curve_fit(TLFOK,x_data,y_data,inis)
# params 是参数的最佳拟合值
# cov 是最佳拟合参数的协方差
plt.subplot(2,1, 1)
plt.scatter(x_data, y_data, label='Glocanin TL #1')
plt.plot(x_data, TLFOK(x_data, *params),
         c='r',linewidth=3, label='FOK-TL equation')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [K]')
plt.xlim(375,550)
plt.subplot(2,1, 2)
plt.plot(x_data,TLFOK(x_data, *params)-\
         y_data,c='r',linewidth=2,label='Residuals')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Residuals')
plt.xlabel(r'Temperature T [K]')
plt.xlim(375,550)
plt.ylim(-0.0001,.0001)
plt.tight_layout()
A=format(params[0],"10.1E")
dA = format(np.sqrt(cov[0][0]),"10.1E")
s=format(params[1],"10.1E")
ds = format(np.sqrt(cov[1][1]),"10.1E")
E=round(params[2],3)
dE = round(np.sqrt(cov[2][2]),7)
res=TLFOK(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),3)
myTable = PrettyTable([ "A", "s (s^-1)", "ds", "E(eV)", "dE"])
myTable.add_row([A,s,ds,E,dE])
print('FOM=',FOM, ' %')
print(myTable)
plt.show()
```

FOM= 0.003 %

|   A   | s (s^-1)  |    ds     | E(eV)  |  dE   |
|-------|-----------|-----------|--------|-------|
| 3.6E+12 | 9.8E+10 | 7.6E+06 | 1.183 | 3e-06 |

图3.2 使用FOK-TL解卷积方程(3.5)（R-W方程）对包含单个峰的模拟TL数据进行解卷积。数据来自GLOCANIN互比项目中的参考辉光曲线#1（Bos等人[4]）

## 3.6 使用变换后的FOK-TL方程进行CGCD

Kitis等人[20]得到了以下*变换后的FOK-TL*（R-W）方程，该方程对于遵循一级动力学的TL信号的CGCD分析非常有用。如上所述，方程(3.5)中的参数 $s$ 和 $n_0$ 被最大TL强度 $I_m$ 和相应的温度 $T_m$ 所取代。用于CGCD分析的变换后的FOK-TL方程为：

> **用于TL峰CGCD的变换后的FOK-TL方程**

$$I_{TL}(T) = I_m \exp \left\{ 1 + \frac{E}{kT} B - \frac{T^2}{T_m^2} \left( 1 - \frac{2kT}{E} \right) \exp \left[ \frac{E}{kT} B \right] - \frac{2kT_m}{E} \right\}$$ (3.6)

$$B = (T - T_m) / T_m$$ (3.7)

该CGCD方程中的三个独立拟合参数是 $E$、$T_m$、$I_m$。然而，$T_m$ 和 $I_m$ 可以从实验数据中估算。注意，频率因子 $s$ 在此变换后的方程中不出现。

代码3.2实现了用于CGCD分析的变换后的FOK-TL方程(3.6)。数据来自GLOCANIN项目的参考辉光曲线#1，该曲线在上一节中也使用原始FOK-TL方程进行了分析（Bos等人[4]）。数据再次通过除以最大TL强度进行了归一化，以帮助最小二乘拟合程序达到最小值。在此示例中，$T_m$ 和 $I_m$ 的值是从实验数据中评估的，能量 $E$ 是最小二乘过程中的唯一可变参数。然而，如果需要最大灵活性（或存在多个峰），则可以轻松更改此代码，使 $T_m$ 和 $I_m$ 的值也被视为拟合参数。我们将在本章后面介绍这样一个示例。

结果显示，激活能 $E = (1.176 \pm 0.001) \text{ eV}$，在预期值 $E = 1.182 \text{ eV}$ 的 ~0.5% 范围内。FOM=1.6 %，表明与该模拟TL峰的拟合非常好。最佳拟合的残差 $y_i^{expt} - y_i^{fit}$ 被计算并用于计算FOM。代码3.2的图形输出未在此处显示，因为它与图3.2相同。

### 代码3.2 使用变换后的FOK-TL方程解卷积Glocanin TL

```python
# 使用变换后的FOK-TL方程解卷积Glocanin TL
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
from prettytable import PrettyTable
data = np.loadtxt('glocanin1.txt')
x_data,y_data = data[:, 0], data[:, 1]/max(data[:, 1])
kB, beta= 8.617e-5, 1
imax=max(y_data)
Tmax=x_data[np.argmax(y_data)]
def TLFOK(T,E):
    return imax*np.exp(1+(E/(kB*T))*((T-Tmax)/Tmax)-\
    (T**2/Tmax**2)*(1-2*kB*T/E)*np.exp((E/(kB*T))*\
    ((T-Tmax)/Tmax))-2*kB*Tmax/E)
params, cov=optimize.curve_fit(TLFOK,x_data,y_data,(1))
E=round(params[0],3)
dE = round(np.sqrt(cov[0][0]),4)
res=TLFOK(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable = PrettyTable([ "E(eV)","dE","FOM(%)"])
myTable.add_row([E,dE,FOM])
print(myTable)
```

| E(eV) | dE | FOM(%) |
|-------|------|--------|
| 1.176 | 0.0012 | 1.57 |

## 3.7 使用原始GOK-TL方程进行CGCD

上一章讨论了原始GOK方程的以下解：

$$I(T) = n_0 c s \exp(-E/kT)$$
$$\left[1 + (b-1) \frac{s}{\beta} c \frac{k T^2}{E} \exp\left[-\frac{E}{kT}\right] \left(1 - \frac{2kT}{E}\right)\right]^{-b/(b-1)}$$
(3.8)

其中 $c = (n_0/N)^{b-1}$ 是一个无量纲常数。我们现在引入两个新的拟合参数 $A = n_0 c s$（单位为 a.u.）和 $s' = s c$（单位为 $s^{-1}$），以获得以下用于TL信号CGCD的GOK-TL方程：

## 用于TL信号CGCD的GOK-TL方程

$$I(T) = A e^{-E/kT} \left[ 1 + s' (b-1) \frac{k T^2}{\beta E} \exp \left[ -\frac{E}{kT} \right] \left( 1 - \frac{2kT}{E} \right) \right]^{-b/(b-1)}$$ (3.9)

该方程中的拟合参数是能量 $E$、有效频率因子 $s'$ ($s^{-1}$)、缩放因子 $A$ 和无量纲动力学级数 $b$。代码 3.3 展示了将此 CGCD 方程应用于先前分析的 GLOCANIN TL 发光曲线。代码 3.3 的图形输出未在此处显示，因为它与图 3.2 相同。

在代码 3.3 中，我们通过选项 bounds= (lowerbounds, higherbounds) 指定参数的上下界来约束拟合参数的值。

结果显示，活化能 $E = (1.1796 \pm 2 \times 10^{-6})$ eV，这几乎完全等于预期值 $E = 1.182$ eV。FOM=0.2 %，表明与该模拟TL峰拟合极佳。其余最佳拟合参数为 $s' = 9.1 \times 10^{10}$ $s^{-1}$，$A = 3.4 \times 10^{12}$ 和 $b = (1.00 \pm 10^{-6})$。

## 代码 3.3 使用GOK-TL方程对Glocanin TL进行解卷积

```python
# Deconvolution of Glocanin TL with original GOK-TL
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
from prettytable import PrettyTable
data = np.loadtxt('glocanin1.txt')
x_data,y_data = data[:, 0], data[:, 1]/max(data[:, 1])
kB, beta= 8.617e-5, 1
def TLGOK(T,A,sprime,E,b):
    expint=kB*(T**2.0)/(beta*E)*\
        np.exp(-E/(kB*T))*(1-2*kB*T)/E
    return A*np.exp(-E/(kB*T))*((1+sprime*(b-1)*expint)\
        **(-b/(b-1)) )
params, cov=optimize.curve_fit(TLGOK,x_data,y_data,([1,2e10,1.,\
    1.5]),bounds=((1e-10,1e8,1,1),(1e20,1e14,1.3,1.999)))
A=format(params[0],"10.1E")
dA = format(np.sqrt(cov[0][0]),"10.1E")
sprime=format(params[1],"10.1E")
E=round(params[2],4)
dE = round(np.sqrt(cov[2][2]),7)
b=round(params[3],5)
db = round(np.sqrt(cov[3][3]),7)
res=TLGOK(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable = PrettyTable([ "A","s' (s^-1)","E(eV)",\
"dE","b", "db"])
myTable.add_row([A,sprime,E,dE,b,db])
print("FOM=",FOM," %")
print(myTable)
```

FOM= 0.21  %

|      A      | s' (s^-1)   |    E(eV)    |      dE     |       b     |      db     |
|-------------|-------------|-------------|-------------|-------------|-------------|
|   3.4E+12   |   9.1E+10   |    1.1796   |   1.9e-06   |      1.0    |   1.5e-06   |

## 3.8 使用变换后的GOK-TL方程进行CGCD

Kitis 等人 ([20, 21]) 推导出以下变换后的GOK方程：

> **用于TL信号CGCD的变换后GOK-TL方程**

$$I(T) = I_m b^{\frac{b}{b-1}} e^u \left[ Z_m + (b-1) \left( 1 - \frac{2kT}{E} \right) \left( \frac{T^2}{T_m^2} e^u \right) \right]^{-\frac{b}{b-1}}$$ (3.10)

$$u = \frac{E}{kT} \frac{T - T_m}{T_m}$$ (3.11)

$$Z_m = 1 + (b-1) \frac{2kT_m}{E}$$ (3.12)

该表达式中的拟合参数是 $b$ 和 $E$，而参数 $T_m$、$I_m$ 可以从实验数据中估算。在此表达式中，$b$ 是TL过程的动力学级数，$I_m$ = 发光峰的最大强度（以每K计数或任意单位计），$T_m$ = 峰值最大处的温度（以K计）。该表达式的准确性已在模拟和实验发光曲线中被研究人员广泛测试，发现它可以准确描述一级、二级和一般级动力学的发光峰（Bos [20, 21, 28]）。

如前所述，从数学上讲，当 $b = 1$ 时，由于指数项 $b/(b-1)$ 的存在，方程 (3.10) 会发散。然而，即使在一级动力学的情况下，该方程也能给出可靠的结果，此时它得出的 $b$ 值非常接近 1。对于代码 3.4 中先前分析的 GLOCANIN TL 发光曲线示例，我们得到 $b = 1.0010 \pm 0.0001$，$E = (1.1828 \pm 7 \times 10^{-5})$ eV。

一旦确定了 $E$ 的值，我们就可以使用前一章讨论的一级动力学加热速率方程来评估原始的陷阱频率因子 $s$：

$$s = \frac{\beta E}{k_B T_m^2} \exp\left(\frac{E}{k_B T_m}\right) \quad (3.13)$$

将最佳拟合参数 $E$、$T_m = 496$ K 和加热速率 $\beta=1$ K/s 代入，我们发现 $s = 8.2 \times 10^{10}$ s$^{-1}$。Bos 等人 [4] 在该模拟发光曲线论文中使用的原始值几乎相同，$s = 8.05 \times 10^{10}$ s$^{-1}$。代码 3.4 的图形输出未在此处显示，因为它与图 3.2 相同。

## 代码 3.4 使用变换后的GOK-TL对Glocanin TL进行解卷积

```python
# Deconvolution of Glocanin TL #1 with transformed GOK
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('glocanin1.txt')
x_data,y_data = data[:, 0], data[:, 1]
y_data=y_data/max(y_data)
kB=8.617E-5
imax=max(y_data)
def GOK_func(T, Tmax,b, En):
    return imax* np.exp(En/(kB*T)*(T-Tmax)/Tmax*(b**\
    ((b/(b-1))))*((1+(b-1)*2*kBTmax/En+(b-1)*(1-2*kB*T/\
    En)*np.exp(En/(kB*T)*(T-Tmax)/Tmax*(T**2.0)/(Tmax**\
    2.0)))**(b/(1-b)))
params, cov=optimize.curve_fit(GOK_func,x_data,\
    y_data,bounds=((460,1.001,.7),(520,2.0,1.3)))
Tmax=params[0]
s=np.exp(params[2]/(kB*Tmax))*(params[2]/(kB*(Tmax**2.0)))
sf=format(s, "10.1E")
Tmax=format(params[0],"10.1E")
b=round(params[1],3)
E=round(params[2],4)
db = format(np.sqrt(cov[1][1]),"10.1E")
dE = format(np.sqrt(cov[2][2]),"10.1E")
res=GOK_func(x_data, *params)-y_data
FOM=round(100*np.sum(np.abs(res))/np.sum(y_data),2)
myTable = PrettyTable([ "b","db", "E(eV)","dE(eV)",\
    "s(s^-1)"])
myTable.add_row([b,db,E,dE,sf])
print("FOM=",FOM," %")
print(myTable)
```

FOM= 0.03  %

|    b     |    db    |  E (eV)  |  dE (eV) | s (s^-1) |
|----------|----------|----------|----------|----------|
|  1.001   | 1.1E-04  |  1.1828  | 7.8E-05  | 8.2E+10  |

## 3.9 使用原始KV-TL方程进行CGCD

在前一章中，我们看到了GOT模型的 *KV-TL方程*（Kitis 和 Vlachos [29]，他们的方程 16 和 36）：

$$I(T) = \frac{1}{\beta} \frac{N R}{(1-R)^2} \frac{s \exp[-E/(k_B T)]}{W[e^z] + W[e^z]^2} \quad (3.14)$$

$$z = \frac{1}{c} - \ln(c) + \frac{s}{(1-R)\beta} \int_{T_0}^T \exp[-\frac{E}{k T'}] dT' \quad (3.15)$$

$$c = \frac{n_0}{N} \frac{1-R}{R} \quad (3.16)$$

其中 $n_0$、$N$ 是被填充陷阱的初始浓度和总浓度，$c > 0$ 是一个无量纲正常数，$R = A_n/A_m$ 是GOT模型中的再俘获比。在这些解析方程中，$W$ 代表朗伯 $W$ 函数的正实数分支。事实上，我们提到过GOT模型存在第二个解，对应于 $R > 1$。本书不使用这第二个解。

如前一章所述，出于CGCD分析的目的，我们只需要关注 $W$ 的正实数分支，因为再俘获比 $R$ 在 $0 \le R < 1$ 范围内的值可以描述一级和二级动力学之间的任何形状。

我们现在需要将上述解析方程转换为适合CGCD分析的形式。我们引入变量

$$s' = \frac{s}{1-R} \quad (3.17)$$

$$A = \frac{1}{\beta} \frac{N R s}{(1-R)^2} \quad (3.18)$$

并通过用其近似解析形式替换指数TL积分，我们得到以下可用于CGCD TL分析的解析表达式：

> **用于CGCD的原始KV-TL方程 ($R < 1, c > 0$)**

$$I(T) = A \frac{\exp[-E / (k_B T)]}{W[e^z] + W[e^z]^2}$$ (3.19)

$$z = \frac{1}{c} - \ln(c) + s' \frac{k T^2}{\beta E} \exp \left[ -\frac{E}{k T} \right] \left( 1 - \frac{2kT}{E} \right)$$ (3.20)

这些CGCD方程中的四个独立拟合参数是 $E$、$c$、$s'$ 和 $A$。注意，新的频率参数 $s' = 1/ (1 - R) (s^{-1})$ 代表TL过程的有效频率因子。由于参数 $c$、$s'$、$A$ 包含了初始参数 $n_0$、$s$、$N$ 和 $R$ 的混合代数组合，因此无法从拟合过程中单独评估参数 $s$ 和 $R$。然而，通过拟合数据，我们可以获得 $E$（以eV为单位）的值、有效频率参数 $s'$（$s^{-1}$）的值、振幅 $A$（与实验数据的TL强度单位相同）以及无量纲量 $c$。

代码 3.5 实现了这些用于CGCD分析的方程，包含四个拟合参数 $E$、$s'$、$c$ 和 $A$。分析再次针对GLOCANIN项目的参考发光曲线 #1 进行，该曲线在前面的章节中已分析过。

当使用KV-TL作为拟合函数时，约束拟合参数的值非常重要，否则最小二乘拟合可能会产生物理上不合理的值。在此示例中，我们将 $A$ 的值约束在区间 ($10^8, 10^{15}$) 内，能量 $E$ (eV) 约束在区间 ($0.9, 1.3$) 内，常数 $c$ 约束在较宽的区间 ($10^{-4}, 10^4$) 内，频率因子 $s'$ 约束在区间 ($10^8, 10^{14}$) ($s^{-1}$) 内。算法中拟合参数的起始值为 $A=10^{10}$，$c=10$，$E=1$ eV 和 $s'=2\times10^9$ $s^{-1}$。代码使用了前一章讨论过的函数 `wrightomega()`。

结果显示，活化能 $E = (1.176 \pm 10^{-5})$ eV，在预期值 $E = 1.182$ eV 的约4%范围内。FOM=0.5 %，表明与该模拟TL数据拟合非常好。其余最佳拟合参数为 $s' = 6.9 \times 10^{10}$ $s^{-1}$，$A = 3.1 \times 10^8$ 和 $c = 9998.2$。最佳拟合的残差 $y_i^{expt} - y_i^{fit}$（此处未显示）约为实验TL强度的3%。

一旦确定了 $E$ 的值，我们就可以使用前一章讨论的一级动力学加热速率方程来评估原始的陷阱频率因子 $s$（它与 $s'$ 不同）：

> $$s = \frac{\beta E}{k_B T_m^2} \exp \left( \frac{E}{k_B T_m} \right)$$ (3.21)

将最佳拟合参数 $E = 1.176 \ eV$、$T_m = 496 \ K$ 和加热速率 $\beta=1 \ K/s$ 代入，我们得到 $s =1.5 \times 10^{10} \ s^{-1}$，这与 Bos 等人论文 [4] 中使用的原始值 $s = 8.05 \times 10^{10} \ s^{-1}$ 接近。代码 3.5 的图形输出未在此处显示，因为它与图 3.2 相同。

## 代码 3.5 使用 KV-TL 方程对 Gloca nin TL 进行解卷积

```python
# 使用 KV-TL 方程对 Gloca nin TL 进行解卷积
from scipy import optimize
import numpy as np
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
from scipy.special import wrightomega
data = np.loadtxt('glocanin1.txt')
x_data,y_data = data[:, 0], data[:, 1]/max( data[:, 1])
kB, beta= 8.617e-5, 1
def W_func(T,A,sprime, E, c):
    expint=kB*(T**2.0)/(beta*E)*np.exp(-E/(kB*T))*(1-2*kB*T/E)
    zTL=(1/c)-np.log(c)+(sprime*expint)
    lam=wrightomega(zTL)
    return A*np.exp(-E/(kB*T))/(lam+lam**2)
params, cov=optimize.curve_fit(W_func,x_data,y_data, ([1e10,2e9,\1.,10]),bounds=((1e8,1e8,.9,1e-4),(1e15,1e14,1.3,1e4)))
A=format(params[0],"10.1E")
sprime=format(params[1],"10.1E")
E=round(params[2],3)
c=round(params[3],1)
dA = format(np.sqrt(cov[0][0]),"10.1E")
dsprime = format(np.sqrt(cov[1][1]),"10.1E")
dE = round(np.sqrt(cov[2][2]),5)
dc = round(np.sqrt(cov[3][3]),1)
res=W_func(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),1)
myTable = PrettyTable()
myTable.add_row([ "A","dA", "s' (s^-1)","ds' (s^-1)"])
myTable.add_row([A,dA,sprime,dsprime])
myTable.add_row([" "]*4)
myTable.add_row(["E (eV)","dE(eV)","c","dc"])
myTable.add_row([E,dE,c,dc])
print("FOM=",FOM," %")
print(myTable)
```

```
FOM= 0.5 %
+----------+----------+----------+----------+
| Field 1  | Field 2  | Field 3  | Field 4  |
+----------+----------+----------+----------+
|    A     |    dA    | s' (s^-1)| ds' (s^-1)|
+----------+----------+----------+----------+
| 3.1E+08  | 7.4E-05  | 6.9E+10  | 3.2E-07  |
+----------+----------+----------+----------+
| E (eV) | dE(eV) | c | dc |
|---|---|---|---|
| 1.176 | 1e-05 | 9998.2 | 2.3 |
```

## 3.10 使用变换后的 KV-TL 方程进行 CGCD

通过模拟 OTOR 模型解析 KV-TL 解中参数的许多随机值，Sadek 等人 [25, 27] 得出了以下变换后的 KV-TL 方程，该方程对于 TL 信号的 CGCD 分析非常有用。关于此变换方程的完整讨论，请参阅 Kitis 等人的综述论文 [27]。在本书中，我们使用他们论文中的方程 (127, 128)，并增加了简化条件 $n_0/N = 1$，因此常数 $c = (n_0/N)(1 - R)/R$ 简化为 $c = (1 - R)/R$。变换后的 KV-TL 方程的最终表达式为：

> **用于 CGCD 的变换 KV-TL 方程 ($R < 1, c > 0$)**

$$I(T) = I_m \exp \left[ -\frac{E}{k} \left( \frac{1}{T} - \frac{1}{T_m} \right) \right] \frac{W[e^{z_m}] + W[e^{z_m}]^2}{W[e^z] + W[e^z]^2} \quad (3.22)$$

$$z = \frac{R}{1 - R} - \ln \left[ \frac{1 - R}{R} \right] + \frac{k T^2 \exp [E / (k T_m)]}{k T_m^2 (1 - 1.05 R^{1.26})} \exp \left[ -\frac{E}{k T} \right] \left( 1 - \frac{2kT}{E} \right) \quad (3.23)$$

$$z_m = \frac{R}{1 - R} - \ln \left[ \frac{1 - R}{R} \right] + \frac{1 - 2k T_m / E}{1 - 1.05 R^{1.26}} \quad (3.24)$$

通常，这些方程中的四个拟合参数是 $E$、$R$、$I_m$ 和 $T_m$。使用此方程的优点在于它涉及两个从实验数据估计的量，即最大 TL 强度 ($I_m$) 和相应的温度 ($T_m$)。在此表达式中以及在计算机拟合过程中，激活能 $E$ 被视为一个可调参数。频率因子 $s$ 不出现在方程中，因为它已被新变量取代。

代码 3.6 实现了这些用于 CGCD 分析的方程，其中两个拟合参数为 $E$ 和 $R$。图 3.3 中的实验 TL 数据来自重要的剂量测量材料 Al$_2$O$_3$:C（例如参见 Pagonis 等人 [30]）。如果我们希望最大化拟合程序的灵活性，或者处理复杂的 TL 发光曲线，我们也可以在代码中允许 $T_m$ 和 $I_m$ 作为两个额外的拟合参数。在代码 3.6 中，我们通过设置适当的边界参数，将 $T_m$ 约束在 $\pm 5$ K 的范围内变化。

在此示例中，残差约为实验 TL 强度的 1-5%。最佳拟合参数为 $E = (1.01 \pm 0.02)$ eV，复合比 $R = 0.10 \pm 0.02$ 表明行为偏离一级动力学，无量纲常数 $c = 38 \pm 12$。FOM=4.1 % 表明与数据拟合合理。此处获得的激活能 $E$ 的值以及 TL 发光曲线的形状受到热猝灭现象的影响，这将在本书后面的章节中详细讨论。关于该材料中热猝灭效应的详细讨论，请参阅 Kitis [31]。

## 代码 3.6 使用变换后的 KV-TL 方程对氧化铝 TL 进行解卷积

```python
# 使用变换后的 KV-TL 方程对氧化铝 TL 进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
from scipy.special import wrightomega
data = np.loadtxt('aluminaTLshort.txt')
x_data,y_data =273+ data[:, 0], data[:, 1]/max(\ndata[:, 1])
# x_data=[273+u for u in np.array(x_data)]
x_data=np.array(x_data)
kB=8.617e-5
Imax=max(y_data)
Tmx=x_data[np.argmax(y_data)]
def W_func(T,R, E, c,Tmax):
    F=kB*(T**2.0)*np.exp(-E/(kB*T)) * (1-2*kB*T/E)/E
    Fm=kB*(Tmax**2.0)*np.exp(-E/(kB*Tmax)) * (1-2*kB*Tmax/E)/E
    a=kB*Tmax**2.0*(1-1.05*R**1.26
    Z=R/(1-R)-np.log(((1-R)/R)+(F*E*np.exp(E/(kB*Tmax))))/a
    Zm=R/(1-R)-np.log(((1-R)/R)+(Fm*E*np.exp(E/(kB*Tmax))))/a
    argW=wrightomega(Z)
    argWm=wrightomega(Zm)
    return Imax*np.exp(-E/(kB*T) * (Tmax-T)/Tmax)*\n           (argWm+argWm**2.0)/(argW+argW**2.0)
params,cov=optimize.curve_fit(W_func,x_data,y_data,\np0=(.5,1,10,Tmx),bounds=((.1,.1,9,1e-4,Tmx-5),(.9,1.3,1e4,Tmx+5)))
plt.subplot(2,1, 1)
plt.plot(x_data, W_func(x_data, *params),'-',linewidth=4)
plt.scatter(x_data, y_data, label='Experiment')
plt.plot(x_data, W_func(x_data, *params),
c='r',linewidth=3, label='Trasformed KV-TL eq.')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [K]')
plt.subplot(2, 1, 2)
plt.plot(x_data,W_func(x_data, *params)-\ny_data,'o',c='r',linewidth=2,label='Residuals')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Residuals')
plt.xlabel(r'Temperature T [K]')
plt.ylim(-.2,.2)
plt.tight_layout()
R, E, c, Tmax=[round(params[x],2) for x in range(4)]
dR, dE, dc, dTmax=[round(np.sqrt(cov[x][x]),2) for x in range(4)]
res=W_func(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),1)
myTable = PrettyTable([ "R", "dR","E(eV) ","dE(eV) ","c","dc"])
myTable.add_row([R,dR,E,dE,c,dc])
print("FOM=",FOM," %")
print(myTable)
plt.show()
```

```
FOM= 2.7  %
+-------+-------+---------+---------+
|   R   |  dR   | E(eV)   | dE(eV)  |
+-------+-------+---------+---------+
|  0.10 |  0.02 |   1.01  |   0.02  |
+-------+-------+---------+---------+
```

## 3.11 使用 MOK-TL 方程进行 CGCD

正如我们在上一章所看到的，MOK 模型的解析解是 *MOK-TL 方程*：

$$I(T) = \frac{g N_d^2}{\beta} \frac{\alpha s \exp[-E/(k_B T)] F(T)}{[F(T) - \alpha]^2} \quad (3.25)$$

$$F(T) = \exp \left\{ g N_d \frac{s}{\beta} \frac{k T^2}{E} \exp \left[ -\frac{E}{k T} \right] \left( 1 - \frac{2kT}{E} \right) \right\} \quad (3.26)$$

为了使这些方程更适合 CGCD 分析，我们引入以下新参数 $s'$（单位为 $s^{-1}$）和 $A$（与 TL 强度单位相同），以替代原始参数 $g$、$N_d$、$s$：

$$s' = g N_d s \quad (3.27)$$

$$A = \frac{g N_d^2}{\beta} \alpha s \quad (3.28)$$

为获得CGCD MOK方程：

## 用于TL（0 < α < 1）CGCD的MOK-TL方程

$$I(T) = A \frac{\exp[-E/(k_B T)] F(T)}{[F(T) - \alpha]^2}$$ (3.29)

$$F(T) = \exp\left\{ s' \frac{k T^2}{\beta E} \exp\left[-\frac{E}{k T}\right] \left(1 - \frac{2kT}{E}\right)\right\}$$ (3.30)

代码3.7展示了使用MOK-TL方程(3.29)对Al₂O₃:C发光曲线进行拟合的结果（该实验数据见Pagonis等人[30]）。此处的拟合参数为E、s'、A和MOK参数α。我们得到E= (1.075±0.002) eV，有效频率参数s'= 3.8 × 10⁹ s⁻¹，A = 1.4 × 10¹¹ (a.u.)，α = 0.33 ± 0.02。FOM=2.5%表明拟合结果与数据相当吻合。

α值表明TL发光曲线偏离了一级动力学形状的预期值α = 0。这与上一节中对相同TL数据的KV-TL分析结果一致，该分析得出的再俘获比为$R = 0.10 \pm 0.02$。代码3.7的图形输出此处未显示，因为它与图3.3相同。

![图3.3 使用变换后的KV-TL方程(3.22)对剂量计材料Al₂O₃:C的TL峰进行解卷积。实验数据来自Pagonis等人[30]](img/6c9bb36e5edd70ac8a86661c479d11aa_120_0.png)

## 代码3.7 使用MOK-TL方程对氧化铝TL进行解卷积

```python
# 使用原始MOK方程对Gloconin #1进行解卷积
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
from prettytable import PrettyTable
data = np.loadtxt('aluminaTLshort.txt')
x_data= 273+np.array(data[:, 0])
y_data=np.array(data[:, 1])/max(data[:, 1])
kB, beta= 8.617e-5, 1
def TLMOK(T,A,sprime,E,alpha):
    expint=kB*(T**2.0)/(beta*E)*\
        np.exp(-E/(kB*T))*(1-2*kB*T/E)
    Ft=np.exp(sprime*expint)
    return A*np.exp(-E/(kB*T))*Ft/((Ft-alpha)**2.0)
params, cov=optimize.curve_fit(TLMOK,x_data,y_data,([2e10,2e9,
    1.,.01]),bounds=((1e9,1e8,.9,1e-4),(1e17,1e14,1.3,1)))
Tmax=x_data[np.argmax(y_data)]
A=format(params[0],"10.1E")
dA = format(np.sqrt(cov[0][0]),"10.1E")
sprime=format(params[1],"10.1E")
dsprime = format(np.sqrt(cov[1][1]),"10.1E")
E=round(params[2],3)
dE = round(np.sqrt(cov[2][2]),3)
alpha=round(params[3],5)
dalpha = round(np.sqrt(cov[3][3]),3)
res=TLMOK(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable = PrettyTable()
myTable.add_row([ "A","dA", "s' (s^-1)","ds' (s^-1)"])
myTable.add_row([A,dA,sprime,dsprime])
myTable.add_row([" "]*4)
myTable.add_row(["E (eV)","dE(eV)","alpha","dalpha"])
myTable.add_row([E,dE,alpha,dalpha])
print(myTable)
```

| A | dA | s' (s^-1) | ds' (s^-1) |
|---|---|---|---|
| 1.4E+11 | 3.6E+06 | 3.8E+09 | 1.1E+08 |
| E (eV) | dE(eV) | alpha | dalpha |
| 1.075 | 0.002 | 0.33103 | 0.02 |

## 3.12 使用变换后的MOK-TL方程进行CGCD

Kitis等人[22]推导出了变换后的MOK-TL方程：

$$I(T) = I(T_m) \exp\left[\frac{E(T - T_m)}{k T T_m}\right] \frac{(F(T_m) - \alpha)^2}{F(T_m)} \frac{F(T)}{(F(T) - \alpha)^2}$$ (3.31)

函数$F(T)$和$F(T_m)$由以下解析方程给出：

$$F(T) = \exp\left\{\frac{1}{f_{MOK}} \frac{T^2}{T_m^2} \exp\left[\frac{E(T - T_m)}{k T T_m}\right] \left(1 - \frac{2 k T}{E}\right)\right\}$$ (3.32)

$$F(T_m) = \exp\left[\frac{1 - (2 k T_m)/E}{f_{MOK}}\right]$$ (3.33)

Kitis等人[22]表明，量$f_{MOK}$仅取决于MOK参数$\alpha$，其关系由以下方程(3.36)给出。

总之，以下是用于CGCD分析的变换后的MOK-TL方程，以MOK动力学参数$\alpha$和活化能$E$表示：

### 用于TL CGCD分析的变换后MOK-TL方程

$$I(T) = I_m \exp\left[\frac{E(T - T_m)}{k T T_m}\right] \frac{(F(T_m) - \alpha)^2}{F(T_m)} \frac{F(T)}{(F(T) - \alpha)^2}$$ (3.34)

$$F(T) = \exp\left\{\frac{1}{f_{MOK}} \frac{T^2}{T_m^2} \exp\left[\frac{E(T - T_m)}{k T T_m}\right] \left(1 - \frac{2 k T}{E}\right)\right\}$$ (3.35)

$$f_{MOK} = \frac{2.6 - 0.9203 \alpha + 0.324 \alpha^{3.388}}{2.6 - 2.9203 \alpha + 0.324 \alpha^{3.338}}$$ (3.36)

此处的拟合参数为$\alpha$、$E$，而参数$I_m$、$T_m$可以从实验数据中估算。代码3.8展示了如何使用这些变换后的MOK-TL方程，对与上一节相同的TL数据进行CGCD分析。函数MOK (T, alpha, E, Tm)内部的计算顺序如下：首先使用α、E的值从方程(3.36)求出无量纲系数f_MOK，接着使用f_MOK的值从方程(3.35)计算F(T)和F(T_m)，最后使用方程(3.34)计算TL强度。

在此示例中，最佳拟合值为E = (1.07 ± 0.02) eV，MOK参数α = 0.33 ± 0.05，再次表明偏离了一级TL峰。在上一节中使用原始MOK-TL方程也得到了相同的α值。代码3.8的图形输出此处未显示，因为它与图3.3相同。

## 代码3.8 使用变换后的MOK-TL对氧化铝TL峰进行解卷积

```python
# 使用变换后的MOK对Gloconin TL进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from prettytable import PrettyTable
kB=8.617E-5
def MOK(T,alpha,E,Tm):
    fmok=(2.6-0.9203*alpha+0.324*(alpha**3.338))/(2.6-
        2.9203*alpha+0.324*(alpha**3.338))
    FT=np.exp((1/fmok)*(T**2.00)/(Tm**2.0)*np.exp(E*(T-Tm)/
        (kB*T*Tm))*(1-2.0*kB*T/E))
    FTm=np.exp((1-2*kB*Tm/E)/fmok)
    return imax*np.exp(E*(T-Tm)/(kB*T*Tm))*((FTm-alpha)**2.0)
        *FT/(FTm*((FT-alpha)**2.0))
data = np.loadtxt('aluminaTLshort.txt')
x_data= 273+np.array(data[:, 0])
y_data=np.array(data[:, 1])
y_data=y_data/max(y_data)
imax=max(y_data)     #从给定数据中找到imax
Tmax=x_data[np.argmax(y_data)]
T=np.arange(390,570,1)
params,cov =optimize.curve_fit(MOK,x_data,y_data,p0=(.9,1.07,
    Tmax),bounds=((1e-5,.9,Tmax-5),(0.99999,1.3,Tmax+5)))
alphafit,Efit,Taxfit = np.round(params,2)
dalpha, dE,dTm = np.round(np.sqrt(np.diag(cov)),2)
res=MOK(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable=PrettyTable(["alpha","daplha","E (eV)","dE","FOM(%)"])
myTable.add_row([alphafit,dalpha, Efit, dE,FOM])
print(myTable)
```

| alpha | daplha | E (eV) | dE | FOM(%) |
|-------|--------|--------|----|--------|
| 0.33 | 0.05 | 1.07 | 0.02 | 2.48 |

## 3.13 使用变换后的KV-TL方程对多峰数据进行CGCD

在本节中，我们使用变换后的KV-TL方程分析来自剂量计材料LiB₄O₇:Cu,In (LBO) (Kitis等人[32])的具有两个峰的TL发光曲线。代码3.9读取包含温度T（单位：K）和TL强度I（单位：计数、计数/秒或任意单位）对(T,I)的.txt文件，用户需提供最大TL强度Iₘ、活化能E、最大TL强度温度Tₘ以及再俘获比R的初始估计值。解卷积结果如图3.4所示。

使用变换后的KV-TL方程得到的最佳拟合参数为E₁ =(1.22 ± 0.01) eV和E₂ =(1.6 ± 0.5) eV，相应的再俘获比为R₁ =0.04 ± 0.02和R₂ =0.6 ± 0.6。请注意发光曲线中第二个峰得到的非常大的不确定性。

在应用CGCD分析时，应仔细且批判性地审视最小二乘拟合得到的再俘获比R和活化能E的估计值，不应盲目接受CGCD分析的结果。例如，如果发现高温峰的E₂ < E₁，则应使用不同方法进一步分析实验数据。关于使用多种分析方法对该LBO样品实验数据的更完整分析，请参见Kitis等人[32]。

本章最后两节通过使用for循环，给出了适用于任意数量TL组分的多峰TL数据的此类代码的更通用实现。

## 代码3.9 使用变换后的KV-TL方程对LBO数据进行解卷积

```python
# 使用变换后的KV-TL方程进行解卷积
# ==============================================
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from prettytable import PrettyTable
from scipy.special import wrightomega
```

## 3 来自离域跃迁的热释光信号：数据分析

```python
data = np.loadtxt('lbodata.txt')
x_data, y_data = data[:, 0], data[:, 1]
kB = 8.617E-5

def W_func(T, Imax, Tmax, R, E):
    F = kB * (T**2.0) * np.exp(-E / (kB * T)) * (1 - 2 * kB * T / E) / E
    Fm = kB * (Tmax**2.0) * np.exp(-E / (kB * Tmax)) * (1 - 2 * kB * Tmax / E) / E
    a = kB * Tmax**2.0 * (1 - 1.05 * R**1.26)
    Z = R / (1 - R) - np.log((1 - R) / R) + (F * E * np.exp(E / (kB * Tmax))) / a
    Zm = R / (1 - R) - np.log((1 - R) / R) + (Fm * E * np.exp(E / (kB * Tmax))) / a
    argW = wrightomega(Z)
    argWm = wrightomega(Zm)
    return Imax * np.exp(-E / (kB * T) * (Tmax - T) / Tmax) * \
        (argWm + argWm**2.0) / (argW + argW**2.0)

def total_TL(T, Imax1, Tmax1, R1, E1, Imax2, Tmax2, R2, E2):
    return W_func(T, Imax1, Tmax1, R1, E1) + W_func(T, Imax2, Tmax2, R2, E2)

params, cov = optimize.curve_fit(total_TL, x_data, y_data,
    p0=(119, 463, 1e-4, 1.1, 20, 524, 1e-4, 1.2))

plt.subplot(2, 1, 1)
plt.plot(x_data, y_data, 'o', label='LBO data')
plt.plot(x_data, total_TL(x_data, *params), '+-',
    label='KV-TL transf.')
plt.plot(x_data, W_func(x_data, *params[0:4]), '-',
    label='peak 1')
plt.plot(x_data, W_func(x_data, *params[4:8]), '-',
    label='peak 2')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [K]')
plt.ylim(0, 140)
plt.text(400, 100, 'Sample')
plt.text(400, 80, 'LBO')

plt.subplot(2, 1, 2)
plt.scatter(x_data, total_TL(x_data, *params) - y_data, c='r', linewidth=2, label='Residuals')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Residuals')
plt.xlabel(r'Temperature T [K]')
plt.ylim(-10, 10)
plt.tight_layout()

imax1, Tmax1, R1, E1 = int(params[0]), round(params[1], 2), \
    round(params[2], 2), round(params[3], 3)
imax2, Tmax2, R2, E2 = int(params[4]), round(params[5], 2), \
    round(params[6], 2), round(params[7], 3)
beta = 1
dR1 = round(np.sqrt(cov[2][2]), 2)
dE1 = round(np.sqrt(cov[3][3]), 2)
dR2 = round(np.sqrt(cov[6][6]), 2)
dE2 = round(np.sqrt(cov[7][7]), 2)
res = total_TL(x_data, *params) - y_data
FOM = round(100 * np.sum(abs(res)) / np.sum(y_data), 2)

myTable = PrettyTable(["Imax", "Tmax", "R", "dR", "E(eV)", "dE(eV)", "FOM(%)"])
myTable.add_row([imax1, Tmax1, R1, dR1, E1, dE1, FOM])
myTable.add_row([imax2, Tmax2, R2, dR2, E2, E2, "-"])
```

### 3.13 使用变换后的 KV-TL 方程对多峰数据进行 CGCD

![](img/6c9bb36e5edd70ac8a86661c479d11aa_126_0.png)

```python
print(myTable)
plt.show()
```

| Imax | Tmax | R | dR | E(eV) | dE(eV) | FOM(%) |
|---|---|---|---|---|---|---|
| 118 | 464.35 | 0.04 | 0.02 | 1.221 | 0.01 | 2.7 |
| 23 | 518.23 | 0.63 | 0.69 | 1.668 | 0.46 | - |

### 3.14 使用变换后的 GOK-TL 方程对多峰数据进行 CGCD

代码 3.10 展示了*变换后的 GOK-TL* 方程 (3.10) 的应用，用于分析与上一节相同的来自 LBO 样品的热释光发光曲线（Kitis 等人 [32]）。此处未显示图形输出，因为它与图 3.4 相同。使用变换后的 GOK 方程得到的最佳拟合参数为 $E_1 = (1.24 \pm 0.02)$ eV 和 $E_2 = (1.3 \pm 0.2)$ eV，相应的广义级次参数为 $b_1 = 1.06 \pm 0.03$ 和 $b_2 = 1.5 \pm 0.2$。请注意，发光曲线中第二个峰的不确定度再次很大，这与我们在上一节使用变换后的 KV-TL 方程时发现的大不确定度相似。

表中列出的两个峰的 $s$ 值是使用以下 GOK 方程计算的，该方程在前一章中讨论过，它包含动力学参数 $b$ 和 $E$、升温速率 $\beta$ 以及最大强度温度 $T_m$：

$$s = \frac{\beta E}{k_B T_m^2} \exp \left( \frac{E}{k_B T_m} \right) [1 + (b - 1) 2k_B T / E]^{-1} \quad (3.37)$$

### 代码 3.10 使用 GOK-TL 方程对 LBO 热释光数据进行解卷积

```python
# 使用 GOK-TL 方程对 LBO 热释光数据进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")

data = np.loadtxt('lbodata.txt')
x_data, y_data = data[:, 0], data[:, 1]
kB = 8.617E-5

def TL(T, imax, b, En, Tmax):
    return imax * np.exp(En / (kB * T) * (T - Tmax) / Tmax) * (b **
        ((b / (b - 1)))) * ((1 + (b - 1) * 2 * kB * Tmax / En + (b - 1) * (1 - 2 * kB * T / En) *
        np.exp(En / (kB * T) * (T - Tmax) / Tmax) * (T**2.0) / (Tmax**2.0)) **
        (b / (1 - b)))

def total_TL(T, imax1, b1, En1, Tmax1, imax2, b2, En2, Tmax2):
    return TL(T, imax1, b1, En1, Tmax1) + TL(T, imax2, b2, En2, Tmax2)

params, cov = optimize.curve_fit(total_TL, x_data,
    y_data, bounds=((80, 1.001, .8, 430, 20, 1.001, .8, 480),
    (140, 2.0, 1.3, 480, 40, 2.0, 1.3, 540)))

imax1, b1, E1, Tmax1 = int(params[0]), round(params[1], 2), \
    round(params[2], 2), int(params[3])
imax2, b2, E2, Tmax2 = int(params[4]), round(params[5], 2), \
    round(params[6], 2), int(params[7])
beta = 1

s1 = np.exp(E1 / (kB * Tmax1)) * (beta * E1 / (kB * (Tmax1**2.0))) \
    / (1 + (b1 - 1) * 2 * kB * Tmax1 / E1)
s1 = format(s1, "10.2E")

s2 = np.exp(E2 / (kB * Tmax2)) * (beta * E2 / (kB * (Tmax2**2.0))) \
    / (1 + (b2 - 1) * 2 * kB * Tmax2 / E2)
s2 = format(s2, "10.2E")

db1 = round(np.sqrt(cov[1][1]), 2)
dE1 = round(np.sqrt(cov[2][2]), 2)
db2 = round(np.sqrt(cov[5][5]), 2)
dE2 = round(np.sqrt(cov[6][6]), 2)

res = total_TL(x_data, *params) - y_data
FOM = round(100 * np.sum(abs(res)) / np.sum(y_data), 2)

myTable = PrettyTable(["Imax", "b", "db", "E(eV)", "dE(eV)", "s(s^-1)", "FOM(%)"])
myTable.add_row([imax1, b1, db1, E1, dE1, s1, FOM])
myTable.add_row([imax2, b2, db2, E2, dE2, s2, "-"])
print(myTable)
```

| Imax | b | db | E(eV) | dE(eV) | s(s^-1) | FOM(%) |
|---|---|---|---|---|---|---|
| 116 | 1.06 | 0.03 | 1.24 | 0.02 | 2.10E+12 | 3.05 |
| 23 | 1.5 | 0.22 | 1.3 | 0.18 | 2.73E+11 | - |

### 3.15 使用变换后的 KV-TL 方程对 LiF 发光曲线进行 CGCD

在本节中，我们使用变换后的 KV-TL 方程来拟合来自 GLOCANIN 项目的 9 峰 LiF 发光曲线（Bos 等人 [4, 33]）。

此 Python 代码可以轻松推广到具有任意峰数的热释光发光曲线。在某些情况下，当尝试分析如本例所示的多峰热释光发光曲线时，可能需要增加最大迭代次数，例如在调用 `optimize.curve_fit()` 函数时使用可选参数 `maxfev=10000`。

该代码基于变换后的 KV-TL 方程 (3.22)。图 3.5 示例中分析的数据代表了著名材料 LiF (TLD-700) 的典型热释光发光曲线（Bos 等人 [33]）。

代码 3.11 调用了两个函数 `TL(T, imax, R, E, Tmax)` 和 `total_TL(T, *inis)`，分别用于计算单个峰的强度以及 9 个峰的总和。使用 Python 的 for 循环来绘制 9 个单独的峰。拟合优度 FOM=3 %，拟合过程的残差图显示在数据下方。

### 代码 3.11 使用变换后的 KV-TL 方程对 9 峰 LiF 热释光进行解卷积

```python
# 使用变换后的 KV-TL 方程对 9 峰热释光进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
from scipy.special import wrightomega

data = np.loadtxt('Refglow009.txt')
x_data, y_data = data[:, 0], data[:, 1]
plt.scatter(x_data, y_data, label='Experiment')
kB = 8.617E-5

def TL(T, imax, R, E, Tmax):
    F = kB * (T**2.0) * np.exp(-E / (kB * T)) * (1 - 2 * kB * T / E) / E
    Fm = kB * (Tmax**2.0) * np.exp(-E / (kB * Tmax)) * (1 - 2 * kB * Tmax / E) / E
    a = kB * Tmax**2.0 * (1 - 1.05 * R**1.26)
    Z = R / (1 - R) - np.log((1 - R) / R) + (F * E * np.exp(E / (kB * Tmax))) / a
    Zm = R / (1 - R) - np.log((1 - R) / R) + (Fm * E * np.exp(E / (kB * Tmax))) / a
    argW = wrightomega(Z)
    argWm = wrightomega(Zm)
    return imax * np.exp(-E / (kB * T)) * (Tmax - T) / Tmax * \
        (argWm + argWm**2.0) / (argW + argW**2.0)

def total_TL(T, *inis):
    u = np.array([0 for i in range(len(x_data))])
    imaxs, Rs, Es, Tmaxs = \
        inis[0:9], inis[9:18], inis[18:27], inis[27:36]
    for i in range(9):
        u = u + TL(T, imaxs[i], Rs[i], Es[i], Tmaxs[i])
    return u

inis = (9824, 21009, 27792, 50520, 7153, 5496, 6080, 1641, 2316,
    0.01, 0.01, .01, .01, .01, .01, .01, .01, .01,
    1.24, 1.36, 2.10, 2.65, 1.43, 1.16, 2.48, 2.98, 2.25,
    387, 428, 462, 488, 493, 528, 559, 585, 602)

params, params_covariance = optimize.curve_fit(total_TL, x_data, y_data, p0=inis)

plt.subplot(2, 1, 1)
plt.scatter(x_data, y_data, label='Experiment')
plt.plot(x_data, total_TL(x_data,
    *params), c='r', linewidth=3, label='KV-TL transf.')
for i in range(9):
    plt.plot(x_data, TL(x_data, *params[i:36:9]))
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [K]')
plt.text(350, 58000, 'TLD-700')
plt.text(350, 50000, 'GLOCANIN')
```

## 3.16 使用变换后的GOK-TL方程对LiF辉光曲线进行CGCD分析

本节我们将使用变换后的GOK-TL方程（3.10），该方程包含四个拟合参数：$I_m$、$T_m$、$E$ 和 $b$。如前所述，`curve_fit()` 函数使用Levenberg-Marquardt算法，并支持对参数进行约束和/或固定。此代码的结构与上一节中的KV-TL代码非常相似。

代码3.12和图3.6中的FOM = 0.99%表明拟合结果与数据非常吻合。然而，如前所述，GOK模型的参数没有直接的物理意义。残差分布的对称形状表明拟合过程中不存在系统性误差源。

# 3 来自离域跃迁的TL信号：数据分析

![](img/6c9bb36e5edd70ac8a86661c479d11aa_131_0.png)

图3.5 使用变换后的KV-TL方程（3.22）和用户提供的初始动力学参数（Bos等人[4]），对来自GLOCANIN项目的辉光曲线进行9峰解卷积。底部：残差 $y_i^{expt} - y_i^{fit}$ 的图

## 代码3.12 使用变换后的GOK-TL方程对9峰数据进行解卷积

```python
#使用变换后的GOK-TL方程对9峰数据进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('Refglow009.txt')
x_data,y_data = data[:, 0], data[:, 1]
plt.scatter(x_data, y_data, label='Experiment')
kB=8.617E-5
def TL(T, imax,b, En,Tmax):
    return imax* np.exp(En/(kB*T)*(T-Tmax)/Tmax)*(b**((b/(b-1))))*((1+(b-1)*2*kB*Tmax/En+(b-1)*(1-2*kB*T/En)*np.exp(En/(kB*T)*(T-Tmax)/Tmax)*(T**2.0)/(Tmax**2.0))**(b/(1-b)))
def total_TL(T, *inis):
    u=np.array([0 for i in range(len(x_data))])
    imaxs, bs, Es, Tmaxs = inis[0:9],inis[9:18],inis[18:27], inis[27:36]
    for i in range(9):
        u=u+TL(T,imaxs[i],bs[i], Es[i],Tmaxs[i])
    return u
inis = (9824,21009,27792,50520,7153,5496,6080,1641,2316,
1.02, 1.15, 1.99,1.20, 1.28,1.19,1.40,1.01,1.18,
1.24,1.36,2.10, 2.65,1.43, 1.16,2.48,2.98,2.25,
387,428,462,488,493,528,559,585, 602)
params, params_covariance = optimize.curve_fit(total_TL,x_data,y_data,p0=inis)
plt.subplot(2,1, 1)
plt.scatter(x_data, y_data, label='Experiment')
plt.plot(x_data, total_TL(x_data,*params),c='r',linewidth=3, label='CGCD')
for i in range(9):
    plt.plot(x_data, TL(x_data, *params[i:36:9]))
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [K]')
plt.text(350, 58000,'TLD-700')
plt.text(350, 50000,'GLOCANIN')
plt.text(350, 42000,'Refglow#9')
plt.subplot(2,1, 2)
res=total_TL(x_data, *params)-y_data
plt.hist(res,22,label='Residuals')
plt.ylabel('Distribution of residuals')
plt.xlabel(r'Residuals')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable = PrettyTable(["Imax", "b", "E (eV)", "Tmax (K)"])
for i in range(9):
    myTable.add_row(np.round(params[i:36:9],2))
print('FOM=',FOM,' %')
print(myTable)
plt.show()
```

```
FOM= 0.84  %
+----------+------+---------+----------+
|    Imax  |    b |  E (eV) | Tmax (K) |
+----------+------+---------+----------+
|  9789.41 | 1.02 |    1.22 |   387.37 |
| 21123.73 | 1.18 |    1.38 |   428.24 |
| 27550.15 | 2.01 |    2.14 |   462.33 |
|  50556.3 | 1.19 |    2.62 |   488.18 |
|  7393.51 | 1.23 |    1.45 |   493.41 |
|   5590.2 | 1.18 |    1.15 |   527.78 |
|  6082.15 | 1.38 |    2.47 |   558.97 |
|  1537.97 |  1.0 |    3.03 |   585.25 |
|  2355.67 | 1.87 |    2.07 |   601.83 |
+----------+------+---------+----------+
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_133_0.png)

![](img/6c9bb36e5edd70ac8a86661c479d11aa_133_1.png)

图3.6 使用变换后的GOK-TL方程和用户提供的初始动力学参数（Bos等人[4]），对来自GLOCANIN项目的辉光曲线进行9峰解卷积。底部：使用GOK-TL模型对GLOCANIN项目的九峰TL辉光曲线进行最佳拟合后，残差 $y_i^{expt} - y_i^{fit}$ 的直方图

表3.2总结了使用三种不同方法分析TLD-700相同实验数据的结果：本章中的变换KV-TL方程（3.22）、本章Python代码中的变换GOK-TL方程（3.10），以及Peng等人[12]开发的R包 *tgcd* 中的GOK-TL方法。

从该表可以清楚地看出，这些无约束最小二乘代码的CGCD结果并非唯一。即使三个代码都从*相同*的初始参数猜测集开始，它们都为9个峰产生了非常不同的 *E* 值。

当使用此类代码对TL辉光曲线进行常规分析时（例如在医学剂量测定中），研究人员会在CGCD代码中固定几个拟合参数，以便可以比较同一材料的不同TL辉光曲线的结果。有关使用R进行CGCD TL分析的更多示例，读者可参考Pagonis的著作[34]。

表3.2 使用KV-TL方程（3.22）、GOK-TL经验方程（3.10）拟合同一TL辉光曲线所获得的E值总结。最后一列显示了使用R包tgcd中的GOK CGCD函数（Peng等人[12]）获得的结果

| 峰号 | Tmax (K) | E, eV (KV-TL) | E, eV (GOK-TL) | E, eV (tgcd R代码) |
|---|---|---|---|---|
| 1 | 387 | 1.22 | 1.22 | 1.24 |
| 2 | 428 | 1.32 | 1.40 | 1.36 |
| 3 | 462 | 1.77 | 2.30 | 2.06 |
| 4 | 488 | 2.30 | 2.61 | 2.50 |
| 5 | 493 | 1.44 | 1.36 | 1.41 |
| 6 | 527 | 1.00 | 1.16 | 1.47 |
| 7 | 559 | 2.32 | 2.75 | 2.18 |
| 8 | 585 | 1.60 | 1.46 | 3.34 |
| 9 | 602 | 2.25 | 2.25 | 2.25 |

## 参考文献

1. R. Chen, S.W.S. McKeever, *热释光及相关现象理论* (World Scientific, Singapore, 1997)
2. R. Chen, V. Pagonis, *热释光与光释光：模拟方法* (Wiley, Chichester, 2011)
3. Y.S. Horowitz, D. Yossian, 计算机化辉光曲线解卷积：在热释光剂量测定中的应用。 Radiat. Prot. Dosim. **60**(1), 3–3 (1995)
4. A.J.J. Bos, T.M. Piters, J.M. Gómez-Ros, A. Delgado, 辉光曲线分析计算机程序的相互比较：I. 合成辉光曲线。 Radiat. Prot. Dosim. **47**, 473–477 (1993)
5. J. Peng, G. Kitis, A.M. Sadek, E.C. Karsu Asal, Z. Li, 使用解析表达式进行热释光辉光曲线解卷积：统一表述。 Appl. Radiat. Isotop. **168**, 109440 (2021)
6. K.S. Chung, H.S. Choe, J.I. Lee, J.L. Kim, 一种涉及电子陷阱间相互作用的光释光辉光曲线解卷积算法。 Radiat. Meas. **46**(12), 1598–1601 (2011)
7. K.S. Chung, J.I. Lee, J.L. Kim, 一种采用交互陷阱模型进行热释光辉光曲线解卷积的计算机程序。 Radiat. Meas. **47**(9), 766–769 (2012)
8. K.S. Chung, C.Y. Park, J.I. Lee, J.L. Kim, 使用更现实的动力学模型对LiF:Mg, Cu, Si进行热释光辉光曲线解卷积。 Radiat. Meas. **59**, 151–154 (2013)
9. M. Puchalska, P. Bilski, Glowfit-一种新的热释光辉光曲线解卷积工具。 Radiat. Meas. **41**(6), 659–664 (2006)
10. V. Pagonis, S.M. Mian, G. Kitis, 使用威布尔分布函数拟合一阶热释光辉光峰。 Radiat. Prot. Dosim. **93**, 11–17 (2001)
11. D. Afouxenidis, G.S. Polymeris, N.C. Tsirliganis, G. Kitis, 使用流行的电子表格程序对TL/OSL曲线进行计算机化解卷积。 Radiat. Prot. Dosim. **149**, 363–370 (2012)
12. J. Peng, Z. Dong, F. Han, tgcd：一个用于分析热释光辉光曲线的R包。 SoftwareX **5**, 112–120 (2016)
13. S.W.S. McKeever, *固体热释光* (Cambridge University Press, 1985)

## 第四章
基于量子隧穿过程的热释光模型：模型

### 4.1 引言

在本书的前几章中，我们探讨了几种基于涉及导带和价带的电子跃迁的*离域*热释光跃迁模型。然而，一些重要剂量测量材料的发光信号无法用此类离域跃迁模型来描述。相反，这些材料中的发光信号源于局域跃迁，这种跃迁不涉及导带和价带。在本章中，我们将考虑几种基于*量子隧穿局域跃迁*的模型（TLT模型）。

在4.2节中，我们将对局域跃迁模型与离域跃迁模型进行总体比较和概述。4.3节探讨了固体中缺陷随机分布下最近邻分布的几何概念。这是一个重要的概念，它出现在本章介绍的所有四种隧穿模型中。在4.4节中，我们介绍了固体中量子隧穿的基本概念，并简要概述了四种量子隧穿发光模型的历史。随后，在4.5节中，我们讨论了基态隧穿现象以及与之相关的反常衰减现象。

在4.6至4.7节中，我们介绍了描述反常衰减现象的近似解析Huntley方程，并结合著名的十倍衰减因子和表征该现象的受主密度$\rho'$进行了讨论。随后，在4.8节中介绍了IGST模型，该模型描述了同时辐照和基态隧穿的情况。4.9节给出了在这些条件下样品剂量响应的近似解析解。

4.10节介绍了用于描述激发态隧穿现象的重要模型。4.11节讨论了激发态隧穿模型中的量子隧穿和热释光信号。4.12节包含了对激发态隧穿模型中未衰减样品热释光信号的模拟，随后在4.13节中，使用基态隧穿和激发态隧穿模型对实验室测量的残余热释光信号进行了模拟。

4.14节介绍了由Kitis和Pagonis [1] 为Jain等人 [2] 提出的激发态隧穿模型开发的通用解析解。在本书的其余部分，这些解被称为*KP方程*。4.15节概述了KP-TL、KP-ITL、KP-CW和KP-LM方程，它们分别可用于分析热释光、等温热释光、连续波光释光/连续波红外受激发光和线性调制光释光/线性调制红外受激发光信号。

最后，4.16节介绍了由Brown等人 [3] 开发的热辅助激发态模型。

图4.1展示了本章讨论的模型概览。

### 4.2 发光的离域跃迁模型与局域跃迁模型

文献中常用几种类型的*局域*发光模型，可以分为量子隧穿局域跃迁模型、局域跃迁模型和半局域跃迁模型。在本章中，我们将考虑第一类模型，即量子隧穿局域跃迁模型。正如我们将看到的，量子隧穿局域跃迁模型在发光测年研究中非常重要，并且通常与发光信号的反常衰减现象相关。在本章考虑的量子隧穿局域跃迁模型中，复合速率取决于固体中施主和受主之间的距离。

在本书中，我们将不考虑局域跃迁和半局域跃迁类型的模型，而是专注于量子隧穿局域跃迁模型。关于R代码的详细描述和示例将在

14. H.G. Balian, N.W. Eddy, Figure-of-merit (FOM), an improved criterion over the normalized chi-squared test for assessing goodness-of-fit of gamma-ray spectral peaks. Nucl. Instrum. Methods **145**, 389–395 (1977)

15. R. Battiti, G. Tecchiolli, Simulated annealing and Tabu search in the long run: a comparison on QAP tasks. Comput. Math. Appl. **28**(6), 1–8 (1994)

16. G. Adamiec, A. Bluszcz, R. Bailey, M. Garcia-Talavera, Finding model parameters: genetic algorithms and the numerical modelling of quartz luminescence. Radiat. Meas. **41**(7–8), 897–902 (2006)

17. G. Adamiec, M. Garcia-Talavera, R.M. Bailey, P.I. de La Torre, Application of a genetic algorithm to finding parameter values for numerical simulation of quartz luminescence. Geochronometria **23**, 9–14 (2004)

18. V. Pagonis, P. Morthekai, A.K. Singhvi, J. Thomas, V. Balaram, G. Kitis, R. Chen, Time-resolved infrared stimulated luminescence signals in feldspars: analysis based on exponential and stretched exponential functions. J. Lumin. **132**(9), 2330–2340 (2012)

19. E.B. Podgorsak, P.R. Moran, J.R. Cameron, Interpretation of resolved glow curve shapes in LiF(TLD-100) from 100 to 500K, in *Proceedings of the Third International Conference on Luminescence Dosimetry*, ed. by V.R. Mejdahl (Denmark Danish Atomic Energy Commission, 1971), pp. 1–8

20. G. Kitis, J.M. Gómez-Ros, J.W.N. Tuyn, Thermoluminescence glow curve deconvolution functions for first, second and general order kinetics. J. Phys. D: Appl. Phys. **31**, 2666–2646 (1998)

21. G. Kitis, J.M. Gómez-Ros, Glow curve deconvolution functions for mixed order kinetics and a continuous trap distribution. Nucl. Instrum. Methods A **440**(440), 224–231 (1999)

22. J.M. Gómez-Ros, G. Kitis, Computerized glow-curve deconvolution using mixed and general order kinetics. Radiat. Prot. Dosim. **101**, 47–52 (2002)

23. G. Kitis, E. Carinou, P. Askounis, Glow-curve de-convolution analysis of TL glow-curve from constant temperature hot gas TLD readers. Radiat. Meas. **47**, 258–265 (2012)

24. G. Kitis, V. Pagonis, Computerized curve deconvolution analysis for LM-OSL. Radiat. Meas. **43**, 737–741 (2008)

25. A.M. Sadek, H.M. Eissa, A.M. Basha, E. Carinou, P. Askounis, G. Kitis, The deconvolution of thermoluminescence glow-curves using general expressions derived from the one trap-one recombination (OTOR) level model. Applied radiation and isotopes: including data, instrumentation and methods for use in agriculture, industry and medicine **95**, 214–221 (2015)

26. G. Kitis, V. Pagonis, Properties of thermoluminescence glow curves from tunneling recombination processes in random distributions of defects. J. Lumin. **153**, 118–124 (2014)

27. G. Kitis, G.S. Polymeris, V. Pagonis, Stimulated luminescence emission: from phenomenological models to master analytical equations. Appl. Radiat. Isot. **153**(2019)

28. A J J Bos, Thermoluminescence as a research tool to investigate luminescence mechanisms. *Materials* (Basel, Switzerland, 10 Nov. 2017)

29. G. Kitis, N.D. Vlachos, General semi-analytical expressions for TL, OSL and other luminescence stimulation modes derived from the OTOR model using the Lambert W-function. Radiat. Meas. **48**, 47–54 (2013)

30. V. Pagonis, C. Ankjærgaard, M. Jain, R. Chen, Thermal dependence of time-resolved blue light stimulated luminescence in Al₂O₃:C. J. Lumin. **136**, 270–277 (2013)

31. G. Kitis, Confirmation of the influence of thermal quenching on the initial rise method in alpha Al₂O₃:C. Physica Status Solidi (a) **191**(2), 621–627 (2002)

32. G. Kitis, G.S. Polymeris, I.K. Sfampa, M. Prokic, N. Meriç, V. Pagonis, Prompt isothermal decay of thermoluminescence in Mg₄BO₇: Dy, Na and Li₄BO₇:Cu, in dosimeters. Radiat. Meas. **84**, 15–25 (2016)

33. A.J.J. Bos, T.M. Piters, J.M. Gómez Ros, A. Delgado, An intercomparison of glow curve analysis computer programs: II. Measured glow curves. Radiat. Prot. Dosim. **51**(4), 257–264 (1994)

34. V. Pagonis, *Luminescence: Data Analysis and Modeling Using R* (Use R! Springer International Publishing, 2021)

## 4.3 量子隧穿与最近邻分布

过去十年间，在理解长石、磷灰石及其他天然材料发光信号行为方面，实验和理论均取得了重大进展。量子力学隧穿及其相关的发光信号“异常衰减”现象，现已公认是这些材料中的主导机制（例如，参见 Pagonis 等人 [9]）。

在 TLT 模型中，通常考虑晶体中电子和正电荷的随机分布，并引入最近邻距离分布的概念。这种随机分布中的正电荷可以是离子、空穴，或更一般地称为受体。

基于电子和正电荷随机分布的量子隧穿模型有两个常见假设：(a) 电子从施主隧穿到最近的正电荷；(b) 在隧穿过程的所有时刻，电子浓度都远低于正电荷浓度。由于这一假设，在隧穿过程中，正电荷的浓度 $\rho$（受体/$m^3$）实际上将保持恒定，该浓度可用于表征系统。

在 TLT 模型中，量子隧穿机制可以直接在空穴和电子的这种随机分布中，从系统的基态发生。被俘获的电子隧穿到正电荷的单位时间概率 $P(r)$（单位 $s^{-1}$）由波函数的指数衰减行为给出（Tachiya 和 Mozumder [10]）：

$$P(r) = s \exp(-r/a)$$

其中频率参数 $s$（$s^{-1}$）表征了该陷阱的隧穿过程，长度 $a$（m）代表波函数基态的衰减长度。隧穿长度 $a$ 的倒数称为势垒穿透常数 $\alpha = 1/a$（$m^{-1}$）。

现在引入两个无量纲量 $r'$ 和 $\rho'$ 来代替 $r$ 和 $\rho$。首先，定义一个无量纲距离参数 $r'$：

$$r' = (4\pi\rho/3)^{1/3} r$$

其中 $\rho$（受体/$m^3$）表示材料中单位体积内复合中心的数密度，$r$ 是实际的施主-受体距离。注意 $r'$ 与距离 $r$ 成正比，只是按一个依赖于受体密度 $\rho$ 的因子 $(4\pi\rho/3)^{1/3}$ 进行了缩放。其次，还引入一个无量纲受体密度参数 $\rho'$：

$$\rho' = (4\pi\rho/3) a^3$$

其中 $a$ 是隧穿长度。注意 $\rho'$ 与受体密度 $\rho$ 成正比，只是按一个“单位隧穿体积” $4\pi a^3/3$ 进行了缩放。

作为一个具体例子，让我们考虑一个边长为 $d = 100$ nm 的立方体，其中包含 50 个电子和 300 个复合中心（受体），类似于图 4.3a 所示的立方体。例如，通过指定隧穿距离 $a = 0.11$ nm，其倒数代表隧穿参数 $\alpha = 1/a = 9 \times 10^9$ m$^{-1}$，可以确定此例中的物理过程。该立方体中的受体密度为 $\rho = 300/d^3 = 3 \times 10^{23}$（受体/m$^3$）。那么无量纲受体密度为 $\rho' = (4\pi\rho/3) a^3 = 1.67 \times 10^{-6}$。这个值是长石中基态隧穿过程的典型值。

对于缺陷的随机分布，最近邻分布由在半径为 $r$ 的球体内找不到邻居的泊松概率给出（例如，参见 Jain 等人 [2]）：

$$g(r) = 4\pi\rho r^2 \exp\left[-4\pi\rho/3 (r)^3\right] \tag{4.4}$$

通过使用无量纲长度 $r'$ 和无量纲受体密度 $\rho'$，该分布变为：

> **最近邻分布**

$$g(r') = 3 (r')^2 \exp\left[-(r')^3\right] \tag{4.5}$$

代码 4.1 计算了上述讨论的立方体中电子与受体之间距离的最近邻分布。该代码使用 Python 包 `scipy.spatial.distance` 中的函数 `cdist(x,y)` 来计算每对电子和正电荷之间的最近邻距离，并生成图 4.3b 所示的系统最近邻分布直方图。从 Python 包 `mpl_toolkits.mplot3d` 导入 `Axes3D` 用于启用数据的 3D 投影，`ax.scatter` 绘制了图 4.3a 中电子（圆圈）和受体（三角形）的随机位置。

必须注意，方程 (4.5) 中的分布 $g(r')$ 是一个纯粹的*几何*概念，没有与之相关的特定物理过程。系统的*物理*包含在隧穿长度 $a$ 中，将在下一节中讨论。

## 代码 4.1 最近邻分布

```python
# The nearest neighbors distribution
# Fig 1 in Pagonis and Kulp paper
from scipy.spatial.distance import cdist
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from mpl_toolkits.mplot3d import Axes3D
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')
ne, nh, side, a = 100, 500, 100e-9, 0.11e-9
fig = plt.figure()
ax = fig.add_subplot(121, projection='3d', xlabel='x [nm]', ylabel='y [nm]')
pose = side * np.random.rand(ne, 3)
posh = side * np.random.rand(nh, 3)
x, y, z = 1e9 * pose[:, 0], 1e9 * pose[:, 1], 1e9 * pose[:, 2]
ax.scatter(x, y, z, c='red', marker='o')
plt.title("(a)")
x, y, z = 1e9 * posh[:, 0], 1e9 * posh[:, 1], 1e9 * posh[:, 2]
ax.scatter(x, y, z, c='blue', marker='^')
ax = fig.add_subplot(122)
distances = cdist(pose, posh)
rho = nh / (side ** 3.0)
rhoprime = (4 * np.pi * rho / 3) * (a ** 3.0)
mindistances = 1e9 * np.array([min(xi) for xi in distances])
plt.hist(mindistances, 12)
plt.title("(b)")
plt.tight_layout()
x = np.arange(0.0, 17.0e-9, .3e-9)
rprime = (4 * np.pi * rho / 3) ** (1 / 3) * x
plt.plot(x * 1e9, 17 / 0.4 * (rprime ** 2.0) * np.exp((-rprime ** 3.0)), linewidth=2)
plt.xlabel('Nearest neighbor distance [nm]')
plt.ylabel('Distribution')
plt.tight_layout()
plt.show()
```

## 4.4 四种具有一级动力学的 TLT 模型概述

为了研究长石中的发光信号，已经探讨了几种类型的模型，其中四种模型如图 4.4 所示。第一种量子力学隧穿被认为直接发生

## 4.4 四种一级动力学TLT模型概述

![](img/6c9bb36e5edd70ac8a86661c479d11aa_142_0.png)

从陷阱的基态出发，如图4.4a所示。在本书中，我们将此类模型称为基态隧穿（GST）模型，它最初由Tachiya和Mozumder [10]在化学反应动力学的背景下提出。数十年后，该模型被证明与发光信号的幂律型衰减相关（Huntley [12]）。

Huntley和Lian [13]提出了GST模型的扩展，其示意图如图4.4b所示。这些作者提出了一个微分方程来描述自然辐照和异常衰减效应对长石发光的共同影响，Li和Li [14]对该模型进行了详细研究。我们将此模型称为辐照基态隧穿（IGST）模型。Kars等人[15]应用Huntley和Lian [13]的模型构建了IRSL信号的未衰减和自然剂量响应曲线（DRCs）。

第三种量子力学隧穿被认为通过电子-空穴对系统的激发态进行，如图4.4c所示。历史上，Thioulouse等人[16]以及Chang和Thioulouse [17]首先考虑了此类模型。近30年后，Jain等人[2]开发了一个通用的动力学模型，该模型量化了随机分布的施主-受主对内的局域复合。我们将此类模型称为激发态隧穿（EST）模型。请注意，为简便起见，我们将电子-空穴对或施主-受主对统称为电子-空穴对。

第四种模型由Brown等人[3]最近为低温热年代学目的而开发，其示意图如图4.4d所示。这些作者扩展了Jain等人[2]的原始EST模型，以包含辐照过程。该模型同样使用微分方程来描述辐照、量子隧穿和热激发效应的共同作用。我们将此模型称为热辅助激发态隧穿（TA-EST）模型。

在本章的剩余部分，我们将总结这四种模型的数学描述，指出它们的异同，并展示每个模型可用的近似解析方程。

关于这些模型及其使用R函数实现的更多细节，读者可参考Pagonis等人[4]的近期论文以及Pagonis [5]的R语言书籍。

## 4.5 基态隧穿——异常衰减效应

对长石进行的广泛实验和建模研究揭示了可变的局域隧穿复合概率。具有主要实际意义的是主要在长石和磷灰石样品中观察到的发光信号的“异常衰减”，因为它们在发光测年研究中具有重要性（Lamothe等人[18]及其参考文献）。这种异常衰减效应现在被认为是由于从陷阱基态到发光中心的量子力学隧穿引起的（Visocekas等人[19, 20]）。

在GST模型中，隧穿机制发生在空穴和电子的随机分布中，跃迁直接从系统的基态发生。如本章前面所讨论的，被捕获电子隧穿到正电荷的单位时间概率$P(r')$（$s^{-1}$）由Tachiya和Mozumder [10]给出：

$$P(r) = s \exp(-r/a)$$

该模型中的隧穿寿命$\tau(r') = 1/P(r')$（单位：秒）是$P(r')$的倒数。在此方程中代入无量纲量$r'$和$\rho'$，我们得到

$$\tau(r') = s^{-1} \exp\left[(\rho')^{-1/3} r'\right]$$

隧穿寿命$\tau$（秒）取决于距离参数$r'$。基态中电子的瞬时浓度记为$n(r', t)$，它既取决于经过的时间$t$，也取决于距离参数$r'$。这里的物理图像是，随着时间$t$的推移，电子首先会快速隧穿到最近邻。随着系统中电子和空穴数量的减少，电子必须在晶体中隧穿更远的距离，因此隧穿过程变慢，隧穿寿命增加。

基态中电子的分布$n(r', t)$根据微分方程（Tachiya和Mozumder [10]）随$r'$和$t$变化：

$$\frac{\partial n(r', t)}{\partial t} = -n(r', t) s \exp\left[-(\rho')^{-1/3} r'\right]$$

我们假设在时间$t = 0$时，距离分布由式(4.5)给出的最近邻分布$g(r') = 3(r')^2 \exp\left[-(r')^3\right]$给出。此一阶微分方程的解，*对于恒定的距离参数$r'$*，是简单的指数函数：

$$n(r', t) = n_0 3(r')^2 \exp\left[-(r')^3\right] \exp\left[-s t \exp\left[-(\rho')^{-1/3} r'\right]\right]$$

其中$n_0$是材料在时间$t = 0$时被填充陷阱的初始浓度。在本章讨论的所有四种模型中，$n_0$的值被视为一个比例因子，因为我们感兴趣的是陷阱填充比$n(t)/n_0$，而不是$n_0$的实际值。

时间$t$时被捕获电子的*总*浓度，通过对变量$r'$的所有可能值进行数值积分来计算（参见Huntley [12]）：

$$n(t) = \int_{0}^{\infty} n(r', t) dr' \quad (4.10)$$

并使用式(4.9)：

$$n(t) = n_0 \int_{0}^{\infty} 3(r')^2 \exp\left[-(r')^3\right] \exp\left\{-s \exp\left[-(\rho')^{-1/3} r'\right] t\right\} dr' \quad (4.11)$$

代码4.2展示了使用式(4.9)获得的分布示例，该分布是无量纲距离$r'$的函数，并在隧穿过程开始后的时间$t = 0, 10^2, 10^4, 10^6$年时计算，结果如图4.5所示。粗实线表示时间$t = 0$时的初始峰形对称分布$g(r')$。图4.5和代码4.2中使用的参数值是长石中基态隧穿的典型值，$\rho' = 1 \times 10^{-6}$和$s = 3 \times 10^{15} \text{ s}^{-1}$。图4.5中急剧上升的虚线代表量子隧穿过程中的“移动隧穿前沿”（Huntley [12]）。该隧穿前沿的特征形状是式(4.9)中出现的两个函数的乘积，即急剧上升的双指数函数$\exp\left[-s t \exp\left[-(\rho')^{-1/3} r'\right]\right]$和对称的最近邻分布$3(r')^2 \exp\left[-(r')^3\right]$（详见Pagonis和Kitis [21]的讨论）。

代码4.2中的函数`findDistr(tim)`通过在GST模型内使用式(4.9)来评估异常衰减期结束时的距离分布$g(r')$。

### 代码4.2 最近邻分布的时间演化

```python
# Time evolution of the nearest neighbors distribution
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
s=3e15            # frequency factor
rho=1e-6          # rho-prime values 0.005-0.02
rc=0.0            # for freshly irradiated samples, rc=0
times=(0,3.154e9,3.154e11,3.154e13)    # times in seconds
rprimes=np.arange(0,2.2,0.002)          # rprime=0-2.2
##### function to find distribution of distances ###
def findDistr(tim):
    return 3*(rprimes**2.0)*np.exp(-(rprimes**3.0))*\
    np.exp(-np.exp(-(rho**(-1/3))*rprimes)*s*tim)
distribs=[findDistr(x) for x in times]
plt.plot(rprimes,distribs[0],'-',c='black',linewidth=4,\
label=r't=0')
plt.plot(rprimes,distribs[1],'+-',c='r',label=r'10$^{2}$ a')
plt.plot(rprimes,distribs[2],'--',c='b',label=r'10$^{4}$ a')
plt.plot(rprimes,distribs[3],label=r'10$^{6}$ a')
plt.ylim(0,1.3)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Nearest neighbor Distribution g(r$^{\prime}$)')
plt.xlabel('Dimensionless distance r$^{\prime}$')
plt.title('Time evolution of nearest neighbor distribution')
plt.tight_layout()
plt.show()
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_146_0.png)

图4.5 基于式(4.9)的不同时间$t = 0, 10^2, 10^4, 10^6$年时最近邻分布的示例。黑色实线代表时间$t = 0$时的近似对称分布$g(r')$。随着时间增加，“隧穿前沿”是几乎垂直的线，随着越来越多的电子在更大的距离$r'$处复合，该线向右移动。更多示例参见Pagonis等人[4]。

我们现在讨论如何通过使用式(4.11)对变量$r'$的所有可能值进行数值积分来评估时间$t$时被捕获电子的总浓度$n(t)$。我们将此方程写为：

$$n(t) = n_0 \int_{0}^{\infty} g(r') \exp[-s_{eff}(r') t] dr' \quad (4.12)$$

其中我们定义了有效频率因子$s_{eff}(r')$：

$$s_{eff}(r') = s \exp\left[-(\rho')^{-1/3} r'\right] \quad (4.13)$$

方程 (4.12) 可以解释为若干衰减指数函数 $A \exp(-\lambda t)$ 的求和，其中每个指数函数具有由 $g(r')$ 给出的不同振幅和不同的有效衰减常数 $\lambda = s_{eff}(r')$。在代码 4.3 及其他类似代码中，我们通过使用对不同 $r'$ 值的*求和*来计算方程 (4.12) 中的积分，而非进行形式上的积分。出于所有实际目的，求和可以进行到最大距离参数 $r' = 2.2$，这是函数 $g(r')$ 范围的上限。关于使用蒙特卡洛技术实现此方法的详细研究，请参阅 Pagonis 等人 [22] 的文献。在此方法中，通过将若干指数函数相加来评估方程 (4.12) 中的函数 $n(t)$，如下所示：

$$n(t) = n_0 \sum_{r'=0}^{r'=2.2} 3 (r')^2 \exp\left[-(r')^3\right] \exp\left[-s_{eff}(r') t\right] \Delta r' \quad (4.14)$$

参数 $\Delta r'$ 是一个适当的小间隔，其典型小值为 $\Delta r' = 0.01$。方程 (4.14) 中所示的求和与方程 (4.12) 中更精确的数值积分进行了比较，两种方法的数值结果吻合度优于 1%。我们将在本章讨论的几个模型中使用这种求和方法。

代码 4.3 是对异常衰减效应的模拟，其典型输出如图 4.6 所示。R 语言中的类似代码在 Pagonis 等人 [4, 5] 中有所讨论，并可通过 Zenodo 引用的 GitHub 仓库找到，网址为 http://doi.org/10.5281/zenodo.4429270。

代码 4.3 定义了 $s$ 和 $\rho'$ 的值，参数 *times* 代表隧道过程开始后的衰减时间。假设这是一个初始未衰减的样品，在时间 $t = 0$ 时由方程 (4.5) 给出的几乎对称的未衰减距离 $r'$ 分布描述。代码定义了一个向量 *rprimes*，对应于从 $r' = 0$ 到最大值 $r' = 2.2$ 的 $r'$ 值，步长为 $dr' = 0.01$。代码的这一部分还确定了我们为了计算 $n(t)$ 需要相加多少个指数函数。例如，在 $r' = 0$ 到 $r' = 2.2$、步长为 $\Delta r' = 0.01$ 的情况下，我们总共相加了 220 条指数曲线。函数 *nrprimet(tim, rprimes)* 计算方程 (4.9) 中所示的浓度 $n(r', t)$。

图 4.6 显示了在隧道过程开始后时间间隔 $t = 0 - 2 \times 10^4$ 年内的剩余电荷 $n(t)$。所使用的参数值是长石中基态隧道的典型值，$\rho' = 10^{-6}$、$1.5 \times 10^{-6}$ 和 $s = 3 \times 10^{15} \text{ s}^{-1}$。图 4.6 显示，在 $\rho' = 10^{-6}$ 的情况下，20,000 年后约有 76% 的初始电荷保留下来，而当 $\rho' = 1.5 \times 10^{-6}$ 时，样品中约有 68% 的电荷保留下来。

## 代码 4.3 GST 模型中 n(t) 的数值评估

```python
#Example of summing exponentials to obtain n(t) in GST
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
### function to find n(r',t) at time t and at distance r'###
def nrprimet(tim,rprime):
    seff=s*np.exp(-(rho**(-1/3))*rprime)
    nt=3*(rprime**2.0)*np.exp(-(rprime**3.0))*\
    np.exp(-seff*tim)
    return nt*dr
s=3e15                        # GST
dr=0.01                       # interval in r'
rprimes=np.arange(0,2.2,dr)   # rprime=0-2.2
y=24*3600*365                 # year in s
times=10e3*y*np.linspace(0.01,2,30)
rho=1e-6                      # acceptor density
u=np.array([[nrprimet(x,rprimes[i]) for x in times]\
for i in range(len(rprimes))])
timesy=[i /y for i in times]
plt.plot(timesy,sum(u),'o',c='b',label=r'$\rho$'+'"'+'='+'1x10$^{-6}$')
ts=y*np.arange(0,2e4,10)
plt.plot(ts/y,np.exp(-rho*np.log(1.8*s*ts)**3.0))
plt.ylim(0.5,1)
plt.ylabel('Remaining charge  n(t)/no')
plt.xlabel('Elapsed time t [a]')
plt.title('Loss of charge in GST model')
rho=1.5e-6                    # acceptor density
u=np.array([[nrprimet(x,rprimes[i]) for x in times]\
for i in range(len(rprimes))])
plt.plot(timesy,sum(u),'^',c='r',label=\
r'$\rho$'+'"'+'=1.5x10$^{-6}$')
plt.plot(ts/y,np.exp(-rho*np.log(1.8*s*ts)**3.0))
leg = plt.legend()
plt.text(.95e4,.95,'Acceptor density')
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

在实验上，我们感兴趣的是测量样品在自然界或实验室中经过长时间基态隧道后的热释光信号。这被称为残余热释光（RTL）信号，我们将在本章后面讨论 EST 模型时再进行讨论。

在下一节中，我们将讨论 GST 模型的*近似*解析版本（Tachiya 和 Mozumder [10]，Huntley [12]）。

![图 4.6 通过对方程 (4.9) 中的 $n(r', t)$ 进行数值积分，得到时间 $t$ 时剩余俘获电子的总浓度 $n(t)$。实线代表解析方程 (4.16)。这是对长石中 AF 现象的演示](img/6c9bb36e5edd70ac8a86661c479d11aa_149_0.png)

## 4.6 GST 模型的近似解析解：Huntley 方程

在 GST 模型的近似版本中，引入了一个临界寿命 $\tau_c$ 和相应的临界半径 $r'_c$ 来描述物理系统的行为。从物理角度来看，这种近似意味着在时间 $t = \tau_c$ 时，临界半径 $r = r'_c$ 内的所有电子已经复合，而距离 $r' > r'_c$ 内的所有电子仍然存在于系统中。从几何上看，这种近似对应于将图 4.5 中的虚线隧道前沿线替换为一条垂直线。数学上，临界距离的值为：

$$r'_c = (\rho')^{1/3} \ln (zs t) \quad (4.15)$$

其中 $z = 1.8$ 是一个校正因子，由 Huntley [12] 任意引入，但后来由 Pagonis 和 Kitis [21] 从数学上进行了解释。在图 4.5 的例子中，我们看到 100 年后，代表隧道前沿的几乎垂直的线已经移动到临界半径 $r'_c \simeq 0.6$。我们可以通过代入此示例中的参数值，使用方程 (4.15) 来验证这个值：

$$r'_c = (\rho')^{1/3} \ln (zs t) = (10^{-6})^{1/3} \ln \left[1.8(3 \times 10^{15}) (100 \times 3.154 \times 10^7)\right] = 0.58$$

这与图 4.5 一致。在这个基态隧道的近似模型中，以下 Huntley 方程表达了地质时间尺度上基态中载流子的浓度 $n(t)$（Tachiya 和 Mozumder [10]，Huntley [12]）：

> **由于基态隧道导致的电荷损失**

$$n(t) = n_0 \exp \left(-\rho' \ln [z \, s \, t]^3\right) \quad (4.16)$$

代码 4.4 绘制了三个不同无量纲受主密度 $\rho' = 10^{-6}, 5 \times 10^{-6}, 10^{-5}$ 下的 Huntley 方程 (4.16)。随着图 4.7 中 $\rho'$ 的增加，电荷损失速率增加。此外，初始的快速电荷损失之后是“长尾”衰减，这是量子隧穿现象的特征。近似解析方程 (4.16) 也作为实线绘制在图 4.6 中，它与上一节通过对无量纲距离参数 $r'$ 进行积分获得的数值结果非常吻合。

## 代码 4.4 基态隧道：剩余电子 n(t)

```python
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# Simulate Loss of charge due to ground state tunneling (GST)
z=1.8                # constant in GST model
s=3e15               # frequency factor
years=1000           # number of years elapsed
elapsedt=3.154e7*years  # change years to seconds
times=np.arange(1,elapsedt,1e6)    # times in seconds
rhos=[1e-6,5e-6,1e-5]              # rho-prime values
##### function to find n(t) ###
def n(rho):
    return 100*np.exp(-rho*(np.log(z*s*times)**3.0))
ns=[n(x) for x in rhos]
plt.plot(times/3.154e7,ns[0],'-',c='black',\
linewidth=2,label=r'$\rho$'+'"'+'=10^{-6}$')
plt.plot(times/3.154e7,ns[1],'-.',c='r',\
linewidth=2,label=r'$\rho$'+'"'+'=5x10^{-6}$')
plt.plot(times/3.154e7,ns[2],'--',c='b',\
linewidth=2,label=r'$\rho$'+'"'+'=10^{-5}$')
leg = plt.legend()
plt.ylim(0,120)
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Elapsed time t [a]')
plt.ylabel('Remaining electrons [%]')
plt.title('Loss of charge in ground state tunneling')
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_151_0.png)

图 4.7 基于 Huntley 方程 (4.16)，展示了不同无量纲受主密度 $\rho' = 10^{-6}, 5 \times 10^{-6}, 10^{-5}$ 下，因基态隧穿导致的电荷损失示例。随着 $\rho'$ 增加，电荷损失速率也随之增加。随着时间 $t$ 的推移，初始的快速电荷损失之后是“长尾”衰减，这是量子隧穿现象的特征。另见 Pagonis 等人 [4]。

```python
plt.tight_layout()
plt.show()
```

## 4.7 异常衰减与受主密度 $
ho'$ 的值

发光研究中一个主要关注点是发光信号的“异常衰减”，这在长石和磷灰石中普遍存在（Lamothe 等人 [18]，及其参考文献）。大量研究提供了非常有力的证据，表明异常衰减效应是由于从陷阱基态到发光中心的量子力学隧穿（Visocekas 等人 [20, 23]）。

Pagonis 和 Kitis [21] 讨论了分析异常衰减效应的传统方法，其中辐照结束后发光信号的衰减表示为（Li 和 Li [14], Polymeris 等人 [24], Lamothe 等人 [18]）：

$$\frac{L}{L_c} = 1 - \frac{g}{100} \log_{10} \left( \frac{t}{t_c} \right) \quad (4.17)$$

或者，使用自然对数函数代替以 10 为底的对数（Polymeris 等人 [24]）：

$$\frac{L}{L_c} = 1 - K \ln \left( \frac{t}{t_c} \right)$$

$$g = 230.2 K$$

其中无量纲 g 因子描述了每个时间数量级（decade）发光信号损失的百分比，$t_c$ 是进行第一次测量 $L_c$ 的时间。在实际情况下，人们将剩余发光信号 $L$ 绘制为 $\log_{10}(t)$ 的函数，该图线性部分的斜率即为数量级 g 因子。根据此定义，g 值取决于进行第一次测量的确切时间点（$t_c$），以及对实验数据线性部分的选择（更详细的讨论见 Li 和 Li [14]）。

Pagonis 和 Kitis [21] 推导出了 $g_{50}$ 值（在发光信号降低 50% 的点）与材料中受主密度参数 $\rho'$ 之间的以下关系：

$$g_{50} = 2.7035 (\rho')^{1/3}$$

使用 $\rho' = 3 \times 10^{-6}$ 的值，该方程给出 $g = 0.039 = 3.9\%$ 每数量级，与实验数据一致（Huntley 和 Lian [13], Huntley 和 Lamothe [25]）。

相比之下，使用 $\rho' = 5 \times 10^{-3}$ 的值，该方程给出一个非常高的因子 $g = 0.462 = 46.2\%$ 每数量级，这与各种磷灰石的激发态隧穿实验数据一致。Pagonis 和 Kitis [21] 通过拟合几种已知表现出严重异常衰减效应的磷灰石的实验数据，测试了这个新的 $g_{50}$ 解析方程 (4.20)。

对长石的实验工作表明，表征长石和磷灰石的无量纲受主密度 $\rho'$ 存在两个不同的值范围。人们观察到要么是低密度值 $\rho' \sim 10^{-6}$，这解释了室温下的异常衰减现象（例如见 Li 和 Li [14]），要么是高得多的值 $\rho' \sim 10^{-3}$，这解释了*激发态*隧穿现象。$\rho'$ 的第二个值比第一个值大约三个数量级。例如，参见 Pagonis 等人 [26] 对 23 个长石样品的 CW-IRSL 信号进行的详细实验研究，该研究确定了 $\rho' = 0.002 - 0.01$ 的范围。Sfampa 等人 [27, 28]、Kitis 等人 [29]、Sahiner 等人 [30] 和 Pagonis 等人 [31] 对一组 10 种长石进行了进一步广泛的实验工作，他们通过分析 TL、CW-IRSL 和 LM-IRSL 信号，发现了参数 $\rho'$ 的类似值范围。这些类型的信号被认为涉及激发态类型的机制。

Pagonis 等人 [32] 讨论了无量纲密度 $\rho'$ 这两个值范围的可能物理基础。低值 $\rho' = 10^{-6}$ 很可能是由于方程 (4.1) 中隧穿常数 $a$ 的值较小，约为 $a = 0.2$ nm。

同样，高值 $\rho' = 10^{-3}$ 可能是由于方程 (4.1) 中隧穿常数 $a$ 大得多，约为 $a = 2$ nm。这些更高的隧穿长度值是由于被俘获电子的激发态波函数在空间上延伸范围大得多。关于长石的晶体结构和相应波函数的讨论，读者可参考 Poolton 等人 [33, 34] 的两篇优秀论文。

Poolton 等人 [33, 34] 考虑了固体中最简单的电子俘获缺陷，它由一个被位于缺陷中心的单个正电荷俘获的单个电子组成。这些作者讨论了这个简化模型如何与 Poolton 等人 [34] 图 4.2b 所示的钠长石晶体 $NaAlSi_3O_8$ 的晶体结构一致。通过使用这个简单的类氢模型，他们能够计算出基态和激发态之间的能量差为 $E = 1.48$ eV，与 IRSL 实验中 $E = 1.41-1.47$ eV 范围内的实验值非常接近。

这些作者得出结论，在新鲜辐照的样品中，复合主要通过从电子陷阱的基态隧穿发生，正电荷被俘获在晶胞内。在辐照后电荷已衰减的样品中，Poolton 等人 [33, 34] 得出结论，隧穿复合将主要从激发态发生，距离要大得多，至少远离电子陷阱一个晶胞。他们还评估并绘制了类氢钠原子基态的波函数，其表达式为：

$$\psi(r) = A \exp(-r/a) \qquad (4.21)$$

隧穿长度 $a$ 表示波函数下降到其最大值的 $1/e = 37\%$ 时的距离 $r$，约为 $a \approx 1.6$ Å（Poolton 等人 [34]）。Poolton 等人 [34] 的图 4.2a 显示，基态隧穿的最大隧穿复合概率出现在该隧穿距离 $a$ 附近。

Sfampa 等人 [35] 使用他们研究的四个长石样品的平均实验晶胞体积 $V_s = 713.7$ Å$^3$，估算了有效受主密度 $\rho$ 和相应的密度参数 $\rho'$。他们假设每个晶胞有一个 Na 受主原子，如 Poolton 等人 [34] 图 4.2b 中的晶体结构所示。那么有效电荷密度为 $\rho = (1 \text{ 受主}/V_s) = 1.4 \times 10^{27}$ m$^{-3}$，根据方程 (4.3) 中 $\rho'$ 的定义：

$$\rho' = \frac{4}{3} \pi \rho a^3 = \frac{4}{3} \pi \cdot 1.4 \times 10^{27} \text{ m}^{-3} \cdot (1.6 \times 10^{-10} \text{ m})^3 = 0.024$$

这个 $\rho'$ 值与 Sfampa 等人 [35] 的 IRSL 实验数据以及 Pagonis 等人 [31] 最近的综合研究中获得的平均值 $\rho' = 0.011 \pm 0.004$ 处于同一数量级。该值也与 Pagonis 等人 [26] 通过分析一组 23 种不同来源长石的 CW-IRSL 信号获得的平均值 $\rho' = 0.002 - 0.01$ 一致。此外，这个 $\rho'$ 的估计值也与 Kitis 等人 [29] 通过分析长石中的 TL 数据和 CW-IRSL 信号获得的值一致。在 TL 的情况下，我们可能预期有效的隧穿长度 $a$ 可能会稍大一些，这是由于晶体中的热辅助过程（Poolton 等人 [33]），以及从缺陷激发态的隧穿。

上述讨论引出了两个基本问题：在模拟长石的发光信号时，我们应该使用哪个受主密度参数 $\rho'$ 的值（$\rho' \sim 10^{-6}$ 还是 $\rho' \sim 10^{-3}$）？此外，当我们分析实验发光信号时，我们应该预期什么样的 $\rho'$ 值？从上面的讨论，我们可以得出结论，较低的 $\rho'$ 值（约 $10^{-6}$）很可能对应于基态波函数在空间上较小的延伸范围，并与较小的隧穿长度 $a \sim 0.2$ nm 相关。这个较小的 $\rho' \sim 10^{-6}$ 值因此适用于分析和模拟实验室和自然界中的室温现象（异常衰减、辐照等）。

另一方面，我们可以得出结论，较高的 $\rho'$ 值（约 $10^{-3}$）可能对应于激发态波函数在空间上较大的延伸范围，它们与较大的隧穿长度 $a \sim 2$ nm 相关。这个较高的 $\rho' \sim 10^{-3}$ 值因此适用于模拟例如在实验室中测量的 TL 信号，这些信号很可能通过系统的激发态进行，因为它们涉及升高的样品温度。这个较高的 $\rho'$ 值也适用于描述 CW-IRSL 和 LM-IRSL 信号，这些信号被认为也从系统的激发态进行。

## 4.8 基态隧穿与样品辐照的同时发生

Li 和 Li [14] 将 Huntley 和 Lian [13] 的模型应用于实验室辐照和天然辐照长石的广泛实验和建模研究。Li 和 Li [14] 的建模结果以积分方程的形式表示，需要对模型中的供体-受体距离进行数值积分。后来，Kars 等人 [15] 应用 Huntley 和 Lian [13] 的模型构建了未衰减和天然剂量响应曲线（DRCs）的 IRSL 信号。基于他们的建模和实验结果，Kars 等人 [15] 提出了一种新的异常衰减效应校正方法，他们的模型预测了已达到野外饱和的样品的异常衰减率。

Li 和 Li [14] 使用以下微分方程研究了辐照和隧穿的同时效应：

$$\frac{\partial n(r', t)}{\partial t} = \frac{\dot{D}}{D_0} \left[ N(r') - n(r', t) \right] - n(r', t) s \exp\left[ - (\rho')^{-1/3} r' \right] \quad (4.22)$$

其中 $s$ ($s^{-1}$) 是表征基态隧穿过程的频率，$\dot{D}$ (Gy/s) 是剂量率，$D_0$ (Gy) 是样品的特征剂量。该方程适用于以非常慢的剂量率 $\dot{D}$ (Gy/s) 在自然界中辐照的样品。

其量级约为 $10^{-11}$ Gy/s，同时也适用于实验室中使用的更高剂量率（约 0.1 Gy/s）辐照的样品。参数 $N(r') = N g(r')$ 表示对应于距离参数 $r'$ 的陷阱总浓度，而 $N$ 是样品中陷阱的总数。该方程中的其余参数与上一节具有相同的含义。

方程 (4.22) 右侧的第一项表示由于辐照导致的浓度 $n(r', t)$ 的增加速率，而第二项则表示由于基态隧穿效应导致的浓度 $n(r', t)$ 的减少。对于恒定的距离参数 $r'$ 且初始时陷阱为空（即 $n(r', 0) = 0$）的情况，一阶微分方程 (4.22) 的解是以下饱和指数函数：

$$n(r', t) = N g(r') \frac{\dot{D}}{D_0 s_{eff}(r') + \dot{D}} \left[ 1 - \exp \left\{ - \left[ \frac{\dot{D}}{D_0} + s_{eff}(r') \right] t \right\} \right] \quad (4.23)$$

为简化表述，我们将该过程的有效频率 $s_{eff}(r')$（单位：s$^{-1}$）定义为：

$$s_{eff}(r') = s \exp \left[ - (\rho')^{-1/3} r' \right] \quad (4.24)$$

时间 $t$ 时被俘获电子的总浓度 $n(t)$，通过对变量 $r'$ 的所有可能值进行数值积分来计算：

$$n(t) = \int_{0}^{\infty} n(r', t) dr' \quad (4.25)$$

$$n(t) = \int_{0}^{\infty} N g(r') \frac{\dot{D}}{D_0 s_{eff}(r') + \dot{D}} \left[ 1 - \exp \left\{ - \left[ \frac{\dot{D}}{D_0} + s_{eff}(r') \right] t \right\} \right] dr' \quad (4.26)$$

Li 和 Li [14] 的建模结果就是用这类积分方程表示的，这需要对模型中的距离 $r'$ 进行数值积分。正如本章前面提到的，本章介绍的代码将通过使用对距离 $r'$ 的精确有限求和来替代这些数值积分，从而避免进行这些积分。

方程 (4.26) 可以解释为多个饱和指数函数 $A [1 - \exp(-\lambda t)]$ 的和，其中每个指数函数具有不同的、与 $g(r')$ 成正比的振幅，以及不同的有效衰减常数 $\lambda = s_{eff}(r')$。在代码 4.5 中，我们通过对不同的 $r'$ 值进行求和来计算积分，而不是进行正式的积分。求和使用 Python 中的 sum() 函数执行。

代码 4.5 的结果如图 4.8 所示，对应于不同的无量纲受主密度 $\rho' = 10^{-6}, 2 \times 10^{-6}, 3 \times 10^{-5}$。

## 代码 4.5 IGST 模型中 n(t) 的数值计算

```python
#Example of summing exponentials to obtain n(t)in IGST model
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
### function to find n(r',t) at time t and at distance r'###
def nrprimet(tim,rprime,rho):
    seff=s*np.exp(-(rho**(-1/3))*rprime)
    expsoln=3*(rprime**2.0)*np.exp(-(rprime**3.0))*\
    X/(Do*seff+X)*(1-np.exp(-(X/Do+seff)*tim))
    return expsoln*dr
s=2e15                        # frequency factor
Do=1600                       # D0 in Gy
X=2.85/(1000*365*3600*24)     # natural dose rate 2.85 Gy/ka
dr=0.1                        # interval in r'
rprimes=np.arange(0,2.2,dr)   # rprime=0-2.2
y=24*3600*365                 # year in s
times=1e6*y*np.linspace(0,2,20)
timesy=[i /y for i in times]
rhos=[1e-6,2e-6,3e-6]         # rho-prime values 0.005-0.02
styls=['o','^','+']
for j in range(3):
    u=np.array([[nrprimet(x,rprimes[i],rhos[j]) for x in times]\
    for i in range(len(rprimes))])
    plt.plot(timesy,sum(u),styls[j],label=r'$\rho$='+str(rhos[j]))
    ts=y*np.arange(0,2.1e6,1e5)
    plt.plot(ts/y, (1-np.exp(-(X/Do)*ts))*np.exp(-rhos[j]*\
    np.log(Do*s/X)**3.0))
plt.ylim(0,1.2)
plt.ylabel('Percent of filled traps,  n(t)/N')
plt.xlabel('Elapsed time [a]')
plt.title('IGST model numerical integration')
leg = plt.legend()
plt.text(1.e6,1.12,'Acceptor density')
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

## 4.9 IGST 模型剂量响应的近似解析方程

在本节中，我们介绍由 Pagonis 和 Kitis [21] 开发的、用于 IGST 模型中长石样品剂量响应的近似解析方程。这些作者表明，Li 和 Li [14] 模型中用于剂量响应曲线 (DRCs) 的积分方程

140

4 量子隧穿过程的热释光：模型

![](img/6c9bb36e5edd70ac8a86661c479d11aa_157_0.png)

图 4.8 IGST 模型中方程 (4.23) 的 $n(r', t)$ 数值积分，以获得时间 $t$ 时被填充陷阱电子的总浓度 $n(t)$。实线代表解析方程 (4.27)

可以用以下解析方程替代，我们将其称为*衰减样品的发光信号剂量响应方程*（另见图 4.1）：

> **IGST 模型中衰减样品的剂量响应方程**

$$L_{\text{FADED}}(D) = M \left(1 - \exp[-D/D_0]\right) \exp\left[-\rho' \ln\left(\frac{D_0 s}{X}\right)^3\right] \quad (4.27)$$

其中 $L_{\text{FADED}}$ 是在异常衰减过程结束时测量的发光信号，$X$ 是自然辐照率，$D_0$ 是样品的特征未衰减剂量，$M$ 是陷阱位点的总数，项 $L_{\text{UNFADED}} = M \left(1 - \exp[-D/D_0]\right)$ 代表在没有任何衰减情况下本应获得的发光信号。衰减信号与未衰减信号的比值将取决于参数 $s$、$\rho'$、$D_0$ 和 $X$，并且等于：

> $$\frac{L_{\text{FADED}}(D)}{L_{\text{UNFADED}}(D)} = \exp\left[-\rho' \ln\left(\frac{D_0 s}{X}\right)^3\right] \quad (4.28)$$

图 4.9 显示了代码 4.6 中方程 (4.27) 的示例，展示了在 IGST 模型中，对于三种不同的无量纲受主密度 $\rho' = 10^{-6}, 2 \times 10^{-6}, 3 \times 10^{-6}$，在自然条件下同时辐照和衰减期间的剂量响应 $n(D)$。信号损失是由于基态隧穿造成的。随着 $\rho'$ 增加，电荷损失的速率增加，因为系统中电荷的平均距离将减小。隧穿频率 $s = 3 \times 10^{15} \text{ s}^{-1}$，特征剂量 $D_0 = 538 \text{ Gy}$，自然辐照率为 $X = 3 \text{ Gy/ka}$。

通过在方程 (4.28) 中使用 $\rho' = 3 \times 10^{-6}, s = 3 \times 10^{15} \text{ s}^{-1}, D_0 = 538 \text{ Gy}$ 和 $X = 3 \text{ Gy/ka}$ 的值，我们得到衰减比 = 0.438，即样品中保留了 43.8% 的原始信号。这与图 4.9 中的结果一致。

## 代码 4.6 自然条件下的同时辐照和异常衰减

```python
# Simultaneous irradiation and anomalous fading in nature
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
s=3e15                # frequency factor
Do=538                # D0 in Gy
X=3/(1000*365*3600*24)  # natural dose rate 3 Gy/ka
years=1000            # number of years elapsed
elapsedt=3.154e7*years  # change years to seconds
times=np.arange(1,elapsedt,1e6)        # times in seconds
rhos=[1e-6,2e-6,3e-6]        #rho-prime values
##### function to find n(t)
def n(rho):
    return (1-np.exp(-dose/Do))*np.exp(-rho*(np.log(Do*s/X)\
        **3.0))
dose=np.arange(1,3500,200)
ns=[n(x) for x in rhos]
plt.plot(dose,ns[0],'-',c='black',
linewidth=2,label=r'$\rho$'+'"'+'=1x10$^{-6}$')
plt.plot(dose,ns[1],'-.',c='r',
linewidth=2,label=r'$\rho$'+'"'+'=2x10$^{-6}$')
plt.plot(dose,ns[2],'--',c='b',
linewidth=2,label=r'$\rho$'+'"'+'=3x10$^{-6}$')
leg = plt.legend()
plt.ylim(0,1.20)
plt.text(1500,1.1,'Acceptor density')
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Natural dose [Gy]')
plt.ylabel('L$_{FADED}$(D)')
plt.title('Simultaneous irradiation and anomalous fading')
plt.show()
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_159_0.png)

**图 4.9** IGST 模型中衰减样品的剂量响应示例。衰减信号 $L_{\text{FADED}}$ 与自然条件下同时辐照和衰减期间累积的电荷 $n(t)$ 成正比，此处针对三种不同的无量纲受主密度 $\rho' = 10^{-6}, 2 \times 10^{-6}, 3 \times 10^{-6}$ 进行了绘制。随着 $\rho'$ 增加，电荷累积速率和相应的饱和信号*降低*。更多细节，请参见 Pagonis 和 Kitis [21]。

## 4.10 激发态隧穿现象（EST 模型）

历史上，EST 模型最初由 Thioulouse 等人 [16] 以及 Chang 和 Thioulouse [17] 提出。近 30 年后，Jain 等人 [2] 开发了一个通用的动力学模型，用于量化随机分布的施主-受主对内的局域复合。他们的能带模型如图 4.10 所示。复合通过施主的激发态与最近邻受主发生。Jain 等人 [2, 36] 以两种形式提出了该模型。在第一种精确版本的模型中，被俘获电子的浓度 $n(r', t)$ 在空间和时间上演化，而在第二种近似版本的模型中，浓度 $n(t)$ 仅在时间上演化。

该模型更通用的版本需要对微分方程进行多次数值积分，包括对距离 $r'$ 和时间变量 $t$ 的积分。

Jain 等人 [2] 的原始 EST 模型方程为：

$$\frac{\partial n_g (r', t)}{dt} = -A(t) n_g (r', t) + B n_e (r', t) \quad (4.29)$$

$$\frac{\partial n_e}{dt} = A(t) n_g (r', t) - B n_e (r', t) - \frac{n_e (r', t)}{\tau(r')} \quad (4.30)$$

## 4.10 激发态隧穿现象（EST模型）

![](img/6c9bb36e5edd70ac8a86661c479d11aa_160_0.png)

![](img/6c9bb36e5edd70ac8a86661c479d11aa_160_1.png)

价带

图 4.10 EST模型的能带模型（Jain等人[2]）。电子以速率A从陷阱的基态（n_g）被激发到激发态（n_e）。从激发态，它们可以以速率1/τ隧穿到最近的复合中心，或者以速率B弛豫回陷阱的基态。隧穿寿命τ(r')是施主-受主间距r'的函数。在该模型中，浓度n_g和n_e是距离和时间的函数。引自Pagonis等人[22]

$$L(t) = -\frac{dm}{dt} = \int_{r'=0}^{\infty} \frac{n_e(r', t)}{\tau(r')} dr'$$ (4.31)

$$\tau(r') = (s_{tun})^{-1} \exp\left[(\rho')^{-1/3} r'\right]$$ (4.32)

其中n_g (cm^-3)是基态电子（施主）的瞬时浓度，它是时间t (s)和距离参数r'的函数，r'先前定义为r' = (4πρ/3)^{1/3} r。ρ (cm^-3)表示材料中复合中心的数密度，r (m)是施主-受主距离。与上一节类似，ρ'是复合中心（受主）的无量纲数密度，定义为ρ' = (4πρ/3) α^{-3}，其中α (m^-1)是势垒穿透常数（Jain等人[2]）。项A(t) (s^-1)描述了实验中的热或光激发速率，如前几章所述（图4.10中的跃迁A）。s_{tun} (s^-1)是表征系统激发态隧穿过程的频率因子，B (s^-1)是从激发态弛豫回基态的速率（图4.10中的跃迁B）。从物理角度来看，三个不同的频率因子A、B和s_{tun}之间没有直接关系。隧穿寿命τ = (s_{tun})^{-1} exp\left[(\rho')^{-1/3} r'\right]（单位：秒）取决于距离参数r'，而L(t)是通过激发态隧穿复合产生的瞬时光子发射速率（图4.10中的复合跃迁$1/\tau$）。

Pagonis等人[37]讨论了Jain等人[2]的EST模型，并指出上述方程组可以使用准平衡（QE）条件进行近似，得到以下单个微分方程：

$$\frac{\partial n(r', t)}{\partial t} = -n(r', t) \frac{A(t) s_{tun}}{B} \exp\left[-(\rho')^{-1/3} r'\right] \quad (4.33)$$

方程(4.33)是一个*针对固定距离$r'$*的一阶微分方程，其解为：

$$n(r', t) = Ng(r') \exp\left\{-\frac{s_{tun}}{B} \exp\left[-(\rho')^{-1/3} r'\right] \int_0^t A(t) dt\right\} \quad (4.34)$$

激发速率$A(t)$对于不同类型的实验（TL、CW-IRSL等）是不同的，将在接下来的两节中讨论。

在时间$t$时被俘获电子的*总*浓度，再次通过对所有距离$r'$积分得到：

$$n(t) = \int_0^\infty n(r', t) dr' \quad (4.35)$$

$$n(t) = \int_0^\infty Ng(r') \exp\left\{-\frac{s_{tun}}{B} \exp\left[-(\rho')^{-1/3} r'\right] \int_0^t A(t) dt\right\} dr' \quad (4.36)$$

而时间相关的发光强度$L(t)$通过数值积分导数$\partial n(r', t)/\partial t$对变量$r'$的所有可能值进行积分，并使用方程(4.33)来计算：

$$L(t) = -\int_0^\infty \frac{\partial n(r', t)}{\partial t} dr' = \int_0^\infty n(r', t) \frac{A(t) s_{tun}}{B} \exp\left[-(\rho')^{-1/3} r'\right] dr' \quad (4.37)$$

上述方程非常通用，适用于各种热激发和光激发现象。在接下来的几节中，我们将考虑如何使用这些方程在EST模型中分析TL信号。

## 4.11 EST模型中的量子隧穿与TL信号

在TL实验中，激发速率为$A(T) = s_{th} \exp[-E/(k_B T)]$，其中$s_{th}$ ($s^{-1}$)和$E$ (eV)分别是陷阱的热频率因子和激活能，$T$ (K)是样品的温度。因此，在TL实验中，方程(4.34)变为：

$$n(r', t) = N g(r') \exp \left\{ -s_{\text{eff}}(r') \int_0^t \exp[-E/(k_B T)] dt \right\} \quad (4.38)$$

其中我们为TL过程定义了一个有效频率因子$s_{\text{eff}}(r')$ ($s^{-1}$)，由下式给出：

$$s_{\text{eff}}(r') = \frac{s_{\text{tun}} s_{th}}{B} \exp \left[ -\left(\rho'\right)^{-1/3} r' \right] \quad (4.39)$$

Pagonis等人[22]指出，长石的TL信号可以计算为几个部分TL发光曲线的总和，其中每个部分一级TL发光曲线对应于不同的距离$r'$。正如本章前面关于GST和IGST模型的示例一样，这些TL发光曲线的幅度与最近邻分布$g(r') = 3 (r')^2 \exp \left[ -(r')^3 \right]$成正比，而各自的有效频率常数$s_{eff}(r')$由方程(4.39)给出。

为了简化符号，我们将在Python代码中将频率因子组合$s_{th}, s_{tun}, B$替换为单个频率因子$s = s_{th} s_{tun} / B$ ($s^{-1}$)。这不会影响模拟，因为在EST模型中，这三个频率以$s_{th} s_{tun} / B$的组合形式出现。在这种情况下，参数$s$是一个总的有效频率因子，代表该模型中的TL过程。

在接下来的代码中，我们通过对不同$r'$值的求和（而不是形式上的积分）来模拟TL过程。我们现在添加了许多一级TL峰，因此：

$$I(t) = N \sum_{r'=0}^{r'=2.2} g(r') s_{eff}(r') e^{-E/k_B T} \exp \left[ -s_{eff}(r') \int_0^t e^{-E/k_B T} dt' \right] \quad (4.40)$$

其中$g(r') = 3 (r')^2 \exp \left[ -(r')^3 \right]$是最近邻分布。关于使用蒙特卡洛方法实现此方法的示例，请参见Pagonis等人[22]中的图4.7。

我们现在演示如何使用方程(4.40)实现Python代码来评估未衰减样品的TL信号。

## 4.12 EST模型中未衰减样品TL信号的模拟

在实验上，我们关注的是在实验室中测量的信号，并且是在信号显著衰减之前。我们将这些称为“未衰减样品”，并将TL信号称为“瞬态TL信号”。对于这些样品，距离分布假设由未衰减距离分布$g(r') = 3(r')^2 \exp[-(r')^3]$给出。

代码4.7通过使用函数`partialTL(tmps, rprime)`来评估$n(r', t)$，模拟了在实验室中测量的未衰减样品的TL信号。运行代码的示例如图4.11所示。这些模拟中的模型参数为$\rho' = 0.001$，$E = 1.3$ eV，$s = 2 \times 10^{15}$ s$^{-1}$，升温速率$\beta = 1$ K/s。

图4.11a显示了对应于不同距离$r'$的部分TL发光曲线。样品的总TL信号计算为这些部分TL发光曲线的总和，如图4.11b所示。在此示例中，$dr' = 0.1$，由于$r'_{max} = 2.2$，我们总共对22条部分TL发光曲线求和。

需要注意的是，图4.11b中的总TL信号非常宽。这当然是因为我们添加了所有不同距离参数$r'$的部分TL发光曲线。从物理角度来看，这条发光曲线可以描述为具有单一能量$E$和连续分布的频率因子$s_{eff}(r')$。关于此主题的详细数学讨论，请参见Pagonis等人[31]论文中的附录。

### 代码4.7 部分TL曲线求和示例

```python
#Example of summing partial TL curves simplest
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
##### function to find distribution of distances ###
def partialTL(tmps,rprime):
    seff=s*np.exp(-(rho**(-1/3))*rprime)
    TLpartial=3*(rprime**2.0)*np.exp(-(rprime**3.0))*\
        (seff/hr)*np.exp(-E/(kB*(273+tmps)))*\
        np.exp(-seff*kB*((273+tmps)**2.0)/(hr*E))*\
        np.exp(-E/(kB*(273+tmps)))*(1-2*kB*(273+tmps)/E))
    return TLpartial*dr
kB,        s,        E ,       hr=\
8.617e-5,  2e15,     1.3 ,     1
t = np.linspace(0, 500, 500)
temps=hr*t
rho=1e-3                       # rho-prime value
dr=0.1
```

## 4.12 EST模型中未衰减样品的TL信号模拟

![](img/6c9bb36e5edd70ac8a86661c479d11aa_164_0.png)

图 4.11 a 未衰减长石样品的TL信号模拟。a 22条对应不同距离r'的部分一级TL发光曲线；b 样品的总TL信号计算为(a)中部分一级TL发光曲线的总和。求和过程产生了长石和磷灰石特有的非常宽的TL峰（Pagonis等 [31]）

```python
rprimes=np.arange(0,2.2,dr)    # rprime=0-2.2
plt.subplot(1,2, 1)
for i in range(len(rprimes)):
    plt.plot(temps,[partialTL(x,rprimes[i]) for x in temps])
plt.text(250,.0035,"Partial TL for ")
plt.text(250,.0032,"r'=0-2.2")
plt.ylabel('Partial TL signal [a.u.]')
plt.xlabel(r'Temperature [$^{o}C$]')
plt.title('(a)')
plt.subplot(1,2,2)
u=np.array([[partialTL(x,rprimes[i]) for x in temps]
for i in range(len(rprimes))])
plt.plot(temps,sum(u),c='b')
plt.text(300,.01, 'Sum of')
plt.text(300,.009, 'partial')
plt.text(300,.008, 'TL curves')
plt.ylabel('Remnant TL signal [a.u.]')
plt.xlabel(r'Temperature [$^{o}C$]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

## 4.13 使用GST和EST模型模拟残余TL（RTL）

在实验上，我们关注的是样品在自然界或实验室中经过长时间基态隧穿后，在实验室中测量的TL信号。如上所述，这被称为残余TL（RTL）信号。在本节中，我们通过结合GST和EST模型来模拟这些过程。

代码4.8模拟了在自然界中经过长时间电荷衰减后，在实验室中测量的残余TL信号。该代码本质上是GST和EST模型所推导方程的组合。模拟的第一部分基于GST模型，描述了自然界中的异常衰减过程。模拟的第二部分基于EST模型，描述了实验室中的RTL测量。

函数 `findDistr(tim)` 使用GST模型评估异常衰减期 $t$ 结束时的距离分布 $n(r', t)$。函数 `partialTL(tmps, rprime, tim)` 评估对应于不同 $r'$ 值的部分TL发光曲线。RTL发光曲线的计算使用 `for` 循环对几个不同的衰减时间重复进行。衰减时间由代码中的参数 `timesNature` 指定。

图4.12a显示了在异常衰减期 $t_{AF} = 1, 10^2, 10^4$ 年结束时的最近邻分布。这些分布基于GST模型，其密度参数 $\rho' = 3 \times 10^{-6}$ 是基态隧穿的特征值。

图4.12b显示了在实验室中测量的相应残余TL信号。RTL信号在 `for` 循环内评估，该循环计算并绘制部分TL发光曲线的总和。模拟的第二部分基于EST模型，其密度参数 $\rho' = 10^{-3}$ 要大得多，是激发态隧穿的特征值。

正如物理考虑所预期的那样，较长的衰减时间逐渐减少了图4.12b中宽TL峰的低温侧，这是由于图4.12a中发生的最近邻分布变化所致。

有关更多此类模拟示例，请读者参阅Pagonis等 [4]。

### 代码4.8 自然界衰减后的残余TL模拟

```python
#Simulation of remnant TL after fading due to GST in nature
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
##### function to find distribution of distances in GST model
### after fading in nature for time tim
def findDistr(tim):
    return 3*(rprimes**2.0)*np.exp(-(rprimes**3.0))*
    np.exp(-np.exp(-(rho**(-1/3)))*rprimes)*stun*tim)
# find partial TL using the EST model
def partialTL(tmps,rprime,tim):
    seff=sEST*np.exp(-(rhoEST**(-1/3))*rprime)
    distr=3*(rprime**2.0)*np.exp(-(rprime**3.0))*
    np.exp(-np.exp(-(rho**(-1/3)))*rprime)*stun*tim)
    TLpartial=distr*
        (seff/hr)*np.exp(-E/(kB*(273+tmps)))*
    np.exp(-seff*kB*((273+tmps)**2.0)/(hr*E))*
    np.exp(-E/(kB*(273+tmps)))*(1-2*kB*(273+tmps)/E))
    return TLpartial*dr
# Here we use s and rho values for GST model
stun=3e15                                    # frequency factor
rho=3e-6                                     # rho-prime value
timesNature=(3600*24*365,100*3600*24*365,1e4*3600*24*365)
# fading times in nature, in seconds
dr=0.02
rprimes=np.arange(0,2.2,dr)          # rprime=0-2.2
styls=['solid','dotted','dashed']
labls=[r't=1 a',r'10$^{2}$ a',r'10$^{4}$ a']
plt.subplot(1,2, 1)
for j in range(3):
    plt.plot(rprimes,findDistr(timesNature[j]),linestyle=
    styls[j],label=labls[j])
plt.ylim(0,1.3)
plt.xlim(0,2.3)
plt.ylabel('Trapped electron distribution n(r$^{\'}$,t)')
plt.xlabel('Dimensionless distance r$^{\'}$')
plt.title('(a)')
leg = plt.legend(loc='upper right')
leg.get_frame().set_linewidth(0.0)
## use different rhoEST and sEST for the EST model
kB,        sEST,        E ,     rhoEST,   hr=
8.617e-5,  3.5e12,  1.45 ,     5e-3,    1
t = np.linspace(0, 500, 500)
temps=hr*t
plt.subplot(1,2, 2)
plt.title('(b)')
for j in range(3):
    u=np.array([partialTL(x,rprimes[i],timesNature[j]) for
    x in temps] for i in range(len(rprimes))])
    plt.plot(temps,sum(u),linestyle=styls[j],label=labls[j])
plt.ylabel('Remnant TL signal [a.u.]')
plt.xlabel(r'Temperature [$^{o}$C]')
plt.xlim(150,500)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_167_0.png)

在下一节中，我们将介绍方程（4.33）的通用Kitis-Pagonis（KP）解析解。

## 4.14 EST模型的Kitis-Pagonis（KP）解析解

Kitis和Pagonis [1] 通过考虑准平衡条件（QE），推导出了EST模型的解析解。该模型的假设之一是，在任何时刻，激发态中的电子浓度 $n_e(t)$ 比系统基态中的电子浓度 $n_g(t)$ 小几个数量级。此外，激发态的弛豫速度比TL实验的时间尺度快得多。因此，可以在准稳态近似下对激发态进行建模。具体来说，涉及激发态的电子弛豫过程的时间尺度为纳秒或毫秒量级。另一方面，TL和IRS:过程的时间尺度为秒量级。

基于这些观察，Kitis和Pagonis [1] 进行了大量代数运算，并获得了在激发速率 $A(t)$（$s^{-1}$）下对样品进行热或光激发期间剩余电子浓度 $n(t)$ 的以下解析解：

> **由于激发态隧穿导致的电荷损失**

$$n(t) = n_0 \exp \left( -\rho' \ln \left[ 1 + \frac{z \, s_{tun}}{B} \int_0^t A(t) \, dt \right]^3 \right)$$

(4.41)

请注意，这个描述EST模型中由于*激发态隧穿*导致电荷损失 $n(t)$ 的方程，与GST模型中由于*基态隧穿*导致电荷损失的相应方程（4.16）几乎相同。正如Jain等 [2] 的原始论文中一样，Kitis和Pagonis [1] 假设 $s_{tun} = B$ 以简化模型中的符号。这个假设不会改变模型的结果，因为方程包含的是比值 $s_{tun}/B$，而不是单独的变量 $s_{tun}$ 和 $B$。

相应的发光强度 $I(t)$ 由方程（4.41）的导数 $-dn/dt$ 求得，我们将这个解析方程称为*通用Kitis-Pagonis方程（KP）*：

> **发光强度的通用KP方程**

$$I(t) = 3 \, n_0 \, \rho' \, z \, A(t) \, F(t)^2 \, e^{-F(t)} \, e^{-\rho'(F(t))^3}$$

(4.42)

$$F(t) = \ln \left( 1 + \frac{z \, s_{tun}}{B} \int_0^t A(t) \, dt \right)$$

(4.43)

方程（4.42）连同方程（4.43），在Kitis等 [6] 的综述论文中被称为*第五主方程*。这是因为它非常通用，可以通过简单地使用不同的激发速率 $A(t)$ 数学表达式，来描述源自*局域*电子跃迁的各种发光信号（TL、ITL、CW-OSL/CW-IRSL、LM-OSL/LM-IRSL）。KP方程（4.42）的各种形式将在下一节讨论。

只要处理的是新辐照的样品，即辐照后未经过任何热或光处理的样品，KP方程就可以在EST模型内表征TL、OSL/IRSL和ITL信号。

第五主方程（4.42）由Kitis和Pagonis [1] 通过将其与EST模型中微分方程的数值解进行比较进行了测试。

模型（Kitis 和 Pagonis [1, 38]；Pagonis 和 Kitis [21]）。在过去十年中，该方程也通过与多种不同类型的实验信号（来自不同类型的天然和人造剂量测定材料）进行比较，得到了广泛的验证（Sfampa 等人 [27]，Sahiner 等人 [30]，Kitis 等人 [8]，Polymeris 等人 [39]）。

使用 KP 解析方程拟合实验数据的详细示例将在后续章节以及 Pagonis 等人 [31] 最近关于长石的综合研究中给出。

在下一节中，我们将 KP 方程应用于特定的发光实验，即 TL、ITL、CW-OSL/CW-IRSL 和 LM-OSL/LM-IRSL。原则上，KP 方程可以描述 CW-IRSL 或 CW-OSL 信号，具体取决于所研究的材料。只要发光信号是由局域跃迁产生的，KP 方程就可能有用。

## 4.15 KP-TL、KP-ITL、KP-CW 和 KP-LM 方程

对于 TL，我们有 $A(t) = s_{th} \exp (-E/k_B T)$，其中 $E$、$s_{th}$ 是陷阱的热参数，而式 (4.42) 中的 $F(t)$ 具有以下形式：

$$F(T) = \ln\left(1 + \frac{z\, s_{th}\, s_{tun}}{B} \frac{1}{\beta} \int_{T_0}^T e^{-\frac{E}{k_B T'}} dT'\right)$$ (4.44)

$$F(T) = \ln\left(1 + \frac{z\, s}{\beta} \int_{T_0}^T e^{-\frac{E}{k_B T'}} dT'\right)$$ (4.45)

其中 $s = s_{th}\, s_{tun}/B$（$s^{-1}$）是表征 EST 模型中 TL 过程的有效频率因子。Kitis 和 Pagonis [1] 将 TL 积分 $\int_{T_0}^T e^{-\frac{E}{k_B T'}} dT'$ 替换为其解析形式，得到了以下解析方程，称为 *KP-TL 方程*：

> **用于 TL 信号的 KP-TL 方程（EST 模型）**

$$I_{TL}(T) = \frac{3n_0\, s\, z\, \rho'\, \beta\, F(t)^2 \exp\left[-\rho'\, F(T)^3\right] \left(E^2 - 6k_B^2 T^2\right)}{E k_B s T^2 z - 2k_B^2 s T^3 z + \exp(E/k_B T) E \beta}$$ (4.46)

$$F(T) = \ln\left[1 + \frac{z\, s\, k_B T^2}{\beta\, E} e^{-\frac{E}{k_B T}} \left(1 - \frac{2k_B T}{E}\right)\right]$$ (4.47)

对于 ITL 衰减曲线，我们有 $A(t) = s_{th} \exp(-E/k_B T_{ISO})$，其中 $E, s_{th}$ 是陷阱的热参数，$T_{ISO}$ 是等温过程的温度，而 $F(t)$ 具有以下形式：

$$F(t) = \ln\left[1 + \frac{z s_{th} s_{tun}}{B} \exp(-E/k_B T_{ISO}) t\right] \quad (4.48)$$

$$F(t) = \ln\left[1 + z s \exp(-E/k_B T_{ISO}) t\right] \quad (4.49)$$

其中 $s = s_{th} s_{tun}/B$（$s^{-1}$）是表征 EST 模型中 ITL 过程的有效频率常数。用于 ITL 信号的相应 KP 方程称为 *KP-ITL 方程*，其形式为：

> **用于 ITL 信号的 KP-ITL 方程（EST 模型）**

$$I_{ITL}(t) = \frac{3n_0 s z \rho' F(t)^2 e^{-\rho'(F(t))^3}}{1 + z s \exp(-E/k_B T_{ISO}) t} \quad (4.50)$$

$$F_{ITL}(t) = \ln\left[1 + z s \exp(-E/k_B T_{ISO}) t\right] \quad (4.51)$$

对于 CW-IRSL 或 CW-OSL 信号，激发速率 $A(t) = \sigma I$，其中 $\sigma$（$\text{cm}^2$）表示 CW-OSL/CW-IRSL 过程的光学截面，$I$（光子 $\text{cm}^{-2} \text{s}^{-1}$）表示光子通量。在这种情况下，函数 $F(t)$ 具有以下形式：

$$F(t) = \ln\left(1 + \frac{z s_{tun}}{B} \sigma I t\right) = \ln\left(1 + z \lambda t\right) \quad (4.52)$$

其中 $\lambda = s_{tun} \sigma I / B$（$s^{-1}$）是光学激发过程的有效激发速率。
用于 CW 信号的相应 KP 方程称为 *KP-CW 方程*，其形式为：

> **用于 CW-IRSL/CW-OSL 信号的 KP-CW 方程（EST 模型）**

$$I(t) = \frac{3n_0 s z \rho' F(t)^2 e^{-\rho'(F(t))^3}}{1 + z \lambda t} \quad (4.53)$$

$$F(t) = \ln\left(1 + z \lambda t\right) \quad (4.54)$$

表 4.1 用于分析 TL、ITL、CW-IRSL 和 LM-IRSL 信号的 KP 方程表。本表中的方程指的是本章描述的*局域* EST 模型。

| 信号类型 | 方程 | 激发速率 $p(t)$ ($s^{-1}$) | 模型参数 |
| :--- | :--- | :--- | :--- |
| TL | **KP-TL** 式 (4.46) | $s \exp\{-E / (kT)\}$ | $n_0, \rho', s, E$ |
| ITL | **KP-ITL** 式 (4.50) | $s \exp\{-E / (kT_{ISO})\}$ | $n_0, \rho', s, E$ |
| CW-IRSL 或 CW-OSL | **KP-CW** 式 (4.53) | $\sigma I = \lambda$ | $n_0, \rho', \lambda$ |
| LM-IRSL 或 LM-OSL | **KP-LM** 式 (4.56) | $\sigma I t / P = \lambda t / P$ | $n_0, \rho', \lambda$ |

对于 LM-OSL/LM-IRSL 信号，激发速率 $A(t) = \sigma I t / P$，其中 $\sigma$（$\text{cm}^2$）表示该过程的光学截面，$I$（光子 $\text{cm}^{-2}$ $\text{s}^{-1}$）表示光子通量，$P$ 是光学激发的持续时间。在这种情况下，函数 $F(t)$ 具有以下形式：

$$F(t) = \ln\left(1 + \frac{z s_{tun}}{B} \sigma I \frac{t^2}{2P}\right) = \ln\left(1 + z \lambda \frac{t^2}{2P}\right) \quad (4.55)$$

其中 $\lambda = s_{tun} \sigma I / B$（$s^{-1}$）是 CW-IRSL 过程的有效激发速率。
用于分析 LM 信号的相应 KP 方程称为 *KP-LM 方程*，其形式为：

> **用于 LM-OSL/LM-IRSL 信号的 KP-LM 方程（EST 模型）**

$$I(t) = \frac{3n_0 s z \rho' F(t)^2 e^{-\rho'(F(t))^3}}{1 + z \lambda t^2 / 2P} \quad (4.56)$$

$$F(t) = \ln\left(1 + z \lambda t^2 / 2P\right) \quad (4.57)$$

在后续章节中，我们将应用 *KP-TL*、*KP-ITL*、*KP-CW* 和 *KP-LM* 方程来数学描述相应的发光信号。
表 4.1 总结了在 EST 模型内描述 TL、ITL、CW-OSL/CW-IRSL 和 LM-OSL/LM-IRSL 信号的 KP 方程。

## 4.16 用于低温热年代学的 TA-EST 模型

Brown 等人 [3] 研究了辐照和量子隧穿对具有随机缺陷分布的材料中 TL 发光曲线的同时影响。该模型如图 4.4d 所示，将被称为热辅助 EST（TA-EST）模型。

这些作者扩展了 Jain 等人 [2, 36] 以及 Li 和 Li [14] 的原始模型，以包含所有三个过程：辐照、量子隧穿和热辅助过程。该模型是为低温热年代学开发的，但它完全通用，可用于任何热激活和热浅的剂量测定陷阱。该模型基于以下微分方程：

$$\frac{\partial n(r', t)}{\partial t} = \frac{\dot{D}}{D_0} [N(r') - n(r', t)] - n(r', t) \exp\left(-\frac{E}{k_B T}\right) \frac{P(r') s}{P(r') + s} \quad (4.58)$$

其中 $P(r')$（$s^{-1}$）是激发态隧穿速率，由下式给出：

$$P(r') = P_0 \exp\left[-(\rho')^{-1/3} r'\right] \quad (4.59)$$

该模型中的参数是隧穿频率 $P_0$（$s^{-1}$），$T$ 表示样品的恒定辐照温度，$k_B$ 是玻尔兹曼常数，$s$（$s^{-1}$）是陷阱频率因子，$E$（eV）是陷阱从基态到未指定更高能态的热激活能。其余参数在本章前面已定义。为了简化符号，我们现在可以定义一个有效隧穿概率 $P_{eff}(r')$，它也依赖于样品温度 $T$：

$$P_{eff}(r') = \frac{P(r') s}{P(r') + s} \exp[-E / (k_b T)] \quad (4.60)$$

对于恒定的距离 $r'$ 值，以及初始为空的陷阱 $n(r', 0) = 0$，一阶微分方程 (4.58) 的解是以下饱和指数函数：

$$n(r', t) = N g(r') \frac{\dot{D}}{D_0 P_{eff}(r') + \dot{D}} \left[1 - \exp\left\{-\left[\frac{\dot{D}}{D_0} + P_{eff}(r')\right] t\right\}\right] \quad (4.61)$$

时间 $t$ 时被捕获电子的总浓度再次通过数值积分 $n(r', t)$ 对变量 $r'$ 的所有可能值进行计算：

$$n(t) = \int_{0}^{\infty} n(r', t) dr'$$

$$n(t) = \int_{0}^{\infty} Ng(r') \frac{\dot{D}}{D_0 P_{eff}(r') + \dot{D}} \left[ 1 - \exp \left\{ - \left[ \frac{\dot{D}}{D_0} + P_{eff}(r') \right] t \right\} \right] dr'$$

必须注意，Brown 等人 [3] 在其 TA-EST 模型中使用了较高的 $\rho' = 0.00132$ 值，这比 GST 模型的 $\rho' = 10^{-6}$ 值大三个数量级。还应注意，该模型包含两个频率因子 $s$ 和 $P_0$，而本章前面为 EST 模型引入的式 (4.33) 包含单个有效频率因子 $s_{eff}(r') = A(t)s_{tun}/B$。该 TA-EST 模型的输入参数是 $\rho'$、$P_0$、$E$、$s$、$D_0$、$\dot{D}$、辐照温度 $T_{irr}$ 和辐照时间 $t_{irr}$。需要注意的是，目前该模型没有近似的解析解。

作为使用 TA-EST 模型的一个例子，代码 4.9 模拟了在自然条件下样品同时辐照和衰减一段时间 $t = 10^4-10^6$ a（0.01–1 Ma）后，在实验室中测得的剂量响应。函数 `findDistr(tim)` 评估自然辐照时间 $t$ 结束时的电子浓度 $n(r', t)$。使用 `for` 循环对不同的衰减时间重复计算总捕获电荷 $n(t)$。

图 4.13a 显示了经过不同流逝时间后模拟的最近邻距离 $n(r', t)$。图 4.13b 所示的总剂量响应 $n(t)$ 是通过使用 Python 中的 `sum()` 函数对距离 $r'$ 上的电子浓度 $n(r', t)$ 求和得到的。

### 代码 4.9 TA-EST 模型中的剂量响应曲线 n(t)

```python
# Dose response n(t) in the TA-EST model by Brown et al.
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
##### function to find distribution of distances ###
def findDistr(tim):
    P=Po*np.exp(-(rho**(-1/3))*rprimes)
    Peff=(P*s)*np.exp(-E/(kB*(273+Tirr)))/(P+s)
    return 3*(rprimes**2.0)*np.exp(-(rprimes**3.0))*\
    X/(Do*Peff+X)*(1-np.exp(-(X/Do+Peff)*tim))
Tirr=-4                    # irradiation teperature
Po=2e15                    # tunneling frequency factor
s=2e15                     # thermal frequency factor
rho=1e-3                   # rho-prime values 0.005-0.02
Do=1600                    # D0 in Gy
```

## 4.16 用于低温热年代学的TA-EST模型

```python
yr=365*3600*24            # year in seconds
X=2.85/(1000*yr)          # natural dose rate 2.85 Gy/ka
times=[yr*1e4,yr*1e5,yr*.2e6,yr*.4e6,yr*.7e6,yr*1e6] # time (s)
t=[times[x]/(1e6*yr) for x in range(6)]
kB, E =8.617e-5, 1.3
dr=0.05
rprimes=np.arange(0,2.2,dr)    # rprime=0~2.2
distribs=[findDistr(x) for x in times]
plt.subplot(1,2, 1)
labls=[str(x) for x in t]
for j in range(6):
    plt.plot(rprimes,distribs[j],'-',label=labls[j])
plt.text(1.55,.32,'Irradiation')
plt.text(1.55,.27,'time in Ma')
plt.xlim(0,2.4)
plt.ylabel('Trapped electrons distribution n(r$^{\'}$,t)/N')
plt.xlabel('Distance r$^{\'}$')
plt.title('(a)')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.subplot(1,2, 2)
sums=[sum(distribs[x])*dr for x in range(6)]
plt.plot(t,sums,'o-')
plt.title('(b)')
plt.ylabel('Total trapped electrons n(t)/N')
plt.xlabel('Irradiation time [Ma]')
plt.text(.33,.16,'TA-EST model')
plt.tight_layout()
plt.show()
```

本章讨论的四种模型都是一级动力学模型。其他类型的动力学模型也被用于模拟长石的发光行为，例如一般级动力学模型（GOK）（Biswas等人[40]，Biswas等人[41]，Guralnik等人[42]）。GOK方法通常能很好地拟合辐射诱导信号增长和等温信号衰减的实验数据，并且在广泛的参数空间内都适用[42]。该模型捕捉了系统偏离一级行为的情况。Biswas等人[40, 41]的数据表明，在许多情况下，陷阱填充遵循一级动力学，而被捕获电荷的热逃逸则与介于1和2之间的动力学级数有关。关于长石热年代学应用的更多信息，我们建议读者参考King等人[43]的模型，该模型包含了带尾态的影响，以及Biswas等人[40]的模型。关于热年代学应用的综述，请参见King等人[44]。

本章使用的简单求和方法不能应用于这些替代的GOK模型，因为在基于经验的GOK模型中，目前尚无$n(r', t)$的解析方程。

![img/6c9bb36e5edd70ac8a86661c479d11aa_175_0.png](img/6c9bb36e5edd70ac8a86661c479d11aa_175_0.png)

图 4.13 **a** TA-EST模型中被捕获电子$n(r', t)$的分布，辐照时间$t = 10^4 - 10^6$年。**b** 总剩余电荷$n(t)$随辐照时间$t$的变化。

## 参考文献

1.  G. Kitis, V. Pagonis, Analytical solutions for stimulated luminescence emission from tunneling recombination in random distributions of defects. J. Lumin. **137**, 109–115 (2013)
2.  M. Jain, B. Guralnik, M.T. Andersen, Stimulated luminescence emission from localized recombination in randomly distributed defects. J. Phys.: Condens. Matter **24**(38), 385402 (2012)
3.  N.D. Brown, E.J. Rhodes, T.M. Harrison, Using thermoluminescence signals from feldspars for low-temperature thermochronology. Quat. Geochronol. **42**, 31–41 (2017)
4.  Vasilis Pagonis, Christoph Schmidt, Sebastian Kreutzer, Simulating feldspar luminescence phenomena using R. J. Lumin. **235**, 117999 (2021)
5.  V. Pagonis, *Luminescence: Data Analysis and Modeling Using R* (Use R! Springer International Publishing, 2021)
6.  G. Kitis, G.S. Polymeris, V. Pagonis, Stimulated luminescence emission: from phenomenological models to master analytical equations. Appl. Radiat. Isot. **153**, 108797 (2019)
7.  V. Pagonis, C. Ankjærgaard, M. Jain, R. Chen, Thermal dependence of time-resolved blue light stimulated luminescence in Al$_2$O$_3$:C. J. Lumin. **136**, 270–277 (2013)
8.  G. Kitis, G.S. Polymeris, I.K. Sfampa, M. Prokic, N. Meriç, V. Pagonis, Prompt isothermal decay of thermoluminescence in Mg$_4$BO$_7$: Dy, Na and Li$_4$BO$_7$:Cu, in dosimeters. Radiat. Meas. **84**, 15–25 (2016)
9.  V. Pagonis, R. Chen, C. Kulp, G. Kitis, An overview of recent developments in luminescence models with a focus on localized transitions. Radiat. Meas. **106**, 3–12 (2017)
10. M. Tachiya, A. Mozumder, Decay of trapped electrons by tunnelling to scavenger molecules in low-temperature glasses. Chem. Phys. Lett. **28**(1), 87–89 (1974)
11. V. Pagonis, C. Kulp, Monte Carlo simulations of tunneling phenomena and nearest neighbor hopping mechanism in feldspars. J. Lumin. **181**, 114–120 (2017)
12. D.J. Huntley, An explanation of the power-law decay of luminescence. J. Phys.: Condens. Matter **18**(4), 1359 (2006)
13. D.J. Huntley, O.B. Lian, Some observations on tunnelling of trapped electrons in feldspars and their implications for optical dating. Quat. Sci. Rev. **25**(19–20), 2503–2512 (2006)
14. B. Li, S.H. Li, Investigations of the dose-dependent anomalous fading rate of feldspar from sediments. J. Phys. D Appl. Phys. **41**(22), 225502 (2008)
15. R.H. Kars, J. Wallinga, IRSL dating of K-feldspars: modelling natural dose response curves to deal with anomalous fading and trap competition. Radiat. Meas. **44**(5), 594–599 (2009)
16. P. Thioulouse, E.A. Giess, I.F. Chang, Investigation of thermally stimulated luminescence and its description by a tunnelling model. J. Appl. Phys. **53**(12), 9015–9020 (1982)
17. I.F. Chang, P. Thioulouse, Treatment of thermostimulated luminescence, phosphorescence, and photostimulated luminescence with a tunnelling theory. J. Appl. Phys. **53**(8), 5873–5875 (1982)
18. M. Lamothe, M. Auclair, C. Hamzaoui, S. Huot, Towards a prediction of long-term anomalous fading of feldspar IRSL. Radiat. Meas. **37**(4), 493–498 (2003)
19. R. Visocekas, Tunnelling radiative recombination in K-feldspar sanidine. Nucl. Tracks Radiat. Meas. **21**, 175–178 (1993)
20. R. Visocekas, V. Tale, A. Zink, I. Tale, Trap spectroscopy and tunnelling luminescence in feldspars. Radiat. Meas. **29**, 427–434 (1998)
21. V. Pagonis, G. Kitis, Mathematical aspects of ground state tunnelling models in luminescence materials. J. Lumin. **168**, 137–144 (2015)
22. V. Pagonis, J. Friedrich, M. Discher, A. Müller-Kirschbaum, V. Schlosser, S. Kreutzer, R. Chen, C. Schmidt, Excited state luminescence signals from a random distribution of defects: a new Monte Carlo simulation approach for feldspar. J. Lumin. **207**, 266–272 (2019)
23. R. Visocekas, Tunnelling in afterglow: its coexistence and interweaving with thermally stimulated luminescence. Radiat. Prot. Dosimetry. **100**, 45–53 (2002)
24. G.S. Polymeris, N. Tsirliganis, Z. Loukou, G. Kitis, A comparative study of the anomalous fading effects of TL and OSL signals of Durango apatite. Phys. Status Solidi (a) **203**(3), 578–590 (2006)
25. D.J. Huntley, M. Lamothe, Ubiquity of anomalous fading in K-feldspars and the measurement and correction for it in optical dating. Can. J. Earth Sci. **38**(7), 1093–1106 (2001)
26. V. Pagonis, M. Jain, K.J. Thomsen, A.S. Murray, On the shape of continuous wave infrared stimulated luminescence signals from feldspars: a case study. J. Lumin. **153**, 96–103 (2014)
27. I.K. Sfampa, G.S. Polymeris, N. Tsirliganis, V. Pagonis, G. Kitis, Prompt isothermal decay of thermoluminescence in an apatite exhibiting strong anomalous fading. Nucl. Instrum. Methods Phys. Res., Sect. B **320**, 57–63 (2014)
28. I.K. Sfampa, G.S. Polymeris, V. Pagonis, E. Theodosoglou, N.C. Tsirliganis, G. Kitis, Correlation of basic TL, OSL and IRSL properties of ten K-feldspar samples of various origins. Nucl. Instrum. Methods Phys. Res., Sect. B **359**, 89–98 (2015)
29. G. Kitis, G.S. Polymeris, E. Sahiner, N. Meric, V. Pagonis, Influence of the infrared stimulation on the optically stimulated luminescence in four K-feldspar samples. J. Lumin. **176**, 32–39 (2016)
30. E. Sahiner, G. Kitis, V. Pagonis, N. Meric, G.S. Polymeris, Tunnelling recombination in conventional, post-infrared and post-infrared multi-elevated temperature IRSL signals in microcline K-feldspar. J. Lumin. **188**, 514–523 (2017)
31. Vasilis Pagonis, Nathan D. Brown, Jun Peng, George Kitis, George S. Polymeris, On the deconvolution of promptly measured luminescence signals in feldspars. J. Lumin. **239**, 118334 (2021)
32. V. Pagonis, C. Kulp, C. Chaney, M. Tachiya, Quantum tunnelling recombination in a system of randomly distributed trapped electrons and positive ions. J. Phys.: Condens. Matter **29**, 365701 (2017)
33. N.R.J. Poolton, K.B. Ozanyan, J. Wallinga, A.S. Murray, L. Bøtter-Jensen, Electrons in feldspar II: a consideration of the influence of conduction band-tail states on luminescence processes. Phys. Chem. Miner. **29**(3), 217–225 (2002)
34. N.R.J. Poolton, J. Wallinga, A.S. Murray, E. Bulur, L. Bøtter-Jensen, Electrons in feldspar I: on the wavefunction of electrons trapped at simple lattice defects. Phys. Chem. Miner. **29**(3), 210–216 (2002). (April)

## 第5章
来自量子隧穿过程的热释光：
数据分析

本章我们展示了分析长石和磷灰石等材料实验热释光数据的示例，这些材料表现出量子隧穿过程。上一章已介绍了这类信号的模型和相关方程。我们使用Kitis-Pagonis解析方程（KP-TL）来分析表现出异常衰减（AF）现象的长石热释光信号，并提供了分析实验异常衰减数据的Python代码。我们展示了几个使用Python拟合单峰和多峰热释光数据的示例，使用了原始的KP-TL方程以及KP-TL方程的变换形式。我们还提供了确定长石热释光信号中最佳组分数的Python代码。

## 5.1 引言

本章我们展示了分析表现出量子隧穿过程和发光信号异常衰减效应（AF）的材料实验热释光数据的示例。

5.2节是分析异常衰减效应实验数据的示例，随后5.3节和5.4节展示了使用上一章介绍的原始Kitis-Pagonis方程（KP-TL）拟合单峰和多峰热释光数据的示例。5.5节讨论了KP-TL方程的变换形式，并将其应用于Mg4BO7:Dy,Na样品的热释光信号。

本章最后在5.6节通过一个示例说明如何通过最小化品质因子（FOM）来确定长石热释光信号中的最佳组分数。

图5.1概述了本章讨论的模型和解析方程。

图5.1 本章用于拟合长石实验数据的模型和解析方程概述。模型包括基态隧穿（GST）和激发态隧穿（EST）模型。模型的详细描述见Pagonis等人[1]。KP解析方程的总结见表5.1。

## 5.2 异常衰减效应实验数据分析示例

代码5.1展示了如何根据实验数据计算十倍频g因子的示例，使用了Polymeris等人[2]的杜伦戈磷灰石实验数据。图5.2a显示了样品在相同剂量照射后，在室温下储存不同时间后测量的剩余热释光信号。计算结果如图5.2b所示。

在上一章讨论的这种方法中，需要找到$L/L_c$对$\ln(t)$图的斜率$K$，然后使用以下方程计算g因子值：

$$g = 230.2 K \quad (5.1)$$

从代码5.1我们得到$K = 0.089 \pm 0.003$（任意单位），十倍频因子$g = 20.5\%$每十倍频，这是一个相当高的g值，是几种类型磷灰石的特征。

代码5.1 异常衰减（AF）和g因子

```python
# 异常衰减（AF）和计算g因子
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy.optimize import curve_fit
from prettytable import PrettyTable
def linearFunc(x2,intercept,slope):
    y2 = intercept + slope * x2
    return y2
data = np.loadtxt('durnago0sok.txt')
x0, y0 = np.array(data[:, 0]), np.array(data[:, 1])
data = np.loadtxt('durango10daysok.txt')
x1, y1 = np.array(data[:, 0]), np.array(data[:, 1])
data = np.loadtxt('DurangoAFdataok.txt')
x2, y2 = np.array(data[:, 0]), np.array(data[:, 1])
plt.subplot(1,2, 1)
plt.plot(x0,y0,'b^-',label='t=0s')
plt.plot(x1,y1,'ro-',label='t=10 days')
plt.title('(a)')
plt.ylim(0,1.1e5)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('剩余热释光信号 [a.u.]')
plt.xlabel(r'温度 [$^{\circ}$C]')
plt.text(100, 6e4,'杜伦戈')
plt.text(100,5e4,'磷灰石')
plt.subplot(1,2, 2)
plt.plot(x2,y2,"o",c="r")
plt.ylabel('剩余热释光信号 [a.u.]')
plt.xlabel(r'ln(时间)')
plt.title('(b)')
plt.text(5,.9,"g因子")
plt.text(5,.85,r"分析")
plt.text(5,.76,r"g=21.0%")
params,cov=curve_fit(linearFunc,x2,y2)
plt.plot(x2,linearFunc(x2,*params),label='拟合')
inter,slope = np.round(params,4)
d_inter,d_slope = np.round(np.sqrt(np.diag(cov)),3)
residuals = y2- linearFunc(x2, *params)
ss1=np.sum(residuals**2.0)
ss2 = np.sum((y2-np.mean(y2))**2.0)
rsqr=np.round(1-ss1/ss2,3)
g=np.round(-230.2*slope)
myTable=PrettyTable(['g (%)','斜率 (a.u.)','d斜率 (a.u.)','R^2'])
myTable.add_row([g,-slope, d_slope, rsqr])
print(myTable)
plt.tight_layout()
plt.show()
```

| g (%) | 斜率 (a.u.) | d斜率 (a.u.) | R^2 |
|---|---|---|---|
| 21.0 | 0.0892 | 0.003 | 0.989 |

图5.2 杜伦戈磷灰石中的异常衰减效应。**a** 热释光信号在照射后立即测量，以及在照射样品室温储存10天后测量。**b** 对如（**a**）所示获得的剩余热释光信号进行分析，以获得该材料的*g*因子。更多细节见Polymeris等人[2]。

## 5.3 使用KP-TL方程拟合未衰减样品的单峰热释光数据

如上一章所讨论，新鲜照射的长石样品的热释光信号称为*即时热释光信号*，使用解析KP-TL方程进行分析。对于拟合实验数据的实际工作，我们使用以下简化形式的KP-TL方程（Kitis和Pagonis [3]）：

用于CGCD分析的KP-TL方程

$$I_{\mathrm{TL}}(t) = \frac{A F(t)^2 \exp\left[-\rho' F(T)^3\right] \left(E^2 - 6k_B^2 T^2\right)}{E k_B s T^2 z - 2k_B^2 s T^3 z + \exp\left[E / (k_B T)\right] E \beta} \quad (5.2)$$

$$F(T) = \ln\left[1 + \frac{z s k_B T^2}{\beta E} e^{-\frac{E}{k_B T}} \left(1 - \frac{2k_B T}{E}\right)\right] \quad (5.3)$$

拟合参数包括比例常数 $A$、热激活能 $E$（单位：eV）、TL过程的有效频率因子 $s$（单位：$s^{-1}$）、无量纲受主密度 $\rho'$ 以及常数背景 $bgd$（如有必要）。其中 $\beta$ 是升温速率，$z = 1.8$。尽管这个KP-TL方程看起来复杂，但编写代码却相当简单直接。

为了使用KP-TL方程获得可靠的结果，*必须*利用实验数据对代码进行约束，因为参数 $E, s, \rho'$ 存在无限多种组合可以拟合数据。最好使用已知的 $E$ 值，该值可通过单独的初始升温法和 $T_{\text{max}} - T_{\text{stop}}$ 实验获得（此处未显示）。在以下代码中，我们使用 $E = 1.0$ eV，这是通过初始升温法单独分析得到的值。此情况下的最小二乘拟合参数为 $A, s, \rho'$。

比例因子的取值范围限制在 $(0, 10^{20})$（任意单位），频率因子的范围是 $(0, 10^{14})$（$s^{-1}$），密度参数 $\rho'$ 的范围是 $(0, 0.02)$。

同样重要的是要记住，KP-TL方程中参数 $s$ 的物理意义是TL过程的*有效*频率因子（等于 $s = s_{th} s_{tun} / B$），而*不是*热激活过程的频率因子 $s_{th}$。

图5.3和代码5.2展示了一个经6 Gy剂量照射（升温速率为1 K/s）的 $\text{Mg}_4\text{BO}_7$:Dy,Na (MBO) 样品的示例。该样品的TL发光曲线非常宽，类似于长石的宽发光曲线。注意，在图5.3中，KP-TL方程在低温区对TL发光曲线的描述并不十分准确。这是由于推导KP-TL方程时所做的近似所致（详见Kitis和Pagonis [4]中的讨论）。

最佳拟合参数为 $\rho' = 0.0111 \pm 0.0003$，$s = 7.5 \times 10^{10} \text{ s}^{-1}$，$B = 2.0 \times 10^{12}$，FOM = 4.1%。关于该 $\text{Mg}_4\text{BO}_7$: Dy, Na 剂量计实验数据的广泛分析，基于TA-EST和EST模型的蒙特卡洛技术，详见Pagonis等人 [5]的详细描述。该材料表现出强烈的异常衰减，其发光信号在EST模型内得到了很好的描述。

更多此类实验数据的示例，请参阅Pagonis等人 [6]和Polymeris等人 [7]。

## 代码5.2 使用KP-TL方程拟合MBO数据

```python
# 使用KP-TL (Kitis-Pagonis) 解析方程拟合TL
from scipy import optimize
from sympy import *
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from prettytable import PrettyTable
data = np.loadtxt('MBO6gynew.txt')
x_data,y_data = data[:, 0], data[:, 1]
z, kB, En = 1.8, 8.617E-5, 1.0
def test_func(x, B, rho, s):
    return B * np.exp(-rho * ((np.log(1 + z * s * kB * (((x + 273)**2.0) / np.abs(En))) * np.exp(-En / (kB * (x + 273)))) * (1 - 2 * kB * (x + 273) / En))**3.0)) * (En**2.0 - 6 * (kB**2.0) * ((x + 273)**2.0)) * ((np.log(1 + z * s * kB * (((x + 273)**2.0) / abs(En))) * np.exp(-En / (kB * (x + 273)))) * (1 - 2 * kB * (x + 273) / En))**2.0) / (En * kB * s * ((x + 273)**2) * z - 2 * (kB**2.0) * s * z * ((x + 273)**3.0) + np.exp(En / (kB * (x + 273))) * En)
params, cov = optimize.curve_fit(test_func, x_data, y_data, bounds=(0, [1e20, .02, 1e14]))
drho = round(np.sqrt(cov[1][1]), 5)
plt.subplot(2, 1, 1)
plt.plot(x_data, y_data, 'o', c='lightgreen', label='Experiment')
plt.plot(x_data, test_func(x_data, *params), label='KP-TL equation', c='black', linewidth=2)
plt.title('(a)')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{o}C$]')
#plt.text(400, 1.8e4,'KST4 feldspar')
plt.subplot(2, 1, 2)
plt.plot(x_data, test_func(x_data, *params) - y_data, 'o', label='Residuals')
plt.title('(b)')
plt.ylim(-1, 1)
plt.ylabel('Residuals')
plt.xlabel(r'Temperature T [$^{o}C$]')
plt.tight_layout()
B, rho, s = format(params[0], "10.2E"), round(params[1], 5), format(round(params[2], 2), "10.2E")
res = test_func(x_data, *params) - y_data
FOM = round(100 * np.sum(abs(res)) / np.sum(y_data), 2)
myTable = PrettyTable(["B", "rho", "d(rho)", "s(s^-1)", "FOM"])
myTable.add_row([B, rho, drho, s, FOM])
print(myTable)

+-------------+-------+---------+----------+------+
|      B      |  rho  | d(rho)  | s(s^-1)  | FOM  |
+-------------+-------+---------+----------+------+
|  1.99E+12   | 0.0111| 0.00028 | 7.53E+10 | 4.09 |
+-------------+-------+---------+----------+------+

plt.show()
```

## 5.4 使用KP-TL方程拟合未衰减样品的多峰TL数据

本节我们使用KP-TL方程分析长石中的复杂TL发光曲线。该分析基于以下物理假设：
(a) 新鲜辐照样品中的每条TL发光曲线由若干个组成峰构成，每个峰对应不同的激活能 *E*。*E* 值通过单独的分级升温实验确定（Pagonis等人 [8]）。每个陷阱的施主-受主对随机分布，且未衰减样品中的*每个*陷阱都由其自身的最近邻分布描述。
(b) 材料中的受主数量远多于施主，因此材料的特征是具有恒定的受主密度参数 *ρ'*。来自所有陷阱的电子可能访问同一个复合中心，所有陷阱都由相同的恒定参数 *ρ'* 表征。

图5.4和代码5.3展示了对Polymeris等人 [9]研究的10个地质样品套件中一个长石样品（实验室代码SAM3）的TL发光曲线进行CGCD分析的结果。激活能通过单独的初始升温法和 *T*max − *T*stop 实验估算，并在代码中固定为 *E* = 0.82, 0.95, 1.06, 1.19, 1.355 eV。最小二乘法的起始值为振幅 $A = 5 \times 10^{16}, 9 \times 10^{16}, 10 \times 10^{16}, 1 \times 10^{16}, 0.1 \times 10^{16}$ 和密度参数 $\rho' = 0.004$。升温速率为1 K/s。

复杂TL发光曲线解卷积的结果是图5.4所示的5个独立峰的总和，它们大致位于90、150、180、250、320$^\circ$C的温度处。通过最小二乘拟合程序获得的振幅 $A$ 为 $A = 2.2 \times 10^{17}, 5.2 \times 10^{17}, 3.4 \times 10^{17}, 1.8 \times 10^{17}, 4.1 \times 10^{16}$，密度参数 $\rho' = 0.0064 \pm 0.0002$。

关于使用隧穿过程的微观描述对长石TL发光曲线进行蒙特卡洛分析的方法，读者可参考Pagonis等人 [8]以及Pagonis的著作 [10]。关于该样品CW-IRSL发光信号的详细研究，请参阅Şahiner等人 [11]。

在此示例中，我们假设TL发光曲线包含5个组分，这是基于初始升温分析提供的估算以及单独的 $E - T_{STOP}$ 实验结果。本章后续将展示如何估算在TL发光曲线解卷积过程中使用的*最佳*组分数。

## 代码5.3 SAM3样品5峰发光曲线的解卷积

```python
#SAM3样品5峰发光曲线的解卷积
# 使用KP-TL方程
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('initialsensSAM3.txt')
x_data,y_data = data[:, 0], data[:, 1]
kB = 8.617E-5
nPks = 5
z, kB, s = 1.8, 8.617E-5, 1e12
def TL(T, B, En, rho):
    return abs(B) * np.exp(-rho * ((np.log(1 + z * s * kB * (((T + 273)**2.0) / np.abs(En))) * np.exp(-En / (kB * (T + 273)))) * (1 - 2 * kB * (T + 273) / En)))**3.0)) * (En**2.0 - 6 * (kB**2.0) * ((T + 273)**2.0)) * ((np.log(1 + z * s * kB * (((T + 273)**2.0) / abs(En))) * np.exp(-En / (kB * (T + 273)))) * (1 - 2 * kB * (T + 273) / En)))**2.0) / (En * kB * s * ((T + 273)**2) * z - 2 * (kB**2.0) * s * z * ((T + 273)**3.0) + np.exp(En / (kB * (T + 273)))) * En
def total_TL(T, *inis):
    u = np.array([0 for i in range(len(x_data))])
    Bs, rho = inis[0:nPks], inis[-1]
    for i in range(nPks):
        u = u + TL(T, Bs[i], Ens[i], rho)
    return u
```

## 5.4 使用KP-TL方程拟合未褪色样品的多峰TL数据

```python
inis=(5e16,9e16,10e16,1e16,.1e16,.004)
Ens=[.82, .95,1.06,1.19,1.355]
params, cov = optimize.curve_fit(total_TL, x_data, y_data, p0=inis)
plt.subplot(2,1, 1)
plt.scatter(x_data, y_data, label='SAM3 feldspar data')
plt.plot(x_data, total_TL(x_data, *params), c='r', linewidth=3, label='Analytical KV-TL')
plt.plot(x_data, TL(x_data, params[0], Ens[0], params[5]))
for i in range(0, nPks):
    plt.plot(x_data, TL(x_data, params[i], Ens[i], params[5]))
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [K]')
plt.subplot(2,1, 2)
plt.scatter(x_data, total_TL(x_data, *params) - y_data, c='r', linewidth=2, label='Residuals')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Residuals')
plt.xlabel(r'Temperature T [K]')
plt.ylim(-5e4, 5e4)
plt.tight_layout()
res = total_TL(x_data, *params) - y_data
rho = round(params[5], 4)
drho = round(np.sqrt(cov[5][5]), 4)
FOM = round(100 * np.sum(abs(res)) / np.sum(y_data), 2)
myTable = PrettyTable(["rho", "drho", "FOM (%)"])
myTable.add_row([rho, drho, FOM])
print(myTable)
plt.show()
```

| rho | drho | FOM (%) |
|---|---|---|
| 0.0064 | 0.0002 | 3.26 |

最近，Pagonis等人[12]展示了KP-TL、KP-CW和KP-LM方程如何也能用于对来自长石的*多组分*TL、CW-IRSL和线性调制IRSL（LM-IRSL）信号进行计算机解卷积。这些作者描述了来自不同地质来源的多种长石的发光信号，并发现使用EST模型提取的数值参数具有共同特征。他们还表明，通过使用一组共同的模型参数，可以一致地描述在*相同*长石样品中测量的三种发光信号（TL、IRSL和LM-IRSL）。

![img/6c9bb36e5edd70ac8a86661c479d11aa_187_0.png](img/6c9bb36e5edd70ac8a86661c479d11aa_187_0.png)

图 5.4 新辐照长石SAM3样品的实验TL辉光曲线，使用5个峰和KP-TL解析方程(5.2)进行拟合。关于此样品和其他长石TL实验的进一步建模，请参见Pagonis等人[7, 8]。

## 5.5 变换后的KP-TL方程

解析KP-TL方程的变换版本是（Kitis和Pagonis [4]）：

用于CGCD分析的变换KP-TL方程

$$I(T) = I_m \exp \left[ \frac{E (T - T_m)}{k T T_m} \right] \frac{\exp \left[ - (\rho' F^3 + F) \right]}{\exp \left[ - (\rho' F_m^3 + F_m) \right]} \frac{F^2}{F_m^2} \quad (5.4)$$

$$F(T) = \ln \left[ 1 + \frac{1}{f_m} \frac{T^2}{T_m^2} \exp \left[ \frac{E (T - T_m)}{k T T_m} \right] \left( 1 - \frac{2 k T}{E} \right) \right] \quad (5.5)$$

$$F_m(T) = \ln \left[ 1 + \frac{1}{f_m} \left( 1 - \frac{2 k T_m}{E} \right) \right] \quad (5.6)$$

$$f_m = 4.90537 \left(\rho'\right)^{1.21038}$$

其中$F$, $F_m$, $f_m$是无量纲量。这里的拟合参数是$\rho'$, $E$, $T_m$和$I_m$。Kitis和Pagonis [4]表明，无量纲量$f_m$仅取决于无量纲受主密度参数$\rho'$，根据上述经验方程(5.7)，该方程源自Kitis和Pagonis [4]论文中的图5.5b。

图5.5展示了代码5.4中变换KP-TL算法的一个应用实例，应用于本章前面讨论过的Mg$_4$BO$_7$:Dy,Na (MBO)样品的相同TL数据。此示例中的最佳拟合参数为$\rho' = 0.0123 \pm 0.0004$，与Pagonis等人[5]的详细研究一致。

参数$I_m$的值及其对应的温度$T_m$可以直接从实验数据中确定（或至少估算），活化能$E$的值可以通过TL峰的初始上升分析找到。代码5.4中的可调拟合参数是密度参数$\rho'$，其

![img/6c9bb36e5edd70ac8a86661c479d11aa_188_0.png](img/6c9bb36e5edd70ac8a86661c479d11aa_188_0.png)

**图 5.5** 新辐照Mg$_4$BO$_7$:Dy,Na (MBO)样品的实验TL辉光曲线，使用变换后的KP-TL解析方程(5.4)–(5.7)进行单峰拟合。关于此材料实验的进一步建模，请参见Pagonis等人[5]。

在代码中被限制在$\rho' = 0.002$和$\rho' = 0.02$的值范围内（Sfampa等人[13]）。

## 代码 5.4 使用变换后的KP-TL方程对MBO数据进行解卷积

```python
# Deconvolution of MBO data with transformed KP-TL equation
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from prettytable import PrettyTable
data = np.loadtxt('MBO6gynew.txt')
x_data, y_data = data[:, 0] + 273.15, data[:, 1]
z, kB, En = 1.8, 8.617E-5, 1.0
Tmax = x_data[np.argmax(y_data)]
imax = max(y_data)
def test_func(T, rho):
    fm = 4.90537 * rho**1.21038
    Fm = np.log(1 + (1/fm) * (1 - 2*kB*T/En))
    F = np.log(1 + (1/fm) * ((T/Tmax)**2.0) * np.exp(-En*(Tmax-T) / (kB*T*Tmax)) * (1 - 2*kB*T/En))
    return imax * np.exp(-En*(Tmax-T)/(kB*T*Tmax)) * ((F/Fm)**2.0) * np.exp(-rho*(F**3.0)-F) / np.exp(-rho*(Fm**3.0)-Fm)
params, cov = optimize.curve_fit(test_func, x_data, y_data, bounds=(0.002, .02))
drho = round(np.sqrt(cov[0][0]), 5)
plt.subplot(2,1, 1)
plt.plot(x_data, y_data, 'o', c='lightgreen', label='Experiment')
plt.plot(x_data, test_func(x_data, *params), label='KP-TL equation', c='black', linewidth=2)
plt.title('(a)')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature T [$^{\circ}$C]')
#plt.text(400, 1.8e4,'KST4 feldspar')
plt.subplot(2,1, 2)
plt.plot(x_data, test_func(x_data, *params) - y_data, 'o', label='Residuals')
plt.title('(b)')
plt.ylim(-1, 1)
plt.ylabel('Residuals')
plt.xlabel(r'Temperature T [$^{\circ}$C]')
plt.tight_layout()
rho = round(params[0], 4)
res = test_func(x_data, *params) - y_data
FOM = round(100 * np.sum(abs(res)) / np.sum(y_data), 2)
myTable = PrettyTable(["rho", "d(rho)", "FOM"])
myTable.add_row([rho, drho, FOM])
#print(myTable)
plt.show()
```

5.5 变换后的KP-TL方程

173

表 5.1 用于在EST模型内分析TL信号的KP-TL方程表。本表中的方程指的是本章描述的局域化EST模型中的TL。

| 信号类型 | 方程 | 拟合参数 |
| :--- | :--- | :--- |
| TL | **KP-TL方程 (5.2)** | $\rho'$, $B$, $s$, $E$ |
| TL | **变换后的KP-TL方程 (5.4)** | $\rho'$, $T_m$, $I_m$, $E$ |

表5.1总结了在EST模型内描述TL信号的KP方程。

## 5.6 确定长石中TL组分的最优数量

正如Pagonis等人[12]的近期论文中详细描述的，长石TL解卷积过程的第一步是确定拟合TL辉光曲线所需的最优组分数$N$。这些作者使用Levenberg-Marquardt非线性最小二乘拟合程序来最小化品质因数（FOM），并使用FOM作为定量标准，来决定辉光曲线中最优的组分数$N$。

一个典型的具有$N = 7$个组分的TL辉光曲线将由大量的22个自由拟合参数来描述，即能量参数$E_i$ ($i = 1 \dots 7$)、相应的频率参数$s_i$ ($i = 1 \dots 7$)、TL组分的振幅$A_i$ ($i = 1 \dots 7$)以及共同的密度参数$\rho'$。Pagonis等人[12]采用了De Clercq等人[14]的建议，为$N = 7$个组分中的每一个分配相同的$s$值；这将自由拟合参数的数量从22个减少到16个，从而简化并加速了最小二乘拟合过程。

图5.6a–c和代码5.5展示了对样品J1000的一个等分试样进行解卷积过程的结果，该样品最近由Pagonis等人[12]进行了详细研究。该长石样品先前由Brown和Rhodes [15]研究过（实验室代码J1000，一种花岗闪长片麻岩）。关于该样品的几种发光信号的详细分析，请参见Pagonis等人[12]。

这些作者使用$N = 5 - 6 - 7$个组分（如代码5.5所示）来分析TL辉光曲线，如图5.6所示。

对于每个$N$值，计算FOM值，并将FOM作为$N$的函数绘制在图5.6d中。在此示例中，FOM在$N = 7$个组分时显示最小值，因此决定该样品的最优组分数为$N = 7$。将$N$值增加到$N = 8$并未显著改善拟合效果。

在此示例中，参数$E_1 \dots E_7$的值被限制在初始值$E = 0.80, 0.90, 1.06, 1.19, 1.40, 1.60, 1.70$ eV的$\pm 10\%$范围内。频率因子的值被限制在$s = 10^{11} - 10^{14}$ s$^{-1}$的范围内，并且

## 5.6 确定长石中热释光组分的最佳数量

![](img/6c9bb36e5edd70ac8a86661c479d11aa_191_0.png)

图 5.6a 使用原始 KP-TL 方程，对样品 J1000 的瞬态热释光信号进行 $N = 5 - 6 - 7$ 个组分的解卷积；d 图 a–c 中的 FOM 值随组分数量 $N$ 的变化曲线，显示在 $N = 7$ 时 FOM 达到最小值 [12]

密度参数范围为 $\rho' = 0.003 - 0.015$。$s$ 和 $\rho'$ 的初始值分别为 $s = 10^{12} \text{ s}^{-1}$ 和 $\rho' = 0.008$。

### 代码 5.5 确定拟合辉光曲线的最佳组分数量

```python
# Finding the optimal number of components to fit
# the glow curve for sample J1000
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
#Deconvolution of prompt TL with N=5-6-7 components
#using original KP-TL
data = np.loadtxt('J1000prompt.txt')
x_data,y_data = data[:, 0], data[:, 1]
z, kB =1.8, 8.617E-5
def TL(T, B,En ,rho, s):
    return abs(B) * np.exp(-rho*( np.log(1+z*s*kB*(((T+273)**2.0)/np.abs(En))*np.exp(-En/(kB*(T+273)))*(1-2*kB*(T+273)/En))**3.0))*(En**2.0-6*(kB**2.0)*((T+273)**2.0))*((np.log(1+z*s*kB*((T+273)**2.0)/abs(En))*np.exp(-En/(kB*(T+273)))*(1-2*kB*(T+273)/En))**2.0)/(En*kB*s*((T+273)**2)*z-2*(kB**2.0)*s*z*((T+273)**3.0)+np.exp(En/(kB*(T+273)))*En)
def total_TL(T, *inis):
    u=np.array([0 for i in range(len(x_data))])
    Bs, Ens,rho,s=    inis[0:nPks], inis[nPks:2*nPks],inis[-2],inis[-1]
    for i in range(nPks):
        u=u+TL(T,Bs[i],Ens[i],rho,s)
    return u
def main(nPks):
    Bs=[2e17]*7
    B=Bs[0:nPks]
    lowB, highB=[0.01*x for x in B],  [50*x for x in B]
    lowrho, highrho, rho= [0.003,.015,.008]
    lows, highs, s =[1e11, 1e14, 1e12]
    Ens=[.8, .9,1.06,1.19,1.4,1.6,1.7,1.8]
    En=Ens[0:nPks]
    lowEn,highEn =[0.9*x for x in En],[1.1*x for x in En]
    inis=B+En+[rho]+[s]
    lowbnds=lowB+lowEn+[lowrho]+[lows]
    highbnds=highB+highEn+[highrho]+[highs]
    params, params_covariance = optimize.curve_fit(total_TL,x_data,y_data,p0=inis,bounds=(lowbnds,highbnds),maxfev=10000)
    plt.subplot(2,2, nPks-4)
    plt.scatter(x_data, y_data,c='r')
    plt.plot(x_data, total_TL(x_data,*params),c='black',label='N='+str(nPks),linewidth=1)
    for i in range(0,nPks):
        plt.plot(x_data, TL(x_data,params[i],params[nPks+i],params[-2],params[-1]))
    leg = plt.legend()
    leg.get_frame().set_linewidth(0.0)
    plt.ylabel('TL [a.u.]')
    plt.xlabel(r'Temperature T [$^{o}C$]')
    res=total_TL(x_data, *params)-y_data
    FOM=100*np.sum(abs(res))/np.sum(y_data)
    FOMS[nPks-5]=FOM
FOMS=[0]*3
for nPks in range(7,4,-1):
    main(nPks)
plt.subplot(2,2, 4)
plt.plot(range(5,8),FOMS,'o-')
plt.ylabel('FOM [%]')
plt.xlabel(r'# of components N')
plt.ylim([0, 5])
my_xticks = [5,6,7]
plt.xticks(range(5,8), my_xticks)
plt.tight_layout()
plt.show()
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_193_0.png)

图 5.7 和代码 5.6 展示了使用*最佳*组分数量 $N = 7$ 以及 KP-TL 方程 (5.2) 对瞬态热释光信号进行解卷积的结果。复杂的热释光辉光曲线被分析为七个独立峰的总和，这些峰分别位于大约 $T_m = 82, 116, 162, 214, 274, 340, 408^\circ\text{C}$ 的温度处。这七个峰在图 5.7 中被标记为峰 1 到峰 7。

从图 5.7 的最小二乘拟合中获得的最佳拟合参数为频率因子 $s = 7.8 \times 10^{11} \text{ s}^{-1}$ 和 $\rho' = 0.113$。这些值与 Pagonis 等人 [12] 之前报道的样品 J1000 的另一份等分试样的值一致。代码 5.6 中获得的 FOM 值为 FOM = 0.8%，表明与实验数据拟合极佳。最佳拟合能量值为 $E_1 = 0.82, E_2 = 0.90, E_3 = 1.01, E_4 = 1.13, E_5 = 1.28, E_6 = 1.44, E_7 = 1.61 \text{ eV}$。

### 代码 5.6 使用最佳峰数 N=7 对 J1000 进行解卷积

```python
# J1000 deconvolution with optimal number of peaks N=7
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('J1000prompt.txt')
x_data,y_data = data[:, 0], data[:, 1]
z,    kB =1.8, 8.617E-5
def TL(T, B,En ,rho, s):
    return abs(B)* np.exp(-rho*( (np.log(1+z*s*kB*(((T+273)**2.0)/np.abs(En)))*np.exp(-En/(kB*(T+273))))*(1-2*kB*(T+273)/En)))**3.0)*(En**2.0-6*(kB**2.0)((T+273)**2.0))*((np.log(1+z*s*kB*(((T+273)**2.0)/abs(En)))*np.exp(-En/(kB*(T+273))))*(1-2*kB*(T+273)/En)))**2.0)/(En*kB*s*((T+273)**2)*z-2*(kB**2.0)s*z*((T+273)**3.0)+np.exp(En/(kB*(T+273))))*En)
def total_TL(T, *inis):
    u=np.array([0 for i in range(len(x_data))])
    Bs, Ens,rho,s=    inis[0:nPks], inis[nPks:2*nPks],inis[-2],inis[-1]
    for i in range(nPks):
        u=u+TL(T,Bs[i],Ens[i],rho,s)
    return u
nPks=7
B=[2e17]*7
lowB, highB=[0.01*x for x in B], [50*x for x in B]
lowrho, highrho, rho= [0.003, .015, .008]
lows, highs, s =[1e11, 1e14, 1e12]
En=[.8,  .9,1.06,1.19,1.4,1.6,1.7]
lowEn,highEn =[0.9*x for x in En],[1.1*x for x in En]
inis=B+En+[rho]+[s]
lowbnds=lowB+lowEn+[lowrho]+[lows]
highbnds=highB+highEn+[highrho]+[highs]
params, params_covariance = optimize.curve_fit(total_TL,x_data,y_data,p0=inis,bounds=(lowbnds,highbnds),maxfev=10000)
plt.scatter(x_data, y_data,c='r',label='Granitic gneiss')
plt.plot(x_data, total_TL(x_data,*params),c='black',label='KP-TL  N='+str(nPks),linewidth=1)
for i in range(0,nPks):
    plt.plot(x_data, TL(x_data, params[i],params[nPks+i],params[-2],params[-1]))
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL [a.u.]')
plt.xlabel(r'Temperature T [$^{\circ}$C]')
res=total_TL(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
plt.text(90,.2e6,'1')
plt.text(110,1e6,'2')
plt.text(150,1e6,'3')
plt.text(210,.4e6,'4')
plt.text(280,.3e6,'5')
plt.text(330,.2e6,'6')
plt.text(390,.2e6,'7')
plt.show()
```

必须注意的是，对辐照后的长石样品进行预热处理会导致低温热释光组分的高度降低，并使其逐渐向更高温度偏移。由于热释光峰的温度和高度发生了这些变化，因此无法使用 KP-TL 方程 (5.2) 对预热样品的热释光进行 CGCD 分析。直接应用方程 (5.2) 处理预热样品将得到错误的动力学参数 $E_i$、$s$ 和 $p'$ 等值。然而，我们可以使用*变换后的* KP-TL 方程 (5.4) 来追踪热释光辉光曲线各组分发生的变化。这些变化是由于最近邻距离的截断分布发生变化所致。

## 参考文献

1. V. Pagonis, C. Schmidt, S. Kreutzer, Simulating feldspar luminescence phenomena using R. J. Lumin. **235**, 117999 (2021)
2. G.S. Polymeris, N. Tsirliganis, Z. Loukou, G. Kitis, A comparative study of the anomalous fading effects of TL and OSL signals of Durango apatite. Phys. Status Solidi (a) **203**(3), 578–590 (2006)
3. G. Kitis, V. Pagonis, Analytical solutions for stimulated luminescence emission from tunneling recombination in random distributions of defects. J. Lumin. **137**, 109–115 (2013)
4. G. Kitis, V. Pagonis, Properties of thermoluminescence glow curves from tunneling recombination processes in random distributions of defects. J. Lumin. **153**, 118–124 (2014)
5. V. Pagonis, N. Brown, G.S. Polymeris, G. Kitis, Comprehensive analysis of thermoluminescence signals in Mg4BO7: Dy, Na dosimeter. J. Lumin. **213**, 334–342 (2019)
6. V. Pagonis, J. Friedrich, M. Discher, A. Müller-Kirschbaum, V. Schlosser, S. Kreutzer, R. Chen, C. Schmidt, Excited state luminescence signals from a random distribution of defects: a new Monte Carlo simulation approach for feldspar. J. Lumin. **207**, 266–272 (2019)
7. G.S. Polymeris, V. Pagonis, G. Kitis, Thermoluminescence glow curves in preheated feldspar samples: an interpretation based on random defect distributions. Radiat. Meas. **97**, 20–27 (2017)
8. Vasilis Pagonis, George Kitis, George S. Polymeris, Quantum tunneling processes in feldspars: using thermoluminescence signals in thermochronometry. Radiat. Meas. **134**, 106325 (2020)
9. G.S. Polymeris, E. Theodosoglou, G. Kitis, N.C. Tsirliganis, A. Koroneos, K.M. Paraskevopoulos, Preliminary results on structural state characterization of K-feldspars by using thermoluminescence. Mediter. Archaeol. Archaeom. **13**(3), 155–161 (2013)
10. V. Pagonis, *Luminescence: Data Analysis and Modeling Using R* (Use R! Springer International Publishing, 2021)
11. E. Şahiner, G. Kitis, V. Pagonis, N. Meriç, G.S. Polymeris, Tunnelling recombination in conventional, post-infrared and post-infrared multi-elevated temperature IRSL signals in microcline K-feldspar. J. Lumin. **188**, 514–523 (2017)
12. Vasilis Pagonis, Nathan D. Brown, Jun Peng, George Kitis, George S. Polymeris, On the deconvolution of promptly measured luminescence signals in feldspars. J. Lumin. **239**, 118334 (2021)
13. I.K. Sfampa, G.S. Polymeris, V. Pagonis, E. Theodosoglou, N.C. Tsirliganis, G. Kitis, Correlation of basic TL, OSL and IRSL properties of ten K-feldspar samples of various origins. Nucl. Instrum. Methods Phys. Res., Sect. B **359**, 89–98 (2015)
14. Olivier Q. De Clercq, Du, Jiaren, Philippe F. Smet, Jonas J. Joos, Dirk Poelman, Predicting the afterglow duration in persistent phosphors: a validated approach to derive trap depth distributions. Phys. Chem. Chem. Phys. **20**, 30455–30465 (2018)
15. N.D. Brown, E.J. Rhodes, Dose-rate dependence of natural TL signals from feldspars extracted from bedrock samples. Radiat. Meas. **128**, 106188 (2019)

## 第6章
ITL信号：模型

## 6.1 引言

本章我们将探讨几种常用于分析等温发光信号（ITL）的模型。本章的目标之一是概述可能使ITL及其他无形状信号分析复杂化的各种因素，并强调在对同一样品进行TL测量的同时，进行多次ITL实验的重要性。通过比较剂量学材料MgB₄O₇:Dy,Na（MBO）和LiB₄O₇:Cu,In（LBO），我们详细讨论了源于离域跃迁和局域跃迁的信号之间的差异。

第6.2节概述了ITL实验以及这些实验在正确解释实验结果方面带来的特殊挑战。随后，第6.3节对MBO和LBO剂量计中的ITL和TL信号进行了详细的比较研究，说明了研究人员如何获取信息，以帮助决定解释剂量学材料中ITL和TL信号的正确模型。

第6.4节描述了使用衰减指数和（FOK-ITL方程）分析ITL信号的方法，该方法基于一级动力学过程的假设。

第6.5节讨论了如何使用解析的Kitis-Vlachos方程（KV-ITL）分析ITL信号，该方程基于GOT离域模型的Lambert解（Kitis和Vlachos [1]）。随后，第6.6节介绍了用于混合级动力学（MOK）和一般级动力学（GOK）模型的解析MOK-ITL和GOK-ITL方程，这些模型也基于离域跃迁的假设（Chen和Pagonis [2]）。

在上述每个模型中，我们都提供了用于模拟相关模型参数对ITL信号形状和幅度影响的Python代码。

第6.8节介绍了用于分析ITL信号的解析KP-ITL方程，该方程由Kitis和Pagonis [3]开发，基于Jain等人[4]的EST局域跃迁模型。最后的第6.9节总结了可用于分析ITL信号的解析方程。

图6.1展示了本章讨论的模型概览。

![图6.1 本章讨论的ITL模型概览及相应的解析方程。*离域*模型包括：一级动力学（FOK）、一般单陷阱（GOT）、混合级动力学（MOK）和经验一般级动力学（GOK）。激发态隧穿（EST）模型是一种*局域*跃迁模型。解析方程总结在表6.1中](img/6c9bb36e5edd70ac8a86661c479d11aa_197_0.png)

## 6.2 ITL信号概述及其带来的挑战

ITL信号通常是随时间单调衰减的无形状函数，其分析方法并不总是明确的。与ITL信号分析相关的一些挑战包括：

- 1. 通常，我们不知道应该使用哪种模型进行分析。例如，应该使用基于局域电子跃迁还是离域电子跃迁的模型？这是一个基本问题，对正确解释实验结果具有重要影响。
- 2. ITL信号中的分量数量也是未知的。作为一般原则，应使用尽可能少的分量来获得良好的数据拟合。
- 3. 必须始终牢记，即使使用某个模型对实验数据获得了极好的拟合，也绝不保证使用的是正确的模型。

研究人员在尝试分析来自剂量学材料的无形状CW-OSL或CW-IRSL信号时，会面临完全相同的问题和未知情况。

分析等温和/或CW-OSL信号最常见的方法是假设信号可以描述为几个指数衰减分量的和（即FOK-ITL方程）。作为第二步，可以通过逐渐增加用于拟合过程的数据点数量来分析信号的不同部分。如果在此类分析中以系统的方式获得相同的参数，那么可以对拟合过程和模型更有信心。

另一个使ITL（或CW-OSL、CW-IRSL）信号分析复杂化的问题是可能存在复合效应，这会扭曲一级指数曲线的形状。在这种情况下，可以使用KV-ITL或KV-CW方程，它们通过使用复合比$R$来描述复合效应。或者，可以使用MOK-ITL或GOK-ITL方程，其中复合效应分别由混合级和一般级动力学参数$\alpha$、$b$描述。

最后，如果材料表现出异常衰减效应，应研究量子隧穿效应是否影响了信号的形状。在这种情况下，可以尝试使用前一章讨论的TLT模型，特别是解析的KP-ITL方程。

基于以上所有原因，ITL数据应仔细分析，并且几乎总是与其他类型的数据（TL、OSL等）结合分析。结合不同分析方法结果的重要性再怎么强调也不为过。

我们将在下一节开始讨论，通过考虑两种不同剂量计材料中ITL和TL信号的详细比较。此比较将说明可用于决定分析发光信号最佳模型的一些方法。

## 6.3 MBO和LBO剂量计中ITL与TL信号的比较研究

作为研究人员如何决定分析发光数据正确模型的一个全面示例，我们现在讨论Kitis等人[5]的工作。他们的目标是研究ITL实验结合TL数据是否可用于区分离域模型和局域量子隧穿模型。

图6.2展示了剂量学材料四硼酸镁MgB₄O₇:Dy, Na（MBO）和四硼酸锂LiB₄O₇:Cu, In（LBO）的TL发光曲线比较（Kitis等人[5]）。为了便于比较，TL发光曲线已归一化到相同高度。请注意，这两种材料中200°C附近主要剂量学峰的形状和宽度非常不同。此外，LBO中TL峰的整体形状是不对称的，而MBO中的TL峰则非常接近对称。

![**图6.2** 剂量学材料四硼酸镁MgB₄O₇:Dy, Na（MBO）和四硼酸锂LiB₄O₇:Cu, In（LBO）的TL发光曲线比较。更详细的比较请参见Kitis等人[5]](img/6c9bb36e5edd70ac8a86661c479d11aa_199_0.png)

除了宽度上的差异外，MBO和LBO中的TL峰在等温衰减实验中的行为也大不相同。图6.3展示了在不同温度下测量的两个样品的ITL信号比较。

ITL实验的实验步骤如下：将一份样品退火以清空陷阱，然后用测试剂量TD=1 Gy进行辐照，接着加热到温度$T_{ISO}$，在此温度下保持500秒，同时测量ITL信号。然后，对新的等温衰减温度$T_{ISO}$重复整个过程（Kitis等人[5]）。图6.3中LBO和MBO的等温实验温度范围大致相同，但很明显，两个样品的ITL信号行为非常不同。

对于LBO，ITL曲线显示出衰减率对等温温度$T_{ISO}$的强烈依赖性。具体来说，随着$T_{ISO}$的升高，LBO的ITL信号降低了约两个数量级。另一方面，MBO的ITL信号仅略微降低超过一个数量级。值得注意的是，LBO在95°C时的ITL信号几乎是恒定的，而MBO在88°C时的相应ITL信号在500秒的衰减时间内衰减了5倍。

LBO和MBO的ITL信号和TL发光曲线之间的这些巨大差异表明，每种材料可能涉及不同的发光机制。可以通过将ITL信号的分析与TL信号的测量和分析相结合来进一步探索发光机制。

图6.4a、b所示的残余TL（RTL）曲线为两种材料中不同的发光机制提供了进一步证据。这些系列

![](img/6c9bb36e5edd70ac8a86661c479d11aa_200_0.png)

图 6.3 样品 LBO 和 MBO 的等温实验对比。这两个样品的不同行为表明，每种情况涉及不同的发光机制。更多细节请参见 Kitis 等人 [5]。

在上述 ITL 实验之后，测量了 RTL 发光曲线。图 6.4a 中一系列 TL 发光曲线中，LBO 的最大强度温度（$T_{\text{max}}$）仅移动了几度，而图 6.4b 中一系列 TL 发光曲线中，MBO 对应的 $T_{\text{max}}$ 则发生了显著变化。

Kitis 等人 [5] 表明，LBO 的 ITL 和 TL 信号都可以在标准的非局域化模型内描述，使用 KV-ITL 方程和/或 GOK-ITL 方程。相比之下，MBO 的 ITL 和 TL 信号只能通过使用与具有量子隧穿跃迁的局域化 EST 模型相关的 KP-ITL 方程来准确描述。这些结果也与应用初始上升法确定活化能 $E$ 一致，并且与 MBO 在室温下表现出异常衰减的实验观察一致。

基于这些广泛实验的结果，Kitis 等人 [5] 得出结论，通过组合实验（如 TL、ITL、衰减）并使用局域化和非局域化模型分析这些信号，可以区分剂量测定材料的非局域化和局域化模型。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_201_0.png)

图 6.4 a 样品 LBO 在辐照并加热至图例所示温度后的一系列残余 TL 发光曲线示例，以及 b 样品 MBO 的类似测量的一系列 TL 发光曲线。这两个样品的不同行为表明，每种情况涉及不同的发光机制。更多细节请参见 Kitis 等人 [5]。

## 6.4 用于 ITL 信号 CCDA 分析的 FOK-ITL 方程

分析等温和/或 CW-OSL 信号的一种常用方法是假设信号可以描述为几个指数衰减分量的和。这种分析中隐含的假设是信号遵循一级动力学，并且叠加原理（SP）成立。关于 SP 的讨论，读者可参考 Kitis 等人 [6] 的综述论文。

当在 ITL 实验期间在恒定温度 $T_{ISO}$ 下进行热激发时，激发速率 $p(t)$（s$^{-1}$）是恒定的，由下式给出：

$$p = s \exp \left[ \frac{-E}{k_B T_{ISO}} \right] = 1/\tau \quad (6.1)$$

其中 $E$、$s$ 是陷阱的热动力学参数，$k_B$ 是玻尔兹曼常数。这里 $\tau$（s）是温度 $T_{ISO}$ 下 ITL 信号的特征衰减时间。

在第 2 章中，我们看到在一级动力学的情况下，等温信号的强度 $I(t)$ 是一个简单的衰减指数：

$$I(t) = -\frac{dn}{dt} = n_0 (1/\tau) \exp \{-t/\tau\} \quad (6.2)$$

其中 $\tau$ 在公式 (6.1) 中定义。

为了进行 CCDA 分析，我们使用以下形式的方程，称为 *FOK-ITL 方程*：

> **用于 ITL 信号 CCDA 分析的 FOK-ITL 方程**

$$I(t) = A \exp \{-t/\tau\} \quad (6.3)$$

对公式 (6.1) 取自然对数：

> **使用阿伦尼乌斯图的等温分析**

$$\ln \tau = -\ln s + \frac{E}{k_B T_{ISO}} \quad (6.4)$$

这种常用的 CCDA 分析 ITL 数据的方法分两步进行。首先，在不同温度 $T_{ISO}$ 下，用指数衰减函数拟合 ITL 强度。从这些拟合中，获得衰减常数 $\tau$ 作为 $T_{ISO}$ 的函数。

其次，创建 $\ln \tau$ 值相对于 $1/ (k_B T_{ISO})$ 的阿伦尼乌斯图。根据公式 (6.4)，最佳拟合线的斜率是活化能 $E$，y 轴截距等于 $-\ln s$，因此也可以获得陷阱的频率因子 $s$。

一个重要的实验考虑因素是 ITL 实验的持续时间，以及这可能如何影响 ITL 信号的形状。在分析信号时的一个良好实践是分析信号的不同时间间隔，通过逐渐增加用于拟合过程的数据点数量。如果在此类分析中以系统的方式获得相同的参数，那么可以对拟合过程和模型内推导出的参数更有信心。这种相同类型的分析也可以应用于无特征的 CW-OSL 和 CW-IRSL 信号。

然而，如果在增加分析点数时，沿 ITL 衰减曲线的衰减时间 $\tau$ 发生变化，这表明 ITL 信号包含多个指数分量。这种情况下的另一种可能解释是，发光过程中可能存在显著的再捕获，需要进一步分析。例如，作为下一步，可以尝试使用下一节中描述的 KV-ITL 方程。

## 6.5 用于 ITL 信号 CCDA 分析的 KV-ITL 方程

正如我们在第 2 章中看到的，Kitis 和 Vlachos [1] 得到了以下 *KV-ITL* 方程：

$$I(t) = \frac{N R}{(1-R)^2} \frac{s \exp[-E/(k_B T_{ISO})]}{W[e^z] + W[e^z]^2} \quad (6.5)$$

$$z = \frac{1}{c} - \ln(c) + \frac{s \exp[-E/(k_B T_{ISO})] t}{(1-R)} \quad (6.6)$$

$$c = \frac{n_0}{N} \frac{1-R}{R} \quad (6.7)$$

为了实际拟合实验数据，我们定义了两个新常数 $s'$（$s^{-1}$）和 $A$（a.u.）：

$$s' = \frac{s \exp[-E/(k_B T_{ISO})]}{1-R} \quad (6.8)$$

$$A = \frac{N R}{(1-R)^2} s \exp[-E/(k_B T_{ISO})] \quad (6.9)$$

并将 *KV-ITL 方程* 写成以下形式：

> **用于 ITL 信号 CCDA 的 KV-ITL 方程（$c > 0$）**

$$I(t) = \frac{A}{W[e^z] + W[e^z]^2} \quad (6.10)$$

$$z = \frac{1}{c} - \ln(c) + s' t \quad (6.11)$$

使用 KV-ITL 方程时的拟合参数是 ITL 过程的有效速率常数 $s'$（单位 $s^{-1}$）、比例常数 $A$、无量纲正常数 $c > 0$ 以及恒定的实验背景 $bgd$（如果需要）。代码 6.1 和图 6.5a 显示了 KV-ITL 方程 (6.5) 在不同再捕获比 $R = 0.01, 0.1, 0.95$（对应的 $c = 9, 1, 0.05$）下的绘图。此代码中的参数为 $s = 10^{12} s^{-1}$，$E = 1$ eV，$N = 10^{10} \text{cm}^{-3}$，$n_0 = 10^9 \text{cm}^{-3}$，温度 $T_{ISO} = 110^\circ\text{C}$。

图 6.5a 显示，随着再捕获比 $R$ 的增加，由于更强的再捕获，ITL 过程变得更慢。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_204_0.png)

图 6.5 a 对于 3 个不同的再捕获比 $R = 0.01$、$0.1$、$0.95$ 的 KV-ITL 方程 (6.5) 的绘图。随着 $R$ 值的减小，ITL 曲线的形状趋向于一级动力学特征的指数衰减曲线。b 对于 ITL 实验中不同温度的相同 KV-ITL 方程 (6.5) 的绘图。所有信号均归一化到其最大值。

图 6.5b 显示了在 ITL 实验中不同温度 $T_{ISO} = 110, 120, 130 ^\circ\text{C}$ 下相同 KV-ITL 方程 (6.5) 的绘图。图 6.5b 显示，随着温度 $T_{ISO}$ 的升高，ITL 过程发生得更快（图 6.5）。

### 代码 6.1 用于等温分析的 KV-ITL 方程绘图

```python
#plot KV-ITL equation for delocalized processes
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy.special import wrightomega
def KVITL(R,pITL):
    c=(n0/N)*(1-R)/R
    zITL=(1/c)-np.log(c)+(pITL*n0/(c*N*R))*t
    lam=wrightomega(zITL)
    ITL=(N*R/((1-R)**2.0))*pITL/(lam+lam**2)
    plt.plot(t,ITL/max(ITL),symbs[j-1],linewidth=2,label=labls[j-1])
N,      s,    E,   n0 ,   kB=\n1e10, 1e12, 1,   1e9,   8.617e-5
t = np.linspace(0, 100, 100)
Tiso=110+273.15
pITL=s*np.exp(-E/(kB*Tiso))
Rs=[0.01,.1,.95]
symbs=['+','^','o']
labls=['R='+str(x) for x in Rs]
plt.subplot(1,2,1)
for j in range(1,4):
    KVITL(Rs[j-1],pITL)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.text(45,.7,'KV-ITL equation')
plt.ylabel('ITL [a.u]')
plt.title('(a)')
plt.subplot(1,2,2)
Tiso=[110,120,130]
pITL=[s*np.exp(-E/(kB*(x+273.15))) for x in Tiso]
labls=['T='+str(x)+r'$^o$C' for x in Tiso]
for j in range(1,4):
    KVITL(0.1,pITL[j-1])
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.ylabel('ITL [a.u]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

## 6.6 用于 ITL 信号 CCDA 分析的 MOK-ITL 方程

在第 2 章中，我们看到了用于非局域化 ITL 信号 CCDA 的 MOK-ITL 方程：

$$I(t) = g N_d^2 \frac{\alpha \lambda F(t)}{[F(t) - \alpha]^2} \quad (6.12)$$

$$F(t) = \exp \{g N_d \lambda t\} \quad (6.13)$$

其中 $\lambda = s \exp[-E/(kT_{ISO})]$ 是 ITL 过程的激发速率，$N_d$ 是竞争陷阱的浓度。

## 6.6 用于ITL信号CCDA分析的MOK-ITL方程

图6.6a和代码6.2展示了该MOK-ITL方程（6.12）在不同混合级动力学参数α = 0.01, 0.5, 0.99值下的绘图。MOK模型中的参数为n₀ = N₁ = 10¹⁰ cm⁻³，激发速率λ = 0.05 s⁻¹，竞争陷阱浓度值分别为N_d=10¹², 10¹⁰, 10⁸ cm⁻³。MOK参数α和常数g的计算方法如第2章所述，分别使用其定义α = n₀/(n₀ + N_d)和g = 1/(N₁ + N_d)。

随着图6.6a中α值的增加，ITL过程变慢，动力学从一级变为二级。当α = 0.01时，ITL信号接近一级动力学，衰减为单指数衰减，在图6.6a的半对数坐标上显示为一条直线（+符号）。

### 代码6.2 用于等温分析的MOK-ITL和GOK-ITL方程绘图

```python
#plot MOK-ITL and GOK-ITL equation for delocalized processes
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
def MOKITL( Nd,n):
    alpha, g =n10/(n10+Nd), 1/(N1+Nd)
    Ft=np.exp(g*Nd*lamda*t)
    ITL=g*(Nd**2.0)*alpha*lamda*Ft/((Ft-alpha)**2.0)
    plt.plot(t,np.log(ITL),symbs[n],\n    label=r'$\alpha$='+f'{alpha:.2f}',linewidth=2)
    return ITL
def GOKITL(b,n):
    c=(n10/N1)**(b-1)
    ITL=n10*c*lamda*(1+lamda*c*(b-1)*t)**(-b/(b-1))
    plt.plot(t,np.log(ITL),symbs[n],\n    label=labls[n],linewidth=2)
n10, N1=1e10, 1e10
t = np.linspace(0, 130,20)
N1ds=[1e12,1e10,1e8]
symbs=['+-','^-','o-']
plt.subplot(1,2,1)
lamda=0.05
for j in range(1,4):
    MOKITL(N1ds[j-1],j-1)
plt.text(30,15,"MOK-ITL")
plt.xlabel('Time [s]')
plt.ylabel('ln(ITL)')
plt.title('(a)')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.subplot(1,2,2)
lamda=0.1
Rs=[1.01,1.5,1.9]
labls=['b='+str(x) for x in Rs]
for j in range(1,4):
    GOKITL(Rs[j-1],j-1)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.text(30,11,'GOK-ITL')
plt.ylabel('ln(ITL)')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

为了将MOK-ITL方程用于CCDA分析，我们引入两个新常数$s'$ ($s^{-1}$) 和 $A$ (a.u.)，使得 $A = g N_d^2 \alpha \lambda$，以及一个有效频率因子 $s' = g N_d \lambda$ ($s^{-1}$)，从而由方程（6.12）和（6.13）得到：

> **用于ITL信号CCDA分析的MOK-ITL方程**

$$I(t) = \frac{A F(t)}{[F(t) - \alpha]^2} \quad (6.14)$$

$$F(t) = \exp\{s' t\} \quad (6.15)$$

我们将在下一章中使用此方程来分析ITL实验数据。该MOK-ITL方程中的最佳拟合参数是有效频率因子 $s'$ ($s^{-1}$)、比例因子 $A$ 和MOK参数 $\alpha$。

## 6.7 用于ITL信号CCDA分析的GOK-ITL方程

我们在第2章中也看到了*GOK-ITL方程*：

> $$I(T) = n_0 c \lambda [1 + (b - 1) c \lambda t]^{-b/(b-1)} \quad (6.16)$$

其中 $c = (n_0/N)^{b-1}$，$b$ 是一般级动力学参数，激发速率 $\lambda = s \exp[-E/(kT_{ISO})]$，$T_{ISO}$ 是ITL实验期间的恒定温度。

图6.6b和代码6.2展示了该GOK-ITL方程在不同一般级动力学参数 $b = 1.01, 1.5, 1.9$ 值下的绘图。此代码中的参数为 $n_0 = N_1 = 10^{10} \text{ cm}^{-3}$ 和激发速率 $\lambda = 0.1 \text{ s}^{-1}$。

随着图6.6b中 $b$ 值的增加，ITL过程变慢，动力学从一级变为二级动力学。当 $b=1.01$ 时，ITL信号接近一级动力学，衰减为单指数衰减，在图6.6b的半对数坐标上显示为一条直线（+符号）。

为了CCDA目的，我们通过引入两个新常数来重写此方程：有效频率因子 $s' = c \lambda$ ($s^{-1}$)，以及幅度 $A$ (a.u.)，使得 $A = n_0 c \lambda$，从而得到：

> **用于ITL信号CCDA的GOK-ITL方程**

$$I(T) = A \left[ 1 + (b - 1) s' t \right]^{-b/(b-1)}$$

(6.17)

我们将在下一章中使用此方程来分析ITL实验数据。该GOK-ITL方程中的最佳拟合参数是有效频率因子 $s'$ ($s^{-1}$)、比例因子 $A$ 和GOK参数 $b$。

## 6.8 用于ITL信号CCDA分析的KP-ITL方程

正如我们在第2章中所见，以下*KP-ITL方程*在局域化EST模型的框架内描述了ITL信号：

$$I(t) = \frac{3n_0 s z \rho' F(t)^2 e^{-\rho'(F(t))^3}}{1 + z s \exp(-E/k_B T_{ISO}) t}$$

(6.18)

$$F(t) = \ln \left[ 1 + z s \exp(-E/k_B T_{ISO}) t \right]$$

(6.19)

为了拟合实验数据的实际工作，我们代入 $s' = z s \exp(-E/k_B T_{ISO})$ ($s^{-1}$)，并使用以下形式的*KP-ITL方程*：

> **用于ITL信号CCDA分析的KP-ITL方程**

$$I(t) = \frac{A F(t)^2 e^{-\rho'(F(t))^3}}{1 + s' t}$$

(6.20)

$$F(t) = \ln(1 + s' t)$$

(6.21)

拟合参数是ITL过程的有效频率因子 $s'$（单位为 $s^{-1}$）、比例常数 $A$ 和无量纲受主密度 $\rho'$。当然，如果需要，可以在此方程中添加一个常数实验背景 $bgd$。

几项实验研究发现，无量纲密度的典型值在 $\rho' = 0.003-0.02$ 范围内（例如，参见Pagonis等人[7]对23个长石样品的综合研究，以及Pagonis等人[8]最近的广泛研究）。

图6.7 a 无量纲密度 $\rho' = 0.001, 0.005, 0.01$ 取三个不同值时的KP-ITL方程（6.20）绘图。随着 $\rho'$ 值的增加，ITL曲线下降更快；b ITL实验中不同温度下的KP-ITL方程绘图。所有曲线均归一化到其最大值。

代码6.3和图6.7a展示了KP-ITL方程（6.20）在不同无量纲密度 $\rho' = 0.001, 0.005, 0.01$ 值下的绘图。此代码中的参数为 $s = 10^{12} s^{-1}$，$E = 1$ eV 和 $T_{ISO} = 170 ^\circ$C。随着图6.7a中密度 $\rho'$ 值的增加，ITL过程变快，因为电子-空穴对之间的平均距离减小。类似地，图6.7b显示，当温度 $T_{ISO}$ 升高时，ITL变快。

### 代码6.3 用于等温分析的KP-ITL方程绘图

```python
#plot KP-ITL equation for localized processes
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
def KPITL(rho,pITL):
    ITL=np.exp (-rho*(np.log(1 + z*pITL*t))\n        ** 3.0)*(np.log(1+z*pITL*t)**2.0)/(1+z*t*pITL)
    plt.plot(t,ITL/max(ITL),symbs[j-1], linewidth=2,
    label=labls[j-1])
s,    E,    kB,       z=\n1e12,  1,    8.617e-5, 1.8
t = np.linspace(1, 100, 100)
Tiso=170+273.15
pITL=s*np.exp(-E/(kB*Tiso))
rhos=[1e-3,5e-3,1e-2]
labls=[r'$\rho$'+'"='+str(x) for x in rhos]
symbs=['+-','^-','o-']
plt.subplot(1,2,1)
for j in range(1,4):
    KPITL(rhos[j-1],pITL)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.text(45,.6,'KP-ITL equation')
plt.ylabel('ITL [a.u]')
plt.title('(a)')
plt.subplot(1,2,2)
Tiso=[170,180,190]
pITL=[s*np.exp(-E/(kB*(x+273.15))) for x in Tiso]
labls=['T='+str(x)+r'$^o$C' for x in Tiso]
for j in range(1,4):
    KPITL(0.01,pITL[j-1])
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.ylabel('ITL [a.u]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

## 6.9 ITL解析方程总结

下表6.1总结了本章讨论的可用于ITL信号CCDA分析的解析方程。在下一章中，我们将把这些方程应用于实验ITL数据。

表6.1 本章开发的用于ITL信号CCDA分析的解析方程表。前四项涉及TL的*非局域化*模型（FOK、KV、MOK、GOK），最后一项涉及*局域化*EST模型。

| 模型 | 解析TL方程 | 拟合参数 |
| :--- | :--- | :--- |
| FOK | **FOK-ITL** 方程 (6.3) | $\tau$, $A$ (或 $\lambda = 1/\tau$) |
| GOT | **KV-ITL** 方程 (6.10) | $c$, $s'$, $A$ |
| MOK | **MOK-ITL** 方程 (6.14) | $\alpha$, $s'$, $A$ |
| GOK | **GOK-ITL** 方程 (6.17) | $b$, $s'$, $A$ |
| EST | **KP-ITL** 方程 (6.20) | $\rho'$, $s'$, $A$ |

## 参考文献

1. G. Kitis, N.D. Vlachos, General semi-analytical expressions for TL, OSL and other luminescence stimulation modes derived from the OTOR model using the Lambert W-function. Radiat. Meas. **48**, 47–54 (2013)
2. R. Chen, V. Pagonis, *Thermally and Optically Stimulated Luminescence: A Simulation Approach* (Wiley, Chichester, 2011)
3. G. Kitis, V. Pagonis, Analytical solutions for stimulated luminescence emission from tunneling recombination in random distributions of defects. J. Lumin. **137**, 109–115 (2013)
4. M. Jain, B. Guralnik, M.T. Andersen, Stimulated luminescence emission from localized recombination in randomly distributed defects. J. Phys.: Condens. Matter **24**(38), 385402 (2012)
5. G. Kitis, G.S. Polymeris, I.K. Sfampa, M. Prokic, N. Meriç, V. Pagonis, Prompt isothermal decay of thermoluminescence in Mg4BO7: Dy, Na and Li4BO7:Cu, in dosimeters. Radiat. Meas. **84**, 15–25 (2016)
6. G. Kitis, G.S. Polymeris, V. Pagonis, Stimulated luminescence emission: from phenomenological models to master analytical equations. Appl. Radiat. Isot. **153**, 108797 (2019)
7. V. Pagonis, M. Jain, K.J. Thomsen, A.S. Murray, On the shape of continuous wave infrared stimulated luminescence signals from feldspars: a case study. J. Lumin. **153**, 96–103 (2014)
8. Vasilis Pagonis, Nathan D. Brown, Jun Peng, George Kitis, George S. Polymeris, On the deconvolution of promptly measured luminescence signals in feldspars. J. Lumin. **239**, 118334 (2021)

## 第7章
ITL信号：数据分析

## 7.1 引言

如前几章所述，将ITL实验与样品其他类型发光信号的研究相结合，对于理解剂量测定材料中的发光机制至关重要。通常，重要的是要记住，在分析无峰形的ITL信号时，事先并不知道应采用哪种模型。

在本章中，我们将应用前一章讨论的模型和方程，来分析同一组实验ITL数据，以展示和比较不同方法得出的结果。

如前两章所述，ITL信号因其无峰形且比峰形TL信号更难进行数学表征而带来特殊挑战。这对于同样无峰形的CW-OSL和CW-IRSL信号也是如此。这使得ITL实验的解释相当具有挑战性，第7.2节对这些挑战进行了总体讨论。

第7.3节包含一个使用FOK-ITL方程（即使用衰减指数之和）对Durango磷灰石进行ITL CCDA分析的示例。第7.4–7.6节将更通用的KV-ITL、MOK-ITL和GOK-ITL离域跃迁方程应用于Durango磷灰石的同一组实验数据，以进行比较。

第7.7节展示了如何使用KP-ITL方程分析实验ITL数据，该方程适用于遵循局域跃迁EST模型的信号（Kitis and Pagonis [1]）。

最后，第7.8节介绍了将ITL信号以类TL方式呈现的方法，该方法将无峰形的ITL信号转换为峰形信号。

图7.1概述了本章讨论的分析方程。

下表7.1总结了用于ITL信号CCDA分析的分析方程。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_214_0.png)

图7.1 本章讨论的用于ITL信号CCDA分析的分析方程概述。前四项指TL的*离域*模型（FOK、KV、MOK、GOK），第五项指KP-ITL方程，对应于*局域*EST模型。最后一项是将ITL信号表示为峰形信号的替代方法。分析方程总结在表7.1中。

表7.1 本章开发的用于ITL信号CCDA分析的分析方程表。前四项指TL的*离域*模型（FOK、KV、MOK、GOK），最后一项指*局域*EST模型。

| 模型 | 分析TL方程 | 拟合参数 |
| :--- | :--- | :--- |
| FOK | **FOK-ITL** 方程 (7.1) | $\lambda$, $A$ (或 $\tau = 1/\lambda$) |
| GOT | **KV-ITL** 方程 (7.3) | $c$, $s'$, $A$ |
| MOK | **MOK-ITL** 方程 (7.5) | $\alpha$, $s'$, $A$ |
| GOK | **GOK-ITL** 方程 (7.6) | $b$, $s'$, $A$ |
| EST | **KP-ITL** 方程 (7.7) | $\rho'$, $s'$, $A$ |

## 7.2 等温发光信号分析的一般考虑

如上一章所述，ITL信号因其无峰形且比峰形TL信号更难进行数学表征而带来特殊挑战。这对于同样无峰形的CW-OSL和CW-IRSL信号也是如此。这使得ITL实验的解释相当棘手，必须注意不要仅通过一种方法分析这些信号就得出结论。最好尝试基于不同模型的几种不同分析方法，以便结论可以基于多条信息（Chen and Pagonis [2]）。

一些需要记住的重要事项：

-   发光信号的最小二乘分析存在几个可能的陷阱，与在这些过程中可能达到局部最小值而非全局最小值的可能性有关。
-   对一组实验数据的非常好拟合并不能保证所使用的模型是正确的。
-   不能假设离域或局域模型适用于所研究的剂量测定材料，两种可能性都应加以探索。

拟合此类数据的一个重要方面是使用*定量标准*来判断是否达到了满意的拟合。三个通用标准是：
1.  模型应使用*尽可能少的拟合分量*来拟合数据。
2.  应使用FOM（拟合优度）、约化$\chi^2$或其他类似的定量标准。在本章的示例中，我们将使用FOM作为定量标准。
3.  如果当拟合分量数量增加时，FOM值的变化小于1%，则可能已达到最优参数数量。

基于这些考虑，在接下来的几节中，我们通过使用不同的模型假设，将不同的分析方法应用于*相同的*实验ITL数据，提供了大量示例。我们还使用*离域和局域*发光模型分析了一组实验ITL数据。

实验ITL数据是使用研究充分的剂量测定材料Durango磷灰石获得的。

## 7.3 使用FOK-ITL方程分析ITL信号

我们首先使用分析无峰形衰减发光信号最流行的方法，即用指数衰减曲线的线性组合（即FOK-ITL方程）来拟合数据：

> **用于ITL信号CCDA的FOK-ITL方程**

$I(t) = A \exp(-\lambda t) = A \exp(-t/\tau)$ (7.1)

其中$A$是信号的振幅，$\tau = 1/\lambda$ (s) 是ITL分量的特征衰减时间。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_216_0.png)

图7.2 在恒定温度220 °C下测量的Durango磷灰石的ITL衰减曲线。黑色实线是用三条指数衰减曲线拟合的最佳结果。更多细节请参见Sfampa等人 [3]。

Sfampa等人 [3] 对Durango磷灰石进行了详细的等温分析，该材料已知在辐照后表现出强烈的异常衰减。图7.2和代码7.1展示了使用$N = 3$条指数衰减曲线之和（例如参见Polymeris等人 [4]、Kitis等人 [5]及其参考文献）拟合Durango磷灰石在220 °C下的等温衰减曲线的结果。

当图7.2中的数据用三条指数之和（共6个拟合参数）拟合时，FOM=1.6%。进一步增加拟合分量的数量并未显著改变FOM值，因此决定该数据的最优模型是三条指数之和（共6个拟合参数$A_1$, $A_2$, $A_3$和$\tau_1$, $\tau_2$, $\tau_3$）。

在代码7.1中，该数据文件的前三个数据点（$t = 0 - 3$ s）被舍弃，因为ITL信号在数据的初始部分缓慢增加。这种信号的初始增加很可能是由于样品达到220 °C热平衡所需的时间延迟。数据也通过将ITL信号除以信号强度的最大值进行了归一化。拟合到数据的方程是一阶动力学指数衰减曲线的线性组合：

$$I(t) = A_1 \exp (-t/\tau_1) + A_2 \exp (-t/\tau_2) + A_3 \exp (-t/\tau_3) \quad (7.2)$$

其中$\tau$是特征衰减时间。最佳拟合振幅为$A = 0.572$, $0.412$, $0.141$，相应的衰减时间为$\tau_1 = (22.4 \pm 0.3)$ s, $\tau_2 = (92.5 \pm 1.4)$ s和$\tau_3 = (642.0 \pm 7.9)$ s。代码7.1还评估了三个指数分量各自的曲线下面积，以及对实验衰减曲线下总面积的百分比贡献。这些面积百分比分别为总面积的11%、31%、58%。

函数oneexpon(x_data, N, tau)评估单个衰减指数，函数total_ITL(t, *inis)评估所有分量的总和。拟合参数的起始值通常包含在参数inis中。FOM = 1.6%表明拟合满意。

在此示例中，数据使用总共6个参数（$N_1, N_2, N_3$和$\tau_1, \tau_2, \tau_3$）成功拟合。另请注意，我们不需要为拟合参数指定边界。在下一节中，当我们使用KV-ITL方程时，需要为拟合参数指定适当的边界，以便对同一组数据（图7.2）达到满意的拟合。

### 代码7.1 Durango磷灰石的三指数等温分析

```python
# Durango磷灰石的等温分析
# 使用3条指数之和对220度C ITL数据进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('DurangoITL220.txt')
x_data,y_data = data[:, 0][3:1000], data[:, 1][3:1000]
y_data=y_data/max(y_data)
def oneexpon(x_data,N,tau):
    u=np.abs(N)*(np.exp(-x_data/np.abs(tau)))
    return u
def total_ITL(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    Ns, taus =    inis[0:nPks], inis[nPks:2*nPks]
    for i in range(nPks):
        u=u+oneexpon(t,Ns[i],taus[i])
    return u
t = np.linspace(0, len(x_data), len(x_data))
nPks=3
N=[1,.5,.1]
tau=[10,100,1000]
inis=N+tau
params, cov = optimize.curve_fit(total_ITL,\nx_data,y_data,p0=inis,maxfev=10000)
plt.scatter(x_data, y_data,c='r',label='Durango ITL signal')
plt.plot(x_data, total_ITL(x_data,
*params),c='black',label='Sum of exponentials',linewidth=1)
sums=[0]*nPks
for i in range(0,nPks):
    ITLi=oneexpon(t, params[i],params[nPks+i])
```

sums[i]=np.sum(ITLi)
plt.plot(t,ITLi)
pc1=round(100*sums[0]/(sums[0]+sums[1]+sums[2]),1)
pc2=round(100*sums[1]/(sums[0]+sums[1]+sums[2]),1)
pc3=round(100*sums[2]/(sums[0]+sums[1]+sums[2]),1)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('ITL [a.u.]')
plt.xlabel(r'Stimulation time [s]')
res=total_ITL(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
Ns=[round(x,3) for x in params[0:nPks]]
taus=[round(x,1) for x in params[nPks:2*nPks]]
dN=[round(np.sqrt(cov[x][x]),3) for x in range(3)]
dtaus=[round(np.sqrt(cov[x][x]),1) for x in range(3,6)]
myTable = PrettyTable([ "曲线","N (a.u.)","dN (a.u.)",\
'tau (s)',"dtau (s)","%"])
myTable.add_row(["1",Ns[0],dN[0],taus[0],dtaus[0],pc1])
myTable.add_row(["2",Ns[1],dN[1],taus[1],dtaus[1],pc2])
myTable.add_row(["3",Ns[2],dN[2],taus[2],dtaus[2],pc3])
print('FOM=',round(FOM,2),' %')
print(myTable)
plt.show()

```
FOM= 1.6  %
+----------+-----------+-----------+-----------+-----------+-------+
| 曲线 | N (a.u.) | dN (a.u.) | tau (s) | dtau (s) | % |
+----------+-----------+-----------+-----------+-----------+-------+
| 1 | 0.572 | 0.006 | 22.4 | 0.3 | 10.7 |
| 2 | 0.412 | 0.005 | 92.5 | 1.4 | 31.2 |
| 3 | 0.141 | 0.002 | 642.0 | 7.9 | 58.1 |
+----------+-----------+-----------+-----------+-----------+-------+
```

## 7.4 使用 KV-ITL 方程分析 ITL 信号

接下来，我们使用以下更通用的 KV-ITL 方程来分析与上一节相同的实验数据，该方程基于非局域化 GOT 模型（Kitis 和 Vlachos [6]）：

### 用于 ITL 信号 CCDA 分析的 KV-ITL 方程

$$I(t) = \frac{A}{W[e^z] + W[e^z]^2}$$ (7.3)

$$z = \frac{1}{c} - \ln(c) + s' t$$ (7.4)

该方程中的三个拟合参数是无量纲常数 $c > 0$、振幅 $A$ (a.u.) 和 ITL 过程的有效频率因子 $s'$ ($s^{-1}$)。频率因子 $s'$ 的倒数可以视为 ITL 过程的特征衰减时间，即 $\tau = 1/s'$ (s)。

代码 7.2 和图 7.3 展示了根据方程 (7.3) 加上一个常数背景 $bgd$ 对 ITL 数据进行拟合的结果。总共有 4 个拟合参数：$A$、$c$、$s'$、$bgd$。代码中使用了两个函数：函数 $KVITL(t, A, c, sprime)$ 使用方程 (7.3) 计算单个 ITL 分量，而函数 $total\_ITL(t, *inis)$ 计算 ITL 分量之和加上常数背景。FOM 为 8.0%。

当使用 KV-ITL 作为拟合函数时，约束拟合参数的值非常重要，这样最小二乘拟合才能产生物理上合理的值。在此示例中，我们将 $A$ 的值约束在区间 (0.01, 200) 内，常数 $c$ 约束在较宽的区间 ($10^{-3}, 10^4$) 内，频率因子 $s'$ 约束在区间 ($10^{-5}, 0.1$) ($s^{-1}$) 内。常数背景约束在区间 (0, 0.15) 内。算法中拟合参数的初始值为 $A = 1$、$c = 1$、$bgd = 0.1$ 和 $s' = 0.01$ ($s^{-1}$)，它们包含在变量 $inis$ 中。

最佳拟合参数为：振幅 $A = 73 \pm 63$，无量纲常数 $c = 0.12 \pm 0.06$，有效频率因子 $s' = 0.10 \pm 0.04$ $s^{-1}$，常数背景 $bgd = 0.039$。

必须注意的是，这里的拟合过程涉及 4 个拟合参数，FOM = 8.0%，而上一节中的三指数拟合总共需要 6 个拟合参数才能达到更好的拟合质量，FOM = 1.6%。

还必须注意的是，在此示例中，最佳拟合参数值的不确定性很大，与参数本身的值处于同一量级。这些大的不确定性表明拟合参数可能高度相关，并且应该考虑使用替代方法来拟合数据，例如探索不同的分量数量或完全不同的模型。如此大的不确定性也可能表明模型是过确定的，即使用了过多的参数来拟合数据。另一种可能性是算法未达到全局最小值，而是“卡在”局部最小值中。

此示例展示了评估和报告最佳拟合参数值不确定性的重要性。

## 代码 7.2 使用 KV-ITL 方程对 ITL 进行解卷积

```python
# 使用 KV-ITL 方程对 Durango 220度 ITL 数据进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
from scipy.special import wrightomega
import warnings
data = np.loadtxt('DurangoITL220.txt')
x_data,y_data = data[:, 0][3:1000], data[:, 1][3:1000]
y_data=y_data/max(y_data)
plt.plot(x_data,y_data)
def KVITL(t, A,c,sprime):
    zITL=(1/c)-np.log(c)+sprime*t
    lam=wrightomega(zITL)
    ITL=A/(lam+lam**2)
    return ITL
def total_ITL(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, cs ,sprimes= inis[0:nPks], inis[nPks:2*nPks],\
    inis[2*nPks:3*nPks]
    bgd=inis[-1]
    for i in range(nPks):
        u=u+KVITL(t,As[i],cs[i],sprimes[i])
    u=u+bgd
    return u
t = np.linspace(1, 1000, 1000)
nPks=1
A=[max(y_data)]*nPks
lowA, highA=[0.01*x for x in A], [200 for x in A]
c=[1]*nPks
lowc, highc= [0.001*x for x in c], [1e4*x for x in c]
sprime=[.01]*nPks
lowsprime, highsprime= [0.001*x for x in sprime],\
[10*x for x in sprime]
bgd, lowbgd, highbgd=[.1,0,.15]
inis=A+c+sprime+[bgd]
lowbnds=lowA+lowc+lowsprime+[lowbgd]
highbnds=highA+highc+highsprime+[highbgd]
params, cov = optimize.curve_fit(total_ITL,\
x_data,y_data,p0=inis,bounds=(lowbnds,highbnds),maxfev=10000)
plt.scatter(x_data, y_data,c='r',label='Durango ITL signal')
plt.plot(x_data, total_ITL(x_data,
*params),c='black',label='KV-ITL',linewidth=1)
sums=[0]*nPks
for i in range(0,nPks):
    ITLi=KVITL(t, params[i],params[nPks+i], params[2*nPks+i])
    sums[i]=np.sum(ITLi)
    plt.plot(t,ITLi)
bgdarea=max(t)*params[-1]
plt.plot(t,[params[-1]]*len(t))
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('ITL-OSL [a.u.]')
plt.xlabel(r'Stimulation time [s]')
res=total_ITL(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
print('FOM=',round(FOM,1),' %')
As=[round(x,1) for x in params[0:nPks]]
cs=[round(x,2) for x in params[nPks:2*nPks]]
sprimes=[round(x,3) for x in params[2*nPks:3*nPks]]
dAs=[round(np.sqrt(cov[x][x]),1) for x in range(nPks)]
dcs=[round(np.sqrt(cov[x][x]),2) for x in range(nPks,2*nPks)]
dsprimes=[round(np.sqrt(cov[x][x]),3) for x in range(2*nPks,3*nPks)]
bgd=round(params[-1],3)
myTable = PrettyTable([ "A (a.u.)","dA",\
'c','dc',"s' (s^-1)","ds'",'bgd'])
myTable.add_row([As[0],dAs[0],cs[0],dcs[0],\
sprimes[0],dsprimes[0],bgd])
print(myTable)
plt.show()
```

```
FOM= 8.0  %
+----------+------+-------+-------+-----------+-------+-------+
| A (a.u.) |  dA  |   c   |   dc  | s' (s^-1) |  ds'  |  bgd  |
+----------+------+-------+-------+-----------+-------+-------+
|   73.3   | 63.0 |  0.12 |  0.06 |     0.1   |  0.04 | 0.039 |
+----------+------+-------+-------+-----------+-------+-------+
```

## 7.5 使用 MOK-ITL 方程分析 ITL 信号

接下来，我们使用以下混合级动力学 *MOK-ITL 方程* 来分析来自 Durango 磷灰石的相同实验数据，我们在上一章中已经见过该方程：

![](img/6c9bb36e5edd70ac8a86661c479d11aa_222_0.png)

**图 7.3 a** Durango 磷灰石在恒定温度 220 °C 下的 ITL 衰减曲线。黑色实线是使用方程 (7.3) 进行 KV-ITL 分量加上常数背景的最佳拟合。更详细的分析请参见 Sfampa 等人 [3]。

> **用于 ITL 信号 CCDA 分析的 MOK-ITL 方程**

$$I(t) = \frac{A \exp\{s' t\}}{[\exp\{s' t\} - \alpha]^2}$$

(7.5)

该方程中的三个拟合参数是无量纲 MOK 常数 $1 \le \alpha \le 0$、振幅 $A$ (a.u.) 和 ITL 过程的有效频率因子 $s'$ ($s^{-1}$)。频率因子 $s'$ 的倒数同样可以视为 ITL 过程的特征时间，即 $\tau = 1/s'$ (s)。

代码 7.3 展示了将 ITL 数据拟合到方程 (7.5) 加上常数背景 $bgd$ 的结果。总共有 4 个拟合参数：$A$、$\alpha$、$s'$、$bgd$。代码中使用了两个函数：函数 `MOKITL()` 计算单个分量，而函数 `total_ITL()` 计算 MOK-ITL 分量加上背景的总和。FOM 为 8.2%，图形输出未在此处显示，因为它与图 7.3 相同。

同样，约束拟合参数的值非常重要，否则最小二乘拟合可能产生物理上不合理的值。在此示例中，我们将 $A$ 的值约束在区间 $(0.1, 10^4)$ 内，常数 $\alpha$ 约束在较宽的区间 $(10^{-3}, 1)$ 内，频率因子 $s'$ 约束在区间 $(10^{-4}, 10^4)$ ($s^{-1}$) 内。常数背景约束在区间 $(0, 0.3)$ 内。拟合参数的初始值为算法中的拟合参数为 $A = 100$、$\alpha = 0.1$、$bgd = 0.01$ 和 $s' = 0.01$ ($s^{-1}$)，它们包含在变量 $inis$ 中。

最佳拟合参数为：比例因子 $A = 0.10 \pm 0.02$，无量纲 MOK 常数 $\alpha = 0.68 \pm 0.03$，有效频率因子 $s' = 0.0040 \pm 0.0005 s^{-1}$。在此示例中，我们发现拟合参数具有相当大的不确定性，这与上一节中 KV-ITL 方程给出的更大不确定性形成对比。

$\alpha = 0.68 \pm 0.03$ 的值表明 ITL 数据偏离一级动力学（我们预期 $\alpha = 0$）。

## 代码 7.3 使用 MOK-ITL 方程对 ITL 进行解卷积

```python
# 使用 MOK-ITL 方程对 Durango 220度 ITL 数据进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('DurangoITL220.txt')
x_data,y_data = data[:, 0][3:1000], data[:, 1][3:1000]
y_data=y_data/max(y_data)
# 此代码中的 b 代表 MOK 参数 alpha
def MOKITL(t, A, b, sprime):
    F=np.exp(sprime*t)
    ITL=A*F/((F-b)**2)
    return ITL
def total_MOKITL(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, bs ,sprimes=inis[0:nPks], inis[nPks:2*nPks], inis[2*nPks:3*nPks]
    bgd=inis[-1]
    for i in range(nPks):
        u=u+MOKITL(t,As[i],bs[i],sprimes[i])
    ubgd=bgd
    u=u+ubgd
    return u
t = np.linspace(0, 1000, 1000)
nPks=1
A=[100]*nPks
lowA, highA=[0.1 for x in A], [1e4 for x in A]
b=[0.1]*nPks
lowb, highb= [0.001 for x in b], [1 for x in b]
sprime=[.01]*nPks
lowsprime, highsprime= [1e-4 for x in sprime], [1e4 for x in sprime]
bgd=.01
lowbgd,highbgd=0,.3
inis=A+b+sprime+[bgd]
lowbnds=lowA+lowb+lowsprime+[lowbgd]
highbnds=highA+highb+highsprime+[highbgd]
params, cov = optimize.curve_fit(total_MOKITL, x_data,y_data,p0=inis,bounds=(lowbnds,highbnds),maxfev=10000)
res=total_MOKITL(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
print('FOM=',round(FOM,1),' %')
As=[round(x,3) for x in params[0:nPks]]
alpha=[round(x,2) for x in params[nPks:2*nPks]]
sprimes=[round(x,4) for x in params[2*nPks:3*nPks]]
dAs=[round(np.sqrt(cov[x][x]),3) for x in range(nPks)]
dalpha=[round(np.sqrt(cov[x][x]),2) for x in range(nPks,2*nPks)]
dsprimes=[round(np.sqrt(cov[x][x]),4) for x in range(2*nPks,3*nPks)]
bgd=round(params[-1],2)
myTable = PrettyTable(["A (a.u.)","dA", 'alpha','dalpha','s\' (s^-1)','ds\' (s^-1)'])
myTable.add_row([As[0],dAs[0],alpha[0],dalpha[0], sprimes[0],dsprimes[0]])
print(myTable)
```

```
FOM= 8.2  %
+----------+------+-------+--------+-----------+-----------+
| A (a.u.) |  dA  | alpha | dalpha | s' (s^-1) | ds' (s^-1) |
+----------+------+-------+--------+-----------+-----------+
|    0.1   | 0.02 |  0.68 |  0.03  |   0.004   |  0.0005   |
+----------+------+-------+--------+-----------+-----------+
```

## 7.6 使用 GOK-ITL 方程分析 ITL 信号

接下来，我们使用经验性的广义动力学 GOK-ITL 方程来分析来自 Durango 磷灰石的相同实验数据，该方程我们在上一章中已经见过：

> **用于 ITL 信号 CCDA 分析的 GOK-ITL 方程**

$$I(t) = A \left[ 1 + (b - 1) s' t \right]^{-b/(b-1)}$$

(7.6)

该方程中的三个拟合参数是：无量纲 GOK 常数 $1 \leq b \leq 2$，振幅 $A$ (a.u.)，以及 ITL 过程的有效频率因子 $s'$ (s$^{-1}$)。频率因子 $s'$ 的倒数可以再次被视为 ITL 过程的特征时间，即 $\tau = 1/s'$ (s)。

代码 7.4 展示了根据公式 (7.6) 拟合 ITL 数据的结果，外加一个常数背景 $bgd$。该代码与上一节中的 MOK-ITL 代码类似。同样重要的是要约束拟合参数的值。在此示例中，我们将 $A$ 的值约束在区间 (0.01, 1) 内，GOK 常数 $b$ 约束在区间 (1, 2) 内，频率因子 $s'$ 约束在区间 ($10^{-4}$, $10^4$) (s$^{-1}$) 内。常数背景约束在区间 (0, 0.3) 内。算法中拟合参数的初始值为 $A = 1.0$、$b = 1.5$、$bgd = 0.01$ 和 $s' = 10$ (s$^{-1}$)，它们包含在变量 $inis$ 中。

此分析获得的 ITL 分量振幅的最佳拟合值为 $A = 0.998 \pm 0.006$，无量纲 GOK 常数 $b = 2.0 \pm 0.1$，有效频率因子 $s' = 0.0108 \pm 0.0002$，FOM = 7.5%。值得注意的是，$b$ 的值与允许值的上边界相同，这表明算法可能产生的是局部最小值，而非全局最小值。$b = 2.0 \pm 0.1$ 的值再次表明偏离一级动力学，这与上一节使用 MOK-ITL 方程获得的 $\alpha = 0.68 \pm 0.03$ 的值一致。

## 代码 7.4 使用 GOK-ITL 方程对 ITL 进行解卷积

```python
# 使用 GOK-ITL 方程对 Durango 220度 ITL 数据进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('DurangoITL220.txt')
x_data,y_data = data[:, 0][3:1000], data[:, 1][3:1000]
y_data=y_data/max(y_data)
def GOKITL(t, A, b, sprime):
    ITL=A*(1+(b-1)*sprime*t)**(-b/(b-1))
    return ITL
def total_GOKITL(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, bs ,sprimes=inis[0:nPks], inis[nPks:2*nPks], inis[2*nPks:3*nPks]
    bgd=inis[-1]
    for i in range(nPks):
        u=u+GOKITL(t,As[i],bs[i],sprimes[i])
    ubgd=bgd
    u=u+ubgd
    return u
t = np.linspace(0, 1000, 1000)
nPks=1
A=[max(y_data)]*nPks
lowA, highA=[0.01*x for x in A], [1 for x in A]
b=[1.5]*nPks
lowb, highb= [1.001 for x in b], [2 for x in b]
sprime=[10]*nPks
lowsprime, highsprime= [1e-4 for x in sprime], [1e4 for x in sprime]
bgd=.01
lowbgd,highbgd=0,.3
inis=A+b+sprime+[bgd]
lowbnds=lowA+lowb+lowsprime+[lowbgd]
highbnds=highA+highb+highsprime+[highbgd]
params, cov = optimize.curve_fit(total_GOKITL, x_data,y_data,p0=inis,bounds=(lowbnds,highbnds),maxfev=10000)
res=total_GOKITL(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
As=[round(x,3) for x in params[0:nPks]]
bs=[round(x,1) for x in params[nPks:2*nPks]]
sprimes=[round(x,4) for x in params[2*nPks:3*nPks]]
dAs=[round(np.sqrt(cov[x][x]),3) for x in range(nPks)]
dbs=[round(np.sqrt(cov[x][x]),1) for x in range(nPks,2*nPks)]
dsprimes=[round(np.sqrt(cov[x][x]),4) for x in range(2*nPks,3*nPks)]
bgd=round(params[-1],3)
print('FOM=',round(FOM,1),' %')
myTable = PrettyTable(['A (a.u.)','dA', 'b','db','s\' (s^-1)','ds\' (s^-1)'])
myTable.add_row([As[0],dAs[0],bs[0],dbs[0], sprimes[0],dsprimes[0]])
print(myTable)
```

```
FOM= 7.5 %
+-------------+-------+-----+-----+----------------+----------------+
| A (a.u.)    |  dA   |  b  |  db | s' (s^-1)      | ds' (s^-1)     |
+-------------+-------+-----+-----+----------------+----------------+
|    0.998    | 0.006 | 2.0 | 0.1 |     0.0108     |     0.0002     |
+-------------+-------+-----+-----+----------------+----------------+
```

## 7.7 使用 KP-ITL 方程分析 ITL 信号

在前 4 节中，我们看到了如何使用 4 种不同的方法（FOK-TL、KV-ITL、MOK-ITL 和 GOK-ITL 方程）分析来自 Durango 磷灰石的 ITL 信号。这四个模型基于涉及导带/价带的*离域*过程的假设。

然而，正如 Sfampa 等人 [3] 中详细讨论的那样，当试图描述在该材料的等温实验中较高温度下测量的实验 ITL 数据的行为时，基于这四个模型的分析会失败。具体来说，这些作者发现 Durango 磷灰石中两个分量的寿命在 220 – 250 °C 的等温加热范围内实际上是恒定的，并且与温度无关。他们得出结论，基于离域跃迁的模型不适用于这种材料，并建议该材料的发光信号应解释为源于局域跃迁。这一建议得到了额外实验的支持，这些实验表明该材料在室温下表现出强烈的反常衰减现象。

上述 Durango ITL 数据的示例表明，仅用一个模型拟合这些无定形 ITL 信号并得出结论是危险的。

我们现在继续使用以下*KP-ITL 方程*来分析*相同的* Durango ITL 数据，该方程基于*局域 EST 模型*：

> **用于 ITL 信号 CCDA 分析的 KP-ITL 方程**

$$I(t) = \frac{A F(t)^2 e^{-\rho' (F(t))^3}}{1 + s' t}$$ (7.7)

$$F(t) = \ln[1 + s' t]$$ (7.8)

这里的拟合参数是比例因子 $A$、无量纲常数 $\rho'$ 和有效频率因子 $s'$，代码 7.5 的最小二乘拟合结果如图 7.4 所示。此分析获得的最佳拟合值为：有效频率因子 $s' = 1.260 \pm 0.004 \text{ s}^{-1}$，$\rho' = 0.00235 \pm 0.00001$，FOM = 1.4%。

结论是，KP-ITL 方程可以用最少的三个拟合参数来分析 Durango 磷灰石 ITL 信号。

请注意以下实际细节：解析的 KP-ITL 方程 (7.7) 在时间 $t = 0$ 时给出强度的非物理数学值零，即 $I(0) = 0$。因此，包含实验数据的文件必须从某个值 $t>0$（例如在时间 $t = 1$ s）开始，而*不是*从时间 $t = 0$ 开始。这是拟合过程正常工作的必要条件。还应注意，出于相同的数学原因，当频率因子 $s'$ 值非常低时，KP-ITL 方程 (7.7) 会给出非单调行为。然而，当使用 KP-ITL 进行 ITL 信号的 CCDA 时，这通常不是问题。

## 代码 7.5 使用 KP-ITL 方程对 ITL 进行反卷积

```python
# 使用 KP-ITL 方程对 Durango 220°C ITL 数据进行反卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('DurangoITL220.txt')
x_data,y_data = data[:, 0][3:1000], data[:, 1][3:1000]
y_data=y_data/max(y_data)
plt.subplot(2,1, 1)
def test_func(x, imax_fit,rho_fit, A_fit):
    return imax_fit*np.exp (-rho_fit*(np.log(1 + A_fit*x))\n    ** 3.0)*(np.log(1+A_fit*x)**2.0)/(1+x*A_fit)
params, cov = optimize.curve_fit(test_func,\nx_data, y_data)
drho= round(np.sqrt(cov[1][1]),5)
dA = round(np.sqrt(cov[2][2]),3)
plt.plot(np.log(x_data), y_data,'+',c='r', label='Experiment')
plt.plot(np.log(x_data), test_func(x_data, *params[0:4]),
label='KP-ITL equation')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('ITL signal [a.u.]')
plt.xlabel('ln(time)')
plt.text(1.,.5,'Durango ITL signal')
plt.subplot(2,1, 2)
plt.plot(np.log(x_data),test_func(x_data, *params[0:4])-\ny_data,"o",label='Residuals')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Residuals')
plt.xlabel('ln(time)')
plt.ylim(-.1,.1)
plt.tight_layout()
imax,rho, A=int(params[0]),round(params[1],5),\nround(params[2],2)
res=test_func(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable=PrettyTable(["imax", "rho", "d(rho)",\n"sprime(s^-1)","dsprime","FOM"])
myTable.add_row([imax,rho,drho, A, dA,FOM])
print(myTable)
plt.show()
```

| imax | rho | d(rho) | sprime(s^-1) | dsprime | FOM |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0.00235 | 1e-05 | 1.26 | 0.004 | 1.4 |

## 7.8 ITL 和 CW-OSL 信号的类热释光呈现

正如 Randall 和 Wilkins [7] 指出，后来 Visocekas 等人 [8] 进一步阐述的那样，无特征的 ITL 或磷光衰减曲线 $I(t)$ 可以通过绘制乘积 $t I(t)$ 随 $\ln(t)$ 变化的函数，转换成峰形曲线。

对于一级动力学情况，在温度 $T_{ISO}$ 下的等温衰减函数是简单的指数 FOK-ITL 函数：

$$I(t) = n_0 \lambda \exp[-\lambda t]$$

其中 ITL 衰减速率 $\lambda = s \exp[-E / (kT_{ISO})]$。因此我们可以写成：

$$t I(t) = \lambda n_0 t \exp[-\lambda t] \quad (7.10)$$

如果我们令 $t = e^x$，则 $x = \ln(t)$，上述方程 (7.10) 变为：

> **从 ITL 信号到峰形信号的转换**

$$t I(t) = \lambda n_0 e^x \exp(-\lambda e^x) \quad (7.11)$$

$$x = \ln(t) \quad (7.12)$$

这个方程的数学形式类似于 Randall-Wilkins 方程（用于热释光的一级动力学），并被称为*磷光的类热释光呈现*（Chen 和 Pagonis [2]）。通过在 y 轴上绘制 $t I(t)$，在 x 轴上绘制 $\ln(t)$，可以得到一条峰形曲线，而不是原始无形状的 ITL 衰减曲线。

**图 7.5** a 在三个不同温度下测量的样品 Li$_4$BO$_7$:Cu,In (LBO) 的 ITL 衰减曲线。b (a) 中的无特征数据被转换为峰形信号。更多细节见 Kitis 等人 [10]。

Chen 和 Kristianpoller [9] 表明，磷光的类热释光呈现可以很容易地推广到一般级动力学情况。图 7.5 和代码 7.6 展示了这种将 ITL 信号转换为峰形信号的方法在剂量测定材料 Li$_4$ BO$_7$:Cu,In (LBO) 中的应用。在本实验中，ITL 信号是通过将一个辐照过的等分试样在温度 $T_{ISO} = 145, 170, 195$ °C 下加热 500 秒来测量的，如图 7.5 所示（Kitis 等人 [10]）。相应的转换后的峰形信号如图 7.5b 所示。

## 代码 7.6 LBO 样品 ITL 信号的峰形转换

```python
# LBO 样品 ITL 信号的峰形转换
import numpy as np
import matplotlib.pyplot as plt
from scipy import optimize
from prettytable import PrettyTable
fils=['LBOITL1.txt','LBOITL3.txt','LBOITL6.txt',
'LBOITL7.txt','LBOITL8.txt']
plt.subplot(1,2,1)
marks=['+','o','^','.','x']
labls=[r'95$^o$C',r'120$^o$C',r'145$^o$C',r'170$^o$C',\nr'195$^o$C']
for j in range(2,5):
    data = np.loadtxt(fils[j],delimiter=',')
    x_data,y_data =1+np.array(data[:,0]), np.array(data[:,1])
    plt.plot(x_data,y_data,marks[j]+'-',label=labls[j])
    plt.xlabel('Stimulation time t [s]')
    plt.ylabel(r'ITL signal  [a.u.]')
plt.title('(a)')
plt.text(300,.7,'ITL signal')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.subplot(1,2,2)
for j in range(2,5):
    data = np.loadtxt(fils[j],delimiter=',')
    x_data, y_data = 1+np.array(data[:, 0]), np.array(data[:, 1])
    Lt=np.array(x_data)*np.array(y_data)
    plt.plot(np.log(x_data),Lt,marks[j],label=labls[j])
    plt.xlabel('lnt')
    plt.ylabel(r't . I(t)')
plt.ylim(0,60)
plt.title('(b)')
plt.text(2.2,42,'t.I(t) vs lnt')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

重要的是，该方法也可以应用于其他无特征信号，如 CW-OSL 或 CW-IRSL 信号，这些信号在 FOK 模型中也由简单指数描述。

本节中的峰形转换方法对于快速检验 ITL 信号中是否存在多个组分非常有用。

图 7.6 和代码 7.7 展示了将长石样品 KST4 的 CW-IRSL 信号转换为峰形信号的示例。在本实验中，CW-IRSL 信号是在一个辐照过的等分试样暴露于蓝色 LED（470 nm）下三个不同时间（0、100、1000 秒）后测量的（Sfampa 等人 [3]）。

## 代码 7.7 长石 CW-IRSL 信号的峰形转换

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import optimize
from prettytable import PrettyTable
fils=['OSL0s.txt','OSL100s.txt','OSL1000s.txt']
plt.subplot(1,2,1)
marks=['+','o','^']
labls=['0 s','100 s','1000 s']
for j in range(0,3):
    data = np.loadtxt(fils[j])
    x_data, y_data = 1+np.array(data[:, 0]), \n    np.array(data[:, 1])
    plt.plot(x_data,y_data,marks[j]+'-',label=labls[j])
plt.xlabel('Stimulation time t [s]')
plt.ylabel(r'I(t) CW-IRSL intensity  [cts/s]')
plt.title('(a)')
plt.text(500,2.5e6,'CW-IRSL signal')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.subplot(1,2,2)
for j in range(0,3):
    data = np.loadtxt(fils[j])
    x_data,y_data=1+np.array(data[:,0]),\n    np.array(data[:,1])
    Lt=np.array(x_data)*np.array(y_data)
    plt.plot(np.log(x_data),Lt,marks[j],label=labls[j])
plt.ylim(0,1.7e7)
plt.xlabel('lnt')
plt.ylabel(r't . I(t)')
plt.title('(b)')
plt.text(4,.45e7,'t.I(t) vs lnt')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

图 7.6 a 长石 KST4 的 CW-IRSL 衰减曲线，在辐照过的等分试样暴露于蓝色 LED 下 0、100、1000 秒后测量。b (a) 中的无特征数据被转换为峰形信号。更多细节见 Sfampa 等人 [3]。

## 参考文献

- 1. G. Kitis, V. Pagonis, Analytical solutions for stimulated luminescence emission from tunneling recombination in random distributions of defects. J. Lumin. **137**, 109–115 (2013)
- 2. R. Chen, V. Pagonis, *Thermally and Optically Stimulated Luminescence: A Simulation Approach* (Wiley, Chichester, 2011)
- 3. I.K. Sfampa, G.S. Polymeris, N. Tsirliganis, V. Pagonis, G. Kitis, Prompt isothermal decay of thermoluminescence in an apatite exhibiting strong anomalous fading. Nucl. Instrum. Methods Phys. Res., Sect. B **320**, 57–63 (2014)
- 4. G.S. Polymeris, N. Tsirliganis, Z. Loukou, G. Kitis, A comparative study of the anomalous fading effects of TL and OSL signals of Durango apatite. Phys. Status Solidi (a) **203**(3), 578–590 (2006)
- 5. G. Kitis, G.S. Polymeris, V. Pagonis, N.C. Tsirliganis, Anomalous fading of OSL signals originating from very deep traps in Durango apatite. Radiat. Meas. **49**, 73–81 (2013)
- 6. G. Kitis, N.D. Vlachos, General semi-analytical expressions for TL, OSL and other luminescence stimulation modes derived from the OTOR model using the Lambert W-function. Radiat. Meas. **48**, 47–54 (2013)
- 7. J.T. Randall, M.H.F. Wilkins, Phosphorescence and electron traps. I. The study of trap distributions. Proc. R. Soc. Lond. A: Math., Phys. Eng. Sci. **184**(999):366–389 (1945)
- 8. R. Visocekas, T. Ceva, C. Marti, F. Lefaucheux, M.C. Robert, Tunneling processes in afterglow of calcite. Phys. Status Solidi (a) **35**, 315–327 (1976)

9. R. Chen, N. Kristianpoller, 使用类热释光图示法研究磷光衰减。《辐射防护剂量学》**17**(1–4), 443–446, 12 (1986)

10. G. Kitis, G.S. Polymeris, I.K. Sfampa, M. Prokic, N. Meriç, V. Pagonis, 剂量计中Mg₄BO₇: Dy, Na和Li₄BO₇:Cu的热释光等温瞬态衰减。《辐射测量》**84**, 15–25 (2016)

## 第8章
来自离域跃迁的光释光：模型

![](img/6c9bb36e5edd70ac8a86661c479d11aa_235_0.png)

## 8.1 引言

本章我们将讨论研究人员如何分析实验性的连续波光释光信号（CW-OSL）和线性调制光释光信号（LM-OSL）。在大多数剂量学材料中，这些信号被认为源于涉及导带/价带的离域跃迁。

必须指出，在发光剂量学文献中，“光释光”一词几乎专门用于指代使用波长为470 nm的蓝色LED可见光获得的信号。从技术上讲，使用波长为850 nm的红外光测量的红外受激发光（IRSL）信号也属于光受激发光（OSL）信号。然而，文献中通常不将“光释光”一词用于这些红外受激信号，而是将其称为IRSL信号。

与ITL信号的情况类似，CW-OSL信号在大多数情况下是一条无特征的衰减曲线，必须使用计算机曲线解卷积分析（CCDA）将其分解为各个组成部分。第8.2节概述了光释光信号及相关模型。

在第8.3节，我们首先讨论CW-OSL发光过程的一级动力学，以及可用于CCDA的相应FOK-CW方程。接着，在第8.4节，我们总结并绘制了更通用的Kitis–Vlachos方程（KV-CW），该方程基于GOT模型（Kitis and Vlachos [6]）。

随后，第8.5节和第8.6节分别概述了混合级动力学方程MOK-CW和通用级动力学方程GOK-CW。在第8.7节，我们讨论了由Kitis和Pagonis [1]开发的KP-CW方程，该方程基于局域EST模型，通常更适用于分析CW-IRSL信号。

上述主题的阐述随后扩展到LM-OSL信号。第8.8–8.12节讨论了如何使用FOK-LM、KV-LM、MOK-LM、GOK-LM和KP-LM方程分析LM-OSL信号。最后，在第8.13节，我们展示了如何使用Bulur变换将无特征的CW-OSL信号转换为峰状的伪LM-OSL信号。

© 作者，经Springer Nature Switzerland AG 2022独家许可
V. Pagonis, *使用Python进行发光信号分析*,
https://doi.org/10.1007/978-3-030-96798-7_8

219

![](img/6c9bb36e5edd70ac8a86661c479d11aa_236_0.png)

图8.1 本章讨论的*离域*模型及其各自解析方程的概述，这些方程可用于CW-OSL和LM-OSL信号的CCDA。模型包括一级动力学（FOK）、通用单陷阱（GOT）、混合级动力学（MOK）和通用级动力学（GOK）。此表显示了原始方程及其转换后的等效形式（如有）。CW-OSL信号的解析方程总结在表8.1中，LM-OSL信号的解析方程总结在表8.2中。

图8.1展示了本章介绍的模型概述。CW-OSL信号的解析方程总结在表8.1中，LM-OSL信号的解析方程总结在表8.2中。

## 8.2 CW-OSL和LM-OSL信号及相关模型概述

当使用可见光激发样品时，涉及的是*光受激发光*（OSL）。在这些光释光实验中，通常使用波长为470 nm的蓝色LED。当激发光为可见光且光源光强恒定时，受激发光称为*连续波光受激发光*（CW-OSL），其光激发速率$p(t)$（$s^{-1}$）由下式给出：

$$p(t) = \sigma I$$ (8.1)

其中$\sigma$（$cm^2$）表示CW-OSL过程的光学截面，$I$（光子$cm^{-2}$ $s^{-1}$）表示光子通量。激发速率$p(t)$的单位是$s^{-1}$。在CW-OSL实验期间，光强保持恒定，大多数情况下导致一条单调衰减的曲线。图8.2a显示了一个在恒定光激发速率下测量的地质长石样品的CW-OSL曲线示例（Kitis et al. [2]）。

图8.2b显示了不同光照功率对石英样品（Polymeris [3]）CW-OSL信号的影响。蓝色LED的激发功率在最大功率的50–90%范围内变化，数据归一化到时间$t = 0$时的最大强度。图8.2b中CW-OSL信号的形状随蓝色LED的激发功率略有变化。

当使用光强随时间线性增加的光源进行光释光实验时，受激发光称为*线性调制光受激发光*（LM-OSL），其激发速率$p(t)$（$s^{-1}$）由下式给出：

![](img/6c9bb36e5edd70ac8a86661c479d11aa_238_0.png)

图8.3 剂量学材料CaF2:N的LM-OSL曲线示例（Kitis et al. [2]）。b 钾长石样品（KST4）的LM-OSL。更多细节参见Sfampa et al. [5]

$$p(t) = \frac{\sigma I}{P} t$$ (8.2)

其中$\sigma$、$I$的含义与公式(8.1)相同，$t$是经过的时间，$P(s)$是总光照时间。在LM-OSL实验期间，光强作为时间的函数被记录，同时激发随时间线性增加，从而获得峰状的LM-OSL曲线。

图8.3a显示了剂量学材料CaF2:N（Kitis et al. [2]）的LM-OSL信号示例。图8.3a中的LM-OSL信号显示出两个峰，因此CaF2:N的光释光机制至少涉及两个潜在组分。图8.3b显示了长石样品KST4（Sfampa et al. [5]）的另一个LM-OSL信号示例，它可能包含也可能不包含多个组分。

## 8.3 用于CW-OSL信号CCDA的FOK-CW方程

正如我们在第2章所见，遵循一级动力学的CW-OSL信号可以用FOK-CW方程描述：

$$I(t) = n_0 \lambda e^{-\lambda t}$$ (8.3)

为了进行解卷积，我们将此方程重写为：

> **用于CW-OSL信号CCDA的FOK-CW解析解**

$I(t) = A e^{-\lambda t}$ (8.4)

其中$\lambda = \sigma I = 1/\tau$（$s^{-1}$）是激发速率，$\tau$（s）是特征衰减时间。

在许多剂量学材料中，发现CW-OSL信号包含几个指数分量。例如，众所周知，石英中存在几个指数分量，根据其各自光学激发截面$\sigma$的大小，分别称为“慢”、“中”和“快”。因此，能够将这些复合CW-OSL信号分析为其组成分量非常重要。

从物理角度来看，一级动力学意味着在光释光过程中电子的再俘获可以忽略不计。每当再俘获现象重要时，我们可能会预期与FOK-CW方程存在偏差，我们应该尝试使用更通用的KV-CW方程，该方程包含再俘获比$R$。

在下一节中，我们将描述KV-CW方程的性质。

## 8.4 用于CW-OSL信号CCDA的KV-CW方程

正如我们在第2章所见，Kitis和Vlachos [6]基于离域GOT模型获得了以下解析KV-CW方程。*KV-CW方程*包含无量纲常数$c > 0$、再俘获比$R$（其中$0 < R < 1$）、俘获电子的初始浓度$n_0$和电子的总浓度$N$：

$$I(t) = \frac{N R}{(1 - R)^2} \frac{\lambda}{W[e^z] + W[e^z]^2}$$ (8.5)

$$z = \frac{1}{c} - \ln(c) + \frac{\lambda t}{1 - R}$$ (8.6)

$$c = \frac{n_0}{N} \frac{1 - R}{R}$$ (8.7)

值得注意的是，CW-OSL信号的KV-CW方程与我们在第6章和第7章看到的ITL信号的相应KV-ITL方程几乎完全相同。唯一的区别在于激发速率$\lambda$（$s^{-1}$）的含义，对于CW-OSL信号，它由$\lambda = \sigma I$（$s^{-1}$）给出，其中$\sigma$是光学截面。对于OSL过程的部分，而对于ITL信号，热激发速率是 $\lambda = s \exp[-E / (k_b T_{ISO})]$。

为了进行反卷积，我们通过引入两个新常数来重写这些方程：有效频率因子 $s'$ ($s^{-1}$) 和比例因子 $A$ (a.u.)：

$$s' = \frac{\lambda}{1 - R}$$ (8.8)

$$A = \frac{N R}{(1 - R)^2} \lambda$$ (8.9)

并将 *KV-CW方程* 写成如下形式：

> **用于CW-OSL信号CCDA的KV-CW方程 ($c > 0$)**

$$I(t) = \frac{A}{W[e^z] + W[e^z]^2}$$ (8.10)

$$z = \frac{1}{c} - \ln(c) + s' t$$ (8.11)

拟合参数是OSL过程的有效速率常数 $s'$ (单位 $s^{-1}$)、比例常数 $A$、无量纲正常数 $c > 0$ 以及恒定的实验背景 $bgd$（如果需要）。

代码8.1和图8.4展示了方程(8.5)在不同模型参数值下的绘图。图8.4a展示了在三个不同的俘获比例 $R = 0.1, 0.7, 0.9$ 和固定的激发速率 $\lambda = 0.1 \text{ s}^{-1}$ 下的CW-OSL信号图。随着俘获比例 $R$ 的增加，OSL过程变慢。

类似地，图8.4b展示了代码8.1在三个激发速率值 $\lambda = 0.1, 0.2, 0.3 \text{ s}^{-1}$ 和固定的 $R = 0.1$ 下的结果。随着激发速率 $\lambda$ 值的增加，OSL过程变快。GOT模型中的其余参数是 $N = 10^{10} \text{ cm}^{-3}$，$n_0 = 10^{10} \text{ cm}^{-3}$。

## 代码8.1 CW-OSL信号的KV-CW方程绘图

```python
# Plot of the KV-CW equation for CW-OSL signals
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy.special import wrightomega
def KVCW(R,lamda,j):
    c=(n0/N)*(1-R)/R
    zCWOSL=(1/c)-np.log(c)+(lamda*n0/(c*N*R))*t
    lam=wrightomega(zCWOSL)
    plt.plot(t,(N*R/((1-R)**2.0))*(1/(lam+lam**2.0)),symbs[j],
             label=labls[j])
N,     n0 = 1e10,  1e10
t = np.linspace(0, 100, 100)
plt.subplot(1,2, 1)
symbs=['o-','+-','^-']
labls=['R=0.1','R=0.7','R=0.9']
KVCW(0.1,0.1,0)
KVCW(0.7,0.1,1)
KVCW(0.9,0.1,2)
plt.title('(a)')
plt.text(40,.6e10,'KV-CW equation')
plt.text(40,.5e10,'for CW-OSL')
plt.text(40,.4e10,'Variable R')
plt.xlabel('Time [s]')
plt.ylabel('CW-OSL [a.u.]')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.subplot(1,2, 2)
labls=[r'$\lambda$=0.1 s$^{-1}$',r'$\lambda$=0.2 s$^{-1}$',r'$\lambda$=0.3 s$^{-1}$']
KVCW(0.1,.1,0)
KVCW(0.1,.2,1)
KVCW(0.1,.3,2)
plt.title('(b)')
plt.text(40,.6e10,'KV-CW equation')
plt.text(40,.5e10,'Variable power')
plt.xlabel('Time [s]')
plt.ylabel('CW-OSL [a.u.]')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

一个重要的实际问题是，何时应该使用KV-CW方程？这个问题没有单一的答案，因为来自不同材料的CW-OSL信号行为差异很大，其幅度和形状取决于实验条件。作为一般实践，在研究一种新的光学材料时，可以从使用最常见的单指数衰减函数方法（FOK-CW方程）开始。如果分析表明CW-OSL信号显著偏离纯指数衰减函数，那么可以使用更通用的KV-CW方程，它有一个额外的拟合参数，因此更灵活。

然而，分析这类无定形衰减信号的最佳方法是收集来自*不同*实验技术的信息，并使用不同的分析方法。

## 8.5 用于CW-OSL信号的MOK-CW方程

在第2章中，我们看到了用于分析离域CW-OSL信号的混合级动力学 *MOK-CW方程*：

$$I(t) = g N_d^2 \frac{\alpha \lambda F(t)}{[F(t) - \alpha]^2}$$
$$F(t) = \exp \{g N_d \lambda t\}$$

其中 $\lambda = \sigma I$ 是CW-OSL过程的激发速率。$N_d$ 是竞争陷阱的浓度，$\alpha = n_0/(n_0 + N_d)$，$g = 1/(N + N_d)$，$N$ 是陷阱的总浓度。

图8.5a和代码8.2展示了该MOK-CW方程在不同混合级动力学参数值 $\alpha = 0.01, 0.5, 0.99$ 下的绘图。MOK模型中的参数是 $n_0 = N = 10^{10} \text{ cm}^{-3}$，激发速率 $\lambda = 0.05 \text{ s}^{-1}$，竞争陷阱浓度值为 $N_d = 10^{12}, 10^{10}, 10^8 \text{ cm}^{-3}$。MOK参数 $\alpha$ 和常数 $g$ 按照第2章中的定义计算，分别为 $\alpha = n_0/(n_0 + N_d)$ 和 $g = 1/(N + N_d)$。

随着图8.5a中 $\alpha$ 值的增加，CW-OSL过程变慢，动力学从一级变为二级。当 $\alpha = 0.01$ 时，CW-OSL信号接近一级动力学，衰减是单指数衰减，在图8.5a的半对数坐标上显示为一条直线（+符号）。

## 代码8.2 用于CCDA的MOK-CW和GOK-CW方程绘图

```python
#plot MOK-CW and GOK-CW equation for delocalized processes
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
def MOKCW( Nd,n):
    alpha, g =n10/(n10+Nd), 1/(N1+Nd)
    Ft=np.exp(g*Nd*lamda*t)
    CW=g*(Nd**2.0)*alpha*lamda*Ft/((Ft-alpha)**2.0)
    plt.plot(t,np.log(CW),symbs[n],
    label=r'$\alpha$='+'{alpha:.2f}',linewidth=2)
    return CW
def GOKCW(b,n):
    c=(n10/N1)**(b-1)
    CW=n10*c*lamda*(1+c*lamda*(b-1)*t)**(-b/(b-1))
    plt.plot(t,np.log(CW),symbs[n],
    label=labls[n],linewidth=2)
n10, N1=1e10, 1e10
t = np.linspace(0, 130,20)
Nlds=[1e12,1e10,1e8]
symbs=['+--','^-','o-']
plt.subplot(1,2,1)
lamda=0.05
for j in range(1,4):
    MOKCW(Nlds[j-1],j-1)
plt.text(30,15,"MOK-CW")
plt.xlabel('Time [s]')
plt.ylabel('ln(CW-OSL)')
plt.title('(a)')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
```

图8.5 a 混合级动力学参数 α = 0.01, 0.5, 0.99 三个值下的MOK-CW方程(8.12)绘图；b 通用级动力学参数 b = 1.01, 1.5, 1.9 下的GOK-CW方程(8.15)绘图。注意半对数坐标

```python
plt.subplot(1,2,2)
lamda=0.1
Rs=[1.01,1.5,1.9]
labls=['b='+str(x) for x in Rs]
for j in range(1,4):
    GOKCW(Rs[j-1],j-1)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.text(30,11,'GOK-CW')
plt.ylabel('ln(CW-OSL)')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

为了将此MOK-CW方程用于CCDA，我们再次引入两个新常数 s' = g N_d λ (s⁻¹) 和 A = g N_d^α λ (a.u.)，并从方程(8.12)和(8.13)得到：

> **用于CW-OSL信号CCDA的MOK-CW方程**

$$I(t) = \frac{A \exp \{s' t\}}{[\exp \{s' t\} - \alpha]^2}$$

(8.14)

我们将在下一章中使用此方程来分析CW-OSL实验数据。此MOK-CW方程中的最佳拟合参数是有效频率因子 $s'$ ($s^{-1}$)、比例因子 $A$ 和MOK参数 $\alpha$。

## 8.6 用于CW-OSL信号CCDA的GOK-CW方程

我们在第2章中也看到了 *GOK-CW方程*：

$$I(T) = n_0 c \lambda [1 + (b - 1) c \lambda t]^{-b/(b-1)}$$

(8.15)

其中 $c = (n_0/N)^{b-1}$，激发速率 $p(t) = \sigma I$ 与上一节相同。图8.5b和代码8.2展示了GOK-CW方程(8.15)在不同通用级动力学参数 $b$ 值下的绘图。此代码中的参数是 $n_0 = N_1 = 10^{10} \text{ cm}^{-3}$，激发速率 $\lambda = 0.1 \text{ s}^{-1}$。动力学级参数值为 $b = 1.01, 1.5, 1.9$。

随着图8.5b中 $b$ 值的增加，OSL过程变慢，动力学从一级变为二级动力学。当 $b = 1.01$ 时，CW-OSL信号接近一级动力学，衰减是单指数衰减，在图8.5b的半对数坐标上显示为一条直线（+符号）。这种行为与图8.5a中的MOK行为非常相似。

为了CCDA目的，我们通过引入两个新常数来重写此方程：有效频率因子 $s' = c \lambda$ ($s^{-1}$) 和振幅 $A = n_0 c \lambda$ (a.u.)，得到：

> **用于CW-OSL信号CCDA的GOK-CW方程**

$$I(t) = A [1 + (b - 1) s' t]^{-b/(b-1)}$$

(8.16)

我们将在下一章中使用此方程来分析CW-OSL实验数据。此GOK-CW方程中的最佳拟合参数是有效频率因子 $s'$ ($s^{-1}$)、比例因子 $A$ 和GOK参数 $b$。

如前所述，MOK-CW 和 GOK-CW 方程（8.14 和 8.16）与上一章中对应的 MOK-ITL 和 GOK-ITL 方程完全相同。唯一的区别在于热和光激发函数 $p(t)$ 的物理意义，它对于对应的 CW-OSL 和 ITL 信号是不同的。

## 8.7 用于 CW-IRSL 信号 CCDA 的 KP-CW 方程

正如我们在第 4 章中所见，KP-CW 方程可以在 EST 局域跃迁模型内描述 CW-IRSL 信号：

$$I(t) = \frac{3n_0 s z \rho' F(t)^2 e^{-\rho'(F(t))^3}}{1 + z \lambda t}$$
$$F(t) = \ln\left(1 + z \lambda t\right)$$

为了进行 CCDA，我们引入参数 $A = 3n_0 s z \rho'$（任意单位）和有效频率 $s' = z \lambda$（单位 $s^{-1}$），从而得到：

> **用于 CW-IRSL 信号 CCDA 的 KP-CW 方程**

$$I_{CW}(t) = \frac{A F(t)^2 e^{-\rho'(F(t))^3}}{1 + s' t}$$
$$F_{CW}(t) = \ln\left(1 + s' t\right)$$

拟合参数是 CW-IRSL 过程的有效速率常数 $s'$（单位 $s^{-1}$）、比例常数 $A$ 以及无量纲的受主密度 $\rho'$。如果需要，也可以在此方程中加入一个常数实验背景 $bgd$。

下表总结了本章中用于 CW-OSL 和 CW-IRSL 信号 CCDA 的解析方程。

我们现在继续回顾用于 LM-OSL 和 LM-IRSL 实验数据 CCDA 的解析方程。

## 8.8 用于 LM-OSL 信号 CCDA 的 FOK-LM 方程

表 8.1 本章中开发的用于 CW-OSL 信号分析的 CCDA 方程表。此表的前四行涉及 CW-OSL 信号的*非局域*模型，而最后一行是针对*局域* EST 模型，该模型更适用于 CW-IRSL 信号。

| 模型 | 解析方程 | 拟合参数 |
| :--- | :--- | :--- |
| FOK | FOK-CW 方程 (8.4) | $N, \lambda$ (或 $\tau = 1/\lambda$) |
| GOT | KV-CW 方程 (8.10) | $A, c, s'$ (或 $\tau = 1/s'$) |
| MOK | MOK-CW 方程 (8.14) | $A, \alpha, s'$ (或 $\tau = 1/s'$) |
| GOK | GOK-CW 方程 (8.16) | $A, b, s'$ (或 $\tau = 1/s'$) |
| EST | KP-CW 方程 (8.19) | $A, s', \rho'$ (或 $\tau = 1/s'$) |

Bulur [7] 首次提出了一种在恒定激发光强下进行 OSL 测量的重要变体。由于在恒定激发强度（CW-OSL）或脉冲激发光后测得的 OSL 信号是一个相当单调的衰减函数，Bulur 建议使用线性调制的激发光，所使用的方法被称为 LM-OSL。通过使用这种技术，OSL 曲线以峰的形式被观察到，并且易于确定的峰最大强度可用作测量的 LM-OSL 信号。因此，将 OSL 信号分解为其组分信号的 CCDA 变得显著更容易，并且 LM-OSL 参数的评估通常也简单得多。

正如第 2 章所讨论的，LM-OSL 过程的光激发函数由 $p(t) = \sigma I t / P$ ($s^{-1}$) 给出，其中 $\sigma$ 再次表示 OSL 过程的光学截面，$I$（光子 $cm^{-2}$ $s^{-1}$）表示光子通量，$t$ 是经过的时间，$P$ ($s$) 是总照射时间。

在第 2 章中，我们看到了以下用于分析 LM-OSL 信号的 *FOK-LM 方程*，假设为一级动力学行为：

$$I(t) = n_0 \frac{\sigma I}{P} t \exp \left( -\frac{\sigma I}{2P} t^2 \right) \quad (8.21)$$

其中 $I(t)$ 是 LM-OSL 强度。此函数 $I(t)$ 是线性递增函数 $t$ 和一个峰形高斯函数的乘积，因此 $I(t)$ 具有带最大值的峰形。

Kitis 和 Pagonis [8] 指出了 FOK 的 TL 和 OSL 解卷积分析之间的一个主要区别。一旦在实验 OSL 曲线中找到 FOK 信号中 LM-OSL 强度最大值的时间 $t_m$，那么完整的单个 OSL 曲线就可以在复合 LM-OSL 曲线中被识别出来。这个简单的性质对于计算机曲线解卷积分析（CCDA）非常重要，因为对于每个给定的时间 $t_m$，都有一个且仅有一个对应的 LM-OSL FOK 峰。这与 TL 峰的相应性质形成对比，在 TL 中，每个峰最大温度 $T_m$ 对应于无限多个具有不同动力学参数对（$E$, $s$）的可能 TL 峰。

代码 8.3 和图 8.6a 显示了方程 (8.21) 在不同激发速率 $\lambda = \sigma I = 0.1, 0.2, 0.3 \text{ s}^{-1}$ 和固定总激发时间 $P = 100 \text{ s}$ 下的绘图。类似地，图 8.6b 显示了在不同激发时间 $P = 200, 300, 400 \text{ s}$ 和固定激发速率 $\lambda = \sigma I = 0.3 \text{ s}^{-1}$ 下的绘图。

### 代码 8.3 Bulur FOK-LM 方程用于 LM-OSL 的绘图

```python
# Plots  of the Bulur FOK-LM equation for LM-OSL
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
def BulurFOK(P,lamda,j):
    plt.plot(t,n0*lamda*t/P*np.exp(-lamda*t**2.0/(2*P)),\n    symbs[j],label=labls[j])
n0 = 1e10
t = np.linspace(0, 100, 100)
plt.subplot(1,2, 1)
symbs=['o-','+-','^-']
labls=[r'$\lambda=0.1 s^{-1}$',r'$\lambda=0.2 s^{-1}$',\nr'$\lambda=0.3 s^{-1}$']
BulurFOK(100,0.1,0)
BulurFOK(100,0.2,1)
BulurFOK(100,0.3,2)
plt.title('(a)')
plt.text(60,1.9e8,'Bulur eqt.')
plt.text(60,1.7e8,'for LM-OSL')
plt.text(60,1.5e8,r'Variable $\lambda$')
plt.xlabel('Time [s]')
plt.ylabel('CW-OSL [a.u.]')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.subplot(1,2, 2)
labls=['P=200 s','P=300 s','P=400 s']
BulurFOK(200,.3,0)
BulurFOK(300,.3,1)
BulurFOK(400,.3,2)
plt.title('(b)')
plt.text(60,1.6e8,'Variable P')
plt.xlabel('Time [s]')
plt.ylabel('CW-OSL [a.u.]')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

图 8.6 一级 LM-OSL 方程 (8.21) 的绘图，**a** 激发参数 $\lambda = \sigma I = 0.1, 0.2, 0.3 \text{ s}^{-1}$ 的不同值，**b** 总激发时间 $P$ 的不同值且固定 $\lambda = 0.3 \text{ s}^{-1}$。

为了进行 CCDA，我们将 FOK-LM 方程 (8.21) 写为：

> **用于 LM-OSL 信号 CCDA 的 FOK-LM 方程**

$$I(t) = A \frac{t}{P} e^{-\lambda t^2 / (2P)}$$

(8.22)

此 FOK-LM 方程中的拟合参数是比例因子 $A$（任意单位）和脱陷速率 $\lambda$（$\text{s}^{-1}$），或等效地衰减时间 $\tau = 1/\lambda$ (s)。

Bulur [7] 为一级动力学 LM-OSL 信号开发了以下变换方程：

> **用于 LM-OSL 信号 CCDA 的变换 FOK-LM 方程**

$$I(t) = 1.6487 \, I_m \frac{t}{t_m} \exp \left[ -\frac{t^2}{2t_m^2} \right]$$

(8.23)

此方程对于 CCDA 非常有用，因为它包含两个可以从实验数据估计的量，即信号的最大强度 $I_m$ 和对应的最大强度时间 $t_m$。我们将在下一章中使用此方程将实验 LM-OSL 信号解卷积为几个组分。

LM-OSL 解卷积技术对于分析测年应用中石英 LM-OSL 曲线的有用性，已被多位研究人员检验。例如，Singarayer 和 Bailey [9] 报道了在石英 OSL 研究中使用 LM-OSL，并发现在 470nm 激发下，他们的信号通常包含五个或六个 LM-OSL 组分。Kitis 等人 [10] 也报道了更多关于石英 LM-OSL 以及 TL 数据的工作。Bulur 和 Yeltik [11] 也在 BeO 陶瓷中使用了 LM-OSL，并发现了两个一级组分。

在接下来的几节中，我们将介绍用于 LM-OSL 信号 CCDA 的原始方程和变换方程，使用 KV-LM、MOK-LM 和 GOK-LM 方程。

## 8.9 用于 LM-OSL 信号 CCDA 的 KV-LM 方程

正如本书前面所讨论的，Kitis 和 Vlachos [6] 为 LM-OSL 信号开发了 GOT 模型的以下解析解：

$$I(t) = \frac{N R}{(1-R)^2} \frac{\sigma I}{P} t \frac{1}{W[e^z] + W[e^z]^2}$$ (8.24)

$$z = \frac{1}{c} - \ln(c) + \frac{\lambda t^2}{2 P (1-R)}$$ (8.25)

$$c = \frac{n_0}{N} \frac{1-R}{R}$$ (8.26)

其中激发速率是 $p(t) = \sigma I t / P$ ($s^{-1}$)，$\sigma$ 再次表示 OSL 过程的光学截面，$I$ 表示光子通量，$t$ 是经过的时间，$P$ ($s$) 是总照射时间。

代码 8.4 在图 8.7a 中绘制了解析方程 (8.24)，针对三个不同的再俘获比 $R = 0.1, 0.2, 0.3$ 和固定值 $\lambda = \sigma I = 0.3 s^{-1}$。随着再俘获比 $R$ 值的增加，LM-OSL 过程变慢，峰强度向更高的时间 $t$ 移动。

类似地，图 8.7b 显示了不同激发参数 $\lambda = \sigma I = 0.3, 0.4, 0.5 s^{-1}$ 和固定再俘获比 $R = 0.1$ 的绘图。随着激发速率 $\lambda$ 值的增加，LM-OSL 过程变快，峰强度向更小的时间 $t$ 移动。

## 代码 8.4 不同模型参数下 KV-LM 方程的绘图

```python
# 不同模型参数下 KV-LM 方程的绘图
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy.special import wrightomega
def KVLM(R,Aopt,j):
    c=(n0/N)*(1-R)/R
    zLMOSL=(1/c)-np.log(c)+Aopt*(t**2.0)/(2*P)
    lam=wrightomega(zLMOSL)
    plt.plot(t,(N*R/((1-R)**2.0))*Aopt*t/(lam+lam**2),symbs[j],
             label=labls[j])
N,      R,   Aopt, n0 = 1e10, 0.1, 0.3,  1e9
t = np.linspace(0, 100, 100)
P=max(t)
plt.subplot(1,2, 1)
symbs=['o-','+-','^-']
labls=['R=0.1','R=0.2','R=0.3']
KVLM(0.1,0.3,0)
KVLM(0.2,0.3,1)
KVLM(0.3,0.3,2)
plt.title('(a)')
plt.text(15,.3e9,'KV-LM equation')
plt.text(15,.15e9,'for LM-OSL')
plt.text(15,.01e9,'Variable R')
plt.xlabel('Time [s]')
plt.ylabel('LM-OSL [a.u.]')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.subplot(1,2, 2)
labls=[r'$\lambda=0.3 s^{-1}$',r'$\lambda=0.4 s^{-1}$',r'$\lambda=0.5 s^{-1}$']
KVLM(0.1,.3,0)
KVLM(0.1,.4,1)
KVLM(0.1,.5,2)
plt.title('(b)')
plt.text(7,.3e9,'KV-LM equation')
plt.text(7,.1e9,'Variable power')
plt.xlabel('Time [s]')
plt.ylabel('LM-OSL [a.u.]')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

为了进行 CCDA，我们现在引入比例因子 $A$ 和有效频率因子 $s'$：

![](img/6c9bb36e5edd70ac8a86661c479d11aa_252_0.png)

图 8.7 a 不同俘获比例 $R = 0.1, 0.2, 0.3$ 且固定 $\lambda = \sigma I = 0.3 s^{-1}$ 时 KV-LM 方程的绘图。b 不同激发参数 $\lambda = \sigma I = 0.3, 0.4, 0.5 s^{-1}$ 且固定俘获比例 $R = 0.1$ 时的绘图

$$A = \frac{N R}{(1 - R)^2} \frac{\sigma I}{P}$$ (8.27)

$$s' = \frac{\lambda}{1 - R}$$ (8.28)

并从公式 (8.24) 得到：

> **用于 LM-OSL 信号 CCDA 的 KV-LM 解析方程**

$$I(t) = A t \frac{1}{W[e^z] + W[e^z]^2}$$ (8.29)

$$z = \frac{1}{c} - \ln(c) + \frac{s' t^2}{2P}$$ (8.30)

此 KV-LM 方程中的拟合参数是比例因子 $A$ (a.u.)、频率因子 $s'$ ($s^{-1}$) 和无量纲常数 $c > 0$。我们将在下一章中使用此方程来分析 LM-OSL 实验数据。

## 8.10 用于 LM-OSL 信号 CCDA 的 MOK-LM 方程

在第 3 章中，我们看到了以下 *MOK-LM 方程*，它描述了 MOK 模型中的 LM-OSL 强度：

$$I(t) = g N_d^2 \frac{\alpha \lambda t F(t)/P}{[F(t) - \alpha]^2}$$
$$F_{LM}(t) = \exp \left\{ g N_d \frac{\lambda t^2}{2P} \right\}$$

其中 $\lambda = \sigma I$ ($s^{-1}$) 是激发速率，其余参数在本章前面已定义。

代码 8.5 和图 8.8a 显示了 MOK-LM 公式 (8.31) 的绘图，对应于混合级动力学参数 $\alpha = 0.01, 0.5, 0.99$ 的三个值，以及固定的激发速率 $\lambda = \sigma I = 0.05$ s$^{-1}$。在代码 8.5 中，通过改变竞争陷阱的浓度 $N_d$ 来改变参数 $\alpha$。正如预期的那样，随着参数 $\alpha$ 的增加，OSL 过程变慢，动力学从一级向较慢的二级动力学转变。

## 代码 8.5 用于 LM-OSL 信号的 MOK-LM 和 GOK-LM 方程绘图

```python
#绘制非局域过程的 MOK-LM 和 GOK-LM 方程
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
def MOKLM( Nd,n):
    alpha, g =n10/(n10+Nd), 1/(N1+Nd)
    Ft=np.exp(g*Nd*lamda*(t**2/(2*P)))
    LM=lamda*t/(1*P)*g*(Nd**2.0)*alpha*Ft/((Ft-alpha)**2.0)
    plt.plot(t,LM,symbs[n],
    label=r'$\alpha$='+f'{alpha:.2f}',linewidth=2)
    return LM
def GOKLM(b,n):
    c=(n10/N1)**(b-1)
    LM=n10*c*lamda*t/(1*P)*(1+c*lamda*(b-1)*
    (t**2/(2*P)))**(-b/(b-1))
    plt.plot(t,LM,symbs[n],
    label=labls[n],linewidth=2)
n10, N1=1e10, 1e10
t = np.linspace(0, 220,30)
P=max(t)
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_254_0.png)

图 8.8 **a** MOK-LM 公式 (8.31) 的绘图，对应于混合级动力学参数 $\alpha = 0.01, 0.5, 0.99$ 的三个值和固定激发速率 $\lambda = 0.05 \text{ s}^{-1}$。**b** GOK-LM 公式 (8.37) 的绘图，对应于 $b = 1.01, 1.5, 1.9$ 和 $\lambda = 0.1 \text{ s}^{-1}$

```python
Nlds=[1e12,1e10,1e8]
symbs=['+-', '^-', 'o-']
plt.subplot(1,2,1)
lamda=0.05
for j in range(1,4):
    MOKLM(Nlds[j-1],j-1)
plt.text(150,1.4e6,"MOK-LM")
plt.xlabel('Time [s]')
plt.ylabel('LM [a.u]')
plt.title('(a)')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.subplot(1,2,2)
lamda=0.1
Rs=[1.01,1.5,1.9]
labls=['b='+str(x) for x in Rs]
for j in range(1,4):
    GOKLM(Rs[j-1],j-1)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.text(130,4e7,'GOK-LM')
plt.ylabel('LM [a.u]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

为了进行 CCDA，我们引入两个常数 $A = g N_d^2 \alpha \sigma I / P$ (a.u.) 和有效频率因子 $s' = g N_d \sigma I$ ($s^{-1}$) 以得到：

> **用于 LM-OSL 信号 CCDA 的 MOK-LM 解析方程**

$$I(t) = A \frac{t \exp \left\{ s' \frac{t^2}{2P} \right\}}{\left[ \exp \left\{ s' \frac{t^2}{2P} \right\} - \alpha \right]^2}$$

(8.33)

Kitis 等人 [12] 推导出了上述 MOK-LM 方程的以下变换形式：

> **用于 LM-OSL 信号 CCDA 的变换 MOK-LM 方程**

$$I(T) = I_m \frac{t}{t_m} \left[ \frac{F_m - \alpha}{F(t) - \alpha} \right]^2 \frac{F(t)}{F_m}$$

(8.34)

$$F(t) = \exp \left\{ \frac{1}{2} \frac{t^2}{t_m^2} \frac{F_m - \alpha}{F_m + \alpha} \right\}$$

(8.35)

$$F_m = 1.6476 - 1.0012\alpha + 0.357\alpha^2$$

(8.36)

我们将在下一章中使用这些方程来分析 LM-OSL 实验数据。

## 8.11 用于 LM-OSL 信号 CCDA 的 GOK-LM 方程

由于 GOK 是经验性的，文献中存在不止一种描述 LM-OSL 信号的表达式。例如，Bulur [7] 原始论文中使用的表达式与 Bulur 和 Göksu [13] 后来开发的方程不同。

在第 2 章中，我们看到了以下可用于 LM-OSL 信号 CCDA 的 GOK-LM 方程：

> $$L(t) = n_0 c \frac{\lambda t}{P} \left[ 1 + (b-1) c \lambda \frac{t^2}{2P} \right]^{-b/(b-1)}$$

(8.37)

图 8.8b 显示了 GOK-LM 公式 (8.37) 的绘图，对应于不同值的广义级动力学参数 $b = 1.01, 1.5, 1.9$ 和固定的激发速率 $\lambda = \sigma I = 0.1 \text{ s}^{-1}$。正如预期的那样，随着动力学级参数 $b$ 的增加，OSL 过程变慢，动力学从一级 ($b = 1$) 向较慢的二级动力学 ($b = 2$) 转变。

为了进行 CCDA，我们引入比例因子 $A = n_0 c \lambda / P$ (a.u.) 和有效频率因子 $s' = c \lambda$ ($\text{s}^{-1}$)，从公式 (8.37) 得到：

> **用于 LM-OSL 信号 CCDA 的 GOK-LM 方程**

$$L(t) = A t \left[ 1 + (b - 1) s' \frac{t^2}{2P} \right]^{-b/(b-1)}$$

(8.38)

拟合参数是比例因子 $A$ (a.u.)、有效频率因子 $s'$ ($\text{s}^{-1}$) 和 GOK 参数 $b$。

Kitis 和 Pagonis [8] 研究了峰形 LM-OSL 曲线的几何特征和对称因子，并指出了 TL 和 OSL 解卷积分析之间的异同。这些作者研究了一级和广义级峰，并识别出缓慢变化的伪常数的存在，这些伪常数可用于推导 OSL 的光学截面表达式。与 TL 的情况非常类似，为广义级分析推导出了以下变换的 GOK-LM 表达式：

> **用于 LM-OSL 信号 CCDA 的变换 GOK-LM 方程**

$$I(t) = I_m \frac{t}{t_m} \left[ \frac{b - 1}{2b} \frac{t^2}{t_m^2} + \frac{b + 1}{2b} \right]^{b/(1-b)}$$

(8.39)

在此变换的 GOK-LM 方程中，$t$ 是时间 ($s$)，$t_m$ 是最大 LM-OSL 强度 $I_m$ 出现的时间，$b$ 是 OSL 过程的动力学级。我们将在下一章中使用这些方程来分析 LM-OSL 实验数据。

## 8.12 用于 LM-IRSL 信号 CCDA 的 KP-LM 方程

在第 4 章中，我们看到了以下可用于 LM-IRSL 信号 CCDA 的 KP-LM 方程，它是在局域 EST 模型内开发的：

## 8.12 LM-IRSL信号CCDA的KP-LM方程

$$I_{\mathrm{LM}}(t) = \frac{3n_0\, s\, z\, \rho'\, F(t)^2\, e^{-\rho'(F(t))^3}}{1 + z\, \lambda\, t^2 / (2P)}$$

(8.40)

$$F_{\mathrm{LM}}(t) = \ln\left[1 + z\, \lambda\, t^2 / (2P)\right]$$

(8.41)

为了进行CCDA，我们引入两个新常数 $A = 3n_0\, s\, z\, \rho'$（任意单位）和有效频率因子 $s' = z\, \lambda$（$s^{-1}$），使得上述方程变为：

> **LM-IRSL信号CCDA的KP-LM方程**

$$I(t) = \frac{A\, F(t)^2\, e^{-\rho'(F(t))^3}}{1 + s'\, t^2 / (2P)}$$

(8.42)

$$F_{\mathrm{LM}}(t) = \ln\left[1 + s'\, t^2 / (2P)\right]$$

(8.43)

该KP-LM方程中的拟合参数是IRSL过程的有效速率常数 $s'$（单位为 $s^{-1}$）、比例常数 $A$ 以及无量纲的受主密度 $\rho'$。

代码8.6和图8.9a展示了KP-LM方程(8.42)在不同无量纲密度值 $\rho' = 0.001, 0.005, 0.01$ 和固定值 $s' = 3\, s^{-1}$ 下的绘图。随着 $\rho'$ 值的增加，发光过程变得更快，因为最近邻之间的平均距离变小。图8.19b展示了KP-LM方程在不同有效频率因子值 $s' = 3, 5, 7\, s^{-1}$ 和 $\rho' = 0.01$ 下的绘图。随着有效频率因子 $s'$ 的增加，发光过程变得更快。

### 代码8.6 LM-IRSL信号的KP-LM方程绘图

```python
#plot KP-LM equation for localized processes
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# pLM in this code represents the effective frequency s'
def KPLM(rho,pLM):
    LM=np.exp (-rho*(np.log(1 + pLM*(t**2/(2*P))))\n        ** 3.0)*(np.log(1+pLM*(t**2/(2*P)))**2.0)/(1+(t**2/(2*P))*pLM)
    plt.plot(t,LM/max(LM),symbs[j-1], linewidth=2,
        label=labls[j-1])
```

```python
t = np.linspace(1, 100, 100)
P=max(t)
pLM=3
rhos=[1e-3,5e-3,1e-2]
labls=[r'$\rho$'+"="+str(x) for x in rhos]
symbs=['+--','^-','o-']
plt.subplot(1,2,1)
for j in range(1,4):
    KPLM(rhos[j-1],pLM)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.text(50,.75,'KP-LM equation')
plt.ylabel('LM-IRSL [a.u]')
plt.title('(a)')
plt.subplot(1,2,2)
pLM=[3,5,7]
labls=["s'="+str(x)+r' s$^{-1}$' for x in pLM]
for j in range(1,4):
    KPLM(0.01,pLM[j-1])
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.ylabel('LM-IRSL [a.u]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

表8.2 本章讨论的解析方程汇总表，可用于LM-OSL/LM-IRSL信号的CCDA。该表的前七行涉及LM-OSL信号的*离域*模型，而最后一行是适用于LM-IRSL信号的*定域*EST模型。

| 模型 | 解析方程 | 拟合参数 |
|---|---|---|
| FOK | FOK-LM方程 (8.22) | $A, \lambda$ |
| FOK | 变换FOK-LM方程 (8.23) | $t_m, I_m$ |
| GOT | KV-LM方程 (8.29) | $c, s', A$ |
| MOK | MOK-LM方程 (8.33) | $\alpha, s', A$ |
| MOK | 变换MOK-LM方程 (8.34) | $\alpha, t_m, I_m$ |
| GOK | GOK-LM方程 (8.38) | $b, s', A$ |
| GOK | 变换GOK-LM方程 (8.39) | $b, T_m, I_m$ |
| EST | KP-LM方程 (8.42) | $A, s', \rho'$ |

上表总结了本章的解析方程，这些方程可用于LM-OSL和LM-IRSL信号的CCDA。

## 8.13 将CW-OSL转换为伪LM-OSL信号

在上一章中，我们看到了ITL和CW-OSL信号的类TL表示法，这是一种将无峰形信号转换为峰形信号的方法。Bulur [14] 提出了第二种方法，通过该方法可以处理在恒定激发光强下测量的一级动力学CW-OSL（或CW-IRSL）数据，使得结果在数学上与LM-OSL情况相似。此处描述的转换纯粹是变量的数学变换，有助于信号的进一步分析。这种转换通常被称为将CW-OSL转换为伪LM-OSL信号。

对于一级动力学情况，发光的衰减函数是简单的指数衰减：

$I(t) = n_0 \lambda \exp(-\lambda t)$, (8.44)

其中 $n_0$ 是被捕获电子的初始浓度，$\lambda$（$s^{-1}$）是描述CW发光曲线的衰减常数。为了将CW-OSL转换为*伪LM-OSL曲线*，Bulur [14] 引入了一个新变量 $u$，定义为：

$u = \sqrt{2tP}$ (8.45)

或 $t = u^2 / (2P)$，其中 $P$ 是测量周期，因此变量 $u$ 具有时间的量纲。

在实践中，使用方程(8.45)计算转换数据的新x轴，并使用以下表达式计算新y轴：

$$I(u) = I(t) u/P$$

使用这两个方程，可以得到：

$$I(u) = n_0 \frac{\lambda}{P} u \exp \left[ -\frac{\lambda}{2P} u^2 \right]$$

这与FOK-LM方程(8.21)具有相同的数学形式。

代码8.7和图8.10a、b展示了如何使用Bulur转换将无峰形的CW-OSL信号转换为峰形的伪LM-OSL信号。

图8.10中的实验数据是新辐照的长石样品KST4的CW-OSL曲线，随后分别暴露于红外激发0、100、1000秒。有关此实验程序的详细信息，请参见Kitis等人[4]和Pagonis等人[15]。

图8.10b显示了转换后的伪LM-OSL信号。我们注意到，随着先前红外曝光时间的增加，图8.10b中转换数据的最大强度略微向更高的 $t_{max}$ 值偏移。

需要注意的是，Bulur转换中的x轴是 $u = \sqrt{2 t P}$，而在类TL表示中则是 $\ln t$。

### 代码8.7 将CW-OSL转换为伪LM-OSL数据

```python
# Transform CW-OSL to pseudo-LMOSL for KST4 feldspar
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
from prettytable import PrettyTable
files=('OSL0s.txt','OSL100s.txt','OSL1000s.txt')
sym=('o-','+-','^-')
labs=('0 s of IR','100 s of IR','1000 s of IR')
plt.subplot(2,1, 1)
for i in range(0,3,1):
    data = np.loadtxt(files[i])
    x_data, y_data =0.1+np.array(data[:,0]),\n    0.1+np.array(data[:,1])
    plt.plot(np.log(x_data),y_data,sym[i],label=labs[i])
plt.ylabel('CW-OSL [cts/s]')
plt.xlabel('Time [s]')
plt.title('(a)    CW-OSL: KST4 feldspar')
leg = plt.legend()
```

```python
leg.get_frame().set_linewidth(0.0)
plt.subplot(2,1,2)
for i in range(0,3,1):
    data = np.loadtxt(files[i])
    x_data, y_data=0.1+np.array(data[:,0]),\n    x_data=np.sqrt(x_data*2*len(x_data))
    y_data=x_data*y_data
    0.1+np.array(data[:,1])
    plt.plot(x_data,y_data,sym[i],label=labs[i])
plt.ylabel('I(u) [a.u.]')
plt.xlabel('u [s]')
plt.xlim(0,9.9)
plt.ylim(0,2e7)
plt.title('(b) Transformed CW-OSL into pseudo-LM-OSL')
leg = plt.legend(loc='right')
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
plt.show()
```

## 参考文献

1.  G. Kitis, V. Pagonis, Analytical solutions for stimulated luminescence emission from tunneling recombination in random distributions of defects. J. Lumin. **137**, 109–115 (2013)
2.  G. Kitis, G.S. Polymeris, V. Pagonis, Stimulated luminescence emission: from phenomenological models to master analytical equations. Appl. Rad. Isotopes **153**, 108797 (2019)
3.  G.S. Polymeris, OSL at elevated temperatures: towards the simultaneous thermal and optical stimulation. Rad. Phys. Chem. **106**, 184–192 (2015)
4.  G. Kitis, G.S. Polymeris, E. Sahiner, N. Meric, V. Pagonis, Influence of the infrared stimulation on the optically stimulated luminescence in four K-feldspar samples. J. Lumin. **176**, 32–39 (2016)
5.  I.K. Sfampa, G.S. Polymeris, V. Pagonis, G. Kitis, Correlation between isothermal TL and IRSL in K-Feldspars of various types. Rad. Phys. Chem. **165**, 108386 (2019)
6.  G. Kitis, N.D. Vlachos, General semi-analytical expressions for TL, OSL and other luminescence stimulation modes derived from the OTOR model using the Lambert W-function. Rad. Meas. **48**, 47–54 (2013)
7.  E. Bulur, An alternative technique for optically stimulated luminescence (OSL) experiment. Rad. Meas. **26(5)**, 701–709 (1996)
8.  G. Kitis, V. Pagonis, Computerized curve deconvolution analysis for LM-OSL. Rad. Meas. **43**, 737–741 (2008)
9.  J.S. Singarayer, R.M. Bailey, Further investigations of the quartz optically stimulated luminescence components using linear modulation. Rad. Meas. **37(4)**, 451–458 (2003)
10. G. Kitis, N. Kiyak, G.S. Polymeris, N.C. Tsirliganis, The correlation of fast OSL component with the TL peak at in quartz of various origins. J. Lumin. **130**, 298–303 (2010)
11. E. Bulur, A. Yeltik, Optically stimulated luminescence from BeO ceramics: an LM-OSL study. Rad. Meas. **45**, 29–34 (2010)
12. G. Kitis, C. Furetta, V. Pagonis, Mixed-order kinetics model for optically stimulated luminescence. Mod. Phys. Lett. B **23(27)**, 3191–3207 (2009)
13. E. Bulur, H.Y. Göksu, Infrared (IR) stimulated luminescence from feldspars with linearly increasing excitation light intensity. Rad. Meas. **30**, 505–512 (1999)
14. E. Bulur, A simple transformation for converting CW-OSL curves to LM-OSL curves. Rad. Meas. **32(2)**, 141–145 (2000)
15. V. Pagonis, G.S. Polymeris, G. Kitis, On the effect of optical and isothermal treatments on luminescence signals from feldspars. Rad. Meas. **82**, 93–101 (2015)

## 第9章
来自离域跃迁的光释光：数据分析

## 9.1 引言

本章讨论研究人员如何分析其实验获得的连续波光释光信号（CW-OSL）和线性调制光释光信号（LM-OSL）。在大多数剂量测量材料中，这些信号被认为源于涉及导带/价带的离域跃迁。

第9.2节讨论了分析CW-OSL信号时的一般性考虑，这与之前讨论的ITL信号分析类似。CW-OSL信号的数学描述与ITL信号的描述非常相似，唯一的区别在于物理量的含义。

最常见的分析方法是用几个一阶指数衰减分量（称为FOK-CW方程）来拟合CW-OSL数据，这将在第9.3节讨论。一种更通用的分析方法基于离域跃迁模型的KV-CW、MOK-CW和GOK-CW方程，这些将分别在第9.4–9.6节讨论。

第9.7节提出了分析相同实验数据的另一种模型，该模型基于KP-CW方程和局域跃迁EST模型。

第9.8节提供了使用一阶动力学（FOK-LM方程）分析LM-OSL信号的代码。随后在第9.9节给出了一个使用变换后的FOK-LM方程的例子，该方程基于两个实验确定的参数，$I_m$ 和 $T_m$。讨论在第9.10–9.14节继续，给出了使用KV-LM、MOK-LM和GOK-LM方程及其变换等效形式（如果可用）的例子。

在CCDA的最后一个例子中，第9.15节我们将*局域*跃迁KP-LM方程应用于分析LM-OSL信号。第9.16节展示了如何将无峰形的CW衰减曲线转换为峰形曲线。

在本章的最后一节，第9.17节提出了分析OSL数据的推荐方案。

图9.1 概述了本章讨论的*离域*模型及其各自的解析方程，这些方程可用于CW-OSL和LM-OSL信号的CCDA。表9.1和表9.2总结了这些模型中相应的解析方程。

表9.1 本章讨论的用于CW-OSL信号CCDA的解析方程表。本表的前四行指CW-OSL或CW-IRSL信号的*离域*模型，而最后一行是针对通常更适用于CW-IRSL信号的*局域*EST模型。

| 模型 | 解析方程 | 拟合参数 |
| :--- | :--- | :--- |
| FOK | FOK-CW 方程(9.1) | $A$, $\tau$ (或 $\lambda = 1/\tau$) |
| GOT | KV-CW 方程(9.2) | $A$, $c$, $s'$ (或 $\tau = 1/s'$) |
| MOK | MOK-CW 方程(9.4) | $A$, $\alpha$, $s'$ (或 $\tau = 1/s'$) |
| GOK | GOK-CW 方程(9.5) | $A$, $b$, $s'$ (或 $\tau = 1/s'$) |
| EST | KP-CW 方程(9.6) | $A$, $s$, $\rho'$ (或 $\tau = 1/s$) |

图9.1展示了本章使用的模型和解析方程概览。表9.1和表9.2总结了这些模型中相应的解析方程。

## 9.2 分析CW-OSL信号的一般性考虑

表9.2 本章讨论的用于LM-OSL/LM-IRSL信号CCDA的解析方程表。本表的前7行指LM-OSL信号的*离域*模型，而最后一行是针对通常更适用于LM-IRSL信号的*局域*EST模型。

| 模型 | 解析方程 | 拟合参数 |
| :--- | :--- | :--- |
| FOK | FOK-LM 方程 (9.8) | $A, b, E$ |
| FOK | 变换后的FOK-LM 方程 (9.9) | $T_m, I_m$ |
| GOT | KV-LM 方程 (8.29) | $c, s', A$ |
| MOK | MOK-LM 方程 (9.12) | $\alpha, s', A$ |
| MOK | 变换后的MOK-LM 方程 (9.13) | $\alpha, t_m, I_m$ |
| GOK | GOK-LM 方程 (9.16) | $b, s', A$ |
| GOK | 变换后的GOK-LM 方程 (9.17) | $b, t_m, I_m$ |
| EST | KP-LM 方程 (9.18) | $A, s, \rho'$ |

正如之前在第7章关于ITL信号分析中所讨论的，无峰形的发光衰减信号带来了特殊的挑战，并且比峰形的热释光信号更难进行数学表征。这对于同样是无峰形的CW-OSL和CW-IRSL信号也是如此。这使得CW-OSL和CW-IRSL实验的解释变得复杂，在从实验数据分析中得出结论时必须谨慎。最好使用几种不同的分析方法和不同的模型，以便结论能基于尽可能多的信息。

需要从实验数据中回答的关键问题是：CW-OSL和CW-IRSL信号是源于局域跃迁还是离域跃迁？这个关键问题的答案必须通过在不同实验条件下进行测量，并使用几种不同的数据分析方法来获得。

具体来说，最好记住这些一般性规则：

- 发光信号的最小二乘分析存在几个可能的陷阱，与达到*局部*最小值而非*全局*最小值的可能性有关。此外，必须仔细选择拟合参数的上下限，以便算法能够达到具有物理意义的结果。
- 对一组实验数据的非常好拟合并不能证明所使用的模型是正确的。正如本章示例中将详细展示的，使用完全不同的模型和方程可以达到对数据的非常好拟合。
- 不能假设离域或局域模型适用于所研究的剂量测量材料，如果可能，应探讨两种可能性。
- 在决定是否达到良好拟合时，应始终使用*定量标准*。例如，FOM和约化$\chi^2$系数易于计算和使用。
- 如果可能，应使用模型中*最少数量的拟合参数*来拟合数据，并计算随着分量数量增加（$N = 1, 2, 3..$）的FOM或约化$\chi^2$值。如果当拟合参数数量进一步增加时，FOM值的变化小于1%，则可能已达到最优参数数量。
- 除了报告FOM和$\chi^2$值外，报告最小二乘例程中获得的最佳拟合参数的不确定性也非常重要。

基于这些考虑，在接下来的几节中，我们将通过使用不同的模型假设，对*相同的*实验CW-IRSL数据应用不同的分析方法，提供广泛的示例。我们选择分析一组CW-IRSL实验数据，*同时*使用离域和局域发光模型。通常，假设CW-OSL信号由*离域*模型描述，而CW-IRSL信号由*局域*模型描述。然而，在实际实验情况下，不能做出这种假设，应*同时*考虑局域和离域模型。

此处分析的实验数据来自新辐照的长石样品KST4的等分试样的CW-IRSL信号，如Pagonis等人[1]所述。

在接下来的几节中，我们将研究并比较几种可能的分析来自该材料的相同CW-IRSL实验数据集的方法。

表9.1总结了我们将在接下来的几节中研究的各种模型和解析方程。通常，这些模型适用于CW-OSL或CW-IRSL信号。然而，长石中的CW-IRSL信号被认为更适合用EST模型描述。

## 9.3 使用FOK-CW方程分析CW-OSL/CW-IRSL数据

本节展示如何将CW-OSL衰减曲线分解为给定数量的一阶分量，即简单的指数衰减函数。

对于CW-OSL衰减曲线，此处使用的拟合模型是*FOK-CW方程*：

> **用于CW-OSL信号CCDA的FOK-CW方程**

$$I(t) = A \exp(-t/\tau)$$

(9.1)

其中 $I(t)$ 是作为时间函数的发光强度，$A$ 是比例因子，$\tau = 1/\lambda$ (s) 是 OSL 过程的特征衰减时间。

代码 9.1 和图 9.2 展示了对 Pagonis 等人 [1] 的 CW-OSL 曲线进行分析的结果，将其分解为两个指数分量加上一个恒定背景。实验数据来自一个新辐照的长石样品 KST4 等分试样的 CW-IRSL 信号，在 50°C 下测量，总激发时间为 800 秒。

分析结果显示两个单指数分量，其衰减常数分别为 $\tau_1 = 5.9 \pm 0.05$ s 和 $\tau_2 = 39.8 \pm 0.6$ s，$FOM = 10.0\%$ 的值表明该拟合是可接受的，但通过使用更多分量来分析数据，拟合结果可能得到改善。

## 代码 9.1 使用 FOK-CW 方程对 CW 信号进行 CCDA 分析

```python
# 使用 FOK-CW 方程对 KST4 长石 CW-IRSL 数据进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
data = np.loadtxt('KST4ph300IR.txt')
x_data,y_data=data[:,0][1:800], data[:,1][1:800]
y_data=y_data/max(y_data)
def FOKCW(t, A,tau):
    CW=A*np.exp(-t/tau)
    return CW
def total_CW(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, taus=    inis[0:nPks], inis[nPks:2*nPks]
    bgd=inis[-1]
    for i in range(nPks):
        u=u+FOKCW(t,As[i],taus[i])
    u=u+bgd
    return u
P=int(max(x_data))
t = np.linspace(0, P, P)
nPks=2
inis=[.5,10,.5,50,.01]
params, cov = optimize.curve_fit(total_CW,
x_data,y_data,p0=inis,maxfev=10000)
plt.scatter(x_data, y_data,c='r',label='KST4 feldspar CW-IRSL ')
plt.plot(x_data, total_CW(x_data,
*params),c='black',label='FOK-CW equation',linewidth=1)
for i in range(0,nPks):
    CWi=FOKCW(t, params[i],params[nPks+i])
    plt.plot(t,CWi)
plt.plot(t,[params[-1]]*len(t))
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('CW-IRSL [a.u.]')
plt.xlabel(r'Stimulation time [s]')
res=total_CW(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
print('FOM=',round(FOM,1),' %')
As=[round(x,3) for x in params[0:nPks]]
taus=[round(x,1) for x in params[nPks:2*nPks]]
dAs=[round(np.sqrt(cov[x][x]),3) for x in range(0,nPks)]
dtaus=[round(np.sqrt(cov[x][x]),2) for x in
range(nPks,2*nPks)]
bgd=round(params[-1],3)
myTable = PrettyTable([ "A (a.u.)","dA",
'tau (s)','dtau (s)','bgd'])
myTable.add_row([As[0],dAs[0],taus[0],dtaus[0],bgd])
myTable.add_row([As[1],dAs[1],taus[1],dtaus[1],' '])
print(myTable)
plt.show()
```

```
FOM= 10.0  %
+-------------+------+------+---------+------+
| A (a.u.) | dA | tau (s) | dtau (s) | bgd |
+-------------+------+------+---------+------+
| 0.925 | 0.004 | 5.9 | 0.05 | 0.007 |
| 0.192 | 0.003 | 39.8 | 0.58 | |
+-------------+------+------+---------+------+
```

## 9.4 使用 KV-CW 方程分析 CW-OSL 信号

在上一章中，我们了解了 *KV-CW 方程*，它基于 GOT 模型，可用于对 CW-OSL 或 CW-IRSL 信号进行 CCDA 分析：

> **用于 CW-OSL/CW-IRSL 信号分析的 KV-CW 方程 (c > 0)**

$$I(t) = \frac{A}{W[e^z] + W[e^z]^2}$$ (9.2)

$$z = \frac{1}{c} - \ln(c) + s't$$ (9.3)

拟合参数包括 OSL 过程的有效速率常数 $s'$ (单位为 $s^{-1}$)、比例常数 $A$、无量纲正常数 $c > 0$ 以及恒定的实验背景 $bgd$（如果需要）。

代码 9.2 和图 9.3 展示了对与上一节相同的 CW-IRSL 信号进行分析的结果，将其分解为一个 KV-CW 分量加上一个恒定背景 (Pagonis 等人 [1])。

在此示例中，为拟合参数设置下限和上限非常重要，这样最小二乘算法才能为参数及其不确定性产生合理的值。然而，正如我们将在本章其他一些示例中看到的，在某些模型中，我们可能不需要通过设置上下限来限制参数。

代码 9.2 的结果是频率因子 $s' = 1.18 \pm 0.39 \text{ s}^{-1}$，$c = 0.08 \pm 0.03$，比例因子 $A = 200 \pm 141$，恒定背景 $bgd = 0.01$，$FOM = 11\%$ 的值表明该拟合是可接受的，但通过使用更多分量来分析数据，拟合结果可能得到改善。然而，人们立即注意到拟合参数不确定性的量级非常大，与参数本身的量级相当。

此外，当我们尝试使用多个 KV-CW 分量时，我们很快发现最小二乘拟合程序中的不确定性变得极大，这表明在这种情况下，数据的分析很可能是过确定的，即使用了过多的拟合参数，并且存在无限多种参数值的组合可以很好地拟合数据。

在此示例中获得如此大不确定性的另一个原因是，KV-CW 方程中的拟合参数彼此高度相关，因为它们在各种数学项中以模型原始参数 $n_0$、$N$、$R$ 和 $s$ 的组合形式出现。

此示例说明了报告最小二乘拟合过程中最佳拟合参数值的不确定性的重要性。

## 代码 9.2 使用 KV-CW 方程拟合 CW-IRSL 信号

```python
# 使用 KV-CW 方程对 KST4 长石 CW-IRSL 数据进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
from scipy.special import wrightomega
import warnings
data = np.loadtxt('KST4ph300IR.txt')
x_data,y_data=data[:,0][1:800], data[:,1][1:800]
y_data=y_data/max(y_data)
def KVCW(t, A,c,sprime):
    zCW=(1/c)-np.log(c)+sprime*t
    lam=wrightomega(zCW)
    CW=A/(lam+lam**2)
    return CW
def total_CW(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, cs ,sprimes=    inis[0:nPks], inis[nPks:2*nPks],
    inis[2*nPks:3*nPks]
    bgd=inis[-1]
    for i in range(nPks):
        u=u+KVCW(t,As[i],cs[i],sprimes[i])
    u=u+bgd
    return u
t = np.linspace(0, 200, 200)
nPks=1
A=[max(y_data)]*nPks
lowA, highA=[0.01*x for x in A], [200 for x in A]
c=[1]*nPks
lowc, highc= [0.001*x for x in c], [1e4*x for x in c]
sprime=[.1]*nPks
lowsprime, highsprime= [0.001*x for x in sprime],
[100*x for x in sprime]
bgd, lowbgd, highbgd=[.1,0,.15]
inis=A+c+sprime+[bgd]
lowbnds=lowA+lowc+lowsprime+[lowbgd]
highbnds=highA+highc+highsprime+[highbgd]
params, cov = optimize.curve_fit(total_CW,
x_data,y_data,p0=inis,bounds=(lowbnds,highbnds),maxfev=10000)
plt.scatter(x_data, y_data,c='r',label='KST4 feldspar CW-IRSL ')
plt.plot(x_data, total_CW(x_data,
*params),c='black',label='KV-CW equation',linewidth=1)
for i in range(0,nPks):
    CWi=KVCW(t, params[i],params[nPks+i], params[2*nPks+i])
    plt.plot(t,CWi)
plt.plot(t,[params[-1]]*len(t))
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('CW-IRSL [a.u.]')
plt.xlabel(r'Stimulation time [s]')
res=total_CW(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
print('FOM=',round(FOM,1),' %')
As=[round(x,2) for x in params[0:nPks]]
cs=[round(x,2) for x in params[nPks:2*nPks]]
sprimes=[round(x,2) for x in params[2*nPks:3*nPks]]
dAs=[round(np.sqrt(cov[x][x]),2) for x in range(nPks)]
dcs=[round(np.sqrt(cov[x][x]),2) for x in range(nPks,2*nPks)]
dsprimes=[round(np.sqrt(cov[x][x]),2) for x in range(2*nPks,3*nPks)]
bgd=round(params[-1],2)
myTable = PrettyTable([ "A (a.u.)","dA",
'c','dc','s (s^-1)','ds (s^-1)'])
myTable.add_row([As[0],dAs[0],cs[0],dcs[0],sprimes[0],
dsprimes[0]])
print(myTable)
plt.show()
```

```
FOM= 11.5  %
+-------------+------+------+------+------+----------+
| A (a.u.) | dA | c | dc | s (s^-1) | ds (s^-1) |
+-------------+------+------+------+------+----------+
| 200.0 | 140.93 | 0.08 | 0.03 | 1.18 | 0.4 |
+-------------+------+------+------+------+----------+
```

## 9.5 使用 MOK-CW 方程分析 CW-OSL/CW-IRSL 信号

在上一章中，我们看到了混合级动力学的 MOK-CW 方程：

> **用于 CW-OSL 信号 CCDA 的 MOK-CW 方程**

$$I(t) = \frac{A \exp \{s' t\}}{[\exp \{s' t\} - \alpha]^2}$$

(9.4)

使用此方程进行 CCDA 时的拟合参数是 OSL 过程的有效频率因子 $s'$（单位为 $s^{-1}$）、比例常数 $A$、无量纲 MOK 参数 $0 \le \alpha \le 1$，以及恒定的实验背景 $bgd$（如果需要）。

代码 9.3 展示了对 Pagonis 等人 [1] 中相同的 CW-IRSL 数据进行分析的结果，将其分解为一个 MOK-CW 分量加上一个恒定背景。此处未显示图形输出，因为它与图 9.3 相同。

此分析结果显示频率因子 $s' = 0.006 \pm 0.003 \text{ s}^{-1}$，$\alpha = 0.93 \pm 0.03$，比例因子 $A = 0.005 \pm 0.005$，恒定背景 $bgd = 0.02$。$\alpha$ 的值非常接近 1，这是二级动力学的值。在此示例中，CW-OSL 信号的形状可以用二级动力学来描述。我们还注意到比例因子的不确定性非常大，与参数 $A$ 的量级相同。

在这种情况下，$FOM = 10.9\%$ 的值表明该拟合可以被认为是合理的，但通过使用更多分量来分析数据，可能可以改进拟合。

结论是，使用 MOK-CW 方程分析此数据是有问题的。即使可以尝试使用多个分量，或者尝试修改拟合参数的边界，数据很可能是过确定的，并且存在无限多种参数值组合可以很好地拟合数据。

这个例子再次表明，除了 FOM 值之外，报告最佳拟合参数值的不确定性的重要性，并且要使用*这两个*标准（参数不确定性和 FOM）来判断拟合的优劣。

## 代码 9.3 使用 MOK-CW 方程拟合 CW-IRSL 信号

```python
# KST4 CW-IRSL deconvolution with MOK-CW equation
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('KST4ph300IR.txt')
x_data,y_data=data[:,0][1:800], data[:,1][1:800]
y_data=y_data/max(y_data)
def MOKCW(t, A,b,sprime, bgd):
    F=np.exp(sprime*t)
    ITL=A*F/((F-b)**2)
    return ITL
def total_CW(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, bs ,sprimes=inis[0:nPks], inis[nPks:2*nPks], inis[2*nPks:3*nPks]
    bgd=inis[-1]
    for i in range(nPks):
        u=u+MOKCW(t,As[i],bs[i],sprimes[i],bgd)
    ubgd=bgd
    u=u+ubgd
    return u
P=int(max(x_data))
t = np.linspace(0, P, P)
nPks=1
A=[max(y_data)/2]*nPks
lowA, highA=[0.01*x for x in A], [2*x for x in A]
b=[0.1]*nPks
lowb, highb= [0.001 for x in b], [1 for x in b]
sprime=[.01]*nPks
lowsprime, highsprime= [1e-4 for x in sprime], [1e4 for x in sprime]
bgd=.01
lowbgd,highbgd=0,.3
inis=A+b+sprime+[bgd]
lowbnds=lowA+lowb+lowsprime+[lowbgd]
highbnds=highA+highb+highsprime+[highbgd]
params, cov = optimize.curve_fit(total_CW, x_data,y_data,p0=inis,bounds=(lowbnds,highbnds),maxfev=10000)
res=total_CW(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
bgd=params[-1]
As=[round(x,3) for x in params[0:nPks]]
cs=[round(x,3) for x in params[nPks:2*nPks]]
sprime=[round(x,3) for x in params[2*nPks:3*nPks]]
dAs=[round(np.sqrt(cov[x][x]),3) for x in range(nPks)]
dcs=[round(np.sqrt(cov[x][x]),3) for x in range(nPks,2*nPks)]
dsprime=[round(np.sqrt(cov[x][x]),3) for x in range(2*nPks,3*nPks)]
myTable = PrettyTable([ "A (a.u.)", "dA (a.u.)", 'alpha','dalpha','s\' (s^-1)',"ds'"])
myTable.add_row([As[0],dAs[0],cs[0],dcs[0],sprime[0],dsprime[0]])
print('FOM %=',FOM)
print(myTable)
```

```
FOM %= 10.86
+---------------------------------------+
| A (a.u.) | dA (a.u) | alpha | dalpha | s' (s^-1) | ds' |
+---------------------------------------+
| 0.005 | 0.005 | 0.934 | 0.035 | 0.006 | 0.003 |
+---------------------------------------+
```

## 9.6 使用 GOK-CW 方程分析 CW-OSL 信号

在上一章中，我们看到了用于分析 CW-OSL 信号的经验 GOK-CW 方程：

> **用于 CW-OSL 信号 CCDA 的 GOK-CW 方程**

$$I(t) = A \left[ 1 + (b - 1) s' t \right]^{-b/(b-1)}$$

(9.5)

此方程中的拟合参数是 OSL 过程的有效速率常数 $s'$（单位为 $s^{-1}$）、比例常数 $A$、无量纲 GOK 参数 $1 \le b \le 2$，以及恒定的实验背景 $bgd$（如果需要）。

代码 9.4 展示了对 Pagonis 等人 [1] 中的 CW-IRSL 曲线进行分析的结果，将其分解为一个 GOK-CW 分量加上一个恒定背景。此处未显示图形输出，因为它与图 9.3 相同。

请注意，在此示例中，我们没有为参数值设置下限和上限，而只是在参数 `inis` 中提供了起始值。代码 9.4 的结果显示频率因子 $s' = 0.0740 \pm 0.0003 \text{ s}^{-1}$，$b = 2.83 \pm 0.02$，比例因子 $A = 1.220 \pm 0.002$，恒定背景 $bgd = 0.004$。在这种情况下，$FOM = 4.1\%$ 的值表明该拟合被认为是可接受的，并且 CW-IRSL 曲线的形状再次接近二级动力学。然而，人们立即注意到拟合参数不确定性的量级是*合理的*，而在上一节中使用 MOK-CW 方程时的不确定性非常大。

结论是，使用 GOK-CW 方程分析此数据集比使用 KV-CW 和 MOK-CW 方程问题更少。然而，GOK-CW 方程中的参数可能没有任何直接的物理意义，而 KV-CW 和 MOK-CW 方程中的参数在相应的 GOT 和 MOK 模型中具有明确定义的物理意义。例如，在代码 9.4 中获得的 GOK 参数值为 $b = 2.83 \pm 0.02$，这超出了预期的 $1 < b < 2$ 范围。虽然这是对数据的良好拟合，但我们无法为 $b = 2.38$ 的值赋予任何明确的物理意义。

## 代码 9.4 使用 GOK-CW 方程拟合 CW-OSL 信号

```python
# KST4 deconvolution of CW-IRSL with GOK-CW equation
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('KST4ph300IR.txt')
x_data,y_data=data[:,0][1:800], data[:,1][1:800]
y_data=y_data/max(y_data)
def GOKCW(t, A,b,sprime, bgd):
    ITL=A*(1+sprime*(b-1)*t)**(-b/(b-1))
    return ITL
def total_CW(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, bs ,sprimes=inis[0:nPks], inis[nPks:2*nPks], inis[2*nPks:3*nPks]
    bgd=inis[-1]
    for i in range(nPks):
        u=u+GOKCW(t,As[i],bs[i],sprimes[i],bgd)
    ubgd=bgd
    u=u+ubgd
    return u
P=int(max(x_data))
t = np.linspace(0, P,P)
nPks=1
inis=[1,1.5,,.1,.01]
params, cov = optimize.curve_fit(total_CW, x_data,y_data,p0=inis,maxfev=10000)
bgd=params[-1]
res=total_CW(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
print('FOM=',FOM)
As=[round(x,2) for x in params[0:nPks]]
bs=[round(x,2) for x in params[nPks:2*nPks]]
sprime=[round(x,3) for x in params[2*nPks:3*nPks]]
bgd=round(params[-1],3)
dAs=[round(np.sqrt(cov[x][x]),3) for x in range(nPks)]
dbs=[round(np.sqrt(cov[x][x]),3) for x in range(nPks,2*nPks)]
dsprime=[round(np.sqrt(cov[x][x]),4) for x in range(2*nPks,3*nPks)]
myTable = PrettyTable([ "A (a.u.)","dA (a.u)",'b','db',"s' (s^-1)","ds'"])
myTable.add_row([As[0],dAs[0],bs[0],dbs[0],sprime[0],dsprime[0]])
print(myTable)
```

```
FOM= 4.07
+-------------+-------------+------+------+-----------+--------+
|   A (a.u.)  |  dA (a.u)   |  b   |  db  | s' (s^-1) |   ds'  |
+-------------+-------------+------+------+-----------+--------+
|     1.22    |    0.002    | 2.83 | 0.02 |   0.074   | 0.0003 |
+-------------+-------------+------+------+-----------+--------+
```

## 9.7 使用 KP-CW 方程分析 CW-OSL 信号

正如本章开头所提到的，不能假设 CW-OSL 信号（用蓝色 LED 测量）是由离域跃迁引起的，而 CW-IRSL 信号（用红外 LED 测量）是由局域跃迁引起的。在本节中，我们分析与前面章节*相同*的实验数据，但现在我们使用*局域*跃迁 KP-CW 方程。

在上一章中，我们看到了 EST 模型的 KP-CW 方程：

> **用于 CW-IRSL 信号 CCDA 的 KP-CW 方程（*c* > 0）**

$$I(t) = \frac{A F(t)^2 e^{-\rho' (F(t))^3}}{1 + s' t}$$ (9.6)

$$F(t) = \ln\left(1 + s' t\right)$$ (9.7)

拟合参数是 OSL 过程的有效频率因子 *s'*（单位为 s$^{-1}$）、比例常数 *A*，以及无量纲受主密度 *ρ'*。

具有一个KP-CW分量和恒定背景的最小二乘拟合结果如图9.4和代码9.5所示。本例中的最佳拟合值为有效频率因子 s' = 5.94 ± 0.04 s⁻¹ 和 ρ' = 0.00763 ± 0.00005。

结论是，KP-TL方程可以用最少三个拟合参数来分析这组实验数据。

请注意之前提到的一个实际细节：解析的KP-CW方程（9.6）在时间 t = 0 时给出的强度为零，即 I(0) = 0，这是一个非物理的数学结果。因此，包含实验数据的文件必须从某个 t > 0 的值开始（例如从时间 t = 1 s 开始），而不是从时间 t = 0 开始。这是拟合过程能够正确工作的必要条件。

## 代码9.5 使用KP-CW方程拟合CW-IRSL信号

```python
# 使用KP-CW方程拟合CW-IRSL数据
from scipy import optimize
from sympy import *
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('KST4ph300IR.txt')
x_data,y_data=data[:,0][1:800], data[:,1][1:800]
y_data=y_data/max(y_data)
plt.subplot(2,1, 1)
def test_func(x, imax_fit,rho_fit, A_fit,bgd_fit):
    return imax_fit*np.exp (-rho_fit*(np.log(1 + A_fit*x))\n    ** 3.0)*(np.log(1+A_fit*x)**2.0)/(1+x*A_fit)+bgd_fit
params, cov = optimize.curve_fit(test_func,\nx_data, y_data)
drho= round(np.sqrt(cov[1][1]),5)
dA = round(np.sqrt(cov[2][2]),2)
dimax = round(np.sqrt(cov[0][2]),2)
plt.scatter(np.log(x_data), y_data, label='Experiment')
plt.plot(np.log(x_data), test_func(x_data, *params[0:4]),\n         label='KP-CW equation')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('CW-IRSL signal [a.u.]')
plt.xlabel('ln(Time)')
# plt.text(2, 7000,'KST4 feldspar')
plt.subplot(2,1, 2)
plt.plot(np.log(x_data),test_func(x_data, *params[0:4])-\ny_data,"o",label='Residuals')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_278_0.png)

图9.4 使用一个分量加恒定背景的KP-CW方程拟合CW-IRSL信号的示例。CW-IRSL数据来自新辐照的长石样品KST4的等分试样（Pagonis等 [1]）

```python
plt.ylabel('Residuals')
plt.xlabel('ln(Time)')
plt.ylim(-.1,.1)
plt.tight_layout()
imax,rho, A, bgd=int(params[0]),round(params[1],5),\nround(params[2],2),round(params[-1],3)
res=test_func(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable=PrettyTable(["A",'dA', "rho", "d(rho)", "s'(s^-1)","ds'",'bgd',"FOM"])
myTable.add_row([imax,drho, A, dA,bgd,FOM])
print(myTable)
plt.show()
```

| A | dA | rho | d(rho) | s'(s^-1) | ds' | bgd | FOM |
|---|---|---|---|---|---|---|---|
| 1 | 0.01 | 0.00763 | 6e-05 | 5.94 | 0.04 | 0.005 | 5.1 |

在本章的剩余部分，我们将使用前一章看到的各种解析方程来分析实验性的LM-IRSL数据。表9.2总结了用于LM-OSL和LM-IRSL信号CCDA的解析方程。

## 9.8 使用FOK-LM方程分析LM-OSL信号

在前一章中，我们看到LM-OSL数据的一阶拟合模型是FOK-LM方程（Bulur [2]）：

> **用于LM-OSL信号CCDA的FOK-LM方程**

$$I(t) = A \frac{t}{P} e^{-\lambda t^2 / (2P)}$$

(9.8)

这里的拟合参数是比例因子 $A$（任意单位）和退陷速率 $\lambda$（$s^{-1}$），或者等效的衰减时间 $\tau = 1/\lambda$（$s^{-1}$）。

代码9.6分析了图9.5中重要的剂量测定材料CaF$_2$:N（见Kitis等 [3]）的典型LM-OSL实验结果。三个FOK-LM分量加上一个线性增加的背景为该数据提供了令人满意的拟合。该代码还评估了每个分量对曲线下面积的贡献百分比。

在此示例（以及本章的大多数示例）中，背景参数是从实验数据的最后一个点估算的，对应代码行 `bgd=y_data[-1]`。代码9.6的结果是三个一阶LM-OSL分量，其衰减常数分别为 $\tau_1 = 11 \pm 1$ s、$\tau_2 = 79 \pm 7$ s 和 $\tau_3 = 0.55 \pm 0.02$ s，对应的面积百分比为：三个LM-OSL分量分别为25%、25%和43%，线性增加的背景为7%。

## 代码9.6 三组分LM-OSL信号分析

```python
# 三组分LM-OSL信号分析
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('CaF2LMOSL.txt')
x_data,y_data = data[:, 0], data[:, 1]
def LM(x,N,tau):
    u=np.abs(N)*(x/P)*(np.exp(-(x**2.0)\n    /(2*P*abs(tau))))
    return u
def total_FOKLM(x, *inis):
    u=np.array([0 for i in range(len(x_data))])
    Ns, taus =    inis[0:nPks], inis[nPks:2*nPks]
    for i in range(nPks):
        u=u+LM(x,Ns[i],taus[i])
    u=u+bgd*x/P
    return u

nPks= 3
P=int(max(x_data))
t=np.linspace(0,P,P)
inis=[1400,1,800,.1,500,.01]
bgd=y_data[-1]
params,cov =optimize.curve_fit(total_FOKLM,x_data,\ny_data,p0=inis)
params, cov = optimize.curve_fit(total_FOKLM,\nx_data,y_data,p0=inis,maxfev=10000)
plt.scatter(x_data, y_data,c='r',label=r'CaF$_2$:Mn  LM-OSL')
plt.plot(x_data, total_FOKLM(x_data,
*params),c='black',label='Original FOK-LM eqt',linewidth=1)
totalArea=sum(total_FOKLM(x_data, *params))
sums,pc=[0]*nPks, [0]*nPks
for i in range(0,nPks):
    FOKLMi=LM(x_data, params[i],params[nPks+i])
    sums[i]=np.sum(FOKLMi)
    plt.plot(x_data,FOKLMi)
plt.plot(t,bgd*t/P)
for j in range(nPks):
    pc[j]=round(100*sums[j]/totalArea,1)
pcbgd=round(100*sum(bgd*x_data/P)/totalArea)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('LM-OSL [a.u.]')
plt.xlabel(r'Stimulation time [s]')
res=total_FOKLM(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),1)
print('FOM=',FOM,' %')
plt.show()
Ns=[round(x,1) for x in params[0:nPks]]
taus=[round(x,2) for x in params[nPks:2*nPks]]
dN=[round(np.sqrt(cov[x][x]),1) for x in range(3)]
dtaus=[round(np.sqrt(cov[x][x]),2) for x in range(3,6)]
myTable = PrettyTable([ "N (a.u.)","dN (a.u)",\'tau (s)'","dtau (s)","Area [%]"])
for j in range(nPks):
    myTable.add_row(([Ns[j],dN[j],taus[j],dtaus[j],pc[j]]))
myTable.add_row(['','','','','bgd='+str(pcbgd)+'%'])
print(myTable)
```

FOM= 5.2 %

| N (a.u.) | dN (a.u) | tau (s) | dtau (s) | Area [%] |
|---|---|---|---|---|
| 7999.8 | 497.8 | 11.58 | 1.29 | 24.9 |
| 2446.1 | 313.4 | 79.06 | 7.63 | 24.8 |
| 82081.2 | 1753.6 | 0.55 | 0.02 | 43.4 |
| | | | | bgd=7.0% |

![](img/6c9bb36e5edd70ac8a86661c479d11aa_281_0.png)

图9.5 使用三个一阶分量分析剂量测定材料CaF2:N的LM-OSL信号示例（Kitis等 [3]）

在这个来自CaF2:Mn的第一个示例中，从LM-OSL信号的形状可以明显看出需要多个分量来拟合数据。在接下来的几节中，我们将看一个实验数据的例子，对于该数据，需要多少个分量进行CCDA并不明显。我们将用不同的方法分析同一组数据，并说明在分析实验性LM-OSL或LM-IRSL数据时可能出现的歧义。

如前所述，Kitis和Pagonis [4] 指出了TL和OSL解卷积分析之间的一个主要区别。一旦在实验OSL曲线中找到最大LM-OSL强度的时间 $t_m$，那么完整的单个OSL曲线就可以在复合LM-OSL曲线中被识别出来。这个简单的特性对于CCDA非常重要，因为对于每个给定的时间 $t_m$，只有一个且仅有一个对应的LM-OSL峰。这与TL峰的相应特性形成对比，在TL中，每个峰最大温度 $T_m$ 对应于具有不同动力学参数（$E$, $s$）的无限多个可能的TL峰。几位研究人员（Singarayer和Bailey [5]，Jain等 [6]，Kitis等 [7]）研究了LM-OSL解卷积技术在分析用于测年应用的石英LM-OSL曲线方面的有用性。

## 9.9 使用变换后的FOK-LM方程分析LM-IRSL信号

在上一章中，我们看到了用于LM-OSL信号CCDA的以下变换后的FOK-LM方程：

> **用于LM-OSL信号CCDA的变换后FOK-LM方程**

$$I(t) = 1.6487 I_m \frac{t}{t_m} \exp \left[ -\frac{t^2}{2t_m^2} \right]$$

(9.9)

其中 $t_m$ (s) 是LM-IRSL信号达到最大值的时间，$I_m$ (a.u.) 是该分量的最大高度。

代码9.7分析了Bulur和Göksu [8]的一个LM-IRSL实验结果。这些作者进行了一系列实验，研究在LM-IRSL实验中增加激发温度的影响。他们使用基于离域跃迁模型的FOK-LM和GOK-LM方程分析了他们的LM-IRSL信号。我们将在此遵循相同的流程，但我们将使用*同时*基于局域和离域跃迁模型来拟合同一组数据。

在代码9.7中，用户指定了两个动力学参数的估计起始值、峰形LM-IRSL信号的最大值 ($I_m$)，以及这些最大值在水平时间轴上的位置 ($t_m$)。拟合过程的结果如图9.6所示。

代码9.7的结果是两个分量的最大强度时间 $t_{m1} = 93.3 \pm 0.8$ s 和 $t_{m2} = 47.1 \pm 0.5$ s，以及相应的最大高度 $I_{m1} = 0.56 \pm 0.01$ 和 $I_{m2} = 0.52 \pm 0.01$ (a.u.)。

## 代码9.7 使用FOK-LM方程分析双分量LM-OSL信号

```python
#Analysis of 2-component LM-OSL signal using FOK-LM eqt
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('K120.txt')
x_data,y_data = data[:, 0], data[:, 1]
y_data =y_data/max(y_data)
def LM(x_data,N,xmax) :
    u=1.6487*np.abs(N)*(x_data/abs(xmax))*(np.exp(-(x_data**2)/(2*xmax**2)))
    return u
def total_FOKLM(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    Ns, xmaxs =    inis[0:nPks], inis[nPks:2*nPks]
    for i in range(nPks):
        u=u+LM(t,Ns[i],xmaxs[i])
    u=u+bgd*t/P
    return u
nPks= 2
P=int(max(x_data))
t=np.linspace(0,P,P)
inis=[50,3,100,1]
bgd=y_data[-1]
params,cov =optimize.curve_fit(total_FOKLM,x_data,y_data,p0=inis)
params, cov = optimize.curve_fit(total_FOKLM,x_data,y_data,p0=inis,maxfev=10000)
plt.scatter(x_data, y_data,c='r',label=r'LM-IRSL')
plt.plot(x_data, total_FOKLM(x_data,*params),c='black',label='Transformed FOK-LM eqt',linewidth=1)
plt.plot(t,bgd*t/P)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('LM-IRSL [a.u.]')
plt.xlabel(r'Stimulation time [s]')
for i in range(0,nPks):
    FOKLMi=LM(x_data, params[i],params[nPks+i])
    plt.plot(x_data,FOKLMi)
res=total_FOKLM(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),1)
print('FOM=',FOM,' %')
plt.show()
Ns=[round(x,2) for x in params[0:nPks]]
xmaxs=[round(abs(x),2) for x in params[nPks:2*nPks]]
dN=[round(np.sqrt(cov[x][x]),2) for x in range(nPks)]
dxmaxs=[round(np.sqrt(cov[x][x]),2) for x in  range(nPks,2*nPks)]
myTable = PrettyTable([ "Im (a.u.)","dIm (a.u.)",'tm (s)','dtm (s)'])
for j in range(nPks):
    myTable.add_row([Ns[j],dN[j],xmaxs[j],dxmaxs[j]])
print(myTable)
```

```
FOM= 1.5  %
+-----------+-----------+---------+-----------+
| Im (a.u.) | dIm (a.u.) | tm (s) | dtm (s) |
+-----------+-----------+---------+-----------+
|    0.56   |    0.01   |  93.33  |    0.83   |
|    0.52   |    0.01   |  47.14  |    0.5    |
+-----------+-----------+---------+-----------+
```

**图9.6** 使用变换后的FOK-LM方程分析来自钾长石的LM-IRSL信号的示例，该信号包含两个一级分量和一个线性增长的背景。实验细节请参见Bulur和Göksu [8]。

## 9.10 使用KV-LM方程分析LM-OSL信号

在上一章中，我们介绍了用于LM-OSL信号CCDA的*KV-LM方程*：

> **用于LM-OSL信号CCDA的KV-LM解析方程**

$$I(t) = A t \frac{1}{W[e^z] + W[e^z]^2}$$ (9.10)

$$z = \frac{1}{c} - \ln(c) + \frac{s' t^2}{2P}$$ (9.11)

此KV-LM方程中的拟合参数是比例因子 $A$、频率因子 $s'$ ($s^{-1}$) 和无量纲常数 $c > 0$。代码9.8应用于上一节研究的同一组实验数据，该数据来自Bulur和Göksu [8]的原始论文。

在此示例中，我们同样不对最佳拟合参数设置任何边界，仅为参数提供起始值。图9.7中获得的最佳拟合参数为 $A = 2.4 \pm 1.0$，$s' = 0.54 \pm 0.11$ ($s^{-1}$)，无量纲常数 $c = 0.11 \pm 0.03$，FOM = 1.3%。

## 代码9.8 使用KV-LM方程拟合LM-OSL信号

```python
# LM-OSL deconvolution with KV-LM equation plus background
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
from scipy.special import wrightomega
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('K120.txt')
x_data,y_data = data[:, 0], data[:, 1]
y_data=y_data/max(y_data)
def KVLMOSL(t, A,c,sprime):
    zLMOSL=(1/c)-np.log(c)+sprime*t**2/(2*P)
    lam=wrightomega(zLMOSL)
    LMOSL=A*t/(lam+lam**2)
    return LMOSL
def total_LMOSL(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, cs ,sprimes=inis[0:nPks], inis[nPks:2*nPks],    inis[2*nPks:3*nPks]
    for i in range(nPks):
        u=u+KVLMOSL(t,As[i],cs[i],sprimes[i])
    ubgd=bgd*t/300
    u=u+ubgd
    return u
P=int(max(x_data))
nPks=1
t = np.linspace(0, P, P)
bgd=y_data[-1]-.07       # adjusted parameter for better fit
inis=[1,.1,1e-4]
params, cov = optimize.curve_fit(total_LMOSL,x_data,y_data,p0=inis,maxfev=10000)
plt.scatter(x_data, y_data,c='r',label=r'LM-IRSL')
plt.plot(x_data, total_LMOSL(x_data, *params),c='black',label='KV-LM equation',linewidth=1)
plt.plot(t,bgd*t/P)
plt.plot(t,KVLMOSL(t,*params))
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('LM-IRSL [a.u.]')
plt.xlabel(r'Stimulation time [s]')
res=total_LMOSL(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
print('FOM=',FOM, '%')
As=[round(x,3) for x in params[0:nPks]]
cs=[round(x,2) for x in params[nPks:2*nPks]]
sprimes=[round(x,4) for x in params[2*nPks:3*nPks]]
dAs=[round(np.sqrt(cov[x][x]),2) for x in range(nPks)]
dcs=[round(np.sqrt(cov[x][x]),2) for x in range(nPks,2*nPks)]
dsprimes=[round(np.sqrt(cov[x][x]),5) for x in range(2*nPks,3*nPks)]
myTable = PrettyTable([ "A (a.u.)","dA",'c','dc','s (s^-1)','ds'])
myTable.add_row([As[0],dAs[0],cs[0],dcs[0],sprimes[0],dsprimes[0]])
print(myTable)
plt.show()
```

```
FOM= 1.28 %
+----------+------+------+------+------+--------+
| A (a.u.) |  dA  |  c   |  dc  | s (s^-1) |   ds   |
+----------+------+------+------+------+--------+
|  2.467   | 1.09 | 0.11 | 0.03 | 0.5401 | 0.11252 |
+----------+------+------+------+------+--------+
```

**图9.7** 使用KV-LM方程 (9.10) 分析来自钾长石的单分量LM-IRSL信号的示例，加上一个线性增长的背景。实验细节请参见Bulur和Göksu [8]。

## 9.11 使用MOK-LM方程分析LM-OSL信号

在上一章中，我们看到了用于LM-OSL信号CCDA的MOK-LM方程：

> **用于LM-OSL信号CCDA的MOK-LM方程**

$$I(t) = A t \frac{\exp \left\{ s' \frac{t^2}{2P} \right\}}{\left[ \exp \left\{ s' \frac{t^2}{2P} \right\} - \alpha \right]^2}$$

(9.12)

拟合参数是OSL过程的有效频率因子 $s'$ (单位 $s^{-1}$)、比例常数 $A$、无量纲MOK参数 $0 < \alpha < 1$ 以及恒定的实验背景 $bgd$ (如果需要)。

代码9.9展示了使用一个MOK-LM分量加上恒定背景分析来自Bulur和Göksu [8]的同一组LM-IRSL数据的结果。

此分析结果显示频率因子 $s' = 0.024 \pm 0.001 \text{ s}^{-1}$，$\alpha = 0.63 \pm 0.01$，比例因子 $A = 1.13 \pm 0.06$。$\alpha$ 的值表明其动力学级数介于一级和二级动力学之间。在此示例中，$FOM = 1.4\%$。此处未显示图形输出，因为它与图9.7基本相同。

## 代码9.9 使用MOK-LM方程对长石进行CCDA

```python
# Deconvolution with MOK-LM equation, fixed bgd
from scipy import optimize
import numpy as np
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('K120.txt')
x_data,y_data = data[:, 0], data[:, 1]
y_data=y_data/max(y_data)
def MOKLM(t, A,b,sprime):
    F=np.exp(sprime*t**2/(2*P))
    LM=A*t/P*F/((F-b)**2)
    LM=LM+bgd*t/P
```

## 9.12 使用变换后的 MOK-LM 方程分析 LM-OSL 信号

在上一章中，我们看到 Kitis 等人 [9] 推导出了以下变换形式的 MOK-LM 方程：

> **用于 LM-OSL 信号 CCDA 的变换 MOK-LM 方程**

$$I(t) = I_m \frac{t}{t_m} \left[ \frac{F_m - \alpha}{F(t) - \alpha} \right]^2 \frac{F(t)}{F_m}$$ (9.13)

$$F(t) = \exp \left\{ \frac{1}{2} \frac{t^2}{t_m^2} \frac{F_m - \alpha}{F_m + \alpha} \right\}$$ (9.14)

$$F_m = 1.6476 - 1.0012\alpha + 0.357\alpha^2$$ (9.15)

该方程中的拟合参数是无量纲的 MOK 参数 $0 < \alpha < 1$。为了获得最大的灵活性，$t_m$ 和 $I_m$ 的值也可以作为最佳拟合参数处理。

代码 9.10 展示了使用一个 MOK-CW 分量加上一个恒定背景，对 Bulur 和 Göksu [8] 的相同 LM-IRSL 数据进行分析的结果。

分析结果为 $\alpha = 0.63 \pm 0.01$，最大振幅 $I_m = 0.965 \pm 0.002$，$t_m = 59.9 \pm 0.2$ s。$\alpha$ 的值与上一节使用原始 MOK-LM 方程获得的值一致。在这种情况下，$FOM$ 值为 $1.4\%$。图形输出再次未显示，因为它与图 9.7 基本相同。

### 代码 9.10 使用变换 MOK-LM 方程进行 CCDA

```python
# 使用变换 MOK-LM 方程进行反卷积，固定背景
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('K120.txt')
x_data,y_data = data[:, 0], data[:, 1]
y_data=y_data/max(y_data)
# 此代码中的 b 代表 MOK 参数 alpha
def MOKLM(t, Imax,b,tmax):
    Fm=1.6476-1.0012*b+0.357*b**2
    F=np.exp(((t/tmax)**2*(Fm-b)/(2*(Fm+b))))
    LM=Imax*t/tmax*(((Fm-b)/(F-b))**2)*F/Fm
    LM=LM+bgd*t/P
    return LM
P=int(max(x_data))
t = np.linspace(0, P, P)
bgd=y_data[-1]
inis=[Imax,b,tmax]=[1, .8, 60]
params, cov = optimize.curve_fit(MOKLM,
    x_data,y_data,p0=inis,maxfev=10000)
res=MOKLM(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
print('FOM=',FOM, ' %')
[Imaxs,cs,tmaxs]= [round(params[x],3) for x in range(3)]
[dImaxs,dcs,dtmaxs]= [round(np.sqrt(cov[x][x]),3) for x in
    range(3)]
myTable = PrettyTable([ "Im (a.u.)","dIm",
    'alpha','dalpha','tm (s)','dtm'])
myTable.add_row([Imaxs,dImaxs,cs,dcs,tmaxs,dtmaxs])
print(myTable)
```

```
FOM= 1.44  %
+-----------------------------------------------+
| Im (a.u.) | dIm | alpha | dalpha | tm (s) | dtm |
+-----------------------------------------------+
| 0.965 | 0.002 | 0.633 | 0.011 | 59.86 | 0.192 |
+-----------------------------------------------+
```

## 9.13 使用 GOK-LM 方程分析 LM-OSL 信号

在上一章中，我们看到了以下可用于 LM-OSL 信号 CCDA 的 GOK-LM 方程：

> **用于 LM-OSL 信号 CCDA 的 GOK-LM 方程**

$$I(t) = A \, t \left[ 1 + (b - 1) \, s' \, \frac{t^2}{2P} \right]^{-b/(b-1)}$$ (9.16)

拟合参数是 OSL 过程的有效速率常数 $s'$（单位为 $s^{-1}$）、比例常数 $A$ 以及无量纲的 GOK 参数 $1 \le b \le 2$。

代码 9.11 展示了使用一个 GOK-LM 分量加上一个恒定背景，对 Bulur 和 Göksu [8] 的 LM-IRSL 曲线进行分析的结果。图形输出再次未显示，因为它与图 9.7 基本相同。

代码 9.11 的分析结果显示频率因子 $s' = 0.0620 \pm 0.0005 \, s^{-1}$，$b = 1.60 \pm 0.03$，比例因子 $A = 0.0280 \pm 0.0002$。在这种情况下，$FOM$ 值为 $2.5 \%$，表明该拟合可以被认为是可接受的，并且 CW-OSL 曲线的形状再次偏离一级或二级动力学。拟合参数的不确定度大小是合理的。

结论是，使用 GOK-LM 方程分析此数据集与使用 MOK-LM 方程是一致的。

### 代码 9.11 使用 GOK-LM 方程拟合 LM-OSL 信号

```python
# 使用原始 GOK-LM 方程进行 LM-OSL 反卷积
# 使用 GOK-LM 方程进行反卷积，固定背景
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('K120.txt')
x_data,y_data = data[:, 0], data[:, 1]
y_data=y_data/max(y_data)
def GOKLM(t, A,b,sprime):
    LM=A*t*(1+(b-1)*sprime*t**2/(2*P))**(-b/(b-1))
    LM=LM+bgd*t/P
    return LM
P=int(max(x_data))
t = np.linspace(0, P, P)
inis=[A,b,sprime]=[.5, 1.5, 1e-4]
bgd=y_data[-1]
params, cov = optimize.curve_fit(GOKLM,
    x_data,y_data,p0=inis,maxfev=10000)
res=GOKLM(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
print('FOM=',FOM,' %')
[As,cs,sprimes]= [round(params[x],3) for x in range(3)]
[dAs,dcs,dsprimes]= [round(np.sqrt(cov[x][x]),4)
    for x in range(3)]
myTable = PrettyTable([ "A (a.u.)","dA",
    'b','db','s (s^-1)','ds'])
myTable.add_row([As,dAs,cs,dcs,sprimes,dsprimes])
print(myTable)
```

```
FOM= 2.46  %
+------------+--------+------+--------+-----------+--------+
| A (a.u.) |    dA    |   b   |    db    | s (s^-1) |    ds    |
+------------+--------+------+--------+-----------+--------+
|    0.028    | 0.0002 | 1.603 | 0.0267 |    0.062    | 0.0005 |
+------------+--------+------+--------+-----------+--------+
```

## 9.14 使用变换后的 GOK-LM 方程分析 LM-OSL 信号

Kitis 和 Pagonis [4] 将用于热释光（TL）的 CGCD 程序应用于峰形 LM-OSL 复合曲线。这些作者研究了峰形 LM-OSL 曲线的几何特征和对称因子，并指出了热释光和光释光反卷积分析之间的异同。他们还研究了一级和通用级峰，并识别出缓慢变化的伪常数的存在，这些伪常数可用于推导 OSL 的光学截面表达式。与热释光的情况非常类似，为通用级动力学分析推导出了以下表达式：

> 用于 LM-OSL 信号 CCDA 的变换 GOK-LM 方程

$$I(t) = I_m \frac{t}{t_m} \left[ \frac{b-1}{2b} \frac{t^2}{t_m^2} + \frac{b+1}{2b} \right]^{b/(1-b)}$$ (9.17)

在此表达式中，$t$ 是时间（秒），$t_m$ 是最大 LM-OSL 强度 $I_m$ 出现的时间，$b$ 是 OSL 过程的动力学级数。为了获得最大的灵活性，$t_m$ 和 $I_m$ 的值也可以作为最佳拟合参数处理，如下面的示例所示。

代码 9.12 展示了使用一个 GOK-LM 分量加上一个背景，对 Bulur 和 Göksu [8] 的相同 LM-IRSL 数据进行分析的结果。分析结果为 $b = 1.60 \pm 0.03$，最大振幅 $I_m = 0.972 \pm 0.004$，$t_m = 60.5 \pm 0.3$。$b$ 的值与上一节使用原始 GOK-LM 方程获得的值一致。在这种情况下，$FOM$ 值为 $2.5\%$。图形输出再次未显示，因为它与图 9.7 基本相同。

### 代码 9.12 使用变换 GOK-LM 方程进行 CCDA

```python
# 使用变换 GOK-LM 方程加上背景进行反卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
```

## 9.14 使用变换后的GOK-LM方程分析LM-OSL信号

```python
data = np.loadtxt('K120.txt')
x_data, y_data = data[:, 0], data[:, 1]
y_data = y_data / max(y_data)

def GOKLM(t, Imax, b, tmax):
    LM = Imax * t / tmax * (((b - 1) / b) * (t**2 / (tmax**2)) / 2 + (b + 1) / (2 * b))**(b / (1 - b))
    LM = LM + bgd * t / P
    return LM

P = int(max(x_data))
t = np.linspace(0, P, P)
bgd = y_data[-1]
inis = [Imax, b, tmax] = [1, 1.5, 60]
params, cov = optimize.curve_fit(GOKLM, x_data, y_data, p0=inis, maxfev=10000)
res = GOKLM(x_data, *params) - y_data
FOM = round(100 * np.sum(abs(res)) / np.sum(y_data), 2)
print('FOM=', FOM, ' %')
[Imaxs, cs, tmaxs] = [round(params[x], 3) for x in range(3)]
[dImaxs, dcs, dtmaxs] = [round(np.sqrt(cov[x][x]), 3) for x in range(3)]
myTable = PrettyTable(["Im (a.u.)", "dIm", 'b', 'db', 'tm (s)', 'dtm'])
myTable.add_row([Imaxs, dImaxs, cs, dcs, tmaxs, dtmaxs])
print(myTable)
```

```
FOM= 2.46  %
+----------+-------+-------+-------+---------+-------+
| Im (a.u.) |  dIm  |   b   |   db  | tm (s)  |  dtm  |
+----------+-------+-------+-------+---------+-------+
|   0.972  | 0.004 | 1.603 | 0.027 |  60.522 | 0.327 |
+----------+-------+-------+-------+---------+-------+
```

## 9.15 使用KP-LM方程对LM-IRSL信号进行CCDA分析

在上一章中，我们看到了用于LM信号CCDA分析的KP-LM方程，该方程基于局域化EST模型：

> **用于LM信号CCDA分析的KP-LM方程**

$$I(t) = \frac{A \ F(t)^2 \ e^{-\rho' (F(t))^3}}{1 + s' t^2 / (2P)}$$ (9.18)

$$F(t) = \ln \left[ 1 + s' t^2 / (2P) \right]$$ (9.19)

其参数为比例因子 $A$、有效频率 $s'$（单位：s$^{-1}$）和无量纲受主密度 $\rho'$。

结果如代码9.13和图9.8所示，使用了两个KP-LM分量且无背景项，对钾长石样品的LM-IRSL数据进行了拟合（Bulur 和 Göksu [8]）。

两个分量的最佳拟合参数为：比例因子 $A_1 = 1.83 \pm 0.02$ 和 $A_2 = 0.79 \pm 0.02$，有效频率 $s'_1 = 0.67 \pm 0.02$ s$^{-1}$ 和 $s'_2 = 14.8 \pm 0.9$ s$^{-1}$，以及无量纲受主密度 $\rho' = 0.0080 \pm 0.0004$。FOM = 2.3%。

在接下来的两章中，我们将看到更多使用KP-LM、KP-CW和KP-TL方程拟合实验数据的例子。

### 代码9.13 使用KP-LM方程进行CCDA分析

```python
# 使用KP-LM方程进行解卷积
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('K120.txt')
x_data, y_data = data[:, 0], data[:, 1]
y_data = y_data / max(y_data)

def KVLMOSL(x, A, sprime, rho):
    F = np.log(1 + sprime * x**2 / (2 * P))
    LMOSL = abs(A) * np.exp(-rho * F**3.0) * (F**2.0) / (1 + sprime * x**2 / (2 * P))
    return LMOSL

def total_LMOSL(x, *inis):
    u = np.array([0 for i in range(len(x_data))])
    As, sprimes = inis[0:nPks], inis[nPks:2*nPks]
    rho = inis[-1]
    for i in range(nPks):
        u = u + KVLMOSL(x, As[i], sprimes[i], rho)
    return u

nPks = 2
P = int(max(x_data))
inis = [.5, 10, .5, 100, .005]
params, cov = optimize.curve_fit(total_LMOSL, x_data, y_data, p0=inis)
plt.scatter(x_data, y_data, label='Experiment')
plt.plot(x_data, total_LMOSL(x_data, *params), label='KP-LM equation', linewidth=3)
for i in range(0, nPks):
    FOKLMi = KVLMOSL(x_data, params[i], params[nPks + i], params[-1])
    plt.plot(x_data, FOKLMi)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('LM-IRSL signal [a.u.]')
plt.xlabel('Time [s]')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
A1, sprime1, A2, sprime2, rho = [round(params[x], 3) for x in range(5)]
dA1, dsprime1, dA2, dsprime2, drho = [round(np.sqrt(cov[x][x]), 4) for x in range(5)]
res = total_LMOSL(x_data, *params) - y_data
FOM = round(100 * np.sum(abs(res)) / np.sum(y_data), 2)
myTable = PrettyTable(['A', 'dA', 'rho', 'd(rho)', "s'(s^-1)", "ds", "FOM"])
myTable.add_row([A1, dA1, rho, drho, sprime1, dsprime1, FOM])
myTable.add_row([A2, dA2, ' ', ' ', sprime2, dsprime2, ' '])
print(myTable)
plt.show()
```

| A | dA | rho | d(rho) | s'(s^-1) | ds | FOM |
|---|---|---|---|---|---|---|
| 1.827 | 0.0151 | 0.008 | 0.0004 | 0.668 | 0.0176 | 2.32 |
| 0.785 | 0.0179 | | | 14.809 | 0.8542 | |

## 9.16 将CW-IRSL信号转换为峰形信号

在第7章中，我们讨论了如何将无特征的ITL衰减曲线 $I(t)$ 转换为峰形曲线，方法是绘制乘积 $t I(t)$ 随 $\ln(t)$ 的变化关系（Randall 和 Wilkins [10]，Visocekas 等人 [11]）。

在本节中，我们将相同的方法应用于一系列无特征的CW-IRSL信号，如图9.9a、b和代码9.14所示。

图9.9a中的数据是使用不同功率的蓝色LED激发测量的石英样品的CW-IRSL信号（Polymeris [12]）。代码9.14展示了如何将无形状的衰减曲线转换为峰形曲线，如图9.9b所示。

### 代码9.14 将CW-IRSL信号转换为峰形信号

```python
# 石英中CW-OSL信号对功率（10-90%）的依赖性
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('Quartz_1100OSL_polymeris.txt')
lps = np.arange(1, 10, 1)
plt.subplot(1, 2, 1)
for i in lps:
    x_data, y_data = np.array(data[:, 0]), np.array(data[:, i])
    plt.plot(x_data, y_data)
plt.xlabel('Time [s]')
plt.ylabel('CW-IRSL intensity I(t) [a.u.]')
plt.text(100, 900, "CW-IRSL")
plt.text(100, 800, 'Variable LED power')
plt.subplot(1, 2, 2)
for i in lps:
    x_data, y_data = np.array(data[:, 0]), np.array(data[:, i])
    y_data = np.array(x_data) * np.array(y_data)
    x_data = np.log(x_data)
    plt.plot(x_data, y_data)
plt.xlabel('ln(Time)')
plt.ylabel('t x I(t) [a.u.]')
plt.text(0, 18000, "CW-IRSL")
plt.text(0, 20000, 'Transformed')
plt.tight_layout()
plt.show()
```

## 9.17 分析OSL数据的推荐步骤

我们建议在研究新型剂量测量材料的OSL特性时，遵循以下步骤。

1.  *使用几种不同强度的激发光测量并拟合OSL信号。* 对使用不同光强获得的OSL数据进行分析和拟合，可用于更精确地估算每个光敏陷阱的光学截面 $\sigma$。
2.  *测量并拟合在几种不同辐照剂量后测量的OSL信号。* 重要的是，通过在不同剂量 $D$ 下辐照样品并测量OSL信号来重复分析。通过比较从不同剂量获得的最佳拟合参数，可以评估不同剂量的结果是否彼此一致。
3.  *部分光漂白分析。* 这也称为 $t_{\text{max}} - t_{\text{STOP}}$ 分析方法，在Kitis 和 Pagonis [4] 中有描述。这些作者提出此实验程序作为将复合LM-OSL曲线分离为其组成成分的方法。

    $t_{\text{max}} - t_{\text{STOP}}$ 程序类似于用于复合TL发光曲线的著名 $T_{\text{max}} - T_{\text{STOP}}$ 分析技术。样品被光漂白一段时间 $t_{\text{STOP}}$，然后测量完整的LM-OSL信号，并记录LM-OSL强度最大值的时间 $t_{\text{max}}$。该过程对逐渐增加的漂白时间 $t_{\text{STOP}}$ 重复进行，并绘制 $t_{\text{max}}$ 对 $t_{\text{STOP}}$ 的图表。详情请参见Kitis 和 Pagonis [4]。
4.  *OSL剂量响应。* 测量几种辐照剂量 $D$ 下的 *OSL* 信号，在线性和双对数坐标上绘制OSL剂量响应 $OSL(D)$，以测试超线性行为。如果剂量响应曲线不包含超线性行为区域，则使用以下几种可能的拟合函数之一拟合响应曲线：饱和指数函数、双饱和指数函数以及Pagonis等人最近推导的Pagonis-Kitis-Chen (PKC) 方程 [13]。如果剂量响应包含超线性行为区域，则使用Pagonis-Kitis-Chen-Superlinearity (PKC-S) 超线性方程（Pagonis 等人 [14]）拟合响应曲线。PKC和PKC-S方程在第14-15章中有详细描述。
5.  *分析LM-OSL数据中单个峰的动力学。* 测量几种辐照剂量下的 $LM - OSL$ 信号，并通过将信号归一化到其最大高度来检查信号形状。如果形状随辐照剂量没有显著变化，这强烈表明存在单个LM-OSL分量，也强烈暗示是一级动力学。如果单个峰的最大值随辐照剂量没有显著移动，则提供了一级动力学的进一步证据。
6.  *等温衰减实验。* 这是一种有价值的分析方法，可以帮助识别单个等温分量，这些分量可能与CW-OSL或LM-OSL信号中的特定分量相关。

## 参考文献

1.  V. Pagonis, G.S. Polymeris, G. Kitis, On the effect of optical and isothermal treatments on luminescence signals from feldspars. Radiat. Meas. **82**, 93–101 (2015)
2.  E. Bulur, A simple transformation for converting CW-OSL curves to LM-OSL curves. Radiat. Meas. **32**(2), 141–145 (2000)
3.  G. Kitis, G.S. Polymeris, V. Pagonis, Stimulated luminescence emission: from phenomenological models to master analytical equations. Appl. Radiat. Isotopes **153**, 108797 (2019)
4.  G. Kitis, V. Pagonis, Computerized curve deconvolution analysis for LM-OSL. Radiat. Meas. **43**, 737–741 (2008)
5.  J.S. Singarayer, R.M. Bailey, Further investigations of the quartz optically stimulated luminescence components using linear modulation. Radiat. Meas. **37**(4), 451–458 (2003)

## 参考文献

6.  M. Jain, A.S. Murray, L. Bøtter-Jensen, 不同石英样品中蓝光激发发光组分的表征：对剂量测量的意义。《辐射测量》**37**(4), 441–449 (2003) *第十届国际发光与电子自旋共振测年会议 (LED 2002) 论文集*

7.  G. Kitis, G.S. Polymeris, N.G. Kiyak, V. Pagonis, 关于石英中变换连续波光激发发光 (CW-OSL) 与线性调制 (LM-OSL) 信号等效性的初步结果。《地质年代学》**38**(3), 209–216 (2011)

8.  E. Bulur, H.Y. Göksu, 具有线性增加激发光强度的长石红外 (IR) 激发发光。《辐射测量》**30**, 505–512 (1999)

9.  G. Kitis, C. Furetta, V. Pagonis, 光激发发光的混合阶动力学模型。《现代物理快报 B》**23**(27), 3191–3207 (2009)

10. J.T. Randall, M.H.F. Wilkins, 磷光与电子陷阱。I. 陷阱分布研究。《伦敦皇家学会会刊 A：数学、物理与工程科学》**184**(999), 366–389 (1945)

11. R.J Visocekas, T. Ceva, C. Martí, Françoise Lefaucheux, M.C. Robert, 方解石余辉中的隧穿过程。《固体状态物理 (a)》**35**, 315–327 (1976)

12. G.S. Polymeris, 高温下的 OSL：迈向热与光同时激发。《辐射物理与化学》**106**, 184–192 (2015)

13. V. Pagonis, G. Kitis, R. Chen, 基于朗伯 W 函数的剂量响应材料新解析方程。《发光杂志》**225**, 117333 (2020)

14. V. Pagonis, G. Kitis, R. Chen, 重访超线性：使用朗伯 W 函数的固体缺陷剂量响应新解析方程。《发光杂志》**227**, 117553 (2020)

## 第10章
红外激发发光
信号：模型

### 10.1 引言

本章我们将回顾激发态隧穿模型 (EST)，以及红外发光信号 (IRSL) 如何在该模型内进行定量描述。

第10.2节总结了测量 IRSL 信号的实验技术，并回顾了在前一章中详细研究过的 EST 模型。

随后，第10.3节对 EST 模型内的发光信号进行了总体描述。我们展示了如何通过对最近供体-受体间距离分布进行积分来评估这些信号。

第10.4–10.6节演示了如何将 TL、CW-IRSL 和 LM-IRSL 信号在 EST 模型内描述为部分发光信号的总和，这些信号对应于材料中最近邻距离分布内的不同距离。

第10.7节给出了解析的 Kitis-Pagonis 方程 (KP-CW 和 KP-LM) 如何依赖于 EST 模型参数的示例。最后，第10.8节讨论了拉伸指数函数及其如何用于描述 CW-IRSL 信号。

图10.1以示意图形式展示了来自 EST 模型的解析方程，这些方程在本章中用于分析 CW-IRSL 和 LM-IRSL 信号。相应的解析方程列于表10.1中。

表10.1总结了基于 EST 模型描述 CW-IRSL 和 LM-IRSL 信号的 KP 方程。拉伸指数函数作为 KP 方程的经验替代方程被包含在内。

在下一章中，我们将应用 EST 模型、KP 方程和拉伸指数函数对 IRSL 信号进行解卷积。

### 10.2 IRSL 信号简介——EST 模型

在本节中，我们首先总结前几章介绍的 IRSL 信号的一般特性，以及激发态隧穿模型 (EST)。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_301_0.png)

图 10.1 示意图，展示了用于分析 CW-IRSL 和 LM-IRSL 信号的*局域化*模型 EST 的解析方程。拉伸指数函数可用作经验方程来数学描述 CW-IRSL 信号

表 10.1 基于 IRSL 的*局域化* EST 模型分析 CW-IRSL 和 LM-IRSL 信号的 KP 方程表。拉伸指数函数可用作经验方程来数学描述 CW-IRSL 信号

| 信号类型 | 方程 | 激发速率 $p(t)$ ($s^{-1}$) | 模型参数 |
| :--- | :--- | :--- | :--- |
| CW-IRSL | KP-CW 方程 (10.14) | $\sigma I = \lambda$ | $A, \rho', s'$ |
| LM-IRSL | KP-LM 方程 (10.16) | $\sigma It/P = \lambda t/P$ | $A, \rho', s'$ |
| CW-IRSL | 拉伸指数方程 (10.18) | 经验性 | $A, \tau, \beta$ |

当使用红外光子激发样品时，发光信号称为*红外激发发光* (IRSL)。在这些 IRSL 实验中，通常使用波长为 850 nm 的红外 LED。在 CW-IRSL 实验期间，光强保持恒定，激发的发光称为*连续波红外激发发光* (CW-ISL)，在大多数情况下产生单调衰减的曲线。这些实验中的激发速率 $p(t)$ ($s^{-1}$) 由下式给出：

$$p(t) = \sigma I \qquad (10.1)$$

其中 $\sigma$ ($\text{cm}^2$) 表示 CW-IRSL 过程的光学截面，$I$ (光子 $\text{cm}^{-2}$ $\text{s}^{-1}$) 表示光子通量。激发速率 $p(t)$ 的单位是 $s^{-1}$。

如前几章所述，当使用光强随时间线性增加的光源进行激发时，激发的发光称为*线性调制光激发发光* (LM-IRSL)，激发速率 $p(t)$ 由下式给出：

$$p(t) = \frac{\sigma I}{P} t \qquad (10.2)$$

![](img/6c9bb36e5edd70ac8a86661c479d11aa_302_0.png)

图 10.2 EST 模型的能带模型 (Jain 等人 [1])。电子从基态 ($n_g$) 被激发到陷阱的激发态 ($n_e$)，并可以隧穿到最近的复合中心。该模型的关键要素是隧穿寿命 $\tau$ 是供体-受体分离距离参数 $r'$ 的函数。在该模型中，浓度 $n_g$ 和 $n_e$ 是距离和时间的函数。引自 Pagonis 等人 [3]

其中 $\sigma$, $I$ 的含义与方程 (10.1) 相同，$t$ 是经过的时间，$P$ ($s$) 是总照射时间。在 LM-IRSL 实验期间，随着激发功率随时间线性增加，记录光强随时间的变化，从而获得峰形的 LM-IRSL 曲线。

本章重点介绍由 Jain 等人 [1] 开发的 EST 模型的解析解，称为 Kitis-Pagonis 方程 (KP-CW 和 KP-LM) (Kitis 和 Pagonis [2])。EST 模型在本书前面已详细描述，并在图 10.2 中示意性地展示。在下一节中，我们将回顾 EST 模型和解析的 KP 方程。

图 10.3 展示了由 Brown 和 Rhodes [4] 研究的长石样品的 TL、CW-IRSL 和 LM-IRSL 信号示例（实验室代码 J1000，花岗闪长片麻岩）。有关这三种信号分析的更多细节，请参见 Pagonis 等人 [5]。图 10.3 中的所有三种信号都可以在 Jain 等人 [1] 开发的 EST 模型内进行定量描述，使用 Kitis-Pagonis (KP) 解析解 (Kitis 和 Pagonis [2])。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_303_0.png)

### 10.3 EST 模型内的发光信号描述

在本节中，我们总结 EST 模型的主要解析方程，该模型在第4章中已详细阐述。在图 10.2 所示的 EST 模型能带图中，复合通过供体的激发态与最近邻受体之间的量子隧穿发生。在模型的精确版本中，被俘获电子的浓度 $n(r', t)$ 在空间和时间上演化，原始模型需要对微分方程在距离 $r'$ 和时间变量 $t$ 上进行多次数值积分。

Kitis 和 Pagonis [2] 以及 Pagonis 等人 [6] 讨论了 Jain 等人 [1] 的 EST 模型，并指出时间依赖的发光强度 $I(t)$ 是通过对以下方程在无量纲距离变量 $r'$ 的所有可能值上进行数值积分来评估的：

$$I(t) = \int_{0}^{\infty} n(r', t) \frac{A(t) s_{tun}}{B} \exp\left[-(\rho')^{-1/3} r'\right] dr' \quad (10.3)$$

其中，被俘获电子的浓度由下式计算：

$$n\left(r', t\right) = Ng\left(r'\right) \exp\left\{-\frac{s_{tun}}{B} \exp\left[-\left(\rho'\right)^{-1/3} r'\right] \int_{0}^{t} A\left(t\right) dt\right\}$$ (10.4)

在这些方程中，$n\left(r', t\right)$ ($\text{cm}^{-3}$) 是基态电子（施主）的瞬时浓度，它是时间 $t$ (s) 和无量纲距离参数 $r'$ 的函数。$r'$ 在第4章中已定义为 $r' = (4\pi\rho/3)^{1/3} r$，其中 $\rho$ ($\text{m}^{-3}$) 表示材料中复合中心的数密度，$r$ (m) 是施主-受主距离。无量纲受主数密度 $\rho'$ 定义为 $\rho' = (4\pi\rho/3) \alpha^{-3}$，其中 $\alpha$ ($\text{m}^{-1}$) 是势垒穿透常数 (Jain et al. [1])。$s_{tun}$ ($s^{-1}$) 是表征系统从激发态发生隧穿过程的频率因子，$A(t)$ ($s^{-1}$) 是从基态到激发态的激发速率（图10.2中的跃迁A），$B$ ($s^{-1}$) 是从激发态回到基态的退激速率（图10.2中的跃迁B）。$N$ 表示系统中的陷阱总数，被视为一个不影响模拟结果的缩放因子。从物理角度看，三个不同的频率因子 $A$、$B$ 和 $s_{tun}$ 之间没有直接关系。隧穿寿命 $\tau = (s_{tun})^{-1} \exp\left[\left(\rho'\right)^{-1/3} r'\right]$（单位：秒）取决于距离参数 $r'$，而 $g(r') = 3 \left(r'\right)^2 \exp\left[-\left(r'\right)^3\right]$ 是第4章详细讨论的最近邻分布。

上述方程 (10.3) 和 (10.4) 非常通用，适用于各种热激发和光激发现象。激发速率 $A(t)$ 对于不同类型的实验（TL、CW-IRSL等）是不同的。

在接下来的几节中，我们将展示如何通过对这两个通用方程在距离 $r'$ 上积分，来评估TL、CW-IRSL和LM-IRSL实验的发光强度。第4章已经给出了一个针对TL信号的此类模拟示例，但为了内容的完整性，这里将重复介绍，并进一步扩展该模型以描述CW-IRSL和LM-IRSL信号。

## 10.4 TL发光曲线作为部分TL发光曲线之和

在TL实验中，被俘获电子的激发速率由 $A\left(T\right) = s_{th} \exp\left[-E/\left(k_B T\right)\right]$ 给出，其中 $s_{th}$ ($s^{-1}$) 和 $E$ (eV) 分别是陷阱的热频率因子和激活能，$T$ (K) 是样品的温度。因此，在TL实验中，方程 (10.3) 和 (10.4) 变为：

$$I(t) = \int_{0}^{\infty} n(r', t) \frac{s_{tun} s_{th}}{B} \exp[-E/(k_B T)] \exp\left[-(\rho')^{-1/3} r'\right] dr' \quad (10.5)$$

$$n(r', t) = N g(r') \exp\left\{-\frac{s_{tun} s_{th}}{B} \exp\left[-(\rho')^{-1/3} r'\right] \int_{0}^{t} \exp[-E/(k_B T)] dt\right\} \quad (10.6)$$

Pagonis等人 [3] 指出，这些方程意味着长石的TL信号可以计算为多个*部分*一级TL发光曲线之和，每个部分TL发光曲线对应于不同的距离 $r'$。这些TL发光曲线的幅度与最近邻分布 $g(r') = 3 (r')^2 \exp\left[-(r')^3\right]$ 成正比。

为了简化符号，我们将在本章的Python代码中将频率因子组合 $s_{th}$、$s_{tun}$、$B$ 替换为单个频率 $s = s_{th} s_{tun} / B$。参数 $s$ 是一个总的有效频率因子，代表了该模型中的TL过程。

我们还为TL过程定义了一个有效频率因子 $s_{\text{eff}}(r')$ ($s^{-1}$)，由下式给出：

$$s_{\text{eff}}(r') = \frac{s_{tun} s_{th}}{B} \exp\left[-(\rho')^{-1/3} r'\right] \quad (10.7)$$

在代码10.1中，我们通过对不同 $r'$ 值求和（而非形式上的积分）来模拟TL过程。这样，我们实际上是将许多一级TL峰相加，即：

$$I(t) = N \sum_{r'=0}^{r'=2.2} g(r') s_{eff}(r') e^{-E/k_B T} \exp\left[-s_{eff}(r') \int_{0}^{t} e^{-E/k_B T} dt'\right] \Delta r' \quad (10.8)$$

关于使用蒙特卡洛方法实现此方法的详细讨论，请参见Pagonis等人 [3]。

在实验上，我们关注的是在实验室中测量到的、且信号尚未衰减的TL信号。我们将这些称为“未衰减样品”，相应的信号称为“瞬态TL信号”。对于这些样品，距离分布假设由未衰减的距离分布 $g(r') = 3 (r')^2 \exp\left[-(r')^3\right]$ 给出。

Python代码10.1通过使用函数 `partialTL(tmps, rprime)` 来评估对应于不同距离 $r'$ 的部分TL发光曲线，从而模拟在实验室中测量的未衰减样品的TL信号。运行代码的示例如图10.4所示。这些模拟中的模型参数为：受主密度参数 $\rho' = 0.001$，激活能 $E = 1.3$ eV，有效频率因子 $s = 2 \times 10^{15}$ s$^{-1}$。代码10.1在第4章中已有详细讨论。

图10.4a显示了对应于不同距离 $r'$ 的部分一级TL发光曲线。样品的总TL信号计算为这些部分TL发光曲线之和，如图10.4b所示。在此示例中，$dr' = 0.1$，且由于 $r'_{max} = 2.2$，我们总共对22条部分TL发光曲线求和。

## 代码10.1 EST模型中部分TL曲线求和示例

```python
#Example of summing partial TL curves in EST model
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
##### function to find distribution of distances ###
def partialTL(tmps,rprime):
    seff=s*np.exp(-(rho**(-1/3))*rprime)
    TLpartial=3*(rprime**2.0)*np.exp(-(rprime**3.0))*\
        (seff/hr)*np.exp(-E/(kB*(273+tmps)))*\
    np.exp(-seff*kB*((273+tmps)**2.0)/(hr*E))*\
    np.exp(-E/(kB*(273+tmps)))*(1-2*kB*(273+tmps)/E)
    return TLpartial*dr
kB,        s,        E ,    hr=\
8.617e-5,  2e15,  1.3 ,   1
t = np.linspace(0, 500, 500)
temps=hr*t
rho=1e-3                # rho-prime value
dr=0.1
rprimes=np.arange(0,2.2,dr)    # rprime=0-2.2
plt.subplot(1,2, 1)
for i in range(len(rprimes)):
    plt.plot(temps,[partialTL(x,rprimes[i]) for x in temps])
plt.text(250,.0035,"Partial TL for ")
plt.text(250,.0032,"r'=0-2.2")
plt.ylabel('Partial TL signal [a.u.]')
plt.xlabel(r'Temperature [$^{o}C$]')
plt.title('(a)')
plt.subplot(1,2,2)
u=np.array([[partialTL(x,rprimes[i]) for x in temps]\
for i in range(len(rprimes))])
plt.plot(temps,sum(u),c='b')
plt.text(300,.01, 'Sum of')
plt.text(300,.009, 'partial')
plt.text(300,.008, 'TL curves')
plt.ylabel('Remnant TL signal [a.u.]')
plt.xlabel(r'Temperature [$^{o}C$]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

图10.4 a 未衰减样品TL信号的模拟。a EST模型中对应于不同距离r'的22条部分一级TL发光曲线；b 样品的总TL信号计算为a中部分TL发光曲线之和。关于此类模拟的更多细节，请参见Pagonis等人 [3] 和本书第4章。

## 10.5 CW-IRSL信号作为部分CW-IRSL曲线之和

在CW-IRSL实验中，激发速率由 $A_{CW} = \lambda = \sigma I$ ($s^{-1}$) 给出，其中 $\sigma$ ($cm^2$) 表示该过程的光学截面，$I$ (光子数/($cm^{-2}s^{-1}$)) 是红外光源的光子通量。因此，在CW-IRSL实验中，方程 (10.3) 和 (10.4) 变为：

$$I(t) = \int_{0}^{\infty} n(r', t) \frac{s_{tun} \sigma I}{B} \exp\left[-(\rho')^{-1/3} r'\right] dr' \quad (10.9)$$

$$n(r', t) = N g(r') \exp\left\{-\frac{s_{tun} \sigma I}{B} \exp\left[-(\rho')^{-1/3} r'\right] t\right\} \quad (10.10)$$

我们可以为CW-IRSL过程定义一个有效红外频率因子 $s_{eff}(r')$ ($s^{-1}$)，由下式给出：

$$s_{eff}(r') = \frac{s_{tun} \sigma I}{B} \exp\left[-(\rho')^{-1/3} r'\right] \quad (10.11)$$

得到：

$$I(t) = N \sum_{r'=0}^{r'=2.2} g(r') s_{eff} (r') \exp [-s_{eff} (r') t] \Delta r'$$

该方程可解释为多个衰减指数函数之和，其振幅与 $g(r') = 3 (r')^2 \exp (-r')^3$ 成正比。同样，在Python代码中，我们将频率因子组合 $\sigma I$、$s_{tun}$、$B$ 替换为单一频率因子 $s = s_{tun} \sigma I / B$，它代表了该模型中CW-IRSL过程的频率。

代码10.2通过使用函数 `partialCWIRSL(tims, rprime)` 并利用公式(10.12)来评估部分CW-IRSL信号的强度，从而模拟了在实验室测量的未衰减样品的CW-IRSL信号。运行代码的示例如图10.5所示。这些模拟中的模型参数为 $\rho' = 0.001$，$s = 5 \text{ s}^{-1}$。

图10.5a显示了对应于不同距离 $r'$ 的部分CW-IRSL曲线。样品的总CW-IRSL信号计算为这些部分曲线的总和，如图10.5b所示。在此示例中，$dr' = 0.1$，且由于 $r'_{max} = 2.2$，我们总共对22条部分CW-IRSL曲线求和。

## 代码10.2 EST模型中部分CW曲线求和示例

```python
#Example of summing partial CW-IRSL curves in the EST model
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
##### function to find distribution of distances ###
def partialCWIRSL(tims,rprime):
    seff=A*np.exp(-(rho**(-1/3))*rprime)
    CWIRSLpartial=3*(rprime**2.0)*np.exp(-(rprime**3.0))*seff*\
    np.exp(-seff*tims)
    return CWIRSLpartial*dr
A, P=5, 400
t = np.linspace(0, P, P)
rho=1e-3                # rho-prime value
dr=0.1
rprimes=np.arange(0,2.2,dr)    # rprime=0-2.2
plt.subplot(1,2, 1)
for i in range(len(rprimes)):
    plt.plot(t,[partialCWIRSL(x,rprimes[i]) for x in t])
plt.text(120,.0035,"Partial CW-IRSL")
plt.text(120,.003,"for r'=0-2.2")
plt.ylabel('Partial CW-IRSL signal [a.u.]')
plt.xlabel(r'Time [s]')
plt.title('(a)')
plt.text(120,.005,'EST model')
```

![img/6c9bb36e5edd70ac8a86661c479d11aa_309_0.png](img/6c9bb36e5edd70ac8a86661c479d11aa_309_0.png)

图10.5 未衰减样品的CW-IRSL信号模拟。a 对应于不同距离r'的22条部分一级CW-IRSL曲线；b 样品的总CW-IRSL信号计算为a中部分曲线的总和。有关此类模拟的更多详细信息，请参见Pagonis等人[3]。

```python
plt.subplot(1,2,2)
u=np.array([[partialCWIRSL(x,rprimes[i]) for x in t]\
for i in range(len(rprimes))])
plt.plot(t,sum(u),c='b')
plt.text(100,.015, 'Sum of')
plt.text(100,.013, 'partial')
plt.text(100,.011, 'CW-IRSL curves')
plt.ylabel('CW-IRSL signal [a.u.]')
plt.xlabel(r'Time [s]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

## 10.6 LM-IRSL信号作为部分LM-IRSL曲线之和

在LM-IRSL实验中，激发速率由 $\lambda = \sigma I t / P$ 给出，其中 $\sigma$、$I$ 在前一节中已定义，$P$ 是总激发时间。对于这类实验，并类比于CW-IRSL信号的公式(10.12)，我们可以将LM-IRSL信号的相应强度 $I(t)$ 写为：

$$I(t) = N \sum_{r'=0}^{r'=2.2} g(r') s_{eff}(r') t/P \exp\left[-s_{eff}(r') \frac{t^2}{2P}\right] \Delta r' \quad (10.13)$$

该方程同样可解释为多个一级LM-IRSL曲线之和，其振幅与 $g(r') = 3(r')^2 \exp(-r')^3$ 成正比，且 $s_{eff}(r')$ 在公式(10.11)中已定义。

代码10.3通过使用函数 `partialLMIRSL(tims, rprime)` 来评估强度 $I(t)$，从而模拟了在实验室测量的未衰减样品的LM信号。运行代码的示例如图10.6所示。这些模拟中的模型参数为 $\rho' = 0.013$，$A = 5 \text{ s}^{-1}$。

图10.6a显示了对应于不同距离 $r'$ 的部分LM-IRSL曲线。样品的总LM-IRSL信号计算为这些部分曲线的总和，如图10.6b所示。在此示例中，$dr' = 0.1$，且由于 $r'_{max} = 2.2$，我们总共对22条部分LM-IRSL曲线求和。

## 代码10.3 EST模型中部分LM曲线求和示例

```python
#Example of summing partial LM-IRSL curves in the EST model
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
##### function to partial CW curves ###
def partialLMIRSL(tims,rprime):
    seff=A*np.exp(-(rho**(-1/3))*rprime)
    LMIRSLpartial=3*(rprime**2.0)*np.exp(-(rprime**3.0))*seff*\
    tims*np.exp(-seff*tims**2/P)
    return LMIRSLpartial*dr
A, P=5, 200
t = np.linspace(0, P, P)
rho=0.013                     # rho-prime value
dr=0.1
rprimes=np.arange(0,2.2,dr)   # rprime=0-2.2
plt.subplot(1,2, 1)
for i in range(len(rprimes)):
    plt.plot(t,[partialLMIRSL(x,rprimes[i]) for x in t])
plt.text(80,.3,"Partial LM-IRSL")
plt.text(80,.25,"for r'=0-2.2")
plt.ylabel('Partial LM-IRSL signal [a.u.]')
plt.xlabel(r'Time [s]')
plt.title('(a)')
plt.text(80,.2,'EST model')
plt.subplot(1,2,2)
u=np.array([[partialLMIRSL(x,rprimes[i]) for x in t]\
for i in range(len(rprimes))])
plt.plot(t,sum(u),c='b')
plt.text(80,2, 'Sum of')
plt.text(80,1.75, 'partial')
```

![img/6c9bb36e5edd70ac8a86661c479d11aa_311_0.png](img/6c9bb36e5edd70ac8a86661c479d11aa_311_0.png)

图10.6 未衰减样品的LM-IRSL信号模拟。a 对应于不同距离r'的22条部分一级LM-IRSL曲线；b 样品的总LM-IRSL信号计算为a中部分LM-IRSL曲线的总和。有关此类模拟的更多详细信息，请参见Pagonis等人[3]。

```python
plt.text(80,1.5, 'LM-IRSL curves')
plt.ylabel('LM-IRSL signal [a.u.]')
plt.xlabel(r'Time [s]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

上述求和方法非常高效且准确，原则上可用于长石中TL、CW-IRSL和LM-IRSL信号的CCDA。然而，在实际情况下，使用近似的KP方程更为可取且更快，这些方程易于用于这些信号的CCDA。我们现在继续给出使用解析KP方程进行CCDA的示例。

## 10.7 使用KP-CW和KP-LM方程进行CCDA

在本书的第4章和第5章中，我们看到了用于CW-IRSL信号CCDA的*KP-CW方程*：

> **用于CW-OSL信号分析的KP-CW方程 (c > 0)**

$$I(t) = \frac{A F(t)^2 e^{-\rho' (F(t))^3}}{1 + s' t}$$ (10.14)

$$F(t) = \ln(1 + s' t)$$ (10.15)

这里的拟合参数是CW-IRSL过程的有效速率常数 $s'$（单位为 $s^{-1}$）、比例常数 $A$ 和无量纲受主密度 $\rho'$。

代码10.4和图10.7a显示了KP-CW方程(10.14)在三个不同无量纲密度值 $\rho' = 0.001, 0.005, 0.01$ 和常数 $s' = 3 s^{-1}$ 下的绘图。随着 $\rho'$ 值的增加，由于电子-空穴对之间的平均距离变小，CW-IRSL曲线下降得更快。

图10.7b显示了在CW-IRSL实验期间，不同有效频率因子 $s' = 3, 5, 7 s^{-1}$ 和常数 $\rho' = 0.001$ 下的KP-CW方程绘图。随着 $s'$ 值的增加，CW-IRSL下降得更快。在两个图中，CW-IRSL信号都经过了归一化处理以便于展示。

## 代码10.4 CW-IRSL信号的KP-CW方程绘图

```python
#plot KP-CW equation for localized processes
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# pCW in this code represents the effective frequency s'
def KPCW(rho,pCW):
    CW=np.exp (-rho*(np.log(1 + pCW*t))\
        ** 3.0)*(np.log(1+pCW*t)**2.0)/(1+t*pCW)
    plt.plot(t,CW/max(CW),symbs[j-1], linewidth=2,
        label=labls[j-1])
t = np.linspace(1, 100, 100)
pCW=3
rhos=[1e-3,5e-3,1e-2]
labls=[r'$\rho$'+'='+str(x) for x in rhos]
symbs=['+-', '^-', 'o-']
plt.subplot(1,2,1)
for j in range(1,4):
    KPCW(rhos[j-1],pCW)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.text(45,.6,'KP-CW equation')
plt.ylabel('CW [a.u]')
plt.title('(a)')
plt.subplot(1,2,2)
pCW=[3,5,7]
labls=['s='+str(x)+r' s$^{-1}$' for x in pCW]
for j in range(1,4):
    KPCW(0.01,pCW[j-1])
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.ylabel('CW [a.u]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

在前一章中，我们还看到了在EST模型内开发的用于LM-IRSL信号的KP-LM方程：

> **用于LM-OSL信号CCDA的KP-LM方程**

$$I(t) = \frac{A\ F(t)^2\ e^{-\rho'(F(t))^3}}{1 + s'\ t^2 / (2P)}$$ (10.16)

$$F(t) = \ln\left[1 + s'\ t^2 / (2P)\right]$$ (10.17)

这里的拟合参数是LM-IRSL过程的有效频率因子 $s'$（单位为 $s^{-1}$）、比例常数 $A$ 和无量纲受主密度 $\rho'$。

代码10.5和图10.8a显示了KP-LM方程(10.16)在不同无量纲密度值 $\rho' = 0.001, 0.005, 0.01$ 和常数 $s' = 3\ s^{-1}$ 下的绘图。图10.8b显示了在不同有效频率因子值 $s' = 3, 5, 7\ s^{-1}$ 和常数 $\rho' = 0.01$ 下的KP-LM方程绘图。与前一节中的CW-IRSL曲线情况类似，随着 $\rho'$ 和 $s'$ 值的增加，LM-IRSL信号下降得更快。

## 10.7 使用 KP-CW 和 KP-LM 方程的 CCDA

![](img/6c9bb36e5edd70ac8a86661c479d11aa_314_0.png)

## 代码 10.5 LM-IRSL 信号的 KP-LM 方程绘图

```python
#plot KP-LM equation for localized processes
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# pLM in this code represents the effective frequency s'
def KPLM(rho,pLM):
    LM=np.exp(-rho*(np.log(1 + pLM*(t**2/(2*P))))**3.0)*\
        (np.log(1+pLM*(t**2/(2*P)))**2.0)/(1+(t**2/(2*P))*pLM)
    plt.plot(t,LM/max(LM),symbs[j-1], linewidth=2,
        label=labls[j-1])
t = np.linspace(1, 100, 100)
P=max(t)
pLM=3
rhos=[1e-3,5e-3,1e-2]
labls=[r'$\rho$'+
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_315_0.png)

图 10.8 a 不同 $\rho' = 0.001, 0.005, 0.01$ 且恒定 $s' = 3$ s$^{-1}$ 下，CW-IRSL 实验期间 KP-LM 方程 (10.16) 的绘图。b 不同有效频率因子 $s' = 3, 5, 7$ s$^{-1}$ 值下的 KP-LM 方程绘图。

```python
syms=['+-','^-','o-']
plt.subplot(1,2,1)
for j in range(1,4):
    KPLM(rhos[j-1],pLM)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.text(50,.75,'KP-LM equation')
plt.ylabel('LM-IRSL [a.u]')
plt.title('(a)')
plt.subplot(1,2,2)
pLM=[3,5,7]
labls=["s'="+str(x)+r' s$^{-1}$' for x in pLM]
for j in range(1,4):
    KPLM(0.01,pLM[j-1])
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.ylabel('LM-IRSL [a.u]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

## 10.8 拉伸指数方程

拉伸指数（SE）函数是一个著名的数学函数，其性质已被广泛研究，并与各种弛豫发光现象相关联（例如参见 Chen [7]、Chen 和 Pagonis [8] 及其参考文献）。大量先前的理论工作表明，由电荷跳跃或隧穿过程产生的弛豫现象可以用 SE 函数进行数学描述。Pagonis 等人 [9] 在半经验基础上研究了 SE 函数是否可以应用于长石的 IRSL 信号，并研究了分析在不同激发温度下获得的时间分辨信号的物理意义。

关于 SE 函数及其用于描述发光弛豫现象的广泛参考文献列表，读者可参阅例如 Chen [7] 的综述论文以及 Chen 和 Leung [10]、Pagonis 等人 [9] 的论文。

拉伸指数的特征是衰减时间参数 $\tau$（秒）和无量纲拉伸指数系数 $\beta$，其典型值在 1 左右。当 $\beta = 1$ 时，拉伸指数变为熟悉的指数衰减函数。

> **拉伸指数函数**

$$I(t) = A \exp \left[ - \left( \frac{t}{\tau} \right)^{\beta} \right]$$

(10.18)

代码 10.6 和图 10.9 绘制了拉伸指数方程 (10.18) 在 (a) 不同衰减时间 $\tau = 5, 10, 15$ 秒和 (b) 不同拉伸指数系数 $\beta = 0.3, 0.5, 0.7$ 下的图形。图 10.9a 显示，随着衰减时间 $\tau$ 的增加，发光过程变慢。类似地，图 10.9b 显示，当拉伸指数系数 $\beta$ 增加时，发光过程进行得更快。

在下一章中，我们将使用拉伸指数函数来分析 CW-IRSL 信号。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_317_0.png)

图 10.9 a 不同衰减时间 τ = 5, 10, 15 s 下的拉伸指数函数方程 (10.18) 绘图，b 不同拉伸指数系数 β = 0.3, 0.5, 0.7 下的绘图。

## 代码 10.6 拉伸指数对模型参数的依赖性

```python
#Fitting CW-IRSL signal with stretched exponential
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# pLM in this code represents the effective frequency s'
def KPLM(tau,beta):
    SE=A*np.exp(-(t/tau)**beta)
    plt.plot(t,SE/max(SE),symbs[j-1], linewidth=2,
             label=labls[j-1])
t = np.linspace(1, 100, 30)
A=1
taus=[5,10,15]
beta=0.5
labls=[r'$\tau$'+'='+str(x)+' s' for x in taus]
symbs=['+-','^-','o-']
plt.subplot(1,2,1)
for j in range(1,4):
    KPLM(taus[j-1],beta)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.text(50,.6,'Stretched')
plt.text(50,.52,'Exponential')
plt.ylabel('LM-IRSL [a.u]')
plt.title('(a)')
plt.subplot(1,2,2)
betas=[.3,.5,.7]
tau=15
labls=[r'$\beta$='+str(x) for x in betas]
for j in range(1,4):
    KPLM(tau,betas[j-1])
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Time [s]')
plt.ylabel('LM-IRSL [a.u]')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

## 参考文献

1.  M. Jain, B. Guralnik, M.T. Andersen, Stimulated luminescence emission from localized recombination in randomly distributed defects. J. Phys.: Condens. Matter **24**(38), 385402 (2012)
2.  G. Kitis, V. Pagonis, Analytical solutions for stimulated luminescence emission from tunneling recombination in random distributions of defects. J. Lumin. **137**, 109–115 (2013)
3.  V. Pagonis, J. Friedrich, M. Discher, A. Müller-Kirschbaum, V. Schlosser, S. Kreutzer, R. Chen, C. Schmidt, Excited state luminescence signals from a random distribution of defects: A new Monte Carlo simulation approach for feldspar. J. Lumin. **207**, 266–272 (2019)
4.  N.D. Brown, E.J. Rhodes, Dose-rate dependence of natural TL signals from feldspars extracted from bedrock samples. Radiat. Meas. **128**, 106188 (2019)
5.  V. Pagonis, N.D. Brown, J. Peng, G. Kitis, G.S. Polymeris, On the deconvolution of promptly measured luminescence signals in feldspars. J. Lumin. **239**, 118334 (2021)
6.  V. Pagonis, H. Phan, D. Ruth, G. Kitis, Further investigations of tunneling recombination processes in random distributions of defects. Radiat. Meas. **58**, 66–74 (2013)
7.  R. Chen, Apparent stretched-exponential luminescence decay in crystalline solids. J. Lumin. **102–103**, 510–518 (2003)
8.  R. Chen, V. Pagonis, *Thermally and Optically Stimulated Luminescence: A Simulation Approach* (Wiley, Chichester, 2011)
9.  V. Pagonis, P. Morthekai, A.K. Singhvi, J. Thomas, V. Balaram, G. Kitis, R. Chen, Time-resolved infrared stimulated luminescence signals in feldspars: analysis based on exponential and stretched exponential functions. J. Lumin. **132**(9), 2330–2340 (2012)
10. Reuven Chen, P.L. Leung, The decay of OSL signals as stretched-exponential functions. Radiat. Meas. **37**(4), 519–526 (2003)

## 第 11 章
红外受激发光
信号：数据分析

## 11.1 引言

在本章中，我们基于前一章提出的激发态隧穿模型（EST）的解析方程，分析长石的 CW-IRSL 和 LM-IRSL 信号。

在第 11.2、11.3 和 11.4 节中，我们分析来自同一长石样品的 CW-IRSL、LM-IRSL 和 TL 数据，并表明这些发光信号可以用相同的受主密度参数 $\rho'$ 来描述。这是一个重要的结果，支持了长石中这三种类型的发光信号共享相同复合中心的概念。

在第 11.5 节中，我们使用拉伸指数函数拟合在室温下测量的 CW-IRSL 信号，该函数已被证明能有效描述各种发光现象中的弛豫现象。

最后，第 11.6 节展示了如何使用拉伸指数函数分析在升高激发温度下测量的 CW-IRSL 信号。这种类型的解卷积分析对于发光测年应用非常重要，其中使用升高激发温度有助于研究人员访问长石中更远的电子-空穴对。这些更高激发温度的 CW-IRSL 信号已被证明具有更小甚至可忽略的异常衰减，因此可用于测年方案以获得更可靠的年龄。

图 11.1 以示意图形式展示了 EST 模型的解析方程以及拉伸指数函数，这些在本章中用于分析 CW-IRSL 和 LM-IRSL 信号。

表 11.1 总结了基于 EST 模型描述 CW-IRSL 和 LM-IRSL 信号的 KP 方程。拉伸指数函数作为 KP 方程的替代经验方程被包含在内。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_320_0.png)

图 11.1 示意图，展示了*局域*模型EST的解析方程，这些方程用于分析CW-IRSL和LM-IRSL信号。这里包含了拉伸指数函数，作为一个经验方程，可以在数学上描述CW-IRSL信号。

表 11.1 基于IRSL的*局域*EST模型，用于分析CW-IRSL和LM-IRSL信号的KP方程表。拉伸指数函数可作为经验方程，在数学上描述CW-IRSL信号。

| 信号类型 | 方程 | 激发速率 $p(t)$ ($s^{-1}$) | 模型参数 |
| :--- | :--- | :--- | :--- |
| CW-IRSL | **KP-CW 方程 (11.1)** | $\sigma I = \lambda$ | $A, \rho', s'$ |
| LM-IRSL | **KP-LM 方程 (11.3)** | $\sigma I t / P = \lambda t / P$ | $A, \rho', s'$ |
| CW-IRSL | **拉伸指数方程 (11.7)** | 经验性 | $A, \tau, \beta$ |

## 11.2 使用KP-CW方程拟合CW-IRSL数据

在上一章中，我们研究了用于CW-IRSL信号CCDA分析的*KP-CW方程*：

> **用于CW-OSL信号分析的KP-CW方程 ($c > 0$)**

$$I(t) = \frac{A F(t)^2 e^{-\rho' (F(t))^3}}{1 + s' t}$$ (11.1)

$$F(t) = \ln(1 + s' t)$$ (11.2)

这里的拟合参数是CW-IRSL过程的有效速率常数 $s'$ (单位 $s^{-1}$)、比例常数 $A$ 以及无量纲的受主密度 $\rho'$。

代码 11.1 拟合了来自样品J1000的CW-IRSL实验曲线，该样品是一种花岗片麻岩长石，由Pagonis等人[1]进行了详细研究。最小二乘拟合结果如图11.2所示。本例中的最佳拟合值为 $A = 2.00 \pm 0.08$，$\rho' = 0.0115 \pm 0.0003$ 和 $s' = 12.1 \pm 0.3 \text{ s}^{-1}$。恒定背景bgd=0.033。

正如本书前面所述，以下实际细节很重要：解析KP-CW方程(11.1)在时间 $t = 0$ 时给出的强度是一个非物理的数学零值，即 $J(0) = 0$。因此，包含实验数据的文件必须从某个 $t > 0$ 的值开始（例如在时间 $t = 1$ s），而*不是*从时间 $t = 0$ 开始。这是拟合过程正常工作的必要条件。

### 代码 11.1 使用KP-CW方程拟合CW-IRSL数据

```python
# J1000 CW-IRSL data fitted with KP-CW equation
from scipy import optimize
from sympy import *
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('J1000cwirsl.txt')
x_data,y_data=data[:,0][1:800], data[:,1][1:800]
y_data=y_data/max(y_data)
plt.subplot(2,1, 1)
def test_func(x, imax_fit,rho_fit, A_fit,bgd_fit):
    return imax_fit*np.exp (-rho_fit*(np.log(1 + A_fit*x))\n    ** 3.0)*(np.log(1+A_fit*x)**2.0)/(1+x*A_fit)+bgd_fit
params, cov = optimize.curve_fit(test_func,\nx_data, y_data)
drho= round(np.sqrt(cov[1][1]),5)
dA = round(np.sqrt(cov[2][2]),2)
dimax = round(np.sqrt(cov[0][2]),2)
plt.scatter(x_data, y_data, label='J1000 feldspar')
plt.plot(x_data, test_func(x_data, *params[0:4]),
label='KP-CW equation')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('CW-IRSL signal [a.u.]')
plt.xlabel('Time [s]')
plt.subplot(2,1, 2)
plt.plot(x_data,test_func(x_data, *params[0:4])-\ny_data,"o",label='Residuals')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Residuals')
plt.xlabel('Time [s]')
plt.ylim(-.1,.1)
plt.tight_layout()
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_322_0.png)

图 11.2 来自新辐照J1000长石样品的实验CW-IRSL曲线，使用KP-CW解析方程(11.1)进行拟合。更多细节和其他几种长石类型的示例，请参见Pagonis等人[1]。

```python
imax, rho, A, bgd=int(params[0]),round(params[1],5),\nround(params[2],2),round(params[-1],3)
res=test_func(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable=PrettyTable(["A",'dA', "rho", "d(rho)",\n"s'(s^-1)","ds'",'bgd'])
myTable.add_row([imax,dimax,rho,drho, A, dA,bgd])
print('FOM=',FOM,' %')

FOM= 3.64 %

print(myTable)

+---+------+-------+--------+----------+------+------+
| A |  dA  |  rho  | d(rho) | s'(s^-1) |  ds' | bgd  |
+---+------+-------+--------+----------+------+------+
| 2 | 0.08 | 0.01157| 0.0003 |  12.07   | 0.33 | 0.033|
+---+------+-------+--------+----------+------+------+

plt.show()
```

## 11.3 使用KP-LM方程拟合LM-IRSL数据

在上一章中，我们还看到了用于LM-IRSL信号的*KP-LM方程*，该方程是在EST模型内开发的：

> **用于LM-OSL信号CCDA分析的KP-LM方程**

$$I(t) = \frac{A\ F(t)^2\ e^{-\rho'(F(t))^3}}{1 + s'\ t^2 / (2P)}$$ (11.3)

$$F_{LM}(t) = \ln[1 + s'\ t^2 / (2P)]$$ (11.4)

这里的拟合参数是LM-IRSL过程的频率因子 $s'$ (单位 $s^{-1}$)、比例常数 $A$ 以及无量纲的受主密度 $\rho'$。

代码 11.2 展示了对Pagonis等人[1]研究的样品J1000的LM-IRSL信号的分析。该分析假设存在两个分量加上一个线性增加的背景，并使用KP-LM方程(11.3)，结果如图11.3所示。此分析的主要假设是两个LM-IRSL分量共享相同的密度参数 $\rho'$，即两个分量具有共同的复合中心。

两个分量的最佳拟合参数为 $A_1 = 1.67 \pm 0.02$，$A_2 = 3.5 \pm 0.1$，$\rho' = 0.0127 \pm 0.0006$，$s'_1 = 0.65 \pm 0.02\ s^{-1}$，$s'_2 = 60 \pm 5\ s^{-1}$，FOM = 4.2%。这个 $\rho'$ 值与上一节中对同一样品CW-IRSL信号获得的 $\rho' = 0.0115 \pm 0.0003$ 值一致。

### 代码 11.2 使用KP-LM方程拟合LM-IRSL数据

```python
# Deconvolution with the KP-LM equation, fixed bgd
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('J1000 50degC LMIRSL.txt')
x_data,y_data=data[:,0], data[:,1]
y_data=y_data/max(y_data)
def KVLMOSL(x, A,sprime,rho):
    F=np.log(1+abs(sprime)*x**2/(2*P))
    LMOSL= abs(A)*np.exp (-abs(rho)*\n    F** 3.0)*(F**2.0)/(1+abs(sprime)*x**2/(2*P))
    return LMOSL
def total_LMOSL(x, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, sprimes=inis[0:nPks], inis[nPks:2*nPks]
    rho=inis[-1]
    for i in range(nPks):
        u=u+KVLMOSL(x,As[i],sprimes[i],rho)
    u=u+bgd*x/P
    return u
nPks=2
P=int(max(x_data))
bgd=y_data[-1]
inis=[1,1,3,100,.01]
params, cov = optimize.curve_fit(total_LMOSL,\n    x_data, y_data,p0=inis)
plt.scatter(x_data, y_data, label='J1000 feldspar')
plt.plot(x_data, total_LMOSL(x_data, *params),'r-',\n         label='KP-LM equation',linewidth=3)
for i in range(0,nPks):
    FOKLMi=KVLMOSL(x_data, params[i], params[i+nPks],\n        params[-1])
    plt.plot(x_data,FOKLMi)
plt.plot(x_data,x_data*bgd/P)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('LM-IRSL signal [a.u.]')
plt.xlabel('Time [s]')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
A1,sprime1,A2,sprime2=[round(params[x],2) for x in range(4)]
rho, drho=f'{params[-1]:.4f}',f'{np.sqrt(cov[4][4]):.4f}'
dA1,dsprime1,dA2,dsprime2=[round(np.sqrt(cov[x][x]),2)\n    for x in range(4)]
res=total_LMOSL(x_data, *params)-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable=PrettyTable(["A",'dA', "rho",  "d(rho)", "s'(s^-1)","ds","FOM"])
myTable.add_row([A1,dA1,rho,drho, sprime1, dsprime1,FOM])
myTable.add_row([A2,dA2,' ',' ', sprime2, dsprime2,' '])
print(myTable)

+------+-----+--------+--------+----------+-----+------+
|  A   | dA  |  rho   | d(rho) | s'(s^-1) | ds  | FOM  |
+------+-----+--------+--------+----------+-----+------+
| 1.67 | 0.02| 0.0127 | 0.0006 |   0.65   | 0.02| 4.17 |
| 3.48 | 0.11|        |        |  59.75   | 5.61|      |
+------+-----+--------+--------+----------+-----+------+

plt.show()
```

## 11.4 使用 KP-TL 方程拟合 TL 数据

正如本书前面所讨论的，新辐照长石样品的 TL 信号可以使用以下简化形式的 KP-TL 方程进行解卷积：

> **用于 CGCD 分析的 KP-TL 方程**

$$I_{\mathrm{TL}}(t) = \frac{B F(t)^2 \exp \left[-\rho' F(T)^3\right] \left(E^2 - 6k_B^2 T^2\right)}{E k_B s T^2 z - 2k_B^2 s T^3 z + \exp (E / k_B T) E \beta} + bgd \quad (11.5)$$

$$F(T) = \ln \left[1 + \frac{z s k_B T^2}{\beta E} e^{-\frac{E}{k_B T}} \left(1 - \frac{2k_B T}{E}\right)\right] \quad (11.6)$$

拟合参数包括比例常数 $B$、热激活能 $E$ (eV)、TL 过程的有效频率因子 $s$ (s$^{-1}$) 以及无量纲受主密度 $\rho'$。其中 $\beta$ 是升温速率，$z = 1.8$ 是 EST 模型中的一个常数。尽管 KP-TL 方程看起来很复杂，但对其进行编程却相当简单直接。

代码 11.3 和图 11.4 展示了使用最优组分数 N = 7 对样品 J1000 的瞬时 TL 信号进行解卷积的结果，具体细节在第 5 章中有详细描述。

复杂的 TL 发光曲线使用 KP-TL 方程 (11.5) 分析为七个独立峰的总和，这些峰位于大约 T_m = 82, 116, 162, 214, 274, 340, 408 °C 的温度处。这七个峰在图 11.4 中被标记为峰 1 到峰 7。通过最小二乘拟合获得的最佳拟合参数是公共频率因子 s = 7.8 × 10^11 s^-1 和公共密度参数 ρ' = 0.113。这个 ρ' 值与前两节中针对同一 LM-IRSL 和 CW-IRSL 信号获得的 ρ' = 0.0127 ± 0.0006 和 ρ' = 0.0115 ± 0.0003 的值一致。

获得的 FOM 值为 FOM = 0.8%，表明与实验数据拟合极佳。最佳拟合值为 E_1 = 0.82, E_2 = 0.90, E_3 = 1.01, E_4 = 1.13, E_5 = 1.28, E_6 = 1.44, E_7 = 1.61 eV。

### 代码 11.3 使用最优峰数 N = 7 对 J1000 进行解卷积

```python
# J1000 deconvolution with optimal number of peaks N=7
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
warnings.filterwarnings("ignore")
data = np.loadtxt('J1000prompt.txt')
x_data,y_data = data[:, 0], data[:, 1]
z,    kB =1.8,  8.617E-5
def TL(T, B,En ,rho, s):
    return abs(B)* np.exp(-rho*( (np.log(1+z*s*kB*(((T+273)**2.0)/np.abs(En))*np.exp(-En/(kB*(T+273))))*(1-2*kB*(T+273)/En)))**3.0)*(En**2.0-6*(kB**2.0)*((T+273)**2.0))*((np.log(1+z*s*kB*(((T+273)**2.0)/abs(En))*np.exp(-En/(kB*(T+273))))*(1-2*kB*(T+273)/En)))**2.0)/(En*kB*s*((T+273)**2)*z-2*(kB**2.0)*s*z*((T+273)**3.0)+np.exp(En/(kB*(T+273))))*En)
def total_TL(T, *inis):
    u=np.array([0 for i in range(len(x_data))])
    Bs, Ens,rho,s=    inis[0:nPks], inis[nPks:2*nPks],inis[-2],inis[-1]
    for i in range(nPks):
        u=u+TL(T,Bs[i],Ens[i],rho,s)
    return u
nPks=7
B=[2e17]*7
lowB, highB=[0.01*x for x in B], [50*x for x in B]
lowrho, highrho, rho= [0.003, .015, .008]
lows, highs, s =[1e11, 1e14, 1e12]
En=[.8,  .9, 1.06,1.19,1.4,1.6,1.7]
lowEn,highEn =[0.9*x for x in En],[1.1*x for x in En]
inis=B+En+[rho]+[s]
lowbnds=lowB+lowEn+[lowrho]+[lows]
highbnds=highB+highEn+[highrho]+[highs]
params, params_covariance = optimize.curve_fit(total_TL,x_data,y_data,p0=inis,bounds=(lowbnds,highbnds),maxfev=10000)
plt.scatter(x_data, y_data,c='r',label='Sample J1000')
plt.plot(x_data, total_TL(x_data,*params),c='black',label='KP-TL  N='+str(nPks),linewidth=1)
for i in range(0,nPks):
    plt.plot(x_data, TL(x_data, params[i],params[nPks+i],params[-2],params[-1]))
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('TL [a.u.]')
plt.xlabel(r'Temperature T [$^{\circ}C$]')
res=total_TL(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
plt.text(90,.2e6,'1')
plt.text(110,1e6,'2')
plt.text(150,1e6,'3')
plt.text(210,.4e6,'4')
plt.text(280,.3e6,'5')
plt.text(330,.2e6,'6')
plt.text(390,.2e6,'7')
plt.show()
```

对样品 J1000 的 CW-IRSL、LM-IRSL 和 TL 信号的分析结果表明，在实验误差范围内，这三种类型的信号都可以用相同的无量纲受主密度参数 $\rho'$ 来描述。这支持了这些信号可能起源于该长石样品中相同复合中心的观点。

## 11.5 使用拉伸指数方程拟合 CW-IRSL 信号

如前一章所述，拉伸指数函数已被广泛研究，与各种弛豫发光现象相关（例如参见 Chen [2] 及其参考文献）。在本节中，我们使用拉伸指数作为经验拟合函数，来描述在低激发温度下测量的 CW-IRSL 信号。

> **拉伸指数函数**

$$I(t) = A \exp \left[ \left( -\frac{t}{\tau} \right)^{\beta} \right]$$

(11.7)

代码 11.4 和图 11.5 使用拉伸指数函数拟合了一个 CW-IRSL 信号。实验数据是在 50°C 下测量的新辐照长石样品 KST4 的 CW-IRSL 信号，激发时间为 100 秒 (Pagonis et al. [3])。

单个拉伸指数组分的最佳拟合参数为 $A = 1.04 \pm 0.01$，无量纲拉伸指数系数 $\beta = 0.61 \pm 0.01$，衰减时间 $\tau = 6.5 \pm 0.2$ 秒，FOM = 12.2%。

### 代码 11.4 使用拉伸指数拟合 CW-IRSL 信号

```python
#Fitting CW-IRSL signal with stretched exponential
# deconvolution of feldspar CW-IRSL with stretched exponential
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
import warnings
data = np.loadtxt('KST4ph300IR.txt')
x_data,y_data=data[:,0][0:100], data[:,1][0:100]
y_data=y_data/max(y_data)
def STRETCH(t, A,tau,beta):
    CW=A*np.exp(-(t/tau)**beta)
    return CW
def total_CW(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, taus=    inis[0:nPks], inis[nPks:2*nPks]
    beta=inis[-1]
    for i in range(nPks):
        u=u+STRETCH(t,As[i],taus[i],beta)
    return u
P=int(max(x_data))
t = np.linspace(0, P, P)
nPks=1
inis=[1,5,.1]
params, cov = optimize.curve_fit(total_CW,x_data,y_data,p0=inis,maxfev=10000)
plt.scatter(x_data, y_data,c='r',label='KST4 feldsparCW-IRSL ')
plt.plot(x_data, total_CW(x_data,*params),c='black',label='Stretched Exponential equation')
for i in range(0,nPks):
    CWi=STRETCH(t, params[i],params[nPks+i],params[-1])
    plt.plot(t,CWi)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('CW-IRSL [a.u.]')
plt.xlabel(r'Stimulation time [s]')
res=total_CW(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
As=[round(x,2) for x in params[0:nPks]]
taus=[round(x,1) for x in params[nPks:2*nPks]]
dAs=[round(np.sqrt(cov[x][x]),2) for x in range(0,nPks)]
dtaus=[round(np.sqrt(cov[x][x]),2) for x in range(nPks,2*nPks)]
dbeta=round(np.sqrt(cov[2][2]),2)
beta=round(params[-1],2)
myTable = PrettyTable([ "A (a.u.)","dA",'tau (s)','dtau (s)','beta','dbeta'])
myTable.add_row([As[0],dAs[0],taus[0],dtaus[0],beta,dbeta])
print('FOM=',round(FOM,1),' %')
print(myTable)
plt.show()
```

```
FOM= 12.2  %
+----------+------+----------+----------+------+--------+
| A (a.u.) |  dA  | tau (s)  | dtau (s) | beta | dbeta  |
+----------+------+----------+----------+------+--------+
|   1.04   | 0.01 |   6.5    |   0.21   | 0.61 |  0.01  |
+----------+------+----------+----------+------+--------+
```

## 11.6 在更高激发温度下测量的 CW-IRSL 信号

在本节中，我们使用拉伸指数作为经验拟合函数，来描述在更高激发温度下测量的 CW-IRSL 信号。这类发光信号在发光测年中非常重要，因为它们比在室温下测量的 CW-IRSL 信号表现出更少的异常衰减。

此处分析的实验数据是 Şahiner 等人 [5] 使用长石样品（实验室代码 SAM3）测量的 CW-IRSL 曲线。这些作者在 50–225 °C 的激发温度范围内，以 25 °C 为步长测量了 CW-IRSL 信号，其数据如图 11.6 所示。

代码 11.5 的结果如图 11.7 所示，其中绘制了振幅 $A$、系数 $\beta$、衰减时间 $\tau$ 和恒定背景分量随激发温度变化的曲线。

图 11.7a 中的振幅 $A$ 随激发温度线性增加，直至 175 °C。图 11.7b 中的系数 $\beta$ 在 75–125 °C 范围内显示出一个平台区，并在更高的激发温度下增加。图 11.7c 显示衰减时间 $\tau$ 实际上与激发温度无关。随着激发温度的升高，带尾效应在 CW-IRSL 信号中变得更加显著，增加了弛豫速率，从而导致拉伸指数系数 $\beta$ 的增加。

## 代码 11.5 使用拉伸指数函数分析 SAM3 CW-IRSL 信号

```python
# 分析在高激发温度下测量的 CW-IRSL
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt

[betas, dbetas, As, dAs, taus, dtaus, maxys, bgds, dbgds] = [[] for _ in range(9)]

files = ['irrthenst50.txt', 'irrthenst75.txt', 'irrthenst100.txt',
         'irrthenst125.txt', 'irrthenst150.txt', 'irrthenst175.txt',
         'irrthenst200.txt', 'irrthenst225.txt']

def total_CW(t, *inis):
    [As, taus, betas, bgd] = inis
    CW = As * np.exp(-(t / abs(taus)) ** np.abs(betas)) + np.abs(bgd)
    return CW

def findbeta(fil):
    data = np.loadtxt(fil)
    y_data = data
    x_data = np.arange(0, len(y_data))
    maxys.append(max(y_data))
    y_data = y_data / max(y_data)
    inis = [1, 5, .1, min(y_data)]
    params, cov = optimize.curve_fit(total_CW,
                                     x_data, y_data, p0=inis, maxfev=10000)
    res = total_CW(x_data, *params) - y_data
    FOM = 100 * np.sum(abs(res)) / np.sum(y_data)
    As.append(params[0])
    taus.append(params[1])
    betas.append(params[2])
    bgds.append(params[3])
    dAs.append(np.sqrt(cov[0][0]))
    dtaus.append(np.sqrt(cov[1][1]))
    dbetas.append(np.sqrt(cov[2][2]))
    dbgds.append(np.sqrt(cov[3][3]))
    return

for j in range(len(files)):
    findbeta(files[j])

temps = [50, 75, 100, 125, 150, 175, 200, 225]

plt.subplot(2, 2, 1)
plt.errorbar(temps, maxys, marker='s', yerr=np.sqrt(maxys),
             label=r'Amplitude A$')
plt.ylim(0, 6e5)
plt.ylabel(r'Amplitude A$')
plt.xlabel(r'Stimulation T [$^oC$]')

plt.subplot(2, 2, 2)
plt.errorbar(temps, betas, marker='s', yerr=dbetas,
             label=r'Coefficient $\beta$')
plt.ylim(0.6, .7)
plt.ylabel(r'Coefficient $\beta$')
plt.xlabel(r'Stimulation T [$^oC$]')

leg = plt.legend()
leg.get_frame().set_linewidth(0.0)

plt.subplot(2, 2, 3)
plt.errorbar(temps, np.abs(taus), marker='s', yerr=dtaus)
plt.ylim(0, 8)
plt.ylabel(r'$\tau$ [s]')
plt.xlabel(r'Stimulation T [$^\circ$C]')

plt.subplot(2, 2, 4)
plt.errorbar(temps, np.abs(bgds), marker='o', yerr=dbgds)
plt.ylabel(r'bgd [a.u.]')
plt.xlabel(r'Stimulation T [$^\circ$C]')
plt.ylim(0, .022)

plt.tight_layout()
plt.show()
```

## 参考文献

1.  V. Pagonis, N.D. Brown, J. Peng, G. Kitis, G.S. Polymeris, On the deconvolution of promptly measured luminescence signals in feldspars. J. Lumin. **239**, 118334 (2021)
2.  R. Chen, Apparent stretched-exponential luminescence decay in crystalline solids. J. Lumin. **102–103**, 510–518 (2003)
3.  V. Pagonis, G.S. Polymeris, G. Kitis, On the effect of optical and isothermal treatments on luminescence signals from feldspars. Rad. Meas. **82**, 93–101 (2015)
4.  G.S. Polymeris, E. Theodosoglou, G. Kitis, N.C. Tsirliganis, A. Koroneos, K.M. Paraskevopoulos, Preliminary results on structural state characterization of K-feldspars by using thermoluminescence. Mediterr. Archaeol. Archaeom. **13**(3), 155–161 (2013)
5.  E. Şahiner, G. Kitis, V. Pagonis, N. Meriç, G.S. Polymeris, Tunnelling recombination in conventional, post-infrared and post-infrared multi-elevated temperature IRSL signals in microcline K-feldspar. J. Lumin. **188**, 514–523 (2017)

# 第12章 时间分辨发光：模型

## 12.1 引言

时间分辨光致发光和红外受激发光（TR-OSL, TR-IRSL）技术是研究多种材料中激发和弛豫现象的重要实验工具。在过去十年中，由于石英和长石在测年和回顾性剂量测定应用中的重要性，已使用这两种材料的样品进行了大量的时间分辨测量。时间分辨发光数据提供了一种区分多种材料中不同复合途径的方法。与连续波光致发光（CW-OSL）测量相比，TR-OSL 的主要优势在于它允许研究材料中的复合和/或弛豫途径，从而为潜在的发光机制提供重要信息。

在 TR-OSL 测量期间，使用短暂的光脉冲进行激发，并根据光子相对于光脉冲到达发光探测器的时间进行记录。对多个脉冲的信号求和可得到典型的 TR-OSL 曲线，该曲线显示了脉冲期间发光的建立以及光激发关闭后的后续衰减。TR 信号的另一个术语是*脉冲 OSL* 和 *脉冲 IRSL* 信号（POSL 和 PIRSL）。

在时间分辨（TR）实验中，光激发用于在时间上分离激发和发光发射。发光使用短暂的光脉冲（通常来自高亮度 LED）进行激发，并在激发期间（LED 开启时）以及实验的弛豫阶段（LED 关闭时）监测发射。TR 实验装置的详细信息可在 Chithambo 等人的综述文章 [1] 和 Chithambo 的电子书 [2] 中找到。

TR-OSL 和 TR-IRSL 信号的数学描述是一个重要课题，它可以阐明潜在的发光机制。例如，在石英中，光脉冲后立即衰减的发光信号通常使用指数衰减的线性组合进行分析，因此可以用衰减常数和特征发光寿命来表征。相比之下，在长石中，TR-IRSL 信号已成为最近几项实验研究的主题，这些研究已确定这些信号*不能*简单地用指数和来描述。

第 12.2 节概述了来自不同剂量测定材料的 TR-OSL 实验数据，并提供了几个示例。一些研究人员研究了石英 TR 实验中发光寿命和发光强度的温度依赖性（Chithambo 等人 [1] 及其参考文献）。例如，未退火沉积石英的发光寿命通常发现在 20°C 至 100°C 的激发温度范围内保持在约 42 μs 不变，然后在 200°C 时持续降低至约 8 μs。这些现象通常在石英中*热猝灭*发光的框架内描述，该现象已为人所知数十年，并通常使用第 12.3 节中介绍的 Mott-Seitz 机制来描述。

第 12.4 节包含对重要剂量测定材料 Al₂O₃:C 的时间分辨光致发光模型（TR-PL）的描述和 Python 代码。

本章将在第 12.5 节结束，讨论用于分析来自发光源于*局域*跃迁（EST 模型）材料的 TR-IRSL 信号的解析方程。

图 12.1 总结了本章用于 TR 信号的模型和解析方程。表 12.1 总结了本章使用的解析方程及其相关参数。

在下一节中，我们提供 TR 实验数据的示例，然后继续讨论用于分析此类数据的各种模型。

表 12.1 常用于分析 TR-OSL 和 TR-IRSL 信号的解析方程表。拉伸指数函数可用作经验方程来描述 LED 关闭时间间隔内的 TR-IRSL 信号

| 信号类型 | 方程 | 描述 | 参数 |
|---|---|---|---|
| TR-OSL | **FOK-TR** 方程 (12.5) 和 (12.6) | LED 关闭/开启时间的 TR-OSL 强度 | $A, f, \tau$ |
| TR-OSL 或 TR-IRSL | **热猝灭** 方程 (12.9), (12.10) | 发光寿命和总强度 | $\tau_0, C, W$ $I_0, C, W, E_{th}$ |
| TR-IRSL | **EST-TR** 方程 (12.20), (12.21) | LED 关闭/开启时间的 TR-IRSL 强度 | $I_0, \rho', s$ |
| TR-OSL/IRSL | **拉伸指数** 方程 (12.11) | LED 关闭期间的经验方程 | $A, \tau, \beta$ |

## 12.2 TR 发光信号示例 - 热猝灭

图 12.2 显示了两个 TR-OSL 曲线的示例，其水平（时间）轴的时间尺度非常不同。图 12.2a 显示了来自 Al$_2$O$_3$:C 样品的 TR-OSL 信号，而图 12.2b 显示了高纯度合成石英样品的相同类型实验（Pagonis 等人 [3]）。本章其余部分将介绍 TR-OSL 信号的建模以及对此类实验曲线的适当分析。

在许多剂量测定材料中，脉冲 OSL/IRSL 信号强烈依赖于激发温度。具体来说，人们研究发光强度以及从时间分辨发光光谱确定的发光寿命的温度依赖性。

图 12.3 显示了在 20$^\circ$C 和 170$^\circ$C 两个不同激发温度下测量的 Al$_2$O$_3$:C 样品的 TR-OSL 信号（Pagonis 等人 [4]）。可以观察到，随着激发温度的升高，TR-OSL 信号的强度发生变化，同时 TR-OSL 信号更快地达到其最大值。这种现象被称为发光信号的*热猝灭*，本章将对此进行详细讨论。

图 12.4 显示了热猝灭对 Al$_2$O$_3$:C 样品 TR-OSL 信号的影响，作为激发温度的函数（Pagonis 等人 [4]）。在图 12.4a 中，当激发温度升高到 150$^\circ$C 以上时，TR-OSL 信号的积分强度降低，而在图 12.4b 中，TR-OSL 信号的寿命 $\tau$ 总体上从室温下的约 40 ms 降低到高于 200 $^\circ$C 激发温度下的几毫秒。

## 12.3 TR信号与热猝灭——莫特-赛茨机制

在石英和其他剂量测量材料的热释光（TL）和光释光（OSL）实验中，均观察到了热猝灭现象，这通常用莫特-赛茨机制来描述。本节将介绍石英中TR信号和热猝灭的数学描述。

Pagonis等人[5]基于莫特-赛茨机制，提出了一个石英热猝灭的数值模型。该模型涉及复合中心*内部*能态之间的电子跃迁，并用于推导石英TR-OSL过程的解析表达式。这些作者给出了TR-OSL实验中短脉冲期间和之后的发光强度解析表达式，并探讨了该模型对剂量测量应用的相关性。Pagonis等人[5]推导出的表达式被证明等同于先前由Chithambo（[6, 7]）使用不同物理方法推导出的解析表达式。

莫特-赛茨机制通常用如图12.5所示的构型图来示意，它包括复合中心的激发态和相应的基态。在此机制中，电子被俘获到复合中心的激发态，随后可能发生两种竞争跃迁中的一种。第一种跃迁是直接的辐射复合路径，导致光的发射，在图12.5中用垂直箭头表示。第二种路径是间接的热辅助非辐射跃迁，进入复合中心的基态；该非辐射过程的激活能$W$也在图12.5中示出。

非辐射复合释放的能量被晶体以热的形式吸收，而不是以光子的形式发射。莫特-赛茨机制的主要假设之一是，辐射和非辐射过程在复合中心的范围内相互竞争，因此它们被称为局域跃迁。

图12.6显示了与该模型对应的能级图。图12.6中的箭头表示在典型TR-OSL实验中可能发生的电子跃迁。这个简化模型包括一个光敏电子陷阱，在本模型中称为剂量测量陷阱，显示为*能级1*，以及几个额外的能级，标记为*能级2-4*，代表复合中心内的能态。在标记为2的跃迁期间，来自剂量测量陷阱的电子通过光或热激发被提升到导带（CB），其中一些电子以速率系数$A_n$被重新俘获（跃迁1）。跃迁3对应于从CB到位于导带下方的激发态的电子跃迁，速率系数为$A_{CB}$。

跃迁5表示从激发能级到基态电子态的直接辐射跃迁，速率为$A_R$，跃迁4表示竞争的热辅助路径。该竞争热辅助过程（跃迁4）的单位时间概率由玻尔兹曼因子$s \exp (-W/kT)$给出，其中$W$表示该过程的激活能，$A_{NR}$是表示非辐射跃迁速率系数的常数。跃迁6表示进入基态的非辐射过程。模型中非辐射过程的细节并不重要；决定热猝灭效应的关键是非辐射和辐射速率系数的比值$A_R/A_{NR}$，以及热激活能$W$的值。

该模型中的热猝灭是由图12.6中的竞争跃迁4和5引起的。随着样品温度升高，电子根据上述玻尔兹曼因子从激发态$能级\ 2$转移到激发态$能级\ 3$。这种跃迁（$能级\ 2 \rightarrow 能级\ 3$）导致发光信号强度降低，同时发光寿命随激发温度升高而缩短。

图12.5 基于热猝灭的莫特-赛茨机制的石英构型图。引自Pagonis等人[5]

图12.6 Pagonis等人[5]基于莫特-赛茨机制的石英热猝灭动力学模型

模型中使用的参数定义如下：$N_1$（$\text{cm}^{-3}$）是剂量测量陷阱的总浓度，$n_1$（$\text{cm}^{-3}$）是相应的俘获电子浓度，$N_2$（$\text{cm}^{-3}$）是发光中心的总浓度，$N_2 - n_2$（$\text{cm}^{-3}$）是相应的激活发光中心浓度。Pagonis等人[5]详细讨论了电子浓度$n_2$、$N_2 - n_2$、$N_2$与石英中特定缺陷浓度之间的关系。

$W$（eV）是热辅助过程的激活能，$A_n$（$\text{cm}^3\text{s}^{-1}$）是导带到剂量测量电子陷阱的跃迁系数。对于石英，热猝灭激活能的典型值为$W = 0.64$ eV，而对于$\text{Al}_2\text{O}_3$:C，典型值为$W = 1$ eV。$A_R$和$A_{NR}$（$\text{s}^{-1}$）分别是辐射和非辐射跃迁系数，$A_{CB}$（$\text{cm}^3\text{s}^{-1}$）是导带到激发态跃迁的跃迁系数。参数$n_c$（$\text{cm}^{-3}$）表示导带中电子的瞬时浓度，$P$（$\text{s}^{-1}$）表示电子从剂量测量陷阱光或热激发到CB的速率。

模型中使用的方程如下：

$$\frac{dn_1}{dt} = n_c (N_1 - n_1) A_n - n_1 P \qquad (12.1)$$

$$\frac{dn_c}{dt} = -n_c (N_1 - n_1) A_n + n_1 P - A_{CB} n_c (N_2 - n_2) \qquad (12.2)$$

$$\frac{dn_2}{dt} = A_{CB} n_c (N_2 - n_2) - A_R n_2 - n_2 A_{NR} \exp (-W/k_B T) \qquad (12.3)$$

由辐射跃迁产生的瞬时发光定义为：

$$I(t) = A_R n_2 \qquad (12.4)$$

图12.6中的跃迁4、5和6具有局域性质，而跃迁3涉及CB中的电子，因此具有非局域性质。这些跃迁性质的差异也可以在它们的数学形式（方程(12.1)–(12.4)）中看出。

Pagonis等人[5]模型中使用的参数值如下：$A_n = 5 \times 10^{-14} \text{cm}^3\text{s}^{-1}$，$A_R = 1/(42 \mu\text{s}) = 2.38 \times 10^4 \text{s}^{-1}$，$A_{CB} = 10^{-8} \text{cm}^3\text{s}^{-1}$，$P = 0.2 \text{s}^{-1}$，$N_1 = 10^{14} \text{cm}^{-3}$，$N_2 = 10^{14} \text{cm}^{-3}$。模型中不同浓度的初始条件取为：$n_1(0) = 9 \times 10^{13} \text{cm}^{-3}$，$n_2(0) = 0$，$n_c(0) = 0$。在Pagonis等人[5]的模型中，非局域跃迁系数$A_{CB}$的值被选择为，使得在TR-OSL实验中光激发关闭后，导带在$\sim 1$ s的时间尺度上迅速清空。另一方面，辐射跃迁概率的值被选择为对应于室温下实验观察到的石英发光寿命$\tau = 42 \mu\text{s}$。

在后续工作中，Pagonis等人[8]推导出了以下一级动力学解析表达式（FOK-TR方程），用于描述在持续时间 $0 < t \le t_0$ 的TR-OSL脉冲期间和之后测量的发光强度 $I(t)$：

> **用于TR-OSL信号CCDA分析的FOK-TR方程**

$$I(t) = A \ f \ \tau \ (1 - \exp [-t/\tau]) \quad \text{for } t \le t_0 \qquad (12.5)$$

$$I(t) = B \ \exp [- (t - t_0) /\tau] \quad \text{for } t > t_0 \qquad (12.6)$$

其中 $A$、$B$、$f$ 为常数，$\tau(T)$ 表示与温度相关的发光寿命。方程(12.5)和(12.6)分别是上升饱和指数函数和衰减指数函数，具有相同的衰减常数 $1/\tau$。

Pagonis等人[8]表明，该石英模型中的发光衰减时间 $\tau$ 与激发温度的关系如下：

$$\tau(T) = \frac{E}{A_R + A_{NR} \exp (-W/kT)} \qquad (12.7)$$

其中 $E$ 是一个常数。一个非常相似的数学表达式描述了总发光强度 $I_{\text{total}}$ 对激发温度 $T$ 的依赖关系。然而，在一些剂量学材料中观察到，积分TR-OSL强度 $I_{\text{total}}$ 最初随着激发温度 $T$ 的升高而增加，随后在更高的激发温度下降低。这种现象被称为*发光强度的热辅助增强*，通常用材料中剂量学陷阱与额外浅陷阱之间的竞争效应来解释。从数学上讲，发光强度可以用经验方程描述：

$$I_{\text{total}} (T) = B \ \frac{\exp (-E_{\text{th}}/kT)}{1 + C \exp (-W/kT)} \qquad (12.8)$$

其中 $W$ 是上述热猝灭过程的活化能，$C$ 是一个无量纲常数，$E_{\text{th}}$ 是与低温下发光强度初始增加相关的额外热活化能。这些热活化参数的典型值，例如在 $\text{Al}_2\text{O}_3\text{:C}$ 中为 $E_{\text{th}} = 0.067$ eV 和 $W = 1.0$ eV。

上述关于 $\tau(T)$ 和 $I(T)$ 的方程适用于许多遵循Mott-Seitz热猝灭机制的剂量学材料，并且通常在文献中以以下一般形式出现：

## 12 时间分辨发光：模型

> **热猝灭效应对发光强度和寿命的影响**

$$I_{total}(T) = \frac{I_0 \exp(-E_{th}/kT)}{1 + C \exp(-W/kT)}$$ (12.9)

$$\tau(T) = \frac{\tau_0}{1 + C \exp(-W/kT)}$$ (12.10)

其中 $T$ 是样品的温度，$I_{total}(T)$ 是发光信号下的面积，$I_0$ 是在 $T = 0$ K（或在适当的低温下）的相应总面积。类似地，$\tau(T)$ 是温度 $T$ 下的发光寿命，$\tau_0$ 是在 $T = 0$ K 下的相应寿命。这里 $C$ 是一个无量纲常数，代表非发光与发光速率之比（$C = A_{NR}/A_R$），$W$ 是热猝灭过程的热活化能，$E_{th}$ 是与低温下发光强度初始增加相关的热活化能。

在本书的前一章中，指出经验拉伸指数方程已被用作拟合TR实验弛豫期间（LED关闭）的TR-OSL和TR-IRSL信号的替代方法：

> **用于分析弛豫信号的拉伸指数函数**

$$I(t) = A \exp \left[ \left( -\frac{t}{\tau} \right)^\beta \right]$$ (12.11)

相关的Python代码在前一章中已详细介绍。在下一节中，我们将介绍重要剂量学材料 $\text{Al}_2\text{O}_3$:C 中时间分辨光致发光（TR-PL）信号的模型。

## 12.4 $	ext{Al}_2	ext{O}_3$:C 中时间分辨光致发光（TR-PL）实验的模型

Pagonis等人[9]展示了 $\alpha$-$\text{Al}_2\text{O}_3$:C 中时间分辨光致发光（TR-PL）实验的模拟。在这些TR-PL实验中，短脉冲紫外光之后是载流子的弛豫期。这些模拟中使用的模型先前由Nikiforov等人[10]开发，用于解释该材料的辐射发光（RL）、热释光（TL）和光致发光（PL）实验，并基于激发态 $F$ 中心的光学和热电离。

![图 12.7 Pagonis等人[9]提出的用于 $\alpha$-Al₂O₃:C 时间分辨光致发光（TR-PL）实验的TR-PL模型，基于Nikiforov等人[10]的早期模型版本](img/6c9bb36e5edd70ac8a86661c479d11aa_344_0.png)

Pagonis等人[9]修改了Nikiforov等人[10]的模型，以描述该材料中的热猝灭为Mott–Seitz型机制（类似于石英），基于复合中心内发生的辐射和非辐射电子跃迁之间的竞争。他们模拟了在不同激发温度下 $\alpha$-Al₂O₃:C 中的典型TR-PL实验，并将模拟结果与可用的实验数据进行了比较。他们还模拟了热释光（TL）和热激发电流（TSC）随此类实验中使用的加热速率的变化。

在图12.7中，符号含义如下：$N$ 表示主要剂量学陷阱，$M_1$、$M_2$ 代表深电子陷阱，$^1P$ 和 $^3P$ 是F中心的激发态。在吸收带进行光学激发时，中心通过由 $f$ 表示的跃迁从基态 $^1S$ 被激发到 $^1P$ 态。F中心（中心在420 nm）的发光对应于跃迁 $w_3$，而F中心通过激发态 $^3P$ 的热电离对应于由 $P_F$ 表示的跃迁。F中心激发态 $^3P$ 的热电离概率由玻尔兹曼因子 $P_F = C \exp (-W/k_B T)$ 给出，其中 $W$ 是热猝灭过程的活化能，$C$ 是频率常数。热电离导致在中心发生的辐射跃迁（$w_3$）比例减少，被认为是该材料中发光热猝灭的直接原因。由 $w_1$ 表示的光学跃迁导致 $F^+$ 中心的形成，根据 $F^* - e = F^+$，而 $F^+$ 中心可以根据 $F^+ + e = F^*$ 变为激发态 $F^*$ 中心。来自F中心电离的自由电子可以被剂量学陷阱或深陷阱 $M_1$、$M_2$ 捕获（Yukihara等人[11]）。

模型中使用的参数定义如下：$N$ (cm$^{-3}$) 是剂量学陷阱的总浓度，$n$ 是相应的俘获电子浓度，$M_1$、$M_2$ (cm$^{-3}$) 是深陷阱的总浓度，$n$、$m_1$、$m_2$、$n_{1P}$ 和 $n_{3P}$ (cm$^{-3}$) 分别代表 $N$、$M_1$、$M_2$、$^1P$ 和 $^3P$ 中被占据能级的浓度。$n_{F+}$ (cm$^{-3}$) 是 $F^+$ 中心的浓度，$n_c$ (cm$^{-3}$) 是导带中电子的浓度；$\alpha$、$\delta_1$、$\delta_2$ 和 $\gamma$ ($\text{cm}^3\text{s}^{-1}$) 是载流子在图12.7所示相应能级上的俘获系数；$w_1$、$w_2$ 和 $w_3$ ($\text{s}^{-1}$) 表示跃迁系数；$f$ ($\text{cm}^3\text{s}^{-1}$) 是激发强度。剂量学陷阱的清空概率由阿伦尼乌斯表达式 $P_N = ns \exp(-E/k_BT)$ 描述，($\text{s}^{-1}$) 其中 $E$ 是主要剂量学陷阱的陷阱深度，$s$ 是相应的频率因子。$W$ (eV) 是 $\text{Al}_2\text{O}_3\text{:C}$ 中热辅助过程的活化能（eV），典型值为 $W = 1$ eV。

模型中使用的方程如下：

$$\frac{dn}{dt} = n_c(N - n)\alpha - nP \quad (12.12)$$

$$\frac{dm_1}{dt} = \delta_1(M_1 - m_1)n_c \quad (12.13)$$

$$\frac{dm_2}{dt} = \delta_2(M_2 - m_2)n_c \quad (12.14)$$

$$\frac{dn_c}{dt} = -n_c(N_1 - n_1)\alpha + nP - \delta_1(M_1 - m_1) - \delta_2(M_2 - m_2) - \gamma n_{F^+}n_c + w_1n_{1P} \quad (12.15)$$

$$\frac{dn_{F^+}}{dt} = -\gamma n_{F^+}n_c + w_1n_{1P} \quad (12.16)$$

$$\frac{dn_{3P}}{dt} = w_2n_{1P} - P_Fn_{3P} - w_3n_{3P} \quad (12.17)$$

$$\frac{dn_{1P}}{dt} = f + \gamma n_{F^+}n_c + w_1n_{1P} - w_2n_{1P} \quad (12.18)$$

由辐射跃迁产生的瞬时发光定义为：

$$I(t) = w_3n_{3P} \quad (12.19)$$

图12.7中对应于参数 $f$、$w_2$、$w_3$ 和 $P_F$ 的跃迁具有*局域*性质，而其余跃迁涉及导带中的电子，因此具有*非局域*性质。这些跃迁性质的差异也可以在它们的数学形式方程(12.12)–(12.19)中看出。方程(12.16)中的第一项表达了存在可供导带电子占据的空电子态；这些是复合中心的激发态，与Mott-Seitz热猝灭机制的一般假设一致。

Pagonis等人[9]模型中使用的参数值如下：$E = 1.3$ eV，$s = 10^{13}$ $\text{s}^{-1}$，$\alpha = 10^{-14}$ $\text{cm}^3\text{s}^{-1}$，$\delta_1 = 10^{-12}$ $\text{cm}^3\text{s}^{-1}$，$\delta_2 = 10^{-14}$ $\text{cm}^3\text{s}^{-1}$，$\gamma = 10^{-11}$ $\text{cm}^3\text{s}^{-1}$，$N = 10^{13}$ $\text{cm}^{-3}$，$M_1 = 10^{15}$ $\text{cm}^{-3}$，$M_2 = 10^{14}$

## 12.4 Al₂O₃:C 中时间分辨光致发光（TR-PL）实验的模型

![](img/6c9bb36e5edd70ac8a86661c479d11aa_346_0.png)

cm⁻³，C = 10¹³ s⁻¹，W = 1 eV，w₁ = 1 s⁻¹，w₂ = 3 × 10³ s⁻¹，w₃ = 29 s⁻¹，f = 10¹⁰ cm³s⁻¹。模型中不同浓度的初始条件取为：m₁(0) = 10¹⁴ cm⁻³，nF⁺(0) = 10¹⁴ cm⁻³，所有其他浓度均取为零。

代码 12.1 求解了该模型中的微分方程组，图 12.8 展示了在光激发开启期间对 Al₂O₃:C 进行时间分辨实验模拟的结果。图 12.8a 显示了在三个不同激发温度 T = 120、180、210°C 下的 TR-OSL 强度，而图 12.8b 绘制了 TR-OSL 曲线下的面积随激发温度 T 的变化关系。随着 T 的升高，(a) 中的寿命和 (b) 中的面积均减小，这说明了热猝灭效应。

使用 for 循环，通过函数 `odeint()` 求解微分方程组，激发温度从 50°C 到 220°C，步长为 10°C。在 for 循环内，针对每个激发温度调用 `odeint` 函数。

## 代码 12.1 Al₂O₃:C 中 TR-PL 实验的模拟

```python
#Simulate TR-PL experiments with Nikiforov/Pagonis model
import numpy as np
from scipy.integrate import odeint
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
# Initial conditions.
n0, m10, m20, nc0, nF0, n3P0, n1P0 =  0, 1e14,0,0,1e14,0,0
t = np.linspace(0, 0.2, 100)
# The Pagonis model differential equations.
[E,s,alpha, delta1, delta2,Gamma,N,M1,M2,C,W,w1,w2,w3,f,kb,hr]=\
[1.3,1e13,1e-14,1e-12,1e-14,1e-11,1e13,1e15,1e14,1e13,1,1,3e3,
29,1e10,8.617e-5,1]
def PagonisAlumina(y, t):
    n, m1, m2, nc, nF, n3P, n1P=y
    dndt= -s*np.exp(-E/(kb*(273+hr*t)))*n+alpha*(N-n)*nc
    dm1dt= delta1*(M1-m1)*nc
    dm2dt= delta2*(M2-m2)*nc
    dncdt= s*n*np.exp(-E/(kb*(273+T)))-delta1*(M1-m1)*nc-
    delta2*(M2-m2)*nc-Gamma*nF*nc-alpha* (N-n)*nc+w1*n1P
    dnFdt= -Gamma*nF*nc+w1*n1P
    dn3Pdt=w2*n1P-C*np.exp(-W/(kb*(273+T)))*n3P-w3*n3P
    dn1Pdt=f+Gamma*nF*nc-w1*n1P-w2*n1P
    return dndt,dm1dt,dm2dt,dncdt,dnFdt,dn3Pdt,dn1Pdt
# Initial conditions vector
y0 = n0, m10, m20, nc0, nF0, n3P0, n1P0
plt.subplot(1,2, 1)
temps=[120,180,210]
cols=['r^','bo','gs']
for i in range(0,3,1):
    T=temps[i]
    ret = odeint(PagonisAlumina, y0, t)
    n, m1, m2, nc, nF, n3P, n1P = ret.T
    plt.plot(t, w3*n3P, cols[i])
plt.text(.1,8e9,'T=120$^{o}C$')
plt.text(.1,3.5e9,'T=180$^{o}C$')
plt.text(.1,1e9,'T=210$^{o}C$')
plt.text(.0,9e9,'TR-PL pulse')
plt.text(.1,4.2e9,'Stimulation')
plt.title('(a)')
plt.ylabel('TR-PL signal [a.u.]')
plt.xlabel('Time [s]')
plt.subplot(1,2, 2)
temps=range(40,240,10)
areas=[]
for i in range(len(temps)):
    T=temps[i]
    ret = odeint(PagonisAlumina, y0, t)
    n, m1, m2, nc, nF, n3P, n1P = ret.T
    u=np.sum(w3*n3P)
    areas.append(u)
plt.plot(temps,areas,'bo-')
plt.title('(b)')
plt.ylabel('Integrated TR-PL signal [a.u.]')
plt.xlabel('Stimulation temperature [$^{o}C$]')
plt.text(50,4e11,'Thermal')
plt.text(50,3.5e11,'quenching')
plt.text(50,3e11,'of intensity')
plt.tight_layout()
plt.show()
```

## 12.5 TR-IRSL 实验：EST 模型的解析方程

若干实验研究已确定 TR-IRSL 信号中存在五个寿命范围，即 30–50 ns、300–500 ns、1–2 μs、5 μs 和 > 10 μs（Sanderson 和 Clark [12]；Chithambo 和 Galloway [13]；Tsukamoto 等人 [14]）。其中一些寿命被解释为源于复合中心内部的跃迁（Clark 和 Bailiff [15]）。在早期的多篇论文中，TR-IRSL 曲线是通过指数函数之和进行拟合的。

Morthekai 等人 [16] 研究了四种长石矿物样品的 TR-IRSL，他们假设被释放的电子在通过量子隧穿过程复合之前，会在带尾态中进行随机行走。这些作者根据其 TR-IRSL 实验的 OFF-time 数据评估了随机行走的跳跃时间，并证明所提取的参数与莫特型变程跳跃机制一致。Pagonis 等人 [17] 也使用指数函数和拉伸指数函数之和，分析了来自相同四种天然长石样品的 TR-IRSL 数据。

过去 10 年中，测量此类时间分辨信号的技术已大幅改进，建模方面的进展也有助于更好地理解发光过程。实验和模型方面的这些最新进展促使研究人员重新审视 TR-IRSL 信号的形状和数学表征这一课题。正如我们在本书前几章所看到的，现在有强有力的实验证据表明，长石中的发光信号源于局域跃迁，这可以基于 EST 模型进行描述。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_349_0.png)

图 12.9 展示了来自微斜长石样品（实验室代码 FL1，Pagonis 等人 [18]）的两个 TR-IRSL 曲线示例。这些 TR-IRSL 信号的建模以及对此类实验曲线的适当分析，基于 Jain 等人 [19] 的 EST 模型，将在下一章中介绍。

在 TR-IRSL 实验中，假设激发脉冲足够短，以至于只有少量电子通过红外激发从基态提升到陷阱的激发态。因此，在 TR-IRSL 脉冲期间和之后，基态的电子浓度不会发生显著变化。

Pagonis 等人 [18] 使用了 Jain 等人 [19] 的模型，来描述在微秒时间尺度上，短红外脉冲作用于长石期间及之后的 TR-IRSL 信号形状。他们能够拟合长石在短激发脉冲期间和之后的实验 TR-IRSL 数据，并根据各种动力学参数的值，考察了模型的不同结果。该模型假设被俘获的电子和最近邻复合中心呈随机分布，并且发光是被俘获电子从陷阱激发态发生量子隧穿复合的结果。

Pagonis 等人 [18] 推导出以下解析方程，称为 *EST-TR 方程*，用于描述短红外脉冲期间的光强，其假设是从激发态到基态的退激发很弱。

## 脉冲期间和之后 TR-IRSL 信号的 EST-TR 方程

$$I_{\text{ON}}(t) = I_0 \left\{ 1 - \exp \left( -\rho' \ln [z s t]^3 \right) \right\} \quad t < t_0 \quad (12.20)$$

$$I_{\text{OFF}}(t) = I_0 \left\{ \exp \left( -\rho' \ln [z s t]^3 \right) - \exp \left( -\rho' \ln [z s (t + t_0)]^3 \right) \right\} \quad t > t_0 \quad (12.21)$$

这些方程中的参数是：饱和强度 $I_0$、无量纲正电荷密度 $\rho'$、激发时间 $t$ (s)、TR 过程的有效频率 $s$ (s$^{-1}$)、红外脉冲持续时间 $t_0$ (s)，以及 $z = 1.8$ 是 Jain 等人 [19] 模型中的一个常数。

在下一章中，我们将使用这些解析方程来描述来自长石的 TR-IRSL 信号。

## 参考文献

1. M.L. Chithambo, C. Ankjærgaard, V. Pagonis, Time-resolved luminescence from quartz: an overview of contemporary developments and applications. Phys. B Condens. Matter **481**, 8–18 (2016)
2. M.L. Chithambo, *An Introduction to Time-Resolved Optically Stimulated Luminescence* (Morgan and Claypool Publishers, 2018), pp. 2053–2571
3. V. Pagonis, S.M. Mian, M.L. Chithambo, E. Christensen, C. Barnold, Experimental and modelling study of pulsed optically stimulated luminescence in quartz, marble and beta irradiated salt. J. Phys. D Appl. Phys. **42**(5), 055407 (2009)
4. V. Pagonis, C. Ankjærgaard, M. Jain, R. Chen, Thermal dependence of time-resolved blue light stimulated luminescence in Al$_2$O$_3$:C. J. Lumin. **136**, 270–277 (2013)
5. V. Pagonis, C. Ankjærgaard, A.S. Murray, M. Jain, R. Chen, J. Lawless, S. Greilich, Modelling the thermal quenching mechanism in quartz based on time-resolved optically stimulated luminescence. J. Lumin. **130**(5), 902–909 (2010)
6. M.L. Chithambo, The analysis of time-resolved optically stimulated luminescence: I. theoretical considerations. J. Phys. D Appl. Phys. **40**(7), 1874 (2007)
7. M.L. Chithambo, The analysis of time-resolved optically stimulated luminescence: II. computer simulations and experimental results. J. Phys. D Appl. Phys. **40**(7), 1880 (2007)
8. V. Pagonis, J.L. Lawless, R. Chen, M.L. Chithambo, Analytical expressions for time-resolved optically stimulated luminescence experiments in quartz. J. Lumin. **131**(9), 1827–1835 (2011)
9. V. Pagonis, R. Chen, J.W. Maddrey, B. Sapp, Simulations of time-resolved photoluminescence experiments in Al$_2$O$_3$:C. J. Lumin. **131**(5), 1086–1094 (2011)
10. S.V. Nikiforov, I.I. Milman, V.S. Kortov, Thermal and optical ionization of F-centers in the luminescence mechanism of anion-defective corundum crystals. Radiat. Meas. **33**(5), 547–551 (2001). Proceedings of the International Symposium on Luminescent Detectors and Transformers of Ionizing Radiation
11. E.G. Yukihara, V.H. Whitley, J.C. Polf, D.M. Klein, S.W.S. McKeever, A.E. Akselrod, M.S. Akselrod, The effects of deep trap population on the thermoluminescence of Al$_2$O$_3$:C. Radiat. Meas. **37**(6), 627–638 (2003)
12. D.C.W. Sanderson, R.J. Clark, Pulsed photostimulated luminescence of alkali feldspars. Radiat. Meas. **23**(2), 633–639 (1994)

## 第13章
时间分辨发光：数据分析

### 13.1 引言

在本章中，我们将使用前一章描述的解析方程和模型，来分析几种剂量测量材料的时间分辨实验数据。我们使用基于TR-OSL信号的离域跃迁模型以及TR-IRSL信号的定域跃迁模型的方程。第13.2节提供了一个使用一级动力学（FOK-TR）方程拟合石英TR-OSL实验数据的常见分析方法示例。

第13.3节包含对石英实验数据的分析，展示了热猝灭对发光信号强度和寿命的影响。该分析还展示了热猝灭如何影响热释光（TL）辉光曲线的形状和初始升温法的结果。

随后，第13.4节提供了一个通过拟合石英的TR实验数据来评估热猝灭参数$C$、$W$和$E_{th}$的示例。该数据分析基于莫特-塞茨热猝灭机制，这在前一章中已进行了详细讨论。

第13.5节提供了一个基于定域EST模型分析TR-IRSL数据的示例。对激发（LED开启）脉冲和弛豫时间段（LED关闭）均进行了分析，以获得相应的发光寿命。

本章在第13.6节以一个示例结束，该示例展示了如何使用衰减指数和拉伸指数函数的线性组合来拟合在升高激发温度下测量的TR-IRSL数据。

图13.1总结了本章用于TR信号的模型和解析方程。表13.1总结了本章使用的解析方程及其相关参数。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_353_0.png)

图13.1 示意图，展示了用于分析时间分辨发光信号的几种模型及其相应的解析方程。拉伸指数函数基于经验使用。这些模型的解析方程总结在表13.1中。

表13.1 本章用于分析TR-OSL和TR-IRSL信号的解析方程表。拉伸指数函数可用作描述LED关闭时间间隔内TR-IRSL信号的经验方程。

| 信号类型 | 方程 | 描述 | 参数 |
|---|---|---|---|
| TR-OSL | **FOK-TR** 方程(13.1)和(13.2) | LED关闭/开启时间的TR-OSL强度 | $A, f, \tau$ |
| TR-OSL 或 TR-IRSL | **热猝灭** 方程(13.3), (13.4) | 发光寿命和总强度 | $\tau_0, C, W$ $I_0, C, W, E_{th}$ |
| TR-IRSL | **EST-TR** 方程(13.5), (13.6) | LED关闭/开启时间的TR-IRSL强度 | $I_0, \rho', s$ |
| TR-OSL/IRSL | **拉伸指数** 方程(13.7) | LED关闭期间的经验方程 | $A, \tau, \beta$ |

### 13.2 使用FOK-TR方程分析TR信号

正如我们在前一章所看到的，分析TR-OSL信号最常用的方法是使用一级动力学模型和以下*FOK-TR方程*：

> **用于CCDA分析TR-OSL信号的FOK-TR方程**

$$I(t) = A(1 - \exp[-t/\tau]) \quad \text{对于 } t \leq t_0 \qquad (13.1)$$

$$I(t) = B \exp[-(t - t_0) / \tau] \quad \text{对于 } t > t_0 \qquad (13.2)$$

这里的拟合参数是发光衰减时间$\tau$和常数$A$、$B$。参数$t_0$代表LED开启时间间隔的持续时间。

大量实验工作表明，对于大多数未退火的石英样品，在20–300$^\circ$C的激发温度范围内，通过指数拟合获得的发光寿命从约42 $\mu$s平滑下降到几乎2 $\mu$s。此外，在大多数情况下，石英中实验TR-OSL信号的上升和衰减部分得出相同的发光寿命。

代码13.1拟合了一个沉积石英的TR-OSL曲线，该石英使用60 $\mu$s脉冲、300 $\mu$s动态范围和$10^6$次扫描进行测量，之前接受了7 Gy的β剂量。有关图13.2中实验数据的更多细节，请参见Chithambo等人[1]。TR-OSL信号的上升部分得出寿命为$\tau = 33.6 \pm 4.0$ $\mu$s，而信号的衰减部分得出发光寿命为$\tau = 34.9 \pm 1.3$ $\mu$s。在此示例中，两个寿命在实验误差范围内彼此一致。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_354_0.png)

**图13.2** 使用60 $\mu$s脉冲的沉积石英TR-OSL曲线示例，使用FOK-TR方程拟合。更多细节请参见Chithambo等人[1]。

### 代码13.1 沉积石英中TR-OSL的分析

```python
# Analysis of TR-OSL in sedimentary quartz
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
from prettytable import PrettyTable
data = np.loadtxt('chithamboTROSLqzdata.txt')
x_data,y_data = data[:, 0][0:27], data[:, 1][0:27]
plt.plot(x_data,y_data,"o")
def SEfit(x_data,N,Dc):
    u=N*(1-np.exp(-x_data/np.abs(Dc)))
    return u
init_vals=[200,40]
params, cov = optimize.curve_fit(SEfit,
x_data, y_data,p0=init_vals)
dN = round(np.sqrt(cov[0][0]),1)
dDo = round(np.sqrt(cov[1][1]),1)
x_vals=np.arange(0,60,1)
plt.plot(x_vals, SEfit(x_vals, *params[0:2]),c="b",
label='SE fit')
plt.scatter(x_data, y_data, label='Experiment')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylim(0,260)
plt.ylabel('TR-OSL [a.u.]')
plt.xlabel('Time [$\mu$s]')
plt.title('TR-OSL sedimentary quartz')
plt.text(200,150,'470 nm LEDs')
plt.tight_layout()
myTable = PrettyTable(["N", "dN","tau (microsec.)",
"d(tau) (microsec.)"])
myTable.add_row([round(params[0],1),dN,round(params[1],1),dDo])
x_data,y_data = data[:, 0][28:99], data[:, 1][28:99]
plt.plot(x_data,y_data,"o")
def decayfit(x_data,N,Dc):
    u=N*(np.exp(-x_data/np.abs(Dc)))
    return u
init_vals=[200,40]
params, cov = optimize.curve_fit(decayfit,
x_data, y_data,p0=init_vals)
dN = round(np.sqrt(cov[0][0]),1)
dDo = round(np.sqrt(cov[1][1]),1)
x_vals=np.arange(60,300,1)
plt.plot(x_vals, decayfit(x_vals, *params[0:2]),c="b")
plt.scatter(x_data, y_data)
plt.tight_layout()
myTable.add_row([round(params[0],1),dN,round(params[1],1),dDo])
print(myTable)
plt.show()
```

| N | dN | tau (microsec.) | d(tau) (microsec.) |
|---|---|---|---|
| 235.9 | 14.2 | 33.6 | 4.0 |
| 1099.0 | 98.2 | 34.9 | 1.3 |

在下一节中，我们将讨论热猝灭对热释光辉光曲线分析的影响。

### 13.3 热猝灭对热释光辉光曲线的影响

在本节中，我们通过分析Subedi等人[2]的一组实验数据，来展示热猝灭如何影响热释光辉光曲线的形状和强度。在一项详细研究中，这些作者研究了不同来源的几种石英样品，包括未退火和退火的天然及合成石英样品，以及加热速率$\beta = 0.25 - 10$ K/s。

代码13.2和图13.3展示了热猝灭如何影响从初始升温法获得的$E$值以及热释光辉光曲线下的面积。实验数据是从Subedi等人[2]数字化复制的。

图13.3a显示，当使用多种加热速率测量石英的热释光辉光曲线时，热释光峰的形状和高度会受到热猝灭的影响。随着加热速率的增加，热释光峰向右移动至更高温度，最大热释光强度急剧下降约50%。

图13.3b显示了(a)中热释光辉光曲线初始升温分析的阿伦尼乌斯图，该初始升温分析的结果如图13.3d所示。从(b)中初始升温法获得的$E$值随着加热速率$\beta$的增加而减小。人们通常期望$E$值与加热速率无关，而这种$E$值的减小是本实验中存在热猝灭的标志之一。

图13.3c显示，热释光辉光曲线下的总面积也随着加热速率的增加而减小。人们通常也期望总面积与加热速率无关，因为总面积与

## 13.3 热猝灭对热释光发光曲线的影响

![](img/6c9bb36e5edd70ac8a86661c479d11aa_357_0.png)

图 13.3 热猝灭对石英热释光发光曲线的影响，使用 $\beta = 0.25 - 10$ K/s 范围内的多种升温速率进行测量。**a** 随着升温速率增加，热释光峰向右移动至更高温度，且强度降低。**b** 对 **a** 中数据进行初始上升法分析的阿伦尼乌斯图。**c** 由于热猝灭，曲线下的面积也随升温速率增加而减小。**d** 由 **b** 中初始上升法获得的 $E$ 值，也因热猝灭而随 $\beta$ 增加而减小。更多细节参见 Subedi 等人 [2]。

被捕获电子的初始浓度（参见第 2 章的讨论）。这些实验的完整细节参见 Subedi 等人 [2]。

随着升温速率 $\beta$ 增加，$E$ 值*和*总面积同时减小，这可以作为实验材料中是否存在热猝灭现象的简易检验方法。

Petrov 和 Bailiff [3, 4] 详细研究了热猝灭如何导致观测到的陷阱激活能 $E$ 降低，并提出了一种校正实验获得的 $E$ 值的方法。

### 代码 13.2 热猝灭对石英热释光发光曲线的影响

```python
# The effect of thermal quenching on TL glow curve for quartz
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import stats

def fn1():
    for i in range(len(files)):
        data = np.loadtxt(files[i])
        x_data, y_data = data[:, 0], data[:, 1]
        plt.plot(x_data, y_data, 'o-')
        area[i] = np.sum([x_data[u] * y_data[u] for u in range(len(x_data))])
        Tmax[i] = x_data[np.argmax(y_data)]

def fn2():
    for i in range(len(files)):
        data = np.loadtxt(files[i])
        x_data, y_data = data[:, 0][lowpts[i]:hipts[i]], data[:, 1][lowpts[i]:hipts[i]]
        x_data = [1 / (8.617e-5 * u) for u in np.array(x_data)]
        y_data = np.log(y_data)
        plt.plot(x_data, y_data)
        slope, intercept, r_value, p_value, std_err = stats.linregress(x_data, y_data)
        fit = [x * slope + intercept for x in x_data]
        plt.plot(x_data, fit, 'o-')
        slope, std_err = np.round(slope, 2), np.round(std_err, 2)
        Evalues[i] = round(slope, 3)
        dEvalues[i] = round(std_err, 3)

files = ('B2qz025.txt', 'B2qz05.txt', 'B2qz2.txt', 'B2qz5.txt', 'B2qz10.txt')
plt.subplot(221)
plt.title('(a)')
plt.ylabel('TL signal [a.u.]')
plt.xlabel(r'Temperature [K]')
plt.ylim(0, 22)
plt.text(350, 17, '0.25-10 K/s')
area = [0 for x in range(len(files))]
Tmax = [0 for x in range(len(files))]
fn1()

plt.subplot(222)
plt.title('(b)  Initial rise')
plt.ylabel('TL [a.u.]')
plt.xlabel(r'Temperature [K]')
Evalues = [0 for x in range(len(files))]
Rvalues = [0 for x in range(len(files))]
dEvalues = [0 for x in range(len(files))]
lowpts = [3 for x in range(len(files))]
hipts = [9 for x in range(len(files))]
fn2()

plt.subplot(223)
plt.plot(Tmax, np.array(area) / 1e5, 'o')
plt.xlabel(r'T$_{max}$ [K]')
plt.ylabel(r'Area of TL peak [a.u.]')
plt.text(330, .2, "Thermal quenching")
plt.text(330, .08, "of TL area")
plt.title('(c)')
plt.ylim(0, 1)

plt.subplot(224)
plt.ylim(0, 1.2)
plt.title('(d)')
plt.text(330, .3, "Thermal quenching")
plt.text(330, .15, "of Energy E")
plt.plot(Tmax, -np.array(Evalues), 'r^')
plt.xlabel(r'T$_{max}$ [K]')
plt.ylabel(r'Energy E [eV]')
plt.tight_layout()
plt.show()
```

## 13.4 评估热猝灭参数 $C$、$W$ 和 $E_{th}$

本节我们将展示如何从图 13.4 所示的实验 TR-OSL 数据中评估热猝灭参数 $C$、$W$ 和 $E_{th}$。这些数据在前一章中也已讨论，涉及热猝灭对积分 OSL 信号和发光寿命的影响。实验使用 Al$_2$O$_3$:C 进行（Pagonis 等人 [5]）。

图 13.4a 显示了积分 TR-OSL 强度随激发温度 $T$ 的变化，图 13.4b 显示了实验发光衰减时间参数 $\tau$ 随 $T$ 的变化。

在前一章中，我们看到*积分* TR-OSL 强度 $I_{\text{total}}$ 随激发温度 $T$ 的变化遵循以下解析方程：

$$I_{\text{total}}(T) = B \frac{\exp(-E_{\text{th}}/kT)}{1 + C \exp(-W/kT)} \quad (13.3)$$

其中 $B$ 是常数，$W$ (eV) 是前一章描述的热猝灭过程的激活能，$C$ 是无量纲常数，$E_{\text{th}}$ (eV) 是与低激发温度 $T$ 下发光强度增加相关的热激活能（见图 13.4a）。类似地，随着激发温度 $T$ 增加，发光寿命 $\tau$ 按以下方式减小：

$$\tau(T) = D \frac{1}{1 + C \exp(-W/kT)} \quad (13.4)$$

代码 13.3 和图 13.4 展示了如何通过拟合图 13.4 的实验 TR-OSL 数据来评估热激活能 $E_{\text{th}}$、无量纲常数 $C$ 和热猝灭激活能 $W$，结果如图 13.5 所示。

具体而言，$C$ 和 $W$ 的值是通过使用方程 (13.4) 拟合图 13.4b 中发光寿命数据的*下降*部分获得的。最佳拟合如图 13.5a 中的实线所示，热猝灭激活能的最佳拟合值为 $W = 1.000 \pm 0.001$ eV，无量纲常数的最佳拟合值为 $C = 3.9 \times 10^{11}$。

热辅助过程的热激活能 $E_{th}$ 是通过对图 13.4a 中积分强度数据的*上升*部分进行阿伦尼乌斯分析获得的。阿伦尼乌斯图的最佳拟合如图 13.5b 所示，通过线性回归分析获得的最佳拟合热激活能值为 $E_{th} = 0.070 \pm 0.002$ eV。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_360_0.png)

**图 13.5** 热猝灭参数 $C$、$W$、$E_{th}$ 的实验测定。**a** $C$ 和 $W$ 的值是通过使用方程 (13.4) 拟合图 13.4b 中数据的*下降*部分获得的。最佳拟合由实线表示。**b** 热激活能 $E_{th}$ 是通过对图 13.4a 中数据的*上升*部分进行阿伦尼乌斯分析，使用方程 (13.3) 获得的。更多细节参见 Pagonis 等人 [5]。

### 代码 13.3 氧化铝中 TR-OSL 实验数据分析

```python
# Analysis of TR-OSL experimental data in alumina
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from prettytable import PrettyTable

data = np.loadtxt('aluminaxy1.txt')
x_data, y_data = np.array(data[:, 0][8:20]), np.array(data[:, 1][8:20])
kB = 8.617e-5

def tq(x_data, N, c, W):
    return N / (1 + c * np.exp(-W / (kB * (273 + x_data))))

params, cov = optimize.curve_fit(tq, x_data, y_data, bounds=(0, [.04, 1e12, 1]))
plt.subplot(1, 2, 1)
plt.plot(x_data, y_data, "o", c='black', label='Experimental')
plt.plot(x_data, tq(x_data, *params), label='Best fit', c='r', linewidth=2)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel(r'Luminescence Lifetime $\tau$ [s]')
plt.xlabel(r'Stimulation Temperature [$^{\circ}C$]')
plt.title('(a)    Finding C,W')
plt.text(90, .02, "Luminescence")
plt.text(90, .017, r'lifetime $\tau$')
C, W = format(params[1], "10,1E"), round(params[2], 4)
dC = round(np.sqrt(cov[1][1]), 4)
dW = round(np.sqrt(cov[2][2]), 3)

data = np.loadtxt('aluminaxy2.txt')
x0, y0 = np.array(data[:, 0]), np.array(data[:, 1])
x_data = 1 / (kB * (273 + np.array(x0)[4:10]))
y_data = np.log(np.array(y0)[4:10])

def arrh(x_data, slope, inter):
    return slope * x_data + inter
```

![](img/6c9bb36e5edd70ac8a86661c479d11aa_361_0.png)

## 13.5 长石 TR-IRSL 数据分析

在上一章中，我们讨论了以下用于分析短红外脉冲期间及之后光强的 *EST-TR 解析方程*，这些方程基于从激发态到基态发生弱退激的假设推导得出（Pagonis 等人 [6]）：

# 脉冲期间及之后 TR-IRSL 信号的 EST-TR 方程

$I_{\text{ON}}(t) = I_0 \left\{ 1 - \exp \left( -\rho' \ln [z \, s \, t]^3 \right) \right\} \quad t < t_0 \quad (13.5)$

$I_{\text{OFF}}(t) = I_0 \left\{ \exp \left( -\rho' \ln [z \, s \, t]^3 \right) - \exp \left( -\rho' \ln [z \, s \, (t + t_0)]^3 \right) \right\} \quad t > t_0 \quad (13.6)$

这些方程中的参数包括：饱和强度 $I_0$、无量纲正电荷密度 $\rho'$、激发时间 $t$ (s)、隧穿频率 $s$ (s$^{-1}$)、红外脉冲持续时间 $t_0$ (s)，以及 Jain 等人 [7] 模型中的常数 $z = 1.8$。

代码 13.4 和图 13.6 展示了对 Morthekai 等人 [8] 首次发表的碱性长石微斜长石样品 FL1（一件博物馆馆藏长石标本）的 TR-IRSL 数据拟合。更多分析细节，请参阅 Pagonis 等人 [6]。测量在配备集成脉冲选项（用于控制红外 LED）和光子计时器附件（用于记录 TR-IRSL 脉冲）的 Risø TL/OSL-20 读数仪上进行。图 13.6 中的 TR-IRSL 信号是在 50°C 的激发温度下测量的，此前样品接受了 61.8 Gy 的剂量，并在 280°C 下预热了 60 秒。实验采用的开启时间为 50 μs，关闭时间为 100 μs。

代码 13.4 的第一部分使用方程 (13.5) 拟合图 13.6a 中的 LED 开启数据。从 LED 开启数据分析得到的最佳拟合参数为 $\rho' = 0.025 \pm 0.002$，频率因子 $s = (2.8 \pm 0.2) \times 10^6$ s$^{-1}$。代码 13.4 的第二部分使用这些*相同*的参数值 $\rho'$ 和 $s$，将图 13.6b 中的 LED 关闭数据与方程 (13.6) 进行比较。结论是，EST-TR 方程 (13.5) 和 (13.6) 可以通过使用单一组参数 $\rho'$ 和 $s$ 来描述图 13.6 中的 LED 开启和 LED 关闭信号。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_363_0.png)

图 13.6 使用解析方程 (13.5) 和 (13.6) 拟合微斜长石样品 FL1 的 TR-IRSL 数据。a 红外激发开启 b 激发关闭。更多细节请参阅 Pagonis 等人 [6]

# 代码 13.4 使用解析方程拟合微斜长石 TR-IRSL 数据

```python
# Analysis of TR-IRSL in microcline feldspar quartz
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
from prettytable import PrettyTable
data = np.loadtxt('FL1ONdata.txt')
z=1.8
x_data, y_data = np.array(data[:, 0]), np.array(data[:, 1])
def TRfit(x_data, imax, rho, s):
    u=imax*(1-np.exp (-rho*(np.log(1 +z* s* x_data)) **3.0))
    return u
init_vals=[1,.007,10]
params, cov = optimize.curve_fit(TRfit, x_data, y_data, p0=init_vals)
plt.subplot(1,2, 1)
x_vals=np.arange(0,50,1)
plt.plot(x_vals, TRfit(x_vals, *params),c="black",label='Analytical fit')
plt.scatter(x_data, y_data, c="g",label='Experiment')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylim(0,1.2)
plt.ylabel('TR-IRSL [a.u.]')
plt.xlabel('Time [$\mu$s]')
plt.title('(a) LED ON period')
imax=round(params[0],1)
rho=round(params[1],3)
s=params[2]
x_vals=np.arange(0,105,1)
data = np.loadtxt('FL1OFFdata.txt')
x_data, y_data = np.array(data[:, 0]), np.array(data[:, 1])
u=imax*((np.exp (-rho*(np.log(1 +z* s* x_vals)) **3.0))-(np.exp (-rho*(np.log(1 +z* s* (x_vals+50)) **3.0))))+.02
plt.subplot(1,2, 2)
plt.plot(x_vals, u,c="green",label='Analytical fit')
plt.scatter(x_data, y_data, c='r',label='Experiment')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylim(0,1.2)
plt.ylabel('TR-IRSL [a.u.]')
plt.xlabel('Time [$\mu$s]')
plt.title('(b) LED OFF period')
plt.text(20,0.5,'TR-IRSL microcline')
plt.tight_layout()
s=format(params[2]*1e6,'10.1E')
ds = format(np.sqrt(cov[2][2])*1e6,'10.1E')
drho = round(np.sqrt(cov[1][1]),3)
myTable=PrettyTable(["LED","imax", "rho", "d(rho)","s (s^-1)","ds (s^-1)"])
myTable.add_row(["ON",imax,rho,drho, s, ds])
print(myTable)
plt.show()
```

| LED | imax | rho | d(rho) | s (s^-1) | ds (s^-1) |
|---|---|---|---|---|---|
| ON | 1.0 | 0.025 | 0.002 | 2.8E+06 | 2.2E+05 |

Pagonis 等人 [6] 分析的第二个样品是来自东格陵兰 Jameson Land 冰川-河流沉积物的富钾长石组分 (K-AlSi₃O₈)（实验室代码 951002FK）。其 TR-IRSL 曲线形状与样品 FL1 不同，是在 50°C 的激发温度下测量的，此前样品接受了 70 Gy 的剂量，然后在 250°C 下预热了 60 秒，采用的开启时间为 500 μs，关闭时间为 300 μs。通过在 250°C 的高温下对样品进行红外照射，随后将样品从室温加热至 500°C，以擦除自然发光信号。对于样品 951002FK，总激发时间为 10 秒，信号在紫外波段检测，其最佳拟合结果如图 13.7 所示。

最佳拟合参数如代码 13.4 所示，从信号的 LED 开启时间段（图 13.7a）评估得出。最佳拟合值为频率因子 $s = (2.3 \pm 0.1) \times 10^6$ s$^{-1}$，无量纲受主密度 $\rho' = 0.019 \pm 0.001$。再次证明，EST-TR 方程 (13.5) 和 (13.6) 可以通过使用单一组参数 $\rho'$ 和 $s$ 来描述 LED 开启和 LED 关闭信号。

Pagonis 等人 [6] 分析的一个重要结论是，激发期的持续时间明显影响 LED 关闭后脉冲的衰减速率和形状。这是因为随着激发时间的增加，最近邻距离分布的峰值发生了渐进式偏移。这也与石英的情况形成对比，在石英中，脉冲的衰减速率与激发期的持续时间无关（Pagonis 等人 [9]）。从实际角度来看，在尝试使用同一组模型参数拟合 TR 信号的两个部分时，可能会存在一些差异。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_366_0.png)

图 13.7 使用解析方程 (13.5) 和 (13.6) 拟合富钾长石 TR-IRSL 数据。a 红外激发开启 b 激发关闭。更多细节请参阅 Pagonis 等人 [6]

拟合参数之间的这种差异很可能表明，在复合之前，通过带尾态的迁移存在显著贡献。

## 13.6 使用拉伸指数分析 TR 数据

在上一章中，我们注意到经验拉伸指数方程已被用作拟合 TR 实验弛豫期（LED 关闭）TR-OSL 和 TR-IRSL 信号的替代方法：

$I(t) = A \exp\left[-(t/\tau)^\beta\right]$ (13.7)

在本节中，我们分析来自样品 FL1 TR-IRSL 信号 LED 关闭期的 TR 数据。

代码 13.5 和图 13.8 展示了对 Morthekai 等人 [8] 和 Pagonis 等人 [10] 研究的样品 FL1，在脉冲弛豫期拟合 TR-IRSL 信号的结果。这些作者使用指数函数与拉伸指数函数之和来拟合在升高激发温度下测量的长石 TR-IRSL 数据。具体来说，他们使用的方程为：

$I(t) = A \exp\left[-(t/\tau_1)^\beta\right] + (1 - A) \exp\left[-t/\tau_2\right]$ (13.8)

## 13.8 Pagonis等人[10]研究的样品FL1在脉冲弛豫期间的TR-IRSL信号拟合。数据采用衰减指数与拉伸指数函数的线性组合进行拟合

从代码13.5获得的最佳拟合参数为：振幅 $A = 0.98$（任意单位），拉伸指数衰减时间 $\tau_1 = 2.50 \pm 0.01$ s，指数衰减时间 $\tau_2 = 376 \pm 7$ s，以及拉伸指数系数 $\beta = 0.573 \pm 0.002$。

Pagonis等人[10]在Jain和Ankjargaard[11]对长石时间分辨信号进行详细研究的框架内解释了公式(13.8)。具体而言，公式(13.8)中的两个分量被解释为时间分辨信号中的“快速”和“慢速”分量。根据他们的解释方案，快速TR-IRSL分量源于更局域化的复合过程。相比之下，时间分辨信号中的“慢速”分量源于通过带尾态的电荷传输，这是由声子辅助扩散（PAD）机制引起的。

## 代码13.5 使用指数加拉伸指数拟合TR-IRSL数据

```python
#Fit TR-IRSL signal with stretched exponential plus exponential
from scipy import optimize
import numpy as np
import matplotlib.pyplot as plt
from prettytable import PrettyTable
from scipy.special import lambertw
import warnings
data = np.loadtxt('t100.txt')
```

## 13.6 使用拉伸指数分析TR数据

```python
x_data,y_data=data[:,0], data[:,1]
y_data=y_data/max(y_data)
def STRETCH(t, A,tau,beta,tau2):
    CW=A*np.exp(-(t/tau)**beta)+ (1-A)*np.exp(-t/tau2)
    return CW
def total_CW(t, *inis):
    u=np.array([0 for i in range(len(x_data))])
    As, taus,betas,taus2=  inis
    for i in range(nPks):
        u=u+STRETCH(t,As,taus,betas,taus2)
    return u
P=int(max(x_data))
t = np.linspace(0, P, P)
nPks=1
inis=[.5,10,.5,100]
params, cov = optimize.curve_fit(total_CW,
x_data,y_data,p0=inis,maxfev=10000)
plt.scatter(x_data, y_data,c='r',label='FL1 feldspar TR-IRSL ')
plt.plot(x_data, total_CW(x_data,
*params),c='black',label='Analytical equation')
for i in range(0,nPks):
    CWi=STRETCH(t, *params)
    plt.plot(t,CWi)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('CW-IRSL [a.u.]')
plt.xlabel('Time [$\mu$s]')
res=total_CW(x_data, *params)-y_data
FOM=100*np.sum(abs(res))/np.sum(y_data)
print('FOM=',round(FOM,1),' %')
As=round(params[0],2)
As2=round(params[3],4)
taus=round(params[1],1)
taus2=int(params[3])
dAs=round(np.sqrt(cov[0][0]),4)
dtaus=round(np.sqrt(cov[1][1]),2)
dbeta=round(np.sqrt(cov[2][2]),3)
beta=round(params[2],3)
dtaus2=int(np.sqrt(cov[3][3]))
myTable = PrettyTable([ "A (a.u.)",
'tau (s)','dtau','beta','dbeta','tau2','dtau2'])
myTable.add_row([As,taus,dtaus,beta,dbeta,taus2,dtaus2])
print(myTable)
plt.show()
```

```
FOM= 17.9  %
+-----------+-----------+-------+-------+-------+-------+--------+
| A (a.u.)  | tau (s)   | dtau  | beta  | dbeta | tau2  | dtau2  |
+-----------+-----------+-------+-------+-------+-------+--------+
|    0.98   |    2.5    |  0.01 | 0.573 | 0.002 |  376  |    7   |
+-----------+-----------+-------+-------+-------+-------+--------+
```

## 参考文献

1.  M.L. Chithambo, C. Ankjærgaard, V. Pagonis, Time-resolved luminescence from quartz: an overview of contemporary developments and applications. Phys. B Condens. Matter **481**, 8–18 (2016)
2.  B. Subedi, E Oniya, G.S. Polymeris, D. Afouxenidis, N.C. Tsirliganis, G. Kitis, Thermal quenching of thermoluminescence in quartz samples of various origin. Nucl. Instrum. Methods Phys. Res. Sect. B Beam Interact. Mater. Atoms **269**(6), 572–581 (2011)
3.  S.A. Petrov, I.K. Bailiff, Thermal quenching and the initial rise technique of trap depth evaluation. J. Lumin. **65**(6), 289–291 (1996)
4.  S.A. Petrov, I.K. Bailiff, Determination of trap depths associated with tl peaks in synthetic quartz (350–550 k). Radiat. Meas. **27**(2), 185–191 (1997)
5.  V. Pagonis, C. Ankjærgaard, M. Jain, R. Chen, Thermal dependence of time-resolved blue light stimulated luminescence in Al2O3:C. J. Lumin. **136**, 270–277 (2013)
6.  V. Pagonis, C. Ankjærgaard, M. Jain, M.L. Chithambo, Quantitative analysis of time-resolved infrared stimulated luminescence in feldspars. Phys. B Condens. Matter **497**, 78–85 (2016)
7.  M. Jain, B. Guralnik, M.T. Andersen, Stimulated luminescence emission from localized recombination in randomly distributed defects. J. Phys. Condens. Matter **24**(38), 385402 (2012)
8.  P. Morthekai, J. Thomas, M.S. Pandian, V. Balaram, A.K. Singhvi, Variable range hopping mechanism in band-tail states of feldspars: a time-resolved irsl study. Radiat. Meas. **47**(9), 857–863 (2012)
9.  V. Pagonis, J.L. Lawless, R. Chen, M.L. Chithambo, Analytical expressions for time-resolved optically stimulated luminescence experiments in quartz. J. Lumin. **131**(9), 1827–1835 (2011)
10. V. Pagonis, P. Morthekai, A.K. Singhvi, J. Thomas, V. Balaram, G. Kitis, R. Chen, Time-resolved infrared stimulated luminescence signals in feldspars: analysis based on exponential and stretched exponential functions. J. Lumin. **132**(9), 2330–2340 (2012)
11. M. Jain, C. Ankjærgaard, Towards a non-fading signal in feldspar: Insight into charge transport and tunnelling from time-resolved optically stimulated luminescence. Radiat. Meas. **46**(3), 292–309 (2011)

# 第14章
## 剂量测量材料的剂量响应：模型

## 14.1 引言

本章我们将讨论剂量测量材料剂量响应的理论和实验方面。这些方程将在下一章用于拟合实验数据。

第14.2节概述了常用于描述发光信号剂量响应的各种数学函数。随后在第14.3节中，我们一般性地讨论了固体在辐照过程中的陷阱填充过程，以及如何使用超线性指数 $g(D)$ 和超线性指数 $f(D)$ 从数学上描述各种非线性实验剂量响应。

第14.4节介绍了使用OTOR模型描述辐照阶段的数学框架，并讨论了新的Pagonis-Kitis-Chen方程（PKC），这是基于朗伯 $W$ 函数的该模型解析解。PKC方程与OTOR模型中微分方程的数值解进行了比较。文中给出了PKC和PKC-S方程的Python代码。

第14.5节考虑了Bowman和Chen[1]的模型，该模型将超线性剂量响应描述为样品辐照过程中两个电子陷阱之间竞争的结果。该模型导出了新的解析Pagonis-Kitis-Chen-超线性方程（PKC-S），用于描述超线性效应，该方程由Pagonis等人[2]近期提出。

本章在第14.6节以概述用于评估超线性指数 $f(D)$ 的解析方程作为结束。

图14.1和表14.1总结了本章使用的模型和解析方程。

表14.1 本章用于分析发光信号剂量响应的解析方程表

| 模型 | 解析方程 | 拟合参数 |
| :--- | :--- | :--- |
| 饱和指数 (OTOR) | SE 方程 (14.1) | $N, D_0$ |
| 饱和指数加线性 | SEL 方程 (14.2) | $B_1, B_2, D_0$ |
| 双饱和指数 | DSE 方程 (14.3) | $B_3, D_{01}, B_4, D_{02}$ |
| OTOR | PKC 方程 (14.16) | $N, D_c, R$ |
| TTOR | PKC-S 方程 (14.25) | $N, D_c, B, A_2/A_1$ |
| GOK剂量响应 (GOK) | GOK-DR 方程 (14.4) | $N, B, b$ |

## 14.2 发光信号剂量响应的数学表达式

最常用于拟合发光信号剂量响应的函数是饱和指数函数（SE）。SE在数学上描述了许多剂量测量材料的常见行为：在低剂量下呈线性剂量依赖性，随后趋近饱和。在特定的物理假设下，SE函数可以从OTOR模型推导出来。

## 14.3 ESR、TL 和 OSL 信号的非线性剂量响应

另外三个通用的剂量响应方程是饱和指数加线性函数（SEL）、双饱和指数（DSE）和 GOK-剂量响应（GOK-DR）方程。这些方程可以写成（Berger 和 Chen [3]，Guralnik 等人 [4]）：

$$\frac{n(D)}{N} = 1 - \exp\left[-\frac{D}{D_0}\right] \quad \text{SE} \quad (14.1)$$

$$\frac{n(D)}{N} = B_1 D + B_2 \left(1 - \exp\left[-\frac{D}{D_0}\right]\right) \quad \text{SEL} \quad (14.2)$$

$$\frac{n(D)}{N} = B_3 \left(1 - \exp\left[-\frac{D}{D_{02}}\right]\right) + B_4 \left(1 - \exp\left[-\frac{D}{D_{01}}\right]\right) \quad \text{DSE} \quad (14.3)$$

$$\frac{n(D)}{N} = \left[1 - (1 + B b D)^{-1/b}\right] \quad \text{GOK-DR} \quad (14.4)$$

其中 $n(D)/N$ 是陷阱填充比率，$N$ 是可用陷阱的总浓度，$D$ 是辐照剂量，SE 函数中的 $D_0$ 称为陷阱填充过程的特征剂量。$B_i$ ($i = 1 \dots 4$) 是常数，$D_{01}$ 和 $D_{02}$ 是两个具有剂量 $D$ 量纲的、表征样品的常数。根据经验法则，当使用 SE 函数拟合数据时，剂量响应通常在剂量达到约 $5D_0$ 后完全饱和。在 GOK-DR 模型的情况下，$b$ 是 GOK 参数，$B$ 是一个常数（Guralnik 等人 [4]）。

需要注意的是，SEL 和 DSE 被认为或多或少是经验性的解析方程，上述方程中的常数 $B_i$ 通常不被赋予直接的物理意义。

在近期的实验工作中，SEL 和 DSE 函数已被用于拟合实验 ESR 数据（Duval [5]，Trompier 等人 [6]）、OSL 数据（Lowick [7]，Timar-Gabor 等人 [8, 9]，Anechitei-Deacu 等人 [10]，Fuchs [11]，Li 等人 [12]）、TL 数据（Berger 和 Chen [3]，Berger [13]，Bösken 和 Schmidt [14]）以及 ITL 数据（Vandenberghe 等人 [15]）。

TL、OSL 和 ESR 信号的剂量响应通常显示为这些信号强度随辐照剂量变化的图表。实验上，研究人员可以测量两种类型的剂量响应。第一类实验通过使用 ESR 或光吸收技术，测量*辐照结束时*俘获电荷随辐照剂量的变化。在第二类实验中，俘获电荷是在*两个组合阶段结束时*测量的，即辐照之后对样品进行热或光激发（Pagonis 等人 [2]）。

剂量响应图在辐射剂量学和发光测年中具有根本重要性。这些现象的一个理想特性是剂量依赖性在很宽的范围内是线性的。然而，剂量学材料表现出许多不同类型的剂量响应。

非线性剂量响应通常分为*超线性*（或*超线性*），意味着对剂量的依赖快于线性，以及*亚线性*，意味着对剂量的依赖低于线性。

剂量学材料中的典型例子可能是低剂量下的超线性行为，或者低剂量下的线性行为在高剂量下变为超线性。一些材料从最低剂量开始就表现出亚线性剂量依赖性，而另一些材料则表现出线性和/或超线性范围，随后是亚线性行为。在许多情况下，剂量响应显示出饱和效应，此时俘获态和复合中心达到饱和，这导致剂量依赖性出现平台期。最后，一些材料可能表现出 TL/OSL/ESR 的非单调剂量依赖性，其中信号在某个剂量达到最大值，然后在更高剂量下降低（Chen 和 Pagonis [16]）。

如果我们考虑只有一个俘获态和一种复合中心的非常简单的 OTOR 模型，预期会出现从线性到饱和的行为。然而，在实际材料中，我们有许多俘获态和复合中心，竞争效应变得非常重要。竞争的存在导致了与 TL/OSL/ESR 相关的许多不同物理现象，包括不同类型的剂量响应。

一般来说，模拟和实验表明，激发过程中的竞争可以产生一种超线性行为，而读出过程中的竞争则产生另一种依赖关系。此外，模拟表明，两种类型竞争的组合可能导致不同的剂量响应（Chen 和 Pagonis [16]）。

对超线性给出了不同的定义。例如，如果通过最大强度 $I_{max}$ 来测量 TL 强度，呈现这种特性的一种方式（例如参见 Halperin 和 Chen [17]，其中超线性从最低剂量开始）是通过表达式：

$$I_{max} = a D^k$$

其中 $D$ 是施加的剂量，$a$ 是比例因子，$k$ 是一个常数。$k > 1$ 的值意味着依赖是超线性的，而 $k < 1$ 意味着亚线性，显然 $k = 1$ 意味着线性依赖。当这种行为发生在某个剂量范围内时，在双对数坐标上绘制 $I_{max}$ 随 $D$ 变化的图，预期会得到一条斜率为 $k$ 的直线。例如，Halperin 和 Chen [17] 报道了在紫外线辐照的半导体金刚石中存在 $k \cong 3$ 的强超线性。

Chen 和 McKeever [18] 给出了一个更普遍的定义，他们提出了一个归一化量，该量在数值上评估超线性的程度，并且在方程 (14.5) 的特殊情况下也会达到 $k$ 的值。他们将*超线性指数*（或超线性因子）$g(D)$ 定义为：

$$g(D) = \frac{DS''(D)}{S'(D)} + 1. \tag{14.6}$$

其中 $S(D)$ 是表征样品的剂量响应函数。这里 $S'(D)$ 和 $S''(D)$ 是 $S(D)$ 的一阶和二阶导数。条件 $g(D) > 1$ 表示超线性，$g(D) = 1$ 表示线性范围，而 $g(D) < 1$ 表示亚线性。$g(D)$ 是一个无量纲函数，对于方程 (14.5) 的表达式，甚至对于 $S(D) = aD^k + b$，都得到 $g(D) = k$。

许多材料，包括 LiF:Mg,Ti，具有在低剂量下剂量依赖性是线性的特性，随后在饱和效应出现之前进入一个非线性（即超线性）区域（例如参见 Zimmerman [19]）。Chen 和 McKeever [18] 建议使用术语*超线性*来描述测量量高于初始范围延续部分的这一特性。其他作者，例如 Horowitz [20] 和 Mische 与 McKeever [21] 通过定义无量纲量来量化这一特性：

$$f(D) = \frac{[S(D)/D]}{[S(D_1)/D_1]}, \tag{14.7}$$

这些作者称之为*超线性指数*（或超线性因子，或超线性剂量响应函数）。这里 $D_1$ 是初始线性范围内的归一化剂量。这个定义显然仅在低剂量区域存在这样的初始范围时才适用。应该注意的是，在文献中，术语超线性（superlinearity）和超线性（supralinearity）经常可以互换使用。

*超线性指数* $f(D)$ 的解析方程在第 14.6 节中给出。

在下一节中，我们将介绍最近推导出的基于 Lambert W 函数的解析剂量响应 PKC 方程。

## 14.4 OTOR 模型中的剂量响应：PKC 解析解

在 OTOR 模型的辐照阶段，控制电子在俘获能级、复合中心和导带之间流动的微分方程是（Chen 和 Pagonis [16]）：

$$\frac{dn}{dt} = A_n(N - n)n_c, \tag{14.8}$$

$$\frac{dm}{dt} = B(M - m)n_v - A_mmn_c, \tag{14.9}$$

$$\frac{dn_c}{dt} = X - A_n(N - n)n_c - A_mmn_c, \tag{14.10}$$

$$\frac{dn_v}{dt} = \frac{dn}{dt} + \frac{dn_c}{dt} - \frac{dm}{dt}. \tag{14.11}$$

$$m + n_v = n + n_c. \tag{14.12}$$

这里 $n$ ($\text{cm}^{-3}$) 和 $m$ ($\text{cm}^{-3}$) 分别是陷阱中电子和复合中心中空穴的浓度，$N$ 和 $M$ ($\text{cm}^{-3}$) 分别是俘获态和复合中心的总浓度。$n_c$ ($\text{cm}^{-3}$) 和 $n_v$ ($\text{cm}^{-3}$) 分别是自由电子和空穴的浓度。$A_n$ ($\text{cm}^3\text{s}^{-1}$) 是电子的再俘获系数，$A_m$ ($\text{cm}^3\text{s}^{-1}$) 是电子的复合系数，$B$ ($\text{cm}^3\text{s}^{-1}$) 是中心俘获空穴的系数。$X$ ($\text{cm}^{-3}\text{s}^{-1}$) 与激发的剂量率成正比，实际上表示激发辐照每单位体积每秒产生的电子-空穴对速率。方程 (14.12) 是电荷中性条件。

上述方程组无法解析求解。相反，人们使用准平衡（QE）假设，将它们转换为一个单一的微分方程，如下所示（Chen 和 Pagonis [16]）。通过在方程 (14.10) 中设 $dn_c/dt = 0$，我们找到 $n_c$，并得到以下单个微分方程：

$$\frac{dn}{dt} = \frac{(N - n)A_n}{(N - n)A_n + n A_m} X \tag{14.13}$$

这个方程之前由 Lawless 等人 [22] 推导并积分，他们表明它可以通过分离变量轻松积分，得到：

$$Xt = n + \frac{A_m}{A_n} \left[ -N \ln \left( 1 - \frac{n}{N} \right) - n \right] \tag{14.14}$$

乘积 $D = Xt$ 代表样品接收到的辐照剂量，通过在此方程中引入无量纲再俘获比 $R = A_n/A_m$，我们得到：

$$D = n + \frac{1}{R} \left[ -N \ln \left( 1 - \frac{n}{N} \right) - n \right] \tag{14.15}$$

这是一个关于 $D(n)$ 的方程，之前的研究人员已经对其进行了数值反演，以绘制反函数 $n(D)$。Lawless 等人 [22] 开发了该方程在低剂量和高剂量下的*近似*解。最近，Pagonis 等人 [23] 使用 Lambert $W$ 函数开发了该方程的*精确*解析解 $n(D)$。我们将以下称为 *Pagonis-Kitis-Chen 方程 (PKC)*：

## 14.4 OTOR 模型中的剂量响应：PKC 解析解

> **OTOR 模型中当 $n(0) = 0$ 时的 PKC 方程 $n(D)$**

$$\frac{n(D)}{N} = 1 + \frac{1}{1 - R} W \left[ (R - 1) \exp \left( R - 1 - D/D_c \right) \right]$$

(14.16)

其中常数 $D_c$ 定义为

$$D_c = N/R$$

(14.17)

PKC 方程 (14.16) 是 OTOR 模型辐照阶段的一个新的解析表达式，它利用朗伯 $W$ 函数给出了陷阱填充比 $n(D)/N$ 作为剂量 $D$ 的函数。它表明函数 $n(D)/N$ 仅依赖于两个参数，即再俘获比 $R$ 和常数 $D_c = N/R$。参数 $D_c$ 与剂量 $D$ 具有相同的单位，并取决于材料的物理特性 $R, N$。

从物理角度来看，再俘获比参数 $R$ 可以取*任何*正实数值，包括 $R > 1$ 的值。$R = 0$ 和 $R = 1$ 的值分别对应于一级和二级动力学。此外，在某些物理假设下，$R$ 在 0 到 1 之间的值对应于经验性的通用中间动力学级数（例如参见 Kitis 等人 [24] 中的讨论）。

正如从物理角度所预期的那样，接近饱和的过程以及 $n(D)$ 函数的形状取决于再俘获的量，即取决于比值 $R$ 的值。在原点处，剂量 $D = 0$ 且 $n(0) = 0$。Python 函数 `lambertw(x)` 和 `wrightomega(x)` 在第 2 章中已详细讨论，后者因其简单性在前面的章节中更受青睐。然而，`wrightomega(x)` 函数只能用于 x 的正值，因此不能用于实现 PKC 方程 (14.16)，因为当 $R < 1$ 时，`wrightomega(x)` 的参数将为负。因此，在本章和第 15 章中，我们将使用 `lambertw(x)` 函数而不是 `wrightomega(x)` 函数来实现 PKC 和 PKC-S 函数。

代码 14.1 和图 14.2 展示了使用 `lambertw` 函数中朗伯函数的实现来绘制解析方程 (14.16) 的图形。此示例还使用函数 `odeint()` 绘制了微分方程 (14.13) 的数值解。正如预期的那样，解析方程 (14.16) 与微分方程的数值解完全相同。模型中的参数为 $R = 0.1$, $N = 10^{10}$ (cm$^{-3}$) 和 $X = 10^{10}$ (cm$^{-3}$s$^{-1}$)。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_377_0.png)

图 14.2 OTOR 模型中的剂量响应，使用朗伯解析解 PKC 方程 (14.16)。解析解（实线）与微分方程 (14.13) 的数值解（以三角形表示）进行了比较

## 代码 14.1 辐照：OTOR，朗伯解析解

```python
# GOT MODEL- code for IRRADIATION Lambert solution
import numpy as np
from scipy.integrate import odeint
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy.special import lambertw
# Numerical parameters for GOT irradiation model.
N, R, X, n0 = 1E10, .1, 1e10, 0
t = np.linspace(0, 100, 100)
# The GOT model irradiation differential equation.
def deriv(y, t):
    n = y
    dndt = (N-n) * X*R / ((N - n) * R + n )
    return dndt
y0 = n0
ret = odeint(deriv, y0, t)
n = ret.flatten()
plt.plot(t, n, '^', lw=2, label='GOT model')
ret = odeint(deriv, y0, t)
#analytical n(t)
Dc = N/R
u = N * (1+np.real(lambertw(((R-1)*np.exp((R-1)-(t*X/np.abs(Dc))))/(1-R))))
plt.plot(t, u, label='PKC equation')
leg = plt.legend(loc='right')
leg.get_frame().set_linewidth(0.0)
plt.ylabel('Trap filling ratio, n/N')
plt.ylim(0,1.2e10)
plt.xlim(0,100)
plt.title('Dose response in GOT model, with PKC eqt')
plt.text(20,.6e10,'GOT model')
plt.text(20,.5e10,'Analytical solution')
plt.text(20,.4e10,'with Lambert')
plt.xlabel('Time [s]')
plt.tight_layout()
plt.show()
```

代码 14.2 和图 14.3a 展示了 PKC 方程 (14.16) 在三个再俘获比值 $R = 0.01, 0.5, 0.9$ 和固定特征剂量 $D_c = 20$ Gy 下的图形。随着 $R$ 值的增加，由于再俘获作用，剂量响应曲线需要更长时间才能达到饱和。

![](img/6c9bb36e5edd70ac8a86661c479d11aa_378_0.png)

图 14.3 a PKC 方程 (14.16) 在三个再俘获比值 $R = 0.01, 0.5, 0.9$ 和固定特征剂量 $D_c = 20$ Gy 下的图形。随着 $R$ 值的增加，由于再俘获作用，剂量响应曲线需要更长时间才能达到饱和。b PKC 方程在三个 $D_c = 5, 10, 20$ Gy 值和固定 $R = 0.01$ 下的图形。随着 $D_c$ 值的增加，剂量响应曲线需要更长时间才能达到饱和。

图 14.3b 展示了 PKC 方程在三个 $D_c = 5, 10, 20$ Gy 值和固定 $R = 0.01$ 下的图形。随着 $D_c$ 值的增加，剂量响应曲线需要更长时间才能达到饱和。

## 代码 14.2 PKC 方程的图形

```python
#plot dose response using PKC equation for different R, Dc
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import lambertw
import warnings
warnings.filterwarnings("ignore")
def PKC(R,Dc):
    u = (1+np.real(lambertw((R-1)*np.exp((R-1)-(D/np.abs(Dc)))))/(1-R))
    plt.plot(D,u/max(u),symbs[j-1], linewidth=2,
    label=labls[j-1])
Dc = 20
D = np.linspace(0, 100, 100)
Rs = [.01,.5,.9]
labls = ["R="+str(x) for x in Rs]
symbs = ['+-','^-','o-']
plt.subplot(1,2,1)
for j in range(1,4):
    PKC(Rs[j-1],Dc)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Dose [Gy]')
plt.text(45,.6,'PKC equation')
plt.ylabel('n(D)/N')
plt.title('(a)')
plt.subplot(1,2,2)
Dcs = [5,10,20]
labls = ['Dc='+str(x)+' Gy' for x in Dcs]
for j in range(1,4):
    PKC(0.01,Dcs[j-1])
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Dose [Gy]')
plt.ylabel('n(D)/N')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

如果陷阱最初不是空的（即 $n(0) = n_0 \neq 0$），则方程 (14.16) 的解为（Pagonis 等人 [23]）：

当 $n(0) \neq 0$ 时的 PKC 剂量响应方程

$$\frac{n(D)}{N} = 1 + \frac{1}{1-R} W \left[ (R-1) \exp \left( R - 1 - (D + D_{int}) / D_c \right) \right] \quad (14.18)$$

其中常数 $D_{int}$ 与辐照剂量 $D$ 具有相同的量纲，并由下式定义：

$$D_{int} = D_c [n_0/N + \ln(1 - n_0/N)] \quad (14.19)$$

方程 (14.18) 与方程 (14.16) 具有完全相同的数学形式，但沿水平剂量 $D$ 轴平移了由方程 (14.19) 给出的 $D_{int}$ 量。有关使用方程 (14.18) 拟合在 y 轴上具有非零截距的数据的示例，请参见 Pagonis 的著作 [25] 以及 Pagonis 等人的论文 [23]。

## 14.5 辐照阶段的竞争：PKC-S 方程

在本节中，我们考虑 Bowman 和 Chen [1] 的模型。该模型将超线性剂量响应描述为样品辐照阶段两个电子陷阱之间竞争的结果。图 14.4 展示了双陷阱单复合中心模型（TTOR）的示意图，以及样品辐照过程中的相关电子跃迁。TTOR 模型中控制两个俘获能级、复合中心以及导带（CB）和价带（VB）之间电子流动的微分方程为（Chen 和 Pagonis [16]）：

$$\frac{dn_1}{dt} = A_1(N_1 - n_1)n_c, \quad (14.20)$$

$$\frac{dn_2}{dt} = A_2(N_2 - n_2)n_c, \quad (14.21)$$

$$\frac{dn_c}{dt} = X - A_1n_c(N_1 - n_1) - A_2(N_2 - n_2)n_c - A_mmn_c, \quad (14.22)$$

$$\frac{dm}{dt} = -A_mmn_c + A_v(M - m)n_v, \quad (14.23)$$

$$m + n_v = n_1 + n_2 + n_c. \quad (14.24)$$

![](img/6c9bb36e5edd70ac8a86661c479d11aa_381_0.png)

**图 14.4** Bowman 和 Chen [1] 的 TTOR 模型，描述了辐照阶段的竞争效应。图中显示了辐照过程中的各种电子跃迁。跃迁 $X$：辐射产生电子-空穴对。跃迁 $A_v$ 和 $A_m$：空穴俘获和电子在复合中心（RC）的复合。跃迁 $A_1$, $A_2$：电子在剂量学陷阱和竞争陷阱中的俘获。更多细节，请参见 Pagonis 等人 [2]。

这里 $n_1$ (cm$^{-3}$), $n_2$ (cm$^{-3}$) 和 $m$ (cm$^{-3}$) 分别是两个陷阱中的电子浓度和复合中心中的空穴浓度，而 $N_1$, $N_2$, $M$ (cm$^{-3}$) 是两个俘获态和复合中心的总浓度。$n_c$ (cm$^{-3}$) 和 $n_v$ (cm$^{-3}$) 分别是自由电子和空穴的浓度。$A_1$ (cm$^3$s$^{-1}$), $A_2$ (cm$^3$s$^{-1}$) 是电子的俘获系数，$A_m$ (cm$^3$s$^{-1}$) 是电子的复合系数，$A_v$ (cm$^3$s$^{-1}$) 是中心处空穴的俘获系数。$X$ (cm$^{-3}$s$^{-1}$) 与激发的剂量率成正比，代表每单位体积每秒辐照产生的电子-空穴对速率。如果辐照时间为 $t$，则样品接收的剂量为 $D = Xt$ (cm$^{-3}$)。方程 (14.20) 和 (14.21) 表示电子从导带俘获到两个陷阱的过程。方程 (14.22) 和 (14.23) 分别描述了导带中电子浓度和复合中心中空穴浓度的变化率。方程 (14.24) 是电荷中性条件，假设陷阱和中心最初是空的。

在这个 TTOR 模型中，活性陷阱 $N_1$ 的超线性填充可以定性描述如下。在低剂量下，激发线性地填充两个陷阱，而在临界剂量下，竞争陷阱 $N_2$ 达到饱和，因此更多的电子可用于感兴趣的陷阱 $N_1$。这导致该陷阱的填充速度更快，在剂量响应曲线中，高于此临界剂量的过渡区域在剂量学陷阱也接近饱和之前，表现为超线性。

上述微分方程组无法解析求解，因此采用准平衡（QE）假设将其转化为单个微分方程。具体而言，Bowman 和 Chen [1] 运用 QE 假设，以隐式参数函数的形式求得了 $n_1(t)$ 和 $n_2(t)$ 的解，其中 $D(n_1)$ 和 $D(n_2)$ 为辐照剂量 $D$ 的函数。

近期，Pagonis 等人 [2] 通过参数 $A_2/A_1$ 的级数展开，反转了这些参数方程，将其转化为实用的形式 $n_1(D)$ 和 $n_2(D)$。这些作者得到了以下描述剂量计陷阱非线性剂量响应的 Pagonis-Kitis-Chen-超线性（$PKC-S$）方程：

> **超线性剂量响应的 PKC-S 方程**

$$\frac{n}{N} = 1 - \left( \frac{1}{B} W \left[ B \exp(B) \exp(-D/D_c) \right] \right)^{A_2/A_1}$$

(14.25)

其中两个常数 $B$、$D_c$ 为：

> $$B = \frac{N_1(A_1 - A_m)}{A_2 N_2 + A_m N_1}$$

(14.26)

$$D_c = \frac{A_2 N_2 + A_m N_1}{A_1}$$

(14.27)

在这个相当简单的方程 (14.25) 中，剂量响应 $n(D)/N$ 仅依赖于三个参数：常数 $A_2/A_1$、$B$ 和 $D_c$，它们由方程 (14.26) 和 (14.27) 根据原始模型中的 5 个参数 $A_m$、$A_1$、$A_2$、$N_1$、$N_2$ 给出。参数 $D_c$ 与辐照剂量 $D$ 具有相同的量纲，因此方程 (14.25) 中的比值 $D/D_c$ 是无量纲的。从方程 (14.26) 的定义可以看出，参数 $B$ 也是无量纲的。推导这些解析方程的假设是 QE 条件，以及附加条件 $A_2/A_1 < 1$，这使得对 $A_2/A_1$ 的小值进行级数展开成为可能（Pagonis 等人 [2]）。

该模型中的整体剂量响应将取决于这些方程中出现的三个参数的数值：$B$、$D_c$、$A_2/A_1$。随着竞争陷阱接近饱和，剂量计陷阱的剂量响应 $n/N$ 变为超线性。曲线 $n/N$ 中的初始线性范围之后是超线性范围，最终在趋向饱和的过程中变为亚线性。

Pagonis 等人 [2] 的模拟表明，剂量响应 $n(D)/N$ 的行为取决于参数 $B$ 和 $A_2/A_1$ 的值。当同时满足 $B > 1$ 和 $A_2/A_1 < 1$ 这两个条件时，剂量计陷阱的剂量响应 $n(D)$ 是超线性的。当仅满足其中一个条件时，剂量响应类似于 OTOR 模型中陷阱的行为，即从线性到饱和的行为（Pagonis 等人 [23]）。

代码 14.3 和图 14.5a 显示了 PKC 方程 (14.25) 在常数 $A_2/A_1 = \beta = 0.01, 0.1, 0.9$ 三个取值以及固定常数 $B = 2$ 下的绘图。随着 $\beta$ 值的增加，超线性程度减小。

图 14.5b 显示了 PKC-S 方程 (14.25) 在 $B = 0.1, 1, 2$ 以及固定 $\beta = 0.01$ 和 $D_c = 2$ Gy 下的绘图。随着 $B$ 值的增加，超线性程度增加。更多细节请参见 Pagonis 等人 [2]。

## 代码 14.3 PKC-S 方程的绘图

```python
#plot dose response  PKC-S equation for different beta, B
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import lambertw
import warnings
warnings.filterwarnings("ignore")
def PKCS(B,beta):
    u=np.real(lambertw(B*np.exp(np.abs(B)-(D/Dc))))/B
    u=(1-(u*beta))
    plt.plot(D,u,symbs[j-1], linewidth=2,
        label=labls[j-1])
    plt.yscale("log")
    plt.xscale("log")
    B, Dc= 2, 2
    D = np.linspace(.1, 40, 100)
    betas=[.01,.1,.9]
    labls=[r'$\beta$='+str(x) for x in betas]
    symbs=['+-','^-','o-']
    plt.subplot(1,2,1)
    for j in range(1,4):
        PKCS(B,betas[j-1])
    leg = plt.legend()
    leg.get_frame().set_linewidth(0.0)
    plt.xlabel('Dose [Gy]')
    plt.text(.1,.8,'PKC-S equation')
    # plt.text(45,.6,'PKC equation')
    plt.ylabel('n(D)/N')
    plt.title('(a)')
    plt.subplot(1,2,2)
    Bs=[.1,1,2]
    labls=['B='+str(x) for x in Bs]
    for j in range(1,4):
        PKCS(Bs[j-1],.01)
    leg = plt.legend()
    leg.get_frame().set_linewidth(0.0)
    plt.xlabel('Dose [Gy]')
    plt.ylabel('n(D)/N')
    plt.title('(b)')
    plt.tight_layout()
    plt.show()
```

## 14.6 超线性指数 f(D) 的解析方程

本节我们将对剂量计材料的非线性剂量响应进行一般性讨论，并给出超线性指数 $f(D)$ 的一些解析方程。

如果我们仅考虑非常简单的 OTOR 模型，则总是预期出现线性-饱和行为。通过使用 PKC 方程和方程 (14.7) 中超线性指数 $f(D)$ 的定义，我们得到：

$$f_{OTOR}(D) = \frac{1}{k_{OTOR}D} \left\{ 1 - \frac{1}{R-1} W \left[ (R-1) \exp\left( R-1-D/D_c \right) \right] \right\} \quad (14.28)$$

其中 $k_{OTOR}$ 是一个具有 $1/D$ 量纲（通常为 $Gy^{-1}$）的常数，它代表剂量响应曲线初始线性部分的斜率。

方程 (14.28) 是 OTOR 模型中超线性指数 $f_{OTOR}(D)$ 的解析方程。在该模型中，该指数仅依赖于两个参数：再俘获比 $R$ 和特征剂量 $D_c$。

在实际材料中，存在多个陷阱态和复合中心，它们参与辐照和读出阶段。竞争效应可以解释与 TL、OSL、ITL、OA 和 ESR 信号相关的各种不同的剂量响应。就超线性剂量依赖性而言，研究表明激发期间的竞争可以产生一种行为，而读出期间的竞争则产生另一种依赖性。模拟也显示了两种竞争的综合效应（例如参见 Chen 和 Pagonis [16]）。

在 TTOR 模型中，超线性剂量响应可以由解析的 PKC-S 方程描述（Pagonis 等人 [2]）。根据 PKC-S 方程和方程 (14.7) 中超线性指数 $f(D)$ 的定义，我们得到：

$$f(D) = \frac{1}{kD} \left\{ 1 - \left( \frac{1}{B} W \left[ B \exp(B) \exp(-D/D_c) \right] \right)^{A_2/A_1} \right\}$$ (14.29)

这里 $k$ 是剂量响应初始线性部分的斜率。方程 (14.29) 是所需的无量纲超线性指数 $f(D)$ 的解析表达式，用模型中的三个参数 $B$、$D_c$、$A_2/A_1$ 表示。

使用这些解析方程拟合 $n(D)/N$ 和 $f(D)$ 实验数据的优点是：

- 基于 Lambert 函数的 PKC 和 PKC-S 方程很简单
- 它们包含具有物理意义的参数
- 它们可以很容易地适用于各种软件，并且
- 它们可用于描述 ESR、TL、OSL 和 OA 信号的超线性行为。

在文献中，还可以找到两种用于解析超线性方程的替代建模方法。它们是径迹结构理论（TST）和统一相互作用模型（UNIM）。Waligórski 等人 [26, 27] 基于 Katz [28] 的径迹结构理论，先前提出了基于辐照阶段的模型中 $n(D)$ 的其他解析表达式。这些先前使用的剂量响应曲线具有饱和指数的形式。Levy [29] 对 SEL 和 DSE 剂量响应函数的起源及其如何用于描述陷阱填充过程进行了现象学解释。Levy [29] 提出的物理机制是在样品辐照过程中产生额外的陷阱。

TST 由 Katz 及其合作者在 1960 年代引入 [26–28]，是一个基于统计考虑的模型，涉及样品辐照过程中发生的单次和多次击中相互作用的累积泊松分布。UNIM 模型基于局域化和非局域化复合机制的组合，这些机制在不同的剂量范围内占主导地位（Horowitz 等人 [20, 30]）。

剂量学材料中非线性剂量响应 $n(D)$ 的现有模型通常分为两大类。第一类模型基于辐照阶段发生的机制来描述剂量响应 $n(D)$。这类模型为ESR和OA测量中的非线性效应等提供了合理解释。第二类模型则将非线性效应描述为读出阶段（即对先前辐照样品进行光学或热激发时）发生的竞争机制的结果。

解析方程 (14.16) 属于第一类模型，由于OTOR模型中未包含竞争陷阱，因此无法解释超线性效应。PKC-S方程 (14.25) 也属于第一类模型，但该方程能够描述材料的超线性剂量响应。

Pagonis等人[2]基于混合级动力学（MOK）模型，开发了*第三种*解析方程，该方程同时包含了辐照和读出阶段的超线性效应。这个用于描述发光强度 $I(D)$ 剂量响应的新解析方程为：

$$I(D) = k \left\{ 1 - \left( \frac{1}{B} W[z] \right)^{A_2/A_1} \right\} \left( 1 - \left( \frac{1}{B} W[z] \right)^{A_2/A_1} + \frac{N_1}{N_2} \right) \quad (14.30)$$

$$z = B \exp(B) \exp(-D/D_c) . \quad (14.31)$$

![](img/6c9bb36e5edd70ac8a86661c479d11aa_386_0.png)

**图 14.6** **a** 常数 $\beta = 0.1, 0.3, 0.9$ 取三个不同值且固定常数 $B = 2$ 时，方程 (14.29) 的图像。随着 $\beta$ 值的增大，$f(D)$ 的值和超线性程度均减小。**b** 常数 $B = 1, 2, 3$ 取三个不同值且固定 $\beta = 0.1$ 时，方程 (14.29) 的图像。随着 $B$ 值的增大，$f(D)$ 的值和超线性程度均增加。更多细节请参阅 Pagonis 等人[2]。

其中 $k$ 是一个常数，该解析方程中的附加参数是陷阱总浓度之比 $N_1/N_2$。其余参数的含义与上文相同。

代码 14.4 和图 14.6a 展示了常数 $\beta = 0.1, 0.3, 0.9$ 取三个不同值且固定常数 $B = 2$ 时，方程 (14.29) 的图像。随着 $\beta$ 值的增大，$f(D)$ 的值和超线性程度均减小。

图 14.6b 展示了常数 $B = 1, 2, 3$ 取三个不同值且固定 $\beta = 0.1$ 时，方程 (14.29) 的图像。随着 $B$ 值的增大，$f(D)$ 的值和超线性程度均增加。更多细节请参阅 Pagonis 等人[2]。

## 代码 14.4 超线性指数 f(D) 的图像

```python
#plot coefficient f(D) for different beta, B
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import lambertw
import warnings
warnings.filterwarnings("ignore")
def PKCS(B,beta):
    u=np.real(lambertw(B*np.exp(np.abs(B)-(D/Dc))))/B
    u=(1-(u**beta))/D
    u1=np.real(lambertw(B*np.exp(np.abs(B)-(.1/Dc))))/B
    u1=(1-(u1**beta))/.1
    plt.plot(D,u/u1,symbs[j-1], linewidth=2,
    label=labls[j-1])
    plt.xscale("log")
B, Dc= 2, 2
D = np.linspace(.1, 40, 40)
betas=[.1,.3,.9]
labls=[r'$\beta$='+str(x) for x in betas]
symbs=['+-','^-','o-']
plt.subplot(1,2,1)
for j in range(1,4):
    PKCS(B,betas[j-1])
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.xlabel('Dose [Gy]')
plt.ylabel('f(D)')
plt.title('(a)')
plt.subplot(1,2,2)
Bs=[1,2,3]
labls=['B='+str(x) for x in Bs]
for j in range(1,4):
    PKCS(Bs[j-1],.1)
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylim(0,3)
plt.xlabel('Dose [Gy]')
plt.ylabel('f(D)')
plt.title('(b)')
plt.tight_layout()
plt.show()
```

## 参考文献

1.  S.G.E. Bowman, R. Chen, Superlinear filling of traps in crystals due to competition during irradiation. J. Lumin. **18–19**, 345–348 (1979)
2.  V. Pagonis, G. Kitis, R. Chen, Superlinearity revisited: a new analytical equation for the dose response of defects in solids, using the Lambert W function. J. Lumin. **227**, 117553 (2020)
3.  G.W. Berger, R. Chen, Error analysis and modelling of double saturating exponential dose response curves from SAR OSL dating. Anc. TL **29**(1), 9–14 (2011)
4.  B. Guralnik, B. Li, M. Jain, R. Chen, R.B. Paris, A.S. Murray, S. Li, V. Pagonis, P.G. Valla, F. Herman, Radiation-induced growth and isothermal decay of infrared-stimulated luminescence from feldspar. Radiat. Meas. **81**, 224–231 (2015)
5.  M. Duval, Dose response curve of the ESR signal of the aluminum center in quartz grains extracted from sediment. Anc. TL **30**(2), 1–9 (2012)
6.  F. Trompier, C. Bassinet, S. Della Monaca, A. Romanyukha, R. Reyes, I. Clairand, Overview of physical and biophysical techniques for accident dosimetry. Radiat. Prot. Dosim. **144**, 571–574 (2011)
7.  S.E. Lowick, F. Preusser, A.G. Wintle, Investigating quartz optically stimulated luminescence dose response curves at high doses. Radiat. Meas. **45**(9), 975–984 (2010)
8.  A. Timar-Gabor, A. Vasiliniuc, D.A.G. Vandenberghhe, C. Cosma, A.G. Wintle, Investigations into the reliability of SAR-OSL equivalent doses obtained for quartz samples displaying dose response curves with more than one component. Radiat. Meas. **47**(9), 740–745 (2012)
9.  A. Timar-Gabor, D. Constantin, J.P. Buylaert, M. Jain, A.S. Murray, A.G. Wintle, Fundamental investigations of natural and laboratory generated SAR dose response curves for quartz OSL in the high dose range. Radiat. Meas. **81**, 150–156 (2015)
10. V. Anechitei-Deacu, A. Timar-Gabor, K.J. Thomsen, J.-P. Buylaert, M. Jain, M. Bailey, A.S. Murray, Single and multi-grain OSL investigations in the high dose range using coarse quartz. Radiat. Meas. **120**, 124–130 (2018)
11. M. Fuchs, S. Kreutzer, D. Rousseau, P. Antoine, C. Hatté, F. Lagroix, O. Moine, C. Gauthier, J. Svoboda, L. Lisá, The loess sequence of Dolní Věstonice, Czech Republic: a new OSL-based chronology of the last climatic cycle. Boreas **42**(3), 664–677 (2013)
12. B. Li, Z. Jacobs, R.G. Roberts, Investigation of the applicability of standardised growth curves for OSL dating of quartz from Haua Fteah cave. Libya. Quat. Geochronol. **35**, 1–15 (2016)
13. G.W. Berger, Regression and error analysis for a saturating-exponential-plus-linear model. Anc. TL **8**(3), 23–25 (1990)
14. J.J. Bosken, C. Schmidt, Direct and indirect luminescence dating of tephra: a review. J. Quat. Sci. **35**(1–2), 39–53 (2020)
15. D.A.G. Vandenberghhe, M. Jain, A.S. Murray, Equivalent dose determination using a quartz isothermal TL signal. Radiat. Meas. **44**(5), 439–444 (2009)
16. R. Chen, V. Pagonis, *Thermally and Optically Stimulated Luminescence: A Simulation Approach* (Wiley, Chichester, 2011)
17. A. Halperin, R. Chen, Thermoluminescence of semiconducting diamonds. Phys. Rev. **148**, 839–845 (1966)
18. R. Chen, S.W.S. McKeever, Characterization of nonlinearities in the dose dependence of thermoluminescence. Radiat. Meas. **23**(4), 667–673 (1994)
19. J. Zimmerman, The radiation-induced increase of the 100 °C thermoluminescence sensitivity of fired quartz. J. Phys. C Solid State Phys. **4**(18), 3265–3276 (1971)
20. Y.S. Horowitz, The theoretical and microdosimetric basis of thermoluminescence and applications to dosimetry. Phys. Med. Biol. **26**, 765–824 (1981)
21. E.F. Mische, S.W.S. McKeever, Mechanisms of supralinearity in lithium fluoride thermoluminescence dosimeters. Radiat. Prot. Dosim. **29**(3), 159–175 (1989)
22. J.L. Lawless, R. Chen, V. Pagonis, Sublinear dose dependence of thermoluminescence and optically stimulated luminescence prior to the approach to saturation level. Radiat. Meas. **44**(5), 606–610 (2009)
23. V. Pagonis, G. Kitis, R. Chen, A new analytical equation for the dose response of dosimetric materials, based on the Lambert W function. J. Lumin. **225**, 117333 (2020)
24. G. Kitis, G.S. Polymeris, V. Pagonis, Stimulated luminescence emission: from phenomenological models to master analytical equations. Appl. Radiat. Isot. **153**, 108797 (2019)
25. V. Pagonis, *Luminescence: Data Analysis and Modeling Using R*. Use R! (Springer International Publishing, 2021)
26. M.P.R. Wąligorski, R. Katz, Supralinearity of peak 5 and peak 6 in TLD-700. Nucl. Instrum. Methods **172**(3), 463–470 (1980)
27. M.P.R. Wąligorski, P. Olko, P. Bilski, M. Budzanowski, T. Niewiadomski, Dosimetric characteristics of LiF:Mg,Cu,P phosphors - a track structure interpretation. Radiat. Prot. Dosim. **47**(I–4), 53–58 (1993)
28. R. Katz, Track structure theory in radiobiology and in radiation detection. Nucl. Track Detect. **2**(1), 1–28 (1978)
29. P.W. Levy, Overview Of nuclear radiation damage processes: phenomenological features of radiation damage in crystals and glasses, in *Radiation Effects on Optical Materials*, vol. 0541, ed. by P.W. Levy (International Society for Optics and Photonics, SPIE, 1985), pp. 2–24
30. Y. Horowitz, E. Fuks, H. Datz, L. Oster, J. Livingstone, A. Rosenfeld, Mysteries of LiF TLD response following high ionization density irradiation: glow curve shapes, dose response, the unified interaction model and modified track structure theory. Radiat. Meas. **46**(12), 1342–1348 (2011)

## 第15章
发光信号的剂量响应：
数据分析

本章我们将运用前一章讨论的解析方程，来拟合不同类型发光信号和多种剂量测定材料的剂量响应曲线。我们简要概述了光吸收（OA）和电子自旋共振（ESR）实验，并讨论了它们与热释光（TL）和光释光（OSL）数据的关系。文中提供了示例Python代码，用于拟合TL剂量响应数据，所使用的模型包括饱和指数（SE）、饱和指数加线性（SEL）、双饱和指数（DSE），以及前一章讨论的新型Pagonis-Kitis-Chen（PKC）方程。本章最后展示了如何使用前一章引入的PKC-超线性方程（PKC-S）来拟合超线性剂量响应曲线和超线性指数 $f(D)$。

## 15.1 引言

本章提供了用于拟合各类发光信号剂量响应的Python代码。
第15.2节简要概述了光吸收（OA）和电子自旋共振（ESR）实验，并探讨了它们与TL和OSL数据的关系。随后，第15.3节给出了使用饱和指数（SE）方程以及前一章讨论的Pagonis-Kitis-Chen（PKC）方程拟合TL剂量响应数据的Python示例。
类似地，第15.4节演示了如何使用PKC方程和双饱和指数（DSE）方程拟合相同的剂量响应数据。
本章在第15.5节结束，提供了使用前一章引入的PKC-超线性方程（PKC-S）拟合超线性剂量响应曲线和超线性指数 $f(D)$ 的Python代码。

表15.1 本章用于分析发光信号剂量响应的解析方程汇总表

| 模型 | 解析方程 | 拟合参数 |
|---|---|---|
| 饱和指数 (OTOR) | SE 方程(15.1) | $N, D_0$ |
| 饱和指数加线性 | SEL 方程(15.2) | $B_1, B_2, D_0$ |
| 双饱和指数 | DSE 方程(15.3) | $B_3, D_{01}, B_4, D_{02}$ |
| OTOR | PKC 方程(15.6) | $N, D_c, R$ |
| TTOR | PKC-S 方程(15.8) | $N, D_c, B, \beta = A_2/A_1$ |
| GOK 剂量响应 (GOK) | GOK-DR 方程(15.4) | $N, B, b$ |

图15.1和表15.1总结了本章使用的模型和解析方程。

## 15.2 ESR和OA实验：与发光信号的关联

本节我们将简要讨论光吸收（OA）和电子自旋共振（ESR）实验，并指出它们与TL和OSL数据的关系。关于这些实验类型与TL/OSL数据关联的更完整综述，读者可参考Trompier等人的ESR综述论文[1]，以及Chen和Pagonis著作[2]中广泛的参考文献列表。

ESR和OA实验此前已在第1章中讨论过，它们通常与TL和/或OSL在同一样品上同时测量。这类组合实验能提供关于潜在发光机制以及俘获中心和发光中心性质的重要信息（例如，参见Yang和McKeever[3]、Chen和Pagonis[2]对石英的研究）。

TL、OSL、OA和ESR信号的剂量响应均表现出非线性区域，这与超线性和亚线性现象有关。

在熔融二氧化硅样品中（Wieser等人[4]），TL、ESR和OA信号的同时测量及其可能的关联就是一个很好的例子。这类多方面的实验对于识别各种发光信号的来源，即剂量测定材料中俘获中心和发光中心的性质，非常有用。

如前一章所述，拟合发光信号剂量响应最常用的函数是饱和指数函数（SE）。其他通用的剂量响应方程包括饱和指数加线性函数（SEL）、双饱和指数（DSE）和GOK剂量响应（GOK-DR）方程。这些方程可总结如下（Berger和Chen[5]，Guralnik等人[6]）：

$$\frac{n(D)}{N} = 1 - \exp\left[-\frac{D}{D_0}\right] \quad \text{SE} \quad (15.1)$$

$$\frac{n(D)}{N} = B_1 D + B_2 \left(1 - \exp\left[-\frac{D}{D_0}\right]\right) \quad \text{SEL} \quad (15.2)$$

$$\frac{n(D)}{N} = B_3 \left(1 - \exp\left[-\frac{D}{D_{02}}\right]\right) + B_4 \left(1 - \exp\left[-\frac{D}{D_{01}}\right]\right) \quad \text{DSE} \quad (15.3)$$

$$\frac{n(D)}{N} = \left[1 - (1 + B b D)^{-1/b}\right] \quad \text{GOK-DR} \quad (15.4)$$

其中 $D$ 是辐照剂量，$D_0$ 称为俘获过程的特征剂量。$B_i$ ($i = 1 \dots 4$) 是常数，$D_{01}$、$D_{02}$ 是两个具有剂量 $D$ 量纲的样品特征常数。在GOK-DR模型的情况下，$b$ 是GOK参数，$A$、$B$ 是常数。

Pagonis等人[7]分析了PKC方程(15.6)与饱和指数方程(15.5)之间的关系。当 $R \cong 1$ 时，PKC方程(15.6)与方程(15.5)中的SE完全相同，而当 $R$ 值较小或较大时（例如 $R = 0.001$ 或 $R = 3$），两个表达式存在差异。

这些作者选择了文献中无法用SE函数拟合、而需要使用SEL或DSE拟合函数的实验数据。他们发现方程(15.6)为经验性的SEL和DSE回归模型提供了一个令人满意的替代方案。

在接下来的几节中，我们将使用其中几个剂量响应方程来拟合实验剂量响应数据。

## 15.3 使用SE和PKC方程拟合剂量响应数据

以下代码使用饱和指数方程和前一章引入的PKC方程来拟合实验OSL数据的剂量响应：

$$\frac{n(D)}{N} = 1 - \exp\left[-\frac{D}{D_0}\right]$$ (15.5)

$$\frac{n(D)}{N} = 1 + \frac{1}{1-R} W\left[(R-1)\exp\left(R-1-D/D_c\right)\right]$$ (15.6)

代码15.1分析了Timar-Gabor等人[8]（他们的图3）关于黄土-古土壤序列中细粒石英样品的SAR-OSL实验剂量响应曲线。此处展示的数据已被这些作者使用DSE拟合。图15.2中的实线是使用PKC方程(15.6)进行的最小二乘拟合，表明即使在本实验涉及的高剂量下，PKC也能以比DSE更少的参数来描述石英中的两种剂量响应类型。

**图15.2** 使用饱和指数（SE）和PKC方程拟合细粒石英的剂量响应数据。更多细节参见Pagonis等人[7]，原始数据来自Timar-Gabor等人[8]

代码15.1的最佳拟合参数为：SE方程的特征剂量 $D_0 = 712 \pm 133$ Gy，PKC方程的 $D_c = 1326 \pm 529$ Gy，重俘获比 $R = 0.4 \pm 0.3$。

### 代码15.1 使用饱和指数和PKC拟合剂量响应数据

```python
#Fit dose response data with Saturating Exponential and PKC
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import lambertw
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
from prettytable import PrettyTable
## fit to SE equation ----
x_data = ([-34.2, 34.2466,68.4932,273.973, 1027.4,1986.3,3013.7,
          5000, 7979.45, 10000])
y_data = ([1.04, 0.000978474, 2.76386, 7.24592,12.6008,14.5329,
          15.8956,  17.1905, 17.847, 18.0952])
# x_data =np.array([0,50.7117,100.534,152.135,204.626,272.242])
# y_data = np.array([0,33.144,42.205,43.1055,44.4157,43.7098])
plt.plot(x_data,y_data,"o")
def SE(x_data,A,Do):
    u=A*(1-np.exp(-x_data/np.abs(Do)))
    return u
def lambertfit(x_data,N,R,Dc):
    u=np.real(N*(1+lambertw((np.abs(R)-1)*np.exp(np.abs(R)-1-x_data/np.abs(Dc)))/(1-np.abs(R))))
    u.astype(float)
    return u
init_vals=[20,20]
params, cov = optimize.curve_fit(SE,x_data, y_data,p0=init_vals)
[A,Do]=[round(params[x],1) for x in range(2)]
dA = round(np.sqrt(cov[0][0]),2)
dDo = int(np.sqrt(cov[1][1]))
x_vals=np.arange(0,1e4,1e2)
plt.plot(x_vals, SE(x_vals, *params[0:2]),linestyle='--',c="b",label='SE fit')
plt.scatter(x_data, y_data, label='Experiment')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylim(0,30)
plt.ylabel('OSL (L/T)')
plt.xlabel('Dose [Gy]')
plt.title('Fine grain dose response')
dA = round(np.sqrt(cov[0][0]),1)
dDo = round(np.sqrt(cov[1][1]),1)
```

## 15.4 使用 PKC、SE 和 DSE 方程拟合剂量响应数据

在本节中，我们使用三个不同的方程来拟合剂量响应数据：PKC 方程 (15.6)、SE 方程 (15.5) 和双饱和指数 (DSE) 方程：

$$\frac{n(D)}{N} = B_3 \left(1 - \exp\left[-\frac{D}{D_{02}}\right]\right) + B_4 \left(1 - \exp\left[-\frac{D}{D_{01}}\right]\right)$$ (15.7)

代码 15.2 和图 15.3 展示了对 Timar-Gabor 等人 [8]（他们的图 3）的黄土-古土壤序列中粗粒石英样品的 SAR-OSL 实验剂量响应曲线的分析。此处展示的数据已由这些作者使用 DSE 进行了拟合。图 15.3 中的实线是使用 PKC 方程 (15.6) 进行的最小二乘拟合，表明 PKC 方程可用于描述剂量响应，即使在本实验涉及的高剂量下也是如此。

Timar-Gabor 等人 [8] 得出结论，*粗粒 OSL 信号至少包含两个组分*，第一个组分在低剂量下饱和，而第二个组分即使在这些非常高的剂量下也未显示饱和。使用 PKC 方程对实验数据观察到的良好拟合表明，*该 ESR 信号实际上可能起源于单个陷阱*，该陷阱可以用 PKC 方程描述。

最佳拟合参数列在代码 15.2 末尾的表格中。

### 代码 15.2 使用 PKC、SE 和 DSE 拟合 OSL 粗粒石英数据

```python
#Fit dose response data with PKC, SE and DSE equations
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import lambertw
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
from prettytable import PrettyTable
## fit to SE equation ----
x_data= ([0, 3.55, 44.18, 258.718, 1051.62, 2044.98, 3003.94,
5024.61, 7046.32, 9992.29])
y_data = ([0, 0.93512, 2.61108, 4.99104, 6.36704, 6.42148,
6.43643, 6.46792, 6.77215, 6.97391])
# x_data =np.array([0,50.7117,100.534,152.135,204.626,272.242])
# y_data = np.array([0,33.144,42.205,43.1055,44.4157,43.7098])
plt.plot(x_data,y_data,"o")

def SE(x_data,A,Do):
    u=abs(A)*(1-np.exp(-x_data/np.abs(Do)))
    return u
def lambertfit(x_data,N,R,Dc):
    u=np.real(N*(1+lambertw((np.abs(R)-1)*np.exp(np.abs(R)-1-
    x_data/np.abs(Dc)))/(1-np.abs(R))))
    u.astype(float)
    return u
def DSE(x_data,A,Do1,B,Do2):
    u=A*(1-np.exp(-x_data/np.abs(Do1)))+B*(1-
    np.exp(-x_data/np.abs(Do2)))
    return u
init_vals=[1,1000,1,10000]                     #DSE
params, cov = optimize.curve_fit(DSE,
x_data, y_data,p0=init_vals)
[A,Do]=[round(params[x],1) for x in range(2)]
dA = round(np.sqrt(cov[0][0]),2)
dDo = int(np.sqrt(cov[1][1]))
x_vals=np.arange(0,1e4,1e1)
plt.plot(x_vals, DSE(x_vals, *params[0:4]),c="b",
linestyle="dashed",label='DSE fit')
plt.xlim(0,3200)
[A1,Do1,A2,Do2]=[abs(round(params[x],1)) for x in range(4)]
dA1 = round(np.sqrt(cov[0][0]),2)
dDo1 = int(np.sqrt(cov[1][1]))
dA2 = round(np.sqrt(cov[2][2]),2)
dDo2 = int(np.sqrt(cov[3][3]))
myTable = PrettyTable([" ","A1", "dA1", "Do1","dDo1","A2",
"dA2","D2","dD2"])
myTable.add_row(["DSE",A1,dA1,Do1,
dDo1,A2,dA2,Do2,dDo2])
print(myTable)
init_vals=[20,20]                               #SE
params, cov = optimize.curve_fit(SE,
x_data, y_data,p0=init_vals)
[A,Do]=[round(params[x],1) for x in range(2)]
dA = round(np.sqrt(cov[0][0]),2)
dDo = int(np.sqrt(cov[1][1]))
plt.plot(x_vals, SE(x_vals, *params[0:2]),c="r",
linestyle="dotted",label='SE fit')
plt.scatter(x_data, y_data, label='Experiment')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('OSL (L/T)')
plt.xlabel('Dose [Gy]')
plt.title('Coarse grain quartz')
dA = round(np.sqrt(cov[0][0]),1)
dDo = round(np.sqrt(cov[1][1]),1)
init_vals=[100.0,.1,100]
params, cov = optimize.curve_fit(lambertfit,
x_data, y_data,p0=init_vals)
dN = round(np.sqrt(cov[0][0]),0)
dR = format(abs(np.sqrt(cov[1][1])),"10.1E")
dDc = int(np.sqrt(cov[2][2]))
plt.plot(x_vals, lambertfit(x_vals, *params[0:4]),
label='PKC fit')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.tight_layout()
myTable2 = PrettyTable([" ","N", "dN", "Do (Gy)","dDc"])
myTable2.add_row(["SE",A,dA,Do,
dDo])
print(myTable2)
myTable3=PrettyTable([" ","N","dN", "R","dR","Dc (Gy)","dDc"])
myTable3.add_row(["PKC",round(params[0],0),dN,
format(abs(params[1]),"10.1E"),dR,abs(int(params[2])),dDc])
print(myTable3)
plt.show()
```

| | A1 | dA1 | Do1 | dDo1 | A2 | dA2 | D2 | dD2 |
|---|---|---|---|---|---|---|---|---|
| DSE | 1.8 | 0.34 | 5.5 | 2 | 4.8 | 0.34 | 240.3 | 39 |

| | N | dN | Do (Gy) | dDc |
|---|---|---|---|---|
| SE | 6.5 | 0.2 | 123.4 | 26.5 |

| | N | dN | R | dR | Dc (Gy) | dDc |
|---|---|---|---|---|---|---|
| PKC | 7.0 | 0.0 | 1.2E-06 | 2.5E-06 | 402 | 44 |

Pagonis 等人 [7] 还展示了 Vandenberghe 等人 [9] 的一组实验 ITL 数据，这些数据使用 PKC 方程 (15.6) 进行了拟合。

作为 PKC 函数的替代方案，我们还推荐使用 Peng 等人 [10] 的 R 包 *numOSL*，采用 Levenberg-Marquardt 算法来拟合剂量响应曲线。使用 R 函数 *fitGrowth* 时，有五种模型可供选择：线性模型、单饱和指数模型、单饱和指数加线性模型、双饱和指数模型和一般级动力学模型。

## 15.5 使用 Lambert 方程拟合超线性实验数据

在上一章中，我们看到当剂量响应数据表现出超线性行为区域时，我们可以使用 PKC-S 方程来拟合数据：

$$\frac{n}{N} = 1 - \left( \frac{1}{B} W \left[ B \exp(B) \exp(-D/D_c) \right] \right)^{A_2/A_1}$$ (15.8)

作为拟合实验数据的示例，图 15.4 和代码 15.3 展示了 Nikiforov 等人 [11] 的曲线 2，即他们的图 7。这些作者测量了缺阴离子氧化铝单晶的 TL 剂量响应特性。晶体 2 是一个初始灵敏度较低的样品，这些 TL 测量的加热速率为 6 K/s。再次，新的解析方程 (15.6) 很好地描述了该缺阴离子氧化铝晶体样品的超线性剂量响应变化。最佳拟合参数列在表格中。

有关使用 Lambert 方程拟合 TL、OSL、ESR 数据的更多示例，请参阅 Pagonis 等人 [7, 12] 的论文。

### 代码 15.3 使用 PKC-S 拟合氧化铝的超线性数据

```python
# superlinear dose response  of anion deficient aluminum oxide
from scipy.special import lambertw
import numpy as np
import matplotlib.pyplot as plt
from scipy import optimize
import warnings
warnings.filterwarnings("ignore")
from prettytable import PrettyTable
## fit to PKC-S equation  ----
t = ([0.0537568,0.103385,0.156481,0.211929,0.260776,
0.321015,0.36483,0.414625,0.478926,0.535569,0.589476,
0.638899,0.824344,0.951985,1.18991,1.63688,3.19332])
y = ([6694.89,15592.6,24767.6,39360.5,52176.2,78075.6,
101463,131855,189548,227223,272406,376197,469268,
634929,792121,1.16105e6,1.6992e6])
x_data=np.array(t)
y_data=np.array(y)
def lambertfit(x_data,N,B,Dc,beta):
    u=np.real(lambertw((np.abs(B))*np.exp(np.abs(B)-(x_data/
    np.abs(Dc))))/(np.abs(B)))
    u=N*(1-(u**beta))
    u.astype(float)
    return u
init_vals=[2e6,10,.01,.01]
params, cov = optimize.curve_fit(lambertfit,
x_data, y_data,p0=init_vals)
dN = int(np.sqrt(cov[0][0]))
dB = round(np.sqrt(cov[1][1]),2)
dDc = round(np.sqrt(cov[2][2]),3)
dbeta = round(np.sqrt(cov[2][2]),2)
x_vals=np.arange(0.03,4,.01)
plt.subplot(1,2, 1)
plt.plot(x_vals, lambertfit(x_vals, *params[0:5]),c="b",
label='Lambert fit')
plt.title('(a)')
plt.scatter(x_data, y_data, label='Experiment')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('OSL (L/T)')
plt.xlabel('Dose [Gy]')
plt.text(1.8,.7e6,'Anion-deficient')
plt.text(1.8,.6e6,'Aluminum Oxide')
plt.text(1.8,.5e6,'Linear scale')
plt.subplot(1,2, 2)
plt.title('(b)')
plt.plot(np.log(x_vals), np.log(lambertfit(x_vals,
*params[0:5])),c="b",label='Lambert fit')
```

plt.scatter(np.log(x_data), np.log(y_data), label='实验数据')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('OSL (L/T)')
plt.xlabel('剂量 [Gy]')
plt.text(-1,10,'双对数坐标')
plt.title('(b)')
plt.tight_layout()
myTable = PrettyTable(["N", "B","dB", "Dc (Gy)", "d(Dc", "beta", "dbeta"])
myTable.add_row([format(params[0],"10.1E"), round(np.abs(params[1]),2),dB,round(np.abs(params[2]), 2),dDc,round(np.abs(params[3]),5),dbeta])
print(myTable)
plt.show()

| N | B | dB | Dc (Gy) | d(Dc | beta | dbeta |
|---|---|---|---|---|---|---|
| 2.1E+06 | 6.87 | 1.44 | 0.05 | 0.012 | 0.03 | 0.01 |

代码 15.4 和图 15.5 展示了如何使用上一章讨论的以下解析方程来拟合超线性指数 $f(D)$ 的实验数据：

$$f(D) = \frac{1}{kD} \left\{ 1 - \left( \frac{1}{B} W \left[ B \exp(B) \exp(-D/D_c) \right] \right)^{A_2/A_1} \right\} \quad (15.9)$$

其中 $k$ 是剂量响应初始线性部分的斜率，模型中的三个拟合参数为 $B$、$D_c$ 和 $\beta = A_2/A_1$。

实验数据取自 Edmund [13]，他广泛研究了两种 Al$_2$O$_3$:C 探针（探针 A 和 B）的超线性行为。最佳拟合参数为 $\beta = 0.033$、$B = 1.24$ 和 $D_c = 5.17$ Gy。

## 代码 15.4 使用 PKC-S 方程拟合超线性指数 f(D)

```
# 使用 PKC-S 方程拟合超线性指数 f(D)
from scipy.special import lambertw
import numpy as np
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore")
from scipy import optimize
```

## 15.5 使用 Lambert 方程拟合超线性实验数据

![](img/6c9bb36e5edd70ac8a86661c479d11aa_402_0.png)

```
from prettytable import PrettyTable
## 拟合 PKC 方程 ----
t = ([0.0811131, 0.171804,0.450923,0.857988,1.88341,
4.44069,8.44947,17.2683,40.7152,83.2104,176.246,
415.552,819.456,1674.74,3948.68,8983.32])
y = ([1.03326,0.983911,1.08074,1.10465,1.12844,1.28023,
1.37731,1.50481,1.76636,1.79021,1.45428, 0.813382,
0.428722,0.208669,0.0799713,0.0305689])
x_data=np.array(t)
y_data=np.array(y)
def lambertfit(x_data,N,B,Dc,beta):
    u=np.real(lambertw((np.abs(B))*np.exp(np.abs(B)-(x_data/np.abs(Dc))))/(np.abs(B)))
    u=N*(1-(u**beta))/x_data
    u.astype(float)
    return u
init_vals=[100,10,1,.01]
params, params_covariance = optimize.curve_fit(lambertfit, x_data, y_data,p0=init_vals)
x_vals=np.arange(0.1,1e4,.1)
plt.subplot(1,2, 1)
plt.plot(x_vals,lambertfit(x_vals,*params[0:5]),c="b", label='Lambert 拟合')
plt.scatter(x_data, y_data, label='实验数据')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('超线性指数 f(D)')
plt.title('(a)')
plt.xlabel('剂量 [Gy]')
plt.text(4000,.65,'探针 A')
plt.text(4000,.5,'线性坐标')
plt.subplot(1,2, 2)
plt.title('(b)')
plt.plot(np.log(x_vals),lambertfit(x_vals,*params[0:5]), c="b",label='Lambert 拟合')
plt.scatter(np.log(x_data), y_data, label='实验数据')
leg = plt.legend()
leg.get_frame().set_linewidth(0.0)
plt.ylabel('超线性指数 f(D)')
plt.xlabel('ln(剂量) ')
plt.text(-2,.5,'对数-线性坐标')
plt.title('(a)')
plt.tight_layout()
res=lambertfit(x_data,*params[0:5])-y_data
FOM=round(100*np.sum(abs(res))/np.sum(y_data),2)
myTable = PrettyTable(["N", "B", "Dc (KGy)","beta","FOM (%)"])
myTable.add_row([round(params[0],2),format(np.abs(params[1]), "10.2E"),format(np.abs(params[2]), "10.2E"),round(np.abs(params[3]),4),FOM])
print(myTable)
plt.show()
```

| N | B | Dc (KGy) | beta | FOM (%) |
|---|---|---|---|---|
| 374.39 | 1.24E+00 | 5.17E+00 | 0.0332 | 3.68 |

## 参考文献

1.  F.Trompier, C. Bassinet, S. Della Monaca, A. Romanyukha, R. Reyes, I. Clairand, 事故剂量学物理与生物物理技术概述。辐射防护剂量学 **144**, 571–574 (2011)
2.  R. Chen, V. Pagonis, *热释光与光释光：模拟方法* (Wiley, Chichester, 2011)
3.  X.H. Yang, S.W.S. McKeever, 结晶石英中的预剂量效应。物理应用杂志 **23**(2), 237 (1990)
4.  A. Wieser, Y. Göksu, D.F. Regulla, A. Waibel, 熔融石英中 E1' 中心的意外超线性剂量依赖性。国际辐射应用仪器学报 D 部分。核径迹辐射测量 **18**(1), 175 – 178 (1991)
5.  G.W. Berger, R. Chen, SAR OSL 测年中双饱和指数剂量响应曲线的误差分析与建模。古代热释光 **29**(1), 9–14 (2011)
6.  B. Guralnik, B. Li, M. Jain, R. Chen, R.B. Paris, A.S. Murray, S. Li, V. Pagonis, P.G. Valla, F. Herman, 长石红外受激发光的辐射诱导生长与等温衰减。辐射测量 **81**, 224–231 (2015)
7.  V. Pagonis, G. Kitis, R. Chen, 基于 Lambert W 函数的剂量响应材料新解析方程。发光学杂志 **225**, 117333 (2020)
8.  A. Timar-Gabor, A. Vasiliniuc, D.A.G. Vandenberghe, C. Cosma, A.G. Wintle, 对显示多于一个组分剂量响应曲线的石英样品 SAR-OSL 等效剂量可靠性的研究。辐射测量 **47**(9), 740–745 (2012)
9.  D.A.G. Vandenberghe, M. Jain, A.S. Murray, 使用石英等温热释光信号确定等效剂量。辐射测量 **44**(5), 439–444 (2009)
10. J. Peng, Z. Dong, F. Han, tgcd：一个用于分析热释光辉光曲线的 R 软件包。SoftwareX **5**, 112–120 (2016)
11. S.V. Nikiforov, V.S. Kortov, M.G. Kazantseva, 阴离子缺陷氧化铝热释光剂量特性超线性的模拟。固体物理 **56**(3), 554–560 (2014)
12. V. Pagonis, G. Kitis, R. Chen, 超线性再探：基于 Lambert W 函数的固体缺陷剂量响应新解析方程。发光学杂志 **227**, 117553 (2020)
13. J.M. Edmund, *使用 Al2O3:C 的医学发光剂量学中温度和电离密度的影响（博士论文，丹麦 Risø）*。博士论文，Risø 国家实验室，2007。Risø-PhD-38(EN)

## 索引

A
受主密度 $\rho'$, 135
Al$_2$O$_3$:C, 121
异常衰减, 126
数据分析, 134
阿伦尼乌斯热激发, 7

石英时间分辨模型, 324
综述论文, 322
辐照期间竞争模型, 367
连续波红外受激发光, 286
连续波光释光, 10, 221

B
Bailiff I K
长石中的 TR 光谱, 335
Biswas R
长石热释光热年代学, 157
Brown N
低温热年代学, 125
Bulur 变换, 244

D
解卷积, 84
剂量响应
长石, 139
Lambert $W$ 函数, 363
混合级动力学, 373
热释光、电子自旋共振、光吸收信号, 379
双饱和指数, 359, 379

C
CaF$_2$:N, 263
CGCD
热释光, 95
Chang I 和 Thioulouse P
量子隧穿模型, 125
Chen R, 60
Chen 的 E 方程, 56
辐照期间竞争模型, 357, 367
混合级动力学, 70
PKC-S 超线性方程, 369
超线性指数/因子 f(D), 361
Chen R 和 McKeever S W S
热释光及相关现象理论书籍, 2
Chithambo M
脉冲 LED 系统, 335

E
电子色心, 4
电子自旋共振, 377, 378
EST 模型
近似解, 144
激发态隧穿, 125
EST-TR 方程, 349

F
品质因子, 86
一级动力学
线性调制光释光, 231
普遍性, 36
热释光, 32
FOK-CW 方程, 43, 250
FOK-ITL 方程, 42, 185
FOK-LM 方程, 43
FOK-TL 方程, 34, 89

© 编辑（如适用）和作者，根据 Springer Nature Switzerland AG 2022 的独家许可
V. Pagonis, *使用 Python 进行发光信号分析*, https://doi.org/10.1007/978-3-030-96798-7

FOK-TR 方程, 329

长石中红外受激发光动力学, 142

局域复合模型, 125, 142, 155, 336

## G

一般级, 86

一般级动力学

- 线性调制光释光, 239
- 指前因子, 54
- 热释光, 53

遗传算法, 87

几何形状因子, 44

GLOCANIN, 85, 114, 116

GOK, 56

GOK-CW 方程, 59, 258

GOK-ITL 方程, 59, 191, 229

GOK-LM 方程, 59

GOK-TL 方程, 59

GOT 方程, 60

- 热释光, 61

GST 模型

- 近似解, 131
- 基态隧穿, 125

## H

Halperin A 和 Braner A

- 活化能 E 的评估, 56, 61

Halperin A 和 Chen R

- 超线性指数/因子 g(D), 360

升温速率法, 50

Huntley D

- 幂律的解释, 125

Huntley D 和 Lamothe M

- 长石中普遍存在的异常衰减, 135

Huntley D 和 Lian O

- 长石中的隧穿, 125

Huntley 方程, 132

## I

IGST 模型

- 近似解, 139

初始上升法, 46

交互式多陷阱系统

- 模型, 70

辐照基态隧穿

- 模型, 125

红外受激发光, 11, 286

## K

Kars R 和 Wallinga J

- 自然剂量响应曲线建模, 125

King G

- 长石光释光热年代学, 157
- 热年代学与测温综述论文, 157

Kitis G

- 线性调制光释光 CGCD 方程, 231
- 热释光 CGCD 方程, 95
- 等温研究, 81
- 连续波光释光 Lambert 解析解, 223
- 线性调制光释光 Lambert 解析解, 234
- Lambert OTOR 解, 61
- LBO 和 MBO 样品, 47, 107, 181
- 石英中的线性调制光释光, 234
- 混合级动力学光释光, 70
- PKC -S 超线性方程, 369
- 一级动力学的普遍性, 36
- 综述论文, 64

Kitis G 和 Pagonis V

- 连续波红外受激发光解析 KP 方程, 150
- 等温热释光解析 KP 方程, 153
- 热释光解析 KP 方程, 152, 164
- KP-TL 方程, 164
- 峰形线性调制光释光解卷积方程, 240
- 光释光 tmax-tstop 方法, 282

Kitis-Vlachos 方程, 64

Kitis-Vlachos 热释光方程, 65

KP 方程, 173

KP 通式, 151

KP-CW 方程, 230, 260

KP-ITL 方程, 192

KP-LM 方程, 240, 298, 299, 309

KP-TL 方程, 164, 311

KV-CW 方程, 66, 224, 253

KV-ITL 方程, 65, 186

KV-LM 方程, 66, 268

KV-TL 方程, 65

## J

Jain M

## L

Lambert W 函数

## 索引

辐照，362
热释光，63

Lambertw(x) 函数，66

LambertW0(x) 函数，66

Lamothe M
- 长期异常衰减的预测，126
- 长石中普遍存在的异常衰减，135

Li B 和 Li S H
- 剂量依赖的异常衰减，125

LiB4O7:Cu,In，47，107，181

LiF:Mg,Ti，361

线性调制红外释光，286

线性调制光释光，10，221，231，265

## M

主方程，64，74

McKeever S W S
- 光释光（书籍），2
- 综述论文，18
- 超线性指数/因子 g(D)，360
- 热释光及相关现象理论（书籍），2

MgB4O7:Dy,Na，38

混合级，86

混合级动力学，70

混合级动力学-连续波方程，79，256

混合级动力学-等温衰减方程，78

混合级动力学-线性调制方程，79

混合级动力学-热释光方程，78

Morthekai P
- 长石中的变程跳跃，335

莫特-塞茨机制，324

## N

最近邻距离分布，122

牛顿法，87

Nikiforov S
- α-Al2O3:C 的解析光致发光模型，330

非相互作用多陷阱系统，70

## O

光吸收，377，378

光截面，12

光释光，10，220

光释光-热释光-光释光模型，5
- 辐照，361
- 热释光，22

## P

Pagonis V
- 石英中热释光的解析方程，329
- 石英中热释光-光释光的解析方程，353
- α-Al2O3:C 的解析光致发光模型，330
- 23种长石中连续波红外释光的案例研究，135
- 基态隧穿的进一步研究，144
- 适用于任意缺陷密度的通用隧穿模型，135
- EST模型的蒙特卡洛研究，165
- 局域跃迁概述，122
- PKC-S 超线性方程，363，369
- 超线性再探，386
- 石英的热猝灭模型，324
- 长石中热释光-红外释光的解析方程，336
- 长石中热释光-红外释光信号的分析，335

Pagonis V 和 Kitis G
- 基态隧穿的数学方面，132

磷光衰减，213

脉冲红外释光，321

PKC-S 方程超线性，369

Polymeris G S
- 杜兰戈磷灰石中的异常衰减，134
- 预热长石中的热释光发光曲线，165

Poolton N
- 长石中的波函数，136

脉冲光释光，321

伪线性调制光释光曲线，243

## Q

量子力学隧穿，127

拟牛顿法，87

## R

残余热释光发光曲线，183

## S

Sanderson D 和 Clark R
- 长石中的脉冲光致发光，335

Schmidt C
- 火山碎屑的发光测年，359

二级动力学，39

模拟退火，87

单饱和指数加线性，359，379

最速下降法，87

超线性指数/因子 f(D)，361，372

超线性指数/因子 g(D)，360
- 解析方程，336
- 长石，336
- 热释光-光释光信号
- 石英，341

Tsukamoto S
- 长石中的热释光，335

## T

禁忌搜索，87

Tachiya 和 Mozumder
- 玻璃中的量子隧穿，125

热辅助激发态隧穿模型，155
- 热辅助激发态隧穿，126

热辅助发光强度，329

热隔离深陷阱，72

热猝灭，323
- Al2O3:C，326，347
- 石英，324

Thioulouse P
- 量子隧穿模型，125

时间分辨
- Al2O3:C 的光致发光，330
- 磷光的类热释光呈现，215

热释光-光释光-热释光模型，12，126

热释光-红外释光，335，336

## V

Visocekas R
- 陷阱谱学与隧穿复合，127
- 长石中的隧穿辐射复合，127

## W

Wallinga J
- 天然剂量响应曲线的建模，125

## Y

Yang X 和 McKeever S W S
- 预剂量效应，379

Yukihara E
- 氧化铝中深陷阱的影响，331
- 光释光（书籍），2