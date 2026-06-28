## 基于 Fine–Kinney 的模糊多准则职业风险评估：方法、案例研究与 Python 应用（模糊性与软计算研究第 398 卷）




## 模糊与软计算研究

第398卷

**系列编辑**

亚努什·卡奇普日克，波兰科学院系统研究所，波兰华沙

“模糊与软计算研究”系列丛书涵盖软计算领域的多个主题，包括模糊集、粗糙集、神经网络、进化计算、概率与证据推理、多值逻辑及相关领域。该系列丛书主要出版专著和编著，涵盖了该领域基础和应用方面的最新重要进展。该系列丛书的一个重要特点是其出版周期短且全球发行，这使得研究成果能够快速广泛地传播。

该系列丛书被ISI、DBLP和Ulrichs、SCOPUS、Zentralblatt Math、GeoRef、Current Mathematical Publications、IngentaConnect、MetaPress和Springerlink收录索引，并提交至Web of Science进行索引。

有关该系列丛书的更多信息，请访问 http://www.springer.com/series/2941



献给我的父亲**阿里**，母亲**费芙齐耶**，妻子**图芭**以及孩子们，**艾哈迈德·法鲁克**和**泽伊内普·塞纳**
*穆罕默德·古尔*

献给我的父亲**马赫穆特**，母亲**拉蒂菲**，妻子**哈里耶**以及孩子们，**尤素夫**和拉蒂菲·尼萨
*苏莱曼·梅特*

献给**萨布里**、**阿卜杜勒卡迪尔**、**祖菲耶**、**赫迪耶**、**艾米娜**、**穆罕默德·罗哈特**、**阿莉亚·尼尔**
*法鲁克·塞林*

献给我的父亲**杰米勒**，母亲**泽莉哈**，妻子**贾南**以及儿子**穆罕默德**
*埃尔坎·切利克*

## 前言

自20世纪70年代作为职业风险评估方法发展以来[1, 2]，Fine-Kinney方法已被广泛应用于各种行业众多的安全风险评估问题。它被认为是一种系统性方法，提供了计算危害所致风险的公式。经典上，通过Fine-Kinney进行的安全风险评估由一个得分完成，该得分是概率（P）、暴露（E）和后果（C）的算术乘积。计算出的风险得分有助于决策者优先考虑纠正和预防措施。这种简单、易于理解且实用的方法在实践中被中小企业用于其风险分析过程。另一方面，在学术知识领域，尽管Fine-Kinney方法存在一些缺点，但最近才将其应用于各个领域。由于此方法旨在根据三个不同的参数对危害及相关风险进行优先级排序，因此该方法试图解决的问题可以被视为一个经典的多准则决策（MCDM）问题。

许多学者经常将MCDM方法应用于职业风险评估问题。在具有精确和准确数据的MCDM方法中，决策准则的绩效评级和权重是精确已知的，并由精确数字表示。然而，许多现实世界问题涉及不确定数据，不能假设专家的知识和判断是精确的。因此，提出了基于模糊的MCDM方法，以比经典方法更好地反映不确定性的类型和程度。在这一点上，本书提供了多种基于Fine-Kinney的多准则职业风险评估方法。

职业风险评估是风险管理的一个子过程，用于评估危害产生的风险，考虑所需的控制措施，并决定风险是否可接受。它包括为风险确定定量或定性的值。文献中提供了多种进行职业风险评估的方法，从专家方法到参与式方法，从简单方法到复杂方法。Fine-Kinney方法是一种详尽的职业风险评估方法，用于对危害进行定量评估。

本书提供了关于有用的基于Fine-Kinney的模糊多准则职业风险评估方法的宝贵见解、展示每种所提方法适用性的案例研究，以及每种所提方法的Python编码，这些编码有助于利益相关者轻松将其应用于其风险评估过程。

本书组织为九章。第1章包含Fine-Kinney方法的基础知识，包括其实施程序、基本术语和缺点。除了这些必要信息外，还提供了通过模糊集扩展的最新技术综述。从综述中获得的图形结果被展示以说明当前的技术发展水平。该章还包含了未来工作建议，以展示可能的差距和机遇。

第2章介绍了一种使用模糊最优最劣法（F-BWM）和模糊多属性理想真实比较分析（F-MAIRCA）的基于Fine-Kinney的职业风险评估。在本章中，使用能很好反映现实世界问题不确定性的三角模糊数，而不是精确数字，并与BWM方法结合来确定Fine-Kinney风险参数。然后使用F-MAIRCA对风险进行优先级排序。进行了一个水泥厂生料磨工艺职业风险评估的案例研究，以展示该方法的可行性，并且除了此案例研究外，还进行了一项比较研究以测试所提方法的有效性。进行了Python实现，以帮助利益相关者通过采用这种新方法轻松建模其安全问题。

第3章提出了一种改进的Fine-Kinney职业风险评估方法，该方法在区间二型模糊集概念下使用了著名的MCDM方法“TOPSIS”。它被Hwang和Yoon（1980）定义为通过与理想解相似度进行排序的技术。它基于与理想解和负理想解的分离概念。区间二型模糊集是一型模糊集的改进版本。它也是通用二型模糊集的特殊版本。由于通用二型模糊系统包含复杂的计算操作，它们不容易应用于现实世界问题，例如职业风险评估。区间二型模糊集因其在处理更多不确定性并产生更准确和可靠结果方面的能力而成为最常用的二型模糊集。Fine-Kinney概念首次通过文献与区间二型模糊集概念和TOPSIS合并。为了证明所提方法的适用性，在一家枪厂的镀铬单元中进行了一项案例研究。还进行了一些有益的验证和敏感性分析。最后，作为我们本书的一个创造性贡献，进行了所提方法的Python实现。

第4章旨在将Fine-Kinney职业风险评估概念适应于使用区间值毕达哥拉斯模糊集的VIKOR多属性决策方法。经典模糊集理论已通过提出多种扩展版本得到改进。其中之一是毕达哥拉斯模糊集。在本章中，我们使用这种类型的模糊集与VIKOR，因为它比其他模糊集更能反映职业风险评估和决策中的不确定性。

扩展。为证明所提方法的适用性，我们以一家枪炮工厂镀铬单元表面处理区的活动为案例进行了研究。我们还执行了一些额外的分析，以检验该方法的稳健性和有效性。最后，文中给出了所提方法的Python实现代码，供学者和实践者在进一步研究中使用。

第五章提出了一种新颖的职业风险评估方法，该方法在直觉模糊集概念下，将TODIM法与Fine–Kinney法相结合。Fine–Kinney的风险参数和职业健康安全专家的权重通过直觉模糊加权平均（IFWA）算子进行聚合。因此，我们使用所提方法对危险源进行了量化评估和优先级排序。为说明这一新颖的风险评估方法，我们处理了一家工厂枪支和步枪装配线的流程。我们进行了全面的风险评估，以提高工业中的操作安全性和可靠性。我们之所以在现有研究中采用直觉模糊集，是因为与经典模糊扩展相比，它们能更好地通过隶属函数和非隶属函数在决策中反映不确定性。我们通过改变TODIM的衰减参数进行了一次额外的灵敏度分析，以检验该方法的有效性。最后，也提供了所提方法的Python实现代码。

第六章处理了一种基于Fine–Kinney的职业风险评估，该评估采用六边形模糊多目标优化比分析法（HFMULTIMOORA）。六边形模糊数（HFN）可以作为一种有效的逻辑工具，简化对模糊信息的理解。HFN以一种综合的方式呈现通常的信息，同时模糊部分也能以合理的方式加以说明。在本章中，我们提出了一种改进的Fine–Kinney职业风险评估方法，该方法集成了MULTIMOORA和HFN。为展示该新方法的适用性，我们提供了一个水泥厂生料磨风险评估的案例研究。我们使用两种聚合工具——倒数排序法和优势理论——进行了比较分析。最后，所提方法的Python实现也已完成，以便在未来对相关人员有所助益。

第七章包含一种改进的Fine–Kinney方法，该方法使用了中智集。中智集比经典模糊集理论能更好地反映现实世界问题中的不确定性和模糊性。它考虑了三种决策情境，即不确定性、真实性和虚假性。在Zadeh的传统模糊集理论中，只有一个隶属函数模糊集度。但在中智环境中，它考虑了三个隶属函数。与直觉模糊集不同，中智集考虑了不确定度。在本章中，我们在Fine–Kinney职业风险评估概念下，应用了中智集的一种特殊形式——单值中智集（SVN）结合TOPSIS。由于单纯的TOPSIS无法处理现实世界问题中通常存在的不精确和模糊信息，我们采用了SVN与TOPSIS的集成。为展示该新方法的适用性，我们提供了一个风力涡轮机运行时风险评估的案例研究。我们与一些类似方法进行了比较分析，并通过改变Fine–Kinney参数的权重进行了灵敏度分析。最后，与其他章节一样，我们实现了所提方法的Python代码。

第八章，我们改进了Fine–Kinney职业风险评估方法，加入了区间二型模糊QUALIFLEX（IT2FQUALIFLEX）。QUALIFLEX是一种基于优劣解距离法的多属性决策方法，由Paelinck广义Jacquet–Lagrez排列法扩展而来。与其他基于优劣解距离的方案类似，它考虑的解是危险源的比较。在本章中，我们将区间二型模糊集（IT2FS）引入QUALIFLEX，因为它能很好地反映决策中的不确定性。基于Fine–Kinney概念的IT2FQUALIFLEX算法为职业健康安全风险评估提供了一种实用且稳健的方法。除了提出这一新方法外，我们还在镀铬单元进行了一个案例研究。本研究还进行了一项验证。最后，所提方法在Python中得以实现。

最后一章（第9章）提供了一种改进的Fine–Kinney职业风险评估方法，该方法结合了区间二型模糊VIKOR（IT2FVIKOR）。VIKOR是由Opricovic（1998）提出的一种折衷多属性决策方法。与其他基于折衷解的方法类似，它考虑的是最接近理想解的方案。在本章中，我们将区间二型模糊集（IT2FS）引入VIKOR，因为它能很好地反映决策中的不确定性。基于Fine–Kinney概念的IT2FVIKOR算法为职业健康安全风险评估提供了一种实用且稳健的方法。除了提出这一新方法外，我们还在一家枪炮工厂的枪支和步枪枪管外部表面氧化和着色单元进行了一个案例研究。本研究还附带了一项验证和一项灵敏度分析。最后，所提方法在Python中得以实现。

本书将成为职业风险管理领域专业人员和研究人员最重要的指导书籍之一。它可以被视为一份指南文件，说明工业组织如何主动识别、管理和减轻患者危害的风险。它也旨在成为研究生和本科生的重要参考书。

最后，我们作为本书的四位编辑，感谢家人始终如一的爱、耐心和支持。没有他们独特的支持，我们将无法完成此书。谨以此书献给所有相关人士，并致以最美好的祝愿。

土耳其 通杰利
土耳其 加济安泰普
土耳其 通杰利
土耳其 伊斯坦布尔
2020年3月

穆罕默德·居尔
苏莱曼·梅特
法鲁克·塞林
埃尔坎·切利克

### 参考文献

1.  Fine, W. T. (1971). Mathematical evaluations for controlling hazards. *Journal of Safety Research, 3*(4), 157–166.
2.  Kinney, G. F., & Wiruth, A. D. (1976). *Practical risk analysis for safety management* (pp. 1–20). Naval Weapons Center.

## 第1章
基于模糊集的Fine–Kinney职业风险评估方法及其扩展：技术综述

**摘要** Fine–Kinney方法（Fine发表于《安全研究杂志》1971年第3期第157–166页；Kinney与Wiruth发表于《安全管理实用风险分析》，海军武器中心，1976年第1–20页），最初在20世纪70年代作为一种职业健康与安全风险分析工具被引入，是一种系统性的方法论，为因特定危害产生的风险提供了计算公式。在其最初版本的传统形式中，风险值（RS）是通过概率（P）、暴露（E）和后果（C）参数的数学乘积计算得出的。这些计算出的风险值用于确定纠正措施的优先级，以消除风险或将影响降低到合理水平。这种简单而实用的方法深受中小企业青睐并得到实施。在学术文献中，它已被应用于许多风险分析问题，尽管最近发现其存在一些缺点。在该方法中，未对每个风险参数进行权重分配。此外，很难精确评估后果、暴露和概率。多准则决策（MCDM）是国际标准制定组织和文献学者在职业健康与安全风险分析中使用的一系列方法。在经典的MCDM方法中，决策准则的性能值和权重是精确已知的，并以清晰数字指定。然而，许多现实世界的问题包含不确定性，专家的知识和判断无法精确表达。基于模糊的MCDM方法旨在更好地反映不确定性的类型和程度，与经典方法相比能产生更准确的结果。在本章中，我们首先介绍Fine–Kinney方法的基础知识，包括其实施程序、基本术语和缺点。然后，我们对Fine–Kinney职业风险评估方法及其通过模糊集进行扩展的技术现状进行综述。从综述中获得的图形化结果被展示出来以显示当前状态。本章还包含了未来工作建议，以展示可能的空白和潜在的机会。



### 1.1 经典 Fine–Kinney 方法

该方法是为风险评估问题而开发的。它是一种简单的技术，可以很容易地被制造业到服务业的任何行业的安全利益相关者采用。在此方法中，风险度 (RS) 通过将 $P$、$E$ 和 $C$ 的参数相乘来计算。风险评分的公式如下所示：$RS = P \times E \times C$。这三个参数的评级如图 1.1 所示。通过此图也可以获得风险聚类。$P$ 是危害事件的风险概率。$E$ 被描述为危害事件的发生频率。$C$ 被定义为不良事件最可能的结果 [1]。

随着时间的推移，已经提出了许多 Fine–Kinney 方法的变体。在进行 Fine–Kinney 职业风险评估中常用的一些术语定义如下：

*危害：* 它被定义为任何不安全的条件或不良事故事件的潜在来源。例如，在储罐中焊接；车辆刹车失灵；手工搬运重物。

*概率：* 它被定义为危害发生时发生事故或损坏的可能性。

*暴露：* 它被定义为危害事件的发生频率。

*后果：* 它被定义为潜在不良事故事件最可能的结果，包括伤害和财产损失。

*风险：* 它被定义为某事对目标产生影响的机会。它基于概率、暴露和后果。

*风险管理：* 它被定义为一个过程，包括确定背景、识别风险、分析风险、评估风险、处理风险、持续监控和审查以及沟通和咨询。

有关 Fine–Kinney 更详细的词汇表，请参阅 Fine [1]、Kinney 和 Wiruth [2] 以及 Dickson [3]。

#### 表 1.1 Fine-Kinney 职业风险评估的工作表样本格式

| 项目名称 | | 文件编号： | | 修订号 | |
| 文件名称 | | 编制日期： | | 页码 | |
| 活动和地点 | 危害和/或风险发生情况 | 危害后果 | 受影响对象 | 概率 | 暴露 | 后果 | 风险等级 (优先级) | 结果 | 拟实施的控制措施 | 概率 | 暴露 | 后果 | 风险等级 (优先级) | 控制措施负责人 |

要通过 Fine-Kinney 方法进行职业风险评估，必须遵循以下步骤：

- 步骤 1：列出可能导致不良后果的事故事件序列。

- 步骤 2：确定公式中各要素的值（概率、暴露和后果）。这些值如图 1.1 所示。

- 步骤 3：代入公式并确定风险度 (RS)。

- 步骤 4：为预防行动确定危害的优先级。危害根据风险度 (RS) 按降序排列优先级。此后，应考虑针对高风险危害建议的控制措施。

- 步骤 5：通过总结分析结果编制 Fine-Kinney 职业风险评估报告。表 1.1 展示了一个关于 Fine-Kinney 的工作表示例。

- 步骤 6：计算修订后的风险度 (RS) 以降低或消除危害带来的风险。在建议的控制措施和纠正行动实施后，风险评估团队应重新评估每个风险序列的 P、E 和 C。这种风险重新评估非常重要，因为它显示了与每项危害相关的风险改善程度（降低到可接受水平或长期完全消除）。

### 1.2 Fine–Kinney 方法的缺点

经典的 Fine–Kinney 方法被认为是一种有益的职业风险评估工具，有助于评估潜在的危害和相关风险。然而，在当前的学术知识中，这种方法的经典风险度 (RS) 计算存在一些缺点。其中一些总结如下 [4, 5]：

- 在风险度 (RS) 计算中忽略了 P、E 和 C 的相对重要性（权重）值。
- P、E 和 C 的不同组合可能导致相同的风险度 (RS) 值，但它们在风险含义下的意义可能完全不同。这种情况可能导致一些高风险危害未被注意。
- 计算出的风险度 (RS) 值受到质疑，并非基于确切的科学来源。为什么应该将 P、E 和 C 相乘以获得风险度 (RS)，这没有科学和现实的依据。
- 危害与危害原因之间的相互关系没有得到充分讨论。
- “P、E 和 C” 参数是基于具有离散测量值的量表进行分析的。然而，在顺序尺度上计算乘积是没有意义的。
- 风险度 (RS) 仅根据三个风险因素计算，主要涉及职业安全。一些其他关键参数，如成本、预防、对不使用个人防护设备的敏感性、对不执行维护的敏感性、未检测等，不幸地超出了范围。
- 概率定义不正确，事故原因归因的必要性，暴露因素估计，以及工人数。更多令人满意的论点请参见 [4]。
- 风险度 (RS) 计算的数学公式对风险参数值的变化极为敏感。风险参数值的小变化会导致风险度 (RS) 值产生非常不同的变化。

### 1.3 最新综述的方法论

针对经典 Fine–Kinney 方法的缺点，已经进行了多项研究，利用 MCDM 方法及其模糊扩展来改进 Fine–Kinney。在本章中，我们基于 MCDM 方法和模糊扩展，针对经典 Fine–Kinney 方法的不足，提供了一项最新综述。收集并分析了 2008 年至 2019 年间发表在国际期刊上的共 19 篇文章。在本节中，展示了最新综述的结果。对于本次综述，我们通过 "Fine–Kinney"、"风险评估"、"职业健康与安全 (OHS)"、"比例风险评估" 等关键词的各种组合在 Google Scholar 上进行了检索。我们排除了论文、报告和未发表的工作论文。学术知识中存在多种基于 MCDM 的职业风险评估模型来改进和扩展 Fine–Kinney。筛选和审查的论文被合并为四类：(1) 成对比较 MCDM 方法；(2) 混合 MCDM 方法；(3) 非 MCDM 方法；(4) 其他 MCDM 方法。这些论文将在下一节中详细研究。这些论文的分类如表 1.2 所示。

#### 表 1.2 Fine–Kinney 论文的分类

| 类别 | 使用的 MCDM 方法 | 参考文献 |
| :--- | :--- | :--- |
| 成对比较 MCDM 方法 | AHP | Kokangül et al. [6] |
| | AHP | Yılmaz and Ozcan [23] |
| | PFAHP | Karasan et al. [7] |
| | PFAHP | Ilbahar et al. [8] |
| | FAHP | Zhang et al. [24] |
| 混合 MCDM 方法 | FAHP, FVIKOR | Gul et al. [9] |
| | FAHP, FVIKOR | Gul et al. [10] |
| | FAHP, FVIKOR | Gul et al. [11] |
| 非 MCDM 方法 | – | Oturakçı et al. [13] |
| | | Marhavilas and Koulouriotis [14] |
| | | Gurcanli et al. [15] |
| | | Netro et al. [16] |
| | | Korkmaz et al. [17] |
| | | Makajic-Nikolic et al. [18] |
| | | Birgören [19] |
| | | Gul and Celik [20] |
| | | Supciller and Abali [21] |
| | | Oturakçı and Dağsuyu [22] |
| 其他 MCDM 方法 | MULTIMOORA, Choquet integral | Wang et al. [12] |

### 1.4 使用 MCDM 方法和模糊集的 Fine–Kinney

关于第一类模型，Kokangül et al. [6] 基于专家经验，对某制造设施进行了风险评估，确定了危害。历史事故记录被分类，并使用 AHP 方法确定了每类别的优先级。危害和相关风险也使用 Fine–Kinney 方法进行了评估。Fine Kinney 风险评估和 AHP 中的风险类别都被揭示出来，研究结果表明，Fine–Kinney 中的风险类别测量可以用于 AHP 方法获得的结果中，作为验证手段。



**AHP 方法**。Karasan 等人 [7] 和 Ilbahar 等人 [8] 进行的两项研究也使用了 AHP 的扩展版本。Karasan 等人 [7] 提出了一种新方法，即**安全与关键效应分析（SCEA）**，并首次在风险评估文献中考虑了其与毕达哥拉斯模糊集的扩展。在 [7] 的实际案例中，为一项开挖活动识别的危害使用 SCEA 和毕达哥拉斯模糊集进行了评估。所得结果与 FMEA 和 Fine–Kinney 方法进行了比较，发现所提出的方法基于所有必要参数提供了更可靠和信息丰富的输出。在 Ilbahar 等人 [8] 的研究中，一种新颖的集成方法——毕达哥拉斯模糊比例风险评估（PFPRA），包括 Fine Kinney、毕达哥拉斯模糊 AHP 和模糊推理系统——被应用于职业健康与安全领域。Wilma 和 Ozcan [23] 对建筑工地上使用的起重车辆进行了一项集成 AHP 和 Fine–Kinney 的风险分析与排序应用。Zhang 等人 [24] 提出了一种结合 FAHP 和 Fine–Kinney 的方法，用于机场运行态势风险评估。

除了单一方法外，在基于 Fine–Kinney 的风险评估文献中还存在许多混合多准则决策方法。Gul 等人 [9] 通过采用模糊层次分析法（FAHP）与模糊 VIKOR（FVIKOR）方法结合 Fine–Kinney 方法，为海事行业提出了一种基于风险的混合方法。在 Gul 等人 [10, 11] 的另外两项研究中，均应用了 FAHP 和 FVIKOR。其他多准则决策方法，如 MULTIMOORA 和 Choquet 积分，在 [12] 中与 Fine–Kinney 风险评估模型结合使用。

很多时候，Fine–Kinney 的研究并未结合多准则决策方法 [13–22]。Oturakçı 等人 [13] 对纯 Fine–Kinney 方法进行了改进。即为“概率”和“频率”参数重新创建了 Fine–Kinney 的替代标度。观察到，从新方法获得的风险评分比经典 Fine–Kinney 方法的风险评分更敏感。在 [14] 中，通过铝挤压工业的案例研究，对经典 5 × 5 矩阵方法与 Fine–Kinney 进行了比较。Netro 等人 [16] 将 Fine–Kinney 方法应用于供应链风险管理。另一方面，Korkmaz 等人 [17] 使用 Fine–Kinney 和 5S 方法论对工厂塑料注塑和装配部门的风险评估与管理过程进行了研究。从不同的应用视角出发，Makajic-Nikolic 等人 [18] 将最初为职业健康与安全分析开发的 Fine–Kinney 方法应用于恐怖主义在旅游目的地的风险评估。Birgören [19] 在方法论上对 Fine–Kinney 做出了贡献。作者研究了 Fine Kinney 风险分析方法中风险参数的计算挑战和解决方案建议。Gul 和 Celik [20] 将 Fine–Kinney 方法与基于模糊规则的专家系统相结合。处理了伊斯坦布尔（土耳其）轨道交通系统风险评估的案例，并讨论了与经典 Fine–Kinney 方法的比较。在 [21] 中，作者倾向于将 Fine–Kinney 方法称为比例风险评估技术（PRAT）。他们首次提出了使用模糊 PRAT 进行风险分析，以克服传统 PRAT 方法的缺点。Oturakçı 和 Dağsuyu [22] 提出了使用基于规则的专家系统的模糊 Fine–Kinney 方法。

### 1.5 综述分析结果

基于对使用多准则决策方法及其模糊扩展改进 Fine-Kinney 的论文（19 篇）的综述，本章就年度出版趋势、Fine–Kinney 中采用的模糊集版本、文章发表的期刊、Fine–Kinney 的应用领域、论文中使用的多准则决策方法、是否进行了比较分析、是否进行了敏感性分析以及应用类型进行了简要分析。分析结果见下图（图 1.2、1.3、1.4、1.5 和 1.6）。

本章共分析了 19 篇论文。其中大部分 17 篇（89%）属于期刊文章，2 篇（11%）论文发表于选定的会议论文集。当我们观察研究的时间分布时，可以看出

![img/0bf375213233b9d6406aa7c2e8bb4cdf_20_0.png](img/0bf375213233b9d6406aa7c2e8bb4cdf_20_0.png)

**图 1.2** Fine-Kinney 论文的出版趋势

![img/0bf375213233b9d6406aa7c2e8bb4cdf_20_1.png](img/0bf375213233b9d6406aa7c2e8bb4cdf_20_1.png)

**图 1.3** Fine–Kinney 论文中使用的模糊集扩展的分布

![img/0bf375213233b9d6406aa7c2e8bb4cdf_21_0.png](img/0bf375213233b9d6406aa7c2e8bb4cdf_21_0.png)

**图 1.4** Fine-Kinney 论文按期刊的分布

近年来呈现上升趋势。从图 1.2 可以清楚地看到 2016 年后文章数量的显著增加。该趋势具有较高的 $R^2$ 值（85%）。这表明关于 Fine–Kinney 的论文在职业健康与安全风险评估文献中正在增加。该系数是通过多项式回归分析确定的。

图 1.3 显示了使用各种版本模糊集的基于 Fine–Kinney 的研究的分布。在相关应用中至少使用一种模糊集版本的研究中，21% 的研究（n = 4，共 19 篇论文）倾向于使用三角形模糊数。最常偏好的模糊数版本如下：基于规则的模糊专家系统（n = 3，16%）和毕达哥拉斯模糊集（n = 2，11%）。在其余 10 项研究中，未使用基于模糊的模型。

图 1.4 显示了发表这些研究的学术期刊的分布。*Safety Science* 发表的关于基于 Fine–Kinney 的风险评估方法的论文最多（n = 4），其次是 *Human and Ecological Risk Assessment*（n = 2）和 *Journal of Loss Prevention in the Process Industries*（n = 2）。

在应用领域方面，“制造业”构成了论文总数的近四分之一以上。有四篇论文集中在这个应用领域（图 1.5）。它们专注于维修车间、焊接装配工作、铝挤压工业和燃气表制造厂中的特定问题。另一个研究最多的应用领域是“建筑业”和“海事”，分别有四篇和两篇论文。“交通运输”、“安全”、“供应链”、“纺织”、“能源”和“国防”是 Fine-Kinney 的其他应用学科。

职业风险评估研究的两个重要阶段是比较分析和敏感性分析。是否进行这两种分析中的任何一种都是影响职业风险分析质量的一个重要因素。综述论文的结果显示，进行比较分析的研究比例相当高（n = 13，68%）（图 1.6）。相反，敏感性分析的比例相当低（n = 1，5%）。

![img/0bf375213233b9d6406aa7c2e8bb4cdf_22_0.png](img/0bf375213233b9d6406aa7c2e8bb4cdf_22_0.png)

**图 1.5** Fine–Kinney 论文按应用领域的分布

![img/0bf375213233b9d6406aa7c2e8bb4cdf_22_1.png](img/0bf375213233b9d6406aa7c2e8bb4cdf_22_1.png)

**图 1.6** 比较分析和敏感性分析的情况分析

### 1.6 结论

本章首先介绍了 Fine–Kinney 方法的基础知识，包括其实施步骤、基本术语和缺点。然后，提供了对 Fine–Kinney 职业风险评估方法及其通过模糊集扩展的最新综述。从综述中获得的图形结果被用来展示当前状态。三角形模糊集和毕达哥拉斯模糊集等模糊扩展在所有扩展中处于前列。它们使经典的 Fine–Kinney 在处理实际和理论风险评估问题时更具代表性和可操作性。另一方面，迄今为止尚未提出涉及犹豫、直觉、区间二型和中智模糊集的多准则决策方法的经典 Fine–Kinney。在接下来的章节中，考虑到第 1.2 节中提到的缺点，将介绍新的、新颖的职业风险评估方法。

### 参考文献

1.  Fine, W. T. (1971). 用于控制危害的数学评估。*Journal of Safety Research, 3*(4), 157–166。
2.  Kinney, G. F., & Wiruth, A. D. (1976). *安全管理实用风险分析*（第 1–20 页）。海军武器中心。
3.  Dickson, T. J. (2002). 计算风险：30 年后的 Fine 数学公式。*Journal of Outdoor and Environmental Education, 6*(1), 31–39。
4.  Birgören, B. (2017). Fine Kinney 风险分析方法中风险因素的计算挑战和解决方案建议。*Uluslararası Mühendislik Araştırma ve Geliştirme Dergisi, 9*(1), 19–25。
5.  Gul, M. (2018). 基于多准则决策方法及其模糊版本的职业健康与安全风险评估方法综述。*Human and Ecological Risk Assessment: An International Journal, 24*(7), 1723–1760。
6.  Kokangül, A., Polat, U., & Dağsuyu, C. (2017). 使用 AHP 和 Fine Kinney 方法进行风险评估的新近似方法。*Safety Science, 91*, 24–32。
7.  Karasan, A., Ilbahar, E., Cebi, S., & Kahraman, C. (2018). 一种新的风险评估方法：安全与关键效应分析（SCEA）及其与毕达哥拉斯模糊集的扩展。*Safety Science, 108*, 173–187。
8.  Ilbahar, E., Karasan, A., Cebi, S., & Kahraman, C. (2018). 使用毕达哥拉斯模糊 AHP 和模糊推理系统进行职业健康与安全风险评估的新方法。*Safety Science, 103*, 124–136。
9.  Gul, M., Celik, E., & Akyuz, E. (2017). 海事应用的混合风险评估方法：压载舱维护案例。*Human and Ecological Risk Assessment: An International Journal, 23*(6), 1389–1403。
10. Gul, M., Guven, B., & Guneri, A. F. (2018). 使用 FAHP-FVIKOR 融合的新型基于 Fine–Kinney 的风险评估框架。*Journal of Loss Prevention in the Process Industries, 53*, 3–16。
11. Gul, M., Guneri, A. F., & Baskan, M. (2018). 风力涡轮机建设和运行期的职业风险评估方法。*Global Journal of Environmental Science and Management, 4*(3), 281–298。
12. Wang, W., Liu, X., & Qin, Y. (2018). 基于 Choquet 积分的扩展 MULTIMOORA 方法的模糊 Fine–Kinney 风险评估方法。*Computers & Industrial Engineering, 125*, 111–123。
13. Oturakçı, M., Dağsuyu, C., & Kokangül, A. (2015). Fine Kinney 方法的新方法及实施研究。*Alphanumeric Journal, 3*(2), 83–92。
14. Marhavilas, P. K., & Koulouriotis, D. E. (2008). 使用定量评估技术和真实事故数据的风险估算方法论框架：在铝挤压工业中的应用。*Journal of Loss Prevention in the Process Industries, 21*(6), 596–603。



### 参考文献

- 15. Gurcanli, G. E., Bilir, S., & Sevim, M. (2015). 住宅建筑施工项目基于活动的风险评估与安全成本估算。*Safety Science*, 80, 1–12.
- 16. Netro, Z. G. C., Romero, E. D. L. T., & Flores, J. L. M. (2018). Fine–Kinney方法在供应链风险评估中的应用。*WIT Transactions on The Built Environment*, 174, 43–55.
- 17. Korkmaz, E., Iskender, G., & Babuna, F. G. (2016, October). 燃气表制造工厂的职业健康与安全评估。载于*IOP Conference Series: Earth and Environmental Science* (Vol. 44, No. 3, p. 032015). IOP Publishing.
- 18. Makajić-Nikolić, D., Kuzmanović, M., & Panić, B. (2018). 旅游目的地恐怖主义风险评估。载于*XIII Balkan Conference on Operational Research (BALCOR)* (pp. 341–348). The Mathematical Institute of the Serbian Academy of Sciences and Arts.
- 19. Birgören, B. (2017). Fine Kinney风险分析方法中风险因素计算挑战与解决方案建议。*International Journal of Engineering Research and Development*, 9(1), 19–25.
- 20. Gul, M., & Celik, E. (2018). 基于模糊规则的Fine–Kinney风险评估方法在铁路运输系统中的应用。*Human and Ecological Risk Assessment: An International Journal*, 24(7), 1786–1812.
- 21. Supciller, A. A., & Abali, N. (2015). 基于模糊比例风险评估技术（模糊PRAT）的风险分析范围内的职业健康与安全。*Quality and Reliability Engineering International*, 31(7), 1137–1150.
- 22. Oturakçı, M., & Dağsuyu, C. (2017). 风险评估中的模糊Fine–Kinney方法及其应用。*Karaelmas Journal of Occupational Health and Safety*, 1(1), 17–25.
- 23. Yilmaz, F., & Ozcan, M. S. (2019). 结合AHP和Fine–Kinney方法的建筑工地起重车辆风险分析与排序应用。*Advances in Science and Technology Research Journal*, 13(3), 152–161.
- 24. Zhang, X., Xing, X., Xie, Y., Zhang, Y., Xing, Z., & Luo, X. (2019). 机场运行态势风险评估：基于FAHP和Fine Kinney的组合方法。*Journal of Construction Engineering and Management*.

## 第二章
基于模糊最佳最差法（F-BWM）和模糊MAIRCA的Fine–Kinney职业风险评估

**摘要** Rezaei提出的最佳最差法（BWM）（Omega 53:49–57, [1]）是一种多准则决策方法，旨在通过进行更少的成对比较和使用更具一致性的决策矩阵来确定准则的权重。在本章中，我们使用能较好反映现实世界问题不确定性的三角模糊数，而不是精确数字，与BWM方法结合（Guo and Zhao in Knowl Based Syst 121:23–31, [2]）来确定因素权重。首次在文献中使用模糊最佳最差法（F-BWM）建立了一个基于Fine–Kinney职业健康与安全风险评估方法的模型。Fine–Kinney方法的三个参数通过F-BWM的数学模型进行加权。然后，通过模糊多属性理想现实比较分析（F-MAIRCA）对风险进行排序。通过一个案例研究证明了该方法的可行性，并且除了这个案例研究外，还进行了一项比较研究以验证所提出方法的有效性。该方法得出的结论是，Fine–Kinney方法、BWM、MAIRCA和三角模糊集，单独或综合考虑这些方法的优势，使风险决策过程更加动态化。

#### 2.1 模糊集理论、BWM和MAIRCA

##### 2.1.1 模糊集理论概述

在本小节中，将提供关于模糊集符号的一般概述。Lotfi A. Zadeh于1965年首次提出的模糊集，涉及决策过程中人类决策和评估的不确定性。现实世界的决策问题涉及模糊性和不确定性，因为决策、目标、约束和可能的行动并未完全知晓[3]。在结合个体或群体决策者的各种经验、观点、想法和动机时，最好将他们的语言术语转化为模糊数字。因此，群体决策问题实际上产生了模糊数字。三角模糊数$\tilde{A}$可以定义为$\tilde{A} = (l, m, u)$，其中$l$, $m$, 和 $u$分别表示其下限、中值和上限。这里必须满足不等式（$l \le m \le u$）。这个三角模糊数的隶属函数如下所示（图2.1）：

$$ \mu_{\tilde{A}}(x) = \begin{cases} 0, & x < l \\ (x - l) / (m - l), & l \le x \le m \\ (u - x) / (u - m), & m \le x \le u \\ 0, & x \ge u \end{cases} \quad (2.1) $$

图2.1还展示了一个具有其隶属函数的三角模糊数。表2.1给出了包含语言术语和相应三角模糊数的标度。

**表2.1 语言标度及其对应的模糊数**

| 语言术语 | 三角模糊数 |
| :--- | :--- |
| 同等重要 (EI) | (1, 1, 1) |
| 稍微重要 (WI) | (2/3, 1, 1.5) |
| 明显重要 (FI) | (1.5, 2, 2.5) |
| 非常重要 (VI) | (2.5, 3, 3.5) |
| 极端重要 (AI) | (3.5, 4, 4.5) |

对于任意两个三角模糊数$\tilde{A}_1 = (l_1, m_1, u_1)$和$\tilde{A}_2 = (l_2, m_2, u_2)$，两个三角模糊数的代数运算可计算如下：

加法运算；

$$ \tilde{A}_1 + \tilde{A}_2 = (l_1 + l_2, m_1 + m_2, u_1 + u_2) \quad (2.2) $$

减法运算；

$$ \tilde{A}_1 - \tilde{A}_2 = (l_1 - u_2, m_1 - m_2, u_1 - l_2) \quad (2.3) $$

乘法运算；

$$ \tilde{A}_1 \times \tilde{A}_2 = (l_1 \times l_2, m_1 \times m_2, u_1 \times u_2) \quad (2.4) $$

乘以固定数运算；

$$ k \times \tilde{A}_1 = (k \times l_1, k \times m_1, k \times u_1), (k > 0) \quad (2.5) $$

除以固定数运算；

$$ \frac{\tilde{A}_1}{k} = \left(\frac{l_1}{k}, \frac{m_1}{k}, \frac{u_1}{k}\right), (k > 0) \quad (2.6) $$

用于排序的三角模糊数的分级均值集成表示（GMIR）$R(\tilde{A}_i)$计算如下：

$$ R(\tilde{A}_i) = \frac{l_i + 4m_i + u_i}{6} \quad (2.7) $$

##### 2.1.2 BWM方法

传统的BWM方法最初由Rezaei [1]创建，作为一种多准则决策方法，用于准则的权重分配，其特点是进行更少的成对比较矩阵并获得更具一致性的矩阵。

BWM的主要步骤如下：

1.  描述问题及其决策准则，
2.  定义最关键和最不关键的准则，
3.  定义最关键准则相对于所有其他准则的偏好（最佳对其他准则向量），
4.  定义最不关键准则相对于所有其他准则的偏好（最差对其他准则向量），
5.  检查一致性，以及
6.  求出准则的重要性权重。

我们考虑一组准则$(e_1, e_2, \ldots, e_n)$，然后选择最关键的准则，并使用Saaty传统的9点标度与其他准则进行比较。为此，这提供了最佳对其他准则向量：$E_a = (e_{a1}, e_{a2}, \ldots, e_{an})$，且$e_{aa} = 1$。然而，最差对其他准则向量是：$E_b = (e_{1b}, e_{2b}, \ldots, e_{nb})^T$，使用相同的标度。

推导出重要性权重后，使用以下公式进行一致性检查：

**表2.2 一致性指标（CI）值**

| $e_{ab}$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 一致性指标（最大 $\xi$） | 0.0 | 0.44 | 1.0 | 1.63 | 2.3 | 3.0 | 3.73 | 4.47 | 5.23 |

$$ \xi^2 - (1 + 2u_{BW})\xi + (u_{BW}^2 - u_{BW}) = 0 $$

$$ 一致性比率 = \frac{\xi^*}{一致性指标} \quad (2.8) $$

其中表2.2显示了一致性指标值。

为了获得每个准则的重要性权重值，必须最小化所有$j$的$\left| \frac{w_a}{w_j} - e_{aj} \right|$和$\left| \frac{w_j}{w_b} - e_{jb} \right|$的值。为了使重要性权重为正和，必须解决以下数学建模问题：

$$\min \max_j \left\{ \left| \frac{w_a}{w_j} - e_{aj} \right|, \left| \frac{w_j}{w_b} - e_{jb} \right| \right\}$$

$$s.t.$$

$$\sum_j b_j = 1$$

$$b_j \geq 0, \text{ 对所有 } j \quad (2.9)$$

然后将数学建模问题转化为以下问题：

$$\min \xi$$

$$s.t.$$

$$\left| \frac{w_a}{w_j} - e_{aj} \right| \leq \xi, \text{ 对所有 } j$$

$$\left| \frac{w_j}{w_b} - e_{jb} \right| \leq \xi, \text{ 对所有 } j$$

$$\sum_j b_j = 1$$

$$b_j \geq 0, \text{ 对所有 } j \quad (2.10)$$

通过求解此问题，我们获得最优重要性权重和$\xi^*$。



### 2.1.3 F-MAIRCA方法

MAIRCA是近年来开发的一种多准则决策方法，最初由贝尔格莱德国防大学物流研究中心的Pamučar等人[4]提出。与其他流行的多准则决策方法（TOPSIS、PROMETHEE、DEMATEL、ELECTRE等）一样，该方法已应用于各种问题和应用领域。它使用简单的数学算法，其概念类似于TOPSIS中的理想解和负理想解。为了处理更多的不确定性或模糊性，本章将F-MAIRCA引入我们提出的风险评估模型。算法阶段源自Boral等人[5]，总结如下：

- 1. 建立问题并从专家处获取语言初始决策矩阵，
- 2. 构建模糊综合决策矩阵，
- 3. 确定备选方案的偏好，
- 4. 确定模糊理论权重矩阵，
- 5. 构建标准化的初始模糊综合决策矩阵，
- 6. 确定模糊实际权重矩阵，
- 7. 计算模糊理论权重矩阵与模糊实际权重矩阵之间的距离，
- 8. 求和差值，并且
- 9. 对备选方案进行排序。

### 2.2 使用F-BWM和F-MAIRCA提出的基于Fine-Kinney的方法

在F-BWM中，有$n$个准则。使用表2.1中提供的语言标度构建关于$n$个准则的模糊成对比较。然后，将决策者评估的语言术语转换为三角模糊数。从而得到模糊决策矩阵（成对比较矩阵）如下：

$$ \tilde{A} = \begin{bmatrix} c_1 & c_2 & \cdots & c_n \\ c_1 & \tilde{a}_{11} & \tilde{a}_{12} & \cdots & \tilde{a}_{1n} \\ c_2 & \tilde{a}_{21} & \tilde{a}_{22} & \cdots & \tilde{a}_{2n} \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ c_n & \tilde{a}_{n1} & \tilde{a}_{n2} & \cdots & \tilde{a}_{nn} \end{bmatrix} $$

其中$\tilde{a}_{ij}$表示准则$i$相对于准则$j$的相对模糊偏好，是一个三角模糊数；当$i = j$时，$\tilde{a}_{ij} = (1, 1, 1)$。

本章将基于原始研究[2]介绍F-BWM的详细步骤。

**步骤1：准则集设计。** 本研究中有$n$个决策准则$\{c_1, c_2, \ldots, c_n\}$。

**步骤2：识别最佳和最差准则。** 这里，最佳准则和最差准则分别表示为$c_B$和$c_W$。

**步骤3：对最佳准则进行模糊参考比较。** 模糊最佳对其他向量为：$\tilde{A}_B = \{\tilde{a}_{B1}, \tilde{a}_{B2}, \ldots, \tilde{a}_{Bn}\}$。
其中$\tilde{a}_{Bj}$表示最佳准则$c_B$相对于准则$j$的模糊偏好，$j = 1, 2, \ldots, n$。通常规则是$\tilde{a}_{BB} = (1, 1, 1)$。

**步骤4：对最差准则进行模糊参考比较。** 模糊其他对最差向量可以表示为：$\tilde{A}_W = \{\tilde{a}_{1W}, \tilde{a}_{2W}, \ldots, \tilde{a}_{nW}\}$。
其中$\tilde{a}_{iW}$表示准则$i$相对于最差准则$c_W$的模糊偏好，$i = 1, 2, \ldots, n$。

**步骤5：检查一致性。** 一致性比率的确定方式与BWM相同。

**步骤6：寻找最优重要性权重** $(\tilde{w}_1^*, \tilde{w}_2^*, \ldots, \tilde{w}_n^*)$。使用与清晰BWM相同的推导来获得最优权重。需要注意的是，F-BWM中的$\tilde{w}_B$、$\tilde{w}_j$和$\tilde{w}_W$是三角模糊数，这与BWM不同。在某些情况下，我们倾向于使用$\tilde{w}_j = (l_j^w, m_j^w, u_j^w)$进行最优方案选择。表示为三角模糊数$\tilde{w}_j = (l_j^w, m_j^w, u_j^w)$的准则模糊权重需要转换为清晰值。本章我们使用公式2.7将三角模糊数转换为清晰数。因此，我们可以确定以下用于获得最优模糊权重$(\tilde{w}_1^*, \tilde{w}_2^*, \ldots, \tilde{w}_n^*)$的约束优化问题。

$$ \min_{j} \max \left\{ \left| \frac{\tilde{w}_B}{\tilde{w}_j} - \tilde{a}_{Bj} \right|, \left| \frac{\tilde{w}_j}{\tilde{w}_W} - \tilde{a}_{jW} \right| \right\} $$
$$ \text{s.t.} \begin{cases} \sum_{j=1}^{n} R(\tilde{w}_i) = 1 \\ l_j^w \le m_j^w \le u_j^w \\ l_j^w \ge 0 \\ j = 1, 2, \ldots, n \end{cases} $$
(2.11)

其中$\tilde{w}_B = (l_B^w, m_B^w, u_B^w)$，$\tilde{w}_j = (l_j^w, m_j^w, u_j^w)$，$\tilde{w}_W = (l_W^w, m_W^w, u_W^w)$，$\tilde{a}_{Bj} = (l_{Bj}^w, m_{Bj}^w, u_{Bj}^w)$，以及$\tilde{a}_{jW} = (l_{jW}^w, m_{jW}^w, u_{jW}^w)$。公式(2.11)可以转换为以下问题。

$$ \min \xi $$
$$ \begin{cases} \left| \frac{\tilde{w}_B}{\tilde{w}_j} - \tilde{a}_{Bj} \right| \le \xi \\ \left| \frac{\tilde{w}_j}{\tilde{w}_W} - \tilde{a}_{jW} \right| \le \xi \\ \sum_{j=1}^n R(\tilde{w}_i) = 1 \\ l_j^w \le m_j^w \le u_j^w \\ l_j^w \ge 0 \\ j = 1, 2, \dots, n \end{cases} \quad (2.12) $$

其中$\xi = (l^\xi, m^\xi, u^\xi)$
考虑到$l^\xi \le m^\xi \le u^\xi$，$\xi^* = (k^*, k^*, k^*)$，$k^* \le l^\xi$，则公式(2.12)可以转换为

$$ \min \xi^* $$
$$ \begin{cases} \left| \frac{(l_B^w, m_B^w, u_B^w)}{(l_j^w, m_j^w, u_j^w)} - (l_{Bj}, m_{Bj}, u_{Bj}) \right| \le (k^*, k^*, k^*) \\ \left| \frac{(l_j^w, m_j^w, u_j^w)}{(l_W^w, m_W^w, u_W^w)} - (l_{jW}, m_{jW}, u_{jW}) \right| \le (k^*, k^*, k^*) \\ \sum_{j=1}^n R(\tilde{w}_i) = 1 \\ l_j^w \le m_j^w \le u_j^w \\ l_j^w \ge 0 \\ j = 1, 2, \dots, n \end{cases} \quad (2.13) $$

#### 步骤7：使用F-MAIRCA方法并考虑通过F-BWM加权的Fine-Kinney参数来评估风险。

在这一步，可以将F-MAIRCA方法应用于问题求解。这里的重点是展示F-BWM与Fine-Kinney职业风险评估相结合的适用性，这是本书的核心内容。
建议的方法在图2.2中作为分步流程进行说明。

![图2.2 建议方法中使用的主要步骤](img/0bf375213233b9d6406aa7c2e8bb4cdf_32_0.png)

### 2.3 案例研究

为了证明所提方法的适用性，进行了一项真实案例研究，用于水泥厂生料磨工艺的职业风险评估。作为该方法的初始步骤，应用F-BWM方法计算Fine-Kinney风险评估参数的权重值。此外，还检查了F-BWM中成对比较一致性是否可靠，发现该矩阵是可接受的。在第二阶段，F-MAIRCA用于对危害因素及其相关风险进行排序。以下是该方法应用于问题的分步说明。

#### 2.3.1 应用结果

在此应用中，处理了三个参数，即概率（*P*）、暴露（*E*）和后果（*C*）。此外，表2.3提供了所观察水泥厂生料磨工艺相关的风险清单。后果（*C*）和暴露（*E*）分别被确定为最佳和最差参数（步骤2）。应用了模糊参考比较，最佳参数和最差参数的模糊偏好的语言术语分别在表2.4和表2.5中给出。

**表2.3** 危害识别清单

| 危害编号 | 活动区域 | 危害识别 |
| :--- | :--- | :--- |
| 危害-1 | 取料机小车靠近和远离料堆 | 机器及其设备的旋转运动部件 |
| 危害-2 | 在取料机附近清洗斗前部 | 机器及其设备的旋转运动部件 |
| 危害-3 | 在取料机附近清洗斗前部 | 地面湿滑，工作区域不足且杂乱 |
| 危害-4 | 在取料机附近清洗斗前部 | 非人体工学设备/动作 |
| 危害-5 | 清洗取料机 | 高处坠落 |
| 危害-6 | 清洗取料机 | 非人体工学设备/动作 |
| 危害-7 | 清洗取料机 | 地面湿滑，工作区域不足且杂乱 |
| 危害-8 | 清洗取料机 | 手工搬运、举升、安装、装载、用力 |
| 危害-9 | 清洗传送带中继器和传送带底部 | 机器及其设备的旋转运动部件 |
| 危害-10 | 清洗传送带中继器和传送带底部 | 地面湿滑，工作区域不足且杂乱 |
| 危害-11 | 清洗传送带中继器和传送带底部 | 非人体工学设备/动作 |
| 危害-12 | 清洗传送带中继器和传送带底部 | 高处坠落 |
| 危害-13 | 清洗传送带中继器和传送带底部 | 固定和移动梯子及平台 |
| 危害-14 | 清洗传送带中继器和传送带底部 | 未预告启动 |

**表2.4** 来自最佳参数侧的语言变量评估

| Fine-Kinney风险参数 | P | E | C |
| :--- | :--- | :--- | :--- |
| 最佳因素 (C) | FI | VI | EI |

**表2.5** 来自最差参数侧的语言变量评估

| Fine-Kinney风险参数 | 最差因素 (E) |
| :--- | :--- |
| P | WI |
| E | EI |
| C | VI |

然后，根据表2.1可以得到模糊最佳对其他向量和模糊其他对最差向量（步骤3）。

$\tilde{a}_B = [(3/2, 2, 5/2), (5/2, 3, 7/2), (1, 1, 1)]$

$\tilde{a}_W = [(2/3, 1, 3/2), (1, 1, 1), (5/2, 3, 7/2)]$

然后，为了获得三个参数的最优模糊权重，构建了非线性约束模型如下：



## 2 基于Fine-Kinney的模糊职业风险评估 ...

min ξ*

$$
\begin{cases}
\left|\frac{(l_P^w, m_P^w, u_P^w)}{(l_P^w, m_P^w, u_P^w)} - (l_{PP}, m_{PP}, u_{PP})\right| \leq (e^*, e^*, e^*) \\
\left|\frac{(l_P^w, m_P^w, u_P^w)}{(l_E^w, m_E^w, u_E^w)} - (l_{PE}, m_{PE}, u_{PE})\right| \leq (e^*, e^*, e^*) \\
\left|\frac{(l_P^w, m_P^w, u_P^w)}{(l_C^w, m_C^w, u_C^w)} - (l_{PC}, m_{PC}, u_{PC})\right| \leq (e^*, e^*, e^*) \\
\left|\frac{(l_E^w, m_E^w, u_E^w)}{(l_P^w, m_P^w, u_P^w)} - (l_{PE}, m_{PE}, u_{PE})\right| \leq (e^*, e^*, e^*) \\
\left|\frac{(l_E^w, m_E^w, u_E^w)}{(l_E^w, m_E^w, u_E^w)} - (l_{EE}, m_{EE}, u_{EE})\right| \leq (e^*, e^*, e^*) \\
\left|\frac{(l_C^w, m_C^w, u_C^w)}{(l_E^w, m_E^w, u_E^w)} - (l_{CE}, m_{CE}, u_{CE})\right| \leq (e^*, e^*, e^*) \\
\sum_{j=P,E,C} R(\tilde{w}_j) = 1 \\
l_j^w \leq m_j^w \leq u_j^w \\
l_j^w \geq 0 \\
j = P, E, C
\end{cases}
$$

然后，使用清晰数表示，得到以下非线性约束优化问题。

min e

$$
\begin{cases}
l_P - 0.6667 * u_E - u_E * e \leq 0; l_P - 0.6667 * u_E + u_E * e \geq 0; m_P - 1 * m_E - m_E * e \leq 0; \\
m_P - 1 * m_E + m_E * e \geq 0; u_P - 1.5 * l_E - l_E * e \leq 0; u_P - 1.5 * l_E + l_E * e \geq 0; \\
l_C - 1.5 * u_P - u_P * e \leq 0; l_C - 1.5 * u_P + u_P * e \geq 0; m_C - 2 * m_P - m_P * e \leq 0; \\
m_C - 2 * m_P + m_P * e \geq 0; u_C - 2.5 * l_P - l_P * e \leq 0; u_C - 2.5 * l_P + l_P * e \geq 0; \\
l_C - 2.5 * u_E - u_E * e \leq 0; l_C - 2.5 * u_E + u_E * e \geq 0; m_C - 3 * m_E - m_E * e \leq 0; \\
m_C - 3 * m_E + m_E * e \geq 0; u_C - 3.5 * l_E - l_E * e \leq 0; u_C - 3.5 * l_E + l_E * e \geq 0; \\
l_P \leq m_P \leq u_P; l_E \leq m_E \leq u_E; l_C \leq m_C \leq u_C; \\
\frac{1}{6} * (l_P + 4 * m_P + u_P) + \frac{1}{6} * (l_E + 4 * m_E + u_E) + \frac{1}{6} * (l_C + 4 * m_C + u_C) = 1; \\
l_P > 0; l_E > 0; l_C > 0 \\
e \geq 0
\end{cases}
$$

三个参数（“P”、“E”和“C”）的最优模糊权重计算如下：

### 2.3 案例研究

然后，这些参数的清晰权重确定如下：$w^*_p = 0.250$, $w^*_E = 0.200$, $w^*_C = 0.550$。在此过程中，计算了一致性比率。$\bar{a}_{Bw} = a_{12} = (5/2, 3, 7/2)$是区间内最大的值，因此，使用表2.6，CI被视为6.69。一致性比率为$CR = 0.236/6.69 = 0.0352$，显示出良好的一致性（它非常接近于零）。

F-BWM的结果显示，“后果参数”(C)的权重最高，其次是“概率参数”(P)和“暴露参数”(E)，如表2.7所示。

在提出方法的最后一步中，使用F-MAIRCA模型对危害进行优先级排序。使用表2.8中给出的语言术语，我们首先获得如表2.9所示的模糊聚合决策矩阵。

按照第2.1.3节所示的步骤，我们获得F-MAIRCA模型的最终值。使用该模型，直接计算了差距值，并按照升序对危害进行排序（表2.10）。研究结果表明，最重要的三项风险是在“在靠近Reclaimer喷嘴处清洗铲斗前部”过程中的机械设备旋转部件及其设备（危害-2）、“在清洗传送带继电器和传送带底部”过程中未预告启动（危害-14）以及“在靠近Reclaimer喷嘴处清洗铲斗前部”期间地板湿滑、工作区域不足且杂乱（危害-3）。

| 语言术语 | EI | WI | FI | VI | AI |
|---|---|---|---|---|---|
| $\bar{a}_{Bw}$ | (1, 1, 1) | (2/3, 1, 3/2) | (3/2, 2, 5/2) | (5/2, 3, 7/2) | (7/2, 4, 9/2) |
| CI | 3 | 3.8 | 5.29 | 6.69 | 8.04 |

| 因素 | 模糊权重向量 | 去模糊化权重向量 | 排名 |
|---|---|---|---|
| P | (0.210, 0.246, 0.304) | 0.250 | 2 |
| E | (0.176, 0.199, 0.233) | 0.200 | 3 |
| C | (0.528, 0.550, 0.573) | 0.550 | 1 |

| 语言术语 | 模糊得分 |
|---|---|
| 很差 (VP) | (0, 0, 1) |
| 差 (P) | (0, 1, 3) |
| 中等偏差 (MP) | (1, 3, 5) |
| 一般 (F) | (3, 5, 7) |
| 中等偏好 (MG) | (5, 7, 9) |
| 好 (G) | (7, 9, 10) |
| 很好 (VG) | (9, 10, 10) |

24       2  基于Fine-Kinney的模糊职业风险评估 ...

表2.9  来自OHS专家共识的初始语言值

| 危害编号 | 概率 | 暴露 | 后果 |
|---|---|---|---|
| 危害-1 | P | P | G |
| 危害-2 | MP | G | G |
| 危害-3 | MP | MP | G |
| 危害-4 | F | G | VP |
| 危害-5 | F | MP | F |
| 危害-6 | MG | G | VP |
| 危害-7 | MP | G | F |
| 危害-8 | F | G | P |
| 危害-9 | MP | VP | G |
| 危害-10 | F | G | MP |
| 危害-11 | MG | MP | MP |
| 危害-12 | MP | MP | P |
| 危害-13 | F | MP | MP |
| 危害-14 | MP | G | G |

表2.10  由F-MAIRCA得出的最终风险分数和排名

| 危害 | 风险参数的差距值 | | | 差距值总和 | 排名 |
|---|---|---|---|---|---|
| | P | E | C | | |
| 危害-1 | 0.017 | 0.014 | 0.030 | 0.0616 | 4 |
| 危害-2 | 0.016 | 0.012 | 0.030 | 0.0581 | 1 |
| 危害-3 | 0.016 | 0.013 | 0.030 | 0.0600 | 2 |
| 危害-4 | 0.015 | 0.012 | 0.039 | 0.0655 | 12 |
| 危害-5 | 0.015 | 0.013 | 0.034 | 0.0626 | 6 |
| 危害-6 | 0.014 | 0.012 | 0.039 | 0.0643 | 9 |
| 危害-7 | 0.016 | 0.012 | 0.034 | 0.0618 | 5 |
| 危害-8 | 0.015 | 0.012 | 0.038 | 0.0645 | 10 |
| 危害-9 | 0.016 | 0.014 | 0.030 | 0.0610 | 3 |
| 危害-10 | 0.015 | 0.012 | 0.036 | 0.0627 | 7 |
| 危害-11 | 0.014 | 0.013 | 0.036 | 0.0635 | 8 |
| 危害-12 | 0.016 | 0.013 | 0.038 | 0.0676 | 13 |
| 危害-13 | 0.015 | 0.013 | 0.036 | 0.0646 | 11 |
| 危害-14 | 0.016 | 0.012 | 0.030 | 0.0581 | 1 |

#### 2.3.2 结果验证研究

在本小节中，对所得排名结果提供了一些验证测试。作为第一个验证研究，我们将现有方法（Fine–Kinney方法下的F-BWM和F-MAIRCA）的结果与其他流行的基于MCDM的方法进行了比较研究。然后我们观察了危害排名的变化。结果如表2.11所示。

根据表2.11得出的结果，所有求解方法的结果也得出危害-2是最关键的危害。接下来的序列是危害-14和危害-3。在使用经典Fine–Kinney的单一方法设置中，危害-11被排名为第四关键危害，与其他三种方法不同。否则，根据研究B和研究C，危害-9被排名为第四关键危害。当我们比较这些方法获得的结果时，观察到它们之间存在非常小的排名差异。

表2.11 第一个验证结果：不同方法排名的比较

| 危害 | 研究A | 研究B | 研究C | 研究D |
| :--- | :---: | :---: | :---: | :---: |
| 危害-1 | 4 | 6 | 5 | 11 |
| 危害-2 | 1 | 1 | 1 | 1 |
| 危害-3 | 2 | 3 | 3 | 3 |
| 危害-4 | 12 | 13 | 13 | 12 |
| 危害-5 | 6 | 7 | 8 | 5 |
| 危害-6 | 9 | 12 | 11 | 8 |
| 危害-7 | 5 | 5 | 6 | 6 |
| 危害-8 | 10 | 11 | 10 | 13 |
| 危害-9 | 3 | 4 | 4 | 7 |
| 危害-10 | 7 | 8 | 7 | 9 |
| 危害-11 | 8 | 9 | 9 | 4 |
| 危害-12 | 13 | 14 | 14 | 14 |
| 危害-13 | 11 | 10 | 12 | 10 |
| 危害-14 | 1 | 2 | 2 | 2 |

研究A 当前方法（Fine–Kinney下的F-BWM和F-MAIRCA）；研究B Fine–Kinney下的F-BWM和F-VIKOR [6]；研究C Fine–Kinney下的F-BWM和F-TOPSIS [7]；研究D 经典Fine–Kinney

经典Fine–Kinney方法与其他方法之间观察到的差异最大。尽管在文献中先前已证明的基准模型与我们当前方法之间没有观察到极端的排名变化，但这种集成方法在Fine–Kinney领域是新颖的。

作为第二个验证研究，我们进行了敏感性分析，并分析了危害排名随参数权重变化的变化。因此，我们交换了Fine–Kinney参数的权重向量。由于Fine–Kinney中有三个参数，在我们的案例研究中，总共创建了六种组合。为敏感性分析设计的Fine–Kinney参数权重向量如表2.12所示。

表2.12 为敏感性分析设计的权重向量

| ID | 权重向量 | 参数 | 模糊权重值 |
| :--- | :--- | :--- | :--- |
| $W_{PEC}$ | 权重向量-1 | 概率 | 0.210, 0.246, 0.304 |
| | | 暴露 | 0.176, 0.199, 0.233 |
| | | 后果 | 0.528, 0.550, 0.573 |
| $W_{PCE}$ | 权重向量-2 | 概率 | 0.210, 0.246, 0.304 |
| | | 暴露 | 0.528, 0.550, 0.573 |
| | | 后果 | 0.176, 0.199, 0.233 |
| $W_{EPC}$ | 权重向量-3 | 概率 | 0.176, 0.199, 0.233 |
| | | 暴露 | 0.210, 0.246, 0.304 |
| | | 后果 | 0.528, 0.550, 0.573 |
| $W_{ECP}$ | 权重向量-4 | 概率 | 0.176, 0.199, 0.233 |
| | | 暴露 | 0.528, 0.550, 0.573 |
| | | 后果 | 0.210, 0.246, 0.304 |
| $W_{CPE}$ | 权重向量-5 | 概率 | 0.528, 0.550, 0.573 |
| | | 暴露 | 0.210, 0.246, 0.304 |
| | | 后果 | 0.176, 0.199, 0.233 |
| $W_{CEP}$ | 权重向量-6 | 概率 | 0.528, 0.550, 0.573 |
| | | 暴露 | 0.176, 0.199, 0.233 |
| | | 后果 | 0.210, 0.246, 0.304 |



表 2.13 展示了针对敏感度分析的排序结果。从表 2.13 可以观察到，当权重向量发生变化时，危害因素的排序也会随之改变。因此，我们的方法对 Fine–Kinney 风险参数的权重是敏感的。危害-2 和危害-14 通常被列为最关键的两个危害因素。它们的排序根据最终权重向量（$\mathrm{W}_{\mathrm{CEP}}$）而有所调整。除了权重向量-5 和 6 之外，在所有组合中，危害-12 和危害-13 的排序均未发生变化。与文献中类似研究的结果相比，可以说我们所提出的方法获得的排序结果是可信且适用的。

表 2.13 参数权重变化时的排序变化

| 危害因素 | $\mathbf{W}_{\text{PEC}}$ | $\mathbf{W}_{\text{PCE}}$ | $\mathbf{W}_{\text{EPC}}$ | $\mathbf{W}_{\text{ECP}}$ | $\mathbf{W}_{\text{CPE}}$ | $\mathbf{W}_{\text{CEP}}$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 危害-1 | 4 | 12 | 5 | 11 | 11 | 13 |
| 危害-2 | 1 | 1 | 1 | 1 | 1 | 3 |
| 危害-3 | 2 | 8 | 2 | 7 | 7 | 10 |
| 危害-4 | 12 | 6 | 12 | 6 | 6 | 8 |
| 危害-5 | 6 | 9 | 7 | 8 | 8 | 7 |
| 危害-6 | 9 | 2 | 10 | 4 | 4 | 1 |
| 危害-7 | 5 | 4 | 4 | 2 | 2 | 9 |
| 危害-8 | 10 | 5 | 9 | 5 | 5 | 6 |
| 危害-9 | 3 | 11 | 3 | 12 | 12 | 12 |
| 危害-10 | 7 | 3 | 6 | 3 | 3 | 5 |
| 危害-11 | 8 | 7 | 8 | 9 | 9 | 2 |
| 危害-12 | 13 | 13 | 13 | 13 | 13 | 14 |
| 危害-13 | 11 | 10 | 11 | 10 | 10 | 11 |
| 危害-14 | 1 | 1 | 1 | 1 | 1 | 4 |

### 2.4 所提方法的 Python 实现

```python
## Chapter 2
### import required libraries
import numpy as np

### set initial variables
n_criteria = 3  # number of criteria
n_hazard = 14  # number of hazards
n_BWM = 3  # number of BWM values
n_fuzzy = 3  # number of fuzzy values
p_A = 1 / n_hazard
idm = []  # initial decision matrix
ndm = []  # normalized decision matrix
F_BWM = [  # L, M, U
    [0.21, 0.246, 0.304],  # P
    [0.176, 0.199, 0.233],  # E
    [0.528, 0.55, 0.573]  # C
]
fuzzy_scores = [
    ["VP", 0, 0, 1],  # Very poor (VP)
    ["P", 0, 1, 3],  # Poor (P)
    ["MP", 1, 3, 5],  # Medium poor (MP)
    ["F", 3, 5, 7],  # Fair (F)
    ["MG", 5, 7, 9],  # Medium good (MG)
    ["G", 7, 9, 10],  # Good (G)
    ["VG", 9, 10, 10]  # Very good (VG)
]

### ehe: 1st expert's hazard evaluation
ehe = [
    # Hazard ID, Probability, Exposure, Consequence
    ["Hazard-1", "P", "P", "G"],
    ["Hazard-2", "MP", "G", "G"],
    ["Hazard-3", "MP", "MP", "G"],
    ["Hazard-4", "F", "G", "VP"],
    ["Hazard-5", "F", "MP", "F"],
    ["Hazard-6", "MG", "G", "VP"],
    ["Hazard-7", "MP", "G", "F"],
    ["Hazard-8", "F", "G", "P"],
    ["Hazard-9", "MP", "VP", "G"],
    ["Hazard-10", "F", "G", "MP"],
    ["Hazard-11", "MG", "MP", "MP"],
    ["Hazard-12", "MP", "MP", "P"],
    ["Hazard-13", "F", "MP", "MP"],
    ["Hazard-14", "MP", "G", "G"]
]
```

```python
def rank(vector, da): # da -1:descending, 1:ascending
    order = np.zeros([len(vector), 1])
    unique_val = da * np.sort(da * np.unique(vector))
    for ix in range(0, len(unique_val)):
        order[np.argwhere(vector == unique_val[ix])] = ix + 1
    return order

def print_result(order, vector):
    print('Hazard Id, Rank, Value')
    for ix in range(0, len(order)):
        print(ehe[ix][0], ', ', int(order[ix]), ', ', vector[ix])
```

```python
### set initial decision matrix
for hz in ehe:
    temp_var = [] # temporary variable
    for cr in range(0, n_criteria):
        for fs in fuzzy_scores:
            if hz[cr + 1] == fs[0]:
                temp_var.append(fs[1:])
    idm.append(temp_var)

### set initial aggregate matrix (iam)
iam = np.sum(np.square(idm), axis=2)

### set normalized decision matrix
temp_var = np.sqrt(np.sum(iam, axis=0))

for rw in idm:
    temp_var2 = []
    for j in range(0, n_criteria):
        temp_var2.append(rw[j] / temp_var[j])
    ndm.append(temp_var2)

### set q value
tp = np.multiply(F_BWM, p_A) # tp: theoretical_ponder
ap = ndm * tp # ap: actual_ponder
sum_of_gap = np.sum(np.sqrt(np.sum(np.square(tp - ap), axis=2) / 3), axis=1)
```

```python
hazard_rank = rank(sum_of_gap, 1)
print_result(hazard_rank, sum_of_gap)
```

```python
"""
Output:
Hazard Id, Rank, Value
Hazard-1, 4, 0.061623349450804804
Hazard-2, 1, 0.05806150565291705
Hazard-3, 2, 0.05997926137974485
Hazard-4, 12, 0.0655328467463496
Hazard-5, 6, 0.06257321299623751
Hazard-6, 9, 0.06434445478286971
Hazard-7, 5, 0.06184422379555565
Hazard-8, 10, 0.06446020833920928
Hazard-9, 3, 0.06097932279472583
Hazard-10, 7, 0.0627238536398366
Hazard-11, 8, 0.06345321740318449
Hazard-12, 13, 0.06756673059218302
Hazard-13, 11, 0.06464160936666438
Hazard-14, 1, 0.05806150565291705
"""
```

### 参考文献

1.  Rezaei, J. (2015). Best-worst multi-criteria decision-making method. *Omega*, 53, 49–57.
2.  Guo, S., & Zhao, H. (2017). Fuzzy best-worst multi-criteria decision-making method and its applications. *Knowledge-Based Systems*, 121, 23–31.
3.  Zadeh, L. A. (1965). Fuzzy sets. *Information and Control*, 8(3), 338–353.
4.  Pamučar, D., Vasin, L., & Lukovac, L. (2014, October). Selection of railway level crossings for investing in security equipment using hybrid DEMATEL-MARICA model. In *XVI International Scientific-expert Conference on Railway, Railcon* (pp. 89–92).
5.  Boral, S., Howard, I., Chaturvedi, S. K., McKee, K., & Naikan, V. N. A. (2019). An integrated approach for fuzzy failure modes and effects analysis using fuzzy AHP and fuzzy MAIRCA. *Engineering Failure Analysis*, 104195.
6.  Gul, M. (2018). Application of Pythagorean fuzzy AHP and VIKOR methods in occupational health and safety risk assessment: The case of a gun and rifle barrel external surface oxidation and colouring unit. *International Journal of Occupational Safety and Ergonomics*, 1–14.
7.  Gul, M., & Guneri, A. F. (2016). A fuzzy multi criteria risk assessment based on decision matrix technique: A case study for aluminum industry. *Journal of Loss Prevention in the Process Industries*, 40, 89–100.

## 第 3 章
基于区间二型模糊 TOPSIS 的 Fine–Kinney 职业风险评估

**摘要** 本章提出了一种改进的 Fine–Kinney 职业风险评估方法，该方法采用著名的 MCDM 方法“TOPSIS”，并基于区间二型模糊集的概念。它被 Hwang 和 Yoon [1] 定义为一种通过与理想解相似性进行排序的方法。它基于与理想解和负理想解分离的概念。由于初始的基于精确数据的版本在反映决策者意见的不确定性方面逐渐不足，因此将模糊集集成到 TOPSIS 算法中，以提供一种稳健且全面的方法。区间二型模糊集是一型模糊集的改进版本，也是一般二型模糊集的一种特殊形式。由于一般二型模糊系统包含复杂的计算操作，因此无法轻易应用于职业风险评估等现实世界问题。区间二型模糊集是最常用的二型模糊集，因为它们具有处理更多不确定性并产生更准确、更稳健结果的能力。Fine–Kinney 概念首次通过文献与区间二型模糊集概念和 TOPSIS 相结合。为了证明所提方法的适用性，在一家枪厂的镀铬车间进行了案例研究。还进行了一些有益的验证和敏感度分析。最后，作为我们本书的创新贡献，进行了所提方法的 Python 实现。

### 3.1 区间二型模糊集与 TOPSIS

#### 3.1.1 区间二型模糊集概述

在定义所提出的区间二型 F-TOPSIS 方法之前，借助 Mendel 等人 [2]、Lee 和 Chen [3]、Chen 和 Lee [4]、Celik 等人 [5–8]、Soner 等人 [9]、Demirel 等人 [10]、Celik 和 Gumus [11, 12]、Kahraman 等人 [13] 以及 Celik [14] 进行的一些重要参考研究，概述了二型模糊集的定义：

i. 一个隶属函数为 $\mu_{\tilde{A}}$ 的二型模糊集 $\tilde{A}$，可以表示如下：

$$\tilde{A} = \left\{ ((x, u), \mu_{\tilde{A}}(x, u)) | \forall x \in X, \forall u \in J_X \subseteq [0, 1], 0 \le \mu_{\tilde{A}}(x, u) \le 1 \right\}$$

其中，$J_X$ 表示区间 [0, 1]。

ii. 如果所有 $\mu_{\tilde{A}}(x, u) = 1$，则 $\tilde{A}$ 被称为区间二型模糊集。它被认为是二型模糊集的一个特殊分支。

iii. 这种特殊类型模糊集中的上隶属函数和下隶属函数与一型隶属函数相同。隶属函数的参考点和高度根据 Chen 和 Lee [4] 的研究进行安排。图 3.1 展示了一个梯形区间二型模糊集的图形视图。其公式化表示如下：

$$\tilde{A}_i = \left( \tilde{A}_i^U, \tilde{A}_i^L \right) = \left( (a_{i1}^U, a_{i2}^U, a_{i3}^U, a_{i4}^U; H_1(\tilde{A}_i^U), H_2(\tilde{A}_i^U)), (a_{i1}^L, a_{i2}^L, a_{i3}^L, a_{i4}^L; H_1(\tilde{A}_i^L), H_2(\tilde{A}_i^L)) \right)$$

其中符号的含义如下：

- $\tilde{A}_i^U, \tilde{A}_i^L$：一型模糊集，
- $a_{i1}^U, a_{i2}^U, a_{i3}^U, a_{i4}^U, a_{i1}^L, a_{i2}^L, a_{i3}^L, a_{i4}^L$：$\tilde{A}_i$ 的参考点，
- $H_j(\tilde{A}_i^U)$：$a_{i(j+1)}^U$ 在上梯形隶属函数 $\tilde{A}_i^U$ 中的隶属值，$1 \le j \le 2$，以及
- $H_j(\tilde{A}_i^L)$：$a_{i(j+1)}^L$ 在下梯形隶属函数 $\tilde{A}_i^L$ 中的隶属值，$1 \le j \le 2$。

$H_1\left(\tilde{A}_i^U\right) \in [0, 1], H_2\left(\tilde{A}_i^U\right) \in [0, 1], H_1\left(\tilde{A}_i^L\right) \in [0, 1], H_2\left(\tilde{A}_i^L\right) \in [0, 1]$，且 $1 \le i \le n$。

### 3.1.2 TOPSIS 方法

传统的 TOPSIS 方法最初由 [15] 作为一种 MCDM 方法提出。根据该方法，每个评估因子都具有单调递增或递减的趋势。为了创建一个理想解集，从矩阵中选取加权评估因子中的最大值 [16]。它使用一个标准权重矩阵以及一个由备选方案、标准及其各自的性能度量组成的决策矩阵。

该方法的步骤总结如下：

1.  定义问题并构建包含备选方案和标准的决策矩阵，
2.  对第 1 步提供的决策矩阵进行归一化处理，
3.  制作加权归一化决策矩阵，
4.  找到理想解和负理想解，
5.  计算到理想解和负理想解的距离，
6.  计算备选方案相对于理想解的相对距离，以及
7.  按降序排列备选方案。最终得分最高的为最优备选方案。

### 3.2 基于区间二型模糊 TOPSIS 的 Fine–Kinney 方法

步骤 1：设 $A = \{A_1, A_2, \dots, A_n\}$ 表示备选方案集，$C = \{c_1, c_2, \dots, c_m\}$ 表示标准集，$D = \{D_1, D_2, \dots, D_K\}$ 表示决策者集。每位决策者参与为本研究设计的调查。在此调查中，每位决策者根据每个标准（在本章案例研究中指"Fine–Kinney 的三个风险参数"）为每个备选方案（在本章案例研究中指"危害"）给出一个性能值。每位决策者的性能值聚合如下：

$$E_c = (\tilde{\bar{c}}_{ij}^p)_{m \times n} = \begin{bmatrix} & A_1 & A_2 & \cdots & A_n \\ c_1 & \tilde{\bar{c}}_{11}^p & \tilde{\bar{c}}_{12}^p & \cdots & \tilde{\bar{c}}_{1n}^p \\ c_2 & \tilde{\bar{c}}_{21}^p & \tilde{\bar{c}}_{22}^p & \cdots & \tilde{\bar{c}}_{2n}^p \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ c_m & \tilde{\bar{c}}_{m1}^p & \tilde{\bar{c}}_{m2}^p & \cdots & \tilde{\bar{c}}_{mn}^p \end{bmatrix} \quad (3.1)$$

其中 $\tilde{\bar{c}}_{ij} = \left(\frac{\tilde{\bar{c}}_{ij}^1 \oplus \tilde{\bar{c}}_{ij}^2 \oplus \cdots \oplus \tilde{\bar{c}}_{ij}^k}{k}\right), 1 \leq i \leq m, 1 \leq j \leq n, 1 \leq c \leq k$，且 $k$ 表示专家数量。

$$\tilde{\bar{c}}_{ij} = \left(\left(a_{i1}^U, a_{i2}^U, a_{i3}^U, a_{i4}^U; H_1\left(\tilde{A}_i^U\right), H_2\left(\tilde{A}_i^U\right)\right), \left(a_{i1}^L, a_{i2}^L, a_{i3}^L, a_{i4}^L; H_1\left(\tilde{A}_i^L\right), H_2\left(\tilde{A}_i^L\right)\right)\right)$$

步骤 2：通过一种常见的 MCDM 方法（如 AHP、BWM 和 DEMATEL）或简单地主观分配，获得 Fine–Kinney 风险参数的权重矩阵 $W_s$。

$$W_s = (w_i^s)_{1 \times m} = \left[ c_1 \ c_2 \ \dots \ c_m \right] \left[ w_1^s, w_2^s, \dots, w_m^s \right] \quad (3.2)$$

步骤 3：将标准权重矩阵与决策矩阵相乘，得到加权决策矩阵。每个标准的加权决策矩阵定义如下：

$$\tilde{v}_{ij} = \tilde{c}_{ij} \times w_i \quad (3.3)$$

步骤 4：计算区间二型模糊集的排序值 $Rank(\tilde{v}_{ij})$。构建排序加权决策矩阵 $E_w$。

步骤 5：确定正理想解 $x^* = (v_1^*, v_2^*, \dots, v_m^*)$ 和负理想解 $x^- = (v_1^-, v_2^-, \dots, v_m^-)$，其中

$$v_i^* = \begin{cases} \max_{i \leq j \leq n} \left\{ Rank(\tilde{v}_{ij}) \right\}, & \text{如果 } f_i \in B \\ \min_{i \leq j \leq n} \left\{ Rank(\tilde{v}_{ij}) \right\}, & \text{如果 } f_i \in C \end{cases} \quad (3.4)$$

$$v_i^- = \begin{cases} \min_{i \leq j \leq n} \left\{ Rank(\tilde{v}_{ij}) \right\}, & \text{如果 } f_i \in B \\ \max_{i \leq j \leq n} \left\{ Rank(\tilde{v}_{ij}) \right\}, & \text{如果 } f_i \in C \end{cases} \quad (3.5)$$

然后，确定正理想解距离 $d^*(x_j)$ 和负理想解距离 $d^-(x_j)$，如下所示：

$$d^*(x_j) = \sqrt{\sum_{i \in I} \left( Rank(\tilde{v}_{ij}) - v_i^* \right)^2} \quad (3.6)$$

$$d^-(x_j) = \sqrt{\sum_{i \in I} \left( Rank(\tilde{v}_{ij}) - v_i^- \right)^2} \quad (3.7)$$

$\tilde{A}_i$ 的排序值 $Rank(\tilde{A}_i)$ 定义如下：

$$Rank(\tilde{A}_i) = M_1(\tilde{v}_i^U) + M_1(\tilde{v}_i^L) + M_2(\tilde{v}_i^U) + M_2(\tilde{v}_i^L) + M_3(\tilde{v}_i^U) + M_3(\tilde{v}_i^L) - \frac{1}{4} \left( S_1(\tilde{v}_i^U) + S_1(\tilde{v}_i^L) + S_2(\tilde{v}_i^U) + S_2(\tilde{v}_i^L) + S_3(\tilde{v}_i^U) + S_3(\tilde{v}_i^L) + S_4(\tilde{v}_i^U) + S_4(\tilde{v}_i^L) \right)$$

| 步骤 1 | 步骤 2 | 步骤 3 | 步骤 4 | 步骤 5 | 步骤 6 & 7 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| • 在区间二型模糊集下构建聚合决策矩阵 | • 获取 Fine-Kinney 风险参数的权重矩阵 | • 计算加权决策矩阵 | • 排序计算 | • 获取正理想解和负理想解 | • 计算贴近系数 & 按降序排列危害 |

**图 3.2** 该方法的分步流程

$+ H_1\left(\bar{v}_i^U\right) + H_1\left(\bar{v}_i^L\right) + H_2\left(\bar{v}_i^U\right) + H_2\left(\bar{v}_i^L\right)$

以上符号的含义和公式可在 [5, 6] 中找到。

**步骤 6：** 然后，根据公式 (3.8) 计算贴近系数 $CC(x_j)$。

$$CC(x_j) = \frac{d^-(x_j)}{d^*(x_j) + d^-(x_j)} \quad (3.8)$$

**步骤 7：** 最后，将备选方案按降序排列。$CC(x_j)$ 的值越大，备选方案越好。

所提方法的主要步骤见图 **3.2**。

### 3.3 案例研究

为了证明所提方法的适用性，对一家枪支工厂镀铬单元的职业风险评估进行了实际案例研究。作为该方法的主要方法，使用了区间二型模糊 TOPSIS 方法来对危害及其相关风险进行排序。下面提供了该方法应用于该问题的分步过程。

#### 3.3.1 应用结果

在此应用中，使用了 Fine–Kinney 的三个参数，即概率 ($P$)、暴露 ($E$) 和后果 ($C$) 来评估危害。此外，表 **3.1** 提供了观察到的枪支工厂镀铬单元中与表面处理活动相关的风险清单。这些参数的权重假定为 $w_P = 0.289$, $w_E = 0.293$, $w_C = 0.418$。这些值由 Gul 等人 [17] 获得。在通过区间二型模糊 TOPSIS 进行优先级排序的过程中，语言



### 3.3 案例研究

使用了表3.2中给出的术语。该标度来源于Celik等人[5]。在使用表中的术语时，获得了表3.3中给出的评估结果，以构建模糊聚合决策矩阵。

**表3.2** 用于评估危害的标度*

| 语言术语 | 区间二型模糊数 |
|---|---|
| 差 (P) | ((0, 1, 1, 3; 1, 1), (0.5, 1, 1, 2; 0.9, 0.9)) |
| 中等偏差 (MP) | ((1, 3, 3, 5; 1, 1), (2, 3, 3, 4; 0.9, 0.9)) |
| 中等 (M) | ((3, 5, 5, 7; 1, 1), (4, 5, 5, 6; 0.9, 0.9)) |
| 中等偏好 (MG) | ((5, 7, 7, 9; 1, 1), (6, 7, 7, 8; 0.9, 0.9)) |
| 好 (G) | ((7, 9, 9, 10; 1, 1), (8, 9, 9, 9.5; 0.9, 0.9)) |
| 非常好 (VG) | ((9, 10, 10, 10; 1, 1), (9.5, 10, 10, 10; 0.9, 0.9)) |

**表3.3** 来自职业健康安全专家共识的语言初始决策矩阵

| 危害ID | 概率 | 暴露 | 后果 |
|---|---|---|---|
| 危害-1 | MG | G | M |
| 危害-2 | MG | G | M |
| 危害-3 | G | G | M |
| 危害-4 | MG | G | M |
| 危害-5 | G | VG | MG |
| 危害-6 | MG | VG | M |
| 危害-7 | MG | MG | M |
| 危害-8 | MG | VG | M |
| 危害-9 | MG | G | MG |
| 危害-10 | M | MP | G |
| 危害-11 | M | G | M |
| 危害-12 | M | VG | MG |
| 危害-13 | M | MP | MP |
| 危害-14 | MG | G | M |
| 危害-15 | MG | VG | MG |
| 危害-16 | M | MP | M |
| 危害-17 | M | MP | MP |
| 危害-18 | MG | MG | MG |
| 危害-19 | MG | MP | MG |
| 危害-20 | M | G | G |
| 危害-21 | MG | G | MG |
| 危害-22 | M | MG | MG |
| 危害-23 | MG | G | MG |

按照第3.2节所示的步骤，我们获得了区间二型模糊TOPSIS模型的最终值。利用该模型，计算了 $d^*(x_j)$、$d^-(x_j)$ 和 $CC(x_j)$ 值，并根据 $CC(x_j)$ 值的降序对危害进行排序（表3.4）。研究结果表明，最重要的三个风险是通风不足（危害-5）、噪音（危害-15）和能源切断与供应（电力、气动、液压）（危害-20）。

*转载自文献[5]，版权2014，经Elsevier许可

**表3.4** 所提方法得到的最终风险评分和排名

| 危害 | d*(xj) | d-(xj) | CC(xj) | 排名 | 危害 | d*(xj) | d-(xj) | CC(xj) | 排名 |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 危害-1 | 1.119 | 1.457 | 0.566 | 10 | 危害-13 | 4.200 | 0.000 | 0.000 | 16 |
| 危害-2 | 1.119 | 1.457 | 0.566 | 10 | 危害-14 | 1.119 | 1.457 | 0.566 | 10 |
| 危害-3 | 1.007 | 1.801 | 0.641 | 7 | 危害-15 | 0.345 | 2.654 | 0.885 | 2 |
| 危害-4 | 1.119 | 1.457 | 0.566 | 10 | 危害-16 | 2.961 | 0.252 | 0.078 | 15 |
| 危害-5 | 0.233 | 2.997 | 0.928 | 1 | 危害-17 | 4.200 | 0.000 | 0.000 | 16 |
| 危害-6 | 1.081 | 1.899 | 0.637 | 8 | 危害-18 | 0.629 | 1.621 | 0.721 | 6 |
| 危害-7 | 1.365 | 0.866 | 0.388 | 13 | 危害-19 | 1.872 | 1.127 | 0.376 | 14 |
| 危害-8 | 1.081 | 1.899 | 0.637 | 8 | 危害-20 | 0.501 | 3.295 | 0.868 | 3 |
| 危害-9 | 0.383 | 2.212 | 0.853 | 4 | 危害-21 | 0.383 | 2.212 | 0.853 | 4 |
| 危害-10 | 1.991 | 2.209 | 0.526 | 11 | 危害-22 | 0.981 | 1.501 | 0.605 | 9 |
| 危害-11 | 1.471 | 1.337 | 0.476 | 12 | 危害-23 | 0.383 | 2.212 | 0.853 | 4 |
| 危害-12 | 0.697 | 2.534 | 0.784 | 5 | | | | | |

#### 3.3.2 结果验证研究

在本小节中，提供了一些对所得排序结果的验证测试。作为第一个验证研究，我们在已有方法（Fine-Kinney方法下的区间二型模糊TOPSIS）和经典Fine-Kinney方法之间进行了比较研究。然后我们观察危害排名的变化。结果显示在图3.3中。

从图3.3可以看出，通过两种方法，危害-5都被评为最关键的危害，其次是危害-15。同样可以看出，根据这两种方法，最不重要的三个危害（危害-13、危害-16和危害-17）是相同的。当我们比较两种方法获得的结果时，观察到它们之间的排名变化非常小。两种方法之间的Spearman等级相关系数为0.943。这意味着两种方法的排序之间存在高度相关性。因此，可以认为所提出的方法适用于Fine–Kinney领域内的职业风险评估。

作为第二个验证研究，我们进行了敏感性分析，并分析了危害排名随参数权重变化的变动情况。因此，我们应用了不同的Fine–Kinney参数权重向量。总共创建了四个组合。为敏感性分析设计的Fine–Kinney参数权重向量见表3.5。敏感性分析对应的排序顺序见表3.6。

**表3.5** 为敏感性分析设计的权重向量

| 权重向量 | 参数 | 权重值 |
|:---|:---|:---|
| 权重向量-1 ($W_1$) | 概率 | 0.289 |
| | 暴露 | 0.293 |
| | 后果 | 0.418 |
| 权重向量-2 ($W_2$) | 概率 | 0.250 |
| | 暴露 | 0.200 |
| | 后果 | 0.550 |
| 权重向量-3 ($W_3$) | 概率 | 0.333 |
| | 暴露 | 0.333 |
| | 后果 | 0.333 |
| 权重向量-4 ($W_4$) | 概率 | 0.400 |
| | 暴露 | 0.400 |
| | 后果 | 0.200 |

从表3.6可以看出，当权重向量变化时，危害的排序顺序也存在变化。因此，我们的方法对Fine–Kinney风险参数的权重是敏感的。危害-5大多被评为最关键的危害。它根据第二个权重向量 ($W_2$) 排名第二。对于所有组合，危害-13、危害-16和危害-17的排名没有变化。与文献中类似的研究结果相比，可以说我们所提方法获得的排序结果是可信且适用的。

| ID | 危害识别 | 可能影响（风险） |
|---|---|---|
| 危害-1 | 工作区域布局（绊倒、跌倒） | 受伤 |
| 危害-2 | 工作区域不足（撞击、绊倒、挤压） | 受伤 |
| 危害-3 | 地面湿滑（跌倒、滑倒、绊倒） | 受伤 |
| 危害-4 | 人工搬运、举升、放置、装载、推送 | 关节、腰部疾病 |
| 危害-5 | 通风不足 | 不适、压力、窒息、中毒、死亡 |
| 危害-6 | 持续站立和久坐 | 关节疾病、静脉曲张、压力 |
| 危害-7 | 使用手动工具：（锤子、螺丝刀、剪刀、研磨机等） | 凹痕、割伤、受伤 |
| 危害-8 | 重复性动作 | 受伤、关节疾病、压力 |
| 危害-9 | 机器及其部件的旋转-移动部件（撞击、挤压、压碎） | 受伤、死亡 |
| 危害-10 | 电力 | 燃烧、受伤、死亡 |
| 危害-11 | 坠落/飞溅物体 | 受伤 |
| 危害-12 | 火灾 | 烧伤、窒息、死亡 |
| 危害-13 | 不适宜的气候条件（风、阵风、冰雹、寒冷、炎热、冰、风暴等） | 职业病、受伤 |
| 危害-14 | 冷/热空间和表面、热水 | 燃烧、粘连、疾病、热应激、死亡 |
| 危害-15 | 噪音 | 听力损失、压力/噪音污染 |
| 危害-16 | 粉尘 | 呼吸道、肺部疾病 |
| 危害-17 | 垃圾 | 微生物疾病、啮齿动物和害虫等。 |
| 危害-18 | 使用起重设备（压碎、挤压、撞击） | 受伤、死亡 |
| 危害-19 | 亮度、照明过度、照明不足 | 眼部疾病、压力 |
| 危害-20 | 能源切断、能源供应（电力、气动、液压） | 燃烧、电击、死亡 |
| 危害-21 | 接触化学液体+气体（酒精、焊接、钎焊、气体等） | 癌症、烧伤、眼部疾病、刺激 |
| 危害-22 | 紧急情况（火灾、地震、洪水等） | 受伤、死亡 |
| 危害-23 | 专业资格/经验 | 受伤、死亡 |



### 3.4 所提方法的Python实现

```python
## 第3章
### 导入所需库
import numpy as np

### 设置初始变量
n_criteria = 3
n_hazard = 23
n_fuzzy_scores = 6  # 语言值数量
n_fuzzy_values = 12
fn_score = 10  # 模糊归一化分数
criteria_weight = [0.4, 0.4, 0.2]  # P, E, C
fuzzy_scores = [
    ["P", 0, 1, 1, 3, 1, 1, 0.5, 1, 1, 2, 0.9, 0.9],  # 差 (P)
    ["MP", 1, 3, 3, 5, 1, 1, 2, 3, 3, 4, 0.9, 0.9],  # 中等偏差 (MP)
    ["M", 3, 5, 5, 7, 1, 1, 4, 5, 5, 6, 0.9, 0.9],  # 中等 (M)
    ["MG", 5, 7, 7, 9, 1, 1, 6, 7, 7, 8, 0.9, 0.9],  # 中等偏优 (MG)
    ["G", 7, 9, 9, 10, 1, 1, 8, 9, 9, 9.5, 0.9, 0.9],  # 优 (G)
    ["VG", 9, 10, 10, 10, 1, 1, 9.5, 10, 10, 10, 0.9, 0.9]  # 极优 (VG)
]
### ehe: 第一位专家的危害评估
ehe = [
    # 危害ID，概率，暴露，后果
    ["危害-1", "MG", "G", "M"],
    ["危害-2", "MG", "G", "M"],
    ["危害-3", "G", "G", "M"],
    ["危害-4", "MG", "G", "M"],
    ["危害-5", "G", "VG", "MG"],
    ["危害-6", "MG", "VG", "M"],
    ["危害-7", "MG", "MG", "M"],
    ["危害-8", "MG", "VG", "M"],
    ["危害-9", "MG", "G", "MG"],
    ["危害-10", "M", "MP", "G"],
    ["危害-11", "M", "G", "M"],
    ["危害-12", "M", "VG", "MG"],
    ["危害-13", "M", "MP", "MP"],
    ["危害-14", "MG", "G", "M"],
    ["危害-15", "MG", "VG", "MG"],
    ["危害-16", "M", "MP", "M"],
    ["危害-17", "M", "MP", "MP"],
    ["危害-18", "MG", "MG", "MG"],
    ["危害-19", "MG", "MP", "MG"],
    ["危害-20", "M", "G", "G"],
    ["危害-21", "MG", "G", "MG"],
    ["危害-22", "M", "MG", "MG"],
    ["危害-23", "MG", "G", "MG"]
]

def rank(vector, da):  # da -1：降序，1：升序
    order = np.zeros([len(vector), 1])
    unique_val = da * np.sort(da * np.unique(vector))
    for ix in range(0, len(unique_val)):
        order[np.argwhere(vector == unique_val[ix])] = ix + 1
    return order

def print_result(order, vector):
    print('危害ID, 排名, 值')
    for ix in range(0, len(order)):
        print(ehe[ix][0], ', ', int(order[ix]), ', ', vector[ix])

### nfs: 归一化模糊分数
for i in range(0, n_fuzzy_scores):
    fuzzy_scores[i][1:5] = np.asarray(fuzzy_scores[i][1:5]) / fn_score
    fuzzy_scores[i][7:11] = np.asarray(fuzzy_scores[i][7:11]) / fn_score

### 计算加权决策矩阵 (wdm)
wdm = np.zeros([n_hazard, n_criteria, n_fuzzy_values])
for hz_ix in range(0, n_hazard):
    for cr_ix in range(0, n_criteria):
        for fs_ix in range(0, n_fuzzy_scores):
            if ehe[hz_ix][cr_ix + 1] == fuzzy_scores[fs_ix][0]:
                for fv_ix in range(0, n_fuzzy_values):
                    if fv_ix == 4 or fv_ix == 5 or fv_ix == 10 or fv_ix == 11:
                        temp_val = 1
                    else:
                        temp_val = criteria_weight[cr_ix]
                    wdm[hz_ix][cr_ix][fv_ix] = fuzzy_scores[fs_ix][fv_ix + 1] * temp_val

### 生成用于计算的临时矩阵 (tm)
tm = np.zeros([n_hazard, n_criteria])
for ix_hz in range(0, n_hazard):
    for ix_cr in range(0, n_criteria):
        for ix in [0, 6]:
            tm[ix_hz][ix_cr] += \
                np.mean(wdm[ix_hz][ix_cr][ix + 0:ix + 2]) \
                + np.mean(wdm[ix_hz][ix_cr][ix + 1:ix + 3]) \
                + np.mean(wdm[ix_hz][ix_cr][ix + 2:ix + 4]) \
                - np.mean(
                    [np.std(wdm[ix_hz][ix_cr][ix + 0:ix + 2]),
                     np.std(wdm[ix_hz][ix_cr][ix + 1:ix + 3]),
                     np.std(wdm[ix_hz][ix_cr][ix + 2:ix + 4]),
                     np.std(wdm[ix_hz][ix_cr][ix + 0:ix + 4])]
                ) + sum(wdm[ix_hz][ix_cr][ix + 4:ix + 6])

max_val, min_val = np.max(tm, axis=0), np.min(tm, axis=0)
max_rank = np.empty([n_hazard, n_criteria])
min_rank = np.empty([n_hazard, n_criteria])
max_rank = np.square(tm - max_val)
min_rank = np.square(tm - min_val)
D_plus = np.sum(max_rank, axis=1)
D_minus = np.sum(min_rank, axis=1)
CC = D_minus / (D_plus + D_minus)
hazard_rank = rank(CC, 1)
print_result(hazard_rank, CC)
```

```
危害ID, 排名, 值
危害-1 , 10 , 0.565669345018739
危害-2 , 10 , 0.565669345018739
危害-3 , 7 , 0.6412477330842311
危害-4 , 10 , 0.565669345018739
危害-5 , 1 , 0.927741429902587
危害-6 , 8 , 0.6372032432920185
危害-7 , 13 , 0.388243395883186
危害-8 , 8 , 0.6372032432920185
危害-9 , 4 , 0.8525216733027218
危害-10 , 11 , 0.5259885561288329
危害-11 , 12 , 0.4761650095188426
危害-12 , 5 , 0.7842590254541644
危害-13 , 16 , 0.0
危害-14 , 10 , 0.565669345018739
危害-15 , 2 , 0.8849496626772264
危害-16 , 15 , 0.07832302866307285
危害-17 , 16 , 0.0
危害-18 , 6 , 0.7205268214954427
危害-19 , 14 , 0.37566647762494376
危害-20 , 3 , 0.8679654620144249
危害-21 , 4 , 0.8525216733027218
危害-22 , 9 , 0.604791136322043
危害-23 , 4 , 0.8525216733027218
```

**表 3.6** 参数权重变化时排名顺序的变化

| 危害 | 危害的排名顺序 | | | |
|---|---|---|---|---|
| | **$W_1$** | **$W_2$** | **$W_3$** | **$W_4$** |
| 危害-1 | 10 | 12 | 9 | 6 |
| 危害-2 | 10 | 12 | 9 | 6 |
| 危害-3 | 7 | 10 | 6 | 3 |
| 危害-4 | 10 | 12 | 9 | 6 |
| 危害-5 | 1 | 2 | 1 | 1 |
| 危害-6 | 8 | 11 | 7 | 5 |
| 危害-7 | 13 | 14 | 12 | 10 |
| 危害-8 | 8 | 11 | 7 | 5 |
| 危害-9 | 4 | 4 | 3 | 4 |
| 危害-10 | 11 | 5 | 13 | 13 |
| 危害-11 | 12 | 13 | 10 | 9 |
| 危害-12 | 5 | 7 | 5 | 7 |
| 危害-13 | 16 | 16 | 16 | 15 |
| 危害-14 | 10 | 12 | 9 | 6 |
| 危害-15 | 2 | 3 | 2 | 2 |
| 危害-16 | 15 | 15 | 15 | 14 |
| 危害-17 | 16 | 16 | 16 | 15 |
| 危害-18 | 6 | 6 | 8 | 9 |
| 危害-19 | 14 | 9 | 14 | 12 |
| 危害-20 | 3 | 1 | 4 | 8 |
| 危害-21 | 4 | 4 | 3 | 4 |
| 危害-22 | 9 | 8 | 11 | 11 |
| 危害-23 | 4 | 4 | 3 | 4 |

### 参考文献

1.  Hwang, C. L., & Yoon, K. (1981). *Multiple attribute decision making: Methods and applications, a state of the art survey*. Springer, New York.
2.  Mendel, J. M., John, R. I., & Liu, F. (2006). Interval type-2 fuzzy logic systems made simple. *IEEE Transactions on Fuzzy Systems, 14*(6), 808–821.
3.  Lee, L. W., & Chen, S. M. (2008). Fuzzy multiple attributes group decision-making based on the extension of TOPSIS method and interval type-2 fuzzy sets. In *International Conference on Machine Learning and Cybernetics, 2008 (Vol. 6, pp. 3260–3265)*. IEEE.
4.  Chen, S. M., & Lee, L. W. (2010). Fuzzy multiple attributes group decision-making based on the interval type-2 TOPSIS method. *Expert Systems with Applications, 37*(4), 2790–2798.
5.  Celik, E., Aydin, N., & Gumus, A. T. (2014). A multiattribute customer satisfaction evaluation approach for rail transit network: A real case for Istanbul, Turkey. *Transport Policy, 36*, 283–293.
6.  Celik, E., Bilisik, O. N., Erdogan, M., Gumus, A. T., & Baracli, H. (2013). An integrated novel interval type-2 fuzzy MCDM method to improve customer satisfaction in public transportation for Istanbul. *Transportation Research Part E: Logistics and Transportation Review, 58*, 28–51.
7.  Celik, E., Gul, M., Aydin, N., Gumus, A. T., & Guneri, A. F. (2015). A comprehensive review of multi criteria decision making approaches based on interval type-2 fuzzy sets. *Knowledge-Based Systems, 85*, 329–341.
8.  Celik, E., Gumus, A. T., & Erdogan, M. (2017). A new extension of the ELECTRE method based upon interval type-2 fuzzy sets for green logistic service providers evaluation. *Journal of Testing and Evaluation, 44*(5), 1813–1827.
9.  Soner, O., Celik, E., & Akyuz, E. (2017). Application of AHP and VIKOR methods under interval type 2 fuzzy environment in maritime transportation. *Ocean Engineering, 129*, 107–116.
10. Demirel, H., Akyuz, E., Celik, E., & Alarcin, F. (2019). An interval type-2 fuzzy QUALIFLEX approach to measure performance effectiveness of ballast water treatment (BWT) system on-board ship. *Ships and Offshore Structures, 14*(7), 675–683.
11. Celik, E., & Gumus, A. T. (2016). An outranking approach based on interval type-2 fuzzy sets to evaluate preparedness and response ability of non-governmental humanitarian relief organizations. *Computers & Industrial Engineering, 101*, 21–34.
12. Celik, E., & Gumus, A. T. (2018). An assessment approach for non-governmental organizations in humanitarian relief logistics and an application in Turkey. *Technological and Economic Development of Economy, 24*(1), 1–26.
13. Kahraman, C., Öztayşi, B., Sarı, İ. U., & Turanoğlu, E. (2014). Fuzzy analytic hierarchy process with interval type-2 fuzzy sets. *Knowledge-Based Systems, 59*, 48–57.
14. Celik, E. (2017). A cause and effect relationship model for location of temporary shelters in disaster operations management. *International Journal of Disaster Risk Reduction, 22*, 257–268.
15. Yoon, K. P., & Hwang, C. L. (1995). *Multiple attribute decision making: An introduction* (Vol. 104). Thousand Oaks, CA, USA, Sage Publications.
16. Oz, N. E., Mete, S., Serin, F., & Gul, M. (2019). Risk assessment for clearing and grading process of a natural gas pipeline project: An extended TOPSIS model with Pythagorean fuzzy sets for prioritizing hazards. *Human and Ecological Risk Assessment: An International Journal, 25*(6), 1615–1632.
17. Gul, M., Guven, B., & Guneri, A. F. (2018). A new Fine-Kinney-based risk assessment framework using FAHP-FVIKOR incorporation. *Journal of Loss Prevention in the Process Industries, 53*, 3–16.



## 第4章

### 基于区间值毕达哥拉斯模糊VIKOR的Fine–Kinney职业风险评估

**摘要** 本章旨在将Fine–Kinney职业风险评估概念与区间值毕达哥拉斯模糊集VIKOR多属性决策方法相结合。经典模糊集理论已通过提出多种扩展版本得到改进，其中之一便是毕达哥拉斯模糊集。该集合最初由Yager（IEEE Transactions on Fuzzy Systems 22:958–965, [1]）提出。本章采用这种模糊集与VIKOR方法结合，因为它比其他模糊扩展能更好地反映职业风险评估和决策中的不确定性。为验证所提方法的适用性，我们以某枪械厂镀铬车间表面处理区的活动为案例进行了研究。此外，还进行了额外分析以检验该方法的稳健性和有效性。最后，我们提供了实现该方法的Python代码，供学者和实践者在后续研究中使用。

#### 4.1 毕达哥拉斯模糊集与VIKOR

在本节中，我们将首先介绍毕达哥拉斯模糊集，特别是区间值毕达哥拉斯模糊集的一些预备知识，然后再详细阐述所提方法。随后，将详细说明区间值毕达哥拉斯模糊VIKOR（IVPFVIKOR）算法。

##### 4.1.1 毕达哥拉斯模糊集概述

毕达哥拉斯模糊集最初由Yager [1]提出，并已被众多学者应用于处理不确定性（如直觉模糊集）的各种领域。这两种集合都包含隶属度、非隶属度和犹豫度。另一方面，直觉模糊集无法满足隶属度和非隶属度之和大于1的情况。

46

**图4.1** 基于空间的毕达哥拉斯与直觉模糊数比较。引自参考文献[17]，经Springer Science + Business Media友好许可使用

![](img/0bf375213233b9d6406aa7c2e8bb4cdf_58_0.png)

为克服此缺点，毕达哥拉斯模糊集被开发出来 [1]。这种类型的模糊集被认为更灵活、更强大，可用于解决不确定性问题 [2–16]。

在毕达哥拉斯模糊集中，隶属度与非隶属度之和可以超过1，但它们的平方和不能超过1 [2–6, 15–17]。这种情况在定义(1)和图4.1中给出。

**定义 1** 设 $X$ 为论域中的一个集合。毕达哥拉斯模糊集 $P$ 具有以下形式 [16]：

$$P = \{< x, P(\mu_P(x), v_P(x)) > | x \in X \}$$
(4.1)

其中 $\mu_P(x) : X \mapsto [0, 1]$ 描述元素 $x \in X$ 对 $P$ 的隶属度，$v_P(x) : X \mapsto [0, 1]$ 描述其非隶属度，且对每个 $x \in X$，满足：

$$0 \le \mu_P(x)^2 + v_P(x)^2 \le 1$$
(4.2)

对于任意毕达哥拉斯模糊集 $P$ 和 $x \in X$，$\pi_P(x) = \sqrt{1 - \mu_P^2(x) - v_P^2(x)}$ 称为 $x$ 对 $P$ 的不确定度。

**定义 2** 设 $P_1 = P(\mu_{P_1}, v_{P_1})$ 和 $P_2 = P(\mu_{P_2}, v_{P_2})$ 为两个毕达哥拉斯模糊数，且 $\lambda > 0$，则这两个毕达哥拉斯模糊数的运算定义如下 [15, 16, 18, 19]：

$$P_1 \oplus P_2 = P\left( \sqrt{\mu_{P_1}^2 + \mu_{P_2}^2 - \mu_{P_1}^2 \mu_{P_2}^2}, v_{P_1} v_{P_2} \right)$$
(4.3)

$$P_1 \otimes P_2 = P\left( \mu_{P_1} \mu_{P_2}, \sqrt{v_{P_1}^2 + v_{P_2}^2 - v_{P_1}^2 v_{P_2}^2} \right)$$
(4.4)

4.1 毕达哥拉斯模糊集与VIKOR

47

$$\lambda P_1 = P\left(\sqrt{1-(1-\mu_{P_1}^2)^\lambda}, (v_{P_1})^\lambda\right), \lambda > 0$$

$$P_1^\lambda = P\left((\mu_{P_1})^\lambda, \sqrt{1-(1-v_{P_1}^2)^\lambda}\right), \lambda > 0$$

**定义 3** 设 $P_1 = P(\mu_{P_1}, v_{P_1})$ 和 $P_2 = P(\mu_{P_2}, v_{P_2})$ 为两个毕达哥拉斯模糊数，毕达哥拉斯模糊数上的自然拟序关系定义如下 [16]：

$$P_1 \geq P_2 \text{ 当且仅当 } \mu_{P_1} \geq \mu_{P_2} \text{ 且 } v_{P_1} \leq v_{P_2}$$

Zhang和Xu [16] 提出了一个评分函数，用于比较两个毕达哥拉斯模糊数的大小，如下所示：

$$s(P_1) = (\mu_{P_1})^2 - (v_{P_1})^2$$

**定义 4** 对于上述根据所提评分函数给出的毕达哥拉斯模糊数，定义以下法则来比较两个毕达哥拉斯模糊数 [16]：

- (1) 若 $s(P_1) < s(P_2)$，则 $P_1 < P_2$
- (2) 若 $s(P_1) > s(P_2)$，则 $P_1 > P_2$
- (3) 若 $s(P_1) = s(P_2)$，则 $P_1 \sim P_2$

##### 4.1.2 VIKOR方法

“VIKOR”一词最初为塞尔维亚语（VIseKriterijumska Optimizacija I Kompromisno Resenje），意为多准则优化和折衷解。它最初由Opricovic [20]提出。该方法需要一个准则权重矩阵和一个决策矩阵，该矩阵涵盖备选方案、准则及其各自的性能度量（备选方案相对于准则的值）。VIKOR的程序步骤规定如下 [21]：

1.  确定问题并构建收益（决策）矩阵，
2.  定义所有准则函数的最佳值和最差值，
3.  计算VIKOR特有的 $S$ 和 $R$ 值，
4.  根据步骤2计算的 $S$ 和 $R$ 值计算 $Q$ 值，
5.  按 $S$、$R$ 和 $Q$ 值的降序对备选方案排序，以及
6.  在满足两个条件（可接受的稳定性和可接受的优势）的前提下，提出一个折衷解。

### 4.2 基于IVPFVIKOR的改进Fine–Kinney方法

本章中，问题包含 $t$ 个职业健康安全（OHS）专家 $E_m(m=1 \text{ to } t)$、$f$ 个危害 $H_a(a=1 \text{ to } f)$ 和 $s$ 个Fine–Kinney风险参数 $RP_z(z=1 \text{ to } s)$。每个OHS专家 $E_m$ 都有一个权重值（$w_m > 0$ 且 $\sum w_m = 1$）。基于这些初始符号和索引，IVPFVIKOR的应用阶段如下：

步骤1：在第一阶段，构建基于OHS专家主观判断的毕达哥拉斯模糊决策矩阵。在OHS专家评估危害时，使用了Yazdi [22] 的七点毕达哥拉斯模糊语言标度。每位OHS专家的判断被综合成群体共识，以建立毕达哥拉斯模糊数决策矩阵。

设 $\widetilde{r}_{az}^k = \left( \mu_{az}^k, \nu_{az}^k \right)$ 为 $E_m$ 对危害 $H_a$ 关于风险参数 $RP_z$ 的评估所提供的毕达哥拉斯模糊值。

之后，根据每个风险参数，使用Yazdi [22] 的毕达哥拉斯模糊加权平均（PFWA）算子计算毕达哥拉斯模糊危害评级（$\widetilde{r}_{az}^k$）。

$$\widetilde{r}_{az} = \text{PFWA}\left( \widetilde{r}_{az}^1, \widetilde{r}_{az}^2, \dots, \widetilde{r}_{az}^t \right) = \bigoplus_{m=1}^t \lambda_m \widetilde{r}_{az}^m$$
$$= \left( \sqrt{1 - \prod_{m=1}^t \left( 1 - (\mu_{az}^m)^2 \right)^{w_m}}, \prod_{m=1}^t (\nu_{az}^m)^{w_m} \right) \quad a = 1, 2, \dots, f, \quad z = 1, 2, \dots, s$$
**(4.8)**

然后，将问题整理成如公式(9)所示的矩阵形式：

$$\widetilde{R} = \begin{bmatrix} \widetilde{r}_{11} & \dots & \widetilde{r}_{1s} \\ \vdots & \ddots & \vdots \\ \widetilde{r}_{f1} & \dots & \widetilde{r}_{fs} \end{bmatrix}$$
**(4.9)**

其中 $\widetilde{r}_{az} = (\mu_{az}, \nu_{az})$ 是聚合的毕达哥拉斯模糊决策矩阵 $\widetilde{R}$ 中的一个元素。

步骤2：在第二阶段，确定毕达哥拉斯模糊正理想解（PFPIS） $\widetilde{p}_z^* = (\mu_z^*, \nu_z^*)$ 和毕达哥拉斯模糊负理想解（PFNIS） $\widetilde{p}_z^- = (\mu_z^-, \nu_z^-)$，分别如下：

$$\widetilde{p}_z^* = \begin{cases} \max\limits_a \widetilde{r}_{az} \text{ 对于效益型准则} \\ \min\limits_a \widetilde{r}_{az} \text{ 对于成本型准则} \end{cases} \quad z = 1, 2, \dots, s$$
$$\widetilde{p}_z^- = \begin{cases} \min\limits_a \widetilde{r}_{az} \text{ 对于效益型准则} \\ \max\limits_a \widetilde{r}_{az} \text{ 对于成本型准则} \end{cases} \quad z = 1, 2, \dots, s$$
**(4.11)**



### 4.2 基于IVPFVIKOR的Fine-Kinney改进方法

步骤 3：在第三阶段，$S_a$ 和 $R_a$ 这两个VIKOR特有的分数，借助Yazdi [22] 提出的广义毕达哥拉斯模糊有序加权标准化距离算子（GPFOWSD）进行公式化计算如下：

$S_a = \text{GPFOWSD}(\tilde{p}_1^*, \tilde{p}_1^-, \tilde{r}_{a1}, \dots, \tilde{p}_1^*, \tilde{p}_1^-, \tilde{r}_{as}) = \left( \sum_{m=1}^s w_m \bar{d}_m^\lambda \right)^{1/\lambda}, a = 1, 2, \dots, f$ (4.12)

$R_a = \left( \max_m (w_m \bar{d}_m^\lambda) \right)^{1/\lambda}, a = 1, 2, \dots, f$ (4.13)

其中 $w_m$ 是Fine-Kinney风险参数的有序权重。

步骤 4：在第四阶段，按照如下方式计算指标 "$Q_a$"：

$Q_a = v \frac{S_a - S^*}{S^- - S^*} + (1 - v) \frac{R_a - R^*}{R^- - R^*} \quad a = 1, 2, \dots, f$ (4.14)

其中 $S^* = \min_a S_a$，$S^- = \max_a S_a$，$R^* = \min_a R_a$，$R^- = \max_a R_a$。
$v$ 是最大群效用权重，而 $(1-v)$ 是个体遗憾权重。通常，$v$ 设为0.5。

步骤 5：在第五阶段，根据 $S_a$、$R_a$ 和 $Q_a$ 的值递增顺序确定危害的等级。

步骤 6：最后一个阶段涉及VIKOR的折衷解条件。如果满足文献[20, 21]中的条件，则推荐按照指标 $Q_a$ 排序最佳的方案（$A^{(1)}$）。所提方法的主要步骤如图4.2所示。

![](img/0bf375213233b9d6406aa7c2e8bb4cdf_61_0.png)

### 4.3 案例研究

为了展示所提方法的适用性，在一家枪厂的电镀车间进行了一次案例研究。分析了与表面处理相关的危害和风险。三位专家参与了本研究中的职业危害风险评估。在风险评估中，为每位职业健康安全（OHS）专家分配了不同的权重。这些OHS专家被标记为E-1、E-2和E-3。根据文献[23, 24]的计算程序，考虑他们在工作现场的工作经验年限来分配专家权重。分配的权重分别为0.4、0.3和0.3。共有23种不同的危害影响着所观察枪支生产公司的安全风险。危害清单如表4.1所示。

#### 4.3.1 应用结果

在此应用中，与其它章节一样，风险评估中使用了Fine-Kinney方法的三个参数。这些参数的权重来自文献[25]，分别为 $w_P = 0.289$，$w_E = 0.293$，$w_C = 0.418$。在使用IVPFVIKOR进行优先排序的过程中，使用了文献[22]中给出的语言术语。在本章中，收集了OHS专家对23种危害中每一种的毕达哥拉斯语言术语评估。在此评估结束时，通过公式(8)获得了危害的语言评估和毕达哥拉斯模糊决策矩阵。结果如表4.2和4.3所示。

然后，运用公式(12–14)，得到如表4.4所示的 $Q$ 值。图4.3也显示了每个危害的 $S$、$R$ 和 $Q$ 值。危害根据 $Q$ 值进行排序。最小的 $Q$ 值对应最高和最严重的风险。具有最高 $Q$ 值的风险表示最不重要的风险。结果显示，最严重的风险来源于危害-5、危害-15和危害-23。

一般风险评估工作的最后一步是风险控制。为此目的，对于IVPFVIKOR特定 $Q$ 值较低的危害，建议采取一些控制措施。例如，以下是可用于控制危害-5（关于通风不足）、危害-15（噪音）和危害-23（专业能力和经验）的系统的一些措施：

- 对于*危害-5*：应通过委托专业公司进行通风测量来进行必要的改进。特别是在工作台上应安装系统化的吸风通风装置。将提供进入该区域的半面罩。
- 对于*危害-15*：应根据确定工作设备运行时噪音水平的环境测量结果，提供并使用适当的听力保护器。应就个人防护设备使用的益处和必要性对员工进行培训。
- 对于*危害-23*：应为员工提供职业培训并颁发证书。

## 表 4.1 观察的枪厂电镀车间中的危害

| 编码 | 危害识别 | 可能的影响 |
| :--- | :--- | :--- |
| 危害-1 | 工作现场布局导致的绊倒危险 | 伤口和瘀伤、受伤 |
| 危害-2 | 工作空间不足 | 受伤 |
| 危害-3 | 地板湿滑 | 受伤 |
| 危害-4 | 手工搬运、举起、放置、装载和用力 | 关节、腰部不适 |
| 危害-5 | 通风不足 | 不适、压力、中毒和死亡 |
| 危害-6 | 长时间站立、长时间坐着 | 关节疾病、静脉曲张和压力 |
| 危害-7 | 使用手动工具工作 | 割伤、受伤 |
| 危害-8 | 重复性动作 | 受伤、关节疾病和压力 |
| 危害-9 | 机器的旋转移动部件 | 受伤、死亡 |
| 危害-10 | 电力 | 燃烧、受伤和死亡 |
| 危害-11 | 坠落和飞射物体 | 受伤 |
| 危害-12 | 火灾 | 烧伤、淹溺和死亡 |
| 危害-13 | 不适宜的气候条件 | 疾病、受伤 |
| 危害-14 | 热/冷场所和表面 | 烧伤、粘连、疾病、热应激和死亡 |
| 危害-15 | 噪音 | 听力损失、压力/噪音污染 |
| 危害-16 | 粉尘 | 呼吸道、肺部疾病 |
| 危害-17 | 潮湿 | 微生物疾病、啮齿动物和害虫等 |
| 危害-18 | 使用起重工具工作 | 受伤、死亡 |
| 危害-19 | 亮度、过度照明和照明不足 | 眼部状况、压力 |
| 危害-20 | 能源切断（电力、气动、液压） | 烧伤、变形和死亡 |
| 危害-21 | 接触化学液体和气体 | 癌症、烧伤、眼部状况和刺激 |
| 危害-22 | 紧急事件 | 受伤、死亡 |
| 危害-23 | 专业能力和经验 | 受伤、死亡 |

#### 4.3.2 结果验证研究

在本小节中，对获得的排序结果进行了三项验证测试。第一项验证研究涉及将现有方法（基于Fine-Kinney方法的IVPFVIKOR）的结果与经典的Fine-Kinney方法进行比较。然后我们观察危害排序的变化。结果如图4.4所示。

## 表 4.2 OHS专家对危害的语言评估

| 危害 | 概率 (E-1) | | 概率 (E-2) | | 概率 (E-3) | | 暴露 (E-1) | | 暴露 (E-2) | | 暴露 (E-3) | | 后果 (E-1) | | 后果 (E-2) | | 后果 (E-3) | |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| | **u** | **v** | **u** | **v** | **u** | **v** | **u** | **v** | **u** | **v** | **u** | **v** | **u** | **v** | **u** | **v** | **u** | **v** |
| 危害-1 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.75 | 0.25 | 0.85 | 0.15 | 0.75 | 0.25 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 |
| 危害-2 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.75 | 0.25 | 0.75 | 0.25 | 0.75 | 0.25 | 0.35 | 0.65 | 0.25 | 0.75 | 0.35 | 0.65 |
| 危害-3 | 0.75 | 0.25 | 0.75 | 0.25 | 0.65 | 0.35 | 0.75 | 0.25 | 0.75 | 0.25 | 0.75 | 0.25 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 |
| 危害-4 | 0.65 | 0.35 | 0.65 | 0.35 | 0.75 | 0.25 | 0.75 | 0.25 | 0.75 | 0.25 | 0.85 | 0.15 | 0.35 | 0.65 | 0.35 | 0.65 | 0.25 | 0.75 |
| 危害-5 | 0.75 | 0.25 | 0.75 | 0.25 | 0.75 | 0.25 | 0.75 | 0.25 | 0.85 | 0.15 | 0.85 | 0.15 | 0.5 | 0.5 | 0.5 | 0.5 | 0.45 | 0.55 |
| 危害-6 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.85 | 0.15 | 0.85 | 0.15 | 0.85 | 0.15 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 |
| 危害-7 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 |
| 危害-8 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.85 | 0.15 | 0.85 | 0.15 | 0.85 | 0.15 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 |
| 危害-9 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.75 | 0.25 | 0.75 | 0.25 | 0.75 | 0.25 | 0.5 | 0.5 | 0.5 | 0.5 | 0.45 | 0.55 |
| 危害-10 | 0.5 | 0.5 | 0.65 | 0.35 | 0.5 | 0.5 | 0.25 | 0.75 | 0.35 | 0.65 | 0.35 | 0.65 | 0.65 | 0.35 | 0.65 | 0.35 | 0.35 | 0.65 |
| 危害-11 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.75 | 0.25 | 0.75 | 0.25 | 0.85 | 0.15 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 |
| 危害-12 | 0.5 | 0.5 | 0.5 | 0.5 | 0.35 | 0.65 | 0.85 | 0.15 | 0.75 | 0.25 | 0.35 | 0.65 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| 危害-13 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.15 | 0.85 | 0.15 | 0.85 | 0.15 | 0.85 |
| 危害-14 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.75 | 0.25 | 0.75 | 0.25 | 0.75 | 0.25 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 |
| 危害-15 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.85 | 0.15 | 0.85 | 0.15 | 0.75 | 0.25 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| 危害-16 | 0.5 | 0.5 | 0.5 | 0.5 | 0.35 | 0.65 | 0.35 | 0.65 | 0.25 | 0.75 | 0.65 | 0.35 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 |
| 危害-17 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.35 | 0.65 | 0.35 | 0.65 | 0.65 | 0.35 | 0.25 | 0.75 | 0.15 | 0.85 | 0.15 | 0.85 |
| 危害-18 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.35 | 0.65 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| 危害-19 | 0.65 | 0.35 | 0.65 | 0.35 | 0.65 | 0.35 | 0.35 | 0.65 | 0.35 | 0.65 | 0.65 | 0.35 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |



### 4.3 案例研究

## 表 4.2（续）

| 危险源 | 概率 (u) | 概率 (v) | 暴露 (u) | 暴露 (v) | 后果 (u) | 后果 (v) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 危险源-20 | (0.5, 0.45) | (0.5, 0.45) | (0.75, 0.25) | (0.75, 0.25) | (0.65, 0.35) | (0.65, 0.35) |
| 危险源-21 | (0.65, 0.35) | (0.65, 0.35) | (0.75, 0.25) | (0.75, 0.25) | (0.5, 0.45) | (0.5, 0.45) |
| 危险源-22 | (0.5, 0.45) | (0.5, 0.45) | (0.65, 0.35) | (0.65, 0.35) | (0.5, 0.45) | (0.5, 0.45) |
| 危险源-23 | (0.65, 0.35) | (0.75, 0.25) | (0.75, 0.25) | (0.75, 0.25) | (0.5, 0.45) | (0.5, 0.45) |

## 表 4.3 毕达哥拉斯模糊决策矩阵（聚合后）

| 危险源 | 概率 (u) | 概率 (v) | 暴露 (u) | 暴露 (v) | 后果 (u) | 后果 (v) |
|---|---|---|---|---|---|---|
| 危险源-1 | 0.650 | 0.350 | 0.786 | 0.214 | 0.350 | 0.650 |
| 危险源-2 | 0.650 | 0.350 | 0.750 | 0.250 | 0.316 | 0.679 |
| 危险源-3 | 0.750 | 0.250 | 0.750 | 0.250 | 0.350 | 0.650 |
| 危险源-4 | 0.650 | 0.350 | 0.786 | 0.214 | 0.316 | 0.679 |
| 危险源-5 | 0.750 | 0.250 | 0.817 | 0.184 | 0.500 | 0.450 |
| 危险源-6 | 0.650 | 0.350 | 0.850 | 0.150 | 0.350 | 0.650 |
| 危险源-7 | 0.650 | 0.350 | 0.650 | 0.350 | 0.350 | 0.650 |
| 危险源-8 | 0.650 | 0.350 | 0.850 | 0.150 | 0.350 | 0.650 |
| 危险源-9 | 0.650 | 0.350 | 0.750 | 0.250 | 0.500 | 0.450 |
| 危险源-10 | 0.554 | 0.417 | 0.315 | 0.688 | 0.650 | 0.350 |
| 危险源-11 | 0.500 | 0.450 | 0.786 | 0.214 | 0.350 | 0.650 |
| 危险源-12 | 0.462 | 0.502 | 0.850 | 0.150 | 0.500 | 0.450 |
| 危险源-13 | 0.500 | 0.450 | 0.350 | 0.650 | 0.150 | 0.850 |
| 危险源-14 | 0.650 | 0.350 | 0.750 | 0.250 | 0.350 | 0.650 |
| 危险源-15 | 0.650 | 0.350 | 0.826 | 0.175 | 0.500 | 0.450 |
| 危险源-16 | 0.462 | 0.502 | 0.324 | 0.679 | 0.350 | 0.650 |
| 危险源-17 | 0.500 | 0.450 | 0.324 | 0.679 | 0.184 | 0.808 |
| 危险源-18 | 0.650 | 0.350 | 0.650 | 0.350 | 0.500 | 0.450 |
| 危险源-19 | 0.650 | 0.350 | 0.350 | 0.650 | 0.500 | 0.450 |
| 危险源-20 | 0.500 | 0.450 | 0.750 | 0.250 | 0.650 | 0.350 |
| 危险源-21 | 0.650 | 0.350 | 0.750 | 0.250 | 0.500 | 0.450 |
| 危险源-22 | 0.500 | 0.450 | 0.650 | 0.350 | 0.500 | 0.450 |
| 危险源-23 | 0.685 | 0.316 | 0.750 | 0.250 | 0.500 | 0.450 |

从图4.4可以看出，通过这两种方法，*危险源-5* 均被排为最关键的危险源，其次是 *危险源-15*。同时也可以看到，最不重要的三个危险源（*危险源-13*、*危险源-16* 和 *危险源-17*）在两种方法下的排名部分相同。当我们比较两种方法得出的结果时，观察到它们之间的排名差异非常小。两种方法之间的斯皮尔曼等级相关系数为0.928。这意味着两种方法的排序之间存在高度相关性，因此可以认为所提出的方法适用于Fine-Kinney领域的职业风险评估。

作为第二个验证研究，我们分析了Fine-Kinney参数权重变化时危险源排名的差异。因此，我们应用了四种不同的权重向量。为敏感性分析设计的Fine-Kinney参数权重向量见表4.5。四种不同权重向量下的危险源排名如表4.6所示。

### 4.3 案例研究

#### 表 4.4 每个危险源的 *S*、*R* 和 *Q* 值及其排序

| 危险源 | *Q_a* 值 | 排名 |
| :--- | :---: | :---: |
| 危险源-1 | 0.289 | 8 |
| 危险源-2 | 0.366 | 13 |
| 危险源-3 | 0.234 | 6 |
| 危险源-4 | 0.349 | 12 |
| 危险源-5 | 0.000 | 1 |
| 危险源-6 | 0.259 | 7 |
| 危险源-7 | 0.346 | 10 |
| 危险源-8 | 0.259 | 7 |
| 危险源-9 | 0.102 | 4 |
| 危险源-10 | 0.517 | 18 |
| 危险源-11 | 0.461 | 15 |
| 危险源-12 | 0.445 | 14 |
| 危险源-13 | 1.000 | 21 |
| 危险源-14 | 0.305 | 9 |
| 危险源-15 | 0.067 | 2 |
| 危险源-16 | 0.685 | 19 |
| 危险源-17 | 0.895 | 20 |
| 危险源-18 | 0.180 | 5 |
| 危险源-19 | 0.506 | 17 |
| 危险源-20 | 0.349 | 11 |
| 危险源-21 | 0.102 | 4 |
| 危险源-22 | 0.463 | 16 |
| 危险源-23 | 0.078 | 3 |

从表4.6可以看出，当权重发生变化时，危险源的排名也存在差异。因此，我们提出的方法对Fine-Kinney风险参数的权重是敏感的。根据所有权重向量，*危险源-5* 大多被排为最关键的危险源。*危险源-16* 的排名在所有组合中都没有变化，它排在第19位。与文献中类似研究的结果相比，可以说我们提出的方法所获得的排名结果是可信且适用的。

我们还通过在线计算器计算了权重向量之间的斯皮尔曼等级相关系数（RHO）。所得结果见表4.7。结果显示，四种不同权重向量获得的排序之间存在高度相关性，因为所有值都接近1。因此，可以认为所提出的方法对权重值的变化是敏感的。考虑到文献中的类似尝试，这是一个预期的结果。

第三项验证研究（作为敏感性分析）通过改变 $v$（最大群体效用）的值（设为0.5）来进行。尝试了10种不同的场景（不包括 $v = 0.5$ 的实验）以观察其变异性。此敏感性分析的 $Q$ 值结果如图4.5所示。从图4.4可以清楚地理解，对于每种情况，$危险源-5$ 都具有最佳排名，对于每个 $v$ 值变化的情况，$危险源-13$ 都具有最差的排名。

### 4.3 案例研究

57

#### 表 4.5 为敏感性分析设计的权重向量

| 权重向量 | 参数 | 权重值 |
|---|---|---|
| 权重向量-1 ($W_1$) | 概率 | 0.289 |
| | 暴露 | 0.293 |
| | 后果 | 0.418 |
| 权重向量-2 ($W_2$) | 概率 | 0.250 |
| | 暴露 | 0.200 |
| | 后果 | 0.550 |
| 权重向量-3 ($W_3$) | 概率 | 0.333 |
| | 暴露 | 0.333 |
| | 后果 | 0.333 |
| 权重向量-4 ($W_4$) | 概率 | 0.400 |
| | 暴露 | 0.400 |
| | 后果 | 0.200 |

## 表 4.6 参数权重变化时的排名顺序变化

| 危险源 | 危险源的排名顺序 | | | |
| :--- | :---: | :---: | :---: | :---: |
| | **W₁** | **W₂** | **W₃** | **W₄** |
| 危险源-1 | 8 | 13 | 7 | 7 |
| 危险源-2 | 13 | 17 | 12 | 10 |
| 危险源-3 | 6 | 9 | 5 | 2 |
| 危险源-4 | 12 | 16 | 10 | 8 |
| 危险源-5 | 1 | 1 | 1 | 1 |
| 危险源-6 | 7 | 11 | 6 | 5 |
| 危险源-7 | 10 | 15 | 11 | 12 |
| 危险源-8 | 7 | 11 | 6 | 5 |
| 危险源-9 | 4 | 4 | 4 | 6 |
| 危险源-10 | 18 | 7 | 18 | 18 |
| 危险源-11 | 15 | 18 | 14 | 14 |
| 危险源-12 | 14 | 10 | 15 | 15 |
| 危险源-13 | 21 | 21 | 21 | 20 |
| 危险源-14 | 9 | 14 | 9 | 9 |
| 危险源-15 | 2 | 2 | 3 | 4 |
| 危险源-16 | 19 | 19 | 19 | 19 |
| 危险源-17 | 20 | 20 | 20 | 21 |
| 危险源-18 | 5 | 5 | 8 | 11 |
| 危险源-19 | 17 | 8 | 17 | 17 |
| 危险源-20 | 11 | 6 | 13 | 13 |
| 危险源-21 | 4 | 4 | 4 | 6 |
| 危险源-22 | 16 | 12 | 16 | 16 |
| 危险源-23 | 3 | 3 | 2 | 3 |

## 表 4.7 权重向量之间的斯皮尔曼RHO结果

| | **W₁** | **W₂** | **W₃** | **W₄** |
| :--- | :---: | :---: | :---: | :---: |
| **W₁** | – | 0.763 | 0.983 | 0.925 |
| **W₂** | | – | 0.704 | 0.607 |
| **W₃** | | | – | 0.968 |
| **W₄** | | | | – |

图 4.5 基于不同v值的IVPFVIKOR Q值

### 4.4 所提方法的Python实现

```python
## Chapter 4
### import required libraries
import numpy as np

n_criteria = 3 # P, E, C
ns_value = 2 # mu, v
n_expert = 3 # DM-1, DM-2, DM-3
n_hazard = 23
v = 0.5
### Probability (p), Exposure(e), Consequence(c)
pec_weight = [0.289, 0.293, 0.418]
expert_weight = [0.4, 0.3, 0.3]

linguistic_term = [
    # Linguistic term, u, v
    ["VL", 0.15, 0.85],
    ["L", 0.25, 0.75],
    ["ML", 0.35, 0.65],
    ["M", 0.5, 0.45],
    ["MH", 0.65, 0.35],
    ["H", 0.75, 0.25],
    ["VH", 0.85, 0.15]
]
```



### 4.4 所提方法的Python实现

```python
### ehe1: 第1位专家的危害评估
ehe1 = [
    # 危害ID, P, E, C,
    ["FM1", "MH", "H", "ML"],
    ["FM2", "MH", "H", "ML"],
    ["FM3", "H", "H", "ML"],
    ["FM4", "MH", "H", "ML"],
    ["FM5", "H", "H", "M"],
    ["FM6", "MH", "VH", "ML"],
    ["FM7", "MH", "MH", "ML"],
    ["FM8", "MH", "VH", "ML"],
    ["FM9", "MH", "H", "M"],
    ["FM10", "M", "L", "MH"],
    ["FM11", "M", "H", "ML"],
    ["FM12", "M", "VH", "M"],
    ["FM13", "M", "ML", "VL"],
    ["FM14", "MH", "H", "ML"],
    ["FM15", "MH", "VH", "M"],
    ["FM16", "M", "ML", "ML"],
    ["FM17", "M", "ML", "L"],
    ["FM18", "MH", "MH", "M"],
    ["FM19", "MH", "ML", "M"],
    ["FM20", "M", "H", "MH"],
    ["FM21", "MH", "H", "M"],
    ["FM22", "M", "MH", "M"],
    ["FM23", "MH", "H", "M"]
]
### ehe2: 第2位专家的危害评估
ehe2 = [
    # 危害ID, P, E, C,
    ["FM1", "MH", "VH", "ML"],
    ["FM2", "MH", "H", "L"],
    ["FM3", "H", "H", "ML"],
    ["FM4", "MH", "H", "ML"],
    ["FM5", "H", "VH", "M"],
    ["FM6", "MH", "VH", "ML"],
    ["FM7", "MH", "MH", "ML"],
    ["FM8", "MH", "VH", "ML"],
    ["FM9", "MH", "H", "M"],
    ["FM10", "MH", "ML", "MH"],
    ["FM11", "M", "H", "ML"],
    ["FM12", "M", "VH", "M"],
    ["FM13", "M", "ML", "VL"],
    ["FM14", "MH", "H", "ML"],
    ["FM15", "MH", "VH", "M"],
    ["FM16", "M", "L", "ML"],
    ["FM17", "M", "ML", "VL"],
    ["FM18", "MH", "MH", "M"],
    ["FM19", "MH", "ML", "M"],
    ["FM20", "M", "H", "MH"],
    ["FM21", "MH", "H", "M"],
    ["FM22", "M", "MH", "M"],
    ["FM23", "MH", "H", "M"]
]
### ehe3: 第3位专家的危害评估
ehe3 = [
    # 危害ID, P, E, C,
    ["FM1", "MH", "H", "ML"],
    ["FM2", "MH", "H", "ML"],
    ["FM3", "H", "H", "ML"],
    ["FM4", "MH", "VH", "L"],
    ["FM5", "H", "VH", "M"],
    ["FM6", "MH", "VH", "ML"],
    ["FM7", "MH", "MH", "ML"],
    ["FM8", "MH", "VH", "ML"],
    ["FM9", "MH", "H", "M"],
    ["FM10", "M", "ML", "MH"],
    ["FM11", "M", "VH", "ML"],
    ["FM12", "ML", "VH", "M"],
    ["FM13", "M", "ML", "VL"],
    ["FM14", "MH", "H", "ML"],
    ["FM15", "MH", "H", "M"],
    ["FM16", "ML", "ML", "ML"],
    ["FM17", "M", "L", "VL"],
    ["FM18", "MH", "MH", "M"],
    ["FM19", "MH", "ML", "M"],
    ["FM20", "M", "H", "MH"],
    ["FM21", "MH", "H", "M"],
    ["FM22", "M", "MH", "M"],
    ["FM23", "H", "H", "M"]
]

def rank(vector, da):  # da -1: 降序, 1: 升序
    order = np.zeros([len(vector), 1])
    unique_val = da * np.sort(da * np.unique(vector))
    for ix in range(0, len(unique_val)):
        order[np.argwhere(vector == unique_val[ix])] = ix + 1
    return order

def print_result(order, vector):
    print('Hazard Id, Rank, Value')
    for ix in range(0, len(order)):
        print(ehe1[ix][0], ', ', int(order[ix]), ', ', vector[ix])

ehe = np.asarray([ehe1, ehe2, ehe3])
ehe_numeric = np.zeros([n_expert, n_hazard, n_criteria, ns_value], dtype=float)
for i in range(0, n_expert):
    for j in range(0, n_hazard):
        for k in range(0, n_criteria):
            for lt in linguistic_term:
                if ehe[i][j][k + 1] == lt[0]:
                    ehe_numeric[i][j][k] = lt[1:]

ehe_numeric[:, :, 0:2, 0] = 1 - np.square(ehe_numeric[:, :, 0:2, 0])
aggregated_matrix = np.zeros([n_hazard, n_criteria, ns_value], dtype=float)
for j in range(0, n_hazard):
    for k in range(0, n_criteria):
        for l in range(0, ns_value):
            val = 1
            for i in range(0, n_expert):
                val *= np.power(ehe_numeric[i][j][k][l], expert_weight[i])
            if (k == 0 or k == 1) and l == 0:
                val = np.sqrt(1 - val)
            aggregated_matrix[j][k][l] = val

pi = np.zeros([n_hazard, n_criteria], dtype=float)
sP = np.zeros([n_hazard, n_criteria], dtype=float)
for i in range(0, n_hazard):
    for j in range(0, n_criteria):
        pi[i][j] = np.sqrt(1 - np.square(aggregated_matrix[i][j][0])
                           - np.square(aggregated_matrix[i][j][1]))
        sP[i][j] = (1 + np.square(aggregated_matrix[i][j][0])
                    - np.square(aggregated_matrix[i][j][1])) / 2

fa_positive = np.zeros([n_criteria, ns_value])
fa_negative = np.zeros([n_criteria, ns_value])
for i in range(0, n_criteria):
    fa_positive[i][:] = aggregated_matrix[np.argmax(sP[:, i]), i, :]
    fa_negative[i][:] = aggregated_matrix[np.argmin(sP[:, i]), i, :]

fa_pi = np.zeros([2, n_criteria], dtype=float)
fa_pi[0][:] = np.sqrt(1 - np.sum(np.square(fa_positive), axis=1))
fa_pi[1][:] = np.sqrt(1 - np.sum(np.square(fa_negative), axis=1))

x = np.sum(np.abs(np.square(aggregated_matrix)
                    - np.square(fa_positive)), axis=2)
y = np.abs(np.square(pi) - np.square(fa_pi[0][:]))
z = (x + y) / 2

a = np.sum(np.abs(np.square(fa_positive)
                   - np.square(fa_negative)), axis=1)
b = np.abs(np.square(fa_pi[0][:]) - np.square(fa_pi[1][:]))
c = (a + b) / 2

pec_matrix = z / c

rank_s = pec_matrix.dot(pec_weight)
rank_r = np.max(pec_matrix * pec_weight, axis=1)
s_positive, s_negative = np.min(rank_s), np.max(rank_s)
r_positive, r_negative = np.min(rank_r), np.max(rank_r)

delta_s = s_negative - s_positive
delta_r = r_negative - r_positive

delta_rank_s = v * (rank_s - s_positive) / delta_s
delta_rank_r = (1 - v) * (rank_r - r_positive) / delta_r

rank_q = delta_rank_s + delta_rank_r

hazard_rank = rank(rank_q, 1)
print_result(hazard_rank, rank_q)
```

**输出:**
```
Hazard Id, Rank, Value
FM1 , 8 , 0.28924089873674574
FM2 , 13 , 0.36592427613254086
FM3 , 6 , 0.23399873081233355
FM4 , 12 , 0.34977827261006933
FM5 , 1 , 0.0
FM6 , 7 , 0.2591328247185968
FM7 , 10 , 0.3458592201072608
FM8 , 7 , 0.2591328247185968
FM9 , 4 , 0.1016189696964118
FM10 , 18 , 0.5109512950538306
FM11 , 15 , 0.461175544634636
FM12 , 14 , 0.44519934021149643
FM13 , 21 , 1.0
FM14 , 9 , 0.3053869022592176
FM15 , 2 , 0.06710479476008396
FM16 , 19 , 0.6804104416122312
FM17 , 20 , 0.8950645125167197
FM18 , 5 , 0.17700729795659575
FM19 , 17 , 0.5004040897223132
FM20 , 11 , 0.34874478216825633
FM21 , 4 , 0.1016189696964118
FM22 , 16 , 0.4631487404598892
FM23 , 3 , 0.0780858225637129
```

### 参考文献

1.  Yager, R. R. (2014). 多准则决策中的毕达哥拉斯隶属等级。*IEEE模糊系统汇刊*，22(4)，958–965。
2.  Gul, M. (2018). 毕达哥拉斯模糊AHP和VIKOR方法在职业健康安全风险评估中的应用：以枪支与步枪枪管外部表面氧化与着色单元为例。*国际职业安全与工效学杂志*。 https://doi.org/10.1080/10803548.2018.1492251。
3.  Gul, M., & Ak, M. F. (2018). 职业健康安全风险评估中量化风险等级的比较大纲。*清洁生产杂志*，196，653–664。
4.  Gul, M., Guneri, A. F., & Nasirli, S. M. (2018). 一种基于模糊的石油运输路线风险评估模型。*国际环境科学与技术杂志*，1–16。
5.  Ilbahar, E., Karasan, A., Cebi, S., & Kahraman, C. (2018). 一种使用毕达哥拉斯模糊AHP和模糊推理系统的职业健康安全风险评估新方法。*安全科学*，103，124–136。
6.  Karasan, A., Ilbahar, E., Cebi, S., & Kahraman, C. (2018). 一种新的风险评估方法：安全与关键效应分析及其毕达哥拉斯模糊集扩展。*安全科学*，108，173–187。
7.  Mete, S., Serin, F., Oz, N. E., & Gul, M. (2019). 基于毕达哥拉斯模糊VIKOR的天然气管道建设职业风险评估决策支持系统。*天然气科学与工程杂志*，71，102979。
8.  Oz, N. E., Mete, S., Serin, F., & Gul, M. (2019). 天然气管道项目清理与分级过程风险评估：使用毕达哥拉斯模糊集优先排序危害的扩展TOPSIS模型。*人类与生态风险评估：国际杂志*，25(6)，1615–1632。
9.  Ak, M. F., & Gul, M. (2019). 扩展毕达哥拉斯模糊集的AHP–TOPSIS集成用于信息安全风险分析。*复杂与智能系统*，5(2)，113–126。
10. Gul, M., Ak, M. F., & Guneri, A. F. (2019). 基于毕达哥拉斯模糊VIKOR的矿山行业安全风险评估方法。*安全研究杂志*，69，135–153。
11. Yucesan, M., & Gul, M. (2019). 医院服务质量评估：基于毕达哥拉斯模糊AHP和模糊TOPSIS的集成模型。*软计算*，1–19。
12. Ozdemir, Y., & Gul, M. (2019). 基于能力方法和多准则决策评估土耳其NUTS-2区域发展水平。*计算机与工业工程*，128，150–169。
13. Mete, S. (2019). 在毕达哥拉斯模糊环境下，使用基于FMEA的AHP-MOORA集成方法评估管道建设中的职业风险。*人类与生态风险评估：国际杂志*，25(7)，1645–1660。
14. Yucesan, M., & Kahraman, G. (2019). 水电站运营风险评估与预防：基于毕达哥拉斯模糊AHP的模型。*能源政策*，126，343–351。
15. Zeng, S., Chen, J., & Li, X. (2016). 一种毕达哥拉斯模糊多准则决策的混合方法。*国际信息技术与决策杂志*，15(02)，403–422。
16. Zhang, X., & Xu, Z. (2014). 扩展TOPSIS至毕达哥拉斯模糊集的多准则决策。*国际智能系统杂志*，29(12)，1061–1078。
17. Opricovic, S. (1998). *土木工程系统多准则优化*。贝尔格莱德：土木工程学院。
18. Gul, M., Celik, E., Aydin, N., Gumus, A. T., & Guneri, A. F. (2016). VIKOR及其模糊扩展应用的最新文献综述。*应用软计算*，46，60–89。
19. Peng, X., & Selvachandran, G. (2019). 毕达哥拉斯模糊集：现状与未来方向。*人工智能评论*，52(3)，1873–1927。
20. Yu, C., Shao, Y., Wang, K., & Zhang, L. (2019). 区间值毕达哥拉斯模糊环境下使用扩展TOPSIS的群决策可持续供应商选择方法。*专家系统应用*，121，1–17。



21. Garg, H. (2016). A novel accuracy function under interval-valued Pythagorean fuzzy environment for solving multicriteria decision making problem. *Journal of Intelligent & Fuzzy Systems*, *31*(1), 529–540.
22. Cui, F. B., You, X. Y., Shi, H., & Liu, H. C. (2018). Optimal siting of electric vehicle charging stations using Pythagorean fuzzy VIKOR approach. *Mathematical Problems in Engineering*.
23. Yazdi, M. (2018). Footprint of knowledge acquisition improvement in failure diagnosis analysis. *Quality and Reliability Engineering International*. [https://doi.org/10.1002/qre.2408](https://doi.org/10.1002/qre.2408).
24. Kabir, S., Yazdi, M., Aizpuriua, J. I., & Papadopoulos, Y. (2018). Uncertainty-aware dynamic reliability analysis framework for complex systems. *IEEE Access*. [https://doi.org/10.1109/ACCESS.2018.2843166](https://doi.org/10.1109/ACCESS.2018.2843166).
25. Gul, M., Guven, B., & Guneri, A. F. (2018). A new Fine-Kinney-based risk assessment framework using FAHP-FVIKOR incorporation. *Journal of Loss Prevention in the Process Industries*, *53*, 3–16.

## 第5章
基于直觉模糊TODIM的Fine–Kinney职业风险评估

**摘要** 本章应用了一种新的职业风险评估方法，该方法在直觉模糊集概念下，将TODIM方法与Fine–Kinney方法相结合。Fine–Kinney的风险参数和职业健康安全（OHS）专家的权重通过直觉模糊加权平均（IFWA）聚合算子进行确定。因此，所提出的方法可用于危险源的定量评估与优先级排序。为说明该新风险评估方法，本章处理了某工厂枪支和步枪装配线的流程。为提升行业操作安全性和可靠性，进行了全面的风险评估。我们在现有研究中采用直觉模糊集，是因为与传统的模糊扩展方法相比，它们能更好地借助隶属度和非隶属度函数反映决策中的不确定性。此外，还通过改变TODIM的衰减参数进行了额外的敏感性分析，以验证该方法的有效性。最后，给出了所提方法的Python代码，供学者和从业者在进一步研究中使用。

### 5.1 直觉模糊集与TODIM

本节在解释所提方法之前，首先提供一些关于直觉模糊集的预备知识。然后，详细阐述直觉模糊TODIM（IFTODIM）算法。

#### 5.1.1 直觉模糊集概述

直觉模糊集最初由Atanassov [1] 提出，并已被众多学者应用于多个领域以处理不确定性。这些集合通过隶属度和非隶属度函数进行定义。在直觉模糊集中，隶属度和非隶属度之和等于1。这些集合已与各种多准则决策（MCDM）方法相结合，例如层次分析法（AHP）[2, 3]、网络分析法（ANP）[4]、逼近理想解排序法（TOPSIS）[5]、折衷妥协排序法（VIKOR）[6]、偏好排序交互式多准则方法（PROMETHEE）[7]、消去与选择转化法（ELECTRE）[8]、决策试验与评价实验室法（DEMATEL）[9] 以及交互式多属性决策法（TODIM）[10–12]。下文给出直觉模糊集的一些定义。

**定义 1** 设 $X$ 为一个论域。一个直觉模糊集 $I$ 的形式如下 [10–12]：

$$I = \{ < x, I(\mu_I(x), v_I(x)) > | x \in X \}$$

其中 $\mu_I(x) : X \mapsto [0, 1]$ 描述元素 $x \in X$ 对 $I$ 的隶属度，$v_I(x) : X \mapsto [0, 1]$ 描述其非隶属度，且对于每个 $x \in X$，满足：

$$0 \le \mu_I(x) + v_I(x) \le 1$$

**定义 2** 设 $I_1 = I(\mu_{I_1}, v_{I_1})$ 和 $I_2 = I(\mu_{I_2}, v_{I_2})$ 为两个直觉模糊数，$\lambda > 0$，则这两个直觉模糊数的运算描述如下 [10–12]：

$$I_1 \oplus I_2 = I(\mu_{I_1} + \mu_{I_2} - \mu_{I_1}\mu_{I_2}, v_{I_1}v_{I_2})$$

$$I_1 \otimes I_2 = I(\mu_{I_1}\mu_{I_2}, v_{I_1} + v_{I_2} - v_{I_1}v_{I_2})$$

$$\lambda I_1 = I(1 - (1 - \mu_{I_1}^2)^{\lambda}, (v_{I_1})^{\lambda}), \quad \lambda > 0$$

$$I_1^{\lambda} = I((\mu_{I_1})^{\lambda}, 1 - (1 - v_{I_1}^2)^{\lambda}), \quad \lambda > 0$$

关于评分函数和排序程序的更多定义，可详细查阅文献 [1–12]。

#### 5.1.2 *TODIM方法*

TODIM（交互式多属性决策，葡萄牙语首字母缩写）方法由Gomes和Lima [13] 提出。它是一种基于前景理论 [14] 的多准则决策分析方法。在此方法中，首先计算每个方案相对于其他方案，考虑决策者行为特征的占优程度，然后计算每个方案的总得分后进行排序 [15]。决策者的行为被纳入考量，这是TODIM方法的主要优势 [16]。传统TODIM方法的程序步骤如下。

**步骤1：** 根据式（5.7）创建决策矩阵。本章中，*m* 指与 *n* 个Fine-Kinney风险参数 $RP_n(j = 1, 2, \ldots, n)$ 相关的危险源 $H_i(i = 1, 2, \ldots, m)$。$X = [x_{ij}]_{mxn}$ 通过式（5.8）-（5.9）的归一化公式转换为 $Y = [y_{ij}]_{mxn}$，其中 $x_{ij} =$ 精确数，$i \in H$，$j \in RP$。

|      | $RP_1$ | $RP_2$ | $\ldots$ | $RP_n$ |
|------|--------|--------|----------|--------|
| $H_1$ | $x_{11}$ | $x_{12}$ | $\ldots$ | $x_{1n}$ |
| $H_2$ | $x_{21}$ | $x_{22}$ | $\ldots$ | $x_{2n}$ |
| $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ |
| $H_m$ | $x_{m1}$ | $x_{m2}$ | $\ldots$ | $x_{mn}$ |

(5.7)

$r_{ij} = \frac{x_{ij} - \min(x_{ij})}{\max(x_{ij}) - \min(x_{ij})}$
*(对于效益型准则，$i = 1, 2, \ldots, m$ 且 $j = 1, 2, \ldots, n$)*   (5.8)

$r_{ij} = \frac{\max(x_{ij}) - x_{ij}}{\max(x_{ij}) - \min(x_{ij})}$
*(对于成本型准则，$i = 1, 2, \ldots, m$ 且 $j = 1, 2, \ldots, n$)*   (5.9)

**步骤2：** 风险参数 $RP_j$ 相对于参考风险参数 $RP_r$ 的相对权重 $w_{jr}$ 由式（5.10）衡量。

$w_{jr} = \frac{w_j}{w_r}, j = 1, 2, \ldots, n$   (5.10)

其中 $w_r = \max\{w_j | j = 1, 2, \ldots, n\}$。

**步骤3：** 根据风险参数 $RP_j$，危险源 $H_i$ 相对于危险源 $H_p$ 的优势度 $\phi_j(H_i, H_p)$ 由式（5.11）获得。

$\phi_j(H_i, H_p) = \begin{cases} \sqrt{\frac{w_{jr}}{\sum_{j=1}^{n} w_{jr}} d(x_{ij}, x_{pj})} & \text{若 } x_{ij} > x_{pj} \\ 0 & \text{若 } x_{ij} = x_{pj} \\ -\frac{1}{\theta} \sqrt{\frac{\sum_{j=1}^{n} w_{jr}}{w_{jr}} d(x_{ij}, x_{pj})} & \text{若 } x_{ij} < x_{pj} \end{cases}$   (5.11)

其中 $\theta = $ 损失衰减因子。

**步骤4：** 危险源 $H_i$ 相对于危险源 $H_p$ 在风险参数 $RP_j$ 方面的总优势度由式（5.12）获得。

$\delta_j(H_i, H_p) = \sum_{j=1}^{n} \phi_j(H_i, H_p)$   (5.12)

**步骤5：** 危险源 $H_i$ 的风险度使用以下式（5.13）计算。$\xi(H_i)$ 值越高，表示风险越严重。因此，通过将每个危险源方案的值按降序排列，可以找到排序结果。

> $$ \xi(H_i) = \frac{\sum_{p=1}^m \delta(H_i, H_p) - \min_i \sum_{p=1}^m \delta(H_i, H_p)}{\max_i \sum_{p=1}^m \delta(H_i, H_p) - \min_i \sum_{p=1}^m \delta(H_i, H_p)} \quad (5.13) $$

### 5.2 基于IFTODIM的改进Fine–Kinney方法

本节，我们提出一种新的基于IFTODIM的Fine–Kinney职业风险评估方法。在此方法中，风险评估的三个风险参数源自Fine–Kinney。然后，利用IFTODIM的相关步骤对它们进行加权。首先，获取职业健康安全（OHS）专家对风险参数权重和危险源的模糊语言评估值并进行聚合。同时，根据一个依赖于OHS专家经验水平的公式分配权重。基于IFTODIM的改进Fine–Kinney方法的详细步骤如下提供。

**步骤1：** 第一阶段涉及确定备选方案（危险源）、准则（Fine–Kinney风险参数）和OHS专家。本章的问题有 $K$ 位OHS专家 $E_k(k=1 \text{ to } K)$，$m$ 个危险源 $H_i(i=1 \text{ to } m)$，以及 $n$ 个Fine–Kinney风险参数 $RP_j(j=1 \text{ to } n)$。每位OHS专家 $E_k$ 有一个权重值（$\lambda_k > 0$ 且 $\sum \lambda_k = 1$）。

**步骤2：** 此阶段计算OHS专家的权重。我们遵循文献 [5] 的程序对OHS专家进行加权，如式（5.14）所示。

> $$ \lambda_k = \left[ \mu_k + \pi_k \left( \frac{\mu_k}{1 - \pi_k} \right) \right] / \sum_{k=1}^K \left[ \mu_k + \pi_k \left( \frac{\mu_k}{1 - \pi_k} \right) \right] \quad (5.14) $$

其中 $\mu_k$ 和 $\pi_k$ 分别表示对应直觉模糊数的隶属度和非隶属度。

**步骤3：** 在此阶段，使用表5.1中的标度，将每位OHS专家的语言评估决策矩阵转换为直觉模糊数。

**步骤4：** 在此阶段，使用直觉模糊加权平均（IFWA）聚合算子，将步骤3中的各个决策矩阵聚合为一个最终矩阵，称为“聚合决策矩阵”。IFWA算子的公式由式（5.15）给出。



### 5.2 使用IFTODIM的基于Fine-Kinney的改进方法

表5.1 直觉模糊数的语言量表。转载自文献[10]，经Springer Science+Business Media友好许可

| 语言术语 | μ | ν | π |
|---|---|---|---|
| 非常好 (VG) | 1.00 | 0.00 | 0.00 |
| 好 (G) | 0.75 | 0.10 | 0.15 |
| 中等偏好 (MG) | 0.60 | 0.30 | 0.10 |
| 中等 (M) | 0.50 | 0.45 | 0.05 |
| 中等偏差 (MP) | 0.30 | 0.50 | 0.20 |
| 差 (P) | 0.15 | 0.70 | 0.15 |
| 非常差 (VP) | 0.00 | 0.90 | 0.10 |

$$\text{IFWA}(\tilde{E}_1, \tilde{E}_2, \dots, \tilde{E}_K) = \left( 1 - \prod_{k=1}^K \left( 1 - \mu_{ij}^{(k)} \right)^{\lambda_k}, \prod_{k=1}^K \left( \nu_{ij}^{(k)} \right)^{\lambda_k} \right)$$

**步骤5：** 在此阶段对决策矩阵进行标准化。此阶段按照[10]的程序执行。

**步骤6：** 此步骤使用步骤4中给出的IFWA算子计算Fine-Kinney风险参数的权重。此计算的公式改编自文献[3]，并提供于公式(5.16–5.18)。

$$\tilde{w}_j = \left( 1 - \prod_{k=1}^K \left( 1 - \mu_{ij}^{(k)} \right)^{\lambda_k}, \prod_{k=1}^K \left( \nu_{ij}^{(k)} \right)^{\lambda_k} \right)$$

$$\tilde{w}_j = -\frac{1}{n \ln 2} (\mu_j \ln \mu_j + \nu_j \ln \nu_j - (1 - \pi_j) \ln (1 - \pi_j) - \pi_j \ln 2)$$

$$w_j = \frac{1 - \tilde{w}_j}{n - \sum_{j=1}^n \tilde{w}_j}$$

其中 $\sum_{j=1}^n w_j = 1$。

**步骤7：** 相对权重的计算方法与经典TODIM中的公式(5.10)相同。

**步骤8：** 使用公式(5.19–5.20)确定每个危害的支配度。

$$\Phi_j(H_i, H_l) = \begin{cases} \sqrt{\frac{w_{jr}}{\sum_{j=1}^n w_{jr}} d(\tilde{r}_{ij}, \tilde{r}_{lj})} & \text{if } \tilde{r}_{ij} > \tilde{r}_{lj} \\ 0 & \text{if } \tilde{r}_{ij} = \tilde{r}_{lj} \\ -\frac{1}{\theta} \sqrt{\frac{\sum_{j=1}^n w_{jr}}{w_{jr}} d(\tilde{r}_{ij}, \tilde{r}_{lj})} & \text{if } \tilde{r}_{ij} < \tilde{r}_{lj} \end{cases}$$

$$d(\vec{r}_{ij}, \vec{r}_{lj}) = \sqrt{\frac{1}{2}(\mu_{ij} - \mu_{lj})^2 + (\nu_{ij} - \nu_{lj})^2 + (\pi_{ij} - \pi_{lj})^2} \quad (5.20)$$

**步骤9：** 根据公式(5.21)建立支配矩阵，如下所示。

$$\Phi_j = \left[ \Phi_{il}^j \right]_{m \times m} = \begin{pmatrix} \Phi_{11}^j & \cdots & \Phi_{1m}^j \\ \vdots & \ddots & \vdots \\ \Phi_{m1}^j & \cdots & \Phi_{mm}^j \end{pmatrix} \quad (5.21)$$

**步骤10：** 使用公式(5.22)获得全局支配度。

$$\xi (H_i, H_l) = \sum_{j=1}^{n} \Phi_j (H_i, H_l) \quad (5.22)$$

**步骤11：** 然后根据公式(5.23)对支配度量进行标准化。

$$\xi' (H_i, H_l) = \frac{\sum_{l=1}^{m} \xi (H_i, H_l) - \min_{i \in M} \sum_{l=1}^{m} \xi (H_i, H_l)}{\max_{i \in M} \sum_{l=1}^{m} \xi (H_i, H_l) - \min_{i \in M} \sum_{l=1}^{m} \xi (H_i, H_l)} \quad (5.23)$$

**步骤12：** 按照$\xi$值的降序对危害进行排序。该方法的整体流程图也展示在图5.1中。

### 5.3 案例研究

以一家武器工厂枪械与步枪装配线的真实案例研究来展示该方法的适用性。研究的工厂位于伊斯坦布尔/土耳其。它是该国第一家制造半自动霰弹枪的工厂，为民用、国防及执法部门制造产品。在生产环境中，由于产品多样性和快速增长因素，装配线出现了若干危害。职业健康安全专家对装配线进行了初步评估，识别出19个危害。危害清单见表5.2。一个由三名职业健康安全专家组成的小组参与了风险评估。

#### 5.3.1 应用结果

将所给步骤应用于观察到的装配线，以执行职业健康安全风险评估过程：

**步骤1：** 使用三个风险参数——概率(P)、暴露(E)和后果(C)来评估观察到的装配线的风险性，共评估了19个危害。同时，三名职业健康安全专家参与了此评估。

**步骤2：** 使用公式(5.14)计算职业健康安全专家的权重。结果表明，职业健康安全专家的权重分别为0.254、0.425和0.321。第二位专家权重最高，第一位专家权重最低。此步骤的相关计算见表5.3。

**步骤3：** 职业健康安全专家关于危害在三个风险参数下的评级见表5.4。使用表5.1中的量表和直觉模糊数，将这些语言判断转化为直觉模糊数。

**步骤4：** 使用IFWA算子构建直觉模糊数的聚合决策矩阵。结果见表5.5。

表5.2 已识别危害及其描述

| 代码 (H: 危害) | 危害识别 | 可能的影响 | 现状 |
|---|---|---|---|
| H1 | 工作场所布局（绊倒危险） | 伤口和挫伤，受伤 | 货架未固定 |
| H2 | 地面湿滑 | 受伤 | 手枪浸油因磨合油而湿滑 |
| H3 | 手动搬运、提升、放置、装载和用力 | 关节、腰部不适 | 员工未接受《手动提升与搬运》培训 |
| H4 | 通风不足 | 不适、压力、中毒和死亡 | |
| H5 | 长时间站立、长时间坐着 | 关节紊乱、静脉曲张和压力 | 员工未接受人体工程学规则培训 |
| H6 | 使用手动工具 | 割伤、受伤 | 员工未接受《手动工具使用》培训 |
| H7 | 重复性动作 | 受伤、关节疾病和压力 | 员工未接受人体工程学规则培训 |
| H8 | 机器的旋转——移动部件 | 受伤、死亡 | 一些防护罩缺失；一些损坏；一些旋转部件被取消。员工没有*职业培训*。员工在不了解设备的情况下开始工作 |
| H9 | 电 | 燃烧、受伤和死亡 | |
| H10 | 坠落和飞射物 | 受伤 | 员工在操作时不佩戴安全眼镜 |
| H11 | 火灾 | 烧伤、淹溺和死亡 | 有应急计划和团队，但未考虑当前和教育的敏感性 |
| H12 | 不适宜的气候条件 | 疾病、受伤 | 尤其在夏季，会变成严重的高温环境 |
| H13 | 噪声 | 听力损失、压力/噪声污染 | 工作场所进行了噪声测量。使用耳机是好的，但不够 |
| H14 | 尖锐/锋利区域 | 受伤、死亡 | |
| H15 | 亮度、过度照明和照明不足 | 眼睛状况、压力 | 照明充足。但是，应根据将要进行的照明测量进行修订。一些照明和移动电缆不符合标准 |
| H16 | 能源切断（电、气动、液压） | 燃烧、扭曲和死亡 | |
| H17 | 接触化学液体和气体 | 癌症、烧伤、眼睛状况和刺激 | |
| H18 | 紧急事件 | 受伤、死亡 | 有应急计划和团队，但未考虑当前和教育的敏感性 |
| H19 | 专业能力和经验 | 受伤、死亡 | 员工没有职业培训 |

表5.3 职业健康安全专家权重确定

| 职业健康安全专家 | 语言术语 | 专家权重 ($\lambda_k$) |
|---|---|---|
| 职业健康安全专家-1 | M | 0.254 |
| 职业健康安全专家-2 | G | 0.425 |
| 职业健康安全专家-3 | MG | 0.321 |

**步骤5：** 在此步骤中对决策矩阵进行标准化。按照[10]的程序执行。应注意，所有三个风险参数都是效益型准则。

**步骤6：** 利用表5.4中关于Fine-Kinney风险参数的专家判断，此步骤使用IFWA算子计算权重。这些参数的最终权重见图5.2。后果参数获得最高重要性，值为0.361；概率参数获得最低重要性，值为0.300。



### 5.3 案例研究

表 5.4 OHS 专家对危害的评级

| | H1 | H2 | H3 | H4 | H5 | H6 | H7 | H8 | H9 | H10 | H11 | H12 | H13 | H14 | H15 | H16 | H17 | H18 | H19 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| OHS 专家-1 | | | | | | | | | | | | | | | | | | | |
| P | MP | MG | MG | MG | M | MG | MG | M | MG | M | M | MG | M | MG | MG | M | MG | M | MG |
| E | G | G | G | G | G | G | VG | MG | P | P | VG | MG | G | MG | P | VP | MG | M | P |
| C | G | MG | MG | G | MG | MG | MG | VG | VG | VG | G | MP | G | MG | MG | VG | G | G | G |
| OHS 专家-2 | | | | | | | | | | | | | | | | | | | |
| P | M | MG | MG | M | M | MG | MG | M | M | MG | M | MG | M | MG | M | MG | M | MG | M |
| E | G | G | G | G | G | G | VG | MG | P | P | VG | MG | G | M | P | VP | M | MG | P |
| C | G | MG | MG | G | MG | MG | MG | VG | VG | VG | G | M | G | MG | MG | VG | G | G | G |
| OHS 专家-3 | | | | | | | | | | | | | | | | | | | |
| P | M | MG | MG | MG | M | MG | MG | M | MG | M | M | MG | M | MG | M | M | MG | M | M |
| E | G | G | G | G | G | G | VG | M | P | P | VG | MG | G | M | P | VP | MG | M | P |
| C | G | MG | MG | G | MG | MG | MG | VG | VG | VG | G | M | G | MG | MG | VG | G | G | G |

表 5.5 聚合直觉模糊决策矩阵

| 危害 | 概率 | | | 暴露 | | | 后果 | | |
|---|---|---|---|---|---|---|---|---|---|
| | 0.600 | 0.300 | 0.100 | 0.750 | 0.100 | 0.150 | 0.600 | 0.300 | 0.100 |
| | 0.600 | 0.300 | 0.100 | 0.750 | 0.100 | 0.150 | 0.600 | 0.300 | 0.100 |
| | 0.600 | 0.300 | 0.100 | 0.750 | 0.100 | 0.150 | 0.600 | 0.300 | 0.100 |
| | 0.600 | 0.300 | 0.100 | 0.750 | 0.100 | 0.150 | 0.750 | 0.100 | 0.150 |
| | 0.500 | 0.450 | 0.050 | 0.750 | 0.100 | 0.150 | 0.600 | 0.300 | 0.100 |
| | 0.600 | 0.300 | 0.100 | 0.750 | 0.100 | 0.150 | 0.600 | 0.300 | 0.100 |
| | 0.600 | 0.300 | 0.100 | 1.000 | 0.000 | 0.000 | 0.600 | 0.300 | 0.100 |
| | 0.500 | 0.450 | 0.050 | 0.570 | 0.352 | 0.084 | 1.000 | 0.000 | 0.000 |
| | 0.560 | 0.368 | 0.079 | 0.150 | 0.700 | 0.150 | 1.000 | 0.000 | 0.000 |
| | 0.545 | 0.391 | 0.072 | 0.150 | 0.700 | 0.150 | 1.000 | 0.000 | 0.000 |
| | 0.500 | 0.450 | 0.050 | 1.000 | 0.000 | 0.000 | 0.750 | 0.100 | 0.150 |
| | 0.600 | 0.300 | 0.100 | 0.600 | 0.300 | 0.100 | 0.455 | 0.463 | 0.091 |
| | 0.500 | 0.450 | 0.050 | 0.750 | 0.100 | 0.150 | 0.750 | 0.100 | 0.150 |
| | 0.600 | 0.300 | 0.100 | 0.528 | 0.415 | 0.063 | 0.600 | 0.300 | 0.100 |
| | 0.528 | 0.415 | 0.063 | 0.150 | 0.700 | 0.150 | 0.600 | 0.300 | 0.100 |
| | 0.545 | 0.391 | 0.072 | 0.000 | 0.900 | 0.100 | 1.000 | 0.000 | 0.000 |
| | 0.560 | 0.368 | 0.079 | 0.600 | 0.300 | 0.100 | 0.750 | 0.100 | 0.150 |
| | 0.545 | 0.391 | 0.072 | 0.577 | 0.342 | 0.088 | 0.750 | 0.100 | 0.150 |
| | 0.528 | 0.415 | 0.063 | 0.150 | 0.700 | 0.150 | 0.750 | 0.100 | 0.150 |

图 5.2 使用 IFWA 算子得到的 Fine-Kinney 风险参数权重值

**步骤 7：** 使用公式 (5.10) 获得概率、暴露和后果的相对权重分别为 0.831、0.940 和 1.000。

**步骤 8** 和 **步骤 9：** 使用前一小节中解释的公式生成每个危害的优势和优势矩阵。

**步骤 10** 和 **步骤 11：** 全局优势度及其归一化值如表 5.6 所示。

**步骤 12：** 对危害进行优先级排序。图 5.3 显示了危害的排名。

表 5.6 全局优势度及其归一化值

| 危害 | 全局优势度 | 归一化优势度量 |
| :--- | :--- | :--- |
| H1 | 0.815 | 0.796 |
| H2 | 0.815 | 0.796 |
| H3 | 0.815 | 0.796 |
| H4 | 5.717 | 1.000 |
| H5 | −3.674 | 0.610 |
| H6 | 0.815 | 0.796 |
| H7 | 4.254 | 0.939 |
| H8 | 0.176 | 0.770 |
| H9 | −7.855 | 0.436 |
| H10 | −8.592 | 0.406 |
| H11 | 4.667 | 0.956 |
| H12 | −7.929 | 0.433 |
| H13 | 1.228 | 0.814 |
| H14 | −5.777 | 0.523 |
| H15 | −18.367 | 0.000 |
| H16 | −14.241 | 0.171 |
| H17 | 0.130 | 0.768 |
| H18 | −1.520 | 0.700 |
| H19 | −13.465 | 0.204 |

**图 5.3** 危害的最终归一化优势度量值和排序顺序

结果表明，最严重的风险源于通风不足 *H4*、火灾 *H11* 和重复性动作 *H7*。

#### 5.3.2 结果验证研究

在本章中，我们进行了一次敏感性分析以测试该方法的有效性。衰减参数“θ”从 1 改为 5。敏感性分析的归一化全局性能和危害排名如表 5.7 所示。可以明显观察到，对于所观察的装配线，19 个危害的排名是一致的。通过改变 θ 衰减参数的值，危害的排序顺序发生了部分变化。

| 危害 | θ = 1 ξ | 排名 | θ = 2 ξ | 排名 | θ = 3 ξ | 排名 | θ = 4 ξ | 排名 | θ = 5 ξ | 排名 |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 0.796 | 5 | 0.773 | 6 | 0.747 | 6 | 0.726 | 6 | 0.711 | 6 |
| H2 | 0.796 | 5 | 0.773 | 6 | 0.747 | 6 | 0.726 | 6 | 0.711 | 6 |
| H3 | 0.796 | 5 | 0.773 | 6 | 0.747 | 6 | 0.726 | 6 | 0.711 | 6 |
| H4 | 1.000 | 1 | 1.000 | 1 | 0.984 | 2 | 0.969 | 3 | 0.959 | 3 |
| H5 | 0.610 | 9 | 0.569 | 10 | 0.535 | 10 | 0.510 | 11 | 0.492 | 11 |
| H6 | 0.796 | 5 | 0.773 | 5 | 0.747 | 6 | 0.726 | 6 | 0.711 | 6 |
| H7 | 0.939 | 3 | 0.970 | 3 | 0.975 | 3 | 0.973 | 2 | 0.971 | 2 |
| H8 | 0.770 | 6 | 0.793 | 5 | 0.795 | 4 | 0.793 | 4 | 0.791 | 4 |
| H9 | 0.436 | 11 | 0.512 | 11 | 0.551 | 9 | 0.574 | 9 | 0.591 | 9 |
| H10 | 0.406 | 13 | 0.476 | 13 | 0.512 | 11 | 0.534 | 10 | 0.550 | 10 |
| H11 | 0.956 | 2 | 0.993 | 2 | 1.000 | 1 | 1.000 | 1 | 1.000 | 1 |
| H12 | 0.433 | 12 | 0.444 | 12 | 0.443 | 14 | 0.441 | 13 | 0.439 | 13 |
| H13 | 0.814 | 4 | 0.796 | 4 | 0.772 | 5 | 0.753 | 5 | 0.739 | 5 |
| H14 | 0.523 | 10 | 0.501 | 12 | 0.479 | 13 | 0.463 | 12 | 0.451 | 12 |
| H15 | 0.000 | 16 | 0.000 | 17 | 0.000 | 16 | 0.000 | 16 | 0.000 | 16 |
| H16 | 0.171 | 15 | 0.287 | 15 | 0.354 | 14 | 0.397 | 14 | 0.428 | 14 |
| H17 | 0.768 | 7 | 0.753 | 8 | 0.733 | 8 | 0.715 | 7 | 0.703 | 7 |
| H18 | 0.700 | 8 | 0.679 | 9 | 0.656 | 9 | 0.638 | 8 | 0.624 | 8 |
| H19 | 0.204 | 14 | 0.227 | 16 | 0.237 | 15 | 0.244 | 15 | 0.248 | 15 |

### 5.4 所提方法的 Python 实现

```python
## Chapter 5
### import required libraries
import numpy as np

n_criteria = 3  # P, E, C
ns_value = 3  # μ, ν, π
n_expert = 3  # DM-1,DM-2, DM-3
n_hazard = 19
ln_val = -1 / (n_criteria * np.log(2))

linguistic_terms = [  # Linguistic term, μ, ν, π
    ["VG", 1.00, 0.00, 0.00],
    ["G", 0.75, 0.10, 0.15],
    ["MG", 0.60, 0.30, 0.10],
    ["M", 0.50, 0.45, 0.05],
    ["MP", 0.30, 0.50, 0.20],
    ["P", 0.15, 0.70, 0.15],
    ["VP", 0.00, 0.90, 0.10]
]

e_weight = [
    # experts_weight
    ["DM-1", "M", 0, 0],
    ["DM-2", "G", 0, 0],
    ["DM-3", "MG", 0, 0]
]

### elm: expert linguistic matrix
elm = [
    # id    P    E    C
    ["DM1", "MP", "G", "G"],
    ["DM2", "M", "MG", "G"],
    ["DM3", "M", "G", "G"]
]

### ehe: 1st expert's hazard evaluation
ehe1 = [
    # Hazard id, P, E, C,
    ["H1", "MG", "G", "MG"],
    ["H2", "MG", "G", "MG"],
    ["H3", "MG", "G", "MG"],
    ["H4", "MG", "G", "G"],
    ["H5", "M", "G", "MG"],
    ["H6", "MG", "G", "MG"],
    ["H7", "MG", "VG", "MG"],
    ["H8", "M", "MG", "VG"],
    ["H9", "MG", "P", "VG"],
    ["H10", "M", "P", "VG"],
    ["H11", "M", "VG", "G"],
    ["H12", "MG", "MG", "MP"],
    ["H13", "M", "G", "G"],
    ["H14", "MG", "MG", "MG"],
    ["H15", "MG", "P", "MG"],
    ["H16", "M", "VP", "VG"],
    ["H17", "MG", "MG", "G"],
    ["H18", "M", "M", "G"],
    ["H19", "MG", "P", "G"]
]

### ehe: 2nd expert's hazard evaluation
ehe2 = [
    # Hazard id, P, E, C
    ["H1", "MG", "G", "MG"],
    ["H2", "MG", "G", "MG"],
    ["H3", "MG", "G", "MG"],
    ["H4", "MG", "G", "G"],
    ["H5", "M", "G", "MG"],
    ["H6", "MG", "G", "MG"],
    ["H7", "MG", "VG", "MG"],
    ["H8", "M", "MG", "VG"],
    ["H9", "M", "P", "VG"],
    ["H10", "MG", "P", "VG"],
    ["H11", "M", "VG", "G"],
    ["H12", "MG", "MG", "M"],
    ["H13", "M", "G", "G"],
    ["H14", "MG", "M", "MG"],
    ["H15", "M", "P", "MG"],
    ["H16", "MG", "VP", "VG"],
    ["H17", "M", "MG", "G"],
    ["H18", "MG", "MG", "G"],
    ["H19", "M", "P", "G"]
]
```



### 5.4 所提方法的Python实现

```python
### ehe：第3位专家的危险评估
ehe3 = [
    # 危险ID，P，E，C
    ["H1", "MG", "G", "MG"],
    ["H2", "MG", "G", "MG"],
    ["H3", "MG", "G", "MG"],
    ["H4", "MG", "G", "G"],
    ["H5", "M", "G", "MG"],
    ["H6", "MG", "G", "MG"],
    ["H7", "MG", "VG", "MG"],
    ["H8", "M", "M", "VG"],
    ["H9", "MG", "P", "VG"],
    ["H10", "M", "P", "VG"],
    ["H11", "M", "VG", "G"],
    ["H12", "MG", "MG", "M"],
    ["H13", "M", "G", "G"],
    ["H14", "MG", "M", "MG"],
    ["H15", "M", "P", "MG"],
    ["H16", "M", "VP", "VG"],
    ["H17", "MG", "MG", "G"],
    ["H18", "M", "MG", "G"],
    ["H19", "M", "P", "G"]
]
```

```python
def rank(decision_vector, direction):  # direction -1:降序, 1:升序
    order = np.zeros([len(decision_vector), 1])
    unique_val = direction * np.sort(direction * np.unique(decision_vector))
    for ix in range(0, len(unique_val)):
        order[np.argwhere(decision_vector == unique_val[ix])] = ix + 1
    return order
```

```python
def print_result(order, vector):
    print('危险ID，排名，值')
    for ix in range(0, len(order)):
        print(ehe1[ix][0], ', ', int(order[ix]), ', ', vector[ix])
```

```python
sm = 0
for j in range(0, n_expert):
    for fs in linguistic_terms:
        if e_weight[j][1] == fs[0]:
            e_weight[j][2] = fs[1] + fs[3] * (fs[1] / (1 - fs[3]))
            sm += e_weight[j][2]
```

```python
for j in range(0, n_expert):
    e_weight[j][3] = e_weight[j][2] / sm  # 决策者权重
```

```python
### e_numeric: 专家语言术语的数值
e_numeric = np.zeros([n_expert, n_criteria, ns_value], dtype=float)
for i in range(0, n_expert):
    for j in range(0, n_criteria):
        for lt in linguistic_terms:
            if elm[i][j + 1] == lt[0]:
                e_numeric[i][j] = lt[1:]

criteria_matrix = np.zeros([n_criteria, ns_value], dtype=float)
for j in range(0, n_criteria):
    for k in range(0, ns_value):
        val = 1
        for i in range(0, n_expert):
            if k == 0:
                val *= np.power(1 - e_numeric[i][j][k], e_weight[i][3])
            elif k == 1:
                val *= np.power(e_numeric[i][j][k], e_weight[i][3])
            elif k == 2:
                val = 1 - criteria_matrix[j][0] - criteria_matrix[j][1]
        if k == 0:
            val = 1 - val
        criteria_matrix[j][k] = val
    criteria_matrix2 = np.zeros([n_criteria, ns_value + 1], dtype=float)
    for j in range(0, n_criteria):
        for k in range(0, ns_value):
            if k == 0 or k == 1:
                criteria_matrix2[j][k] = criteria_matrix[j][k] * np.log(criteria_matrix[j][k])
            elif k == 2:
                val2 = criteria_matrix[j][k] * np.log(2)
                criteria_matrix2[j][k + 1] = val2
                val = 1 - criteria_matrix[j][k]
                criteria_matrix2[j][k] = val * np.log(val)
    criteria_matrix3 = []
    for cm in criteria_matrix2:
        criteria_matrix3.append(ln_val * (cm[0] + cm[1] - cm[2] - cm[3]))
```

```python
criteria_matrix4 = []
sm = np.sum(criteria_matrix3)
for cm in criteria_matrix3:
    criteria_matrix4.append((1 - cm) / (3 - sm))

relative_weights = []
mx = np.max(criteria_matrix4)
for cm in criteria_matrix4:
    relative_weights.append(cm / mx)

ehe = np.asarray([ehe1, ehe2, ehe3])
ehe_numeric = np.zeros([n_expert, n_hazard, n_criteria, ns_value], dtype=float)
for i in range(0, n_expert):
    for j in range(0, n_hazard):
        for k in range(0, n_criteria):
            for lt in linguistic_terms:
                if ehe[i][j][k + 1] == lt[0]:
                    ehe_numeric[i][j][k] = lt[1:]

aggregated_matrix = np.ones([n_hazard, n_criteria, ns_value], dtype=float)
for i in range(0, n_expert):
    aggregated_matrix *= np.power(1 - ehe_numeric[i], e_weight[i][3])
aggregated_matrix = 1 - aggregated_matrix

theta = 1
mx = np.max(aggregated_matrix, axis=0)[0][0]
sm_weight = np.sum(relative_weights)
pairing_matrix = np.zeros([n_hazard, n_hazard, n_criteria, 2], dtype=float)
last_pair = np.zeros([n_hazard, n_hazard], dtype=float)
for i in range(0, n_hazard):
    for j in range(0, n_hazard):
        for k in range(0, n_criteria):
            val = 0
            for l in range(0, ns_value):
                val += np.square(aggregated_matrix[i][k][l] - aggregated_matrix[j][k][l])
            pairing_matrix[i][j][k][0] = np.sqrt(0.5 * val)
            if aggregated_matrix[i][k][0] > aggregated_matrix[j][k][0]:
                weight_1 = relative_weights[k] / sm_weight
                pairing_matrix[i][j][k][1] = np.sqrt(weight_1 * pairing_matrix[i][j][k][0])
            elif aggregated_matrix[i][k][0] < aggregated_matrix[j][k][0]:
                weight_2 = sm_weight / relative_weights[k]
                pairing_matrix[i][j][k][1] = np.sqrt(weight_2 * (-1 / theta) * pairing_matrix[i][j][k][0])
            else:
                pairing_matrix[i][j][k][1] = 0
            last_pair[i][j] = np.sum(pairing_matrix[i, j, :, 1])
```

```python
sum_pair = np.sum(last_pair, axis=1)
mx = np.max(sum_pair)
mn = np.min(sum_pair)
### nmd：归一化测量优势度
nmd = (sum_pair - mn) / (mx - mn)
hazard_rank = rank(nmd, -1)
print_result(hazard_rank, nmd)
"""
```

```python
输出：
危险ID，排名，值
H1 , 5 , 0.7964755257526909
H2 , 5 , 0.7964755257526909
H3 , 5 , 0.7964755257526909
H4 , 1 , 1.0
H5 , 9 , 0.6100923168434228
H6 , 5 , 0.7964755257526909
H7 , 3 , 0.9392790956145556
H8 , 6 , 0.76991876112814
H9 , 11 , 0.4364727266641372
H10 , 13 , 0.4058507512060441
H11 , 2 , 0.9564203609525965
H12 , 12 , 0.4333906372458517
H13 , 4 , 0.8136167910907319
H14 , 10 , 0.5227412425395443
H15 , 16 , 0.0
H16 , 15 , 0.17129408867692442
H17 , 7 , 0.7680156730371516
H18 , 8 , 0.699515430751146
H19 , 14 , 0.20352447424730905
"""
```

### 参考文献

1.  Atanassov, K. T. (1999). 直觉模糊集。载于 *直觉模糊集* (pp. 1–137). Heidelberg: Physica.
2.  Xu, Z., & Liao, H. (2013). 直觉模糊解析层次过程。*IEEE Transactions on Fuzzy Systems*, 22(4), 749–761.
3.  Abdullah, L., & Najib, L. (2014). 多准则决策问题中直觉模糊解析层次过程的新偏好标度。*Journal of Intelligent & Fuzzy Systems*, 26(2), 1039–1049.
4.  Liao, H., Mi, X., Xu, Z., Xu, J., & Herrera, F. (2018). 直觉模糊解析网络过程。*IEEE Transactions on Fuzzy Systems*, 26(5), 2578–2590.
5.  Boran, F. E., Genç, S., Kurt, M., & Akay, D. (2009). 基于TOPSIS方法的多准则直觉模糊群决策用于供应商选择。*Expert Systems with Applications*, 36(8), 11363–11368.
6.  Devi, K. (2011). 直觉模糊环境下VIKOR方法在机器人选择中的扩展。*Expert Systems with Applications*, 38(11), 14163–14168.
7.  Liao, H., & Xu, Z. (2014). 基于直觉模糊PROMETHEE的多准则决策。*Journal of Intelligent & Fuzzy Systems, 27*(4), 1703–1717.
8.  Wu, M. C., & Chen, T. Y. (2011). 基于Atanassov直觉模糊集的ELECTRE多准则分析方法。*Expert Systems with Applications, 38*(10), 12318–12327.
9.  Govindan, K., Khodaverdi, R., & Vafadarnikjoo, A. (2015). 基于直觉模糊的DEMATEL方法用于在绿色供应链中发展绿色实践与绩效。*Expert Systems with Applications, 42*(20), 7207–7220.
10. Göçer, F., & Büyüközkan, G. (2019, July). 基于直觉模糊TODIM评估大数据供应商。载于 *智能与模糊系统国际会议* (pp. 574–582). Cham: Springer.
11. Qin, Q., Liang, F., Li, L., Chen, Y. W., & Yu, G. F. (2017). 基于三角直觉模糊数的TODIM多准则群决策。*Applied Soft Computing, 55*, 93–107.
12. Krohling, R. A., Pacheco, A. G., & Siviero, A. L. (2013). IF-TODIM：用于多准则决策的直觉模糊TODIM。*Knowledge-Based Systems, 53*, 142–146.
13. Gomes, L. F. A. M., & Lima, M. M. P. P. (1992). TODIM：基础及在具有环境影响的项目多准则排序中的应用。*Foundations of Computing and Decision Sciences, 16*(4), 113–127.
14. Huang, J., Li, Z. S., & Liu, H. C. (2017). 使用语言分布评估和TODIM方法进行故障模式与影响分析的新方法。*Reliability Engineering & System Safety, 167*, 302–309.
15. Soni, N., Christian, R. A., & Jariwala, N. (2016). 使用经典TODIM方法进行工业污染潜力排名。*Journal of Environmental Protection, 7*(11), 1645.
16. Ozdemir, Y., & Gul, M. (2019). 基于能力方法和多准则决策测量土耳其NUTS-2区域的发展水平。*Computers & Industrial Engineering, 128*, 150–169.



## 第六章
基于六角模糊MULTIMOORA方法的Fine–Kinney职业风险评估

摘要 六角模糊数（HFNs）可作为一种有效的逻辑工具，用于简化对模糊信息的理解。HFNs能以全面的方式呈现常规信息，同时也能合理地例示模糊部分。在本章中，我们提出了一种改进的Fine–Kinney职业风险评估方法，该方法使用著名的MCDM方法——基于比率分析的多目标优化（MULTIMOORA），并结合六角模糊数。由于单纯的MULTIMOORA方法无法处理现实世界问题中通常存在的不确定性和模糊信息，我们采用了HFNs与MULTIMOORA的集成（HFMULTIMOORA）。为了展示该新方法的适用性，提供了水泥厂生料磨风险评估的案例研究。使用两种聚合工具——倒序排名法和优势理论进行了比较分析。最后，实现了所提方法的Python代码，以便未来相关人员能够有效使用。

### 6.1 六角模糊数与MULTIMOORA

#### 6.1.1 六角模糊数及其运算

六角模糊数（HFN）由Rajarajeswari等人[1]、Dinagar和Narayanan[2]以及Rajarajeswari和Sudha[3]提出并应用于决策问题。HFN由六个数[4]指定为$\tilde{A} = (a_1, a_2, a_3, a_4, a_5, a_6)$，其中$a_1, a_2, a_3, a_4, a_5$和$a_6$是清晰数，且满足$a_1 \leq a_2 \leq a_3 \leq a_4 \leq a_5 \leq a_6$。其隶属函数如下所示：

$$\mu_{\widetilde{A}}(x) = \begin{cases} \frac{1}{2}\left(\frac{x - a_1}{a_2 - a_1}\right), & a_1 \leqslant x \leqslant a_2 \\ \frac{1}{2} + \frac{1}{2}\left(\frac{x - a_2}{a_3 - a_2}\right), & a_2 \leqslant x \leqslant a_3 \\ 1, & a_3 \leqslant x \leqslant a_4 \\ 1 - \frac{1}{2}\left(\frac{x - a_4}{a_5 - a_4}\right), & a_4 \leqslant x \leqslant a_5 \\ \frac{1}{2}\left(\frac{a_6 - x}{a_6 - a_5}\right), & a_5 \leqslant x \leqslant a_6 \\ 0, & \text{otherwise} \end{cases}$$ (6.1)

$\mu_{\widetilde{A}}(x)$是$[0, 1]$上的连续函数。若考虑两个正六角模糊数$\widetilde{A} = (a_1, a_2, a_3, a_4, a_5, a_6)$和$\widetilde{B} = (b_1, b_2, b_3, b_4, b_5, b_6)$，则这两个正六角模糊数的运算[5, 6]如下所示：

加法：$$\widetilde{A} + \widetilde{B} = (a_1 + b_1, a_2 + b_2, a_3 + b_3, a_4 + b_4, a_5 + b_5, a_6 + b_6)$$ (6.2)

减法：$$\widetilde{A} - \widetilde{B} = (a_1 - b_1, a_2 - b_2, a_3 - b_3, a_4 - b_4, a_5 - b_5, a_6 - b_6)$$ (6.3)

乘法：$$\widetilde{A} \times \widetilde{B} = (a_1 \times b_1, a_2 \times b_2, a_3 \times b_3, a_4 \times b_4, a_5 \times b_5, a_6 \times b_6)$$ (6.4)

除法：$$\widetilde{A} / \widetilde{B} = (a_1/b_6, a_2/b_5, a_3/b_4, a_4/b_3, a_5/b_2, a_6/b_1)$$ (6.5)

若$\widetilde{A} = (a_1, a_2, a_3, a_4, a_5, a_6)$和$\widetilde{B} = (b_1, b_2, b_3, b_4, b_5, b_6)$是两个六角模糊数，则$\widetilde{A}$与$\widetilde{B}$之间的汉明距离由下式给出，$$d(\widetilde{A}, \widetilde{B}) = \frac{1}{6}(|a_1 - b_1| + |a_2 - b_2| + |a_3 - b_3| + |a_4 - b_4| + |a_5 - b_5| + |a_6 - b_6|)$$ (6.6)

#### 6.1.2 MULTIMOORA方法

由Brauers和Zavadskas[7]最初提出的基础MULTIMOORA的程序步骤总结如下[8]：

- 1. 构建一个决策矩阵和权重向量，该向量由问题的$m$个危害相对于$n$个参数的评估组成，
- 2. 对步骤1中提供的决策矩阵进行归一化处理，
- 3. 使用加权归一化决策矩阵计算比率系统的效用，
- 4. 基于参考点方法确定最关键危害
- 5. 基于完全乘积形式确定最关键危害
- 6. 使用优势理论、数学算子、MCDM方法或规划方法对备选方案进行排序。

### 6.2 提出的基于HFMULTIMOORA的Fine-Kinney方法

基础MULTIMOORA方法已与模糊集及其扩展（如三角模糊集[9–11]、区间值模糊集[12]、中智集[13]、区间二型模糊集[14, 15]、犹豫模糊集[16, 17]、直觉模糊集[18]和毕达哥拉斯模糊集[19, 20]、区间值直觉[21]）相集成。Baležentis和Baležentis[22]以及Hafezalkotob等人[8]对MULTIMOORA进行了详细的文献综述。感兴趣的读者和研究人员可以分析此文献综述。HFN MULTIMOORA的详细程序流程如下：

**步骤1：** 第一步生成六角模糊数下的决策矩阵。它表示为$D_{\tilde{n}} = \langle d_{ij}^s \rangle_{mxn} = \langle p_{ij}, q_{ij}, r_{ij}, s_{ij}, t_{ij}, u_{ij} \rangle_{mxn}$。其矩阵表示如公式(6.7)所示。

$$\begin{pmatrix} 
 & C_1 & C_2 & \dots & C_n \\ 
A_1 & (p_{11}, q_{11}, r_{11}, s_{11}, t_{11}, u_{11}) & (p_{12}, q_{12}, r_{12}, s_{12}, t_{12}, u_{12}) & \dots & (p_{1n}, q_{1n}, r_{1n}, s_{1n}, t_{1n}, u_{1n}) \\ 
A_2 & (p_{21}, q_{21}, r_{21}, s_{21}, t_{21}, u_{21}) & (p_{22}, q_{22}, r_{22}, s_{22}, t_{22}, u_{22}) & \dots & (p_{2n}, q_{2n}, r_{2n}, s_{2n}, t_{2n}, u_{2n}) \\ 
\vdots & \vdots & \vdots & \ddots & \vdots \\ 
A_m & (p_{m1}, q_{m1}, r_{m1}, s_{m1}, t_{m1}, u_{m1}) & (p_{m2}, q_{m2}, r_{m2}, s_{m2}, t_{m2}, u_{m2}) & \dots & (p_{mn}, q_{mn}, r_{mn}, s_{mn}, t_{mn}, u_{mn}) \\ 
\end{pmatrix} \quad (6.7)$$

在此步骤中，$d_{ij}^s$表示由第$s$位OHS专家评估的第$i$个风险在第$j$个参数上的评级，其中$i = 1, 2, \dots, m; j = 1, 2, \dots n; s = 1, 2, \dots, S$

如果OHS专家数量大于一个，则使用公式(6.8)应用归一化程序，如下所示：

$$\widetilde{d}_{ij} = \sum_{s=1}^{S} \widetilde{W}_{s} \widetilde{d}_{ij}^{s} / \sum_{s=1}^{S} \widetilde{W}_{s}$$ (6.8)

其中$\widetilde{W}_{s}$是第$s$位OHS专家的模糊系数。

#### 6.2.1 模糊比率系统

比率系统指定了来自矩阵的HFNs $\widetilde{d}_{ij}$的归一化处理。对HFNs的归一化处理如下所示：

$$\widetilde{d}_{ij}^{*} = (p_{ij}^{*}, q_{ij}^{*}, r_{ij}^{*}, s_{ij}^{*}, t_{ij}^{*}, u_{ij}^{*})$$
$$=
\begin{cases}
p_{ij1}^{*} = p_{ij1} \Bigg/ \sqrt{\sum_{i=1}^{m} [(p_{ij1}^{2}) + (q_{ij1}^{2}) + (r_{ij1}^{2}) + (s_{ij1}^{2}) + (t_{ij1}^{2}) + (u_{ij1}^{2})]} \\
q_{ij1}^{*} = q_{ij1} \Bigg/ \sqrt{\sum_{i=1}^{m} [(p_{ij1}^{2}) + (q_{ij1}^{2}) + (r_{ij1}^{2}) + (s_{ij1}^{2}) + (t_{ij1}^{2}) + (u_{ij1}^{2})]} \\
r_{ij1}^{*} = r_{ij1} \Bigg/ \sqrt{\sum_{i=1}^{m} [(p_{ij1}^{2}) + (q_{ij1}^{2}) + (r_{ij1}^{2}) + (s_{ij1}^{2}) + (t_{ij1}^{2}) + (u_{ij1}^{2})]} \\
s_{ij1}^{*} = s_{ij1} \Bigg/ \sqrt{\sum_{i=1}^{m} [(p_{ij1}^{2}) + (q_{ij1}^{2}) + (r_{ij1}^{2}) + (s_{ij1}^{2}) + (t_{ij1}^{2}) + (u_{ij1}^{2})]} \\
t_{ij1}^{*} = t_{ij1} \Bigg/ \sqrt{\sum_{i=1}^{m} [(p_{ij1}^{2}) + (q_{ij1}^{2}) + (r_{ij1}^{2}) + (s_{ij1}^{2}) + (t_{ij1}^{2}) + (u_{ij1}^{2})]} \\
u_{ij1}^{*} = u_{ij1} \Bigg/ \sqrt{\sum_{i=1}^{m} [(p_{ij1}^{2}) + (q_{ij1}^{2}) + (r_{ij1}^{2}) + (s_{ij1}^{2}) + (t_{ij1}^{2}) + (u_{ij1}^{2})]}
\end{cases}$$ (6.9)

然后，使用归一化矩阵和风险参数的重要性权重计算加权归一化决策矩阵。

$$\widetilde{e}_{i}^{*} = w_{j} * \widetilde{d}_{ij}^{*}$$ (6.10)

对每个第$i$个风险计算汇总比率$\widetilde{e}_{i}^{*}$。分别应用公式(6.2)或(6.3)进行求和与提取运算。

$$\widetilde{f}_{i}^{*} = \sum_{j=1}^{g} \widetilde{d}_{ij}^{*} - \sum_{j=g+1}^{n} \widetilde{d}_{ij}^{*}$$ (6.11)

其中$g = 1, 2, ..., n$表示要最大化的参数数量。然后，使用Dhurai和Karpagam[23]方法对$\widetilde{e}_i^* = (\widetilde{f}_{i1}^*, \widetilde{f}_{i2}^*, \widetilde{f}_{i3}^*, \widetilde{f}_{i4}^*, \widetilde{f}_{i5}^*, \widetilde{f}_{i6}^*)$应用去模糊化程序，如下所示：

$FRS_i = (\widetilde{f}_{i1}^* + 2\widetilde{f}_{i2}^* + \widetilde{f}_{i3}^* + \widetilde{f}_{i4}^* + 2\widetilde{f}_{i5}^* + f_{i6}^*)/4$ (6.12)

其中$FRS_i$表示第$i$个风险的最佳去模糊化值。因此，具有较高FRS值的风险被排名在更高的位置。

#### 6.2.2 模糊参考点

模糊参考点方法使用模糊比率系统计算。根据公式(6.10)获得最大目标参考点$\widetilde{M}_r$。参考点的第$j$个风险参数类似于第$j$个准则$\widetilde{e}_i^+$的模糊最大值或最小值，其中

$$
\begin{cases} 
\widetilde{e}_i^+ = (\max p_{ij}^*, \max q_{ij}^*, \max r_{ij}^*, \max s_{ij}^*, \max t_{ij}^*, \max u_{ij}^*), j \le g; \\
\widetilde{e}_i^+ = (\min p_{ij}^*, \min q_{ij}^*, \min r_{ij}^*, \min s_{ij}^*, \min t_{ij}^*, \min u_{ij}^*)j > g.
\end{cases}
$$

然后，使用公式(6.6)计算所有风险和参数的最大目标点与加权归一化矩阵之间的距离。应用切比雪夫最小-最大度量获得最终排名。

$$\min_i \left( \max_i \left| \widetilde{M}_r - \widetilde{e}_i^* \right| \right)$$

#### 6.2.3 模糊完全乘积形式

使用公式(6.5)，第$i$个风险的整体效用可以表示为无量纲数：

$\widetilde{U}_i^* = \widetilde{A}_i / \widetilde{B}_i$

其中$\widetilde{A}_i = (A_{i1}, A_{i2}, A_{i3}, A_{i4}, A_{i5}, A_{i6}) = \prod_{j=1}^g d_{ij}, i = 1, 2, \dots, m$表示第$i$个风险要最大化的参数元素，其中$g = 1, \dots, n$是要最大化的参数数量，而$\widetilde{B}_i = (B_{i1}, B_{i2}, B_{i3}, B_{i4}, B_{i5}, B_{i6}) = \prod_{j=1}^g d_{ij}, i = 1, 2, \dots, m$表示第$i$个风险要最小化的参数元素，其中$n - g$是要最小化的参数数量。



### 6.3 案例研究

为验证所提方法的适用性，对水泥厂生料磨的职业风险评估进行了案例研究。以下小节将详细阐述基于Fine-Kinney方法的HFMULTIMOORA的实施过程。

**图 6.1** 所提方法的主要步骤

要被最小化。然后，对模糊效用进行解模糊化处理，用于风险排序。

在模糊**MULTIMOORA**的最后一步，我们使用了倒数排序法。它考虑了每个备选方案在模糊比率系统$(r(y_i))$、模糊参考点$(r(z_i))$和模糊全乘形式$(r(U_i))$排序中的位置。得分计算公式[24]如下：

$$RPM(H_i) = 1/\left(\frac{1}{r(y_i)} + \frac{1}{r(z_i)} + \frac{1}{r(U_i)}\right)$$

最关键的风险是根据排序位置法确定的，该方法具有最小的倒数排序值。

所提方法的主要步骤如图6.1所示。整个研究包含两个主要步骤及其子步骤。第一步是在HFNs下实施MULTIMOORA。第二步是关于使用优势理论对所提方法与经典Fine-Kinney方法和HFMULTIMOORA进行比较。

**表 6.1** 观测的水泥厂生料磨中的危险源列表\*

| 危险源 | 活动区域 | 危险识别 | 相关风险定义 |
| :--- | :--- | :--- | :--- |
| H1 | 取料机远离汽车油液并靠近 | 机械部件的旋转移动部件 | 受伤、卡住、挤压、死亡 |
| H2 | 清洁靠近斗部右侧的前端取料机 | 机械部件的旋转移动部件 | 受伤、卡住、挤压、死亡 |
| H3 | | 地板湿滑，工作区域不足且不规则 | 运行中断、跌倒、受伤和肢体损失 |
| H4 | | 人机工程学不合理的设备/移动 | 受伤、关节和肌肉疾病 |
| H5 | 清洁取料机溜槽 | 高处坠落 | 受伤 |
| H6 | | 人机工程学不合理的设备/移动 | 受伤、关节和肌肉疾病 |
| H7 | | 地板湿滑，工作区域不足且不规则 | 运行中断、跌倒、受伤和肢体损失 |
| H8 | | 手动处理、提升、放置、装载、用力 | 关节和腰部不适、挤压和碾压 |
| H9 | 清洁皮带辊和皮带下方 | 机械部件的旋转移动部件 | 受伤、卡住、挤压、死亡 |
| H10 | | 地板湿滑，工作区域不足且不规则 | 跌倒和受伤 |
| H11 | | 人机工程学不合理的设备/移动 | 受伤、关节和肌肉疾病 |
| H12 | | 高处坠落 | 受伤 |
| H13 | | 固定和移动梯子 | 跌倒、绊倒和受伤 |
| H14 | | 巡视时注意力不集中 | 受伤、肢体损失和死亡 |
| H15 | 清洁皮带辊和皮带下方 | 机械部件的旋转移动部件 | 受伤、卡住、挤压、手脚被夹、肢体损失 |
| H16 | | 地板湿滑，工作区域不足且不规则 | 跌倒和受伤 |
| H17 | | 人机工程学不合理的设备/移动 | 受伤、关节和肌肉疾病 |
| H18 | | 高处坠落 | 受伤 |
| H19 | | 固定和移动梯子 | 跌倒、绊倒和受伤 |
| H20 | | 巡视时注意力不集中 | 受伤、肢体损失和死亡 |
| H21 | 清洁皮带辊和皮带下方 | 机械部件的旋转移动部件 | 受伤、卡住、挤压、手脚被夹、肢体损失 |
| H22 | | 地板湿滑，工作区域不足且不规则 | 跌倒和受伤 |
| H23 | | 人机工程学不合理的设备/移动 | 受伤、关节和肌肉疾病 |
| H24 | | 高处坠落 | 受伤 |
| H25 | | 巡视时注意力不集中 | 受伤和肢体损失 |
| H26 | | 固定和移动梯子 | 跌倒、绊倒和受伤 |

> \*转载自参考文献 [25]，版权所有 2005，经 Çimento Endüstrisi İşverenleri Sendikası (ÇEİS) 许可

#### 6.3.1 应用结果

在此案例研究中，根据Fine-Kinney的三个参数，对所识别出的二十六个危险源及其相关风险进行了评估。以“H”标识的危险源改编自参考文献[25]。表6.1列出了由职业健康安全专家在所观测的水泥厂生料磨中定义的主要危险源和风险。

在所提方法的第一步中，构建了所有危险源相对于Fine-Kinney三个参数的决策矩阵。决策矩阵根据公式(6.7)构建。此过程使用了表6.2所示的语言变量及其六角模糊数。详细的决策矩阵见表6.3。

然后，应用公式(6.9)进行归一化处理，结果见表6.4。接着，使用归一化矩阵和风险参数的重要性权重计算加权归一化决策矩阵。概率、暴露和后果三个参数的重要性权重分别为0.2890、0.2930和0.4180。这些参数的权重来源于参考文献[26]。

**表 6.2** 语言术语及其对应的六角模糊数

| 语言变量 | 六角模糊数 |
| :--- | :--- |
| 很低 (VL) | (1, 3, 5, 7, 9, 11) |
| 低 (L) | (2, 4, 6, 8, 10, 12) |
| 中低 (ML) | (3, 5, 7, 9, 11, 13) |
| 中高 (MH) | (5, 7, 9, 11, 13, 15) |
| 高 (H) | (6, 8, 10, 12, 14, 16) |
| 很高 (VH) | (7, 9, 11, 13, 15, 17) |

**表 6.3** 基于Fine-Kinney风险参数的六角模糊决策矩阵

| | 概率 | 暴露 | 后果 |
|---|---|---|---|
| H1 | (1, 3, 5, 7, 9, 11) | (2, 4, 6, 8, 10, 12) | (6, 8, 10, 12, 14, 16) |
| H2 | (2, 4, 6, 8, 10, 12) | (6, 8, 10, 12, 14, 16) | (6, 8, 10, 12, 14, 16) |
| H3 | (2, 4, 6, 8, 10, 12) | (5, 7, 9, 11, 13, 15) | (6, 8, 10, 12, 14, 16) |
| H4 | (3, 5, 7, 9, 11, 13) | (6, 8, 10, 12, 14, 16) | (1, 3, 5, 7, 9, 11) |
| H5 | (3, 5, 7, 9, 11, 13) | (5, 7, 9, 11, 13, 15) | (3, 5, 7, 9, 11, 13) |
| H6 | (5, 7, 9, 11, 13, 15) | (6, 8, 10, 12, 14, 16) | (1, 3, 5, 7, 9, 11) |
| H7 | (2, 4, 6, 8, 10, 12) | (6, 8, 10, 12, 14, 16) | (3, 5, 7, 9, 11, 13) |
| H8 | (3, 5, 7, 9, 11, 13) | (6, 8, 10, 12, 14, 16) | (1, 3, 5, 7, 9, 11) |
| H9 | (2, 4, 6, 8, 10, 12) | (2, 4, 6, 8, 10, 12) | (6, 8, 10, 12, 14, 16) |
| H10 | (3, 5, 7, 9, 11, 13) | (6, 8, 10, 12, 14, 16) | (2, 4, 6, 8, 10, 12) |
| H11 | (5, 7, 9, 11, 13, 15) | (5, 7, 9, 11, 13, 15) | (2, 4, 6, 8, 10, 12) |
| H12 | (2, 4, 6, 8, 10, 12) | (5, 7, 9, 11, 13, 15) | (1, 3, 5, 7, 9, 11) |
| H13 | (3, 5, 7, 9, 11, 13) | (5, 7, 9, 11, 13, 15) | (2, 4, 6, 8, 10, 12) |
| H14 | (2, 4, 6, 8, 10, 12) | (6, 8, 10, 12, 14, 16) | (6, 8, 10, 12, 14, 16) |
| H15 | (2, 4, 6, 8, 10, 12) | (2, 4, 6, 8, 10, 12) | (6, 8, 10, 12, 14, 16) |
| H16 | (3, 5, 7, 9, 11, 13) | (6, 8, 10, 12, 14, 16) | (2, 4, 6, 8, 10, 12) |
| H17 | (5, 7, 9, 11, 13, 15) | (5, 7, 9, 11, 13, 15) | (2, 4, 6, 8, 10, 12) |
| H18 | (2, 4, 6, 8, 10, 12) | (5, 7, 9, 11, 13, 15) | (1, 3, 5, 7, 9, 11) |
| H19 | (3, 5, 7, 9, 11, 13) | (5, 7, 9, 11, 13, 15) | (2, 4, 6, 8, 10, 12) |
| H20 | (2, 4, 6, 8, 10, 12) | (6, 8, 10, 12, 14, 16) | (6, 8, 10, 12, 14, 16) |
| H21 | (2, 4, 6, 8, 10, 12) | (2, 4, 6, 8, 10, 12) | (6, 8, 10, 12, 14, 16) |
| H22 | (3, 5, 7, 9, 11, 13) | (6, 8, 10, 12, 14, 16) | (2, 4, 6, 8, 10, 12) |
| H23 | (5, 7, 9, 11, 13, 15) | (5, 7, 9, 11, 13, 15) | (2, 4, 6, 8, 10, 12) |
| H24 | (2, 4, 6, 8, 10, 12) | (5, 7, 9, 11, 13, 15) | (1, 3, 5, 7, 9, 11) |
| H25 | (2, 4, 6, 8, 10, 12) | (6, 8, 10, 12, 14, 16) | (6, 8, 10, 12, 14, 16) |
| H26 | (3, 5, 7, 9, 11, 13) | (5, 7, 9, 11, 13, 15) | (2, 4, 6, 8, 10, 12) |

**表 6.4** 归一化决策矩阵

| | 概率 | 暴露 | 后果 |
|---|---|---|---|
| H1 | (0.0018, 0.0055, 0.0092, 0.0129, 0.0166, 0.0203) | (0.003, 0.006, 0.0089, 0.0119, 0.0149, 0.0179) | (0.0105, 0.014, 0.0176, 0.0211, 0.0246, 0.0281) |
| H2 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0105, 0.014, 0.0176, 0.0211, 0.0246, 0.0281) |
| H3 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0105, 0.014, 0.0176, 0.0211, 0.0246, 0.0281) |
| H4 | (0.0055, 0.0092, 0.0129, 0.0166, 0.0203, 0.024) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0018, 0.0053, 0.0088, 0.0123, 0.0158, 0.0193) |

（续表）



## 6 基于Fine–Kinney的六边形职业风险评估 …

表 6.4（续）

| | 概率 | 暴露 | 后果 |
|---|---|---|---|
| H5 | (0.0055, 0.0092, 0.0129, 0.0166, 0.0203, 0.024) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0053, 0.0088, 0.0123, 0.0158, 0.0193, 0.0228) |
| H6 | (0.0092, 0.0129, 0.0166, 0.0203, 0.024, 0.0277) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0018, 0.0053, 0.0088, 0.0123, 0.0158, 0.0193) |
| H7 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0053, 0.0088, 0.0123, 0.0158, 0.0193, 0.0228) |
| H8 | (0.0055, 0.0092, 0.0129, 0.0166, 0.0203, 0.024) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0018, 0.0053, 0.0088, 0.0123, 0.0158, 0.0193) |
| H9 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.003, 0.006, 0.0089, 0.0119, 0.0149, 0.0179) | (0.0105, 0.014, 0.0176, 0.0211, 0.0246, 0.0281) |
| H10 | (0.0055, 0.0092, 0.0129, 0.0166, 0.0203, 0.024) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0035, 0.007, 0.0105, 0.014, 0.0176, 0.0211) |
| H11 | (0.0092, 0.0129, 0.0166, 0.0203, 0.024, 0.0277) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0035, 0.007, 0.0105, 0.014, 0.0176, 0.0211) |
| H12 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0018, 0.0053, 0.0088, 0.0123, 0.0158, 0.0193) |
| H13 | (0.0055, 0.0092, 0.0129, 0.0166, 0.0203, 0.024) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0035, 0.007, 0.0105, 0.014, 0.0176, 0.0211) |
| H14 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0105, 0.014, 0.0176, 0.0211, 0.0246, 0.0281) |
| H15 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.003, 0.006, 0.0089, 0.0119, 0.0149, 0.0179) | (0.0105, 0.014, 0.0176, 0.0211, 0.0246, 0.0281) |
| H16 | (0.0055, 0.0092, 0.0129, 0.0166, 0.0203, 0.024) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0035, 0.007, 0.0105, 0.014, 0.0176, 0.0211) |
| H17 | (0.0092, 0.0129, 0.0166, 0.0203, 0.024, 0.0277) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0035, 0.007, 0.0105, 0.014, 0.0176, 0.0211) |
| H18 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0018, 0.0053, 0.0088, 0.0123, 0.0158, 0.0193) |
| H19 | (0.0055, 0.0092, 0.0129, 0.0166, 0.0203, 0.024) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0035, 0.007, 0.0105, 0.014, 0.0176, 0.0211) |
| H20 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0105, 0.014, 0.0176, 0.0211, 0.0246, 0.0281) |
| H21 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.003, 0.006, 0.0089, 0.0119, 0.0149, 0.0179) | (0.0105, 0.014, 0.0176, 0.0211, 0.0246, 0.0281) |
| H22 | (0.0055, 0.0092, 0.0129, 0.0166, 0.0203, 0.024) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0035, 0.007, 0.0105, 0.014, 0.0176, 0.0211) |
| H23 | (0.0092, 0.0129, 0.0166, 0.0203, 0.024, 0.0277) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0035, 0.007, 0.0105, 0.014, 0.0176, 0.0211) |
| H24 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0018, 0.0053, 0.0088, 0.0123, 0.0158, 0.0193) |
| H25 | (0.0037, 0.0074, 0.0111, 0.0148, 0.0185, 0.0222) | (0.0089, 0.0119, 0.0149, 0.0179, 0.0209, 0.0238) | (0.0105, 0.014, 0.0176, 0.0211, 0.0246, 0.0281) |
| H26 | (0.0055, 0.0092, 0.0129, 0.0166, 0.0203, 0.024) | (0.0074, 0.0104, 0.0134, 0.0164, 0.0194, 0.0223) | (0.0035, 0.007, 0.0105, 0.014, 0.0176, 0.0211) |

然后，根据模糊比率系统（$FRS_i$）获得危害的排名。模糊比率系统的值及其排名见表 6.5。

下一步，使用模糊比率系统计算模糊参考点法。模糊参考点的值及其危害排名见表 6.6。

**表 6.5 模糊比率系统的结果**

| H$i$ | $FRS_i$ | 排名 | H$i$ | $FRS_i$ | 排名 |
|---|---|---|---|---|---|
| H1 | 0.0287 | 8 | H14 | 0.0332 | 1 |
| H2 | 0.0332 | 1 | H15 | 0.0297 | 3 |
| H3 | 0.0323 | 2 | H16 | 0.0284 | 9 |
| H4 | 0.0269 | 11 | H17 | 0.0297 | 4 |
| H5 | 0.0290 | 6 | H18 | 0.0250 | 12 |
| H6 | 0.0291 | 5 | H19 | 0.0275 | 10 |
| H7 | 0.0288 | 7 | H20 | 0.0332 | 1 |
| H8 | 0.0269 | 11 | H21 | 0.0297 | 3 |
| H9 | 0.0297 | 3 | H22 | 0.0284 | 9 |
| H10 | 0.0284 | 9 | H23 | 0.0297 | 4 |
| H11 | 0.0297 | 4 | H24 | 0.0250 | 12 |
| H12 | 0.0250 | 12 | H25 | 0.0332 | 1 |
| H13 | 0.0275 | 10 | H26 | 0.0275 | 10 |

**表 6.6 模糊参考点的结果**

| H$i$ | $r(z_i)$ | 排名 | H$i$ | $r(z_i)$ | 排名 |
|---|---|---|---|---|---|
| H1 | 0.00214 | 3 | H14 | 0.00160 | 1 |
| H2 | 0.00160 | 1 | H15 | 0.00175 | 2 |
| H3 | 0.00160 | 1 | H16 | 0.00293 | 5 |
| H4 | 0.00367 | 6 | H17 | 0.00293 | 5 |
| H5 | 0.00220 | 4 | H18 | 0.00367 | 6 |
| H6 | 0.00367 | 6 | H19 | 0.00293 | 5 |
| H7 | 0.00220 | 4 | H20 | 0.00160 | 1 |
| H8 | 0.00367 | 6 | H21 | 0.00175 | 2 |
| H9 | 0.00175 | 2 | H22 | 0.00293 | 5 |
| H10 | 0.00293 | 5 | H23 | 0.00293 | 5 |
| H11 | 0.00293 | 5 | H24 | 0.00367 | 6 |
| H12 | 0.00367 | 6 | H25 | 0.00160 | 1 |
| H13 | 0.00293 | 5 | H26 | 0.00293 | 5 |

然后，使用归一化决策矩阵计算模糊全乘法形式。模糊全乘法形式的值及其危害排名见表 6.7。

我们在模糊MULTIMOORA的最后一步使用了倒数排名法。它考虑了每个备选方案在模糊比率系统、模糊参考点和模糊全乘法形式排名中的位置。倒数排名法的结果见表 6.8。

**表 6.7 模糊全乘法形式的结果**

| | $(r(U_i))$ | 排名 | | $(r(U_i))$ | 排名 |
|---|---|---|---|---|---|
| H1 | 7.01E–06 | 10 | H14 | 1.1266E–05 | 1 |
| H2 | 1.13E–05 | 1 | H15 | 7.86495E–06 | 8 |
| H3 | 1.04E–05 | 2 | H16 | 8.71522E–06 | 6 |
| H4 | 7.76E–06 | 9 | H17 | 9.63312E–06 | 3 |
| H5 | 8.95E–06 | 5 | H18 | 6.5026E–06 | 11 |
| H6 | 9.25E–06 | 4 | H19 | 8.06786E–06 | 7 |
| H7 | 8.72E–06 | 6 | H20 | 1.1266E–05 | 1 |
| H8 | 7.76E–06 | 9 | H21 | 7.86495E–06 | 8 |
| H9 | 7.86E–06 | 8 | H22 | 8.71522E–06 | 6 |
| H10 | 8.72E–06 | 6 | H23 | 9.63312E–06 | 3 |
| H11 | 9.63E–06 | 3 | H24 | 6.5026E–06 | 11 |
| H12 | 6.5E–06 | 11 | H25 | 1.1266E–05 | 1 |
| H13 | 8.07E–06 | 7 | H26 | 8.06786E–06 | 7 |

**表 6.8 倒数排名法的结果**

| | RPA(i) | 排名 | | RPA(i) | 排名 |
|---|---|---|---|---|---|
| H1 | 1.791 | 7 | H14 | 0.333 | 1 |
| H2 | 0.333 | 1 | H15 | 1.043 | 3 |
| H3 | 0.500 | 2 | H16 | 2.093 | 8 |
| H4 | 2.712 | 10 | H17 | 1.277 | 4 |
| H5 | 1.622 | 5 | H18 | 2.933 | 11 |
| H6 | 1.622 | 5 | H19 | 2.258 | 9 |
| H7 | 1.787 | 6 | H20 | 0.333 | 1 |
| H8 | 2.712 | 10 | H21 | 1.043 | 3 |
| H9 | 1.043 | 3 | H22 | 2.093 | 8 |
| H10 | 2.093 | 8 | H23 | 1.277 | 4 |
| H11 | 1.277 | 4 | H24 | 2.933 | 11 |
| H12 | 2.933 | 11 | H25 | 0.333 | 1 |
| H13 | 2.258 | 9 | H26 | 2.258 | 9 |

6.3 案例研究 103

![图 6.2 每个危害的最终HFMULTIMOORA分数和排名](img/0bf375213233b9d6406aa7c2e8bb4cdf_114_0.png)

图 6.2 每个危害的最终HFMULTIMOORA分数和排名

以图形方式，26个危害的最终HFMULTIMOORA分数和排名顺序如图 6.2 所示。根据这些结果，最严重的危害是 H2、H14、H20 和 H25。

#### 6.3.2 结果验证研究

为了检验所提方法的有效性，对结果进行了比较研究。该分析是关于MULTIMOORA的排序聚合工具。原始MULTIMOORA方法中使用了优势理论，该理论基于支配、平等和传递性等原则。优势理论是MULTIMOORA中最常用的技术之一[27]。在本章中，所提方法的最终排名是使用倒数排名法获得的。倒数排名法和优势理论的结果见表 6.9。

图 6.3 和表 6.9 表明，在这两种聚合工具中，最重要的危害是 H2、H14、H20 和 H25。同时值得注意的是，根据衡量危害排名之间关联性的相关性分析，两种聚合工具之间存在显著且强烈的正相关关系。斯皮尔曼秩相关系数（RHO）值高于 0.980。经典Fine–Kinney与使用倒数排名法的HFMULTIMOORA之间的斯皮尔曼RHO为 0.935，显示出显著且强烈的正相关。另一方面，经典Fine–Kinney与使用优势理论的HFMULTIMOORA之间的斯皮尔曼RHO也显著且强烈（0.964）。



### 6.4 所提方法的Python实现

```
## 第6章
### 导入所需库
import numpy as np

### 设置初始变量
n_criteria = 3
n_hazard = 26
nf_score = 6  # 语言术语数量
nf_value = 6
criteria_weight = [0.289, 0.293, 0.418]  # P, F, S

linguistic_terms = [  # P, F, S
    ["VL", 0.2, 0.5, 1],
    ["L", 0.5, 1, 3],
    ["ML", 1, 2, 7],
    ["MH", 3, 3, 15],
    ["H", 6, 6, 40],
    ["VH", 10, 10, 100]
]

fuzzy_scores = [["VL", 1, 3, 5, 7, 9, 11],  # 差 (P)
                ["L", 2, 4, 6, 8, 10, 12],  # 较差 (MP)
                ["ML", 3, 5, 7, 9, 11, 13],  # 中等 (M)
                ["MH", 5, 7, 9, 11, 13, 15],  # 较好 (MG)
                ["H", 6, 8, 10, 12, 14, 16],  # 好 (G)
                ["VH", 7, 9, 11, 13, 15, 17]]  # 很好 (VG)
```

```
### ehe: 第一位专家的危险评估
ehe = [  # 危险ID，概率，暴露，后果
    ["H1", "VL", "L", "H"],
    ["H2", "L", "H", "H"],
    ["H3", "L", "MH", "H"],
    ["H4", "ML", "H", "VL"],
    ["H5", "ML", "MH", "ML"],
    ["H6", "MH", "H", "VL"],
    ["H7", "L", "H", "ML"],
    ["H8", "ML", "H", "VL"],
    ["H9", "L", "L", "H"],
    ["H10", "ML", "H", "L"],
    ["H11", "MH", "MH", "L"],
    ["H12", "L", "MH", "VL"],
    ["H13", "ML", "MH", "L"],
    ["H14", "L", "H", "H"],
    ["H15", "L", "L", "H"],
    ["H16", "ML", "H", "L"],
    ["H17", "MH", "MH", "L"],
    ["H18", "L", "MH", "VL"],
    ["H19", "ML", "MH", "L"],
    ["H20", "L", "H", "H"],
    ["H21", "L", "L", "H"],
    ["H22", "ML", "H", "L"],
    ["H23", "MH", "MH", "L"],
    ["H24", "L", "MH", "VL"],
    ["H25", "L", "H", "H"],
    ["H26", "ML", "MH", "L"]
]
```

```
def rank(decision_vector, direction):  # direction -1:降序, 1:升序
    order = np.zeros([len(decision_vector), 1])
    unique_val = direction * np.sort(direction * np.unique(decision_vector))
    for ix in range(0, len(unique_val)):
        order[np.argwhere(decision_vector == unique_val[ix])] = ix + 1
    return order
```

```
def print_result(order, vector):
    print('Hazard Id, Rank, Value')
    for ix in range(0, len(order)):
        print(ehe[ix][0], ', ', int(order[ix]), ', ', vector[ix])

idm = []  # 初始决策矩阵
risk_score = []

### 设置初始矩阵
for hz in ehe:
    temp_list_1 = []
    temp_list_2 = []
    for cr in range(0, n_criteria):
        ix = 0
        for fs in fuzzy_scores:
            if hz[cr + 1] == fs[0]:
                temp_list_1.append(fs[1:])
                temp_list_2.append(linguistic_terms[ix][cr + 1])
                ix += 1
    risk_score.append(np.prod(temp_list_2))
    idm.append(temp_list_1)

denominator = np.sum(np.sqrt(np.sum(np.square(idm), axis=2)), axis=0)
### ndm: 归一化决策矩阵
### wdm: 加权决策矩阵
ndm = np.zeros([n_hazard, n_criteria, nf_value], dtype=float)
wdm = np.zeros([n_hazard, n_criteria, nf_value], dtype=float)
for hz_ix in range(0, n_hazard):
    for cr_ix in range(0, n_criteria):
        for fs_ix in range(0, nf_value):
            ndm[hz_ix][cr_ix][fs_ix] = idm[hz_ix][cr_ix][fs_ix] / denominator[cr_ix]
            wdm[hz_ix][cr_ix][fs_ix] = criteria_weight[cr_ix] * ndm[hz_ix][cr_ix][fs_ix]

temp_val = [0.25, 0.5, 0.25, 0.25, 0.5, 0.25]  # [1/4, 2/4, 1/4, 1/4, 2/4, 1/4]
y = np.sum(np.sum(wdm, axis=1) * temp_val, axis=1)  # 模糊比率
X_plus = np.max(wdm, axis=0)
reference_point = np.sum(np.abs(wdm - X_plus), axis=2) / 6
z = np.max(reference_point, axis=1)
multiplicative_form = np.asarray(np.prod(ndm, axis=1))
u = np.sum(multiplicative_form * temp_val, axis=1)
order_y, order_z, order_u = rank(y, -1), rank(z, 1), rank(np.round(u, 20), -1)

RPA = 1 / (1 / order_y + 1 / order_z + 1 / order_u)

hazard_rank = rank(RPA, 1)
print_result(hazard_rank, RPA)
"""
```

危险ID, 排名, 值
H1 , 11 , [1.79104478]
H2 , 1 , [0.33333333]
H3 , 2 , [0.5]
H4 , 10 , [2.71232877]
H5 , 5 , [1.62162162]
H6 , 5 , [1.62162162]
H7 , 6 , [1.78723404]
H8 , 10 , [2.71232877]
H9 , 3 , [1.04347826]
H10 , 8 , [2.09302326]
H11 , 4 , [1.27659574]
H12 , 11 , [2.93333333]
H13 , 9 , [2.25806452]
H14 , 1 , [0.33333333]
H15 , 3 , [1.04347826]
H16 , 8 , [2.09302326]
H17 , 4 , [1.27659574]
H18 , 11 , [2.93333333]
H19 , 9 , [2.25806452]
H20 , 1 , [0.33333333]
H21 , 3 , [1.04347826]
H22 , 8 , [2.09302326]
H23 , 4 , [1.27659574]
H24 , 11 , [2.93333333]
H25 , 1 , [0.33333333]
H26 , 9 , [2.25806452]
"""

### 表6.9 基于聚合工具的危险排序结果

| 危险 | 经典Fine–Kinney方法 | HFMULTIMOORA（倒数排序法） | HFMULTIMOORA（优势理论） |
| :--- | :---: | :---: | :---: |
| H1 | 8 | 7 | 9 |
| H2 | 1 | 1 | 1 |
| H3 | 2 | 2 | 2 |
| H4 | 9 | 10 | 12 |
| H5 | 4 | 5 | 7 |
| H6 | 6 | 5 | 6 |
| H7 | 4 | 6 | 8 |
| H8 | 9 | 10 | 12 |
| H9 | 5 | 3 | 4 |
| H10 | 6 | 8 | 10 |
| H11 | 3 | 4 | 3 |
| H12 | 10 | 11 | 13 |
| H13 | 7 | 9 | 11 |
| H14 | 1 | 1 | 1 |
| H15 | 5 | 3 | 4 |
| H16 | 6 | 8 | 10 |
| H17 | 3 | 4 | 3 |
| H18 | 10 | 11 | 13 |
| H19 | 7 | 9 | 11 |
| H20 | 1 | 1 | 1 |
| H21 | 5 | 3 | 5 |
| H22 | 6 | 8 | 10 |
| H23 | 3 | 4 | 3 |
| H24 | 10 | 11 | 13 |
| H25 | 1 | 1 | 1 |
| H26 | 7 | 9 | 11 |

### 图6.3 聚合工具的结果

### 参考文献

1.  Rajarajeswari, P., Sudha, A. S., & Karthika, R. (2013). 一种新的六边形模糊数运算。*国际模糊逻辑系统杂志, 3*(3), 15–26.
2.  Dinagar, D. S., & Narayanan, U. H. (2016). 关于六边形模糊数矩阵的行列式。*国际数学及其应用杂志, 4*(4), 357–363.
3.  Rajarajeswari, P., & Sudha, A. S. (2014). 使用秩、众数、散度和展度对广义六边形模糊数进行排序。*IOSR数学杂志, 10*(3), 15–22.
4.  Chakraborty, A., Maity, S., Jain, S., Mondal, S. P., & Alam, S. (2020). 六边形模糊数及其独特表示、排序、去模糊化技术及其在生产库存管理问题中的应用。*粒度计算, 1*, 1–15.
5.  Deshmukh, M. C., Ghadle, K. P., & Jadhav, O. S. (2020). 具有对称HFN的全模糊LPP的最优解。见 *工程与技术中的计算* (第387–395页). 新加坡: Springer.
6.  Parveen, N., & Kamble, P. N. (2020). 使用六边形模糊数和模糊TOPSIS方法的决策问题。见 *工程与技术中的计算* (第421–430页). 新加坡: Springer.
7.  Brauers, W. K., & Zavadskas, E. K. (2006). MOORA方法及其在过渡经济私有化中的应用。*控制与控制论, 35*, 445–469.
8.  Hafezalkotob, A., Hafezalkotob, A., Liao, H., & Herrera, F. (2019). 多准则决策的MULTIMOORA方法概述：理论、发展、应用与挑战。*信息融合, 51*, 145–177.
9.  Deliktas, D., & Ustun, O. (2017). 基于模糊MULTIMOORA和多选择目标规划的学生选择与分配方法论。*国际运筹学汇刊, 24*(5), 1173–1195.
10. Mavi, R. K., Goh, M., & Zarbakhshnia, N. (2017). 使用模糊SWARA和模糊MOORA在塑料行业中选择可持续的第三方逆向物流供应商。*国际高级制造技术杂志, 91*(5–8), 2401–2418.
11. Baležentis, A., Baležentis, T., & Brauers, W. K. (2012). 基于词计算和模糊MULTIMOORA的人员选择。*专家系统应用, 39*(9), 7961–7967.
12. Baležentis, T., & Zeng, S. (2013). 基于区间值模糊数的群多准则决策：MULTIMOORA方法的扩展。*专家系统应用, 40*(2), 543–550.
13. Stanujkic, D., Zavadskas, E. K., Smarandache, F., Brauers, W. K., & Karabasevic, D. (2017). MULTIMOORA方法的中智扩展。*信息学, 28*(1), 181–192.
14. Dorfeshan, Y., Mousavi, S. M., Mohagheghi, V., & Vahdani, B. (2018). 基于MULTIMOORA、MOOSRA和TOPSIS方法的新型区间型二型模糊决策方法选择项目关键路径。*计算机与工业工程, 120*, 160–178.
15. Liu, H. C., You, J. X., Lu, C., & Shan, M. M. (2014). 区间二元组语言MULTIMOORA方法在医疗废物处理技术评估和选择中的应用。*废物管理, 34*(11), 2355–2364.
16. Gou, X., Liao, H., Xu, Z., & Herrera, F. (2017). 双层犹豫模糊语言术语集和MULTIMOORA方法：以评估雾霾控制措施实施状况为例。*信息融合, 38*, 22–34.
17. Liao, H., Qin, R., Gao, C., Wu, X., Hafezalkotob, A., & Herrera, F. (2019). Score-HeDLiSF：一种基于犹豫度和语言尺度函数的犹豫模糊语言术语集评分函数：在不平衡犹豫模糊语言MULTIMOORA中的应用。*信息融合, 48*, 39–54.
18. Zhang, C., Chen, C., Streimikiene, D., & Balezentis, T. (2019). 用于储能技术多准则评估的直觉模糊MULTI-MOORA方法。*应用软计算, 79*, 410–423.
19. Mete, S. (2019). 在毕达哥拉斯模糊环境下，使用基于FMEA的AHP-MOORA集成方法评估管道建设中的职业风险。*人类与生态风险评估：国际杂志, 25*(7), 1645–1660.



## 第7章
基于Fine–Kinney的单值中智TOPSIS职业风险评估

**摘要** 中智集最初由Smarandache提出（新墨西哥大学首届国际中智学、中智逻辑、集、概率与统计会议，美国新墨西哥州加洛普市，第338–353页，2002 [1]）。这些集合比经典模糊集理论更能反映现实世界问题中的不确定性和模糊性。它考虑了三种决策情境，称为不确定度、真度和假度。在Zadeh的传统模糊集理论中，仅有隶属度函数表示模糊程度。然而，在中智环境中，它考虑了三种隶属度函数。与直觉模糊集不同，它考虑了不确定度。在本章中，我们应用中智集的一种特殊形式——单值中智集（SVNs），结合基于相似度的理想解排序技术（TOPSIS），在Fine–Kinney职业风险评估概念下进行评估。由于单纯的TOPSIS无法处理现实世界问题中通常存在的不精确和模糊信息，我们采用了SVN与TOPSIS的集成方法。为了展示该新方法的适用性，提供了一个风力涡轮机运行时风险评估的案例研究。进行了与一些类似方法的比较分析，以及通过改变Fine–Kinney参数权重进行的敏感性分析。最后，执行了所提方法的Python实现，以期对未来的相关人员有用。

#### 7.1 中智集与TOPSIS

在这一部分，在解释所提方法之前，我们先给出关于中智集，更具体地说是单值中智集的一些预备知识。然后，详细给出单值中智理想解排序技术（SVNTOPSIS）的算法。

##### 7.1.1 单值中智集概览

单值中智集是中智集的一个特定版本。这里提供一些定义、运算以及两个单值中智集之间的距离测量 [1–4]。

**定义1** 单值中智集由三个不同的隶属度函数表示如下 [2–4]：

- 真隶属度函数 $T_{\tilde{n}}(x)$，
- 不确定隶属度函数 $I_{\tilde{n}}(x)$，以及
- 假隶属度函数 $F_{\tilde{n}}(x)$。对于所有 $x$，$T_{\tilde{n}}(x)$, $I_{\tilde{n}}(x)$, $F_{\tilde{n}}(x)\in[0, 1]$。

对于单值中智集的三个隶属度函数之和，对于所有 $x$，关系式 $0 \leq T_{\tilde{n}}(x) + I_{\tilde{n}}(x) + F_{\tilde{n}}(x) \leq 3$ 成立。

**定义2** 两个单值中智集之间的数学运算定义如下 [2–4]

设 $\tilde{n} = \langle T_{\tilde{n}}(x), I_{\tilde{n}}(x), F_{\tilde{n}}(x)\rangle$ 和 $\tilde{s} = \langle T_{\tilde{s}}(x), I_{\tilde{s}}(x), F_{\tilde{s}}(x)\rangle$ 为两个单值中智集。加法、乘法、并集和交集运算可按公式(7.1–7.4)计算。

$\tilde{n} \oplus \tilde{s} = \langle T_{\tilde{n}}(x) + T_{\tilde{s}}(x) - T_{\tilde{n}}(x) * T_{\tilde{s}}(x), I_{\tilde{n}}(x) * I_{\tilde{s}}(x), F_{\tilde{s}}(x) * F_{\tilde{s}}(x)\rangle$ 对于所有 $x$  (7.1)

$\tilde{n} \otimes \tilde{s} = \langle T_{\tilde{n}}(x) * T_{\tilde{s}}(x), I_{\tilde{n}}(x) + I_{\tilde{s}}(x) - I_{\tilde{n}}(x) * I_{\tilde{s}}(x), F_{\tilde{n}}(x) + F_{\tilde{s}}(x) - F_{\tilde{n}}(x) * F_{\tilde{s}}(x)\rangle$  (7.2)

$\tilde{n} \cup \tilde{s} = \langle \max(T_{\tilde{n}}(x), T_{\tilde{s}}(x)), \min(I_{\tilde{n}}(x), I_{\tilde{s}}(x)), \min(F_{\tilde{n}}(x), F_{\tilde{s}}(x))\rangle$ 对于所有 $x$  (7.3)

$\tilde{n} \cap \tilde{s} = \langle \min(T_{\tilde{n}}(x), T_{\tilde{s}}(x)), \max(I_{\tilde{n}}(x), I_{\tilde{s}}(x)), \max(F_{\tilde{n}}(x), F_{\tilde{s}}(x))\rangle$ 对于所有 $x$  (7.4)

**定义3** 两个单值中智集之间的欧几里得距离计算如下 [2–4]：

设 $\tilde{n} = \{(x_1|\langle T_{\tilde{n}}(x_1), I_{\tilde{n}}(x_1), F_{\tilde{n}}(x_1)\rangle), \dots, (x_m|\langle T_{\tilde{n}}(x_m), I_{\tilde{n}}(x_m), F_{\tilde{n}}(x_m)\rangle)\}$ 和 $\tilde{s} = \{(x_1|\langle T_{\tilde{s}}(x_1), I_{\tilde{s}}(x_1), F_{\tilde{s}}(x_1)\rangle), \dots, (x_m|\langle T_{\tilde{s}}(x_m), I_{\tilde{s}}(x_m), F_{\tilde{s}}(x_m)\rangle)\}$ 为两个单值中智集，其中 $x_i \in X(i=1, 2, \dots, m)$。这两个集合之间的欧几里得距离和归一化欧几里得距离按公式(7.5–7.6)计算。

$d_{\text{Eucl}}(\tilde{n}, \tilde{s}) = \sqrt{\sum_{i=1}^{m} \{(T_{\tilde{n}}(x_i) - T_{\tilde{s}}(x_i))^2 + (I_{\tilde{n}}(x_i) - I_{\tilde{s}}(x_i))^2 + (F_{\tilde{n}}(x_i) - F_{\tilde{s}}(x_i))^2\}}$  (7.5)

$$distance\_normalized\_Eucl(\vec{n}, \vec{s}) = \sqrt{\frac{1}{3m} * \sum_{i=1}^{m} ((T_{\vec{n}}(x_i) - T_{\vec{s}}(x_i))^2 + (I_{\vec{n}}(x_i) - I_{\vec{s}}(x_i))^2 + (F_{\vec{n}}(x_i) - F_{\vec{s}}(x_i))^2)} \quad (7.6)$$

##### 7.1.2 TOPSIS方法

基础TOPSIS的程序步骤最初由 [5] 提出，总结如下：

1. 确定问题的主要目标，并构建一个包含标准、备选方案以及根据标准衡量的备选方案性能的决策矩阵，
2. 对步骤1提供的决策矩阵进行归一化，
3. 使用之前通过单独方法获得的标准权重矩阵，构建加权归一化决策矩阵，
4. 定义理想解和负理想解，
5. 计算到理想解和负理想解的距离，
6. 计算备选方案相对于理想解的相对距离，以及
7. 按降序对备选方案进行排序。

#### 7.2 提出的基于Fine–Kinney的方法（使用SVNTOPSIS）

基础TOPSIS方法已与模糊集及其扩展（如三角模糊集 [6]、区间值模糊集 [7]、中智集 [2]、区间二型模糊集 [8, 9]、犹豫模糊集 [10]、直觉模糊集 [11] 和毕达哥拉斯模糊集 [12–18]）进行了集成。SVNTOPSIS的详细程序流程如下：

步骤1：第一步在单值中智环境下生成决策矩阵 [2]。它表示为 $D_{\vec{n}} = \left(d^s_{ij}\right)_{m \times n} = \langle T_{ij}, I_{ij}, F_{ij}\rangle_{m \times n}$。其矩阵表示如公式(7.7)所示。

$$ \begin{array}{ccccc} & C_1 & C_2 & \dots & C_n \\ A_1 & \langle T_{11}, I_{11}, F_{11}\rangle & \langle T_{12}, I_{12}, F_{12}\rangle & \dots & \langle T_{1n}, I_{1n}, F_{1n}\rangle \\ A_2 & \langle T_{21}, I_{21}, F_{21}\rangle & \langle T_{22}, I_{22}, F_{22}\rangle & \dots & \langle T_{2n}, I_{2n}, F_{2n}\rangle \\ \dots & \dots & \dots & \dots & \dots \\ A_m & \langle T_{m1}, I_{m1}, F_{m1}\rangle & \langle T_{m2}, I_{m2}, F_{m2}\rangle & \dots & \langle T_{mn}, I_{mn}, F_{mn}\rangle \end{array} \quad (7.7)$$

20. Liang, D., Darko, A. P., & Zeng, J. (2019). 基于区间值毕达哥拉斯模糊幂平均的MULTIMOORA方法用于多准则决策。 *Journal of Experimental & Theoretical Artificial Intelligence*, 1–30.

21. Büyüközkan, G., & Göçer, F. (2017, June). 基于区间值直觉模糊数的数字供应链中群体决策MOORA方法扩展。 In *2017第17届国际模糊系统协会世界大会暨第9届软计算与智能系统国际会议 (IFSA-SCIS)* (pp. 1–6). IEEE.

22. Baležentis, T., & Baležentis, A. (2014). 多准则决策方法MULTIMOORA的开发与应用综述。 *Journal of Multi-Criteria Decision Analysis*, 21(3–4), 209–222.

23. Dhurai, K., & Karpagam, A. (2016). 求解全模糊线性规划问题的三角模糊数新枢轴运算。 *International Journal of Applied Mathematical Sciences*, 9(1), 41–46.

24. Altuntas, S., Dereli, T. & Yilmaz, M. K. (2015). 挖掘机技术评估：基于数据融合的MULTIMOORA方法应用。 *Journal of Civil Engineering and Management*, 21(8), 977–997.

25. Şardan, H. S. (2005). 职业健康与安全中的新形态；风险评估与OHSAS 18001。 水泥制造商雇主联盟。

26. Gul, M., Guven, B., & Guneri, A. F. (2018). 使用FAHP-FVIKOR集成的新型基于Fine-Kinney的风险评估框架。 *Journal of Loss Prevention in the Process Industries*, 53, 3–16.

27. Brauers, W. K. M., & Zavadskas, E. K. (2012). MULTIMOORA的稳健性：一种多目标优化方法。 *Informatica*, 23(1), 1–25.



此处，$\langle T_{ij}, I_{ij}, F_{ij} \rangle_{m \times n}$ 表示根据准则 $C_j$ ($i = 1, 2, \dots, m$ 且 $j = 1, 2, \dots, n$) 对备选方案 $A_i$ 的真实度、不确定度和虚假度隶属值。

**步骤2：** 第二步涉及决策者（OHS专家）权重的确定。设 $E_k = T_k, I_k, F_k$ 为第 $k$ 位OHS专家评价的中智数。该OHS专家的权重可通过式 (7.8) [2] 计算：

$$ w_k (\text{第} k \text{位OHS专家的权重}) = \frac{1 - \sqrt{\left[ (1 - T_k(x)^2) + (I_k(x)^2) + (F_k(x)^2) \right] / 3}}{\sum_{k=1}^{p} \left( 1 - \sqrt{\frac{[(1-T_k(x))^2 + (I_k(x))^2 + (F_k(x))^2]}{3}} \right)} \text{ 且 } \sum_{k=1}^{p} (w_k) = 1 \quad (7.8) $$

**步骤3：** 第三步基于专家评价，在单值中智集下构建聚合决策矩阵。该矩阵通过如式 (7.9) [2] 所示的单值中智加权平均算子计算：

$$ \text{SVNWAO}_{w}(d_{ij}^1, d_{ij}^2, \dots, d_{ij}^r) = w_1 d_{ij}^1 \oplus w_2 d_{ij}^2 \oplus \dots \oplus w_k d_{ij}^r = \left\langle 1 - \prod_{p=1}^{r} (1 - T_{ij}^r)^{w_k}, \prod_{p=1}^{r} (I_{ij}^r)^{w_k}, \prod_{p=1}^{r} (F_{ij}^r)^{w_k} \right\rangle \quad (7.9) $$

**步骤4：** 在此步骤中，使用其他多准则决策方法（如AHP、BWM）或如式 (7.10) 所示的改进SVNWAO来确定准则权重。
此处 $\omega_j^1, \omega_j^2, \dots, \omega_j^r$ 指第 $k$ 位OHS专家分配给准则 $C_j$ 的中智矩阵。

$$ \text{SVNWAO}_{w}(\omega_j^1, \omega_j^2, \dots, \omega_j^r) = w_1 \omega_j^1 \oplus w_2 \omega_j^2 \oplus \dots \oplus w_k \omega_j^r = \left\langle 1 - \prod_{p=1}^{r} (1 - T_j^r)^{w_k}, \prod_{p=1}^{r} (I_j^r)^{w_k}, \prod_{p=1}^{r} (F_j^r)^{w_k} \right\rangle \quad (7.10) $$

**步骤5：** 在此步骤中，按式 (7.11) 计算聚合加权单值中智矩阵。

$$ D_n^{\omega_j} = \langle d_{ij}^{\omega_j} \rangle_{m \times n} = \left\langle T_{ij}^{\omega_j}, I_{ij}^{\omega_j}, F_{ij}^{\omega_j} \right\rangle_{m \times n} \quad (7.11) $$

**步骤6：** 此步骤涵盖相对中智正理想解（RNPIS）和相对中智负理想解（RNNIS）的确定，分别如式 (7.12–7.13) 所示。

### 7.2 基于SVNTOPSIS的Fine-Kinney改进方法

$$ \text{RNPIS}^{+}_{n} = \left[ d^{\omega +}_{1}, d^{\omega +}_{2}, \ldots, d^{\omega +}_{n} \right] \quad (7.12) $$

其中 $d^{\omega +}_{j} = \left\langle T^{\omega +}_{j}, I^{\omega +}_{j}, F^{\omega +}_{j} \right\rangle$，$j = 1, 2, \ldots, n$。

$$ d^{\omega +}_{j} = \left\{ \begin{array}{c} \left\{ \left( \max_{i} \left\{ T^{\omega i}_{ij} \mid j \in J_{1} \right\}, \left( \min_{i} \left\{ T^{\omega i}_{ij} \mid j \in J_{2} \right\} \right) \right\}, \\ \left\{ \left( \max_{i} \left\{ I^{\omega i}_{ij} \mid j \in J_{1} \right\}, \left( \min_{i} \left\{ I^{\omega i}_{ij} \mid j \in J_{2} \right\} \right) \right\} \end{array} \right\}, \\ \left\{ \left( \min_{i} \left\{ F^{\omega i}_{ij} \mid j \in J_{1} \right\}, \left( \max_{i} \left\{ F^{\omega i}_{ij} \mid j \in J_{2} \right\} \right) \right\} \right\} \right\} $$

$$ \text{RNNIS}^{-}_{n} = \left[ d^{\omega -}_{1}, d^{\omega -}_{2}, \ldots, d^{\omega -}_{n} \right] \quad (7.13) $$

其中 $d^{\omega -}_{j} = \left\langle T^{\omega -}_{j}, I^{\omega -}_{j}, F^{\omega -}_{j} \right\rangle$，$j = 1, 2, \ldots, n$。

$$ d^{\omega -}_{j} = \left\{ \begin{array}{c} \left\{ \left( \min_{i} \left\{ T^{\omega i}_{ij} \mid j \in J_{1} \right\}, \left( \max_{i} \left\{ T^{\omega i}_{ij} \mid j \in J_{2} \right\} \right) \right\}, \\ \left\{ \left( \min_{i} \left\{ I^{\omega i}_{ij} \mid j \in J_{1} \right\}, \left( \max_{i} \left\{ I^{\omega i}_{ij} \mid j \in J_{2} \right\} \right) \right\} \end{array} \right\}, \\ \left\{ \left( \max_{i} \left\{ F^{\omega i}_{ij} \mid j \in J_{1} \right\}, \left( \min_{i} \left\{ F^{\omega i}_{ij} \mid j \in J_{2} \right\} \right) \right\} \right\} \right\} $$

**步骤7：** 继第六步之后，第七步考虑确定与RNPIS和RNNIS的距离，如式 (7.14–7.15) 所示。式 (7.14) 表示与RNPIS的归一化欧几里得距离，式 (7.15) 表示与RNNIS的归一化欧几里得距离。

$$ d_{\text{Eucl}}^{+}(d^{\omega i}_{ij}, d^{\omega +}_{j}) = \sqrt{\frac{1}{3n} \sum_{j=1}^{n} \left\{ \left( T^{\omega i}_{ij} (x_{j}) - T^{\omega +}_{j} (x_{j}) \right)^{2} + \left( I^{\omega i}_{ij} (x_{j}) - I^{\omega +}_{j} (x_{j}) \right)^{2} + \left( F^{\omega i}_{ij} (x_{j}) - F^{\omega +}_{j} (x_{j}) \right)^{2} \right\}} \quad (7.14) $$

$$ d_{\text{Eucl}}^{-}(d^{\omega i}_{ij}, d^{\omega -}_{j}) = \sqrt{\frac{1}{3n} \sum_{j=1}^{n} \left\{ \left( T^{\omega i}_{ij} (x_{j}) - T^{\omega -}_{j} (x_{j}) \right)^{2} + \left( I^{\omega i}_{ij} (x_{j}) - I^{\omega -}_{j} (x_{j}) \right)^{2} + \left( F^{\omega i}_{ij} (x_{j}) - F^{\omega -}_{j} (x_{j}) \right)^{2} \right\}} \quad (7.15) $$

**步骤8：** 最后一步确定相对接近系数，如式 (7.16) 所示，以及备选方案的排序。接近系数值越高，备选方案越好。

$$ C^{*}_{i} = \frac{d_{\text{Eucl}}^{-}\left(d^{\omega i}_{ij}, d^{\omega -}_{j}\right)}{d_{\text{Eucl}}^{+}\left(d^{\omega i}_{ij}, d^{\omega +}_{j}\right) + d_{\text{Eucl}}^{-}\left(d^{\omega i}_{ij}, d^{\omega -}_{j}\right)} \quad (7.16) $$

由于中智集是经典集、模糊集和直觉模糊集的通用版本，它能很好地反映不确定性，并以其真实度、不确定度和虚假度三个隶属度在决策中阐释现实世界问题。因此，将该集与TOPSIS相结合，比模糊TOPSIS和直觉模糊TOPSIS更能处理模糊性和不确定性。本章提出了一种基于Fine-Kinney的SVNTOPSIS新方法，用于职业风险评估。

首先，一组OHS专家（三位OHS专家）确定研究目标和方法范围。然后，他们在中智环境下识别危害并确定风险参数和评价尺度。

所提方法的主要步骤如图 7.1 所示。研究包含三个主要步骤及其子步骤。第一步涉及职业风险评估的准备工作。第二步是关于OHS专家根据Fine-Kinney概念的三个风险参数对每种危害进行语言评价。对这些评价进行求和以获得平均值。然后，使用语言术语，通过SVNTOPSIS对危害进行优先排序。最后，进行一些验证测试。

### 7.3 案例研究

为展示所提方法的适用性，对运营期间风力涡轮机的职业风险评估进行了案例研究。所提Fine-Kinney方法下的SVNTOPSIS实施细节在以下小节中给出。

#### 7.3.1 应用结果

在本案例研究中，三十一种危害及其相关风险由所提方法根据Fine-Kinney的三个参数进行评估。三位具有不同风能行业经验水平的专家（E-1, E-2, E-3）进行了评估。标有“H”的危害改编自[19]。OHS专家描述的受监控风力涡轮机中最重要的危害源和风险见表 7.1。

**表 7.1** 运营期间受监控风力涡轮机的危害清单（转载自参考文献 [19]，版权归《全球环境科学与管理杂志》所有，2018年，经许可使用）

| 危害 | 危害识别 | 相关风险定义 |
| :--- | :--- | :--- |
| H1 | 储物柜 | 储物柜坠落风险 |
| H2 | 火灾 | 火灾风险 |
| H3 | 衣物柜 | 衣物柜坠落 |
| H4 | 使用楼梯 | 地面湿滑 |
| H5 | 内部变压器 | 内部变压器爆炸风险 |
| H6 | 人为因素 | 未经授权人员进入柴油发电机和内部变压器所在区域 |
| H7 | 化粪池和水箱 | 溺水 |
| H8 | 害虫和昆虫 | 害虫和昆虫叮咬 |
| H9 | 喷涂作业人员 | 触电 |
| H10 | 触电可能性 | 安保人员触电的可能性 |
| H11 | 未经授权人员接触废物容器 | 未经授权人员接触化学品导致中毒 |
| H12 | 未经授权人员进入储存区 | 未经授权人员在仓库和废物区域无目的移动 |
| H13 | 未经授权人员进入储存区 | 未经授权人员触摸和攀爬高压塔 |
| H14 | 运营区域农田中的农业活动 | 农民在电缆路线上耕地和挖掘导致触电 |
| H15 | 路边水渠开挖及运营区域内的工作机械作业 | 在开挖路边水渠和使用工作机械作业时接触中压电缆导致触电 |
| H16 | 暴雨损坏沟渠通道 | 暴雨导致沟渠通道暴露的电缆损坏风险 |



### 7.3 案例研究

表 7.1（续）

| 危险源 | 危险源识别 | 相关风险定义 |
| :--- | :--- | :--- |
| H17 | 闪电、冰块坠落、自然灾害导致的风机倾覆 | 闪电、覆冰塔移动时冰块滑落造成的受伤风险、自然灾害期间风机倾覆造成的伤害或死亡风险 |
| H18 | 未经授权人员进入 | 因未经授权人员进入导致的触电风险 |
| H19 | 风机区域作业 | 未经授权人员进入风机工作区域 |
| H20 | 变压器 | 变压器可能发生的高温高压 |
| H21 | 变压器 | 爆炸导致的油品扩散 |
| H22 | 变压器 | 未经授权人员进入 |
| H23 | 变压器 | 导致物质损坏和扩散的事故 |
| H24 | RMU 柜 | 触电、爆炸烧伤 |
| H25 | RMU 柜 | 操作过程中爆炸产生的电弧 |
| H26 | RMU 柜 | 未经授权人员进入 |
| H27 | RMU 柜 | 操作和干预控制面板期间的低压电击 |
| H28 | 混凝土机舱 | 昆虫和啮齿动物对电缆系统的破坏 |
| H29 | 混凝土机舱 | 未经授权人员进入 |
| H30 | 混凝土机舱 | 火灾造成的损坏 |
| H31 | 整流器 | 触电风险 |

在第二个主要步骤中，首先使用公式 (7.8) 确定职业健康安全专家的权重。根据他们的从业年限，为其分配语言术语。用于职业健康安全专家评级的语言术语见表 7.2。

表 7.2 语言关系术语及其对应的 SVN 数。转载自参考文献 [2]，经 Springer Science + Business Media 许可

| 语言术语 | SVN 数 |  |  |
| :--- | :--- | :--- | :--- |
| 非常重要 (VI) | 0.90 | 0.10 | 0.10 |
| 重要 (I) | 0.80 | 0.20 | 0.15 |
| 中等 (M) | 0.50 | 0.40 | 0.45 |
| 不重要 (U) | 0.35 | 0.60 | 0.70 |
| 非常不重要 (VU) | 0.10 | 0.80 | 0.90 |

表 7.3 语言术语及其对应的 SVN 数。转载自参考文献 [2]，经 Springer Science + Business Media 许可

| 语言术语 | SVN 数 |
| :--- | :--- | :--- | :--- |
| 极高 (EH) | 1.00 | 0.00 | 0.00 |
| 非常高 (VH) | 0.90 | 0.10 | 0.05 |
| 高 (H) | 0.80 | 0.20 | 0.15 |
| 中高 (MH) | 0.65 | 0.35 | 0.30 |
| 中等 (M) | 0.50 | 0.50 | 0.45 |
| 中低 (ML) | 0.35 | 0.65 | 0.60 |
| 低 (L) | 0.20 | 0.75 | 0.80 |
| 非常低 (VL) | 0.10 | 0.85 | 0.90 |
| 极低 (EL) | 0.05 | 0.90 | 0.95 |

分别在 SVN 环境中为每位职业健康安全专家分配了 VI、I 和 M。然后，使用公式 (7.8) 计算每位专家的权重。分配的权重值如下：$w_{E-1} = 0.436$，$w_{E-2} = 0.395$，$w_{E-3} = 0.169$。

确定专家权重后，获得了聚合中智决策矩阵。在这些子步骤中，使用了参考文献 [2] 提供的语言术语，如表 7.3 所示。

使用公式 (7.9) 获得聚合中智矩阵。这里考虑了三位专家的评估。根据三个 Fine–Kinney 风险参数获得的危险源值以中智风格在表 7.4 中给出。

在确定聚合 SVN 矩阵之后，使用表 7.2 中的语言术语确定每位专家每个 Fine–Kinney 风险参数的权重。在此计算中，使用了公式 (7.10) 中的 SVNWAO 公式。三位专家对风险参数权重的评估见表 7.5，其中也给出了通过 SVNWAO 公式获得的 SVN 风格的最终权重值。

在此子步骤之后，使用公式 (7.11) 计算聚合加权单值中智矩阵。根据概率、暴露和后果显示的危险源的聚合加权 SVN 值如表 7.6 所示。

然后使用公式 (7.12–7.13) 计算 RNPIS 和 RNNIS 值。获得的结果在表 7.7 中给出。

最后，使用公式 (7.14–7.15) 计算 SVNTOPSIS 的距离测度和接近系数。这些计算以及危险源排序的结果如表 7.8 所示。

从图形上看，图 7.2 显示了 31 个危险源的最终 SVNTOPSIS 得分和排序顺序。根据这些结果，最严重的危险源是 H7、H2、H5、H14 和 H9。

表 7.4 危险源关于 Fine–Kinney 风险参数的聚合 SVN 值

| 危险源 | 概率 | | | 暴露 | | | 后果 | | |
|---|---|---|---|---|---|---|---|---|---|
| H1 | 0.800 | 0.200 | 0.150 | 0.865 | 0.135 | 0.081 | 0.200 | 0.750 | 0.800 |
| H2 | 0.900 | 0.100 | 0.050 | 0.200 | 0.750 | 0.800 | 0.888 | 0.112 | 0.060 |
| H3 | 0.650 | 0.350 | 0.300 | 0.200 | 0.750 | 0.800 | 0.200 | 0.750 | 0.800 |
| H4 | 0.650 | 0.350 | 0.300 | 0.200 | 0.750 | 0.800 | 0.650 | 0.350 | 0.300 |
| H5 | 0.900 | 0.100 | 0.050 | 0.092 | 0.858 | 0.908 | 1.000 | 0.000 | 0.000 |
| H6 | 0.800 | 0.200 | 0.150 | 0.081 | 0.869 | 0.919 | 0.822 | 0.178 | 0.125 |
| H7 | 0.800 | 0.200 | 0.150 | 0.650 | 0.350 | 0.300 | 0.822 | 0.178 | 0.125 |
| H8 | 0.650 | 0.350 | 0.300 | 0.414 | 0.586 | 0.536 | 0.200 | 0.750 | 0.800 |
| H9 | 0.378 | 0.622 | 0.572 | 0.445 | 0.555 | 0.504 | 0.888 | 0.112 | 0.060 |
| H10 | 0.800 | 0.200 | 0.150 | 0.200 | 0.750 | 0.800 | 0.650 | 0.350 | 0.300 |
| H11 | 0.420 | 0.580 | 0.529 | 0.059 | 0.891 | 0.941 | 0.439 | 0.561 | 0.510 |
| H12 | 0.378 | 0.622 | 0.572 | 0.092 | 0.858 | 0.908 | 0.414 | 0.586 | 0.536 |
| H13 | 0.445 | 0.555 | 0.504 | 0.059 | 0.891 | 0.941 | 0.888 | 0.112 | 0.060 |
| H14 | 0.800 | 0.200 | 0.150 | 0.200 | 0.750 | 0.800 | 0.852 | 0.148 | 0.093 |
| H15 | 0.800 | 0.200 | 0.150 | 0.072 | 0.878 | 0.928 | 0.865 | 0.135 | 0.081 |
| H16 | 0.800 | 0.200 | 0.150 | 0.092 | 0.858 | 0.908 | 0.822 | 0.178 | 0.125 |
| H17 | 0.414 | 0.586 | 0.536 | 0.059 | 0.891 | 0.941 | 1.000 | 0.000 | 0.000 |
| H18 | 0.650 | 0.350 | 0.300 | 0.081 | 0.869 | 0.919 | 0.869 | 0.131 | 0.077 |
| H19 | 0.414 | 0.586 | 0.536 | 0.200 | 0.750 | 0.800 | 0.200 | 0.750 | 0.800 |
| H20 | 0.650 | 0.350 | 0.300 | 0.050 | 0.900 | 0.950 | 1.000 | 0.000 | 0.000 |
| H21 | 0.650 | 0.350 | 0.300 | 0.072 | 0.878 | 0.928 | 0.650 | 0.350 | 0.300 |
| H22 | 0.650 | 0.350 | 0.300 | 0.092 | 0.858 | 0.908 | 0.852 | 0.148 | 0.093 |
| H23 | 0.378 | 0.622 | 0.572 | 0.092 | 0.858 | 0.908 | 0.650 | 0.350 | 0.300 |
| H24 | 0.800 | 0.200 | 0.150 | 0.079 | 0.871 | 0.921 | 0.888 | 0.112 | 0.060 |
| H25 | 0.650 | 0.350 | 0.300 | 0.059 | 0.891 | 0.941 | 0.852 | 0.148 | 0.093 |
| H26 | 0.650 | 0.350 | 0.300 | 0.092 | 0.858 | 0.908 | 0.650 | 0.350 | 0.300 |
| H27 | 0.650 | 0.350 | 0.300 | 0.081 | 0.869 | 0.919 | 0.865 | 0.135 | 0.081 |
| H28 | 0.900 | 0.100 | 0.050 | 0.439 | 0.561 | 0.510 | 0.200 | 0.750 | 0.800 |
| H29 | 0.650 | 0.350 | 0.300 | 0.081 | 0.869 | 0.919 | 0.865 | 0.135 | 0.081 |
| H30 | 0.650 | 0.350 | 0.300 | 0.059 | 0.891 | 0.941 | 0.822 | 0.178 | 0.125 |
| H31 | 0.650 | 0.350 | 0.300 | 0.079 | 0.871 | 0.921 | 0.865 | 0.135 | 0.081 |

表 7.5 三位职业健康安全专家对风险参数权重的评估

| 专家 | 概率 | 暴露 | 后果 |
|--------|-------------|----------|-------------|
| E-1 | U | I | VI |
| E-2 | U | I | I |
| E-3 | M | M | I |
| 权重 | (0.378, 0.572, 0.668) | (0.713, 0.286, 0.284) | (0.852, 0.158, 0.129) |

表 7.6 危险源关于 Fine-Kinney 风险参数的聚合加权 SVN 值

| 危险源 | 概率 | | | 暴露 | | | 后果 | | |
|---|---|---|---|---|---|---|---|---|---|
| H1 | 0.303 | 0.114 | 0.100 | 0.616 | 0.039 | 0.023 | 0.170 | 0.118 | 0.103 |
| H2 | 0.340 | 0.057 | 0.033 | 0.143 | 0.214 | 0.227 | 0.756 | 0.018 | 0.008 |
| H3 | 0.246 | 0.200 | 0.200 | 0.143 | 0.214 | 0.227 | 0.170 | 0.118 | 0.103 |
| H4 | 0.246 | 0.200 | 0.200 | 0.143 | 0.214 | 0.227 | 0.554 | 0.055 | 0.039 |
| H5 | 0.340 | 0.057 | 0.033 | 0.065 | 0.245 | 0.258 | 0.852 | 0.000 | 0.000 |
| H6 | 0.303 | 0.114 | 0.100 | 0.057 | 0.249 | 0.261 | 0.701 | 0.028 | 0.016 |
| H7 | 0.303 | 0.114 | 0.100 | 0.463 | 0.100 | 0.085 | 0.701 | 0.028 | 0.016 |
| H8 | 0.246 | 0.200 | 0.200 | 0.295 | 0.168 | 0.152 | 0.170 | 0.118 | 0.103 |
| H9 | 0.143 | 0.355 | 0.382 | 0.317 | 0.159 | 0.143 | 0.756 | 0.018 | 0.008 |
| H10 | 0.303 | 0.114 | 0.100 | 0.143 | 0.214 | 0.227 | 0.554 | 0.055 | 0.039 |
| H11 | 0.159 | 0.331 | 0.353 | 0.042 | 0.255 | 0.268 | 0.374 | 0.088 | 0.066 |
| H12 | 0.143 | 0.355 | 0.382 | 0.065 | 0.245 | 0.258 | 0.353 | 0.092 | 0.069 |
| H13 | 0.168 | 0.317 | 0.337 | 0.042 | 0.255 | 0.268 | 0.756 | 0.018 | 0.008 |
| H14 | 0.303 | 0.114 | 0.100 | 0.143 | 0.214 | 0.227 | 0.726 | 0.023 | 0.012 |
| H15 | 0.303 | 0.114 | 0.100 | 0.051 | 0.251 | 0.264 | 0.737 | 0.021 | 0.010 |
| H16 | 0.303 | 0.114 | 0.100 | 0.065 | 0.245 | 0.258 | 0.701 | 0.028 | 0.016 |
| H17 | 0.157 | 0.335 | 0.358 | 0.042 | 0.255 | 0.268 | 0.852 | 0.000 | 0.000 |
| H18 | 0.246 | 0.200 | 0.200 | 0.057 | 0.249 | 0.261 | 0.740 | 0.021 | 0.010 |
| H19 | 0.157 | 0.335 | 0.358 | 0.143 | 0.214 | 0.227 | 0.170 | 0.118 | 0.103 |
| H20 | 0.246 | 0.200 | 0.200 | 0.036 | 0.257 | 0.270 | 0.852 | 0.000 | 0.000 |
| H21 | 0.246 | 0.200 | 0.200 | 0.051 | 0.251 | 0.264 | 0.554 | 0.055 | 0.039 |
| H22 | 0.246 | 0.200 | 0.200 | 0.065 | 0.245 | 0.258 | 0.726 | 0.023 | 0.012 |
| H23 | 0.143 | 0.355 | 0.382 | 0.065 | 0.245 | 0.258 | 0.554 | 0.055 | 0.039 |
| H24 | 0.303 | 0.114 | 0.100 | 0.056 | 0.249 | 0.262 | 0.756 | 0.018 | 0.008 |
| H25 | 0.246 | 0.200 | 0.200 | 0.042 | 0.255 | 0.268 | 0.726 | 0.023 | 0.012 |
| H26 | 0.246 | 0.200 | 0.200 | 0.065 | 0.245 | 0.258 | 0.554 | 0.055 | 0.039 |
| H27 | 0.246 | 0.200 | 0.200 | 0.057 | 0.249 | 0.261 | 0.737 | 0.021 | 0.010 |
| H28 | 0.340 | 0.057 | 0.033 | 0.313 | 0.160 | 0.145 | 0.170 | 0.118 | 0.103 |
| H29 | 0.246 | 0.200 | 0.200 | 0.057 | 0.249 | 0.261 | 0.737 | 0.021 | 0.010 |
| H30 | 0.246 | 0.200 | 0.200 | 0.042 | 0.255 | 0.268 | 0.701 | 0.028 | 0.016 |
| H31 | 0.246 | 0.200 | 0.200 | 0.056 | 0.249 | 0.262 | 0.737 | 0.021 | 0.010 |



表7.7 RNPIS和RNNIS值

| | 概率 | 暴露 | 后果 |
|---|---|---|---|
| RNPIS | (0.340, 0.057, 0.033) | (0.616, 0.039, 0.023) | (0.852, 0.000, 0.000) |
| RNNIS | (0.143, 0.355, 0.382) | (0.036, 0.257, 0.270) | (0.170, 0.118, 0.103) |

表7.8 各危险源的距离度量与贴近度系数

| 危险源 | d_Eucl+ | d_Eucl- | C*_i | 排名 |
|---|---|---|---|---|
| H1 | 0.235 | 0.260 | 0.525 | 6 |
| H2 | 0.185 | 0.264 | 0.588 | 2 |
| H3 | 0.306 | 0.096 | 0.238 | 27 |
| H4 | 0.223 | 0.163 | 0.422 | 22 |
| H5 | 0.211 | 0.287 | 0.576 | 3 |
| H6 | 0.223 | 0.226 | 0.504 | 11 |
| H7 | 0.084 | 0.279 | 0.768 | 1 |
| H8 | 0.276 | 0.132 | 0.324 | 25 |
| H9 | 0.205 | 0.228 | 0.527 | 5 |
| H10 | 0.211 | 0.192 | 0.477 | 15 |
| H11 | 0.314 | 0.071 | 0.185 | 28 |
| H12 | 0.319 | 0.063 | 0.166 | 29 |
| H13 | 0.266 | 0.202 | 0.432 | 20 |
| H14 | 0.189 | 0.237 | 0.555 | 4 |
| H15 | 0.222 | 0.236 | 0.515 | 8 |
| H16 | 0.220 | 0.226 | 0.507 | 10 |
| H17 | 0.269 | 0.233 | 0.464 | 18 |
| H18 | 0.232 | 0.214 | 0.480 | 12 |
| H19 | 0.334 | 0.043 | 0.113 | 30 |
| H20 | 0.236 | 0.249 | 0.513 | 9 |
| H21 | 0.252 | 0.157 | 0.384 | 24 |
| H22 | 0.230 | 0.209 | 0.477 | 16 |
| H23 | 0.288 | 0.132 | 0.314 | 26 |
| H24 | 0.220 | 0.242 | 0.524 | 7 |
| H25 | 0.238 | 0.209 | 0.468 | 17 |
| H26 | 0.248 | 0.158 | 0.389 | 23 |
| H27 | 0.232 | 0.213 | 0.478 | 13 |
| H28 | 0.261 | 0.198 | 0.431 | 21 |
| H29 | 0.232 | 0.213 | 0.478 | 13 |
| H30 | 0.240 | 0.201 | 0.456 | 19 |
| H31 | 0.233 | 0.213 | 0.478 | 14 |

### 7.3 案例研究

![](img/0bf375213233b9d6406aa7c2e8bb4cdf_134_0.png)

图7.2 各危险源的最终SVNTOPSIS得分与排名

#### 7.3.2 结果验证研究

为检验所提方法的有效性，对结果进行了敏感性分析。该分析提供了与Fine–Kinney风险参数权重相关的知识。除了基础权重情景外，还考虑了三个额外的权重情景。表7.9给出了各情景及其对应的 SVN 数权重向量。

基础权重情景展示了从研究中获得的Fine–Kinney风险参数的原始权重值。其他情景展示了权重值的不同变化。各情景下的危险源排名结果如表7.10和图7.3所示。

图7.3和表7.10表明，除了基础权重情景外，在所有情景中最重要的危险源都是H-7。在情景1和情景3中，由于后果权重最高，危险源的排名大多接近。还注意到，根据相关性分析（用于衡量危险源排名之间的关联），各情景之间存在显著且强烈的正相关性。所有Spearman等级相关系数（RHO）值均高于0.966。此相关性分析的结果可在表7.11中找到。

表7.9 所考虑情景下Fine–Kinney风险参数的权重

| 情景 | Fine–Kinney风险参数的SVN数权重 |
| :--- | :--- |
| | 概率 | 暴露 | 后果 |
| 基础权重情景 | (0.378, 0.572, 0.668) | (0.713, 0.286, 0.284) | (0.852, 0.158, 0.129) |
| 情景1 | (0.713, 0.286, 0.284) | (0.378, 0.572, 0.668) | (0.852, 0.158, 0.129) |
| 情景2 | (0.378, 0.572, 0.668) | (0.852, 0.158, 0.129) | (0.713, 0.286, 0.284) |
| 情景3 | (0.852, 0.158, 0.129) | (0.378, 0.572, 0.668) | (0.713, 0.286, 0.284) |

## 7 基于Fine–Kinney的职业风险评估 ...

表7.10 根据三个情景的危险源排名结果

| 危险源 | 基础权重情景 | 情景1 | 情景2 | 情景3 |
|---|---|---|---|---|
| H1 | 6 | 2 | 3 | 2 |
| H2 | 2 | 4 | 2 | 3 |
| H3 | 27 | 27 | 27 | 27 |
| H4 | 22 | 22 | 21 | 22 |
| H5 | 3 | 5 | 4 | 5 |
| H6 | 11 | 11 | 11 | 11 |
| H7 | 1 | 1 | 1 | 1 |
| H8 | 25 | 25 | 25 | 24 |
| H9 | 5 | 3 | 6 | 4 |
| H10 | 15 | 17 | 12 | 13 |
| H11 | 28 | 28 | 28 | 28 |
| H12 | 29 | 29 | 29 | 29 |
| H13 | 20 | 21 | 22 | 21 |
| H14 | 4 | 6 | 5 | 6 |
| H15 | 8 | 9 | 8 | 9 |
| H16 | 10 | 10 | 9 | 10 |
| H17 | 18 | 12 | 19 | 18 |
| H18 | 12 | 13 | 13 | 14 |
| H19 | 30 | 30 | 30 | 30 |
| H20 | 9 | 7 | 10 | 8 |
| H21 | 24 | 24 | 24 | 25 |
| H22 | 16 | 16 | 16 | 17 |
| H23 | 26 | 26 | 26 | 26 |
| H24 | 7 | 8 | 7 | 7 |
| H25 | 17 | 18 | 18 | 19 |
| H26 | 23 | 23 | 23 | 23 |
| H27 | 13 | 14 | 14 | 15 |
| H28 | 21 | 20 | 17 | 12 |
| H29 | 13 | 14 | 14 | 15 |
| H30 | 19 | 19 | 20 | 20 |
| H31 | 14 | 15 | 15 | 16 |

![](img/0bf375213233b9d6406aa7c2e8bb4cdf_136_0.png)

图7.3 敏感性分析结果

表7.11 Spearman等级相关分析结果

| 情景 | 基础权重情景 | 情景1 | 情景2 | 情景3 |
| --- | --- | --- | --- | --- |
| 基础权重情景 | -- | 0.980 | 0.988 | 0.967 |
| 情景1 | | -- | 0.972 | 0.966 |
| 情景2 | | | -- | 0.988 |
| 情景3 | | | | -- |

### 7.4 所提方法的Python实现

```
## 第7章
### 导入所需的库
import numpy as np

n_criteria = 3 # P, E, C
ns_value = 3 # SVN
n_expert = 3 # E-1,E-2, E-3
n_hazard = 31
```

### 语言关系术语
linguistic_rt = [  # SVN数
    ["VI", 0.90, 0.10, 0.10],
    ["I", 0.80, 0.20, 0.15],
    ["M", 0.50, 0.40, 0.45],
    ["U", 0.35, 0.60, 0.70],
    ["VU", 0.10, 0.80, 0.90]
]

e_weight = [  # 专家权重
    ["E-1", "VI", 0, 0],
    ["E-2", "I", 0, 0],
    ["E-3", "U", 0, 0]
]

### elm: 专家语言矩阵
elm = [  # P   E   C
    ["专家1", "U", "I", "VI"],
    ["专家2", "U", "M", "I"],
    ["专家3", "M", "I", "I"]
]

linguistic_terms = [  # SVN数
    ["EH", 1.00, 0.00, 0.00],
    ["VH", 0.90, 0.10, 0.05],
    ["H", 0.80, 0.20, 0.15],
    ["MH", 0.65, 0.35, 0.30],
    ["M", 0.50, 0.50, 0.45],
    ["ML", 0.35, 0.65, 0.60],
    ["L", 0.20, 0.75, 0.80],
    ["VL", 0.10, 0.85, 0.90],
    ["EL", 0.05, 0.90, 0.95]
]

### 7.4 所提方法的Python实现

```
### ehe: 第一位专家的危险源评估
ehe1 = [ # 危险源id, P, E, C,
    ["H1", "H", "H", "L"],
    ["H2", "VH", "L", "VH"],
    ["H3", "MH", "L", "L"],
    ["H4", "MH", "L", "MH"],
    ["H5", "VH", "VL", "EH"],
    ["H6", "H", "VL", "H"],
    ["H7", "H", "MH", "H"],
    ["H8", "MH", "ML", "L"],
    ["H9", "ML", "M", "VH"],
    ["H10", "H", "L", "MH"],
    ["H11", "M", "EL", "ML"],
    ["H12", "ML", "VL", "ML"],
    ["H13", "M", "EL", "VH"],
    ["H14", "H", "L", "VH"],
    ["H15", "H", "VL", "H"],
    ["H16", "H", "VL", "H"],
    ["H17", "ML", "EL", "EH"],
    ["H18", "MH", "VL", "VH"],
    ["H19", "ML", "L", "L"],
    ["H20", "MH", "EL", "EH"],
    ["H21", "MH", "VL", "MH"],
    ["H22", "MH", "VL", "VH"],
    ["H23", "ML", "VL", "MH"],
    ["H24", "H", "EL", "VH"],
    ["H25", "MH", "EL", "VH"],
    ["H26", "MH", "VL", "MH"],
    ["H27", "MH", "VL", "H"],
    ["H28", "VH", "ML", "L"],
    ["H29", "MH", "VL", "H"],
    ["H30", "MH", "EL", "H"],
    ["H31", "MH", "EL", "H"]
]
```

## 7 基于Fine–Kinney的职业风险评估 ...

```
### ehe: 第二位专家的危险源评估
ehe2 = [ # 危险源id,P, E, C
    ["H1", "H", "VH", "L"],
    ["H2", "VH", "L", "VH"],
    ["H3", "MH", "L", "L"],
    ["H4", "MH", "L", "MH"],
    ["H5", "VH", "VL", "EH"],
    ["H6", "H", "EL", "H"],
    ["H7", "H", "MH", "H"],
    ["H8", "MH", "M", "L"],
    ["H9", "ML", "ML", "VH"],
    ["H10", "H", "L", "MH"],
    ["H11", "ML", "EL", "M"],
    ["H12", "ML", "VL", "M"],
    ["H13", "ML", "EL", "VH"],
    ["H14", "H", "L", "H"],
    ["H15", "H", "EL", "VH"],
    ["H16", "H", "VL", "H"],
    ["H17", "M", "EL", "EH"],
    ["H18", "MH", "EL", "H"],
    ["H19", "M", "L", "L"],
    ["H20", "MH", "EL", "EH"],
    ["H21", "MH", "EL", "MH"],
    ["H22", "MH", "VL", "H"],
    ["H23", "ML", "VL", "MH"],
    ["H24", "H", "VL", "VH"],
    ["H25", "MH", "EL", "H"],
    ["H26", "MH", "VL", "MH"],
    ["H27", "MH", "EL", "VH"],
    ["H28", "VH", "M", "L"],
    ["H29", "MH", "EL", "VH"],
    ["H30", "MH", "EL", "H"],
    ["H31", "MH", "VL", "VH"]
]
```



### 7.4 所提方法的Python实现

```python
### ehe: 第三位专家的危害评估
ehe3 = [  # 危害标识符, P, E, C
    ["H1", "H", "VH", "L"],
    ["H2", "VH", "L", "H"],
    ["H3", "MH", "L", "L"],
    ["H4", "MH", "L", "MH"],
    ["H5", "VH", "EL", "EH"],
    ["H6", "H", "VL", "VH"],
    ["H7", "H", "MH", "VH"],
    ["H8", "MH", "ML", "L"],
    ["H9", "M", "M", "H"],
    ["H10", "H", "L", "MH"],
    ["H11", "ML", "VL", "M"],
    ["H12", "M", "EL", "ML"],
    ["H13", "M", "VL", "H"],
    ["H14", "H", "L", "H"],
    ["H15", "H", "EL", "VH"],
    ["H16", "H", "EL", "VH"],
    ["H17", "ML", "VL", "EH"],
    ["H18", "MH", "VL", "VH"],
    ["H19", "ML", "L", "L"],
    ["H20", "MH", "EL", "EH"],
    ["H21", "MH", "EL", "MH"],
    ["H22", "MH", "EL", "H"],
    ["H23", "M", "EL", "MH"],
    ["H24", "H", "VL", "H"],
    ["H25", "MH", "VL", "H"],
    ["H26", "MH", "EL", "MH"],
    ["H27", "MH", "VL", "VH"],
    ["H28", "VH", "M", "L"],
    ["H29", "MH", "VL", "VH"],
    ["H30", "MH", "VL", "VH"],
    ["H31", "MH", "VL", "VH"]
]
```

```python
def rank(vector, da):  # da -1:降序, 1:升序
    order = np.zeros([len(vector), 1])
    unique_val = da * np.sort(da * np.unique(vector))
    for ix in range(0, len(unique_val)):
        order[np.argwhere(vector == unique_val[ix])] = ix + 1
    return order
```

```python
def print_result(order, vector):
    print('危害标识符, 排名, 值')
    for ix in range(0, len(order)):
        print(ehe1[ix][0], ', ', int(order[ix]), ', ', vector[ix])
```

```python
sm = 0
for j in range(0, n_expert):
    for lrt in linguistic_rt:
        if e_weight[j][1] == lrt[0]:
            e_weight[j][2] = np.sqrt((np.square(1 - lrt[1])
                                     + np.square(lrt[2])
                                     + np.square(lrt[3])) /3)
            sm += e_weight[j][2]

sm = 3 - sm
for j in range(0, n_expert):
    e_weight[j][3] = (1 - e_weight[j][2]) / sm # 专家权重

### enm: 专家数值矩阵
enm = np.zeros([n_expert, n_criteria, ns_value], dtype=float)
for i in range(0, n_expert):
    for j in range(0, n_criteria):
        for lt in linguistic_rt:
            if elm[i][j + 1] == lt[0]:
                enm[i][j] = lt[1:]

criteria_matrix = np.ones([n_criteria, ns_value], dtype=float)
for i in range(0, n_expert):
    criteria_matrix *= np.power(1 - enm[i], e_weight[i][3])
criteria_matrix = 1 - criteria_matrix

ehe = np.asarray([ehe1, ehe2, ehe3])
ehe_numeric = np.zeros([n_expert, n_hazard, n_criteria, ns_value], dtype=float)
for i in range(0, n_expert):
    for j in range(0, n_hazard):
        for k in range(0, n_criteria):
            for lt in linguistic_terms:
                if ehe[i][j][k + 1] == lt[0]:
                    ehe_numeric[i][j][k] = lt[1:]

ehe_numeric[:, :, :, 0] = 1 - ehe_numeric[:, :, :, 0]
aggregated_matrix = np.ones([n_hazard, n_criteria, ns_value], dtype=float)
for i in range(0, n_expert):
    aggregated_matrix *= np.power(ehe_numeric[i], e_weight[i][3])
aggregated_matrix[:, :, 0] = 1 - aggregated_matrix[:, :, 0]

weighted_matrix = np.zeros([n_hazard, n_criteria, ns_value], dtype=float)
for i in range(0, n_hazard):
    for j in range(0, n_criteria):
        for k in range(0, ns_value):
            weighted_matrix[i][j][k] = aggregated_matrix[i][j][k] \
                                        * criteria_matrix[j][k]
```

```python
NRPIS = []
NRNIS = []
for i in range(0, n_criteria):
    for j in range(0, ns_value):
        max_val = np.max(weighted_matrix[:, i, j])
        min_val = np.min(weighted_matrix[:, i, j])
        if j == 0:
            NRPIS.append(max_val)
            NRNIS.append(min_val)
        else:
            NRPIS.append(min_val)
            NRNIS.append(max_val)

d_plus = []
min_rank = [[0 for j in range(0, n_criteria)]
            for i in range(0, n_hazard)]

temp_val = np.reshape(weighted_matrix, [n_hazard, n_criteria * ns_value])
d_plus = np.sqrt((1 / 6 * n_criteria)) * np.sum(np.square(temp_val - NRPIS), axis=1))
d_minus = np.sqrt((1 / 6 * n_criteria)) * np.sum(np.square(temp_val - NRNIS), axis=1))

ci = d_minus / (d_plus + d_minus)

hazard_rank = rank(ci, -1)
print_result(hazard_rank, ci)
```

```python
'''
输出：
危害标识符, 排名, 值
H1, 6, 0.5249819676876027
H2, 2, 0.5883799841930879
H3, 27, 0.23838786372496265
H4, 22, 0.4215299924258605
H5, 3, 0.575749531112042
H6, 11, 0.5037733157023486
H7, 1, 0.7676378346967132
H8, 25, 0.3239310391219617
H9, 5, 0.5269643293672033
H10, 15, 0.4771729844442515
H11, 28, 0.1847455069598435
H12, 29, 0.16610788508942584
H13, 20, 0.43173372303090635
H14, 4, 0.5554399889841435
H15, 8, 0.5149821834711917
H16, 10, 0.5072296101229544
H17, 18, 0.4643576136829114
H18, 12, 0.4796491813986901
H19, 30, 0.11298872115932172
H20, 9, 0.5126485003250184
H21, 24, 0.38422886733395445
H22, 16, 0.47682740591057543
H23, 26, 0.3142772205794686
H24, 7, 0.5239267411160863
H25, 17, 0.46760396985626024
H26, 23, 0.38901484122226593
H27, 13, 0.4782661963294243
H28, 21, 0.43124940275656015
H29, 13, 0.4782661963294243
H30, 19, 0.45614718526497283
H31, 14, 0.47768734548657354
'''
```

### 参考文献

1. Smarandache, F. (2002). 中智学与中智逻辑. 载于*第一届中智学、中智逻辑、集合、概率与统计国际会议论文集* (第338–353页). 美国新墨西哥州加洛普: 新墨西哥大学.
2. Biswas, P., Pramanik, S., & Giri, B. C. (2016). 单值中智环境下多属性群决策的TOPSIS方法. *神经计算与应用*, 27, 727–737.
3. Liu, P., & Wang, Y. (2014). 基于单值中智归一化加权Bonferroni均值的多属性决策方法. *神经计算与应用*, 25, 2001–2010.
4. Majumdar, P., & Samanta, S. K. (2014). 论中智集的相似性与熵. *智能与模糊系统杂志*, 26, 1245–1252.
5. Yoon, K., & Hwang, C. (1981). *TOPSIS（逼近理想解的排序技术）——一种多属性决策方法，载于：多属性决策——方法与应用，现状综述.* 柏林: Springer.
6. Yong, D. (2006). 基于模糊TOPSIS的工厂选址选择. *国际先进制造技术杂志, 28*, 839–844.
7. Chen, T.-Y., & Tsao, C.-Y. (2008). 区间值模糊TOPSIS方法及实验分析. *模糊集与系统, 159*, 1410–1428.
8. Chen, S.-M., & Lee, L.-W. (2010). 基于区间类型2 TOPSIS方法的模糊多属性群决策. *专家系统及其应用, 37*, 2790–2798.
9. Celik, E., Bilisik, O. N., Erdogan, M., 等. (2013). 一种集成的新型区间类型2模糊MCDM方法，用于提升伊斯坦布尔公共交通的客户满意度. *交通研究E部分：物流与交通评论, 58*, 28–51.
10. Cevik Onar, S., Oztaysi, B., & Kahraman, C. (2014). 使用犹豫模糊TOPSIS和区间类型2模糊AHP进行战略决策选择：案例研究. *国际计算智能系统杂志, 7*, 1002–1021.
11. Boran, F., Boran, K., & Menlik, T. (2012). 使用直觉模糊TOPSIS评估土耳其发电的可再生能源技术. *能源来源B部分：经济、规划与政策, 7*, 81–90.
12. Ozdemir, Y, Gul, M., & Celik, E. (2017). 模糊环境下职业危害及相关风险评估：某大学化学实验室案例研究. *人类与生态风险评估：国际杂志, 23*, 895–924.
13. Ak, M. F., & Gul, M. (2018). 扩展至毕达哥拉斯模糊集的AHP–TOPSIS集成用于信息安全风险分析. *复杂与智能系统 1*–14.
14. Gul, M., & Ak, M. F. (2018). 职业健康安全风险评估中量化风险等级的对比纲要. *清洁生产杂志, 196*, 653–664.
15. Oz, N. E., Mete, S., Serin, F., & Gul, M. (2018). 天然气管道项目清场与分级过程的风险评估：一种扩展TOPSIS模型与毕达哥拉斯模糊集用于危害优先级排序. *人类与生态风险评估：国际杂志 1*–18.
16. Mete, S. (2019). 在毕达哥拉斯模糊环境下，使用基于FMEA的AHP-MOORA集成方法评估管道施工中的职业风险. *人类与生态风险评估：国际杂志 1*–16. https://doi.org/10.1080/10807039.2018.1546115.
17. Mete, S., Serin, F., Oz, N. E., & Gul, M. (2019). 基于毕达哥拉斯模糊VIKOR的天然气管道施工职业风险评估决策支持系统. *天然气科学与工程杂志, 71*, 102979.
18. Gul, M., Ak, M. F., & Guneri, A. F. (2019). 基于毕达哥拉斯模糊VIKOR的矿山行业安全风险评估方法. *安全研究杂志, 69*, 135–153.
19. Gul, M., Guneri, A. F., & Baskan, M. (2018). 风力涡轮机施工与运行期的职业风险评估方法. *全球环境科学与管理杂志, 4*(3), 281–298.



## 第8章
基于区间二型模糊QUALIFLEX的Fine-Kinney职业风险评估

摘要  本章中，我们改进了Fine-Kinney职业风险评估方法，引入了区间二型模糊QUALIFLEX（IT2FQUALIFLEX）。QUALIFLEX是一种基于优劣关系排序的多属性决策方法，由Paelinck的（Pap Reg Sci Assoc 36:59–74,[1]）广义Jacquet-Lagreze排列方法扩展而来。与其他基于优劣解的方法类似，它考虑的是对危害进行比较的解。在本章中，我们将区间二型模糊集（IT2FSs）引入QUALIFLEX，因为它能很好地反映决策过程中的不确定性。基于Fine-Kinney概念的IT2FQUALIFLEX算法为职业健康安全风险评估提供了一种有用且可靠的方法。除了提出这一新方法外，我们还在镀铬单元中进行了案例研究。本研究还进行了验证。最后，所提方法在Python中实现。

### 8.1 区间二型模糊QUALIFLEX (IT2FQUALIFLEX)

在定义所提出的IT2FQUALIFLEX之前，先对经典QUALIFLEX方法进行概览。

#### 8.1.1 QUALIFLEX方法

经典QUALIFLEX最初是作为一种优劣排序方法提出的。它是Paelinck的[1]广义Jacquet-Lagreze排列方法的扩展。对于$n$个危害，存在$n!$种排列，用于测试所有可能的危害排序。
主要步骤可总结如下[2]：

1.  定义危害和用于构建决策矩阵的参数，
2.  生成所有可能的危害排列，
3.  计算每个排列中每对危害的一致/不一致指数，
4.  使用参数的权重计算加权的一致/不一致指数。
5.  计算最终排序并选择值最高的排列。

© Springer Nature Switzerland AG 2021
M. Gul et al., *基于Fine-Kinney的模糊多准则职业风险评估, 模糊性与软计算研究 398*,
https://doi.org/10.1007/978-3-030-52148-6_8

#### 8.1.2 区间二型模糊QUALIFLEX

针对不同的应用领域，提出了不同版本的QUALIFLEX。Chen等人[3]和Wang等人[8]提出了基于IT2FSs的QUALIFLEX用于医疗决策问题。区间值毕达哥拉斯模糊QUALIFLEX被提出用于风险评估[9]。区间值直觉模糊QUALIFLEX方法被提出用于选择最合适的桥梁建设方法[10]和垃圾填埋场选址[14]。Li和Wang[11]、Zhang和Xu[12]、Zhang等人[13]以及Zhang[19]提出了基于犹豫模糊环境的QUALIFLEX用于选择绿色供应商。Demirel等人[15]和Gumus等人[16]分别应用基于IT2FSs的QUALIFLEX来评估压载水处理性能和轨道交通线路的乘客满意度。Chen等人[3]在IT2FQUALIFLEX方法中使用了符号距离。在本文中，我们应用了一种排序值方法[4, 5]，并使用了他们的语言术语和相应的IT2FSs用于QUALIFLEX方法。与一型模糊数相比，二型模糊数的模糊性在实际应用中展示不确定性时能给出更合理的结果[17, 18]。所提的基于区间二型模糊数（IT2FNs）的方法如下[3]：

**步骤1：** 确定用于评估风险过程的危害（$H = \{H_1, H_2, \ldots, H_n\}$）和参数（$C = \{c_1, c_2, \ldots, c_m\}$）。

**步骤2：** 将语言变量转换为危害相对于每个参数的评级。

**步骤3：** 由OHS专家实施危害对每个参数的语言评估。

**步骤4：** 将语言变量转换为IT2FNs，以获得危害$H_j$在参数$c_i$上的评级$H_{ij}$。$\tilde{\tilde{H}}_{ij}$是一个IT2FNs，$i = 1, 2, \ldots, m$，$p = 1, 2, \ldots, k$，k表示OHS专家的数量，$\tilde{\tilde{H}}_{ij}$表示如下：

$$\tilde{\tilde{H}}_{ij} = \left[ \tilde{H}_{ij}^U, \tilde{H}_{ij}^L \right] = \left[ \left( h_{1ij}^U, h_{2ij}^U, h_{3ij}^U, h_{4ij}^U ; R_1(\tilde{H}_{ij}^U), R_2(\tilde{H}_{ij}^U) \right), \left( h_{1ij}^L, h_{2ij}^L, h_{3ij}^L, h_{4ij}^L ; R_1(\tilde{H}_{ij}^L), R_2(\tilde{H}_{ij}^L) \right) \right]$$ (8.1)

其中$1 \le i \le m$，$1 \le j \le n$。决策矩阵$E_c$构建如下：

$$E_c = (\tilde{\tilde{H}}_{ij}^p)_{m \times n} = \begin{bmatrix} \tilde{\tilde{H}}_{11}^p & \tilde{\tilde{H}}_{12}^p & \cdots & \tilde{\tilde{H}}_{1n}^p \\ \tilde{\tilde{H}}_{21}^p & \tilde{\tilde{H}}_{22}^p & \cdots & \tilde{\tilde{H}}_{2n}^p \\ \vdots & \vdots & \vdots & \vdots \\ \tilde{\tilde{H}}_{m1}^p & \tilde{\tilde{H}}_{m2}^p & \cdots & \tilde{\tilde{H}}_{mn}^p \end{bmatrix}$$ (8.2)

其中$\tilde{\tilde{H}}_{ij} = \left( \frac{\tilde{\tilde{H}}_{ij}^1 + \tilde{\tilde{H}}_{ij}^2 + \cdots + \tilde{\tilde{H}}_{ij}^k}{k} \right)$，$1 \leq p \leq k$，k表示参与风险评估的OHS专家。危害$H_{ij}$的特征由IT2FNs表示如下：

$H_{ij} = \{\langle c_i, [H_{ij}^U, H_{ij}^L]\rangle | c_i \in C, i = 1, 2, \ldots, m\}, j = 1, 2, \ldots, n.$

**步骤5：** 计算$E_c$中危害$H_{ij}$的排序值$Rank(\tilde{\tilde{H}}_{ij})$。模糊数的排序在决策过程中很重要。IT2FSs $\tilde{\tilde{H}}_{ij}$的排序值$Rank(\tilde{\tilde{H}}_{ij})$定义如下[4, 5]：

$$Rank(\tilde{\tilde{H}}_{ij}) = M_1(\tilde{H}_{ij}^U) + M_1(\tilde{H}_{ij}^L) + M_2(\tilde{H}_{ij}^U) + M_2(\tilde{H}_{ij}^L) + M_3(\tilde{H}_{ij}^U) + M_3(\tilde{H}_{ij}^L) - \frac{1}{4} \left( S_1(\tilde{H}_{ij}^U) + S_1(\tilde{H}_{ij}^L) + S_2(\tilde{H}_{ij}^U) + S_2(\tilde{H}_{ij}^L) + S_3(\tilde{H}_{ij}^U) + S_3(\tilde{H}_{ij}^L) + S_4(\tilde{H}_{ij}^U) + S_4(\tilde{H}_{ij}^L) \right) + R_1(\tilde{H}_{ij}^U) + R_1(\tilde{H}_{ij}^L) + R_2(\tilde{H}_{ij}^U) + R_2(\tilde{H}_{ij}^L)$$ (8.3)

其中$M_p(\tilde{H}_i^*)$表示元素$h_{ip}^*$和$h_{i(p+1)}^*$的均值，$M_p(\tilde{H}_i^*) = (h_{ip}^* + h_{i(p+1)}^*)/2$，$1 \leq p \leq 3$；$S_q(\tilde{H}_i^*)$表示元素$h_{iq}^*$和$h_{i(q+1)}^*$的标准差，$S_q(\tilde{H}_i^*) = \sqrt{\frac{1}{2} \sum_{k=q}^{q+1} \left( h_{ik}^* - \frac{1}{2} \sum_{k=q}^{q+1} h_{ik}^* \right)^2}$，$1 \leq q \leq 3$；$S_4(\tilde{H}_i^*)$表示元素$h_{i1}^*, h_{i2}^*, h_{i3}^*, h_{i4}^*$的标准差，$S_4(\tilde{H}_i^*) = \sqrt{\frac{1}{4} \sum_{k=1}^{4} \left( h_{ik}^* - \frac{1}{4} \sum_{k=1}^{4} h_{ik}^* \right)^2}$。$R_p(\tilde{H}_i^*)$表示元素$h_{i(p+1)}^*$在隶属函数$\tilde{H}_i^*$中的隶属度值，$1 \leq p \leq 3$，$* \in \{U, L\}$，且$1 \leq i \leq n$。

**步骤6：** 必须测试n个危害的所有可能的$n!$种排列。第$nth$种排列$P_g = (1, 2, \ldots, n!)$计算如下。使用排序值方法来确定一致/不一致指数。当危害$H_{\alpha i}$的排序高于或等于$H_{\beta i}$时，危害$H_{\alpha i}$和$H_{\beta i}$对每个准则$c_i \in C$的评估值确定如下：

$\tilde{H}_{\alpha i} = \left[ \tilde{H}_{\alpha i}^{U}, \tilde{H}_{\alpha i}^{L} \right] = \left[ \begin{array}{l} \left( h_{1\alpha i}^{U}, h_{2\alpha i}^{U}, h_{3\alpha i}^{U}, h_{4\alpha i}^{U}; R_1\left(\tilde{H}_{\alpha i}^{U}\right), R_2\left(\tilde{H}_{\alpha i}^{U}\right) \right), \\ \left( h_{1\alpha i}^{L}, h_{2\alpha i}^{L}, h_{3\alpha i}^{L}, h_{4\alpha i}^{L}; R_1\left(\tilde{H}_{\alpha i}^{L}\right), R_2\left(\tilde{H}_{\alpha i}^{L}\right) \right) \end{array} \right] \text{ 和}$

$\tilde{H}_{\beta i} = \left[ \tilde{H}_{\beta i}^{U}, \tilde{H}_{\beta i}^{L} \right] = \left[ \begin{array}{l} \left( h_{1\beta i}^{U}, h_{2\beta i}^{U}, h_{3\beta i}^{U}, h_{4\beta i}^{U}; R_1\left(\tilde{H}_{\beta i}^{U}\right), R_2\left(\tilde{H}_{\beta i}^{U}\right) \right), \\ \left( h_{1\beta i}^{L}, h_{2\beta i}^{L}, h_{3\beta i}^{L}, h_{4\beta i}^{L}; R_1\left(\tilde{H}_{\beta i}^{L}\right), R_2\left(\tilde{H}_{\beta i}^{L}\right) \right) \end{array} \right]$

考虑$Rank\left(\tilde{H}_{\alpha i}\right)$和$Rank\left(\tilde{H}_{\beta i}\right)$的排序值来排序$H_{\alpha i}$和$H_{\beta i}$。存在三种不同的条件：一致、等序和不一致。如果$Rank\left(\tilde{H}_{\alpha i}\right) > Rank\left(\tilde{H}_{\beta i}\right)$，则危害$H_{\alpha i}$的排序高于危害$H_{\beta i}$。另一方面，如果$Rank\left(\tilde{H}_{\alpha i}\right) = Rank\left(\tilde{H}_{\beta i}\right)$，则两个危害具有相同的排序。另一种情况是不一致，即$Rank\left(\tilde{H}_{\alpha i}\right) < Rank\left(\tilde{H}_{\beta i}\right)$，此时危害$H_{\alpha i}$的排序低于危害$H_{\beta i}$。

**步骤7：** 根据准则$c_{i} \in C$，使用公式(8.4)计算排列$P_{g}$中每对$(H_{\alpha}, H_{\beta})$的一致或不一致指数$I_{i}^{g}\left(H_{\alpha}, H_{\beta}\right)$。

$$I_{i}^{g}(H_{\alpha}, H_{\beta}) = Rank(H_{\alpha}) - Rank(H_{\beta}) \qquad\qquad\qquad\qquad (8.4)$$

同时，准则$c_{i} \in C$的一致/不一致指数$I_{i}^{g}$计算如下：

$$I_{i}^{g} = \sum_{H_{\alpha}, H_{\beta} \in H} I_{i}^{g}(H_{\alpha}, H_{\beta}) = \sum_{H_{\alpha}, H_{\beta} \in H} \left( Rank\left(\tilde{H}_{\alpha}\right) - Rank\left(\tilde{H}_{\beta}\right) \right) \qquad\qquad\qquad (8.5)$$

**步骤8：** 由OHS专家获得每个参数的权重。然后，计算$n$th排列中每对危害的加权一致/不一致指数$I_{i}^{g}\left(H_{\alpha}, H_{\beta}\right) \cdot w_{i}$。

$$I^{g}(H_{\alpha}, H_{\beta}) = \sum_{i=1}^{m} I_{i}^{g}(H_{\alpha}, H_{\beta}) \cdot w_{i}$$
$$= \sum_{i=1}^{m} I_{i}^{g} \left( Rank\left(\tilde{H}_{\alpha}\right) - Rank\left(\tilde{H}_{\beta}\right) \right) \cdot w_{i} \qquad\qquad\qquad (8.6)$$

**步骤9：** 使用公式(8.7)计算详细的一致/不一致指数$I^{g}$。

$$I^{g} = \sum_{H_{\alpha}, H_{\beta} \in H} \sum_{i=1}^{m} I_{i}^{g}(H_{\alpha}, H_{\beta}) \cdot w_{i}$$



### 8.1 区间二型模糊QUALIFLEX (IT2FQUALIFLEX)

![](img/0bf375213233b9d6406aa7c2e8bb4cdf_149_0.png)

**图 8.1** 所提方法的主要步骤

$$= \sum_{H_\alpha, H_\beta \in H} \sum_{i=1}^{m} I_i^g \left( Rank\left( \tilde{H}_\alpha \right) - Rank\left( \tilde{H}_\beta \right) \right) \cdot w_i$$

然后，使用排名值的计算（使用公式8.3）来比较所有排列的详细一致性指标和非一致性指标：

$$Rank(I^g) = Rank\left( \sum_{H_\alpha, H_\beta \in H} \sum_{i=1}^{m} I_i^g(H_\alpha, H_\beta) \cdot w_i \right)$$
$$= Rank\left( \sum_{H_\alpha, H_\beta \in H} \sum_{i=1}^{m} I_i^g(Rank(H_{\alpha i}) - Rank(H_{\beta i})) \cdot w_i \right)$$
$$\text{对于 } g = 1, 2, \dots, n!.$$

使用最大的$Rank(I^g)$来确定用于风险评估的危害的最佳排序。我们在图8.1中展示了所提方法的主要步骤。

### 8.2 案例研究

在应用所提方法时，我们以镀铬单元为例进行了案例研究。该案例研究此前已在文献[6]中研究过。当前研究与文献[6]的不同之处在于涵盖了所提出的方法论。文献[6]提出了基于三角模糊数的模糊AHP和模糊VIKOR方法。因此，现有工作在方法论方面确实是新颖的，并且在案例研究演示的范围和边界方面与文献[6]不同。作为该方法的主要工具，使用IT2QUALIFLEX对危害及其相关风险进行排序。下文将逐步介绍所提方法在该问题上的应用。

#### 8.2.1 应用结果

在第1步中，我们有六个危害 H = {H-1, H-2, H-3, H-4, H-5 和 H-6}，并使用3个不同的Fine-Kinney参数：概率（P）、暴露（E）和后果（C）来评估危害。此外，关于电镀单元的风险列表已在表8.1中提供。这些参数的权重来源于文献[6]，即 $w_P = 0.289$，$w_E = 0.293$，$w_C = 0.418$。在第2步中，选择六点语言变量（见表8.2）来评估危害风险，并将其转换为IT2FNs。该量表源自Celik等人[7]。使用表8.2中的术语，获得了表8.3中给出的评估，以构建模糊聚合决策矩阵。在第3步中，使用语言变量根据三个参数对六个危害进行了评估。在第4步中，将语言变量转换为IT2FNs。然后，获得了决策矩阵 $E_c$。危害的平均IT2F值如表8.4所示。

**表 8.1** 镀铬单元的危害识别清单

| 编号 | 危害识别 |
|---|---|
| 危害-1 | 通风不足 |
| 危害-2 | 电气危害 |
| 危害-3 | 光线问题（过亮、光照不足） |
| 危害-4 | 易燃、易燃易爆环境 |
| 危害-5 | 化学液体 + 气体（酒精、焊接气体等）暴露 |
| 危害-6 | 专业能力/经验 |

**表 8.2** 用于评估危害的量表

| 语言术语 | 区间二型模糊数 |
|---|---|
| 差 (P) | ((0, 1, 1, 3; 1, 1), (0.5, 1, 1, 2; 0.9, 0.9)) |
| 中等偏差 (MP) | ((1, 3, 3, 5; 1, 1), (2, 3, 3, 4; 0.9, 0.9)) |
| 中等 (M) | ((3, 5, 5, 7; 1, 1), (4, 5, 5, 6; 0.9, 0.9)) |
| 中等偏好 (MG) | ((5, 7, 7, 9; 1, 1), (6, 7, 7, 8; 0.9, 0.9)) |
| 好 (G) | ((7, 9, 9, 10; 1, 1), (8, 9, 9, 9.5; 0.9, 0.9)) |
| 非常好 (VG) | ((9, 10, 10, 10; 1, 1), (9.5, 10, 10, 10; 0.9, 0.9)) |

**表 8.3** 来自OHS专家共识的语言初始决策矩阵

| 危害编号 | 危害-1 | 危害-2 | 危害-3 | 危害-4 | 危害-5 | 危害-6 |
|---|---|---|---|---|---|---|
| 概率 | MG | MG | M | G | MG | M |
| 暴露 | VG | MP | M | G | G | MP |
| 后果 | M | G | MG | G | MG | MG |

**表 8.4** 平均IT2F值

| 危害编号 | 危害-1 | 危害-2 |
|---|---|---|
| 概率 | ((5, 7, 7, 9; 1, 1), (6, 7, 7, 8; 0.9, 0.9)) | ((5, 7, 7, 9; 1, 1), (6, 7, 7, 8; 0.9, 0.9)) |
| 暴露 | ((9, 10, 10, 10; 1, 1), (9.5, 10, 10, 10; 0.9, 0.9)) | ((1, 3, 3, 5; 1, 1), (2, 3, 3, 4; 0.9, 0.9)) |
| 后果 | ((3, 5, 5, 7; 1, 1), (4, 5, 5, 6; 0.9, 0.9)) | ((7, 9, 9, 10; 1, 1), (8, 9, 9, 9.5; 0.9, 0.9)) |
| 危害编号 | 危害-3 | 危害-4 |
| 概率 | ((3, 5, 5, 7; 1, 1), (4, 5, 5, 6; 0.9, 0.9)) | ((7, 9, 9, 10; 1, 1), (8, 9, 9, 9.5; 0.9, 0.9)) |
| 暴露 | ((3, 5, 5, 7; 1, 1), (4, 5, 5, 6; 0.9, 0.9)) | ((7, 9, 9, 10; 1, 1), (8, 9, 9, 9.5; 0.9, 0.9)) |
| 后果 | ((5, 7, 7, 9; 1, 1), (6, 7, 7, 8; 0.9, 0.9)) | ((7, 9, 9, 10; 1, 1), (8, 9, 9, 9.5; 0.9, 0.9)) |
| 危害编号 | 危害-5 | 危害-6 |
| 概率 | ((5, 7, 7, 9; 1, 1), (6, 7, 7, 8; 0.9, 0.9)) | ((3, 5, 5, 7; 1, 1), (4, 5, 5, 6; 0.9, 0.9)) |
| 暴露 | ((7, 9, 9, 10; 1, 1), (8, 9, 9, 9.5; 0.9, 0.9)) | ((1, 3, 3, 5; 1, 1), (2, 3, 3, 4; 0.9, 0.9)) |
| 后果 | ((5, 7, 7, 9; 1, 1), (6, 7, 7, 8; 0.9, 0.9)) | ((5, 7, 7, 9; 1, 1), (6, 7, 7, 8; 0.9, 0.9)) |

在第5步中，计算了$E_c$中每个危害的排名值$Rank\left(\widetilde{R}_{ij}\right)$。在第6步中，对于每个危害，必须测试排名的$P_g=720 (= 6!)$种排列。在第7步中，对于每个排列$P_l$中的每对危害($H_{\alpha}, H_{\beta}$)，必须计算每个准则$c_j$下的一致性指标和非一致性指标$I^1_j\left(H_{\alpha}, H_{\beta}\right)$。例如，表8.5显示了七种组合$P_{720}\left(H_1, H_2, H_3, H_4, H_5, H_6\right)$排列下，一致性指标和非一致性指标$I^1_j\left(H_1, H_2\right)$的结果。

然后，我们计算了$P_l$中每对$(R_{\alpha}, R_{\beta})$的$I^g_i\left(R_{\alpha}, R_{\beta}\right) \times W_j$值和$I^g\left(R_{\alpha}, R_{\beta}\right)$。在此步骤中，我们计算了三个参数下$15 \times 720$个$I^g_i\left(R_{\alpha}, R_{\beta}\right) .W_j$值。在第9步中，计算了每个$P_g$的详细一致性指标和非一致性指标。共有$P_g = 720 (= 6!)$种排列。此外，对排名前20的排列$P_g$计算了排名值$Rank(I^g)$，结果见表8.6。然后，排名值按降序排列。最佳排列为$P^{288} = (H-4, H-5, H-1, H-2, H-3, H-6)$。研究结果表明，最重要的三个风险是：易燃、易燃易爆环境（危害-4）、化学液体 + 气体（酒精、焊接气体等）暴露（危害-5）和通风不足（危害-1）。

**表 8.5** P-20的一致性/非一致性指标结果

| | $I_j^{20}(H - 1, H - 2)$ | $I_j^{20}(H - 1, H - 3)$ | $I_j^{20}(H - 1, H - 4)$ | $I_j^{20}(H - 1, H - 5)$ | $I_j^{20}(H - 1, H - 6)$ |
|---|---|---|---|---|---|
| 概率 | -11.50 | -22.46 | 0 | -11.50 | -11.50 |
| 暴露 | -33.97 | -33.97 | -11.51 | 0 | -40.10 |
| 后果 | 0 | -10.96 | 0 | -10.96 | 11.50 |
| | $I_j^{20}(H - 2, H - 3)$ | $I_j^{20}(H - 2, H - 4)$ | $I_j^{20}(H - 2, H - 5)$ | $I_j^{20}(H - 2, H - 6)$ | $I_j^{20}(H - 3, H - 4)$ |
| 概率 | -10.96 | 11.50 | 0 | -6.14 | 22.46 |
| 暴露 | 0 | 22.46 | 33.97 | -10.96 | 22.46 |
| 后果 | -10.96 | 0 | -10.96 | 11.50 | 10.96 |
| | $I_j^{20}(H - 3, H - 5)$ | $I_j^{20}(H - 3, H - 6)$ | $I_j^{20}(H - 4, H - 5)$ | $I_j^{20}(H - 4, H - 6)$ | $I_j^{20}(H - 5, H - 6)$ |
| 概率 | 10.96 | 10.96 | -11.50 | -11.50 | 0 |
| 暴露 | 33.97 | -6.14 | 11.51 | -28.60 | -40.11 |
| 后果 | 0 | 22.46 | -10.96 | 11.50 | 22.46 |

**表 8.6** 由所提方法得到的最终风险得分和排序

| | 排列 | 排名值 |
|---|---|---|
| P288 | (H-4, H-5, H-1, H-2, H-3, H-6) | 867.317 |
| P282 | (H-4, H-5, H-2, H-1, H-3, H-6) | 837.184 |
| P348 | (H-4, H-1, H-5, H-2, H-3, H-6) | 830.406 |
| P287 | (H-4, H-5, H-1, H-2, H-6, H-3) | 825.125 |
| P286 | (H-4, H-5, H-1, H-3, H-2, H-6) | 809.913 |
| P281 | (H-4, H-5, H-2, H-1, H-6, H-3) | 794.992 |
| P347 | (H-4, H-1, H-5, H-2, H-6, H-3) | 788.214 |
| P346 | (H-4, H-1, H-5, H-3, H-2, H-6) | 773.001 |
| P324 | (H-4, H-2, H-5, H-1, H-3, H-6) | 770.139 |
| P168 | (H-5, H-4, H-1, H-2, H-3, H-6) | 769.249 |
| P358 | (H-4, H-1, H-2, H-5, H-3, H-6) | 763.361 |
| P280 | (H-4, H-5, H-2, H-3, H-1, H-6) | 749.645 |
| P162 | (H-5, H-4, H-2, H-1, H-3, H-6) | 739.116 |
| P334 | (H-4, H-2, H-1, H-5, H-3, H-6) | 733.227 |
| P323 | (H-4, H-2, H-5, H-1, H-6, H-3) | 727.947 |
| P167 | (H-5, H-4, H-1, H-2, H-6, H-3) | 727.057 |
| P284 | (H-4, H-5, H-1, H-6, H-2, H-3) | 725.529 |
| P276 | (H-4, H-5, H-3, H-1, H-2, H-6) | 722.374 |
| P357 | (H-4, H-1, H-2, H-5, H-6, H-3) | 721.169 |
| P166 | (H-5, H-4, H-1, H-3, H-2, H-6) | 711.844 |
| P285 | (H-4, H-5, H-1, H-3, H-6, H-2) | 710.316 |
| P161 | (H-5, H-4, H-2, H-1, H-6, H-3) | 696.924 |
| P660 | (H-1, H-4, H-5, H-2, H-3, H-6) | 695.426 |
| P274 | (H-4, H-5, H-3, H-2, H-1, H-6) | 692.241 |
| P333 | (H-4, H-2, H-1, H-5, H-6, H-3) | 691.035 |
| P344 | (H-4, H-1, H-5, H-6, H-2, H-3) | 688.617 |
| P322 | (H-4, H-2, H-5, H-3, H-1, H-6) | 682.600 |
| P345 | (H-4, H-1, H-5, H-3, H-6, H-2) | 673.404 |
| P283 | (H-4, H-5, H-1, H-6, H-3, H-2) | 668.124 |
| P278 | (H-4, H-5, H-2, H-6, H-1, H-3) | 665.261 |



#### 8.2.2 结果的验证研究

在本小节中，我们将对获得的排名结果提供一些验证测试。作为第一个验证研究，我们将现有方法（基于Fine-Kinney方法的IT2FQUALIFLEX）的结果与经典的Fine-Kinney方法进行了比较研究。随后，我们观察了危险等级排名的变化。结果如图8.2所示。

从图8.2中可以看出，两种方法都得出，Hazard-4被排名为最关键的危害，其次是Hazard-5。同样可以看到，最不重要的三个危害（Hazard-2、Hazard-3和Hazard-6）在两种方法中是相同的。

### 8.3 所提方法的Python实现

```python
## 第8章
### 导入所需库
import numpy as np
import itertools as it
### 设置初始变量
n_criteria = 3
n_hazard = 6
nf_scores = 6  # 语言值数量
nf_values = 12  # 模糊值数量
max_fuzzy_score = 10

criteria_weight = [0.289, 0.293, 0.418]  # P, E, S
d = [1, 1, 0.9, 0.9]  # 程度

fuzzy_scores = [
    ["P", 0, 1, 1, 3, d[0], d[1], 0.5, 1, 1, 2, d[2], d[3]],  # Poor (P)
    ["MP", 1, 3, 3, 5, d[0], d[1], 2, 3, 3, 4, d[2], d[2]],  # Medium Poor (MP)
    ["M", 3, 5, 5, 7, d[0], d[1], 4, 5, 5, 6, d[2], d[2]],  # Medium (M)
    ["MG", 5, 7, 7, 9, d[0], d[1], 6, 7, 7, 8, d[2], d[2]],  # Medium Good (MG)
    ["G", 7, 9, 9, 10, d[0], d[1], 8, 9, 9, 9.5, d[2], d[2]],  # Good (G)
    ["VG", 9, 10, 10, 10, d[0], d[1], 9.5, 10, 10, 10, d[2], d[2]]  # Very Good (VG)
]
### ehe: 第一个专家的危害评估
ehe = [
    # Hazard ID, Probability, Exposure, Consequence
    ["Hazard-1", "MG", "VG", "M"],
    ["Hazard-2", "MG", "MP", "G"],
    ["Hazard-3", "M", "M", "MG"],
    ["Hazard-4", "G", "G", "G"],
    ["Hazard-5", "MG", "G", "MG"],
    ["Hazard-6", "M", "MP", "MG"]
]

def print_result(best_perm, perm_val):
    best_perm = np.asarray(best_perm)
    print('Hazard Id, Rank')
    for ix in range(0, len(best_perm)):
        print(ehe[ix][0], ', ', int(np.asarray(np.where(best_perm == ix))) + 1)
    print('The Best Permutation [Hazard-]', best_perm + 1)
    print('The Best Permutation Distance:', perm_val)
```

```python
### 归一化模糊分数
### nfs: 归一化后的模糊分数
nfs = [fs.copy() for fs in fuzzy_scores]
for i in range(0, nf_scores):
    for j in range(1, nf_values + 1):
        if j == 5 or j == 6 or j == 11 or j == 12:
            continue
        nfs[i][j] /= max_fuzzy_score

### 初始化矩阵
idm = []  # 初始决策矩阵
for hz in ehe:
    temp_list_1 = []

    for cr in range(0, n_criteria):
        ix = 0
        for fs in fuzzy_scores:
            if hz[cr + 1] == fs[0]:
                temp_list_1.append(fs[1:])
                ix += 1
    idm.append(temp_list_1)

mean_val = np.zeros([n_hazard, n_criteria], dtype=float)
std_val = np.zeros([n_hazard, n_criteria], dtype=float)
membership_val = np.zeros([n_hazard, n_criteria], dtype=float)
for ix_hz in range(0, n_hazard):
    for ix_cr in range(0, n_criteria):
        for ix in [0, 1, 2, 6, 7, 8]:
            mean_val[ix_hz][ix_cr]+=np.mean(idm[ix_hz][ix_cr][ix+0:ix+2])
            std_val[ix_hz][ix_cr]+=np.std(idm[ix_hz][ix_cr][ix+0:ix+2])
        std_val[ix_hz][ix_cr] += np.std(idm[ix_hz][ix_cr][0:4])
        std_val[ix_hz][ix_cr] += np.std(idm[ix_hz][ix_cr][6:10])
        std_val[ix_hz][ix_cr] = std_val[ix_hz][ix_cr] / 4
        membership_val[ix_hz][ix_cr] = idm[ix_hz][ix_cr][4] \
                                       + idm[ix_hz][ix_cr][5] \
                                       + idm[ix_hz][ix_cr][10] \
                                       + idm[ix_hz][ix_cr][11]

distance = mean_val - std_val + membership_val

comb = []
perm = list(it.permutations(range(0, n_hazard)))
for pr in perm:
    for cm in it.combinations(pr, 2):
        comb.append(list(cm))
```

```python
perm_size = len(perm)
comb_size = len(comb)
### wpd: 加权配对距离
wpd = np.ones([n_criteria, comb_size, nf_values], dtype=float)
for cr in range(0, n_criteria):
    for cm in range(0, comb_size):
        delta_dist = distance[comb[cm][0]][cr] - distance[comb[cm][1]][cr]
        for ix in [0, 1, 2, 3, 6, 7, 8, 9]:
            wpd[cr][cm][ix] = delta_dist * criteria_weight[cr]
        counter = 0
        for ix in [4, 5, 10, 11]:
            wpd[cr][cm][ix] = d[counter]
            counter = counter + 1

### spd: 配对距离和
spd = np.sum(wpd, axis=0)
spd2 = np.reshape(spd, [perm_size, int(comb_size / perm_size), nf_values])
spd3 = np.sum(spd2, axis=1)
for pr in range(0, perm_size):
    counter = 0
    for ix in [4, 5, 10, 11]:
        spd3[pr][ix] = d[counter]
        counter = counter + 1

f_mean_val = np.zeros([perm_size, 1], dtype=float)
f_std_val = np.zeros([perm_size, 1], dtype=float)
f_membership_val = np.zeros([perm_size, 1], dtype=float)
for ix_pr in range(0, perm_size):
    for ix in [0, 1, 2, 6, 7, 8]:
        f_mean_val[ix_pr] += np.mean(spd3[ix_pr][ix + 0:ix + 2])
        f_std_val[ix_pr] += np.std(spd3[ix_pr][ix + 0:ix + 2])
    f_std_val[ix_pr] += np.std(spd3[ix_pr][0:4])
    f_std_val[ix_pr] += np.std(spd3[ix_pr][6:10])
    f_std_val[ix_pr] = f_std_val[ix_pr] / 4
    f_membership_val[ix_pr] = spd3[ix_hz][4] + spd3[ix_hz][5] \
                           + spd3[ix_hz][10] + spd3[ix_hz][11]
f_distance = f_mean_val - f_std_val + f_membership_val

best_ix = np.argmax(f_distance)
best = perm[best_ix]
print_result(best, f_distance[best_ix])
```

```
输出：
Hazard Id, Rank
Hazard-1 , 3
Hazard-2 , 4
Hazard-3 , 5
Hazard-4 , 1
Hazard-5 , 2
Hazard-6 , 6
The Best Permutation [Hazard-] [4 5 1 2 3 6]
The Best Permutation Distance: [867.317432]
```

### 参考文献

1.  Paelinck, J. H. P. (1976). 定性多标准分析、环境保护与多区域发展。*区域科学协会论文集*, *36*, 59–74.
2.  Alinezhad, A., & Khalili, J. (2019). QUALIFLEX方法。载于*多属性决策（MADM）新方法与应用*（第41–46页）。Springer, Cham.
3.  Chen, T. Y., Chang, C. H., & Lu, J. F. R. (2013). 基于区间二型模糊集的扩展QUALIFLEX方法及其在医疗决策中的应用。*欧洲运筹学杂志*, *226*(3), 615–625.
4.  Lee, L. W., Chen, S. M. (2008). 基于TOPSIS方法扩展和区间二型模糊集的模糊多属性群体决策。载于*第七届机器学习与控制论国际会议论文集*（第3260–3265页）。台北。2008年7月12–15日检索。
5.  Chen, S. M., & Lee, L. W. (2010). 基于区间二型TOPSIS方法的模糊多属性群体决策。*专家系统及其应用*, *37*(4), 2790–2798.
6.  Gul, M., Guven, B., & Guneri, A. F. (2018). 一种使用FAHP-FVIKOR集成的新型基于Fine-Kinney的风险评估框架。*过程工业损失预防杂志*, *53*, 3–16.
7.  Celik, E., Aydin, N., & Gumus, A. T. (2014). 一种用于轨道交通网络的多属性客户满意度评估方法：土耳其伊斯坦布尔的真实案例研究。*交通政策*, *36*, 283–293.
8.  Wang, J. C., Tsao, C. Y., & Chen, T. Y. (2015). 一种基于似然的QUALIFLEX方法，采用区间二型模糊集进行多标准决策分析。*软计算*, *19*(8), 2225–2243.
9.  Zhang, X. (2016). 多标准毕达哥拉斯模糊决策分析：基于接近度指数的层次QUALIFLEX方法。*信息科学*, *330*, 104–124.
10. Chen, T. Y. (2014). 一种采用基于似然比较方法的区间值直觉模糊QUALIFLEX方法，用于多标准决策分析。*信息科学*, *261*, 149–169.
11. Li, J., & Wang, J. Q. (2017). 一种概率犹豫模糊环境下的扩展QUALIFLEX方法，用于选择绿色供应商。*国际模糊系统杂志*, *19*(6), 1866–1879.
12. Zhang, X., & Xu, Z. (2015). 采用基于符号距离比较方法的犹豫模糊QUALIFLEX方法，用于多标准决策分析。*专家系统及其应用*, *42*(2), 873–884.
13. Zhang, X., Xu, Z., & Liu, M. (2016). 犹豫梯形模糊QUALIFLEX方法及其在绿色供应链倡议评估中的应用。*可持续性*, *8*(9), 952.
14. Chen, T. Y. (2013). 一种基于区间值直觉模糊集的多标准群体决策数据构建过程及基于QUALIFLEX的方法。*国际信息技术与决策杂志*, *12*(03), 425–467.
15. Demirel, H., Akyuz, E., Celik, E., & Alarcin, F. (2019). 一种区间二型模糊QUALIFLEX方法，用于衡量船上压载水处理（BWT）系统的性能有效性。*船舶与近海结构*, *14*(7), 675–683.
16. Gumus, A. T., Aydin, N., Celik, E. (2014). 使用基于区间二型梯形模糊数的QUALIFLEX方法评估伊斯坦布尔轨道交通线路的乘客满意度。载于*CIE 2014—第44届计算机与工业工程国际会议与IMSS 2014—第9届智能制造与服务系统国际研讨会，信息、制造和服务系统发展社会影响联合国际研讨会—论文集*（第343–357页）。土耳其伊斯坦布尔。
17. Celik, E., Gul, M., Aydin, N., Gumus, A. T., & Guneri, A. F. (2015). 一种基于区间二型模糊集的多标准决策方法综合评述。*知识基系统*, *85*, 329–341.



18. Mendel, J. M., John, R. I., & Liu, F. L. (2006). 区间型二型模糊逻辑系统详解。*IEEE 模糊系统汇刊*, *14*(6), 808–821.

19. Zhang, Z. (2017). 基于似然比较法的区间值犹豫模糊QUAL-IFLEX多准则决策方法。*神经计算与应用*, *28*(7), 1835–1854.

## 第9章
基于Fine-Kinney的区间型二型模糊VIKOR职业风险评估

**摘要** 本章中，我们利用区间型二型模糊VIKOR (IT2FVIKOR) 改进了Fine-Kinney职业风险评估方法。VIKOR是由Opricovic (1998) 提出的一种折衷多属性决策方法。与其他基于折衷解的方法类似，它考虑的是最接近理想解的方案。在本章中，我们将区间型二型模糊集 (IT2FSs) 引入VIKOR，因为它能很好地反映决策中的不确定性。基于Fine-Kinney概念的IT2FVIKOR算法为职业健康安全风险评估提供了一种有用且可靠的方法。除了提出这一新方法外，本研究还在某枪厂的枪械与步枪枪管外表面氧化着色单元进行了案例研究。研究中还包含了验证和敏感性分析。最后，所提方法在Python中实现。

#### 9.1 区间型二型模糊VIKOR (IT2FVIKOR)

在定义所提出的IT2FVIKOR之前，首先对经典VIKOR方法进行概述。

##### 9.1.1 VIKOR方法

经典的VIKOR方法最初由[1]提出。它使用一个参数权重矩阵和一个决策矩阵，决策矩阵包含危害因素、参数及其相应的性能度量。
VIKOR的主要步骤如下 [2]：

- 1. 建立问题并构建包含备选方案和准则的决策矩阵，
- 2. 定义所有参数函数的最差值和最佳值，
- 3. 计算VIKOR特有的S值和R值，
- 4. 根据步骤2中计算的S和R值计算Q值，
- 5. 使用S、R和Q的值按降序对危害因素进行排序
- 6. 在满足两个条件（可接受优势和可接受稳定性）的情况下，提出一个折衷解。

##### 9.1.2 提出的基于Fine-Kinney并使用IT2FVIKOR的方法

IT2FVIKOR基于一个折衷解 [1, 3, 4]，该解提供了最大群体效用。二元组模糊数 [8]、区间值模糊集 [5]、三角直觉模糊数 [7] 以及与灰色关联分析结合的区间值模糊 [6] 均已与VIKOR集成。由于二型模糊集具有额外的自由度，它们比一型模糊集能反映更多的不确定性。[9-12]。本章提出IT2FVIKOR，旨在从职业健康安全 (OHS) 的角度对危害因素及相关风险进行优先级排序。在OHS风险评估过程中，假设有$m$个危害因素（出现的危害及相关风险）$\{R_1, R_2, \dots, R_m\}$，$n$个参数（Fine-Kinney概念的风险参数）$\{A_1, A_2, \dots, A_n\}$以及$L$位OHS专家$\mathrm{E} \{E_1, E_2, \dots, E_L\}$。

IT2FSVIKOR的详细步骤如下 [13]：

**步骤1：** 使用公式 (9.1) 计算参数的重要性权重。

$$A_n = \left( \tilde{a}_{j}^{k} \right)_{n \times 1} = \begin{array}{l} A_1 \left[ \tilde{a}_{1}^{k} \\ A_2 \left[ \tilde{a}_{2}^{k} \\ \vdots \quad \cdots \\ A_n \left[ \tilde{a}_{n}^{k} \end{array} \qquad (9.1)$$

其中 $\tilde{\tilde{a}}_{j} = \left( \frac{\tilde{a}_{j}^{1} \oplus \tilde{a}_{j}^{2} \oplus \dots \oplus \tilde{a}_{j}^{L}}{L} \right)$，$\tilde{\tilde{a}}_{j}$ 是一个IT2FS，$1 \le i \le m$，$1 \le j \le n$，$1 \le k \le L$。

**步骤2：** 同样使用公式 (9.2) 计算危害因素的平均IT2F值。

$$E_c = \left( \tilde{e}_{ij}^{k} \right)_{n \times m} = \begin{array}{l} \qquad \quad R_1 \quad R_2 \quad \cdots \quad R_m \\ A_1 \left[ \tilde{e}_{11}^{k} \quad \tilde{e}_{12}^{k} \quad \cdots \quad \tilde{e}_{1m}^{k} \\ A_2 \left[ \tilde{e}_{21}^{k} \quad \tilde{e}_{22}^{k} \quad \cdots \quad \tilde{e}_{2m}^{k} \\ \vdots \quad \vdots \quad \vdots \quad \vdots \\ A_n \left[ \tilde{e}_{n1}^{k} \quad \tilde{e}_{n2}^{k} \quad \cdots \quad \tilde{e}_{nm}^{k} \end{array} \qquad (9.2)$$

其中 $\tilde{\tilde{e}}_{ij} = \left( \frac{\tilde{e}_{ij}^{1} \oplus \tilde{e}_{ij}^{2} \oplus \dots \oplus \tilde{e}_{ij}^{L}}{L} \right)$。

**步骤3：** 加权IT2F决策矩阵计算如下：

$\tilde{V} = \left[\tilde{\tilde{v}}_{ij}\right]_{m\times n}$ (9.3)

其中

$\tilde{\tilde{v}}_{ij} = \tilde{\tilde{a}}_j \otimes \tilde{\tilde{e}}_{ij} = \left(\begin{array}{l} \left(f_{i1}^U, f_{i2}^U, f_{i3}^U, f_{i4}^U; H_1\left(\tilde{F}_i^U\right), H_2\left(\tilde{F}_i^U\right)\right), \\ \left(f_{i1}^L, f_{i2}^L, f_{i3}^L, f_{i4}^L; H_1\left(\tilde{F}_i^L\right), H_2\left(\tilde{F}_i^L\right)\right) \end{array}\right)$

**步骤4：** 计算IT2FN下限和上限参考点的负理想解 $(N^{e-})$ 和正理想解 $(P^{e*}, P^{v*})$ [14]。

$N^{e-} = \left\{\tilde{\tilde{e}}_{ij}, \tilde{\tilde{e}}_{ij}, \dots, \tilde{\tilde{e}}_{ij}\right\} = \left\{\min_i \tilde{\tilde{e}}_{ij} \mid j \in Benefit\right\}$

$N^{e-} = \left(\begin{array}{l} \left(e_{i1}^{U-}, e_{i2}^{U-}, e_{i3}^{U-}, e_{i4}^{U-}; \min H_1\left(\tilde{E}_i^U\right), \min H_2\left(\tilde{E}_i^U\right)\right), \\ \left(e_{i1}^{L-}, e_{i2}^{L-}, e_{i3}^{L-}, e_{i4}^{L-}; \min H_1\left(\tilde{E}_i^L\right), \min H_2\left(\tilde{E}_i^L\right)\right) \end{array}\right)$

$P^{e*} = \left\{\tilde{\tilde{e}}_{ij}^*, \tilde{\tilde{e}}_{ij}^*, \dots, \tilde{\tilde{e}}_{ij}^*\right\} = \left\{\max_i \tilde{\tilde{e}}_{ij} \mid j \in Benefit\right\}$

$P^{e*} = \left(\begin{array}{l} \left(e_{i1}^{U*}, e_{i2}^{U*}, e_{i3}^{U*}, e_{i4}^{U*}; \max H_1\left(\tilde{E}_i^U\right), \max H_2\left(\tilde{E}_i^U\right)\right), \\ \left(e_{i1}^{L*}, e_{i2}^{L*}, e_{i3}^{L*}, e_{i4}^{L*}; \max H_1\left(\tilde{E}_i^L\right), \max H_2\left(\tilde{E}_i^L\right)\right) \end{array}\right)$

$P^{v*} = \left\{\tilde{\tilde{v}}_{ij}^*, \tilde{\tilde{v}}_{ij}^*, \dots, \tilde{\tilde{v}}_{ij}^*\right\} = \left\{\max_i \tilde{\tilde{v}}_{ij} \mid j \in Benefit\right\}$

$P^{v*} = \left(\begin{array}{l} \left(f_{i1}^{U*}, f_{i2}^{U*}, f_{i3}^{U*}, f_{i4}^{U*}; \max H_1\left(\tilde{F}_i^U\right), \max H_2\left(\tilde{F}_i^U\right)\right), \\ \left(f_{i1}^{L*}, f_{i2}^{L*}, f_{i3}^{L*}, f_{i4}^{L*}; \max H_1\left(\tilde{F}_i^L\right), \max H_2\left(\tilde{F}_i^L\right)\right) \end{array}\right)$

接下来，计算每个危害因素的最差组得分 ($R_i$) 和平均组得分 ($S_i$)。

$R_i = \max_j \left(\frac{1}{2}(S_{ij}^U + S_{ij}^L)\right), \forall i = 1, \dots, m$ (9.4)

$S_i = \sum_{j=1}^n \frac{1}{2}(S_{ij}^U + S_{ij}^L), \forall i = 1, \dots, m$ (9.5)

其中

$$S_{ij}^{U}=\sum_{j} \frac{\sqrt{\frac{1}{4} \sum_{k=1}^{4}\left[\left(f_{i 1}^{U *}-f_{i 4}^{U}\right)^{2}+\left(f_{i 2}^{U *}-f_{i 3}^{U}\right)^{2}+\left(f_{i 3}^{U *}-f_{i 2}^{U}\right)^{2}+\left(f_{i 4}^{U *}-f_{i 1}^{U}\right)^{2}\right]}}{\sqrt{\frac{1}{4} \sum_{k=1}^{4}\left[\left(e_{i 1}^{U *}-e_{i 4}^{U-}\right)^{2}+\left(e_{i 2}^{U *}-e_{i 3}^{U-}\right)^{2}+\left(e_{i 3}^{U *}-e_{i 2}^{U-}\right)^{2}+\left(e_{i 4}^{U *}-e_{i 1}^{U-}\right)^{2}\right]}},$$

$$\forall i=1, \ldots, m$$

$$S_{ij}^{L}=\sum_{j} \frac{\sqrt{\frac{1}{4} \sum_{k=1}^{4}\left[\left(f_{i 1}^{L *}-f_{i 4}^{L}\right)^{2}+\left(f_{i 2}^{L *}-f_{i 3}^{L}\right)^{2}+\left(f_{i 3}^{L *}-f_{i 2}^{L}\right)^{2}+\left(f_{i 4}^{L *}-f_{i 1}^{L}\right)^{2}\right]}}{\sqrt{\frac{1}{4} \sum_{k=1}^{4}\left[\left(e_{i 1}^{L *}-e_{i 4}^{L-}\right)^{2}+\left(e_{i 2}^{L *}-e_{i 3}^{L-}\right)^{2}+\left(e_{i 3}^{L *}-e_{i 2}^{L-}\right)^{2}+\left(e_{i 4}^{L *}-e_{i 1}^{L-}\right)^{2}\right]}},$$

$$\forall i=1, \ldots, m$$

**步骤5：** 根据公式 (9.6) 使用 $S_{i}$ 和 $R_{i}$ 计算 $Q_{i}$。

$$Q_{i}=\nu \frac{\left(S_{i}-S^{*}\right)}{\left(S^{-}-S^{*}\right)}+(1-\nu) \frac{\left(R_{i}-R^{*}\right)}{\left(R^{-}-R^{*}\right)}$$

其中 $S^{*}=\min _{i} S_{i}, S^{-}=\max _{i} S_{i}, R^{*}=\min _{i} R_{i}, R^{-}=\max _{i} R_{i}$，且 $\nu \in[0,1]$ 是最大群体效用决策策略的权重。如果满足两个条件，则选择最小的 $Q_{i}$ 作为折衷解 [1]。

图9.1展示了所提方法的主要步骤。

![](img/0bf375213233b9d6406aa7c2e8bb4cdf_163_0.png)



### 9.2 案例研究

在应用所提方法时，我们以某枪厂枪管与步枪枪管外部表面氧化和着色单元的职业风险评估为例进行案例研究。该案例研究此前已在文献[15]中进行过探讨。然而，该研究将经典的一型模糊集与VIKOR方法相结合。此外，本研究通过涵盖不同的风险参数，与文献[15]有所区别。在文献[15]中，未考虑Fine–Kinney概念。因此，本研究在方法论上确实是新颖的，其案例研究演示的范围和界限也与文献[15]不同。作为该方法的主要工具，我们采用区间二型模糊VIKOR对危害及其相关风险进行排序。下文将逐步阐述所提方法在该问题上的应用。

#### 9.2.1 应用结果

在本应用中，Fine–Kinney的三个参数——概率（$P$）、暴露（$E$）和后果（$C$）——被用于评估危害。关于该枪厂枪管与步枪枪管外部表面氧化和着色单元的风险清单见表9.1。这些参数的权重源于文献[16]，分别为$w_P = 0.289$，$w_E = 0.293$，$w_C = 0.418$。在使用区间二型模糊VIKOR进行优先级排序的过程中，所使用的语言术语见表9.2。该量表来源于Celik等人[17]的研究。使用表中术语时，利用表9.3中给出的评估结果来获得模糊聚合决策矩阵。

遵循第9.1节所述的步骤，我们获得了区间二型模糊VIKOR模型的最终值。使用该模型，计算$S_i$、$R_i$和$Q_i$值，并根据$Q_i$值的升序对危害进行排序（表9.4）。研究结果表明，最关键的三项风险是易燃易爆环境（危害-16）、通风不足（危害-4）和噪音（危害-13）。

#### 9.2.2 结果验证研究

本小节提供了对所得排序结果的一些验证测试。作为第一项验证研究，我们将所提方法（基于Fine–Kinney方法的区间二型模糊VIKOR）的结果与经典的Fine–Kinney方法的结果进行了比较研究。随后，我们观察了危害排序的变化。结果如图9.2所示。

从图9.2可以看出，两种方法均将危害-16评为最关键的危害，其次是危害-4。同时也可以看到，根据这两种方法，最不重要的三个危害（危害-12、危害-10和危害-15）是相同的。当比较两种方法获得的结果时，我们观察到它们之间的排序差异非常小。两种方法之间的斯皮尔曼等级相关系数为0.948。这意味着两种方法的排序之间存在高度相关性。因此，可以认为所提方法在Fine–Kinney领域内适用于职业风险评估。作为第二项验证研究，还在所提方法的结果中实施了通过改变*v*值进行的敏感性分析。上述结果中*v*值取为0.5。分析了*v*值从0到1以0.1为增量变化的情况。因此，研究了十一种不同的场景以观察其变化。此分析旨在解释危害的排名如何根据这些不同场景而变化。敏感性分析的*Q*值结果如图9.3所示。

根据对图9.3的观察：在所有情况下，危害-16均被确定为最关键的危害。我们还分析了最关键的前三个危害，得到以下结果：

-   当*v*值大于0.5时，危害-3的排序趋势（无论上升还是下降）是不稳定的。而当*v*值等于或小于0.4时，所有危害的趋势均稳定。
-   观察到最关键危害（危害-16）和最不严重危害（危害-12）的优先级相对于不同的*v*值在*Q*值方面保持不变。
-   如果决策者达成共识（即*v*等于0.5），危害的最终排序确定为：$Hazard - 16 \succ Hazard - 4 \succ Hazard - 13 \succ \dots \succ Hazard - 15 \succ Hazard - 10 \succ Hazard - 12$。

本章证实，风险排序的结果是一致的。

**表 9.1** 镀铬单元的危害识别清单

| ID | 危害识别 |
| :--- | :--- |
| 危害-1 | 工作区域布局（绊倒、跌倒） |
| 危害-2 | 地面湿滑（跌倒、滑倒、绊倒） |
| 危害-3 | 提升、人工搬运、推、放置、装载 |
| 危害-4 | 通风不足 |
| 危害-5 | 持续站立和安置 |
| 危害-6 | 使用锤子、螺丝刀、剪刀、研磨机工作 |
| 危害-7 | 重复性动作 |
| 危害-8 | 机器及其部件的旋转运动部件（撞击、挤压、压碎） |
| 危害-9 | 电 |
| 危害-10 | 坠落/飞行物体 |
| 危害-11 | 火灾 |
| 危害-12 | 不适宜的气候环境（高温、大风、冰、阵风、冰雹、风暴、严寒） |
| 危害-13 | 噪音 |
| 危害-14 | 使用压碎、挤压和撞击工具工作 |
| 危害-15 | 亮度、过度照明、照明不足 |
| 危害-16 | 易燃易爆环境 |
| 危害-17 | 接触化学液体、酒精、焊接和钎焊气体 |
| 危害-18 | 紧急情况（火灾、地震、洪水等） |
| 危害-19 | 水箱、水池 |
| 危害-20 | 专业能力/经验 |

**表 9.2** 用于评估危害的量表

| 语言术语 | 区间二型模糊数 |
| :--- | :--- |
| 差 (P) | ((0, 1, 1, 3; 1, 1), (0.5, 1, 1, 2; 0.9, 0.9)) |
| 中等偏差 (MP) | ((1, 3, 3, 5; 1, 1), (2, 3, 3, 4; 0.9, 0.9)) |
| 中等 (M) | ((3, 5, 5, 7; 1, 1), (4, 5, 5, 6; 0.9, 0.9)) |
| 中等偏好 (MG) | ((5, 7, 7, 9; 1, 1), (6, 7, 7, 8; 0.9, 0.9)) |
| 好 (G) | ((7, 9, 9, 10; 1, 1), (8, 9, 9, 9.5; 0.9, 0.9)) |
| 很好 (VG) | ((9, 10, 10, 10; 1, 1), (9.5, 10, 10, 10; 0.9, 0.9)) |

**表 9.3** 来自职业健康安全专家共识的语言初始决策矩阵

| 危害 ID | 概率 | 暴露 | 后果 |
| --- | --- | --- | --- |
| 危害-1 | M | VG | M |
| 危害-2 | G | VG | M |
| 危害-3 | MG | VG | M |
| 危害-4 | G | VG | MG |
| 危害-5 | MG | VG | M |
| 危害-6 | MG | G | M |
| 危害-7 | MG | VG | M |
| 危害-8 | M | MP | G |
| 危害-9 | M | P | G |
| 危害-10 | M | P | M |
| 危害-11 | M | VG | MG |
| 危害-12 | M | MP | MP |
| 危害-13 | MG | VG | MG |
| 危害-14 | MG | G | M |
| 危害-15 | M | MP | M |
| 危害-16 | MG | VG | VG |
| 危害-17 | MG | VG | MG |
| 危害-18 | M | MG | MG |
| 危害-19 | MG | VG | M |
| 危害-20 | MG | MG | MG |

**表 9.4** 由所提方法得出的最终风险评分和排名

| 危害 | $S_i$ | $R_i$ | $Q_i$ (v = 0.5) | 排名 | 危害 | $S_i$ | $R_i$ | $Q_i$ (v = 0.5) | 排名 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 危害-1 | 0.608 | 0.301 | 0.524 | 11 | 危害-11 | 0.496 | 0.289 | 0.420 | 6 |
| 危害-2 | 0.425 | 0.301 | 0.396 | 5 | 危害-12 | 0.941 | 0.418 | 1.000 | 15 |
| 危害-3 | 0.497 | 0.301 | 0.446 | 7 | 危害-13 | 0.384 | 0.189 | 0.134 | 3 |
| 危害-4 | 0.313 | 0.189 | 0.083 | 2 | 危害-14 | 0.529 | 0.301 | 0.468 | 8 |
| 危害-5 | 0.497 | 0.301 | 0.446 | 7 | 危害-15 | 0.824 | 0.301 | 0.676 | 13 |
| 危害-6 | 0.529 | 0.301 | 0.468 | 8 | 危害-16 | 0.227 | 0.178 | 0.000 | 1 |
| 危害-7 | 0.497 | 0.301 | 0.446 | 7 | 危害-17 | 0.384 | 0.189 | 0.134 | 3 |
| 危害-8 | 0.612 | 0.289 | 0.501 | 10 | 危害-18 | 0.584 | 0.289 | 0.481 | 9 |
| 危害-9 | 0.671 | 0.293 | 0.551 | 12 | 危害-19 | 0.497 | 0.301 | 0.446 | 7 |
| 危害-10 | 0.883 | 0.301 | 0.717 | 14 | 危害-20 | 0.472 | 0.189 | 0.195 | 4 |



### 9.3 所提方法的Python实现

```python
## 第9章
### 导入所需的库
import numpy as np

### 设置初始变量
n_criteria = 3
n_hazards = 20
nf_scores = 6  # 语言术语数量
nf_values = 12  # 模糊值数量
max_fuzzy_score = 10

criteria_weight = [0.289, 0.293, 0.418]  # P, F, S

fuzzy_scores = [["P", 0, 1, 1, 3, 1, 1, 0.5, 1, 1, 2, 0.9, 0.9],  # 差 (P)
                ["MP", 1, 3, 3, 5, 1, 1, 2, 3, 3, 4, 0.9, 0.9],  # 中等偏差 (MP)
                ["M", 3, 5, 5, 7, 1, 1, 4, 5, 5, 6, 0.9, 0.9],  # 中等 (M)
                ["MG", 5, 7, 7, 9, 1, 1, 6, 7, 7, 8, 0.9, 0.9],  # 中等偏好 (MG)
                ["G", 7, 9, 9, 10, 1, 1, 8, 9, 9, 9.5, 0.9, 0.9],  # 好 (G)
                ["VG", 9, 10, 10, 10, 1, 1, 9.5, 10, 10, 10, 0.9, 0.9]  # 非常好 (VG)
                ]

### ehe: 第一位专家的危险评估
ehe = [  # 危险ID, 概率, 暴露, 后果
    ["Hazard-1", "M", "VG", "M"],
    ["Hazard-2", "G", "VG", "M"],
    ["Hazard-3", "MG", "VG", "M"],
    ["Hazard-4", "G", "VG", "MG"],
    ["Hazard-5", "MG", "VG", "M"],
    ["Hazard-6", "MG", "G", "M"],
    ["Hazard-7", "MG", "VG", "M"],
    ["Hazard-8", "M", "MP", "G"],
    ["Hazard-9", "M", "P", "G"],
    ["Hazard-10", "M", "P", "M"],
    ["Hazard-11", "M", "VG", "MG"],
    ["Hazard-12", "M", "MP", "MP"],
    ["Hazard-13", "MG", "VG", "MG"],
    ["Hazard-14", "MG", "G", "M"],
    ["Hazard-15", "M", "MP", "M"],
    ["Hazard-16", "MG", "VG", "VG"],
    ["Hazard-17", "MG", "VG", "MG"],
    ["Hazard-18", "M", "MG", "MG"],
    ["Hazard-19", "MG", "VG", "M"],
    ["Hazard-20", "MG", "MG", "MG"]
]
```

```python
def rank(vector, da):  # da -1:降序, 1:升序
    order = np.zeros([len(vector), 1])
    unique_val = da * np.sort(da * np.unique(vector))
    for ix in range(0, len(unique_val)):
        order[np.argwhere(vector == unique_val[ix])] = ix + 1
    return order
```

```python
def print_result(order, vector):
    print('Hazard Id, Rank, Value')
    for ix in range(0, len(order)):
        print(ehe[ix][0], ', ', int(order[ix]), ', ', vector[ix])
```

```python
### 初始化矩阵
idm = []  # 初始决策矩阵
ndm = []  # 归一化决策矩阵
```

```python
### 归一化模糊分数
### nfs: 归一化模糊分数
nfs = [fs.copy() for fs in fuzzy_scores]
for i in range(0, nf_scores):
    for j in range(1, nf_values + 1):
        if j == 5 or j == 6 or j == 11 or j == 12:
            continue
        nfs[i][j] /= max_fuzzy_score
```

```python
### 设置初始矩阵
for hz in ehe:
    temp_list_1 = []
    temp_list_2 = []
    for cr in range(0, n_criteria):
        ix = 0
        for fs in fuzzy_scores:
            if hz[cr + 1] == fs[0]:
                temp_list_1.append(fs[1:])
                temp_list_2.append(nfs[ix][1:])
            ix += 1
    idm.append(temp_list_1)
    ndm.append(temp_list_2)
```

```python
idm_max, idm_min = np.max(idm, axis=0), np.min(idm, axis=0)
idm_max = np.reshape(idm_max, [n_criteria, 2, int(nf_values / 2)])[:, :, 0:4]
idm_min = np.reshape(idm_min, [n_criteria, 2, int(nf_values / 2)])[:, :, 0:4]
reversed_idm_min = np.flip(idm_min, axis=2)
max_min_val = np.sqrt(np.sum(np.square(idm_max - reversed_idm_min), axis=2) / 4)
```

```python
### wdm: 加权决策矩阵
wdm = np.zeros([n_hazards, n_criteria, nf_values])
for ix_h in range(0, n_hazards):
    for ix_c in range(0, n_criteria):
        for ix_f in range(0, nf_values):
            if ix_f == 4 or ix_f == 5 or ix_f == 10 or ix_f == 11:
                continue
            wdm[ix_h][ix_c][ix_f] = idm[ix_h][ix_c][ix_f] * criteria_weight[ix_c]
w_max, w_min = np.max(wdm, axis=0), np.min(wdm, axis=0)
w_max = np.reshape(w_max, [n_criteria, 2, int(nf_values / 2)])[:, :, 0:4]
reversed_w_max = np.flip(w_max, axis=2)
r_wdm = np.reshape(wdm, [n_hazards, n_criteria, 2, int(nf_values / 2)])[:, :, :, 0:4]
si = []
for vl in r_wdm:
    temp_val = np.sqrt(
        np.sum(np.square(vl - reversed_w_max), axis=2) / 4)
    si.append(temp_val / max_min_val)
si = np.average(si, axis=2)
sum_si, max_si = np.sum(si, axis=1), np.max(si, axis=1)
mx_sum_si, mn_sum_si = np.max(sum_si), np.min(sum_si)
mx_max_si, mn_max_si = np.max(max_si), np.min(max_si)
weight = 0.5
q_val = weight * (sum_si - mn_sum_si) / (mx_sum_si - mn_sum_si) \
    + (1 - weight) * (max_si - mn_max_si) / (mx_max_si - mn_max_si)
hazard_rank = rank(q_val, 1)
print_result(hazard_rank, q_val)
```

危险ID, 排名, 数值

Hazard-1 , 11 , 0.5241441961634641
Hazard-2 , 5 , 0.3958161918294625
Hazard-3 , 7 , 0.4460858697902135
Hazard-4 , 2 , 0.083339275918433
Hazard-5 , 7 , 0.4460858697902135
Hazard-6 , 8 , 0.4684490746891673
Hazard-7 , 7 , 0.4460858697902135
Hazard-8 , 10 , 0.5011592880362385
Hazard-9 , 12 , 0.5506904086795759
Hazard-10 , 14 , 0.7168235058089443
Hazard-11 , 6 , 0.4198235445368992
Hazard-12 , 15 , 1.0
Hazard-13 , 3 , 0.13360895387918395
Hazard-14 , 8 , 0.4684490746891673
Hazard-15 , 13 , 0.675610164656116
Hazard-16 , 1 , 0.0
Hazard-17 , 3 , 0.13360895387918395
Hazard-18 , 9 , 0.48143652664555686
Hazard-19 , 7 , 0.4460858697902135
Hazard-20 , 4 , 0.19522193598784165

### 参考文献

1.  Opricovic, S. (1998). *土木工程系统的多准则优化*. 贝尔格莱德：土木工程学院.
2.  Gul, M., Celik, E., Aydin, N., Gumus, A. T., & Guneri, A. F. (2016). VIKOR及其模糊扩展应用的现状综述. *应用软计算, 46*, 60–89.
3.  Opricovic, S., & Tzeng, G. H. (2004). 基于MCDM方法的折衷解：VIKOR与TOPSIS的比较分析. *欧洲运筹学杂志, 156*(2), 445–455.
4.  Tzeng, G. H., Lin, C. W., & Opricovic, S. (2005). 公共交通替代燃料巴士的多准则分析. *能源政策, 33*(11), 1373–1383.
5.  Ju, Y., & Wang, A. (2012). VIKOR方法在具有语言信息的多准则群体决策问题中的扩展. *应用数学建模, 37*, 3112–3125.
6.  Vahdani, B., Hadipour, H., Sadaghiani, J. S., & Amiri, M. (2010). 基于区间值模糊集的VIKOR方法扩展. *国际先进制造技术杂志, 47*(9–12), 1231–1239.
7.  Wan, S. P., Wang, Q. Y., & Dong, J. Y. (2013). 具有三角直觉模糊数的多属性群体决策的扩展VIKOR方法. *基于知识的系统, 52*, 65–77.
8.  Kuo, M. S. (2011). 一种新颖的区间值模糊MCDM方法，用于提升中国海峡两岸航空公司的服务质量. *交通研究E部分：物流与交通评论, 47*(6), 1177–1193.
9.  Chen, S. M., & Lee, L. W. (2010). 基于区间类型2 TOPSIS方法的模糊多属性群体决策. *专家系统应用, 37*(4), 2790–2798.
10. Celik, E., & Gumus, A. T. (2016). 一种基于区间类型2模糊集的排序方法，用于评估非政府人道主义救援组织的准备和响应能力. *计算机与工业工程, 101*, 21–34.
11. Celik, E. (2017). 灾害运营管理中临时避难所选址的因果关系模型. *国际灾害风险削减杂志, 22*, 257–268.
12. Celik, E., & Gumus, A. T. (2018). 人道主义物流中非政府组织的评估方法及在土耳其的应用. *经济的技术与经济发展, 24*(1), 1–26.
13. Celik, E., Gul, M., Aydin, N., Gumus, A. T., & Guneri, A. F. (2015). 基于区间类型2模糊集的多准则决策方法综合评述. *基于知识的系统, 85*, 329–341.
14. Kuo, M. S., & Liang, G. S. (2012). 基于区间值模糊数的MCDM性能评估软计算方法. *应用软计算, 12*(1), 476–485.
15. Gul, M. (2018). 毕达哥拉斯模糊AHP和VIKOR方法在职业健康安全风险评估中的应用：以枪炮管外部表面氧化和着色单元为例. *国际职业安全与工效学杂志*, 1–14.
16. Gul, M., Guven, B., & Guneri, A. F. (2018). 使用FAHP-FVIKOR融合的新型Fine-Kinney风险评估框架. *过程工业损失预防杂志, 53*, 3–16.
17. Celik, E., Aydin, N., & Gumus, A. T. (2014). 轨道交通网络多属性客户满意度评估方法：土耳其伊斯坦布尔的实际案例研究. *交通政策, 36*, 283–293.
